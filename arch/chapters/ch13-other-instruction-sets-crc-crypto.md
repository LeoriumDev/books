# Chapter 13. Other instruction sets, CRC, and crypto

RISC-V has 32 registers, fixed instructions, and no flags. After five chapters, this may look natural. It is not. Each of these decisions was once made differently, by good engineers, for good reasons. Some of their ideas are still in the computer on your desk, and some cost their inventors a decade.

The second half of the chapter asks the opposite question. When is it worth *adding* an instruction? Two jobs serve as examples, a checksum and a cipher. For the first, a clever program beats the special instruction. For the second, the most important reason is not speed.

By the end of this chapter, you can:

- compare machines with a stack, an accumulator, and registers by numbers
- explain why delayed branches, register windows, and conditions in every instruction were given up
- find the borders of x86 instructions in a row of bytes
- calculate a CRC on paper and in three ways in a program, and say which errors it finds
- judge a proposal for a new instruction
- write a table lookup that does not betray its index

You need Chapters 8 to 11. Later chapters explain caches and pipelines in detail. Here, one sentence is enough each time.

## 13.1 Where the operands are

### Four answers

An addition needs two numbers and a place for the result. How does an instruction name them? Let us calculate `g = (a - b) + d * e`.

**A stack machine** names nothing. Its operations take the upper two values of a stack and put the result back. Figure 13.1 shows the stack after each step.

```text
push a; push b; sub; push d; push e; mul; add; pop g
```

<figure>
<img src="../figures/fig13-1.svg" width="680" alt="The stack after each of eight instructions. push a: a. push b: a, b. sub: a minus b. push d: a minus b, d. push e: a minus b, d, e. mul: a minus b, d times e. add: the sum. pop g: empty. The four pushes and the pop use the data memory, together five accesses.">
<figcaption><b>Figure 13.1</b> The stack machine at work. Three of the eight instructions need no data memory.</figcaption>
</figure>

**An accumulator machine** has one special register. Each instruction names one operand in memory: `load d; mul e; store t; load a; sub b; add t; store g`.

**A memory-memory machine** names three addresses: `mul t, d, e; sub g, a, b; add g, g, t`.

**A load-store machine** such as RISC-V works only with registers: four loads, three operations, one store.

**Table 13.1** The same line on four machines (addresses with 16 bits, operations with 8, registers with 5; RISC-V with its real 32 bits)

| machine | instructions | accesses to data memory | bytes of code |
|---|---|---|---|
| stack (upper values in registers) | 8 | 5 | 18 |
| accumulator | 7 | 7 | 21 |
| memory-memory | 3 | 9 | 21 |
| load-store | 8 | 5 | 32 |

Whoever counts instructions chooses the third. Whoever counts bytes chooses the first. In the 1960s, when memory was expensive, both were good arguments. But look at the third column, and think of the next line of the program. It probably needs `a` or `d` again. In the load-store machine, they are still in registers. In the others, they are not. This is the advantage that the table does not show, and it decided the matter.

### Alive in software

The stack machine did not die. It lives where a program is *sent* and not executed directly: the bytecode of Java, and WebAssembly in browsers. The code is short, a compiler for it is simple, and it says nothing about the number of registers of the real processor. Before execution, a translator turns the stack places into registers.

### One instruction is enough

How little does a computer need? One instruction, for example this one, with three addresses:

> `a b c`: subtract word *a* from word *b*. If the result is not positive, go on at *c*.

With it, one can add (subtract from 0, then subtract that), copy, jump, and thus calculate everything. In the lab, you build this machine and write an addition for it, in nine words. It is a good antidote to the question "Can this ISA do X?" Every ISA can do X. The question is always what it costs.

### Check yourself

1. Write `(a + b) * (a + b)` for a stack machine. Which additional instruction makes it shorter?
2. The smallest microcontrollers often have one accumulator and 100 bytes of memory on the chip. Why does the argument for registers not apply to them?

<details><summary>Answers</summary>

1. push a; push b; add; push a; push b; add; mul. With "duplicate the top": push a; push b; add; dup; mul.
2. Their data memory is as fast as registers, and it is small, so an address is short. In effect, the 100 bytes *are* the registers.

</details>

## 13.2 Four ideas that did not last

### The instruction after the branch

A processor with a pipeline fetches the next instruction before it knows whether a branch is taken (Section 23.4). The designers of MIPS and SPARC, in the 1980s, had an idea: declare the instruction *after* a branch to belong to it. It is always executed, taken or not. So the hardware needs to throw nothing away, and the compiler moves something useful into this **delay slot**.

```text
loop: lw    t0, 0(a0)
      addiu a0, a0, 4
      bne   a0, a1, loop
      addu  v0, v0, t0   # in the loop!
```

For a pipeline with five stages, this was perfect. But the next generations had longer pipelines and fetched four instructions at once. One slot was far too little then, and branch prediction solved the problem better (Chapter 35). The slot stayed in the instruction set all the same, and with it a special case in every trap handler, debugger, and compiler. The new edition of MIPS in 2014 added branches without a slot. RISC-V never had one.

### Fresh registers for each call

A function call saves and restores registers (Section 9.4). SPARC avoided this with **register windows**. The chip had, say, 136 registers, and a function saw 32 of them. A call moved the window: the caller's "out" registers became the callee's "in" registers. No load, no store. Figure 13.2 shows two windows.

<figure>
<img src="../figures/fig13-2.svg" width="680" alt="A row of registers: 8 global ones, then groups of 8. The caller sees the global ones and the groups in, local, and out. The callee sees the global ones and the next three groups, of which the first is the same as the out group of the caller.">
<figcaption><b>Figure 13.2</b> Two windows of SPARC overlap. The caller puts an argument into an "out" register, and the function finds it in an "in" register.</figcaption>
</figure>

When all windows are used, the oldest must go to memory, by a trap. For normal programs, this is rare. But a switch between programs had to save much more, and compilers learned to use 32 fixed registers well. The decisive cost came later. Processors that start several instructions per cycle, or rename registers (Section 36.2), need many ports, and many ports to a file of this size are very expensive. Intel's Itanium had a similar mechanism, and RISC-V decided against it.

### A condition in every instruction

In the 32-bit Arm set, the upper 4 bits of nearly every instruction are a condition. `strne r2, [r0]` stores only if the last comparison gave "not equal". This is **predication**. A short `if` needs no branch.

The price: 4 of 32 bits, in *all* instructions, although most are executed always. Three operands with 16 registers and a constant became tight. There is also a hidden third or fourth input: an instruction that is not executed must keep the *old* value of its target, so it must read it. In the 64-bit set of 2011, Arm removed the conditions and added a few special instructions instead, such as `csel`, which chooses one of two values.

### Flags

Chapter 8 explained why RISC-V has no flags. Here is the part that x86 designers curse. `add` writes all six arithmetic flags. `inc` writes five and leaves the carry flag as it was. So after `add` and `inc`, the flags come from *two* instructions. A processor that executes out of order must follow both and put the parts together when somebody reads them. This is a rare case. It still has to be right on every chip since 1978.

Flags have one honest strength: long numbers. An addition of 4,096 bits is a chain of `adc`, one instruction for each 64 bits. RISC-V needs a comparison to find each carry, and so about 5 instructions instead of 1. Libraries for cryptography notice this.

### What the four have in common

Each idea made *one implementation* faster and wrote its form into the *contract*. The implementation was gone after five years. The contract stayed for thirty. A test for each new proposal is therefore: does it still help a machine that is ten times as large, and one that is ten times as small?

### Check yourself

1. A trap happens in a delay slot, and the branch before it is taken. Why is one saved program counter not enough?
2. Vector instructions today do have a condition for each element (Section 39.3). Why is it worthwhile there?

<details><summary>Answers</summary>

1. After the trap, the instruction in the slot must be repeated, and *then* the target of the branch must follow, not the next address. MIPS therefore saves the address of the branch and a bit that says "in the slot", and repeats the branch.
2. A vector instruction handles many elements, for some of which the condition is true and for others not. A branch can only decide for all. And the cost of the condition is shared by many elements.

</details>

## 13.3 Instructions of different length

### x86 from the inside

An x86 instruction has 1 to 15 bytes. It is built from parts, of which only the operation is always there:

| part | bytes | meaning |
|---|---|---|
| prefixes | 0 or more | for example 66: 16-bit data |
| REX | 0 or 1 | 40 to 4F: 64-bit data, and the upper bit of register numbers |
| operation | 1 to 3 | |
| ModRM | 0 or 1 | a register, and a register or an address |
| SIB | 0 or 1 | scale, index, base |
| distance | 0, 1, 2, or 4 | added to the address |
| constant | 0, 1, 2, 4, or 8 | |

There are two exceptions. With mod = 0, the value 5 for rm or for the base means that a distance of 4 bytes follows. And the index 100 in a SIB means "no index". Vector instructions replace some of these parts by a prefix of 2 to 4 bytes (VEX, EVEX).

*Example:* `48 8b 44 87 08`. 48 is REX with the bit W: 64 bits. 8b is "load a register". 44 is 01 000 100 in binary: mod = 1 says that a distance of 1 byte follows. reg = 0 is `rax`. rm = 4 says that a SIB follows. 87 is 10 000 111: scale 4, index `rax`, base `rdi`. 08 is the distance. So `mov rax, [rdi + 4*rax + 8]`, 5 bytes. RISC-V needs three instructions for it, with 6 to 12 bytes, or two with the extension Zba: `sh2add` and `ld`.

<figure>
<img src="../figures/fig13-3.svg" width="440" alt="The five bytes 48 8b 44 87 08 of an x86 instruction. Arrows show that the operation tells of a ModRM byte, ModRM of a SIB byte and of a distance.">
<figcaption><b>Figure 13.3</b> The length is only known when several bytes have been read, one after the other.</figcaption>
</figure>

### Where does the next one begin?

The instruction does not say how long it is. One must read the operation to know whether there is a ModRM, the ModRM to know whether there is a SIB, and both to know the length of the distance. Only then is it clear where the *next* instruction begins.

That is a chain, and processors want to decode six or eight instructions *per cycle*. With RISC-V, this is easy. All instructions start at multiples of 2 or 4 bytes, and two bits tell the length. For x86, there are three tricks, and large processors use all of them:

- **Try everything.** Calculate a length at *every* byte at the same time, as if an instruction began there. Then follow the chain and throw away the wrong ones. Figure 13.4 shows this for eight bytes.
- **Remember.** Store the borders as additional bits in the instruction cache.
- **Do not decode again.** A small cache holds the finished micro-operations. In a loop, the decoder can rest.

<figure>
<img src="../figures/fig13-4.svg" width="680" alt="Eight bytes: 48 8b 44 87 08 48 89 e5. If an instruction began at each of them, the lengths would be 5, 4, 3, 2, 3, 3, 2, 2. The first one leads from byte 0 to byte 5, the sixth from byte 5 to byte 8. These two are real, the other six are thrown away.">
<figcaption><b>Figure 13.4</b> The first trick. The hardware calculates a length at every byte. Following the chain from byte 0 shows which starts are real.</figcaption>
</figure>

This costs area and energy. How much? In a study from 2016 (Mikael Hirki and others), the decoders of an Intel Haswell took 3% to 10% of the power of the processor package. These were small test loops, made too large for the micro-operation cache on purpose. The authors expect less in real programs. So this is not the reason why x86 would be hopeless. But it is a fee that others do not pay. Apple's M1 of 2020 decodes eight Arm instructions per cycle without such tricks.

A variable length has another consequence. The same bytes can be read in two ways. `48 89 e5` is `mov rbp, rsp`. If one jumps into its second byte, `89 e5` is `mov ebp, esp`, also valid. Attackers use such unintended instructions (Section 9.8).

### The extreme: VAX

The VAX of 1977 went further. Each operand had its own byte or bytes that said where it was: a register, an address, an address of an address, a constant, with an increment or without. Every operation could be combined with all of them. This is **orthogonality**, and it is lovely for a programmer in assembly. An addition with three operands could have up to 19 bytes and touch memory six times. For a pipeline, it was a nightmare: the second operand is only found when the first has been decoded, and in the middle, page faults can occur. This is the machine against which the RISC people argued.

### Check yourself

1. How long is `c7 47 10 05 00 00 00`? (c7: ModRM and a constant with 4 bytes.) What does it do, if `/0` means "store the constant"?
2. An x86 decoder calculates the length at 16 byte positions at the same time. On average, an instruction has 4 bytes. What part of the work is wasted?

<details><summary>Answers</summary>

1. c7, 47 = 01 000 111: distance of 1 byte, base `rdi`. 10 is the distance, then 4 bytes. 7 bytes: it stores the number 5 at `rdi` + 16.
2. 4 of 16 are real starts: 75% is wasted. This is the price for doing it at the same time.

</details>

## 13.4 CRC: a checksum by division

### The idea

A cable, a disk, or a radio link sometimes flips bits. The sender therefore adds a few check bits, and the receiver calculates them again. A sum of all bytes is a weak check: it does not see two exchanged bytes, or +1 here and -1 there. The remainder of a *division* is much better, because every bit of the message influences many bits of it.

For this, one uses a strange but practical arithmetic: numbers in binary, but *without carries*. Then addition and subtraction are both XOR.

```text
1101 + 0111 = 1010      (XOR)

1011 * 11:     1011
              1011
              -----
              11101
```

The two lines are added with XOR.
It has a mathematical name: polynomials with coefficients 0 and 1. The bits 1011 mean $x^3 + x + 1$. The name does not matter much. What matters is that it obeys the usual laws of multiplication and division, and that a circuit for it needs no carry chain.

### By hand

The **generator** is 1011, the message 1101. The generator has 4 bits, so the remainder has 3. Append three zeros to the message, and divide:

```text
1101000
1011          the top bit is 1: subtract
-------
0110000
 1011
-------
0011100
  1011
-------
0001010
   1011
-------
0000001       remainder 001
```

Send 1101 **001**. The receiver divides all seven bits by 1011. The remainder is 0 if nothing has happened. This is the **cyclic redundancy check**, CRC.

### What it finds for sure

An error flips some bits. So the receiver gets message + *E*, where *E* has a 1 at each flipped place. The message itself gives remainder 0. *So the error is missed exactly if E can be divided by the generator without remainder.* From this follow guarantees. (We assume a generator whose last bit is 1. All practical ones are like this. Otherwise the last check bit would always be 0.)

- **One wrong bit:** *E* is a single 1 with zeros. A generator with at least two ones never divides it. Always found.
- **A burst:** all errors lie within *r* neighboring bits, where *r* is the length of the CRC. Then *E* is, apart from zeros at the end, smaller than the generator. The zeros do not help, since the generator ends in 1. Always found. This is important, since a scratch or a disturbance hits neighbors.
- **Two wrong bits** at a distance *d*: then *E* is $x^d + 1$, apart from zeros at the end. It is missed only if the powers of *x*, taken as remainders, have come back to 1 after *d* steps. With *r* bits, there are at most $2^r - 1$ remainders other than 0, so the first return comes after $2^r - 1$ steps at the latest. For 1011, it is 7: a message with its CRC may have 7 bits. (Figure 13.5) For CRC-32 it is $2^{32} - 1$.
- **An odd number of wrong bits:** always found if the generator is a multiple of $x + 1$. Every multiple of such a generator has an even number of ones. (The one of Ethernet is not.)
- **All others:** if all errors are equally likely, one in $2^r$ is missed.

<figure>
<img src="../figures/fig13-5.svg" width="680" alt="A ring of seven remainders. x to the power 0 is 001. x to the power 1 is 010. x to the power 2 is 100. x to the power 3 is 011. x to the power 4 is 110. x to the power 5 is 111. x to the power 6 is 101. The next step leads back to 001. Two wrong bits at distance 3 leave 010 and are found. At distance 7, they leave 000 and are missed.">
<figcaption><b>Figure 13.5</b> The powers of <i>x</i>, divided by 1011. Each step shifts to the left and subtracts the generator if a fourth bit appears. After seven steps, the remainder is 1 again.</figcaption>
</figure>

How many arbitrary wrong bits are found for certain is expressed by the **Hamming distance**, HD: with HD = 4, up to three. It falls with the length of the message. The CRC-32 of Ethernet has HD = 5 for up to 2,974 bits, and HD = 4 up to 91,607 bits (Philip Koopman, 2002). The polynomial of Castagnoli from 1993, CRC-32C, keeps HD = 6 up to 5,243 bits, at the same cost. But for a block of 4 KiB, both have HD = 4. There, CRC-32C has two other advantages. It finds every odd number of wrong bits. And x86 has had an instruction for it since 2008, and none for the CRC of Ethernet. (Arm has both.) iSCSI, Btrfs, and ext4 use it, and Btrfs names the support by processors as a reason.

A CRC does *not* protect against intention. Whoever changes the message can calculate a new CRC, without any secret. For that, one needs a cryptographic function with a key.

### Three programs

**Bit by bit.** Practical CRCs send the lowest bit of each byte first. So everything is mirrored: one shifts to the right, and the generator of Ethernet is written `EDB88320`.

```c
uint32_t c = ~0u;
while (n--) {
    c ^= *p++;
    for (int k = 0; k < 8; k++) c = c >> 1 ^ (0xEDB88320 & -(c & 1));
}
return ~c;
```

`c` is the remainder so far. If its lowest bit is 1, the generator is subtracted, as on paper. `-(c & 1)` is all ones or 0, so no branch is needed. The message is added to the *front* of `c`, not behind it. Therefore the 32 zeros at the end need no steps of their own.

Two details belong to the standard. `c` begins with all ones, because with 0, additional zero bytes at the front of a message would change nothing. At the end, all bits are inverted, so that additional zero bytes at the end are noticed, too.

**With a table.** The eight steps depend only on the lowest 8 bits of `c`. So calculate them once for all 256 values: `c = c >> 8 ^ table[(c ^ byte) & 255]`. With eight tables, one can do eight bytes at once.

**With a multiplication without carries.** Think of the message as a long number with a front part *A* and a rest: *A* · $x^{128}$ + *B*. We only want the remainder. So $x^{128}$ may be replaced by *its* remainder *K*, a constant that is known in advance: *A* · *K* + *B*. The number is shorter, and the remainder is the same.

A small example with the generator 1011 and pieces of 4 bits: the message 1101 1010 is 1101 · $x^4$ + 1010. In advance, 10000 divided by 1011 gives the remainder 110, so *K* = 110. Then 1101 · 110 = 101110, plus 1010 gives 100100. Divide this by 1011: remainder 011. And 11011010 divided by 1011 also gives 011. Here, 8 bits became 6.

In the real program, *A* and *B* have 128 bits, and a remainder has 32. Then *A* · *K* has up to 159 bits, too many to be added to *B*. So *A* is cut into two halves of 64 bits, *H* and *L*. They stand 192 and 128 places in front of the end of *B*, and get two constants: $x^{192}$ mod *P* and $x^{128}$ mod *P*. Each product has at most 95 bits. Now everything fits into 128 bits, and the message is 128 bits shorter after each step. Figure 13.6 shows one step.

<figure>
<img src="../figures/fig13-6.svg" width="680" alt="The message begins with the pieces H and L of 64 bits, followed by B with 128 bits and the rest. H times a constant and L times a constant give two numbers of at most 95 bits. Both are added at the right end of B. The new message begins where B began, so it is 128 bits shorter.">
<figcaption><b>Figure 13.6</b> One step of folding. <i>P</i> is the generator. The front of the message is replaced by two short products that are added to <i>B</i>.</figcaption>
</figure>

This is **folding**, from a paper by Intel (Vinodh Gopal and others, 2009). RISC-V has the instructions `clmul` and `clmulh` for it (extension Zbc), and Arm and x86 have similar ones.

**Table 13.2** CRC-32 of 4,096 bytes from the cache, on an Apple M3 Max with Clang 21

| method | ns per byte |
|---|---|
| bit by bit | 6.3 |
| one table (1 KiB) | 2.2 |
| eight tables (8 KiB) | 0.47 |
| the `crc32` instruction of Arm, 8 bytes each | 0.1 |
| the same, on three pieces at once, then combined | 0.036 |
| folding, 64 bytes per step | 0.03 |

The last three rows contain the most interesting lesson of the chapter. Arm has an instruction made exactly for this job. Used simply, it loses to the general multiplication by a factor of 3. The reason is a chain (Section 16.4): each `crc32` needs the result of the one before. Folding works on four independent pieces of 16 bytes at the same time. If the message for `crc32` is also cut into three pieces and the results are combined (Part 4 of the lab), the two are nearly equal. So the parallel work decides, not the instruction.

And `clmul` can do more than CRC. It is needed for encryption (next section) and for error-correcting codes. *A general building block that can run in parallel is often as good as the finished special part, and it serves other jobs, too.* An early draft of the bit instructions of RISC-V contained `crc32`. The final version has only `clmul`.

### In hardware

In a circuit, a CRC costs almost nothing: 32 flip-flops (each stores one bit, Chapter 19) in a row and an XOR at each 1 of the generator. Per clock, one bit goes in. Figure 13.7 shows it for the generator 1011. The bit that falls out on the left decides whether the generator is subtracted, as on paper.

<figure>
<img src="../figures/fig13-7.svg" width="440" alt="A shift register for the generator 1011: three flip-flops in a row, with XOR gates before the first and before the second. The bit that leaves the third goes back to both gates.">
<figcaption><b>Figure 13.7</b> The division as a circuit. Each box is a flip-flop, each circle an XOR. After the seven bits of 1101000, the boxes hold the remainder 001.</figcaption>
</figure>

Real network cards do 64 or more bits per clock, with larger XOR trees. So the best place for this checksum is often not the processor at all.

### Check yourself

1. Divide 1010000 by 1011. What is sent for the message 1010?
2. A program reads a file in blocks of 1 MB on eight cores. How can it still calculate the CRC-32 of the whole file?
3. Internet packets have, besides the CRC of Ethernet, a simple sum in the TCP header. Why both?

<details><summary>Answers</summary>

1. 1010000 ^ 1011000 = 0001000; 0001000 ^ 0001011 = 0000011. Remainder 011, so 1010 011.
2. Each core calculates the CRC of its block. Two results are combined by "moving" the first one past the second block: multiply it by $x^{8n}$ mod *P*, and XOR. The power needs only about log *n* steps.
3. The CRC protects only one cable. In each router, the packet is in memory without it, and errors happen there too. The sum goes from end to end. It is weak, but in the right place.

</details>

## 13.5 Secrets

### AES in one page

AES is the cipher that protects most of the data on the Internet. It takes 16 bytes, arranged as four columns of four, and a key. First, it adds the first round key to the 16 bytes, with XOR. Then it repeats a **round** ten times (with a key of 128 bits), each time with another round key made from the key:

1. **Replace** each byte by the entry of a fixed table with 256 bytes, the S-box.
2. **Shift** row *r* by *r* places to the left.
3. **Mix** each column: new bytes are sums of old bytes times 1, 2, or 3.
4. **Add** the round key, with XOR.

(The last round has no step 3.) Figure 13.8 follows four bytes through steps 1 to 3. The multiplication in step 3 works on bytes as polynomials, as in the CRC, with the remainder of the division by `11B`. So the product of two bytes is again a byte. For example, 57 · 83 = C1 in hexadecimal.

<figure>
<img src="../figures/fig13-8.svg" width="680" alt="Four squares of 4 by 4 bytes. The colored bytes 19, f4, 8d, 08 stand on the diagonal. Replace: they become d4, bf, 5d, 30. Shift: these four now stand in the first column. Mix: the first column becomes 04, 66, 81, e5.">
<figcaption><b>Figure 13.8</b> Steps 1 to 3 of the first round, with the example from the AES standard. Bytes in hexadecimal.</figcaption>
</figure>

A trick makes it fast. Steps 1 to 3 can be packed into four tables with 256 words. Then one column needs four loads and four XORs. For years, every library did this.

### The table betrays the key

The first round looks up bytes to which the first round key has just been added. With AES-128, this is the key itself. So the index into the table is *plaintext byte XOR key byte*. The table has 1 KiB, and the cache stores it in blocks of 64 bytes. A load from a block that is already in the cache is faster. So the *time* depends on the indexes, and the indexes depend on the key. Figure 13.9 shows it for one byte. In 2005, Daniel Bernstein got the complete key of a server from another computer. (The limits: it was a simple test program that wrote its own cycle counts into each answer, and he needed about 200 million packets.) Others who share the same machine can look at the cache directly, and need far fewer (Section 38.1).

<figure>
<img src="../figures/fig13-9.svg" width="680" alt="The plaintext byte 32, which is known, and the secret key byte 2b give the index 19. The table of 1 KiB lies in 16 cache blocks, and the load brings block 1 into the cache. Whoever sees that block 1 is now fast knows the upper digit of the index, and with the plaintext the upper digit of the key byte, 2.">
<figcaption><b>Figure 13.9</b> What one load tells about the key. An attacker who knows the plaintext and sees which block became fast gets half of the key byte.</figcaption>
</figure>

The program had no error in the usual sense. It calculated exactly what it should. This is a **side channel**, and there are three rules against it, for all values that are secret:

- no *branch* depends on a secret
- no *address* depends on a secret
- no instruction whose *time* depends on its operands gets a secret, such as a division on many processors

This is called **constant-time** programming. If `secret` is 0 or 1, an `if (secret) r ^= x;` becomes `r ^= x & -secret;`. A table is read *completely*, and a mask picks the right entry. That is safe and slow: 256 loads instead of one. On an Apple laptop, a direct lookup takes about 1.4 ns if each index depends on the last result, and a complete reading 30 ns, although the compiler uses vectors for it. AES needs 160 of these per block.

### An instruction as protection

Here, a special instruction pays off in two ways. RISC-V has `aes32esmi` for this (extension Zkne). It takes one byte of a register, replaces it by the S-box, multiplies it by 2, 1, 1, and 3, rotates the four bytes to the right place, and adds them to another register. The S-box is a small circuit of gates. There is no address and no cache. The time is always the same: the specification demands this (Zkt).

| AES-128, one block on RV32 | instructions |
|---|---|
| with tables | 1,087 |
| with `aes32esmi` | 292 |

A factor of 3.7, and safe as a gift. (Counted in the simulator Spike, for the example in Appendix B of the AES standard, without the preparation of the keys.) Arm and x86 have larger instructions. The `aesenc` of x86 does a whole round with registers of 128 bits. Arm splits it into two instructions. A modern core encrypts several GB per second with it.

Why did RISC-V choose the small form for 32-bit cores? It needs only the two read ports and one write port that exist anyway, and *one* S-box instead of 16. It is made for a small controller in a door lock. For large cores, there are vector instructions for whole blocks.

### Encryption alone is not enough

Someone who cannot read a message can still change it. So one adds a check value that needs the key. The usual combination is AES-GCM. Its second part, GHASH, treats the data as a polynomial with coefficients of 128 bits and multiplies by a secret number for each block. This multiplication is without carries. For it, `clmul` is needed again. Without the instruction, one would use tables, with the same leak as above.

### Check yourself

1. `if (memcmp(password, input, 16) == 0)`: which of the three rules is violated?
2. A compiler sees `r ^= x & -secret;` and replaces it by a branch. Is it allowed to do that? What can one do?

<details><summary>Answers</summary>

1. The first: `memcmp` usually stops at the first difference. The time tells how many bytes were right.
2. Yes. Time is not part of what the C standard protects. One checks the machine code, writes the critical part in assembly, or hides the value from the optimizer, for example with an empty `asm` statement.

</details>

## 13.6 When is an instruction worth it?

### The sum

Suppose that a job takes the part *p* of the running time, and an instruction makes it *s* times as fast. Amdahl's law (Section 1.6) gives the gain. With *p* = 1% and *s* = 10, the program gets 0.9% faster. If the new unit makes the clock 1% slower, for all programs, it is a loss.

So a proposal needs answers to these questions:

1. **How much time does the job take today,** in which programs, with the best software? (With a table or eight tables?)
2. **Is there a more general building block?** `clmul` instead of `crc32`.
3. **Does it fit into the machine?** Two inputs and one output, no state that the operating system must save, a fixed time.
4. **Will compilers use it,** or only five libraries? Both are fine. Then it must be worth it for these five.
5. **Will the need still exist in twenty years?** x86 carried instructions for decimal digits for 25 years, from the time of pocket calculators, until the 64-bit mode dropped most of them.
6. **What must a machine do that lacks it?** A trap and an emulation may leak the secret again.

### Extensions and profiles

RISC-V answers with small extensions: Zbb, Zbc, Zkne, and many more. Each chip takes what it needs. The danger is obvious: 40 extensions, 2^40 possible chips, and no common program. So there are **profiles**. RVA23 (2024) lists what a processor for large operating systems must have, including vectors. Zbc is only optional in it. A program for RVA23 runs on all of them. For the rest, it must ask at run time and choose a version of the function. All libraries for CRC and AES do this on every architecture.

### Check yourself

1. A server spends 4% of its time on CRC-32C with one table. A colleague proposes a new chip instruction. What do you try first?
2. Someone proposes "load two words and add them" as one instruction. Use questions 3 and 6.

<details><summary>Answers</summary>

1. First look whether the instruction exists already: x86 and Arm have one for CRC-32C. Otherwise better software: eight tables or folding with an existing carry-less multiplication reduce the 4% to well below 1%, today and on the machines that exist.
2. It needs two addresses and two memory accesses, and can cause two page faults. It fits only into machines with two load units and gives nothing that they could not do with separate instructions. Without it: three simple instructions. There is no reason for it.

</details>

## Summary

- Stack, accumulator, and memory-memory machines need fewer bytes or instructions. Registers win because values are used more than once.
- Delay slots, windows, and conditions everywhere helped one generation of machines and burdened all later ones.
- The length of an x86 instruction is only known after several bytes. Wide decoders try all positions, remember borders, or store decoded instructions.
- A CRC is the remainder of a division without carries. It finds all bursts up to its length. It gives no protection against intention.
- Folding with a carry-less multiplication is at least as fast as the special CRC instruction, because it runs in parallel.
- A table lookup with a secret index leaks through the cache. Instructions for AES are faster, and above all safe.
- A new instruction must be compared with the best software, and with a more general instruction.

This chapter leaves out segments and the old modes of x86, the IBM System/360 and its decimal numbers, processors for signals (DSP), the instructions for SHA-2, random numbers in hardware, and the preparation of AES keys. It also leaves out the constant remainder that a receiver can test for, the calculation of the Internet checksum, `clmulr`, the AES instructions for 64-bit cores, AES by bit slicing, the ciphers SM3 and SM4, and the PIC16 as a real accumulator machine.

## Lab 13. Other machines, checksums, and secrets

The files are in [lab-13.zip](https://leorium.com/arch/downloads/lab-13.zip). Start with `other.h`. `sh run.sh` runs 23 tests.

1. **Predictions.** Answer the six questions in `predict.h` on paper.
2. **Two unusual machines.** Write a stack machine and the machine with one instruction in `machines.c`. Then write a program for each: a factorial and an addition.
3. **The length of x86 instructions.** Write `x86_length` and `boundaries` in `length.c`. The last test uses the output of a real compiler.
4. **CRC-32.** Write it bit by bit, with a table, and combined from two pieces, in `crc.c`.
5. **Secrets.** Write the multiplication without carries, the field of AES, a safe lookup, the RISC-V instruction, and one round, in `secret.c`. No branch and no address may depend on data. *The tests cannot see this. Check it yourself.*

<details><summary>Hints</summary>

- Stack machine: make two small tables, how many values each operation needs, and by how much the stack grows.
- An addition with one subtraction: *b* - (0 - *a*). The help word must be 0 again at the end.
- `x86_length`: collect three facts first: is there a ModRM, how large is the constant, and is W set? Then read on.
- `crc_combine`: multiply two polynomials bit by bit, with the same step as in the CRC. In the mirrored form, 1 is `80000000`.
- `lookup`: for *d* = *i* XOR *index*, what is the upper part of *d* - 1 if *d* is 0?

</details>

## Quiz 13

Allow 70 minutes, on paper, without a computer. Questions 9 to 12 are of the kind that a graduate course asks.

1. Write `x = (a + b) * c - d` for a stack machine and for an accumulator machine. How many accesses to data memory does each need?
2. What does this program do on the machine with one instruction? Words 0 to 5: `7 7 3 6 7 -1`. Word 6 is 5, and word 7 is 9.
3. A delay slot can be filled usefully in 60% of the branches, otherwise with a `nop`. 20% of the instructions are branches. How many `nop`s are there per 100 useful instructions?
4. How long are these x86 instructions? (89, 8b, 8d, and c7 have a ModRM. c7 also has a constant of 4 bytes.) (a) `48 89 e5` (b) `8b 45 fc` (c) `48 8d 04 b7` (d) `66 c7 07 e8 03`
5. Calculate the CRC of 1001 with the generator 1011. Then flip the first bit of what is sent, and show that the receiver notices it.
6. A CRC-16 protects a block of 512 bytes. Which of these errors are found for certain: one bit; 12 neighboring bits destroyed; 20 neighboring bits destroyed; two blocks exchanged?
7. Multiply 02 and 87 in the field of AES (hexadecimal, remainder with 11B).
8. Rewrite without a branch and without a secret address: `if (secret_bit) y = a; else y = b;`
9. **Decode in parallel.** A decoder is to find eight x86 instructions per cycle. (a) Why is it not enough to have eight decoders side by side, as in RISC-V? (b) A design calculates lengths at 32 positions and then follows the chain. Each step of the chain is a selection from 32. Why is this step the slow one, and how can one shorten it? (c) A micro-operation cache delivers 80% of the instructions. The slow path gives 4 per cycle, the fast one 8. What is the average? (d) RISC-V with the C extension has instructions with 2 and 4 bytes. How much of the problem does it have?
10. **A leak through an instruction.** A processor has a multiplication that takes 1 cycle if one operand is 0 and 4 cycles otherwise. (a) Show how a library for RSA, which multiplies long numbers with secret parts, can betray something. (b) The manufacturer proposes a mode bit "always 4 cycles". Who must set it, and when? (c) Compare this with a list of instructions that have a fixed time, as in RISC-V's Zkt. (d) Is a program that keeps all three rules safe on a processor with speculation?
11. **CRC for a file system.** A file system stores a CRC-32C for each block of 4 KiB. (a) Why is it stored with the *pointer* to the block and not in the block itself? (b) A core reads 6 GB/s from an SSD. What part of a core at 3 GHz do one table (2.2 ns per byte), eight tables (0.47), and folding (0.03) need? (c) Someone wants SHA-256 instead of the CRC, at 0.4 ns per byte with special instructions. What is gained, what is lost? (d) With 32 bits, one of $2^{32}$ damaged blocks is not noticed. A company reads $10^{12}$ blocks per day, of which one in $10^9$ is damaged. How long does it take on average until one is missed?
12. **A proposal.** A company that sells processors for phones wants to add an instruction that counts the letters in a word up to a zero byte (8 bytes at once). `strlen` takes 0.8% of the time in its profiles. (a) What is the largest possible gain? (b) Which general instruction does RISC-V have for this (Section 11.6), and what does the loop look like? (c) Give two arguments against and one for the special instruction. (d) The same company finds that AES takes 0.5%. It accepts the AES instructions. Is this a contradiction?

<details><summary>Answers</summary>

1. Stack: push a; push b; add; push c; mul; push d; sub; pop x: 5 accesses. Accumulator: load a; add b; mul c; sub d; store x: 5 as well. (No intermediate result has to be stored here.)
2. Word 7 minus itself: 0, so go on at 3. Word 7 -= word 6: -5, not positive: stop. So word 7 = -word 6. (If word 6 were negative, the program would run on into its data.)
3. 20 branches per 100 instructions of the final program? Per 100 *useful* instructions there are 20 branches, and 40% of them need a `nop`: 8.
4. (a) 3. (b) 3: 45 = 01 000 101, a distance of 1 byte. (c) 4: 04 has rm = 4, SIB b7, whose base is 7, no distance. (d) 5: with 66, the constant has 2 bytes.
5. 1001000: ^ 1011000 = 0010000; ^ 0010110 = 0000110. Remainder 110, sent 1001110. With the first bit flipped, 0001110: ^ 0001011 = 0000101. Not 0: noticed.
6. The first and the second for certain. The third with a probability of 1 - 2^-16. The last not at all, since both blocks are right in themselves. (If the number of the block is part of the check, it is found.)
7. 87 shifted: 10E. The bit 8 is set: ^ 11B = 15.
8. `m = -secret_bit; y = (a & m) | (b & ~m);` with unsigned types.
9. (a) The second decoder does not know where to start. (b) Each step depends on the one before: eight selections in a row. Shorten it: store the borders in the instruction cache; or calculate for each position the position after *two* instructions, then after four (doubling). (c) Time per instruction: 0.8 / 8 + 0.2 / 4 = 0.15, so 6.7 per cycle (not 7.2). (d) A mild form: starts only at multiples of 2, and two bits tell the length. One can calculate for each half-word whether it is a start, with a short chain.
10. (a) If a part of the secret number is 0, the multiplication is faster. From the total time, one learns how many parts are 0, and with chosen inputs, where. (b) The library, before it begins, and the operating system must keep it for each process. If it is forgotten, nobody notices. (c) A list is a promise in the contract: valid without a mode, for all chips with the extension, and a compiler can check it. (d) No. A processor can speculatively execute code that the program would never reach, and access an address with a secret there (Chapter 38).
11. (a) If the disk writes the block to the wrong place, or not at all, the old block with its old CRC is still consistent in itself. The pointer expects another value. (b) 6 bytes per ns: 13.2 cores; 2.8 cores; 0.18 of a core. (c) Gained: protection against intention, if the top value is kept safe, and one can recognize equal blocks. Lost: 2.4 cores instead of 0.18, and more space. (d) $10^3$ damaged blocks per day; $2^{32} / 10^3$ = 4.3 million days, nearly 12,000 years.
12. (a) 0.8%. (b) `orc.b`: every byte that is not 0 becomes FF. Load 8 bytes, `orc.b`, compare with all ones, and continue. At the end, invert and count zeros. (c) Against: the gain over `orc.b` is only a part of the 0.8%; vector instructions do it with more bytes. For: short code for a very frequent function. (d) No. For AES, the reason is security: the safe version without the instruction would be many times slower than the unsafe one, so the 0.5% would be more. And it saves energy.

</details>

If you missed question 1 or 2, go back to Section 13.1; 3: 13.2; 4 or 9: 13.3; 5, 6, or 11: 13.4; 7, 8, or 10: 13.5; 12: 13.6.

## Key terms

| Term | 中文 | Meaning |
|---|---|---|
| stack machine | 堆疊機器 | operations take their operands from the top of a stack |
| accumulator | 累加器 | the one register that every operation uses |
| delay slot | 延遲槽 | the instruction after a branch, which is always executed |
| register window | 暫存器視窗 | a call moves the view on a large register file |
| predication | 述詞執行 | an instruction takes effect only if a condition holds |
| orthogonality | 正交性 | every operation can be combined with every way of addressing |
| cyclic redundancy check, CRC | 循環冗餘校驗 | the remainder of a division without carries |
| generator | 生成多項式 | the divisor of a CRC |
| burst error | 突發錯誤 | errors in neighboring bits |
| Hamming distance | 漢明距離 | the smallest number of flipped bits that turns one valid message into another |
| carry-less multiplication | 無進位乘法 | multiplication whose lines are added with XOR |
| folding | 摺疊 | replacing the front of a message by a shorter part with the same remainder |
| side channel | 側通道 | a secret leaks through time, power, or other effects |
| constant-time | 固定時間 | branches, addresses, and times do not depend on secrets |
| profile | 規格組合 | a fixed list of extensions that a processor must have |

## References

1. John L. Hennessy and David A. Patterson, *Computer Architecture: A Quantitative Approach*, 6th ed., Morgan Kaufmann, 2019. Appendix K, "Survey of Instruction Set Architectures" (online), pp. K-2–K-75. Other instruction sets.
2. National Institute of Standards and Technology, *Advanced Encryption Standard (AES)*, FIPS 197, 2001, updated May 9, 2023. Appendix B, "Cipher Example". [doi:10.6028/NIST.FIPS.197-upd1](https://doi.org/10.6028/NIST.FIPS.197-upd1).
3. RISC-V International, *The RISC-V Instruction Set Manual, Volume I: Unprivileged Architecture*, version 20260120, 2026. Chapter 30, "Bit Manipulation Extensions" (Zb), from p. 221; Chapter 32, "Cryptography Extensions: Scalar & Entropy Source Instructions" (Zk), from p. 382.
4. Daniel J. Bernstein, ["Cache-Timing Attacks on AES"](https://cr.yp.to/antiforgery/cachetiming-20050414.pdf), 2005. Sections 1 to 6 show the whole path from a time to a key. Worth reading in full up to there.
5. Philip Koopman, "32-Bit Cyclic Redundancy Codes for Internet Applications", *DSN 2002*, pp. 459–468. [doi:10.1109/dsn.2002.1028931](https://doi.org/10.1109/dsn.2002.1028931). Worth reading in full, for the question of how one compares generators.
6. G. Castagnoli, S. Bräuer, and M. Herrmann, "Optimization of Cyclic Redundancy-Check Codes with 24 and 32 Parity Bits", *IEEE Transactions on Communications* 41(6), 1993, pp. 883–892. [doi:10.1109/26.231911](https://doi.org/10.1109/26.231911). CRC polynomials.
7. Vinodh Gopal and others, *Fast CRC Computation for Generic Polynomials Using PCLMULQDQ Instruction*, Intel white paper, December 2009. Folding.
8. Mikael Hirki, Zhonghong Ou, Kashif Nizam Khan, Jukka K. Nurminen, and Tapio Niemi, ["Empirical Study of the Power Consumption of the x86-64 Instruction Decoder"](https://www.usenix.org/conference/cooldc16/workshop-program/presentation/hirki), *USENIX CoolDC 2016*. The numbers on the power of the decoders.
