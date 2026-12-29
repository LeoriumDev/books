# Chapter 29. Advanced caches

A cache answers two questions all day long: *what do I throw out?* and *what should I fetch before anybody asks?* Chapter 27 gave the simplest answers: the block that was used longest ago, and nothing. In a small cache, that is nearly good enough. In a large one, it can waste most of the space.

Both are questions about the future. A cache cannot know the future, but it can watch the past, make a guess, and *check later whether the guess was right*. This is the idea of the whole chapter. Branch prediction (Chapter 35) works in the same way.

By the end of this chapter, you can:

- name the best possible replacement, and explain why nobody can build it but everybody needs it
- explain how RRIP and a duel between sets protect a cache from loops and scans
- describe a prefetcher, and judge it by accuracy, coverage, and time
- say when prefetching makes a program slower, and what a programmer can do for it
- compare inclusive and exclusive levels, and protect a program from its neighbors in a shared cache
- draw the controller of a cache as a machine with four states

You need Chapters 27 and 28.

## 29.1 The best possible replacement

### A loop that is one block too long

A cache has 4 places, and a loop reads 5 blocks again and again: A B C D E A B C D E … What does LRU do? When E comes, it throws out A, the block used longest ago. But A is exactly the one that comes next. It throws out B for A, and then B comes. *Every* access misses, although 4 of the 5 blocks would fit.

This is called **thrashing**, and it is not rare. A loop over an array that is a little larger than the cache does it.

<figure>
<img src="../figures/fig29-1.svg" width="680" alt="The loop A B C D E three times, with 4 places. With LRU, all 15 accesses miss. With OPT, the first 5 miss, and after that only 2 of 10.">
<figcaption><b>Figure 29.1</b> The loop A B C D E in a cache with 4 places. Colored: a hit.</figcaption>
</figure>

### Belady's rule

László Bélády asked in 1966 what the best rule would be if one knew the future. The answer is simple: **throw out the block whose next use is farthest away.** It is called *OPT*, or Belady's rule. No other rule has fewer misses.

Why? Suppose somebody throws out X, although Y is needed later than X. Follow both choices from here on. Until X is needed, the caches are equal except for this one place. Then the other one has a miss, and OPT has a hit. OPT pays for Y at some time, but later, so it is never behind.

In the loop with 5 blocks, OPT gives up one block now and then, and keeps the others. After the first round, it misses only 1 of 4 accesses. In general, for a loop with *n* blocks and *c* places:

$$\text{miss rate} = \frac{n - c}{n - 1}$$

LRU has 100% as soon as *n* is larger than *c*.

One cannot build OPT, since it needs the future. But one can calculate it *afterward*, from a recording. Then one knows how much is possible at all. If LRU has 2.7% misses and OPT 2.3%, one need not search for something better. If it is 82% and 11%, one should.

### Four patterns

- *Recent*: what was used just now is used again soon. LRU is right.
- *Loop*: larger than the cache. LRU is as wrong as possible. The right thing: keep a part, and give up the rest.
- *Scan*: a long row of blocks that are used once and never again, for example when a database reads a whole table. LRU throws out everything useful for them.
- *Mixed*: a working set, with a scan from time to time. This is the usual case in large programs.

### Check yourself

1. A cache with 2 places, and the accesses A B C A B C B A. Count the misses with LRU and with OPT.
2. A loop over 9 MiB runs in a cache with 8 MiB (blocks of 64 bytes). What are the miss rates of LRU and OPT? What would you change in the *program*?
3. Would LRU be better if it knew which blocks are dirty?

<details><summary>Answers</summary>

1. LRU: A B C A B C miss, then B hits, and A misses: 7. OPT: A, B miss. C misses and replaces B (A comes first). A hits. B misses and replaces A (C comes first). C hits, B hits, A misses: 5.
2. LRU 100%. OPT: about 1/9 = 11%. In the program: blocking, so that each part of 4 MiB, say, is finished before the next (Section 28.2).
3. Not fewer misses, but perhaps less traffic: a clean block can simply be dropped, a dirty one must be written back.

</details>

## 29.2 A guess for each block

### Two decisions

A replacement policy has two parts: which block *leaves*, and how a *new* one is treated. The second one matters more than one thinks. LRU treats each new block as the most important one of all. After a scan, the cache is full of blocks that have never been used a second time.

Moinuddin Qureshi and others showed in 2007 how much lies in this. They kept LRU and changed only the place of the *new* block in the order: at the end, as the next one to leave. Now a scan or a loop uses only one place per set, and the rest stays.

### Two bits

RRIP, by Aamer Jaleel and others (2010), makes a guess for each block in 2 bits: *when will it be used again?*

<figure>
<img src="../figures/fig29-2.svg" width="680" alt="A scale from 0, soon, to 3, in the distant future. A hit moves a block to 0. SRRIP puts a new block at 2, BRRIP usually at 3. A block with 3 leaves. If nobody has 3, all move one step to the right.">
<figcaption><b>Figure 29.2</b> The guess of RRIP. A new block has to prove itself.</figcaption>
</figure>

1. A new block gets a 2: probably not soon.
2. If it is used again, it gets a 0: soon.
3. The victim is the first block with a 3. If there is none, all are increased by 1 until there is one.

A block from a scan comes with 2, ages to 3, and leaves. A block that has been used twice has a 0 and survives several rounds of this. This is **SRRIP**. It needs 2 bits per block. True LRU needs 4 for 16 ways, and must change many of them at each hit.

Follow a set with 4 ways and the guesses 0, 2, 0, 1 (blocks P, Q, R, S). A new block X comes: nobody has a 3, so all are increased by one, 1, 3, 1, 2, and Q leaves. X comes with 2. Now another new one, Y: 1, 2, 1, 2 becomes 2, 3, 2, 3. X leaves already. P, R, and S are still there. Figure 29.3 shows all five states.

<figure>
<img src="../figures/fig29-3.svg" width="680" alt="A set with four ways in five steps. at the start: P 0, Q 2, R 0, S 1. X comes: all + 1: P 1, Q 3, R 1, S 2. Q out, X in: P 1, X 2, R 1, S 2. Y comes: all + 1: P 2, X 3, R 2, S 3. X out, Y in: P 2, Y 2, R 2, S 3. P, R, and S survive both new blocks.">
<figcaption><b>Figure 29.3</b> The set with the blocks P, Q, R, and S. The two new blocks replace each other, and the proven ones stay.</figcaption>
</figure>

But in a *loop* that is too long, SRRIP fails like LRU: all blocks come with 2, and nobody is used in time. For this, there is **BRRIP**: a new block gets a 3, so it leaves at once. Only about 1 of 32, by chance, gets a 2. In this way, a part of the loop slowly settles in the cache and stays.

Why by *chance*? Our first version counted: each 32nd new block. With a loop of 1,024 blocks, these were always the same 32 blocks, and they belonged to only 2 of the 64 sets. In these two, *every* block got a 2, as in SRRIP. In the other 62, no block ever did. The miss rate stayed at 100%. The counter had marched in step with the loop. Then we took 31, and it happened again in the duel of the next section, where 62 of the 64 sets move the counter. A small random number generator does not march in step with anything.

### A duel

SRRIP is good for scans, BRRIP for loops, and for ordinary programs, BRRIP is bad. Which one should a processor use? It tries both, *all the time* (Figure 29.4):

- A few sets always use SRRIP, a few others always BRRIP. These are the *leaders*, for example 1 of 32 each.
- A counter goes up when an SRRIP leader misses, and down when a BRRIP leader does.
- All other sets follow the side with fewer misses.

<figure>
<img src="../figures/fig29-4.svg" width="680" alt="64 sets in two rows of 32. The first set of each row always uses SRRIP, the last one always BRRIP. A miss in an SRRIP leader adds 1 to a counter from 0 to 1,023, a miss in a BRRIP leader subtracts 1. Below 512, the other 60 sets use SRRIP, from 512 on BRRIP.">
<figcaption><b>Figure 29.4</b> A duel in the cache of our model. Four sets always do the same and pay for the test. The other 60 profit from it.</figcaption>
</figure>

This is **set dueling** (also by Qureshi and others). It costs one counter with 10 bits for the whole cache. The trick is worth remembering outside of hardware, too: let a small part of the real work run with each method, measure, and give the rest to the winner. Companies test new versions of a website like this.

### Measured

**Table 29.1** Misses per 100 accesses. 512 blocks in 64 sets with 8 ways, 100,000 accesses with typical patterns.

| pattern | LRU | SRRIP | BRRIP | duel (DRRIP) | OPT |
|---|---|---|---|---|---|
| loop, 10% larger than the cache | 81.6 | 81.6 | 28.5 | 30.4 | 10.7 |
| loop, twice as large | 100 | 100 | 60.4 | 61.9 | 53.8 |
| recent blocks | 1.0 | 1.2 | 1.4 | 1.2 | 0.8 |
| working set and scans | 52.7 | 43.4 | 40.7 | 41.1 | 40.3 |
| recent, then a loop | 50.7 | 50.7 | 34.1 | 32.2 | 27.8 |

The duel is never the worst, and in the last row, it is better than each of its parts: the counter changes sides in the middle. The price is small but not zero, since the leaders of the losing side keep missing.

(Why does LRU have 81.6 and not 100 in the first row? The loop has 563 blocks. 13 sets get only 8 of them, and these fit.)

### Check yourself

1. A set has the guesses 1, 1, 3, 0 in its ways 0 to 3. The block in way 3 hits, then a new block comes (SRRIP), then another one. What are the guesses, and which ways were replaced?
2. Why does BRRIP not give *every* new block a 3?
3. In a duel with 1,024 sets, 32 lead for each side. Method A has 20% misses, method B 10%. What does the duel cost, compared with B everywhere?

<details><summary>Answers</summary>

1. The hit: 1, 1, 3, 0 (it already has 0). New: way 2 leaves and gets 2: 1, 1, 2, 0. Another: +1 gives 2, 2, 3, 1: way 2 leaves again and gets 2: 2, 2, 2, 1.
2. Then the one place with a 3 would be used again and again, and the other blocks would not even age. A new block could stay only if it is used again before the next miss in its set. If the program moves on to a new loop, this never happens: the old blocks stay forever, although nobody needs them. The rare 2 lets the new ones in.
3. 32 of 1,024 sets have 10 points more: 0.3 points on average, so 10.3%.

</details>

## 29.3 Is it better for *my* program?

### A sobering test

We took the five programs of Section 27.2, and a cache of 32 KiB with 16 ways:

**Table 29.2** Misses per 100 accesses of real programs. Blocks of 32 bytes.

| | LRU | SRRIP | BRRIP | duel | OPT |
|---|---|---|---|---|---|
| `sort` | 1.60 | 1.60 | 1.60 | 1.60 | 1.15 |
| `blur` | 1.32 | 1.32 | 1.32 | 1.32 | 1.01 |
| `turn` | 12.72 | 16.82 | **48.19** | 17.78 | 11.39 |
| `list` | 29.47 | 29.70 | 29.45 | 29.83 | 18.72 |
| `words` | 2.66 | 2.77 | 2.77 | 2.77 | 1.81 |

LRU is nearly always the best of the four that one can build. For `turn`, BRRIP is a disaster: 160 rows are used again shortly afterward, but it throws them out before. The duel prevents the worst, but still loses. Figure 29.5 puts both tables on one scale.

<figure>
<img src="../figures/fig29-5.svg" width="680" alt="Misses per 100 accesses with LRU, the duel, and OPT. loop, 10% too long: 81.6, 30.4, 10.7. loop, twice too long: 100.0, 61.9, 53.8. recent blocks: 1.0, 1.2, 0.8. working set and scans: 52.7, 41.1, 40.3. recent, then a loop: 50.7, 32.2, 27.8. sort: 1.6, 1.6, 1.1. blur: 1.3, 1.3, 1.0. turn: 12.7, 17.8, 11.4. list: 29.5, 29.8, 18.7. words: 2.7, 2.8, 1.8.">
<figcaption><b>Figure 29.5</b> Misses with LRU, with the duel, and with OPT. Above, the duel comes close to the best possible. Below, it brings nothing, and for <code>turn</code> it is worse than LRU.</figcaption>
</figure>

Are the papers wrong? No. They look at another place: the *last* level, with megabytes. The accesses that arrive there have been filtered. Everything that is used again soon hits in L1 and L2. What is left is the long loops, the scans, and the noise. There, LRU has nothing left to be right about. In 2010, Jaleel and others simulated large programs. On one core with a last level of 2 MB, the duel had 10% more throughput than LRU on average. With four cores that share 8 MB, it was 9%. For the L1 cache, with its fast hits and local accesses, simple rules have remained.

The lesson is general: a rule is not good or bad, but good *for a stream of accesses*. Ask where the numbers were measured.

### Learning from the best

The newest rules ask a different question: *who* brought this block? A load instruction in a scan always brings useless blocks, one in a search tree always useful ones. So one keeps a table of small counters, indexed by the address of the load instruction. If blocks of this instruction were used again in the past, new ones from it get a 0, otherwise a 3.

Akanksha Jain and Calvin Lin went a step further in 2016 (*Hawkeye*). For a few sets, the hardware records the last accesses and calculates *what OPT would have done* with them. This is possible, because it is the past. OPT is the teacher, and the table learns for each load instruction whether OPT would have kept its blocks. It cost 16 KB for a cache of 2 MB. The programs that use the memory heavily became 8.4% faster than with LRU on average, against 6.2% for the best rule before.

### Check yourself

1. A database reads large tables from beginning to end, and also has a small index that is used all the time. Which rule would you choose for its *software* cache of disk pages, and why not LRU?
2. Why is a table indexed by the load instruction more useful than one indexed by the address of the block?

<details><summary>Answers</summary>

1. A scan would throw the index out of an LRU cache. So give pages from a scan a low place when they come in, or a small area of their own, and move a page up only when it is used again. (PostgreSQL uses a small ring of buffers for large scans, and MySQL inserts new pages in the middle of its list.)
2. There are few load instructions, and each behaves in the same way for millions of blocks. So the table is small, and it knows something even about a block that has never been seen before.

</details>

## 29.4 Fetching before the question

### Four kinds

The best miss is one that never happens. A **prefetcher** watches the addresses and fetches what will probably come next. Figure 29.6 shows four kinds.

- **Next line**: after block *n*, fetch *n* + 1. Simple, and often right. It has no memory at all.
- **Stream**: recognize that several neighboring blocks were read one after another, and then run ahead of the program. Norman Jouppi proposed this in 1990 with a small buffer *next* to the cache, so that a wrong guess throws nothing out. Four of them removed 43% of the data misses in his six programs.
- **Stride**: remember for each *load instruction* the last address and the step. With this, one recognizes `a[i].price` in a table with records of 200 bytes, even if several arrays take turns.
- **Region**: remember which blocks of a page are used together, and fetch all of them at the first touch.

<figure>
<img src="../figures/fig29-6.svg" width="680" alt="Four rows of 16 neighboring blocks. Next line: the program reads block 4, block 5 is fetched. Stream: after reads of three neighbors, the next four blocks are fetched. Stride: after four reads with a distance of 3 blocks, the blocks 3 and 6 further on are fetched. Region: at the first read in a page, the three other blocks that were used last time are fetched.">
<figcaption><b>Figure 29.6</b> What the four kinds fetch, and after which reads. Each row shows 16 neighboring blocks.</figcaption>
</figure>

The table of a stride prefetcher has one entry per load instruction:

**Table 29.3** One entry while a loop reads 1000, 1200, 1400, 1600, 1800

| address | step | trust | fetches |
|---|---|---|---|
| 1000 | – | 0 | |
| 1200 | 200 | 0 | |
| 1400 | 200 | 1 | |
| 1600 | 200 | 2 | 1800, or further ahead |
| 1800 | 200 | 3 | 2000, or further ahead |

The *trust* is the important column. If the step changes, it falls to 0, and the prefetcher is silent until it has seen the new step several times.

### Inside of the Mac

We let a program follow a chain: each block contains the number of the next one. The processor cannot know the next address before the block has arrived, so without help, each step would take the full time. But we lay the chain in different orders:

<figure>
<img src="../figures/fig29-7.svg" width="680" alt="Nanoseconds per step: one after another 10, backward 7, every 2nd block 16, every 3rd block 78, every 4th block 32, pages at random, blocks in order 8, pages in order, blocks at random 27, all at random 114.">
<figcaption><b>Figure 29.7</b> One dependent load after the other through 1 GiB on an Apple M3 Max. Only the order of the blocks is different. Each point is the best of five runs at different places.</figcaption>
</figure>

Between the best and the worst order lies a factor of more than 10, with the *same* number of blocks and the same program. We can learn about the hardware from this. Apple does not document its prefetchers, so what follows is our conclusion from the times:

- Forward, backward, and steps of 2 or 4 blocks are recognized. Whether the hardware runs across the border of a page, this test does not show: a border comes too rarely.
- *Every third block* is hardly recognized at all: 78 ns. We do not know why. Nobody has promised anything: the hardware was tuned for frequent patterns.
- If the blocks of a page are visited in *random order*, but one page after the other, a step takes about 30 ns, not 113. A part of this is the translation of addresses, which is cheaper if one stays in a page (Chapter 31). The rest fits a prefetcher for regions, but also one that simply fetches some neighbors of each miss. Our test cannot separate them.
- Even "prefetcher" is a guess. Researchers showed in 2025 that Apple's processors since the M2 can also *predict the address* of a load with a constant step, and continue with this guess (*SLAP*). This would make our regular chains faster, too.

### Check yourself

1. Why does the stride prefetcher use the address of the load instruction to find its entry, and not the address of the data?
2. `for (i …) s += a[i] * b[i] * c[p[i]];` Which of the loads can a stride prefetcher help? What about the other one?
3. In Table 29.3, the loop ends after 1800, and a new one begins at 5000 with step 64. What is fetched wrongly, and when is it right again?

<details><summary>Answers</summary>

1. In a loop, several arrays take turns. The addresses of the data jump back and forth, but each instruction for itself has a regular step.
2. `a[i]`, `b[i]`, and `p[i]`. The address of `c[p[i]]` depends on the *value* of `p[i]`. The program can help: `__builtin_prefetch(&c[p[i + 16]])`, since `p[i + 16]` is already there (Section 28.5).
3. The blocks at 2000 and, if it runs ahead, some after it. At 5000: other step, trust 0. 5064: new step 64, trust 0. 5128: 1. 5192: 2, and it fetches again.

</details>

## 29.5 The price of a wrong guess

### Three numbers

- **Accuracy**: what part of the fetched blocks was used?
- **Coverage**: what part of the old misses has disappeared?
- **Timeliness**: were the blocks there *in time*?

$$\text{accuracy} = \frac{\text{useful}}{\text{fetched}}$$

$$\text{coverage} = \frac{\text{before} - \text{after}}{\text{before}}$$

(*Before* and *after* are the misses without and with the prefetcher.) Accuracy and coverage pull in different directions. If one fetches only when one is certain, accuracy is high, but coverage is low. If one fetches everything, it is the other way round.

Time is the third dimension:

<figure>
<img src="../figures/fig29-8.svg" width="680" alt="Three time lines. Too late: the fetch is still under way when the program needs the block, so it waits for the rest. In time: the block arrives shortly before it is needed. Too early: the block arrives, is thrown out before it is needed, and must be fetched again.">
<figcaption><b>Figure 29.8</b> The same block, fetched too late, in time, and too early</figcaption>
</figure>

How far ahead must one be? If a miss takes 300 cycles and a round of the loop 20, then at least 15 rounds. This number is the **distance**. Too large is bad as well: the block may be thrown out again before it is used, and at the end of the array, 15 fetches were for nothing.

### When it does harm

A wrong fetch costs three things: a place in the cache, a transfer from the memory, and energy.

We built the harmful case for the prefetcher of the lab: a table of 400 blocks that is read at random and just fits into 32 KiB, and next to it a loop that reads *short* runs of 4 blocks at always new places. At the fourth load, the prefetcher is certain, and fetches 8 blocks. But this was the last load of the run. Of 8,000 fetched blocks, *none* was used. And they pushed out the table: the misses rose from 5,875 to 8,657, a coverage of *minus* 47%. Figure 29.9 shows one such run and the result.

<figure>
<img src="../figures/fig29-9.svg" width="680" alt="Above, one run: the program reads 4 blocks in order. At the fourth, the prefetcher fetches the next 8 blocks. None of them is used. Below, the misses of the whole program: 5875 without the prefetcher, 8657 with it.">
<figcaption><b>Figure 29.9</b> A prefetcher that is certain and wrong. The bars are to scale.</figcaption>
</figure>

Three remedies are used:

- **Watch oneself.** Santhosh Srinath and others (2007) let the prefetcher measure its own accuracy, how often it is late, and how much it pushes out, and change its distance and degree each time 8,192 useful blocks have been thrown out of L2. On 17 programs that use the memory heavily, this was 6.5% faster on average than the best fixed setting, and used 18.7% less memory bandwidth.
- **Put guesses at the end.** A fetched block comes into the cache with a low rank (Section 29.2), or into a buffer of its own. It must prove itself.
- **Look at the traffic.** If the memory is busy, its controller (Section 30.4) can serve real misses first and drop prefetches. With one active core, half of the fetches may be wrong and nobody notices. With 64 cores on the same memory, the same setting makes everybody slower. Google reported in 2024 what it does about this (*Limoncello*): when the memory of a server is nearly busy, the software switches the hardware prefetchers *off*, and hints in the code fetch only where it is surely useful. The memory answered 15% faster, and the applications got 10% more done, on the same machines.

### A prefetcher that reads values

The chains in Figure 29.7 contained *numbers* of blocks. What if they were pointers? Since 2020 at the latest, Apple's processors have a prefetcher that looks at the *values* that it loads. If a value looks like an address, it fetches the block there. This helps programs with arrays of pointers.

It also breaks a rule. Code for encryption is written so that no address depends on a secret (Section 38.2). But if the hardware takes *any* data for an address, then a secret value that happens to look like a pointer leaves a trace in the cache. In 2024, researchers read keys with this (*GoFetch*), even though the encryption programs had been written correctly. Newer processors have a bit to switch it off. So a prefetcher is not only a question of speed.

### What a programmer can do

1. Prefer arrays, read in order, with a small and constant step.
2. If records are linked, allocate them one after another. In Figure 29.7, the same chain is 10 times as fast if its blocks lie in order.
3. Few streams at the same time. The tables have few entries: 40 arrays in one loop may be too many.
4. Fetch by hand only if the hardware cannot recognize the pattern but the program knows it, as with `c[p[i]]`. Then measure. A superfluous hint costs time, and one that is right today can be wrong on the next processor.

### Check yourself

1. Without a prefetcher: 1,000 misses. With it: 400 misses, 900 blocks fetched, 700 of them used. Calculate accuracy and coverage. Why are there not 300 misses?
2. A loop has 12 cycles per round, and a miss takes 250. What is the distance? The array has only 20 elements in 20 blocks. What do you say now?
3. A service becomes 3% faster in the test when the prefetcher is on. In the data center, it is 5% slower. Give an explanation.

<details><summary>Answers</summary>

1. 78%, 60%. 700 misses disappeared, but 100 new ones came, because useful blocks were pushed out.
2. 21 rounds. So the first prefetch would go beyond the end. It is not worth it. (Fetch all 20 at the beginning, or find another order of the work.)
3. In the test, the service was alone and had spare bandwidth. In the data center, other programs use the same memory and the same last level. The wrong fetches now delay real misses.

</details>

## 29.6 Several levels, several cores

### Copies or not?

If a block is in L1, is it also in L2?

- **Inclusive**: always. If another core wants to know whether this core has a block, it is enough to ask L2 (Chapter 42). But the copies waste space, and if L2 throws out a block, it must also disappear from L1, *even if it is used there all the time*. L2 does not see these hits, so it takes the block for old.
- **Exclusive**: never. L2 gets what L1 throws out. The sizes add up, but each hit in L2 is an exchange of two blocks.
- **Neither**: nobody guarantees anything. Many processors of today do this, and keep a separate list of which core has what.

With six cores, 128 KiB of L1 for data each, and a shared L2 of 16 MiB, the copies are only 5%. With 64 cores, 2 MiB of L2 each, and a shared last level of 128 MiB, they would be *all* of it. So when the private caches became large, inclusive last levels became too expensive. Intel gave them up for its servers in 2017, when each core got 1 MiB of L2. Figure 29.10 shows both kinds, and the two machines to scale.

<figure>
<img src="../figures/fig29-10.svg" width="680" alt="Inclusive: L1 holds A and B, L2 holds A to F, so there are 6 different blocks. Exclusive: L1 holds A and B, L2 holds C to H, so there are 8. Below, to scale: with 6 cores, the copies take 0.75 of 16 MiB. With 64 cores and 2 MiB each, they take all 128 of 128 MiB.">
<figcaption><b>Figure 29.10</b> Above: the same places, but not the same number of different blocks. Below: the space for copies grows with the private caches.</figcaption>
</figure>

### Neighbors

The last level is shared, and the replacement rule does not know programs, only blocks. Whoever brings in more gets more space, whether they need it or not.

We simulated a shared cache of 256 KiB with 16 ways and LRU. Program A uses 3,000 blocks (188 KiB) at random. Program B only streams: each block once, never again.

**Table 29.4** Misses per 100 accesses of program A

| | |
|---|---|
| A alone | 0.0 |
| B makes as many accesses as A | 44.6 |
| B makes three times as many | 70.4 |
| the same, but B may use only 2 of 16 ways | 0.0 |

The last row is a hardware function: the operating system gives each program a *mask* of ways in which its new blocks may be placed. Intel calls it *Cache Allocation Technology*, ARM and RISC-V have something similar. B does not become slower at all, since it never hits anyway. Such limits are used in clouds to protect services that must answer quickly from work that has time. One must find out who has which kind of pattern, though: 2 ways are much too few for another A.

A large last level is also not *one* piece. It is cut into slices, one next to each core, and a hash of the address chooses the slice. So a stream uses all of them evenly. But the distance to the slices is different (Section 45.5): a hit in a far one can take twice as long as in a near one.

### Check yourself

1. In an inclusive hierarchy, a program uses 100 blocks in L1 all the time, and another core streams through the shared L2. Why does the first program suffer?
2. In Table 29.4, both programs are of type A, each with 3,000 blocks. What do you expect with and without a division into 8 + 8 ways?

<details><summary>Answers</summary>

1. L2 does not see the hits in L1. The 100 blocks look old there, the stream pushes them out, and then they are removed from L1, too. (One remedy: L2 asks L1 before it throws something out.)
2. 6,000 blocks do not fit into 4,096. Both miss in about 32 of 100 accesses, with and without the division, since both ask equally often. The division creates no space. It would only help if one of them asked more often than the other. Here, only another machine or a smaller working set helps.

</details>

## 29.7 The controller

### Four states

Who does all of this? A small state machine (Section 19.3). For a cache that handles one request at a time, four states are enough:

<figure>
<img src="../figures/fig29-11.svg" width="680" alt="Four states. Idle goes to Compare on a request. Compare goes back to Idle on a hit, to Write back on a miss with a dirty victim, and to Fetch on any other miss. Write back goes to Fetch when the memory is ready. Fetch goes back to Compare when the memory is ready.">
<figcaption><b>Figure 29.11</b> The controller of a write-back cache</figcaption>
</figure>

- **Idle**: wait for a request.
- **Compare**: read the tags of the set and compare. A hit: deliver the data or change them and set the dirty bit. Done.
- **Write back**: the block that must leave is dirty. Send it to the memory, *at its own old address* (its tag and the set number), and wait.
- **Fetch**: get the new block, write it with its tag into the array, and go back to *Compare*. Now it is a hit.

The way back to *Compare* costs a cycle, but it saves a second copy of the logic for loads and stores. If the memory takes 100 cycles, a hit needs 2 cycles, a miss 103, and a dirty miss 203. That is why a real cache first puts the dirty block into a small buffer and fetches the new one at once. Then the program waits for only one of the two trips. But now each later miss must also look into this buffer. Figure 29.12 compares the four cases.

<figure>
<img src="../figures/fig29-12.svg" width="680" alt="Time lines with a memory of 100 cycles. A hit takes 2 cycles. A miss: 1 for idle, 1 for compare, 100 for the fetch, 1 for compare, together 103. A dirty miss needs 100 more for the write-back before the fetch: 203. With a buffer, the fetch comes first, and the write-back runs afterward, while the program goes on.">
<figcaption><b>Figure 29.12</b> The time of a request, to scale, if the memory takes 100 cycles. The narrow colored pieces are <i>Idle</i> and <i>Compare</i>.</figcaption>
</figure>

Two mistakes are typical in such controllers. The write-back uses the *new* address, or a store that hits does not set the dirty bit. In the second case, everything works until the block is replaced. Then the store is lost. So one tests a cache with random requests to *few* sets, and compares every answer with a simple memory without a cache. A third mistake gives no wrong answer at all: the dirty bit of the new block is not cleared, and clean blocks are written back, too. To find it, one must count the write-backs.

### Faster

- **Not blocking.** The controller writes a miss into one of its **MSHRs** (Section 27.6), and goes on. When a block arrives, it looks up who has been waiting for it. In Section 28.5, one core had about 27 misses under way.
- **Guess the way.** A cache with 8 ways reads 8 blocks and throws 7 away, which costs energy. It can guess the way, read only this one, and check the tag. According to Hennessy and Patterson, the guess is right in about 80% of the cases with 4 ways. If it is wrong, the hit takes a little longer. Large caches do it in order: first the tags, then only the right way.
- **Merging stores.** Stores wait in a small buffer on their way down. If a new one goes to a block that is already waiting there, the two become one entry. So eight stores of 8 bytes in order need one trip, not eight.
- **Banks.** Two loads and a store per cycle need several doors. Instead, one divides the cache into banks by the address. Two accesses to *different* banks can go at the same time.

### Check yourself

1. A request misses in a set whose victim is *clean*. Which states does it pass through? How long does it take with a memory of 50 cycles, if every other state takes one cycle?
2. Why must the dirty victim be read out of the array before the new block arrives?

<details><summary>Answers</summary>

1. Idle, Compare, Fetch, Compare: 1 + 1 + 50 + 1 = 53.
2. The new block is written into the same place. If the old one has not been saved by then, its changes are lost, and the memory has the old value.

</details>

## Summary

- OPT throws out the block whose next use is farthest away. It cannot be built, but it shows what is possible.
- LRU fails for loops that are too long and for scans. RRIP lets new blocks prove themselves. A duel between sets chooses the better rule.
- For small caches and ordinary programs, LRU is hard to beat. The clever rules are for the last level.
- Prefetchers recognize steps, streams, and regions. Judge them by accuracy, coverage, and time. Wrong guesses cost space and bandwidth.
- In a shared cache, a stream can push out everybody else. Masks for the ways prevent this.
- The controller of a simple cache has four states: idle, compare, write back, fetch.

This chapter leaves out caches with compressed blocks, prefetchers for instructions, predictors that learn whole sequences of addresses, and the protocols between private caches (Chapter 42).

## Lab 29. Caches that learn

The files are in [lab-29.zip](https://leorium.com/arch/downloads/lab-29.zip). Start with `smart.h`. `sh run.sh` runs 23 tests.

1. **Predictions.** Answer the six questions in `predict.h` on paper.
2. **The best possible replacement.** Write `best` in `best.c`. The expected numbers come from a second program in another language.
3. **Guesses.** Write `victim` and `first_guess` in `rrip.c`. `cache.c` builds a cache around them.
4. **A duel.** Write the three functions in `duel.c`.
5. **A prefetcher.** Write `learn` in `stride.c`.
6. **Was it worth it?** Write `accuracy`, `coverage`, and `distance_needed` in `worth.c`.
7. **Without points.** Let the simulator of Lab 27 write down each memory access of a program of your own, and send this list through your functions. Can you find or write a program for which the duel beats LRU? How far are both from OPT?

<details><summary>Hints</summary>

- `best`: first calculate for each access the number of the next access to the same block. Two loops are enough.
- `victim`: a loop around "search for a 3" and "add 1 to all".
- `first_guess`: call `rare` only for BRRIP. A superfluous call changes all later numbers.
- `learn`: handle the case "new or other instruction" first and return. Do not forget to update `last` in the others.

</details>

## Quiz 29

Allow 60 minutes, on paper, without a computer. Questions 9 to 12 are of the kind that a graduate course asks.

1. Why can one not build OPT, and what is it good for nevertheless?
2. A loop over 1,000 blocks in a fully associative cache with 900. Give the miss rates of LRU and OPT after the first round.
3. SRRIP, guesses 0, 3, 2, 3. A new block comes. Which way leaves, and what are the guesses afterward? The next access hits this new block. And now?
4. What is the difference between a scan and a loop that is too long? Which policy helps against which?
5. A prefetcher has an accuracy of 95% and a coverage of 10%. Another one has 50% and 60%. When would you take which one?
6. A load instruction reads the addresses 0, 64, 128, 192, 4096, 4160, 4224, 4288, … (runs of four). What does the stride prefetcher of the lab do (`SURE` = 2, distance 1)?
7. Why did Intel give up the inclusive last level in its servers when the private caches became larger?
8. A cache controller writes a dirty victim back to the address of the *new* block. Which data are wrong afterward? After how many replacements does a test notice it at the earliest?
9. **Proof and price.** (a) Show with a small example that the rule "throw out the block that was used *least often*" can be arbitrarily bad. (b) OPT looks only at the number of misses. Give an example in which one more miss would be the better choice. (c) A processor has a cache that is not blocking. One block is used by a chain of dependent loads, another one by a loop with 10 independent misses at a time. Both will be used again at the same distance. Which one would you keep? (d) What follows for the goal of a replacement rule?
10. **A duel, calculated.** A last level has 4,096 sets with 16 ways. (a) How many bits does LRU need, how many SRRIP? (Count 4 bits per block for LRU.) (b) In a duel, 64 sets lead for each side. During one phase, SRRIP has 30% misses and BRRIP 10%. 1,000 accesses come per set. How far does the score move per 1,000 accesses if it does not hit its limit, and how soon do the followers change sides if the score starts at 0 of 1,023? (c) Four programs share the cache, and only one of them loops. What goes wrong with *one* score? Propose a remedy. (d) A customer writes a program that causes misses only in the leader sets of the *better* rule. What can they achieve?
11. **Prefetching and bandwidth.** A core executes a loop that needs 5 GB per second from memory without a prefetcher, and spends 60% of its time waiting for misses. (a) With a prefetcher (coverage 80%, accuracy 50%), how much faster does the loop become if the waiting falls in proportion to the misses? (b) How much memory traffic per second is that? (Think of both the useless blocks and the higher speed. All transfers were misses before.) (c) 32 such cores share a memory with 200 GB per second. What happens? (d) What should the prefetcher do in this machine, and what information does it need?
12. **Division of a cache.** A shared cache has 16 ways. The table shows the misses per 1,000 instructions of three programs, depending on their number of ways:

    | ways | 1 | 2 | 4 | 6 | 8 | 12 |
    |---|---|---|---|---|---|---|
    | P | 30 | 29 | 28 | 28 | 28 | 28 |
    | Q | 40 | 32 | 20 | 11 | 6 | 5 |
    | R | 20 | 15 | 8 | 6 | 5 | 4 |

    (a) Divide the 16 ways so that the sum of the misses is as small as possible. (Use only the columns above.) (b) Compare with giving 4, 6, and 6 ways. (c) P belongs to a customer who pays the most. Do you change the division? (d) How could the hardware find out these curves while the programs are running? (Remember Section 27.5.)

<details><summary>Answers</summary>

1. It needs the future. Afterward, one can calculate it from a recording, and see how much room there is for better rules. And a rule can learn from its decisions in the past.
2. LRU 100%, OPT 100/999 = 10%.
3. Way 1 (the first with a 3): 0, 2, 2, 3. After the hit: 0, 0, 2, 3.
4. The blocks of a scan never come back. Those of the loop do, but too late. Against scans, SRRIP is enough: new blocks leave before old, proven ones. Against the loop, one must keep a part of it, so BRRIP.
5. The first one if the bandwidth is scarce, for example with many cores. The second one if the memory has spare capacity, and misses are expensive.
6. 0: new. 64: step 64, trust 0. 128: trust 1. 192: trust 2, fetches 256, which nobody needs. 4096: another step, trust 0. 4160: step 64 again, trust 0, and so on. One useless fetch per run, and no hit at all.
7. The last level must contain copies of all private caches. If these together are as large as the last level, it holds nothing else. And its evictions remove useful blocks from the private caches.
8. The memory keeps the old data at the victim's address, and the address of the new block gets the data of the victim. In the controller of Figure 29.11, the write-back comes first, so *Fetch* reads these wrong data at once: one replacement of a dirty block is enough, if the test loads the new block. If the controller has a buffer and fetches first, the new block arrives correctly. Then the test needs a second replacement: it must load the old block again.
9. (a) A is used a million times and never again. It stays forever and occupies a place. With 2 places, the loop B C B C … then always misses: 100% instead of 0. (b) If the block to be thrown out is dirty, it costs a transfer. A clean one that is needed a little earlier can be cheaper. Or blocks have different fetch times (near or far memory). (c) The one in the chain. Its miss costs the full time. A miss that overlaps with nine others costs a tenth. (d) The goal is less *waiting*, not fewer misses. Some rules therefore estimate the cost of each miss.
10. (a) 65,536 blocks: 262,144 bits (32 KiB) and 131,072 bits (16 KiB). (b) Per 1,000 accesses to each set: up by 64 × 300 = 19,200, down by 64 × 100 = 6,400, so 12,800 up. From 0 to 512, it takes 512 / 12,800 × 1,000 = 40 accesses per set. (c) The score shows the sum. The loop wins and forces BRRIP on the other three, or the other way round. Remedy: one score per program or core, and each program has its own leader sets. (d) Each of these misses counts against the better rule. The score turns, and everybody else gets the worse rule. It is an attack on the speed of others. One can choose the leaders by a secret hash, or use a score per program.
11. (a) 40 + 60 × 0.2 = 52, so 1.92 times as fast. (b) Before, there were 100 blocks per round. Now there are 20 misses and 80 useful fetches, plus 80 useless ones: 180. 5 × 1.8 × 1.92 = 17.3 GB per second. (c) 32 × 17.3 = 554 GB per second: far too much. The memory is the limit, and of its 200 GB only 5/9 are useful, 111. Without the prefetcher, the cores need 160 GB per second and all of it is useful. So it makes this machine slower: 111 against 160. (d) Fetch only what is certain when the memory is busy. For this, it needs its own accuracy and the load of the memory.
12. (a) P 2, Q 8, R 6: 29 + 6 + 6 = 41, exactly 16 ways. (P 4, Q 8, R 4: 28 + 6 + 8 = 42. P 1, Q 8, R 6: 30 + 6 + 6 = 42 with 15 ways.) (b) 28 + 11 + 6 = 45. (c) More ways bring P nothing: 29 or 28. The customer wants speed, not ways. If P must be faster, look at its pattern (a stream?) and its bandwidth. (d) For a few sets, keep the tags as if the program had the whole cache for itself, in LRU order. Count at which position in the order each hit occurs. A hit at position 5 would be a miss with 4 ways. One recording gives the whole curve, as with the reuse distance.

</details>

If you missed question 1, 2, or 9, go back to Section 29.1; 3 or 4: 29.2; 10: 29.2 and 29.3; 5, 6, or 11: 29.4 and 29.5; 7 or 12: 29.6; 8: 29.7.

## Key terms

| Term | 中文 | Meaning |
|---|---|---|
| OPT, Belady's rule | 最佳置換 | throw out what is needed farthest in the future |
| thrashing | 輾轉現象 | blocks push each other out before they are used again |
| scan | 掃描 | a long row of blocks that are used once |
| insertion policy | 插入策略 | the rank that a new block gets |
| RRIP | 再參考間隔預測 | a guess of 2 bits for when a block is used again |
| set dueling | 集合對決 | a few sets try two rules, and the others follow the winner |
| prefetcher | 預取器 | fetches blocks before a program asks |
| stride | 步幅 | the constant step between addresses |
| accuracy, coverage | 準確率、涵蓋率 | useful part of the fetches; part of the misses that disappeared |
| timeliness, distance | 及時性、預取距離 | whether a block is there in time; how far one runs ahead |
| pollution | 快取汙染 | useless blocks push out useful ones |
| inclusive, exclusive | 包含式、互斥式 | the lower level holds copies of the upper one; never both |
| way partitioning | 路分割 | each program may fill only certain ways |

## References

1. John L. Hennessy and David A. Patterson, *Computer Architecture: A Quantitative Approach*, 6th ed., Morgan Kaufmann, 2019. Section 2.3, "Ten Advanced Optimizations of Cache Performance", pp. 94–118; Section B.3, "Six Basic Cache Optimizations", pp. B-22–B-40.
2. David A. Patterson and John L. Hennessy, *Computer Organization and Design: The Hardware/Software Interface*, RISC-V Edition, 2nd ed., Morgan Kaufmann, 2021. Section 5.9, "Using a Finite-State Machine to Control a Simple Cache", pp. 470–475. The controller with four states.
3. Aamer Jaleel, Kevin B. Theobald, Simon C. Steely, and Joel Emer, "High Performance Cache Replacement Using Re-Reference Interval Prediction (RRIP)", *ISCA 2010*, pp. 60–71. [doi:10.1145/1815961.1815971](https://doi.org/10.1145/1815961.1815971). Worth reading in full. It names four patterns, proposes a rule of 2 bits, and tests it honestly against each. After this chapter, you can follow all of it.
4. L. A. Belady, "A Study of Replacement Algorithms for a Virtual-Storage Computer", *IBM Systems Journal* 5(2), 1966, pp. 78–101. [doi:10.1147/sj.52.0078](https://doi.org/10.1147/sj.52.0078).
5. Moinuddin K. Qureshi, Aamer Jaleel, Yale N. Patt, Simon C. Steely, and Joel Emer, "Adaptive Insertion Policies for High Performance Caching", *ISCA 2007*, pp. 381–391. [doi:10.1145/1250662.1250709](https://doi.org/10.1145/1250662.1250709).
6. Akanksha Jain and Calvin Lin, "Back to the Future: Leveraging Belady's Algorithm for Improved Cache Replacement", *ISCA 2016*, pp. 78–89. [doi:10.1109/isca.2016.17](https://doi.org/10.1109/isca.2016.17).
7. Norman P. Jouppi, "Improving Direct-Mapped Cache Performance by the Addition of a Small Fully-Associative Cache and Prefetch Buffers", *ISCA 1990*, pp. 364–373. [doi:10.1145/325164.325162](https://doi.org/10.1145/325164.325162).
8. Santhosh Srinath, Onur Mutlu, Hyesoon Kim, and Yale N. Patt, "Feedback Directed Prefetching: Improving the Performance and Bandwidth-Efficiency of Hardware Prefetchers", *HPCA 2007*, pp. 63–74. [doi:10.1109/hpca.2007.346185](https://doi.org/10.1109/hpca.2007.346185).
9. Akanksha Jain and others, "Limoncello: Prefetchers for Scale", *ASPLOS 2024*, pp. 577–590. [doi:10.1145/3620666.3651373](https://doi.org/10.1145/3620666.3651373).
10. Jose Rodrigo Sanchez Vicarte and others, "Augury: Using Data Memory-Dependent Prefetchers to Leak Data at Rest", *IEEE Symposium on Security and Privacy 2022*, pp. 1491–1505. [doi:10.1109/sp46214.2022.9833570](https://doi.org/10.1109/sp46214.2022.9833570).
11. Boru Chen and others, ["GoFetch: Breaking Constant-Time Cryptographic Implementations Using Data Memory-Dependent Prefetchers"](https://www.usenix.org/conference/usenixsecurity24/presentation/chen-boru), *USENIX Security 2024*, pp. 1117–1134.
12. Jason Kim, Daniel Genkin, and Yuval Yarom, "SLAP: Data Speculation Attacks via Load Address Prediction on Apple Silicon", *IEEE Symposium on Security and Privacy 2025*, pp. 3549–3566. [doi:10.1109/sp61157.2025.00098](https://doi.org/10.1109/sp61157.2025.00098). The guessed addresses.
