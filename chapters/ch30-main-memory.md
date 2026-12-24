# Chapter 30. Main memory

A bit in the main memory is a tiny bucket with a hole. Most buckets are empty after some seconds, the worst ones after a fraction of a second. Reading it empties it at once. And yet, the most reliable servers of the world keep their data in it, and a graphics card reads trillions of such bits per second.

Until now, "the memory" was a box at the end of the line: 100 ns away, and with a limited bandwidth. This chapter opens the box. Then you can explain why the order of the requests alone can make a program 11 times as fast, why a program can change bits that it may not even read, and why every large company pays for eight additional bits per 64.

By the end of this chapter, you can:

- explain how a bit is stored, read, and refreshed, and what this costs
- calculate how long a read takes, depending on the open row, and how many banks keep the wires busy
- compare DDR, LPDDR, GDDR, and HBM
- explain how the controller maps addresses and orders requests, and whom this hurts
- build a code that repairs a wrong bit, and say what it cannot do
- explain Rowhammer, and judge the defenses against it

You need Chapters 27 and 28. A few comparisons point to later chapters. You can skip them on a first reading.

## 30.1 A bit in a capacitor

### Six transistors or one

A cache stores a bit in two inverters that hold each other (the loop of Section 19.1). With the two transistors that connect it to the outside, this makes six. It is called **SRAM**, *static* memory: as long as there is power, the bit stays.

In 1966, Robert Dennard at IBM had a simpler idea: *one* transistor and one **capacitor**. A capacitor is a place that can hold a small electric charge. Full means 1, empty means 0. The transistor is the switch in front of it. This is **DRAM**, *dynamic* memory. It needs far less area per bit, so the same money buys about a hundred times as many bits. That is why main memories are built from it.

The price is in the word *dynamic*. The charge is tiny, and it leaks away.

### A whole row at once

The cells stand in an array:

<figure>
<img src="../figures/fig30-1.svg" width="680" alt="An array of DRAM cells with three rows and four columns. Each cell is a transistor and a capacitor. The horizontal wire of the second row is switched on, and its four cells are connected to the vertical wires. Below, the row buffer with four sense amplifiers holds 1, 0, 1, 1. The column selects one of them.">
<figcaption><b>Figure 30.1</b> A small part of a DRAM. One wire opens a whole row, and the row buffer below catches all of its bits.</figcaption>
</figure>

A read has three steps:

1. **Close** (*precharge*): all vertical wires are brought to exactly half of the voltage.
2. **Open** (*activate*): the horizontal wire of *one* row switches on all transistors of this row. Each cell shares its charge with its long vertical wire. The voltage there changes by a little: up for a 1, down for a 0.
3. A **sense amplifier** at the end of each wire notices the small difference and pulls the wire fully to 1 or 0. All of them together are the **row buffer**. Now the *column* selects the bytes that somebody wanted.

In step 2, the cells lose their charge: reading destroys the bit. But the amplifiers pull the wires to the full voltage while the row is still connected, so they fill the cells again. A row must therefore stay open for a while before it may be closed. Figure 30.2 follows a cell and its wire.

<figure>
<img src="../figures/fig30-2.svg" width="680" alt="The voltage of a cell and of its wire over time, for a 1 and for a 0. Closed: the wire is at half, the cell is full or empty. Open: cell and wire meet a little above half for a 1, a little below for a 0. Amplify: both are pulled to full or to zero. Closed again: the wire returns to half, and the cell keeps its restored charge.">
<figcaption><b>Figure 30.2</b> What the voltage does during a read, for a 1 (colored) and for a 0. Between opening and amplifying, the bit exists only as a small difference on the wire.</figcaption>
</figure>

A typical row has 8 KiB over all chips of a module. For one line of 64 bytes, the memory moves 128 times as much inside. This is the key to the whole chapter: *opening a row is expensive, and reading more from an open row is cheap.*

### Refresh

After some time, a full cell can no longer be told from an empty one. So each row must be opened and closed again at least every 64 ms (32 ms if it is hot). This is called **refresh**. Nobody can use the bank during this time.

What does it cost? A chip of 16 gigabits with DDR5 needs 295 ns for one refresh command, and gets one every 3.9 µs, says Micron. That is 7.6% of all time. With each generation, there are more rows to refresh, so the share grows. The answer of DDR5: refresh only one bank in each group at a time, and use the others meanwhile.

Most of this work is useless. Jamie Liu and others wrote in 2012 that in a memory of 32 GB, only about 1,000 cells lose their charge within 256 ms. All others would be fine with a quarter of the refreshes. Their proposal puts the few weak rows into a list, and saves 75% of the refreshes. The difficulty is to *find* the weak cells: some change their behavior with the temperature, with the data next to them, or just from time to time.

The leak has another side. The bits do not disappear at the moment when the power goes off. Most of them stay for some seconds, and in the cold for minutes. In 2008, Alex Halderman and others cooled the memory of running laptops, put it into another machine, and read the keys of encrypted disks from it. Servers today can encrypt the whole memory (Section 38.7).

### Check yourself

1. Why must a DRAM cell be written again after each read?
2. A memory has 8,192 refresh commands per 64 ms. How far apart are they? What part of the time is lost if each takes 350 ns?
3. Why are caches not built from DRAM, although it is so much denser?

<details><summary>Answers</summary>

1. The cell shares its charge with the long wire, so afterward it is neither full nor empty. The sense amplifier fills it again while the row is open.
2. 64 ms / 8,192 = 7.8 µs. 350 / 7,800 = 4.5%.
3. A small capacitor changes the voltage of the wire only a little, so the amplifier needs time. And the row must be written back and refreshed. A cache must answer in about a nanosecond. (Some large outer caches have been built from it, for example by IBM.)

</details>

## 30.2 The open row

### Three cases

A chip does not have one array but many, the **banks**. Each has its own row buffer, and each can keep one row open. So a read finds one of three cases:

<figure>
<img src="../figures/fig30-3.svg" width="680" alt="Three reads on a time axis. Row open: 16 cycles CL and 4 cycles data, together 20. No row open: 16 cycles for opening first, together 36. Another row open: 16 cycles for closing first, together 52.">
<figcaption><b>Figure 30.3</b> The three cases with DDR4-2400. One cycle is 0.83 ns.</figcaption>
</figure>

**Table 30.1** The times that a memory module promises, here DDR4-2400

| name | meaning | cycles | ns |
|---|---|---|---|
| tRCD | from opening a row to the first read | 16 | 13.3 |
| CL | from the read to the first data | 16 | 13.3 |
| tRP | closing a row | 16 | 13.3 |
| tRAS | a row must stay open at least so long | 39 | 32.5 |
| burst | 64 bytes on the wires | 4 | 3.3 |

- *The row is open*: CL + burst = 20 cycles.
- *No row is open*: tRCD + CL + burst = 36 cycles.
- *Another row is open*, a **row conflict**: tRP + tRCD + CL + burst = 52 cycles.

This is what the "16-16-16" on a package means. And the famous sentence that memory hardly becomes faster is true for these numbers: a module with DDR5-5200 has 42-42-42 at a cycle of 0.385 ns. This is 16 ns each. DDR5 has more than twice the bandwidth of DDR4-2400, but the first byte does not come earlier.

(In Section 28.5, a read took 109 ns on the Mac. Only a part of it is spent in the memory chips. The rest is the way through three caches, the network of the chip, and the queue of the controller.)

### Many banks

If all reads go to different rows of *one* bank, each needs tRAS + tRP = 55 cycles. In this time, the wires could carry 14 lines. So 7% of the bandwidth is used, 1.4 of 19.2 GB per second.

The remedy: open rows in several banks at the same time.

<figure>
<img src="../figures/fig30-4.svg" width="680" alt="Four reads in four banks. Each opens its row for 16 cycles and waits 16 cycles for CL. They start 4 cycles apart, so the data of all four follow each other on the wires from cycle 32 to 48 without a gap.">
<figcaption><b>Figure 30.4</b> Four reads in four banks. Opening overlaps, only the data have to take turns.</figcaption>
</figure>

$$\text{banks} = \frac{t_{RAS} + t_{RP}}{\text{burst}}$$

Here, this is 55 / 4, so 14 banks.

If they are all busy, the banks are no longer the limit. DDR4 has 16 per chip, DDR5 32. Two more rules make life harder for the controller:

- **Four rows at a time.** Opening a row needs a strong current. So a chip may open only four rows in any window of about 21 ns (*tFAW*, for DDR4 chips with 8 data wires). Four lines in 21 ns are 12 GB per second, 63% of the wires. So with DDR4-2400, random reads cannot fill the channel, however many banks there are. A second set of chips on the same channel helps, since each chip has its own window.
- **Bank groups.** The banks are divided into groups. Two reads in the *same* group must keep a larger distance than one burst. Two reads in different groups may follow each other at once. So even for a program that reads in order, the controller has to alternate between groups to fill the wires.

We can see this on the Mac. One core with a single chain of random reads (Section 28.5) reaches 9 million per second. 12 cores with 64 independent chains each reach 954 million, each with a line of 128 bytes. That is 122 GB per second, the *same* as the 12 cores reach when they read in order! But this is the limit of the way from the cores to the memory, and the memory itself is only 30% busy. The GPU of the same chip (measured in Chapter 40) is a harder test. It reaches 5.7 billion random reads of 64 bytes, 367 GB per second, against 404 in order. So with hundreds of banks and thousands of requests, random access costs only a tenth of the bandwidth on this chip. (Apple does not publish the number of banks. We conclude that there are hundreds from the width of the memory and from the measured random reads.) The bill is paid elsewhere: a program must *have* so many independent requests (Section 28.5).

### Check yourself

1. DDR5-5200: 42 cycles each for tRCD, CL, and tRP, and 8 cycles for the burst, at 0.385 ns. How many ns for the three cases?
2. A program reads two arrays in turn, `a[i]` and `b[i]`, and both lie in different rows of the same bank. What happens? Name two ways out.
3. Why is a line of 64 bytes a good match for the row, but a program with random 8-byte reads is not?

<details><summary>Answers</summary>

1. 50 × 0.385 = 19 ns, 92 × 0.385 = 35 ns, 134 × 0.385 = 52 ns.
2. Every read closes the row of the other. The memory could collect several reads of `a` first (the controller, Section 30.4), or the arrays could be moved so that they lie in different banks. Or the program reads larger pieces of each array in turn.
3. 128 lines come from one opened row if the program goes on in order. A random read opens 8 KiB for 8 bytes: 0.1% of it is used, and 1/8 of what goes over the wires.

</details>

## 30.3 From the chip to the package

### A module

One chip has few data wires, for example 8. To fill 64 wires, 8 chips work side by side, and each gives 8 bits at the same time. They receive the same commands and form a **rank**. A server module has one or two more chips for check bits (Section 30.5). Figure 30.5 shows how a line of 64 bytes arrives.

<figure>
<img src="../figures/fig30-5.svg" width="680" alt="A grid with 8 chips as columns and 8 transfers as rows. In each transfer, every chip gives one byte, so 8 bytes at the same time. After 8 transfers, which are 4 clock cycles, all 64 bytes are there.">
<figcaption><b>Figure 30.5</b> One line of 64 bytes from a rank of 8 chips. The numbers are the bytes of the line. With DDR, there are two transfers per clock cycle.</figcaption>
</figure>

A **channel** is a set of wires with its own controller. Channels work independently. Several ranks can hang on the same channel: this gives more banks and more size, but not more bandwidth, since they share the wires.

The bandwidth is the number of channels, times their width, times the rate.

DDR4-2400 sends 2,400 million times per second (on both edges of a clock with 1,200 MHz, hence *double data rate*): 8 bytes × 2.4 = 19.2 GB per second. A server processor has 8 or 12 channels.

DDR5 divides the 64 wires of a module into two channels with 32. Why? The time between two transfers became so short that the chip has to fetch 16 transfers at once from the row buffer. 16 transfers × 8 bytes would be 128 bytes, but the line of most processors has 64. With 4 bytes, it fits again. And two channels can serve two different requests.

### Four families

**Table 30.2** The same cells, packed in four ways

| | data wires | bits per wire and second | bandwidth | where |
|---|---|---|---|---|
| DDR5-5600 | 64 per module | 5.6 billion | 45 GB/s per module | servers, PCs |
| LPDDR5-6400 | 512 around the M3 Max | 6.4 billion | 410 GB/s for the chip | phones, laptops |
| GDDR7 | 32 per chip | 32 billion | 128 GB/s per chip | graphics cards |
| HBM3 | 1,024 per stack | 6.4 billion | 819 GB/s per stack | GPUs for data centers |
| HBM4 | 2,048 per stack | 8 billion | 2,000 GB/s per stack | the next ones |

There are two ways to more bandwidth: faster wires, or more of them. *Fast* wires (GDDR) need much energy per bit, and must be short. *Many* wires do not fit on a circuit board. **HBM**, *high bandwidth memory*, puts 4 to 16 chips on top of each other, connects them with wires *through* the chips, and places the stack next to the processor on a common piece of silicon. The distance is a few millimeters, so each wire can be slow and use little energy. Figure 30.6 compares the two ways.

<figure>
<img src="../figures/fig30-6.svg" width="680" alt="Five rectangles, to scale. The width is the number of wires, the height is the speed of each wire, so the area is the bandwidth. DDR5-5600: 64 wires with 5.6 billion bits per second, 45 GB/s. GDDR7: 32 wires with 32 billion bits per second, 128 GB/s. LPDDR5-6400: 512 wires with 6.4 billion bits per second, 410 GB/s. HBM3: 1024 wires with 6.4 billion bits per second, 819 GB/s. HBM4: 2048 wires with 8 billion bits per second, 2,000 GB/s.">
<figcaption><b>Figure 30.6</b> Table 30.2 as areas, to scale. GDDR7 is narrow and fast, HBM is wide and slow.</figcaption>
</figure>

LPDDR goes a middle way. It is soldered next to the processor, with a low voltage and good sleep modes. That is why nobody can add memory to a phone or a MacBook.

All four have the same cells. So all have similar latencies: a GPU with HBM waits as long for the first byte as a PC does, or longer (Chapter 40).

There is a fifth way: memory behind the wires of PCIe, with the protocol **CXL** (Section 33.5). It is slower to reach, but it does not need a channel of the processor, and several servers can share it. The operating system then has two kinds of memory and has to decide which page belongs where. It is the same question as which pages stay in memory and which go to the disk (Section 31.6).

### Reading a data sheet

A salesperson offers "DDR5-6400 CL32" for more money than "DDR5-5600 CL28". The first number is the rate. The second one counts *cycles*, so it has to be converted: 32 / 3,200 MHz = 10 ns, and 28 / 2,800 MHz = 10 ns. So the first one has more bandwidth and the same latency. Whether this helps depends on which of the two your program is waiting for.

### Check yourself

1. A server has 12 channels with DDR5-5600. What is its bandwidth? How many HBM3 stacks have the same?
2. Two modules are put into the *same* channel. What gets better, what does not?
3. Why can an HBM wire be slower than a GDDR wire, and the stack is still faster than the chip?

<details><summary>Answers</summary>

1. 12 × 44.8 = 538 GB/s. Two thirds of one stack.
2. Twice the size and more banks, so fewer conflicts. The bandwidth of the wires stays the same. (Often, it even becomes lower, since more load on the wires permits only a lower rate.)
3. 1,024 × 6.4 against 32 × 32: 32 times as many wires, each a fifth as fast. The wires are short and packed densely, which works only inside a package.

</details>

## 30.4 The controller

Between the last cache and the chips sits the **memory controller**. It decides where each address lies, and in which order the requests are served.

### Where does an address lie?

An address has to be divided into channel, bank, row, and column. A simple division takes the bits as they come:

| bits | 33–18 | 17–14 | 13–7 | 6 | 5–0 |
|---|---|---|---|---|---|
| | row | bank | column | channel | byte in the line |

- The *channel* is low: neighboring lines go to different channels, so a loop over an array uses all of them.
- The *column* is next: a loop stays in an open row for a long time.
- The *row* is on top.

But look at two arrays that are exactly 8 MiB apart. Their addresses differ only in the row, so they always hit the same bank: a row conflict at every step. This happens often, since large arrays have sizes and distances that are powers of two. It is the same disease as the conflict misses in Section 27.5, and it has the same medicine: *mix* the bits. The bank becomes the exclusive or of the bank bits and some of the row bits. Two lines in the same row still have the same bank, but arrays at typical distances are spread. Our simple mix uses only the 4 lowest bits of the row (18 to 21). This helps for distances of 256 KiB to 2 MiB. For 8 MiB, bit 23 would have to take part, too. So real processors use more row bits. Figure 30.7 shows both, the simple division and the mix.

<figure>
<img src="../figures/fig30-7.svg" width="680" alt="The 34 bits of an address: row from bit 33 to 18, bank from 17 to 14, column from 13 to 7, channel in bit 6, byte in the line from 5 to 0. Two arrays 8 MiB apart differ from bit 23 on, so only in the row: same bank, other row. In the mixed version, the bank is the exclusive or of the bits 17 to 14 and the row bits 21 to 18. Bit 23 does not take part.">
<figcaption><b>Figure 30.7</b> The bits of an address, and how the mixed version calculates the bank. For arrays that are 8 MiB apart, this mix changes nothing.</figcaption>
</figure>

Manufacturers do not publish how they mix. One can find out: read two addresses in turn, without a cache, and measure. If it is slow, they lie in different rows of the same bank. Peter Pessl and others did this in 2016, for Intel processors and phones, with a program that needs no special rights. They also showed what else it is good for: two programs on different cores can send each other 2 million bits per second in this way. Even between two *processors* of a server, it is 1.2 million, although they share nothing but the memory. This is called a covert channel. It is a relative of the side channels in Chapter 38.

(We tried this on the Mac. The instruction that empties a line does not reach the memory chips there, so our simple program could not see the banks. The numbers below come from a model.)

### Which request is next?

The controller has a queue with some dozens of requests. The simplest rule is in order. The usual one is **first ready, first come, first served** (FR-FCFS): take the oldest request whose row is *open*. If there is none, take the oldest.

The model has one channel with 16 banks, the times of Table 30.1, a queue of 32, and 4,096 reads. It decides about whole reads, and it leaves out refresh, writes, and several smaller rules of the standard (for example the four rows and the bank groups of Section 30.2). (Since it has only one channel, there is no channel bit, and the row begins at 128 KiB instead of 256.)

<figure>
<img src="../figures/fig30-8.svg" width="680" alt="Bars for five patterns, each with simple and mixed addresses, in order and first ready. One stream always 100 percent. Three arrays 8 MiB apart: 7 percent in order, 79 with first ready. With 128 KiB more: 7 and 79 with simple addresses, 98 and 99 with mixed. Each read 128 KiB behind the last: 7 with simple, 100 with mixed addresses. Random: 37 to 38.">
<figcaption><b>Figure 30.8</b> Part of the bandwidth that is used, in the model</figcaption>
</figure>

- *One stream* needs no tricks.
- *Three arrays, 8 MiB apart*: in order, 7%. The controller that prefers open rows collects several reads for the same row: 79%, *11 times* as much. The mixed address does not help here, since the distance only changes row bits that our simple mix does not use.
- *Three arrays, 8 MiB and 128 KiB apart*: now the mixed address alone is enough.
- *Each read 128 KiB behind the last*: always a new row, so the order cannot help. The mixed address helps from 7 to 100%.
- *Random*: neither helps in our model. It takes the oldest request even if its bank is still busy, and all others wait behind it. A real controller goes on with a request for a free bank, and does much better. Question 9 of the quiz estimates how much.

Scott Rixner and others measured in 2000 what the order brings for a processor for images and sound. The programs themselves used 27 to 30% more bandwidth. Their bare memory traffic, without waiting for calculations, gained 85 to 93%.

A real controller has two more worries. *Writes*: the wires must be turned around between reading and writing, and this costs time. So it collects writes in a buffer, answers reads first, and then writes many at a time. And the *row policy*: after a read, should the row stay open? If the next read goes to the same row, yes. If not, one could have closed it already. Question 10 of the quiz calculates this.

### Fair to whom?

"First ready" is good for the total. But look at it from the side of a program. Program A reads in order, and hits its open row all the time. Program B reads one line from the same bank. A new request from A always arrives before the row is closed. So B waits, and waits.

In the model with 500 requests of A that arrive every 3 cycles, B waits for 2,071 cycles, until A is finished. Now add a rule: if the oldest request has waited more than 300 cycles, it is next. Then B waits for 371 cycles: these 300, the rest of the line at the bank, and its own row conflict. The program A hardly notices: the whole takes 2,123 cycles instead of 2,072. Figure 30.9 shows both runs.

<figure>
<img src="../figures/fig30-9.svg" width="680" alt="Two time lines of one bank, in cycles. Above, open rows always come first: program A is served without a break, and the one request of program B is finished after 2,071 cycles. Below, with a limit of 300 cycles: B is finished after 371 cycles, and A continues. The whole takes 2,123 cycles instead of 2,072.">
<figcaption><b>Figure 30.9</b> The work of one bank in the model, to scale. A small limit on the patience saves B, and costs A almost nothing.</figcaption>
</figure>

Onur Mutlu and Thomas Moscibroda simulated 8 programs on 8 cores with this controller in 2007. The program with the best order waited 1.09 times as long for the memory as when it was alone. Another one waited 11.35 times as long. So your program can become much slower without any change, because somebody else on the same server reads in order. Their controller estimates how much each program is slowed down, and helps the one that suffers most. The ratio between the largest and the smallest slowdown fell from 5.3 to 1.4 on average for 4 cores.

Many proposals followed: serve the requests in *batches*, so that nobody is overtaken forever; prefer programs that ask rarely, since each of their requests counts more. Cloud providers use another means, too: a limit on the bandwidth for each program.

### Check yourself

1. With the simple division, how large is the piece of memory that lies in one row of one bank? How many bytes of *consecutive* addresses are there until the bank changes?
2. Why is it bad to use the bits of the *column* for the exclusive or that selects the bank?
3. A colleague measures a service at night: 8 ms. During the day, other programs run on the same machine, and it needs 13 ms, although it has its cores for itself. What do you check?

<details><summary>Answers</summary>

1. 128 lines × 64 bytes = 8 KiB. But the addresses alternate between two channels, so the bank changes after 16 KiB.
2. Then neighboring lines lie in different banks. A loop in order opens several rows instead of one, and uses each for fewer lines. With one or two low bits, the price is small, and real processors do it on purpose: neighboring lines then lie in different bank groups. With all column bits, each opened row would serve only a few lines.
3. The shared things: the memory bandwidth of the machine (hardware counters, Section 16.2), and the shared cache. If the bandwidth is near the limit, find who uses it, and limit or move it.

</details>

## 30.5 Wrong bits

### How often?

Bits change. A particle from space hits a cell, a cell is weak, a contact ages. Bianca Schroeder and others looked at Google's servers for two and a half years (2009):

- More than 8% of the modules had at least one repaired error per year, and about a third of all machines.
- The average machine had over 22,000 errors per year. But among those with errors, the *median* was between 25 and 611. So most errors come from a few bad modules that repeat the same mistake.
- The temperature mattered little, the age much.

So for a large company, this is not a rare accident but daily work. Without protection, the wrong bit lands in a database, or in a pointer.

### A code that points at the error

One parity bit (Section 1.8) notices one wrong bit, but does not say which. Richard Hamming found in 1950 how several of them can point at the place. Number the places from 1. The places 1, 2, 4, 8, … hold check bits, all others data.

Now the trick: *take the numbers of all places with a 1, and combine them with exclusive or. The check bits are chosen so that the result is 0.*

An example with 4 bits of data, 1 0 1 1, at the places 3, 5, 6, and 7:

1. The ones are at 3, 6, and 7. 3 ^ 6 ^ 7 = 011 ^ 110 ^ 111 = 010.
2. So the check bit at place 2 must be 1, and those at 1 and 4 must be 0. Now the ones are at 2, 3, 6, 7, and the result is 0.
3. The bit at place 6 changes. The ones are now at 2, 3, and 7: 010 ^ 011 ^ 111 = 110 = 6. *The result is the place of the error.*

Why does it work? If a bit changes, its number is added to an exclusive or that was 0. So its number is what remains. With 7 check bits, the numbers go up to 127, enough for 64 bits of data in 71 places. Figure 30.10 shows the example once more, bit by bit: the exclusive or of the numbers is the same as counting the ones in three groups.

<figure>
<img src="../figures/fig30-10.svg" width="680" alt="Seven places. Written: 0 1 1 0 0 1 1. Read: 0 1 1 0 0 0 1, place 6 is wrong. Three groups are counted. Places 4 to 7 contain one 1: odd, so 1. Places 2, 3, 6, 7 contain three: odd, so 1. Places 1, 3, 5, 7 contain two: even, so 0. Together 110, which is 6, the place of the error.">
<figcaption><b>Figure 30.10</b> The example with place 6 changed. Each group gives one bit, and the three bits together are the number of the wrong place.</figcaption>
</figure>

What if *two* bits change? Then the result is some third number, and we would "repair" a healthy bit. So there is one more bit, the parity of everything. One error changes it, two do not:

**Table 30.3** What the reader of 72 bits concludes

| result | total parity | conclusion |
|---|---|---|
| 0 | right | no error |
| anything | wrong | one error, at this place (0: the parity bit itself) |
| not 0 | right | two errors: stop, do not repair |

This is called **SECDED**, *single error correction, double error detection*. 8 bits for 64, or 12.5%: that is why server modules have 72 wires, and 9 chips instead of 8. (DDR5 has 8 check bits for each of its two halves with 32.) If two bits are wrong, the machine normally stops the program or itself. That is unpleasant, but better than calculating on with wrong data.

DDR5 chips have another code *inside*: 8 bits for 128. It repairs single errors before they leave the chip, since the cells have become so small. It does not replace the outer one: it does not see errors on the wires, and it does not tell the controller that a read was repaired. It only offers a count after a check of the whole chip.

### A whole chip

A chip can fail as a whole. If it delivers 8 of the 72 bits, SECDED is helpless. The idea against it is called **chipkill**: spread the bits so that each chip gives only *one* bit to each code word. With chips that have 4 data wires, one uses four code words side by side. If a chip dies, each word has one wrong bit, and all are repaired. Newer codes calculate with groups of bits instead of single ones, and reach the same with fewer chips. This is why servers use chips with 4 wires, although one needs twice as many. In the study at Google, machines with stronger codes had 4 to 10 times fewer errors that could not be repaired.

What do large operators do in addition? The controller reads the whole memory in the background and repairs it (**scrubbing**), so that a second error does not find a first one. The kernel no longer uses pages with repeated errors. And a module with many repaired errors is replaced before it gets worse: a repaired error makes one that cannot be repaired in the near future much more likely.

### Check yourself

1. Seven places as in the example. You read ones at the places 1, 4, 5, and 6. Is there an error? What were the data?
2. How many check bits does Hamming's code need for 128 bits of data (without the total parity)?
3. Why is scrubbing useful, although each error is repaired when it is read?

<details><summary>Answers</summary>

1. 1 ^ 4 ^ 5 ^ 6 = 6: place 6 is wrong. So the ones are at 1, 4, 5: data 0 1 0 0.
2. *r* bits can name 2ʳ - 1 places, and 128 + *r* are needed: *r* = 8 (255 ≥ 136). With 7, only 127 places. The larger the word, the cheaper the code: 6% instead of 11%.
3. Some data are not read for months. In this time, a second bit of the same word may change, and then it is too late.

</details>

## 30.6 Neighbors that disturb each other

### Rowhammer

The cells have moved so close together that opening a row pulls a little charge out of the *neighboring* rows. Once does no harm. But between two refreshes there are 64 ms, enough to open and close a row more than a million times.

<figure>
<img src="../figures/fig30-11.svg" width="680" alt="Five rows of a bank. The rows A and B are opened again and again. The row between them, the victim, loses charge from both sides, and one of its bits changes from 1 to 0. The outer rows are disturbed a little.">
<figcaption><b>Figure 30.11</b> Two rows are opened in turn. The one between them loses its charge before its next refresh.</figcaption>
</figure>

Yoongu Kim and others tested 129 modules in 2014. In 110 of them, bits changed in rows that *nobody had written*, among them all modules from 2012 and 2013. 139,000 openings were enough. The program is five lines long: read A, read B (another row of the same bank, so that A is closed), push both out of the cache, repeat.

This breaks a promise on which everything in this book is built: that a store changes only its own address. The usual protection does not help, since the program never touches foreign addresses. In 2015, Mark Seaborn and Thomas Dullien at Google made an attack of it. The kernel keeps lists of which program may use which piece of memory, the *page tables* (Chapter 31), and these lists lie in the memory, too. They filled the memory with page tables, and hammered until a bit in one of them changed. With luck, the page number in this entry now points to another page table of their own. From then on, they could write their own page tables, and with this all of the memory. Later, others did it from JavaScript in a browser, and between two virtual machines in a cloud.

### Defenses

- **Refresh more often.** Twice as often halves the number of openings. It costs time and energy (Section 30.1), and it was soon not enough.
- **Error correction.** It repairs one bit per word. Hammering also produces words with several wrong bits.
- **Count in the chip, and refresh the neighbors** of the rows that are opened most. DDR4 chips have done this secretly since about 2014, and it was advertised as the solution. But a chip had room for only a few counters. Pietro Frigo and others hammered *many* rows in turn in 2020, so that the counters overflowed. They found wrong bits in 13 of 42 modules. In the newer chips, 45,000 openings were enough.
- **Chance.** At each closing, with a small probability of 1 in 1,000 for example, also refresh a neighbor. No counters, no memory. Whoever hammers a hundred thousand times will be hit by chance many times. Question 11 calculates how safe this is. In Kim's simulation, it cost 0.2% of the speed.
- **One counter per row**, stored in the row itself. The DDR5 standard has described this since 2024. If a counter becomes too large, the chip demands a pause. The price: each closing takes longer, since the counter is written then, and an attacker can demand pauses on purpose to slow down everybody else.

In 2023, a relative was found: **RowPress**. If a row is kept *open* for a long time, the neighbors lose their charge, too, with 10 to 100 times fewer openings. A controller that leaves rows open as long as possible, for the speed, makes it worse.

What can we learn from it? Memory became denser because each generation used up a little of the safety margin. The hardware was tested with ordinary programs, not with one that looks for the worst case. And a secret defense was worse than a public one: nobody could check it. These are the same lessons as in Chapter 38.

### Check yourself

1. Opening and closing takes 46 ns. How often can a program open rows of one bank within 64 ms? How does this compare with 139,000?
2. Why does the attack need to push its lines out of the cache? Why does it need *two* rows?
3. Is a server with SECDED safe from Rowhammer?

<details><summary>Answers</summary>

1. 64 ms / 46 ns = 1.4 million, 10 times as often. In turn on two rows, still 5 times per row.
2. Otherwise, the reads end in the cache, and the memory sees nothing. And if one reads the same row again and again, it just stays open: no opening, no closing.
3. Safer, but not safe. One wrong bit per word is repaired, two stop the machine (also an attack: the service is down), and three or more can look like one error or none.

</details>

## 30.7 Computing where the data are

A copy of 4 KiB moves 64 lines to the processor and back again. This costs far more energy than anything that is calculated with them. Can the memory do more itself?

- **Inside the array.** Open row X: its bits are in the row buffer. Now open row Y *without* closing first: the amplifiers write the bits into Y. That is a copy of 8 KiB in two steps. Vivek Seshadri and others proposed this in 2013 (*RowClone*), and calculated 11.6 times less time and 74 times less energy for a page of 4 KiB. If three rows are opened at once, each wire takes the value of the *majority*. The majority of A, B, and 0 is 1 only if both A and B are 1: that is AND. The majority of A, B, and 1 is OR. This happens for thousands of bits at a time. (The result overwrites all three rows, so one works on copies.) Figure 30.12 shows this for eight wires. In 2019, Fei Gao and others showed that it even works in ordinary chips that were never built for it, if the commands come too early on purpose.
- **Next to the array.** Put small processors into the memory chips. The company UPMEM sold such modules: a system with 2,556 small cores, each with its own 64 MB.

<figure>
<img src="../figures/fig30-12.svg" width="680" alt="Three rows are opened at once, and each wire takes the value of the majority. A is 10110010, B is 11010110. With a third row of zeros, the result is 1 only where both are 1: AND. With a third row of ones, it is 1 where at least one is 1: OR.">
<figcaption><b>Figure 30.12</b> Calculating with a row buffer. Whether it is AND or OR depends only on the bits in the third row.</figcaption>
</figure>

Why is this not in every computer? Copying works only inside the same small part of a bank. The bits of one number lie in *many* chips, so an addition would have to be organized differently. The caches must be emptied first. Data from different places cannot be combined. The refresh, the check bits, and the mixed addresses all stand in the way. And who writes the programs? So it pays for simple work on huge amounts of data: copying and clearing pages, searching in bitmaps, multiplying large matrices. What is built today is a compromise: the arithmetic stays outside, but as close to the memory as possible (HBM, and the chips of Chapter 46).

### Check yourself

1. Why does RowClone copy only whole rows, and only within a part of a bank?
2. `fork` with copy on write (Section 31.5): which part would become faster?

<details><summary>Answers</summary>

1. The amplifiers belong to a group of rows. They write all of their bits at once, and only the rows on the same wires see them.
2. The copy of a page after the first write, and clearing new pages. But source and destination would have to lie in the same part of the same bank. The kernel would have to consider this when it selects a free page.

</details>

## Summary

- A bit is a charge on a capacitor. Reading destroys it, and it leaks away, so rows are written back and refreshed.
- A bank keeps one row open. DDR4-2400: 20 cycles if the row is open, 36 if none is, 52 if it is another one.
- Latency in ns has hardly changed for decades. Bandwidth comes from more wires, faster wires, and more banks.
- The controller mixes address bits and prefers open rows. This can make a program 11 times as fast, and let another one starve.
- Hamming's code gives the place of a wrong bit. One more parity bit distinguishes one error from two.
- Opening a row often enough changes bits in its neighbors, without any rights.

This chapter leaves out how the wires are driven and trained, HBM as a very large cache in front of other memory (even its tags are too large for SRAM, so they lie in the HBM, too), the power modes in detail, flash memory (Chapter 34), and memories that keep their data without power, such as phase-change memory.

## Lab 30. A memory controller

The files are in [lab-30.zip](https://leorium.com/arch/downloads/lab-30.zip). Start with `dram.h`. `sh run.sh` runs 17 tests.

1. **Predictions.** Answer the six questions in `predict.h` on paper. One of them is a trap.
2. **From an address to a place.** Write `simple` and `mixed` in `map.c`.
3. **A bank.** Write `serve` in `bank.c`: when do the data arrive? Draw each case like Figure 30.3 first.
4. **The next request.** Write `choose` in `choose.c`: first ready, but with limited patience. `memory.c` runs whole lists of requests through your functions.
5. **Wrong bits.** Write `encode` and `decode` in `ecc.c`. The tests try all 72 single errors and all 2,556 pairs, for five values.
6. **Without points.** The model of Section 30.4 is `extra/dram.py`. Change it: what does a queue of 8 or 128 instead of 32 bring? What do you get if a row is always closed after the read? For which pattern is that better?

<details><summary>Hints</summary>

- `serve`: calculate one time `at` step by step: earliest start, closing, opening, wires. Take the later of two times whenever two conditions must hold.
- The wires are busy from the first to the last piece of data, not from the read on. So the read may start CL cycles before they become free.
- `choose`: check the patience of request 0 first.
- `ecc.c`: one function that returns the exclusive or of the numbers of all places with a 1 is enough for both directions.

</details>

## Quiz 30

Allow 60 minutes, on paper, without a computer. Questions 9 to 12 are of the kind that a graduate course asks.

1. What happens to the bits of a row while it is opened, and what do the sense amplifiers do?
2. tRCD = CL = tRP = 14 ns, the burst takes 3 ns. Give the time of a read for the three cases.
3. Why does a second module in the same channel not double the bandwidth? When does the program still become faster?
4. HBM3 has slower wires than GDDR7. Why is it chosen for the GPUs in data centers?
5. Two arrays are 1 MiB apart, and the loop reads both in turn. With the simple division of Section 30.4: do they lie in the same bank? In the same row?
6. Hamming's code with 7 places. Encode the data 0 1 1 1 (places 3, 5, 6, 7). Then place 5 changes: show how it is found.
7. "DDR5-6400 has twice the rate of DDR4-3200, so our service, which follows pointers in a large tree, will be twice as fast." Your answer?
8. Name two reasons why more refreshing is not a good defense against Rowhammer.
9. **Random reads.** A bank needs 46 ns per random read of 64 bytes, and a channel can move 19.2 GB per second. (a) How much bandwidth does one bank give? How many banks fill the channel? (b) At one moment, *n* requests are waiting, each for a random one of 16 banks. On average, 16 × (1 − (15/16)ⁿ) different banks have work. (Ignore the rule of four rows.) Calculate this for *n* = 4, 16, and 64, and the bandwidth. (c) What does this say about the queue of a controller, and about a CPU core that has 10 to 20 misses under way? (d) A GPU has 400 GB per second with the same banks. How many must be busy? What does this mean for the program?
10. **Open or closed?** Policy O leaves the row open after each read. Policy C closes it at once. Use the times of Table 30.1. (a) A share *h* of the reads goes to the row that was last open in its bank. What is the average time of a read with O, and with C? (Assume that there is always enough time to close.) (b) For which *h* are they equal? (c) A server runs 64 programs at the same time. How does *h* change, and which policy fits? (d) Think of a rule that is better than both.
11. **Chance as a defense.** Whenever a row is closed, the controller refreshes one of the two neighbors with the probability *p* = 1/1,000, each neighbor with 1/2,000. A victim fails if its neighbor is opened 100,000 times without such a refresh. (a) How probable is it that an attack of 100,000 openings succeeds? (Use (1 − *x*)ⁿ ≈ e⁻ⁿˣ.) (b) The attacker repeats this every 64 ms for a year. (c) New chips fail after 10,000 openings. What is (a) now? Which *p* is as safe as before, and how many additional refreshes does it cost? (d) Why does this work without knowing anything about the attacker? What must the controller know, though?
12. **Errors in a fleet.** A company has 10,000 servers with 16 modules each. As at Google, 8% of the modules have at least one error per year. (a) How many modules is this per day? (b) A manager wants to buy memory without check bits for the next 10,000 servers and save 12.5% of its price. The servers run a cache for pictures, and a database. What do you answer? (c) A module reports 5,000 repaired errors, all at the same address. Another one reports 3, at different addresses. What do you do with each? (d) After an update, repaired errors appear on 200 servers in the same week, always while the same customer's program is running. What do you suspect, and what do you do?

<details><summary>Answers</summary>

1. The cells share their charge with the wires, so they lose it. The amplifiers recognize the small difference, pull the wires to the full voltage, and so fill the cells again. The row stays readable in them until it is closed.
2. Open: 17 ns. None open: 31 ns. Another one: 45 ns.
3. Both use the same wires. It helps if the program suffers from conflicts (more banks), or if it did not have enough memory and used the disk.
4. It has 32 times as many. So a stack is over 6 times as fast as a chip, needs less energy per bit, and lies next to the processor. The price is the common package.
5. 1 MiB = 2²⁰, so bits 18 to 33, the row, are different and the bank (14 to 17) is the same. Same bank, other row: a conflict at every step.
6. Ones at 5, 6, 7: 101 ^ 110 ^ 111 = 100. So place 4 is 1, places 1 and 2 are 0. After the change, the ones are at 4, 6, 7: 100 ^ 110 ^ 111 = 101 = 5.
7. No. Each step waits for the one before, so the *latency* counts, and it is nearly the same in ns. The bandwidth is hardly used. Better: fewer steps (wide nodes, Section 28.4), or several searches at the same time (Section 28.5).
8. It costs bandwidth and energy for everybody, all the time. And newer chips need so few openings that one would have to refresh many times as often.
9. (a) 64 / 46 ns = 1.39 GB/s. 13.8, so 14 banks. (b) *n* = 4: 3.64 banks, 5.1 GB/s. 16: 10.3 banks, 14.3 GB/s. 64: 15.7 banks, 21.9, so the wires are the limit: 19.2 GB/s. (c) The queue must hold several times as many requests as there are banks, so that all of them have work. One core with 10 to 20 misses reaches 55 to 84% of a channel at most, so random access needs several cores or threads. (d) 400 / 1.39 = 288 banks at the same time, and because of the chance in (b), many more requests. Only a program with thousands of independent threads has them.
10. (a) O: 20*h* + 52(1 − *h*) = 52 − 32*h*. C: always 36. (b) *h* = 0.5. (c) Each program has its own rows, and they disturb each other in the banks. *h* falls, so C is better. Servers often use it, or something in between. (d) For example: close the row if no request for it is in the queue. Or learn for each bank whether the last decision was right, with a 2-bit counter as for branches (Section 35.2). Or close it after some time without a request.
11. (a) e⁻⁵⁰ = 2 × 10⁻²². (b) A year has 4.9 × 10⁸ such periods: 10⁻¹³. A broken disk is far more probable. (c) e⁻⁵ = 0.7% per 64 ms: it succeeds within seconds. With *p* = 1/100, it is e⁻⁵⁰ again, and one more opening per 100, so 1%. (d) Each opening carries its own risk for the attacker, whatever the order of the rows is. There is no counter that one can overflow. But the controller must know which rows are really neighbors in the chip, and the manufacturers number them differently inside. (Therefore, it is better if the chip does it itself.)
12. (a) 160,000 × 0.08 = 12,800 per year, 35 per day. (b) For the cache of pictures, a wrong pixel is harmless, but the programs and the kernel are in the same memory. A wrong pointer or a wrong length can destroy or publish anything. And without check bits, one does not even *notice* the errors, so one searches for bugs that do not exist. For the database, it is out of the question. (c) The first one: a broken place. Take the page out of use, and exchange the module soon. The second one: probably chance. Watch it. (d) Chance does not follow a customer: suspect Rowhammer, on purpose or not. Isolate the program on machines of its own, save its access pattern, look for errors in memory that belongs to others, and ask the manufacturer for updates with more refreshes. The security team belongs to this, not only the hardware team.

</details>

If you missed question 1, 8, or 11, go back to Sections 30.1 and 30.6; 2 or 9: 30.2; 3, 4, or 7: 30.3; 5 or 10: 30.4; 6 or 12: 30.5.

## Key terms

| Term | 中文 | Meaning |
|---|---|---|
| DRAM, SRAM | 動態、靜態隨機存取記憶體 | bits in capacitors; bits in loops of inverters |
| sense amplifier | 感測放大器 | recognizes and restores the small signal of a cell |
| row buffer | 列緩衝區 | the amplifiers of a bank, which hold the open row |
| activate, precharge | 開啟列、預充電 | open a row; close it and prepare the wires |
| refresh | 更新（刷新） | read and rewrite a row before its charge has leaked away |
| bank | 記憶體庫 | an array with its own row buffer |
| rank, channel | 記憶體列組、通道 | chips that work together; wires with their own controller |
| row conflict | 列衝突 | another row of the bank is open |
| HBM | 高頻寬記憶體 | stacked chips next to the processor |
| FR-FCFS | 就緒優先排程 | requests to open rows first, then by age |
| SECDED | 單錯更正、雙錯偵測 | repairs one wrong bit and notices two |
| chipkill | 晶片失效更正 | a code that survives the loss of a chip |
| scrubbing | 記憶體巡檢 | reading and repairing in the background |
| Rowhammer | 列錘擊 | changing bits in a neighboring row by opening rows again and again |

## References

1. Bruce Jacob, Spencer W. Ng, and David T. Wang, *Memory Systems: Cache, DRAM, Disk*, Morgan Kaufmann, 2008. Chapter 7, "Overview of DRAMs", pp. 315–352; Chapter 13, "DRAM Memory Controller", pp. 497–518.
2. Yoongu Kim and others, "Flipping Bits in Memory Without Accessing Them: An Experimental Study of DRAM Disturbance Errors", *ISCA 2014*, pp. 361–372. [doi:10.1109/isca.2014.6853210](https://doi.org/10.1109/isca.2014.6853210). Worth reading in full. It is a model of careful experimental work: a suspicion, a test machine, 129 modules, and a proposal. Its numbers for today's chips are outdated; they need far fewer openings.
3. Scott Rixner, William J. Dally, Ujval J. Kapasi, Peter Mattson, and John D. Owens, "Memory Access Scheduling", *ISCA 2000*, pp. 128–138. [doi:10.1145/339647.339668](https://doi.org/10.1145/339647.339668).
4. Onur Mutlu and Thomas Moscibroda, "Stall-Time Fair Memory Access Scheduling for Chip Multiprocessors", *MICRO 2007*, pp. 146–160. [doi:10.1109/micro.2007.21](https://doi.org/10.1109/micro.2007.21).
5. Onur Mutlu and Thomas Moscibroda, "Parallelism-Aware Batch Scheduling: Enhancing both Performance and Fairness of Shared DRAM Systems", *ISCA 2008*, pp. 63–74. [doi:10.1109/isca.2008.7](https://doi.org/10.1109/isca.2008.7).
6. Jamie Liu, Ben Jaiyen, Richard Veras, and Onur Mutlu, "RAIDR: Retention-Aware Intelligent DRAM Refresh", *ISCA 2012*, pp. 1–12. [doi:10.1109/isca.2012.6237001](https://doi.org/10.1109/isca.2012.6237001).
7. Vivek Seshadri and others, "RowClone: Fast and Energy-Efficient In-DRAM Bulk Data Copy and Initialization", *MICRO 2013*, pp. 185–197. [doi:10.1145/2540708.2540725](https://doi.org/10.1145/2540708.2540725).
8. Fei Gao, Georgios Tziantzioulis, and David Wentzlaff, "ComputeDRAM: In-Memory Compute Using Off-the-Shelf DRAMs", *MICRO 2019*, pp. 100–113. [doi:10.1145/3352460.3358260](https://doi.org/10.1145/3352460.3358260).
9. Juan Gómez-Luna, Izzat El Hajj, Ivan Fernandez, Christina Giannoula, Geraldo F. Oliveira, and Onur Mutlu, ["Benchmarking a New Paradigm: An Experimental Analysis of a Real Processing-in-Memory Architecture"](https://arxiv.org/abs/2105.03814), arXiv:2105.03814, 2021. The UPMEM system.
10. Bianca Schroeder, Eduardo Pinheiro, and Wolf-Dietrich Weber, "DRAM Errors in the Wild: A Large-Scale Field Study", *SIGMETRICS 2009*, pp. 193–204. [doi:10.1145/1555349.1555372](https://doi.org/10.1145/1555349.1555372).
11. Peter Pessl, Daniel Gruss, Clémentine Maurice, Michael Schwarz, and Stefan Mangard, ["DRAMA: Exploiting DRAM Addressing for Cross-CPU Attacks"](https://www.usenix.org/conference/usenixsecurity16/technical-sessions/presentation/pessl), *USENIX Security 2016*, pp. 565–581.
12. Mark Seaborn and Thomas Dullien, ["Exploiting the DRAM Rowhammer Bug to Gain Kernel Privileges"](https://projectzero.google/2015/03/exploiting-dram-rowhammer-bug-to-gain.html), Google Project Zero, March 9, 2015.
13. Pietro Frigo and others, "TRRespass: Exploiting the Many Sides of Target Row Refresh", *IEEE Symposium on Security and Privacy 2020*, pp. 747–762. [doi:10.1109/sp40000.2020.00090](https://doi.org/10.1109/sp40000.2020.00090).
14. Haocong Luo and others, "RowPress: Amplifying Read Disturbance in Modern DRAM Chips", *ISCA 2023*, pp. 1–18. [doi:10.1145/3579371.3589063](https://doi.org/10.1145/3579371.3589063).
15. Oğuzhan Canpolat, A. Giray Yağlıkçı, Geraldo F. Oliveira, Ataberk Olgun, Oğuz Ergin, and Onur Mutlu, ["Understanding the Security Benefits and Overheads of Emerging Industry Solutions to DRAM Read Disturbance"](https://arxiv.org/abs/2406.19094), *DRAMSec 2024*. Counters per row in DDR5.
16. J. Alex Halderman and others, ["Lest We Remember: Cold Boot Attacks on Encryption Keys"](https://www.usenix.org/conference/17th-usenix-security-symposium/lest-we-remember-cold-boot-attacks-encryption-keys), *USENIX Security 2008*, pp. 45–60.
17. R. W. Hamming, "Error Detecting and Error Correcting Codes", *Bell System Technical Journal* 29(2), 1950, pp. 147–160. [doi:10.1002/j.1538-7305.1950.tb00463.x](https://doi.org/10.1002/j.1538-7305.1950.tb00463.x).
18. Randall Rooney and Neal Koyle, ["Micron DDR5 SDRAM: New Features"](https://www.micron.cn/content/dam/micron/global/public/products/white-paper/ddr5-new-features-white-paper.pdf), Micron white paper.
19. JEDEC, [announcement of the HBM3 standard](https://www.businesswire.com/news/home/20220127005320/en), January 27, 2022.
20. JEDEC, [announcement of the HBM4 standard, JESD270-4](https://www.businesswire.com/news/home/20250416843598/en), April 2025.
21. JEDEC, [announcement of the GDDR7 standard](https://www.businesswire.com/news/home/20240305637931/en/), March 5, 2024.
