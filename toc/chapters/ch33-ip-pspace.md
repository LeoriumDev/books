# Chapter 33. IP = PSPACE

Imagine a game like chess on an enormous board, with a limit on the number of moves. A computer with unlimited power has calculated for a thousand years, and now it says: "The first player can always win." Do you believe it? You cannot check all games. You cannot even read the winning plan, because it has an answer for each of the opponent's moves, move after move. Written down in the obvious way, such a plan can be longer than all books of the world.

And still, you can be convinced. You ask many short questions, with some random numbers in them, and calculate a little after each answer. If the first player can *not* always win, the computer fails, with a probability as close to 1 as you like, however clever it is.

This is the message of a theorem by Adi Shamir from the end of 1989: IP = PSPACE. Interactive proofs are exactly as strong as polynomial memory. In this chapter, we prove both directions completely.

By the end of the chapter you should be able to:

- calculate the best chances of a cheating prover, for a small verifier;
- turn "for all" and "there is" into arithmetic, and say what goes wrong at first;
- repair this with an operator that makes polynomials linear;
- run the protocol for quantified formulas, and prove that it is sound;
- say what follows for games, for complements, and for proofs that relativize.

You need Chapters 25 and 32. Section 33.5 also mentions results of Chapters 26 and 28, and question 11 of the quiz uses P/poly from Chapter 30.

## 33.1 How strong is the best prover?

We begin with the easier direction: *every language with an interactive proof can be decided with polynomial memory*. The idea is to calculate, for a word *w*, how often the best possible prover wins.

This is like a game between two players. The prover chooses its messages, and wants to win. The other player is chance: it chooses the coins of the verifier.

Take a tiny example. The verifier tosses two coins and gets *r* = 00, 01, 10, or 11. It asks *q* = 1 if both coins are 1, and *q* = 0 otherwise. The prover answers with a bit *a*. The verifier accepts if *a* is equal to the *first* coin. How often can a prover win?

<figure>
<img src="../figures/fig33-1.svg" width="680" alt="The verifier's question 0 leaves the lists 00, 01, 10; question 1 leaves 11. Accepted lists: question 0 answer 0: 2, question 0 answer 1: 1, question 1 answer 0: 0, question 1 answer 1: 1. Best sum: 3 of 4.">
<figcaption><b>Figure 33.1</b> The tree of all conversations. Each box contains the coin lists <i>r</i> that are still possible. At the bottom, we count the lists that accept. Where the prover moves, we take the larger number. Where the verifier moves, we add. The best prover answers 0 to the question 0, and 1 to the question 1, and wins for 3 of 4 lists.</figcaption>
</figure>

Note why one must *add* at the verifier's moves, and take the maximum at the prover's moves. The prover does not know *r*. It knows only the messages. So it must give *one* answer for all lists *r* that look the same to it.

<div class="thm" id="thm-33-1" data-status="proved" data-uses="25.1 32.2">

**Theorem 33.1 (the easy direction).** IP ⊆ PSPACE.

</div>
<div class="proof">

*Idea.* Go through the tree of Figure 33.1 with a recursion, and use the memory again and again.

1. Let *V* be an interactive proof for *L*. As we said after Definition 32.2, we may replace each choice of a number by coins, with a tiny additional error. (If the verifier chooses at most *t* numbers, it tries at most 100 + log *t* times for each. Then the probability that some choice fails is less than $`2^{-100}`$ in all. In this case, it rejects.) So *V* accepts words in *L* with a probability of at least 0.6 for some prover, and other words with a probability of at most 0.4 for each prover. (Any two numbers on the two sides of 1/2 will do.)
2. Let *w* be a word with *n* letters. *V* runs for at most *T* steps, where *T* is a polynomial in *n*. So we may assume that it tosses exactly *T* coins at the beginning, and that there are exactly *T* messages of the verifier and *T* of the prover, one after the other. Unused messages are empty. In *T* steps, *V* writes and reads at most *T* letters of each message, from the beginning. We count only these letters. So each message has at most *T* letters.
3. A **history** is a list of messages, as they could stand at the beginning of a conversation. A list of coins *r* is **possible** for a history *h* if *V*, with the coins *r* and with the prover's messages from *h*, sends exactly the verifier's messages in *h*.
4. For each history *h*, we define a number *M*(*h*).

    - If *h* is complete, *M*(*h*) is the number of all *r* that are possible for *h* and for which *V* accepts at the end.
    - If the verifier has the next move, *M*(*h*) is the sum of *M*(*h*, *q*) over all messages *q*.
    - If the prover has the next move, *M*(*h*) is the largest of the numbers *M*(*h*, *a*) for all messages *a*.

5. *Claim: M(h) is the largest number of lists r that are possible for h and accepted, among all provers, if the conversation goes on from h.* We go backward from the complete histories. For those, the claim is the definition. At a move of the verifier, each possible *r* leads to exactly one message *q*. After different messages, the prover can use different plans that have nothing to do with each other. So the best numbers add up. At a move of the prover, it must choose one message *a* for all possible *r*, because it sees only *h*. So the best one counts.
6. So for the empty history, *M* divided by $`2^T`$ is the probability with which the best prover makes *V* accept *w*. *w* is in *L* if and only if this is more than 1/2.
7. *The memory.* A recursion calculates *M*. It has 2*T* levels. On each level, it stores the message that it tries now (*T* letters) and one number that is at most $`2^T`$ (the sum or the maximum so far). For a complete history, it goes through all $`2^T`$ lists *r*, one after the other, simulates *V*, and counts. All together, this is a polynomial in *n*. The *time* is exponential, but we do not care.

</div>

The proof shows more than we wanted. Look at step 4 again: a prover that calculates the numbers *M* always finds a best answer. So for *each* interactive proof whose verifier tosses only coins, there is a best prover that needs only polynomial memory. "Unlimited power" sounds like magic, but the prover never needs more than PSPACE.

### Check yourself

1. In the example, the verifier shows its first coin to the prover. What is the best chance now?
2. Why does the proof *not* show IP ⊆ P?
3. Step 2 uses that *V* reads messages from the beginning. Why is this important?

<details><summary>Answers</summary>

1. 4 of 4. The history then contains the first coin, and the prover repeats it.
2. The tree has exponentially many nodes. We go through all of them. Only the memory stays small.
3. If *V* could jump to any place in a message with $`2^n`$ letters, the message could not be shortened to *T* letters, and a level of the recursion would need exponential memory.

</details>

## 33.2 The first idea, and its problem

Now the hard direction. TQBF, the set of all true quantified formulas, is PSPACE-complete (Theorem 25.7). So we need an interactive proof for TQBF. Take an example with two variables:

```math
\forall x\ \exists y:\ (x \lor y) \land (\lnot x \lor \lnot y)
```

It says "for each *x*, there is a *y* that is different from *x*". This is true. With the two quantifiers in the other order, it is false.

In Chapter 32, we turned formulas into polynomials: "not *a*" becomes 1 − *a*, "*a* and *b*" becomes *ab*, and "*a* or *b*" becomes 1 − (1 − *a*)(1 − *b*). A quantifier is only an "and" or an "or" of two cases. For a polynomial *f* and a variable *x*, we write *f*(*x*=0) for the polynomial that one gets if one puts in 0 for *x*. Then

- "for all *x*" becomes $`\mathsf{A}_x f = f(x{=}0) \times f(x{=}1)`$,
- "there is an *x*" becomes $`\mathsf{E}_x f = 1 - (1 - f(x{=}0))(1 - f(x{=}1))`$.

If *f* has only the values 0 and 1, this is exactly right. In the example, *g* = (1 − (1 − *x*)(1 − *y*))(1 − *xy*). Then $`\mathsf{E}_y g`$ = 1 − (1 − *x*)(1 − (1 − *x*)) = 1 − *x* + *x*². For *x* = 0 and for *x* = 1, this is 1. So $`\mathsf{A}_x\mathsf{E}_y g`$ = 1, and the formula is true.

So here is a plan: remove one quantifier after the other, as we removed one sum after the other in the sum-check protocol. In each round, the prover sends a polynomial in one variable.

**The problem.** A product of two polynomials has the *sum* of their degrees. So each quantifier can double the degree in *all* variables that are still free. After 10 quantifiers, a degree of 1 can become 1,024. After 100 quantifiers, the prover could have to send a polynomial with more than $`2^{100}`$ coefficients. The verifier cannot even read it.

<figure>
<img src="../figures/fig33-2.svg" width="680" alt="Degree 2^k after k quantifiers without the operator L: 1, 2, 4, 8, 16, 32, 64, 128, 256, 512, 1024. With it at most 2.">
<figcaption><b>Figure 33.2</b> The largest possible degree in <i>x</i>₁ after a number of quantifiers, if it is 1 at the beginning and we do nothing against it. The scale is logarithmic. With the operator of the next section, the degree never gets larger than 2.</figcaption>
</figure>

(With sums in the place of products, this does not happen: the degree of a sum is not larger than the degrees of its parts. This is why the protocol of Chapter 32 was so simple.)

**The rescue.** We need the polynomials only for the values 0 and 1. For these values, *x*² = *x*, and *x*³ = *x*. So we may replace *f* by another polynomial, if it has the same values for *x* = 0 and *x* = 1. The simplest one is a line:

```math
\mathsf{L}_x f = (1 - x) \times f(x{=}0) + x \times f(x{=}1).
```

It has degree at most 1 in *x*, and it agrees with *f* for *x* = 0 and *x* = 1. We say that $`\mathsf{L}_x`$ makes *f* **linear** in *x*.

<figure>
<img src="../figures/fig33-3.svg" width="680" alt="f modulo 11: [1, 1, 7, 3, 6, 0, 2, 7, 10, 6, 1]. The line: [1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1]. Equal at x = [0, 1, 10].">
<figcaption><b>Figure 33.3</b> The polynomial <i>f</i> = 1 − <i>x</i> + <i>x</i>³ modulo 11 (circles) and the line L<sub>x</sub> <i>f</i> (squares). For <i>x</i> = 0 and <i>x</i> = 1, both have the value 1, and this is all that a quantifier looks at. At nearly all other places, they differ.</figcaption>
</figure>

### Check yourself

1. Let *f* = *x*²*y* + *x* + 1. Calculate $`\mathsf{L}_x f`$, and then $`\mathsf{A}_x f`$.
2. Is $`\mathsf{A}_x \mathsf{L}_x f = \mathsf{A}_x f`$ for each *f*?
3. A friend wants to use *f*(*x*=0) + *f*(*x*=1) for "there is an *x*", as in sum-check. For true formulas with 100 quantifiers ∃ and ∀, how large can the value become?

<details><summary>Answers</summary>

1. *f*(*x*=0) = 1, and *f*(*x*=1) = *y* + 2. So $`\mathsf{L}_x f`$ = (1 − *x*) + *x*(*y* + 2) = *xy* + *x* + 1. And $`\mathsf{A}_x f`$ = *y* + 2.
2. Yes. $`\mathsf{A}_x`$ uses only the values for *x* = 0 and *x* = 1, and they are the same.
3. A value 2 can be squared by each ∀. So one ∃ inside *k* quantifiers ∀ can give the value $`2^{2^k}`$. With 100 quantifiers, this can be $`2^{2^{99}}`$. Such numbers could be handled modulo a well-chosen prime, but our "or" avoids this trouble: all values are 0 or 1.

</details>

## 33.3 The list of operators

Let $`Q_1x_1\, Q_2x_2 \cdots Q_nx_n\ φ`$ be a quantified formula, and let *g* be the polynomial of φ. We put operators $`\mathsf{L}`$ after each quantifier, for *all variables that are free there*:

```math
\mathsf{Q}_1\ \mathsf{L}_1\quad \mathsf{Q}_2\ \mathsf{L}_1\mathsf{L}_2\quad \mathsf{Q}_3\ \mathsf{L}_1\mathsf{L}_2\mathsf{L}_3\quad \cdots\quad \mathsf{Q}_n\ \mathsf{L}_1\mathsf{L}_2 \cdots \mathsf{L}_n\quad g .
```

Here $`\mathsf{Q}_i`$ is $`\mathsf{A}_{x_i}`$ or $`\mathsf{E}_{x_i}`$, and $`\mathsf{L}_i`$ is $`\mathsf{L}_{x_i}`$. The operators are applied from right to left: first $`\mathsf{L}_n`$ to *g*, and at the end $`\mathsf{Q}_1`$. One can see the plan: *before* a quantifier doubles the degrees, they have been pressed down to 1.

<div class="thm" id="thm-33-2" data-status="definition" data-uses="27.8 32.7">

**Definition 33.2 (the polynomials of a quantified formula).** Let *p* be a prime. The polynomial *g* of φ is built from the variables with "not *a*" = 1 − *a*, "*a* and *b*" = *ab*, and "*a* or *b*" = 1 − (1 − *a*)(1 − *b*), modulo *p*. Let $`O_1, O_2, \dots, O_K`$ be the list of operators above, from left to right. There are *K* = *n* + *n*(*n* + 1)/2 of them. Let $`f_K`$ = *g*, and let $`f_{j-1} = O_j f_j`$ for *j* = *K*, ..., 1.

</div>

The **free variables** of $`f_j`$ are the variables whose quantifiers stand among $`O_1, \dots, O_j`$, that is, the ones that are not removed yet. (We count them also if they do not appear in $`f_j`$, for example because they do not appear in φ.) So $`f_0`$ has no free variable any more. It is a number.

<div class="thm" id="thm-33-3" data-status="proved" data-uses="32.7 33.2">

**Lemma 33.3 (right values and small degrees).** Let *N* ≥ 2 be at least the length of the quantified formula.

(a) Let $`x_1, \dots, x_i`$ be the free variables of $`f_j`$. If one gives each of them the value 0 or 1, then $`f_j`$ has the value 1 if the statement $`Q_{i+1}x_{i+1} \cdots Q_nx_n\ φ`$ is true for these values, and 0 if it is false. In particular, $`f_0`$ is 1 if the whole formula is true, and 0 if not.

(b) Let $`O_j`$ be an operator for the variable *x*. Then $`f_j`$ has degree at most *N* in *x*. If $`O_j`$ is not one of the last *n* operators, the degree is at most 2.

</div>
<div class="proof">

1. *(a)* For $`f_K`$ = *g*, this is true because the three rules of Definition 33.2 are right for the values 0 and 1. Now go from $`f_j`$ to $`f_{j-1}`$. If $`O_j`$ is $`\mathsf{L}_x`$, the values for *x* = 0 and *x* = 1 do not change, and *x* stays free. If $`O_j`$ is a quantifier for *x*, then *f*(*x*=0) and *f*(*x*=1) are 0 or 1. Their product is 1 exactly if both are 1. And 1 − (1 − *a*)(1 − *b*) is 1 exactly if at least one is 1. This is the meaning of ∀ and ∃.
2. *(b)* In each variable, the degree of *g* is at most the number of places in φ where this variable stands: "not" does not make the degree larger, and "and" and "or" add the degrees of the two parts, at most. So the degree is at most *N*.
3. The operator $`\mathsf{L}_x`$ makes the degree in *x* at most 1. In any other variable, it does not make the degree larger: the result is a sum of two polynomials, each multiplied by something that contains only *x*.
4. The last *n* operators are $`\mathsf{L}_1, \dots, \mathsf{L}_n`$. So by steps 2 and 3, each $`f_j`$ in this last block has degree at most *N* in each variable.
5. Look at a quantifier $`\mathsf{Q}_i`$. It is applied to a polynomial that has just been made linear in $`x_1, \dots, x_i`$. So here the degree in $`x_i`$ is at most 1. The result is, up to constants, a sum of products of two such polynomials. So it has degree at most 2 in each of $`x_1, \dots, x_{i-1}`$. By step 3, this stays true for the operators $`\mathsf{L}_1, \dots, \mathsf{L}_{i-1}`$ that stand to the left of $`\mathsf{Q}_i`$.

</div>

<figure>
<img src="../figures/fig33-4.svg" width="680" alt="Operators from left to right: A1 L1 E2 L1 L2 A3 L1 L2 L3. Degrees of f_j in x1, x2, x3: (0, 0, 0); (1, 0, 0); (2, 0, 0); (1, 1, 0); (2, 1, 0); (2, 2, 0); (1, 1, 1); (5, 1, 1); (5, 5, 1); (5, 5, 5)">
<figcaption><b>Figure 33.4</b> The 9 operators for a formula with 3 variables and 5 clauses, ∀<i>x</i>₁ ∃<i>x</i>₂ ∀<i>x</i>₃. The numbers below are the largest possible degrees in the free variables before an operator is applied (read from right to left). An L presses one of them down to 1. A quantifier removes one variable and doubles the others.</figcaption>
</figure>

### Check yourself

1. How many operators are there for *n* = 10?
2. Can one leave out the last block $`\mathsf{L}_1 \cdots \mathsf{L}_n`$ directly before *g*?
3. Does the order of the operators $`\mathsf{L}`$ inside a block matter?

<details><summary>Answers</summary>

1. 10 + 55 = 65.
2. Then the degree of *g*, up to *N*, could be doubled by $`\mathsf{Q}_n`$ to 2*N*. The next block would press it down again. So this also works, with other numbers. (But if one leaves out *every* block, it does not work.)
3. No. $`\mathsf{L}_x\mathsf{L}_yf`$ and $`\mathsf{L}_y\mathsf{L}_xf`$ are both the only polynomial with degree at most 1 in *x* and *y* that has the right values at the four corners.

</details>

## 33.4 The protocol

The protocol removes the operators from left to right. At each moment, the verifier has a **claim**: "$`f_j`$ has the value *c* at the point *a*." The point gives a value to each free variable of $`f_j`$. At the beginning, the claim is "$`f_0`$ is 1". There are no free variables yet.

In round *j* = 1, ..., *K*, let *x* be the variable of $`O_j`$.

1. The prover sends a polynomial *s*(*X*) of degree at most *D*, where *D* is the bound from Lemma 33.3(b) (2 or *N*). If it is honest, this is $`f_j`$ with the values of *a* for all free variables *except x*, for which it leaves *X* open. As in Chapter 32, the message is the list of the values *s*(0), ..., *s*(*D*). The prime *p* is larger than *D*, so they determine *s*, and the verifier can calculate *s*(*r*) for any *r* (Theorem 27.9). It reads only *D* + 1 numbers, and rejects if one of them is not from 0 to *p* − 1.
2. The verifier does with *s* what $`O_j`$ does, and compares:

    - for $`\mathsf{A}_x`$: is *s*(0) × *s*(1) = *c*?
    - for $`\mathsf{E}_x`$: is 1 − (1 − *s*(0))(1 − *s*(1)) = *c*?
    - for $`\mathsf{L}_x`$: is (1 − *b*) × *s*(0) + *b* × *s*(1) = *c*, where *b* is the value of *x* in the point *a*?

    If not, it rejects.

3. The verifier chooses *r* uniformly from 0 to *p* − 1, and sends it. In the point, *x* now gets the value *r* (for $`\mathsf{L}_x`$, the new value replaces *b*). The new claim is "$`f_j`$ has the value *s*(*r*) at this point."

After round *K*, the claim is about *g*. The verifier calculates *g* at the point itself, and accepts if the value is right.

Here is a complete run for our example, ∀*x* ∃*y*, modulo 101. "Truth" is the true value of $`f_{j-1}`$ at the point. (The verifier does not know it.) The list of operators is $`\mathsf{A}_x\, \mathsf{L}_x\, \mathsf{E}_y\, \mathsf{L}_x\, \mathsf{L}_y`$. All degrees are at most 2 here, so three values are enough in each message. (The prime 101 is only an example. The theorem below needs a larger one.)

```text
claim: the formula is true, modulo 101
round 1, remove Ax, point (0, 0), claim 1, truth 1
   message, values at 0, 1, 2: 1 1 1
round 2, remove Lx, point (29, 0), claim 1, truth 1
   message, values at 0, 1, 2: 1 1 3
round 3, remove Ey, point (14, 0), claim 82, truth 82
   message, values at 0, 1, 2: 14 88 61
round 4, remove Lx, point (14, 33), claim 32, truth 32
   message, values at 0, 1, 2: 33 69 4
round 5, remove Ly, point (83, 33), claim 92, truth 92
   message, values at 0, 1, 2: 83 19 33
last check passes: ACCEPT

```

Look at round 2. The operator is $`\mathsf{L}_x`$, and *x* has the value 29. The prover sends 1 − *X* + *X*², with the values 1, 1, 3. The verifier checks (1 − 29) × 1 + 29 × 1 = 1. Then it chooses a *new* value for *x*, 14.

The next run is for the false formula ∃*x* ∀*y*, with the claim "true". The prover changes *s*(1) in each round, so that the check passes. But now the claims are false, and the last check finds it:

```text
claim: the formula is true, modulo 101
round 1, remove Ex, point (0, 0), claim 1, truth 0
   message, values at 0, 1, 2: 0 1 0
round 2, remove Lx, point (29, 0), claim 25, truth 0
   message, values at 0, 1, 2: 0 74 99
round 3, remove Ay, point (14, 0), claim 11, truth 20
   message, values at 0, 1, 2: 14 8 61
round 4, remove Lx, point (14, 33), claim 62, truth 32
   message, values at 0, 1, 2: 33 100 4
round 5, remove Ly, point (83, 33), claim 42, truth 92
   message, values at 0, 1, 2: 83 94 33
last check fails: REJECT

```

<figure>
<img src="../figures/fig33-5.svg" width="680" alt="Claims and truths of the two runs in the text.">
<figcaption><b>Figure 33.5</b> Claim and truth in the two runs. In the upper one, they are equal in each round. In the lower one, they begin with 1 and 0, and stay different to the end. The liar can win only if they become equal by chance. (Each pair stands before a round. The last check compares the pair after round 5.)</figcaption>
</figure>

<div class="thm" id="thm-33-4" data-status="proved" data-uses="27.2 32.2 32.5 32.8 33.3">

**Theorem 33.4 (a protocol for quantified formulas).** Let *N* be the length of the formula, *K* the number of its operators, and *p* the smallest prime > 6*N*³. With this *p*, the protocol shows that TQBF is in IP. The verifier sends nothing but its random numbers, and if the formula is true, the honest prover is always accepted.

For a false formula, each prover makes the verifier accept with a probability of at most *KN*/*p*.

</div>
<div class="proof">

1. *The prime.* A word that is not a quantified formula is rejected at once. Otherwise, let *N* be its length. (It is at least 2.) The verifier takes the smallest prime *p* > 6*N*³. By Theorem 32.8, *p* < 12*N*³. So *p* is only a polynomial in *N*, and the verifier can find it by trying all divisors. Because *n* ≤ *N* and *N* ≥ 2, we have *K* = *n* + *n*(*n* + 1)/2 ≤ *N*²/2 + 3*N*/2 ≤ 2*N*². So *KN*/*p* < 2*N*³/(6*N*³) = 1/3.
2. *The time.* There are *K* rounds with at most *N* + 1 numbers in each message. *g* is calculated once, step by step as the formula is built. All this needs polynomial time.
3. *Completeness.* Let the formula be true. Then $`f_0`$ = 1 by Lemma 33.3(a), so the first claim is true. If a claim about $`f_{j-1}`$ is true, then the honest message *s* passes the check, because $`f_{j-1} = O_jf_j`$. And the new claim about $`f_j`$ is true for each *r*, by the definition of *s*. So the last claim about *g* is true, and the verifier accepts. The honest message is allowed: its degree is small enough by Lemma 33.3(b).
4. *Soundness.* Let the formula be false. Then $`f_0`$ = 0, and the first claim is false. If the verifier accepts, the last claim is true. So there is a round *j* in which a false claim about $`f_{j-1}`$ is followed by a true claim about $`f_j`$.
5. Look at one round *j*, and fix everything that happened before its random number. Let the claim about $`f_{j-1}`$ be false, and let *h* be the honest message. If *s* = *h*, the check fails, because $`O_j`$ makes of *h* the *true* value of $`f_{j-1}`$ and not the claimed one. So if the check passes, *s* and *h* are different polynomials.
6. Both have degree at most *D* ≤ *N*. By Lemma 32.5, *s*(*r*) = *h*(*r*) for at most *N* of the *p* numbers *r*. The new claim is true only if *s*(*r*) = *h*(*r*). So the round makes a false claim true with a probability of at most *N*/*p*.
7. By the union bound, this happens in at least one of the *K* rounds with a probability of at most *KN*/*p*, and by step 1, this is less than 1/3.

</div>

<div class="thm" id="thm-33-5" data-status="proved" data-uses="20.4 25.7 32.2 33.1 33.4">

**Theorem 33.5 (Shamir).** IP = PSPACE.

</div>
<div class="proof">

1. IP ⊆ PSPACE is Theorem 33.1.
2. Let *L* be in PSPACE. By Theorem 25.7, there is a fast translation *f* from *L* into TQBF. The verifier for *L* calculates *f*(*w*), and then runs the protocol of Theorem 33.4 with *f*(*w*). It needs polynomial time in the length of *w*, because *f*(*w*) has polynomial length.
3. If *w* is in *L*, *f*(*w*) is true, and the honest prover convinces the verifier. If not, *f*(*w*) is false, and each prover fails with a probability of at least 2/3.

</div>

### Check yourself

1. In the first run, round 3 removes $`\mathsf{E}_y`$. The message begins with 14 and 88. Check the verifier's calculation.
2. In round 1, a cheating prover claims that a false formula ∀*x* ... is true. Both honest values *s*(0) and *s*(1) are 0. What must the liar change?
3. Why does the verifier choose a new value for *x* in each round with $`\mathsf{L}_x`$? Could it keep the old one?

<details><summary>Answers</summary>

1. 1 − (1 − 14)(1 − 88) = 1 − (−13)(−87) = 1 − 1131 = −1130, and this is 82 modulo 101 (−1130 + 12 × 101 = 82). This is the claim.
2. Both values, because 0 × *s*(1) is never 1.
3. The claim that is left is about $`f_j`$, whose degree in *x* can be larger than 1. If the verifier kept *b*, the prover would know the point *before* it sends *s*. Then it could send a false *s* with the true value at *b*, whenever the degree allows this, and the lie would be gone.

</details>

## 33.5 What the theorem says

**About games.** Many board games, on boards of any size, become questions in PSPACE if the number of moves is limited by a polynomial (Section 25.4). So "the first player can always win" can be proved in a conversation. The obvious written proof is a whole tree of answers, and nobody knows a short one. The conversation does not go through the game at all. It asks about points that have no meaning in the game, such as "*x* = 29".

**About complements and other properties.** The definition of IP is not symmetric. But the theorem gives us several facts for free:

<div class="thm" id="thm-33-6" data-status="proved" data-uses="25.1 33.1 33.2 33.4 33.5">

**Theorem 33.6 (what follows).** (a) If *L* is in IP, then the complement of *L* is in IP.

(b) Each language in IP has an interactive proof with public coins in which the honest prover is always accepted if the claim is true.

(c) In this proof, the honest prover needs only polynomial memory.

</div>
<div class="proof">

1. *(a)* PSPACE has this property: a deterministic machine that always stops can exchange *yes* and *no*.
2. *(b)* Let *L* be in IP. Then *L* is in PSPACE. The protocol in the proof of Theorem 33.5 has both properties, by Theorem 33.4.
3. *(c)* An honest message consists of values of $`f_j`$ at some points. A recursion as in Definition 33.2 finds each of them: for $`f_{j-1}`$, calculate $`f_j`$ at two points, one after the other, and combine them. There are at most *K* levels, and each stores a few numbers modulo *p*.

</div>

Try to prove (a) or (b) directly from the definition. It is not easy at all. This happens often in this field: a theorem says that two very different things are the same, and then each side learns from the other.

**About open questions.** We know NP ⊆ PSPACE = IP, but nobody can prove NP ≠ PSPACE. So nobody can prove that coins and questions together are stronger than certificates! If IP = NP, then NP = PSPACE, and the whole polynomial hierarchy is NP. Nearly nobody believes this.

<figure>
<img src="../figures/fig33-6.svg" width="680" alt="Classes as nested boxes: P inside NP and coNP, both inside the hierarchy PH, inside IP = PSPACE, inside EXP. BPP contains P and lies inside PH.">
<figcaption><b>Figure 33.6</b> What is known about the place of IP. A box inside another one means "is a part of". Nobody has proved that any two of the boxes from P to PSPACE are different, and also not PSPACE and EXP. Only P ≠ EXP is proved (Chapter 19). The picture shows BPP partly outside of NP and coNP, because nobody knows whether it is inside.</figcaption>
</figure>

**About proof methods.** In Chapter 26, we saw that most proofs about machines still work if all machines get the same help. They *relativize*. In 1988, before the breakthrough, Lance Fortnow and Michael Sipser had found a help for which even coNP does not have interactive proofs [4]. So many people thought that one could not expect much from IP. The proof of Theorem 33.5 does not relativize. Where does it break? In the last step of the protocol: the verifier calculates *g* at a point such as (83, 33). A formula can be calculated with such values. An arbitrary help, which knows only the answers for words of 0 and 1, cannot. (The theorem about the help was no contradiction. It only says that another kind of proof was needed, and this was arithmetic.)

<div class="thm" id="thm-33-7" data-status="cited" data-uses="14.9 33.5">

**Theorem 33.7 (Chang, Chor, Goldreich, Hartmanis, Håstad, Ranjan, and Rohatgi, 1994).** Choose a language *K* at random: each word is in *K* or not, by a fair coin. With probability 1, the classes IP and PSPACE for machines with help from *K* are *different* [5].

</div>

(In IP with help, the verifier may ask questions about *K*. In PSPACE with help, the questions have at most polynomial length.) So a random help gives the *wrong* picture here. In 1981, Charles Bennett and John Gill had proposed that "true for nearly all helps" could mean "true". Other counterexamples were known before. This one is about two natural classes.

### Check yourself

1. Is there an interactive proof that two regular expressions describe the same language?
2. Our honest prover for TQBF needs exponential time, and nobody knows one with polynomial time. Does this mean that the theorem is worth nothing in practice?

<details><summary>Answers</summary>

1. Yes. A nondeterministic machine guesses a word on which the two differ, letter by letter. It keeps only two sets of states, as for ALL-WORDS in Theorem 25.12, and a counter, so that it stops. So by Savitch's theorem, the question "do they differ?" is in PSPACE. PSPACE is closed under complement, and PSPACE = IP.
2. Not nothing, as the next section shows. But a prover that needs $`2^n`$ steps is useful only for small *n*, or if it does not do much more work than a solver that has to solve the problem anyway.

</details>

## From idea to use

**The idea.** After the protocol of Lund, Fortnow, Karloff, and Nisan (Chapter 32), Shamir proved IP = PSPACE at the end of December 1989 [1]. It was presented in 1990, and the paper appeared in 1992. Alexander Shen found the simpler proof with the operator $`\mathsf{L}`$, which we have used. It has three pages, in the same issue of the journal [2].

**From theory to theory.** The two papers changed the whole field. In the next years, the same methods gave MIP = NEXP (Theorem 32.12), and then the PCP theorem (Chapter 34), which explains why some problems are hard even to *approximate*.

**A tool in 2023.** For more than 30 years, IP = PSPACE was a beautiful theorem whose protocols were not used in practice. The honest prover, written directly as in our lab, is much too slow. In 2023, Eszter Couillard, Philipp Czerner, Javier Esparza, and Rupak Majumdar published a prover that is built into a real solver for quantified formulas [3]. The solver works with a compact data structure for functions, called *binary decision diagrams*. While it solves the problem, it prepares the answers for the verifier, with an amount of additional work that is proportional to the work of the solver. The authors report that their tool can compete with other solvers in some experiments, and that the verifier needs nearly no time. This is a research tool, not a product.

Why would one want this? Solvers have bugs. For SAT, there are proof files (Chapter 22). For quantified formulas, such files can be much larger. The length of a conversation is always at most a polynomial.

**In proof systems for computations.** Two ideas of this chapter are used in the systems that Chapter 32 described. The first one is the *line through the values at 0 and 1*, in many variables at the same time. (It is called the *multilinear extension*.) The second one is to replace a claim about one point by a claim about a new random point.

**What is not used.** We know of no product that runs the protocol for quantified formulas. The proof systems in use check *circuits* or programs with a known, moderate running time, where the honest prover is fast. The full strength of PSPACE is not needed there.

## Summary

- The best prover against a verifier can be calculated: add at the verifier's moves, and take the maximum at the prover's moves. This needs only polynomial memory. So IP ⊆ PSPACE.
- ∀ becomes a product, and ∃ becomes 1 − (1 − *a*)(1 − *b*). Each of them can double the degrees.
- The operator $`\mathsf{L}_x`$ replaces a polynomial by a line with the same values for 0 and 1. With it, all degrees stay small.
- The protocol removes one operator in each round. The verifier checks the operator, and moves the claim to a new random point. A false claim becomes true with a probability of at most *KN*/*p*.
- TQBF is PSPACE-complete, so IP = PSPACE.
- It follows that IP is closed under complement, and that public coins and perfect completeness are enough.
- The proof does not relativize.

This chapter leaves out Shamir's original proof, the number of rounds that is necessary (with a constant number of rounds, one stays inside the second level of the hierarchy), and the class QIP of interactive proofs with quantum computers, which is also equal to PSPACE (Jain, Ji, Upadhyay, and Watrous, 2009 [6]).

## Lab 33: The protocol for quantified formulas

**Goal.** Calculate the best prover for small verifiers, and run the protocol of Theorem 33.4. **Time:** about 4 hours. You can stop after each part. **Files:** [lab-33.zip](https://leorium.com/toc/downloads/lab-33.zip). Unpack it, and open a terminal in its folder.

```bash
sh run.sh
```

The file `field.c` is the same as in Lab 32.

**Part 1. Predictions (10 minutes).** Fill in `predict.h`.

**Part 2. The best prover (75 minutes).** Write `best`, as in the proof of Theorem 33.1. *Hint:* a recursion with the set of the coin lists that are still possible.

**Part 3. The operators (60 minutes).** Write `operators`, `g`, and `value`. Two short functions are enough for the last two: `value` is only Definition 33.2 as a recursion.

**Part 4. The protocol (90 minutes).** Write `honest` and `verify`. The test uses provers that lie only until a certain round, for every round.

You can watch a run with your own functions. The first word chooses the quantifiers, and the number, if you give it, chooses other random numbers:

```bash
build/play EA 7
```

**Questions to answer afterward.** (a) The test measures how often a liar wins modulo 11. The proof of Theorem 33.4 (steps 5 to 7) allows at most *K* × *d*/*p* = 5 × 2/11 = 10/11, where *d* is the largest degree of a message. But the measured number is much smaller. Name some reasons. (b) `honest` calls `value`, and each operator doubles the work. How many times is *g* calculated for the first message with *n* = 4? What about *n* = 10? (c) Which parts of `verify` are different from the one in Lab 32?

<details><summary>Solution and answers (open after trying)</summary>

```c
/* possible[r] = 1: with the coins r, the verifier has sent exactly the questions that the prover has seen so far. */
static int most(const Verifier *v, int i, unsigned answers, const char *possible) {
    const unsigned all = 1u << v->coins; int total = 0;
    if (i == v->rounds) { for (unsigned r = 0; r < all; r++) total += possible[r] && v->accept(r, answers); return total; }
    for (int q = 0; q < 4; q++) {                                     /* the verifier's move: add up */
        char still[256]; int any = 0;
        for (unsigned r = 0; r < all; r++) any |= still[r] = possible[r] && v->ask(r, i, answers) == q;
        if (!any) continue;
        const int no = most(v, i + 1, answers, still), yes = most(v, i + 1, answers | 1u << i, still);
        total += yes > no ? yes : no;                                 /* the prover's move: take the better one */
    }
    return total;
}
int best(const Verifier *v) {
    char possible[256]; for (int r = 0; r < 256; r++) possible[r] = 1;
    return most(v, 0, 0, possible);
}
```

```c
int operators(const Qbf *f, Op *op) {
    int k = 0;
    for (int i = 0; i < f->n; i++) { op[k++] = (Op){ f->q[i], i }; for (int j = 0; j <= i; j++) op[k++] = (Op){ 'L', j }; }
    return k;
}
num g(const Qbf *f, const num *x) {
    num product = 1;
    for (int c = 0; c < f->m; c++) {
        num all_false = 1;
        for (int t = 0; t < 3; t++) { const int l = f->lit[c][t]; if (l) all_false = mul(all_false, l > 0 ? sub(1, x[l - 1]) : x[-l - 1]); }
        product = mul(product, sub(1, all_false));
    }
    return product;
}
/* What an operator makes of the values a at 0 and b at 1. r is the value of the variable (only for L). */
static num apply(char kind, num a, num b, num r) {
    if (kind == 'A') return mul(a, b);
    if (kind == 'E') return sub(1, mul(sub(1, a), sub(1, b)));
    return add(mul(sub(1, r), a), mul(r, b));
}
num value(const Qbf *f, const Op *op, int k, int j, num *x) {
    if (j == k) return g(f, x);
    const int i = op[j].x; const num old = x[i];
    x[i] = 0; const num a = value(f, op, k, j + 1, x);
    x[i] = 1; const num b = value(f, op, k, j + 1, x);
    x[i] = old; return apply(op[j].kind, a, b, old);
}
```

```c
static int degree(const Qbf *f) { return f->m > 2 ? f->m : 2; }
void honest(const Qbf *f, const Op *op, int k, int j, const num *x, num, num *s) {
    num y[MAXN]; for (int i = 0; i < f->n; i++) y[i] = x[i];
    for (int t = 0; t <= degree(f); t++) { y[op[j].x] = (num)t; s[t] = value(f, op, k, j + 1, y); }
}
int verify(const Qbf *f, num claim, Prover *prover) {
    Op op[MAXOPS]; const int k = operators(f, op), d = degree(f);
    num x[MAXN] = { 0 }, s[MAXM + 1];
    for (int j = 0; j < k; j++) {
        const int i = op[j].x;
        prover(f, op, k, j, x, claim, s);
        for (int t = 0; t <= d; t++) if (s[t] >= P) return 0;
        if (apply(op[j].kind, s[0], s[1], x[i]) != claim) return 0;
        x[i] = coin(); claim = at(s, d, x[i]);
    }
    return claim == g(f, x);
}
```

The predictions are 20 (5 + 15), 1024, 100 (1 − (−1)(−2) = −1), and 1. For the last one: IP = PSPACE is proved, so IP = NP would mean NP = PSPACE.

(a) The test's liar does not try to agree with the honest polynomial at as many points as possible. And in some runs, it stops lying after one round, so that later rounds do not help it. And the union bound is not exact: even the best liar wins only if *some* round is lucky, and this has the probability 1 − (1 − 2/11)⁵ ≈ 0.633. (b) *K* = 14, so each of the *d* + 1 values needs $`2^{13}`$ = 8,192 calculations of *g*. For *n* = 10, *K* = 65, and it would be $`2^{64}`$. A better prover does not need this: $`\mathsf{L}`$ only combines values at 0 and 1, so one can store tables. (c) Only the check in the middle, which now depends on the operator, and the list of operators. The rest is the same.

</details>

## Quiz 33

Allow 2 hours, on paper. Questions 5, 7, 8, and 11 are well-known results or variants of them. Versions of them are in many textbooks, for example in [7] and [8].

1. A verifier tosses three coins, *r* = $`r_1r_2r_3`$. It asks *q* = $`r_1 \oplus r_2`$. The prover answers with a bit *a*. The verifier accepts if *a* = $`r_1`$ or if $`r_3`$ = 1. Draw the tree, and calculate the best chance of a prover.
2. In Theorem 33.1, somebody takes the *maximum* also at the verifier's moves. What does the number at the top mean then?
3. Let *f* = *x*³*y* + 2*x* modulo 7. Calculate $`\mathsf{A}_xf`$, $`\mathsf{E}_xf`$, and $`\mathsf{L}_xf`$.
4. Calculate the polynomials $`f_5, \dots, f_0`$ for ∃*x* ∀*y* (*x* ∨ *y*) ∧ (¬*x* ∨ ¬*y*). Begin with *g* = (*x* + *y* − *xy*)(1 − *xy*).
5. Show: $`\mathsf{L}_{x_1} \cdots \mathsf{L}_{x_n} g`$ is the only polynomial with degree at most 1 in each variable that has the same values as *g* for all points with coordinates 0 and 1.
6. *Find the mistake.* "By Theorem 33.5, a verifier with polynomial time can decide each language in PSPACE. A verifier is a randomized program. So PSPACE ⊆ BPP."
7. Suppose that NP = IP. Show that NP = coNP.
8. Let *V* be an interactive proof for *L* in which the verifier tosses at most *c* × (log *n* + 1) coins for a constant *c*, and uses no other random numbers. Show that *L* is in NP.
9. The verifier of Theorem 33.4 forgets the check in the rounds with $`\mathsf{L}`$, but does everything else. Describe a prover that makes it accept each false formula of the form ∃*x* ..., always.
10. A friend uses the protocol to prove that a formula is *false*: the first claim is "$`f_0`$ is 0". Does everything still work?
11. Suppose that PSPACE ⊆ P/poly. Show that for each language in PSPACE, there is an interactive proof in which the prover sends *one* message at the beginning, and nothing else. (*Hint:* the prover sends circuits. What for?)
12. How large is the prime for a formula of length *N* = 1,000, at least? How many binary digits do its numbers have? What should you change for an error below $`2^{-100}`$?

<details><summary>Answers</summary>

1. *q* = 0 for $`r_1r_2`$ = 00 and 11, and *q* = 1 for 01 and 10. After each question, both values of $`r_1`$ are equally possible. For $`r_3`$ = 1 (4 lists), the verifier always accepts. For $`r_3`$ = 0, there are two lists for each *q*, and one answer is right for exactly one of them. So the best number is 2 × (2 + 1) = 6 of 8, or 3/4, and all answers are equally good.
2. It is the largest number of accepted coin lists that belong to *one* complete history. This is not the chance of a prover. For example, a verifier that sends one coin and then always accepts would get the number 1 of 2, although each prover always wins.
3. *f*(*x*=0) = 0, and *f*(*x*=1) = *y* + 2. $`\mathsf{A}_xf`$ = 0. $`\mathsf{E}_xf`$ = 1 − (1 − 0)(1 − *y* − 2) = *y* + 2. $`\mathsf{L}_xf`$ = *x*(*y* + 2) = *xy* + 2*x*.
4. $`f_5`$ = *g*. $`f_4 = \mathsf{L}_y g`$: for *y* = 0, *g* = *x*. For *y* = 1, *g* = 1 − *x*. So $`f_4`$ = (1 − *y*)*x* + *y*(1 − *x*) = *x* + *y* − 2*xy*. $`f_3 = \mathsf{L}_x f_4 = f_4`$, because it is linear in *x* already. $`f_2 = \mathsf{A}_y f_3`$ = *x*(1 − *x*) = *x* − *x*². $`f_1 = \mathsf{L}_x f_2`$ = 0. $`f_0 = \mathsf{E}_x f_1`$ = 0. The formula is false.
5. $`\mathsf{L}_x`$ makes the degree in *x* at most 1, does not make other degrees larger, and does not change the values for 0 and 1. So the result has the property. Now let *a* and *b* be two such polynomials, and *h* = *a* − *b*. It is 0 at all $`2^n`$ points, and we show that it is the zero polynomial, by induction over *n*. For *n* = 0, this is clear. Otherwise, write *h* = $`h_0 + x_n h_1`$, where $`h_0`$ and $`h_1`$ have the variables $`x_1, \dots, x_{n-1}`$. For $`x_n`$ = 0, we see that $`h_0`$ is 0 at all points. For $`x_n`$ = 1, $`h_0 + h_1`$ is 0, so $`h_1`$ is, too. By the induction hypothesis, both are the zero polynomial.
6. The verifier does not decide the language alone. It needs an honest prover for the words in the language. Without a prover, it has only its questions and no answers.
7. NP = IP = PSPACE, and PSPACE is closed under complement. So coNP = NP.
8. There are at most $`2^{c (\log n + 1)}`$ lists of coins, and this is a polynomial. As a certificate, take the plan of a prover for all histories that appear with some list of coins: a table from histories to answers. For each list, there are only polynomially many histories, each of polynomial length. The checker runs *V* with each list and the answers from the table (if a history is missing, this run counts as rejected), and accepts if at least 2/3 of the runs accept. If *w* is in *L*, the table of a good prover works. If *w* is not in *L*, each table is a prover, so at most 1/3 of the runs accept.
9. In round 1, the prover sends the constant *s* = 1. The check of ∃ passes, because 1 − (1 − 1)(1 − 1) = 1. The new claim, "$`f_1`$ has the value 1", is false. In round 2, the operator is $`\mathsf{L}_x`$, and the check is missing. So the prover sends the *honest* polynomial. The new claim $`c = s(r)`$ is true, and from now on, the prover is honest. It wins always.
10. Yes. The proof of soundness uses only that the first claim is false. If the formula is true, $`f_0`$ = 1, and the claim "0" is false. So the same protocol proves both kinds of statements. (This is a direct proof that the complement of TQBF is in IP.)
11. By Theorem 33.6, each language *L* in PSPACE has an interactive proof with an honest prover that needs only polynomial memory. Take the language of all triples (*w*, history, number *i*) such that bit *i* of the honest answer for *w* after this history is 1. (Write the letters with bits, and a history with a fixed form, so that the length of an answer can be seen, too.) It is in PSPACE. By assumption, it has circuits of polynomial size. The new prover sends such circuits for all necessary lengths. The new verifier rejects if the message is longer than the polynomial allows. Then it runs the old one, and calculates the prover's answers itself with these circuits. If *w* is in *L*, the honest circuits lead to "accept". If not, *each* list of circuits is just one prover for the old verifier. So it is accepted with a probability of at most 1/3. (The circuits are fixed before the coins are tossed.)
12. *p* > 6 × 10⁹. The smallest such prime is 6,000,000,001, which has 33 binary digits. For a smaller error, one can repeat the protocol 64 times (Theorem 32.3 with 1/3 for each run, and $`3^{64} \gt 2^{100}`$). Or one takes one run with a larger prime: for *p* > 2*N*³ × $`2^{100}`$, 132 digits are enough, by Theorem 32.8. One cannot find such a prime with trial division. The prover sends it, and the verifier checks its size and tests it with 101 rounds of the test of Section 28.4. So a number that is not a prime passes with a probability of at most $`2^{-101}`$. (Take a slightly larger *p*, so that the sum of both errors is small enough.)

If you missed question 1, 2, 6, or 8, reread Section 33.1; for 3, 4, and 5, 33.2 and 33.3; for 9, 10, and 12, 33.4; and for 7 and 11, 33.5.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| quantified formula | 量化公式 | operator | 運算子 |
| linear | 線性 | degree reduction | 降低次數 |
| history | 對話歷程 | recursion | 遞迴 |
| multilinear extension | 多重線性擴展 | polynomial memory | 多項式空間 |

## References

1. Adi Shamir, "IP = PSPACE", *Journal of the ACM* 39(4), 1992, pp. 869–877. [doi:10.1145/146585.146609](https://doi.org/10.1145/146585.146609). First presented in 1990.
2. A. Shen, "IP = SPACE: Simplified Proof", *Journal of the ACM* 39(4), 1992, pp. 878–880. [doi:10.1145/146585.146613](https://doi.org/10.1145/146585.146613).
3. Eszter Couillard, Philipp Czerner, Javier Esparza, and Rupak Majumdar, "Making IP = PSPACE Practical: Efficient Interactive Protocols for BDD Algorithms", *CAV* 2023, pp. 437–458. [doi:10.1007/978-3-031-37709-9_21](https://doi.org/10.1007/978-3-031-37709-9_21).
4. Lance Fortnow and Michael Sipser, "Are There Interactive Protocols for co-NP Languages?", *Information Processing Letters* 28(5), 1988, pp. 249–251. [doi:10.1016/0020-0190(88)90199-8](https://doi.org/10.1016/0020-0190%2888%2990199-8).
5. Richard Chang, Benny Chor, Oded Goldreich, Juris Hartmanis, Johan Håstad, Desh Ranjan, and Pankaj Rohatgi, "The Random Oracle Hypothesis Is False", *Journal of Computer and System Sciences* 49(1), 1994, pp. 24–39. [doi:10.1016/S0022-0000(05)80084-4](https://doi.org/10.1016/S0022-0000%2805%2980084-4).
6. Rahul Jain, Zhengfeng Ji, Sarvagya Upadhyay, and John Watrous, "QIP = PSPACE", *Journal of the ACM* 58(6), 2011, article 30. [doi:10.1145/2049697.2049704](https://doi.org/10.1145/2049697.2049704).
7. Michael Sipser, *Introduction to the Theory of Computation*, 3rd edition, Cengage, 2013, Section 10.4.
8. Sanjeev Arora and Boaz Barak, *Computational Complexity: A Modern Approach*, Cambridge University Press, 2009, Chapter 8.
