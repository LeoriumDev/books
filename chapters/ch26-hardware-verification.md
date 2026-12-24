# Chapter 26. Hardware verification

An error in a program is repaired with an update. An error in a chip is baked into silicon, a hundred million times. A new set of masks costs millions, and two to four months pass until the new chips arrive (Section 25.3). So chip companies employ about as many engineers for *finding* errors as for designing, and for processors often several times as many.

Chapter 20 introduced the tools: a testbench, a reference model, assertions, coverage, and solvers. This chapter asks how one uses them so that they really find something. The lab contains a small processor with ten planted errors, and you will hunt them.

By the end of this chapter, you can:

- say why a passed test alone means little, and what gives it a meaning
- write rules that watch a design from the side, and see when such a rule is empty
- aim random programs at the places where errors hide
- turn a failing program of 40 instructions into one of 5
- prove a rule for all times, and find the invariant that is missing
- explain how a company decides that a chip may be built

You need Chapters 10, 18, 19, 20, 22, and 23.

## 26.1 The task

### What cannot be tried

The registers of a RISC-V core with 32 bits hold 31 · 32 = 992 bits. That alone gives $2^{992}$ states. Nobody can visit them. A simulator at 10,000 cycles per second manages less than $10^{12}$ cycles in a year, and a real chip at 3 GHz needs six minutes for that.

A real case shows the proportions. Bob Bentley of Intel described in 2001 how his team had tested the Pentium 4. Their simulation of the whole chip ran at 3 to 5 cycles *per second* on one computer, on newer ones at about 15. With several thousand computers, they reached 238 billion cycles before the first chip was made (simulations of single parts included). The chip itself, at 1 GHz, has done as much after four minutes.

And still the first chips started several operating systems within days. So the art is not to test *much*. It is to choose the right four minutes.

### Where errors come from

Bentley's team recorded 7,855 errors before the first chip. That was 3.5 times as many as for the Pentium Pro of 1995.

**Table 26.1** How the errors of the Pentium 4 were found, before the first chip

| method | errors | share |
|---|---|---|
| simulation of single parts of the chip | 3,411 | 43% |
| simulation of the whole chip | 2,398 | 31% |
| reading the code | 1,554 | 20% |
| proofs, comparison with the circuits, and others | 492 | 6% |

One fifth was found by people who simply *read*. And parts alone gave more than the whole. Bentley's main reason: a part can be brought into strange situations directly. In the whole chip, such a situation needs a long chain of coincidences. (Parts were also tested first, long before a whole chip existed, so they got the easy errors.)

Do not read the last row as "not worth it". Proofs found more than 100 errors. In the team's opinion, no other method would have found about 20 of them before the first chip. One of them, in the multiplier, appeared with random numbers once in $5 \times 10^{20}$ tries.

The team also studied the causes of many errors. The largest groups were simple slips such as typing errors (13%) and misunderstandings between people (11%). Difficult special cases, which everybody thinks of first, were only 8%.

This is a report by the company itself about one project, 25 years ago. But the reports on newer surveys of the industry also name specifications that are wrong, incomplete, or constantly changing as a common complaint. No amount of testing against a wrong specification helps.

### Two questions

For each test, ask two things. *Would the error have become visible here?* This needs a rule or a model that notices it (Sections 26.2 and 26.4). *Did we get to the place at all?* This needs inputs with an aim (Section 26.3). A test that fails at either question passes, and it means nothing.

### Check yourself

1. The simulation of a chip runs at 15 cycles per second. How long does it take to start an operating system that needs 3 billion cycles?
2. A team has found 200 errors in the last month, and 40 per week in the last weeks. Another one found 200 a year ago and none since. Which chip would you build? What else would you like to know?

<details><summary>Answers</summary>

1. 200 million seconds: more than six years. This is why one uses special machines for it (Section 26.6).
2. Not the first one: errors still arrive at an unchanged rate. For the second one, first ask whether new kinds of tests were added in this year. If always the same tests run, silence says nothing.

</details>

## 26.2 Rules beside the design

### A monitor

An assertion with a memory is a small program that runs beside the design. It looks at the wires in each cycle, and it knows what must never happen. For the buffer (FIFO) of Section 19.6 with 4 places, four rules say most of it:

- **Hold:** an offered value stays until it is taken.
- **Full:** the number of values sent minus those received is between 0 and 4.
- **Order:** the values leave in the order of their arrival.
- **Wait:** if something is stored, it is offered after at most 20 cycles.

The first two need a memory of one cycle and a counter. The third needs a queue: a simple model of the FIFO beside the real one. The model may be slow and wasteful. That is its strength. It has no pointers that wrap around, so it cannot contain the same error. Figure 26.1 shows both at the same moment.

<figure>
<img src="../figures/fig26-1.svg" width="680" alt="Above, the FIFO as a design: four places in a ring. Places 2, 3, and 0 hold 7, 9, and 4. The read pointer is at place 2, the write pointer at place 1. Below, the monitor: a plain queue with 7, 9, 4, oldest first. It listens to the wires at the input and at the output. Two rules hold: 3 values are inside, and the value that leaves, 7, is the first in the queue.">
<figcaption><b>Figure 26.1</b> The FIFO keeps its values in a ring, and the monitor keeps the same values in a plain queue. It sees only the wires at the two ends, so it cannot copy a mistake from the inside.</figcaption>
</figure>

### Good things that must happen

The first three rules say that something bad *never* happens. Such a rule is a **safety** property. If it is broken, one can point to the cycle. The fourth one is different. Without "20 cycles" it would say: "at some time, it is offered." This is a **liveness** property. A finite test can never refute it, since the good thing might happen tomorrow. In practice, one gives it a limit, as here, and it becomes a safety rule. The price: one must justify the limit.

Without a rule of this kind, there is a famous hole. A design that does *nothing at all* breaks no safety rule. Even our four rules still have this hole. A FIFO that never sets `in_ready` stores nothing, so it never has to offer anything. A fifth rule is needed: if there is room, `in_ready` comes after at most 20 cycles.

### Empty rules

"If `error` is 1, then in the next cycle `stop` is 1." This rule passes in every test in which `error` never becomes 1. It passes **vacuously**. The report still shows a green line. Tools therefore count how often the condition was true. *A rule without such a number is a decoration.*

### Two sides of one rule

A rule about a connection has two sides. For the sender, "an offered value stays" is a duty: one *asserts* it. For the receiver, the same rule is a promise that it may rely on: one *assumes* it when testing or proving the receiver alone. So the same file is used twice. If the sender keeps its word in every situation, both proofs fit together, and one never needs to look at sender and receiver at the same time. This is how one cuts a large proof into small ones.

If both sides only *assume* and nobody asserts, the proofs are both right, and the chip may be wrong. There is a second trap. A liveness rule on one side may depend on one of the other side, in a circle: A sends if B is ready, and B is ready if A sends. Each one alone is right. Together, they wait forever.

### Check yourself

1. Write a rule for an arbiter of three devices: `request` and `grant` with three bits each. Which are safety rules, which is a liveness rule?
2. Why is a monitor that reads the FIFO's own counter worse than one that counts by itself?

<details><summary>Answers</summary>

1. Safety: at most one bit of `grant` is 1. No `grant` without `request`. Liveness: a `request` that stays gets a `grant`, say, after at most 10 cycles.
2. If the counter is wrong, both agree on the wrong value. The error confirms itself.

</details>

## 26.3 Random tests with an aim

### The device

The processor of the lab has 14 kinds of instructions. In front of its memory, there is a small cache with 4 lines. Before that is a write buffer with 4 places: stores wait there, so that the processor need not wait for the cache. A line holds 8 bytes. Each address has exactly one line where it may be, and addresses 32 bytes apart share one. So 0, 32, and 64 push each other out. A store changes only the line, which is then marked as *changed*. When another address needs its place, the line is first written back to memory. (Chapter 27 explains why caches are built this way.) If a store goes to the same word as the *youngest* entry of the buffer, it is simply added to this entry.

For a program, all this is invisible. A load must always find the newest value, whether it is in the buffer, in the cache, or in memory.

<figure>
<img src="../figures/fig26-2.svg" width="640" alt="A load asks for address 32. The write buffer holds, from old to young: address 32 with 0, address 0 with 7, address 32 with 128. The cache holds an older value of address 32. The youngest entry, 128, is right.">
<figcaption><b>Figure 26.2</b> Two stores to address 32 wait in the buffer, and the cache still holds an older value. A load must take the youngest one, for each byte.</figcaption>
</figure>

Such hidden machinery is the home of errors. We planted ten. Then we let random programs of 40 instructions run on the device and on a simple model, and compared all registers and the whole memory at the end.

The first generator is **plain**: every kind of instruction, every register, and every address is equally probable. The second one is **aimed**.

**Table 26.2** Number of random programs until an error is found: the median of 21 attempts

| error | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| plain | 6,860 | 17,241 | 8 | 8 | 1,042 | 433 | 18 | never | 3 | 397 |
| aimed | 4 | 7 | 1 | 1 | 25 | 6 | 5 | 17 | 2 | 30 |

"Never" means: not in 100,000 programs, in most of the attempts. The device and the comparison were the same. The two generators differ only in what they ask. Figure 26.3 shows the distance between them.

<figure>
<img src="../figures/fig26-3.svg" width="680" alt="The number of random programs until each of the ten errors is found, on a logarithmic scale. Error 1: plain 6,860, aimed 4. Error 2: plain 17,241, aimed 7. Error 3: plain 8, aimed 1. Error 4: plain 8, aimed 1. Error 5: plain 1,042, aimed 25. Error 6: plain 433, aimed 6. Error 7: plain 18, aimed 5. Error 8: plain never, aimed 17. Error 9: plain 3, aimed 2. Error 10: plain 397, aimed 30.">
<figcaption><b>Figure 26.3</b> The numbers of Table 26.2. Each step upward is a factor of 10. The hollow point means: not found in 100,000 programs.</figcaption>
</figure>

### What an aimed generator does

Take error 1: if two stores to the *same* word are waiting, a load gets the older one. To see this, a program needs a store, a store to another word, a second store to the first word with another value, and then a load from there, all before the buffer empties. (Without the store in between, the second one would be added to the first entry.) With 64 words chosen freely, this hardly ever happens. So:

1. **Few places.** Each program chooses 2 to 6 addresses, some of which want the same line of the cache. Conflicts become the normal case.
2. **Few registers.** With 3 to 6 registers instead of 15, each result is soon used again. A wrong value that nobody reads is not noticed.
3. **Special values.** 0, -1, 127, 128, and the smallest number, $-2^{31}$. Error 8 occurs with one single value of a register. A free 32-bit number is that value once in 4 billion times.
4. **Values that are not 0.** The memory starts with zeros. If a program stores zeros, a lost store is invisible.
5. **Character.** Each program rolls its own mixture at the beginning. One has almost 60% stores and fills the buffer, the next has few. The average of all situations is never an extreme one.

### Coverage: did we get there?

One should not guess whether the aim is good. One counts. We added counters for five situations in the device:

**Table 26.3** In how many of 1,000 programs did the situation occur?

| situation | plain | aimed |
|---|---|---|
| a load finds its word in the buffer | 246 | 964 |
| a load finds *two* entries with its word | 2 | 538 |
| a word is loaded, and only a part of it is in the buffer | 38 | 468 |
| a store meets a full buffer | 398 | 664 |
| a changed line is written back | 981 | 873 |

Such a list, made *before* the tests from the specification and the design, is **functional coverage**. The second line explains error 1: the plain generator reaches the place in 2 of 1,000 programs, and even then, the values must differ, and the difference must survive to the end.

Look at the last line, too. There, aiming made it *worse*. And our aimed generator has a complete hole: its loads and stores never use a base register, only fixed addresses. An error in the addition of the address would never be found, not after a billion programs. Every aim is also a blind spot. So one always mixes: several generators, and some purely random programs.

### More intelligent generators

Three steps follow in industry. **Constraints:** one writes rules such as "address divisible by 4" and "60% loads", and a solver finds random values that obey them all. SystemVerilog has this in the language. **Feedback:** the generator keeps programs that reached something new, and changes them a little. This is the principle of fuzzing (Section 20.6). **Learned aims:** a program adjusts the weights itself until the counters rise. All three fail at the same point: if a situation is missing in the *list*, no counter shows that it was never reached.

### Check yourself

1. Each program finds an error with the probability 1/500. How many programs are needed for 99% certainty?
2. A counter for "buffer full *and* load finds two entries *and* the line is not in the cache" stays at 0. Name two possible reasons, and what you do in each case.

<details><summary>Answers</summary>

1. ln 0.01 / ln (1 - 1/500) = 2,301.
2. The generator does not get there: give it a new aim, or write a program for it by hand. Or the situation is impossible: prove this (Section 26.5), and write down the reason. Do not simply delete the line.

</details>

## 26.4 From a failure to its cause

### Compare early

Comparing only at the end is simple, but it wastes information. The error happened somewhere among thousands of instructions. So a processor for tests has an additional output: for each finished instruction, its address, the register written, the value, and the memory access. The simulator of the instruction set runs one instruction for each such line, and the comparison stops at the *first* difference. For RISC-V, such an interface is widely used, the RISC-V Formal Interface (RVFI).

What does this comparison *not* see?

- **Time.** An instruction that needs 100 cycles instead of 1 gives the same lines. There must be separate limits for speed.
- **What stays behind.** A store that is reported correctly but later lost in the cache is noticed only when somebody loads it.
- **Side effects** of instructions that were started and thrown away: a line in the cache, a request to a device. Chapter 38 shows what an attacker does with them. If such an instruction still writes a register, it is noticed only when somebody reads this register.
- **Freedom.** With interrupts, several cores, or loads that may be reordered, more than one result is right. A model with only one answer gives false alarms. It must be told when the interrupt came, or check whether the result belongs to the *allowed* ones (more on this in Section 43.3).
- **Lies.** The output says what the processor *reports*. If the wire to the report is right and the one to the register is wrong, the lines agree. So the registers themselves must be compared from time to time.

### Make it small

A random program that fails is ugly: 40 or 4,000 instructions, most of them irrelevant. Before anybody thinks, a program should make it small. The method is simple. Leave out a part and try whether the error remains. If yes, keep the shorter one. If not, put it back. Begin with halves, then quarters, and finally single instructions, until none can be left out. The result is **1-minimal**. The method is known as **delta debugging** (Andreas Zeller, 1999). Figure 26.4 follows an example.

<figure>
<img src="../figures/fig26-4.svg" width="680" alt="A program with 16 instructions fails because of numbers 2, 5, and 6. Try 1: without 1, 2, 3, 4, 5, 6, 7, 8: passes, put back. Try 2: without 9, 10, 11, 12, 13, 14, 15, 16: still fails, left out. Try 3: without 1, 2, 3, 4: passes, put back. Try 4: without 5, 6, 7, 8: passes, put back. Try 5: without 1, 2: passes, put back. Try 6: without 3, 4: still fails, left out. Try 7: without 5, 6: passes, put back. Try 8: without 7, 8: still fails, left out. Try 9: without 1: still fails, left out. Try 10: without 2: passes, put back. Try 11: without 5: passes, put back. Try 12: without 6: passes, put back. After 12 tries, 2, 5, and 6 are left.">
<figcaption><b>Figure 26.4</b> A program with 16 instructions that fails because of numbers 2, 5, and 6 together. A line through a box means: left out in this try. After 12 tries, only these three are left.</figcaption>
</figure>

It needs no knowledge of the design at all, only a test that can be repeated. In our device, 40 instructions became 2 to 11, depending on the error (the median of 21 programs each), with 21 to 58 test runs. One of the programs for error 1 became:

```text
ADDI x4, x4, 128          x4 = 128
SW   x3, 32(x0)           the old value: 0
SB   x1, 0(x0)            another word
SW   x4, 32(x0)           the new value: 128
LHU  x5, 32(x0)           gets 0
```

Now a human can think. Two warnings. The test must ask for the *same* failure. Otherwise the program slides from one error to another while it shrinks. And do not expect equal programs from equal errors. We made 200 failures of error 1 small and got 200 different programs. To sort the failures of a night, one compares the first difference, or one repairs an error and runs all the others again.

1-minimal does not mean smallest. If two instructions can only be left out *together*, the method stays where it is. One can also try pairs, at the price of many more runs.

### Check yourself

1. A program with 32 instructions fails only because of number 7 and number 20 together. The halving begins with blocks of 16. What happens in the first two tries?
2. A failure appears only in one of 10 runs of the same program on a simulator with random timing. What must be changed before making it small?

<details><summary>Answers</summary>

1. Without 1 to 16, number 7 is missing: no error, put it back. Without 17 to 32, number 20 is missing: put it back. Then blocks of 8: numbers 9 to 16 and 25 to 32 can go.
2. The random timing must come from a stored start value (seed), so that each run can be repeated exactly. Otherwise a part is thrown away because the error did not appear by chance.

</details>

## 26.5 Proof

### Visit every state

For small designs, "nobody can visit all states" is wrong. The control of a FIFO with two pointers and a counter has 3 bits for each of them: 9 bits, 512 states. Begin at the state after reset. Try all inputs, note all new states, and continue from each of them until no new one appears. This is breadth-first search, and called **model checking** here. The FIFO reaches 40 states. In all of them, at most 4 places are used. So the rule is *proven*, for all inputs and all times. Figure 26.5 shows them.

<figure>
<img src="../figures/fig26-5.svg" width="680" alt="A grid of 64 states: the read pointer from 0 to 7 and the counter from 0 to 7. The search reaches the 40 states with a counter of 0 to 4. Each one contains the number of steps after reset, from 0 to 11. The 24 states with a counter of 5 to 7 are never reached. In a FIFO that accepts a fifth value, five steps lead from the start straight up into the first bad state.">
<figcaption><b>Figure 26.5</b> The states of the FIFO in which the counter fits the two pointers: 64 of the 512. The search reaches 40 of them, and all of these lie below the line. The other 448 states of the 512 are never reached either.</figcaption>
</figure>

If a bad state appears, the search gives the shortest way there: a **counterexample**. For a FIFO that accepts a fifth value, the way has five steps.

Now add the data. With 1 bit per value, there are 640 states, with 2 bits 10,240, with 3 bits 163,840. Each further bit multiplies by 16, and at 5 bits, there were 42 million, and the search needed 6 seconds. For 8 bits, it would be 172 billion. This is the **state explosion**.

### Ask a solver

The other way was in Section 20.5. A solver does not list states but searches for values that fulfill a formula.

- **Bounded model checking** asks for a way of at most *k* steps from the start to a bad state.
- **Induction** asks for *k* good states in a row, *anywhere*, after which a bad one follows. If there are none, and the first *k* states are good, the rule holds forever.

"Anywhere" is the trouble. The solver may begin in a state that can never occur. For the FIFO, one such state is: the counter says 2, and the two pointers are equal. In this state, everything looks harmless. Then one value is taken out that was never there, and the pointers pass each other.

A larger *k* does not help here. The FIFO can stand still, so the solver simply waits *k* cycles in the wrong state.

<figure>
<img src="../figures/fig26-6.svg" width="640" alt="All states as an area. Inside it, the good states, and inside these, the reachable ones with the start. A way leads from a good but unreachable state to a bad state. An invariant separates the reachable states from that one.">
<figcaption><b>Figure 26.6</b> Induction fails if a way leads from a good but unreachable state to a bad one. An invariant cuts off these states.</figcaption>
</figure>

What helps is to tell the solver what the design *always* fulfills: the counter is equal to the distance between the pointers. (The FIFO of Section 19.6 has no counter and does not have this problem. A counter is a second copy of the same fact, and the copy causes the trouble.) This is an **invariant**. It is not simply believed. It is a further rule and must be proven together with the first one. With it, the proof succeeds at *k* = 1.

There is a method for finding it. Look at the first state of the failed induction. Ask: can this really occur? If yes, you have found an error, or need a larger bound to see it. If no, *why not*? The answer is the invariant.

### Follow one value

"The values leave in the right order" seems to need a second FIFO beside the first one. There is a more elegant way. Follow *one single* value, and let the solver choose which one:

```verilog
// Follow one value. "mark" is a free input, so the solver chooses which one.
reg follow = 0; reg [2:0] ahead; reg [W-1:0] gold;
always @(posedge clk)
  if (reset) follow <= 0;
  else if (!follow && mark && in) begin
    follow <= 1; gold <= in_data; ahead <= stored - out;
  end
  else if (follow && out) begin follow <= ahead != 0; ahead <= ahead - 1; end
```

`gold` remembers the value, and `ahead` counts how many others still leave before it. `stored` is the number of values in the FIFO, counted by the monitor itself. `mark` is an input that nobody controls. So the proof must hold for each choice of the moment. If a value that leaves could ever be the wrong one, there would be a choice of `mark` that shows it. The state grows by one value and two small counters. (A value that never leaves is not noticed. That needs the rule Wait.) Figure 26.7 shows one run.

<figure>
<img src="../figures/fig26-7.svg" width="680" alt="The contents of a FIFO after each of five cycles, oldest value at the bottom. Cycle 1: 3 comes in, mark = 1; stored: 5, 8, 3; ahead = 2. Cycle 2: 5 leaves ; stored: 8, 3; ahead = 1. Cycle 3: 6 comes in ; stored: 8, 3, 6; ahead = 1. Cycle 4: 8 leaves ; stored: 3, 6; ahead = 0. Cycle 5: 3 leaves: equal to gold; stored: 6; the comparison is done.">
<figcaption><b>Figure 26.7</b> The FIFO after each of five cycles, with one possible choice of the solver: it marks the 3. When <code>ahead</code> is 0 and a value leaves, this value must be equal to <code>gold</code>.</figcaption>
</figure>

The rules, with four invariants. `held` is the monitor's own count, sent minus received:

```verilog
    full:  assert (held <= 4);
    sent:  assert (!out || held != 0);
    order: assert (!(follow && ahead == 0 && out) || out_data == gold);
`ifdef INV
    held_right:  assert (held == count);
    count_right: assert (count == wr - rd);
    place_right: assert (!follow || ahead < count);
    value_right: assert (!follow || store[rd[1:0] + ahead[1:0]] == gold);
`endif
```

**Table 26.4** Four ways to check the order of a FIFO with 4 places, 8 bits each (with Yosys, Z3, and ABC)

| method | result | time, s |
|---|---|---|
| bounded, 8 cycles | no error in 8 cycles | 0.2 |
| bounded, 10 cycles | no error in 10 cycles | 1.0 |
| bounded, 12 cycles | no error in 12 cycles | 4.5 |
| bounded, 20 cycles | stopped after 100 s | |
| induction, no invariants | fails, although the design is right | 0.05 |
| induction with four invariants | *proven* for all times | 0.05 |
| IC3, no invariants | *proven* for all times | 0.7 |

The bounded check becomes about twice as slow with every cycle. The induction needs a fraction of a second, because it looks at a single step. But a person had to find four lines.

The last row is **IC3**, invented by Aaron Bradley (2011). It finds invariants *by itself*. For each number of steps *i*, it keeps a rough description of the states that can be reached in at most *i* steps. If a bad state could follow from some state *s*, it asks only a small question: can *s* follow *in one step* from the description before it? If not, *s* is excluded, together with as many similar states as possible. When two neighboring descriptions become equal, nothing new can come: they are an invariant. It needed 4 seconds for 32 bits and 13 for 64. On larger designs, it often runs without an end, and nobody can predict when. Then a human must help again: with invariants, by cutting the design into parts, or by making it smaller. For the *width*, there is a good argument: a FIFO that never looks at its data treats 2 bits like 64. For the number of *places*, there is none. That a FIFO with 4 places is right says nothing certain about one with 64.

The same solver also answers a friendlier question, **cover**: "Show me a way to this situation." It writes the test for a counter that stays at 0, or proves that the place is unreachable. And it shows that a rule is not empty.

### What a proof proves

A proof covers the *rules that were written*, for the *model that was read*, under the *assumptions that were made*. Each of the three can be wrong. The best check is the one from Chapter 20: break the design on purpose. If the proof still succeeds, a rule is missing.

This happened to us. In the first version of this section, the monitor did not count by itself. It read the FIFO's own counter. Then we planted an error: the value 0x42 is stored *twice*, and the counter is increased twice, too. Bounded check, induction, and IC3 all said "proven". The counter and the error agreed with each other, exactly as in the second question of Section 26.2. With its own count, the monitor finds the error at once.

The same methods work outside of chips. The Linux kernel accepts a small program from a user (eBPF) only after a checker has followed its possible paths, and languages such as Dafny let a solver prove rules about ordinary programs. There, too, the work is in the invariants.

### Check yourself

1. A counter counts 0 to 9 and has 4 bits. The rule is "never 12". Does induction with *k* = 1 succeed? What is the invariant?
2. A proof of a processor assumes that the memory answers within 10 cycles. In the finished chip, it sometimes takes 11. What does the proof say then?

<details><summary>Answers</summary>

1. If the counter goes from any value other than 9 to the next one: no. 11 is good, and 12 follows. Invariant: the value is at most 9.
2. Nothing at all. The assumption must be asserted at the memory, in simulation and, if possible, in the real chip.

</details>

## 26.6 In a company

### Who does what

For processors, five verification engineers for one designer are not unusual. They read the same specification and build the model *from it*, not from the design. If the same person does both, a misunderstanding appears on both sides, and the comparison is silent.

The work follows a plan that is written before the design is finished: a list of features, and for each one, how it is checked and how one sees that this has happened. Testbenches are built from standard parts, for which SystemVerilog has a common library, **UVM**: a generator of transactions, a driver that turns them into signals, a monitor that turns signals back, and a **scoreboard** that compares with the model (it has nothing to do with the one in Chapter 24). The parts for a bus can be bought or reused in the next project. The price is a lot of code before the first test runs.

Every night, thousands of programs run with new seeds. This is the **regression**. In the morning, a program has sorted the failures by their first difference.

### Faster than simulation

**Table 26.5** Four ways to run a design before it is sold (rough values. The first row fits Table 20.2 and Bentley's report, and the others are our estimate)

| | cycles per second, roughly | visible | for |
|---|---|---|---|
| simulation | 10 for a whole chip, 10,000 or more for a small core | everything | finding and understanding errors |
| emulator: a special computer for circuits | 1 million | almost everything | starting an operating system |
| FPGA (Section 25.3) | 10 to 100 million | little | software, long programs |
| the first chips | billions | only what was built in | what nobody thought of |

Figure 26.8 shows what these speeds mean for one task.

<figure>
<img src="../figures/fig26-8.svg" width="680" alt="Cycles per second on a logarithmic scale, and the time for 3 billion cycles. Simulation of a whole chip: 10 per second, 9.5 years. Simulation of a small core: 10,000, 3.5 days. Emulator: 1 million, 50 minutes. FPGA: 10 to 100 million, 5 minutes to 30 seconds. The first chips: billions, 3 seconds or less.">
<figcaption><b>Figure 26.8</b> The speeds of Table 26.5, each step a factor of 1,000, and the time for the 3 billion cycles that an operating system may need to start (first question of Section 26.1).</figcaption>
</figure>

Hunting an error in the finished chip is miserable, since one cannot look inside. So chips contain small recorders for signals, and random programs that check themselves by a second calculation. Many errors can be avoided there by switching something off. For this purpose, designers build in "chicken bits": switches that turn off a new, risky feature. What remains is published in a list of **errata**. Every large processor has dozens of them. Read the list of your processor once.

### Test less, prove more?

In 2009, Roope Kaivola and others from Intel reported on the execution units of the Core i7. They had proven the data paths of this part by symbolic simulation, a method in which a run calculates with formulas instead of numbers, and its control by induction, with about 800 invariants. They dropped tests by coverage goals for this part completely. The effort was about 20 person-years. According to their slides, three errors reached the finished chip, fewer than in any other part of it. The limits are just as instructive. The connections of the unit to the outside were *assumed*, and these assumptions were checked only in simulation. And the team built on experience and programs from earlier projects. A division unit or a decoder is well suited. For complete processors, one mostly proves less: that each single instruction does what the specification says, for a limited number of cycles, with the memory replaced by assumptions (Section 20.6).

### When is one finished?

Never. One *stops*, when several signs come together: all points of the plan are done; the counters are full or their holes explained; no new errors for weeks, although new kinds of tests were added; all proofs hold, and the assumptions are checked. And then somebody signs, and millions are spent.

How well does this work? In a survey by Siemens and the Wilson Research Group from 2024, only 14% of chip projects reported that their first chips were good enough for production. In 2026, it was 5%. (In 2022, it had been 24%. But since 2024, the participants have been found in another way, so the numbers before and after cannot be compared directly. And they are what people say about their own projects.)

### Check yourself

1. Why is the model not written by the designer of the unit?
2. A project has 100% coverage and no failures. Name two reasons why the chip can still be wrong.

<details><summary>Answers</summary>

1. If the designer has misunderstood the specification, the model contains the same misunderstanding, and both agree.
2. A situation is missing in the list. The rules or the model do not notice a certain error. An assumption does not hold. The specification itself is wrong.

</details>

## Summary

- A test means something only if it reaches the place of an error *and* would notice it.
- Rules beside the design catch errors where they happen. A rule whose condition never occurred has checked nothing.
- Random programs need an aim: few places, few registers, special values, and changing mixtures. Counters show whether the aim works. Every aim is also a blind spot.
- Compare each finished instruction with a model, and let a program make failures small.
- Searching all states proves a rule for small designs. For larger ones, induction needs invariants, and IC3 often finds them.
- A proof is as good as its rules and assumptions.
- One stops when several independent signs agree, never because all errors are found.

This chapter leaves out the classes and the syntax of UVM and SystemVerilog, the logic behind assertions (temporal logic), the merging of coverage from many computers, and tests for faults of production (every single chip is tested for broken wires, which is another task).

## Lab 26. The hunt

The files are in [lab-26.zip](https://leorium.com/arch/downloads/lab-26.zip). Start with `hunt.h`. Do not read `device.c`: it contains the ten errors. `sh run.sh` runs 15 tests. (One of them passes from the start: it only checks that the generator writes legal programs.)

1. **Predictions.** Answer the five questions in `predict.h` on paper.
2. **A rule beside the design.** Write the monitor of the four rules in `watch.c`.
3. **Aimed programs.** Improve the plain generator in `aim.c` until 300 programs find each error, five times in a row.
4. **Make it small.** Write `shrink` in `shrink.c`.
5. **Proofs.** Write the search through all states and the induction in `explore.c`.
6. **Without points: solve the cases.** Make one failing program small for each of the ten errors. Write down in one sentence what is broken in the device. Only then read `device.c`. How many did you name correctly? Then think of an eleventh error that your generator would never find.

<details><summary>Hints</summary>

- `watch`: keep a queue with at most 4 values, a counter for idle cycles, and a note whether the line before belongs to the same life. Check the rules in the given order, before you change the queue.
- `aim`: read Section 26.3 once more, and print the first programs. If one error is never found, ask what must meet, and how probable that is.
- `shrink`: after a number has become 0, perhaps another instruction can go. Repeat until a whole round changes nothing.
- `explore`: note for each state from where and with which input it was first reached.
- `induct`: calculate backward. Which good states lead to a bad one in one step? Which good states lead to one of those?

</details>

## Quiz 26

Allow 75 minutes, on paper, without a computer. Questions 9 to 12 are of the kind that a graduate course asks.

1. Give a safety rule and a liveness rule for a traffic light at a crossing.
2. "If `full` is 1, then `in_ready` is 0" passed in all 5,000 tests. Which number do you ask for?
3. An aimed program chooses among 4 addresses instead of 64. How much more probable is it that two given stores go to the same address? That three do?
4. Why do programs that store only zeros find so few errors?
5. A program with 64 instructions fails because of one single instruction. How many tests does halving need until only this one is left, if each half is tried?
6. A design has states 0 to 7. Input 0: the state stays. Input 1: *s* becomes *s* + 2 (mod 8). It starts at 0. Which states are reachable? The rule is "never 5". Does induction with *k* = 1 prove it? With *k* = 3?
7. Give an invariant for question 6 that makes the proof succeed.
8. Which of these does a comparison of finished instructions notice: (a) a multiplication gives a wrong low bit; (b) the branch predictor always guesses wrong; (c) `x0` is changed by a load; (d) the cache loses a line that nobody loads again?
9. **A budget.** A simulator runs 2,000 programs per hour on one computer. You have 50 computers for one week. Error A needs 5,000 programs of the plain generator on average, error B 40 million. An aimed generator finds B with one of 100,000 programs, but never A. (a) How many programs run in one week? (b) With which probability is B found if everything runs plain? (c) Divide the computers so that both are found with more than 99%. (d) You do not know the errors in advance. How would you divide them, and why?
10. **A cache as a design.** You want to prove that a cache always returns the value last written, for all addresses. (a) Why is a search through all states hopeless for 32 KB? (b) Use the idea of following one value. What does the solver choose, and what is remembered beside the design? (c) Which invariant connects the cache, the memory, and the remembered value? (d) The memory behind the cache is replaced by a simple assumption. What must it say? What happens if it says too much, for example "the memory always answers in the next cycle"?
11. **A decision.** Six weeks before the planned date, a team has: functional coverage 97%; 4 new errors in the last week, of which 3 were found by a new generator that has been running for 5 days; proofs for all FIFOs and the division unit; no test with two cores and interrupts at the same time. (a) What do you learn from the 3 errors? (b) What do you ask about the missing 3%? (c) Would you build the chip? Give the conditions. (d) The manager proposes a chicken bit for the new prefetcher (a part that loads data before the program asks for them). What does it need so that it helps, and what does it not cover?
12. **Verification by a language model.** A company lets a language model write the reference model, the assertions, and the design from the same specification. All tests pass. (a) Which principle of this chapter is violated? (b) How do you measure whether the assertions are worth something, without reading them all? (c) For which tasks of this chapter would you use such a program without worry, because the result can be checked? (d) Which part remains hard to check?

<details><summary>Answers</summary>

1. Safety: never green for both directions. Liveness: whoever waits gets green at some time (with a limit: within 2 minutes).
2. How often `full` was 1. If never, the rule has checked nothing.
3. Two: 1/4 instead of 1/64: 16 times. Three: 1/16 instead of 1/4,096: 256 times.
4. The memory already contains zeros. A lost, exchanged, or misplaced store leaves the same picture.
5. At most 2 tests per halving, 6 halvings: at most 12, on average fewer.
6. 0, 2, 4, 6. *k* = 1 fails: 3 is good, and 5 follows. *k* = 3 fails as well: 7, 1, 3 are good, then 5 comes. (With input 0, one can also wait in 3.)
7. The state is even. It holds at the start, it is preserved, and 5 is odd.
8. (a) yes. (b) No: only slower. (c) Yes, as soon as `x0` is reported or used. (d) No.
9. (a) 2,000 · 50 · 168 = 16.8 million. (b) 1 - e^(-0.42) = 34%. (c) Aimed: for 99%, 4.6 · 100,000 = 460,000 programs. Plain for A: 4.6 · 5,000 = 23,000. Already 2 computers aimed (672,000 programs) and 1 plain (336,000) are enough. (d) For example, half and half, or several differently aimed ones and a third plain. The gain of an aim is large, but its blind spot is unknown. Each share costs only a constant factor for the other.
10. (a) 32 KB are 262,144 bits of data alone, so $2^{262144}$ states. (b) One address (constant, freely chosen), and the last value written there (at the start: what the memory holds there). (c) If the line of this address is in the cache, its place holds the remembered value, *and if the line is not marked as changed, the memory holds it, too*. If it is not in the cache, the memory holds it (or a write that is under way). Without the middle part, induction fails: it begins with a line that is wrongly marked as unchanged, and throws it away. (d) A load of the chosen address from the memory gives what the *cache* last wrote back there. If it says too much, the proof covers only a world with a fast memory. An error that needs a slow answer, such as a second request in between, is not found, and the report still says "proven".
11. (a) The new generator reaches places that the others did not. The curve of errors has not become flat. It has only been flat for the old tests. More will follow. (b) Which points they are. Are they unreachable, with a proof, or merely not reached? 3% of the simple ones, or exactly the difficult combinations? (c) No, not yet. Conditions: tests with two cores and interrupts; several weeks of the new generator without new errors; each hole explained. Compare the cost of a delay with that of new masks and three more months. (d) It must be tested itself: the chip must be right with the bit switched *off*, at full tests. The performance without the prefetcher must be acceptable. It does not cover errors outside the prefetcher, or those in the switching itself.
12. (a) Independence: the same misunderstanding of the specification can be in all three. (b) Plant errors in the design, and count how many the assertions notice. Count how often each condition was true. (c) Aimed generators (coverage measures them), making failures small, invariants (the solver checks them), programs for a missing situation (a counter shows it). (d) Whether the rules are complete and mean what the specification means, and whether the specification itself is right.

</details>

If you missed question 9 or 3 or 4, go back to Section 26.3; 1, 2, or 12: 26.2; 5 or 8: 26.4; 6, 7, or 10: 26.5; 11: 26.6.

## Key terms

| Term | 中文 | Meaning |
|---|---|---|
| verification | 驗證 | showing that a design does what its specification says |
| safety property | 安全性質 | something bad never happens |
| liveness property | 活性性質 | something good happens at some time |
| vacuous | 空泛成立 | true only because the condition never occurred |
| constrained random test | 受約束隨機測試 | random inputs that obey rules and aims |
| functional coverage | 功能覆蓋率 | a list of situations with counters |
| delta debugging | 差異除錯 | making a failing input small by trying |
| model checking | 模型檢查 | proving a rule by searching all reachable states |
| counterexample | 反例 | a way from the start to a bad state |
| invariant | 不變量 | a rule that holds in every reachable state |
| IC3 | IC3 演算法 | a method that finds invariants by itself |
| regression | 迴歸測試 | the repeated run of all tests |
| erratum | 勘誤 | a published error of a finished chip |

## References

1. Bob Bentley, "Validating the Intel Pentium 4 Microprocessor", *DAC 2001*, pp. 244–248. [doi:10.1145/378239.378473](https://doi.org/10.1145/378239.378473). Worth reading in full: 5 pages, and every number in Section 26.1 about this chip is from there. (The paper says that its 238 billion cycles are "2 minutes" at 1 GHz. It is almost four.)
2. Roope Kaivola and others, "Replacing Testing with Formal Verification in Intel Core i7 Processor Execution Engine Validation", *CAV 2009*, pp. 414–429. [doi:10.1007/978-3-642-02658-4_32](https://doi.org/10.1007/978-3-642-02658-4_32). Worth reading in full. The three errors are from the authors' slides.
3. Andreas Zeller and Ralf Hildebrandt, "Simplifying and Isolating Failure-Inducing Input", *IEEE Transactions on Software Engineering* 28(2), 2002, pp. 183–200. [doi:10.1109/32.988498](https://doi.org/10.1109/32.988498).
4. Aaron R. Bradley, "SAT-Based Model Checking without Unrolling", *VMCAI 2011*, pp. 70–87. [doi:10.1007/978-3-642-18275-4_7](https://doi.org/10.1007/978-3-642-18275-4_7).
5. Harry Foster, ["Part 8: The 2022 Wilson Research Group Functional Verification Study"](https://blogs.sw.siemens.com/verificationhorizons/2022/12/12/part-8-the-2022-wilson-research-group-functional-verification-study/), Siemens Verification Horizons, December 12, 2022. The ratio of engineers.
6. Siemens EDA and Wilson Research Group, [2024 IC/ASIC Functional Verification Trend Report](https://verificationacademy.com/topics/planning-measurement-and-analysis/wrg-industry-data-and-trends/2024-siemens-eda-and-wilson-research-group-ic-asic-functional-verification-trend-report/) by Harry Foster, 2025.
7. Siemens EDA and Wilson Research Group, [2026 Functional Verification Study](https://verificationacademy.com/topics/planning-measurement-and-analysis/2026-siemens-eda-and-wilson-research-group-functional-verification-study/), 2026.
