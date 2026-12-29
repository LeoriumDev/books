# Chapter 42. Cache coherence

In Chapter 41, eight threads counted together and were slower than one. No instruction had changed. The time went into a conversation that no program can see: before a core may write, its cache must take the line away from all others.

This conversation is called the **coherence protocol**. It is the reason why threads can share memory at all, although each core works with its own copies. It is also the reason why two threads can slow each other down without sharing a single variable. This chapter builds the protocol, and shows how one writes programs that need it as little as possible.

By the end of this chapter, you can:

- say what goes wrong without coherence, and which two rules prevent it;
- follow a line through the states of MESI, and count the requests;
- explain why a waiting request can become wrong;
- compare a bus with a directory;
- tell true sharing from false sharing, find both in a program, and repair them;
- predict the traffic of a lock.

You need Chapters 27, 28, and 41.

## 42.1 Copies that disagree

### The problem

Each core has its own first-level cache, often also its own second level. So the same line can be in several places at once. As long as everybody only reads, this is fine. Then one core writes:

<figure>
<img src="../figures/fig42-1.svg" width="680" alt="Core 0 and core 1 have both loaded x = 5 into their caches. Then core 0 stores 6 in its own cache. Core 1 and the memory still have 5.">
<figcaption><b>Figure 42.1</b> Core 0 has a write-back cache (Section 27.3). It stores 6, and nobody else notices.</figcaption>
</figure>

A write-through cache does not solve this. Then the memory would have the 6, but the old copy of core 1 would still be there. A flag that core 1 reads in a loop would never change.

Could there be just one cache for all? The last level often is one. But a first-level cache must answer within a few cycles, several times per cycle, and it has to be close to its core. So private caches stay, and the hardware must hide them.

### Two rules

The goal can be said in one sentence: *for each single location, the memory should behave as if there were no caches*. For the hardware, one makes this into two rules, which must hold at every moment:

1. **One writer or many readers.** Either exactly one cache may write a line (and read it), and no other has a copy. Or any number of caches may read it, and none may write.
2. **The last value.** Whoever gets the right to read or write also gets the value of the last write.

Together, they have a consequence with a name of its own, **write serialization**: all cores see the writes to one location in the same order. If x becomes 1 and then 2, nobody can read 2 first and 1 later.

The two rules are **invariants**: statements that must be true in every state of the machine, so one can check them in each. This is how your protocol is tested in the lab.

Both rules are about whole *lines*, not words. A cache has one tag and one state for 64 bytes. So two cores can never write to different words of the same line at the same time. Section 42.5 is about the price.

### What coherence does not promise

Coherence is about *one* location. It does not say in which order another core sees my writes to *two* locations. This is the question of **consistency**, and the topic of Chapter 43. The two words are often confused, also in interviews.

Coherence is also only about caches. A value that the compiler keeps in a register is not in a cache, and no protocol will update it (Section 41.2). And on small chips, some devices do not take part (Section 33.3).

### Check yourself

1. Core 1 has an old copy of a flag and reads it in a loop. Why does it not help if core 0 writes through to memory?
2. Two caches have the same line, and both say "I may write". Nobody has written yet. Is this already an error?
3. A programmer says: "I declared the variable volatile, so all cores see the same value." What is right about this, and what is wrong?

<details><summary>Answers</summary>

1. Core 1 finds the line in its own cache and never asks the memory.
2. Yes. Rule 1 is broken. The next store of one of them would leave the other with an old copy, without any warning.
3. `volatile` makes the compiler load and store each time. The hardware then provides coherence, for all variables, not just for volatile ones. But `volatile` neither makes several steps into one, nor orders accesses to other variables.

</details>

## 42.2 A protocol on a bus

### Update or invalidate

When a core writes, what should happen to the other copies? There are two answers:

- **Update**: send the new value to all who have a copy.
- **Invalidate**: tell them to throw their copies away. Whoever needs the line again must fetch it.

Suppose that core 0 writes ten times to a word, and core 1 then reads it once. With updates, ten messages go out, and nine were useless. With invalidation, the first write sends one message, and after that, core 0 is alone and needs no more. The read of core 1 then costs a miss. Programs mostly write several times in a row, and also into neighboring words. So nearly all processors invalidate.

### The bus as a witness

How do the others learn of it? In the simplest machine, all caches and the memory hang on one **bus**. Only one request is on it at a time, and *all* caches hear it. They look into their own tags and react. This is called **snooping**.

The bus does two jobs at once. It carries the message, and it gives all requests one common *order*. If two cores want to write at the same moment, one of them gets the bus first, and everybody agrees on which one it was.

### Three states: MSI

Each cache keeps a state for each line:

- **I** (*invalid*): I do not have it.
- **S** (*shared*): I may read it. Others may have it, too. The memory has the same value.
- **M** (*modified*): only I have it, and I may write. The memory has an *old* value.

And there are four requests:

- **GetS**: I want to read the line.
- **GetM**: I want to write it, and I need the data.
- **Upgrade**: I have the line in S and want to write. I need only the permission.
- **PutM**: I have to throw a modified line out. Here is the value for the memory.

Now follow one variable x. At first, no cache has it.

**Table 42.1** Five accesses with MSI.

| access | on the bus | core 0 | core 1 | the data come from |
|---|---|---|---|---|
| core 0 loads x | GetS | S | I | memory |
| core 0 stores x | Upgrade | M | I | |
| core 1 loads x | GetS | S | S | core 0 |
| core 1 stores x | Upgrade | I | M | |
| core 0 loads x | GetS | S | S | core 1 |

The third line is the most interesting one. The memory still has the old value. So core 0 must hear the request, stop the memory from answering, and send the line itself. The memory takes the new value at the same time, since S means that the memory is right. Figure 42.2 shows this step.

<figure>
<img src="../figures/fig42-2.svg" width="680" alt="The third access of Table 42.1. Core 0 has x = 6 in state M, core 1 has nothing, and the memory still has 5. First, core 1 puts GetS on the bus, and core 0 and the memory both hear it. Second, core 0 stops the memory and puts the line with 6 on the bus. Core 1 and the memory take it. Afterward, both caches are in S, and all three have 6.">
<figcaption><b>Figure 42.2</b> The third access of Table 42.1, if core 0 has stored a 6. Both core 0 and the memory hear the request, but only core 0 has the right value.</figcaption>
</figure>

If core 0 now stored to x a hundred times, only the first one would need the bus.

### Check yourself

1. Core 0 has a line in M, and core 1 sends a GetM. What does core 0 do?
2. Why does a cache in state S not have to say anything when it throws the line out?
3. A core stores 1,000 times into a line that nobody else uses. How many requests are needed with updates to all, and how many with MSI, if the cache does not have the line at first?

<details><summary>Answers</summary>

1. It sends the line (the memory's value is old), and goes to I.
2. The memory has the same value. Nothing is lost.
3. With updates, up to 1,000, since the core does not know that it is alone. With MSI, one GetM.

</details>

## 42.3 MESI

### The fourth state

Look at the first two lines of Table 42.1 again. Core 0 loads x and then stores it. With MSI, this needs two requests, although nobody else is interested in x. But this is what most programs do all the time: `count++` on private data.

So one adds a state between S and M:

- **E** (*exclusive*): only I have it, and the memory has the same value.

A store in state E needs no request at all: the cache goes to M silently. How does a cache know that it is alone? When it asks for the line, the others hear it. If one of them has a copy, it says so, for example on an extra wire.

<figure>
<img src="../figures/fig42-3.svg" width="680" alt="The four states of MESI. Left, what my own core does: a load leads from I to S, or to E if nobody else has the line; a store leads to M from I, S, and E, and from E without a request. Right, what I hear on the bus: if another cache reads, M and E become S; if another cache writes, all states become I.">
<figcaption><b>Figure 42.3</b> MESI. Left: what my own core causes. Right: what the requests of others do to my line. "Write" stands for GetM and Upgrade.</figcaption>
</figure>

In 1984, Mark Papamarcos and Janak Patel described this protocol, still under other names. Their question was how many processors one bus can feed. The simplest scheme sends each write to all, and they calculated that it fills the bus with fewer than four processors. With the states, only misses, real invalidations, and written-back lines are left. In their model, the bus was then full with about 18 processors at a miss ratio of 2.5%, and with about 8 at 7.5%. (These numbers come from formulas, not from a machine.)

With MESI, our five accesses need four requests instead of five. The difference seems small here. But for private data that are first loaded and then stored, it is one of two requests.

### More letters

In MESI, a modified line must go to the memory as soon as another core reads it. AMD and Arm use a fifth state for this, **O** (*owned*): several have the line, the memory is old, and *I* am responsible for it. Intel added **F** (*forward*): several have a clean line, and I am the one who answers. Both save accesses to the memory, but do not change the idea.

### Waiting requests

The tables look simple, but real protocols are among the hardest parts of a processor. The reason is that between "I want" and "I have", time passes.

Cores 0 and 1 both have a line in S, and both want to store. Each prepares an Upgrade and waits for the bus. Core 0 gets it first. Now core 1 must throw its copy away. Then it gets the bus itself, with an Upgrade in its hand that says: "I have the line, I need only the permission." This is no longer true! If it wrote now, it would write into a line that it does not have.

So a waiting request must listen, too. The Upgrade must turn into a GetM. A waiting PutM has a similar problem: if another cache takes the line first, there is nothing left to write back. Figure 42.4 shows the Upgrade.

<figure>
<img src="../figures/fig42-4.svg" width="680" alt="Two cores have the same line in S, and both wait with an Upgrade. Core 0 gets the bus first and goes to M. Core 1 must go to I. Its waiting Upgrade says that it has the line, which is wrong now, so it becomes a GetM. When core 1 gets the bus, core 0 sends the line and goes to I, and core 1 goes to M.">
<figcaption><b>Figure 42.4</b> The states of one line in two cores that both want to store. While core 1 waits, its request becomes wrong.</figcaption>
</figure>

A real machine has many such moments, since a request, its order, and its data travel separately. For each, there is an extra state, such as "I was S, I want M, and I am still waiting for the data". A protocol with four states in the textbook easily has twenty or more in the hardware.

Nobody gets this right by thinking alone. So protocols are described in a small language, and a program goes through all reachable states, exactly as our explorer did in Section 41.2. This **model checking** of protocols has been common since the early 1990s, with tools such as Murphi from Stanford. In the lab, you write such a protocol, with waiting requests, and a checker visits all of its 206 states.

How bad is it if it fails? In 2013, a well-known phone had a chip with four fast and four small cores. A block from Arm was to keep the two groups coherent. According to reports in the press, this did not work and was switched off. So only one group could run at a time, and at each change, the caches had to be written back to memory. Eight cores were on the package, but at most four could work together. The next chip of the family contained a repaired version.

### Several levels

Real cores have two private levels. Must every foreign request go through both? That would disturb the first level, which the core needs in every cycle.

If the second level contains everything that is in the first (**inclusion**, Section 27.4), it can answer alone: what it does not have, the first one does not have either. Only for a hit does it have to ask further. The price is that a line that leaves the second level must also leave the first, even if the core uses it all the time. Other designs give up inclusion, and keep a second copy of the first level's *tags* for the questions of others.

### Check yourself

1. All caches are empty. Core 0 loads y, core 0 stores y, core 0 stores y, core 1 stores y. Which requests are on the bus, with MESI?
2. A line is in E in one cache. Another cache asks with GetS. Who has the right value, and what are the new states?
3. Why is it no error if a cache is in S, although all others have thrown their copies away?

<details><summary>Answers</summary>

1. GetS (core 0 gets E), nothing, nothing, GetM. So two.
2. Both the cache and the memory have it. In our protocol, the memory answers. Both caches are in S afterward.
3. S only says "I may read, and the memory is right". This is still true. The only price is an unnecessary Upgrade at the next store. The others left silently, so nobody knows that the cache is alone.

</details>

## 42.4 Many cores

### The limits of snooping

With snooping, *every* cache must look at *every* request. A calculation with the numbers of Hennessy and Patterson: a core at 3 GHz with a CPI of 0.7, of whose instructions 40% are loads and stores, executes

$$\frac{3 \times 10^9}{0.7} \times 0.4 = 1.7 \times 10^9$$

accesses per second. A second-level cache needs 15 cycles for each request on the bus, also for its own, and may spend half of its time on this. That is 100 million per second. If 1% of the accesses go to the bus, then

$$\frac{10^8}{1.7 \times 10^9 \times 0.01} = 5.8$$

so not even six cores. Faster wires do not help here: it is the caches that are too busy.

### A directory

The other solution is to keep a list. For each line, a **directory** knows which caches have it, and whether one of them may write. A request goes to the directory only, and the directory asks only those that are concerned.

<figure>
<img src="../figures/fig42-5.svg" width="680" alt="Core 0 stores to a line that cores 1, 2, and 3 have. With a directory: first, GetM from core 0 to the directory. Second, the directory sends the line and the number 3 to core 0, and an invalidation to each of the three cores. Third, each of them sends an answer to core 0. Eight messages in three steps.">
<figcaption><b>Figure 42.5</b> Core 0 stores to a line that three others have in S. Eight messages, and nobody else is disturbed.</figcaption>
</figure>

Why do the three have to answer? On the bus, everybody heard the request at the same moment. Here, each message takes its own time. Core 0 may write only when it knows that the last old copy is gone.

With *k* sharers, there are 2 + 2*k* messages. A bus needs two, the request and the line. But on a bus, *all* caches must look, and only one request can be on it at a time. A network carries many messages at the same time. The price is an additional step. If another cache has the line in M, the way is: to the directory, to the owner, back to me.

### Size

The simplest directory has one bit for each core and line. With 64 cores and 2 more bits for the state, that is 66 bits for each line of 512 bits, so 13%. With 256 cores, it would be 50%. So real chips save:

- They keep entries only for lines that are in some private cache, not for the whole memory. Often, the entry lies next to the tag in the shared last-level cache. An old name for this idea is **snoop filter**.
- They store a few core numbers instead of all bits, or one bit for each group of cores.
- They work in levels: a directory for each group, and one above them.

<figure>
<img src="../figures/fig42-6.svg" width="680" alt="Entries of a directory. The entry for 64 cores has 2 bits of state and one bit for each core; here, the bits of cores 1, 2, and 3 are set. Below, drawn to scale: a line has 512 bits. The entry for 64 cores has 66 bits, 13 percent of the line. The entry for 256 cores has 258 bits, 50 percent. If one bit stands for 4 cores, 256 cores need 66 bits again.">
<figcaption><b>Figure 42.6</b> What a directory stores for each line. With one bit for each core, the entry grows with the number of cores. With one bit for four cores, it is small again, but less exact.</figcaption>
</figure>

In 2012, Milo Martin, Mark Hill, and Daniel Sorin calculated whether coherence will still be possible with hundreds of cores. Many had doubted it. Their answer: with such methods, coherence adds at most 20% to the traffic of a miss, compared with the same caches without coherence, and this does not depend on the number of cores. The storage for 512 cores is about 2% of the caches, if the directories are arranged in levels. For this, each cache must report every line that it throws out. So coherence is not what limits a chip. What limits it are programs that really share. (They calculated with a design on paper, not with a chip.)

Small groups of cores still use snooping. Large server chips and machines with several sockets use directories. Chapter 45 looks at them more closely.

### Check yourself

1. 32 cores; 5 of them have a line in S, and a sixth, which does not have it, stores to it. How many messages are needed with a directory? How many caches have to look into their tags, there and on a bus?
2. How many bits does a full directory need for each line with 48 cores and 2 bits of state? Which part of a line of 64 bytes is this?
3. A cache throws a line in S out and tells nobody. What does the directory then believe, and is this dangerous?

<details><summary>Answers</summary>

1. 2 + 2 × 5 = 12 messages. With the directory, 5 caches look, on the bus 31.
2. 50 bits. 50 / 512 = 10%.
3. It believes that the cache still has the line. Later, it sends an unnecessary invalidation, and the cache answers "done". This is not dangerous. The other direction would be: a copy of which the directory knows nothing.

</details>

## 42.5 True and false sharing

### Two kinds of misses

In Chapter 27, a miss had three causes: the first access, too little room, and conflicts. With several cores, there is a fourth one: another core has taken the line away. These **coherence misses** do not get fewer with a larger cache. There are two kinds:

- **True sharing**: the word that I need was written by somebody else. The new value *must* come to me. This is communication.
- **False sharing**: somebody wrote *another* word that happens to lie in the same line. I get back the same value that I had. This is pure waste.

We call a miss true if the word that is accessed now was written by another core at the time of the loss or later. Books use slightly different definitions.

<figure>
<img src="../figures/fig42-7.svg" width="680" alt="Above: eight counters of 8 bytes each fill one line of 64 bytes, so eight cores fight for it. Below: each counter in a line of its own; 56 of 64 bytes are empty.">
<figcaption><b>Figure 42.7</b> Eight counters, drawn to scale. Above, no core uses the counter of another one, and still they fight for the line.</figcaption>
</figure>

### Measurements

We let two threads on the Mac each add to their own counter, with `atomic_fetch_add`. Only the distance between the two counters changes. (The Mac is a MacBook Pro with M3 Max. The times in Tables 42.2 and 42.3 are the best of many runs. macOS does not let a program choose its cores, so we do not know between which two cores a line traveled.)

**Table 42.2** Nanoseconds per atomic addition of each thread, on the Mac.

| distance in bytes | 8 | 16 | 32 | 56 | 64 | 128 |
|---|---|---|---|---|---|---|
| ns | 6.1 | 6.1 | 6.1 | 6.0 | 1.8 | 1.8 |

The two threads never use the same variable. But up to a distance of 56 bytes, both counters are in one line, and each addition takes more than three times as long. From 64 bytes on, each is as fast as if it were alone. (Both programs execute exactly the same instructions.)

Now with more threads, once with the counters side by side (8 bytes), and once with 128 bytes between them:

**Table 42.3** Nanoseconds per addition of each thread. If nobody disturbed anybody, each row would be constant.

| counters | 1 thread | 2 | 4 | 8 |
|---|---|---|---|---|
| side by side | 1.8 | 6.0 | 20.2 | 107 |
| 128 bytes apart | 1.8 | 1.8 | 2.0 | 2.0 |

With eight threads, the difference is a factor of 52. The program with the neighbors is even twice as slow as one in which all threads add to the *same* counter (8 × 6.4 = 51 ns, Table 41.2). The two were measured with different programs, and we have not found the reason for the difference. But it shows that separate variables alone help nothing.

<figure>
<img src="../figures/fig42-8.svg" width="680" alt="Nanoseconds per addition of each thread. 1 thread: 1.8 side by side, 1.8 with 128 bytes between. 2 threads: 6.0 side by side, 1.8 with 128 bytes between. 4 threads: 20.2 side by side, 2.0 with 128 bytes between. 8 threads: 107.1 side by side, 2.0 with 128 bytes between.">
<figcaption><b>Figure 42.8</b> The numbers of Table 42.3. The long bars are the price of a shared line. No thread ever reads the counter of another one.</figcaption>
</figure>

### A case from a company

In 2022, engineers at Netflix moved a Java service to machines with three times as many hardware threads (48 instead of 16; Amazon calls them vCPUs, and two of them share a core). They expected about three times the throughput. They got 25% more.

The machines fell into two groups. About 12% of them were fast, the others slow, and none ever changed its group. The code was the same everywhere. The hardware counters showed nearly three times as many cycles per instruction on the slow ones, and some instructions took more than 100 cycles.

The reason was in the Java machine itself. Two fields of 8 bytes stood next to each other. One was read all the time, the other one was written all the time. A line has room for eight such fields. So in one of eight cases, a line border falls between two neighbors. One eighth is 12.5%: these were the fast machines! It depended only on the address at which the structure happened to start.

<figure>
<img src="../figures/fig42-9.svg" width="680" alt="The eight possible places of two neighboring fields of 8 bytes in lines of 64 bytes. In seven of them, the field that is read and the field that is written lie in the same line: slow. In the eighth, the border of the line falls between them: fast.">
<figcaption><b>Figure 42.9</b> The eight possible places of the two fields. Only in the last one does the border of a line fall between them.</figcaption>
</figure>

The engineers put empty space between the two fields, and the slow group disappeared. But soon, the same place was slow again at a higher load. Now it was *true* sharing: many threads wrote the same field, as a small cache for the last result. The second repair was not to write it any more. In the end, the machines did 3.5 times as much as at first.

Three lessons are in this story. False sharing depends on addresses, so it can come and go with each start. Behind false sharing, true sharing may be hiding. And a "cache" that all threads write can cost more than it saves.

### Finding it

- **Think**: list the data that several threads write often. What lies next to them? In C, `offsetof` tells you, or the tool `pahole`.
- **Scale**: measure with 1, 2, 4, and 8 threads. If threads that share nothing get slower, suspect a line.
- **Count**: on Linux, `perf c2c` collects loads that found their line modified in *another* cache. It shows the line, the offsets, and the lines of code. This is the direct way.

### Repairing it

**Give each thread its own line.** In C:

```c
struct counter { alignas(64) long value; };
struct counter count[8];                       // 512 bytes instead of 64
```

The size of a structure is always a multiple of its alignment, so each element gets its own line. This holds for global and local arrays. But `malloc` knows nothing about `alignas`, and its block may start in the middle of a line. For such types, use `aligned_alloc(64, n * sizeof(struct counter))`. The Linux kernel has the macro `____cacheline_aligned_in_smp` for the same purpose.

Which number is right? x86 has lines of 64 bytes, but can fetch them in pairs, so some programs use 128. The Mac reports 128, although our table shows a border at 64. If in doubt, take the larger one for a few important variables, and never for millions of them.

**Sort by who writes.** Put together what one thread writes. Put what everybody only reads into a line of its own, far from everything that changes. This often costs no additional bytes.

**Count locally.** Keep the sum in a local variable, and write it to the shared place once at the end. This is the best repair, since it also removes true sharing.

**Accept an old value.** Often, nobody needs the exact number. A counter for each core and a sum that is brought up to date now and then are good enough for statistics. The Linux kernel counts packets and memory pages in this way. Whoever reads the sum gets a value that may be slightly old, and the writers never wait.

And do not overdo it. Empty bytes also take room in the cache (Section 28.3). For data that one thread uses alone, *dense* is right.

### Check yourself

1. Eight threads each increment `long hits[8]` at their own index. The array starts at an address that is divisible by 64. How many lines are used, and what changes with `struct counter`?
2. Two fields lie in the same line. Thread A only reads the first, and thread B only reads the second. Is this false sharing?
3. A lock lies in the same line as the data that it protects. Give one argument for this and one against it.

<details><summary>Answers</summary>

1. One line, for which all eight fight. With `struct counter`, there are eight lines, and each stays in M in the cache of its thread.
2. No. Without a writer, both have the line in S, and nobody disturbs anybody.
3. For: whoever gets the lock gets the data in the same transfer. This is good if there is rarely anybody waiting. Against: waiting threads that look at the lock take the line from the owner, who is just writing the data.

</details>

## 42.6 Locks and their lines

### Requests per lock

Now we can calculate what Section 41.4 only claimed. A simple spin lock waits with `amoswap`. For the protocol, a swap is a *write*, also if it fails. So each attempt takes the line from the core that tried before.

The better lock looks first, with a load. All waiting cores have the line in S and read their own copies, without any request. Only when the lock is released does something happen. With *n* waiting cores, in the worst order:

1. The owner stores 0. One request; all copies are gone.
2. All *n* look again and miss: *n* GetS.
3. All see 0, and all swap: *n* requests. One wins.

Together, 1 + 2*n* up to the last swap. Then the losers look again, and most of them, like the old owner, must fetch the line once more. In this order, a whole handover needs 3*n* requests. This is better than before, but it still grows with the number of cores. Figure 42.10 shows this order for *n* = 3.

<figure>
<img src="../figures/fig42-10.svg" width="680" alt="The requests for the line of a lock when core 0 releases it and cores 1, 2, and 3 wait, in the worst order. Request 1: core 0, store 0. States of cores 0 to 3 afterward: M I I I. Request 2: core 1, load. States of cores 0 to 3 afterward: S S I I. Request 3: core 2, load. States of cores 0 to 3 afterward: S S S I. Request 4: core 3, load. States of cores 0 to 3 afterward: S S S S. Request 5: core 1, swap. States of cores 0 to 3 afterward: I M I I. Request 6: core 2, swap. States of cores 0 to 3 afterward: I I M I. Request 7: core 3, swap. States of cores 0 to 3 afterward: I I I M. Request 8: core 2, load. States of cores 0 to 3 afterward: I I S S. Request 9: core 0, load. States of cores 0 to 3 afterward: S I S S. Core 1 has the lock after request 5.">
<figcaption><b>Figure 42.10</b> One handover with three waiting cores, 3 × 3 = 9 requests. Each column is one request. Core 1 gets the lock with request 5, and the two swaps after it only take the line away.</figcaption>
</figure>

We have simulated this on a bus with MESI. Each core takes the lock 20 times, and the scheduler chooses at random who does the next step:

**Table 42.4** Requests for the lock's line, each time the lock is taken, with 8 cores (simulation).

| the waiting core uses | the lock is held for 0 steps | 10 steps | 50 steps |
|---|---|---|---|
| swap (test and set) | 7.1 | 57.3 | 260.9 |
| load first, then swap | 7.4 | 14.8 | 15.0 |
| `lr.w` and `sc.w` | 6.4 | 10.6 | 10.7 |

The simple lock gets worse the *longer* the lock is held, because the others keep trying all the time. The other two do not care. The second one needs 15 requests with 7 waiting cores, less than in the worst order (3 × 7 = 21). In a random order, the winner often swaps before the others have looked. So of the 15, 11 are loads, only 3 are swaps, and 1 is the release. That is about two requests for each waiting core.

The third takes the lock with `lr.w` and `sc.w`. Whoever comes too late has lost the reservation, and a failed `sc.w` writes nothing, so it needs no request. (This assumes that `lr.w` only asks for the line to read. Some cores ask for it to write at once. Then, waiting with `lr.w` is as bad as with a swap.)

Even 11 or 15 requests are too many if 64 cores wait. Chapter 45 shows locks for which the number does not grow at all.

### How a core keeps a promise

Section 41.3 said that short loops with `lr.w` and `sc.w` succeed in the end. With coherence, one can see how this is done. The reservation is simply the line in the core's cache. If an invalidation arrives, the reservation is gone. To make sure that somebody wins, a core may make others *wait* for a few cycles after an `lr.w`, before it gives the line away. In this time, the `sc.w` must come. This explains the rules: few instructions, no other loads that could push the line out, and nothing that takes long.

An atomic addition works in the same way, but needs only one request: GetM. A loop with `lr.w` and `sc.w` needs two, GetS and Upgrade, and more if somebody comes in between. The core gets the line in M, loads, adds, stores, and does not give it away in the meantime. The bus is not blocked for others. If many cores add to the same word, though, the line travels each time. Some machines can therefore send the *addition* to the shared cache and leave the line there. Arm calls these **far atomics**. Each addition is then a message, but a short one. This is good if a different core adds each time. If the same core adds many times in a row, it is better to move the line there once.

### The price of a trip

How long does it take until a line has moved to another core? Two threads on the Mac take turns: one writes an even number, the other one waits for it and writes the next odd one.

On a quiet machine, there and back took between 72 and 95 ns in nine of ten runs. So a trip takes about 40 ns. At another time, with other programs running, it was mostly between 155 and 195 ns, twice as much. We cannot see between which cores the line went, and how fast they were running.

<figure>
<img src="../figures/fig42-11.svg" width="680" alt="The distribution of the time for a line to go to another core and back. On a quiet machine, 120 of 120 runs took between 70 and 110 nanoseconds, most of them 70 to 80. On a busy machine, 58 of 60 runs took between 150 and 210, most of them 180 to 200. Two runs took 361 and 448.">
<figcaption><b>Figure 42.11</b> The time for the way there and back, in runs on a quiet and on a busy machine. Half of it is one trip.</figcaption>
</figure>

Compare this with a hit in the first cache, which takes about 1 ns. This is the most important number of the chapter. A thread that needs a line from another core every 100 ns spends most of its time waiting.

### Questions for a design

- Which lines are written by more than one thread? How often?
- What does each thread read all the time, and is something in the same line that changes?
- Is the lock held longer than the trip of a line takes? If not, the lock costs more than the work.
- Could each thread collect its results, and hand them over in larger pieces?
- Was it measured with as many cores as the customers have?

### Check yourself

1. Four cores wait with test and test-and-set. In the worst order, how many requests are needed from the release up to the last swap?
2. Why does it help to wait a moment after a failed attempt, before trying again (*backoff*)?
3. A server counts requests with one `atomic_fetch_add` on a global variable. Each request takes 2 µs on each of 32 cores. Is the counter a problem? What if a request takes 50 ns?

<details><summary>Answers</summary>

1. The release, four loads, and four swaps: 1 + 4 + 4 = 9.
2. The others can work with the line undisturbed, above all the owner of the lock. If each waits for a different time, they do not all come back at the same moment.
3. There are 16 million additions per second, one every 62 ns. A trip of the line takes 40 to 90 ns, so the counter is already at its limit. With 50 ns per request, it is hopeless. (Table 41.2 shows a smaller time per addition, because there, a core did many additions each time it had the line. Here, each one needs a trip.) A counter for each core, added when somebody wants to see it, solves both.

</details>

## Summary

- Coherence: for each location, it looks as if there were no caches. One writer or many readers, and everybody gets the last value.
- MSI and MESI are states of a line in each cache. A store in S needs an Upgrade, a miss needs GetS or GetM. The state E makes private data cheap.
- Between a request and its answer, the situation can change. So protocols are checked by going through all states.
- Snooping: everybody hears everything. Directory: only those concerned are asked, for 2 + 2*k* messages.
- True sharing is communication. False sharing is an accident of the addresses. Repair it with a line for each writer.
- A failed swap is also a write. Waiting threads should only load.
- Moving a line to another core takes tens of nanoseconds, far more than a hit in the first cache.

This chapter leaves out the messages of a directory in all details, networks, and large machines (Chapter 45), the order of accesses to several locations (Chapter 43), devices that take part in coherence (such as CXL), and GPUs, whose caches are mostly not coherent (Chapter 40).

## Lab 42. A protocol in every state

The files are in [lab-42.zip](https://leorium.com/arch/downloads/lab-42.zip). Start with `coherence.h`. `sh run.sh` runs 17 tests.

1. **Predictions.** Answer the five questions in `predict.h` on paper.
2. **MESI.** In `protocol.c`, write `ask`, `after`, and `heard`.
3. **Waiting requests.** Write `still`. A checker lets three caches do everything in every order. If something is wrong, it prints the shortest way there.
4. **Misses.** In `misses.c`, decide why a core misses.
5. **A layout.** In `layout.h`, four workers share a structure, and 794 requests are needed, 453 of them because of false sharing. Rearrange it, so that at most 64 are left.
6. **Numbers.** Write three formulas in `numbers.c`.

Then delete the line in `still` that treats the Upgrade, and read what the checker prints. Draw the sequence as a picture with two columns, one for each core.

<details><summary>Hints</summary>

- Part 2: write a table with the four states as rows and the requests as columns. Which fields can never occur?
- Part 2: `heard` must say whether the *memory* has an old value. In which of the four states is this so?
- Part 3: after another cache's GetM, my line is gone. What does my waiting request assume?
- Part 3: is a PutM still needed after another cache has read the line? Who has the value now?
- Part 5: write down for each member who writes it, and how often. One line for each group is enough.

</details>

## Quiz 42

Allow 50 minutes, on paper, without a computer. Questions 9 to 12 are of the kind that a graduate course asks.

1. What are the two rules of coherence? Which one is broken in Figure 42.1?
2. What do the four letters of MESI mean? In which states is the value in the memory old?
3. Cores 0, 1, and 2 load z, then core 1 stores it, then core 2 loads it. All caches are empty at first. List the requests and the states after each step, with MESI.
4. Why do most processors invalidate instead of updating?
5. What does the state E save, and for which programs?
6. What is a coherence miss? Why does a larger cache not help?
7. A structure contains `long reads; long writes;`. Thread A increments the first, and thread B the second. What happens, and how do you repair it?
8. Why does a waiting thread load the lock before it tries to swap?
9. A bus with MESI. Cores 0 and 1 have a line in S. Both want to store, and core 1 gets the bus first. Describe exactly what happens to the request of core 0, up to its own store. Which error would occur if it kept its Upgrade? Which of the two rules would be broken?
10. A program on 16 cores reads a shared table 10⁹ times per second in total. An additional field in the same line is written 10⁵ times per second. After each write, all 16 cores must fetch the line again, for 100 ns each. (a) How much time is lost per second and core? (b) And with 10⁷ writes per second? (c) What do you do, and why does it cost nothing?
11. A chip has 128 cores, each with 1 MB of private second-level cache, and lines of 64 bytes. The directory has an entry for each line in these caches, with one bit for each core and 2 bits of state. (a) How large is it? (b) How large is it if an entry contains only four core numbers of 7 bits each and 2 bits of state? (c) What can one do when a fifth core wants to read the line? Name two possibilities and their price.
12. A team stores the state of 10,000 connections in an array of structures of 48 bytes. 16 threads each serve their own connections, by the number modulo 16. With 16 threads, the program is only four times as fast as with one. State a hypothesis, say how you would test it, and propose two repairs with their costs.

<details><summary>Answers</summary>

1. One writer or many readers; everybody gets the last value. Core 0 writes while core 1 has a copy, so the first one is broken. After core 1 reads the 5, the second one is as well.
2. Modified, exclusive, shared, invalid. Only in M.
3. GetS: E, I, I. GetS: S, S, I. GetS: S, S, S. Upgrade by core 1: I, M, I. GetS by core 2: I, S, S, and core 1 sends the line. So five requests.
4. Programs often write several times to a line before somebody else reads it. Invalidation needs one message for all of these, updating one for each.
5. The Upgrade when a core first loads and then stores data that nobody else has. This is typical for private data, and so for all programs with one thread.
6. A miss because another core has taken the line away in order to write. The line did not leave for lack of room, so more room changes nothing.
7. False sharing: both are in the same line (unless a border happens to fall between them), and it travels with each increment. Put `alignas(64)` before each of the two, or count in local variables and add them at the end.
8. A swap is a write, even if it fails, and takes the line away from everybody. A load leaves it in S, and further loads are hits in the own cache.
9. Core 1's Upgrade is on the bus. Core 0 hears it, goes from S to I, and changes its waiting Upgrade into a GetM. Core 1 stores and is in M. Then core 0 gets the bus with GetM. Core 1 sends the line and goes to I. Core 0 receives the new line and stores into it. If it had kept its Upgrade, it would get the right to write without the data. The word that core 1 has written would be lost, so the rule of the last value would be broken.
10. (a) 10⁵ × 100 ns = 10 ms per second, so 1%. (b) 10⁷ × 100 ns = 1 s: the core would do nothing else. In reality, the writes would also be slowed down. (c) Put the field into another line, with other data that are written often. The table stays in S everywhere. It costs a few bytes at most.
11. (a) 1 MB / 64 B = 16,384 lines per core, 128 × 16,384 = 2,097,152 entries. Each has 130 bits. For a line of 512 bits, this is 25% of the caches, or 34 million bytes. (b) 30 bits each: 6%, or 7.9 million bytes. (c) Remember only "many", and send later invalidations to all cores: more messages. Or throw out one of the four, by invalidating its copy: additional misses. Or let the bits stand for groups of cores: some unnecessary messages.
12. Hypothesis: false sharing. 48 bytes do not divide 64, so most lines contain parts of two structures, and neighbors in the array belong to *different* threads. Test: `perf c2c`, or enlarge the structure to 64 bytes and align it: does it scale? Or measure 16 separate processes. Repair 1: 64 bytes per structure, for 160 KB more, and less data in each cache. Repair 2: give each thread a block of its own, 625 connections in a row. This costs no memory, and only the borders of the blocks can still share a line. But the assignment by the number must be changed. If neither helps, look for true sharing: a global counter or a lock.

</details>

If you missed question 1, read Section 42.1 again; for 3 and 4, Section 42.2; for 2, 5, and 9, 42.3; for 11, 42.4; for 6, 7, 10, and 12, 42.5; and for 8, 42.6.

## Key terms

| term | 中文 | meaning |
|---|---|---|
| cache coherence | 快取一致性 | for each location, as if there were no caches |
| invariant | 不變量 | a rule that holds in every state |
| snooping | 窺探 | all caches listen to all requests |
| write serialization | 寫入序列化 | all cores see the writes to one location in the same order |
| invalidate | 使無效 | to make other copies unusable before a write |
| MSI, MESI | — | protocols, named after their states |
| upgrade | 升級 | the request for the right to write, without data |
| directory | 目錄 | a list of who has which line |
| snoop filter | 窺探過濾器 | a directory only for lines in private caches |
| coherence miss | 一致性失誤 | a miss because another core has taken the line |
| true sharing | 真共享 | the word itself was written by another core |
| false sharing | 偽共享 | only another word of the line was written |
| padding | 填充 | empty bytes that separate data |
| far atomic | 遠端原子操作 | an atomic operation executed in the shared cache |

## References

1. Vijay Nagarajan, Daniel J. Sorin, Mark D. Hill, and David A. Wood, *A Primer on Memory Consistency and Cache Coherence*, 2nd ed., Springer (Morgan & Claypool), 2020. Section 2.4, "(Consistency-Agnostic) Coherence Invariants", pp. 12–15; Chapter 6, "Coherence Protocols", pp. 91–105; Chapter 7, "Snooping Coherence Protocols", pp. 107–150. Used for the rules and the names of the requests.
2. John L. Hennessy and David A. Patterson, *Computer Architecture: A Quantitative Approach*, 6th ed., Morgan Kaufmann, 2019. Section 5.2, "Centralized Shared-Memory Architectures", pp. 377–393. The numbers of the calculation in Section 42.4.
3. RISC-V International, *The RISC-V Instruction Set Manual, Volume I: Unprivileged Architecture*, version 20260120, 2026. Section 13.3, "Eventual Success of Store-Conditional Instructions".
4. Mark S. Papamarcos and Janak H. Patel, "A Low-Overhead Coherence Solution for Multiprocessors with Private Cache Memories", *ISCA 1984*, pp. 348–354. [doi:10.1145/800015.808204](https://doi.org/10.1145/800015.808204). Worth reading in full. The protocol is today's MESI. The evaluation is a formula with assumed miss ratios, and one level of cache.
5. Milo M. K. Martin, Mark D. Hill, and Daniel J. Sorin, "Why On-Chip Cache Coherence Is Here to Stay", *Communications of the ACM* 55(7), 2012, pp. 78–89. [doi:10.1145/2209249.2209269](https://doi.org/10.1145/2209249.2209269). Worth reading in full. A calculation that settles a debate. It counts messages and bits, not the effort of testing a protocol.
6. David L. Dill, "The Murϕ Verification System", *CAV 1996*, pp. 390–393. [doi:10.1007/3-540-61474-5_86](https://doi.org/10.1007/3-540-61474-5_86).
7. Vadim Filanovsky and Harshad Sane, ["Seeing through Hardware Counters: A Journey to Threefold Performance Increase"](https://netflixtechblog.com/seeing-through-hardware-counters-a-journey-to-threefold-performance-increase-2721924a2822), Netflix Technology Blog, November 2022. Worth reading in full. The case of Section 42.5, with the tools. One service on one kind of machine.
8. Anand Lal Shimpi and Brian Klug, ["Samsung Updates Exynos 5 Octa (5420), Switches Back to ARM GPU"](https://www.anandtech.com/show/7164), AnandTech, July 22, 2013. For the phone chip. A press report; the companies have not confirmed it, as far as we know.
