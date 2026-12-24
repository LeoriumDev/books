# Chapter 32. Address translation and protection in depth

Chapter 31 built virtual memory from two parts: a table in memory, and a small cache for its entries. On paper, a load now has to do two things one after the other: translate the address, then look into the cache. A real core does both in the same three or four cycles. This chapter shows how, and what goes wrong if one is careless.

Then it goes down two steps. *Below* the kernel, there is firmware that the kernel must not touch. And between the two, there may be another kernel, the *hypervisor*, while the first one still believes that it owns the machine. Every rented server in a data center works like this.

By the end of this chapter, you can:

- explain why first-level caches have 32, 48, or 128 KiB, and not simply more
- find the two sets in which one block can hide, and prevent a wrong answer
- decide after each change of a page table which cores must forget something
- follow a trap to the mode that handles it
- protect a region of memory with one register, without any page table
- say why x86 could not be virtualized for a long time, and what changed
- count the memory reads of a translation in a virtual machine, and reduce them

You need Chapters 12, 27, and 31.

## 32.1 The cache and the TLB at the same time

### Two orders

The simplest order is: first the TLB, then the cache with the physical address. Both the set and the tag then come from the physical address (**PIPT**, *physically indexed, physically tagged*). It is always right, but each load needs the time of both.

The other extreme uses only virtual addresses for both (**VIVT**). Then the TLB is needed only at a miss. But the same virtual address means something else in each process. After a switch, the cache would give the data of process A to process B, unless one empties it or adds the number of the space to each tag. And the rights would have to be stored in the cache as well.

Most first-level caches take the middle way. Look at which bits are needed *when*:

1. The **index** chooses the set. It is needed at the beginning.
2. The **tag** is compared at the end, when the set has been read.

The offset within the page is not translated. It is the same in the virtual and the physical address. So if the index lies completely in the page offset, one can read the set *while* the TLB is still working. When the tags come out of the cache, the physical page number comes out of the TLB, and they are compared. This is **VIPT**, *virtually indexed, physically tagged*. The two waits lie on top of each other.

<figure>
<img src="../figures/fig32-1.svg" width="680" alt="Bits 15 to 0 of an address. The page offset is bits 11 to 0. First cache, 32 KiB with 8 ways: the index is bits 11 to 6, all in the page offset. Second cache, 32 KiB with 2 ways: the index is bits 13 to 6, so bits 13 and 12 belong to the page number and can differ between two virtual addresses. The tag still begins at bit 12: it is the whole physical page number.">
<figcaption><b>Figure 32.1</b> Two caches with pages of 4 KiB. Above, all bits of the index are the same before and after the translation. Below, two of them are not.</figcaption>
</figure>

### The limit

The index lies in the page offset if one *way* of the cache is not larger than a page. So

$$\text{size} \le \text{ways} \times \text{page size}$$

With 4 KiB pages and 8 ways, this gives 32 KiB. This was the size of the first-level data cache in Intel's large cores from 2006 to 2018. Then it grew to 48 KiB, with *12* ways. It is not a power of two, and now you know why. Apple's large cores have 128 KiB. Their pages have 16 KiB, so 8 ways are enough. A decision from the operating system, the size of a page, limits the fastest cache of the chip.

Each additional way costs a comparator, a wider selection, and energy, since all ways are read at each load (Section 27.2).

### Two names, two copies

What if one builds the cache larger anyway? Then the index contains bits of the page *number*, and they can be different for two virtual addresses with the same physical one. The tag must then contain the *whole* physical page number, because the bits in the index are virtual and say nothing about the physical ones. Such two addresses are called **synonyms** or *aliases*. They are common: a library in two processes, a file that is mapped twice, or the kernel's own view of all memory (Section 31.7).

*Example.* A cache has 8 KiB and one way, so 128 sets with 64 bytes each. Bits 12 to 6 are the index. Bit 12 belongs to the page number. The virtual addresses 0x1040 and 0x4040 both lead to the physical address 0x7040, where the number 5 stands.

| | set | the program sees |
|---|---|---|
| load from 0x1040 | 65 | 5, the block is now in set 65 |
| load from 0x4040 | 1 | 5, a second copy is now in set 1 |
| store 42 to 0x1040 | 65 | |
| load from 0x4040 | 1 | **5**, the old value |

The tags are physical, and both are right. The error lies in the fact that nobody looked into the other set. So "the tags are physical" is not enough for safety. Figure 32.2 shows the cache after the store.

<figure>
<img src="../figures/fig32-2.svg" width="680" alt="A store of 42 to the virtual address 0x1040 goes to set 65 of the cache. A load from 0x4040 looks into set 1 and gets 5. Both lines have the tag 0x7, the physical page number. In memory, the word at the physical address 0x7040 is still 5. The two index values differ only in bit 12.">
<figcaption><b>Figure 32.2</b> One word of memory, two copies in the cache. The two index values differ only in bit 12, which belongs to the page number.</figcaption>
</figure>

With *k* bits of the page number in the index, a block can lie in $2^k$ sets. Three repairs are known:

- **Hardware looks for it.** At a miss, it also examines the other possible sets. If the block is there, it is moved or thrown out. A *hit* needs no search: since each miss cleans up, there is never more than one copy. AMD's Opteron did this for its instruction cache with 64 KiB and 2 ways, with 8 possible sets.
- **The next cache remembers.** The second-level cache stores for each block in which of the sets of the first level it lies.
- **The kernel gives only fitting addresses.** All virtual addresses of a frame must agree in these *k* bits. This is **page coloring**. It costs no hardware, but freedom.

The architecture of RISC-V demands that software never sees a difference from a physical cache. How the hardware does this is its own business.

### Check yourself

1. A cache has 64 KiB, 4 ways, and pages of 4 KiB. In how many sets can one block lie?
2. Why is there no synonym problem with instructions that nobody changes?
3. Why does the second-level cache not need this trick?

<details><summary>Answers</summary>

1. One way has 16 KiB, four pages. So 2 bits of the page number are in the index: 4 sets.
2. Two copies are harmless as long as nobody writes. They only waste space. But the kernel must still throw out *both* when it loads new code.
3. It is only asked after a miss in the first level. By then, the translation has long been finished. So it uses the physical address, and no name problems can occur.

</details>

## 32.2 Faster translation

### Two levels again

The TLB must answer in one cycle, for two or three loads at once. So it must be small. But it should cover a lot of memory. You know this conflict, and the solution is the same as for caches: two levels.

**Table 32.1** TLBs for data in three processors (the first two from Hennessy and Patterson, the third as reported by its own `cpuid`)

| | first level | second level |
|---|---|---|
| Arm Cortex-A53, small | 10 entries | 512, shared with instructions |
| Intel Core i7 6700 | 64 entries | 1,536, shared with instructions |
| AMD Ryzen 7 7700 | 72 entries | 3,072 |

What does each level cost? We ran a program on the Ryzen that touches one word in each of *n* pages, in random order, each load waiting for the one before. The processor's counters say how often it walked.

**Table 32.2** Cycles per load on a Ryzen 7 7700 (under Linux, five runs each)

| pages of 4 KiB touched | with 4 KiB pages | walks per load | the same memory in 2 MiB pages |
|---|---|---|---|
| 64 | 5 | 0 | 5 |
| 512 | 12 | 0 | 5 |
| 2,048 | 23 | 0 | 15 |
| 8,192 | 49 | 1 | 15 |
| 32,768 | 91 | 1 | 51 |

Compare the columns. From 512 pages on, each load misses in the first level and pays 7 or 8 cycles for the second. From 8,192 on, each load walks, and pays 34 to 40. The data themselves are the same in both columns. With 8,192 pages, *two thirds* of the time is translation. Figure 32.3 shows the two parts.

<figure>
<img src="../figures/fig32-3.svg" width="680" alt="Cycles per load with pages of 4 KiB, divided into the data and the translation. 64 pages: 5 for the data, 0 more for the translation. 512 pages: 5 for the data, 7 more for the translation. 2,048 pages: 15 for the data, 8 more for the translation. 8,192 pages: 15 for the data, 34 more for the translation. 32,768 pages: 51 for the data, 40 more for the translation.">
<figcaption><b>Figure 32.3</b> Table 32.2 as a picture. The lower part is the time with pages of 2 MiB, and the upper part is what pages of 4 KiB add.</figcaption>
</figure>

### Several walks

34 cycles are surprisingly few for four levels. The caches of Section 31.3 for the upper steps make it possible: usually, only the last entry must be read, and it comes from a data cache.

An out-of-order core has another problem. It can have ten loads under way, and several of them can miss in the TLB at once. With a single walker, they stand in line. Newer cores have several. AMD went from two to six in 2020, with Zen 3. A walk is a chain of loads that depend on each other. So the only way to more speed is to do several chains at the same time (Section 28.5).

### Sixteen neighbors

Between 4 KiB and 2 MiB, there is a large gap. The extension **Svnapot** fills it. If 16 neighboring pages lie in 16 neighboring frames, and the group begins at a multiple of 64 KiB, the kernel sets the bit N in all 16 entries. The lowest four bits of the page number then no longer say *where*. They contain the pattern `1000`, which means "group of 64 KiB". The TLB needs only one entry for all.

A core that does not want to do this can treat the group as 16 separate pages. The walker then takes the missing four bits from the virtual address. Arm has the same idea, the *contiguous bit*. AMD's cores have gone without any bit since 2017: they *notice* that entries fit together and join them.

### Check yourself

1. What reach does each level of the Ryzen's TLB have, with 4 KiB and with 2 MiB pages? (Both levels can hold both sizes.)
2. In Table 32.2, why does a load with 2 MiB pages also become slower, from 5 to 15 to 51 cycles?
3. An access hits in the first level in 98 of 100 cases, at no extra cost. A hit in the second costs 8 cycles, a walk another 40. One in ten of those that ask the second level misses there. What does translation cost per access on average?

<details><summary>Answers</summary>

1. 72 · 4 KiB = 288 KiB and 12 MiB. With 2 MiB: 144 MiB and 6 GiB.
2. The data no longer fit the first cache, then not the second. This has nothing to do with translation. That is why we need the comparison.
3. 0.02 · 8 + 0.002 · 40 = 0.24 cycles.

</details>

## 32.3 Translations that must disappear

### Which changes are dangerous?

A TLB may keep an old entry until somebody throws it out (Section 31.3). On many cores, this somebody must interrupt others. This is slow, so a kernel avoids it when it can. When may it?

Ask what the *old* entry allows:

| change | the old entry … | interrupt the others? |
|---|---|---|
| nothing → a page | does not exist, or causes a fault | no |
| read-only → writable, same frame | causes a fault that is not necessary | no |
| writable → read-only | still allows to write | **yes** |
| a page → nothing, or another frame | leads into a frame that may belong to somebody else | **yes** |
| the bit D (changed) from 1 to 0 | lets a core write without setting D again | **yes** |

If an old entry allows *less* than the table, the worst case is a page fault too many. The handler sees that the table is right, throws out its own entry, and goes on. If it allows *more*, it is a hole. (RISC-V even has an extension, Svvptc, which promises that a new valid entry is seen soon without any fence.)

The last row is easy to forget. The kernel clears D before it writes a page to the disk (Section 31.6). If a core still has the old entry with D = 1, it stores into the page again, and nobody notices. The kernel takes the page for clean, and the store is lost. For the bit A, the same thing is harmless: only the estimate of what is cold becomes a little worse. So kernels usually clear A without interrupts.

So the first page fault of a process on a new page costs no interrupts at all, no matter how many cores there are. But `munmap`, `mprotect` to fewer rights, and copy-on-write after `fork` do.

### Only those that know it

The second question is *who*. A kernel keeps a list for each address space: which cores have used it? Three cases:

- A core has never run this process: nothing to do.
- It is running it *now*: it must be interrupted, and the kernel must wait for the answer. Only then may the frame be given to somebody else.
- It has run it *before*, and does something else at the moment. Its TLB may still contain entries with the number of this space. But it cannot *use* them before it switches back. So a note is enough: "throw out before you begin". This costs one bit instead of one interrupt.

Not every kernel goes this far. Linux 6.12 on RISC-V keeps each core that has ever run the process in its list when it uses the numbers of spaces, and interrupts all of them. Figure 32.4 shows the careful way.

<figure>
<img src="../figures/fig32-4.svg" width="680" alt="Four cores over time. Core 0 changes the table, sends an interrupt to core 1, and waits for the answer. Then the frame is free. Core 1 runs the process now: it throws out its entries and answers. Core 2 ran the process before and does something else: core 0 only leaves a note, and core 2 throws out its entries before it runs the process again. Core 3 has never run it: nothing happens.">
<figcaption><b>Figure 32.4</b> Core 0 waits only for core 1, which runs the process at this moment. Core 2 does its part later, and core 3 has nothing to do.</figcaption>
</figure>

### Many at once

A program gives back 1,000 pages, and seven other cores run it. One page after the other would be 7,000 interrupts. So the kernel changes all entries first, then sends *one* interrupt to each core, with the range. This is the **TLB shootdown** of Section 31.3, in its economical form. The frames wait in a list until all have answered.

Is it better to throw out 1,000 entries one by one, or everything? Single instructions take time, but after a complete cleaning, all other translations must be read again. Linux on RISC-V draws the line at 64 pages.

The order must be right: change the tables first, then make the change visible, then throw out. `sfence.vma` does all three for one page: it waits for the stores, throws out, and orders the walks that follow. With 1,000 pages, the two orders would be repeated 1,000 times. The extension **Svinval** divides the instruction into three: one fence at the beginning, a cheap `sinval.vma` for each page, and one fence at the end.

<div class="side">
**Remote orders.** On Arm, `TLBI … IS` reaches all cores without an interrupt (Section 31.3). But the last step is also there: `DSB` waits until all have finished. A rule of Arm is stricter than on RISC-V: to change the frame of a page, one must first write an *invalid* entry, throw out the old one, and only then write the new one ("break before make").
</div>

### Check yourself

1. The kernel moves a page to another frame to make room for a large page. In what order must it copy, change the entry, and interrupt the others?
2. Eight cores run a process. It touches a new page for the first time on two of them, at the same moment. What happens?

<details><summary>Answers</summary>

1. First make the entry invalid (or read-only), then interrupt and wait, then copy, then write the new entry. If one copies first, another core can still write into the old frame, and this value is lost.
2. Both cause a page fault. One of them gets the lock and maps the page. The other one finds a valid entry when its turn comes, and simply returns. No interrupts.

</details>

## 32.4 The layer below the kernel

### Every trap begins in M

RISC-V has three modes: U for programs, S for the kernel, M for the firmware (Section 12.5). By default, *every* trap goes to M, even a system call that is meant for the kernel. The firmware would have to pass it on: copy the cause, the address, and the mode into the registers of S, and return there.

Nobody wants to pay for this with each system call. So there are two registers, `medeleg` for exceptions and `mideleg` for interrupts, with one bit for each cause. If the bit is 1, the trap goes *directly* to S. The firmware sets this once when the machine starts. This is **delegation**.

What does it bring? On the simulator Spike, we counted the instructions from the `ecall` of a program to the first instruction of the kernel's handler. With delegation, there is nothing in between. When the firmware passes it on in the shortest way that we could write, 30 instructions are executed in M first. Real firmware needs several times as many. Figure 32.5 shows both ways.

<figure>
<img src="../figures/fig32-5.svg" width="680" alt="The way of an ecall from a program to the kernel. Left, bit 8 of medeleg is 0: the trap goes down to M, 30 instructions pass it on, then the handler in S begins. Right, bit 8 is 1: the trap goes directly to the handler in S, with nothing in between.">
<figcaption><b>Figure 32.5</b> A system call without and with delegation. The 30 instructions are the shortest version that we could write.</figcaption>
</figure>

Two rules make this safe:

- A trap never goes *down*. If the firmware itself makes a mistake, M handles it, no matter what the bit says.
- Not everything should be delegated. The `ecall` from S is the kernel's own request to the firmware. If it were delegated, the kernel would call itself. The firmware also often keeps illegal instructions and misaligned loads: it can calculate in software what the hardware cannot do, and the kernel never learns about it.

### When is an interrupt taken?

For an interrupt, there is a second question: *now, or later?* First, it must be waiting (its bit in `mip`) and be allowed (its bit in `mie`), as in Section 12.6. Then the modes decide. Take an interrupt whose target is mode *t*, while the core is in mode *m*:

- *m* lower than *t*: taken at once. The global switch does not matter. A program cannot switch off the interrupts of its kernel.
- *m* equal to *t*: taken only if the switch of this mode is on (`MIE` or `SIE`).
- *m* higher than *t*: not taken. It waits until the core goes down.

If one for M and one for S are possible at the same time, M comes first.

### Windows

The kernel must not see everything of M. But some registers must be the *same*. If the kernel sets SIE, the hardware must see it. So `sstatus` is not a register of its own. It is a *window* onto `mstatus` that shows only some fields. The others read as 0 and cannot be written. `sie` and `sip` are windows onto `mie` and `mip`, and show only the interrupts that are delegated.

This is an elegant pattern: one state, several views, and each view shows as much as its owner may know.

### Check yourself

1. A page fault (cause 13) happens in the *kernel*, and bit 13 of `medeleg` is 1. Which mode handles it? And if it happens in the firmware?
2. An interrupt is delegated to S. The core is in U, and SIE is 0. Is it taken?
3. Every kernel knows that M exists, since it calls it with `ecall`. Why should it nevertheless not be able to *read* the registers and the memory of M?

<details><summary>Answers</summary>

1. S, by its own handler. In the firmware: M.
2. Yes. U is lower than S, so SIE does not matter.
3. The firmware may keep secrets, for example the keys of Section 38.7. And whoever knows the addresses and the state of a program finds its errors more easily.

</details>

## 32.5 Protection without page tables

### Why another check?

The kernel writes the page tables. So it can map *every* physical address, also the memory of the firmware. Page tables protect programs from each other, and the kernel from programs. They do not protect anybody from the kernel.

For this, M has its own list: **PMP**, *physical memory protection*. It has up to 64 entries. Each one has a region of *physical* addresses, and the rights R, W, and X. The check comes *after* the translation, for each access from S and U, and also for the reads of the walker.

Small chips without page tables use the same mechanism to separate tasks. Arm calls the relative in its microcontrollers *MPU*.

### One register for a region

A region has a start and a size. Both together in one register of 32 bits, how is this possible?

The trick is a restriction: the size is a power of two (at least 8 bytes), and the start is a multiple of it. (*Naturally aligned power of two*, NAPOT.) Then the lower bits of the start are all 0, and one can use this space for the size. One fills it with ones, up to a single 0:

```text
0x80000000 / 4      0x20000000
+ 64 KiB / 8 - 1    0x00001FFF  (13 ones)
= pmpaddr           0x20001FFF

lowest 16 bits      0001111111111111
                       ^ the lowest 0 is
                         just left of here
```

(The register holds the address without its lowest two bits, so 32 bits reach 16 GiB.) With *t* ones at the end, the region has $2^{t+3}$ bytes. The hardware finds the place of the lowest 0, and compares only the bits above it. This is a comparator with a mask, much cheaper than "larger than A and smaller than B".

For regions that do not fit, there is the mode **TOR** (*top of range*): the entry gives the end, and the entry before it the start. It needs two registers and two real comparisons.

### Who decides?

Several entries can match. The rule: the entry with the **smallest number** decides, alone. So one can punch a hole into a large region:

| entry | region | rights | purpose |
|---|---|---|---|
| 0 | 0x80000000, 64 KiB | none | the firmware |
| 1 | everything | R W X | the rest is for the kernel |

Figure 32.6 shows the hole and three accesses from S or U.

<figure>
<img src="../figures/fig32-6.svg" width="680" alt="Physical memory around the 64 KiB from 0x80000000 to 0x80010000. Entry 0 covers only these and allows nothing. Entry 1 covers everything and allows reading, writing, and executing. A load at 0x80000000 fits entry 0 and fails. A load of 8 bytes at 0x8000fffc lies only half in entry 0 and fails. A load at 0x80010000 fits only entry 1 and is allowed.">
<figcaption><b>Figure 32.6</b> The smallest number decides. An access that lies only partly in entry 0 fails as well.</figcaption>
</figure>

Three details show how carefully such rules must be written:

- **An access must lie completely in the entry.** An access with 8 bytes, of which only four are in entry 0, fails. It does not matter if both entries would allow it. Otherwise one could reach into a hole from its edge.
- **No entry fits: S and U may not, M may.** What has been forgotten is forbidden, not allowed.
- **M itself is not bound**, unless the entry has the bit L (*lock*). Then it holds for M as well, and cannot be changed until the next reset. The first program from ROM can protect itself like this from the firmware that it starts.

A failed check causes an *access fault* (1, 5, or 7), not a page fault (12, 13, or 15). The difference is important for the kernel. A page fault means "ask the kernel, it can repair this". An access fault means "somebody stronger has said no".

### Building on it

With PMP and a small program in M, one can turn the relations around. The *Keystone* project from Berkeley (2020) uses it for enclaves (Section 38.7). A monitor in M, small enough to be checked, reserves regions and switches the entries: while the kernel runs, the memory of the enclave is closed. While the enclave runs, the memory of the kernel is.

The weak point is the number of entries. All of them are compared at the same time, so there are few. The manual allows 0, 16, or 64, and some of them may be fixed to 0. A chip may also support only coarse regions, for example multiples of 4 KiB. A core is allowed to do the check early, together with the translation, and to keep the result in the TLB. For this reason, M must execute `sfence.vma` after a change of PMP, although no page table has changed. And each core has its *own* PMP registers. A new closed region must be entered on every core, which again needs interrupts.

### Check yourself

1. What does `pmpaddr` = 0x2000C1FF describe in the mode NAPOT?
2. A kernel wants to protect its *own* code from itself, after the start. Can it use PMP?
3. The table of a process is in the closed memory of the firmware by mistake. The program executes a load, and the page would be allowed. What does the core report?

<details><summary>Answers</summary>

1. Nine ones: 2^12 = 4 KiB. Without them, 0x2000C000, times 4: 0x80030000.
2. Not directly, since only M can write the registers. It can ask the firmware for it. Usually, it takes the page tables: code without W.
3. A load access fault (5). The walker reads the table with the rights of S, and PMP says no. The address that is reported is the virtual one of the load.

</details>

## 32.6 Virtual machines

### A kernel as a program

IBM had the idea in the 1960s: let several operating systems run on one expensive machine. Each one believes that it is alone. Today, almost every server in a cloud works like this. The program that makes it possible is called **hypervisor** or *virtual machine monitor*, and a system that runs on it is a **guest**.

Gerald Popek and Robert Goldberg wrote down in 1974 what one can demand of it:

- **Equivalence.** The guest behaves as on a real machine, except for time and the amount of memory.
- **Control.** It gets nothing that the hypervisor has not given to it.
- **Efficiency.** Most instructions run directly on the hardware. (This is the difference from a simulator.)

The trick is called **trap and emulate**. Run the guest's kernel in *user mode*. Its additions, loads, and branches run at full speed. If it wants to do something that only a kernel may do, for example write `sscratch`, the hardware causes a trap: illegal instruction. The hypervisor looks at the instruction, does the same to a *copy* of the register that belongs to this guest, and returns to the next instruction.

We built a very small one, with about 20 lines of C, and ran it on the simulator Spike. The guest executes five instructions for supervisor registers, and 200,000 others:

```text
trap: 0x14029073 sscratch 0 -> 42
trap: 0x14002573 sscratch 42 -> 42
trap: 0x100025f3 sstatus 2 -> 2
trap: 0x10017073 sstatus 2 -> 0
trap: 0x10002673 sstatus 0 -> 0
ecall: a0 = 42, a1 = 2, a2 = 0
traps before: 5
```

The guest wrote 42 and read 42. It switched "its" interrupts off and saw that they were off. The real `sscratch` and `sstatus` were never touched, and the 200,000 ordinary instructions cost nothing extra. Figure 32.7 shows the five traps.

<figure>
<img src="../figures/fig32-7.svg" width="680" alt="The guest's kernel in user mode executes five instructions for supervisor registers. Each one traps into the hypervisor, which works on a copy. csrw sscratch, t0: the copy of sscratch goes from 0 to 42. csrr a0, sscratch: the copy of sscratch goes from 42 to 42. csrr a1, sstatus: the copy of sstatus goes from 2 to 2. csrci sstatus, 2: the copy of sstatus goes from 2 to 0. csrr a2, sstatus: the copy of sstatus goes from 0 to 0. 200,000 ordinary instructions do not trap. The real registers are never touched.">
<figcaption><b>Figure 32.7</b> Trap and emulate. The guest believes that it changes its registers. In reality, the hypervisor changes a copy.</figcaption>
</figure>

### The condition

When does it work? Call an instruction **sensitive** if it changes the *control* of the machine: the mode, the tables, the switches for interrupts, or what a program owns. It is also sensitive if its *result* depends on the mode, or on where the program really lies in memory. An `add` or an ordinary load is not. The theorem of Popek and Goldberg says: it is sufficient that every sensitive instruction *traps* in user mode.

RISC-V fulfills this. x86 did not. In 2000, John Robin and Cynthia Irvine found 17 instructions that break the rule. The most famous one is `popf`. It loads the flags from the stack, also the one for interrupts. In user mode, it does not trap. It simply *ignores* this flag. So a guest's kernel switches its interrupts off, nothing happens, and nobody tells the hypervisor.

It was not a mistake of the time. When x86 was designed, nobody planned to run its kernel in user mode. But the lesson has remained for everyone who defines an instruction set: *an instruction that a mode may not execute must trap, never silently do something else.*

### Three ways out

- **Translate the code** (VMware, 1999). The hypervisor translates the guest's kernel piece by piece, each one just before it runs for the first time, and keeps the result. (In advance, it could not tell code from data.) Most instructions stay as they are. The 17 become other code, and so do those that would trap. User programs run directly. It sounds hopelessly slow. But a translator can do better than a trap: `popf` becomes a few ordinary instructions on the copy.
- **Change the guest** (Xen, 2003). Its kernel is told that it runs in a virtual machine, and calls the hypervisor on purpose: a **hypercall**. One can do many things with one call, for example 50 changes of page tables. For Linux, 2,995 lines had to be changed, 1.36% of its x86 code. It is called *paravirtualization*. For disks and network cards, it is still the usual way today: the guest has a driver for a card that does not exist, and puts its requests into a ring in shared memory, as for a real one (Chapter 33).
- **Change the hardware** (Intel 2005, AMD 2006). A new mode is added in which a guest's kernel can run with its own copies of the registers. Only what the hypervisor has chosen leads to an *exit*.

One would expect that the third way won immediately. In 2006, Keith Adams and Ole Agesen of VMware compared it with their translator, and the hardware was often *slower*. An entry took 2,409 cycles on a Pentium 4, and a page fault exit another 1,931. On the Core 2, it was 937 and 1,186. What hurt most was the memory. The first generation had no help for page tables.

### Shadow tables

The guest has page tables. They contain *guest physical* addresses, which are numbers that the hypervisor has invented. The real frame is elsewhere. The hardware knows only one table. What should it use?

The hypervisor builds a third one, the **shadow page table**: from the guest's virtual address directly to the real frame. The hardware uses only this one. But it must fit when the guest changes its own table. So the hypervisor makes the pages with the guest's tables read-only. Each time the guest's kernel changes an entry, there is an exit. Figure 32.8 shows the three.

<figure>
<img src="../figures/fig32-8.svg" width="680" alt="Three columns of pages: guest virtual, guest physical, real. The guest's own table leads from the first to the second, the hypervisor's list from the second to the third. The shadow table leads from the first directly to the third, and the hardware uses only this one.">
<figcaption><b>Figure 32.8</b> The shadow table joins two steps into one. When the guest changes its own table, the shadow table must follow.</figcaption>
</figure>

RISC-V supports this without any extension. With the bit TVM in `mstatus`, a guest's kernel can run in the real mode S, and only `satp` and `sfence.vma` cause a trap.

A walk is as fast as without a virtual machine. But each new page, each `fork`, and each process switch costs exits, with thousands of cycles each.

### Check yourself

1. Is reading the cycle counter sensitive in the sense of Popek and Goldberg?
2. Why could the guest of our small monitor find out that it is not alone? Name one way.
3. A guest writes a new entry 1,000 times per second, and each exit costs 2,000 cycles at 3 GHz. How much time is lost with shadow tables? And with 1 million per second?

<details><summary>Answers</summary>

1. Not in their sense. The result depends neither on the mode nor on the place in memory, and time is excluded from the equivalence. But a guest can measure with it that some instructions take thousands of cycles. So hypervisors often give the guest a corrected counter.
2. By time (a `csrr` takes hundreds of instructions), or with registers that our monitor does not emulate.
3. 2 million cycles of 3 billion, 0.07%: nothing. With a million, 67%. It depends completely on the program.

</details>

## 32.7 Two walks in one

### Counting

The second generation of hardware (AMD 2007, Intel 2008) gave the walker *two* tables:

- the guest's table: from the **guest virtual** address (GVA) to the **guest physical** address (GPA). The guest changes it as it likes, without any exit.
- the hypervisor's table: from the GPA to the real address. The guest does not know that it exists.

This is called **nested paging** or **two-stage translation**. Intel calls the second table *EPT*, AMD *NPT*, and RISC-V names the two steps *VS-stage* and *G-stage*. It sounds as if a walk with 3 levels now needs 3 + 3 = 6 reads. But look closely. The first step reads an entry from the guest's root table. Where is this table? The guest has written down its address, and it is a GPA! So before the walker can read *one* entry of the guest, it must walk through the *whole* second table.

<figure>
<img src="../figures/fig32-9.svg" width="680" alt="Sixteen memory reads in a grid of four rows and four columns. Each of the first three rows finds the guest physical address of a guest table entry with three reads of the hypervisor's table, then reads the guest's entry. The last row finds the data. Fifteen reads are table entries, the last one is the data.">
<figcaption><b>Figure 32.9</b> All reads of a translation with 3 levels for the guest and 3 for the hypervisor. Each row finds one guest physical address.</figcaption>
</figure>

For *n* levels in the guest's table and *m* in the hypervisor's, each of the *n* steps needs *m* + 1 reads. At the end, the address of the data must be translated, too, with *m* more:

$$n (m + 1) + m = (n + 1)(m + 1) - 1$$

For 3 and 3 levels, this is 15 instead of 3. For 4 and 4 levels, as on x86-64, it is 24 instead of 4. With 5 and 5, it would be 35.

### How bad is it?

Ravi Bhargava and three colleagues at AMD simulated this in 2008, first with a walker without any extra caches:

**Table 32.3** Virtual machines with 4 + 4 levels, all pages 4 KiB (Bhargava and others)

| program | walk, compared with a normal one | gain from a perfect TLB, normal | gain from a perfect TLB, virtual |
|---|---|---|---|
| web server | 3.9 times | 4.7% | 44.4% |
| Java server | 3.9 times | 13.5% | 89.0% |
| integer programs (SPEC) | 4.6 times | 11.4% | 48.6% |

A walk takes four times as long, not six, because many of the 24 reads hit in the caches. But look at the last column. The Java server could be nearly *twice* as fast if there were no TLB misses.

The remedies are old friends:

- **Cache the upper steps, in both directions.** In Figure 32.9, all rows go through the same entries in the first two columns, if the guest's memory lies together. If they are remembered, 15 reads become 7. In the study, this gave 15 to 38%.
- **Cache the finished second walks.** A small TLB from guest page to real page can make the three *left* columns of the grid disappear. If it also knows the page of the data, 3 reads are left, as without a virtual machine. (The study kept only the pages of the guest's tables in it, not the last row, and gained up to 7% more.)
- **Large pages in the hypervisor.** With 2 MiB, *m* falls from 4 to 3, and 24 becomes 19. But the most important effect is another one: the TLB holds the *result* of both walks. If both tables have a large page there, one entry covers 2 MiB, and there are fewer walks at all. If only one of them has it, the TLB must take the smaller size.

So in a cloud, the page size of the *owner* of the machine influences the speed of *your* program, and you cannot see it.

### RISC-V's way

The extension H does not add a new mode above or below the others. It adds *one bit*, V, that says "virtual". With V = 1, there are two modes: VS for the guest's kernel, VU for its programs. The hypervisor runs in S with V = 0, which is then called HS.

When V = 1, the names of the registers mean something else. The guest writes `sscratch`, and the hardware writes `vsscratch`. The guest writes `satp`, and the hardware changes `vsatp`. No trap, no exit, and the guest's kernel needs no changes. This is the mirror image of the windows in Section 32.4. There, two names lead to one register. Here, one name leads to two registers, and V decides.

What still leads to the hypervisor?

- A **guest page fault** (20, 21, or 23): the *second* table says no. `stval` has the GVA, and `htval` the GPA, shifted by two bits (or 0, if the hardware does not deliver it). The guest never learns about it. Perhaps the hypervisor has taken the page away, or the address belongs to a device that it plays in software.
- A normal page fault of the first table goes directly to the guest, if the hypervisor has set the bit in `hedeleg`. This is delegation, one floor deeper.
- An `ecall` from VS is a hypercall, and gets its own number, 10.
- `wfi`, "wait for an interrupt", if the hypervisor has asked for it: when the guest has nothing to do, another one should run.

The table of the hypervisor has a peculiarity. In *Sv39x4*, a GPA has 41 bits, two more than a virtual address in Sv39. So a guest can have four times as much physical memory as one of its programs can address, without a fourth level. Only the root becomes larger: 16 KiB with 2,048 entries.

### Devices

The last source of exits are devices. If each access to a register of a card is played in software, a fast network is impossible. A guest should use the real card *directly*. But the card does DMA with physical addresses, and the guest would give it GPAs. The answer is a page table for devices, in a unit called **IOMMU** (Section 33.3). It can use the *same* second table for the device. And many cards can divide themselves into dozens of "virtual functions" (*SR-IOV*), one for each guest.

Cloud companies went one step further. In Amazon's *Nitro* system (2017), disk, network, and even most of the management run on cards of their own. Almost nothing is left of the hypervisor on the main processor. And with *Firecracker* (paper of 2020), a virtual machine for a single function starts in about 125 ms and needs less than 5 MiB for itself. So today, one uses the protection of a whole virtual machine where one would have used a process before.

### Check yourself

1. How many reads does a walk need with 4 levels in the guest and 3 in the hypervisor? And if the hypervisor uses one page of 1 GiB for the whole guest in its Sv39 table?
2. Both tables forbid a write. Who is informed?
3. The hypervisor takes a frame away from a guest. Which entries must disappear from the TLBs?

<details><summary>Answers</summary>

1. 5 · 4 - 1 = 19. With 1 GiB, *m* = 1: 5 · 2 - 1 = 9.
2. The guest. The first table is checked before the second one is asked for the data. When the guest has repaired its table, the next attempt ends in the hypervisor.
3. All translations that lead to this frame, for all processes of the guest. The hypervisor does not know the GVAs, only the GPA. So one usually throws out everything of this guest (`hfence.gvma` can be limited to a GPA and to the number of the virtual machine, the *VMID*).

</details>

## Summary

- A first-level cache can begin with the virtual address if its index lies in the page offset. This limits it to ways × page size.
- If it is larger, one block can lie in several sets. Somebody must look there: the hardware, the next cache, or the kernel.
- Only changes that take something away need interrupts to other cores, and in a careful kernel only to those that run the process now. Many changes are collected.
- Traps go to M unless they are delegated, and never down. S sees parts of M's registers through windows.
- PMP protects physical memory from the kernel. The first matching entry decides, and what is not listed is forbidden.
- Trap and emulate works if all sensitive instructions trap. Hardware with a guest mode avoids most of the exits.
- A walk through two tables needs (*n* + 1)(*m* + 1) - 1 reads. Caches and large pages bring it back almost to normal.

This chapter leaves out how M reads memory with the kernel's translation (the bit MPRV), the state of PMP after a reset, virtual machines within virtual machines, how interrupts are delivered to a guest without an exit, how a running guest moves to another computer, and segments on x86. Attacks on all these borders are in Chapter 38.

## Lab 32. Two names, two tables, and who must forget

The files are in [lab-32.zip](https://leorium.com/arch/downloads/lab-32.zip). Start with `deep.h`. `sh run.sh` runs 29 tests.

1. **Predictions.** Answer the six questions in `predict.h` on paper.
2. **Two names.** Write a write-back cache with virtual index in `alias.c` that never gives an old value.
3. **Who takes a trap?** Write the two functions in `delegate.c`.
4. **PMP.** Write the three functions in `pmp.c`.
5. **Two walks in one.** Write `walk_two` in `nested.c`. The tests count each read.
6. **Who must forget?** Write the three functions in `shoot.c`.
7. **Without points: a guest.** `extra/guest.c` and `extra/guest.S` are the small monitor of Section 32.6. Give the guest a timer that it can set, or let it change `satp`, and print what it wanted. If you have `spike`, count how many instructions one emulation costs.

<details><summary>Hints</summary>

- `alias.c`: write one function that gives you the line for an address, no matter whether it was a hit. Then `load` and `store` have one line each.
- The other possible set is the set number with bit 6 turned over.
- `pmp_range`: for `a` with *t* ones at the end, `a & ~(a + 1)` gives exactly these ones. Calculate with 64 bits.
- `walk_two`: first write a function for the second table alone, from GPA to real address. Then the walk through the guest's table calls it four times.
- `change`: compare the page numbers first, then ask which flags of the old entry are missing in the new one.

</details>

## Quiz 32

Allow 70 minutes, on paper, without a computer. Questions 9 to 12 are of the kind that a graduate course asks.

1. A first-level cache should have 64 KiB with pages of 4 KiB and no synonym problem. How many ways does it need? Name two other solutions.
2. A cache has 16 KiB, 2 ways, blocks of 64 bytes, and pages of 4 KiB. Which virtual pages of a frame may be used with page coloring?
3. A TLB has 1,000 entries, each for 4 KiB. A program uses 40 MiB at random. What part of its accesses misses, about? What changes with Svnapot groups of 64 KiB?
4. For each change, say if other cores must be interrupted: (a) the bit A of an entry is cleared, (b) the bit G is removed, (c) X is added, (d) the kernel changes from the table of one process to that of another.
5. `medeleg` has the bits 8, 12, 13, and 15. What happens with an `ecall` from U, an `ecall` from S, and an illegal instruction in U?
6. Calculate `pmpaddr` for 1 MiB at 0x80100000. Why can one not describe 1 MiB at 0x80080000 in this way?
7. Which of these instructions are sensitive: `add`, `csrw satp`, a load, `wfi`? Which condition must they fulfill?
8. A virtual machine has 5 levels in both tables. How many reads does a walk need? How many remain if the finished second walks are all cached?
9. **A larger first level.** A team wants to go from 48 to 96 KiB for data, with blocks of 64 bytes and pages of 4 KiB. (a) How many ways are needed without synonyms? What does this cost? (b) They propose 12 ways and an alias check. In how many sets can a block lie? What must the hardware do at a miss? Does it cost time at a hit? (c) The second-level cache contains everything that is in the first (it is *inclusive*). How could it make the search unnecessary? (d) Another proposal: pages of 16 KiB. How many ways are then enough? Who would have to agree, and what becomes worse?
10. **Giving back.** A server uses 32 cores for one process. 500 times per second, it gives back a buffer of 4 MiB with small pages. An interrupt costs the core that receives it 2 µs. Throwing out one page costs 0.1 µs. After a complete cleaning, a core loses 30 µs on misses. (a) How much time do the other 31 cores lose per second if the kernel sends interrupts for each page? (b) With one interrupt per buffer, and page by page? And with a complete cleaning? What part of the 32 cores' time is this? (c) From how many pages on is the complete cleaning better? (d) Give two changes in the *program* that avoid the problem.
11. **The price of a guest.** A program has 2.5 TLB misses per 1,000 instructions and otherwise needs 1 cycle per instruction. Each read of a walk costs 10 cycles on average. (a) Calculate the cycles per instruction on a normal machine with 4 levels, and in a virtual machine with 4 and 4. (b) The hypervisor uses pages of 2 MiB, the guest does not. And if both do, and there is also only one tenth of the misses? (c) With shadow tables, a walk needs 4 reads, but each change of an entry costs an exit of 2,000 cycles. How many changes per 1,000 instructions make it as slow as 4 and 4 levels in (a)? (d) Which programs would you recommend for shadow tables today?
12. **A monitor for enclaves.** A monitor in M has 16 PMP entries, all NAPOT. The kernel must not reach the monitor or any enclave. (a) First design: one entry for each region that is closed, one for the rest. How many enclaves are possible? (b) An enclave needs 12 MiB. What are the possibilities? (c) What must the monitor do when it changes from the kernel to an enclave, besides PMP? (d) Find a design in which the number of enclaves is not limited by the entries. What is its disadvantage?

<details><summary>Answers</summary>

1. 16 ways. Or larger pages (16 KiB: 4 ways), or an alias check in hardware (or in the next cache, or page coloring).
2. One way has 8 KiB, so bit 12 is in the index. All virtual pages of a frame must have the same bit 12: either all even or all odd. (If the kernel wants to combine this with the physical address: the same as the frame.)
3. 40 MiB are 10,240 pages. About 1,000 / 10,240 = 10% hit, 90% miss. With groups, 640 entries cover everything: no misses, if the frames lie together.
4. (a) Strictly, an old entry with A = 1 only means that the next access does not set the bit again. No security problem. Kernels usually do without the interrupt, and the estimate becomes a little worse. (b) Yes: the old entry with G fits in all spaces. (c) No. (d) No: only the core itself changes its `satp`.
5. S, directly. M (bit 9 is not set). M.
6. 0x80100000 / 4 = 0x20040000, 2^20 / 8 - 1 = 0x1FFFF: 0x2005FFFF. 0x80080000 is not a multiple of 1 MiB.
7. `csrw satp` (changes the tables), `wfi` (it would stop the whole processor). They must trap in user mode, or at least the hypervisor must be able to demand it. `add` and an ordinary load are not. (The load goes through the tables, and these are under control.)
8. 6 · 6 - 1 = 35. 5.
9. (a) 96 / 4 = 24 ways: 24 comparisons and 24 blocks read at each load. This costs energy, and probably a cycle. (b) A way has 8 KiB: 2 sets. At a miss, it must also compare the 12 tags of the other set, and move the block or throw it out. A hit costs nothing extra. But the search needs the tags for a cycle in which no other load can use them. (c) It stores one more bit per block: the bit 12 of the virtual address under which the first level holds it. If a request comes with another bit, the second level tells the first one to give the block back. (d) 6 ways. The operating system and all programs that rely on 4 KiB, for example when they map files. Each small file and each small region then needs at least 16 KiB: more waste. (Or only the kernel uses them when it can, but then the cache cannot rely on it.)
10. (a) 1,024 pages · 31 cores · 2.1 µs = 66.7 ms per buffer, times 500: 33 s per second. Impossible, the 31 cores have only 31 s. The server would do nothing else. (b) Page by page: 2 + 102.4 = 104.4 µs, times 31 · 500: 1.62 s, 5.1% of 32 s. Complete: 32 µs: 0.50 s, 1.6%. (c) 30 / 0.1 = 300 pages. (d) Keep the buffer and use it again. Use large pages: then it is only 2 entries. Or let threads that do not need the buffer work in a process of their own.
11. (a) 1 + 0.0025 · 40 = 1.10. 1 + 0.0025 · 240 = 1.60. (b) 5 · 4 - 1 = 19: 1.475. Both: 4 · 4 - 1 = 15 reads, 0.00025 misses: 1.04. (c) The difference to (a) is 0.5 cycles per instruction, 500 per 1,000 instructions: 0.25 changes. So one per 4,000 instructions. (d) Those with many TLB misses in random places, but tables that hardly change: a large database that reserves its memory once at the start. But first, one would try large pages.
12. (a) One for the monitor, one for the rest: 14 enclaves. (b) One region with 16 MiB (4 are wasted). Or two entries with 8 and 4 MiB, if the start fits. (c) `sfence.vma`, since results of PMP may be in the TLB. Save the registers and clear them. Change `satp`. And against side channels: clean or divide predictors and caches (Chapter 38). (d) All enclaves lie in *one* large region. One entry closes it completely, and one entry with a smaller number opens the enclave that runs now, only on this core. So 4 entries are enough: monitor, running enclave, all enclaves, rest. Disadvantage: the large region must be reserved from the beginning, and the kernel cannot use what is free in it, unless the monitor moves enclaves.

</details>

If you missed question 1, 2, or 9, go back to Section 32.1; 3: 32.2; 4 or 10: 32.3; 5: 32.4; 6 or 12: 32.5; 7: 32.6; 8 or 11: 32.7.

## Key terms

| Term | 中文 | Meaning |
|---|---|---|
| VIPT | 虛擬索引、實體標籤 | the set from the virtual address, the tag from the physical one |
| synonym, alias | 同義位址、別名 | two virtual addresses for one physical one |
| page coloring | 頁面著色 | the kernel gives only addresses that choose the same set |
| TLB shootdown | TLB 擊落 | other cores are made to forget a translation |
| Svnapot, Svinval | | 16 pages in one entry; cheap throwing out of many pages |
| delegation | 委派 | a trap goes directly to S |
| PMP | 實體記憶體保護 | regions of physical memory with rights, set by M |
| NAPOT | 自然對齊的二的冪 | a region whose size is a power of two and whose start is a multiple of it |
| access fault | 存取錯誤 | PMP or the memory system says no |
| hypervisor, virtual machine monitor | 虛擬機器監視器 | runs several operating systems on one machine |
| guest | 客體 | a system in a virtual machine |
| trap and emulate | 陷入並模擬 | sensitive instructions trap and are played in software |
| sensitive instruction | 敏感指令 | changes the control of the machine, or shows the mode or the real place |
| paravirtualization, hypercall | 半虛擬化、超級呼叫 | the guest knows it, and asks the hypervisor |
| shadow page table | 影子頁表 | from the guest's virtual address directly to the real frame |
| nested paging, two-stage translation | 巢狀分頁、兩階段轉譯 | the hardware walks both tables |
| guest physical address | 客體實體位址 | what the guest believes to be physical |

## References

1. John L. Hennessy and David A. Patterson, *Computer Architecture: A Quantitative Approach*, 6th ed., Morgan Kaufmann, 2019. Section 2.4, "Virtual Memory and Virtual Machines", pp. 118–126; Section 2.6, "Putting It All Together: Memory Hierarchies in the ARM Cortex-A53 and Intel Core i7 6700", pp. 129–142; Section B.4, "Virtual Memory", pp. B-40–B-49; Section B.5, "Protection and Examples of Virtual Memory", pp. B-49–B-57. The first two rows of Table 32.1 are from this book.
2. RISC-V International, *The RISC-V Instruction Set Manual, Volume II: Privileged Architecture*, version 20250508, 2025. Section 3.7, "Physical Memory Protection", pp. 66–71; Chapter 13, "'Svnapot' extension", pp. 143–144; Chapter 15, "'Svinval' extension", pp. 147–148; Chapter 21, "'H' extension for hypervisor support", pp. 158–194.
3. Gerald J. Popek and Robert P. Goldberg, "Formal Requirements for Virtualizable Third Generation Architectures", *Communications of the ACM* 17(7), 1974, pp. 412–421. [doi:10.1145/361011.361073](https://doi.org/10.1145/361011.361073). Worth reading in full. Ten pages, one definition after the other, and a theorem that companies ran into 25 years later.
4. Keith Adams and Ole Agesen, "A Comparison of Software and Hardware Techniques for x86 Virtualization", *ASPLOS 2006*, pp. 2–13. [doi:10.1145/1168857.1168860](https://doi.org/10.1145/1168857.1168860). Worth reading in full. The authors worked for the company whose software won the comparison, but they explain exactly why, and their prediction about page tables came true.
5. Ravi Bhargava, Benjamin Serebrin, Francesco Spadini, and Srilatha Manne, "Accelerating Two-Dimensional Page Walks for Virtualized Systems", *ASPLOS 2008*, pp. 26–35. [doi:10.1145/1346281.1346286](https://doi.org/10.1145/1346281.1346286). The numbers are from a simulation.
6. John Scott Robin and Cynthia E. Irvine, "Analysis of the Intel Pentium's Ability to Support a Secure Virtual Machine Monitor", *9th USENIX Security Symposium*, 2000, pp. 129–144.
7. Paul Barham, Boris Dragovic, Keir Fraser, Steven Hand, Tim Harris, Alex Ho, and others, "Xen and the Art of Virtualization", *SOSP 2003*, pp. 164–177. [doi:10.1145/945445.945462](https://doi.org/10.1145/945445.945462).
8. Dayeol Lee, David Kohlbrenner, Shweta Shinde, Krste Asanović, and Dawn Song, "Keystone: An Open Framework for Architecting Trusted Execution Environments", *EuroSys 2020*, pp. 1–16. [doi:10.1145/3342195.3387532](https://doi.org/10.1145/3342195.3387532).
9. Alexandru Agache, Marc Brooker, Andreea Florescu, Alexandra Iordache, Anthony Liguori, Rolf Neugebauer, and others, "Firecracker: Lightweight Virtualization for Serverless Applications", *NSDI 2020*, pp. 419–434.
10. Linux kernel, version 6.12, file `arch/riscv/mm/tlbflush.c`. How Linux on RISC-V cleans the TLBs.
11. Ian Cutress and Andrei Frumusanu, ["AMD Zen 3 Ryzen Deep Dive Review: 5950X, 5900X, 5800X and 5600X Tested"](https://www.anandtech.com/show/16214), AnandTech, November 2020. The page walkers of Zen 3.
