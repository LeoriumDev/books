# Chapter 22. SAT solvers and proofs that no solution exists

Chapter 20 said that SAT is probably hard. Chapter 21 said that many other problems are at least as hard. And still, every day, programs solve formulas with hundreds of thousands of variables. They check the design of chips, choose the versions of software packages, and have even finished open questions of mathematics.

How do they do it? The method is surprisingly simple. The program guesses, and it sees what follows. When a guess fails, it finds out *why* it failed, and it writes the reason down as a new clause. As long as it keeps this clause, it does not search the same dead end again. You will build such a program in this chapter. It has fewer than 100 lines, and it solves a hard Sudoku in less than a second.

There is a second question. If the program says "yes", it shows the solution, and you can check it. But what if it says "no solution exists"? Why should you believe it? The same clauses give the answer: they are a proof, and a second, much simpler program can check it.

By the end of the chapter you should be able to:

- explain why "yes" and "no" are not treated equally in NP, and what coNP is;
- refute a formula with resolution;
- follow a solver through a conflict, and calculate the clause that it learns;
- prove that the solver always stops with the right answer;
- check a proof of "no solution", and say which formulas are hard for this kind of solver.

You need Chapters 19, 20, and 21.

## 22.1 Yes and no

A certificate shows that the answer is "yes". For some problems, we would like to have a certificate for "no".

<div class="thm" id="thm-22-1" data-status="definition" data-uses="20.1">

**Definition 22.1 (coNP).** A language *L* over Σ is in **coNP** if its complement Σ\* \ *L* is in NP.

</div>

So for a language in coNP, each word that is *not* in it has a short certificate. Let **UNSAT** be the complement of SAT. It contains all formulas that are not satisfiable. (It also contains all words that are not formulas. They are easy to recognize, and we ignore them.) UNSAT is in coNP by definition. Is it also in NP? Is there always a short proof that a formula cannot be true? Nobody knows.

<div class="thm" id="thm-22-2" data-status="proved" data-uses="20.3 20.5 20.7 20.9 22.1">

**Theorem 22.2 (P, NP, and coNP).** (a) Every language in P is in NP and in coNP.

(b) *L* ≤ₚ UNSAT for every language *L* in coNP.

(c) If some NP-complete language is in coNP, then NP = coNP.

(d) If NP ≠ coNP, then P ≠ NP.

</div>
<div class="proof">

1. *(a)* If *L* is in P, its complement is in P, too: exchange the answers yes and no. By Theorem 20.3, both are in NP.
2. A small fact for the next steps: if *L* ≤ₚ *K*, then the same function translates the complement of *L* into the complement of *K*. For *w* ∈ *L* if and only if *f*(*w*) ∈ *K* says the same as *w* ∉ *L* if and only if *f*(*w*) ∉ *K*.
3. *(b)* Let *L* be in coNP. Its complement is in NP, so it can be translated into SAT by Theorem 20.9. By step 2, *L* can be translated into UNSAT.
4. *(c)* Let *K* be NP-complete and in coNP. Let *L* be any language in NP. Then *L* ≤ₚ *K*. By step 2, the complement of *L* can be translated into the complement of *K*, which is in NP. By Theorem 20.5(b), the complement of *L* is in NP. So *L* is in coNP. This shows that NP is a part of coNP.
5. For the other direction, let *L* be in coNP. Its complement is in NP, and so by step 4 in coNP. This means that *L* itself is in NP.
6. *(d)* Suppose that P = NP. Then the complement of each language in NP = P is in P again, by step 1. So NP = coNP. This is the statement of (d), read backward.

</div>

It is widely assumed that NP ≠ coNP, but nobody has a proof. This gives us a new kind of sign that a problem is *not* NP-complete: it has short certificates for both answers. Here is the most famous example.

**FACTOR.** Given are two whole numbers *N* ≥ 1 and *k* ≥ 1 in binary. Does *N* have a divisor *d* with 1 < *d* ≤ *k*?

If a fast method decided this, one could find the factors of a number, by halving the interval for *k*. No polynomial method is known, and the RSA method in cryptography depends on this.

<div class="thm" id="thm-22-3" data-status="proved" data-uses="19.10 22.1 22.2">

**Theorem 22.3 (factoring).** FACTOR is in NP and in coNP. So if FACTOR is NP-complete, then NP = coNP.

</div>
<div class="proof">

1. *In NP.* The certificate is the divisor *d*. The check divides.
2. *In coNP.* We need a certificate for the answer "no". It is the list of all prime factors of *N*, for example 2, 2, 3, 7 for *N* = 84. (For *N* = 1, the list is empty.) The check tests three things: each number in the list is prime, their product is *N*, and none of them is at most *k*. For the first test, there is a polynomial method by Theorem 19.10. A number *N* has at most log₂ *N* prime factors, so the list is short.
3. *If the check says yes, the answer is really "no".* Suppose that *N* has a divisor *d* with 1 < *d* ≤ *k*. Then *d* has a prime factor *p* ≤ *d* ≤ *k*, and *p* divides *N*, too. Every number has only one list of prime factors, apart from the order. (This is a well-known fact about whole numbers, and we use it without a proof.) So *p* is in the list. But the check has seen that no number in the list is at most *k*. This is a contradiction.
4. *If the answer is "no", the certificate exists.* Take the list of the prime factors of *N*. None of them is at most *k*, because each one is a divisor larger than 1.
5. The second sentence is Theorem 22.2(c).

</div>

<figure>
<img src="../figures/fig22-1.svg" width="680" alt="Two areas that overlap: NP on the left with SAT, coNP on the right with UNSAT. FACTOR is in both. P lies inside of the common part.">
<figcaption><b>Figure 22.1</b> NP and coNP, as people usually imagine them. SAT has short certificates for "yes", UNSAT for "no". FACTOR has both. Nobody has proved that any two of these areas are different.</figcaption>
</figure>

### Check yourself

1. **TAUTOLOGY** is the set of all expressions with "and", "or", and "not" that are true for *all* values of their variables. Is it in NP or in coNP?
2. The set of all prime numbers is in P. What is a short certificate for "*N* ≥ 2 is not prime"?
3. Suppose that P = NP. Is UNSAT in P?

<details><summary>Answers</summary>

1. In coNP. If an expression is *not* always true, the values that make it false are a short certificate. Nobody knows whether it is in NP.
2. A divisor *d* with 1 < *d* < *N*.
3. Yes. SAT is in P then, and so is its complement.

</details>

## 22.2 Resolution

How can one *prove* that a formula is not satisfiable? One way needs only a single rule. In this chapter, a clause is a *set* of literals: the order does not matter, and no literal appears twice. We also leave out clauses that contain a variable *and* its opposite. They are always true.

<div class="thm" id="thm-22-4" data-status="definition" data-uses="20.8">

**Definition 22.4 (resolution).** From two clauses (*A* ∨ *x*) and (*B* ∨ ¬*x*), where *A* and *B* are sets of literals, one gets the clause (*A* ∨ *B*). This step is called **resolution** on *x*. A **refutation** of a formula *F* is a list of clauses that ends with the empty clause. Each clause in the list is a clause of *F*, or comes from two earlier clauses in the list by resolution.

</div>

For example, from "it rains or I walk" and "it does not rain or I take the bus", one gets "I walk or I take the bus". It does not matter whether it rains.

<figure>
<img src="../figures/fig22-2.svg" width="680" alt="Five clauses at the top. x or y and not x or z give y or z. With not y or z this gives z. The last two clauses give not z. Then z and not z give the empty clause.">
<figcaption><b>Figure 22.2</b> A refutation of a formula with five clauses. Each arrow pair is one resolution step. The empty clause at the bottom cannot be true, so the five clauses at the top cannot all be true.</figcaption>
</figure>

<div class="thm" id="thm-22-5" data-status="proved" data-uses="20.8 22.4">

**Theorem 22.5 (resolution finds every contradiction).** A formula is not satisfiable if and only if it has a refutation.

</div>
<div class="proof">

1. *The rule is right.* Take values that make (*A* ∨ *x*) and (*B* ∨ ¬*x*) true. If *x* is true, some literal of *B* must be true. If *x* is false, some literal of *A* must be true. So (*A* ∨ *B*) is true.
2. *With a refutation, F is not satisfiable.* If some values made *F* true, then by step 1, all clauses of the refutation would be true, one after the other. But the empty clause is never true.
3. *Without a refutation, F is satisfiable.* Let $`x_1, \ldots, x_n`$ be the variables of *F*. Let *R* be the set of all clauses that one can get from *F* with any number of resolution steps. It is finite, because there are only finitely many clauses with these variables. The empty clause is not in *R*.
4. We choose the values of $`x_1, x_2, \ldots`$ one after the other. After *i* choices, this shall be true: **no clause in *R* is already false**, that is, no clause in *R* has only literals that are false under the first *i* values. For *i* = 0, this is so: only the empty clause would be false without any values.
5. Let it be true after *i* − 1 choices. Suppose that neither value for $`x_i`$ is possible. If we choose "true", some clause in *R* becomes false. It must contain ¬$`x_i`$, so it is (*B* ∨ ¬$`x_i`$), and all literals of *B* are already false. If we choose "false", some clause (*A* ∨ $`x_i`$) in *R* becomes false, and all literals of *A* are already false.
6. Then resolution gives (*A* ∨ *B*). All its literals are already false. (So it does not contain a variable and its opposite.) It is in *R*. This is a contradiction to step 5, first sentence. So one of the two values is possible.
7. After *n* choices, no clause of *R* is false. All variables have values, so all clauses of *R* are true, and also all clauses of *F*.

</div>

So a proof always exists. But is it *short*? Here is what a good answer would mean.

<div class="thm" id="thm-22-6" data-status="proved" data-uses="20.1 22.2 22.5">

**Theorem 22.6 (short proofs for everything).** Suppose there is a polynomial *p* such that each formula of length *n* that is not satisfiable has a refutation with at most *p*(*n*) clauses. Then NP = coNP.

</div>
<div class="proof">

1. A refutation is a certificate for UNSAT. Each clause has at most as many literals as there are literals in the formula and their opposites. So a refutation with *p*(*n*) clauses has a polynomial length.
2. The check goes through the list. For each clause, it looks for it in *F*, or it tries all pairs of earlier clauses. This is polynomial. By Theorem 22.5, only formulas that are not satisfiable have a refutation.
3. So UNSAT is in NP. Then SAT is in coNP, and SAT is NP-complete. By Theorem 22.2(c), NP = coNP.

</div>

This argument is not only about resolution. It works for *every* kind of proof that can be checked in polynomial time and that never proves something false. Stephen Cook and Robert Reckhow studied this question in 1979 [18]. For resolution, we even know the answer: some formulas have only very long refutations (Section 22.6).

### Check yourself

1. Which clauses can one get by one resolution step from (*x* ∨ *y*) and (¬*x* ∨ ¬*y*)?
2. Refute (*x* ∨ *y*) ∧ (¬*x*) ∧ (¬*y* ∨ *z*) ∧ (¬*z*).

<details><summary>Answers</summary>

1. On *x*: (*y* ∨ ¬*y*). On *y*: (*x* ∨ ¬*x*). Both are always true and useless, so we leave them out. In particular, one can *not* get the empty clause in one step by removing both variables. The formula is satisfiable: choose *x* true and *y* false.
2. (*x* ∨ *y*) and (¬*x*) give (*y*). With (¬*y* ∨ *z*), this gives (*z*). With (¬*z*), this gives the empty clause.

</details>

## 22.3 Guess and see what follows

For formulas from practice, it is usually hopeless to try all resolution steps. There are too many. A solver starts from the other side: it tries to make the formula *true*.

You know the basic tool from Lab 20. If all literals of a clause except one are false, the last one must be true. We say that the clause **forces** this literal. This may force something in other clauses, and so on. The whole process is called **propagation**. (Books say *unit propagation*.) It ends in one of two ways: nothing more is forced, or all literals of some clause are false. The second case is a **conflict**.

The simple search works like this:

1. Do the propagation. If there is a conflict, this path has failed: go back to the last guess whose other value was not tried yet, and try the other value. If there is no such guess, answer "no".
2. If all variables have values, answer "yes".
3. Otherwise, choose a variable without a value, guess its value, and go to 1.

This method is from 1962 [1]. It is right, because it looks at both values. But it has a weak point: it does not remember anything. Suppose that it guesses the variables *a*, *c*, *d*, and *f*, and that with *c* true, *both* values of *f* lead to a conflict, whatever *d* is. It finds this out, goes back to *d*, tries the other value, and finds *the same thing again*. With 20 variables such as *d* between *c* and *f*, it can fail a million times for the same reason.

### Check yourself

1. The clauses are (¬*a* ∨ *b*), (¬*b* ∨ ¬*c*), (*c* ∨ *d*), (¬*d* ∨ ¬*a*). What follows if you guess that *a* is true?
2. Why can one stop the propagation at the first conflict?

<details><summary>Answers</summary>

1. *b* must be true, then *c* false, then *d* true. Now (¬*d* ∨ ¬*a*) is false: a conflict. So *a* must be false in every solution.
2. With these guesses, some clause is false already. More values cannot make it true again.

</details>

## 22.4 Learning from a conflict

Now comes the idea that made SAT solvers strong. We need some words first. The solver puts the literals into a list in the order in which they become true. This list is called the **trail**. Before the first guess, the **level** is 0. Each guess begins a new level. (Books say *decision level*.) A literal on the trail belongs to the level at which it became true. A literal that was not a guess has a **reason**: the clause that forced it.

Here is an example with six clauses.

| number | clause | read it as |
|---|---|---|
| 1 | (¬*a* ∨ *b*) | *a* → *b* |
| 2 | (¬*d* ∨ *e*) | *d* → *e* |
| 3 | (¬*b* ∨ ¬*f* ∨ *g*) | *b* and *f* → *g* |
| 4 | (¬*g* ∨ *h*) | *g* → *h* |
| 5 | (¬*c* ∨ ¬*g* ∨ *k*) | *c* and *g* → *k* |
| 6 | (¬*h* ∨ ¬*k*) | not both *h* and *k* |

**Table 22.1** Six clauses. (A real formula would have more of them.)

The solver guesses *a*, then *c*, then *d*, then *f*. Figure 22.3 shows what follows.

<figure>
<img src="../figures/fig22-3.svg" width="680" alt="Level 1: a forces b by clause 1. Level 2: c. Level 3: d forces e by clause 2. Level 4: f and b force g by clause 3; g forces h by clause 4; c and g force k by clause 5. h and k make clause 6 false.">
<figcaption><b>Figure 22.3</b> The trail with four levels, and the reasons. The number at an arrow is the number of the clause. After the guess <i>f</i>, clause 6 is false. All ways from <i>f</i> to the conflict go through <i>g</i>.</figcaption>
</figure>

Whose fault is the conflict? Look at it backward. *h* and *k* do not fit together. *h* is there because of *g*, and *k* because of *g* and *c*. So the real reason is: *c* and *g* do not fit together. The solver learns the clause (¬*c* ∨ ¬*g*). The guesses *a* and *d* have nothing to do with it.

This looking back is nothing else than resolution. We begin with the clause that is false, and we remove the forced literals, always the latest one first:

| step | clause | literals of level 4 |
|---|---|---|
| clause 6 is false | (¬*h* ∨ ¬*k*) | 2 |
| resolution with 5 on *k* | (¬*c* ∨ ¬*g* ∨ ¬*h*) | 2 |
| resolution with 4 on *h* | (¬*c* ∨ ¬*g*) | 1: stop |

**Table 22.2** The analysis of the conflict.

We stop as soon as only *one* literal of the current level is left. The solver books call this place the *first unique implication point*. "Unique implication point" means that all ways from the last guess to the conflict go through this literal, as through *g* in the figure. "First" means the first one that we meet when we go backward.

Then the solver goes back. In the new clause, the literal ¬*c* belongs to level 2, and this is the highest level except for the current one. So the solver takes away all values of levels 3 and 4, and it stays at level 2. There, *c* is still true, so the new clause forces ¬*g*. The search goes on, and as long as the solver keeps this clause, it never searches again with both *c* and *g*. The solver has jumped over the guess *d*, because *d* did not matter. (Books call this a *backjump*.)

<figure>
<img src="../figures/fig22-4.svg" width="680" alt="Before: a, b at level 1; c at level 2; d, e at level 3; f, g, h, k at level 4. After: a, b at level 1; c, not g, not f at level 2.">
<figcaption><b>Figure 22.4</b> The trail before and after the jump. Level 3 disappears without a try of its other value. The learned clause 7 now forces ¬<i>g</i> at level 2, and then clause 3 forces ¬<i>f</i>.</figcaption>
</figure>

<div class="thm" id="thm-22-7" data-status="proved" data-uses="22.4">

**Theorem 22.7 (the learned clause).** Let the level be at least 1, and let clause *C* be false now. Suppose that no clause of the solver is already false under the values of the earlier levels alone. The analysis begins with *K* = *C*. As long as *K* contains more than one literal of the current level, it takes the literal of *K* that became false last, and replaces *K* by the resolution of *K* with the reason of the opposite literal. Then:

(a) This always ends, and the last *K* contains exactly one literal *l* of the current level.

(b) All literals of *K* are false, and one gets *K* from the clauses of the solver by resolution.

(c) Go back to the highest level of the *other* literals of *K* (or to level 0 if there are none). There, all these other literals are still false, and *l* has no value. So *K* forces *l*.

</div>
<div class="proof">

1. *C* contains at least one literal of the current level. Otherwise, *C* would be false under the values of the earlier levels alone.
2. Let *K* be false and contain at least two literals of the current level. Let *m* be the one that became false last. Then ¬*m* is on the trail, and it is not the guess of this level, because the guess is the first literal of its level. So ¬*m* has a reason *D*. *D* contains ¬*m*. All other literals of *D* were false before ¬*m* was forced.
3. Resolution of *K* and *D* removes *m* and ¬*m*. The rest are literals of *K* and literals of *D*, and they are all false. So the new clause is false, too. (In particular, it does not contain a variable and its opposite.) This shows (b).
4. The new clause still contains a literal of the current level, namely another one from *K*. And all its literals of the current level became false before *m* did. So in each round, the last one stands further to the left on the trail. After finitely many rounds, there is only one left. This shows (a).
5. *(c)* Let *j* be the highest level of the other literals. It is smaller than the current level. When we go back to level *j*, the values of the levels 0 to *j* stay. So the other literals are still false. The variable of *l* had its value at the current level, so now it has none.

</div>

Now we have the whole solver. Its technical name is *conflict-driven clause learning*, or CDCL.

1. Do the propagation.
2. If there is a conflict at level 0, answer "no".
3. If there is a conflict at a higher level, calculate the learned clause, add it to the clauses, go back as in Theorem 22.7(c), make *l* true (its reason is the new clause), and go to 1.
4. If there is no conflict and all variables have values, answer "yes".
5. Otherwise, guess a value for a variable without a value, at a new level, and go to 1.

There is no "try the other value" any more. So it is not obvious that the solver ever stops, and that it does not forget a possibility.

<div class="thm" id="thm-22-8" data-status="proved" data-uses="22.5 22.7">

**Theorem 22.8 (the solver is right).** For every formula, and for every way of guessing, the solver stops. It answers "yes" if and only if the formula is satisfiable.

</div>
<div class="proof">

1. *Theorem 22.7 can be used at each conflict.* When a new level begins, the propagation has just ended without a conflict, so no clause is false at this moment. A clause *K* that is learned later, with a jump to level *j*, is not false under the levels below *j*, either: *l* has no value there, and if *j* ≥ 1, the literal of level *j* has none.
2. *It stops.* Let the formula have *n* variables. For each moment, write down the numbers ($`n_0, n_1, \ldots, n_n`$), where $`n_i`$ is the number of literals of level *i* on the trail. There are never more than *n* levels above 0, because each one begins with a guess. We compare two such lists like words in a dictionary: the first place where they differ decides.
3. If a clause forces a literal, one number becomes larger, and the others stay the same. If the solver guesses, the number of the new level goes from 0 to 1. After a conflict, the solver goes back to some level *j*: the numbers for the levels above *j* become 0, but then *l* is added at level *j*, so $`n_j`$ becomes larger. In all three cases, the list becomes larger in the order of the dictionary.
4. There are only finitely many such lists, because each number is at most *n*. So the solver stops.
5. *"Yes" is right.* All variables have values, and the propagation has found no conflict. So no clause is false, and all are true. The clauses of the formula are among them.
6. *"No" is right.* Each learned clause comes from the formula by resolution, by Theorem 22.7(b). So each choice of values that makes the formula true also makes all learned clauses true. At level 0, there are no guesses. The first forced literal is the only literal of some clause, so it must be true in every solution. The same follows for the second one, and so on. If some clause is false then, there is no solution.

</div>

**What makes it fast in practice?** In measurements with solvers from which one part was taken away at a time, learning mattered most [14]. But there are other parts.

- *Which variable next?* Good solvers prefer variables that appeared in the latest conflicts. The function `guess` in the lab does this.
- *Fast propagation.* A solver spends most of its time here. It is not necessary to look at each clause again and again. A clause with 20 literals can force something only when 19 of them are false. So the solver watches only two literals of each clause that are not false. As long as both are not false, nothing can happen in this clause. This trick is called *two watched literals* [2].
- *Forgetting and starting again.* Learned clauses need memory and time. So solvers remove clauses that were not useful for a long time. And from time to time, they take away all guesses and begin again, but they keep the learned clauses. (Our proof of Theorem 22.8 is about a solver that does neither. Real solvers do both more and more rarely, so that they still stop.)

### Check yourself

1. In the example, why is (¬*c* ∨ ¬*g*) better than the clause (¬*a* ∨ ¬*c* ∨ ¬*f*), which only talks about guesses?
2. The learned clause has only one literal. To which level does the solver go back? What does it know then?
3. In step 3 of Theorem 22.8, the solver takes away values. Why is this still a step forward?

<details><summary>Answers</summary>

1. It forbids more. It also helps in another part of the search, where *g* is true for another reason than *a* and *f*. And it is shorter, so it forces a literal earlier.
2. To level 0. This literal is true in every solution.
3. The solver now knows one more literal at a lower level. A value at a low level counts more than all values at higher levels, like the first letter of a word in a dictionary.

</details>

## 22.5 A proof that a program can check

A modern SAT solver has thousands of lines, with many tricks. Real solvers have had mistakes that gave wrong answers. Researchers found such mistakes by testing solvers with random formulas [15]. If a solver says "no solution, the chip is right", we want more than its word.

The learned clauses are the proof. We could write down all resolution steps. But there is a more comfortable way: write down only the learned clauses, and let the checker find the steps by propagation.

<div class="thm" id="thm-22-9" data-status="definition" data-uses="20.8">

**Definition 22.9 (follows by propagation).** A clause *K* **follows by propagation** from a formula *F* if this happens: make all literals of *K* false, do the propagation with the clauses of *F*, and there is a conflict. A **proof log** for *F* is a list of clauses $`K_1, \ldots, K_m`$, in which the last one is empty, and each $`K_i`$ follows by propagation from *F* together with $`K_1, \ldots, K_{i-1}`$.

</div>

The order in which one looks at the clauses does not matter. For suppose that one order ends without a conflict. Then each clause in which all literals but one are false has made the last one true. So, by induction, each literal that another order forces is true here, too, and no clause is false. The other order finds no conflict, either.

(Books call this *reverse unit propagation*, or RUP.) For example, (¬*c* ∨ ¬*g*) follows by propagation from Table 22.1. Make *c* and *g* true. Then clause 4 forces *h*, clause 5 forces *k*, and clause 6 is false.

<div class="thm" id="thm-22-10" data-status="proved" data-uses="22.5 22.7 22.8 22.9">

**Theorem 22.10 (the learned clauses are a proof).** (a) If a formula *F* has a proof log, then *F* is not satisfiable.

(b) If the solver answers "no" for *F*, then its learned clauses, in the order in which it learned them, and then the empty clause, are a proof log for *F*.

</div>
<div class="proof">

1. *(a)* Let *K* follow by propagation from *F*, and take any values that make *F* true. We show that they make *K* true. Suppose that all literals of *K* are false under these values. The propagation begins with these values. Each clause of *F* is true. So if all its literals but one are false, the last one is true under our values. So the propagation only finds values that we already have, and no clause of *F* ever becomes false. But there was a conflict. This is a contradiction.
2. So in a proof log, all clauses $`K_1, K_2, \ldots`$ are true under all values that make *F* true. The last one is empty and never true. So there are no such values.
3. *(b)* Let *G* be the set of all clauses that the solver has when it learns *K*. Let $`C = K_0, K_1, \ldots, K_r = K`$ be the clauses in the analysis of Theorem 22.7. Here, $`K_{i+1}`$ comes from $`K_i`$ and a reason $`D_i`$ in *G*, which contains the literal $`u_i`$. The literal ¬$`u_i`$ is in $`K_i`$. All other literals of $`K_i`$ and $`D_i`$ are in $`K_{i+1}`$.
4. Make all literals of $`K_r`$ false, and do the propagation. We go through the analysis backward. Let all literals of $`K_{i+1}`$ be false. Then all literals of $`D_i`$ except $`u_i`$ are false. If $`u_i`$ is false, too, there is a conflict. Otherwise, the propagation makes $`u_i`$ true. So now all literals of $`K_i`$ are false.
5. At the end, all literals of $`K_0`$ = *C* are false. *C* is in *G*, so there is a conflict. This shows that *K* follows by propagation from *G*.
6. The last clause is the empty one. The solver answers "no" when the propagation finds a conflict at level 0, without any guess. This is exactly the condition for the empty clause.

</div>

The lab solver (like real ones) also leaves out all literals of level 0 from the learned clause. This is allowed: the opposite literals are forced without any guess, so the checker finds them by propagation, too.

The checker needs only propagation. In the lab, it has about 40 lines, together with the propagation. If a solver with a mistake answers "no", there are two possibilities. Its log is wrong, and the checker refuses it. Or its log is right, and then the answer "no" is right, whatever the solver did.

<figure>
<img src="../figures/fig22-5.svg" width="680" alt="A formula goes into the solver. If the answer is yes, the values go to a program that looks at each clause. If the answer is no, the learned clauses go to the checker.">
<figcaption><b>Figure 22.5</b> Whom do we trust? For both answers, a small and simple program checks the result. The large solver may have mistakes.</figcaption>
</figure>

### Check yourself

1. Does the empty clause follow by propagation from (*x* ∨ *y*) ∧ (*x* ∨ ¬*y*) ∧ (¬*x* ∨ *y*) ∧ (¬*x* ∨ ¬*y*)?
2. Give a proof log with two clauses for this formula.

<details><summary>Answers</summary>

1. No. Without any values, no clause has only one literal, so nothing is forced. But the formula is not satisfiable. So one needs learned clauses in between.
2. First (*x*): make *x* false; then the first clause forces *y*, and the second one is false. Then the empty clause: (*x*) forces *x*, then the third clause forces *y*, and the fourth one is false.

</details>

## 22.6 What is hard for a solver?

**Pigeons.** There are *h* holes and *h* + 1 pigeons. Each pigeon sits in a hole, and no two pigeons sit in the same hole. A child sees that this is impossible. (This fact is called the *pigeonhole principle*.) As a formula, with the variables *in*[*p*, *q*] for "pigeon *p* sits in hole *q*", it has one clause for each pigeon (it sits in some hole), and for each hole and each two pigeons one clause (not both of them).

<div class="thm" id="thm-22-11" data-status="cited" data-uses="22.4">

**Theorem 22.11 (Haken).** There is a constant *c* > 1 such that for all large *h*, every refutation of the pigeon formula with *h* holes has at least $`c^h`$ clauses. (Armin Haken, 1985 [3].)

</div>

A learned clause needs at most one resolution step for each variable. So a solver of our kind, which only learns by resolution, must have an exponential number of conflicts for these formulas. No clever choice of the guesses can change this. Table 22.3 shows it for the solver of the lab. The simple search of Section 22.3 is much worse.

| holes | variables | clauses | conflicts, simple search | learning, first variable | learning, `guess` |
|--:|--:|--:|--:|--:|--:|
| 4 | 20 | 45 | 52 | 18 | 30 |
| 5 | 30 | 81 | 375 | 50 | 99 |
| 6 | 42 | 133 | 3,246 | 130 | 348 |
| 7 | 56 | 204 | 32,781 | 322 | 1,230 |
| 8 | 72 | 297 | 378,344 | 770 | 3,660 |

**Table 22.3** Pigeon formulas. The simple search and the fifth column always guess the first variable without a value. The last column uses the function `guess` of the lab, which prefers variables from the latest conflicts. Learning helps a lot, but the numbers still grow quickly. (And here, the clever choice is worse than the simple one!)

There are other systems of rules in which this formula has a short proof. One can add rules for *counting*, for example. Or one can allow new variables with a definition. Stephen Cook showed in 1976 that this gives short proofs for the pigeons [4]. Question 10 of the quiz shows the idea.

**Random formulas.** Take *n* variables, and choose clauses with three literals by chance. With few clauses, there is almost always a solution, and the solver finds it quickly. With many clauses, there is almost never one, and the solver finds the contradiction. The hard formulas lie in between.

<figure>
<img src="../figures/fig22-6.svg" width="680" alt="Percent satisfiable and average conflicts for each number of clauses per variable: 3.0: 100%, 7; 3.2: 100%, 11; 3.4: 100%, 30; 3.6: 100%, 78; 3.8: 99.5%, 131; 4.0: 90.5%, 365; 4.2: 66.5%, 503; 4.4: 36%, 665; 4.6: 8.5%, 663; 4.8: 4%, 532; 5.0: 0%, 471; 5.2: 0%, 402; 5.4: 0%, 359; 5.6: 0%, 312; 5.8: 0%, 286; 6.0: 0%, 237">
<figcaption><b>Figure 22.6</b> 200 random formulas with 100 variables for each point. The line: how many of them are satisfiable. The bars: the average number of conflicts of the lab solver. The work is largest where "yes" changes to "no".</figcaption>
</figure>

For larger *n*, the change becomes sharper, at about 4.27 clauses for each variable. This number comes from experiments and from calculations with methods of physics that are not proofs. For clauses with *k* literals and very large *k*, Jian Ding, Allan Sly, and Nike Sun proved that such a sharp border exists (first version 2014, journal version 2022 [5]). For *k* = 3, no proof was generally accepted when we wrote this, in December 2026.

**Formulas from practice** are different from both. They are often enormous but contain a lot of structure: many clauses are about small, local things. Why solvers are so good on them is not well understood. For most formulas from practice, no known theorem says in advance how long the solver will need. You have to try.

### Check yourself

1. How many clauses has the pigeon formula with 100 holes?
2. Your formula has 1,000,000 variables. Your friend's formula is random, with 700 variables and 2,980 clauses. Whose formula is probably harder?

<details><summary>Answers</summary>

1. 101 clauses for the pigeons, and for each of the 100 holes 101 × 100/2 = 5,050 pairs. Together: 505,101.
2. One cannot know. But the random one lies near the border, with 4.26 clauses for each variable, and such formulas are hard for solvers of this kind, although they are small. The large one may be easy if it comes from practice.

</details>

## From idea to use

**The idea.** In 1960, Martin Davis and Hilary Putnam described a method for formulas of logic that uses propagation and a kind of resolution [16]. In 1962, Davis, George Logemann, and Donald Loveland replaced resolution by guessing, because it needed less memory [1]. For more than 30 years, this simple search was the basis of solvers that can answer both "yes" and "no".

**Learning.** In the 1990s, João Marques-Silva and Karem Sakallah built GRASP, a solver that learns clauses from conflicts (1996, with a longer paper in 1999 [6]). Others added learning in the same years. In 2001, the solver Chaff added two watched literals and a cheap way to choose the next variable [2]. On hard formulas from circuit design, it was 10 to 100 times as fast as the solvers before it, by the authors' own measurements. In 2003, Niklas Eén and Niklas Sörensson presented a small solver that others can extend [17]. It became known as MiniSat.

**Proofs become normal.** At the yearly competition of SAT solvers, a proof is required for "not satisfiable" since 2013 in some groups of solvers. In 2021, this held for all solvers in the main group [7]. For many years, the usual format was DRAT. It extends the logs of Section 22.5 by a rule that is a little stronger, and by lines that say "forget this clause", so that the checker stays fast [8].

**Mathematics.** Can one color the numbers 1, 2, 3, ... with two colors such that no triple with *a*² + *b*² = *c*² has only one color? In 2016, Marijn Heule, Oliver Kullmann, and Victor Marek showed with SAT solvers that this is possible up to 7,824, but not up to 7,825. The proof had about 200 terabytes [9]. Programs have checked it. No person can read it. People discuss whether this is a good proof. But we know what we have to believe: the checker, the translation into a formula, and the computer. (The proof uses the stronger rule of DRAT. For it, a theorem like 22.10(a) also holds: if the last clause is empty, the formula is not satisfiable [8].)

**Products.** The library libsolv, which came from openSUSE, uses a SAT solver to choose the versions of packages, for several package formats of Linux systems [10]. Bounded model checking (Chapter 20) uses SAT solvers to look for errors in circuits and in C programs. And the tools for program verification in the next chapter contain solvers that extend this method to numbers and arrays.

**What is not used.** Proof logs with all resolution steps were rare for a long time, because they are much longer. For SAT, trying all resolution steps without guessing is hardly used alone, because it needs too much memory. (Solvers use it in small amounts, to remove some variables before the search. And programs that prove statements with "for all" and "there is" do work in this way.)

## Summary

- coNP contains the languages whose complements are in NP. UNSAT is in coNP, and it is in NP only if NP = coNP. FACTOR is in both, which is a sign that it is not NP-complete.
- One rule, resolution, is enough to refute every formula that is not satisfiable.
- A modern solver guesses, propagates, and learns one clause from each conflict. The clause comes from resolution backward along the trail, until one literal of the current level is left.
- The solver always stops, because the trail grows in the order of a dictionary.
- The learned clauses are a proof of "no solution". A small checker needs only propagation.
- Some formulas, such as the pigeon formulas, have only exponentially long resolution proofs. Random formulas are hardest near the border between "yes" and "no".

This chapter leaves out the proof of Haken's theorem (see [11]), other proof systems, and local search. Local search begins with random values and repairs them step by step. It is good for some satisfiable formulas, but it can never answer "no".

## Lab 22: A solver that shows its proof

**Goal.** Build a CDCL solver, a checker for its proofs, and a translation of Sudoku. **Time:** about 5 hours. You can stop after Part 4 and still have a complete solver. **Files:** [lab-22.zip](https://leorium.com/toc/downloads/lab-22.zip). Unpack it, and open a terminal in its folder.

```bash
sh run.sh
```

**Part 1. Predictions (10 minutes).** Fill in `predict.h`.

**Part 2. Propagation (45 minutes).** Write `propagate`. A simple version that goes through all clauses is fast enough.

**Part 3. Learning (75 minutes).** Write `analyze`. *Hint:* mark the variables of the current clause *K*, count those of the current level, and walk backward over the trail. Try it by hand with Table 22.2 first.

**Part 4. The solver (40 minutes).** Write `solve`, with the five steps of Section 22.4. The test takes your learned clauses and checks them as a proof.

**Part 5. The checker (45 minutes).** Write `check`. The test gives it right logs and changed logs.

**Part 6. Sudoku (40 minutes).** Write `sudoku`. Then your solver solves two puzzles that it knows only as clauses. For the first one, propagation is almost enough. The second one is harder.

**Questions to answer afterward.** (a) In Part 6, we do not need clauses that say "no cell contains two digits". Why? (b) Exchange `guess` with a function that takes the first variable without a value. What happens to the number of conflicts for the pigeons? Is the solver still right? (c) The checker of Part 5 accepts a log. Which programs do you still have to trust?

<details><summary>Solution and answers (open after trying)</summary>

```c
int propagate(Solver *s) {
    for (int changed = 1; changed; ) {
        changed = 0;
        for (int c = 0; c < s->f.count; c++) {
            const Clause *k = &s->f.clause[c];
            int open = 0, last = 0, yes = 0;
            for (int i = 0; i < k->size && !yes && open < 2; i++) {
                const int v = lit_value(s, k->lit[i]);
                yes = v == 1;
                if (v == 0) { open++; last = k->lit[i]; }
            }
            if (yes || open > 1) continue;
            if (open == 0) return c;
            set(s, last, c);
            changed = 1;
        }
    }
    return -1;
}
```

```c
int analyze(const Solver *s, int conflict, int *learned, int *level) {
    char seen[MAXVARS + 1] = { 0 };
    int size = 1, here = 0, at = s->length, c = conflict, lit = 0;
    *level = 0;
    for (;;) {
        for (int i = 0; i < s->f.clause[c].size; i++) {
            const int l = s->f.clause[c].lit[i], v = abs(l);
            if (l == lit || seen[v] || s->level[v] == 0) continue;
            seen[v] = 1;
            if (s->level[v] == s->now) { here++; continue; }
            learned[size++] = l;
            if (s->level[v] > *level) *level = s->level[v];
        }
        do lit = s->trail[--at]; while (!seen[abs(lit)]);      /* the last literal of the trail that takes part */
        if (--here == 0) break;                                 /* all ways to the conflict go through lit */
        c = s->reason[abs(lit)];
    }
    learned[0] = -lit;
    return size;
}
```

```c
int solve(Solver *s) {
    for (;;) {
        const int conflict = propagate(s);
        if (conflict >= 0) {
            int learned[MAXVARS], level;
            s->conflicts++;
            if (s->now == 0) { add_clause(&s->f, learned, 0); return 0; }
            const int size = analyze(s, conflict, learned, &level);
            liked(s, learned, size);
            back_to(s, level);
            set(s, learned[0], add_clause(&s->f, learned, size));
        } else {
            const int lit = guess(s);
            if (lit == 0) return 1;
            s->now++;
            set(s, lit, -1);
        }
    }
}
```

```c
int check(const Formula *f, const Clause *proof, int count) {
    Solver *s = calloc(1, sizeof *s);
    int good = count > 0 && proof[count - 1].size == 0;
    s->f.vars = f->vars;
    for (int c = 0; c < f->count; c++) add_clause(&s->f, f->clause[c].lit, f->clause[c].size);
    for (int p = 0; p < count && good; p++) {
        s->now = 1;
        for (int i = 0; i < proof[p].size; i++) if (lit_value(s, -proof[p].lit[i]) == 0) set(s, -proof[p].lit[i], -1);
        good = propagate(s) >= 0;
        back_to(s, 0);
        add_clause(&s->f, proof[p].lit, proof[p].size);
    }
    for (int c = 0; c < s->f.count; c++) free(s->f.clause[c].lit);
    free(s->f.clause); free(s);
    return good;
}
```

```c
static int cell(int r, int c, int d) { return 81 * r + 9 * c + d; }
static void not_both(Formula *f, int a, int b) { add_clause(f, (int[]){ -a, -b }, 2); }

void sudoku(int given[9][9], Formula *f) {
    f->vars = 729;
    for (int r = 0; r < 9; r++)
        for (int c = 0; c < 9; c++) {
            int all[9];
            for (int d = 1; d <= 9; d++) all[d - 1] = cell(r, c, d);
            add_clause(f, all, 9);                              /* each cell contains a digit */
            if (given[r][c]) add_clause(f, &(int){ cell(r, c, given[r][c]) }, 1);
        }
    for (int a = 0; a < 81; a++)
        for (int b = 0; b < a; b++) {                           /* two cells in the same row, column, or block: not the same digit */
            const int r = a / 9, c = a % 9, x = b / 9, y = b % 9;
            if (r != x && c != y && (r / 3 != x / 3 || c / 3 != y / 3)) continue;
            for (int d = 1; d <= 9; d++) not_both(f, cell(r, c, d), cell(x, y, d));
        }
}
```

The predictions are 2, 1, 2, and 0.

(a) Each digit appears at most once in each row, so at most 9 times in the table. Nine digits give at most 81 entries. But each of the 81 cells contains at least one digit. So each cell contains exactly one. (b) The solver needs *fewer* conflicts for the pigeons (Table 22.3). A rule that is good for formulas from practice can be bad for others. The solver is still right, because Theorem 22.8 holds for every way of guessing. (c) The checker, the program that writes the formula (here `sudoku`), the compiler, and the computer. You do not have to trust the solver.

</details>

## Quiz 22

Allow 2 hours, on paper. Questions 4, 5, 7, 8, and 12 are well-known results. Versions of them are in the textbooks [12] and [13] and in the handbook [11].

1. Refute (*x* ∨ *y*) ∧ (*x* ∨ ¬*y*) ∧ (¬*x* ∨ *z*) ∧ (¬*x* ∨ ¬*z*) with resolution.
2. True, false, or unknown? (a) If P = NP, then NP = coNP. (b) If NP = coNP, then P = NP. (c) If SAT is in coNP, then UNSAT is in NP. (d) If a solver deletes some of its learned clauses, its answer "no" can become wrong.
3. *Find the mistake.* "UNSAT is in NP. Every formula that is not satisfiable has a proof log, and a simple program checks the log in a time that is polynomial in the length of the log. So the log is a certificate."
4. Let *K* and *L* be in NP and in coNP. Show that *K* ∪ *L* and *K* ∩ *L* are in NP and in coNP.
5. Show that the set of all graphs that can *not* be colored with three colors is in coNP, and that every language in coNP can be translated into it.
6. The clauses are (1) (¬*a* ∨ *b*), (2) (¬*c* ∨ ¬*b* ∨ *d*), (3) (¬*d* ∨ *e*), (4) (¬*d* ∨ ¬*e* ∨ *f*), (5) (¬*f* ∨ ¬*a* ∨ ¬*e*). The solver guesses *a*, then *g*, then *c*. Find the conflict, the learned clause, and the level to which the solver goes back. What follows there?
7. A search without propagation and without learning tries the variables in a fixed order, and it stops a path as soon as some clause is false. It answers "no" after a tree with *k* nodes. Show that the formula has a refutation with at most *k* clauses.
8. Show with resolution that 2-SAT is in P.
9. Show that a formula in which each clause has *at least one* literal without ¬ is always satisfiable. What does this mean for a formula that is not satisfiable?
10. (After Cook [4].) Suppose that values for *in*[*p*, *q*] put the pigeons 1, ..., *h* + 1 into the holes 1, ..., *h*, without two in the same hole. For *p* ≤ *h* and *q* ≤ *h* − 1, let *in*′[*p*, *q*] be true if *in*[*p*, *q*] is true, or if *in*[*p*, *h*] and *in*[*h* + 1, *q*] are both true. Show that *in*′ puts the pigeons 1, ..., *h* into the holes 1, ..., *h* − 1, without two in the same hole. (By Section 22.6, there are no such values at all. Do not use this. Use only the clauses, so that your steps can become a proof.) How does this help to write a short proof, if new variables are allowed?
11. Give a formula *F* and a clause *K* such that *K* is true for all values that make *F* true, but *K* does *not* follow by propagation from *F*. Is a checker that uses only propagation useless, then?
12. Let *K* follow by propagation from *F*, and let *F* and *K* have *n* variables together. Show that one gets a clause *K*′ with *K*′ ⊆ *K* from *F* with at most *n* resolution steps. Why does Theorem 22.11 then also say something about proof logs?

<details><summary>Answers</summary>

1. The first two clauses give (*x*). The last two give (¬*x*). These two give the empty clause.
2. (a) True: then the complement of each language in NP = P is in P. (b) Unknown. Nobody has proved it, and nobody has refuted it. (c) True, by definition: UNSAT is the complement of SAT. (d) False. The learned clauses follow from the formula. Without some of them, a conflict at level 0 still shows that there is no solution. (But if the solver deletes too much, it may run forever.)
3. A certificate must have a length that is polynomial in the length of the *formula*. The log may be exponentially longer. For the pigeon formulas, every log is (Theorem 22.11 and question 12).
4. NP is closed under union and intersection (Quiz 20, question 4). The complement of *K* ∪ *L* is the intersection of the complements of *K* and *L*, which are both in NP. The complement of *K* ∩ *L* is the union of the two complements.
5. Its complement contains the graphs with a 3-coloring (and words that are not graphs), and is in NP. So the set is in coNP. For a language *L* in coNP, the complement of *L* is in NP and can be translated into 3-COLORING by Theorem 21.2. By step 2 in the proof of Theorem 22.2, *L* can be translated into the complement of 3-COLORING. If the result is not a graph, write the complete graph with four vertices instead: it has no 3-coloring, either.
6. Level 1: *a*, *b* (clause 1). Level 2: *g*. Level 3: *c*, *d* (2), *e* (3), *f* (4), and then clause 5 is false. The analysis: (¬*f* ∨ ¬*a* ∨ ¬*e*); with 4 on *f*: (¬*a* ∨ ¬*d* ∨ ¬*e*); with 3 on *e*: (¬*a* ∨ ¬*d*). Only *d* is from level 3, so this is the learned clause. The solver goes back to level 1. There, ¬*d* is forced, and then clause 2 forces ¬*c*.
7. We show for each node: there is a clause that is false at this node, and that one gets from *F* with at most as many clauses as there are nodes below it and including it. At a leaf, it is a clause of *F*. Let a node ask for *x*, with the clause $`K_1`$ for "true" and $`K_2`$ for "false". If one of them does not contain the variable *x*, it is false already at the node itself: take it. Otherwise, $`K_1`$ contains ¬*x* and $`K_2`$ contains *x*. Resolution on *x* gives a clause that is false at the node. This is one new clause for one node. At the top, no variable has a value, so the false clause is empty.
8. If all clauses have at most two literals, resolution gives a clause with at most 1 + 1 = 2 literals. With *n* variables, there are at most 1 + 2*n* + (2*n*)² such clauses. So one can calculate all clauses that follow by resolution in polynomial time, and look for the empty clause. By Theorem 22.5, this decides 2-SAT.
9. Make all variables true. Then each clause is true. So a formula that is not satisfiable contains a clause in which all literals have ¬. (And in the same way, a clause in which no literal has ¬. The empty clause counts for both.)
10. *Each pigeon has a place.* Pigeon *p* ≤ *h* sits in some hole. If it is a hole *q* ≤ *h* − 1, *in*′[*p*, *q*] is true. If it is hole *h*, look at pigeon *h* + 1. It sits in some hole *q*, and *q* ≠ *h*, because two pigeons do not share a hole. So *in*′[*p*, *q*] is true. *No two in the same hole.* Suppose that *in*′[*p*, *q*] and *in*′[*r*, *q*] are true, with *p* ≠ *r*. If both sat in *q* before, this is not allowed. If *p* sat in *q*, and *r* sat in *h* with *h* + 1 in *q*, then *p* and *h* + 1 shared the hole *q*. If both moved, *p* and *r* shared the hole *h*. All are contradictions. *The proof:* define new variables for *in*′, derive the formula with *h* − 1 holes in a polynomial number of steps, and repeat this until there is one hole and two pigeons. These are *h* − 1 rounds, so the whole proof is polynomial.
11. *F* = (*x* ∨ *y*) ∧ (*x* ∨ ¬*y*) ∧ (¬*x* ∨ *y*) ∧ (¬*x* ∨ ¬*y*), and *K* the empty clause. The checker is not useless. It accepts such a *K* after some clauses in between, and the solver writes exactly these.
12. Run the propagation, and look at the conflict as in Theorem 22.7, but do not stop early: begin with the false clause, and replace the literals by resolution with their reasons, the latest first, until no literal is left whose opposite was *forced*. Each variable is treated at most once, because all new literals are earlier on the trail. So there are at most *n* steps. The rest are literals that were made false at the beginning, so they are in *K*. Now replace each clause of a proof log by its smaller clause, one after the other. (With smaller clauses, the propagation still finds a conflict: they force at least as much.) A log with *m* clauses becomes a refutation with at most *m* × *n* new clauses. The pigeon formula has *n* = *h*(*h* + 1) variables. So if every refutation is exponentially long, every log is, too.

If you missed question 2, 3, 4, or 5, reread Section 22.1; for 1, 7, 8, and 9, 22.2; for 6, 22.4; for 11 and 12, 22.5; and for 10, 22.6.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| complement class coNP | 補類 coNP | conflict | 衝突 |
| resolution | 歸結 | clause learning | 子句學習 |
| refutation | 反駁 | backjump | 回跳 |
| unit propagation | 單元傳播 | pigeonhole principle | 鴿籠原理 |
| trail, decision level | 賦值序列、決策層 | proof log, proof checker | 證明紀錄、證明檢查器 |

## References

1. Martin Davis, George Logemann, and Donald Loveland, "A Machine Program for Theorem-Proving", *Communications of the ACM* 5(7), 1962, pp. 394–397. [doi:10.1145/368273.368557](https://doi.org/10.1145/368273.368557).
2. Matthew W. Moskewicz, Conor F. Madigan, Ying Zhao, Lintao Zhang, and Sharad Malik, "Chaff: Engineering an Efficient SAT Solver", *DAC* 2001, pp. 530–535. [doi:10.1145/378239.379017](https://doi.org/10.1145/378239.379017).
3. Armin Haken, "The Intractability of Resolution", *Theoretical Computer Science* 39, 1985, pp. 297–308. [doi:10.1016/0304-3975(85)90144-6](https://doi.org/10.1016/0304-3975%2885%2990144-6).
4. Stephen A. Cook, "A Short Proof of the Pigeon Hole Principle Using Extended Resolution", *ACM SIGACT News* 8(4), 1976, pp. 28–32. [doi:10.1145/1008335.1008338](https://doi.org/10.1145/1008335.1008338).
5. Jian Ding, Allan Sly, and Nike Sun, "Proof of the Satisfiability Conjecture for Large *k*", *Annals of Mathematics* 196(1), 2022, pp. 1–388. [doi:10.4007/annals.2022.196.1.1](https://doi.org/10.4007/annals.2022.196.1.1).
6. João P. Marques-Silva and Karem A. Sakallah, "GRASP: A Search Algorithm for Propositional Satisfiability", *IEEE Transactions on Computers* 48(5), 1999, pp. 506–521. [doi:10.1109/12.769433](https://doi.org/10.1109/12.769433).
7. SAT Competition 2021, ["Certified UNSAT"](https://satcompetition.github.io/2021/certificates.html). Opened in December 2026.
8. Nathan Wetzler, Marijn J. H. Heule, and Warren A. Hunt Jr., "DRAT-trim: Efficient Checking and Trimming Using Expressive Clausal Proofs", *SAT* 2014, pp. 422–429. [doi:10.1007/978-3-319-09284-3_31](https://doi.org/10.1007/978-3-319-09284-3_31).
9. Marijn J. H. Heule, Oliver Kullmann, and Victor W. Marek, "Solving and Verifying the Boolean Pythagorean Triples Problem via Cube-and-Conquer", *SAT* 2016, pp. 228–245. [doi:10.1007/978-3-319-40970-2_15](https://doi.org/10.1007/978-3-319-40970-2_15).
10. ["libsolv"](https://github.com/openSUSE/libsolv), README. Opened in December 2026.
11. Armin Biere, Marijn Heule, Hans van Maaren, and Toby Walsh (editors), *Handbook of Satisfiability*, 2nd edition, IOS Press, 2021.
12. Michael Sipser, *Introduction to the Theory of Computation*, 3rd edition, Cengage, 2013, Chapters 7 and 8.
13. Dexter C. Kozen, *Theory of Computation*, Springer, 2006.
14. Hadi Katebi, Karem A. Sakallah, and João P. Marques-Silva, "Empirical Study of the Anatomy of Modern SAT Solvers", *SAT* 2011, pp. 343–356. [doi:10.1007/978-3-642-21581-0_27](https://doi.org/10.1007/978-3-642-21581-0_27).
15. Robert Brummayer, Florian Lonsing, and Armin Biere, "Automated Testing and Debugging of SAT and QBF Solvers", *SAT* 2010, pp. 44–57. [doi:10.1007/978-3-642-14186-7_6](https://doi.org/10.1007/978-3-642-14186-7_6).
16. Martin Davis and Hilary Putnam, "A Computing Procedure for Quantification Theory", *Journal of the ACM* 7(3), 1960, pp. 201–215. [doi:10.1145/321033.321034](https://doi.org/10.1145/321033.321034).
17. Niklas Eén and Niklas Sörensson, "An Extensible SAT-solver", *SAT* 2003, Lecture Notes in Computer Science 2919, 2004, pp. 502–518. [doi:10.1007/978-3-540-24605-3_37](https://doi.org/10.1007/978-3-540-24605-3_37).
18. Stephen A. Cook and Robert A. Reckhow, "The Relative Efficiency of Propositional Proof Systems", *Journal of Symbolic Logic* 44(1), 1979, pp. 36–50. [doi:10.2307/2273702](https://doi.org/10.2307/2273702).
