# Chapter 35. Branch prediction

About every fifth instruction of a normal program is a branch. A processor learns only many cycles later where it leads. Waiting would be terrible, so the processor guesses, and works on as if the guess were true. This chapter is about guessing well. It is a small science of its own, with yearly progress, its own championships, and a simple core: *the past of a program says a lot about its future.*

By the end of this chapter, you can:

- calculate what wrong guesses cost, and why wide processors suffer most;
- follow a two-bit counter, and explain why two bits are better than one;
- explain how history makes a branch predictable, and why more history is not always better;
- describe the predictors of today's processors, TAGE and the perceptron;
- say how a processor finds the *target* of a jump before it has read the jump;
- decide when a program is better without a branch.

You need Chapters 9, 16, 23, and 27.

## 35.1 The price of a wrong guess

### Lost cycles, lost instructions

In our pipeline with five stages, a branch was decided in EX, and a wrong guess cost 2 cycles (Section 23.4). Processors in phones and laptops have more stages, and instructions wait in queues before they are executed (Chapter 36). There, a wrong guess costs 10 to 20 cycles.

We measured it on a MacBook Pro with M3 Max. A loop goes through an array of random bits, and a branch depends on each bit. If the same 4,096 bits come again and again, the processor learns them by heart, and a step takes 0.97 ns. If they are really random, a step takes 2.98 ns. Half of the guesses are wrong then, so one wrong guess costs about 4 ns, or 16 cycles.

How bad is that? It depends on what the processor could have done in this time. Let it start 4 instructions per cycle, if nothing goes wrong. Its CPI is then 0.25. With *m* wrong guesses per 1,000 instructions, and *p* cycles for each,

$$\text{CPI} = 0.25 + \frac{m}{1000} \times p$$

For *m* = 20 and *p* = 16, that is 0.25 + 0.32 = 0.57. More than half of the time is lost! A processor with a single instruction per cycle would go from 1 to 1.32, a loss of a quarter. The faster the machine, the more a wrong guess hurts. Figure 35.1 compares the two.

<figure>
<img src="../figures/fig35-1.svg" width="680" alt="Cycles per instruction, to scale, with 20 wrong guesses per 1,000 instructions and 16 cycles for each. One instruction per cycle: 1 for the work and 0.32 for wrong guesses, so 24 percent of the time is lost. Four instructions per cycle: 0.25 for the work and the same 0.32 for wrong guesses, so 56 percent is lost.">
<figcaption><b>Figure 35.1</b> The same 20 wrong guesses per 1,000 instructions on a narrow and on a wide processor, to scale. The work shrinks, but the lost time does not.</figcaption>
</figure>

### Counting correctly

A predictor that is right in 95% of the cases sounds good. But there are two better ways to look at it.

**Wrong guesses per 1,000 instructions**, MPKI (*mispredictions per kilo-instruction*). If a fifth of the instructions are branches, 95% means 10 wrong guesses per 1,000 instructions. This number goes directly into the formula above. And it is fair: a program with few branches has few problems, however bad the guesses are.

**The way through the window.** A big processor today works on several hundred instructions at the same time. Say 500, so 100 branches. All instructions behind a wrong guess are useless. The chance that all 100 guesses are right is

| right guesses | all 100 right |
|---|---|
| 95% | $0.95^{100}$ = 0.6% |
| 99% | 37% |
| 99.5% | 61% |

So the step from 99% to 99.5% is not "half a percent". It halves the number of wrong guesses, and only then does the large window pay off. This is why companies still fight for the last tenth of a percent.

### Guessing without memory

The simplest guesses need no table. "Never taken" costs nothing: just fetch on. "Backward taken, forward not" uses the fact that loops jump backward (Section 23.4).

A better guess can come from the compiler, if it knows the program. With **profile-guided optimization**, one runs the program once with counters in it, and compiles it again with the results. The compiler then arranges the code so that the usual way has no taken branch. Large companies do this for their servers and browsers all the time. In C, one can also tell the compiler what one knows: `__builtin_expect` in GCC and Clang, `[[likely]]` in C++. This changes the arrangement of the code. Most processors get no hint from it. (Intel brought such a mark back in 2023, by reports, but it counts only for branches that the predictor does not know yet.)

### Our test programs

For the rest of the chapter, we use six small programs in RISC-V machine code, the same as in the lab. A simulator runs them and shows each branch to the predictors.

**Table 35.1** The programs.

| program | what it does | instructions | branches |
|---|---|---|---|
| sort | quicksort of 16,384 random numbers | 1.7 million | 25.4% |
| queens | 8 queens on a chessboard, by trying | 2.6 million | 34.1% |
| bytecode | an interpreter that counts primes | 5.5 million | 6.9% |
| parse | calculates expressions like `7*(31+2)-5` | 2.0 million | 11.9% |
| shrink | compresses a text | 2.6 million | 17.7% |
| life | Conway's Game of Life on 64 × 64 fields | 4.5 million | 23.2% |

They are small: `parse`, the largest, has 32 different branches. A browser or a database has hundreds of thousands. So our numbers show the *ideas*, but say little about the size of the tables that a real processor needs.

"Never taken" is right in 58.0% of the cases, and "backward taken" in 73.2%, if we take the average of the six programs.

### Check yourself

1. A processor starts 6 instructions per cycle, and a wrong guess costs 15 cycles. A program has 5 wrong guesses per 1,000 instructions. What is the CPI? Which share of the time is lost?
2. Predictor A is right in 96%, predictor B in 98%. A manager says: "Only 2% better." What do you answer?

<details><summary>Answers</summary>

1. 1/6 + 0.005 × 15 = 0.167 + 0.075 = 0.242. 31% of the time is lost.
2. B makes half as many mistakes. The time lost by wrong guesses is halved.

</details>

## 35.2 A counter for each branch

### One bit

Most branches like to repeat themselves. So let the processor remember for each branch what it did last, in a small table. The lower bits of the address of the branch (without the two lowest, which are always 0) choose the place. One bit is enough: 1 = taken.

Take a loop that runs 10 times, again and again. Its branch is taken 9 times, and then not. The one-bit predictor is wrong at the end of the loop. And it is wrong once more at the start of the next round, because it now believes "not taken". Two mistakes for one exception.

### Two bits

The remedy is a little inertia. In 1981, James Smith compared several simple strategies and found that a counter with 2 bits works better: 0, 1, 2, 3. A taken branch counts up, one that is not taken counts down, and the counter stops at its ends. From 2 on, the guess is "taken".

<figure>
<img src="../figures/fig35-2.svg" width="680" alt="Four states of a two-bit counter, 0 to 3. Taken moves one step to the right, not taken one step to the left. In 0 and 1 the guess is not taken, in 2 and 3 taken. At the ends, the counter stays.">
<figcaption><b>Figure 35.2</b> A two-bit counter. A single exception moves it from 3 to 2, and the guess stays the same.</figcaption>
</figure>

The loop from above, with the counter at 3:

| round | 1 to 9 | 10 | 1 | 2 |
|---|---|---|---|---|
| counter before | 3 | 3 | 2 | 3 |
| guess | taken | taken | taken | taken |
| truth | taken | **not** | taken | taken |

One mistake for one exception. In our programs, the wrong guesses fall from 51.3 to 32.5 per 1,000 instructions on average, with the same number of places. Three bits bring little more. They learn a real change more slowly. Figure 35.3 shows both predictors at the loop.

<figure>
<img src="../figures/fig35-3.svg" width="680" alt="Two passes of a loop with 10 rounds. The branch is taken 9 times and then not. The one-bit predictor repeats the last result: it is wrong in the rounds 1 and 10 of each pass, 4 times in all. The two-bit counter stands at 2 in round 1 and at 3 afterward. It is wrong only in round 10, 2 times in all.">
<figcaption><b>Figure 35.3</b> The loop with 10 rounds, twice, for one bit and for two. The numbers are what the predictor remembers before each branch. A counter of 2 or 3 means the guess "taken".</figcaption>
</figure>

### Tables without tags

The table has no tags. If two branches have the same lower bits, they share a counter without knowing it. This is called **aliasing**. A cache could not live with this: a wrong value there is an error. Here, it is only a wrong *guess*, which will be corrected anyway. So the bits are better spent on more counters than on tags.

With 4,096 counters, 1 KiB in all, no two branches of our small programs collide. With 16 counters, `shrink` goes from 8.7 to 17.8 wrong guesses.

### The limit

A counter knows only which way a branch goes *most of the time*. A branch that alternates, taken, not, taken, not, is regular for us. But the counter goes back and forth between 1 and 2 or between 2 and 3, and is wrong half of the time, or always. In 1993, Scott McFarling showed the limit for the programs of the test suite SPEC'89: with tables of any size, simple counters stop at 93.5%.

### Check yourself

1. A counter stands at 1. The branch does: taken, taken, not, taken, not, not. What are the guesses, and how many are wrong?
2. For which start value is a two-bit counter *always* wrong for the sequence taken, not, taken, not, …?
3. Why does a table of counters need no valid bits?

<details><summary>Answers</summary>

1. Counter before each branch: 1, 2, 3, 2, 3, 2. Guesses: not, taken, taken, taken, taken, taken. Wrong at the 1st, 3rd, 5th, and 6th: 4.
2. For 1: the guess is "not", and it is taken → 2; the guess is "taken", and it is not → 1; and so on.
3. Any value is a legal guess. After the start, it is as good as a random one.

</details>

## 35.3 History

### What came before

Look at this code:

```c
if (x < 0) x = 0;          // branch 1
if (y < 0) y = 0;          // branch 2
if (x == y) count++;       // branch 3
```

If `x` and `y` were both negative, both are 0 now, and branch 3 is decided. No counter for branch 3 alone can know this. But the processor saw how branches 1 and 2 went. The past of *other* branches helps. Figure 35.4 shows the four cases.

<figure>
<img src="../figures/fig35-4.svg" width="680" alt="The three branches of the example. The results of branch 1, x below 0, and branch 2, y below 0, form a history with four cases. Yes, yes: x and y are both 0 now, so branch 3 is always equal. Yes, no: x is 0, and they are equal only if y is 0, too. No, yes: y is 0, equal only if x is 0. No, no: nothing is known.">
<figcaption><b>Figure 35.4</b> The two earlier results form four cases. After "yes, yes", branch 3 always goes the same way.</figcaption>
</figure>

So we keep a shift register with the last *h* results, 1 for taken and 0 for not. It is called the **global history**. And we give each combination of branch and history its own counter. If the same situation comes again, the counter knows what happened last time.

This also solves the loop with 10 rounds. After nine times "taken", the history is 111111111, and a counter for exactly this case learns: now comes the end. For this, the history must have at least 9 bits.

### One index from two

Branch address and history must together choose a place in the table. McFarling's proposal is still used: combine them with exclusive or, and use the result as the index. He called it **gshare**.

<figure>
<img src="../figures/fig35-5.svg" width="680" alt="gshare. The address of the branch and the history of the last branches, a shift register, are combined by exclusive or. The result chooses one counter of a table, and its upper bit is the guess.">
<figcaption><b>Figure 35.5</b> gshare with 8 bits. The same branch uses different counters after different histories.</figcaption>
</figure>

Exclusive or spreads the combinations over the whole table. The alternative is to put some bits of the one next to some bits of the other, but then each has only half of the bits.

### How much history?

<figure>
<img src="../figures/fig35-6.svg" width="680" alt="Wrong guesses per 1,000 instructions of gshare with 4,096 counters against the number of history bits, for three programs. life falls from 58 to 3 at 10 bits. parse falls from 28 to 19 at 6 bits and rises again to 28 at 12. sort rises slowly from 62 to 66.">
<figcaption><b>Figure 35.6</b> gshare with 4,096 counters and different lengths of the history, for three of our programs.</figcaption>
</figure>

Three programs, three answers:

- `life` counts the 8 neighbors of each field, in two loops of 3 rounds each. With 10 bits of history, the predictor sees where in these loops it is. The wrong guesses fall from 58 to 3.
- `parse` gains with a few bits. Then it gets *worse*. Each additional bit doubles the number of situations, and each situation must be learned anew. A counter that has never been used knows nothing. Also, more and more combinations share a place.
- `sort` compares random numbers. The past says nothing about the next number. History only dilutes the little that a simple counter knows.

This is the central conflict of branch prediction. *Long history finds more patterns, and takes longer to learn.* Even a table of a million counters with 20 bits of history is worse on average than 4,096 counters with 8.

### Local history

There is another past: that of the *same* branch. For this, one table keeps the last results of each branch, and a second table has the counters, one for each pattern. Tse-Yu Yeh and Yale Patt proposed such **two-level** predictors in 1991. In our programs, a local history of 10 bits gives 24.0 wrong guesses on average, close to gshare's 22.7.

Their names for the family are still in textbooks. The first letter says whose history is used: G for a global one, P for one per branch. The last says the same for the counters: g for one common table, p for one per branch. GAg, PAg, PAp. gshare is a GAg whose index also contains the address.

A table of local histories has a practical disadvantage. A fast processor has the same branch several times in its pipeline, from several rounds of a loop. The history of the last rounds is not known yet, and it must be guessed and repaired for each branch separately. With a global history, there is only one register to repair (Section 35.5).

### Choosing between two

Some branches prefer a simple counter, others history. So take both, and add a third table with counters that say, for each branch, *which predictor* was right more often. McFarling's combination reached 98.1% on SPEC'89, while the best known one before had 97.1%. This is called a **tournament predictor**. The Alpha 21264 of 1998 used a variant, with a local and a global part. Its third table was indexed by the global history, so the choice for the same branch could change with the situation.

**Table 35.2** Wrong guesses per 1,000 instructions, and right guesses, on average over the six programs. Each table has 4,096 counters.

| predictor | sort | parse | life | average | right |
|---|---|---|---|---|---|
| never taken | 130.8 | 56.4 | 174.5 | 92.4 | 58.0% |
| backward taken | 76.0 | 57.8 | 129.1 | 54.3 | 73.2% |
| one bit | 74.2 | 40.5 | 112.9 | 51.3 | 76.4% |
| two bits | 61.8 | 28.0 | 57.9 | 32.5 | 84.9% |
| gshare, 8 bits of history | 63.9 | 19.9 | 5.9 | 22.7 | 89.7% |
| choice of the two above | 61.1 | 19.2 | 5.9 | 21.9 | 90.2% |

Our programs are harder to guess than those of SPEC'89: two-bit counters reach 84.9% here and 93.5% there. We chose them for their difficult branches.

### Check yourself

1. A predictor uses 6 bits of global history. Can it learn the end of a loop with 8 rounds and no branches inside?
2. Why does gshare not help `sort`, even with a table of a million counters?
3. A choice table says "use gshare" for a branch. Should the simple counter of this branch still be trained?

<details><summary>Answers</summary>

1. No. After 6 and after 7 rounds, the history is the same: 111111.
2. The comparisons depend on random data. No earlier result has any connection with the next.
3. Yes. Otherwise it knows nothing when it is needed, and the choice could never change back for a good reason.

</details>

## 35.4 Long histories

### Many tables with tags

Which length of history is right? It is different for each branch, and even for each situation. The answer that has won, for now, is: *several lengths at once, and the longest one that has something to say decides.* It was described by André Seznec and Pierre Michaud in 2006 under the name **TAGE** (*tagged geometric history length*).

<figure>
<img src="../figures/fig35-7.svg" width="680" alt="TAGE. A table of plain counters without tags on the left, and four tables with tags, indexed by the address and by 5, 12, 27, and 60 bits of history. The table with the longest history whose tag fits gives the guess.">
<figcaption><b>Figure 35.7</b> TAGE. All tables are read at the same time. T1 and T3 know this situation. T3 has seen more history, so it decides.</figcaption>
</figure>

There is a base table of simple counters. Beside it stand several tables with different lengths of history, which grow like a geometric series, such as 5, 12, 27, 60. So a few tables cover both the near and the far past.

An entry contains a counter, a **tag** of about 10 bits, and a small counter for its usefulness. The tag is calculated from the address and the history. It says whether this entry was really made for this situation. Now the tags are worth their bits: without them, a table could not say "I do not know".

- **Guess.** Of all tables whose tag fits, the one with the longest history decides. If none fits, the base table does. One exception: a new entry has seen its situation only once. While its counter is still weak and its usefulness is 0, the next shorter one that fits decides.
- **Learn.** The counter with the longest fitting history is updated. If it and the next shorter one disagree, its usefulness changes: up if it was right, down if it was wrong.
- **Grow.** After a *wrong* guess, an entry is made in a table with a *longer* history, in a place whose usefulness is 0. Its counter starts weak, on the side of what really happened. If there is no such place, the places in question lose some usefulness. From time to time, all usefulness counters are halved, so that old entries do not stay forever.

Our small TAGE is simplified. The best versions add a detector for loops and a "statistical corrector", which is a perceptron. The winner of the championship of 2016, TAGE-SC-L with 64 KiB, had 4.0 wrong guesses per 1,000 instructions on the programs of the contest. The next contest was in 2025. It allowed 192 KiB, and started from that same predictor.

The third rule is the clever one. Easy branches never leave the base table. Only a branch that is guessed wrong gets more history, step by step, as much as it needs. So long histories cost space only where they help.

A history of 100 bits cannot be an index. It is **folded**: cut into pieces of the length of the index, which are combined by exclusive or. With each new branch, the folded value can be updated with two or three gates, so there is no delay.

### Weights

A different idea came from Daniel Jiménez and Calvin Lin in 2001: the **perceptron**, the simplest neural network. For each branch, there is a row of small signed numbers, the *weights*, one for each bit of history, and one extra. To guess, add up all weights, each with a plus if its history bit was "taken", and with a minus otherwise:

$$y = w_0 + \sum_{i=1}^{h} \pm w_i$$

If *y* ≥ 0, the guess is "taken". To learn, each weight moves one step toward what would have been right. This happens only after a wrong guess, or if |*y*| was small, so the guess was uncertain. Figure 35.8 shows one guess.

<figure>
<img src="../figures/fig35-8.svg" width="680" alt="A perceptron with six bits of history. History: taken, not, taken, taken, not, taken. Weights: 5, -3, 0, 2, 4, -1, and the extra weight 1. A weight counts with a plus after taken and with a minus after not: 5, 3, 0, 2, -4, -1. With the extra 1, the sum is 6. It is not negative, so the guess is taken.">
<figcaption><b>Figure 35.8</b> An example with six bits of history. The weights 5 and 4 say much, the weight 0 says that this old branch does not matter.</figcaption>
</figure>

A large weight means: this old branch has much to do with mine, or with a negative sign, the opposite of it. The cost grows with *h*, not with $2^h$ as for a table of counters. So long histories are cheap. The price is that only simple relations can be learned. "Taken if exactly one of two earlier branches was taken" is impossible, for a sum cannot express an exclusive or. (Relations that a sum can express are called *linearly separable*.) A table with counters has no problem with it.

**Table 35.3** The same average as in Table 35.2.

| predictor | size | average | right |
|---|---|---|---|
| gshare, 8 bits | 1 KiB | 22.7 | 89.7% |
| small TAGE with 4 tables | 4.5 KiB | 20.5 | 90.8% |
| perceptrons, 128 with 32 bits | 4.1 KiB | 20.2 | 90.8% |
| perceptrons, 512 with 60 bits | 30 KiB | 20.1 | 91.0% |

At the same size, both ideas are equally good here. Our programs have at most 32 branches, so more rows bring almost nothing. And all of them have trouble with the same branches. More about them in Section 35.6.

### In real processors

What do the companies use? They rarely say. But one can find out with experiments, in the same way as we found the size of the TLB: build a program whose branches collide only if the table has a certain shape.

- **Intel.** In 2023, Hosein Yavarzadeh and colleagues examined processors from Haswell to Alder Lake. They found a base table and three tables with tags, each with 4 ways. The history contains no "not taken" at all. It is a mixture of the addresses and targets of the last *taken* branches: 93 of them in Skylake, 194 in Alder Lake.
- **Apple.** A paper of 2024 found six tables with tags in the M1's fast core, for the last 6, 11, 18, 32, 57, and 100 taken branches. That is almost exactly a geometric series, each about 1.75 times the one before.
- **AMD** says, according to reports on its own presentations, that Zen 2 (2019) has a perceptron for the quick guess, and TAGE for a better one that comes some cycles later.
- **Samsung** published the history of its own cores in 2020. All were based on perceptrons.

On our Mac, we can see what such a machine can do:

<figure>
<img src="../figures/fig35-9.svg" width="680" alt="Two charts from an Apple M3 Max. Left: time per branch for a random pattern that repeats after n branches: 0.94 ns up to about 16,000, then rising to 2.6 at 262,000. Right: time of a binary search with a branch and with a select, against the number of elements. The select is faster up to about 65,000 elements and the branch from about 262,000 on.">
<figcaption><b>Figure 35.9</b> Two measurements on an Apple M3 Max. Left: a random pattern that repeats after <i>n</i> branches. Right: binary search (Section 35.6). The branches are written in assembly, so that the compiler cannot replace them.</figcaption>
</figure>

A random pattern of 16,000 bits, repeated, is guessed almost without mistakes. There is no rule in it. The tables simply store it: after a few dozen branches, the history is unique, and an entry says what comes next. Around 100,000, the memory is full.

This is a warning for everyone who measures programs. *A test with a small input that is run again and again shows a processor that knows the input by heart.* In real use, the data is new each time.

### Check yourself

1. In TAGE, T1 and T4 have fitting tags. T1's counter says "taken", T4's "not". What is the guess? It was wrong. What changes?
2. Why does a perceptron with 60 bits of history need 61 weights, while a table of counters would need $2^{60}$ places?
3. A colleague tests a sorting function with the same 1,000 random numbers, a million times. What is wrong with the result?

<details><summary>Answers</summary>

1. "Not", from T4. After the mistake, the counter of T4 moves toward "taken". Its usefulness goes down, as T1 would have been right. No new entry is made, because there is no table with a longer history.
2. The perceptron assumes that each old branch contributes on its own. It has one number for each. The table makes no assumption and must keep each combination separately.
3. The predictor learns the comparisons for these 1,000 numbers. With new numbers each time, the function is much slower.

</details>

## 35.5 Where does it lead?

### A target before the instruction

"Taken" is only half of the answer. To fetch on without a pause, the processor must know the next address *in the same cycle* in which it fetches the branch. It has not even decoded the instruction yet. It does not know that it *is* a branch!

The solution is a small cache, indexed with the address of the fetch: the **branch target buffer**, BTB. An entry says: at this address, there is a jump, of this kind, and last time it led to that address. This cache needs tags, or every addition could be mistaken for a jump. The BTB is asked for each fetch. If it has no entry, the processor fetches straight on.

For a branch or a `jal`, the target never changes. So once it is in the BTB, it is right. In our programs, 512 entries make at most 0.02% mistakes, and 16 entries up to 55%. Server programs with megabytes of code need many thousands of entries, and they still miss. If a jump is not in the BTB, some cycles are lost until the decoder sees it and calculates the target.

### Returns

A return is a jump whose target changes. `printf` is called from a hundred places, and "the same as last time" is a bad guess. In `sort`, it is wrong for 51.0% of the returns.

But calls and returns are nested. So the processor keeps a small **return address stack**, RAS. Each call pushes the address after itself, and each return pops one. A few entries are enough:

| returns guessed wrong | last target | stack of 2 | 4 | 8 | 16 |
|---|---|---|---|---|---|
| sort | 51.0% | 4.6% | 0.7% | 0.0% | 0.0% |
| parse | 38.2% | 32.5% | 17.4% | 4.9% | 0.0% |

If a program calls more deeply than the stack is, the oldest entries are lost. The guesses are wrong only after the program has come back that far. Figure 35.10 follows three calls.

<figure>
<img src="../figures/fig35-10.svg" width="680" alt="A return stack with two places while main calls f, f calls g, and g calls h. After the third call, the place in main is lost, because the stack is full. The returns to g and to f are guessed right. For the return to main, the stack is empty, and the guess is wrong.">
<figcaption><b>Figure 35.10</b> A stack with two places and three nested calls. The two youngest returns are guessed right. Only the last one finds nothing.</figcaption>
</figure>

How does the processor recognize a call? RISC-V has no instruction "call". There is only `jal` and `jalr` with a register for the return address. So the manual gives a rule. The registers x1 and x5 are **link registers**, and the use of them says what is meant:

**Table 35.4** The rules for `jalr`, from the RISC-V manual. For `jal`, only `rd` counts.

| `rd` is x1 or x5 | `rs1` is x1 or x5 | the same register | stack |
|---|---|---|---|
| no | no | | nothing |
| no | yes | | pop |
| yes | no | | push |
| yes | yes | no | pop, then push |
| yes | yes | yes | push |

Why two registers? In our first version of the simulator, we had forgotten x5, and even with 16 entries, 6.9% of the returns in `parse` were wrong. The reason was in the compiler's library. Its function for remainders calls the one for divisions, and keeps its own return address in x5 instead of on the stack in memory. So two calls pushed two addresses, but only one return popped. The other address stayed on the stack, and later returns got the wrong one. A return with `jr x5` is a return, too.

The rule is a hint. A program that breaks it still runs correctly, only slower.

### Indirect jumps

A `switch` statement, a call through a function pointer, or a virtual method in C++ jumps to an address from a register. In our interpreter, one such jump leads to one of nine places, 300,000 times. "The same as last time" is wrong in all but 12 cases, since in this program, an operation almost never follows itself.

Again, history helps. We take the last targets into the index:

| last targets used | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| wrong guesses | 100% | 18.3% | 4.9% | 5.1% |

Each target adds only 3 bits to the index here. Some of the nine places have the same 3 bits, so different pasts share an entry, and three targets are not better than two. With complete addresses, the numbers would be 17.1%, 3.9%, and 2.4%.

The interpreted program has loops, and after `LESS` and `JUMPIF` comes nearly always the same. Real processors use a version of TAGE with addresses in place of counters. Interpreters, such as that of Python, were long said to be slow because of such jumps. In 2015, Erven Rohou, Bharath Narasimha Swamy, and André Seznec measured it again and found that with newer Intel processors, this was no longer true.

### The front end runs ahead

Put together, BTB, direction predictor, and stack can walk through the program on their own, from jump to jump, without any instruction in hand. Modern processors let them run *ahead* of the fetch, and put the addresses into a queue. If the instruction cache misses, the next addresses in the queue can already be loaded. So good prediction also hides cache misses of the code. Figure 35.11 shows the circle.

<figure>
<img src="../figures/fig35-11.svg" width="680" alt="The front end finds the next address without an instruction. The fetch address goes to the branch target buffer, which knows the kind of the jump and its target, to the direction predictor, and to the return stack. The choice: no entry, straight on. A branch that is guessed taken, or jal: the target. A branch that is guessed not taken: straight on. A return: the top of the stack. The next address goes back to the start, and into a queue from which the instruction cache is asked.">
<figcaption><b>Figure 35.11</b> The front end walks from address to address. It needs no instruction for this, only the three tables. Indirect jumps need a table of their own and are left out here.</figcaption>
</figure>

But the predictor needs time as well. A large TAGE cannot answer within one cycle. So there is often a small fast predictor, whose guess is used at once. The large one answers one to three cycles later. If it disagrees, the few instructions in between are thrown away, which is much cheaper than a wrong guess.

### Learning and repairing

When should the tables learn? The truth is known only when the branch is executed, or safer, when it is finished for good. The counters can wait. The *history* cannot. The next branch comes in the next cycle and needs it. So the history is updated at once, with the *guess*. If the guess was wrong, everything behind it is thrown away, and the history must be set back. For this, each branch carries a copy of the history, or a position in a long ring of bits. The same must be done with the top of the return stack.

One thing is *not* set back. Instructions on the wrong path have already loaded data into the cache. The registers forget it, but the cache does not. For decades, that was seen as harmless. Chapter 38 tells what happened then.

### Check yourself

1. A function is called from two places in a loop, alternately. How often is "the same target as last time" right for its return? And a return stack?
2. What does the stack do at `jalr x0, 0(x1)`, `jalr x1, 0(x6)`, and `jalr x0, 0(x6)`? What are these instructions?
3. Why does the BTB need tags, but the table of two-bit counters does not?

<details><summary>Answers</summary>

1. Never, and always.
2. Pop: a return. Push: a call through a pointer. Nothing: an indirect jump, such as a `switch`.
3. The counter is asked only for branches, and any value is a guess that costs little if it is wrong. The BTB is asked for *every* instruction. Without a tag, each addition with the same lower address bits would look like a jump.

</details>

## 35.6 Programs and prediction

### A few bad branches

Where do the remaining mistakes come from? With the large perceptron of Table 35.3, two of the 14 branches in `sort` cause 80% of them: the two comparisons with the middle element. In `shrink`, a single one causes 64%. With the other predictors, it is nearly the same.

This is typical. In 2019, Chit-Kwan Lin and Stephen Tarsa at Intel examined the integer programs of SPEC 2017 with one of the best known predictors, a TAGE with 8 KiB. In each piece of 30 million instructions, just 10 branches caused 55.3% of the wrong guesses, on average. Making the predictor eight times as large brought only 2.7% more instructions per cycle. A perfect one would have brought 18.5%, and more on wider processors. "Branch prediction is not a solved problem" is the title of their paper. For large programs with much code, they found a different picture: there, the many *rare* branches dominate, each of which is seen too seldom to be learned.

Why are these branches so hard? Because they depend on *data*, not on the way through the program. The predictor sees only the way.

### Select instead of branch

If a branch is a coin toss, do not toss it. Section 16.4 had a loop without a branch in it, and Section 9.2 the instructions for this: `csel` on Arm, `czero.eqz` and `czero.nez` in the RISC-V extension Zicond. The processor calculates both sides and takes one. Control becomes data.

When is this worth it? Let the version without a branch cost *e* cycles more than a branch that was guessed right. A wrong guess costs *p* cycles. Then the select wins if the share of wrong guesses is above

$$\frac{e}{p}$$

With *e* = 1 and *p* = 16, that is about 6%. So for a branch that is right in 99%, the select is worse, and at a coin toss, it is much better.

### The surprise of the binary search

But there is one more effect. Compare two binary searches for random keys, one with a branch, the other with `csel`. (Figure 35.9, right.) Each comparison is a coin toss, so the select should always win:

| elements | with branch | with select |
|---|---|---|
| 1,024 | 33 ns | 19 ns |
| 262,144 | 96 ns | 96 ns |
| 67 million | 502 ns | 666 ns |

In small arrays, it does, clearly. In large ones, it *loses*. Why?

With `csel`, the address of the next element depends on the result of the comparison, which depends on the element just loaded. So each load must wait for the one before. If each takes 100 ns from main memory, there is nothing to be done. The effect begins earlier: 262,144 elements are 1 MiB, which fits into the second cache but not into the first (128 KiB), and both versions are already equal.

With the branch, the processor *guesses* which half comes next, and starts to load from there at once. Half of the guesses are right, and then a part of the waiting is saved. The wrong ones cost 4 ns each, which is little compared to a cache miss. Prediction is a kind of prefetching. Figure 35.12 shows it for five steps.

<figure>
<img src="../figures/fig35-12.svg" width="680" alt="Five steps of a binary search in main memory, 100 nanoseconds for each load. With a select, each load waits for the one before: 500 nanoseconds. With a branch, the next load starts from a guess. The guesses are right, wrong, right, wrong. After a right one, two loads run together. After a wrong one, the load starts again 4 nanoseconds after the truth is known. All is finished after 308 nanoseconds.">
<figcaption><b>Figure 35.12</b> Five steps of the search, calculated with 100 ns per load and 4 ns per wrong guess, if every second guess is right.</figcaption>
</figure>

With sorted keys, the guesses are nearly always right, and the branch is 4 times as fast in the largest array: 71 ns against 299.

So there is no rule "avoid branches". There are three questions: *How often is it guessed wrong? What does a wrong guess cost? And what could a right guess start earlier?* The answer often needs a measurement with real data. Compilers do not know the data, and choose by simple rules. In Clang, `__builtin_unpredictable` tells it that a branch is a coin toss. For both compilers, a profile is the better way.

### Check yourself

1. A select costs 2 cycles more than a right guess, and a wrong guess 14 cycles. A branch is taken in 90% of the cases, at random. Which version is better?
2. A hash table returns "not found" for 1% of the requests. Should this branch be replaced by a select?
3. In the search with a branch, half of the guesses are wrong. Why does a guess still help with large arrays?

<details><summary>Answers</summary>

1. The predictor will always say "taken" and be wrong in 10%. The limit is 2/14 = 14%. The branch is better, slightly.
2. No. It is guessed right in 99%. And the branch lets the processor go on with the following work before the memory has answered.
3. A right guess starts the next load about 100 ns earlier. A wrong one costs only a few ns.

</details>

## Summary

- A wrong guess costs 10 to 20 cycles. The wider the processor, the more instructions are lost with them. The right measure is wrong guesses per 1,000 instructions.
- A two-bit counter per branch forgives a single exception. A table of them needs no tags, for a wrong guess is not an error.
- Global history makes a branch predictable if it depends on earlier ones. Long histories find more and learn more slowly.
- TAGE uses several lengths at once, with tags, and gives more history only to branches that need it. A perceptron adds up weights.
- The BTB knows the target before the instruction is decoded. Returns have a stack, and indirect jumps need the history of targets.
- The history is updated with guesses and repaired after mistakes. The caches are not repaired.
- A few branches that depend on data cause most mistakes. A select removes them, but also the prefetching that comes with a guess.

This chapter leaves out delayed branches (Section 23.4), and predictors for *values* and addresses, which some processors have.

## Lab 35. A championship of predictors

The files are in [lab-35.zip](https://leorium.com/arch/downloads/lab-35.zip). The simulator from Lab 22 runs the six programs, and your predictors see each branch. `bp.h` describes all functions. `sh run.sh` runs 18 tests.

1. **Predictions.** Answer the six questions in `predict.h` first.
2. **Counters.** Write `two_predict` and `two_update`. The tests know the exact number of wrong guesses for each program.
3. **History.** Write gshare, and then the choice between both.
4. **Targets.** Write the rules of Table 35.4, the return stack, and the predictor for indirect jumps.
5. **Numbers.** Write `cpi` and `break_even`.
6. **Your own predictor.** You have 8,192 bytes. Reach at most 21 wrong guesses per 1,000 instructions on average. This is how the real championships work, only with more programs and more bytes. How low can you get?

<details><summary>Hints</summary>

- Part 2: a counter stops at 0 and at 3.
- Part 3: in `update`, the place in the table must be calculated with the *old* history, the one that `predict` used.
- Part 3: in `choice_update`, find out what both would have said *before* you train them.
- Part 4: a full stack forgets its oldest entry, not the newest. A ring does this by itself.
- Part 6: both a perceptron and a small TAGE reach the goal. The perceptron needs fewer lines. Its weights should fit in a signed byte, and should not overflow. A good limit for "uncertain" is $1.93h + 14$ for *h* bits of history, as the authors found by experiment.

</details>

## Quiz 35

Allow 45 minutes, on paper, without a computer. Questions 9 to 12 are of the kind that a graduate course asks.

1. A loop runs 5 times and is entered 100 times. How many wrong guesses do a one-bit and a two-bit predictor make for its branch, apart from the very first rounds?
2. 15% of the instructions are branches, and 98% are guessed right. How many wrong guesses per 1,000 instructions? What is the CPI, if it is 0.2 otherwise, and a wrong guess costs 18 cycles?
3. What is aliasing in a table of counters? Why is it acceptable?
4. gshare has 10 bits of index. The branch is at address 0x1048, and the history is 0000001111. Which place is used?
5. Why does a longer history sometimes give worse results? Name two reasons.
6. In TAGE, when is a new entry made, and in which table?
7. What are the three parts of a front end that find the next address for branches, returns, and indirect jumps?
8. A branch is taken in 70% of the cases, at random. A wrong guess costs 15 cycles, and a select 3 more than a right guess. Which version is better?
9. Give a sequence of code with three branches in which the third is perfectly predictable with global history, but not with a local one, and not with a perceptron that uses the same global history. Explain.
10. A processor has a window of 400 instructions, and every fifth is a branch. (a) With 97% right guesses, how many instructions lie on average between two wrong guesses? (b) A colleague proposes a window of 800. What do you answer? (c) What must the share of right guesses be so that on average, 800 instructions lie between two mistakes?
11. A team replaces a branch in the inner loop of a database by a select. In the test, with a table of 10,000 rows, the query becomes 30% faster. With the customer's table of 100 million rows, it becomes 20% slower. Give an explanation, and an experiment that would confirm it.
12. A cloud runs programs of different customers on the same core, one after the other. The tables of the predictor are kept. (a) Name an advantage for speed. (b) Customer B can find out something about the branches of customer A. How? (c) Compare three remedies: clearing the tables at each switch, adding the number of the customer to the tags, dividing the tables. What does each cost?

<details><summary>Answers</summary>

1. One bit: 2 per entry, 200. Two bits: 1 per entry, 100.
2. 150 × 0.02 = 3. CPI = 0.2 + 0.003 × 18 = 0.254.
3. Two branches (or situations) use the same counter. It leads only to wrong guesses, which are corrected anyway, not to wrong results.
4. 0x1048 / 4 = 0x412, in binary 10000010010. The lower 10 bits are 0000010010. Exclusive or with 0000001111: 0000011101 = 29.
5. More situations must be learned, each from the start. And they need more places, so more of them collide.
6. After a wrong guess, in a table with a longer history than the one that decided, at a place that is not useful.
7. The branch target buffer (with the direction predictor), the return address stack, and an indirect predictor with history.
8. The branch is wrong in 30% and costs 0.3 × 15 = 4.5 cycles on average. The select costs 3. The select is better. (The limit is 3/15 = 20%.)
9. `if (a) x = 1; if (b) y = 1; if (a != b) …` with random `a` and `b`. The third branch is the exclusive or of the first two. A table with global history has a counter for each of the four cases. The local history of branch 3 is random. A perceptron would need a sum with *w*₁ and *w*₂ that is positive exactly if the two signs differ. (+,−) and (−,+) must be positive, so their sum $2w_0$ > 0. (+,+) and (−,−) must be negative, so $2w_0$ < 0. This is a contradiction.
10. (a) One mistake in 1 / 0.03 = 33 branches, so 167 instructions. (b) Behind the first mistake, the window is filled with useless work. Even the 400 places are rarely full of useful instructions. The larger window helps only in stretches without hard branches, such as loops over arrays. First improve the predictor. (c) 160 branches between two mistakes: 1 − 1/160 = 99.4%.
11. With 10,000 rows, the data is in the cache. The wrong guesses were the largest cost, and they are gone. With 100 million rows, the loads miss. The branch had let the processor start later loads on a guess. The select ties them into a chain. Experiment: measure both versions for growing tables, and see when the select begins to lose. This should happen when the table no longer fits into the first cache, and clearly when it no longer fits into the last one. Or count the wrong guesses and the cache misses under way with the counters of the processor. Or add an explicit prefetch to the select version: if the explanation is right, it becomes faster with large tables.
12. (a) If the same programs come back, or share code such as the C library, the tables are already trained. (b) B runs branches that collide with those of A and measures the time of its own guesses. A counter that A has moved gives a different time. So B learns which way A's branch went, for example in a function with a secret key. In the other direction, B can train A's predictor (Chapter 38). (c) Clearing: simple and safe between customers, but after each switch, everything is learned anew. This is cheap if switches are rare. Numbers in the tags: nothing is lost at a switch, and entries of others do not fit. But it costs bits in each entry, the base table has no tags, and customers can still push each other's entries out, which can be measured. Dividing: a clean separation, but each gets only a part of the table all the time. With few customers this is acceptable, with many it is not.

</details>

If you missed question 1 or 3, read Section 35.2 again. For 2 and 10, read 35.1, for 4, 5, and 9, read 35.3 and 35.4, for 6, read 35.4, for 7 and 12, read 35.5, and for 8 and 11, read 35.6.

## Key terms

| term | 中文 | meaning |
|---|---|---|
| branch prediction | 分支預測 | guessing the direction and the target of a jump |
| misprediction penalty | 預測錯誤代價 | cycles lost by one wrong guess |
| MPKI | 每千指令預測錯誤數 | wrong guesses per 1,000 instructions |
| two-bit counter | 二位元飽和計數器 | counter from 0 to 3 that stops at its ends |
| aliasing | 別名干擾 | different branches use the same counter |
| global, local history | 全域、區域歷史 | last results of all branches; of the same branch |
| tournament predictor | 競賽式預測器 | chooses between two predictors for each branch |
| TAGE | 帶標籤幾何歷史長度預測器 | several tables with tags and growing lengths of history |
| perceptron | 感知器 | sum of weights whose sign is the guess |
| branch target buffer (BTB) | 分支目標緩衝區 | cache of jump targets, asked at each fetch |
| return address stack (RAS) | 返回位址堆疊 | stack in hardware for the targets of returns |
| indirect jump | 間接跳躍 | jump to an address in a register |
| profile-guided optimization (PGO) | 剖析導引最佳化 | compiling with counts from an earlier run |

## References

1. RISC-V International, *The RISC-V Instruction Set Manual, Volume I: Unprivileged Architecture*, version 20260120, 2026. Section 2.5.1, "Unconditional Jumps", pp. 30–31. The rules for the return stack.
2. Scott McFarling, ["Combining Branch Predictors"](https://www.ece.lsu.edu/tca/mcf.pdf), Technical Note TN-36, DEC Western Research Laboratory, 1993. Worth reading in full. It explains simple counters, local and global history, gshare, and the choice, one after the other, with a curve for each. The programs (SPEC'89) are small by today's standards, and 10 million instructions of each were used.
3. Chit-Kwan Lin and Stephen J. Tarsa, "Branch Prediction Is Not A Solved Problem: Measurements, Opportunities, and Future Directions", *IISWC 2019*, pp. 228–238. [doi:10.1109/iiswc47752.2019.9042108](https://doi.org/10.1109/iiswc47752.2019.9042108). Worth reading in full. The numbers for instructions per cycle are from a simulator with a model like Intel's Skylake, not from a real chip.
4. R. E. Kessler, "The Alpha 21264 Microprocessor", *IEEE Micro* 19(2), 1999, pp. 24–36. [doi:10.1109/40.755465](https://doi.org/10.1109/40.755465).
5. James E. Smith, "A Study of Branch Prediction Strategies", *ISCA 1981*, pp. 135–148.
6. Tse-Yu Yeh and Yale N. Patt, "Two-Level Adaptive Training Branch Prediction", *MICRO 1991*, pp. 51–61. [doi:10.1145/123465.123475](https://doi.org/10.1145/123465.123475).
7. Daniel A. Jiménez and Calvin Lin, "Dynamic Branch Prediction with Perceptrons", *HPCA 2001*, pp. 197–206. [doi:10.1109/hpca.2001.903263](https://doi.org/10.1109/hpca.2001.903263).
8. André Seznec and Pierre Michaud, ["A Case for (Partially) TAgged GEometric History Length Branch Prediction"](https://jilp.org/vol8), *Journal of Instruction-Level Parallelism* 8, 2006.
9. Hosein Yavarzadeh, Mohammadkazem Taram, Shravan Narayan, Deian Stefan, and Dean Tullsen, "Half&Half: Demystifying Intel's Directional Branch Predictors for Fast, Secure Partitioned Execution", *IEEE Symposium on Security and Privacy 2023*, pp. 1220–1237. [doi:10.1109/sp46215.2023.10179415](https://doi.org/10.1109/sp46215.2023.10179415).
10. Jiajie Chen, Peng Qu, and Youhui Zhang, ["Dissecting Conditional Branch Predictors of Apple Firestorm and Qualcomm Oryon for Software Optimization and Architectural Analysis"](https://arxiv.org/abs/2411.13900), arXiv:2411.13900, 2024.
11. Erven Rohou, Bharath Narasimha Swamy, and André Seznec, "Branch Prediction and the Performance of Interpreters: Don't Trust Folklore", *CGO 2015*, pp. 103–114. [doi:10.1109/cgo.2015.7054191](https://doi.org/10.1109/cgo.2015.7054191).
12. Brian Grayson, Jeff Rupley, Gerald Zuraski, Eric Quinnell, Daniel A. Jiménez, Tarun Nakra, and others, "Evolution of the Samsung Exynos CPU Microarchitecture", *ISCA 2020*, pp. 40–51. [doi:10.1109/isca45697.2020.00015](https://doi.org/10.1109/isca45697.2020.00015).
13. John L. Hennessy and David A. Patterson, *Computer Architecture: A Quantitative Approach*, 6th ed., Morgan Kaufmann, 2019. Section 3.3, "Reducing Branch Costs With Advanced Branch Prediction", pp. 182–183: the three branches of Section 35.3 follow its example from the program eqntott.
14. David A. Patterson and John L. Hennessy, *Computer Organization and Design: The Hardware/Software Interface*, RISC-V Edition, 2nd ed., Morgan Kaufmann, 2021. Section 4.9, "Control Hazards", p. 330: the loop with nine taken branches and one that is not, and its two wrong predictions.
