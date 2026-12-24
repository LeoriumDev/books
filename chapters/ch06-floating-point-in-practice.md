# Chapter 6. Floating point in practice

Chapter 5 showed that each single operation is as good as possible: it calculates exactly and rounds once. And still, programs with a few harmless lines give results in which *no* digit is right. This chapter is about the way from a rounded operation to a wrong result, and about what one can do.

Some of it will surprise you. One can calculate the error of an addition *exactly*, with ordinary additions. The fastest sum is more accurate than the simple one. And the same program can give different answers on two computers although neither of them has an error.

By the end of this chapter, you can:

- estimate how large the error of a formula is, and find the step that destroys it
- decide whether the *problem* is bad or only the *method*
- calculate rounding errors exactly, and use them to correct a sum
- predict what a compiler may change in a formula, and what this does to it
- write a parallel sum that gives the same bits in each run
- build a function such as $e^x$ from a table of ideas, and test it
- write a number as text without losing or inventing digits

You need Chapters 2 and 5. For the parts about compilers, Chapter 16 helps, but it is not necessary.

## 6.1 The size of an error

### Two measures

How wrong is 3.14 for π? The **absolute error** is 0.0016. The **relative error** is that number divided by π: 0.0005. Floating point is made for the second. Each operation gives

$$\text{result} = \text{exact} \cdot (1 + \delta), \qquad |\delta| \le u$$

with $u = 2^{-53} \approx 1.1 \times 10^{-16}$ for `double` and $u = 2^{-24} \approx 6 \times 10^{-8}$ for `float`. (As long as the result is neither too large nor subnormal.) This one line is the basis of all error analysis. It says nothing about bits. It says: *every operation is nearly right, relative to its own result.*

A third measure is practical for tests: the **unit in the last place**, ulp. It counts how many steps between neighboring numbers lie between the result and the exact value. A single operation has at most half an ulp.

### Multiplication is harmless

Let *a* and *b* be slightly wrong, with the relative errors $\delta_a$ and $\delta_b$. Then the product has about $\delta_a + \delta_b$. The errors add up, and the rounding adds one *u*. After 1,000 multiplications, one has at most about 1,000 *u*. For `double`, this is $10^{-13}$. Nobody will notice. The same is true for divisions and square roots, and for additions of numbers with the same sign.

### Subtraction is not

Now a = 1.0001 and b = 1.0000, each with a relative error of $10^{-10}$. The difference is 0.0001. The absolute errors remain, up to $2 \times 10^{-10}$ together. Relative to 0.0001, this is $2 \times 10^{-6}$: 20,000 times larger than before.

This is **cancellation**. The leading digits are equal and disappear. What remains are the last digits, and there the errors are. Pay attention to who is guilty: the subtraction itself makes *no* error here. (If two numbers are within a factor of 2 of each other, their difference is even exact.) It only *uncovers* the errors that were already in *a* and *b*.

*Example.* The equation $x^2 - 10^8 x + 1 = 0$ has a small solution near $10^{-8}$. The formula from school says

$$x = \frac{10^8 - \sqrt{10^{16} - 4}}{2}$$

<figure>
<img src="../figures/fig6-1.svg" width="680" alt="Two numbers with 17 digits each are written below each other. 100000000.00000000 minus 99999999.999999985 is 1.4901161193847656e-08. All digits that are certain are equal and disappear. The rest comes from the rounding.">
<figcaption><b>Figure 6.1</b> The subtraction itself is exact. But the root had to be rounded, and this error is all that remains. (Half of the result is the solution.)</figcaption>
</figure>

The square root differs from $10^8$ only in the 16th digit. The program prints 7.45e-09. A quarter of the value is wrong, with `double`.

The remedy is not more digits, but another formula. The product of both solutions is 1. The *large* solution has no cancellation, because two positive numbers are added. So calculate the large one, and get the small one as 1 / large = 1.0e-08. All digits are right.

### A small collection

| bad if … | instead of | better |
|---|---|---|
| *x* near 0 | $1 - \cos x$ | $2 \sin^2(x/2)$ |
| *x* near 0 | $\log(1 + x)$ | `log1p(x)` |
| *x* near 0 | $e^x - 1$ | `expm1(x)` |
| *x* large | $\sqrt{x + 1} - \sqrt{x}$ | $1 / (\sqrt{x + 1} + \sqrt{x})$ |
| $x \approx y$ | $x^2 - y^2$ | $(x - y)(x + y)$ |

For $x = 10^{-8}$, the first one gives exactly 0 in `double`, and the right side 5e-17. For $x = 10^{-15}$, `log(1 + x)` is wrong by 11%.

In machine learning, one often needs $\log(e^{x_1} + e^{x_2} + \dots)$, for example for the probabilities of words. With $x = 1000$, $e^x$ is already infinite. If one takes the largest value *m* out, $m + \log(e^{x_1 - m} + \dots)$, all powers are at most 1. Every library for neural networks contains this trick.

### Check yourself

1. The variance of numbers is the mean of the squares minus the square of the mean. The numbers are near $10^9$ and differ by 1. What does this formula give in `double`?
2. Why is $(x - y)(x + y)$ better than $x^2 - y^2$? Both contain a subtraction.

<details><summary>Answers</summary>

1. The squares are near $10^{18}$, where neighboring numbers are 128 apart. The result should be about 1. It can be 0, 128, or even negative. One must first subtract the mean and then square, or keep both up to date in a single pass (Lab 6).
2. In the first form, *x* and *y* are still exact when they are subtracted. In the second one, the squares have already been rounded, and the subtraction uncovers this.

</details>

## 6.2 The problem and the method

### Who is to blame?

A result is wrong. There are two possible reasons, and they need different remedies.

**The problem is sensitive.** Two almost parallel lines: where do they cross? If one moves a line by a hair, the point jumps by a kilometer. If the inputs come from a measurement, no method in the world can give a good answer. The number that says how much a relative error of the input is enlarged is the **condition number** of the problem. For a difference, it is

$$\kappa = \frac{|a| + |b|}{|a - b|}$$

In the example above, this is 20,001. For a sum of many numbers, it is the sum of all absolute values divided by the absolute value of the sum. If all have the same sign, it is 1. As a rule of thumb: with $\kappa = 10^k$, one loses *k* decimal digits. Figure 6.2 shows both kinds of problem.

<figure>
<img src="../figures/fig6-2.svg" width="600" alt="Two pictures of two lines that cross. In both, one line is moved up by the same small distance. On the left, the lines are steep to each other, and the crossing moves by 1 of these distances. On the right, they are almost parallel, and the crossing moves by 10.">
<figcaption><b>Figure 6.2</b> The same small shift of one line, from solid to dashed. On the left, the crossing moves as far as the line. On the right, the lines are almost parallel, and the crossing moves ten times as far.</figcaption>
</figure>

**The method is unstable.** The quadratic equation above is *not* sensitive: if one changes its coefficients by $10^{-16}$, the solutions change by about as little. The formula made it difficult by going through a sensitive step.

### Backward

How does one find out whether a method is good? James Wilkinson had an elegant idea in the 1960s. Do not ask: how far is my result from the right one? Ask: *for which slightly different problem is my result exactly right?* If this problem is within the usual rounding of the inputs, the method is called **backward stable**. It has done all that one can ask, because the inputs were not better known anyway. Then

$$\text{error of the result} \lesssim \text{condition} \times \text{backward error}$$

This separates the two reasons cleanly. The first factor belongs to the problem, and the second to the program.

*Example.* The simple sum from left to right. Each addition gives $(s + x_i)(1 + \delta)$. If one writes this out, the result is the *exact* sum of slightly changed numbers: $x_1$ is changed by at most $(n - 1)u$, the last one by at most *u*. So the method is backward stable, with a constant that grows with *n*. For a million numbers in `float`, $n u$ is 0.06. That is no longer "slightly".

Programs for linear equations, such as LAPACK, promise exactly this for almost all of their methods: a small backward error. They do *not* promise a good solution. For this, one must look at the condition number, which they can estimate as well. With $\kappa = 10^{10}$ and `double`, six digits are good. With `float`, none.

### Check yourself

1. $\tan x$ near $x = 1.5707$ (almost π/2): is this a sensitive problem or a bad method?
2. A colleague changes from `float` to `double`, and the wrong result becomes right. Which of the two reasons was it?

<details><summary>Answers</summary>

1. A sensitive problem. The function is nearly vertical there. A tiny change of *x* changes the value completely, whatever the program does.
2. You cannot know. More digits help against both. It only shows that the loss was too large for the 7 digits of a `float`, and small enough for the 16 of a `double`. If the inputs come from a measurement with four digits, and the problem is sensitive, the new result only *looks* right.

</details>

## 6.3 Errors that one can calculate

### The exact error of an addition

In `double`, 1 + $10^{16}$ gives $10^{16}$. The 1 is lost. But is it really? Calculate:

```text
s  = a + b            1e16        what we have
b1 = s - a            0           what has arrived of b
e  = b - b1           1           what is missing
```

Here, *a* must be the larger one. With three more operations, it works in any order. This is due to Ole Møller and Donald Knuth:

```c
struct two two_sum(double a, double b) {
    double s = a + b, b1 = s - a, a1 = s - b1;       /* the parts of b and a that arrived in s */
    return (struct two){ s, (a - a1) + (b - b1) };
}
```

The remarkable fact: `s + e` is *exactly* a + b. This is not an estimate. The error of an addition is itself always a floating-point number, and these six operations find it. (Unless a number becomes infinite.) For the product, one operation is enough, the FMA (Section 5.7), which rounds only once: `e = fma(a, b, -p)` is exactly $a \cdot b - p$. This has one more exception. If the product is tiny, for `double` below about $10^{-291}$, its error can be smaller than the smallest subnormal number, and is lost. The addition does not have this problem.

These are called **error-free transformations**. One can build a whole arithmetic from them. A pair of `double`s, value and error, has about 32 decimal digits (*double-double*). It costs about ten times as much as a `double`, and is much faster than a library for arbitrary precision.

### A better sum

William Kahan published this in 1965. One keeps the error and adds it to the next number:

```c
float s = 0, c = 0;
for (int i = 0; i < n; i++) {
    float y = x[i] - c;      // correct the new number
    float t = s + y;         // y's last digits are lost
    c = (t - s) - y;         // what was lost, with the opposite sign
    s = t;
}
```

A different idea needs no additional variable. Add in **pairs**: first $x_1 + x_2$, $x_3 + x_4$, …, then these results, and so on. Each number goes through only $\log_2 n$ additions instead of up to *n*. Figure 6.3 shows both ways for eight numbers.

<figure>
<img src="../figures/fig6-3.svg" width="640" alt="Two ways to add eight numbers. One after the other: a chain, in which the first number goes through 7 additions. In pairs: a tree with three levels, in which each number goes through 3 additions.">
<figcaption><b>Figure 6.3</b> Each addition rounds once. In the chain, the first number is rounded seven times, and in the tree three times. For 16,777,216 numbers, it would be 16,777,215 times against 24.</figcaption>
</figure>

**Table 6.1** Adding 16,777,216 random numbers between 0.001 and 1 as `float`. The time is for 4,096 numbers from the cache, on an Apple laptop.

| method | relative error | largest possible error, about | time per number |
|---|---|---|---|
| one after the other | $4 \times 10^{-5}$ | $`n \, u`$ | 0.7 ns |
| 16 partial sums | $5 \times 10^{-6}$ | $`n \, u / 16`$ | 0.05 ns |
| pairs of blocks with 128 numbers, 16 sums inside | $5 \times 10^{-8}$ | $`(\log_2 n + \text{a few}) \, u`$ | 0.05 ns |
| Kahan | $5 \times 10^{-8}$ | $2u$ | 3 ns |

The bound assumes that all errors point in the same direction. Real errors have both signs and partly cancel. As a rule of thumb, they grow like $`\sqrt{n} \, u`$, here $2 \times 10^{-4}$. The bound is for guarantees, the rule for expectations.

Look at the third row. It is *fourteen times faster* than the simple loop and 800 times more accurate. The simple loop is slow because each addition waits for the one before (Section 16.4). With several sums, they do not wait. And each partial sum stays smaller, so less is lost. This is why the library NumPy adds like this since version 1.9 (2014), if the numbers lie next to each other in memory.

Kahan's sum is hardly ever worth its price today. If one has `double`, a `float` sum should simply be kept in `double`. But it remains important when there is no larger format, and as an idea.

It has a weakness. The correction is added to the next *number*, and if this number is large, the correction itself is absorbed. For 1e30 + 1 - 1e30, `c` is -1 after the second step. But -1e30 + 1 is again -1e30, and the result is 0. If a new number is larger than the sum, even the formula for `c` is wrong. Arnold Neumaier repaired this in 1974: he uses the exact error for both cases, collects all errors separately, and adds them at the end. The function `sum` in Python has done this since version 3.12 (2023).

### Check yourself

1. Follow Kahan's sum with $s = 2^{24}$ (as `float`) and the numbers 1 and 1. What are `t` and `c` after each step?
2. The numbers to be added are 1e20, 1, -1e20, 1. What do the simple loop and Neumaier's method give in `double`? What is the condition number?

<details><summary>Answers</summary>

1. y = 1, t = $2^{24}$ (a tie, to even), c = 0 - 1 = -1. Then y = 1 + 1 = 2, t = $2^{24} + 2$, c = 0. Nothing has been lost.
2. 1 and 2. The condition is $2 \times 10^{20} / 2 = 10^{20}$. With `double`, no digit could be expected. The errors saved it.

</details>

## 6.4 The compiler and the last digit

### A square minus itself

```c
double diff(double x, double y) { return x * x - y * y; }
```

What is `diff(0.1, 0.1)`? Of course 0. We compiled it with clang on an Apple laptop, with `-O2`, and it returned **-8.3e-19**.

The processor has an FMA, and the compiler used it: `fma(x, x, -(y * y))`. Now one square is rounded and the other one is not. The result is the rounding error of the product. This is called **contraction**. The C standard allows it, because the result is usually *more* accurate. But it destroys a symmetry on which a program may rely, for example `sqrt(x * x - y * y)` with x = y: the root of a negative number is NaN. Figure 6.4 shows the two values that are subtracted.

<figure>
<img src="../figures/fig6-4.svg" width="620" alt="A piece of the number line near 0.01 with three neighboring doubles, 1.7e-18 apart. The exact square of the double 0.1 lies between two of them, almost in the middle. The rounded square is the upper one. The FMA subtracts the rounded square from the exact one, and minus 8.3e-19 remains.">
<figcaption><b>Figure 6.4</b> The number line near 0.01, to scale, for x = y = 0.1. The long marks are <code>double</code>s. The exact square lies almost in the middle between two of them, so the rounding error is nearly as large as it can be.</figcaption>
</figure>

Whether it happens depends on many things. Clang does it inside one expression. GCC does it even across statements, unless you ask for strict standard C, for example with `-std=c23`: then it does not do it at all. And it happens only if the processor has the instruction: Arm and most RISC-V processors do, but a program for "any x86-64" may not use it. So the same source gives different last digits on two machines, with no error anywhere. `-ffp-contract=off` switches it off, and `fma()` says explicitly where you want it.

### More digits than ordered

The old floating-point unit of x86, the x87, has registers with 80 bits. Intermediate results had more digits than `double`, until the compiler had to put them in memory. When this happened depended on the number of free registers. A comparison `x == y` could be false for two values that had been calculated in the same way. The bug report about this in GCC has the number 323, was opened in 2000, and got hundreds of comments and duplicates.

C has the macro `FLT_EVAL_METHOD` for this: 0 means "as written", 2 "everything in `long double`". Since the 64-bit mode of x86 uses other registers, it is almost always 0. But the question comes back with the 16-bit formats of neural networks: many processors calculate their intermediate results in `float`.

### Rules that one may give up

`-ffast-math` is not one option, but a bundle. It is worth knowing the parts. Most of them can also be switched on alone. (In GCC, the first one works only together with `-fno-signed-zeros` and `-fno-trapping-math`.)

| part | the compiler may | what breaks |
|---|---|---|
| `-fassociative-math` | reorder sums | Kahan's `(t - s) - y` becomes 0 |
| `-ffinite-math-only` | assume that there is no NaN and no infinity | `isnan(x)` becomes 0 |
| `-freciprocal-math` | turn `x / y` into `x * (1 / y)` | the last digit; `x / x` may differ from 1 |
| `-fno-signed-zeros` | treat -0 as +0 | functions with a jump at 0 |
| `-ffp-contract=fast` (mostly the default in GCC) | join `a * b + c` everywhere | symmetry |

Our Kahan sum of 1e8 and 10,000 ones gives 100,010,000 with `-O2`. With `-Ofast` or `-ffast-math`, it is 100,009,368. The compiler has not made a mistake. It has done algebra, and in algebra, the correction is 0.

If you only want a fast sum, you do not need any of this. Write the 16 partial sums yourself. Then the order is *in the program*, and every compiler gives the same result.

### Hidden state

The processor has a rounding mode and flags (Sections 5.4 and 5.7). A program can change the mode with `fesetround`. But the compiler does not know that `a + b` depends on it. It may calculate `1.0 / 3` itself, before the program starts, or move an addition across the call. The standard has a pragma for this, a line that gives the compiler an instruction: `#pragma STDC FENV_ACCESS ON`. GCC ignores it (as of version 16). There is `-frounding-math`, which helps with a part of it.

There is one good use for the mode without such trouble: as a *test*. Run the whole program once with rounding up and once with rounding down. If the first five digits agree, that is no proof. If they do not, you have found a problem in ten minutes.

### Check yourself

1. `if (x != y) z = 1 / (x - y);` In which case could this divide by zero? Consider subnormal numbers, and the x87.
2. Why does a compiler never turn `x + 0.0` into `x` without a special option, but `x - 0.0` it does?

<details><summary>Answers</summary>

1. With subnormal numbers (Section 5.3), the difference of two different numbers is never 0. If the processor is in the mode that makes them 0, it can happen. On the x87, `x` and `y` could differ only in the additional bits when they are compared, and be equal after they were stored.
2. For x = -0, x + 0.0 is +0. It is a different number (1/x is another infinity). x - 0.0 is -0, so nothing changes. (With another rounding mode, even this is not completely true.)

</details>

## 6.5 The same result every time

### Why two runs differ

A sum is calculated by eight cores. Each adds its own part, and at the end, the parts are added *in the order in which the cores finish*. Then two runs of the same program on the same computer give different last digits. The numbers are not worse than before. But a test that compares with yesterday's output fails, and an error that only occurs in one of 100 runs cannot be found. Figure 6.5 shows this with three cores.

<figure>
<img src="../figures/fig6-5.svg" width="640" alt="Two runs of the same sum on three cores. The partial sums are 16,777,216 and 1 and 1. In run 1, the core with the large sum finishes first. Then each 1 is lost, and the result is 16,777,216. In run 2, it finishes last. The two ones are added first, and the result is 16,777,218.">
<figcaption><b>Figure 6.5</b> The same three partial sums as <code>float</code>, added in the order in which the cores finish. If the large one comes first, each 1 is lost (a tie, rounded to even). If it comes last, the ones have already become 2, and nothing is lost.</figcaption>
</figure>

In a simulation of the climate, a difference in the last digit grows into completely different weather after some weeks. Both runs are equally good, but nobody can say whether a change of the program was harmless. In the training of a neural network, small differences grow in the same way.

For language models, there is a special version. Even when the program always chooses the most probable word, the answers differ from one request to the next. A server puts many requests together into one batch (Section 40.6), and the size of the batch depends on how many other people are asking. With another size, the library divides the work in a different way, and the sums are calculated in another order.

Horace He and colleagues at the company Thinking Machines measured this in 2025. They sent the same request 1,000 times to a model with 235 billion weights and got 80 different answers. All began with the same 102 words or word parts. With operations whose order does not depend on the batch, all 1,000 were identical. The price, in a test with a smaller model, was 42 seconds instead of 26. (This is the company's own measurement, on one GPU, with code that was not yet optimized.)

There are three answers.

**A fixed order.** Divide the numbers into blocks whose size does not depend on the number of cores. Add the results of the blocks in the order of their numbers. It costs almost nothing, and it is enough in most cases. The result is the same for 1, 8, or 64 cores, but not after a change of the block size.

**One set of rules.** Same compiler, same options, same library for functions. `sin` may differ in the last digit from one library to the next.

**A sum that does not know any order.** This is the most beautiful one.

### A number with 384 bits

Every `float` is a whole multiple of $2^{-149}$. The largest is a little less than $2^{128}$. So a whole number with 278 bits can hold every `float` exactly, and with some more bits for the carries, also every *sum* of `float`s. Whole numbers do not round. Their addition is associative. The order no longer matters.

How does one add quickly to such a wide number? One does not let the carries run through each time. Take twelve parts of 64 bits, but let neighboring parts be only 32 bits apart. A `float` has 24 bits. It falls into two neighboring parts, and each addition changes a part by less than $2^{32}$. So about $2^{31}$ additions are possible before a part overflows (Figure 6.6).

<figure>
<img src="../figures/fig6-6.svg" width="680" alt="Six of twelve parts. Each has 64 bits, and neighbors are 32 bits apart, so they overlap. A float with 24 bits falls into two neighboring parts.">
<figcaption><b>Figure 6.6</b> The wide number. Its parts are 32 bits apart, but each one has 64 bits.</figcaption>
</figure>

Only at the end do the carries run once, and then one rounds, a single time.

On our laptop, this takes 1.1 ns per number. That is less than *half* the time of Kahan's sum, for a result that is not only good, but *the* right one: the exact sum, rounded once, the same bits on every machine and in every order. Each core has its own wide number, and at the end one adds them, part by part.

Ulrich Kulisch has long asked for such an accumulator in every processor, even for sums of *products*. For `double`, his has 4,288 bits. In software, the library ExBLAS combines this idea with error-free transformations. ReproBLAS from Berkeley goes another way: it promises the same bits in every order, but not the exact sum. By its authors' measurements, it is about 4 times slower than Intel's library on one core, and less than 1.2 times slower for a large sum on more than 512 cores. And some chips for neural networks add 8-bit products in wide whole numbers anyway, and get this property for nothing.

### Check yourself

1. How many parts of this kind does a sum of `bfloat16` numbers need? (8 bits of exponent, 7 bits of fraction.) What changes in `add`?
2. A program calculates the *mean* of numbers on 8 cores with a wide sum on each. In which step may it round?

<details><summary>Answers</summary>

1. The smallest is $2^{-133}$ and the largest below $2^{128}$: 261 bits. The highest part that `add` touches has the number 8. So nine parts are enough, and the upper half of the last one takes the carries. For `float`, it is also nine, since the exponent has the same 8 bits. The lab uses twelve to be simple. In `add`, the 8 bits often fall in one part, but not always.
2. Only at the end: add the wide numbers, round once to a `float`, and divide. If each core rounds its own sum, the result depends on the number of cores.

</details>

## 6.6 Functions

### From everything to a small interval

The processor can add and multiply. How does it get $e^x$? (RISC-V has no instruction for this.) Every library uses the same three steps.

**Reduce.** Write $x = n \ln 2 + r$ with a whole number *n*. Then $e^x = 2^n \cdot e^r$, and *r* lies between -0.35 and 0.35. Multiplying by $2^n$ is only a change of the exponent.

**Approximate.** In this small interval, a polynomial is enough: $1 + r + r^2/2 + r^3/6 + \dots$ After $r^{13}$, the rest is smaller than $10^{-17}$. Real libraries need fewer terms. They do not take these coefficients of Taylor, which are perfect at 0 and bad at the edge. They take those whose *largest* error in the interval is smallest (*minimax*, found with the Remez algorithm). And a small table shortens the interval: with 128 values $2^{k/128}$, *r* is below 0.003, and degree 5 is enough. This is how the C library of Linux does it since 2018, with an error of at most 0.511 ulp according to its authors. Figure 6.7 compares the two kinds of coefficients.

<figure>
<img src="../figures/fig6-7.svg" width="600" alt="Error of two polynomials of degree 3 for e to the r, for r from -0.35 to 0.35. The one of Taylor has almost no error near 0, but 6.5 ten-thousandths at the right edge. The minimax polynomial reaches its largest error five times, with changing sign, and it is only 0.8 ten-thousandths.">
<figcaption><b>Figure 6.7</b> Two polynomials of degree 3 for <em>e<sup>r</sup></em>, both with four coefficients. The largest error of the minimax polynomial is 0.8 × 10<sup>-4</sup>, and that of Taylor's 6.5 × 10<sup>-4</sup>.</figcaption>
</figure>

**Put together**, with the small parts first: `1 + (r + …)`.

### The trap in the first step

For x = 700, *n* is 1,010. The number ln 2 has infinitely many digits, and as a `double`, it is wrong by up to $5 \times 10^{-17}$. Times 1,010, this is an error of up to $5 \times 10^{-14}$ in *r*, and so in the result: hundreds of ulps. And then there is a subtraction of nearly equal numbers. It uncovers everything.

The remedy was found by William Cody and William Waite. Divide the constant into two: the first part has some zeros at its end, so that *n* times this part is *exact*. The second part contains the rest.

```c
double hi = x - n * 0x1.62e42fee00000p-1;    // exact
double r = hi - n * 0x1.a39ef35793c76p-33;   // the rest of ln 2
```

Now the lab solution stays below 0.75 ulp for all 2,000 test values.

For sine and cosine, this step is much harder. What is $\sin(10^{22})$? To subtract the multiples of π/2 from $10^{22}$ and still have 16 good digits, one needs about 40 decimal digits of π, and for the largest `double`s more than 300. Good libraries have a table with over 1,100 bits (Mary Payne and Robert Hanek, 1983). The instruction `fsin` of the old x87 used only 66 bits. Near π, only a few digits of its results were right, while the manual promised an error below one ulp. Intel corrected the *manual* in 2014.

### Why not perfect?

For +, -, ×, /, and √, the standard demands the *correctly rounded* result. For $e^x$, it only recommends it. The reason has the lovely name **table maker's dilemma**. Suppose that you have calculated a value to 20 digits, and it lies almost exactly in the middle between two `double`s:

```text
… 1234 | 5000000000000000000 ± 3
```

Must one round up or down? One has to calculate more digits. How many more? For a `double`, one can find out the worst cases by a clever search: for $e^x$ and $\ln x$, fewer than 120 bits are always enough, except for tiny *x* in $e^x$, where it is up to 158. (Vincent Lefèvre and Jean-Michel Muller, from 1998 on.) The project CORE-MATH (from 2022 on) has functions that are always right and about as fast as the usual ones. For `float`, one can simply try all 4 billion inputs. C23 has reserved names for such functions: `cr_exp`, `cr_sin`, and so on. The C library of Linux took over more than 30 of these functions for `float` in its version 2.42 (2025). If they become common, the most important reason for different results on different computers disappears.

### Check yourself

1. In `n * 0x1.62e42fee00000p-1`, the constant has 21 zeros at its end. Up to which |*n*| is the product exact for sure?
2. Why is it no solution to calculate everything in *double-double* and then round?

<details><summary>Answers</summary>

1. The constant uses 53 - 21 = 32 bits. The product with an *n* of up to 21 bits fits into 53 bits: up to $2^{21}$. For $e^x$, *n* never exceeds 1,075.
2. With 106 bits instead of 53, the dangerous cases become rare, but they do not disappear. One needs a test: "am I too close to the middle?", and then a slower way with more digits. This is just what CORE-MATH does.

</details>

## 6.7 Numbers as text

### How many digits?

`printf("%f", x)` shows 6 digits after the point. If a program writes 0.1 + 0.2 like this and reads it again, it is another number. How many digits are always enough? The neighbors of a `double` have a relative distance of at least $2^{-53}$, which is $1.1 \times 10^{-16}$. If the text has 17 significant digits, two neighbors always get different texts. For `float`, it is 9.

But 17 digits are ugly: `0.1` becomes `0.10000000000000001`. This is not wrong, only unnecessary. Better is the **shortest** text that leads back to the same number. This is what Python and JavaScript show, and Java since version 19 (2022). For 0.1, it is `0.1`. For 0.1 + 0.2, it is `0.30000000000000004`, and all 17 digits are needed. Figure 6.8 shows why.

<figure>
<img src="../figures/fig6-8.svg" width="640" alt="A piece of the number line near 0.3 with three doubles. Each is the nearest one for a whole range of texts. The text 0.3 lies in the range of the first. The next one, which is the result of 0.1 + 0.2, has no text with 16 digits in its range, so its shortest text has 17 digits: 0.30000000000000004. The third one can be written as 0.3000000000000001.">
<figcaption><b>Figure 6.8</b> Three neighboring <code>double</code>s near 0.3, to scale. A text is read as the <code>double</code> in whose box it falls. No text with 16 digits falls into the middle box. Of the 17-digit texts in it, the one closest to the dot is chosen.</figcaption>
</figure>

Finding it *quickly* is a classic problem. Guy Steele and Jon White solved it in 1990 with whole numbers of arbitrary size, which is slow. In 2018, Ulf Adams showed with *Ryū* that 128-bit multiplications and a table are enough. This matters more than one may think. Servers exchange numbers as text (JSON) all day. The standard library of C++ has it as `std::to_chars`. In C, the lab does it the simple way: try 1 digit, 2 digits, and so on.

### Reading is not easier

The other direction must find the *nearest* `double` to a given text. The text may have 1,000 digits, and the last one may decide in which direction to round. This is the table maker's dilemma again, but here there is a hard limit: a number exactly in the middle between two `double`s has at most 768 digits. Of everything after that, one only needs to know whether some digit is not 0. This is the sticky bit of Section 5.6 again.

Such code has rare paths, and rare paths have errors. In January 2011, it became known that PHP on 32-bit computers went into an endless loop when it read the text `2.2250738585072011e-308`. It is the largest subnormal number, almost exactly. The program improved its estimate step by step. On the x87, with its additional bits, the correction never arrived. So a single number in a web address could stop a server. Java had a similar error with `2.2250738585072012e-308` in the same weeks.

Remember the general rule: a program that reads numbers from strangers should be tested with 0, -0, `nan`, `inf`, `1e999`, `1e-999`, and the edges of the subnormal numbers.

### Check yourself

1. A program stores measurements from a sensor with 12 bits as text with "%.9g". Is something lost? Is something wasted?
2. Two systems exchange amounts of money as JSON numbers. What do you advise?

<details><summary>Answers</summary>

1. Nothing is lost, since 9 digits are enough for each `float`, and 12 bits need only 4 digits. The rest is noise that looks like accuracy. Better: the whole number from the sensor.
2. Whole cents, or text such as "12.30". JSON itself does not say what a number means, but most programs read it as a `double`, so 12.30 is no longer exact, and whole numbers above $2^{53}$ change.

</details>

## Summary

- Each operation has a relative error of at most *u*. Multiplications let errors grow slowly. Subtractions of nearly equal numbers uncover them.
- A sensitive problem has a large condition number, and nobody can help. An unstable method can be replaced by another formula.
- The error of an addition or multiplication is itself a floating-point number and can be calculated, unless something overflows or a product is too small.
- Adding in pairs, with several sums, is faster *and* better than the simple loop.
- Compilers join and reorder operations when they are allowed to. The same source can give different last digits without any error.
- For the same result in each run, fix the order, or add in a wide whole number.
- Functions reduce the input, use a polynomial, and put the result together. The reduction needs a constant in several parts.
- 17 significant digits are enough for a `double`, and 9 for a `float`. The shortest text that leads back is better.

This chapter leaves out what belongs to a course on numerical methods: errors from cutting off a series, the evaluation of polynomials in detail, midpoints and geometric tests, interval arithmetic, and libraries with arbitrary precision (MPFR). It also leaves out complex numbers, posits, and `errno` for mathematical functions. Decimal formats, `binary128`, double rounding, the rounding field of RISC-V instructions, and the total order are in [Appendix A](appA-ieee-754.md).

## Lab 6. Numbers that keep their digits

The files are in [lab-06.zip](https://leorium.com/arch/downloads/lab-06.zip). Start with `fp.h`. `sh run.sh` runs 19 tests.

1. **Predictions.** Answer the six questions in `predict.h` on paper.
2. **Exact errors.** Write `two_sum`, `two_product`, and a scalar product in `exact.c`.
3. **Better formulas.** Repair the three functions in `stable.c`. They compile and look right.
4. **Your own $e^x$.** Write `my_exp` in `expo.c`, with an error below 1 ulp.
5. **Any order.** Write the wide sum in `anyorder.c`.
6. **Text.** Write `steps` and `shortest` in `text.c`.
7. **Without points: your compiler.** Add the line `#pragma float_control(precise, off)` at the top of your `exact.c` (with GCC: `#pragma GCC optimize("fast-math")`) and run the tests again. It has the effect of `-ffast-math` for this file only. Which ones fail, and why?

<details><summary>Answer to part 7 (open after trying)</summary>

If only `exact.c` gets the option, `two_sum` and both tests of `dot` fail. In algebra, `(a - a1) + (b - b1)` is 0, so the compiler removes the error. `two_product` still passes, because `fma` is an explicit call.

</details>

<details><summary>Hints</summary>

- Quadratic: which of `h + r` and `h - r` has no cancellation? It depends on the sign of `h`.
- Variance: keep the mean of the numbers so far. A new number *x* changes it by (*x* - mean) / count.
- `my_exp`: first write it with a simple reduction, and look at the error for large *x*. Then divide ln 2 into two parts. The function `ldexp(y, n)` also handles subnormal results.
- `add`: take the bits apart with `memcpy`. The exponent field says at which bit the number begins.
- `result`: let the carries run first. A negative sum shows itself in the last carry.
- `steps`: the bits of positive `double`s, read as whole numbers, have the same order as the numbers.

</details>

## Quiz 6

Allow 70 minutes, on paper, without a computer. Questions 9 to 12 are of the kind that a graduate course asks.

1. *a* = 1000.001 and *b* = 1000.000 are both `float` results of long calculations, with a relative error of $10^{-6}$. What can you say about *a* - *b*?
2. Give better formulas for (a) $\frac{1 - \cos x}{x}$ for small *x*, (b) $\ln x - \ln y$ for $x \approx y$, (c) $x - \sqrt{x^2 - 1}$ for large *x*.
3. What is the condition number of the sum 10,000 - 9,999 + 1? How many digits can you lose?
4. Execute `two_sum(1, 1e17)` in `double` by hand. (Neighbors near $10^{17}$ are 16 apart.)
5. A sum of $10^9$ positive `float`s: what is the largest relative error, about, (a) one after the other, (b) in pairs, (c) in a `double`?
6. Which of these may a compiler do *without* any special option: `x * 2` → `x + x`; `x / 2` → `x * 0.5`; `x / 3` → `x * (1.0 / 3)`; `a + b + c` → `a + (b + c)`; `x - x` → 0?
7. Calculate *n* and *r* for $e^{10}$. (ln 2 = 0.693147.) What is then left to calculate?
8. How many significant decimal digits does a `bfloat16` number need (8 significant bits)? How many decimal digits does it always *preserve* when a text is read and written again?
9. **A distance.** `sqrt(x * x + y * y)` for `double`. (a) For which inputs is the result infinite although the true one is not? For which is it 0? (b) Give a formula with a division that avoids both. What is its price? (c) If *x* and *y* are `float`, is there a simpler way? (d) Does cancellation occur here? What is the largest relative error of the simple formula in the good range, about, in *u*?
10. **The simulation that differs.** A physics program gives different last digits with 32 and with 64 cores. The team wants equal bits. (a) Name three places where the difference may come from. (b) Someone proposes Kahan's sum on every core. Does that solve it? (c) Someone else proposes `double` instead of `float`, with rounding to `float` at the end. Does that solve it? (d) Compare "fixed blocks" and "wide whole number": cost, memory, and what each promises if the program later also runs on GPUs.
11. **Mixed precision.** A server solves linear equations. The factorization, the long first step that takes the matrix *A* apart, is twice as fast in `float` as in `double`, and it takes 95% of the time. (a) The method: solve in `float`, calculate the residual $r = b - Ax$ in `double`, solve for a correction in `float`, add it, and repeat. Why must the residual be calculated in `double`? (b) Each round multiplies the error by about $\kappa u_{float}$. How many rounds are needed for a relative error of $10^{-15}$ if $\kappa = 10^4$? (c) And for $\kappa = 10^8$? (d) If each round costs 1% of the time of a full solution in `double`, what is the gain in (b)?
12. **A new number format.** A company adds a chip instruction that calculates sums of products of 8-bit whole numbers exactly in a 32-bit register. (a) How many products of two signed 8-bit numbers can be added before it can overflow? (b) Why is the result reproducible, in contrast to `bfloat16`? (c) Then the result is multiplied with a `float` factor and rounded. Is it still reproducible? (d) The company advertises: "more accurate than `float`". Under what conditions is this true?

<details><summary>Answers</summary>

1. The absolute errors are up to 0.001 each, so the difference is 0.001 ± 0.002. Not even the sign is certain.
2. (a) $\frac{2 \sin^2(x/2)}{x}$. (b) $\ln(x/y)$, or better `log1p((x - y) / y)`. (c) $\frac{1}{x + \sqrt{x^2 - 1}}$.
3. (10,000 + 9,999 + 1) / 2 = 10,000: four digits.
4. s = 1e17. b1 = s - a = 1e17 - 1, rounded 1e17. a1 = s - b1 = 0. Error: (1 - 0) + (1e17 - 1e17) = 1.
5. (a) $10^9 \cdot 6 \times 10^{-8}$ = 60: no digit is guaranteed. In fact, the sum stops growing. (b) $30 \cdot 6 \times 10^{-8} = 1.8 \times 10^{-6}$. (c) $10^9 \cdot 1.1 \times 10^{-16} = 1.1 \times 10^{-7}$, and the final rounding adds $6 \times 10^{-8}$.
6. The first two: 2 and 0.5 are exact, and both sides round the same exact value. Not the third, since 1.0 / 3 is rounded. Not the fourth. Not the fifth: for infinity and NaN, the result is NaN.
7. 10 / 0.693147 = 14.43, *n* = 14. *r* = 10 - 9.704058 = 0.295942. Left: $e^{0.295942} = 1.34439$, times $2^{14}$ = 22,026.
8. For the way number → text → number: the smallest *d* with $10^{d-1} > 2^8$, *d* = 4. For text → number → text: the largest *d* with $10^d < 2^{7}$, *d* = 2.
9. (a) If a square exceeds $1.8 \times 10^{308}$, so from about $1.3 \times 10^{154}$ on. If both squares become 0, below about $1.6 \times 10^{-162}$. (b) With *m* = max(|*x*|, |*y*|) and *q* = min / max: $m \sqrt{1 + q^2}$. A division (slow), one or two more roundings, and *m* = 0 needs its own case. (c) Yes: calculate in `double`. The squares of `float`s are even exact there. (d) No, the squares are positive. Each square has 1 *u*, the addition 1 *u*, the root halves the sum of both, and rounds itself: about 2 *u*.
10. (a) The order in which the parts are added; the *size* of the parts per core, which decides about the order inside; different code for the rest of a loop (with or without FMA) at the edges. Also random numbers per core, and libraries that choose another method depending on the size. (b) No. It becomes *more accurate*, and the difference rarer, but not zero. (c) Mostly the same: rounding hides the difference nearly always, but not if the value lies close to the middle between two `float`s. With a million results per run, it will happen. (d) Blocks: no cost, no memory, same result for each number of cores, but every implementation must follow the same order inside a block, also on a GPU with other vector lengths. The wide number: a few times slower than a fast sum, 96 bytes per sum and core, but it promises the *same value* everywhere, because it is defined by mathematics and not by an order.
11. (a) *b* and *Ax* are nearly equal: cancellation. In `float`, the residual would consist only of rounding errors. (b) $10^4 \cdot 6 \times 10^{-8} = 6 \times 10^{-4}$ per round. The first solution has this error, too. After *k* corrections, $(6 \times 10^{-4})^{k+1} \le 10^{-15}$: *k* + 1 = 4.66, so 5, and 4 corrections. (c) $\kappa u = 6 > 1$: it does not converge at all. (d) Time: 0.95 / 2 + 0.05 + 4 · 0.01 = 0.565: 1.77 times as fast.
12. (a) The largest product is (-128) · (-128) = 16,384 = $2^{14}$. $(2^{31} - 1) / 2^{14}$: 131,071. (b) Whole numbers do not round, so the addition is associative. (c) Yes: it is one operation with one rounding, defined by the standard, and always with the same input. (d) If the numbers were already whole numbers of 8 bits. Otherwise, the conversion to 8 bits has lost much more than a `float` ever would. The *sum* is exact, and its inputs are not.

</details>

If you missed question 1, 2, or 9, go back to Section 6.1; 3 or 11: 6.2; 4 or 5: 6.3; 6: 6.4; 10 or 12: 6.5; 7: 6.6; 8: 6.7.

## Key terms

| Term | 中文 | Meaning |
|---|---|---|
| absolute, relative error | 絕對誤差、相對誤差 | the difference; the difference divided by the exact value |
| unit in the last place, ulp | 最後一位的單位 | the distance to the next number |
| cancellation | 相消 | equal leading digits disappear, and the errors remain |
| condition number | 條件數 | how much a problem enlarges the errors of its inputs |
| backward stable | 後向穩定 | the result is exact for a slightly changed problem |
| error-free transformation | 無誤差轉換 | value and exact error of an operation |
| compensated sum | 補償求和 | a sum that carries its error along (Kahan, Neumaier) |
| pairwise sum | 成對求和 | adding in the form of a tree |
| contraction | 縮併 | joining `a * b + c` into one operation |
| reproducible | 可重現的 | the same bits in every run |
| range reduction | 範圍縮減 | bringing the input of a function into a small interval |
| minimax polynomial | 極小化極大多項式 | the polynomial with the smallest largest error |
| correctly rounded | 正確捨入 | as if calculated exactly and rounded once |
| table maker's dilemma | 製表者困境 | one does not know in advance how many digits are needed |

## References

1. Nicholas J. Higham, *Accuracy and Stability of Numerical Algorithms*, 2nd ed., SIAM, 2002. Chapter 1, "Principles of Finite Precision Computation", pp. 1–33; Chapter 2, "Floating Point Arithmetic", pp. 35–60; Chapter 4, "Summation", pp. 79–92. Worth reading in full: errors, stability, and everything about sums.
2. Jean-Michel Muller and others, *Handbook of Floating-Point Arithmetic*, 2nd ed., Birkhäuser, 2018. [doi:10.1007/978-3-319-76526-6](https://doi.org/10.1007/978-3-319-76526-6).
3. David Goldberg, "What Every Computer Scientist Should Know About Floating-Point Arithmetic", *ACM Computing Surveys* 23(1), 1991, pp. 5–48. [doi:10.1145/103162.103163](https://doi.org/10.1145/103162.103163). Worth reading in full. Long, but every page is useful. After this chapter, you can read it without help.
4. William Kahan, "Pracniques: Further Remarks on Reducing Truncation Errors", *Communications of the ACM* 8(1), 1965, p. 40. [doi:10.1145/363707.363723](https://doi.org/10.1145/363707.363723).
5. Vincent Lefèvre and Jean-Michel Muller, "Worst Cases for Correct Rounding of the Elementary Functions in Double Precision", *ARITH-15*, 2001, pp. 111–118. [doi:10.1109/arith.2001.930110](https://doi.org/10.1109/arith.2001.930110).
6. Takeshi Ogita, Siegfried M. Rump, and Shin'ichi Oishi, "Accurate Sum and Dot Product", *SIAM Journal on Scientific Computing* 26(6), 2005, pp. 1955–1988. [doi:10.1137/030601818](https://doi.org/10.1137/030601818).
7. James Demmel and Hong Diep Nguyen, "Fast Reproducible Floating-Point Summation", *ARITH 2013*, pp. 163–172. [doi:10.1109/arith.2013.9](https://doi.org/10.1109/arith.2013.9).
8. Ulf Adams, "Ryū: Fast Float-to-String Conversion", *PLDI 2018*, pp. 270–282. [doi:10.1145/3192366.3192369](https://doi.org/10.1145/3192366.3192369).
9. Horace He, ["Defeating Nondeterminism in LLM Inference"](https://thinkingmachines.ai/blog/defeating-nondeterminism-in-llm-inference/), Thinking Machines Lab, September 2025.
10. GCC documentation, ["Options That Control Optimization"](https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html), on `-ffast-math`.
11. Bruce Dawson, ["Intel Underestimates Error Bounds by 1.3 quintillion"](https://randomascii.wordpress.com/2014/10/09/intel-underestimates-error-bounds-by-1-3-quintillion/), 2014. On the instruction `fsin`.
