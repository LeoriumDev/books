# Chapter 45. Scalable synchronization and networks

A server had 48 cores. A test program opened and closed files on them. With two cores, it was at its best. With 48, it did about 3% of the work that *one* core had done alone. The reason was a lock in the Linux kernel. The code that it protected needed 92 cycles.

Chapter 41 built a correct lock, and Chapter 42 showed what it costs to move a line between two caches. This chapter puts the two together for many cores. How does one wait without disturbing all others? Can one do without a lock? And what lies *between* the cores, through which all these lines travel?

By the end of this chapter, you can:

- count the requests that a lock causes, and build one whose price does not grow with the number of waiting cores;
- explain why throughput sometimes does not level off but collapses;
- build a barrier that can be used again and again;
- find the ABA error in a structure without locks, and choose a way to free memory safely;
- compare networks by their longest way, their links, and their cut;
- show whether packets in a network can block each other forever.

You need Chapters 41, 42, and 43.

## 45.1 A line of waiting threads

### The ticket lock

The lock of Section 41.4 lets the waiting threads *look* until the lock is free, and then all of them try to take it. It is not fair: a thread may lose every time. A bakery has a better idea. Everybody pulls a number, and a display shows whose turn it is:

```c
struct ticket_lock { _Atomic unsigned next, serving; };

unsigned my = atomic_fetch_add(&l->next, 1);          /* acquire: pull a number */
while (atomic_load(&l->serving) != my) { }

atomic_store(&l->serving, my + 1);                    /* release: next, please */
```

This is a **ticket lock**. It is fair, and it needs only one atomic instruction for each acquire. (Both counters may overflow. That does not matter, as long as fewer than 2³² threads wait. In this simple form, both also lie in the same line, so everybody who pulls a number disturbs all who are looking at the display. Real ones, and our Table 45.1, give each counter a line of its own.)

But look at the caches. All waiting cores have a copy of the line with `serving`. The release makes all copies invalid. Then all of them load the line again, although only *one* of them gets the lock.

### One word for each waiting thread

In 1991, John Mellor-Crummey and Michael Scott published a lock in which each thread waits for a word *of its own*. We call it the **queue lock** here; usually, it is called the **MCS lock**, after them. Each thread brings a small structure, its *place* in the line:

<figure>
<img src="../figures/fig45-1.svg" width="680" alt="A queue lock with three threads. The tail points to the last place, C. Place A belongs to the owner and points to B, B points to C. B and C each wait for the word in their own place to become 0.">
<figcaption><b>Figure 45.1</b> A is in the critical section. B and C wait, each for its own word. The lock itself is only a pointer to the end of the line.</figcaption>
</figure>

**Acquire.** I set my `next` to 0 and my `wait` to 1. Then I exchange the tail for the address of my place, with one atomic swap. The swap gives me the old tail. If it was 0, the lock was free, and I have it. If not, somebody is before me. I write my address into *their* `next`, and wait until my own `wait` becomes 0.

**Release.** If my `next` points to somebody, I set their `wait` to 0. That is all. If it is 0, probably nobody is waiting. Then I try to change the tail from my address to 0, with a compare and swap.

Why is a plain store not enough here? Between my look at `next` and my store, somebody may have swapped in. They have my address, but have not written into my `next` yet. If I set the tail to 0 now, they wait forever, since nobody knows them. The compare and swap notices this: the tail is no longer mine. So I wait a moment, until my `next` appears, and hand over.

### Counting

**Table 45.1** Requests to other caches or to the memory for one handover (from a small model like that of Section 42.6; it counts requests and knows nothing about time)

| waiting cores | look first | ticket | queue |
|---|---|---|---|
| 1 | 3 | 2 | 2 |
| 4 | 12 | 5 | 2 |
| 16 | 48 | 17 | 2 |
| 64 | 192 | 65 | 2 |

For the queue lock, the number does *not* depend on how many are waiting: one request to write into the place of the next one, and one by which the next one reads it. This is what **scalable** means for a lock. Figure 45.2 shows the row with 4 waiting cores.

<figure>
<img src="../figures/fig45-2.svg" width="680" alt="One handover while four cores wait. Ticket lock: the owner writes the display, all four copies become invalid, and all four cores load it again: 5 requests, but only one core gets the lock. Queue lock: the owner writes into the place of B, and only B loads it: 2 requests. C, D, and E notice nothing.">
<figcaption><b>Figure 45.2</b> One handover from A to B, while four cores wait. Each colored arrow is one request.</figcaption>
</figure>

Joining the line also costs something: the swap of the tail, the store into the place before me, and that thread's next look at its own place. So together, it is about five requests. But this number is constant, too.

A place must have a line of its own. If two places share one, we are back at false sharing (Section 42.5).

### Check yourself

1. 30 cores wait for a ticket lock. How many of them load the line with `serving` after a release? How many of these loads were useful?
2. In `acquire` of the queue lock, a colleague writes `me->wait = 1` *after* the store to `before->next`. What can happen?
3. Which orders (acquire, release) does the handover of the queue lock need?

<details><summary>Answers</summary>

1. All 30. One.
2. The one before me sees my address at once and sets my `wait` to 0. Then I set it to 1 and wait forever. The handover came too early for me.
3. The release sets `wait` to 0 with *release*, and the waiting thread reads it with *acquire*. So everything from the last critical section is visible in the next one. The same pair is needed for the store to `next` and the load of it. The swap needs *acquire* (if the lock was free, I must see the last section) and *release* (whoever finds my place must see it prepared).

</details>

## 45.2 Collapse

### Throughput that falls

One would expect: if the lock is always taken, more cores bring nothing more. The curve levels off. In 2012, Silas Boyd-Wickizer and others showed that it often *falls* instead, on a machine with 48 cores and the ticket lock of Linux at that time. The test with the files is one of their four. Another one had its best throughput with 14 cores, and with 48, it was as slow as with one.

The reason: the loads of all the waiting cores go to the same line, so they are served one after another. A request takes about 100 cycles. On average, the next owner is served in the middle. So with 40 waiting cores, the handover takes about 40 / 2 × 100 = 2,000 cycles, and nobody works during this time.

And this feeds itself. The longer the handover, the more cores wait. The more wait, the longer the handover. So a program may run well with 20 cores and collapse with 30. Question 9 of the quiz calculates this. Figure 45.3 shows the curve.

<figure>
<img src="../figures/fig45-3.svg" width="680" alt="Critical sections per 10,000 cycles for 1 to 40 cores, from a model. With the queue lock, the curve rises and levels off near 25. With the ticket lock, it rises to about 17 with 20 cores, then falls to 7 with 30 cores and 5 with 40.">
<figcaption><b>Figure 45.3</b> The collapse in a model: each core works for 10,000 cycles outside of the lock and 200 inside. The handover costs more with each waiting core, or always the same.</figcaption>
</figure>

With the queue lock, the handover always takes the same time. Their curves then level off, as one expects. They also tried locks that prefer a neighbor on the same chip. That brought little more. The large step was from the first kind to the second.

### On our Mac

The Mac is a MacBook Pro with M3 Max (12 fast and 4 slow cores). Its times change much from run to run, above all with more threads than cores. Each thread takes the lock, adds 1 to four words, releases it, and works on its own for a few nanoseconds:

<figure>
<img src="../figures/fig45-4.svg" width="680" alt="Nanoseconds for one critical section with 1 to 24 threads on 16 cores. Up to 16 threads, the three spin locks rise to several hundred nanoseconds. With 24 threads, the ticket lock and the queue lock jump to over 10,000. The mutex stays near 50.">
<figcaption><b>Figure 45.4</b> Time per critical section of all threads together, medians of five runs on a Mac with 16 cores. Each line of the grid is ten times the one below. The numbers are very different from run to run.</figcaption>
</figure>

Three observations:

1. With 12 threads, the queue lock needs 240 ns, the ticket lock 365, and the simple one 542. That is the expected order. But the distances are small: one chip with 16 cores is not a machine with 48. With *two* threads, the queue lock is even the slowest, since it touches more lines.
2. With 24 threads, both fair locks collapse: 15,000 and 29,000 ns. There are only 16 cores, so 8 threads are not running at any moment. In a fair lock, the next one in the line is *fixed*. If this thread is not running, all others wait until the kernel lets it run again. The unfair lock is taken by anybody who is awake.
3. The **mutex** of the system stays below 60 ns. It lets waiting threads sleep, and a thread that comes by may take the lock before one that is still waking up. So the same thread often gets it several times in a row, and the line stays in its cache. It is less fair, and here it is five times as fast.

So the rule for ordinary programs: *do not build spin locks*. The program does not control how many threads are running. A mutex that first spins for a short time and then sleeps (Section 41.5) is right in nearly all cases. Fair spin locks belong into the kernel, which can prevent a thread from being interrupted while it holds the lock or waits.

### In the kernel

Linux has used a queue lock since 2015 on x86, the **qspinlock**. It has to fit into the same 32 bits as the old lock, since that lies in thousands of structures. So the tail is not a pointer. It contains the number of a core and the number of one of four places that each core has. (Four are enough: a normal thread, a software interrupt, an interrupt, and a non-maskable interrupt can each wait for *one* lock.) And there are two shortcuts:

- If the lock is free, one compare and swap takes it. No place is needed.
- The *first* waiting core does not use a place either. It sets a bit in the lock and watches the lock itself. Only the next one starts a line.

So the common cases cost no more than before. LWN reported in 2014 on the measurements of the author, still without the second shortcut: some programs became a little slower, others 1 to 2% faster, and one disk benchmark with much contention up to 116% faster. That is typical for scalable structures: you do not see them until you need them.

RISC-V needs certain promises for this. The tail is a halfword inside the lock and is exchanged alone, which needs `amoswap.h` from the extension **Zabha**. Without it, one uses an LR/SC loop. Such a loop must be guaranteed to succeed at some time, even if all other cores write into the same line. A processor that promises this has the extension **Ziccrse**. The ticket lock needs only one `amoadd.w`. So a Linux for RISC-V can contain both and choose when it starts.

In virtual machines, the problem of the 24 threads comes back: the hypervisor may stop a virtual processor that is the next in the line. Linux has a special version for this case, in which waiting processors sleep.

<div class="side">
**Waiting with less energy.** A loop that only looks costs energy. RISC-V's extension Zawrs has `wrs.nto`: the core sleeps until somebody writes the word that it has read with `lr`, or an interrupt comes. x86 has `pause`, and `umwait` in newer processors, ARM has `wfe`. In the queue lock, this is especially useful, since each waits for its own word.
</div>

### First ask whether

All these locks only *order* the waiting. Better is not to wait. A counter that all threads add to is an example:

**Table 45.2** A common counter, nanoseconds per addition, all threads together (medians)

| threads | 1 | 4 | 12 | attempts per addition with 12 |
|---|---|---|---|---|
| `atomic_fetch_add` | 2.9 | 7.4 | 21 | 1 |
| loop with compare and swap | 1.9 | 12 | 43 | 1.9 |
| one counter for each thread, added up at the end | 0.25 | 0.27 | 0.10 | 1 |

The third line is 200 times as fast as the first one with 12 threads. Linux counts packets, page faults, and much else like this: one counter per core, and a slow sum when somebody asks. The price: the sum is not exact at any one moment, and it needs memory for each core.

### Check yourself

1. A critical section takes 100 ns, and each thread works for 900 ns outside. How many threads can the lock serve at most, if the handover cost nothing?
2. Why does the *simple* lock not collapse with 24 threads on 16 cores?
3. In a program with 8 threads on 16 cores, a profile shows 40% of the time in `pthread_mutex_lock`. Somebody suggests a queue lock. What do you suggest first?

<details><summary>Answers</summary>

1. 1,000 / 100 = 10. With more, somebody always waits.
2. When the lock becomes free, any running thread can take it. Nobody has to wait for a thread that is not running. (If the *owner* is interrupted, all wait here, too.)
3. To need the lock less: shorter sections, several locks for different parts of the data, a private copy per thread, or atomic additions. Another lock changes only the price of the handover. The section itself remains serial (Section 44.1).

</details>

## 45.3 Barriers

### A barrier with a trap

Many calculations go in steps. All threads work on step 1, and nobody may start step 2 before all have finished step 1. A **barrier** does this. The first attempt:

```c
if (atomic_fetch_sub(&missing, 1) == 1) missing = threads;    /* the last one: prepare the next round */
else while (atomic_load(&missing) != threads) { }
```

It works once in most tests, and then it hangs. The last thread sets `missing` back to 8. A fast thread sees this, does its next step, and arrives at the barrier again: 7. A slow thread, which was just interrupted, looks only now. It sees 7, and continues to wait for the *first* round, which ended long ago. Now one thread is missing in the second round, forever.

The remedy: do not wait for the counter, but for a word that says *which round* it is. Each thread remembers the round when it arrives, and waits until the word changes. The last one first sets `missing` back, and then changes the round. (The old name is *sense reversal*: one bit is enough, which changes from 0 to 1 and back.)

### Rounds of messages

All threads subtract from the same counter, one after another. So the time grows with the number of threads. Another barrier needs no counter. It goes in rounds: in round 0, I tell my right neighbor that I am here. In round 1, I tell the thread *two* places further on, then the one four places further on, and so on. Each time, I also wait for the message from the other side.

After round 0, I know that 2 threads are here (my left neighbor and I). After round 1, I know it of 4: my neighbor two places back already knew about two. After three rounds, I know it of 8. So log₂ *n* rounds are enough (rounded up; the neighbors are counted around the circle), and all threads work at the same time. This is the *dissemination barrier*. Here, too, a fast thread may already send for the next barrier. So the message contains the number of the barrier, and I wait until my word has at least this number. Figure 45.5 follows the messages to one thread.

<figure>
<img src="../figures/fig45-5.svg" width="680" alt="Eight threads in three rounds. In round 0, each sends to the thread one place further, in round 1 two places, in round 2 four places. After the rounds, each knows of 2, 4, and 8 threads. Marked are the messages through which thread 7 hears of all others: in round 0 from 0 to 1, 2 to 3, 4 to 5, and 6 to 7, in round 1 from 1 to 3 and 5 to 7, and in round 2 from 3 to 7.">
<figcaption><b>Figure 45.5</b> The dissemination barrier with 8 threads. Lines that leave on the right come in again on the left. Colored: how thread 7 hears of all others.</figcaption>
</figure>

On our Mac, the counter needs 142 ns with 4 threads and 668 with 12. The rounds need 94 and 533. Again, one chip is too small for a big difference. On machines with thousands of computers, the principle is what counts: 1,000 steps or 10.

If you ever see a parallel program that does not become faster, look at its barriers first. They do not cost much themselves. But at each of them, all wait for the slowest thread (Section 44.2).

### Check yourself

1. How many rounds does the dissemination barrier need for 100 threads? How many messages are sent altogether?
2. In the barrier with rounds and a counter, the last thread changes the round *before* it sets `missing` back. What can go wrong?

<details><summary>Answers</summary>

1. 2⁶ = 64 is not enough, 2⁷ = 128 is. So 7 rounds and 7 × 100 = 700 messages. (The counter needs fewer. But here, 100 messages travel at the same time.)
2. A fast thread sees the new round, arrives again, and subtracts 1 from the *old* counter, which is 0. Then the last thread writes `threads` over it. This arrival is lost, and the next round never ends.

</details>

## 45.4 Structures without locks

### A stack

A lock has a weakness that has nothing to do with speed. If the owner is interrupted, or dies, nobody makes progress. A **lock-free** structure (Section 41.3) avoids this. The simplest is a stack as a linked list. R. Kent Treiber described it in 1986:

```c
struct node { struct node *next; int value; };
_Atomic(struct node *) top;

void push(struct node *n) {
    struct node *old = atomic_load(&top);
    do n->next = old; while (!atomic_compare_exchange_weak(&top, &old, n));
}
struct node *pop(void) {
    struct node *old = atomic_load(&top);
    while (old && !atomic_compare_exchange_weak(&top, &old, old->next)) { }
    return old;
}
```

Each operation prepares everything in private and then makes it visible with *one* compare and swap. If somebody was faster, `old` receives the new top, and we try again.

When is such a structure correct? Each operation must look as if it happened at *one* moment between its call and its return. This is called **linearizability** (Maurice Herlihy and Jeannette Wing, 1990). For the stack, this moment is the successful compare and swap, or, if the stack is empty, the load that returns 0. To prove that a structure is right, one looks for this moment in every operation.

### The ABA problem

`push` is right. `pop` is not. Suppose the stack is A, B, C. I want to pop. I read `top` = A and A's `next` = B. Then I am interrupted. A small program plays what comes next:

```text
the stack:                         A B C
I read: top = A, next = B
other thread: pops A and B:        C
other thread: pushes A again:      A C
my CAS: works
the stack:                         B C
```

My compare and swap asks: is the top still A? It is. So it writes B. But B is no longer in the stack. The other thread owns it, has perhaps freed it, or uses it for something else. Now two owners write into the same memory. Figure 45.6 shows each step.

<figure>
<img src="../figures/fig45-6.svg" width="680" alt="Four moments of a stack. First: top points to A, A to B, B to C. I read top = A and next = B. Then another thread takes A and B away: top points to C. Then it pushes A again: top points to A, A to C. Last, my compare and swap finds A at the top and writes B: top points to B, which belongs to the other thread.">
<figcaption><b>Figure 45.6</b> The same run in four pictures. My compare and swap sees only the address of A, and this has not changed.</figcaption>
</figure>

"Pushes A again" is not a strange case. `free` followed by `malloc` often returns the same address at once.

### Ways out

There are two questions here. Can the compare and swap be *deceived*? And may I *read* `old->next` at all, if another thread may have freed this node in the meantime?

**A tag.** Put a counter next to the pointer, and add 1 at each change. Compare both together. Now A with tag 7 is not A with tag 10, and the run above ends with "my CAS: fails". One needs a compare and swap for two words, 16 bytes: `cmpxchg16b` on x86, `casp` on ARM, `amocas.q` in RISC-V's extension Zacas. Or one uses numbers of 32 bits instead of pointers, as that program does. The tag answers only the first question. So it needs nodes that are never given back to the system, but only used again as nodes. And in C, their field `next` must be `_Atomic`, too (relaxed accesses are enough): a slow thread may still read the `next` of A while the new owner of A writes it. The value it reads may be nonsense, but then the tag has changed, and the compare and swap fails.

**LR/SC.** `sc` fails if the word was *written*, not only if it is different. So ABA cannot deceive it. But C does not have it: one would write assembly. RISC-V also does not promise that such a `pop` ever succeeds, since the load of `next` stands between `lr` and `sc` (Section 42.6). And the second question remains.

**Hazard pointers.** Before I read a node, I write its address into a public word of mine: "I am using this one". Then I check that it is still the top. If not, I start again. A thread that wants to free a node looks at the public words of all threads first. If the node is there, it frees it later. This answers both questions: a node that I am looking at cannot return. The price: each reader does a store, and a full fence between it and the check (Section 43.2, the test SB).

**Waiting for all readers.** The Linux kernel uses **RCU**, *read, copy, update*, in thousands of places. Readers do almost nothing. They only mark where their reading starts and ends, and in many kernels, these marks do not contain a single instruction. A writer prepares a new copy of the node, changes one pointer to it, and then *waits* until every core has left its old reading. How does it know? In a kernel that does not interrupt its readers, it is simple: a reader may not sleep, so when a core has switched to another thread once, its old reading is over. (Kernels that may interrupt a reader have to count such readers.) Only then does the writer free the old node. The new pointer is written with a release store, so nobody sees a copy that is only half finished (Section 43.4). Figure 45.7 shows for whom the writer waits.

<figure>
<img src="../figures/fig45-7.svg" width="680" alt="A time line with four readers and a writer. The writer changes the pointer. Readers 1 and 2 began before and still read the old node. The writer waits until both have finished, then frees the old node. Readers 3 and 4 began after the change and read the new one, so the writer need not wait for them.">
<figcaption><b>Figure 45.7</b> RCU: the writer waits only for those readers who began before the pointer was changed. The reader that began last may still be reading when the old node is freed.</figcaption>
</figure>

Ordinary programs can do something similar: each thread publishes when it is reading, and memory is freed when all have moved on. This is called *epoch-based reclamation*.

| | readers pay | memory is freed | good for |
|---|---|---|---|
| tag | nothing | never, only used again | small structures with fixed nodes |
| hazard pointers | a store and a fence per node | soon; a stuck thread keeps few nodes | libraries, long operations |
| RCU | nearly nothing | after a wait of milliseconds; a stuck reader keeps *everything* | data that are read often and changed rarely |

### Is it worth it?

Lock-free does not mean faster. In Table 45.2, the loop with compare and swap needs 43 ns per addition with 12 threads. The line travels all the same, and half of the attempts are lost. The mutex of Figure 45.4 needs about the same time, 45 ns, for a somewhat larger section. The benefits are others: nobody waits for a sleeping owner, a signal handler can use it, and readers do not disturb each other.

The price is a proof. The queue of Section 43.6 has one writer and one reader and is already delicate. For general queues, use a library that others have tested for years, and read what it promises.

### Transactions in hardware

There was another hope: let the *processor* do it. In 1993, Maurice Herlihy and Eliot Moss proposed **transactional memory**. The program says "begin" and "end". In between, the caches note which lines were read and written. If another core touches one of them, everything since "begin" is undone and tried again. The coherence protocol already sees every conflict, so little hardware is needed.

Intel sold it from 2013, under the name TSX. It has had a hard life:

- 2014: an error in the first processors. An update switched it off.
- 2019: it opened a new way to read secret data from the buffers of the core (Section 38.4 has the family).
- 2021: an update switched it off by default in many processors of the years 2015 to 2019.

There was also a problem without any error. A transaction may always fail, for example because the data do not fit into the cache. So each one needs a second way, with an ordinary lock. And as soon as one thread takes this lock, all running transactions have to stop. Then they take the lock, too. A program can fall back into one long line this way.

The lesson is a general one. A feature that is allowed to fail at any time is hard to test, and nobody dares to rely on it.

### Check yourself

1. A stack is A, B. I read top = A and next = B, and I am interrupted. Another thread pops A, pushes D, and pushes A. What is the stack after my compare and swap? What is lost?
2. Why does `push` not have an ABA problem?
3. A list of 200 blocked addresses is searched for every packet, a million times per second on each core. It changes once per hour. Which of the methods fits?

<details><summary>Answers</summary>

1. Before it: A, D, B. My compare and swap works and sets the top to B. D is lost: nobody points to it. (A is mine.)
2. `push` writes only that the new node points to the old top. If the top is again the same node, this is still true, whatever happened in between. It does not read anything from the old node.
3. RCU. The reader pays nothing, so a million times nothing. The writer waits some milliseconds once per hour. With a lock, or with hazard pointers, each packet would write.

</details>

## 45.5 Networks

### The shape

A bus carries one message at a time. For more than a few cores, one builds a **network**: each core has a **router**, a small switch, and the routers are connected by links. Such a network inside of a chip is called a **network on chip**. The same ideas hold for networks that connect whole computers.

<figure>
<img src="../figures/fig45-8.svg" width="680" alt="Three networks with 16 nodes: a ring, a 4 by 4 mesh, and a 4 by 4 torus. A dashed line cuts each into two halves. It crosses 2 links in the ring, 4 in the mesh, and 8 in the torus.">
<figcaption><b>Figure 45.8</b> Three shapes for 16 nodes. The dashed line cuts each network into two halves.</figcaption>
</figure>

In a **ring**, each router has two neighbors. In a **mesh**, it has up to four. A **torus** is a mesh whose ends are connected. Three numbers describe such a shape (*topology*):

- **Longest way** (*diameter*) and **average way**, in links. They decide the time.
- **Links per router.** They decide the price.
- **Cut** (*bisection*): cut the network into two equal halves so that as few links as possible are cut. How many? If each node sends to random others, half of all packets have to cross. So the cut limits the throughput.

**Table 45.3** Networks for 64 nodes (the average is over all pairs of different nodes)

| | links | per router | longest way | average way | cut |
|---|---|---|---|---|---|
| ring | 64 | 2 | 32 | 16.25 | 2 |
| 8 × 8 mesh | 112 | 4 | 14 | 5.33 | 8 |
| 8 × 8 torus | 128 | 4 | 8 | 4.06 | 16 |
| hypercube | 192 | 6 | 6 | 3.05 | 32 |
| everyone with everyone | 2,016 | 63 | 1 | 1 | 1,024 |

(In a *hypercube*, two nodes are neighbors if their numbers are different in one bit.)

Inside of a chip, the mesh is common for many cores, since the wires are short, all of the same length, and lie in a plane. Rings are simpler and good for a small number. Intel's Xeon E7 connected up to 32 cores with three rings, and its Xeon Phi of 2015 changed from rings to a mesh of 6 × 6. Between the chips of a machine, a torus is possible. Google's TPU v4 can connect 4,096 chips as a three-dimensional torus of 16 × 16 × 16. A cut through it crosses 2 × 16 × 16 = 512 links; the same mesh would have only 256.

For very large machines, the longest way must not grow. The switch of the network Slingshot has 64 connections. 16 go to computers, 31 to the other switches of its group, so everyone with everyone, and 17 to other groups. So 32 switches and 512 computers form a group, with 32 × 17 = 544 links to the outside. Then there can be 545 groups, each connected with each other one: 279,040 connections for computers, and any switch reaches any other one in at most three steps: in my group, to the other group, in the other group. This shape is called **dragonfly**.

### Time

A packet consists of a head, which contains the goal, and data. It is divided into pieces that a link can carry in one cycle, called **flits**. Two ways to forward it:

- **As a parcel** (*store and forward*). Each router waits for the whole packet and then sends it on.
- **As a train** (*cut-through* or *wormhole*). The head goes on as soon as the router has decided, and the others follow like the wagons of a train.

Take *H* links, *r* cycles for the decision in a router, one cycle per link, and *F* flits:

$$T_{\text{parcel}} = H (r + F)$$

$$T_{\text{train}} = H (r + 1) + F - 1$$

With 4 links, *r* = 2, and 5 flits, that is 28 against 16 cycles. Figure 45.9 shows them.

<figure>
<img src="../figures/fig45-9.svg" width="680" alt="Cycles in which each of 4 links carries the 5 flits of a packet, with 2 cycles in each router. As a parcel, each link starts only when the whole packet has arrived: 28 cycles. As a train, the head goes on at once, and the last flit arrives after 16 cycles.">
<figcaption><b>Figure 45.9</b> The same packet with 5 flits over 4 links, cycle by cycle. The parcel is on one link at a time, the train on several.</figcaption>
</figure>

In the train, the length of the packet counts only once. So the distance and the length are *added*, not multiplied. All networks on chips do it this way.

Now we can calculate a cache miss in a mesh of 64 cores. A message without data has one flit. It travels 5.33 links on average, with 3 cycles each: 16 cycles. In Section 42.4, a miss whose line is modified in another cache needed several messages in a row:

- To the directory, from there to the owner, back to the directory, and to me: 4 messages, 64 cycles.
- To the directory, to the owner, and *directly* to me: 3 messages, 48 cycles.

The second way is used in large machines. It is faster, but harder: for some time, the directory does not know whether the line has arrived. So it marks the line as *busy* and makes others wait, or the protocol has additional states.

### Load

These times hold for an empty network. What if everybody sends? A simulation of the 8 × 8 mesh, in which each node sends packets of one flit to random others:

<figure>
<img src="../figures/fig45-10.svg" width="680" alt="Average time of a packet in an 8 by 8 mesh against the load. Up to 0.4 packets per node and cycle, it rises from 16 to 19 cycles. Near 0.5, it shoots up.">
<figcaption><b>Figure 45.10</b> Average time of a packet against the load. The queues in this model are unlimited.</figcaption>
</figure>

The limit follows from the cut. If each node sends λ packets per cycle, the left half sends 32λ. Of these, 32 of 63 go to the right half. The cut has 8 links in this direction:

$$32 \lambda \cdot \frac{32}{63} \le 8 \quad \Rightarrow \quad \lambda \le 0.49$$

Up to 0.4, the network is nearly as fast as when it is empty. Then the time shoots up. It is the same curve as for a service with a queue (Section 16.6). So one does not plan a network, or a server, for a load near its limit.

This is also why programs should keep their data near. A packet to a neighbor uses one link and never crosses the cut.

### Check yourself

1. A 16 × 16 mesh: how long is the longest way, and what is the cut? How many packets per node and cycle can it carry, for random goals? What do you conclude for larger meshes?
2. A packet with 9 flits goes over 6 links with *r* = 3. How long does it take as a parcel, and as a train?
3. The line with 64 bytes travels over links with 16 bytes per flit, plus one flit for the head. How much longer does the miss with 3 messages take?

<details><summary>Answers</summary>

1. 30 links. The cut is 16. 128λ × 128 / 255 ≤ 16, so λ ≤ 0.249. That is half of the 8 × 8 mesh. The number of nodes grows with *k*², but the cut only with *k*. So for random goals, each node gets less and less.
2. 6 × (3 + 9) = 72. 6 × 4 + 8 = 32.
3. The packet has 4 + 1 = 5 flits, so the last message takes 4 cycles longer: 52.

</details>

## 45.6 Routing and deadlock

### Full buffers

A network on a chip does not throw packets away. So a router may send a flit only if the next one has a free place for it. For this, it keeps a counter, the **credits**. At first, it is the number of places. Each flit that is sent costs one credit. When a flit leaves the next router, a credit comes back. With zero credits, the flit waits, and so do all behind it.

How many places are needed? Suppose it takes 5 cycles from the sending of a flit until its credit can be used again. Then 3 places allow only 3 flits in 5 cycles, 60% of the link. With 5 places, the link is never idle. It is Little's law again (Section 33.6).

### Packets in a circle

Who decides the way? In a mesh, there is a simple rule: go first along *x* until the column is right, and then along *y*. This is called **dimension-order routing**. Each router needs only the goal and its own position.

It seems wasteful always to take the same way, if others are free. Why not let each router choose the emptiest link? Because of this:

<figure>
<img src="../figures/fig45-11.svg" width="680" alt="Four packets in a square of four routers. Each occupies one link and wants the next one around the square, which is occupied by the next packet. None can move.">
<figcaption><b>Figure 45.11</b> Four packets that all turn right. Each holds the link that another one needs.</figcaption>
</figure>

A train that is stopped stands on its links, and its flits lie in the buffers of the routers. Packet 1 waits for the buffer that packet 2 occupies, packet 2 for that of packet 3, packet 3 for that of packet 4, and packet 4 for that of packet 1. This is a **deadlock**, as with two locks that are taken in different orders (Section 41.4). There, the remedy was a fixed order. It is the same here.

### How to prove that it cannot happen

In 1987, William Dally and Charles Seitz gave the method. Draw a point for each *link* (each direction counts). Draw an arrow from link *a* to link *b* if a packet can go over *a* and then directly over *b*. So it may hold *a* while it waits for *b*. **If the arrows form no circle, there is no deadlock.** Why? Then the links can be numbered so that every packet goes only to higher numbers. The packet that holds the highest occupied link does not wait for anybody, so it moves. Then the next one can move, and so on.

*x* before *y*: a packet can go from an *x* link to a *y* link, but never back. A circle in a mesh needs both kinds of turns. So there is none. (Within one direction, it always goes the same way, so there is no circle there, either.)

### A second lane

In a torus, the rule is not enough. The four links of one ring with four routers already form a circle: each packet goes two links further, each holds one, and each waits for the next one.

The remedy is a second **lane** (the name is *virtual channel*). Each router gets two separate buffers for each link. The wires are shared: in each cycle, a flit from one lane or the other uses them. A packet starts in lane 0. When it goes over the link that closes the ring, it changes to lane 1 and stays there until it leaves this ring. When it turns from *x* to *y*, it enters a new ring and starts in lane 0 again. (If it stayed in lane 1, packets could enter the *y* ring in lane 1 at every router, and the circle would be back.) Now the circle is a spiral. Lane 0 never uses the closing link. Lane 1 starts there, and since no way goes around more than half of the ring, nobody comes back to it. Figure 45.12 compares the two.

<figure>
<img src="../figures/fig45-12.svg" width="680" alt="Which link can wait for which, in a ring with four links. With one lane, link 0 waits for 1, 1 for 2, 2 for 3, and 3 for 0: a circle. With two lanes, link 0 waits for 1, 1 for 2, and 2 for link 3 in lane 1. Link 3 in lane 1 waits for link 0 in lane 1, and there it ends.">
<figcaption><b>Figure 45.12</b> Which link can wait for which, in a ring with four links. Pale: never used. On the right, each arrow leads to a later place, and no arrow leads back.</figcaption>
</figure>

In the lab, you let a program search for circles: in the torus with one lane, and with two.

Lanes have a second use. If a packet is stopped, others can pass it in the other lane. So the network carries more, although it does not have more wires. And with a lane for which the simple rule holds, one can allow free choice in the *others*. If a packet gets stuck there, it can always change to the safe one. José Duato proved in the 1990s that circles in the other lanes are then harmless. There are two conditions: a waiting packet must always be allowed to take the safe lane, and the safe lane must have no circle, also not by a detour through the free ones. So "no circle" is enough for safety, but with free choice it is not necessary.

### Deadlock through the protocol

A network without circles is not enough. Suppose the caches of two cores have full queues of incoming *requests*. To answer a request, a core has to send an *answer*. The answers stand in the network behind other requests, which do not get into the full queues. Nobody moves. The circle does not lie in the network alone, but goes through the caches.

So a coherence protocol divides its messages into classes: a request may cause a forwarded request, and this causes an answer. An answer causes nothing more, so everybody must always be able to take it. Each class gets its own lanes, or its own network. Then a higher class never waits for a lower one. This is again the same proof: an order without a circle.

### Two more states

With these messages, two additions to MESI (Section 42.2) can now be explained:

- **O**, *owned*. My line is newer than the memory, and others have copies to read. In MESI, a modified line has to be written back as soon as somebody else reads it. With O, the owner supplies the line and writes it back only later. This saves writes to the memory. With E, this makes MOESI, which AMD describes in its manuals.
- **F**, *forward*. If several caches have the line in S, which of them should answer? With F, exactly one is responsible. It is usually faster than the memory. Intel used it between processors.

### Check yourself

1. A router in a mesh always goes first along *y* and then along *x*. Is this free of deadlock? What if each *packet* may choose at its start between "*x* first" and "*y* first"?
2. A ring in *one* direction with four routers. A packet goes at most three links. Is one lane enough?
3. Why does a full buffer in *one* cache have to stop only the class of the requests, and not that of the answers?

<details><summary>Answers</summary>

1. Yes, for the same reason. The mixture is not: now there are turns from *x* to *y* and from *y* to *x*, so all four turns of Figure 45.11 are possible. With one lane for each of the two kinds, it is free again.
2. No. Link 0 leads to link 1, 1 to 2, 2 to 3, and 3 to 0: a circle. It needs two lanes, with a change at one fixed link.
3. The answers are what makes room. A core that waits for an answer has reserved the place for it when it sent its request (Section 33.6). If answers are not stopped, requests are finished at some time, and the queue becomes shorter.

</details>

## Summary

- One word for all waiting cores: the handover becomes longer with each of them, and the throughput can collapse. One word for each: a constant price.
- Fair spin locks need cores that are really running. Ordinary programs take a mutex that sleeps.
- The best lock is one that is not needed: private data, and a sum at the end.
- A barrier needs a round, not only a counter.
- A structure without locks needs one compare and swap, protection against ABA, and a plan for freeing memory.
- Longest way: time. Cut: throughput. Trains instead of parcels.
- No circle, no deadlock: in the links, in the lanes, and in the classes of messages.

This chapter leaves out queues and tables without locks in detail, locks for readers and writers, combining trees, the inside of a router, networks with several ways between computers (fat trees, Chapter 47), and the complete tables of a directory protocol.

## Lab 45. Queues, rounds, and ways

The files are in [lab-45.zip](https://leorium.com/arch/downloads/lab-45.zip). Start with `sync.h`. `sh run.sh` runs 19 tests, and the ThreadSanitizer watches.

1. **Predictions.** Answer the six questions in `predict.h` on paper.
2. **The queue lock.** Write `queue_acquire` and `queue_release` in `queue.c`. The tests also play the moment in which somebody is just swapping in.
3. **The barrier.** Write `barrier_wait` in `barrier.c`. Six threads go through it 600 times.
4. **The network.** Write `net.c`: the next step in a mesh and in a torus, the lane in the torus, and the two formulas for the time. `links.c` is finished. It follows every pair of nodes through your functions and searches for a circle.
5. **Without points.** Run `extra/locks.c` on your computer, with as many threads as cores, and with twice as many. Then change the queue lock: a thread that has waited for 1,000 rounds calls `sched_yield`. What happens to the collapse?

<details><summary>Hints</summary>

- Queue lock: prepare your place completely *before* the swap. After the swap, others can see it.
- `queue_release`: a failed compare and swap writes the value that it found into `old`. Use a fresh variable, not `me`.
- Barrier: read the round *before* you subtract. After it, the round may already be over.
- Torus: first calculate how far it is in the direction of +, modulo *k*. Then compare with *k* / 2 without a fraction.
- Lane: a packet that goes EAST has passed the closing link if its *x* is smaller than the one where it started. And the closing link itself belongs to lane 1, too.
- `waits forever` in the output: some loop never saw what it waited for. Draw the place of each thread on paper.

</details>

## Quiz 45

Allow 65 minutes, on paper, without a computer. Questions 9 to 12 are of the kind that a graduate course asks.

1. 16 cores wait. How many requests does a handover cost with a ticket lock, and with a queue lock? Where does the difference come from?
2. In `queue_release`, `next` is 0. Why may the thread not simply store 0 into the tail? Describe the sequence that goes wrong.
3. 24 threads on 16 cores use a fair spin lock. Why is it so slow? Would it help to make the critical section shorter?
4. A barrier consists of only one counter, which the last thread sets back. Describe how the second round can hang.
5. Describe an ABA error in a stack with the nodes A and B, in which node B is written after it was freed.
6. What does a tag solve, and what does it not solve?
7. A 10 × 10 mesh: how many links does it have, how long is the longest way, and what is the cut? And the torus of the same size?
8. A packet with 8 flits goes over 6 links, *r* = 3. How long does it take as a parcel, and as a train? Which one is hit harder if the packets become twice as long?
9. **Collapse, calculated.** A thread works for 10,000 cycles outside of the lock and 200 inside. With *w* waiting cores, a handover of the ticket lock takes 100 × (1 + *w*/2) cycles. (a) How long is the lock occupied for each section, together with the handover, for *w* = 0, 5, and 40? (b) If the lock is always taken, a machine with *n* cores has *w* + 1 of them at the lock, and all others are working outside. In the time that one thread needs for its work outside, 10,000 cycles, the lock serves 10,000 / S(*w*) sections. So *n* = 10,000 / S(*w*) + *w* + 1. Calculate *n* for *w* = 0, 1, 5, 10, 20, and 40. (c) What is strange about these numbers? What does it mean for a machine with 30 cores? (d) With the queue lock, a handover takes 200 cycles, always. What is its throughput with 48 cores, compared with the ticket lock?
10. A colleague replaces the lock of a hash table by a lock-free one from the internet. Its `remove` calls `free` at once. The test runs for an hour without an error, and the colleague says: "The tags protect us." (a) Which two errors are still possible? (b) Why does the test not find them? (c) The table is read 1,000 times as often as it is changed. Which method for freeing do you choose, and what must you demand from the readers?
11. An 8 × 8 torus. Each node sends packets of 4 flits to random other nodes, always the shorter way. (a) Which rate does the cut allow? (b) If both ways are equally long, the packet always goes east. Within a ring of 8, how many links to the east does a packet need on average, and how many to the west (goal random among all 8 positions)? Which rate remains? (c) Suggest a better rule. (d) Does a second lane for each link raise the limit of the cut?
12. A directory protocol with three messages: request to the directory, forwarded request to the owner, line directly to the reader. (a) All use the same buffers. Describe a deadlock, although the routing has no circle. (b) How many classes of lanes are needed, and why is an answer never a problem? (c) The owner throws its modified line out and sends it to the directory. At the same time, the directory forwards a request to this owner. What must the owner do so that the reader gets the line?

<details><summary>Answers</summary>

1. 17: one store, and 16 loads. 2: one store into the place of the next one, and its load. With the ticket lock, all wait for the same line, so all lose it.
2. Between the load of `next` and the store to the tail, thread X swaps in. It receives my place as its predecessor. My store sets the tail to 0: X is no longer in the line. X writes into my `next` and waits for its `wait`, which nobody will ever change. In addition, the next thread finds 0 and thinks that the lock is free. (Here, it even is.)
3. The next thread in the line is fixed. If it is not running at that moment, nobody can work until the kernel gives it a core, and that can take milliseconds. A shorter section hardly helps, since the time does not go into the section.
4. The last thread sets the counter back to *n*. Before a slow thread sees this, a fast one arrives for round 2 and makes it *n* − 1. The slow one waits on for *n* and is missing in round 2. The counter never reaches 0.
5. I read top = A, next = B. Another thread pops A, pops B, frees B, and pushes A. My compare and swap works and makes B the top. The next `pop` returns B to its caller, who writes into it. But B was freed, and `malloc` may have given it to somebody else.
6. It solves that a pointer looks the same although it was changed in between. It does not solve that I read from a node that has been freed. (And it can overflow: with 32 bits, after 4 billion changes during one interruption.)
7. 2 × 10 × 9 = 180 links, 9 + 9 = 18, cut 10. Torus: 200 links, 5 + 5 = 10, cut 20.
8. 6 × 11 = 66 and 6 × 4 + 7 = 31. With 16 flits: 6 × 19 = 114 and 39. The parcel pays for the length at every link.
9. (a) S = 200 + 100 × (1 + *w*/2): 300, 550, 2,300. (b) 34.3; 30.6; 24.2; 23.5; 28.7; 45.3. (c) *n* first falls and then rises again. So for the same *n*, there can be more than one state. With 30 cores, the formula gives *w* ≈ 1 and *w* ≈ 22. The first one is not a place to stay. It is the edge of a cliff: with fewer waiting cores, the line becomes empty again; with more, it grows until about 22 wait. A few cores that come at the same time are enough to cross the edge, and it does not find the way back. With 20 cores, there is no such second state. (A program that calculates the same model with chance gets: 17.0 sections per 10,000 cycles with 20 cores, 11.7 with 25, and 7.4 with 30.) (d) One section every 400 cycles. For the ticket lock, *n* = 48 gives *w* ≈ 43, so S ≈ 2,450. The queue lock is about 6 times as fast. (This model uses only averages. The paper calculates with probabilities.)
10. (a) A thread reads `next` from a node that was freed: it gets rubbish, or the page no longer exists. And a node that was given out again as something *else* does not have a tag where we expect it, so any comparison can succeed. (b) `free` usually leaves the bytes as they are, and an interruption exactly between the load and the compare and swap is rare. The AddressSanitizer and tests with forced interruptions find more. (c) RCU, or another method that waits for all readers. Readers must mark where they start and end, may not keep a pointer beyond the end, and may not sleep in between (in the kernel) or stay for a long time.
11. (a) 32λ × 4 × 32/63 ≤ 16, so λ ≤ 0.246 packets per node and cycle. (b) East: (1 + 2 + 3 + 4) / 8 = 1.25; west: (1 + 2 + 3) / 8 = 0.75. In a ring, there are as many links to the east as nodes. So each carries 1.25 × 4λ flits (times 64/63, since nobody sends to itself). This gives λ ≤ 0.197, only 80% of the limit. The links to the west are partly idle. (c) If both ways are equal, choose by chance, or go east from even nodes and west from odd ones. Then both need 1.0 on average. (d) No. Lanes share the wires. They only let packets pass each other, so that the real network comes closer to the limit.
12. (a) The queues of two caches are full of forwarded requests. To finish one, each cache has to send a line. The buffers toward the reader are occupied by requests that wait for places in these same queues. So requests wait for answers, and answers wait for requests. (b) Three: requests, forwarded requests, answers. A class may wait only for later ones. The receiver has reserved a place for each answer before it sent its request, so answers always arrive. (c) It must keep the line in a buffer until the directory has confirmed that it has received it. Until then, it answers forwarded requests from this buffer. If it threw the line away at once, the request would find nothing.

</details>

If you missed question 1, 2, 3, or 9, go back to Sections 45.1 and 45.2; 4: 45.3; 5, 6, or 10: 45.4; 7, 8, or 11: 45.5; 12: 45.6.

## Key terms

| Term | 中文 | Meaning |
|---|---|---|
| ticket lock | 號碼牌鎖 | a fair lock with a number for each thread and a display |
| queue lock, MCS lock | 佇列鎖 | a lock in which each thread waits for a word of its own |
| barrier | 屏障 | a point that nobody passes before all have arrived |
| ABA problem | ABA 問題 | a value was changed and changed back, and a compare and swap does not notice |
| hazard pointer | 風險指標 | a public note that a thread is using a node |
| RCU | 讀取、複製、更新 | writers wait until all old readers are finished |
| transactional memory | 交易式記憶體 | the hardware undoes a section if another core interferes |
| topology | 拓撲 | the shape of a network |
| bisection | 對分頻寬 | the smallest number of links between two equal halves |
| linearizability | 可線性化 | each operation looks as if it happened at one moment |
| credit | 信用額度 | permission to send one flit, since the receiver has a free place |
| flit | 流量控制單元 | the piece of a packet that is sent and stored as a unit |
| wormhole, cut-through | 蟲洞式、直通式交換 | forwarding without waiting for the whole packet |
| virtual channel | 虛擬通道 | one of several separate buffers for the same link |

## References

1. William James Dally and Brian Patrick Towles, *Principles and Practices of Interconnection Networks*, Morgan Kaufmann, 2004. Chapter 1, "Introduction to Interconnection Networks", pp. 1–24; Chapter 14, "Deadlock and Livelock", pp. 257–283. Worth reading in full. Its examples are large machines of the 1990s.
2. RISC-V International, *The RISC-V Instruction Set Manual, Volume I: Unprivileged Architecture*, version 20260120, 2026. Chapter 14, the Zawrs extension; Chapter 15, the Zacas extension; Chapter 16, the Zabha extension.
3. Intel, [support article 000059422 on Intel TSX and its microcode updates](https://www.intel.com/content/www/us/en/support/articles/000059422/processors.html).
4. Linux kernel documentation, ["TAA - TSX Asynchronous Abort"](https://docs.kernel.org/admin-guide/hw-vuln/tsx_async_abort.html).
5. John M. Mellor-Crummey and Michael L. Scott, "Algorithms for Scalable Synchronization on Shared-Memory Multiprocessors", *ACM Transactions on Computer Systems* 9(1), 1991, pp. 21–65. [doi:10.1145/103727.103729](https://doi.org/10.1145/103727.103729). Worth reading in full. Locks and barriers, with measurements. The machines are old: one of them had no caches for shared data.
6. Silas Boyd-Wickizer, M. Frans Kaashoek, Robert Morris, and Nickolai Zeldovich, "Non-scalable Locks Are Dangerous", *Linux Symposium*, 2012. Worth reading in full. The collapse, and a model for it. Two of its four programs are artificial tests, and the kernel errors were repaired later.
7. William J. Dally and Charles L. Seitz, "Deadlock-Free Message Routing in Multiprocessor Interconnection Networks", *IEEE Transactions on Computers* C-36(5), 1987, pp. 547–553. [doi:10.1109/tc.1987.1676939](https://doi.org/10.1109/tc.1987.1676939).
8. José Duato, "A New Theory of Deadlock-Free Adaptive Routing in Wormhole Networks", *IEEE Transactions on Parallel and Distributed Systems* 4(12), 1993, pp. 1320–1331. [doi:10.1109/71.250114](https://doi.org/10.1109/71.250114).
9. Maurice P. Herlihy and Jeannette M. Wing, "Linearizability: A Correctness Condition for Concurrent Objects", *ACM Transactions on Programming Languages and Systems* 12(3), 1990, pp. 463–492. [doi:10.1145/78969.78972](https://doi.org/10.1145/78969.78972).
10. Maged M. Michael, "Hazard Pointers: Safe Memory Reclamation for Lock-Free Objects", *IEEE Transactions on Parallel and Distributed Systems* 15(6), 2004, pp. 491–504. [doi:10.1109/tpds.2004.8](https://doi.org/10.1109/tpds.2004.8).
11. Paul E. McKenney, Silas Boyd-Wickizer, and Jonathan Walpole, ["RCU Usage in the Linux Kernel: One Decade Later"](https://pdos.csail.mit.edu/6.828/2019/readings/rcu-decade-later.pdf), technical report.
12. Maurice Herlihy and J. Eliot B. Moss, "Transactional Memory: Architectural Support for Lock-Free Data Structures", *ISCA 1993*, pp. 289–300. [doi:10.1145/165123.165164](https://doi.org/10.1145/165123.165164).
13. Norman P. Jouppi and others, "TPU v4: An Optically Reconfigurable Supercomputer for Machine Learning with Hardware Support for Embeddings", *ISCA 2023*, pp. 1–14. [doi:10.1145/3579371.3589350](https://doi.org/10.1145/3579371.3589350).
14. Daniele De Sensi, Salvatore Di Girolamo, Kim H. McMahon, Duncan Roweth, and Torsten Hoefler, "An In-Depth Analysis of the Slingshot Interconnect", *SC20*, 2020, pp. 1–14. [doi:10.1109/sc41405.2020.00039](https://doi.org/10.1109/sc41405.2020.00039).
15. Jonathan Corbet, ["MCS locks and qspinlocks"](https://lwn.net/Articles/590243/), LWN, March 2014.
16. Alexandre Ghiti, ["riscv: Add qspinlock support"](https://git.kernel.org/torvalds/c/ab83647fadae2f1f723119dc066b39a461d6d288), commit in the Linux kernel, November 2024. The choice between two locks on RISC-V.
