# Chapter 21. Fast arithmetic hardware

In the lab of a school, one builds an adder and a multiplier and is proud that they are right. In a company, the question begins there: can it be twice as fast, at half the area, with a third of the energy? The units for arithmetic are among the most carefully optimized circuits of all. A chip for language models contains tens of thousands of them, and each saved gate is saved tens of thousands of times.

Chapter 18 showed fast adders. This chapter builds everything else from them: multiplication, division, and floating point. All numbers for area, delay, and energy were measured with the open 130 nm cells of Chapter 25.

By the end of this chapter, you can:

- add many numbers without waiting for a carry, and build a fast multiplier from this
- explain how a divider guesses digits, and how five missing table entries cost Intel 475 million dollars
- divide with multiplications, and get the last bit right
- follow two floating-point numbers through an adder, a multiplier, and an FMA unit
- compare number formats by what they cost in silicon
- say how one makes sure that such a circuit is right

You need Chapters 5, 6, 11, 18, 19, and 20.

## 21.1 Many numbers, one carry

### Do not add, only compress

A multiplier of 32 bits must add 32 rows. With the fastest adder, each addition still takes about 6 steps for the carry (Section 18.4). Even with the additions arranged as a tree, there are 5 levels of them.

The trick is to *postpone the carry*. A full adder takes three bits of the same column and gives two: a sum bit and a carry. Put one in each column, and do *not* connect them. Three numbers go in, and two come out:

```text
  a      0101 1101
  b      0011 0110
  c      0110 1011
  sum    0000 0000      a ^ b ^ c
  carry 0111 1111 0     at least two of three, moved one to the left
```

No column waits for another one. The time is that of a single full adder, for 8 bits or for 800. This is a **carry-save adder**. It is no real addition: the result is still two numbers. But three became two.

With many rows, one takes them in groups of three, all at the same time. 32 rows become 22, then 15, 10, 7, 5, 4, 3, and 2: eight steps. Only then comes *one* real addition. This is a **Wallace tree** (Christopher Wallace, 1964). Luigi Dadda showed in 1965 that one needs fewer adders if one compresses as *late* as possible: in each step, only as much as is needed to reach the next number of the series 2, 3, 4, 6, 9, 13, 19, 28, 42. The number of steps is the same.

<figure>
<img src="../figures/fig21-1.svg" width="700" alt="Eight rows of dots are compressed in groups of three: to six, four, three, and two rows. A normal adder makes one number of the last two.">
<figcaption><b>Figure 21.1</b> Eight rows become two in four steps. Every group of three takes the time of one full adder.</figcaption>
</figure>

### Fewer rows

The second idea is to have fewer rows from the start. In base 4, a digit of `b` is 0, 1, 2, or 3. There are then only 16 rows for 32 bits. 0, *a*, and 2*a* are free (a shift). But 3*a* needs an addition.

So one uses other digits: -2, -1, 0, 1, 2. The 3 becomes 4 - 1: the digit is -1, and the next one is 1 larger. This sounds like a carry again. The beautiful part is that it never runs further. Each digit can be read directly from three bits, the two of its own place and the upper bit of the place below:

| bits | 000 | 001 | 010 | 011 | 100 | 101 | 110 | 111 |
|---|---|---|---|---|---|---|---|---|
| digit | 0 | 1 | 1 | 2 | -2 | -1 | -1 | 0 |

*Example:* b = 30 = 011110. With a 0 behind it, the groups are 100, 111, 011 from the lowest one: -2, 0, 2. And 2 · 16 + 0 · 4 - 2 = 30. Figure 21.2 shows the groups. This is **Booth recoding** in base 4, after Andrew Booth (1951) and Orvin MacSorley (1961). A negative row is made by inverting it and adding 1 in its lowest place. That 1 is only one more bit in the tree. (The sign of a negative row would have to fill all places to the left. A small trick replaces these copies by one inverted bit and a constant: -*s* = (1 - *s*) - 1.)

<figure>
<img src="../figures/fig21-2.svg" width="680" alt="The bits 011110 of the number 30, with an additional 0 on the right. Three overlapping groups of three bits. The lowest group, 100, gives the digit -2, which counts 1 time. The middle group, 111, gives 0, which counts 4 times. The top group, 011, gives 2, which counts 16 times. The sum is 30.">
<figcaption><b>Figure 21.2</b> Booth recoding of 30. Three groups of three bits give the digits -2, 0, and 2, so three rows are enough in place of six.</figcaption>
</figure>

### What it brings

**Table 21.1** Multipliers for unsigned numbers, as fast as the tool could make them. Wires are not included. All multipliers of 8 bits were tested with all inputs, and the floating-point units of this chapter for binary32 with 20,000 pairs against the processor.

| size | design | area, µm² | delay, ns | energy, pJ |
|---|---|---|---|---|
| 8 × 8 | a ripple adder for each row | 2,524 | 3.5 | 6.5 |
| | tree | 2,202 | 2.0 | 2.9 |
| | Booth and tree | 2,342 | 2.3 | 4.9 |
| 16 × 16 | a ripple adder for each row | 10,391 | 8.3 | 68 |
| | tree | 8,323 | 3.7 | 13 |
| | Booth and tree | 7,742 | 3.8 | 19 |
| 32 × 32 | a ripple adder for each row | 42,720 | 17.5 | 720 |
| | tree | 33,802 | 6.0 | 64 |
| | Booth and tree | 27,235 | 6.4 | 82 |

Figure 21.3 draws the last three rows of the table.

<figure>
<img src="../figures/fig21-3.svg" width="680" alt="Three multipliers of 32 bits. Delay: rows 17.5 ns, tree 6.0, Booth and tree 6.4. Energy: rows 720 pJ, tree 64, Booth and tree 82. Area: rows 42,720 square micrometers, tree 33,802, Booth and tree 27,235.">
<figcaption><b>Figure 21.3</b> The three multipliers of 32 bits. The tree wins in delay and energy, and Booth in area.</figcaption>
</figure>

Three observations:

1. **The tree wins everything against the rows.** At 32 bits, it is three times as fast. The energy differs even more. In the rows, wrong intermediate values run through all later rows before the right ones arrive, and each change costs energy (glitches, Section 18.7). In the tree, all paths have nearly the same length. (Our simulation knows no wires, and it probably exaggerates this effect.)
2. **Booth is not simply better.** It saves a fifth of the area at 32 bits. But its first step costs as much time as the saved steps of the tree, and it causes glitches. At 8 bits, it is a loss.
3. **The area grows with the square of the width.** 8, 16, 32 bits: 2,202, 8,323, 33,802. Almost exactly a factor of 4 each time. Remember this for Section 21.5.

In real projects, one writes `a * b` in Verilog. The tool chooses the structure. Our tool, Yosys, gave 36,226 µm² and 6.5 ns for 32 bits, not better than a short Python program that writes a tree. Commercial tools come with libraries of prepared structures. So the task of an engineer is to know when the choice is bad, and to put registers in the right place.

### Check yourself

1. How many steps does a tree need for 16 rows? And for 17?
2. Recode 27 = 011011 in base 4 with digits from -2 to 2.
3. An FIR filter adds eight products. Why is it bad to write `a*b + c*d + …` with finished multipliers and adders?

<details><summary>Answers</summary>

1. 16, 11, 8, 6, 4, 3, 2: six. 17, 12, 8, 6, 4, 3, 2: six as well.
2. Groups from the lowest: 110 → -1, 101 → -1, 011 → 2. Check: 2 · 16 - 4 - 1 = 27.
3. Each finished multiplier ends with a real addition, and each adder contains one. Better: all rows of all products into one large tree, and a single real addition at the end.

</details>

## 21.2 Division digit by digit

### Guess with a rough look

Chapter 11 showed long division with one bit per step. In each step, one must know whether the remainder is at least as large as the divisor. This needs a complete subtraction, with the carry through all bits.

The way out is **redundancy**. Allow digits from -2 to 2 in base 4. If a digit was chosen a little too large, the remainder becomes negative, and the next digit is negative and repairs it. So it is enough to choose *roughly* right. For this, one looks only at the first few bits of the remainder and of the divisor. This is **SRT division**, named after Sweeney, Robertson, and Tocher, who found it independently in the late 1950s.

How rough may the look be? One step is $`p_{\text{new}} = 4\,(p - q d)`$. All later digits together can repair at most 2/4 + 2/16 + 2/64 + … of a unit, which is 2/3. So the remainder must always obey

```math
|p| \le \tfrac{8}{3}\, d
```

From this follows a range for each digit: *q* is allowed if *p* lies between $`(q - \tfrac23)\,d`$ and $`(q + \tfrac23)\,d`$. Neighboring ranges overlap by $\tfrac13 d$. Within the overlap, both digits are right. This is where the uncertainty may hide.

<figure>
<img src="../figures/fig21-4.svg" width="600" alt="The allowed digits over the divisor d from 1 to 2 and the remainder p from 0 to 5.33. The areas of the digits 0, 1, and 2 are bounded by lines through the origin. Neighbors overlap.">
<figcaption><b>Figure 21.4</b> Which digit is allowed for which remainder. The hatched areas belong to two digits. A table with rounded inputs works if each of its cells fits completely into the area of one digit.</figcaption>
</figure>

*Example:* the table sees *p* between 2.0 and 2.125, and *d* between 1.5 and 1.5625. Is 1 right for the whole cell? It is allowed up to 5/3 *d*. The worst corner is the largest *p* with the smallest *d*: 5/3 · 1.5 = 2.5, enough. Is 2 right, too? It is allowed from 4/3 *d*. The worst corner is the smallest *p* with the largest *d*: 4/3 · 1.5625 = 2.083, more than 2.0. So only 1 fits.

With 4 bits of the divisor behind the point and 3 bits of the remainder, there is a suitable digit for every cell. You will build this table in the lab.

And the remainder itself? It can stay in carry-save form, as two numbers. Then a step needs only a small adder for the first bits, the table, and a carry-save adder. This is short enough for one or two steps per cycle, with any width.

### An example

We calculate 1 / 1.6015625 = 0.62439. The table sees *p* rounded down to eighths, and *d* rounded down to sixteenths:

| step | *p* | the table sees | digit | sum so far |
|---|---|---|---|---|
| 1 | 1.00000 | 1.000 | 1 | 1 |
| 2 | -2.40625 | -2.500 | -2 | 1 - 2/4 = 0.5 |
| 3 | 3.18750 | 3.125 | 2 | 0.5 + 2/16 = 0.625 |
| 4 | -0.06250 | -0.125 | 0 | 0.625 |
| 5 | -0.25000 | -0.250 | 0 | 0.625 |
| 6 | -1.00000 | -1.000 | -1 | 0.625 - 1/1024 = 0.62402 |

The first digit 1 was much too large. The second one repaired it.

Figure 21.5 shows how the remainder moves.

<figure>
<img src="../figures/fig21-5.svg" width="680" alt="The remainder p in six steps: 1, -2.41, 3.19, -0.06, -0.25, -1. It stays between -4.27 and 4.27. The digits are 1, -2, 2, 0, 0, -1, and the sum comes closer to 0.62439: 1, 0.5, 0.625, 0.625, 0.625, 0.62402.">
<figcaption><b>Figure 21.5</b> The remainder <i>p</i> during 1 / 1.6015625. It jumps, but it never leaves the band of ±8/3 <i>d</i>. This is why the later digits can always repair the earlier ones.</figcaption>
</figure>

At the end, the digits with signs must become an ordinary binary number. That would be one more long subtraction. But one can keep two versions of the quotient from the start, *Q* and *Q* - 1 in the last place. Call the second one *M*. For a digit *q* ≥ 0, the new *Q* is the old *Q* with *q* appended. For *q* < 0, it is *M* with 4 + *q* appended. (*Q* = 5 and digit -1: 4 · 5 - 1 = 19 = 4 · 4 + 3.) The new *M* follows in the same way from *q* - 1. No carry ever runs.

### Five entries of the Pentium

Intel's Pentium of 1993 worked like this, with two bits per step, the remainder in carry-save form, and a table of 2,048 places. Five places at the upper edge of the allowed area should have contained 2. They contained 0. If the remainder came there, nothing was subtracted. The next remainder was too large for its register, lost its highest bits, and looked like an ordinary number. So the divider continued without noticing anything.

Intel's own people noticed it in 1994, and so did, independently, Thomas Nicely, a mathematician who added reciprocals of primes. He told others about it. The best-known example comes from Tim Coe:

$$\frac{4195835}{3145727} = 1.33382\dots$$

The Pentium gave 1.33373… Intel first offered new chips only to people who could show that they needed them. After weeks of bad press, it replaced them for everybody, and booked 475 million dollars.

What was the cause? Intel wrote of an error in a script that had lost five entries. In 2024, Ken Shirriff read the table from photographs of the chip. He found 16 missing entries, all along one line. That fits an error in the *calculation* of the border, not in copying. Eleven of the places can never be reached. The other five can.

### Why nobody saw it

Intel estimated one error in 9 billion random divisions of `double` numbers. The computer scientist Vaughan Pratt found out in 1995 why it is so rare, and where it is not. The divisor needs a special pattern, with six ones in a row, and the remainder must come very close to its limit many steps in a row. The first wrong digit appears in the ninth step at the earliest. But numbers *slightly below whole numbers*, such as 4.999999, fulfill both conditions far more often. In one of his tests with small whole numbers, each reduced by a millionth, one division in 400 was wrong. Such numbers are common in real programs, as results of small rounding errors. So "one in 9 billion" was true for random numbers, and misleading for users.

We repeated the experiment with the divider of this chapter's lab. We made the same five holes in two tables. Both tables were correct before. They differ only where two digits are allowed.

**Table 21.2** The same five holes in two correct tables, 50 million random divisions. Our divider keeps an exact remainder, and the Pentium's table saw a rounded one in carry-save form, so only the comparison between our two tables counts.

| where two digits are allowed, take | wrong quotients |
|---|---|
| the smaller one (-1 rather than 0) | 234,032, one in about 214 |
| the larger one (0 rather than -1) | none |

In the second table, the holes do no harm at all: we followed all possible remainders, and none ever comes to these five places. The reason lies at the other end of the table, among the *negative* remainders. If *p* is just below $-\tfrac13 d$, both -1 and 0 are right. With -1, the next remainder is 4 (*p* + *d*), almost $\tfrac83 d$: directly at the holes. With 0, it stays far away from them. Figure 21.6 shows both ways. *Whether a place can be reached depends on choices somewhere else in the table.* This is why it is so easy to be wrong about it. In the Pentium, the way to the holes existed, but it was very narrow, also because of the remainder in carry-save form.

<figure>
<img src="../figures/fig21-6.svg" width="680" alt="An axis for the remainder p divided by d, from -8/3 to 8/3, with the ranges of the five digits. The holes are at the right end, just below 8/3. If p is just below -1/3 d, the digits -1 and 0 are both right. Digit -1 leads to 8/3 d, directly to the holes. Digit 0 leads to -4/3 d, far away from them.">
<figcaption><b>Figure 21.6</b> The same remainder, two right digits. The choice -1 leads to the holes at the other end of the table, and the choice 0 does not.</figcaption>
</figure>

Pratt's conclusion is still worth remembering: testing all places that one believes to be reachable cannot find a reachable place that one wrongly believes to be unreachable. Intel's repair was simple. All unused places now contain 2, too.

### Check yourself

1. The remainder is p = 2.0, and d = 1.5. Which digits are allowed?
2. In base 2 with digits -1, 0, 1, how many bits of the remainder does one need, roughly: more or fewer? What is the price?

<details><summary>Answers</summary>

1. q = 1: from 0.5 to 2.5: yes. q = 2: from 2.0 to 4.0: yes, just. Both.
2. Fewer, since the ranges overlap more: each digit covers *d* on both sides. But it needs twice as many steps.

</details>

## 21.3 Division by multiplication

### Newton's step

If there is a fast multiplier with FMA anyway, one can use it. Look for *y* = 1/*b*. A guess *y* has the error *e* = 1 - *b* · *y*. Then

$$y_{\text{new}} = y + y \cdot e$$

is much better. The new error is exactly *e*². An error of $2^{-8}$ becomes $2^{-16}$, then $2^{-32}$. *The number of right bits doubles in each step.* This is **Newton's method**, here for division. The first guess comes from a small table. x86 has had an instruction for such a guess since 1999, `rcpps`, with about 12 right bits.

*Example:* b = 1.5, y = 0.7. e = 1 - 1.05 = -0.05. New: 0.7 - 0.035 = 0.665. Its error is 1 - 0.9975 = 0.0025 = 0.05².

Figure 21.7 compares this with a division that finds 2 bits per step.

<figure>
<img src="../figures/fig21-7.svg" width="680" alt="The number of right bits against the number of steps. With 2 bits per step, 24 bits need 12 steps, and 53 bits need 27. Newton starts with 8 right bits and has 16, 32, and 64 after one, two, and three steps.">
<figcaption><b>Figure 21.7</b> Right bits after each step, without rounding errors. The steps are not equally long: one step of Newton is two FMAs, one after the other, and a step with a digit takes one cycle or less.</figcaption>
</figure>

### The last bit

Now *q* = *a* · *y* is nearly right, but not always rounded correctly. The error can be one unit in the last place. IEEE 754 demands the correct result. Here, FMA does something that no other operation can. It calculates

$$r = a - b \cdot q$$

*exactly*. The product *b* · *q* has twice as many bits, but it is almost equal to *a*, so nearly all of them cancel. What remains fits into one number. The remainder says by how much *q* is wrong. The last step, *q* + *r* · *y*, again as an FMA, rounds only once. Peter Markstein of IBM showed in 1990 under which conditions the result is always right. The most important one: *y* must be the correctly *rounded* value of 1/*b*. Two steps of Newton nearly always give this, but not for some *b* just below 2, where a quotient comes closest to the middle between two numbers. We tried 4 billion of the hardest cases: a few thousand were wrong, all of them with *b* > 1.997. Real programs treat such numbers separately. In the lab, *b* ends at 1.99. The first processor with this method was IBM's POWER of the same year. Itanium had no division instruction for floating point at all: compilers wrote these steps into the program.

**Goldschmidt's method** is a relative: multiply numerator and denominator by the same factors, until the denominator is 1. If *b* is close to 1, the factor is 2 - *b*. *Example:* 1.2 / 0.9. The factor 1.1 gives 1.32 / 0.99, and then 1.01 gives 1.3332 / 0.9999. The two multiplications per step do not depend on each other and can run at the same time. But errors add up, since it does not look at the original numbers again. Newton's step does, and repairs them. AMD's Athlon of 1999 used Goldschmidt's method.

**Square roots** work like division, with both families. Digit by digit, the thing to subtract is not a fixed *d*, but grows with the root found so far, so one unit can do both. With multiplications, one improves a guess for 1/√*b* and multiplies by *b* at the end.

### Which one?

| | SRT | Newton, Goldschmidt |
|---|---|---|
| own hardware | a table, a few adders | a small table, and time on the FMA unit |
| time | grows with the number of bits | grows with its logarithm |
| energy | low | high: 5 to 10 large multiplications |
| the last bit | the remainder is known | an additional exact step |

Processors with one division unit per core mostly choose SRT today, often with several digits per cycle. The FMA units remain free for more frequent work. Graphics processors and vector units often choose Newton: they have many multipliers and do not want a divider next to each one.

### Check yourself

1. A guess is right to 7 bits. How many steps to 24 bits? To 53?
2. Why is it a bad idea to calculate `a / b` as `a * (1 / b)` in a program, even if both operations are rounded correctly?

<details><summary>Answers</summary>

1. 14, 28: two steps. 56: three steps (in theory; rounding errors take a little of it).
2. Two roundings. The result is wrong in the last place in a noticeable part of all cases. For example, 5 / 5 is always 1, but `x * (1 / x)` is not always 1. (Section 6.4)

</details>

## 21.4 Floating point in hardware

### A multiplier

For floating point, multiplication is the simple case. The fractions are multiplied, the exponents are added. Two fractions of 24 bits, both between 1 and 2, give a product between 1 and 4. So it is shifted by at most one place. Then it is rounded, with the guard bit and the sticky bit of Section 5.6. The multiplier takes almost all the area.

### An adder

Addition is the difficult case. Look at the way of the bits:

1. **Compare** the exponents and exchange the numbers, so that the larger one is on top.
2. **Align:** shift the smaller one to the right, by up to 26 places. Collect what falls out in the sticky bit.
3. **Add or subtract.**
4. **Normalize:** if leading digits have canceled, shift to the left, by up to 24 places. For this, count the zeros in front.
5. **Round.** This can cause one more carry.

*Example* with 4 bits: 1.101 · 2³ - 1.011 · 2¹, which is 13 - 2.75. The smaller number moves by two places: 0.01011. Three more bits are kept (guard, round, sticky):

```text
  1.101 000
- 0.010 110
  1.010 010     the guard bit is 0: round down
```

The result is 1.010 · 2³ = 10. The exact one is 10.25, and the neighbors are 10 and 11.

These are five slow things in a row: a subtraction, a long shift, an addition, a count with another long shift, and an addition. Two ideas shorten this:

**Two ways.** The two long shifts are never both needed. If the exponents differ by more than 1, at most one leading place can cancel, so there is no long shift to the left. If they differ by 0 or 1, there is no long shift to the right. So one builds two ways: a *near* one for subtractions with exponents that differ by at most 1, and a *far* one for everything else. One lets both calculate and chooses at the end. The time falls by one long shift. The area grows.

<figure>
<img src="../figures/fig21-8.svg" width="640" alt="Two ways through a floating-point adder. Far way: long shift to the right, add, shift by at most one, round. Near way: shift by at most one, subtract while the zeros are estimated, long shift to the left. The exponents choose.">
<figcaption><b>Figure 21.8</b> An adder with two ways. No way contains two long shifts.</figcaption>
</figure>

**Guess the zeros.** The number of leading zeros of *A* - *B* can be estimated from the bits of *A* and *B* directly, while the subtraction is still running. The estimate is wrong by at most one place, and that is easily repaired. It is called **leading-zero anticipation**. (We do not show the circuit.)

### FMA

The unit for *a* · *b* + *c* looks like a multiplier with an adder behind it. But it must not round in between. So *c* is shifted to its place *while* the multiplication is running, and enters the carry-save tree as one more row. Then comes a single addition of about 74 bits (for binary32), a long shift, and one rounding.

An FMA unit can do everything: an addition is *a* · 1 + *c*, a multiplication *a* · *b* + 0 (a zero with the sign of the product, or -1 · 0 would become +0). So many processors build only FMA units. The price is that an addition then takes as long as an FMA, 4 cycles for example, where a separate adder needs 2 or 3. Large cores from Intel have therefore had separate adders again since 2021.

Subnormal numbers (Section 5.3) disturb all of this, since their hidden bit is 0. Early designs called a program for help, which cost more than 100 cycles. Today, most of them handle subnormals in hardware, with a few additional gates and at most a small delay.

### Check yourself

1. Why can the long shift to the left only be needed if the exponents differ by at most 1?
2. An FMA gets *c* much larger than *a* · *b*. Which bits of the product still matter?

<details><summary>Answers</summary>

1. If the smaller number has been shifted by two or more places, it is less than half of the smallest value that the larger one can have. The difference is then more than half of it: at most one leading zero.
2. Only whether something of it is not 0, and its sign: the sticky bit. It decides ties, and which neighbor is right for other rounding modes.

</details>

## 21.5 The price of a format

### The same operation in six formats

**Table 21.3** Units for different formats, all with the same goal of 6 ns

| format | bits of the fraction, with the hidden one | multiply: area | energy, pJ | add: area | energy, pJ |
|---|---|---|---|---|---|
| binary32 | 24 | 21,992 | 52 | 7,901 | 19 |
| binary16 | 11 | 4,862 | 10.5 | 3,538 | 9.9 |
| bfloat16 | 8 | 2,928 | 5.6 | 3,376 | 6.0 |
| FP8 (E4M3) | 4 | 751 | 1.1 | 1,578 | 3.7 |
| int32 (lower half) | | 17,770 | 41 | 998 | 1.3 |
| int8 | | 2,567 | 4.0 | 228 | 0.3 |

(The two units for binary32 did not reach the goal: 8.8 and 9.2 ns. The adder for bfloat16 missed it by a hair. They have no pipeline registers. Infinity, NaN, and subnormal numbers are not handled, so real units are somewhat larger.)

Figure 21.9 shows the areas.

<figure>
<img src="../figures/fig21-9.svg" width="680" alt="Squares whose area is the area on the chip. binary32: multiplier 21,992, adder 7,901. binary16: multiplier 4,862, adder 3,538. bfloat16: multiplier 2,928, adder 3,376. FP8: multiplier 751, adder 1,578. int32: multiplier 17,770, adder 998. int8: multiplier 2,567, adder 228. All in square micrometers.">
<figcaption><b>Figure 21.9</b> The areas of Table 21.3 as squares. From left to right, the multipliers of the floating-point formats shrink much faster than the adders.</figcaption>
</figure>

Read this table slowly. It explains much of what has happened in chips for artificial intelligence in the last ten years.

- **Multiplication falls with the square of the fraction.** From binary32 to bfloat16: a factor of 7.5. The fraction shrank by a factor of 3, and 3² = 9. The exponent costs almost nothing.
- **bfloat16 is cheaper than binary16,** although both have 16 bits: 3 fewer bits in the fraction, 3 more in the exponent. And it has the range of binary32. This is why it was chosen for training.
- **For small formats, the *addition* is the expensive part.** Its shifters do not shrink so quickly. For FP8, the adder is more than twice as large as the multiplier. And an FP8 sum would be far too inexact anyway.
- **Integers have the cheapest addition.** A sum of int8 products in int32 needs about an eighth of the area that binary32 needs.

### Do not round in between

From the third point follows a design that nearly all such chips use today. *Do not build a multiplier and an adder. Build a unit for a whole sum of products.* Take, for example, 32 pairs of FP8 numbers. Multiply the small fractions. Find the largest exponent. Shift all products to this place, add them in one carry-save tree, and normalize and round *once* at the end. There is one alignment per product, but only one counter of zeros, one shift to the left, and one rounding for all 32.

One step further, there is no alignment to a common exponent at all. With FP8, the largest product is 448 · 448, less than $2^{18}$. The smallest is $2^{-18}$. So *every* product is an integer with 36 bits in units of $2^{-18}$, and with an accumulator of 64 bits, one can add 100 million of them without *any* error. Figure 21.10 shows the places. This is the idea of Ulrich Kulisch (Section 6.5). For binary64, it needs more than 4,000 bits, and nobody wanted to pay for it. For small formats, it is suddenly reasonable. You will write it in the lab.

<figure>
<img src="../figures/fig21-10.svg" width="680" alt="An accumulator with 64 places, to scale. The lowest place counts 2 to the power -18. The binary point has 18 places on its right. The smallest product fills place 0. The product 1 times 1 fills place 18. The largest product, 448 times 448, reaches place 35. The 28 places above are in reserve for the sum.">
<figcaption><b>Figure 21.10</b> An exact accumulator for products of FP8 numbers. Nothing is ever shifted out, so nothing is rounded.</figcaption>
</figure>

The result can be rounded to bfloat16 or binary32. In this way, the inputs are small, where the cost is quadratic, and the sums are exact, where it is cheap.

### Where it ends

Smaller is not always better. If a model needs more parameters or more training because of the inexact numbers, the gain is lost. And the multiplier is only a part of the chip. Remember the numbers of Mark Horowitz for a 45 nm process (Table 1.7 shows some of them): an addition in int8 needs 0.03 pJ, a multiplication in binary32 3.7 pJ, a load of 64 bits from a cache of 8 KB 10 pJ, and from main memory more than 1,000 pJ. (They are rough values for one process. The ratios are what counts, and in newer processes, moving data has become relatively *more* expensive.) So the *second* advantage of small formats is at least as important as the first one: half the bits need half the memory traffic (Section 46.1).

### Check yourself

1. Estimate from Table 21.3 the area of a multiplier for a format with 6 bits of fraction, including the hidden one.
2. A chip has 10 mm² for multipliers with adders. How many units for binary32 fit, how many for int8 with an adder for int32? (1 mm² = 1,000,000 µm²)

<details><summary>Answers</summary>

1. Between FP8 (4 bits: 751) and bfloat16 (8 bits: 2,928). With the square: 2,928 · (6/8)² = 1,650.
2. binary32: 10,000,000 / 29,893 = 334. int8: 10,000,000 / 3,565 = 2,805. A factor of 8.

</details>

## 21.6 Making sure

### Random tests are not enough

An operation with two operands in binary32 has $2^{64}$ possible inputs. At a billion per second, testing all of them takes 585 years. And the errors are not where one looks: they lie at borders, in ties, in long chains of ones, and at the change between subnormal and normal numbers.

One uses three methods together:

**Directed tests.** Programs such as Berkeley TestFloat produce inputs with patterns that are hard on purpose: exponents near the limits, fractions with long rows of 0 and 1, results close to a tie. The model behind it, SoftFloat, is slow, simple, and written by somebody other than the designers.

**Proof.** For an adder, a tool can prove within seconds that a fast circuit and `a + b` are equal (Section 18.6). For multipliers, the usual methods fail at about 16 bits, because they do not understand the structure. One then proves in steps: the digits of Booth are right; each step of the tree keeps the sum; the final adder is right. After the Pentium, such proofs became a normal part of the work at Intel and AMD. John Harrison at Intel proved algorithms for Itanium in this way, and David Russinoff the floating-point units of several AMD processors.

**A second way of calculating.** For large numbers of units in the field, hardware can fail later, or be wrong from the factory. A cheap check uses the remainder modulo 3: (a mod 3) · (b mod 3) must be (a · b) mod 3. The check unit is tiny, and it finds every single wrong bit, since no power of 2 is a multiple of 3. IBM's mainframes check their floating-point units with such remainders.

### Check yourself

1. Show with a = 7, b = 5 how the check modulo 3 finds a wrong bit in the product.
2. Which wrong results does it miss?

<details><summary>Answers</summary>

1. 7 mod 3 = 1, 5 mod 3 = 2, product 2. 35 mod 3 = 2: right. With a wrong bit, 35 + 8 = 43, 43 mod 3 = 1: noticed.
2. All whose error is a multiple of 3, such as two wrong bits with +1 and +2: one third of arbitrary errors.

</details>

## Summary

- A carry-save adder turns three numbers into two in the time of one full adder. A tree of them, and one real addition, is a multiplier.
- Booth's digits halve the number of rows. This saves area for wide numbers, and time only sometimes.
- SRT division chooses digits by a rough look and repairs small errors later. Its table must be right in every reachable place, and it is easy to be wrong about which places are reachable.
- Newton's method doubles the number of right bits per step. An exact remainder by FMA gives the last bit.
- A floating-point adder is long because of its shifts. Two ways, and guessing the leading zeros, shorten it.
- The area of a multiplier grows with the square of the fraction. For small formats, addition costs more than multiplication, so whole sums are calculated at once and rounded once.
- Arithmetic is checked with directed tests, proofs in steps, and remainders.

This chapter leaves out the details of square roots, the famous fast inverse square root from a computer game, the sine and other functions, multiplication of very long numbers, and decimal arithmetic.

## Lab 21. Four fast units

The files are in [lab-21.zip](https://leorium.com/arch/downloads/lab-21.zip). Start with `fast.h`. `sh run.sh` runs 14 tests.

1. **Predictions.** Answer the five questions in `predict.h` on paper.
2. **A multiplier.** Write the carry-save adder, Booth's digits, and the tree in `tree.c`.
3. **The table of a divider.** Write `choose` and `divide` in `table.c`. Your table is tested in every cell.
4. **Division with multiplications.** Write Newton's step and a correctly rounded quotient in `divide.c`. Three million quotients are compared with the processor. (The tests cannot see whether you used a forbidden `+` in Part 2.)
5. **An exact dot product.** Write it for FP8 in `dot.c`.
6. **Without points: break your table.** Find the five highest cells with the digit 2 for D = 1, 4, 7, 10, and 13, and let `choose` give 0 there. (At the end of `divide`, the remainder may be corrected only once. A loop would repair everything and hide the error.) How many of the 40,000 divisions are wrong now? Do this twice: once with a table that takes the smallest allowed digit (-1 rather than 0), and once with the largest. Compare with Table 21.2.

<details><summary>Hints</summary>

- `booth`: write `b` with an additional 0 behind it, and read three bits at a time.
- `multiply`: a negative row is the inverted row plus 1. All these ones fit into a single additional row.
- `choose`: the digit q is right between (q - 2/3) d and (q + 2/3) d. Which corner of the cell is the worst for each border? Multiply everything by 48 to get integers. At the outer borders, only remainders within 8/3 d count.
- `divide`: 13 digits. At the end, the remainder may be negative.
- `quotient`: q first, then the exact remainder, then one FMA.
- `fixed`: a shift by the exponent.

</details>

## Quiz 21

Allow 75 minutes, on paper, without a computer. Questions 9 to 12 are of the kind that a graduate course asks.

1. Compress 1011, 0110, and 1101 with a carry-save adder. Check the sum.
2. How many steps does a tree need for 9 rows, 27 rows, 64 rows?
3. Recode 45 = 101101 (unsigned) in base 4 with digits from -2 to 2.
4. d = 1.25. For which remainders are both 1 and 2 allowed as digits?
5. Divide 1.0 by 1.6 with Newton: y₀ = 0.6. Give y₁ and y₂, and their errors.
6. Follow 1.5 · 2⁴ - 1.25 · 2⁴ through the five steps of the adder. Which shift is long, which way (near or far)?
7. From Table 21.1: what is the energy per bit² for the trees at 8, 16, and 32 bits? What does this say?
8. The check modulo 3 is replaced by one modulo 15. Which additional errors does it find? What does it cost?
9. **A multiplier in a pipeline.** A 32 × 32 multiplier with Booth: digits 0.9 ns, each step of the tree 0.5 ns, 6 steps, final adder 1.6 ns. A register costs 0.2 ns. (a) What is the clock without registers inside, with one register before and one behind? (b) Where do you put one more register for the shortest cycle? And two? (c) How many bits must be stored if the cut is after the digits, in the middle of the tree at 6 rows, or before the final adder? (d) The processor needs only 4 ns. Where do you cut now, and why?
10. **The table of the Pentium.** (a) Why are the first digits of a wrong quotient always right? (b) A tester makes $10^{10}$ random divisions. How probable is it that they find an error that occurs in one of $9 \cdot 10^9$ divisions? (c) Assume that the team had checked with a counter that each entry of the table is used at least once in the tests. Would they have found it? (d) Today, a colleague says: "Our table is generated by a proven script, so we need no tests." What do you answer?
11. **A dot-product unit.** A unit takes 16 pairs of bfloat16 and adds their products with one rounding. (a) What range can the exponents of the products have? Why is an exact accumulator expensive here? (b) The designers shift all products to the largest exponent and keep only 32 bits. Give an example in which the result is badly wrong. (c) The order of the inputs within a group of 16 no longer matters. Does this also hold for a sum of 1,024 products on this unit? (d) What must stand in the manual so that a second chip can give bit for bit the same results? Is this wise?
12. **Which divider?** A core for phones: 2% of all operations are divisions in binary32. There is one FMA unit with a latency of 4 cycles that can begin one operation per cycle. SRT needs 10 cycles and 6,000 µm². Newton needs 1 table lookup and 6 dependent FMAs. (a) Compare the latency. (b) How many starts of the FMA unit does each division take away? A program has 100 operations, among them 50 FMAs, and takes 100 cycles. What do its divisions do to the FMA unit? (c) The energy of an FMA is 60 pJ, that of the SRT unit 70 pJ per division. What do you choose? (d) What changes in a unit with 16 lanes, where a program divides 16 numbers at once?

<details><summary>Answers</summary>

1. Sum 0000, carry 1111 moved to the left: 11110 = 30. 11 + 6 + 13 = 30.
2. 9: 6, 4, 3, 2: 4 steps. 27: 18, 12, 8, 6, 4, 3, 2: 7. 64: 43, 29, 20, 14, 10, 7, 5, 4, 3, 2: 10.
3. Groups from the lowest: 010 → 1; 110 → -1; 101 → -1; and 001 → 1 at the top. 64 - 16 - 4 + 1 = 45.
4. 1: from 1/3 · 1.25 = 0.417 to 5/3 · 1.25 = 2.083. 2: from 4/3 · 1.25 = 1.667. Both: 1.667 to 2.083.
5. e₀ = 1 - 0.96 = 0.04; y₁ = 0.6 + 0.024 = 0.624, error 1 - 0.9984 = 0.0016; y₂ = 0.624 + 0.0009984 = 0.6249984, error 0.00000256. (Exact: 0.625.)
6. Equal exponents: no alignment. 1.5 - 1.25 = 0.25 = 0.01 in binary. Two leading zeros: a shift to the left by 2, and 1.0 · 2². No rounding. The near way.
7. 2.9 / 64 = 0.045; 13 / 256 = 0.051; 64 / 1,024 = 0.063 pJ. It grows a little faster than the square, since the paths are longer and there are more glitches.
8. Errors that are multiples of 3 but not of 15, such as two wrong bits with +1 and +2. Only every 15th arbitrary error is missed, instead of every third. It needs residues of 4 bits instead of 2, and a larger multiplier for them.
9. (a) 0.9 + 3.0 + 1.6 = 5.5, plus 0.2: 5.7 ns. (b) One: two halves of at most 2.9 (after four steps of the tree: 0.9 + 2.0 = 2.9 and 1.0 + 1.6 = 2.6): 3.1 ns. Two: 0.9 + 1.0 = 1.9; 2.0; 1.6: at most 2.0, so 2.2 ns. (c) After the digits: 17 rows of 33 bits, more than 560 bits (or, before the rows are formed, 32 + 17 · 3 = 83). At 6 rows: up to 6 · 64 = 384. Before the final adder: 128. (d) One register is enough, and each part may take 3.8 ns. After two, three, four, or five steps of the tree, this holds. Take the latest one, after five steps: 0.9 + 2.5 = 3.4 and 0.5 + 1.6 = 2.1. There are only 3 rows left, so at most 192 bits, fewer than after four steps. (Before the final adder it would be 128, but 3.9 + 0.2 is just too long.)
10. (a) The first digits were chosen from other cells, and were right. The wrong place is reached only after several steps, and then the later digits cannot repair the error, because the remainder is outside the allowed range. (b) 1 - e^(-10/9) = 0.67. So a third of such testers find nothing. (c) No, or only if they knew which entries are needed. The five were regarded as unreachable, so the list of needed entries did not contain them. A check of the *condition* (the remainder stays in its range) at each step would have found it. (d) A proof shows what was stated, for the model in which it was stated. Which statement was proved: that the table is right in all places, or in all places that somebody regards as reachable? And is the hardware this table? Test the finished circuit in all cells, and check in each step that the remainder stays within its range.
11. (a) From 2 · (-126) to 2 · 127, so about 500 places, plus the fractions and reserve: more than 500 bits per accumulator, and shifters of this width. (b) $2^{60}$ - $2^{60}$ + 1: the 1 is shifted out next to $2^{60}$, and the result is 0 instead of 1. (c) No. The groups are rounded one after the other, so the division into groups matters. (d) The width that is kept, what happens to bits that fall out, the size of the groups, and the order in which partial sums are combined. This makes results repeatable, but it fixes the structure for all later chips (Section 13.2). Many manufacturers therefore promise only bounds for the error.
12. (a) Newton: 1 lookup + 24 cycles: about 25. SRT: 10. (b) 6 slots. 2 divisions per 100 operations: 12 slots. With 50 FMAs in 100 cycles, 62 of 100 are busy: possible, but waiting becomes more frequent. (c) Newton: 360 pJ; SRT: 70 pJ. SRT, unless the 6,000 µm² are impossible: that is less than a fifth of an FMA unit. (d) 16 SRT units would be needed for the same rate, or one that takes 160 cycles. With Newton, all lanes work in parallel, 16 results after 25 cycles, without additional area. Here Newton is the natural choice, or a few dividers that are shared.

</details>

If you missed question 1, 2, 3, 7, or 9, go back to Section 21.1; 4 or 10: 21.2; 5 or 12: 21.3; 6: 21.4; 11: 21.5; 8: 21.6.

## Key terms

| Term | 中文 | Meaning |
|---|---|---|
| carry-save adder | 進位保留加法器 | turns three numbers into two without a running carry |
| Wallace tree, Dadda tree | 華萊士樹、達達樹 | arrangements of full adders that reduce many rows to two |
| Booth recoding | 布斯編碼 | writing a factor with digits from -2 to 2 |
| redundant digits | 冗餘數字 | more digits than needed, so that a number has several forms |
| SRT division | SRT 除法 | division with digits chosen by a table from rounded values |
| Newton's method | 牛頓法 | here: improving a reciprocal, with twice as many right bits per step |
| leading-zero anticipation | 前導零預測 | estimating the leading zeros before the subtraction is finished |
| near path, far path | 近路徑、遠路徑 | the two ways in a fast floating-point adder |
| residue check | 餘數檢查 | checking arithmetic with small remainders |

## References

1. Jean-Michel Muller and others, *Handbook of Floating-Point Arithmetic*, 2nd ed., Birkhäuser, 2018. Chapters 7 to 9. [doi:10.1007/978-3-319-76526-6](https://doi.org/10.1007/978-3-319-76526-6). For everything in this chapter in depth.
2. Miloš D. Ercegovac and Tomás Lang, *Digital Arithmetic*, Morgan Kaufmann, 2004. For everything in this chapter in depth.
3. Vaughan Pratt, "Anatomy of the Pentium Bug", *TAPSOFT 1995*, Lecture Notes in Computer Science, pp. 97–107. [doi:10.1007/3-540-59293-8_189](https://doi.org/10.1007/3-540-59293-8_189). Worth reading in full. After the lab, you can follow it.
4. Andrew D. Booth, "A Signed Binary Multiplication Technique", *The Quarterly Journal of Mechanics and Applied Mathematics* 4(2), 1951, pp. 236–240. [doi:10.1093/qjmam/4.2.236](https://doi.org/10.1093/qjmam/4.2.236).
5. C. S. Wallace, "A Suggestion for a Fast Multiplier", *IEEE Transactions on Electronic Computers* EC-13(1), 1964, pp. 14–17. [doi:10.1109/pgec.1964.263830](https://doi.org/10.1109/pgec.1964.263830).
6. Luigi Dadda, "Some Schemes for Parallel Multipliers", *Alta Frequenza* 34, 1965, pp. 349–356.
7. P. W. Markstein, "Computation of Elementary Functions on the IBM RISC System/6000 Processor", *IBM Journal of Research and Development* 34(1), 1990, pp. 111–119. [doi:10.1147/rd.341.0111](https://doi.org/10.1147/rd.341.0111).
8. Stuart F. Oberman and Michael J. Flynn, "Division Algorithms and Implementations", *IEEE Transactions on Computers* 46(8), 1997, pp. 833–854. [doi:10.1109/12.609274](https://doi.org/10.1109/12.609274).
9. Mark Horowitz, "Computing's Energy Problem (and what we can do about it)", *ISSCC 2014*, pp. 10–14.
10. Ken Shirriff, ["Intel's \$475 million error: the silicon behind the Pentium division bug"](https://www.righto.com/2024/12/this-die-photo-of-pentium-shows.html), blog, 2024. With photographs of the table.
