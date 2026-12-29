# Chapter 28. Randomized computation

A computer makes a key for the method RSA, which protects connections on the internet. For this, it needs two prime numbers with about 300 decimal digits each. It chooses a random number and asks: is this a prime? Nobody can try all divisors. So the program tosses coins, calculates for less than a second, and says "yes". Is the answer right? Not certainly. But one can make the probability of an error smaller than $`2^{-80}`$, and everybody lives with this.

Is this cheating? In this chapter, we take such programs seriously. What can one compute fast if one may toss coins, and may be wrong very rarely? We will see three problems for which coins help a lot. Then we ask the opposite question: could it be that coins never really help?

By the end of the chapter you should be able to:

- define the classes BPP, RP, and ZPP, and say which kind of error each one allows;
- make an error exponentially small, and calculate the number of runs;
- check a product and an equation without calculating them;
- test whether a number with hundreds of digits is a prime, and prove that the test is good;
- show that BPP lies in the second level of the polynomial hierarchy.

You need Chapters 26 and 27.

## 28.1 Programs that toss coins

A program with coins is a program with a second input: the list of the results of all tosses. If we toss all coins *before* the program begins, the program itself is an ordinary one. So we can use a definition that looks like the one of NP.

<div class="thm" id="thm-28-1" data-status="definition" data-uses="19.7 22.1 27.1">

**Definition 28.1 (BPP, RP, ZPP).** Let *L* be a language, *R* a language in P, and *p* a polynomial whose coefficients are whole numbers ≥ 0. For a word *w*, choose a word *r* over {0, 1} with exactly *p*(|*w*|) letters uniformly. We say that the program **accepts** *w* with the coins *r* if *w*#*r* is in *R*. (The sign # is not in the alphabet of *L*.)

*L* is in **BPP** if there are such *R* and *p* that for each word *w*:

- if *w* is in *L*, the program accepts with a probability of at least 2/3;
- if *w* is not in *L*, the program accepts with a probability of at most 1/3.

*L* is in **RP** if instead: if *w* is in *L*, it accepts with a probability of at least 1/2, and if *w* is not in *L*, it *never* accepts. *L* is in **coRP** if the complement of *L* is in RP. **ZPP** is the set of all languages that are in RP and in coRP.

</div>

BPP stands for "bounded error, probabilistic, polynomial time", RP for "randomized polynomial time", and ZPP for "zero error, probabilistic, polynomial time". John Gill studied these classes in a paper of 1977 [1].

Note where the chance is. *The input is not random.* The probability must be good for *each* input, also for the worst one that an enemy can find. Only the coins are random.

<figure>
<img src="../figures/fig28-1.svg" width="680" alt="Six squares with 64 lists of coins each. Accepting lists: NP 1 and 0, RP 35 and 0, BPP 46 and 17.">
<figcaption><b>Figure 28.1</b> Each small square is one list of coins <i>r</i>, and there are 64 here. It is dark if the program accepts <i>w</i> with these coins. For NP, one dark square is enough, and it may be impossible to find. For RP, at least half are dark, so a random one is good. For BPP, both pictures contain dark squares, but the number is clearly different.</figcaption>
</figure>

So RP is a part of NP: a list of coins that leads to "yes" is a certificate.

**A first example: checking a product.** Somebody gives you three square tables of numbers, *A*, *B*, and *C*, with *n* rows and *n* columns, and says that *C* is the product *AB*. Remember that the product has in row *i*, column *j*, the number $`A_{i1}B_{1j} + \dots + A_{in}B_{nj}`$. To calculate it in the usual way, one needs $`n^3`$ multiplications. All methods that people know need clearly more than $`n^2`$. But to *check* it, about $`3n^2`$ multiplications are enough. This idea was published by Rūsiņš Freivalds [2].

Let *x* be a list of *n* numbers. *Bx* is the list whose number *i* is $`B_{i1}x_1 + \dots + B_{in}x_n`$. To calculate it, one needs $`n^2`$ multiplications. If *AB* = *C*, then *A*(*Bx*) = *Cx* for *each* *x*, because both sides are the same sum in another order.

<div class="thm" id="thm-28-2" data-status="proved" data-uses="27.8 27.11">

**Theorem 28.2 (Freivalds).** Let *A*, *B*, and *C* be tables with *n* rows and *n* columns over the field $`\mathbb{F}_p`$. Choose *x* uniformly from $`\mathbb{F}_p^n`$. If *AB* ≠ *C*, then *A*(*Bx*) = *Cx* has a probability of at most 1/*p*.

</div>
<div class="proof">

1. Let *D* be the table *AB* − *C*. Because *AB* ≠ *C*, *D* has a row *a* that does not contain only zeros.
2. *A*(*Bx*) = (*AB*)*x*, so *A*(*Bx*) = *Cx* means that *Dx* contains only zeros. In particular, *a* · *x* = 0.
3. By Theorem 27.11(a), *a* · *x* has the value 0 with probability 1/*p*.

</div>

<figure>
<img src="../figures/fig28-2.svg" width="680" alt="A = [[1, 2, 0], [3, 1, 4], [0, 5, 2]], B = [[2, 0, 1], [1, 3, 5], [4, 6, 2]], C = [[4, 6, 4], [2, 6, 2], [6, 2, 1]], x = [3, 1, 6], Bx = [5, 1, 2], A(Bx) = [0, 3, 2], Cx = [0, 3, 5], modulo 7.">
<figcaption><b>Figure 28.2</b> Freivalds' check modulo 7. One number of <i>C</i> is wrong (marked). The check calculates three short lists, and never the product. The lists differ, so the product is certainly wrong. This wrong number is not noticed only if the second number of <i>x</i> is 0. This happens for 1 of 7 lists <i>x</i>.</figcaption>
</figure>

With a prime near $`2^{61}`$, one check is enough for each practical purpose. And note: if the check says "wrong", this is certain. An error is possible only in one direction.

### Check yourself

1. A program is right for 99% of all inputs, and always wrong for the others. It uses no coins. Does it show that its language is in BPP?
2. Suppose that one changes "at least 1/2" in the definition of RP to "greater than 0". Which class does one get?
3. For which *x* does Freivalds' check never find an error?

<details><summary>Answers</summary>

1. No. For the bad inputs, the probability of a right answer is 0. The definition speaks about each input.
2. NP. One needs one good *r* for each word in *L*, and none for the others. (In Definition 20.1, a certificate may be shorter than *p*(|*w*|). One can add a 1 and then zeros to give all of them the same length.)
3. For *x* = (0, ..., 0). Both sides are always 0. For *n* ≥ 2, each other fixed *x* is bad, too: an enemy who knows *x* can choose a wrong *C* with *Cx* = *A*(*Bx*). So *x* must be chosen *after* the tables.

</details>

## 28.2 Making the error small

An error of 1/3 sounds terrible. But the number 1/3 has no meaning. One can make the error as small as one likes, for a small price. This is called **amplification**.

<div class="thm" id="thm-28-3" data-status="proved" data-uses="19.8 27.2 27.5 28.1">

**Theorem 28.3 (small errors).** Let *q* be a polynomial with whole numbers ≥ 0 as coefficients, and *q*(*n*) ≥ 1.

(a) Let *L* be in BPP, with a program that uses *p*(*n*) coins. Then there is a program for *L* that uses 18*q*(*n*)*p*(*n*) coins, needs polynomial time, and gives a wrong answer with a probability of less than $`2^{-q(n)}`$ for each word of length *n*.

(b) Let *L* be in RP. Then there is a program for *L* that never accepts a word outside of *L*. For a word in *L*, the probability that it does *not* accept is at most $`2^{-q(n)}`$.

(c) In the definition of BPP, one can write 1/2 + 1/*q*(*n*) for 2/3 and 1/2 − 1/*q*(*n*) for 1/3, with a polynomial *q*(*n*) ≥ 6. The class BPP does not change.

</div>
<div class="proof">

1. *(a)* Run the program *k* = 18*q*(*n*) times, each time with new coins, and accept if more than half of the runs accept. The runs are independent. For each word, one run is wrong with a probability of at most 1/3.
2. If our answer is wrong, at least half of the runs were wrong. By Theorem 27.5(b), this has a probability of at most $`e^{-k/18} = e^{-q(n)} \lt 2^{-q(n)}`$. The number of runs is a polynomial in *n*, and each run needs polynomial time. So all runs together need polynomial time. (The same is true in (b) and (c).)
3. *(b)* Run the program *q*(*n*) times, and accept if at least one run accepts. For a word outside of *L*, no run accepts. For a word in *L*, each run fails with a probability of at most 1/2. They are independent, so all of them fail with a probability of at most $`2^{-q(n)}`$.
4. *(c)* Because *q*(*n*) ≥ 6, 1/2 + 1/*q*(*n*) ≤ 2/3 and 1/2 − 1/*q*(*n*) ≥ 1/3. So each program for the old definition is good for the new one. For the other direction, take a majority of *k* = *q*(*n*)² runs. By Theorem 27.5(b) with *ε* = 1/*q*(*n*), it is wrong with a probability of at most $`e^{-2k/q(n)^2} = e^{-2} \lt 1/3`$.

</div>

<figure>
<img src="../figures/fig28-3.svg" width="680" alt="Number of accepting runs out of 60: for words outside of L around 20, for words in L around 40.">
<figcaption><b>Figure 28.3</b> A program accepts words in <i>L</i> with probability 2/3 and the others with probability 1/3. The bars show how many of 60 runs accept. The two hills hardly touch at the middle, 30. With more runs, the hills become narrow compared with the distance between them.</figcaption>
</figure>

With 1,000 runs, the error is below $`2^{-80}`$. It is more probable that a part of the computer fails during the calculation. An error of this size is no practical problem any more.

But the difference between 1/2 and 1/2 + $`2^{-n}`$ cannot be made large in this way: one would need about $`4^n`$ runs. So the word *bounded* in the name BPP is important.

<div class="thm" id="thm-28-4" data-status="proved" data-uses="20.1 25.1 28.1 28.3">

**Theorem 28.4 (the place of the new classes).** (a) P ⊆ ZPP ⊆ RP ⊆ NP, and RP ⊆ BPP. If *L* is in BPP, its complement is in BPP, too. So also coRP ⊆ BPP.

(b) BPP ⊆ PSPACE.

(c) *L* is in ZPP if and only if there is a program with coins and polynomial time that answers "yes", "no", or "I do not know", such that "yes" and "no" are never wrong, and "I do not know" has a probability of at most 1/2 for each word.

</div>
<div class="proof">

1. *(a)* A program for a language in P can ignore its coins. It never makes an error, so P ⊆ RP. The complement is in P, too, so P ⊆ coRP.
2. ZPP ⊆ RP is clear from the definition. For RP ⊆ NP: as a check, take all *w*#*r* in *R* for which *r* has *exactly* *p*(|*w*|) letters. If *w* is in *L*, at least one such *r* leads to "accept". Otherwise there is none.
3. RP ⊆ BPP: by Theorem 28.3(b) with *q* = 2, the error is at most 1/4 for words in *L*, and 0 for the others.
4. Complement of BPP: change the answer. A probability of at most 1/3 becomes one of at least 2/3, and the other way around.
5. *(b)* Go through all words *r* with *p*(*n*) letters, and count how many lead to "accept". One needs space for *r*, for the counter with *p*(*n*) + 1 digits, and for one run of the program, which is used again for each *r*. At the end, compare the count with half of $`2^{p(n)}`$.
6. *(c)* Let *L* be in ZPP. Run the program for *L* and the one for the complement. If the first one accepts, say "yes". If the second one accepts, say "no". They cannot both accept, and neither ever accepts wrongly. If none accepts, say "I do not know". The one that belongs to the word accepts with a probability of at least 1/2.
7. Now let such a program with three answers be given. If one takes "I do not know" for "no", one gets a program that shows that *L* is in RP. If one accepts exactly for the answer "no", one gets a program that shows that the complement is in RP. (If the program tosses its coins during the run, give it a list of coins at the beginning, as long as its time limit.)

</div>

A program as in (c) can be repeated until it gives an answer. Then it is *always* right, and only the time is random. After *i* rounds, it is still running with a probability of at most $`2^{-i}`$, and on average, it needs at most 1 + 1/2 + 1/4 + ... = 2 rounds. One also says "Las Vegas program" for this kind, and "Monte Carlo program" for a program whose time is limited, but whose answer can be wrong.

<figure>
<img src="../figures/fig28-4.svg" width="680" alt="Inclusions: P in ZPP, ZPP in RP and coRP, RP in NP and BPP, coRP in coNP and BPP, and NP, BPP, coNP in PSPACE.">
<figcaption><b>Figure 28.4</b> The classes of this chapter. A line goes up from a class to one that contains it. No one has proved that any two classes in the picture are different, not even P and PSPACE. How BPP is connected with Σ₂ and Π₂ is shown in Section 28.5.</figcaption>
</figure>

Is BPP a part of NP? Nobody knows. For a word in *L*, most lists of coins lead to "accept". But one list proves nothing, because words outside of *L* also have some.

### Check yourself

1. How many runs of an RP program are necessary for an error of at most $`2^{-80}`$? And of a BPP program, by the proof of (a)?
2. A program is wrong with probability 1/2 for each input. What can one do with it?
3. A program for a language in ZPP says "I do not know" with probability 1/2. What is the probability that one needs more than 10 rounds?

<details><summary>Answers</summary>

1. 80, and 18 × 80 = 1,440. (Since $`e^{-q} \lt 2^{-q}`$, about 1,000 are enough.)
2. Nothing. It gives the same information as one coin.
3. $`2^{-10}`$ = 1/1,024.

</details>

## 28.3 Are two formulas equal?

Is this true for all numbers *x* and *y*?

```math
(x + y)^2 - (x - y)^2 = 4xy
```

At school, one multiplies everything out, and compares. For large expressions, this is hopeless. The product $`(x_1 + y_1)(x_2 + y_2) \cdots (x_{100} + y_{100})`$ is short, but if one multiplies it out, one gets $`2^{100}`$ terms.

There is another method that every student has used secretly: *put in some numbers*. For *x* = 5 and *y* = 3, the left side is 64 − 4 = 60, and the right side is 60. This is no proof. But if the numbers are *random*, it is nearly one.

First, some words. A **polynomial in the variables** $`x_1, \dots, x_n`$ over a field *F* is a sum of terms $`c \times x_1^{i_1} x_2^{i_2} \cdots x_n^{i_n}`$ with *c* in *F*, where each list of exponents appears at most once. The **degree** of such a term with *c* ≠ 0 is the sum $`i_1 + \dots + i_n`$. The degree of the polynomial is the largest degree of its terms. The polynomial without any term is the zero polynomial. For one variable, a polynomial of degree *d* has at most *d* roots. With two variables, there can be many: *xy* is 0 on two whole lines. But compared with *all* places, the roots are still rare.

<div class="thm" id="thm-28-5" data-status="proved" data-uses="3.1 27.1 27.2 27.9">

**Theorem 28.5 (roots are rare).** Let *f* be a polynomial in *n* ≥ 1 variables over a field *F*, not the zero polynomial, with degree *d*. Let *S* be a finite set of elements of *F*, not empty. If $`r_1, \dots, r_n`$ are chosen uniformly and independently from *S*, then $`f(r_1, \dots, r_n) = 0`$ has a probability of at most *d*/|*S*|.

</div>
<div class="proof">

1. We use induction over *n*. For *n* = 1, *f* has at most *d* roots by Theorem 27.9(a). So at most *d* of the |*S*| values are bad.
2. Let *n* ≥ 2. Collect the terms of *f* by the power of $`x_1`$: *f* = $`g_0 + x_1g_1 + x_1^2g_2 + \dots + x_1^kg_k`$, where the $`g_i`$ are polynomials in $`x_2, \dots, x_n`$, and *k* is the largest number such that $`g_k`$ is not the zero polynomial. Each term of $`x_1^kg_k`$ is a term of *f*. So the degree of $`g_k`$ is at most *d* − *k*.
3. Let *A* be the event $`g_k(r_2, \dots, r_n) = 0`$. By the induction hypothesis, P(*A*) ≤ (*d* − *k*)/|*S*|.
4. Now fix any values $`r_2, \dots, r_n`$ for which *A* does not happen. If we put them into *f*, we get a polynomial in $`x_1`$ alone. Its coefficient of $`x_1^k`$ is not 0, so its degree is *k*. The number $`r_1`$ is independent of $`r_2, \dots, r_n`$, so it is still uniform. By step 1, it is a root with a probability of at most *k*/|*S*|. This is true for each choice of such values, so P($`f(r_1, \dots, r_n) = 0`$ | not *A*) ≤ *k*/|*S*|, if "not *A*" is possible at all.
5. If *f* has the value 0, then *A* happens, or "not *A*, and *f* is 0" happens. By the union bound, the probability is at most (*d* − *k*)/|*S*| + *k*/|*S*| = *d*/|*S*|.

</div>

This theorem is usually called the *Schwartz-Zippel lemma*. Richard DeMillo and Richard Lipton (1978), Richard Zippel (1979), and Jacob Schwartz (1980) published versions of it [3], [4], [5].

<figure>
<img src="../figures/fig28-5.svg" width="680" alt="Roots of x²y - y modulo 11: the row y = 0 and the columns x = 1 and x = 10.">
<figcaption><b>Figure 28.5</b> The polynomial <i>x</i>²<i>y</i> − <i>y</i> of degree 3 modulo 11. The dark places are its roots: 31 of 121. The theorem allows at most 3 × 11 = 33. If a formula is wrong by this polynomial, a random place shows it with probability 90/121.</figcaption>
</figure>

Now to formulas. The question whether two of them are the same polynomial is called **polynomial identity testing**. An **expression** is built from whole numbers (in decimal or binary) and variables with +, −, ×, and parentheses. If one multiplies it out, one gets a polynomial. Two expressions are **equal** if one gets the same polynomial. Let EQUAL-EXPRESSIONS be the set of all pairs of equal expressions.

<div class="thm" id="thm-28-6" data-status="proved" data-uses="3.1 19.8 28.1 28.5">

**Theorem 28.6 (testing expressions).** EQUAL-EXPRESSIONS is in coRP. If two expressions are equal, the program always says so.

</div>
<div class="proof">

1. Let *f* and *g* be the two expressions, and let *N* be the length of the input. Let *h* be the polynomial of *f* − *g*. The program must find out whether *h* is the zero polynomial.
2. *The degree is small.* An expression with *m* places where a number or a variable stands has a degree of at most *m*. This is true for *m* = 1. For + and −, the degree is at most the larger one of the two parts. For ×, it is at most the sum. So *h* has a degree of at most *N*.
3. *The program.* Let *k* be the smallest number with $`2^k \ge 2N`$. For each variable, choose a number from *S* = {0, 1, ..., $`2^k`$ − 1} with *k* coins. Calculate the values of *f* and *g*. Say "equal" if they are the same. (Definition 28.1 wants the same number of coins for all inputs of length *N*. There are at most *N* variables, and *k* ≤ *N* + 1. So toss *N*(*N* + 1) coins, and ignore the rest. If the input is not a pair of expressions, it is not in the language, and the program says "no". If there is no variable at all, simply compare the two numbers.)
4. *It needs only polynomial time.* Let *B* ≥ 2 be a number that is not smaller than the absolute value of any number in the input, and of any chosen value. An expression with *m* places has a value whose absolute value is at most $`B^m`$. For *m* = 1, this is clear. If the parts have *i* and *j* places, the value is at most $`B^i + B^j`$ for + and −, and at most $`B^{i+j}`$ for ×. And $`B^i + B^j \le B^{i+j}`$, because $`(B^i - 1)(B^j - 1) \ge 1`$. We can choose *B* with at most a constant times *N* binary digits. So all values have at most a constant times *N*² digits. There are fewer than *N* operations, and each needs polynomial time.
5. *The errors.* If *h* is the zero polynomial, both values are always the same. Otherwise, use Theorem 28.5 in the field of all fractions: they are the same with a probability of at most *N*/$`2^k`$ ≤ 1/2.

</div>

This is one of the most famous gaps in our knowledge. *Nobody knows a program without coins that solves this problem in polynomial time.* If one looks for a problem in BPP that may not be in P, this is the first candidate.

### Check yourself

1. Two expressions in 10 variables are *different polynomials* modulo the prime *p* = $`2^{61}`$ − 1, and their degrees are at most 20. We choose one place uniformly. How probable is a wrong "equal", at most?
2. The program of the theorem works with *polynomials*. Are $`x^2`$ and *x* equal modulo 2, if one looks only at their values?
3. Expressions with repeated squaring, such as "let $`a = x^2`$, $`b = a^2`$, $`c = b^2`$, ...", can have degree $`2^{100}`$ after 100 lines. Which two steps of the proof fail?

<details><summary>Answers</summary>

1. 20/*p* < $`2^{-56}`$. The number of variables does not matter. (But be careful: two different polynomials over the *whole* numbers can be equal modulo *p*, for example *px* and 0. Then no place shows the difference.)
2. They have the same values for *x* = 0 and *x* = 1, but they are different polynomials. The theorem says nothing here: *d*/|*S*| = 2/2 = 1. The field must have more elements than the degree.
3. Step 2 (the degree) and step 4 (the values have about $`2^{100}`$ digits). For the degree, it helps to choose the values from a larger set: *k* may be 101 or more. For the values, one calculates modulo a random number. So also this problem is in coRP, but the proof needs one more idea.

</details>

## 28.4 Is this number a prime?

The best-known randomized program tests whether a number is a prime. Here, one cannot look for divisors: a number with 300 digits has too many candidates.

Instead, we use properties that all primes have. Fermat's little theorem gives a first idea: if *n* is a prime, then $`a^{n-1} \equiv 1`$ (mod *n*) for each *a* from 1 to *n* − 1. If this is false for one *a*, then *n* is certainly not a prime. But there are numbers that are not primes and that pass this test for *all* *a* without a common divisor with *n*. The smallest one is 561 = 3 × 11 × 17. They are called *Carmichael numbers*.

So we need a second property: modulo a prime, 1 has only the square roots 1 and −1 (Theorem 27.13(b)). Write *n* − 1 = $`2^k`$ × *d* with an odd number *d*. Calculate $`a^d`$, and then square *k* times. The last result is $`a^{n-1}`$. If *n* is a prime, it must be 1. And if $`a^d`$ is not 1 already, the number *before* the first 1 must be −1, because its square is 1.

<figure>
<img src="../figures/fig28-6.svg" width="680" alt="n = 561, a = 2: [263, 166, 67, 1, 1]; n = 577, a = 2: [512, 186, 553, 576, 1, 1, 1]; n = 577, a = 5: [557, 400, 171, 391, 553, 576, 1]">
<figcaption><b>Figure 28.6</b> The test for 561 and for the prime 577. Each arrow is a square. 561 − 1 = 16 × 35. For <i>a</i> = 2, the last result is 1, so Fermat's test is content. But the number before the first 1 is 67, which is neither 1 nor −1 = 560. So 561 is no prime. In both rows for 577, the number before the first 1 is 576 = −1.</figcaption>
</figure>

<div class="thm" id="thm-28-7" data-status="proved" data-uses="27.7 27.12 27.13 27.14">

**Theorem 28.7 (Miller and Rabin).** Let *n* ≥ 3 be odd, and *n* − 1 = $`2^kd`$ with *d* odd. We say that a number *a* from 1 to *n* − 1 **passes** if $`a^d \equiv 1`$ (mod *n*), or if $`a^{2^id} \equiv -1`$ (mod *n*) for some *i* with 0 ≤ *i* < *k*.

(a) If *n* is a prime, each *a* passes.

(b) If *n* is not a prime, at most half of the numbers *a* pass.

</div>
<div class="proof">

*Idea.* For (b), find a closed set of numbers that contains all numbers that pass, but not everything. Then Theorem 27.14 says "at most half".

1. *(a)* By Fermat's little theorem, $`a^{2^kd} = a^{n-1} \equiv 1`$. Look at the first *i* with $`a^{2^id} \equiv 1`$. If *i* = 0, *a* passes. Otherwise, $`a^{2^{i-1}d}`$ is a square root of 1 that is not 1. So it is −1 by Theorem 27.13(b), and *a* passes.
2. *(b)* Let *n* not be a prime, and let *G* = $`\mathbb{Z}_n^\ast`$. If *a* passes, then $`a^{n-1} \equiv 1`$: one gets it from 1 or −1 by squaring at least once. (Remember that *k* ≥ 1.) So $`a^{n-2}`$ is an inverse of *a*, and *a* is in *G*. All numbers that pass are in *G*, and *G* has at most *n* − 1 elements. So it is enough to find a closed set *H* that contains all numbers that pass, and that is not equal to *G*.
3. *Case 1: there is a prime p such that p² divides n.* Let *H* be the set of all *a* in *G* with $`a^{n-1} \equiv 1`$. It is closed, it contains 1, and by step 2 it contains all numbers that pass.
4. Let *b* = 1 + *n*/*p*. The number (*n*/*p*)² = *n* × (*n*/*p*²) is a multiple of *n*. So if one multiplies out $`b^j`$, all terms with a second or higher power of *n*/*p* disappear modulo *n*. We get $`b^j \equiv 1 + j \times n/p`$. For *j* = *p*, this is 1 + *n* ≡ 1. So *b* has the inverse $`b^{p-1}`$, and it is in *G*. For *j* = *n* − 1, it is 1 + (*n* − 1) × *n*/*p* ≡ 1 − *n*/*p*, because *n* × *n*/*p* is a multiple of *n*. This is not 1, because 0 < *n*/*p* < *n*. So *b* is not in *H*.
5. *Case 2: there is no such prime.* Let *p* be a prime that divides *n*, and *m* = *n*/*p*. Then *m* is odd and at least 3, because *n* is not a prime. And gcd(*p*, *m*) = 1, because *p* does not divide *m*.
6. There are numbers *a* in *G* and *i* < *k* with $`a^{2^id} \equiv -1`$ (mod *n*), for example *a* = *n* − 1 and *i* = 0, because *d* is odd. Take the *largest* *i* < *k* for which there is such an *a*, and keep one such *a*. Let *H* be the set of all *b* in *G* with $`b^{2^id} \equiv 1`$ or $`b^{2^id} \equiv -1`$ (mod *n*).
7. *H* is closed: the power of a product is the product of the powers, and products of 1 and −1 are 1 or −1. And *H* contains all numbers *b* that pass. If $`b^d \equiv 1`$, then $`b^{2^id} \equiv 1`$. If $`b^{2^jd} \equiv -1`$ for some *j* < *k*, then *j* ≤ *i*, because *i* is the largest one. For *j* = *i*, *b* is in *H*. For *j* < *i*, squaring gives 1.
8. *H is not everything.* By the Chinese remainder theorem, there is a number *b* with *b* ≡ *a* (mod *p*) and *b* ≡ 1 (mod *m*), and it is in $`\mathbb{Z}_n^\ast`$. Then $`b^{2^id}`$ is −1 modulo *p*, and 1 modulo *m*. If it were 1 modulo *n*, it would be 1 modulo *p*. If it were −1 modulo *n*, it would be −1 modulo *m*. But *p* and *m* are at least 3, so 1 and −1 are different modulo both. So *b* is not in *H*.

</div>

<div class="thm" id="thm-28-8" data-status="proved" data-uses="19.8 28.1 28.3 28.7">

**Theorem 28.8 (primes with coins).** The set of all prime numbers, written in binary, is in coRP.

</div>
<div class="proof">

1. We show that the set of all numbers that are *not* primes is in RP. The program must sometimes prove that a number is not a prime, and never say this wrongly.
2. Small and even numbers are easy: 0, 1, and all even numbers except 2 are not primes. Let *n* ≥ 3 be odd, with *t* binary digits.
3. Choose a number *a* with *t* binary digits by *t* coins (it may begin with zeros). If *a* is 0 or at least *n*, give up. Otherwise, test whether *a* passes. If it does not pass, accept: *n* is not a prime, by Theorem 28.7(a).
4. Let *n* not be a prime. There are $`2^t`$ choices for *a*. At least half of the *n* − 1 numbers from 1 to *n* − 1 do not pass, and *n* − 1 ≥ $`2^{t-1}`$: *n* has *t* digits, so *n* ≥ $`2^{t-1}`$, and *n* is odd, but $`2^{t-1}`$ is even for *t* ≥ 2. So the program accepts with a probability of at least 1/4.
5. Do this three times with new coins. The probability that no run accepts is at most $`(3/4)^3 = 27/64 \lt 1/2`$.
6. *The time.* The powers modulo *n* need at most 2*t* multiplications and *k* < *t* squares, and all numbers have at most 2*t* digits.

</div>

Gary Miller published the test in 1976, in a version without coins, which is right if a famous conjecture about numbers is true (the generalized Riemann hypothesis) [6]. Michael Rabin added the coins, in a talk of 1976 and a paper of 1980 [7]. He also proved a better bound: at most *one quarter* of the numbers pass. Robert Solovay and Volker Strassen found another randomized test at about the same time [8].

<figure>
<img src="../figures/fig28-7.svg" width="680" alt="Part of the numbers a that pass, for odd numbers up to 3000 that are not primes. Miller-Rabin: at most 0.25.">
<figcaption><b>Figure 28.7</b> All odd numbers up to 3,000 that are not primes. Each point shows which part of the numbers <i>a</i> passes. For Fermat's test (small gray points), some numbers are above 50%. For the test of Miller and Rabin (colored), no point is above one quarter, and most are near 0.</figcaption>
</figure>

**A surprise in 2002.** For a long time, the primes were the best example of a problem that seemed to need coins. Then Manindra Agrawal, Neeraj Kayal, and Nitin Saxena found a program without coins and with polynomial time (Theorem 19.10). So the primes are in P. In practice, the randomized test is still used, because it is much faster.

**A trap.** A random number with 1,024 bits has passed one test. "So it is a prime with a probability of at least 3/4." *This does not follow!* We only know: *if* it is no prime, it passes with a probability of at most 1/4. But among such numbers, only about one in 710 is a prime. Think of 710 numbers. One is a prime, and it passes. Of the other 709, as far as our bound can tell, up to 177 could pass. So this bound alone proves little. After 40 tests, up to $`709/4^{40}`$ could pass, and now this is really nothing. (The true numbers are much better, because most numbers are not as bad as the worst ones. Ivan Damgård, Peter Landrock, and Carl Pomerance proved in 1993 that a random odd number with 1,024 bits that passes one test is not a prime with a probability of less than $`2^{-40}`$ [20]. But this needs a different proof, and it is only true for *random* numbers.) This confusion of P(*A* | *B*) with P(*B* | *A*) is one of the most common mistakes with probabilities, also in medicine and in courts.

### Check yourself

1. Test *n* = 9 with *a* = 2 and with *a* = 8.
2. Why do we not simply use *a* = 2, 3, 5, and 7 every time?
3. Does the test tell you a divisor of *n*?

<details><summary>Answers</summary>

1. 8 = $`2^3`$ × 1, so *d* = 1 and *k* = 3. For *a* = 2: 2, 4, 16 ≡ 7. None of them is −1 ≡ 8, and the first one is not 1. So 2 does not pass, and 9 is no prime. For *a* = 8 ≡ −1: it passes at once.
2. Then the program would have no coins, and for some fixed numbers, it would *always* be wrong. The smallest number that is *not a prime* and passes for 2, 3, 5, and 7 is 3,215,031,751 [9]. (But if one uses the first 12 primes, one knows that the test is right for all numbers below $`2^{64}`$ [9].)
3. Not in general. It only proves that divisors exist. But look at 561 and *a* = 2: we found 67² ≡ 1. So 561 divides 67² − 1 = 66 × 68, and gcd(66, 561) = 33 is a divisor. A square root of 1 other than 1 and −1 always helps in this way. Chapter 42 uses this for factoring.

</details>

## 28.5 Coins in the second level

BPP and NP seem to be different things. NP asks "is there one?", and BPP asks "are there many?". But there is a connection, and its proof is a beautiful picture.

Let *A* be the set of all lists of coins *r* that lead to "accept". After making the error small, *A* is either nearly everything or nearly nothing. How can one say "nearly everything" with ∃ and ∀?

*Shift the set.* For words *r* and *u* with *m* bits, let *r* ⊕ *u* be the "exclusive or", bit by bit. All words *r* such that *r* ⊕ *u* is in *A* are a shifted copy of *A*, with the same size. If *A* is large, a few shifted copies of it cover *all* words. If *A* is tiny, they cannot.

<figure>
<img src="../figures/fig28-8.svg" width="680" alt="Shifted copies of a set of 12 words, two of which cover all 16 words, and of a set of 3 words.">
<figcaption><b>Figure 28.8</b> Words with 4 bits. Each row is one shifted copy. Left: <i>A</i> contains 12 of 16 words, and two copies together cover all words. Right: <i>A</i> contains 3 words. Four copies have together at most 12 words, so they cannot cover all 16, whatever shifts one chooses.</figcaption>
</figure>

<div class="thm" id="thm-28-9" data-status="proved" data-uses="19.8 26.1 26.2 27.1 27.2 28.1 28.3 28.4">

**Theorem 28.9 (Sipser, Gács, and Lautemann).** BPP ⊆ $`\Sigma_2^P`$, and BPP ⊆ $`\Pi_2^P`$.

</div>
<div class="proof">

1. *A very small error.* Let *L* be in BPP, with a program that uses *p*(*n*) ≥ 1 coins. Use Theorem 28.3(a) with *q*(*n*) = *p*(*n*) + 14. The new program uses *m* = 18*q*(*n*)*p*(*n*) coins, and its error is below $`2^{-q(n)}`$. We claim that this is at most 1/(2*m*). We must show 36(*p* + 14)*p* ≤ $`2^{p+14}`$ for each whole number *p* ≥ 1. The left side is at most 36 × 15*p*² = 540*p*². And $`2^p \ge p^2/2`$ for each *p* ≥ 1, so the right side is at least 8,192*p*².
2. *The statement.* Let $`A_w`$ be the set of all words *r* with *m* bits with which the new program accepts *w*. We claim: *w* is in *L* if and only if

    $$\exists u_1, \dots, u_m\ \forall r:\ r \oplus u_1 \in A_w \text{ or } \dots \text{ or } r \oplus u_m \in A_w.$$

    All words here have *m* bits.

3. *If w is in L.* Choose $`u_1, \dots, u_m`$ uniformly and independently. Fix one *r*. Then the words $`r \oplus u_i`$ are also uniform and independent, because $`u \mapsto r \oplus u`$ only changes the order of the words. Each of them is outside of $`A_w`$ with a probability of less than 1/(2*m*). So all of them are outside with a probability of less than $`(1/(2m))^m \le 2^{-m}`$.
4. There are $`2^m`$ words *r*. By the union bound, the probability that *some* *r* has all $`r \oplus u_i`$ outside of $`A_w`$ is less than $`2^m \times 2^{-m} = 1`$. So there is a choice of $`u_1, \dots, u_m`$ for which this does not happen. This choice makes the statement true.
5. *If w is not in L.* Then $`A_w`$ has fewer than $`2^m/(2m)`$ elements. For any $`u_1, \dots, u_m`$, look at the words *r* for which $`r \oplus u_i`$ is in $`A_w`$. For each *i*, there are |$`A_w`$| of them. So all together, they are fewer than *m* × $`2^m/(2m) = 2^m/2`$. So some *r* is not among them, and the statement is false.
6. *The form.* The last part of the statement can be checked in polynomial time: *m* runs of the program. The word $`u_1 \cdots u_m`$ has *m*² bits, and *r* has *m*. Definition 26.1 wants words of the same length, so we take *m*² bits for *r*, too, and ignore all but the first *m*. So *L* is in $`\Sigma_2^P`$.
7. The complement of *L* is in BPP by Theorem 28.4(a), and so in $`\Sigma_2^P`$. Therefore, *L* is in $`\Pi_2^P`$ by Theorem 26.2(a).

</div>

Step 4 is the method that we promised in Section 27.1: we choose at random to prove that something exists. We do not say how to find it. Michael Sipser published the first proof that BPP lies in the hierarchy in 1983, with an improvement by Péter Gács [10]. The short proof is by Clemens Lautemann, from the same year [11].

<div class="thm" id="thm-28-10" data-status="proved" data-uses="26.4 28.4 28.9">

**Theorem 28.10 (if P = NP, coins do not help).** If P = NP, then BPP = P.

</div>
<div class="proof">

1. If P = NP, then PH = P by Theorem 26.4(b). By Theorem 28.9, BPP is a part of PH. And P ⊆ BPP by Theorem 28.4(a).

</div>

### Check yourself

1. Why does the proof need the small error? What goes wrong in step 5 with the error 1/3?
2. In Figure 28.8 on the left, can one copy be enough?
3. Suppose somebody proves that BPP ≠ P. What follows for P and NP?

<details><summary>Answers</summary>

1. With the error 1/3, $`A_w`$ could contain a third of all words, although *w* is not in *L*. Then three copies or a few more could cover everything, and the statement would be true for a wrong word.
2. No. A copy has as many elements as *A*, and 12 is less than 16.
3. P ≠ NP, by Theorem 28.10.

</details>

## 28.6 Do we need the coins?

Many researchers believe that BPP = P, above all because of the second reason below: each problem that can be solved fast with coins can also be solved fast without. This may be surprising, because we have no such program for EQUAL-EXPRESSIONS. There are two reasons.

First, history. The primes needed coins until 2002. For several other problems, too, programs without coins have been found later.

Second, a theorem. In 1997, Russell Impagliazzo and Avi Wigderson proved: *if* some problem that is solvable in time $`2^{cn}`$, for a constant *c*, needs circuits of exponential size, then BPP = P [12]. (A circuit is a network of small logical parts. Chapter 30 explains it.) The idea is a program that makes many "false coins" from a few true ones, so that no fast program can see the difference. Then one tries all possibilities for the few true ones. So the *hardness* of one problem makes coins unnecessary for all problems in BPP. One calls this **derandomization**, and such false coins **pseudorandom**. Chapter 40 comes back to this. The condition is widely believed, but nobody can prove it.

So the question "do coins help?" is open. We cannot even prove that BPP is different from much larger classes, such as the languages that a nondeterministic machine decides in exponential time.

There is one more open question of another kind. NP has complete problems, and PSPACE, too. For BPP, nobody knows a complete language. The usual construction fails: "given a program and an input, does the program accept with a probability of at least 2/3?" The trouble is that a program can accept with probability 1/2, and then it is not a BPP program. One cannot see from the text of a program whether this ever happens. (With the methods of Chapter 14, one can prove that this is undecidable.)

### Check yourself

1. "BPP = P would mean that random numbers are useless in practice." What do you say?
2. The coins in a real computer are often produced by a program from a short random beginning. Is Theorem 28.7 still true for such coins?

<details><summary>Answers</summary>

1. No. BPP = P allows a program without coins that is much slower, for example with *n*² or $`n^{10}`$ times the work. The primes are the example. And coins have other uses: secrets, for example, need them.
2. The theorem is about numbers *a*, and it is always true. But the conclusion "the error is at most 1/2 in each round" is only proved for uniform and independent *a*. For the output of such a program, it is an additional assumption, which nobody has proved.

</details>

## From idea to use

**Primes.** Each program that makes keys for the method RSA (1977, published in 1978 [13]) needs large primes. Most programs find them as we said: choose, test, repeat. The function `ProbablyPrime` of the language Go, for example, uses the test of Miller and Rabin with as many rounds as one likes, and one test of another kind. Its documentation says honestly that the function is "not suitable" for primes that an enemy may have made [14].

**What can go wrong.** This warning has a reason. In 2018, a group of researchers studied the prime tests in many cryptographic libraries. If a library chooses its numbers *a* in a way that can be predicted, or takes few rounds, one can construct numbers that are no primes and pass with a high probability. For one library in its standard configuration, they found numbers with 2,048 bits that passed with a probability of 1/16, although an error below $`2^{-80}`$ was promised [15]. The mathematics was right. But the number of rounds had been chosen for *random* numbers, and an enemy does not choose at random. This is the difference between an average and "for each input".

**Bad coins.** In 2008, the Linux distribution Debian reported that its version of the library OpenSSL produced predictable random numbers. Somebody had changed a few lines of the program two years before. All keys that were made with it had to be replaced [16]. A test that looks at the *results* does not see such a mistake: the numbers look random.

**Against bad inputs.** Coins also protect programs against people who know them. A hash table is fast on average, but if an enemy knows how it works, the enemy can send keys that all fall into the same place. Therefore, Python adds a random value to the calculation for words, a new one for each start of the program. Its documentation names this reason [17].

**Checking instead of calculating.** Theorems 28.2 and 28.5 are used where one computer does the work and another one checks it. The most important children of this idea are the interactive proofs of Chapter 32. 

**What is not used.** Nobody runs the proof of Theorem 28.9 as a program. It is a statement about the place of a class. The test without coins for primes is not used for keys either, because it is too slow. But the *thinking* in classes such as RP and ZPP is useful: in which direction can my program be wrong, and how do I make it better by repeating it?

## Summary

- A program with coins must be good for *each* input. Only the coins are random.
- RP: errors only for words in *L*. coRP: errors only for the others. BPP: errors on both sides, at most 1/3. ZPP: no errors, but sometimes no answer.
- *k* runs make the error at most $`2^{-k}`$ for RP, and at most $`e^{-k/18}`$ for BPP.
- P ⊆ ZPP ⊆ RP ⊆ NP. RP ⊆ BPP ⊆ $`\Sigma_2^P`$ ∩ $`\Pi_2^P`$. If P = NP, then BPP = P. Nobody knows whether BPP is a part of NP.
- A product of tables is checked with one random list *x* in about 3*n*² multiplications.
- A polynomial of degree *d* that is not zero has the value 0 at a random place with a probability of at most *d*/|*S*|. So one can test expressions for equality. No fast program without coins is known for this.
- If *n* ≥ 3 is odd and not a prime, at most half of all *a* pass the test of Miller and Rabin.

This chapter leaves out random walks on graphs, the class PP (where the error may be nearly 1/2, see Chapter 29), and the many randomized algorithms for sorting, graphs, and data structures. For the latter, see [18].

## Lab 28: Programs that toss coins

**Goal.** Write four programs that toss coins: check a product, compare expressions, test primes, and find the shifts of Theorem 28.9. **Time:** about 4 hours. You can stop after each part. **Files:** [lab-28.zip](https://leorium.com/toc/downloads/lab-28.zip). Unpack it, and open a terminal in its folder.

```bash
sh run.sh
```

**Part 1. Predictions (10 minutes).** Fill in `predict.h`.

**Part 2. Check a product (45 minutes).** Write `product`. You need random numbers from 0 to *P* − 1. *Hint:* `coins() % P` is not perfectly uniform. How large is the difference? You can also throw away numbers that are too large. Choose new numbers in each call, *after* you have got the tables: an enemy may know your program.

**Part 3. Expressions (45 minutes).** Write `same`.

**Part 4. Primes (75 minutes).** Write `prime`. *Hint:* write one function that tests whether *a* passes.

**Part 5. Shifts (45 minutes).** Write `cover`. Try random words, and check whether they are good.

**Questions to answer afterward.** (a) Which of the four programs can give a wrong answer, and in which direction? (b) Part 5 checks its result by trying all *r*. Why is this no proof that BPP = P? (c) In Part 4, how many rounds do you need for an error of $`2^{-40}`$ by Theorem 28.7? And with Rabin's better bound?

<details><summary>Solution and answers (open after trying)</summary>

```c
static void times(int n, const Num *A, const Num *x, Num *y) {       /* y = A x */
    for (int i = 0; i < n; i++) {
        y[i] = 0;
        for (int j = 0; j < n; j++) y[i] = (y[i] + mul(A[i * n + j], x[j], P)) % P;
    }
}
int product(int n, const Num *A, const Num *B, const Num *C) {
    Num x[1200], Bx[1200], ABx[1200], Cx[1200];
    for (int i = 0; i < n; i++) x[i] = below(P);
    times(n, B, x, Bx); times(n, A, Bx, ABx); times(n, C, x, Cx);
    for (int i = 0; i < n; i++) if (ABx[i] != Cx[i]) return 0;
    return 1;
}
```

```c
static Num value(const Expr *f, const Num *x) {
    if (f->kind == NUMBER) return f->v;
    if (f->kind == VAR) return x[f->v];
    const Num a = value(f->a, x), b = value(f->b, x);
    return f->kind == ADD ? (a + b) % P : f->kind == SUB ? (a + P - b) % P : mul(a, b, P);
}
int same(const Expr *f, const Expr *g) {
    Num x[50];
    for (int i = 0; i < 50; i++) x[i] = below(P);
    return value(f, x) == value(g, x);
}
```

```c
static int passes(Num a, Num n) {                    /* the test of Theorem 28.7, n odd */
    Num d = n - 1, x = 1; int k = 0;
    while (d % 2 == 0) { d /= 2; k++; }
    for (Num e = d, s = a; e > 0; e /= 2, s = mul(s, s, n)) if (e % 2 == 1) x = mul(x, s, n);
    if (x == 1) return 1;
    for (int i = 0; i < k; i++, x = mul(x, x, n)) if (x == n - 1) return 1;
    return 0;
}
int prime(Num n) {
    if (n < 2 || n % 2 == 0) return n == 2;
    for (int t = 0; t < 40; t++) if (!passes(1 + below(n - 1), n)) return 0;
    return 1;
}
```

```c
int cover(int m, int (*in)(unsigned r), unsigned *u) {
    for (;;) {
        for (int i = 0; i < m; i++) u[i] = (unsigned)(coins() >> (64 - m));
        unsigned r = 0;
        for (; r < 1u << m; r++) {                   /* is each r covered? */
            int i = 0;
            while (i < m && !in(r ^ u[i])) i++;
            if (i == m) break;
        }
        if (r == 1u << m) return m;
    }
}
```

The predictions are 303, 2, 1024, and 1. For the first one: the difference has degree at most 3, so at most 3/101 of the 101² places are roots. For the second one: only 1 and 14 pass.

(a) `product`, `same`, and `prime` can say 1 wrongly, but never 0. `cover` is never wrong. Only its time depends on the coins: one try fails with a probability of at most $`2^m \times 4^{-m} = 2^{-m}`$. (b) The check goes through all $`2^m`$ words, so it needs exponential time in *m*. The theorem says only that the shifts *exist*. (c) 40, and 20.

The hint in Part 2: $`2^{64}`$ = 8*P* + 8. So with `coins() % P`, the numbers 0 to 7 have the probability 9/$`2^{64}`$, and all others 8/$`2^{64}`$. The largest one is still below $`2^{-60}`$. So this simple way is good enough here.

</details>

## Quiz 28

Allow 2 hours, on paper. Questions 2, 3, 4, 6, 7, 8, 9, and 11 are well-known results or arguments. Versions of them are in many textbooks, for example in [18] and [19].

1. A program for a language *L* accepts words in *L* with a probability of at least 0.4 and other words with a probability of at most 0.3. Show that *L* is in BPP.
2. Show: if *K* and *L* are in RP, then *K* ∩ *L* and *K* ∪ *L* are in RP.
3. Show: if NP ⊆ coRP, then NP = ZPP.
4. *Sampling.* You are given an expression in 100 variables built with "and", "or", and "not" (a formula). You want to know which part of all $`2^{100}`$ assignments makes it true, up to an error of 0.01. How many random assignments do you need for a probability of failure below 1/1000? Does this method solve SAT?
5. *Find the mistake.* "PRIMES is in coRP. The program says 'prime' wrongly with a probability of at most 1/2. I choose a random number with 1,024 bits, run the program 5 times, and it always says 'prime'. So it is a prime with a probability of at least 31/32."
6. In Freivalds' check over the whole numbers, choose each $`x_i`$ from {0, 1} by a fair coin. Show that a wrong product is found with a probability of at least 1/2.
7. Two people have files with *n* bits each, on two continents. They want to test whether the files are equal and send only a few bits. Read a file as a polynomial over $`\mathbb{F}_p`$, where the bits are the coefficients. Describe a method, and calculate the error for *n* = $`2^{40}`$ and a prime *p* between $`2^{61}`$ and $`2^{62}`$. How many bits are sent?
8. Show that Theorem 28.5 cannot be improved in general: for each *d* ≤ |*S*|, find a polynomial in *n* variables with a probability of exactly *d*/|*S*|.
9. Let *n* be a Carmichael number: $`a^{n-1} \equiv 1`$ (mod *n*) for all *a* in $`\mathbb{Z}_n^\ast`$, and *n* is odd and not a prime. Show that no square of a prime divides *n*. (Look at the proof of Theorem 28.7.)
10. A friend finds a program with coins and polynomial time that finds a satisfying assignment for each satisfiable formula with a probability of at least 1/1000. What follows for NP and RP?
11. Show: if NP ⊆ BPP, then NP = RP. (*Hint:* find a satisfying assignment bit by bit, with a program for SAT whose error is very small. Then check it.)
12. In the proof of Theorem 28.9, use the error 1/4 for words in *L*, and 0 for words outside of *L* (as for a language in RP). Show that *m* shifts are enough. (In fact, each number larger than *m*/2 is enough. Why?) Why is this result not interesting?

<details><summary>Answers</summary>

1. Run the program *k* times, and accept if at least 35% of the runs accept. For a wrong answer, the part of accepting runs must be wrong by at least 0.05. By Theorem 27.5(a), this has a probability of at most $`e^{-2 \times 0.0025 \times k}`$. For *k* = 300, it is $`e^{-1.5} \approx 0.22 \lt 1/3`$. (In the case of 0.4, "fewer than 35%" is an error of at least 0.05 below.)
2. *K* ∩ *L*: make both errors at most 1/4, run both programs, and accept if both accept. A word in both is missed with a probability of at most 1/4 + 1/4 = 1/2. A word that is not in both is never accepted. *K* ∪ *L*: accept if at least one program accepts. A word in one of the languages is accepted with a probability of at least 1/2, and no other word is ever accepted.
3. Let *L* be in NP, and let *K* be its complement. *L* is in coRP, which means that *K* is in RP. RP is a part of NP, so *K* is in NP, too. Now use the assumption for *K*: it is in coRP, so *L* is in RP. Therefore, *L* is in ZPP. And ZPP ⊆ NP by Theorem 28.4.
4. ln(2 × 1000)/(2 × 0.0001) ≈ 38,005 are enough, by Theorem 27.5(a). It does not solve SAT: a formula with one satisfying assignment and a formula with none differ only by $`2^{-100}`$.
5. This confuses P(says "prime" | not a prime) with P(not a prime | says "prime"). Only one in about 710 such numbers is a prime. By the bound alone, about 709/32 ≈ 22 others could also pass 5 times, for each prime. So the conclusion does not follow. (With 60 runs, it would be fine.)
6. Let *a* be a row of *AB* − *C* that is not zero, and $`a_j \ne 0`$. Fix all $`x_i`$ with *i* ≠ *j*. The sum *a* · *x* has two different values for $`x_j`$ = 0 and $`x_j`$ = 1. So at most one of them gives 0. By the rule for cases (Theorem 27.2(b)), *a* · *x* = 0 has a probability of at most 1/2.
7. Alice chooses a random *a* in $`\mathbb{F}_p`$, and sends *a* and *f*(*a*). Bob compares the second number with *g*(*a*). If the files are different, *f* − *g* is not the zero polynomial and has a degree below *n*. So the error is at most $`2^{40}/2^{61} = 2^{-21}`$. Two numbers with 62 bits are sent, so 124 bits, for a file with 137 billion bytes.
8. Let $`s_1, \dots, s_d`$ be different elements of *S*, and *f* = $`(x_1 - s_1) \cdots (x_1 - s_d)`$. It is 0 exactly if $`x_1`$ is one of the *d* elements.
9. This is case 1. If *p*² divides *n*, the number *b* = 1 + *n*/*p* is in $`\mathbb{Z}_n^\ast`$, and $`b^{n-1}`$ is not 1.
10. Check each result: put the assignment into the formula. So a formula that is not satisfiable is never accepted. With 1,000 runs, a satisfiable formula is missed with a probability of at most $`(1 - 1/1000)^{1000} \lt 1/e \lt 1/2`$. So SAT is in RP. With a fast translation, NP ⊆ RP, so NP = RP.
11. Let SAT be in BPP. Begin with a formula *F* of length *n* with *v* ≤ *n* variables. We fix one variable after the other as in Theorem 20.11. This makes the formulas longer, but only up to some length *m* that is a polynomial in *n*. Add unused signs to each question, so that all questions have exactly the length *m*. By Theorem 28.3(a), there is a program for SAT with an error of at most 1/(4*n*) for this length. Now ask whether the formula is still satisfiable with $`x_1`$ = 1, and so on. These are at most *n* questions. If *F* is satisfiable, all answers are right with a probability of at least 3/4, by the union bound. (Imagine the run with right answers. Its questions are fixed, and we need only that these questions get right answers.) Then the assignment is satisfying. Check it at the end, and accept only if it is. So SAT is in RP, and NP ⊆ RP ⊆ NP.
12. With *k* shifts, the probability that some *r* is not covered is at most $`2^m \times 4^{-k}`$. This is less than 1 for *k* = *m*, and for each *k* > *m*/2. In the other case, $`A_w`$ is empty, and no shift covers anything. But we know more already: RP ⊆ NP, which is the first level.

If you missed question 1, 2, or 10, reread Sections 28.1 and 28.2; for 3, 4, and 11, also Theorem 28.4 and Section 27.2; for 6, 7, and 8, 28.3; for 5 and 9, 28.4; and for 12, 28.5.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| randomized algorithm | 隨機演算法 | error probability | 錯誤機率 |
| amplification | 機率放大 | majority | 多數決 |
| polynomial identity testing | 多項式恆等測試 | degree | 次數 |
| primality test | 質數測試 | Carmichael number | 卡邁克爾數 |
| pseudorandom | 偽隨機 | derandomization | 去隨機化 |

## References

1. John Gill, "Computational Complexity of Probabilistic Turing Machines", *SIAM Journal on Computing* 6(4), 1977, pp. 675–695. [doi:10.1137/0206049](https://doi.org/10.1137/0206049).
2. Rūsiņš Freivalds, "Fast Probabilistic Algorithms", *Mathematical Foundations of Computer Science* 1979, pp. 57–69. [doi:10.1007/3-540-09526-8_5](https://doi.org/10.1007/3-540-09526-8_5).
3. Richard A. DeMillo and Richard J. Lipton, "A Probabilistic Remark on Algebraic Program Testing", *Information Processing Letters* 7(4), 1978, pp. 193–195. [doi:10.1016/0020-0190(78)90067-4](https://doi.org/10.1016/0020-0190%2878%2990067-4).
4. Richard Zippel, "Probabilistic Algorithms for Sparse Polynomials", *Symbolic and Algebraic Computation*, 1979, pp. 216–226. [doi:10.1007/3-540-09519-5_73](https://doi.org/10.1007/3-540-09519-5_73).
5. J. T. Schwartz, "Fast Probabilistic Algorithms for Verification of Polynomial Identities", *Journal of the ACM* 27(4), 1980, pp. 701–717. [doi:10.1145/322217.322225](https://doi.org/10.1145/322217.322225).
6. Gary L. Miller, "Riemann's Hypothesis and Tests for Primality", *Journal of Computer and System Sciences* 13(3), 1976, pp. 300–317. [doi:10.1016/S0022-0000(76)80043-8](https://doi.org/10.1016/S0022-0000%2876%2980043-8).
7. Michael O. Rabin, "Probabilistic Algorithm for Testing Primality", *Journal of Number Theory* 12(1), 1980, pp. 128–138. [doi:10.1016/0022-314X(80)90084-0](https://doi.org/10.1016/0022-314X%2880%2990084-0).
8. R. Solovay and V. Strassen, "A Fast Monte-Carlo Test for Primality", *SIAM Journal on Computing* 6(1), 1977, pp. 84–85. [doi:10.1137/0206006](https://doi.org/10.1137/0206006).
9. Jonathan Sorenson and Jonathan Webster, "Strong Pseudoprimes to Twelve Prime Bases", *Mathematics of Computation* 86, 2017, pp. 985–1003. [doi:10.1090/mcom/3134](https://doi.org/10.1090/mcom/3134).
10. Michael Sipser, "A Complexity Theoretic Approach to Randomness", *STOC* 1983, pp. 330–335. [doi:10.1145/800061.808762](https://doi.org/10.1145/800061.808762).
11. Clemens Lautemann, "BPP and the Polynomial Hierarchy", *Information Processing Letters* 17(4), 1983, pp. 215–217. [doi:10.1016/0020-0190(83)90044-3](https://doi.org/10.1016/0020-0190%2883%2990044-3).
12. Russell Impagliazzo and Avi Wigderson, "P = BPP if E Requires Exponential Circuits: Derandomizing the XOR Lemma", *STOC* 1997, pp. 220–229. [doi:10.1145/258533.258590](https://doi.org/10.1145/258533.258590).
13. R. L. Rivest, A. Shamir, and L. Adleman, "A Method for Obtaining Digital Signatures and Public-Key Cryptosystems", *Communications of the ACM* 21(2), 1978, pp. 120–126. [doi:10.1145/359340.359342](https://doi.org/10.1145/359340.359342).
14. The Go Authors, documentation of `ProbablyPrime` in the package `math/big`. [pkg.go.dev/math/big](https://pkg.go.dev/math/big#Int.ProbablyPrime).
15. Martin R. Albrecht, Jake Massimo, Kenneth G. Paterson, and Juraj Somorovsky, "Prime and Prejudice: Primality Testing Under Adversarial Conditions", *CCS* 2018, pp. 281–298. [eprint.iacr.org/2018/749](https://eprint.iacr.org/2018/749).
16. Debian, "DSA-1571-1 openssl: predictable random number generator", May 13, 2008. [debian.org/security/2008/dsa-1571](https://www.debian.org/security/2008/dsa-1571).
17. The Python Software Foundation, *The Python Language Reference*, "Data model", `object.__hash__`. [docs.python.org](https://docs.python.org/3/reference/datamodel.html#object.__hash__).
18. Rajeev Motwani and Prabhakar Raghavan, *Randomized Algorithms*, Cambridge University Press, 1995. [doi:10.1017/CBO9780511814075](https://doi.org/10.1017/CBO9780511814075).
19. Michael Sipser, *Introduction to the Theory of Computation*, 3rd edition, Cengage, 2013, Section 10.2.
20. Ivan Damgård, Peter Landrock, and Carl Pomerance, "Average Case Error Estimates for the Strong Probable Prime Test", *Mathematics of Computation* 61(203), 1993, pp. 177–194. [doi:10.1090/S0025-5718-1993-1189518-9](https://doi.org/10.1090/S0025-5718-1993-1189518-9).
