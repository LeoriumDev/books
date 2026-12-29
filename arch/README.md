# Computer Architecture: Principles and Experiments

This is the text of the free textbook at **[leorium.com/arch](https://leorium.com/arch/)**. The website is the best place to read it. This copy is here so that you can point to the exact line of a mistake.

## Report a mistake

1. Open the chapter below and choose **Code** above the text, so that you see line numbers.
2. Click the number of the line, then the **⋯** next to it, and choose **Copy permalink**.
3. Paste the link into [this form](https://github.com/LeoriumDev/books/issues/new?template=mistake.yml), and say what is wrong and why you think so.

Issues are public, so leave out anything private. A pull request is welcome too, for the text in `arch/chapters/`. The files here are generated from the book, so a correction is first made there and then appears here.

## Contents

- [Preface](chapters/preface.md)

**Part I. Programs and data**

- [1 Introduction to computer systems and performance](chapters/ch01-computer-systems-and-performance.md)
- [2 Integer representation](chapters/ch02-integer-representation.md)
- [3 Pointers, arrays, and data layout](chapters/ch03-pointers-arrays-layout.md)
- [4 The heap and memory errors](chapters/ch04-heap-and-memory-errors.md)
- [5 Floating point](chapters/ch05-floating-point.md)
- [6 Floating point in practice](chapters/ch06-floating-point-in-practice.md)
- [7 The C standard and undefined behavior](chapters/ch07-c-standard-undefined-behavior.md)

**Part II. RISC-V**

- [8 Registers, arithmetic, and memory](chapters/ch08-registers-arithmetic-memory.md)
- [9 Branches, functions, and the stack](chapters/ch09-branches-functions-stack.md)
- [10 Instruction encoding](chapters/ch10-instruction-encoding.md)
- [11 Multiplication, division, and bit manipulation](chapters/ch11-multiplication-division-bits.md)
- [12 System instructions, traps, and interrupts](chapters/ch12-traps-interrupts.md)
- [13 Other instruction sets, CRC, and crypto](chapters/ch13-other-instruction-sets-crc-crypto.md)

**Part III. Program translation and execution**

- [14 Compilation, linking, and loading](chapters/ch14-compilation-linking-loading.md)
- [15 Bare-metal programs](chapters/ch15-bare-metal-programs.md)
- [16 Performance measurement and optimization](chapters/ch16-performance-optimization.md)
- [17 Compiler construction](chapters/ch17-compiler-construction.md)

**Part IV. Digital logic**

- [18 Gates and combinational circuits](chapters/ch18-gates-combinational-circuits.md)
- [19 State, clocks, and timing](chapters/ch19-state-clocks-timing.md)
- [20 Verilog and Chisel](chapters/ch20-verilog-chisel.md)
- [21 Fast arithmetic hardware](chapters/ch21-fast-arithmetic-hardware.md)

**Part V. The processor**

- [22 The single-cycle processor](chapters/ch22-single-cycle-processor.md)
- [23 Pipelining](chapters/ch23-pipelining.md)
- [24 Microcode, long pipelines, and scheduling](chapters/ch24-microcode-long-pipelines-scheduling.md)
- [25 Chip implementation, power, and cost](chapters/ch25-chip-power-cost.md)
- [26 Hardware verification](chapters/ch26-hardware-verification.md)

**Part VI. Memory and I/O**

- [27 Caches](chapters/ch27-caches.md)
- [28 Cache-friendly code](chapters/ch28-cache-friendly-code.md)
- [29 Cache replacement and prefetching](chapters/ch29-advanced-caches.md)
- [30 Main memory](chapters/ch30-main-memory.md)
- [31 Virtual memory and the operating system](chapters/ch31-virtual-memory.md)
- [32 TLBs, memory protection, and virtual machines](chapters/ch32-address-translation-and-protection-in-depth.md)
- [33 Devices, buses, and DMA](chapters/ch33-devices-buses-dma.md)
- [34 Storage, networks, and dependability](chapters/ch34-storage-networks-dependability.md)

**Part VII. Instruction-level parallelism**

- [35 Branch prediction](chapters/ch35-branch-prediction.md)
- [36 Out-of-order execution](chapters/ch36-out-of-order-execution.md)
- [37 Wide issue and its limits](chapters/ch37-wide-issue-and-its-limits.md)
- [38 Speculation attacks and secure hardware](chapters/ch38-speculation-security.md)

**Part VIII. Parallelism**

- [39 Vectors](chapters/ch39-vectors.md)
- [40 GPUs](chapters/ch40-gpus.md)
- [41 Threads, locks, and atomics](chapters/ch41-threads-locks-atomics.md)
- [42 Cache coherence](chapters/ch42-cache-coherence.md)
- [43 Memory consistency](chapters/ch43-memory-consistency.md)
- [44 Multithreading and parallel performance](chapters/ch44-multithreading-and-parallel-performance.md)
- [45 Scalable synchronization and networks](chapters/ch45-scalable-synchronization-and-networks.md)

**Part IX. Beyond one machine**

- [46 Accelerators and unconventional computers](chapters/ch46-accelerators-and-unconventional-computers.md)
- [47 Warehouse-scale computers and simulation](chapters/ch47-warehouse-scale-computers-and-simulation.md)
- [Epilogue. Modern chips and what comes next](chapters/epilogue.md)
- [Appendix A. IEEE 754 floating-point reference](chapters/appA-ieee-754.md)
- [Appendix B. RISC-V instruction reference](chapters/appB-risc-v-instructions.md)
- [About this book](chapters/about.md)

The labs and the programs are on the website: [labs.zip](https://leorium.com/arch/downloads/labs.zip), [programs.zip](https://leorium.com/arch/downloads/programs.zip).

## Licenses

Text and figures: [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Programs: MIT. See [LICENSE.md](LICENSE.md). Most of the text was written with Claude, an AI model. [About this book](chapters/about.md) says how it was checked.
