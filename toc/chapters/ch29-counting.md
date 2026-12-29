# Chapter 29. Counting problems

So far, almost all questions had the answer yes or no. Now we ask "how many?". How many ways are there through a network? How many inputs make this program crash? What is the probability that a patient is ill, if we know three symptoms? All these questions are about counting.

Counting can be much harder than deciding. There are problems for which a child can find *one* solution, but nobody knows how to count all of them. And a theorem of Seinosuke Toda says: with exact counting, one could decide *every* problem in the polynomial hierarchy.

But there is good news, too. Often it is enough to know the number up to a few percent. And this is much easier.

By the end of the chapter you should be able to:

- say what #P is, and show that a function is in it;
- count the words of a finite automaton with a table;
- show that counting is hard for a problem in which deciding is easy;
- explain what the class PP has to do with counting;
- estimate a number of solutions with samples, and say why the simple way fails;
- estimate it with random equations and a SAT solver.

You need Chapters 20, 21, 26, 27, and 28. You will also meet again: automata and the subset construction (Chapters 4 and 5), SAT solvers (Chapter 22), and PSPACE (Chapter 25).

## 29.1 How many certificates?

Remember NP: a word *w* is in the language if it has a certificate. Now count the certificates.

<div class="thm" id="thm-29-1" data-status="definition" data-uses="20.1">

**Definition 29.1 (#P).** Let *R* be a language in P, and *p* a polynomial whose coefficients are whole numbers ≥ 0. For each word *w*, let *f*(*w*) be the number of words *u* over {0, 1} with at most *p*(|*w*|) letters such that *w*#*u* ∈ *R*. The class of all such functions *f* is **#P** (say "sharp P"). Leslie Valiant introduced it in 1979 [1].

</div>

Here are three questions about the same formula.

<figure>
<img src="../figures/fig29-1.svg" width="680" alt="The eight choices for x, y, z. Four of them make the formula true: 010, 011, 101, 111.">
<figcaption><b>Figure 29.1</b> The eight choices for (<i>x</i> ∨ <i>y</i>) ∧ (¬<i>x</i> ∨ <i>z</i>). SAT asks whether there is a colored box. #SAT asks for their number.</figcaption>
</figure>

**#SAT** is the function that gives for each formula with *n* variables the number of choices (out of $`2^n`$) that make it true. It is in #P: the certificate has one bit for each variable. In the same way, one can count cliques with *k* vertices, Hamilton paths, or subsets with a given sum.

<div class="thm" id="thm-29-2" data-status="proved" data-uses="25.1 29.1">

**Theorem 29.2 (first facts).** (a) Each function in #P can be calculated with polynomial space.

(b) If each function in #P can be calculated in polynomial time, then P = NP.

(c) If *f* and *g* are in #P, then so are *f* + *g* and *f* × *g*.

</div>
<div class="proof">

1. *(a)* Go through all words *u* with at most *p*(|*w*|) letters, one after the other, in the same cells. Check each one, and count. There are fewer than $`2^{p(|w|)+1}`$ such words, so the counter has at most *p*(|*w*|) + 1 bits.
2. *(b)* A word is in the language if and only if its number of certificates is not 0.
3. *(c)* For the sum: the certificates are 0*u* for each certificate *u* of *f*, and 1*v* for each certificate *v* of *g*. For the product: we need one word for each *pair* (*u*, *v*). Write each letter of *u* twice, then 01, and then *v*. From this word, one can get back *u* and *v* in only one way. So different pairs give different words. The checks run in polynomial time, and the lengths are polynomials.

</div>

### Check yourself

1. Is the function "number of prime factors of *n*, each one counted once" in #P? What is the certificate?
2. A student says: "*f* − *g* is in #P as well." Why is this doubtful?

<details><summary>Answers</summary>

1. Yes. The certificate is a prime number that divides *n*, in binary, without zeros at the beginning. Both tests are in P (Theorem 19.10).
2. *f* − *g* can be negative, and a number of certificates cannot. Even if it is never negative, there is no reason why a check with polynomial time should accept exactly *f* − *g* words. How could it know which ones to leave out?

</details>

## 29.2 Easy counting

Sometimes counting is easy. How many words with *n* letters over {0, 1} do *not* contain 11? One could write down all $`2^n`$ words. But look at the DFA. Two words that lead to the same state have the same future. So it is enough to know, for each state, *how many* words lead there.

<figure>
<img src="../figures/fig29-2.svg" width="680" alt="A DFA with three states for words without 11, and a table with the number of words that lead to each state, for 0 to 5 letters.">
<figcaption><b>Figure 29.2</b> Counting with a table. Each number is the sum of the numbers at the beginnings of the arrows. The answers 1, 2, 3, 5, 8, 13 for 0 to 5 letters are Fibonacci numbers: each one is the sum of the two before it.</figcaption>
</figure>

<div class="thm" id="thm-29-3" data-status="proved" data-uses="4.1">

**Theorem 29.3 (counting words of a DFA).** Let *D* be a DFA with *s* states and *k* letters. The number of words with exactly *n* letters that *D* accepts can be calculated with at most *n* × *s* × *k* + *s* additions of numbers with at most *n* × *k* + 1 binary digits.

</div>
<div class="proof">

1. Let $`c_i(q)`$ be the number of words with *i* letters that lead from the start state to *q*. For *i* = 0, this is 1 for the start state, and 0 for all others.
2. A word with *i* + 1 letters is a word with *i* letters and one more letter *a*. In a DFA, each word leads to exactly one state. So $`c_{i+1}(q)`$ is the sum of all $`c_i(q')`$, over all pairs (*q*′, *a*) with δ(*q*′, *a*) = *q*. There are *s* × *k* pairs, so each step needs at most *s* × *k* additions.
3. The answer is the sum of $`c_n(q)`$ over all accepting states.
4. All numbers are at most $`k^n \le 2^{kn}`$.

</div>

This is the basis for many real tasks: the number of passwords that fit to a rule, or the number of paths in a graph without cycles. In step 2, it was important that a word leads to *one* state. With an NFA without ε-arrows, the same table counts *runs*, and one word can have many runs. So it counts too much.

What else is easy? The number of spanning trees of a graph can be calculated with a determinant (Gustav Kirchhoff, 1847). But such problems are rare.

### Check yourself

1. Use Figure 29.2: how many words with 7 letters do not contain 11?
2. A password has exactly 8 characters out of 62 letters and digits, with at least one digit. Describe a DFA with two states that counts them. What is the number?

<details><summary>Answers</summary>

1. 13 + 21 = 34.
2. State 0: no digit yet. State 1: at least one digit. From state 0, 52 letters stay, 10 digits go to state 1. From state 1, all 62 stay. The number is 62⁸ − 52⁸ = 164,880,377,053,440.

</details>

## 29.3 Hard counting

For NP, we had a hardest problem. For #P, we need a word for "with the values of *f*, one can calculate everything in #P".

<div class="thm" id="thm-29-4" data-status="definition" data-uses="14.9 26.5 29.1">

**Definition 29.4 (#P-complete).** A machine **with help from a function** *f* may write a word *v* on its question tape and gets the number *f*(*v*) in one step. A function *f* in #P is **#P-complete** if each function in #P can be calculated in polynomial time with help from *f*.

An **exact translation** from *g* to *f* is a function *t* that can be calculated in polynomial time such that *g*(*w*) = *f*(*t*(*w*)) for each word *w*.

</div>

If there is an exact translation from *g* to *f*, then *g* can be calculated with one question to *f*. Exact translations are stronger than the fast translations of Chapter 20. Those had to keep only "zero or not zero".

<div class="thm" id="thm-29-5" data-status="proved" data-uses="20.9 20.10 29.4">

**Theorem 29.5 (counting solutions is hardest; Valiant).** For each function in #P, there is an exact translation to #SAT, and also one to #SAT for formulas with at most three literals in each clause. So #SAT is #P-complete.

</div>
<div class="proof">

1. Take the formula from the proof of Theorem 20.9, for the check *R* and the polynomial *p*. We claim: it has exactly one solution for each certificate.
2. By step 10 of that proof, each certificate *u* gives a solution: the picture of the run on *w*#*u*. Different certificates give different pictures, because row 0 contains the certificate.
3. By steps 11 and 12, each solution is the picture of a run on some *w*#*u* with a certificate *u*. And if row 0 is given, all other rows are determined. The formula has no variables except those of the picture. So there is only one solution for each *u*.
4. *Three literals.* The new variables in Theorem 20.10 can have several possible values, so that translation is not exact. We use another one. Take a clause ($`l_1`$ ∨ ... ∨ $`l_k`$) with *k* ≥ 4. Let the new variable $`z_i`$ mean "$`l_1, \ldots, l_i`$ are all false", for *i* = 1, ..., *k* − 1. We say this *completely*:
    - $`z_1`$ is true if and only if $`l_1`$ is false: ($`z_1`$ ∨ $`l_1`$) ∧ (¬$`z_1`$ ∨ ¬$`l_1`$);
    - for *i* ≥ 2, $`z_i`$ is true if and only if $`z_{i-1}`$ is true and $`l_i`$ is false: ($`z_i`$ ∨ ¬$`z_{i-1}`$ ∨ $`l_i`$) ∧ (¬$`z_i`$ ∨ $`z_{i-1}`$) ∧ (¬$`z_i`$ ∨ ¬$`l_i`$);
    - and the old clause is true if and only if $`z_{k-1}`$ is false or $`l_k`$ is true: (¬$`z_{k-1}`$ ∨ $`l_k`$).
5. For each choice of the old variables, there is exactly one choice of the new ones that makes the first two lines true. So the number of solutions stays the same.

</div>

Now comes the surprise. A formula in **DNF** is an *or* of *ands*, for example (*x* ∧ ¬*y*) ∨ (*y* ∧ *z*). To decide whether it has a solution is trivial: look for one term that does not contain both *x* and ¬*x*. And to decide whether an NFA accepts some word with *n* letters is easy, too.

<div class="thm" id="thm-29-6" data-status="proved" data-uses="5.1 29.4 29.5">

**Theorem 29.6 (easy to decide, hard to count).** These functions are #P-complete:

(a) #DNF: the number of choices that make a formula in DNF true.

(b) #NFA: given an NFA over {0, 1} and a number *n*, written with *n* strokes: the number of words with *n* letters that it accepts.

</div>
<div class="proof">

1. *Both are in #P.* For (a), a choice is easy to check. For (b), the certificate is the word, and one can check in polynomial time whether an NFA accepts it, by following the set of possible states.
2. *(a) is hard.* Let *F* be a formula with *n* variables and clauses. Its negation is a formula in DNF: ¬(*a* ∨ *b* ∨ *c*) is (¬*a* ∧ ¬*b* ∧ ¬*c*), and the *and* of the clauses becomes an *or*. Each choice makes exactly one of the two true. So #SAT(*F*) = $`2^n`$ − #DNF(¬*F*). One question and one subtraction are enough.
3. *(b) is hard.* We build an NFA that accepts exactly the words with *n* letters that are *wrong* choices for *F*. It guesses at the beginning which clause is false. Then it reads the word, and checks that each literal of this clause is false. (Letter number *i* is the value of variable *i*.) For *m* clauses, *m* × *n* + 1 states are enough. A word is accepted if at least one clause is false. So #SAT(*F*) = $`2^n`$ − #NFA.
4. By Theorem 29.5, each function in #P can be calculated with one question to #SAT, and therefore with one question to #DNF or #NFA.

</div>

<figure>
<img src="../figures/fig29-3.svg" width="680" alt="An NFA with a start state and two branches with three states each. The upper one accepts 000 and 001, the lower one 100 and 110.">
<figcaption><b>Figure 29.3</b> The NFA for the formula of Figure 29.1. The upper branch checks that the first clause is false, the lower one the second clause. It accepts 000, 001, 100, and 110.</figcaption>
</figure>

So if somebody could count DNF solutions quickly, then P = NP. Note where the "hardness" went: the translation uses *subtraction*. A yes/no translation cannot do this.

Compare this with Theorem 29.3. For a DFA, counting is easy, and for an NFA, it is as hard as anything in #P. In between is the subset construction, which can make the automaton exponentially larger (Chapter 5).

More famous examples need longer proofs:

<div class="thm" id="thm-29-7" data-status="cited" data-uses="29.4">

**Theorem 29.7 (Valiant, 1979 [1], [2]).** These functions are #P-complete:

(a) the number of ways to form *n* pairs out of *n* people and *n* tasks, if a list says who can do which task (*perfect matchings*);

(b) the number of solutions of a formula with at most two literals in each clause.

</div>

For both, one can *decide* quickly whether there is a solution. The number in (a) is also called the **permanent** of a table with zeros and ones.

<figure>
<img src="../figures/fig29-4.svg" width="680" alt="A table with three rows, its six products, and the two sums: the permanent is 3, the determinant is 1.">
<figcaption><b>Figure 29.4</b> The permanent and the determinant are sums over the same products. Only the signs are different. The determinant can be calculated in polynomial time with elimination. For the permanent, no such method is known.</figcaption>
</figure>

| | count: easy | count: #P-complete |
|---|---|---|
| **decide: easy** | words of a DFA, spanning trees, paths from *s* to *t* in a graph *that has no cycles* | DNF, words of an NFA, perfect matchings, two literals per clause |
| **decide: NP-complete** | (then P = NP) | 3-SAT, 3-COLORING, HAMILTON PATH, ... |

### Check yourself

1. The formula (*x* ∨ *y*) ∧ (¬*x* ∨ *z*) has 4 solutions. How many solutions does its negation in DNF have? Write it down.
2. Why does Theorem 29.6 (a) not show that DNF-SAT is NP-complete?

<details><summary>Answers</summary>

1. 8 − 4 = 4. It is (¬*x* ∧ ¬*y*) ∨ (*x* ∧ ¬*z*).
2. The method calculates $`2^n`$ − (answer) and then asks whether this is 0. A fast translation (Definition 20.4) may only give a new input for the yes/no question "is there a solution?". Here we would need "is *every* choice a solution?".

</details>

## 29.4 More than half: the class PP

Can one see the power of counting with yes/no questions? Yes. Ask only on which side of one border the number lies: "Do *more than half* of all words *u* pass the check?"

<div class="thm" id="thm-29-8" data-status="definition" data-uses="19.7 28.1">

**Definition 29.8 (PP).** A language *L* is in **PP** if there are a language *R* in P and a polynomial *p*, whose coefficients are whole numbers ≥ 0, such that for each word *w*: *w* ∈ *L* if and only if more than half of the words *u* over {0, 1} with exactly *p*(|*w*|) letters fulfill *w*#*u* ∈ *R*.

</div>

This looks like BPP: a program with coins that says yes with a probability of more than 1/2. But there is a big difference. For BPP, the probability must be at least 2/3 or at most 1/3. So one can see the difference with a few runs. For PP, it can be 1/2 + $`2^{-n}`$ against 1/2. To see this difference, one would need about $`4^n`$ runs. So PP is not a class of useful methods. It is counting in the clothes of a yes/no question.

<figure>
<img src="../figures/fig29-5.svg" width="680" alt="Four lines from 0 to 1. NP: no at 0, yes above 0. RP: no at 0, yes from one half. BPP: no up to one third, yes from two thirds. PP: no up to one half, yes above.">
<figcaption><b>Figure 29.5</b> Four classes and one line: which part of all words <i>u</i> passes the check? For PP, there is no gap.</figcaption>
</figure>

<div class="thm" id="thm-29-9" data-status="proved" data-uses="20.1 26.5 28.1 29.1 29.2 29.4 29.5 29.8">

**Theorem 29.9 (the place of PP).** (a) NP ⊆ PP and BPP ⊆ PP, and PP ⊆ PSPACE.

(b) A language can be decided in polynomial time with help from some language in PP if and only if it can be decided in polynomial time with help from some function in #P.

</div>
<div class="proof">

1. *One length.* In Definition 29.1, certificates have at most *p* letters. We can make them all equally long: write *u*, then a 1, and then as many 0s as necessary for *p* + 1 letters. From this, one gets *u* back in only one way. So the number stays the same.
2. *(a), NP.* Let *w* have *s* certificates, all with exactly *p* letters. Use words *bu* with one more bit *b*. If *b* = 1, accept always. If *b* = 0, accept if *u* is a certificate. So $`2^p + s`$ of the $`2 \times 2^p`$ words are accepted. This is more than half if and only if *s* ≥ 1.
3. *(a), BPP.* For a word in the language, at least 2/3 of the words *u* are accepted, and otherwise at most 1/3. So "more than half" is the right answer.
4. *(a), PSPACE.* Count, as in Theorem 29.2 (a), and compare.
5. *(b), from PP to #P.* The number of words *u* that pass the check is a function in #P, if the check refuses all words with a length other than *p*. Whoever knows it can compare it with half of $`2^p`$.
6. *(b), from #P to PP.* Let *f* be in #P with certificates of exactly *p* letters, and let *M* = $`2^p`$. Look at this language: all pairs (*w*, *K*) with 1 ≤ *K* ≤ *M* and *f*(*w*) ≥ *K*. It is in PP: use words *bu*. If *b* = 0, accept if *u* is a certificate. If *b* = 1, read *u* as a number from 0 to *M* − 1, and accept if it is at least *K* − 1. Then *f*(*w*) + *M* − *K* + 1 of the 2*M* words are accepted. This is more than *M* if and only if *f*(*w*) ≥ *K*.
7. With this help, find *f*(*w*) by binary search: first *K* = *M*/2, and so on. About *p* + 1 questions are enough. If the answer is no even for *K* = 1, then *f*(*w*) = 0.
8. *A detail.* In Definition 29.8, the number of letters of *bu* must depend only on the length of the input, which is now (*w*, *K*). So we use a polynomial that is large enough, and the check ignores all letters after the first *p* + 1. This does not change the fraction of accepted words.

</div>

How strong is counting? The answer came in 1989, and it surprised everybody.

<div class="thm" id="thm-29-10" data-status="cited" data-uses="26.1 26.5 29.4">

**Theorem 29.10 (Toda, 1991 [3]).** Each language in the polynomial hierarchy can be decided in polynomial time with help from #SAT. One question is enough.

</div>

Think about what this says. The levels of the hierarchy have the form "there is ... such that for all ... there is ...". It does not look like counting at all. But one single exact number contains the answer. The proof turns quantifiers into random equations, like the ones in Section 29.6, and then hides the result in the last digits of a number of solutions. ("Contains" does not mean "is larger". Nobody has proved that P with help from #SAT is really more than the hierarchy.)

<figure>
<img src="../figures/fig29-6.svg" width="680" alt="Map: P is inside NP and BPP, these are inside the polynomial hierarchy, this is inside P with help from sharp SAT, and this inside PSPACE. PP is inside P with sharp SAT.">
<figcaption><b>Figure 29.6</b> Where counting stands. An arrow means "is contained in". PP also contains NP and BPP. But whether PH contains PP is not known. If it did, the hierarchy would collapse, by Theorems 29.9 (b) and 29.10. The approximate number needs only the lower part (Theorem 29.13).</figcaption>
</figure>

### Check yourself

1. In step 6, take *M* = 8, *f*(*w*) = 3, and *K* = 3. How many of the 16 words are accepted? And for *K* = 4?
2. A program for a language in PP says "yes" with the probability 0.5 + $`2^{-40}`$ for words in the language. Why not simply run it many times?

<details><summary>Answers</summary>

1. *K* = 3: 3 + 8 − 3 + 1 = 9 > 8, yes. *K* = 4: 3 + 8 − 4 + 1 = 8, not more than half, no.
2. To see a difference of *ε*, one needs about 1/*ε*² runs (Theorem 27.5). Here, this is $`2^{80}`$.

</details>

## 29.5 Estimating with samples

In practice, one often needs the number only up to 5 percent. Can one toss coins?

**The simple way.** Choose random values for all variables, test the formula, and repeat. If a fraction *q* of the samples is good, the estimate is *q* × $`2^n`$. This works well if *q* is large. But if a DNF has 60 variables, and one term with 20 literals, then only about one of 1,000,000 choices is a solution. If one sees 0 or 2 good samples, one knows almost nothing.

**The better way.** Richard Karp and Michael Luby found it in 1983 [4]. Do not sample from *all* choices. Sample from a smaller set that contains all solutions, and in which they are not rare.

Let the terms be $`T_1, \ldots, T_m`$, and let $`S_i`$ be the set of the solutions of $`T_i`$. We know its size exactly: if $`T_i`$ has *k* different variables, there are $`2^{n-k}`$ solutions. Let *U* be the sum of all these sizes. The number *s* that we want is the size of the *union* of the sets. A solution that is in three of the sets is counted three times in *U*. So *U* can be too large, but at most *m* times too large.

<figure>
<img src="../figures/fig29-7.svg" width="680" alt="Three terms over four variables and the eight solutions as columns. There are twelve marks. The first mark in each column is colored.">
<figcaption><b>Figure 29.7</b> Three terms and their solutions. A column is one choice, a row is one term. Only the first mark in each column is colored. So the number of colored marks is the number of solutions.</figcaption>
</figure>

<div class="thm" id="thm-29-11" data-status="proved" data-uses="27.5">

**Theorem 29.11 (Karp and Luby).** Let a DNF have *m* ≥ 1 terms, each without contradiction, and *s* solutions. Let 0 < *ε* and 0 < *δ* < 1. There is a program with coins, which may also choose a uniform random number from 1 to a given number, that needs at most *m*² × ln(2/*δ*) / (2*ε*²) + 1 samples, each in polynomial time, and gives a number between (1 − *ε*)*s* and (1 + *ε*)*s* with a probability of at least 1 − *δ*.

</div>
<div class="proof">

1. *One sample.* Choose a term $`T_i`$ with the probability |$`S_i`$| / *U*. Then choose a random solution *x* of $`T_i`$: set the variables of the term as it wants, and toss a coin for each other variable. So each pair (*i*, *x*) with *x* ∈ $`S_i`$ has the same probability, 1/*U*.
2. Call the pair *good* if no term before $`T_i`$ is true for *x*. For each solution *x* of the DNF, there is exactly one good pair, the one with the first true term. So there are exactly *s* good pairs, and a sample is good with probability *q* = *s*/*U*.
3. *The estimate* is *U* times the fraction of good samples.
4. *How exact is it?* Each solution is in at most *m* sets. So *U* ≤ *m* × *s*, and *q* ≥ 1/*m*. This is the whole point: *q* is not tiny.
5. We need an error of at most *εq* for the fraction. By Theorem 27.5, *k* samples have a larger error with a probability of at most $`2e^{-2k(\varepsilon q)^2} \le 2e^{-2k\varepsilon^2/m^2}`$. For *k* ≥ *m*² ln(2/*δ*) / (2*ε*²), this is at most *δ*.

</div>

*Uniform numbers from fair coins.* The coins of Chapter 28 give only probabilities with a power of 2 below the line. To choose a number from 1 to 6, toss three coins, read them as a number from 1 to 8, and try again if it is 7 or 8. This is exactly uniform, and it needs fewer than two tries on average. If the program must stop after a fixed time, it gives up after *j* tries. One number then fails with a probability of less than $`2^{-j}`$, so a small *j* is enough to make the total error as small as we like.

*Is* *m*² *the real price?* No. It comes from the simple bound of Theorem 27.5. For *ε* < 1, a constant times *m*/*ε*² samples (times ln(2/*δ*)) are enough. The reason: the variance of the fraction of good samples is at most *q*/*k*. So by Chebyshev's bound, with *k* ≥ 4*m*/*ε*² samples, the estimate is bad with a probability of at most 1/4. Repeat this an odd number of times, about a constant times ln(2/*δ*), and take the *middle* one of the estimates. It is bad only if more than half of them are bad, and Theorem 27.5 makes this as rare as we like.

A measurement with 60 variables and 100,000 samples for each line:

```text
60 variables, 100,000 samples
literals  terms   solutions   hits by plain sampling   its estimate   Karp-Luby
       5     12   3.653e+17                    31563      3.639e+17   3.659e+17
      10      6   6.739e+15                      612      7.056e+15   6.739e+15
      15      4   1.407e+14                       11      1.268e+14   1.407e+14
      20      3   3.299e+12                        0      0.000e+00   3.299e+12

```

In the last line, the simple way finds nothing at all. The method of Karp and Luby is right up to less than one percent.

So for DNF, there is a large gap between exact and approximate: the exact number is #P-complete, and the approximate number is easy. The same is true for two other problems of Section 29.3, with much longer proofs: for perfect matchings between *n* people and *n* tasks (Mark Jerrum, Alistair Sinclair, and Eric Vigoda, 2004 [5]), and for the words of an NFA (Marcelo Arenas and others, 2021 [6]).

### Check yourself

1. Why must one compare with the *first* true term? What happens if every sample counts as good?
2. Can one do the same for formulas with clauses (CNF)?

<details><summary>Answers</summary>

1. Then the estimate is always *U*, which counts solutions several times.
2. No. The method needs a set that is easy to sample and not much larger than the set of solutions. For CNF, even one solution is hard to find. If a program could estimate #SAT up to a factor of 2, it would tell 0 from "at least 1". So it would solve SAT.

</details>

## 29.6 Estimating with random equations

For SAT, no estimate is easy, as we just saw. But suppose that you have a good SAT solver. How much more do you need for counting? The answer is: only coins.

Here is a picture. You want to know how many people are in a dark hall, and you can only ask "is anybody here?". Say: "Everybody, toss a coin. If it is tails, leave." After each round, about half of the people are left. If the hall is empty after 9 rounds, there were probably about 2⁹ = 512 people.

The solutions of a formula cannot toss coins. But we can do it for them: choose some variables at random, and keep only those solutions in which their sum is even (or odd, also chosen at random). This is one more condition that a SAT solver can understand. It removes about half of the solutions.

<div class="thm" id="thm-29-12" data-status="proved" data-uses="27.2 27.3 27.4 27.11">

**Theorem 29.12 (random equations).** Let *S* be a set of *s* ≥ 1 words over {0, 1} with *n* letters, and *m* ≥ 0. Choose *m* random equations: for each one, choose *r* from {0, 1}$`^n`$ and *b* from {0, 1} uniformly, and keep a word *x* if the sum of all $`r_ix_i`$ and *b* is even. Let *N* be the number of words in *S* that fulfill all *m* equations, and let *μ* = *s*/$`2^m`$. Then:

(a) P(*N* ≥ 1) ≤ *μ*.

(b) P(*N* = 0) ≤ 1/*μ*.

(c) If 1/4 ≤ *μ* ≤ 1/2, then P(*N* = 1) ≥ 3/16.

</div>
<div class="proof">

1. One equation says that (*x*, 1) · (*r*, *b*) = 0 over the field with two elements. The vectors (*x*, 1) are never 0. By Theorem 27.11 (b), the values (*x*, 1) · (*r*, *b*) for all *x* are uniform and pairwise independent. So each *x* fulfills an equation with probability 1/2, and two different words *x*, *y* fulfill it together with probability 1/4.
2. The *m* equations are independent. So one word fulfills all of them with probability $`2^{-m}`$, and two different words together with $`2^{-2m}`$.
3. The expected value of *N* is *s* × $`2^{-m}`$ = *μ*. So (a) is Markov's bound (Theorem 27.3 (a)).
4. *(b)* *N* is a sum of pairwise independent variables with the values 0 and 1. As in Theorem 27.4, its variance is the sum of the single variances, which are at most $`2^{-m}`$. So the variance is at most *μ*. If *N* = 0, then *N* differs from *μ* by *μ*. By Chebyshev's bound (Theorem 27.3 (b)), the probability is at most *μ*/*μ*² = 1/*μ*.
5. *(c)* *N* = 1 if some *x* fulfills all equations and no other word does. For one *x*, the probability of this is at least $`2^{-m}`$ − (*s* − 1) × $`2^{-2m}`$. These events exclude each other for different *x*. So the sum over all *x* is at least *μ* − *μ*². Between 1/4 and 1/2, this is at least 1/4 − 1/16 = 3/16.

</div>

<figure>
<img src="../figures/fig29-8.svg" width="680" alt="Bars: the rate of the answer yes for 0 to 14 random equations, with the two bounds of the theorem.">
<figcaption><b>Figure 29.8</b> A measurement: a set with 300 words, and 400 tries for each number of equations. The answer changes from "always yes" to "almost always no" near <i>m</i> = 8, because 2⁸ = 256. The black lines are the bounds for the true probabilities. A measurement can lie a little outside of them, as for <i>m</i> = 11.</figcaption>
</figure>

<div class="thm" id="thm-29-13" data-status="proved" data-uses="20.9 27.5 28.1 29.5 29.12">

**Theorem 29.13 (approximate counting; Stockmeyer).** Let *f* be a function in #P, and *ε* > 0. There is a program with coins and with help from SAT that runs in polynomial time and gives for each word *w* a number *g* such that with a probability of at least 3/4:

*f*(*w*) / (1 + *ε*) ≤ *g* ≤ (1 + *ε*) × *f*(*w*).

(Larry Stockmeyer, 1985 [7].)

</div>
<div class="proof">

*Idea.* Add more and more equations, and look for the point at which the answer changes from yes to no. This gives the number up to a factor of 8. Then use a trick with powers.

1. By Theorem 29.5, we may take a formula *F* with *n* variables, and count its *s* solutions. "Is there a solution of *F* that fulfills these equations?" is a question in NP. So one question to SAT answers it (Theorem 20.9).
2. For each *m* from 0 to *n* + 2, ask *t* times with new random equations, and note whether more than half of the answers are yes. Let *t* be odd and at least 8 ln(4(*n* + 3)).
3. *Which results are bad?* If *μ* = *s*/$`2^m`$ ≤ 1/4, each answer is yes with a probability of at most 1/4, by Theorem 29.12 (a). If *μ* ≥ 4, each answer is no with a probability of at most 1/4, by (b). In both cases, by Theorem 27.5, more than half of the answers are wrong with a probability of at most $`e^{-2t/16} = e^{-t/8} \le 1/(4(n+3))`$. There are *n* + 3 values of *m*. So by the union bound, with a probability of at least 3/4, *none* of these cases goes wrong. (Between 1/4 and 4, both answers are fine.)
4. If *s* = 0, all answers are no. Then give 0, which is right. If *s* ≥ 1, then for *m* = 0 the answer is always yes. For *m* = *n* + 2, we have *μ* ≤ 1/4, so the majority says no.
5. Let *m* be the largest number with a majority of yes. It is not "*μ* ≤ 1/4", so $`2^m`$ < 4*s*. For *m* + 1, the majority says no, so it is not "*s*/$`2^{m+1}`$ ≥ 4", so $`2^m`$ > *s*/8. So $`g_0 = 2^m`$ is right up to a factor of 8.
6. *The trick.* Write *k* copies of *F*, each with its own variables, and connect them with ∧. The new formula has $`s^k`$ solutions. Use steps 2 to 5 for it. We get $`g_0`$ with $`s^k/8 \lt g_0 \lt 4s^k`$. Take the *k*-th root: it lies between $`s/8^{1/k}`$ and $`4^{1/k} s`$. For *k* > 3 / log₂(1 + *ε*), we have $`8^{1/k}`$ < 1 + *ε*, and there is still some room for rounding the root.

</div>

So approximate counting is not much harder than NP. The hierarchy contains only questions with the answers yes and no. So ask, for a *t* ≥ 1: "Is the number at least 2*t*, or at most *t*?", with the promise that one of the two is true. With *ε* = 1/4, the program answers this: *g* is at least 1.5*t* in the first case, and at most 1.25*t* in the second. In this form, the problem lies in the third level. For the proof of Theorem 28.9 replaces the coins by ∃∀, also if the program has help from SAT. And the rest, a fast calculation with help from SAT, is in $`\Sigma_2^P`$ (Theorem 26.6). If we exchange yes and no, it is still such a calculation, so it is in $`\Pi_2^P`$, too, and can be written with ∀∃. Together, this is ∃∀∃. Exact counting is at least as hard as the *whole* hierarchy, by Toda's theorem. So the exact number seems to be much harder than the number up to a few percent. And how does PP fit to this, which has the full power of counting with one border? If the number is near the border, "up to a few percent" does not say on which side it is. The approximation answers PP questions only when the number is far away from the border.

You now know two methods for approximate counting:

| | samples (Theorem 29.11) | random equations (Theorem 29.13) |
|---|---|---|
| input | only DNF | every formula, every function in #P |
| help | none | a SAT solver |
| price for a small *ε* | grows like 1/*ε*² | about 3/log₂(1 + *ε*) copies of the formula |
| what can go wrong | for other formulas, good samples can be too rare to be seen | the questions to the solver can be hard |

Part (c) of Theorem 29.12 has a famous consequence. Is SAT perhaps hard only because there are many solutions, which confuse the search? No:

<div class="thm" id="thm-29-14" data-status="proved" data-uses="20.8 28.1 29.12">

**Theorem 29.14 (one solution is not easier; Valiant and Vazirani, 1986 [8]).** There is a program with coins that turns each formula *F* with *n* ≥ 1 variables in polynomial time into a formula *G* such that:

- if *F* has no solution, *G* has none;
- if *F* has a solution, then *G* has *exactly one* solution, with a probability of at least 3 / (16(*n* + 1)).

</div>
<div class="proof">

1. Choose *m* uniformly from 1 to *n* + 1. Add *m* random equations to *F*.
2. Suppose that the choice of *m* is exactly uniform. If *F* has *s* ≥ 1 solutions, exactly one *m* in this range has 1/4 < *s*/$`2^m`$ ≤ 1/2. (For *s* = 1, it is *m* = 1. For *s* = $`2^n`$, it is *m* = *n* + 1.) With probability 1/(*n* + 1), we choose this one. Then by Theorem 29.12 (c), exactly one solution is left with a probability of at least 3/16.
3. *Equations as clauses.* Write the equation "$`x_1 + x_2 + \ldots + x_j`$ + *b* is even" with new variables for the partial sums modulo 2: $`z_1 = x_1`$, $`z_2 = z_1 + x_2`$, and so on. At the end, demand $`z_j = b`$. Each of these equations has at most three variables, so at most four clauses say it. The values of the new variables are determined by the old ones. So the number of solutions stays the same. (If no variable is chosen, there are no sums. For *b* = 0, the equation is true, so add nothing. For *b* = 1, it is false, so add the clauses $`x_1`$ and ¬$`x_1`$.)
4. *Fair coins.* In general, coins cannot choose exactly uniformly from *n* + 1 numbers in a fixed number of tosses. So toss 2*n* + 3 coins, read them as a number, take the remainder modulo *n* + 1, and add 1. Each *m* now has a probability of at least 1/(*n* + 1) − $`2^{-(2n+3)}`$. This small loss does no harm, because step 5 of Theorem 29.12 has some room: its sum is really *μ* − *μ*² + *μ*$`2^{-m}`$, and here *μ*$`2^{-m}`$ ≥ $`2^{-(n+3)}`$. So the total probability is at least 3/(16(*n* + 1)) + $`2^{-(n+3)}`$/(*n* + 1) − $`2^{-(2n+3)}`$. The last two parts together are not negative, because *n* + 1 ≤ $`2^n`$.

</div>

If we repeat this about 6(*n* + 1) times, then with a probability of more than 2/3, some *G* has exactly one solution. So a quick method that works only for formulas with *at most one* solution (and may say anything for the others) would give a quick method with coins for all of NP. A wrong "yes" is impossible: if *F* has no solution, then *G* has none, and there the method is right.

### Check yourself

1. In the measurement of Figure 29.8, the majority changes between *m* = 8 and *m* = 9. Which estimate does the method of the proof give? Is it in the promised range for *s* = 300?
2. Why does step 5 need the pairwise independence, and not only step 3 of Theorem 29.12?

<details><summary>Answers</summary>

1. 68 percent yes for *m* = 8, and 45 percent for *m* = 9. So *g* = 2⁸ = 256. The range is from 37.5 to 1200.
2. The expected value alone only says that *N* is *μ* on average. It could be 0 almost always, and very large sometimes. (For example, if all words left the hall together.) Pairwise independence keeps the variance small, and this excludes such cases.

</details>

## From idea to use

**Probabilities are counting.** What is the probability of a fire, if the alarm and the smoke detector report something? A **Bayesian network** describes such dependencies. To calculate an exact probability in it is as hard as #SAT, and even a rough approximation is hard in general (Dan Roth, 1996 [9]). One practical way goes in the other direction: translate the network into a formula with weights, and use a counting program.

**Counting programs.** Programs for #SAT ("model counters") combine the search of Chapter 22 with two ideas: split the formula into independent groups, as in the lab, and store the results for parts that appear again. Since 2020, there is a competition for them [10]. Other counters use Section 29.6 almost literally: they add random equations, and ask a SAT solver. The best known one, ApproxMC, began with a paper from 2013 [11]. In 2024, a group published a version whose results come with a certificate, and the proof that the method is right was checked with the proof assistant Isabelle [12].

**Access rules in a cloud.** Amazon Web Services checks whether the access rules of a customer are "public". One condition is: do the rules allow access from *more than a given number* of internet addresses? This is a counting question. In 2024, the team described how it translates this question so that ordinary solvers can answer it. By its own report, this took less than 3 seconds for 99.999 percent of the rules that were tested [13].

**Reliability.** Each cable in a network fails with probability 1/2. What is the probability that two computers can still reach each other? Valiant showed in 1979 that this is #P-complete, too [2]. In practice, one uses samples, as in Section 29.5, or the exact number for small networks.

**News from 2026.** The methods for 3-SAT that were announced in October 2026 (Chapter 24) are said to do more than decide. According to a preprint of the same month, they also *count* the solutions, for large *n* in fewer than $`c^n`$ steps for each *c* > 1, but by its estimates, they win only for inputs of astronomical size [14]. There are also announcements about approximate counting of perfect matchings in all graphs. We write this in December 2026, and for both, we know of no review by a journal yet. No proof in this chapter uses them.

**What has no direct use.** Nobody runs Toda's theorem. But it tells you what to expect. If your task needs an exact number of solutions, look for special structure or for an approximation, before you look for a general method.

## Summary

- The class #P contains the functions that count certificates. #SAT is #P-complete, because the picture of a run is unique.
- Counting can be hard where deciding is easy: DNF, words of an NFA, perfect matchings.
- For a DFA, a table counts the words, because each word leads to only one state.
- PP asks "more than half?". It has the same power as #P. By Toda's theorem, exact counting contains the whole polynomial hierarchy.
- Karp and Luby estimate the solutions of a DNF: sample from a set in which solutions are not rare.
- Random equations halve a set again and again. With a SAT solver, this estimates every function in #P.

*To read more.* The book of Arora and Barak has a chapter about counting, with the proofs for the permanent and for Toda's theorem. We leave out: the proofs of Theorems 29.7 and 29.10, sampling with random walks, and the connection between counting and random solutions.

## Lab 29: Count, count, estimate

**Goal.** Count exactly where possible, see why it becomes hard, and estimate the rest. **Time:** about 4 hours. You can stop after each part. **Files:** [lab-29.zip](https://leorium.com/toc/downloads/lab-29.zip). Unpack it, and open a terminal in its folder.

```bash
sh run.sh
```

**Part 1. Predictions (10 minutes).** Fill in `predict.h`.

**Part 2. Words of a DFA (20 minutes).** Write `words`.

**Part 3. Exact counting (80 minutes).** Write `solutions`. *Hint:* begin with a simple search. Then find the variables that are connected with the first one, count their part alone, and multiply. Do not forget variables that appear in no clause.

**Part 4. An NFA for wrong choices (40 minutes).** Write `wrong_choices`.

**Part 5. Karp and Luby (45 minutes).** Write `dnf_solutions`.

**Part 6. Random equations (45 minutes).** Write `guess`. The function `help` is your SAT solver.

**Questions to answer afterward.** (a) Test your `solutions` with one group of 60 variables, for example the clauses ($`x_i`$ ∨ $`x_{i+1}`$) for *i* = 1 to 59. Which variable should the search choose first? (b) How could `dnf_solutions` choose the number of samples by itself? (c) `guess` is right only up to a factor of 8. Use it to get an estimate up to 20 percent. How many variables does the formula have then?

<details><summary>Solution and answers (open after trying)</summary>

```c
num words(const Dfa *d, int n) {
    num now[MAX_STATES] = { 1 };                        /* now[q]: how many words with i letters lead to q */
    for (int i = 0; i < n; i++) {
        num after[MAX_STATES] = { 0 };
        for (int q = 0; q < d->states; q++) for (int c = 0; c < d->letters; c++) after[d->next[q][c]] += now[q];
        memcpy(now, after, sizeof now);
    }
    num sum = 0; for (int q = 0; q < d->states; q++) if (d->yes[q]) sum += now[q];
    return sum;
}
```

```c
/* value[x]: 0 open, 1 true, -1 false. free_vars: the set of the open variables that this call has to count. */
static num search(const Formula *f, int *value, num free_vars) {
    int first = 0;
    for (int c = 0; c < f->clauses; c++) {              /* a clause with no true and no open literal: no solution */
        int done = 0, open = 0;
        for (const int *l = f->clause[c]; *l; l++) { const int v = value[abs(*l)] * (*l > 0 ? 1 : -1); if (v > 0) done = 1; if (v == 0) open = abs(*l); }
        if (!done && !open) return 0;
        if (!done && !first && (free_vars >> (open - 1) & 1)) first = open;
    }
    if (!first) return (num)1 << __builtin_popcountll(free_vars);       /* every clause is true already */
    num group = (num)1 << (first - 1);                  /* all variables that are connected with the first one */
    for (int again = 1; again; ) {
        again = 0;
        for (int c = 0; c < f->clauses; c++) {
            int done = 0; num in = 0;
            for (const int *l = f->clause[c]; *l; l++) { const int v = value[abs(*l)] * (*l > 0 ? 1 : -1); if (v > 0) done = 1; if (v == 0) in |= (num)1 << (abs(*l) - 1); }
            if (!done && (in & group) && (in & ~group)) { group |= in; again = 1; }
        }
    }
    num here = 0;
    for (int v = -1; v <= 1; v += 2) { value[first] = v; here += search(f, value, group & ~((num)1 << (first - 1))); }
    value[first] = 0;
    if (here == 0 || group == free_vars) return here;
    return here * search(f, value, free_vars & ~group); /* the groups are independent: multiply */
}
num solutions(const Formula *f) {
    int value[MAX_VARS + 1] = { 0 };
    return search(f, value, f->vars == 64 ? ~0ULL : ((num)1 << f->vars) - 1);
}
```

```c
/* First guess a clause that is false. Then walk through the word and check that each of its literals is false.
   State 1 + c * n + i: clause c, and i letters are read, i = 1 ... n. */
void wrong_choices(const Formula *f, Nfa *a) {
    const int n = f->vars; memset(a, 0, sizeof *a); a->states = 1 + f->clauses * n;
    if (n == 0) { a->yes[0] = f->clauses > 0; return; }
    for (int c = 0; c < f->clauses; c++) {
        for (int i = 0; i < n; i++) for (int bit = 0; bit < 2; bit++) {
            int all_false = 1; for (const int *l = f->clause[c]; *l; l++) if (abs(*l) == i + 1 && bit == (*l > 0)) all_false = 0;
            if (all_false) a->next[i == 0 ? 0 : 1 + c * n + i - 1][bit] |= (Set)1 << (1 + c * n + i);
        }
        a->yes[1 + c * n + n - 1] = 1;
    }
}
```

```c
double dnf_solutions(const Dnf *d, int samples) {
    double part[MAX_CLAUSES], all = 0;                  /* part[i]: the number of solutions of terms 0 ... i, counted once for each term */
    for (int i = 0; i < d->clauses; i++) { int len = 0; while (d->clause[i][len]) len++; all += (double)((num)1 << (d->vars - len)); part[i] = all; }
    int good = 0;
    for (int s = 0; s < samples; s++) {
        const double u = unit() * all; int i = 0; while (i < d->clauses - 1 && u >= part[i]) i++;           /* a term, by its size */
        num x = coins(d->vars);                         /* a random solution of this term */
        for (const int *l = d->clause[i]; *l; l++) { const num b = (num)1 << (abs(*l) - 1); x = *l > 0 ? x | b : x & ~b; }
        int first = 0;                                  /* the first term that x makes true */
        for (;; first++) { int ok = 1; for (const int *l = d->clause[first]; *l; l++) ok &= (int)(x >> (abs(*l) - 1) & 1) == (*l > 0); if (ok) break; }
        good += first == i;
    }
    return all * good / samples;
}
```

```c
double guess(const Formula *f) {
    enum { TRIES = 41 }; double g = 0;
    for (int m = 0; m <= f->vars + 2; m++) {
        int yes = 0;
        for (int t = 0; t < TRIES; t++) {
            Parity p = { .rows = m }; for (int i = 0; i < m; i++) { p.row[i] = coins(f->vars); p.one[i] = (int)coins(1); }
            yes += help(f, &p);
        }
        if (yes > TRIES / 2) g = (double)((num)1 << m);
    }
    return g;
}
```

The predictions are 1, 0, 1, 1, and 0. For the last one: the fraction of solutions is 2⁻⁴⁰.

(a) If the search chooses $`x_1`$ first, the rest is still one long group, and the search needs exponentially many steps. If it chooses the variable in the *middle*, the rest falls into two groups of half the size. Then four problems of half the size are left, so about 60² small steps are enough. (Storing results for parts that appear again helps, too.) (b) Theorem 29.11 gives a number for each *ε* and *δ*. One can also run until a fixed number of good samples was found. (c) *k* copies with *k* > 3 / log₂ 1.2 = 11.4, so 12 copies. A formula with 20 variables becomes one with 240 variables. For `help`, this is far too many, but for a real SAT solver, it may be fine.

</details>

## Quiz 29

Allow two and a half hours, on paper. The facts in questions 5, 6, 7, and 9 are standard in this field.

1. True or false? (a) #P is a class of languages. (b) If P = PP, then P = NP. (c) If P = NP, then every function in #P can be calculated in polynomial time: this is known. (d) The number of accepting *runs* of an NFA without ε-arrows on words with *n* letters can be calculated in polynomial time.
2. Count the words with 6 letters over {0, 1} that contain 00, with a DFA and a table.
3. The permanent of a table with three rows, 110, 011, 101. List the products that are not 0. What do they mean for three people and three tasks?
4. A DNF has the terms *x* ∧ *y*, *y* ∧ *z*, and *x* ∧ *z*, with *n* = 3. Find *U*, *s*, and the probability that a sample of Karp and Luby is good.
5. Show: the translation of Theorem 20.10 is not exact. Give a clause and a choice of values for which the new variables can be chosen in more than one way.
6. ⊕P (say "parity P") is the class of all languages for which *w* is in the language if and only if the number of certificates is *odd*. Show that ⊕P is closed under complement.
7. Show with Theorem 29.14: if a program with polynomial time could decide "is the number of solutions odd?" for formulas, then NP ⊆ RP.
8. *Find the flaw.* "The class PP is closed under union. For if *w* is in $`L_1`$ or in $`L_2`$, choose one of the two programs by a coin and run it. It says yes with a probability of more than 1/2."
9. Suppose that a program with polynomial time gives for each formula a number *g* with *s*/100 ≤ *g* ≤ 100*s*, where *s* is the number of solutions. Show that then there is one that is right up to a factor of 1.01.
10. *Compare.* You want to know the probability that a random input of 64 bits crashes a program without loops. Name three ways from this chapter, and say for each one when it works well.
11. *Transfer.* A company wants to know how many different users visited a page today, with very little memory. The following is used in practice: calculate a hash value (a random-looking word) for each user, and remember only the largest number of zeros at the beginning of a hash value. Explain with Section 29.6 why this works, and why the same user is not counted twice. What is the weak point?
12. *Design.* A test tool shall choose a *random* solution of a formula, as uniformly as possible, for testing chips. You have a SAT solver. Use random equations. What do you do if several solutions are left, or none? Why is it a problem to take always the first solution that the solver finds?
13. *By hand.* Let *S* contain all four words with two letters. Choose one random equation (*r*, *b*). List *N* for all eight choices, and calculate the average, the variance, and P(*N* = 0). Compare with Theorem 29.12 for *m* = 1.
14. *Find the mistake.* "To save coins, we choose one random equation and use it *m* times."
15. *Find the mistake.* "The bit *b* is not necessary. We only use equations of the form: the sum of the chosen $`x_i`$ is even." Which step of Theorem 29.12 breaks? What does the method of Theorem 29.13 say for a formula whose only solution is 00...0?
16. *The price.* A formula has 100 variables, and we want *ε* = 0.1. How many copies does Theorem 29.13 need, how many variables does the new formula have, and how many questions go to the solver?

<details><summary>Answers (open after finishing the whole quiz)</summary>

1. (a) False: it is a class of functions. (b) True: NP ⊆ PP. (c) False: this is not known. By Theorem 29.13, P = NP gives a quick method with coins for the approximate number. (d) True: use the table of Theorem 29.3. It counts runs. (With ε-arrows in a circle, one word can even have infinitely many runs.)

2. States: A (the last letter was not 0, or beginning), B (the last letter is one 0), C (00 was seen). From (1, 0, 0), each step gives A′ = A + B, B′ = A, C′ = B + 2C. After 1: (1, 1, 0). 2: (2, 1, 1). 3: (3, 2, 3). 4: (5, 3, 8). 5: (8, 5, 19). 6: (13, 8, 43). So 43. Check: 64 − 21 = 43.

3. Choose one 1 from each row, in different columns. Row 1: column 1 or 2. (1, 2, 3): the entries are 1, 1, 1. (2, 3, 1): 1, 1, 1. (1, 3, ?): row 3 needs column 2, which is 0. (2, 2, ...) is not allowed. So the permanent is 2. There are two ways to give each person a task: 1-2-3 and 2-3-1.

4. Each term has 2 solutions, so *U* = 6. The solutions are 110, 011, 101, and 111, so *s* = 4. The probability is 4/6 = 2/3.

5. For example, the clause ($`l_1`$ ∨ $`l_2`$ ∨ $`l_3`$ ∨ $`l_4`$) becomes ($`l_1`$ ∨ $`l_2`$ ∨ $`z_2`$) ∧ (¬$`z_2`$ ∨ $`l_3`$ ∨ $`l_4`$). If all four literals are true, $`z_2`$ can be true or false. So one old solution becomes two new ones.

6. Add exactly one certificate: use certificates of the form 1*u* for the old ones, and one new certificate, the word 0. Then the number grows by 1, and odd becomes even. The check is still in P.

7. Given a formula *F*, make *G* with Theorem 29.14, and ask whether its number of solutions is odd. If *F* has no solution, the number is 0, which is even: always no. If *F* has one, then with a probability of at least 3/(16(*n* + 1)), the number is 1, which is odd. Repeat 6(*n* + 1) times, and say yes if some answer is "odd". Then the error for formulas with a solution is at most $`(1 - 3/(16(n+1)))^{6(n+1)} \le e^{-18/16} \lt 0.33 \lt 1/2`$. So SAT is in RP, and so is all of NP.

8. If *w* is in $`L_1`$ but not in $`L_2`$, the first program says yes with a probability slightly above 1/2, and the second one with a probability of at most 1/2, perhaps 0. The average can be about 1/4. (PP *is* closed under union, but the proof is difficult: Richard Beigel, Nick Reingold, and Daniel Spielman showed it in 1991.)

9. As in step 6 of Theorem 29.13: for *k* copies of the formula, the program gives $`g_k`$ with $`s^k/100 \le g_k \le 100 s^k`$. The *k*-th root is right up to a factor of $`100^{1/k}`$. For *k* = 463, this is less than 1.01, because ln 100 / ln 1.01 = 462.8. (If *g* = 0, then *s* = 0.) The new formula has 463 times as many literals.

10. Plain samples: good if crashes are not rare, say more than one in 10⁵. Translate the program into a formula and count exactly with a model counter: good if the program is small, or falls into independent parts. Translate and add random equations: good if crashes are rare, but the SAT solver can handle the formula. Then one gets the number up to a factor, or better with copies. (If the program is an *or* of simple conditions, Karp and Luby is best.)

11. A hash value begins with *m* zeros with probability $`2^{-m}`$, like a word that fulfills *m* random equations. If there are *s* different users, the largest number of zeros is near log₂ *s*. The same user always has the same hash value, so visiting twice changes nothing. The weak point: one single estimate has a large error (a factor of 2 or 4 is normal). So one splits the users into many groups by other bits of the hash value, and takes a suitable average. (This is the idea of the methods called *LogLog* and *HyperLogLog*.)

12. Let the solver list the solutions, but at most 101 of them. (After each one, forbid it with a clause, and ask again.) If there are none, say so. If there are at most 100, choose one of them directly. Otherwise, estimate their number up to 10 percent, as in Section 29.6. Do this several times and take the middle estimate, so that it is nearly always good. (If it is below 90, it is bad, because there are at least 101 solutions. Then estimate again.) Then choose *m* such that by this estimate between 20 and 40 solutions are left after *m* random equations. Add the equations, and list again. If you come to solution 101, stop, and take new equations. If not, choose a random number *i* from 1 to 100, and take solution number *i* of the list. If there is no number *i*, also begin again with new equations. (After 1000 tries without success, the estimate was probably bad. Then estimate again.) With a good estimate, all solutions have nearly the same chance. Each one survives the equations with probability $`2^{-m}`$, and is then taken with probability 1/100, except if the list is too long. This is rare: *if* a solution *x* survives, then at most 50 others do on average, and any two of them survive independently. By Chebyshev's bound, 100 or more others survive with a probability of at most 50/50² = 2 percent. It would be wrong to choose directly among the few that are left: a solution that is often alone would then come too often. And the first solution that a solver finds depends on its rules for guessing. Some solutions would appear very often, and others never, so the tests would miss whole areas.

13. For *r* = 00: *b* = 0 gives *N* = 4, and *b* = 1 gives *N* = 0. For the other six choices, *N* = 2. The average is (4 + 0 + 12)/8 = 2 = *μ*. The variance is (4 + 4)/8 = 1, the sum of four variances of 1/4 each: pairwise independence is enough for this. P(*N* = 0) = 1/8, and the theorem promises at most 1/2.

14. A word that fulfills the equation once fulfills it *m* times. So a word stays with probability 1/2, and not $`2^{-m}`$. The words leave in one step, and after that nothing changes. Step 2 of the proof needs *independent* equations.

15. In step 1, the vector (*x*, 1) is never 0, but *x* can be 0. The word 00...0 fulfills *every* equation without *b*. So the solver always says yes, also for the largest *m* = *n* + 2, and the method gives a huge number instead of 1.

16. 3/log₂ 1.1 = 21.8, so *k* = 22 copies with 2,200 variables. For each *m* from 0 to 2,202, we need *t* ≥ 8 ln(4 · 2,203) = 72.7, so 73 questions. Together 2,203 · 73 = 160,819 questions. Practical programs need far fewer, because they search for the right *m* more cleverly.

If you missed question 1, 5, or 6, reread Sections 29.1 and 29.3; for 2, 29.2; for 3, 29.3; for 8, 29.4; for 4 and 10, 29.5; and for 7, 9, and 11 to 16, 29.6.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| counting problem | 計數問題 | permanent | 積和式 |
| #P, #P-complete | #P、#P 完全 | perfect matching | 完美匹配 |
| disjunctive normal form (DNF) | 析取範式 | model counting | 模型計數 |
| approximate counting | 近似計數 | pairwise independent | 兩兩獨立 |

## References

1. L. G. Valiant, "The Complexity of Computing the Permanent", *Theoretical Computer Science* 8(2), 1979, pp. 189–201. [doi:10.1016/0304-3975(79)90044-6](https://doi.org/10.1016/0304-3975%2879%2990044-6).
2. Leslie G. Valiant, "The Complexity of Enumeration and Reliability Problems", *SIAM Journal on Computing* 8(3), 1979, pp. 410–421. [doi:10.1137/0208032](https://doi.org/10.1137/0208032).
3. Seinosuke Toda, "PP Is as Hard as the Polynomial-Time Hierarchy", *SIAM Journal on Computing* 20(5), 1991, pp. 865–877. (First version 1989.) [doi:10.1137/0220053](https://doi.org/10.1137/0220053).
4. Richard M. Karp and Michael Luby, "Monte-Carlo Algorithms for Enumeration and Reliability Problems", *FOCS* 1983, pp. 56–64. [doi:10.1109/SFCS.1983.35](https://doi.org/10.1109/SFCS.1983.35). A longer version, with Neal Madras: *Journal of Algorithms* 10(3), 1989, pp. 429–448. [doi:10.1016/0196-6774(89)90038-2](https://doi.org/10.1016/0196-6774%2889%2990038-2).
5. Mark Jerrum, Alistair Sinclair, and Eric Vigoda, "A Polynomial-Time Approximation Algorithm for the Permanent of a Matrix with Nonnegative Entries", *Journal of the ACM* 51(4), 2004, pp. 671–697. [doi:10.1145/1008731.1008738](https://doi.org/10.1145/1008731.1008738).
6. Marcelo Arenas, Luis Alberto Croquevielle, Rajesh Jayaram, and Cristian Riveros, "#NFA Admits an FPRAS: Efficient Enumeration, Counting, and Uniform Generation for Logspace Classes", *Journal of the ACM* 68(6), 2021. [doi:10.1145/3477045](https://doi.org/10.1145/3477045).
7. Larry Stockmeyer, "On Approximation Algorithms for #P", *SIAM Journal on Computing* 14(4), 1985, pp. 849–861. [doi:10.1137/0214060](https://doi.org/10.1137/0214060).
8. L. G. Valiant and V. V. Vazirani, "NP Is as Easy as Detecting Unique Solutions", *Theoretical Computer Science* 47, 1986, pp. 85–93. [doi:10.1016/0304-3975(86)90135-0](https://doi.org/10.1016/0304-3975%2886%2990135-0).
9. Dan Roth, "On the Hardness of Approximate Reasoning", *Artificial Intelligence* 82, 1996, pp. 273–302. [doi:10.1016/0004-3702(94)00092-1](https://doi.org/10.1016/0004-3702%2894%2900092-1).
10. Johannes K. Fichte and Markus Hecher, "The Model Counting Competitions 2021–2023", 2025. [arXiv:2504.13842](https://arxiv.org/abs/2504.13842).
11. Supratik Chakraborty, Kuldeep S. Meel, and Moshe Y. Vardi, "A Scalable Approximate Model Counter", *Principles and Practice of Constraint Programming* 2013, pp. 200–216. [doi:10.1007/978-3-642-40627-0_18](https://doi.org/10.1007/978-3-642-40627-0_18).
12. Yong Kiam Tan, Jiong Yang, Mate Soos, Magnus O. Myreen, and Kuldeep S. Meel, "Formally Certified Approximate Model Counting", *Computer Aided Verification* 2024, pp. 153–177. [doi:10.1007/978-3-031-65627-9_8](https://doi.org/10.1007/978-3-031-65627-9_8).
13. Loris D'Antoni and others, ["Projective Model Counting for IP Addresses in Access Control Policies"](https://www.amazon.science/publications/projective-model-counting-for-ip-addresses-in-access-control-policies), Amazon Science, 2024.
14. Ruhollah Majdoddin, "Lowered Crossover Points of Anthropic's Subexponential 3-SAT Algorithm", 2026. [arXiv:2610.41622](https://arxiv.org/abs/2610.41622).
