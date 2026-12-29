# Chapter 23. Pipelining

The processor of Chapter 22 has an expensive problem: in every cycle, each of its parts works for a short moment and then waits. This chapter lets the next instruction start before the last one has finished. The idea is old and simple, and almost every processor uses it, from the chip in a thermometer to the chip in a server. The difficulties are simple too: an instruction may need a value that does not exist yet, or it may turn out that it should never have started.

By the end of this chapter, you can:

- draw which instruction is in which stage in each cycle;
- explain why a pipeline with five stages is not five times as fast;
- find the hazards in a piece of code, and say which of them forwarding removes;
- count the cycles of a loop on paper, and check the result with your own simulator;
- judge where a branch should be decided, and how deep a pipeline should be;
- explain what a precise trap is, and why it is hard.

You need Chapters 9, 12, 16, 19, and 22.

## 23.1 Overlap

### The assembly line

In Section 22.5, a load needed 750 ps, and the ALU worked for 120 of them. Cut the path into five pieces, with registers between them, as you did with an adder in Section 19.4. The pieces have names that you will read everywhere:

| stage | name | work |
|---|---|---|
| IF | instruction fetch | read the instruction at PC |
| ID | instruction decode | read the registers, set the control signals |
| EX | execute | ALU: a result, an address, or a comparison |
| MEM | memory | read or write the data memory |
| WB | write back | write the register |

An instruction moves through one stage per cycle. When it leaves IF, the next one enters. This is a **pipeline**.

<figure>
<img src="../figures/fig23-1.svg" width="680" alt="Five instructions in a pipeline. Each starts one cycle after the one before it. In cycle 5, all five stages are busy, each with another instruction. The fifth instruction finishes in cycle 9.">
<figcaption><b>Figure 23.1</b> Five independent instructions. Read a row to follow one instruction. Read a column to see what the processor does in one cycle.</figcaption>
</figure>

One instruction still takes five cycles. This is its **latency**, and pipelining makes it worse, not better, as you will see in a moment. But after the start, one instruction *finishes* in every cycle. This is the **throughput**, and programs with millions of instructions care only about this. *n* instructions without any trouble need

$$n + 4\ \text{cycles}$$

The 4 cycles at the beginning are needed to fill the pipeline. For a million instructions, nobody notices them.

### Not five times as fast

How long is a cycle now? Use the delays of Table 22.4. Each stage begins at a register (40 ps) and ends at one (50 ps).

- IF: 40 + 200 + 50 = 290 ps.
- ID: 40 + 100 + 50 = 190 ps.
- EX: 40 + 30 + 120 + 50 = 240 ps for a sum. A branch must also choose the next PC: 40 + 30 + 120 + 20 + 30 + 50 = 290 ps.
- MEM: 40 + 200 + 50 = 290 ps.
- WB: 40 + 30 + 60 = 130 ps.

<figure>
<img src="../figures/fig23-2.svg" width="680" alt="Five stages inside a cycle of 290 ps. IF: 290 ps, full. ID: 190. EX for a sum: 240, for a branch 290, full. MEM: 290, full. WB: 130. In every stage, the registers at both ends take a part of the time.">
<figcaption><b>Figure 23.2</b> The five stages inside one cycle. IF, MEM, and EX with a branch fill it, and the others wait. The filled parts belong to the registers and are paid in every stage.</figcaption>
</figure>

The slowest stage sets the clock: 290 ps. That is 750 / 290 = 2.6 times as fast, not 5. And a single instruction now takes 5 × 290 = 1,450 ps, almost twice as long as before. You met both reasons in Section 22.6. The stages are not equally long, and each one pays 90 ps for its registers. If the clock pays 90 ps, no number of stages can bring the cycle below 90 ps.

Compare this with the multi-cycle processor of Section 22.6. It has the same steps and nearly the same clock. But it lets one instruction finish before the next one starts, so it needed almost 4 cycles for each. The pipeline uses the same parts *at the same time*. This is the whole trick.

### Check yourself

1. A program has 1,000 instructions without any trouble. How many cycles does it need, with 5 stages and with 8?
2. A factory line has the steps 20 s, 30 s, and 25 s. How often does a finished piece leave it? How long does one piece take, if all steps move together?

<details><summary>Answers</summary>

1. 1,000 + 4 = 1,004, and 1,000 + 7 = 1,007. The number of cycles hardly changes. The gain of 8 stages must come from the shorter cycle.
2. Every 30 s, the time of the slowest step. One piece takes 3 × 30 = 90 s, longer than 20 + 30 + 25 = 75 s. The latency gets worse, and the throughput gets better.

</details>

## 23.2 The pipelined datapath

### Registers between the stages

Take Figure 22.1 and draw four lines through it. Wherever a wire crosses a line, a register is needed. The registers of one line together are a **pipeline register**. It has the names of its two neighbors, such as IF/ID.

<figure>
<img src="../figures/fig23-3.svg" width="680" alt="The datapath in five stages: fetch, decode and register read, execute, memory, write back. Four pipeline registers stand between them. The number of the destination register and the control signals travel with each instruction.">
<figcaption><b>Figure 23.3</b> The datapath in five stages, simplified: the constant and the next PC are not drawn. The register file appears twice, because it is read in ID and written in WB.</figcaption>
</figure>

One mistake is so easy that nearly everybody makes it once. In WB, the value goes back to the register file. To *which* register? If you take the number `rd` from the instruction in ID, you get the wrong one, because the instruction in ID is a different one, three places younger. So `rd` must travel along with its instruction through all the stages. The same holds for the control signals. The rule is: **everything that a later stage needs must travel in the pipeline registers.**

It helps to look into the pipeline registers once. Here is what they contain in cycle 5 of Figure 23.1, if the five instructions are `lw x5, 8(x10)`, `add x6, x10, x11`, `sub x7, x10, x11`, `or x28, x10, x11`, and `sw x29, 0(x10)`, and `x10` = 1024, `x11` = 3, and the loaded word is 99:

| register | belongs to | values | `rd` | what is still to do |
|---|---|---|---|---|
| IF/ID | `or` | the instruction word, its PC | - | everything |
| ID/EX | `sub` | 1024 and 3 | `x7` | subtract, write |
| EX/MEM | `add` | 1027 | `x6` | write |
| MEM/WB | `lw` | 99 | `x5` | write |

Figure 23.4 shows the same moment as a picture.

<figure>
<img src="../figures/fig23-4.svg" width="680" alt="The pipeline in cycle 5. The store sw is in IF, the instruction or in ID, sub in EX, add in MEM, and lw in WB. The register IF/ID holds the instruction word of or. ID/EX holds 1024, 3, and x7 for sub. EX/MEM holds 1027 and x6 for add. MEM/WB holds 99 and x5 for lw. The value 99 and the number x5 go back together to the registers.">
<figcaption><b>Figure 23.4</b> The pipeline in cycle 5. Between two stages stands a pipeline register with the values and the number <code>rd</code> of the instruction on its right.</figcaption>
</figure>

The store has no line yet, because it is just being fetched. Three numbers `rd` are on the way, and a fourth, `x28`, is still inside the instruction word of `or`. Only the last one may go to the register file in this cycle.

What does it cost? We count about 360 bits: the PC and the instruction after IF; two values, a constant, a PC, and some small fields after ID; and so on. The architectural registers have 992 bits. So the pipeline adds about a third to the flip-flops, and they switch in every cycle. Pipelining is not free, but it is cheap compared with a second processor.

### Why RISC-V fits

Not every instruction set can be cut like this. Three properties of RISC-V help:

- All basic instructions have 32 bits. So IF knows where the next instruction starts before anybody has decoded this one. On x86, an instruction has 1 to 15 bytes, and finding the boundaries is a problem of its own.
- The register numbers stand at fixed places. So ID can read the registers while it decodes.
- Only loads and stores use memory, and they do it once. An x86 instruction may load, add, and store. Processors for x86 cut such instructions into smaller steps first (Chapter 24).

The compressed instructions of RISC-V (Section 10.6) weaken the first point a little. With them, an instruction has 2 or 4 bytes, and its first two bits tell which.

### Two uses of the register file

In cycle 5 of Figure 23.1, the first instruction writes a register, and the fourth one reads two. If it is the same register, which value does the fourth one get? This is a choice of the designer. Many designs make sure that it gets the *new* value. Either the write happens in the first half of the cycle and the read in the second, or a multiplexer at the read port passes the new value on. With our delays, the first way needs 2 × (100 + 50) = 300 ps, a little more than our cycle, so we take the multiplexer. In this chapter, we always assume that the new value is read.

A hazard of this kind, where two instructions want the same part in the same cycle, is a **structural hazard**. With one memory for instructions and data, every load would block a fetch. That is why the caches next to a core are separate. A divider that needs 30 cycles is another example. While it works, the next division must wait. Structural hazards can always be bought away with more hardware, and designers keep those that are rare.

### Check yourself

1. In Figure 23.1, which instruction reads the instruction memory in cycle 4, and which one reads the data memory?
2. Someone forgets to pass the signal `write_mem` through ID/EX and EX/MEM, and connects it from ID directly to the data memory. What happens in the program `sw`, `add`, `add`?

<details><summary>Answers</summary>

1. `or x28` is in IF, and `lw x5` is in MEM. Two different instructions need a memory in the same cycle.
2. When `sw` is in ID, the memory is told to write, but the address and the value come from the instruction in MEM, two places older. So a wrong word is written, or none if the pipeline was empty. When `sw` itself arrives in MEM, the signal comes from the second `add`, and is 0. The store is lost.

</details>

## 23.3 Data hazards

### A value that is not there yet

```asm
add  x5, x6, x7
sub  x8, x5, x9
```

`add` writes `x5` in WB, in cycle 5. `sub` reads its registers in ID, in cycle 3. It would get the old `x5`, and the program would calculate nonsense. The program is right. The machine breaks the promise that instructions seem to run one after another. This is a **data hazard**.

The simplest answer is to wait. `sub` stays in ID, and the instruction behind it stays in IF, until `add` is in WB. Such a wait is a **stall**. In the empty places, *bubbles* move through the pipeline: instructions that write nothing. To build this, the PC and IF/ID must be able to keep their values for one more cycle, so that the same two instructions stay where they are. At the same time, ID/EX receives control signals that are all 0. That is the bubble. Here `sub` waits in ID for 2 cycles. Figure 23.5 shows the stages during this time.

<figure>
<img src="../figures/fig23-5.svg" width="680" alt="The stages in cycles 3 to 6. Cycle 3: sub in ID, add in EX. Cycle 4: sub still in ID, a bubble in EX, add in MEM. Cycle 5: sub still in ID, bubbles in EX and MEM, add in WB. Cycle 6: sub in EX, bubbles in MEM and WB. The instruction behind sub waits in IF until cycle 5 and is in ID in cycle 6.">
<figcaption><b>Figure 23.5</b> A stall without forwarding. Read a row to see the whole pipeline in one cycle. While <code>add</code> moves on, <code>sub</code> stays, and bubbles fill the gap between them.</figcaption>
</figure>

How do two instructions depend on each other? There are three ways, and people use short names for them:

| name | first, then | example | a problem here? |
|---|---|---|---|
| **RAW**, read after write | write, read | `add x5,…` then `sub x8,x5,…` | yes |
| **WAR**, write after read | read, write | `add x8,x5,…` then `sub x5,…` | no |
| **WAW**, write after write | write, write | `add x5,…` then `sub x5,…` | no |

Only RAW carries a value from one instruction to the next. It is a true dependence. The other two exist only because both use the same *name* for different values. Our pipeline reads early, writes late, and keeps the order, so they cannot hurt. As soon as instructions may overtake each other, they come back (Chapter 36).

### Forwarding

Look again. In cycle 5, the sum is written. But it *exists* at the end of cycle 3, when `add` leaves EX. And `sub` does not really need it in ID. It needs it at the start of its own EX, in cycle 4. The value is there in time, only in the wrong place.

So one builds a shortcut: from the pipeline registers behind EX and MEM, wires lead back to the inputs of the ALU, with a multiplexer in front. This is **forwarding**, also called *bypassing*.

<figure>
<img src="../figures/fig23-6.svg" width="680" alt="Two cases of forwarding. A sum goes from the end of EX directly to the start of EX of the next instruction, without a stall. A loaded value exists only at the end of MEM, so the next instruction must wait one cycle in ID.">
<figcaption><b>Figure 23.6</b> Forwarding goes forward in time: from the end of a cycle to the start of the next. For a loaded value, this is only possible after a stall.</figcaption>
</figure>

An arrow in such a drawing may never point back to an earlier cycle. Use this as a test for any idea.

A small circuit compares register numbers and sets the multiplexers. We do not print it here. It is a homework exercise in many courses, and finding its special cases is the best part. But you can find them on paper: What if two older instructions both write the register? What if the register is `x0`? What if the older instruction writes nothing at all, such as a store?

### Loads

A loaded value exists only at the end of MEM. The next instruction needs it at the start of its EX, which is the *same* cycle. No wire can go back in time. So one stall remains: the **load-use** delay.

Unless there is something useful to do. If the compiler finds an independent instruction, it puts it between the load and its user. This is called **scheduling**. How well does it work? We counted in the three programs of Lab 22, with GCC 15 at `-O2`:

| | loads | followed directly by a user |
|---|---|---|
| with scheduling | 52,779 | 14,957 (28%) |
| without (`-fno-schedule-insns` and `-fno-schedule-insns2`) | 52,788 | 36,745 (70%) |

The compiler removes more than half of these stalls, at no cost in hardware. For this, it must know the pipeline. The option `-mtune` tells GCC which one to expect.

### Check yourself

1. In which cycles do these instructions stand in EX, with forwarding? `lw x5, 0(x10)`; `lw x6, 0(x5)`; `add x7, x5, x6`.
2. Why does WAW not matter in our pipeline? Imagine a multiplier that needs 4 cycles in EX, while other instructions pass by. Does it matter now?

<details><summary>Answers</summary>

1. The first is in EX in cycle 3. The second needs `x5`: one stall, EX in cycle 5. The third needs `x6`: one stall, EX in cycle 7. This is what walking through a linked list looks like (Section 16.4).
2. All instructions write in WB, and in order. So the later write is always the last one. With the slow multiplier, `mul x5,…` could write *after* a later `add x5,…` and leave an old value in the register. The hardware must then stop the `add` or cancel the first write.

</details>

## 23.4 Control hazards

### Which instruction comes next?

A branch compares its registers in EX. Until then, two more instructions have been fetched. Which ones? The hardware must fetch something, and so it guesses. The simplest guess is PC + 4: *not taken*. If the guess is right, nothing is lost. If it is wrong, the two young instructions must disappear. Their control signals are set to 0, so that they become bubbles. This is a **flush**. They have changed no state, because writes happen late. This is one more advantage of late writes.

```text
cycle            1    2    3    4    5    6    7    8
beq (taken)      IF   ID   EX   MEM  WB
pc + 4                IF   ID   -
pc + 8                     IF   -
the target                      IF   ID   EX   MEM  WB
```

A taken branch costs 2 cycles here. A jump costs the same, if it waits until EX. How often does this happen? In our programs, 61% of the branches are taken, because loops jump back. Together with the jumps, 12.1% of all instructions change the path. So each instruction pays 0.121 × 2 = 0.24 cycles on average. With forwarding, that is the largest loss in this pipeline.

### An earlier decision

Can the branch be decided in ID? Then only one instruction is lost. This needs a comparator and the target adder in ID, and the registers earlier. A sum from the instruction before is not ready then: one more stall, or two after a load.

We measured both designs with the simulator of Lab 23:

**Table 23.1** Three pipelines, 500,915 instructions of three programs. These small programs have more shifts and fewer loads than large ones.

| | stalls | lost after jumps | cycles | CPI |
|---|---|---|---|---|
| no forwarding, branches in EX | 300,996 | 121,574 | 923,497 | 1.84 |
| forwarding, branches in EX | 14,957 | 121,574 | 637,458 | 1.27 |
| forwarding, branches in ID | 38,199 | 60,787 | 599,913 | 1.20 |

First, look at forwarding: it removes 95% of the stalls. Hardly any other idea in this book gives so much for a few multiplexers.

The early decision wins 6% of the cycles. Is it the better design? Calculate the clock. In ID, the branch now needs: 40 for the register, 100 to read, 30 for the forwarding multiplexer, a comparison, 20 + 30 to choose the PC, and 50. `beq` needs only a test for equal bits, perhaps 40 ps (our assumption). That makes 310 ps, and it would be fine. But `blt` needs to know which number is *smaller*. That is a subtraction, 120 ps, and makes 390 ps. With forwarding, a value from EX/MEM needs 40 + 30 + 30 + 120 + 20 + 30 + 50 = 320 ps on its way through EX to the next PC.

There is a second way into EX, from MEM/WB, and it is easy to forget. This value would first pass the multiplexer that chooses between the result of the ALU and the loaded word: 350 ps. So we move this multiplexer to the end of MEM. Then MEM needs 40 + 200 + 30 + 50 = 320 ps, and both stages fit. (Without the move, a cycle has 350 ps and an instruction needs 445 ps, only 5% less than in the last row of the table.) So:

| | CPI | cycle | time per instruction |
|---|---|---|---|
| single cycle (Section 22.5) | 1 | 750 ps | 750 ps |
| no forwarding, branches in EX | 1.84 | 290 ps | 535 ps |
| forwarding, branches in EX | 1.27 | 320 ps | **407 ps** |
| forwarding, branches in ID | 1.20 | 390 ps | 467 ps |

Figure 23.7 puts both tables together.

<figure>
<img src="../figures/fig23-7.svg" width="680" alt="Cycles per instruction in three pipelines. Without forwarding, branches in EX: 1 plus 0.60 for stalls plus 0.24 after jumps, 1.84; with 290 ps, 535 ps per instruction. With forwarding, branches in EX: 1 plus 0.03 plus 0.24, 1.27; with 320 ps, 407 ps. With forwarding, branches in ID: 1 plus 0.08 plus 0.12, 1.20; with 390 ps, 467 ps.">
<figcaption><b>Figure 23.7</b> Where the cycles go in the three pipelines, and what the clock makes of them. The early decision saves cycles, and it loses more through the longer clock.</figcaption>
</figure>

The design with the best CPI is not the fastest. And the whole effort gives a factor of 750 / 407 = 1.84 over the single-cycle processor. That is a good result, and it is far from 5.

This little table has a history. The early MIPS processors calculated the target in the second stage and checked the condition in the first half of the third. The next access to the instruction cache began in the middle of a cycle, so only one cycle was lost. Half a cycle is short for a subtraction. This fits their instruction set: it has branches only for *equal*, *not equal*, and comparisons with zero. For *a* < *b*, a program needs two instructions. RISC-V has `blt` and gives up the early decision. Its designers expected that branches would be *predicted* anyway.

### A better guess

The other way is to guess better. If the processor remembers what each branch did the last time, it is right in nine cases of ten or more. Then a branch costs almost nothing, no matter where it is decided. Every fast processor does this, and Chapter 35 shows how. A few rules work without any memory. The RISC-V manual asks compilers to arrange code so that a backward branch is likely to be taken, and a forward one likely not. A simple processor can use this as its guess.

There was a third way. In the first MIPS processors, the instruction *after* a branch was always executed, taken or not. This **delay slot** made the lost cycle useful, if the compiler found something to put there. It was clever for one pipeline with one lost cycle. Then processors became deeper and faster, and the promise stayed in the instruction set, where every later design had to imitate it. RISC-V has no delay slots, and its manual says so explicitly. The lesson is worth more than the example: *do not write a detail of today's pipeline into an instruction set.*

### Check yourself

1. In the table of the lost cycles, why have the two flushed instructions changed neither a register nor the memory?
2. A loop with a branch at its end runs 1,000 times. The processor always guesses *not taken* and decides in EX. How many cycles are lost? And if it guesses *taken* for backward branches, and knows the target in ID?

<details><summary>Answers</summary>

1. When the branch is in EX, they are in ID and IF. Memory is written in MEM and registers in WB, and they never arrive there with their write signals set.
2. The branch is taken 999 times: 1,998 cycles. With the better guess, a correct prediction still loses 1 cycle, because the target is known only after ID: 999. At the last round, the guess is wrong: 2. Together about 1,001. To lose nothing at all, one must know the target already in IF. That needs a table of targets (Chapter 35).

</details>

## 23.5 Counting cycles

### A method

Questions of this kind are in every exam and in many interviews, and in practice, people use the same method to understand a hot loop. Do not draw boxes if you do not have to. Write down for each instruction the cycle in which it is in EX:

1. The first instruction is in EX in cycle 3.
2. Each next instruction: 1 more than the one before.
3. Plus the lost cycles if the one before was a taken branch or a jump.
4. But not before its registers are ready. With forwarding, a result is ready one cycle after the EX of its producer, and a loaded value two cycles after.
5. The total is the last EX cycle + 2, for MEM and WB.

Try it with a loop that adds up a list of numbers, with forwarding and branches in EX:

| | instruction | EX in the first round | why |
|---|---|---|---|
| 1 | `loop: lw x5, 0(x10)` | 3 | the first |
| 2 | `add x6, x6, x5` | 5 | `x5` is ready in cycle 5: one stall |
| 3 | `addi x10, x10, 4` | 6 | |
| 4 | `bne x10, x11, loop` | 7 | |
| 1 | `lw` of the second round | 10 | two cycles lost |

One round takes 10 - 3 = 7 cycles for 4 instructions. Now improve it. Put `addi` between `lw` and `add`. The stall disappears: 6 cycles. Then **unroll** the loop, so that one round adds four numbers with four loads, four adds, one `addi`, and one `bne`. If all loads stand before the adds, there is no stall. A round takes 10 + 2 = 12 cycles for four numbers: 3 for each in place of 7. Figure 23.8 shows the three versions. The compiler knows both tricks. The hardware did not change at all.

<figure>
<img src="../figures/fig23-8.svg" width="680" alt="One round of three loops, cycle by cycle in EX. As written: lw, stall, add, addi, bne, two lost cycles: 7 cycles for one number. With addi between lw and add: lw, addi, add, bne, two lost: 6 cycles for one number. Unrolled: four lw, four add, addi, bne, two lost: 12 cycles for four numbers, 3 for each.">
<figcaption><b>Figure 23.8</b> One round of the three loops. A better order fills the stall, and unrolling pays for <code>addi</code>, <code>bne</code>, and the two lost cycles only once for four numbers.</figcaption>
</figure>

The other direction is just as useful: from a measurement to a cause. Suppose a program with our mix has a CPI of 1.6 on this pipeline. Ideal is 1. Taken branches and jumps cost 0.24, and stalls after loads can cost at most 0.105, one for each load. That explains 1.35. The rest, 0.25, must come from something else, probably the memory. Writing down such a list, with the largest entry first, is called a **CPI stack**. It tells you what is worth improving, and it is the first picture that performance teams draw for a new processor.

In practice, you count a loop by hand only for places in which a program spends its time (Section 16.2). On a large processor, it is not enough to count like this, because several instructions run at once. There, you ask a tool such as `llvm-mca` (Section 16.4). But you can only judge its answer if you know what it counts.

### In a simulator

Because each instruction needs only what happened before, the method fits into a few lines of C. Your simulator already knows the instructions in order. A **timing model** listens to it and keeps a small table: for each register, the cycle in which its value is ready. This is Lab 23.

The model has no wires and no stages, and still it gives the exact number of cycles. We checked this with a second program that moves each instruction from stage to stage, cycle by cycle. Both agree on all tests, also on the 500,915 instructions above. Two different ways to the same number are worth more than one way with twice the care.

### What is missing

A real processor with five stages would be slower than our model says. In the model, each memory access takes one cycle. In reality, a value may be in a cache or not, and a miss costs from ten to some hundred cycles. In many programs, this loss is larger than all the hazards of this chapter. Part VI adds it.

### Check yourself

1. Count the cycles of one round, with forwarding and branches in EX: `loop: lw x5,0(x10)`; `sw x5,0(x11)`; `addi x10,x10,4`; `addi x11,x11,4`; `bne x10,x12,loop`. Assume that a store needs its value at the start of EX.
2. Can a better order remove the stall?

<details><summary>Answers</summary>

1. `lw` 3, `sw` 5 (one stall), 6, 7, `bne` 8, the next `lw` 11. So 8 cycles.
2. Yes. Move `addi x10,x10,4` between the load and the store. The store does not use `x10`. Then a round takes 7 cycles. (Many processors also forward the value directly to MEM, where a store really needs it. Then there is no stall in the first place.)

</details>

## 23.6 Depth

### More stages

If five stages are good, are ten better? Each stage would have less work, and the clock would be faster. Two things push back. The registers cost the same 90 ps in each stage. And more stages lie between the fetch of a branch and its decision, so a wrong guess costs more.

Put both into a small model. The logic of the whole path is 750 - 40 - 60 = 650 ps. With *s* equal stages, a cycle takes 650/*s* + 90 ps. If a jump loses *s* - 3 cycles (2 for our five stages) and a part *h* of the instructions pays this price, the time per instruction is

```math
T(s) = \left(\frac{650}{s} + 90\right) \times \left(1 + h\,(s - 3)\right)
```

<figure>
<img src="../figures/fig23-9.svg" width="680" alt="The model of Section 23.6: time per instruction against the number of stages. If every jump costs all stages before the execution, the best depth is 6 stages with 270 ps. If nine of ten jumps are predicted correctly, the best is 19 stages with 162 ps, but the curve is nearly flat from 12 to 30.">
<figcaption><b>Figure 23.9</b> The model for our programs. Upper curve: every taken jump pays, <i>h</i> = 0.121. Lower curve: nine of ten branches and jumps are predicted correctly, <i>h</i> = 0.0191.</figcaption>
</figure>

Without prediction, 6 stages are best, and more make it *worse*. With a prediction, a branch that is *not* taken can be guessed wrong, too. So now all branches and jumps count, 19.1% of the instructions, and a tenth of them pays. The best number is 19. The curve is flat there: with 12 stages, the time is only 4% longer. The model is rough. Real logic cannot be cut into equal pieces, and other hazards grow with the depth, too. But it explains two facts: small processors without prediction have 2 to 5 stages, and deep pipelines came only after good predictors.

### The race, and its end

Around the year 2000, the clock frequency sold computers. The Pentium 4 of 2000 had 20 stages in its main loop, and the version of 2004 had 31 (both counted from the fetch of decoded instructions, not from the beginning). Studies at that time supported this. For performance alone, researchers at IBM found an optimum at 22 stages in their simulations. Our small model gives 19, which is close, and partly luck.

Then the same researchers, Allan Hartstein and Thomas Puzak, asked a different question: what is best if *power* counts as well? In 2003, their answer was 7 stages, or about 8 if each program is looked at alone. Three times fewer! The reason is simple. A deeper pipeline has more flip-flops, and all of them switch more often. The answer depends on how one weighs speed against power. They used speed³ per watt. With speed per watt, and even with speed² per watt, no pipeline at all would be best. And they say plainly that the result moves with their assumptions about the number of flip-flops.

History agreed with the second paper. The Pentium 4 became too hot, and Intel went back to a shorter pipeline in 2006. Today, large processors have a depth between these numbers, and they gain their speed by starting several instructions per cycle (Chapter 36).

For small chips, the calculation is the opposite. The Cortex-M0+ of Arm has 2 stages, and so has Ibex, an open RISC-V core for security chips, with a third as an option. At 50 MHz, a cycle lasts 20,000 ps. Nobody needs to cut 650 ps of logic into pieces. Few stages mean few flip-flops, few lost cycles, and a short reaction time.

Figure 23.10 puts the numbers of this section on one axis.

<figure>
<img src="../figures/fig23-10.svg" width="680" alt="An axis for the number of stages from 0 to 32. Above, real processors: Cortex-M0+ and Ibex 2, the pipeline of this chapter 5, Pentium 4 of 2000 with 20, of 2004 with 31. Below, calculated best depths: our model without prediction 6, the study of 2003 with speed and power 7, our model with prediction 19, the IBM study for speed alone 22.">
<figcaption><b>Figure 23.10</b> Depths of real processors, and depths that a calculation found best. If power counts, the best depth in the IBM study falls from 22 to 7.</figcaption>
</figure>

### Check yourself

1. Why does the time per instruction not go to zero for very many stages, even with a perfect prediction?
2. A new predictor halves the number of wrong guesses. Should the next processor have a deeper pipeline?

<details><summary>Answers</summary>

1. The registers remain: 90 ps per cycle. With *h* = 0, *T* approaches 90 ps.
2. If only speed counts, yes: the best depth grows. But the flat curve says that the gain is small, and power says no. One would rather keep the depth and enjoy the fewer lost cycles.

</details>

## 23.7 Traps in a pipeline

### Who came first?

```asm
lw   x5, 0(x6)        # the address is not allowed: a page fault
add  x7, x7, x7
.word 0               # not an instruction
```

The load finds its error in MEM, in cycle 4. The illegal word is discovered in ID, also in cycle 4. With a different distance, the illegal instruction could even be found *before* the error of the load. But the program must see the load first. And when the operating system has loaded the page (Section 12.1), the program must continue at the load, as if nothing had happened. So `add` must not have changed `x7`, or it would be doubled twice.

A trap is **precise** if the state is exactly this: all instructions before the guilty one have finished, and the guilty one and everything after it have done nothing. A pipeline can keep this promise with a simple rule. An error does not start the trap at once. It travels with its instruction, as a mark in the pipeline registers. The marks arrive at the last stage in program order. There, the first one wins. Everything behind it is flushed, and `mepc` gets the PC that traveled along.

Figure 23.11 shows this for the example.

<figure>
<img src="../figures/fig23-11.svg" width="680" alt="Three instructions. The load finds a page fault in MEM in cycle 4. The illegal word is found in ID, also in cycle 4. Both marks travel on. In cycle 5, the load reaches WB first, so its error starts the trap. The add in MEM and the illegal word in EX are flushed.">
<figcaption><b>Figure 23.11</b> Two errors in the same cycle. Each travels as a mark with its instruction. The older instruction reaches the last stage first, so its error starts the trap.</figcaption>
</figure>

One case needs care. A store changes the memory in MEM, one stage before the last. So it may write only if neither it nor any older instruction has a mark.

You see how useful two old rules are: *write late*, and *let everything travel with its instruction*. An interrupt from outside belongs to no instruction. So the hardware chooses one and lets it carry the mark.

Two more kinds of instructions need care. A write to a CSR may change the meaning of the instructions behind it, for example whether interrupts are allowed. And `fence.i` says that the code itself has changed (Section 10.9). In both cases, the simple answer is a flush: throw away everything younger and fetch it again. These instructions are rare, so the price does not matter. The errors that come from *not* doing it are among the hardest to find.

### The price of precision

Some fast processors of the past gave up this promise for floating-point instructions. They finished in any order, and after an error, one knew only roughly where it had happened. Programmers hated it, and virtual memory cannot work this way for loads. Today, all general processors have precise traps, even those that execute hundreds of instructions at once. They do the work in any order, but they *commit* the results in program order, one after the other. The rule of this section is the seed of that idea (Chapter 36).

### Check yourself

1. In the example above, what are `mepc` and `x7` in the trap handler?
2. A store is in MEM and the instruction before it is in WB, with a mark for an error. What must happen to the store?

<details><summary>Answers</summary>

1. `mepc` is the address of the load. `x7` has its old value.
2. It must not write. This is why a design should decide about the trap *before* the memory changes, in MEM at the latest: a store that has left cannot be taken back. In our five stages, all errors are known at the end of MEM, and a store may only write if nothing older has a mark.

</details>

## Summary

- A pipeline lets instructions overlap. The latency of one stays the same or grows. The throughput approaches one instruction per cycle.
- The slowest stage and the registers set the clock. Our five stages are 1.84 times as fast as a single cycle, not 5 times.
- Everything that a later stage needs travels with its instruction.
- A value that is not ready causes a stall. Forwarding removes 95% of the stalls in our programs. One cycle remains after a load, and the compiler removes many of these.
- A wrong guess at a branch costs all instructions fetched since. The largest part of the remaining loss comes from here.
- The best depth depends on the prediction of branches, and on whether power counts.
- Traps are precise because errors wait for the last stage, and because all writes are late.

This chapter leaves out the Verilog of the pipeline and of the forwarding unit, the full list of exceptions by stage, other ways to draw a pipeline and other conventions for counting stalls that you will meet in textbooks, pipelines with units of different length, and the art of scheduling a loop by hand (Chapter 24).

## Lab 23. A clock for your simulator

In this lab, you add time to the simulator of Lab 22. After each finished instruction, it calls your function `pipe_step`. You count the cycles of three pipelines, which `pipe.h` describes exactly. The files are in [lab-23.zip](https://leorium.com/arch/downloads/lab-23.zip).

1. **Predictions.** Fill in `predict.h`.
2. **Small programs.** Write the three functions of `pipe.h`. Eighteen short programs test one rule each. Start with `STALL`, then `FORWARD`, then `EARLY`.
3. **Random and whole programs.** Eight random programs mix everything. Then the three programs of Lab 22 must give the exact cycles of Table 23.1.
4. **A better order.** In `order.h`, you find ten instructions that stall three times. Put them in a different order. The result must stay the same, and nothing may stall.

Run the tests with `sh run.sh`. At the start, 2 of 37 checks pass.

Then one task without a test. Choose a loop from your own code. Compile it for RV32I, and count one round on paper. Check it with your model. If the numbers differ, find out which of the two is wrong, and write it down in three sentences.

<details><summary>Hints</summary>

- The tests compare stalls and lost cycles separately, not only their sum.
- One number is enough to describe the past of the pipeline: the cycle in which the last instruction was in EX. The table `ready` describes the registers.
- Take the program "a load and its user" and write down the EX cycles for each pipeline by hand first.
- The decoder sets `rs1` and `rs2` to 0 if an instruction does not use them. In hardware, nobody does this for you: `lui` has bits at the place of `rs1`, and a careless pipeline waits for a register that nobody needs.
- In `EARLY`, a branch needs its values one cycle earlier than other instructions. This is the same as if they were ready one cycle later.
- `x0` is always ready.

</details>

## Quiz 23

Allow 50 minutes, on paper, without a computer. Questions 9 to 12 are of the kind that a graduate course asks. Unless a question says something else, use the pipeline with forwarding and branches in EX.

1. What do latency and throughput mean? Which one does pipelining improve?
2. How many cycles do 50 independent instructions need in a pipeline with 5 stages?
3. Name the dependence (RAW, WAR, WAW) in each pair: (a) `add x5,x6,x7`; `add x6,x8,x9`. (b) `lw x5,0(x6)`; `addi x5,x0,1`. (c) `lw x5,0(x6)`; `sw x5,4(x6)`.
4. Why must the number `rd` travel through the pipeline registers?
5. Count the cycles: `lw x5,0(x10)`; `lw x6,4(x10)`; `add x7,x5,x6`; `sw x7,8(x10)`.
6. The same code without forwarding. How many cycles?
7. A pipeline has the stages 200, 300, 250, and 250 ps, including the registers. What is the cycle? Someone splits the second stage into two of 170 ps. What is the cycle now, and what may become worse?
8. Why does a flush not damage the state of the processor?
9. A program has 20% loads, 10% stores, 15% branches, and 55% arithmetic. 30% of the loads are followed directly by a user, and 60% of the branches are taken. (a) Calculate the CPI. (b) A predictor is right for 90% of all branches, and then nothing is lost. A wrong prediction costs 2 cycles. What is the CPI now? (c) The predictor makes the cycle 5% longer. Is it worth it? (d) From which rate of correct predictions on is it worth it?
10. A company wants to split EX into two stages, EX1 and EX2. The cycle becomes 15% shorter. (a) What happens to `add x5,x6,x7`; `sub x8,x5,x9`? (b) A quarter of all instructions need the result of the arithmetic instruction directly before them. All other losses together are 0.27 cycles per instruction before, and 0.40 after the change. Which design is faster? (c) An engineer finds that some results, such as `and` and `or`, are ready after EX1. What does this give, and what does it cost?
11. Two instructions follow each other: `sw x5,0(x6)` and `lw x7,0(x8)`. The hardware does not know whether `x6` and `x8` are the same address. (a) Why is this no hazard in our pipeline? (b) A new design puts a *store buffer* behind MEM. A store waits there until the memory is free. What must a load do now? (c) Compare this with forwarding of registers. What makes it harder? (d) What could a program with several cores notice?
12. You review a design in which the trap is started in the stage where the error is found, because "it is faster". (a) Construct a program of two instructions in which this gives a wrong result. (b) The author answers: "Then let us forbid this case in the manual." What do you say? (c) What is the smallest change that repairs the design, and what does it cost?

<details><summary>Answers</summary>

1. Latency is the time from the start to the end of one instruction. Throughput is the number of instructions finished per time. Pipelining improves the throughput. The latency gets a little worse, because of the registers.
2. 50 + 4 = 54.
3. (a) WAR on `x6`. (b) WAW on `x5`. (c) RAW on `x5`.
4. The write happens in WB. At that time, the instruction in ID, whose `rd` one could read directly, is a different one.
5. EX in the cycles 3, 4, 6, 7. The `add` waits one cycle for `x6`. 7 + 2 = 9 cycles.
6. A value can be used in EX three cycles after the EX of its producer. `lw` 3, `lw` 4, `add` 7 (it waits for `x6`), `sw` 10. 10 + 2 = 12 cycles.
7. 300 ps. After the split, the slowest stage has 250 ps. The branch may be decided one stage later, or a value may be ready one stage later, so the CPI grows.
8. The flushed instructions are in stages before MEM and WB. Only these two stages change the memory and the registers.
9. (a) 1 + 0.20 × 0.30 × 1 + 0.15 × 0.60 × 2 = 1 + 0.06 + 0.18 = 1.24. (b) 1 + 0.06 + 0.15 × 0.10 × 2 = 1.09. (c) 1.09 × 1.05 = 1.145 is smaller than 1.24. Yes, 8% faster. (d) 1.24 / 1.05 = 1.181 is the largest acceptable CPI. That leaves 0.121 for branches: 0.30 × (1 - *p*) = 0.121, so *p* = 60%. Guessing "not taken" is right for 40%.
10. (a) The sum is ready one cycle later, so `sub` stalls for one cycle. (b) Before: 1.27 × 1 = 1.27. After: (1 + 0.25 + 0.40) × 0.85 = 1.40. The change makes it 10% slower. (c) Fewer stalls, if many of the results are simple ones. But the forwarding logic must know *when* each kind of result is ready, and there are more wires and multiplexers, in the path that was to become shorter.
11. (a) Both use the memory in MEM, in program order. The store has written before the load reads. (b) It must compare its address with those of all waiting stores, and take the value of the *youngest* older one that matches. (c) Addresses are 32 or 64 bits long, not 5. They are known only after EX. And they may overlap partly: a stored byte in a loaded word. (d) The store is not visible to other cores while it is in the buffer, but its own core sees it already. So two cores can disagree about the order. This is the reason for memory models (Chapter 43).
12. (a) `lw x5,0(x6)` with a page fault, and an illegal instruction directly behind it. The illegal instruction is found in ID in cycle 3, the page fault in MEM in cycle 4. The trap handler sees the wrong cause and the wrong `mepc`. (b) One cannot forbid it. A page fault is normal and depends on what the operating system has moved, not on the program. And the instruction behind it may not even be a real one, but the start of data after a jump that was not decided yet. (c) A mark with the cause travels in the pipeline registers to one fixed stage, which is the only place that starts traps. It costs a few flip-flops per stage and a few cycles for each trap, and traps are rare.

</details>

If you missed question 1, 2, or 7, read Section 23.1 again; for 3, 5, 6, and 10, Section 23.3; for 4, 23.2; for 8 and 9, 23.4; and for 11 and 12, 23.7.

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| pipeline | 管線 | stage | 階段 |
| latency | 延遲 | throughput | 吞吐量 |
| pipeline register | 管線暫存器 | bubble | 氣泡 |
| structural hazard | 結構危障 | data hazard | 資料危障 |
| control hazard | 控制危障 | stall | 停滯 |
| forwarding, bypassing | 前饋、旁路 | load-use delay | 載入使用延遲 |
| flush | 清除 | delay slot | 延遲槽 |
| instruction scheduling | 指令排程 | loop unrolling | 迴圈展開 |
| timing model | 時序模型 | precise trap | 精確陷阱 |

## References

1. James E. Smith and Andrew R. Pleszkun, "Implementing Precise Interrupts in Pipelined Processors", *IEEE Transactions on Computers* 37(5), 1988, pp. 562–573. [doi:10.1109/12.4607](https://doi.org/10.1109/12.4607). Worth reading in full. It explains the problem of Section 23.7 and several solutions that are still in use.
2. A. Hartstein and T. R. Puzak, "Optimum Power/Performance Pipeline Depth", *MICRO 2003*, pp. 117–125. [doi:10.1109/micro.2003.1253188](https://doi.org/10.1109/micro.2003.1253188). Worth reading in full. It starts from a formula of the kind in Section 23.6 and then tests it with simulations of 55 programs. Read how careful the authors are about the choice of the measure. Their model is about a large mainframe processor that starts several instructions per cycle, not about ours.
3. A. Hartstein and T. R. Puzak, "The Optimum Pipeline Depth for a Microprocessor", *ISCA 2002*, pp. 7–13. [doi:10.1109/isca.2002.1003557](https://doi.org/10.1109/isca.2002.1003557). The earlier study for performance alone.
4. RISC-V International, *The RISC-V Instruction Set Manual, Volume I: Unprivileged Architecture*, version 20260120, 2026. Chapter 2, "RV32I Base Integer Instruction Set", Section 2.5, "Control Transfer Instructions", pp. 30–33. The base has no delay slots, and what software may assume about backward branches.
5. lowRISC, [Ibex documentation, "Pipeline Details"](https://ibex-core.readthedocs.io/en/latest/03_reference/pipeline_details.html). The stages of Ibex.
6. Microchip, ["Arm Cortex-M0+ Pipeline"](https://developerhelp.microchip.com/xwiki/bin/view/products/mcu-mpu/32bit-mcu/sam/arm-cortex-m0/pipeline). The stages of the Cortex-M0+. Microchip is a company that builds chips with it.
