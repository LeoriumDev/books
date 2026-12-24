# Chapter 43. Memory consistency

One thread writes a message and then sets a flag. Another one waits for the flag and then reads the message. It sees the flag, reads, and gets the *old* message. Both programs are correct line by line, the caches are coherent, and no line of code was executed twice.

The explanation: the two stores did not become visible in the order in which they were written. Every modern processor does such things, and compilers do even more. This chapter says exactly which orders a machine promises, how to demand the missing ones, and how a normal programmer can avoid the question. It is the most abstract chapter of this part. So we test everything: on the Mac, and with a machine that tries every order.

By the end of this chapter, you can:

- say what sequential consistency is, and why most processors do not promise it;
- decide for a small program which results are possible with SC, TSO, and RISC-V;
- choose the smallest `fence` that forbids a result;
- use acquire and release in C, and know when they are not enough;
- write a queue for two threads without a lock;
- explain why correct locks make all of this invisible.

You need Chapters 36, 41, and 42.

## 43.1 A promise about order

### Two stores

x and y are 0 at first, and lie in different lines. This is the program from the introduction:

| core 0 | core 1 |
|---|---|
| store x = 1 (the message) | load y (the flag) |
| store y = 1 (the flag) | load x (the message) |

Can core 1 load y = 1 and x = 0? Coherence does not help here. It makes a promise about each location *alone*: everybody agrees about the order of the writes to x, and about those to y. Nobody has said anything about x *and* y together. A promise about this is called a **memory consistency model**.

### Sequential consistency

What do most people expect? In 1979, Leslie Lamport wrote it down. The result of a program should be as if

1. all loads and stores of all cores were executed one after another, in *some* common order; and
2. the accesses of each core appear in this order as its program says.

This is **sequential consistency**, SC. Our explorer in Lab 41 worked in this way: any hart may be next, but each does its steps in order. With SC, the result y = 1, x = 0 is impossible. If y is already 1, the store to x came even earlier. Figure 43.1 shows a machine that works in this way.

<figure>
<img src="../figures/fig43-1.svg" width="680" alt="Sequential consistency as a picture. Two cores each have their accesses in a queue, in the order of the program. A switch connects one core at a time to a single memory without caches, and lets one access through. One possible common order: core 0 stores x = 1, core 1 loads y and gets 0, core 0 stores y = 1, core 1 loads x and gets 1.">
<figcaption><b>Figure 43.1</b> Sequential consistency as a machine: one memory, and a switch that lets one access through at a time. It may turn to any core, but each core sends its accesses in order.</figcaption>
</figure>

SC sounds natural. It is also what one can still think through. So why is it not simply so?

### Three places where order is lost

- **The store buffer** (Section 27.3). A store waits there until its line has arrived. Loads that come later do not wait for it.
- **Out-of-order execution** (Section 36.5). A load whose line is in the cache is finished before an older one that misses.
- **The compiler.** It keeps values in registers, moves loads out of loops, and exchanges stores, if the result is the same *for one thread*.

Each of these is worth a lot of time, and a single thread notices none of them. Only another thread that looks at the same time can see it.

### Check yourself

1. Core 0 executes x = 1 and then x = 2. Can another core load 2 first and 1 later? Which promise forbids it?
2. Is SC the same as "each result is determined"?
3. A program has only one thread. Which of the three reorderings can it see?

<details><summary>Answers</summary>

1. No. This is a single location, so coherence is enough (write serialization, Section 42.1).
2. No. There are many common orders, and each may give another result. SC only says that every result belongs to *one* such order.
3. None. Each core and each compiler makes sure that a thread sees its own accesses as if they were executed in order. (Except for time, and a handler that interrupts the thread, Section 12.7.)

</details>

## 43.2 Litmus tests

### Store buffering

A **litmus test** is a tiny program with one question: is this result possible? The names are the same all over the world. The most important one is **SB**, *store buffering*:

| core 0 | core 1 |
|---|---|
| store x = 1 | store y = 1 |
| load y | load x |

*Can both load 0?* With SC, there are only six common orders in which each core keeps its own order. We can write them all down (S0 is the store of core 0, L0 its load, and so on):

| common order | core 0 loads y | core 1 loads x |
|---|---|---|
| S0 L0 S1 L1 | 0 | 1 |
| S0 S1 L0 L1 | 1 | 1 |
| S0 S1 L1 L0 | 1 | 1 |
| S1 S0 L0 L1 | 1 | 1 |
| S1 S0 L1 L0 | 1 | 1 |
| S1 L1 S0 L0 | 1 | 0 |

So three results are possible, and 0, 0 is not among them. The first step is always a store, and the *other* core's load comes later.

Without the rule about the program order, there are 4! = 24 orders. Then L0 L1 S0 S1 is one of them, and both load 0.

<figure>
<img src="../figures/fig43-2.svg" width="680" alt="Two cores, each with a store buffer. Core 0 has stored x = 1, and core 1 has stored y = 1. Both stores still wait in the buffers. In the caches, x and y are 0. Both cores now load the other variable from the caches and get 0.">
<figcaption><b>Figure 43.2</b> With store buffers, both can load 0. Each core sees its own store at once, since it also looks into its own buffer. The other one does not see it yet.</figcaption>
</figure>

This is not a curiosity. It is the entry of Peterson's lock (Section 41.4): "I want to go in; does the other one want to?" If both read 0, both go in.

### The Mac

We ran four tests on the Mac, 60 million times each.

**Table 43.1** How often the result occurred that SC forbids, on a MacBook Pro with M3 Max. The counts are different in each run.

| test | forbidden result | without fences | with fences |
|---|---|---|---|
| SB | both load 0 | 50,398,994 (84%) | 0 |
| MP | the flag, but the old message | 1,014 (1 in 59,000) | 0 |
| MP, only the writer has a fence | | 10 | |
| MP, only the reader has a fence | | 27 | |

**MP**, *message passing*, is the program from Section 43.1. The two tests behave quite differently. With SB, the strange result is the *normal* one. With MP, it is rare. This is the dangerous kind: a test with 10,000 rounds would probably have found nothing.

The last two lines show something else. A fence on one side is not enough. Both sides must keep their order, the writer *and* the reader.

<figure>
<img src="../figures/fig43-3.svg" width="680" alt="How often the forbidden result occurred in 60 million rounds, on a logarithmic scale. SB, no fence: 50,398,994. SB, with fences: 0. MP, no fence: 1,014. MP, only the reader: 27. MP, only the writer: 10. MP, both fences: 0.">
<figcaption><b>Figure 43.3</b> The numbers of Table 43.1. Each step to the right is a factor of 10. A bar that ends at 10 or 27 is a result that hardly any test would find.</figcaption>
</figure>

A third test, **LB** (*load buffering*), asks whether both cores can load a value that the other one stores only *after* its own load. Arm and RISC-V allow it. On our Mac, it did not occur in 60 million tries. This is not a proof that it is impossible, and the next chip may do it. **A test can show that a result is possible. Only the model says that it is impossible.**

### Check yourself

1. Change SB: both cores store to the *same* word x (1 and 2) and then load it. Can core 0 load 2? Can each core load the value of the *other* one?
2. A colleague tests a queue without fences on a laptop with an Intel processor, for one week, without any error. Then the program is delivered for servers with Arm processors. What do you say?
3. Why did we use 1,000 different pairs of variables in our test, and not just one pair?

<details><summary>Answers</summary>

1. Yes, if core 1's store comes in between. But not both: one of the two stores is the last one in the order for x, and the core that did it can only load its own value or a later one. There is no later one.
2. x86 keeps the order of stores, and the order of loads (next section). Arm does not. The test says nothing about Arm.
3. The effect needs a store that waits, or a load that misses. If the line is already in the right cache, everything is finished too fast for anybody to see it.

</details>

## 43.3 Three models

### TSO

**TSO**, *total store order*, is the model of x86. It permits exactly one thing: a load may come before an *older store* in the common order. This is the store buffer, and nothing else. If the load is for another word, it gets its value from the caches. If it is for the same word, it gets the value from the core's own store buffer. So a core can see its own store before all others do.

| older access | later load | later store |
|---|---|---|
| load | in order | in order |
| store | **may be overtaken** | in order |

So SB can happen on x86, and MP and LB cannot. This is why so many programs with missing fences seem to work there.

RISC-V has TSO as an option, the extension **Ztso**. Apple's processors have a switch for it, which is used to run programs that were compiled for x86.

### The model of RISC-V

The normal model of RISC-V is called **RVWMO** (*weak memory ordering*). Arm's model is similar. Here, nearly everything may be exchanged. The manual starts from a common order of all loads and stores, the **global memory order**, and says two things about it.

*First: what must stay in program order?* Let a be an older access and b a later one of the same hart. a comes before b in the common order if one of these rules applies (we use the manual's numbers and leave out the rare ones):

- **Same address**: b is a store to the same word (rule 1). Or both are loads of the same word, they return values of different stores, and the hart itself has no store to this word between them (rule 2).
- **Demanded**: a fence stands between them (rule 4). Or a has the mark `.aq` (rule 5), or b has `.rl` (rule 6), or both have marks (rule 7).
- **Dependent**: b needs the result of a for its address (rule 9) or for the data that it stores (rule 10). Or b is a *store* after a branch that depends on a (rule 11).

Everything else is free. Figure 43.4 compares this with the other two models.

<figure>
<img src="../figures/fig43-4.svg" width="680" alt="Three tables with the older access as the row and the later access as the column. Sequential consistency: all four pairs stay in order. TSO: only a later load may overtake an older store. RVWMO: all four pairs may be exchanged, if there is no other rule such as a fence, a dependency, or the same address.">
<figcaption><b>Figure 43.4</b> Which pairs of accesses to different addresses may be exchanged? Read each table from the row (older) to the column (later).</figcaption>
</figure>

An example. One hart executes these five instructions:

```text
1    lw   a0, 0(s0)      # load A
2    sw   a1, 0(s1)      # store B
3    lw   a2, 0(a0)      # load the word to which a0 points
4    fence w, w
5    sw   a2, 0(s2)      # store C
```

Instruction 1 comes before 3 (address), 3 before 5 (data), and 2 before 5 (fence). So 1 also comes before 5. But 2 is free with respect to 1 and 3: the store to B may become visible before the load of A, although it stands behind it.

<figure>
<img src="../figures/fig43-5.svg" width="680" alt="The example with five instructions. Arrows show what must stay in order: 1 before 3, because of the address in a0; 3 before 5, because of the data in a2; 2 before 5, because of the fence. Nothing connects 2 with 1 or 3. So three common orders are possible: 1 2 3 5, 1 3 2 5, and 2 1 3 5.">
<figcaption><b>Figure 43.5</b> The five instructions as a graph. An arrow means "must come before". The store to B can have three places in the common order.</figcaption>
</figure>

*Second: which value does a load get?* Look at the stores to this word that come before the load in the common order. Add the stores that the *same hart* has executed earlier in its program, wherever they are in the common order. The load gets the value of the one that is latest in the common order.

The addition is the store buffer: a hart sees its own store before all others do. It has a strange consequence. Suppose that in SB each core first loads its *own* variable, and gets 1. Now put a `fence r, r` between the two loads. Can the second loads still both return 0? One might argue: "Core 0 has seen its store. The later load comes after that. So the store is done." This is wrong. The first load took its value from the store buffer. In the common order, it stands *before* its own store. So this order explains the result: the two loads of core 0, the two loads of core 1, and then the two stores. In each core, the loads are in order, as the fence demands. The fence says nothing about the store. The lab tests this case.

<figure>
<img src="../figures/fig43-6.svg" width="680" alt="Store buffering in which each core first loads its own variable. The common order: core 0 loads x and gets 1, core 0 loads y and gets 0, core 1 loads y and gets 1, core 1 loads x and gets 0, and only then come the store of x by core 0 and the store of y by core 1. The first load of each core takes its value from the core's own store buffer, although the store stands later in the common order.">
<figcaption><b>Figure 43.6</b> A common order that explains the result. Each core sees its own store early, through its store buffer. For everybody else, the two stores come last.</figcaption>
</figure>

The manual calls this second part the *load value axiom*. It has two more axioms. *Atomicity*: between an `lr` and its successful `sc`, no other hart's store to this word comes in the common order. *Progress*: every store becomes visible at some time, since no access waits behind infinitely many others. Our small programs need neither.

That is the whole machine. In the lab, you write these rules in about 20 lines. Then a program goes through all common orders and lists the results.

### Circles

To see on paper whether a result is possible, draw arrows: "must come before". Some arrows come from the rules. The others come from the result itself. If a load sees a store of another core, the store came first. If it does *not* see it, the load came first.

<figure>
<img src="../figures/fig43-7.svg" width="680" alt="Message passing. Core 0 stores x, then y. Core 1 loads y and gets 1, then loads x and gets 0. The arrows say what must come first: store x before store y, because of a fence; store y before load y, because the load sees it; load y before load x, because of a fence; load x before store x, because it does not see it. The arrows form a circle, so this result is impossible.">
<figcaption><b>Figure 43.7</b> Message passing with two fences, and the wrong result. Follow the arrows: they form a circle.</figcaption>
</figure>

A circle means that each access should come before itself. So there is no such order, and the result is impossible. Take away one of the two fences, and the circle is open. Then the result is possible.

### Dependencies

Look at rule 11 once more. If a load follows a *branch* that depends on an older load, nothing is ordered:

```text
lw   a0, 0(a1)   # the flag
beqz a0, wait
lw   a2, 0(a3)   # maybe BEFORE it!
```

The reason is branch prediction (Chapter 35). The core guesses the direction and loads the message ahead of time. If the guess turns out to be right, the value is kept, although it may be old by now. A *store* after a branch is ordered, since a store cannot be taken back, and must wait until the branch is decided.

If the *address* of the second load comes from the first, they are in order. This is the usual case with a pointer: load the pointer, then load what it points to. RCU (Section 41.6) lives on this. The trouble is that a C compiler does not know this rule. It may replace a pointer by a constant that it has guessed. So in C, take an acquire load.

### One order for everybody

Two cores write, two others read:

| core 0 | core 1 | core 2 | core 3 |
|---|---|---|---|
| store x = 1 | store y = 1 | load x: 1 | load y: 1 |
| | | load y: 0 | load x: 0 |

Core 2 says that x was written first. Core 3 says that it was y. This test is called **IRIW** (*independent reads of independent writes*). If the readers do not order their loads, it is possible. But with a `fence r, r` in each reader, RISC-V forbids it: there is *one* common order. A store becomes visible to all other cores at the same moment. This property is called **multi-copy atomicity**. x86 has it, and so has Arm since a change of its manual in 2017. IBM's Power does not have it. There, a store can reach one neighbor earlier than the other.

### Check yourself

1. How many results does SB have with SC, with TSO, and with RVWMO?
2. MP on RISC-V: the writer has a `fence w, w`. The reader loads the flag, and then loads the message from the address `message + (flag & 0)`. Is the wrong result possible?
3. A hart stores x = 1, loads x, and gets 1. Does this mean that the others can see the store by now?

<details><summary>Answers</summary>

1. 3, 4, and 4.
2. No. The address depends on the first load (rule 9), also if the calculation always gives the same. The rule only looks at the registers. (A C compiler would remove such a calculation.)
3. No. The value may come from its own store buffer.

</details>

## 43.4 Fences, acquire, and release

### Fences

`fence pred, succ` has two sets, made of r (loads) and w (stores). All accesses before the fence that are in the first set come before all accesses after it that are in the second set. (There are two more letters, i and o, for device registers, Section 33.6.)

So one asks: which pair of accesses must not be exchanged?

| test | the pair | smallest fence |
|---|---|---|
| MP, writer | store, store | `fence w, w` |
| MP, reader | load, load | `fence r, r` |
| SB | store, load | `fence w, r` |
| LB | load, store | `fence r, w` |

The third one is the expensive one. A simple core has to wait until its store buffer is empty before it may load. The others only order things that are mostly in order anyway.

A fence does not *send* anything, and it does not make a store visible sooner. It only makes later accesses wait. Many errors come from the wrong picture that a fence "flushes the cache".

### Acquire and release

Fences say something about *all* accesses before and after them. Mostly, one wants to say something about *one* of them: the flag, or the lock.

- **Acquire**, on a load: everything that comes after it in the program also happens after it.
- **Release**, on a store: everything that comes before it in the program also happens before it.

<figure>
<img src="../figures/fig43-8.svg" width="680" alt="A critical section between an acquire and a release. Accesses from before the acquire and from after the release may move into the section. Accesses of the section may not move out.">
<figcaption><b>Figure 43.8</b> Acquire and release around a critical section. What is outside may move in. What is inside must not move out.</figcaption>
</figure>

If an acquire load reads the value of a release store, all that the writer had done before is visible to the reader. This is the contract, and it is just what message passing needs.

C has two words for it. The release store **synchronizes with** the acquire load that reads its value. And A **happens before** B if A is earlier in the same thread, or if a chain of such steps leads from A to B. With this, a data race can be defined exactly: two accesses to the same place from different threads, at least one of them a write and at least one not atomic, and neither happens before the other.

It is also what a lock needs: `acquire` reads the 0 that the last owner has stored with `release`, and so sees everything that this owner did.

In RISC-V, the marks `.aq` and `.rl` belong to the atomic instructions. So the two ends of a lock need no fence (Section 41.4):

```text
     li            t0, 1
again:
     amoswap.w.aq  t0, t0, (a0)      # nothing moves up
     bnez          t0, again
     ...                             # critical section
     amoswap.w.rl  zero, zero, (a0)  # nothing moves down
```

What acquire and release do *not* give is the order from SB: a release, followed by an acquire of *another* variable. In C, those may be exchanged. With the marks of RISC-V, rule 7 keeps them in order. This stronger kind is called **RCsc**: *release consistency* whose marked accesses are *sequentially consistent* among themselves. In the weaker kind, **RCpc**, they are only *processor consistent*, an older name for nearly the same promise as TSO: a marked load may still overtake an older marked store.

There is a second gap. In IRIW with release stores and acquire loads, C allows the two readers to disagree. RISC-V, Arm, and x86 forbid it, but C must also run on Power, where it can happen. Only `seq_cst` accesses have one common order in C.

### C

C offers all of this as an argument of the atomic functions. This is what GCC 15 makes of it:

**Table 43.2** The orders of C, on three machines.

| in C | RISC-V | Arm | x86 |
|---|---|---|---|
| load, `relaxed` | `lw` | `ldr` | `mov` |
| load, `acquire` | `lw`; `fence r,rw` | `ldapr` | `mov` |
| load, `seq_cst` | `fence rw,rw`; `lw`; `fence r,rw` | `ldar` | `mov` |
| store, `relaxed` | `sw` | `str` | `mov` |
| store, `release` | `fence rw,w`; `sw` | `stlr` | `mov` |
| store, `seq_cst` | `fence rw,w`; `sw`; `fence rw,rw` | `stlr` | `xchg` |

(Arm and x86 with Clang. A new extension of RISC-V, Zalasr, adds loads and stores with their own marks, so that the fences become unnecessary.)

On Arm, the marks are in the loads and stores themselves. `stlr` followed by `ldar` stays in order. This is RCsc, so SB is forbidden without any fence. `ldapr` is the RCpc version: it may overtake an older `stlr` to another word.

One line of the RISC-V column has a story. The table in the RISC-V manual has no fence *after* the `seq_cst` store, since the one before the next `seq_cst` load is enough. GCC adds it all the same. The reason is the future: a library that was compiled with the old table may be linked with a program that uses the new loads of Zalasr, which have no fence before them. Then there would be none at all between the store and the load. The manual warns of just this case. So the choice of fences is part of the ABI: everybody must follow the same table.

The column for x86 explains a lot. Acquire and release cost *nothing* there, so nobody notices if they are missing. But the *compiler* also reads them. With `relaxed`, it may exchange accesses on x86, too.

**`relaxed`** promises only that the access itself is atomic, and coherence for this one variable. It is right for a counter that is only added up.

**`seq_cst`** is what you get if you write nothing. All `seq_cst` accesses of the program are in one common order, in program order. If a program uses only these (and no data races), it behaves as with SC. So begin with it.

### The price

How expensive is it? One thread alone, with a load and a store in each round:

**Table 43.3** Nanoseconds per round, on the Mac, if no other thread is there.

| order | the store hits the cache | the store goes to a random line of 256 MB |
|---|---|---|
| `relaxed` | 0.28 | 4.2 |
| acquire and release | 0.34 | 5.3 |
| `seq_cst` | 0.34 | 5.3 |
| `relaxed`, and a full fence | 0.51 | 6.0 |

Look at the last number. The store misses all caches, and main memory needs over 100 ns. If the core really waited at the fence until the store is done, a round would take that long. It takes 6 ns. So this core does not simply wait. Section 43.5 explains how such a thing is possible. On a small core that does wait, the picture is quite different.

The real price of synchronization is mostly not the fence. It is the line that must come from the other core and go back: 72 ns and more (Section 42.6).

<figure>
<img src="../figures/fig43-9.svg" width="680" alt="Nanoseconds per round if the store goes to a random line of 256 megabytes: relaxed 4.2, acquire and release 5.3, seq_cst 5.3, relaxed with a full fence 6.0. For comparison: a line that goes to another core and back takes 72 nanoseconds or more, and an access to the main memory more than 100.">
<figcaption><b>Figure 43.9</b> The right column of Table 43.3, next to two real waits. Even a full fence costs far less than the way of a line to another core and back.</figcaption>
</figure>

### Check yourself

1. `fence r, w` stands between a store (older) and a store (later). Does it order them?
2. Why is acquire a property of loads, and release one of stores?
3. Peterson's lock is written with a release store to `want[me]` and an acquire load of `want[other]`. Is it right?

<details><summary>Answers</summary>

1. No. The older store is not in the first set.
2. One acquires by *reading* that somebody is finished, and releases by *writing* that one is finished. A load tells nobody anything, and a store learns nothing.
3. No. A release store and a later acquire load of another variable may be exchanged in C. This is SB. It needs `seq_cst`, or a full fence.

</details>

## 43.5 The contract

### Programs without data races

After all this, one might think that nobody can write programs with threads. But most programmers never see a fence, and rightly so. This is thanks to a contract between them, the compiler, and the hardware:

> If a program has no data races, when one imagines it with SC, then it really behaves as with SC.

It is called **SC for data-race-free programs**, SC-DRF. Sarita Adve and Mark Hill proposed it in 1990. Java took it over in 2005, and C and C++ in 2011. (In C, it holds if all atomic accesses are `seq_cst`.)

Why does it work? Whoever protects all shared data with a lock can only look at them with the lock in hand. Between two owners, there is always a release and an acquire. In between, the hardware may do what it likes with the order, since nobody is looking. Reordering is invisible without a race.

And if there *is* a race? Java still gives some weak promises. C gives none at all: the behavior is undefined (Section 41.2).

The contract has a fine point about neighbors. `char a, b;` are two locations in C, even if they are in the same word. So a compiler must not implement `a = 1` by loading the word, changing it, and storing it back. It could overwrite a simultaneous change of b. This is one reason why every modern processor can store single bytes.

### Fast hardware, strong order

If weak models are so difficult, does one at least gain much speed? Less than one might think. A core can load *ahead of time* and check later whether anybody has noticed:

1. The load is executed early, and its line is in the cache.
2. Until the load is retired (Section 36.4), the core watches this line. If another core takes the line away, the value *might* be old. The same is true if the cache throws the line out to make room, since the core is then no longer told when somebody writes to it.
3. In this case, the load and everything after it are thrown away and repeated, as after a wrong prediction.

Mostly, nobody interferes, and the order was only violated in secret. The price is a check for each invalidation in the queue of loads. Figure 43.10 shows the rare case in which somebody does.

<figure>
<img src="../figures/fig43-10.svg" width="680" alt="Core 1 executes two loads, A before B. A misses and takes long. B is executed early and gets 0. Until B is retired, the core watches its line. Core 0 stores 1 into B, and the line is taken away. When A has arrived, B is not retired but thrown away and repeated, and gets 1. Now it looks as if both loads had been executed in order.">
<figcaption><b>Figure 43.10</b> Load B was executed ahead of time. Its line is taken away before B is retired, so B is executed again. The program never sees the 0.</figcaption>
</figure>

Stores have a trick of their own. A store must become *visible* in order, but its *line* may be fetched early. The core asks for the lines of many waiting stores at once. When the turn of a store comes, its line is already there, and writing is fast. The model orders what others can see, not the requests for lines. This is probably why a round with a full fence took 6 ns in Table 43.3, and not 100. (Apple does not document it.)

Kourosh Gharachorloo and others proposed both tricks in 1991, and x86 processors work in this way.

The MIPS R10000 of the 1990s even provided full SC with this trick. In 1998, Mark Hill argued that all makers should do the same, or offer TSO: the last bit of speed was not worth the trouble for the programmers.

So why did RISC-V choose a weak model? The manual gives the reason: it should allow the simplest and the most aggressive cores, and also those inside of larger systems. Strong models cost area, energy, and effort for verification. Every program for the weak model also runs on a machine with TSO. The opposite is not true: programs that were tested only on TSO machines are often wrong here. This is a real danger, and it was discussed for years.

### A case from a company

In 2021, researchers at Huawei published a tool, **VSync**, that does what our lab does: it goes through all orders that a weak model allows, but for real locks. They used it on a lock in one of the company's products, an MCS lock (Chapter 45). An *acquire* was missing. The result was seriously corrupted data. The error had come in when code for x86 was carried over to Arm: on x86, the missing acquire costs nothing and changes nothing.

The tool also works in the other direction. It finds barriers that are stronger than necessary, and weakens them as long as the lock is still right. For the spin lock of Linux, it found barriers similar to those that the experts had worked out by hand over several versions of the kernel.

The lesson: do not write such code yourself if a library has it. And if you must, check it with a tool.

### Check yourself

1. A program protects everything with mutexes. Must its author know whether it runs on x86 or Arm?
2. A thread writes `done = 1` (an ordinary `int`), and another one waits in a loop for it. Both x86 and TSO keep the order of stores. Is the program right on x86?
3. Why does a core not simply send out a store early, and take it back later, as it does with loads?

<details><summary>Answers</summary>

1. No. That is the contract. The fences are inside of `lock` and `unlock`.
2. No. It is a data race in C, and the compiler may load `done` only once (Section 41.2). The model of the hardware is only half of the matter.
3. Others could already have seen the value and calculated with it. A load can be repeated secretly. A store cannot be made unseen.

</details>

## 43.6 A queue without a lock

### One writer for each word

A common task: *one* thread produces, *one* other thread consumes. A network driver and a program, or the sound of a game and the sound card. With exactly one on each side, no lock is necessary, and not even an atomic addition.

The trick is that each word has only one writer. The ring has two counters. `put` says how many values have been put in, and only the producer writes it. `got` says how many have been taken out, and only the consumer writes it. The ring is empty if they are equal, and full if `put - got` is its size. Value number *k* lies in the slot *k* mod size.

You met such rings between a device and its driver in Section 33.3. There, the same question of order came up.

### Which orders?

The producer:

1. It loads its own counter `put`. Nobody else writes it, so `relaxed` is enough.
2. It loads `got`. If the ring is full, it gives up.
3. It writes the value into the slot.
4. It stores `put + 1`.

Step 4 is the flag of a message. So it needs *release*, and the consumer loads `put` with *acquire*. Then the value is in the slot when the consumer looks.

Now the other direction, which is often forgotten. `got` is a message as well: "I have finished reading this slot, you may overwrite it." So the consumer stores it with release, and the producer loads it with acquire. Otherwise, the consumer's load of the slot could happen after the producer has written the next value.

So there are two pairs, one for each direction. You write it in the lab.

<figure>
<img src="../figures/fig43-11.svg" width="680" alt="A ring with 8 slots. got is 9 and is written only by the consumer; put is 13 and is written only by the producer. The values number 9, 10, 11, and 12 lie in the slots 1, 2, 3, and 4, since the slot is the number modulo 8. The producer first loads got with acquire, then writes value number 13 into slot 5, then stores put = 14 with release. The consumer first loads put with acquire, then reads value number 9 from slot 1, then stores got = 10 with release.">
<figcaption><b>Figure 43.11</b> One round of the producer and one of the consumer, in a ring with 8 slots. Each side first looks at the counter of the other one, then uses the slot, and then stores its own counter.</figcaption>
</figure>

### Going to sleep

The consumer finds the ring empty. It does not want to spin, so it sleeps (Section 41.5). It sets a flag, looks once more, and sleeps. The producer puts in a value, and wakes the other one if the flag is set:

| consumer | producer |
|---|---|
| store asleep = 1 | store put = put + 1 |
| load put: still empty? then sleep | load asleep: is it 0? then do nothing |

This looks like message passing, but it is SB. If both loads return the old values, the consumer sleeps although there is a value, and nobody wakes it: a **lost wakeup**. Acquire and release are *not* enough. Both sides need a full fence between store and load.

The fences are necessary, but they do not suffice. The producer can still wake *between* the consumer's look and its sleep. Then the call finds nobody, and the consumer sleeps forever. The cure is the one from Section 41.5. The producer sets `asleep` back to 0 before it wakes. The consumer calls `futex_wait(&asleep, 1)`, which sleeps only if `asleep` is still 1.

In Linux, `set_current_state` contains the consumer's fence for exactly this reason. `wake_up` contains one, too, but only if it really wakes somebody. A producer that looks at a flag first needs its own fence before that look.

The producer pays for its fence at every value, although hardly anybody ever sleeps. For such lopsided cases, Linux has the system call `membarrier`. The rare side calls it, and it executes a fence on *all* cores on which the process is running. Then the frequent side needs no fence at all, only a stop sign for the compiler.

### Fast versions

The two counters belong in different lines (Section 42.5). Otherwise, producer and consumer fight for one. And one can do better still: the producer keeps a *copy* of `got` in a private variable. As long as this old value says that there is room, there really is room, since `got` only grows. So the line of the consumer is fetched only once in many rounds. Rings in network software and in audio programs work in this way.

### Rules for the daily work

1. Take a mutex. It contains the right fences, and it is fast if nobody is waiting.
2. If that is really too slow, take a finished structure from a library.
3. If you write atomics yourself, begin with `seq_cst`.
4. Weaken single accesses only after a measurement, and write next to each release which acquire belongs to it.
5. Test with the ThreadSanitizer, on a machine with a weak model, and check the core of it with a tool that tries all orders.

### Check yourself

1. The producer stores `put` first and writes the slot afterward, both in the source. Can acquire and release still save the program?
2. What goes wrong if two producers use this ring?
3. The counters are `unsigned` and overflow after 4 billion values. Why does `put - got` still give the right number? What must be true of the size of the ring?

<details><summary>Answers</summary>

1. No. Release orders what comes *before* it. The slot is now written after it.
2. Both load the same `put`, write into the same slot, and store the same new counter. One value is lost: a lost update.
3. Subtraction of unsigned numbers works modulo 2³² (Section 2.2), and the difference is never larger than the size. But *k* mod size must also continue correctly over the border, so the size must be a power of two.

</details>

## Summary

- Coherence is about one location, consistency about the order of several.
- SC: one common order, in which each program appears in order. Most machines promise less, but the contract gives it back: without data races, everything behaves as with SC (in C, if all atomic accesses are `seq_cst`).
- TSO: a load may come before an older store; everything else stays in order. RVWMO: nearly everything is free, except for the same address, fences and marks, and dependencies.
- A result is impossible if the arrows "must come before" form a circle.
- Release: everything before it is done. Acquire: everything after it comes later. Together, they pass a message on. Store, then load of another variable, needs more.
- A test shows what is possible. Only the model shows what is impossible.

The older model *processor consistency* and the first form of release consistency (1990) are only of historical interest: they are the ancestors of TSO and of acquire and release. This chapter leaves out the order `consume`, the full formal model of C, the order of accesses to devices (Section 33.6), and proofs.

## Lab 43. The rules of order

The files are in [lab-43.zip](https://leorium.com/arch/downloads/lab-43.zip). Start with `order.h`. `sh run.sh` runs 18 tests.

1. **Predictions.** Answer the five questions in `predict.h` on paper.
2. **The rules.** In `order.c`, write `before` (what must stay in order?) and `source` (which value does a load get?), for SC, TSO, and RVWMO. The machine then tries all common orders, and compares the results of more than twenty litmus tests with the manual. The lab simplifies the manual in three places: two loads of the same word are always in order (so it forbids a few results that the manual allows, such as the one in its Table 80); rules 3, 8, 12, and 13 are missing; and there are no AMOs, no device registers, and no accesses that overlap partly.
3. **Fences.** In `fences.h`, choose the smallest sets for SB, MP, and LB.
4. **The ring.** In `ring.c`, write the queue of Section 43.6, with the weakest orders that are right. The ThreadSanitizer watches while 100,000 values pass, and the test looks at the fences in the RISC-V code.

Then change one acquire in your ring to `relaxed` and look at the message of the ThreadSanitizer (in `build/ring.txt`). Which two accesses does it name?

<details><summary>Hints</summary>

- Part 2: begin with SC and TSO, two lines. Then one line for each rule.
- Part 2: more than one fence can stand between a and b. Look at all of them.
- Part 2, `source`: the two kinds of candidates go into *one* condition with "or". Then the latest one wins. Why does the own store not always win?
- Part 3: which pair must stay in order? The first letter is the older access.
- Part 4: for each of the four accesses to the counters, ask: am I the only writer? Does the other thread learn something from it, or do I?

</details>

## Quiz 43

Allow 50 minutes, on paper, without a computer. Questions 9 to 12 are of the kind that a graduate course asks.

1. What is the difference between coherence and consistency? Give a program that is coherent but not sequentially consistent.
2. Name the two conditions of sequential consistency.
3. Which exchange does TSO permit? Which litmus test shows it?
4. Which fences does message passing need on RISC-V, and where?
5. What does an acquire load promise? What does it *not* promise about older accesses?
6. A load follows a branch that depends on an earlier load. Are the two loads in order? What if the second access is a store?
7. What does "SC for data-race-free programs" mean for somebody who only uses mutexes?
8. Why do errors with missing acquires often stay hidden on x86?
9. Test **S**: core 0 executes x = 2; y = 1. Core 1 loads y and then stores x = 1. In the end, y was loaded as 1, and x is 2. (a) Is this possible with SC? With TSO? With RVWMO? Use arrows. (b) Which smallest changes forbid it?
10. A program uses *double-checked locking*: `if (!p) { lock(); if (!p) p = create(); unlock(); } use(p);` with an ordinary pointer p. (a) Describe an order of events in which a thread uses an object that is not finished. (b) Repair it with C atomics, with as weak orders as possible. (c) Why does the second test inside of the lock need no acquire?
11. A core provides TSO, but executes loads out of order. Load A (older) misses, and load B (younger) hits and is finished. (a) Which result could another core cause that TSO forbids? (b) Which event must the core watch for, until when, and what does it do then? (c) False sharing can trigger this mechanism as well. Why, and what is the effect?
12. Your team wants to replace all `seq_cst` accesses in a library by acquire and release, "for speed on Arm servers". What do you ask, which programs would break, and how do you proceed?

<details><summary>Answers</summary>

1. Coherence: for each single location, all agree on the order of the writes. Consistency: which orders of accesses to *several* locations are visible. SB with store buffers: both cores load 0, although each location for itself behaves perfectly.
2. There is one common order of all accesses that explains the result. In it, the accesses of each core are in program order.
3. A load may come before an older store in the common order. SB.
4. The writer: `fence w, w` between message and flag. The reader: `fence r, r` between flag and message.
5. All later accesses of the thread come after it. Older accesses may still be executed after it: they can move into the section.
6. No, the second load may be executed ahead of time, with a guessed direction. A store is in order after the branch (rule 11).
7. Their programs behave as if there were one common order. They never have to think about fences, on any machine.
8. x86 keeps loads in order with loads, and stores with stores. An acquire load is an ordinary `mov`. So its absence changes nothing, unless the compiler uses the freedom.
9. (a) y was loaded as 1, so (store y) → (load y). x is 2 in the end, so (store x = 1) → (store x = 2). With program order in both cores: x = 2 → y = 1 → load y → x = 1 → x = 2, a circle. SC and TSO keep both pairs (store, store and load, store), so it is impossible. RVWMO keeps neither, so it is possible. (b) A `fence w, w` in core 0 (or a release store of y), *and* order in core 1: a dependency or a branch from the load to the store, or `fence r, w`, or an acquire load.
10. (a) Thread 1 creates the object. Its stores into the object and the store of p become visible in the other order, or the compiler exchanges them. Thread 2 sees p, skips the lock, and reads empty fields. (b) `_Atomic` pointer. The first test loads `p` with acquire into a local variable `q`. Inside of the lock, `q` is loaded again with `relaxed`, and if it is still 0, `q` becomes the new object, and when that is finished, `q` is stored into `p` with release. At the end `use(q)`, the local copy, so that `p` is not loaded once more. (c) Whoever has the lock has already synchronized with the last owner. So `relaxed` is enough there.
11. (a) MP: B loads the old message. Then another core writes the message and the flag. A gets the new flag. Together, this is "flag new, message old". (b) An invalidation (or loss) of B's line, until B is retired. Then B and everything after it is thrown away and repeated. (c) The core watches lines, not words. If another core writes a *neighboring* word, the line is taken away, and loads are repeated for nothing. So false sharing (Section 42.5) costs more than the trips of the line: loads are repeated, too. Processor counters report this as "machine clears".
12. Ask: has it been measured that these accesses cost time? How is it tested? What breaks: everything that is built like SB, with a store followed by a load of another variable, such as Peterson's lock, some flags for "I am going to sleep" and "is there work?", and algorithms in which several threads must agree on the order of independent writes. Counters and simple messages are safe. Proceed one access at a time, with a reason written next to it, a checking tool for all orders, tests on Arm, and a measurement before and after. On Arm, a `seq_cst` store and a release store are even the same instruction, `stlr`. Only the loads differ, and in Table 43.3 both versions took the same time. So do not expect much.

</details>

If you missed question 1 or 2, read Section 43.1 again; for 3, 6, and 9, Section 43.3; for 4, 5, 8, and 10, 43.4; and for 7, 11, and 12, 43.5.

## Key terms

| term | 中文 | meaning |
|---|---|---|
| memory consistency model | 記憶體一致性模型 | the promise about the order of accesses to several locations |
| sequential consistency (SC) | 循序一致性 | one common order, each program in order |
| litmus test | 石蕊測試 | a tiny program with one question about its results |
| TSO | 全儲存順序 | a load may come before an older store, nothing else |
| RVWMO | — | the weak model of RISC-V |
| global memory order | 全域記憶體順序 | the common order of all loads and stores |
| fence | 屏障指令 | orders the accesses before it and after it |
| acquire | 取得語意 | everything later comes after this load |
| release | 釋放語意 | everything earlier comes before this store |
| dependency | 相依性 | an access needs the result of an older load |
| multi-copy atomicity | 多副本原子性 | a store reaches all other cores at the same moment |
| SC-DRF | — | without data races, a program behaves as with SC (in C, if its atomics are `seq_cst`) |

## References

1. Vijay Nagarajan, Daniel J. Sorin, Mark D. Hill, and David A. Wood, *A Primer on Memory Consistency and Cache Coherence*, 2nd ed., Springer (Morgan & Claypool), 2020. Section 3.10, "Putting it All Together: MIPS R10000", pp. 34–35. That the MIPS R10000 provided SC, and how.
2. RISC-V International, *The RISC-V Instruction Set Manual, Volume I: Unprivileged Architecture*, version 20260120, 2026. Chapter 18, "RVWMO Memory Consistency Model", and Appendix A, "RVWMO Explanatory Material".
3. David Howells, Paul E. McKenney, Will Deacon, and Peter Zijlstra, ["Linux Kernel Memory Barriers"](https://www.kernel.org/doc/Documentation/memory-barriers.txt), `Documentation/memory-barriers.txt` in the Linux source. Section "Sleep and Wake-up Functions", on sleeping and waking.
4. Linux man-pages project, [membarrier(2)](https://www.man7.org/linux/man-pages/man2/membarrier.2.html), Linux manual page.
5. Leslie Lamport, "How to Make a Multiprocessor Computer That Correctly Executes Multiprocess Programs", *IEEE Transactions on Computers* C-28(9), 1979, pp. 690–691. [doi:10.1109/tc.1979.1675439](https://doi.org/10.1109/tc.1979.1675439). Worth reading in full. The definition of SC. It assumes that each processor sends its requests in order, and says nothing about the price.
6. Sarita V. Adve and Kourosh Gharachorloo, "Shared Memory Consistency Models: A Tutorial", *IEEE Computer* 29(12), 1996, pp. 66–76. [doi:10.1109/2.546611](https://doi.org/10.1109/2.546611). Worth reading in full. The best overview of the hardware's side. The machines are old, and it was written before C had a model.
7. Jonas Oberhauser and others, "VSync: Push-Button Verification and Optimization for Synchronization Primitives on Weak Memory Models", *ASPLOS 2021*, pp. 530–545. [doi:10.1145/3445814.3446748](https://doi.org/10.1145/3445814.3446748). Worth reading in full. The case of Section 43.5. The tool checks small programs with few threads, so it proves nothing about larger ones.
8. Sarita V. Adve and Mark D. Hill, "Weak Ordering: A New Definition", *ISCA 1990*, pp. 2–14. [doi:10.1145/325164.325100](https://doi.org/10.1145/325164.325100).
9. Kourosh Gharachorloo, Anoop Gupta, and John L. Hennessy, "Two Techniques to Enhance the Performance of Memory Consistency Models", *ICPP 1991*, vol. 1, pp. 355–364.
10. Christopher Pulte, Shaked Flur, Will Deacon, Jon French, Susmit Sarkar, and Peter Sewell, "Simplifying ARM Concurrency: Multicopy-Atomic Axiomatic and Operational Models for ARMv8", *Proceedings of the ACM on Programming Languages* 2 (POPL), 2018, pp. 1–29. [doi:10.1145/3158107](https://doi.org/10.1145/3158107).
11. Hans-J. Boehm and Sarita V. Adve, "Foundations of the C++ Concurrency Memory Model", *PLDI 2008*, pp. 68–78. [doi:10.1145/1375581.1375591](https://doi.org/10.1145/1375581.1375591).
12. Mark D. Hill, "Multiprocessors Should Support Simple Memory-Consistency Models", *IEEE Computer* 31(8), 1998, pp. 28–34. [doi:10.1109/2.707614](https://doi.org/10.1109/2.707614). The advice of Mark Hill.
