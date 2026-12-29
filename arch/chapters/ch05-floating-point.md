# Chapter 5. Floating point

Integers cannot hold 0.1, the mass of an electron, or the distance to a star. Computers store such numbers in scientific notation, in binary, with a fixed number of bits. This is called **floating point**. It covers an enormous range, and it pays for that range by rounding almost every result. The rounding follows exact rules, and this chapter teaches them. Once you know the rules, results such as `0.1 + 0.2 == 0.3` being false stop looking like magic or like bugs in the machine.

By the end of the chapter you should be able to:

- encode and decode a floating-point number by hand;
- say what zero, subnormal numbers, infinity, and NaN are for, and which operations produce them;
- find the distance between neighboring floating-point numbers, and round a value correctly, including a tie;
- add and multiply two numbers at the level of bits, as the hardware does;
- compare the formats used for graphics, machine learning, and science;
- read RISC-V floating-point code, and avoid the common mistakes in C.

You need Chapter 2 (hexadecimal, shifts, and masks) and Chapter 3 (`memcpy` and the bytes of an object).

## 5.1 Binary fractions

### Fixed point

In the decimal number 5.75 the digits after the point count tenths and hundredths. In a binary number, the digits after the point count halves, quarters, eighths, and so on:

$$101.11_2 = 4 + 1 + \frac{1}{2} + \frac{1}{4} = 5.75.$$

To convert a fraction to binary, double it again and again. Each time the result reaches 1, write a 1 and take the 1 away. Otherwise write a 0. For 0.625: doubled, it is 1.25, so write 1 and keep 0.25. Doubled, that is 0.5, so write 0. Doubled, that is 1.0, so write 1, and nothing is left. So 0.625 is $0.101_2$.

For 0.1 the procedure never ends. The remainders are 0.2, 0.4, 0.8, 0.6, 0.2, ..., and the digits are $`0.0\,0011\,0011\,0011\ldots_2`$. A decimal fraction ends in binary only if it equals an integer divided by a power of 2. One tenth is no such number, so **no binary format can store 0.1 exactly**. Figure 5.1 shows both cases.

<figure>
<img src="../figures/fig5-1.svg" width="680" alt="Two chains of remainders. 0.625, digit 1, 0.25, digit 0, 0.5, digit 1, 0: the chain ends. 0.1, digit 0, 0.2, digit 0, 0.4, digit 0, 0.8, digit 1, 0.6, digit 1, and back to 0.2: a loop that never ends.">
<figcaption><b>Figure 5.1</b> Doubling, step by step. A box holds what is left, and the number at an arrow is the digit that you write. For 0.1, the remainder 0.2 comes back.</figcaption>
</figure>

The simplest way to store fractions is to choose a fixed place for the point. With 16 bits after the point, a 32-bit integer *n* stands for $n / 2^{16}$. This is **fixed point**. It needs only integer instructions, and small processors without floating-point hardware use it. But its range is narrow. With 16 bits on each side, the largest number is about 32,768, or 65,536 if it is unsigned, and everything below $2^{-16}$, about 0.000015, becomes zero.

### Scientific notation in binary

Science solves the range problem by letting the point move: $6.02 \times 10^{23}$ stores three digits and an exponent. The same works in binary:

$$5.75 = 101.11_2 = 1.0111_2 \times 2^2.$$

The number is **normalized**: exactly one digit, not zero, stands before the point. The digits, here $1.0111_2$, are the **significand**, and 2 is the **exponent**. In binary, a digit that is not zero can only be 1. That small fact will save a bit.

### Check yourself

1. Write 3.375 in binary, and then normalized.
2. Which of these end in binary: 0.5, 0.3, 0.75, 1/3, 7/64?

<details><summary>Answers</summary>

1. 3.375 = 2 + 1 + 1/4 + 1/8 = $11.011_2 = 1.1011_2 \times 2^1$.
2. 0.5, 0.75 = 3/4, and 7/64. The other two are not integers divided by a power of 2.

</details>

## 5.2 The binary32 format

### Sign, exponent, and fraction

Until the 1980s, each computer maker had its own format, and a program could give different results on each machine. The standard **IEEE 754**, first published in 1985, ended that, and nearly all hardware follows it. Its 32-bit format is called **binary32**, and in C it is the type `float`. It has three fields.

<figure>
<img src="../figures/fig5-2.svg" width="620" alt="The 32 bits of -7.5: sign 1, exponent field 10000001, fraction field 111 followed by twenty zeros. In hexadecimal, C0F00000.">
<figcaption><b>Figure 5.2</b> The three fields of binary32, with the bits of -7.5. The hexadecimal digits below do not line up with the fields.</figcaption>
</figure>

- The **sign** S, one bit: 0 is positive, 1 is negative.
- The **exponent field** E, 8 bits. It stores the exponent plus 127. The constant 127 is called the **bias**. An exponent of 2 is stored as 129, and one of -3 as 124.
- The **fraction field** T, 23 bits: the digits *after* the point. The 1 before the point is always there, so it is not stored. It is called the **hidden bit**, and it gives the format 24 significant bits for the price of 23.

For E from 1 to 254 the value is

$$(-1)^S \times 1.T \times 2^{E - 127},$$

where $1.T$ means the digit 1, the point, and then the bits of T. The fields E = 0 and E = 255 have special meanings, which Section 5.3 explains.

### Decoding and encoding

**Decoding** `0xC0F00000`, the pattern of Figure 5.2:

1. In binary: `1 10000001 11100000000000000000000`.
2. S = 1, so the number is negative.
3. E = $10000001_2$ = 129, so the exponent is 129 - 127 = 2.
4. The significand is $1.111_2$.
5. The value is $-1.111_2 \times 2^2 = -111.1_2$ = -7.5.

**Encoding** 5.75 takes the steps in the other direction:

1. $5.75 = 101.11_2 = 1.0111_2 \times 2^2$.
2. S = 0. E = 2 + 127 = 129 = $10000001_2$.
3. T is `0111`, filled up with zeros on the right.
4. `0 10000001 01110000000000000000000`, regrouped by four, is `0x40B80000`.

A C program can look at the fields. `memcpy` copies the four bytes of the `float` into an integer, which is allowed, unlike the pointer cast warned about in Section 3.7:

```c
void show(float x) {
    uint32_t u;
    memcpy(&u, &x, sizeof u);            /* the same 4 bytes, as an integer */
    printf("%12g  %08x  S=%u E=%3u T=%06x\n", x, (unsigned)u,
           (unsigned)(u >> 31), (unsigned)(u >> 23 & 0xff), (unsigned)(u & 0x7fffff));
}
```

For six values it prints

```text
           1  3f800000  S=0 E=127 T=000000
           2  40000000  S=0 E=128 T=000000
         0.5  3f000000  S=0 E=126 T=000000
        5.75  40b80000  S=0 E=129 T=380000
        -7.5  c0f00000  S=1 E=129 T=700000
         0.1  3dcccccd  S=0 E=123 T=4ccccd

```

### The reason for the bias

Why not store the exponent in two's complement? Because of comparisons. With the bias, a larger exponent always has a larger field, and the exponent sits to the left of the fraction. So for positive numbers, *the larger float also has the larger bit pattern*. Sorting positive floats is the same as sorting integers, and adding 1 to the pattern gives the next larger float.

### Check yourself

1. Decode `0x42C80000`.
2. Encode -0.375 in binary32.

<details><summary>Answers</summary>

1. `0 10000101 1001000...`: E = 133, so the exponent is 6. $1.1001_2 \times 2^6 = 1100100_2$ = 100.
2. $0.375 = 0.011_2 = 1.1_2 \times 2^{-2}$. S = 1, E = 125 = $01111101_2$, T = `1000...`. The pattern `1 01111101 1000...` is `0xBEC00000`.

</details>

## 5.3 Special values

The formula of Section 5.2 cannot express zero, since the hidden 1 is always there. The standard reserves two exponent fields for such cases.

**Table 5.1** The meaning of the exponent field in binary32.

| E | T | meaning |
|---|---|---|
| 0 | 0 | zero, +0 or -0 |
| 0 | not 0 | subnormal number |
| 1 to 254 | any | normal number |
| 255 | 0 | infinity, +∞ or -∞ |
| 255 | not 0 | NaN, "not a number" |

### Zero and subnormal numbers

Zero is the pattern with all bits 0, which is convenient: memory cleared by `calloc` holds zeros, whether you read it as integers or as floats. The sign bit still exists, so there is also a -0. The two compare equal.

What comes after zero? The smallest normal number is $1.0 \times 2^{-126}$, and its neighbor above is only $2^{-149}$ further. Without anything else, there would be a hole around zero, eight million times wider than the steps next to it. Every result in the hole would have to become 0 or $2^{-126}$. The **subnormal numbers** fill it. When E = 0, there is no hidden 1, and the exponent stays at -126:

$$(-1)^S \times 0.T \times 2^{-126}.$$

A small format makes this visible. Take 1 sign bit, 3 exponent bits with bias 3, and 2 fraction bits.

<figure>
<img src="../figures/fig5-3.svg" width="620" alt="Upper line, 0 to 14: the numbers are dense near zero and their distance doubles at 1, 2, 4 and 8. Lower line, 0 to 1 enlarged: steps of one sixteenth up to 0.5, including three subnormal numbers, then steps of one eighth.">
<figcaption><b>Figure 5.3</b> All positive finite numbers of a 6-bit format, to scale. The lower line enlarges the part from 0 to 1. The steps double at 0.5, 1, 2, 4, and 8, and the subnormal numbers (colored) continue the last step size evenly down to 0.</figcaption>
</figure>

As results shrink through the subnormal range, they lose significant bits one at a time instead of disappearing at once. This is **gradual underflow**. It keeps a useful promise: if `x != y`, then `x - y` is not 0. Some hardware saves work by replacing subnormal numbers with 0, which is called flush to zero, and that breaks the promise.

### Infinity and NaN

A result too large for the format becomes **infinity**. This is floating-point overflow, and it differs from integer overflow: nothing wraps around. Dividing a nonzero number by zero also gives infinity. In C, `INFINITY` from `<math.h>` is this value. Infinity then behaves as a limit: ∞ + 1 is ∞, and 1/∞ is 0.

Some operations have no sensible answer: 0/0, ∞ - ∞, and the square root of a negative number. They return **NaN**. A sum, difference, product, or quotient with a NaN is a NaN again, so a NaN at the end of a long calculation tells you that something went wrong on the way.

**Table 5.2** Comparisons with a NaN.

| expression | result, if `x` or `y` is NaN |
|---|---|
| `x == y`, `x < y`, `x > y`, `x <= y`, `x >= y` | false |
| `x != y` | true |

A NaN is not equal to anything, not even to itself. In C, test with `isnan(x)` from `<math.h>`. Be careful when you reverse a condition: `!(x < y)` is *not* the same as `x >= y`, because both `x < y` and `x >= y` are false when a NaN is involved.

### Check yourself

1. What are the values of the patterns `0x7F800000`, `0x80000000`, and `0x00000001`?
2. What does each give: `1.0f / 0.0f`, `0.0f / 0.0f`, `-1.0f / INFINITY`?

<details><summary>Answers</summary>

1. +∞, -0, and the smallest subnormal number: $2^{-23} \times 2^{-126} = 2^{-149}$.
2. +∞, NaN, and -0. A quotient is negative if exactly one operand is, even when it is zero.

</details>

## 5.4 Spacing and rounding

### The distance between neighbors

The two lines of Figure 5.3 hold the most useful picture of this chapter. Floating-point numbers are not evenly spaced. Between two neighboring powers of 2 the steps are equal, and at each power of 2 they double. The step at a number is called its **ulp**, for "unit in the last place". For a normal binary32 number with exponent *e*, one ulp is $2^{e-23}$.

**Table 5.3** The step size of binary32.

| near | exponent | one ulp |
|---|---|---|
| 1 | 0 | $2^{-23}$, about 0.00000012 |
| 1000 | 9 | $2^{-14}$, about 0.00006 |
| 16,777,216 = $2^{24}$ | 24 | 2 |
| 1,000,000,000 | 29 | 64 |

Relative to the number, the step always has about the same size: a `float` carries about 7 decimal digits, wherever the point is. The table also shows a surprise. From $2^{24}$ on, not even all *integers* are floats. 16,777,217 lies halfway between two of them. So this loop does nothing at all:

```c
float x = 16777216.0f;               /* 2 to the 24th */
for (int i = 0; i < 1000; i++)
    x = x + 1.0f;
printf("%.1f\n", x);
```

It prints `16777216.0`. In every pass, the exact sum 16,777,217 is rounded back to where it started. A small number that vanishes in a sum like this is said to be **absorbed**.

### Rounding to nearest, ties to even

The standard's central rule is short. Addition, subtraction, multiplication, division, and the square root must return *the exact result, rounded once*. The normal way to round has two parts:

- Take the nearest floating-point number.
- If the exact result lies exactly in the middle, a **tie**, take the neighbor whose last bit is 0. That neighbor is called even.

In bits, look at the part that must be dropped. Suppose that three bits are to be kept after the point.

**Table 5.4** Rounding to three bits after the point.

| exact | kept | dropped | decision | result |
|---|---|---|---|---|
| $`1.010\,\mathbf{01}_2`$ | $1.010$ | 01: less than half | down | $1.010_2$ |
| $`1.010\,\mathbf{11}_2`$ | $1.010$ | 11: more than half | up | $1.011_2$ |
| $`1.010\,\mathbf{10}_2`$ | $1.010$ | 10: a tie, kept part even | down | $1.010_2$ |
| $`1.011\,\mathbf{10}_2`$ | $1.011$ | 10: a tie, kept part odd | up | $1.100_2$ |

A dropped part that begins with 0 is less than half. One that begins with 1 is more than half, unless all its other bits are 0. Then it is a tie. In Figure 5.4, the ties are colored.

<figure>
<img src="../figures/fig5-4.svg" width="680" alt="A number line from 1.010 over 1.011 to 1.100, in binary. 1.01001 goes down to 1.010, the nearest. 1.01011 goes up to 1.011, the nearest. 1.01010 is a tie between 1.010, which is even, and 1.011, and goes down to 1.010. 1.01110 is a tie between 1.011 and 1.100 and goes up to 1.100, which is even.">
<figcaption><b>Figure 5.4</b> The four rows of Table 5.4 on the number line, to scale.</figcaption>
</figure>

Why to even, and not always up, as many of us learned in school? Always rounding ties up pushes long sums slightly upward. Ties to even goes up about half of the time and down the other half, so the errors tend to cancel.

The standard also defines other ways to round: toward zero, toward -∞, and toward +∞. Programs rarely use them, with one exception. When C converts a `float` to an `int`, it rounds toward zero, so both 2.9 and -2.9 lose their fraction and become 2 and -2.

### The case of 0.1 + 0.2

The normalized binary form of 0.1 has the exponent -4. Its significand begins like this, with a bar after the 23 bits that fit:

```text
1.10011001100110011001100 | 11001100...
```

The dropped part begins with 1 and is not a tie, so it rounds up, and the last bits become `101`. The stored `float` is therefore a little larger than 0.1. It is exactly

0.100000001490116119384765625.

The type `double` has 53 significant bits instead of 24, so its error is much smaller, but it is not zero. In `double`, 0.1 and 0.2 are both stored slightly too large, and 0.3 slightly too small. The exact sum of the two stored numbers is rounded once more, upward, and the result is the neighbor just above the stored 0.3:

```text
0.1 + 0.2 = 0.30000000000000004
0.3       = 0.29999999999999999
```

No single step here is wrong. Every operation returned the closest number it could (Figure 5.5). The mistake is to expect that three rounded numbers satisfy an equation that holds for the exact ones.

<figure>
<img src="../figures/fig5-5.svg" width="680" alt="Two neighboring doubles, to scale. The left one is just below the true 0.3, the right one is 0.30000000000000004. The true 0.3 is one fifth of a step above the left one and is stored as the left one. The exact sum of the stored 0.1 and the stored 0.2 lies exactly in the middle, a tie, and goes to the right one, which is even.">
<figcaption><b>Figure 5.5</b> The two neighbors in <code>double</code>, to scale. The exact sum of the stored 0.1 and the stored 0.2 lies exactly in the middle between them.</figcaption>
</figure>

### Check yourself

1. Round $`1.1011\,10_2`$ and $`1.0100\,10_2`$ to four bits after the point.
2. What is the distance from 100 to the next larger `float`?
3. Which `float` is stored for the integer 16,777,219?

<details><summary>Answers</summary>

1. Both are ties. $1.1011$ is odd, so it goes up to $1.1100_2$. $1.0100$ is even and stays.
2. 100 lies between $2^6$ and $2^7$, so the ulp is $2^{6-23} = 2^{-17}$, about 0.0000076.
3. The candidates are 16,777,218 and 16,777,220. In units of 2 they are 8,388,609 and 8,388,610, and the second is even. So it is 16,777,220.

</details>

## 5.5 Other formats

The same design exists in several sizes. More exponent bits give more range, and more fraction bits give more precision.

<figure>
<img src="../figures/fig5-6.svg" width="620" alt="binary16: 1 sign, 5 exponent and 10 fraction bits. bfloat16: 1, 8 and 7. binary32: 1, 8 and 23. binary64: 1, 11 and 52.">
<figcaption><b>Figure 5.6</b> Four formats, to scale. bfloat16 is the upper half of binary32.</figcaption>
</figure>

**Table 5.5** Common formats.

| format | C type | bias | significant bits | decimal digits | largest number |
|---|---|---|---|---|---|
| binary16 | `_Float16`, where available | 15 | 11 | about 3 | 65,504 |
| bfloat16 | none in standard C | 127 | 8 | 2 to 3 | $3.39 \times 10^{38}$ |
| binary32 | `float` | 127 | 24 | about 7 | $3.40 \times 10^{38}$ |
| binary64 | `double` | 1023 | 53 | about 16 | $1.80 \times 10^{308}$ |

**bfloat16** was designed at Google for training neural networks. Training needs a wide range but very little precision, so the format keeps the 8 exponent bits of binary32 and cuts the fraction to 7 bits. That makes the hardware small. As in multiplication on paper, a multiplier for two *n*-bit significands adds *n* rows of *n* bits. That is 8 × 8 = 64 one-bit products for bfloat16 and 24 × 24 = 576 for binary32, nine times as many (Figure 5.7).

<figure>
<img src="../figures/fig5-7.svg" width="620" alt="Two squares of small cells, to scale. A multiplier for bfloat16 has 8 rows of 8 one-bit products, 64 cells. One for binary32 has 24 rows of 24, 576 cells: nine squares of the small size.">
<figcaption><b>Figure 5.7</b> The one-bit products of the two multipliers, one cell for each. The large square holds nine small ones.</figcaption>
</figure>

The conversion from binary32 needs no arithmetic on the fields. The upper 16 bits already are the bfloat16 number, and the lower 16 are the dropped part. For 0.1, `0x3DCCCCCD`, the kept half is `3DCC`. The dropped half `CCCD` is more than `8000`, so it rounds up, to `0x3DCD`, which is 0.10009765625.

What if the kept fraction is all ones and must round up? Then the carry runs into the exponent field, and that is correct. The largest number below 1, `0x3F7FFFFF`, becomes `0x3F80`, which is 1.0. This works for the same reason that patterns sort like integers: the next pattern is the next number.

### Check yourself

1. Convert `0x40490FDB`, the `float` nearest to π, to bfloat16. What is its value?
2. Why does binary16 overflow at 70,000, while bfloat16 does not?

<details><summary>Answers</summary>

1. The dropped half `0FDB` is less than `8000`, so the result is `0x4049`. E = 128, T = $1001001_2$, so the value is $1.1001001_2 \times 2 = 11.001001_2$ = 3.140625.
2. binary16 has 5 exponent bits and ends at 65,504. bfloat16 has the exponent range of binary32. It stores 70,000 only roughly, as 70,144.

</details>

## 5.6 Addition and multiplication

The hardware puts the hidden bits back, computes with the significands as integers, and rounds once at the end. bfloat16 has only 8-bit significands, so we can follow it by hand.

### Addition

In decimal, to add $9.95 \times 10^1$ and $1.62 \times 10^{-1}$, you first write both with the same exponent. Binary is no different. We add 3.0 (`0x4040`) and 0.2080078125 (`0x3E55`).

**Table 5.6** The steps of an addition.

| step | in the example |
|---|---|
| 1. Unpack | $1.1000000_2 \times 2^1$ and $1.1010101_2 \times 2^{-3}$ |
| 2. Align: shift the smaller number right by the difference of the exponents | 1 - (-3) = 4 places: $`0.0001101\,0101_2 \times 2^1`$ |
| 3. Add the significands (subtract if the signs differ) | $`1.1001101\,0101_2 \times 2^1`$ |
| 4. Normalize, so that one 1 stands before the point | already done |
| 5. Round to 7 bits after the point | the dropped `0101` begins with 0: down |
| 6. Pack | $1.1001101_2 \times 2^1$ = `0x404D` = 3.203125 |

<figure>
<img src="../figures/fig5-8.svg" width="620" alt="1.1000000 0000 plus 0.0001101 0101 gives 1.1001101 0101. The last four bits are dropped.">
<figcaption><b>Figure 5.8</b> The aligned significands. The colored bits have no room in the result, but they decide how it is rounded.</figcaption>
</figure>

Step 4 has two other cases. A sum can reach 2 or more, as in $1.1_2 + 1.1_2 = 11.0_2$. Then shift right once and add 1 to the exponent. And a subtraction of close numbers can cancel the leading digits, as in $1.0000001_2 - 1.0000000_2 = 0.0000001_2$. Then shift left until a 1 leads again, and reduce the exponent by 1 for each shift.

How many of the shifted-out bits must be kept? With very different exponents there could be hundreds. Rounding asks only whether the dropped part is less than half, exactly half, or more. For that, hardware needs only a few bits: two extra bits, called **guard** and **round**, and a **sticky bit**, which is the OR of everything further right. The sticky bit answers one question: "was there any 1 out there?" That is what separates a tie from slightly more than a tie, as in Figure 5.9.

<figure>
<img src="../figures/fig5-9.svg" width="680" alt="Two additions with 128. With 0.5, the kept part is 1.0000000, guard is 1, round is 0, and all bits further right are 0, so sticky is 0: a tie, and the result is 128. With 0.50390625, one bit far to the right is 1, so sticky is 1: more than half, and the result is 129.">
<figcaption><b>Figure 5.9</b> Two sums in bfloat16 with the same guard and round bits. Only the sticky bit tells them apart, and it changes the result.</figcaption>
</figure>

### Multiplication

Multiplication needs no alignment, because $(a \times 2^x)(b \times 2^y) = ab \times 2^{x+y}$. We multiply -1.5 (`0xBFC0`) and 3.0 (`0x4040`).

1. **Sign:** the exclusive OR of the signs. 1 and 0 give 1, negative.
2. **Exponent field:** 127 + 128 - 127 = 128. Both fields contain the bias, so it must be subtracted once.
3. **Significands:** as 8-bit integers, both are $11000000_2$ = 192, which stands for 192/128 = 1.5. The product 192 × 192 = 36,864 stands for 36,864 / $2^{14}$ = 2.25.
4. **Normalize:** 2.25 is not below 2. Shift right once, and the exponent field becomes 129.
5. **Round:** $2.25 = 10.01_2 = 1.0010000_2 \times 2$. Nothing is lost.
6. **Pack:** `1 10000001 0010000` = `0xC090` = -4.5.

### Laws that fail

Floating-point addition is commutative: `a + b` equals `b + a`, since both round the same exact sum. It is not **associative**. In `double`,

```text
(1e20 + -1e20) + 1  =  1
1e20 + (-1e20 + 1)  =  0
```

In the second line, the 1 is absorbed: near $10^{20}$, one ulp of a `double` is 16,384. The order of a long sum therefore changes its result. This has a practical consequence. A compiler must not reorder your additions, even to run them faster, unless you allow it with an option such as `-ffast-math`. Vector units (Chapter 39) and parallel programs do change the order, so their sums may differ in the last digits.

### Check yourself

1. In bfloat16, what is 256 + 1? (256 is $1.0000000_2 \times 2^8$.)
2. Multiply 1.5 by 1.5 with the six steps, in bfloat16. Give the pattern.

<details><summary>Answers</summary>

1. Aligned, the 1 becomes $`0.0000000\,1_2 \times 2^8`$. The dropped part is exactly half, a tie, and the kept part $1.0000000$ is even. The result is 256.
2. Positive. The exponent field is 127 + 127 - 127 = 127, the product is 36,864, so shift right once and get E = 128. $2.25 = 1.0010000_2 \times 2^1$, which is `0 10000000 0010000` = `0x4010`.

</details>

## 5.7 Floating point in RISC-V and C

### Registers and instructions

The base instruction set RV32I has no floating point. The **F extension** adds it for binary32, and the **D extension** for binary64. F brings 32 more registers, `f0` to `f31`, and its own instructions. [Appendix B](appB-risc-v-instructions.md) lists them all, and [Appendix A](appA-ieee-754.md) states the rules of IEEE 754 for every special case.

**Table 5.7** GCC's output for RV32 with the F extension at `-O2`. Arguments arrive in `fa0`, `fa1`, and so on.

| C | instructions |
|---|---|
| `a + b` | `fadd.s fa0,fa0,fa1` |
| `v[i]`, `float *v` | `slli a1,a1,2`<br>`add a0,a0,a1`<br>`flw fa0,0(a0)` |
| `(int)x` | `fcvt.w.s a0,fa0,rtz` |
| `a < b` | `flt.s a0,fa0,fa1` |
| `a * x + y` | `fmadd.s fa0,fa0,fa1,fa2` |

The ending `.s` stands for single precision, another name for binary32. Addresses and results of comparisons stay in the integer registers. `rtz` means "round toward zero", as C requires for this conversion.

The last instruction computes `a * x + y` and rounds **once**, at the end. This is a **fused multiply-add**. It is usually faster than two instructions and more accurate, but its result can differ in the last bit from a separate multiplication and addition. That is a common reason why the same program prints slightly different numbers on two machines. With `-std=c23`, GCC keeps the two separate instructions.

Without the F extension, the compiler replaces every operation with a call to a library function that works with integer instructions. For `a + b`, GCC calls `__addsf3`. This is **soft float**, and in the lab you write such a function.

### Status flags

What does the hardware do when an operation creates a NaN or an infinity from ordinary numbers, or has to round? It delivers the result and continues. It also sets a **flag**, one of five bits in the register `fcsr`:

**Table 5.8** The floating-point flags of RISC-V.

| flag | name | example |
|---|---|---|
| `NV` | invalid operation | 0/0 |
| `DZ` | division by zero | 1/0 |
| `OF` | overflow | the largest `float` times 2 |
| `UF` | underflow | half of a number just above $2^{-126}$, if bits are lost |
| `NX` | inexact | 1/10 |

A flag stays set until the program clears it. One test at the end of a long calculation therefore shows whether anything happened on the way. RISC-V never interrupts a program because of a floating-point result. A division by zero is not an error there.

### Rules for C programs

- **Write the type you mean.** `0.1` is a `double`, and `0.1f` is a `float`. In `x == 0.1` with a `float x`, the two different roundings of 0.1 are compared, and the answer is false even if `x` was set to `0.1f`.
- **Do not count with fractions.** Adding `0.1f` ten times gives 1.00000012. Count with an `int` and compute `i * 0.1f`.
- **Compare results of calculations with a tolerance,** chosen for the problem, rather than with `==`. The operator itself is exact. It is the inputs that carry errors.
- **Check the range before converting to an integer.** `(int)x` is undefined behavior if the value does not fit. (The RISC-V instruction returns the largest or smallest `int`, and the largest for a NaN.)
- **Use `double` unless memory or speed forbids it,** and use integers for money, counted in cents.

### Check yourself

1. Which flags does each operation set: `1.0f / 4.0f`, `1.0f / 3.0f`, `INFINITY - INFINITY`?
2. `float x = 0.1f;` Is `x == 0.1f` true? Is `x == 0.1` true?

<details><summary>Answers</summary>

1. None, since 0.25 is exact. `NX`. `NV`, and the result is NaN.
2. Yes, both sides are the same `float`. No: `x` is converted to `double` without any change, and the `double` nearest to 0.1 is a different number.

</details>

## 5.8 Number formats in practice

### The price of a tenth

In 1991, an American Patriot missile battery failed to stop an attacking missile, and 28 soldiers died. Its clock counted tenths of a second. To get seconds, the program multiplied by 0.1, stored in fixed point (Section 5.1) in a register of 24 bits. But 0.1 has no finite binary fraction. Cut off after 23 places, it is wrong by $9.5 \times 10^{-8}$. That is little, but the battery had been running for 100 hours, which is 3.6 million tenths. The clock was wrong by 0.34 seconds, and in this time the missile flies more than half a kilometer. The system looked for it in the wrong place.

The count itself was exact. The error came from one multiplication with a constant that was slightly too small. Its *relative* error is always the same, about one part in a million, so the absolute error grows with the time since the start (Figure 5.10).

<figure>
<img src="../figures/fig5-10.svg" width="680" alt="Above: the binary digits of 0.1. The 23 places 00011001100110011001100 are kept, and the following 1100 and all others are cut off. Below: the error of the clock grows as a straight line, from 0 at the start to 0.34 seconds after 100 hours.">
<figcaption><b>Figure 5.10</b> The constant 0.1 with 23 places, and the error of the clock that follows from the missing digits.</figcaption>
</figure>

The program needed only the short time between two radar signals. Subtract the two whole numbers first and convert the difference, and the error for one second is a millionth of a second. According to the mathematician Robert Skeel, the program instead subtracted two converted times. One of them had been converted more accurately than the other, because an improvement had not been made in every place. So their errors did not cancel. The lesson: subtract first, in exact whole numbers, convert last, and convert every value in the same way.

### Eight bits for neural networks

Large neural networks consist of billions of numbers. The source of Table 1.7 also shows what a smaller format saves: a 16-bit floating-point addition takes 0.4 pJ instead of 0.9 for 32 bits, and a multiplication 1.1 instead of 3.7. And only half as many bytes have to come from memory. The smallest formats in use have 8 bits. In 2022, NVIDIA, Arm, and Intel proposed two of them together.

**Table 5.9** Two formats with 8 bits. The names give the bits for the exponent (E) and the fraction (M).

| format | largest number | smallest number above 0 | infinity |
|---|---|---|---|
| E4M3 | 448 | $2^{-9}$ | none |
| E5M2 | 57,344 | $2^{-16}$ | yes |

E5M2 follows the rules of this chapter. E4M3 gives up infinity and keeps only one fraction pattern for NaN (with either sign). That raises its largest number from 240 to 448. Training uses both formats: E4M3 for the numbers of the network and the values that pass through it, which need precision, and E5M2 for the *gradients*, which need range. More on these in a moment.

How can training work with so few bits? The methods were first shown for binary16, in a study by Paulius Micikevicius and others from 2018. There are three:

- **Sums in binary32.** Question 8 of the quiz explains why.
- **A second copy of the network's numbers in binary32.** Each training step changes a number only a little. In a short format, the change would often be absorbed (Section 5.4).
- **Loss scaling.** Training calculates for each number in which direction and how strongly it should change. These values are the gradients, and many of them are tiny, too small for the format. So the calculation is multiplied by a constant at the start, for example 1,024. All gradients then move up by 10 in the exponent, into the range of the format (Figure 5.11). At the end they are divided by the same number, in binary32.

<figure>
<img src="../figures/fig5-11.svg" width="680" alt="Ranges on a scale of powers of two. binary16 goes from 2 to the minus 24 to 65,504, E5M2 from 2 to the minus 16 to 57,344, and E4M3 from 2 to the minus 9 to 448. The lowest part of each range holds the subnormal numbers. A gradient of 2 to the minus 30 lies left of all three. Times 1,024, it moves to 2 to the minus 20, into the range of binary16.">
<figcaption><b>Figure 5.11</b> What three short formats can hold, on a scale of powers of two. A gradient of 2<sup>-30</sup> is too small for all of them. Multiplied by 1,024, it fits into binary16.</figcaption>
</figure>

The authors trained many kinds of networks in binary16 without losing accuracy. The study of 2022 reports similar results for the two 8-bit formats, but it only imitated them on hardware with larger formats. Both compare the final quality of chosen networks. Neither proves that it always works.

### Integers instead of fractions

For *using* a finished network, one often goes further and replaces the fractions by integers from -127 to 127. One **scale** belongs to a whole group of numbers: $x \approx q \cdot s$. If the largest absolute value in a group is 0.98, then $s$ = 0.98 / 127 = 0.0077. The number 0.1 becomes 0.1 / 0.0077 = 13 after rounding, which stands for 0.1003. This is called **quantization**. It is fixed point, with a scale that is chosen to fit the data. An 8-bit integer multiplication takes 0.2 pJ in Table 1.7's source, against 3.7 for `float`.

The difference to floating point is in the errors. Here the *absolute* error is the same everywhere, at most $s/2$. For small numbers, that is a large relative error (Figure 5.12). And one single outlier makes $s$ large and spoils all the others.

<figure>
<img src="../figures/fig5-12.svg" width="680" alt="The largest relative error for numbers from 0.01 to 0.98. For 8-bit integers with the scale 0.0077, it grows steadily toward small numbers: 0.4 percent at 0.98, 3.9 percent at 0.1, and 39 percent at 0.01. For E4M3, it stays between 3 and 6 percent down to one sixty-fourth and rises only below that, to 10 percent at 0.01.">
<figcaption><b>Figure 5.12</b> The largest relative error after rounding, for 8-bit integers with the scale 0.0077 from above and for E4M3. The integers win for large numbers and lose for small ones.</figcaption>
</figure>

### What `-ffast-math` allows

This option promises the compiler that the rules of this chapter do not matter. It may reorder sums, and it may assume that there are no NaNs. Then a test like this one is always false, and the compiler removes it:

```c
int is_missing(float x) { return x != x; }       /* true only for a NaN */
```

With `-O2`, our program reports that 0/0 is missing. With `-O2 -ffast-math`, it says that it is not.

There is a second effect that reaches farther. On some systems, a program linked with this option switches the processor to a mode in which subnormal numbers become 0. This applies to the whole process. In 2022, Brendan Dolan-Gavitt saw a warning in a Python program that subnormal numbers had become 0. The process had loaded 158 libraries, and one of them, for network connections, had been built with this option. Since version 13 (2023), GCC no longer adds the switch to libraries. Older ones are still in use, and a main program built with the option still gets it. So do not use the option for a library. If you need a faster sum, write it with several partial sums (Section 16.4). Then the change is visible, and it is the only one.

### Check yourself

1. The numbers of a group are between -2.54 and 2.54. Give the scale for 8-bit integers, and the integer for 1.0. What is the largest absolute error?
2. Which of the two 8-bit formats can store 1,000, and which one distinguishes 1.0 from 1.125?

<details><summary>Answers</summary>

1. $s$ = 2.54 / 127 = 0.02. 1.0 becomes 50. The error is at most 0.01.
2. Only E5M2 reaches 1,000 (it stores 1,024). Only E4M3 has the third fraction bit for 1.125.

</details>

## Summary

- A fraction ends in binary only if it is an integer divided by a power of 2. The number 0.1 is not.
- binary32 stores a sign, an exponent plus 127, and 23 bits after a hidden 1. Its value is $(-1)^S \times 1.T \times 2^{E-127}$.
- E = 0 holds zero and the subnormal numbers, and E = 255 holds infinity and NaN. A NaN is not equal to itself.
- The step between neighbors doubles at every power of 2. binary32 has 24 significant bits, so from 16,777,217 on it misses some integers.
- Every basic operation returns the exact result rounded once, to the nearest number, with ties to the even neighbor.
- Addition aligns, adds, normalizes, and rounds. A sticky bit remembers whether any lost bit was 1. Multiplication adds the exponents and multiplies the significands.
- Addition is not associative, so the order of a sum matters.
- On RISC-V, floating point has its own registers and extension, and exceptional results only set flags.
- A small relative error becomes a large absolute one when the number is large. Keep time and money in whole numbers, subtract first, and convert last.
- 8-bit formats work with sums in a larger format and scaled values. Quantization uses integers and one scale per group.
- `-ffast-math` removes tests for NaN and can change the whole process.

This chapter leaves out decimal floating point and the posit format, which are rare in processors.

## Lab 5: A bfloat16 adder

**Goal.** Encode numbers by hand, round binary32 to bfloat16, and write the addition of Table 5.6 with integer operations only. **Time:** about 75 minutes. **Files:** [lab-05.zip](https://leorium.com/arch/downloads/lab-05.zip). Unpack it, and open a terminal in its folder.

```bash
sh run.sh
```

At the start, 3 of the 29 checks pass.

**Part 1. On paper (15 minutes).** Answer the six questions in `predict.h`.

**Part 2. Rounding (15 minutes).** In `lab.c`, `round_top` cuts off the lower 16 bits. Make it round to nearest, with ties to even. Then make `bf16_from_float` return `0x7FC0` for every NaN. *Hint:* you can write the four cases of Table 5.4 with `if`. Or find a number to add to `u` so that the carry does the work: it should reach bit 16 if the lower half is more than `0x8000`, or if it is equal to `0x8000` and bit 16 is 1.

**Part 3. `bf16_add` (45 minutes).** Follow the seven steps in the comment. Keep both significands shifted left by 16. Then the hidden bit is bit 23, exactly where a `float` would have it. *Hints:*

- For a subnormal number, E is 0, the exponent counts as 1, and there is no hidden bit.
- If the exponents differ by 24 or more, nothing of `b` is left. Shifting by 32 or more is undefined behavior, so handle this case separately.
- To pack, add the significand, *with* its hidden bit, to `(e - 1) << 23`. The hidden bit adds the missing 1 to the exponent. If there is no hidden bit, the exponent field stays 0, which is right for a subnormal number.

The last check compares almost five million sums with a reference. If one is wrong, it prints the first pair. Work through that pair on paper.

**Questions to answer afterward.** (a) Why does the function exchange `a` and `b`, so that `a` has the larger magnitude? (b) Section 5.6 says that rounding needs a sticky bit, but the seven steps do not mention one. Why is the result still right? (c) How would you turn `bf16_add` into a subtraction?

<details><summary>Solution and answers (open after trying)</summary>

```c
/* Part 1: the answers. */
#define PATTERN_13_25     0x41540000u   /* the binary32 pattern of 13.25                      */
#define PATTERN_NEG_0_375 0xBEC00000u   /* the binary32 pattern of -0.375                     */
#define VALUE_41C80000    25.0          /* the value of the binary32 pattern 0x41C80000       */
#define BF16_13_25        0x4154u       /* the bfloat16 pattern of 13.25                      */
#define GAP_AT_1000       1.0 / 16384   /* distance from 1000 to the next larger float; you
                                           may write a power of 2 as 1.0 / 1024               */
#define FIRST_GAP         16777217      /* the smallest positive integer that is not a float  */

```

```c
uint16_t round_top(uint32_t u) {
    uint32_t odd = u >> 16 & 1;              /* the lowest kept bit */
    return (uint16_t)((u + 0x7fff + odd) >> 16);
}

uint16_t bf16_from_float(float x) {
    uint32_t u = float_bits(x);
    if ((u & 0x7fffffff) > 0x7f800000)       /* E = 255 and T != 0: NaN */
        return 0x7fc0;
    return round_top(u);
}
```

The trick in `round_top`: `0x7fff` is just less than half. Added to a lower half above `0x8000`, it produces a carry. For exactly `0x8000`, it is one short, and `odd` supplies the missing 1 only if the kept part is odd.

```c
static bool is_nan(uint16_t x) { return (x & 0x7fff) > 0x7f80; }
static bool is_inf(uint16_t x) { return (x & 0x7fff) == 0x7f80; }

static int exponent(uint16_t x) {            /* E, or 1 for a subnormal */
    int e = x >> 7 & 0xff;
    return e == 0 ? 1 : e;
}
static uint32_t significand(uint16_t x) {    /* with the hidden bit, shifted left by 16 */
    uint32_t m = x & 0x7f;
    if ((x >> 7 & 0xff) != 0) m |= 0x80;
    return m << 16;
}

uint16_t bf16_add(uint16_t a, uint16_t b) {
    if (is_nan(a) || is_nan(b)) return 0x7fc0;
    if (is_inf(a)) return is_inf(b) && a != b ? 0x7fc0 : a;
    if (is_inf(b)) return b;

    if ((a & 0x7fff) < (b & 0x7fff)) { uint16_t t = a; a = b; b = t; }
    uint16_t sign = a & 0x8000;
    bool same = sign == (b & 0x8000);
    int e = exponent(a), d = e - exponent(b);
    uint32_t ma = significand(a), mb = significand(b);

    mb = d < 24 ? mb >> d : 0;

    uint32_t m = same ? ma + mb : ma - mb;
    if (m == 0) return same ? sign : 0;      /* x - x is +0 */
    if (m >> 24) { m >>= 1; e++; }
    while (!(m >> 23) && e > 1) { m <<= 1; e--; }
    if (e >= 255) return sign | 0x7f80;
    return sign | round_top(((uint32_t)(e - 1) << 23) + m);   /* the hidden bit adds 1 to e - 1 */
}
```

(a) Only the smaller number has to be shifted right, and the difference of the significands is then never negative. The result also takes the sign of `a`. (b) We keep 16 extra bits, where hardware keeps about three. `b` has only 8 significant bits, so a 1 is lost only when `b` is shifted by more than 16 places. Then `b` is less than 1/512 of the last place of `a`. The dropped part is far from one half with or without the lost bits, so they cannot change the decision. (c) Change the sign bit of `b` first: `bf16_add(a, b ^ 0x8000)`.

</details>

## Quiz 5

Allow 70 minutes, on paper, without a computer. Questions 9 to 12 are of the kind that a graduate course asks.

1. Decode the binary32 pattern `0xC2F70000`. Encode 0.15625 in binary32.

2. Which of these numbers are stored exactly in a `float`? 0.2, 100.25, 1/3, 33,554,432, 33,554,433.

3. Order these binary32 patterns from the smallest value to the largest, without decoding them: `0x3F800001`, `0xBF800000`, `0x00000001`, `0x7F7FFFFF`, `0x80000000`, `0x3F7FFFFF`.

4. Add the bfloat16 numbers `0x4120` and `0x3F99`. Show the alignment, the dropped bits, and the rounding decision. Give the pattern of the result.

5. Multiply the same two numbers. Give the product of the 8-bit significands and the pattern of the result.

6. This loop should run ten times. How often does it run? Repair it.

    ```c
    for (float x = 0.0f; x != 1.0f; x += 0.1f)
        step(x);
    ```

7. This function should return the largest element. What does it return for `{NaN, 3, 5}` and for `{3, NaN, 5}`? Explain both results with Table 5.2.

    ```c
    float largest(const float *v, int n) {
        float best = v[0];
        for (int i = 1; i < n; i++)
            if (v[i] > best)
                best = v[i];
        return best;
    }
    ```

8. A chip for machine learning multiplies bfloat16 numbers but adds the products in binary32. Explain both choices with numbers from this chapter.

9. In a training run with binary16, the changes lie between $2^{-30}$ and $2^{-3}$. (a) Which of them become 0 without scaling? (b) Which powers of two are allowed as a factor so that nothing overflows, and all changes remain *normal* numbers? (c) Later, the largest change is $2^{2}$ for a short time. What happens, and how can a program choose the factor by itself?

10. A group of 1,000 numbers lies between -1 and 1, except for one, which is 10. (a) Compute the scale for 8-bit integers and the result for 0.1. How large is the relative error? (b) How large is it in E4M3? (c) Name two ways to repair the integer version.

11. A circuit adds up products of E4M3 numbers. (a) What are the smallest and the largest absolute value of a product, as powers of two, except 0? (b) How many bits does a fixed-point register need so that it can add up 4,096 products *without any rounding*? (c) What are the advantages and the price of this, compared with a sum in binary32?

12. A team works on a library that calculates the average temperature of measurements. A missing value is a NaN. Someone adds `-ffast-math` and reports: "8 times as fast, and all tests pass." Name three risks, and propose a way to get most of the speed without them.

<details><summary>Answers</summary>

1. `1 10000101 11101110...`: negative, E = 133, exponent 6. $1.1110111_2 \times 2^6 = 1111011.1_2$, so the value is -123.5. $0.15625 = 0.00101_2 = 1.01_2 \times 2^{-3}$, so E = 124 and the pattern is `0 01111100 0100...` = `0x3E200000`.

2. 100.25 and 33,554,432 = $2^{25}$. The next `float` after $2^{25}$ is 4 larger, so 33,554,433 is not one. 0.2 and 1/3 do not end in binary.

3. Negative patterns have the sign bit set: `0xBF800000`, `0x80000000` (this is -0), and then the positive ones in the order of the integers: `0x00000001`, `0x3F7FFFFF`, `0x3F800001`, `0x7F7FFFFF`.

4. `0x4120` is $1.0100000_2 \times 2^3$ = 10, and `0x3F99` is $1.0011001_2 \times 2^0$ = 1.1953125. Shifted by 3 places, the second is $`0.0010011\,001_2 \times 2^3`$. The sum is $`1.0110011\,001_2 \times 2^3`$. The dropped `001` is less than half, so round down: E = 130, T = `0110011`, which is `0x4133` = 11.1875.

5. The exponent field is 130 + 127 - 127 = 130. The significands are 160 and 153, and the product is 24,480. Divided by $2^{14}$ that is below 2, so no shift is needed. Keep the upper 8 of 15 bits: 24,480 / 128 = 191.25, which rounds to 191 = $10111111_2$. T = `0111111`, and the pattern is `0x413F` = 11.9375.

6. It never stops. After ten additions `x` is 1.00000012, not 1, and it keeps growing until 0.1 is absorbed. Count with an integer: `for (int i = 0; i < 10; i++) step(i * 0.1f);`.

7. For `{NaN, 3, 5}` it returns NaN: `best` starts as NaN, and `v[i] > best` is always false. For `{3, NaN, 5}` it returns 5: `NaN > 3` is false, so the NaN is skipped, and 5 > 3 is true. The result should not depend on the position, so the function needs a decision about NaN, for example a test with `isnan`.

8. A bfloat16 multiplier needs 64 one-bit products instead of 576, so many more fit on a chip, and training tolerates the low precision. A sum of many products is different. bfloat16 has 8 significant bits, so 256 + 1 is already 256: the sum would stop growing. binary32 reaches that point only at $2^{24}$.

9. (a) The smallest binary16 number is $2^{-24}$, so everything below about half of it, from $2^{-30}$ to $2^{-25}$, becomes 0. (b) The smallest normal number is $2^{-14}$, so the factor must be at least $2^{16}$. The largest number is 65,504, just below $2^{16}$, so $2^{-3}$ times the factor may be at most $2^{15}$. That gives $2^{16}$, $2^{17}$, and $2^{18}$. (c) $2^2 \times 2^{16} = 2^{18}$ is infinity. The program checks the results for infinity or NaN. If there is one, it skips this step and halves the factor. If all goes well for, say, 2,000 steps, it doubles it. From $2^{16}$, it takes three halvings here, to $2^{13}$. During that time the smallest changes, now $2^{-17}$, are subnormal and lose precision.

10. (a) $s$ = 10 / 127 = 0.0787. 0.1 becomes 1, which stands for 0.0787, an error of 21%. (b) 0.1 = $1.6 \times 2^{-4}$, stored as $1.625 \times 2^{-4}$ = 0.1016, an error of 1.6%. (c) Limit the range to, say, -1 to 1, and accept a large error for the one outlier. Or use smaller groups with a scale for each, so that only one group suffers. Or store the outliers separately.

11. (a) $(2^{-9})^2 = 2^{-18}$, and $448^2 = 200{,}704$, just below $2^{18}$. (b) 18 places after the point and 18 before it. 4,096 = $2^{12}$ products add 12 bits, and the sign one more: 18 + 18 + 12 + 1 = 49. (c) The result is exact and does not depend on the order, so several circuits can share the work and always get the same answer. An integer adder is also simpler and faster than one for floating point. The price is a wide register and a shifter that puts each product into the right place. For binary16, such a register would need about 80 bits plus the bits for the number of products, and for binary32 more than 550. So it only pays off for small formats.

12. The test for NaN disappears, so one missing value makes the average NaN or nonsense. The tests pass because none contains a missing value. Results change with the compiler and the machine, since the order of the sum is free. And when the library is loaded, it may change the treatment of subnormal numbers in the whole program of the customer. Better: write 8 or 16 partial sums by hand, or allow only reordering in this one function. Replace missing values by 0 and count them, without a branch. Keep the normal options for the rest. Add tests with NaN, and compare the result with an exact sum.

If you missed question 1, reread Section 5.2. For 2 and 6, reread 5.4 and 5.7; for 3, 5.2; for 4 and 5, 5.6; for 7, 5.3; and for 8, 5.5 and 5.6. For 9 to 12, reread 5.3, 5.5, and 5.8.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| fixed point, floating point | 定點數、浮點數 | ulp | 最低位單位 |
| significand, exponent | 有效數、指數 | rounding to nearest, ties to even | 就近捨入、平手取偶 |
| normalized | 正規化 | absorption | 吸收 |
| sign, exponent, fraction field | 符號、指數、小數欄位 | guard, round, sticky bit | 保護位、捨入位、黏滯位 |
| bias | 偏移值 | associative | 結合律 |
| hidden bit | 隱藏位 | fused multiply-add | 融合乘加 |
| subnormal number | 次正規數 | soft float | 軟體浮點 |
| gradual underflow | 漸進式下溢 | flag | 旗標 |
| infinity, NaN | 無限大、非數 | | |
| quantization | 量化 | loss scaling | 損失縮放 |

## References

1. David A. Patterson and John L. Hennessy, *Computer Organization and Design: The Hardware/Software Interface*, RISC-V Edition, 2nd ed., Morgan Kaufmann, 2021. Section 3.5, "Floating Point", pp. 208–233. The description of addition with guard, round, and sticky bits follows it.
2. IEEE Std 754-2019, *IEEE Standard for Floating-Point Arithmetic*, IEEE, 2019. Clause 3.4, "Binary interchange format encodings", p. 19; Clause 4.3, "Rounding-direction attributes", p. 27; Clause 6, "Infinity, NaNs, and sign bit", p. 48; Clause 7, "Exceptions and default exception handling", p. 51. The standard calls an event that sets a flag an "exception".
3. RISC-V International, *The RISC-V Instruction Set Manual, Volume I: Unprivileged Architecture*, version 20260120, 2026. Chapter 21, "'F' Extension for Single-Precision Floating-Point", pp. 112–121, for the registers, `fcsr`, and conversions; Chapter 25, "'BF16' Extensions for BFloat16-precision Floating-Point", pp. 132–144.
4. ISO/IEC 9899:2024, *Programming Languages: C* (C23), cited from the draft N3220. Clause 6.3.1.4, "Real floating and integer": conversions between floating and integer types.
5. David Goldberg, "What Every Computer Scientist Should Know About Floating-Point Arithmetic", *ACM Computing Surveys* 23(1), 1991, pp. 5–48. [doi:10.1145/103162.103163](https://doi.org/10.1145/103162.103163). The classic next step. Chapter 6 continues with error analysis.
6. Paulius Micikevicius and others, ["Mixed Precision Training"](https://arxiv.org/abs/1710.03740), *ICLR 2018*. Worth reading in full. By engineers of companies that sell such chips.
7. Paulius Micikevicius and others, ["FP8 Formats for Deep Learning"](https://arxiv.org/abs/2209.05433), arXiv:2209.05433, 2022. Worth reading in full. By engineers of companies that sell such chips.
8. Mark Horowitz, "1.1 Computing's Energy Problem (and What We Can Do About It)", *ISSCC 2014*, pp. 10–14. [doi:10.1109/isscc.2014.6757323](https://doi.org/10.1109/isscc.2014.6757323). The source of the energy numbers (see Chapter 1).
9. Robert Skeel, "Roundoff Error and the Patriot Missile", *SIAM News* 25(4), 1992, p. 11. Skeel's explanation.
10. U.S. General Accounting Office, [*Patriot Missile Defense: Software Problem Led to System Failure at Dhahran, Saudi Arabia*](https://www.gao.gov/products/imtec-92-26), GAO/IMTEC-92-26, 1992. The report on the Patriot battery.
11. Shibo Wang and Pankaj Kanwar, ["BFloat16: The secret to high performance on Cloud TPUs"](https://cloud.google.com/blog/products/ai-machine-learning/bfloat16-the-secret-to-high-performance-on-cloud-tpus), Google Cloud blog, August 23, 2019. The reasons for bfloat16.
12. Brendan Dolan-Gavitt, ["Someone's Been Messing With My Subnormals!"](https://moyix.blogspot.com/2022/09/someones-been-messing-with-my-subnormals.html), 2022. The story of the Python program.
