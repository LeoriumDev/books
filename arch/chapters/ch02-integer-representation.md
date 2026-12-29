# Chapter 2. Integer representation

A register of an RV32 processor holds 32 bits, and nothing in it says what they mean. The same 32 bits can be the number 4,294,967,276 or the number -20. The difference lies in the instruction that uses them, and in C the type of a variable decides which instruction that is. This chapter explains how bits stand for whole numbers, what goes wrong when a number needs more bits than it has, and which rules C applies when types are mixed. Many real bugs, some of them security holes, come from exactly these rules.

By the end of the chapter you should be able to:

- convert numbers between decimal, binary, and hexadecimal on paper;
- read a bit pattern as an unsigned and as a two's complement number, and negate it;
- widen and narrow a number, and say when its value survives;
- use shifts and masks to take a value apart, and know which shifts C leaves undefined;
- tell whether an addition overflowed, and check for it in C before it happens;
- predict what C does when signed and unsigned values, or short and long ones, meet.

You need Chapter 1, in particular its idea that the same 32 bits can be an instruction or a number.

## 2.1 Binary and hexadecimal

### Place value

In the decimal number 507, the 5 stands for 5 × 100, the 0 for 0 × 10, and the 7 for 7 × 1. Each place is worth ten times the place to its right. **Binary** numbers work the same way with two digits, 0 and 1, and each place is worth twice the place to its right: 1, 2, 4, 8, 16, and so on. A binary digit is a **bit**, and eight bits make a **byte**. The bit with the largest place value is the **most significant bit**, and it is written on the left. The one worth 1 is the **least significant bit**.

Bits are numbered from the right, starting at 0, so that bit $i$ is worth $2^i$. To read a binary number, add the place values that have a 1.

<figure>
<img src="../figures/fig2-1.svg" width="620" alt="The byte 1011 0110. The place values 128, 64, 32, 16, 8, 4, 2, 1 stand above the bits. The ones add up to 128 + 32 + 16 + 4 + 2 = 182. The left four bits are the hexadecimal digit B and the right four are 6.">
<figcaption><b>Figure 2.1</b> The byte <code>1011 0110</code>. Adding the place values of its ones gives 182. Each group of four bits is one hexadecimal digit.</figcaption>
</figure>

To go from decimal to binary, take out the largest place value that fits, and repeat with what is left. For 200: 128 fits and leaves 72, 64 fits and leaves 8, and 8 fits and leaves 0. So 200 is 128 + 64 + 8, or `1100 1000`.

### Hexadecimal

Long rows of bits are hard to read and to copy. **Hexadecimal** numbers have 16 digits, 0 to 9 and then A to F for the values 10 to 15. Because $16 = 2^4$, one hexadecimal digit stands for exactly four bits, and a number can be translated digit by digit without any arithmetic.

**Table 2.1** The sixteen hexadecimal digits.

| hex | binary | hex | binary | hex | binary | hex | binary |
|---|---|---|---|---|---|---|---|
| 0 | `0000` | 4 | `0100` | 8 | `1000` | C | `1100` |
| 1 | `0001` | 5 | `0101` | 9 | `1001` | D | `1101` |
| 2 | `0010` | 6 | `0110` | A | `1010` | E | `1110` |
| 3 | `0011` | 7 | `0111` | B | `1011` | F | `1111` |

Group the bits in fours *from the right*, and add zeros on the left if the last group is short. `1100 1000` becomes C8. In C, the prefix `0x` marks a hexadecimal constant and, since C23, `0b` marks a binary one. So `200`, `0xC8`, and `0b11001000` are three ways to write the same number. Capital and small letters mean the same. Two hexadecimal digits make a byte, and eight make a 32-bit word.

To read a hexadecimal number in decimal, use place values again. They are now 1, 16, 256, 4096, and so on: `0x2F` is 2 × 16 + 15 = 47.

### Powers of two

With $n$ bits there are $2^n$ different patterns, because each additional bit doubles the number of choices. One fact makes large powers easy to estimate: $2^{10} = 1024$, which is close to a thousand. So $2^{20}$ is about a million, $2^{30}$ is about a billion, and $2^{32} = 2^2 \times 2^{30}$ is about 4 billion.

Memory sizes are powers of two, and they have their own prefixes: 1 KiB is $2^{10}$ bytes, 1 MiB is $2^{20}$, and 1 GiB is $2^{30}$. An address of 32 bits can therefore name $2^{32}$ bytes, which is 4 GiB. That is all the memory that a program on RV32 can address.

### Check yourself

1. Write 90 in binary and in hexadecimal.
2. What is `0x1FFC` + 4, in hexadecimal?
3. How many address bits does a memory of 64 KiB need?

<details><summary>Answers</summary>

1. 90 = 64 + 16 + 8 + 2, so `0101 1010`, which is `0x5A`.
2. `0x2000`. C + 4 is 16, which writes 0 and carries 1. The carry then turns each F into 0 and the 1 into 2.
3. 64 KiB is $2^6 \times 2^{10} = 2^{16}$ bytes, so 16 bits.

</details>

## 2.2 Unsigned integers

Reading a pattern by its place values gives an **unsigned** number, one that cannot be negative. With $n$ bits the smallest is 0 and the largest, with every bit 1, is $2^n - 1$: 255 for 8 bits, 65,535 for 16, and 4,294,967,295 for 32. The header `<stdint.h>` gives these types names that state their width: `uint8_t`, `uint16_t`, and `uint32_t`.

Binary addition works like decimal addition on paper, from right to left, with a carry whenever a column reaches 2 instead of 10. Here is 182 + 92 in 8 bits:

```text
  carry  1 1111 100
           1011 0110     182
         + 0101 1100      92
         -----------
         1 0001 0010     274 = 256 + 18
```

The sum needs nine bits. An 8-bit register keeps the lower eight, `0001 0010`, which is 18, and the carry out of the last column is lost. The result is too small by exactly 256. This is **wraparound**, and it works like the odometer of an old car, which goes from 999999 back to 000000. An $n$-bit unsigned result is always the true result plus or minus a multiple of $2^n$.

Subtraction wraps in the other direction. In C:

```c
uint32_t big = 4294967295;            /* 2^32 - 1, the largest uint32_t */
printf("%u\n", (unsigned)(big + 1));
printf("%u\n", 3u - 5u);
```

prints

```text
0
4294967294

```

The `u` after a constant makes it `unsigned`. A type in parentheses in front of a value, as in `(unsigned)x`, is a **cast**: it converts the value to that type. Here it only gives `printf` the type that `%u` expects.

The first result is one step past the largest number. The second is 3 - 5 = -2, plus $2^{32}$. The C standard promises this behavior for every unsigned type of at least the width of `int`, so it is not an error, and hash functions and checksums rely on it. It is an error when you did not expect it. An unsigned number is *never* less than 0, so a loop that counts down with the condition `i >= 0` never ends if `i` is unsigned.

### Check yourself

1. What are 250 + 10 and 10 - 20 in a `uint8_t`?
2. You add two `uint32_t` values and get a sum that is smaller than one of them. What happened?

<details><summary>Answers</summary>

1. 260 - 256 = 4, and -10 + 256 = 246.
2. The sum wrapped around. The converse holds too: if the sum is not smaller than `a`, it did not wrap. This is the standard check for unsigned addition.

</details>

## 2.3 Negative integers

### Four proposals

Bits have no minus sign, so some patterns must be given negative values. People have used several rules. Suppose that a byte should store -20.

**Table 2.2** Four ways to store -20 in 8 bits. The number 20 is `0001 0100`.

| rule | how -20 is formed | pattern | used today for |
|---|---|---|---|
| **sign-magnitude** | the first bit is the sign, the rest is 20 | `1001 0100` | the sign of floating-point numbers |
| **ones' complement** | flip every bit of 20 | `1110 1011` | the checksum of Internet packets |
| **bias** | store the number plus 127 | `0110 1011` | the exponent of floating-point numbers |
| **two's complement** | give the first bit a negative place value | `1110 1100` | integers, on practically every current processor |

The first two rules are easy for people and awkward for hardware. Each has two patterns for zero, +0 and -0, and sign-magnitude needs a separate method for adding numbers whose signs differ. The third puts the patterns in the order of their values, which makes comparing easy, but the sum of two stored numbers contains the 127 twice. Chapter 5 returns to the two rules that floating point uses. For integers, two's complement won, and C23 no longer allows anything else.

### Two's complement

A **two's complement** number uses the ordinary place values with one change: the most significant bit counts *negatively*. In 8 bits it is worth -128 instead of 128.

<figure>
<img src="../figures/fig2-2.svg" width="620" alt="The byte 1110 1100 with the place values -128, 64, 32, 16, 8, 4, 2, 1. The ones add up to -128 + 64 + 32 + 8 + 4 = -20.">
<figcaption><b>Figure 2.2</b> The byte <code>1110 1100</code> in two's complement. Read as unsigned, the same byte is 236, which is 256 more.</figcaption>
</figure>

The other seven bits together are worth at most 127, which is not enough to cancel -128. So a number is negative exactly when its most significant bit is 1, and that bit is called the **sign bit**. Unlike in sign-magnitude, though, it is part of the value and not a separate mark.

Changing the place value of one bit from $+2^{n-1}$ to $-2^{n-1}$ lowers the value by $2^n$. This gives the quickest way to read a pattern whose sign bit is 1: read it as unsigned and subtract $2^n$. For the byte above, 236 - 256 = -20.

The smallest value has only the sign bit set, and the largest has every other bit set.

**Table 2.3** The ranges. `INT_MIN` and `INT_MAX` in `<limits.h>` are the limits of `int`.

| type | smallest | largest |
|---|---|---|
| $n$ bits, two's complement | $-2^{n-1}$ | $2^{n-1} - 1$ |
| `int8_t` | -128 | 127 |
| `int16_t` | -32,768 | 32,767 |
| `int32_t`, and `int` on RV32 and on your computer | -2,147,483,648 | 2,147,483,647 |

There is one more negative number than there are positive ones, because zero takes a pattern whose sign bit is 0.

### Negation

To negate a number, flip all its bits and add 1. For 20:

```text
0001 0100      20
1110 1011      flip
1110 1100      add 1:  -20
```

The reason is short. A number plus its flipped copy has a 1 in every column, and the pattern of all ones is -128 + 127 = -1. So *x* + flipped(*x*) = -1, and therefore flipped(*x*) + 1 = -*x*. The same two steps turn -20 back into 20.

One number has no partner. Flipping `1000 0000`, which is -128, gives `0111 1111`, and adding 1 gives `1000 0000` again. The answer should be 128, and an 8-bit number cannot be 128. For 32 bits the exception is `INT_MIN`.

### One adder for both

Figure 2.3 shows why two's complement is so convenient. Put the sixteen 4-bit patterns in a circle, in counting order. Adding 1 is one step clockwise, whatever the numbers mean. The unsigned and the signed readings agree on half of the circle and differ by 16 on the other half, and 16 is one full turn.

<figure>
<img src="../figures/fig2-3.svg" width="620" alt="The sixteen 4-bit patterns in a circle, clockwise from 0000 at the top. Outside, their two's complement values: 0 to 7 down the right side, then -8 to -1 up the left side. Inside, their unsigned values 0 to 15. Between 7 and -8 the signed values jump, and between 15 and 0 the unsigned values jump.">
<figcaption><b>Figure 2.3</b> The 4-bit patterns, with their signed values outside and their unsigned values inside. Shaded patterns are negative when read as signed.</figcaption>
</figure>

Hardware therefore needs only one adder. It adds two patterns, drops the carry out of the last column, and the result is right for both readings as long as it fits. RISC-V has a single `add` instruction, not one for each kind of number. Subtraction needs no new circuit either: *a* - *b* is *a* + flipped(*b*) + 1. For 7 - 10 in 8 bits, that is `0000 0111` + `1111 0101` + 1 = `1111 1101`, which is -3.

### Check yourself

1. Read `0xB4` as an unsigned byte and as a two's complement byte.
2. Write -45 as a byte in hexadecimal.
3. Which 32-bit pattern is -1? Which is `INT_MIN`?

<details><summary>Answers</summary>

1. 11 × 16 + 4 = 180, and 180 - 256 = -76.
2. 45 is `0010 1101`. Flipped it is `1101 0010`, and adding 1 gives `1101 0011`, or `0xD3`. Another way: 256 - 45 = 211 = `0xD3`.
3. `0xFFFFFFFF` and `0x80000000`.

</details>

## 2.4 Changes of width

### Extension

A byte loaded from memory has 8 bits, and the register that receives it has 32. The 24 new bits must be filled so that the number stays the same, and the right filler depends on how the byte is read.

- For an unsigned number, fill with 0. This is **zero extension**. New places that hold 0 add nothing.
- For a two's complement number, fill with copies of the sign bit. This is **sign extension**.

<figure>
<img src="../figures/fig2-4.svg" width="620" alt="The byte 1001 1100 widened to 16 bits in two ways. Zero extension puts eight zeros in front: 0x009C, 156. Sign extension puts eight copies of the first bit, 1, in front: 0xFF9C, -100.">
<figcaption><b>Figure 2.4</b> The byte <code>0x9C</code> widened to 16 bits. It is 156 when read as unsigned and -100 when read as signed, and each extension keeps one of the two.</figcaption>
</figure>

Copying a sign bit of 0 clearly changes nothing. To see why copying a 1 is also right, widen by a single bit. The old sign bit was worth -128. In nine bits, that place is worth +128 and the new one is worth -256, and -256 + 128 = -128. Every further bit repeats the argument.

RISC-V has a load instruction for each case: `lb` (load byte) sign-extends, and `lbu` (load byte unsigned) zero-extends. In C the type chooses:

```c
int8_t  s = -100;                     /* the byte 0x9c */
uint8_t u = 156;                      /* the byte 0x9c */
int a = s, b = u;                     /* both are widened to 32 bits */
printf("0x%08x %d\n", (unsigned)a, a);
printf("0x%08x %d\n", (unsigned)b, b);
```

```text
0xffffff9c -100
0x0000009c 156

```

Both variables hold the byte `9c`. They differ only in their types, and that is enough to make two different integers of them.

<div class="side">
**Plain `char`.** C lets each platform decide whether `char` is signed. It is unsigned on RISC-V and signed on Macs and on x86 machines, so a `char` holding `0xff` becomes 255 on one and -1 on the other. For small numbers, write `int8_t` or `uint8_t`.
</div>

### Truncation

Going the other way, **truncation** keeps the lower bits and drops the rest. The value survives only if it fits in the smaller type. Take 300, which is `0x12C`. A `uint8_t` keeps `0x2C`, which is 44. And 200 is `0xC8`, so an `int8_t` made from it holds 200 - 256 = -56. (For a signed target, the standard leaves the result to the compiler, and GCC and Clang keep the lower bits.)

C does this without a warning by default when you assign an `int` to a smaller type. In 1996 the first Ariane 5 rocket broke up less than a minute after launch. Its guidance software had converted a number to a 16-bit integer in which it did not fit, and the engineers had concluded beforehand that this could not happen.

### Check yourself

1. Sign-extend and zero-extend `0xA5` to 32 bits, and give both values in decimal.
2. A signed number has been truncated from 32 bits to 8. Which test tells you whether its value survived?

<details><summary>Answers</summary>

1. `0xFFFFFFA5` = 165 - 256 = -91, and `0x000000A5` = 165.
2. Sign-extend the byte back to 32 bits and compare with the original: `(int8_t)x == x`. They are equal exactly when the 24 dropped bits were all copies of the new sign bit.

</details>

## 2.5 Shifts and masks

### Three shifts

A **shift** moves all bits of a number left or right by some number of places. Bits that move past the end are lost. What fills the empty places distinguishes the three kinds.

<figure>
<img src="../figures/fig2-5.svg" width="620" alt="The byte 1001 0110 shifted by 2. Left: 0101 1000. Logical right: 0010 0101. Arithmetic right: 1110 0101, where the two new bits copy the old first bit.">
<figcaption><b>Figure 2.5</b> The byte <code>0x96</code> shifted by 2 places. The shaded bits are new. Only the arithmetic shift copies the sign bit.</figcaption>
</figure>

A **left shift** fills with zeros. Moving every bit up one place doubles its value, so `x << k` is $x \times 2^k$, as long as no important bit falls off the left end.

A right shift divides by $2^k$. The **logical right shift** fills with zeros, which is correct for unsigned numbers: `0x96` is 150, and 150 / 4 is 37 with the remainder dropped, `0x25`. For signed numbers, zeros would destroy the sign. The **arithmetic right shift** fills with copies of the sign bit: read as signed, `0x96` is -106, and the result, `0xE5`, is -27.

That last result needs a closer look, because -106 / 4 is -26.5. An arithmetic shift rounds *down*, toward the smaller number. Division in C rounds *toward zero*. The two agree for positive numbers and differ for negative ones that do not divide evenly:

```c
int x = -7;
printf("%d %d\n", x / 2, x >> 1);
printf("%d %d\n", x % 2, x & 1);
```

```text
-3 -4
-1 1

```

The second line shows a related trap. In C, the remainder of a negative number is negative or zero, so `x % 2 == 1` does not find all odd numbers. Use `x % 2 != 0`.

### Shifts in C

C uses `<<` and `>>` and lets the type choose. For an unsigned `x`, `x >> k` is a logical shift. For a signed one, GCC and Clang use an arithmetic shift, although the standard leaves the result for negative numbers to the compiler. Some shifts are **undefined behavior**: the standard places no requirement at all on what the program then does.

- The shift count must be at least 0 and *less than the width*. For a 32-bit `x`, `x << 32` is undefined, and it does not have to be 0. A RISC-V shift instruction uses only the lowest five bits of the count, so there a shift by 32 becomes a shift by 0.
- Shifting a negative signed number left is undefined, and so is shifting a 1 into the sign bit. Write `1u << 31`, not `1 << 31`.

Both have the same remedy: do bit manipulation on unsigned types, and keep the count in range.

### Masks

The operators `&` (AND), `|` (OR), `^` (XOR), and `~` (NOT) work on each pair of bits separately.

**Table 2.4** The operators on single bits. NOT has one operand. It turns 0 into 1 and 1 into 0.

| *a* | *b* | *a* `&` *b* | *a* <code>&#124;</code> *b* | *a* `^` *b* |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 | 1 |
| 1 | 0 | 0 | 1 | 1 |
| 1 | 1 | 1 | 1 | 0 |

Read the table with *b* as something you choose. AND with 0 clears a bit, and AND with 1 leaves it alone. OR with 1 sets a bit. XOR with 1 flips it. A value chosen in order to select certain bits is a **mask**.

**Table 2.5** What a mask *m* does. The example is `x = 0xE3`, `1110 0011`.

| to do this to the bits marked by *m* | write | example |
|---|---|---|
| keep them and clear the others | `x & m` | `0xE3 & 0x0F` is `0x03` |
| set them | <code>x &#124; m</code> | <code>0xE3 &#124; 0x0C</code> is `0xEF` |
| flip them | `x ^ m` | `0xE3 ^ 0xFF` is `0x1C` |
| clear them | `x & ~m` | `0xE3 & ~0x03` is `0xE0` |

A shift and a mask together take a field out of a word. In Chapter 1, an instruction stored the number of its destination register in bits 11 to 7. To read it, shift those bits to the right end and keep five of them. The mask for the lowest *k* bits is `(1u << k) - 1`, and for *k* = 5 that is `0x1F`.

<figure>
<img src="../figures/fig2-6.svg" width="620" alt="The 32 bits of 0x00C5A503 with bits 11 to 7, 01010, marked. After a shift right by 7 they are at the right end. After an AND with 0x1F only they remain: 10.">
<figcaption><b>Figure 2.6</b> <code>(0x00C5A503 &gt;&gt; 7) &amp; 0x1F</code>. The instruction is <code>lw a0,12(a1)</code>, and the result, 10, is the number of register <code>a0</code>.</figcaption>
</figure>

If the field holds a signed number, it must also be sign-extended, and two shifts do both jobs: first left, until the top bit of the field is bit 31, and then arithmetic right. The constant 12 of this instruction already sits in the top 12 bits, so it needs only the second: `(int32_t)x >> 20` moves it to the right end and copies its sign on the way.

Be careful with precedence. In C, `==` binds more tightly than `&`, so `x & 1 == 0` means `x & (1 == 0)`, which is always 0. Put parentheses around every mask operation.

### Check yourself

1. `int x = -20;` What are `x >> 3` and `x / 8`?
2. Write an expression for bits 11 to 4 of a `uint32_t x`. What is it for `x = 0xABCD`?
3. Write an expression that sets bit 31 of a `uint32_t x`.

<details><summary>Answers</summary>

1. -20 / 8 is -2.5. The shift rounds down to -3, and the division rounds toward zero to -2.
2. `(x >> 4) & 0xFF`, which is `0xBC`. Those eight bits are the middle two hexadecimal digits.
3. `x | (1u << 31)`. Without the `u`, the shift would move a 1 into the sign bit of an `int`.

</details>

## 2.6 Overflow

### Two meanings of "does not fit"

A result **overflows** when it lies outside the range of its type. One addition of two patterns has two readings, so there are two separate questions. Does the unsigned result fit? Does the signed result fit?

**Table 2.6** Four additions in 8 bits. Each cell shows the sum in one reading and what the 8 bits hold.

| patterns | result | unsigned | signed |
|---|---|---|---|
| `0x14 + 0x1E` | `0x32` | 20 + 30 = 50, right | 20 + 30 = 50, right |
| `0x64 + 0x32` | `0x96` | 100 + 50 = 150, right | 100 + 50 gives -106, **wrong** |
| `0xC8 + 0x64` | `0x2C` | 200 + 100 gives 44, **wrong** | -56 + 100 = 44, right |
| `0x90 + 0x90` | `0x20` | 144 + 144 gives 32, **wrong** | -112 + -112 gives 32, **wrong** |

All four combinations occur, so one question does not answer the other. The rules are:

- **Unsigned** addition overflows when there is a carry out of the last column. In C, for two values of type `uint32_t` or `unsigned`, that shows as `a + b < a`. (Section 2.7 explains why narrower types behave differently.)
- **Signed** addition overflows when both operands have the same sign and the result has the other sign. Two numbers of different signs can never overflow, because the sum lies between them.

The circle of Figure 2.3 shows both. To add a positive number, walk clockwise, and to add a negative one, walk counterclockwise. A sum overflows when the walk crosses the dashed line at which that reading jumps.

<div class="side">
**A date for signed overflow.** Many older systems store the time as the number of seconds since January 1, 1970, in a signed 32-bit integer. The largest value, 2,147,483,647, is reached on January 19, 2038, at 03:14:07 UTC. One second later, such a clock shows a date in 1901.
</div>

### Signed overflow in C

For unsigned types, C defines the wrapped result. For signed types, overflow is undefined behavior. The hardware wraps in both cases, but the compiler may assume that a correct program never overflows a signed number, and it may optimize with that assumption. This function was meant to detect the problem:

```c
/* wrong: tries to notice the overflow after it happened (b >= 0) */
bool overflows_bad(int a, int b) { return b >= 0 && a + b < a; }
```

Mathematically, *a* + *b* is never less than *a* when *b* is at least 0. If overflow cannot happen, the function always returns false, and that is exactly how GCC compiles it for RV32 with `-O2`:

```text
li  a0,0
ret
```

The test is gone. On an Arm Mac, `overflows_bad(INT_MAX, 1)` returned 1 when compiled with Clang at `-O0` and 0 at `-O2`. A program that changes its behavior with the optimization level usually contains undefined behavior.

The remedy is to ask *before* adding, with an expression that cannot overflow itself:

```c
bool overflows(int a, int b) {
    if (b >= 0) return a > INT_MAX - b;   /* INT_MAX - b cannot overflow here */
    else        return a < INT_MIN - b;   /* and neither can this */
}
```

C23 also has a function for it. After `#include <stdckdint.h>`, the call `ckd_add(&r, a, b)` stores the wrapped sum in `r` and returns true if it overflowed. (`&r` hands over the address of `r`, so that the call can write into it. Chapter 3 explains this.) GCC and Clang have offered the same as `__builtin_add_overflow` for years.

While testing, let the compiler look for you. A program built with `-fsanitize=undefined` reports each signed overflow and each bad shift, with its line number.

Subtraction and multiplication overflow too. So do two operations that look harmless: `-x` for `x = INT_MIN`, and the division `INT_MIN / -1`. Both should give 2,147,483,648, which does not fit.

### Check yourself

1. In 8 bits, add `0x70` and `0x20`, and then `0xFF` and `0x01`. Which overflow as unsigned, and which as signed?
2. Someone checks a subtraction with `return overflows(a, -b);`. For which `b` is that wrong?

<details><summary>Answers</summary>

1. `0x70 + 0x20` = `0x90`. Unsigned, 112 + 32 = 144 is right. Signed, two positive numbers gave a negative one, so it overflowed. `0xFF + 0x01` = `0x00` with a carry. It overflows as unsigned (255 + 1), and as signed it is -1 + 1 = 0, which is right.
2. For `b = INT_MIN`, because `-b` itself overflows. The subtraction needs its own check, which the lab asks for.

</details>

## 2.7 Mixed types in C

Before an operator such as `+` or `<` works on two numbers, C may convert them. It does so silently, by two rules.

**Rule 1, integer promotion.** Any type narrower than `int` becomes `int` before it takes part in arithmetic. All values of `int8_t`, `uint8_t`, `int16_t`, and `uint16_t` fit in an `int`, so no value changes.

**Rule 2, conversion to a common type.** If the operands still differ, the smaller type is converted to the larger one. If one is `int` and the other is `unsigned int`, the `int` becomes *unsigned*. The bits stay the same, and a negative number turns into a very large one.

```c
unsigned zero = 0;
printf("%d\n", -1 < zero);            /* int with unsigned */

uint8_t a = 200, b = 100;
uint8_t c = a + b;
printf("%d %d\n", a + b, c);          /* the sum is an int; c keeps 8 bits */
```

```text
0
300 44

```

The first line says that -1 is *not* less than 0. By Rule 2, -1 became 4,294,967,295. In the second line, Rule 1 made 200 + 100 an `int`, so the sum is 300. Only the assignment to the 8-bit `c` truncated it to 44.

### Bugs from conversions

A length is a typical victim. Suppose a program receives a message whose first bytes state its length, and it checks that length before copying:

```c
void receive(int len) {
    if (len > 64) return;          /* too long for the buffer */
    copy_bytes(len);               /* void copy_bytes(unsigned n) */
}
```

An attacker sends the length -5. It is not greater than 64, so the check lets it pass. The call then converts it to `unsigned`, and the program copies 4,294,967,291 bytes. The check must also reject `len < 0`, or `len` must be unsigned from the start.

Rule 1 has its own trap. For a `uint8_t b` that holds `0x80`, the expression `b << 24` first promotes `b` to a signed `int`. The shift then moves a 1 into the sign bit, which is undefined. Convert first: `(uint32_t)b << 24`. Code that assembles a word from single bytes needs this every time.

The options `-Wall -Wextra` make GCC and Clang warn about comparisons of signed with unsigned variables. As a habit, use signed types for quantities that are compared and subtracted, use unsigned types for bit patterns, and do not mix them in one expression.

### Check yourself

1. `uint8_t x = 0x0F;` What are `~x` and `(uint8_t)~x`?
2. `int a[5]` has 5 elements, and `unsigned n = 0;`. The loop `for (unsigned i = 0; i < n - 1; i++)` should run once for each pair of neighbors. What does it do?

<details><summary>Answers</summary>

1. `x` is promoted to the `int` 15 first, so `~x` flips 32 bits and gives -16, `0xFFFFFFF0`. The cast keeps the lower byte, `0xF0`.
2. `n - 1` is unsigned and wraps to 4,294,967,295. The loop runs far past the end of the array instead of not at all. Write `i + 1 < n`, which is false at once.

</details>

## 2.8 Compiled code for integers

A register has no type. When the compiler translates C, the types disappear, and all that is left of them is the choice of instructions. Table 2.7 compares the two. A final `u` in the name of a RISC-V instruction means "unsigned".

**Table 2.7** The same C with signed and with unsigned types, compiled by GCC for RV32 at `-O2`.

| operation | signed | unsigned | why they differ |
|---|---|---|---|
| `a + b` | `add` | `add` | they do not: one adder serves both |
| load an `int8_t` or `uint8_t` | `lb` | `lbu` | sign or zero extension |
| `a >> 3` | `srai` | `srli` | arithmetic or logical shift |
| `a < b` | `slt` | `sltu` | `0xFFFFFFFF` is -1 or 4,294,967,295 |
| `a / b` | `div` | `divu` | the operands have different values |

`slt` means "set if less than": it writes 1 or 0 into a register. The conditional branches of Chapter 9 come in the same two forms.

Division by a constant power of two shows the rounding rule of Section 2.5 at work. The unsigned `a / 8` is a single `srli a0,a0,3`. The signed version needs four instructions, because a plain shift would round in the wrong direction:

```text
srai a5,a0,31    # a5 = -1 if a is negative, otherwise 0
andi a5,a5,7     # a5 = 7 if a is negative, otherwise 0
add  a0,a5,a0    # add 7 to a negative number
srai a0,a0,3     # now rounding down gives the right answer
```

For -20, the shift alone gives -3. With the correction, (-20 + 7) >> 3 is -13 >> 3 = -2, which is what C requires.

RISC-V has no carry bit and no overflow bit. A program that needs them computes them from the result. For an unsigned sum, one `sltu` answers whether it is smaller than an operand. For a signed one, GCC compiles the answer of `ckd_add(&r, a, b)` into a comparison of two facts:

```text
add  a5,a0,a1    # the wrapped sum
slt  a5,a5,a0    # is the sum less than a?
slti a1,a1,0     # is b negative?
sub  a0,a1,a5    # the answers must agree
snez a0,a0       # 1 if they do not: overflow
```

Adding a negative `b` must make the sum smaller, and adding any other `b` must not. If the two answers differ, the sum wrapped.

### Check yourself

1. A function takes an `int` and compiles to `srai a5,a0,31`, `andi a5,a5,15`, `add a0,a5,a0`, `srai a0,a0,4`. What does it compute?
2. `a0` holds `0xFFFFFFFF` and `a1` holds 1. What do `slt a0,a0,a1` and `sltu a0,a0,a1` write?

<details><summary>Answers</summary>

1. `a / 16`, rounded toward zero. The correction is 15 and the shift is 4.
2. `slt` writes 1, since -1 < 1. `sltu` writes 0, since 4,294,967,295 is not less than 1.

</details>

## 2.9 Integers in large programs

### Clocks that wrap around

A counter that is increased all the time reaches its end some day. A 32-bit counter of milliseconds wraps after $2^{32}$ ms, about 49.7 days. In 2015, the American aviation authority ordered the owners of Boeing 787 airplanes to switch their power off and on regularly. If all four generator controllers had run for 248 days, a counter in their software would overflow, and the airplane could lose its electrical power. The report does not name the type. But a signed 32-bit counter with 100 steps per second ends after exactly 248.6 days.

Wrapping itself is not the error. The comparison is. Suppose that something should happen when the clock passes `limit`:

```c
int late_bad(uint32_t now, uint32_t limit)  { return now > limit; }
int late(uint32_t now, uint32_t limit)      { return (int32_t)(now - limit) > 0; }
```

Let `limit` be `0xFFFFFFF0`, shortly before the end. 116 ms later, the clock has wrapped and shows 100. `late_bad` compares 100 with a huge number and says no, for the next 49 days. `late` calculates the *distance* first. As Section 2.2 showed, the unsigned difference is right even across the end, here 116. Read as a signed number, it is positive if `now` is after `limit` and negative if it is before. This works as long as the two are less than half the range apart, 24.9 days. Linux compares its clock in this way, and the TCP protocol its byte numbers.

### The price of checks

Why does C not simply report every overflow? Look at two loops on our Mac. One adds up an array. The other follows a chain of indexes, where each step must wait for the one before.

**Table 2.8** Cycles per element, Clang at `-O2`.

| | no checks | every signed operation checked |
|---|---|---|
| sum of an array | 0.12 | 1.00 |
| a chain of indexes | 4.0 | 4.0 |

In the second loop, the check is free. The processor has units to spare, and the branch is never taken. In the first, it costs a factor of 8. The check itself is not the reason. Without checks, the compiler uses instructions that add several numbers at once, and a check after each single addition forbids that. We can test this. If we forbid such instructions with `-fno-vectorize` and leave out the checks, the loop also takes 1.00 cycles. In 2012, Will Dietz and others checked a whole collection of programs with such a tool. They became between 0% and 191% slower, 44% on average. Compilers have improved since then, but the spread remains.

The assumption "signed numbers do not overflow" also makes other code faster. On a 64-bit machine, `a[i + 1]` with an `int i` takes three instructions on RISC-V:

```text
slli a1,a1,2      # 4 * i
add  a0,a0,a1
lw   a0,4(a0)     # the + 1 is in the offset
```

With `unsigned i`, it takes five. `i + 1` might wrap to 0, so the compiler must calculate it separately in 32 bits.

### Rules in other places

The same paper looked at twelve well-known test programs. In eight of them, numbers really wrapped around, in more than 200 places, and most of this was intended, for example in hash functions. Some of these places used unsigned numbers, which is allowed, and others signed ones, which is undefined. The authors also tested well-known open-source programs, and reported undefined overflows in SQLite, PostgreSQL, and GCC itself. Such a tool only sees overflows that happen with the inputs it is given.

So each language and each project needs a rule:

- C: undefined for signed, wrapping for unsigned.
- Java and Go: always wrapping. No surprise from the compiler, but errors stay silent.
- Rust: the program stops in a test build and wraps in the final one, unless you choose otherwise.
- Swift: the program stops, also in the final build. For intended wrapping there are separate operators, such as `&+`.
- Python: integers grow as needed. Nothing overflows, but each number is an object in memory.

Linux is written in C but is compiled with `-fno-strict-overflow`, so that signed numbers wrap. Its developers prefer a slightly slower kernel to one in which the compiler removes a check.

### Small numbers in few bytes

Many numbers in a file or a message are small, but use 4 or 8 bytes. A **varint** stores 7 bits in each byte, the lowest first. The top bit says whether another byte follows. 300 is `10 0101100` in binary, so its bytes are `AC 02`. Google's message format Protocol Buffers uses this for most integers.

Negative numbers are a problem, since -1 has all bits set and needs the longest form. The trick is called *zigzag*. It gives 0, -1, 1, -2, 2 the numbers 0, 1, 2, 3, 4:

```c
int put_varint(uint8_t *to, uint32_t x) {       /* returns the number of bytes */
    int n = 0;
    while (x >= 128) { to[n++] = (uint8_t)(x | 128); x >>= 7; }
    to[n++] = (uint8_t)x;
    return n;
}
uint32_t zigzag(int32_t x) { return (uint32_t)x << 1 ^ (uint32_t)(x >> 31); }
```

`x >> 31` is 0 or all ones (Section 2.5), and XOR with all ones flips the bits. The price of a varint is speed. The reader does not know where the next number begins before it has looked at this one. So formats that must be read very fast use fixed sizes, or put all lengths together at the start.

### Check yourself

1. A 16-bit counter counts milliseconds. When does it wrap, and which distances can `late` still judge with 16-bit types?
2. Give the varint of 127, of 128, and of zigzag(-3).

<details><summary>Answers</summary>

1. After 65.5 s. Distances up to 32.7 s.
2. `7F`. `80 01`. zigzag(-3) = 5, so `05`.

</details>

## Summary

- Bit $i$ is worth $2^i$. One hexadecimal digit is four bits, and $n$ bits have $2^n$ patterns.
- Unsigned arithmetic wraps around: the result is off by a multiple of $2^n$.
- In two's complement, the most significant bit is worth $-2^{n-1}$. The range is $-2^{n-1}$ to $2^{n-1} - 1$. To negate, flip all bits and add 1.
- The same adder serves signed and unsigned numbers. Loads, right shifts, comparisons, and divisions need two versions.
- Widening copies the sign bit for signed types and fills with zeros for unsigned types. Narrowing keeps the lower bits.
- An arithmetic right shift rounds down, and C's division rounds toward zero. Shift counts must be less than the width.
- Signed overflow is undefined behavior in C. Test for it before the operation, or use `ckd_add`.
- In C, types narrower than `int` become `int`, and `int` meeting `unsigned` becomes unsigned.
- To compare times that can wrap around, look at the sign of their difference.
- Overflow checks are nearly free in some loops and cost a factor of 8 in others, because they prevent vector instructions.

This chapter leaves out decimal digits stored in 4 bits each, and arithmetic with numbers longer than a register, which Chapter 11 needs for multiplication.

## Lab 2: Extension, shifts, and overflow checks

**Goal.** Predict seven results on paper, then write six short functions in `lab.c` that do by hand what the hardware does with a sign bit. **Time:** about 45 minutes. **Files:** [lab-02.zip](https://leorium.com/arch/downloads/lab-02.zip). Unpack it, and open a terminal in its folder. This command builds your code and runs the tests:

```bash
sh run.sh
```

At the start, 2 of the 18 checks pass. The program is built with a checker for undefined behavior. If an operation of yours overflows or shifts too far, the program stops and names the line.

**Part 1. On paper (10 minutes).** Work out the seven values described in `predict.h` and enter them there.

**Part 2. `field` and `sign_extend` (15 minutes).** `field(x, hi, lo)` returns bits `hi` to `lo` of a word. `sign_extend(x, bits)` reads the lowest `bits` bits of a word as a signed number. *Hint:* a mask such as `(1u << k) - 1` fails when `k` is 32. Two shifts, first left and then right, need no mask at all.

**Part 3. `shift_right_arith` and `div_pow2` (10 minutes).** Build an arithmetic right shift out of a logical one, and a division by $2^n$ that rounds toward zero. *Hint:* for the first, think about which mask has ones in its top `n` bits, and what happens when `n` is 0. For the second, read the four instructions in Section 2.8 again.

**Part 4. `add_fits` and `sub_fits` (10 minutes).** Say whether a sum and a difference fit in 32 bits, without any overflow in your own code. The limits are called `INT32_MIN` and `INT32_MAX`, and `lab.h` already includes them. Do not use a 64-bit type or a built-in function.

**Questions to answer afterward.** (a) Why do the tests of `sub_fits` include `INT32_MIN` as the second operand? (b) `sign_extend(x, 8)` compiles to two shifts. Which kinds, and by how many places? (c) Would `div_pow2` still be correct if you added $2^n - 1$ to positive numbers as well?

<details><summary>Solution and answers (open after trying)</summary>

```c
#include "lab.h"

uint32_t field(uint32_t x, int hi, int lo) {
    x = x << (31 - hi);                    /* push out the bits above hi */
    return x >> (31 - hi + lo);            /* and the bits below lo      */
}

int32_t sign_extend(uint32_t x, int bits) {
    int32_t top = (int32_t)(x << (32 - bits));   /* the sign bit is now bit 31 */
    return top >> (32 - bits);                   /* shift it back, copying it  */
}

int32_t shift_right_arith(int32_t x, int n) {
    uint32_t r = (uint32_t)x >> n;
    if (x < 0 && n > 0)
        r |= 0xffffffffu << (32 - n);      /* n ones at the left end */
    return (int32_t)r;
}

int32_t div_pow2(int32_t x, int n) {
    if (x < 0)
        x += (1 << n) - 1;                 /* so that rounding down reaches the integer above */
    return x >> n;
}

bool add_fits(int32_t a, int32_t b) {
    if (b >= 0) return a <= INT32_MAX - b;
    else        return a >= INT32_MIN - b;
}

bool sub_fits(int32_t a, int32_t b) {
    if (b >= 0) return a >= INT32_MIN + b;
    else        return a <= INT32_MAX + b;
}

```

Part 1: 180 and -76; `0xd3`; `0xffb4`; 100 + 50 = 150, which reads as -106; -77 / 4 is -19.25, so the shift gives -20 and the division gives -19.

(a) The shortcut `add_fits(a, -b)` fails for it, because `-INT32_MIN` overflows. (b) `slli a0,a0,24` and `srai a0,a0,24`. The first moves the byte's sign bit to bit 31, and the second copies it back down. (c) No. For example, 1 / 4 would become (1 + 3) >> 2 = 1.

</details>

## Quiz 2

Allow 60 minutes, on paper, without a compiler. `int` has 32 bits. Questions 9 to 12 are of the kind that a graduate course asks.

1. Write `0x2F5` in decimal and 1000 in hexadecimal. How many address bits does a memory of 16 GiB need?

2. Read the byte `0xC5` as unsigned, as two's complement, and as sign-magnitude.

3. The byte at some address is `0x8F`. What does `a0` hold, in hexadecimal and in decimal, after `lb` loads it, and after `lbu` loads it? For the value loaded by `lb`, what does `srai a0,a0,4` give, and what would C's division by 16 give?

4. What does this program print?

    ```c
    int main(void) {
        int8_t  a = 100;
        uint8_t b = 200;
        int8_t  c = a + a;
        uint8_t d = b + b;
        printf("%d %d %d\n", c, d, a + b);
        printf("%d\n", c < 5u);
        return 0;
    }
    ```

5. This function should add up `n` numbers from the last to the first. Find the bug, say what happens, and write a correct loop. Your loop should also work for `n` = 0.

    ```c
    int sum_down(const int a[], unsigned n) {
        int sum = 0;
        for (unsigned i = n - 1; i >= 0; i--)
            sum += a[i];
        return sum;
    }
    ```

6. The instruction `0xFFC5A503` is a load word. Its destination register is in bits 11 to 7, and its signed 12-bit constant is in bits 31 to 20. Write a C expression for each, with `uint32_t x` holding the instruction, and give both values.

7. Carry out these additions in 8 bits. For each, give the result in hexadecimal and say whether it overflows as unsigned and as signed: (a) `0x7A + 0x0B`, (b) `0xF0 + 0x20`, (c) `0x9C + 0x9C`.

8. A search in a sorted array computes the middle of two positions as `int mid = (lo + hi) / 2;`. Both positions are valid and not negative. When does this fail? Give a version that never does.

9. A sensor reports its time in `uint16_t` ticks of 10 ms. The program calculates `int gap = now - before;` with two `uint16_t` variables. (a) What is `gap` if `before` = 65,530 and `now` = 4? Why does the subtraction not wrap as expected? (b) Repair it. (c) The sensor is sometimes off for 15 minutes. Can the program find the length of the pause? What do you need?

10. A sound sample is an `int16_t`. A program mixes two sounds by adding their samples. (a) What do you get for 30,000 + 10,000 if the result is stored in an `int16_t`? Why does this sound terrible? (b) Compare three repairs: limit the sum to the range (*saturate*), divide each sample by 2 before adding, or keep sums in 32 bits and scale at the end. Consider quality, speed, and mixing 50 sounds.

11. A company has 5 million lines of C. Someone proposes to build everything with overflow checks that stop the program. Use the numbers of Section 2.9 to argue for or against it, and propose a plan. The code includes a video encoder, a web server, and a hash function.

12. A message holds a list of 32-bit numbers. You can store each in 4 bytes or as a varint. (a) A share *p* of the numbers is below 128, and all others are random 32-bit numbers, which almost always need 5 bytes (count them all as 5). From which *p* is the varint smaller? (b) The numbers are -1 or -2 in 30% of cases. What happens without zigzag? (c) The numbers are the increasing positions of a word in a text, such as 100,000, 100,040, 100,100. Find a much better way.

<details><summary>Answers</summary>

1. 2 × 256 + 15 × 16 + 5 = 757. 1000 = 512 + 256 + 128 + 64 + 32 + 8 = `0011 1110 1000` = `0x3E8`. 16 GiB is $2^4 \times 2^{30} = 2^{34}$ bytes, so 34 bits.

2. 12 × 16 + 5 = 197. 197 - 256 = -59. The sign is 1 and the other seven bits, `100 0101`, are 69, so -69.

3. After `lb`: `0xFFFFFF8F`, which is 143 - 256 = -113. After `lbu`: `0x0000008F`, 143. `srai` gives `0xFFFFFFF8` = -8, because -113 / 16 is about -7.06 and the shift rounds down. C's division gives -7.

4. `-56 144 300`, then `0`. `a + a` is 200, which an `int8_t` stores as 200 - 256. `b + b` is 400, and 400 - 256 = 144. `a + b` is an `int`, so nothing is lost. In the comparison, `c` becomes unsigned, and -56 becomes 4,294,967,240, which is not less than 5.

5. `i >= 0` is always true for an unsigned `i`. After `i` = 0, `i--` wraps to 4,294,967,295, and `a[i]` reads outside the array. A correct version counts from `n` down to 1:

    ```c
    int sum_down(const int a[], unsigned n) {
        int sum = 0;
        for (unsigned i = n; i > 0; i--)
            sum += a[i - 1];
        return sum;
    }
    ```

6. `(x >> 7) & 0x1F` is 10, register `a0`. `(int32_t)x >> 20` is -4: the top 12 bits are `0xFFC`, and 4092 - 4096 = -4. With `x >> 20` alone, the shift would be logical, and the result 4092. The instruction is `lw a0,-4(a1)`.

7. (a) `0x85`. Unsigned, 122 + 11 = 133 is right. Signed, two positive numbers gave -123, so it overflows. (b) `0x10` with a carry. Unsigned, 240 + 32 = 272 overflows. Signed, -16 + 32 = 16 is right. (c) `0x38` with a carry. It overflows as unsigned, 156 + 156 = 312, and as signed, since -100 + -100 = -200 is below -128 and two negative numbers gave 56.

8. It fails when `lo + hi` is larger than 2,147,483,647, for example for 1,500,000,000 and 2,000,000,000. That is signed overflow, which is undefined, and the wrapped sum would give a negative position. `lo + (hi - lo) / 2` is safe, because `hi - lo` is never larger than `hi`. This bug stayed in the Java standard library for about nine years.

9. (a) -65,526. Both operands are promoted to `int` before the subtraction, so the calculation is done in 32 bits and does not wrap. (b) `uint16_t gap = (uint16_t)(now - before);` gives 10, which is 100 ms. (c) No. The counter wraps every 655 s, about 11 minutes. A pause of 15 minutes looks like one of 4. You need a wider counter or a second, slower clock, for example the arrival time of the message.

10. (a) 40,000 - 65,536 = -25,536. A loud positive value becomes a loud negative one. The jump is heard as a crack. (b) Saturating keeps the error small: 32,767 instead of 40,000. It distorts only the loudest places, and processors for signals have an instruction for it. Dividing never overflows, but makes everything quieter and loses the lowest bit of each sample, and for 50 sounds you would have to divide by 50. With 32 bits, 50 sounds need at most 50 × 32,768 = 1.6 million, which fits easily. Then one step at the end scales and saturates. This is the best quality. It needs more memory for the sums, and vector instructions handle only half as many numbers at once.

11. Against doing it everywhere: loops that a compiler can vectorize may become many times slower (8 times in our example), and a video encoder consists of such loops. If the hash function calculates with signed numbers, it wraps on purpose and would stop at once. With unsigned numbers, wrapping is allowed, and this check does not touch it. For it: in code that waits for memory or the network, the check costs almost nothing, and the web server is the part that strangers can attack. A plan: first use the checks in all tests, which costs nothing in production, and repair what they find. Mark intended wrapping by using unsigned types. Then keep the checks on in the final web server, measure, and leave them off in the encoder's inner loops, where the ranges are checked once before the loop. A stop is also a failure, so the server must restart quickly.

12. (a) $p + 5(1 - p) < 4$ gives $p > 1/4$. (b) Each of them takes 5 bytes, since the upper bits are all 1. With zigzag, one byte. (In Protocol Buffers, a negative `int32` even takes 10 bytes, because it is first extended to 64 bits.) (c) Store the differences: 100,000, 40, 60. Except for the first, almost all fit into one byte. Search engines store their lists like this.

If you missed question 1, reread Section 2.1. For 2, reread 2.3; for 3, 2.4 and 2.5; for 4, 2.4 and 2.7; for 5, 2.2; for 6, 2.5; and for 7 and 8, 2.6. For 9 to 12, reread 2.6, 2.7, and 2.9.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| bit, byte | 位元、位元組 | sign bit | 符號位元 |
| binary, hexadecimal | 二進位、十六進位 | zero extension, sign extension | 零延伸、符號延伸 |
| most, least significant bit | 最高、最低有效位元 | truncation | 截斷 |
| unsigned, signed | 無號、有號 | logical, arithmetic shift | 邏輯、算術移位 |
| wraparound | 繞回 | mask | 遮罩 |
| sign-magnitude | 符號大小表示法 | overflow, carry | 溢位、進位 |
| ones' complement | 一補數 | undefined behavior | 未定義行為 |
| two's complement | 二補數 | integer promotion | 整數提升 |
| bias | 偏移表示法 | conversion, cast | 轉換、強制轉型 |
| saturate | 飽和 | varint | 可變長度整數 |

## References

1. Sarah L. Harris and David Harris, *Digital Design and Computer Architecture: RISC-V Edition*, Morgan Kaufmann, 2022. Section 1.4, "Number Systems", pp. 7–17: place values, number formats, and overflow in hardware.
2. David A. Patterson and John L. Hennessy, *Computer Organization and Design: The Hardware/Software Interface*, RISC-V Edition, 2nd ed., Morgan Kaufmann, 2021. Section 2.4, "Signed and Unsigned Numbers", pp. 80–87; Section 3.2, "Addition and Subtraction", pp. 190–193. Place values, the comparison of number formats, and overflow in hardware.
3. ISO/IEC 9899:2024, *Programming Languages: C* (C23), cited from the draft N3220. Clauses 6.2.6.2, "Integer types" (two's complement as the only signed format); 6.3.1.1, "Boolean, characters, and integers" (integer promotion); 6.3.1.3, "Signed and unsigned integers" (conversions); 6.3.1.8, "Usual arithmetic conversions"; 6.4.4.2, "Integer constants" (binary constants); 6.5.1, "General" (overflow as undefined behavior); 6.5.6, "Multiplicative operators" (remainders and rounding toward zero); 6.5.8, "Bitwise shift operators"; 7.20.1, "Checked Integer Operation Type-generic Macros" (`ckd_add`).
4. RISC-V International, *The RISC-V Instruction Set Manual, Volume I: Unprivileged Architecture*, version 20260120, 2026. Section 2.4, "Integer Computational Instructions", pp. 27–30: arithmetic ignores overflow, shift amounts have five bits on RV32, and the signed overflow test that ends Section 2.8 of this chapter.
5. R. Braden, D. Borman, and C. Partridge, [RFC 1071, "Computing the Internet Checksum"](https://www.rfc-editor.org/rfc/rfc1071), 1988. Defines the ones' complement checksum.
6. Will Dietz, Peng Li, John Regehr, and Vikram Adve, "Understanding Integer Overflow in C/C++", *ICSE 2012*, pp. 760–770. [doi:10.1109/icse.2012.6227142](https://doi.org/10.1109/icse.2012.6227142). Worth reading in full.
7. J. L. Lions (chairman), ["Ariane 5 Flight 501 Failure: Report by the Inquiry Board"](https://esamultimedia.esa.int/docs/esa-x-1819eng.pdf), Paris, July 19, 1996. The cause of the Ariane 5 failure.
8. Joshua Bloch, ["Extra, Extra - Read All About It: Nearly All Binary Searches and Mergesorts are Broken"](https://research.google/blog/extra-extra-read-all-about-it-nearly-all-binary-searches-and-mergesorts-are-broken/), Google Research blog, June 2, 2006. The search bug.
9. Federal Aviation Administration, [Airworthiness Directive 2015-09-07](https://www.govinfo.gov/content/pkg/FR-2015-05-01/html/2015-10066.htm), *Federal Register*, May 1, 2015. The order about the Boeing 787. New software replaced it in 2018 ([Federal Register, October 16, 2018](https://www.govinfo.gov/content/pkg/FR-2018-10-16/html/2018-22152.htm)).
10. Protocol Buffers documentation, ["Encoding"](https://protobuf.dev/programming-guides/encoding/). The format of varints.
