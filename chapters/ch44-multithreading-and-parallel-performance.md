# Chapter 44. Multithreading and parallel performance

A program with 12 threads runs on 12 cores. How many times faster is it? We measured several programs on the Mac, a MacBook Pro with M3 Max. (Each time in this chapter is the best of at least 24 runs, since other programs can only disturb.) One was 10.6 times faster with 12 threads. Another one was 3.2 times faster. A third one was 1.6 times faster with *two* threads, and the other ten cores brought nothing more.

All three were correct, and none of them had a lock in its loop. This chapter explains the three numbers: the laws of sharing work, the balance of the load, and the limit that the memory sets. Then we go in the other direction and put several threads into *one* core.

By the end of this chapter, you can:

- calculate and measure speedup, and find out from the measurements what limits it;
- share a loop among threads, so that all of them are finished at the same time;
- draw the roofline of a machine and place a program in it;
- explain what several threads in one core share, and how the core decides who may fetch;
- judge when unequal cores are better than equal ones;
- recognize a dishonest comparison of a parallel program.

You need Chapters 16, 36, 39, and 41.

## 44.1 Speedup

### Two questions

The **speedup** with *n* cores is the time with one core, divided by the time with *n*. The **efficiency** is the speedup divided by *n*: which part of the cores was really useful? 10.6 times as fast with 12 cores is an efficiency of 89%.

But what do we keep fixed while we add cores? There are two honest possibilities:

- **Strong scaling**: the *problem* stays the same. How much sooner is it finished?
- **Weak scaling**: the problem *per core* stays the same. How much more is done in the same time?

### A fixed problem

Amdahl's law (Section 1.6) answers the first question. If a part *s* of the time is serial, *n* cores bring

$$\text{speedup} = \frac{1}{s + \frac{1 - s}{n}}$$

With 5% serial work, 16 cores bring 9.1, and 1,024 cores bring 19.6. More than 1 / 0.05 = 20 is impossible.

### A growing problem

In 1988, John Gustafson reported speedups of over 1,000 with 1,024 processors, although his programs had serial parts of 0.4 to 0.8%. Amdahl's law permits at most 201 for 0.4%. Had he refuted it?

No, he had asked the other question. Nobody buys 1,000 processors to solve yesterday's small problem a bit sooner. One takes a finer grid or more data. The parallel part grows with the machine, and the serial part mostly does not. If *s* is the serial part of the time *on the large machine*, one core would need this many times as long, the **scaled speedup**:

```math
s + (1 - s)\,n
```

With 5%, 1,024 cores do 973 times as much. Both laws are true. The two *s* are just not the same number. Take 5 s of serial and 95 s of parallel work on 1,024 cores. One core would need 5 + 95 × 1,024 = 97,285 s for this, and only 0.005% of it is serial. Put 5 / 97,285 into Amdahl's law, and it gives 973, too.

Careful: what stays the same per core, the *work* or the *data*? If a weather grid gets twice as fine in all three directions, it has 8 times as many points. It usually needs time steps half as long, too, so the work is 16 times as large. With 8 times as many cores, the memory per core stays the same, but the forecast takes twice as long. Gustafson's law keeps the *time* fixed.

So first ask what the user wants. A robot must react in 10 ms: strong scaling. A weather service has until six o'clock, and wants the best forecast by then: weak scaling. Figure 44.1 shows both questions for a program with 5% serial work.

<figure>
<img src="../figures/fig44-1.svg" width="680" alt="One core needs 5 seconds for the serial part and 95 for the parallel part. Fixed problem: with 4 cores, the parallel part takes 23.75 seconds, together 28.75, so the speedup is 3.48. Growing problem: each of the 4 cores gets 95 seconds of work, still 100 seconds together. One core would need 385 seconds, so the scaled speedup is 3.85.">
<figcaption><b>Figure 44.1</b> The same program under both laws, with 5 s of serial work (colored) and 95 s of parallel work. While the serial part runs, three of the four cores wait.</figcaption>
</figure>

### The hidden serial part

You measure a speedup of 7.28 with 8 cores. Is this good? Solve Amdahl's law for *s*:

$$e = \frac{\frac{1}{\text{speedup}} - \frac{1}{n}}{1 - \frac{1}{n}}$$

Alan Karp and Horace Flatt proposed this number in 1990. It is the serial part that *would* explain the measurement. What matters is how it changes with *n*:

- *e* stays the same: this looks like a real serial part. More cores will help less and less.
- *e* grows with *n*: some cost grows with the threads, like waiting for a lock or a counter. Or something is full, like the memory, or one large piece of work sets the time.
- *e* falls with *n*: each thread loses a part of its own time, and this part shrinks with its share. A lower clock does this. Bad balance can do it, too. So a falling *e* does not mean that all is well. Look at the time of each thread.

An example from the next section. A loop with equal rows on the Mac gives *e* = 2.0%, 2.6%, 1.4%, and 1.2% for 2, 4, 8, and 12 threads. It does not grow, and it is small. So there is no large serial part and no growing cost. A likely reason for the rest is the clock: a single busy core may run faster than twelve busy ones, since all share one budget of power and heat.

### Work and span

A program need not consist of one serial and one parallel part. Think of its tasks as a graph: an arrow means "needs the result of". Two numbers describe it.

- The **work** *W* is the time of all tasks together. One core needs this long.
- The **span** *S* is the longest path through the graph. No number of cores can be faster than this.

So the time with *n* cores is at least *W*/*n*, and at least *S*. How close can one get? Suppose that no core is ever idle while some task is ready. Then the time is at most

$$\frac{W}{n} + S$$

The reason: in each moment, either all cores are busy, which can last only *W*/*n* in total. Or some core has nothing to do. Then every ready task is running, so the longest remaining path is getting shorter, which can last only *S*. So any sensible distribution needs at most twice the best possible time.

An example: 1,000 tasks of 1 ms, and then their results are added in a tree with 10 levels, also 1 ms per level. *W* is about 2 s, and *S* is 11 ms. With 12 cores, the time is between 167 and 178 ms. Only above *W*/*S* = 180 cores does the span become the limit. This ratio is called the **parallelism** of the program. Figure 44.2 shows a small case in full.

<figure>
<img src="../figures/fig44-2.svg" width="680" alt="Left, a graph: tasks 1 to 8 need nothing, 9 to 12 each need two of them, 13 and 14 need two of these, 15 needs both. The longest path has 4 tasks. Right, a plan for 3 cores: step 1: 1, 2, 3; step 2: 4, 5, 6; step 3: 7, 8, 9; step 4: 10, 11, 12; step 5: 13, 14; step 6: 15. It takes 6 steps.">
<figcaption><b>Figure 44.2</b> Tasks of equal length. Each lower task needs the two above it. Whenever a core is free, it takes the next ready task. Colored: one of the longest paths.</figcaption>
</figure>

### Check yourself

1. A program needs 100 s on one core, and 16 s on 8 cores. What are its speedup, efficiency, and hidden serial part?
2. A video service converts ten times as many films per day with ten times as many computers. Which kind of scaling is this? Which kind does somebody want who is waiting for *one* film?
3. Merge sort divides an array into halves, sorts both in parallel, and then merges them with *one* thread. With *N* numbers, the work is about *N* log₂ *N*. What is the span, and why does this version never scale well?

<details><summary>Answers</summary>

1. 6.25; 78%; (0.16 - 0.125) / 0.875 = 4%.
2. Weak scaling. The one who waits wants strong scaling.
3. The last merge alone needs *N* steps, the one before *N*/2 (both halves at the same time), and so on: about 2*N*. So the parallelism is (log₂ *N*)/2. For a million numbers, this is 10. For more, the merge itself must be parallel.

</details>

## 44.2 Balance

### The last one counts

A parallel loop is finished when its *last* thread is finished. So it is not enough to divide the number of rows evenly.

Many loops are triangles: for each row *i*, something is done with all *j* < *i*. Comparing all pairs is one example. With 2,400 rows and 4 threads, each gets 600 rows. That looks fair.

<figure>
<img src="../figures/fig44-3.svg" width="680" alt="A triangle of 2,400 rows, divided among 4 threads. In blocks of neighboring rows, the threads have 6, 19, 31, and 44 percent of the work. In turns, each has 25 percent.">
<figcaption><b>Figure 44.3</b> Work of each thread in a triangle. In blocks, the last thread has 44% of it, so the speedup is at most 1 / 0.44 = 2.3. In turns, all have the same.</figcaption>
</figure>

### Four ways to share

- **Blocks.** Each thread gets one piece of neighboring rows. No overhead, good for the caches. Bad if the rows cost different amounts.
- **Turns.** Row *i* goes to thread *i* mod *n*. Also free, and good if the cost changes slowly. But neighboring rows go to different threads. If the threads write into them, there is false sharing (Section 42.5).
- **A counter.** Whoever is free takes the next *chunk* of rows, with one atomic addition. This works for any costs. Each claim costs time, since the line with the counter travels from core to core.
- **Stealing.** Each thread has its own list of tasks. Only when it is empty, the thread takes a task from *another* one, chosen at random.

**Table 44.1** Milliseconds on the Mac (12 fast and 4 slow cores), and speedups in parentheses.

| | 1 | 4 | 12 | 16 threads |
|---|---|---|---|---|
| equal rows, blocks | 57.7 | 15.3 (3.8) | 5.4 (10.6) | 5.3 (10.9) |
| equal rows, counter, chunk 1 | 57.4 | 15.5 (3.7) | 5.4 (10.6) | 4.4 (13.0) |
| triangle, blocks | 57.4 | 25.8 (2.2) | 9.6 (6.0) | 7.6 (7.6) |
| triangle, turns | 57.3 | 15.4 (3.7) | 5.4 (10.6) | 5.2 (11.0) |
| triangle, counter, chunk 1 | 57.5 | 15.4 (3.7) | 5.4 (10.6) | 4.4 (13.0) |
| triangle, counter, chunk 400 | 57.6 | 23.2 (2.5) | 17.9 (3.2) | 17.6 (3.3) |

Look at the last line. The 2,400 rows make only six chunks, and the last one has 31% of the work. 0.306 × 57.6 = 17.6 ms. No number of cores can be faster than this one chunk. Figure 44.4 shows what the twelve threads do in the meantime.

<figure>
<img src="../figures/fig44-4.svg" width="680" alt="Twelve threads share the triangle of 2,400 rows. With chunks of 400 rows, six threads get one chunk each, of growing size, and six get nothing. The last chunk ends after 17.6 milliseconds. With chunks of 1 row, all threads are busy until 4.8 milliseconds.">
<figcaption><b>Figure 44.4</b> The triangle on 12 threads with a counter, calculated for claims that cost nothing. The real times are 17.9 and 5.4 ms.</figcaption>
</figure>

And look at the last column. With 16 threads, the four slow cores take part. In equal *blocks*, everybody waits for them, and they bring almost nothing. With the *counter*, the slow cores simply take fewer rows. On machines with unequal cores, fixed blocks are a mistake, even if all rows cost the same.

The hidden serial part would not have warned us. For the triangle in blocks, it is 51%, 27%, 14%, and 9% with 2, 4, 8, and 12 threads. It falls, although the balance is terrible.

### The size of a chunk

A chunk must be large enough that the claim does not matter, and small enough that the last one does not matter. A calculation: a claim costs 50 to 100 ns if many threads want the counter (Section 42.5). For at most 1% overhead, a chunk should take at least 10 µs. And the last chunk should be at most about 1% of the time of one thread.

In our triangle, a row takes 24 µs on average. So chunks of one row are fine. If each row took 20 ns, chunk 1 would be a disaster.

**OpenMP**, the usual tool for such loops in C, has all of this in one line (Section 41.6):

```c
#pragma omp parallel for schedule(dynamic, 8)
```

`static` means blocks, `static, 1` turns, and `dynamic, 8` a counter with chunks of 8. With `guided`, the chunks begin large and become smaller and smaller.

### Work stealing

If tasks create new tasks, as in a recursive sort, there is no list of rows that one could count. For this, **work stealing** was invented. A thread puts new tasks at one end of its own list, and takes them from the same end. So it works on what it has just touched, with warm caches and without any competition. A thief takes from the *other* end. There lie the oldest tasks, which are mostly the largest, so a theft is worth its price and happens rarely. In Figure 44.5, one theft takes more than half of the list.

<figure>
<img src="../figures/fig44-5.svg" width="680" alt="Thread A sorts 800 numbers. It has put away halves of 400, 200, and 100 numbers, and works on the last 100. The list holds 400, the oldest, then 200, then 100, the newest. A takes from the end with the newest task. Thread B, whose list is empty, takes the oldest one with 400 numbers from the other end.">
<figcaption><b>Figure 44.5</b> A sorts 800 numbers. Each time, it puts one half into its list and goes on with the other half. The width of a task is its number of numbers.</figcaption>
</figure>

Robert Blumofe and Charles Leiserson proved in 1999 that this comes close to the bound from Section 44.1: on average, the time is *W*/*n* plus a constant times *S*. The schedulers of Go, of Java's `ForkJoinPool`, and of Rust's `rayon` work in this way.

### Check yourself

1. Tasks with costs 5, 1, 1, 1, 1, 1, 9, 2, 2, three threads, chunk 1, claims are free. When is the last thread finished? How would you get a better result?
2. Why does work stealing take the *oldest* task of the victim?
3. A loop writes `sum[row]` for each row, with 8 bytes each. Which way of sharing is dangerous, and which chunk repairs it on a machine with 64-byte lines?

<details><summary>Answers</summary>

1. At 0, the threads take 5, 1, 1. At 1, the two free ones take 1 and 1, at 2 again: 1 and 9. At 3, one takes 2, at 5 two are free, and one takes 2. The task of 9 ends at 11. If the large tasks go first, 9 ends at 9, and the rest is finished by then (work 23, so at least 8). So sort by size, if the costs are known.
2. In a recursion, the oldest one is the largest: one theft brings work for a long time. Also, the owner works at the other end, so they rarely meet.
3. Turns, or a counter with chunk 1: eight neighboring sums share a line. A chunk of 8 rows, if the array begins at a line.

</details>

## 44.3 The roofline

### Two limits

Now to the third program from the introduction. It adds up an array of 200 MB per thread. With 1 thread, it reads 78 GB/s. With 2 threads, 122 GB/s, and with 12 threads, still 122. The work is perfectly balanced, and there is no serial part. The way from the cores to the memory is full. (Apple gives 400 GB/s for the memory of this chip, but its graphics processor shares it. Our twelve cores alone do not get more.)

So there are two limits: how fast the cores calculate, and how fast the data arrive. Which one counts depends on the program. In 2008, Samuel Williams, Andrew Waterman, and David Patterson put both into a single picture, the **roofline**. (Waterman and Patterson are two of the designers of RISC-V.)

The decisive number of a program is its **operational intensity** *I*: how many operations does it do for each byte that comes from memory or goes there? The highest speed is then

$$\min(\text{peak},\ \text{bandwidth} \times I)$$

### Counting

- **Sum of an array** of `double`: one addition for 8 bytes. *I* = 1/8.
- **Triad**, `a[i] = b[i] + s * c[i]`: two operations. 16 bytes are read and 8 written. *I* = 2/24 = 1/12. (If the cache first loads the line of `a`, there are 32 bytes, and *I* = 1/16.)
- **Sparse matrix times vector**: a matrix with mostly zeros stores for each other number its value (8 bytes) and its column (4 bytes). It does one multiplication and one addition with it. *I* = 2/12 = 1/6 or less.
- **Matrix times matrix** with blocks (Section 28.2): each number in the cache is used many times. *I* is 10 and more.

*I* is a property of the program *and* the cache. Blocking does not change the number of operations. It reduces the bytes, so it moves a program to the right.

### The Mac

We need not guess the roofline. A small program does *K* multiply-adds with each number of a large array, so *I* = 2*K*/8, and we choose *K*.

<figure>
<img src="../figures/fig44-6.svg" width="680" alt="The roofline of the Mac, with 1 thread and with 12 threads. Below about 5 operations per byte, the points of 12 threads lie on a rising line of 122.5 gigabytes per second. Above, they lie on a flat line of about 686 billion operations per second.">
<figcaption><b>Figure 44.6</b> The roofline of the Mac, measured. The lines are the formula, with the bandwidth and the peak from two separate measurements. The points are the program with <i>K</i> = 1 to 64. Both axes are logarithmic.</figcaption>
</figure>

**Table 44.2** Billions of operations per second.

| operations per byte | 1/4 | 1/2 | 1 | 2 | 4 | 8 | 16 |
|---|---|---|---|---|---|---|---|
| 1 thread | 19.6 | 38.1 | 56.7 | 59.2 | 59.0 | 55.2 | 58.4 |
| 12 threads, measured | 30.0 | 60.9 | 121 | 244 | 493 | 664 | 678 |
| 12 threads, formula | 30.6 | 61 | 123 | 245 | 490 | 686 | 686 |

The simple formula is right within 4%. (The slanted line is for loops that only *read*. The triad reaches 185 GB/s with 12 threads, since writes have their own way on this chip. And one thread that reads four places of the array side by side gets 98 GB/s instead of 78. A bandwidth always belongs to a kind of access.) It says at a glance what twelve threads are worth:

- With *I* = 1/4, twelve threads are 1.5 times as fast as one.
- With *I* = 16, they are 11.6 times as fast.

The corner is where both limits are equal: peak / bandwidth = 686 / 122.5 = 5.6 operations per byte. This number is the **machine balance**. A program to the left of it does not need more cores. It needs less traffic.

The peak follows from the core: 4 units, each with 2 numbers of 64 bits, and 2 operations per multiply-add give 16 operations per cycle. At about 3.6 GHz and 12 cores, that is 690 billion.

### Ceilings

Most programs lie *below* the roof. Then something else is missing. One can draw lower lines for this, the **ceilings**:

- without vectors: half of the peak on this Mac;
- without multiply-add: another half;
- one chain of additions instead of twenty: each multiply-add waits 4 cycles for the one before, so only 1/16 of the peak (Section 39.5);
- for the bandwidth: random accesses instead of a stream, or data in a memory that is farther away.

So the roofline tells what to repair first. Draw a line straight up from the *I* of the program. Only the ceilings that this line meets below the roof matter. Far to the left, these are only the ceilings of the memory: vectors bring nothing there. Far to the right, only those of the calculation. In the middle, both can matter. At *I* = 2, our memory allows 245 billion operations per second, but a loop without vectors and without multiply-add reaches at most 686 / 4 = 171. This is the case in Figure 44.7.

<figure>
<img src="../figures/fig44-7.svg" width="680" alt="The roofline of the Mac with 12 threads and three lower ceilings: without vectors 343 billion operations per second, without multiply-add as well 171, with one chain of additions 43. A program with 2 operations per byte could reach 245 by the memory, but the ceiling at 171 stops it.">
<figcaption><b>Figure 44.7</b> The roofline of the Mac with 12 threads, and three ceilings below it. A program with <i>I</i> = 2 hits the ceiling at 171 before it reaches the limit of the memory.</figcaption>
</figure>

### Two processors, two memories

A large server often has two processors, and each has its own memory. A core can read both, but the far one takes longer and has less bandwidth. This is called **NUMA**, *non-uniform memory access*. Linux normally puts a page into the memory of the core that writes it *first*. So if one thread fills the whole array at the start, all pages lie on one side. Then all threads wait for this one memory, and the other one has nothing to do.

The remedy: let each thread fill the part that it will use later, and keep the threads on their cores. This is a reason *for* fixed blocks, since a counter gives the rows to other threads each time. (Our Mac has only one memory, so we could not measure this.)

### Two cases

*Supercomputers.* The TOP500 list measures with LINPACK, which solves equations with a full matrix: high intensity. A second list, HPCG, uses a sparse matrix. In November 2025, the computer El Capitan reached 1,809 PFLOP/s in the first test and 17.4 in the second one (1 PFLOP/s is 10¹⁵ operations with floating-point numbers per second). That is 1%. Nothing is broken there. The two programs lie at different ends of the roofline.

*Language models.* To produce one word, a model must read all of its weights once, and does one multiplication and one addition with each. With one byte per weight, *I* = 2. A model with 70 billion weights moves 70 GB for each word. A processor with 1,000 GB/s of memory bandwidth can produce at most 14 words per second, no matter how much it can calculate. So such services answer many users in *one* pass: the weights are read once and used for 32 users, and *I* rises to 64. (Precisely, a model produces *tokens*, pieces of words. And some models use only a part of their weights for each token. Then only this part counts. The first reading of the question works on all of its words together, so it has a high intensity from the beginning.) And this is why the memory of such processors is as important as their speed.

### What the model leaves out

The roofline assumes that calculating and loading overlap perfectly, and that the memory delivers its full bandwidth. It knows nothing about latency: a linked list has a terrible speed at any intensity. It does not say anything about locks, balance, or several levels of caches. (One can draw one slanted line for each level.)

### Check yourself

1. A loop computes `y[i] = a * x[i] + y[i]` with `double`. How large is *I*? How fast can it be at most on the Mac with 12 threads? And with 2 threads?
2. The same Mac gets twice as many cores, but the same memory. Which programs gain?
3. A program with *I* = 1 reaches 60 billion operations per second with 12 threads. How much is possible? What do you look for?

<details><summary>Answers</summary>

1. 2 operations for 24 bytes (x and y are read, y is written): 1/12. This is the mixture of the triad, so take its bandwidth: 185 / 12 = 15 billion per second, about 2% of the peak. With 2 threads, the triad reached 150 GB/s, so 12.5 billion.
2. Only those to the right of the corner, above 5.6 operations per byte. The corner itself moves to 11.
3. 122 billion. First check whether the loop itself could do more: one chain of additions per core stops at 43 billion, and divisions are slow. If the calculation is not the limit, look at the memory: random accesses, or data that are loaded and not used. Also check the balance.

</details>

## 44.4 Several threads in one core

### Empty slots

A modern core can start 4 or 8 instructions in each cycle. On average, it starts far fewer (Section 36.6): it waits for loads, for long chains, and after wrong predictions. Could another thread use these empty slots?

<figure>
<img src="../figures/fig44-8.svg" width="680" alt="Two threads on a core that starts up to 4 instructions per cycle, in 12 cycles. One thread alone uses 16 of 48 slots. Changing at a long wait: 16. Changing in each cycle: 19. Both at the same time: 29.">
<figcaption><b>Figure 44.8</b> Two threads on a core that starts up to 4 instructions per cycle. Each row is a cycle. After cycle 3, thread A waits for a load.</figcaption>
</figure>

There are three ways:

- **Coarse-grained multithreading** changes the thread only at a long wait. The core loses a few cycles at each change, since its pipeline must be filled again. In the figure, this eats up the whole gain. It pays for waits of hundreds of cycles.
- **Fine-grained multithreading** changes in *each* cycle and passes over threads that wait. Short waits disappear. But a single thread becomes slower, and a cycle still belongs to one thread, so it cannot fill 4 slots with 2 instructions.
- **Simultaneous multithreading**, SMT, starts instructions of several threads *in the same cycle*. Intel's name for it is *Hyper-Threading*.

### Little hardware

SMT sounds expensive. In an out-of-order core, it is nearly free, and this is its best idea. After renaming (Section 36.2), an instruction no longer says "register x5". It says "physical register 93". Two threads that both use x5 have different physical registers. So the queue and the execution units need not know at all that there are two threads.

| each thread has its own | all share |
|---|---|
| program counter | fetch, decoding, issue |
| table of names, architectural registers | physical registers |
| return stack, order of retirement | queue, execution units |
| page table register | caches, TLB, branch predictor |

Intel said in 2002 about its first processors with it that less than 5% of the chip area was added, and that server programs gained 16 to 28%. Later, Hadi Esmaeilzadeh and others measured an Intel i7 of 2008: on average 1.28 for Java programs and 1.31 for a set of parallel programs, with one core and two threads. The energy for the same work stayed about equal.

To the operating system, a core with two threads looks like two cores. This is a trap: the second "core" brings 30%, not 100%.

### Who may fetch?

All threads share one queue of waiting instructions. The core usually fetches from one or two threads per cycle. Which ones? The obvious answer is: in turns. We built a small model (it is in the lab): a queue with 16 places, 4 instructions per cycle, two threads. Thread A has only independent instructions. Thread B is a long chain, in which each instruction needs the result of the one before, after 3 cycles.

**Table 44.3** Instructions per cycle in the model.

| | A | B | together | queue full |
|---|---|---|---|---|
| A alone | 4.00 | | 4.00 | 0% |
| B alone | | 0.33 | 0.33 | 100% |
| both, fetched in turns | 0.17 | 0.33 | **0.50** | 100% |
| both, the one with the fewest waiting instructions | 3.67 | 0.33 | **4.00** | 0% |

In turns, the two together are eight times *slower* than A alone! B's instructions cannot leave the queue, but new ones arrive all the time. Soon, the whole queue is full of them, and A cannot get in. The left half of Figure 44.9 shows how fast this happens.

<figure>
<img src="../figures/fig44-9.svg" width="680" alt="The 16 places of the queue in the first 12 cycles, twice. Fetched in turns, the waiting instructions of the chain B fill the queue after a few cycles, and A gets almost no place. If the thread with fewer waiting instructions is fetched, B keeps few places, and A passes through the rest.">
<figcaption><b>Figure 44.9</b> The 16 places of the queue in the model, cycle by cycle after each fetch. On the left, B has taken all places after ten cycles. On the right, B stays small, and A passes through.</figcaption>
</figure>

The remedy is one line: fetch from the thread that has the *fewest instructions waiting* in the queue. If a thread gets stuck, its number rises, and it gets no more until it moves again. This rule is called **ICOUNT**. (Precisely, it also counts the instructions that are still on their way to the queue.) It comes from a paper by Dean Tullsen and others in 1996, who simulated a core for 8 instructions per cycle and 8 threads. ICOUNT was 23% better than the best kind of taking turns. The whole design reached 5.4 instructions per cycle, 2.5 times as many as the same core without SMT, and a single thread lost less than 2%.

The threads in this paper were eight *different programs* that shared no data. And ICOUNT does not solve everything: with loads that wait for hundreds of cycles, a few instructions of each stuck thread are enough to fill the queue. In our model, two threads with such loads reach 0.75 in turns and 0.71 with ICOUNT. Later designs stop a thread that waits for main memory, or even throw its waiting instructions out.

### Fairness

Is the largest sum always the best? Take thread A and a thread C that often waits for memory. Alone, they reach 4.00 and 0.58. In turns, they get 0.56 and 0.56. With ICOUNT, they get 3.82 and 0.18. The sum is more than three times as large, but C keeps only 32% of its speed. So one compares each thread with its speed *alone* and adds these parts: 0.14 + 0.97 = 1.11 in turns, and 0.95 + 0.32 = 1.27 with ICOUNT. This is the **weighted speedup**. ICOUNT is still better, but by far less than the sum says.

### The price

- **Registers.** Each thread needs its own 32 architectural registers, so the file of physical registers must grow, and a larger file is slower. The design of 1996 needed two more pipeline stages for it. This is why a single thread lost up to 2%.
- **Caches.** Two threads share one L1 cache. In the paper of 1996, the data cache missed in 3.1% of the accesses with one thread, and in 11.3% with eight.
- **One thread alone.** Some tables must be divided firmly, so that no thread can block the other one. Then each has half. Intel joins the halves again when only one thread is running.
- **Predictability.** How fast a program runs now depends on a stranger in the same core.
- **Security.** The two threads see each other's traces in the caches, the predictors, and the units (Chapter 38). The Linux kernel has *core scheduling* for this: only threads that trust each other may run in the same core at the same time. Its documentation says that the only complete protection is to switch SMT off.

So opinions differ. Most servers with x86 have it. Apple's and most of Arm's cores do not. Intel removed it from the large cores of its laptop processor Lunar Lake in 2024. An early analysis named two reasons: the core becomes smaller, and with small efficient cores beside it, the choice of a place for each thread becomes simpler.

In the cloud, one rents "vCPUs", virtual processors. On many x86 machines, a vCPU is one *thread*, so half a core. On processors without SMT, it is a whole core. And some providers rent x86 machines with SMT switched off. So read the description before you compare a "price per vCPU".

### Waiting politely

A thread that spins on a lock executes a fast, useless loop. With SMT, it takes slots away from its neighbor, who perhaps has the lock! For this, there is the instruction `pause`: "I am only waiting". The core then gives this thread fewer slots for a while. In RISC-V, it is a special `fence` that does nothing on cores that do not know it. x86 has `pause`, too.

### Check yourself

1. Why does SMT need an out-of-order core for its elegance? What would an in-order core have to add?
2. A program makes full use of the vector units with blocked matrix multiplication. Would you switch SMT on for it?
3. Two threads per core bring 1.3 times the throughput. What happens to the time of *one* request on a server that is fully busy? And on one that is mostly idle?

<details><summary>Answers</summary>

1. Renaming already separates the registers, and the queue already mixes instructions that do not depend on each other. An in-order core must have several sets of registers and compare the thread numbers when it looks for hazards. (Such cores exist, mostly fine-grained.)
2. No. The slots of the vector units are already full, and two threads would fight for the cache for which the blocks were chosen. High-performance computing centers often switch it off.
3. Fully busy: each thread runs with about 0.65 of the speed, so a request takes about 1.5 times as long in the core, but the queue in front of it is shorter. Mostly idle: the neighbor is empty, so hardly anything changes.

</details>

## 44.5 Unequal cores

### One large or many small?

Section 1.6 has a painful consequence: with many cores, the serial part decides. A *faster* core would help there. But fast cores are large. A rule of thumb (Pollack's rule, named after an engineer at Intel): a core with *r* times the area is only about √*r* times as fast.

So a designer must decide. In 2008, Mark Hill and Michael Marty calculated it. A chip has room for *n* small cores, and one can join *r* of them into a large one with the speed √*r*. The serial part runs on one core, the parallel part on all.

<figure>
<img src="../figures/fig44-10.svg" width="680" alt="Speed of a chip with room for 256 small cores, if 2.5 percent of the work are serial. With equal cores, the best is 51 with cores made of about 7 small ones. With one large core and many small ones, the best is 125 with a large core made of 66.">
<figcaption><b>Figure 44.10</b> A chip with room for 256 small cores and a program with 2.5% serial work.</figcaption>
</figure>

- 256 small cores: 35 times as fast as one small core.
- The best chip with *equal* cores: 51, with cores made of about 7 small ones.
- *One* large core of 66 and 190 small ones: 125.

The large core does the serial part 8 times as fast, and costs only a quarter of the chip. This is one reason to put different cores on one chip. Hill and Marty say themselves what the model leaves out: the memory, the moving of the work between the cores, and the question whether software can do all this.

### Energy

Phones brought unequal cores to the market for another reason: the battery. A small core does the same work with less energy, only later. In 2011, Arm introduced the pair of a large and a small core under the name *big.LITTLE*. Both have the same instruction set, so a thread can move at any time.

The Mac of this book has 12 performance cores and 4 efficiency cores. The program with equal rows took 58 ms on a performance core. We told macOS that it was background work. It then ran on an efficiency core with a low clock, and took 97 to 120 ms. We measured only the time here, not the energy.

Who decides? The operating system does, with hints from the program. On macOS, each thread has a *quality of service*: "the user is waiting for this", or "this can wait". Backups and search indexes run on the small cores. Newer Intel processors also observe each thread and tell the operating system which kind of core would suit it.

A program that divides its work into equal blocks is badly off on such a chip, as we saw in Table 44.1. So is a program that asks "how many cores are there?" and starts 16 equal threads.

### Large cores for critical sections

The serial part of a parallel program is often hidden in its locks: while one thread is in the critical section, the others wait. In 2009, M. Aater Suleman and others proposed to send critical sections to the large core. The small core sends a request, the large one executes the section, and answers. There is an additional gain: the lock and the data that it protects always stay in the *same* cache. In software, this idea lives on as *delegation*: one thread owns the data, and the others send it messages.

### Check yourself

1. With 10% serial work and *n* = 16, compare 16 small cores with one large core of 4 and 12 small ones.
2. Why does the large core also take part in the *parallel* work in the model? What does this demand from the way in which the work is shared?
3. All programs of a server are independent requests, without any serial part. Which chip is the best in the model? What does the model overlook here?

<details><summary>Answers</summary>

1. 16 small: 1 / (0.1 + 0.9/16) = 6.4. One large: 1 / (0.1/2 + 0.9/(2 + 12)) = 8.75.
2. It stands there anyway. It is √*r* times as fast, so it must get more work: a counter or stealing, no equal blocks.
3. As many small cores as possible. The model overlooks that each request then takes longer, and users wait for *single* answers. This is why servers do not use the smallest cores.

</details>

## 44.6 Honest comparisons

### The competent single thread

In 2015, Frank McSherry, Michael Isard, and Derek Murray took results from well-known papers about systems for large graphs. Each paper showed beautiful curves of scaling. The three then wrote the same calculation as a simple program with *one* thread and ran it on a laptop.

**Table 44.4** PageRank with 20 rounds on a graph of Twitter with 1.5 billion edges.

| system | cores | seconds |
|---|---|---|
| Spark | 128 | 857 |
| GraphX | 128 | 419 |
| GraphLab | 128 | 249 |
| one thread, data from the disk | 1 | 300 |
| one thread, better order of the edges, in memory | 1 | 110 |

PageRank gives each page of a network a rank: in each round, every page passes its rank on along its links. Sorting the edges into the better order took another 179 s, once. With it, the last line is 289 s. That is still faster than two of the three systems.

<figure>
<img src="../figures/fig44-11.svg" width="680" alt="Seconds for PageRank on the Twitter graph. Spark with 128 cores: 857. GraphX with 128 cores: 419. GraphLab with 128 cores: 249. One thread with data from the disk: 300. One thread with a better order, in memory: 110, and 179 more for the sorting.">
<figcaption><b>Figure 44.11</b> The numbers of Table 44.4. The frame is the time for sorting the edges once.</figcaption>
</figure>

They named a new measure **COST**: the number of cores that a system needs to be faster than a competent program with one thread. For some systems, it was hundreds. For some, no published configuration ever got there. How can a system scale well and still be slow? Very simply: if every core spends its time with overhead, the overhead scales wonderfully.

(The systems had other merits, too: they survive the loss of a computer, and handle data that fit into no single one. And the numbers are from 2015.)

### Rules

1. Compare with the *best* serial program, not with your parallel program on one thread.
2. Say what was fixed: the problem, or the problem per core.
3. Show absolute times, not only speedups. A slow program scales more easily.
4. Say which cores: threads of SMT, or whole ones? Fast or efficient? How high was the clock with one busy core, and with all?
5. A speedup above *n* is possible, if the data of each core suddenly fit into its cache. Then say so.

### Finding the cause

A parallel program is slower than you hoped. Go through this list:

1. *Measure the time of each thread.* Is one finished much later? Then it is the balance (Section 44.2).
2. *Are the threads asleep or spinning?* Then it is the locks or a serial part (Chapter 41).
3. *All are busy, but the instructions per cycle fall as threads are added.* Then they share something. First the memory: compare with the roofline. Then false sharing (Section 42.5). Then SMT neighbors.
4. *Nothing of this.* Then compare the total number of instructions with the serial program. Perhaps the parallel algorithm simply does more work.

### Check yourself

1. A paper says: "Our system scales almost perfectly from 16 to 512 cores." What do you ask?
2. A program becomes 14 times faster when it goes from 1 to 12 cores. Is this a mistake in the measurement?

<details><summary>Answers</summary>

1. How many seconds does it take? How long does a good program with one thread take on the same problem? Did the problem grow with the machine?
2. Perhaps not. Twelve cores have more cache together, so the data may fit now. But check first whether the program with one thread was run fairly.

</details>

## Summary

- Fixed problem: Amdahl. Growing problem: Gustafson. How the hidden serial part changes with *n* is a first hint at the cause.
- The time is at least work / cores and at least the span. A distribution that never leaves a ready task lying needs at most the sum of both.
- The last thread decides. Blocks for equal work on equal cores, a counter or stealing for everything else.
- Roofline: speed = min(peak, bandwidth × operations per byte). To the left of the corner, more cores bring nothing.
- SMT fills empty slots for little hardware and brings about 1.3 times the throughput. The fetch rule must keep stuck threads out of the queue.
- One large core for the serial part and many small ones beat equal cores, if the work is shared accordingly.
- Compare with the best single thread, in seconds.

This chapter leaves out parallel programming for many computers (MPI), GPUs (Chapter 40), networks between cores (Chapter 45), and the use of threads in the compiler.

## Lab 44. What threads really bring

The files are in [lab-44.zip](https://leorium.com/arch/downloads/lab-44.zip). Start with `perf.h`. `sh run.sh` runs 17 tests.

1. **Predictions.** Answer the five questions in `predict.h` on paper.
2. **The laws.** In `numbers.c`, write five formulas in one line each.
3. **Sharing.** In `share.c`, calculate when the last thread is finished: with blocks, and with a counter whose claims cost something.
4. **Fetching.** In `fetch.c`, write the two rules of Section 44.4: in turns, and the fewest. The finished core in `core.c` runs with them. Compare its numbers with Table 44.3.
5. **A real loop.** In `loop.c`, write `parallel_for` with threads and a counter, but without a lock.

Then measure your own computer: `extra/roof.c` prints its roofline (for processors with Arm's vectors), and `extra/scale.c` its scaling. Where is the corner of your machine?

<details><summary>Hints</summary>

- Part 2: for `hidden_serial`, solve Amdahl's law for *s*. The formula is in Section 44.1.
- Part 3: keep one number for each thread: when is it free again? In each step, the smallest one takes the next chunk.
- Part 4, `fewest`: begin with the thread after `last`, go around once, and change only if another one has *strictly* fewer.
- Part 5: put the counter and everything else that the threads need into one structure. What does `atomic_fetch_add` return for the last claim of each thread? Which order does the counter need: do the threads pass a message with it?

</details>

## Quiz 44

Allow 50 minutes, on paper, without a computer. Questions 9 to 12 are of the kind that a graduate course asks.

1. A program needs 60 s on one core, 20% of it serial. How long with 8 cores? What is the limit?
2. What is the difference between strong and weak scaling? Give an example for each.
3. A loop over 1,000 rows, in which row *i* costs *i* units, is divided into blocks for 2 threads. What is the speedup?
4. What does an operational intensity of 1/12 mean? Name a loop that has it.
5. Memory 200 GB/s, peak 1,000 billion operations per second. Where is the corner? How fast is a loop with *I* = 2?
6. What do two SMT threads of an out-of-order core share, and what does each have for itself?
7. Why is "in turns" a bad rule for fetching?
8. Your program has 16 equal blocks and runs on 12 fast and 4 slow cores (half as fast). How long does it take, compared with a perfect distribution?
9. You measure these speedups: 1.9 with 2 cores, 3.3 with 4, 5.0 with 8, 6.1 with 16. (a) Calculate the hidden serial part each time. (b) What do you conclude? (c) Which experiment shows whether the memory is the cause?
10. A model for language has 8 billion weights of 1 byte. A processor has 800 GB/s of memory bandwidth and can do 100,000 billion operations per second. (a) How many words per second for one user, at most? (b) How many users in one pass, until the calculation becomes the limit? (c) What happens to the waiting time of each user until then, and which cost that the model ignores grows with the number of users?
11. Two threads share an SMT core. Thread A misses in all caches every 50 instructions and waits 300 cycles. Thread B always finds everything in the L1 cache. The queue has 64 places. (a) What happens with ICOUNT when A misses? (b) Suggest a better rule, and say what it costs. (c) How does one define whether SMT was *fair* to B, and why is the sum of instructions per cycle a bad measure for it?
12. Your team may choose for a new server: 64 cores with SMT, or 96 smaller cores without it, for the same price and energy. The service answers independent requests, and 99% of them must be ready within 20 ms. What do you measure, and what speaks for each choice?

<details><summary>Answers</summary>

1. 12 + 48/8 = 18 s. Never below 12 s.
2. Strong: the same problem sooner (a control loop, one image). Weak: a larger problem in the same time (a finer weather grid, more videos per day).
3. The second half has 3/4 of the work: 1 / 0.75 = 1.33.
4. One operation for every 12 bytes moved. The triad: 2 operations for 24 bytes.
5. 5 operations per byte. 200 × 2 = 400 billion per second.
6. Own: program counter, table of names and architectural registers, return stack, order of retirement. Shared: physical registers, queue, units, caches, TLB, predictor, and the bandwidth of fetching.
7. A thread that is stuck continues to receive places in the shared queue until it has all of them. Then the other one cannot work, either.
8. The work is 16 units. A slow core needs 2 for its block, so the time is 2. Perfect: 16 / (12 + 4 × 0.5) = 1.14. So 1.75 times as long, even longer than without the slow cores (16/12 = 1.33).
9. (a) 5.3%, 7.1%, 8.6%, 10.8%. (b) It grows, so this is not a fixed serial part. Some cost grows with the threads, or something is full: a lock, a counter, the memory, or one large piece of work. (c) Run the same program with a small problem that fits in the caches, or run *n* independent copies with one thread each. If the copies also slow each other down, it is a shared resource, not the synchronization. Or compare the measured bandwidth with the maximum.
10. (a) 800 / 8 = 100 words per second. (b) A pass needs 16 billion operations per user. In the 10 ms of a pass, the processor can do 1,000 billion. So 62 users. (c) Until then, the time for each word stays 10 ms, in this model. What grows is the memory for the state of each conversation, which must also be read for each word, so it takes capacity *and* bandwidth.
11. (a) A's instructions after the miss stay in the queue. ICOUNT balances the numbers: A receives places until it has as many as B. As B has few waiting instructions, A gets only a few more. But A's share remains blocked for 300 cycles, and B has less room to look ahead. (b) Stop fetching for A as soon as a miss to main memory is known, or throw A's younger instructions out of the queue. Price: they must be fetched again, and A loses parallel misses (Section 36.6). (c) Compare each thread with its speed *alone*: for example, the sum of these ratios (the weighted speedup) or their harmonic mean (the number of threads divided by the sum of 1/ratio; one small ratio pulls it down). The sum of instructions per cycle becomes best if one prefers the fast thread and starves the other.
12. Measure with the real service: the distribution of the times (99%) against the load, for each machine, not only the maximum throughput. Also how much memory and bandwidth each request needs, and the time of one request on an idle core. For the large cores with SMT: a single request is faster, which matters if it is close to 20 ms, and long requests delay others less. Against: with full load, the neighbor in the same core makes the time vary. For the 96 cores: more throughput for independent requests, a steadier time, no shared core between customers. Against: if one request needs 15 ms on the large core, it may miss the limit on the small one, and 96 programs share the same memory bandwidth and shared cache.

</details>

If you missed question 1, 2, or 9, read Section 44.1 again; for 3 and 8, Section 44.2; for 4, 5, and 10, 44.3; for 6, 7, and 11, 44.4; and for 12, 44.4 and 44.5.

## Key terms

| term | 中文 | meaning |
|---|---|---|
| speedup, efficiency | 加速比、效率 | time with one core / time with *n*; and this divided by *n* |
| strong scaling | 強擴展 | the problem stays the same |
| weak scaling | 弱擴展 | the problem per core stays the same |
| work, span | 總工作量、關鍵路徑長度 | time of all tasks; time of the longest path |
| load balance | 負載平衡 | all threads are finished at the same time |
| work stealing | 工作竊取 | an idle thread takes tasks from another one |
| roofline | 屋頂線模型 | speed = min(peak, bandwidth × intensity) |
| operational intensity | 運算強度 | operations per byte moved |
| simultaneous multithreading (SMT) | 同時多執行緒 | instructions of several threads start in the same cycle |
| ICOUNT | — | fetch from the thread with the fewest waiting instructions |
| NUMA | 非一致記憶體存取 | some memory is farther away than other memory |
| heterogeneous multicore | 異質多核心 | one chip with different kinds of cores |

## References

1. John L. Hennessy and David A. Patterson, *Computer Architecture: A Quantitative Approach*, 6th ed., Morgan Kaufmann, 2019. Section 3.11, "Multithreading: Exploiting Thread-Level Parallelism to Improve Uniprocessor Throughput", pp. 242–247. The measurements with the i7.
2. Linux kernel documentation, ["Core Scheduling"](https://docs.kernel.org/admin-guide/hw-vuln/core-scheduling.html).
3. Samuel Williams, Andrew Waterman, and David Patterson, "Roofline: An Insightful Visual Performance Model for Multicore Architectures", *Communications of the ACM* 52(4), 2009, pp. 65–76. [doi:10.1145/1498765.1498785](https://doi.org/10.1145/1498765.1498785). Worth reading in full. The model, four machines, and four programs. The machines are old, and each has only one level of memory in the picture.
4. Dean M. Tullsen, Susan J. Eggers, Joel S. Emer, Henry M. Levy, Jack L. Lo, and Rebecca L. Stamm, "Exploiting Choice: Instruction Fetch and Issue on an Implementable Simultaneous Multithreading Processor", *ISCA 1996*, pp. 191–202. [doi:10.1145/232973.232993](https://doi.org/10.1145/232973.232993). Worth reading in full. A simulation with programs of 1992. Misses to memory cost far fewer cycles than today.
5. Frank McSherry, Michael Isard, and Derek G. Murray, ["Scalability! But at what COST?"](https://www.usenix.org/conference/hotos15/workshop-program/presentation/mcsherry), *HotOS 2015*. Worth reading in full. It compares published numbers with a laptop, and says itself that the systems had other goals as well.
6. John L. Gustafson, "Reevaluating Amdahl's Law", *Communications of the ACM* 31(5), 1988, pp. 532–533. [doi:10.1145/42411.42415](https://doi.org/10.1145/42411.42415).
7. Alan H. Karp and Horace P. Flatt, "Measuring Parallel Processor Performance", *Communications of the ACM* 33(5), 1990, pp. 539–543. [doi:10.1145/78607.78614](https://doi.org/10.1145/78607.78614).
8. Robert D. Blumofe and Charles E. Leiserson, "Scheduling Multithreaded Computations by Work Stealing", *Journal of the ACM* 46(5), 1999, pp. 720–748. [doi:10.1145/324133.324234](https://doi.org/10.1145/324133.324234).
9. Mark D. Hill and Michael R. Marty, "Amdahl's Law in the Multicore Era", *IEEE Computer* 41(7), 2008, pp. 33–38. [doi:10.1109/mc.2008.209](https://doi.org/10.1109/mc.2008.209).
10. Deborah T. Marr and others, "Hyper-Threading Technology Architecture and Microarchitecture", *Intel Technology Journal* 6(1), 2002, pp. 4–15. The numbers are Intel's own.
11. M. Aater Suleman, Onur Mutlu, Moinuddin K. Qureshi, and Yale N. Patt, "Accelerating Critical Section Execution with Asymmetric Multi-Core Architectures", *ASPLOS 2009*, pp. 253–264. [doi:10.1145/1508244.1508274](https://doi.org/10.1145/1508244.1508274).
12. TOP500, [the lists of November 2025](https://www.top500.org/lists/top500/2025/11/), top500.org.
13. George Cozma, ["Intel's Lion Cove Architecture Preview"](https://chipsandcheese.com/2024/06/03/intels-lion-cove-architecture-preview/), Chips and Cheese, June 2024. On Lunar Lake.
