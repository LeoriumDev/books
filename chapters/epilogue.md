# Epilogue. Modern chips and what comes next

The M6 has a processor "that consists of 2 super cores, 4 performance cores, and 6 efficiency cores". Its GPU comes "with a Neural Accelerator in each core". There is "a Dual 16-core Neural Engine" and "up to 170GB/s of unified memory bandwidth". This is how Apple announced its newest chip in August 2026. After this book, you can say what each of these words *means*, and which questions the announcement leaves open.

This last part has no lab and no quiz. First, we count what is inside one real laptop chip. Then we read the announcements of Apple, Intel, AMD, and NVIDIA line by line. At the end, we look at what engineers are working on now, and carefully at what may come next.

All facts here are from December 2026. The claims are the companies' own, and the quotients that we form from them, such as points per core, are our calculation. This page will become old faster than any other in the book. The way of reading will not.

## One laptop chip, counted

The computer on which this book is written has an Apple M3 Max from 2023. Apple says that it consists of 92 billion transistors. If you counted one per second, day and night, you would need 2,900 years. What are they all for? macOS keeps a list of the devices in the chip, and a short program can count them.

<figure>
<img src="../figures/figE-1.svg" width="680" alt="A map of the parts of an Apple M3 Max. Twelve large cores in two groups with their caches, four small cores, a GPU with 40 cores, the Neural Engine, video and camera units, five display processors, Thunderbolt, flash memory, power, and the Secure Enclave. All are connected to the shared memory system below. A number in color is the chapter that explains the part.">
<figcaption><b>Figure E.1</b> A map of the chip. The numbers in color are chapters of this book.</figcaption>
</figure>

**Table E.1** Parts of one Apple M3 Max, and where this book explains them. macOS lists the parts by short names, and Apple does not explain them. Most meanings here are from the glossary of the project *Asahi Linux*, which marks some of them with a question mark. The three for Thunderbolt are our own reading.

| part | number | what it does | explained in |
|---|---|---|---|
| large and small cores | 12 + 4 | run your programs | Chapters 35 to 37, Section 44.5 |
| caches | several levels | hide the slow memory | Chapters 27 to 29 |
| units for page tables of devices | 37 | keep each device in its own memory | Section 33.3 and Chapter 31 |
| GPU | 40 cores | pictures, and much arithmetic | Chapter 40 |
| matrix unit beside the cores | shared by a group | multiplies matrices for the CPU | Section 46.6 |
| Neural Engine | 1 | networks, with little energy | Section 46.6 |
| memory controllers | several | order the accesses to DRAM | Section 30.4 |
| video encoders and decoders | 2 + 1 | pack and unpack films | (an accelerator, Section 46.1) |
| camera processor, JPEG units | 1 + 2 | turn sensor data into pictures | (accelerators) |
| **small processors with their own software** | **17** | see below | Chapters 15 and 33 |

The last row surprises most people. Besides the 16 cores that you paid for, the chip contains at least 17 more processors, and each one runs a program of its own. Five control displays, one for each possible screen. Three control the Thunderbolt ports. One works for the flash memory, whose controller (Section 34.2) sits in this chip and not in the drive. One keeps the secrets. Apple calls it the *Secure Enclave*. (It is a separate small processor, and not an enclave inside a process as in Section 38.7.) Others look after power, temperature, the GPU, and the Neural Engine, and one is always on, even while the computer sleeps.

So a modern chip is not a processor with some additions. It is a small *network of computers* on one piece of silicon. The kernel sends them messages through rings in memory (Section 33.3), as if they were far away.

And the servers? AMD's EPYC 9005 of 2024 has up to 192 cores on 12 dies, and one more die in the middle connects them with 12 memory channels and 128 lanes of PCIe. Other models of the family use dies with eight larger cores. One such die has 8.3 billion transistors on 71 mm², less than a fingernail.

Does anyone understand all of it? Surely no single person knows each part in detail. It works because the parts meet at *interfaces*: an instruction set, a bus protocol, a cache line. You can design one side without knowing the other one. That is the idea with which this book began.

## Apple, line by line

Here are the claims from Apple's announcements of the M5 (October 2025), the M5 Pro and Max (March 2026), and the M6 and M5 Ultra (August 2026).

**Super core, performance core, efficiency core.** Three sizes of cores with the same instruction set (Section 44.5). The super core is for the one thread on which you are waiting: wide, with a large window (Chapters 36 and 37). The efficiency core does background work with little energy per instruction. The middle size is new in 2026, and Apple says that it is made for *many* threads with little power. (Be careful with the names. What Apple calls a super core today was a "performance core" until the M5. So the 12 large cores of our M3 Max are the ancestors of the super core.) *Ask:* how much faster is one thread, and how much are all together? The two numbers differ, and you need the one that fits your program. Apple says "world's fastest single-threaded performance", and the footnote names neither the program nor the other processors.

**A Neural Accelerator in each GPU core.** This is a small unit for multiplying matrices, inside of each core of the GPU. NVIDIA has had such units since 2017 and calls them tensor cores (Section 40.6). "Over 4x the peak GPU compute for AI" is the *peak* of these units, so the height of the roof in the roofline (Section 44.3). It is not the speed of a program. Apple's own researchers measured both sides on the M5: the first word of a language model came 3.3 to 4.1 times as early, and the following words only 1.2 to 1.3 times as fast. *Ask:* does my program need arithmetic, or memory?

<figure>
<img src="../figures/figE-2.svg" width="680" alt="Bars for six language models, M5 compared with M4. The first word comes 3.3 to 4.1 times as early. The following words come 1.19 to 1.27 times as fast, close to the line at 1.28, the ratio of the memory bandwidths.">
<figcaption><b>Figure E.2</b> Six language models on the M5 and the M4. The first word waits for arithmetic, all others for memory. (Data: Apple.)</figcaption>
</figure>

**Neural Engine, 16 cores.** The NPU of Section 46.6: networks with little energy, while the GPU sleeps. "Core" means something different here again, just as in a GPU. For the M6, Apple promises a "dual" one with up to twice the peak of "previous generations", without saying which.

**Unified memory bandwidth.** CPU, GPU, and Neural Engine use the same DRAM, so nothing is copied from one to the other (Section 40.5). The number in GB/s decides how fast a language model writes, and it is the easiest one to check. It is a peak, too. On our Mac, twelve threads of the CPU together read 122 GB/s (Section 44.3), and the GPU 360 (Section 40.5). The price: the memory is soldered next to the chip, and you can never add more.

**Dynamic Caching.** A name from marketing for a real idea. In a GPU, registers and local memory limit how many threads are ready (Section 40.2). Usually, a program reserves the largest amount that it might ever need. Apple says that its hardware hands out this memory while the program runs, and only as much as is needed at the moment. So more threads fit.

**Hardware ray tracing.** To draw a mirror or a shadow, one follows a ray of light and asks which triangle it hits. The triangles lie in a tree of boxes. A special unit walks through this tree, a job full of branches and pointers that ordinary GPU cores do badly (Section 40.3).

**Media Engine.** Fixed circuits for a few video formats, listed by name. *Ask:* which formats? For one that is not on the list, the CPU must do the work.

**Memory Integrity Enforcement.** The memory tags of Section 38.6: each piece of memory and each pointer carries a small number, and the hardware compares them at each access. On the iPhone 17, Apple switched this on for the kernel and more than 70 system processes. This is the least advertised and perhaps most important item in the list.

**2-nanometer process.** The name of a generation of factories. Nothing on the chip is 2 nm long. *Ask* for the density, the clock rate, and the power. Apple does not give them.

**Fusion Architecture, UltraFusion.** Several dies in one package that work as one chip (Section 25.6). Two dies make an M5 Max. Two of these make an M5 Ultra, so four dies.

### Three sizes of one design

**Table E.2** From small to large (Apple's numbers, the largest version of each)

| | M6 | M5 Max | M5 Ultra |
|---|---|---|---|
| dies | 1 | 2 | 4 |
| CPU cores: super + performance + efficiency | 2 + 4 + 6 | 6 + 12 + 0 | 12 + 24 + 0 |
| GPU cores | 12 | 40 | 80 |
| memory | 32 GB | 128 GB | 512 GB |
| memory bandwidth | 170 GB/s | 614 GB/s | 1,200 GB/s |
| *bandwidth per GPU core* | *14.2 GB/s* | *15.4 GB/s* | *15.0 GB/s* |

<figure>
<img src="../figures/figE-3.svg" width="680" alt="M6, M5 Max, and M5 Ultra drawn with one square per GPU core: 12, 40, and 80. The dies are 1, 2, and 4. The bars below show memory bandwidth to the same scale: 170, 614, and 1,200 gigabytes per second.">
<figcaption><b>Figure E.3</b> The same blocks three times. One square is one core of the GPU.</figcaption>
</figure>

Apple does not print the last row. We calculated it, and it tells more than the others. Each GPU core gets about 15 GB/s, whatever the size. *More cores without more bandwidth would only wait.* For a language model of 40 GB that writes word after word, the M5 Max reaches at most 614 / 40 = 15 words per second and the M5 Ultra 30. On an M6, it does not fit at all.

The Ultra is the most complex of the three. The hard part is the seam. Apple gives over 4.4 TB/s between its two halves. This is almost four times the bandwidth of the whole memory, so the seam should not be the limit when one half reads the memory of the other. But the way there is longer. Apple writes that the four dies "behave as a single unified processor". For the *result* of a program, this is true. For its time, we expect NUMA (Section 44.3): some memory is farther away. We could not measure it. And twice the hardware does not make a program twice as fast. There is still Amdahl's law (Section 44.1).

### What is missing

In the announcements of the M6 and M5 Ultra, you will *not* find: a clock rate, a power in watts, the size of any cache, the number of transistors, the number format of the "AI compute", or the name of a single test program. The footnotes say "select industry-standard benchmarks". This is no lie. But a claim whose test you do not know is one that you cannot check.

## Intel, AMD, and NVIDIA

### Intel: compared with what?

Intel's **Core Ultra Series 3** (January 2026) is a laptop chip with up to 16 cores in three groups (large, small, and small ones for very low power), a GPU, and an NPU with 50 TOPS. It is Intel's first with power lines on the back of the chip (see below).

- *"Up to 60% better multithread performance."* The footnote is a good one. It names the program (Cinebench 2024), the power (25 watts for both), and the other chip: Intel's own Core Ultra 9 288V. That one has 8 cores, and the new one has 16. So with twice the cores at the same power, we get 1.6 times the work. You know one reason (Section 25.5): many cores at a low voltage and clock rate do more work per joule than a few fast ones. But the cores and the factory process are new, too, and the footnote does not separate the three.
- *"Up to 77% better gaming performance"* was measured with "2x upscaling", when the game supports it. The GPU then calculates only a part of the picture, and a network guesses the rest.
- Reports speak of *180 TOPS*. This is the sum of CPU, GPU, and NPU. Few programs use all three at once. The NPU alone has 50.

### AMD: who measured the other one?

AMD's **EPYC 9996** (code name *Venice*, November 2026) has 256 cores with two threads each, and needs 600 watts.

- *"Up to 3.7x more performance compared with an Nvidia Vera CPU-based system."* The program is SPECrate 2017, integer: many copies of programs, independent of each other. Two EPYC reach 5,470 points, a published result. Two Vera reach 1,459, and here the footnote says that this is *AMD's own estimate*, based on tests that a website published. Now count the cores: 512 against 176. Per core, it is 10.7 against 8.3 points, a factor of 1.3. The rest is the number of cores.
- *"Up to 2.2x"* against two Intel Xeon 6980P with 256 cores together: 2,510 points, which is 9.8 per core. Per core, AMD leads by 9%. But the same footnote lists a newer Intel processor, the Xeon 6990E+, with 3,050 points for 576 small cores. Against that one, it is 1.8 times. The headline took the older one.

<figure>
<img src="../figures/figE-4.svg" width="680" alt="Two bar charts. Left, points per system: EPYC 5,470, Xeon 6980P 2,510, Vera 1,459. Right, points per core: 10.7, 9.8, and 8.3. The large difference on the left nearly disappears on the right.">
<figcaption><b>Figure E.4</b> One test, two ways to divide. SPECrate 2017, integer, two processors each.</figcaption>
</figure>

Both statements are true: 3.7 times per *system* and 1.3 times per *core*. Whoever pays for a room full of servers wants the first number, or better, the one per watt: 2.8 times, since the EPYC may use 600 watts and Vera 450. Whoever waits for one thread wants a third one that is not here at all: SPEC*speed*, or the time of their own program.

### NVIDIA: which 50?

NVIDIA's **Rubin** GPU (2026) has 336 billion transistors on two large dies. The one before it, Blackwell, had 208 billion.

- *"50 petaflops"* means 50,000 trillion operations per second with **NVFP4**, a number format of 4 bits (Section 46.2 showed how hard it is to calculate with so few). It is five times Blackwell's 10.
- In the same table, there is a second number: *35* petaflops for training. Under the first stands "Transformer Engine compute", and under the second "dense compute". The 50 needs what NVIDIA calls *adaptive compression*, and the article does not explain it further. In a second article, NVIDIA describes a step in which intermediate values are kept in a "2:4 sparse" form. In Section 46.5, this meant that at most two of four values are not zero. The 35 is what the multipliers do with *all* values. So without the trick, the chip is 3.5 times as fast. How much of the rest you get depends on your network.
- The memory delivers 22 TB/s instead of 8: 2.75 times as much. A program that waits for memory gains this factor and no more. 35,000 / 22 = 1,600 operations per byte would be needed to keep the multipliers busy. A weight of 4 bits gives 4 operations per byte. So each weight must be used for 400 words at once. That is why such chips serve many customers *together*.
- And one number *fell*: for vectors of 64-bit `double`, 33 trillion operations per second instead of 40. For *matrices* of `double`, NVIDIA builds each multiplication from many smaller ones and promises 200 instead of 150. And many programs of science wait for the memory anyway, and that became faster. Whether yours does, you can calculate: count its operations per byte (Section 44.3).

<figure>
<img src="../figures/figE-5.svg" width="680" alt="Rubin compared with Blackwell: 4-bit operations with compression 5 times, without it 3.5 times, memory bandwidth 2.75 times, transistors 1.6 times, 64-bit vectors 0.8 times.">
<figcaption><b>Figure E.5</b> "Five times faster" is one of five possible answers.</figcaption>
</figure>

### Seven questions for every announcement

1. **Peak or program?** The roof, or something that runs?
2. **Which numbers?** 4, 8, 16, or 64 bits? With compression?
3. **Compared with what?** The last chip, one from five years ago, or a competitor? With how many cores and watts?
4. **Per core, per chip, per system, or per rack?**
5. **Measured or estimated?** And by whom?
6. **What limits my program?** One thread, all threads, memory bandwidth, or memory size?
7. **What is not said?**

For these questions, the small print is the best part. Read it first.

## What is happening now

**Memory is the limit, and chips grow around it.** AMD's accelerator MI455X (2026) puts twelve stacks of HBM4 next to the arithmetic: 432 GB with 23 TB/s. Laptops, phones, and data centers all have the same problem: arithmetic is cheap, and data are far away (Section 46.1).

**A "chip" is now a package.** A single die cannot be larger than the picture that the machine for lithography projects at once, a little more than 800 mm². Blackwell uses two dies near this limit, and Rubin two as well. The M5 Ultra has four dies, and AMD's MI455X has eight for arithmetic, *stacked* with others for cache and connections. The parts can come from different processes, and broken ones are thrown away early (Section 25.6). But heat must leave through the layers.

**The computer is a rack.** NVIDIA sells 72 GPUs with 36 CPUs as one unit, and AMD does the same with 72 of its own. Each Rubin GPU talks to the others with 3.6 TB/s. NVIDIA presented six new chips at once for this: CPU, GPU, a switch between GPUs, a network card, a DPU (Section 34.5), and an Ethernet switch. The next step is light: in some switches, the lasers' modulators sit in the same package as the chip, since electrical signals at this speed lose too much on the way to the edge of the board.

**Transistors get a new shape, and power comes from behind.** In TSMC's process N2, in production since the end of 2025, the gate surrounds the channel on all sides, so that less leaks (Section 25.5). Intel's 18A also moves the power lines to the *back* of the chip. The signal wires then have the front for themselves. The article that we used speaks of up to 30% less voltage drop. The price is heat: without the thick silicon below it, a hot spot can become up to 14 °C hotter.

<figure>
<img src="../figures/figE-6.svg" width="680" alt="Two cross-sections of a chip. Left, the usual way: signal wires and power wires share the layers above the transistors, and thick silicon lies below. Right, power from behind: signal wires are above the transistors, power wires are below, and the silicon in between is very thin.">
<figcaption><b>Figure E.6</b> Two ways to bring power to the transistors, seen from the side. Not to scale.</figcaption>
</figure>

**Security moves into the hardware.** Memory tags are switched on in products (above). Servers can encrypt the memory of each customer with a key of its own, if the customer asks for it (Section 38.7).

**RISC-V grows up.** Since October 2024, the profile RVA23 has listed what a large processor must have, vectors and support for virtual machines included (Section 39.6). The first chips with it appeared in 2026, for example the SpacemiT K3. An extension for matrices is being discussed, but at the time of writing, we found no finished one.

## What may come next

What follows are *guesses*, and they are ours. For the first ones, we also say what would prove them wrong.

**Quite sure.** Moving data will remain more expensive than calculating, since wires improve more slowly than transistors. *Wrong if* memory with the size of DRAM and the energy of an SRAM appears. And chips will get more special parts, not faster clocks. Clock rates have grown little since 2005 (Section 1.8), and no process in sight changes this. *Wrong if* a new kind of transistor switches at a much lower voltage.

**Likely.** More layers: caches and later whole memories on top of the arithmetic. It shortens the way from centimeters to micrometers. *Wrong if* nobody finds a way to cool it at a reasonable price. Also likely: programs written with the help of language models make *checking* the scarce skill, for chips as for software (Chapter 26). *Wrong if* proofs become as cheap as programs.

**Open.** Will neural networks keep their form? All the special units of today bet on multiplying large matrices. A better idea that needs something else would turn many of them into expensive heaters. General processors exist because such bets fail now and then. And will RISC-V reach the large servers? The instruction set is good enough. What decides is software, and who is willing to pay for it for ten years.

**Doubtful.** A quantum computer on your desk. It is an accelerator for a few problems (Section 46.7), not a faster computer. Computing with light instead of electrons: moving data with light, yes, but calculating with it has the same problem at the edges as all analog machines. And any chip that is "100 times faster at everything".

### Check yourself

1. An advertisement: "Our new laptop chip: up to 3x faster AI, 60 TOPS NPU, 120 GB/s memory." The old one had 20 TOPS and 100 GB/s. How much faster does a language model *write* on it? How much sooner may its answer *begin*?
2. A company claims twice the performance "per rack". Name three ways to reach this without a better processor.
3. Why does a chip have 17 small processors for work that its 16 large cores could easily do?
4. A chip has 20 GPU cores and is made from the same blocks as those in Table E.2. Which memory bandwidth do you expect?

<details><summary>Answers</summary>

1. Writing: 120 / 100 = 1.2 times as fast, since the memory is the limit. The answer may begin up to 3 times as early, if the reading of the question really runs on the NPU at its peak.
2. More processors per rack, more power per processor, or a rack that is larger or better cooled. Also: another test program, or smaller numbers.
3. The large cores can sleep meanwhile, and that saves most energy. The small ones answer in time, because nobody else uses them. And an error or attack in one of them stays behind its interface.
4. About 20 · 15 = 300 GB/s. (Apple's M5 Pro has 20 GPU cores and 307 GB/s.)

</details>

## Where to go from here

You now have the whole picture. Three ways lead on from it:

- **Down, into the chip.** VLSI design: transistors, layout, timing, and power. Chapters 18 to 25 were the door.
- **Up, into the software.** Operating systems and compilers. You know what both need from the machine.
- **Deeper, into the research.** Read the papers named at the end of each chapter. New work appears at the conferences ISCA, MICRO, HPCA, and ASPLOS, and companies present their chips each August at Hot Chips.

And build something. Change an open processor, measure it, and find out why your first explanation was wrong.

## References

1. Apple, ["Apple unveils M3, M3 Pro, and M3 Max, the most advanced chips for a personal computer"](https://www.apple.com/newsroom/2023/10/apple-unveils-m3-m3-pro-and-m3-max-the-most-advanced-chips-for-a-personal-computer/), press release, October 30, 2023. The number of transistors.
2. Apple, ["Apple unleashes M5, the next big leap in AI performance for Apple silicon"](https://www.apple.com/newsroom/2025/10/apple-unleashes-m5-the-next-big-leap-in-ai-performance-for-apple-silicon/), press release, October 15, 2025. The company's own claims.
3. Apple, ["Apple debuts M5 Pro and M5 Max to supercharge the most demanding pro workflows"](https://www.apple.com/newsroom/2026/03/apple-debuts-m5-pro-and-m5-max-to-supercharge-the-most-demanding-pro-workflows/), press release, March 3, 2026. The company's own claims.
4. Apple, ["Apple introduces M6 and M5 Ultra for a big leap in performance and AI compute"](https://www.apple.com/newsroom/2026/08/apple-introduces-m6-and-m5-ultra-for-a-big-leap-in-performance-and-ai-compute/), press release, August 25, 2026. The company's own claims.
5. Apple, ["Exploring LLMs with MLX and the Neural Accelerators in the M5 GPU"](https://machinelearning.apple.com/research/exploring-llms-mlx-m5), Apple Machine Learning Research, 2025. Measurements by Apple's researchers.
6. Apple Security Engineering and Architecture, ["Memory Integrity Enforcement: A complete vision for memory safety in Apple devices"](https://security.apple.com/blog/memory-integrity-enforcement/), September 2025.
7. Asahi Linux, ["Glossary"](https://asahilinux.org/docs/project/glossary/). The names of the parts in Table E.1. Its developers studied these chips from outside.
8. Intel, ["CES 2026: Intel Core Ultra Series 3 Debuts as First Built on Intel 18A"](https://newsroom.intel.com/client-computing/ces-2026-intel-core-ultra-series-3-debut-first-built-on-intel-18a), press release, January 5, 2026. The company's own claims. The kinds of cores and the 180 TOPS are from reports in the press.
9. AMD, ["AMD EPYC 9005 Processor Architecture Overview"](https://www.amd.com/content/dam/amd/en/documents/epyc-technical-docs/user-guides/58462_amd-epyc-9005-tg-architecture-overview.pdf), 2025.
10. AMD, ["AMD Showcases 6th Gen AMD EPYC Processors to Lead Next Era of AI and Enterprise Computing"](https://ir.amd.com/news-events/press-releases/detail/1305/amd-showcases-6th-gen-amd-epyc-processors-to-lead-next-era-of-ai-and-enterprise-computing), press release, November 10, 2026. The company's own claims and estimates. The scores with their sources are also in the footnotes of ["AMD EPYC 9006 SP7-based Platforms Are Now Shipping"](https://www.amd.com/en/blogs/2026/amd-epyc-9006-sp7-based-platforms-are-now-shipping.html), amd.com, on the same day.
11. NVIDIA, ["Inside the NVIDIA Rubin Platform: Six New Chips, One AI Supercomputer"](https://developer.nvidia.com/blog/inside-the-nvidia-rubin-platform-six-new-chips-one-ai-supercomputer/), January 5, 2026. The company's own claims.
12. NVIDIA, ["Inside NVIDIA Rubin GPU Architecture: Powering the Era of Agentic AI"](https://developer.nvidia.com/blog/inside-nvidia-rubin-gpu-architecture-powering-the-era-of-agentic-ai/), July 2026. The company's own claims.
13. NVIDIA, ["NVIDIA Blackwell Platform Arrives to Power a New Era of Computing"](https://nvidianews.nvidia.com/news/nvidia-blackwell-platform-arrives-to-power-a-new-era-of-computing), press release, March 18, 2024.
14. ServeTheHome, ["AMD MI400 GPU at Hot Chips 2026"](https://www.servethehome.com/amd-mi400-gpu-at-hot-chips-2026/), 2026.
15. TSMC, ["2nm Technology"](https://www.tsmc.com/english/dedicatedFoundry/technology/logic/l_2nm). On the N2 process.
16. Laura Peters, ["Backside Power Delivery Creates Fab Tool, Thermal Dissipation Barriers"](https://semiengineering.com/backside-power-delivery-creates-fab-tool-thermal-dissipation-barriers/), *Semiconductor Engineering*, February 23, 2026.
17. Wikipedia, ["Zen 5"](https://en.wikipedia.org/wiki/Zen_5). For the size of its dies.
18. Wikipedia, ["SpacemiT"](https://en.wikipedia.org/wiki/SpacemiT). For the K3.
