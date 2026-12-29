# Chapter 24. Microcode, long pipelines, and scheduling

The pipeline of Chapter 23 lives from one property of its instructions: each needs a single cycle to calculate. Real instructions are not so well-behaved. A division takes 20 cycles. A floating-point addition takes 4. And there are instruction sets with instructions that clear a whole block of memory.

There are three answers, and each one moves the work to another place. *Microcode* splits a large instruction into small steps inside the processor. *Long pipelines* let instructions of different lengths overlap, and the hardware must keep order. *Scheduling* leaves the order to the compiler. You find all three in every laptop.

By the end of this chapter, you can:

- write the microprogram of an instruction, and say why its registers must be right after each step
- explain why computers had microcode, why RISC removed it, and why your computer still has it
- calculate when each instruction of a floating-point program starts
- find the three conflicts that do not exist in a pipeline with five stages
- compare four ways to a precise state, and say when none of them is needed
- schedule a loop by hand, and say on which processors it is worth it

You need Chapters 12, 16, 22, and 23.

## 24.1 Control as a table

### One bus

Here is a small machine that is as cheap as possible. It has registers, an ALU, and a memory. But there are no separate wires between them. There is only one **bus**: 32 wires that go to every part. In each cycle, *one* part puts a value on the bus, and one or more parts take it.

The ALU needs two values at once. So it has two small registers in front, A and B, that keep what came over the bus before. The memory has a register MA for the address.

<figure>
<img src="../figures/fig24-1.svg" width="680" alt="Registers, the constant, A, B, the ALU, MA, and the memory all hang on one bus. A control store with four rows sends signals to all of them. In the third cycle, the ALU gives 0x80001008 to the bus and MA takes it.">
<figcaption><b>Figure 24.1</b> The machine with one bus, in the third cycle of a load. The active row of the control store sets all switches.</figcaption>
</figure>

How does this machine execute `lw x6, 8(x10)`? One transfer after the other:

**Table 24.1** The load as a sequence of steps, with 0x80001000 in `x10` and 35 in memory

| cycle | who gives | who takes | on the bus | then |
|---|---|---|---|---|
| 1 | register rs1 | A | 0x80001000 | next row |
| 2 | the constant | B | 8 | next row |
| 3 | ALU, A + B | MA | 0x80001008 | next row |
| 4 | memory | register rd | 35 | done |

This table is not only a description. It *is* the control of the machine. Write it into a small memory, one row per word. Then all the hardware needs is a counter that says which row is active. Each row is a **microinstruction**, the table is **microcode**, and the memory is the **control store**. Maurice Wilkes in Cambridge had this idea in 1951. The control, until then a tangle of gates, became something that one can write, read, and correct.

### The next row

One more register is needed: the **instruction register**. It keeps the instruction until its last row, because the rows need its register numbers, its constant, and its operation code. Four rows fetch it: PC to MA and A; memory to the instruction register; 4 to B; A + B to PC. (PC is one more place on the bus.)

The counter usually goes one row further. But some more cases are necessary:

- **Start.** The first rows are the same for all instructions: they fetch the instruction. Then a small table, with the operation code as its address, says where the rows of this instruction begin. This is the *dispatch*.
- **Wait.** If the memory is slow, the row stays active until the value has arrived.
- **End.** Back to the first row of the fetch.
- **Condition.** If the value on the bus is not 0, begin again with the first row of this instruction. Otherwise, end.

With the last one, an instruction can contain a *loop*. Here is one that writes 0 into many words. Register rd has the address, and rs1 the number of words:

**Table 24.2** `clear`: an instruction with a loop inside

| row | who gives | who takes | then |
|---|---|---|---|
| 0 | rd | MA and A | next |
| 1 | the constant 0 | memory | next |
| 2 | the constant 4 | B | next |
| 3 | ALU, A + B | rd | next |
| 4 | rs1 | A | next |
| 5 | the constant 1 | B | next |
| 6 | ALU, A - B | rs1 | row 0 if the bus is not 0, else done |

No new wire, no new gate: seven rows. This is the charm of microcode. A new instruction is a new text.

One detail is important. What if an interrupt comes after 500 of 1,000 words? One cannot wait for the end. An instruction that is half finished seems to contradict everything about precise traps (Section 23.7). But look at the registers. After each round, rd has the next address, and rs1 the number that *remains*. If the machine stops here and later starts the *same* instruction again, it simply continues. The progress is stored in registers that the program can see. The instruction `rep stosb` of x86 works like this until today. Figure 24.2 shows the registers at this moment.

<figure>
<img src="../figures/fig24-2.svg" width="680" alt="The instruction clear for 1,000 words from 0x80001000. At the start, rd has 0x80001000 and rs1 has 1000. After 500 rounds, half of the words are 0, rd has 0x800017d0, and rs1 has 500. Started again with these registers, it ends with rd 0x80001fa0 and rs1 0.">
<figcaption><b>Figure 24.2</b> <code>clear</code> with 1,000 words from address 0x80001000, interrupted after 500 rounds. The two registers say where to continue and how much remains.</figcaption>
</figure>

### The size of the table

How large is the control store? The simplest form contains everything: the address consists of the row (6 bits for 64 rows), the operation code (5 bits), and the two conditions "memory ready" and "zero". That is 13 bits, 8,192 words. Each has 11 bits for the switches (4 for the giver, 6 for the takers A, B, MA, rd, rs1, and memory, 1 for the ALU) and 6 bits for the next row: 139,264 bits. (The rows that fetch have two more takers, PC and the instruction register. We leave these few rows out here, as the lab does.)

Most of them are copies. The row "A takes rs1" is the same for all operation codes. So one leaves the operation code and the conditions out of the address, and lets a few gates find the next row. Two bits say how: the next one, dispatch, end, or "begin again if the bus is not 0". Beginning again uses the dispatch, so no row number has to be stored. Waiting needs no bit, since the counter simply stops while the memory is busy. Then 64 words with 11 + 2 bits are enough, plus 32 words with 6 bits for the dispatch: 1,024 bits. This is 136 times smaller.

There is a second choice. Our row has a field with 4 bits for "who gives", and a decoder makes one of ten signals from it. One could also store the ten signals directly. Wide rows with one bit for each switch are called **horizontal**. They need no decoder and allow several transfers at once. Narrow rows with encoded fields are called **vertical**. They save memory and cost time.

### Check yourself

1. How many cycles does `clear` need for 1,000 words, if the memory answers at once? How many of them write to memory?
2. Why may row 0 of `clear` give the value to MA and A at the same time, but no row can have two givers?
3. Someone changes `clear` so that it counts rs1 down first and writes the word at the end of the round. Is it still safe to interrupt after each *row*?

<details><summary>Answers</summary>

1. 7,000. 1,000 of them. This is the price of a single bus: six of seven cycles only move numbers.
2. Reading a wire does not disturb it. Two givers would pull it to 0 and 1 at the same time, a short circuit.
3. No, and neither is the original. Between rows 3 and 6, rd is already changed and rs1 is not. The machine may only look for interrupts between two rounds.

</details>

## 24.2 The rise and fall of microcode

### One instruction set, many machines

In 1964, IBM announced the System/360: a family of computers with very different prices that all ran the *same programs*. The small Model 30 had a datapath of 8 bits, and the large Model 65 had 64. How can both have the same instructions? Through microcode. On the Model 30, an addition with 32 bits was a loop over four bytes, with several microinstructions for each. The programmer noticed nothing but the time.

There was a second reason, the memory. The Model 30 read a microinstruction in 750 ns. Its main memory needed 1,500 ns for a single *byte* (in the faster of two versions), so 6,000 ns for a word. If fetching is the slowest thing, then one fetched instruction should do as much as possible. So instruction sets grew. The VAX of 1977 had instructions for polynomials and for the search in strings.

### What the measurements said

In 1984, Joel Emer and Douglas Clark of DEC published what a VAX-11/780 did all day. They had built a device that counted, for every address in the control store, how often it was used. An average instruction took 10.6 cycles. Of these, 7.3 were calculation inside the processor, 1.2 were the reads and writes themselves, and 2.1 were waiting for memory.

And the powerful instructions? As a lecture in Berkeley sums up the measurements, 20% of the instructions needed 60% of the microcode, and made up 0.2% of the time. The control store of a later model, the VAX 8800, had 16,384 words with 147 bits. This is 4.6 times as many bits as its cache of 64 KiB (without the tags). The most valuable place in the machine, small and fast memory, was full of programs that hardly ever ran.

Now compare a row of Table 24.1 with a RISC-V instruction. Both do one small thing. The idea of RISC can be told like this: *throw out the control store, and use the same fast memory as a cache for instructions.* Then the compiler writes the "microcode", for exactly this program, and the memory always contains what is needed now. And simple steps of equal length fit into a pipeline.

### Microcode today

Still, it is in your computer. A modern x86 processor translates instructions into **micro-operations** (µops), which look like RISC instructions. The common ones are translated by gates, up to a few µops each. For the rest, such as `cpuid` or `rep movsb`, a small sequencer takes over and reads µops from a ROM. In Intel's i7 6700, it delivers up to four per cycle.

What is new is a second purpose: **repair**. Behind the ROM, there is a small RAM. When the computer starts, the firmware or the operating system loads a *microcode update* into it, which replaces some places of the ROM. So a manufacturer can repair errors in chips that have already been sold. Several of the defenses in Chapter 38 were distributed like this. After switching off, they are gone and must be loaded again. It is not magic, either. In January 2018, Intel asked everybody to stop installing its first updates against Spectre, because some computers restarted by themselves. Figure 24.3 shows both ways through the processor.

<figure>
<img src="../figures/fig24-3.svg" width="680" alt="x86 instructions such as add go through gates, which make up to a few micro-operations. Rare ones such as cpuid or rep movsb go to a sequencer, which reads micro-operations from a ROM. A small RAM next to the ROM holds the microcode update, loaded at the start, and replaces some places of the ROM. All micro-operations go to the same execution units.">
<figcaption><b>Figure 24.3</b> Microcode in an x86 processor today. Common instructions go through gates, and rare ones through the ROM. The small RAM makes it possible to correct the ROM.</figcaption>
</figure>

This is also a door. Whoever can change the microcode changes the meaning of the machine. So updates are signed, and the processor checks the signature. In February 2025, researchers at Google published *EntrySign*: AMD's processors from Zen 1 on had used the function CMAC to compress the update before the check. CMAC is meant for something else, and it is only safe as long as its key is secret. But the key was in every chip. According to reports, it was even the example key from the published standard. The researchers could write their own updates that the processor accepted. An administrator's rights were necessary. But for virtual machines whose memory should be protected *from* the administrator (Section 38.7), exactly this is the attack.

Even RISC-V has a little of it. The extension Zcmp (2023), for small controllers, has the instruction `cm.push`. It stores up to 13 registers and lowers the stack pointer. It saves code. Inside, it is a sequence of ordinary steps.

### Check yourself

1. The control store costs the same per bit as a cache. Under what conditions is it nevertheless better?
2. `cm.push` may be interrupted in the middle, and is then repeated from the beginning. Why is this harmless if the stack pointer is changed *last*?

<details><summary>Answers</summary>

1. If the memory for the program is very small or slow, so that short programs are worth a lot. If an operation needs a wire that no instruction can reach. Or if several machines should have the same instruction set.
2. The stores then only write below the stack pointer, where nothing valuable is. A second time, they write the same values to the same places. If the stack pointer were changed first, the repetition would lower it twice.

</details>

## 24.3 Units with several cycles

### Two numbers

Now to the pipeline. A floating-point addition consists of aligning, adding, and rounding (Section 5.6). This does not fit in one cycle. So the unit itself becomes a pipeline of several stages, next to the ordinary EX stage. Each unit has two numbers:

- The **latency** is the number of cycles that an instruction must wait if it needs the result and comes directly behind. For an integer addition with forwarding, it is 0.
- The **interval** says after how many cycles the unit can take the next operation. 1 means that a new one can start in each cycle.

(Careful: many manuals call the latency one more, namely the time from start to start. Look at the row for `add`: if it says 1, you know which one is meant.)

**Table 24.3** The units of the example processor in Hennessy and Patterson

| unit | latency | interval | writes its result |
|---|---|---|---|
| integer | 0 | 1 | 2 cycles after the start |
| load | 1 | 1 | 2 |
| FP addition | 3 | 1 | 5 |
| FP multiplication | 6 | 1 | 8 |
| FP division | 24 | 25 | 26 |

The division has no pipeline. It repeats the same step on the same hardware. That is small, but nobody else can enter.

Let us go through a program. Instructions start in order, at most one per cycle:

```asm
fld    f4, 0(x1)
fmul.d f0, f4, f6
fadd.d f2, f0, f8
fsd    f2, 0(x1)
```

- `fld` starts in cycle 0. Latency 1: a user may start in cycle 2.
- `fmul.d` starts in cycle 2. Latency 6: cycle 9.
- `fadd.d` starts in cycle 9. Latency 3: cycle 13.
- `fsd` needs its value one cycle later than others, because it first calculates the address. So it starts in cycle 12.

Figure 24.4 shows the four instructions as a timeline.

<figure>
<img src="../figures/fig24-4.svg" width="680" alt="Cycles 0 to 14. fld starts in cycle 0. fmul.d starts in cycle 2, after the load has its value, and uses seven stages until cycle 8. fadd.d starts in cycle 9 and uses four stages until cycle 12. fsd starts in cycle 12 and needs its value in cycle 13. Arrows show the values going from one to the next.">
<figcaption><b>Figure 24.4</b> A chain through three units. M1 to M7 are the stages of the multiplier, and A1 to A4 those of the adder. Each arrow is a value that goes to the next instruction as soon as it is ready.</figcaption>
</figure>

Four instructions in 13 cycles. In a chain, each step costs its latency *plus one*. Here, this is 2 + 7 + 3 = 12 cycles from the first start to the last. (For the store, it is one less.) No pipeline with these units can change that.

### Three new conflicts

In the five stages of Chapter 23, each instruction writes in its fifth cycle. So all of them write in order, and one after the other. With units of different length, this order is lost.

**Two want to write at once.** A `fadd.d` starts in cycle 0 and writes in cycle 5. A `fld` that starts in cycle 3 also writes in cycle 5. The registers have only one door for writing. There are three ways out: a second door, which costs area for something rare. Or one of them waits at the door. Or, most elegant: the instruction *books* its cycle when it starts. For this, one needs a shift register that moves by one place per cycle. If the place is taken, the instruction starts one cycle later (Figure 24.5). After that, nobody has to stop in the middle.

But one can only book if the time is known at the start. A load that misses in the cache cannot, and neither can a division whose time depends on the values. Then somebody must decide at the door. In the open processor Rocket, a finished division waits until the door is free.

<figure>
<img src="../figures/fig24-5.svg" width="680" alt="A timeline of cycles 0 to 6. fadd.d starts in cycle 0, uses four stages, then MEM, and writes in cycle 5. Two addi start in cycles 1 and 2 and write integer registers in 3 and 4. An fld that starts in cycle 3 would also write in cycle 5. Started in cycle 4, it writes in cycle 6.">
<figcaption><b>Figure 24.5</b> A load behind an addition. If it starts as early as it can, both want to write in cycle 5.</figcaption>
</figure>

**The wrong one writes last.**

```asm
fadd.d f2, f4, f6        # starts in cycle 0, writes in cycle 5
fld    f2, 0(x1)         # starts in cycle 1, writes in cycle 3
```

At the end, `f2` must have the value of the load. Without care, it has the sum. This is a *write after write* hazard, WAW. It only occurs if nobody reads the sum in between. That sounds like senseless code, but the first instruction could stand in front of a branch and the second behind it. The simplest solution is again to wait: the load starts in cycle 4 and writes in cycle 6.

**A unit is busy.** The second of two divisions waits until the first one is finished.

### One bit per register

How does an instruction find out that its value is still under way? In five stages, one compares the numbers of the registers with those in the later stages. With 25 stages of a division, this becomes too expensive. The alternative is one bit for each register: "a result is still coming". It is set when a long instruction starts, and deleted when it writes. An instruction waits as long as the bit is set for one of its sources *or its target*. The second part solves WAW at the same time. This is called a **scoreboard**. The open core Rocket uses one for divisions and for loads that miss in the cache.

This gives something valuable: a load that misses does not have to stop the pipeline. The instructions behind it go on until one *needs* the value.

### Where the time goes

The MIPS R4000 of 1991 had eight stages instead of five, for a faster clock. Hennessy and Patterson give the cycles per instruction for programs from SPEC92, without cache misses:

**Table 24.4** Cycles per instruction on the R4000

| | ideal | waiting for loads | branches | waiting for FP results | busy FP units | sum |
|---|---|---|---|---|---|---|
| five integer programs | 1 | 0.16 | 0.38 | 0 | 0 | 1.54 |
| five FP programs | 1 | 0.01 | 0.33 | 0.95 | 0.18 | 2.48 |

(The parts were rounded separately.) In numerical programs, nearly as much time is spent waiting for results as on the work itself. More units would hardly help. Shorter latencies would, or a better order.

### Check yourself

1. Ten independent multiplications, then ten that each need the one before. When does the last one of each group start, if the first starts in cycle 0?
2. A `fadd.d` starts in cycle 0. An instruction that writes an *integer* register starts in cycle 3. Do they collide?
3. Why is there no conflict of the kind "write after read" in this pipeline?

<details><summary>Answers</summary>

1. In cycle 9, and in cycle 9 · 7 = 63.
2. No. There are two register files, each with its own door.
3. All instructions read their registers in order at the start. An instruction that writes comes later and writes even later. In Chapter 36, this is no longer true.

</details>

## 24.4 A precise state

### The problem

```asm
fdiv.d f0, f2, f4        # starts in cycle 0, writes in cycle 26
addi   x5, x5, 1         # writes in cycle 3
ld     x6, 0(x7)         # writes in cycle 4
```

Suppose that the division discovers an error in cycle 20, and the operating system should handle it. The two instructions behind it have long been finished, and `x5` is changed. If the program continued at the division, `x5` would be counted twice. The state is not precise.

### Four ways

In 1985, James Smith and Andrew Pleszkun compared the possibilities. They are the classic methods in hardware.

1. **Finish in order.** Nobody may write before the division has. It is simple, but short instructions become long.
2. **Reorder buffer.** Results do not go into the registers. They go into a list in program order. Only the oldest instruction may leave the list and write, and only if it had no error. In case of an error, one deletes the list. The registers have never seen anything wrong.
3. **History buffer.** Results go into the registers at once. But the *old* value is written into a list. In case of an error, one goes through the list *backwards* and puts everything back.
4. **Future file.** There are two register files. One is written at once, and everybody reads from it. The other one is written in program order. In case of an error, the second is copied over the first.

Why backwards in the third? Let `x5` be 9. Two instructions write 10 and then 11. The list says "it was 9" and then "it was 10". Whoever goes forward ends with 10. Whoever goes backwards ends with 9. Figure 24.6 shows this example with the last three methods.

<figure>
<img src="../figures/fig24-6.svg" width="680" alt="Register x5 was 9, and two instructions behind a failed one have written 10 and then 11. Reorder buffer: the register still has 9, the list has 10 and 11 and is deleted. History buffer: the register has 11, the list says it was 9 and it was 10, and going backwards gives 10 and then 9. Future file: the fast copy has 11, the copy in program order has 9 and is copied over it.">
<figcaption><b>Figure 24.6</b> An older instruction fails after two others have written 10 and 11 to <code>x5</code>. Three methods lead back to the 9.</figcaption>
</figure>

The second way has a catch. A result that is in the list and not yet in the registers cannot be read from there. So one needs a **bypass**: each source is compared with all places of the list, and the *youngest* match counts. Is the effort worth it? Smith and Pleszkun simulated 14 numerical loops on a model of the CRAY-1S:

**Table 24.5** Time compared with a machine that is not precise

| places in the list | finish in order | reorder buffer | with bypass |
|---|---|---|---|
| 3 | 1.16 | 1.31 | 1.28 |
| 4 | 1.16 | 1.17 | 1.12 |
| 5 | 1.16 | 1.13 | 1.05 |
| 8 | 1.16 | 1.12 | 1.03 |

Read it in two directions. With only three places, the buffer is *worse* than the simplest method, because an instruction occupies its place from start to end, and the machine stops when all are taken. With eight, precision costs only 3%, but without the bypass 12%. (History buffer and future file have the same times as the last column.) The table also assumes that stores start and then wait inside the memory unit. If they wait *before* they start, even 8 places with bypass cost 12%.

The last three methods are equally fast, but not equally expensive. The bypass compares each source with each place of the list. The history buffer must read the old value of the target at the start, so the registers need a third door for reading. The future file needs all registers twice. That is why some machines gave something up instead. The DEC Alpha 21064 had a fast mode in which errors were *not* precise. In some SPARC processors, software finished the older instructions after an error.

From the reorder buffer, the out-of-order processor of Chapter 36 has grown.

The open core CVA6 is a present-day example without reordering: instructions start in order, finish in any order, and wait in a list with 8 places (in the configuration for Linux). It is a reorder buffer with bypass, although the source code calls it a "scoreboard".

### Or one avoids the question

Go back to the division. *Which* error can it discover? Dividing by zero, for example. But RISC-V defines that this gives infinity and sets a flag (Sections 5.3 and 5.7). No *result* of a floating-point operation ever causes a trap. (An instruction that is not allowed at all is found when it is decoded.) The manual says it openly: programs must check the flags themselves.

This is a gift to the hardware. Two conditions make it work.

First: an instruction that *cannot* fail any more may be regarded as finished, even if its result is still on its way. If the load *behind* the division causes a page fault, the trap can begin at once. If the handler reads or writes `f0`, or reads the flags, it must wait. So the state looks precise to everybody who can look.

Second: no instruction may change a register, the memory, or the flags before all older ones have passed the point where they can fail. A division that starts right *after* a load is still inside this window. If the load fails, the division must be cancelled, and its bit in the scoreboard must not stay set. Otherwise the handler would wait forever.

Rocket works this way. It has no list, only a signal that cancels its slow units in their first cycles.

So precision costs only as much as the *latest* moment at which an instruction can fail. For loads, this is the look into the TLB, early in the memory stage. Whoever defines an instruction set decides about this price.

### Check yourself

1. In the reorder buffer with bypass, `x5` is in three places of the list. Which one does an instruction read? What must it do if this one is not finished yet?
2. An instruction set wants to report floating-point overflow with a trap. What does this cost the simple pipeline above, and how could a designer reduce it?
3. A store stands behind the division and is ready. When may it write in the reorder buffer? And with the history buffer?

<details><summary>Answers</summary>

1. The youngest one that is older than itself. If it is not finished, the instruction waits. It must not take one of the other two.
2. Now each floating-point operation can fail until its end, so one of the four methods is needed. The designer could look at the exponents at the start. If they are far away from the limits, no overflow is possible, and nobody has to wait. Some MIPS processors did this.
3. When it is the oldest one. The same is true for the history buffer: a register can be put back, but a write to memory may already have been seen by another core or a device. All four methods need a rule for stores.

</details>

## 24.5 A better order

### The loop

If waiting is expensive, one can do something else in the meantime. This loop adds a number to each element of an array:

```asm
loop: fld    f4, 0(x1)
      fadd.d f5, f4, f2
      fsd    f5, 0(x1)
      addi   x1, x1, 8
      bne    x1, x2, loop
```

It starts its instructions in the cycles 0, 2, 5, 6, and 7. So one round takes 8 cycles: 5 instructions and 3 of waiting. (We assume that the branch is predicted and costs nothing extra.) The `addi` can move up behind the `fld`, if one corrects the store to `-8(x1)`. Then it is 7 cycles. Two empty ones remain between `fadd.d` and `fsd`, and there is nothing left to fill them.

So one takes the material from the *next* rounds: **unrolling** (Section 16.4). Write the loop four times, with only one `addi` and one `bne`. In the original order, it takes 26 cycles for four elements, 6.5 each. We only saved counting. But now there are four independent chains:

```asm
loop: fld    f4, 0(x1)
      fld    f6, 8(x1)
      fld    f8, 16(x1)
      fld    f10, 24(x1)
      fadd.d f5, f4, f2
      fadd.d f7, f6, f2
      fadd.d f9, f8, f2
      fadd.d f11, f10, f2
      fsd    f5, 0(x1)
      fsd    f7, 8(x1)
      fsd    f9, 16(x1)
      fsd    f11, 24(x1)
      addi   x1, x1, 32
      bne    x1, x2, loop
```

14 instructions, 14 cycles, 3.5 per element. No wait is left, and with one instruction per cycle, nothing can be faster. The four rounds need *different* registers. If all of them used `f4` and `f5`, the second `fld` would destroy the value of the first.

Figure 24.7 compares the three versions, cycle by cycle.

<figure>
<img src="../figures/fig24-7.svg" width="680" alt="Four elements in three versions, one square per cycle. The original loop needs 32 cycles, 12 of them empty. Unrolled in the same order: 26 cycles, again 12 empty. Unrolled and reordered, first four loads, then four additions, four stores, addi, and the branch: 14 cycles, none empty.">
<figcaption><b>Figure 24.7</b> Four elements, one square per cycle. Unrolling alone saves only counting. The new order fills the waiting cycles.</figcaption>
</figure>

### A method

How does a compiler find this order? With **list scheduling**:

1. Draw an arrow from each instruction to those that must come later, with the distance in cycles. There are arrows for values, for reused names (Section 23.3), and for memory.
2. The *height* of an instruction is the length of the longest path from it to the end. Those with great height are urgent.
3. Go through the cycles. Among the instructions whose predecessors have all been placed, take the one that can start first. If there are several, take the one with the greatest height.

Figure 24.8 shows the arrows and heights of our loop.

<figure>
<img src="../figures/fig24-8.svg" width="680" alt="The five instructions of the loop with arrows and distances: fld to fadd.d 2, fadd.d to fsd 3, fsd to addi 1, addi to bne 1, and fld to addi 1. The heights are 7, 5, 2, 1, 0. The two arrows to addi are there only because of the reused name x1.">
<figcaption><b>Figure 24.8</b> The loop before unrolling. The dashed arrows are there only because <code>addi</code> changes <code>x1</code>, which the others still read. With a corrected offset, <code>addi</code> may move up.</figcaption>
</figure>

The method never goes back. So it does not always find the best order. Finding this is NP-hard in general. In practice, it is nearly always good enough.

One more problem has no clean solution. The compiler must give registers to the values. If it does this *before* scheduling, reused names forbid many orders. If it does it *after*, the new order may keep more values alive than there are registers, and some must go to memory. GCC and LLVM can schedule twice, once before and once after, depending on the processor.

### The arrow that nobody can delete

Now a harmless change. The result goes into a second array:

```c
void unknown(double *x, double *y, long n, double s) {
    for (long i = 0; i < n; i += 4) { y[i] = x[i] + s; y[i + 1] = x[i + 1] + s; y[i + 2] = x[i + 2] + s; y[i + 3] = x[i + 3] + s; }
}
```

We compiled this with GCC 15.1 for a processor that starts instructions in order (`-mtune=sifive-7-series`). The compiler did *not* reorder the four rounds. It is not allowed to. Perhaps `y` begins one element behind `x`. Then the store to `y[i]` changes `x[i + 1]`, and the next load must come *after* it. The compiler cannot see who calls the function. Figure 24.9 shows such a case.

<figure>
<img src="../figures/fig24-9.svg" width="680" alt="Five numbers in memory, 1 to 5. x begins at the first, y at the second, so y[0] and x[1] are the same place. With s = 10, one round after the other gives 1, 11, 21, 31, 41, because each load reads the store of the round before. With all loads first, the result is 1, 11, 12, 13, 14.">
<figcaption><b>Figure 24.9</b> <code>y[i] = x[i] + s</code> with <i>s</i> = 10, when <code>y</code> begins one element behind <code>x</code>. If all loads come first, they read the old values, and the result changes.</figcaption>
</figure>

The second function in the file differs only by the word `restrict`, a promise that the arrays do not overlap. Now GCC gives nearly the pattern from above: first the loads, with one addition between them, then the additions, then the stores. What is it worth?

**Table 24.6** The two orders of the same instructions, cycles per round of four elements

| processor | one round after the other | reordered |
|---|---|---|
| SiFive U74, in order, 2 per cycle (model) | 44 | 21 |
| Arm Cortex-A53, in order, 2 per cycle (model) | 47 | 17 |
| Arm Cortex-A55, in order, 2 per cycle (model) | 31 | 13 |
| Apple M1, large core, out of order (model) | 4.1 | 4.1 |

The models are those that the compiler LLVM uses for itself. They assume that all loads hit. On a real Mac (an M-series laptop, the best of 200 runs), we measured both loops. On the large cores, both take 0.15 ns per element. On the efficiency cores, which are smaller, it was 0.43 against 0.39 ns.

So it depends on the processor. In order, the right order gives a factor of 2 to 3. Out of order, the hardware finds it by itself, and it even knows the real addresses. Many small cores in phones and controllers in cars and disks start in order. There, a missing `restrict` is a performance error.

### The limits of unrolling

With *k* rounds, there are 3*k* + 2 instructions, and from two rounds on, a good order has no waiting. So per element:

| *k* | 1 | 4 | 8 | 16 |
|---|---|---|---|---|
| cycles per element | 7 | 3.5 | 3.25 | 3.125 |

The gain becomes smaller and smaller, since only the counting is shared. The code grows, and so do the registers: 2*k* + 1, and 32 are the limit. (With skill, *k* + 1 are enough, since the sum can replace the value.) And the leftover rounds must go somewhere. For *n* = 15 and *k* = 4, three go through a second, simple loop: 3 · 14 + 3 · 7 = 63 cycles instead of 105. For *n* = 3, nothing is gained, and the time for the test at the start is wasted.

### Who is responsible?

The first MIPS processors, R2000 and R3000, went one step further. If the next instruction used a loaded value, the hardware did not wait. The compiler had to put something else in between, or a `nop`. The name is said to mean *Microprocessor without Interlocked Pipeline Stages*. It saved a few gates. But it wrote the length of one certain pipeline into the instruction set. MIPS II gave the rule up. The later R4000 had loads with *two* cycles of delay. Old programs were prepared for only one, so the waiting hardware was needed in any case.

This is the lesson of the whole chapter. *Latencies belong to the implementation, not to the instruction set.* A compiler may know them, to be fast. A program must never need them, to be right.

### Check yourself

1. In the scheduled loop, all four `fsd` stand behind all `fadd.d`. Could `addi` stand in front of the first `fsd`? What would have to change?
2. `float` sums: `s += x[i]`. A student unrolls this loop four times and schedules it. It hardly becomes faster. Why?
3. Why can the compiler not simply insert a test at the start: "if the arrays do not overlap, take the fast loop"?

<details><summary>Answers</summary>

1. Yes, with offsets that are 32 smaller. Here it brings nothing, since no gap has to be filled.
2. Each addition needs the sum of the one before. The chain has one addition per element, with latency 3. One needs several sums (Section 16.4), and this changes the rounding, so the compiler must not do it alone.
3. It can, and compilers do this when they use vector instructions. It costs code and a few cycles per call. With many arrays, the number of tests grows quickly.

</details>

## Summary

- Microcode is control that is stored as a table. A new instruction needs new rows, not new gates.
- It made instruction sets independent of machines, when memory was slow. RISC gave the same fast memory to an instruction cache.
- Today, microcode is for rare instructions and for repairs. Whoever can change it owns the machine.
- A unit has a latency and an interval. Different latencies bring new conflicts: two writers at once, writers in the wrong order, and busy units.
- A state is precise with order at the end, a reorder buffer, a history, or two register files. If an instruction cannot fail, nothing is needed.
- Scheduling fills the waits with other work. Unrolling delivers the work, and list scheduling finds an order.
- In order, a good order doubles the speed. Out of order, the hardware does it. An unknown pointer stops the compiler.

This chapter leaves out how several units share their stages, delay slots behind branches, scheduling across branches (Section 37.3), software pipelining, the eight stages of the MIPS R4000, instructions that fail in the middle of a vector, checkpoints of the whole state, and the format of real microcode, which the manufacturers keep secret.

## Lab 24. Rows, cycles, and orders

The files are in [lab-24.zip](https://leorium.com/arch/downloads/lab-24.zip). Start with `long.h`. `sh run.sh` runs 26 tests.

1. **Predictions.** Answer the six questions in `predict.h` on paper.
2. **Microcode.** Write the machine with one bus in `micro.c`, then the microprograms for four instructions.
3. **When does it start?** Write `issue` in `issue.c`, with all waits of Section 24.3.
4. **A precise state.** Write `undo` and `buffer` in `precise.c`. Compare the time of a program with 2, 4, 8, and 16 places, with and without bypass.
5. **A good order.** Write a list scheduler in `schedule.c`.
6. **Without points: your compiler.** Take a loop of your own with two arrays. Compile it with and without `restrict`, for `-mtune=sifive-7-series` and for your own computer. What does the compiler do in each case?

<details><summary>Hints</summary>

- `run`: first calculate the value on the bus, then write to memory, then change the registers. If a row takes MA and writes to memory, the memory needs the old MA.
- `issue`: moving an instruction by one cycle can create a conflict with an instruction that you have already checked. Repeat until nothing changes.
- `buffer`: when has the place of instruction *i* become free? When instruction *i* - *places* has left.
- `schedule`: write a function `distance(a, b)` first. It says how many cycles *b* must start after *a*, or that they are independent. The rest are two short loops.

</details>

## Quiz 24

Allow 70 minutes, on paper, without a computer. Questions 9 to 12 are of the kind that a graduate course asks.

1. Write the rows for `jal rd, constant` on the machine with one bus. PC can give and take. When the rows start, PC contains the address of the `jal`, and there is a constant 4.
2. A control store has 2,048 rows with 60 bits. An analysis finds only 200 different patterns among the rows. How can this be used, and how many bits are saved?
3. Give two reasons for microcode from 1964, and say what has replaced each. Then give one from today that did not exist then.
4. FP addition has latency 3, multiplication 6. When does each instruction start: `fmul.d f1,f2,f3`; `fadd.d f4,f1,f5`; `fmul.d f6,f2,f7`; `fadd.d f8,f4,f6`? (All rules of Section 24.3.)
5. A `fmul.d` starts in cycle 0, integer instructions start in the cycles 1 to 5, and a `fadd.d` could start in cycle 3 instead of an integer instruction. Would it collide with anyone at the registers? If so, in which cycle can it start instead?
6. A history buffer contains, from old to young: `x3` was 5, `x4` was 1, `x3` was 8, `x4` was 2. The instruction of the *second* entry had an error. What are `x3` and `x4` after the repair?
7. Table 24.5: why is a reorder buffer with 3 places slower than finishing in order?
8. How many cycles per element does the loop of Section 24.5 need with *k* = 2, perfectly scheduled? Give the order.
9. **An instruction for copying.** A team wants to add an instruction to a small controller that copies *n* bytes from one address to another. (a) Which state must be visible in registers, and why? (b) A page fault happens in the middle of the destination. What must the registers contain when the trap handler starts? (c) A loop with ordinary instructions needs 6 cycles for 4 bytes, the new instruction needs 40 cycles to start and then 1 cycle for 4 bytes. From how many bytes on is it better? (d) Why could the loop win on a fast processor with a good prefetcher, and what would the instruction have to know to win back?
10. **A deeper adder.** The adder limits the clock. With 6 instead of 4 stages, the clock is 15% shorter, and the latency grows from 3 to 5. 15% of the instructions are additions. Their results are waited for with 56% of the latency on average. Everything else gives 1.61 cycles per instruction. (a) Is it worth it? (b) At which gain of the clock is it equal? (c) A better compiler halves the waiting for additions. What changes in the decision? (d) Which program would become *slower*, no matter what the compiler does?
11. **Precise for free?** A new instruction set has floating-point operations that never trap, and loads that can only fail in the TLB. (a) Show that a pipeline that starts in order needs no list for a precise state. What exactly is needed instead? (b) The memory has error detection (ECC). An error that cannot be corrected is only reported when the data arrive, 200 cycles later. What happens to your argument? (c) Someone says: "Then such an error is just not precise". When is this acceptable, and what can the operating system still do? (d) The flags of floating-point operations are also a state. What must an instruction that reads them do?
12. **The compiler's choice.** For the loop `y[i] = a * x[i] + y[i]`, with latency 6 for the multiplication, 3 for the addition, 1 for loads, and one instruction per cycle: (a) how many cycles does one round take in the original order: load, load, multiply, add, store, two `addi`, branch? (b) What is the smallest *k* with which a schedule could have no waiting? Think of the longest chain. (c) How many cycles per element does this give? (d) How many registers do you need, and what do you change if there are only 16? (e) The programmer forgot `restrict`. Which orders are still allowed?

<details><summary>Answers</summary>

1. PC to A; 4 to B; ALU A + B to rd; constant to B; ALU A + B to PC. Five rows. (If rd were written from A before the addition, it would have the wrong address.)
2. Two levels: the rows contain only an 8-bit number of a pattern, and a second memory has the 200 patterns. 2,048 · 8 + 200 · 60 = 28,384 instead of 122,880 bits, 77% less. (Called *nanocode*. The Motorola 68000 did something like this.) The price is a second access in each cycle.
3. Main memory was much slower than the control store: today, caches hold the instructions that are needed now. The same instruction set on machines of different width: today, decoders and pipelines made of gates do this. New: errors can be repaired after the sale.
4. 0; 7; 8; the last needs f4 (7 + 4 = 11) and f6 (8 + 7 = 15): 15. Writing: 8, 12, 16, 20: no conflict.
5. The multiplication writes in cycle 8, and the addition would write in 3 + 5 = 8: yes. If it starts in cycle 4, it writes in cycle 9. Integer instructions write to other registers.
6. Entries 4, 3, and 2 are undone: x4 = 2, x3 = 8, x4 = 1. So x3 = 8 and x4 = 1. (The first entry remains: its instruction was before the error.)
7. Only 3 instructions can be under way. With latencies of 6 and more, this is less than the simple method allows, which only forbids *finishing* early.
8. 8 instructions, 8 cycles, so 4 per element: `fld`, `fld`, `fadd.d`, `fadd.d`, `addi`, `fsd`, `fsd`, `bne`. (The first `fadd.d` starts in cycle 2, so its `fsd` may start in cycle 5.)
9. (a) Both addresses and the remaining length, so that the instruction can continue after an interrupt or on another core. (b) The addresses and the length as after the last byte that was copied completely. Bytes that were copied twice do no harm if the regions do not overlap. (c) 40 + *n*/4 < 6*n*/4: *n* > 32 bytes. (d) Several instructions per cycle and vector registers can move 32 bytes or more per cycle. The instruction would have to know the size of the blocks in the cache, the alignment, and that whole blocks will be overwritten (so they need not be read first). This knowledge is in the microcode of x86.
10. (a) Before: 1.61 + 0.15 · 0.56 · 3 = 1.862. After: 1.61 + 0.15 · 0.56 · 5 = 2.03. Time: 2.03 · 0.85 = 1.7255, 7.3% less. Yes. (b) 1.862 / 2.03 = 0.917: at 8.3%. (c) 1.736 and 1.82: even at a 4.6% shorter clock it is equal. The better the compiler, the deeper the pipeline may be. (d) One with a single chain of additions, such as a sum in the given order: 6 · 0.85 = 5.1 instead of 4.
11. (a) If an instruction has passed the TLB, or is an FP operation, it can no longer fail. Instructions pass this point in order. When one fails, all before it are certain to finish, and none behind it has written, if short results are written after this point. What is needed: one bit per register, so that the handler waits for values that are still coming. (b) A load is now certain only when the data are there. By then, younger instructions have written. (c) If the program is ended anyway: the operating system only needs to know *whose* data are damaged. It can end this process and not use the frame again. It cannot repeat the load and continue. Servers do it like this. (d) Wait until all FP operations before it have finished. The flags are a register that every FP operation writes.
12. (a) Loads 0 and 1; the multiplication needs `x`: 2; addition 2 + 7 = 9; store 9 + 3 = 12; 13, 14, 15: 16 cycles. (b) In one round, the chain load, multiply, add, store has the distances 2, 7, 3: the store starts 12 cycles after the load. With 5*k* + 3 instructions, two `addi` and the branch can also stand in gaps. In the order "all loads, all multiplications, all additions, all stores", the multiplication and its addition are *k* apart, so *k* = 7 without tricks. With the `addi` and the loads of `y` in the gap, *k* + *k* + 2 ≥ 7 gives *k* = 3: load the `x`, multiply, load the `y`, two `addi`, add, store. Then the addition to the store: 3 apart, just enough. (c) (15 + 3) / 3 = 6. For *k* = 7: 38 / 7 = 5.4. (d) Per round, `x` and the product can share one, and `y` and the sum another: 2*k* + 1 = 7 (or 15 for *k* = 7). With 16, all of these fit. More rounds only with registers that are used twice in one round. (e) The loads of later rounds must stay behind the stores of the earlier ones, if `x` could overlap with `y`. The loads and stores of `y` alone can be compared, because they have the same base with different offsets. So the loads of `y` from later rounds may move up, and the `addi`, too. But each load of `x` must wait for the store of the round before. The long chains of the rounds follow each other, and unrolling gains little.

</details>

If you missed question 1 or 2, go back to Section 24.1; 3 or 9: 24.2; 4, 5, or 10: 24.3; 6, 7, or 11: 24.4; 8 or 12: 24.5.

## Key terms

| Term | 中文 | Meaning |
|---|---|---|
| bus | 匯流排 | shared wires: one gives, all may take |
| microcode, microinstruction | 微程式碼、微指令 | the control as a table; one row of it |
| control store | 控制儲存體 | the memory for the microcode |
| horizontal, vertical microcode | 水平式、垂直式微程式 | wide rows with one bit per signal; narrow rows with encoded fields |
| micro-operation, µop | 微運算 | the small steps into which x86 instructions are translated |
| latency | 延遲 | how long a user directly behind must wait |
| initiation interval | 起始間隔 | after how many cycles a unit takes the next operation |
| write after write, WAW | 寫後寫 | two writers of one register in the wrong order |
| scoreboard | 記分板 | one bit per register: a result is still coming |
| precise state | 精確狀態 | everything before the error is done, nothing behind it |
| reorder buffer | 重排序緩衝區 | results wait and are written in program order |
| history buffer | 歷史緩衝區 | old values are kept, so that one can undo |
| future file | 未來暫存器檔 | a second register file that runs ahead |
| scheduling, list scheduling | 排程、串列排程 | choosing an order; the usual method |
| loop unrolling | 迴圈展開 | writing several rounds behind each other |

## References

1. John L. Hennessy and David A. Patterson, *Computer Architecture: A Quantitative Approach*, 6th ed., Morgan Kaufmann, 2019. Section 3.2, "Basic Compiler Techniques for Exposing ILP", pp. 176–182; Section C.5, "Extending the RISC V Integer Pipeline to Handle Multicycle Operations", pp. C-45–C-55; Section C.6, "Putting It All Together: The MIPS R4000 Pipeline", pp. C-55–C-65. The loop is from Section 3.2, the example processor of Table 24.3 from Section C.5, and Table 24.4 from Section C.6.
2. RISC-V International, *The RISC-V Instruction Set Manual, Volume I: Unprivileged Architecture*, version 20260120, 2026. Section 21.2, "Floating-Point Control and Status Register", p. 113 onward, on floating-point exceptions; Section 29.9, "Zcmp", p. 171 onward.
3. James E. Smith and Andrew R. Pleszkun, "Implementation of Precise Interrupts in Pipelined Processors", *ISCA 1985*, *SIGARCH Computer Architecture News* 13(3), pp. 36–44. [doi:10.1145/327070.327125](https://doi.org/10.1145/327070.327125). Worth reading in full (the longer version is in *IEEE Transactions on Computers*, 1988). Three methods, one table, and nearly every processor since then. Their machine starts instructions in order, so the paper is easier to read than those on Chapter 36.
4. Joel S. Emer and Douglas W. Clark, "A Characterization of Processor Performance in the VAX-11/780", *ISCA 1984*, pp. 301–310. [doi:10.1145/800015.808199](https://doi.org/10.1145/800015.808199). Worth reading in full: how one measures a processor from the inside.
5. Maurice V. Wilkes, "The Best Way to Design an Automatic Calculating Machine", *Report of the Manchester University Computer Inaugural Conference*, 1951, starting at p. 16.
6. John L. Hennessy and David A. Patterson, "A New Golden Age for Computer Architecture", *Communications of the ACM* 62(2), 2019, pp. 48–60. [doi:10.1145/3282307](https://doi.org/10.1145/3282307).
7. University of California, Berkeley, course CS 152, *Computer Architecture and Engineering*, lecture on microcode. The machine with one bus and the calculation of its control store in Section 24.1 follow this lecture; also the System/360, the VAX 8800, and the share of the rare instructions in the VAX's microcode.
8. Chips Alliance, [Rocket Chip source code](https://github.com/chipsalliance/rocket-chip).
9. OpenHW Group, [CVA6 source code](https://github.com/openhwgroup/cva6).
10. Google Bug Hunters, ["Zen and the Art of Microcode Hacking"](https://bughunters.google.com/blog/5424842357473280), 2025. Google's report on EntrySign (CVE-2024-56161).
