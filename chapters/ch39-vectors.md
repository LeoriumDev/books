# Chapter 39. Vectors

A program adds two arrays of a million numbers. In Chapter 36, we built a machine that finds independent instructions by comparing names, billions of times per second, in a window of hundreds. But here, nothing has to be *found*. The programmer knew from the beginning that the million additions do not depend on each other. It was the instruction set that had no words to say so.

A vector instruction has these words. It says: do this to all of them. The hardware then needs no search, and one instruction is enough for 8, 64, or 1,000 elements.

By the end of this chapter, you can:

- write loops with the vector extension of RISC-V that run on machines with registers of any size;
- replace an `if` in a loop by a mask, and say what that costs;
- choose between loads of neighbors, with a stride, and with an index;
- calculate the time of a vector loop from start-up, chaining, and lanes;
- say which loops can be turned into vectors, and why a compiler gives up on others;
- compare instruction sets with vectors of fixed and of open length.

You need Chapters 5, 9, 16, 27, 28, 31, and 36.

## 39.1 One instruction, many elements

### Three kinds of parallel work

Programs contain parallel work of three kinds:

- **Instruction-level**: neighboring instructions that do not depend on each other. Chapter 36 finds them while the program runs.
- **Data-level**: the same operation on many elements. This is our topic, and also that of Chapter 40.
- **Thread-level**: separate instruction streams. They follow from Chapter 41 on.

In 1966, Michael Flynn sorted computers by the same idea, and his four abbreviations are still used:

**Table 39.1** Flynn's classes.

| | one stream of data | many streams of data |
|---|---|---|
| **one stream of instructions** | SISD: a simple processor | SIMD: vectors |
| **many streams of instructions** | MISD: hardly ever built | MIMD: several cores |

A real chip is a mixture: several cores (MIMD), and each has vector instructions (SIMD).

### Vector registers

The extension **V** of RISC-V adds 32 registers, `v0` to `v31`. Each has VLEN bits. How many that is, the designer of the chip decides: 128, 256, 1,024, or more, always a power of 2. A register has no fixed type. With VLEN = 256, it holds 8 elements of 32 bits, or 32 of 8 bits.

```text
vadd.vv v3, v1, v2     # v3[i] = v1[i] + v2[i], for all i
vadd.vx v3, v1, a0     # v3[i] = v1[i] + a0
```

The letters after the point name the operands: `vv` is vector and vector, `vx` vector and integer register, `vf` vector and floating-point register, and `vi` vector and a small constant.

<figure>
<img src="../figures/fig39-1.svg" width="680" alt="A register of 256 bits, drawn three times: as 8 elements of 32 bits, 16 elements of 16 bits, or 32 elements of 8 bits. Below, vadd.vv adds v1 and v2 with 8 elements of 32 bits: element 5 of v1, which is 9, and element 5 of v2, which is 60, give element 5 of v3, which is 69. No element meets another place.">
<figcaption><b>Figure 39.1</b> Above: a register with VLEN = 256 has no fixed type. Below: an addition of 8 elements. Each element meets only the one at the same place.</figcaption>
</figure>

### Why this is cheap

In Table 1.7, the addition of two 32-bit numbers needs 0.1 pJ. The whole `add` instruction needs about 70. Almost all of it is spent on fetching, decoding, and reading and writing registers. A vector instruction is fetched and decoded *once*, for all of its elements.

The rest is also simple. Element 5 of one register is only ever added to element 5 of another. So the machine can be built from equal pieces that hardly talk to each other. There are no comparisons between the elements. In a window of an out-of-order core, each instruction is compared with many others (Section 36.3). Here, the promise of the programmer replaces the comparison.

So the vectors are an *agreement*: the program promises that the elements are independent, and the hardware may calculate them in any order, or at the same time.

### Check yourself

1. VLEN = 512. How many elements of 16 bits does one register hold?
2. A loop needs 8 ordinary instructions per element. A vector loop needs 11 instructions for 16 elements. By which factor does the number of instructions fall?
3. Does this mean that the program becomes faster by the same factor?

<details><summary>Answers</summary>

1. 512 / 16 = 32.
2. From 8 to 11 / 16 ≈ 0.69 per element, by a factor of 11.6.
3. No. One vector instruction can take many cycles, and the memory does not become faster. The numbers follow in Section 39.5.

</details>

## 39.2 Strips

### The question to the machine

An array has *n* elements, a register holds only some. So the loop works in **strips**. This is **strip mining**. But how long is a strip, if the program does not know the size of the registers?

It asks. Before each strip, it says how many elements are left, and the machine answers how many it takes now:

```text
vsetvli a5, a3, e32, m1, ta, ma
```

In words: "I still have `a3` elements, each with 32 bits. How many now?" The answer is in `a5`, and also in a special register `vl`, the **vector length**. All following vector instructions work on `vl` elements. Here is the whole addition of two arrays, with pointers in a0, a1, a2 and the number in a3:

```text
loop: vsetvli a5, a3, e32, m1, ta, ma   # how many now?
      vle32.v v1, 0(a1)                 # load vl elements
      vle32.v v2, 0(a2)
      vadd.vv v1, v1, v2
      vse32.v v1, 0(a0)                 # store them
      slli    a4, a5, 2                 # vl elements are 4 * vl bytes
      add     a0, a0, a4
      add     a1, a1, a4
      add     a2, a2, a4
      sub     a3, a3, a5                # fewer are left
      bnez    a3, loop
```

<figure>
<img src="../figures/fig39-2.svg" width="680" alt="A loop over 22 elements on three machines. With registers of 128 bits it needs six strips of 4, 4, 4, 4, 4, and 2 elements. With 256 bits, three strips of 8, 8, and 6. With 1024 bits, one strip of 22.">
<figcaption><b>Figure 39.2</b> The same program with 22 elements of 32 bits on three machines. Colored: a strip that is not full.</figcaption>
</figure>

Two things are remarkable. The end of the array needs no extra code: the last strip is just shorter. And the same machine code runs on every machine. A later chip with larger registers makes it faster, without a new translation. This is called **vector-length agnostic**.

Which answers are allowed? If at most a full register is left, the machine must take everything. If two registers or more are left, it must take a full one. Between these, it may choose, but at least half of the rest. So with 10 elements left and room for 8, both 8 + 2 and 5 + 5 are correct. A program must never *assume* the length. It must read it.

### Groups of registers

The third setting, `m1`, is called **LMUL**. With `m4`, four neighboring registers act as one long register. `v8` then means v8 to v11, and only every fourth name may be used, so 8 names remain. The most elements that one strip can have is

$$\text{VLMAX} = \frac{\text{VLEN}}{\text{SEW}} \times \text{LMUL}$$

SEW is the width of an element. With VLEN = 128, 32-bit elements, and `m4`, that is 16.

What is gained? Fewer instructions for the same work. A loop that needs only a few vectors can use the large groups, and one that needs many takes `m1`. There are also fractions, such as `mf2`, half a register. They are for programs with elements of different width: 8 bits in `mf2` and 32 bits in `m2` are the same *number* of elements. Figure 39.3 shows a group and a fraction.

<figure>
<img src="../figures/fig39-3.svg" width="680" alt="Registers of 128 bits. Left: with m4, the registers v8 to v11 act as one long register with the elements 0 to 15 of 32 bits. Right: 8 elements of 8 bits fill half a register, mf2. 8 elements of 32 bits fill two registers, m2. The number of elements is the same.">
<figcaption><b>Figure 39.3</b> Groups of registers, for VLEN = 128. The numbers are those of the elements.</figcaption>
</figure>

We counted the instructions of a loop over 4,096 elements, with `m4`:

**Table 39.2** Instructions for the addition of two arrays of 4,096 elements (counted in QEMU, code from GCC 15 at `-O1`).

| machine | instructions | per element |
|---|---|---|
| without vectors | 32,782 | 8 |
| VLEN = 128 | 2,824 | 0.69 |
| VLEN = 256 | 1,416 | 0.35 |
| VLEN = 512 | 712 | 0.17 |
| VLEN = 1,024 | 360 | 0.09 |

The four last lines are the same program.

### The elements behind the end

If `vl` is 6 and the register has room for 8, what happens to the last two elements of the result? That is the **tail**, and there are two rules. `tu` (*undisturbed*): they keep their old values. `ta` (*agnostic*): they keep them, *or* become all ones. The program must not care.

Why such a strange rule? Think of Chapter 36. There, a result goes into a new physical register. If the old tail must be kept, it has to be copied over from the old register. So the instruction gets an additional input, and must wait for it. With `ta`, it need not.

Use `ta` as a rule, but know the exception. A sum in strips is kept in a vector register, with one partial sum per element. If the last strip is shorter, then with `ta`, the other partial sums may be lost. This error is mean: it does not show on many machines. In the lab, one of the three simulated machines fills all agnostic elements with ones, so that you see it.

### Vectors in C

You can write vector code in C with **intrinsics**. These are functions that become one instruction each:

```c
#include <riscv_vector.h>
void add_arrays(int32_t *z, const int32_t *x, const int32_t *y, size_t n) {
    for (size_t vl; n > 0; n -= vl, x += vl, y += vl, z += vl) {
        vl = __riscv_vsetvl_e32m1(n);
        vint32m1_t a = __riscv_vle32_v_i32m1(x, vl);
        vint32m1_t b = __riscv_vle32_v_i32m1(y, vl);
        __riscv_vse32_v_i32m1(z, __riscv_vadd_vv_i32m1(a, b, vl), vl);
    }
}
```

The compiler chooses the registers. A type such as `vint32m1_t` has no size that is known at translation, so it cannot be put into a structure or an array.

Three rules for calls: all vector registers are caller-saved (Section 9.4), and so is `vl`. A system call may destroy them as well. And a kernel that switches between programs has to save 32 × VLEN bits, which is 4 KB for VLEN = 1,024. Two bits in `mstatus` help. If they say *off*, the first vector instruction causes a trap, and only then does the kernel prepare the registers. If they say *clean*, nothing has changed since the last save, and the kernel can skip it.

### Check yourself

1. VLEN = 256, elements of 16 bits, `m2`. What is VLMAX? How many strips do 100 elements need, if every strip is as long as possible?
2. A loop adds `VLMAX` to its pointers instead of `vl`. When does the error appear?
3. Why does an out-of-order core prefer `ta`?

<details><summary>Answers</summary>

1. 256 / 16 × 2 = 32. Four strips: 32, 32, 32, 4.
2. In the last strip, this does no harm, since nothing follows. But a machine may also shorten the strip before the last, to 18 + 18 instead of 32 + 4, for example. Then elements are skipped. On a machine that never does this, the error stays hidden.
3. With `tu`, the old value of the target is an additional input. The instruction would have to wait for its producer, although the program does not need the value.

</details>

## 39.3 Conditions and sums

### Masks

A loop with an `if`:

```c
for (int i = 0; i < n; i++) if (x[i] > limit) x[i] = limit;
```

One instruction cannot branch in eight directions. So the comparison produces a vector of bits, a **mask**, one bit for each element. Other instructions can then be told to work only where the bit is 1:

```text
vmsgt.vx v0, v8, a2          # v0[i] = (v8[i] > a2)
vmerge.vxm v8, v8, a2, v0    # v8[i] = v0[i] ? a2 : v8[i]
```

In an instruction, `v0.t` at the end means "under the mask in v0". A masked store does not touch the other elements at all. This is more than a detail: they may belong to another thread, or be in a page that cannot be written.

And in the result *register*, what happens to elements whose mask bit is 0? The last setting of `vsetvli` decides, as for the tail. With `mu`, they keep their old values. With `ma`, they keep them or become all ones. If you need the old values, take `mu` or `vmerge`.

What do masks cost? An `if` with `else` now executes *both* sides, one after the other, with opposite masks. If the sides are long, or one of them is needed only rarely, most of the work is for nothing. On the other hand, no branch can be guessed wrong. For data without a pattern, that was the main cost (Section 35.6).

### Packing

"Copy all positive numbers to the output, without gaps." Where an element goes depends on all elements before it. For this, there is a special instruction. `vcompress` pushes the elements with a 1 in the mask together, to the front of the register:

```text
elements   5  -2   7   0  -1   9   4  -3
mask       1   0   1   0   0   1   1   0
result     5   7   9   4   …
```

`vcpop.m` counts the ones in the mask: 4. So we store 4 elements, and move the output pointer by 4. Databases that store their tables by columns use this step for a `WHERE` in a query. Its counterpart is `vfirst.m`, which gives the number of the first 1, or -1. That is all one needs for a search. Figure 39.4 shows both uses of a mask with the same elements.

<figure>
<img src="../figures/fig39-4.svg" width="680" alt="Left: x is 5, -2, 7, 0, -1, 9, 4, -3. The comparison with the limit 4 gives the mask 1, 0, 1, 0, 0, 1, 0, 0. Where it is 1, vmerge takes 4, so the result is 4, -2, 4, 0, -1, 4, 4, -3. Right: the mask for positive numbers is 1, 0, 1, 0, 0, 1, 1, 0. vcompress pushes 5, 7, 9, and 4 to the front.">
<figcaption><b>Figure 39.4</b> Left: the loop with the limit, for a limit of 4. Right: packing the positive numbers.</figcaption>
</figure>

### Reductions

A sum of all elements is a **reduction**: many become one. `vredsum.vs` does it for one register. In a loop, however, one keeps a vector of partial sums. In each strip, it adds element by element, and the reduction comes only once, at the end. With room for 4 elements and the numbers 1 to 10:

```text
strip 1    1  2  3  4      partial sums   1  2  3  4
strip 2    5  6  7  8                     6  8 10 12
strip 3    9 10  -  -                    15 18 10 12     (tail must be kept!)
reduction                                55
```

The numbers were added in a different order than in the C program. For integers, this makes no difference. But floating-point addition is not associative (Section 5.6). So a compiler must not do this on its own. RISC-V therefore has two instructions. `vfredusum` adds in any order. `vfredosum` adds strictly from left to right, exactly as the loop, and one after the other. The second is right, but hardly faster than ordinary instructions.

Which one is better? Often neither result is "the right one": both are rounded. If you, the programmer, know that the order does not matter, you must say so, with `-fassociative-math`, for example, or by writing the partial sums yourself.

### Check yourself

1. In the packing example, what does `vfirst.m` return for the mask? And for a mask without a 1?
2. An `if` with `else` has two sides of 10 instructions each. 1% of the elements take the first side. How many vector instructions are executed per strip, and what could one do about it?
3. Why does the third strip of the sum need `tu`?

<details><summary>Answers</summary>

1. 0, since element 0 is positive. -1.
2. 20, although nearly all elements need only 10. One can test with `vcpop` or `vfirst` whether the mask is empty, and jump over the first side. With 8 elements per strip, it is empty in 92% of the strips ($0.99^8$), if the rare elements are spread evenly. With 256 per strip, only in 8%.
3. Elements 2 and 3 of the register hold the partial sums 10 and 12. With `ta`, they could be overwritten by ones.

</details>

## 39.4 Memory

### Four kinds of loads

<figure>
<img src="../figures/fig39-5.svg" width="680" alt="Which elements of the memory one instruction loads. Unit stride: neighbors. Stride of 5: every fifth. Indexed: any, in any order. Segments of three: neighbors, distributed over three registers.">
<figcaption><b>Figure 39.5</b> What one instruction loads. For segments, colored elements go to the first register, and the others to the second and third.</figcaption>
</figure>

- **Neighbors** (*unit stride*), `vle32.v`: elements 0, 1, 2, … The common and fast case. One access to the cache brings a whole piece of a line.
- **Stride**, `vlse32.v`: a fixed distance in bytes, for example down a column of a matrix.
- **Indexed**, `vluxei32.v`: the distances come from another vector. This is also called **gather**, and the store **scatter**. It is `table[index[i]]`, needed for sparse matrices and for hash tables.
- **Segments**, `vlseg3e32.v`: structures of three fields, for example red, green, and blue, are distributed over three registers.

Segments use all bytes of their lines. The work is in distributing the fields. But stride and index only look like one access: the cache may see one for every element. A stride of 400 bytes touches a new line for every element. Then one element of 4 bytes is used from each line of 64, and everything from Chapter 28 applies: the best repair is a different order of the loops, or a different layout, not a different instruction. An indexed load usually takes one access per element. It saves instructions and lets the misses overlap, but it is no miracle.

### Traps in the middle

A vector load of 64 elements can cross a page. What if element 20 causes a page fault?

It would be bad to start again from the beginning after the repair. An indexed load can touch 64 different pages. If the kernel must drop one to bring in another, the instruction might never finish. So there is one more register, `vstart`. The hardware writes 20 into it, and the trap is taken. The kernel brings the page and returns to the same instruction. This one begins at element `vstart`, and sets it back to 0 at the end. So a trap can be precise *inside* of an instruction. Programs never need to write this register.

### Loops without a known end

`strlen` looks for the zero at the end of a string. It does not know in advance how far to go. If it loads 64 bytes at a time, it may read beyond the end of the string. That is harmless, unless the next page does not exist. Then a correct program would be stopped.

The load `vle8ff.v` (*fault-only-first*) solves this. If the *first* element causes a fault, it is a real one. If a later one does, there is no trap. Instead, `vl` is shortened to the elements before. The program looks through these. If the zero is not among them, it goes on from there, and now the missing page would be the first element. Figure 39.6 compares this load with a normal one.

<figure>
<img src="../figures/fig39-6.svg" width="680" alt="A vector load of 64 elements. The elements from 20 on lie in a page that is missing. The normal load traps with vstart = 20. The kernel brings the page, and the same instruction goes on with the elements 20 to 63. The load vle8ff does not trap. It sets vl to 20, and the program works with these 20 elements.">
<figcaption><b>Figure 39.6</b> Two loads of 64 elements. Element 20 is the first one in a missing page.</figcaption>
</figure>

Two traps are here for the programmer. After this load, one has to use the *new* `vl`. And the manual lets a machine shorten the load for any other reason, too. Our simulator does it only at a missing page. So a program that ignores the new length passes all tests of the lab, and is still wrong.

Instruction sets without such a load use another trick. A load of 16 bytes from an address that is a multiple of 16 never crosses a page. So the first load starts *before* the string, at the next smaller multiple, and ignores the bytes that do not belong to it.

### Check yourself

1. A matrix has 1,000 rows and 1,000 columns of `float`. Which stride does a load of one column need? How many cache lines do 64 elements touch, and how many would 64 neighbors touch at least?
2. Why can the loop of `strlen` not simply ask first whether the next page exists?
3. A vector load has a fault at element 20. What would go wrong if the kernel's handler itself used vector instructions without precautions?

<details><summary>Answers</summary>

1. 4,000 bytes. 64 lines instead of 4.
2. That would be a system call for each page, and the answer could already be out of date when the load comes. The test and the load must be one step.
3. It would destroy the vector registers, `vl`, and `vstart` of the program. It would have to save all of them. This is why kernels mostly avoid vector instructions in handlers.

</details>

## 39.5 Time

### Start-up, chaining, lanes

How long does a vector instruction take? The classic picture is the Cray-1 of 1976. It had 8 vector registers with 64 elements of 64 bits, and a cycle of 12.5 ns. Each of its units was a pipeline. After some cycles of **start-up**, it delivered one result per cycle.

Take `load`, `multiply`, `add`, each using the result of the one before, with 12, 7, and 6 cycles of start-up. These depths are our own choice, similar to that machine. If each waits until the one before is finished, 64 elements need (12 + 64) + (7 + 64) + (6 + 64) = 217 cycles.

But why wait? Element 0 of the product exists long before element 63. The addition can begin with it at once. This is **chaining**: forwarding (Section 23.3), element by element. Now all three units work at the same time, and only the start-ups add up: 12 + 7 + 6 + 64 = 89 cycles.

<figure>
<img src="../figures/fig39-7.svg" width="680" alt="Time of a load, a multiplication, and an addition of 64 elements. One after the other: 217 cycles. Chained, each starts as soon as the first element arrives: 89 cycles. Chained with four lanes: 41 cycles.">
<figcaption><b>Figure 39.7</b> Three dependent instructions with 64 elements, drawn to scale.</figcaption>
</figure>

The third step: several results per cycle. The registers and units are divided into **lanes**. With four lanes, lane 0 holds the elements 0, 4, 8, …, lane 1 holds 1, 5, 9, …, and so on. Each lane has its own piece of the registers and its own adder and multiplier. Since element *i* only ever meets element *i*, there are no wires between lanes for this work. So twice as many lanes give twice the speed *after the start-up*, for about twice the area. That is a rare bargain. An out-of-order core with twice the width needs much more than twice as many comparisons and paths. Some instructions do need connections between lanes, and are often slower: **slides**, which move all elements by some places (`vslidedown.vi v2, v1, 1` gives v2[i] = v1[i + 1], for loops that use `x[i]` and `x[i + 1]`), `vcompress`, reductions, and the paths to memory. Figure 39.8 shows the difference.

<figure>
<img src="../figures/fig39-8.svg" width="680" alt="Four lanes. Each has its own piece of the registers v1, v2, and v3, and its own adder. Lane 0 holds the elements 0, 4, 8, up to 60; lane 1 holds 1, 5, 9, up to 61; lane 2 holds 2, 6, 10, up to 62; lane 3 holds 3, 7, 11, up to 63. For an addition, there is no wire between the lanes. For vslidedown by 1, each element must go to the lane on its left, and those of lane 0 to lane 3.">
<figcaption><b>Figure 39.8</b> Four lanes with registers of 64 elements. An addition stays inside of the lanes, a slide does not.</figcaption>
</figure>

With four lanes, our three instructions need 25 + 16 = 41 cycles. From 217 to 41, with the same three instructions!

### Chimes

Chaining has a limit. Two instructions that need the same unit cannot run at the same time. Our addition of two arrays has two loads and a store. With one path to memory, it needs three passes:

```text
pass 1    vle32 x
pass 2    vle32 y    vadd        (chained)
pass 3    vse32 z
```

Instructions that can overlap form a **convoy**, and the time of one pass is a **chime**. So one counts the chimes of a loop first. With *m* chimes, *n* elements in one strip, *L* lanes, and a total start-up of *S* cycles:

$$T(n) = S + m \left\lceil \frac{n}{L} \right\rceil$$

For 64 elements and one lane, the addition needs *S* + 192 cycles. A second path to memory would help it more than a second adder.

### Short vectors

Take one chime again, and imagine registers of any length. For very long vectors, the speed approaches *L* elements per cycle. At which length is half of that reached? When both parts are equal: *n* = *S* × *L*. This number is called $n_{1/2}$. For our chain with one lane, it is 25, and with four lanes, 100. But our registers hold only 64! If each strip has the start-up again, four lanes reach at most 64 / 41 = 1.6 elements per cycle, even for a million elements, and never half of their speed. So *the wider a machine is, the longer the vectors must be to make use of it.* This is one reason why processors for general programs stay at 128 to 512 bits.

The vector machines before the Cray-1 took their operands directly from memory, and their start-up was so long that a vector needed about 100 elements to be worth it. Richard Russell, who described the Cray-1 in 1978, gives 2 to 4 elements for his machine. The reasons were registers and short pipelines. And its ordinary instructions were fast as well, which matters because of Amdahl's law:

**Table 39.3** Speedup of a whole program, if a part of the time is spent in vector loops.

| part in vector loops | vectors 8 times as fast | 64 times as fast |
|---|---|---|
| 50% | 1.8 | 2.0 |
| 80% | 3.3 | 4.7 |
| 95% | 5.9 | 15.4 |

At 50%, a vector unit that is eight times larger brings almost nothing more.

### Memory banks

The units want one element per cycle or more from memory. The Cray-1 had no data cache. Its memory had 16 **banks**, and each was busy for 4 cycles after an access. Word *i* is in bank *i* mod 16.

With stride 1, one visits bank 0, 1, 2, … When bank 0 is needed again, 16 cycles have passed. With stride 8, one visits only banks 0, 8, 0, 8, … and must wait. We simulated 64 loads:

**Table 39.4** Cycles until 64 loads have started, with 16 banks, each busy for 4 cycles.

| stride (words) | banks visited | cycles |
|---|---|---|
| 1, 2, 3, 4, 5, 6, 12 | 4 or more | 64 |
| 8 | 2 | 126 |
| 16, 32 | 1 | 253 |

In general, a stride *s* visits 16 / gcd(*s*, 16) banks. (The **gcd** is the greatest common divisor.) If this number is at least the busy time, nobody waits. Powers of 2 are again the bad case, as with the sets of a cache (Section 27.1). And the repair is the same: one more column in the matrix. Caches of large cores and DRAM are divided into banks for the same reason. Figure 39.9 shows three of the strides.

<figure>
<img src="../figures/fig39-9.svg" width="680" alt="16 banks over the first 20 cycles. With stride 1, a load starts in each cycle, always in the next bank, and 64 loads need 64 cycles. With stride 8, only the banks 0 and 8 are used, and 64 loads need 126 cycles. With stride 16, only bank 0 is used. A load starts every 4 cycles, and 64 loads need 253 cycles.">
<figcaption><b>Figure 39.9</b> The first 20 cycles of the 64 loads. With stride 1, bank 0 is free again long before it is needed. The numbers come from our own model of lanes and banks, which has no cache and lets all instructions of a pass be chained.</figcaption>
</figure>

### On the Mac

The cores of our Mac (a MacBook Pro with M3 Max) have fixed vectors of 128 bits (NEON), so four `float` numbers. All times are the best of many runs. We measured `y[i] += a * x[i]` in three versions: a simple loop, a loop whose body is written four times, and one with four vectors per round, so 16 elements.

<figure>
<img src="../figures/fig39-10.svg" width="680" alt="Time per element of y = a x + y on the Mac, for arrays of 16 kilobytes to 512 megabytes, for a simple loop, one with four copies of the body, and one with vectors.">
<figcaption><b>Figure 39.10</b> Time per element of three versions, for growing arrays.</figcaption>
</figure>

In the first cache, the simple loop needs 0.25 ns per element, which is about one round per cycle. The vectors need 0.052, so they are 4.8 times as fast. But compared with the loop of four copies (0.119), it is only a factor of 2.3. Why not four? In both loops, a round has the same instructions: four loads of pairs, four multiplications with addition, two stores of pairs. But a round takes 0.48 ns with ordinary numbers and 0.83 ns with vectors. The vector round moves four times as many bytes. Probably, that is more than the paths to the first cache can carry in the same time. And the ordinary loop is a strong opponent: an out-of-order core calculates about two of its elements per cycle. Vectors have to compete with that, and not with the pipeline of Chapter 23.

Outside of the first cache, the vectors need 0.08 ns. Now the path to the data sets the limit, and the factor falls to 1.7. The arrays are read strictly in order, so the hardware fetches the lines in advance, and even main memory keeps up. This holds for *one* core on a quiet machine. While other programs were using the memory, we measured up to 0.6 ns for the same loop, and there the vectors brought almost nothing.

### Check yourself

1. A machine has two lanes, a start-up of 30 cycles for a chained loop, and room for 64 elements. How long do 64 elements take, and how long 8? How many cycles per element is that?
2. 16 banks, each busy for 8 cycles. Which strides between 1 and 16 are free of waiting?
3. Why can the speed of vectors not be used in a program that walks through a linked list?

<details><summary>Answers</summary>

1. 30 + 32 = 62, so 0.97 per element. 30 + 4 = 34, so 4.25 per element.
2. At least 8 banks must be visited: gcd(*s*, 16) ≤ 2. So all odd strides, and 2, 6, 10, 14.
3. The address of each element is stored in the one before. The loads depend on each other, and the promise "independent" would be false.

</details>

## 39.6 Fixed vectors

### Vectors in ordinary registers

PCs and phones took another way. In the 1990s, their makers noticed that an adder of 64 bits can be cut into eight adders of 8 bits: one only has to stop the carries at the borders. This is **packed SIMD**. An instruction such as `paddd` in x86 means: four additions of 32 bits, in a register of 128 bits. The number is part of the instruction.

This was cheap, and it needed little: few additional registers, and loads that fit into one cache line. It was the right decision for that moment. But then the registers grew:

**Table 39.5** The same loop, translated for three generations of x86.

| option | instruction | elements |
|---|---|---|
| (none), SSE2, 2000 | `paddd xmm` | 4 |
| `-mavx2`, 2013 | `vpaddd ymm` | 8 |
| `-mavx512f`, 2016 | `vpaddd zmm` | 16 |

Together, these generations added hundreds of instructions, mostly for the same operations in new widths. A program that was translated for the first does not get faster on the third. One that was translated for the third stops on the first, with an illegal instruction. So libraries contain several versions of each function, and choose when the program starts, after asking the processor (**dispatch**). And each version needs extra code for the last elements.

The wider vectors had two more surprises for programmers:

- *Speed of the clock.* On some Intel server processors, the wide instructions needed so much power that the core lowered its frequency, for *all* its work. In 2017, Vlad Krasnov of Cloudflare measured a web server in which a tenth of the requests used a cipher with AVX-512. The cipher itself took less than 0.3% of the time. But the whole server became 5.5% slower. Newer processors do this much less. The lesson remains: measure the whole system, not the loop.
- *Two kinds of cores.* In 2021, Intel put large cores with AVX-512 and small ones without it on one chip. A program that moves from one to the other would have stopped. So Intel switched it off in the large ones as well.

### Open length again

RISC-V is not alone. Arm's **SVE** (2016) also leaves the length open, from 128 to 2,048 bits. Instead of `vl`, it uses masks everywhere: an instruction `whilelo` makes a mask that is 1 for all elements that still exist. The computer Fugaku in Japan uses it with 512 bits, and many servers with 128.

Is open length simply better, then? Not everywhere. If a block of data has a natural size, such as the 16 bytes of the AES cipher or a small matrix, a fixed register fits exactly, and shuffles are easy to plan. Code of open length must be tested on machines of several lengths, because each can hide errors of its own. And a promise of the instruction set is not yet a fast chip: whether `m4`, a stride, or a `vcompress` is fast differs from core to core.

For a long time, RISC-V programs could not count on vectors, since V is optional. The profile RVA23 (October 2024), a list of extensions that a system must have, makes them mandatory. Ubuntu requires this profile since version 25.10.

### Text at gigabytes per second

Vectors are not only for numbers. In 2019, Geoff Langdale and Daniel Lemire published a program that reads JSON, the text format of most web services, at gigabytes per second on one core. It is called **simdjson**, and it needs a quarter of the instructions of a well-known fast parser, or fewer.

How can text be parallel? The program works in two stages. In the first, it takes 64 bytes at once and compares them with all special characters. The results are masks of 64 bits: here are quotation marks, there are braces. The rest is calculation with whole masks (Section 11.5), without a branch for each character. Only the second stage looks at the structure, and it jumps from one special character to the next. The idea is worth remembering: *turn decisions into masks, handle these in large pieces, and do the irregular rest afterward.* Figure 39.11 shows it with a short text.

<figure>
<img src="../figures/fig39-11.svg" width="680" alt="The text {&quot;a&quot;:[10,7],&quot;b&quot;:&quot;x&quot;}, one character in each cell. The first mask has a 1 at each quotation mark, the second a 1 at each brace, bracket, colon, and comma. The second stage jumps from one marked character to the next and skips the others.">
<figcaption><b>Figure 39.11</b> The two stages for a text of 20 characters. The program takes 64 at a time.</figcaption>
</figure>

### Check yourself

1. Why does a program with SSE2 not get faster on a processor with AVX-512?
2. A company has servers with AVX2 and with AVX-512. Which three possibilities does it have for a library?
3. In the measurement by Cloudflare, why was the loss of 5.5% much larger than the share of the cipher?

<details><summary>Answers</summary>

1. The number of elements is part of the instruction. `paddd xmm` adds 4 elements, however wide the registers are.
2. Only AVX2 for all; two versions, chosen at the start; or separate programs for each kind of server. The first is simple and wastes speed on some; the second costs test work; the third makes the distribution more difficult.
3. The core lowered its clock for some time, and everything else on it ran slower, too.

</details>

## 39.7 Loops and compilers

### What may be reordered

A vector loop does things in a different order: *all* loads of a strip, then all calculations, then all stores. When is this allowed? When all accesses to the *same* element, at least one of them a store, still happen in the old order.

```c
for (i = 1; i < n; i++) x[i] = x[i] + x[i - 1];     // (a) no
for (i = 4; i < n; i++) x[i] = x[i - 4] + 1;        // (b) up to 4 at a time
for (i = 0; i < n - 1; i++) x[i] = x[i + 1] + 1;    // (c) yes
```

In (a), each round needs the result of the one before. This is a **loop-carried dependence**, with **distance** 1. In (b), the distance is 4. Strips of up to 4 elements are correct. In (c), each round reads an element that is written *later*. A vector loop loads the old values first, and that is exactly what the program wants. Figure 39.12 shows all three. In the words of Section 23.3:

- **RAW**: no element may need a result of its own strip. This is the most common obstacle.
- **WAR**: harmless, if in the vector code, too, the load comes before the store.
- **WAW**: if two rounds store into the same element, the later one must win. The body `x[i] = a[i]; x[i + 1] = b[i];` breaks this. In the C loop, `x[1]` ends up with `a[1]`. If all first stores come before all second ones, it ends up with `b[0]`.

<figure>
<img src="../figures/fig39-12.svg" width="680" alt="The strip that writes the elements 4 to 7 in three loops. (a) x[i] needs x[i-1]: it reads 3 to 6, and 4, 5, and 6 are results of the same strip, so a vector is wrong. (b) x[i] needs x[i-4]: it reads 0 to 3, which are finished. (c) x[i] needs the old x[i+1]: it reads 5 to 8, and all loads come before the stores.">
<figcaption><b>Figure 39.12</b> The strip that writes the elements 4 to 7 in the three loops. Each arrow goes from an element that is read to the one that needs it. In (a), the harmless read of <code>x[i]</code> itself is left out.</figcaption>
</figure>

For indexes such as `x[a * i + b]` and `x[c * j + d]`, there is a quick test. Both can only be the same element if gcd(*a*, *c*) divides *d* - *b*. `x[2 * i]` and `x[2 * i + 1]`: gcd = 2, and the difference is 1. They never meet. If the test says "divides", they *may* meet, perhaps outside of the loop. This is the **GCD test**.

### What a compiler can prove

We gave nine loops to GCC 15 and Clang 23, with `-O3` and vectors:

**Table 39.6** Which loops become vector loops?

| loop | GCC | Clang | reason |
|---|---|---|---|
| `z[i] = x[i] + y[i]`, with `restrict` | yes | yes | |
| the same without `restrict` | yes, with a test | yes, with a test | the arrays may overlap |
| sum of `int` | yes | yes | |
| sum of `float` | in order | in order | not associative |
| `x[i] += x[i - 1]` | no | no | distance 1 |
| `x[i] = x[i - 4] + 1` | yes | yes | distance 4 |
| `if (x[i] > a) x[i] = a` | yes | yes | mask |
| search, with `return` in the loop | yes | no | the end is not known |
| calls a function from another file | no | no | the compiler cannot see inside |

Without `restrict`, the compiler puts in a test at the start: if the arrays overlap, take the slow loop. With `-ffast-math`, the sum of `float` is done in any order. This option allows much more than that, however. Among other things, it lets the compiler assume that there are no NaNs (Section 5.3). Use the smaller option `-fassociative-math` with what it requires, or write the partial sums yourself.

How good is this in real programs? In 2011, Saeed Maleki and colleagues examined three compilers. Of 151 small test loops, they turned 45 to 71% into vectors, but only a few of the loops in real applications. Compilers have improved since then. But the reasons for giving up are the same: they must prove that it is correct, and *you* often know more than you have told them.

### A method

1. Measure first (Section 16.2). Is the time really in this loop?
2. Look at the memory. Is it a loop over neighbors? If not, change the layout first (Section 28.3). The more the memory is the limit, the less vectors bring.
3. Ask the compiler why it gave up: `-fopt-info-vec-missed` in GCC, `-Rpass-missed=loop-vectorize` in Clang.
4. Tell it what you know: `restrict`, functions in the same file, an order that does not matter.
5. Only then write intrinsics, and keep the simple version. It is the reference for the tests, and the fallback for other machines.
6. Test all lengths from 0 to a few registers, addresses that are not aligned, and several VLENs.

### Check yourself

1. `for (i = 0; i < n; i++) x[2 * i] = x[2 * i + 1] + 1;` and `for (i = 1; i < n; i++) x[3 * i] = x[6 * i - 3];`. What does the GCD test say?
2. Why must a loop that calls `unknown(x[i])` not be turned into vectors?
3. Why is loop (c) harmless, although its rounds use the same elements?

<details><summary>Answers</summary>

1. First: gcd(2, 2) = 2, difference 1: never the same element. Second: gcd(3, 6) = 3, and it divides 3: they may meet. They do: round 2 writes `x[6]`; no round reads it, as 6*i* - 3 is odd. But round 3 writes `x[9]`, and round 2 has read it. That is a read before the write, as in (c), so vectors are allowed. The GCD test only says "perhaps".
2. The function could print something, change a global variable, or change `x` itself. The order of the calls would then be visible.
3. Each round reads a value that a *later* round overwrites. A vector load reads all of them before the first store.

</details>

## Summary

- A vector instruction says that many operations are independent. The hardware need not search for this, and it fetches and decodes only once.
- The program tells the machine how many elements are left, and the machine answers with `vl`. So the same code runs with registers of any size.
- Conditions become masks, sums become partial sums with a reduction at the end. For floating point, the changed order changes the result.
- Neighbors are fast. Strides and indexes save instructions, not cache lines.
- Time is start-up plus elements divided by lanes. Chaining overlaps dependent instructions. Wider machines need longer vectors.
- Packed SIMD fixes the number of elements in the instruction, and each new width needs new programs.
- A loop can become a vector loop if all accesses to the same element keep their order. The most common obstacle is an element that needs a result from its own strip. The compiler must prove this. Help it.

This chapter leaves out the smaller subsets for controllers (Zve), rounding and saturation for fixed-point numbers, matrix extensions such as Arm's SME (Chapter 46), and the inside of a real vector unit. An open one to read is Ara from ETH Zürich.

## Lab 39. Loops for every machine

The files are in [lab-39.zip](https://leorium.com/arch/downloads/lab-39.zip). `vec.h` describes all functions, and `lab.c` contains one finished example. `sh run.sh` builds *one* program and runs its 17 tests on three simulated machines, with registers of 128, 256, and 1,024 bits.

1. **Predictions.** Answer the six questions in `predict.h`, before you write anything.
2. **Strips.** Write `add_arrays`, `axpy`, and `sum`. The last strip of `sum` is the difficult part.
3. **Masks.** Write `clip`, `count_byte`, and `keep_positive`.
4. **Memory.** Write `column_sum` with a stride, `lookup` with indexes, and `length`, a `strlen`. The tests put a string at the very end of the memory.
5. **Numbers.** Write `chime_cycles`, the time of a loop in strips with start-up and chimes, and `speedup`.

Then compare the three machines: which of your loops would profit from still longer registers, and which would not?

<details><summary>Hints</summary>

- The names of the intrinsics are long but regular: `__riscv_vadd_vv_i32m4(a, b, vl)`. Most have a short form, `__riscv_vadd(a, b, vl)`. Loads from memory and `vsetvl` need the full name.
- Part 2: `__riscv_vfmacc(y, a, x, vl)` is `y + a * x` with one rounding. For `sum`, take `__riscv_vadd_tu(old, s, v, vl)`, which keeps the tail of `old`. At the end: `__riscv_vredsum(s, zero, vlmax)`, where `zero` comes from `__riscv_vmv_s_x_i32m1(0, 1)`, and `__riscv_vmv_x` gets element 0 out.
- Part 3: `__riscv_vmsgt` compares and gives a mask. A masked store has the mask as its first argument. `__riscv_vcpop` counts, `__riscv_vcompress` packs.
- Part 4: strides and indexes are in *bytes*. `__riscv_vle8ff_v_u8m4(s, &new_vl, vl)` writes the shortened length to `new_vl`.
- If a test fails only on the second machine, you rely on elements that are agnostic. This machine fills them with ones.

</details>

## Quiz 39

Allow 50 minutes, on paper, without a computer. Questions 9 to 12 are of the kind that a graduate course asks.

1. Name the three kinds of parallel work in programs, and one kind of hardware for each.
2. VLEN = 512, elements of 32 bits, `m2`. How many elements does a strip have at most? How many strips do 1,000 elements need?
3. What does `vsetvli` return if 0 elements are left, and what do the following vector instructions do then?
4. Explain `ta` and `tu`. Give one loop that needs `tu`.
5. Name four kinds of vector loads. Which are fast, and why?
6. A loop consists of three chained instructions with a total start-up of 20 cycles. The machine has 4 lanes and room for 64 elements. How many cycles do 200 elements take, if each strip has the start-up again?
7. What does the store `vse32.v v8, (a0), v0.t` do with elements whose mask bit is 0? Why is that important for another thread?
8. Why must a compiler not change the sum of a `float` array into partial sums without permission?
9. A program spends 70% of its time in loops that can use vectors. Machine A has a vector unit with a speedup of 4, B one with 16. B's ordinary instructions are 10% slower, however. Which machine is faster?
10. For the loop of Question 6, calculate $n_{1/2}$ within one strip. A designer wants to double the lanes. The company's most important program works with vectors of about 40 elements. How much faster does the loop get, and what would you look at instead?
11. The loop `for (i = 0; i < n; i++) s = s * a + x[i];` is a recurrence with distance 1. Show how it can still be calculated with vectors, if `s`, `a`, and `x` are unsigned integers. What is the price, and why is it not allowed for `float`?
12. Your team maintains a compression library with versions for SSE2, AVX2, and NEON. Someone suggests a single version of open length for all future machines. Discuss: what gets better, what gets worse, and how would you test it?

<details><summary>Answers</summary>

1. Instruction-level: an out-of-order core. Data-level: a vector unit or GPU. Thread-level: several cores.
2. 512 / 32 × 2 = 32. 1,000 / 32 = 31.25, so 32 strips.
3. It returns 0, and `vl` is 0. The following vector instructions do nothing. So a loop is also right for an empty array, if the number is tested before or the loop ends properly.
4. Both concern the elements of the result behind `vl`. `tu` keeps their old values. `ta` allows the hardware to keep them or fill them with ones. A sum with partial sums needs `tu`, because the last strip may be shorter.
5. Neighbors, stride, indexed, and segments. Neighbors are fast, since one access to the cache brings many elements. With segments, all bytes of the lines are used as well, but they must be distributed. Strides and indexes often need an access per element.
6. Strips of 64, 64, 64, and 8: 3 × (20 + 16) + (20 + 2) = 130 cycles.
7. It does not write them at all. If it loaded the old value and stored it again, it could overwrite a value that another thread had stored in between.
8. Floating-point addition is not associative, because each step is rounded. Another order can give another result, and C fixes the order.
9. Take the old time as 1. A: 0.3 + 0.7 / 4 = 0.475. B: 0.3 × 1.1 + 0.7 / 16 = 0.374. B is faster, by a factor of 1.27. (If the loops of the old program are measured on ordinary instructions of A's speed.) With only 30% in vector loops, A would need 0.775 and B 0.789.
10. *n* = 20 × 4 = 80, so longer than one strip: half of the full speed is never reached within a strip of 64. For 40 elements: 20 + 10 = 30 cycles, with 8 lanes 20 + 5 = 25. Only 1.2 times as fast, for twice the area. A shorter start-up would help more: with 10 instead of 20 cycles, it would be 20 cycles, 1.5 times as fast. One could also change the program so that it works on longer vectors, for example by exchanging loops.
11. Write out four rounds: s₄ = s₀a⁴ + x₀a³ + x₁a² + x₂a + x₃. So keep a vector of four partial sums, and start with (0, 0, 0, s₀). In each strip, multiply it by a⁴ and add the next four elements. At the end, multiply the partial sums by a³, a², a, 1, and add them. Every strip must be full, since each place belongs to a fixed power. So calculate the first *n* mod 4 elements with the ordinary loop. The price: the powers must be calculated in advance (for `vl` elements, up to a to the power of `vl`), and there are more multiplications at the end. It uses the associative and distributive laws. These hold for unsigned integers, modulo 2³², but not for rounded numbers.
12. Better: one source instead of three, new widths without new work, and no extra code for the last elements. Worse: x86 has no instructions of open length, so SSE2 and AVX2 versions remain for as long as these machines exist. Compression uses shuffles inside of blocks of 16 bytes, which must be planned anew for an unknown length. The speed differs from core to core. Test: the same inputs on simulators with several lengths (128 to 2,048), with agnostic elements filled with ones, all lengths and alignments, strings at the end of a page, and each result compared with the simple version. Measure on real machines with real data, before the old versions are deleted.

</details>

If you missed question 1, read Section 39.1 again; for 2, 3, and 4, Section 39.2; for 7, 39.3; for 5, 39.4; for 6, 9, and 10, 39.5; for 12, 39.6; and for 8 and 11, 39.3 and 39.7.

## Key terms

| term | 中文 | meaning |
|---|---|---|
| data-level parallelism | 資料層級平行 | the same operation on many independent elements |
| SIMD | 單指令多資料 | one instruction works on several elements |
| vector register | 向量暫存器 | a register with many elements |
| vector length, `vl` | 向量長度 | the number of elements that the next instructions work on |
| strip mining | 分段處理 | cutting a long loop into pieces that fit into a register |
| mask | 遮罩 | one bit for each element: work here or not |
| tail | 尾端元素 | the elements behind `vl` |
| reduction | 歸約 | many elements become one, such as a sum |
| stride | 步幅 | a fixed distance between the elements in memory |
| gather, scatter | 聚集、分散 | load and store with a vector of indexes |
| chaining | 鏈接 | using elements of a result before the instruction is finished |
| lane | 通道 | a slice of the vector unit with its own registers and units |
| start-up | 啟動時間 | cycles until the first result |
| convoy, chime | 車隊、鐘次 | instructions that can overlap, and the time that they take together |
| memory bank | 記憶體庫 | a part of the memory that can work on its own |
| packed SIMD | 封裝式 SIMD | a fixed number of elements in a register, as in SSE and NEON |
| loop-carried dependence | 迴圈間相依 | a round needs a result of an earlier one |
| vectorization | 向量化 | turning a loop into vector instructions |

## References

1. John L. Hennessy and David A. Patterson, *Computer Architecture: A Quantitative Approach*, 6th ed., Morgan Kaufmann, 2019. Section 4.2, "Vector Architecture", pp. 283–304; Section 4.3, "SIMD Instruction Set Extensions for Multimedia", pp. 304–310.
2. RISC-V International, *The RISC-V Instruction Set Manual, Volume I: Unprivileged Architecture*, version 20260120, 2026. Chapter 31, "'V' standard extension for vector operations", pp. 279–381.
3. Richard M. Russell, "The CRAY-1 Computer System", *Communications of the ACM* 21(1), 1978, pp. 63–72. [doi:10.1145/359327.359336](https://doi.org/10.1145/359327.359336). Worth reading in full. Ten pages, from the chaining to the cooling with Freon. The performance numbers come from the maker.
4. David Patterson and Andrew Waterman, ["SIMD Instructions Considered Harmful"](https://www.sigarch.org/simd-instructions-considered-harmful/), *SIGARCH Computer Architecture Today*, September 2017. Worth reading in full. The strongest argument for open length, by two authors of RISC-V. Its comparison assumes registers of 4,096 bits for RISC-V, so its counts of executed instructions say more about the size than about the idea.
5. Michael J. Flynn, "Very High-Speed Computing Systems", *Proceedings of the IEEE* 54(12), 1966, pp. 1901–1909. [doi:10.1109/proc.1966.5273](https://doi.org/10.1109/proc.1966.5273).
6. Saeed Maleki, Yaoqing Gao, María J. Garzarán, Tommy Wong, and David A. Padua, "An Evaluation of Vectorizing Compilers", *PACT 2011*, pp. 372–382. [doi:10.1109/pact.2011.68](https://doi.org/10.1109/pact.2011.68). The numbers are from its abstract.
7. Nigel Stephens, Stuart Biles, Matthias Boettcher, Jacob Eapen, Mbou Eyole, Giacomo Gabrielli, and others, "The ARM Scalable Vector Extension", *IEEE Micro* 37(2), 2017, pp. 26–39. [doi:10.1109/mm.2017.35](https://doi.org/10.1109/mm.2017.35).
8. Geoff Langdale and Daniel Lemire, "Parsing Gigabytes of JSON per Second", *The VLDB Journal* 28(6), 2019, pp. 941–960. [doi:10.1007/s00778-019-00578-5](https://doi.org/10.1007/s00778-019-00578-5).
9. Vlad Krasnov, ["On the Dangers of Intel's Frequency Scaling"](https://blog.cloudflare.com/on-the-dangers-of-intels-frequency-scaling/), Cloudflare blog, November 2017.
