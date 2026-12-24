# Appendix A. IEEE 754 floating-point reference

This appendix states the rules of IEEE 754-2019 in a form for looking things up: formats, encodings, rounding, operations, exceptions, and the results for special operands. Chapter 5 teaches the ideas with binary32, and Chapter 6 teaches how errors grow. Neither is repeated here. Section A.13 connects the rules to C23 and to RISC-V. Numbers in parentheses such as (5.3.1) are clauses of IEEE 754-2019. *Shall* means that the standard requires something, and *should* means that it recommends it.

## A.1 Terms and levels

A **format** is a finite set of data with four integer parameters:

- the **radix** $b$, which is 2 or 10,
- the **precision** $p$, the number of digits of the significand,
- the largest exponent $e_{max}$ and the smallest $e_{min}$, with $e_{min} = 1 - e_{max}$ in every format (3.3).

A finite number of the format has the form

$$(-1)^s \times b^e \times m, \qquad e_{min} \le e \le e_{max}, \quad m = d_0.d_1 d_2 \ldots d_{p-1}, \quad 0 \le m < b,$$

or, with an integer significand $c$ and $q = e - p + 1$,

$$(-1)^s \times b^q \times c, \qquad 0 \le c < b^p.$$

The format also contains $+\infty$, $-\infty$, a quiet NaN, and a signaling NaN. The standard describes it on four levels (3.2), which Figure A.1 shows for two values.

**Table A.1** The four levels of specification.

| level | content | step to the next level |
|---|---|---|
| 1 | the real numbers with $-\infty$ and $+\infty$ | rounding, many to one |
| 2 | floating-point data: the numbers of the format, $-0$ and $+0$ as two data, NaN | one to one for numbers in $b = 2$, one to many for decimal numbers and for NaN (quiet or signaling) |
| 3 | representations: triples $(s, e, m)$ or $(s, q, c)$, $\pm\infty$, quiet NaN, signaling NaN | encoding, sometimes one to many |
| 4 | bit strings | |

<figure>
<img src="../figures/figA-1.svg" width="680" alt="Four levels from top to bottom, with an example in binary32 on the left and one in decimal32 on the right. Left: the real number 0.1 is rounded to the datum 0.100000001490116..., which has one representation, sign 0, exponent -4, significand 1.60000002384..., and one encoding, 3DCCCCCD. Right: the real number 7.5 is the datum 7.5. It has six representations, for example 75 times ten to the -1 and 750 times ten to the -2. The second one has two encodings, 223003D0 in DPD and 318002EE in BID.">
<figcaption><b>Figure A.1</b> Two values on their way through the four levels. In radix 2, one number has one representation. In radix 10, 7.5, 7.50, and 7.500 are different representations of one datum, and two encodings exist for each.</figcaption>
</figure>

Arithmetic and the equality of numbers are defined on level 2. Bit patterns belong to level 4 only. The order of bytes in memory is not part of the standard.

**Table A.2** Terms used below.

| term | meaning |
|---|---|
| normal number | finite, $\lvert x \rvert \ge b^{e_{min}}$ |
| subnormal number | $0 < \lvert x \rvert < b^{e_{min}}$. Zero is neither normal nor subnormal |
| $\Omega$ | the largest finite number, $b^{e_{max}} (b - b^{1-p})$ |
| $\eta$ | the smallest positive number, $b^{e_{min} - p + 1}$. Every finite number is a multiple of $\eta$ |
| $\mathrm{ulp}(x)$ | $`b^{\max(e,\, e_{min}) - p + 1}`$ with $b^e \le \lvert x \rvert < b^{e+1}$ |
| $\varepsilon$ | $b^{1-p}$, the distance from 1 to the next number (`FLT_EPSILON`, `DBL_EPSILON`) |
| $u$ | $\frac{1}{2} b^{1-p}$, the unit roundoff. For $b = 2$ it is $2^{-p}$ |
| destination | the place for a result. Its format decides the rounding |
| attribute | a setting that applies to a block of a program, for example the rounding direction |
| exception, flag | an operation *signals* an exception. The default handling *raises* a flag |
| tiny | nonzero, with a magnitude below $b^{e_{min}}$ (Section A.5 has the exact test) |

## A.2 Formats

### Binary interchange formats

An **interchange format** has a fixed encoding of $k$ bits: one sign bit, $w$ exponent bits, and $t = p - 1$ bits of the trailing significand (Figure A.2). For all of them, $e_{max} = bias = 2^{w-1} - 1$. binary32, binary64, and binary128 are **basic** formats. An implementation conforms in radix 2 if it supports at least one of these three for arithmetic and for exchange (3.1.2). binary16 alone is not enough.

**Table A.3** Parameters of binary formats. bfloat16 is not an IEEE format, but it follows the same rules.

| format | $k$ | $w$ | $t$ | $p$ | $e_{max}$ = bias | $e_{min}$ | $p \log_{10} 2$ |
|---|---|---|---|---|---|---|---|
| binary16 | 16 | 5 | 10 | 11 | 15 | -14 | 3.31 |
| bfloat16 | 16 | 8 | 7 | 8 | 127 | -126 | 2.41 |
| binary32 | 32 | 8 | 23 | 24 | 127 | -126 | 7.22 |
| binary64 | 64 | 11 | 52 | 53 | 1023 | -1022 | 15.95 |
| binary128 | 128 | 15 | 112 | 113 | 16383 | -16382 | 34.02 |

**Table A.4** Limits. $\Omega$ is the largest number, $b^{e_{min}}$ the smallest normal number, and $\eta$ the smallest subnormal number.

| format | $\Omega$ | $b^{e_{min}}$ | $\eta$ | $\varepsilon$ |
|---|---|---|---|---|
| binary16 | 65504, $2^{16} - 2^{5}$, $6.55 \times 10^{4}$ | $2^{-14}$, $6.10 \times 10^{-5}$ | $2^{-24}$, $5.96 \times 10^{-8}$ | $2^{-10}$ |
| bfloat16 | $2^{128} - 2^{120}$, $3.39 \times 10^{38}$ | $2^{-126}$, $1.18 \times 10^{-38}$ | $2^{-133}$, $9.18 \times 10^{-41}$ | $2^{-7}$ |
| binary32 | $2^{128} - 2^{104}$, $3.40 \times 10^{38}$ | $2^{-126}$, $1.18 \times 10^{-38}$ | $2^{-149}$, $1.40 \times 10^{-45}$ | $2^{-23}$ |
| binary64 | $2^{1024} - 2^{971}$, $1.80 \times 10^{308}$ | $2^{-1022}$, $2.23 \times 10^{-308}$ | $2^{-1074}$, $4.94 \times 10^{-324}$ | $2^{-52}$ |
| binary128 | $2^{16384} - 2^{16271}$, $1.19 \times 10^{4932}$ | $2^{-16382}$, $3.36 \times 10^{-4932}$ | $2^{-16494}$, $6.48 \times 10^{-4966}$ | $2^{-112}$ |

**Table A.5** Encodings of important values. The negative values have the first bit set in addition.

| value | binary16 | bfloat16 | binary32 | binary64 |
|---|---|---|---|---|
| 1 | `3C00` | `3F80` | `3F800000` | `3FF0000000000000` |
| $1 + \varepsilon$ | `3C01` | `3F81` | `3F800001` | `3FF0000000000001` |
| $\Omega$ | `7BFF` | `7F7F` | `7F7FFFFF` | `7FEFFFFFFFFFFFFF` |
| $b^{e_{min}}$ | `0400` | `0080` | `00800000` | `0010000000000000` |
| largest subnormal | `03FF` | `007F` | `007FFFFF` | `000FFFFFFFFFFFFF` |
| $\eta$ | `0001` | `0001` | `00000001` | `0000000000000001` |
| $+\infty$ | `7C00` | `7F80` | `7F800000` | `7FF0000000000000` |
| quiet NaN, payload 0 | `7E00` | `7FC0` | `7FC00000` | `7FF8000000000000` |

<figure>
<img src="../figures/figA-2.svg" width="680" alt="Nine formats as bars to scale, one sign bit first, then exponent bits, then trailing significand bits. FP4 E2M1: 1, 2, 1. FP8 E4M3: 1, 4, 3. FP8 E5M2: 1, 5, 2. binary16: 1, 5, 10. bfloat16: 1, 8, 7. binary32: 1, 8, 23. binary64: 1, 11, 52. x87: 1, 15, 1 stored first digit, 63. binary128: 1, 15, 112.">
<figcaption><b>Figure A.2</b> Nine formats, to scale: sign, exponent field, trailing significand. Only the x87 format stores the digit before the point, as the bit behind the exponent.</figcaption>
</figure>

For every $k \ge 128$ that is a multiple of 32, a format **binary{k}** is defined (3.6):

$$w = \mathrm{round}(4 \log_2 k) - 13, \qquad p = k - w, \qquad e_{max} = 2^{w-1} - 1.$$

For example, binary160 has $w = 16$ and $p = 144$, and binary256 has $w = 19$, $p = 237$, and $e_{max} = 262143$. The formula also gives binary64. It does not give binary16 and binary32, which have more exponent bits than it says (5 and 8 instead of 3 and 7).

### Extended and extendable formats

An **extended** format has more precision and more range than a basic format that it extends. An **extendable** format has a precision and a range that the user selects, like the numbers of the library MPFR. Both are recommended, and their encodings are free (3.7).

**Table A.6** Minimum parameters of extended formats.

| extends | binary32 | binary64 | binary128 | decimal64 | decimal128 |
|---|---|---|---|---|---|
| $p \ge$ | 32 | 64 | 128 | 22 | 40 |
| $e_{max} \ge$ | 1023 | 16383 | 65535 | 6144 | 24576 |

The 80-bit format of the x87 unit has $p = 64$ and $e_{max} = 16383$, exactly the minimum for binary64. It stores the digit before the point, so 1.0 is `3FFF 8000000000000000`. Patterns whose stored digit does not agree with the exponent field exist. If the stored digit is 0 and the exponent field is not, they are invalid operands on current processors. If the stored digit is 1 and the exponent field is 0, they are accepted and read with the exponent -16382.

### Decimal formats

decimal64 and decimal128 are basic formats. A decimal number is described by $(s, q, c)$, and the **quantum** is $10^q$. All representations of one number form its **cohort**: if $c$ is a multiple of 10, then $(s, q, c)$ and $(s, q+1, c/10)$ belong to the same cohort. A number with $n$ digits from its first to its last nonzero digit has at most $p - n + 1$ members.

**Table A.7** Parameters of decimal formats. The bias belongs to $q$, not to $e$.

| format | $p$ | $e_{max}$ | $w + 5$ | $t$ | bias of $q$ | $q$ | $\Omega$ | smallest normal | $\eta$ |
|---|---|---|---|---|---|---|---|---|---|
| decimal32 | 7 | 96 | 11 | 20 | 101 | -101 to 90 | $(10^{7} - 1) \times 10^{90}$ | $10^{-95}$ | $10^{-101}$ |
| decimal64 | 16 | 384 | 13 | 50 | 398 | -398 to 369 | $(10^{16} - 1) \times 10^{369}$ | $10^{-383}$ | $10^{-398}$ |
| decimal128 | 34 | 6144 | 17 | 110 | 6176 | -6176 to 6111 | $(10^{34} - 1) \times 10^{6111}$ | $10^{-6143}$ | $10^{-6176}$ |

The fields are a sign, a **combination field** of $w + 5$ bits, and a trailing field of $t = 10J$ bits, with $p = 3J + 1$. The combination field holds the biased exponent and the beginning of $c$, or it marks a special value: it begins with `11110` for infinity and with `11111` for NaN, and the bit after that is 1 for a *signaling* NaN. There are two encodings of the significand (3.5.2):

- **DPD** (densely packed decimal): each group of 10 bits, a *declet*, holds three decimal digits. 1,000 of the 1,024 patterns are canonical. The other 24 are accepted and read as other patterns, but arithmetic never produces them.
- **BID** (binary integer decimal): $c$ is one binary integer. A pattern with $c > 10^p - 1$ counts as zero.

The bits do not say which encoding is used. In decimal32, 7.50 $= 750 \times 10^{-2}$ is `223003D0` in DPD and `318002EE` in BID. Read as BID, the first pattern is $3.146704 \times 10^{-27}$.

If a decimal result is exact, the operation selects the member of the cohort whose exponent is nearest to a **preferred exponent** (5.2): $\min(q_x, q_y)$ for $x \pm y$, $q_x + q_y$ for $x \times y$, $q_x - q_y$ for $x / y$, and $\lfloor q_x / 2 \rfloor$ for $\sqrt{x}$. An inexact result takes the smallest possible exponent, so that all digits are used.

### Small formats outside the standard

The Open Compute Project (OCP) defines formats with 8, 6, and 4 bits. Table A.8 shows three of them. They are not IEEE formats, and the standard defines no format below 16 bits.

**Table A.8** Three OCP formats. All values are computed from the encoding rules.

| format | $k$ | $w$ | $t$ | bias | largest | smallest normal | smallest subnormal | infinity | NaN patterns |
|---|---|---|---|---|---|---|---|---|---|
| E4M3 | 8 | 4 | 3 | 7 | 448 | $2^{-6}$ | $2^{-9}$ | none | 2 |
| E5M2 | 8 | 5 | 2 | 15 | 57344 | $2^{-14}$ | $2^{-16}$ | yes | 6 |
| FP4 E2M1 | 4 | 2 | 1 | 1 | 6 | 1 | $2^{-1}$ | none | 0 |

E4M3 uses the largest exponent field for normal numbers too. Only the patterns with all exponent and fraction bits set are NaNs, one for each sign. E2M1 has no special values at all: it holds exactly $0, \pm 0.5, \pm 1, \pm 1.5, \pm 2, \pm 3, \pm 4, \pm 6$, with two zeros. A conversion to these formats can **saturate**, which means that it returns the largest number instead of infinity or NaN.

## A.3 Encodings

### Decoding

Let the pattern have the fields $S$, $E$ ($w$ bits), and $T$ ($t$ bits), all read as unsigned integers.

**Table A.9** The value of a binary encoding (3.4).

| $E$ | $T$ | datum |
|---|---|---|
| $2^w - 1$ | $\ne 0$, first bit 1 | quiet NaN |
| $2^w - 1$ | $\ne 0$, first bit 0 | signaling NaN |
| $2^w - 1$ | 0 | $(-1)^S \times \infty$ |
| 1 to $2^w - 2$ | any | $`(-1)^S \times 2^{E - bias} \times (1 + 2^{1-p}\, T)`$, normal |
| 0 | $\ne 0$ | $`(-1)^S \times 2^{e_{min}} \times 2^{1-p}\, T`$, subnormal |
| 0 | 0 | $(-1)^S \times 0$ |

Every binary number has exactly one encoding, so all binary encodings are canonical.

### Encoding

For a real $x \ne 0$:

1. $e = \max(\lfloor \log_2 \lvert x \rvert \rfloor,\ e_{min})$.
2. $c = \lvert x \rvert \times 2^{p-1-e}$, rounded to an integer in the given direction. For negative $x$, roundTowardPositive and roundTowardNegative change places, because $c$ has no sign.
3. The encoding, without the sign, is the integer $(e - e_{min}) \times 2^t + c$.
4. If this integer is $(2^w - 1) \times 2^t$ or more, the result overflows (Section A.5).

Step 3 needs no cases. For a normal number, $c$ contains the hidden bit $2^t$, which adds 1 to the exponent field. For a subnormal number, $e = e_{min}$ and only $c$ remains. If rounding gives $c = 2^p$, the carry moves into the exponent field and produces the next power of 2. It also shows why the next larger magnitude is always the pattern plus 1.

### Classes

The operation class (5.7.2) returns one of ten values. RISC-V's `fclass.s` returns the same information as a mask with one bit.

**Table A.10** The ten classes in binary32, in the order of the bits of `fclass.s`.

| bit | class | patterns |
|---|---|---|
| 0 | negativeInfinity | `FF800000` |
| 1 | negativeNormal | `80800000` to `FF7FFFFF` |
| 2 | negativeSubnormal | `80000001` to `807FFFFF` |
| 3 | negativeZero | `80000000` |
| 4 | positiveZero | `00000000` |
| 5 | positiveSubnormal | `00000001` to `007FFFFF` |
| 6 | positiveNormal | `00800000` to `7F7FFFFF` |
| 7 | positiveInfinity | `7F800000` |
| 8 | signalingNaN | `7F800001` to `7FBFFFFF`, also with the first bit set |
| 9 | quietNaN | `7FC00000` to `7FFFFFFF`, also with the first bit set |

## A.4 Signed zero, infinity, and NaN

### The sign of a zero

The two zeros compare equal. The sign of a zero result follows these rules (6.3):

1. The sign of a product or quotient is the exclusive OR of the signs of the operands, also for zeros and infinities.
2. A sum of two operands with different signs, or a difference of two with equal signs, that is *exactly* zero is $+0$. Under roundTowardNegative it is $-0$.
3. If $x$ is a zero, $x + x$ and $x - (-x)$ have the sign of $x$ in every direction.
4. A nonzero result that rounds to zero keeps the sign of the exact result.
5. $\sqrt{-0} = -0$. Conversions and roundToIntegral keep the sign of their operand.

For a fused multiply-add, rules 2 to 4 apply to the exact product and the addend.

### Infinity

Operations with an infinity are limits of operations with finite numbers. They are exact and signal nothing, for finite $x$: $\infty \pm x$, $\infty \times x$ for $x \ne 0$, $\infty / x$, $x / \infty$, $\sqrt{+\infty}$, and remainder$(x, \infty) = x$ for normal $x$. An infinity takes part in an exception in four cases only: as an operand of an invalid operation (Table A.22), as the result of an overflow, as the result of a division by zero, and in remainder$(x, \infty)$ with a subnormal $x$. The last one is exact and signals underflow, so it raises no flag.

### NaN

The first bit of $T$ is the quiet bit. The standard recommends the value 1 for a quiet NaN (6.2.1), and all processors in this appendix do so. The other $p - 2$ bits are the **payload**. A signaling NaN needs a nonzero payload, because the pattern would be an infinity otherwise. It becomes quiet by setting the quiet bit (Figure A.3).

<figure>
<img src="../figures/figA-3.svg" width="680" alt="Three rows. First, the signaling NaN 7F800123 in binary32: sign 0, eight exponent bits 1, quiet bit 0, payload 123 in hexadecimal. An operation sets the quiet bit: 7FC00123, and the invalid flag is raised. A conversion to binary64 gives 7FF8002460000000: eleven exponent bits 1, quiet bit 1, the same 22 payload bits, then 29 zeros.">
<figcaption><b>Figure A.3</b> The fields of a NaN. The sign and the quiet bit are drawn wider than one bit. If a processor keeps the payload, as Arm and x86 do, an operation sets the quiet bit of a signaling NaN and raises the invalid flag, and a conversion to binary64 keeps the 22 payload bits at the top and adds zeros below.</figcaption>
</figure>

The rules for operations are:

- An operation of clause 5 that computes a floating-point result from a NaN delivers a quiet NaN. With quiet operands it signals nothing. Some recommended operations of clause 9 can return a number instead, for example minimumNumber (Section A.6) and pow$(x, 0) = 1$.
- copy, negate, abs, and copySign only handle the sign bit. A signaling NaN stays signaling.
- A signaling NaN as an operand signals invalid in every operation except the quiet-computational and the non-computational ones (Table A.16). Conversion to text is also excepted.
- The payload of one of the operands *should* be kept. The standard does not say which one (6.2.3).
- The sign of a NaN result is specified only for copy, negate, abs, and copySign (6.3).

So the bits of a NaN result are the part of the standard where processors differ most. What this appendix reports for the three architectures comes from the simulator Spike for RISC-V, from a 64-bit Arm Mac for Arm, and from Apple's translator Rosetta 2 on that Mac for x86, not from an Intel or AMD chip.

**Table A.11** NaN results in binary32 on three architectures. $q_i$ is the quiet NaN `7FC0000i`, and $s_i$ is the signaling NaN `7F80000i`.

| operation | RISC-V | Arm | x86 (SSE) | flag |
|---|---|---|---|---|
| $q_1 + q_2$ | `7FC00000` | `7FC00001` | `7FC00001` | none |
| $q_2 + q_1$ | `7FC00000` | `7FC00002` | `7FC00002` | none |
| $q_1 + s_2$ | `7FC00000` | `7FC00002` | `7FC00001` | NV |
| $s_2 + q_1$ | `7FC00000` | `7FC00002` | `7FC00002` | NV |
| $s_1 + 1$ | `7FC00000` | `7FC00001` | `7FC00001` | NV |
| $0 / 0$ | `7FC00000` | `7FC00000` | `FFC00000` | NV |
| $\infty - \infty$ | `7FC00000` | `7FC00000` | `FFC00000` | NV |

The rules behind the table: RISC-V always returns the **canonical NaN** `7FC00000`. Arm takes the first signaling NaN, and if there is none, the first quiet one. The SSE instructions of x86 for the four basic operations take the first operand if it is a NaN, and the second one otherwise. Their default NaN has the sign bit set. (`minss` and `maxss` are different: they return the second operand if any operand is a NaN, even if the second one is a number.) A program must not depend on any of this.

## A.5 Rounding

### The five attributes

Let $F$ be the set of finite numbers of the format, without the limit $e_{max}$ on the exponent. For a real $x$, let $`x^- = \max\{y \in F : y \le x\}`$ and $`x^+ = \min\{y \in F : y \ge x\}`$. If $x \in F$, the result is $x$ in every direction. Otherwise, Table A.12 defines the result, and Figure A.4 shows it for two ties.

**Table A.12** The rounding-direction attributes (4.3).

| attribute | result | C23 macro | RISC-V `rm` |
|---|---|---|---|
| roundTiesToEven | the nearer one of $x^-$ and $x^+$. In a tie, the one with an even last digit | `FE_TONEAREST` | 0, `rne` |
| roundTowardZero | $x^-$ for $x > 0$, $x^+$ for $x < 0$ | `FE_TOWARDZERO` | 1, `rtz` |
| roundTowardNegative | $x^-$ | `FE_DOWNWARD` | 2, `rdn` |
| roundTowardPositive | $x^+$ | `FE_UPWARD` | 3, `rup` |
| roundTiesToAway | the nearer one. In a tie, the one with the larger magnitude | `FE_TONEARESTFROMZERO` | 4, `rmm` |

The default for binary formats shall be roundTiesToEven. All five are required for decimal formats. For binary formats, roundTiesToAway is optional, and neither Arm nor x86 can select it for ordinary arithmetic.

<figure>
<img src="../figures/figA-4.svg" width="680" alt="Two parts of the number line, around minus N and N, where N is two to the 24. The neighbors are N and N + 2, and the exact value N + 1 lies in the middle. Arrows show the results. TiesToEven goes to N on both sides, TowardZero to N, TiesToAway to N + 2, TowardNegative to minus N minus 2 on the left and to N on the right, TowardPositive to minus N on the left and to N + 2 on the right.">
<figcaption><b>Figure A.4</b> The two ties next to ±2<sup>24</sup> in binary32. The neighbors are 2 apart. The last two rows are the only ones that treat the two signs differently.</figcaption>
</figure>

**Table A.13** Integers and halves rounded to binary32. $N$ is $2^{24} = 16777216$, and an entry $+2$ means $N + 2$ for a positive row and $-(N + 2)$ for a negative one. All these results raise inexact.

| exact | TiesToEven | TowardZero | TowardNegative | TowardPositive | TiesToAway |
|---|---|---|---|---|---|
| $N + \frac{1}{2}$ | 0 | 0 | 0 | +2 | 0 |
| $N + 1$ | 0 | 0 | 0 | +2 | +2 |
| $N + \frac{3}{2}$ | +2 | 0 | 0 | +2 | +2 |
| $N + 3$ | +4 | +2 | +2 | +4 | +4 |
| $-(N + \frac{1}{2})$ | 0 | 0 | +2 | 0 | 0 |
| $-(N + 1)$ | 0 | 0 | +2 | 0 | +2 |
| $-(N + \frac{3}{2})$ | +2 | 0 | +2 | 0 | +2 |
| $-(N + 3)$ | +4 | +2 | +4 | +2 | +4 |

### Overflow

Let $\hat{x}$ be the exact result rounded to $p$ digits *as if the exponent were not limited*. The overflow exception is signaled if and only if $\lvert \hat{x} \rvert > \Omega$ (7.4). For the direction toward zero this means that a result between $\Omega$ and $b^{e_{max}+1}$ is inexact, but not an overflow.

**Table A.14** When a positive exact result $x$ overflows, and what is delivered. For negative $x$, exchange roundTowardPositive and roundTowardNegative, and change the signs.

| attribute | overflow if | in binary32 | delivered |
|---|---|---|---|
| roundTiesToEven, roundTiesToAway | $x \ge b^{e_{max}} (b - \frac{1}{2} b^{1-p})$ | $x \ge 2^{128} - 2^{103}$ | $+\infty$ |
| roundTowardPositive | $x > \Omega$ | $x > 2^{128} - 2^{104}$ | $+\infty$ |
| roundTowardZero, roundTowardNegative | $x \ge b^{e_{max} + 1}$ | $x \ge 2^{128}$ | $\Omega$ |

An overflow raises two flags, overflow and inexact. Figure A.5 shows the three cases.

<figure>
<img src="../figures/figA-5.svg" width="680" alt="The number line at the end of binary32. Marks at two to the 128 minus three, two, and one times two to the 104; the last one is the largest number, Omega. Two to the 128 is one step further and is not in the format. The middle between them is the threshold. Rounding to nearest: below the threshold Omega, from the threshold on infinity with overflow. Toward positive: infinity right after Omega. Toward zero: always Omega, and overflow only from two to the 128 on.">
<figcaption><b>Figure A.5</b> The end of binary32, to scale. 2<sup>128</sup> is not a number of the format. The middle between Ω and 2<sup>128</sup> is the threshold of rounding to nearest.</figcaption>
</figure>

### Tininess and underflow

A result is **tiny** if it is not zero and lies strictly between $-b^{e_{min}}$ and $b^{e_{min}}$. For binary formats, the implementation chooses which value is tested (7.5). It must use the same choice for all operations.

- **Before rounding:** the exact result.
- **After rounding:** $\hat{x}$, the exact result rounded to $p$ digits as if the exponent were not limited. This is not the delivered result.

Decimal formats test before rounding. The underflow flag is raised if the result is tiny *and* the delivered result is inexact. A tiny exact result signals underflow without raising a flag. The choice never changes the delivered number.

The two tests differ only if $\lvert x \rvert < b^{e_{min}}$ and $\lvert \hat{x} \rvert = b^{e_{min}}$. In rounding to nearest in binary32 this is the interval $2^{-126}(1 - 2^{-25}) \le \lvert x \rvert < 2^{-126}$ (Figure A.6).

**Table A.15** Flags of conversions from binary64 to binary32 near $2^{-126}$, in roundTiesToEven. The first test is used by Arm, the second by RISC-V and x86.

| exact | delivered | test before rounding | test after rounding |
|---|---|---|---|
| $2^{-126}(1 - 2^{-24})$ | `00800000` | UF, NX | UF, NX |
| $2^{-126}(1 - 3 \times 2^{-26})$ | `00800000` | UF, NX | UF, NX |
| $2^{-126}(1 - 2^{-25})$ | `00800000` | UF, NX | NX |
| $2^{-126}(1 - 2^{-26})$ | `00800000` | UF, NX | NX |
| $2^{-127}$ | `00400000` | none | none |

<figure>
<img src="../figures/figA-6.svg" width="680" alt="The number line just below two to the -126. Upper grid, the numbers of the format, 2 to the -149 apart: 007FFFFF and 00800000. Lower grid, 24 digits without a limit of the exponent, twice as fine: one more mark in the middle. Exact results from the middle of its last gap up to two to the -126 round to two to the -126 in the lower grid: they are tiny before rounding, but not after.">
<figcaption><b>Figure A.6</b> Just below 2<sup>−126</sup>, to scale. The lower grid decides the test after rounding, and the upper one gives the result. Exact results in the shaded interval are tiny before rounding only.</figcaption>
</figure>

## A.6 Operations

### The general rule

Unless the standard says otherwise, an operation with a numerical result behaves *as if* it computed the exact result with unlimited range and precision and then rounded it once to the destination format (5.1). This is **correct rounding**. It makes each required operation reproducible on every machine. An operation is **homogeneous** if operands and result have the same format. A **formatOf** operation has a result format that is independent of the formats of its operands. For example, the standard requires the addition of two binary64 numbers with one rounding to binary32.

**Table A.16** The operations of clause 5, all required except quantum.

| group | signals exceptions | operations |
|---|---|---|
| general-computational, homogeneous | yes | roundToIntegral in five directions, roundToIntegralExact, nextUp, nextDown, remainder, scaleB, logB. Decimal: quantize, quantum |
| general-computational, formatOf | yes | addition, subtraction, multiplication, division, squareRoot, fusedMultiplyAdd, convertFromInt, convertFormat, conversions from and to decimal and hexadecimal text |
| general-computational, result is an integer | yes | convertToInteger and convertToIntegerExact, each in five directions |
| quiet-computational, sign bit | no | copy, negate, abs, copySign |
| quiet-computational, decimal | no | encodeDecimal, decodeDecimal, encodeBinary, decodeBinary |
| signaling-computational | yes | 22 comparisons (Table A.20) |
| non-computational, classification | no | class, isSignMinus, isNormal, isFinite, isZero, isSubnormal, isInfinite, isNaN, isSignaling, isCanonical, radix, totalOrder, totalOrderMag. Decimal: sameQuantum |
| non-computational, environment | no | is754version1985, is754version2008, is754version2019, lowerFlags, raiseFlags, testFlags, testSavedFlags, restoreFlags, saveAllFlags |

### Definitions

- **fusedMultiplyAdd**$(x, y, z)$ is $x \times y + z$, rounded once. The product itself never overflows, underflows, or rounds.
- **remainder**$(x, y)$ for finite $x$ and $y \ne 0$ is $r = x - y \times n$, where $n$ is the integer nearest to $x / y$, and the even one in a tie. It is always exact, $\lvert r \rvert \le \lvert y \rvert / 2$, and a zero result has the sign of $x$. The direction of rounding has no influence. C's `fmod` uses the truncated quotient instead.
- **roundToIntegral** returns an integral value in the same format. The five versions with a direction in the name never signal inexact. **roundToIntegralExact** uses the current direction and signals inexact if the value changes. Every number with $\lvert x \rvert \ge 2^{p-1}$ is already integral.
- **nextUp**$(x)$ is the least number of the format that is greater than $x$. Special cases: nextUp$(\pm 0) = \eta$, nextUp$(-\eta) = -0$, nextUp$(\Omega) = +\infty$, nextUp$(+\infty) = +\infty$, nextUp$(-\infty) = -\Omega$. **nextDown**$(x) = -$nextUp$(-x)$. Only a signaling NaN signals.
- **scaleB**$(x, n)$ is $x \times b^n$, rounded once. **logB**$(x)$ is the exponent $e$ of $x$ as if the format had no smallest exponent, so logB$(\eta) = e_{min} - p + 1$.
- **negate**, **abs**, and **copySign** change the sign bit only, also for a NaN, and signal nothing. negate$(x)$ is not $0 - x$: for $x = +0$ the results are $-0$ and $+0$.
- **quantize**$(x, y)$, decimal only, gives $x$ the quantum of $y$ and rounds if necessary.

**Table A.17** remainder and `fmod`.

| $x$ | $y$ | $n$ | remainder | $n$ of `fmod` | `fmod` |
|---|---|---|---|---|---|
| 5 | 3 | 2 | -1 | 1 | 2 |
| 7 | 2 | 4 | -1 | 3 | 1 |
| 5 | 2 | 2 | 1 | 2 | 1 |
| -6 | 3 | -2 | -0 | -2 | -0 |
| 10 | 0.1 in binary64 | 100 | $-5.55 \times 10^{-16}$ | 99 | $y - 5.55 \times 10^{-16}$ |

**Table A.18** roundToIntegral. The columns are in the order of Table A.12.

| $x$ | TiesToEven | TowardZero | TowardNegative | TowardPositive | TiesToAway |
|---|---|---|---|---|---|
| 2.5 | 2 | 2 | 2 | 3 | 3 |
| 3.5 | 4 | 3 | 3 | 4 | 4 |
| -2.5 | -2 | -2 | -3 | -2 | -3 |
| -0.5 | -0 | -0 | -1 | -0 | -1 |
| 2.7 | 3 | 2 | 2 | 3 | 3 |
| -2.7 | -3 | -2 | -3 | -2 | -3 |

### Minimum and maximum

The edition of 2008 required minNum and maxNum, which prefer a number to a quiet NaN but return a NaN for a signaling one. For this reason minNum is not associative. The edition of 2019 removed both and recommends new operations (9.6). **minimum** and **maximum** return a NaN if an operand is a NaN. **minimumNumber** and **maximumNumber** return the number if there is one. All of them order $-0$ below $+0$. A signaling NaN always signals invalid. Four more, such as minimumMagnitude, compare absolute values first.

**Table A.19** Minimum operations in binary32. An asterisk marks results with the invalid flag. The last column is Arm's `fminnm`. The edition of 2008 left the sign of a zero open.

| operands | minimum | minimumNumber | minNum (2008) |
|---|---|---|---|
| (1, 2) | 1 | 1 | 1 |
| ($-0$, $+0$) | $-0$ | $-0$ | $-0$ |
| ($q_1$, 1) | NaN | 1 | 1 |
| ($s_1$, 1) | NaN\* | 1\* | NaN\* |
| ($q_1$, $s_2$) | NaN\* | NaN\* | NaN\* |

RISC-V: `fmin.s` is minimumNumber, and `fminm.s` (extension Zfa) is minimum. Arm: `fmin` is minimum, and `fminnm` is minNum of 2008. The function `fmin` of C23 is minNum, `fminimum` is minimum, and `fminimum_num` is minimumNumber.

### Recommended operations

Clause 9 recommends further operations. None of them is required for conformance.

- **Functions** (9.2) such as exp, log, sinPi, pow, and hypot. A conforming version rounds correctly for all operands. The usual C libraries do not promise this, and C23 does not require it.
- **Augmented operations** (9.5): augmentedAddition, augmentedSubtraction, and augmentedMultiplication return two numbers, $h$ and $l$. $h$ is the result rounded with **roundTiesTowardZero**, and $l$ is the exact error of $h$, whenever it can be represented. In a tie, roundTiesTowardZero takes the neighbor with the smaller magnitude. It exists for these operations only. With it, sums that do not depend on the order can be built. Section 6.5 shows another way.
- **Reductions** (9.4): sum, dot product, sum of squares, sum of absolute values, and scaled products of vectors. The order of evaluation is free, so these are *not* reproducible.
- **Payload operations** (9.7): getPayload, setPayload, setPayloadSignaling.

## A.7 Comparison and total order

### Four relations

For two data, exactly one of four relations holds: *less*, *equal*, *greater*, or *unordered*. Unordered holds if at least one operand is a NaN. $-0$ equals $+0$, and infinities of the same sign are equal. A predicate is a set of relations, and it is true if the actual relation is in the set. The 22 predicates of the standard come in two kinds (5.11). A **quiet** predicate signals invalid only for a signaling NaN. A **signaling** predicate signals invalid for every NaN.

**Table A.20** The 22 comparison predicates. L, E, G, and U are the relations less, equal, greater, and unordered.

| predicate | true for | signals for a quiet NaN | C23 |
|---|---|---|---|
| compareQuietEqual | E | no | `x == y` |
| compareQuietNotEqual | L G U | no | `x != y` |
| compareSignalingEqual | E | yes | `iseqsig(x, y)` |
| compareSignalingNotEqual | L G U | yes | `!iseqsig(x, y)` |
| compareSignalingGreater | G | yes | `x > y` |
| compareSignalingGreaterEqual | E G | yes | `x >= y` |
| compareSignalingLess | L | yes | `x < y` |
| compareSignalingLessEqual | L E | yes | `x <= y` |
| compareSignalingNotGreater | L E U | yes | `!(x > y)` |
| compareSignalingLessUnordered | L U | yes | `!(x >= y)` |
| compareSignalingNotLess | E G U | yes | `!(x < y)` |
| compareSignalingGreaterUnordered | G U | yes | `!(x <= y)` |
| compareQuietGreater | G | no | `isgreater(x, y)` |
| compareQuietGreaterEqual | E G | no | `isgreaterequal(x, y)` |
| compareQuietLess | L | no | `isless(x, y)` |
| compareQuietLessEqual | L E | no | `islessequal(x, y)` |
| compareQuietUnordered | U | no | `isunordered(x, y)` |
| compareQuietNotGreater | L E U | no | `!isgreater(x, y)` |
| compareQuietLessUnordered | L U | no | `!isgreaterequal(x, y)` |
| compareQuietNotLess | E G U | no | `!isless(x, y)` |
| compareQuietGreaterUnordered | G U | no | `!islessequal(x, y)` |
| compareQuietOrdered | L E G | no | `!isunordered(x, y)` |

The negation of a predicate changes the answer, but not the signals. So `!(x < y)` is true for E, G, and U and still signals for a quiet NaN, while `x >= y` is false for U.

### totalOrder

totalOrder$(x, y)$ (5.10) orders all data of a format, including NaNs and the two zeros. It signals nothing. Figure A.7 shows the order for binary32. totalOrder is true in these cases:

1. $x < y$.
2. $x = y$ as numbers: $-0$ comes before $+0$. Two decimal members of one cohort are ordered by exponent. The smaller exponent comes first if they are positive, the larger one if they are negative.
3. One operand is a NaN: a NaN with the sign bit set comes before every number, and one without it comes after every number.
4. Both are NaNs: negative before positive. Among positive ones signaling before quiet, among negative ones quiet before signaling. The order within one kind is defined by the implementation.
5. $x$ and $y$ are identical.

<figure>
<img src="../figures/figA-7.svg" width="680" alt="The total order of binary32 from top to bottom in ten groups: −qNaN from FFFFFFFF to FFC00000, −sNaN from FFBFFFFF to FF800001, −∞ from FF800000, −numbers from FF7FFFFF to 80000001, −0 from 80000000, +0 from 00000000, +numbers from 00000001 to 7F7FFFFF, +∞ from 7F800000, +sNaN from 7F800001 to 7FBFFFFF, +qNaN from 7FC00000 to 7FFFFFFF. The key rises from 00000000 to FFFFFFFF. The pattern, read as an unsigned integer, falls in the upper half and rises in the lower half.">
<figcaption><b>Figure A.7</b> The total order of binary32. Read as unsigned integers, the patterns fall in the upper half and rise in the lower half. The key complements the negative ones and sets the first bit of the positive ones, so it rises from the top to the bottom.</figcaption>
</figure>

For binary formats, an integer comparison is enough. With this key, totalOrder(x, y) is `key(x) <= key(y)`, and NaNs of one kind are ordered by payload:

```c
uint32_t key(uint32_t u) { return u >> 31 ? ~u : u | 0x80000000; }
```

totalOrderMag$(x, y)$ is totalOrder$(\lvert x \rvert, \lvert y \rvert)$.

## A.8 Exceptions

### The five exceptions

**Table A.21** Condition, default result, and flags. In RISC-V's `fcsr`, the flags are bits 4 to 0 in this order.

| exception | signaled if and only if | default result | flags raised |
|---|---|---|---|
| invalid operation (7.2) | the operation has no useful result (Table A.22) | a quiet NaN, if the result is floating point | NV |
| divideByZero (7.3) | an *exact* infinite result comes from finite operands | $\pm\infty$: for $x / 0$ the exclusive OR of the signs, for logB$(0)$ it is $-\infty$ | DZ |
| overflow (7.4) | $\lvert \hat{x} \rvert > \Omega$ | $\pm\infty$ or $\pm\Omega$ (Table A.14) | OF, NX |
| underflow (7.5) | the result is tiny | the rounded result, which can be 0, subnormal, or $\pm b^{e_{min}}$ | UF and NX if inexact, otherwise none |
| inexact (7.6) | the rounded result differs from the exact one, also in an overflow and in an underflow with rounding. Exceptions: roundToIntegral with a direction in its name, and convertToInteger, never signal it | the rounded result | NX |

One operation raises at most two flags, and only in the combinations OF with NX and UF with NX. A flag stays raised until the program lowers it. A program begins with all flags lowered.

**Table A.22** All invalid operations. The examples are in binary32, except for quantize.

| operation | example | result |
|---|---|---|
| any general-computational operation with a signaling NaN. Conversions to text need not signal if they write `snan` | $s_1 + 1$ | quiet NaN |
| $0 \times \infty$ | $0 \times (+\infty)$ | quiet NaN |
| fusedMultiplyAdd$(0, \infty, z)$ and $(\infty, 0, z)$. If $z$ is a quiet NaN, the signal is optional | $0 \times \infty + 1$ | quiet NaN |
| difference of infinities, also in fusedMultiplyAdd | $(+\infty) - (+\infty)$ | quiet NaN |
| $0 / 0$ and $\infty / \infty$ | $0 / 0$ | quiet NaN |
| remainder$(x, y)$ with $y = 0$ or infinite $x$, and no NaN | remainder$(1, 0)$ | quiet NaN |
| $\sqrt{x}$ with $x < 0$. $-0$ is allowed | $\sqrt{-1}$ | quiet NaN |
| quantize, if the result does not fit, or if one operand is finite and the other infinite | quantize$(1, \infty)$ | quiet NaN |
| comparison with a signaling NaN | `s1 == 1` | false |
| conversion to an integer of a NaN, an infinity, or a value out of range | `(int)NAN` | not defined |
| signaling comparison with an unordered pair | `q1 < 1` | false |
| logB of 0, $\infty$, or NaN with an integer result | `ilogbf(0)` | outside the range of exponents |

### Alternate handling

The default handling, which delivers a result, raises a flag, and continues, is the only one that is required. Clause 8 recommends that languages offer others for a block of a program:

- **Resuming:** raiseNoFlag, mayRaiseFlag, recordException, substitute$(x)$ and substituteXor$(x)$, which replace the result, and abruptUnderflow, which replaces a tiny result by zero or by $\pm b^{e_{min}}$, depending on the direction.
- **Immediate or delayed:** leave the block at the exception, or run a handler when the block ends.

C23 supports none of them in its Annex F. RISC-V has no traps for floating-point exceptions. Programs test the flags instead.

## A.9 Results for special operands

In the tables of this section, $x$ and $y$ are finite and greater than zero, and R means the exact result, rounded as in Section A.5. If an operand is a NaN, the result is a quiet NaN, so NaNs are left out. "NaN" in a table is always an invalid operation.

**Table A.23** Addition, first operand on the left. For $u - v$, use $u + (-v)$.

|  | $-\infty$ | $-y$ | $-0$ | $+0$ | $+y$ | $+\infty$ |
|---|---|---|---|---|---|---|
| $-\infty$ | $-\infty$ | $-\infty$ | $-\infty$ | $-\infty$ | $-\infty$ | NaN |
| $-x$ | $-\infty$ | R | $-x$ | $-x$ | R (a) | $+\infty$ |
| $-0$ | $-\infty$ | $-y$ | $-0$ | $+0$ (b) | $+y$ | $+\infty$ |
| $+0$ | $-\infty$ | $-y$ | $+0$ (b) | $+0$ | $+y$ | $+\infty$ |
| $+x$ | $-\infty$ | R (a) | $+x$ | $+x$ | R | $+\infty$ |
| $+\infty$ | NaN | $+\infty$ | $+\infty$ | $+\infty$ | $+\infty$ | $+\infty$ |

(a) R can be exactly zero. Then it is $+0$, or $-0$ under roundTowardNegative.

(b) $-0$ under roundTowardNegative.

**Table A.24** Multiplication.

|  | $-\infty$ | $-y$ | $-0$ | $+0$ | $+y$ | $+\infty$ |
|---|---|---|---|---|---|---|
| $-\infty$ | $+\infty$ | $+\infty$ | NaN | NaN | $-\infty$ | $-\infty$ |
| $-x$ | $+\infty$ | R | $+0$ | $-0$ | R | $-\infty$ |
| $-0$ | NaN | $+0$ | $+0$ | $-0$ | $-0$ | NaN |
| $+0$ | NaN | $-0$ | $-0$ | $+0$ | $+0$ | NaN |
| $+x$ | $-\infty$ | R | $-0$ | $+0$ | R | $+\infty$ |
| $+\infty$ | $-\infty$ | $-\infty$ | NaN | NaN | $+\infty$ | $+\infty$ |

**Table A.25** Division, dividend on the left. An asterisk marks divideByZero.

| $x / y$ | $-\infty$ | $-y$ | $-0$ | $+0$ | $+y$ | $+\infty$ |
|---|---|---|---|---|---|---|
| $-\infty$ | NaN | $+\infty$ | $+\infty$ | $-\infty$ | $-\infty$ | NaN |
| $-x$ | $+0$ | R | $+\infty$\* | $-\infty$\* | R | $-0$ |
| $-0$ | $+0$ | $+0$ | NaN | NaN | $-0$ | $-0$ |
| $+0$ | $-0$ | $-0$ | NaN | NaN | $+0$ | $+0$ |
| $+x$ | $-0$ | R | $-\infty$\* | $+\infty$\* | R | $+0$ |
| $+\infty$ | NaN | $-\infty$ | $-\infty$ | $+\infty$ | $+\infty$ | NaN |

**Square root:** $\sqrt{+\infty} = +\infty$, $\sqrt{\pm 0} = \pm 0$, and the square root of a negative number or of $-\infty$ is an invalid operation. If the result has the format of the operand, a square root never overflows or underflows.

**Fused multiply-add** $x \times y + z$, here for *all* operands. The first rule that applies gives the result:

1. $0 \times \infty$: a quiet NaN and invalid. If $z$ is a quiet NaN, the implementation decides whether invalid is signaled. RISC-V and Arm signal it, x86 does not.
2. An operand is a NaN: a quiet NaN, and invalid if one of them is signaling.
3. $x \times y$ is infinite: that infinity, but if $z$ is the opposite infinity, NaN and invalid.
4. $z$ is infinite: $z$.
5. The exact value of $x \times y + z$ is not zero: this value, rounded once.
6. It is zero: if $x \times y$ and $z$ are both zeros with the same sign, that sign. Otherwise $+0$, or $-0$ under roundTowardNegative.

## A.10 Conversions

### Between formats

A conversion to a wider format of the same radix is exact. A conversion to a narrower one rounds once and can signal overflow, underflow, and inexact. A signaling NaN signals invalid and becomes quiet. Conversions between radix 2 and radix 10 shall be correctly rounded.

### Between floating point and integers

An integer converts exactly if it can be represented, and otherwise it is rounded in the current direction. All integers up to $b^p$ in magnitude can be represented.

In the other direction, the value is first rounded to an integer, in the direction that the operation names. If the *rounded* value does not fit, or if the operand is infinite or a NaN, the operation signals invalid, and the standard does not define the result. convertToInteger never signals inexact, and convertToIntegerExact does so if the value changes. In C, the cast rounds toward zero, and a value that does not fit is undefined behavior (C23, 6.3.1.4).

**Table A.26** Conversion to 32-bit integers toward zero, by the instructions of three architectures. The column "flag" is the same for all of them.

| value | RISC-V `fcvt.w.s` | Arm `fcvtzs` | x86 `cvttss2si` | flag |
|---|---|---|---|---|
| 2.9 | 2 | 2 | 2 | NX |
| -2.9 | -2 | -2 | -2 | NX |
| -0.5 | 0 | 0 | 0 | NX |
| $10^{10}$ | $2^{31} - 1$ | $2^{31} - 1$ | $-2^{31}$ | NV |
| $-10^{10}$ | $-2^{31}$ | $-2^{31}$ | $-2^{31}$ | NV |
| $+\infty$ | $2^{31} - 1$ | $2^{31} - 1$ | $-2^{31}$ | NV |
| $-\infty$ | $-2^{31}$ | $-2^{31}$ | $-2^{31}$ | NV |
| NaN | $2^{31} - 1$ | 0 | $-2^{31}$ | NV |

### Between binary formats and text

Let a binary number with precision $p$ be written with $n$ significant decimal digits, and let all conversions round to nearest.

- **Binary to decimal to binary** returns the original number for every number of the format if $10^{n-1} > 2^p$. The smallest such $n$ is

$$P_{min} = 1 + \lceil p \log_{10} 2 \rceil.$$

- **Decimal to binary to decimal** returns the original digits for every decimal number with $n$ digits, within the range of the *normal* numbers, if $2^{p-1} > 10^n$. Subnormal numbers have fewer digits: in binary32, 1.23456e-42 comes back as 1.23454e-42. The largest such $n$ is $\lfloor (p-1) \log_{10} 2 \rfloor$.

**Table A.27** Digits for exact round trips.

| format | $p$ | $P_{min}$: digits so that the number survives | digits so that the text survives |
|---|---|---|---|
| binary16 | 11 | 5 | 3 |
| bfloat16 | 8 | 4 | 2 |
| binary32 | 24 | 9 | 6 |
| binary64 | 53 | 17 | 15 |
| binary128 | 113 | 36 | 33 |

The reason lies in the distances. Text with $n$ digits separates all binary numbers only if neighboring texts are everywhere closer together than neighboring binary numbers. Both distances jump, one at powers of 10, the other at powers of 2. Relative to the number, the decimal distance lies between $10^{-n}$ and $10^{1-n}$, and the binary distance between $2^{-p}$ and $2^{1-p}$. The worst cases meet somewhere, so $10^{1-n} < 2^{-p}$ is needed (Figure A.8).

<figure>
<img src="../figures/figA-8.svg" width="680" alt="Logarithmic axes. Horizontal: numbers from 1 to 100,000. Vertical: the distance to the next number, divided by the number. The line of binary32 is a sawtooth between two to the -24 and two to the -23. Text with 6 digits lies completely above it, text with 9 digits completely below it, and text with 8 digits crosses it.">
<figcaption><b>Figure A.8</b> Distances between neighbors, divided by the number, on a logarithmic scale. Nine digits are always finer than binary32, and six are always coarser. Eight digits are coarser in some places, for example just above 1,000.</figcaption>
</figure>

An example: the binary32 number `447A0001` is 1000.00006103515625. With 8 digits it becomes 1000.0001, and this is read as `447A0002`. With 9 digits, 1000.00006 leads back to `447A0001`.

The standard requires correct rounding in both directions for up to $H$ digits, where $H$ is at least 3 larger than the largest $P_{min}$ of the supported binary formats. It recommends that there is no limit (5.12.2). Text with a hexadecimal significand, as in `0x1.99999ap-4`, is exact for binary formats.

### Double rounding

Rounding first to $p'$ digits and then to $p < p'$ digits can differ from rounding once. For this, the first rounding must produce a tie of the second one, as in Figure A.9.

<figure>
<img src="../figures/figA-9.svg" width="680" alt="Above, two ways from the text 1.0000000596046447753906251 to binary32. Directly: 3F800001. Through binary64: 3FF0000010000000, exactly the middle, then 3F800000. Below, the number line from 3F800000 to 3F800001 with the middle, 1 plus two to the -24. The exact value lies a little to the right of the middle. The first rounding moves it onto the middle, the second one to the even neighbor on the left.">
<figcaption><b>Figure A.9</b> The number 1.0000000596046447753906251 on two ways to binary32. Its distance from the middle is 10<sup>−25</sup>, which is lost in binary64. Lower part: the area around the middle, enlarged, not to scale.</figcaption>
</figure>

With the text of Figure A.9, `(float)strtod(s, 0)` gives `3F800000`, and a correct `strtof(s, 0)` gives `3F800001`. The `strtof` of newlib, the library of our RISC-V compiler, gives `3F800000`. It rounds twice.

For operations on numbers *with precision $p$*, double rounding is harmless if the intermediate format is wide enough and nothing underflows or overflows. For $+$, $-$, $\times$, $/$, and $\sqrt{\ }$ together, the condition is

$$p' \ge 2p + 2.$$

**Table A.28** The smallest $p'$ that is harmless in roundTiesToEven, found by trying all pairs of significands for $p$ = 4 to 7.

| operation | $+$ and $-$ | $\times$ | $/$ | $\sqrt{\ }$ |
|---|---|---|---|---|
| smallest $p'$ | $2p+1$ | $2p$ | $2p$ | $2p+2$ |

So bfloat16 ($p = 8$) and binary16 ($p = 11$) can be computed in binary32 ($p' = 24$), and binary32 in binary64 ($53 \ge 50$). binary64 in the x87 format cannot, since $64 < 108$: $1 + (2^{-53} + 2^{-66})$ is 1 there after storing, and $1 + 2^{-52}$ in SSE. No width is enough for a fused multiply-add, because its three operands can have any distance.

## A.11 Expressions and reproducibility

The standard defines single operations. How an expression becomes a sequence of operations is defined by the programming language (clause 10).

- Every operation has a destination format. For intermediate results, the language defines it. In C, `FLT_EVAL_METHOD` is 0 if each operation uses its own type, 1 if `float` is computed as `double`, and 2 if everything is computed as `long double`.
- A value that was assigned to a variable shall be used in the format of the variable, even if a wider value still exists in a register.
- By default, a compiler should keep the **literal meaning** of the source: the order of operations, the formats, and the flags. It may reorder only if results and flags stay the same.

**Table A.29** Which replacements keep all results, for all operands except signaling NaNs. "All" means all five directions. The payload and the sign of a NaN do not count.

| source | replacement | allowed in | counterexample |
|---|---|---|---|
| $x + y$ | $y + x$ | all |  |
| $x - y$ | $x + (-y)$ | all |  |
| $x \times 1$ | $x$ | all |  |
| $x / 2$ | $x \times 0.5$ | all |  |
| $x + x$ | $2 \times x$ | all |  |
| $x - 0$ | $x$ | all but toward $-\infty$ | under roundTowardNegative, $(+0) - (+0) = -0$ |
| $x + 0$ | $x$ | toward $-\infty$ only | $(-0) + (+0) = +0$ |
| $0 - x$ | $-x$ | toward $-\infty$ only | $0 - (+0) = +0$ |
| $-(x - y)$ | $y - x$ | none | $x = y$ gives $-0$ and $+0$ |
| $(x + y) + z$ | $x + (y + z)$ | none | $(10^{20} - 10^{20}) + 1$ and $10^{20} + (-10^{20} + 1)$ in binary64 |
| $x / 3$ | $x \times \mathrm{fl}(1/3)$ | none | 1/3 is not in the format, two roundings |
| $x - x$ | $0$ | none | $x = \infty$ or NaN, and $-0$ under roundTowardNegative |
| $x \times 0$ | $0$ | none | $x$ negative, $\infty$, or NaN |
| $x / x$ | $1$ | none | $x = 0$, $\infty$, or NaN |

The fusion of `a * b + c` into one operation also changes results. A language should allow it only on request or with a switch. C has `#pragma STDC FP_CONTRACT`.

A program gives the same numbers, and the same flags for invalid, division by zero, and overflow, on every conforming system if it does the following (clause 11):

- It uses only operations of clause 5, or correctly rounded operations of clause 9, in interchange formats.
- It never converts a NaN, an infinity, or a number out of range to an integer (Table A.26 shows three different results).
- Its conversions from and to decimal text are correctly rounded for any number of digits.
- The language has one fixed rule for the formats of intermediate results, and no value-changing optimization is active.
- It does not use signaling NaNs, and it does not depend on the payload or sign of a NaN.
- It does not depend on the flags for underflow and inexact. Table A.15 shows why.
- It does not use $0 \times \infty + \mathrm{NaN}$ in a fused multiply-add.
- It uses only the default handling of exceptions.
- With decimal formats, it does not depend on the encoding, nor on the quantum where clause 9 leaves it open.

## A.12 Error bounds and exact results

In this section, $b = 2$, $u = 2^{-p}$, $\mathrm{fl}$ is roundTiesToEven, and all operands are finite numbers of the format $F$. "No underflow" means that the exact result is zero or at least $2^{e_{min}}$ in magnitude. No operation overflows. The statements are given without proof. For proofs, see the works under References.

**1. Standard model.** For $`\circ \in \{+, -, \times, /\}`$ and for $\sqrt{\ }$ (and for any real $z$ in place of $x \circ y$), without underflow,

$$\mathrm{fl}(x \circ y) = (x \circ y)(1 + \delta), \qquad \lvert \delta \rvert \le \frac{u}{1 + u} < u.$$

Also $`\lvert \mathrm{fl}(z) - z \rvert \le \frac{1}{2}\, \mathrm{ulp}(z)`$. In the three directed roundings, $\lvert \delta \rvert < 2u$ and the error is less than one ulp.

**2. Underflow.** For $\times$ and $/$ in general, $\mathrm{fl}(z) = z(1 + \delta) + \epsilon$ with $\lvert \epsilon \rvert \le \eta / 2$, and one of $\delta$ and $\epsilon$ is zero. For $+$ and $-$, $\epsilon = 0$ always: if $\lvert x \pm y \rvert < 2^{e_{min} + 1}$, the result is exact.

**3. Monotonicity.** $z_1 \le z_2$ implies $\mathrm{fl}(z_1) \le \mathrm{fl}(z_2)$. Therefore, if $z$ lies between two numbers of the format, so does $\mathrm{fl}(z)$.

**4. Differences do not vanish.** $\mathrm{fl}(x - y) = 0$ if and only if $x = y$. This needs subnormal numbers.

**5. Sterbenz.** If $y / 2 \le x \le 2y$, then $x - y \in F$, and the subtraction is exact in every direction.

**6. Error of an addition.** $r = (x + y) - \mathrm{fl}(x + y)$ is in $F$. TwoSum computes it with six operations, without a condition on the sizes, and FastTwoSum with three if $\lvert x \rvert \ge \lvert y \rvert$:

```math
\begin{aligned} \text{TwoSum:}\quad & s = x + y,\; y' = s - x,\; r = (x - (s - y')) + (y - y') \\ \text{FastTwoSum:}\quad & s = x + y,\; r = y - (s - x) \end{aligned}
```

In directed roundings, $r$ is not always in $F$. Example in binary32, roundTowardPositive: $1 + 2^{-60}$ gives $1 + 2^{-23}$, and $r = 2^{-60} - 2^{-23}$ needs 37 bits.

**7. Error of a multiplication.** If $x \times y = 0$ or $e_x + e_y \ge e_{min} + p - 1$, then $x \times y - \mathrm{fl}(x \times y) \in F$, in every direction. fusedMultiplyAdd$(x, y, -\mathrm{fl}(x \times y))$ computes it. The exact product has at most $2p$ digits.

**8. Remainders.** Without underflow in the quotient or in the remainder, $x - y \times \mathrm{fl}(x / y) \in F$ in every direction, and $x - \mathrm{fl}(\sqrt{x})^2 \in F$ in rounding to nearest. This is the basis of correct division and square root with fused multiply-add.

**9. Exact cases.** All integers $\lvert n \rvert \le 2^p$ are in $F$. Multiplication by a power of 2 is exact without underflow. $\mathrm{fl}(\sqrt{\mathrm{fl}(x^2)}) = \lvert x \rvert$ without underflow.

**10. Sums.** If $\hat{s}$ is the sum of $x_1, \ldots, x_n$, added in any order with $n - 1$ operations, then

```math
\Bigl\lvert \hat{s} - \sum x_i \Bigr\rvert \le (n - 1)\, u \sum \lvert x_i \rvert,
```

and for a scalar product without underflow, $`\lvert \hat{s} - \sum x_i y_i \rvert \le n\, u \sum \lvert x_i y_i \rvert`$. Older books have $\gamma_{n-1} = \frac{(n-1)u}{1 - (n-1)u}$ in place of $(n-1)u$.

## A.13 C23 and RISC-V

### State

**Table A.30** The register `fcsr` of RISC-V.

| bits | field | content |
|---|---|---|
| 4 to 0 | `fflags` | NV (4), DZ (3), OF (2), UF (1), NX (0). Only software clears them |
| 7 to 5 | `frm` | the direction for instructions with `rm` = 7 (`dyn`): 0 to 4 as in Table A.12, others reserved |
| 31 to 8 | | reserved |

For example, `fcsr` is `0x61` after 1/3 in the direction 3: `frm` is 3 and NX is raised. Each arithmetic instruction has a field `rm` of its own, so one instruction can use a fixed direction without changing `frm`.

**NaN boxing.** If a register has more bits than the value, the upper bits shall all be 1. With the D extension, 1.0 in binary32 is stored as `FFFFFFFF3F800000`. An instruction for binary32 that finds other upper bits treats its operand as the canonical NaN. Only loads, stores, and the moves between integer and floating-point registers (`fmv.x.w`, `fmv.w.x`) copy the bits without this check. `fmv.s` stands for `fsgnj.s`, which does check.

C23 describes the connection to the standard in Annex F. A compiler that promises all of it defines `__STDC_IEC_60559_BFP__`. Apple clang 21 and our GCC for RISC-V do not define it. Code that reads flags or changes the direction needs `#pragma STDC FENV_ACCESS ON`. Clang respects it. GCC ignores it, says so only with `-Wall`, and at `-O2` it moves a division behind the call that tests the flags.

### Operations

**Table A.31** Operations in C23 (Table F.2 there) and in RISC-V. For binary64, replace `.s` by `.d`. (Zfa) marks instructions of that extension, and a dash means that several instructions or a library function are needed.

| operation | C23 | RISC-V |
|---|---|---|
| addition, subtraction | `+`, `-` | `fadd.s`, `fsub.s` |
| multiplication, division | `*`, `/` | `fmul.s`, `fdiv.s` |
| the same, narrower result | `fadd`, `fsub`, `fmul`, `fdiv` | - |
| squareRoot | `sqrt` | `fsqrt.s` |
| fusedMultiplyAdd | `fma` | `fmadd.s` |
| the same for $xy - z$, $-xy + z$, $-xy - z$ | `fma` with `-` | `fmsub.s`, `fnmsub.s`, `fnmadd.s` |
| remainder | `remainder`, `remquo` | - |
| roundToIntegralTiesToEven | `roundeven` | `fround.s` with `rne` (Zfa) |
| roundToIntegralTiesToAway | `round` | `fround.s` with `rmm` (Zfa) |
| roundToIntegralTowardZero | `trunc` | `fround.s` with `rtz` (Zfa) |
| roundToIntegralTowardPositive | `ceil` | `fround.s` with `rup` (Zfa) |
| roundToIntegralTowardNegative | `floor` | `fround.s` with `rdn` (Zfa) |
| roundToIntegralExact | `rint` | `froundnx.s` (Zfa) |
| nextUp, nextDown | `nextup`, `nextdown` | - |
| scaleB, logB | `scalbn`, `logb`, `ilogb` | - |
| convertFromInt | cast | `fcvt.s.w`, `fcvt.s.wu`, `fcvt.s.l`, `fcvt.s.lu` |
| convertToIntegerExact, five directions | `fromfpx`, `ufromfpx` | `fcvt.w.s`, `fcvt.wu.s`, `fcvt.l.s`, `fcvt.lu.s` with `rm` |
| convertToInteger, five directions | `fromfp`, `ufromfp` | - |
| convertFormat | cast | `fcvt.d.s`, `fcvt.s.d` |
| conversion from and to text | `strtod`, `printf` | - |
| copy, negate, abs | `+x`, `-x`, `fabs` | `fmv.s`, `fneg.s`, `fabs.s` |
| copySign | `copysign` | `fsgnj.s` |
| compareQuietEqual | `==` | `feq.s` |
| compareSignalingLess, LessEqual | `<`, `<=` | `flt.s`, `fle.s` |
| compareQuietLess, LessEqual | `isless`, `islessequal` | `fltq.s`, `fleq.s` (Zfa) |
| minimum, maximum | `fminimum`, `fmaximum` | `fminm.s`, `fmaxm.s` (Zfa) |
| minimumNumber, maximumNumber | `fminimum_num`, `fmaximum_num` | `fmin.s`, `fmax.s` |
| class | `fpclassify`, `signbit`, `issignaling` | `fclass.s` |
| totalOrder | `totalorder` | - |
| testFlags, lowerFlags, raiseFlags | `fetestexcept`, `feclearexcept`, `fesetexcept` | `frflags`, `fsflags` |
| get and set the direction | `fegetround`, `fesetround` | `frrm`, `fsrm` |
| copy of the bits | `memcpy` | `fmv.x.w`, `fmv.w.x` |

A cast to an integer rounds toward zero, but C23 leaves open whether it raises inexact (F.4), so it is not in the table. Without Zfa, GCC builds `isless` from `flt.s` and saves and restores the flags around it. This also hides the invalid flag of a signaling NaN, which the standard requires. RISC-V detects tininess after rounding, and never flushes subnormal numbers to zero. Its arithmetic never keeps a payload.

## A.14 Editions

**Table A.32** The editions of the standard.

| edition | also published as | main content |
|---|---|---|
| IEEE 754-1985 | IEC 559:1989 | radix 2 only. Single and double format, extended formats, four rounding directions, five exceptions, optional traps |
| IEEE 854-1987 | | the same rules for radix 2 and 10, without encodings |
| IEEE 754-2008 | ISO/IEC/IEEE 60559:2011 | replaces both. Decimal formats, binary16 and binary128, fusedMultiplyAdd, roundTiesToAway, totalOrder, minNum and maxNum, attributes in place of traps, reproducibility |
| IEEE 754-2019 | ISO/IEC 60559:2020 | corrections and clearer text. minNum and maxNum replaced, augmented operations and more functions recommended |

A machine that rounds each operation directly to binary32 or binary64 gives the same results for $+$, $-$, $\times$, $/$, and $\sqrt{\ }$ under all editions, apart from the bits of NaNs and the underflow flag. But the edition of 1985 also allowed machines that round to an extended format first, such as the x87 unit. Their results can differ (Section A.10).

## References

1. Jean-Michel Muller and others, *Handbook of Floating-Point Arithmetic*, 2nd ed., Birkhäuser, 2018. For the theorems of Section A.12 and their proofs.
2. IEEE Std 754-2019, *IEEE Standard for Floating-Point Arithmetic*, IEEE, 2019. Clause 3, "Floating-point formats"; 4, "Attributes and rounding"; 5, "Operations"; 6, "Infinity, NaNs, and sign bit"; 7, "Exceptions and default exception handling"; 8, "Alternate exception handling attributes"; 9, "Recommended operations"; 10, "Expression evaluation"; 11, "Reproducible floating-point results".
3. ISO/IEC 9899:2024, *Programming Languages: C* (C23), cited from the draft N3220. Clauses 5.2.5.3.3, "Characteristics of floating types `<float.h>`"; 7.6, "Floating-point environment `<fenv.h>`"; 7.12, "Mathematics `<math.h>`"; Annex F, "ISO/IEC 60559 floating-point arithmetic".
4. RISC-V International, *The RISC-V Instruction Set Manual, Volume I: Unprivileged Architecture*, version 20260120, 2026. Chapter 21, the F extension; Chapter 22, the D extension; Chapter 26, the Zfa extension.
5. Open Compute Project, *OCP 8-bit Floating Point Specification (OFP8)*, Revision 1.0, 2023.
6. Open Compute Project, *OCP Microscaling Formats (MX) Specification*, Version 1.0, 2023.
7. Samuel A. Figueroa, "When is Double Rounding Innocuous?", *ACM SIGNUM Newsletter* 30(3), 1995, pp. 21–26. [doi:10.1145/221332.221334](https://doi.org/10.1145/221332.221334). The condition $2p + 2$.
8. Claude-Pierre Jeannerod and Siegfried M. Rump, "Improved Error Bounds for Inner Products in Floating-Point Arithmetic", *SIAM Journal on Matrix Analysis and Applications* 34(2), 2013, pp. 338–344. [doi:10.1137/120894488](https://doi.org/10.1137/120894488). The bounds without $\gamma$.
9. David W. Matula, "In-and-Out Conversions", *Communications of the ACM* 11(1), 1968, pp. 47–50. [doi:10.1145/362851.362887](https://doi.org/10.1145/362851.362887). The digits for round trips.
10. Mike Cowlishaw, "Densely Packed Decimal Encoding", *IEE Proceedings - Computers and Digital Techniques* 149(3), 2002, pp. 102–104. [doi:10.1049/ip-cdt:20020407](https://doi.org/10.1049/ip-cdt:20020407). DPD.
