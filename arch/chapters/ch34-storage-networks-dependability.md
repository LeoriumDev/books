# Chapter 34. Storage, networks, and dependability

Everything breaks. A disk after years, a cable after months, a bit in memory after hours, and the power at the worst moment. With one computer, this is bad luck. With 10,000 computers, it is a normal Tuesday.

So a system must be built from parts that fail, and still not lose anything. This chapter first makes "reliable" a number. Then it shows how disks and flash work, how several of them protect each other, and what a program must do so that its data survive a power failure. At the end, the same questions come back for networks. In the lab, you write the core of a RAID 6, of a flash drive, and of a journal.

By the end of this chapter, you can:

- calculate how often a system fails and how long it is down, and doubt a data sheet
- explain why a full SSD writes several times as much as the program asked for
- restore two lost disks from the others, by hand and in a program
- say at which moment a write is safe, and change several blocks "all or nothing"
- calculate the time that a processor has for one packet, and name the ways to manage with it
- find the place in a system where a check belongs

You need Chapters 13, 27, 30, 31, and 33.

## 34.1 Failure in numbers

### Rates that add up

The **MTTF** (*mean time to failure*) is the average time until a part fails. Data sheets of disks often say 1,000,000 hours. This is 114 years. No disk lives that long. The number means something else: among 1,000 disks that run for 1,000 hours, about one fails.

So it is easier to think in **rates**. The rate is 1 / MTTF. A year has 8,760 hours, so in one year 8,760 / 1,000,000 = 0.88% of these disks fail. This is the **AFR**, the *annual failure rate*. For chips, one counts failures per billion hours, called **FIT**: 1,000,000 hours are 1,000 FIT.

If a system stops as soon as *one* of its parts fails, the rates add up (as long as they stay constant).

*Example:* a server has 8 disks (1,000,000 hours each), a power supply, and a fan (200,000 hours each). Per million hours: 8 · 1 + 5 + 5 = 18 failures. The MTTF is 1,000,000 / 18 = 55,600 hours, or 6.3 years. Two cheap parts cause more than half of it.

### Down for how long?

The **MTTR** is the *mean time to repair*. The share of time in which a system works is its **availability**:

$$A = \frac{\text{MTTF}}{\text{MTTF} + \text{MTTR}}$$

| availability | down per year |
|---|---|
| 99.9% ("three nines") | 8.8 hours |
| 99.99% | 53 minutes |
| 99.999% | 5.3 minutes |

There are two ways to more nines: fail less often, or repair faster. The second one is often cheaper. A program that restarts in 10 seconds rather than 10 minutes gains nearly two nines without one error less.

And with a second part that can take over, both must be down at the same time. Two power supplies with 99.9% each: 0.001 · 0.001 is one in a million. But this multiplication assumes that they fail *independently*. If both hang on the same cable, it is worth nothing. Many large failures come from such a common cause: one power line, one wrong setting, one bad update.

### What the data sheet does not say

In 2007, Bianca Schroeder and Garth Gibson published records of about 100,000 disks from large computing centers. The data sheets promised 0.58% to 0.88% per year. Replaced were typically more than 1%, commonly 2 to 4%, and up to 13% in some systems. The rate also did not stay constant: it grew with age from the start. And failures came in groups. Two disks of one cluster failed within the same hour four times as often as independent failures would.

(A limit: they counted *replaced* disks. The maker may find nothing wrong with some of them. For the customer, the work is the same.) In the same year, engineers of Google reported 1.7% to 8.6% per year, depending on age, for more than 100,000 cheaper disks of their own. Figure 34.1 puts the numbers side by side.

<figure>
<img src="../figures/fig34-1.svg" width="680" alt="Failure rates of disks in percent per year. Data sheets: 0.58 to 0.88. About 100,000 disks in large computing centers, counted by replacements: commonly 2 to 4, typically more than 1, and up to 13 in some systems. More than 100,000 disks at Google: 1.7 to 8.6, depending on age.">
<figcaption><b>Figure 34.1</b> The share of disks that fail per year, as promised and as seen. Even the best years at Google are worse than the data sheets.</figcaption>
</figure>

So calculate with rates from the field, and expect that the second failure comes soon after the first one.

### Errors that nobody notices

Three words help here. A **fault** is the cause: a broken wire, a wrong line in a program. It may sleep for years. When it is used, it produces an **error**: a wrong value inside. Only if this reaches the user, it is a **failure**. A fault can be permanent, come and go (a loose contact), or happen once. The aim is to stop the chain before its end.

A part that stops is the harmless kind. Worse is a part that gives a *wrong* answer. A charged particle flips a bit in a memory (a **soft error**: nothing is broken, only the value is wrong). A disk writes a block to the wrong place. Without a check, the wrong value travels on, into backups too.

Checks make this visible: ECC in memory (Section 30.5), CRC on cables and in files (Section 13.4). For computing itself, there is **lockstep**: two cores execute the same instructions, and a circuit compares their results in each cycle. If they differ, the system goes to a safe state. Arm sells processors that can work this way (the Cortex-R series), for cars and medical devices. With *three* units, a majority can even continue. The price is two or three times the hardware.

One strange consequence: a check can make the availability *worse*. A server without ECC runs on with a wrong bit. One with a check stops. It is down more often, and still better. Availability alone is not the goal.

### Check yourself

1. A service consists of a load balancer (it distributes requests), a web server, and a database, each with 99.9%, and needs all three. What availability does it have? How many hours is it down per year?
2. Two copies of the web server run, and one is enough. What changes?

<details><summary>Answers</summary>

1. 0.999³ = 99.70%: 26 hours.
2. The web server: 1 - 0.001² = 99.9999%. In total, 99.80%: 17.5 hours. The two others are now the problem.

</details>

## 34.2 Disks and flash

### An arm and a rotating plate

A **hard disk** stores bits as magnetic spots on a rotating plate. An arm moves the head to the right track (**seek**, about 8 ms on average). Then one waits until the right place comes by: half a rotation on average. At 7,200 rotations per minute, one rotation takes 8.3 ms, half of it 4.2 ms. Only then do the data flow, at about 250 MB/s. These times for seeks and rotations, and those for flash in this chapter, are typical values, not measurements.

*Example:* 4 KiB from a random place need 8 + 4.2 + 0.016 = 12.2 ms. That is 82 per second, or 0.34 MB/s. Reading in order is more than 700 times as fast. So whoever uses disks reads and writes large pieces in order. Disks remain in use because a terabyte on them is cheaper than on flash. Figure 34.2 shows where the time goes.

<figure>
<img src="../figures/fig34-2.svg" width="680" alt="A hard disk from above: a round plate with tracks, and an arm whose head stands on one track. Below, the time for 4 KiB from a random place, to scale: 8 milliseconds until the arm is at the track, 4.2 milliseconds until the place comes by, and 0.016 milliseconds to read.">
<figcaption><b>Figure 34.2</b> A hard disk from above, and the time for one random read, to scale. The reading itself is only a thin line at the end.</figcaption>
</figure>

### Pages, blocks, and an awkward rule

**Flash** stores a bit as electric charge in an isolated spot of a transistor. A cell with 8 different amounts of charge holds 3 bits. Nothing moves, so a random read needs only 50 to 100 microseconds. But there is an awkward rule:

- One reads and writes (*programs*) a **page**, often 16 KiB.
- A page can be programmed only when it is empty. And one can empty only a whole **block** with hundreds or thousands of pages. This **erase** takes milliseconds.
- Each erase wears out the block. After a few thousand times (with 3 bits per cell), it no longer holds its charge well.

Overwriting one page in place would mean: read the whole block, erase it, and write everything back. Nobody does this.

### The translation layer

Instead, the drive writes each new page to the next free place, and notes the new place in a table. The old page is now garbage. This program in the drive is called the **flash translation layer** (FTL). It is the same idea as a page table: addresses are only names. Figure 34.3 shows one write.

<figure>
<img src="../figures/fig34-3.svg" width="680" alt="The table of a flash drive before and after a write to address 3. Before: the addresses 0 to 3 lead to the pages 0 to 3 with the contents A, B, C, D, and the pages 4 to 7 are empty. After: address 3 leads to page 4 with the new content D2. Page 3 still holds D, but nobody points to it.">
<figcaption><b>Figure 34.3</b> Nothing is overwritten. The new content of address 3 goes to the next empty page, and one entry of the table changes.</figcaption>
</figure>

At some time, the free blocks run out. Then **garbage collection** begins. It chooses a block, copies the pages that are still valid to a new place, and erases the block.

<figure>
<img src="../figures/fig34-4.svg" width="640" alt="Garbage collection in flash. Block 1 holds eight pages: two are valid, six are old. The two valid pages are copied to block 2. Then block 1 is erased and has eight empty pages.">
<figcaption><b>Figure 34.4</b> Garbage collection. Two valid pages are copied, and then the block with six old pages is free again. The user wrote nothing in this time, but the drive did.</figcaption>
</figure>

The copies cost time and wear. If the block still has the share *v* of valid pages, then for each erased block, only 1 - *v* of it is won for new data. So for each page of the user, the drive programs

$$\text{write amplification} = \frac{1}{1 - v}$$

pages. With *v* = 3/4, this is 4.

How large *v* is depends on how full the drive is. We simulated a drive with 1,024 blocks of 256 pages that always cleans the emptiest block:

**Table 34.1** Write amplification in a simulation, single pages overwritten at random

| share of the flash that holds user data | all addresses equally often | about 90% of the writes to 10% of the addresses |
|---|---|---|
| 50% | 1.25 | 1.35 |
| 70% | 1.9 | 2.3 |
| 80% | 2.7 | 3.2 |
| 87.5% | 4.2 | 4.8 |
| 93% | 7.5 | 8.1 |

So manufacturers keep back a part of the flash that the user never sees (**over-provisioning**). Drives for servers keep more. And the operating system tells the drive which blocks belong to deleted files (the command is called TRIM). Otherwise the drive carefully copies garbage around.

The last column is a surprise. If few addresses are written often, it should be easier: their pages become old quickly. But our simple rule waits until blocks full of *cold* data have lost a few pages, and these hold much of the reserve for a long time. Better rules keep hot and cold data in separate blocks and also ask for the *age* of a block. This idea is from 1992, from a file system for hard disks that only ever wrote in order (Mendel Rosenblum and John Ousterhout's *log-structured file system*).

**Wear leveling** is the counterpart: blocks with cold data are never erased, all others wear out. So from time to time the drive moves cold data on purpose.

*Example:* a drive with 1 TB, 3,000 erases, and a write amplification of 4 can take 750 TB from the user. At 500 GB per day, that is four years.

### How does flash fail?

In 2016, Schroeder and two engineers of Google published records of six years. Fewer flash drives had to be replaced than hard disks: 4 to 10% *in four years*. But depending on the model, 20 to 63% of the drives had at least one error in this time that their own correction could not repair. So a flash drive rarely dies, but it loses single blocks more often. It needs a second copy just as much.

### Check yourself

1. A drive with 80% user data writes 100 MB/s for the user, at random. How much does the flash write?
2. A database writes its log in order and deletes old parts completely. Why is its write amplification near 1?

<details><summary>Answers</summary>

1. About 270 MB/s.
2. What was written together becomes old together. Whole blocks are garbage and can be erased without copying (if the drive hears of the deletion, and nothing else is mixed in).

</details>

## 34.3 RAID

### One disk for the parity

With 100 disks, one fails every few months. In 1988, David Patterson, Garth Gibson, and Randy Katz proposed to use many cheap disks rather than one expensive one, and to add a few with redundant data: **RAID**, a *redundant array of inexpensive disks*.

If one only distributes the blocks over several disks (**RAID 0**), it is fast, and *any* lost disk destroys everything. The simplest protection is a complete copy (**RAID 1**). Half of the space is lost. **Parity** is cheaper. Take the XOR of all data disks:

```text
disk 0   1011
disk 1   0110
disk 2   1100
parity   0001
```

If disk 1 is lost, it is the XOR of all the others: 1011 ^ 1100 ^ 0001 = 0110. In Chapter 13, a check could only say *that* something is wrong. Here we know *which* disk is missing, since it no longer answers. Therefore one redundant disk is enough for a complete repair. A place that is known to be missing is called an **erasure**.

### The small write

A program changes one block on disk 1, from 0110 to 0111. The parity must change, too. Must all other disks be read? No:

```text
new parity = old parity ^ old data ^ new data = 0001 ^ 0110 ^ 0111 = 0000
```

So two reads and two writes, *four* accesses instead of one, no matter how large the array is. (With only three disks, reading the other data block is cheaper: three.) This is the **small-write problem**. Eight disks with 82 accesses per second each manage 656 random reads per second, but only 164 random writes. If a whole row of blocks, one from each disk (a **stripe**), is written at once, no reading is needed. File systems therefore try to collect writes. Figure 34.5 shows the four accesses.

<figure>
<img src="../figures/fig34-5.svg" width="680" alt="A small write in an array with three data disks and one parity disk. Read the old data 0110 from disk 1 and the old parity 0001. Combine them with the new data 0111 by exclusive or: the new parity is 0000. Write 0111 to disk 1 and 0000 to the parity disk. The disks 0 and 2 are not touched.">
<figcaption><b>Figure 34.5</b> The small write from above: two reads, one calculation, two writes. The other data disks are not needed.</figcaption>
</figure>

If the parity were always on the same disk (**RAID 4**), this disk would take part in every write. **RAID 5** distributes it:

<figure>
<img src="../figures/fig34-6.svg" width="640" alt="RAID 5 with five disks and four stripes. Stripe 0: blocks 0, 1, 2, 3 on disks 0 to 3, parity on disk 4. Stripe 1: parity on disk 3, block 4 on disk 4, then blocks 5, 6, 7 on disks 0 to 2. Stripe 2: parity on disk 2. Stripe 3: parity on disk 1.">
<figcaption><b>Figure 34.6</b> RAID 5 with five disks. A row is called a stripe. The parity moves one disk to the left with each stripe, and the data begin behind it.</figcaption>
</figure>

### How long until data are lost?

Data are lost when a second disk fails before the first one is replaced and filled. Take *n* disks with the failure rate 1 / MTTF each, and a repair that takes MTTR on average. The first failure comes after MTTF / *n*. During the repair, the second one happens with a probability of about (*n* - 1) · MTTR / MTTF. So on average, it takes

```math
\text{MTTDL} \approx \frac{\text{MTTF}^2}{n\,(n-1)\,\text{MTTR}}
```

until data are lost. With 8 disks, 1,000,000 hours, and 24 hours for the repair, this is 744 million hours, or 85,000 years. Wonderful, and nearly worthless:

- With a rate of 4% per year, as in the field, it is 4,100 years. With 1,000 such arrays, one loses data every four years.
- The formula assumes independent failures and constant rates. Disks from one box, of the same age, in the same heat, are not independent. And the repair itself is hard work for the others.
- For the repair, *all* other disks must be read without a single error. Data sheets often allow one unreadable place per $10^{15}$ bits. Seven disks of 20 TB have $1.1 \times 10^{15}$ bits. If the data sheet were exactly true, two of three repairs would meet at least one unreadable place, and the data of this stripe would be lost. (Some controllers then give up the whole array. Good disks are much better than this limit.) This is why arrays read everything regularly in quiet hours and repair what they find: scrubbing, as in Section 30.5.
- 20 TB at 250 MB/s need 22 hours, without any other work.

### Two lost disks

**RAID 6** survives two lost disks at any place. This needs a second check that is *independent* of the first one. A second XOR would say the same again. One needs different weights:

$$P = d_0 + d_1 + d_2 + \dots$$

$$Q = d_0 + 2 d_1 + 4 d_2 + \dots$$

Two unknowns, two equations: this can always be solved, if the numbers behave. Ordinary numbers would not fit into a byte. So one calculates in a **finite field** with 256 elements. You know the idea from AES (Section 13.5): a byte is a polynomial, addition is XOR, multiplication is carry-less, with the remainder modulo a fixed polynomial of degree 8. Only the polynomial is another one: `11D` instead of `11B`. In both fields, every number except 0 has an inverse. But with `11D`, the powers 1, 2, 4, 8, … are 255 *different* numbers until they repeat, so up to 255 disks get different weights. With the polynomial of AES, they repeat after 51.

*Example:* d₀ = 5, d₁ = 3, d₂ = 6. P = 5 ^ 3 ^ 6 = 0. Q = 5 ^ 2·3 ^ 4·6 = 5 ^ 6 ^ 24 = 27. Now disks 1 and 2 are lost.

1. Remove what is known: p = P ^ 5 = 5, q = Q ^ 5 = 30. So d₁ ^ d₂ = 5, and 2·d₁ ^ 4·d₂ = 30.
2. Multiply the first one by 4 and add it: d₂ disappears, and (2 ^ 4)·d₁ = 30 ^ 4·5 = 30 ^ 20 = 10.
3. Divide: 6·d₁ = 10, so d₁ = 3. And d₂ = 5 ^ 3 = 6.

<figure>
<img src="../figures/fig34-7.svg" width="680" alt="RAID 6 with the data 5, 3, 6. P is their exclusive or: 0. For Q, they are multiplied by 1, 2, and 4 first: 5, 6, 24, together 27. If disks 1 and 2 are lost, P leaves d1 xor d2 = 5, and Q leaves 2 times d1 xor 4 times d2 = 30. Only d1 = 3 and d2 = 6 fit both.">
<figcaption><b>Figure 34.7</b> The example with P and Q. Each check disk leaves one equation for the two lost values. With equal weights, both equations would be the same.</figcaption>
</figure>

A small write now costs six accesses: read and write the data, P, and Q.

The general form is the **Reed-Solomon code**: *m* check blocks replace any *m* lost ones, and one cannot do better. Inside a flash drive, the task is different. There, no block is missing. Many single bits are wrong, and nobody knows which. For this, drives mostly use **LDPC codes**: many overlapping parities over a few thousand bytes. A calculation in several rounds finds the most probable original, and it can use how *sure* the reading of each cell was. In both cases, the code fits the kind of failure.

### What RAID is not

RAID protects against broken disks. It does not protect against a deleted file, a program with an error, fire, or theft: it stores each mistake on all disks at once. That needs a **backup**, somewhere else, which the running system cannot overwrite.

### Check yourself

1. In Figure 34.6, disk 3 is broken. What happens at a read of block 5? And of block 3?
2. Why does a RAID 6 with 4 disks exist, although two pairs of RAID 1 cost the same?

<details><summary>Answers</summary>

1. Block 5 is on disk 0: an ordinary read. Block 3 was on disk 3: read blocks 0, 1, and 2 and the parity of the stripe, and calculate it. Four reads for one.
2. RAID 6 survives *any* two lost disks. Two pairs survive two only if they belong to different pairs: 4 of 6 cases. The price is the slower small write.

</details>

## 34.4 After the power failure

### When is a write safe?

A program calls `write`, and the call returns. Where are the data? In the memory of the operating system. If the power fails now, they are gone. `fsync` asks for more. We measured what each level costs:

**Table 34.2** Adding 4 KiB to a file on an Apple M3 Max with its internal flash drive

| the program calls | median time |
|---|---|
| `write` | 4 µs |
| `write`, `fsync` | 30 µs |
| `write`, full sync | 4,100 µs |
| 32 times `write`, one full sync | 4,100 µs |

The second line is a trap. On macOS, `fsync` only hands the data to the *drive*, and the drive has a memory of its own that forgets, too. Only another call (`F_FULLFSYNC`) empties it. On Linux, `fsync` normally includes this step. Read the manual of your system before you promise something to users. Figure 34.8 shows how far each call gets.

<figure>
<img src="../figures/fig34-8.svg" width="680" alt="The way of the data: program, memory of the operating system, memory of the drive, flash cells. The call write brings them to the memory of the operating system in 4 microseconds. With fsync on macOS, they reach the memory of the drive, after 30 microseconds. Only the full sync brings them into the flash cells, after 4,100 microseconds. After a power failure, only what is in the cells is left.">
<figcaption><b>Figure 34.8</b> How far the data get with each call, on a Mac. Only the longest way ends in a place that survives a power failure.</figcaption>
</figure>

A safe write is a thousand times as expensive as an unsafe one. The last line shows the way out, as so often: collect. Databases let many customers wait a moment, and then make all their changes safe with one sync (**group commit**).

### All or nothing

Moving money from one account to another changes two blocks. If the power fails between them, the money is gone or doubled. And it is worse: without a sync, the drive may write in *any order*. RAID 5 has the same problem inside, between data and parity. It is called the **write hole**.

A **journal** solves this. It is a separate area on the disk:

1. Write all new blocks into the journal, with their places. Sync.
2. Write one single block: "The journal is valid." Sync.
3. Now write the blocks to their real places. Sync.
4. Write: "The journal is empty." Sync.

<figure>
<img src="../figures/fig34-9.svg" width="640" alt="Time line of a journal: write the journal, sync, write the block valid, sync, write the real places, sync, write the block empty, sync. A power failure before valid is safe gives all old data. After it, recovery repeats step 3 and gives all new data.">
<figcaption><b>Figure 34.9</b> A power failure at any moment leads to one of two results. The one block in step 2 decides. (While it is being written, both are possible. The caller has not been told "safe" yet.)</figcaption>
</figure>

After each start, look at the journal. If it is not valid, ignore it: the old data are untouched. If it is valid, do step 3 (again). It does no harm to do it twice, so even a power failure *during* the repair is harmless. Such an operation is called **idempotent**. The trick is that one single block decides, and a disk writes a single block completely or not at all. (This is assumed for one *sector* of the disk, 512 bytes or 4 KiB. A larger "valid" block needs a checksum.)

Each sync has its reason. Without the first one, the block "valid" might arrive before the journal. Without the second one, the real places might change before the journal is valid. Without the third one, the journal might be emptied too early. And without a fourth one after step 4, the next change might already write into the journal while the old one still counts as valid. Try each of them in the lab.

Most file systems keep a journal, but mostly only for their own structures and not for your data. Others never overwrite anything: they write a new version to a free place, and finally change one pointer (copy on write, as in Section 31.5; the file systems ZFS and Btrfs do this). For a single file, a program can do the same: write a new file, `fsync` it, and rename it over the old one. Then `fsync` the folder, too.

### Who gets it right?

In 2014, Thanumalayan Pillai and others from Wisconsin examined eleven well-known programs, among them Git, PostgreSQL, SQLite, and LevelDB. Their tool recorded all file operations and tried out which states a power failure could leave behind. It found 60 weak points. In 25 of them, the program could no longer open its data afterward, and 5 gave wrong data without any message. Many programs relied on an order that one file system keeps and another one does not. (A limit: the tool tries what a very permissive file system would be *allowed* to do. Not each weak point can happen on each real one.)

### Memory that does not forget

What if main memory itself kept its content? Then a store would be enough, without any system call. From 2019, Intel sold such modules (Optane). The same questions returned, one level deeper. A store first waits in the *cache*, and the cache writes lines back in any order. So there are instructions for it: `clwb` writes one line back and `sfence` waits, on x86. RISC-V has `cbo.clean` and `fence`, but the manual defines them for devices that do not see the caches. Whether the data then survive a power failure is up to the platform. The journal is the same as above, with a line in place of a block, and 8 bytes that are written at once.

In 2022, Intel ended the product and wrote off 559 million dollars of stock. It was slower than DRAM and more expensive than flash, and few programs were rewritten for it. The knowledge is not lost. It is needed wherever something must survive.

Intel pointed to **CXL** instead, a protocol on the wires of PCIe (Section 33.5). Behind it is ordinary DRAM, first as additional memory for one server. It forgets when the power fails. The larger idea is a box of memory that several servers share, and from which each gets as much as it needs. In 2023, Huaicheng Li and others, with Microsoft, estimated that such a pool saves 7% of the DRAM cost of a cloud, with programs 1 to 5% slower. (They simulated the additional delay on ordinary servers, since the hardware did not exist yet.)

### Check yourself

1. In the journal, somebody leaves out the first sync. Describe a power failure that destroys data.
2. A checksum of all journal blocks is stored in the "valid" block. Which sync can now be left out, and why?

<details><summary>Answers</summary>

1. The drive writes the "valid" block first. The power fails before the new blocks are in the journal. After the start, old garbage from the journal is copied to the real places.
2. The first one. If the "valid" block arrives without the others, the checksum is wrong, and the journal counts as invalid. (Ext4 can do this.)

</details>

## 34.5 Fast networks

### The time for a packet

A cable with 100 Gbit/s carries 12.5 bytes per nanosecond. The smallest Ethernet packet needs 84 bytes on the wire, including the gap. So a new one can arrive every 6.7 ns: 149 million per second. A core at 3 GHz has 20 cycles for each. One access to main memory takes 300. With large packets of 1,538 bytes, it is 123 ns.

And what does an operating system need?

**Table 34.3** A message on the same machine, through the kernel and through shared memory (Apple M3 Max). UDP is the simplest protocol of the internet: single packets, without a promise that they arrive.

| | one at a time | as a stream |
|---|---|---|
| UDP, 64 bytes | 7,200 ns | 2,200 ns |
| UDP, 1,400 bytes | 7,200 ns | 2,200 ns |
| ring, 64 bytes | 38 ns | 31 ns |

Up to 1,400 bytes, the size does not matter. The cost belongs to the *message*: two system calls, protocols, waking up. One at a time, the ring from Section 33.3 is almost 200 times as fast, because no kernel takes part. In a stream, where sender and receiver work at the same time, it is still 70 times. (It is not a network, of course. It shows how much of the time is software.) Figure 34.10 compares these times with the time between two packets.

<figure>
<img src="../figures/fig34-10.svg" width="680" alt="Times in nanoseconds on a scale where each step is ten times the one before. At 100 gigabits per second, a new smallest packet can arrive every 6.7 ns, a large one every 123 ns. One access to main memory takes 100 ns, a message through a ring in shared memory 31 ns, and a UDP message through the kernel 2,200 ns.">
<figcaption><b>Figure 34.10</b> How often a packet can come at 100 Gbit/s, and what the work costs, for messages in a stream. Each step of the scale is ten times the one before.</figcaption>
</figure>

### Six ways out

- **Fewer, larger pieces.** The program hands over 64 KB at once, and the network card cuts it into packets. At the receiver, small packets are put together again.
- **Many queues.** The card calculates a hash of the addresses and ports of each packet. This number chooses one of many rings, and each ring belongs to one core. All packets of a connection arrive at the same core, in order and without locks.
- **Ask instead of being interrupted** when much arrives (Section 33.2).
- **No copies.** Ordinarily, data are copied from the program to the kernel and from there to the card. *Zero copy* lets the card fetch them directly from the program. The program must then not touch them until the card has finished. For small messages, this bookkeeping costs more than the copy.
- **Without the kernel.** A program gets its own rings and polls (*kernel bypass*). One core is then always 100% busy, and the program must do itself what the kernel did: send lost packets again (TCP), keep out strangers, share fairly.
- **Without the other processor.** With **RDMA**, a card writes directly into the memory of another computer, or reads from it, and the processor there notices nothing. This takes a few microseconds. The memory must be registered before, and lost packets are expensive to repair, so such networks are built with special care.

Each step gives up something that the kernel did for everybody. It is worth it if the messages are small and very many: in storage systems, in trading, and between the machines that train a neural network.

### A computer on the network card

In a cloud, the network needs still more work. Each customer rents virtual machines and expects a private network, although all packets use the same cables. So for each packet, somebody must check rules (may these two machines talk?), translate addresses, count for the bill, and perhaps encrypt. The first solution is a program beside the hypervisor (Section 32.6). But then the cores that do this cannot be rented. Microsoft gave numbers in 2018: a physical core brings up to \$900 per year, and \$4,500 in the life of a server. *Example:* if the network needs 4 cores per server, a company with a million servers loses up to \$3.6 billion per year.

So the work moves to the card. A card that can be programmed is called a **SmartNIC**. If it has a complete small computer with its own cores, memory, and operating system, companies also call it a **DPU** (*data processing unit*) or IPU (*infrastructure processing unit*). There are three ways to build it:

| on the card | good | bad |
|---|---|---|
| fixed circuits | fastest, needs the least energy | new rules need a new chip, years later |
| an FPGA (Section 25.3) | nearly as fast, and can be changed | few people can program it |
| ordinary cores | any program runs | each packet costs many instructions again |

Microsoft chose the FPGA (*AccelNet*). The trick is a division of labor that you know from caches. The *first* packet of a connection goes to the software. It checks all rules, which is slow, and writes the result into a table on the card: "packets with these addresses and ports: change this field, send them there". All following packets find their entry in the table, and no core sees them. Even short connections have 7 to 10 packets, so most of them take the fast way. The average time between two virtual machines fell from 50 to 17 µs, and the slowest packet in a thousand from about 300 to 80 µs. The card needs 17 to 19 watts.

<figure>
<img src="../figures/fig34-11.svg" width="680" alt="Packets arrive at a programmable network card. The card looks into its table. The first packet of a connection finds no entry and goes up to the software on the cores, which checks all rules and writes an entry into the table. All later packets find the entry and go directly to the virtual machine.">
<figcaption><b>Figure 34.11</b> The first packet of a connection takes the slow way and leaves an entry in the table. All others take the short way.</figcaption>
</figure>

And when the FPGA itself needs an update? Then all packets take the slow way through the software for a moment, and the connections survive. The authors write that this was the hardest part to get right. *A fast path needs a slow path that can do everything.*

NVIDIA's BlueField cards combine cores with fixed circuits. A study of the BlueField-2 (2021) shows what one can expect. In most tests, its eight Arm cores were the slowest of all the computers that were compared, except for a Raspberry Pi 4. They could fill only about 60% of the 100 Gbit/s link through the kernel of Linux, while the server beside the card filled it completely. But in one test of encryption, the card was the *best* of all, because a special circuit did the work. So a DPU is not a second server. It should do what its circuits can do, or what must be *separate*.

Separation is the other reason for such cards. In Amazon's *Nitro* system, cards of its own offer the network and the disks to the server, encrypt the data, and keep the keys. The customer can then have the whole main processor. And Amazon writes that no program on it can read the keys on the cards.

### Where does the check belong?

Every cable has a CRC. Are files then safe on their way? In 1984, Jerome Saltzer, David Reed, and David Clark answered this with a story from their institute. The network there checked each packet on each *cable*. But one computer between two networks sometimes exchanged two bytes while copying in its own memory. All CRCs were right, and in the end, source files were damaged.

Their conclusion is called the **end-to-end argument**. Only the two ends can know whether the whole task succeeded. So the check *must* be there: calculate a checksum before sending, and compare it after the last write. Checks on the way are allowed, but only for speed: a packet that is repaired at once need not travel the whole way again. Figure 34.12 shows the story.

<figure>
<img src="../figures/fig34-12.svg" width="680" alt="A file goes from the sender over a cable to a computer in between and over a second cable to the receiver. On each cable, a CRC checks the bytes, and both times it is right. But the computer in between exchanges two bytes in its own memory, 3A 7F becomes 7F 3A. Only a checksum that is made at the sender and compared at the receiver covers the whole way and finds the damage.">
<figcaption><b>Figure 34.12</b> The story from 1984. Each cable was checked, but the error happened between the two checks. Only the check at the ends covers everything.</figcaption>
</figure>

It holds far beyond networks. The file system ZFS stores the checksum of a block *with the pointer* to it, not in the block. So it also notices a block that is intact but old, or belongs somewhere else. Neither the drive nor the cable can see that. ECC in memory does not see what a wrong program writes. *Ask at each check: which errors arise outside of it?*

### Beyond one machine

A whole computer can also fail, or a room. The tools are the same. Large storage systems often keep three copies on different machines. This costs 200% additional space. With a Reed-Solomon code of 10 data and 4 check blocks on 14 machines, *four* may fail, for 40%. The price: if one block is lost, ten others must be read over the network. So one often copies new, hot data and later encodes the cold ones. How a building full of computers lives with all this is the topic of Chapter 47.

### Check yourself

1. How many cores does one need for 100 Gbit/s with packets of 1,538 bytes if each packet costs 1 µs of a core?
2. A cloud moves the rules for packets onto a card. Why does it hurt if each connection consists of a single packet?
3. A backup program verifies each file with a checksum when it is *read from the source*, and again before it is *sent*. What is missing?

<details><summary>Answers</summary>

1. 1,000 / 123: a little more than 8.
2. Each packet is then the first one. All of them go to the software, and the table on the card is filled with entries that nobody uses again. (Attackers do this on purpose.)
3. The other end: read it back from the backup (not from a cache) and compare. Everything after the sending is unchecked.

</details>

## Summary

- Failure rates add up. Availability grows with fewer failures or faster repairs. Independent copies multiply, but failures are seldom independent.
- Field data show several times the failure rates of data sheets.
- Flash cannot overwrite. A table finds the newest page, and garbage collection copies. The fuller the drive, the more it writes.
- Parity restores one lost disk, and P and Q in a finite field restore any two. A small write costs four or six accesses.
- A write is safe only after a sync that reaches the drive's own memory. A journal with one deciding block makes several changes all or nothing.
- In fast networks, software costs more than the wires. With small messages, one pays per message. With large ones, the copies count.
- The decisive check belongs at the ends.

This chapter leaves out file systems as such, TCP and routing, the inner structure of flash cells, saving the state of long calculations (checkpoints), codes that repair one block with fewer reads, the control of congestion in networks, and how several machines agree on one order of changes (consensus).

## Lab 34. Data that survive

The files are in [lab-34.zip](https://leorium.com/arch/downloads/lab-34.zip). Start with `store.h`. `sh run.sh` runs 14 tests. (One passes from the start: writing directly to the right place works, as long as the power stays on.)

1. **Predictions.** Answer the five questions in `predict.h` on paper.
2. **Failure in numbers.** Write availability, "at least *k* of *n*", and the exact mean time until data are lost in `numbers.c`.
3. **RAID.** Write the places of RAID 5, the arithmetic of the field, P and Q, the small write, and the repair of any two disks in `raid.c`.
4. **A flash drive.** Write the translation layer with garbage collection in `drive.c`. The chip in the test refuses to program a page twice.
5. **All or nothing.** Write the journal in `journal.c`. The test lets the power fail at every single operation, with every possible selection of lost writes, and later also during the repair, with random selections.
6. **Without points: remove the syncs.** Leave out each `disk_flush` in turn. Which test notices it, and after which operation? Then use a checksum and need only three.

<details><summary>Hints</summary>

- `data_loss`: let T(i) be the mean time from *i* broken disks to *i* + 1. In state *i*, either the next disk fails, or a repair leads back to *i* - 1. Write down T(i) with T(i - 1), and add all of them up.
- `restore`: draw the cases first. Data disk alone; with Q; with P; two data disks; only P and Q. The inverse of *a* is *a* to the power of 254.
- `drive.c`: keep one block empty at all times, because cleaning needs a place for its copies.
- `journal.c`: what does `recover` do if the power failed directly before its last step?

</details>

## Quiz 34

Allow 75 minutes, on paper, without a computer. Questions 9 to 12 are of the kind that a graduate course asks.

1. A computing center has 20,000 disks with an MTTF of 1,000,000 hours. How many failures per week does the data sheet predict? How many are there at 4% per year?
2. A system has an MTTF of 1,000 hours and is repaired in 2 hours. Availability? What is better: twice the MTTF, or a quarter of the MTTR?
3. A disk rotates 10,000 times per minute and seeks for 4 ms on average. Time for a random read of 4 KiB at 200 MB/s?
4. The blocks chosen for cleaning have 60% valid pages. Write amplification? The drive has 2 TB and allows 1,000 erases. How much can the user write?
5. Four data blocks: 0x5A, 0x33, 0xF0, 0x0F. Parity? Block 2 (0xF0) is changed to 0xF1. New parity, without looking at the other blocks?
6. Data in the field of RAID 6: d₀ = 7, d₁ = 1, d₂ = 2. Calculate P and Q. Then disks 0 and 1 are lost. Restore them.
7. Which of these survive a power failure directly after they return, on Linux with a drive that obeys: (a) `write`; (b) `write` and `fsync`; (c) `write` to a new file, `fsync` of the file, but not of its folder?
8. A message costs 5 µs of processor time and 0.1 ns per byte. How many cores are busy with 10 Gbit/s in messages of 100 bytes? Of 64 KB?
9. **Three or two?** A service needs a majority of its copies. Each copy has an availability of 99%, independently. (a) Availability with 1, 3, and 5 copies? (b) With 2 copies? Why does nobody take 2? (c) In 0.1% of the time, a common failure stops all copies together. What is the availability with 5 copies now? What follows?
10. **A larger array.** A colleague proposes one RAID 5 with 24 disks of 20 TB instead of three with 8, "to save two disks". (a) How does the MTTDL change (formula)? (b) How many bits must be read for a repair? (c) What do you propose with the same number of disks for data, or nearly? (d) Which writes become slower with your proposal, and how can the file system help?
11. **A journal for a database.** Each customer order changes 3 blocks. A sync takes 4 ms. (a) Orders per second with the journal of Section 34.4, one after the other? (b) Which of the four syncs must the customer wait for? (c) With group commit, 200 orders arrive per 8 ms. What is the throughput, and how long does one customer wait on average? (d) The drive has a capacitor that supplies its memory with power long enough to empty it. What changes? What must one still not leave out?
12. **Flash and logs.** A database never overwrites. It writes new versions in order into large files and later merges old files. The drive has a translation layer with garbage collection. (a) Name two places in which data are copied. (b) Merging copies each byte 5 times on average, and the drive has a write amplification of 2. How much does the flash write per byte of the customer? (c) How can one of the two layers be avoided? What must the drive offer for that, and what becomes harder for the database?

<details><summary>Answers</summary>

1. 20,000 · 168 / 1,000,000 = 3.4. At 4%: 800 per year, 15 per week.
2. 1,000 / 1,002 = 99.80%. Twice the MTTF: 99.90%. A quarter of the MTTR: 99.95%. The faster repair.
3. 4 + 3 + 0.02 = 7.0 ms.
4. 1 / 0.4 = 2.5. 2 TB · 1,000 / 2.5 = 800 TB.
5. 0x5A ^ 0x33 = 0x69, ^ 0xF0 = 0x99, ^ 0x0F = 0x96. New: 0x96 ^ 0xF0 ^ 0xF1 = 0x97.
6. P = 7 ^ 1 ^ 2 = 4. Q = 7 ^ 2 ^ 8 = 13. Without d₂: p = 4 ^ 2 = 6, q = 13 ^ 8 = 5. So d₀ ^ d₁ = 6 and d₀ ^ 2·d₁ = 5. Add them: 3·d₁ = 3, d₁ = 1, d₀ = 7.
7. (a) No. (b) Yes. (c) The content yes, but perhaps not the name: the file may not be found.
8. 1.25 GB/s. 100 bytes: 12.5 million messages at 5.01 µs: 63 cores. 64 KB (65,536): 19,073 messages at 5 + 6.6 = 11.6 µs: 0.22 cores.
9. (a) 99%; 3: 0.99³ + 3 · 0.99² · 0.01 = 99.970%; 5: 99.9990%. (b) A majority of 2 is 2: 98.01%, worse than one copy. (c) About 99.9%: the common cause decides alone. More copies are useless. Remove the common cause: other power lines, other versions, updates one after the other.
10. (a) One of 24: 24 · 23 = 552. One of 8: 56, three arrays: 168. So 3.3 times shorter. (b) 23 · 20 TB · 8 = 3.7 · 10¹⁵ bits, three times as many as with 8 disks. (c) RAID 6 with 24 disks: 22 for data (one more than three RAID 5 with 21), and any two may fail. Or two RAID 6 with 12: 20. (d) Small writes: six accesses rather than four. The file system collects them into whole stripes.
11. (a) Four syncs: 16 ms, 62 orders per second. (b) The first two. After the second one, the order is safe. The rest can be done later, for many orders together. (c) A group is written in 8 ms, meanwhile the next one collects: 25,000 per second. Wait: 4 ms on average until the group closes, plus 8 = 12 ms. (d) The drive can report "safe" at once, a sync takes microseconds. But the operating system must still hand over the data in the right order: `fsync` remains necessary.
12. (a) The database when it merges, and the drive when it cleans. (b) (1 + 5) · 2 = 12: written once, copied five times, and each time doubled by the drive. (c) The drive shows its blocks: they are written only in order and erased as a whole (drives with "zones" do this). Or the database chooses files that exactly fill the drive's blocks and reports deletions. The database must then place its data itself, clean up, and level the wear or leave this to a small remaining layer.

</details>

If you missed question 1, 2, or 9, go back to Section 34.1; 3, 4, or 12: 34.2; 5, 6, or 10: 34.3; 7 or 11: 34.4; 8: 34.5.

## Key terms

| Term | 中文 | Meaning |
|---|---|---|
| MTTF, MTTR | 平均失效時間、平均修復時間 | mean time to failure, and to repair |
| availability | 可用性 | share of time in which a system works |
| soft error | 軟錯誤 | a wrong bit without a broken part |
| lockstep | 鎖步執行 | two units calculate the same and are compared |
| flash translation layer | 快閃記憶體轉換層 | finds the newest copy of each page |
| garbage collection | 垃圾回收 | copying valid pages in order to erase a block |
| write amplification | 寫入放大 | pages programmed per page written by the user |
| over-provisioning | 預留空間 | flash that the user does not see |
| parity | 同位 | the XOR of all data |
| erasure | 抹除 | a lost value whose place is known |
| journal | 日誌 | a safe list of changes, written first |
| idempotent | 冪等 | doing it twice is the same as once |
| SmartNIC, DPU | 智慧網卡、資料處理器 | a network card that can be programmed, or that holds a small computer |
| end-to-end argument | 端對端原則 | the decisive check belongs to the two ends |

## References

1. Bianca Schroeder and Garth A. Gibson, "Disk Failures in the Real World: What Does an MTTF of 1,000,000 Hours Mean to You?", *FAST 2007*, pp. 1–16. Worth reading in full.
2. J. H. Saltzer, D. P. Reed, and D. D. Clark, "End-to-End Arguments in System Design", *ACM Transactions on Computer Systems* 2(4), 1984, pp. 277–288. [doi:10.1145/357401.357402](https://doi.org/10.1145/357401.357402). Worth reading in full.
3. Thanumalayan Sankaranarayana Pillai, Vijay Chidambaram, Ramnatthan Alagappan, Samer Al-Kiswany, Andrea C. Arpaci-Dusseau, and Remzi H. Arpaci-Dusseau, "All File Systems Are Not Created Equal: On the Complexity of Crafting Crash-Consistent Applications", *OSDI 2014*, pp. 433–448. Worth reading in full.
4. David A. Patterson, Garth Gibson, and Randy H. Katz, "A Case for Redundant Arrays of Inexpensive Disks (RAID)", *SIGMOD 1988*, pp. 109–116. [doi:10.1145/50202.50214](https://doi.org/10.1145/50202.50214). Their disks had an MTTF of 30,000 hours, so 100 of them would have failed after 300 hours, in less than two weeks.
5. Eduardo Pinheiro, Wolf-Dietrich Weber, and Luiz André Barroso, "Failure Trends in a Large Disk Drive Population", *FAST 2007*, pp. 17–28.
6. Bianca Schroeder, Raghav Lagisetty, and Arif Merchant, "Flash Reliability in Production: The Expected and the Unexpected", *FAST 2016*, pp. 67–80.
7. Mendel Rosenblum and John K. Ousterhout, "The Design and Implementation of a Log-Structured File System", *ACM Transactions on Computer Systems* 10(1), 1992, pp. 26–52. [doi:10.1145/146941.146943](https://doi.org/10.1145/146941.146943).
8. Huaicheng Li, Daniel S. Berger, Lisa Hsu, Daniel Ernst, Pantea Zardoshti, Stanko Novakovic, and others, "Pond: CXL-Based Memory Pooling Systems for Cloud Platforms", *ASPLOS 2023*, pp. 574–587. [doi:10.1145/3575693.3578835](https://doi.org/10.1145/3575693.3578835).
9. Daniel Firestone, Andrew Putnam, Sambhrama Mundkur, Derek Chiou, Alireza Dabagh, Mike Andrewartha, and others, "Azure Accelerated Networking: SmartNICs in the Public Cloud", *NSDI 2018*, pp. 51–66. By the company that built it.
10. Jianshen Liu, Carlos Maltzahn, Craig Ulmer, and Matthew Leon Curry, ["Performance Characteristics of the BlueField-2 SmartNIC"](https://arxiv.org/abs/2105.06619), arXiv:2105.06619, 2021.
11. Intel Corporation, ["Intel Reports Second-Quarter 2022 Financial Results"](https://www.intc.com/news-events/press-releases/detail/1563/intel-reports-second-quarter-2022-financial-results), July 28, 2022. The company's quarterly report.
12. Amazon Web Services, [*The Security Design of the AWS Nitro System*](https://docs.aws.amazon.com/whitepapers/latest/security-design-of-aws-nitro-system/security-design-of-aws-nitro-system.html), white paper, 2024.
