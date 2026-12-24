# Chapter 8. Registers, arithmetic, and memory

In Chapter 1 you followed seven RISC-V instructions through a small machine. This chapter gives you most of the vocabulary: the registers, the instructions that calculate, and the ones that move data to and from memory. It also asks why the instruction set looks the way it does, a question that chip companies still argue about. RV32I, the basic 32-bit version of RISC-V, has 40 instructions. After this chapter you will know 29 of them. Eight more, the branches and jumps, are the subject of Chapter 9, and the last three wait until Chapter 12 and the chapters on parallelism.

The aim is to read compiled code without fear, and to write short routines yourself.

By the end of the chapter you should be able to:

- say what a RISC instruction set leaves out, and why;
- translate C expressions into RISC-V instructions, and back;
- build any 32-bit constant, and explain why it sometimes takes two instructions;
- choose the right load or store for a C type, and predict what it puts into a register;
- compute addresses of array elements and structure members;
- write small routines that need no branch;
- explain why instruction sets became complex, and judge a new instruction with numbers;
- compare compiled code for three instruction sets, and name the price of RISC-V's main design decisions.

You need Chapter 1 (registers, `pc`, loads, stores), Chapter 2 (two's complement, extension, shifts, masks), and Chapter 3 (byte order, arrays, structures).

## 8.1 Instruction set styles

### The contract

An **instruction set architecture** (ISA) is a contract. It says which instructions exist, what each one does to the registers and to memory, and nothing about how or how fast. The registers, the `pc`, and the memory as a program sees them are the **architectural state**. Everything behind it, such as the length of the pipeline or the size of the caches, is the **microarchitecture**, and it may change with every new chip.

The contract is worth a lot of money. A program that was compiled for x86 in 1995 still runs on a processor from this year. So an ISA can be extended, but almost nothing can ever be removed. A mistake in a microarchitecture lives for three years. A mistake in an ISA may live for fifty. Keep this in mind when you judge a design: the question is not only what helps today's chip, but also what the next twenty chips must carry along.

### Complex and reduced instruction sets

Compare how two instruction sets add a register to a number in memory:

```text
x86-64:    add  dword ptr [rdi + 4*rax], edx

RISC-V:    slli t0, a1, 2       # 4 * index
           add  t0, a0, t0      # address of the element
           lw   t1, 0(t0)       # load it
           add  t1, t1, a2      # add
           sw   t1, 0(t0)       # store it back
```

The x86 instruction computes an address, loads, adds, and stores. The RISC-V instructions each do one of these things. x86 is called a **complex instruction set computer** (CISC), and RISC-V a **reduced instruction set computer** (RISC).

**Table 8.1** What most RISC designs have in common, after a list by John Mashey.

| rule | why it helps the hardware |
|---|---|
| all instructions have the same length, or very few lengths | the next instruction is easy to find |
| only loads and stores access memory | every instruction needs at most one data access |
| few ways to form a memory address | the address is ready after one addition |
| many registers, usually 32 | fewer trips to memory |

An instruction set in which only loads and stores touch memory is called a **load-store architecture**. The alternatives have shorter code for one statement. For `C = A + B`, a **stack** machine executes `push A`, `push B`, `add`, `pop C`, and only the memory operations name anything. An **accumulator** machine has one implied register: `load A`, `add B`, `store C`. In a **register-memory** machine such as x86, one operand of a calculation may be in memory. Load-store code needs four instructions that name their registers, but then `A` and `B` stay in registers and can be used again.

### Why instructions became complex

In the 1960s and 1970s, complex instructions were the sensible choice, for three reasons.

The first is how processors were built. A processor has a **datapath**, the registers and circuits that calculate, and a **control** that tells the datapath what to do in each cycle. Designing the control with gates was difficult and full of errors. In 1951, Maurice Wilkes proposed to store it as a table instead. Each row, a **microinstruction**, holds the control signals for one cycle. An instruction of the ISA is then a small program of such rows, its **microcode**. For "add a register to memory", the rows might be:

**Table 8.2** The microcode of one complex instruction, simplified.

| cycle | the datapath does |
|---|---|
| 1 | compute the address |
| 2 | read memory |
| 3 | add |
| 4 | write memory |
| 5 | go to the next instruction |

With this method, a new instruction costs only a few more rows in a table. The same ISA can also run on very different machines: IBM's System/360 family of 1964 had models with datapaths from 8 to 64 bits. All but the fastest were microcoded, each with its own microcode, and all ran the same programs.

The second reason is memory. It was slow and expensive, so an instruction that did more work per byte saved time and money. The third is people. Much code was written by hand, and an instruction that looked like a line of a high-level language seemed helpful. The VAX of 1977 even had an instruction that evaluated a polynomial.

### The case against complexity

By the end of the 1970s, two of the three reasons were gone. Memory had become cheaper, and small fast caches held the code that was used most. And compilers now wrote most of the code. Researchers at IBM, Berkeley, and Stanford measured what those compilers used. In one study of an IBM 360 compiler, 10 instructions made up 80% of all executed instructions, and 30 made up 99%. The rest of a large instruction set was almost never used.

You could say: then the rare instructions do no harm. George Radin of IBM's 801 project showed why they do. The clock cycle must be long enough for the slowest path in the processor. Suppose this path has 10 levels of gates, and a complex instruction needs one more. Then *every* cycle becomes 11/10 as long, also for programs that never use the new instruction. If it saves a fraction *s* of the cycles, the new time is $1.1 \times (1 - s)$ of the old one. That is an improvement only if

```math
s > 1 - \frac{1}{1.1} \approx 9.1\%.
```

An instruction that saves 5% of the cycles, which sounds good, makes the machine 4.5% *slower*. Figure 8.1 shows this case. This is the most useful idea of the section. A feature is paid for by all instructions, and must earn that back.

<figure>
<img src="../figures/fig8-1.svg" width="680" alt="Three rows of clock cycles, drawn to scale. Without the new instruction: 20 cycles of 10 gate levels, together 200. With an instruction that saves 1 of 20 cycles: 19 cycles of 11 levels, together 209, which is 4.5% slower. With an instruction that saves 2 of 20 cycles: 18 cycles of 11 levels, together 198, which is 1% faster.">
<figcaption><b>Figure 8.1</b> The clock cycles of one program, to scale. One gate level more in every cycle costs 10%, so an instruction must save more than 9.1% of the cycles.</figcaption>
</figure>

So the RISC designers left out what compilers did not use, ran the simple instructions directly without microcode, and used the freed area for more registers and a cache.

### Fair comparisons

Did it work? Remember the performance equation of Section 1.5: time is the number of instructions, times the cycles per instruction (CPI), times the cycle time. RISC makes the first factor worse and hopes to win more in the second.

In 1991, Dileep Bhandarkar and Douglas Clark of DEC, the maker of the VAX, compared their own VAX 8700 with a MIPS M/2000, a RISC machine. Both had a similar organization, although the technology and the price were very different, and the authors assumed the same cycle time. Over nine programs, the geometric means were:

- the MIPS executed 2.17 times as many instructions;
- the VAX needed 5.77 times as many cycles per instruction.

So the VAX needed 5.77 / 2.17 = 2.66 times as many cycles for the same work.

<figure>
<img src="../figures/fig8-2.svg" width="620" alt="Two rectangles on one scale. MIPS: 2.17 wide and 1.7 high. VAX: 1 wide and 9.9 high. The area of the VAX is 2.66 times as large.">
<figcaption><b>Figure 8.2</b> The same program on both machines. The width is the number of instructions and the height the CPI, so the area is the number of cycles. Both CPIs are means that the study measured.</figcaption>
</figure>

Read such a study with care. The authors themselves say that they compared not two instruction sets, but two combinations of an instruction set, a compiler, and an implementation. When you see a claim such as "ISA A is 20% faster than B", ask four questions: which compilers, which chips, which programs, and what was held equal?

### What happened next

If RISC was 2.66 times better, why did x86 survive? Since the middle of the 1990s, x86 processors translate each instruction into simple internal operations, **micro-operations**, and run those like a RISC machine. The decoder that does this costs area and energy, but its share shrank as the rest of the chip grew. And the huge market for PCs paid for large design teams and the best factories.

In 2013, Blem, Menon, and Sankaralingam measured Arm and x86 chips with the same programs. They found that the differences in speed and energy came from the goals for which each chip was designed, not from the ISA. This is the common view today, with two reservations. Finding the starts of x86 instructions, which take 1 to 15 bytes, makes it harder to decode many of them in one cycle. And small processors have no large budget in which a decoder can hide.

The ISA still decides other things: who may build a chip, and which software runs on it. That is where industry has moved.

- **Arm** licenses its ISA and its processor designs. This let phone makers, then Apple (2020, for the Mac), and cloud companies design their own chips. Amazon says that its Arm-based Graviton processors made up more than half of the new processor capacity in its cloud for three years in a row.
- **RISC-V** needs no license. Its first large success is not the main processor, but the small ones inside other chips. NVIDIA replaced its own control processors with RISC-V cores, 10 to 40 per chip, and added more than 20 extensions of its own. At a conference in 2024, the number shipped in that year was estimated at one billion.
- **Changing** an ISA is possible if old programs can be translated. Apple's Rosetta 2 turns x86 code into Arm code when a program is installed or started.

### The base and its extensions

RISC-V began in 2010 at Berkeley, for teaching and research. Today it is an open standard. It is a small **base** plus optional **extensions**. The name of a processor's instruction set lists them.

**Table 8.3** Letters in RISC-V names.

| part | meaning |
|---|---|
| RV32I, RV64I | the base, with 32-bit or 64-bit integer registers |
| M | multiplication and division (Chapter 11) |
| A | atomic operations, for several cores (Chapter 41) |
| F, D | binary32 and binary64 (Chapter 5) |
| C | compressed 2-byte instructions (Chapter 10) |
| V | vectors (Chapter 39) |
| G | short for IMAFD plus Zicsr and Zifencei |

RV32IMC, for example, is a 32-bit processor with multiplication and compressed instructions, typical of a small controller. Many longer names begin with Z, such as Zba, which adds instructions for addresses.

Options have a price. A program for RV64GC runs on every chip that has at least these extensions, but it cannot use what the better chips offer. If every chip has another set, a company that sells programs must build for the smallest one or ship many versions. RISC-V's answer is a **profile**: a list of extensions that all chips of a class must have. RVA23, approved in October 2024, is the one for processors that run a full operating system. It requires, among others, vectors, the bit instructions of Chapter 11, and support for virtual machines. A small controller ignores profiles, since its maker compiles all the software for exactly that chip.

### Check yourself

1. Which rows of Table 8.1 does the x86 instruction at the start of this section break?
2. Program A runs in 5 million RISC-V instructions and 4 million x86 instructions. Can you say which processor is faster?
3. A processor has 20 levels of gates in its cycle. A new instruction adds one level and saves 4% of the cycles. Is it worth it? From which saving on?
4. Which of these belong to the ISA, and which to the microarchitecture: the number of registers, the size of the cache, the time of a multiplication, the order of the bytes in memory?

<details><summary>Answers</summary>

1. It accesses memory twice, for a load and a store, in an instruction that also calculates, and its address needs a shift and an addition. x86 instructions also differ in length, from 1 to 15 bytes.
2. No. You also need the cycles per instruction and the clock rate of both.
3. No: 21/20 × 0.96 = 1.008, slightly slower. The saving must be more than 1 - 20/21 = 4.8%.
4. The registers and the byte order belong to the ISA, because a program can see them in its results. The other two change only the time.

</details>

## 8.2 Registers

RV32I has 32 integer registers of 32 bits, `x0` to `x31`, and the program counter `pc`. In assembly language you normally use their other names, which say what each register is for by agreement.

**Table 8.4** The integer registers.

| register | name | use |
|---|---|---|
| `x0` | `zero` | always 0 |
| `x1` | `ra` | return address |
| `x2` | `sp` | stack pointer |
| `x3`, `x4` | `gp`, `tp` | global pointer, thread pointer |
| `x5` to `x7`, `x28` to `x31` | `t0` to `t6` | temporary values |
| `x8`, `x9`, `x18` to `x27` | `s0` to `s11` | saved values |
| `x10` to `x17` | `a0` to `a7` | arguments. `a0` and `a1` also carry results |

The hardware treats `x1` to `x31` alike. The names are a convention, part of the ABI. Chapter 9 explains it fully. Until then, one rule is enough: a function receives its arguments in `a0`, `a1`, and so on, returns its result in `a0`, may change the `a` and `t` registers, and must leave all others alone.

**Register `x0` is special.** Reading it gives 0, and writing to it has no effect. So RISC-V needs no separate instructions for many common jobs. `add a0,a1,x0` copies a register. `sub a0,x0,a1` negates one. `sw x0,0(a0)` stores a zero without loading a constant first.

Registers have no type. The same 32 bits can be a signed number, an unsigned number, four characters, or an address. Only the *instruction* chooses an interpretation, and that is why some instructions come in a signed and an unsigned version.

Why 32 registers, and not 8 or 256? With more registers, the compiler needs fewer loads and stores. A cipher that works with 16 values at once (ChaCha20) executes 21% more instructions if it has only 16 registers, because values must move to memory and back. But each instruction must name up to three registers. Naming one of 32 takes 5 bits, so three names use 15 of the 32 bits of an instruction. With 256 registers, they would use 24, and too few would be left for everything else (Figure 8.3). A larger set of registers is also slower to access. And when the operating system changes from one program to another, it must save and load all of them.

<figure>
<img src="../figures/fig8-3.svg" width="680" alt="Three rows of 32 bits. With 8 registers, three names take 9 bits and 23 are left. With 32 registers, they take 15 bits and 17 are left. With 256 registers, they take 24 bits and 8 are left.">
<figcaption><b>Figure 8.3</b> The names of three registers in an instruction of 32 bits. With 256 registers, only 8 bits would be left for the operation and the constant.</figcaption>
</figure>

There is a small version of the base, RV32E, with only 16 registers. It is meant for the smallest controllers, where the registers can take a large part of the processor's area.

The number that programs *see* is not the number that a fast processor *has*. A large core contains a few hundred physical registers and assigns them to the 32 names while the program runs. Chapter 36 explains why. The names are part of the contract, and the physical registers are not.

### Check yourself

1. Write one instruction that sets `t0` to 0, and one that does nothing at all.
2. `a0` holds `0xFFFFFFFF`. Is its value -1 or 4,294,967,295?

<details><summary>Answers</summary>

1. For example `add t0,x0,x0` and `add x0,x0,x0`. (The next section shows the usual forms.)
2. Either. The register holds 32 ones. The instruction that uses it decides.

</details>

## 8.3 Arithmetic and logic

### Instructions with three registers

The ten instructions of this group read two registers and write one. The destination comes first: `sub a0,a1,a2` means `a0 = a1 - a2`. (All instructions of RISC-V, also those of later chapters, are in [Appendix B](appB-risc-v-instructions.md). There you can search for one and see its bits.)

**Table 8.5** Register operations. `rs1` and `rs2` are the sources.

| instruction | result | notes |
|---|---|---|
| `add`, `sub` | `rs1 + rs2`, `rs1 - rs2` | wrap around, modulo $2^{32}$ |
| `and`, `or`, `xor` | bit by bit | |
| `sll` | `rs1` shifted left | by `rs2` |
| `srl`, `sra` | `rs1` shifted right | logical, arithmetic |
| `slt`, `sltu` | 1 if `rs1 < rs2`, else 0 | signed, unsigned |

`add` and `sub` need only one version each, since two's complement addition is the same for signed and unsigned numbers. Right shifts and comparisons need two, because there the sign matters.

A longer expression is broken into steps, with a register for each intermediate result. For `int expr(int g, int h, int i, int j) { return (g + h) - (i + j); }`, GCC 15 produces at `-O2`:

```text
add a0,a0,a1        # g + h
add a2,a2,a3        # i + j
sub a0,a0,a2
ret
```

All three shifts use only the lowest 5 bits of `rs2`.

### Immediates

A constant inside an instruction is called an **immediate**. Nine instructions take one in place of `rs2`: `addi`, `andi`, `ori`, `xori`, `slti`, `sltiu`, `slli`, `srli`, and `srai`. So `x + 100` is `addi a0,a0,100`.

There are 12 bits for the immediate, in two's complement, so it can be -2048 to 2047. The hardware sign-extends it to 32 bits. (For the three shifts it is 0 to 31.) `sltiu` also sign-extends first and only then compares without signs, so `sltiu a0,a1,-1` compares with 4,294,967,295. There is no `subi`, since `addi` with a negative number does the same: `x - 100` is `addi a0,a0,-100`.

A shift and a mask from Chapter 2 now take one instruction each. `(x >> 5) & 31` becomes

```text
srli a0,a0,5
andi a0,a0,31
```

### Pseudo-instructions

Some useful operations are special cases of others. The assembler accepts short names for them, called **pseudo-instructions**, and replaces each with a real one.

**Table 8.6** Common pseudo-instructions.

| you write | the assembler produces | meaning |
|---|---|---|
| `mv a0,a1` | `addi a0,a1,0` | copy |
| `li a0,5` | `addi a0,x0,5` | load a constant |
| `neg a0,a1` | `sub a0,x0,a1` | negate |
| `not a0,a1` | `xori a0,a1,-1` | invert all bits |
| `seqz a0,a1` | `sltiu a0,a1,1` | 1 if `a1` is zero |
| `snez a0,a1` | `sltu a0,x0,a1` | 1 if `a1` is not zero |
| `nop` | `addi x0,x0,0` | do nothing |

Work out `seqz`: the only unsigned number below 1 is 0. And `not` works because -1, sign-extended, is 32 ones, and `xor` with 1 flips a bit.

### Overflow

When a sum does not fit, `add` keeps the low 32 bits and says nothing. A program that wants to know must check, and one comparison is enough for unsigned numbers: a sum that wrapped around is smaller than each of its operands (Section 2.6).

This is how RV32 adds 64-bit integers, which need two registers each. For `uint64_t add64(uint64_t a, uint64_t b)`, `a` arrives in `a0` (low half) and `a1` (high half), and `b` in `a2` and `a3` (Figure 8.4 shows an example):

```text
add  a0,a0,a2       # low halves
sltu t0,a0,a2       # carry: 1 if the sum wrapped around
add  a1,a1,a3       # high halves
add  a1,a1,t0       # plus the carry
```

<figure>
<img src="../figures/fig8-4.svg" width="680" alt="The addition of 0x00000001FFFFFFF0 and 0x0000000200000020. The low halves give 00000010 and wrap around. sltu finds that 00000010 is smaller than 00000020, so the carry is 1. The high halves 1 and 2 and the carry give 4.">
<figcaption><b>Figure 8.4</b> <code>add64</code> with <code>0x00000001FFFFFFF0</code> and <code>0x0000000200000020</code>. The low sum wraps around, and <code>sltu</code> passes the carry to the high halves.</figcaption>
</figure>

For signed numbers, the check takes three more instructions. Adding a negative *b* must make the sum smaller than *a*, and adding any other *b* must not. If the two facts disagree, the addition has overflowed:

```text
add  t0,a0,a1       # the sum
slt  t1,t0,a0       # is it smaller than a?
slti t2,a1,0        # should it be? (b < 0)
xor  t1,t1,t2       # 1 if it overflowed
```

### Why there are no flags

x86 and Arm do this differently. An addition can also set **flags**, single bits that say whether the result was zero or negative, and whether it produced a carry or an overflow. The next instruction may test them. On x86, the check for an overflow is then one instruction after the `add`.

RISC-V has no flags, and it is a deliberate choice. Flags are a hidden second result. On x86, most arithmetic instructions write them, wanted or not. On Arm, only special forms such as `adds` do. Whoever writes them is connected to whoever reads them, although the two instructions name no common register. A processor that runs several instructions at once must track these connections, just as it does for registers. x86 makes it worse, because some instructions change only a part of the flags.

The price is paid by programs that need carries all the time. Adding two numbers of 256 bits, as cryptography does, takes four instructions on Arm (`adds`, `adcs`, `adcs`, `adc`), each using the carry of the one before. RV64 needs 14: two for the lowest part, five for each middle part (two additions, two `sltu`, and an `or` to join the carries), and two for the top. Here critics of RISC-V have a point. Languages that check every signed addition, such as Swift, pay as well, although a fast processor guesses the direction of a branch in advance (Chapter 35), and one that is never taken is easy to guess.

### Check yourself

1. Translate `int f(int x) { return 5 * x; }` without a multiplication.
2. `a0` is -8. What do `srai a1,a0,1`, `srli a2,a0,1`, `slti a3,a0,3`, and `sltiu a4,a0,3` give?
3. Add the constant 100 to a signed `x` and detect an overflow. Why is one comparison enough here?

<details><summary>Answers</summary>

1. `slli t0,a0,2` and `add a0,t0,a0`: 4*x* + *x*.
2. -4, `0x7FFFFFFC`, 1, and 0. As an unsigned number, -8 is 4,294,967,288, which is not below 3.
3. `addi t0,a0,100` and `slt t1,t0,a0`. The sign of the constant is known, so the question "should the sum be smaller?" needs no instruction.

</details>

## 8.4 Large constants

An immediate has 12 bits. How does a program get the constant `0x12345678` into a register? In two steps. The instruction `lui` ("load upper immediate") has a 20-bit immediate. It puts these 20 bits into the upper part of a register and clears the lower 12. Then `addi` adds the rest:

```text
lui  a0,0x12345       # a0 = 0x12345000
addi a0,a0,0x678      # a0 = 0x12345678
```

Now try `0xDEADBEEF`. The lower 12 bits are `0xEEF`. As a 12-bit immediate, its highest bit is 1, so `addi` reads it as a negative number: `0xEEF` = 3823, and 3823 - 4096 = -273. To make up for the 4096 that is lost, the upper part must be larger by one:

```text
lui  a0,0xDEADC       # a0 = 0xDEADC000, not 0xDEADB000
addi a0,a0,-273       # a0 = 0xDEADBEEF
```

<figure>
<img src="../figures/fig8-5.svg" width="620" alt="lui puts DEADC into the upper 20 bits and zeros into the lower 12, which is 0xDEADC000. addi adds minus 273. The result is 0xDEADBEEF.">
<figcaption><b>Figure 8.5</b> Building <code>0xDEADBEEF</code>. The lower part counts as -273, so the upper part is rounded up.</figcaption>
</figure>

The rule: if bit 11 of the constant is 1, add 1 to the upper 20 bits. You rarely apply it yourself. The pseudo-instruction `li a0,0xDEADBEEF` lets the assembler choose the one or two instructions that are needed.

### Addresses relative to the `pc`

A second instruction, `auipc` ("add upper immediate to `pc`"), shifts its 20-bit immediate in the same way, adds the address of the instruction itself, and puts the sum into a register. With it, a program finds its data at a *distance* from the current instruction. The distance stays the same wherever the program is loaded. Figure 8.6 shows an example.

Suppose that `auipc` stands at `0x10004`, and the variable `g` is at `0x129a8`. The distance is `0x29a4`. Its lower 12 bits, `0x9a4`, have bit 11 set, so they count as 2468 - 4096 = -1628, and the upper part is 3 and not 2:

```text
10004:  auipc a0,0x3          # 0x10004 + 0x3000 = 0x13004
10008:  addi  a0,a0,-1628     # 0x13004 - 0x65c  = 0x129a8
```

<figure>
<img src="../figures/fig8-6.svg" width="680" alt="A line of addresses from 0x10000 to 0x13200, to scale. auipc stands at 0x10004 and adds 0x3000, which leads to 0x13004, past g. addi goes back by 1628 to g at 0x129a8.">
<figcaption><b>Figure 8.6</b> <code>auipc</code> goes too far, and the negative second immediate comes back. Only the distance from the instruction to <code>g</code> counts.</figcaption>
</figure>

You write `la a0,g` and let the linker fill in both numbers (Chapter 14). To load the variable itself, the second instruction can be the load: `lw a0,-1628(a0)`. The pair reaches 2 GiB in both directions.

### Constants of 64 bits

On RV64, a constant such as `0x123456789abcdef0` needs a whole series of instructions, with shifts between the parts. The alternative is a **constant pool**: the compiler puts the 8 bytes near the code and loads them with `auipc` and `ld`. That is shorter, but it is a load, and it can miss in the cache. For this constant, GCC builds it in seven instructions, and Clang uses the pool. Arm needs four instructions of 4 bytes, each of which supplies 16 bits of the constant, and x86 has one instruction of 10 bytes. Each way costs between 10 and 28 bytes, in the code or beside it. A design can choose where a constant is stored, but it cannot make it disappear.

### Check yourself

1. Which instructions does `li a0,4096` need? And `li a0,2048`?
2. Build `0x00ABCFFF` by hand.

<details><summary>Answers</summary>

1. 4096 is `0x1000`: `lui a0,1` alone. 2048 does not fit into 12 signed bits. It is 4096 - 2048: `lui a0,1` and `addi a0,a0,-2048`.
2. The lower 12 bits `0xFFF` count as -1, so the upper part is `0x00ABD`: `lui a0,0xABD` and `addi a0,a0,-1`.

</details>

## 8.5 Loads and stores

### The form of the address

All loads and stores compute the address in one way: a register plus a 12-bit signed immediate, the **offset**.

```text
lw a0,8(a1)          # a0 = the word at address a1 + 8
sw a0,-4(a1)         # the word at address a1 - 4 = a0
```

Notice the direction. In a load, the first register is the destination, as in all instructions so far. In a store, the first register is the *source*, and the data move from left to right.

Is one form enough? The VAX offered many. In three programs, a register plus a constant, a register alone, and a constant inside the instruction made up 75% to 99% of all uses. According to Hennessy and Patterson, 12 to 16 bits hold 75% to 99% of the offsets. RISC-V takes the low end of this range, because two registers and the operation need the other 20 bits.

The one form covers the common cases. A structure member is a constant offset from the start of the structure. A pointer `*p` has offset 0. For an array element with a variable index, `slli` and `add` first compute the address, as you saw in Section 3.9. An offset beyond 2047 needs a second instruction: for `a[1000]`, 4000 bytes away, GCC emits `addi a0,a0,2047` and `lw a0,1953(a0)`.

Arm and x86 can also add a shifted index register inside the load. RISC-V's designers left this out. A load with an index would read two registers, which is fine. But a *store* with an index would read three: the address, the index, and the value. Every other instruction of the base reads at most two, so the register file, the part that holds the registers, would need a third output for this one case. The extension Zba offers a middle way: `sh2add a0,a1,a0` computes `a0 + 4 * a1` in one instruction, and the load follows. A fast processor can run such a pair as one operation (Section 8.8).

### Sizes and extension

Memory holds bytes, and registers hold words. A store writes only the low part of the register that is needed. A load of a byte or halfword must also fill the rest of the register, and there are two ways to do it.

**Table 8.7** The eight loads and stores of RV32I.

| instruction | moves | the rest of the register |
|---|---|---|
| `lw`, `sw` | 4 bytes | |
| `lh`, `lb` | 2 bytes, 1 byte | copies of the sign bit |
| `lhu`, `lbu` | 2 bytes, 1 byte | zeros |
| `sh`, `sb` | the lowest 2 bytes, 1 byte | (memory has no "rest") |

Suppose that the word at address `0x1000` is `0x92345678`, in little-endian order.

<figure>
<img src="../figures/fig8-7.svg" width="620" alt="Memory at 0x1000 to 0x1003 holds 78, 56, 34, 92. lw at offset 0 gives 92345678. lb at offset 3 gives FFFFFF92. lbu at offset 3 gives 00000092. lh at offset 2 gives FFFF9234.">
<figcaption><b>Figure 8.7</b> The same memory read by four loads, with <code>a0</code> = <code>0x1000</code>. Colored digits come from memory, the others from the extension.</figcaption>
</figure>

The compiler chooses by the type: `lb` for `signed char`, `lbu` for `unsigned char`, `lh` for `short`, `lhu` for `unsigned short`. A plain `char` is unsigned on RISC-V, so it gets `lbu`. Using the wrong one works for small positive values and fails for the others, so it is a bug that tests often miss.

A word at an address that is not a multiple of 4 is misaligned (Section 3.7). It may be slow, and on some systems it stops the program. When data may lie anywhere, load the bytes one at a time and put them together with shifts, as in Section 3.1.

### Memory is changed in three steps

A statement like `p->count += 1` cannot be one RV32I instruction. It needs a load, an addition, and a store:

```text
lw   a5,0(a0)
addi a5,a5,1
sw   a5,0(a0)
```

Between the load and the store, the new value exists only in the register. On a machine with several cores, another core can change the same word in that moment, and one of the two changes is lost. Chapter 41 begins with this problem.

### Structures and arrays

Take `struct rec { char tag; short id; int value; };`. The members are at offsets 0, 2, and 4. For the function

```c
void set(struct rec *r, int v) { r->value = v; r->id = 7; }
```

GCC produces

```text
li a5,7
sw a1,4(a0)          # r->value
sh a5,2(a0)          # r->id
```

And `a[i] = a[i - 1]`, for an `int *a` in `a0` and `i` in `a1`:

```text
slli a1,a1,2         # 4 * i
add  a5,a0,a1        # &a[i]
lw   a0,-4(a5)       # a[i - 1]
sw   a0,0(a5)        # a[i]
```

The `- 1` in the index costs nothing. It became the offset -4, as Figure 8.8 shows.

<figure>
<img src="../figures/fig8-8.svg" width="680" alt="Five elements of an array of int at 0x1000 to 0x1010. With i = 3, a5 is 0x1000 + 12 = 0x100c. The load at offset -4 takes a[2] from 0x1008 into a0. The store at offset 0 writes it to a[3] at 0x100c.">
<figcaption><b>Figure 8.8</b> <code>a[i] = a[i - 1]</code> for <code>i</code> = 3 and an array at <code>0x1000</code>.</figcaption>
</figure>

### Check yourself

1. In Figure 8.7, what do `lbu a1,1(a0)` and `lh a1,0(a0)` put into `a1`?
2. After `li t0,0xABCD1234` and `sh t0,2(a0)`, what is the word at `0x1000`?
3. `struct p { short x, y; };` The array starts at `a0`, and `i` is in `a1`. Write the code that puts `s[i].y` into `a0`.

<details><summary>Answers</summary>

1. The bytes from `0x1000` are `78 56 34 92`. `lbu` gives `0x00000056`, and `lh` gives `0x00005678`.
2. `sh` writes the lowest two bytes, `34 12`, to `0x1002` and `0x1003`. The word is `0x12345678`.
3. The structure has 4 bytes, and `y` is at offset 2: `slli a1,a1,2`, `add a0,a0,a1`, `lh a0,2(a0)`.

</details>

## 8.6 A method for writing routines

Here is a complete example. The function should exchange two bit fields: the low byte and the next byte of `x`, and leave the upper half unchanged. In C it is

```c
uint32_t swap_low(uint32_t x) {
    return (x & 0xffff0000) | (x & 0xff) << 8 | (x >> 8 & 0xff);
}
```

1. **Write down where everything is.** `x` is in `a0`, the result goes into `a0`, and `t0` to `t6` are free.
2. **Write one operation per line, in the order of the C expression,** and comment each line with its value. `& 0xffff0000` does not fit into an immediate, but two shifts, right and then left by 16, give the same result.
3. **Do not overwrite a value that you still need.** Here `a0` is needed until all three parts are ready.
4. **Test it with values that differ in every byte,** such as `0x12345678`, and with ones such as `0xFF0080FF` that show errors in the sign extension.

```asm
srli t0, a0, 16      # upper half of x, moved down
slli t0, t0, 16      # upper half of x, back in place, zeros below
andi t1, a0, 0xff    # byte 0
slli t1, t1, 8       # byte 0, in place 1
srli t2, a0, 8       # byte 1 at the bottom, with others above it
andi t2, t2, 0xff    # byte 1 alone
or   t0, t0, t1
or   a0, t0, t2
ret
```

<figure>
<img src="../figures/fig8-9.svg" width="680" alt="The registers of swap_low for x = 12345678, one row for each instruction.  a0 = 12345678. srli t0,a0,16 t0 = 00001234. slli t0,t0,16 t0 = 12340000. andi t1,a0,0xff t1 = 00000078. slli t1,t1,8 t1 = 00007800. srli t2,a0,8 t2 = 00123456. andi t2,t2,0xff t2 = 00000056. or   t0,t0,t1 t0 = 12347800. or   a0,t0,t2 a0 = 12347856.">
<figcaption><b>Figure 8.9</b> <code>swap_low</code> for <code>0x12345678</code>. Each row shows the register after the instruction. The three colored parts are joined at the end.</figcaption>
</figure>

Figure 8.9 follows one value through the routine. This order, registers first, then operations, then comments, prevents most mistakes. Good assembly programmers are not faster at typing. They know at each line what every register holds.

In an assembly file, a name with a colon, such as `swap_low:`, marks where a routine begins. Lines that start with a dot are directions to the assembler, not instructions. Your instructions go between the name and `ret`.

The compiler often finds shorter code than you would. Reading its output is the best way to learn. To see it for your own function, run

```bash
riscv64-unknown-elf-gcc -march=rv32i -mabi=ilp32 -O2 -S -o - file.c
```

### Check yourself

1. In the routine above, why would `andi t1,a0,0xff00` not work?
2. What does the routine return for `0x12345678`?

<details><summary>Answers</summary>

1. The immediate has 12 bits, from -2048 to 2047, and `0xff00` is 65,280.
2. `0x12347856`.

</details>

## 8.7 Registers of 64 bits

On RV64 the registers and addresses have 64 bits. Nearly all instructions keep their names and work on the whole register, so `add` adds 64-bit numbers. Four things are new.

- **Loads and stores of doublewords:** `ld` and `sd` move 8 bytes. `lw` now has to fill 32 more bits, and it copies the sign. `lwu` fills them with zeros.
- **Word operations:** `addw`, `addiw`, `subw`, `sllw`, and others calculate with the lower 32 bits and sign-extend the result to 64. The compiler uses them for `int`.
- **Shift amounts** go up to 63.
- **`lui` sign-extends** its 32-bit result to 64 bits. The pair for `0xDEADBEEF` in Section 8.4 now gives `0xFFFFFFFFDEADBEEF`. For `0x7FFFFFFF`, the second instruction must be `addiw`, because `addi` would leave ones in the upper half.

### A rule for 32-bit values

An `int` occupies only half of a register. What is in the other half? The ABI has a strict rule: a 32-bit value is always kept sign-extended, *even if its type is `unsigned`*. So the `unsigned` number 4,294,967,295 sits in a register as `0xFFFFFFFFFFFFFFFF`.

That looks wrong, but it is clever. Comparisons with `sltu` and unsigned branches still give the right answer, because sign extension keeps the order of unsigned 32-bit numbers (Figure 8.10). Converting between `int` and `unsigned` costs nothing. And every `addw` and `lw` produces the right form automatically.

<figure>
<img src="../figures/fig8-10.svg" width="680" alt="Above, the unsigned 32-bit numbers from 0 to 4,294,967,295 in two halves. Below, the 64-bit registers. The lower half goes to the beginning, and the upper half goes to the very end of the range, from FFFFFFFF80000000 to FFFFFFFFFFFFFFFF. The order stays the same.">
<figcaption><b>Figure 8.10</b> The 32-bit values in 64-bit registers, not to scale. The upper half moves to the end of the range, and no two numbers change their order.</figcaption>
</figure>

The rule also gives a cheap check for signed overflow. Add once with `add`, which cannot overflow for two 32-bit numbers in 64 bits, and once with `addw`. The results differ exactly if the 32-bit sum has overflowed. GCC does this for `__builtin_add_overflow`.

### The cost of an unsigned index

There is one place where the rule hurts. An address needs the true 64-bit value, so an `unsigned` index must first be zero-extended, with two shifts. Compare two loops that add every second element, starting at `from`:

```c
int sum_u(const int *a, unsigned from, unsigned n) {
    int s = 0;
    for (unsigned i = 0; i < n; i += 2) s += a[from + i];
    return s;
}
int sum_l(const int *a, unsigned long from, unsigned long n) {
    int s = 0;
    for (unsigned long i = 0; i < n; i += 2) s += a[from + i];
    return s;
}
```

They differ only in the type of the index. GCC's loops for RV64 are:

```text
sum_u:  addw  a5,a1,a4     # from + i, wraps at 32 bits
        slli  a6,a5,32     # zero-extend and
        srli  a5,a6,30     #   multiply by 4
        add   a5,a0,a5     # address
        lw    a5,0(a5)
        addiw a4,a4,2
        addw  a3,a5,a3
        bgtu  a2,a4,loop   # again while n > i

sum_l:  lw    a3,0(a5)
        addi  a5,a5,8      # step the pointer
        addw  a0,a3,a0
        bne   a5,a4,loop   # again until the end
```

Eight instructions against four. The extension is only half of the reason. C defines that `from + i` wraps around at $2^{32}$ for `unsigned`. The compiler must respect this strange case, so it cannot simply walk through the array with a pointer. For `unsigned long`, the wrap at $2^{64}$ does no harm, because addresses wrap at the same point. For `int`, overflow is undefined, so the compiler may assume that it never happens (Chapter 7).

The practical rule: use `size_t` or `ptrdiff_t` for indexes on 64-bit machines. Google's C++ style guide also advises against `unsigned` types merely to say that a number is not negative. On Arm and x86 the penalty is smaller, but the lost optimization is the same.

### Check yourself

1. On RV64, an `int` in memory is -1. What is in the 64-bit register after `lw`, and after `lwu`?
2. `a0` and `a1` hold the `int` 2,147,483,647 and 1, in the form of the ABI. What do `add` and `addw` give?
3. Why must the compiler use `addw`, not `add`, for `int c = a + b;` if `c` is then returned?

<details><summary>Answers</summary>

1. `0xFFFFFFFFFFFFFFFF`, which is still -1, and `0x00000000FFFFFFFF`, which is 4,294,967,295.
2. `0x0000000080000000` and `0xFFFFFFFF80000000`. They differ, so the 32-bit sum overflowed.
3. The caller expects a sign-extended value. After an overflow, `add` would leave a number in the register that is not one. (The program would have undefined behavior in C, but the same instruction serves `unsigned`, where it is defined.)

</details>

## 8.8 One function on three machines

It is time to test the claims of Section 8.1 yourself. This function changes one member of one array element. The structure has 12 bytes, and `balance` is at offset 4.

```c
struct account { int id, balance, flags; };
void deposit(struct account *a, long i, int amount) { a[i].balance += amount; }
```

The same compiler, Clang 23 at `-O2` with vectorization and unrolling switched off, produces for three machines:

```text
x86-64     lea  rax,[rsi + 2*rsi]              # 3i
           add  dword ptr [rdi + 4*rax + 4],edx
           ret

Arm        mov  w8,#12
(AArch64)  madd x8,x1,x8,x0                    # 12i + a
           ldr  w9,[x8,#4]
           add  w9,w9,w2
           str  w9,[x8,#4]
           ret

RISC-V     slli a3,a1,2                        # 4i
(RV64GC)   slli a1,a1,3                        # 8i
           add  a1,a1,a3                       # 12i
           add  a0,a0,a1
           lw   a1,4(a0)
           add  a1,a1,a2
           sw   a1,4(a0)
           ret
```

**Table 8.8** Size of `deposit`, and the work per element of a loop that adds the elements of an `int` array.

| ISA | instructions | bytes | loop: instructions per element |
|---|---|---|---|
| x86-64 | 3 | 9 | 4 |
| AArch64 | 6 | 24 | 4 |
| RV64GC | 8 | 18 | 4 |
| RV64GC with Zba | 6 | 16 | 4 |

<figure>
<img src="../figures/fig8-11.svg" width="680" alt="The code of deposit, drawn to scale by bytes. x86-64: lea with 4 bytes, add with 4, ret with 1, together 9. Arm: six instructions of 4 bytes, together 24. RISC-V: one instruction of 4 bytes and seven of 2, together 18.">
<figcaption><b>Figure 8.11</b> The code of <code>deposit</code> in bytes. RISC-V needs the most instructions, but most of them have only 2 bytes.</figcaption>
</figure>

This small table contains most of the debate. x86 needs the fewest instructions where one of its complex addresses fits. RISC-V needs the most, but thanks to its 2-byte instructions it takes fewer bytes than Arm (Figure 8.11). In the simple loop, all are equal. And no column says anything about time.

What about whole programs? In 2016, Celio and others from the RISC-V project measured the integer programs of SPEC 2006. RISC-V without the C extension executed 16% more instructions than x86-64 and 9% more than Arm's 64-bit set. But the x86 processor splits its instructions, and its number of internal operations was within 2% of RISC-V's count. With the C extension, RISC-V fetched 8% fewer bytes than x86-64. In six small programs from this book, that extension alone reduced the code from 2949 to 2053 bytes, by 30%. Code size matters because a program that fits better into the fast memory near the processor waits less.

### Splitting and joining

Inside the chip, the number of instructions is not fixed. An x86 processor splits its `add` to memory into a load, an addition, and a store. A processor can also do the opposite: its decoder recognizes certain neighboring pairs and joins them into one internal operation. This is **macro-op fusion**. Intel's chips have done it since 2006 with a comparison and the conditional jump after it. RISC-V needs no fusion there, because its branches compare two registers themselves (Chapter 9). For RISC-V, good candidates are pairs whose first result is needed only by the second:

- `lui` or `auipc` with `addi` or a load: one large constant or address;
- `slli` with `add`, or `sh2add` with a load: an indexed access;
- `mulhu` with `mul`, or `div` with `rem`: two halves of one calculation (Chapter 11).

Celio and others estimated in 2016 that fusing a few common pairs lowers the number of operations of RISC-V programs by 5.4% on average. Fusion fits the idea of a contract. The ISA stays small, simple chips run the pair one after the other, and fast chips hide the difference. The critics answer that every fast chip must then contain extra circuits to repair the ISA, and that a compiler must know which pairs a chip fuses. Both are right.

### Choices and their price

**Table 8.9** Decisions in the design of RISC-V.

| decision | the reason | the price |
|---|---|---|
| no flags | no hidden connection between instructions | more instructions for carries and overflow checks |
| one form of address | two register reads at most | an extra instruction for array elements |
| no conditional move in the base | it would need a third source | a branch or several logic instructions; the later extension Zicond adds a pair |
| arithmetic never traps | a simple pipeline; the check is optional | errors pass silently, even division by zero |
| fields always at the same bits | registers can be read before decoding is finished | immediates look scrambled (Chapter 10) |
| many options | one ISA from a sensor to a server | fragmentation; profiles are the answer |

None of these decisions is simply right or wrong. When you read an argument about instruction sets, check whether it names both the reason and the price.

### Check yourself

1. Why does RISC-V code for `deposit` take fewer bytes than Arm's, although it has more instructions?
2. A program executes $10^9$ RISC-V instructions, and 6% of them are the first half of a pair that a new chip fuses. How many operations does the chip run? What else must stay the same for the program to become 6% faster?

<details><summary>Answers</summary>

1. Seven of its eight instructions have a 2-byte form. In Arm's 64-bit instruction set, all have 4 bytes.
2. $0.94 \times 10^9$. The cycles per operation and the clock rate must stay the same. If the program mostly waits for memory, the cycles per operation go up, and little is gained.

</details>

## Summary

- An ISA is a long-lived contract about the architectural state. Speed belongs to the microarchitecture.
- RISC instruction sets keep instructions simple and regular. Only loads and stores access memory.
- A feature that lengthens the cycle is paid for by all instructions. In 1991, the VAX executed less than half as many instructions as a MIPS and still needed 2.66 times as many cycles. Today, x86 chips split their instructions, and the ISA alone explains little of a chip's speed.
- RISC-V is a small base plus named extensions. Profiles fix a common set for software.
- RV32I has 32 registers of 32 bits. `x0` is always 0. Arguments arrive in `a0` to `a7`, and the result leaves in `a0`.
- Immediates have 12 bits, from -2048 to 2047. `lui` supplies the upper 20 bits of a constant, plus 1 if bit 11 of the constant is 1.
- `slt` and `sltu` turn a comparison into 0 or 1. With them, a program can detect a carry.
- An address is a register plus an offset. `lb` and `lh` copy the sign, and `lbu` and `lhu` fill with zeros.
- In RV32I, changing a value in memory takes a load, an operation, and a store.
- On RV64, 32-bit values are kept sign-extended, and an `unsigned` index costs extra instructions.
- RISC-V has no flags and no indexed loads. Both decisions keep the hardware simple and cost instructions, some of which a fast chip can fuse.

## Lab 8: First routines in RV32I

**Goal.** Predict a short trace, then write eight routines in assembly language. **Time:** about 100 minutes. **Files:** [lab-08.zip](https://leorium.com/arch/downloads/lab-08.zip). Unpack it, and open a terminal in its folder. The tests run your code on a simulated RV32 machine.

```bash
sh run.sh
```

At the start, 4 of the 32 checks pass by luck, because each routine just returns its first argument.

**Part 1. A trace on paper (10 minutes).** `trace.S` contains these eight instructions. The word at the address in `a0` is `0x92345678`. Enter the final values of `t1` to `t6` in `predict.h`.

```asm
lw   t0, 0(a0)
lb   t1, 3(a0)
lbu  t2, 3(a0)
lh   t3, 2(a0)
srai t4, t0, 28
sltu t5, t2, t1
sb   t5, 1(a0)
lw   t6, 0(a0)
```

**Part 2. Arithmetic and bits (25 minutes).** In `lab.S`, write `times10`, `get_field`, and `swap_bytes`. *Hints:* 10*x* = 2 × 5*x*. In `get_field`, the number of bits is only known when the program runs, so build the mask: $2^{len} - 1$ is a number with *len* ones. For `swap_bytes`, use the method of Section 8.6 with four parts.

**Part 3. Memory (20 minutes).** Write `swap_at` and `load_be32`. The second one must work at every address, so load single bytes.

**Part 4. Decisions without branches (20 minutes).** Write `min` and `add64`. *Hint for `min`:* `slt` gives 1 or 0, and `neg` turns that into a mask of all ones or all zeros. The value `b ^ ((a ^ b) & mask)` is `a` or `b`. Check on paper which.

**Part 5. A sum that stops at the limit (25 minutes).** Audio and image programs often want **saturating** addition: a sum that is too large becomes the largest `int`, and one that is too small the smallest. Write `sat_add` without a branch. *Hints:* start with the overflow check of Section 8.3 and turn it into a mask. Then find out which limit is right from the sign of `a` alone.

**Questions to answer afterward.** (a) Your routines never touch `s0` to `s11`. What could go wrong in the test program if one did? (b) `load_be32` uses `lbu`. What goes wrong with `lb`, and for which bytes would no test notice it? (c) How many instructions does your `swap_bytes` need? Search the RISC-V manual for `rev8`. (d) Arm has a single instruction for `sat_add`, `sqadd`. Use Radin's argument to say when a designer should add it, and when not.

<details><summary>Solution and answers (open after trying)</summary>

```c
#define T1  0xFFFFFF92
#define T2  0x00000092
#define T3  0xFFFF9234
#define T4  0xFFFFFFF9
#define T5  0x00000001
#define T6  0x92340178

```

`t5` is 1 because `sltu` compares without signs: `0x92` is below `0xFFFFFF92`. `sb` then replaces the second byte, `0x56`, with `0x01`.

```asm
    .globl times10
times10:
    slli t0, a0, 2          # 4x
    add  a0, t0, a0         # 5x
    slli a0, a0, 1          # 10x
    ret

    .globl get_field
get_field:
    srl  a0, a0, a1         # the field is now at the bottom
    li   t0, 1
    sll  t0, t0, a2         # 2 to the power len
    addi t0, t0, -1         # len ones
    and  a0, a0, t0
    ret

    .globl swap_bytes
swap_bytes:
    slli t0, a0, 24         # byte 0 to the top
    srli t1, a0, 24         # byte 3 to the bottom
    srli t2, a0, 8
    li   t3, 0xff00
    and  t2, t2, t3         # byte 2 to place 1
    and  t4, a0, t3
    slli t4, t4, 8          # byte 1 to place 2
    or   t0, t0, t1
    or   t2, t2, t4
    or   a0, t0, t2
    ret

    .globl swap_at
swap_at:
    slli a1, a1, 2
    add  a1, a0, a1         # &v[i]
    slli a2, a2, 2
    add  a2, a0, a2         # &v[j]
    lw   t0, 0(a1)
    lw   t1, 0(a2)
    sw   t1, 0(a1)
    sw   t0, 0(a2)
    ret

    .globl load_be32
load_be32:
    lbu  t0, 0(a0)
    lbu  t1, 1(a0)
    lbu  t2, 2(a0)
    lbu  t3, 3(a0)
    slli t0, t0, 24
    slli t1, t1, 16
    slli t2, t2, 8
    or   t0, t0, t1
    or   t2, t2, t3
    or   a0, t0, t2
    ret

    .globl min
min:
    slt  t0, a0, a1         # 1 if a < b
    neg  t0, t0             # all ones if a < b, otherwise 0
    xor  t1, a0, a1
    and  t1, t1, t0         # a ^ b if a < b, otherwise 0
    xor  a0, a1, t1         # b ^ (a ^ b) = a, or b ^ 0 = b
    ret

    .globl add64
add64:
    add  a0, a0, a2
    sltu t0, a0, a2         # the carry: did the low half wrap around?
    add  a1, a1, a3
    add  a1, a1, t0
    ret

    .globl sat_add
sat_add:
    add  t0, a0, a1         # the sum
    slt  t1, t0, a0         # smaller than a?
    slti t2, a1, 0          # should it be smaller?
    xor  t1, t1, t2         # 1 if it overflowed
    neg  t1, t1             # now a mask
    srai t2, a0, 31         # all ones if a < 0
    li   t3, 0x7fffffff
    xor  t2, t2, t3         # the limit: 0x7fffffff, or 0x80000000 if a < 0
    xor  t2, t2, t0
    and  t2, t2, t1
    xor  a0, t0, t2         # the limit if the mask is ones, otherwise the sum
    ret
```

(a) The code that calls you may keep a value in one of them, such as its loop counter, and expects it to be unchanged. (b) With `lb`, a byte of `0x80` or more fills the upper bits with ones, and the `or` spoils the other bytes. Bytes below `0x80` do not show the bug, and neither does the top byte, because the shift by 24 pushes the extra ones out. Good test data therefore has large values in the other three places. (c) The solution needs 11 and `ret`, counting `li` as two. The extension Zbb has `rev8`, which does it in one. (d) If it fits into the cycle without making it longer, it costs only area and a place in the encoding, and helps where such sums are frequent, as in vector units for audio. If it lengthens the cycle, the programs that people really run must save more than the cycle grows, and ordinary programs hardly use it.

</details>

## Quiz 8

Allow 50 minutes, on paper, without a computer. Assume RV32I if nothing else is said. Questions 9 to 12 are of the kind that a graduate course asks.

1. Translate `return (a << 3) - b + 7;`. `a` is in `a0`, and `b` in `a1`.

2. Give the two instructions for `li a0,0x12345FFF`.

3. Each line contains an error. Name it and repair it.

    ```text
    addi a0,a0,5000
    subi a0,a0,4
    lw   a0,a1(a2)
    add  a0,a0,1
    ```

4. The bytes from address `0x2000` are `80 FF 7F 01`, and `a0` = `0x2000`. Give `a1` after each of these: `lb a1,0(a0)`, `lbu a1,0(a0)`, `lh a1,0(a0)`, `lhu a1,2(a0)`, `lw a1,0(a0)`.

5. Write the C function that belongs to this code. Its first parameter is a pointer to a structure of 12 bytes, and the second is an `int`.

    ```text
    slli a5,a1,1
    add  a5,a5,a1
    slli a5,a5,2
    add  a0,a0,a5
    lw   a5,8(a0)
    addi a5,a5,1
    sw   a5,8(a0)
    ret
    ```

6. `a0` and `a1` hold two signed numbers. What do these four instructions put into `a0`? Try 2,000,000,000 + 2,000,000,000 and 5 + (-3).

    ```text
    add  t0,a0,a1
    slt  t1,t0,a0
    slti t2,a1,0
    xor  a0,t1,t2
    ```

7. Write a routine without a branch that returns the absolute value of `a0`. Use `srai` to make a mask. What does it return for the smallest `int`?

8. A friend says: "x86 can add to memory with one instruction, and RISC-V needs three. So x86 is three times as fast for `count++`." Give two reasons why this does not follow.

9. A processor has 12 levels of gates in its cycle. A new instruction would halve the time of one kind of loop, but it adds a level. (a) The loop takes 10% of the cycles of your programs. Should you add the instruction? (b) From which share on is it worth it? (c) Name a way to add it without a longer cycle, and its price.

10. On the same program, an x86 chip executes 80 billion instructions, and a RISC-V chip 92 billion. The x86 chip splits instructions into 1.2 micro-operations on average. The RISC-V chip fuses pairs, which removes 7% of its operations. Both complete 4 operations per cycle at 3 GHz. Which one is faster, and by how much? What does this example say about counting instructions?

11. Someone proposes two new instructions for RISC-V, `lwx rd,(rs1 + 4*rs2)` and `swx rs3,(rs1 + 4*rs2)`. (a) What does each save compared with Zba? (b) Why is the second one much harder on the hardware? (c) Name an argument for `lwx` that fusion does not cover.

12. On RV64, `for (unsigned i = 0; i < n; i++) s += a[i];` compiles into a loop of four instructions, as good as with `size_t`. But `for (unsigned i = 0; i < n; i += 2) s += a[from + i];` needs eight. What can the compiler prove in the first loop that it cannot prove in the second?

<details><summary>Answers</summary>

1. `slli a0,a0,3`, `sub a0,a0,a1`, `addi a0,a0,7`.

2. `lui a0,0x12346` and `addi a0,a0,-1`. Bit 11 of the constant is 1, so the upper part is one larger.

3. 5000 does not fit into 12 bits: `li t0,5000` and `add a0,a0,t0`. There is no `subi`: `addi a0,a0,-4`. An offset must be a constant: `add t0,a1,a2` and `lw a0,0(t0)`. `add` takes only registers: `addi a0,a0,1`. (Some assemblers accept the last line and quietly change it to `addi`.)

4. `0xFFFFFF80`, `0x00000080`, `0xFFFFFF80`, `0x0000017F`, and `0x017FFF80`. The halfword at `0x2000` is `0xFF80`, and its sign bit is 1.

5. The first four instructions compute `a0 + 12 * a1`. The member at offset 8 is an `int`. For example:

    ```c
    struct s { int x, y, n; };
    void f(struct s *p, int i) { p[i].n++; }
    ```

6. 1 if the signed addition overflows, otherwise 0. If `b` is not negative, the sum must not be smaller than `a`. If `b` is negative, it must be smaller. `t1` says whether the sum *is* smaller, and `t2` whether it *should* be. For the first pair, the sum wraps around to -294,967,296, so `t1` = 1, `t2` = 0, and the result is 1. For 5 + (-3) = 2, both are 1, and the result is 0.

7. `srai t0,a0,31` gives -1 for a negative number and 0 otherwise. Then `xor a0,a0,t0` and `sub a0,a0,t0`: with a mask of ones, this inverts all bits and adds 1. The smallest `int` returns itself, because its absolute value does not fit.

8. The time also depends on the cycles per instruction and the clock rate. And the x86 processor must do the same work inside: load, add, and store.

9. (a) No. The new time is 13/12 × (0.9 + 0.05) = 1.029, almost 3% slower. (b) 13/12 × (1 - *f*/2) < 1 gives *f* > 2/13, about 15.4%. (c) Let the instruction take two cycles, so that the clock stays the same. Then it saves less, and the control becomes more complex, because later instructions must wait for it.

10. x86: 96 billion operations. RISC-V: 0.93 × 92 = 85.6 billion. At the same rate, the RISC-V chip takes 7.13 seconds and the x86 chip 8.00, so it is 1.12 times as fast, although it executes 15% *more* instructions. The number of instructions is not the amount of work. Even the operations say little if the chips do not complete the same number per cycle.

11. (a) One instruction: `sh2add` and `lw` or `sw` do the same. (b) `swx` reads three registers. All other instructions of the base read two, so the register file needs another output, or the instruction must be split. (c) For example code size, or the registers: `lwx` needs no temporary register. Also, fusion only happens if the two instructions are neighbors and the chip supports it.

12. In the first loop, `i` counts up in steps of 1 to `n`, which is at most $2^{32} - 1$, so `i` never wraps around, and the addresses form an unbroken row. In the second, `from + i` can wrap at $2^{32}$, and `i += 2` can jump over `n` and wrap. The code must behave correctly even then.

If you missed question 1 or 3, reread Section 8.3. For 2, reread 8.4; for 4 and 5, 8.5; for 6 and 7, 8.3 and Section 2.8; and for 8, 8.1. For 9, reread 8.1; for 10 and 11, 8.8 and 8.5; and for 12, 8.7.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| reduced instruction set (RISC) | 精簡指令集 | immediate | 立即值 |
| complex instruction set (CISC) | 複雜指令集 | pseudo-instruction | 虛擬指令 |
| load-store architecture | 載入儲存架構 | assembler | 組譯器 |
| extension (of an instruction set) | 擴充 | offset | 偏移量 |
| code size | 程式碼大小 | sign extension, zero extension | 符號擴展、零擴展 |
| temporary, saved register | 暫時、保留暫存器 | carry | 進位 |
| architectural state | 架構狀態 | microarchitecture | 微架構 |
| microcode, microinstruction | 微程式碼、微指令 | micro-operation | 微運算 |
| macro-op fusion | 巨集運算融合 | flags | 旗標 |
| profile | 設定檔（規格組合） | saturating addition | 飽和加法 |

## References

1. RISC-V International, *The RISC-V Instruction Set Manual, Volume I: Unprivileged Architecture*, version 20260120, 2026. Chapter 2, "RV32I Base Integer Instruction Set", pp. 23–39; Chapter 4, "RV64I Base Integer Instruction Set", pp. 41–44; and the chapters on the extensions. All instructions are defined here. Section 2.4, p. 27, recommends the overflow check of quiz question 6 and the lab. Section 2.5, p. 30, gives the reasons for leaving out flags and conditional moves. Section 4.2, p. 41, has the rule for 32-bit values.
2. RISC-V International, *RISC-V ABIs Specification*, version 1.0. Section 1, "Register Convention", pp. 6–7: the register names.
3. RISC-V International, [*RISC-V Assembly Programmer's Manual*](https://github.com/riscv-non-isa/riscv-asm-manual), section "A listing of standard RISC-V pseudoinstructions".
4. David A. Patterson and David R. Ditzel, "The Case for the Reduced Instruction Set Computer", *ACM SIGARCH Computer Architecture News* 8(6), 1980, pp. 25–33. [doi:10.1145/641914.641917](https://doi.org/10.1145/641914.641917). Worth reading in full, the first of three. Eight pages. It quotes the measurement that 10 instructions made up 80%.
5. Dileep Bhandarkar and Douglas W. Clark, "Performance from Architecture: Comparing a RISC and a CISC with Similar Hardware Organization", *ASPLOS 1991*, pp. 310–319. [doi:10.1145/106972.107003](https://doi.org/10.1145/106972.107003). Read this second. The numbers of Figure 8.2. Watch how carefully the authors say what they did not measure.
6. John L. Hennessy and David A. Patterson, "A New Golden Age for Computer Architecture", *Communications of the ACM* 62(2), 2019, pp. 48–60. [doi:10.1145/3282307](https://doi.org/10.1145/3282307). Read this third. The history, by two of its main figures.
7. George Radin, "The 801 Minicomputer", *ASPLOS 1982*, pp. 39–47. [doi:10.1145/800050.801824](https://doi.org/10.1145/800050.801824). Radin's argument.
8. Emily Blem, Jaikrishnan Menon, and Karthikeyan Sankaralingam, "Power Struggles: Revisiting the RISC vs. CISC Debate on Contemporary ARM and x86 Architectures", *HPCA 2013*, pp. 1–12. [doi:10.1109/hpca.2013.6522302](https://doi.org/10.1109/hpca.2013.6522302).
9. Christopher Celio, Palmer Dabbelt, David A. Patterson, and Krste Asanović, ["The Renewed Case for the Reduced Instruction Set Computer: Avoiding ISA Bloat with Macro-Op Fusion for RISC-V"](https://arxiv.org/abs/1607.02318), technical report UCB/EECS-2016-130, University of California, Berkeley, 2016. The source for fusion.
10. John R. Mashey, [posts to the newsgroup comp.arch on RISC and CISC](https://yarchive.net/comp/risc_definition.html), 1990s. Mashey's comparison.
11. Amazon, ["AWS Introduces Graviton5"](https://press.aboutamazon.com/2025/12/aws-introduces-graviton5-the-companys-most-powerful-and-efficient-cpu), press release, December 4, 2025. The statements about Amazon are the company's own.
12. Anisha Sharma, ["How NVIDIA Shipped One Billion RISC-V Cores In 2024"](https://riscv.org/?p=102225), RISC-V International blog, February 25, 2025. The number of NVIDIA's cores is an estimate reported from the RISC-V Summit in 2024.
13. John L. Hennessy and David A. Patterson, *Computer Architecture: A Quantitative Approach*, 6th ed., Morgan Kaufmann, 2019. Section A.2, "Classifying Instruction Set Architectures", pp. A-3 to A-6: the statement `C = A + B` on a stack machine, an accumulator machine, and others. Section A.3, "Memory Addressing", pp. A-7 to A-13: the measurements of the VAX and the sizes of the offsets.
14. David A. Patterson and John L. Hennessy, *Computer Organization and Design: The Hardware/Software Interface*, RISC-V Edition, 2nd ed., Morgan Kaufmann, 2021. Section 2.8, "Supporting Procedures in Computer Hardware", p. 106: the function `expr` is the example `leaf_example`.
