# Appendix B. RISC-V instruction reference

This appendix lists the instructions of RV32I and RV64I and of the extensions that common processors have: M, A, F, D, C, the bit instructions, and the instructions for the system. For each one it gives the assembly form, the exact meaning, and the encoding. Chapters 8 to 12 teach the integer instructions and how to encode them, Chapter 5 the floating-point ones, and Chapter 41 the atomic ones. The column § names the section that teaches an instruction. To look something up, search in the explorer, or go to the table of the group: the tables are sorted by function. Section B.2 defines the notation.

## B.1 Instruction explorer

Search for an instruction by its name or by words, and choose it to see its fields. Or type any instruction, or a word in hexadecimal, into the second field.

<style>.md-typeset table:not([class]) { font-size:.89em; } .md-typeset table:not([class]) :is(th, td) { padding:.4em .5em; }</style>
<div id="isa"><p>The explorer needs JavaScript. Without it, nothing is lost: all instructions, formats, and meanings are in the tables below.</p></div>

The explorer knows the 314 instructions of this appendix. Two of them, `zext.h` and `rev8`, are listed twice, because RV32 and RV64 have different codes for them. It also knows the pseudoinstructions of Table B.29. It does not know labels: write the distance in bytes, as in `beq a0, a1, -20`.

## B.2 Notation

**XLEN** is the width of an integer register in bits: 32 on RV32, 64 on RV64. All results are cut to the width of the place where they are stored. So `rd = rs1 + rs2` means addition modulo $2^{\text{XLEN}}$.

**Table B.1** The notation for meanings.

| notation | meaning |
|---|---|
| `rd`, `rs1`, `rs2` | an integer register, or its content. On the right side it is always the content *before* the instruction |
| `fd`, `fs1`, `fs2`, `fs3` | a floating-point register |
| `x[7:0]`, `x[31]` | bits 7 to 0 of `x`; bit 31 of `x` |
| `s(x)`, `u(x)` | the number that the bits `x` stand for, read as signed (two's complement) or as unsigned |
| `sext(x)`, `zext(x)` | `x` extended to XLEN bits, with copies of its highest bit or with zeros |
| `M8[a]`, `M16[a]`, `M32[a]`, `M64[a]` | the 1, 2, 4, or 8 bytes in memory at address `a`, little-endian |
| `imm`, `off` | a signed constant, already sign-extended to XLEN bits. `off` is a distance from the instruction |
| `uimm`, `shamt` | an unsigned constant; an unsigned shift amount |
| `pc` | the address of the instruction. If nothing else is said, `pc = pc + 4` follows, or `pc + 2` for a compressed instruction |
| `+ - * << >>` | exact integer operations. A right shift of `s(x)` brings in copies of the sign, one of `u(x)` zeros |
| `/`, `%` | quotient rounded toward zero, and remainder. Table B.13 has the special cases |
| `a mod b` | the remainder from 0 to `b` - 1. `rs2 mod XLEN` is the lowest 5 or 6 bits of `rs2` |
| `& `, `^`, `~`, <code>&#124;</code> | and, exclusive or, not, or, bit by bit |
| `<`, `==`, ... | 1 if true, 0 if false |
| `c ? a : b` | `a` if `c` is not 0, otherwise `b` |
| `{a, b}` | the bits of `a` followed by the bits of `b` |
| `round(x)` | the exact value `x` rounded to the format of the destination (Section B.11) |

A signed comparison is thus `s(rs1) < s(rs2)`, and an unsigned one `u(rs1) < u(rs2)`.

**Register `x0`** always reads as 0. A result for `x0` is thrown away, but everything else that the instruction does still happens. For example, a load to `x0` can still cause a page fault.

**The column "encoding"** gives the format and the fixed fields in hexadecimal, in the order opcode/`funct3`/`funct7`. `R 33/0/20` is an R-type instruction with opcode `0x33`, `funct3` 0, and `funct7` `0x20`. If the third number has three digits, as in `I 13/1/600`, it fills all 12 bits above `rs1`. In format A, it is `funct5`. The letters `rm` in place of `funct3` mean that the field holds a rounding mode. `rs2=0` means that the field of `rs2` has this fixed value. Two numbers with a comma, as in `R 53/rm/00,01`, belong to the two instructions in the row. The formats are in Section B.4.

**The column "base"** says where the instruction exists: on RV32, on RV64, or on both. If a table has no such column, all its instructions exist on both.

## B.3 Registers

**Table B.2** The integer registers. After a call, a register that the callee saves has its old value.

| register | ABI name | use | saved by |
|---|---|---|---|
| `x0` | `zero` | always 0 | |
| `x1` | `ra` | return address | caller |
| `x2` | `sp` | stack pointer | callee |
| `x3` | `gp` | global pointer | (never changed) |
| `x4` | `tp` | thread pointer | (never changed) |
| `x5` to `x7` | `t0` to `t2` | temporary values | caller |
| `x8` | `s0` or `fp` | saved value, or frame pointer | callee |
| `x9` | `s1` | saved value | callee |
| `x10`, `x11` | `a0`, `a1` | arguments and results | caller |
| `x12` to `x17` | `a2` to `a7` | arguments | caller |
| `x18` to `x27` | `s2` to `s11` | saved values | callee |
| `x28` to `x31` | `t3` to `t6` | temporary values | caller |

**Table B.3** The floating-point registers.

| register | ABI name | use | saved by |
|---|---|---|---|
| `f0` to `f7` | `ft0` to `ft7` | temporary values | caller |
| `f8`, `f9` | `fs0`, `fs1` | saved values | callee |
| `f10`, `f11` | `fa0`, `fa1` | arguments and results | caller |
| `f12` to `f17` | `fa2` to `fa7` | arguments | caller |
| `f18` to `f27` | `fs2` to `fs11` | saved values | callee |
| `f28` to `f31` | `ft8` to `ft11` | temporary values | caller |

In a compressed instruction, `rd'`, `rs1'`, and `rs2'` have 3 bits. The number is that of the register minus 8, so they reach `x8` to `x15` or `f8` to `f15`. The callee saves the `fs` registers only as far as the ABI passes values in floating-point registers. Under `lp64f`, a `double` in `fs0` may lose its upper half, and under `lp64`, no floating-point register survives a call.

## B.4 Instruction formats

Every 32-bit instruction ends in the bits `11`. The opcode in bits 6 to 0 names the group, and with it the format (Figure B.1).

<figure>
<img src="../figures/figB-1.svg" width="680" alt="The fields of ten formats from bit 31 to bit 0. R: funct7, rs2, rs1, funct3, rd, opcode. R4: rs3, fmt, rs2, rs1, funct3, rd, opcode. A: funct5, aq, rl, rs2, rs1, funct3, rd, opcode. I: imm[11:0], rs1, funct3, rd, opcode. SH, RV32: funct7, shamt[4:0], rs1, funct3, rd, opcode. SH, RV64: funct6, shamt[5:0], rs1, funct3, rd, opcode. S: imm[11:5], rs2, rs1, funct3, imm[4:0], opcode. B: imm[12|10:5], rs2, rs1, funct3, imm[4:1|11], opcode. U: imm[31:12], rd, opcode. J: imm[20|10:1|11|19:12], rd, opcode.">
<figcaption><b>Figure B.1</b> The formats of 32-bit instructions, one column per bit. Section 10.1 explains the six basic ones. R4 is for the fused operations with three sources, A for atomic instructions, and SH for shifts by a constant.</figcaption>
</figure>

The system instructions use the same places, but most of their bits are fixed (Figure B.2). In the tables, FENCE is the form of `fence`, CSR that of `csrrw`, and CSRI that of `csrrwi`.

<figure>
<img src="../figures/figB-2.svg" width="680" alt="The bits of the system instructions from 31 to 0. fence: 0000, pred, succ, 00000, 000, 00000, 0001111. fence.tso: 1000, 0011, 0011, 00000, 000, 00000, 0001111. pause: 0000, 0001, 0000, 00000, 000, 00000, 0001111. fence.i: 000000000000, 00000, 001, 00000, 0001111. ecall: 000000000000, 00000, 000, 00000, 1110011. ebreak: 000000000001, 00000, 000, 00000, 1110011. mret: 001100000010, 00000, 000, 00000, 1110011. sret: 000100000010, 00000, 000, 00000, 1110011. wfi: 000100000101, 00000, 000, 00000, 1110011. sfence.vma: 0001001, rs2, rs1, 000, 00000, 1110011. csrrw: csr, rs1, 001, rd, 1110011. csrrwi: csr, uimm[4:0], 101, rd, 1110011.">
<figcaption><b>Figure B.2</b> Fences, system instructions, and CSR instructions. <code>ecall</code> and <code>ebreak</code> are I-type instructions with fixed bits, and differ only in bit 20.</figcaption>
</figure>

In `fence`, the field `fm` (bits 31 to 28) is `0000`, or `1000` for `fence.tso`. Each of `pred` and `succ` has four bits, from the highest to the lowest: `i` (device input), `o` (device output), `r` (memory reads), and `w` (memory writes). So `rw` is `0011`.

Table B.4 lists the constants, and Figure B.3 shows where each of their bits comes from.

**Table B.4** The immediates. The column "stored" shows the bits in the order of the instruction word, from left to right.

| format | stored | range | step |
|---|---|---|---|
| I, S | `imm[11:0]`; `imm[11:5]`, `imm[4:0]` | -2048 to 2047 | 1 |
| B | <code>off[12&#124;10:5]</code>, <code>off[4:1&#124;11]</code> | -4096 to 4094 | 2 |
| J | <code>off[20&#124;10:1&#124;11&#124;19:12]</code> | -1048576 to 1048574 | 2 |
| U | `imm[31:12]` | 0 to `0xfffff` in assembly, shifted left by 12 | 1 |
| SH | `shamt[4:0]` or `shamt[5:0]` | 0 to 31, or 0 to 63 on RV64 | 1 |
| CSR | `uimm[4:0]`, in the place of `rs1` | 0 to 31 | 1 |

<figure>
<img src="../figures/figB-3.svg" width="676" alt="For the immediates of the formats I, S, B, U, and J: the instruction bit that supplies each bit from 31 to 0. I: 31 31 31 31 31 31 31 31 31 31 31 31 31 31 31 31 31 31 31 31 31 30 29 28 27 26 25 24 23 22 21 20. S: 31 31 31 31 31 31 31 31 31 31 31 31 31 31 31 31 31 31 31 31 31 30 29 28 27 26 25 11 10 9 8 7. B: 31 31 31 31 31 31 31 31 31 31 31 31 31 31 31 31 31 31 31 31 7 30 29 28 27 26 25 11 10 9 8 0. U: 31 30 29 28 27 26 25 24 23 22 21 20 19 18 17 16 15 14 13 12 0 0 0 0 0 0 0 0 0 0 0 0. J: 31 31 31 31 31 31 31 31 31 31 31 31 19 18 17 16 15 14 13 12 20 30 29 28 27 26 25 24 23 22 21 0.">
<figcaption><b>Figure B.3</b> The same information as the processor sees it: for each bit of the finished immediate, the bit of the instruction that supplies it. The columns differ as little as possible between the formats. On RV64, bit 31 is copied into bits 63 to 32 as well.</figcaption>
</figure>

### One word decoded

The word `0xf8dff0ef` ends in `1101111`, which is `0x6f`, so it is `jal`. Figure B.4 puts its distance together.

<figure>
<img src="../figures/figB-4.svg" width="680" alt="The word 0xf8dff0ef in binary. Bits 6 to 0 are 1101111, the opcode of jal. Bits 11 to 7 are 00001, register ra. The other 20 bits are the distance: bit 31 is bit 20, bits 30 to 21 are bits 10 to 1, bit 20 is bit 11, and bits 19 to 12 stay in place. Together: 1 1111 1111 1111 1000 1100, which is -116.">
<figcaption><b>Figure B.4</b> Decoding <code>0xf8dff0ef</code>. The four pieces of the distance move to their places.</figcaption>
</figure>

### Opcodes

Figure B.5 shows all opcodes for 32-bit instructions, and what the free ones are for.

<figure>
<img src="../figures/figB-5.svg" width="680" alt="The 32 opcodes: rows are opcode bits 6 and 5, columns bits 4 to 2. 0x03 LOAD. 0x07 LOAD-FP. 0x0b custom-0. 0x0f MISC-MEM. 0x13 OP-IMM. 0x17 AUIPC. 0x1b OP-IMM-32. 0x1f 48 bits. 0x23 STORE. 0x27 STORE-FP. 0x2b custom-1. 0x2f AMO. 0x33 OP. 0x37 LUI. 0x3b OP-32. 0x3f 64 bits. 0x43 MADD. 0x47 MSUB. 0x4b NMSUB. 0x4f NMADD. 0x53 OP-FP. 0x57 OP-V. 0x5b custom-2. 0x5f 48 bits. 0x63 BRANCH. 0x67 JALR. 0x6b reserved. 0x6f JAL. 0x73 SYSTEM. 0x77 OP-VE. 0x7b custom-3. 0x7f longer.">
<figcaption><b>Figure B.5</b> The 32 groups, with their official names and examples. Rows are opcode bits 6 and 5, columns are bits 4 to 2, and bits 1 and 0 are <code>11</code>. Section 10.7 discusses the free places.</figcaption>
</figure>

## B.5 Integer calculations

**Table B.5** Instructions with a constant.

<!-- table: i-imm -->

| instruction | meaning | encoding | base | § |
|---|---|---|---|---|
| `addi rd,rs1,imm` | `rd = rs1 + imm` | `I 13/0` | both | 8.3 |
| `slti rd,rs1,imm` | `rd = s(rs1) < s(imm)` | `I 13/2` | both | 8.3 |
| `sltiu rd,rs1,imm` | `rd = u(rs1) < u(imm)` | `I 13/3` | both | 8.3 |
| `xori rd,rs1,imm` | `rd = rs1 ^ imm` | `I 13/4` | both | 8.3 |
| `ori rd,rs1,imm` | <code>rd = rs1 &#124; imm</code> | `I 13/6` | both | 8.3 |
| `andi rd,rs1,imm` | `rd = rs1 & imm` | `I 13/7` | both | 8.3 |
| `slli rd,rs1,shamt` | `rd = rs1 << shamt` | `SH 13/1/00` | both | 8.3 |
| `srli rd,rs1,shamt` | `rd = u(rs1) >> shamt` | `SH 13/5/00` | both | 8.3 |
| `srai rd,rs1,shamt` | `rd = s(rs1) >> shamt` | `SH 13/5/20` | both | 8.3 |
| `addiw rd,rs1,imm` | `rd = sext((rs1 + imm)[31:0])` | `I 1b/0` | RV64 | 8.7 |
| `slliw rd,rs1,shamt` | `rd = sext((rs1 << shamt)[31:0])` | `SH 1b/1/00` | RV64 | 8.7 |
| `srliw rd,rs1,shamt` | `rd = sext(rs1[31:0] >> shamt)` | `SH 1b/5/00` | RV64 | 8.7 |
| `sraiw rd,rs1,shamt` | `rd = s(rs1[31:0]) >> shamt` | `SH 1b/5/20` | RV64 | 8.7 |
| `lui rd,imm20` | `rd = s(imm20) << 12` | `U 37` | both | 8.4 |
| `auipc rd,imm20` | `rd = pc + (s(imm20) << 12)` | `U 17` | both | 8.4 |

<!-- end -->

**Table B.6** Instructions with two registers.

<!-- table: i-reg -->

| instruction | meaning | encoding | base | § |
|---|---|---|---|---|
| `add rd,rs1,rs2` | `rd = rs1 + rs2` | `R 33/0/00` | both | 8.3 |
| `sub rd,rs1,rs2` | `rd = rs1 - rs2` | `R 33/0/20` | both | 8.3 |
| `sll rd,rs1,rs2` | `rd = rs1 << (rs2 mod XLEN)` | `R 33/1/00` | both | 8.3 |
| `slt rd,rs1,rs2` | `rd = s(rs1) < s(rs2)` | `R 33/2/00` | both | 8.3 |
| `sltu rd,rs1,rs2` | `rd = u(rs1) < u(rs2)` | `R 33/3/00` | both | 8.3 |
| `xor rd,rs1,rs2` | `rd = rs1 ^ rs2` | `R 33/4/00` | both | 8.3 |
| `srl rd,rs1,rs2` | `rd = u(rs1) >> (rs2 mod XLEN)` | `R 33/5/00` | both | 8.3 |
| `sra rd,rs1,rs2` | `rd = s(rs1) >> (rs2 mod XLEN)` | `R 33/5/20` | both | 8.3 |
| `or rd,rs1,rs2` | <code>rd = rs1 &#124; rs2</code> | `R 33/6/00` | both | 8.3 |
| `and rd,rs1,rs2` | `rd = rs1 & rs2` | `R 33/7/00` | both | 8.3 |
| `addw rd,rs1,rs2` | `rd = sext((rs1 + rs2)[31:0])` | `R 3b/0/00` | RV64 | 8.7 |
| `subw rd,rs1,rs2` | `rd = sext((rs1 - rs2)[31:0])` | `R 3b/0/20` | RV64 | 8.7 |
| `sllw rd,rs1,rs2` | `rd = sext((rs1 << rs2[4:0])[31:0])` | `R 3b/1/00` | RV64 | 8.7 |
| `srlw rd,rs1,rs2` | `rd = sext(rs1[31:0] >> rs2[4:0])` | `R 3b/5/00` | RV64 | 8.7 |
| `sraw rd,rs1,rs2` | `rd = s(rs1[31:0]) >> rs2[4:0]` | `R 3b/5/20` | RV64 | 8.7 |

<!-- end -->

- **No arithmetic instruction reports an overflow,** and none causes a trap.
- **Shift amounts.** A shift by a register uses only the lowest 5 bits of `rs2` on RV32 and the lowest 6 on RV64. The W forms always use 5. So a shift by 32 on RV32 is a shift by 0.
- **`sltiu`** sign-extends its constant like all others and only then compares without signs. `sltiu rd,rs1,1` tests for 0.
- **The W instructions** ignore the upper halves of their sources. Their result is always sign-extended, also in `srliw` and `srlw`, where bits 63 to 32 are 0 for every shift amount except 0.
- **`lui` and `auipc` on RV64** sign-extend their 32-bit constant. `lui a0,0x80000` gives `0xffffffff80000000`.

## B.6 Loads and stores

**Table B.7** Loads and stores of integer registers.

<!-- table: i-load -->

| instruction | meaning | encoding | base | § |
|---|---|---|---|---|
| `lb rd,imm(rs1)` | `rd = sext(M8[rs1 + imm])` | `I 03/0` | both | 8.5 |
| `lh rd,imm(rs1)` | `rd = sext(M16[rs1 + imm])` | `I 03/1` | both | 8.5 |
| `lw rd,imm(rs1)` | `rd = sext(M32[rs1 + imm])` | `I 03/2` | both | 8.5 |
| `lbu rd,imm(rs1)` | `rd = zext(M8[rs1 + imm])` | `I 03/4` | both | 8.5 |
| `lhu rd,imm(rs1)` | `rd = zext(M16[rs1 + imm])` | `I 03/5` | both | 8.5 |
| `lwu rd,imm(rs1)` | `rd = zext(M32[rs1 + imm])` | `I 03/6` | RV64 | 8.7 |
| `ld rd,imm(rs1)` | `rd = M64[rs1 + imm]` | `I 03/3` | RV64 | 8.7 |
| `sb rs2,imm(rs1)` | `M8[rs1 + imm] = rs2[7:0]` | `S 23/0` | both | 8.5 |
| `sh rs2,imm(rs1)` | `M16[rs1 + imm] = rs2[15:0]` | `S 23/1` | both | 8.5 |
| `sw rs2,imm(rs1)` | `M32[rs1 + imm] = rs2[31:0]` | `S 23/2` | both | 8.5 |
| `sd rs2,imm(rs1)` | `M64[rs1 + imm] = rs2` | `S 23/3` | RV64 | 8.7 |

<!-- end -->

- **On RV64, `lw` sign-extends.** This keeps 32-bit values in the form that the ABI wants (Section 8.7).
- **Misaligned addresses.** An address that is a multiple of the size always works, and the access is atomic. (One exception: on RV32, `fld` and `fsd` may be done in two pieces.) For other addresses, the environment decides: the access works, perhaps slowly and in several pieces, or it causes a trap with cause 4 (load) or 6 (store), or an access fault.
- **Endianness.** Instructions are always stored in little-endian order. Data are little-endian in all common systems.

## B.7 Branches and jumps

**Table B.8** Branches and jumps. The target is relative to the address of the instruction itself, except for `jalr`.

<!-- table: i-jump -->

| instruction | meaning | encoding | § |
|---|---|---|---|
| `beq rs1,rs2,off` | `if (rs1 == rs2) pc = pc + off` | `B 63/0` | 9.1 |
| `bne rs1,rs2,off` | `if (rs1 != rs2) pc = pc + off` | `B 63/1` | 9.1 |
| `blt rs1,rs2,off` | `if (s(rs1) < s(rs2)) pc = pc + off` | `B 63/4` | 9.1 |
| `bge rs1,rs2,off` | `if (s(rs1) >= s(rs2)) pc = pc + off` | `B 63/5` | 9.1 |
| `bltu rs1,rs2,off` | `if (u(rs1) < u(rs2)) pc = pc + off` | `B 63/6` | 9.1 |
| `bgeu rs1,rs2,off` | `if (u(rs1) >= u(rs2)) pc = pc + off` | `B 63/7` | 9.1 |
| `jal rd,off` | `rd = pc + 4; pc = pc + off` | `J 6f` | 9.3 |
| `jalr rd,imm(rs1)` | `rd = pc + 4; pc = (rs1 + imm) & ~1` | `I 67/0` | 9.3 |

<!-- end -->

- **`jalr` clears bit 0** of the sum. It reads `rs1` before it writes `rd`, so `jalr ra,0(ra)` works.
- **Alignment of targets.** Without the C extension, a taken jump or branch to an address that is not a multiple of 4 causes a trap with cause 0. The trap is reported at the jump, and `rd` is not written. A branch that is not taken causes none. With the C extension, this trap cannot occur.
- **The register of a jump is a hint.** `jal` or `jalr` with `rd` = `ra` or `t0` tells the return address stack of a fast processor "this is a call", and `jalr` with `rs1` = `ra` or `t0` "this is a return" (Section 9.8). If both name the same register, it is only a call.

## B.8 Fences, traps, and CSR instructions

**Table B.9** Fences and system instructions. Where all bits are fixed, the table shows the whole word in hexadecimal.

<!-- table: system -->

| instruction | meaning | word or encoding | § |
|---|---|---|---|
| `fence pred,succ` | accesses in pred come before accesses in succ | `FENCE 0f/0` | 43.4 |
| `fence.tso` | like fence rw,rw, but a later load may pass an earlier store | `8330000f` | 43.4 |
| `ecall` | trap: a request to the level above | `00000073` | 12.5 |
| `ebreak` | trap: breakpoint | `00100073` | 12.3 |
| `fence.i` | later instruction fetches of this hart see its earlier stores | `0000100f` | 10.9 |
| `pause` | hint: this is a waiting loop | `0100000f` | 10.7 |

<!-- end -->

- **`ecall` and `ebreak`** set `mepc` (or `sepc`) to their own address. The handler must add 4 before it returns, and 2 after a `c.ebreak`.
- **`fence.i`** works only on the hart that executes it. It belongs to Zifencei, not to RV32I. Its fields `rd`, `rs1`, and the constant should be 0, and a processor ignores them.
- **Old processors** can run the newer forms of `fence`. `pause` is `fence w,0`: the set after it is empty, so it orders nothing. `fence.tso` may be executed as `fence rw,rw`, which is stronger. Forms that are still reserved must act like a normal fence.

**Table B.10** CSR instructions (Zicsr, Section 12.2). The old value goes to `rd` and is extended with zeros.

<!-- table: zicsr -->

| instruction | meaning | encoding |
|---|---|---|
| `csrrw rd,csr,rs1` | `rd = csr; csr = rs1` | `CSR 73/1` |
| `csrrs rd,csr,rs1` | <code>rd = csr; csr = csr &#124; rs1</code> | `CSR 73/2` |
| `csrrc rd,csr,rs1` | `rd = csr; csr = csr & ~rs1` | `CSR 73/3` |
| `csrrwi rd,csr,uimm` | `rd = csr; csr = uimm` | `CSRI 73/5` |
| `csrrsi rd,csr,uimm` | <code>rd = csr; csr = csr &#124; uimm</code> | `CSRI 73/6` |
| `csrrci rd,csr,uimm` | `rd = csr; csr = csr & ~uimm` | `CSRI 73/7` |

<!-- end -->

**Table B.11** When a CSR is read or written. This matters for registers that may only be read, and for those in which an access has an effect.

| instruction | the CSR is read | the CSR is written |
|---|---|---|
| `csrrw`, `csrrwi` | only if `rd` is not `x0` | always |
| `csrrs`, `csrrc` | always | only if `rs1` is not `x0` |
| `csrrsi`, `csrrci` | always | only if `uimm` is not 0 |

What counts is the register *number*. `csrrs a0,cycle,a1` writes, even if `a1` contains 0, and so it is an illegal instruction, since `cycle` may only be read.

**Zicntr** has three counters of 64 bits: `cycle`, `time`, and `instret`. On RV32, the upper halves are the separate registers `cycleh`, `timeh`, and `instreth`. To read a whole counter there, read the upper half, the lower half, and the upper half again, and repeat if the two upper halves differ.

## B.9 Multiplication and division

**Table B.12** The M extension. In the W instructions, `a = rs1[31:0]` and `b = rs2[31:0]`.

<!-- table: m -->

| instruction | meaning | encoding | base | § |
|---|---|---|---|---|
| `mul rd,rs1,rs2` | `rd = rs1 * rs2` | `R 33/0/01` | both | 11.2 |
| `mulh rd,rs1,rs2` | `rd = (s(rs1) * s(rs2)) >> XLEN` | `R 33/1/01` | both | 11.2 |
| `mulhsu rd,rs1,rs2` | `rd = (s(rs1) * u(rs2)) >> XLEN` | `R 33/2/01` | both | 11.2 |
| `mulhu rd,rs1,rs2` | `rd = (u(rs1) * u(rs2)) >> XLEN` | `R 33/3/01` | both | 11.2 |
| `div rd,rs1,rs2` | `rd = s(rs1) / s(rs2)` | `R 33/4/01` | both | 11.3 |
| `divu rd,rs1,rs2` | `rd = u(rs1) / u(rs2)` | `R 33/5/01` | both | 11.3 |
| `rem rd,rs1,rs2` | `rd = s(rs1) % s(rs2)` | `R 33/6/01` | both | 11.3 |
| `remu rd,rs1,rs2` | `rd = u(rs1) % u(rs2)` | `R 33/7/01` | both | 11.3 |
| `mulw rd,rs1,rs2` | `rd = sext((a * b)[31:0])` | `R 3b/0/01` | RV64 | 11.2 |
| `divw rd,rs1,rs2` | `rd = sext((s(a) / s(b))[31:0])` | `R 3b/4/01` | RV64 | 11.3 |
| `divuw rd,rs1,rs2` | `rd = sext((u(a) / u(b))[31:0])` | `R 3b/5/01` | RV64 | 11.3 |
| `remw rd,rs1,rs2` | `rd = sext((s(a) % s(b))[31:0])` | `R 3b/6/01` | RV64 | 11.3 |
| `remuw rd,rs1,rs2` | `rd = sext((u(a) % u(b))[31:0])` | `R 3b/7/01` | RV64 | 11.3 |

<!-- end -->

**Table B.13** Special cases of division. None of them causes a trap. *L* is the width of the operation: XLEN, or 32 in the W instructions.

| case | `div` | `divu` | `rem` | `remu` |
|---|---|---|---|---|
| `x` divided by 0 | -1 | $2^L - 1$ (all ones) | `x` | `x` |
| $-2^{L-1}$ divided by -1 | $-2^{L-1}$ | (ordinary) | 0 | (ordinary) |

The remainder has the sign of the dividend, and `rs1 = q * rs2 + r` holds in every case. If a program needs both halves of a product, the order `mulh` (or `mulhu`, `mulhsu`), then `mul` with the same sources lets a processor multiply only once. The same holds for `div`, then `rem`. The subset Zmmul has only the multiplications.

## B.10 Atomic instructions

The A extension consists of Zalrsc and Zaamo. In both tables, *n* is 32 for `.w` and 64 for `.d`. The `.d` forms exist only on RV64.

**Table B.14** Zalrsc: load-reserved and store-conditional (Section 41.3). As below, `b` is `rs2[n-1:0]`.

<!-- table: lrsc -->

| instruction | meaning | encoding |
|---|---|---|
| `lr.{w,d} rd,(rs1)` | `rd = sext(Mn[rs1]); reserve at least these bytes` | `A 2f/2,3/02` |
| `sc.{w,d} rd,rs2,(rs1)` | `if reserved: Mn[rs1] = b, rd = 0; else rd = not 0` | `A 2f/2,3/03` |

<!-- end -->

**Table B.15** Zaamo: read, change, write in one step (Section 41.3). Each instruction first does `t = Mn[rs1]`, `b = rs2[n-1:0]`, and `rd = sext(t)`.

<!-- table: amo -->

| instruction | meaning | encoding |
|---|---|---|
| `amoswap.{w,d} rd,rs2,(rs1)` | `Mn[rs1] = b` | `A 2f/2,3/01` |
| `amoadd.{w,d} rd,rs2,(rs1)` | `Mn[rs1] = t + b` | `A 2f/2,3/00` |
| `amoxor.{w,d} rd,rs2,(rs1)` | `Mn[rs1] = t ^ b` | `A 2f/2,3/04` |
| `amoand.{w,d} rd,rs2,(rs1)` | `Mn[rs1] = t & b` | `A 2f/2,3/0c` |
| `amoor.{w,d} rd,rs2,(rs1)` | <code>Mn[rs1] = t &#124; b</code> | `A 2f/2,3/08` |
| `amomin.{w,d} rd,rs2,(rs1)` | `Mn[rs1] = min(s(t), s(b))` | `A 2f/2,3/10` |
| `amomax.{w,d} rd,rs2,(rs1)` | `Mn[rs1] = max(s(t), s(b))` | `A 2f/2,3/14` |
| `amominu.{w,d} rd,rs2,(rs1)` | `Mn[rs1] = min(u(t), u(b))` | `A 2f/2,3/18` |
| `amomaxu.{w,d} rd,rs2,(rs1)` | `Mn[rs1] = max(u(t), u(b))` | `A 2f/2,3/1c` |

<!-- end -->

- **Order.** Bit 26 is `aq` (acquire), bit 25 `rl` (release). In assembly, add `.aq`, `.rl`, or `.aqrl` to the name, as in `amoswap.w.aq`. With `aq`, no later access of this hart moves before the instruction. With `rl`, no earlier one moves behind it. Section 43.4 explains them, and Table 43.2 shows how C uses them and `fence`. `lr` with only `.rl` and `sc` with only `.aq` should not be used.
- **Alignment.** The address must be a multiple of the size. Otherwise there is a trap (cause 4 for `lr`, 6 for the others) or an access fault. An optional property of the memory (a misaligned atomicity granule) relaxes this for AMOs, but not for `lr` and `sc`.
- **`sc` writes 0 for success** and another value for failure. A failed `sc` stores nothing. Every `sc` ends the reservation, also a failed one, and also one to another address.
- **The reservation** can cover more than the bytes that were read, often a whole cache line. Then a store of another hart to a neighbor also makes `sc` fail.
- **Guaranteed progress.** Take a loop of `lr`, calculation, `sc`, and retry that has at most 16 instructions in a row, uses only instructions of the base I (or their compressed forms) between `lr` and `sc`, and has no loads, stores, backward or indirect jumps, `fence`, or system instructions there. `lr` and `sc` have the same address and size, and the address is in normal main memory. Then the system *as a whole* makes progress: in the end, this hart or another one succeeds with its `sc`, or somebody else writes to the reserved bytes. No single hart has a promise that it will ever be the one. For other loops, `sc` may fail every time.
- **Newer extensions.** Zacas adds compare-and-swap (`amocas.w`, `.d`, `.q`), Zabha the atomic operations for bytes and halfwords, Zawrs `wrs.nto` and `wrs.sto`, which wait until another hart writes to the reserved bytes, and Zalasr loads with `.aq` and stores with `.rl`. The explorer does not know them.

## B.11 Floating-point instructions

In these tables, `.{s,d}` stands for two instructions: `.s` for binary32 (extension F) and `.d` for binary64 (extension D). *n* is the size of the format. The extension Zfh has the same instructions with `.h` for binary16. Section 5.7 introduces the instructions, and Appendix A has the rules of the arithmetic.

**Table B.16** Loads and stores.

<!-- table: f-mem -->

| instruction | meaning | encoding |
|---|---|---|
| `flw fd,imm(rs1)` | `fd = M32[rs1 + imm]` | `I 07/2` |
| `fld fd,imm(rs1)` | `fd = M64[rs1 + imm]` | `I 07/3` |
| `fsw fs2,imm(rs1)` | `M32[rs1 + imm] = fs2[31:0]` | `S 27/2` |
| `fsd fs2,imm(rs1)` | `M64[rs1 + imm] = fs2[63:0]` | `S 27/3` |

<!-- end -->

**Table B.17** Calculations.

<!-- table: f-calc -->

| instruction | meaning | encoding |
|---|---|---|
| `fadd.{s,d} fd,fs1,fs2,rm` | `fd = round(fs1 + fs2)` | `R 53/rm/00,01` |
| `fsub.{s,d} fd,fs1,fs2,rm` | `fd = round(fs1 - fs2)` | `R 53/rm/04,05` |
| `fmul.{s,d} fd,fs1,fs2,rm` | `fd = round(fs1 * fs2)` | `R 53/rm/08,09` |
| `fdiv.{s,d} fd,fs1,fs2,rm` | `fd = round(fs1 / fs2)` | `R 53/rm/0c,0d` |
| `fsqrt.{s,d} fd,fs1,rm` | `fd = round(sqrt(fs1))` | `R 53/rm/2c,2d rs2=0` |
| `fmadd.{s,d} fd,fs1,fs2,fs3,rm` | `fd = round(fs1 * fs2 + fs3)` | `R4 43/rm/0,1` |
| `fmsub.{s,d} fd,fs1,fs2,fs3,rm` | `fd = round(fs1 * fs2 - fs3)` | `R4 47/rm/0,1` |
| `fnmsub.{s,d} fd,fs1,fs2,fs3,rm` | `fd = round(-(fs1 * fs2) + fs3)` | `R4 4b/rm/0,1` |
| `fnmadd.{s,d} fd,fs1,fs2,fs3,rm` | `fd = round(-(fs1 * fs2) - fs3)` | `R4 4f/rm/0,1` |
| `fmin.{s,d} fd,fs1,fs2` | `fd = min(fs1, fs2)` | `R 53/0/14,15` |
| `fmax.{s,d} fd,fs1,fs2` | `fd = max(fs1, fs2)` | `R 53/1/14,15` |
| `fsgnj.{s,d} fd,fs1,fs2` | `fd = {fs2[n-1], fs1[n-2:0]}` | `R 53/0/10,11` |
| `fsgnjn.{s,d} fd,fs1,fs2` | `fd = {~fs2[n-1], fs1[n-2:0]}` | `R 53/1/10,11` |
| `fsgnjx.{s,d} fd,fs1,fs2` | `fd = {fs1[n-1] ^ fs2[n-1], fs1[n-2:0]}` | `R 53/2/10,11` |

<!-- end -->

**Table B.18** Comparisons, conversions, and moves. The result of a comparison is an integer register.

<!-- table: f-cvt -->

| instruction | meaning | encoding | base |
|---|---|---|---|
| `feq.{s,d} rd,fs1,fs2` | `rd = fs1 == fs2` | `R 53/2/50,51` | both |
| `flt.{s,d} rd,fs1,fs2` | `rd = fs1 < fs2` | `R 53/1/50,51` | both |
| `fle.{s,d} rd,fs1,fs2` | `rd = fs1 <= fs2` | `R 53/0/50,51` | both |
| `fclass.{s,d} rd,fs1` | `rd = class(fs1)` | `R 53/1/70,71 rs2=0` | both |
| `fcvt.w.{s,d} rd,fs1,rm` | `rd = sext(int32(fs1))` | `R 53/rm/60,61 rs2=0` | both |
| `fcvt.wu.{s,d} rd,fs1,rm` | `rd = sext(uint32(fs1))` | `R 53/rm/60,61 rs2=1` | both |
| `fcvt.l.{s,d} rd,fs1,rm` | `rd = int64(fs1)` | `R 53/rm/60,61 rs2=2` | RV64 |
| `fcvt.lu.{s,d} rd,fs1,rm` | `rd = uint64(fs1)` | `R 53/rm/60,61 rs2=3` | RV64 |
| `fcvt.{s,d}.w fd,rs1,rm` | `fd = round(s(rs1[31:0]))` | `R 53/rm/68,69 rs2=0` | both |
| `fcvt.{s,d}.wu fd,rs1,rm` | `fd = round(u(rs1[31:0]))` | `R 53/rm/68,69 rs2=1` | both |
| `fcvt.{s,d}.l fd,rs1,rm` | `fd = round(s(rs1))` | `R 53/rm/68,69 rs2=2` | RV64 |
| `fcvt.{s,d}.lu fd,rs1,rm` | `fd = round(u(rs1))` | `R 53/rm/68,69 rs2=3` | RV64 |
| `fcvt.s.d fd,fs1,rm` | `fd = round(fs1)` | `R 53/rm/20 rs2=1` | both |
| `fcvt.d.s fd,fs1` | `fd = round(fs1)` | `R 53/rm/21 rs2=0` | both |
| `fmv.x.w rd,fs1` | `rd = sext(fs1[31:0])` | `R 53/0/70 rs2=0` | both |
| `fmv.w.x fd,rs1` | `fd = rs1[31:0]` | `R 53/0/78 rs2=0` | both |
| `fmv.x.d rd,fs1` | `rd = fs1[63:0]` | `R 53/0/71 rs2=0` | RV64 |
| `fmv.d.x fd,rs1` | `fd = rs1` | `R 53/0/79 rs2=0` | RV64 |

<!-- end -->

<figure>
<img src="../figures/figB-6.svg" width="680" alt="The register fcsr: bits 31 to 8 reserved, 7 to 5 frm, 4 NV, 3 DZ, 2 OF, 1 UF, 0 NX. The low half of mstatus: 14 and 13 FS, 12 and 11 MPP, 10 and 9 VS, 8 SPP, 7 MPIE, 5 SPIE, 3 MIE, 1 SIE. Bits 17 to 22: MPRV, SUM, MXR, TVM, TW, TSR.">
<figcaption><b>Figure B.6</b> The register <code>fcsr</code>, and <code>mstatus</code>, which Section B.14 explains.</figcaption>
</figure>

The rounding mode and the flags are in `fcsr` (Figure B.6). The flags are NV (invalid operation), DZ (division by zero), OF (overflow), UF (underflow), and NX (inexact). In Table B.18, `int32(x)`, `uint32(x)`, `int64(x)`, and `uint64(x)` round `x` to an integer as `rm` says, with the limits of Table B.20.

**Table B.19** Rounding modes, in the field `rm` of an instruction or in `frm`.

| `rm` | name | direction |
|---|---|---|
| 000 | `rne` | to the nearest, ties to even |
| 001 | `rtz` | toward zero |
| 010 | `rdn` | down, toward $-\infty$ |
| 011 | `rup` | up, toward $+\infty$ |
| 100 | `rmm` | to the nearest, ties away from zero |
| 111 | `dyn` | as `frm` says (only in an instruction) |

The values 101 and 110 are reserved, and so is 111 in `frm`. If `rm` is left out in assembly, the assembler writes `dyn`. The conversions that are always exact, such as `fcvt.d.s` and `fcvt.d.w`, take no `rm`, and the assembler writes 000. Note that `fcvt.w.s a0,fa0` thus rounds as `frm` says, normally to the nearest. C needs `rtz`.

**Table B.20** Conversion to integers when the value does not fit after rounding. In all these cases the flag `NV` is set.

| input | `fcvt.w` | `fcvt.wu` | `fcvt.l` | `fcvt.lu` |
|---|---|---|---|---|
| too small, or $-\infty$ | $-2^{31}$ | 0 | $-2^{63}$ | 0 |
| too large, or $+\infty$ | $2^{31} - 1$ | $2^{32} - 1$ | $2^{63} - 1$ | $2^{64} - 1$ |
| NaN | $2^{31} - 1$ | $2^{32} - 1$ | $2^{63} - 1$ | $2^{64} - 1$ |

On RV64, the 32-bit results are sign-extended, those of `fcvt.wu` too: $2^{32} - 1$ becomes `0xffffffffffffffff`.

**Table B.21** The result of `fclass`: exactly one of these bits is 1.

| bit | class | bit | class |
|---|---|---|---|
| 0 | $-\infty$ | 5 | positive subnormal |
| 1 | negative normal | 6 | positive normal |
| 2 | negative subnormal | 7 | $+\infty$ |
| 3 | -0 | 8 | signaling NaN |
| 4 | +0 | 9 | quiet NaN |

- **NaN results.** An operation whose result is a NaN gives the canonical NaN: `0x7fc00000` in binary32, `0x7ff8000000000000` in binary64, `0x7e00` in binary16. The content of an input NaN is lost. Only loads, stores, `fmv`, and `fsgnj` keep it.
- **`fmin` and `fmax`** return the other operand if one operand is a NaN, and the canonical NaN if both are. A signaling NaN sets `NV`, even if the result is a number. They treat -0 as smaller than +0.
- **Comparisons with a NaN** give 0. `flt` and `fle` then set `NV`. `feq` sets it only for a signaling NaN. So `x != x` is `feq` with the result inverted.
- **NaN boxing.** If the registers are wider than the value, the upper bits must all be 1. Every instruction that writes a narrow result sets them. An instruction that expects a narrow value and finds another pattern above it uses the canonical NaN in its place. `fsw`, `fsh`, `fmv.x.w`, and `fmv.x.h` do not check: they copy the low bits as they are.
- **No traps.** No result causes a trap. The flags in `fcsr` stay set until the program clears them. If the field FS of `mstatus` is 0, every floating-point instruction is illegal (Section B.14). For a reserved rounding mode, the behavior is not defined. An illegal-instruction trap is usual.
- **Names of the fused forms.** `fnmsub` is $-(a \times b) + c$ and `fnmadd` is $-(a \times b) - c$. The names on other machines differ.

**Table B.22** The other scalar formats and additions in short: Zfhmin (binary16 only as a storage format) and Zfa. The full Zfh also has all instructions of Tables B.17 and B.18 with `.h`. Their `funct7` is that of `.s` plus 2, and in format R4 the field `fmt` is 2.

<!-- table: zfh -->

| instruction | extension | meaning | encoding |
|---|---|---|---|
| `flh fd,imm(rs1)` | Zfhmin | `fd = M16[rs1 + imm]` | `I 07/1` |
| `fsh fs2,imm(rs1)` | Zfhmin | `M16[rs1 + imm] = fs2[15:0]` | `S 27/1` |
| `fmv.x.h rd,fs1` | Zfhmin | `rd = sext(fs1[15:0])` | `R 53/0/72 rs2=0` |
| `fmv.h.x fd,rs1` | Zfhmin | `fd = rs1[15:0]` | `R 53/0/7a rs2=0` |
| `fcvt.s.h fd,fs1` | Zfhmin | `fd = round(fs1)` | `R 53/rm/20 rs2=2` |
| `fcvt.h.s fd,fs1,rm` | Zfhmin | `fd = round(fs1)` | `R 53/rm/22 rs2=0` |
| `fcvt.d.h fd,fs1` | Zfhmin | `fd = round(fs1)` | `R 53/rm/21 rs2=2` |
| `fcvt.h.d fd,fs1,rm` | Zfhmin | `fd = round(fs1)` | `R 53/rm/22 rs2=1` |
| `fli.{s,d,h} fd,fli` | Zfa | fd = constant number rs1 of a list of 32 | `R 53/0/78,79,7a rs2=1` |
| `fminm.{s,d,h} fd,fs1,fs2` | Zfa | `fd = minm(fs1, fs2)` | `R 53/2/14,15,16` |
| `fmaxm.{s,d,h} fd,fs1,fs2` | Zfa | `fd = maxm(fs1, fs2)` | `R 53/3/14,15,16` |
| `fround.{s,d,h} fd,fs1,rm` | Zfa | `fd = integral(fs1)` | `R 53/rm/20,21,22 rs2=4` |
| `froundnx.{s,d,h} fd,fs1,rm` | Zfa | `fd = integral(fs1)` | `R 53/rm/20,21,22 rs2=5` |
| `fleq.{s,d,h} rd,fs1,fs2` | Zfa | `rd = fs1 <= fs2` | `R 53/4/50,51,52` |
| `fltq.{s,d,h} rd,fs1,fs2` | Zfa | `rd = fs1 < fs2` | `R 53/5/50,51,52` |
| `fcvtmod.w.d rd,fs1,rtz` | Zfa | rd = the integer part of fs1, modulo 2^32 | `R 53/1/61 rs2=8` |
| `fmvh.x.d rd,fs1` | Zfa, RV32 | `rd = fs1[63:32]` | `R 53/0/71 rs2=1` |
| `fmvp.d.x fd,rs1,rs2` | Zfa, RV32 | `fd = {rs2, rs1}` | `R 53/0/59` |

<!-- end -->

`minm` and `maxm` are the minimum and maximum of IEEE 754-2019 (Appendix A, Section A.6). `integral(x)` is `x` rounded to an integer, in the same format.

The 32 constants of `fli`, numbered from 0, are `-1.0`, `min`, `1.52587890625e-05`, `3.0517578125e-05`, `0.00390625`, `0.0078125`, `0.0625`, `0.125`, `0.25`, `0.3125`, `0.375`, `0.4375`, `0.5`, `0.625`, `0.75`, `0.875`, `1.0`, `1.25`, `1.5`, `1.75`, `2.0`, `2.5`, `3.0`, `4.0`, `8.0`, `16.0`, `128.0`, `256.0`, `32768.0`, `65536.0`, `inf`, `nan`. Here `min` is the smallest positive normal number of the format. In `fli.h`, number 29 also gives `inf`, because 65536 is too large for binary16.

## B.12 Compressed instructions

The C extension consists of Zca (integer instructions), Zcf (`c.flw`, `c.fsw`, and their `sp` forms, only on RV32), and Zcd (`c.fld`, `c.fsd`, and their `sp` forms). Every compressed instruction does exactly what a 32-bit instruction does (Section 10.6). Figure B.7 shows the formats. Only the return address of `c.jal` and `c.jalr` is `pc + 2`.

**Table B.23** What the compressed instructions stand for, sorted by function: memory, calculation, jumps. Limits without a name are those of the constant.

<!-- table: c-long -->

| instruction | stands for | limits | base |
|---|---|---|---|
| `c.fld fd',uimm(rs1')` | `fld fd',uimm(rs1')` | 0 to 248, step 8 | both |
| `c.lw rd',uimm(rs1')` | `lw rd',uimm(rs1')` | 0 to 124, step 4 | both |
| `c.flw fd',uimm(rs1')` | `flw fd',uimm(rs1')` | 0 to 124, step 4 | RV32 |
| `c.ld rd',uimm(rs1')` | `ld rd',uimm(rs1')` | 0 to 248, step 8 | RV64 |
| `c.fsd fs2',uimm(rs1')` | `fsd fs2',uimm(rs1')` | 0 to 248, step 8 | both |
| `c.sw rs2',uimm(rs1')` | `sw rs2',uimm(rs1')` | 0 to 124, step 4 | both |
| `c.fsw fs2',uimm(rs1')` | `fsw fs2',uimm(rs1')` | 0 to 124, step 4 | RV32 |
| `c.sd rs2',uimm(rs1')` | `sd rs2',uimm(rs1')` | 0 to 248, step 8 | RV64 |
| `c.fldsp fd,uimm(sp)` | `fld fd,uimm(sp)` | 0 to 504, step 8 | both |
| `c.lwsp rd,uimm(sp)` | `lw rd,uimm(sp)` | 0 to 252, step 4; rd not `x0` | both |
| `c.flwsp fd,uimm(sp)` | `flw fd,uimm(sp)` | 0 to 252, step 4 | RV32 |
| `c.ldsp rd,uimm(sp)` | `ld rd,uimm(sp)` | 0 to 504, step 8; rd not `x0` | RV64 |
| `c.fsdsp fs2,uimm(sp)` | `fsd fs2,uimm(sp)` | 0 to 504, step 8 | both |
| `c.swsp rs2,uimm(sp)` | `sw rs2,uimm(sp)` | 0 to 252, step 4 | both |
| `c.fswsp fs2,uimm(sp)` | `fsw fs2,uimm(sp)` | 0 to 252, step 4 | RV32 |
| `c.sdsp rs2,uimm(sp)` | `sd rs2,uimm(sp)` | 0 to 504, step 8 | RV64 |
| `c.addi4spn rd',sp,uimm` | `addi rd',sp,uimm` | 4 to 1020, step 4 | both |
| `c.nop` | `addi x0,x0,0` | | both |
| `c.addi rd,imm` | `addi rd,rd,imm` | -32 to 31, not 0; rd not `x0` | both |
| `c.addiw rd,imm` | `addiw rd,rd,imm` | -32 to 31; rd not `x0` | RV64 |
| `c.li rd,imm` | `addi rd,x0,imm` | -32 to 31; rd not `x0` | both |
| `c.addi16sp sp,imm` | `addi sp,sp,imm` | -512 to 496, step 16, not 0 | both |
| `c.lui rd,cimm` | `lui rd,cimm` | cimm: 1 to 31, or 0xfffe0 to 0xfffff; rd not `x0` or `x2` | both |
| `c.srli rd',shamt` | `srli rd',rd',shamt` | 1 to 63 | both |
| `c.srai rd',shamt` | `srai rd',rd',shamt` | 1 to 63 | both |
| `c.andi rd',imm` | `andi rd',rd',imm` | -32 to 31 | both |
| `c.sub rd',rs2'` | `sub rd',rd',rs2'` | | both |
| `c.xor rd',rs2'` | `xor rd',rd',rs2'` | | both |
| `c.or rd',rs2'` | `or rd',rd',rs2'` | | both |
| `c.and rd',rs2'` | `and rd',rd',rs2'` | | both |
| `c.subw rd',rs2'` | `subw rd',rd',rs2'` | | RV64 |
| `c.addw rd',rs2'` | `addw rd',rd',rs2'` | | RV64 |
| `c.slli rd,shamt` | `slli rd,rd,shamt` | 1 to 63; rd not `x0` | both |
| `c.mv rd,rs2` | `add rd,x0,rs2` | rd not `x0`; rs2 not `x0` | both |
| `c.add rd,rs2` | `add rd,rd,rs2` | rd not `x0`; rs2 not `x0` | both |
| `c.jal off` | `jal ra,off` | -2048 to 2046, step 2 | RV32 |
| `c.j off` | `jal x0,off` | -2048 to 2046, step 2 | both |
| `c.beqz rs1',off` | `beq rs1',x0,off` | -256 to 254, step 2 | both |
| `c.bnez rs1',off` | `bne rs1',x0,off` | -256 to 254, step 2 | both |
| `c.jr rs1` | `jalr x0,0(rs1)` | rs1 not `x0` | both |
| `c.ebreak` | `ebreak` | | both |
| `c.jalr rs1` | `jalr ra,0(rs1)` | rs1 not `x0` | both |

<!-- end -->

On RV32, the shift amounts end at 31: a set bit 12 is reserved for custom instructions there. In `c.lui`, the constant is written as for `lui`. The bits 17 to 12 are stored, and bit 17 is copied into all higher bits. A code that breaks a limit is reserved, a hint without effect, or another instruction: `c.mv` with `rs2` = `x0` would be `c.jr`. The halfword `0x0000` is always illegal.

<figure>
<img src="../figures/figB-7.svg" width="680" alt="The compressed formats from bit 15 to bit 0. CR (c.mv, c.jr): funct4, rd or rs1, rs2, op. CI (c.addi, c.lwsp): funct3, imm, rd or rs1, imm, op. CSS (c.swsp): funct3, imm, rs2, op. CIW (c.addi4spn): funct3, imm, rd', op. CL (c.lw): funct3, imm, rs1', imm, rd', op. CS (c.sw): funct3, imm, rs1', imm, rs2', op. CA (c.sub, c.and): funct6, rd' or rs1', funct2, rs2', op. CB (c.beqz): funct3, imm, rs1', imm, op. CB (c.srli, c.andi): funct3, imm, funct2, rd', imm, op. CJ (c.j): funct3, imm, op.">
<figcaption><b>Figure B.7</b> The nine compressed formats. CB has two variants, one for branches and one for calculations with a constant.</figcaption>
</figure>

**Table B.24** The bits of all compressed instructions. The digits are fixed bits, and the lowest two choose the quadrant. A set of numbers such as `uimm[2|6]` lists bits of the constant from left to right.

<!-- table: c-bits -->

| instruction | format | bits 15 to 0 |
|---|---|---|
| `c.addi4spn` | CIW | <code>000 uimm[5:4&#124;9:6&#124;2&#124;3] rd' 00</code> |
| `c.fld` | CL | `001 uimm[5:3] rs1' uimm[7:6] fd' 00` |
| `c.lw` | CL | <code>010 uimm[5:3] rs1' uimm[2&#124;6] rd' 00</code> |
| `c.flw` | CL | <code>011 uimm[5:3] rs1' uimm[2&#124;6] fd' 00</code> |
| `c.ld` | CL | `011 uimm[5:3] rs1' uimm[7:6] rd' 00` |
| `c.fsd` | CS | `101 uimm[5:3] rs1' uimm[7:6] fs2' 00` |
| `c.sw` | CS | <code>110 uimm[5:3] rs1' uimm[2&#124;6] rs2' 00</code> |
| `c.fsw` | CS | <code>111 uimm[5:3] rs1' uimm[2&#124;6] fs2' 00</code> |
| `c.sd` | CS | `111 uimm[5:3] rs1' uimm[7:6] rs2' 00` |
| `c.nop` | CI | `000 0 00000 00000 01` |
| `c.addi` | CI | `000 imm[5] rd imm[4:0] 01` |
| `c.jal` | CJ | <code>001 off[11&#124;4&#124;9:8&#124;10&#124;6&#124;7&#124;3:1&#124;5] 01</code> |
| `c.addiw` | CI | `001 imm[5] rd imm[4:0] 01` |
| `c.li` | CI | `010 imm[5] rd imm[4:0] 01` |
| `c.addi16sp` | CI | <code>011 imm[9] 00010 imm[4&#124;6&#124;8:7&#124;5] 01</code> |
| `c.lui` | CI | `011 cimm[17] rd cimm[16:12] 01` |
| `c.srli` | CB | `100 shamt[5] 00 rd' shamt[4:0] 01` |
| `c.srai` | CB | `100 shamt[5] 01 rd' shamt[4:0] 01` |
| `c.andi` | CB | `100 imm[5] 10 rd' imm[4:0] 01` |
| `c.sub` | CA | `100011 rd' 00 rs2' 01` |
| `c.xor` | CA | `100011 rd' 01 rs2' 01` |
| `c.or` | CA | `100011 rd' 10 rs2' 01` |
| `c.and` | CA | `100011 rd' 11 rs2' 01` |
| `c.subw` | CA | `100111 rd' 00 rs2' 01` |
| `c.addw` | CA | `100111 rd' 01 rs2' 01` |
| `c.j` | CJ | <code>101 off[11&#124;4&#124;9:8&#124;10&#124;6&#124;7&#124;3:1&#124;5] 01</code> |
| `c.beqz` | CB | <code>110 off[8&#124;4:3] rs1' off[7:6&#124;2:1&#124;5] 01</code> |
| `c.bnez` | CB | <code>111 off[8&#124;4:3] rs1' off[7:6&#124;2:1&#124;5] 01</code> |
| `c.slli` | CI | `000 shamt[5] rd shamt[4:0] 10` |
| `c.fldsp` | CI | <code>001 uimm[5] fd uimm[4:3&#124;8:6] 10</code> |
| `c.lwsp` | CI | <code>010 uimm[5] rd uimm[4:2&#124;7:6] 10</code> |
| `c.flwsp` | CI | <code>011 uimm[5] fd uimm[4:2&#124;7:6] 10</code> |
| `c.ldsp` | CI | <code>011 uimm[5] rd uimm[4:3&#124;8:6] 10</code> |
| `c.jr` | CR | `1000 rs1 00000 10` |
| `c.mv` | CR | `1000 rd rs2 10` |
| `c.ebreak` | CR | `1001 00000 00000 10` |
| `c.jalr` | CR | `1001 rs1 00000 10` |
| `c.add` | CR | `1001 rd rs2 10` |
| `c.fsdsp` | CSS | <code>101 uimm[5:3&#124;8:6] fs2 10</code> |
| `c.swsp` | CSS | <code>110 uimm[5:2&#124;7:6] rs2 10</code> |
| `c.fswsp` | CSS | <code>111 uimm[5:2&#124;7:6] fs2 10</code> |
| `c.sdsp` | CSS | <code>111 uimm[5:3&#124;8:6] rs2 10</code> |

<!-- end -->

**The same bits, two meanings.** Five codes mean different things on RV32 and RV64: `c.jal` and `c.addiw`, `c.flw` and `c.ld`, `c.fsw` and `c.sd`, `c.flwsp` and `c.ldsp`, `c.fswsp` and `c.sdsp`. For example, `0x2501` is `c.jal` with a distance of 1536 on RV32, and `c.addiw a0,0` on RV64. A program for one base therefore fails quickly on the other.

Newer extensions use what is left: Zcb adds short loads and stores of bytes and halfwords, `c.mul`, `c.not`, and extensions. Zcmp and Zcmt, for controllers, reuse the codes of Zcd.

## B.13 Bit manipulation and conditional operations

Sections 11.5 and 11.6 explain the uses. The extension B is Zba, Zbb, and Zbs together.

**Table B.25** Zba, Zbb, Zbs, Zbc, and Zicond.

*Zba: addresses.*

<!-- table: zba -->

| instruction | meaning | encoding | base |
|---|---|---|---|
| `sh1add rd,rs1,rs2` | `rd = (rs1 << 1) + rs2` | `R 33/2/10` | both |
| `sh2add rd,rs1,rs2` | `rd = (rs1 << 2) + rs2` | `R 33/4/10` | both |
| `sh3add rd,rs1,rs2` | `rd = (rs1 << 3) + rs2` | `R 33/6/10` | both |
| `add.uw rd,rs1,rs2` | `rd = u(rs1[31:0]) + rs2` | `R 3b/0/04` | RV64 |
| `sh1add.uw rd,rs1,rs2` | `rd = (u(rs1[31:0]) << 1) + rs2` | `R 3b/2/10` | RV64 |
| `sh2add.uw rd,rs1,rs2` | `rd = (u(rs1[31:0]) << 2) + rs2` | `R 3b/4/10` | RV64 |
| `sh3add.uw rd,rs1,rs2` | `rd = (u(rs1[31:0]) << 3) + rs2` | `R 3b/6/10` | RV64 |
| `slli.uw rd,rs1,shamt` | `rd = u(rs1[31:0]) << shamt` | `SH 1b/1/04` | RV64 |

<!-- end -->

*Zbb: logic, counting, comparing, rotating, bytes.*

<!-- table: zbb -->

| instruction | meaning | encoding | base |
|---|---|---|---|
| `andn rd,rs1,rs2` | `rd = rs1 & ~rs2` | `R 33/7/20` | both |
| `orn rd,rs1,rs2` | <code>rd = rs1 &#124; ~rs2</code> | `R 33/6/20` | both |
| `xnor rd,rs1,rs2` | `rd = ~(rs1 ^ rs2)` | `R 33/4/20` | both |
| `clz rd,rs1` | `rd = clz(rs1)` | `I 13/1/600` | both |
| `ctz rd,rs1` | `rd = ctz(rs1)` | `I 13/1/601` | both |
| `cpop rd,rs1` | `rd = cpop(rs1)` | `I 13/1/602` | both |
| `clzw rd,rs1` | `rd = clz(rs1[31:0])` | `I 1b/1/600` | RV64 |
| `ctzw rd,rs1` | `rd = ctz(rs1[31:0])` | `I 1b/1/601` | RV64 |
| `cpopw rd,rs1` | `rd = cpop(rs1[31:0])` | `I 1b/1/602` | RV64 |
| `max rd,rs1,rs2` | `rd = max(s(rs1), s(rs2))` | `R 33/6/05` | both |
| `maxu rd,rs1,rs2` | `rd = max(u(rs1), u(rs2))` | `R 33/7/05` | both |
| `min rd,rs1,rs2` | `rd = min(s(rs1), s(rs2))` | `R 33/4/05` | both |
| `minu rd,rs1,rs2` | `rd = min(u(rs1), u(rs2))` | `R 33/5/05` | both |
| `sext.b rd,rs1` | `rd = sext(rs1[7:0])` | `I 13/1/604` | both |
| `sext.h rd,rs1` | `rd = sext(rs1[15:0])` | `I 13/1/605` | both |
| `zext.h rd,rs1` | `rd = zext(rs1[15:0])` | `R 33/4/04 rs2=0` | RV32 |
| `zext.h rd,rs1` | `rd = zext(rs1[15:0])` | `R 3b/4/04 rs2=0` | RV64 |
| `rol rd,rs1,rs2` | `rd = rotl(rs1, rs2 mod XLEN)` | `R 33/1/30` | both |
| `ror rd,rs1,rs2` | `rd = rotr(rs1, rs2 mod XLEN)` | `R 33/5/30` | both |
| `rori rd,rs1,shamt` | `rd = rotr(rs1, shamt)` | `SH 13/5/30` | both |
| `rolw rd,rs1,rs2` | `rd = sext(rotl(rs1[31:0], rs2[4:0]))` | `R 3b/1/30` | RV64 |
| `rorw rd,rs1,rs2` | `rd = sext(rotr(rs1[31:0], rs2[4:0]))` | `R 3b/5/30` | RV64 |
| `roriw rd,rs1,shamt` | `rd = sext(rotr(rs1[31:0], shamt))` | `SH 1b/5/30` | RV64 |
| `orc.b rd,rs1` | `rd = orcb(rs1)` | `I 13/5/287` | both |
| `rev8 rd,rs1` | `rd = rev8(rs1)` | `I 13/5/698` | RV32 |
| `rev8 rd,rs1` | `rd = rev8(rs1)` | `I 13/5/6b8` | RV64 |

<!-- end -->

*Zbs: single bits.*

<!-- table: zbs -->

| instruction | meaning | encoding |
|---|---|---|
| `bset rd,rs1,rs2` | <code>rd = rs1 &#124; (1 &lt;&lt; (rs2 mod XLEN))</code> | `R 33/1/14` |
| `bclr rd,rs1,rs2` | `rd = rs1 & ~(1 << (rs2 mod XLEN))` | `R 33/1/24` |
| `binv rd,rs1,rs2` | `rd = rs1 ^ (1 << (rs2 mod XLEN))` | `R 33/1/34` |
| `bext rd,rs1,rs2` | `rd = (u(rs1) >> (rs2 mod XLEN)) & 1` | `R 33/5/24` |
| `bseti rd,rs1,shamt` | <code>rd = rs1 &#124; (1 &lt;&lt; shamt)</code> | `SH 13/1/14` |
| `bclri rd,rs1,shamt` | `rd = rs1 & ~(1 << shamt)` | `SH 13/1/24` |
| `binvi rd,rs1,shamt` | `rd = rs1 ^ (1 << shamt)` | `SH 13/1/34` |
| `bexti rd,rs1,shamt` | `rd = (u(rs1) >> shamt) & 1` | `SH 13/5/24` |

<!-- end -->

*Zbc: multiplication without carries (Section 13.4), and Zicond: a value or 0 (Section 11.6).*

<!-- table: zbc -->

| instruction | meaning | encoding |
|---|---|---|
| `clmul rd,rs1,rs2` | `rd = clmul(rs1, rs2)` | `R 33/1/05` |
| `clmulh rd,rs1,rs2` | `rd = clmul(rs1, rs2) >> XLEN` | `R 33/3/05` |
| `clmulr rd,rs1,rs2` | `rd = clmul(rs1, rs2) >> (XLEN - 1)` | `R 33/2/05` |
| `czero.eqz rd,rs1,rs2` | `rd = rs2 == 0 ? 0 : rs1` | `R 33/5/07` |
| `czero.nez rd,rs1,rs2` | `rd = rs2 != 0 ? 0 : rs1` | `R 33/7/07` |

<!-- end -->

`clz` and `ctz` count the zeros above the highest 1 and below the lowest 1. The result for 0 is the full width. `cpop` counts the ones. `orcb` makes each byte `0xff` if it is not 0, and `rev8` reverses the order of the bytes. `rotl(x, k)` and `rotr(x, k)` rotate `x` by `k` places. `clmul(a, b)` is the exclusive or of all `a << i` for which bit `i` of `b` is 1. It has up to 2 × XLEN - 1 bits. `clmulr` gives the bits 2 × XLEN - 2 to XLEN - 1 of it. `zext.h` and `rev8` have different codes on RV32 and RV64.

## B.14 Cache blocks, privileged instructions, and CSRs

**Table B.26** Instructions for cache blocks. `rs1` may point anywhere into the block, and 64 bytes are the usual size of a block.

<!-- table: cbo -->

| instruction | extension | meaning | encoding | § |
|---|---|---|---|---|
| `cbo.clean (rs1)` | Zicbom | write the block back if it is dirty, and keep it | `I 0f/2/001` | 33.3 |
| `cbo.flush (rs1)` | Zicbom | write the block back if it is dirty, and drop it | `I 0f/2/002` | 33.3 |
| `cbo.inval (rs1)` | Zicbom | drop the block, dirty or not (or flush it, if the system wants that) | `I 0f/2/000` | 33.3 |
| `cbo.zero (rs1)` | Zicboz | set all bytes of the block to 0 | `I 0f/2/004` | 28.5 |
| `prefetch.i poff(rs1)` | Zicbop | hint: the block will be executed | `PRE 13/6 rs2=0` | 28.5 |
| `prefetch.r poff(rs1)` | Zicbop | hint: the block will be read | `PRE 13/6 rs2=1` | 28.5 |
| `prefetch.w poff(rs1)` | Zicbop | hint: the block will be written | `PRE 13/6 rs2=3` | 28.5 |

<!-- end -->

PRE is format S with 0 in the place of `imm[4:0]`, and `rs2` names the kind of prefetch. The constant is a multiple of 32 from -2048 to 2016. The word is that of an `ori` to `x0`, so an old processor does nothing. The `cbo` instructions in lower modes need permission in `menvcfg` and `senvcfg`.

**Table B.27** Privileged instructions, and the fields of `mstatus` in Figure B.6.

<!-- table: priv -->

| instruction | meaning | word or encoding | § |
|---|---|---|---|
| `mret` | return from a trap in M mode: pc = mepc | `30200073` | 12.3 |
| `sret` | return from a trap in S mode: pc = sepc | `10200073` | 12.3 |
| `wfi` | wait until an interrupt is waiting, or do nothing | `10500073` | 12.6 |
| `sfence.vma rs1,rs2` | on this hart, forget old translations of address rs1 in address space rs2 | `R 73/0/09` | 31.3 |

<!-- end -->

| field | bits | meaning |
|---|---|---|
| SIE, MIE | 1, 3 | interrupts allowed in S mode, in M mode |
| SPIE, MPIE | 5, 7 | their values before the trap |
| SPP, MPP | 8, 12:11 | mode before the trap: 0 is U, 1 is S, 3 is M |
| FS, VS | 14:13, 10:9 | state of the floating-point and vector registers: 0 off, 1 initial, 2 clean, 3 dirty. If 0, their instructions are illegal |
| MPRV | 17 | loads and stores (not fetches) in M mode are translated and checked as if the mode were MPP |
| SUM, MXR | 18, 19 | S mode may use pages of U mode; loads may read pages that are only executable |
| TVM, TW, TSR | 20, 21, 22 | trap on `sfence.vma` and `satp`, on `wfi`, on `sret` |

- **A trap** into M mode copies MIE to MPIE, clears MIE, and writes the old mode to MPP. `mret` reverses this: MIE = MPIE, the mode is MPP, then MPIE = 1 and MPP = U. A trap into S mode and `sret` do the same with SIE, SPIE, and SPP. A return to a mode below M also clears MPRV.
- **`mret`** needs M mode, and `sret` S mode or higher. In a lower mode they are illegal instructions, and so is `sfence.vma` in U mode.
- **`wfi`** ends when an interrupt is waiting that is allowed in `mie`, even if MIE is 0 (Section 12.6). It may also do nothing at all. In S mode with TW = 1, and in U mode if there is an S mode, it can be an illegal instruction.
- **`sfence.vma`** also orders: earlier stores to the page table come before later translations. It works only on the hart that executes it. The others need an interrupt that makes them do the same (Section 31.3). If `rs2` is not `x0`, translations of global pages stay.

**Table B.28** The most important CSRs. "Access" is the lowest mode that may use the register. Bits 9 and 8 of the number say it, and if bits 11 and 10 are both 1, the register can only be read.

<!-- table: csr -->

| number | name | access | content | § |
|---|---|---|---|---|
| `0x001` | `fflags` | U | the five floating-point flags | 5.7 |
| `0x002` | `frm` | U | the dynamic rounding mode | 5.7 |
| `0x003` | `fcsr` | U | both in one register (Figure B.6) | 5.7 |
| `0xc00` | `cycle` | U, read only | clock cycles | 12.2 |
| `0xc01` | `time` | U, read only | real time in ticks | 12.6 |
| `0xc02` | `instret` | U, read only | completed instructions | 16.1 |
| `0xc80` | `cycleh` | U, read only | upper half of `cycle`, RV32 only |  |
| `0xc81` | `timeh` | U, read only | upper half of `time`, RV32 only |  |
| `0xc82` | `instreth` | U, read only | upper half of `instret`, RV32 only |  |
| `0x100` | `sstatus` | S | the part of `mstatus` that S mode may see |  |
| `0x104` | `sie` | S | allowed interrupts of S mode |  |
| `0x105` | `stvec` | S | address of the S-mode trap handler |  |
| `0x106` | `scounteren` | S | which counters U mode may read | 12.2 |
| `0x140` | `sscratch` | S | free for the handler |  |
| `0x141` | `sepc` | S | `pc` of the trap |  |
| `0x142` | `scause` | S | reason of the trap |  |
| `0x143` | `stval` | S | address or instruction of the trap |  |
| `0x144` | `sip` | S | waiting interrupts of S mode |  |
| `0x14d` | `stimecmp` | S | time of the next timer interrupt of S mode (Sstc) |  |
| `0x180` | `satp` | S | mode, address space, and root of the page table | 31.2 |
| `0xf11` | `mvendorid` | M, read only | maker of the core |  |
| `0xf12` | `marchid` | M, read only | design of the core |  |
| `0xf13` | `mimpid` | M, read only | version of the design |  |
| `0xf14` | `mhartid` | M, read only | number of this hart | 15.3 |
| `0x300` | `mstatus` | M | modes and interrupt enable (Figure B.6) | 12.2 |
| `0x301` | `misa` | M | XLEN and letters of the extensions | 12.2 |
| `0x302` | `medeleg` | M | exceptions that go to S mode |  |
| `0x303` | `mideleg` | M | interrupts that go to S mode |  |
| `0x304` | `mie` | M | allowed interrupts | 12.2 |
| `0x305` | `mtvec` | M | address of the M-mode trap handler | 12.2 |
| `0x306` | `mcounteren` | M | which counters lower modes may read | 12.2 |
| `0x30a` | `menvcfg` | M | features for lower modes, such as `cbo` |  |
| `0x310` | `mstatush` | M | upper half of `mstatus`, RV32 only |  |
| `0x340` | `mscratch` | M | free for the handler | 12.2 |
| `0x341` | `mepc` | M | `pc` of the trap | 12.2 |
| `0x342` | `mcause` | M | reason of the trap | 12.3 |
| `0x343` | `mtval` | M | address or instruction of the trap | 12.2 |
| `0x344` | `mip` | M | waiting interrupts | 12.2 |
| `0x3a0` | `pmpcfg0` | M | rights of the first physical memory regions | 32.5 |
| `0x3b0` | `pmpaddr0` | M | address of the first region; 63 more follow | 32.5 |
| `0xb00` | `mcycle` | M | like `cycle`, but writable | 12.2 |
| `0xb02` | `minstret` | M | like `instret`, but writable |  |
| `0xb80` | `mcycleh` | M | upper half of `mcycle`, RV32 only | 12.2 |
| `0xb82` | `minstreth` | M | upper half of `minstret`, RV32 only |  |

<!-- end -->

The CSRs of S mode are used like those of M mode with the same name, and `medeleg` and `mideleg` decide which traps from S and U mode go there. A trap never goes to a lower mode: an exception in M mode stays in M mode, and a delegated interrupt waits until the hart leaves M mode. The lowest two bits of `mtvec` and `stvec` are a mode. With 0, all traps go to the same address. With 1, interrupts go to that address plus 4 times their code. In `mcause` and `scause`, the highest bit is 1 for interrupts:

| code | exception | code | exception |
|---|---|---|---|
| 0 | instruction address misaligned | 8 | `ecall` from U mode |
| 1 | instruction access fault | 9 | `ecall` from S mode |
| 2 | illegal instruction | 11 | `ecall` from M mode |
| 3 | breakpoint | 12 | instruction page fault |
| 4 | load address misaligned | 13 | load page fault |
| 5 | load access fault | 15 | store or AMO page fault |
| 6 | store or AMO address misaligned | 18 | software check |
| 7 | store or AMO access fault | 19 | hardware error |

Code 16 is a double trap (Smdbltrp and Ssdbltrp), and the codes 10 and 20 to 23 belong to the hypervisor. The interrupts are 1, 5, and 9 for S mode (software, timer, external), and 3, 7, and 11 for M mode in the same order. 13 is the overflow of a counter (Sscofpmf). If several wait for the same mode, the order is 11, 3, 7, 9, 1, 5, 13.

One instruction can have several exceptions. The first one in this order is reported: a problem of the fetch (12, 1), illegal instruction (2), misaligned jump target (0), `ecall` or `ebreak`, then the page fault or access fault of the data (13, 15, 5, 7). A misaligned data address (4, 6) can come before or after these faults. The implementation decides.

`satp` contains, on RV32, MODE (bit 31), ASID (30 to 22), and PPN (21 to 0). On RV64 it contains MODE (63 to 60), ASID (59 to 44), and PPN (43 to 0). MODE is 0 for no translation, 1 for Sv32, 8 for Sv39, 9 for Sv48, and 10 for Sv57.

**Page table entries** have in bits 7 to 0 the flags D, A, G, U, X, W, R, and V (Section 31.2), and two free bits for the kernel above them. The PPN follows from bit 10: up to bit 31 in Sv32, and up to bit 53 in Sv39, Sv48, and Sv57. These three also have PBMT in bits 62 and 61 (0 as the memory says, 1 not cached, 2 for devices, with Svpbmt), and N in bit 63 for blocks of 64 KiB (Svnapot). **Each byte of `pmpcfg`** has R, W, and X in bits 0 to 2, the mode A in bits 4 and 3 (0 off, 1 TOR, 2 NA4, 3 NAPOT), and the lock L in bit 7 (Section 32.5).

## B.15 Pseudoinstructions, relocations, and calls

**Table B.29** Pseudoinstructions that stand for one instruction. If no extension is given, the base is enough. For `.d`, there are the same floating-point forms.

<!-- table: pseudo -->

| written | stands for | meaning |
|---|---|---|
| `nop` | `addi x0,x0,0` | do nothing |
| `mv rd,rs` | `addi rd,rs,0` | `rd = rs` |
| `not rd,rs` | `xori rd,rs,-1` | `rd = ~rs` |
| `neg rd,rs` | `sub rd,x0,rs` | `rd = -rs` |
| `negw rd,rs` | `subw rd,x0,rs` | `rd = sext((-rs)[31:0])` (RV64) |
| `sext.w rd,rs` | `addiw rd,rs,0` | `rd = sext(rs[31:0])` (RV64) |
| `seqz rd,rs` | `sltiu rd,rs,1` | `rd = rs == 0` |
| `snez rd,rs` | `sltu rd,x0,rs` | `rd = rs != 0` |
| `sltz rd,rs` | `slt rd,rs,x0` | `rd = s(rs) < 0` |
| `sgtz rd,rs` | `slt rd,x0,rs` | `rd = s(rs) > 0` |
| `beqz rs,off` | `beq rs,x0,off` | branch if rs == 0 |
| `bnez rs,off` | `bne rs,x0,off` | branch if rs != 0 |
| `blez rs,off` | `bge x0,rs,off` | branch if s(rs) <= 0 |
| `bgez rs,off` | `bge rs,x0,off` | branch if s(rs) >= 0 |
| `bltz rs,off` | `blt rs,x0,off` | branch if s(rs) < 0 |
| `bgtz rs,off` | `blt x0,rs,off` | branch if s(rs) > 0 |
| `bgt rs,rt,off` | `blt rt,rs,off` | branch if s(rs) > s(rt) |
| `ble rs,rt,off` | `bge rt,rs,off` | branch if s(rs) <= s(rt) |
| `bgtu rs,rt,off` | `bltu rt,rs,off` | branch if u(rs) > u(rt) |
| `bleu rs,rt,off` | `bgeu rt,rs,off` | branch if u(rs) <= u(rt) |
| `j off` | `jal x0,off` | jump |
| `jal off` | `jal ra,off` | call |
| `jr rs` | `jalr x0,0(rs)` | jump to the address in rs |
| `jalr rs` | `jalr ra,0(rs)` | call the address in rs |
| `ret` | `jalr x0,0(ra)` | return |
| `fence` | `fence iorw,iorw` | order everything |
| `csrr rd,csr` | `csrrs rd,csr,x0` | read (Zicsr) |
| `csrw csr,rs` | `csrrw x0,csr,rs` | write (Zicsr) |
| `csrs csr,rs` | `csrrs x0,csr,rs` | set bits (Zicsr) |
| `csrc csr,rs` | `csrrc x0,csr,rs` | clear bits (Zicsr) |
| `csrwi csr,uimm` | `csrrwi x0,csr,uimm` | write a constant (Zicsr) |
| `csrsi csr,uimm` | `csrrsi x0,csr,uimm` | set bits (Zicsr) |
| `csrci csr,uimm` | `csrrci x0,csr,uimm` | clear bits (Zicsr) |
| `rdcycle rd` | `csrrs rd,cycle,x0` | clock cycles (Zicntr) |
| `rdtime rd` | `csrrs rd,time,x0` | real time (Zicntr) |
| `rdinstret rd` | `csrrs rd,instret,x0` | completed instructions (Zicntr) |
| `rdcycleh rd` | `csrrs rd,cycleh,x0` | upper half (Zicntr RV32) |
| `rdtimeh rd` | `csrrs rd,timeh,x0` | upper half (Zicntr RV32) |
| `rdinstreth rd` | `csrrs rd,instreth,x0` | upper half (Zicntr RV32) |
| `fmv.s fd,fs` | `fsgnj.s fd,fs,fs` | copy (F) |
| `fabs.s fd,fs` | `fsgnjx.s fd,fs,fs` | absolute value (F) |
| `fneg.s fd,fs` | `fsgnjn.s fd,fs,fs` | negate (F) |
| `fgt.s rd,fs,ft` | `flt.s rd,ft,fs` | `rd = fs > ft` (F) |
| `fge.s rd,fs,ft` | `fle.s rd,ft,fs` | `rd = fs >= ft` (F) |
| `frflags rd` | `csrrs rd,fflags,x0` | read the flags (F) |
| `fsflags rs` | `csrrw x0,fflags,rs` | write the flags (F) |
| `frrm rd` | `csrrs rd,frm,x0` | read the rounding mode (F) |
| `fsrm rs` | `csrrw x0,frm,rs` | write the rounding mode (F) |
| `frcsr rd` | `csrrs rd,fcsr,x0` | read fcsr (F) |
| `fscsr rs` | `csrrw x0,fcsr,rs` | write fcsr (F) |
| `zext.b rd,rs` | `andi rd,rs,255` | `rd = zext(rs[7:0])` |
| `zext.w rd,rs` | `add.uw rd,rs,x0` | `rd = zext(rs[31:0])` (Zba RV64) |
| `sfence.vma` | `sfence.vma x0,x0` | forget all translations on this hart (privileged) |
| `sfence.vma rs` | `sfence.vma rs,x0` | forget those of one address on this hart (privileged) |

<!-- end -->

**Table B.30** Pseudoinstructions that stand for several instructions.

| written | stands for |
|---|---|
| `li rd,c` | `addi`, or `lui` and `addi` (`addiw` on RV64), or up to 8 instructions on RV64 |
| `la rd,sym` | `auipc rd,%pcrel_hi(sym)` and `addi rd,rd,%pcrel_lo(label)`; in position-independent code, a load from the GOT |
| `lla rd,sym` | the same, always relative to the `pc` |
| `lw rd,sym` | `auipc rd,...` and `lw rd,...(rd)`; the same for all integer loads |
| `sw rs,sym,rt` | `auipc rt,...` and `sw rs,...(rt)`; the same for all stores |
| `call f` | `auipc ra,...` and `jalr ra,...(ra)`. The linker makes one `jal` of it if `f` is near |
| `tail f` | `auipc t1,...` and `jalr x0,...(t1)` |

**Table B.31** Relocation operators in assembly, and the relocation types that they create (Section 14.3). The types begin with `R_RISCV_`.

| operator | in | type | value |
|---|---|---|---|
| `%hi(s)` | `lui` | `HI20` | upper 20 bits of `s + 0x800` |
| `%lo(s)` | `addi`, loads; stores | `LO12_I`, `LO12_S` | lower 12 bits of `s` |
| `%pcrel_hi(s)` | `auipc` | `PCREL_HI20` | upper 20 bits of `s - pc + 0x800` |
| `%pcrel_lo(l)` | `addi`, loads; stores | `PCREL_LO12_I`, `PCREL_LO12_S` | lower 12 bits; `l` is the label of the `auipc` |
| `%got_pcrel_hi(s)` | `auipc` | `GOT_HI20` | the same for the GOT entry of `s` |
| `%tprel_hi(s)` | `lui` | `TPREL_HI20` | upper 20 bits of the offset from `tp`, `+ 0x800` |
| `%tprel_add(s)` | `add` | `TPREL_ADD` | marks the addition of `tp` for the linker |
| `%tprel_lo(s)` | `addi`, loads; stores | `TPREL_LO12_I`, `TPREL_LO12_S` | lower 12 bits of the offset from `tp` |
| `%tls_ie_pcrel_hi(s)` | `auipc` | `TLS_GOT_HI20` | GOT entry with the offset from `tp` |
| `%tls_gd_pcrel_hi(s)` | `auipc` | `TLS_GD_HI20` | GOT entry for `__tls_get_addr` |

### Calling convention

Section 9.4 and Section 9.7 give the reasons. Table B.2 says which registers survive a call.

- **Stack.** `sp` is a multiple of 16 at every call. The stack grows down, and nothing below `sp` is safe.
- **Integers and pointers** go to `a0` to `a7` in order, and then to the stack. Results come back in `a0` and `a1`.
- **Narrow types.** A value below 32 bits is first extended to 32 bits according to its type. Then 32 bits are sign-extended to XLEN, also for `unsigned`.
- **Values of 2 × XLEN bits** take two registers, low half first, or the last register and the stack. Only a variable argument (`...`) whose *alignment* is 2 × XLEN bits must start at an even register, for example `long long` on RV32.
- **Structures** up to 2 × XLEN bits are packed into one or two registers. Larger ones are passed by address: the caller makes a copy. For a larger result, the caller passes the address of the space in `a0`.
- **Floating point.** With the ABIs `ilp32f`, `ilp32d`, `lp64f`, and `lp64d`, values that fit go to `fa0` to `fa7`, and then to integer registers and the stack. A structure of one or two floating-point members, or of one and an integer, also uses such registers. With `ilp32` and `lp64`, and for all variable arguments, they are passed like integers.

## B.16 Differences between RV32 and RV64

**Table B.32** What changes with the width of the registers.

| topic | RV32 | RV64 |
|---|---|---|
| registers, addresses, `pc` | 32 bits | 64 bits |
| shift amounts | 5 bits. Bit 25 of the word must be 0 | 6 bits. Bit 25 is `shamt[5]` |
| 32-bit arithmetic | `add`, `sub`, `sll`, ... | `addw`, `subw`, `sllw`, `mulw`, `divw`, ... |
| 32-bit loads | `lw` | `lw` (sign-extended), `lwu` (zero-extended) |
| 64-bit loads and stores | two of 32 bits, or `ld` and `sd` with a pair of registers (Zilsd) | `ld`, `sd` |
| `lui`, `auipc` | 32-bit constant | the same, sign-extended to 64 bits |
| 32-bit values in registers | fill the register | always sign-extended, also `unsigned` |
| product of two 32-bit numbers | `mul` and `mulh` or `mulhu` | one `mul`. `unsigned` numbers must be zero-extended first |
| atomic instructions | `.w`, and `amocas.d` with a pair of registers (Zacas) | `.w` and `.d` |
| `double` and integer registers | through memory, or `fmvh.x.d`, `fmvp.d.x` (Zfa) | `fmv.x.d`, `fmv.d.x` |
| 64-bit integers and floating point | library | `fcvt.l`, `fcvt.lu` |
| `zext.h`, `rev8` | `33/4/04`, `13/5/698` | `3b/4/04`, `13/5/6b8` |
| compressed codes | `c.jal`, `c.flw`, `c.fsw`, `c.flwsp`, `c.fswsp` | `c.addiw`, `c.ld`, `c.sd`, `c.ldsp`, `c.sdsp` |
| only here | | `c.addw`, `c.subw`, and shifts by 32 to 63 |
| 64-bit CSRs | two halves, as `mcycle` and `mcycleh` | one register |
| virtual memory | Sv32 | Sv39, Sv48, Sv57 |
| usual ABIs, size of `long` | `ilp32`, `ilp32f`, `ilp32d`: 4 bytes | `lp64`, `lp64f`, `lp64d`: 8 bytes |

A program for RV32 does not run on an RV64 processor by itself, although most codes are the same: `add` then works on 64 bits, and `c.jal` becomes `c.addiw`.

## B.17 Vector instructions

The V extension is described in Chapter 39. Table B.33 gives only an overview, without codes. Its instructions use the opcodes `0x57`, `0x07`, and `0x27`.

**Table B.33** The groups of vector instructions.

| group | examples | operands |
|---|---|---|
| configuration | `vsetvli`, `vsetivli`, `vsetvl` | set the element width, the grouping of registers, and the number of elements |
| memory, unit stride | `vle32.v`, `vse32.v` | elements that follow each other |
| memory, strided | `vlse32.v`, `vsse32.v` | a constant distance in bytes |
| memory, indexed | `vluxei32.v`, `vsoxei32.v` | a vector of distances |
| memory, special | `vlseg3e8.v`, `vle32ff.v`, `vl1re32.v` | structures, loops without a known end, whole registers |
| integer | `vadd`, `vsub`, `vand`, `vsll`, `vmin`, `vmul`, `vmacc` | `.vv` and `.vx`: vector or register as second operand. `vadd`, `vand`, and `vsll` also have `.vi`, a constant |
| widening, narrowing | `vwadd`, `vwmul`, `vnsrl` | results of twice or half the width |
| fixed point | `vsadd`, `vaadd`, `vsmul`, `vnclip` | with saturation or rounding |
| floating point | `vfadd`, `vfmacc`, `vfdiv`, `vfcvt` | `.vv`, `.vf` |
| comparisons, masks | `vmseq`, `vmslt`, `vmand`, `vcpop.m`, `vfirst.m` | one bit per element, in a vector register |
| choice | `vmerge`, and `v0.t` on most instructions | elements without a mask bit are left out |
| reductions | `vredsum.vs`, `vredmax.vs`, `vfredosum.vs` | from a vector to one element |
| moving elements | `vslideup`, `vslide1down`, `vrgather`, `vcompress` | permutations |
| single values | `vmv.x.s`, `vmv.s.x`, `vmv.v.x` | between element 0 and a register, or one value to all elements |

The state is in the CSRs `vstart`, `vl`, `vtype`, `vlenb`, `vxsat`, `vxrm`, and `vcsr`, which joins the last two. CSR instructions can only read `vl`, `vtype`, and `vlenb`.

## B.18 Names of extensions and profiles

A name begins with `rv32i`, `rv64i`, `rv32e`, or `rv64e`. Then come the letters in a fixed order, here for the common ones: M, A, F, D, C, B, V, H. Names with several letters follow, separated by underscores: first those with Z, sorted by the category in their second letter, then those with S, and last private ones with X. Case does not matter. G stands for IMAFD with Zicsr and Zifencei.

**Table B.34** The beginning of a name.

| begin | extensions for | examples |
|---|---|---|
| `Zi`, `Zm`, `Za`, `Zf`, `Zc`, `Zb`, `Zk`, `Zv` | user programs; the second letter names the relative | Zicsr, Zmmul, Zalrsc, Zfh, Zcb, Zba, Zkne, Zvbb |
| `Ss`, `Sv` | supervisor mode; virtual memory | Sstc, Svinval, Sv39 |
| `Sh`, `Sm` | hypervisor; machine mode | Shtvala, Smstateen |
| `X` | one company, not standard | XTheadBa |

Many extensions include others. D needs F, F needs Zicsr, and V needs D. C includes Zca, with F on RV32 also Zcf, and with D also Zcd.

A **profile** fixes a list that software can count on (Section 8.1). For processors with a full operating system there are RVA22, RVA23, and RVB23. RVB23 is like RVA23, but leaves V and H optional. Ready-made systems that must run everywhere build on the RVA line. The names end in `U64` for what user programs may use, and in `S64` for what the kernel may use in addition.

**Table B.35** Mandatory extensions of the profiles.

| profile | contains |
|---|---|
| RVA22U64 | RV64I, M, A, F, D, C, Zicsr, Zicntr, Zihpm, Zba, Zbb, Zbs, Zfhmin, Zihintpause, Zicbom, Zicbop, Zicboz with blocks of 64 bytes, and Zkt (constant time) |
| RVA23U64 | all of RVA22U64, and V, Zvfhmin, Zvbb, Zvkt, Zicond, Zcb, Zfa, Zawrs, Zihintntl, Zimop, Zcmop, Supm |
| RVA22S64 | Zifencei, and for the kernel among others Svpbmt and Svinval |
| RVA23S64 | all of RVA22S64, and among others H (hypervisor), Svnapot, Sstc, Sscofpmf, Ssnpm |

The profiles also promise properties of the memory, for example that misaligned loads and stores of user programs work (Zicclsm), although perhaps slowly.

## References

1. RISC-V International, *The RISC-V Instruction Set Manual, Volume I: Unprivileged Architecture*, version 20260120, 2026. RV32I in Chapter 2, RV64I in 4, Zifencei in 5, Zicsr in 6, counters in 7, Zihintpause in 9, Zicond in 11, M in 12, A in 13 (loops with guaranteed progress in Section 13.3), cache blocks in 20, F in 21, D in 22 (boxing in Section 22.2), Zfh in 24, Zfa in 26, C in 28 and 29, bit manipulation in 30, V in 31, opcodes in 36, names in 37. The instructions, encodings, and special cases follow it; the wording and the notation of this appendix are our own.
2. RISC-V International, *The RISC-V Instruction Set Manual, Volume II: Privileged Architecture*, version 20250508, 2025. CSRs, `mstatus`, causes, `mret`, `wfi`, and `sfence.vma`.
3. RISC-V International, *RISC-V ABIs Specification*. The calling convention and the relocations.
4. RISC-V International, *RISC-V Profiles* and *RVA23 Profile*. The lists of the profiles.
