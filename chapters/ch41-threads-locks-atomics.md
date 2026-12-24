# Chapter 41. Threads, locks, and atomics

Two threads add to the same counter, a million times each. At the end, it shows one million, not two. No instruction was wrong, no bit was lost in a cable, and with one thread, the program is correct.

A program with several threads has not *one* order of steps, but millions of possible ones, and it must be right in all of them. This chapter shows what goes wrong, which instructions the hardware offers against it, and how one builds locks from them. In the lab, your own locks run on a machine that tries *every* order.

By the end of this chapter, you can:

- find the lost update in a piece of code, and say which results are possible;
- use atomic instructions, and explain the pair `lr.w` and `sc.w`;
- write a lock, and say what it must guarantee;
- choose between spinning, sleeping, an atomic instruction, and no sharing at all;
- avoid deadlocks by an order of the locks;
- judge a design with shared data: is it right, and will it scale?

You need Chapters 4, 9, 12, 16, 31, and 36.

## 41.1 Threads

### One memory, several orders

A **process** has its own address space (Section 31.1). A **thread** is one sequence of instructions *inside* of a process. Each thread has its own registers, its own program counter, and its own stack. Everything else is shared: global variables, the heap, open files.

RISC-V calls a piece of hardware that can execute one thread a **hart**. A simple core is one hart. Some cores contain two or more (Chapter 44). If there are more threads than harts, the kernel lets them take turns, a few milliseconds each. So a thread can be interrupted between *any* two instructions, and others can run for a long time before it goes on.

In C, threads are started with the library *pthreads*:

```c
void *work(void *p) { … return 0; }
pthread_t t;
pthread_create(&t, 0, work, &data);    // work(&data) starts to run
…
pthread_join(t, 0);                    // wait until it is finished
```

C11 brought its own names for the same things (`thrd_create`, `thrd_join`).

Here is the classic beginner's error. A loop starts four threads and gives each the address `&i` of its counter. When a thread looks at it, the loop has already gone on. Two threads may see the same number, and one number may be seen by nobody. Give each thread a *copy*, or an address of its own.

What is private? The registers and local variables, as long as nobody hands out their address. A global variable can be declared `thread_local`. Then each thread has its own copy. The register `tp` points to the block with these copies, and the system sets it when the thread starts. Figure 41.1 shows both sides.

<figure>
<img src="../figures/fig41-1.svg" width="680" alt="One process with two threads. Each thread has its own registers with its own program counter and stack pointer, its own stack, and its own thread_local variables. The code, the global and static variables, the heap, and the open files exist once, and both threads use them.">
<figcaption><b>Figure 41.1</b> A process with two threads. The errors of this chapter happen in the middle column.</figcaption>
</figure>

### Why threads?

- **Speed**: several cores work on one task.
- **Waiting**: while one thread waits for the disk, another answers the user.

The second reason is older and holds even on a single core. So the problems of this chapter also exist there.

### Check yourself

1. Which of these are shared between two threads of a process: the stack pointer, a `static` variable, a block from `malloc`, a local `int`?
2. A computer has one hart. Can two threads still disturb each other?

<details><summary>Answers</summary>

1. The `static` variable and the block are shared (if both threads know its address). The stack pointer and the local `int` are private, unless its address is given away.
2. Yes. The kernel can switch between any two instructions, for example between a load and the store that belongs to it.

</details>

## 41.2 Lost updates

### Three steps

`counter = counter + 1` is one line in C, but three instructions: load, add, store. Between them, another thread can act:

<figure>
<img src="../figures/fig41-2.svg" width="680" alt="A lost update. Thread A loads 5. Thread B loads 5. A adds 1 and stores 6. B adds 1 and stores 6. Two additions, but the counter has grown by only 1.">
<figcaption><b>Figure 41.2</b> Two additions, one result. Thread B stores a value that it calculated from an old one.</figcaption>
</figure>

How bad can it get? Two threads each add 1 twice. The best result is 4. The worst is not 3, but 2. Try to find the order yourself before you read on: thread A loads 0 and is stopped. B finishes its first addition, the counter is 1. Now A stores its 1. B loads this 1 and is stopped. A does its whole second addition, the counter is 2. Finally, B stores 1 + 1 = 2. Our explorer of Lab 41 has tried all orders: 2, 3, and 4 are possible.

On a MacBook Pro with M3 Max, we let threads count 100,000 times each. The compiler was told to really load and store each time:

**Table 41.1** What remains of the count without protection.

| threads | part of the additions that was kept |
|---|---|
| 2 | 50% |
| 4 | 25 to 27% |
| 8 | 12 to 14% |

The result looks as if only one thread had counted. Each core works on its own copy of the value for a while and then overwrites the work of the others.

### Why tests do not find it

With a million rounds, the error is obvious. In real programs, the dangerous window is a few nanoseconds long and is hit once per week. The number of possible orders explains why. Two threads with 20 steps each have

$$\frac{40!}{20! \times 20!} \approx 1.4 \times 10^{11}$$

orders. A test shows a handful of them, and mostly the same ones. The error then appears at the customer, whose machine has another number of cores.

In 2008, Shan Lu and colleagues studied 105 such errors in MySQL, Apache, Mozilla, and OpenOffice. 96% of them appear for certain if just *two* threads take a certain order. 97% of the errors that were not deadlocks were of two simple kinds: something that should be one step was interrupted, or two things happened in the wrong order. So it is not necessary to test with a thousand threads. It is necessary to test *orders*. This is the idea of the lab.

### Trying all orders

Can one really try them all? Not order by order, but there is a trick: many orders lead to the same **state**, that is, the same registers, memory, and positions of all threads. What happens next depends only on the state. So one collects states instead of orders. One starts with the first, lets each thread make one step, and writes down every state that is new, until nothing new appears. Figure 41.3 does this for one addition of each thread.

<figure>
<img src="../figures/fig41-3.svg" width="680" alt="All states of two threads that each load a counter and then store it plus one. The picture begins with one state and spreads out over two, three, and four states to two final ones. There are 12 states and 6 orders. In 4 of the 6 orders, the counter ends as 1, in 2 of them as 2.">
<figcaption><b>Figure 41.3</b> All states of two threads that each load the counter once and then store it plus 1. A register is forgotten after its store. Six orders pass through only 12 states, and four of them lose an addition.</figcaption>
</figure>

Two threads that each go twice through a lock have *endlessly* many orders, since a waiting thread can look any number of times. But in our lab, they have only 100 states. Two further questions are then easy to answer. Is there a state that must not exist, such as two threads inside of the lock? And is there a state from which the end cannot be reached any more?

This is called **model checking**. The limit is the number of states, which grows quickly with threads, variables, and steps. So one checks not the whole program but its core, in a small model. It is worth it. Amazon has done so since 2011 with the language TLA+, for storage systems used by millions of customers. In one case, the checker found an error whose shortest sequence had 35 steps. Reviews and tests had not found it.

### Data races in C

In C, the case is even stronger. If two threads access the same memory location, at least one of them writes, at least one access is not atomic, and nothing orders them, then this is a **data race**, and the behavior of the whole program is *undefined* (as in Section 2.6). That gives the compiler freedom. It may assume that nobody else changes an ordinary variable:

```c
int done;
void wait_for_it(void) { while (!done) { } }
```

GCC loads `done` *once*. If it is 0, the function jumps to itself forever. The compiler is right: nothing in this loop can change the variable, and the program did not say that another thread might.

Does `volatile` help? It forces the loads, and it is right for device registers (Section 15.4). But it does not make three steps into one, and it does not order the accesses to *other* variables. For threads, use the atomic types of Section 41.3.

A tool can find races even if the result was right by chance. The **ThreadSanitizer** (`-fsanitize=thread`) watches all accesses while the program runs. It reports two that no lock and no other synchronization has ordered. The program runs about ten times slower, and only code that is executed is checked. Use it for every program with threads.

### Check yourself

1. Three threads each execute `counter = counter + 1` once. Which results are possible?
2. Thread A only reads a variable, thread B writes it once. Can there be a data race?
3. A test with 8 threads ran for an hour without an error. What does this prove?

<details><summary>Answers</summary>

1. 1, 2, and 3. All three can load 0.
2. Yes. One writer is enough.
3. That the orders that occurred were harmless. It says nothing about the others, or about a machine with another timing.

</details>

## 41.3 Atomic instructions

### One step

An instruction is **atomic** if no other hart can see or do anything in the middle of it. An aligned `lw` or `sw` is atomic by itself: nobody sees half of a word. But load, change, and store together need special instructions. The extension **A** of RISC-V has two kinds, which are also extensions of their own: Zaamo and Zalrsc. A small chip may have only one of them.

The first is the **AMO** (*atomic memory operation*):

```text
amoadd.w  a0, a1, (a2)     # a0 = old value at a2; memory = old + a1
amoswap.w a0, a1, (a2)     # a0 = old value; memory = a1
```

There are also `and`, `or`, `xor`, `min`, and `max`. The core gets the cache line for itself alone, does all three steps, and lets nobody in between. How it gets the line is the topic of Chapter 42.

In C, the types with `_Atomic` use these instructions:

```c
_Atomic long counter;
atomic_fetch_add(&counter, 1);    // one amoadd
counter++;                        // the same
counter = counter + 1;            // wrong! an atomic load, then an atomic store
```

The last line is a favorite trap. Both accesses are atomic, but not the pair. The ThreadSanitizer does not complain, since there is no data race. Only the result is wrong.

### Load-reserved, store-conditional

The hardware cannot have an instruction for every operation. So the second kind is a pair with which you build your own:

- `lr.w rd, (rs1)` loads a word and places a **reservation** on it.
- `sc.w rd, rs2, (rs1)` stores only if the reservation still holds. It writes 0 into rd if it did, and something else if not.

If another hart has written the word in between, the reservation is gone, the store does nothing, and the program tries again:

```text
# *a0 = max(*a0, a1), and a2 = the old value
again: lr.w a2, (a0)
       mv   a3, a1
       bge  a1, a2, store
       mv   a3, a2
store: sc.w a4, a3, (a0)
       bnez a4, again
```

(For this example, there is also `amomax.w`.) It is an *optimistic* method: calculate first, and check at the end whether somebody disturbed. Figure 41.4 shows a disturbance.

<figure>
<img src="../figures/fig41-4.svg" width="680" alt="Hart 0 wants to make a word at least 9. It executes lr.w, gets 5, and has a reservation. Then hart 1 stores 7 into the word, and the reservation ends. The sc.w of hart 0 fails and stores nothing. In the second round, lr.w gets 7, nobody comes in between, and sc.w stores 9.">
<figcaption><b>Figure 41.4</b> Hart 0 wants the maximum of the word and 9. A store by hart 1 ends the reservation, so the first <code>sc.w</code> stores nothing. The second round uses the new value.</figcaption>
</figure>

Three rules belong to it. An `sc.w` may fail even if nobody has written, for example because the kernel switched in between. So the loop must always be there. Second, between the two, there should be only a few simple instructions: no other loads or stores, no calls. For such short loops (at most 16 instructions in all, with some more conditions), the manual promises that one of the harts succeeds in the end. For others, a machine may let the `sc.w` fail *every* time. And third, a store of the *same* value also ends the reservation. What counts is the write, not the change.

### Compare and swap

x86 has a different instruction, and C and most books use it: **compare and swap**, CAS. "If the word is still `expected`, make it `new`. Tell me whether it worked." A maximum in C:

```c
long old = atomic_load(&high);
while (old < x && !atomic_compare_exchange_weak(&high, &old, x)) { }
```

If it fails, `old` contains the value that was found, and the loop decides again. `weak` means that it may also fail for no reason, as with `sc.w`.

On RISC-V, the compiler builds this from `lr` and `sc`. A newer extension, Zacas, adds the instruction itself, `amocas.w`.

CAS has a weakness that LR/SC does not have. It compares *values*. If the word was A, became B, and is A again, CAS sees nothing. For a counter, this does not matter. If the word is a pointer to a block that was freed and given out again in the meantime, the program breaks. This is the **ABA problem**. Chapter 45 comes back to it.

### Promises about progress

A loop with CAS has no lock, but it can fail again and again while others succeed. How bad is that? There are names for three grades:

- **Blocking**: if the kernel stops one thread at a bad moment, all others may have to wait for it. Every lock is of this kind.
- **Lock-free**: whatever happens to single threads, *some* thread makes progress. The loop with CAS is of this kind: if my CAS fails because the word has changed, somebody else has succeeded. (`sc.w`, and so the `weak` CAS, can also fail for no reason. There, one relies on the manual's promise for short loops.)
- **Wait-free**: *every* thread is finished after a limited number of its own steps. A single `amoadd` is, if the hardware serves everybody.

Lock-free does not mean fast. It means that nobody can stop the others by falling asleep. That matters in an interrupt handler, which must never wait for the program that it has interrupted.

### How strong is an instruction?

Can one build everything from `amoswap`? In 1991, Maurice Herlihy found a surprising order. Take this task: several threads each propose a value, and all must agree on one of them, without anybody having to wait for another. With ordinary loads and stores, this is impossible even for two threads. With swap or fetch-and-add, it works for two, but not for three. With CAS or LR/SC, it works for any number. So this instruction is not just more comfortable. It is *stronger*, and every modern instruction set has at least one of the two.

### Check yourself

1. Why is `amoadd.w` with x0 as the target still useful?
2. Hart 0 executes `lr.w` and reads 5. Hart 1 stores 5 into the same word. What does the `sc.w` of hart 0 do? What would CAS do?
3. Somebody puts a call to `printf` between `lr.w` and `sc.w`. What can happen?

<details><summary>Answers</summary>

1. The addition is done, only the old value is thrown away. A counter often needs nothing more.
2. The `sc.w` fails, since the word was written. CAS with the expected value 5 would succeed.
3. The function executes loads, stores, and perhaps a system call. Each time, the reservation may be lost, and the loop may never end. It would also print again in each round.

</details>

## 41.4 Locks

### The critical section

Often, more than one word must change together: the count and the contents of a queue, two bank accounts. Such a piece of code is a **critical section**. Only one thread may be in it at a time. This is **mutual exclusion**, and the tool is a **lock**:

```c
acquire(&lock);
… only one thread at a time is here …
release(&lock);
```

The first idea does not work:

```c
while (lock != 0) { }     // wait until it is free
lock = 1;                 // take it
```

Two threads can both see 0 and both go in. It is the lost update again: look and take are two steps. With a swap, they are one:

```c
while (atomic_exchange(&lock, 1) != 0) { }
```

Everybody writes a 1. But only *one* gets the 0 back. This one has the lock. The others only replaced a 1 by a 1. This is a **spin lock**: the waiting threads run in a circle. To release it, one stores 0.

<figure>
<img src="../figures/fig41-5.svg" width="680" alt="A spin lock with three threads. The swap of A returns 0, so A has the lock. The swaps of B and C return 1 again and again. When A stores 0, the next swap comes from B and returns 0. Now B is inside, and C still gets 1. The lock is 1 all the time, except between the release by A and the swap of B.">
<figcaption><b>Figure 41.5</b> A spin lock over time. Each small box is a swap, with the value that it returns. Only the first swap after the release gets the 0.</figcaption>
</figure>

### Order

Something is still missing, and it is easy to overlook. The lock protects *other* data. The accesses to these must stay between `acquire` and `release`. But a compiler moves loads and stores, and so does an out-of-order core (Section 36.5). If a store of the critical section became visible only after the lock was free, the next owner would read old data.

So the instructions carry two bits:

- `.aq` (**acquire**): nothing that comes *after* this instruction may happen before it.
- `.rl` (**release**): nothing that comes *before* it may happen after it.

So: `amoswap.w.aq` to take the lock, `amoswap.w.rl` to release it. Together, they form a fence around the section. Code from outside may move in, but nothing may move out. In C, the functions such as `atomic_exchange` demand even more, unless you say `memory_order_acquire`. What exactly another hart can see, and when, fills Chapter 43.

### What a lock must guarantee

1. **Exclusion**: never two inside.
2. **Progress**: if the lock is free and somebody wants it, somebody gets it.
3. **Fairness**, if possible: nobody waits forever. Our spin lock does *not* promise this. A core that has just released it can take it again at once, since the line is still in its cache. Chapter 45 shows locks with a queue.

Edsger Dijkstra described and solved the problem in 1965, with ordinary loads and stores only. Here is a later and shorter solution for two threads, by Gary Peterson (1981):

```c
want[me] = 1;                 // I want to go in
turn = other;                 // but after you
while (want[other] && turn == other) { }
… critical section …
want[me] = 0;
```

If both come at the same time, both write into `turn`, and one of them is last. This one waits. Our explorer agrees: in all 303 states, there are never two inside. If one exchanges the first two lines, it finds an error at once. Think about how that can happen (Question 4 below).

And yet this code does *not* work on your computer, for two reasons. With ordinary variables, it is a data race, and the compiler may load `want[other]` only once (Section 41.2). And even if every access really happens, the code assumes that the other thread sees my store before I look at its `want`. Modern cores do not promise this without a fence (Chapter 43). With `_Atomic` variables, C adds what is needed. In addition, the method needs a word for each thread. So nobody uses such solutions where an atomic instruction exists.

On a single core, a kernel can also switch off interrupts for a moment (Section 12.7). With several cores, this is not enough: the others go on running. But a lock alone is not enough either, if an interrupt handler uses the same data. Suppose that the interrupt comes while this hart has the lock. The handler spins, and the owner cannot go on until the handler returns. So a kernel does both: it switches off interrupts on its own hart, and then takes the lock against the others. In Linux, this is `spin_lock_irqsave`.

### Waiting quietly

Each `amoswap` is a write, also when it fails. For a write, the core needs the line for itself alone. So eight waiting cores take the line from each other all the time, and also from the owner, who wants to release the lock.

The repair: look first, and swap only if the lock seems free.

```c
while (atomic_exchange(&lock, 1) != 0)
    while (atomic_load(&lock) != 0) { }
```

While waiting, all cores only read their own copies in the cache, and no traffic is needed. This is **test and test-and-set**.

### Check yourself

1. In the spin lock, why is it harmless that the waiting threads write 1 into the lock?
2. A programmer forgets the `.rl` in `release`. Which error can occur, and will our explorer in the lab find it?
3. Why is it bad if the lock and the data that it protects are in the same cache line, when many threads wait with `amoswap`?
4. In Peterson's solution, somebody writes `turn` first and `want` second. How do both threads get in?

<details><summary>Answers</summary>

1. The lock is 1 already. The write changes nothing. Whoever gets a 0 back is the only one.
2. A store of the critical section can become visible after the lock is free. The next owner reads old data. The explorer does not know caches, and it executes all steps in the order of the program, so it cannot find this. Chapter 43 drops this simplification. The test therefore looks at the bits.
3. The waiting cores keep taking the line away from the owner, who needs it for the data. They slow down the one for whom they are waiting.
4. Thread 0 writes turn = 1 and is stopped. Thread 1 writes turn = 0 and want[1] = 1. It sees want[0] = 0, and goes in. Now thread 0 writes want[0] = 1. It sees want[1] = 1, but turn is 0, so it is not told to wait, and goes in as well.

</details>

## 41.5 Waiting

### Spin or sleep?

If a lock is held for 50 ns, spinning is right. If it is held for a millisecond, a spinning thread wastes 4 million cycles. And if the owner is not running at all, because the kernel has given its core to another thread, everybody spins for nothing.

So a **mutex** goes to sleep: it asks the kernel to run something else. Two switches between threads cost some microseconds. That gives a rule of thumb: spin about as long as the switching would cost, then sleep. Whoever does this never loses more than twice the best possible time.

The clever part is to call the kernel only if necessary. Linux calls the tool **futex** (*fast user-space mutex*). The lock is an ordinary word with three values:

```c
/* 0: free.  1: taken.  2: taken, and perhaps somebody sleeps. */
void lock(_Atomic int *m) {
    int old = 0;
    if (atomic_compare_exchange_strong(m, &old, 1)) return;
    while (atomic_exchange(m, 2) != 0) futex_wait(m, 2);
}
void unlock(_Atomic int *m) {
    if (atomic_exchange(m, 0) == 2) futex_wake(m);
}
```

If nobody else is there, `lock` is a single CAS, and `unlock` a swap: no system call. The value 2 says "perhaps somebody sleeps", and only then does `unlock` wake one.

The call `futex_wait(m, 2)` means: sleep, *but only if the word is still 2*. Why this condition? Suppose that the owner releases the lock exactly between our swap and our sleep. Its wake-up call would find nobody, and we would then sleep forever. This is called a **lost wakeup**. The kernel compares and falls asleep in one step, so this cannot happen. Figure 41.6 shows both cases.

<figure>
<img src="../figures/fig41-6.svg" width="680" alt="Two timelines of a thread that goes to sleep while the owner releases the lock. Above, sleeping has no condition: the owner stores 0 and wakes, but nobody sleeps yet. Then the thread falls asleep, forever. Below, the thread calls futex_wait with the value 2. The kernel sees that the word is now 0 and returns at once. The next swap gets the 0, and the thread has the lock.">
<figcaption><b>Figure 41.6</b> The owner releases the lock between the swap and the sleep. Without a condition, the wake-up call is lost. With the value 2, the kernel refuses to sleep, and the thread tries again.</figcaption>
</figure>

### Waiting for a condition

Sometimes a thread waits not for a lock but for a *fact*: "the queue is not empty". It cannot wait with the lock in its hand, for then nobody could fill the queue. The solution is a **condition variable**:

```c
pthread_mutex_lock(&m);
while (count == 0) pthread_cond_wait(&not_empty, &m);   // releases m, sleeps, takes m again
… take something out …
pthread_mutex_unlock(&m);
```

The waiting and the release are again one step. The other side changes the fact *under the same lock*, and then wakes somebody:

```c
pthread_mutex_lock(&m);
… put something in …  count++;
pthread_cond_signal(&not_empty);    // wakes at least one; pthread_cond_broadcast wakes all
pthread_mutex_unlock(&m);
```

Without the lock, the change and the signal could fall between the look and the sleep of the consumer, and the wakeup would be lost again.

Note the `while`. After waking up, the thread must look once more: another one may have been faster, and the standard also allows waking up for no reason. An `if` here is one of the most common errors with threads.

A third form is the **barrier**. Nobody goes on until all have arrived, for example after each step of a simulation. The difficulty is the *second* time: a fast thread can already arrive again while a slow one has not yet left. So a barrier needs a number for the round.

### Priorities

In July 1997, the spacecraft Pathfinder landed on Mars, and after some days, its computer began to restart again and again. The reason was a mutex. A task of low importance held it. A very important task waited for it. That was planned, and would have been short. But a third task of medium importance, which did not need the mutex at all, was allowed to interrupt the first. So the least important task could not finish, and the most important one waited for both. Another task checked in every cycle whether the important one was finished. It was not, so this task restarted the machine (Section 15.8).

This is **priority inversion**. The remedy is **priority inheritance**: while somebody important waits for a mutex, its owner gets this importance. The mutex had such an option. It was switched off. The engineers switched it on from Earth, and the restarts ended.

<figure>
<img src="../figures/fig41-7.svg" width="680" alt="Three tasks on one processor, in two timelines. Above, without inheritance: the less important task takes the mutex. The important task starts, wants the mutex, and waits. The task of medium importance interrupts the owner and runs for a long time. The important one is not finished in time, and the machine restarts. Below, with inheritance: the owner gets the high importance while the important task waits, finishes its section, and hands the mutex over. The important task finishes, and only then the medium one runs.">
<figcaption><b>Figure 41.7</b> One processor, three tasks. Hatched: a task does not run, although it has work to do. Above, the most important task waits for the medium one. Below, the owner of the mutex is raised for a short time, and the medium task must wait.</figcaption>
</figure>

### Check yourself

1. Why does `unlock` not simply always call `futex_wake`?
2. `if (count == 0) pthread_cond_wait(…);` Two consumers sleep, and one element arrives. The producer wakes both. What happens?
3. Is a spin lock a good idea in a program with 16 threads on 8 cores?

<details><summary>Answers</summary>

1. It would be a system call each time, some hundred nanoseconds or more, although nearly always nobody sleeps.
2. The first takes the element. The second gets the lock afterwards, does not look again, and takes something out of an empty queue.
3. Mostly not. The owner can lose its core while the others spin through their whole time slices. A mutex that sleeps lets the owner run.

</details>

## 41.6 Designs with shared data

### Deadlock

A transfer between accounts needs both locks. Thread A moves money from 1 to 2 and takes lock 1 first. Thread B moves from 2 to 1 and takes lock 2 first.

<figure>
<img src="../figures/fig41-8.svg" width="680" alt="A deadlock. Thread A holds the lock of account 1 and waits for account 2. Thread B holds the lock of account 2 and waits for account 1. The arrows form a circle.">
<figcaption><b>Figure 41.8</b> Each holds what the other one needs. Nobody will ever go on.</figcaption>
</figure>

The explorer finds this after two steps. A **deadlock** needs four conditions at the same time (Coffman and others, 1971): the locks are exclusive; one keeps a lock while waiting for another; nobody can take it away; and the waiting forms a *circle*. Break one, and there is no deadlock.

The usual way is to break the circle by a fixed **order**: everybody takes the locks in the same order, for example by their address. Then the owner of the highest lock never waits for anybody, and so can finish. In the study of Lu and colleagues, 97% of the deadlocks involved at most two resources. So it is nearly always enough to compare locks in pairs. But no order helps against the simplest case: in 22% of the deadlocks, a thread waited for something that it held *itself*. For example, a function takes the lock and calls another one that takes it, too. So write down for each function whether its caller must already have the lock. The order must be written down as well, for no compiler checks it.

A program that hangs can be opened with a debugger: look at what each thread waits for. Two threads in `lock`, each holding what the other wants, is the picture above.

### What sharing costs

We let threads add to one counter in five ways. The time is that of all threads together, divided by the number of additions. If the work could be divided perfectly, it would fall to an eighth with 8 threads.

**Table 41.2** Nanoseconds per addition on the Mac (MacBook Pro with M3 Max, best of many runs; the times depend on which cores the threads get).

| method | 1 thread | 2 | 4 | 8 |
|---|---|---|---|---|
| a counter for each thread | 0.40 | 0.20 | 0.11 | 0.07 |
| `atomic_fetch_add` | 1.8 | 3.5 | 5.6 | 6.4 |
| a loop with CAS | 1.8 | 2.3 | 7.0 | 11.5 |
| mutex | 4.3 | 6.4 | 10.9 | 11.0 |
| simple spin lock | 1.5 | 8.6 | 32.5 | 50.0 |

<figure>
<img src="../figures/fig41-9.svg" width="680" alt="Nanoseconds per addition of all threads together, for 1, 2, 4, and 8 threads. Own counters get cheaper. An atomic addition, compare and swap, and a mutex get several times more expensive, and a simple spin lock by far the most.">
<figcaption><b>Figure 41.9</b> The same numbers. The vertical axis is logarithmic.</figcaption>
</figure>

Read the table from left to right:

- **Only the counters of one's own get faster**, by a factor of 5.6 with 8 threads. The missing part is probably due to our measurement: a whole run takes only about 50 µs, and starting and collecting eight threads counts as well.
- **Everything else gets slower with more threads.** Eight threads with `atomic_fetch_add` need 3.5 times as long for each addition as one thread alone. The line with the counter travels from core to core, and only one can have it at a time.
- **CAS** is as good as the atomic addition with one or two threads, but with eight, it takes nearly twice as long. The more threads there are, the more attempts fail, and a failed attempt has fetched the line for nothing.
- **The simple spin lock** is the cheapest lock with one thread, and by far the worst with eight. The waiting cores disturb the owner, as described in Section 41.4.
- **The mutex** starts expensive, but hardly changes after four threads. Its waiting threads sleep and leave the line alone.

These are the worst conditions: the threads do nothing except add. In a real program, they spend most of the time elsewhere, and meet less often.

### How much a lock can give

A thread needs a time *s* inside of the critical section and *p* outside, for each operation. With *n* threads, at most this many operations are done per second:

$$\min\left(\frac{n}{s + p},\ \frac{1}{s}\right)$$

The second limit is the lock itself: only one at a time. The two are equal at *n* = (*s* + *p*) / *s*. With 1 µs inside and 3 µs outside, four threads are useful, and the fifth brings nothing. In practice, it is worse, since the waiting itself costs time, as in the table. This is Amdahl's law (Section 1.6), with the lock as the part that cannot be divided. Figure 41.10 shows the example without this extra cost.

<figure>
<img src="../figures/fig41-10.svg" width="680" alt="Twelve microseconds of a program with 1 microsecond inside of the lock and 3 outside. With four threads, nobody waits, and the lock is always busy. With five threads, each waits 1 microsecond in every round. The lock was busy all the time before, so there are again 12 sections in 12 microseconds.">
<figcaption><b>Figure 41.10</b> 1 µs inside of the lock, 3 µs outside. Four threads already keep the lock busy all the time. The fifth only makes everybody wait.</figcaption>
</figure>

So make *s* small: calculate before you take the lock, and never wait for the disk or the network with a lock in your hand.

### Ways out, best first

1. **Do not share.** Each thread has its own data, and the results are added at the end. For a sum over an array, each thread adds its own part. Compilers can do this for you: with **OpenMP**, the line `#pragma omp parallel for reduction(+:sum)` in front of the loop gives each thread a part and a sum of its own, and adds them at the end. Without `reduction`, it is the race of Section 41.2.
2. **Share only what nobody changes.** Data that are only read need no lock.
3. **Hand over.** One thread owns the data. The others send it messages through a queue.
4. **Many small locks**: one for each piece of a hash table instead of one for all. More threads can work, but there is more to do wrong.
5. **Atomic instructions** for a single word, such as counters and flags.
6. **One big lock.** Slow with many threads, but easy to get right. Often it is enough! Begin with it, measure, and divide it only if it is the bottleneck.

Linux took this way. In 1996, its kernel could use several processors for the first time, and one single lock protected everything, the *big kernel lock*. It was replaced step by step by thousands of small ones. The last remains disappeared in 2011.

### Many readers

Some data are read constantly and changed rarely: a routing table, a list of settings. Readers do not disturb each other. So there are **read-write locks**: any number of readers, or one writer.

They often disappoint. To enter, a reader must count itself, and this is a write to a shared word. With short sections, the readers wait for the line of the *counter*, although they could all read the data at the same time.

The better idea is that readers write nothing at all. The writer makes a *copy*, changes it, and then switches one pointer to it, with a release store. A reader loads the pointer once and sees either the old version or the new one, both complete. The difficulty is only: when may the old version be freed? When every reader that could have seen it is finished. In the Linux kernel, this method is called **RCU** (*read, copy, update*), and it is used in thousands of places. The readers pay nearly nothing, and the writers pay everything.

<figure>
<img src="../figures/fig41-11.svg" width="680" alt="Three moments of read, copy, update. First, the pointer leads to the old version, and two readers use it. Second, the writer has made a changed copy, and the pointer still leads to the old version. Third, one store has switched the pointer to the new version. Reader 2 still uses the old version, and the new reader 3 uses the new one. The old version can be freed when reader 2 is finished.">
<figcaption><b>Figure 41.11</b> Read, copy, update. The writer never changes what a reader is looking at. Only the last step, freeing the old version, has to wait.</figcaption>
</figure>

### Questions for a review

- Which lock protects which data? Is it written next to them?
- In which order are several locks taken?
- What happens in every place where the function returns early: is the lock released?
- Does code run under the lock that we do not know, such as a callback? It could take another lock.
- Is `wait` inside of a `while`?

### Check yourself

1. Thread A takes the locks in the order 1, 2, 3; B takes 2, 3; C takes 3, 1. Is a deadlock possible?
2. A server needs 2 µs under a lock and 14 µs outside for each request. How many requests per second are possible with 4 threads, and how many with 32?
3. Why is a hash table with one lock for each bucket harder to enlarge than one with a single lock?

<details><summary>Answers</summary>

1. Yes, C breaks the order. A holds 1 and 2 and waits for 3, C holds 3 and waits for 1.
2. With 4: 4 / 16 µs = 250,000. With 32: the lock allows 1 / 2 µs = 500,000, and 32 / 16 µs would be 2 million. So 500,000.
3. Enlarging moves all elements into other buckets. For this, one needs *all* locks, in a fixed order, or a second kind of lock for the whole table.

</details>

## Summary

- Threads share memory. A thread can be interrupted between any two instructions, and other harts run at the same time.
- Load, change, and store are three steps. If another thread comes in between, updates are lost. In C, a data race makes the whole program undefined.
- AMOs do the three steps as one. LR/SC and CAS allow any operation on one word, in a loop that tries again.
- A lock makes many steps into one. It needs an atomic instruction, and an order: acquire at the beginning, release at the end.
- Spin for short times, sleep for long ones. Falling asleep and testing the condition must be one step.
- Several locks: always in the same order.
- The best sharing is none. A lock limits the whole program to one operation per critical section.

This chapter leaves out locks with a queue, structures without locks (Chapter 45), machines on which some memory is farther away (Chapter 44), and languages such as Rust, whose compiler refuses data races.

## Lab 41. Every possible order

The files are in [lab-41.zip](https://leorium.com/arch/downloads/lab-41.zip). `explore.h` describes a machine with up to three harts that tries all orders of their steps, and `locks.h` your functions. `sh run.sh` runs 17 tests. If something is wrong, you see the shortest sequence of steps that leads to the error.

1. **Predictions.** Answer the five questions in `predict.h`, before you write anything.
2. **Assembly.** In `lock.S`, write `acquire` and `release` with `amoswap.w`, and `fetch_add` and `compare_swap` with `lr.w` and `sc.w`.
3. **C.** In `sync.c`, write a lock that waits quietly, a transfer between two accounts, a queue for two values, and a barrier that can be used again and again.
4. **Numbers.** In `numbers.c`, write the formula of Section 41.6.

Then break your solution on purpose: remove the loop around `sc.w`, or change the order of the two locks. Read the sequence that the explorer prints. Can you say in one sentence what happens?

<details><summary>Hints</summary>

- Part 2: `sc.w` writes 0 if it *succeeded*. The registers t0 to t6 are free for you.
- Part 3, `put`: take the lock, look, and if the queue is full, *release it* before you look again.
- Part 3, `barrier`: remember the round *before* you register. The last one resets the count first and changes the round afterward. The others wait for the round to change.
- "Never finish" means a deadlock: follow the last steps, and ask what each hart is waiting for.
- "Too many states": does a counter grow in each round of a waiting loop?

</details>

## Quiz 41

Allow 50 minutes, on paper, without a computer. Questions 9 to 12 are of the kind that a graduate course asks.

1. What do two threads of one process share, and what does each have for itself?
2. Two threads each execute `x = x + 1` and then `x = x * 2` once, on an `x` that is 0 at first. Name the highest result, if each of the lines is atomic. Can the result be 1, if they are not?
3. What is a data race in C? Why may the compiler turn `while (!done) { }` into an endless loop?
4. Explain what `lr.w` and `sc.w` do, and give two reasons why an `sc.w` fails.
5. Why does `while (lock) { } lock = 1;` not work, even on a machine with one core?
6. What do `.aq` and `.rl` mean? Which one is at the beginning of a critical section?
7. Why does a futex get the value that the thread has seen?
8. Name the four conditions for a deadlock. Which one does an order of the locks remove?
9. Write `amoxor.w a0, a1, (a2)` with `lr.w` and `sc.w`. Then write a function that atomically adds 1 to a counter, but only if it is less than a limit in a3. Which value does it need to return, so that the caller knows what happened?
10. A stack is a linked list with an atomic pointer `top`. To take an element, a thread reads `top` (A) and `A->next` (B), and executes CAS(`top`, A, B). Give an order of steps by which two threads break the stack, although every CAS worked. Would LR/SC help?
11. A program spends 5 µs per operation, 1 µs of it with a lock. (a) How many operations per second are possible, at most? (b) The team divides the lock into 4 locks, each for a quarter of the data. What is the new limit, if the accesses are spread evenly? And if half of all accesses go to one quarter? (c) How many threads are needed to reach these limits?
12. A colleague proposes to replace a mutex around a queue by "lock-free" code with CAS, "because locks are slow". What do you ask, what do you measure, and in which cases is the colleague right?

<details><summary>Answers</summary>

1. Shared: the address space, so global variables, the heap, the code, and open files. Private: registers, program counter, and stack.
2. The orders of whole lines: +1, +1, ×2, ×2 gives 8, the highest. The result 1 is not possible, in any order. The last store of all is the last store of one of the threads. Each thread ends with its multiplication, and this stores an even number.
3. Two threads access the same location, at least one writes, at least one access is not atomic, and nothing orders them. The behavior is undefined, so the compiler may assume that it does not happen: `done` does not change in the loop, and one load is enough.
4. `lr.w` loads and reserves the word. `sc.w` stores if the reservation still holds, and reports success with 0. It fails if another hart has written the word, after an interrupt or switch, or without a visible reason.
5. Looking and taking are two steps. The kernel can switch between them, and then two threads believe that they have the lock.
6. `.aq`: later accesses may not happen before this instruction. `.rl`: earlier ones may not happen after it. `.aq` is at the beginning.
7. The lock can be released after the thread has looked and before it sleeps. The kernel compares the word with this value and sleeps only if they are equal. Otherwise, the wake-up call would be lost.
8. Exclusive use, holding while waiting, no taking away, a circle of waiting. The order removes the circle.
9. The first: `again: lr.w a0, (a2)`; `xor t0, a0, a1`; `sc.w t1, t0, (a2)`; `bnez t1, again`. The second: `again: lr.w a0, (a2)`; `bge a0, a3, done`; `addi t0, a0, 1`; `sc.w t1, t0, (a2)`; `bnez t1, again`; `done: ret`. It returns the old value. If this is less than the limit, the addition was done.
10. Thread 1 reads A and B, and is stopped. Thread 2 takes A, takes B, and puts A back. Now `top` is A again, but A's next is C. Thread 1's CAS finds A and sets `top` to B, an element that thread 2 already has. LR/SC helps here, if the load of `next` is allowed between the two: `top` was written, so the `sc.w` fails. (On RISC-V, a load in between leaves the short loops for which success is promised.) Another way is a version number next to the pointer.
11. (a) 1 / 1 µs = 1 million per second. (b) Evenly: 4 million. If half of them need one lock, this one allows 1 million, so 2 million in total. (c) Each thread manages 200,000 per second. So 5 threads for (a), and 20 and 10 for (b), if nobody ever waits. In reality, more.
12. Ask: is the mutex really the bottleneck? How long is the critical section, how many threads wait? Who frees the memory of the elements, and what about ABA? Who will maintain it? Measure: the time under the lock, the share of waiting, throughput with 1 to *n* threads, with the real work. As Table 41.2 shows, a CAS on a line that all cores want also gets slower with every thread. The colleague is right if threads must never wait for one that has been stopped, for example in interrupt handlers or with real-time demands, or if the queue has only one writer and one reader, where it is simple. Often, a queue for each thread helps more than either.

</details>

If you missed question 1, read Section 41.1 again; for 2 and 3, Section 41.2; for 4, 9, and 10, 41.3; for 5 and 6, 41.4; for 7, 41.5; and for 8, 11, and 12, 41.6.

## Key terms

| term | 中文 | meaning |
|---|---|---|
| thread | 執行緒 | a sequence of instructions inside of a process |
| hart | 硬體執行緒 | hardware that executes one thread |
| race condition | 競爭條件 | the result depends on the order of steps |
| data race | 資料競爭 | in C: two accesses without order, one of them a write |
| atomic | 不可分割的 | seen by all others as one step |
| reservation | 保留 | what `lr.w` sets and a foreign write ends |
| compare and swap | 比較並交換 | store only if the old value is as expected |
| critical section | 臨界區段 | code that only one thread may execute at a time |
| mutual exclusion | 互斥 | the guarantee for it |
| spin lock | 自旋鎖 | a lock whose waiting threads run in a circle |
| mutex | 互斥鎖 | a lock whose waiting threads sleep |
| condition variable | 條件變數 | waiting for a fact, with the lock released |
| barrier | 屏障 | nobody goes on until all have arrived |
| lock-free, wait-free | 無鎖、無等待 | some thread, or every thread, always makes progress |
| model checking | 模型檢查 | going through all states of a small model |
| deadlock | 死結 | threads that wait for each other forever |
| priority inversion | 優先權反轉 | a less important task delays a more important one |
| contention | 爭用 | several threads want the same lock or line |

## References

1. RISC-V International, *The RISC-V Instruction Set Manual, Volume I: Unprivileged Architecture*, version 20260120, 2026. Chapter 13, "'A' extension for atomic instructions", pp. 67–73.
2. ISO/IEC 9899:2024, *Programming Languages: C* (C23), cited from the draft N3220. Clause 5.1.2.5, "Multi-threaded executions and data races".
3. Shan Lu, Soyeon Park, Eunsoo Seo, and Yuanyuan Zhou, "Learning from Mistakes: A Comprehensive Study on Real World Concurrency Bug Characteristics", *ASPLOS 2008*, pp. 329–339. [doi:10.1145/1346281.1346323](https://doi.org/10.1145/1346281.1346323). Worth reading in full. Real errors with real code. All come from four large C and C++ programs, so the shares may differ elsewhere, and errors that nobody reported are missing.
4. Hans-J. Boehm, "Threads Cannot Be Implemented as a Library", *PLDI 2005*, pp. 261–268. [doi:10.1145/1065010.1065042](https://doi.org/10.1145/1065010.1065042). Worth reading in full. Eight pages on why C had to change. C11 has solved the problems that it describes.
5. Ulrich Drepper, ["Futexes Are Tricky"](https://www.akkadia.org/drepper/futex.pdf), version 1.6, November 2011. The parts "Mutex, Take 1" to "Mutex, Take 3". Worth reading in full. The mutex of Section 41.5, step by step: a first version with two errors, a correct one, and a faster one.
6. E. W. Dijkstra, "Solution of a Problem in Concurrent Programming Control", *Communications of the ACM* 8(9), 1965, p. 569. [doi:10.1145/365559.365617](https://doi.org/10.1145/365559.365617).
7. Maurice Herlihy, "Wait-Free Synchronization", *ACM Transactions on Programming Languages and Systems* 13(1), 1991, pp. 124–149. [doi:10.1145/114005.102808](https://doi.org/10.1145/114005.102808).
8. E. G. Coffman, M. Elphick, and A. Shoshani, "System Deadlocks", *ACM Computing Surveys* 3(2), 1971, pp. 67–78. [doi:10.1145/356586.356588](https://doi.org/10.1145/356586.356588).
9. G. L. Peterson, "Myths about the Mutual Exclusion Problem", *Information Processing Letters* 12(3), 1981, pp. 115–116. [doi:10.1016/0020-0190(81)90106-x](https://doi.org/10.1016/0020-0190%2881%2990106-X).
10. Chris Newcombe, Tim Rath, Fan Zhang, Bogdan Munteanu, Marc Brooker, and Michael Deardeuff, "How Amazon Web Services Uses Formal Methods", *Communications of the ACM* 58(4), 2015, pp. 66–73. [doi:10.1145/2699417](https://doi.org/10.1145/2699417).
11. Mike Jones, ["What really happened on Mars Rover Pathfinder"](http://catless.ncl.ac.uk/Risks/19.49.html), *The RISKS Digest* 19(49), December 1997. After a talk by David Wilner.
12. Glenn E. Reeves, ["What really happened on Mars?"](https://www.cs.cornell.edu/courses/cs614/1999sp/papers/pathfinder2.html), message of December 15, 1997. The answer of the person who led the software team.
