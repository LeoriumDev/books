# Chapter 1. Introduction to computer systems and performance

A processor can do only a few simple things: add two numbers, compare them, copy a number from memory or to it. Everything a computer does is built from long sequences of such steps. This chapter follows one small C function down to the steps the processor carries out, and then asks the question that drives the rest of the book: how long do they take, and what decides that?

By the end of the chapter you should be able to:

- say what an instruction set is, and which parts of a computer may change without breaking a program;
- follow a short piece of RISC-V code through registers and memory, one instruction at a time;
- explain how the same 32 bits can be an instruction or a number;
- compute running time from the number of instructions, the cycles each one takes, and the clock rate;
- predict how much a program gains when only part of it is made faster;
- explain why processors stopped getting faster the easy way, and what replaced it;
- measure a program without fooling yourself.

You need the syntax of C: functions, loops, and arrays. Everything else starts from zero.

## 1.1 Layers of abstraction

### Interface and implementation

To drive a car you press a pedal. You do not need to know how the engine burns fuel, and if a mechanic replaces it with an electric motor, you drive the same way. The pedal is an **interface**: what a thing promises to do. The engine is an **implementation**: how it does it.

Computers are built this way many times over. Each layer uses the one below it through an interface and hides the details from the one above. This is **abstraction**. It lets one person think about one layer at a time, and it lets a layer be replaced as long as its interface stays the same.

<figure>
<img src="../figures/fig1-1.svg" width="660" alt="Eight layers from application down to transistors. The fifth, the instruction set architecture, is the boundary: the four layers above it are software and the three below it are hardware.">
<figcaption><b>Figure 1.1</b> The layers between a useful program and the physics of a chip. The instruction set is where software meets hardware.</figcaption>
</figure>

### The instruction set as a contract

An **instruction** is one basic operation that a processor can carry out, such as "add these two numbers". The **instruction set architecture** (ISA) is the interface between software and hardware. It fixes three things: which instructions exist, what each one does, and what a program can see of the machine while it runs. RISC-V, Arm, and x86-64 are three instruction sets. This book uses RISC-V, which is small, modern, and free for anyone to implement.

An ISA works like a contract. Software may rely on everything it says and on nothing else. Hardware may do anything inside, as long as every instruction has the promised effect. The internal design is called the **microarchitecture**. AMD and Intel sell processors with very different microarchitectures, and the same x86-64 program runs on both.

The contract does not say how long an instruction takes. That is why a new processor can run old programs faster.

**Computer architecture** is the design of these layers so that programs run efficiently on the technology of the day. **Computer organization** is how one particular machine is built inside.

### Check yourself

1. A company sells a new processor with the same ISA as its old one but twice the cache, a small fast memory inside the chip. Must programs be compiled again? What may change for the user?

<details><summary>Answer</summary>

1. No. The ISA is the same, so old programs give the same results. Only their speed may change, because the cache belongs to the microarchitecture.

</details>

## 1.2 Instructions and machine state

### The visible state

A program in RISC-V sees very little of the machine. For RV32I, the basic 32-bit version, there are three things:

- **Registers**: 32 storage cells inside the processor, named `x0` to `x31`. Each holds 32 bits. `x0` always holds 0. All arithmetic happens in registers.
- **Memory**: a long row of bytes. Each byte has a number, its **address**. Memory holds both the program and its data.
- The **program counter**, `pc`: the address of the current instruction.

Together these are the machine's **state**. Each instruction changes the state a little, and running a program means applying one instruction after another.

Registers also have second names that say how functions use them. `a0` to `a7` (which are `x10` to `x17`) carry a function's arguments, and `ra` (`x1`) holds the **return address**, the place to go back to when the function ends.

Addresses are written in hexadecimal, marked by `0x`. Chapter 2 explains that notation. Here, treat an address as a label and note only that counting up by 4 goes `0`, `4`, `8`, `c`, `10`.

### A function in seven instructions

This function exchanges two neighbors in an array:

```c
void swap(int v[], int k)
{
    int temp = v[k];
    v[k] = v[k + 1];
    v[k + 1] = temp;
}
```

A **compiler** translates it into instructions. GCC 15.1, asked to optimize for a 32-bit RISC-V machine, produces seven. Text like the first column of Table 1.1 is **assembly language**: one instruction per line, in a form people can read.

**Table 1.1** `swap` in RISC-V. On entry, `a0` holds the address of `v[0]`, and `a1` holds `k`.

| instruction | effect | in C |
|---|---|---|
| `slli a1,a1,2` | `a1` = `a1` shifted left by 2 bits, which is `a1` × 4 | `4 * k`, the distance to `v[k]` in bytes |
| `add a0,a0,a1` | `a0` = `a0` + `a1` | the address of `v[k]` |
| `lw a4,0(a0)` | `a4` = the word at address `a0` + 0 | `temp = v[k]` |
| `lw a5,4(a0)` | `a5` = the word at address `a0` + 4 | read `v[k + 1]` |
| `sw a4,4(a0)` | the word at address `a0` + 4 = `a4` | `v[k + 1] = temp` |
| `sw a5,0(a0)` | the word at address `a0` + 0 = `a5` | `v[k] =` the old `v[k + 1]` |
| `ret` | continue at the address in `ra` | return |

A **word** is 4 bytes, the size of an `int`. Elements of an `int` array therefore sit 4 bytes apart, which is why `k` is multiplied by 4. Shifting left by 2 does that for the same reason that writing two zeros after a decimal number multiplies it by 100: in binary, each place is worth twice the one to its right.

The instructions come in three kinds. `slli` and `add` *compute*, using registers only. `lw` (load word) *loads* from memory into a register, and `sw` (store word) *stores* a register into memory. `ret` *decides which instruction runs next*. Nearly every instruction in this book is one of these three kinds.

### A trace of the state

Figure 1.2 shows the machine just before `swap(v, 1)` begins, with `v` holding 10, 20, 30, 40.

<figure>
<img src="../figures/fig1-2.svg" width="640" alt="Left, the processor: pc holds 0x80000100, and of the registers x0 is 0, ra holds 0x80000010, a0 holds 0x80001000 and a1 holds 1. Right, memory: the instructions of swap from 0x80000100 and the array v from 0x80001000. pc points at the first instruction and a0 at v[0].">
<figcaption><b>Figure 1.2</b> The state before <code>swap(v, 1)</code>. Both arrows start from a register that holds an address: <code>pc</code> leads to the next instruction, <code>a0</code> to the array.</figcaption>
</figure>

**Table 1.2** The run of `swap(v, 1)`. Each row shows the one thing the instruction changed besides `pc`.

| `pc` | instruction | change |
|---|---|---|
| `0x80000100` | `slli a1,a1,2` | `a1` = 4 |
| `0x80000104` | `add a0,a0,a1` | `a0` = `0x80001004`, the address of `v[1]` |
| `0x80000108` | `lw a4,0(a0)` | `a4` = 20 |
| `0x8000010c` | `lw a5,4(a0)` | `a5` = 30 |
| `0x80000110` | `sw a4,4(a0)` | the word at `0x80001008` = 20 |
| `0x80000114` | `sw a5,0(a0)` | the word at `0x80001004` = 30 |
| `0x80000118` | `ret` | none; `pc` becomes `0x80000010`, the address in `ra` |

The array now holds 10, 30, 20, 40. The variable `temp` never existed in memory. The compiler kept it in register `a4`, because registers are the fastest storage there is.

### Check yourself

1. Follow `swap(v, 2)` with the same array. What do `a0`, `a4`, and `a5` hold when `ret` is reached, and what does the array hold?

<details><summary>Answer</summary>

1. `a0` = `0x80001008`, because 2 × 4 = 8 is added to it. `a4` = 30 and `a5` = 40. The array holds 10, 20, 40, 30.

</details>

## 1.3 Machine code and stored programs

### Machine code

The processor does not read the text `add a0,a0,a1`. It reads a number. A program called the **assembler** turns each line of assembly into **machine code**, and in RV32I every instruction is exactly 32 bits long. This one is

```text
0000 0000 1011 0101 0000 0101 0011 0011     or, in hexadecimal,  00b50533
```

Each hexadecimal digit stands for four bits. The 32 bits are divided into **fields**, each with one job.

<figure>
<img src="../figures/fig1-3.svg" width="660" alt="The 32 bits of add a0,a0,a1, from bit 31 to bit 0: funct7 0000000, rs2 01011 which is 11 and names a1, rs1 01010 which is 10 and names a0, funct3 000, rd 01010 which names a0, opcode 0110011.">
<figcaption><b>Figure 1.3</b> The fields of <code>add a0,a0,a1</code>. The small numbers count the bits from 31 on the left to 0 on the right. The shaded fields name registers.</figcaption>
</figure>

The three shaded fields hold register numbers: `rd` is the destination, and `rs1` and `rs2` are the sources. Five bits are enough for each, because $2^5 = 32$. The other fields say which operation to perform. Chapter 10 decodes every instruction this way.

An Arm processor uses different numbers for its instructions. A program compiled for RISC-V therefore means nothing to an Arm chip, even though both could have started from the same C file. Moving to another instruction set means compiling again.

### Programs as data

An instruction is a number, and memory holds numbers, so a program can sit in memory next to its data. This is the **stored-program** idea, written down in 1945 and used by nearly every computer since. Before it, giving the machine a new program meant replugging cables. After it, a new program is only new contents of memory, and one program can produce another, which is exactly what a compiler does.

The next program makes the idea visible. It runs on a simulated RISC-V machine with no operating system. It writes two instructions into an array as plain numbers and then calls the array as if it were a function:

```c
volatile uint32_t code[2] = {
    0x00150513,             /* addi a0,a0,1:  a0 = a0 + 1 */
    0x00008067              /* ret                        */
};
int (*f)(int) = (int (*)(int))code;   /* use the array as a function */

fence_i();                  /* the processor must reread its instructions */
printf("%d\n", f(5));
code[0] = 0x06450513;       /* addi a0,a0,100 */
fence_i();
printf("%d\n", f(5));
```

It prints 6 and then 105. Changing one number in an array changed what the program does. The number `0x00150513` is the instruction `addi a0,a0,1` when the processor reads it as an instruction, and the integer 1,377,555 when the program prints it. The bits do not say which they are. Only the way they are used does.

<div class="side">
**Sidenote.** The two odd details keep the experiment honest. `volatile` tells the compiler to perform every store into `code`; without it, GCC deleted the stores, because it saw nothing in C that reads them. `fence_i` runs the instruction `fence.i`, which makes the processor notice that its instructions have changed.
</div>

The same trick fails on a Mac: macOS stops the program as soon as it calls the array. An operating system marks each region of memory as code or data, and the processor refuses to run data. Otherwise an attacker who can write into your data could run any program there. Chapter 31 explains how that protection works.

### Check yourself

1. In `addi`, the constant sits in the top 12 bits. `0x00150513` adds 1, and `0x06450513` adds 100. What does `0x00750513` do?
2. Which tool turns C into assembly, and which turns assembly into numbers?

<details><summary>Answers</summary>

1. The top 12 bits are the first three hexadecimal digits, `007`. It adds 7 to `a0`.
2. The compiler, then the assembler.

</details>

## 1.4 Instruction execution

### Five steps

Think of a cook following a recipe: read the next line, work out what it asks for, do it, fetch something from the fridge if the line says so, and put the result on the counter. A processor treats each instruction the same way:

1. **Fetch**: read the instruction at the address in `pc`.
2. **Decode**: split it into fields, and read the source registers.
3. **Execute**: compute. For `add` this is the sum. For `lw` and `sw` it is the memory address.
4. **Memory**: loads read memory, and stores write it. Other instructions do nothing here.
5. **Write back**: put the result into the destination register.

Then `pc` moves on, usually by 4, and the next instruction begins.

What sets the pace is the **clock**, a signal that ticks at a steady rate. One tick is a **clock cycle**. The **clock rate** is the number of cycles per second: at 1 GHz there are $10^9$ of them, and each lasts 1 nanosecond (ns), a billionth of a second.

### Latency and throughput

The simplest processor finishes one instruction completely before it starts the next. Laundry shows why that is wasteful. Each load must be washed, dried, and folded. If you wait until the first load is folded before you wash the second, the washer stands idle most of the time.

<figure>
<img src="../figures/fig1-4.svg" width="640" alt="Four loads of laundry, each washed, dried and folded in three steps. One after another they take 12 steps. Overlapped, each load still takes 3 steps, but all four finish after 6.">
<figcaption><b>Figure 1.4</b> Four loads, washed (W), dried (D), and folded (F). Overlapping them does not make any single load faster, but all four are done in half the time.</figcaption>
</figure>

Two different measures of speed appear here. **Latency** is the time one task takes from start to finish: 3 steps in both pictures. **Throughput** is the number of tasks finished per unit of time. Overlapping leaves the latency alone and raises the throughput.

Processors do the same with the five steps. While one instruction is being executed, the next is being decoded, and a third is being fetched. This is **pipelining**, the subject of Chapter 23. Large processors go further and start several instructions in every cycle.

"Faster" can mean either measure, so ask which one is meant. A second checkout line at a shop doubles its throughput. It does nothing for the time the cashier needs for your own basket.

### Check yourself

1. Each load of laundry takes 3 steps of 30 minutes. How long do 10 loads take one after another, and how long overlapped?

<details><summary>Answer</summary>

1. One after another: 10 × 3 = 30 steps, 15 hours. Overlapped: the first load takes 3 steps, and each of the other 9 finishes one step later, so 12 steps, 6 hours.

</details>

## 1.5 The performance equation

### Instructions, CPI, and clock rate

Suppose a small program runs six instructions on a 1 GHz processor: four additions that take 1 cycle each and two loads that take 3 cycles each. That is 4 × 1 + 2 × 3 = 10 cycles, or 10 ns. On average, an instruction took 10 / 6 ≈ 1.67 cycles. This average is called **CPI**, cycles per instruction.

The same calculation works for every program:

$$\text{time} = \text{instructions} \times \text{CPI} \times \text{length of a cycle} = \frac{\text{instructions} \times \text{CPI}}{\text{clock rate}}.$$

This is the **performance equation**. Each factor has its own causes. The number of instructions depends on the program, the compiler, and the instruction set. The clock rate depends mostly on the chip's technology and on how much work the design puts into one cycle. CPI depends on the microarchitecture and on how the program uses memory.

To compare two designs, divide the old time by the new one. The result is the **speedup**. Suppose a new design raises the clock from 1 GHz to 1.5 GHz, but its CPI rises from 1.2 to 1.6. For a program of $10^9$ instructions:

- old time: $10^9 \times 1.2 / 10^9$ = 1.2 s;
- new time: $10^9 \times 1.6 / (1.5 \times 10^9)$ ≈ 1.07 s;
- speedup: 1.2 / 1.07 ≈ 1.125.

The clock is 50% faster, and the program only 12.5%. The rise in CPI took back most of the gain.

### The equation on a real machine

Processors count their own instructions and cycles. This function adds up an array of 4,096 integers:

```c
int sum(const int a[], int n)
{
    int s = 0;
    for (int i = 0; i < n; i++)
        s += a[i];
    return s;
}
```

Table 1.3 shows three builds of it on an Apple M3 Max with macOS, compiled with Apple clang 21. Your times will differ. The option `-O0` tells the compiler not to optimize. `-O1` and `-O2` ask for more and more effort.

**Table 1.3** One function, three builds. Instructions and time (ns) are per array element. All values are medians of nine runs.

| build | instructions | CPI | GHz | ns | MIPS |
|---|---|---|---|---|---|
| `-O0` | 16.0 | 0.190 | 3.76 | 0.806 | 19,900 |
| `-O1` | 4.00 | 0.252 | 3.99 | 0.253 | 15,800 |
| `-O2` | 0.507 | 0.231 | 3.92 | 0.0299 | 17,000 |

Multiply the first two columns and divide by the third, and you get the time: for `-O0`, 16.0 × 0.190 / 3.76 ≈ 0.81 ns.

Two values may look impossible. A CPI below 1 means that the processor finishes several instructions per cycle, about five in the first row. And `-O2` needs only half an instruction per element because it uses **vector instructions**, which add several pairs of numbers at once.

The `-O2` build is 27 times as fast as the `-O0` build on the same chip. Nearly all of that comes from the number of instructions, which fell by a factor of 32.

### Misleading measures

The last column shows **MIPS**, millions of instructions per second. It looks like a measure of speed, and it ranks the slowest build first. In the performance equation, the number of instructions cancels out of MIPS:

$$\text{MIPS} = \frac{\text{instructions}}{\text{time} \times 10^6} = \frac{\text{clock rate}}{\text{CPI} \times 10^6}.$$

So MIPS cannot see that a build runs too many instructions. Clock rate alone is worse, since it ignores two of the three factors. The only measure that cannot mislead in this way is the time a real program takes.

### Check yourself

1. A program runs $6 \times 10^9$ instructions at a CPI of 0.5 on a 3 GHz processor. How long does it take?
2. A better compiler cuts the instructions by 20%, but CPI rises from 0.5 to 0.55. What is the speedup?

<details><summary>Answers</summary>

1. $6 \times 10^9 \times 0.5 / (3 \times 10^9)$ = 1 s.
2. The time becomes 0.8 × (0.55 / 0.5) = 0.88 of the old time. The speedup is 1 / 0.88 ≈ 1.14.

</details>

## 1.6 Amdahl's law

A trip has one hour of highway and one hour of city traffic. A car twice as fast on the highway saves 30 minutes, so the trip takes 1.5 hours, not 1. Even an infinitely fast car cannot do better than the hour in the city.

Programs behave the same way. Take one that needs 100 seconds: 30 for setup that must run on one **core**, and 70 for work that can be divided among several. (A core is one complete processor. Today's chips hold many.)

**Table 1.4** A 100-second program with a 30-second part that cannot be divided.

| cores | setup | divided work | total | speedup |
|---|---|---|---|---|
| 1 | 30 s | 70 s | 100 s | 1 |
| 4 | 30 s | 17.5 s | 47.5 s | 2.1 |
| 16 | 30 s | 4.4 s | 34.4 s | 2.9 |
| no limit | 30 s | 0 s | 30 s | 3.3 |

For the general rule, let $p$ be the fraction of the *original time* that is made faster, and $s$ the factor by which it is made faster. The rest, $1 - p$, still takes as long as before. So

$$\text{speedup} = \frac{1}{(1 - p) + \dfrac{p}{s}}.$$

This is **Amdahl's law**. With $p = 0.7$ and $s = 4$, it gives 1 / (0.3 + 0.175) ≈ 2.1, as in the table. However large $s$ becomes, the speedup stays below $1/(1 - p)$.

<figure>
<img src="../figures/fig1-5.svg" width="620" alt="Speedup against the number of cores from 1 to 64. With 90 percent of the time parallel, the curve reaches 8.8 at 64 cores and can never pass 10. With 70 percent it reaches 3.2 and can never pass 3.3.">
<figcaption><b>Figure 1.5</b> Amdahl's law for two programs. Even when 90% of the time can be divided, 64 cores give a speedup of only 8.8.</figcaption>
</figure>

The law holds for every improvement, not only for more cores. Making 20% of a program ten times as fast gives 1 / (0.8 + 0.02) ≈ 1.22. Making 80% of it only twice as fast gives 1 / (0.2 + 0.4) ≈ 1.67. Hence a rule that runs through all of computer design: **make the common case fast**. To find the common case, measure, because $p$ is a share of the time and not of the source code. A loop of three lines can take 90% of a program's time.

### Check yourself

1. A photo app spends 40% of its time on filters. A new chip runs filters 8 times as fast. What is the overall speedup, and what is the most that any filter hardware could give?

<details><summary>Answer</summary>

1. 1 / (0.6 + 0.4/8) = 1 / 0.65 ≈ 1.54. The limit is 1 / 0.6 ≈ 1.67.

</details>

## 1.7 The memory hierarchy

### Size against speed

The book you are using lies open on your desk. The ones you used this week stand on a shelf. The rest are in the library across campus. You work quickly because most of what you need is on the desk.

Computer memory is arranged the same way, for a physical reason. In a larger memory a signal has farther to travel, so no memory can be both huge and as fast as a small one. A computer therefore combines several, in a **memory hierarchy**: registers, then **caches**, small fast memories that keep copies of recently used data, then main memory, then the storage drive.

Figure 1.6 measures this. The program walks through memory in random order, and each load must finish before the next can start, because each location holds the address of the next. The time per load is then the latency of memory.

<figure>
<img src="../figures/fig1-6.svg" width="640" alt="Time of one load against the amount of memory walked, both axes logarithmic. About 1 ns up to 128 KiB, 5 to 10 ns from 256 KiB to 8 MiB, then a climb to about 115 ns from 128 MiB on.">
<figcaption><b>Figure 1.6</b> The latency of one load on an Apple M3 Max, by how much memory the program walks through. While the data fits in the 128 KiB first-level cache, a load takes about 1 ns. When the data fits in no cache, it takes over 100 times as long.</figcaption>
</figure>

Such times are too short to imagine. Stretch them so that a load from the first-level cache takes one second:

**Table 1.5** Measured latencies, and the same times stretched.

| where the data is | latency | if the first row took 1 second |
|---|---|---|
| first-level cache | 1.0 ns | 1 second |
| second-level cache (1 MiB walked) | 6.0 ns | 6 seconds |
| main memory | about 115 ns | almost 2 minutes |
| storage drive (SSD), random read | about 76,000 ns | 21 hours |

The C code is the same in every row. Only the location of the data differs, and C never mentions it.

### Locality

Caches work because programs are predictable. Most programs show two kinds of **locality**:

- **Temporal locality**: data used now will probably be used again soon. A loop counter is used in every round.
- **Spatial locality**: data near the data used now will probably be used soon. A loop over an array visits neighbors.

Caches exploit both. They keep recent data, and they fetch memory in blocks, called **cache lines**. A line is 128 bytes on this chip, so loading one `int` brings 31 neighbors along. A program that uses the neighbors gets them almost for free. The lab measures how much that matters.

### Check yourself

1. A loop reads one million consecutive `int`s. How many 128-byte lines does it bring in? How many if it reads only every 32nd `int`?

<details><summary>Answer</summary>

1. 4,000,000 / 128 = 31,250 lines, assuming the array starts at the beginning of a line. The second loop touches the same 31,250 lines but uses only one `int` in each.

</details>

## 1.8 Technology trends

### Moore's law and Dennard scaling

In 1965 Gordon Moore observed that the number of components that could be put on a chip most cheaply was doubling every year. In 1975 he changed the rate to every two years. **Moore's law** is about cost and quantity. It says nothing about speed.

<div class="side">
**Sidenote.** You will often read that Moore said "every 18 months". Neither of his two papers does.
</div>

A second rule explains why more transistors also meant more speed. Each time a logic gate switches, it fills and empties a tiny store of electric charge, like a bucket. The power of a chip is

```math
P = \alpha\, C\, V^2 f.
```

Here $C$, the capacitance, is the size of the bucket. $V$, the voltage, is how full it is filled, and it counts twice. $f$ is the clock rate, how often it can be filled, and $\alpha$ is the fraction of gates that switch in a cycle.

In 1974 Robert Dennard showed what happens when every length on a chip, and the voltage too, shrinks to 0.7 of its old value. The bucket shrinks to 0.7. The clock can run 1/0.7 ≈ 1.4 times as fast, because smaller transistors switch sooner. The power of one gate becomes $0.7 \times 0.7^2 / 0.7 = 0.49$, and its area becomes $0.7^2 = 0.49$. Both halve, so the power per square millimeter stays the same. This is **Dennard scaling**. Every generation brought twice the transistors and a faster clock, with no extra heat.

It ended around 2004. To work at a lower voltage, a transistor must be made easier to switch on, and a transistor that switches on too easily never switches off completely. It leaks current all the time, like a dripping faucet. So the voltage could not keep falling. Leave $V$ unchanged in the calculation, and the power of a gate is $0.7 / 0.7 = 1$ while its area still halves. The heat per square millimeter then doubles with every generation. Chips had reached the **power wall**, and clock rates stopped climbing.

<figure>
<img src="../figures/fig1-7.svg" width="640" alt="Speed of one processor core relative to 1978, on a logarithmic scale: 22 percent a year to 1986, 52 percent to 2003, 23 percent to 2011, 12 percent to 2015 and 3.5 percent after that, reaching about 50,000.">
<figcaption><b>Figure 1.7</b> The speed of one core relative to a computer from 1978, computed from the yearly rates in Hennessy and Patterson's textbook. Each step up the axis is a factor of 10.</figcaption>
</figure>

### Parallelism and specialization

Designers still had more transistors every year. They now spend them on **parallelism**, doing several things at the same time.

**Table 1.6** Four kinds of parallelism.

| kind | what runs at the same time | chapter |
|---|---|---|
| instruction-level | several instructions of one program, inside one core | 23, 36 |
| data-level | one instruction applied to many numbers | 39 |
| thread-level | several parts of one program, on several cores | 41 |
| request-level | many independent requests, on many computers | 47 |

Only the first happens without the programmer's help. The others pay off only when the software is written for them, and Amdahl's law limits all four. A second answer is **specialization**: chips such as graphics processors and AI accelerators do fewer things and do them far more efficiently.

### The energy of an instruction

Why is specialization more efficient? Power is the limit, so look at energy. In 2014 Mark Horowitz published rough costs for the operations of a chip, in picojoules ($10^{-12}$ joule). They are for a 45 nm *process*. A process is a way of making chips, and it is named after a length in nanometers. A smaller number means a newer process with smaller transistors. *DRAM* is the kind of chip used for main memory.

**Table 1.7** Energy of some operations in a 45 nm process, after Horowitz.

| operation | energy |
|---|---|
| add two 32-bit integers | 0.1 pJ |
| multiply two 32-bit `float` numbers | 3.7 pJ |
| read 64 bits from a 32 KB cache | 20 pJ |
| read 64 bits from main memory (DRAM) | 1,300 to 2,600 pJ |
| a whole `add` instruction in a simple processor | about 70 pJ |

Compare the first line with the last. The addition itself is less than one part in 500. The rest goes into fetching the instruction, reading registers, and controlling the steps. A special chip for matrices fetches one instruction and then does thousands of additions with it, so this overhead almost disappears. Now compare the first line with the fourth. A trip to memory costs more than ten thousand additions. So the second rule for saving energy is to keep data close, in small memories. The absolute numbers are smaller in today's processes, but computing has improved faster than moving data, so both lessons have become stronger.

### Big cores or many cores

A designer has room for a fixed number of transistors. Is it better to build many small cores or a few big ones? A core with four times the transistors is not four times as fast. An old rule of thumb, called *Pollack's rule*, says about twice, the square root. In 2008 Mark Hill and Michael Marty combined it with Amdahl's law. Take a chip with room for 16 small cores, and a program of which 90% can be divided:

- 16 small cores: speedup 6.4;
- 8 cores of double size, each $\sqrt{2}$ times as fast: 6.7;
- 4 cores of size four, each twice as fast: 1 / (0.1/2 + 0.9/(4 × 2)) = 6.2;
- one core of size 16, four times as fast: 4.0.

The best choice is in the middle, because the part that cannot be divided needs one fast core. Even better is a mixture. Take one core of size four and 12 small ones. The big core runs the part that cannot be divided twice as fast. In the other part, all cores work together, as fast as 2 + 12 = 14 small ones. The speedup is 1 / (0.1/2 + 0.9/14) = 8.8. Phones and laptops are built like this today. The model leaves out a lot, for example memory and power, but it explains the shape of real chips.

### The cost of a chip

Chips are cut from a round slice of silicon, the *wafer*, and a single speck of dust can ruin one. If there are $D$ faults per square centimeter, the simplest model says that a chip of area $A$ works with the probability $e^{-DA}$, the **yield**. With $D = 0.1$, a chip of 1 cm² works in 90% of cases, and one of 7.8 cm² only in 46%.

So a large chip costs more than its area suggests. Several small chips in one package waste less. AMD compared the two for a server processor with 32 cores: one chip of 777 mm², or four of 213 mm² each. The four need 10% more silicon, for the connections between them. Still, the company put their cost at 0.59 of the single one. Our simple model gives 0.62. Such parts are called **chiplets**, and since then many large processors have been built this way. The price is that data between them travels farther, which costs time and energy.

### Six great ideas

What this chapter has covered can be put into six ideas. They return in every part of the book.

1. **Abstraction**: layers with fixed interfaces (Section 1.1).
2. **Moore's law**: design for the chips you will be able to build (1.8).
3. **Locality and the memory hierarchy**: keep what you use close (1.7).
4. **Parallelism**: do many things at once (1.4 and 1.8).
5. **Performance measurement and improvement**: measure, then fix the part that matters (1.5 and 1.6).
6. **Dependability through redundancy**: spare parts and spare bits let a system survive a failure.

The last one needs an example. A **parity bit** is one extra bit stored with each byte and chosen so that the number of 1s is even. The byte `10110010` has four 1s, so its parity bit is 0. If any one of the nine bits flips by accident, the count becomes odd, and the reader knows that something is wrong. It does not know which bit flipped. Repairing the error takes more spare bits, as Chapter 30 shows.

<div class="side">
**Sidenote.** Patterson and Hennessy's textbook lists seven great ideas. It counts pipelining, prediction, and "make the common case fast" separately, and its current edition drops Moore's law, which no longer holds at its old pace.
</div>

### Check yourself

1. The voltage and the clock rate of a chip are both lowered by 10%. By how much does the power fall?
2. The byte `11010110` is stored with a parity bit. What is the bit? Does the reader notice if two bits flip?

<details><summary>Answers</summary>

1. The power is multiplied by $0.9^2 \times 0.9 = 0.729$, so it falls by about 27%.
2. The byte has five 1s, so the parity bit is 1. Two flips leave the count even, so they go unnoticed.

</details>

## 1.9 Performance measurement

### Elapsed time and CPU time

A stopwatch and the processor can disagree about how long a program ran. **Elapsed time** runs from start to finish and includes waiting. **CPU time** counts only the time that cores spent working on the program, added over all cores.

**Table 1.8** The same arithmetic on one core and on four, and a program that only sleeps, on the same Mac.

| program | elapsed time | CPU time |
|---|---|---|
| one thread | 1.21 s | 1.21 s |
| divided among four threads | 0.33 s | 1.31 s |
| `sleep(1)` | 1.00 s | 0.00 s |

By elapsed time, the second program is 3.7 times as fast as the first. By CPU time, it is slightly slower. A person who waits for an answer cares about elapsed time. In any case, a report must say which clock it used.

### Tests deleted by the compiler

How long do a hundred million rounds of this loop take?

```c
double start = seconds();
unsigned sum = 0;
for (unsigned i = 0; i < 100000000; i++)
    sum += i * i % 7;
double end = seconds();
printf("%.3f s\n", end - start);
```

On the same Mac, without optimization, it prints about 0.09 s. With `-O2` it prints 0.000 s. The processor did not become infinitely fast. The compiler saw that `sum` is never used and removed the loop, as the C standard allows. When the program prints `sum` at the end, the same build takes 0.018 s.

So always use the result of the work you measure, and treat a time of zero as a warning.

### Repetition and the median

Run a program ten times and you get ten different times. Other programs interrupt it, and the chip changes its clock rate as it warms up. Nearly all such effects make a run slower, and now and then one makes it much slower. The average follows those few bad runs. The **median**, the middle value after sorting, does not. For the times 100, 101, 102, 104, and 180 ms, the median is 102 ms and the average is 117 ms.

A careful report gives the median, the number of runs, the smallest and largest values, the machine, and the compiler options.

### Summaries of many programs

A **benchmark** is a program used to measure speed. Machines are compared with whole collections of them, such as the SPEC suites, and people then want a single number. Suppose machine X takes 2 s and 20 s for two programs, and machine Y takes 4 s and 10 s. Relative to X, Y's times are 2.0 and 0.5: twice as slow on one, twice as fast on the other.

- The ordinary average of the ratios, 1.25, says that Y is slower. But measured relative to Y, X's ratios are 0.5 and 2.0, and the same average says that X is slower. The answer depends on which machine was chosen as the reference, so this average is useless.
- The **geometric mean** of the ratios, $\sqrt{2.0 \times 0.5} = 1$, says that they are equal, whichever machine is the reference. SPEC uses it for that reason.
- The total time is 22 s for X and 14 s for Y. If you really run each program once, Y is the better machine.

When you know what you will run, compare the total time. Use the geometric mean only when no particular mix of programs is known.

### Check yourself

1. A program computes for 3 s on one core and then waits 2 s for the network. A new version divides the computation evenly over 3 cores. Give the elapsed time and the CPU time of both versions.

<details><summary>Answer</summary>

1. Old: 5 s elapsed, 3 s of CPU time. New: 1 + 2 = 3 s elapsed, and still 3 s of CPU time.

</details>

## Summary

- A computer is built in layers. The instruction set is the contract between software and hardware, and everything below it may change.
- An RV32I program sees 32 registers, memory, and the program counter. Each instruction computes, loads, stores, or decides what runs next.
- Instructions are numbers in memory. The same bits are an instruction or an integer, depending on how they are used.
- Latency is the time for one task, and throughput is tasks per unit of time. Pipelining improves throughput.
- Time = instructions × CPI / clock rate. Any measure that leaves out a factor can rank machines wrongly.
- Amdahl's law: speedup = 1 / ((1 - *p*) + *p*/*s*). The part you do not improve sets the limit.
- A load can take 1 ns or over 100 ns, depending on where the data is. Locality makes caches work.
- Dennard scaling ended around 2004. Since then speed has come mainly from parallelism and specialization.
- Measure real programs, use their results, repeat the runs, and report the median and the kind of time.

This chapter leaves out the history of the first computers and Flynn's classes of parallel machines. The second belong to Chapter 39.

## Lab 1: A machine in 30 lines

**Goal.** Carry out the instructions of `swap` by hand, then write the function that carries them out for you. Finally, measure what the order of two loops costs. **Time:** about 45 minutes. **Files:** [lab-01.zip](https://leorium.com/arch/downloads/lab-01.zip). Unpack it, and open a terminal in its folder. This command builds your code and runs the tests:

```bash
sh run.sh
```

At the start, 3 of the 15 checks pass.

**Part 1. By hand (5 minutes).** The array `v` holds 10, 20, 30, 40 and starts at address 128. Before `swap(v, 2)` begins, `a0` = 128 and `a1` = 2. Go through Table 1.1 and write down every register and memory word that changes.

**Part 2. `step` (20 minutes).** The file `lab.h` describes a small machine: the program counter `pc`, the registers `x[0]` to `x[31]`, and 256 bytes of memory, stored as 64 words in `mem`. Complete the function `step` in `lab.c`, which carries out one instruction. `add` is done for you. *Hints:* addresses count bytes, and `mem` counts words. `ret` is a short way to write `jalr x0,0(ra)`: go to the address in `ra` and throw the return address away, since `x0` must stay 0. The last tests run all seven instructions of `swap` through your function.

**Part 3. Two loop orders (20 minutes).** `grid` is a table of 6,000 × 6,000 integers. Write `sum_by_rows`, which visits each row from left to right, and `sum_by_cols`, which visits each column from top to bottom. When the tests pass, *guess* how the two times compare. Then measure:

```bash
sh run.sh time
```

**Questions to answer afterward.** (a) Both functions perform 36 million additions. Which factor of the performance equation makes the difference, and why? Use the size of a row, 24,000 bytes, and the size of a cache line. (b) A program spends 60% of its time in `sum_by_cols`. You replace it with `sum_by_rows`. What is the speedup of the whole program, using your measured ratio?

<details><summary>Solution and answers (open after trying)</summary>

```c
#include "lab.h"

void step(struct insn i)
{
    uint32_t a = x[i.rs1], b = x[i.rs2];
    uint32_t next = pc + 4;

    switch (i.op) {
    case ADD:  x[i.rd] = a + b;              break;
    case SLLI: x[i.rd] = a << i.imm;         break;
    case LW:   x[i.rd] = mem[(a + i.imm) / 4]; break;
    case SW:   mem[(a + i.imm) / 4] = b;     break;
    case JALR: x[i.rd] = pc + 4; next = a + i.imm; break;
    }
    x[0] = 0;
    pc = next;
}

int sum_by_rows(void)
{
    int s = 0;
    for (int r = 0; r < N; r++)
        for (int c = 0; c < N; c++)
            s += grid[r][c];
    return s;
}

int sum_by_cols(void)
{
    int s = 0;
    for (int c = 0; c < N; c++)
        for (int r = 0; r < N; r++)
            s += grid[r][c];
    return s;
}

```

Part 1: `a1` = 8, `a0` = 136, `a4` = 30, `a5` = 40. Then the word at address 140 becomes 30, and the word at 136 becomes 40. The array is 10, 20, 40, 30.

(a) Mostly CPI. By rows, one cache line serves 32 consecutive additions. By columns, neighboring additions are 24,000 bytes apart, so each one needs a different line, and the processor waits for memory. On an M3 Max, CPI was 0.36 by rows and 3.5 by columns. The number of instructions per addition differs too, 0.5 against 2.4, because the compiler used vector instructions only where the numbers sit next to each other. So a time ratio of about 47 is expected, and we measured between 41 and 52 in different runs. (b) With a ratio of 40: 1 / (0.4 + 0.6/40) ≈ 2.4. The limit is 1 / 0.4 = 2.5, so an even better loop would hardly help.

</details>

## Quiz 1

Allow 50 minutes, on paper, with a calculator. Questions 9 to 12 are of the kind that a graduate course asks.

1. True or false, with a reason: (a) Two processors with the same ISA run the same program in the same time. (b) A program compiled for RISC-V runs on an Arm processor if both are 32-bit machines. (c) Moore's law says that processors double in speed every two years.

2. A function receives the address of `int v[5]` = {5, 6, 7, 8, 9} in `a0` and `k` = 1 in `a1`. What does the array hold at the end? Write the function in C.

    ```text
    slli a1,a1,2
    add  a0,a0,a1
    lw   a5,8(a0)
    sw   a5,0(a0)
    ret
    ```

3. The word `0x00150513` is `addi a0,a0,1`. (a) Write the word for `addi a0,a0,7`. (b) A program loads the word `0x00150513` with `lw`. What does it get, an instruction or a number?

4. Machine P runs a program in $8 \times 10^9$ instructions with a CPI of 0.8. Machine Q has another instruction set and needs $5 \times 10^9$ instructions with a CPI of 1.2. Both run at 4 GHz. Compute the time and the MIPS of each. Which machine is faster?

5. A program takes 200 s on one core, and 40 s of that cannot be divided. What are the time and the speedup on 16 cores? What is the largest possible speedup?

6. Each instruction needs five steps of 1 ns. How long do 100 instructions take if each finishes before the next starts, and how long if a new one starts every nanosecond? What are the latency and the long-run throughput in the second case?

7. A task takes a fixed number of cycles. The voltage and the clock rate are both reduced to 80%. By what factors do the power, the time, and the energy (power × time) change? Count only the power of switching.

8. A classmate reports: "My new loop is infinitely fast: 0.000 s, and I ran it once." Name two mistakes, and say how to fix each.

9. A task consists of 1,000 additions of 32-bit numbers. Each needs one new number from memory and one instruction of 70 pJ. Use Table 1.7 with 1,300 pJ for 64 bits from memory, which are two numbers. From the cache, each number is read on its own, and each such read costs the full 20 pJ. (a) How much energy does the task need if all numbers come from memory, and which share goes into the additions themselves? (b) How much if all of them are already in the cache? (c) A special circuit needs no instructions. By which factor does it reduce the energy in each case? What follows?

10. A chip has room for 64 small cores. A core of size *r* is $\sqrt{r}$ times as fast. A program can be divided to 95%. Compare 64 cores of size 1, 16 of size 4, 4 of size 16, and a mixture of one core of size 16 with 48 of size 1, where all cores work together on the part that can be divided.

11. A wafer costs $10,000 and has 600 cm² of usable area. $D$ = 0.1 per cm². Compare the cost of one working chip of 6 cm² with the cost of four working chips of 1.6 cm² each. What must the package with four chips not cost more than, so that it is worth it? What does this comparison leave out?

12. An advertisement says: "Our new processor is 3 times as fast and saves 40% of the energy." The small print says: "measured with video encoding, compared with our model of 2019". List at least four questions that you must ask before you buy 1,000 of them for a web service.

<details><summary>Answers</summary>

1. All false. (a) The ISA fixes results, not times. (b) The two instruction sets use different numbers for their instructions. (c) It is about the number of components on a chip, not about speed.

2. `a0` becomes the address of `v[1]`. The word 8 bytes further, `v[3]` = 8, is loaded and stored into `v[1]`. The array holds 5, 8, 7, 8, 9.

    ```c
    void f(int v[], int k) { v[k] = v[k + 2]; }
    ```

3. (a) The constant is in the top 12 bits, so the word is `0x00750513`. (b) `lw` only copies 32 bits into a register. If the program then adds or prints them, they are the number 1,377,555. They are an instruction only when the processor fetches them through `pc`.

4. P: $8 \times 10^9 \times 0.8 / (4 \times 10^9)$ = 1.6 s, and 4,000 / 0.8 = 5,000 MIPS. Q: $5 \times 10^9 \times 1.2 / (4 \times 10^9)$ = 1.5 s, and 4,000 / 1.2 ≈ 3,333 MIPS. Q is faster, although its MIPS is lower.

5. 40 + 160/16 = 50 s, a speedup of 4. The limit is 200 / 40 = 5.

6. One after another: 100 × 5 = 500 ns. Overlapped: 5 + 99 = 104 ns. The latency is still 5 ns, and the throughput is one instruction per nanosecond, $10^9$ per second.

7. Power: $0.8^2 \times 0.8 = 0.512$. Time: 1 / 0.8 = 1.25. Energy: 0.512 × 1.25 = 0.64. The task takes 25% longer and uses 36% less energy.

8. The result was probably never used, so the compiler removed the loop. Print the result or use it in some other way. And one run proves little, so repeat it and report the median.

9. (a) For each addition: 650 pJ for the number, 70 for the instruction, 0.1 for the calculation, together 720 pJ, so 0.72 µJ for 1,000. The additions are 0.014% of it. (b) 20 + 70 + 0.1 = 90 pJ each, 0.09 µJ in total, 8 times less. (c) From memory: 720 / 650 = 1.1. From the cache: 90 / 20 = 4.5. A special circuit is of little use if it must fetch everything from memory. So AI chips have large memories on the chip and use each number many times.

10. With $f = 0.95$: 64 small ones: 1 / (0.05 + 0.95/64) = 15.4. 16 of size 4: each is 2 times as fast, 1 / (0.05/2 + 0.95/32) = 18.3. 4 of size 16: 1 / (0.05/4 + 0.95/16) = 13.9. The mixture: 1 / (0.05/4 + 0.95/(4 + 48)) = 32.5. The mixture wins clearly, but its software has to put the right work on the right core.

11. 6 cm²: 100 per wafer, yield $e^{-0.6}$ = 0.55, so 55 work and each costs $182. 1.6 cm²: 375 per wafer, yield $e^{-0.16}$ = 0.85, so 320 work, $31 each, and four cost $125. The more complicated package may cost $57 more. Left out: designing one small chip is cheaper than one large one, and it can be used in several products; chips with one faulty core can be sold as a smaller model; but the connections cost power and time, and the edge of the round wafer wastes less with small chips.

12. For example: Is video encoding similar to our service, or does the chip have a special circuit for it? Which model of 2019, and what do competitors offer today? Is "3 times" for one core or for all, and at which clock rate and power? Is the energy for the same task or per second? Was the whole system measured, with memory? Which compiler and options? The most useful answer comes from running your own service on one machine and comparing cost per request.

If you missed question 1, reread Sections 1.1, 1.3, and 1.8. For 2, reread 1.2; for 3, 1.3; for 4, 1.5; for 5, 1.6; for 6, 1.4; for 7, 1.8; for 8, 1.9; and for 9 to 12, 1.8 again.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| abstraction, interface | 抽象化、介面 | cycles per instruction (CPI) | 每指令週期數 |
| instruction set architecture (ISA) | 指令集架構 | speedup | 加速比 |
| microarchitecture | 微架構 | Amdahl's law | 阿姆達爾定律 |
| register | 暫存器 | core | 核心 |
| program counter | 程式計數器 | memory hierarchy, cache | 記憶體階層、快取 |
| compiler, assembler | 編譯器、組譯器 | cache line | 快取行 |
| assembly language, machine code | 組合語言、機器碼 | temporal, spatial locality | 時間、空間局部性 |
| stored program | 儲存程式 | parallelism | 平行性 |
| clock cycle, clock rate | 時脈週期、時脈頻率 | power wall | 功耗牆 |
| pipelining | 管線化 | parity bit | 同位位元 |
| latency, throughput | 延遲、吞吐量 | benchmark, median | 基準測試程式、中位數 |

## References

1. John L. Hennessy and David A. Patterson, *Computer Architecture: A Quantitative Approach*, 6th ed., Morgan Kaufmann, 2019. Section 1.1, "Introduction", pp. 2–6; Section 1.8, "Measuring, Reporting, and Summarizing Performance", pp. 39–47; Section 1.9, "Quantitative Principles of Computer Design", pp. 48–55. Section 1.1 gives the yearly rates of Figure 1.7 and the end of Dennard scaling. Sections 1.8 and 1.9 are the source for the performance equation, the rule about the common case, and Amdahl's law.
2. David A. Patterson and John L. Hennessy, *Computer Organization and Design: The Hardware/Software Interface*, RISC-V Edition, 2nd ed., Morgan Kaufmann, 2021. Section 1.2, "Seven Great Ideas in Computer Architecture", pp. 10–12; Section 1.11, "Fallacies and Pitfalls", pp. 50–53. The second includes the pitfall about MIPS. The function `swap` is the example of Section 1.3, "Below Your Program", Figure 1.4, p. 15. Section 4.6, "An Overview of Pipelining", p. 284: the laundry.
3. RISC-V International, *The RISC-V Instruction Set Manual, Volume I: Unprivileged Architecture*, version 20260120, 2026. Chapter 2, "RV32I Base Integer Instruction Set", pp. 23–39: the state of the machine and the instruction fields.
4. ISO/IEC 9899:2024, *Programming Languages: C* (C23), cited from the draft N3220. Clause 5.1.2.4, "Program semantics": the compiler may skip work whose result is not used.
5. Gordon E. Moore, "Cramming More Components onto Integrated Circuits", *Electronics*, April 19, 1965, pp. 114–117.
6. Gordon E. Moore, "Progress in Digital Integrated Electronics", *Technical Digest, International Electron Devices Meeting*, IEEE, 1975, pp. 11–13.
7. Robert H. Dennard, Fritz H. Gaensslen, Hwa-Nien Yu, V. Leo Rideout, Ernest Bassous, and Andre R. LeBlanc, "Design of Ion-Implanted MOSFET's with Very Small Physical Dimensions", *IEEE Journal of Solid-State Circuits* 9(5), 1974, pp. 256–268. [doi:10.1109/jssc.1974.1050511](https://doi.org/10.1109/jssc.1974.1050511).
8. John von Neumann, "First Draft of a Report on the EDVAC", 1945. Reprinted in *IEEE Annals of the History of Computing* 15(4), 1993, pp. 27–75. [doi:10.1109/85.238389](https://doi.org/10.1109/85.238389). The stored-program idea written down.
9. Mark Horowitz, "1.1 Computing's Energy Problem (and What We Can Do About It)", *ISSCC 2014*, pp. 10–14. [doi:10.1109/isscc.2014.6757323](https://doi.org/10.1109/isscc.2014.6757323). The source of Table 1.7. Worth reading in full.
10. Mark D. Hill and Michael R. Marty, "Amdahl's Law in the Multicore Era", *Computer* 41(7), 2008, pp. 33–38. [doi:10.1109/mc.2008.209](https://doi.org/10.1109/mc.2008.209). Worth reading in full. It is short and can be recalculated by hand.
11. Samuel Naffziger and others, "Pioneering Chiplet Technology and Design for the AMD EPYC and Ryzen Processor Families", *ISCA 2021*, pp. 57–70. [doi:10.1109/isca52012.2021.00014](https://doi.org/10.1109/isca52012.2021.00014). Worth reading in full. It describes the decision of one company. Its cost figure is the company's own estimate, not a price.
12. Dan Garcia and others, UC Berkeley CS 61C, ["Great Ideas in Computer Architecture"](https://cs61c.org), course introduction lecture, slide "6 Great Ideas in Computer Architecture". The source of the six ideas.
