# Chapter 28. Cache-friendly code

Two programs do the same additions on the same numbers. One needs ten times as long. Nothing in the algorithm books explains this, because they count additions. This chapter counts misses instead. You cannot give a command to a cache, but you decide in which order your program uses memory, and how the data lie there. That is enough for large gains, often without a single new line of cleverness.

By the end of this chapter, you can:

- predict the misses of a loop from its step;
- choose the order of nested loops, and cut large tables into blocks;
- recognize the trap of rows whose length is a power of two;
- arrange structs, lists, and search trees so that each fetched block is used well;
- hide the time of misses by overlapping them, and calculate how early to prefetch;
- decide by measuring whether a change was worth it.

You need Chapters 3, 16, and 27. Two short examples use the RISC-V instructions of Chapter 8.

The counts of misses in this chapter come from a model: 32 KiB, 8 ways, blocks of 64 bytes, LRU. That is a common first-level cache. The times were measured on an Apple M3 Max, with 128 KiB and blocks of 128 bytes. Each time is the best of several runs. The two do not always agree, and the differences are instructive.

## 28.1 The order of loops

### The step decides

A loop reads the numbers of a large array, and two reads in a row are *step* bytes apart. If the step is smaller than a block, several reads use the same block, and only the first one misses:

$$\text{miss rate} = \min\left(1, \frac{\text{step}}{\text{block size}}\right)$$

For `double`s in order, that is 8 / 64 = 12.5%. For every eighth `double`, it is 100%.

C stores a table row by row (Section 3.3). So in a table `a[i][j]`, the step along a row is one element, and down a column, it is a whole row.

<figure>
<img src="../figures/fig28-1.svg" width="680" alt="A table of 6 rows and 16 columns lies in memory row by row, 8 numbers in each block. A walk along a row uses all 8 numbers of a block before it needs the next one. A walk down a column needs a new block for each number.">
<figcaption><b>Figure 28.1</b> Down a column, each number needs its own block. Seven of the eight numbers fetched are not used.</figcaption>
</figure>

We added all numbers of a table of 4,096 × 4,096 `float`s. Row by row, it took 0.73 ns per number. Column by column, it took 5.68 ns, almost eight times as long. The remedy costs nothing: exchange the two `for` lines.

Can the compiler do this for you? Sometimes. GCC tries to exchange loops with `-O3`. But it must prove that the result stays the same. With floating point, a different order of additions gives a slightly different sum (Section 5.6), so it usually may not.

### Three loops

The multiplication of two matrices is the best-known exercise of this kind. Each number of the result is a sum of products, $c_{ij} = \sum_k a_{ik} b_{kj}$. In C, the table is one long array, and `w` is the distance from one row to the next:

```c
for (int i = 0; i < n; i++)
    for (int j = 0; j < n; j++)
        for (int k = 0; k < n; k++)
            c[i*w + j] += a[i*w + k] * b[k*w + j];
```

The three loops may stand in any order. Look only at the innermost one. What does it touch when its variable grows by one?

| innermost | `c` | `a` | `b` | misses per step |
|---|---|---|---|---|
| `k` (as above) | same number | next in the row | next row | 1/8 + 1 |
| `i` | next row | next row | same number | 1 + 1 |
| `j` | next in the row | same number | next in the row | 1/8 + 1/8 |

So `j` should be innermost, with the order `i`, `k`, `j`. These are upper limits. If some rows survive in the cache until they are used again, it is better. Figure 28.2 shows the same as a picture.

<figure>
<img src="../figures/fig28-2.svg" width="680" alt="The three tables c, a, and b for three orders of the loops. With k inside, c stays at one number, a goes along a row, and b goes down a column: one eighth plus one miss per step. With i inside, c and a go down a column and b stays: two misses. With j inside, c and b go along a row and a stays: two eighths of a miss.">
<figcaption><b>Figure 28.2</b> What each table sees while the innermost loop runs. The rows lie in memory one after another, so every arrow downward costs a miss at each step.</figcaption>
</figure>

**Table 28.1** Misses per step, *n* = 256, from the model. The rows are either exactly 256 numbers (2,048 bytes) apart, or 264.

| order | rows 2,048 bytes apart | rows 2,112 bytes apart |
|---|---|---|
| `i j k` | **1.005** | **0.126** |
| `j k i` | 2.004 | 0.186 |
| `i k j` | 0.126 | 0.126 |

The order `i k j` is good in both columns. But look at the first line. Eight additional numbers at the end of each row, which are never used, reduce the misses by a factor of 8. Why?

### The trap of powers of two

Our cache has 64 sets, and one way has 4,096 bytes. A column of `b` goes down in steps of 2,048 bytes. So its numbers go to sets 0, 32, 0, 32, and so on. Of 64 sets, only two are used, with room for 16 blocks. The column has 256. When the loop comes back for the next column, everything is gone.

With 2,112 bytes, the step is 33 blocks. Now the column spreads over all sets. Its 256 blocks fit into the 512 places of the cache, and the next seven columns find their numbers there. Figure 28.3 shows both columns.

<figure>
<img src="../figures/fig28-3.svg" width="680" alt="How many blocks of one column of 256 numbers want each of the 64 sets. With rows 2,048 bytes apart, sets 0 and 32 get 128 blocks each, and all others none. With rows 2,112 bytes apart, every set gets 4 blocks. A set has room for 8.">
<figcaption><b>Figure 28.3</b> Where the 256 blocks of one column want to go. The dashed line marks the 8 places of a set.</figcaption>
</figure>

Remember the rule: **a step with a large power of two as a factor uses only few sets.** Programmers love powers of two, so this happens often: pictures of 1,024 points, tables of 4,096 entries. The remedy is **padding**, some unused bytes at the end of each row.

On the Mac, turning a table of 4,096 × 4,096 `float`s (rows become columns) took 5.22 ns per number. With rows of 4,128, it took 2.94.

### Check yourself

1. A loop reads one `int` of each struct in an array of structs. A struct has 48 bytes. What is the miss rate with blocks of 64 bytes?
2. For the cache of the model, how many sets does a column use if the rows are 1,024 bytes apart? If they are 4,096 bytes apart? How many rows fit?

<details><summary>Answers</summary>

1. 48 / 64 = 75%.
2. The set repeats after 4,096 bytes. With 1,024: 4 sets, and 4 × 8 = 32 rows fit. With 4,096: 1 set, and 8 rows.

</details>

## 28.2 Blocking

### Work in pieces

Even the best order misses once in eight steps. The matrix `b` has 512 KiB. When the program comes back to the same row of `b`, for the next `i`, the row has left the cache long ago. This is a capacity miss, and the way out is to come back *sooner*.

So cut `b` into square pieces of *t* × *t* numbers. Do all work with one piece, for all `i`, before you touch the next. This is **blocking**, also called *tiling*. In the code, `min(x, y)` is a small function of our own that returns the smaller number. It is needed when *n* is not a multiple of *t*.

```c
for (int kk = 0; kk < n; kk += t)
    for (int jj = 0; jj < n; jj += t)
        /* one piece of b: rows kk.. and columns jj.. */
        for (int i = 0; i < n; i++)
            for (int k = kk; k < min(kk + t, n); k++)
                for (int j = jj; j < min(jj + t, n); j++)
                    c[i*w + j] += a[i*w + k] * b[k*w + j];
```

<figure>
<img src="../figures/fig28-4.svg" width="680" alt="Multiplication in blocks. A block of t times t numbers of B stays in the cache. For each row i, it is combined with t numbers of A, and the result is added to t numbers of C.">
<figcaption><b>Figure 28.4</b> One piece of B is used <i>n</i> times in a row. A and C move on.</figcaption>
</figure>

It is the same additions, in a different order. Now count the misses, with 8 numbers in each block. For one piece of `b` and one `i`, the program does *t*² steps. It fetches *t* new numbers of `a` and *t* of `c`. That makes 2*t* / 8 misses. The piece of `b` itself costs *t*² / 8, but only once for all *n* values of `i`. Per step, this is

```math
\frac{2t/8}{t^2} + \frac{t^2/8}{n\,t^2} = \frac{1}{4t} + \frac{1}{8n}
```

For *t* = 32 and *n* = 256, the formula gives 0.0083. The model counts 0.0083. That is 15 times fewer misses than the best simple order.

A larger piece is better, as long as it stays in the cache. 32 KiB hold 4,096 `double`s, so *t* = 64 would fill the cache alone. But `a` and `c` need room, too. In the model, 48 is best, and at 64, the misses are almost eight times as many.

Can another trick do much better? No. In 1981, Hong and Kung proved a lower limit. Whoever multiplies matrices with the usual *n*³ products and has a cache for *M* numbers must move a number of numbers that grows like $n^3/\sqrt{M}$. Blocking with $t \approx \sqrt{M}$ moves about $2n^3/\sqrt{M}$. That leaves only the constant factor open. In 2017, Tyler Smith and others closed this gap, too: the limit is about $2n^3/\sqrt{M}$, just what blocking reaches. So for large matrices, nobody will find a better order of these products.

### The same trap again

<figure>
<img src="../figures/fig28-5.svg" width="680" alt="Misses per step against the block size t. With rows 2,048 bytes apart, blocking without a copy stops helping at t = 24, although three quarters of the cache are unused. With a copy, the misses fall until t = 56 and rise only when the block fills the cache.">
<figcaption><b>Figure 28.5</b> Misses per step against the size of the piece. The rows are 2,048 bytes apart.</figcaption>
</figure>

With rows 2,048 bytes apart, blocking works up to *t* = 16 and then fails completely. You know the reason: the piece uses only few sets. 16 rows fit there, 24 do not.

In 1991, Monica Lam, Edward Rothberg, and Michael Wolf studied exactly this. On a real machine with a direct-mapped cache, a matrix of 300 × 300 ran twice as fast as one of 293 × 293. The advice of that time, "choose a piece that fills the cache", was wrong. If one fixed size shall serve all matrices, the best one is much smaller: about 10% of a small cache, and 3% of a larger one. They also describe the way out. Copy the piece of `b` into a small array of its own first. There its rows lie directly behind each other and spread over all sets. The copy costs *t*² steps and is used *n* times. In Figure 28.5, the copied piece behaves as the formula says.

Their caches were direct-mapped. With 8 ways, the problem is rarer, but as you see, it still exists.

### What the clock says

Fewer misses are not yet less time.

**Table 28.2** Multiplication on one core of an Apple M3 Max, in billions of additions and multiplications per second. Larger is better. The columns with *t* are blocked with pieces of *t* × *t*.

| *n* | `i k j` | *t* = 16 | *t* = 64 | *t* = 128 | copied, with kernel |
|---|---|---|---|---|---|
| 128 | 15.5 | 9.8 | 18.7 | 15.8 | 53.8 |
| 512 | 14.5 | 9.3 | 18.7 | 11.4 | 54.5 |
| 1,024 | 14.4 | 9.2 | 18.6 | 11.8 | 53.6 |
| 2,048 | 14.4 | 7.4 | 17.6 | 13.7 | 53.5 |

Three surprises:

1. The order `i j k` is not in the table. It reached only 3.1 for *n* = 128 and 2.0 for 1,024. It is slow even where hardly anything misses. Its problem is another one: each addition waits for the one before (Section 16.4). In `i k j`, the compiler can work on several numbers at once.
2. `i k j` does not get slower for large matrices, although it misses all the time. Its misses come in perfect order, one block after the other. The hardware notices this and fetches the next blocks in advance (Chapter 29).
3. Blocking alone helps only by 20 to 30%, and only with the right size. Pieces of 64 × 64 take 32 KiB, a quarter of L1. Pieces of 128 × 128 fill all of L1 and leave no room for `a` and `c`. And pieces of 16 × 16 are much slower than the simple order, although they miss less in our model. Their inner loops are too short, and they disturb the hardware that fetches in advance.

So was the theory useless? No. Look at the last column. It is a version in three layers, which uses the vector instructions of ARM (Chapter 39 explains vector instructions for RISC-V). Pieces of `a` and `b` are copied, so that they lie in the order of use. Then a small **kernel** calculates 4 × 8 numbers of `c`, and all 32 stay in registers during the whole inner loop. That is blocking again, for the smallest and fastest memory, the registers. This core can do at most about 65 billion operations per second in its ordinary vector units (4 units with 2 numbers each, 2 operations per number, 4.05 GHz), and the kernel reaches about 80% of it. Such speed is only possible because the data are always near.

This is the construction of all fast libraries. Kazushige Goto and Robert van de Geijn described it in a paper of 2008. One of their points: choose the large piece for L2, not L1, because L2 is fast enough to feed the registers, and take care that the piece needs few *pages* (Chapter 31). Do not write this yourself for work. Use a library. Apple's own, on the same core, reaches 370 to 400 billion, because it also uses a special matrix unit of the chip.

### Blocking without matrices

The idea is not tied to matrices. A program changes 16 million numbers in eight passes: scale, shift, limit, and so on. Each pass runs over the whole array, 64 MB. So each pass fetches everything again. Now take a piece of 16,384 numbers, do all eight passes on it, and go on to the next piece. The number of blocks that must come from memory falls to one eighth.

On our Mac, the time falls from 0.51 to 0.39 ns per number, only a quarter. Again, the fetching in advance hides most of the misses in order. The gain is larger when all cores do such work at once, because then they compete for the way to memory (Chapter 44).

Databases for analysis are built around this. In 2005, Peter Boncz, Marcin Zukowski, and Niels Nes showed a system, *X100*, that sends a query's data through all its steps in pieces of about a thousand values. The pieces fit into the cache, and each step is a simple loop that the compiler can optimize well. Many of today's systems do the same.

### Without knowing the cache

A program that contains *t* = 48 is tuned for one machine. In 1999, Matteo Frigo, Charles Leiserson, Harald Prokop, and Sridhar Ramachandran showed a way without numbers. Divide the larger side of the problem by two, solve both halves, and continue until the pieces are tiny. At some depth, the pieces fit into L1, whatever its size is. At a smaller depth, they fit into L2. Such a program is called **cache-oblivious**: it does well on every level without knowing any. Figure 28.6 shows the order in which such a program works.

<figure>
<img src="../figures/fig28-6.svg" width="680" alt="A table of 1,024 by 1,024 numbers, cut in halves again and again. The path shows the order in which the pieces are done. Pieces of 512 by 512: source and target together have 4 MiB. Pieces of 256 by 256: 1 MiB. Pieces of 128 by 128: 256 KiB. The path always finishes one large piece before it enters the next.">
<figcaption><b>Figure 28.6</b> Turning a table of 1,024 × 1,024 <code>double</code>s by halves. The sizes count one piece of the source and one of the target. Every piece is finished before the next one of its size begins.</figcaption>
</figure>

For turning a table of 1,024 × 1,024 `double`s, the plain loops miss 1.125 times per number in the model. The version with halves misses 0.25 times. That is the minimum: one block of the source and one of the target for each 8 numbers.

In practice, the ends of the recursion must not be too small, because calls cost time. And a tuned version with fixed sizes usually wins by a little. But the idea is worth much if you do not know where your program will run.

### Check yourself

1. Use the formula for *t* = 16, *n* = 1,000. How many misses per step?
2. Why does the program divide `b` into pieces, but not `c`?

<details><summary>Answers</summary>

1. 1/64 + 1/8000 = 0.0157.
2. For one piece of `b`, all rows of `a` and `c` are used, each for a short time and only once. Of `c`, only *t* numbers of one row must stay in the cache, and this is little. The piece of `b` is the only thing that is used again and again.

</details>

## 28.3 The layout of data

### Only what you need

A game stores each particle as a struct:

```c
struct particle { float x, y, z, vx, vy, vz, mass; int id, alive, color; double born; char name[16]; };
```

It has 64 bytes, one block. Now a loop needs only `color`. Each access brings 60 bytes that nobody asked for. You met the two layouts in Section 3.10. This is an **array of structs**. The alternative is a **struct of arrays**: one array for all `x`, one for all `color`, and so on. Figure 28.7 shows both.

<figure>
<img src="../figures/fig28-7.svg" width="680" alt="Four particles as structs. Each fills one block of 64 bytes, and the color stands at bytes 36 to 39. Four colors need four blocks. In an array of its own, 16 colors stand side by side in one block.">
<figcaption><b>Figure 28.7</b> The same colors in both layouts. The upper one needs a block for each color, the lower one a block for 16.</figcaption>
</figure>

For 4 million particles, adding up `color` took 0.63 ns per particle with structs and 0.04 ns with an array of its own, 16 times faster. Two effects come together. Less data must come from memory, and the compiler can add several neighbors at once.

It is not always better. If a loop needs all fields of *one* random particle, the struct costs one miss, and the arrays cost twelve, one for each field. So the question is always: *what is used together?* Databases know the same choice. One that records orders stores rows, because an order is written as a whole. One that analyzes a billion orders stores columns, because a question like "average price" needs only one.

A compromise is to split the struct into hot and cold fields. What the inner loop needs stays in a small struct. The rest goes into a second array with the same index. Do not expect the compiler to do this. The standard fixes the order of the fields, so a compiler may split a struct only if it sees the whole program and can prove that nobody notices. In practice, it is your job.

### Small is fast

Everything that makes data smaller also reduces misses: ordering the fields to avoid padding (Section 3.7), `short` in place of `int`, or a 4-byte index in place of an 8-byte pointer. If a node shrinks from 48 to 32 bytes, 4 fit into a block of 128 bytes in place of 2.67.

A related question is **alignment** (Section 3.7). What does a load cost if its 8 bytes begin in one block and end in the next? It needs both blocks, so it can miss twice. If both are in L1, our Mac shows no extra time at all. But if the load crosses the end of a *page*, it takes about 8 ns, eight times as long as an ordinary load. Other processors differ. A small RISC-V core may cause a trap for each misaligned load, and then it costs hundreds of cycles.

### Lists

A linked list is the worst case for a cache. Each node may lie anywhere, and its address is only known when the node before has arrived. We added up 4 million numbers:

| layout | time per number |
|---|---|
| array | 0.08 ns |
| list, nodes in order in memory | 0.54 ns |
| list, nodes in random order | 52 ns |

Both lists execute the same instructions. The third line shows the price of the misses. The second line is stranger than it looks. A load from L1 takes 1.1 ns here, so a processor that waits for each pointer could not be faster than that. This one seems to *guess* the next address, because the nodes follow a simple pattern, and goes on with the guess. Researchers showed in 2025 that Apple's chips do such things, and that it can be used for attacks (Chapter 38). In random order, there is nothing to guess. In a real program, a list starts in order and becomes more random with every insertion and deletion.

Textbooks say: "A list can insert in the middle in constant time." That is true if you are already there. To *find* the place, one must walk. For small elements, an array that is moved with `memmove` often wins even for thousands of elements, because the hardware moves 32 bytes or more per cycle.

If you do need nodes, take them from one large array (an *arena*, Section 4.8). Or put several elements into each node.

### Hash tables

The classic hash table is an array of lists. A lookup misses once for the array and once more for each node. The tables that are common today put the elements directly into the array and look at the next places if one is taken (*open addressing*). The next places are in the same block, so one miss is usually enough.

### Check yourself

1. A struct has 100 bytes, and a loop uses 2 fields of 4 bytes each. By what factor can a struct of arrays reduce the data that must be fetched?
2. A program looks up customers by a random number and prints the whole record. Array of structs, or struct of arrays?

<details><summary>Answers</summary>

1. By 100 / 8 = 12.5 at most, if every block of the structs is touched. If the two fields are neighbors, the loop fetches only about one block of 64 bytes per struct, and the factor is about 8.5.
2. Array of structs. All fields of one customer are used together.

</details>

## 28.4 Searching

### Why binary search is slow

Binary search in 4 million sorted `int`s needs 22 steps. The first step looks at the middle, the next one a quarter away. Each jumps to a new block, until at last 16 numbers remain, which are neighbors. In the model, one search among 4,000,000 keys misses 11 times. The first steps usually hit, because all searches begin with the same few blocks.

With $2^{22}$ = 4,194,304 keys, only 5% more, it misses 18 times. You know the reason from Section 28.1. The first steps are now large powers of two apart. Their blocks share a few sets and throw each other out.

The number of comparisons cannot be reduced: $\log_2 n$ is the minimum. But the number of *blocks* can. A block has room for 16 keys. If we use all of them, one block divides the rest not into 2 parts, but into 17. For *n* = 4 million:

$$\log_2 n \approx 22 \qquad \log_{17} n \approx 5.4$$

### A tree of blocks

Put 16 keys into each node, sorted. The 17 gaps between them lead to 17 children. No pointers are needed. The nodes lie in an array, level by level, and the children of node *k* are the nodes 17*k* + 1 to 17*k* + 17. This is a **B-tree** without pointers. The model counts 2.9 misses per search instead of 11, and the power of two does not disturb it. Figure 28.8 shows the first levels.

<figure>
<img src="../figures/fig28-8.svg" width="680" alt="A tree with 16 keys in each node. The root, node 0, has 17 children, nodes 1 to 17. A search goes through the third gap to node 3, which has the children 52 to 68. In memory, the nodes stand level by level: 0, then 1 to 17, then 18 to 306, then 307 to 5,219. A search among 4 million keys reads at most 6 nodes. Binary search takes 22 steps.">
<figcaption><b>Figure 28.8</b> The upper levels of the tree, and the array that contains them. The colored path is one search. The number of the child is calculated, not stored.</figcaption>
</figure>

<figure>
<img src="../figures/fig28-9.svg" width="680" alt="Time per search against the number of keys. In a sorted array, a search takes 22 nanoseconds among a thousand keys and 416 among 64 million. In a tree with 32 keys per node, it takes 17 and 134.">
<figcaption><b>Figure 28.9</b> Time per search, one after another, with random keys. The tree has nodes of 32 keys, one block of the Mac.</figcaption>
</figure>

With 64 million keys, the sorted array needs 416 ns, and the tree 134. For a thousand keys, everything is in L1, and all three are nearly equal. The sizes in the figure are no powers of two. With $2^{26}$ = 67 million keys, the sorted array needs 818 ns, and the tree still 140.

The third line, *heap order*, is a binary tree stored level by level, as in a heap. The children of *k* are 2*k* and 2*k* + 1. Its advantage: the 32 descendants of a node five levels below lie next to each other, in one block. So the program can ask for this block five steps before it needs it, without knowing which of the 32 it will be. (On a machine with blocks of 64 bytes, it is 16, four steps ahead.)

In 2015, Paul-Virak Khuong and Pat Morin compared such layouts. In their experiments, the heap order with prefetching was usually the *fastest*, faster than B-trees. Our measurement says the opposite. Both can be right. We compare all keys of a node at once with vector instructions, and our blocks are twice as large as theirs. Results of this kind age with the hardware. Take the method from a paper, and repeat the measurement.

### Trees that change

A sorted array and our tree have the same weakness: inserting a key moves millions of others. Real B-trees leave some room in each node and split a node when it is full. They were invented in 1970 for disks, where a "miss" cost 10 ms and more. Today the same idea is used for memory.

The difference is large in the standard libraries, too. The usual `std::set` of C++ is a binary tree with one allocated node per element. For a set of `int`s, it needs 40 bytes per element, as Google writes in the description of its own library *Abseil*. Its B-tree version needs 4.3 to 5.1. It is not a drop-in replacement in every program: when a node is split, elements move, and pointers to them become invalid.

### Check yourself

1. A key has 8 bytes and a block 64. How many children has a node that fills one block with keys? How many levels does a tree with 1 billion keys have?
2. Why is it no gain to use nodes of 1,024 keys in memory?

<details><summary>Answers</summary>

1. 8 keys, 9 children. $\log_9 10^9$ = 9.4, so 10 levels.
2. One node would have many blocks. A binary search inside it misses several times. The number of blocks touched is not better than with one block per node.

</details>

## 28.5 Overlapping misses

### One hundred nanoseconds, many times at once

Up to now, we tried to avoid misses. The rest can be hidden. Section 27.6 said that a cache can handle several misses at a time. How much is this worth?

We let the program walk through several chains of nodes *in turns*. Each step misses all caches. In one chain, a step must wait for the one before. But the steps of different chains do not depend on each other.

| chains side by side | 1 | 2 | 4 | 8 | 16 | 32 | 64 |
|---|---|---|---|---|---|---|---|
| ns per step | 115 | 61 | 32 | 16.5 | 8.6 | 8.0 | 4.3 |

One miss takes 115 ns, and 16 together take 138, hardly longer than one. This is the most important fact for programs that work on large data. The memory is not slow, it is *far away*. A slow answer matters little if you have already asked the next question. Figure 28.10 shows it to scale.

<figure>
<img src="../figures/fig28-10.svg" width="680" alt="Time from left to right. One chain: four misses one after another take 460 nanoseconds. Sixteen chains: sixteen misses at the same time take 138 nanoseconds.">
<figcaption><b>Figure 28.10</b> Four misses in one chain, and 16 misses in 16 chains, from the table above. How the 16 overlap exactly was not measured. The bars are spread evenly.</figcaption>
</figure>

A processor finds independent misses by itself, but only among the next few hundred instructions. So bring them close together. Many servers work in this way: they collect 16 requests and look them all up in turns.

### Prefetching

A program can also ask for a block before it needs it. In C, GCC and clang offer `__builtin_prefetch(p)`. It becomes an instruction that fetches a block and nothing else. No register changes, and a wrong address does no harm. On RISC-V, it is `prefetch.r`, from the extension Zicbop. It has the encoding of an `ori` with the target `x0`, which does nothing on older processors. GCC emits it only if you name the extension, for example with `-march=rv64gc_zicbop`. Otherwise `__builtin_prefetch` disappears without a warning. So look at the assembly before you measure.

When should one ask? If a miss takes *L* and one round of the loop takes *T*, then a prefetch must come at least this many rounds earlier:

$$d = \left\lceil \frac{L}{T} \right\rceil$$

We tested it with a loop that looks up a random entry in a table of 512 MB and then calculates for 32 ns. Without prefetching, a round takes 120 ns, so a miss costs about 88 ns here. The formula gives 88 / 32, so 3. Figure 28.11 shows why 2 would be too late.

<figure>
<img src="../figures/fig28-11.svg" width="680" alt="Six rounds of a loop, 32 nanoseconds each. The prefetch at the start of round 1 fetches the block for round 4. It needs 88 nanoseconds, and round 4 starts after 96, so the block is there 8 nanoseconds early. The prefetches of rounds 2 and 3 do the same for rounds 5 and 6.">
<figcaption><b>Figure 28.11</b> Prefetching three rounds ahead. Each block arrives 96 - 88 = 8 ns before its round begins. Two rounds ahead would give only 64 ns.</figcaption>
</figure>

| distance *d* | none | 1 | 2 | 3 | 4 | 8 | 32 |
|---|---|---|---|---|---|---|---|
| ns per round | 120 | 62 | 46 | 36 | 33 | 32 | 32 |

At *d* = 3, a little waiting is left, because some misses take longer than the average. From *d* = 4 on, almost nothing is left. Too early is harmful only when the blocks are thrown out again before they are used, so take a little more than the formula says.

<div class="side">Our first version of the heap search asked for blocks far behind the end of the array. The result was right, but each search in a small array took about 45 ns longer. The processor had to find out that these addresses belong to nothing. Harmless does not mean free.</div>

Prefetching by hand is for access patterns that the hardware cannot guess, but the program knows: `a[index[i]]`, hash tables, trees. For simple loops in order, the hardware is already faster. For a linked list, it is useless, because the next address is not known.

Databases took this up early. In 2004, Shimin Chen and others at Carnegie Mellon looked at the *hash join*, in which two tables are combined by a common key. Without prefetching, over 73% of the time of the program was waiting for misses. With groups of lookups that prefetch for each other, the phase that joins became 2.0 to 2.9 times as fast, and the phase before it, which divides the tables, 1.4 to 2.6 times. These are results of a simulated machine. A later paper by the same group shows the limit. If 16 or more processors share the memory, its capacity is used up, and prefetching no longer wins. It hides the *time* of a miss, never the *amount* of data.

### Blocks that need no fetch

If a program overwrites a large area, write-allocate fetches each block only to throw its contents away (Section 27.3). RISC-V has `cbo.zero` (extension Zicboz) for this. It sets one whole block to zero in the cache without reading memory. Operating systems use it to clear pages. The block size is not fixed by the ISA, so the program must ask the system for it.

And a program that streams through a large file pushes everything useful out of the cache. The instructions `ntl.p1` to `ntl.all` (extension Zihintntl) tell the processor that the next access will not be repeated soon. They are hints. A processor may ignore them.

### Check yourself

1. A miss takes 90 ns, and a round takes 7 ns. What is the smallest useful distance?
2. A loop follows four linked lists of equal length and adds up their numbers. How can it become almost four times as fast?

<details><summary>Answers</summary>

1. 90 / 7 = 12.9, so 13.
2. Take one step in each list in turns. Then four misses overlap.

</details>

## 28.6 A method

A cache-friendly program is often longer and harder to read. So change only what matters. This order has proved useful:

1. **Measure where the time goes** (Section 16.2). If the loop takes 2% of the time, stop here.
2. **Check that it is misses.** On Linux, `perf stat -e cache-misses,instructions` counts them. The tool `cachegrind`, started with `--cache-sim=yes`, simulates a cache and shows the misses for each line of C. On a Mac, *Instruments* has CPU counters. A cheap test without tools: run the same loop on a much smaller amount of data. If the time per element falls sharply, it is memory.
3. **Name the kind of miss**, and choose the remedy.

| what you see | remedy |
|---|---|
| step larger than a block | other loop order, other layout |
| data come back too late | blocking, or halves |
| slow only for some sizes | padding, or copy the piece |
| many unused bytes per block | smaller structs, hot and cold fields apart |
| random accesses, independent | overlap, prefetch |
| chains of pointers | arrays, several elements per node |

4. **Measure again**, with real sizes. In Section 28.2, blocking with *t* = 16 lost time although it saved misses.

And keep the simple version. It is the test for the fast one, and one day it may be the faster one again.

### Check yourself

1. A program sums a table by columns. It is slow for 4,096 columns, but fast for 4,000. What is the reason, and what are two remedies?
2. A colleague halves the misses of a function, but the program is only 1% faster. Name two possible reasons.

<details><summary>Answers</summary>

1. The rows are a power of two apart, so one column uses only a few sets. Sum by rows, or add padding to each row.
2. The function takes only a small part of the time. Or the misses overlapped or were fetched in advance, so they cost little before.

</details>

## Summary

- The miss rate of a loop is its step divided by the block size, at most 1. Let the innermost loop go along the rows.
- Steps with a large power of two as a factor use only a few sets. Padding or copying helps.
- Blocking does all work with one piece before the next. For matrices, it reduces the misses from about 1/8 to 1/(4*t*) per step, and no method can do much better.
- Put together what is used together. Arrays beat lists, often by a factor of 100 and more.
- A search tree with one block per node needs $\log_{17}$ instead of $\log_2$ misses.
- Independent misses overlap. 16 at a time take hardly longer than one. Prefetching makes this possible if the program knows the addresses early enough.
- Fewer misses are not always less time. Measure.

This chapter leaves out what the hardware does on its own to fetch in advance (Chapter 29), the cost of many pages (Chapter 31), several threads on one table (Chapters 41 to 44), and tables stored along a Z-shaped path (*Morton order*), which keep neighbors in both directions close together.

## Lab 28. The same work with fewer misses

In this lab, all accesses to the arrays go through small functions, `rd` and `wr`. In the tests, these send each address through the cache of Lab 27. So the tests count your misses exactly, on every computer. The file `layout.h` describes everything. The files are in [lab-28.zip](https://leorium.com/arch/downloads/lab-28.zip).

1. **Predictions.** Fill in `predict.h`.
2. **Calculations.** Write `miss_rate` and `distance`.
3. **Matrices.** Write `multiply` with a good order, `multiply_blocked`, and `multiply_copied`. The last one must also survive rows of 2,048 bytes.
4. **A turned table.** Write `turn` with halves. The same code is tested with two different caches.
5. **A search tree without pointers.** Write `tree_build` and `tree_find`. At most 2.6 misses per search in a million keys are allowed.

Run the tests with `sh run.sh`. At the start, 4 of the 19 checks pass: four functions already give correct results, only with too many misses.

Then measure your functions with a clock. Without the cache model, `rd` and `wr` are ordinary loads and stores. For which *n* is your blocked version faster than the simple one? Write down the block size, the time, and one sentence that explains the result.

<details><summary>Hints</summary>

- In `multiply_blocked`, both ends of the inner loops need the smaller of `kk + t` and `n`.
- The copied piece has rows of exactly `t` numbers: `room[(k - kk) * t + (j - jj)]`.
- In `turn`, if you cut the rows of `a` in half, the second half starts at `a + h * w`, and it goes to `b + h`.
- `tree_build` visits the tree in sorted order: child 0, key 0, child 1, key 1, …, child 16. Each time it reaches a key, it takes the next number of the sorted array.
- In `tree_find`, remember the last key that was large enough, and go on into the child before it.

</details>

## Quiz 28

Allow 50 minutes, on paper, without a computer. Questions 9 to 12 are of the kind that a graduate course asks.

1. A loop reads every third `float` of a large array. The blocks have 64 bytes. What is the miss rate?
2. A table has 1,000 rows and 500 columns of `int`. The outer loop runs over the columns. The cache has 8 KiB, blocks of 32 bytes, and 2 ways. About how many accesses miss, and how many after exchanging the loops?
3. Why must a compiler be careful when it exchanges two loops that add up `double`s?
4. In blocked multiplication, *t* grows from 16 to 32. By what factor do the misses fall? Why not simply take *t* = 1,000?
5. What is the difference between padding a row and copying a piece?
6. A struct has the fields `double price; char code; double amount; char flag;`. How many bytes does it have? How many after ordering the fields well?
7. Why does prefetching not help with a linked list? What helps?
8. One lookup misses 5 times in a row, each 100 ns. A server has 10,000 lookups to do. It can keep 10 misses on the way. How long does it need at least, and how long if it does one lookup after the other?
9. Multiplying matrices of *n* = 2,000 on a machine with 32 KiB L1 (8 ways, blocks of 64 bytes): (a) What is the largest *t* for which a piece of `double`s takes at most half of L1? (b) How many misses does the formula predict in total? (c) A miss costs 12 cycles, and one step takes 0.5 cycles without misses. Which part of the time do the misses take, compared with the order `i k j` without blocks? (d) Which effect of real hardware makes this comparison unfair?
10. A colleague's program filters pictures of 4,096 × 4,096 `float`s, first along the rows, then along the columns. The second pass takes 8 times as long as the first. (a) Give two reasons. (b) Propose a change of the second pass that keeps the layout. (c) Propose one that changes the layout. (d) Which one would you try first?
11. An index holds 1 billion keys of 8 bytes. Compare: binary search in a sorted array, and a tree with one block of 64 bytes per node, keys only. The last-level cache has 32 MB, and a miss costs 100 ns. (a) Estimate the misses per search for both. Assume that the most-used blocks are in the cache. (b) What is the time per search? (c) New keys arrive 1,000 times per second. What does this mean for both? (d) A reader suggests 10 searches side by side. What does this change?
12. A paper reports: "Our new data layout reduces cache misses by 60%." The experiments used a simulator with an L1 cache of 16 KiB and no prefetching by hardware. (a) Why could the gain in time be much smaller? (b) Could it be larger than 60%? (c) Which three measurements would you ask for as a reviewer?

<details><summary>Answers</summary>

1. The step is 12 bytes: 12 / 64 = 18.75%.
2. One column touches 1,000 blocks, but the cache has only 256 places. So nearly all 500,000 miss. After the exchange, one in 8: 62,500.
3. The order of the additions changes, and with rounding, the sum changes slightly. The compiler may only do it if you allow it, for example with `-ffast-math`.
4. The main term is 1/(4*t*), so about by half. With *t* = 1,000, the piece has 8 MB and does not fit into the cache. Then nothing is reused.
5. Padding changes the distance of the rows for the whole program and costs memory, but no time. Copying costs time for each piece, but works with any given table, and it also puts the piece into neighboring pages.
6. 32 bytes: 8, 1 + 7 of padding, 8, 1 + 7. With both `double`s first: 8 + 8 + 1 + 1 + 6 = 24.
7. The next address is known only when the node has arrived. Then it is too late. Helpful: put nodes in order in memory, put several elements into a node, use an array, or walk several lists at a time.
8. One after another: 10,000 × 500 ns = 5 ms. Ten lookups side by side: 0.5 ms.
9. (a) 16 KiB are 2,048 `double`s, and $\sqrt{2048}$ = 45. So *t* = 45, or 40 as a multiple of 8. (b) With 40: 1/160 + 1/16,000 = 0.0063 per step, times 8 × 10⁹ steps = 5.05 × 10⁷. (c) Blocked: 0.0063 × 12 = 0.076 cycles, 13% of 0.576. Without blocks, 0.125 × 12 = 1.5 cycles, 75% of 2.0. (d) The hardware fetches in advance. The misses of `i k j` come in order, so most of them are hidden.
10. (a) The step down a column is a whole row, so each access needs a new block. And a row has 16,384 bytes, a power of two: a column uses few sets, so nothing is left for the next column. (b) Work on 16 or 32 neighboring columns at a time: for each row, all of these columns, then the next row. Then each block is used fully. (c) Turn the table with blocks, filter along the rows, and turn it back. Or add padding, which removes only the second reason. (d) (b): it needs only a change of the loops and no additional memory.
11. (a) Sorted array: 30 steps. 32 MB hold 500,000 blocks, so about the first 19 steps hit. The last 3 of the 30 are within one block. That leaves about 8 or 9 misses. Tree: 9 children per node, $\log_9 10^9 \approx 9.4$, about 10 levels. The upper levels with together up to 500,000 nodes are in the cache. That is 6 levels. So 3 to 4 misses remain. (b) About 850 ns and 350 ns. (c) Each insertion into the sorted array moves 4 GB on average, impossible. The tree without pointers has the same problem. One needs a real B-tree with room in its nodes, or collects new keys in a small second index and merges now and then. (d) The time for one search stays the same, but the misses overlap. The number of searches per second grows up to about 10 times.
12. (a) Prefetching by hardware may hide many misses already. A real machine has L2 and L3, so an L1 miss may cost little. And the new layout may need more instructions. (b) Yes, if the removed misses were the expensive ones, which depend on each other, and if the compiler can now use vector instructions. (c) Time on real hardware with realistic sizes. The misses of each level, and the instructions. And the cost of building and changing the layout, compared with a well-tuned old version.

</details>

If you missed question 1, 2, 3, or 10, read Section 28.1 again; for 4, 5, and 9, Section 28.2; for 6, 28.3; for 11, 28.4; for 7 and 8, 28.5; and for 12, 28.6.

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| step, stride | 步幅 | loop interchange | 迴圈交換 |
| blocking, tiling | 區塊化 | padding | 填補 |
| cache-oblivious | 快取無關 | kernel | 核心運算函式 |
| array of structs | 結構陣列 | struct of arrays | 陣列結構 |
| hot and cold fields | 冷熱欄位 | open addressing | 開放定址 |
| B-tree | B 樹 | software prefetching | 軟體預取 |
| prefetch distance | 預取距離 | hint | 提示 |

## References

1. RISC-V International, *The RISC-V Instruction Set Manual, Volume I: Unprivileged Architecture*, version 20260120, 2026. Chapter 20, "'CMO' Extensions for Base Cache Management Operation ISA", p. 97 onward (prefetching and `cbo.zero`); Chapter 8, "'Zihintntl' Extension for Non-Temporal Locality Hints", p. 55 onward (the hints).
2. Monica D. Lam, Edward E. Rothberg, and Michael E. Wolf, "The Cache Performance and Optimizations of Blocked Algorithms", *ASPLOS 1991*, *SIGPLAN Notices* 26(4), pp. 63–74. [doi:10.1145/106973.106981](https://doi.org/10.1145/106973.106981). Worth reading in full. It has a model, a simulation, and a real machine, and all three are compared. Its caches are direct-mapped, and nothing is fetched in advance.
3. Paul-Virak Khuong and Pat Morin, "Array Layouts for Comparison-Based Searching", *ACM Journal of Experimental Algorithmics* 22, 2017, pp. 1–39. [doi:10.1145/3053370](https://doi.org/10.1145/3053370). First version 2015 (arXiv:1509.05053). Worth reading in full, as an example of careful experiments that contradict earlier ones.
4. Hong Jia-Wei and H. T. Kung, "I/O Complexity: The Red-Blue Pebble Game", *STOC 1981*, pp. 326–333. [doi:10.1145/800076.802486](https://doi.org/10.1145/800076.802486).
5. Matteo Frigo, Charles E. Leiserson, Harald Prokop, and Sridhar Ramachandran, "Cache-Oblivious Algorithms", *FOCS 1999*, pp. 285–297. [doi:10.1109/sffcs.1999.814600](https://doi.org/10.1109/sffcs.1999.814600).
6. Kazushige Goto and Robert A. van de Geijn, "Anatomy of High-Performance Matrix Multiplication", *ACM Transactions on Mathematical Software* 34(3), 2008, pp. 1–25. [doi:10.1145/1356052.1356053](https://doi.org/10.1145/1356052.1356053).
7. Tyler Michael Smith, Bradley Lowery, Julien Langou, and Robert A. van de Geijn, ["A Tight I/O Lower Bound for Matrix Multiplication"](https://arxiv.org/abs/1702.02017), arXiv:1702.02017, 2017.
8. Jason Kim, Jalen Chuang, Daniel Genkin, and Yuval Yarom, ["FLOP: Breaking the Apple M3 CPU via False Load Output Predictions"](https://www.usenix.org/conference/usenixsecurity25/presentation/kim-jason), *USENIX Security 2025*, pp. 2595–2614.
9. Shimin Chen, Anastassia Ailamaki, Phillip B. Gibbons, and Todd C. Mowry, "Improving Hash Join Performance through Prefetching", *ICDE 2004*, pp. 116–127. [doi:10.1109/icde.2004.1319989](https://doi.org/10.1109/icde.2004.1319989). The results are from a simulated machine.
10. Shimin Chen, Anastassia Ailamaki, Phillip B. Gibbons, and Todd C. Mowry, ["Inspector Joins"](https://www.vldb.org/conf/2005/papers/p817-chen.pdf), *VLDB 2005*, pp. 817–828.
11. Peter Boncz, Marcin Zukowski, and Niels Nes, "MonetDB/X100: Hyper-Pipelining Query Execution", *CIDR 2005*.
12. Abseil, ["The Abseil container B-tree"](https://abseil.io/about/design/btree), design notes, read in December 2026. The numbers about `std::set`.
