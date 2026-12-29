# Chapter 36. Out-of-order execution

An instruction waits for data from memory. Behind it stand a hundred others, and most of them do not need this data. In our pipeline, they all wait too. The fast core of a phone, a laptop, or a server does something else: it lets them overtake. It executes hundreds of instructions in an order that nobody wrote down, and still, no program can tell.

This chapter shows how that works. It needs three ideas: *new names* for registers, a *queue* in which instructions wait for their values and not for their turn, and a *list* that puts everything back in order at the end.

By the end of this chapter, you can:

- rename the registers of a program, and say when a physical register is free again;
- calculate cycle by cycle when each instruction starts, with and without renaming;
- explain how the reorder buffer makes traps precise and repairs wrong guesses;
- follow a load through the store queue;
- say what limits a real core: the window, the guesses, or the memory;
- write programs that give such a core something to do.

You need Chapters 8, 12, 16, 23, 27, and 35.

## 36.1 Waiting

### A load and four others

Here are five instructions:

```text
1  lw   x5, 0(x10)
2  addi x6, x5, 1
3  addi x5, x0, 7
4  add  x7, x5, x5
5  sw   x7, 0(x11)
```

Only instruction 2 needs the loaded value. Instructions 3, 4, and 5 form a separate small calculation. They happen to use the name x5 again, but for another value. A pipeline that keeps the order (it is called **in-order**) stops at instruction 2 until the load is finished. If the load goes to main memory, that is 300 cycles or more, and a core that could start 4 instructions per cycle loses more than a thousand places.

### Limits of the compiler

Could the compiler not put instruction 2 at the end? Sometimes, and it does. But it does not know which load will miss in the cache. That changes from one run to the next, and from one round of a loop to the next. Often it does not know, either, whether a store and a load use the same address. And it can hardly move instructions across a branch whose direction it does not know. The hardware sees all this, at the moment when it happens.

So the processor looks for work itself. It keeps a **window** of instructions. Each stays in it until it and all older ones are finished. In each cycle, it starts those whose values are ready. This is **out-of-order execution**. What remains is the order that the *data* demands: an instruction cannot start before its inputs exist. This is called **dataflow** order, and in the 1970s and 1980s, there were attempts to build whole computers around it, without a program counter. They had no commercial success. But inside the window, the idea has won.

### What it brings

We let the six programs of Chapter 35 run through a model. It looks only at time: which instruction can start when. A load takes 4 cycles, everything else 1. The guesses for branches are those of the predictor with a choice between two tables, and after a wrong one, 10 cycles pass before new instructions arrive. In this first table, every load hits in the cache. Misses come in Section 36.6. The model is simple. All units can do everything, the number of instructions per cycle is the only limit, wakeup is perfect, and a load that does not know the address of an older store always guesses right. Real cores are below these numbers.

**Table 36.1** Instructions per cycle on average over the six programs.

| core | real guesses |
|---|---|
| 1 per cycle, in order | 0.66 |
| 4 per cycle, in order | 0.89 |
| 4 per cycle, window of 256, no renaming | 1.07 |
| 4 per cycle, window of 64, renaming | 1.64 |
| 8 per cycle, window of 512, renaming | 1.93 |

(The average is taken over the times, that is, the harmonic mean. Without renaming, a window of 64 gives the same 1.07.)

Four times as many units in order bring only a third more speed. To let instructions overtake helps little if they get in each other's way through names. Only with new names is the gain large. So we begin with the names.

### Check yourself

1. Which of the five instructions could start in cycle 2, if only true dependences counted?
2. Why does a compiler with perfect knowledge of the *program* still not reach what the hardware can do?

<details><summary>Answers</summary>

1. Instructions 1 and 3. Instruction 4 needs 3, 5 needs 4, and 2 needs 1.
2. It does not know the *data*: which loads miss, which way a branch goes, and which addresses are equal. All this differs from run to run.

</details>

## 36.2 New names

### False dependences

Section 23.3 named three kinds of dependence. Instruction 2 reads x5 after instruction 1 wrote it, **RAW**, a true one: a value flows. The others are:

- **WAR**: instruction 3 writes x5 after instruction 2 has read it. If 3 went first, 2 would read a 7.
- **WAW**: instructions 1 and 3 both write x5. If 1 finished last, the wrong value would remain.

No value flows in these two. They exist only because a program has 31 names for all its values, and uses each again and again. With more names, they would be gone. More names in the instruction set would cost bits in every instruction, and old programs would not have them. So the processor gives out new names in secret. Figure 36.1 shows what that would change.

<figure>
<img src="../figures/fig36-1.svg" width="680" alt="The dependences between the five instructions. Left, with the names of the program: 2 needs x5 from 1, 4 needs x5 from 3, and 5 needs x7 from 4. These are true. Two more are false: 3 must not write x5 before 2 has read it, and not before 1 has written it. Right, if each value has a name of its own: only the true ones are left, a chain from 1 to 2 and a second one from 3 to 4 to 5.">
<figcaption><b>Figure 36.1</b> The dependences between the five instructions. Without the false ones, instructions 3, 4, and 5 need nothing from the load.</figcaption>
</figure>

### Map and free list

The core has many more registers than the program knows, for example 64 or 300. These are the **physical registers**, p0, p1, and so on. A small table, the **map**, says for each of the 32 names in which physical register its newest value is, or will be. A second one, the **free list**, contains the physical registers that nobody uses.

For each instruction, in program order:

1. Look up the sources in the map.
2. If it writes a register, take a new physical register from the free list and enter it into the map.

Let the map start with x5 → p5, x6 → p6, and so on, and the free list with p32, p33, p34, p35:

**Table 36.2** Renaming the five instructions.

| before | after | map now |
|---|---|---|
| `lw x5, 0(x10)` | p32 ← memory[p10] | x5 → p32 |
| `addi x6, x5, 1` | p33 ← p32 + 1 | x6 → p33 |
| `addi x5, x0, 7` | p34 ← 0 + 7 | x5 → p34 |
| `add x7, x5, x5` | p35 ← p34 + p34 | x7 → p35 |
| `sw x7, 0(x11)` | memory[p11] ← p35 | |

Read the middle column. Each physical register is written only once. All false dependences are gone, and the true ones are visible at a glance: p32 leads from 1 to 2, p34 from 3 to 4, p35 from 4 to 5. x0 is not renamed, for its value never changes.

<figure>
<img src="../figures/fig36-2.svg" width="680" alt="Five instructions over time. Without renaming, instruction 3 waits until instruction 2 has read the old x5, and the last one starts in cycle 8. With renaming, instructions 3, 4, and 5 run while the load is still waiting, and the last one starts in cycle 4.">
<figcaption><b>Figure 36.2</b> The five instructions on a core that can start several per cycle. All are in the window from cycle 1 on. Without renaming, instruction 3 must wait until 2 has read the old x5.</figcaption>
</figure>

### Free again

When can a physical register go back to the free list? This question is harder than it looks. p32 holds the value of instruction 1. After instruction 3, the map does not mention it any more. But instruction 2 may still be waiting to read it. And if a trap happens at instruction 2, the old x5 is needed again, for the program must see the state *before* instruction 3.

The common answer is simple and safe. Instruction 3 remembers which register x5 had *before*: p32. When instruction 3 is finished for good, together with everything older, nobody can ever ask for p32 again. Then it is free. Figure 36.3 shows all registers of the example.

<figure>
<img src="../figures/fig36-3.svg" width="680" alt="Physical registers before and after the five instructions are renamed. Before: x5, x6, x7 stand for p5, p6, p7, and p32 to p35 are on the free list. After: x5 stands for p34, x6 for p33, x7 for p35. The registers p5, p6, p7, and p32 have no name any more, but they are still occupied. p5 becomes free when instruction 1 is finished for good, p6 with 2, p7 with 4, and p32 with 3.">
<figcaption><b>Figure 36.3</b> The registers before and after renaming. Four of them have lost their name but must still be kept. "Free after 3" means: when instruction 3 is finished for good.</figcaption>
</figure>

So a register is occupied for much longer than its value is used. This sets the number needed. 32 always hold the state of the program, and each instruction in the window that writes a register needs one more. With a window of 256 and three writers among four instructions, that is 32 + 192 = 224.

### A measurement

We can see this number on our Mac. The program has two loads that both go to main memory, with *n* additions after each. As long as the core can get from the first load to the second one without waiting, both are on the way together.

<figure>
<img src="../figures/fig36-4.svg" width="680" alt="Time for two loads that both miss, with n additions between them, on an Apple M3 Max. Up to 330 additions, about 120 nanoseconds. From 350 on, 200 or more.">
<figcaption><b>Figure 36.4</b> Two loads from main memory, separated by additions, on an Apple M3 Max. The jump shows where the core runs out of something. Beyond it, the times vary between runs.</figcaption>
</figure>

Up to 330 additions, two loads take as long as one. From about 350 on, they come one after the other. With `nop` instead of additions, which do nothing and need no register, the limit is only beyond 1,250. So it was not the window that was full first, but the physical registers: about 330 can be given out. Henry Wong published this method in 2013, and with it, one can measure many hidden sizes.

### Check yourself

1. Rename: `add x1, x2, x3`; `sub x2, x1, x1`; `add x1, x2, x1`. The map starts with xi → pi, the free list with p32, p33, p34.
2. Which registers become free when the three instructions are finished for good?
3. A core has 96 physical registers. How many writing instructions can be under way?

<details><summary>Answers</summary>

1. p32 ← p2 + p3; p33 ← p32 − p32; p34 ← p33 + p32. In the third instruction, the source x1 is still p32. Look up first, then give the new name.
2. p1, then p2, then p32.
3. 96 − 32 = 64.

</details>

## 36.3 The queue

### Waking up and choosing

After renaming, an instruction goes into the **issue queue**. There it waits for its sources. To *issue* means to send it to a unit for execution.

<figure>
<img src="../figures/fig36-5.svg" width="680" alt="An out-of-order core. In program order: fetch and predict, rename, then into the reorder buffer and the issue queue. Out of order: the issue queue sends ready instructions to the units, which read and write the physical registers and tell the queue which values are ready. In program order again: the reorder buffer lets the oldest instructions leave.">
<figcaption><b>Figure 36.5</b> The parts of an out-of-order core. The queue and the units work in any order. Before and after them, the order of the program holds.</figcaption>
</figure>

When a unit knows that its result will be ready, it announces the *number* of the physical register to the whole queue. Each waiting instruction compares it with the numbers of its two sources. If all sources are there, it is ready. This is called **wakeup**. Then a second circuit, **select**, chooses among the ready ones, as many as there are free units, and usually prefers the oldest. Figure 36.6 shows the moment when instruction 3 is about to finish.

<figure>
<img src="../figures/fig36-6.svg" width="680" alt="An issue queue with three waiting instructions. Instruction 3 announces that p34 will be ready. All sources are compared with p34. Instruction 2 waits for p32: not equal. Instruction 4 needs p34 twice: both are equal, so it is ready and is sent to a unit. Instruction 5 waits for p35: not equal.">
<figcaption><b>Figure 36.6</b> Wakeup and select. The number p34 goes to all sources in the queue. Only instruction 4 has everything now.</figcaption>
</figure>

Both must happen in one cycle. Why? If `add` wakes up its user one cycle too late, each chain of additions runs at half speed. And chains are everywhere. So the queue is one of the most critical places of a core. With *n* places, 2 sources, and *w* results per cycle, it needs 2*nw* comparisons in each cycle. 97 places and 8 results: 1,552. This is why the issue queue is much smaller than the window. Instructions leave it soon after they start, not when they are finished.

Loads make this even harder. When a load starts, nobody knows whether it hits. If its users waited for the answer, they would always lose cycles. So the queue *bets* on a hit and wakes them up early. For this, an instruction must keep its place in the queue for a few cycles after its start, until it is certain that its inputs were really there. If the bet is lost, it starts again from there (**replay**).

### Tomasulo's machine

The idea is old. Around 1965, Robert Tomasulo at IBM worked on the floating-point part of the System/360 Model 91, a computer for science. The instruction set had only 4 floating-point registers, so names were extremely short. He gave the units a few waiting places, the **reservation stations**. An instruction goes there with its values. If a value is still missing, it takes the number of the station that will calculate it, a **tag**. When a station has its result, it sends it, together with its tag, over a line to all others, the **common data bus**. Whoever waits for this tag takes the value.

Here is our example in Tomasulo's way. Instruction 1 is waiting in station L1 for memory, and 2 has come to A1:

| station | operation | first value | second value |
|---|---|---|---|
| L1 | load | address | |
| A1 | add | *waits for L1* | 1 |
| A2 | add | 0 | 7 |

The register table says: x5 comes from A2. Instruction 3 has overwritten the entry "L1". But A1 has already noted L1, so it gets the right value. The tag is a new name: this is renaming, long before the word was used for it. In his paper, a loop takes 11 cycles per round with the bus, and 17 without.

**Table 36.3** The same ideas, then and now.

| | Tomasulo 1967 | today |
|---|---|---|
| new name | number of the station | number of the physical register |
| values wait | in the stations | in the physical registers |
| ready is told by | common data bus, with the value | wakeup, with the number only |
| precise traps | no | yes, with the reorder buffer |

Today, values are large, some with 512 bits, and it would be wasteful to copy them into waiting places. So only numbers wait, and the value is read at the start, or caught from the unit directly (*forwarding*, Section 23.3).

Another early machine, the CDC 6600 by Seymour Cray and James Thornton (1964), let instructions overtake with a table called the **scoreboard**. It had no renaming. If an older instruction still had to write the same target, the new one stopped, and everything behind it stopped too. If the old value still had to be read, the new one could calculate, but had to wait before it wrote. Our line "no renaming" in Table 36.1 is kinder: there, only the instruction itself waits.

### Check yourself

1. Why can the issue queue be smaller than the window?
2. An `add` takes 1 cycle, and wakeup and select together take 2 instead of 1. How long does a chain of 100 additions take? And 100 independent ones, with 4 units?
3. Tomasulo's machine: two instructions wait for the same tag. How often must the result be sent?

<details><summary>Answers</summary>

1. An instruction leaves the queue soon after it starts to execute. In the window, it stays until it and all older ones are finished.
2. The chain: about 200 cycles instead of 100. The independent ones: still about 25, for none has to wake up another.
3. Once. All stations listen to the bus.

</details>

## 36.4 Back in order

### The reorder buffer

Now a load that was overtaken causes a page fault. Instructions 3, 4, and 5 have already been executed. But the operating system must find a state as if nothing after the load had happened. It should bring the page and start again at the load (Section 31.5). And the same is needed after a wrongly guessed branch.

The remedy is a list of all instructions in the window, in program order: the **reorder buffer**, ROB. In 1985, James Smith and Andrew Pleszkun compared it with other methods. An instruction enters at the end when it is renamed. When it has been executed, it is marked as done. Only the *oldest* one may leave, when it is done. This is called **commit** or *retire*. Then

- its new register belongs to the state of the program;
- the register that its name had before becomes free;
- a store may write to the cache. Not earlier: nobody can take back what others have seen.

Several can commit in one cycle, but always the oldest first.

**Table 36.4** The life of the five instructions, with renaming. A result is ready in the cycle after the last one of execution, and an instruction can commit one cycle later.

| | enters | starts | result | commits |
|---|---|---|---|---|
| 1 `lw` | 1 | 2 | 6 | 7 |
| 2 `addi` | 1 | 6 | 7 | 8 |
| 3 `addi` | 1 | 2 | 3 | 8 |
| 4 `add` | 1 | 3 | 4 | 8 |
| 5 `sw` | 1 | 4 | 5 | 8 |

Instruction 3 is finished in cycle 3 and waits until cycle 8 to commit. Figure 36.7 shows the same as a picture.

<figure>
<img src="../figures/fig36-7.svg" width="680" alt="The five instructions in the reorder buffer, cycles 1 to 8. Each waits, runs, is done, and commits. The load runs in the cycles 2 to 5 and commits in 7. Instruction 3 runs in cycle 2 and is done in cycle 3, but it commits only in cycle 8, together with 2, 4, and 5. The register p32 is occupied from cycle 1 to cycle 8. Its value is there from cycle 6 on, and is read only once, in cycle 6.">
<figcaption><b>Figure 36.7</b> Table 36.4 as a time line. They run in any order and leave in the order of the program. Below, the register p32: it is occupied for eight cycles and read in one.</figcaption>
</figure>

### Traps

If an instruction fails, nothing happens at first. The failure is only noted in its place in the ROB. Perhaps it stands behind a wrong guess and should never have been executed! Only when it is the oldest one is the failure real. Then the core removes everything from the ROB, puts the map back, and jumps to the trap handler. So the trap is precise (Section 12.3), without any effort for the programs.

### Wrong guesses

After a wrong guess, everything *younger* than the branch must go, and everything older must stay. The issue queue, the store queue, and the ROB remove the young ones. The map must be put back to its state at the branch. There are two ways:

- **Walk back.** Go through the ROB from the end to the branch. For each instruction, enter the *old* register into the map again and put the new one back on the free list. This needs no additional memory, but it takes time, a few instructions per cycle.
- **Checkpoint.** At each branch, copy the whole map. After a mistake, take the copy, in one cycle. But copies are expensive, so there are only some.

<figure>
<img src="../figures/fig36-8.svg" width="680" alt="The reorder buffer after a wrong guess, oldest first: lw x7, the branch, then add x5, sub x6, and lw x5, which must go. The map after each instruction: at the branch x5 is p44 and x6 is p45. After the add, x5 is p50. After the sub, x6 is p51. After the lw, x5 is p52. Walking back restores one entry per step, in three steps. A checkpoint of the map at the branch is copied back in one step.">
<figcaption><b>Figure 36.8</b> Two ways to restore the map after a wrong guess. The old names in the reorder buffer lead back step by step, or a saved copy replaces the map at once.</figcaption>
</figure>

Many designs combine both. In the meantime, the front end already fetches from the right place. Chapter 35 counted 10 to 20 cycles for a wrong guess. But for the core, the loss can be larger. A branch that depends on a load from main memory is decided only after 300 cycles. If the guess was wrong, all the work since then was for nothing.

<div class="side">
**The wrong path leaves traces.** Map, registers, and store queue are repaired. The caches are not. A load on the wrong path brings its line into the cache, and one can measure that. Chapter 38 is about the consequences.
</div>

### Check yourself

1. The core works on: 1 a load that misses, 2 a division by a register, 3 a load from a forbidden address. Instruction 3 has already failed. When does the trap happen? What if instruction 2 is a branch, and it turns out that the guess was wrong?
2. Why does a store wait for commit, although its value has been ready for a long time?
3. Walk back over: `add x1…` (new p40, old p8), `sub x1…` (new p41, old p40). What must be done, and in which order? What is wrong with the other order?

<details><summary>Answers</summary>

1. When 1 and 2 are done and have left, and 3 is the oldest. If 2 was a wrongly guessed branch, 3 is removed, and the trap never happens.
2. It could be behind a wrong guess or a failing instruction. A register can be taken back by the map, but memory is seen by others and cannot be.
3. The youngest first: x1 → p40, p41 is free; then x1 → p8, p40 is free. In the other order, x1 would end with p40, which is a free register.

</details>

## 36.5 Memory

### The problem with addresses

Registers have names that stand in the instruction. Dependences between them are known at once. For memory, this is different:

```text
sw x7, 0(x11)
lw x8, 0(x12)
```

Is there a dependence? Only if x11 and x12 are equal, and this is not known before both have been calculated. Renaming does not help.

### The store queue

Stores wait in the **store queue** until they commit, and a little longer until the cache has time. So the newest value of a byte is perhaps not in the cache but in this queue. The queue also removes the false dependences in memory. Stores write to the cache only after commit, in the order of the program. So two stores to one address cannot end in the wrong order, and no store can destroy a value that an older load still has to read. Only RAW remains: a load that needs the value of an older store.

Therefore, each load must look through all *older* stores in the queue, and find the *youngest* of them that writes to its address.

There are these cases:

- No store matters. The load takes the value from the cache.
- A store contains all bytes of the load. The value is taken directly from the queue. This is **store-to-load forwarding**, and takes about as long as a hit in the cache.
- A store contains only some of the bytes, for example a byte was written and now the whole word is read. The queue would have to mix bytes from different places. Most cores do not do that for all cases. They wait until the store is in the cache, which costs 10 cycles or more.
- The address of an older store is not known yet, and no store between it and the load contains all the bytes. Then nobody can say.

<figure>
<img src="../figures/fig36-9.svg" width="680" alt="A load from 0x200 and the stores around it, from old to young. The first store has an unknown address. The second writes 8 to 0x200. The third writes 3 to 0x204. Then comes the load. The fourth store, younger than the load, writes 9 to 0x200. The load takes 8 from the second store, the youngest older one with its address. The unknown address is older than that, so it does not matter.">
<figcaption><b>Figure 36.9</b> A load looks through the older stores, from the youngest to the oldest, and takes the first one that fits.</figcaption>
</figure>

### Another bet

What should a load do in the last case? Waiting is safe. But if an address depends on a load that misses, all later loads would wait for hundreds of cycles, although nearly always, there is no conflict.

So the load bets again: *there is no conflict*. It takes the value from the cache and goes on. When the store learns its address, it looks into a list of all younger loads that have already been executed, the **load queue**. If one of them uses the same bytes, and did not get them from a store younger than this one, it got an old value. Then this load and everything after it is thrown away and executed again, as after a wrong guess.

This costs much, and some pairs of store and load conflict each time, such as a counter in memory. So the core remembers them. It has a predictor for such pairs: *this load must wait for that store*. In 1998, George Chrysos and Joel Emer described a version named **store sets**: a load belongs to a set with all stores that it ever collided with, and waits only for them.

In a program with several threads, the order of loads and stores can also be seen by the others. What a core may do there, and what not, is the subject of Chapter 43.

### Many misses at once

The largest gain is not between the additions but in main memory. A miss takes 100 ns. If the core finds a second load during this time that does not depend on the first, it starts it, and both wait together. For this, the cache must accept new requests during a miss. It is then called **non-blocking**, and it keeps a list of the open misses.

If loads that miss are *g* instructions apart, and the window has *W* places, then about *W/g* of them are under way together. With *g* = 50 and *W* = 256, that is 5, and memory seems five times as fast.

But if each load needs the value of the one before, nothing helps. We measured this. The program walks through 1 GiB of memory in random order. Each step loads the place of the next. One walk takes 105 ns per step. Now we let *k* independent walks run in the same loop:

| walks at the same time | 1 | 2 | 4 | 8 | 16 |
|---|---|---|---|---|---|
| ns per step of all walks | 105 | 112 | 114 | 117 | 116 |

Sixteen walks take hardly longer than one. The core does sixteen times the work in only a tenth more time, so it is about 14 times as fast, and the program has not changed except for the order of its instructions. Figure 36.10 shows why.

<figure>
<img src="../figures/fig36-10.svg" width="680" alt="Walks through memory in random order. One walk: four steps, one after the other, 105 nanoseconds each, 420 in all. Four walks in the same loop: 114 nanoseconds for a step of all four, so 16 steps in 456 nanoseconds.">
<figcaption><b>Figure 36.10</b> One walk and four walks, drawn with the measured times. In each walk, a load waits for the one before. The walks do not wait for each other.</figcaption>
</figure>

A database that looks up many keys in a tree or a hash table can use this. It takes 16 requests at a time and makes one step for each, in turn, instead of finishing one after the other. In 2015, Onur Kocberber and two colleagues improved this further: as soon as one lookup is finished, the next one takes its place. If the lookups had different lengths, this was up to 2.3 times as fast as working in fixed groups.

### Check yourself

1. The store queue holds, from old to young: word 0x100 = 5, word 0x104 = 6, word 0x100 = 7. All are older than a load from 0x100. What does it get?
2. Loads that miss are 40 instructions apart, and independent. A miss takes 300 cycles. How long do 60 of them take with a window of 200? And with 400?
3. Why does a linked list profit so little from an out-of-order core?

<details><summary>Answers</summary>

1. 7, the youngest of the older stores to this address.
2. 200/40 = 5 at a time: 12 groups, 3,600 cycles. With 400: 10 at a time, 6 groups, 1,800 cycles.
3. The address of each element is in the one before. The loads form a chain, and the window finds nothing to start early, apart from the work with the element itself.

</details>

## 36.6 Limits

### Three walls

What decides how many instructions per cycle a core reaches? We change one thing after the other in the model.

<figure>
<img src="../figures/fig36-11.svg" width="680" alt="Instructions per cycle on average over six programs against the size of the window, 16 to 1,024. With perfect guesses, it rises from 2.0 to 3.8. With perfect guesses and slow misses, from 1.7 to 3.8. With real guesses, it stays at about 1.6 from 64 on.">
<figcaption><b>Figure 36.11</b> Average over the six programs, with 4 instructions per cycle. Misses are those of a small cache with 8 KiB.</figcaption>
</figure>

- **The guesses.** With real guesses and no misses, a window of more than 64 brings nothing in our programs. With misses, it brings a little: 1.47 at 64, and 1.56 at 512. The places behind the next wrong guess hold only waste. With perfect guesses, the same core would be more than twice as fast. Our programs are small and hard to predict, so real cores profit more from large windows. But the order of the problems is right: *without good guesses, a large window brings little.*
- **Memory.** With misses of 100 cycles, larger windows are worth it: from 2.8 instructions per cycle at 64 to 3.7 at 512, with perfect guesses. A core with 4 instructions per cycle fills 400 places during such a miss.
- **The program.** With perfect guesses, a window of half a million, and 128 instructions per cycle, the average is 16. This is close to what the data dependences of these programs allow. `parse` reaches 9.4, and more units would not help it. `queens` reaches 122, almost the limit of 128. In 1991, David Wall showed in a famous study how much depends on the word *perfect*. With techniques that were impossibly good but not perfect, he rarely found more than 7 instructions per cycle, and more often 5. So read our 16 as an upper limit, not as a goal.

### Real cores

**Table 36.5** Places in the reorder buffer of large cores. The numbers for the last four are from reports and measurements, not all from the companies.

| core | year | places |
|---|---|---|
| Intel Nehalem | 2008 | 128 |
| Intel Skylake | 2015 | 224 |
| Intel Golden Cove | 2021 | 512 |
| AMD Zen 4 | 2022 | 320 |
| AMD Zen 5 | 2024 | 448 |
| Intel Lion Cove | 2024 | 576 |

The windows grow with better predictors and slower memory (in cycles). Skylake has only 97 places in its reservation stations and 180 physical integer registers for its 224 places. The designers assume that not all instructions write an integer register.

There are open designs as well. **BOOM**, the Berkeley Out-of-Order Machine, is written in Chisel. Its third version, SonicBOOM (2020), fetches 4 instructions per cycle, issues up to 8, and has a TAGE predictor. Its authors report 6.2 CoreMark per MHz. In their paper, they explain why the window alone does not save them: a load from the third cache takes about 50 cycles, in which 200 instructions could arrive, and that fills their reorder buffer. So they also need prefetching.

### The price

An in-order core spends most of its energy on fetching and moving, a small part on calculating (Section 25.4). An out-of-order core adds the map, the queue with its comparisons, the ROB, a large register file with many ports, and all the work on wrong paths. If you double the width, some of these parts grow fourfold, since each new instruction must be compared with each other. Arm gave numbers for its first pair of such cores in 2011. The large one, Cortex-A15, was 1.9 to 3 times as fast as the small one, Cortex-A7. But the small one needed 2.3 to 3.8 times less energy for the same work.

This is why phones and laptops have both: a few large cores for work that cannot be divided and must be quick, and small ones for the rest. And it is why processors for graphics and AI use thousands of simple units instead (Chapter 40). Their work can be divided without searching for parallelism.

### Consequences for programs

- **Break chains.** The core finds parallel work only if there is some. Several sums instead of one (Section 16.4), arrays instead of lists, several walks at once.
- **Mind the hard branches.** Each one cuts the window. A branch that depends on a load from main memory is the worst of all.
- **Do not count instructions.** Two versions with the same number can differ by a factor of 10. Look for the longest chain, the misses, and the wrong guesses.
- **Do not write and read the same bytes in different sizes** in a hot loop. It stops the forwarding.

### Check yourself

1. A core starts 6 instructions per cycle. A load from main memory takes 400 cycles. How large must the window be so that the core never stands still, if nothing depends on the load?
2. A manager wants to double the ROB of a core from 200 to 400 for a program with 8 wrong guesses per 1,000 instructions. What do you say?

<details><summary>Answers</summary>

1. 2,400. No core has this today. So such misses always lead to waiting, and prefetching must hide them.
2. One wrong guess in 125 instructions. Even 200 places are rarely filled with useful work. A better predictor comes first. But look at the program before you decide. If the wrong guesses come in groups, and the misses lie in quiet stretches, a larger ROB can still help.

</details>

## Summary

- An out-of-order core starts instructions when their values are ready, not when it is their turn.
- Renaming gives each result a new physical register. WAR and WAW disappear, only RAW remains. The old register of a name is free when the instruction that replaced it commits.
- In the issue queue, instructions wait for the numbers of their sources. Wakeup and select must take one cycle together, which limits the size of the queue.
- The reorder buffer holds everything in program order. Commit from its head makes traps precise. After a wrong guess, everything younger is removed, and the map is restored.
- Loads search the older stores in the store queue, and bet that unknown addresses do not matter.
- Independent misses overlap. A chain of loads does not. Sixteen walks through memory took only a tenth longer than one.
- Wrong guesses, misses, and the chains of the program itself set the limits.

This chapter leaves out the details of starting several instructions per cycle, and machines in which the compiler does this work (Chapter 37), value prediction, and executing several programs on one core at the same time (Chapter 44).

## Lab 36. The parts of a core

The files are in [lab-36.zip](https://leorium.com/arch/downloads/lab-36.zip). `ooo.h` describes all functions. `sh run.sh` runs 21 tests. The last ones let six real programs run through your model.

1. **Predictions.** Answer the six questions in `predict.h`, before you write anything.
2. **Renaming.** Write the map, the free list, commit, and the repair after a wrong guess. One test does 200,000 random steps and compares each value with the truth.
3. **The store queue.** Write `load`: from the cache, forwarded, or wait.
4. **Time.** Write `time_one`, which says for each instruction when it starts. Then look at the table: which programs profit from a larger window, and which from better guesses?
5. **Numbers.** Write `overlapped` and `registers_needed`.

<details><summary>Hints</summary>

- Part 2: in `rename_one`, check first whether there is a place *and* a register. If one is missing, change nothing. An instruction without a target needs no register.
- Part 2: in `squash`, go backward. The free list is a ring: a register that was just taken is put back by turning `first` back by one.
- Part 3: two ranges of bytes have nothing in common if one ends before the other begins. Test this first.
- Part 4: keep the four rules apart: enter, start, result, leave. For the window, remember when each of the last `window` instructions left.

</details>

## Quiz 36

Allow 45 minutes, on paper, without a computer. Questions 9 to 12 are of the kind that a graduate course asks.

1. What are RAW, WAR, and WAW? Which of them remain after renaming?
2. Rename: `lw x3, 0(x1)`; `add x4, x3, x2`; `lw x3, 4(x1)`; `mul x4, x4, x3`. The map starts with xi → pi, the free list with p32, p33, …
3. In question 2, when is p32 free again? And p4?
4. What does an instruction wait for in the issue queue, and what in the reorder buffer?
5. Why does a store write to the cache only after commit?
6. A window has 192 places, and 70% of the instructions write a register. How many physical registers are needed so that they last for a full window with this mixture? How many are needed if they must last for *every* mixture?
7. What are the four cases for a load that looks through the store queue?
8. What is the difference between Tomasulo's reservation stations and a modern issue queue?
9. A core has 4 instructions per cycle, a window of 128, loads of 4 cycles, and everything else 1. It executes a loop with 8 instructions. In each round, one load gets its address from the load in the round before (it always hits), and the other instructions need only results from the same round. (a) What is the largest number of instructions per cycle? (b) What if the window is doubled? (c) What if the loop is changed so that two independent lists are walked, 16 instructions per round?
10. A physical register is freed when the instruction that replaces its name commits. A student proposes: "Free it when all instructions that read it have read it, and its name has been given a new register." (a) Give a sequence of instructions in which this leads to a wrong result. (b) Under which additional condition would the idea be right?
11. A core lets loads pass older stores with unknown addresses. In a program with 30% loads, 2% of the loads conflict. A repair costs 20 cycles. Waiting instead would cost each load 1.5 cycles on average. (a) Which strategy is better? (b) From which share of conflicts on is waiting better? (c) A predictor recognizes 90% of the conflicts. The loads that it holds back wait 5 cycles each, and it holds back 1% of the harmless loads as well. How many cycles per 1,000 instructions does this cost?
12. A service looks up keys in a hash table of 40 GB. Each lookup needs two loads that miss, the second depends on the first, and about 150 instructions in all. The core has a window of 512. A colleague says: "The core executes out of order. So it overlaps the lookups on its own, and it makes no sense to handle several in one loop." Discuss this. When are they right, when not, and how would you decide?

<details><summary>Answers</summary>

1. Read after write, write after read, write after write. Only RAW remains, because a value flows.
2. p32 ← mem[p1]; p33 ← p32 + p2; p34 ← mem[p1 + 4]; p35 ← p33 × p34.
3. p32 when the second `lw` commits. It gives x3 a new register. p4 when the `add` commits.
4. In the queue for its sources (and a free unit). In the ROB until all older instructions have committed.
5. It could still be on a wrong path or behind a trap. Other cores and devices see the cache or memory, and that cannot be taken back.
6. 32 + 134.4, rounded up to 167. For every mixture, 32 + 192 = 224: all 192 instructions could write a register.
7. Looking from the youngest older store to the oldest: no store matters: cache. A store contains all bytes: forward. A store contains only some: wait. A store has an unknown address: wait or bet.
8. The stations hold the *values* of the operands, and results are sent to them. A modern queue holds only the numbers of physical registers. The values are read at the start or caught by forwarding. The new name is the number of the station in one case, that of the physical register in the other.
9. (a) The loads form a chain of 4 cycles per round. So at most 8 / 4 = 2 instructions per cycle. (b) No change. The chain is the limit, not the window. (c) Two chains side by side, 16 instructions per 4 cycles: 4 per cycle, now the width is the limit as well.
10. (a) `lw x1, 0(x2)` (old value of x1 in p1); `add x3, x1, x1`; `lw x4, 0(x5)` (causes a page fault); `addi x1, x0, 1`. The value of x1 from the first load, p32, has been read by `add`, and x1 has a new register. So p32 is freed and used for something else. Then the third instruction traps. The state before it needs x1 = p32, which is lost. A wrongly guessed branch in the same place has the same effect. (b) The instruction that gives the name a new register must be certain to be executed: no older instruction can still trap or be a wrongly guessed branch. This is called early release, and it is used in some proposals.
11. Per 1,000 instructions, there are 300 loads and 6 conflicts. (a) Bet: 6 × 20 = 120 cycles. Wait: 300 × 1.5 = 450. The bet is better. (b) 20 *c* = 1.5, so *c* = 7.5%. (c) 5.4 recognized conflicts × 5 = 27, 0.6 missed × 20 = 12, 294 × 0.01 = 2.94 harmless ones × 5 = 14.7. Together 53.7 cycles.
12. In principle, about 512 / 150 = 3.4 lookups fit into the window, so the core overlaps about three. For this, the next key must be known without waiting, and *all branches between must be guessed right*. A lookup ends with a comparison that depends on the loaded data (found or not, another step in the chain or not). If one of them is guessed wrong, it is noticed only after the miss, and all overlapping work after it is lost. If the guesses are nearly always right and the lookups are short, the colleague is partly right. But the memory system can handle many more misses, 16 and more on our Mac. With 16 lookups in one loop, each with an explicit prefetch or load and then the next one, all 16 first loads are only a few instructions apart, and no branch depends on them. The gain could be a factor of up to about 5 over three at a time. The disadvantages are more complicated code, more work per lookup, and waiting until 16 requests are there. I would measure: time per lookup, wrong guesses, and the average number of open misses, with the real table and real keys.

</details>

If you missed question 1, 2, 3, 6, or 10, read Section 36.2 again. For 4 and 5, read 36.4, for 7 and 11, read 36.5, for 8, read 36.3, and for 9 and 12, read 36.5 and 36.6.

## Key terms

| term | 中文 | meaning |
|---|---|---|
| in-order, out-of-order execution | 循序、亂序執行 | in the order of the program; in the order in which values are ready |
| window | 指令視窗 | instructions that are fetched but not committed |
| register renaming | 暫存器重新命名 | giving each result a new physical register |
| physical register | 實體暫存器 | register of the hardware, invisible to programs |
| free list | 閒置清單 | list of unused physical registers |
| issue queue | 發送佇列 | where instructions wait for their sources |
| wakeup, select | 喚醒、選擇 | announcing a ready value; choosing what starts |
| reservation station | 保留站 | waiting place at a unit, with values or tags |
| common data bus | 共用資料匯流排 | line that sends each result to all who wait |
| reorder buffer (ROB) | 重排序緩衝區 | all instructions of the window in program order |
| commit, retire | 提交、退役 | leaving the ROB; the result is final |
| store-to-load forwarding | 儲存到載入轉送 | a load takes its value from the store queue |
| memory dependence prediction | 記憶體相依性預測 | guessing which loads must wait for a store |
| non-blocking cache | 非阻塞快取 | cache that accepts requests during a miss |

## References

1. John L. Hennessy and David A. Patterson, *Computer Architecture: A Quantitative Approach*, 6th ed., Morgan Kaufmann, 2019. Section 3.12, "Putting It All Together: The Intel Core i7 6700 and ARM Cortex-A53", pp. 247–258. The numbers for Nehalem and Skylake are from here. In one of its tables, 256 stands for the reorder buffer of Skylake, but in the text and in Figure 3.38 it is 224.
2. R. M. Tomasulo, "An Efficient Algorithm for Exploiting Multiple Arithmetic Units", *IBM Journal of Research and Development* 11(1), 1967, pp. 25–33. [doi:10.1147/rd.111.0025](https://doi.org/10.1147/rd.111.0025). Worth reading in full. Only nine pages, and written so that one can follow how the idea arose. It covers only the floating-point part, and traps were not precise.
3. Jerry Zhao, Ben Korpan, Abraham Gonzalez, and Krste Asanović, ["SonicBOOM: The 3rd Generation Berkeley Out-of-Order Machine"](https://people.eecs.berkeley.edu/~krste/papers/SonicBOOM-CARRV2020.pdf), *CARRV 2020*. Worth reading in full. It explains what had to change from one version to the next, and why. The speeds are from a simulation on FPGAs, not from a chip.
4. James E. Smith and Andrew R. Pleszkun, "Implementing Precise Interrupts in Pipelined Processors", *IEEE Transactions on Computers* 37(5), 1988, pp. 562–573. [doi:10.1109/12.4607](https://doi.org/10.1109/12.4607). A first version appeared in 1985.
5. George Z. Chrysos and Joel S. Emer, "Memory Dependence Prediction Using Store Sets", *ISCA 1998*, pp. 142–153. [doi:10.1109/isca.1998.694770](https://doi.org/10.1109/isca.1998.694770).
6. David W. Wall, "Limits of Instruction-Level Parallelism", *ASPLOS 1991*, pp. 176–188. [doi:10.1145/106972.106991](https://doi.org/10.1145/106972.106991).
7. Onur Kocberber, Babak Falsafi, and Boris Grot, "Asynchronous Memory Access Chaining", *Proceedings of the VLDB Endowment* 9(4), 2015, pp. 252–263. [doi:10.14778/2856318.2856321](https://doi.org/10.14778/2856318.2856321).
8. Peter Greenhalgh, *Big.LITTLE Processing with ARM Cortex-A15 & Cortex-A7*, ARM white paper, 2011. The company's own numbers.
9. Henry Wong, ["Measuring Reorder Buffer Capacity"](https://blog.stuffedcow.net/2013/05/measuring-rob-capacity/), 2013.
10. Jiajie Chen, ["Comparisons across microarchitectures"](https://jia.je/cpu/comparison.html), CPU Microarchitecture Diagrams. The numbers for the newer cores are from these tables and from reports on AMD's presentations.
