# Chapter 40. GPUs

The screen of our Mac has 3456 × 2234 pixels and shows up to 120 pictures per second. That is 926 million pixels per second, and for each, a small program decides on its color. The pixels hardly depend on each other. If one of them comes a microsecond later, nobody notices. Only the *whole picture* has to be ready in time.

A **GPU**, *graphics processing unit*, is built for this kind of work. The one in our Mac executes 13.5 trillion operations with floating-point numbers per second. That is about ten times as much as all CPU cores of the same chip together. But a single chain of dependent loads takes more than three times as *long* on it. Both have the same cause. This chapter explains it, and shows which programs belong on a GPU.

By the end of this chapter, you can:

- explain how a GPU executes thousands of threads with few program counters;
- calculate how many threads hide the waiting for memory, and what limits their number;
- say what a branch costs, and rearrange work so that it costs less;
- arrange data so that 32 loads become one request;
- decide whether sending work to the GPU is worth it;
- estimate from two numbers how fast a language model can answer.

You need Chapters 28, 39, and 41 to 44.

## 40.1 Many threads, few programs

### Two goals

A CPU core is built for *latency*: one thread should be finished as soon as possible. Most of its area serves this goal: branch prediction, renaming, a large window, large caches (Chapters 35 and 36).

A GPU is built for *throughput*: as much as possible should be finished per second, no matter how long a single thread takes. So it leaves all this out and spends the area on arithmetic units and registers. And when a thread has to wait, it does not try to shorten the time. It works on another one.

### A kernel

A program for a GPU is written for *one* element. It is called a **kernel** (this has nothing to do with the operating system):

```c
kernel void saxpy(device float *y, device const float *x, uint i [[thread_position_in_grid]]) {
    y[i] = 0.5f * x[i] + y[i];
}
```

The CPU then says: run this for *i* = 0 to 268,435,455. (This is Metal, Apple's language, slightly shortened. NVIDIA's CUDA looks similar, and so does OpenCL.) There is no loop. Each *i* is a **thread** with its own registers. So there are 268 million threads. Nobody creates them as in Section 41.1: the hardware counts through them.

### Warps and blocks

The hardware does not execute single threads, though. It always takes 32 of them together. They have *one* program counter. One instruction is fetched, and 32 arithmetic units execute it, each for its own thread with its own registers. Such a group is called a **warp**.

<figure>
<img src="../figures/fig40-1.svg" width="680" alt="Left: the call of a kernel for 1,024 threads. They are divided into 4 blocks of 256 threads, and each block into 8 warps of 32 threads. Right: one GPU core. It holds the registers of many warps, chooses one warp per cycle, fetches one instruction for it, and has 32 arithmetic units and a small shared memory.">
<figcaption><b>Figure 40.1</b> A call with 1,024 threads. Each block goes to one core and stays there. In each cycle, the core executes one instruction for one warp (simplified).</figcaption>
</figure>

If this reminds you of Section 39.1: yes, a warp is a vector with 32 elements, and an instruction of a GPU is a vector instruction. The difference is how one writes it. With vectors, *I* write the loop, the strips, and the masks. Here, I write a program for one element, and the hardware and the compiler make vectors of it. NVIDIA calls this **SIMT**, *single instruction, multiple threads*.

Between the call and the warp, there is one more level, the **block**. The threads of a block run on the same core, and can exchange data through a small fast memory there and wait for each other at a barrier (Section 41.5). Threads of different blocks can count on nothing: the blocks run in any order, perhaps one after another. This freedom is the reason why the same program runs on a phone with 5 cores and on a GPU with 132.

### From pictures to programs

This structure comes from graphics. A picture is made of triangles. One small program calculates where the corners of each triangle lie on the screen. Then a fixed unit, the *rasterizer*, finds out which pixels each triangle covers. For each of these pixels, a second program calculates the color. It often looks up a point in a picture, a *texture*, and mixes the neighbors. There are units for this, too, since each pixel needs it. The first GPUs could do only this, with fixed circuits. Then the two steps became programmable, each on its own kind of core. In 2006, NVIDIA built one kind of core for both, the GeForce 8800. And if these cores execute any program, one can leave out the triangles. This is how a part for games became a part for calculation. Figure 40.2 shows the three steps.

<figure>
<img src="../figures/fig40-2.svg" width="680" alt="A triangle on a screen of 12 by 9 pixels in three steps. 1: a program calculates where the three corners lie. 2: the rasterizer, a fixed unit, finds the 32 pixels whose centers are inside. 3: a second program runs once for each of these pixels and looks up its color in a texture with a pattern of squares.">
<figcaption><b>Figure 40.2</b> From a triangle to pixels. A pixel belongs to the triangle if its center is inside. The gray and colored squares are the texture.</figcaption>
</figure>

With 13.5 trillion operations per second, our GPU can spend 14,500 operations on each pixel of the first paragraph.

### Names

**Table 40.1** The same things have different names

| here | NVIDIA | AMD, OpenCL | Apple |
|---|---|---|---|
| core | streaming multiprocessor, SM | compute unit | GPU core |
| arithmetic unit | "CUDA core" | processing element | |
| warp | warp (32) | wavefront (32 or 64) | SIMD-group (32) |
| block | block | workgroup | threadgroup |
| shared memory | shared memory | local data share | threadgroup memory |

Note the second line. A "CUDA core" is an arithmetic unit, not a core. A GPU with "16,896 cores" has 132 of what this book calls a core, with 128 units each. Our Mac has 40.

### Check yourself

1. An NVIDIA H100 has 132 SMs. Each has 128 units that can start a multiply-add per cycle. How many operations is that per cycle? At 1.8 GHz, how many per second?
2. Why may a thread not wait for a thread of another block?
3. What does a CPU core have that a GPU core lacks, and what does the GPU do instead?

<details><summary>Answers</summary>

1. 132 × 128 × 2 = 33,792. Times 1.8 × 10⁹: 61 trillion.
2. The other block may not have started yet. Perhaps it waits until this block is finished and leaves its place. Then both wait forever.
3. Branch prediction, renaming, a large window, forwarding between many units, and large caches for one thread. The GPU starts an instruction of another warp whenever one would have to wait.

</details>

## 40.2 Waiting without losing time

### Other warps

A load from the memory takes several hundred cycles. A CPU avoids it with caches and looks for other work in the *same* thread. A GPU core has other *warps*. It keeps the registers of many of them at the same time, so a change costs nothing. This is the fine-grained multithreading of Section 44.4, only with 64 warps instead of two threads.

<figure>
<img src="../figures/fig40-3.svg" width="680" alt="36 cycles of a core. Each warp runs for 3 cycles and then waits for 9. With one warp, 9 of 36 cycles are used, with two 18, with four all.">
<figcaption><b>Figure 40.3</b> Each warp executes 3 instructions and then waits 9 cycles. Four warps fill the core.</figcaption>
</figure>

If a warp executes *b* instructions between two waits, and a wait takes *L* cycles, then

$$\text{used part} = \min\left(1, \frac{n \cdot b}{b + L}\right)$$

$$n_{\text{needed}} = \frac{b + L}{b}$$

With 20 instructions and 380 cycles, one warp uses 5% of the core, 10 use half of it, and 20 use all. The waiting is still there, but it is *hidden*. This is Little's law (Section 33.6) once more.

Two things make it harder on a real chip:

- The formula holds for a core that starts one instruction per cycle. An SM of NVIDIA consists of four such parts. Each has its own scheduler, 32 units, a quarter of the registers, and up to 16 warps. So use the formula for each part: here, each needs 20 warps, and the SM needs 80. But it has room for only 64.
- A core can keep only a limited number of missing lines under way (Section 28.5). If each of 32 threads needs its own line, this limit comes long before the number of warps.

### Measured

Each thread follows its own random chain through 256 MB, as in Section 28.5, so each load has to wait for the one before. We ran it with more and more threads:

<figure>
<img src="../figures/fig40-4.svg" width="680" alt="Random reads on the GPU with 1 to 65,536 threads. Left: the time of one read stays between 370 and 535 nanoseconds up to 1,024 threads and grows after 4,096. Right: the reads per second grow with the number of threads up to about 5.7 billion.">
<figcaption><b>Figure 40.4</b> Random reads on the Mac's GPU. Both scales are logarithmic.</figcaption>
</figure>

- With one thread, a read takes 370 ns. A CPU core needs 109 ns for the same.
- With 1,024 threads, a read still takes only 535 ns. But now 1,024 of them are under way at the same time. The waiting is hidden nearly perfectly.
- Beyond 4,096 threads, the memory is the limit: 5.7 billion reads per second. More threads only wait longer.

(Our first version of this program started all runs at the same places. Then 16 threads seemed to need only 288 ns: a part of the data was still in a cache. Now each run starts somewhere else.)

And the CPU? We gave it a fair chance (Section 44.6): 12 cores with 64 independent chains each. It reached 0.95 billion. So the GPU is six times as fast here, although each single read is more than three times as slow.

### The registers are the limit

So one wants many warps. What does a warp cost? Its registers. A thread with 64 registers of 4 bytes needs 256 bytes, and a warp needs 8 KB. An SM of the H100 has 256 KB of registers. That is more than the L1 cache of any CPU core in this book. In the whole chip, it is 33 MB. But it is only enough for 32 such warps, although the core has room for 64. With 32 registers per thread, all 64 fit.

How many warps are in the core is called the **occupancy**. Here is something surprising: one more variable in the kernel can make the program slower at a stroke. The core takes only whole blocks. With 256 threads per block, a block of 64 registers per thread needs 64 KB, and four fit: 32 warps. With 65 registers, only three fit: 24 warps. Figure 40.5 is drawn to scale.

<figure>
<img src="../figures/fig40-5.svg" width="680" alt="The 256 KB of registers of a core, to scale, with blocks of 256 threads. With 32 registers per thread, a block needs 32 KB: 8 blocks fit, which is 64 warps. With 64 registers, 4 blocks and 32 warps. With 65 registers, a block needs 65 KB: only 3 blocks fit, 24 warps, and 61 KB stay empty.">
<figcaption><b>Figure 40.5</b> How many blocks fit into the registers of a core. One register more per thread costs a quarter of the warps.</figcaption>
</figure>

### Which warp next?

If several warps are ready, the core has a choice. *One after another in turns* sounds fair. But then all warps arrive at their loads at nearly the same time, and all wait together. A better rule is **greedy, then oldest**: stay with the same warp until it has to wait, then take the oldest one that is ready. So the warps spread out.

The order also decides what lies in the cache. In 2012, Timothy Rogers and others had the core notice when the warps throw each other's lines out of the L1 cache. Then it lets *fewer* warps run. In their simulation, programs that depend on the cache became 24% faster. So more warps are not always better: they hide the waiting, but they also share the cache.

### Check yourself

1. A kernel executes 8 instructions between two loads, and a load takes 500 cycles. How many warps are needed? Which part of the core is used with 32?
2. A core has 65,536 registers of 32 bits and room for 64 warps. A kernel uses 40 registers per thread and blocks of 128 threads. How many warps fit?
3. Why do most GPU cores not have out-of-order execution?

<details><summary>Answers</summary>

1. 508 / 8 = 63.5, so 64. With 32: 32 × 8 / 508 = 50%.
2. A block needs 128 × 40 = 5,120 registers. 65,536 / 5,120 = 12.8, so 12 blocks with 4 warps each: 48.
3. It finds other work in the *same* thread while an instruction waits. A GPU has other work anyway, in the other warps. The window and the renaming would cost area and energy that serve more units better.

</details>

## 40.3 Branches

### Both ways

A warp has one program counter. What happens with an `if`, when 16 threads say yes and 16 say no?

<figure>
<img src="../figures/fig40-6.svg" width="680" alt="Eight threads execute an if with an else. The condition is true for threads 0, 2, 4, and 6. First these four execute the 2 instructions of the one way, while the others wait. Then the other four execute the 3 instructions of the other way. After that, all eight go on together.">
<figcaption><b>Figure 40.6</b> An <code>if</code> with 8 threads. Empty: the thread is switched off.</figcaption>
</figure>

The warp goes *both* ways, one after another. In each, a mask switches off the threads that do not belong there. This is called **divergence**. At the end, all go on together.

We measured (all GPU times of this chapter are from a MacBook Pro with M3 Max, with 40 GPU cores and one memory for CPU and GPU) a kernel whose `if` has two ways with 1,024 rounds each. In the best case, all threads of a warp go the same way:

**Table 40.2** Time for 4 million threads on the Mac's GPU, in ms

| who goes the other way | time |
|---|---|
| nobody | 3.43 |
| every other thread | 6.61 |
| the threads alternate in groups of 2, 4, 8, or 16 | 6.61 |
| the threads alternate in groups of 32 | 3.37 |
| in groups of 64, 128, or 256 | 3.4 |

As long as a warp contains both kinds, it pays for both. From groups of 32 on, each warp is of one kind, and the branch is free. The number 32 becomes visible in a program that never mentions it. Figure 40.7 shows why.

<figure>
<img src="../figures/fig40-7.svg" width="680" alt="Two warps of 32 threads each. If nobody goes the other way, the kernel takes 3.43 milliseconds. If every other thread does, or the threads alternate in groups of 4 or 16, each warp contains both kinds, and it takes 6.61. With groups of 32, each warp is of one kind, and it takes 3.37.">
<figcaption><b>Figure 40.7</b> Five rows of Table 40.2: who goes which way in the first two warps, and the measured time.</figcaption>
</figure>

NVIDIA and AMD publish more about their hardware than Apple does. That an Apple core works as described in this section is our conclusion from the measurements.

So a branch is not slow by itself. *Unequal threads in the same warp* are slow. If one can sort the elements so that equal ones stand next to each other, the loss disappears. Graphics programs sort by material, and programs that simulate particles by kind.

### Loops

The same holds for loops: a warp is finished when its *last* thread is finished. We gave each thread its own number of rounds:

| rounds per thread | average | time |
|---|---|---|
| all 512 | 512 | 1.62 ms |
| random, 0 to 1,023 | 512 | 3.22 ms |
| the same numbers, sorted | 512 | 1.62 ms |
| one of 32 has 1,023, all others 1 | 33 | 3.21 ms |

The largest of 32 random numbers is nearly always close to 1,023. So each warp takes about twice as long as its average. In the last line, only 3% of the work is useful.

### How the hardware remembers it

How does the core know which threads are waiting where? With a small stack. Each entry says: *these threads* go on at *this* instruction, until they reach *that* one. Only the top entry runs.

At a branch, the compiler has written down the **join**: the first instruction that all ways pass through in any case. (In the graph of a program, it is called the *immediate post-dominator*.) If the threads disagree:

1. The present entry gets the join as its next instruction and waits.
2. An entry for the threads that do not jump is put on it.
3. An entry for the threads that jump is put on top.

An entry that arrives at its join is removed, and the one below goes on. When both are gone, the old entry runs again, with all its threads. Since it is a stack, an `if` in an `if` in a loop also works. Figure 40.8 shows the stack for the threads of Figure 40.6.

<figure>
<img src="../figures/fig40-8.svg" width="680" alt="The stack at four moments, for the threads of Figure 40.6. At the branch: one entry with all 8 threads. After the branch: at the bottom the entry that waits at add with all 8 threads, on it B1 until add for the threads 1, 3, 5, 7, and on top A1 until add for 0, 2, 4, 6. When A is finished, the top is removed and B1 runs. When B is finished, only the lowest entry is left, and all 8 threads go on at add.">
<figcaption><b>Figure 40.8</b> The stack at four moments. The lowest entry waits at the join, which is <code>add</code>.</figcaption>
</figure>

Two rules keep the stack small. A way that begins at the join has nothing to do, so it gets no entry. And if the present entry already has the *same* join, it does not wait but is removed: the entry below waits there anyway. Without the second rule, a loop would put a new entry on the stack in each round. In the lab, you build this.

Wilson Fung and others showed in 2007 that the immediate post-dominator is nearly the best place to join. Even an ideal choice made real programs only 2.6% faster. They also suggested building *new* warps after a branch, from threads of several old ones with the same way. This has not become common for ordinary kernels: the threads would need their registers in other places. For ray tracing, where nearly every ray goes its own way, newer GPUs do reorder threads.

### A trap: locks

This correct program for threads on a CPU can hang on a GPU:

```c
while (atomic_exchange(&lock, 1)) { }      /* wait */
critical_section();
atomic_store(&lock, 0);
```

One thread of a warp gets the lock and leaves the loop. So it arrives at the join, right after the loop, and waits for the others. The others are still in the loop. They wait for the lock. The owner cannot release it, because it is waiting for them.

Since Volta (2017), NVIDIA's GPUs keep a program counter for *each thread*. The hardware still executes equal ones together, but it can also let others run in between, so that each thread makes progress at some time. This repairs the hang. It does not make the lock fast. Other GPUs do not promise it. So: no locks between the threads of a warp. Use atomic additions, or give each thread its own place for the result.

### Check yourself

1. A kernel has an `if` with 100 instructions and an `else` with 10. 10% of the threads take the long way, at random. Roughly how many instructions does a warp execute? And if the threads are sorted?
2. Eight threads, all in one entry with the join "nowhere". At a branch with the join 20, threads 0 to 2 jump to 12, and the others go on at 8. Which entries are in the stack?
3. Would it help to replace `if (x > 0) y = a; else y = b;` by a calculation without a branch?

<details><summary>Answers</summary>

1. The probability that no thread of 32 takes the long way is 0.9³² = 3.4%. So nearly all warps go both ways: about 110 (more precisely 106.6). Sorted: 0.1 × 100 + 0.9 × 10 = 19.
2. From the bottom: {20, nowhere, all}, {8, until 20, threads 3 to 7}, {12, until 20, threads 0 to 2}. The last one runs.
3. A little. Both ways are only one instruction long. So the warp pays 2 instead of 1, plus the branch. Compilers replace such short branches by a selection with a mask themselves.

</details>

## 40.4 Memory

### One request for a warp

When a warp executes a load, there are 32 addresses. The core collects them: all threads that need the same line share one request. This is called **coalescing**. If thread *i* reads `x[i]`, the 32 addresses of 4 bytes lie in 128 bytes, side by side. That is one or two lines. If each reads from a different place, it is 32 requests for the same number of useful bytes.

**Table 40.3** Elements of 4 bytes that the Mac's GPU reads per second, if they are *s* elements apart

| *s* | 1 | 2 | 4 | 8 | 16 | 32 | 64 |
|---|---|---|---|---|---|---|---|
| billion per second | 100 | 50 | 25 | 12.5 | 6.2 | 6.2 | 6.1 |

Up to 16, each doubling halves the speed. After that, it stays the same: each element now has a line of its own. So this GPU moves lines of 64 bytes, and 6.2 billion × 64 = 397 GB per second, always. Only the useful part changes.

This decides the layout. Take an array of structures with the fields x, y, z, and mass. If a kernel reads only x of each, 32 threads touch 512 bytes and use 128 of them. An own array for each field is better (Section 28.3). Figure 40.9 shows the lines for both.

<figure>
<img src="../figures/fig40-9.svg" width="680" alt="The same 512 bytes in two layouts, as 8 lines of 64 bytes. Left, an array of structures x, y, z, m: the 32 numbers x that a warp reads are spread over all 8 lines, 4 in each. Right, an array for each field: the 32 numbers x fill 2 lines completely, and the other 6 lines are not touched.">
<figcaption><b>Figure 40.9</b> The 32 loads of a warp in two layouts, with lines of 64 bytes. The field <code>m</code> is the mass.</figcaption>
</figure>

And here, GPUs and CPUs want the *opposite*. On a CPU, each thread should have its own part of the array, side by side: thread 0 takes elements 0 to 999, thread 1 takes 1,000 to 1,999. On a GPU, the 32 threads of a warp should read *neighbors*: thread 0 takes element 0, thread 1 takes element 1. In a matrix, a CPU thread walks along a row. For a GPU, it is good if the threads of a warp lie next to each other in the row, and each walks down its *column*. Figure 40.10 shows both.

<figure>
<img src="../figures/fig40-10.svg" width="680" alt="A matrix of 8 by 8 numbers, stored row by row, each row one line. On a CPU, each thread walks along its own row: the first step of the 8 threads touches 8 lines, one in the cache of each core. On a GPU, the threads of a warp stand side by side in a row, and each walks down its column: the first step touches one line.">
<figcaption><b>Figure 40.10</b> Good ways through a matrix that is stored row by row. Colored: what the threads read in their first step. To keep it small, a row is one line with 8 numbers, and the warp has 8 threads.</figcaption>
</figure>

### The levels

| memory | who sees it | size on an H100 |
|---|---|---|
| registers | one thread | 256 KB per SM |
| shared memory | the threads of a block | up to 228 KB per SM, the rest of the same storage is the L1 cache |
| L2 cache | all | 50 MB |
| global memory | all, and the CPU by copying | 80 GB, 3 TB per second |

The *shared memory* is a memory, not a cache: the program decides what lies there.

The global memory of large GPUs is **HBM**: chips stacked on top of each other, right next to the processor, with thousands of wires. This gives 3 TB per second, about ten times as much as the memory of a server CPU. Its price is the size, and the money.

### A matrix in tiles

How much does this matter? We multiplied two matrices with 2,048 × 2,048 numbers in three ways:

- *Rows*: each thread calculates one element of the result, and reads a whole row and a whole column for it from the global memory.
- *Tiles*: a block of 1,024 threads calculates a tile of 32 × 32 elements. In each round, every thread copies *one* element of each input tile into the shared memory. After a barrier, each thread uses one row of the first tile and one column of the second. So each number is loaded once and used by 32 threads. This is the blocking of Section 28.2.
- *Library*: the function of Apple.

**Table 40.4** The same product on the Mac's GPU

| | billion operations per second | part of the peak |
|---|---|---|
| rows | 1,058 | 8% |
| tiles | 2,314 | 17% |
| Apple's library | 11,764 | 87% |

The calculation is the same in all three. The distance between the lines is only about memory, registers, and the order of the work. Our tiles are 11 lines of code, and still far from what is possible. Fast libraries usually also keep small tiles in *registers*. (Apple does not publish how its library works.) The practical advice: for matrices, never write your own kernel if a library exists. And if there is none, measure the peak first (Section 44.3), so that you know how much is missing.

### Order and coherence

Do not expect the promises of Chapters 42 and 43. On most GPUs, the L1 caches are *not* coherent. The messages of Chapter 42 would cost too much between thousands of threads. Without an atomic instruction or a fence, nothing is promised: a store may become visible to other cores late, or early, or in another order than it was written. So another core can see the flag and still read the old data. And each fence says for *whom*: for my block, or for the whole GPU. This is called its **scope**. A small scope is cheap: the data only have to be in order in this core.

Most kernels do not need any of this. Each thread writes its own element, and the next kernel starts when this one is finished.

### Check yourself

1. 32 threads each read a structure of 32 bytes completely, from an array of such structures. How many lines of 128 bytes are touched? Is that wasteful?
2. A histogram: 1 million threads each add 1 to one of 16 counters, with an atomic addition. Why is this slow, and what is better?
3. Why does a GPU with 3 TB per second still need caches?

<details><summary>Answers</summary>

1. 32 × 32 / 128 = 8 lines. No: all bytes are used.
2. All threads need the same few lines, and the additions to the same counter happen one after another. Better: each block counts in its shared memory and adds its 16 results to the global counters at the end.
3. The units calculate far more than 3 TB per second can feed: 60 trillion operations with 4 bytes each. (They also serve to collect requests of several warps for the same line.)

</details>

## 40.5 Is it worth the trip?

### The start

A GPU does nothing on its own. The CPU prepares a call, the driver and the GPU take it from a queue, and at the end, the CPU is told. On our Mac, a call without any work takes 120 to 150 µs, and a small real one 100 to 200. The CPU can execute half a million instructions in this time.

<figure>
<img src="../figures/fig40-11.svg" width="680" alt="Time to add two arrays, against their length. One CPU core needs 5 microseconds for 65,536 elements, and its time grows with the length. The GPU, with the start, needs about 160 microseconds up to a million elements. From about 2 million elements, the GPU is faster.">
<figcaption><b>Figure 40.11</b> The kernel <code>saxpy</code>, against one CPU core with vectors. Both scales are logarithmic.</figcaption>
</figure>

Below about 2 million elements, one CPU core is faster than the whole GPU. For 268 million, the GPU needs 9.0 ms and the core 24. That is only 2.7 times as fast. The reason is the roofline (Section 44.3): `saxpy` has 2 operations for 12 bytes, so the memory is the limit for both. The CPU and the GPU of this chip share it, but one core gets only 134 GB per second out of it, and the GPU 360.

On a separate graphics card, the data have to be copied, too. The connection (PCIe 5.0 with 16 lanes, Section 33.5) moves about 60 GB per second in each direction. The memory of the card is 50 times as fast. So a single `saxpy` *never* pays there, however long the arrays are: copying takes longer than calculating on the CPU. What helps: leave the data on the GPU for many kernels, and send work while the previous one is still running.

### Fair comparisons

**Table 40.5** GPU and CPU of the same chip, both used as well as we could

| | 12 CPU cores | 40 GPU cores | ratio |
|---|---|---|---|
| multiply-adds, 32 bits, billion operations per second | 1,372 | 13,475 | 9.8 |
| only reading, GB per second | 122 | 404 | 3.3 |
| independent random reads, million per second | 954 | 5,736 | 6.0 |
| one dependent read, ns | 109 | 370 | 0.29 |

(The first CPU number is calculated: twice that of Section 44.3 for 64 bits. With writes, the 12 cores move 185 GB per second, so there the distance is only half as large.)

In 2010, many papers reported that GPUs were 10 to 1,000 times as fast as CPUs. Victor Lee and others at Intel took 14 typical kernels, optimized them for *both*, and found 2.5 times on average, and 14.9 for the best one, which used the special hardware for textures. The time for copying the data to the card is not even included. Many of the other papers had compared a tuned GPU program with a CPU program that was not optimized. (The authors sold CPUs. But the method was right, and it is the same as in Section 44.6.) Today, the distance in arithmetic is larger, since GPUs have received units for matrices.

### Other algorithms

Some loops look serial, and there is a parallel form. The most important is the **prefix sum**, or *scan*: element *i* of the result is the sum of all elements up to *i*. It seems that each step needs the one before.

- *Simple*: in round 1, each element adds its left neighbor, in round 2 the one two places to the left, then four, and so on. For *n* = 1,024, this takes 10 rounds, but 9,217 additions instead of 1,023. (It needs a second array. Otherwise, a thread may read a neighbor that already has its new value.)
- *Tree*: first add up in pairs, as in a tournament, then distribute the sums down again. This takes 19 rounds and 2,036 additions.

The first has the shorter span, the second has less work (Section 44.2). With 1 million elements, there are many more of them than units, so the work should decide: 2.1 against 19.9 million additions. Figure 40.12 shows both ways for 8 elements.

<figure>
<img src="../figures/fig40-12.svg" width="680" alt="The prefix sum of 2, 1, 3, 0, 4, 1, 2, 5 in two ways. Both end with 2, 3, 6, 6, 10, 11, 13, 18. The simple way adds the neighbor 1, then 2, then 4 places to the left: 3 rounds and 17 additions. The tree first adds in pairs, then distributes the sums: 5 rounds and 11 additions.">
<figcaption><b>Figure 40.12</b> Two parallel prefix sums of the same 8 numbers. The first is finished earlier, the second adds less.</figcaption>
</figure>

What is it good for? For *packing*: each thread has a result or none, and the results should stand side by side. Write 1 or 0, scan, and each thread knows its place. With this, one can build sorting, sparse matrices, and work lists. Before you turn a serial loop into something complicated, ask: is it a scan?

### Check yourself

1. A card has a link of 60 GB/s. A kernel needs 1 GB, returns 1 GB, and calculates for 50 ms. The CPU needs 400 ms. Is it worth it? What does the copying cost in percent?
2. A program calls the GPU 10,000 times per second, each time for 1,000 elements. What would you change?
3. Flags 1 0 1 1 0 1. What does the scan give, and how does a thread with flag 1 find its place (from 0)?

<details><summary>Answers</summary>

1. 2 GB / 60 = 33 ms, plus 50: 83 ms. Yes, 4.8 times as fast. The copies take 40% of the time. (If both directions are used at the same time, and the calculation starts with the first part, it is less.)
2. 10,000 starts of 100 µs do not fit into a second. Collect many small tasks into one call, or leave them on the CPU: 1,000 elements take less than a microsecond there.
3. 1 1 2 3 3 4. The place is the sum minus 1: 0, 2 → 1, 3 → 2, 5 → 3.

</details>

## 40.6 GPUs and language models

### Units for matrices

Neural networks consist mostly of one operation: multiply two matrices and add. In 2017, NVIDIA added units that do this for a small tile at once, **tensor cores**. A tensor core of that time took two 4 × 4 matrices and a third one: 64 multiply-adds per cycle. The gain has three sources. First, one instruction starts 64 multiply-adds in each tensor core. An ordinary one starts one for each thread. Second, each number is read once and used four times.

Third, the numbers are smaller. The area of a multiplier grows roughly with the square of the length of the fraction: 11 bits instead of 24 for FP16 need about a fifth, and 8 bits for BF16 a ninth. And twice as many numbers fit into each byte of bandwidth. Models can live with this: BF16 has the exponent of a `float`, but only 7 bits of fraction (Section 5.5), and FP8 is even smaller.

**Table 40.6** NVIDIA H100, from its whitepaper of 2022 (the numbers were provisional then)

| | |
|---|---|
| ordinary units, 32 bits | 60 trillion operations per second |
| tensor cores, BF16 | 1,000 trillion |
| tensor cores, FP8 | 2,000 trillion |
| memory | 80 GB, 3 TB per second |
| power | 700 W |

### Two numbers

A model with 70 billion weights of 2 bytes answers a question. For each new token, it multiplies a vector with matrices that contain all of the weights. Each weight is read once and used for one multiplication and one addition: 2 operations for 2 bytes. So the operational intensity is 1 operation per byte.

The corner of the roofline lies at 1,000 / 3 = 333. So with one request, the GPU reaches 3 trillion operations per second: *0.3% of its peak*. 

The remedy is a **batch**. If 64 users are served together, each weight is still loaded once, but used 64 times. The intensity is 64, and the GPU works 64 times as much in the same time. This is why the cost of a token depends on how many people ask at the same moment, and why companies build complicated programs that let new requests join a running batch. Figure 40.13 shows both points.

<figure>
<img src="../figures/fig40-13.svg" width="680" alt="The roofline of an H100, both scales logarithmic. The memory gives 3 TB per second, the tensor cores 1,000 trillion operations per second, so the corner lies at 333 operations per byte. One user has an intensity of 1 and reaches 3 trillion, 0.3 percent of the peak. A batch of 64 reaches 192 trillion, 19 percent.">
<figcaption><b>Figure 40.13</b> The roofline of the H100 for BF16, with one user and with a batch of 64. Only the weights are counted. Both scales are logarithmic.</figcaption>
</figure>

What limits the batch? Each conversation needs memory of its own. The model keeps intermediate results for all earlier tokens, the *KV cache*, so as not to calculate them again. After the weights, the 80 GB are soon full. And the cache is not only stored: for each new token, the model reads it again, for each conversation its own. A larger batch does not share this, so the intensity stops growing at some point. Much of the work on fast language models in recent years is about this: smaller caches, shared caches for equal beginnings, and swapping them out. It is Chapter 31 again, in a new place.

Reading the question itself is different: all its tokens are there at once, so it is a matrix times a matrix. This part uses the arithmetic well. So the first word of an answer depends on the *arithmetic*, and the following ones on the *memory*.

### More than one

70 billion weights with 2 bytes are 140 GB. That does not fit into 80. So the model is divided among several GPUs, and they must exchange results after each layer. Links between GPUs (NVLink: 450 GB per second in each direction for an H100) are 7 times as fast as PCIe 5.0. Then the laws of Chapter 44 decide, and the networks of Section 45.5.

### Check yourself

1. A model with 8 billion weights of 1 byte each runs on a GPU with 3 TB/s. How many tokens per second can one user get at most?
2. The same with a batch of 32. How many tokens per second altogether, if the arithmetic is fast enough?
3. A new GPU has twice as many tensor cores and the same memory. For which part of the answer does it help?

<details><summary>Answers</summary>

1. 8 GB per token: 3,000 / 8 = 375.
2. 32 × 375 = 12,000. It needs 2 × 8 × 10⁹ × 12,000 = 192 trillion operations per second. That is far below the peak.
3. For reading the question, and for very large batches. A single user does not get the following words any faster.

</details>

## Summary

- A GPU does not shorten waiting. It has enough other threads to hide it.
- 32 threads share a program counter. If they go different ways, all ways are paid for.
- Registers limit the number of warps, and only whole blocks fit.
- 32 neighbors: one request. 32 strangers: 32 requests.
- The start costs 100 µs or more, and the copy often costs more than the calculation. Large, regular, and independent work belongs on a GPU.
- Compare with a CPU program that uses all cores and vectors.
- Peak arithmetic is reached only with high intensity. Language models need batches for this.

This chapter leaves out the graphics pipeline itself (triangles, textures, ray tracing), the banks of the register file, units for sine and square root, two-level choice of warps, sorting, a comparison with the vector machines of Chapter 39, sparse matrices, how to use several GPUs in detail, and accelerators that are not GPUs (Chapter 46).

## Lab 40. The inside of a warp

The files are in [lab-40.zip](https://leorium.com/arch/downloads/lab-40.zip). Start with `gpu.h`. You do not need a GPU for this lab: you write the parts of a small model of one. `sh run.sh` runs 20 tests.

1. **Predictions.** Answer the six questions in `predict.h` on paper.
2. **One program counter for 8 threads.** Write `advance` and `split` in `stack.c`. `warp.c` runs small programs with them: an `if`, a loop with different numbers of rounds, and both nested. The tests also check how many instructions the warp needed, and how high the stack became.
3. **Lines.** Write `coalesce` in `memory.c`.
4. **Warps.** Write `slots.c`: how many fit, how many are needed, and who is next.
5. **The trip.** Write `offload.c`: the times of the CPU and the GPU, and the size from which the GPU wins.
6. **Without points.** If you have a Mac: change `extra/kernels.metal` and run `extra/gpu.m`. How does the time of `branch` change if the threads alternate, but both ways contain the same instructions with different numbers? Can you write it without a branch?

<details><summary>Hints</summary>

- Stack: draw it on paper for Figure 40.6 first.
- `split`: handle the two cases "all jump" and "nobody jumps" first.
- A loop is a branch whose join is the instruction behind it. Threads that are finished go to the join at once: an empty way.
- `warps_held`: calculate the number of *blocks* for each limit, take the smallest, and multiply at the end.
- `break_even`: the start is paid once. How much does each job save? If it saves nothing, the answer is 0.

</details>

## Quiz 40

Allow 60 minutes, on paper, without a computer. Questions 9 to 12 are of the kind that a graduate course asks.

1. What do the 32 threads of a warp share, and what does each have for itself?
2. A warp executes 12 instructions between two loads, and a load takes 468 cycles. How many warps are needed? Which part of the core is used with 24?
3. An `if` with 30 instructions and an `else` with 50. In a warp, one thread goes one way, and 31 go the other. How many instructions does the warp execute? What if you sort the threads?
4. Thread *i* of a warp reads `a[i * 4]` with elements of 4 bytes. How many lines of 128 bytes? Which part of the bytes is useful?
5. Why may a program not assume that block 0 is executed before block 1?
6. A GPU reads 400 GB per second and calculates 13 trillion operations per second. How many operations per byte does a kernel need to use the arithmetic fully?
7. A call costs 150 µs. The CPU needs 1 ns per element, the GPU 0.1 ns. From how many elements is the GPU faster?
8. "This GPU has 10,000 cores, so it is 1,000 times as fast as my 10-core CPU." Name two errors.
9. **Occupancy.** A core has 65,536 registers of 32 bits and room for 64 warps. A kernel uses 72 registers per thread and blocks of 256 threads. It executes 10 instructions between two loads, and a load takes 400 cycles. (a) How many warps fit, and which part of the core is used? (b) The compiler offers a version with 48 registers and the same instructions. What is the result? (c) Another version needs 64 registers, but it stores some values in the memory, so that there are only 7 instructions between two loads. Is it better than (a)? (d) What else could the programmer change to improve (a)?
10. **A language model.** 70 billion weights of 2 bytes, GPUs with 80 GB, 3 TB per second, and 1,000 trillion operations per second. (a) How many GPUs are needed at least? The first half of the layers lies on the first GPU, the second half on the second one, and a token goes through them one after another. How many tokens per second does one user get? (b) 32 users in a batch, calculated together. Ignore the KV cache for now. How many tokens per second altogether? Check that the arithmetic is not the limit. (c) While the first GPU works, the second one is idle, and the other way round. How do you use this? (d) Each conversation needs 1 GB for its KV cache. How many fit? It is also read for each token. How many tokens per second does this give? With how many users would the arithmetic be the limit?
11. **A lock in a warp.** Look at the program with `atomic_exchange` in Section 40.3, on a GPU with a stack of entries. (a) Write down the stack after thread 2 of 8 has got the lock and the others have not. (b) Why does nothing move any more? (c) A colleague suggests: "Let the threads that leave the loop run first." Does this help? What does it break? (d) Write the update "add x to the sum" without a lock.
12. **A photo service.** One CPU core needs 4 ms per picture, and the server has 64 cores. A GPU needs 0.1 ms per picture, plus 12 MB of copies there and back together, over a link with 25 GB per second, plus 0.2 ms per call. (a) How long does one picture take on the GPU, and how many pictures per second is that, one after another? (b) How many per second with 64 pictures per call? What is the limit now? (c) And if the pictures are copied as compressed files with 0.5 MB, and unpacked on the GPU at no extra cost? (d) Compare with the CPU cores. What do you recommend, and what would you measure first?

<details><summary>Answers</summary>

1. The program counter (in the simple model), the instruction, and the place in the core. Each has its own registers, its own number, and its own bit in the mask.
2. (12 + 468) / 12 = 40. 24 × 12 / 480 = 60%.
3. 80, both ways. Sorted: 30 or 50, depending on the warp.
4. 32 × 16 bytes = 512 bytes: 4 lines. A quarter.
5. The hardware gives the blocks to the cores as places become free, and in any order. This freedom lets the program run on GPUs of any size.
6. 13,000 / 400 = 32.5.
7. 150,000 ns / 0.9 ns = 166,667, so from 166,667 elements on.
8. The 10,000 "cores" are arithmetic units, and those of the CPU have to be counted, too: each core has several units with several lanes. They are slower, since the clock is lower. And many programs are limited by the memory, the copies, or branches.
9. (a) A block needs 256 × 72 = 18,432 registers. 3 blocks fit: 24 warps. 24 × 10 / 410 = 59%. (b) 12,288 registers per block, 5 blocks, 40 warps: 98%. (c) 4 blocks, 32 warps: 32 × 7 / 407 = 55%. It is worse, although more warps fit. And each thread executes more instructions. (d) Smaller blocks, if the program permits: with 64 threads per block, 14 blocks fit: 28 warps and 68%. Or fewer loads, for example with larger pieces per load, or values of 16 bits, two of which share a register.
10. (a) 140 GB, so two. 70 GB / 3 TB per second = 23.3 ms on each, one after another: 46.7 ms, so 21 tokens per second. (b) The same 46.7 ms for 32 tokens: 686 per second. Arithmetic: 2 × 70 × 10⁹ × 32 = 4.5 trillion operations, which take 4.5 ms. Not the limit. (c) Two batches: while the second GPU works on batch 1, the first one works on batch 2. This doubles the throughput, but not the speed for one user. (Or each layer is divided between both GPUs. Then one user gets up to twice the speed, but they must exchange data after each layer.) (d) 160 - 140 = 20 GB, so 20 conversations. The 32 users of (b) do not fit, and with two batches as in (c), each has only 10. The caches are read, too: 20 users read 140 + 20 = 160 GB, which takes 53 ms, so 375 tokens per second. If only the weights counted, the arithmetic would be the limit at 333 users. But with *B* users, the intensity is 140 *B* / (140 + *B*), and this stays below 140. So with 1 GB per user, the memory is *always* the limit: first its size, then its speed.
11. (a) From the bottom: {join after the loop, nowhere, all 8 threads}, {start of the loop, until the join, all but 2}. Thread 2 has no entry of its own: its way begins at the join. (b) The top entry runs in the loop forever, since the lock is never released. Thread 2 can only go on when the top entry is removed. (c) Not the order alone: the way of thread 2 begins at the join, so there is nothing to run. It helps only if thread 2 may go on *past* the join. Then it releases the lock, and this program ends. But then the threads no longer join after the loop, so the rest of the program is executed in small groups. And in other programs, it is the threads *in* the loop that must go on. Only a program counter per thread with a fair choice solves it in general. (d) `atomic_fetch_add(&sum, x)`. Or a sum per warp or block in the shared memory first, then one addition per block.
12. (a) 0.2 + 0.48 + 0.1 = 0.78 ms: 1,282 per second. (b) 0.2 + 64 × 0.58 = 37.3 ms: 1,715 per second. The copies take most of it. If copying and calculating happen at the same time, the copies alone are the limit: 2,083 per second. (c) 0.02 ms per copy: 0.2 + 64 × 0.12 = 7.9 ms, 8,122 per second. (d) 64 / 4 ms = 16,000 per second. The CPU cores win, even against (c). The GPU is worth it only if it is cheaper than the cores that it replaces, if these have something else to do, or if the network that follows runs on the GPU anyway. Measure first: is the CPU number true with all 64 cores at once (Section 44.3), and how large are the pictures really?

</details>

If you missed question 1, 5, or 8, go back to Section 40.1; 2 or 9: 40.2; 3 or 11: 40.3; 4: 40.4; 6, 7, or 12: 40.5; 10: 40.6.

## Key terms

| Term | 中文 | Meaning |
|---|---|---|
| kernel (GPU) | 核心函式 | the program that every thread of a call executes |
| warp, wavefront | 執行緒束 | threads that share a program counter, mostly 32 |
| block, threadgroup | 執行緒區塊 | threads that run on the same core and share a memory |
| SIMT | 單指令多執行緒 | vector hardware, written as a program for one thread |
| divergence | 分歧 | the threads of a warp go different ways |
| join, reconvergence point | 重新匯合點 | the instruction where all ways meet again |
| occupancy | 佔用率 | how many warps a core holds |
| coalescing | 合併存取 | one request for several threads with the same line |
| shared memory | 共享記憶體 | a small memory in the core, managed by the program |
| HBM | 高頻寬記憶體 | stacked memory next to the processor |
| scan, prefix sum | 前綴和 | each element becomes the sum of all up to it |
| tensor core | 張量核心 | a unit that multiplies small matrices |

## References

1. Wen-mei W. Hwu, David B. Kirk, and Izzat El Hajj, *Programming Massively Parallel Processors: A Hands-on Approach*, 4th ed., Morgan Kaufmann, 2023. Chapter 4, "Compute Architecture and Scheduling", pp. 69–92; Chapter 5, "Memory Architecture and Data Locality", pp. 93–122; Chapter 6, "Performance Considerations", pp. 123–147.
2. Vijay Nagarajan, Daniel J. Sorin, Mark D. Hill, and David A. Wood, *A Primer on Memory Consistency and Cache Coherence*, 2nd ed., Morgan & Claypool, 2020. Chapter 10, "Consistency and Coherence for Heterogeneous Systems", pp. 211–247. For coherence and scopes.
3. Apple, [*Metal Shading Language Specification*](https://developer.apple.com/metal/Metal-Shading-Language-Specification.pdf).
4. Erik Lindholm, John Nickolls, Stuart Oberman, and John Montrym, "NVIDIA Tesla: A Unified Graphics and Computing Architecture", *IEEE Micro* 28(2), 2008, pp. 39–55. [doi:10.1109/mm.2008.31](https://doi.org/10.1109/mm.2008.31). Worth reading in full. The first GPU of this kind, by its designers. An SM then had 24 warps and 8 units.
5. Victor W. Lee, Changkyu Kim, Jatin Chhugani, Michael Deisher, Daehyun Kim, Anthony D. Nguyen, and others, "Debunking the 100X GPU vs. CPU Myth: An Evaluation of Throughput Computing on CPU and GPU", *ISCA 2010*, pp. 451–460. [doi:10.1145/1815961.1816021](https://doi.org/10.1145/1815961.1816021). Worth reading in full. How to compare. The machines are from 2008 and 2009, and the authors worked for Intel.
6. Wilson W. L. Fung, Ivan Sham, George Yuan, and Tor M. Aamodt, "Dynamic Warp Formation and Scheduling for Efficient GPU Control Flow", *MICRO 2007*, pp. 407–420. [doi:10.1109/micro.2007.30](https://doi.org/10.1109/micro.2007.30). Worth reading in full. Divergence, the stack, and new warps. Everything in it was simulated.
7. Timothy G. Rogers, Mike O'Connor, and Tor M. Aamodt, "Cache-Conscious Wavefront Scheduling", *MICRO 2012*, pp. 72–83. [doi:10.1109/micro.2012.16](https://doi.org/10.1109/micro.2012.16).
8. NVIDIA, *NVIDIA Tesla V100 GPU Architecture*, white paper, 2017. The four parts of an SM are described there.
9. NVIDIA, *NVIDIA H100 Tensor Core GPU Architecture*, white paper, 2022.
10. Guy E. Blelloch, ["Prefix Sums and Their Applications"](https://www.cs.cmu.edu/~scandal/papers/CMU-CS-90-190.html), Technical Report CMU-CS-90-190, Carnegie Mellon University, 1990.
