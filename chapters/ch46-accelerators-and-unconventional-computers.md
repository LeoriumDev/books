# Chapter 46. Accelerators and unconventional computers

One thread on a laptop multiplies two matrices with 1,024 rows and columns. With the best loop that we could write, using all vector units of the core, it takes 21 milliseconds. With a library of the manufacturer, it takes 1.4. It is the same thread, the same result, and the same chip. But the library does not calculate in the core at all. It sends the work to another machine, a few millimeters away, that can do almost nothing *except* multiply matrices.

This chapter is about such machines. They are 10 or 100 times better at one thing, and useless for everything else. When does this pay? How does one build one? And why are most ideas for new computers failures, although their arithmetic is right?

By the end of this chapter, you can:

- calculate where the energy of a computation goes, and what a special machine saves
- run a neural network with integers of 8 bits, and say when this fails
- follow a value through a systolic array, cycle by cycle
- judge an accelerator by its memory, its deadline, and its software, not by its peak
- choose which data stay and which move, and plan how a large matrix is cut
- say what an NPU is for, and what its "TOPS" tell you and what they hide
- separate what a program calculates from the order in which it does so
- decide whether a chip of one's own is worth its price
- explain what analog, brain-like, and quantum computers promise, and what limits them

You need Chapters 1, 5, and 27. The comparisons with GPUs (Chapter 40) and with rooflines (Section 44.3) help, but each is explained again in a sentence.

## 46.1 The price of being general

### Where the energy goes

The inner loop of a matrix multiplication loads two numbers, multiplies them, and adds the product to a sum. We call the last two steps a **MAC** (*multiply-accumulate*). On a simple processor, this takes at least four instructions of about 70 pJ each (Section 1.8). What does the arithmetic itself need?

**Table 46.1** Energy of single operations. The numbers for 45 nm are from Mark Horowitz (2014), those for 7 nm from Norman Jouppi and others at Google (2021).

| operation | 45 nm | 7 nm | better by |
|---|---|---|---|
| add, 8-bit integer | 0.03 pJ | 0.007 pJ | 4.3 |
| add, 32-bit integer | 0.1 pJ | 0.03 pJ | 3.3 |
| multiply, 8-bit integer | 0.2 pJ | 0.07 pJ | 2.9 |
| multiply, 32-bit `float` | 3.7 pJ | 1.31 pJ | 2.8 |
| read 64 bits, SRAM of 8 KB | 10 pJ | 7.5 pJ | 1.3 |
| read 64 bits, SRAM of 32 KB | 20 pJ | 8.5 pJ | 2.4 |

A MAC with 8-bit integers and a 32-bit sum needs 0.2 + 0.1 = 0.3 pJ. The four instructions need 280. So about one part in a thousand of the energy is the calculation that we wanted. The rest pays for *not knowing what comes next*: fetching instructions, decoding them, reading registers, checking the cache. Figure 46.1 shows both to scale.

<figure>
<img src="../figures/fig46-1.svg" width="680" alt="Four squares for the four instructions of a multiply-accumulate: load, load, multiply, add. The area is the energy, 70 picojoules each. In the third square, a tiny colored square of 0.2 picojoules is the multiplication itself, in the fourth one, 0.1 picojoules is the addition.">
<figcaption><b>Figure 46.1</b> One MAC on a simple processor of 45 nm, with 8-bit integers and a 32-bit sum. The areas are to scale.</figcaption>
</figure>

The last column says something else. In ten years, arithmetic became about three to four times cheaper. Small memories improved less, by 1.3 to 2.4, and wires by less than 2. DRAM improved by 6.3, but only because it moved closer: it is now stacked beside the chip (HBM, Section 30.3). It still costs hundreds of times as much as an addition. So **moving data remains the problem, and the distance decides the price.** An accelerator is not a chip with fast arithmetic. It is a chip that moves less.

### Five rules

John Hennessy and David Patterson studied four such machines, called **domain-specific architectures**, and found the same five decisions in them:

1. **Own memories instead of caches.** The program knows exactly which data come next. So it copies them itself into a plain SRAM. A cache with two ways needs 2.5 times as much energy for the same work, for its tags and for reading ways in vain.
2. **Transistors for arithmetic, not for guessing.** No branch prediction, no out-of-order execution.
3. **The simplest kind of parallelism that fits.** If thousands of values get the same treatment, one instruction for all of them is enough.
4. **Numbers no larger than necessary.** Integers of 8 bits instead of 32 need a tenth of the energy, and a quarter of the memory traffic.
5. **A language for the domain.** Nobody writes the instructions by hand. Programs in PyTorch or TensorFlow say "multiply these matrices", and a compiler does the rest.

You know an older example of all this. A GPU was such a machine for triangles, before it became general enough for other work.

### Why neural networks

Accelerators exist for video, for encryption, for network packets, and for search. But the largest ones calculate neural networks. The reason is in the kind of work:

- One **layer** of a network takes a list of values *x*, multiplies it by a matrix of *weights*, adds a constant to each result (the *bias*), and applies a simple function, for example $\max(0, y)$, called **ReLU**. Then comes the next layer.
- So more than 90% of the work is *one* operation.
- It has no branches, and the order of all memory accesses is known before the start.
- Small errors do no harm. The result is a guess anyway.

*Training* finds the weights. It needs exact numbers and runs for weeks. *Inference* uses the finished network. It has a deadline, since somebody is waiting. The two need different machines, or at least different settings.

### Check yourself

1. A processor executes a MAC with 280 pJ. A vector unit does 16 at once with the same four instructions, and each lane needs 1 pJ more for registers and arithmetic. What does one MAC cost? What remains to be saved, compared with 0.3 pJ?
2. Which of the five rules does a cache violate, and why does a general processor have one nevertheless?
3. A program spends 40% of its time with matrices. A new accelerator does them 100 times as fast. How much faster is the program?

<details><summary>Answers</summary>

1. 280 / 16 + 1 = 18.5 pJ, 15 times better. A factor of about 60 remains. It goes mostly into reading and writing registers and caches.
2. The first one. A general processor does not know the program beforehand. The cache guesses what will be needed, and that works for programs that nobody has prepared.
3. 1 / (0.6 + 0.004) = 1.66 times (Amdahl's law). Accelerators are worth it only for programs that consist of almost nothing else.

</details>

## 46.2 A network with small numbers

### Scale and zero

Section 5.8 introduced **quantization**: an integer *q* stands for the number $s \cdot q$, with one scale *s* for a whole group. Weights lie on both sides of 0, so -127 to 127 fits them. But the values between the layers often do not. After ReLU, they are never negative, and half of the range would be wasted. So one uses 0 to 255 and allows a shift, the **zero point** *z*:

$$x = s \cdot (q - z)$$

*Example.* The values lie between -1.00 and 1.55. The range is 2.55 wide, so *s* = 2.55 / 255 = 0.01. The number 0 becomes *z* = 100. Then 1.0 becomes 200, and -1.0 becomes 0.

The zero must be hit *exactly*. Zeros are everywhere: at the edge of a picture, behind the end of a sentence, and after ReLU. If each of them had a small error in the same direction, a sum of a thousand would be clearly wrong. So one rounds *z* to an integer and lets the ends of the range move a little. Figure 46.2 shows the example, and what a range without a shift would waste.

<figure>
<img src="../figures/fig46-2.svg" width="680" alt="Above: values from 0 to 2.55 without a shift, on integers from -127 to 127. The left half is never used, and a step is about 0.02. Below: values from -1.00 to 1.55 with zero point 100 on integers from 0 to 255. -1 becomes 0, 0 becomes 100, 1 becomes 200, and 1.55 becomes 255. A step is 0.01.">
<figcaption><b>Figure 46.2</b> Two ways to use 8 bits. Each strip is the whole range of integers. Without a shift, values that are never negative waste half of it. With a zero point, any range fills all of it.</figcaption>
</figure>

### A layer with integers only

One result of a layer is $y = b + \sum w_i x_i$. We put in the integers:

$$y = s_w s_x \left( B + \sum_i W_i (X_i - z_x) \right)$$

*B* is the bias, stored beforehand as an integer in the unit $s_w s_x$. The parentheses contain only integers. A product needs 16 bits, and the sum gets 32. The largest product is 127 · 255 = 32,385, so a sum of 66,000 of them always fits.

But *y* is to become an 8-bit number again, with its own scale $s_y$. So we must multiply by

$$M = \frac{s_w s_x}{s_y}$$

*M* is a fraction, typically around 0.001, but the machine has no floating point. The trick: *M* is a constant. We write it beforehand as an integer *m* divided by a power of 2.

*Example.* *M* = 0.001. Multiply by 2 until it lies between 0.5 and 1: $0.001 \cdot 2^9 = 0.512$. Times $2^{31}$, this is 1,099,511,628. So $M \approx 1{,}099{,}511{,}628 / 2^{40}$. The machine multiplies the sum by this integer (64 bits for the product), adds $2^{39}$ for rounding, and shifts right by 40. An integer multiplication and a shift replace the `float`.

At the end, add $z_y$, and cut off everything below 0 and above 255. If $z_y$ is 0, this cut *is* ReLU. It costs nothing.

There is one more saving. In $\sum W_i (X_i - z_x)$, one would need a subtraction for each value. But it is equal to $\sum W_i X_i - z_x \sum W_i$, and the second part does not depend on the input. It is calculated once and put into *B*. This is why weights usually have *no* zero point: otherwise a sum over the *inputs* would be left, which must be calculated again each time.

### How many bits?

We trained a small network that reads digits (64 pixels, 32 values in the middle, 10 results) with `float`. The pictures are moved, faded, and full of noise. Then we rounded the weights and the values in the middle to fewer and fewer bits.

**Table 46.2** Correct answers for 100,000 new pictures, in %

| bits | one scale per matrix | one scale per row |
|---|---|---|
| 32 (`float`) | 98.83 | |
| 8 | 98.82 | 98.82 |
| 6 | 98.70 | 98.78 |
| 5 | 98.43 | 98.59 |
| 4 | 95.80 | 98.04 |
| 3 | 75.55 | 87.78 |
| 2 | 14.75 | 38.12 |

With 8 bits, nothing is lost. This is typical, but not guaranteed. The loss comes suddenly, between 5 and 3 bits, and it comes later with a scale for each *row*. Why? One row may have small weights and another large ones. With a common scale, the small ones get only a few of the 255 steps.

To see how bad this can become, we changed the network without changing it. We multiplied all weights of one row by 50, and divided the weights that use its result by 50. Because of ReLU, *exactly* the same function remains, and with `float`, 98.83% are correct as before. First we round only the weights to 8 bits, and the values stay `float`. With one scale per matrix, 97.95% are correct: the errors have nearly doubled. With one scale per row, it is 98.78%. Then we round the values to 8 bits, too. Now even one scale per row gives only 98.27%. The result of the changed row is 50 times larger than before, and all 32 values share one scale. So the other 31 values get only a few steps. A scale per row helps the weights, but not the values.

Two networks that are equal on paper can behave differently. Tools for quantization look for such rows and undo them.

In large language models, single values are much larger than all others, and they are important. So their values usually stay at 8 bits or more, or in a floating-point format, and only the *weights* go down to 4 bits, with one scale for each small group of 32 or 128.

<div class="side">
**When it does not work.** Three ways out: leave the sensitive layers (often the first and the last) at 16 bits; choose the range not by the largest value but by a value that 99.9% do not exceed; or train the network with rounding from the beginning, so that it learns to live with it.
</div>

Google learned a lesson about this. Its first accelerator could *only* do integers. The developers of the applications had said that 1% less quality was acceptable. When the chip arrived, the networks had become so good that 1% was not acceptable anymore. Bringing the quality back could take months. All later chips can also do `bfloat16`. The authors' rule: *offer* small numbers, but do not demand them.

### Check yourself

1. The values of a layer lie between 0.5 and 5.1. What are the scale and the zero point? (Think of the exact zero.)
2. *M* = 0.3. Write it as an integer from $2^{30}$ to $2^{31}$ and a shift. (Leave the integer as a product.)
3. A row has the weights 0.01, -0.02, and 0.015. The matrix contains one weight of 2.54. What happens to the row with one scale for the matrix? And with its own?

<details><summary>Answers</summary>

1. The range must contain 0, so it is 0 to 5.1: *s* = 0.02, *z* = 0.
2. 0.3 · 2 = 0.6 lies between 0.5 and 1. So the integer is $0.6 \cdot 2^{31}$ (rounded: 1,288,490,189), and the shift is 32.
3. *s* = 2.54 / 127 = 0.02. The weights become 0.5, -1, and 0.75, rounded 1, -1, 1: nearly nothing is left of them. With its own scale of 0.02 / 127, they become 64 (63.5), -127, and 95.

</details>

## 46.3 The systolic array

### Thousands of multipliers, few wires

A chip has room for 65,536 multipliers with 8 bits. How do they get their numbers? If each one reads its inputs from a memory, one needs 131,072 bytes per cycle, and we are back at the problem of moving data.

H. T. Kung and Charles Leiserson had an answer in 1978: let each number, once it has been read, be used *many times*, by handing it from neighbor to neighbor. As blood is pumped through the body in waves, data are pumped through the chip. Hence the name **systolic array**.

<figure>
<img src="../figures/fig46-3.svg" width="680" alt="Three rows and three columns of cells. Each cell holds a weight. Values x0, x1, x2 enter from the left, each row one cycle later than the one above. Sums leave at the bottom, each column one cycle later.">
<figcaption><b>Figure 46.3</b> A systolic array for 3 inputs and 3 results. The weights stay. Values move to the right, sums move down.</figcaption>
</figure>

Each cell keeps one weight. In each cycle, it

1. takes a value from the left and a sum from above,
2. calculates sum + weight × value,
3. and gives the value to the right and the new sum down, for the next cycle.

There is no address, no instruction, and no register file. All wires go only to the direct neighbor, so they are short, and the clock can be fast.

### Follow it

Careful: in Section 46.2, each *row* of the matrix gave one result. In the array, each *column* gives one. So the matrix of a layer is loaded turned over: its row 0 goes into column 0 of the array.

Take 2 × 2 cells. The first row has the weights 1 and 2, the second row 3 and 4. The input is (5, 6). We expect 5·1 + 6·3 = 23 and 5·2 + 6·4 = 34.

**Table 46.3** The array, cycle by cycle

| cycle | first row, left | first row, right | second row, left | second row, right |
|---|---|---|---|---|
| 1 | 0 + 1·5 = 5 | | | |
| 2 | | 0 + 2·5 = 10 | 5 + 3·6 = **23** | |
| 3 | | | | 10 + 4·6 = **34** |

The 6 must *not* enter in cycle 1. The sum that it belongs to arrives in the second row only in cycle 2. So row *r* gets its value *r* cycles later than row 0. The inputs form a slope, and the results leave the array in the same way.

This looks slow: 3 cycles for 4 multiplications. But after cycle 1, the upper left cell is free, and the *next* input can enter immediately. Many inputs march through the array one behind the other, as in a pipeline.

<figure>
<img src="../figures/fig46-4.svg" width="680" alt="An array of 4 by 4 cells in the cycles 1, 2, 4, 6, and 9. Input 1 starts at the upper left cell and moves as a diagonal to the lower right. Inputs 2 and 3 follow behind it. Cycle 9 is the last one.">
<figcaption><b>Figure 46.4</b> Three inputs in an array of 4 × 4 cells. Each one is a diagonal wave. In the fourth cycle, most of the cells are busy.</figcaption>
</figure>

For *b* inputs and an array of *n* × *n* cells, the last result comes after

$$b + 2n - 2 \text{ cycles}$$

If *b* is much larger than *n*, nearly all cells calculate in every cycle. With *b* = 1, a 256 × 256 array needs 511 cycles, and each cell works in only one of them: 0.2%. **A systolic array needs batches.**

### What it saves

One value is read once and used in all *n* columns. One weight is loaded once and used for *b* inputs. We can calculate the energy per MAC from the numbers of 45 nm. Reading a byte from a large SRAM on the chip costs 12.5 pJ, from DRAM 160 pJ. A result has 4 bytes, and *n* is 256:

**Table 46.4** Energy per MAC in pJ

| | *b* = 1 | *b* = 200 | *b* = 1,350 |
|---|---|---|---|
| arithmetic | 0.30 | 0.30 | 0.30 |
| input and result, shared by 256 | 0.24 | 0.24 | 0.24 |
| weight from DRAM, shared by *b* | 160 | 0.80 | 0.12 |
| together | 160.5 | 1.34 | 0.66 |

(This leaves out the short wires and the registers in the cells.) With large batches, we are not far from the price of the arithmetic itself. With *b* = 1, the array saves nothing, and all of the energy goes into the weights.

### Check yourself

1. An array has 128 × 128 cells. How many cycles do 1,000 inputs take? What part of the cells × cycles is used?
2. Why do two neighboring rows not get their values at the same time?
3. Could one hand each value to all columns at once, over one long wire, instead of from cell to cell? What would one gain, and what would one lose?

<details><summary>Answers</summary>

1. 1,000 + 254 = 1,254 cycles. 1,000 / 1,254 = 80%.
2. The sum needs one cycle from one row to the next. The value must meet its own sum there, not that of the next input.
3. The *last* result would come sooner: after *b* + *n* - 1 cycles instead of *b* + 2*n* - 2. The first column gains nothing, since its sum must still pass all *n* rows. One also needs fewer registers. But the wire has to drive 256 cells and crosses the whole array, so the clock becomes slower (Section 25.2). Small arrays do this. Large ones do not.

</details>

## 46.4 A whole accelerator

### Google's first TPU

In 2013, Google calculated what would happen if everybody talked to their phone for three minutes a day: the recognition of speech alone would need twice as many data centers. Fifteen months after the start of the project, a chip was running in the data centers, the *Tensor Processing Unit* (TPU). The paper about it from 2017 is one of the most honest descriptions of an accelerator, because it also says what went wrong.

- A systolic array with 256 × 256 cells for 8-bit integers. At 700 MHz, this makes 65,536 · 2 · 0.7 GHz = 92 trillion operations per second (a MAC counts as two).
- 24 MiB of SRAM for the values, and 4 MiB for the sums of 32 bits.
- 8 GiB of DRAM for the weights, with 34 GB per second.
- About a dozen instructions. The five important ones: read values from the host, read weights, multiply, apply the function, write values back. One of them can run for thousands of cycles.
- No instruction counter, no branches, no caches. The host sends the instructions over PCIe. Control takes 2% of the area.

On average, it was 15 to 30 times as fast as a server processor or a GPU of the time, and did 30 to 80 times as much per watt.

Read such numbers with care. The 30 to 80 leaves out the power of the host. For whole servers, it was 17 to 34 times as much per watt as the CPU. And the CPU calculated with `float`. The authors themselves estimate that with 8-bit integers on the CPU, the 41 to 83 times against it would shrink to 12 to 24.

### The wrong bottleneck

And yet, it used only 23% of its cells on average. Why? Calculate how often each weight must be used so that the memory keeps up. The array does 46 trillion MACs per second, and the memory delivers 34 billion weights per second:

$$\frac{45.9 \times 10^{12}}{34 \times 10^{9}} = 1{,}350$$

Every weight must be used 1,350 times when it has been loaded. This is the corner of the **roofline** (Section 44.3): left of it, the memory decides, right of it the arithmetic.

<figure>
<img src="../figures/fig46-5.svg" width="680" alt="A roofline with logarithmic axes. It rises until 1,350 uses per weight and is flat at 92 trillion operations per second. MLP0: 200 uses, 12.3 trillion. MLP1: 168 uses, 9.7 trillion. LSTM0: 64 uses, 3.7 trillion. LSTM1: 96 uses, 2.8 trillion. CNN0: 2888 uses, 86 trillion. CNN1: 1750 uses, 14.1 trillion.">
<figcaption><b>Figure 46.5</b> The TPU of 2015 and six applications of Google. The line is calculated from two numbers, the points are measured. (Data: Hennessy and Patterson.)</figcaption>
</figure>

Four of the six applications lie under the slope, and they made up 90% of the work. Three of them reach 85 to 90% of the line, LSTM1 only 43%. For MLP0, the model says 34 · 200 · 2 = 13.6 trillion operations per second. 12.3 were measured. This is remarkable for a model that consists of one multiplication.

CNN1 shows the limit of the model. It uses each weight 1,750 times *on average*, so it should reach the flat part. But it gets only 15% of the peak. Four of its layers use each weight only 32 times and wait for the memory. Other layers are too narrow and fill only half of the cells. The average hides both.

The designers asked their model what they should have done:

- a faster clock: nearly no effect
- four times as many cells (512 × 512): *slower*
- the faster memory that GPUs had at that time: *3 times as fast*

Why slower? A matrix with 600 × 600 weights is cut into pieces of 256 × 256. One needs 3 × 3 = 9 pieces, and loading each takes 1.9 µs. With 512 × 512, there are 2 × 2 = 4 pieces, but each takes four times as long to load, *even the parts that are empty*. That is 17 against 31 µs. Figure 46.6 shows the two cuts.

<figure>
<img src="../figures/fig46-6.svg" width="680" alt="A matrix of 600 by 600 weights, cut into pieces. With 256 by 256 cells, there are 9 pieces, 1.9 microseconds each, together 17. With 512 by 512 cells, there are 4 pieces, 7.7 microseconds each, together 31. The empty part of the pieces, which is loaded as well, is much larger in the second case.">
<figcaption><b>Figure 46.6</b> 600 × 600 weights, cut for two arrays, to scale. A piece is loaded whole, also where it is empty.</figcaption>
</figure>

### Why not simply a larger batch?

If each weight must be used 1,350 times, let us collect 1,350 requests! But users are waiting. For MLP0, the answer had to come within 7 milliseconds, for 99% of the requests.

**Table 46.5** MLP0 with a deadline of 7 ms, for one chip (Jouppi and others, 2017)

| | batch | time for 99% | answers per second | part of its maximum |
|---|---|---|---|---|
| CPU | 16 | 7.2 ms | 5,482 | 42% |
| GPU | 16 | 6.7 ms | 13,461 | 37% |
| TPU | 200 | 7.0 ms | 225,000 | 80% |

The deadline hurts the CPU and the GPU more. They are built to be fast *on average*, with caches and guesses. The TPU does the same thing in the same time, always. Then one can plan close to the limit. For a service with a deadline, being predictable is a kind of speed.

A batch has two costs: the first request waits until the last one is there, and then all wait for the calculation of all. With *R* requests per second:

$$\text{time} = \frac{b - 1}{R} + \text{calculation}(b)$$

This also explains a paradox: a service with *few* users is more expensive per answer. They do not fill the batches.

### What became of it

**Table 46.6** Ten years of one family (Google's numbers)

| | TPU, 2015 | Ironwood, 2025 |
|---|---|---|
| numbers | 8-bit integers | 8 bits (FP8), `bfloat16` |
| operations per second | 92 trillion | 4,614 trillion |
| memory | 8 GiB | 192 GB |
| bytes per second | 34 billion | 7,370 billion |
| MACs per byte at the corner | 1,350 | 313 |
| chips that work together | 1 | up to 9,216 |

The arithmetic has grown by a factor of 50, the memory by a factor of 217. The designers had read their own paper. The memory is now HBM (Section 30.3), stacked beside the chip.

The last row shows the other change. Networks became larger than any chip, so today, an accelerator is a part of a *network* of accelerators. TPUs are connected directly with their neighbors as a three-dimensional torus (Section 45.5), and since 2020, switches with small mirrors change the light paths between racks, so that a broken rack can be replaced by another one.

### Check yourself

1. An accelerator has 128 × 128 cells at 1 GHz and a memory with 64 GB/s for weights of 1 byte. How often must each weight be used?
2. A layer uses each weight 64 times. How much of the peak can it reach on this machine? You may double the memory speed or the number of cells. Which one helps?
3. 20,000 requests come per second. A calculation takes 1 ms plus 20 µs per request. What is the time of the first request with a batch of 50?

<details><summary>Answers</summary>

1. 16.4 trillion MACs per second / 64 billion = 256 times.
2. 64 / 256 = 25%. The memory: then it is 50%. More cells change nothing.
3. 49 / 20,000 = 2.45 ms of waiting, plus 1 + 1 = 2 ms: 4.45 ms.

</details>

## 46.5 What stays and what moves

### Three choices

In the TPU, the weights stay, and values and sums move. This is called **weight-stationary**. But a matrix multiplication has three kinds of data, and each of them can be the one that stays.

<figure>
<img src="../figures/fig46-7.svg" width="680" alt="Three cells. Weights stay: the value passes from left to right, the sum from top to bottom. Sums stay: the value passes from left to right, the weight from top to bottom. Inputs stay: the weight passes from left to right, the sum from top to bottom.">
<figcaption><b>Figure 46.7</b> Three ways to do the same multiplications</figcaption>
</figure>

- **Weights stay**: good if each weight is used for many inputs. Bad for small batches.
- **Sums stay** (*output-stationary*): each cell collects one result, and weights and values stream past it. The sums have 32 bits and are read *and* written for each MAC, so it saves a lot not to move them. But weights must be delivered all the time.
- **Inputs stay**: for example, if one value meets many weights.

All three do the same work: for each input *t*, each row *r*, and each column *c*, `y[t][c] += x[t][r] * w[r][c]`. Two of the three loops are laid out over the cells, and the third runs in time.

| what stays | the cell stands for | time runs over |
|---|---|---|
| weight `w[r][c]` | *r* and *c* | the inputs *t* |
| sum `y[t][c]` | *t* and *c* | the rows *r* |
| input `x[t][r]` | *t* and *r* | the columns *c* |

What stays is the number that does *not* contain the index of time. If the sums stay, somebody must move them out at the end. This costs about *n* more cycles, or a second register in each cell.

None is always the best. Yu-Hsin Chen, Joel Emer, and Vivienne Sze calculated it for pictures (*Eyeriss*, 2016). They compared the energy of the places where a number can come from. If a MAC costs 1, then a read from the small memory *inside* of the cell costs 1, from a neighbor 2, from the large SRAM on the chip 6, and from DRAM 200. So the question is not which data move, but *how far*. They gave each cell a small memory of half a kilobyte and let it do a whole row of a picture. In their model, with the same area for all, this needed 1.4 to 2.5 times less energy than the other ways, for one network (*AlexNet*).

They also give the limit: this holds for *convolutions*, where a small filter slides over a picture and the same weights are used again and again. For plain matrix layers, they give a factor of 1.3 or more, and only for batches larger than 16. Ten years later, language models consist nearly completely of plain matrix layers (Section 40.6). A machine that is perfect for the networks of today can be the wrong one tomorrow.

### Cutting

Matrices do not fit the array, and data do not fit the SRAM. So somebody must cut them. It is blocking (Section 28.2), but here the *program* moves each block, and there is no cache that corrects a bad choice.

- **How large are the pieces?** Pieces that do not fill the array waste cells: 300 × 300 weights on 256 × 256 cells need four pieces and use 34% of them.
- **How do the weights get into the cells?** They use the way of the sums. In each cycle, a row of *n* weights enters at the top, and all rows move down by one. After *n* cycles, each weight is in its place. So loading takes at least *n* cycles, even with an infinitely fast memory. With a slow one, it takes *n*² bytes divided by the bytes per cycle.
- **What is loaded while the array calculates?** Each cell has *two* places for a weight. While one is used, the other one is filled. So one waits only for the slower of the two. (This is called *double buffering*.) Figure 46.8 shows the gain.
- **In which order?** If all pieces of one column follow each other, their sums can stay on the chip.

<figure>
<img src="../figures/fig46-8.svg" width="680" alt="Three pieces of 256 by 256 weights on the first TPU, batch 200. Loading a piece takes 1.9 microseconds, calculating with it 1.0. With one place per cell, loading and calculating take turns: 8.8 microseconds. With two places, the next piece is loaded while the array calculates: 6.8 microseconds.">
<figcaption><b>Figure 46.8</b> Three pieces with one place and with two places for a weight, calculated for the first TPU. With two places, only the last calculation is not covered by loading.</figcaption>
</figure>

The number of possible plans is huge: orders, sizes, levels of memory. Compilers for accelerators search among millions of them with a simple cost model. A good plan against a bad one, on the same hardware, can easily be a factor of 10.

### Zeros

Many numbers in networks are 0. After ReLU, often half of the values are. And in many older networks, one can set 80 or 90% of the weights to zero and train a little more, without loss. This is **sparsity**. Is it 10 times less work, then?

Song Han and others built a machine for this in 2016 (*EIE*). It stores only the weights that are not zero, each with 4 bits for the value (its place in a table of 16) and 4 bits for the distance to the previous one. For matrix layers with 4 to 25% of the weights left, the energy fell by orders of magnitude: mainly because the whole network then fit into *SRAM*, so that there was no DRAM access at all.

On a systolic array, a zero saves nothing. The wave marches on, and the cell multiplies by zero. If one leaves the zeros out, each row has a different length. Then one needs indices, buffers, and a way to distribute the work evenly. This costs area and energy, too. As a rule, it pays only when far more than half are zeros.

Real chips look for a middle way:

- *Skip the energy, not the time*: if the value is 0, the multiplier is not clocked.
- *Sparsity with a pattern*: at least two of four neighboring weights are zero. Then each stored weight needs only 2 bits for its place in the group, and each cell has the same amount of work. NVIDIA's GPUs have offered this since 2020.
- *Large zeros*: leave out whole parts of the network. Many language models have a number of "experts", of which only a few are used for each word. The hardware sees normal, dense matrices, only fewer of them.

### Check yourself

1. A layer has 1,000 × 1,000 weights, and only *one* input at a time. Which data should stay? What limits the speed?
2. 1,000 × 100 weights on 256 × 256 cells: how many pieces, and what part of the cells holds a weight?
3. A format stores each weight that is not zero with 8 bits, and another 8 bits for its position. From which share of zeros on is it smaller than the full matrix with 8 bits?

<details><summary>Answers</summary>

1. Each weight is used once, so keeping weights in place brings nothing. Let the sums stay. The speed is limited by the memory for the weights.
2. 4 × 1 = 4 pieces. 100,000 / (4 · 65,536) = 38%.
3. From one half on. With exactly half, it is equally large. (And the calculation has become more complicated.)

</details>

## 46.6 Software, money, and time

### The machine beside the core

An accelerator need not be a separate chip. We come back to the laptop of the introduction:

**Table 46.7** One thread, two matrices of 1,024 × 1,024 `float`, Apple M3 Max, best of several runs

| | time | MACs per second |
|---|---|---|
| three plain loops, made fast by the compiler | 73 ms | 15 billion |
| our best loop: vectors, blocks, 24 registers | 21 ms | 51 billion |
| Apple's library | 1.4 ms | 768 billion |

A core of this chip has four vector units for four `float` each. At 4.05 GHz, this makes 65 billion MACs per second at most. So the library *cannot* be running on them. It uses a matrix unit that the cores of a group share. Apple does not document it, but tells you to call the library. The idea is standard now: Intel's server processors have had *AMX* since 2023, with registers of 1 KB and one instruction that multiplies two such tiles, and Arm has defined *SME*. RISC-V is working on several such extensions.

What is gained by having it inside? The way there takes nanoseconds, not microseconds as over PCIe. So even small matrices are worth the trip. And no new driver, memory, or programming model is needed.

### The NPU

Nearly every new phone and laptop has a unit called **NPU** (*neural processing unit*). Apple calls its own the Neural Engine. The name says what it is *for*, not how it is built. In principle, it is what this chapter describes: many cells for MACs with small numbers, an SRAM that the program fills itself, and a compiler that plans everything. The TPU is such a machine for a building, and the NPU one for a battery.

Why is it there, although the laptop has a GPU? Because of the energy, not the speed. The GPU is often faster at its peak. But a program that removes noise during a video call runs for an hour. It needs little work per second, and it should not wake the GPU for it.

The advertisement counts **TOPS**, trillions of operations per second. A MAC counts as *two* operations. Microsoft asks for 40 TOPS in a laptop with the name "Copilot+". Qualcomm's Snapdragon X Elite offers 45, with a memory of 135 GB/s. Let us calculate the corner of the roofline (Section 46.4): 45 trillion / 135 billion = 333 operations per byte. Now take a language model with 8 billion weights of 4 bits, so 4 GB, which writes one word after the other (Section 40.6):

- For each word (or part of a word), all 4 GB are read once. So at most 135 / 4 = 34 words per second.
- This is 16 billion operations per word, or 0.54 TOPS. **It uses 1.2% of the peak.** An NPU with 90 TOPS would write exactly as fast.
- *Reading* your question is different. All its words are known, so they are calculated together, and the weights are used many times. Here the 45 TOPS count: up to 2,800 words per second.

<figure>
<img src="../figures/fig46-9.svg" width="680" alt="A roofline with logarithmic axes for an NPU with 45 trillion operations per second and 135 gigabytes per second. The corner is at 333 operations per byte. Writing words lies at 4 operations per byte and reaches 0.54 trillion. Reading a question of 1,000 words lies far to the right, under the flat part.">
<figcaption><b>Figure 46.9</b> The roofline of a laptop's NPU with 45 TOPS and 135 GB/s. The same model lies at two very different places.</figcaption>
</figure>

So TOPS say how long you wait for the *first* word, and the memory says how fast the others come. (These are upper limits, not measurements.)

Apple's own tests show both halves. The M5 of 2025 got units for matrices in each core of its GPU, and its memory is 1.28 times as fast as that of the M4: 153 instead of 120 GB/s. With six language models, the first word came 3.3 to 4.1 times as early. The words after it came only 1.19 to 1.27 times as fast.

How do you program it? On an Apple computer, not directly. You give a network to the library *Core ML*, and it decides which parts run on the CPU, the GPU, or the Neural Engine. The form of the network matters. In 2022, Apple showed a network that judges sentences (*DistilBERT*, on an iPhone 13). It became up to 10 times as fast and needed 14 times less memory after it was rewritten for the Neural Engine: with another order of the data, large tables cut into pieces, and fewer copies. The weights stayed the same. The next part is about exactly this kind of change.

### What, and in which order

The fifth rule asked for a language for the domain, a **DSL** (*domain-specific language*). It can say less than C, and this is its strength. You know some already: SQL says which rows of a table you want, and not how to find them. What does such a language bring for speed?

Our example blurs a picture. Each point becomes the average of nine: first of three neighbors in its row (*across*), then of three such results below each other (*down*). We wrote a tiny language for it. The **algorithm** says *what* each point is:

```python
"across": ("in",     [(0, -1), (0, 0), (0, 1)]),  # (rows down, columns right)
"down":   ("across", [(-1, 0), (0, 0), (1, 0)]),
```

It says nothing about loops, memory, or threads. A **schedule** says in which *order* the points are calculated, and where the results in between are kept. The program turns both into C code:

- *root*: calculate "across" for the whole picture, and then "down". Simple, but the picture in between has 100 MB, and no cache holds it.
- *inline*: calculate "across" again at each point where it is needed. Nothing is stored, but this stage is done three times.
- *ring*: go row by row, and keep only the last three rows of "across", 48 KB. They stay in the L1 cache.

<figure>
<img src="../figures/fig46-10.svg" width="680" alt="Three schedules at the moment when row 5 of the result is being calculated. Root keeps all eight rows of the first stage. Inline keeps none and calculates nine points anew for each result. Ring keeps only rows 4, 5, and 6.">
<figcaption><b>Figure 46.10</b> Three schedules in the middle of their work. Color: results of "across" that are being kept.</figcaption>
</figure>

**Table 46.8** One algorithm, four schedules. A picture with 50 million points of 16 bits, Apple M3 Max, best of 15 runs

| schedule | time |
|---|---|
| inline | 12.4 ms |
| root | 9.2 ms |
| ring | 7.4 ms |
| ring, 12 threads | 1.2 ms |

All four pictures are the same, bit by bit. *Inline* stores nothing, but it does the most arithmetic, and this costs more here than the way to memory. The better order alone brings a factor of 1.7 (12.4 / 7.4), and twelve threads another 6. Together, this is a factor of 10, and the difference in our language is *one word and one number*. In C, it is another program each time, with new loops and new chances for errors at the edges. A C compiler does not do this for you. It would have to prove that nobody else looks at the picture in between, and then to invent the ring.

This idea comes from **Halide** (Jonathan Ragan-Kelley and others, 2013), a language for pictures that is used in products today. Its promise: *a schedule can make a program slow, but not wrong.* So one can try schedules without fear, by hand or with a search. In their paper, one filter for photos needed 52 lines instead of 262 lines of C++ by an expert, and it ran 1.7 times as fast. The search for good schedules took from hours to two days, and sometimes it got stuck and had to be started again.

Neural networks work the same way. PyTorch describes *what* each layer calculates. A compiler such as **TVM** or XLA decides the rest. Its most important step is called **fusion**: if a layer is followed by a ReLU, do both in one loop, so that the values between them never go to memory. This is our *ring* and *inline* again. And as in Section 17.1, a layer in the middle saves work: many languages above, many machines below, and one common form between them.

What does a DSL cost? What the domain does not contain, one cannot say. Someone must build the compiler, the debugger, and the documentation. And if the search finds a bad schedule, the user needs to understand the machine after all. That is what this book is for.

### Software decides

Three generations after the first TPU, its designers wrote down ten lessons (Jouppi and others, 2021). The most important ones are not about circuits:

- **The compiler makes the machine.** In 20 months, on the *same* chips, better compilers made training programs 2.2 times as fast on TPUs and 1.8 times on GPUs. A new design that throws away the old compiler starts that race from zero.
- **Compatible for the compiler, not for the binary.** Each generation has new instructions, and programs are compiled again. So the hardware can change freely. This works because all programs are written in a few high-level languages.
- **Count the total cost.** The price of the chip is one part. Power and cooling for three years are the other. Making the clock 1.5 times as fast cost 2.6 times as much power on one chip of a competitor.
- **The networks grow by a factor of 1.5 per year.** A chip often takes two years to design and is used for at least three. So one must build it for networks that do not exist yet.
- **Many models on one chip.** Developers want to switch in less than 100 µs. Loading the weights over PCIe takes more than 10 ms. So the chip needs a large memory of its own, not only SRAM.

This explains why many companies with excellent arithmetic have failed. A customer does not buy operations per second. They buy *their network, running tomorrow*. NVIDIA has been working on its libraries since 2007. Who competes must be much better, not a little.

### Reading an advertisement

"400 trillion operations per second at 10 watts!" Ask:

1. With which numbers? Four bits, eight, or sixteen?
2. Do zeros count? With 2-of-4 sparsity, companies like to print the double number.
3. How many bytes per second does the memory have? Calculate the corner.
4. With which batch, and with which deadline?
5. Measured on a whole network, or multiplied from the number of cells? **MLPerf** is a set of whole networks with a required quality and rules. If a company did not submit results, ask why.
6. For the chip alone, or with memory, host, and cooling?

### When is it worth it?

A chip of one's own costs money before the first one exists (Section 25.6): design, checking, masks, and above all, software. This is the **NRE**. Afterward, each piece is cheaper. It pays from this number of pieces on:

$$\text{pieces} = \frac{\text{NRE}}{\text{price bought} - \text{price built}}$$

*Example.* NRE \$50 million, 2,000 instead of 7,000 dollars per piece: 10,000 pieces. For a company with a million servers, this is little. For everyone else, it is a lot. That is why the largest chips of this kind come from operators of data centers. Figure 46.11 shows the example.

<figure>
<img src="../figures/fig46-11.svg" width="680" alt="Total cost in millions of dollars against the number of pieces. Bought pieces cost 7,000 dollars each, so the line begins at 0. Own pieces cost 2,000 each, but the line begins at 50 million. The lines meet at 10,000 pieces and 70 million.">
<figcaption><b>Figure 46.11</b> The example in numbers. The own chip begins with a debt of 50 million dollars, but each piece adds less.</figcaption>
</figure>

Between the two lies the **FPGA** (Section 25.3). Microsoft tried it in 1,632 servers and then put one into most of its new servers (*Catapult*). It computed the order of the search results, with 1.95 times the throughput at the same deadline. Later, the same chips took over network traffic and encryption. An FPGA is slower and needs more energy than a chip of one's own, but it can be *changed*. If the algorithm changes each year, this is worth more than speed.

At the other end are chips with milliwatts, for example in headphones. Google published such a design in 2025, *Coral NPU*, with open source code: a small RISC-V core that controls a vector unit and a matrix unit. The rules are the same, but the numbers are different. Many such chips have no DRAM. Coral NPU itself has only 8 KB for instructions and 32 KB for data next to the core, and a bus to a larger memory outside. So the network must be small, the batch is always 1, and most of the time, the chip should *sleep*. A tiny network listens for a word and wakes the larger one.

### Check yourself

1. Why does a matrix unit in the processor help a program that multiplies many matrices of 32 × 32, although a GPU has 20 times the peak?
2. A laptop's NPU has 50 TOPS, the memory 100 GB/s. A model has 2 billion weights of 8 bits. How many words per second can it write at most, and what would a second NPU bring?
3. In Table 46.8, *inline* does the most arithmetic and stores nothing. For which pictures or stages could it still be the best schedule?
4. A startup claims: "Our chip is 3 times as fast as a GPU, at the same price." Give two reasons why a customer may refuse nevertheless.
5. An algorithm changes every 6 months, and one needs 3,000 pieces. A chip, an FPGA, or a GPU?

<details><summary>Answers</summary>

1. The way to the GPU and back takes many microseconds (Section 40.5: 120 to 150 on our machine). In this time, the matrix unit does thousands of such small products.
2. 100 / 2 = 50 per second. A second NPU brings nothing, because the memory is the limit. (It would help while the question is being read.)
3. If the first stage is very cheap (for example, adding a constant), or if each of its results is used only once. Then nothing is calculated twice, and all traffic to memory is saved.
4. The programs of the customer do not run there yet, and porting them takes months. In this time, GPUs become better. Will the startup still exist in three years, and who will fix the errors in its compiler? Also: with which network, batch, and numbers was it measured?
5. No chip: each version takes longer than the algorithm lives, and the number is small. A GPU if the work fits its style, since programming is much easier. An FPGA if the deadline is in microseconds, or for unusual widths and data that come directly from the network.

</details>

## 46.7 Other ways to compute

All machines in this book so far have three things in common: bits, a clock, and exact results. One can give up each of them.

### Not exact

If the result may be a little wrong, one can save energy. Small numbers (Section 46.2) are the successful form of this **approximate computing**. Others have been proposed: lower the voltage until a circuit sometimes errs, refresh the memory less often, or leave out every tenth step of a loop. They have hardly reached products. The reason is instructive: an error of a *known* size in *every* operation can be planned. A rare, large error in an unknown place cannot. If it hits a pointer instead of a pixel, the program crashes. One would have to separate the data that may be wrong from those that must not, through the whole system.

### Not digital

Take a grid of wires with a resistor at each crossing. Put voltages on the rows. The current through a resistor is voltage divided by resistance (Ohm's law), and the currents of a column add up by themselves. So the grid does a matrix multiplication in *one step*, and the weights, stored as resistances, do not move at all. It is the ideal of this chapter: **computing in memory**, with analog values.

The weight is 1/*R*, the *conductance*: a small resistance is a large weight. It cannot be negative. So one usually takes two columns, one for the positive and one for the negative weights, and subtracts their currents. Figure 46.12 shows a grid of 2 × 2.

<figure>
<img src="../figures/fig46-12.svg" width="680" alt="A grid of two rows and two columns of wires with a resistor at each crossing. The conductances are 1, 2, 3, and 4. The voltages 5 and 6 come from two converters on the left. In the first column, the currents 5 and 18 add up to 23, in the second one, 10 and 24 to 34. Below each column, a converter turns the current into bits.">
<figcaption><b>Figure 46.12</b> The multiplication of Table 46.3 with voltages 5 and 6 and conductances 1 to 4, without units. Each resistor multiplies, each column adds.</figcaption>
</figure>

The price comes at the edge. The inputs are bits and must become voltages, and the currents must become bits again. An *analog-to-digital converter* for 8 bits needs much more area and energy than an adder, and each further bit makes it several times worse. Resistors are not exact either, they drift with time and temperature, and writing them is slow. So such arrays reach some 4 to 8 bits, for finished networks. Chips exist in laboratories and in small numbers in products. Until now, digital arrays with small numbers have been a moving target that they did not catch.

### No clock

A brain needs about 20 watts. Its cells are silent most of the time and send a short pulse, a *spike*, only when enough input has come together. **Neuromorphic** chips imitate this. Each artificial neuron has a sum. Spikes that arrive add their weight, the sum slowly leaks away, and when it exceeds a threshold, the neuron sends a spike itself and starts again.

Where nothing happens, nothing is calculated. For a camera that reports only *changes* of pixels, this is a natural fit. Intel's research chip *Loihi 2* works like this. In 2024, Intel built a system with 1,152 of them, 1.15 billion neurons, and at most 2,600 watts. What is missing is not hardware, but a method: networks of spikes are difficult to train, and on most tasks, they do not reach the quality of ordinary ones. And if many neurons are active, the advantage disappears, since sending each spike as a message costs more than a MAC in an array.

### No bits

A quantum computer works with **qubits**. A qubit is not 0 or 1, but a mixture of both, described by two numbers. The mixture of *n* qubits is described by $2^n$ numbers, and one operation changes all of them. It sounds as if one could try $2^n$ solutions at once. But one cannot *read* them. A measurement gives only *n* ordinary bits, chosen at random according to these numbers. An algorithm must arrange the steps so that the wrong answers cancel each other. This is known for only a few problems:

- **Simulating** molecules and materials, which follow the same laws
- **Factoring** large numbers (Peter Shor, 1994), which breaks RSA and elliptic curves
- **Searching** among *N* possibilities in about $\sqrt{N}$ steps (Lov Grover, 1996). This is only a square root, and the steps are slow.

For databases, web pages, or operating systems, a quantum computer is useless. It is an accelerator, with a *very* narrow domain.

Why is there no large one? Qubits lose their state through the smallest disturbance. A good operation today fails about once in 1,000 times, but Shor's algorithm needs billions. The way out is the one from Section 30.5: redundancy. Many *physical* qubits form one *logical* qubit, and one measures again and again whether an error has occurred, without looking at the value itself. In 2025, Craig Gidney of Google estimated that a key of RSA with 2,048 bits could be broken in less than a week with fewer than a million such qubits. In 2019, the estimate was 20 million. Machines of 2025 had some hundred to a few thousand.

And here, computer architecture comes back. The errors must be found *while* the calculation is running. In Gidney's estimate, a round of measurements takes 1 µs, and the control has 10 µs to react. With a million qubits, of which about half are measured in each round, about half a terabit per second comes out of a refrigerator near absolute zero, and an ordinary computer must decode it without ever falling behind. If it does fall behind, the line grows without end (Section 16.6). Building this machine is a problem of pipelines, memories, and networks.

The practical consequence for you comes sooner. Somebody can record encrypted data today and break them later. So since 2024, there have been standards for encryption that withstands quantum computers, and browsers already use them.

### Check yourself

1. Which of the four ideas in this section can one use today in a normal product, and why this one?
2. An array of resistors does a multiplication of 256 × 256 with 256 converters. Which part of the energy do you expect to decide? What happens to it if the array becomes larger?
3. "A quantum computer with 300 qubits holds more numbers than there are atoms in the universe, so it can store all books." What is wrong?

<details><summary>Answers</summary>

1. Small numbers. The error is known, the same everywhere, and can be tested before the sale. And ordinary circuits and programs are enough.
2. The converters. There are 65,536 multiplications for 256 conversions. In a larger array, more multiplications share each converter, so the energy per MAC falls. But the sum also has a larger range, so the converter needs more bits, and errors of the resistors add up.
3. The $2^{300}$ numbers describe the state, but one cannot read them. A measurement gives 300 bits, and destroys the rest. One cannot get more than 300 bits of information out again.

</details>

## Summary

- In a general processor, about a thousandth of the energy of an 8-bit MAC goes into the arithmetic. Accelerators save by moving less.
- Eight bits are often enough for a finished network, with a scale per row and an exact zero. Below 5 bits, it becomes difficult.
- In a systolic array, each number is read once and used many times. It needs large batches: *b* inputs take *b* + 2*n* - 2 cycles.
- The memory and the deadline decide how much of the peak remains. The first TPU used 23% of its cells.
- Something stays, something moves. The best choice depends on the network, and the compiler must cut and order the work.
- An NPU saves energy. For a language model, its peak decides about the first word, and the memory about all others.
- A domain-specific language separates what is calculated from the order. So the order can be changed without fear, and it can bring a factor of 10.
- Software, the number of pieces, and the speed of change decide whether a special chip pays.
- Analog, brain-like, and quantum computers are accelerators, too, with even narrower domains. Their problem is at the edges: converting, training, correcting errors.

This chapter leaves out the training of networks across many chips, processors for video and pictures, accelerators for sorting, databases, and genomes, chips as large as a whole wafer, computing with light, and the mathematics of quantum algorithms.

## Lab 46. A network on a machine of your own

The files are in [lab-46.zip](https://leorium.com/arch/downloads/lab-46.zip). Start with `npu.h`. `sh run.sh` runs 27 tests.

1. **Predictions.** Answer the six questions in `predict.h` on paper.
2. **Numbers of 8 bits.** Write the four functions in `quant.c`.
3. **Scaling without floating point.** Write `factor_for` and `scale_down` in `scale.c`.
4. **A layer.** Write `layer` in `layer.c`. Then the test runs a whole network with *your* integers on 10,000 pictures of digits. It must be as good as `float`, except for 0.15%.
5. **A systolic array.** Write one cycle of the array, and then the program that feeds it, in `array.c`.
6. **Planning.** Write the five functions in `plan.c`. With them, you can repeat the calculations about the first TPU.
7. **Without points.** Change `extra/bits.c`: keep the weights at 8 bits, and round only the values, or the other way round. Which of the two can stand fewer bits? Then try the largest value of 99.9% of the pictures instead of the largest of all.

<details><summary>Hints</summary>

- `format_for`: make the range larger first, and then calculate.
- `factor_for`: `frexp(m, &e)` gives a number from 0.5 to 1 and the exponent. Rounding can give exactly $2^{31}$, which does not fit.
- `scale_down`: multiply with 64 bits, add half of $2^{\text{shift}}$, and shift. On all usual compilers, `>>` of a negative number rounds down, and that is what you need here.
- `tick`: all cells work at the same time. If you go through them from the first to the last, a cell sees the *new* value of its neighbor. Go backward, or work with a copy.
- `multiply`: vector *t* enters row *r* in cycle *t* + *r*, and its result leaves column *c* in cycle *t* + *N* - 1 + *c* (both counted from 0).

</details>

## Quiz 46

Allow 65 minutes, on paper, without a computer. Questions 9 to 12 are of the kind that a graduate course asks.

1. An accelerator has no cache. How do the data get to the arithmetic in time?
2. Values from -0.5 to 2.05 become 8-bit numbers. Give scale and zero point. Which *q* belongs to 1.0, and which one to 3.0?
3. Why do weights usually have no zero point, while values do?
4. In an array of 3 × 3 cells, the weights in the first column are 2, 0, 1 (from top to bottom). The input (4, 5, 6) begins in cycle 1. When does the first column give its result, and what is it? What is the last cycle in which this input is somewhere in the array?
5. A network is limited by the memory on the first TPU. What do you gain from a clock that is twice as fast? What from weights with 4 bits instead of 8?
6. Why can an array with *more* cells be slower for the same matrix?
7. "After ReLU, half of the values are 0. So our systolic array is twice as fast." Correct this sentence.
8. Why is a square root of the number of steps, as with Grover's search, less useful than it sounds?
9. **Planning a machine.** An accelerator has *n* × *n* cells at 1 GHz, with weights that stay and two places per cell. The memory delivers 256 bytes per cycle. A layer has 1,024 × 1,024 weights of 1 byte, and the batch is 128. (a) How many cycles does the layer take with *n* = 128 and with *n* = 256? (Loading: $n^2 / 256$ cycles, but at least *n*. Time: load once, then for all pieces but the last one the slower of loading and calculating, where calculating takes *b* cycles, since the next piece follows directly behind this one. The last piece takes *b* + 2*n* - 2.) (b) What part of the cells × cycles is used in each case? (c) What does the larger array bring, and what does it cost? (d) What batch would the larger array need so that loading does not slow it down?
10. **A deadline.** A service gets *R* requests per second. The accelerator needs 2 ms + 0.01 ms per request in the batch. The first request in a batch may take at most 10 ms. (a) *R* = 10,000: what is the largest batch? (b) What is the smallest batch with which the machine keeps up? (c) At night, *R* is 500. What is the best batch now? How busy is the machine, and what does an answer cost compared with the day (in machine time)? (d) Propose two ways to use the machine better at night, with their price.
11. **Buy or build?** A company runs 20,000 GPUs for one service. Each costs \$20,000 and needs 700 W. An own chip would cost \$6,000, need 300 W, and do the same work on *today's* network. The NRE is \$150 million. Electricity with cooling costs \$0.10 per kWh, and everything runs for 3 years (26,280 hours). (a) Compare the total costs. (b) The chip comes after 2 years. By then, the GPU at the same price and power has become 2.5 times as fast. Compare again. (c) The new network needs an operation that the own chip does not have. 20% of the time (measured on the GPU) goes into it, and it must run on the host, 5 times as slowly. What happens? (d) What would you recommend, and which number would you try to find out first?
12. **An analog array.** An array of resistors with 256 × 256 crossings does a multiplication in 100 ns. Each of the 256 results needs a conversion to 8 bits with 2 pJ. Each input needs a conversion with 0.5 pJ. The resistors themselves need 0.01 pJ per crossing. (a) What is the energy per MAC, and which part dominates? (b) How does it compare with 0.1 pJ for a digital 8-bit MAC in 7 nm (0.07 + 0.03)? Which costs of the digital side are missing in this comparison? (c) How many MACs per second does the array do? How many arrays do you need for the 46 trillion MACs per second of the first TPU? (d) The exact sum of 256 products of 8 × 8 bits has how many bits? What does the converter with 8 bits throw away, and why does it often work nevertheless?

<details><summary>Answers</summary>

1. The program knows the order of all accesses beforehand. It copies the next block into an SRAM (or into the second place of the cells) while the current one is being used.
2. *s* = 2.55 / 255 = 0.01, *z* = 50. 1.0 becomes 150. 3.0 would be 350 and is cut off to 255.
3. A zero point of the *values* needs only $\sum W_i$, which is constant. One of the *weights* would need $\sum X_i$, which must be calculated again for each input. And weights lie on both sides of 0 anyway, so little is gained.
4. 2·4 + 0·5 + 1·6 = 14, in cycle 3. The third value enters in cycle 3 and passes the third column in cycle 5. That is the last one.
5. The clock: nearly nothing, the memory remains as slow. Weights with 4 bits: twice as many weights per second, so up to twice as fast (if the quality is still good enough).
6. The matrix does not fill the larger pieces, but the whole piece is loaded. And the way through the array becomes longer.
7. The array multiplies by the zeros, too. It takes the same time. One can save energy by not clocking the multiplier. To save time, one needs a different structure, with indices and a distribution of the work.
8. A quantum step, with error correction, is many orders of magnitude slower than a step of an ordinary chip, and thousands of ordinary chips can search in parallel. The square root must first make up for this. (For encryption, one can simply double the length of the key.)
9. (a) *n* = 128: 64 pieces, loading max(64, 128) = 128 cycles. 128 + 63 · 128 + 128 + 254 = 8,574. *n* = 256: 16 pieces, loading 256. 256 + 15 · 256 + 128 + 510 = 4,734. (b) $2^{20} \cdot 128 = 134{,}217{,}728$ MACs. 134.2 million / (8,574 · 16,384) = 96%. 134.2 million / (4,734 · 65,536) = 43%. (c) 1.81 times as fast, with 4 times the cells. (d) 256: then calculating takes as long as loading.
10. (a) (b - 1) / 10,000 + 0.002 + 0.00001 *b* ≤ 0.010, so 0.1 (*b* - 1) + 0.01 *b* ≤ 8 (in ms): *b* ≤ 73.6, so 73. (b) 2 + 0.01 *b* ≤ 0.1 *b*: *b* ≥ 22.2, so 23. (c) (b - 1) · 2 ms + 2 + 0.01 *b* ≤ 10: *b* ≤ 4.98, so 4. A batch comes every 8 ms and takes 2.04 ms: 26% busy. Per answer: 0.51 ms, against (2 + 0.73) / 73 = 0.037 ms by day, 14 times as much. (d) Put several services on the same machine (they must fit into its memory, and they disturb each other). Switch off some machines and give the others more requests (starting again takes time if the load rises suddenly). Or fill the gaps with work without a deadline.
11. (a) GPU: 400 million + 20,000 · 0.7 kW · 26,280 h · 0.10 = 36.8 million, together \$437 million. Own: 150 + 120 + 15.8 = \$286 million. The own chip wins clearly. (b) Now 8,000 GPUs are enough: 160 + 14.7 = \$175 million. The own chip loses. (c) The own chip needs 0.8 + 0.2 · 5 = 1.8 times the time, so 1.8 times the number of pieces: 150 + 216 + 28.4 = \$394 million. This is still less than the \$437 million for the GPUs of today, but more than twice the \$175 million of (b). And the hosts that do the slow part are not even counted. (d) Do not build it for today's network. If at all, aim at what comes in 2 to 5 years, and keep it general enough. First find out how much the network will have changed by then, and how fast GPUs become better *for this service*. All other numbers matter less.
12. (a) 256 · 2 + 256 · 0.5 + 65,536 · 0.01 = 512 + 128 + 655 = 1,295 pJ, for 65,536 MACs: 0.020 pJ. The resistors and the converters need about the same. (b) 5 times less. But on the digital side, moving the values and weights is missing, and on the analog side, everything around it: the sum of several arrays, buffers, and control. An honest comparison measures the whole chip. (c) 655 billion per second. 70 arrays, and each of them needs its converters. (d) 16 bits for a product and 8 more for 256 of them: 24. The converter keeps the upper 8, or a chosen part of the range. The network was going to round the result to 8 bits anyway, and it tolerates small errors. It fails if the sums are usually small compared with the range: then only few steps of the converter are used.

</details>

If you missed question 2 or 3, go back to Section 46.2; 4: 46.3; 1, 5, 6, or 10: 46.4; 7 or 9: 46.5; 11: 46.6; 8 or 12: 46.7.

## Key terms

| Term | 中文 | Meaning |
|---|---|---|
| accelerator | 加速器 | a machine that is very good at one kind of work |
| domain-specific architecture | 領域專用架構 | an architecture made for one field of applications |
| MAC | 乘積累加 | multiply two numbers and add the product to a sum |
| inference, training | 推論、訓練 | using a network; finding its weights |
| quantization | 量化 | small integers with a common scale instead of fractions |
| zero point | 零點 | the integer that stands for exactly 0 |
| systolic array | 脈動陣列 | a grid of cells that hand data to their neighbors in each cycle |
| batch | 批次 | several inputs that are calculated together |
| weight-stationary, output-stationary | 權重固定、輸出固定 | the weights, or the sums, stay in the cells |
| sparsity | 稀疏性 | many numbers are zero |
| NPU, TOPS | 神經處理器、每秒兆次運算 | an accelerator for networks in a small device; trillions of operations per second |
| DSL | 領域專用語言 | a small language for one field |
| schedule | 排程 | in which order, and where, the points of an algorithm are calculated |
| fusion | 融合 | several steps in one loop, without memory between them |
| NRE | 一次性工程費用 | the costs before the first piece |
| approximate computing | 近似計算 | less effort for a result that may be a little wrong |
| computing in memory | 記憶體內運算 | the arithmetic happens where the data are stored |
| neuromorphic | 神經形態 | like the cells of a brain, with spikes |
| qubit | 量子位元 | the unit of a quantum computer |

## References

1. John L. Hennessy and David A. Patterson, *Computer Architecture: A Quantitative Approach*, 6th ed., Morgan Kaufmann, 2019. Chapter 7, "Domain-Specific Architectures", pp. 540–606.
2. Norman P. Jouppi and others, "In-Datacenter Performance Analysis of a Tensor Processing Unit", *ISCA 2017*, pp. 1–12. [doi:10.1145/3079856.3080246](https://doi.org/10.1145/3079856.3080246). Worth reading in full. After this chapter, you can follow every section. Look for the places where the authors say what they would do differently. The paper is by the manufacturer, who chose the comparisons.
3. Norman P. Jouppi and others, "Ten Lessons From Three Generations Shaped Google's TPUv4i: Industrial Product", *ISCA 2021*, pp. 1–14. [doi:10.1109/isca52012.2021.00010](https://doi.org/10.1109/isca52012.2021.00010). Worth reading after the paper above. By the same group, and again by the manufacturer, who chose the comparisons.
4. Mark Horowitz, "1.1 Computing's Energy Problem (and what we can do about it)", *ISSCC 2014*, pp. 10–14. [doi:10.1109/isscc.2014.6757323](https://doi.org/10.1109/isscc.2014.6757323). The energies for 45 nm.
5. H. T. Kung and Charles E. Leiserson, ["Systolic Arrays (for VLSI)"](https://www.eecs.harvard.edu/htk/static/files/1978-cmu-cs-report-kung-leiserson.pdf), technical report, Carnegie Mellon University, 1978.
6. Yu-Hsin Chen, Joel Emer, and Vivienne Sze, "Eyeriss: A Spatial Architecture for Energy-Efficient Dataflow for Convolutional Neural Networks", *ISCA 2016*, pp. 367–379. [doi:10.1109/isca.2016.40](https://doi.org/10.1109/isca.2016.40).
7. Song Han and others, "EIE: Efficient Inference Engine on Compressed Deep Neural Network", *ISCA 2016*, pp. 243–254. [doi:10.1109/isca.2016.30](https://doi.org/10.1109/isca.2016.30).
8. Norman P. Jouppi and others, "TPU v4: An Optically Reconfigurable Supercomputer for Machine Learning with Hardware Support for Embeddings", *ISCA 2023*, pp. 1–14. [doi:10.1145/3579371.3589350](https://doi.org/10.1145/3579371.3589350).
9. Jonathan Ragan-Kelley, Connelly Barnes, Andrew Adams, Sylvain Paris, Frédo Durand, and Saman Amarasinghe, "Halide: A Language and Compiler for Optimizing Parallelism, Locality, and Recomputation in Image Processing Pipelines", *PLDI 2013*, pp. 519–530. [doi:10.1145/2491956.2462176](https://doi.org/10.1145/2491956.2462176).
10. Tianqi Chen and others, ["TVM: An Automated End-to-End Optimizing Compiler for Deep Learning"](https://www.usenix.org/conference/osdi18/presentation/chen), *OSDI 2018*, pp. 578–594.
11. Craig Gidney, ["How to factor 2048 bit RSA integers with less than a million noisy qubits"](https://arxiv.org/abs/2505.15917), arXiv:2505.15917, 2025.
12. Google Cloud, ["TPU7x (Ironwood)"](https://docs.cloud.google.com/tpu/docs/tpu7x), read in December 2026. The numbers for Ironwood are claims of the company.
13. Google, [Coral NPU documentation](https://developers.google.com/coral), read in December 2026.
14. Intel, ["Intel Builds World's Largest Neuromorphic System to Enable More Sustainable AI"](https://newsroom.intel.com/artificial-intelligence/intel-builds-worlds-largest-neuromorphic-system), April 2024. On Hala Point. The numbers are claims of the company.
15. Apple, ["Deploying Transformers on the Apple Neural Engine"](https://machinelearning.apple.com/research/neural-engine-transformers), Apple Machine Learning Research, 2022.
16. Apple, ["Exploring LLMs with MLX and the Neural Accelerators in the M5 GPU"](https://machinelearning.apple.com/research/exploring-llms-mlx-m5), Apple Machine Learning Research, 2025.
17. Qualcomm, ["Snapdragon X Elite"](https://www.qualcomm.com/products/mobile/snapdragon/laptops-and-tablets/snapdragon-x-elite), product page.
18. Qualcomm, ["A guide to AI TOPS and NPU performance metrics"](https://www.qualcomm.com/news/onq/2024/04/a-guide-to-ai-tops-and-npu-performance-metrics), April 2024.
19. [Gemmini](https://github.com/ucb-bar/gemmini), University of California, Berkeley. A generator for systolic arrays in Chisel in which one can choose what stays. Public; look at it to see real circuits.
20. [NVDLA](http://nvdla.org/), NVIDIA. A finished accelerator in Verilog. Public; look at it to see real circuits.
