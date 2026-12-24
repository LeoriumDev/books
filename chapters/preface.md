# Preface

Every program you write ends as a stream of simple instructions, and every one of them is carried out by a machine that people designed. This book explains that machine. It begins with the bits of a number, builds a processor step by step, and ends with chips that hold dozens of cores and buildings that hold thousands of chips.

It keeps asking three questions. How does it work? Why was it built this way, and what would the alternative cost? And how do you know, by a measurement or a source?

## Who this book is for

You need to know the syntax of C: variables, loops, functions, and `printf`. That is all. You do not need assembly language, electronics, algorithms, or an operating systems course. Every new term is explained where it first appears, with an example that has real numbers.

Starting from zero does not mean staying there. The later sections of a chapter reach the level of a graduate course in computer systems. You will read original research papers, judge design decisions with numbers, and see how companies such as Arm, NVIDIA, Google, and Apple solve the same problems in products. Three kinds of readers may find it useful:

- **students** who take a course in computer organization or architecture, or prepare for graduate study;
- **programmers** who want to know why their code is slow, or what a debugger is showing them;
- **future engineers** of compilers, operating systems, and chips, who need the whole picture before they specialize.

## What you will be able to do

After the core chapters, you should be able to:

- read the output of a compiler, and explain each instruction in it;
- find out why a program is slow, repair it, and prove that you did;
- describe what happens in a modern processor between a `load` and its result, including the caches, the page tables, and the guesses;
- write correct code for several threads, and say which hardware rule makes it correct;
- read a research paper or a data sheet on a processor, and question its numbers.

You will also have written a simulator of a RISC-V processor. It begins as a decoder in Chapter 10 and grows with the book.

## Why RISC-V

The examples use RISC-V, an open instruction set. It is small enough to learn completely, and real enough that companies ship large numbers of chips with it. The ideas hold for all processors. Where Arm or x86 makes a different choice, the book shows it and asks why.

## How a chapter works

Each chapter has the same shape, so that you always know where you are.

1. **A short introduction** says what the chapter answers and which chapters you need before it.
2. **The sections** explain one idea at a time. Each starts with a plain case and ends with the hard one. At the end of a section, two or three questions under *Check yourself* tell you whether to go on.
3. **The summary** fits on one screen. Use it to review.
4. **The lab** lets you build or measure something.
5. **The quiz** shows what stayed in your memory.
6. **Key terms and references** come last. The terms are also given in Traditional Chinese, and the references name the pages to read, and the papers worth reading in full.

The numbers in the text are not decoration. Programs were run, compilers were asked, and numbers from other people come with a reference. [About this book](about.md) says how it was checked, and what was not.

### The labs

A lab takes between 45 minutes and two evenings. You download a small archive from the chapter and unpack it. In it are files to complete, a test program, and a short README that says which tools you need. One command builds everything and tells you what is right so far. This is the start of Lab 8, before any work:

```text
$ sh run.sh
...
Part 5: saturating addition
FAIL  sat_add(5, -3)
      expected 0x00000002, got 0x00000005
...
4 of 32 checks pass
```

The parts go from easy to hard, usually in this order. First you **predict** a result on paper, because a wrong prediction teaches more than a right one that you only read. Then you **build**: a memory allocator, a linker, a trap handler, an arithmetic unit made of gates. At the end you **explain**, with a few questions that a test cannot check. A solution with answers is included, closed until you open it. Try for at least half an hour before you do.

### The quizzes

A quiz has 8 to 12 questions and takes 45 to 75 minutes, on paper and without a computer. The first questions check the basics, such as this one from Chapter 5:

> Decode the binary32 pattern `0xC2F70000`. Encode 0.15625 in binary32.

The last ones ask you to judge, as a graduate exam or a job interview would. This one is from Chapter 8:

> A processor has 12 levels of gates in its cycle. A new instruction would halve the time of one kind of loop, but it adds a level. The loop takes 10% of the cycles of your programs. Should you add the instruction? From which share on is it worth it?

All answers are explained. Under them, a line tells you which section to reread for each question you missed. If you missed more than a third, reread before you go on, because later chapters build on this one.

## How to read it

Read the core chapters in order. The ones marked *extra* go further in one direction, and no core chapter depends on them, so leave them out the first time. For a core chapter, plan about one week of evenings: two or three for the text, one or two for the lab, and an hour for the quiz a few days later, when you have begun to forget.

If you already know a part, take its quiz first. If you pass, move on.

## What you need on your computer

The whole book is also [one PDF](https://leorium.com/arch/downloads/computer-architecture.pdf), and at the end of each page is a link to its own. Each chapter links to its lab. [labs.zip](https://leorium.com/arch/downloads/labs.zip) contains all 48, and [programs.zip](https://leorium.com/arch/downloads/programs.zip) the programs that the chapters print.

The labs use the command line of a Mac or of Linux. On Windows, the Windows Subsystem for Linux gives you one. All tools are free:

| Tool | For the labs of chapters | Where to get it |
|---|---|---|
| A C compiler for C23, called `cc` | almost all | On a Mac: Apple's command line tools, version 21 or later. On Linux: GCC 14 or later. |
| The RISC-V compiler `riscv64-unknown-elf-gcc`, with the C library newlib | 8 to 12, 14, 15, 33, 38, 39, 41, 43 | On a Mac: `brew tap riscv-software-src/riscv`, then `brew install riscv-gnu-toolchain`. On Linux: [build it from the source](https://github.com/riscv-collab/riscv-gnu-toolchain). The packages of Ubuntu 24.04 are too old. |
| The simulator QEMU, `qemu-system-riscv32` | 8, 9, 11, 12, 15, 33, 39 | `brew install qemu`, or the package of your Linux |
| Icarus Verilog, `iverilog` | 20 | `brew install icarus-verilog`, or the package of your Linux |
| Yosys, `yosys` | 25 | `brew install yosys`, or the package of your Linux |

We ran every lab on a Mac with an Apple chip, and the 35 labs whose tests need only a C compiler also on Linux, with GCC 16 on an ARM processor.

## The chapters

The book has nine parts.

### Part I. Programs and data

| | chapter | what it teaches |
|---|---|---|
| 1 | [Introduction to computer systems and performance](ch01-computer-systems-and-performance.md) | How a program runs, step by step, and what decides its speed |
| 2 | [Integer representation](ch02-integer-representation.md) | Two's complement, shifts, overflow, and the traps of mixed types in C |
| 3 | [Pointers, arrays, and data layout](ch03-pointers-arrays-layout.md) | What a pointer is to the machine, and how data sits in memory |
| 4 | [The heap and memory errors](ch04-heap-and-memory-errors.md) | How `malloc` works, and the bugs that attackers look for |
| 5 | [Floating point](ch05-floating-point.md) | Numbers with a point, rounding, and why 0.1 + 0.2 is not 0.3 |
| 6 | [Floating point in practice](ch06-floating-point-in-practice.md) *(extra)* | Sums that keep their digits, functions such as $e^x$, and numbers as text |
| 7 | [The C standard and undefined behavior](ch07-c-standard-undefined-behavior.md) *(extra)* | What the C standard really promises, and what compilers do with the rest |

### Part II. RISC-V

| | chapter | what it teaches |
|---|---|---|
| 8 | [Registers, arithmetic, and memory](ch08-registers-arithmetic-memory.md) | The registers, the instructions that calculate, and how an instruction set is designed |
| 9 | [Branches, functions, and the stack](ch09-branches-functions-stack.md) | How `if`, loops, calls, and recursion look to the processor |
| 10 | [Instruction encoding](ch10-instruction-encoding.md) | Reading and writing instructions as bits, and leaving room for new ones |
| 11 | [Multiplication, division, and bit manipulation](ch11-multiplication-division-bits.md) | Arithmetic from shifts and additions, and tricks with bits |
| 12 | [System instructions, traps, and interrupts](ch12-traps-interrupts.md) | How the operating system stays in control |
| 13 | [Other instruction sets, CRC, and crypto](ch13-other-instruction-sets-crc-crypto.md) *(extra)* | Arm, x86, and others beside RISC-V, and instructions for checksums and encryption |

### Part III. Program translation and execution

| | chapter | what it teaches |
|---|---|---|
| 14 | [Compilation, linking, and loading](ch14-compilation-linking-loading.md) | From source files to a running program, with shared libraries |
| 15 | [Bare-metal programs](ch15-bare-metal-programs.md) | Programs that run with nothing below them |
| 16 | [Performance measurement and optimization](ch16-performance-optimization.md) | Finding the slow place, and proving that a change helped |
| 17 | [Compiler construction](ch17-compiler-construction.md) *(extra)* | How a compiler turns text into instructions |

### Part IV. Digital logic

| | chapter | what it teaches |
|---|---|---|
| 18 | [Gates and combinational circuits](ch18-gates-combinational-circuits.md) | Transistors, gates, adders, and an arithmetic unit |
| 19 | [State, clocks, and timing](ch19-state-clocks-timing.md) | Circuits that remember, and how fast a clock may run |
| 20 | [Hardware description languages: Verilog and Chisel](ch20-verilog-chisel.md) | Describing circuits as text, simulating them, and testing them |
| 21 | [Fast arithmetic hardware](ch21-fast-arithmetic-hardware.md) *(extra)* | Fast adders, multipliers, and dividers |

### Part V. The processor

| | chapter | what it teaches |
|---|---|---|
| 22 | [The single-cycle processor](ch22-single-cycle-processor.md) | A complete processor that takes one long cycle per instruction |
| 23 | [Pipelining](ch23-pipelining.md) | Overlapping instructions, and the conflicts that follow |
| 24 | [Microcode, long pipelines, and scheduling](ch24-microcode-long-pipelines-scheduling.md) *(extra)* | Stored control, deep pipelines, and reordering by the compiler |
| 25 | [Chip implementation, power, and cost](ch25-chip-power-cost.md) | From a design to a chip: area, power, yield, and price |
| 26 | [Hardware verification](ch26-hardware-verification.md) *(extra)* | How companies find bugs before the chip is made |

### Part VI. Memory and I/O

| | chapter | what it teaches |
|---|---|---|
| 27 | [Caches](ch27-caches.md) | Why most memory accesses are fast, and when they are not |
| 28 | [Cache-friendly code](ch28-cache-friendly-code.md) | Changing a program so that the cache works for it |
| 29 | [Advanced caches](ch29-advanced-caches.md) *(extra)* | Replacement, prefetching, and many misses at once |
| 30 | [Main memory](ch30-main-memory.md) *(extra)* | How DRAM works, and how a controller plans its accesses |
| 31 | [Virtual memory and the operating system](ch31-virtual-memory.md) | Page tables and the TLB: every program with its own memory |
| 32 | [Address translation and protection in depth](ch32-address-translation-and-protection-in-depth.md) *(extra)* | Virtual machines and other levels of protection |
| 33 | [Devices, buses, and DMA](ch33-devices-buses-dma.md) | How the processor talks to disks, networks, and keyboards |
| 34 | [Storage, networks, and dependability](ch34-storage-networks-dependability.md) *(extra)* | Data that survives failures, and data that travels |

### Part VII. Instruction-level parallelism

| | chapter | what it teaches |
|---|---|---|
| 35 | [Branch prediction](ch35-branch-prediction.md) | Guessing the direction of a branch, more than 95 times in 100 |
| 36 | [Out-of-order execution](ch36-out-of-order-execution.md) | Running instructions as soon as their inputs are ready |
| 37 | [Wide issue and its limits](ch37-wide-issue-and-its-limits.md) *(extra)* | How much parallelism is left, and what it costs |
| 38 | [Speculation attacks and secure hardware](ch38-speculation-security.md) | How guesses leak secrets, from Spectre to today's defenses |

### Part VIII. Parallelism

| | chapter | what it teaches |
|---|---|---|
| 39 | [Vectors](ch39-vectors.md) | One instruction for many numbers |
| 40 | [GPUs](ch40-gpus.md) *(extra)* | Thousands of threads for graphics and machine learning |
| 41 | [Threads, locks, and atomics](ch41-threads-locks-atomics.md) | Sharing memory between threads without losing updates |
| 42 | [Cache coherence](ch42-cache-coherence.md) | How several caches agree on one value |
| 43 | [Memory consistency](ch43-memory-consistency.md) | In which order other cores see your writes |
| 44 | [Multithreading and parallel performance](ch44-multithreading-and-parallel-performance.md) | Two threads on one core, and the limits of parallel speed |
| 45 | [Scalable synchronization and networks](ch45-scalable-synchronization-and-networks.md) *(extra)* | Locks and networks for dozens of cores |

### Part IX. Beyond one machine

| | chapter | what it teaches |
|---|---|---|
| 46 | [Accelerators and unconventional computers](ch46-accelerators-and-unconventional-computers.md) *(extra)* | Chips for one job, such as neural networks |
| 47 | [Warehouse-scale computers and simulation](ch47-warehouse-scale-computers-and-simulation.md) *(extra)* | A whole building as one computer, and how to simulate designs |

