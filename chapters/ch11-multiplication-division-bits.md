# Chapter 11. Multiplication, division, and bit manipulation

RV32I can add, subtract, and shift, but it cannot multiply. That is a choice. A multiplier is a large circuit, and a tiny controller may not need one. This chapter shows how multiplication and division are built from smaller steps, in software or in hardware. Then it looks at the instructions that do them directly, and at what they cost.

The second half is about bits. There are faster ways than the obvious loops to count ones, find the highest bit, or store a small set in an integer, and questions about them are popular in interviews.

By the end of the chapter you should be able to:

- multiply and divide binary numbers by hand, and write both algorithms;
- choose among `mul`, `mulh`, `mulhu`, `div`, and `rem`;
- say what RISC-V and C do when a division has no correct answer;
- explain why the compiler replaces a division by a constant with a multiplication;
- tell latency from throughput, and choose the right one for a question;
- calculate with numbers that are wider than a register;
- use `x & (x - 1)` and similar expressions, and know which instructions replace them.

You need Chapters 2, 8, and 9.

## 11.1 Multiplication by shifting and adding

On paper, you multiply by one digit at a time, shift each partial result, and add. In binary this is easier than in decimal, because a digit is 0 or 1. Each partial result is either nothing or a shifted copy.

```text
       1101      13
  x    0110       6
  ---------
       0000      digit 0 of 6 is 0
      1101       digit 1 is 1: 13 shifted by 1 = 26
     1101        digit 2 is 1: 13 shifted by 2 = 52
    0000         digit 3 is 0
  ---------
    1001110      78
```

In C:

```c
uint32_t multiply(uint32_t a, uint32_t b) {
    uint32_t product = 0;
    while (b != 0) {
        if (b & 1) product += a;       /* this digit of b is 1: add the shifted a */
        a <<= 1;
        b >>= 1;
    }
    return product;
}
```

**Table 11.1** `multiply(13, 6)`. The loop looks at the lowest digit of `b`, then shifts.

| pass | lowest digit of `b` | `product` | `a` afterward | `b` afterward |
|---|---|---|---|---|
| 1 | 0 | 0 | 26 | 3 |
| 2 | 1 | 26 | 52 | 1 |
| 3 | 1 | 78 | 104 | 0 |

The product of two 32-bit numbers can need 64 bits. This function keeps the lower 32, as C does for `unsigned`. And as with addition, the lower half is the same for signed and unsigned numbers, so one function serves both.

On a processor without a multiplier, GCC calls a library function that works in this way.

### A small multiplier

Hardware can do the same steps, one per clock cycle. The C version moves `a` to the left, so it would need an adder and a register of 64 bits. There is a neater arrangement. Keep `a` still, and move the *product* to the right. And since `b` loses one digit per step while the product gains one, both can share a register.

<figure>
<img src="../figures/fig11-1.svg" width="440" alt="13 times 6 in a register of nine digits, step by step">
<figcaption><b>Figure 11.1</b> 13 × 6 with numbers of 4 bits. The register starts with <code>b</code> in its right half. In each step, if the lowest digit is 1, add <code>a</code> to the left half. Then shift everything right by one. The colored digits still belong to <code>b</code>.</figcaption>
</figure>

After four steps, `b` is gone and the register holds the product, `0100 1110` = 78. The box on the far left is one extra bit for the carry. In step 3, `0110 + 1101` needs five bits, and without the extra bit the result would be wrong.

For 32-bit numbers, this circuit needs one 32-bit adder and 32 cycles. Small controllers are built like this.

### A fast multiplier

To be faster, do not wait. All partial products are known at the start, since each is `a` or nothing. Make all 32 at once and add them in pairs. The 32 numbers become 16, then 8, 4, 2, and 1: five rounds instead of 31.

Even these rounds can be shortened. What makes an addition slow is the carry, which may travel through all digits (Chapter 18). A **carry-save adder** avoids that. It takes *three* numbers and returns two with the same sum, and each digit works alone. For 5, 6, and 7:

```text
          101     5
          110     6
          111     7
sum       100     digit by digit, 1 if the number of ones is odd
carry    1110     1 if at least two are ones, one place to the left
                  4 + 14 = 18
```

After eight such rounds, 32 numbers have become two, and only then does one ordinary adder let a carry run. Real multipliers use this tree. The result is ready after about 3 cycles. Figure 11.2 counts the rounds.

<figure>
<img src="../figures/fig11-2.svg" width="620" alt="How 32 numbers become 2 in eight rounds of carry-save adders. Each round turns three numbers into two: 32, 22, 15, 10, 7, 5, 4, 3, 2.">
<figcaption><b>Figure 11.2</b> From 32 numbers to 2. In each round, all groups of three are added at the same time, and each group leaves two numbers.</figcaption>
</figure>

Most also halve the number of partial products, with a trick that goes back to Andrew Booth (1951). Read `b` two digits at a time, so there are 16 groups instead of 32. A group is worth 0, 1, 2, or 3. The products 0, `a`, and 2`a` are easy, since 2`a` is a shift. But 3`a` needs an addition. So write 3 as 4 - 1: subtract `a` here, and add 1 to the next group, which is worth four times as much. A group of 2 is written as 4 - 2 in the same way. Now each group needs only -2, -1, 0, 1, or 2 times `a`. For example, 7 = `01 11` has the groups 1 and 3. The 3 becomes -1, and the next group becomes 2: 2 × 4 - 1 = 7.

The price is size. We let a tool (Yosys) build an adder and three multipliers from simple gates.

**Table 11.2** Gates in simple designs, and the energy of one operation. The energies are for a chip of about 2010 (45 nm), from a talk by Mark Horowitz, quoted by Hennessy and Patterson. A real design uses larger cells than the simple gates counted here, so take only the ratios seriously.

| circuit | gates | energy |
|---|---|---|
| addition, 32 bits | 163 | 0.1 pJ |
| multiplication, 8 bits | 345 | 0.2 pJ |
| multiplication, 16 bits | 1,512 | |
| multiplication, 32 bits | 6,223 | 3.1 pJ |

<figure>
<img src="../figures/fig11-3.svg" width="600" alt="Four shapes whose area shows the number of partial digits. The adder with 32 bits is a thin strip: 163 gates. The multiplier with 8 bits is a small square: 345 gates. With 16 bits, the square has four times the area: 1,512 gates. With 32 bits, sixteen times: 6,223 gates.">
<figcaption><b>Figure 11.3</b> The areas show how many pairs of digits meet: 8 × 8, 16 × 16, and 32 × 32. Each dashed square is one multiplier of 8 bits. The adder has only one row of 32 digits.</figcaption>
</figure>

Twice the width means four times the gates, because every digit of one number meets every digit of the other (Figure 11.3). This simple fact has shaped an industry. Neural networks tolerate small errors, so after training they can run with 8-bit integers. Where one 32-bit multiplier fits, there is room for 18 of 8 bits, each at a fifteenth of the energy. Google's first TPU, in use since 2015, had 65,536 multipliers of 8 bits. Since then, NVIDIA and others have added ever shorter number formats to their chips (Chapters 5 and 46).

### Multiplication by a constant

When one factor is a constant, the compiler does the thinking in advance. `x * 10` becomes `((x << 2) + x) << 1`, and `x * 7` becomes `(x << 3) - x`.

### Check yourself

1. Multiply 11 × 5 in binary on paper.
2. How many passes does the loop make for `b` = 1000? Why might you exchange the operands first?

<details><summary>Answers</summary>

1. 1011 + 101100 = 110111, which is 55.
2. Ten, because 1000 needs 10 bits. The number of passes depends only on `b`, so the smaller operand should be `b`.

</details>

## 11.2 The multiply instructions

The **M extension** adds eight instructions. Four of them multiply. A result register has 32 bits and the full product 64, so there are separate instructions for the two halves.

**Table 11.3** The multiply instructions of RV32M.

| instruction | gives | operands read as |
|---|---|---|
| `mul` | the lower 32 bits | either |
| `mulh` | the upper 32 bits | both signed |
| `mulhu` | the upper 32 bits | both unsigned |
| `mulhsu` | the upper 32 bits | the first signed, the second unsigned |

The upper half depends on the interpretation. Take both operands `0xFFFFFFFF`. As signed numbers that is (-1) × (-1) = 1, and the upper half is 0. As unsigned numbers the product is `0xFFFFFFFE00000001`, and the upper half is `0xFFFFFFFE`.

In C you ask for the full product by converting *before* the multiplication:

```c
uint64_t wide(uint32_t a, uint32_t b) { return (uint64_t)a * b; }
```

GCC turns that into `mul` and `mulhu`. The version `(uint64_t)(a * b)` is a common mistake: the product has already lost its upper half when it is converted.

The upper half also reveals overflow. An unsigned product fits into 32 bits exactly if `mulhu` gives 0. A signed one fits if `mulh` gives 32 copies of the sign bit of the lower half.

### Signs in the upper half

A processor needs only one multiplier for all four instructions. Suppose that it is unsigned. If `a` is negative, the multiplier reads `a` as $a + 2^{32}$, so the product is too large by $2^{32} b$. That is `b` in the upper half. So take `mulhu` and

- subtract `b` if `a` is negative;
- subtract `a` if `b` is negative.

The lower half needs no correction, which proves the claim of the last section. Check with -3 × 5: the unsigned product of `0xFFFFFFFD` and 5 is `0x4_FFFFFFF1`. The upper half 4, minus 5, is -1: `0xFFFFFFFF_FFFFFFF1` = -15.

### Numbers wider than a register

Cryptography calculates with integers of 256 to 4096 bits. A program keeps them in an array of words, and each word plays the role of one digit. The digit system now has the base $2^{32}$, or $2^{64}$ on RV64, but the method is the one from school.

An addition goes from the lowest word up and carries a 1 to the next. RISC-V has no carry flag, so `sltu` computes the carry. Each word has two additions, `x + y` and then plus the old carry, and each of them can overflow. But never both: if `x + y` overflowed, what remains is at most $2^{32} - 2$, so there is room for one more. You will write this loop in the lab.

A multiplication multiplies each word of one number by each word of the other, with `mul` and `mulhu`, and adds the results at the right places. Two numbers of 256 bits have 4 words each on RV64, so that is 16 products. Two numbers of 2048 bits have 32 words, and need 1024 products. With so many, a better method pays: Karatsuba found in 1960 that two numbers of two digits need only 3 products instead of 4. Libraries use this for long numbers. Figure 11.4 shows the places for two numbers of two words.

<figure>
<img src="../figures/fig11-4.svg" width="620" alt="1234 times 5678 with words of two decimal digits. Four products: 34 times 78 is 2652, at the lowest place. 12 times 78 is 0936 and 34 times 56 is 1904, both one word to the left. 12 times 56 is 0672, two words to the left. The sum is 7006652.">
<figcaption><b>Figure 11.4</b> 1234 × 5678, with words that hold two decimal digits instead of 32 bits. Each product is two words wide, and its place is the sum of the places of its factors.</figcaption>
</figure>

### Pairs of instructions

If you need both halves, or both quotient and remainder, the processor computes them together anyway. The manual recommends an order: `mulh` before `mul`, and `div` before `rem`. Both must name the same operands in the same order, and the first result must not overwrite an operand. A processor may then recognize the pair and do the work only once. Compilers do not always write such a pair. For `wide` above, GCC 15 puts the upper half into a register that is also an operand, so the rule is broken.

### Check yourself

1. `a` and `b` are both `0x80000000`. What do `mul`, `mulh`, and `mulhu` give?

<details><summary>Answer</summary>

1. As signed and as unsigned numbers, the product is $2^{62}$, since both signs cancel. So `mul` gives 0, and both others give `0x40000000`.

</details>

## 11.3 Division

Long division also becomes simpler in binary. Bring down one digit. If the divisor fits into the remainder, subtract it and write 1, otherwise write 0. There is nothing to guess.

**Table 11.4** 13 ÷ 3, that is `1101` ÷ `11`.

| step | bring down | remainder | does 3 fit? | quotient so far | remainder afterward |
|---|---|---|---|---|---|
| 1 | 1 | 1 | no | 0 | 1 |
| 2 | 1 | 3 | yes | 01 | 0 |
| 3 | 0 | 0 | no | 010 | 0 |
| 4 | 1 | 1 | no | 0100 | 1 |

The quotient is `0100` = 4 and the remainder 1.

```c
void divide(uint32_t a, uint32_t b, uint32_t *quotient, uint32_t *remainder) {
    uint32_t q = 0, r = 0;
    for (int i = 31; i >= 0; i--) {
        r = r << 1 | (a >> i & 1);     /* bring down the next bit of a */
        q <<= 1;
        if (r >= b) { r -= b; q |= 1; }
    }
    *quotient = q;
    *remainder = r;
}
```

Can `r` overflow when it is shifted? No. It is never larger than the number formed by the digits of `a` brought down so far, so 32 bits are always enough. But both operands of `r >= b` must be unsigned.

The hardware can share a register here too. The dividend leaves on the left, one digit per step, while the quotient enters on the right. So the same shift register and adder can serve for both operations, and small processors do exactly that. The lab uses this trick.

How does the circuit know whether the divisor fits? It subtracts and looks at the sign. If the result is not negative, it keeps the result and writes 1. If it is negative, it keeps the old remainder and writes 0. Here is 13 ÷ 3 with 4 digits:

```text
            remainder  dividend, then quotient
start         0000       1101
step 1        0001       1010     3 does not fit
step 2        0000       0101     3 - 3 = 0, write 1
step 3        0000       1010     does not fit
step 4        0001       0100     does not fit
```

At the end, the left half is the remainder 1, and the right half is the quotient 4.

Division is slow by nature. Each step depends on the result of the one before, so the steps cannot be done at the same time as in a multiplier. Better dividers find two or more digits per step. They look at the first digits of remainder and divisor and guess the next digits of the quotient with a table. A guess that is slightly too large is corrected in the next step, because a digit may also be negative. This is **SRT division**, named after Sweeney, Robertson, and Tocher. With two digits per step, 32 digits need 16 steps.

There is a second family. It computes 1/`b` with multiplications. Start with a guess *y* from a small table, and repeat $`y \leftarrow y\,(2 - b\,y)`$. Each round doubles the number of correct digits. For *b* = 3 and *y* = 0.3, the rounds give 0.33, then 0.3333, then 0.33333333. This is the **Newton-Raphson** method. It uses the fast multiplier that is already there, but keeps it busy, and the last digit needs an extra check.

The table of an SRT divider made history. In 1994, Thomas Nicely, a mathematician, noticed that Intel's new Pentium processor gave slightly wrong results for some floating-point divisions. A few entries of its table contained 0 instead of 2. The error appeared about once in 9 billion random divisions, and Intel first said that ordinary users would never see it. The public disagreed. Intel exchanged the chips and set aside 475 million dollars. Since then, chip companies *prove* the correctness of their arithmetic circuits with mathematical tools, because no number of tests is enough.

### Signs

C and RISC-V divide the absolute values and then set the signs. The quotient is negative if the signs of the operands differ. It is therefore rounded toward zero. The remainder has the sign of the dividend, so that `(a / b) * b + a % b == a` always holds.

-7 / 2 is -3, and -7 % 2 is -1, not 1. That catches many people who test for odd numbers with `x % 2 == 1`. The test fails for negative ones. `x % 2 != 0` or `x & 1` is right. A shift to the right rounds in another way, as Figure 11.5 shows.

<figure>
<img src="../figures/fig11-5.svg" width="640" alt="A number line from -4 to 4. The exact quotients -3.5 and 3.5 are marked. A division rounds toward zero: to -3 and to 3. A shift to the right rounds down: to -4 and to 3.">
<figcaption><b>Figure 11.5</b> Two ways to round. For positive numbers, division and shift agree. For negative numbers with a remainder, they do not.</figcaption>
</figure>

### Divisions without an answer

Two cases have no correct result: a division by zero, and `INT_MIN / -1`, whose result $2^{31}$ does not fit.

**Table 11.5** The four division instructions of RV32M, and their special cases.

| instruction | gives | `x` divided by 0 | `INT_MIN` divided by -1 |
|---|---|---|---|
| `div` | signed quotient | -1 | `INT_MIN` |
| `divu` | unsigned quotient | `0xFFFFFFFF` | (an ordinary case) |
| `rem` | signed remainder | `x` | 0 |
| `remu` | unsigned remainder | `x` | (an ordinary case) |

RISC-V never stops a program because of a division. The manual gives the reason: it would be the only arithmetic instruction of the standard set that does so. A language that must report the error can add one branch per division, which is almost never taken and therefore cheap. An x86 processor does stop it, and an Arm processor returns 0 for a division by zero. In C both cases are undefined behavior, so the program must check *before* dividing. A check afterward is too late: the compiler may assume that the divisor was not zero and remove it.

The value `0xFFFFFFFF` is not arbitrary. Follow the algorithm with `b` = 0. The divisor "fits" at each step, so each digit of the quotient is 1, and the remainder is `a`. The simplest hardware gives this result by itself.

### Check yourself

1. Divide 100 by 7 in binary on paper.
2. What are `-20 / 8`, `-20 >> 3`, `-20 % 8`, and `-20 & 7`?

<details><summary>Answers</summary>

1. `1100100` ÷ `111` = `1110`, remainder `10`: 14 and 2.
2. -2, -3, -4, and 4. The shift rounds down, and the division toward zero.

</details>

## 11.4 The cost of division

How long does an instruction take? There are two answers, and they can differ by a factor of six.

- **Latency** is the time until the result can be used. It counts if each operation needs the result of the one before.
- **Throughput** says how many operations can be finished per cycle if they are independent.

A multiplier is like a car factory: a car needs a day, but one leaves every minute. While one product is in the last stage, the next is already in the first. A simple divider is like a single craftsman. It repeats the same circuit for each digit, so it can only begin again when it is finished.

**Table 11.6** Cycles per operation. The Mac (M3 Max, a 64-bit Arm machine) was measured with a small program. The SiFive E76, a 32-bit RISC-V core, is a model from the LLVM compiler, simulated with its tool `llvm-mca`.

| | Mac: in a chain | Mac: independent | E76: in a chain | E76: independent |
|---|---|---|---|---|
| multiply | 3.0 | 0.5 | 3 | 1 |
| divide | 7.0 | 2.0 | 34 | 33 |

<figure>
<img src="../figures/fig11-6.svg" width="660" alt="Time on the SiFive E76. Four multiplications in a chain take 12 cycles. Four independent ones start one cycle after the other and take 6. Two divisions in a chain take 68 cycles, and two independent ones 67, because the second one can only start in cycle 33.">
<figcaption><b>Figure 11.6</b> The numbers of the E76 on a time axis. Independent multiplications overlap, so four of them need 6 cycles instead of 12. Divisions hardly overlap.</figcaption>
</figure>

A fast core has several multipliers, so its independent multiplications take *less* than one cycle each. Its divider is remarkable too. Apple spends area on it that a controller does not have.

Figure 11.6 shows the last two columns. The table explains why the same change in a program can bring much or nothing. On the E76, replacing a division is a large gain in every case. On the Mac, we divided the numbers of an array by 10: 2.0 cycles each with a division, and 1.3 without.

Some very small processors have a multiplier but no divider. The extension Zmmul, multiplication only, exists for them.

So compilers avoid divisions. (The compiler output shown here is from GCC 15 at `-O2`.) For powers of two, shifts and masks do the work. If `x` is unsigned, `x / 8` is `x >> 3`, and `x % 8` is `x & 7`. For a signed `x` the rounding needs a correction, 7 added to negative numbers before the shift:

```text
srai a5,a0,31        # -1 if x is negative, otherwise 0
andi a5,a5,7         # 7 or 0
add  a0,a5,a0
srai a0,a0,3
```

Four instructions instead of one: a good reason to declare sizes and counts as unsigned if they are divided.

### Division by a constant

For other constants there is a famous trick. To divide by 10, multiply by 1/10. As an integer, 1/10 is 0, so scale it by a power of two first, and undo the scaling with a shift.

Take small numbers to see it. $2^{11} / 10 = 204.8$, rounded up to 205. Then `x * 205 >> 11` should be `x / 10`. For `x` = 99, 99 × 205 = 20,295, and divided by 2048 that is 9.9. The shift drops the fraction and leaves 9. Correct.

The rounded constant is slightly too large, so the result is slightly too large as well, by an amount that grows with `x`. At `x` = 1029 it goes wrong for the first time: the exact 102.9 becomes 103.0005. A larger power of two never makes the error larger, and often makes it smaller. For all 32-bit numbers, $2^{35} / 10 = 3{,}435{,}973{,}836.8$ is enough, rounded up to `0xCCCCCCCD`. The product has 64 bits. `mulhu` takes the upper 32, which is a shift by 32, and 3 more places remain:

```text
li    a5,0xCCCCCCCD
mulhu a0,a0,a5       # x * constant, shifted right by 32
srli  a0,a0,3        # by 3 more
```

The error is at most $0.2 \times 2^{32} / 2^{35} = 0.025$. The exact value of `x / 10` ends in .9 at most, so the error can never push it to the next integer. (We also checked this constant for all $2^{32}$ values of `x`.)

<figure>
<img src="../figures/fig11-7.svg" width="560" alt="Error of the multiplication for three powers of two, as a function of x">
<figcaption><b>Figure 11.7</b> The error of <code>x * m / 2^k</code> for three choices of <em>k</em>. As long as it stays below 0.1, no <code>x</code> can reach the next integer. For these three, a larger power crosses the limit later or not at all. (Not every step helps: the line for 33 is the same as for 32.)</figcaption>
</figure>

### The general rule

For which constants does this work? Take a divisor *d* and choose $k = 32 + l$. Let *m* be $2^k / d$ rounded up. The rounding error is $e = m d - 2^k$. Then the following holds (Granlund and Montgomery, 1994):

> If $e \le 2^l$, then `x * m >> k` is exactly `x / d` for every 32-bit `x`.

The proof takes three lines. Put $m = (2^k + e)/d$ into the product:

$$\frac{x m}{2^k} = \frac{x}{d} + \frac{x}{2^{32}} \cdot \frac{e}{2^l} \cdot \frac{1}{d}$$

In the second term, the first factor is less than 1 and the second at most 1, so the term is less than $1/d$. The fraction of $x/d$ is at most $(d-1)/d$. Together they stay below 1, so the shift gives the right integer.

For *d* = 7, *l* = 2 fails: $e = 5$, more than 4. And *l* = 3 works, but then $m = 4{,}908{,}534{,}053$, a number of 33 bits. It does not fit into a register. The compiler splits it into $2^{32}$ and the rest $m'$ = `0x24924925`. The product with $2^{32}$ needs no multiplication, but `x + t` could overflow, where `t` is `mulhu(x, m')`. So GCC adds half of the difference instead:

```text
mulhu a5,a0,a5       # t
sub   a0,a0,a5       # x - t
srli  a0,a0,1        # half of it
add   a0,a5,a0       # t + (x - t)/2 = (x + t)/2, never too large
srli  a0,a0,2        # the remaining shift
```

For a signed `x`, the same idea works with `mulh`. The result is rounded down, so the compiler adds 1 if `x` is negative.

When you see a strange large constant and `mulhu` in compiled code, it is usually a division. The compiler can do this only if it knows the divisor. In a loop that divides by the same variable many times, the divisions stay. A program can then do the compiler's work itself: compute *m* once before the loop, and multiply inside. Hash tables, video codecs, and the open-source library libdivide do this. The Linux kernel has a function for it as well, `reciprocal_divide`.

### Time that tells a secret

Many dividers stop early if the quotient is small. So the time of a division depends on its operands. Usually that is welcome. In cryptography it is a leak: whoever can measure the time learns something about the number.

This happened to Kyber, a new method of encryption that was standardized in 2024. Its reference program divided a secret value by the constant 3329. "The compiler turns that into a multiplication," everybody thought. But with the option `-Os`, which optimizes for size, GCC used a real division, since it is shorter. In 2023 and 2024, researchers showed that the key could be recovered from the time (*KyberSlash*). The repair was to write the multiplication by hand.

RISC-V has an extension, Zkt, that names a list of instructions whose time must not depend on the data. Multiplications are on the list. Divisions are not.

### Check yourself

1. How does a compiler compute `x % 10` for an unsigned `x` without a division instruction?
2. Why does a program that tests `n % 2` need no division at all?

<details><summary>Answers</summary>

1. It computes `q = x / 10` with the multiplication above, then `x - q * 10`, and `q * 10` needs only shifts and additions.
2. 2 is a power of two. The lowest bit tells whether the number is odd.

</details>

## 11.5 Bit manipulation

Many tasks come down to a few expressions. Each works on all 32 bits at once.

**Table 11.7** Expressions worth knowing, for an unsigned `x`.

| expression | effect | example with `x` = `0110 1000` |
|---|---|---|
| `x & (x - 1)` | clears the lowest 1 | `0110 0000` |
| `x & -x` | keeps only the lowest 1 | `0000 1000` |
| <code>x &#124; (1u &lt;&lt; i)</code> | sets bit `i` (here 0) | `0110 1001` |
| `x & ~(1u << i)` | clears bit `i` (here 6) | `0010 1000` |
| `x ^ (1u << i)` | inverts bit `i` (here 3) | `0110 0000` |
| `(x + 7) & ~7u` | rounds up to a multiple of 8 | 104 is one already |

Why does the first one work? Subtracting 1 turns the lowest 1 into 0 and all the zeros below it into ones. The bits above do not change. The `&` keeps what both have in common:

```text
x             0110 1000
x - 1         0110 0111
x & (x - 1)   0110 0000
```

A power of two has a single 1. So `x != 0 && (x & (x - 1)) == 0` tests for one.

### Counting bits

The number of ones in a word is its **population count**. The slow way tests all 32 bits. With the expression above, the loop runs only once for each 1:

```c
int popcount(uint32_t x) {
    int n = 0;
    for (; x != 0; x &= x - 1) n++;    /* each pass removes one 1 */
    return n;
}
```

This takes as many steps as there are ones. A third way always takes the same time. It treats the word as many small counters, side by side:

```c
[[gnu::noinline]] static uint32_t parallel(uint32_t x) {
    x = x - (x >> 1 & 0x55555555);                         // 16 counts of 2 bits
    x = (x & 0x33333333) + (x >> 2 & 0x33333333);          // 8 counts of 4 bits
    x = (x + (x >> 4)) & 0x0F0F0F0F;                       // 4 counts of 8 bits
    return x * 0x01010101 >> 24;                           // their sum
}
```

Follow one byte, `1101 1011`. In the first line, each pair of bits is replaced by its number of ones: `10 01 01 10`, that is 2, 1, 1, 2. The second adds neighbors: `0011 0011`, 3 and 3. The third gives 6. The multiplication by `0x01010101` then adds all four bytes into the top one. This idea, several small numbers in one register, is the simplest form of data parallelism (Chapter 39). Figure 11.8 shows the three lines for this byte.

<figure>
<img src="../figures/fig11-8.svg" width="560" alt="The byte 1101 1011 in four rows. First eight bits. Then four counts of 2 bits: 2, 1, 1, 2. Then two counts of 4 bits: 3 and 3. Then one count of 8 bits: 6.">
<figcaption><b>Figure 11.8</b> Counting the ones of <code>1101 1011</code>. Each line adds neighbors, and all pairs of the register are added by the same few instructions.</figcaption>
</figure>

Compilers know these functions. If the processor has an instruction for the job, GCC and Clang recognize the second and the third version and replace the *whole function* by that instruction. So write the clear version first, and look at what the compiler makes of it.

`popcount(a ^ b)` is the number of bits in which `a` and `b` differ, the **Hamming distance**. Error-correcting memory and similarity search use it.

The number of zeros above the highest 1 is called **count leading zeros**, `clz`. It gives the size of a number: `31 - clz(x)` is the position of the highest 1, and so the logarithm to base 2, rounded down. A loop could look for it bit by bit. A search by halves needs only five questions: is there a 1 in the upper 16 bits? If not, add 16 and move the lower half up. Then ask the same about the upper 8 bits, 4, 2, and 1. You will write it in the lab. **Count trailing zeros**, `ctz`, is the same from the other end.

### Integers as sets

An `unsigned` can represent a set of numbers from 0 to 31: bit `i` is 1 if `i` is in the set. Then `a & b` is the intersection, `a | b` the union, `a & ~b` the difference, and `popcount(a)` the size. The first three take one or two instructions, without a loop or an allocation. To visit the members:

```c
while (s != 0) {
    int i = __builtin_ctz(s);        // ctz(s) in GCC and Clang: the smallest member
    visit(i);
    s &= s - 1;                      // remove it
}
```

Operating systems store free memory blocks and ready tasks in this way, chess programs the squares of a board.

C23 has standard functions for these counts in `<stdbit.h>`, such as `stdc_count_ones` and `stdc_leading_zeros`. The compilers used for this book do not have the header yet, so we use GCC's and Clang's own `__builtin_popcount`, `__builtin_clz`, and `__builtin_ctz`. The last two are undefined for 0.

### Check yourself

1. `x` = `0x50`. Compute `x & (x - 1)`, `x & -x`, `popcount(x)`, and `clz(x)` for 32 bits.
2. Write an expression that is true if an unsigned `x` has exactly two ones.

<details><summary>Answers</summary>

1. `0x40`, `0x10`, 2, and 25. (`0x50` is `101 0000`, with the highest 1 at position 6, and 31 - 6 = 25.)
2. Clear one 1, then test for a power of two: `(y = x & (x - 1)) != 0 && (y & (y - 1)) == 0`.

</details>

## 11.6 Bit instructions in RISC-V

Newer RISC-V processors have instructions for these jobs. They were chosen by a simple test: common in real code, slow without the instruction, and small in hardware. `sh2add`, for example, is an ordinary adder with one input wired two places to the left, so it does not lengthen the cycle. `andn` uses the inverter that subtraction needs anyway. Ideas that failed the test were left out, and the manual names some of them.

**Table 11.8** A selection from four extensions.

| extension | instructions | meaning |
|---|---|---|
| Zba | `sh1add`, `sh2add`, `sh3add` | `(rs1 << 1) + rs2`, and with 2 and 3: the address of an array element |
| Zbb | `clz`, `ctz`, `cpop` | leading zeros, trailing zeros, population count |
| Zbb | `andn`, `orn`, `xnor` | the second operand is inverted first |
| Zbb | `min`, `max`, `minu`, `maxu` | without a branch |
| Zbb | `rol`, `ror`, `rev8` | rotate, reverse the bytes |
| Zbs | `bset`, `bclr`, `binv`, `bext` | set, clear, invert, or read one bit |
| Zicond | `czero.eqz`, `czero.nez` | 0 or `rs1`, depending on whether `rs2` is zero |
| Zbb | `sext.b`, `sext.h`, `zext.h` | fill the upper bits with the sign, or with zeros |

There are more. Zbc multiplies without carries, which checksums and encryption need, and other extensions compute steps of AES and SHA-2 (Chapter 13).

A rotation is a shift in which the bits that leave at one end come back in at the other.

Zba, Zbb, and Zbs together are called **B**. Their effect on compiled code is easy to see. For `a[i]`, the pair `slli`, `add` becomes one `sh2add`. A call of `__builtin_popcount`, which is otherwise a library function, becomes one `cpop`. A maximum becomes one `max`, where GCC uses a branch in RV32I, which the processor may guess wrong.

Zicond allows a choice without a branch. For `c ? a : b`:

```text
czero.nez a2,a2,a0       # b if c is 0, otherwise 0
czero.eqz a0,a1,a0       # a if c is not 0, otherwise 0
add       a0,a0,a2       # one of the two is 0
```

Why three instructions, when Arm has one? A full choice would have to read three registers, and all other integer instructions read at most two (Section 10.7). The frequent case `if (c) x += y;` needs only two, `czero.eqz` and `add`.

### A string, four bytes at a time

One more instruction of Zbb shows how much a well-chosen operation can do. `orc.b` turns every byte that is not 0 into `0xFF` and leaves zero bytes at 0. A C string ends with a zero byte. So this loop finds the end, 4 bytes in each pass:

```text
loop: lw    a2,4(a1)
      addi  a1,a1,4
      orc.b a2,a2        # 0xFF for each byte that is not 0
      beq   a2,a4,loop   # a4 is -1: no zero byte among the four
```

After the loop, `not` turns every zero byte into `0xFF` and every other byte into 0. There may be several, because bytes behind the end can be zero too. We want the first. In little-endian order it is the lowest, so `ctz` counts the bits below it, and a division by 8 gives its position in the word. A simple loop takes 3 instructions for each byte, and this one takes 1. Figure 11.9 follows the string "RISC-V".

<figure>
<img src="../figures/fig11-9.svg" width="640" alt="The string RISC-V in memory, as two words. In the first word, no byte is zero, so orc.b gives FF four times, and the loop goes on. In the second word, the third byte is zero. orc.b gives FF FF 00 FF, not gives 00 00 FF 00, and ctz counts 16 zero bits, so the zero byte has the position 2.">
<figcaption><b>Figure 11.9</b> The end of "RISC-V" is found in the second pass, at position 2 of the second word. So the length is 4 + 2 = 6.</figcaption>
</figure>

The loop may read up to 3 bytes behind the end of the string. Is that allowed? In C it is not. For the machine it is safe if the address is a multiple of 4: an aligned word never crosses the border of a memory page, so if one of its bytes may be read, all may. This is one reason why such functions are written in assembly. The Linux kernel has one for processors with Zbb.

### Using them

You must tell the compiler that these instructions exist, for example with `-march=rv32imc_zba_zbb_zbs`. The program will not run on processors without them. That is why a Linux distribution chooses one profile (Section 8.1) for all its programs, and why libraries ask the system at the start and choose among several versions of a function.

### Check yourself

1. How many instructions does `r = x & ~mask` need in RV32I, and how many with Zbb?
2. With RV32I only, write `rotate left by 5` for `a0`.

<details><summary>Answers</summary>

1. Two, `not` and `and`. With Zbb one, `andn`.
2. `slli t0,a0,5`, `srli a0,a0,27`, `or a0,a0,t0`.

</details>

## Summary

- Multiplication adds shifted copies. Division subtracts where the divisor fits. Both produce one binary digit per step in their simple form.
- `mul` gives the lower half of the product for any signs. `mulh` and `mulhu` give the upper half.
- C rounds a quotient toward zero, and the remainder has the sign of the dividend.
- RISC-V gives fixed results for a division by zero. In C it is undefined, so check first.
- Division is much slower than multiplication. For constants, compilers multiply by a scaled reciprocal and shift.
- `x & (x - 1)` clears the lowest 1. It gives tests for powers of two, population counts, and loops over sets.
- The extensions Zba, Zbb, Zbs, and Zicond turn many short sequences into one instruction.

## Lab 11: Arithmetic without the M extension

**Goal.** Write the routines that a processor without a multiplier needs, in RV32I. **Time:** about 150 minutes. **Files:** [lab-11.zip](https://leorium.com/arch/downloads/lab-11.zip). Unpack it, and open a terminal in its folder.

```bash
sh run.sh
```

The assembler accepts only RV32I in `lab.S`, so `mul` and `div` are errors there. The test machine has them, and the tests compare your results with the hardware. At the start, none of the 22 checks passes.

**Part 1. On paper (10 minutes).** Fill in six results in `predict.h`.

**Part 2. Multiplication (30 minutes).** Write `mul32`, then `mul64`, which returns the full product in `a0` and `a1`. *Hint for `mul64`:* the shifted `a` needs two registers, and so does the sum. Section 8.3 shows how to add with a carry.

**Part 3. Division (45 minutes).** Write `udivmod`, which returns the quotient in `a0` and the remainder in `a1`. *Hint:* `a` loses one digit at the top in each step, and the quotient gains one at the bottom. So both can share one register. Then write `sdiv32`, which calls `udivmod`. It is no longer a leaf function.

**Part 4. Bits (25 minutes).** Write `popcount32` and `clz32`. For `clz32`, use the search by halves.

**Part 5. Long numbers and constants (40 minutes).** Write `add_n(x, y, n)`, which adds the number in the array `y` to the one in `x`. Both have `n` words, with the lowest first. It returns the last carry, 0 or 1. Then write `div7`, which divides by 7 without calling `udivmod`. Use your `mul64` and the sequence of Section 11.4.

**Questions to answer afterward.** (a) About how many instructions does your `udivmod` execute? Compare it with one `divu` of 34 cycles (Table 11.6). (b) Give a pair of numbers for which `udivmod` fails if it compares with `blt` instead of `bltu`. (c) `sdiv32` for `INT_MIN` and -1: did you need a special case? (d) In `add_n`, how many instructions does one word need? How many would a processor with a carry flag need?

<details><summary>Solution and answers (open after trying)</summary>

```c
#define P1 0xFFFFFFFE
#define P2 0x00000000
#define P3 0xFFFFFFFD
#define P4 0xFFFFFFFF
#define P5 0xFFFFFFFF
#define P6 0x00000009

```

```asm
    .globl mul32
mul32:
    mv   t0, a0             # a, shifted one place further each time
    li   a0, 0              # the product
1:  andi t1, a1, 1
    beqz t1, 2f
    add  a0, a0, t0
2:  slli t0, t0, 1
    srli a1, a1, 1
    bnez a1, 1b             # stop when no 1 bits are left in b
    ret

    .globl mul64
mul64:
    mv   a2, a1             # b
    mv   t0, a0             # a, low word
    li   t1, 0              # a, high word
    li   a0, 0              # product, low word
    li   a1, 0              # product, high word
1:  andi t2, a2, 1
    beqz t2, 2f
    add  a0, a0, t0
    sltu t3, a0, t0         # the carry
    add  a1, a1, t1
    add  a1, a1, t3
2:  slli t1, t1, 1          # shift t1:t0 left by one
    srli t3, t0, 31
    or   t1, t1, t3
    slli t0, t0, 1
    srli a2, a2, 1
    bnez a2, 1b
    ret
```

```asm
    .globl udivmod
udivmod:
    li   t0, 0              # the remainder
    li   t1, 32             # steps left
1:  slli t0, t0, 1
    srli t2, a0, 31         # the next bit of a, from the top
    or   t0, t0, t2
    slli a0, a0, 1          # makes room for a quotient bit at the bottom
    bltu t0, a1, 2f         # does b fit?
    sub  t0, t0, a1
    ori  a0, a0, 1
2:  addi t1, t1, -1
    bnez t1, 1b
    mv   a1, t0
    ret

    .globl sdiv32
sdiv32:
    bnez a1, 1f
    li   a0, -1             # division by zero
    ret
1:  addi sp, sp, -16
    sw   ra, 12(sp)
    xor  t0, a0, a1         # negative if the signs differ
    sw   t0, 8(sp)
    srai t0, a0, 31         # a = absolute value of a
    xor  a0, a0, t0
    sub  a0, a0, t0
    srai t0, a1, 31         # b = absolute value of b
    xor  a1, a1, t0
    sub  a1, a1, t0
    call udivmod
    lw   t0, 8(sp)
    srai t0, t0, 31         # -1 if the quotient must be negative, otherwise 0
    xor  a0, a0, t0
    sub  a0, a0, t0
    lw   ra, 12(sp)
    addi sp, sp, 16
    ret
```

```asm
    .globl popcount32
popcount32:
    li   t0, 0
1:  beqz a0, 2f
    addi t1, a0, -1
    and  a0, a0, t1         # clear the lowest 1
    addi t0, t0, 1
    j    1b
2:  mv   a0, t0
    ret

    .globl clz32
clz32:
    li   t0, 32
    beqz a0, 6f
    li   t0, 0
    srli t1, a0, 16         # is there a 1 in the upper 16 bits?
    bnez t1, 1f
    addi t0, t0, 16         # no: count them and look at the rest
    slli a0, a0, 16
1:  srli t1, a0, 24
    bnez t1, 2f
    addi t0, t0, 8
    slli a0, a0, 8
2:  srli t1, a0, 28
    bnez t1, 3f
    addi t0, t0, 4
    slli a0, a0, 4
3:  srli t1, a0, 30
    bnez t1, 4f
    addi t0, t0, 2
    slli a0, a0, 2
4:  srli t1, a0, 31
    bnez t1, 6f
    addi t0, t0, 1
6:  mv   a0, t0
    ret
```

```asm
    .globl add_n
add_n:
    li   t0, 0              # the carry
    beqz a2, 2f
1:  lw   t1, 0(a0)
    lw   t2, 0(a1)
    add  t3, t1, t2
    sltu t4, t3, t1         # did x + y overflow?
    add  t3, t3, t0         # plus the old carry
    sltu t5, t3, t0         # did this overflow?
    or   t0, t4, t5         # never both
    sw   t3, 0(a0)
    addi a0, a0, 4
    addi a1, a1, 4
    addi a2, a2, -1
    bnez a2, 1b
2:  mv   a0, t0
    ret

    .globl div7
div7:
    addi sp, sp, -16
    sw   ra, 12(sp)
    sw   a0, 8(sp)
    li   a1, 0x24924925
    call mul64              # a1 = t, the upper half
    lw   a0, 8(sp)
    sub  a0, a0, a1         # x - t
    srli a0, a0, 1
    add  a0, a0, a1         # (x + t) / 2
    srli a0, a0, 2
    lw   ra, 12(sp)
    addi sp, sp, 16
    ret
```

(a) The loop has 7 to 9 instructions and runs 32 times, so about 230 to 290. That is roughly seven or eight times the 34 cycles of a simple divider. (b) For example 1 divided by `0x80000000`. As a signed number, the divisor is negative, so it seems to fit from the first step on. (c) No. The absolute value of `INT_MIN` wraps around to `0x80000000`, which `udivmod` reads as the correct unsigned number $2^{31}$. The signs are equal, so the quotient stays as it is, and its bits are those of `INT_MIN`. (d) Our loop has 12 instructions for each word. On 64-bit Arm, one `adcs` does the work of the five from `add` to `or`, so the same loop needs about 8. This is the case in which RISC-V pays for having no flags. Section 8.3 gave the reasons on the other side.

</details>

## Quiz 11

Allow 65 minutes, on paper, without a computer. Questions 9 to 12 are of the kind that a graduate course asks.

1. Trace `multiply(9, 5)` in a table like Table 11.1.

2. `int a = 100000; long long p = a * a;` What is wrong, and how do you repair it?

3. What do the RISC-V instructions `div` and `rem` give for (a) 17 and -5, (b) -17 and 5, (c) 5 and 0?

4. Clang removes the test in this function. Why is it allowed to?

    ```c
    int f(int a, int b) {
        int q = a / b;
        if (b == 0) return 0;
        return q;
    }
    ```

5. Find a number *m* so that `x * m >> 8` equals `x / 3` for all `x` from 0 to 100. How large is the error at `x` = 100?

6. What does this function compute?

    ```c
    unsigned g(unsigned x) {
        while (x & (x - 1)) x &= x - 1;
        return x;
    }
    ```

7. `unsigned next(unsigned n)` should return the smallest power of two that is at least `n`, for `n` from 2 to $2^{31}$. Write it with `__builtin_clz`.

8. A set of up to 32 tasks is stored in `unsigned ready`. Lower numbers are more important. Write one line that finds the most important ready task, and one that removes it. What must you check first?

9. A processor multiplies with a latency of 3 cycles and can start one multiplication per cycle. An addition, a subtraction, or a shift takes 1 cycle, and several may run at once. This loop computes a number from a text:

    ```c
    for (int i = 0; i < n; i++) h = h * 31 + s[i];
    ```

    Assume first that the multiplication stays a multiplication. (a) How many cycles does each character take at least? (b) Rewrite the loop so that it takes about half as long. (c) Would a second multiplier help the original loop? (d) 31 is a special number. Use Section 11.1 to make the original loop faster without a multiplication.

10. Find *m* and *k* for the division of an unsigned 32-bit number by 5, with the rule of Section 11.4. Try *l* = 0, 1, 2. Compare the result with the one for 10.

11. `x` is a secret number. Which of these expressions may show something about it through their time? Where does the answer depend on the compiler?

    (a) `x * y`  (b) `x / 3329`  (c) `x / y`  (d) `table[x & 255]`  (e) `x & 1 ? a : b`

12. You plan a small processor with one instruction per cycle. In the programs of your customers, 5% of the instructions are multiplications, and 1 in 10,000 is a division. You can choose a small multiplier (32 cycles) or a fast one (3 cycles, 6,000 more gates), and a divider of 33 cycles (2,000 gates) or a routine of 250 instructions. How much time does each choice cost? What do you build?

<details><summary>Answers</summary>

1. The passes:

    | pass | lowest digit | `product` | `a` | `b` |
    |---|---|---|---|---|
    | 1 | 1 | 9 | 18 | 2 |
    | 2 | 0 | 9 | 36 | 1 |
    | 3 | 1 | 45 | 72 | 0 |

2. `a * a` is computed as an `int` and overflows, since $10^{10}$ is more than $2^{31}$. That is undefined behavior. Convert first: `(long long)a * a`.

3. (a) -3 and 2. (b) -3 and -2. (c) -1 and 5.

4. `a / b` with `b` = 0 is undefined behavior, so after the division the compiler may assume that `b` is not 0. The test must come first. (GCC 15 keeps the test here. That is luck, not a promise.)

5. $2^8 / 3 = 85.33$, rounded up to 86. At `x` = 100, 8600 / 256 = 33.59, while 100 / 3 = 33.33. The error is about 0.26. It must stay below 1/3, because `x / 3` can end in .67. It does so up to 100, and first fails at `x` = 128.

6. It clears the lowest ones until only one is left: the highest 1 of `x`. For 0 it returns 0.

7. `return 1u << (32 - __builtin_clz(n - 1));`. For example `n` = 5: `clz(4)` is 29, and `1u << 3` is 8. The `- 1` makes powers of two map to themselves.

8. `int i = __builtin_ctz(ready);` and `ready &= ready - 1;`. First check that `ready` is not 0, because `__builtin_ctz(0)` is undefined.

9. (a) 4. Each pass needs the `h` of the pass before, so the chain has one multiplication and one addition. (b) Take two characters per pass: `h = h * 961 + (s[i] * 31 + s[i+1])`, where 961 is $31^2$. The part in parentheses does not depend on `h`, so it can be computed in advance. The chain is again 4 cycles, but for two characters. If `n` is odd, one character needs an extra step. (This is allowed only for unsigned numbers, where overflow wraps. With `int`, the new form could overflow where the old one does not.) (c) No. The loop is limited by latency, and a second multiplier adds only throughput. (d) `h * 31` is `(h << 5) - h`. Write the pass as `h = (h << 5) + (s[i] - h)`. The shift and the subtraction run at the same time, and one addition follows: 2 cycles for each character. Compilers make such changes themselves. GCC 15 uses a shift, a subtraction, and an addition here. So look at the machine code before you count.

10. *l* = 0: $m = 858{,}993{,}460$ and $e = 5m - 2^{32} = 4$, more than 1. *l* = 1: $m = 1{,}717{,}986{,}919$ and $e = 3$, more than 2. *l* = 2: $m = 3{,}435{,}973{,}837$ and $e = 1$, at most 4. So *k* = 34. It is the same *m* as for 10, with one shift less, because dividing by 10 is dividing by 5 and then by 2.

11. (a) On most processors not, and Zkt promises it. (b) It depends on the compiler: with a multiplication no, with a division yes. The options and the version decide. (c) Yes, on processors whose divider stops early. (d) Yes, by a different way: the time depends on whether the element is in the cache (Chapter 27), and other programs can observe the cache. (e) It depends on the compiler again. With a branch, the prediction leaks it. With a mask or with Zicond, it does not. C has no way to demand constant time, so cryptographic libraries check the machine code, or write it by hand.

12. Take 10,000 instructions. The 500 multiplications cost $500 \times 31 = 15{,}500$ extra cycles with the small multiplier: the program takes 2.55 times as long. With the fast one, they cost at most 1,000 extra cycles, 10%. The single division costs 32 extra cycles (0.3%) with the divider, and about 250 (2.5%) with the routine. So spend the gates on the multiplier first. The divider brings 2% for 2,000 gates. That may still be worthwhile, but if every gate counts, leave it out, as Zmmul allows. Ask one more question, however: do some customers have a program with *many* divisions? An average hides them.

If you missed question 1 or 2, reread Sections 11.1 and 11.2. For 3 and 4, reread 11.3; for 5, 11.4; and for 6 to 8, 11.5. Questions 9 to 11 belong to Section 11.4, and question 12 to Sections 11.1 and 11.4.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| partial product | 部分積 | population count | 位元計數（1 的個數） |
| dividend, divisor | 被除數、除數 | Hamming distance | 漢明距離 |
| quotient, remainder | 商、餘數 | count leading zeros | 前導零計數 |
| reciprocal | 倒數 | rotate | 旋轉 |
| M extension | M 擴充（乘除法） | bit set | 位元集合 |
| latency | 延遲 | throughput | 吞吐量 |
| carry-save adder | 進位保留加法器 | constant time | 常數時間 |

## References

1. David A. Patterson and John L. Hennessy, *Computer Organization and Design: The Hardware/Software Interface*, RISC-V Edition, 2nd ed., Morgan Kaufmann, 2021. Section 3.3, "Multiplication", pp. 193–198; Section 3.4, "Division", pp. 199–207. The hardware for both operations.
2. John L. Hennessy and David A. Patterson, *Computer Architecture: A Quantitative Approach*, 6th ed., Morgan Kaufmann, 2019. Appendix J, "Computer Arithmetic", Section J.1, "Introduction", p. J-2. It gives the cost of the Pentium error as 300 million dollars. Most sources, including Intel, give 475 million.
3. Henry S. Warren, *Hacker's Delight*, 2nd ed., Addison-Wesley, 2013. Collects hundreds of bit tricks with proofs.
4. RISC-V International, *The RISC-V Instruction Set Manual, Volume I: Unprivileged Architecture*, version 20260120, 2026. Chapter 11, "'Zicond' Extension for Integer Conditional Operations", pp. 62–64; Chapter 12, "'M' Extension for Integer Multiplication and Division", pp. 65–66, whose notes give the reasons for the results in Table 11.5; Chapter 30, "Bit Manipulation Extensions", from p. 221.
5. Torbjörn Granlund and Peter L. Montgomery, "Division by Invariant Integers using Multiplication", *PLDI 1994*, pp. 61–72. [doi:10.1145/178243.178249](https://doi.org/10.1145/178243.178249). Contains the rule, its proof, and the signed case. It was written for GCC and is still what compilers do. Worth reading in full.
6. Daniel J. Bernstein and others, "KyberSlash: Exploiting secret-dependent division timings in Kyber implementations", *IACR Transactions on Cryptographic Hardware and Embedded Systems* 2025(2), 2025, pp. 209–234. [doi:10.46586/tches.v2025.i2.209-234](https://doi.org/10.46586/tches.v2025.i2.209-234). The story of the leak, with the measurements. Worth reading in full.
7. Alan Edelman, "The Mathematics of the Pentium Division Bug", *SIAM Review* 39(1), 1997, pp. 54–67. [doi:10.1137/s0036144595293959](https://doi.org/10.1137/s0036144595293959).
8. H. P. Sharangpani and M. L. Barton, *Statistical Analysis of Floating Point Flaw in the Pentium Processor*, Intel white paper, November 30, 1994. The source of the number of 9 billion: it is Intel's own estimate, for operands chosen at random. Real operands are not random, and this was the point of the dispute.
9. Mark Horowitz, "Computing's Energy Problem (and what we can do about it)", *ISSCC 2014*, pp. 10–14. The energies in Table 11.2, which Hennessy and Patterson quote.
10. Intel Corporation, [Form 8-K](https://www.sec.gov/Archives/edgar/data/0000050863/000005086395000001/0000050863-95-000001.txt), filed January 1995, with the announcement of January 17, 1995. The charge of 475 million dollars.
