# Chapter 27. Caches

Our processor reads its memory in one cycle. No real memory of a useful size can do this. On the Mac on which this book is written, main memory answers after more than 100 ns, and in this time the processor could execute over a thousand instructions. That programs are fast nevertheless is the work of a small, cleverly organized memory in between: the cache. It is invisible in C and in assembly, and it often decides the speed of a program more than the algorithm does.

By the end of this chapter, you can:

- cut an address into tag, set number, and offset, and follow a program through a cache by hand;
- explain what blocks, ways, and write policies cost, and what they give;
- calculate the average access time and the effect of misses on the CPI;
- name the cause of a miss, and choose the remedy that fits;
- predict the misses of all cache sizes from one run of a program;
- find the shape of an unknown cache by measuring;
- write a cache simulator and check a design with real programs.

You need Chapters 1, 16, 18, 22, and 23.

## 27.1 Blocks and sets

### The problem

A small memory is fast, and a large one is slow. One reason is in Section 25.2: in a large memory, the wires are longer. The other is the way in which large memories store a bit. Main memory, called DRAM, uses one tiny capacitor and one transistor per bit. It is cheap and slow. Caches use six transistors per bit, called SRAM, and are expensive and fast.

In 1995, William Wulf and Sally McKee published a short paper with the title "Hitting the Memory Wall". Processors became faster by up to 80% per year at that time, and DRAM by about 7%. The argument needs one line. If a fraction *p* of the accesses is answered by the cache in the time $t_c$, and the rest by memory in $t_m$, then the average is

$$t_{\text{avg}} = p \times t_c + (1 - p) \times t_m$$

Even the best cache must fetch every piece once, so *p* never reaches 1. If $t_m$, counted in cycles, grows every year, the second term wins in the end, and a faster processor no longer helps. With 1% of misses, the authors predicted an average of 1.52 cycles for the year 2000 and 98.8 for 2010. The assumptions deserve a look. Processors stopped growing so fast around 2004 (Section 1.8), so it became less bad than the authors feared. And they assumed a processor that waits for each miss, which today's do not (Section 27.6). But the wall is there.

A **cache** keeps copies of a few pieces of memory. If the requested piece is there, it is a **hit**, and the answer comes at once. If not, it is a **miss**. The piece is fetched from memory, a copy stays in the cache, and something else must leave. This works because of locality (Section 1.7): what was used recently, and what lies next to it, will probably be used soon.

A cache is built from hardware and has only a cycle or two. So it cannot search. It must answer two questions with a few gates: Where could the piece be? Is it really there?

### Tag, set, offset

Copies are not made of single bytes, but of **blocks** of fixed size, also called *cache lines*. Typical are 64 bytes. On the Mac, it is 128. Memory is divided into such blocks, and the number of the block is the address divided by the block size.

The simplest cache has a fixed place for every block:

$$\text{place} = \text{block number} \bmod \text{places}$$

Such a cache is called **direct-mapped**. Many blocks share one place, so the cache must remember which one is there now. It stores the rest of the block number as a **tag**. And after switching on, all places contain nonsense. So each has a **valid bit** that says "there is something here".

All sizes are powers of two. Then the divisions need no hardware: one only cuts the address into three fields. Take a tiny cache with 4 places and blocks of 16 bytes. The lowest 4 bits are the **offset** within the block, the next 2 are the place, and the rest is the tag.

Now a program reads these addresses, one after another:

| address | block | place | tag | result | reason |
|---|---|---|---|---|---|
| 0x00 | 0 | 0 | 0 | miss | not valid |
| 0x04 | 0 | 0 | 0 | hit | same block |
| 0x10 | 1 | 1 | 0 | miss | not valid |
| 0x44 | 4 | 0 | 1 | miss | tag 0 is there |
| 0x08 | 0 | 0 | 0 | miss | tag 1 is there now |
| 0x18 | 1 | 1 | 0 | hit | |

The blocks 0 and 4 push each other out, while the places 2 and 3 are empty. This is the weakness of a direct-mapped cache.

### More than one way

The remedy is to give each block a choice. The places are put into groups, the **sets**. A block may go to any place in *its* set. The number of places in a set is the number of **ways**. In our tiny cache with two ways, there are 2 sets with 2 places. Then the blocks 0 and 4 both go to set 0, and both have room there. The fifth access becomes a hit. Figure 27.1 shows both caches step by step.

<figure>
<img src="../figures/fig27-1.svg" width="680" alt="What the tiny cache contains after each of the six accesses 00, 04, 10, 44, 08, 18. Direct-mapped, block 4 throws out block 0, and at the fifth access block 0 throws out block 4: four misses, two hits. With two ways, block 4 goes to the second place of set 0, and the fifth access hits: three misses, three hits. In both caches, some places stay empty.">
<figcaption><b>Figure 27.1</b> The tiny cache after each of the six accesses, with one way and with two.</figcaption>
</figure>

<figure>
<img src="../figures/fig27-2.svg" width="680" alt="A lookup in a cache with two ways and four sets. The address is cut into tag, set number, and offset. The set number chooses one row. Both tags of this row are compared with the tag of the address at the same time. One of them is equal, and it chooses the data block. The offset chooses the word.">
<figcaption><b>Figure 27.2</b> A lookup in a cache with two ways. All tags of one set are compared at the same time.</figcaption>
</figure>

The price is visible in the figure. Each way needs its own comparator. The result of the comparison must choose the data, so the path is longer. In a model that Hennessy and Patterson show, two ways are 1.2 times as fast as four, and four are 1.4 times as fast as eight. All ways are read, although at most one contains the block, and this costs energy. In the extreme case, there is only one set, and a block can go anywhere. Such a cache is **fully associative**. It needs one comparator for each block, and so only very small ones are built in this way.

In general, with *B* bytes per block and *S* sets:

$$S = \frac{\text{size}}{B \times \text{ways}}$$

The offset has $\log_2 B$ bits, the set number has $\log_2 S$, and the tag has all the others. For example, a cache of 8 KiB with blocks of 32 bytes and 2 ways has 8192 / 64 = 128 sets. An address of 32 bits is cut into 5 bits of offset, 7 bits for the set, and 20 bits of tag.

A cache also stores more than its data. This one has 256 blocks, and each needs 256 bits of data, 20 of tag, 1 valid bit, and 1 more bit that comes in Section 27.3. Together 71,168 bits, 8.6% more than the 8 KiB in its name.

### Check yourself

1. The same cache: into which set does the address 0x1234 go, and what are its tag and offset?
2. A cache of 32 KiB has blocks of 64 bytes and 8 ways. How many sets has it? Which addresses go to the same set as address 0?

<details><summary>Answers</summary>

1. 0x1234 = 4660. The offset is 4660 mod 32 = 20. The block is 145, and 145 mod 128 = 17 is the set. The tag is 1.
2. 32768 / (64 × 8) = 64 sets. All addresses from 0 to 63, and all that differ from these by a multiple of 64 × 64 = 4096 bytes.

</details>

## 27.2 Choices of the designer

### Five programs

To compare designs, one needs programs. We wrote five small ones for the simulator of Lab 27. All miss rates in this chapter come from it, and a second program that is built differently checked them. The programs are small, and their instructions fit into any instruction cache, so we did not count those. In large server programs, instruction misses are important, too. Each uses memory in its own way:

| name | what it does | data |
|---|---|---|
| `sort` | quicksort of 16,384 numbers | 64 KiB |
| `blur` | makes each point of a picture the average of its neighbors | 128 KiB |
| `turn` | turns a table of 160 × 160 numbers: reads rows, writes columns | 200 KiB |
| `list` | follows a linked list through nodes in random order | 105 KiB |
| `words` | counts keys in a hash table; a few keys are very common | 64 KiB |

The **miss rate** is the number of misses divided by the number of accesses.

### Size

<figure>
<img src="../figures/fig27-3.svg" width="680" alt="Misses of all accesses against the size of a cache with two ways, for five programs. blur is low from the start. sort falls slowly. words falls at 8 kilobytes. turn and list stay high until the cache is large.">
<figcaption><b>Figure 27.3</b> Miss rate against size. Two ways, blocks of 32 bytes.</figcaption>
</figure>

A larger cache misses less. But look at the shapes. `blur` is content with 1 KiB, because it needs only a few rows of the picture at a time. `turn` shows no improvement at all up to 8 KiB, and then it falls. The amount of data that a program uses in a short time is called its **working set**. As long as the working set does not fit, the cache is of little use. When it fits, the misses disappear almost at once. If one tells you the miss rate of a cache without the program, one tells you nothing.

### Ways

**Table 27.1** Misses per 100 accesses. 8 KiB, blocks of 32 bytes.

| ways | `sort` | `blur` | `turn` | `list` | `words` |
|---|---|---|---|---|---|
| 1 | 2.74 | **32.14** | 53.76 | 34.66 | 14.20 |
| 2 | 2.67 | **1.32** | 53.69 | 34.72 | 6.63 |
| 4 | 2.68 | 1.32 | 53.69 | 34.68 | 7.16 |
| 8 | 2.69 | 1.32 | 53.69 | 34.66 | 7.42 |

The number for `blur` is a small disaster. The program reads one picture and writes another. They lie exactly 64 KiB apart. So in a direct-mapped cache of 1, 2, 4, up to 64 KiB, each point of the new picture has the same place as its old one. They push each other out at every step. A cache of 64 KiB with one way is worse here than one of 1 KiB with two.

From 2 to 8 ways, little happens. In `words`, it even gets slightly worse. That is not an error. The rule for choosing which block leaves is only a guess, and with other sets, other guesses are wrong.

And `turn` does not improve at all, not even with 16 ways. Why? It writes one column, so it touches 160 rows, each 640 bytes after the other. 640 bytes are 20 blocks. With 128 sets, steps of 20 blocks reach only every fourth set, 32 sets. In each, there are 2 places: 64 blocks for 160 rows. With more ways there are fewer sets, and the calculation always gives 64. A fully associative cache of the same size has room for 256 blocks and would remove three quarters of the misses. Remember this for Chapter 28: steps with a large power of two as a factor use only a part of the cache.

### Which block leaves?

If a set is full, one block must go. The most common idea is **LRU**, *least recently used*: throw out the one that was not used for the longest time. Two alternatives are cheaper. **FIFO** throws out the one that came first. **Random** needs no memory at all.

For our programs, FIFO is at most a little worse: 8.94 against 7.42 for `words` with 8 ways, and nearly the same for the others. LRU has its own bad case: a loop over 9 blocks of a set with 8 ways. It always throws out exactly the block that comes next, and every access misses. A random choice would do better.

True LRU must know the order of all blocks in the set. For 8 ways, there are 8! = 40,320 orders, so 16 bits per set, and they change with every access. Real designs use an approximation, for example **tree-PLRU**. Imagine the 8 blocks as the leaves of a tree. Each of the 7 inner nodes has one bit that says in which half the next victim is. An access sets the bits on its path so that they point *away* from the block used. A bit that already points away stays as it is. To find a victim, follow the bits. For 4 ways, with 3 bits (Figure 27.4):

- All bits are 0, which means "left". Use block 0: the root now points right, and the left node points to block 1.
- Use block 2: the root points left again, and the right node points to block 3.
- The victim is found by going left, then to block 1. This one was never used. Good.

<figure>
<img src="../figures/fig27-4.svg" width="680" alt="Three trees over the blocks 0 to 3. At the start, all three bits are 0 and point left, so the next victim is block 0. After the use of block 0, the root points right and the left node points to block 1. The next victim is block 2. After the use of block 2, the root points left and the right node points to block 3. The next victim is block 1.">
<figcaption><b>Figure 27.4</b> The three bits of tree-PLRU for 4 ways. Whoever follows the arrows from the root finds the next victim.</figcaption>
</figure>

The tree guarantees that the last block used is never thrown out. It does not always find the oldest. Large caches use smarter rules, which learn what is useful (Chapter 29).

### Block size

<figure>
<img src="../figures/fig27-5.svg" width="680" alt="Misses against the block size, 8 KiB with two ways. For blur and list, larger blocks are always better. For words, 16 bytes are best, and with 256 bytes there are almost four times as many misses.">
<figcaption><b>Figure 27.5</b> Miss rate against block size. 8 KiB, two ways.</figcaption>
</figure>

A larger block brings more neighbors. This is good for `blur`. For `words`, 16 bytes are best, and with 256 bytes, there are almost four times as many misses. The hash table is used at random places, so the neighbors are useless, and they take away the room of something better: with 256 bytes, only 32 blocks fit into the cache.

There is a second price. A larger block takes longer to arrive. So one cannot choose by the miss rate alone. We need a measure of time (Section 27.4).

### Check yourself

1. A loop runs over an array of `int`s in order, much larger than the cache. What is the miss rate with blocks of 32 bytes, and with 128?
2. A set has 4 ways with LRU. The blocks A, B, C, D, A, E, B arrive (all in this set, empty at first). Which accesses hit, and which blocks leave?

<details><summary>Answers</summary>

1. 1/8 = 12.5%, and 1/32 = 3.1%. In each block, only the first access misses.
2. A, B, C, D miss. A hits. E misses and throws out B, because B is now the oldest. B misses and throws out C.

</details>

## 27.3 Writes

### Two answers

A store changes a value. Must memory know it at once?

- **Write-through**: yes. Every store goes to the cache *and* to memory. It is simple, and memory is always right. But each store uses the way to memory.
- **Write-back**: no. Only the copy in the cache changes, and a **dirty bit** says that memory is out of date. When a dirty block leaves the cache, it is written to memory. Many stores to one block then cost one transfer.

Now we can list what the hardware does at a miss:

1. Stop the pipeline.
2. Choose a victim in the set. An empty place is best.
3. If the victim is valid and dirty, write it to memory. Without this step, stores are lost.
4. Fetch the new block into this place, with its tag. Set the valid bit and clear the dirty bit.
5. Repeat the access. Now it is a hit, and a store sets the dirty bit.

Many designs put the victim into a small **write buffer** first. Then the fetch need not wait for the write.

And if a *store* misses? One can fetch the block first and then change it. This is **write-allocate**, and it fits write-back. Or one sends the value only to memory, and the cache stays as it is: **no-write-allocate**. This usually goes together with write-through.

**Table 27.2** KiB moved between an 8 KiB cache (two ways) and memory.

| | `sort` | `blur` | `turn` | `list` | `words` |
|---|---|---|---|---|---|
| write-back, write-allocate | 736 | 765 | **13,804** | 1,471 | 667 |
| write-through, no-write-allocate | 976 | 1,268 | **1,705** | 1,004 | 678 |

For `sort` and `blur`, write-back moves less, and for `words`, it makes almost no difference. For `list` and `turn`, it moves more. `list` writes into its nodes in random order while it builds the chain, so a whole block is moved for a few bytes. `turn` is the extreme case. It writes one number into a block, and the block is thrown out before the second one comes. So for 4 useful bytes, 32 are fetched and 32 are written back. Figure 27.6 shows one such store.

<figure>
<img src="../figures/fig27-6.svg" width="680" alt="One store of the program turn, which changes 4 bytes. With write-back and write-allocate, 32 bytes are fetched, 4 are changed in the cache, and 32 are written back when the block leaves: 64 bytes on the way. With write-through and no-write-allocate, only the 4 bytes go to memory. For the whole program, this makes 13,804 against 1,705 KiB.">
<figcaption><b>Figure 27.6</b> One store of <code>turn</code> that misses, with both rules. The totals are those of Table 27.2.</figcaption>
</figure>

Today, nearly all large caches use write-back, because the way to memory is the narrowest part of the machine, and several cores share it. For the bad case, there are special instructions. Programs that fill large areas use *non-temporal* stores, which avoid the cache. RISC-V has `cbo.zero`, which sets a whole block to zero without reading it first.

### The store buffer

A processor need not wait until a store is finished. It puts the address and the value into a small queue, the **store buffer**, and continues. The queue empties itself when the cache is free. Only when it is full, the processor must wait. The price: a load must look into the queue first, because the newest value may be there. You solved this in Quiz 23. With several cores, it has consequences that surprise nearly everybody (Chapter 43).

### Who else must know?

A copy can be wrong if somebody else changes the original. Three cases return in later chapters:

- A device writes into memory, for example the network card. Copies in the cache are then old (Chapter 33).
- Another core has its own cache with its own copy. The hardware must keep them equal. This is *cache coherence* (Chapter 42).
- A program writes *instructions*. Instructions have their own cache, and on RISC-V, it need not notice the stores. This is why a JIT compiler needs `fence.i` (Section 10.9).

### Check yourself

1. A loop increases the same counter 1,000 times and nothing else. How many bytes go to memory with write-through, and how many with write-back, until the block leaves? Blocks have 32 bytes.
2. Why does write-through need no dirty bit?

<details><summary>Answers</summary>

1. 4,000 bytes. With write-back, 32 bytes, once (and 32 bytes to fetch the block, in both cases, for the load).
2. Memory always has the same value. A block can be thrown away at any time.

</details>

## 27.4 The cost of misses

### Average access time

The **miss penalty** is the additional time for a miss. The *average memory access time*, or **AMAT**, is

$$\text{AMAT} = \text{hit time} + \text{miss rate} \times \text{penalty}$$

With a hit time of 1 cycle, a miss rate of 5%, and a penalty of 100 cycles, this is 6 cycles. Halve the misses, and it is 3.5. Note how small numbers decide. A hit rate of 95% sounds excellent, and yet five sixths of the time is spent waiting.

Now the question of the block size can be answered. Suppose a miss costs 40 cycles plus 1 cycle for each 4 bytes. (The penalties in this section are round numbers of our own.) For `list`:

| block | miss rate | penalty | AMAT |
|---|---|---|---|
| 8 | 70.2% | 42 | 30.5 |
| 16 | 41.1% | 44 | 19.1 |
| 32 | 34.7% | 48 | **17.7** |
| 64 | 30.5% | 56 | 18.1 |
| 128 | 27.4% | 72 | 20.7 |

The miss rate falls to the end of the table. The time does not. For `words`, 16 bytes would be best. A designer calculates this for many programs and takes a compromise.

### Two levels

A cache that is large *and* fast does not exist. So one builds two or three. The first level, L1, is small and answers in a few cycles. If it misses, the second level, L2, is asked:

$$\text{AMAT} = h_1 + m_1 \times (h_2 + m_2 \times \text{memory})$$

Here $m_2$ is the *local* miss rate of L2: the misses divided by the accesses that arrive there. It often looks terrible, 30% or 50%, because L1 has already answered all the easy ones. The *global* rate, $m_1 \times m_2$, tells more. Figure 27.7 shows both rates for `list`.

<figure>
<img src="../figures/fig27-7.svg" width="680" alt="The way of 1,000 accesses of the program list. L1 answers 653. The other 347 go on to L2, which answers 133. 214 go to memory. The local miss rate of L2 is 62 percent, the global one 21 percent.">
<figcaption><b>Figure 27.7</b> The way of 1,000 accesses of <code>list</code> through two levels, with the caches of Table 27.3. The heights are to scale. L2 looks bad only because the easy accesses never reach it.</figcaption>
</figure>

Must L2 contain everything that L1 contains? There are three answers. If yes, L2 is **inclusive**. Then L2 alone can answer whether a block is anywhere in this core, which helps when other cores ask (Chapter 42). But the copies in L1 use up room twice, and if L2 throws out a block, L1 must give it up, too, even if it is in heavy use. If a block is never in both, L2 is **exclusive**. The capacities add up, but each block that leaves L1 must be moved to L2. Many designs promise neither. The larger L1 is compared with L2, the more inclusion wastes.

The two levels have different tasks. L1 must keep up with the pipeline, so it is small, and split into one part for instructions and one for data. Then the two do not block each other (Section 23.2). L2 must avoid the way to memory, so it is large and has more ways, and a few cycles do not matter.

### In the pipeline

What does it mean for a program? The misses add cycles to the pipeline of Chapter 23:

$$\text{CPI} = \text{CPI}_0 + \frac{\text{misses}}{\text{instructions}} \times \text{penalty}$$

Here $\text{CPI}_0$ is the CPI without any misses. The number of misses per 1,000 instructions has its own name, **MPKI**. It is the miss rate times the number of accesses per 1,000 instructions, so it says directly what the misses cost the program. The miss rate alone does not. `list` and `turn` have miss rates of 35% and 54%. But `list` accesses memory only once in 11 instructions, and `turn` once in 3. So `turn` has six times as many misses per instruction.

**Table 27.3** CPI with forwarding and branches in EX. L1: 8 KiB, two ways. L2: 64 KiB, eight ways, 10 cycles. Memory: 100 cycles. The pipeline waits at every miss. The time for writing dirty blocks back is not counted.

| | misses per 1,000 instructions | no misses | only L1 | L1 and L2 |
|---|---|---|---|---|
| `sort` | 7.8 | 1.58 | 2.36 | 1.78 |
| `blur` | 4.5 | 1.15 | 1.60 | 1.63 |
| `turn` | 186.7 | 1.37 | 20.04 | 7.50 |
| `list` | 30.3 | 1.33 | 4.35 | 3.49 |
| `words` | 8.8 | 1.21 | 2.09 | 1.45 |

All the art of Chapter 23 fought for some tenths of a cycle. Here, `turn` loses 19. And L2 makes `blur` slightly *slower*. The program walks over its two pictures again and again. Together, they have 128 KiB, twice the size of L2. So a block has usually left L2 before it is needed again, and L2 only adds its 10 cycles. With 128 KiB, L2 would hold both pictures, and the CPI would fall to 1.31.

A faster clock makes this worse. Memory does not get faster with the processor. If the clock doubles, the 100 cycles become 200. A program that mostly waits gains almost nothing.

### Check yourself

1. L1 hits in 2 cycles and misses 4% of the accesses. L2 answers in 12 cycles, and 25% of what arrives there misses. Memory needs 200 cycles. What is the AMAT? What is it without L2?
2. A processor has a CPI of 1.2 without misses, 6 misses per 1,000 instructions, and a penalty of 150 cycles. Which part of the time does it wait?

<details><summary>Answers</summary>

1. 2 + 0.04 × (12 + 0.25 × 200) = 2 + 0.04 × 62 = 4.48 cycles. Without L2: 2 + 0.04 × 200 = 10.
2. The misses add 0.006 × 150 = 0.9. The CPI is 2.1, and 0.9 / 2.1 = 43% of the time is waiting.

</details>

## 27.5 The causes of misses

### Three Cs

In the 1980s, Mark Hill proposed to ask of each miss *why* it happened:

- **Compulsory**: the block is used for the first time. No size and no number of ways helps.
- **Capacity**: the block was there, but too many others came in between. It would miss in a fully associative cache of the same size, too.
- **Conflict**: the fully associative cache would have kept it. Only the fixed set is to blame.

**Table 27.4** Misses of a direct-mapped cache, 8 KiB, blocks of 32 bytes.

| | compulsory | capacity | conflict |
|---|---|---|---|
| `sort` | 2,062 | 10,479 | 842 |
| `blur` | 4,097 | 12,248 | 380,994 |
| `turn` | 6,402 | 49,434 | 178,234 |
| `list` | 3,376 | 33,338 | 721 |
| `words` | 2,050 | 10,504 | 12,492 |

Now the remedy is clear. `blur` needs a second way. `list` needs a larger cache, or smaller data. `turn` needs a different order of its accesses, and this can be done in C (Chapter 28). Without this table, one would only try things.

The division is a model, not a law of nature. "Capacity" is defined with LRU, and LRU is not perfect. There are programs in which the direct-mapped cache misses *less* than the fully associative one. Often, one counts conflicts as the difference of the two miss counts, and then the number becomes negative.

### All sizes in one run

To draw Figure 27.3, we simulated each size separately. For LRU, there is a better way. For each access, count how many *different* other blocks were used since the last use of the same block. This number is the **reuse distance**. In the sequence A B C B A, the second A has the distance 2, because only B and C came in between.

A fully associative LRU cache with *n* blocks contains exactly the *n* blocks used last. So an access hits if its distance is less than *n*, and misses otherwise. No simulation of a cache is needed. One pass over the program gives the distances, and these give the misses for *all* sizes at once. It also follows that with LRU, a larger fully associative cache never misses more often than a smaller one. For FIFO, this is false. Figure 27.8 shows the distances in the sequence above.

<figure>
<img src="../figures/fig27-8.svg" width="680" alt="The blocks in the order of their last use, after each of the accesses A, B, C, B, A. At the second B, one other block lies above B: distance 1. At the second A, two lie above A: distance 2. A cache with one block hits never, with two blocks once, with three blocks twice.">
<figcaption><b>Figure 27.8</b> The blocks in the order of their last use, after each access of A B C B A. A cache with <i>n</i> blocks contains the upper <i>n</i> rows, so it hits when the arrow starts there.</figcaption>
</figure>

**Table 27.5** Misses per 100 accesses of a fully associative cache, from one run each. Blocks of 32 bytes.

| KiB | `sort` | `blur` | `turn` | `list` | `words` |
|---|---|---|---|---|---|
| 4 | 3.38 | 1.32 | **53.69** | 36.37 | 15.11 |
| 8 | 2.74 | 1.32 | **12.82** | 34.65 | 7.55 |
| 16 | 2.19 | 1.32 | 12.81 | 32.97 | 3.39 |
| 64 | 0.71 | 1.32 | 12.28 | 21.75 | 1.16 |

Compare `turn` with Table 27.1. For its columns, 160 blocks are enough, and 8 KiB have 256. All the rest are conflicts, and no usual number of ways removes them. The reuse distance is a property of the *program*, not of a cache. In 2015, Carl Waldspurger and others showed that a sample of less than 1% of the accesses is enough. The miss rates were wrong by less than 0.01 on average. This makes the method cheap enough to run inside a real storage system and to decide how large its cache should be.

### A small cache for victims

In 1990, Norman Jouppi asked whether one can have the short hit time of a direct-mapped cache without its conflicts. His paper compares several ideas. In his six programs, 39% of the data misses were conflicts on average (4 KiB, blocks of 16 bytes). One idea is the **victim cache**. Next to the direct-mapped cache stands a tiny, fully associative one with 1 to 5 blocks. It keeps the blocks that were just thrown out. On a miss, one looks there first. If the block is there, the two blocks trade places. This costs one more cycle, not a trip to memory. If two blocks fight for one place, both are now nearby.

We tried it. One single additional block turns the 32.14% of `blur` into 1.32%, as good as a second way. But `turn` and `words` hardly improve, even with 8 blocks: 13.6% in place of 14.2% for `words`. There, not *two* blocks fight for a place, but many. Jouppi found the same spread among his programs. For three of them, one block gave about half the gain of a second way. For others, it gave almost nothing. The paper also describes *stream buffers*, which fetch the next blocks before they are requested. This attacks compulsory and capacity misses, and Chapter 29 continues there. Together, the two ideas reduced the miss rate of his first caches by a factor of two to three.

### Check yourself

1. Which kind of miss becomes rarer with larger blocks? Which one may become more frequent?
2. A program has only compulsory misses. A colleague suggests a cache of twice the size. What do you say?

<details><summary>Answers</summary>

1. Compulsory misses become rarer, because one fetch brings more neighbors. Capacity and conflict misses may increase, because fewer blocks fit.
2. It does not help. Larger blocks, or fetching blocks in advance, would.

</details>

## 27.6 Caches in real processors

### The shape of an unknown cache

Manufacturers do not always tell how their caches are built. But one can measure it. Choose *n* addresses with a fixed distance, and load them in turns. If the distance is a multiple of *sets × block size*, all addresses go to the same set. As long as *n* is at most the number of ways, everything hits. With one more, LRU always throws out the wrong one.

<figure>
<img src="../figures/fig27-9.svg" width="680" alt="Time per load against the number of addresses, on an Apple M3 Max. With a distance of 16 KiB, the time jumps after 8 addresses, with 8 KiB after 16. With 4 KiB, it stays at 1 nanosecond.">
<figcaption><b>Figure 27.9</b> Time per load on an Apple M3 Max (measured in December 2026).</figcaption>
</figure>

With a distance of 16 KiB, the time jumps after 8 addresses. With 8 KiB, it jumps after 16, and with 4 KiB after 32 (outside the figure). So halving the distance doubles the number, and the 8 at 16 KiB could mean two sets with 4 ways. We must also try a larger distance. With 32 KiB, it is again 8 (not in the figure). Now it is clear: 8 blocks fit into a set, and the addresses of one set are 16 KiB apart. The size is 8 × 16 KiB = 128 KiB. This agrees with what the operating system reports. We never opened the chip. We only used a clock.

One detail does not fit. With true LRU, all 9 loads would miss, and the time would jump to the 6 ns of L2 (Section 1.7) at once. It rises slowly instead. So this cache probably uses another rule, and some of the 9 blocks survive. For counting ways, only the first rise matters.

The same trick has a dark side. A program can find out which sets *another* program has used, because its own blocks are missing there afterward. If the other program looked up a table with a secret key, the sets betray the key. Attacks through the cache have been shown on real encryption programs since 2003, first on DES and in 2005 on AES. Therefore, good encryption code never uses a secret as an address or as a condition.

### Why 8 ways?

8 ways of 16 KiB look like an accident, but they are not. On this Mac, the operating system manages memory in *pages* of 16 KiB. The addresses that a program uses are not the real addresses in memory. They must be translated first, and that takes time (Chapter 31). Only the lowest 14 bits, the place within the page, stay the same. If the set number and the offset fit into these 14 bits, the cache can read the set *while* the address is translated. The tags are compared afterward. So one way may not be larger than a page, if this simple trick is to work.

On x86, pages have 4 KiB. So for many years, the L1 data caches of Intel's processors had 32 KiB: 8 ways of 4 KiB. When Intel wanted 48 KiB in 2019, with its *Sunny Cove* cores, it took 12 ways. A page size that Intel fixed in 1985, for the 80386, still shapes the hardware of today. A design may break the rule, but then it needs extra hardware, because one block could lie in two different sets. Figure 27.10 shows the address bits of both processors.

<figure>
<img src="../figures/fig27-10.svg" width="680" alt="The lowest bits of an address in two processors. Apple M3 Max: the page has 16 KiB, so 14 bits stay the same. 7 bits of offset and 7 bits of set number use them all: 16 KiB per way, 128 KiB with 8 ways. Intel: the page has 4 KiB, so 12 bits stay the same: 6 bits of offset and 6 of set number: 4 KiB per way, 32 KiB with 8 ways, 48 KiB with 12.">
<figcaption><b>Figure 27.10</b> Which bits of the address choose the set. In both designs, offset and set number together are exactly as long as the place within the page.</figcaption>
</figure>

### Do not wait

Our pipeline stops at a miss. Large processors continue. Their caches are **non-blocking**: they remember the miss in a small table and accept further accesses. David Kroft described this in 1981. Each entry of the table is called a *miss status holding register*, or **MSHR**. It contains the number of the missing block, and who waits for it. If a second load needs the same block, it is added to the entry, and memory is asked only once. The number of entries limits how many misses can be on the way at the same time.

This changes the calculation. If four misses overlap, together they cost little more than one. So the formula of Section 27.4 counts too much for such processors. A linked list cannot profit: the address of the next node is in the block that is still missing. This is why a list can be ten times slower than an array, although both have the same number of misses. This is one reason to prefer arrays and flat hash tables (Chapter 28).

Another small trick is **critical word first**: memory sends the word that is needed first, and the rest of the block afterward.

### Check yourself

1. A processor uses pages of 4 KiB and blocks of 64 bytes. It shall have an L1 cache of 64 KiB with the trick of parallel translation. How many ways does it need at least?
2. Two programs have 1,000 misses each. One adds up an array, the other follows a list. The processor allows 10 misses at a time, each takes 100 ns. Estimate both times.

<details><summary>Answers</summary>

1. 64 / 4 = 16 ways.
2. The array: about 1,000 × 100 / 10 = 10,000 ns = 10 µs. The list: 1,000 × 100 ns = 100 µs.

</details>

## Summary

- A cache keeps copies of blocks. The address is cut into tag, set number, and offset. The tag tells which block is there.
- More ways avoid conflicts and cost comparators, time, and energy. From one to two ways, the gain is often large. After that, it is small.
- Larger blocks bring neighbors, but fewer blocks fit, and each takes longer to come.
- Write-back collects stores in the cache. It needs a dirty bit, and it wastes work if only a small part of a block is used.
- AMAT = hit time + miss rate × miss penalty. A few percent of misses can take most of the time.
- Misses are compulsory, capacity, or conflict misses, and each kind has its own remedy.
- The reuse distance of the accesses gives the misses of all fully associative LRU caches at once.
- Real caches do not stop at a miss, and their shape is connected with the page size.

This chapter leaves out how to write programs for the cache (Chapter 28), prefetching and modern replacement rules (Chapter 29), DRAM itself (Chapter 30), the controller of a cache as a circuit (Chapter 29), and the coherence of several caches (Chapter 42).

## Lab 27. A cache in the simulator

In this lab, you build a cache that only counts. The simulator of Lab 22 reports each load and store to it. The file `cache.h` describes everything. The files are in [lab-27.zip](https://leorium.com/arch/downloads/lab-27.zip).

1. **Predictions.** Fill in `predict.h`.
2. **Addresses.** Write `split` and `storage_bits`.
3. **One cache.** Write `cache_access` for any size, any number of ways, LRU and FIFO, write-back and write-through. First, tiny traces that you can follow on paper are tested, then 20,000 random accesses.
4. **Time and causes.** Write `amat` and `three_cs`.
5. **Five programs.** The programs of Section 27.2 run on your simulator. You must get the numbers of Table 27.1.

Run the tests with `sh run.sh`. At the start, none of the 29 checks passes.

Then one task without a test. Write a short sequence of addresses and send it through `cache_access`, so that a direct-mapped cache of 8 KiB has at most *two thirds* of the misses of one with two ways and LRU. Explain in three sentences why. If you like, also find out the number of ways of your own L1 cache. Section 27.6 describes the method: measure the time per load for *n* addresses with a fixed distance, and watch at which *n* it jumps.

<details><summary>Hints</summary>

- Division and remainder are enough for `split`. All sizes are powers of two, so the compiler makes shifts from them.
- Store in each block the time of its last use for LRU, and the time of its arrival for FIFO. The block with the smallest time leaves. An invalid place is always better than any victim.
- The order in a miss: find the victim, write it back if it is dirty, fetch the new block, and mark it dirty if the access is a store and the cache uses write-back.
- For `three_cs`, use two caches of your own type side by side. The fully associative one has `bytes / block` ways.
- Struct arrays with 4,096 blocks are large. Take them from the heap or make them `static`.

</details>

## Quiz 27

Allow 50 minutes, on paper, without a computer. Questions 9 to 12 are of the kind that a graduate course asks.

1. A cache has 16 KiB, blocks of 64 bytes, and 4 ways. Addresses have 32 bits. How many bits have offset, set number, and tag?
2. What are the valid bit and the dirty bit for?
3. A direct-mapped cache has 8 places for blocks of 4 bytes and is empty. A program loads the addresses 0, 4, 32, 0, 36, 4, 8. Which accesses hit?
4. The same with two ways, 4 sets, and LRU.
5. The hit time is 1 cycle, the miss rate 2%, and the penalty 80 cycles. What is the AMAT? Which is better: halving the miss rate, or reducing the penalty to 50 cycles?
6. A program reads an array of 4-byte numbers with a step of 16 bytes. The array is much larger than the cache. What is the miss rate with blocks of 64 bytes?
7. Why has a cache with 8 ways not always fewer misses than one with 2 ways of the same size?
8. Why does a processor have separate L1 caches for instructions and data, but one common L2?
9. An engineer can build the L1 cache with 1 way and a clock of 0.50 ns, or with 4 ways and a clock of 0.55 ns. The programs have a CPI of 1.3 without misses and 0.35 data accesses per instruction. The miss rates are 4.5% and 3.0%. A miss costs 40 ns in both cases. (a) Calculate the time per instruction for both. (b) At which miss penalty are both equal? (c) Which one would you choose for a small controller whose memory answers in 10 ns?
10. A function calculates the sum of two arrays, `z[i] = x[i] + y[i]`, for 4,096 `int`s. All three arrays lie directly behind each other in memory, each 16 KiB. The L1 cache has 16 KiB, blocks of 64 bytes, and is direct-mapped, with write-allocate. (a) What is the miss rate? (b) What is it with 4 ways? (c) The engineer may not change the hardware. Which change in the program helps? (d) What would happen with 2 ways and LRU?
11. You measure an unknown cache with the method of Section 27.6. With distances of 4 KiB and 8 KiB, the time jumps after 12 addresses. With 2 KiB, it jumps after 24. (a) What are the number of ways and the size? (b) A colleague tries a distance of 6 KiB. After how many addresses does the time jump? (c) The curve does not jump, but rises slowly after 12. What might be the reason?
12. A company plans a processor for a key-value store: a hash table of 100 GB, with random requests for values of 100 bytes. The proposal has an L3 cache of 512 MB, "because large caches make servers fast". (a) Which fraction of the requests would hit in L3, if all keys are equally likely? (b) How does the answer change if 90% of the requests go to 0.1% of the keys? (c) What would you measure before deciding? (d) Name something else that the silicon could be used for.

<details><summary>Answers</summary>

1. Offset 6. Sets: 16384 / (64 × 4) = 64, so 6 bits. Tag: 32 - 12 = 20.
2. The valid bit says that the place contains a block at all. The dirty bit says that the block is newer than memory and must be written back before it is thrown out.
3. The blocks are 0, 1, 8, 0, 9, 1, 2, and the places 0, 1, 0, 0, 1, 1, 2. All miss: 8 throws out 0, 0 throws out 8, 9 throws out 1, and 1 throws out 9.
4. Sets 0, 1, 0, 0, 1, 1, 2. Miss, miss, miss, hit (0), miss, hit (1), miss.
5. 1 + 0.02 × 80 = 2.6 cycles. Half the miss rate gives 1.8, and a penalty of 50 gives 2.0. Halving the miss rate is better.
6. Each block of 64 bytes contains 4 of the numbers used. The first misses: 25%.
7. With 8 ways, there are fewer sets, and the blocks are mixed differently. LRU makes different mistakes. If a program runs through 9 blocks of one set in a loop, LRU with 8 ways always misses.
8. The pipeline fetches an instruction and reads data in the same cycle. One common cache would need two entrances. At L2, there are few accesses, so nobody is in the way. And a common cache can divide its room as the program needs it.
9. (a) 1 way: 1.3 × 0.50 + 0.35 × 0.045 × 40 = 0.65 + 0.63 = 1.28 ns. 4 ways: 1.3 × 0.55 + 0.35 × 0.03 × 40 = 0.715 + 0.42 = 1.135 ns. The 4 ways are better. (b) 0.65 + 0.01575 *p* = 0.715 + 0.0105 *p*, so *p* = 0.065 / 0.00525 = 12.4 ns. (c) The direct-mapped one. It is a little faster at 10 ns, smaller, and needs less energy.
10. (a) `x[i]`, `y[i]`, and `z[i]` have the same place. Each access throws out the block of the one before. 100%. (b) All three fit into one set. Each block has 16 `int`s: 1/16 = 6.25%. (c) Put a gap of one or more blocks between the arrays, or put the three values of one index into one `struct`. (d) Three blocks compete for two places in a circle, and LRU always throws out the next one: 100% again.
11. (a) From 4 to 8 KiB, the number stays 12, so at 4 KiB, all addresses are already in one set. 12 ways, 4 KiB each: 48 KiB. (b) 6 KiB is 1.5 times 4 KiB. The addresses 0, 12, 24 KiB, … go to one set, and 6, 18, 30 KiB, … to another. So two sets are used, and the time jumps after 24. (c) The rule is perhaps not LRU. With a random or approximate rule, some of the blocks survive. Or another program disturbs the measurement.
12. (a) 0.5 GB / 100 GB = 0.5%. The cache is almost useless for the values. (b) 0.1% of 100 GB is 100 MB. They fit, and nearly 90% of the requests may hit. (c) The real distribution of the keys, and how fast it changes. The misses per 1,000 instructions of the existing servers, and what they are: instructions, the table, or the network. One can also simulate several sizes with recorded accesses. (d) More cores, more connections to memory, or more misses at a time, because the requests are independent of each other.

</details>

If you missed question 1, 3, or 4, read Section 27.1 again; for 6, 7, and 10, Section 27.2; for 2, 27.3; for 5, 8, and 9, 27.4; for 12, 27.2 and 27.6; and for 11, 27.6.

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| cache | 快取 | block, cache line | 區塊、快取行 |
| hit, miss | 命中、未命中 | tag | 標籤 |
| direct-mapped | 直接對映 | set-associative | 集合關聯 |
| fully associative | 完全關聯 | way | 路 |
| valid bit | 有效位元 | dirty bit | 髒位元 |
| replacement policy | 替換策略 | least recently used (LRU) | 最近最少使用 |
| write-through | 直寫 | write-back | 寫回 |
| write-allocate | 寫入配置 | store buffer | 儲存緩衝區 |
| miss rate | 未命中率 | miss penalty | 未命中代價 |
| working set | 工作集 | conflict miss | 衝突未命中 |
| victim cache | 犧牲快取 | non-blocking cache | 非阻塞快取 |
| inclusive, exclusive | 包含式、互斥式 | reuse distance | 重用距離 |

## References

1. John L. Hennessy and David A. Patterson, *Computer Architecture: A Quantitative Approach*, 6th ed., Morgan Kaufmann, 2019. Section 2.3, "Ten Advanced Optimizations of Cache Performance", pp. 94–118. Figure 2.8 (p. 96) is the model for the time of more ways. Its numbers depend on the size and the process.
2. Norman P. Jouppi, "Improving Direct-Mapped Cache Performance by the Addition of a Small Fully-Associative Cache and Prefetch Buffers", *ISCA 1990*, pp. 364–373. [doi:10.1145/325164.325162](https://doi.org/10.1145/325164.325162). Worth reading in full. It is a model of how to argue with simulations: a problem, several ideas, and a figure for each question. It used six programs and first-level caches of 4 KiB, which are small today.
3. David Kroft, "Lockup-Free Instruction Fetch/Prefetch Cache Organization", *ISCA 1981*. Reprinted in *25 Years of the International Symposia on Computer Architecture*, 1998, pp. 195–201. [doi:10.1145/285930.285979](https://doi.org/10.1145/285930.285979). Worth reading in full. It is the beginning of the non-blocking cache.
4. Wm. A. Wulf and Sally A. McKee, "Hitting the Memory Wall: Implications of the Obvious", *SIGARCH Computer Architecture News* 23(1), 1995, pp. 20–24. [doi:10.1145/216585.216588](https://doi.org/10.1145/216585.216588).
5. Mark D. Hill, [*Aspects of Cache Memory and Instruction Buffer Performance*](https://www2.eecs.berkeley.edu/Pubs/TechRpts/1987/5701.html), doctoral thesis, University of California, Berkeley, 1987 (report UCB/CSD-87-381). The three Cs.
6. R. L. Mattson, J. Gecsei, D. R. Slutz, and I. L. Traiger, "Evaluation Techniques for Storage Hierarchies", *IBM Systems Journal* 9(2), 1970, pp. 78–117. [doi:10.1147/sj.92.0078](https://doi.org/10.1147/sj.92.0078). The reuse distance.
7. Carl A. Waldspurger, Nohhyun Park, Alexander Garthwaite, and Irfan Ahmad, ["Efficient MRC Construction with SHARDS"](https://www.usenix.org/conference/fast15/technical-sessions/presentation/waldspurger), *FAST 2015*, pp. 95–110. The sampling.
8. Yukiyasu Tsunoo, Teruo Saito, Tomoyasu Suzaki, Maki Shigeri, and Hiroshi Miyauchi, "Cryptanalysis of DES Implemented on Computers with Cache", *CHES 2003*, pp. 62–76. [doi:10.1007/978-3-540-45238-6_6](https://doi.org/10.1007/978-3-540-45238-6_6). The attack on DES.
9. Daniel J. Bernstein, ["Cache-timing attacks on AES"](https://cr.yp.to/antiforgery/cachetiming-20050414.pdf), 2005. One of the first practical attacks on AES through the cache.
10. Dag Arne Osvik, Adi Shamir, and Eran Tromer, "Cache Attacks and Countermeasures: The Case of AES", *CT-RSA 2006*, pp. 1–20. [doi:10.1007/11605805_1](https://doi.org/10.1007/11605805_1). The other one, published first in 2005.
