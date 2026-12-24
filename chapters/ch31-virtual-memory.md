# Chapter 31. Virtual memory and the operating system

Print the address of a variable in two programs that run at the same time. You may see the same number twice, with different contents. Neither program is wrong. The addresses in a program are not places in the memory chips. The hardware translates each of them, at every load, store, and instruction fetch, with a table that the operating system has written. From this one idea follow protection between programs, quick starts, cheap copies of whole processes, and programs larger than the memory. It also has a price, which big servers feel every day.

By the end of this chapter, you can:

- translate an address by hand through the two-level tables of RISC-V, with all the checks;
- explain why page tables are trees, and calculate their size;
- predict when a program will suffer from TLB misses, and what large pages give and take;
- say which translations must be thrown away after a change, and what happens if one forgets;
- follow a page fault through hardware and kernel: new memory, `fork`, files, and swapping;
- compare replacement policies, and explain why real kernels use an approximation;
- write the walk, a TLB, copy-on-write, and the clock algorithm, and check the walk against a real implementation.

You need Chapters 1, 12, 15, and 27.

## 31.1 Pages and frames

### The problem

Three programs share a computer. If their addresses were places in the chips, there would be three problems. Any program could read and destroy the data of the others. The linker (Chapter 14) would have to know which memory is free on the day when the program runs. And a program that wants 1 GiB in one piece could not start while the free memory lies in many small holes.

An early solution uses two registers per program. The hardware adds the **base** to every address and compares it with the **bound**. This is cheap, and it solves the first two problems. But the memory of a program must still be one piece. Programs of different sizes come and go, and the holes between them become useless. To close them, one must move whole programs.

The solution that won cuts everything into pieces of the *same* size. An address in the program is a **virtual address**, and the memory chips see a **physical address**. The virtual memory of a program is divided into **pages**, usually of 4 KiB, and the physical memory into **frames** of the same size. A **page table** says for each page in which frame it lies. Any page fits into any frame, so holes cannot become useless. Figure 31.1 compares the two solutions.

<figure>
<img src="../figures/fig31-1.svg" width="680" alt="Physical memory, twice. Above, with base and bound: the programs A, B, and C lie in one piece each, with holes of 3, 2, and 3 units between them. Program D needs 6 units. 8 are free, but no hole is large enough. Below, with pages: the 6 pages of D go into any free frames.">
<figcaption><b>Figure 31.1</b> The same free memory, twice. In one piece, D does not fit. In pages, it does, and two frames are left.</figcaption>
</figure>

### A small translation

A page of 4 KiB has $2^{12}$ bytes. The lowest 12 bits of an address say which byte of the page is meant. They are the **offset**, and translation does not change them. The bits above are the **virtual page number**, VPN. The table replaces it with a **physical page number**, PPN.

Let a program have four pages:

| page | frame | rights |
|---|---|---|
| 0 | none | |
| 1 | 5 | read, execute |
| 2 | 9 | read, write |
| 3 | 7 | read, execute |

The program loads from 0x2A34. The page is 2 and the offset 0xA34. The table says frame 9, so the memory sees 0x9A34. A store to 0x1000 fails, because page 1 may not be written. And any access through the pointer 0 fails, because page 0 has no frame. Kernels leave it empty on purpose, to catch null pointers.

<figure>
<img src="../figures/fig31-2.svg" width="680" alt="Two processes with four pages each, and nine frames of physical memory between them. Page 1 of process A lies in frame 5, page 1 of process B in frame 2. Page 3 of both leads to the same frame 7, which holds the C library. Page 0 of both is empty.">
<figcaption><b>Figure 31.2</b> Two processes, each with its own page table. Both use page 1 and mean different frames. The frame with the code of the C library is used by both.</figcaption>
</figure>

A program together with its page table and its registers is a **process**. The set of virtual addresses with their meaning is its **address space**. What the figure shows gives us four things at once:

- **Protection.** A process cannot even name the memory of another. No virtual address leads there, unless the kernel wants it.
- **The same addresses for everybody.** The linker can place each program at the same address.
- **Sharing.** Two tables can point to the same frame. The machine code of the C library exists once in memory and is used by hundreds of processes.
- **Freedom to be late.** An entry can say "nothing here". The first access then calls the kernel, which can still provide the page. Section 31.5 is about this.

### The page size

A small page wastes little. The last page of each region is on average half empty. A large page needs fewer entries, and one entry in the hardware reaches further. In 1962, the Atlas computer in Manchester, the first with this system, had pages of 512 words of 48 bits, so 3 KiB. Most of today's systems use 4 KiB. Apple's Macs with Arm processors use 16 KiB, for a reason that you already know: the size of the first cache is limited by page size times ways (Section 27.6).

### Check yourself

1. In the table above, where do the addresses 0x3FFC and 0x4000 lead?
2. A program needs 10,001 bytes in one region. How many pages of 4 KiB is this, and how many bytes are wasted? And with 16 KiB?
3. Why does the hardware not need to add anything to get from page and offset to the physical address?

<details><summary>Answers</summary>

1. 0x3FFC: page 3, offset 0xFFC, so 0x7FFC. 0x4000 is page 4, which is not in the table: the access fails.
2. Three pages, 12,288 bytes, of which 2,287 are wasted. With 16 KiB: one page, and 6,383 bytes are wasted.
3. Frames start at multiples of their size. So the lowest 12 bits of a frame's address are 0, and the offset can simply be put there. Only wires are needed.

</details>

## 31.2 The table as a tree

### The size of one long table

A 32-bit address space has $2^{20}$ pages. With 4 bytes per entry, the table takes 4 MiB, for each process, even for one that prints one line. With 48-bit addresses and entries of 8 bytes, it would take 512 GiB.

But almost all entries would say "nothing here". A process uses a few regions: code, data, heap, and stack, with huge gaps between them. So we cut the table itself into pages and keep only the pieces that contain something. A second, short table says where the pieces are.

RISC-V calls its scheme for 32-bit processors **Sv32**. The virtual address is cut into three fields of 10, 10, and 12 bits. The first selects one of 1,024 entries in the **root** table. The entry leads to a second table. The second field selects an entry there, and this entry contains the frame. Each table has 1,024 entries of 4 bytes, which is exactly one page. So the kernel can take the memory for tables from the same place as all other frames.

A second-level table covers $1024 \times 4$ KiB = 4 MiB. A process with 1 MiB of code and data and a small stack far away needs the root and two tables: 12 KiB instead of 4 MiB. The price is a second memory access for each translation. Figure 31.3 shows this process.

<figure>
<img src="../figures/fig31-3.svg" width="680" alt="The root table has 1,024 entries. One entry leads to a second-level table for code and data, which covers 4 MiB, of which 1 MiB is used: 256 of 1,024 entries. Another entry, far away, leads to a table for the stack. All other entries of the root are empty and need no tables. Below, to scale: one long table takes 4 MiB, the three small ones together 12 KiB.">
<figcaption><b>Figure 31.3</b> The tables of a small process in Sv32. The empty entries of the root need no tables below them.</figcaption>
</figure>

Figure 31.4 follows one address through such a tree. The next two sections explain its parts.

<figure>
<img src="../figures/fig31-4.svg" width="680" alt="The virtual address 0x00403A10 is cut into 1, 3, and A10. satp gives the root table at 0x80400000. Its entry 1 leads to the table at 0x80401000. Entry 3 of that table contains the frame 0x80801. With the offset A10, the physical address is 0x80801A10.">
<figcaption><b>Figure 31.4</b> The walk for the address 0x00403A10. Two reads of memory give the frame 0x80801. The offset goes through unchanged.</figcaption>
</figure>

### The page table entry

An entry, called **PTE** for *page table entry*, has a PPN of 22 bits and ten more bits:

| bit | name | meaning if 1 |
|---|---|---|
| 0 | V | valid: there is something here |
| 1, 2, 3 | R, W, X | the page may be read, written, executed |
| 4 | U | the page belongs to user mode |
| 5 | G | global: the same in all address spaces |
| 6 | A | accessed: the page was used |
| 7 | D | dirty: the page was written |
| 8, 9 | | free for the kernel; the hardware ignores them |
| 31–10 | PPN | number of the frame, or of the next table |

If V is 0, the hardware ignores all other bits. The kernel can use the 31 bits for its own notes, for example the place on the disk where the page is now.

A valid entry with R = W = X = 0 is a **pointer** to the next table. If R or X is 1, it is a **leaf**: the translation ends here. W without R is not allowed. Figure 31.5 shows one entry of each kind.

<figure>
<img src="../figures/fig31-5.svg" width="680" alt="Two page table entries, bit by bit. The root entry 0x20100401 has the page number 0x80401 and only V set: a pointer to the next table. The second-level entry 0x20200417 has the page number 0x80801 and U, W, R, and V set: a leaf, readable and writable from user mode.">
<figcaption><b>Figure 31.5</b> The two entries that the walk in Figure 31.4 reads. The ten lowest bits decide what the number on the left means.</figcaption>
</figure>

22 bits of PPN and 12 of offset make a physical address of 34 bits. So a machine with 32-bit addresses can have 16 GiB of memory, although each single process sees only 4 GiB.

### The walk

The register `satp` holds the page number of the root and a bit that switches translation on. The hardware part that reads the tables is the **page table walker**. For an access to the address 0x00403A10 with the root at 0x80400000, it does this:

1. Cut the address: VPN[1] = 1, VPN[0] = 3, offset = 0xA10.
2. Read the root entry 1, at 0x80400000 + 4 × 1 = 0x80400004. Say it contains 0x20100401. V is 1, and R, W, and X are 0: a pointer. The PPN is 0x20100401 >> 10 = 0x80401.
3. Read entry 3 of that table, at 0x80401000 + 4 × 3 = 0x8040100C. It contains 0x20200417. The low bits 0x17 are V, R, W, and U: a leaf. The PPN is 0x80801.
4. Check the rights against the access: load, store, or fetch, from user mode or kernel.
5. Set A, and for a store also D.
6. The physical address is 0x80801A10.

A failed check ends the walk with a **page fault**, a trap as in Chapter 12. There are three kinds, with the causes 12 for a fetch, 13 for a load, and 15 for a store. The register `stval` tells the handler which virtual address failed. It does not tell why. The reasons are: V is 0, W without R, a pointer in the last level, a missing right, the wrong mode, a large page at a crooked address (Section 31.4), or, on some processors, A = 0, or D = 0 at a store (see below). If the walk succeeds but no memory exists at the physical address, there is another trap, an *access fault*, with the causes 1, 5, and 7.

### Rights and modes

Two rules about U are less obvious.

A page with U = 0 cannot be touched from user mode. This lets the kernel keep its own pages in the address space of *every* process. After a system call, the kernel is there at once, without a change of tables.

A page with U = 1 cannot be touched from *supervisor* mode either, unless the kernel sets the bit `SUM` in its status register. And it can never be executed there. Why should the kernel be restricted? Because it has bugs. Suppose an attacker makes the kernel follow a wrong pointer. Without this rule, the pointer could lead to data or code that the attacker prepared in their own memory. So the kernel opens the door only in the few functions that copy data from and to the user. x86 calls the same two protections SMAP and SMEP. Another bit, `MXR`, lets loads read pages that have only X. A handler needs this to look at the instruction that failed.

Another rule is a habit of kernels, not of the hardware: no page is both writable and executable. An attacker who can write data into a program then cannot run it as code. A JIT compiler, which writes machine code while the program runs, must change the rights in between.

### The setting of A and D

The specification allows two ways. Either the hardware writes the bits into the table, or it causes a page fault if A is 0, or D is 0 at a store, and lets the kernel set them. The second is simpler hardware and slower. The extension Svadu lets the kernel choose. With QEMU, we found the first way switched on at the start, and with the simulator Spike the second. So a kernel must not assume one of them.

The two bits do not have the same importance. A is a hint for replacement (Section 31.6). The specification even allows the hardware to set it for an access that was only guessed and never happened. D must be exact. If a page was written and D is 0, the kernel will believe that the copy on the disk is still good, throw the page away, and lose data.

### Larger addresses

64-bit processors use the same idea with more levels. Entries have 8 bytes, so 512 fit into a page of 4 KiB, and each level takes 9 bits:

| scheme | levels | virtual address | size of the space |
|---|---|---|---|
| Sv32 | 2 | 32 bits | 4 GiB |
| Sv39 | 3 | 39 bits | 512 GiB |
| Sv48 | 4 | 48 bits | 256 TiB |
| Sv57 | 5 | 57 bits | 128 PiB |

x86-64 has the same shape with 4 levels, and 5 on newer servers. Each level costs one more read per walk. The trend to larger memories makes walks longer.

There is an alternative. An **inverted page table** has one entry per *frame*, not per page, for the whole machine. Its size depends only on the physical memory. It cannot be indexed with the page number, so one searches with a hash function. IBM's POWER processors have used a relative of it for decades. Its weakness is sharing: one frame has one entry, but two processes want it at two addresses. And neighbors in memory are not neighbors in the table, so a cache block full of entries helps less. Since POWER9 (2017), IBM's processors can use tree tables, too.

### Check yourself

1. Sv32: which entries of root and second-level table are used for 0x00C03004?
2. In the walk above, the access was a store. What does the entry contain afterward?
3. A process uses 40 MiB in one region, aligned to 4 MiB. How many pages do its tables need? And if it used 40 MiB as 10,240 pages that are 4 MiB apart?
4. A PTE contains 0x20200407. A user program loads from the page. What happens?

<details><summary>Answers</summary>

1. 0x00C03004 >> 22 = 3, and (0x00C03004 >> 12) & 1023 = 3. The offset is 4.
2. 0x20200417 with A (0x40) and D (0x80): 0x202004D7.
3. 10 tables and the root, so 11. The second case is impossible in 32 bits: only 1,024 places are 4 MiB apart. In a larger space, each page would need a table of its own, and the tables would be as large as the data.
4. 0x07 is V, R, and W, but not U. This is a page of the kernel. The load ends with a page fault, cause 13.

</details>

## 31.3 The TLB

### A cache for translations

With the tree, each load of the program would become three loads in Sv32 and five in Sv48. No one would accept that. But programs return to the same pages again and again. So the processor keeps the last translations in a small cache, the **TLB**, *translation lookaside buffer*. An entry contains the VPN as a tag, the PPN, and the rights. On a hit in the first TLB, translation takes no extra time, because it runs in parallel with the cache access (Section 27.6).

The TLB is small, because each access must search it in a fraction of a cycle. Most processors have two levels, like caches: a first one with some dozens to a few hundred entries for data and another for instructions, and a second with a thousand or more.

Its **reach** is the memory that it covers:

$$\text{reach} = \text{entries} \times \text{page size}$$

64 entries of 4 KiB reach 256 KiB. This is less than many second-level caches! So data can lie in the cache, and the processor still has to walk the table to find it.

### A measurement

Apple does not publish the size of its TLBs. But we can see them. The program touches one block of 128 bytes in each of *n* pages, in random order, each load waiting for the one before. For comparison, it touches the same number of blocks side by side, in few pages. The caches have the same work in both cases, more or less. The rest of the difference is translation.

<figure>
<img src="../figures/fig31-6.svg" width="680" alt="Time per load against the number of pages. If each block lies in its own page, the time rises from 1.1 to 2.8 nanoseconds after 160 pages, and to 17 after about 3,000. If the same number of blocks lie side by side, it stays below 7.">
<figcaption><b>Figure 31.6</b> Time per load on an Apple M3 Max with pages of 16 KiB. The scale of the pages is logarithmic. The times in this chapter vary from run to run by 10 to 30%, and around the steps of this figure much more.</figcaption>
</figure>

Up to 160 pages, there is no difference. At 192 pages, it is 2.8 ns instead of 1.1: the first TLB has about 160 entries. The next step lies between 3,072 and 4,096 pages. So the second level holds about 3,000 entries, and its reach is about 48 MiB. Beyond it, a load takes 17 ns instead of 6 or 7. The data still lies in the second cache. Most of the time is spent on finding out *where*.

These are estimates from times. A program with fewer pages can also miss, if several compete for the same set.

### The cost of a miss

The time for an access is, on average,

$$t = t_{\text{hit}} + m \times t_{\text{walk}}$$

where *m* is the share of accesses that miss in both TLBs. (An access that misses only in the first pays a little, too: about 1.7 ns in Figure 31.6.) The walk reads memory, and its reads go through the caches as well. If the entries are in L1, a walk takes some 10 cycles. If they come from main memory, it takes hundreds.

Two things make walks shorter than the number of levels suggests. The upper levels cover so much memory that a few entries are enough for them. So processors have small **page walk caches** which remember the upper steps, and most walks need only the last read. In 2010, Thomas Barr, Alan Cox, and Scott Rixner compared the designs of AMD and Intel with three others. For small programs, each of the five reduced a walk from 4 reads to about 1.1. For large ones, the form mattered. The best was one common cache that lets the walker skip levels, and that protects the entries used most. Second, eight entries of 8 bytes lie in one cache block. If a program goes through its memory in order, one read serves eight pages.

How bad can it be? In 2013, Arkaprava Basu and four colleagues measured programs with large memories on a server with 96 GiB, two Intel Xeon processors with 512 entries in the second TLB:

**Table 31.1** Share of all cycles in which the processor walked the table for data. GUPS is an artificial worst case.

| program | 4 KiB pages | 2 MiB pages | 1 GiB pages |
|---|---|---|---|
| graph500 (search in a graph) | 51.1% | 9.9% | 1.5% |
| memcached (key-value store) | 10.3% | 6.4% | 4.1% |
| MySQL (database) | 6.0% | 4.9% | 4.3% |
| NPB:CG (numerical) | 30.2% | 1.4% | 7.1% |
| GUPS (random updates) | 83.1% | 53.2% | 18.3% |

So the search in the graph spent half its time on translating addresses. Figure 31.7 shows the table as bars. The authors proposed to leave paging aside for the one huge region of such programs, and to give it a base and a limit register again, as in Section 31.1. This **direct segment** brought the loss below 0.5%. But it suits only machines with one big program and one big region. The main road became a different one: larger pages.

<figure>
<img src="../figures/fig31-7.svg" width="680" alt="Percent of all cycles spent on walks, with pages of 4 KiB, 2 MiB, and 1 GiB. graph500: 51.1, 9.9, 1.5. memcached: 10.3, 6.4, 4.1. MySQL: 6, 4.9, 4.3. NPB:CG: 30.2, 1.4, 7.1. GUPS: 83.1, 53.2, 18.3.">
<figcaption><b>Figure 31.7</b> Table 31.1 as bars: percent of all cycles spent on walking the table. Larger pages help everybody, but NPB:CG was better off with 2 MiB than with 1 GiB.</figcaption>
</figure>

### Walks in hardware and in software

Who walks the table after a miss? On RISC-V, x86, and Arm, the hardware does. In the 1980s and 1990s, MIPS and others took a trap, and the kernel filled the TLB with a few instructions. This makes the hardware simple, and the kernel can choose any form of table. But a trap empties the pipeline, and in a processor that works on hundreds of instructions at once (Chapter 36), this is a disaster. A hardware walker only lets the one load wait, while others continue. The price is that the form of the table is fixed forever in the architecture.

### Stale translations

A TLB is a cache, but unlike the data cache, it is *not* kept correct by the hardware. If the kernel changes an entry in the table, the TLB may still contain the old one. This is not a rare detail. It is one of the most dangerous kinds of bug in a kernel. Suppose that the kernel takes a frame from process A and gives it to process B. If an old entry survives, A can still write to the frame, which now contains B's passwords. Figure 31.8 shows this moment.

<figure>
<img src="../figures/fig31-8.svg" width="680" alt="The kernel has taken frame 5 from process A and given it to process B. The table of A says: nothing here. The table of B leads to frame 5. But the TLB still has the old entry of A, page 1 to frame 5, with the right to write. A store of A to page 1 hits in the TLB, so the table is not asked, and the store reaches B's data.">
<figcaption><b>Figure 31.8</b> The tables are right, and the store still goes to the wrong place, because the TLB remembers the past.</figcaption>
</figure>

So after a change, the kernel executes `sfence.vma`. It has two optional operands:

| instruction | throws out |
|---|---|
| `sfence.vma` | everything |
| `sfence.vma a0` | the leaf entry for the address in `a0`, in all spaces |
| `sfence.vma x0, a1` | the space with the number in `a1`, but not global pages |
| `sfence.vma a0, a1` | this leaf entry in this space, but not if it is global |

It must come *after* the store to the table. The instruction also makes sure that the walker sees the store. The other way around, the walker could read the old entry again in between, even without any access of the program, because processors also translate addresses which they only guess.

The two forms with an address are only for a change in a *leaf*. The page walk caches remember pointers, too. If the kernel changes or removes a pointer, for example to free a second-level table, it must use a form with `x0` in the first place. Otherwise the walker may go on reading a frame that is no longer a table.

### Many cores

Each core has its own TLB, and `sfence.vma` works only on the core that executes it. If a process has threads on eight cores, seven more TLBs may hold the old entry. On RISC-V and on most x86 processors, the kernel interrupts these cores and lets each of them throw out the entry itself. It must wait until all have answered. This is called a **TLB shootdown**. It takes thousands of cycles, and the cost grows with the number of cores. In 2017, Nadav Amit showed that Linux sent many of these interrupts to cores that had never used the page. Avoiding them removed up to 98% of the invalidations, and some programs became up to 78% faster.

Arm chose another way: one instruction sends the order to all cores, and the hardware does the rest. AMD has had such an instruction since 2020, and Linux began to use it in 2025. On our Mac, we changed the rights of a page back and forth, with `mprotect`. One call took about 0.7 µs, no matter whether zero or eight other threads of the program were running.

The best remedy is to need fewer changes. Kernels collect many pages and then throw out all entries at once.

### Check yourself

1. A TLB has 1,536 entries. What is its reach with 4 KiB pages, and with 2 MiB pages?
2. 1.4 loads and fetches per instruction, 0.5% of them miss in the TLB, and a walk takes 40 cycles during which nothing else happens. How much does the CPI grow?
3. A kernel makes a page read-only with these steps: `sfence.vma`, then the store to the PTE. What can go wrong?
4. The data cache needs no instruction like `sfence.vma` after a store. Why is it needed for the TLB?

<details><summary>Answers</summary>

1. 6 MiB and 3 GiB.
2. 1.4 × 0.005 × 40 = 0.28 cycles per instruction.
3. Between the two steps, the walker can put the old entry, still writable, into the TLB again. It stays there, and the program can go on writing to the page.
4. A store goes through the data cache, by its physical address, so the cache sees it. The TLB keeps something that was *derived* from the memory: it knows the page, but not the address of the entry from which its translation came. To compare every store with that would cost hardware, for something that happens rarely. So the designers left it to the kernel.

</details>

## 31.4 Large pages

A leaf need not be in the last level. If the entry in the root already has R or X, it maps a whole region of 4 MiB in Sv32. Such a page is called a **megapage** in RISC-V, and a *huge page* in Linux. In Sv39 and on x86-64, the sizes are 2 MiB and 1 GiB. The lower page number of the virtual address becomes a part of the offset. The frame must be aligned to its size: in Sv32, the lowest 10 bits of the PPN must be 0, or the walk ends with a page fault. Figure 31.9 compares the two sizes.

<figure>
<img src="../figures/fig31-9.svg" width="680" alt="Two translations in Sv32. An ordinary page: 10 bits select in the root, 10 bits in the second table, and after two reads, 22 bits of the physical address are known. The offset of 12 bits is copied. A page of 4 MiB: 10 bits select in the root, and after one read, 12 bits of the physical address are known. 22 bits are copied.">
<figcaption><b>Figure 31.9</b> The same address, divided for an ordinary page and for a large one. The numbers are bits. More bits are copied, and one read is saved.</figcaption>
</figure>

One entry in the TLB now reaches 1,024 times further in Sv32 (512 times with the 2 MiB of the others), and the walk is one step shorter. Table 31.1 shows what this gives. But look at NPB:CG: with 1 GiB pages, it became *worse* than with 2 MiB. The processor had 32 entries for 2 MiB pages in its first TLB, but only 4 for those of 1 GiB. The hardware must be made for the size, too.

Why not use large pages everywhere?

- **Waste.** A program that uses 10 KiB of each region pays for 2 MiB.
- **Holes return.** The kernel needs 512 free frames side by side. After some days of work, they are rare, and the kernel must move pages to make room.
- **Large steps.** Rights, copying, and the bits A and D exist only once for the whole page. One written byte makes 2 MiB dirty.

Linux can use them automatically ("transparent huge pages"). For some servers, this has gone wrong. The manual of the database Redis advises switching them off. Redis writes its data to the disk with the help of `fork` (Section 31.5). Afterward, each first write to a page copies it, and with huge pages, a few thousand writes copy almost everything.

Google went the other way and changed the memory allocator, the library behind `malloc`. In 2021, A. H. Hunter and colleagues described a version that packs objects so that whole huge pages stay in use and others become completely empty. Across Google's fleet, the share of cycles lost to TLB misses fell from 21.6% to 20.3%. In their case studies, the applications served 7.7% more requests per second on average, and needed 2.4% less memory. Two lessons are in these numbers. Even with all the knowledge of this company, a fifth of the cycles in its data centers waited for translations. And the allocator itself did not become faster. It arranged the data better, and so *everything else* became faster.

There is a middle way, too. If 16 neighboring pages lie in 16 neighboring frames, one TLB entry could cover all. RISC-V has an extension for this, Svnapot, which marks groups of 64 KiB in the table. Arm has a similar bit.

### Check yourself

1. In Sv32, the root entry 512 contains 0x200000CF. What does the virtual address 0x80123456 become?
2. A database holds 64 GiB and reads random rows. The second TLB has 1,536 entries for both sizes. What share of the data is within reach with 4 KiB, and with 2 MiB?
3. A program allocates 1,000 small regions of 100 KiB, far apart. How much memory does it take with 4 KiB pages, and with 2 MiB pages?

<details><summary>Answers</summary>

1. 0xCF has V, R, W, X, A, and D, so it is a leaf. The PPN is 0x80000, and its lowest 10 bits are 0. The physical address is 0x80123456, the same as the virtual one. Kernels like such an *identity mapping* for starting up.
2. 6 MiB of 64 GiB is about 0.009%. 3 GiB is 4.7%. In both cases, almost every read misses. But with 2 MiB, the walk is one level shorter, and the 32,768 entries for the whole database take only 256 KiB, so they stay in the cache.
3. 100 MB (25 pages each) against 2 GB, twenty times more.

</details>

## 31.5 Page faults

### A trap that is not an error

A page fault does not mean that the program is wrong. It means that the hardware asks the kernel. The kernel keeps its own list of the regions of each process: "from here to there, private memory, may be read and written" or "this file, read only". The page table is only a summary of it, made for the hardware. When a fault comes, the kernel does this:

1. Read the address from `stval` and the kind of access from `scause`.
2. Look for the region. If there is none, or the access is not allowed in it, the program *is* wrong, and gets the signal `SIGSEGV` ("segmentation fault").
3. Otherwise get a free frame, and fill it with what belongs there.
4. Write the PTE, and throw out the old translation if there can be one.
5. Return with `sret` to the *same* instruction. It runs again and succeeds.

Step 5 works only because of precise traps (Section 12.3): the instruction that failed has changed nothing. Figure 31.10 shows the whole way.

<figure>
<img src="../figures/fig31-10.svg" width="680" alt="Three lanes: program, hardware, kernel. The program stores. The hardware walks the table and finds V = 0: a trap. The kernel looks for the region. If there is none, the program gets SIGSEGV. Otherwise, it gets a frame and fills it, writes the entry, and returns with sret. The same store runs again, the walk finds V = 1, and the program goes on.">
<figcaption><b>Figure 31.10</b> A page fault, from the first store to the second. The program does not notice anything but the time.</figcaption>
</figure>

What the kernel fills in at step 3 gives us four different inventions.

### Memory on demand

A program asks for 256 MiB, with `mmap` or a large `malloc`. On our Mac, the call took 2 µs. Nothing was given but a line in the kernel's list. Then the program wrote one byte into each of the 16,384 pages. This took 685 ns per page, with one fault for each. The kernel had to find a frame and fill it with zeros, because it may still contain the data of another process. When the program wrote to all pages a second time, it took 5.7 ns per page.

So the first use of memory is over a hundred times more expensive than later ones, and a benchmark that ignores this measures the kernel. Programs that must answer quickly touch all their pages at the start.

It also means that a kernel can promise more memory than it has. Linux does. If all processes then really use what they were promised, there is no answer to give to the next fault. An allocation that failed could have been handled by the program. But a store cannot return an error. So Linux stops one of the processes, chosen by its "OOM killer" (*out of memory*).

### Files as memory

If the region belongs to a file, the kernel reads the page from the file. This is how programs start: nothing is loaded at first. The first fetch causes a fault, and so on for each page that is really used. If the page is already in memory, because another process uses the same file, only the PTE is missing. Such a fault is called **minor**. One that waits for the disk is **major**, and it is about a hundred times slower or worse.

### Copy on write

In Unix, a new process is made with `fork`: the kernel makes a copy of the whole process. To copy gigabytes would be slow, and often useless, because many children start a different program at once. So the kernel copies only the tables. Both processes use the same frames, and in both tables, W is taken away. To remember that the page is *really* writable, the kernel marks it in one of the two free bits of the PTE.

Because rights were taken away from the *parent*, too, its old translations must be thrown out on all cores. Otherwise the parent could still write, and the child would see it.

Reading works as before. At the first write, by either of them, there is a page fault. The kernel sees the mark, makes a copy of this one page, and gives W back. The kernel counts how many use each frame. If the writer is the last user, no copy is needed.

<figure>
<img src="../figures/fig31-11.svg" width="680" alt="Copy on write in three steps. After fork, parent and child point to the same frame and may only read. When the child writes, it gets a copy with the right to write. When the parent writes, it is the only user and gets the right back without a copy.">
<figcaption><b>Figure 31.11</b> Copy on write. After <code>fork</code>, both tables point to the same frames, without W. The first write copies one page. The second writer is alone and takes the old frame.</figcaption>
</figure>

On our Mac, a process with 256 MiB was forked in about 1 ms. The first write to a page then took about 2 µs. But the numbers also show that not every kernel does what we described. The child had a page fault at the first *read* of each page, too: 16,384 faults of about 0.6 µs. It seems that macOS gives the child an almost empty table and fills it on demand. Linux copies the tables of such memory, so its child can read at once.

Copying tables is much cheaper than copying pages, but not free. The tables grow with the memory. In 2021, Kaiyang Zhao, Sishuai Gong, and Pedro Fonseca measured Linux with a process of 50 GiB: `fork` took 254 ms. A server that saves its state with `fork` every few minutes stands still for a quarter of a second each time. Their remedy uses the same trick again: share the *tables* as well, and copy a piece of them at the first write. This took 0.94 ms, 270 times less. But the work is only delayed, and a fault then costs more.

In 2019, Andrew Baumann and others argued that `fork` should be given up: it was simple in the 1970s, and now it fits badly to threads, large memories, and security. For starting another program, there is `posix_spawn`, which copies nothing.

### Memory on the disk

If the frames run out, the kernel can move a page to the disk. First it sets V to 0 and throws out the old translation on all cores. From then on, nobody can change the page. Then it writes the page to the disk, if D was 1, notes the place in the PTE, and gives the frame to somebody else. Question 10 of the quiz is about this order. At the next access, the page comes back. For this, **virtual memory** got its name: the memory seems larger than it is.

The price is a matter of proportions. Say memory takes 100 ns and a fast SSD 100 µs, a thousand times more. If one access in 1,000 causes a major fault, the average is

$$100 + 0.001 \times 100{,}000 = 200 \text{ ns}$$

and the program is half as fast. For a loss of at most 10%, only one access in 10,000 may cause a fault. With a hard disk of 10 ms, it is one in a million. So this works only for pages that are almost never used.

### Check yourself

1. Which of these are bugs in the program: (a) a fault at a page of the program's code that has not been used yet; (b) a store fault at a page with the copy mark; (c) a store fault at a page of the C library's code?
2. A process with 1 GiB (4 KiB pages, entries of 8 bytes) calls `fork`. How many bytes of last-level tables are copied? And then the child writes 10 bytes, spread over 10 pages?
3. Why must the kernel fill a new frame with zeros, although C does not promise this for `malloc`?

<details><summary>Answers</summary>

1. Only (c).
2. 262,144 entries of 8 bytes: 2 MiB. The child's writes copy 10 pages, 40 KiB.
3. The frame can contain data of another process, such as a password. This is not about comfort, but about protection. `malloc` promises nothing, because it often gives back memory that the *same* process had before.

</details>

## 31.6 Page replacement

### The policies

When all frames are used and a new page is needed, one must go. A cache decides this in hardware, in one cycle, with a few candidates (Section 27.2). The kernel has much more time, since a mistake costs a disk access, and it can choose among all frames.

The best possible choice is the page whose next use lies furthest in the future (László Bélády, 1966). No kernel knows the future, but in a simulation, we can calculate it afterward and use it as a measure. **LRU** throws out the page that was not used for the longest time. **FIFO** throws out the one that came first.

LRU has a practical problem: the kernel does not *see* the accesses. The hardware makes them without telling anybody, and a trap at each access is out of the question. All that the kernel gets is one bit per page: A.

### The clock

The **clock algorithm** makes good use of this bit. Imagine all frames in a circle, with a hand that points to one of them. When a frame is needed:

1. Look at the page under the hand.
2. If its A is 1, set it to 0, and move the hand to the next. The page gets a second chance.
3. If its A is 0, it was not used since the hand was here last. Take it, and move the hand on.

Take four frames with A = 1, 1, 0, 1 and the hand at the first. The first and second page lose their bit, the third is taken, and the hand stops at the fourth. Next time, the fourth loses its bit, and then the first is taken, unless it was used in the meantime. Figure 31.12 shows both turns.

<figure>
<img src="../figures/fig31-12.svg" width="680" alt="Three clocks with four frames in a circle and a hand. At first, A is 1, 1, 0, 1, and the hand points to the first frame. For the first new page, frames 1 and 2 lose their bit, frame 3 is taken, and the hand points to frame 4. For the second one, frame 4 loses its bit, frame 1 is taken, and the hand points to frame 2.">
<figcaption><b>Figure 31.12</b> The clock with four frames. The hand stops one place behind the page that it replaced.</figcaption>
</figure>

There are always enough candidates. If all bits are 1, the hand goes around once, clears all, and takes the first. Then the clock behaves like FIFO.

We compared the policies with a program that uses 256 pages. 90% of its accesses go to 40 favorite pages:

**Table 31.2** Page faults in about 294,000 uses of a page. Uses of the same page in direct sequence are counted once.

| frames | best possible | LRU | clock | FIFO | random |
|---|---|---|---|---|---|
| 32 | 47,949 | 116,253 | 121,650 | 130,070 | 129,720 |
| 64 | 18,009 | 27,615 | 31,646 | 57,095 | 57,371 |
| 128 | 7,993 | 17,700 | 17,700 | 25,042 | 25,063 |

With 64 frames, the clock is close to LRU, and FIFO causes almost twice as many faults, because it throws out the favorites again and again. With 32 frames, the favorites do not fit, and no policy helps much. For a merge sort, which goes through its data in order, all policies except the best one gave nearly the same. A policy matters if the program has favorites, and if they fit. Figure 31.13 shows both conditions.

<figure>
<img src="../figures/fig31-13.svg" width="680" alt="Page faults in thousands against the number of frames, for the program with 40 favorite pages. 16 frames: best 111321, LRU 204496, clock 205489, FIFO 206726. 32 frames: best 47949, LRU 116253, clock 121650, FIFO 130070. 48 frames: best 23602, LRU 49157, clock 59180, FIFO 81297. 64 frames: best 18009, LRU 27615, clock 31646, FIFO 57095. 128 frames: best 7993, LRU 17700, clock 17700, FIFO 25042. 256 frames: best 256, LRU 256, clock 256, FIFO 256.">
<figcaption><b>Figure 31.13</b> The table as curves, with three more sizes. The random choice is not drawn, since it lies almost exactly on the curve of FIFO.</figcaption>
</figure>

Real kernels refine this. They prefer a **clean** page, with D = 0, because it needs no write to the disk. And they do not treat a file that is read once from start to end like the heap of a program, or a single backup would push out everything else. Linux long used two lists, one for active and one for inactive pages. A newer method in Linux sorts the pages into several *generations* by the time of their last use.

A frame can be shared, and then each table has its own entry with its own A and D. The page was used if *any* A is 1, and it is dirty if any D is 1. Before the frame is given away, V must become 0 in all of them. But a table leads from page to frame, not back. So the kernel also keeps a **reverse map**: for each frame, who uses it. This costs memory, and work at each `fork`.

More frames do not always help. With FIFO, the pages 1 2 3 4 1 2 5 1 2 3 4 5 cause 9 faults with three empty frames, but 10 with four. This is **Bélády's anomaly**. The clock can have it, too, and with this sequence it does. LRU cannot: what it keeps in *n* frames is always a part of what it would keep in *n* + 1.

There is a catch with A. The hardware sets it when it walks the table. If the kernel clears the bit but leaves the translation in the TLB, the page can be used for a long time with A = 0. Throwing out the entry each time would be correct and slow. Linux on x86 does not do it. In the worst case, a page is thrown out that was in use, and it comes back with a fault. A may be wrong, D may not.

### Thrashing

In 1968, Peter Denning described what happens if too many programs share the memory. Each has too few frames, so it faults often. While it waits for the disk, the system starts another program, which takes frames from the others, so *they* fault more often. The processor is idle, and the disk works without end. This is **thrashing**.

His remedy was a new concept. The **working set** of a process is the set of pages that it used during the last τ seconds. A process should run only if its whole working set fits into memory. If not, it is better to stop one process completely than to let all of them starve. Today, memory is cheaper than time, and a server with many page faults has simply too little memory, or too much work. But the idea is alive.

### Cold memory

If a disk is 1,000 times slower than memory, why not swap to memory? A page that is compressed to a third of its size costs a third of a frame. Reading it again takes some microseconds.

In 2019, Andrés Lagar-Cavilla and colleagues described how Google does this. A kernel thread goes through all page tables every 120 seconds, reads the bit A, and clears it. So it knows the age of each page. On average, 32% of the used memory had not been touched for 120 seconds. This is **cold** memory. The system compresses the coldest pages, and watches how many come back. The limit is 0.2% of the working set per minute. So Denning's concept is the measure in which the system thinks. The savings were 4–5% of the cost of memory, for them millions of dollars.

Note how this differs from the textbook. Nobody waits until the memory is full. The pages leave early, in the background, and the freed memory is used for more work.

### Check yourself

1. Four frames, all with A = 1, hand at frame 2 (counted from 0). Which frame is taken, and what are the bits afterward?
2. A loop goes through 101 pages, again and again. There are 100 frames. How many faults does LRU cause per round? And the best possible policy?
3. The kernel wants a frame. Frame A has a clean page, not used for 10 seconds, and frame B a dirty one, not used for 11 seconds. Which one would you take?

<details><summary>Answers</summary>

1. The hand clears 2, 3, 0, 1 and comes back to 2, which has now A = 0. Frame 2 is taken, and the hand goes to 3. The bits of all others are 0.
2. LRU always throws out exactly the page that is needed next: 101 faults per round. The best policy leaves almost all pages where they are, and has about one or two faults per round. This is the same pathology as in caches (Section 27.2).
3. A. The ages hardly differ, and taking B costs a write to the disk. But the kernel should let B be written in the background, so that it is clean next time.

</details>

## 31.7 The kernel's side

### Demands on the hardware

We can now say precisely what an operating system needs from a processor, in order to protect processes from each other:

1. two modes at least, and instructions that work only in the higher one;
2. a way into the kernel that the program cannot influence, and a way back: traps and `sret`;
3. a check of every memory access against rights that only the kernel can change.

The page tables lie in memory. What protects *them*? They are themselves in frames that no user mapping points to. The kernel must still reach them, although its own loads are translated as well, and a PTE contains a *physical* address. So kernels map the whole physical memory once more into their own part of the address space, with U = 0 and mostly with large pages. Linux calls this the *linear map*. The virtual address of a frame is then its physical address plus a constant. And `satp` can only be written in supervisor mode. If a single one of these rules has a hole, the rest is worthless.

### Switching processes

To switch from process A to process B, the kernel saves the registers of A, loads those of B, and writes the root of B's table into `satp`. The kernel itself continues without a break, since its pages are in both spaces at the same addresses.

What about the TLB? It is full of A's translations, and 0x1000 now means something else. The simple answer is to throw out everything. Then B starts with an empty TLB, and A as well when it comes back. The better answer is a number for each address space, the **ASID**. It stands in `satp`, 9 bits in Sv32 and up to 16 in the larger schemes. Each entry in the TLB remembers its ASID, and fits only if it is the same. Entries with G = 1 fit always. The kernel marks its own pages like this. So a switch costs one write to `satp`, and the translations of several processes live side by side. Figure 31.14 shows this for the two processes of Figure 31.2.

<figure>
<img src="../figures/fig31-14.svg" width="680" alt="The register satp holds ASID 2 and the root of B. Process B loads from page 1. The TLB has five entries. ASID 1, page 1, frame 5: right page, other process, does not fit. ASID 2, page 1, frame 2: fits. ASID 1, page 2, frame 9 and ASID 2, page 2, frame 4: other page. A kernel page with G = 1 would fit in every address space.">
<figcaption><b>Figure 31.14</b> A TLB with entries of two processes and the kernel, after a switch to B. Page 1 exists twice, and the ASID decides.</figcaption>
</figure>

There may be more processes than numbers. Linux then starts a new round: it throws out the whole TLB and gives out the numbers again.

### Kernel and process in one space

The kernel in the address space of every process, protected only by U = 0: this was the standard for decades. In 2018, the attack Meltdown broke it. On many processors, a program could read such pages with the help of speculative execution, although the check worked correctly in the end (Chapter 38 explains how). The kernels reacted with two tables per process. While the program runs, the table contains almost nothing of the kernel. Each trap switches to the full one. On processors with ASIDs this is bearable, but not free (Section 12.8). Newer processors have the bug repaired in hardware.

It is a good example of how a contract can be fulfilled and still broken. The architecture said "the load must not deliver the value", and it did not. It had not said "and the time of a later access must not show it".

### Four questions for each level

Caches, TLBs, and paging are the same idea at three places. The same four questions separate them:

| | cache | TLB | paging |
|---|---|---|---|
| What is copied? | blocks of 64–128 bytes | page table entries | pages of 4 KiB and more |
| Where can it be put? | one set | one set, or anywhere | any frame |
| How is it found? | tags | tags | a table for all, no search |
| What is replaced? | about LRU, in hardware | about LRU or random | clock and relatives, in software |
| What happens at a write? | usually written back later | only A and D change | written back later, always |
| Cost of a miss, in cycles | 10 to some hundreds | 10 to some hundreds | hundreds of thousands |

The last line explains the others. If a miss costs 100,000 cycles, one will do anything to avoid it: allow any place, keep a complete table, think with software, and never write directly to the disk.

### Check yourself

1. Why must `satp` hold the root *and* the ASID in one register?
2. A TLB without ASIDs has 1,024 entries. After each switch, a process needs 600 of them again, at 30 ns each. There are 1,000 switches per second. How much time is lost?
3. Could a kernel protect processes without page tables, if all programs were written in a language like Java or in WebAssembly?

<details><summary>Answers</summary>

1. If there were two registers, there would be a moment between the two writes, in which the hardware uses the table of B with the number of A. Entries fetched in this moment would be wrong, and would stay.
2. 600 × 30 ns = 18 µs per switch, so 18 ms per second, or 1.8%.
3. Yes, in principle: if the language makes it impossible to form a wrong address, the hardware need not check. Browsers and some cloud services let code of different customers run in one process this way. But then the compiler and the runtime system must be free of errors, and attacks like Spectre (Chapter 38) go around them. So the large ones usually add processes as a second wall.

</details>

## Summary

- Virtual addresses are translated page by page. The offset stays, the page number is replaced, and the rights are checked at every access.
- Page tables are trees, because address spaces are mostly empty. Sv32 has two levels, and 64-bit processors have three to five.
- The TLB makes translation free if it hits. Its reach is entries × page size, and large programs exceed it. Up to half of the time and more can then go into walks.
- The hardware does not keep the TLB correct. The kernel must throw out old entries, after the change, on all cores.
- Large pages extend the reach. They cost memory, need frames side by side, and make each copy larger.
- A page fault is a question to the kernel. Memory on demand, files, copy on write, and swapping are four answers to it.
- The clock algorithm comes close to LRU with one bit per page. D must be exact, A need not be.
- Processes switch with one write to `satp`, thanks to ASIDs.

This chapter leaves out virtual machines, which translate twice, and protection below the page tables; both are in Chapter 32. Devices that use virtual addresses are in Chapter 33. It also leaves out the question whether a process should take new frames only from itself or from all others (local and global replacement).

## Lab 31. The walk, the TLB, and copy on write

The files are in [lab-31.zip](https://leorium.com/arch/downloads/lab-31.zip). `vm.h` describes all functions. You write them in `lab.c`, and your predictions in `predict.h`. `sh run.sh` runs 33 tests.

1. **Predictions.** Answer the six questions before you write any code.
2. **The walk.** Write `walk` for Sv32, with all the checks of Section 31.2. The tests ask 1,000 random questions about broken and correct tables. The right answers in `cases.h` were not written by us: they come from the walker of the simulated machine QEMU.
3. **The TLB.** Write `translate` with 16 entries and LRU, with ASIDs, global pages, and megapages, and `sfence` in its four forms. A test checks that an old translation *stays* until `sfence` removes it. It is a feature here to be wrong in the right way.
4. **The kernel.** Write a frame allocator, `map`, `copy_space` for `fork`, and `store_fault` for copy on write.
5. **The clock.** Write `clock_pick`.
6. **To think about.** Count the reads of memory for 1,000 random loads from *n* pages, for *n* = 8, 16, 32, and 64. Then do the same with megapages. Describe the curve before you measure it.

<details><summary>Hints</summary>

- Part 2: a physical address in Sv32 has 34 bits. Where in your code do you shift a PPN to the left?
- Part 2: if there is a page fault, neither A nor D may change.
- Part 3: the first store to a page that was only read finds an entry, but still has to walk. Where does the new entry go?
- Part 3: does an entry with G have to leave with `sfence(m, va, asid)`?
- Part 4: after `fork`, the *parent* can still have writable entries in the TLB.
- Part 4: `fork` of a process that was itself forked: which pages have no W, but the mark?

</details>

## Quiz 31

Allow 45 minutes, on paper, without a computer. Questions 9 to 12 are of the kind that a graduate course asks.

1. A page table with one level, 4 KiB pages: page 0 → frame 3, page 1 → frame 6. Translate 0x0FF8 and 0x1004.
2. In Sv32, how much memory does one entry of the root cover? How much does one second-level table cover?
3. What does a valid PTE with R = W = X = 0 mean in the root, and what in the second level?
4. Which bits of a virtual address are never translated, and which hardware uses this?
5. Name two reasons for a page fault which are not errors of the program.
6. A program reads one byte from each of 1,000 pages, again and again. The TLBs have 64 and 1,536 entries. Which one misses?
7. Why does an `sfence.vma` on one core not help the others?
8. What does the clock algorithm do if all pages have A = 1?
9. Design the tables for a processor with 16 KiB pages and entries of 8 bytes. How many bits does each level translate? How many levels are needed for virtual addresses of 47 bits? Compare the length of the walk, the size of the smallest possible set of tables, and the reach of 1,000 TLB entries with a processor that has 4 KiB pages and 48 bits.
10. A kernel wants to write a page to the disk and free its frame. Its steps are: (1) read the PTE; if D is 1, write the page to the disk; (2) set V = 0 in the PTE; (3) execute `sfence.vma`; (4) give the frame away. The process has other threads, which run at the same time. Find the error, and repair it. Which further step is missing on a machine with several cores?
11. A database holds 24 GiB in memory and saves it with `fork` and a child that writes for 60 seconds. In the meantime, the parent changes 50,000 random places per second. Estimate how much memory is copied with 4 KiB pages and with 2 MiB pages. (If *k* random writes go to *N* pages, about $N(1 - e^{-k/N})$ different pages are hit.) What do you advise?
12. A program spends 30% of its cycles on page walks. Someone offers three changes: a second TLB with twice the entries, which removes 20% of the walks; 2 MiB pages, which remove 90% of them, but add 15% to the memory; and a page walk cache that makes each walk twice as fast. Calculate the speedup of each. Which questions would you ask before you decide?

<details><summary>Answers</summary>

1. 0x3FF8 and 0x6004.
2. 4 MiB in both cases: the entry leads to exactly one such table.
3. In the root, it is a pointer to the next table. In the second level, there is no next table, so it is a page fault.
4. The offset, the lowest 12 bits with 4 KiB pages. The first-level cache selects its set with them while the TLB translates the rest (Section 27.6).
5. For example: first use of new memory, a page of a file that is not loaded yet, a write after `fork`, a page that was swapped out, or A = 0 on a processor that leaves the bit to the kernel.
6. The first-level TLB misses almost always. The second holds all 1,000 and hits, unless many of the pages compete for the same set.
7. Each core has its own TLB, and the instruction works only on the core that executes it. The kernel must interrupt the others, or use a mechanism that reaches all.
8. It goes around once, clears every bit, and takes the page at which it started. In this case, it is the same as FIFO.
9. A table has 16,384 / 8 = 2,048 entries, so 11 bits per level. 47 − 14 = 33 bits, so 3 levels. The other processor has 9 bits per level and needs 4 levels for 48 − 12 = 36 bits. A walk has 3 reads instead of 4. The smallest set of tables, one per level, is 48 KiB instead of 16 KiB. 1,000 entries reach 16 MB instead of 4 MB. The price of the larger page: more waste, larger copies, and more zeros to write. (Arm processors in phones and Macs use this form.)
10. Between (1) and (3), another thread can write to the page. The write is lost, because D was already read, or the page already saved. Repair: first set V = 0 (with an atomic instruction that returns the old entry), then `sfence.vma`, and only then look at D in the old entry and write the page to the disk. A thread that wants the page in the meantime gets a page fault and waits. With several cores, all TLBs of cores that run this process must be cleared, and the kernel must wait for their answer, before D is final and the frame is safe. (Real kernels often write the page out earlier while it is still in use, and check D again at the end.)
11. *k* = 3 million. With 4 KiB pages, *N* = 6.29 million, *k*/*N* = 0.477, so 6.29 × (1 − 0.621) = 2.39 million pages, about 9 GiB. With 2 MiB pages, *N* = 12,288, and practically every page is hit: the full 24 GiB is copied. So the machine needs more than 33 GiB in the first case and 48 GiB in the second. Advice: small pages for this server, or a faster save, or a method without `fork`. But the parent then pays more TLB misses the whole day, so one should measure both.
12. With Amdahl's law: (a) walks fall to 24%: 1 / 0.94 = 1.06. (b) They fall to 3%: 1 / 0.73 = 1.37. (c) They fall to 15%: 1 / 0.85 = 1.18. Large pages win by far and need no new hardware. Questions: Is there enough memory, and is it the limit for the number of programs per machine? Does the program use `fork`? Are there free regions of 2 MiB after weeks of work? How many TLB entries does the processor have for this size? And (b) and (c) can be combined.

</details>

If you missed question 1, 2, 3, or 4, read Sections 31.1 and 31.2 again. For 6, 7, or 12, read 31.3 and 31.4. For 5 or 11, read 31.5. For 8, read 31.6, and for 9 or 10, all of these.

## Key terms

| term | 中文 | meaning |
|---|---|---|
| virtual address, physical address | 虛擬位址、實體位址 | the address in the program; the address in memory |
| page, frame | 分頁、頁框 | piece of virtual memory; piece of physical memory of the same size |
| page table, page table entry (PTE) | 分頁表、分頁表項目 | which page lies in which frame, with which rights |
| address space | 位址空間 | all virtual addresses of a process with their meaning |
| page table walk | 分頁表走訪 | reading the levels of the table, one after another |
| TLB | 轉譯後備緩衝區 | cache for translations |
| reach | 涵蓋範圍 | memory that the entries of a TLB cover |
| TLB shootdown | TLB 擊落 | throwing out entries on other cores |
| huge page, megapage | 大分頁 | page of 2 MiB or 4 MiB, a leaf above the last level |
| page fault | 分頁錯誤 | trap because a translation is missing or forbidden |
| demand paging | 需求分頁 | giving a page its frame at the first use |
| copy on write | 寫入時複製 | sharing a page until somebody writes to it |
| clock algorithm | 時鐘演算法 | replacement with one bit per page, a second chance |
| working set, thrashing | 工作集、輾轉現象 | pages used recently; constant paging instead of work |
| ASID | 位址空間識別碼 | number of an address space, in `satp` and in the TLB |

## References

1. RISC-V International, *The RISC-V Instruction Set Manual, Volume II: Privileged Architecture*, version 20250508, 2025. Chapter 12, "Supervisor-Level ISA", from p. 116: Section 12.2.1, "Supervisor Memory-Management Fence Instruction", from p. 129, and Section 12.3, "Sv32: Page-Based 32-bit Virtual-Memory Systems", from p. 133. The rules for `satp`, `sfence.vma`, Sv32, and the bits A and D. The walk is described in ten steps on one page (Section 12.3.2, p. 137). It is worth comparing with your lab code.
2. Peter J. Denning, "The Working Set Model for Program Behavior", *Communications of the ACM* 11(5), 1968, pp. 323–333. [doi:10.1145/363095.363141](https://doi.org/10.1145/363095.363141). Worth reading in full. It founded a field. Its assumption of a disk with fixed delay is old, but the questions are not.
3. Arkaprava Basu, Jayneel Gandhi, Jichuan Chang, Mark D. Hill, and Michael M. Swift, "Efficient Virtual Memory for Big Memory Servers", *ISCA 2013*, pp. 237–248. [doi:10.1145/2485922.2485943](https://doi.org/10.1145/2485922.2485943). Worth reading in full. Table 31.1 is from its Table 4. The processor is of 2012 and had 512 entries in the second TLB; newer ones have three to six times as many. So the numbers today are lower, and the memories are larger.
4. A. H. Hunter, Chris Kennelly, Paul Turner, Darryl Gove, Tipp Moseley, and Parthasarathy Ranganathan, ["Beyond malloc efficiency to fleet efficiency: a hugepage-aware memory allocator"](https://www.usenix.org/conference/osdi21/presentation/hunter), *OSDI 2021*, pp. 257–273. Worth reading in full. The numbers are Google's own, about Google's own programs.
5. Andres Lagar-Cavilla and others, "Software-Defined Far Memory in Warehouse-Scale Computers", *ASPLOS 2019*, pp. 317–330. [doi:10.1145/3297858.3304053](https://doi.org/10.1145/3297858.3304053). Worth reading in full. The numbers are Google's own, about Google's own programs.
6. Thomas W. Barr, Alan L. Cox, and Scott Rixner, "Translation Caching: Skip, Don't Walk (the Page Table)", *ISCA 2010*, pp. 48–59. [doi:10.1145/1815961.1815970](https://doi.org/10.1145/1815961.1815970).
7. Nadav Amit, ["Optimizing the TLB Shootdown Algorithm with Page Access Tracking"](https://www.usenix.org/conference/atc17/technical-sessions/presentation/amit), *USENIX ATC 2017*, pp. 27–39.
8. Kaiyang Zhao, Sishuai Gong, and Pedro Fonseca, "On-demand-fork: A Microsecond Fork for Memory-Intensive and Latency-Sensitive Applications", *EuroSys 2021*, pp. 540–555. [doi:10.1145/3447786.3456258](https://doi.org/10.1145/3447786.3456258).
9. Andrew Baumann, Jonathan Appavoo, Orran Krieger, and Timothy Roscoe, "A fork() in the road", *HotOS 2019*, pp. 14–22. [doi:10.1145/3317550.3321435](https://doi.org/10.1145/3317550.3321435).
10. Redis documentation, ["Diagnosing latency issues"](https://redis.io/docs/latest/operate/oss_and_stack/management/optimization/latency/), read in December 2026. The advice about huge pages.
