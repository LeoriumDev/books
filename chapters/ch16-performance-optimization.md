# Chapter 16. Performance measurement and optimization

A program is too slow. The usual reaction is to open the file, find something that looks slow, and rewrite it. Usually that changes nothing, because the guess was wrong. Even experienced programmers guess badly, since the compiler and the processor do a lot of work that the source text does not show.

This chapter presents a better way: measure, find the place, form an idea about the cause, change one thing, and measure again. Four small loops serve as examples. Each is slow for a different reason, and the gains are between 3 times and 1000 times. In the lab you do the same with four others, and a test checks the result and the speed.

By the end of the chapter you should be able to:

- measure a loop so that the result can be trusted;
- find the place that takes the time with a profiler, and predict the possible gain;
- say which improvements the compiler makes itself, and what stops it;
- recognize long dependency chains and unpredictable branches, and remove them;
- report a speedup with enough detail that someone else can check it;
- decide whether a small difference is real or luck;
- read averages, medians, and high percentiles of a service, and say what they hide.

You need Chapters 1, 3, 5, 9, and 14. Times are from an Apple M3 Max with Clang 21 at `-O2`, unless stated otherwise. On your machine they will differ, but the reasons stay the same.

## 16.1 A method

1. **Decide what matters.** Which program, which input, which time? A program that is fast on small tests can be slow on real data.
2. **Measure** the program as it is, and check that its result is right.
3. **Find the place** that takes the time.
4. **Form an idea** about the reason, and predict what a change will bring.
5. **Change one thing.** Check that the result is the same, and measure again.
6. **Compare** with the prediction. If it was wrong, you have not understood the reason yet, even if the program became faster.

Two tools from Chapter 1 help with steps 3 and 4. Amdahl's law (Section 1.6) says how much a change can bring at most. And the performance equation (Section 1.5) says where to look: a loop is slow because it executes many instructions, or because each takes many cycles.

### Measurements you can trust

Section 1.9 gave the first rules: use the result, repeat, and report the median. For small loops, a few more are needed.

- **Repeat short work.** A clock has a limited precision, and calling it takes time too. If one call takes 100 nanoseconds, measure 10,000 calls together, and divide.
- **Do not count the first run.** It has to bring code and data into the caches, and the operating system may still be providing memory.
- **Change only one thing.** Same input, same compiler options, same machine, no other heavy programs.
- **Compare the spread.** If version A takes 10.1 to 10.6 ms and version B 10.3 to 10.9 ms, the ranges overlap, and a few runs show nothing. With more runs, a difference can still become clear. The test at the end of this section decides.
- **Use realistic data.** In Section 16.4, the same function takes eight times as long on another input.
- **Know your clock.** On our machine, the clock moves in steps of about 42 nanoseconds. A single call that takes 10 is measured as 0 or 42.

### Measuring nothing

This program calls a function that does 1000 multiplications and additions, once without using the result and once with:

```c
for (int k = 0; k < 1000; k++) work(k);
for (int k = 0; k < 1000; k++) { uint32_t y = work(k); __asm__ volatile("" : : "r"(y)); }
```

The first loop takes 0.00 cycles per step, the second 2.96. In the first, the compiler saw that nobody needs the result, and removed everything (Section 1.9). The strange line in the second is an assembly instruction with no text. It tells the compiler only that `y` is needed in a register here. So `y` must be computed, and the line itself costs nothing. Libraries for measuring call this `DoNotOptimize`. If your result looks too good, read the machine code.

### Differences that come from nowhere

In 2009, Todd Mytkowicz and others compared `-O3` with `-O2` very carefully. They found that the answer depended on things that should not matter: the order of the object files in the link command, and the size of the environment variables, which are stored above the stack and move it. Both change *addresses*. Then other branches share an entry in the tables of the processor, and other data collides in its caches. In 2013, Charlie Curtsinger and Emery Berger measured programs that became up to 57% slower only because the object files were linked in another order. They built a tool that moves code and data to random places again and again while the program runs, so that luck averages out. With it, `-O3` could no longer be distinguished from `-O2` over the whole collection of programs, although some single programs did become faster or slower.

This is worrying. You can repeat a measurement a hundred times with a tiny spread, and all hundred have the same good or bad luck, because the program is the same file. If a small difference matters, change the link order or add an unused function, build again, and see whether the difference remains.

### Luck or not?

Suppose version A took 20, 21, and 22 ms, and version B 17, 18, and 19 ms. Is B faster, or was it chance? A simple test needs no theory. If the versions were equal, the labels "A" and "B" would mean nothing, and any three of the six numbers could have been called A. There are 20 ways to choose three of six. For each one, calculate the difference of the two averages. A difference of 3 ms or more, in either direction, occurs in only 2 of the 20: in ours and in its mirror image. So the chance is 2/20 = 0.1. This is called a **permutation test**. Usually people want less than 0.05 before they believe it, so three runs are not enough here. With four runs each and the same clear separation, it would be 2/70 = 0.03. Figure 16.1 shows all 20 differences.

<figure>
<img src="../figures/fig16-1.svg" width="680" alt="Twenty points on an axis from minus 3 to plus 3 milliseconds, one for each way to call three of the six times A. Most lie near 0. Only one lies at plus 3, our measurement with A = 20, 21, 22, and only one at minus 3, its mirror image.">
<figcaption><b>Figure 16.1</b> The difference of the averages for all 20 ways to give the labels. Only two of them are as far from 0 as our measurement.</figcaption>
</figure>

The test is only fair if A and B had the same conditions. So do not run all of A first and then all of B, because the chip becomes warmer, and other programs come and go. Run them in turn, A, B, A, B, or in random order.

The test tells you whether a difference is more than noise between runs. It does not see the luck of the last section, which is the same in all runs. And "real" does not mean "important". With enough runs, a difference of 0.1% becomes certain.

### Check yourself

1. A function takes 30% of the running time. You make it 10 times as fast. How much faster is the program?
2. You measure 5, 5, 6, 5, and 19 ms. What could have caused the 19, and what do you report?

<details><summary>Answers</summary>

1. The new time is 0.7 + 0.3 / 10 = 0.73 of the old, so the speedup is 1 / 0.73 = 1.37.
2. Probably another program ran in between. Report the median, 5 ms, and the range.

</details>

## 16.2 Profiles

A **profiler** shows where a program spends its time. The common kind works by sampling. About a thousand times per second, it interrupts the program and writes down which function is running, and which functions called it. If 90% of the samples are in one function, the program spends about 90% of its time there.

On Linux the usual tool is `perf` (`perf record ./program`, then `perf report`). On macOS, `sample` comes with the system. Compile with `-O2 -g`: with optimization because you want to know about the real program, and with `-g` so that the profiler can name the lines.

Our example is a program that creates 4000 pages of text. It changes each to small letters, counts the words, and counts how often each letter occurs. It takes 1.4 seconds. Which of the jobs is slow? In one second of a longer run, the profiler `sample` took 729 samples:

**Table 16.1** The profile of the program.

| function | samples | share |
|---|---|---|
| `lower_slow`, with the functions it calls | 715 | 98% |
| of these, in `strlen` | 684 | 94% |
| everything else | 14 | 2% |

The function that takes the time is not even in our source file. `strlen` comes from the C library. The caller is what we must look at:

```c
void lower_slow(char *s) {
    for (size_t i = 0; i < strlen(s); i++)
        if (s[i] >= 'A' && s[i] <= 'Z') s[i] += 'a' - 'A';
}
```

`strlen` walks through the whole string to find the end. The loop calls it again for every character. For a string of *n* characters, that is about $n^2$ steps in place of *n*. The repair is to call it once, before the loop. The program then takes 0.06 seconds, 23 times as fast. (The loop alone, on a string of 16,384 characters, is even 1000 times as fast. The longer the string, the larger the gain.)

What did Amdahl's law promise? If 98% of the time disappeared completely, the program would be 1 / 0.02 = 50 times as fast. The repaired function still needs some time, so 23 is plausible.

### What a profile does not show

- **Waiting, or working?** `perf record` normally counts only time on the processor, so a program that waits for the disk or for a lock does not appear. `sample` on macOS does the opposite. It also counts threads that wait, so a program that only sleeps shows all its samples in the sleep function. Know which kind you have, and compare the elapsed time with the CPU time (Section 1.9).
- **The exact instruction.** The interrupt comes a little late, and a modern processor works on hundreds of instructions at once. The sample often points to an instruction after the slow one.
- **Many small costs.** At Google, Svilen Kanev and others looked at the profiles of more than 20,000 machines for three years. The hottest program used only 10% of the cycles. Inside one of the large programs, a search service, the hottest function had only 6% of that program's cycles, and it took 353 functions to reach 80%. But over 11 months, 22% to 27% of all cycles were in a few kinds of common work that no team saw as its own: packing and unpacking data for messages, compression, copying memory, allocating memory, and similar. They called it the "datacenter tax". In a single profile, each looks unimportant.

A **flame graph** helps with deep programs. It draws each function as a bar, as wide as its share of the samples, on top of the function that called it. The wide bars are the ones to look at. Figure 16.2 is the flame graph of our program.

<figure>
<img src="../figures/fig16-2.svg" width="680" alt="A flame graph. The lowest bar, main, is as wide as all 729 samples. On it lies lower_slow with 715 samples, and on that strlen with 684. Everything else is a thin strip of 14 samples. Below, the running time falls from 1.4 to 0.06 seconds when strlen is called only once.">
<figcaption><b>Figure 16.2</b> The profile of the program as a flame graph, and the running time before and after the repair. Each function lies on top of the one that called it.</figcaption>
</figure>

### The compiler's view

Why did the compiler not repair `lower_slow`? Compilers know `strlen`, and they often move such a call out of a loop. But this loop writes to the string. If it ever wrote a zero, the length would change. The programmer knows that this never happens. The compiler would have to prove it.

### Check yourself

1. After the repair, a new profile shows `lower_fast` with 45% of the samples. Has something gone wrong?
2. Why is a profile of a program compiled with `-O0` misleading?

<details><summary>Answers</summary>

1. No. The total is much smaller now, so every remaining part has a larger share.
2. Without optimization, all variables live in memory, and every call of a small function is really carried out, which can cost more than its work. The slow places can be different from those of the real program.

</details>

## 16.3 Work the compiler does

With `-O2`, the compiler already does much of what older books recommend to programmers. Here are three small functions, and what GCC 15 at `-O2` makes of them for RV32:

```c
static int square(int x) { return x * x; }
int fold(void) { return 60 * 60 * 24; }
int area(int w) { int unused = w * 7; return square(w + 1); }
void scale(int *a, int n, int k) {
    for (int i = 0; i < n; i++) a[i] = i * 12 + k * k;
}
```

```text
fold:
    lui   a0,0x15
    addi  a0,a0,384
    ret
area:
    addi  a0,a0,1
    mul   a0,a0,a0
    ret
scale:
    blez  a1,.L4
    mul   a2,a2,a2
    slli  a1,a1,0x2
    add   a1,a0,a1
.L6:
    sw    a2,0(a0)
    addi  a0,a0,4
    addi  a2,a2,12
    bne   a0,a1,.L6
.L4:
    ret

```

**Table 16.2** Improvements that you can leave to the compiler.

| name | what it does | in the example |
|---|---|---|
| constant folding | computes constants in advance | 86400 in `fold` |
| dead code elimination | removes results that are never used | `unused` in `area` |
| inlining | replaces a call with the body of the function | `square` in `area` |
| loop-invariant code motion | moves work out of a loop if it is the same each time | `k * k` in `scale` |
| strength reduction | replaces an expensive operation by a cheap one | `i * 12` became an addition of 12 |
| vectorization | handles several elements with one instruction (Chapter 39) | |

So write clear code. `x * 8` need not be `x << 3`, and a small function costs nothing if the compiler can see its body. The first step is to switch optimization on. The repaired `lower_fast` takes about 5 times as long with `-O0` as with `-O2`.

### Inlining

Inlining is the most important line in the table. It saves the call, but above all it lets the compiler see both functions at once, so that all other improvements can work. We counted the elements below a limit in an array, with the test in a small function. If the test is called through a pointer (Section 3.8), it takes 3.0 cycles per element. If the compiler can see and inline it, it takes 0.4, because it can then use instructions for several elements. This is why `qsort` with its comparison function is slower than a sort that is written for `int`.

The price is size. Each copy of the body takes room in the instruction cache, and large programs lose much time exactly there (Section 16.4). So a compiler inlines small functions, and those that are called from only one place. For the rest it must guess what is called often.

It need not guess if you tell it. **Profile-guided optimization** (PGO) builds the program twice. The first version counts how often each branch and each function is used, on typical input. The second is optimized with these counts. For server programs, Google reports gains of usually 10% to 15%. Since a special version for counting is inconvenient, the company takes the counts from ordinary samples of programs in service, and reaches about 85% of that gain. But there is no guarantee. In the same paper, one of the test programs, `libquantum`, became 10% *slower* with exactly counted profiles.

### Registers

A last job of the compiler is invisible in the source: it decides which values are in registers. A value is **live** from the moment it is computed until its last use. Two values that are live at the same time need different registers. Take

```c
x = a + b;  y = a - b;  z = x * y;  return z + a;
```

After the first statement, `a`, `b`, and `x` are live. After the second, `a`, `x`, and `y`, because `b` is not used again. After the third, only `a` and `z`. There are never more than three at once, so three registers are enough. With two, something would have to go to memory.

For a large function, the compiler draws a graph, with a point for each value and a line between two that are live together. Then it gives each point one of *k* colors, the registers, so that connected points differ. If the colors are not enough, some value must live on the stack. This is a **spill**: a store, and later a load. GCC works roughly like this. Clang uses another method: it takes the values in order of importance, and splits the life of a value into parts when no register is free. The limit is the same.

**Table 16.3** A product of two arrays with several sums at once, GCC for RV32.

| sums | instructions per element | stack accesses in one round of the loop |
|---|---|---|
| 4 | 4.75 | 0 |
| 8 | 4.38 | 0 |
| 16 | 4.19 | 0 |
| 24 | 4.54 | 7 |
| 32 | 4.75 | 21 |

More sums spread the cost of the loop over more elements, until the registers run out. That is why "unroll more" has an end.

### What stops the compiler

The compiler may only make changes that are right in *all* cases that the language allows. Three things often stop it.

**Pointers to the same place.** This function adds up an array:

```c
void add_up(const int *a, int n, int *total) {
    for (int i = 0; i < n; i++) *total += a[i];
}
```

```text
add_up:
    blez  a1,.L8
    lw    a5,0(a2)
    slli  a1,a1,0x2
    add   a1,a0,a1
.L10:
    lw    a4,0(a0)
    addi  a0,a0,4
    add   a5,a5,a4
    sw    a5,0(a2)
    bne   a0,a1,.L10
.L8:
    ret

```

The sum is in `a5`, but the loop stores it in every round. The compiler has to, because `total` could point into the array. Then the store would change an element that is read later. When two pointers can lead to the same object, this is called **aliasing**. The repair is a local variable: add up in `int t`, and store once at the end. A second way is the keyword `restrict` in `int *restrict total`. With it, the programmer promises that, while the function runs, this `int` is accessed only through `total`. Figure 16.3 shows a case in which the two versions give different results.

<figure>
<img src="../figures/fig16-3.svg" width="680" alt="The array 1, 2, 3, where total points to the last element. Left, the store in every round changes this element to 4, 6, and 12, because the last round adds the changed element to itself. Right, a local variable goes from 3 to 4, 6, and 9, and one store at the end writes 9.">
<figcaption><b>Figure 16.3</b> <code>add_up</code> for the array 1, 2, 3 when <code>total</code> points to its last element. In the third round, the left version adds the changed element to itself.</figcaption>
</figure>

**Calls to unknown functions.** If the function is in another file, the compiler sees only its declaration (Section 14.1). It must assume that the call changes global variables or prints something. So it cannot move, merge, or remove it.

**Floating point.** For integers, the compiler may add in any order. For `float`, the result depends on the order (Section 5.6), so it has to keep yours.

### Check yourself

1. In `scale`, why is `k * k` computed only once, although it is written inside the loop?
2. Would `const int *a` in `add_up` allow the compiler to keep the store out of the loop?

<details><summary>Answers</summary>

1. `k` does not change in the loop, and a multiplication has no side effects: it changes nothing except its result. So the compiler can move it in front of the loop.
2. No. It is already there. `const` says that the function does not write through `a`. It does not say that `*total` lies elsewhere.

</details>

## 16.4 Cycles lost to waiting

The remaining examples have few instructions per element, and there is little to remove. They are slow because the processor waits.

Where does it wait? Ahmad Yasin of Intel proposed in 2014 to answer this from the top down. A processor that can start, say, eight instructions per cycle has eight places in each cycle. Each place belongs to one of four groups:

- **retiring**: an instruction that did useful work;
- **bad speculation**: work that was thrown away after a wrong guess;
- **front-end bound**: empty, because the next instructions had not arrived;
- **back-end bound**: empty, because the instructions had to wait for data or for a free unit.

The largest group says where to look next, and each group is then divided further. On Linux with a suitable processor, `perf stat --topdown` prints the four numbers. The study at Google used the same method. Its server programs lost more places at the front end than ordinary test programs did, 15% to 30%, because their code is so large. Still, the largest loss in most of them was at the back end.

**Table 16.4** Our loops, per element. Medians of 15 runs.

| loop | instructions | cycles | ns |
|---|---|---|---|
| `sum1` | 2.0 | 2.7 | 0.73 |
| `sum4` | 1.8 | 0.7 | 0.18 |
| `sum16` | 0.6 | 0.17 | 0.045 |
| `filter_branch, random` | 4.6 | 8.4 | 2.29 |
| `filter_branch, sorted` | 4.6 | 1.0 | 0.27 |
| `filter_flat, random` | 4.7 | 1.0 | 0.27 |
| `hist1, random` | 5.5 | 0.8 | 0.22 |
| `hist1, all the same` | 5.5 | 7.0 | 1.90 |
| `hist4, all the same` | 5.1 | 1.8 | 0.48 |

### Dependency chains

The first loop adds `float` numbers:

```c
float sum1(const float *a, int n) {
    float s = 0;
    for (int i = 0; i < n; i++) s += a[i];
    return s;
}
```

Two instructions per element, but 2.7 cycles. A modern processor starts several instructions per cycle, so why? Each addition needs the sum of the one before. An addition takes about three cycles on this processor, and the next one cannot begin earlier. This is a **dependency chain**. The processor could do more additions at the same time, but this program gives it nothing else to do.

So give it independent work. Four sums make four chains:

```c
float sum4(const float *a, int n) {
    float s0 = 0, s1 = 0, s2 = 0, s3 = 0;
    int i = 0;
    for (; i + 3 < n; i += 4) {
        s0 += a[i]; s1 += a[i + 1]; s2 += a[i + 2]; s3 += a[i + 3];
    }
    for (; i < n; i++) s0 += a[i];          /* the rest, if n is not a multiple of 4 */
    return (s0 + s1) + (s2 + s3);
}
```

<figure>
<img src="../figures/fig16-4.svg" width="640" alt="Time in cycles from left to right. In one chain, eight additions of three cycles follow each other and end after 24 cycles. In four chains, four additions run at the same time, then the next four, and all end after 6 cycles.">
<figcaption><b>Figure 16.4</b> Eight additions of 3 cycles each. In one chain, each waits for the one before. In four chains, four are on the way at the same time.</figcaption>
</figure>

It is four times as fast, with almost the same number of instructions. Writing out several rounds of a loop like this is called **unrolling**. With 16 sums, the compiler also uses instructions that add four numbers at once, and the loop is 16 times as fast as the first.

### Two lower bounds

You can calculate in advance how fast a loop can become. There are two limits, and the larger one counts:

- *The chain*: the time of one operation, divided by the number of independent chains. Here 3 / 4 = 0.75 cycles per element. We measured 0.7. That is a little *less* than the limit, so our 3 is too large. A chain of nothing but `float` additions takes 2.65 cycles for each on this processor, and 2.65 / 4 = 0.66 fits. If a measurement is below your lower bound, one of the numbers in the bound is wrong.
- *The units*: the number of operations, divided by how many of them can start per cycle. If the processor can start four additions per cycle, one element needs at least 1/4 = 0.25 cycles, however many chains there are.

So about 3 × 4 = 12 chains are useful, and more bring nothing. Below 0.25, only instructions that add several numbers at once can help. This is what happened with 16 sums: four chains, and each instruction adds four numbers. The chain limit is now 2.65 / 16 = 0.17, and that is what we measured. The units would allow 0.25 / 4 = 0.06. So here more chains still help: with 64 sums we measured 0.09. When a loop is close to the larger limit, first ask whether you can move that limit. If not, you are finished. Figure 16.5 shows both limits.

<figure>
<img src="../figures/fig16-5.svg" width="680" alt="Cycles per element against the number of sums, both axes logarithmic. The limit of the chain falls from 2.65 at 1 sum to 0.04 at 64. The limit of the units is flat: 0.25 with one number per instruction, 0.06 with four. The measured points 2.7, 0.68, and 0.17 lie on the chain limit. The point 0.09 for 64 sums lies above the flat limit.">
<figcaption><b>Figure 16.5</b> The two limits and the measured points. Both axes are logarithmic. The higher limit counts: at 64 sums, it is that of the units.</figcaption>
</figure>

The compiler did not do this alone because the order of the additions changes, and with it the rounding. For 100,000 numbers we got:

```text
sum1 44999.996
sum4 45000.000
in double 45000.001

```

Here the new result is even closer to the exact one. But it is different, and only you can decide whether that is allowed. For integers, the compiler makes this change itself.

### Unpredictable branches

The second loop copies all elements below a limit:

```c
int filter_branch(const int *a, int n, int limit, int *out) {
    int k = 0;
    for (int i = 0; i < n; i++)
        if (a[i] < limit) out[k++] = a[i];
    return k;
}
int filter_flat(const int *a, int n, int limit, int *out) {
    int k = 0;
    for (int i = 0; i < n; i++) {
        out[k] = a[i];                      /* store in any case */
        k += a[i] < limit;                  /* move on only if it counts */
    }
    return k;
}
```

At a branch, the processor does not wait for the comparison. It guesses the direction and continues. If the guess was wrong, it must throw the work away and start again (Chapter 35). In a sorted array, the guess is almost always right: first always yes, then always no. In a random one with a limit in the middle, half the guesses are wrong.

The measurement shows it: 1.0 cycles per element for sorted data, and 8.4 for random. The instructions are the same. The 7.4 extra cycles per element come from half a wrong guess each, so one wrong guess costs about 15 cycles.

`filter_flat` has no branch in the loop body. It stores every element, and moves the output position on only if the element counts. It takes 1.0 cycles with any data. If branches are predictable, there is nothing to gain. But be careful: it may write one element past the last one that counts, so `out` must have room for that. Figure 16.6 follows five elements.

<figure>
<img src="../figures/fig16-6.svg" width="680" alt="Five rounds of filter_flat with the limit 50 and the input 30, 80, 10, 90, 40. 30 goes to place 0, and k becomes 1. 80 goes to place 1, but k stays 1, so 10 overwrites it and k becomes 2. 90 goes to place 2, k stays 2, and 40 overwrites it. At the end, out holds 30, 10, 40, and k is 3.">
<figcaption><b>Figure 16.6</b> <code>filter_flat</code> with the limit 50. Filled: the element counts, and <code>k</code> moves on. Framed: it does not count, and the next store overwrites it.</figcaption>
</figure>

### Chains through memory

The last loop counts how often each byte occurs:

```c
void hist1(const uint8_t *b, int n, uint32_t h[256]) {
    for (int i = 0; i < n; i++) h[b[i]]++;
}
```

With random bytes it needs 0.8 cycles per element, and with equal ones 7. (In other runs of the program it was 5.2. How early the processor can pass on a stored value varies.) The branches are not the reason, because there is only the loop branch. But when all bytes are equal, every round loads the counter that the round before has just stored. That is a dependency chain through memory. The repair is the same as before: four independent tables, added up at the end. For equal bytes, `hist4` is four times as fast in this run, and up to seven times in others.

This is why realistic data matters. Someone who tests only with random bytes never sees the problem. Pictures with large areas of one color have exactly this property.

Waiting for memory itself, when data is not in the cache, is often the largest loss of all. Chapter 28 is about that.

### Check yourself

1. An addition takes 4 cycles, and the processor can start two per cycle. How many chains are needed so that no cycle is lost?
2. You have to count the elements below a limit, not copy them. How would you write the loop without a branch?

<details><summary>Answers</summary>

1. Eight. In the 4 cycles that one addition takes, 4 × 2 = 8 can be started, and all must be independent.
2. `count += a[i] < limit;` in each round. The comparison gives 0 or 1.

</details>

## 16.5 A report that can be checked

A sentence such as "I made it 10 times faster" is not worth much. A reader must be able to repeat the measurement and to believe the reason. A good report contains:

- the machine, the compiler and its version, and the options;
- the input, with its size and kind;
- the times before and after, with the number of runs and the spread;
- the check that both versions compute the same;
- the reason, supported by a second kind of number, such as instructions, cycles, or wrong predictions.

The last point separates an explanation from a lucky hit. For `filter_flat`, the sorted data was our evidence. If wrong predictions are the reason, then the slow version must be fast on sorted data, and it was.

And know when to stop. Every trick in this chapter makes the code longer and harder to change. Use it where the profile shows that it matters, leave the simple version in a comment or a test, and compare the two automatically.

Many processors have counters for such numbers. On Linux, `perf stat ./program` prints instructions, cycles, and wrong predictions. On RISC-V, programs can read the counters `cycle` and `instret` if the system allows it. They are the user-mode copies of `mcycle` (Section 12.2) and of a similar counter for instructions. On macOS, a program can ask the system for its instructions and cycles, which it keeps for every process. Our measurements in this chapter do that.

### Check yourself

1. A colleague reports: "With `-O3`, my loop is 8% faster than with `-O2`. I ran both once." What would you ask?
2. An optimized function gives the right result in all tests but one, where the input is empty. How could that happen in an unrolled loop?

<details><summary>Answers</summary>

1. How large is the spread of several runs of the same version? 8% may be less than that. Then: which machine, which input, and is the machine code different at all?
2. The unrolled part or the code for the rest assumes at least one element. Always test lengths 0, 1, and all values around the unrolling factor.

</details>

## 16.6 The speed of a service

So far, a program had one input and one time. A service answers millions of requests, and each has its own time, its **latency**. Now one number is not enough.

### Percentiles

The **99th percentile**, p99 for short, is the time that 99% of the requests do not exceed. Suppose 98 of 100 requests take 1 ms and two take 500 ms. The average is 11 ms, which no request ever took. The median is 1 ms, and p99 is 500 ms. The users who complain are in the last number.

One might think that 1% does not matter. But a page of a large service asks many machines at once and must wait for the slowest. If each of 100 machines is slow for 1% of its requests, then all of them are fast with a probability of only $0.99^{100} = 0.37$. So 63% of the *pages* are slow. Jeffrey Dean and Luiz Barroso of Google described this in 2013. One of their remedies is simple. If an answer has not come after the time that 95% of the requests need, send the same request to a second machine, and use whichever comes first. This costs only about 5% more requests. It is allowed only if doing the work twice does no harm: reading is fine, paying is not.

### A test that flatters

Many programs that test a service work like this: send a request, wait for the answer, note the time, send the next one. Suppose the service answers in 1 ms, but stops completely for 1 second in every 10. In 10 seconds, the tester sends 9,000 fast requests and *one* slow one. Its p99 is 1 ms. Everything seems fine.

Real users do not wait for each other. Suppose the service can work on many requests at the same time, and 1,000 arrive per second. Then 1,000 of them arrive during the pause, and each waits until its end, on average half a second. (We assume that all of them are answered at once after the pause. If the service must work through them one after another, it is worse.) So 10% of the requests are slow, and p99 is about 0.9 seconds. The tester stopped asking exactly when it became interesting. This error is called **coordinated omission**. A good tester sends at fixed times, and counts from the time at which it *should* have sent. Figure 16.7 compares the two.

<figure>
<img src="../figures/fig16-7.svg" width="680" alt="Waiting time against the moment of sending, over 10 seconds, with a pause of the service from second 4 to second 5. Above, the tester with one connection has one slow request of 1 second and 9,000 fast ones. Below, users send all the time. The 1,000 requests that arrive during the pause wait from 1 second down to 0, and p99 is 0.9 seconds.">
<figcaption><b>Figure 16.7</b> Ten seconds with a pause of one second. The tester has one request in the pause, and the users have 1,000.</figcaption>
</figure>

### Load

There is also a reason why nobody runs servers at 100%. Requests arrive at random, and sometimes two come together. The fuller the server, the longer the queue. The simplest model is the first formula of queueing theory. It assumes one server, requests that arrive completely at random, and working times that vary in the same way (an exponential distribution). Then a server that is busy for a share *u* of the time has an average latency of the average working time divided by 1 - *u*. At 50% it is twice the working time, at 90% ten times, at 99% a hundred times. Now suppose that the server is 90% busy, and the code becomes 1.2 times as fast. Then *u* falls to 0.75, and the latency from 10 to 0.83 / 0.25 = 3.3 units. That is three times as fast. If every request needs the same work, the queue is only about half as long, but the shape is the same. Figure 16.8 shows the two curves.

<figure>
<img src="../figures/fig16-8.svg" width="680" alt="Average latency against the load. The old code follows 1 / (1 - u): 2 at 50 percent, 10 at 90 percent. The code that is 1.2 times as fast follows a lower curve. At the same number of requests, it falls from 10 to 3.3.">
<figcaption><b>Figure 16.8</b> Latency in the simplest model. Near the limit, a small gain in speed brings a large gain in latency: from 10 to 3.3 with the same requests.</figcaption>
</figure>

### What an improvement is worth

In a large company, small numbers become large. If a function takes 6% of all cycles on 100,000 machines, and you make it 1.2 times as fast, you save 6% × (1 - 1/1.2) = 1%, which is 1,000 machines. That pays for a whole team. The same work on a program that runs once a day is worth nothing. It works in the other direction, too. A change that makes everything 1% slower costs 1,000 machines, and nobody feels it. So such companies measure every version automatically and compare it with the one before, with the statistics of Section 16.1.

### Benchmarks

A benchmark is only as good as its similarity to your work. Three questions help. *Does it do what I do?* CoreMark, a common test for small processors, fits into a few kilobytes, so it says nothing about memory. *What was allowed?* Compiler options, unrolled code, and tuned libraries can change a result more than the processor does. SPEC therefore requires that all of them are published. *Who chose it?* A company shows the test that it wins. When a measure becomes a goal, people optimize for the measure: in 2024, SPEC marked more than 2,600 published results for Intel processors, because the compiler had used knowledge of one test program, `xalancbmk`, to make it faster.

### Check yourself

1. A request asks 20 machines, and each is slow for 1% of its requests. Which share of the requests is slow?
2. A report says: "average latency 5 ms, so our users are happy." What do you ask?

<details><summary>Answers</summary>

1. $1 - 0.99^{20} = 0.18$, so 18%.
2. What are p99 and the maximum? How many machines does one user action touch? Did the tester send at fixed times, and at which load?

</details>

## Summary

- Measure first. Find the place with a profiler, and use Amdahl's law to see what a change can bring.
- Repeat short work, leave out the first run, report the median and the spread, and use realistic data.
- Leave constant folding, inlining, strength reduction, and similar work to the compiler. Switch optimization on.
- Possible aliasing, calls to unknown functions, and the order of `float` operations stop the compiler.
- A loop with few instructions can still be slow: because of dependency chains, wrong predictions, or memory.
- Several independent chains, or code without branches, remove the waiting.
- Report enough that others can repeat the measurement, and give evidence for the reason.
- Even the link order can change a time. A permutation test says whether a difference between runs is luck.
- For a loop, the chain and the units give two lower bounds. If you are close to the larger one, stop.
- For a service, look at p99, send the test requests at fixed times, and keep the load below the limit.

This chapter leaves out simulators for students such as Ripes and Venus, and the theory of register allocation beyond the idea. It also leaves out choosing and stopping the hardware counters (`mhpmevent`, `mcountinhibit`), the level `-Ofast`, and compiler reports such as `-Rpass`. The manuals describe them, and they change nothing in the method.

## Lab 16: Four slow loops

**Goal.** Make four loops faster, and measure them properly. **Time:** about 160 minutes. **Files:** [lab-16.zip](https://leorium.com/arch/downloads/lab-16.zip). Unpack it, and open a terminal in its folder.

```bash
sh run.sh
```

The lab is compiled with `-O2` for your own computer. The tests compare your functions with the slow versions in `slow.c`, for correctness and for speed. At the start, 4 of 18 checks pass, because the slow loops are correct. Close other heavy programs before you run it.

**Part 1. Predictions (15 minutes).** Fill in `predict.h`.

**Part 2. A measuring function (25 minutes).** Write `median_time` in `lab.c`. It gets the clock as a parameter, a function pointer (Section 3.8). So the test can use a clock whose times it knows.

**Part 3. The loops (90 minutes).** For each of the four functions, first write down why it is slow. Then change it. *Hint for 3b:* the compiler can combine 8 or 16 separate sums best if they are in a small array. *Hint for 3c:* `&&` can create a branch, `&` between two comparisons does not.

**Part 4. Luck or not (30 minutes).** Write `chance`, the permutation test of Section 16.1, for two versions with *n* runs each. *Hint:* a number with 2*n* bits can say which of the 2*n* times are called A. Go through all of them, and use only those with exactly *n* bits set.

**Questions to answer afterward.** (a) Which of the four loops became faster because of fewer instructions, and which because of fewer cycles per instruction? (b) Change the test data of `add_votes` so that all 16 candidates are equally likely. What happens to the speedup, and why? (c) Is your `dot` allowed in a program that must give the same result on every machine, bit for bit? (d) How many runs of each version are needed at least so that the permutation test can give less than 0.01?

<details><summary>Solution and answers (open after trying)</summary>

```c
#define P1 200
#define P2 4000
#define P3 1000
#define P4 7000
#define P5 12

```

```c
static int up(const void *x, const void *y) {
    double a = *(const double *)x, b = *(const double *)y;
    return (a > b) - (a < b);
}

double median_time(double (*now)(void), void (*work)(void), int runs) {
    double t[99];
    work();
    for (int r = 0; r < runs; r++) {
        double begin = now();
        work();
        t[r] = now() - begin;
    }
    qsort(t, (size_t)runs, sizeof t[0], up);
    return t[runs / 2];
}
```

```c
void hide_digits(char *s) {
    for (; *s; s++)                              /* the end is found on the way */
        if (*s >= '0' && *s <= '9') *s = '#';
}

float dot(const float *a, const float *b, int n) {
    float s[8] = { 0 };
    int i = 0;
    for (; i + 7 < n; i += 8)
        for (int k = 0; k < 8; k++) s[k] += a[i + k] * b[i + k];
    for (; i < n; i++) s[0] += a[i] * b[i];
    return ((s[0] + s[1]) + (s[2] + s[3])) + ((s[4] + s[5]) + (s[6] + s[7]));
}

int keep_between(const int *a, int n, int low, int high, int *out) {
    int k = 0;
    for (int i = 0; i < n; i++) {
        out[k] = a[i];
        k += (a[i] >= low) & (a[i] < high);      /* & instead of &&: no branch */
    }
    return k;
}

void add_votes(const uint8_t *votes, int n, uint32_t count[16]) {
    uint32_t t[4][16] = { 0 };
    int i = 0;
    for (; i + 3 < n; i += 4) {
        t[0][votes[i]]++;     t[1][votes[i + 1]]++;
        t[2][votes[i + 2]]++; t[3][votes[i + 3]]++;
    }
    for (; i < n; i++) t[0][votes[i]]++;
    for (int k = 0; k < 16; k++) count[k] += t[0][k] + t[1][k] + t[2][k] + t[3][k];
}
```

```c
double chance(const double *a, const double *b, int n) {
    double t[16], all = 0, real = 0;
    for (int i = 0; i < n; i++) { t[i] = a[i]; t[n + i] = b[i]; }
    for (int i = 0; i < 2 * n; i++) all += t[i];
    for (int i = 0; i < n; i++) real += a[i];
    real = 2 * real - all;                       /* sum of A minus sum of B */
    if (real < 0) real = -real;
    int ways = 0, extreme = 0;
    for (uint32_t m = 0; m < 1u << 2 * n; m++) {
        int bits = 0; double sum = 0;
        for (int i = 0; i < 2 * n; i++) if (m >> i & 1) { bits++; sum += t[i]; }
        if (bits != n) continue;
        double d = 2 * sum - all;
        ways++;
        extreme += d >= real - 1e-9 || -d >= real - 1e-9;
    }
    return (double)extreme / ways;
}
```

(a) `hide_digits`: far fewer instructions. `keep_between` and `add_votes`: about the same instructions, but less waiting. `dot`: both, if the compiler uses instructions for several numbers at once. (b) It becomes smaller, because neighboring votes are rarely for the same candidate, so the slow version seldom waits. (c) Only if every machine runs the same order of additions, and none fuses the multiplication with the addition (Section 5.7). So `-ffp-contract=off` is needed, and `-ffast-math` is out. (d) Five. The smallest possible value is 2 divided by the number of ways to choose *n* of 2*n*. For 4 that is 2/70 = 0.029, for 5 it is 2/252 = 0.008.

</details>

## Quiz 16

Allow 60 minutes, on paper, without a computer. Questions 9 to 12 are of the kind that a graduate course asks.

1. A profile shows: `parse` 60%, `sort` 25%, everything else 15%. You can make `parse` 2 times as fast, or `sort` 10 times. Which is better? Give both speedups.

2. Version A was measured at 20, 21, 20, 22, 20 ms, and version B at 19, 25, 19, 19, 20 ms. Give the medians. Is B faster?

3. Which of these does the compiler do itself at `-O2`? (a) `n * 60 * 60` becomes `n * 3600`. (b) `x / 8` for an unsigned `x` becomes a shift. (c) A loop that searches a sorted array from the start becomes a binary search. (d) Two calls `f(x) + f(x)`, where `f` is in another file, become one.

4. Rewrite so that the compiler can keep the count in a register:

    ```c
    void count_zeros(const int *a, int n, int *count) {
        *count = 0;
        for (int i = 0; i < n; i++) if (a[i] == 0) (*count)++;
    }
    ```

5. A multiplication of `double` takes 4 cycles, and the processor can start one per cycle. How long does a product of 1000 numbers take with one chain, and with four? Ignore the few steps at the end.

6. A loop has a branch that is taken with a probability of 50%, at random. A wrong guess costs 12 cycles. The rest takes 3 cycles per round. The version without a branch takes 4 cycles per round. Compare. From which rate of wrong guesses on is the version without a branch better?

7. A student moves `strlen(s)` out of the loop in this function, and the program now fails. Why?

    ```c
    void cut(char *s) {
        for (size_t i = 0; i < strlen(s); i++)
            if (s[i] == '#') s[i] = 0;
    }
    ```

8. Name the likely reason for each: (a) many instructions, low CPI; (b) few instructions, high CPI, and it becomes fast when the data is sorted; (c) few instructions, high CPI, and it does not depend on the values, but on the size of the array.

9. A loop computes `s += a[i] * b[i]` for `float`. The processor has an instruction that multiplies and adds in one step. It takes 4 cycles, and four of them can start per cycle. Three loads can start per cycle. (a) Without instructions for several elements, what is the lower bound in cycles per element for 1 chain, and for very many chains? (b) How many chains are enough? (c) Someone measures 0.9 cycles with 8 chains. What do you conclude?

10. A student compares two versions of `malloc`. Version B is 3% faster, with 30 runs each. The spread is 0.2%, and the permutation test says 0.0001. A colleague builds the same two versions with the object files in another order, and B is 2% *slower*, with the same certainty. Explain how both can be right, and design a measurement that gives a useful answer.

11. A service needs 1 ms per request and stops for 2 seconds once a minute. Users send 500 requests per second, evenly. (a) A tester with one connection waits for each answer. Which p99 does it report? (b) What share of the users' requests is affected by the pause, and what is p99 for them? Assume that all waiting requests are answered at once after the pause. (c) Page views ask 10 such machines, whose pauses are independent. What share of the page views meets at least one pause?

12. Your team has time for one project. The company has 100,000 machines. (a) A function with 6% of all cycles could become 1.2 times as fast. (b) One program uses 10% of all cycles, and profile-guided optimization is expected to make it 1.1 times as fast. (c) A service with 2% of all cycles could be rewritten in another language and become twice as fast. Calculate the savings in machines. Then decide, and name what the numbers leave out.

<details><summary>Answers</summary>

1. `parse`: 0.30 + 0.25 + 0.15 = 0.70, so 1.43 times. `sort`: 0.60 + 0.025 + 0.15 = 0.775, so 1.29 times. `parse` is better.

2. 20 and 19 ms. The ranges overlap, and there are only a few runs of each. A permutation test would show that the difference can easily be luck. You need more runs before you claim it.

3. (a) and (b). For (c), the compiler does not know that the array is sorted, and it does not replace algorithms. For (d), `f` could have side effects.

4. Count in a local variable, `int k = 0;` … `if (a[i] == 0) k++;` …, and write `*count = k;` after the loop.

5. One chain: 1000 × 4 = 4000 cycles. Four chains: 1000 cycles.

6. With the branch: 3 + 0.5 × 12 = 9 cycles, against 4. They are equal at 3 + 12*p* = 4, so *p* = 1/12, about 8%.

7. The loop shortens the string on purpose. After the zero, `strlen` returns a smaller value, and the loop stops. With the old length, it continues behind the end of the new string and replaces further `#` there. Whether that matters depends on the program. That is exactly why the compiler does not make this change.

8. (a) Too much work: a poor algorithm, or something computed again and again. (b) Wrong branch predictions. (c) Waiting for memory, because the array does not fit into a cache.

9. (a) One chain: 4 cycles. With many chains, the units allow 1/4 cycle for the calculation, but two loads per element need 2/3 cycle. The larger limit counts: 0.67. (b) 4 / 0.67 = 6 chains. (c) The chain limit is 4/8 = 0.5, the loads give 0.67, so 0.9 is 35% above the limit. Something else costs time: perhaps the loop's other instructions, stores of spilled values, or data that is not in the nearest cache. Look at the machine code first.

10. Each comparison is certain about *these two files*. But a different link order moves the code to other addresses, and that changes the time by several percent, more than the difference between the versions. So the 30 runs were not 30 independent measurements of the idea "version B", but 30 of one lucky layout. Better: build each version with, say, 20 random link orders, run each a few times, and compare the 20 averages of A with the 20 of B. If the difference then disappears, the versions are equally fast for practical purposes. Also use several programs, because one program can be a special case.

11. (a) 1 ms. In a minute, it sends 58,000 fast requests and one slow one. (b) In the 2 seconds, 1,000 of the 30,000 requests of a minute arrive, 3.3%. They wait between 0 and 2 seconds, evenly. The slowest 1% of all requests are the 300 that arrived first in the pause, so p99 is the time of a request that arrived 0.6 seconds after its beginning: 1.4 seconds. (c) $1 - (1 - 0.033)^{10} = 0.29$, so 29%.

12. (a) 6% × (1 - 1/1.2) = 1.0%, 1,000 machines. (b) 10% × (1 - 1/1.1) = 0.9%, 910 machines. (c) 2% × 1/2 = 1%, 1,000 machines. The savings are almost equal, so the rest decides. PGO needs no change to the source, takes weeks and not years, and can be used for other programs afterward. The function in (a) is used by many programs, so the risk is high but the test is simple. A rewrite costs the most, introduces new errors, and stops all other work on the service. So (b) first, then (a). The numbers leave out the cost of the engineers, the risk, latency, and the fact that saved cycles only save money if machines are really switched off or not bought. The gains are also expectations. Try (b) first on a small share of the machines, with the old version running on similar machines at the same time, and compare the two groups.

If you missed question 1 or 2, reread Section 16.1. For 3, 4, and 7, reread 16.2 and 16.3; for 5, 6, 8, and 9, 16.4; for 10, 16.1; and for 11 and 12, 16.6.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| profiler | 效能分析工具 | strength reduction | 強度折減 |
| sample | 取樣 | aliasing | 別名 |
| inlining | 函式內嵌 | dependency chain | 相依鏈 |
| constant folding | 常數摺疊 | loop unrolling | 迴圈展開 |
| dead code elimination | 無用程式碼消除 | branch prediction | 分支預測 |
| loop-invariant code motion | 迴圈不變量外提 | spread | 離散程度 |
| permutation test | 排列檢定 | percentile | 百分位數 |
| profile-guided optimization | 剖析導引最佳化 | latency | 延遲 |
| spill | 溢出 | flame graph | 火焰圖 |

## References

1. Randal E. Bryant and David R. O'Hallaron, *Computer Systems: A Programmer's Perspective*, 3rd ed., Pearson, 2016. Chapter 5, "Optimizing Program Performance". The `strlen` example, aliasing, and several sums in more depth.
2. ISO/IEC 9899:2024, *Programming Languages: C* (C23), cited from the draft N3220. Clause 6.7.4.2, "Formal definition of restrict". The rules for `restrict`.
3. Todd Mytkowicz, Amer Diwan, Matthias Hauswirth, and Peter F. Sweeney, "Producing Wrong Data Without Doing Anything Obviously Wrong!", *ASPLOS 2009*, pp. 265–276. [doi:10.1145/1508244.1508275](https://doi.org/10.1145/1508244.1508275). Worth reading in full.
4. Charlie Curtsinger and Emery D. Berger, "STABILIZER: Statistically Sound Performance Evaluation", *ASPLOS 2013*, pp. 219–228. [doi:10.1145/2451116.2451141](https://doi.org/10.1145/2451116.2451141). Worth reading in full.
5. Svilen Kanev and others, "Profiling a Warehouse-Scale Computer", *ISCA 2015*, pp. 158–169. [doi:10.1145/2749469.2750392](https://doi.org/10.1145/2749469.2750392). It describes one company, with its own programs and Intel processors. Worth reading in full.
6. Jeffrey Dean and Luiz André Barroso, "The Tail at Scale", *Communications of the ACM* 56(2), 2013, pp. 74–80. [doi:10.1145/2408776.2408794](https://doi.org/10.1145/2408776.2408794). Worth reading in full.
7. Ahmad Yasin, "A Top-Down Method for Performance Analysis and Counters Architecture", *ISPASS 2014*, pp. 35–44. [doi:10.1109/ispass.2014.6844459](https://doi.org/10.1109/ispass.2014.6844459). The source of the four groups.
8. Dehao Chen, David Xinliang Li, and Tipp Moseley, "AutoFDO: Automatic Feedback-Directed Optimization for Warehouse-Scale Applications", *CGO 2016*, pp. 12–23. [doi:10.1145/2854038.2854044](https://doi.org/10.1145/2854038.2854044). The numbers on profile-guided optimization, by engineers of Google.
9. Standard Performance Evaluation Corporation, [notice on a published CPU2017 result](https://www.spec.org/cpu2017/results/res2022q2/cpu2017-20220520-31800.cfg). SPEC's own note on the marked results.
10. Tom's Hardware, ["Industry group invalidates 2,600 official Intel CPU benchmarks"](https://www.tomshardware.com/pc-components/cpus/spec-invalidates-2600-intel-cpu-benchmarks-says-companys-compiler-used-unfair-optimizations-that-boosted-performance), 2024. The marked results of 2024, as reported in the press.
