# Chapter 22. The single-cycle processor

You know what instructions do (Chapters 8 to 10), and you know the parts: adders, multiplexers, registers, and state machines (Chapters 18 to 20). In this chapter, the two halves meet. We build a processor. It is small enough to understand completely, and it finishes one instruction in each clock cycle. Then we ask how fast it can be, why hardly anybody builds it this way, and what other small processors do.

By the end of this chapter, you can:

- list what each kind of instruction reads, calculates, and writes;
- draw a datapath, and follow an instruction through it with real values;
- derive the control signals from the datapath, and say which of them do not matter;
- test a processor against a simulator, and judge how good the test is;
- calculate the clock period from the delays of the parts;
- compare designs by the time per instruction, not by the clock or the CPI alone;
- write a complete simulator for RV32I in C.

You need Chapters 9, 10, 18, 19, and 20.

## 22.1 State and steps

### What a processor remembers

Between two instructions, a processor for RV32I remembers only this:

- the **program counter** (PC), 32 bits;
- the registers `x1` to `x31`, 32 bits each (`x0` is always 0 and needs no storage);
- the memory.

This is the **architectural state**. An instruction is nothing but a change of it: from the old state to the new one. Everything else in this chapter is wires and gates that calculate the new state.

What must happen for each instruction? Take four of different kinds.

**Table 22.1** Five steps, and what four instructions do in each.

| step | `add x8, x8, x5` | `lw x6, 68(x0)` | `sw x8, 72(x0)` | `beq x6, x0, .+16` |
|---|---|---|---|---|
| 1. fetch | read the instruction at PC | same | same | same |
| 2. read registers | `x8`, `x5` | `x0` | `x0`, `x8` | `x6`, `x0` |
| 3. calculate | `x8 + x5` | 0 + 68 | 0 + 72 | is `x6 - x0` zero? |
| 4. data memory | nothing | read | write `x8` | nothing |
| 5. write a register | `x8` | `x6` | nothing | nothing |
| next PC | PC + 4 | PC + 4 | PC + 4 | PC + 16 or PC + 4 |

The table shows the main idea of the design. The steps are the same for all, and only their details differ. So we build *one* path with all five steps, and switch parts of it on or off.

It also shows good work by the people who designed RISC-V. The register numbers stand at the same places in every format (Section 10.2). So the hardware can read both registers *before* it knows what the instruction is. `lw` has no second register, and the wires carry some meaningless number. We read a register anyway, and ignore the result. Reading does no harm.

### The register file

The **register file** holds the 31 registers. In one cycle, we must read two of them and write one:

```verilog
module regfile(input clk, input write, input [4:0] rs1, rs2, rd, input [31:0] value,
               output [31:0] a, b);
  reg [31:0] x [1:31];
  assign a = rs1 == 0 ? 0 : x[rs1];
  assign b = rs2 == 0 ? 0 : x[rs2];
  always @(posedge clk) if (write && rd != 0) x[rd] <= value;
endmodule
```

`reg [31:0] x [1:31]` is an array of 31 registers. The reads are combinational: give a number, and the value comes out after a delay. Each read port is a multiplexer with 32 inputs, 32 bits wide. The write happens at the rising edge.

We gave this module to Yosys (version 0.70). It needs 992 flip-flops and about 6,000 gates of two inputs (inverters included, and such counts depend on the tool and its options), mostly for the two multiplexers. That is many times more than the ALU below. **Ports are expensive**: a third read port would add another multiplexer of 31 × 32 bits. In Part VII, this price will limit how many instructions a processor can start in one cycle. In real chips, large register files are built as special memory cells, but there, too, each port adds wires to every single bit.

### A read and a write of the same register

`add x8, x8, x5` reads `x8` and writes `x8` in the same cycle. Is this a problem? No, and the reason is the flip-flop (Section 19.1). During the cycle, the register shows its old value, and the sum of old values travels through the ALU. At the edge, the new value goes in. The next instruction sees it. For a processor with one instruction per cycle, there is no more to say. In Chapter 23, several instructions are on the way at once, and this simple answer breaks.

### Check yourself

1. Which parts of the architectural state does `jal x1, target` change? And `beq`?
2. Why may the hardware read register `rs2` for `lw`, although `lw` has no `rs2`? Why may it not *write* a register for `sw` in the same careless way?

<details><summary>Answers</summary>

1. `jal` changes `x1` (to PC + 4) and the PC. `beq` changes only the PC.
2. A read changes nothing in the state, so a useless one can be ignored. A write changes the state. In `sw`, the bits at the place of `rd` are a part of the constant, so a careless write would destroy some register.

</details>

## 22.2 The datapath

### One path for all

The **datapath** is everything through which the values flow: memories, registers, ALU, multiplexers, and the wires between them. Figure 22.1 contains all that the instructions of Table 22.1 need.

<figure>
<img src="../figures/fig22-1.svg" width="680" alt="The datapath of a single-cycle processor. The PC addresses the instruction memory. The instruction selects two registers. The ALU takes the first register, and either the second register or the constant. Its result goes to the data memory as an address, or back to the registers. Two adders calculate pc plus 4 and pc plus the constant, and a multiplexer chooses the next pc.">
<figcaption><b>Figure 22.1</b> The datapath of a single-cycle processor. The narrow shapes are multiplexers. The clock is not drawn. It goes to the PC, the registers, and the data memory.</figcaption>
</figure>

Build it in your head, one instruction at a time:

1. `add` needs the PC, the instruction memory, the registers, and the ALU. The result goes back to the registers. An adder calculates PC + 4.
2. `lw` needs a constant. The second input of the ALU was a register, and now it must be a constant sometimes. *Whenever two sources want the same place, a multiplexer appears.* The value for the register now comes from the data memory and not from the ALU. That is a second multiplexer.
3. `sw` needs one new wire, from the second register to the data memory.
4. `beq` uses the ALU to compare. So another adder must calculate PC + constant, and a third multiplexer chooses the next PC.

Why two memories? In one cycle, a load reads an instruction *and* a value. A memory with one port can give only one of them. Real processors have the same problem and solve it in a similar way. They have two small, fast memories next to the core, the instruction cache and the data cache. Behind them, there is one main memory (Chapter 27).

And why two extra adders, if the ALU can add? For the same reason: in a cycle in which `beq` compares, the ALU is busy. In a design with one cycle per instruction, *no part can be used twice*. Remember this price for Section 22.6.

### One instruction with numbers

Now `lw x6, 68(x0)` stands at the address 4, and the word at the address 68 is 17.

<figure>
<img src="../figures/fig22-2.svg" width="680" alt="The same datapath for the instruction lw x6, 68(x0). The value 0 of register x0 and the constant 68 go to the ALU. The address 68 goes to the data memory, and the value 17 goes back to register x6.">
<figcaption><b>Figure 22.2</b> The same datapath during <code>lw x6, 68(x0)</code> at address 4. Colored wires carry values that matter.</figcaption>
</figure>

The PC says 4. The instruction memory gives the word `0x04402303`. Its fields select `x0` and `x6`, and its constant is 68. The registers give 0, the ALU adds 0 and 68, and the data memory gives 17 for the address 68. The multiplexer on the right sends 17 back to the registers. Meanwhile, the box *+ 4* has calculated 8. Nothing of this is stored yet. At the next rising edge, `x6` becomes 17 and the PC becomes 8, both together.

The gray wires are not dead. They carry values too: *b* has the content of some register, and the branch adder calculates 4 + 68 = 72. In this cycle, nobody looks at them. But their gates switch and need energy. Designs for low power therefore block the inputs of parts that are not needed.

### The constant

Between the instruction and the wire *constant* stands a small circuit, the **immediate generator**. It puts the bits of the constant in order and copies the sign bit, as you did by hand in Sections 10.2 to 10.4. It has no adder, only wires and a few small multiplexers. In this book, we do not print it, because it is a homework exercise in many courses. Our processor below gets the ready constant from a second memory.

### Check yourself

1. Follow `sw x8, 72(x0)` through Figure 22.1. Which multiplexers must be set, and to what?
2. `jal x1, target` writes PC + 4 into `x1`. What must be added to Figure 22.1?

<details><summary>Answers</summary>

1. The multiplexer before the ALU chooses the constant, and the one for the next PC chooses PC + 4. The one on the right may stand anywhere, because no register is written.
2. The value PC + 4 already exists, but it cannot reach the registers. So the multiplexer on the right gets a third input. The target PC + constant already exists as well. The next PC must take it always, not only if a comparison is true.

</details>

## 22.3 Control

### One row for each kind

The datapath can do many things, and something must set its switches. That is the **control**. It is a combinational circuit: the instruction goes in, and the control signals come out. Here is what our four kinds need.

**Table 22.2** Control signals. A dash means that the value does not matter.

| signal | meaning if 1 | arithmetic | `lw` | `sw` | `beq` |
|---|---|---|---|---|---|
| `write_reg` | write register `rd` | 1 | 1 | 0 | 0 |
| `alu_const` | the ALU takes the constant | 0 | 1 | 1 | 0 |
| `write_mem` | write the data memory | 0 | 0 | 1 | 0 |
| `from_mem` | `rd` gets the loaded value | 0 | 1 | - | - |
| `subtract` | the ALU subtracts | depends | 0 | 0 | 1 |

Read the table by columns and compare it with Figure 22.2: 1, 1, 0, 1, 0 is exactly the colored path.

The column for `beq` belongs to Figure 22.3. It shows the branch at address 16 of the program in Section 22.4, at the end of the loop.

<figure>
<img src="../figures/fig22-3.svg" width="680" alt="The same datapath for the branch beq x6, x0, 32 at address 16, while x6 is 0. Both registers, 0 and 0, go to the ALU, which compares them. The upper adder calculates 16 plus the constant 16. The multiplexer for the next PC chooses this 32. No wire to the data memory or back to the registers matters.">
<figcaption><b>Figure 22.3</b> The datapath during <code>beq x6, x0, 32</code> at address 16, when <code>x6</code> is 0. The ALU compares, the upper adder calculates 16 + 16 = 32, and the next PC is 32. Nothing is written except the PC.</figcaption>
</figure>

Two kinds of signals are in it, and they deserve different care. `write_reg` and `write_mem` change the state, so they must be right for every instruction, always. `alu_const` and `from_mem` only choose between values. If nobody writes the result, the choice does not matter. These **don't cares** let the tool find a smaller circuit (Section 18.2).

Two more things are not in the table. `kind` has two bits and chooses the result of the ALU: sum, AND, OR, or `slt`. And the multiplexer for the next PC needs no signal of its own. It is set by *branch AND zero*, so it depends on the values and not only on the instruction.

As Verilog, all of this is short:

```verilog
module control(input load, store, branch, input [2:0] f3, input f7_5,
               output write_reg, alu_const, write_mem, from_mem, subtract,
               output reg [1:0] kind);
  wire arith = !load && !store && !branch;
  assign write_reg = arith || load;
  assign alu_const = load || store;
  assign write_mem = store;
  assign from_mem  = load;
  assign subtract  = branch || arith && (f7_5 || f3 == 2);
  always @* begin
    kind = 0;                                    // the sum
    if (arith) case (f3)
      7: kind = 1;                               // and
      6: kind = 2;                               // or
      2: kind = 3;                               // slt
      default: kind = 0;
    endcase
  end
endmodule
```

`f3` and `f7_5` are the fields `funct3` and bit 30 of the instruction (Section 10.2). They only matter for arithmetic. `slt` subtracts as well. If *a* and *b* have the same sign, the sign of *a* - *b* gives the answer. If their signs differ, the difference may overflow, and then the ALU takes the sign of *a* (Section 18.5).

### How much hardware is it?

19 gates of two inputs. The whole processor, without its memories, has about 7,000 gates and 1,024 flip-flops, so the control is about 0.3% of it. Ours knows eight instructions only, but even a complete decoder for RV32I has a few hundred gates.

This number was once at the center of a debate. Around 1980, processors had instructions that worked in many steps, and their control was a program inside the chip, *microcode* (Chapter 24). It filled a large part of the chip. The argument for RISC was: if instructions are simple, the control almost disappears, and the free space can go to registers and to speed. You have just seen that the first half of this argument is true.

### An instruction that does not exist

What does our control do with a word that is no instruction? Look at the line for `arith`. Everything that is not a load, a store, or a branch counts as arithmetic. So a random word *writes a register*. A processor like this works well until the first wrong jump, and then it destroys its state in silence.

A real processor needs one more output of the control: *illegal*. It must block both write signals and start a trap (Section 12.1). One can save these gates. The author of SERV, a tiny processor that we meet in Section 22.6, warns the reader with a joke: do not feed it illegal instructions after midnight, because its logic uses the fact that some bit patterns should never appear. This is a legitimate choice for a chip that runs one known program. In a processor for unknown programs, it is a security hole, because undefined behavior of the hardware is behavior that an attacker can use.

### Check yourself

1. Someone fills the two dashes for `from_mem` with 0, someone else with 1. Do the processors behave differently?
2. A colleague marks `write_reg` for `beq` as "does not matter, there is no `rd`". What goes wrong?

<details><summary>Answers</summary>

1. No. `sw` and `beq` write no register, so the output of this multiplexer goes nowhere. The two circuits can differ in size.
2. Every instruction has bits at the place of `rd`. In `beq`, they are a part of the constant. If the tool chooses 1, each branch overwrites a register, often a different one for each distance.

</details>

## 22.4 A processor in Verilog

### Twenty lines

Here is the whole processor. It knows `add`, `sub`, `and`, `or`, `slt`, `lw`, `sw`, and `beq`. The memories are outside.

```verilog
module cpu(input clk, reset,
           output reg [31:0] pc, input [31:0] inst, constant,
           output [31:0] address, write_data, output write_mem, input [31:0] read_data,
           output write_reg, output [31:0] value);
  wire load = inst[6:0] == 7'h03, store = inst[6:0] == 7'h23, branch = inst[6:0] == 7'h63;
  wire alu_const, from_mem, subtract, zero;
  wire [1:0] kind;
  wire [31:0] a, b, result;

  control c(load, store, branch, inst[14:12], inst[30],
            write_reg, alu_const, write_mem, from_mem, subtract, kind);
  regfile r(clk, write_reg && !reset, inst[19:15], inst[24:20], inst[11:7], value, a, b);
  alu     u(kind, subtract, a, alu_const ? constant : b, result, zero);

  assign address = result;
  assign write_data = b;
  assign value = from_mem ? read_data : result;

  wire [31:0] next = branch && zero ? pc + constant : pc + 4;
  always @(posedge clk) pc <= reset ? 0 : next;
endmodule
```

Compare it with Figure 22.1. Each box is one line, and each multiplexer is one `?:`. The module `alu` is that of Section 18.5 with fewer operations, and we do not print it again. The last two lines are the only place where the PC changes. `pc <= next` at the clock edge is the heartbeat of the machine.

This program adds `x5` to `x8` as often as `x6` says. Our data memory contains 16 at the address 64, 17 at 68, and 1 at 4:

```asm
 0:  lw   x5, 64(x0)        # 16
 4:  lw   x6, 68(x0)        # 17, the counter
 8:  lw   x7, 4(x0)         # 1
12:  add  x8, x0, x0
16:  beq  x6, x0, 32        # finished?
20:  add  x8, x8, x5
24:  sub  x6, x6, x7
28:  beq  x0, x0, 16        # always
32:  sw   x8, 72(x0)
36:  ecall
```

The simulation needs 74 cycles for 74 instructions, and writes 272 = 16 × 17 to the address 72. (`ecall` ends the simulation and is not counted.)

### Is it right?

One program shows little. Section 20.6 described the method: run the same program on a simulator, and compare after every finished instruction. As the reference, we use a solution of Lab 22 at the end of this chapter. The test compares the PC, the value written to a register, and the address and data of each store.

A generator writes programs of 200 random instructions. Branches only go forward, so every program ends. In our first attempt, the comparison never came to an end. A register that nobody had written was x in Verilog. A branch compared it, and its condition was x too. So the PC became x, and the processor was lost. The chip would have a random number there. The mistake was in our test program, not in the processor, but the rule behind it is real: *hardware promises nothing about the registers at the start*. So the programs now begin with 31 loads. For the same reason, the first lines of an operating system set the stack pointer before anything else.

After that, 100 random programs with 17,023 instructions ran without a difference. How much is this worth? As in Section 20.5, we broke the processor on purpose.

**Table 22.3** Which test finds which error? The last two columns count how many of 100 random programs found it.

| error | the program above | random values | corner values |
|---|---|---|---|
| `sub` adds | found | 100 | 100 |
| `sw` calculates its address from two registers | found | 100 | 100 |
| `lw` gives the address, not the value | found | 100 | 100 |
| `beq` always jumps | found | 100 | 100 |
| `and` and `or` are exchanged | - | 100 | 100 |
| `slt` does not subtract | - | 99 | 98 |
| `slt` looks only at the sign of *a* - *b* | - | 88 | 91 |
| `beq` ignores the highest bit | - | **0** | 47 |
| `x0` can be written | - | 0 | 0 |

Figure 22.4 shows five of the rows.

<figure>
<img src="../figures/fig22-4.svg" width="680" alt="How many of 100 random programs find an error. sub adds: 100 with random values and 100 with corner values. slt does not subtract: 99 and 98. slt looks only at the sign: 88 and 91. beq ignores the highest bit: 0 and 47. x0 can be written: 0 and 0.">
<figcaption><b>Figure 22.4</b> How many of 100 random programs find an error. In the fourth row, more random values would hardly help, but better chosen ones do.</figcaption>
</figure>

The interesting rows are at the bottom.

*`beq` ignores the highest bit.* It is wrong only for two numbers that differ in bit 31 and nowhere else. For random numbers, the chance is one in four billion. A hundred random programs have almost no chance, and a hundred thousand have little more. In the last column, three quarters of the data words were **corner values**: 0, 1, `0x7fffffff`, `0x80000000`, and their neighbors. Now a third to a half of the programs find it. (With two other sets of 100 programs, we counted 33 and 41 in place of 47.) All good generators work like this. They choose *interesting* values often.

*`x0` can be written.* No test found it, because it is no error. Our array has no element 0, so the write goes nowhere. And both read ports return 0 for the number 0 anyway. Nobody can see a difference. Such a mutant is called **equivalent**. No test can find it, and a person must decide that it is harmless.

### Check yourself

1. Why does the comparison look at each instruction, and not only at the memory after the end of the program?
2. A mutant reads the data memory at address + 4, but only in the cycle after a store. Would the random programs find it?

<details><summary>Answers</summary>

1. An error can disappear again. A wrong value may be overwritten before the end. And if the final memory is wrong, one does not know which of the 200 instructions did it.
2. Yes, almost surely. Stores are 20% of the random instructions and loads 10%, so a load often follows a store directly. The loaded value then differs. A test that checks each instruction alone, with a fresh processor, would never find it.

</details>

## 22.5 The clock period

### The longest path

All of this happens between two rising edges. So the clock period must be at least as long as the longest path (Section 19.2). Here are delays for a processor in an older technology. They are from the textbook of Harris and Harris, except the last one, which we chose to be similar.

**Table 22.4** Delays of the parts, in picoseconds.

| part | delay |
|---|---|
| PC, from the edge to the output | 40 |
| read a memory | 200 |
| read the registers | 100 |
| ALU | 120 |
| multiplexer | 30 |
| small gate for the branch | 20 |
| setup of the registers | 60 |
| setup of the PC | 50 |
| setup of the data memory | 50 |

For `lw`: 40 + 200 + 100 + 120 + 200 + 30 + 60 = 750 ps. (The constant takes another way to the ALU. In the same textbook, the control needs 25 ps, the immediate generator 35, and the multiplexer 30, together 90. The registers need 100, so they decide. The control works at the same time as the registers and costs nothing here, as long as it stays so fast.) The other instructions need less.

<figure>
<img src="../figures/fig22-5.svg" width="680" alt="The time that four kinds of instructions need, to scale. A load needs all 750 picoseconds, an addition 580, a branch 590, and a store 510. Below, the same load in five steps of 320 picoseconds each: 1600 picoseconds.">
<figcaption><b>Figure 22.5</b> The way of four instructions, to scale. Below, a load in five steps with a clock of 320 ps.</figcaption>
</figure>

The clock cannot know which instruction comes. So it must wait for the slowest: 750 ps, or 1.33 GHz. Every `add` wastes 170 ps.

### How bad is this, really?

Textbooks often stop here: the slowest instruction punishes all others. Let us calculate how much. The three programs of Lab 22 sort numbers, analyze a text, and multiply matrices. Compiled with GCC 15 at `-O2`, they execute 500,918 instructions: 10.5% loads, 6.3% stores, 17.8% branches, 1.3% jumps, and 64.0% arithmetic. Without a multiplication instruction, the matrix program shifts and adds, so 21% of all instructions are shifts. Large programs have more loads, often 20% to 30%. Imagine a magic clock that gives each instruction exactly its own time (for jumps, we take 600 ps):

```math
\begin{aligned} &0.105 \times 750 + 0.063 \times 510 \\ +\ &0.178 \times 590 + 0.640 \times 580 \\ +\ &0.013 \times 600 \approx 595\ \text{ps} \end{aligned}
```

Figure 22.6 shows this sum as an area.

<figure>
<img src="../figures/fig22-6.svg" width="680" alt="Columns for five kinds of instructions. The width is the share of all instructions, the height the time. Loads: 10.5 percent, 750 ps. Stores: 6.3 percent, 510 ps. Branches: 17.8 percent, 590 ps. Arithmetic: 64 percent, 580 ps. Jumps: 1.3 percent, 600 ps. The hatched area up to 750 ps is lost time. The average is 595 ps.">
<figcaption><b>Figure 22.6</b> The width of a column is the share of the instructions, and its height is their time. The hatched area is what the magic clock would save.</figcaption>
</figure>

So the magic clock would win a factor of 750 / 595 = 1.26. That is less than one might think. The real waste is elsewhere. In 750 ps, the ALU works for 120. For 84% of the time, it holds a result that is long finished, or waits for its inputs. The instruction memory works for 200 ps and then sits still for 550. Each part of this expensive machine is idle most of the time. If the next instruction could already use the instruction memory while this one is in the ALU, the gain could be much larger. That idea is called pipelining, and Chapter 23 is about it.

Figure 22.7 shows this for a load.

<figure>
<img src="../figures/fig22-7.svg" width="680" alt="One cycle of 750 ps during a load. The instruction memory works from 40 to 240 ps. The registers are read from 240 to 340 and prepared for the write from 690 to 750. The ALU works from 340 to 460, the data memory from 460 to 660. The rest of the time, they are idle.">
<figcaption><b>Figure 22.7</b> Who works when, in one cycle of 750 ps with a load. Even for the slowest instruction, no part works for more than 27% of the time.</figcaption>
</figure>

### What the numbers hide

A memory that answers in 200 ps is small, perhaps 32 KiB. The main memory of a computer needs about 100,000 ps. In a single-cycle design with real main memory, a load would wait for it twice, once for the instruction and once for the value. The clock would tick only five million times per second. So a design like ours exists only together with caches, and then the cycle of a load is not always the same. The processor needs a way to *wait*, such as the valid and ready signals of Section 19.6.

And the adder matters. In our Verilog, the ALU just says `+`. With the simplest adder of Yosys, the longest path through the processor without its memories has 88 gates. With a parallel adder (Section 18.4), it has 73, at the price of 6% more gates. A drawing such as Figure 22.1 does not show this. The report of the synthesis does.

### Check yourself

1. A new factory makes the memories twice as fast, 100 ps, and nothing else. What is the new period? Which instruction decides?
2. Someone removes the constant from loads and stores: the address is then simply `rs1`. The ALU is no longer on the way to the data memory. Which period is possible, if the ALU and the data memory work side by side? What does it cost?

<details><summary>Answers</summary>

1. `lw`: 750 - 200 = 550 ps. `beq` and `add` lose only one memory access, 490 and 480. So `lw` still decides, and the clock is 1.36 times as fast.
2. `lw` would need 40 + 200 + 100 + 200 + 30 + 60 = 630 ps. Then `lw` is still the slowest, before `beq` with 590. But programs need an extra `addi` whenever the constant is not 0. Structures and stack frames use such constants all the time. If more than 19% extra instructions are needed (750 / 630 = 1.19), nothing is won.

</details>

## 22.6 Several cycles per instruction

### Shorter steps

If one long cycle is wasteful, one can use several short ones. In a **multi-cycle** processor, each step of Table 22.1 takes one cycle, and registers between the steps keep the values. A state machine (Section 19.3) walks through the steps and skips those that an instruction does not need. A load takes 5 cycles, a store and an `add` 4, a branch 3. Figure 22.8 shows the states.

<figure>
<img src="../figures/fig22-8.svg" width="680" alt="Five states in a row: fetch, read registers, calculate, data memory, write a register. A load goes through all five. An addition jumps from calculate to write. A branch returns to fetch after calculate, a store after data memory, and the others after write.">
<figcaption><b>Figure 22.8</b> The state machine of a multi-cycle processor. Each instruction takes only the steps that it needs.</figcaption>
</figure>

The clock must be long enough for the slowest step. That is the memory access: 40 for the register before it, 30 for a multiplexer, 200, and 50 for the setup of the register after it. This gives 320 ps, or 3.1 GHz.

3.1 GHz against 1.33 GHz sounds like a clear win. Count the cycles, with the same programs, and 4 cycles for a jump. The average is 3.93 cycles per instruction. So the time per instruction is

$$3.93 \times 320\ \text{ps} = 1{,}257\ \text{ps}$$

The machine with the faster clock is 1.68 times *slower*. The lower part of Figure 22.5 shows two reasons. The steps have different lengths, and all of them are rounded up to the longest. And each step pays for a register: 40 ps to come out and 50 ps to go in. This is the lesson of Section 1.5 again: neither the clock nor the CPI says anything alone. Only their product counts, together with the number of instructions.

So why build it at all? Because now a part can be used in *several* steps. One memory is enough for instructions and data. The ALU can also calculate PC + 4 and the branch target. Slow memories are no problem, because the state machine just stays in its step. And an instruction with 40 steps, such as a division, costs nothing extra. In the time when a transistor was expensive, these were good reasons. For the smallest processors, they still are.

### The smallest processors

**PicoRV32** is a widely used open processor for RV32I, "optimized for size", as its author writes. It works in several cycles. Its documentation gives 3 cycles for arithmetic, 5 for loads, stores, and taken branches, and 4 to 14 for shifts, because it shifts by 4 bits or 1 bit per cycle. (In our calculation, a shift takes 4 cycles, plus one for each step of 4 bits or 1 bit.) With the mix of our three programs, we calculate a CPI of 4.6. The matrix program shifts a lot. With a shifter that needs one step, an option of the same design, it would be 3.6. One table of cycles is worth more than one average CPI, because you can put in your *own* programs.

**SERV** goes to the end of this road. Its datapath is *one bit* wide. It adds one bit per cycle, with a single full adder and one flip-flop for the carry. A measurement of 2023 found 35 cycles for an addition. Loads, stores, branches, and shifts go through the datapath twice and take about 70. The core needs 198 small lookup tables and 164 flip-flops on a small FPGA, without the registers, which sit in a memory block. It is more than 30 times slower than our design at the same clock, and it still runs a real-time operating system. For something that reads a temperature once per second, this is fast enough.

Why would a company care about such small cores? Because large chips are full of them. In 2024, NVIDIA said that each of its chips typically contains 10 to 40 RISC-V cores, and that the chips of that year together contained more than a billion. Most of them do not run the user's program. They control video units and displays, manage power and memory, and guard the security of the chip. For such a job, nobody asks for speed. One asks for a small area, for few errors, and for a processor that one may change oneself. This is one of the reasons for the success of an open instruction set (Section 10.7).

### An old answer

In 1981, David Patterson and Carlo Séquin published the design of **RISC I**. They stated their goal as a rule: each instruction takes one cycle. The cycle was 400 ns long: 100 to read a register, 200 to add, 100 to write the result. This is the path of Section 22.5 without its first part. Where is the fetch? RISC I reads the next instruction *while* the current one calculates. So two instructions are on the way at once, a first small pipeline (Chapter 23).

And the load? It does not fit. A memory access takes about as long as a whole cycle. They had the two choices of this chapter: make the cycle longer for everybody, or make an exception. They made the exception: loads and stores take two cycles. The reason is the calculation that you did above, a small penalty for a few instructions against a large one for all.

They compared their design with the VAX-11/780, a successful computer with powerful instructions that run in several steps of microcode. For a quicksort program:

**Table 22.5** Quicksort on two machines, from the paper of 1981. The CPI is our division.

| | VAX-11/780 | RISC I |
|---|---|---|
| instructions | 1.0 million | 1.6 million |
| cycles | 9 million | 2.0 million |
| cycles per instruction | about 9 | about 1.3 |
| length of a cycle | 200 ns | 400 ns |
| time | 1.8 s | 0.8 s |

Figure 22.9 draws the two times as areas.

<figure>
<img src="../figures/fig22-9.svg" width="680" alt="Two rectangles. The width is the number of cycles, the height the length of a cycle, so the area is the time. VAX: 9 million cycles of 200 ns, 1.8 s. RISC I: 2.0 million cycles of 400 ns, 0.8 s.">
<figcaption><b>Figure 22.9</b> Quicksort on two machines. Width times height is the time. RISC I has the longer cycle, but it needs far fewer of them.</figcaption>
</figure>

60% more instructions, a clock with half the speed, and still more than twice as fast. But read the paper with care. The VAX was measured. RISC I did not exist yet, and its numbers came from a simulator and from estimates of the circuit's speed. The authors say this openly. They also tested only two programs, and quicksort was the better one for RISC I, because its *register windows*, a special trick for function calls, helped there. For the other, a puzzle written with pointers, the times were 4.0 s and 3.6 s, a factor of only 1.1. And the simulation assumed that memory answers within one cycle. If each fetch needed two, the authors write, the performance would fall by almost a factor of 2. The first working chips came in 1982 and ran at 1 MHz, slower than planned. The direction of the result has held, and the exact factor should not be quoted as a law.

### Check yourself

1. In the multi-cycle design, someone splits the memory access into two steps of about 205 ps. (Multiplexer and memory, 230 ps, are cut in the middle: 40 + 115 + 50.) The slowest step is now the ALU with 240 ps. Loads take 7 cycles (two memory accesses), stores 6, arithmetic 5, branches and jumps 4 and 5. Is it faster?
2. What makes SERV more than 30 times slower? Name a task for which this is good, and one for which it is not.

<details><summary>Answers</summary>

1. The CPI becomes 0.105 × 7 + 0.063 × 6 + 0.640 × 5 + 0.178 × 4 + 0.013 × 5 = 5.09. At 240 ps, that is 1,222 ps per instruction, 3% better than 1,257. Almost all of the gain is eaten by the extra cycles.
2. It calculates one bit per cycle, so each instruction with 32 bits needs at least 32 cycles. It is good for control jobs with little to calculate, such as watching a sensor. It is bad for anything with a deadline and much data, such as sound or a network with high speed.

</details>

## 22.7 The processor as a program

### The same steps in C

A simulator does in C what the datapath does in wires: fetch, decode, read, calculate, access memory, write, next PC. Its center is a loop around one function:

```c
struct effect e;
do e = step(&cpu); while (e.status == RUNNING);
```

In Lab 22, you write `step` for all of RV32I. It is the second part of the simulator that grows with this book. The decoder was the first (Lab 10). Pipelines and caches follow.

Two things are different from hardware. In C, the order is yours: you must read both registers before you write one, or `add x8, x8, x5` goes wrong in rare cases such as `jalr x5, 0(x5)`. And what costs hardware is free in C, and the other way round. Choosing one of 40 cases costs a processor almost nothing, because all of it happens at once. A program pays for each decision, and often for a wrong prediction of a jump (Chapter 23).

### How fast is it?

Our solution executes about 130 million instructions per second on a laptop with 4 GHz (an Apple M3 Max, Apple clang at `-O2`, best of 19 rounds), so about 30 real cycles for each simulated instruction. The Verilog simulation of a much smaller machine is far slower (Section 20.3). This is the reason why software for a new chip is first written on a simulator like this one.

Can it be faster? Each round takes the instruction apart again, although the program does not change. We let the simulator decode each instruction only once and keep the result. This gives 170 million, 30% more. The price is a new problem: if the program writes into its own code, the kept result is old. RISC-V has an instruction for this, `fence.i`, which says "the code has changed" (Section 10.9). So a software trick needs the same promise as a hardware cache.

The next step is to translate whole blocks into instructions of the machine on which the simulator runs, as in Section 10.9. QEMU does this. It is many times faster again, but it no longer steps through single instructions, so it cannot easily tell you what happened in each of them. For comparing a design, one uses the slow and simple tool, and for starting Linux, the fast one.

### What a simulator is for

Such a **functional simulator** can exist long before the chip. Arm, for example, sells simulators of its processors under the name *Fast Models*, so that others can write operating systems and drivers before the hardware exists. It has three uses:

- It is the *definition* against which the hardware is tested (Section 20.6).
- Compilers and operating systems are written on it.
- With a model of time added, it answers questions such as "what does a larger cache bring?" before anybody draws a circuit. Our version does this from Chapter 23 on.

This gives it a special duty: it must be simple enough that people can *see* that it is right. A clever simulator is a bad reference.

### Check yourself

1. In which case does `jalr x5, 0(x5)` go wrong, if `step` writes `rd` first and then calculates the target?
2. The simulator reports 74 instructions for the program in Section 22.4. Does it know how many cycles a multi-cycle processor needs?

<details><summary>Answers</summary>

1. Always, if `rd` and `rs1` are the same register. `x5` is already PC + 4 when the target is calculated, so the jump goes to the next instruction.
2. No. A functional simulator knows only the sequence of instructions. But this sequence is all that one needs to add: count each kind, and multiply by its cycles. That is what we did for PicoRV32.

</details>

## Summary

- An instruction changes the architectural state: PC, registers, and memory. All instructions share five steps.
- The datapath contains everything that any instruction needs. A multiplexer stands wherever two sources want the same place. In a single-cycle design, no part can be used twice.
- The control sets the switches. Signals that write state must always be right. For others, there are don't cares. For simple instructions, the control is tiny.
- A processor is tested against a simulator, instruction by instruction. Random programs need corner values, or they miss errors that random numbers never meet.
- The slowest instruction, a load, sets the clock. But the greater waste is that each part is idle most of the time.
- Several short cycles are not automatically faster: 3.93 cycles of 320 ps are slower than one of 750 ps. They save hardware, and small processors use them for this reason.
- A functional simulator is the same machine as a program. Simplicity is its most important property.

This chapter leaves out the control as a table in a read-only memory, which is regular and easy to change but larger than the few gates that simple instructions need. It also leaves out the loader and the devices of a simulator, the immediate generator, the byte and halfword parts of loads and stores in hardware, the jumps, traps, and CSRs of the datapath (Chapter 12 describes what they must do), and microcode (Chapter 24).

## Lab 22. RV32I in one function

In this lab, you finish a simulator for all of RV32I. The decoder is there (take your own from Lab 10 if you like), and `cpu.h` describes four functions. The files are in [lab-22.zip](https://leorium.com/arch/downloads/lab-22.zip).

1. **Predictions.** Fill in `predict.h` before you write code.
2. **Arithmetic.** Write `alu` and `taken`.
3. **One instruction.** Write `step`. The tests check all registers, the PC, and the memory after each instruction.
4. **The end.** A program may stop, contain an unknown instruction, or use a wrong address. Then *nothing* may change. Hardware has to keep the same promise for traps.
5. **Whole programs.** Three compiled C programs must return the right result. Then write `uses`, which says what parts of Figure 22.1 an instruction needs.

Run the tests with `sh run.sh`. At the start, 1 of 22 checks passes. At the end, the lab prints the mix of instructions that Section 22.5 uses.

Then one question without a test. In the mix, 17% of the instructions use the data memory. Someone proposes a processor with a single memory that can do one access per cycle, for instructions and data. How many cycles per instruction does it need, at least? Compare the two designs with the delays of Table 22.4, and write down what you would build. Then open the box.

<details><summary>One answer</summary>

At least 1.17 cycles. The address of the memory now needs a multiplexer, 30 ps. A load is split into two cycles, so it no longer decides the period. `beq` does, with 590 + 30 = 620 ps. And 1.17 × 620 = 725 ps is a little *less* than 750. The design with one memory is not slower, and it is smaller. It needs one flip-flop that remembers which of the two cycles it is in, and a register that keeps the instruction during the second.

</details>

<details><summary>Hints</summary>

- Read both registers and calculate all new values first. Change the state only at the end, when you know that nothing is wrong.
- A shift uses only the lowest 5 bits of its second operand.
- In C, `>>` on a negative `int32_t` copies the sign (Section 2.5).
- `address % size || address > MEMORY - size` finds wrong addresses without an overflow.
- The two lowest bits of the target of `jalr` are not the same: bit 0 is cleared, and bit 1 must be 0.

</details>

## Quiz 22

Allow 45 minutes, on paper, without a computer. Questions 9 to 12 are of the kind that a graduate course asks.

1. List the architectural state of an RV32I processor. Why is the ALU not in the list?
2. Which of the five steps does `sw` use? Which parts of the datapath stand still, or do useless work?
3. Give the five control signals of Table 22.2 for `addi`, an arithmetic instruction with a constant.
4. Why does a single-cycle processor need two memories and three adders (with the ALU)?
5. With the delays of Table 22.4, the ALU is replaced by one with 200 ps. What is the new period?
6. A processor executes `sub` correctly but gives wrong results for `slt` with -2,000,000,000 and 2,000,000,000. What is the likely error?
7. PicoRV32 needs 3 cycles for arithmetic and for branches that are not taken, 5 for loads, stores, and taken branches. A loop has 1 load, 3 arithmetic instructions, and 1 branch that is taken 99 times of 100. How many cycles does one round need on average?
8. A control signal is a don't care for one instruction, and the tool chose 1. Why can a later change of the *datapath* turn this into an error?
9. A single-cycle design has a period of 750 ps. A new instruction `lwadd rd, constant(rs1), rs2` loads a word and adds `rs2` to it. (a) What must be added to the datapath, and what is the new period with Table 22.4? (b) In a program, 10.5% of the instructions are loads, and 60% of them are followed by an `add` that could be merged. Is the change worth it? (c) How does the answer change for a multi-cycle design with a 320 ps clock?
10. Your random tests ran for a million instructions without a difference. (a) A branch compares two random numbers with 32 bits. What is the chance that they differ in exactly bit 31? (b) How many such comparisons are needed on average until this happens? At 100,000 per second, how long is that? (c) Now each operand is, with a chance of 1/2, one of the 8 corner values, all equally likely, and among them are `0` and `0x80000000`. About how many comparisons are needed until these two meet? (d) What do you conclude for the design of test generators?
11. The table for RISC I shows 1.6 million instructions and 2.0 million cycles. (a) If only loads and stores take 2 cycles and the rest 1, what part of the instructions are loads and stores? (b) Suppose the cycle had been made long enough for a memory access, 800 ns. How long would the program run? (c) How often would loads and stores have to occur before the longer cycle is better?
12. A team wants to control the fans and the power supply of a server chip. The options: our single-cycle core with caches, a multi-cycle core with one small memory, and SERV. Which properties would you compare? Choose one and defend it. Name one number that would change your mind.

<details><summary>Answers</summary>

1. The PC, the registers `x1` to `x31`, and the memory. The ALU stores nothing. Its output depends only on its inputs.
2. Fetch, read registers, calculate, data memory. It writes no register. The branch adder calculates a target that nobody uses, and the multiplexer for `rd` chooses a value that is not written.
3. `write_reg` 1, `alu_const` 1, `write_mem` 0, `from_mem` 0, `subtract` 0.
4. In one cycle, a load needs an instruction and a value, and a branch needs PC + 4, PC + constant, and a comparison. Within a cycle, no part can be used twice.
5. `lw` is still the longest path: 750 + 80 = 830 ps.
6. *a* - *b* overflows: -4,000,000,000 does not fit in 32 bits, and the sign of the result is wrong. The circuit looks only at this sign. If *a* and *b* have different signs, the sign of *a* decides.
7. 5 + 3 × 3 + (0.99 × 5 + 0.01 × 3) = 5 + 9 + 4.98 = 18.98 cycles.
8. The 1 was harmless because nobody looked at the result. If a new path uses that output, or if the write signal gets a new condition, the value suddenly matters. So don't cares belong in the table of the specification, and tests must run again after a change of the datapath.
9. (a) There is a problem before the datapath. A constant of 12 bits, three register numbers, and the opcode need 12 + 15 + 7 = 34 bits. So the constant must be shorter, at most 7 bits if `funct3` stays, and fewer loads can be merged. The datapath needs an adder behind the data memory, and a way for `rs2` to get there. The path of `lwadd` has 120 ps more, 870 ps (one more multiplexer would add 30). (b) 6.3% of the instructions disappear, so there are 0.937 times as many. But the period grows by 870 / 750 = 1.16. The product is 1.087, so programs become 9% *slower*. (c) There, the instruction uses the ALU a second time in a sixth step, and the clock stays the same. `lw` and `add` took 5 + 4 = 9 cycles, and `lwadd` takes 6. So 0.063 × 3 = 0.19 cycles are saved for each old instruction, about 5% of 3.93. A new instruction must not lengthen the cycle of all others.
10. (a) 1 in 2³² = 4.3 billion. (b) 4.3 billion. That is 43,000 seconds, about 12 hours. (c) Both operands are corner values in 1/4 of the comparisons. Then 2 of 64 pairs are the right ones. Together 1/128, so about 128 comparisons, one thousandth of a second. (d) The *distribution* of the values matters more than their number. Mix ordinary random values with corner values, and measure which cases have occurred.
11. (a) 2.0 - 1.6 = 0.4 million extra cycles, so 0.4 / 1.6 = 25%. (b) 1.6 million × 800 ns = 1.28 s in place of 0.8 s. (c) With a part *p* of loads and stores, the time per instruction is (1 + *p*) × 400 ns. This reaches 800 ns only for *p* = 1. So the longer cycle never wins.
12. Compare the area with all memories, the energy, the time to react to an event in the worst case, the effort for testing, and the tools for programming. The speed hardly matters, because fans are slow. A multi-cycle core with one small memory is a good choice. It has no caches, so its reaction time is known exactly. SERV is smaller, but the core is tiny next to its program memory in any case, so the saving is small in total. What could change the decision: if the power supply must react within a microsecond, SERV (35 cycles for an addition, about 70 for a load or a branch) can only execute a few instructions in this time.

</details>

If you missed questions 1, 2, or 4, read Sections 22.1 and 22.2 again; for 3 and 8, Section 22.3; for 6 and 10, 22.4; for 5 and 9, 22.5; and for 7, 11, and 12, 22.6.

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| program counter | 程式計數器 | datapath | 資料路徑 |
| architectural state | 架構狀態 | control unit | 控制單元 |
| register file | 暫存器檔案 | control signal | 控制訊號 |
| read port | 讀取埠 | don't care | 隨意項 |
| immediate generator | 立即值產生器 | clock period | 時脈週期 |
| single-cycle processor | 單週期處理器 | multi-cycle processor | 多週期處理器 |
| corner value | 邊界值 | equivalent mutant | 等價突變體 |
| functional simulator | 功能模擬器 | microcode | 微程式碼 |

## References

1. David A. Patterson and John L. Hennessy, *Computer Organization and Design: The Hardware/Software Interface*, RISC-V Edition, 2nd ed., Morgan Kaufmann, 2021. Chapter 4, "The Processor", pp. 252–385. Another good treatment of the processor.
2. Sarah L. Harris and David Harris, *Digital Design and Computer Architecture: RISC-V Edition*, Morgan Kaufmann, 2022. Section 7.3.5, "Performance Analysis", pp. 412–415. The delays in Table 22.4 are from Table 7.7 (p. 415). Chapter 7 builds the same kind of processor for more instructions, also with several cycles and with a pipeline.
3. David A. Patterson and Carlo H. Séquin, "RISC I: A Reduced Instruction Set VLSI Computer", *ISCA 1981*. Reprinted in *25 Years of the International Symposia on Computer Architecture*, 1998, pp. 216–230. [doi:10.1145/285930.285981](https://doi.org/10.1145/285930.285981). Worth reading in full. It is short and clear, and it argues from measurements of programs. Read it with its limits in mind, which Section 22.6 names.
4. Robert P. Colwell and others, "Instruction Sets and Beyond: Computers, Complexity, and Controversy", *Computer* 18(9), 1985, pp. 8–19. [doi:10.1109/mc.1985.1663000](https://doi.org/10.1109/mc.1985.1663000). The other side: instruction sets are not judged by such comparisons alone.
5. Lucas Klemmer and Daniel Große, ["Programming Language Assisted Waveform Analysis: A Case Study on the Instruction Performance of SERV"](https://arxiv.org/abs/2304.05837), *OSDA 2023* (arXiv:2304.05837). The cycles of SERV.
6. YosysHQ, [PicoRV32 README](https://github.com/YosysHQ/picorv32), section "Cycles per Instruction Performance". The cycles of PicoRV32. The README warns that they hold for a memory that answers within one cycle.
7. Olof Kindgren, [SERV README](https://github.com/olofk/serv), section "Good to know". The size of SERV and the warning about midnight.
8. Anisha Sharma, ["How NVIDIA Shipped One Billion RISC-V Cores In 2024"](https://riscv.org/?p=102225), RISC-V International blog. The numbers for NVIDIA. Others who reported from the same conference called the billion an estimate.
9. Computer History Museum, ["Berkeley RISC I die photograph"](https://www.computerhistory.org/revolution/digital-logic/12/286/1591). The speed of the first RISC I chips.
