# Chapter 37. Wide issue and its limits

A core of a new laptop starts eight additions per cycle. Most processors of 1990 started one at best. Why not 80 today? The transistors would be there.

There are two ways to find out what can run at the same time. The *hardware* can search while the program is running, or the *compiler* can search beforehand and write down the result. Companies bet billions on one or the other. This chapter tells how both work, where each of them hits a wall, and why the winner of one field is the loser of the other.

By the end of this chapter, you can:

- rename a whole group of instructions in one cycle, and count what this costs
- explain why eight instructions per cycle are more than twice as hard as four
- plan a loop for a machine that relies on its compiler, and calculate the limit of every such plan
- explain why Itanium failed, and where its ideas live on
- say what a core can still do while it waits for memory
- read the measured limits of a real core, and judge what a wider one would bring

You need Chapters 23, 35, and 36.

## 37.1 Several at once, in order

### Two instructions per cycle

The simplest step beyond one pipeline is two of them side by side. A processor that starts several instructions per cycle, and finds out itself which ones, is called **superscalar**. The number that it can start is its **issue width**.

Take a small core that keeps the order of the program. In each cycle, it looks at the next two instructions. They may start together if

- the second one does not need the result of the first one,
- they do not write the same register (otherwise somebody must make sure that the second value stays),
- they do not need the same unit, for example the only door to the data cache,
- and the first one is not a branch, since then nobody knows what comes next.

If one rule is broken, the second one waits for the next cycle. Take a loop that adds a constant to each element of an array:

```text
loop: lw    x5, 0(x10)
      addi  x10, x10, 4
      add   x6, x5, x7
      sw    x6, 0(x11)
      addi  x11, x11, 4
      bne   x10, x12, loop
```

**Table 37.1** One round on the simple core with two pipelines (a load needs 2 cycles)

| cycle | first pipeline | second pipeline |
|---|---|---|
| 1 | `lw x5` | `addi x10` |
| 2 | – | – |
| 3 | `add x6` | – (`sw` needs x6) |
| 4 | `sw x6` | `addi x11` |
| 5 | `bne` | – |

Six instructions in five cycles. Two pipelines, but only 1.2 instructions per cycle. In Section 36.1, four pipelines in order gave only a third more speed than one. The hardware is there, but the *order* does not fit.

### The Pentium

This is how Intel's **Pentium** of 1993 worked, the first x86 processor that started two instructions per cycle. Its two pipelines are called U and V. They go in step: if one of the two instructions must wait, the instructions behind them wait too. Its designers printed the rules for a pair in their paper, and they are those of our small core, with three differences:

- **Both may use the memory.** The data cache is divided into eight *banks*, each 4 bytes wide, so that neighboring words lie in different banks. Two accesses to different banks happen in the same cycle. If both need the same bank, the second one waits for one cycle. A cache with two complete doors would have needed larger memory cells, so it would have been smaller.
- **Only simple instructions form pairs.** The instructions of x86 differ widely in their work, and the complicated ones start alone. But more than 90% of the instructions that ran in the integer programs of SPEC were simple ones. Shifts by a constant are allowed only in U, because only U has a shifter. Shifts by a register start alone.
- **A comparison and the branch that depends on it may start together**, although the second one needs the result of the first. Such pairs are very frequent. (There is also a special rule for two `push` or two `pop`.)

The *stages* differ from those of Chapter 23, too: fetch, first decode, second decode, execute, write back. The second decode also calculates addresses, so the data cache is used in the same stage in which other instructions calculate. This removes the delay between a load and its user: a loaded value is ready as early as a sum. But nothing is free. An *address* now needs its register one stage earlier. If the group directly before wrote that register, one cycle is lost. Figure 37.1 shows both cases.

<figure>
<img src="../figures/fig37-1.svg" width="680" alt="Four pairs of instructions in their stages. In the pipeline of Chapter 23, an add directly behind the load of its value waits one cycle, and a load directly behind the calculation of its address does not wait. In the Pentium, it is the other way round: the add does not wait, and the load waits one cycle, because its address is calculated in the second decode stage.">
<figcaption><b>Figure 37.1</b> The same two pairs of instructions in the pipeline of Chapter 23 and in the Pentium. D1 and D2 are the two decode stages. Filled: where the value is made and where it is needed. The lost cycle has not disappeared, it has moved.</figcaption>
</figure>

A guess says early where the program goes on: a **branch target buffer** with 256 entries stores for each taken branch the address of its target and two bits of history (Chapter 35). A wrong guess is noticed in execute and costs 3 cycles, but for a conditional branch in V only one stage later, and it costs 4. In Lab 37B, you build a model of this core and see how much each part brings.

### The order in which they stand

There are two ways to change the order. An out-of-order core (Chapter 36) takes any instruction whose values are ready. Or the compiler moves the instructions, so that they stand in pairs that fit. The second way costs no hardware at all. We follow both in this chapter, first the hardware.

### Check yourself

1. Which pairs can start together on the simple core: `lw x1` and `lw x2`? `add x1, x2, x3` and `sw x1, 0(x4)`? `sw x1` and `add x1, x2, x3`?
2. Move one instruction in the loop so that a round takes only 4 cycles. What must change in another instruction?

<details><summary>Answers</summary>

1. No (both need the data cache). No (the store needs x1). Yes: the store reads the old x1, and it stands first.
2. Move `addi x11` directly after `addi x10`: cycle 1 `lw`, `addi x10`; cycle 2 `addi x11`; cycle 3 `add`; cycle 4 `sw`, `bne`. The store must now use the offset -4, since x11 has already been increased.

</details>

## 37.2 The price of width

### Renaming a group

An out-of-order core with width *W* must rename *W* instructions in *one* cycle. Section 36.2 did one after the other: read the map for the sources, take a new register, change the map. For a group, all of them read the map at the same time. Then this happens:

```text
add x5, x6, x7
sub x8, x5, x9
```

The `sub` reads the map for x5 and finds the *old* register, because the `add` in the same group has not changed the map yet. So the hardware must compare: is a source of a later instruction the destination of an earlier one *in the same group*? If so, it takes the new register of the *youngest* such instruction, not the value from the map.

Each instruction has 2 sources, and each source must be compared with all earlier destinations. For *W* instructions:

$$2 \cdot (0 + 1 + \dots + (W - 1)) = W (W - 1)$$

That is 2 comparators for *W* = 2, 12 for 4, 56 for 8, and 240 for 16. Figure 37.2 shows why the number grows so fast.

<figure>
<img src="../figures/fig37-2.svg" width="680" alt="Two triangles of cells. A row is an instruction that reads, a column an earlier instruction of the group that writes. Each cell holds 2 comparators, one for each source. Width 4 has 6 cells, so 12 comparators. Width 8 has 28 cells, so 56.">
<figcaption><b>Figure 37.2</b> Each reading instruction is compared with each earlier writing one. The 2 in a cell stands for its two sources. Twice the width gives almost five times the comparators.</figcaption>
</figure>

There is more. Each instruction must also remember the *old* register of its destination, so that it can become free later (Section 36.2). If two instructions of the group write the same register, this old one comes from the group, too. This needs $\frac{1}{2} W (W - 1)$ more comparators, 28 for *W* = 8. And only the last writer may change the map. The map itself needs 3*W* doors for reading and *W* for writing.

### Forwarding

A result must reach the instruction that waits for it in the next cycle (Section 23.3). With *W* units, each of the 2*W* inputs must be able to take each of the *W* results, and also those of the cycles before that are not in the register file yet. For *S* such cycles, there are $2 W^2 S$ paths.

The real problem is their *length*. The wires run past all units, and their delay grows with the square of the length (Section 25.2). Subbarao Palacharla, Norman Jouppi, and James Smith calculated it in 1997:

**Table 37.2** Delay of three parts of a core in 0.18 µm (Palacharla and others)

| | width 4, window 32 | width 8, window 64 |
|---|---|---|
| renaming | 351 ps | 428 ps |
| waking up and choosing | 578 ps | 724 ps |
| forwarding | 185 ps | 1,056 ps |

Twice the width made the forwarding 5.7 times as slow. And wires do not profit from smaller transistors, so this number is the same in all three technologies that they examined. A core whose forwarding needs two cycles loses more than it wins: a chain of additions then runs at half speed.

Their proposal was to divide the units into **clusters**. Within a cluster, a result arrives in the next cycle, in another cluster one cycle later (Figure 37.3). The core then tries to send instructions that depend on each other to the same cluster. The Alpha 21264 of 1998 did this for its integer units, and large cores do it today, at least between integers and floating point.

<figure>
<img src="../figures/fig37-3.svg" width="680" alt="Above: 8 units with one shared wire. A result runs past all 8, and the paths need 1,056 picoseconds. Below: two clusters of 4 units. Inside a cluster, the wire passes only 4 units and needs 185 picoseconds. From one cluster to the other, a result comes one cycle later.">
<figcaption><b>Figure 37.3</b> The way of one result to the other units, simplified. The times are the last row of Table 37.2.</figcaption>
</figure>

### The front door

Before anything can be renamed, it must be fetched. Three problems grow with the width:

- **Branches.** In many programs, about every sixth instruction is a branch. With 8 instructions per cycle, there is on average more than one branch in each group. So one needs more than one prediction per cycle, and must fetch from two places if one of them is taken.
- **Wrong guesses.** With a width of 8 and 15 cycles to the end of a branch, 120 places are thrown away at each wrong guess.
- **Decoding.** All instructions of RISC-V have 4 bytes, or 2 in the compressed form. The start of the eighth one is found quickly. x86 instructions have 1 to 15 bytes, and the start of the second one is only known when the first one has been understood. Processors guess, mark the beginnings in the cache, or decode at all places at once and throw most of it away. And they keep *decoded* instructions in a small cache of their own, the **micro-op cache**, so that a loop is decoded only once.

One trick goes in the other direction. If a compare and a branch stand next to each other, many cores make *one* operation of them (**macro-op fusion**). It takes one place in all queues. In a study of an early Intel Core, this brought 8 to 10% for integer programs on average. The authors of RISC-V left out some complicated instructions with this in mind: a load with index can be written as two simple instructions, and a core that wants to can fuse them.

### What do we get for it?

We take the model of Chapter 36 with a window of 512 places, and change only the width.

<figure>
<img src="../figures/fig37-4.svg" width="680" alt="Instructions per cycle on average against the width of the core. In order: 0.66, 0.83, 0.89, 0.90 for widths 1, 2, 4, 8. Out of order with real guesses: 0.76, 1.20, 1.64, 1.93, 2.03 for widths 1 to 16. With perfect guesses: 1.00, 1.99, 3.82, 6.35, 8.37.">
<figcaption><b>Figure 37.4</b> Average over the six programs of Chapter 35. No load misses, and each unit can do everything.</figcaption>
</figure>

From 1 to 2, a core becomes 1.6 times as fast. From 8 to 16, 5% remain, for more than four times the comparators and four times the forwarding paths. With *perfect* guesses, it would be worth it much longer. Width alone brings little. It needs a better predictor and a larger window at the same time, and this is what companies do: all three have grown together.

### Check yourself

1. How many comparators do the sources need when 6 instructions are renamed? What about the comparisons that find the *youngest* writer?
2. A core is changed from width 4 to 8. Its programs run 1.18 times as fast per cycle, but the clock must be 10% slower. What do you gain?
3. Why is the micro-op cache more important for x86 than for RISC-V?

<details><summary>Answers</summary>

1. 6 · 5 = 30. The same comparators are used. If several of them say yes, a small circuit (a priority encoder) takes the last one.
2. 1.18 · 0.9 = 1.06: 6%, for a much larger core that needs more energy.
3. The beginnings of the instructions are hard to find, and some of them must be divided into several operations. This costs time and energy each time. With fixed lengths, decoding is cheap.

</details>

## 37.3 The compiler as a planner

### Long instruction words

If the search is so expensive, let somebody else do it, *once*, before the program starts. In a **VLIW** (*very long instruction word*), the compiler packs instructions that can run together into one long word. The word has a fixed place for each unit. The hardware checks nothing. It starts everything in the word, and if the compiler was wrong, the result is wrong. Josh Fisher at Yale coined the name around 1983.

No comparators, no queue, no renaming. An 8-wide VLIW is a small and simple machine. The whole art is in the compiler.

### Unrolled

Our machine starts one memory operation, one floating-point operation, and one integer operation per cycle. A load gives its result after 2 cycles, an `fadd` after 4. The loop adds a constant to each element:

```text
loop: flw   f1, 0(x10)      # memory
      fadd  f2, f1, f0      # floating point
      fsw   f2, 0(x10)      # memory
      addi  x10, x10, 4     # integer
```

(We leave out the branch. Such machines have a loop counter in hardware.) One round after the other takes 7 cycles: load at 0, add at 2, store at 6. Three units, and in 21 places there are only 4 operations.

You know a remedy: **unroll** the loop (Section 16.4). With four copies of the body, the loads start at 0, 1, 2, 3, the additions at 2, 3, 4, 5, and the stores at 6, 7, 8, 9. That is 10 cycles for 4 elements, 2.5 per element. With eight copies, all loads and stores fit behind each other without a hole: 16 cycles, 2 per element. (Six copies would already be enough.) The memory unit is always busy, so more is impossible. But the loop now has 16 words instead of 7, there are up to sixteen registers for values instead of two, and an array with 13 elements needs a second version of the loop for the last five.

### The loop as a pipeline

The better idea: treat the loop *itself* as a pipeline. Do not wait until a round is finished. Start a new one every *II* cycles (the **initiation interval**), and let all rounds look exactly alike. This is called **software pipelining**, or **modulo scheduling**.

<figure>
<img src="../figures/fig37-5.svg" width="680" alt="The three units over 12 cycles. A new round starts every 2 cycles: its load in cycle 0, its addi in cycle 1, its fadd in cycle 2, its store in cycle 7. From cycle 6 on, the memory unit has a load in every even cycle and a store in every odd one.">
<figcaption><b>Figure 37.5</b> A new round starts every 2 cycles. From cycle 6 on, the same two words are repeated.</figcaption>
</figure>

With *II* = 2, load at 0, add at 2, and store at 7, the memory unit does a load in all even cycles and a store in all odd ones. It never stands still. The new loop body has only *two* words, and they start operations of *three* different rounds:

| | memory | floating point | integer |
|---|---|---|---|
| word 0 | load of round *i* | add of round *i* - 1 | |
| word 1 | store of round *i* - 3 | | `addi` of round *i* |

Round *i* - 2 is under way, too. Its addition is still running.

This gives 2 cycles per element, without unrolling. The store must correct its address: since the load of its round, `x10` has been increased three times, so it writes to `-12(x10)`. Why does the store wait until 7, although its value is ready at 6? In cycle 6, the memory unit loads for another round. All cycles with the same remainder modulo *II* share the same units. Hence the name.

The price: before the loop, some words must fill the pipeline (the *prologue*), and after it, some must empty it (the *epilogue*). And a value that lives longer than *II* cycles would be overwritten by the next round. So one needs several copies of the body with different registers after all, or registers that the hardware renames.

### The smallest interval

How small can *II* become? There are two limits, and one can calculate both before searching.

**The units.** In *II* cycles, each unit can start *II* operations. Our loop has two memory operations and one memory unit: *II* ≥ 2.

**The circles.** Take a sum: `s = s + x[i]`. The addition of round *i* needs the result of round *i* - 1, and it takes 4 cycles. No number of units helps: *II* ≥ 4. In general, look for circles of dependences. A circle with a total latency *L* that reaches back over *D* rounds demands

$$II \ge \frac{L}{D}$$

*Example.* `x[i] = x[i-2] * a + b` with 4 cycles for each of the two operations, and 2 + 1 for loading and storing: 11 cycles over 2 rounds, so *II* ≥ 5.5, rounded up 6. In Figure 37.6, you can see the circle as two chains.

<figure>
<img src="../figures/fig37-6.svg" width="680" alt="Five rounds of the loop over 35 cycles. Each round takes 11 cycles: load 2, multiplication 4, addition 4, store 1. A new round starts every 6 cycles. Round 2 needs the result of round 0, which is there after cycle 11, so round 2 starts in cycle 12. In the same way, round 3 waits for round 1, and round 4 for round 2.">
<figcaption><b>Figure 37.6</b> The example with <i>II</i> = 6. The arrows carry x[i] to the round that needs it as x[i-2]. More units would not help: each chain waits for itself.</figcaption>
</figure>

The larger of the two limits is the goal. The compiler tries to find a plan with this *II*. If it fails, it tries *II* + 1. In most loops, it reaches the limit or comes very close.

These two limits are not a peculiarity of VLIW. An out-of-order core cannot run a loop faster, either (except that its average need not be a whole number)! They are the first thing to calculate for *any* hot loop: how many operations for the busiest unit, and which circle has the largest *L*/*D*? With several partial sums (Section 16.4), you change the *circle*. With a different choice of instructions, you change the *units*.

### Check yourself

1. A loop has 5 memory operations and 3 additions. The machine has 2 memory units and 1 adder. What is the limit of the units?
2. A sum uses `fmadd` with 4 cycles, and the core can start 4 of them per cycle. How many partial sums do you need to use all of it?
3. In the pipelined loop, how many rounds are under way at the same time? How many cycles do 1,000 rounds take?

<details><summary>Answers</summary>

1. Memory: 5/2, rounded up 3. Additions: 3. So 3.
2. With 16 sums. With *k* sums, the circle allows *k* additions in 4 cycles, and the units allow 16 in 4 cycles.
3. A round takes 8 cycles (0 to 7), and one starts every 2: four. 999 · 2 + 8 = 2,006.

</details>

## 37.4 Branches, misses, and Itanium

### Planning across branches

Loops with fixed bodies are the easy part. Ordinary programs have a branch every few instructions, and between two branches, there is little to pack. So the compiler must move instructions *across* branches. Three tools were developed for this:

- **Traces.** Guess the most frequent way through the program from an earlier run, and plan it as if it were one long block. For the case that the program leaves the way, add code that repairs what was moved. A **superblock** is a trace that can be entered only at the top. This makes the repair much simpler, at the price of copies of code.
- **Predication.** Give each instruction a *condition*. If it is false, the instruction does nothing. So `if (a) x = 1; else x = 2;` becomes two instructions with opposite conditions, and no branch. This removes a branch that is hard to predict, but both sides cost time (Section 35.6).
- **Loads ahead of time.** A load is the most important instruction to move up. But if it stands above its `if (p != 0)`, it may read from the address 0, and the program would crash without a reason. So there is a special load that does *not* trap. Instead, it marks its register with a **poison bit**. All that calculate with this register pass the mark on. Only when the original place in the program is reached, a check looks at the bit. If it is set, the load is repeated there, with a trap if necessary. Figure 37.7 follows such a load through three cases.

<figure>
<img src="../figures/fig37-7.svg" width="680" alt="The moved load, the addition, the if, and the check, for three pointers. A good pointer: value, sum, go on, no poison. A null pointer: poison, poison, and the if jumps over the check, so nothing happens. A bad pointer that is not null: poison, poison, go on, and the check finds the poison, loads again, and now traps.">
<figcaption><b>Figure 37.7</b> A load that was moved above its <code>if</code>. Poison is marked with color. A trap comes only in the third case, in which the original program would also have had one.</figcaption>
</figure>

Compare this with Chapter 36: predicting, executing early, holding back traps. It is the same list! Only the place is different. The ROB does with hardware what poison bits do with software.

### Itanium

In 1994, Intel and Hewlett-Packard began a common project with all of these ideas: 128 integer registers, predication for nearly all instructions, loads with poison bits, registers that rotate for pipelined loops, and words of three instructions each. The first *Itanium* came in 2001. Several companies gave up their own processors in its favor.

It was not a bad machine. According to Hennessy and Patterson, Itanium 2 at 1.5 GHz was about 35% faster than the Pentium 4 and the Athlon 64 on the floating-point programs of SPEC. On the integer programs, both of these were about 15% faster. But that was not enough for an expensive chip which ran the existing programs of the PC only slowly. It never accounted for more than half a percent of Intel's processors. The last ones were delivered in 2021.

What was wrong with the idea? The compiler plans, but it does not *see*:

1. **It does not know which loads miss.** It plans with 2 cycles. If one takes 200, an early VLIW stops completely. Itanium goes on until the first instruction that needs the value, but then everything behind it waits, too. An out-of-order core goes around it.
2. **It does not know the addresses.** Can this load move above that store? If the compiler cannot prove it, it must not (or it needs even more hardware for checking).
3. **It has one plan for all cases.** The branch predictor adapts itself to the input of today, the compiler had the input of last year.
4. **The code grows** by copies, repairs, and empty places in the words. It then misses more often in the instruction cache.
5. **The machine is in the program.** With the original VLIW, a new chip with other latencies needs all programs to be compiled again.

To be competitive, Itanium 2 needed branch prediction, a table of registers that are not ready, and renaming after all. Hennessy and Patterson note that it became as complex as the machines that it wanted to replace.

### Where VLIW won

And yet, billions of VLIW processors are in use. Look for places where the five points do not count: loops with fixed bodies, own memories instead of caches, and programs that are compiled for one chip.

- **Signal processors** in phones, for radio, sound, and pictures: Qualcomm's *Hexagon* starts words of up to four instructions.
- **Accelerators** for neural networks: Google's TPUs since the second one have a VLIW core that controls the matrix unit (Chapter 46). When the hardware changes, the network is simply compiled again.
- And *modulo scheduling* is contained in GCC and LLVM. GCC uses it only if one asks for it. It is most useful for simple cores with a fixed order.

So the lesson is not "compilers are too stupid". It is: **plan beforehand what is known beforehand, and decide during the run what is only known then.**

### Check yourself

1. A load is moved above an `if`. The address is invalid, but the `if` is not taken. What happens with a normal load, with a poison bit, and on an out-of-order core?
2. Why did a VLIW with a cache suffer more from misses than one with its own memory?
3. A company wants to use a VLIW in a car, for a camera with fixed filters. What speaks for it? What would you ask?

<details><summary>Answers</summary>

1. The normal load: a trap that the original program would not have had. Poison bit: the register is marked, nobody checks it, nothing happens. Out of order: the ROB notes the trap, but the load is thrown away with the wrong guess, and the trap with it.
2. With its own memory, each load takes the planned time, always. With a cache, the plan is wrong at each miss, and sooner or later everything waits.
3. For it: fixed loops, a known time for each picture, little energy, and only one program. To ask: How good is the compiler for *our* filters, measured? What happens to the programs when the next chip comes? Will the filters be replaced by something with many branches?

</details>

## 37.5 Work during a miss

### Misses together

The largest losses of a modern core are not in additions but in waiting. A load from main memory takes 300 to 500 cycles, and the window is full long before. In 1998, Andrew Glew put it in a title: "MLP yes! ILP no!" What counts is **memory-level parallelism** (MLP): how many misses wait *at the same time*?

*Example.* A program has a miss every 100 instructions, all independent. With a window of 256, the misses at 0, 100, and 200 are under way together: three for the price of one. The next group begins at 300. For a million instructions, this gives 10,000 misses but only 3,334 waits.

The cache must play along: with 3 misses under way, it needs at least 3 MSHRs (Section 27.6), and with prefetching many more.

### Running ahead

More MLP needs a larger window. But the window is the most expensive part of the core: registers, queues, comparisons. Is there a cheaper way to *look* further ahead?

Onur Mutlu and others answered in 2003 with **runahead execution**:

1. The oldest instruction is a load that misses in all caches. The core remembers the state of its registers.
2. It does *not* stop. The load gets a poisoned value, a "don't know", and leaves the ROB. The core goes on. What depends on the poison becomes poisoned, too, and is not calculated.
3. All other loads are executed, and their misses are started. *They are the purpose of the whole thing.*
4. Stores must not change the memory. They write only into a small *runahead cache*, where later loads of the runahead can find them.
5. When the first load has its data, the core throws everything away, goes back to the saved state, and executes the same instructions again. But now, their data are in the cache or on the way.

What about a branch that depends on poison? It cannot be checked. The core follows its guess. If the guess is wrong, it runs along the wrong way, and most of what it fetches from there on is useless.

Figure 37.8 compares both ways with a small calculation.

<figure>
<img src="../figures/fig37-8.svg" width="680" alt="Three loads that miss, 400 cycles each. Without runahead, the core stops after 64 cycles because its window is full. The loads run one after the other, and the last value arrives in cycle 1222. With runahead, the core goes on during the first miss and starts the other two in cycles 75 and 150. The last value arrives in cycle 550.">
<figcaption><b>Figure 37.8</b> Three independent loads that miss, at the instructions 0, 300, and 600. Calculated for 4 instructions per cycle, a window of 256, and 400 cycles per miss.</figcaption>
</figure>

So runahead is a prefetcher that uses the program itself to calculate the addresses. In their simulation of a Pentium 4 with a window of 128 places, it made programs that use the memory heavily 22% faster. The machine already had a normal prefetcher. This was within 1% of a machine with a window three times as large, 384.

What does it cost? Many instructions are executed twice, which needs energy. And it does not help if the *address* of the next miss depends on the one that is missing: a poisoned address cannot be fetched. So lists remain slow. Later proposals follow the chains with vectors, for many rounds of a loop at the same time.

A question of security, too: runahead executes instructions whose results are never used but leave traces in the cache. That is the raw material of Chapter 38.

### Guessing values

Branches are guessed, addresses are guessed, conflicts are guessed. Why not *values*? Mikko Lipasti and others noticed in 1996 that many loads bring the same value as the last time: constants, sizes, flags for errors that never happen. If the core guesses it, the instructions behind the load need not wait. The load is still executed, to check. If the guess was wrong, one repairs as after a wrong branch.

We examined our six programs. Between 2 and 70% of the loads brought the same value as the time before. If one guesses only after eight equal values in a row, between 0 and 38% of the loads are guessed. That sounds good. And the gain? In our model with a width of 8, the average rose from 1.93 to 1.94 instructions per cycle. Only `bytecode` became 5% faster. In this model, all loads hit. So we repeated it with 100 cycles for each miss. This is where a guess should help most. The average rose from 1.81 to 1.82. A wrong guess of a value costs nothing in this model, so these gains are upper limits.

Why so little? The loads with equal values were mostly those that hit anyway, and nobody was waiting for them on the *longest* chain. **Making something fast that is not on the longest chain brings nothing.** This is Amdahl's law for dependences. The guess is worth it if a load is *slow* and much depends on it.

For a long time, no manufacturer admitted to using it. In 2025, researchers showed that Apple's cores since the M3 guess the values of loads after about 250 equal ones, and that this can be used to read secrets out of a browser (*FLOP*).

### Check yourself

1. Misses at the instructions 0, 90, 180, 270, and 360. The miss at 180 needs the value of the one at 90. The window has 256 places. How many waits?
2. Runahead during a miss of 400 cycles, with 4 instructions per cycle: how far does the core look ahead? Which window would do the same?
3. Why does a core save its registers before running ahead, but not its memory?

<details><summary>Answers</summary>

1. First wait: 0 and 90 (180 must wait). Second: from 180 on, 270 and 360 also start. So 2.
2. 1,600 instructions further than the end of its window. A window of 1,600 and more places, which nobody builds.
3. Stores during runahead do not go to the cache, only into a small buffer for loads that run ahead, too. So memory never changes.

</details>

## 37.6 A real core

### Measured

What can the core of the Mac do? We wrote long blocks of equal instructions without dependences and measured the time. How many units of each kind the core has is our conclusion from these times.

**Table 37.3** Instructions per cycle, Apple M3 Max, one large core

| block | per cycle |
|---|---|
| `nop` | 9 |
| `add` | 8 |
| `fmadd` with `double` | 4 |
| `ldr` (hits in L1) | 3 |
| `str` | 2 |
| `mul` | 2 |
| `cmp` and a branch that is not taken, in turns | 4, so 2 branches |
| 4 `add`, 2 `ldr`, 2 `fadd` in turns | 9 |

This is a picture of the machine from outside. Nine instructions enter per cycle. Behind the door, there are 8 units for simple integer operations, but only 2 of them can multiply. There are 4 for floating point, 3 doors for loads, and 2 for stores. But loads and stores together reach only about 3.6 per cycle and not 5, so at least one door serves both. Figure 37.9 puts all this together.

<figure>
<img src="../figures/fig37-9.svg" width="680" alt="A large core of the M3 Max as seen from outside. Nine instructions enter per cycle. Behind the door are 8 integer units, of which 2 can also multiply, 4 units for floating point, and 4 doors to the memory: 2 for loads, 1 for both, 1 for stores.">
<figcaption><b>Figure 37.9</b> The core as Table 37.3 lets us see it. Only the numbers are measured. How the four doors to the memory are divided is the simplest guess that fits them.</figcaption>
</figure>

With the numbers of this table, you can calculate the limit of the units for each loop, as in Section 37.3. A loop with 6 loads and 4 `fmadd` per round needs at least 2 cycles, because of the loads. If it takes 2, no rewriting of the additions will help. If it takes 8, look for a circle, a miss, or a wrong guess.

<div class="side">
**Tools for this.** `llvm-mca` prints this calculation for a piece of machine code, with tables for many cores. uops.info has measured each x86 instruction on many Intel and AMD cores. Both assume that all loads hit in L1.
</div>

### From door to door

Let us follow an instruction through a large core of 2024. The numbers are typical, not exact:

1. The predictor names the next blocks, up to two per cycle, long before they are needed (Section 35.5).
2. The instruction comes from the cache with 32 to about 200 KB, or already decoded from the micro-op cache.
3. 6 to 10 are renamed per cycle. Copies from register to register and zeros are often finished *here*: only the map changes.
4. It waits in one of several queues, for integers, floating point, and memory. Together they have 200 to 400 places.
5. Up to 10 or more start per cycle.
6. Loads look into the L1 cache, the TLB, and the store queue at the same time.
7. The result goes to all that wait for it, and into the register file with 200 to 400 registers.
8. It leaves the ROB with 300 to 600 places, up to 8 or more per cycle.

And the average of all this effort? On the integer programs of SPEC 2006, Intel's i7 6700 of 2015 reached 1.4 instructions per cycle, although it can rename 4 (Hennessy and Patterson). Most of the rest was lost to wrong guesses and misses. The width is for the *good* moments. After a miss or a wrong guess, a queue of work has piled up, and a wide core clears it quickly.

### Wide or many?

Hennessy and Patterson compared three chips of Intel. The Pentium 4 had an extremely long pipeline and 3.8 GHz, Itanium 2 had the highest width of its time, and the i7 of 2008 was more modest in both. On the integer programs, one core of the i7 did three times as much as the Pentium 4, at similar power (but in a newer technology). They see one main reason in the memory. The Pentium 4 had 2 MiB of second-level cache and nothing behind it, the i7 had a third level with 8 MiB. A large cache is easy to build, a pipeline with more than 20 stages is not. They called it "Sometimes bigger and dumber is better."

There is a rule of thumb, named after Fred Pollack of Intel: the speed of a core grows with about the *square root* of its area. Four times the transistors, twice the speed. Four small cores in the same area do *twice* as much as the large one, but only if the work can be divided. This gives the compromise of all chips of today: a few wide cores for what cannot be divided, many small ones for the rest, and special units for matrices.

### Check yourself

1. A loop has 8 `add`, 3 `mul`, and 2 `str` per round and no circle. How many cycles does it need on the Mac at least? What limits it?
2. A program is 20% serial, the rest can be divided perfectly. In the same area, you can build one core with speed 2, or four with speed 1. Which is faster? And one with speed 1.7 plus one small core with speed 1?

<details><summary>Answers</summary>

1. Entry: 13/9 = 1.4. `add`: with 3 `mul` on the same units, 11/8 = 1.4. `mul`: 3/2 = 1.5. `str`: 1. So 1.5 on average, limited by the multiplications.
2. One large: 1/2 = 0.5. Four small: 0.2 + 0.8/4 = 0.4. The mixture: 0.2/1.7 + 0.8/2.7 = 0.41. Four small ones win narrowly. With 30% serial work, it would be 0.5, 0.475, and 0.436: then the mixture wins.

</details>

## Summary

- A superscalar core of width *W* needs *W*(*W* - 1) comparisons for the sources alone when it renames, and about 2*W*² forwarding paths per stage. Wires are the worst part.
- With real branch guesses, width brings less and less: in our model 5% from 8 to 16.
- A VLIW leaves the search to the compiler. A loop can start a new round every *II* cycles. *II* is limited by the busiest unit and by the circle of dependences with the largest *L*/*D*, on *every* machine.
- Itanium failed because misses, addresses, and branches are only known during the run. VLIW lives where they are known before.
- Misses should wait together. Runahead looks far beyond the window, only to start them.
- Making a part fast that is not on the longest chain brings nothing.

This chapter leaves out the scheduling of instructions for a single long pipeline (Chapter 24), register allocation in compilers, the small Arm Cortex-A53 as an example of a core with two pipelines in order, cores that calculate guessed values at the edge of the pipeline (*EOLE*), how loads are repeated when the order of memory demands it (Chapter 43), processors that translate programs into VLIW code while they run, and running several programs on one wide core (Chapter 44).

## Lab 37. Eight at once, and a loop as a pipeline

The files are in [lab-37.zip](https://leorium.com/arch/downloads/lab-37.zip). Start with `wide.h`. `sh run.sh` runs 27 tests.

1. **Predictions.** Answer the six questions in `predict.h` on paper.
2. **A group.** Write the three functions in `group.c`.
3. **Two at a time, in order.** Write `pairs` in `pairs.c`.
4. **A loop as a pipeline.** Write the five functions in `modulo.c`. The tests try your planner on 300 random loops.
5. **Misses that wait together.** Write the three functions in `misses.c`.
6. **Without points: your own core.** `extra/ports.c` measures Table 37.3 on a Mac, and `extra/window.c` the size of the window. Add a kind of instruction, for example a division or a load of 16 bytes. If you have another processor, translate the blocks. Compare your numbers with what others have published.

<details><summary>Hints</summary>

- `rename_group`: in C, you may go through the group one after the other. Read the sources *before* you change the map.
- `pairs`: remember the cycle of the last start, and whether its second place is still free.
- `ii_circles`: calculate longest ways, beginning with 0 for each operation. If something still grows after *n* rounds of improvement, there is a circle with a length above 0.
- `plan`: a recursive function that tries 0 to 31 for operation *i* and then calls itself for *i* + 1. Check only the rules whose operations both have a place.
- `waits`: write down for each miss in *which* wait it was handled.

</details>

## Lab 37B. Your own Pentium

In this lab, you build a model of such a core that counts cycles. It runs RISC-V programs and not x86, so that the simulator of Lab 22 can execute them, and you do not have to decode instructions of 1 to 15 bytes. The rules follow Intel's documents: the pairs, the two caches, the buffer for branches, and the lost cycles. Which entry of the branch buffer is replaced, and in which set it lies, is our own choice. We made one large simplification: a miss always costs 8 cycles. The files are in [lab-37b.zip](https://leorium.com/arch/downloads/lab-37b.zip), and `p5.h` describes all functions. `sh run.sh` runs 53 tests.

1. **Predictions.** Answer the six questions in `predict.h` on paper.
2. **Pairs.** Write `pairable`.
3. **Caches and guesses.** Write one access to a cache with two ways, and the branch target buffer.
4. **Time.** Write `p5_step`. It gets one finished instruction after the other and counts the groups and the lost cycles. The last tests use six real programs and four designs: with one or two pipelines, and with or without the buffer.
5. **A better order.** Write `schedule`, which finds the best order for a block of up to 8 instructions. The last test puts all blocks of the six programs into your order. They must still calculate the same.

**Table 37.4** Instructions per cycle in the model of Lab 37B

| program | one pipeline, no buffer | two pipelines | buffer | both | both, in a better order |
|---|---|---|---|---|---|
| sort | 0.58 | 0.65 | 0.77 | 0.88 | 0.88 |
| queens | 0.68 | 0.82 | 0.90 | 1.16 | 1.17 |
| bytecode | 0.65 | 0.70 | 0.74 | 0.81 | 0.84 |
| parse | 0.74 | 0.88 | 0.88 | 1.11 | 1.12 |
| shrink | 0.76 | 0.91 | 0.93 | 1.19 | 1.25 |
| life | 0.61 | 0.69 | 0.79 | 0.96 | 0.96 |

For all six programs, guessing branches brings at least as much as the whole second pipeline (for *parse*, about the same). And with the buffer, the second pipeline brings more than without it. Two improvements that remove *different* losses help each other: the less time is lost to branches, the more of it consists of instructions that could start together.

Figure 37.10 shows what is still lost when both are there.

<figure>
<img src="../figures/fig37-10.svg" width="680" alt="Share of the cycles that are lost in the model with two pipelines and the buffer. Sort: 8.3 percent for addresses, 5.1 for misses and banks, 16.5 for wrong guesses. Queens: 0.9 percent for addresses, 0.0 for misses and banks, 13.0 for wrong guesses. Bytecode: 18.4 percent for addresses, 0.9 for misses and banks, 13.4 for wrong guesses. Parse: 6.5 percent for addresses, 0.1 for misses and banks, 13.4 for wrong guesses. Shrink: 10.3 percent for addresses, 2.3 for misses and banks, 3.2 for wrong guesses. Life: 9.5 percent for addresses, 0.1 for misses and banks, 19.9 for wrong guesses.">
<figcaption><b>Figure 37.10</b> Lost cycles as a share of all cycles, with two pipelines and the buffer. For <i>bytecode</i> and <i>shrink</i>, waiting for addresses costs more than wrong guesses.</figcaption>
</figure>

Then two tasks without points. Work in a copy, since the tests fail when the rules change. `sh measure.sh` prints the columns of Table 37.4 for your functions, and the share of instructions in pairs.

1. **The special pair.** Let `pairable` also accept a calculation (`addi`, `sub`, `slt`, and so on) and a branch that reads its result. Before you measure: which programs gain most? Compare the gain with that of `schedule`.
2. **Your own change.** For example, 512 entries in the buffer, a data cache of 16 KB, a second shifter, or a third pipeline. Which one gives most, and what would it cost?

<details><summary>Hints</summary>

- Part 2: fields that an instruction does not use are 0. So you may compare `rs1` and `rs2` without asking whether they are used.
- Part 3: with the newest entry always in front, "replace the oldest" means: move all others back by one.
- Part 4: remember which registers the open group writes, and which ones the group before it wrote. A new group makes the first into the second.
- Part 4: a wrong guess comes at the end of a group. It is the *next* group that then has no early register to wait for.
- Part 5: for 8 instructions, there are at most 40,320 orders, and usually most of them are forbidden. A function that puts one instruction after the other and calls itself finds them all.

</details>

<details><summary>What the special pair brings</summary>

Queens gains 11%, from 1.16 to 1.29, and life 8%. In both, about every tenth instruction is a branch that reads the result directly before it. Most of these are not the end of a loop but an `if` inside one. In the other four programs, it is about every twentieth, and they gain 2 to 5%. The best order of `schedule` brings 0 to 6%, and for *shrink* it even wins.

For x86, the rule is more important than for RISC-V. A RISC-V branch compares two registers by itself. An x86 branch only tests *flags*, which an instruction before it has set, often the one directly before.

How good can such a model be? The designers of the Pentium also had a simulator that counted the cycles of recorded programs. They write that the performance of the finished systems was within 2% of what had been predicted before. For our model, nobody has made this comparison. It leaves out address translation, floating point, full write buffers, and the time in which the bus is busy, and a miss always costs 8 cycles.

</details>

## Quiz 37

Allow 65 minutes, on paper, without a computer. Questions 9 to 12 are of the kind that a graduate course asks.

1. Rename this group of three with the map x1 → p7, x2 → p9 and the free registers p20, p21, …: `add x2, x1, x2`; `sub x1, x2, x2`; `or x2, x1, x2`.
2. How many comparators do the sources need when 10 instructions are renamed? By which factor do the forwarding paths grow from 4 to 10?
3. Why does the delay of the forwarding wires hardly fall with smaller transistors?
4. A loop has 4 loads, 2 stores, and 6 additions, on a machine with 2 memory units and 2 adders. Its only circle has 6 cycles and reaches back 2 rounds. What is the smallest *II*?
5. In a pipelined loop with *II* = 3, one operation starts in cycle 4 and another one in cycle 10. Can they use the same unit?
6. What is the difference between predication and prediction? When is each of them better?
7. Name two facts that an out-of-order core knows and a compiler does not.
8. Misses at the instructions 0, 50, 100, and 400. The window has 128 places. How many waits, and what is the MLP?
9. **A loop with two limits.** `for (i …) s = s * r + a[i];` The machine starts one load, one multiplication, and one addition per cycle. Latencies: load 2, multiplication 3, addition 3. (a) Calculate the two limits of *II*. (b) An out-of-order core with width 8 and a window of 512 executes the loop. How fast? (c) Change the *calculation* so that *II* = 1.5 per element is possible. (Tip: $s r^2$.) What do you need in addition? (d) Why does no compiler do this for `double` on its own?
10. **Clusters.** A core has 8 units in two clusters of 4. Results reach the own cluster in the next cycle, and the other one a cycle later. (a) A program is a single chain of additions. How fast does it run if the core distributes the instructions in turns? And with the best choice? (b) A program has 8 independent chains. What is the best distribution? (c) Give a simple rule for the hardware which cluster an instruction should go to. When does this rule fail? (d) A forwarding path across the whole core would need 1.3 cycles. The alternatives are a clock that is 1.3 times as slow, 2 cycles for all forwarding, or clusters. What do you need to know about the programs to decide?
11. **Runahead or a prefetcher?** A core has a width of 4, a window of 200, and misses of 400 cycles. A program walks through an array of pointers and reads one value behind each of them: `s += *p[i];` The array itself is in the cache, the values are not. A round has 10 instructions. (a) How many waits per 1,000 rounds without help? (b) What does a stride prefetcher do (Section 29.4)? (c) And runahead? How many waits are left, if there are enough MSHRs? How many MSHRs would that be? (d) The memory can handle at most 40 of these misses at the same time. How long do 1,000 rounds take at least? (e) Now it is a list: `p = p->next; s += p->value;` What do both of them do?
12. **The right width.** The cores of Figure 37.4 with widths of 2, 4, and 8 reach 1.20, 1.64, and 1.93 instructions per cycle. Suppose their areas are 1, 2, and 4.5 units, and their energy per instruction 1, 1.4, and 2.2. All have the same clock. (a) Calculate speed per area and energy × time for a fixed piece of work. Which one wins in each? (b) You have 18 units of area, and the work can be divided perfectly. Which cores do you take, and how fast is the chip? (c) The chip may use only so much power as 6 cores of width 2. Now which? (Power = energy per instruction × instructions per time.) (d) 10% of the work cannot be divided. Compare 18 small cores with one core of width 8 and 13 small ones. (Area only, all small cores also help with the parallel part, the large one, too.)

<details><summary>Answers</summary>

1. `add p20, p7, p9`; `sub p21, p20, p20`; `or p22, p21, p20`.
2. It needs 10 × 9 = 90. The paths grow by 100/16 = 6.25 times.
3. The delay of a wire comes from its resistance and capacitance. If it becomes thinner, its resistance grows. If everything shrinks, the wire becomes shorter, but its delay stays about the same.
4. Memory: 6/2 = 3. Additions: 6/2 = 3. Circle: 6/2 = 3. So 3.
5. No. 4 mod 3 = 1, 10 mod 3 = 1.
6. Prediction *guesses* the way and executes one side. Predication executes *both* sides and throws one away. Prediction is better if it is nearly always right. Predication is better for short sides and a branch like a coin toss.
7. Which loads miss, which addresses are equal, which way the branches go with today's input. (Two of them.)
8. 0, 50, 100 together, then 400: 2 waits. 4/2 = 2.
9. (a) Units: 1. The circle of multiplication and addition: 6 cycles over one round, so 6. (b) Also 6 cycles per round. The circle holds for each machine. (c) $s_{i+2} = s_i r^2 + (a_i r + a_{i+1})$. The circle still has a multiplication and an addition, 6 cycles, but reaches back 2 rounds: 3 per element. Four elements at once, with $r^4$: 1.5. One needs $r^2, r^3, r^4$ beforehand and more multiplications: per 4 elements, four multiplications and four additions, which is 1 per element, so the units allow it. (d) The rounding is different, so the result changes in its last places. The compiler may do it only if one allows it (Section 5.8).
10. (a) In turns: each result must go to the other cluster, 2 cycles per addition, half the speed. Best: all in one cluster, 1 per cycle. (b) 4 chains in each. (c) Send it to the cluster where its (last) source is calculated, unless that one is much fuller than the other. It fails when two chains from different clusters meet, or when one long chain with many side branches fills one cluster. (d) How often a result is needed in the very next cycle, that is, how many instructions lie on long chains of short operations. If many do, 2 cycles for all is the worst. If the dependences can be separated, clusters are the best.
11. (a) 200/10 = 20 rounds per window: 1,000 / 20 = 50 waits. (b) It recognizes the loads of `p[i]`, but these hit anyway. The addresses behind them have no constant step. So nothing. (A prefetcher that looks at the values, Section 29.5, would help here. It is made for exactly this case.) (c) 400 · 4 = 1,600 instructions further, 180 rounds in total: 1,000 / 180 = 5.6, so 6 waits. 180 MSHRs, much more than real cores have. (d) 1,000 / 40 · 400 = 10,000 cycles. (e) Nothing. The address of the next element is the value that is missing: poison.
12. (a) Speed per area: 1.20, 0.82, 0.43: width 2. Time is 1/speed, so energy × time: 1/1.20 = 0.83, 1.4/1.64 = 0.85, 2.2/1.93 = 1.14: width 2, just before 4. (b) 18 cores of width 2: 21.6 instructions per cycle. (9 · 1.64 = 14.8, 4 · 1.93 = 7.7.) (c) Power of a core: 1.20, 2.30, 4.25. The limit is 7.2. Width 2: 6 cores, 7.2 instructions per cycle. Width 4: 3 cores, 4.9. Width 8: 1 core, 1.93. Width 2 again, since it needs the least energy per instruction. (d) Work 1: 18 small cores: 0.1/1.20 + 0.9/21.6 = 0.083 + 0.042 = 0.125. The mixture: 0.1/1.93 + 0.9/(1.93 + 13 · 1.20) = 0.052 + 0.051 = 0.103. The mixture is 1.21 times as fast.

</details>

If you missed question 1, 2, 3, or 10, go back to Section 37.2; 4, 5, or 9: 37.3; 6 or 7: 37.4; 8 or 11: 37.5; 12: 37.6.

## Key terms

| Term | 中文 | Meaning |
|---|---|---|
| superscalar | 超純量 | starts several instructions per cycle and finds them itself |
| issue width | 發送寬度 | how many instructions can start per cycle |
| bypass, forwarding network | 旁路網路 | the paths from all results to all inputs |
| cluster | 叢集 | a group of units with fast paths among themselves |
| micro-op cache | 微指令快取 | a cache for decoded instructions |
| macro-op fusion | 巨集指令融合 | two instructions become one operation |
| VLIW | 超長指令字 | the compiler packs parallel operations into one word |
| initiation interval | 啟動間隔 | cycles between the starts of two rounds |
| software pipelining, modulo scheduling | 軟體管線化、模數排程 | rounds of a loop overlap like instructions in a pipeline |
| trace, superblock | 軌跡、超級區塊 | a frequent way through several blocks, planned as one |
| predication | 述詞執行 | each instruction has a condition |
| poison bit | 毒化位元 | marks a value that must not be used |
| memory-level parallelism | 記憶體層級平行度 | how many misses wait at the same time |
| runahead execution | 預先執行 | going on during a miss, only to find more misses |
| value prediction | 值預測 | guessing the result of a load |

## References

1. John L. Hennessy and David A. Patterson, *Computer Architecture: A Quantitative Approach*, 6th ed., Morgan Kaufmann, 2019. Opening of Chapter 3, p. 167 (Itanium's share of Intel's sales); Section 3.12, "Putting It All Together: The Intel Core i7 6700 and ARM Cortex-A53", pp. 247–258 (macro-op fusion, the i7 6700); Section 3.13, "Fallacies and Pitfalls", pp. 258–264 (the three chips of Intel); Section H.5, "Hardware Support for Compiler Speculation", pp. H-27–H-32 (poison bits); Section H.6, "The Intel IA-64 Architecture and Itanium Processor", pp. H-32–H-43; Section H.7, "Concluding Remarks", pp. H-43–H-44. Section H.3, "Scheduling and Structuring Code for Parallelism", pp. H-12–H-23, treats traces.
2. Onur Mutlu, Jared Stark, Chris Wilkerson, and Yale N. Patt, "Runahead Execution: An Alternative to Very Large Instruction Windows for Out-of-order Processors", *HPCA 2003*, pp. 129–140. [doi:10.1109/hpca.2003.1183532](https://doi.org/10.1109/hpca.2003.1183532). Worth reading in full. Its first pages explain with one picture why windows fill up.
3. Subbarao Palacharla, Norman P. Jouppi, and J. E. Smith, "Complexity-Effective Superscalar Processors", *ISCA 1997*, pp. 206–218. [doi:10.1145/264107.264201](https://doi.org/10.1145/264107.264201). Worth reading in full. The picoseconds are old, but the way of asking is not: which part grows how fast?
4. Andrew Glew, ["MLP yes! ILP no!"](https://people.eecs.berkeley.edu/~kubitron/asplos98/abstracts/andrew_glew.pdf), Wild and Crazy Idea Session, *ASPLOS 1998*.
5. Mikko H. Lipasti, Christopher B. Wilkerson, and John Paul Shen, "Value Locality and Load Value Prediction", *ASPLOS 1996*, pp. 138–147. [doi:10.1145/237090.237173](https://doi.org/10.1145/237090.237173).
6. Jason Kim, Jalen Chuang, Daniel Genkin, and Yuval Yarom, "FLOP: Breaking the Apple M3 CPU via False Load Output Predictions", *USENIX Security 2025*, pp. 2595–2614.
7. Fred J. Pollack, "New Microarchitecture Challenges in the Coming Generations of CMOS Process Technologies", keynote talk, *MICRO 1999*. The rule about area.
8. Donald Alpert and Dror Avnon, "Architecture of the Pentium Microprocessor", *IEEE Micro* 13(3), 1993, pp. 11–21. [doi:10.1109/40.216745](https://doi.org/10.1109/40.216745). By two of its designers. It is short and very readable. The rules for pairs are from here.
9. Intel Corporation, *Intel Architecture Optimization Manual*, order number 242816, 1997. The lost cycles for branches and addresses, and the rule for pairs with `jalr` (as for jumps through a register).
10. *XiangShan*, a large open core from China, written in Chisel. To see how such a core solves all this, look at it. Its folder for loads and stores has one file for each of the problems of Section 36.5.
11. Tom's Hardware, ["Intel Delivers Last Itanium CPUs"](https://www.tomshardware.com/news/last-itanium-shipment), 2021.
