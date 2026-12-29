# Chapter 35. Proofs checked in a few places

A referee gets a proof with a million pages. The referee tosses some coins, opens the proof at 168 places, reads one letter at each place, and says: "Wrong." Or: "I accept, and if the statement were false, I would have refused with a probability of more than one half." With ten times as many letters, the doubt is below 1 in 1,000. The number of letters does not depend on the length of the proof.

This sounds impossible. If a proof has one small mistake on page 731,204, how can a few random letters find it? They cannot. The trick is to write the proof in another way, in which a proof of a false statement cannot be *almost* right: the checks fail for a large part of all possible coins.

Chapter 34 stated the PCP theorem, which says that this can be done for each language in NP, with a proof of polynomial length. In this chapter, we prove a smaller relative from beginning to end. The number of questions is constant, but the proof is enormously long. You will build it, and your program will check a proof with $`2^{64}`$ bits. These are more than two million terabytes. You will never write down this proof, but a program can calculate each single bit when it is asked for.

By the end of the chapter you should be able to:

- write a word as a table in which each difference shows in half of all places;
- test with three questions whether an enormous table is nearly linear, and prove that the test works;
- read correct values from a table with mistakes;
- turn each problem in NP into quadratic equations with two values;
- build a verifier that reads 12 bits per round, and prove a bound for each possible lie;
- explain which step is missing between this theorem and the PCP theorem.

You need Chapters 20, 27, and 34. Section 35.7 also mentions results of Chapter 32.

## 35.1 A table in which differences show

Two words with 1,000 bits are equal, except for one bit. If you compare them at one random place, you miss the difference with probability 999/1000. Can we write the words in another way, such that different words are different in *many* places?

Yes, if we allow long tables. In this chapter, we add and multiply bits modulo 2, so 1 + 1 = 0, and + and − are the same. Take a word *x* with three bits, for example *x* = (1, 0, 1). For each *y* with three bits, write down the bit

```math
x \cdot y = x_1y_1 + x_2y_2 + x_3y_3 .
```

For *y* = (1, 1, 1), this is 1 + 0 + 1 = 0. For *y* = (1, 1, 0), it is 1 + 0 + 0 = 1. There are eight words *y*, so three bits become a table with eight bits.

<figure>
<img src="../figures/fig35-1.svg" width="680" alt="All eight linear functions of three bits: x = 000: 00000000; x = 100: 01010101; x = 010: 00110011; x = 110: 01100110; x = 001: 00001111; x = 101: 01011010; x = 011: 00111100; x = 111: 01101001">
<figcaption><b>Figure 35.1</b> The tables of all eight words <i>x</i> with three bits. Each row is one table. The words 101 and 011 differ in two bits, and their tables differ in four places (colored). Compare any other two rows: you always find four differences.</figcaption>
</figure>

<div class="thm" id="thm-35-1" data-status="definition" data-uses="27.8">

**Definition 35.1 (linear function, distance).** In this chapter, a **table** with *n* input bits is a function *f* from $`\mathbb{F}_2^n`$ to $`\mathbb{F}_2`$, for an *n* ≥ 1. It has $`2^n`$ **places**. It is **linear** if *f*(*a*) + *f*(*b*) = *f*(*a* + *b*) for all *a* and *b*.

The **distance** of two tables with *n* input bits is the number of places where they differ, divided by $`2^n`$.

</div>

<div class="thm" id="thm-35-2" data-status="proved" data-uses="35.1 27.11">

**Theorem 35.2 (linear functions).** (a) A table *f* with *n* input bits is linear if and only if there is an *x* in $`\mathbb{F}_2^n`$ with *f*(*y*) = *x* · *y* for all *y*. There is only one such *x*. We write $`L_x`$ for this function.

(b) If *x* ≠ *z*, the distance of $`L_x`$ and $`L_z`$ is exactly 1/2.

</div>
<div class="proof">

*Idea.* A linear function is determined by its values at the places with a single 1.

1. *(a)* If *f*(*y*) = *x* · *y*, then *f*(*a*) + *f*(*b*) = *x* · *a* + *x* · *b* = *x* · (*a* + *b*) = *f*(*a* + *b*). So *f* is linear.
2. Now let *f* be linear. Let $`e_i`$ be the vector with a 1 at position *i* and 0 everywhere else. Set $`x_i = f(e_i)`$. Each *y* ≠ 0 is the sum of the $`e_i`$ with $`y_i = 1`$. Because *f* is linear, *f*(*y*) is the sum of the $`f(e_i) = x_i`$ with $`y_i = 1`$. This is *x* · *y*.
3. For *y* = 0, linearity with *a* = *b* = 0 gives *f*(0) + *f*(0) = *f*(0), so *f*(0) = 0 = *x* · 0.
4. If *f*(*y*) = *x* · *y* for all *y*, then $`f(e_i) = x_i`$. So there is only one *x*.
5. *(b)* The two functions differ at *y* if and only if *x* · *y* + *z* · *y* = (*x* + *z*) · *y* is 1. The vector *x* + *z* is not 0. By Theorem 27.11(a), its product with a uniform *y* is 1 with probability 1/2. So the functions differ at exactly half of the places.

</div>

So a table of this kind is a code: it stores a word *x* in a wasteful way, and the waste makes differences visible. It is called the **Hadamard code** (or Walsh–Hadamard code). The price is high. A word with 100 bits becomes a table with $`2^{100}`$ bits. For the moment, we do not care.

There is a first use. If somebody hands you two linear tables and says that they are equal, one random place finds a difference with probability 1/2, and ten places with probability 1 − 1/1024. But this needs the word *linear*. What if the tables are not linear?

### Check yourself

1. Is the table *f*(*y*) = 1 for all *y* linear? What about *f*(*y*) = $`y_1y_2`$?
2. How many linear functions with 10 input bits are there? How many tables with 10 input bits are there?
3. A linear function with three input bits has *f*(100) = 1, *f*(110) = 0, and *f*(111) = 0. Find *x*.

<details><summary>Answers</summary>

1. Neither. The first one has *f*(0) = 1, but a linear function has *f*(0) = 0. For the second one, take *a* = (1, 0) and *b* = (0, 1): *f*(*a*) + *f*(*b*) = 0, but *f*(*a* + *b*) = 1.
2. There are $`2^{10} = 1024`$ linear functions, one for each *x*, and $`2^{1024}`$ tables. So a random table is practically never linear.
3. *f*(100) = $`x_1`$ = 1. *f*(110) = $`x_1 + x_2`$ = 0, so $`x_2`$ = 1. *f*(111) = $`x_1 + x_2 + x_3`$ = 0, so $`x_3`$ = 0. The word is 110.

</details>

## 35.2 Three questions test a whole table

Somebody gives you a table with $`2^{100}`$ bits and says: "This is linear." You can look at a few places only. How do you test it?

You cannot be sure. If the table is linear except for one place, you will practically never find that place. So we ask for less: a test that accepts linear tables always, and that refuses tables which are *far* from every linear one. The definition of "linear" suggests the test at once.

**The linearity test.** Choose *a* and *b* uniformly and independently from $`\mathbb{F}_2^n`$. Ask for *f*(*a*), *f*(*b*), and *f*(*a* + *b*). Accept if *f*(*a*) + *f*(*b*) = *f*(*a* + *b*).

First a small case. Take the table of *x* = 101 from Figure 35.1, and change one place: *f*(011) = 0 instead of 1.

<figure>
<img src="../figures/fig35-2.svg" width="680" alt="Table of f: [0, 1, 0, 1, 1, 0, 0, 0], wrong at 011. Of 64 pairs (a, b), these 18 are rejected: 100+011, 100+111, 010+001, 010+011, 110+101, 110+011, 001+010, 001+011, 101+110, 101+011, 011+100, 011+010, 011+110, 011+001, 011+101, 011+111, 111+100, 111+011">
<figcaption><b>Figure 35.2</b> A linear table with one wrong place, and all 64 pairs (<i>a</i>, <i>b</i>). A colored pair notices the mistake. There are 18 of them: the pairs for which the place 011 is asked for once. If <i>a</i> = <i>b</i> = 011, or if one of them is 011 and the other one is 000, the place is asked for twice, and the mistakes cancel each other.</figcaption>
</figure>

One of eight places is wrong, and the test refuses with probability 18/64 ≈ 0.28. This is more than 1/8. It cannot be more than 3/8, because the test asks for three places, and each of them is wrong with probability 1/8.

Is this always so? The danger is a table that is far from every linear function, but that hides it well: for most pairs, the mistakes cancel. The next theorem says that such a table does not exist.

<div class="thm" id="thm-35-3" data-status="proved" data-uses="27.11 35.1 35.2">

**Theorem 35.3 (linearity test).** Let *δ* be the distance of the table *f* to the nearest linear function. The linearity test refuses *f* with a probability of at least *δ*, and at most 3*δ*. (Manuel Blum, Michael Luby, and Ronitt Rubinfeld, 1990, with a weaker bound [1]; this bound and proof: Mihir Bellare, Don Coppersmith, Johan Håstad, Marcos Kiwi, and Madhu Sudan, 1995 [2])

</div>
<div class="proof">

*Idea.* Give each linear function a *score*: how well does it agree with *f*? The squares of all scores have the sum 1, and the test measures the sum of their cubes. If no score is near 1, the cubes are much smaller than the squares.

1. *The upper bound.* Let *L* be a nearest linear function. If *f* and *L* agree at *a*, *b*, and *a* + *b*, the test accepts. Each of the three places is uniform, so each is a wrong one with probability *δ*. By the union bound, the test refuses with a probability of at most 3*δ*.
2. *Signs.* For the lower bound, we write +1 for the bit 0, and −1 for the bit 1. Let $`F(y) = (-1)^{f(y)}`$. A sum of bits becomes a product of signs. So the test accepts (*a*, *b*) if and only if *F*(*a*)*F*(*b*)*F*(*a* + *b*) = 1. Otherwise, this product is −1.
3. *Scores.* Let $`N = 2^n`$. For each *x* in $`\mathbb{F}_2^n`$, the score of *x* is

    $$A_x = \frac{1}{N}\sum_{y} F(y)\thinspace (-1)^{x \cdot y} .$$

    A place *y* counts +1 if *f*(*y*) = *x* · *y*, and −1 if not. If *f* and $`L_x`$ have the distance *d*, then $`A_x`$ = (1 − *d*) − *d* = 1 − 2*d*. Because *d* ≥ *δ* for each *x*, each score is at most 1 − 2*δ*.

4. *A fact about sums.* For *c* ≠ 0, the sum of $`(-1)^{x \cdot c}`$ over all *x* is 0, because half of the terms are −1 (Theorem 27.11(a)). For *c* = 0, all terms are 1, and the sum is *N*.
5. *Squares.* Multiply out the square of $`A_x`$, and add over all *x*:

    $$\sum_x A_x^2 = \frac{1}{N^2}\sum_{a,b} F(a)F(b) \sum_x (-1)^{x \cdot (a+b)} .$$

    By step 4, the inner sum is *N* if *a* + *b* = 0, which means *a* = *b*, and otherwise 0. So the result is $`\frac{1}{N}\sum_a F(a)^2 = 1`$.

6. *Cubes.* In the same way,

    $$\sum_x A_x^3 = \frac{1}{N^3}\sum_{a,b,c} F(a)F(b)F(c) \sum_x (-1)^{x \cdot (a+b+c)} .$$

    Only the terms with *a* + *b* + *c* = 0 remain, which means *c* = *a* + *b*. So the result is $`\frac{1}{N^2}\sum_{a,b} F(a)F(b)F(a+b)`$. This is the expected value of the product in step 2.

7. Let *p* be the probability that the test accepts. The expected value of a sign that is +1 with probability *p*, and otherwise −1, is *p* − (1 − *p*) = 2*p* − 1. So 2*p* − 1 is the sum of the cubes.
8. Each cube is $`A_x \times A_x^2 \le (1 - 2\delta)A_x^2`$ by step 3, because $`A_x^2 \ge 0`$. With step 5, the sum of the cubes is at most 1 − 2*δ*. So 2*p* − 1 ≤ 1 − 2*δ*, which gives *p* ≤ 1 − *δ*. The test refuses with a probability of at least *δ*.

</div>

Check it with Figure 35.2. The function $`L_{101}`$ has the distance 1/8, so its score is 0.75. The other seven scores are 0.25 or −0.25. The sum of the squares is 0.5625 + 7 × 0.0625 = 1. The sum of the cubes is 0.4375 (Figure 35.4 shows all the signs). So *p* = 0.71875 = 46/64, and 18 of 64 pairs refuse. This is what we counted.

A program can do this for *all* 65,536 tables with four input bits:

```text
wrong places   functions   accepted pairs (of 256)   256 x (1 - d)
   0 of 16         16         256 to 256              256
   1 of 16        256         210 to 214              240
   2 of 16       1920         168 to 184              224
   3 of 16       8960         138 to 166              208
   4 of 16      21280          96 to 160              192
   5 of 16      22848          90 to 166              176
   6 of 16       9536          72 to 136              160
   7 of 16        704          42 to  90              144
   8 of 16         16           0 to   0              128

```

<figure>
<img src="../figures/fig35-3.svg" width="680" alt="Smallest and largest number of accepted pairs, of 256, by number of wrong places: 0: 256 to 256; 1: 210 to 214; 2: 168 to 184; 3: 138 to 166; 4: 96 to 160; 5: 90 to 166; 6: 72 to 136; 7: 42 to 90; 8: 0 to 0">
<figcaption><b>Figure 35.3</b> All tables with four input bits. Each bar shows the smallest and the largest chance to be accepted among all tables with this distance. No bar crosses the line of Theorem 35.3. The bars come nearest to it at 5/16: there, some table passes with a chance of 166/256 ≈ 0.65, and the bound is 0.69. The broken line is the other bound, 1 − 3<i>δ</i>.</figcaption>
</figure>

If you know the Fourier transform, you have met an old friend: the scores are the *Fourier coefficients* of *F*. This is the smallest example of a method that is behind Theorem 34.7 and many others. You translate a question about chance into a question about squares and cubes.

### Finding the nearest linear function

The proof also gives a useful program. Given a complete table with *N* = $`2^n`$ bits, which linear function is nearest? One could compare the table with each of the *N* linear functions. This needs $`N^2`$ steps. For *n* = 20, these are about $`10^{12}`$.

It goes much faster. Look at the last input bit. (In the program, it is the last round.) The sum over all *y* for a score consists of the half with $`y_n = 0`$ and the half with $`y_n = 1`$. Let *u* and *v* be these two sums, for the first *n* − 1 bits of *x*. If $`x_n = 0`$, the whole sum is *u* + *v*. If $`x_n = 1`$, the second half changes its sign, and the whole sum is *u* − *v*. So from the results of two tables of half the size, we get everything with *N* additions and subtractions. In all, there are *n* rounds with *N* operations each. For *n* = 20, these are 21 million, and not a million million.

<figure>
<img src="../figures/fig35-4.svg" width="680" alt="Signs of f, then three rounds of sums and differences.">
<figcaption><b>Figure 35.4</b> The fast transform for the table of Figure 35.2. In round <i>i</i>, two values whose places differ only in bit <i>i</i> are replaced by their sum (above) and their difference (below; the broken line is subtracted). At the end, there stands 8 × <i>A</i><sub><i>x</i></sub>. The largest value is +6 at 101: the damaged table still shows which word it stores.</figcaption>
</figure>

### Check yourself

1. A table has 1,024 places, and exactly 10 of them are wrong. Between which bounds is the probability that the test refuses it?
2. How many runs of the test are enough by Theorem 35.3 to refuse each table with a distance of at least 1/20 with a probability of at least 99%?
3. *Find the mistake.* "The test accepted 1,000 times in a row. So the table is linear."
4. Read all scores from Figure 35.4, and check the sum of the squares and the sum of the cubes.

<details><summary>Answers</summary>

1. With 10 wrong places of 1,024, the distance to this linear function is *δ* = 10/1024 ≈ 0.0098. (No other linear function is nearer, because it is at least 1/2 − 0.0098 away.) So the probability is between 0.0098 and 0.0293.
2. We need $`0.95^k`$ ≤ 0.01. $`0.95^{89} \approx 0.0104`$ and $`0.95^{90} \approx 0.0099`$, so *k* = 90 runs, with 270 questions.
3. If the distance is 1% or more, the table passes with a probability of at most $`0.99^{1000} \approx 0.00004`$. So either the table is *near* a linear one, or something very rare has happened. But a table with one wrong place among $`2^{100}`$ passes practically always.
4. They are 2, 2, −2, −2, −2, 6, 2, 2, divided by 8. Squares: (7 × 4 + 36)/64 = 1. Cubes: (4 × 8 − 3 × 8 + 216)/512 = 224/512 = 0.4375.

</details>

## 35.3 Reading correctly from a table with mistakes

The test tells us that a table is *near* a linear function *L*. But we want values of *L* at places that *we* choose. If somebody knows which place is interesting for us, exactly this place could be the wrong one. How can we read *L*(*y*) safely, for *each* place *y*?

Do not trust the bit at *y*. Ask for two places instead. Each of them is random, and together they give the answer.

<div class="thm" id="thm-35-4" data-status="proved" data-uses="35.1 35.2">

**Theorem 35.4 (correction).** Let the table *f* have the distance *δ* to the linear function *L*. Let *y* be any place. Choose *r* uniformly. Then *f*(*y* + *r*) + *f*(*r*) = *L*(*y*) with a probability of at least 1 − 2*δ*.

</div>
<div class="proof">

1. The place *r* is uniform. The place *y* + *r* is uniform, too: for a fixed *y*, each place is *y* + *r* for exactly one *r*. (The two places are not independent of each other. We do not need this.)
2. So *f*(*r*) ≠ *L*(*r*) has the probability *δ*, and *f*(*y* + *r*) ≠ *L*(*y* + *r*) also. By the union bound, both values are right with a probability of at least 1 − 2*δ*.
3. In this case, the sum is *L*(*y* + *r*) + *L*(*r*) = *L*(*y*) + *L*(*r*) + *L*(*r*) = *L*(*y*).

</div>

The important words are *any place*. The probability is not over *y*, but only over our coins. So the promise also holds for the worst place, and even for a place where *f* itself is wrong. In Figure 35.2, *f*(011) = 0 is wrong. Ask for *f*(011 + *r*) + *f*(*r*) with *r* = 100: this is *f*(111) + *f*(100) = 0 + 1 = 1. Correct. For the eight choices of *r*, only *r* = 000 and *r* = 011 fail. So the answer is right with probability 3/4 = 1 − 2/8, exactly the bound.

### Programs that repair themselves

This idea was invented for programs, not for proofs [1]. Suppose that a chip should calculate 13*x* modulo 101, but it is wrong for a few inputs that nobody knows. This is a linear function, too, only with other numbers: 13(*a* + *b*) = 13*a* + 13*b* modulo 101. So one can test with random *a* and *b* whether the chip is near *some* function *cx*, without a correct program for comparison. (Theorem 35.3 is proved here only modulo 2, but the paper [1] has such tests for other numbers, too.) And one can repair it: instead of the result for *x*, use the result for *x* + *r* minus the result for *r*.

We broke such a program at five inputs. One of them is *x* = 50, for which it says 50 instead of 44. All 101 choices of *r* gave this:

```text
13 * 50 mod 101 = 44, the program says 50
result 44: 91 times
result 36:  2 times
result 52:  2 times
result 37:  1 time
result 38:  1 time
result 41:  1 time
result 47:  1 time
result 50:  1 time
result 51:  1 time

```

One must also check that *c* is the right factor: a chip that always calculates 14*x* passes the test. For this, read the value at 1 with correction, and compare it with 13. After that, a vote of 13 random *r* is wrong with a probability of less than 1 in 10,000 for *each* input, although the chip is still broken.

### Check yourself

1. Why do we not simply ask for *f*(*y*)? The table is right at 99% of all places.
2. A table has the distance 1/20 to *L*. You read *L*(*y*) three times with new coins and take the majority. How large is the probability of a wrong result, at most?
3. The correction uses the same coins *r* for two different places *y* and *y*′. Is each single answer still right with a probability of at least 1 − 2*δ*? Are both?

<details><summary>Answers</summary>

1. The place *y* is not random. The author of the table may know which places we need, and put the mistakes exactly there.
2. One reading is wrong with a probability of at most 1/10. Two or three wrong ones of three: 3 × 0.01 × 0.9 + 0.001 = 0.028. (A smaller error in one reading makes this smaller.)
3. Yes for each single one: Theorem 35.4 speaks about one *y* and a uniform *r*. Both are right with a probability of at least 1 − 4*δ* by the union bound. (Even 1 − 3*δ*, because *f*(*r*) is the same.)

</details>

## 35.4 Everything in NP as quadratic equations

Which statement do we want to prove with such tables? A linear function is good at *sums* of the bits of *x*. Clauses are not sums. But the following problem lies between the two.

A **quadratic equation** modulo 2 says that a sum of products of two unknowns is 0 or 1, for example

```math
x_1x_2 + x_2x_3 + x_1 = 1 .
```

A single unknown is a product, too, because $`x_1 = x_1x_1`$ for the values 0 and 1.

<div class="thm" id="thm-35-5" data-status="definition" data-uses="20.1 27.8">

**Definition 35.5 (QUADRATIC-EQUATIONS).** Given are *n* ≥ 1 unknowns $`x_1, \dots, x_n`$, and *m* ≥ 1 equations over $`\mathbb{F}_2`$. Equation number *k* has a table $`E_k`$ with *n* rows and *n* columns of bits, and a bit $`b_k`$. It says: the sum of all products $`x_ix_j`$ for which $`E_k`$ has a 1 in row *i* and column *j* is $`b_k`$. Are there values 0 and 1 for the unknowns such that all equations are true?

</div>

For *linear* equations, elimination answers the question quickly (Theorem 27.10). Products of two unknowns change everything.

<div class="thm" id="thm-35-6" data-status="proved" data-uses="20.5 20.6 20.10 35.5">

**Theorem 35.6.** QUADRATIC-EQUATIONS is NP-complete.

</div>
<div class="proof">

*Idea.* A clause is false if all its literals are false. This is a product of three factors. A helper unknown takes the product of the first two.

1. It is in NP: the certificate gives the *n* values, and the check calculates all sums.
2. We translate 3-SAT (Theorem 20.10). For each variable, there is an unknown, with 1 for "true". For a literal *ℓ*, let $`\bar \ell`$ be 1 if the literal is false, and 0 if it is true. So $`\bar \ell`$ = 1 + *x* for the literal *x*, and $`\bar \ell`$ = *x* for the literal ¬*x*. If a clause has fewer than three literals, use $`\bar \ell`$ = 1 for each empty place. (The formula without any clause is true. It becomes the single equation $`x_1x_1 = 0`$, which has a solution.)
3. Take a clause with the literals *p*, *q*, *r*. It is true if and only if $`\bar p`$ × $`\bar q`$ × $`\bar r`$ = 0. Take a new unknown *u*, only for this clause, and write two equations: *u* + $`\bar p \bar q`$ = 0 and $`u\bar r`$ = 0.
4. Multiply out. Each of $`\bar p`$, $`\bar q`$, $`\bar r`$ is 1, an unknown, or 1 plus an unknown. So only products of at most two unknowns appear, and constants. Bring the constants to the right side. This is a quadratic equation. (If a product appears twice, the two cancel.)
5. *If the formula is satisfiable,* take such values, and *u* = $`\bar p \bar q`$ for each clause. The first equation is true. The second says $`\bar p \bar q \bar r`$ = 0, and this is so because the clause is true.
6. *If all equations have a common solution,* then *u* = $`\bar p \bar q`$ and $`u\bar r`$ = 0 for each clause. So $`\bar p \bar q \bar r`$ = 0, and each clause is true.
7. The translation writes two equations for each clause, so it needs only polynomial time. With Theorem 20.5(c), each language in NP can be translated into QUADRATIC-EQUATIONS.

</div>

**An example.** The formula (*a* ∨ *b* ∨ *c*) ∧ (¬*a* ∨ ¬*b*) gets the helpers *u* and *v*. The first clause gives *u* + (1 + *a*)(1 + *b*) = 0 and *u*(1 + *c*) = 0. The second one has an empty place, and gives *v* + *ab* = 0 and *v* × 1 = 0. Multiplied out:

| equation | from |
|---|---|
| *ab* + *a* + *b* + *u* = 1 | first clause |
| *uc* + *u* = 0 | first clause |
| *ab* + *v* = 0 | second clause |
| *v* = 0 | second clause |

The values *a* = 1 and *b* = *c* = 0 satisfy the formula. With *u* = (1 + 1)(1 + 0) = 0 and *v* = 0, all four equations are true.

### Check yourself

1. Translate the clause (*x* ∨ ¬*y* ∨ *z*).
2. In the example, take *a* = *b* = 1 and *c* = 0. Which equation is false for each choice of *u* and *v*?
3. Why can we not simply write the equation $`\bar p \bar q \bar r`$ = 0?

<details><summary>Answers</summary>

1. The literals are false for 1 + *x*, *y*, 1 + *z*. So *u* + (1 + *x*)*y* = 0 and *u*(1 + *z*) = 0. This is *xy* + *y* + *u* = 0 and *uz* + *u* = 0.
2. One of the last two: *ab* + *v* = 0 wants *v* = 1, and *v* = 0 wants the opposite.
3. It has products of three unknowns. In the next section, the proof has one bit for each choice of products. With three unknowns, one would need a table with $`2^{n^3}`$ places. This also works, but it is longer, and the test is more complicated.

</details>

## 35.5 The proof and its verifier

Now we have a problem with *sums of products*. Suppose that *x* solves all equations. Which table should the author of the proof write down?

Let *x* ⊗ *x* be the list of all *n*² products $`x_ix_j`$. This is a word with *n*² bits, and we write it as a square with *n* rows. An equation says that a certain sum of these bits is $`b_k`$. And a table with *all* sums of the bits of a word is exactly the table of a linear function. So the author writes two tables:

- the **first table** *f*(*y*) = *x* · *y*, with $`2^n`$ places;
- the **second table** *g*(*Y*) = (*x* ⊗ *x*) · *Y*, with $`2^{n^2}`$ places. A place *Y* is a square of *n*² bits. The bit *g*(*Y*) is the sum of all products $`x_ix_j`$ for which *Y* has a 1 in row *i* and column *j*.

<figure>
<img src="../figures/fig35-5.svg" width="680" alt="x = (1, 0). First table: 0, 1, 0, 1. Second table: for each 2 by 2 matrix Y, its entry at the top left.">
<figcaption><b>Figure 35.5</b> A complete proof, with 4 + 16 bits. The claim is that the two equations <i>x</i>₁<i>x</i>₂ = 0 and <i>x</i>₁ + <i>x</i>₂ = 1 have a common solution. The author uses <i>x</i> = (1, 0). Each small square is a place <i>Y</i> of the second table. Filled fields are the products that are added. In the framed places, one reads whether the equations are true, and also their sum.</figcaption>
</figure>

For 5 unknowns, the second table has $`2^{25}`$ = 33,554,432 bits. For 100 unknowns, it has $`2^{10000}`$ bits. The *name* of a place has only 10,000 bits, and a program can write it down in a short time. So we need a definition in which the proof may be very long.

<div class="thm" id="thm-35-7" data-status="definition" data-uses="19.7 27.1 34.11">

**Definition 35.7 (verifier for a long proof).** A language *L* has a **verifier for a long proof** if there is a constant *q* and a program *V* with polynomial time, as follows. *V* gets a word *w* and may toss coins, as many as its time allows. It may ask at most *q* questions of the form "what is the bit number *i* of *π*?". It writes the number *i* in binary, and gets the answer in one step. As in Definition 34.11, *π* is a word that is fixed before *V* begins. (If *π* has no bit number *i*, the answer is 0.)

(a) If *w* ∈ *L*, there is a proof *π* such that *V* accepts for all results of the coins.

(b) If *w* ∉ *L*, then for each word *π*, *V* accepts with a probability of at most 1/2.

</div>

The only difference to Definition 34.11 is the number of coins. With *c* × (log *n* + 1) coins and a constant number of questions, only polynomially many places can ever be asked for. With *n*² coins, one can jump around in a proof of length $`2^{n^2}`$.

What must our verifier check? The author may write *anything* into the two tables. There are four ways to lie, and there is one test against each.

1. *The first table is not linear.* Use the linearity test: ask for *f*(*a*), *f*(*b*), *f*(*a* + *b*).
2. *The second table is not linear.* Use the linearity test for *g*, with squares *A* and *B*.
3. *The tables do not belong together.* Both are linear, *f* belongs to *x*, but *g* belongs to a word *z* that is not *x* ⊗ *x*. Then the author could have solved the equations with *z*, as if each product were an unknown of its own. This is easy, because then the equations are linear. The test uses the rule for multiplying two sums: (*x* · *r*)(*x* · *s*) is the sum of all $`x_ix_jr_is_j`$. Let *r* ⊗ *s* be the square with the bit $`r_is_j`$ in row *i* and column *j*. Then for honest tables, *f*(*r*)*f*(*s*) = *g*(*r* ⊗ *s*).
4. *The word x does not solve the equations.* Reading *g*($`E_k`$) for each equation would be too many questions. But one can add a *random selection* of the equations. If one of them is false, the sum is false with probability 1/2.

In tests 3 and 4, the places *r* ⊗ *s* and the sums of equations need not be uniform. They are very special places. A clever liar would make the table right exactly there. So the verifier reads them with the correction of Theorem 35.4.

**One round of the verifier.** For simplicity, each test uses new coins.

1. Choose *a* and *b* in $`\mathbb{F}_2^n`$. Refuse if *f*(*a*) + *f*(*b*) ≠ *f*(*a* + *b*).
2. Choose squares *A* and *B* in $`\mathbb{F}_2^{n \times n}`$. Refuse if *g*(*A*) + *g*(*B*) ≠ *g*(*A* + *B*).
3. Choose *r* and *s* in $`\mathbb{F}_2^n`$, and a square *R*. Refuse if *f*(*r*) × *f*(*s*) ≠ *g*(*r* ⊗ *s* + *R*) + *g*(*R*).
4. Choose a bit $`t_k`$ for each equation, and a square *W*. Let *E* be the sum of all $`E_k`$ with $`t_k = 1`$, and *b* the sum of these $`b_k`$. Refuse if *g*(*E* + *W*) + *g*(*W*) ≠ *b*.

If no test refuses, accept the round. A round asks for 3 + 3 + 4 + 2 = 12 bits.

<figure>
<img src="../figures/fig35-6.svg" width="680" alt="One round: test 1 asks 3 bits of the first table, test 2 asks 3 bits of the second, test 3 asks 2 and 2, test 4 asks 2 bits of the second.">
<figcaption><b>Figure 35.6</b> The 12 questions of one round. In each test, each single question goes to a uniform place of its table. What the verifier wants to know is only in the relation between the places. (The short names <i>rs</i> + <i>R</i> and <i>E</i> + <i>W</i> stand for the squares in tests 3 and 4.)</figcaption>
</figure>

Here is what happens with a true formula, with 5 unknowns, and with a false one, with 6 unknowns. The author of the last proof uses the values for which the most equations are true.

```text
of 10000 proofs, accepted by                   1 round  14 rounds  bits read
(a or b or c) and (not a or not b): 5 unknowns, 4 equations, 32 + 33554432 bits
  the honest proof                             10000   10000      168
  the honest proof, 10% of the bits wrong       5207       0      142
  tables for a = b = 1, c = 0                   4991       0      144
four clauses that exclude everything: 6 unknowns, 8 equations, 64 + 68719476736 bits
  tables for the best values                    5106       0      144

```

In the second line, a tenth of the bits of the second table are wrong, although the equations have a solution. This is not a good proof, and the verifier is allowed to refuse it. Nothing in Definition 35.7 speaks about proofs with small mistakes for true statements.

### Check yourself

1. *n* = 2, *r* = (1, 0), *s* = (1, 1). Draw the square *r* ⊗ *s*. Which products does it add for *x*, and why is this (*x* · *r*)(*x* · *s*)?
2. A lazy verifier asks for *g*(*r* ⊗ *s*) directly in test 3. Suppose that *g* belongs to a wrong word *z*. At how many places must the liar change the table so that test 3 always accepts, for *n* = 8? Compare with the size of the table.
3. Two of five equations are false for *x*. How large is the probability that the random sum in test 4 is false? What if all five are false?

<details><summary>Answers</summary>

1. The first row is 1 1, and the second row is 0 0. It adds $`x_1x_1 + x_1x_2 = x_1(x_1 + x_2)`$, and *x* · *r* = $`x_1`$, *x* · *s* = $`x_1 + x_2`$.
2. At most at the places of the form *r* ⊗ *s*. For *r* = 0 or *s* = 0, this is the zero square, and there, the linear table is right already. So there are at most 255 × 255 = 65,025 places of $`2^{64}`$. (Different pairs without zero give different squares.) A linearity test practically never finds these changes.
3. Always 1/2, if at least one equation is false. The sum is false if and only if an odd number of false equations is selected. Fix all bits $`t_k`$ except the one of a false equation. This last bit decides, and both results have the same probability.

</details>

## 35.6 Every lie is found

Test 3 needs one small fact about squares of bits. For a square *D* with the bits $`D_{ij}`$ and vectors *r*, *s*, let *D* · (*r* ⊗ *s*) be the sum of all $`D_{ij}r_is_j`$.

<div class="thm" id="thm-35-8" data-status="proved" data-uses="27.2 27.11">

**Theorem 35.8 (a square that is not zero).** Let *D* be a square of *n* × *n* bits with at least one 1. If *r* and *s* are chosen uniformly and independently from $`\mathbb{F}_2^n`$, then *D* · (*r* ⊗ *s*) = 1 with a probability of at least 1/4.

</div>
<div class="proof">

1. Let *v* be the vector with the entries $`v_i = D_{i1}s_1 + \dots + D_{in}s_n`$. Then *D* · (*r* ⊗ *s*) = *r* · *v*.
2. Some row of *D* contains a 1. By Theorem 27.11(a), the entry of *v* for this row is 1 with probability 1/2. So *v* ≠ 0 with a probability of at least 1/2.
3. The vector *r* is independent of *s*, and so of *v*. For each fixed *v* ≠ 0, *r* · *v* = 1 has the probability 1/2, again by Theorem 27.11(a). So the result is 1 with a probability of at least 1/2 × 1/2.

</div>

(This is Freivalds' idea from Theorem 28.2, used twice.)

<div class="thm" id="thm-35-9" data-status="proved" data-uses="20.6 27.2 35.2 35.3 35.4 35.6 35.7 35.8">

**Theorem 35.9 (NP and long proofs).** Every language in NP has a verifier for a long proof. If the word *w* is translated into equations with *n* unknowns, 14 rounds as in Section 35.5 are enough. They ask for 14 × 12 = 168 bits, and the proof has $`2^n + 2^{n^2}`$ bits. (Sanjeev Arora, Carsten Lund, Rajeev Motwani, Madhu Sudan, and Mario Szegedy, 1992 [3])

</div>
<div class="proof">

*Idea.* If one of the tables is far from linear, test 1 or 2 finds it. If both are near linear functions, the other tests work as if the tables *were* these functions, up to a small error. The number 1/20 is chosen such that both cases give the same bound.

1. *The translation.* The verifier for *L* first translates *w* into quadratic equations, by Theorem 35.6. This needs polynomial time and no coins. So it is enough to look at the equations. The places of *f* come first in *π*, and then those of *g*. All coins and all names of places have at most a polynomial length. (There are exactly $`2^n`$ and $`2^{n^2}`$ places, so coins choose them uniformly.)
2. *A solution exists.* Take the tables of a solution *x*. Both are linear, so the tests 1 and 2 accept. Correction gives the right value for each *R* and *W*. Test 3 compares (*x* · *r*)(*x* · *s*) with (*x* ⊗ *x*) · (*r* ⊗ *s*), and these are equal. Test 4 compares two sums over the same true equations. So each round accepts for all coins.
3. *No solution exists.* Let *f* and *g* be any two tables. We show that one round refuses with a probability of at least 1/20.
4. *Case 1: one table has a distance of at least 1/20 to every linear function.* By Theorem 35.3, test 1 or test 2 refuses with a probability of at least 1/20.
5. *Case 2: both tables have a distance of less than 1/20 to some linear function.* Let *f* be this near to $`L_x`$, and *g* to $`L_z`$. Here, *z* is a square of *n*² bits. By Theorem 35.4, for each fixed place, the correction reads $`L_z`$ wrongly with a probability of less than 2/20.
6. *Case 2a: z* ≠ *x* ⊗ *x.* Let *D* be the square *z* + *x* ⊗ *x*, which is not zero. By Theorem 35.8, *D* · (*r* ⊗ *s*) = 1 with a probability of at least 1/4. This means *z* · (*r* ⊗ *s*) ≠ (*x* · *r*)(*x* · *s*).
7. In test 3, *r* and *s* are uniform. So *f*(*r*) ≠ *x* · *r* has a probability of less than 1/20, and the same is true for *s*. For each fixed *r* and *s*, the correction is wrong with a probability of less than 2/20, because *R* is chosen independently. If none of these three mistakes happens, test 3 compares exactly the two sides of step 6. So it refuses with a probability of more than 1/4 − 1/20 − 1/20 − 2/20 = 1/20.
8. *Case 2b: z* = *x* ⊗ *x.* The equations have no solution, so at least one of them is false for *x*. The random sum of test 4 is then false with probability 1/2: fix all bits $`t_k`$ except the one of a false equation, and look at this last one. So *z* · *E* ≠ *b* with probability 1/2. The correction is wrong with a probability of less than 2/20. So test 4 refuses with a probability of more than 1/2 − 2/20 = 8/20.
9. In each case, one round refuses with a probability of at least 1/20. The coins of different rounds are independent, and the tables do not change. So 14 rounds accept with a probability of at most $`(19/20)^{14} \approx 0.488`$. This is less than 1/2.

</div>

Look at what we did not need: how the liar works, what the liar knows, or how long the liar thinks. The proof goes through *all* pairs of tables.

For two unknowns, there are 20 bits, so there are $`2^{20}`$ = 1,048,576 possible proofs. A program can try all of them. It calculated the exact chance of each proof to survive one round:

```text
x1 x2 = 0, x1 + x2 = 1
    always accepted: 2 of 1048576 proofs
    the best proof is accepted with probability 1.0000
x1 x2 = 1, x1 + x2 = 1
    always accepted: 0 of 1048576 proofs
    the best proof is accepted with probability 0.7500

```

For the first pair of equations, exactly two proofs are always accepted: the tables of the two solutions (1, 0) and (0, 1). For the second pair, which has no solution, the best of all lies survives one round with probability 0.75. It is a lie of case 2a: both tables are linear, but they do not belong together. Theorem 35.8 cannot do better than 1/4. Our bound 19/20 for one round is not sharp, because we were generous in both cases.

<figure>
<img src="../figures/fig35-7.svg" width="680" alt="Chance that all rounds accept: true proof 1; lies with chance 0.5, 0.75 and the bound 0.95 per round. After 14 rounds: 0.00006, 0.018, 0.488.">
<figcaption><b>Figure 35.7</b> Rounds multiply. The colored line is what we proved for every lie and every number of unknowns: after 14 rounds, it is below 1/2. The best lie for two unknowns falls much faster. Honest tables for wrong values (broken line) fall as fast as 0.5<sup><i>k</i></sup>.</figcaption>
</figure>

### Check yourself

1. How many rounds and bits are enough so that a false statement is accepted with a probability of at most 1/1000?
2. Repeat steps 4 to 8 with the limit 1/10 instead of 1/20. What goes wrong?
3. Why must the tables be fixed before the coins are tossed? Which step fails if a person answers the questions one after the other?
4. How many coins does one round use for *n* unknowns and *m* equations?

<details><summary>Answers</summary>

1. $`0.95^{134} \approx 0.00104`$ and $`0.95^{135} \approx 0.00098`$. So 135 rounds and 1,620 bits, for a statement of any length.
2. Step 7 gives 1/4 − 1/10 − 1/10 − 2/10, which is negative. So we learn nothing in case 2a. The limit must be small enough that the errors of reading do not eat the 1/4.
3. A person could choose the third answer after hearing the first two questions: *f*(*a* + *b*) := *f*(*a*) + *f*(*b*). Then there is no table *f* at all, and Theorem 35.3 says nothing.
4. Test 1 uses 2*n*, test 2 uses 2*n*², test 3 uses 2*n* + *n*², test 4 uses *m* + *n*². Together, 4*n*² + 4*n* + *m*. For 5 unknowns and 4 equations, these are 124 coins.

</details>

## 35.7 From a long proof to a short one

Theorem 35.9 and the PCP theorem differ in one number: how many coins the verifier uses. This also limits the length of the proof: with *c* coins and a constant number of questions, only a constant times $`2^c`$ places can ever be read. All other places can be left out.

| | coins | places in the proof | bits read | work of the reader |
|---|---|---|---|---|
| certificate for NP | 0 | polynomial | all | polynomial |
| Theorem 35.9 | polynomial | $`2^{\text{polynomial}}`$ | 168 | polynomial, but more than for the certificate |
| PCP theorem | constant × (log *n* + 1) | polynomial | constant | polynomial |

Look at the last column. Our reader *reads* little, but does not *work* little. The name of one place of the second table has *n*² bits, and a round needs about 4*n*² coins. For 1,000 unknowns, the reader writes down names with a million bits, and could have checked the 1,000 bits of *x* long ago. So the theorem saves bits of the proof, and nothing else.

Is Theorem 35.9 worth anything, then? As a way to check real proofs, it is hopeless. The table for 100 unknowns has more bits than there are atoms in the universe that we can see, and the reader has more work than before. But it says something surprising all the same: reading 168 bits can replace reading everything. And it is a part of the first proof of the PCP theorem [3].

**The idea of composition.** Suppose that we have an *outer* verifier with a short proof, with few coins, but with too many questions. For example, it reads a few thousand bits, and then a small program decides whether it accepts. This decision is a small statement of its own: "the bits that I would read make my small program say yes". It is much smaller than the original statement. So let the outer verifier not read these bits. The author adds, for each result of the coins, a long proof of the small statement, and an *inner* verifier checks this proof with a constant number of questions. If the small statement is small enough, "exponentially long" is still short.

<figure>
<img src="../figures/fig35-8.svg" width="680" alt="Outer verifier: a short proof, but many bits per check. Inner verifier: 12 questions per round, but a long proof. The inner one checks what the outer one reads.">
<figcaption><b>Figure 35.8</b> Composition, with toy numbers. The outer verifier would read 5 bits. (For simplicity, we count only 5 unknowns. In general, helper unknowns are added.) Instead, an inner verifier checks a table that proves that these 5 bits are good. The table is long, but its length depends only on the number 5, and not on the length of the whole proof.</figcaption>
</figure>

This sketch hides a real difficulty: the inner proofs for different coins must all speak about *the same* outer bits. For this, the outer bits themselves are stored in a code in which mistakes show, and the inner verifier compares a few places of both. Making this precise, and building the outer verifier with polynomials as in Chapter 32, fills a long paper. Irit Dinur's proof of 2007 is built differently, but it also needs a small inner verifier [4]. The tables of this chapter can play this role, as in the presentation of Arora and Barak [13].

**How long may a proof be?** Let the proof be exponentially long and the verifier fast. Then the verifier could check much more than NP. By Theorem 32.12, two provers who cannot talk to each other can convince a fast verifier of each statement in NEXP. In this theorem, one may replace the two provers by one long proof that is fixed in advance [5]. NEXP is the class of languages with certificates of length $`2^{\text{polynomial}}`$ that can be checked in time $`2^{\text{polynomial}}`$. This was the beginning of the story: first came long proofs for NEXP, and then people asked what is left if one makes everything smaller, down to NP.

### Why three questions are special

The linearity test reads three bits and checks one linear equation. Could a verifier for NP be as simple? Take a list of equations modulo 2 with exactly three different unknowns each, such as *x* + *y* + *z* = 1. If all of them can be true together, elimination finds a solution (Theorem 27.10). But what if a few are wrong?

<div class="thm" id="thm-35-10" data-status="cited" data-uses="20.6 27.10">

**Theorem 35.10 (Håstad's theorem for equations).** For each *δ* with 0 < *δ* < 1/4 and each language *L* in NP, there is a program with polynomial time that makes from each word *w* a list of linear equations modulo 2 with exactly three different unknowns each, such that:

(a) if *w* ∈ *L*, some values make at least 1 − *δ* of the equations true;

(b) if *w* ∉ *L*, each choice of values makes at most 1/2 + *δ* of the equations true.

(Johan Håstad, 1997; the full paper is from 2001 [6])

</div>

Read this as a verifier: it chooses one random equation, reads three bits, and checks their sum. With a good proof, true statements are accepted with a probability of at least 1 − *δ*. False ones are accepted with at most 1/2 + *δ*. The border 1/2 is trivial from the other side: random values make each equation true with probability 1/2, so at least half of the equations can always be true. As in Theorem 34.7, there is nothing between "trivial" and "as hard as NP".

Look at the *δ* in (a). It cannot be 0, unless P = NP: if good proofs were always accepted, elimination would decide the question. So, unless P = NP, this simplest of all verifiers must sometimes refuse a good proof.

### Check yourself

1. Can a verifier with 168 questions and *c* × (log *n* + 1) coins use the proof of Theorem 35.9 for *n* unknowns?
2. In composition, the outer verifier would read 1,000 bits. The small statement has 5,000 unknowns. Is the inner proof "short"?
3. Håstad's theorem gives a gap between 1 − *δ* and 1/2 + *δ*. Which factor for "make as many equations true as possible" is excluded, unless P = NP?

<details><summary>Answers</summary>

1. No. With this number of coins, it can only reach polynomially many places. But the tests need places that are uniform in the whole table, which has $`2^{n^2}`$ places.
2. Its second table alone has $`2^{25{,}000{,}000}`$ bits. For the theory, this is a constant, because it does not grow with *w*. In practice, it is absurd. This is one reason why the first constants were enormous. (Better inner verifiers exist.)
3. Each factor *c* < 2: for a small *δ*, (1 − *δ*)/(1/2 + *δ*) is larger than *c*. The factor 2 itself is trivial, by random values or by the method of Theorem 34.3.

</details>

## From idea to use

**The idea.** In 1990, Manuel Blum, Michael Luby, and Ronitt Rubinfeld asked how a program can test and repair itself [1]. They had numerical functions in mind, such as multiplication, division, and powers modulo a number. The linearity test was one of their tools. In the same year, László Babai, Lance Fortnow, and Carsten Lund used tests of this kind, for polynomials, to check enormous proofs [5]. In 1992, both ideas came together in the proof of the PCP theorem [3].

**Pictures from Mars.** The code of Figure 35.1 is older than all of this, and it has flown. In 1971, the spacecraft *Mariner 9* sent pictures of Mars to Earth. The signal was weak. The data was cut into pieces of 6 bits. Each piece was sent as a word with 32 bits: the table of a linear function with five input bits, or the same table with 0 and 1 exchanged. Two different words differ in at least 16 places, so up to 7 wrong bits can be repaired. A fast transform like the one in Figure 35.4 finds the nearest word: take the score that is farthest from 0, and its sign says whether 0 and 1 are exchanged [7].

**Linear proofs in products.** In 2007, Yuval Ishai, Eyal Kushilevitz, and Rafail Ostrovsky had a new thought [8]. The table is much too long to write down. But why write it down? A linear function is determined by its short word *x*. With methods of cryptography, one can force a prover to answer *all* questions with one fixed linear function, without a table. Then the linearity test is not necessary any more, and the length of the table does not matter. A second line of work led to the *quadratic programs* of Rosario Gennaro, Craig Gentry, Bryan Parno, and Mariana Raykova in 2013 [9], the system *Pinocchio* in the same year [10], and a very short proof system by Jens Groth in 2016 [11]. In 2013, Nir Bitansky and others showed that such systems fit into the same picture: a linear proof, and cryptography that forces the prover to stay linear [14]. All of them first turn a calculation into quadratic equations, as in Section 35.4, but modulo a large prime number.

Groth's proofs are used today. The digital currency Zcash checks with them that a hidden payment follows the rules. Its specification says that such a proof has 192 bytes, no matter how large the statement is [12]. (Newer parts of the same system use another method, *Halo 2*.) These proofs do more than ours. They are *zero knowledge*: they show nothing about *x* that does not already follow from the statement itself. Chapter 39 explains what this means. They also promise less: a cheater with enough computing time could find a false proof. Ours is safe against every author.

**What is not used.** We know of no product that writes down the tables of this chapter. The verifier of this chapter has its place inside of proofs, not inside of computers.

## Summary

- The table of *x* contains *x* · *y* for all *y*. The tables of two different words differ in exactly half of all places.
- The linearity test asks for three places. It refuses a table with the distance *δ* with a probability between *δ* and 3*δ*. The proof compares squares and cubes of scores.
- From a table near a linear function, one can read each value safely, with two questions.
- QUADRATIC-EQUATIONS is NP-complete. A solution becomes a proof with two tables: all sums of unknowns, and all sums of products.
- Four tests with 12 questions find each lie with a probability of at least 1/20. So 168 bits are enough for each language in NP.
- The proof is exponentially long. The PCP theorem makes it polynomial, by composition: a long proof of a very small statement is short.

The structure of this verifier is the usual one, and you find it with other constants in Arora and Barak's textbook [13]. The chapter leaves out the rest of the proof of the PCP theorem (Dinur's proof is in [4] and [13], and a large part of the first one in [3]), tests for polynomials of a higher degree, and *property testing*, the field that asks which other properties one can test in a few places.

## Lab 35: A proof that is never written down

**Goal.** Write the fast transform, the two tools for reading tables, the translation into equations, and the complete verifier. It will check proofs with up to $`2^8 + 2^{64}`$ bits. **Time:** about 4 hours. You can stop after each part. **Files:** [lab-35.zip](https://leorium.com/toc/downloads/lab-35.zip). Unpack it, and open a terminal in its folder.

```bash
sh run.sh
```

**Part 1. Predictions (10 minutes).** Fill in `predict.h`.

**Part 2. The nearest linear function (45 minutes).** Write `nearest`. The largest table has 1,048,576 places, and 30% of them are wrong. *Hint:* use +1 and −1, and Figure 35.4.

**Part 3. Two tools (30 minutes).** Write `linear_test` and `corrected`. The table is a function that you may ask. In C, `a ^ b` adds all 64 bits at once.

**Part 4. Equations (60 minutes).** Write `translate`. *Hint:* begin with a function that adds the product of two sums to an equation. A sum is a set of unknowns and perhaps a 1.

**Part 5. The honest author (15 minutes).** Write `honest_f` and `honest_g`. They calculate one bit when it is asked for.

**Part 6. The verifier (60 minutes).** Write `one_round`. The test lies to you in many ways. In two of them, a table is right exactly at the places that a careless verifier looks at.

After the tests, this command prints the table of Section 35.5 with your own functions:

```bash
build/play
```

**Questions to answer afterward.** (a) How long would it take to write down the second table for 8 unknowns, with a billion bits per second? (b) Your `one_round` stops after the first test that fails. Does this change the probability of accepting? (c) The honest author calculates each bit of `honest_g` from *x*. A verifier could simply ask for *x* and check the equations. What is gained by the tables?

<details><summary>Solution and answers (open after trying)</summary>

```c
int nearest(const unsigned char *f, int n, bits *x) {
    const size_t size = (size_t)1 << n;
    int *t = malloc(size * sizeof *t); if (!t) { puts("no memory"); exit(2); }
    for (size_t y = 0; y < size; y++) t[y] = f[y] ? -1 : 1;
    for (size_t half = 1; half < size; half *= 2)              /* one round for each input bit */
        for (size_t y = 0; y < size; y++) if (!(y & half)) {
            const int u = t[y], v = t[y + half];
            t[y] = u + v; t[y + half] = u - v;
        }
    size_t best = 0;                                           /* now t[x] = equal places - different places */
    for (size_t k = 1; k < size; k++) if (t[k] > t[best]) best = k;
    const int far = ((int)size - t[best]) / 2;
    free(t); *x = best; return far;
}
```

```c
int linear_test(Ask *f, int n) {
    const bits a = coins(n), b = coins(n);
    return (f(a) ^ f(b)) == f(a ^ b);
}
int corrected(Ask *f, int n, bits y) {
    const bits r = coins(n);
    return f(y ^ r) ^ f(r);
}
```

```c
typedef struct { int one; bits in; } Sum;                      /* a sum of unknowns, plus 1 if one is 1 */
static Sum not_literal(int v) {                                /* 1 minus the value of the literal */
    if (v == 0) return (Sum){ 1, 0 };                          /* an empty place is false */
    return (Sum){ v > 0, 1ULL << (abs(v) - 1) };
}
static void add_product(Quad *q, int k, Sum s, Sum t) {        /* adds s * t to the left side of equation k */
    const int n = q->n;
    for (int i = 0; i < n; i++) for (int j = 0; j < n; j++) if (s.in >> i & t.in >> j & 1) q->a[k] ^= 1ULL << (n * i + j);
    for (int i = 0; i < n; i++) q->a[k] ^= (bits)((s.one & (int)(t.in >> i & 1)) ^ (t.one & (int)(s.in >> i & 1))) << (n * i + i);
    q->b[k] ^= s.one & t.one;                                  /* the constant goes to the right side */
}
void translate(const Formula *f, Quad *q) {
    *q = (Quad){ .n = f->vars + f->clauses, .m = 2 * f->clauses };
    const Sum one = { 1, 0 };
    for (int k = 0; k < f->clauses; k++) {
        const Sum u = { 0, 1ULL << (f->vars + k) };
        add_product(q, 2 * k, not_literal(f->lit[k][0]), not_literal(f->lit[k][1]));
        add_product(q, 2 * k, u, one);                         /* (1 - l0)(1 - l1) + u = 0 */
        add_product(q, 2 * k + 1, u, not_literal(f->lit[k][2]));    /* u (1 - l2) = 0 */
    }
}
```

```c
static bits outer(int n, bits r, bits s) {                     /* bit n * i + j is r_i * s_j */
    bits m = 0;
    for (int i = 0; i < n; i++) if (r >> i & 1) m |= s << (n * i);
    return m;
}
int honest_f(int n, bits x, bits y) { (void)n; return dot(x, y); }
int honest_g(int n, bits x, bits Y) { return dot(outer(n, x, x), Y); }

int one_round(const Quad *q, Ask *f, Ask *g) {
    const int n = q->n;
    if (!linear_test(f, n) || !linear_test(g, n * n)) return 0;
    const bits r = coins(n), s = coins(n);
    if ((f(r) & f(s)) != corrected(g, n * n, outer(n, r, s))) return 0;
    const bits t = coins(q->m); bits a = 0; int b = 0;         /* a random sum of the equations */
    for (int k = 0; k < q->m; k++) if (t >> k & 1) { a ^= q->a[k]; b ^= q->b[k]; }
    return corrected(g, n * n, a) == b;
}
```

The predictions are 512, 16 (for each *a*, exactly one *b* gives the wrong sum), 0 (1 + 1 is not 1), and 168.

(a) $`2^{64}`$ bits at $`10^9`$ bits per second take about $`1.8 \times 10^{10}`$ seconds, or 585 years. (b) No. The round accepts if and only if all four tests accept. It only saves questions. (c) For 8 unknowns, nothing: eight bits are fewer than 168. For a million unknowns, the verifier still reads only 168 bits. But the name of each place has $`10^{12}`$ bits, so the verifier works more than somebody who checks *x*. And nobody can store the table. So the theorem is about *reading*. The practical systems replace the table by cryptography, and they also make the work of the verifier small.

</details>

## Quiz 35

Allow 2 hours, on paper. Questions 1, 5, 6, and 9 are standard exercises in this field. You find similar ones in [13].

1. *f* and *g* are tables with *n* input bits. Show: if *f* has a distance of less than 1/4 to a linear function, then there is only one such linear function. Give an example with the distance exactly 1/4 to at least two linear functions.
2. The table *f*(*y*) = *x* · *y* + 1 is the opposite of a linear one at each place. How often does the linearity test accept it? What does the correction of Theorem 35.4 read from it?
3. True or false? (a) A table that passes the linearity test for all pairs is linear. (b) If the test accepts with a probability of at least 0.9, the distance to the nearest linear function is at most 0.1. (c) If the distance is 1/8, the test accepts with a probability of exactly 7/8. (d) A random table with 100 input bits passes with a probability of about 1/2.
4. *Find the mistake.* "In test 4, it is enough to choose *one* random equation and check it. If the equations have no solution, at least one is false, so the test finds it with a constant probability."
5. Show that the table *f*($`y_1`$, $`y_2`$) = $`y_1y_2`$ has the scores 1/2, 1/2, 1/2, −1/2. Use them to calculate the probability that the linearity test accepts. Check it by counting pairs.
6. The author could leave out the first table, because *x* · *y* is the sum of the products $`x_ix_i`$ with $`y_i = 1`$. So the verifier reads *f*(*y*) from *g*, at the square with *y* on its diagonal. Which test falls away? How must test 3 be changed, and how many questions does a round have then? Find a limit *δ* and a bound for one round.
7. A verifier uses the tests 1, 2, and 4, but forgets test 3. Describe a proof that it always accepts for the equations $`x_1x_2 = 1`$ and $`x_1 + x_2 = 1`$. How can a liar find such a proof quickly for *n* unknowns, or find out that this way of lying is impossible?
8. A program *P* should calculate *cx* modulo a prime *p*, for a fixed *c*. It is wrong for less than 1% of the inputs. You do not know *c*. How can you find *cx* for a given *x* with an error probability of at most 1/1000? How many calls of *P* do you need, at most?
9. Show that each language with a verifier for a long proof is in NEXP: there are certificates of length $`2^{p(n)}`$ for a polynomial *p*, which can be checked in time $`2^{p(n)}`$ (perhaps with another *p*).
10. Your colleague wants to use Theorem 35.9 to check the results of a cloud service: "The service sends 168 bits, and we are 51% sure." Name two things that are wrong with this plan. Which idea of the last section repairs one of them?
11. In a **rank-1 system** modulo a prime, each equation has the form (sum of unknowns) × (sum of unknowns) = (sum of unknowns), where each sum may have coefficients and a constant. Write the clause (*x* ∨ *y* ∨ ¬*z*) in this form modulo 101, with values 0 and 1. Which additional equations do you need, which were not necessary modulo 2?
12. Compare three ways to be convinced that a formula with *n* variables is satisfiable: read a certificate, use Theorem 35.9, use the PCP theorem. For each one, say what the author pays, what the reader pays, and when you would choose it.

<details><summary>Answers</summary>

1. If $`L_x`$ and $`L_z`$ both had a distance of less than 1/4 to *f*, they would differ in fewer than 1/4 + 1/4 of all places. By Theorem 35.2(b), different ones differ in exactly half. So *x* = *z*. Example: *f*($`y_1`$, $`y_2`$) = $`y_1y_2`$ is 1 only at 11. It differs from 0 at one place, and from $`y_1`$ at the place 10 only. Both distances are 1/4.
2. Never: *f*(*a*) + *f*(*b*) = *x* · *a* + *x* · *b* + 2 = *x* · (*a* + *b*), and *f*(*a* + *b*) is this plus 1. The correction reads *f*(*y* + *r*) + *f*(*r*) = *x* · *y* + 2 = *x* · *y*, always the value of the linear function. (So if the second table is of this kind, only the linearity test can find anything.)
3. (a) True, this is the definition. (b) True: *p* ≤ 1 − *δ* gives *δ* ≤ 0.1. (c) False. The theorem gives bounds: between 5/8 and 7/8. In Figure 35.2, the distance is 1/8, and the test accepts with probability 0.72. (d) True. For nearly all pairs, *a*, *b*, and *a* + *b* are three different places. In a random table, their bits are independent, so the sum is 0 with probability 1/2. The average over all pairs is very near 1/2 for nearly all tables.
4. The probability is not constant. If only one of *m* equations is false, a random one finds it with probability 1/*m*. A sum of a random selection finds it with probability 1/2.
5. The values *F* are +1, +1, +1, −1 for *y* = 00, 10, 01, 11. For *x* = 00: (1 + 1 + 1 − 1)/4 = 1/2. For 10, the signs at 10 and 11 change: (1 − 1 + 1 + 1)/4 = 1/2. For 01: (1 + 1 − 1 + 1)/4 = 1/2. For 11: (1 − 1 − 1 − 1)/4 = −1/2. The sum of the cubes is 3/8 − 1/8 = 1/4, so *p* = 5/8. Counting: a pair with *a* = 0 or *b* = 0 or *a* = *b* is accepted (for *a* = *b*: *f*(0) = 0). These are 4 + 3 + 3 = 10 pairs. For the other 6 pairs, *a*, *b*, *a* + *b* are the three places ≠ 0 in some order, and exactly one of them has the value 1, so the sum is odd. 10/16 = 5/8.
6. Test 1 falls away. In test 3, the squares with *r* or *s* on the diagonal are special places. So all three values must be read with correction: 6 questions. A round has 3 + 6 + 2 = 11 questions. With the limit *δ*: case 1 refuses with a probability of at least *δ*. In case 2a, *x* is the diagonal of *z*, and *z* ≠ *x* ⊗ *x* gives at least 1/4 − 6*δ*. In case 2b, 1/2 − 2*δ*. With *δ* = 1/28, all are at least 1/28.
7. Take *f* = 0 (or any linear table), and *g* = $`L_z`$ for a square *z* that solves the equations as *linear* ones in the *n*² unknowns $`z_{ij}`$: $`z_{12} = 1`$ and $`z_{11} + z_{22} = 1`$, for example $`z_{12} = z_{11} = 1`$ and the rest 0. All tests except 3 accept always. For *n* unknowns, elimination (Theorem 27.10) finds such a *z*, or it shows that even the linear equations have no solution.
8. Choose *r* uniformly, and calculate *P*(*x* + *r*) − *P*(*r*) modulo *p*. This is *cx* with a probability of more than 98%, by the proof of Theorem 35.4. Repeat, and take the most frequent result. With 3 repetitions, the majority is wrong with a probability of at most 3 × 0.02² × 0.98 + 0.02³ ≈ 0.0012, a little too much. With 5: at most 10 × 0.02³ × 0.98² + 5 × 0.02⁴ × 0.98 + 0.02⁵ ≈ 0.00008. So 10 calls are enough. (4 repetitions, 8 calls: at least two wrong of four is about 0.0023 at most, so this is not enough without a better argument.)
9. Let *V* run at most *p*(*n*) steps. Then it writes numbers *i* with at most *p*(*n*) digits, so only the first $`2^{p(n)}`$ bits of *π* matter. These bits are the certificate. The check goes through all $`2^{p(n)}`$ results of the coins, runs *V* with the answers from the certificate, and counts. It says yes if *V* accepts for all. This needs time $`2^{p(n)}`$ times a polynomial (and time to find a bit in the certificate, which is at most $`2^{p(n)}`$ again). If *w* ∈ *L*, a good *π* passes. If *w* ∉ *L*, each *π* is refused for at least half of the coins.
10. First, *who* chooses the 168 places? If the service knows the questions before it fixes the table, it can invent answers that fit. The tables must be fixed first, and nobody can send a table with $`2^{n^2}`$ bits. Second, "51% sure" is not what the theorem says. It says: *if* the statement is false, the verifier accepts with a probability of at most 0.488. How likely the statement is, after the test, also depends on how often this service is wrong. And 0.488 is too much; more rounds are needed. The idea of [8] repairs the first one: cryptography forces the service to answer all questions with one linear function.
11. The literals are false for 1 − *x*, 1 − *y*, *z*. With a new unknown *u*: (1 − *x*) × (1 − *y*) = *u* and *u* × *z* = 0. Modulo 2, there are only the values 0 and 1. Modulo 101, one must force this for each variable: *x* × (*x* − 1) = 0, and the same for *y* and *z*. (For *u*, this follows.)
12. The certificate: the author writes *n* bits, and the reader reads *n* bits and does a short calculation. This is the best choice in nearly all real cases. Theorem 35.9: the author would have to write more than $`2^{N^2}`$ bits, where *N* ≥ *n* is the number of unknowns after the translation. This is more than possible. The reader reads 168 bits, but must toss about 4*N*² coins for each round. Only useful as a part of a construction or for tiny *n*. PCP theorem: the author writes a polynomial number of bits (for the first constructions, with an enormous factor), and the reader reads a constant number. This would make sense if one author writes once, very many readers check, and reading is expensive. In practice, one uses proof systems with cryptography instead.

If you missed question 1, 2, 3, or 5, reread Sections 35.1 and 35.2; for 8, 35.3; for 4, 6, and 7, 35.5 and 35.6; for 11, 35.4; and for 9, 10, and 12, 35.7 and "From idea to use".

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| linear function | 線性函數 | linearity test | 線性測試 |
| Hadamard code | 哈達瑪碼 | self-correction | 自我修正 |
| Fourier coefficient | 傅立葉係數 | quadratic equation | 二次方程式 |
| probabilistically checkable proof | 機率可檢驗證明 | composition | 合成 |
| property testing | 性質測試 | error-correcting code | 錯誤更正碼 |

## References

1. Manuel Blum, Michael Luby, and Ronitt Rubinfeld, "Self-Testing/Correcting with Applications to Numerical Problems", *Journal of Computer and System Sciences* 47(3), 1993, pp. 549–595. (First presented in 1990.) [doi:10.1016/0022-0000(93)90044-W](https://doi.org/10.1016/0022-0000%2893%2990044-W).
2. Mihir Bellare, Don Coppersmith, Johan Håstad, Marcos Kiwi, and Madhu Sudan, "Linearity Testing in Characteristic Two", *IEEE Transactions on Information Theory* 42(6), 1996, pp. 1781–1795. (First presented in 1995.) [doi:10.1109/18.556674](https://doi.org/10.1109/18.556674).
3. Sanjeev Arora, Carsten Lund, Rajeev Motwani, Madhu Sudan, and Mario Szegedy, "Proof Verification and the Hardness of Approximation Problems", *Journal of the ACM* 45(3), 1998, pp. 501–555. (First presented in 1992.) [doi:10.1145/278298.278306](https://doi.org/10.1145/278298.278306).
4. Irit Dinur, "The PCP Theorem by Gap Amplification", *Journal of the ACM* 54(3), 2007, article 12. [doi:10.1145/1236457.1236459](https://doi.org/10.1145/1236457.1236459).
5. László Babai, Lance Fortnow, and Carsten Lund, "Non-deterministic Exponential Time Has Two-Prover Interactive Protocols", *Computational Complexity* 1(1), 1991, pp. 3–40. (First presented in 1990.) [doi:10.1007/BF01200056](https://doi.org/10.1007/BF01200056).
6. Johan Håstad, "Some Optimal Inapproximability Results", *Journal of the ACM* 48(4), 2001, pp. 798–859. [doi:10.1145/502090.502098](https://doi.org/10.1145/502090.502098).
7. John D. Cook, "How NASA's Mariner 9 probe encoded images", blog post, August 13, 2026. [johndcook.com](https://www.johndcook.com/blog/?p=247633).
8. Yuval Ishai, Eyal Kushilevitz, and Rafail Ostrovsky, "Efficient Arguments without Short PCPs", *CCC* 2007, pp. 278–291. [doi:10.1109/CCC.2007.10](https://doi.org/10.1109/CCC.2007.10).
9. Rosario Gennaro, Craig Gentry, Bryan Parno, and Mariana Raykova, "Quadratic Span Programs and Succinct NIZKs without PCPs", *EUROCRYPT* 2013, pp. 626–645. [doi:10.1007/978-3-642-38348-9_37](https://doi.org/10.1007/978-3-642-38348-9_37).
10. Bryan Parno, Jon Howell, Craig Gentry, and Mariana Raykova, "Pinocchio: Nearly Practical Verifiable Computation", *IEEE Symposium on Security and Privacy* 2013, pp. 238–252. [doi:10.1109/SP.2013.47](https://doi.org/10.1109/SP.2013.47).
11. Jens Groth, "On the Size of Pairing-Based Non-interactive Arguments", *EUROCRYPT* 2016, pp. 305–326. [doi:10.1007/978-3-662-49896-5_11](https://doi.org/10.1007/978-3-662-49896-5_11).
12. Daira-Emma Hopwood, Sean Bowe, Taylor Hornby, and Nathan Wilcox, *Zcash Protocol Specification*, version 2026.9.1, Section 5.4.10.2. [zips.z.cash](https://zips.z.cash/protocol/protocol.pdf). Read in December 2026.
13. Sanjeev Arora and Boaz Barak, *Computational Complexity: A Modern Approach*, Cambridge University Press, 2009, Chapters 11 and 22.
14. Nir Bitansky, Alessandro Chiesa, Yuval Ishai, Omer Paneth, and Rafail Ostrovsky, "Succinct Non-interactive Arguments via Linear Interactive Proofs", *TCC* 2013, pp. 315–333. [doi:10.1007/978-3-642-36594-2_18](https://doi.org/10.1007/978-3-642-36594-2_18).
