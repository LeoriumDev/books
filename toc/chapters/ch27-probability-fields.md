# Chapter 27. Probability and finite fields

How many voters must a newspaper ask to know the result of an election up to one percent? About 18,500, if it accepts one wrong forecast in 20. And how many in a country with a thousand times more voters? The same number. The size of the country does not matter at all.

Five computers store a file, and two of them burn. Can the other three always give back the file, whichever two are lost, although each computer stored only a third of its length? Yes. The trick is a curve through three points.

These two answers come from the two topics of this chapter: chance, and arithmetic with finitely many numbers. They seem to have nothing to do with each other. But together, they carry most of the rest of this book. A random question about a polynomial finds out a lie. A random number shows that another number is not a prime. A random sum hides a secret.

This chapter collects the tools, each with a proof. You can read it from beginning to end, or come back when a later chapter needs a tool.

By the end of the chapter you should be able to:

- calculate with events, independence, and expected values, and use the union bound;
- say how many samples one needs for a given error, and prove it;
- add, multiply, and divide modulo a prime number, and solve equations there;
- rebuild lost data from a polynomial;
- use the facts about prime numbers on which prime tests are built.

You need Chapter 3. Section 27.2 uses derivatives once.

## 27.1 Chance

We only need experiments with finitely many possible results: some coins, some dice, a random word with *n* bits.

<div class="thm" id="thm-27-1" data-status="definition" data-uses="">

**Definition 27.1 (probability).** A **probability space** is a finite set of **outcomes**. Each outcome has a probability, a real number ≥ 0, and all of them together have the sum 1. An **event** *A* is a set of outcomes. Its probability P(*A*) is the sum over its outcomes. If all outcomes have the same probability, we say that one is chosen **uniformly**.

If P(*B*) > 0, the probability of *A* **given** *B* is P(*A* | *B*) = P(*A* and *B*) / P(*B*).

A **random variable** *X* gives a number (or another value) to each outcome. Its **expected value** is E(*X*) = the sum of *X*(*o*) × P(*o*) over all outcomes *o*.

Random variables $`X_1, \dots, X_k`$ are **independent** if for all values $`v_1, \dots, v_k`$, the probability that $`X_i = v_i`$ for *all i* is the product of the probabilities of the single events $`X_i = v_i`$. They are **pairwise independent** if each two of them are independent. Events are independent if the variables are that have the value 1 if the event happens, and 0 otherwise. (For two events, it is enough that P(*A* and *B*) = P(*A*) × P(*B*). The other three equations follow, for example P(*A* and not *B*) = P(*A*) − P(*A*) × P(*B*) = P(*A*) × (1 − P(*B*)).)

</div>

<figure>
<img src="../figures/fig27-1.svg" width="680" alt="Table of the sums of two dice. Column 3 is marked. The six cells with the sum 7 are colored, and one of them lies in column 3.">
<figcaption><b>Figure 27.1</b> Two dice: 36 outcomes, each with probability 1/36. The colored column is the event "the first die shows 3". The large numbers are the event "the sum is 7". They meet in one outcome, and 1/36 = 1/6 × 1/6. So they are independent. For "the sum is 6", there are 5 outcomes, and 1/36 is not 1/6 × 5/36. So this one is not independent of the column.</figcaption>
</figure>

<div class="thm" id="thm-27-2" data-status="proved" data-uses="27.1">

**Theorem 27.2 (five rules).**

(a) *Union bound.* The probability that at least one of the events $`A_1, \dots, A_k`$ happens is at most P($`A_1`$) + ... + P($`A_k`$).

(b) *Cases.* Let exactly one of the events $`B_1, \dots, B_k`$ happen in each outcome, and let each have a probability > 0. Then P(*A*) is the sum of P($`B_i`$) × P(*A* | $`B_i`$). So if P(*A* | $`B_i`$) ≤ *e* for each *i*, then P(*A*) ≤ *e*.

(c) E(*X* + *Y*) = E(*X*) + E(*Y*), also if *X* and *Y* are not independent. And E(*cX*) = *c* × E(*X*) for each constant *c*.

(d) If *X* and *Y* are independent, E(*XY*) = E(*X*) × E(*Y*). The same is true for a product of *k* independent variables.

(e) Let $`X_1, \dots, X_k`$ be independent. Then each part of the list is independent, too. And the values $`f_1(X_1), \dots, f_k(X_k)`$ are independent, for any functions $`f_i`$.

</div>
<div class="proof">

1. *(a)* On the left, each outcome that lies in some $`A_i`$ is counted once. On the right, it is counted once for each $`A_i`$ in which it lies. So the right side is at least as large.
2. *(b)* The outcomes of *A* are divided into the parts "*A* and $`B_i`$", and P(*A* and $`B_i`$) = P($`B_i`$) × P(*A* | $`B_i`$). If each second factor is at most *e*, the sum is at most *e* × (P($`B_1`$) + ... + P($`B_k`$)) = *e*.
3. *(c)* Write both sides as sums over the outcomes *o*: the sum of (*X*(*o*) + *Y*(*o*)) × P(*o*) is the sum of *X*(*o*) × P(*o*) plus the sum of *Y*(*o*) × P(*o*). A constant factor can be taken out of the sum.
4. *(e)* To leave out $`X_k`$, add up the equations of the definition over all values $`v_k`$. On the right, the factors P($`X_k = v_k`$) have the sum 1. For the functions, add up the equations over all lists $`v_1, \dots, v_k`$ with $`f_1(v_1) = w_1, \dots, f_k(v_k) = w_k`$. The right side is then the product of the sums, which are P($`f_i(X_i) = w_i`$).
5. *(d)* Collect the outcomes with *X* = *u* and *Y* = *v*. E(*XY*) is the sum of *uv* × P(*X* = *u* and *Y* = *v*) over all pairs. By independence, this is the sum of *u* P(*X* = *u*) × *v* P(*Y* = *v*). This is the product of the two sums E(*X*) and E(*Y*).
6. For *k* variables, use induction. $`X_1, \dots, X_{k-1}`$ are independent by (e). And $`X_1 \cdots X_{k-1}`$ and $`X_k`$ are independent: add up the equations over all $`v_1, \dots, v_{k-1}`$ with the same product.

</div>

**An example: the same number twice.** Many programs give new objects a random name with 122 random bits (a UUID of version 4 [1]). Usually, nobody checks whether the name is new. Let a trillion names be chosen, fewer than $`2^{40}`$. There are fewer than $`2^{79}`$ pairs of names. For each pair, the probability to be equal is $`2^{-122}`$. By the union bound, the probability that *any* two are equal is less than $`2^{79-122} = 2^{-43}`$. The events for different pairs are not all independent, but the union bound does not ask.

The union bound can be far from the truth. With 23 people, there are 253 pairs, and the bound for "two have the same birthday" is 253/365 ≈ 0.69. The exact value is about 0.51 (if all 365 days have the same probability). And with 28 people, the bound is larger than 1 and says nothing. It is good when the result is small.

**An example for (c).** Mix *n* cards. How many of them are still in their old place, on average? For card *i*, let $`X_i`$ be 1 if it is in its old place, and 0 otherwise. Then E($`X_i`$) = 1/*n*. So the expected number is *n* × 1/*n* = 1, for 10 cards and for a million. The variables are not independent, and we did not need it.

A last remark. If E(*X*) = 1, some outcome has *X* ≥ 1, because an average is never larger than all of the numbers. This innocent sentence is a method of proof. We will use it several times: to show that something *exists*, choose at random, and calculate an average.

### Check yourself

1. You toss three fair coins. Are "the first two are equal" and "the last two are equal" independent? And all three events, if we add "the first and the last are equal"?
2. An event has the probability 1/100 in each of 20 experiments, which may influence each other. What can you say about the probability that it happens at least once?
3. Find *X* and *Y* with E(*XY*) ≠ E(*X*) × E(*Y*).

<details><summary>Answers</summary>

1. The first two events: yes. Each has the probability 1/2, and both together 2/8 = 1/4. All three: no. The probability that all three happen is 1/4 and not 1/8. If two of them happen, the third one must happen, too. So the three events are only pairwise independent.
2. It is at most 20/100 = 1/5.
3. *X* = *Y* = a coin with the values 0 and 1. E(*XY*) = 1/2, but the product is 1/4.

</details>

## 27.2 How far from the average?

An expected value alone says little. A lottery ticket can have an expected value of 1 dollar, although nearly all tickets win nothing. How probable is it that *X* is far from E(*X*)?

The **variance** of *X* measures the distance from the average: Var(*X*) = E((*X* − E(*X*))²).

<div class="thm" id="thm-27-3" data-status="proved" data-uses="27.1 27.2">

**Theorem 27.3 (Markov and Chebyshev).** (a) If *X* is never negative and *d* > 0, then P(*X* ≥ *d*) ≤ E(*X*) / *d*.

(b) For each *X* and each *d* > 0, P(|*X* − E(*X*)| ≥ *d*) ≤ Var(*X*) / *d*².

</div>
<div class="proof">

1. *(a)* Take the sum for E(*X*) and leave out all outcomes with *X* < *d*. The sum does not become larger, because *X* ≥ 0. In each of the other outcomes, *X* is at least *d*. So E(*X*) ≥ *d* × P(*X* ≥ *d*).
2. *(b)* Let *Z* = (*X* − E(*X*))². It is never negative. |*X* − E(*X*)| ≥ *d* happens if and only if *Z* ≥ *d*². By (a), this has a probability of at most E(*Z*) / *d*² = Var(*X*) / *d*².

</div>

Now to samples. Let *q* be the unknown part of voters for Ms. A. We ask *k* random voters. $`X_i`$ is 1 if number *i* is for her, and 0 otherwise. Our estimate is the average of the $`X_i`$.

<div class="thm" id="thm-27-4" data-status="proved" data-uses="27.1 27.2 27.3">

**Theorem 27.4 (samples that are only pairwise independent).** Let $`X_1, \dots, X_k`$ be pairwise independent with the values 0 and 1, let $`q_i`$ = P($`X_i`$ = 1), and let *q* be the average of the $`q_i`$. For each *ε* > 0, the average of the $`X_i`$ differs from *q* by *ε* or more with a probability of at most 1/(4*kε*²).

</div>
<div class="proof">

1. Let $`Y_i = X_i - q_i`$. Then E($`Y_i`$) = 0. The square of $`Y_1 + \dots + Y_k`$ is the sum of all $`Y_iY_j`$. For *i* ≠ *j*, $`Y_i`$ and $`Y_j`$ are independent, so E($`Y_iY_j`$) = E($`Y_i`$) × E($`Y_j`$) = 0. Only the squares remain. So the variance of $`X_1 + \dots + X_k`$ is the sum of the E($`Y_i^2`$).
2. E($`Y_i^2`$) = $`q_i(1-q_i)^2 + (1-q_i)q_i^2 = q_i(1-q_i)`$. This is at most 1/4, because 1/4 − *u*(1 − *u*) = (1/2 − *u*)² ≥ 0.
3. So the sum of the $`X_i`$ has a variance of at most *k*/4. Its average is wrong by at least *ε* if the sum is wrong by at least *kε*. By Theorem 27.3(b), the probability is at most (*k*/4) / (*kε*)² = 1/(4*kε*²).

</div>

If *all* of the samples are independent, one can prove much more. The probability of a large error is then *exponentially* small.

<div class="thm" id="thm-27-5" data-status="proved" data-uses="27.1 27.2 27.3">

**Theorem 27.5 (Hoeffding's bound).** Let $`X_1, \dots, X_k`$ be independent with the values 0 and 1, let $`q_i`$ = P($`X_i`$ = 1), and let *q* be the average of the $`q_i`$.

(a) For each *ε* > 0, the average of the $`X_i`$ is at least *q* + *ε* with a probability of at most $`e^{-2\varepsilon^2 k}`$. The same is true for "at most *q* − *ε*". So it differs from *q* by *ε* or more with a probability of at most $`2e^{-2\varepsilon^2 k}`$.

(b) *Majority.* Let a program give a wrong answer with a probability of at most 1/2 − *ε*. Run it *k* times independently. The probability that at least half of the answers are wrong is at most $`e^{-2\varepsilon^2 k}`$. For the error 1/3, this is $`e^{-k/18}`$.

</div>
<div class="proof">

*Idea.* Markov's bound is weak for *X* itself. Use it for $`e^{tX}`$, where a large *X* counts extremely much. Then choose the best *t*.

1. Let *Y* be the sum of all $`X_i - q_i`$, and let *t* > 0. The average is at least *q* + *ε* if and only if *Y* ≥ *εk*, and so if and only if $`e^{tY} \ge e^{t\varepsilon k}`$. By Theorem 27.3(a), the probability is at most $`\mathrm{E}(e^{tY}) / e^{t\varepsilon k}`$.
2. $`e^{tY}`$ is the product of the factors $`e^{t(X_i - q_i)}`$. They are independent by Theorem 27.2(e), because the $`X_i`$ are. By Theorem 27.2(d), $`\mathrm{E}(e^{tY})`$ is the product of the $`\mathrm{E}(e^{t(X_i - q_i)})`$.
3. *Each factor is at most* $`e^{t^2/8}`$. Write *u* for one of the $`q_i`$. The factor is $`(1-u)e^{-tu} + ue^{t(1-u)} = e^{-tu}(1 - u + ue^t)`$. Its logarithm is $`g(t) = -tu + \ln(1 - u + ue^t)`$.
4. We have *g*(0) = 0. The derivative is $`g'(t) = -u + w(t)`$ with $`w(t) = ue^t / (1 - u + ue^t)`$. So *g*′(0) = −*u* + *u* = 0. The second derivative is $`g''(t) = w(t)(1 - w(t))`$. Because 0 ≤ *w*(*t*) ≤ 1, it is at most 1/4.
5. A function whose derivative is at most 1/4 grows by at most *t*/4 from 0 to *t*. So *g*′(*t*) ≤ *t*/4, and therefore *g*(*t*) ≤ *t*²/8.
6. All together, the probability is at most $`e^{kt^2/8 - t\varepsilon k}`$. Take *t* = 4*ε*: the exponent is $`2\varepsilon^2k - 4\varepsilon^2k = -2\varepsilon^2k`$.
7. For "at most *q* − *ε*", use the variables $`1 - X_i`$. Their average is at least (1 − *q*) + *ε*. The union bound gives the last sentence of (a).
8. *(b)* Let $`X_i`$ be 1 if answer *i* is wrong. Then *q* ≤ 1/2 − *ε*. If at least half of the answers are wrong, the average is at least 1/2, which is *q* + *ε*′ with *ε*′ = 1/2 − *q* ≥ *ε*. Use (a) with *ε*′. For the error 1/3, *ε* = 1/6 and 2*ε*² = 1/18.

</div>

<figure>
<img src="../figures/fig27-2.svg" width="680" alt="Probability that at least half of k runs are wrong, for error 1/3. For k = 401: exact 3.1e-12, Hoeffding 2.1e-10, Chebyshev 2.2e-02.">
<figcaption><b>Figure 27.2</b> A program is wrong with probability 1/3. How probable is it that at least half of <i>k</i> runs are wrong? Each step on the left is a factor of 100. Hoeffding's bound is a straight line here, as the exact value nearly is. Chebyshev's bound goes down much more slowly.</figcaption>
</figure>

Back to the newspaper: *ε* = 0.01, and the error should be at most 1/20. So $`2e^{-2\varepsilon^2k} \le 1/20`$, which means *k* ≥ ln(40)/(2*ε*²) ≈ 18,444. The number of voters does not appear. (But the voters must really be chosen at random, and this is the hard part of the job. No formula repairs a sample of people who like to answer questions.)

Note the two prices. For *half* the error *ε*, one needs *four times* as many samples. But for a probability of failure of one in a billion instead of 1/20, one needs only about 6 times as many.

### Check yourself

1. The average income in a town is 30,000 dollars, and nobody has a negative income. What can you say about the number of people with at least 300,000 dollars?
2. How often must one run a program with error 1/3 such that the majority is wrong with a probability of at most $`2^{-100}`$, according to (b)?
3. A program *never* says "yes" wrongly, and says "no" wrongly with probability at most 1/2. Is a majority the best way to use *k* runs?

<details><summary>Answers</summary>

1. At most one tenth of them, by Markov's bound.
2. $`e^{-k/18} \le 2^{-100}`$ if *k* ≥ 18 × 100 × ln 2 ≈ 1,247.7. So 1,248 runs.
3. No. Say "yes" if *any* run says "yes". If the right answer is "no", this is never wrong. If the right answer is "yes", the probability that all *k* runs say "no" is at most $`2^{-k}`$. With the error 1/2, a majority would not help at all.

</details>

## 27.3 Arithmetic with a remainder

An hour on a clock is a number from 0 to 11. Four hours after 10 it is 2. We calculate, and throw away all multiples of 12.

Let *m* ≥ 2. For an integer *a*, let *a* mod *m* be its remainder when divided by *m*, a number from 0 to *m* − 1. We say that *a* and *b* are **equal modulo** *m* (or *congruent*), and write *a* ≡ *b* (mod *m*), if they have the same remainder. This means that *m* divides *a* − *b*. One can add and multiply such numbers, and take the remainder at any time: if *a* = *a*′ + *im* and *b* = *b*′ + *jm*, then *a* + *b* and *ab* differ from *a*′ + *b*′ and *a*′*b*′ only by multiples of *m*. We write $`\mathbb{Z}_m`$ for the numbers 0, ..., *m* − 1 with this addition and multiplication.

So a program can calculate with huge powers, and the numbers stay small. For example, $`a^{13}`$ needs only five multiplications: $`a^2`$, $`a^4`$, $`a^8`$, and then $`a^8 \times a^4 \times a`$. In general, one needs at most two multiplications for each binary digit of the exponent.

Subtraction is no problem either. But can one *divide*? To divide by *a* means to multiply by an **inverse** of *a*: a number *x* with *ax* ≡ 1.

<figure>
<img src="../figures/fig27-3.svg" width="680" alt="x to 3x. Modulo 7: 0 to 0, 1 to 3, 2 to 6, 3 to 2, 4 to 5, 5 to 1, 6 to 4. Modulo 6: 0 to 0, 1 to 3, 2 to 0, 3 to 3, 4 to 0, 5 to 3.">
<figcaption><b>Figure 27.3</b> Multiplication by 3. Left: modulo 7, each number is hit exactly once. So one can go back, and 3 × 5 = 15 ≡ 1 shows that 5 is the inverse of 3. Right: modulo 6, the numbers 1, 3, and 5 meet at 3. One cannot go back, and nothing leads to 1.</figcaption>
</figure>

The key is one of the oldest algorithms that we still use. Let gcd(*a*, *b*) be the greatest common divisor, the largest integer that divides both.

<div class="thm" id="thm-27-6" data-status="proved" data-uses="3.1">

**Theorem 27.6 (Euclid).** Let *a* ≥ *b* ≥ 0 be integers, and *a* > 0. There are integers *x* and *y* with *ax* + *by* = gcd(*a*, *b*). A program finds them with at most 2 log *a* + 1 divisions.

</div>
<div class="proof">

1. If *b* = 0, the gcd is *a* = *a* × 1 + *b* × 0. No division is necessary.
2. Otherwise, divide: *a* = *qb* + *r* with 0 ≤ *r* < *b*. A number that divides *b* and *r* also divides *a*. A number that divides *a* and *b* also divides *r* = *a* − *qb*. So gcd(*a*, *b*) = gcd(*b*, *r*).
3. Repeat this with *b* and *r*. The second number gets smaller each time, so it ends with *b* = 0.
4. Go back: if *bx*′ + *ry*′ is the gcd, then *bx*′ + (*a* − *qb*)*y*′ = *ay*′ + *b*(*x*′ − *qy*′) is, too. So we get *x* = *y*′ and *y* = *x*′ − *qy*′.
5. *How many divisions?* We have *r* < *a*/2: if *b* ≤ *a*/2, because *r* < *b*. If *b* > *a*/2, then *q* = 1 and *r* = *a* − *b* < *a*/2. After two divisions, *r* stands in the first place. So after 2*i* divisions (*i* ≥ 1), the first number is smaller than $`a/2^i`$. It is still at least 1, so *i* < log *a*. So there are at most 2 log *a* + 1 divisions. (Chapter 19 uses the same argument.)

</div>

<div class="thm" id="thm-27-7" data-status="proved" data-uses="27.6">

**Theorem 27.7 (inverses).** (a) A number *a* has an inverse modulo *m* if and only if gcd(*a*, *m*) = 1. There is only one in $`\mathbb{Z}_m`$, and a program finds it in polynomial time. (This means: the number of steps is at most a polynomial in the number of digits of the input. Chapter 19 says it exactly.)

(b) Let *p* be a prime. Each of the numbers 1, ..., *p* − 1 has an inverse modulo *p*. And if *p* divides *ab*, it divides *a* or *b*.

</div>
<div class="proof">

1. *(a)* If gcd(*a*, *m*) = 1, Theorem 27.6 gives *ax* + *my* = 1, so *ax* ≡ 1 (mod *m*). (If *a* ≥ *m* or *a* < 0, first take the remainder.)
2. If *ax* ≡ 1, then *ax* − 1 = *jm* for some integer *j*. A common divisor of *a* and *m* divides *ax* − *jm* = 1. So gcd(*a*, *m*) = 1.
3. If *x* and *x*′ are inverses of *a*, then *x* ≡ *x*(*ax*′) = (*xa*)*x*′ ≡ *x*′.
4. The number of divisions is small by Theorem 27.6. All numbers in the calculation can be taken modulo *m*, so they are short.
5. *(b)* The only divisors of *p* are 1 and *p*. For 1 ≤ *a* < *p*, *p* does not divide *a*, so the gcd is 1.
6. Let *p* divide *ab*, but not *a*. Then *a* has an inverse *x*. From *ab* ≡ 0 we get *b* ≡ *xab* ≡ 0.

</div>

So modulo a prime, one can add, subtract, multiply, and divide by everything except 0. This is so useful that it has a name.

<div class="thm" id="thm-27-8" data-status="definition" data-uses="">

**Definition 27.8 (field).** A **field** is a set *F* with an addition and a multiplication, and with two different elements 0 and 1, such that the usual rules hold: *a* + *b* = *b* + *a*, *ab* = *ba*, (*a* + *b*) + *c* = *a* + (*b* + *c*), (*ab*)*c* = *a*(*bc*), *a*(*b* + *c*) = *ab* + *ac*, *a* + 0 = *a*, and *a* × 1 = *a*. For each *a*, there is an element −*a* with *a* + (−*a*) = 0. And for each *a* ≠ 0, there is an **inverse** $`a^{-1}`$ with $`a \times a^{-1} = 1`$.

</div>

The real numbers and the fractions are fields. The integers are none: 2 has no inverse. By Theorem 27.7, $`\mathbb{Z}_p`$ is a field if *p* is a prime. We write $`\mathbb{F}_p`$ for it. If *m* is not a prime, $`\mathbb{Z}_m`$ is no field.

The smallest field is $`\mathbb{F}_2`$ = {0, 1}, with 1 + 1 = 0. Its addition is "exclusive or", and its multiplication is "and". This is how a theory about numbers comes to bits.

In a field, *ab* = 0 is only possible if *a* = 0 or *b* = 0: if *a* ≠ 0, multiply by $`a^{-1}`$. This small fact is the reason for everything in the next section.

**More fields.** Computers like bytes, and 256 is not a prime. But there is a field with 256 elements. It is *not* $`\mathbb{Z}_{256}`$. Its elements are the 256 bytes. Read a byte as a polynomial with coefficients in $`\mathbb{F}_2`$, for example 00010011 as $`x^4 + x + 1`$. One adds by "exclusive or". To multiply, multiply the polynomials, and take the remainder on dividing by a fixed polynomial of degree 8 that is not a product of smaller ones, such as $`x^8 + x^4 + x^3 + x + 1`$. The proof that inverses exist is the one of Theorem 27.7, with polynomials in the place of integers. In general, there is a field with *q* elements if and only if *q* is a power of a prime [2]. The next section is true for any field. From Section 27.5 on, we use only $`\mathbb{F}_p`$.

### Check yourself

1. Calculate $`3^{100}`$ mod 7. (Use $`3^6 \equiv 1`$.)
2. Find the inverse of 17 modulo 60 with Euclid's method.
3. Why does the inverse of *a* modulo *m* tell you all solutions of *ax* ≡ *b*?

<details><summary>Answers</summary>

1. 100 = 6 × 16 + 4. So $`3^{100} \equiv 3^4 = 81 \equiv 4`$.
2. 60 = 3 × 17 + 9, 17 = 1 × 9 + 8, 9 = 1 × 8 + 1. Backward: 1 = 9 − 8 = 9 − (17 − 9) = 2 × 9 − 17 = 2 × (60 − 3 × 17) − 17 = 2 × 60 − 7 × 17. So the inverse is −7 ≡ 53. Test: 17 × 53 = 901 = 15 × 60 + 1.
3. Multiply both sides by the inverse $`a^{-1}`$: *x* ≡ $`a^{-1}b`$. So there is exactly one solution in $`\mathbb{Z}_m`$.

</details>

## 27.4 A polynomial has few roots

A **polynomial** over a field *F* is an expression $`f = c_0 + c_1x + \dots + c_dx^d`$ with coefficients $`c_i`$ in *F*. If $`c_d \ne 0`$, its **degree** is *d*. The polynomial whose coefficients are all 0 is called the zero polynomial. It has no degree, and we count it to the polynomials "of degree at most *d*" for each *d* ≥ 0. Two polynomials are equal if they have the same coefficients. (Over a finite field, two different polynomials can have the same *values* everywhere. See question 8 of the quiz.) A **root** is an element *a* with *f*(*a*) = 0.

<div class="thm" id="thm-27-9" data-status="proved" data-uses="3.1 27.8">

**Theorem 27.9 (polynomials).** Let *F* be a field and *d* ≥ 0.

(a) A polynomial of degree at most *d* that is not the zero polynomial has at most *d* roots in *F*.

(b) Let $`a_0, \dots, a_d`$ be *d* + 1 different elements of *F*, and $`b_0, \dots, b_d`$ any elements. There is exactly one polynomial *f* of degree at most *d* with $`f(a_i) = b_i`$ for all *i*.

(c) Two different polynomials of degree at most *d* have the same value at no more than *d* places.

</div>
<div class="proof">

1. *(a)* We use induction over *d*. For *d* = 0, *f* is a constant that is not 0. It has no roots.
2. Let *d* ≥ 1, and let *a* be a root. (If there is none, we are done.) We have $`x^i - a^i = (x - a)(x^{i-1} + x^{i-2}a + \dots + a^{i-1})`$. So *f* = *f* − *f*(*a*) = $`c_1(x - a) + c_2(x^2 - a^2) + \dots + c_d(x^d - a^d)`$ = (*x* − *a*) × *g*, where *g* has a degree of at most *d* − 1. *g* is not the zero polynomial, because *f* is not.
3. Let *b* be any root of *f*. Then (*b* − *a*) × *g*(*b*) = 0. In a field, this means *b* = *a* or *g*(*b*) = 0. By the induction hypothesis, *g* has at most *d* − 1 roots. So *f* has at most *d*.
4. *(c)* The difference of the two polynomials has a degree of at most *d* and is not the zero polynomial. Where the two have the same value, the difference has a root. Use (a).
5. *(b)* *At most one:* two different ones would have the same value at *d* + 1 places. This contradicts (c).
6. *At least one:* for each *i*, let $`L_i`$ be the product of all $`(x - a_j) \times (a_i - a_j)^{-1}`$ with *j* ≠ *i*. These are *d* factors, so the degree is *d*. $`L_i`$ has the value 1 at $`a_i`$, and 0 at all other $`a_j`$. So $`f = b_0L_0 + \dots + b_dL_d`$ is what we want.

</div>

<figure>
<img src="../figures/fig27-4.svg" width="680" alt="Two polynomials modulo 11. x² + 2x + 3: [3, 6, 0, 7, 5, 5, 7, 0, 6, 3, 2]. 6x² + 7x + 6: [6, 8, 0, 4, 9, 4, 0, 8, 6, 5, 5]. They meet at x = 2 and 8.">
<figcaption><b>Figure 27.4</b> Two polynomials of degree 2 over the field with 11 elements. There are no curves any more, only 11 points for each. But the rule from school still holds: two different ones meet in at most 2 points.</figcaption>
</figure>

This theorem has two sides, and each has become technology.

**Side 1: lies are visible nearly everywhere.** Somebody claims that two polynomials *f* and *g* are equal. If they are different and have a degree of at most *d*, then a random place *a* shows it with a probability of at least 1 − *d*/*p*. For *d* = 1,000 and *p* near $`2^{61}`$, a liar survives with a probability of about $`2^{-51}`$, after *one* question. Many later chapters live on this sentence.

**Side 2: a few points determine everything.** Let a file consist of *k* numbers from $`\mathbb{F}_p`$, and let *n* be a number with *k* ≤ *n* ≤ *p*. There is exactly one polynomial of degree at most *k* − 1 that has these values at the places 0, ..., *k* − 1. Calculate its values at the places *k*, ..., *n* − 1, too, and store the *n* values on *n* computers. *Any* *k* of them determine the polynomial, and so the file. One calls this an *erasure code*.

<figure>
<img src="../figures/fig27-5.svg" width="680" alt="Blocks [76, 65, 66, 79, 104]. Blocks 1 and 2 are lost. From blocks 0, 3, 4 one gets all of them again.">
<figcaption><b>Figure 27.5</b> Three data blocks (the letters of LAB as numbers) and two more blocks, modulo 257. Two computers are lost. The other three points determine the polynomial of degree 2, and so the lost blocks. This works for each choice of two lost blocks.</figcaption>
</figure>

**A secret for five people.** With a small change, the same idea protects a secret *s* in $`\mathbb{F}_p`$, where *p* is larger than the number of people. Choose a random polynomial *f* of degree at most 2 with *f*(0) = *s*: the coefficients $`c_1`$ and $`c_2`$ are chosen uniformly. Person number *i* gets the number *f*(*i*). For example, take *p* = 31, *s* = 20, and *f* = 20 + 5*x* + 11*x*². The five people get 5, 12, 10, 30, and 10. Any three of them can calculate *f*, and so *s*. What do two of them know? *Nothing at all.* By (b), for each possible secret *s*′, there is exactly one polynomial that fits their two numbers and has *f*(0) = *s*′. So for each secret, their two numbers had the same probability, 1/*p*². They say nothing about the secret. This does not depend on how much the two can calculate.

### Check yourself

1. How many roots does *x*² − 1 have modulo 15? Why is this no contradiction to (a)?
2. A file consists of 10 numbers. We store it on 14 computers as in side 2. How many may be lost? How much more memory do we need than for one copy? Compare it with two extra copies of everything.
3. Two people in the example have (1, 5) and (2, 12). Find a polynomial of degree at most 2 that fits and has the secret 0.

<details><summary>Answers</summary>

1. Four: 1, 4, 11, and 14. $`\mathbb{Z}_{15}`$ is no field: for *x* = 4, (4 − 1) × (4 + 1) = 15 ≡ 0, although no factor is 0.
2. Any 4 may be lost, with 1.4 times the memory. With three copies in all, one needs 3 times the memory, and the loss of 3 computers can already destroy a number: all three copies of it.
3. $`f = c_1x + c_2x^2`$ with $`c_1 + c_2 = 5`$ and $`2c_1 + 4c_2 = 12`$ modulo 31. So $`2c_2 = 2`$, $`c_2 = 1`$, and $`c_1 = 4`$. Test: 4 + 1 = 5 and 8 + 4 = 12.

</details>

## 27.5 Linear equations

An *n*-**vector** over a field *F* is a list *a* = ($`a_1, \dots, a_n`$) of *n* elements. $`F^n`$ is the set of all of them. For two vectors, let *a* · *x* = $`a_1x_1 + \dots + a_nx_n`$. A **linear equation** has the form *a* · *x* = *b*, where *a* and *b* are given, and *x* is unknown. (Below, we also number whole vectors. There, $`a_1`$ is the first vector, and not the first element of *a*.)

One solves a list of linear equations as at school: use one equation to remove an unknown from all the others. In a finite field, this is even easier than with real numbers. There are no rounding errors, and the numbers do not become longer.

<div class="thm" id="thm-27-10" data-status="proved" data-uses="27.7 27.8">

**Theorem 27.10 (elimination).** Let *m* linear equations $`a_i \cdot x = b_i`$ with *n* unknowns over $`\mathbb{F}_p`$ be given.

(a) A program finds a solution, or finds out that there is none, in polynomial time (in *m*, *n*, and the number of digits of *p*).

(b) There is a number *r* ≤ *m*, *n*, the **rank**, which depends only on the vectors $`a_1, \dots, a_m`$ and not on the $`b_i`$, such that the equations have either no solution or exactly $`p^{n-r}`$ solutions. If all $`b_i`$ are 0, there are exactly $`p^{n-r}`$.

(c) The vectors $`a_1, \dots, a_m`$ are called **linearly independent** if $`c_1a_1 + \dots + c_ma_m = 0`$ is only possible with $`c_1 = \dots = c_m = 0`$. They are linearly independent if and only if *r* = *m*. In this case, there is a solution for *each* choice of the $`b_i`$. More than *n* vectors in $`\mathbb{F}_p^n`$ are never linearly independent.

</div>
<div class="proof">

1. *The steps.* We may exchange two equations, multiply an equation by a number ≠ 0, and add a multiple of one equation to another one. Each of these steps can be undone by a step of the same kind. So the set of solutions does not change.
2. *The program.* Go through the unknowns from the first to the last one. Suppose that *r* equations are finished already. Look for an equation among the others in which the current unknown has a coefficient ≠ 0. If there is none, go on with the next unknown. (We call the current one *free*.) If there is one, make it equation number *r* + 1. Multiply it by the inverse of the coefficient, so that the unknown has the coefficient 1. Then subtract multiples of it from *all* other equations, so that the unknown appears only here. (We call the unknown *bound*.) Now *r* + 1 equations are finished.
3. A free unknown has the coefficient 0 in all equations that are not finished. Later, these are only exchanged, multiplied, and combined with each other, so it stays 0. In the same way, a new finished equation has the coefficient 0 at all unknowns that were bound before. So subtracting it does not bring them back. At the end, *r* equations are finished. Each contains one bound unknown with the coefficient 1, some free ones, and no other bound one. All other equations have the form 0 = *b*.
4. *(a)* If some *b* here is not 0, there is no solution. Otherwise, choose any values for the free unknowns. Then each finished equation determines its bound unknown. There are at most *n* rounds with at most a constant times *mn* operations. Each one works with numbers below *p*.
5. *(b)* There are *n* − *r* free unknowns, and each choice of their values gives exactly one solution. So there are $`p^{n-r}`$ solutions, if there is one. The program looks only at the coefficients when it chooses its steps, so *r* does not depend on the $`b_i`$. If all $`b_i`$ are 0, they stay 0, so there is a solution.
6. *(c)* The last sentence follows from the second one, because *r* ≤ *n*. If *r* = *m*, no equation of the form 0 = *b* is left, so there is a solution for each choice of the $`b_i`$. Now suppose that $`c_1a_1 + \dots + c_ma_m = 0`$ with some $`c_i \ne 0`$. Choose $`b_i = 1`$ and all other $`b_j = 0`$. For a solution *x*, we would have 0 = $`(c_1a_1 + \dots + c_ma_m) \cdot x`$ = $`c_1b_1 + \dots + c_mb_m`$ = $`c_i`$, a contradiction. So there is no solution for this choice, and *r* < *m*.
7. Now let *r* < *m*. Then the left side of the last equation has become 0. Keep a second table during the steps: which sum $`c_1a_1 + \dots + c_ma_m`$ of the original left sides is each current one? At the beginning, the lists ($`c_1, \dots, c_m`$) are (1, 0, ..., 0), (0, 1, ..., 0), and so on. They are linearly independent. A step does the same to these lists as to the equations, and they stay linearly independent. An exchange changes only the order of the terms in a sum. If *u* is replaced by *cu* with *c* ≠ 0, a sum *d*(*cu*) + ... = 0 gives *dc* = 0, so *d* = 0. If *u* and *v* are replaced by *u* + *cv* and *v*, then a sum *d*(*u* + *cv*) + *ev* + ... = 0 means *du* + (*e* + *dc*)*v* + ... = 0. So *d* = 0, then *e* = 0, and all others are 0. At the end, the list of the last equation is therefore not (0, ..., 0). But its sum is 0. So $`a_1, \dots, a_m`$ are not linearly independent.

</div>

<figure>
<img src="../figures/fig27-6.svg" width="680" alt="Stages modulo 7: 2 3 1 = 1; 4 1 5 = 1; 1 6 3 = 1 then 1 5 4 = 4; 0 2 3 = 6; 0 1 6 = 4 then 1 0 0 = 3; 0 1 5 = 3; 0 0 1 = 1 then 1 0 0 = 3; 0 1 0 = 5; 0 0 1 = 1">
<figcaption><b>Figure 27.6</b> Three equations modulo 7. In each round, one unknown gets the coefficient 1 in one equation (colored) and disappears from the others. At the end, one reads the solution.</figcaption>
</figure>

What does this have to do with chance? The number of solutions is a probability in disguise.

<div class="thm" id="thm-27-11" data-status="proved" data-uses="27.1 27.2 27.10">

**Theorem 27.11 (random vectors).** Let the vector *r* be chosen uniformly from $`\mathbb{F}_p^n`$.

(a) If *a* ≠ 0, then *a* · *r* takes each value in $`\mathbb{F}_p`$ with probability 1/*p*.

(b) If $`a_1, \dots, a_m`$ are linearly independent, then the random variables $`a_1 \cdot r, \dots, a_m \cdot r`$ are independent, and each is uniform. In particular, for *p* = 2, the values *a* · *r* for *all* $`2^n - 1`$ vectors *a* ≠ 0 are pairwise independent.

(c) Choose *n* + *k* vectors $`r_1, \dots, r_{n+k}`$ independently and uniformly from $`\mathbb{F}_p^n`$. The probability that some *z* ≠ 0 has $`r_i \cdot z = 0`$ for *all* *i* is less than $`p^{-k}`$.

(d) Let $`r_1, \dots, r_k`$ be chosen independently and uniformly from $`\mathbb{F}_2^n`$. For each set *S* ⊆ {1, ..., *k*} that is not empty, let $`r_S`$ be the sum of the $`r_i`$ with *i* in *S*. These $`2^k - 1`$ random vectors are uniform and pairwise independent.

</div>
<div class="proof">

1. *(b)* Take any values $`b_1, \dots, b_m`$. By Theorem 27.10, exactly $`p^{n-m}`$ of the $`p^n`$ vectors *r* have $`a_i \cdot r = b_i`$ for all *i*. So the probability is $`p^{-m}`$, for each choice of values. With *m* = 1, we get (a): one vector *a* ≠ 0 is linearly independent, because *ca* = 0 with *c* ≠ 0 would give *a* = 0. So $`p^{-m}`$ is the product of the single probabilities, and the variables are independent.
2. For *p* = 2: let *a* ≠ *a*′ be two vectors, both ≠ 0. The sums *ca* + *c*′*a*′ with *c*, *c*′ in {0, 1}, not both 0, are *a*, *a*′, and *a* + *a*′. None of them is 0. So *a* and *a*′ are linearly independent, and we can use the first part.
3. *(c)* Fix one *z* ≠ 0. By (a), $`r_i \cdot z = 0`$ has the probability 1/*p* for each *i*, and these events are independent. So all *n* + *k* equations are true with the probability $`p^{-(n+k)}`$. There are $`p^n - 1`$ vectors *z* ≠ 0. By the union bound, the probability is at most $`(p^n - 1) \times p^{-(n+k)} \lt p^{-k}`$.
4. *(d)* Look at one position of the vectors. The *k* bits at this position form a uniform vector in $`\mathbb{F}_2^k`$, and the bit of $`r_S`$ is the sum of the bits in *S*. By (b), for *S* ≠ *T* the bits of $`r_S`$ and $`r_T`$ are independent and uniform: each of the four pairs of values has the probability 1/4. The *n* positions are independent of each other. So each pair of vectors has the probability $`4^{-n}`$.

</div>

Part (b) is a small wonder. From *n* coins, one makes $`2^n - 1`$ random bits, each two of them independent. From 10 coins, one gets 1,023 bits. They are not independent all together, and they cannot be. But for Theorem 27.4, pairs are enough.

### Check yourself

1. How many solutions does *x* + *y* + *z* = 1 have over $`\mathbb{F}_2`$? And over $`\mathbb{F}_5`$?
2. *n* = 2 and *p* = 2: write down the three random bits of part (b), and find out why they are not independent all together.
3. Let *a* ≠ *b* be two words with *n* bits. Alice has *a*, and Bob has *b*. Both know 20 random vectors $`r_i`$. How can they find out with few bits that their words are different?

<details><summary>Answers</summary>

1. The rank is 1. So there are $`2^2`$ = 4 and $`5^2`$ = 25 solutions.
2. $`r_1`$, $`r_2`$, and $`r_1 + r_2`$. The third one is the sum of the other two. For example, all three are never 1 at the same time.
3. Alice sends the 20 bits $`a \cdot r_i`$. Bob compares them with $`b \cdot r_i`$. The vector *a* + *b* (which is the difference over $`\mathbb{F}_2`$) is not 0. So by (a), each bit is different with probability 1/2. All 20 are equal only with the probability $`2^{-20}`$.

</details>

## 27.6 Prime numbers

For prime tests, and later for factoring, we need five facts about multiplication modulo *m*. Let $`\mathbb{Z}_m^\ast`$ be the set of all numbers in $`\mathbb{Z}_m`$ that have an inverse modulo *m*. If *a* and *b* are in it, so is *ab*: its inverse is $`b^{-1}a^{-1}`$. For a prime *p*, $`\mathbb{Z}_p^\ast`$ = {1, ..., *p* − 1}.

<div class="thm" id="thm-27-12" data-status="proved" data-uses="3.10 27.7">

**Theorem 27.12 (Chinese remainder theorem).** Let *m* and *n* be at least 2 with gcd(*m*, *n*) = 1. For each pair (*a*, *b*) with 0 ≤ *a* < *m* and 0 ≤ *b* < *n*, there is exactly one *x* with 0 ≤ *x* < *mn*, *x* ≡ *a* (mod *m*), and *x* ≡ *b* (mod *n*). A program finds it in polynomial time. And *x* is in $`\mathbb{Z}_{mn}^\ast`$ if and only if *a* is in $`\mathbb{Z}_m^\ast`$ and *b* is in $`\mathbb{Z}_n^\ast`$.

</div>
<div class="proof">

1. *At least one.* Let *u* be the inverse of *m* modulo *n*. Take *x* = *a* + *m* × (*u*(*b* − *a*) mod *n*). Then *x* ≡ *a* (mod *m*). Modulo *n*, *x* ≡ *a* + *mu*(*b* − *a*) ≡ *a* + *b* − *a* = *b*. And *x* ≤ *m* − 1 + *m*(*n* − 1) = *mn* − 1.
2. *Only one.* There are *mn* pairs and *mn* numbers *x*. Each *x* belongs to exactly one pair, its two remainders. Because each pair gets at least one *x*, no pair can get two.
3. If *xy* ≡ 1 modulo *mn*, then also modulo *m* and modulo *n*. So *a* and *b* have inverses. On the other hand, let *a*′ and *b*′ be their inverses, and let *y* be the number that belongs to the pair (*a*′, *b*′). Then *xy* − 1 is a multiple of *m* and of *n*. So *xy* belongs to the pair (1, 1), like the number 1, and by step 2, *xy* ≡ 1 modulo *mn*.

</div>

<figure>
<img src="../figures/fig27-7.svg" width="680" alt="Table with the numbers 0 to 14: row = remainder modulo 3, column = remainder modulo 5. Square roots of 1: 1, 4, 11, 14.">
<figcaption><b>Figure 27.7</b> The numbers 0 to 14 in a table with their remainders modulo 3 and modulo 5. Each cell contains exactly one number. If one counts 0, 1, 2, ..., one walks diagonally and comes out at the other side. The colored numbers solve <i>x</i>² ≡ 1: their remainders are 1 or −1 in both directions.</figcaption>
</figure>

One can calculate with the pair instead of *x*: to add or to multiply two numbers, do it for both remainders. So a calculation modulo *mn* is nothing but two calculations at the same time, which know nothing about each other. This has a consequence that will help us to recognize primes.

<div class="thm" id="thm-27-13" data-status="proved" data-uses="27.7 27.9 27.12">

**Theorem 27.13 (powers and square roots).** (a) Let *m* ≥ 2, and let *g* be the number of elements of $`\mathbb{Z}_m^\ast`$. For each *a* in $`\mathbb{Z}_m^\ast`$, $`a^g \equiv 1`$ (mod *m*). In particular, if *p* is a prime and does not divide *a*, then $`a^{p-1} \equiv 1`$ (mod *p*) (*Fermat's little theorem*).

(b) If *p* is a prime, *x*² ≡ 1 (mod *p*) has only the solutions *x* ≡ 1 and *x* ≡ −1.

(c) If *m* and *n* are odd numbers ≥ 3 with gcd(*m*, *n*) = 1, then *x*² ≡ 1 (mod *mn*) has at least four solutions in $`\mathbb{Z}_{mn}`$.

</div>
<div class="proof">

1. *(a)* Let $`x_1, \dots, x_g`$ be all elements of $`\mathbb{Z}_m^\ast`$. Multiply each by *a* (modulo *m*). The results are in $`\mathbb{Z}_m^\ast`$ again, and they are all different, because one can multiply by $`a^{-1}`$. So they are the same numbers in another order. Therefore, the products are equal: $`x_1 \cdots x_g \equiv (ax_1) \cdots (ax_g) = a^g \times x_1 \cdots x_g`$. Multiply by the inverses of all $`x_i`$. For a prime *p*, *g* = *p* − 1.
2. *(b)* *x*² − 1 is a polynomial of degree 2 over the field $`\mathbb{F}_p`$. By Theorem 27.9(a), it has at most two roots, and 1 and −1 are roots. (For *p* = 2, they are the same.)
3. *(c)* By Theorem 27.12, there are numbers for the four pairs (1, 1), (1, −1), (−1, 1), and (−1, −1). The square of each belongs to the pair (1, 1), so it is 1. Because *m* and *n* are at least 3, 1 and −1 are different modulo *m* and modulo *n*. So the four numbers are different.

</div>

The last tool counts. Let *G* be $`\mathbb{Z}_m^\ast`$. We call a set *H* ⊆ *G* **closed** if it is not empty and contains *ab* for all *a* and *b* in *H* (they may be equal).

<div class="thm" id="thm-27-14" data-status="proved" data-uses="3.10 27.7">

**Theorem 27.14 (half or all).** Let *H* be a closed subset of *G* = $`\mathbb{Z}_m^\ast`$. If *H* is not equal to *G*, then *H* contains at most half of the elements of *G*.

</div>
<div class="proof">

1. *H contains 1 and all inverses.* Let *h* be in *H*. The powers *h*, *h*², *h*³, ... are all in *H*, and *H* is finite. So $`h^i \equiv h^j`$ for some 1 ≤ *i* < *j*. Multiply by the inverse of $`h^i`$: $`h^{j-i} \equiv 1`$. So 1 is in *H*. And $`h \times h^{j-i-1} \equiv 1`$, so the inverse of *h* is a power of *h*, or 1 if *j* − *i* = 1. Both are in *H*.
2. Let *g* be in *G*, but not in *H*. Look at the set *gH* of all products *gh* with *h* in *H*. It has as many elements as *H*, because one can multiply by $`g^{-1}`$.
3. *H* and *gH* have no common element: from *gh* ≡ *h*′, we would get *g* ≡ $`h'h^{-1}`$, which is in *H* by step 1.
4. So *G* contains at least twice as many elements as *H*.

</div>

This is a method for proving that a random choice is good. If the *bad* numbers lie in a closed set, and there is *one* number outside, then at least half of the elements of $`\mathbb{Z}_m^\ast`$ are outside.

At last, how many primes are there? We need two theorems whose proofs would lead too far here. A proof of the first one is in [2]. The same book describes the second one.

<div class="thm" id="thm-27-15" data-status="cited" data-uses="">

**Theorem 27.15 (there are enough primes).** (a) For each whole number *N* ≥ 1, there is a prime *p* with *N* < *p* ≤ 2*N* (Pafnuty Chebyshev, 1852; a proof is in [2, Chapter 5]).

(b) Let π(*N*) be the number of primes up to *N*. The quotient of π(*N*) and *N*/ln *N* comes as close to 1 as one likes, when *N* grows (Jacques Hadamard and Charles-Jean de la Vallée Poussin, 1896 [2]).

</div>

So near a large number *N*, about one number in ln *N* is a prime. For numbers with 1,024 bits, this is about one in 710. To find such a prime, a program tries random numbers and tests each one. This needs a fast test, and a later chapter proves one.

### Check yourself

1. Find *x* with 0 ≤ *x* < 35, *x* ≡ 3 (mod 5), and *x* ≡ 2 (mod 7).
2. Is $`2^{14} \equiv 1`$ (mod 15)? What does this say about 15?
3. Let *H* be the set of all *a* in $`\mathbb{Z}_{15}^\ast`$ with $`a^{14} \equiv 1`$. Is it closed? How many elements does it have?

<details><summary>Answers</summary>

1. *x* = 23. (The numbers 2, 9, 16, 23, 30 are ≡ 2 modulo 7, and 23 has the remainder 3 modulo 5.)
2. No. $`2^4 = 16 \equiv 1`$, so $`2^{14} = 2^{12} \times 2^2 \equiv 4`$. So 15 is not a prime, by Fermat's little theorem. Note that we have not found a divisor.
3. It is closed: if $`a^{14} \equiv 1`$ and $`b^{14} \equiv 1`$, then $`(ab)^{14} \equiv 1`$. Each *a* in $`\mathbb{Z}_{15}^\ast`$ has $`a^4 \equiv 1`$, so $`a^{14} \equiv a^2`$. So *H* = {1, 4, 11, 14}, half of the 8 elements.

</details>

## From idea to use

**Samples.** Herman Chernoff published a bound of this form in 1952 [3], and Wassily Hoeffding the one that we proved in 1963 [4]. The numbers of such theorems are guaranteed for *every q*. In practice, one often uses approximations that need fewer samples. And one should not forget the assumption: the samples must be independent and chosen with the right probabilities. A formula cannot check this.

**Lost blocks.** Irving Reed and Gustave Solomon published the codes of side 2 in 1960, in a paper of five pages [5]. They repair not only blocks that are *missing*, but also blocks that are *wrong*. Many storage systems use them. The company Backblaze, for example, reported in 2015 that it divides each file into 17 parts and calculates 3 more. It published its program [6]. Real systems prefer fields with $`2^8`$ or $`2^{16}`$ elements, because then the elements are bytes or pairs of bytes. (A standard of the internet from 2009 describes fields with up to $`2^{16}`$ elements, and the case $`2^8`$ separately [7].)

**Shared secrets.** Adi Shamir described the secret for five people in 1979, on two pages [8]. The program Vault, which stores passwords and keys for companies, uses it: by default, the key that opens the store is divided into 5 shares, and 3 of them are necessary [9].

**One random place.** The method Poly1305 protects messages on the internet against changes. Its main idea is side 1. The message is read as a polynomial over the field with $`2^{130} - 5`$ elements. The two partners know a secret place *r*, and one sends the value at this place, hidden by a second secret number. If somebody changes the message, the value that is sent fits only if the difference of the two polynomials has one of a few special values at *r*. By Theorem 27.9, this is true for only a few *r*. (Some bits of *r* are fixed, to make the calculation faster. So there are $`2^{106}`$ possible *r*.) Daniel Bernstein proposed it in 2005 [10], and it is one of the two methods in a standard of 2018 [11].

**What is not used.** Programs for physics or for engineers solve linear equations, too, but with floating-point numbers, where the rounding errors are the main problem. Our exact version is used for codes, in computer algebra, and in cryptography. The bound 1/(4*kε*²) of Theorem 27.4 is rarely the best choice for a survey, because real samples can be made independent. Its strength is elsewhere: in proofs, and in programs that must save random bits.

## Summary

- The union bound and "the expected value of a sum is the sum of the expected values" are true without independence.
- Markov: P(*X* ≥ *d*) ≤ E(*X*)/*d*. Chebyshev uses the variance. For *k* pairwise independent samples, the average is wrong by *ε* or more with a probability of at most 1/(4*kε*²). For independent ones, this is at most $`2e^{-2\varepsilon^2k}`$. So a majority of runs makes an error exponentially small.
- Modulo a prime, one can divide. Euclid's algorithm finds the inverses.
- A polynomial of degree *d* has at most *d* roots. Any *d* + 1 points determine it.
- *m* linear equations of rank *r* have 0 or $`p^{n-r}`$ solutions. Random sums *a* · *r* are uniform, and for linearly independent vectors they are independent.
- Modulo a prime, $`a^{p-1} \equiv 1`$, and 1 has at most two square roots. Modulo a product of two odd numbers ≥ 3 without common divisor, it has at least four. A closed set contains all or at most half of the elements.

This chapter leaves out infinite probability spaces, the normal distribution, the construction of all finite fields, and how to correct *wrong* blocks. Books about number theory with programs, such as [2], contain much more.

## Lab 27: Samples and remainders

**Goal.** Write the four tools of this chapter: inverses, equations, lost blocks, samples. **Time:** about 4 hours. You can stop after each part. **Files:** [lab-27.zip](https://leorium.com/toc/downloads/lab-27.zip). Unpack it, and open a terminal in its folder.

```bash
sh run.sh
```

**Part 1. Predictions (10 minutes).** Fill in `predict.h`.

**Part 2. Arithmetic (45 minutes).** Write `power` and `inverse`. *Hint for* `inverse`: do not go back at the end. Keep, for each remainder, a number *y* such that the remainder is *y* × *a* modulo *m*.

**Part 3. Equations (90 minutes).** Write `solve`, as in the proof of Theorem 27.10. *Hint:* do not assume that the first coefficient is not 0.

**Part 4. Lost blocks (60 minutes).** Write `rebuild`. You need not calculate the coefficients of the polynomial. Step 6 of the proof of Theorem 27.9 gives its value at any place.

**Part 5. Samples (20 minutes).** Write `estimate`.

**Questions to answer afterward.** (a) What goes wrong in `power` if you use `a * a % m` with *m* near $`2^{61}`$? (b) One can also use `solve` for Part 4. How? (c) The test accepts 60 wrong estimates out of 2,000, although *δ* = 0.05 would allow about 100. Why is this no unfair test?

<details><summary>Solution and answers (open after trying)</summary>

```c
Num power(Num a, Num e, Num m) {
    Num r = 1;                                       /* a^(old e) = r * a^e, all modulo m */
    while (e > 0) {
        if (e % 2 == 1) r = mul(r, a, m);
        a = mul(a, a, m);
        e /= 2;
    }
    return r;
}
Num inverse(Num a, Num m) {
    Num r0 = m, r1 = a, y0 = 0, y1 = 1;              /* r0 = y0 * a and r1 = y1 * a, modulo m */
    while (r1 > 0) {
        const Num q = r0 / r1, r2 = r0 % r1, d = mul(q % m, y1, m), y2 = y0 >= d ? y0 - d : y0 + m - d;
        r0 = r1; r1 = r2; y0 = y1; y1 = y2;
    }
    return r0 == 1 ? y0 : 0;
}
```

```c
int solve(int rows, int cols, Num *a, Num *b, Num p, Num *x) {
    int r = 0, at[60];                               /* the first r rows are finished; row i begins with a 1 in column at[i] */
    for (int c = 0; c < cols && r < rows; c++) {
        int i = r;
        while (i < rows && a[i * cols + c] == 0) i++;
        if (i == rows) continue;                     /* a free unknown */
        for (int j = 0; j < cols; j++) { const Num t = a[i * cols + j]; a[i * cols + j] = a[r * cols + j]; a[r * cols + j] = t; }
        const Num t = b[i]; b[i] = b[r]; b[r] = t;
        const Num inv = inverse(a[r * cols + c], p);
        for (int j = 0; j < cols; j++) a[r * cols + j] = mul(a[r * cols + j], inv, p);
        b[r] = mul(b[r], inv, p);
        for (int k = 0; k < rows; k++) {
            const Num f = a[k * cols + c];
            if (k == r || f == 0) continue;
            for (int j = 0; j < cols; j++) a[k * cols + j] = (a[k * cols + j] + p - mul(f, a[r * cols + j], p)) % p;
            b[k] = (b[k] + p - mul(f, b[r], p)) % p;
        }
        at[r++] = c;
    }
    for (int i = r; i < rows; i++) if (b[i] != 0) return -1;       /* 0 = b[i] */
    for (int j = 0; j < cols; j++) x[j] = 0;                       /* the free unknowns are 0 */
    for (int i = 0; i < r; i++) x[at[i]] = b[i];
    return cols - r;
}
```

```c
int rebuild(int k, int n, Num *block, const char *lost, Num p) {
    int have[60], count = 0;
    for (int i = 0; i < n && count < k; i++) if (!lost[i]) have[count++] = i;
    if (count < k) return 0;
    for (int x = 0; x < n; x++) {
        if (!lost[x]) continue;
        Num sum = 0;
        for (int i = 0; i < k; i++) {                /* the polynomial that is 1 at have[i] and 0 at the other points, at the place x */
            Num up = 1, down = 1;
            for (int j = 0; j < k; j++) {
                if (j == i) continue;
                up = mul(up, ((Num)x + p - (Num)have[j]) % p, p);
                down = mul(down, ((Num)have[i] + p - (Num)have[j]) % p, p);
            }
            sum = (sum + mul(block[have[i]], mul(up, inverse(down, p), p), p)) % p;
        }
        block[x] = sum;
    }
    return 1;
}
```

```c
double estimate(int (*toss)(void), double eps, double delta) {
    const long k = (long)ceil(log(2 / delta) / (2 * eps * eps));
    long ones = 0;
    for (long i = 0; i < k; i++) ones += toss();
    return (double)ones / (double)k;
}
```

The predictions are 10, 4, 7, and 3. (The exact probability in the last one is about 0.0003. Theorem 27.5 only promises 0.0037.)

(a) *a* × *a* can have 122 bits. A variable with 64 bits keeps only the lowest 64, and the remainder of these is something else. (b) The unknowns are the *k* coefficients. Each block that is left gives one equation $`c_0 + c_1i + \dots + c_{k-1}i^{k-1} = f(i)`$. (c) Hoeffding's bound is only an upper bound, and it holds for all *q*. The real probability of a wrong estimate is much smaller here: at most about 0.01.

</details>

## Quiz 27

Allow 2 hours, on paper. Questions 3, 5, 7, 8, and 10 are well-known results. Versions of them are in many textbooks, for example in [2] and [12].

1. A program sends a number from 1 to 100 to each of 10 users, chosen uniformly and independently. Give an upper bound for the probability that at least two users get the same number, with the union bound. Is the exact value larger or smaller?
2. *Find the mistake.* "E(*X*) = 5 and *X* ≥ 0. By Markov, P(*X* ≥ 10) ≤ 1/2. So P(*X* < 10) ≥ 1/2, and because of symmetry, P(*X* = 0) ≤ 1/2, too."
3. Color each edge of a complete graph with *n* vertices red or blue, with a fair coin for each edge. What is the expected number of triangles with three edges of the same color? Conclude: there is a coloring with at most one quarter of all triangles of one color.
4. You know two people. One tells you *X*, a fair coin with the values 0 and 1. The other one tells you *X* + *Y* modulo 2, where *Y* is another fair coin. Show that the two bits are independent, although the second person knows *X*.
5. A list contains *n* numbers. You choose *k* of them uniformly and independently, and take the middle one (*k* is odd). Show: the probability that it belongs to the smallest quarter of the list is at most $`e^{-k/8}`$.
6. Calculate $`7^{222}`$ mod 11 by hand.
7. Show Wilson's theorem: if *p* is a prime, the product 1 × 2 × ... × (*p* − 1) is ≡ −1 modulo *p*. (*Hint:* put each number together with its inverse.)
8. Let *f* be the polynomial $`x^p - x`$ over $`\mathbb{F}_p`$. How many roots does it have? Does it follow that *f* is the zero polynomial?
9. In a system for shared secrets over $`\mathbb{F}_{17}`$, any two of the people can find the secret. Person 1 has the number 10, and person 3 has the number 4. What is the secret? What does person 5 have?
10. A square table contains random bits: *n* rows and *n* columns, each bit a fair coin, all independent. Show that the *n* rows are linearly independent over $`\mathbb{F}_2`$ with the probability $`(1 - 2^{-n})(1 - 2^{-(n-1)}) \cdots (1 - 2^{-1})`$. (*Hint:* add the rows one after the other.)
11. The number *n* = 341 = 11 × 31 has $`2^{340} \equiv 1`$ (mod 341). Show this with small calculations. (Look at $`2^{10}`$.) What does this mean for a prime test that uses only Fermat's little theorem with *a* = 2?
12. Alice sends a file with *k* numbers and 4 more, as in side 2. On the way, *one* number is changed, and Bob does not know which one. Can he find out the right file?

<details><summary>Answers</summary>

1. There are 45 pairs, and each has the probability 1/100. So the bound is 0.45. The exact value is smaller, about 0.37: outcomes with several equal pairs are counted more than once in the union bound.
2. There is no reason for a symmetry. For example, *X* can be 0 with the probability 9/10, and 50 with the probability 1/10. Then E(*X*) = 5. Markov's bound says nothing about small values.
3. A triangle has one color with the probability 2 × 1/8 = 1/4. So the expected number is one quarter of the number of triangles, by Theorem 27.2(c). There is an outcome that is not larger than the average.
4. For each choice of values *u* and *v*, there is exactly one pair with *X* = *u* and *X* + *Y* = *v*, and it has the probability 1/4 = 1/2 × 1/2. (This is Theorem 27.11(b).)
5. Let $`X_i`$ be 1 if number *i* of the sample belongs to the smallest quarter. (If *n* is no multiple of 4, take at most a quarter.) Then *q* ≤ 1/4. If the middle one belongs to it, at least half of the sample does, so the average is at least 1/2 ≥ *q* + 1/4. By Theorem 27.5, the probability is at most $`e^{-2k/16}`$.
6. $`7^{10} \equiv 1`$. 222 = 22 × 10 + 2. So the result is $`7^2 = 49 \equiv 5`$.
7. Each *a* from 1 to *p* − 1 has exactly one inverse, and the inverse of the inverse is *a*. So the numbers form pairs with the product 1, except those that are their own inverse: *a*² ≡ 1. By Theorem 27.13(b), these are 1 and −1. So the product is 1 × (−1). For *p* = 2, the product is 1 ≡ −1.
8. All *p* elements are roots, by Fermat's little theorem (and 0). It is not the zero polynomial: its coefficients are not all 0. There is no contradiction to Theorem 27.9(a), because the degree is *p*. So over a finite field, a polynomial is more than its table of values. For degrees below *p*, two polynomials with the same values are equal.
9. *f*(*x*) = *s* + *cx* with *s* + *c* = 10 and *s* + 3*c* = 4. So 2*c* ≡ −6, *c* ≡ −3 ≡ 14, and *s* = 13. Person 5 has 13 − 15 = −2 ≡ 15.
10. Suppose that the first *i* rows are linearly independent. The next row destroys this if and only if it is a sum of some of them. There are $`2^i`$ such sums, all different because of the independence. The new row is uniform, so this has the probability $`2^{i-n}`$. So the probability that all is well is the product of the $`(1 - 2^{i-n})`$ for *i* = 0, ..., *n* − 1.
11. $`2^{10} = 1024 = 3 \times 341 + 1`$. So $`2^{340} = (2^{10})^{34} \equiv 1`$. So 341 passes this test, although it is not a prime. The test is not enough.
12. Yes. The *k* + 4 numbers lie on a polynomial of degree at most *k* − 1, except at most one. Suppose that two different polynomials of this kind fit all numbers except at most one each. Then they agree in at least *k* + 2 places, which contradicts Theorem 27.9(c). So only one polynomial fits. Bob can find it: he leaves out one number after the other, and tests whether the rest lies on one polynomial. (With 4 more numbers, even two changed ones can be repaired: *k* + 4 − 2 − 2 = *k* places are still too many.)

If you missed question 1, 3, or 4, reread Section 27.1; for 2 and 5, 27.2; for 6, 7, and 11, 27.3 and 27.6; for 8, 9, and 12, 27.4; and for 10, 27.5.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| probability space | 機率空間 | expected value | 期望值 |
| independent | 獨立 | union bound | 聯集上界 |
| variance | 變異數 | Hoeffding's bound | 霍夫丁不等式 |
| congruent modulo *m* | 模 *m* 同餘 | inverse | 反元素 |
| finite field | 有限體 | root of a polynomial | 多項式的根 |
| linearly independent | 線性獨立 | rank | 秩 |
| Chinese remainder theorem | 中國剩餘定理 | Fermat's little theorem | 費馬小定理 |
| erasure code | 抹除碼 | secret sharing | 秘密分享 |

## References

1. K. Davis, B. Peabody, and P. Leach, "Universally Unique IDentifiers (UUIDs)", RFC 9562, 2024. [rfc-editor.org/rfc/rfc9562](https://www.rfc-editor.org/rfc/rfc9562).
2. Victor Shoup, *A Computational Introduction to Number Theory and Algebra*, 2nd edition, Cambridge University Press, 2009. [shoup.net/ntb](https://shoup.net/ntb/).
3. Herman Chernoff, "A Measure of Asymptotic Efficiency for Tests of a Hypothesis Based on the Sum of Observations", *The Annals of Mathematical Statistics* 23(4), 1952, pp. 493–507. [doi:10.1214/aoms/1177729330](https://doi.org/10.1214/aoms/1177729330).
4. Wassily Hoeffding, "Probability Inequalities for Sums of Bounded Random Variables", *Journal of the American Statistical Association* 58(301), 1963, pp. 13–30. [doi:10.1080/01621459.1963.10500830](https://doi.org/10.1080/01621459.1963.10500830).
5. I. S. Reed and G. Solomon, "Polynomial Codes Over Certain Finite Fields", *Journal of the Society for Industrial and Applied Mathematics* 8(2), 1960, pp. 300–304. [doi:10.1137/0108018](https://doi.org/10.1137/0108018).
6. Backblaze, "Backblaze Open-sources Reed-Solomon Erasure Coding Source Code", 2015. [backblaze.com/blog/reed-solomon](https://www.backblaze.com/blog/reed-solomon/).
7. J. Lacan, V. Roca, J. Peltotalo, and S. Peltotalo, "Reed-Solomon Forward Error Correction (FEC) Schemes", RFC 5510, 2009. [rfc-editor.org/rfc/rfc5510](https://www.rfc-editor.org/rfc/rfc5510).
8. Adi Shamir, "How to Share a Secret", *Communications of the ACM* 22(11), 1979, pp. 612–613. [doi:10.1145/359168.359176](https://doi.org/10.1145/359168.359176).
9. HashiCorp, "Seal/Unseal", documentation of Vault. [developer.hashicorp.com/vault/docs/concepts/seal](https://developer.hashicorp.com/vault/docs/concepts/seal).
10. Daniel J. Bernstein, "The Poly1305-AES Message-Authentication Code", *Fast Software Encryption* 2005, pp. 32–49. [doi:10.1007/11502760_3](https://doi.org/10.1007/11502760_3).
11. Y. Nir and A. Langley, "ChaCha20 and Poly1305 for IETF Protocols", RFC 8439, 2018. [rfc-editor.org/rfc/rfc8439](https://www.rfc-editor.org/rfc/rfc8439).
12. Thomas H. Cormen, Charles E. Leiserson, Ronald L. Rivest, and Clifford Stein, *Introduction to Algorithms*, 4th edition, MIT Press, 2022, Chapters 5 and 31.
