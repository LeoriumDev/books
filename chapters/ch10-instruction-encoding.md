# Chapter 10. Instruction encoding

A processor reads numbers, not text. In Chapter 1 you saw that `add a0,a0,a1` is the number `0x00b50533`. In this chapter you learn to make such numbers, and to read them.

This is less dry than it sounds. The rules explain things that seemed arbitrary until now: why immediates end at 2047, why a branch reaches only 4 KiB, and why `lui` takes 20 bits. They are also the plan for a piece of hardware, because the first thing a processor does with an instruction is to take it apart. In the lab you write a program that does the same. It is the first part of a simulator that will grow through the book.

By the end of the chapter you should be able to:

- encode and decode any RV32I instruction with a table;
- explain where each bit of an immediate is stored, and why;
- compute the reach of branches, jumps, and address pairs;
- recognize common instructions in a hexadecimal dump;
- tell 16-bit and 32-bit instructions apart;
- write a decoder in C;
- judge a proposal for a new instruction by the room and the hardware it needs;
- explain what fixed, mixed, and free instruction lengths cost a fast processor.

You need Chapters 8 and 9, and fields and masks from Chapter 2.

## 10.1 Fields and formats

An RV32I instruction has 32 bits. They must say which operation it is, which registers it uses, and what the constant is. There are six arrangements of these fields, called **formats**. While you read, you can try any instruction in the explorer of [Appendix B](appB-risc-v-instructions.md): it encodes, decodes, and shows each field.

<figure>
<img src="../figures/fig10-1.svg" width="660" alt="The fields of the six formats from bit 31 to bit 0. R: funct7, rs2, rs1, funct3, rd, opcode. I: imm[11:0], rs1, funct3, rd, opcode. S: imm[11:5], rs2, rs1, funct3, imm[4:0], opcode. B: imm[12|10:5], rs2, rs1, funct3, imm[4:1|11], opcode. U: imm[31:12], rd, opcode. J: imm[20|10:1|11|19:12], rd, opcode.">
<figcaption><b>Figure 10.1</b> The six formats. The numbers above are bit positions. <code>imm[11:5]</code> means bits 11 to 5 of the immediate. A <code>|</code> separates pieces, from left to right. In the J format, bit 31 of the instruction holds bit 20 of the immediate, bits 30 to 21 hold bits 10 to 1, bit 20 holds bit 11, and bits 19 to 12 hold bits 19 to 12.</figcaption>
</figure>

- The **opcode**, in the lowest 7 bits, names the group of instructions, and with it the format.
- **`funct3`** and **`funct7`** choose the instruction within the group.
- **`rd`**, **`rs1`**, and **`rs2`** are register numbers. `a0` is `x10`, so it appears as 10, or `01010`.
- The rest is the immediate.

Look down the columns of the figure. `rs1`, when present, is always in bits 19 to 15. `rs2` and `rd` have fixed places as well. This is deliberate. The processor can start to read the registers *before* it knows which instruction it has. If the instruction turns out not to need them, the values are ignored.

The highest bit of the immediate, its sign, is always bit 31 of the instruction, whatever the format. So the sign extension can start early too.

**Table 10.1** All instructions of RV32I. A dash means that the field does not exist in this format.

| opcode | format | instructions, with `funct3` | `funct7` |
|---|---|---|---|
| `0x33` | R | `add` 0, `sll` 1, `slt` 2, `sltu` 3, `xor` 4, `srl` 5, `or` 6, `and` 7 | 0 |
| `0x33` | R | `sub` 0, `sra` 5 | `0x20` |
| `0x13` | I | `addi` 0, `slti` 2, `sltiu` 3, `xori` 4, `ori` 6, `andi` 7 | - |
| `0x13` | I | `slli` 1, `srli` 5 | 0 |
| `0x13` | I | `srai` 5 | `0x20` |
| `0x03` | I | `lb` 0, `lh` 1, `lw` 2, `lbu` 4, `lhu` 5 | - |
| `0x23` | S | `sb` 0, `sh` 1, `sw` 2 | - |
| `0x63` | B | `beq` 0, `bne` 1, `blt` 4, `bge` 5, `bltu` 6, `bgeu` 7 | - |
| `0x37`, `0x17` | U | `lui`, `auipc` | - |
| `0x6f` | J | `jal` | - |
| `0x67` | I | `jalr` 0 | - |
| `0x0f` | I | `fence` 0 | - |
| `0x73` | I | `ecall`: the word `0x00000073`. `ebreak`: `0x00100073` | - |

The immediate of `fence` says which loads and stores it orders (Chapter 43). Plain `fence` is `0x0ff0000f`.

Nobody memorizes this table. You will soon recognize a few opcodes by sight, and look up the rest.

### Check yourself

1. How many instructions does the table contain?
2. Which two fields of an R-type instruction would you change to turn `add a0,a1,a2` into `sub a0,a1,a3`?

<details><summary>Answers</summary>

1. 10 + 9 + 5 + 3 + 6 + 2 + 1 + 1 + 1 + 2 = 40.
2. `funct7` becomes `0x20`, and `rs2` becomes 13, the number of `a3`.

</details>

## 10.2 Encoding with registers and short immediates

### R-type

Take `sub a2,a3,a4`. From Table 10.1: opcode `0x33`, `funct3` 0, `funct7` `0x20`. The registers are `rd` = 12, `rs1` = 13, `rs2` = 14. Write each field in binary, in the order of Figure 10.1:

```text
funct7   rs2    rs1    funct3  rd     opcode
0100000  01110  01101  000     01100  0110011
```

Regroup by fours, and read each group as a hexadecimal digit:

```text
0100 0000 1110 0110 1000 0110 0011 0011   =   0x40e68633
```

<figure>
<img src="../figures/fig10-2.svg" width="680" alt="The 32 bits of sub a2,a3,a4. Above, the fields: funct7 0x20, rs2 14, rs1 13, funct3 0, rd 12, opcode 0x33. Below, the same bits in groups of four, which are the digits 4 0 e 6 8 6 3 3. The borders of the fields and of the digits do not agree.">
<figcaption><b>Figure 10.2</b> The word <code>sub a2,a3,a4</code>. Above are the fields, and below the hexadecimal digits of the same bits.</figcaption>
</figure>

Notice the order. In assembly the destination comes first. In the word it stands to the right of the sources.

### I-type

Here a 12-bit immediate takes the place of `funct7` and `rs2`. For `addi a0,a1,-50`, first find -50 in 12 bits: 4096 - 50 = 4046 = `0xfce`.

```text
imm           rs1    funct3  rd     opcode
111111001110  01011  000     01010  0010011   =   0xfce58513
```

Loads have the same shape. In `lw a0,8(a1)` the immediate is the offset, and `a1` is `rs1`: `0x0085a503`.

The three shifts by a constant need only 5 bits for the amount, which stand in the place of `rs2`. The other 7 bits work like `funct7`, and there `0x20` marks `srai`.

### Why 12 bits

The word has 32 bits. The opcode takes 7, `funct3` 3, and two registers 10. What is left is 12. But is 12 a good number, or only what was left? We can look at real code. GCC's C library for RV32I has about 99,000 instructions. How many bits do its constants really need?

**Table 10.2** Constants in the C library that fit into shorter fields.

| used in | number | fit in 5 bits | fit in 8 bits |
|---|---|---|---|
| calculations | 18,383 | 48% | 72% |
| loads, as offset | 16,647 | 47% | 86% |
| stores, as offset | 13,884 | 40% | 85% |

Half of the constants are tiny. If the field had only 8 bits, a constant beyond it would need a second instruction. That would be 6.6% more instructions. (We left out constants that are already the lower half of a `lui` or `auipc` pair.) On the other side, constants that do not fit into 12 bits cost something today: `lui` and `auipc` are 3.6% of all instructions. A field of 16 bits could remove only some of them. In return it would take all of `funct3`, which gives each opcode eight instructions, and one bit more. So 12 is a good place to stop: most of the gain is reached, and the next bits are expensive.

This is how such questions are decided: count in real programs, then compare with the price. One library is a small sample, of course. The designers counted in many programs.

### Check yourself

1. Encode `add a0,a0,a1`, and compare with the beginning of this chapter.
2. Decode `0x00150513`.

<details><summary>Answers</summary>

1. `0000000 01011 01010 000 01010 0110011` = `0x00b50533`.
2. The last 7 bits of `0x513` are `0010011` = `0x13`. `rd` = 10, `funct3` = 0, `rs1` = 10, and the immediate is 1: `addi a0,a0,1`.

</details>

## 10.3 Stores and branches

### S-type

A store has two sources and no destination. It needs `rs1` for the address and `rs2` for the data, both in their usual places. The immediate gets what remains: the 7 bits at the top and the 5 bits where `rd` would be.

For `sw a1,-4(a0)`, -4 in 12 bits is `111111111100`. The upper 7 bits are `1111111`, and the lower 5 are `11100`:

```text
imm[11:5]  rs2    rs1    funct3  imm[4:0]  opcode
1111111    01011  01010  010     11100     0100011   =   0xfeb52e23
```

Splitting the immediate is awkward for people. For the hardware it costs nothing, since it only means that some wires go elsewhere. Moving `rs2` to a different place in each format would cost time.

### B-type

A branch does not store the address of its target. It stores the *distance* from itself. So the code works wherever it is loaded, and the number is small.

All instructions are at even addresses, so the lowest bit of the distance is always 0, and there is no need to store it. The 12 bits of the field hold bits 12 to 1 of a 13-bit number. That doubles the reach: from -4096 to +4094 bytes.

In RV32I, even the lowest *two* bits are 0, since every instruction has 4 bytes. Why store one of them? Because Section 10.6 adds instructions of 2 bytes, and a branch must reach them too. The designers paid half of the reach for that. On a processor without short instructions, a jump to an address that is not a multiple of 4 is an error, and the processor reports it (Chapter 12).

The order of the bits looks like a mistake:

<figure>
<img src="../figures/fig10-3.svg" width="620" alt="In an S-type instruction, bits 31 to 25 hold immediate bits 11 to 5, and bits 11 to 7 hold bits 4 to 0. In a B-type instruction, bit 31 holds bit 12, bits 30 to 25 hold 10 to 5, bits 11 to 8 hold 4 to 1, and bit 7 holds bit 11.">
<figcaption><b>Figure 10.3</b> The immediate bits of a store and of a branch. Ten of them have the same place in both. Only the colored ones differ.</figcaption>
</figure>

It is the S format with as few changes as possible. The sign must be in bit 31. Bits 10 to 1 stay where they were. That leaves one free place, the one of the old bit 0, and bit 11 goes there.

Does this trick matter? A circuit that builds the 32-bit immediate must choose, for each of its bits, among the places from which this bit can come. With the real formats, all 32 bits together have 70 such sources, if a fixed 0 counts as one. If branches and jumps kept their bits in the natural order, there would be 98. We described both circuits and let a tool (Yosys) build them from simple gates: 55 gates for the real order, and 126 for the natural one. The assembler must sort the bits once. The processor saves the gates forever.

Example: `bne a5,zero,-20`, the end of a loop. The number -20 in 13 bits is `1 1111 1110 1100`:

```text
bit 12 = 1     bits 10 to 5 = 111111     bits 4 to 1 = 0110     bit 11 = 1

imm[12|10:5]  rs2    rs1    funct3  imm[4:1|11]  opcode
1 111111      00000  01111  001     0110 1       1100011   =   0xfe0796e3
```

### Check yourself

1. Why can the instruction `beq a0,a1,L` not reach `L` if it is 10,000 bytes away? What could you write instead?
2. Decode `0x00b50863`.

<details><summary>Answers</summary>

1. The distance does not fit into 13 bits. Branch around a jump: `bne a0,a1,skip`, then `j L`, then the label `skip`. (The GNU assembler does this for you.)
2. The opcode is `0x63`. `rs1` = 10, `rs2` = 11, `funct3` = 0. The top 7 bits are 0, and the 5 low ones are `10000`: bits 4 to 1 are `1000`, so the distance is 16. `beq a0,a1,+16`.

</details>

## 10.4 Long immediates and jumps

### U-type and J-type

`lui` and `auipc` need no source register and no `funct3`, so 20 bits are free. They become bits 31 to 12 of the constant. With the 12 bits of `addi`, that makes exactly 32. For example, `lui a0,0x12345` is `0x12345537`. You can read the constant directly.

`jal` has 20 bits as well. Like a branch, it stores a distance without bit 0, so it has 21 bits and reaches about 1 MiB in each direction. Its bits are mixed too, again to match the other formats: bits 10 to 1 as in the I format, and bits 19 to 12 as in the U format.

`jalr` is I-type. Its offset counts single bytes, and nothing is left out. `ret`, which is `jalr x0,0(ra)`, becomes `0x00008067`.

### Pairs of instructions

What if a function is farther away than 1 MiB? Then two instructions share the distance, as with large constants. `auipc` adds the upper 20 bits to `pc`, and `jalr` adds the lower 12:

```text
auipc ra,0x13        # ra = pc + 0x13000
jalr  ra,-4(ra)      # jump to pc + 0x12ffc
```

The same rounding as in Section 8.4 applies: `0x12ffc` has bit 11 set, so the upper part is one larger. With a load or `addi` in second place, the pair reaches any variable within about 2 GiB.

The compiler does not know the distance to a function in another file, so for `call` it plans for the long pair. The linker, which puts the files together, sees that most functions are near and shortens the pair to one `jal`. This is called **linker relaxation**. Chapter 14 returns to it.

**Table 10.3** How far each form reaches.

| form | bits | reach from `pc` |
|---|---|---|
| branch | 13 | -4096 to +4094 bytes |
| `jal` | 21 | about ±1 MiB |
| `auipc` and a second instruction | 32 | about ±2 GiB, all addresses on RV32 |

<figure>
<img src="../figures/fig10-4.svg" width="680" alt="How far each form reaches in both directions, on a scale where each step doubles the distance. A branch reaches 4 KiB, jal 1 MiB, and auipc with a second instruction 2 GiB.">
<figcaption><b>Figure 10.4</b> The reach of Table 10.3 on a logarithmic scale.</figcaption>
</figure>

### Check yourself

1. Decode `0x00000013`. What is it for?
2. Which pair calls a function at distance `0x2800` from the `auipc`?

<details><summary>Answers</summary>

1. `addi x0,x0,0`, which is `nop`.
2. The lower 12 bits `0x800` count as -2048, so the upper part is 3: `auipc ra,3` and `jalr ra,-2048(ra)`. (0x3000 - 0x800 = 0x2800.)

</details>

## 10.5 Decoding

A program that turns machine code back into assembly is a **disassembler**. You already use one: `objdump -d`. The method, by hand or in C, is always the same:

1. Take the lowest 7 bits and find the group in Table 10.1. The format follows.
2. Take `funct3`, and `funct7` if the group needs it.
3. Take the registers that this format has.
4. Put the immediate together, and extend its sign.

Try it with `0x00c5a783`. In binary, grouped from the right:

```text
0000 0000 1100 0101 1010 0111 1000 0011
opcode  0000011 = 0x03     a load, format I
rd      01111   = 15       a5
funct3  010     = 2        lw
rs1     01011   = 11       a1
imm     000000001100 = 12

lw a5,12(a1)
```

A few habits help in reading dumps. The last two hexadecimal digits contain the opcode and bit 7, which is usually the lowest bit of `rd`, so `0x13` and `0x93` are both the `addi` group, `0x03` and `0x83` are loads, and `0x23` and `0xa3` stores. A word that starts with `f` often has a small negative immediate. In a dump of single *bytes*, remember that RISC-V stores instructions in little-endian order: `0x00c5a783` appears as `83 a7 c5 00`.

### Fields in C

A field is a shift and a mask (Section 2.5):

```c
uint32_t bits(uint32_t w, int lo, int len) { return w >> lo & ((1u << len) - 1); }

uint32_t opcode = bits(w, 0, 7), rd = bits(w, 7, 5), rs1 = bits(w, 15, 5);
```

The immediate of the I format needs its sign as well. Move the sign bit of the field to the top of the word, then shift back with an arithmetic shift (Figure 10.5):

```c
int32_t extend(uint32_t v, int n) { return (int32_t)(v << (32 - n)) >> (32 - n); }

int32_t imm = extend(bits(w, 20, 12), 12);
```

<figure>
<img src="../figures/fig10-5.svg" width="680" alt="Four rows of 32 bits. The word 0xfce58513 has the immediate 111111001110 in its top 12 bits. After bits(w, 20, 12), the field is at the bottom with zeros above it: 0x00000fce, which is 4046. After the shift to the left by 20, the field is at the top again and the rest is 0. After the arithmetic shift to the right by 20, copies of the sign bit fill the upper 20 bits: 0xffffffce, which is -50.">
<figcaption><b>Figure 10.5</b> <code>extend</code> at work on the word <code>0xfce58513</code>, which is <code>addi a0,a1,-50</code>. The shift back fills the upper bits with copies of the sign.</figcaption>
</figure>

For the other formats, first put the pieces in place with `<<` and `|`, then extend.

It is tempting to declare a `struct` with bit-fields (`uint32_t opcode : 7;`) instead. But the C standard lets each compiler choose the order in which bit-fields are placed in a word. Shifts and masks on unsigned values mean the same everywhere.

### Illegal instructions

Only about 4.5% of all 32-bit words are RV32I instructions. What does a processor do with a word that it does not know? Normally it stops the program and jumps to a handler in the operating system, a mechanism that Chapter 12 explains. The word `0x00000000` is never valid, on purpose, and on a processor without instructions longer than 32 bits neither is `0xffffffff`. A program that jumps by mistake into empty memory is caught at once.

But "normally" is not "always". The manual calls words without a meaning **reserved**, and it says that the behavior of a processor that decodes one is *unspecified*. It may trap, do nothing, or do something else. Checking every field costs gates, and a designer may be tempted to leave a check out.

What can go wrong became visible in 2024. Researchers at the CISPA institute in Germany ran the same random instructions on several RISC-V chips and compared the results. On the C910 core of the company T-Head, some faulty vector store instructions wrote directly to *physical* memory, past the protection between programs (Chapter 31). Any program could change any byte of the machine. They called the bug GhostWrite. It cannot be repaired by an update, because the decoder is made of gates. The only remedy is to switch the vector unit off. In the authors' test on this chip, some vector library functions, such as copying memory, then became up to 33% slower. They measured only such small routines, not whole programs.

Two lessons follow. A decoder, in software or hardware, must check *all* fields. And tests with valid programs are not enough. You must also feed it words that nobody should ever use. The last test of this chapter's lab counts how many of all $2^{32}$ words you accept.

### Check yourself

1. Decode `0x40155513`.
2. The bytes `13 05 05 fe` stand in memory. Which instruction is it?

<details><summary>Answers</summary>

1. Opcode `0x13`, `funct3` 5, and the top 7 bits are `0x20`, so it is `srai`. `rd` = 10, `rs1` = 10, and the amount is 1: `srai a0,a0,1`.
2. The word is `0xfe050513`: `addi`, `rd` = 10, `rs1` = 10. The immediate `0xfe0` is 4064 - 4096 = -32. `addi a0,a0,-32`.

</details>

## 10.6 Compressed instructions

Many instructions carry little information. `addi a0,a0,1` names the same register twice, and its constant needs 2 of 12 bits. The C extension gives such common cases a second, 16-bit form. The assembler uses it by itself where possible. In disassembled code you recognize these instructions by the short words, or by names that begin with `c.`:

```text
0505      c.addi a0,1          the same as  addi a0,a0,1
852e      c.mv   a0,a1         the same as  add  a0,x0,a1
4188      c.lw   a0,0(a1)      the same as  lw   a0,0(a1)
8082      c.jr   ra            the same as  ret
```

How does the processor know the length, if 2-byte and 4-byte instructions are mixed? The lowest two bits tell it. All 32-bit instructions end in `11`. The 16-bit ones end in `00`, `01`, or `10`. (Look at Table 10.1: every opcode ends in `11`.) The processor reads two bytes, checks two bits, and knows where the next instruction starts. (If bits 4 to 2 are also `111`, the instruction is longer than 32 bits. Those are the four groups marked "longer" in Figure 10.8. No processor in this book uses them.) An x86 processor has to examine much more.

### One short instruction by hand

To fit into 16 bits, something has to go. Most short forms use the destination as the first source. The constants are small. Many forms have only 3 bits for a register and can name just the eight registers `x8` to `x15`: `s0`, `s1`, and `a0` to `a5`. That is one reason why compilers prefer `a5` to `t0` for temporary values, as you may have noticed in GCC's code.

Two examples show how tightly the bits are packed. `c.addi` has a 6-bit constant, whose sign is again far from the rest:

```text
c.addi a0,-3
funct3  imm[5]  rd     imm[4:0]  op
000     1       01010  11101     01     =   0x1575
```

`c.lw` names both registers with 3 bits, as the number minus 8. Its offset must be a multiple of 4, so the two lowest bits are not stored, and 5 bits reach from 0 to 124:

```text
c.lw a5,20(a0)                          20 = 0010100
funct3  imm[5:3]  rs1  imm[2]  imm[6]  rd   op
010     010       010  1       0       111  00     =   0x495c
```

Every short instruction does what one 32-bit instruction does. (Only a short call differs a little: it saves `pc + 2`, the address after itself.) So the hardware can translate it to the long form first, and the rest of the processor does not need to know.

### What it saves, and what it costs

If a fraction *f* of the instructions shrinks from 4 bytes to 2, the program becomes smaller by *f*/2. In GCC's C library, 58.5% of the instructions are short, and the code is 29.3% smaller. The number of instructions stays the same. The gain lies in fetching: fewer bytes to read, and more of the program in the fast memory near the processor. The manual, which quotes Andrew Waterman, one of the designers, says that it avoids 20% to 25% of the misses there. In his simulations, the gain in speed was almost as large as from doubling that memory. But mind the limits: he simulated a simple processor with small instruction memories of 1 to 16 KiB. Large cores today have more, so they probably gain less.

The price is that a 32-bit instruction may now start at an address that is not a multiple of 4. For a small processor that is a nuisance. An instruction may lie half in one memory word and half in the next, or even across two pages, of which the second is missing.

For a wide processor it is a real problem. Suppose that it reads 16 bytes at once and wants to decode all instructions in them in the same cycle. Without short instructions, they start at bytes 0, 4, 8, and 12. With them, there are 8 possible places. Whether an instruction starts at one place depends on the place before:

> A place is a start if the one before it was the second half of a long instruction, or was itself a short instruction.

<figure>
<img src="../figures/fig10-6.svg" width="680" alt="Sixteen bytes as eight halfwords: 0505, 8633, 40e6, 852e, 8513, fce5, 4188, 8082. By their own last two bits, only places 1 and 4 look long. Going from left to right, instructions start at places 0, 1, 3, 4, 6, and 7. Places 2 and 5 look like short instructions, but they are second halves.">
<figcaption><b>Figure 10.6</b> Sixteen bytes with six instructions from this chapter. The bits of a place alone do not tell whether an instruction starts there.</figcaption>
</figure>

Figure 10.6 shows an example. So the answer for the last place seems to need all others first, a chain of 8 steps. Two tricks help, and a processor can use both.

- It can begin to decode at *all* 8 places while it is still finding the starts, and throw away the wrong results later. That saves time and costs decoders and energy.
- It can find the starts faster than one by one. For each place there are only two cases: it is a start, or it is not. A small circuit can work out what follows for a *pair* of places in both cases, without waiting. Two pairs are then joined into a group of four, and two groups of four into eight. That takes $\log_2 8 = 3$ steps instead of 8 (Figure 10.7). Chapter 18 uses the same idea to add quickly.

<figure>
<img src="../figures/fig10-7.svg" width="680" alt="A tree over the eight places. Each box answers for both cases whether an instruction starts right after its group. Row 0: yes, yes, no, yes, yes, yes, yes, yes, no, yes, yes, yes, yes, yes, yes, yes. Row 1: no, no, yes, yes, yes, yes, yes, yes. Row 2: yes, yes, yes, yes. Row 3: yes, yes.">
<figcaption><b>Figure 10.7</b> The second trick for the bytes of Figure 10.6. Every box holds the answer for both cases, so no box waits for its left neighbor.</figcaption>
</figure>

Is it worth it? In 2023, Qualcomm proposed to remove the C extension from the standard profile for large processors, and to use its three quarters of the encoding space for more powerful 32-bit instructions. Others, among them SiFive, wanted to keep it. RVA23, the profile that was ratified in 2024, still requires it. Qualcomm's point was not that the start bits cannot be found. It was what else one could buy with the same gates and the same bits. The other side pointed to the smaller code, and to all the programs that already use the extension.

For microcontrollers, where flash memory costs money, newer extensions go further. `cm.push {ra,s0-s2},-16` of Zcmp stores four registers and moves `sp`, in 16 bits. But this is no longer one simple operation. The processor must split it into steps, as x86 does, and be able to repeat it if an interrupt comes in the middle. That is why it is meant only for small processors.

### Check yourself

1. These bytes are in memory, starting at an instruction: `05 05 63 08 b5 00 82 80`. Where does each instruction start?
2. Can `addi t0,t1,1` be a compressed instruction?

<details><summary>Answers</summary>

1. `05 05` is the halfword `0x0505`, which ends in `01`: 2 bytes. `63 08` is `0x0863`, which ends in `11`: 4 bytes, the word `0x00b50863`. Then `0x8082`, ending in `10`: 2 bytes. They start at offsets 0, 2, and 6.
2. No. The source and the destination differ.

</details>

## 10.7 Room for new instructions

An instruction set lives for decades, so its designers must leave space. The space has levels, like a building with floors and rooms.

<figure>
<img src="../figures/fig10-8.svg" width="660" alt="The 32 groups by opcode bits 6 to 5 (rows) and 4 to 2 (columns). RV32I uses 11: load, fence, calculation with constant, auipc, store, calculation, lui, branch, jalr, jal, system. Four are custom, one is reserved, four mean longer instructions, the others belong to standard extensions.">
<figcaption><b>Figure 10.8</b> The groups of 32-bit instructions, by opcode bits 6 to 2. Bits 1 and 0 are always <code>11</code>. Four groups mark instructions longer than 32 bits.</figcaption>
</figure>

A new *group* is expensive: 28 exist, and only one is still free. Inside a group there is much more room. It depends on how many bits the new instruction needs for itself.

**Table 10.4** The price of one new instruction in a group of $2^{25}$ words.

| form | bits it keeps for its operands | how many fit into one group |
|---|---|---|
| three registers, like `add` | 15 | 1024 |
| four registers, like `fmadd.s`, which computes `a * b + c` | 20, and 3 for the rounding | 4 |
| two registers and 12 bits of constant | 22 | 8 |
| one register and 20 bits of constant, like `lui` | 25 | 1 |

This is why extensions for bit manipulation or cryptography add dozens of three-register instructions without a new group, while each new instruction with a long constant leads to long debates.

Room is only half of the price. The other half is hardware. The registers of a simple processor can deliver two values per cycle, because no RV32I instruction reads more than two. `fmadd.s` reads three. So the floating-point registers need a third exit, with wires from every register to it, and all other instructions carry that cost along. An instruction that writes two registers has the same problem at the entrance. Ask of each proposal how many registers it reads and writes, and how much work must fit into one cycle.

### Your own instructions

Four groups have a special status. *Custom-0* to *custom-3*, with opcodes `0x0b`, `0x2b`, `0x5b`, and `0x7b`, are promised never to be used by a standard extension. A company or a student can put instructions there without fear of a later conflict with the standard. The assembler can produce them without being changed:

```text
.insn r 0x0b, 0, 0, a0, a1, a2       # R format: opcode, funct3, funct7, rd, rs1, rs2
```

This gives the word `0x00c5850b`. The promise says nothing about *two companies*. Both may use the same word for different things, and in practice they do. So a program with custom instructions runs only on the chip for which it was built. That is fine for a control processor inside a product, whose software comes from the same company. This is one of the main uses of RISC-V in industry today. It would be a disaster for an app store.

### Instructions that a processor does not know

A program with a new instruction meets an old processor. There are three possible ends:

- **It is an illegal instruction.** The processor stops the program, and the system reports an error.
- **The system emulates it.** The handler in the operating system or firmware reads the word, decodes it like your lab, computes the result in software, and continues the program behind it (Figure 10.9 and Chapter 12). The program never notices, except for the time: it takes a hundred or more instructions instead of one. Misaligned loads are often treated in this way.
- **It is a hint.** An instruction such as `addi x0,a0,5` is valid but has no effect, because its result goes to `x0`. The manual reserves many of these as **hints**. A new processor may read a hint as advice, for example "I will soon need this address". An old one runs it as a `nop`. (A relative is `pause`, "this loop is waiting, save power". It is the word `0x0100000f`, a `fence` that orders nothing.)

<figure>
<img src="../figures/fig10-9.svg" width="680" alt="Left, a program with three instructions. The processor does not know the middle one, 0x00c5850b. It jumps to the handler on the right, which reads the word, decodes it as opcode 0x0b, rd a0, rs1 a1, rs2 a2, computes the result and writes it to a0, and continues the program 4 bytes further, at the third instruction.">
<figcaption><b>Figure 10.9</b> The second case, emulation. The word is the custom instruction from above.</figcaption>
</figure>

A careful program does not rely on any of them. It asks the system once, at the start, which extensions exist, and then chooses between two versions of a function. The C library does this for `memcpy`.

### Check yourself

1. You add an instruction for your own processor and choose an unused `funct7` in group `0x33`. It works. Why is it still a bad idea?

<details><summary>Answer</summary>

1. A future standard extension may give this word another meaning. Then the same program behaves differently on your processor and on standard ones. The custom groups exist to avoid that.

</details>

## 10.8 Encoding in other instruction sets

RISC-V's designers could look back at 50 years of attempts. The two most important alternatives chose differently.

**x86** began in 1978 with instructions of 1 to 6 bytes, for a processor that read memory slowly. Everything since was added with prefixes, bytes that change the meaning of what follows. Today an instruction has 1 to 15 bytes: prefixes, opcode, one or two bytes that describe the operands, an offset, and a constant. The length is known only after several of these bytes have been examined.

**Arm** started over when it went to 64 bits in 2011. Its older 32-bit processors had a mixed 16- and 32-bit encoding, much like RISC-V's C extension. For the new set, Arm dropped it: every instruction has 4 bytes. To keep programs small, it makes each instruction do more. One can add with a shift, load two registers, or load and move the pointer.

**Table 10.5** Three answers.

| | x86-64 | Arm, 64 bits | RISC-V with C |
|---|---|---|---|
| length in bytes | 1 to 15 | 4 | 2 or 4 |
| the length is known from | several bytes | nothing to know | two bits |
| dense code by | short common forms | more work per instruction | short common forms |
| constant in an `add` | up to 32 bits | 12 bits, may be shifted by 12 | 12 bits, signed |
| free room for others | little | reserved by Arm | four groups |

How much does the x86 way cost? For a long time, its fast processors could decode only four instructions per cycle, while Apple's M1 decoded eight in 2020. But the engineers found ways around the problem. Processors remember where instructions begin after the first time. Since 2011, Intel's large cores keep a small memory of instructions that are *already decoded*, so that a loop needs no decoder at all. AMD does the same. Intel's Lion Cove core of 2024 decodes eight per cycle.

Is there a number for the cost? Hirki and others (2016) estimated that the decoders of an Intel Haswell processor take 3% to 10% of the chip's power when a program does not fit into the memory of decoded instructions. Blem and others (2013) compared two Arm and two x86 chips and called the choice between RISC and CISC "largely irrelevant" for speed and energy: what counts is how the chip is built. Both studies looked at chips of their time, and neither at microcontrollers, where a decoder is a larger part of the whole. So the encoding has not stopped x86, but it is not free.

### Check yourself

1. Why can Apple's decoder be made wider more easily than Intel's?
2. Waterman found in 2016 that RISC-V programs with the C extension are smaller than those for 64-bit Arm, yet both have simple instructions. Where does the difference come from?

<details><summary>Answers</summary>

1. Every instruction has 4 bytes. The second decoder starts at byte 4, the third at byte 8, without waiting for the first. On x86, the start of the second instruction depends on the length of the first.
2. More than half of RISC-V's instructions take 2 bytes. Arm needs fewer instructions, but each takes 4.

</details>

## 10.9 Code as data

Since instructions are numbers in memory, a program can *write* them. This function creates a new function that adds a chosen constant:

```c
static uint32_t code[2];

int (*make_adder(int k))(int) {                        // k from -2048 to 2047
    code[0] = (uint32_t)k << 20 | 10 << 15 | 10 << 7 | 0x13;   // addi a0,a0,k
    code[1] = 0x00008067;                              // ret
    __asm__ volatile("fence.i" ::: "memory");          // see the new instructions
    return (int (*)(int))(uintptr_t)code;
}
```

`make_adder(5)(10)` returns 15, and after `make_adder(-3)`, the same address holds a function that subtracts 3. We ran it on the simulated RV32 machine.

This looks like a trick, but large systems depend on it. A browser translates JavaScript into machine code while the page runs. This is called **just-in-time compilation** (JIT). The Linux kernel compiles small filter programs for network packets, and it replaces instructions in its own code at the start, when it knows which extensions the processor has.

Two problems come with it:

- **The processor may already have read the old instructions.** Fast processors keep instructions and data in separate memories, and the store changes only the data side (Figure 10.10). The instruction `fence.i` says: from here on, fetch what the stores have written. It works only for the core that executes it. Other cores must do the same, so on Linux a program asks the kernel for this service.
- **Memory that is writable and executable is what attackers want** (Section 9.8). So systems allow a page to be only one of the two at a time. A JIT compiler must switch between them, and it is a popular target for attacks.

<figure>
<img src="../figures/fig10-10.svg" width="680" alt="A core with two separate memories. make_adder(-3) stores the word 0xffd50513, addi a0,a0,-3. The store reaches only the memory for data. The memory for instructions still holds the old word 0x00550513, addi a0,a0,5, and the core fetches that one. After fence.i, the core fetches the new word.">
<figcaption><b>Figure 10.10</b> After <code>make_adder(5)</code>, the program calls <code>make_adder(-3)</code>. The store changes only the side of the data.</figcaption>
</figure>

### Check yourself

1. `make_adder` puts `k` into the word with `(uint32_t)k << 20`. Why is no mask needed for a negative `k`?
2. x86 processors do not need an instruction like `fence.i`. What must their hardware do instead?

<details><summary>Answers</summary>

1. The shift pushes the upper 20 bits out of the word. The lower 12 bits remain, and they are the two's complement form that the field needs.
2. It must watch every store and check whether it hits an address whose instructions have already been fetched. If so, it throws them away and fetches again. The convenience costs hardware that is busy all the time.

</details>

## Summary

- RV32I has six formats of 32 bits. The opcode gives the group, and `funct3` and `funct7` give the instruction.
- Register fields and the sign bit have fixed places, so that the hardware can start before decoding is finished.
- Branches and jumps store a distance in units of 2 bytes. Branches reach 4 KiB, `jal` 1 MiB, and pairs with `auipc` 2 GiB.
- To decode: opcode, `funct3`, `funct7`, registers, immediate, sign.
- The lowest two bits give the length: `11` means 32 bits, anything else 16. (Longer instructions are planned: they also have `111` in bits 4 to 2.)
- With the C extension, code shrinks by about 30%. In return, a wide processor must find out where instructions start.
- A new instruction costs room according to the bits of its operands. Three registers are cheap, and long constants are expensive.
- x86 pays for its free lengths with complex decoders and memories for decoded instructions. Arm's 64-bit set has one length and does more per instruction.
- Most words are not RV32I instructions, and a processor normally refuses words that it does not know. Some groups are reserved for your own instructions.

The chapter leaves out the smaller extensions Zcb and Zcmt, and the standard ways to attach your own unit to an existing core, such as CV-X-IF.

## Lab 10: A decoder for RV32I

**Goal.** Write a function that takes any 32-bit word and says which instruction it is, and one that expands short instructions. **Time:** about 150 minutes. **Files:** [lab-10.zip](https://leorium.com/arch/downloads/lab-10.zip). Unpack it, and open a terminal in its folder.

```bash
sh run.sh
```

This decoder is step 1 of a simulator that you extend in later labs, so keep your solution. The tests compare it with 255 instructions produced by the GNU assembler. At the start, 3 of 27 checks pass.

**Part 1. On paper (20 minutes).** Encode three instructions and decode two distances. Write the results into `predict.h`.

**Part 2. Immediates (30 minutes).** In `lab.c`, write `imm_s`, `imm_b`, `imm_u`, and `imm_j`, with Figure 10.1 next to you. `bits` and `extend` are given. *Hint:* if only negative numbers fail, check the second argument of `extend`.

**Part 3. The decoder (60 minutes).** The type `struct insn` in `rv32i.h` says what `decode` must return. Loads are done as an example. Add one group at a time and run the tests after each. The last check counts how many of all $2^{32}$ words you accept. If your count is too high, you forgot to check a field. If it is too low, you refuse something valid. For `fence`, check only the opcode and `funct3`.

**Part 4. A tool (10 minutes).** Give the script a file, and it disassembles it with your decoder. Try your Lab 9. Each `call` appears as `auipc ra,0x0` and `jalr ra,0(ra)`, because the linker has not filled in the distance yet.

```bash
sh run.sh ../lab-09/lab.S
```

**Part 5. Short instructions (30 minutes).** Write `expand`, which turns `c.addi`, `c.lw`, `c.mv`, and `c.jr` into the 32-bit instruction with the same effect, and returns 0 for every other halfword. Then write `starts`, which finds the instructions in a mixed stream. *Hint:* the section "One short instruction by hand" has the layouts of the first two. `c.mv` and `c.jr` share one: `1000`, `rd` or `rs1` (5 bits), `rs2` (5 bits), `10`. If `rs2` is 0, it is `c.jr`, and register 0 is not allowed there. A `c.mv` *to* register 0 has no effect, but expand it like the others.

**Questions to answer afterward.** (a) The output says `jalr zero,0(ra)` where your source had `ret`. Who made the change, and when? (b) Which single check in your code refuses `mul a0,a1,a2`? (c) Compute the fraction of all words that have the opcode `0x6f`, without a program. (d) Your `starts` goes from left to right. Which places of a block could a circuit examine at the same time, and which result must it wait for?

<details><summary>Solution and answers (open after trying)</summary>

```c
#define W1 0x00f2c433
#define W2 0xff977693
#define W3 0xfe648ba3
#define D4 -36
#define D5 -2048

```

```c
int32_t imm_i(uint32_t w) { return extend(bits(w, 20, 12), 12); }
int32_t imm_s(uint32_t w) { return extend(bits(w, 25, 7) << 5 | bits(w, 7, 5), 12); }
int32_t imm_b(uint32_t w) { return extend(bits(w, 31, 1) << 12 | bits(w, 7, 1) << 11 | bits(w, 25, 6) << 5 | bits(w, 8, 4) << 1, 13); }
int32_t imm_u(uint32_t w) { return (int32_t)(w & 0xfffff000); }
int32_t imm_j(uint32_t w) { return extend(bits(w, 31, 1) << 20 | bits(w, 12, 8) << 12 | bits(w, 20, 1) << 11 | bits(w, 21, 10) << 1, 21); }
```

```c
struct insn decode(uint32_t w) {
    static const enum op branches[8] = {BEQ, BNE, ILLEGAL, ILLEGAL, BLT, BGE, BLTU, BGEU};
    static const enum op loads[8] = {LB, LH, LW, ILLEGAL, LBU, LHU, ILLEGAL, ILLEGAL};
    static const enum op stores[8] = {SB, SH, SW};
    static const enum op immediate[8] = {ADDI, SLLI, SLTI, SLTIU, XORI, SRLI, ORI, ANDI};
    static const enum op registers[8] = {ADD, SLL, SLT, SLTU, XOR, SRL, OR, AND};
    const struct insn illegal = {ILLEGAL, 0, 0, 0, 0};
    uint32_t opcode = bits(w, 0, 7), f3 = bits(w, 12, 3), f7 = bits(w, 25, 7);
    uint8_t rd = bits(w, 7, 5), rs1 = bits(w, 15, 5), rs2 = bits(w, 20, 5);
    struct insn i = illegal;
    switch (opcode) {
    case 0x37: return (struct insn){LUI, rd, 0, 0, imm_u(w)};
    case 0x17: return (struct insn){AUIPC, rd, 0, 0, imm_u(w)};
    case 0x6f: return (struct insn){JAL, rd, 0, 0, imm_j(w)};
    case 0x67: if (f3 == 0) i = (struct insn){JALR, rd, rs1, 0, imm_i(w)}; break;
    case 0x63: i = (struct insn){branches[f3], 0, rs1, rs2, imm_b(w)}; break;
    case 0x03: i = (struct insn){loads[f3], rd, rs1, 0, imm_i(w)}; break;
    case 0x23: i = (struct insn){stores[f3], 0, rs1, rs2, imm_s(w)}; break;
    case 0x13:
        i = (struct insn){immediate[f3], rd, rs1, 0, imm_i(w)};
        if (f3 == 1 || f3 == 5) {                        /* the shifts: rs2 is the amount */
            i.imm = rs2;
            if (f3 == 5 && f7 == 0x20) i.op = SRAI;
            else if (f7 != 0) return illegal;
        }
        break;
    case 0x33:
        i = (struct insn){registers[f3], rd, rs1, rs2, 0};
        if (f7 == 0x20 && f3 == 0) i.op = SUB;
        else if (f7 == 0x20 && f3 == 5) i.op = SRA;
        else if (f7 != 0) return illegal;
        break;
    case 0x0f: if (f3 == 0) i.op = FENCE; break;
    case 0x73: if (w == 0x00000073) i.op = ECALL; else if (w == 0x00100073) i.op = EBREAK; break;
    }
    return i.op == ILLEGAL ? illegal : i;
}
```

```c
uint32_t expand(uint16_t h) {
    uint32_t op = bits(h, 0, 2), f3 = bits(h, 13, 3), rd = bits(h, 7, 5), rs2 = bits(h, 2, 5);
    if (op == 1 && f3 == 0) {                            /* c.addi */
        uint32_t imm = (uint32_t)extend(bits(h, 12, 1) << 5 | bits(h, 2, 5), 6);
        return imm << 20 | rd << 15 | rd << 7 | 0x13;
    }
    if (op == 0 && f3 == 2) {                            /* c.lw */
        uint32_t imm = bits(h, 5, 1) << 6 | bits(h, 10, 3) << 3 | bits(h, 6, 1) << 2;
        return imm << 20 | (bits(h, 7, 3) + 8) << 15 | 2 << 12 | (bits(h, 2, 3) + 8) << 7 | 0x03;
    }
    if (op == 2 && bits(h, 12, 4) == 8) {
        if (rs2 != 0) return rs2 << 20 | rd << 7 | 0x33;  /* c.mv: add rd,x0,rs2 */
        if (rd != 0) return rd << 15 | 0x67;              /* c.jr: jalr x0,0(rs1) */
    }
    return 0;
}

int starts(const uint16_t *code, int n, int *where) {
    int count = 0;
    for (int i = 0; i < n;) {
        int length = (code[i] & 3) == 3 ? 2 : 1;          /* in halfwords */
        if (i + length > n) break;
        where[count++] = i;
        i += length;
    }
    return count;
}
```

(a) The assembler. `ret` is a pseudo-instruction, and only the real instruction is in the machine code. `objdump` knows the usual names and prints `ret` again. (b) The check of `funct7` in group `0x33`. The M extension uses `funct7` = 1. (c) Seven bits are fixed and the others are free, so it is 1/128, about 0.8%. (d) Whether a halfword *would* be short can be seen from its own two bits, for all places at once. Whether an instruction really starts there depends on the place before it.

</details>

## Quiz 10

Allow 60 minutes, on paper, with Figure 10.1 and Table 10.1 beside you. Questions 9 to 12 are of the kind that a graduate course asks.

1. Encode `and t0,s1,a7`.

2. Encode `lbu a4,-1(a5)`.

3. Encode `sh a0,34(sp)`.

4. Decode `0xff010113`. Where have you seen it?

5. Decode `0x00000463`. What is odd about this instruction?

6. A branch at address `0x1000` has the word `0xfe000ee3`. What is the address of its target?

7. A new instruction set has 64 registers and otherwise the fields of the I format. How many bits remain for the immediate, and what is its range?

8. A processor reads the halfwords `0x4501`, `0x0533`, `0x00b5`, `0x8082`. How many instructions are these?

9. A processor fetches 16 bytes, the halfwords `0x00b6`, `0x07b3`, `0x00ea`, `0x873e`, `0x438c`, `0x17f1`, `0x147d`, `0x4ce3`. The block before it ended in the middle of a long instruction. Where do instructions start, and does this block end in the middle of one? What would a processor find that forgot the first piece of information?

10. A colleague wants to give RISC-V 64 integer registers. (a) What remains for the immediates of the I, S, B, and U formats, if the opcode and `funct3` stay? (b) How far can a branch reach then? (c) The R format still fits. What does it lose? (d) The colleague says that the larger number of registers will make up for it. How would you test that, before anyone builds a chip?

11. A team proposes the instruction `lwx rd, rs1, rs2, shift`: it loads a word from `rs1 + (rs2 << shift)`, with `shift` from 0 to 3. Another team proposes `lwpc rd, imm20`: it loads a word from `pc` plus a 20-bit constant times 4. Compare how much room they take. Then name one cost of each that has nothing to do with encoding.

12. A chip's decoder does not check `funct7` for `add`, so 126 of the 128 values behave like an `add`, though they are reserved. All programs run correctly. (a) Why does no ordinary test find this? (b) Why is it a problem in five years? (c) Describe a test that finds it on a finished chip, without knowledge of its inside.

<details><summary>Answers</summary>

1. `t0` = 5, `s1` = 9, `a7` = 17: `0000000 10001 01001 111 00101 0110011` = `0x0114f2b3`.

2. `111111111111 01111 100 01110 0000011` = `0xfff7c703`.

3. 34 = `000000100010`. The upper 7 bits are `0000001`, the lower 5 `00010`: `0000001 01010 00010 001 00010 0100011` = `0x02a11123`.

4. `addi sp,sp,-16`, the first line of many functions.

5. `beq x0,x0,+8`. The branch is always taken, since `x0` equals itself. `j` does the same with a longer reach.

6. Opcode `0x63`, `funct3` 0, and both registers `x0`: another `beq x0,x0`. The distance: bit 12 is 1, bits 10 to 5 are `111111`, bits 4 to 1 are `1110`, and bit 11 is 1. That is -4, so the target is `0xffc`, the instruction before it.

7. Two registers now take 12 bits: 32 - 7 - 3 - 12 = 10 bits, from -512 to 511.

8. Three. `0x4501` ends in `01`, so it is short. `0x0533` ends in `11`, so it is the first half of `0x00b50533`. `0x8082` is short.

9. The first halfword is a second half, although its own bits (`10`) look like a short instruction. Starts: halfwords 1 (`0x07b3`, long, with 2), 3, 4, 5, 6 (all short), and 7 (`0x4ce3`, ends in `11`, long). So the block ends in the middle of an instruction. Without the first piece of information, the processor would take halfword 0 for a short instruction. The rest would come out the same here, but it would execute one instruction that does not exist.

10. (a) Each register field grows by one bit. I and S have two, so 10 bits remain; B also has 10. U has one: 19 bits. Now 10 + 19 = 29, so a `lui` pair no longer makes 32 bits. (b) Bits 10 to 1: from -1024 to +1022 bytes, a quarter. (c) `funct7` shrinks to 4 bits, so a group has 128 operations instead of 1024. (d) Change the compiler, not the chip. Compile real programs for both versions, run them on a simulator, and compare the instructions executed, the loads and stores, and the size of the code. (Compilers with 32 registers rarely run out, so expect a small gain.)

11. `lwx` has three registers and 2 bits: 17 bits of operands, so $2^{17}$ words, 1/256 of a group. `lwpc` has 25 bits: a whole group, and only one is free. Costs beyond the encoding: `lwx` needs a shift and an addition before the memory access, which may lengthen the cycle. (It reads only two registers, but the matching store would read three.) `lwpc` needs a data path from the `pc` to the address of memory, and it works only if the data lies near the code.

12. (a) No compiler produces these words. (b) A later extension gives one of them a meaning. (The M extension did just that with `funct7` = 1.) A program that asks "does it trap?" gets a wrong answer, and a program that uses the new instruction gets sums without any error message. (c) Execute random words, with a handler that catches the trap, and compare the registers and memory afterward with a simulator that is known to be strict. This is how GhostWrite was found, by comparing chips with each other.

If you missed question 1 or 2, reread Section 10.2. For 3 to 6, reread 10.3 and 10.5; for 7 and 10, 10.2; for 8 and 9, 10.6; for 11, 10.7; and for 12, 10.5.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| encoding | 編碼 | instruction format | 指令格式 |
| field | 欄位 | opcode | 運算碼 |
| decode, decoder | 解碼、解碼器 | disassembler | 反組譯器 |
| compressed instruction | 壓縮指令 | illegal instruction | 非法指令 |
| linker relaxation | 連結器鬆弛 | hint | 提示指令 |
| reserved encoding | 保留編碼 | custom instruction | 自訂指令 |
| emulation | 模擬執行 | just-in-time compilation | 即時編譯 |
| variable-length encoding | 可變長度編碼 | instruction boundary | 指令邊界 |

## References

1. David A. Patterson and John L. Hennessy, *Computer Organization and Design: The Hardware/Software Interface*, RISC-V Edition, 2nd ed., Morgan Kaufmann, 2021. Section 2.5, "Representing Instructions in the Computer", pp. 87–95; Section 2.10, "RISC-V Addressing for Wide Immediates and Addresses", pp. 120–128. The formats and addressing.
2. RISC-V International, *The RISC-V Instruction Set Manual, Volume I: Unprivileged Architecture*, version 20260120, 2026. Section 1.5, "Base Instruction-Length Encoding", p. 18, for the rules for longer instructions; Section 2.2, "Base Instruction Formats", p. 25; Section 2.3, "Immediate Encoding Variants", pp. 26–27, which also explains why the immediate bits are placed as they are; Chapter 28, "'C' Extension for Compressed Instructions", pp. 152–166; Chapter 36, "RV32/64G Instruction Set Listings", pp. 584–596, a complete table of opcodes.
3. Intel, *Intel 64 and IA-32 Architectures Optimization Reference Manual*. Intel publishes its own decoder numbers here. The numbers for Apple's decoders come from the technical press.
4. Andrew Waterman, [*Design of the RISC-V Instruction Set Architecture*](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2016/EECS-2016-1.html), PhD dissertation, University of California, Berkeley, 2016. Worth reading in full, in clear language. Chapter 5 is about the C extension.
5. Andrew Waterman, [*Improving Energy Efficiency and Reducing Code Size with RISC-V Compressed*](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2011/EECS-2011-63.html), master's thesis, University of California, Berkeley, 2011. The numbers that the manual quotes in Section 28.1 are from this thesis.
6. Fabian Thomas, Eric García Arribas, Lorenz Hetterich, Daniel Weber, Lukas Gerlach, Ruiyi Zhang, and Michael Schwarz, "RISCover: Automatic Discovery of User-exploitable Architectural Security Vulnerabilities in Closed-Source RISC-V CPUs", *CCS 2025*, pp. 3326–3340. [doi:10.1145/3719027.3765141](https://doi.org/10.1145/3719027.3765141). Describes the bug of Section 10.5 and the method that found it. Worth reading in full.
7. Emily Blem, Jaikrishnan Menon, and Karthikeyan Sankaralingam, "Power Struggles: Revisiting the RISC vs. CISC Debate on Contemporary ARM and x86 Architectures", *HPCA 2013*, pp. 1–12. [doi:10.1109/hpca.2013.6522302](https://doi.org/10.1109/hpca.2013.6522302). On the cost of decoding. Worth reading in full.
8. Mikael Hirki, Zhonghong Ou, Kashif Nizam Khan, Jukka K. Nurminen, and Tapio Niemi, ["Empirical Study of the Power Consumption of the x86-64 Instruction Decoder"](https://www.usenix.org/conference/cooldc16/workshop-program/presentation/hirki), *CoolDC 2016*. On the cost of decoding. Worth reading in full.
9. CISPA Helmholtz Center for Information Security, ["GhostWrite"](https://ghostwriteattack.com/), website, 2024. The number of 33% is from the authors' website.
10. RISC-V International, [public mailing lists](https://lists.riscv.org/), autumn 2023. The debate about the C extension.
