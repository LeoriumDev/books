# Chapter 26. The polynomial hierarchy, alternation, and oracles

You have written a formula with 400 signs. Is there a shorter one that always gives the same result?

Is this question in NP? Let us try. A friend gives you a formula with 200 signs. You can read it quickly. But how do you check that it gives the same result for *all* values? For 60 variables, there are $`2^{60}`$ possibilities. So the shorter formula alone is no certificate. The question has two parts, and they are different: *there is* a formula such that *for all* values, something is true.

This chapter is about questions with "there is" and "for all" one after the other. They form a tower between NP and PSPACE. We will see that the tower stands or falls as a whole, that tools solve such questions with two solvers that talk to each other, and that the tower has a simple description as a kind of machine. At the end, these ideas answer a question that is still open since Chapter 20: why can we not prove P ≠ NP in the same way as we proved that the halting problem is undecidable?

By the end of the chapter you should be able to:

- find the level of the tower to which a question belongs;
- prove that the tower falls down if two neighbors are equal;
- solve a question of the form "there is ..., for all ..." with two solvers;
- explain what alternating machines are, and why they connect time and space;
- say exactly why the diagonal method alone cannot decide whether P = NP.

You need Chapters 14, 20, 22, and 25.

## 26.1 There is ..., for all ...

In the definition of NP, there is one certificate. Now there are several, and they are chosen in turn: the first one by a friend, who wants the answer "yes", the second one by an enemy, who wants "no", and so on.

<div class="thm" id="thm-26-1" data-status="definition" data-uses="19.7">

**Definition 26.1 (levels).** Let *k* ≥ 1. A language *L* is in $`\Sigma_k^P`$ if there are a language *R* in P and a polynomial *p*, whose coefficients are whole numbers ≥ 0, such that for each word *w*:

```math
w \in L \quad\text{if and only if}\quad \exists t_1\ \forall t_2\ \exists t_3\ \dots\ Q\,t_k:\ \ w\#t_1\#t_2\#\dots\#t_k \in R.
```

Here each $`t_i`$ is a word over {0, 1} with exactly *p*(|*w*|) letters. The **quantifiers** ∃ and ∀ alternate, so *Q* is ∃ if *k* is odd, and ∀ if *k* is even. The sign # is not in the alphabet of *L*.

$`\Pi_k^P`$ is the same, but the first quantifier is ∀: $`\forall t_1\ \exists t_2 \dots`$ The **polynomial hierarchy PH** is the union of all these classes.

</div>

Σ and Π are only names here. This Σ has nothing to do with an alphabet. (Σ reminds of a sum, "or", and Π of a product, "and".) We say **level** *k* for both classes with the number *k*.

Four examples:

- **Shorter formula.** Given are a formula *F* and a number *k*. Is there a formula *G* with at most *k* signs such that *F* and *G* have the same value for all values of the variables? This is in $`\Sigma_2^P`$: $`t_1`$ describes *G*, and $`t_2`$ gives values. (If *k* is at least the length of *F*, the answer is yes. So we need only a *G* that is shorter than *F*.)
- **A safe setting.** A system has switches *x*, which we may set, and inputs *y*, which come from outside. Is there a setting such that no input leads to an error? If one can test fast whether *x* and *y* lead to an error, this has the form ∃*x* ∀*y*.
- **Winning with the second move.** In a game, each move sets many switches at once. Is there a move for me such that for each move of the other player, I have a move that wins? Suppose that moves have at most polynomial length, and that one can test fast whether a move is allowed and whether I have won. (If the other player makes a move that is not allowed, I win.) Then this is ∃∀∃, so it is in $`\Sigma_3^P`$. (In a game such as chess, there are only a few possible moves in each position. Then one can try all courses of three moves in polynomial time, and the question is in P.)
- **The largest clique has exactly** *k* **vertices.** There is a clique with *k* vertices, and all sets of *k* + 1 vertices are no cliques. The two parts do not depend on each other. So we may write ∃∀ or ∀∃, and the question is in both classes of level 2.

<figure>
<img src="../figures/fig26-1.svg" width="680" alt="From the bottom: P; NP and coNP; the two classes of level 2; the two classes of level 3; PH; PSPACE">
<figcaption><b>Figure 26.1</b> The tower. Each line means that the lower class is a part of the upper one. (The dashed lines stand for all higher levels.) For no line is it known whether the two classes are different.</figcaption>
</figure>

<div class="thm" id="thm-26-2" data-status="proved" data-uses="19.7 20.1 20.4 22.1 25.1 26.1">

**Theorem 26.2 (first facts).** Let *k* ≥ 1.

(a) $`\Sigma_1^P`$ = NP and $`\Pi_1^P`$ = coNP. *L* is in $`\Sigma_k^P`$ if and only if the complement of *L* is in $`\Pi_k^P`$.

(b) $`\Sigma_k^P`$ and $`\Pi_k^P`$ are both parts of $`\Sigma_{k+1}^P`$ and of $`\Pi_{k+1}^P`$.

(c) PH ⊆ PSPACE.

(d) If *L* ≤ₚ *K* and *K* is in $`\Sigma_k^P`$, then *L* is in $`\Sigma_k^P`$. The same is true for $`\Pi_k^P`$.

</div>
<div class="proof">

1. *(a) Exact lengths.* In Definition 20.1, a certificate has *at most* *p*(|*w*|) letters. Here, it has *exactly* that many. Let *L* be in NP, with *R* and *p*. We fill each certificate *t* up to *p*(|*w*|) + 1 letters: *t*10...0. A new check takes away all letters 0 at the end and one letter 1, and then uses *R*. (If there is no 1, it says no.) So *L* is in $`\Sigma_1^P`$. In the other direction, a check can count the letters and say no if the number is not exactly *p*(|*w*|).
2. *Complements.* The opposite of "∃$`t_1`$ ∀$`t_2`$ ...: *S*" is "∀$`t_1`$ ∃$`t_2`$ ...: not *S*". And the complement of *R* is also in P. With *k* = 1, this also gives $`\Pi_1^P`$ = coNP.
3. *(b)* Add one more certificate, and let the check ignore it. If it is added at the end, one gets the next level with the same first quantifier. If it is added at the front, one gets the next level with the other first quantifier.
4. *(c)* Go through all possibilities with a recursion. For ∃$`t_i`$, try all words $`t_i`$ one after the other in the same cells, and combine the results with "or". For ∀, use "and". There are *k* levels, and each stores one word $`t_i`$ and one bit. At the end, check whether the word is in *R*. All this needs polynomial space.
5. *(d)* Let *f* be the translation. *w* is in *L* if and only if $`\exists t_1 \forall t_2 \dots`$: *f*(*w*)#$`t_1`$#...#$`t_k`$ ∈ *R*, where the $`t_i`$ have *p*(|*f*(*w*)|) letters. This number can be different for two words *w* of the same length. But it is at most *q*(|*w*|) for some polynomial *q*. So take words with *q*(|*w*|) letters. The new check calculates *f*(*w*), uses only the first *p*(|*f*(*w*)|) letters of each $`t_i`$, and ignores the rest.

</div>

The trick at the end of step 5 will come again and again: a certificate may be longer than necessary, if the check ignores the rest.

Which problems are the hardest ones of a level? The quantified formulas of Chapter 25 give the answer. In TQBF, ∃ and ∀ can change as often as they like. Now we limit this. Let **QSAT**$`_k`$ be the set of all true formulas of the form

```math
\exists X_1\ \forall X_2\ \exists X_3\ \dots\ Q X_k\ \ \varphi,
```

where each $`X_i`$ is a list of variables (it may be empty), each variable stands in only one place of these lists, and φ is built from these variables with "and", "or", and "not". In φ, a variable may appear as often as one likes.

<div class="thm" id="thm-26-3" data-status="proved" data-uses="19.8 20.4 20.9 26.1">

**Theorem 26.3 (complete problems).** QSAT$`_k`$ is in $`\Sigma_k^P`$, and *L* ≤ₚ QSAT$`_k`$ for each *L* in $`\Sigma_k^P`$.

</div>
<div class="proof">

*Idea.* Write down the run of the check as in the proof of Cook and Levin. The formula has additional variables for the run. If the certificates are fixed, these variables have only one right value. So we may use ∃ or ∀ for them, whichever stands at the end.

1. *QSAT$`_k`$ is in $`\Sigma_k^P`$.* The word $`t_i`$ gives the values of the variables in $`X_i`$. The formula has at most *n* variables, if it has *n* signs, so *p*(*n*) = *n* letters are enough. The rest is ignored. The check says no if the input does not have the right form. Otherwise, it calculates the value of φ.
2. *Hard.* Let *L* be in $`\Sigma_k^P`$, with *R* and *p*. Let *w* have *n* letters. By Theorem 19.8, a machine *V* with one tape decides *R* in polynomial time. All words *w*#$`t_1`$#...#$`t_k`$ for this *w* have the same length, and the signs # stand at the same places. So for some *T*, which is polynomial in *n*, *V* stops after at most *T* steps for all of them. We choose *T* at least as large as the length of these words.
3. Take the clauses 1 to 4 from the proof of Theorem 20.9 for *V* and *T* steps, with one change in the clauses 2: the cells of the $`t_i`$ contain 0 or 1, and never a blank. All other cells have fixed symbols at the beginning. Let *B* be the formula that says that all these clauses are true.
4. Let $`X_i`$ consist of the variables *cell*[0, *j*, 1] for the cells *j* of $`t_i`$. So $`X_i`$ describes $`t_i`$. Let *Z* be the list of all other variables.
5. As in the steps 10 to 12 of that proof: for each choice of $`t_1, \dots, t_k`$, there is exactly one choice of *Z* for which *B* is true, and this is the run of *V*. Let *yes* be the variable *state*[*T*, *yes*]. So these three statements are equivalent: *V* accepts *w*#$`t_1`$#...#$`t_k`$; ∃*Z* (*B* and *yes*); ∀*Z* (not *B*, or *yes*).
6. If *k* is odd, the last quantifier is ∃. Use the second statement, and put *Z* into the last list: ∃($`X_k`$, *Z*). If *k* is even, the last quantifier is ∀. Use the third statement: ∀($`X_k`$, *Z*). In both cases, the formula is true if and only if *w* is in *L*. It has polynomial length, and one can write it in polynomial time, as in step 14 of that proof.

</div>

So QSAT$`_1`$ is a version of SAT, and with each new change between ∃ and ∀, we go up one level.

### Check yourself

1. To which level do these questions belong? (a) Do two formulas have the same value for all values of the variables? (b) Given a formula φ(*x*, *y*) with lists *x* and *y*: are there values for *x* such that φ is true for exactly one *y*?
2. Is ∃*x* ∀*y* (*x* ∨ *y*) ∧ (*x* ∨ ¬*y*) true? And ∀*y* ∃*x* with the same formula?
3. In the first example, why must *G* be the first certificate and not the second one?

<details><summary>Answers</summary>

1. (a) ∀, so $`\Pi_1^P`$ = coNP. (b) There are *x* and *y* such that φ(*x*, *y*) is true, and for all *y*′ ≠ *y*, φ(*x*, *y*′) is false. This is ∃∀, so $`\Sigma_2^P`$.
2. Both are true: choose *x* = 1.
3. ∀ values ∃*G* is a much weaker statement: *G* could be a different formula for each choice of values. Take *F* = *x* ∧ *y* and *k* = 1. For each choice of values, one of the formulas *x* and *y* has the same value as *F*. But no formula with one sign has it for all values: such a formula uses at most one variable, and *F* depends on both.

</details>

## 26.2 The tower stands or falls as a whole

Nobody knows whether the levels are different. But if two neighbors are equal, we know a lot.

<div class="thm" id="thm-26-4" data-status="proved" data-uses="20.1 25.7 26.1 26.2">

**Theorem 26.4 (falling down).** (a) If $`\Sigma_k^P = \Pi_k^P`$ for some *k* ≥ 1, then PH = $`\Sigma_k^P`$.

(b) If P = NP, then PH = P.

(c) If some language *K* in PH has the property that *L* ≤ₚ *K* for each *L* in PH, then PH = $`\Sigma_k^P`$ for some *k*. In particular, this is so if PH = PSPACE.

</div>
<div class="proof">

1. *(a)* We show that $`\Sigma_{k+1}^P`$ ⊆ $`\Sigma_k^P`$. Let *L* be in $`\Sigma_{k+1}^P`$, with *R* and *p*. Let *K* be the set of all words *w*#$`t_1`$ such that $`t_1`$ has *p*(|*w*|) letters and $`\forall t_2\ \exists t_3 \dots`$: *w*#$`t_1`$#...#$`t_{k+1}`$ ∈ *R*. So *w* is in *L* if and only if there is a $`t_1`$ with *w*#$`t_1`$ ∈ *K*.
2. *K* is in $`\Pi_k^P`$, if we use another sign § between the certificates: there are *k* quantifiers left, and the first one is ∀. (The lengths of the certificates should be a polynomial in the length of *w*#$`t_1`$. Take *p*(|*w*#$`t_1`$|) letters, and ignore the rest, as in Theorem 26.2.)
3. By our assumption, *K* is in $`\Sigma_k^P`$, too. So there are *R*′ and *p*′ such that *w*#$`t_1`$ ∈ *K* if and only if $`\exists s_1\ \forall s_2 \dots`$: *w*#$`t_1`$§$`s_1`$§...§$`s_k`$ ∈ *R*′. (We need § because the words of *K* contain #.)
4. So *w* is in *L* if and only if $`\exists t_1\ \exists s_1\ \forall s_2 \dots`$: *w*#$`t_1`$§$`s_1`$§...§$`s_k`$ ∈ *R*′. Two quantifiers ∃ side by side are like one: take one word that consists of $`t_1`$ and $`s_1`$. All lengths depend only on |*w*|. (If the other words are shorter than this one, fill them up, and ignore the rest.) So *L* is in $`\Sigma_k^P`$.
5. With steps 1 to 4 and Theorem 26.2(b), $`\Sigma_{k+1}^P = \Sigma_k^P`$. The complements give $`\Pi_{k+1}^P = \Pi_k^P`$. So $`\Sigma_{k+1}^P = \Pi_{k+1}^P`$, and all of them are equal to $`\Sigma_k^P`$. Repeat the argument for *k* + 1, *k* + 2, and so on. By induction, all higher levels are equal to $`\Sigma_k^P`$.
6. *(b)* If P = NP, then coNP = P, too, because P is closed under complement. So level 1 consists of two equal classes. By (a), PH = NP = P.
7. *(c)* *K* is in some $`\Sigma_k^P`$. By Theorem 26.2(d), each *L* in PH is in $`\Sigma_k^P`$. If PH = PSPACE, then *K* = TQBF is such a language, by Theorem 25.7.

</div>

Part (b) makes "P = NP" much stronger than it looked in Chapter 20. A fast method for SAT would not only find certificates. It would also find a *shortest* formula, and a safe setting, if there is one. In a game as in the third example, with a fixed number of moves, it would find a winning move, if there is one. (Fix the bits of the answer one after the other, as in question 6 of the quiz.)

<figure>
<img src="../figures/fig26-2.svg" width="680" alt="Left: levels 1, 2, 3, 4 with two classes each. Right: if the two classes of level 2 are equal, levels 3 and 4 and PH are the same class.">
<figcaption><b>Figure 26.2</b> Falling down. Left: what we see today. Right: suppose that Σ₂ = Π₂. Then a question with ∃∀∃ loses one quantifier: the part ∀∃ is replaced by ∃∀, two quantifiers ∃ stand side by side, and they become one. So level 3 is equal to level 2, and all higher levels, too.</figcaption>
</figure>

One usually says that the hierarchy *collapses*. How do people use part (a)? Many results have this form: "if *X* were true, then the hierarchy would fall down to level 2." Because most researchers do not believe that it falls down, this is a sign that *X* is false. Chapter 30 has an important example: small circuits for SAT.

### Check yourself

1. True or false? "If $`\Sigma_2^P = \Sigma_3^P`$, then PH = $`\Sigma_2^P`$."
2. Does the proof of (b) work step by step, with a program? You have a fast function `sat(F)`. How do you decide ∃*x* ∀*y* φ(*x*, *y*)?

<details><summary>Answers</summary>

1. True. $`\Pi_2^P`$ ⊆ $`\Sigma_3^P`$ = $`\Sigma_2^P`$. For the other direction, look at the complements: if *L* is in $`\Sigma_2^P`$, its complement is in $`\Pi_2^P`$ ⊆ $`\Sigma_2^P`$, so *L* is in $`\Pi_2^P`$. So both are equal. Use (a).
2. For a fixed *x*, "∀*y* φ" is the same as "not `sat`(not φ(*x*, ·))". This is now a fast check for *x*. So "∃*x* ..." is a question in NP. Translate it into a formula *F* with Theorem 20.9. The formula contains the whole run of the function `sat`! Then call `sat(F)`. The time is polynomial, but the polynomial of `sat` is used inside itself.

</details>

## 26.3 Two solvers that talk to each other

Here is a second way to look at the tower. In Section 14.5, we gave a machine help from a language *K*: a function in a library that answers questions. Now we ask for *fast* machines with help.

<div class="thm" id="thm-26-5" data-status="definition" data-uses="14.9 19.1 19.7 20.1">

**Definition 26.5 (fast with help).** Let *K* be a language. $`\mathbf{P}^K`$ is the set of all languages that are decided in polynomial time by a machine with help from *K* (Definition 14.9). $`\mathbf{NP}^K`$ is defined as in Definition 20.1, but the check *R* must only be in $`P^K`$, not in P.

</div>

A question costs one step. (Writing it on the question tape costs one step for each letter.) For example, $`P^{SAT}`$ contains NP and also coNP, because the machine can turn the answer around. It can also ask many questions, one after the other. If all distances are whole numbers in binary, one can find the length of the shortest tour through some cities with binary search, with a number of questions that is polynomial in the length of the input: "is there a tour with a length of at most 500? At most 250?"

<div class="thm" id="thm-26-6" data-status="proved" data-uses="20.4 26.1 26.2 26.3 26.5">

**Theorem 26.6 (levels and help).** For each *k* ≥ 1, $`\Sigma_{k+1}^P = \mathrm{NP}^{\mathrm{QSAT}_k}`$. In particular, $`\Sigma_2^P = \mathrm{NP}^{\mathrm{SAT}}`$. (QSAT$`_1`$ is SAT with ∃ written in front, for formulas of any form. Both are NP-complete. So a machine can translate each question for one of them into a question for the other.)

</div>
<div class="proof">

*Idea.* In one direction, one question at the end is enough. In the other direction, we guess all answers of the helper. For each answer "yes", we need a certificate that it is right. For each answer "no", we need a "for all".

1. *From left to right.* Let *L* be in $`\Sigma_{k+1}^P`$. As in step 1 of the last proof, *w* is in *L* if and only if there is a $`t_1`$ with *w*#$`t_1`$ ∈ *K*, and *K* is in $`\Pi_k^P`$. The complement of *K* is in $`\Sigma_k^P`$, and by Theorem 26.3, a fast function *f* translates it into QSAT$`_k`$. So this is a check with help: calculate *f*(*w*#$`t_1`$), ask whether it is in QSAT$`_k`$, and turn the answer around. So *L* is in $`\mathrm{NP}^{\mathrm{QSAT}_k}`$.
2. *From right to left.* Let *L* be in $`\mathrm{NP}^{\mathrm{QSAT}_k}`$. So *w* is in *L* if and only if there is a certificate *t* such that the machine *V* with help accepts *w*#*t*. *V* makes at most *m* steps with the right answers, where *m* is a polynomial in |*w*|. So it asks at most *m* questions, and each has at most *m* letters.
3. Let *a* be a word with *m* letters 0 and 1. "The run with the answers *a*" means: when *V* asks its *j*-th question, it does not get help. It takes letter *j* of *a* as the answer (1 for "yes"). This run needs no help. With wrong answers, *V* could run very long. So if it has not stopped after *m* steps, we stop it, and this run does not accept. Let $`u_1, u_2, \dots`$ be its questions.
4. *V* accepts *w*#*t* with real help if and only if there is an *a* with three properties. (i) The run with the answers *a* accepts. (ii) For each question $`u_j`$ with the answer 1, $`u_j`$ is in QSAT$`_k`$. (iii) For each question $`u_j`$ with the answer 0, $`u_j`$ is not in QSAT$`_k`$. For if all answers are right, this run is the real run.
5. Now write (ii) and (iii) with quantifiers. (ii) has the form ∃$`y_1`$ ∀$`y_2`$ ... with *k* quantifiers. (iii) is the opposite of such a statement: all quantifiers change, and the check must *fail*. So it has the form ∀$`z_2`$ ∃$`z_3`$ ... with *k* quantifiers, and we number them from 2 to *k* + 1.
6. If two statements have different variables, one can use their quantifiers at the same time: "∃*y* *A*(*y*), and ∃*z* *B*(*z*)" is the same as "∃*y* ∃*z* (*A*(*y*) and *B*(*z*))". The same is true for ∀. We use this from the outside to the inside: first the ∃ with number 1 for all questions of kind (ii); then the ∀ with number 2 for all questions of both kinds; then the ∃ with number 3; and so on, up to number *k* + 1.
7. So *w* is in *L* if and only if

    ∃(*t*, *a*, all $`y_1`$) ∀(all $`y_2`$ and $`z_2`$) ∃(all $`y_3`$ and $`z_3`$) ...: a fast check succeeds.

    There are *k* + 1 quantifiers. (For *k* = 1, they are ∃(*t*, *a*, all $`y_1`$) ∀(all $`z_2`$).) The check does the run with the answers *a*, and finds out the questions. For each question, it uses the check of QSAT$`_k`$ with its own certificates. For *m* questions with at most *m* letters, a polynomial number of letters is enough: each question gets its own part of each word, and the check ignores the parts and letters that are not needed. (*t* may be shorter than its limit. Fill it up as in step 1 of Theorem 26.2.) So *L* is in $`\Sigma_{k+1}^P`$.

</div>

**From the theorem to a tool.** The equation $`\Sigma_2^P = \mathrm{NP}^{\mathrm{SAT}}`$ says: one solver guesses, and another one checks. In practice, one lets them *talk*. We look for *x* such that for all *y*, φ(*x*, *y*) is true.

1. The first solver chooses some *x* that is good for all the values *y* on a list. (At the beginning, the list is empty, or contains one *y* of your choice.)
2. The second solver looks for a value *y* for which φ(*x*, *y*) is false.
3. If there is none, *x* is the answer. Otherwise, put *y* on the list, and go back to 1.

If the first solver finds nothing, the answer is "no": even for the few values on the list, there is no good *x*. Because each new *y* is different from the old ones, the conversation ends. It can be very long: if φ says "*x* ≠ *y*", each *y* excludes only one *x*. But often, it is surprisingly short, because one *y* excludes *all x* that fail for it, and these can be many.

Let us find a small circuit in this way. A **circuit** consists of **gates**. Each gate has two input bits and one output bit. Its inputs can be inputs of the circuit or outputs of earlier gates. (Chapter 30 is about circuits.) Here, a gate may calculate any function of two bits. We look for the majority of three bits: the result is 1 if at least two of *a*, *b*, *c* are 1. *There is* a circuit with four gates, such that *for all* eight rows, the output is right.

<figure>
<img src="../figures/fig26-3.svg" width="680" alt="Seven circuits. Table 00000000, wrong in row 3. Table 00110011, wrong in row 2. Table 01010101, wrong in row 1. Table 00010001, wrong in row 5. Table 00011110, wrong in row 4. Table 00010100, wrong in row 6. Table 00010111, wrong in row -1.">
<figcaption><b>Figure 26.3</b> The conversation in the lab. Each line shows the output of the circuit that the first solver proposes, for all 8 rows. The second player answers with one wrong row (colored). From then on, all circuits are right in this row (gray). Row 000 is gray from the start, because our program puts it on the list before the first round. The seventh circuit is right everywhere.</figcaption>
</figure>

There are more than eight billion ways to choose and connect four gates. The conversation needed seven rounds. (The list begins with row 000.) And for three gates, the first solver gives up when seven rows are on the list, all except 111: no circuit with three gates is right in all seven. So four is the smallest number. If the first solver makes no mistake, this is a *proof*.

### Check yourself

1. Does $`P^{SAT}`$ = $`P^{UNSAT}`$ hold?
2. In Figure 26.3, the second player only has to look at 8 rows. When does one need a solver for this part?
3. Why does it help the first solver that the second one answers with a *y* and not only with "wrong"?

<details><summary>Answers</summary>

1. Yes. A machine can turn each answer around. (Words that are not formulas are easy to recognize.)
2. If there are many inputs. For 64 inputs, there are $`2^{64}`$ rows. The question "is there a row in which the circuit is wrong?" is in NP.
3. "Wrong" excludes only one *x*. A *y* excludes each *x* that is wrong for this *y*, and there may be many.

</details>

## 26.4 Machines that alternate

A nondeterministic machine accepts if *some* run accepts. So all its choices are of the kind ∃. What happens if a machine has choices of both kinds?

<div class="thm" id="thm-26-7" data-status="definition" data-uses="25.1">

**Definition 26.7 (alternating machine).** An **alternating machine** is a nondeterministic machine as in Definition 25.1. In addition, each state except *yes* and *no* has the mark ∃ or ∀. On each word, every run stops.

We define which situations are **good**. We look only at situations that can appear in a run. A situation in the state *yes* is good, and one in the state *no* is not. A situation with an ∃-state is good if *at least one* next situation is good. A situation with a ∀-state is good if *all* next situations are good. The machine **accepts** a word if the situation at the beginning is good.

As in Chapter 25, we look only at words with *n* ≥ 1 letters when we speak about time and space. **ATIME**(*t*(*n*)) and **ASPACE**(*s*(*n*)) are the languages of alternating machines whose runs all need at most *c* × *t*(*n*) steps, or at most *c* × *s*(*n*) work cells, for some constant *c*. **AP** is the union of all ATIME($`n^k`$). **AL** is ASPACE(log *n*), and **APSPACE** is the union of all ASPACE($`n^k`$).

</div>

(A situation without a rule goes to the state *no*, as always. So each situation that is not at the end has a next one.) Because all runs stop and each situation has only a few next ones, there is a longest run on each word. So one can find out for each situation whether it is good, beginning at the ends of the runs. It is a game: at an ∃-state, Exists chooses the next step, and at a ∀-state, All chooses. "Good" means that Exists can win.

<figure>
<img src="../figures/fig26-4.svg" width="680" alt="A tree of runs. The beginning is an exists-situation; one of its two next situations is good.">
<figcaption><b>Figure 26.4</b> The runs of a small alternating machine on one word. One begins at the ends: <i>yes</i> is good (colored), <i>no</i> is not. An ∃-situation needs one good next situation, a ∀-situation needs all. The situation at the beginning is good, so the machine accepts. It does so although 4 of the 8 runs end in <i>no</i>.</figcaption>
</figure>

Such machines cannot be built, just as nondeterministic ones. We use them because they describe other classes in a simple way.

<div class="thm" id="thm-26-8" data-status="proved" data-uses="25.1 25.7 26.7">

**Theorem 26.8 (alternating time is space).** AP = PSPACE.

</div>
<div class="proof">

1. *PSPACE ⊆ AP.* Let *L* be in PSPACE. Translate the word *w* into a quantified formula by Theorem 25.7. This is done in polynomial time, without real choices. (If the result were no quantified formula at all, the machine would say no.) Then go through the list of variables: for ∃*x*, choose the value in an ∃-state, and for ∀*x* in a ∀-state. At the end, calculate the value of the formula, and go to *yes* if it is 1. The situation at the beginning is good if and only if the formula is true.
2. *AP ⊆ PSPACE.* Let an alternating machine make at most *T* steps, where *T* is a polynomial in *n*. Find out by a recursion whether a situation is good: go through all next situations, one after the other, and combine the results with "or" or with "and". The recursion has at most *T* + 1 levels. Each level stores one situation, and the number of the next one to try. A situation has at most a constant times *T* + log *n* cells. All together, this is polynomial.

</div>

So the levels of the tower count how often a fast alternating machine changes between ∃ and ∀. Level *k* has at most *k* − 1 changes. With a fixed number of changes, one gets PH (question 9 of the quiz). Without a limit, one gets PSPACE.

What about alternating *space*? The answer is a surprise.

<div class="thm" id="thm-26-9" data-status="proved" data-uses="19.3 25.2 25.4 25.12 26.7">

**Theorem 26.9 (alternating space is exponential time).** Let *s* be a ruler. ASPACE(*s*(*n*)) is the set of all languages that are in TIME($`2^{d \times s(n)}`$) for some constant *d*. In particular, AL = P and APSPACE = EXP.

</div>
<div class="proof">

1. *From space to time.* An alternating machine that uses at most *b* = *c* × *s*(*n*) work cells has at most *N* = $`2^{c' \times s(n)}`$ situations, by Theorem 25.2(a). A deterministic machine marks *b* cells with the ruler. It goes through all words of a fixed length that could describe a situation with at most *b* visited cells, and makes a list of the ones that do. The length is a constant times *s*(*n*), so there are at most *N* such words for a large enough *c*′. (A step that would visit more than *b* cells is left out. No real run does such a step.) It marks the ones with *yes* as good. Then it goes through the list again and again. It marks an ∃-situation if one of the next ones is marked, and a ∀-situation if all of the next ones are marked. It stops when a whole pass finds nothing new.
2. *This is right.* Look at the situations that are possible on this word. All runs from them stop. By induction over the length of the longest run from a situation, its mark is right after the last pass. (The list can also contain other situations. They do not matter: from a possible situation, one only comes to possible ones.)
3. *The time.* There are at most *N* + 1 passes, and each needs a polynomial in *N* many steps. So the time is at most $`2^{d \times s(n)}`$ for some *d*. (The ruler, too, stops after at most this time, because it uses little space.)
4. *From time to space.* Let *M* be a deterministic machine that needs at most $`2^{d \times s(n)}`$ steps. By Theorem 19.3, we may assume that *M* has one tape: the number of steps is squared, and this only makes *d* larger. We write *T* for the limit of the number of steps. It is again 2 to the power of a constant times *s*(*n*), and we choose *T* ≥ *n*. The word stands in the cells 0 to *n* − 1. If *M* stops early, the last situation is repeated.
5. A situation of *M* may be too long to be written down. But we can speak about *one cell at one moment*. As in the proof of Theorem 25.12, let the symbol in the cell under the head be a pair of the state and the symbol. A **claim** (*i*, *j*, *X*) says: "after *i* steps, cell *j* contains *X*." Here *i* is at most *T*, and *j* lies between −*T* − 1 and *T* + 1. So a claim needs only a constant times *s*(*n*) cells.
6. The content of cell *j* after *i* steps is *N*(*a*, *b*, *c*), where *a*, *b*, *c* are the contents of the cells *j* − 1, *j*, *j* + 1 one step before. This *N*(*a*, *b*, *c*) is the table from step 3 of that proof, without borders. (It has nothing to do with the number *N* above.)
7. The alternating machine begins with an ∃-choice of a cell *j* between −*T* and *T* and of a pair *X* with the state *yes*, and it claims (*T*, *j*, *X*). Then it tests the claim. If |*j*| > *T*, it says yes if *X* is the blank, and no otherwise: the head never comes to this cell. For *i* = 0, it looks at the input: the claim must agree with the situation at the beginning. In all other cases, it chooses three symbols *a*, *b*, *c* with *N*(*a*, *b*, *c*) = *X* in ∃-states. (If there are none, it says no.) Then it chooses one of the three in a ∀-state, and goes on with the claim about it, for *i* − 1. It says yes or no at the latest when *i* = 0. So every run stops.
8. *A claim is good if and only if it is true.* We use induction over *i*. For *i* = 0, and for |*j*| > *T*, this is clear. Let *i* > 0 and |*j*| ≤ *T*. If the claim is true, Exists chooses the real symbols *a*, *b*, *c*. All three claims are true, so they are good. If the claim is good, there are *a*, *b*, *c* with *N*(*a*, *b*, *c*) = *X* such that all three claims are good. By the induction hypothesis, they are true. So the real content of cell *j* after *i* steps is *N*(*a*, *b*, *c*) = *X*.
9. So the situation at the beginning is good if and only if *M* is in the state *yes* after *T* steps. The machine stores only one claim, three symbols, and a few numbers up to *T*. It marks the cells for them with the ruler.
10. *In particular:* for *s*(*n*) = log *n*, which is a ruler, $`2^{d \log n}`$ is at most $`(2n)^d`$ and at least $`n^d`$. So AL = P. For *s*(*n*) = $`n^k`$, we get APSPACE = EXP.

</div>

<figure>
<img src="../figures/fig26-5.svg" width="680" alt="The run on aa: _ _ s:a a _ _ _ _ | _ _ b p:a _ _ _ _ | _ _ b a s:_ _ _ _ | _ _ b a yes:_ _ _ _">
<figcaption><b>Figure 26.5</b> Testing a claim, with the real run of a small machine on the word <i>aa</i>. Time goes down. A pair such as <i>p</i>:<i>a</i> means: the head is here, in the state <i>p</i>, and reads <i>a</i>. The claim is about the cell at the bottom. Exists names three symbols above as the reason (light), and All chooses one of them (filled). At time 0, one can look at the input. The machine stores only one claim at a time.</figcaption>
</figure>

So alternation moves each class one place to the right in the chain L ⊆ P ⊆ PSPACE ⊆ EXP: AL = P, AP = PSPACE, APSPACE = EXP. (In the first and the third equation, memory becomes time. In the second one, time becomes memory.) (Whether a class really becomes larger is open for each single step. By P ≠ EXP, at least one of the last two becomes larger.)

**Games that take very long.** In Section 25.4, the games ended after a polynomial number of moves, and we got PSPACE. In chess, pieces can move back and forth, so we cannot assume that each game ends so early. But a position is still short. So one can find all positions from which White can win. Mark the ones where White has won already. Then mark again and again, as in step 1 of the last proof. From a marked position, White can always move to one that was marked earlier. From a position without a mark, Black can always stay outside of the marked ones, and a game that never ends is no win. So the question is in EXP. (An alternating machine can do it, too: it stores one position and counts the moves, up to the number of positions.) This is alternating *space*, so one may expect that some of these games are as hard as all of EXP. In 1981, Aviezri Fraenkel and David Lichtenstein proved this for chess on boards of any size (without a rule that ends long games) [4]. Because P ≠ EXP (Theorem 19.13), there is *provably* no fast method for it.

### Check yourself

1. In step 7, what happens if All could *not* choose, and the machine only followed the middle cell?
2. An alternating machine has only ∀-states. Which class of languages does one get in polynomial time?

<details><summary>Answers</summary>

1. Then Exists could lie about the neighbors. For example, Exists could claim that the head comes from the left in the state *yes*, although no head was there. Nobody would check this.
2. coNP. A word is accepted if all runs accept.

</details>

## 26.5 Why the diagonal method is not enough

We proved that HALT is undecidable. We proved with the same idea that P ≠ EXP, and that NL ≠ PSPACE. Why not P ≠ NP?

Look at what these proofs do with machines. They *run* them, step by step, and then say the opposite. They never look at *how* a machine works. So these proofs have a strange property: they are still right if we give all machines the same help. (For space, one must first say how the question tape is counted. We speak only about time here.) A universal machine with help from *K* can run each machine with help from *K*: when the other one asks, it asks the same question. So for *every* language *K*, there are problems that machines with help from *K* can solve in exponential time, but not in polynomial time.

If a proof of P ≠ NP had this property, it would show $`P^K`$ ≠ $`NP^K`$ for *every* *K*. And a proof of P = NP with this property would show $`P^K`$ = $`NP^K`$ for every *K*. In 1975, Theodore Baker, John Gill, and Robert Solovay showed that both are impossible [3].

<div class="thm" id="thm-26-10" data-status="proved" data-uses="3.13 13.1 14.10 20.1 25.7 26.5">

**Theorem 26.10 (Baker, Gill, and Solovay).** (a) There is a language *A* with $`P^A = NP^A`$.

(b) There is a decidable language *B* with $`P^B \neq NP^B`$.

</div>
<div class="proof">

1. *(a)* Let *A* = TQBF. $`P^A`$ ⊆ $`NP^A`$ is clear: the check ignores the certificate. We show $`NP^A`$ ⊆ PSPACE ⊆ $`P^A`$.
2. *The first part.* We show $`NP^A`$ ⊆ PSPACE. Let *L* be in $`NP^A`$. Try all certificates, one after the other, in the same cells. For each one, run the check. It makes a polynomial number of steps, so its questions have at most polynomial length. When it asks whether a word is in TQBF, find out the answer without help, with polynomial space (Theorem 25.7).
3. *The second part.* We show PSPACE ⊆ $`P^A`$. Each language in PSPACE can be translated into TQBF in polynomial time. Then one question is enough.
4. *(b) The problem.* For a language *B* over {0, 1}, let $`U_B`$ be the set of all words $`1^n`$ with *n* ≥ 1 such that *B* contains at least one word with exactly *n* letters. $`U_B`$ is in $`NP^B`$, for *every* *B*: the certificate is the word, and the check counts its letters and asks whether it is in *B*. We build *B* in such a way that $`U_B`$ is not in $`P^B`$.
5. *All fast machines.* Machines with help have codes (Theorem 14.10). For a code *c* and a number *e* ≥ 1, the machine (*c*, *e*) works like the machine of *c* for at most $`n^e + e`$ steps, on words with *n* letters. If it has not stopped by then, it says no. Let $`D_1, D_2, D_3, \dots`$ be a list of all these machines, ordered by the length of *c* plus *e*, so that a program can write it. Every language in $`P^B`$ is decided by some $`D_k`$ with help from *B*, at least for all words with *n* ≥ 1 letters: a machine that needs at most $`a \times n^j`$ steps, with a whole number *a*, is not stopped early on words with *n* ≥ 1 letters if *e* = *a* + *j*. (For *n* = 1, *a* ≤ 1 + *e*. For *n* ≥ 2, $`a \times n^j \le n^a \times n^j`$.) The empty word does not matter below.
6. *Building B in rounds.* At the beginning, *B* is empty. In round *k*, we make sure that $`D_k`$ is wrong for one word $`1^n`$. Choose a number *n* with two properties. First, *n* is larger than the numbers *n* of all earlier rounds, and larger than the length of each word that was asked about in an earlier round. Second, $`n^e + e \lt 2^n`$ for the number *e* of $`D_k`$. There is such an *n* by Theorem 3.13. We take the smallest one.
7. Run $`D_k`$ on $`1^n`$, with help from *B* as it is now. If it says *yes*, we put nothing into *B* in this round. If it says *no*, there is a word with *n* letters about which it has not asked: there are $`2^n`$ words, and it asked fewer than $`2^n`$ questions. Put the first such word into *B*. So in each round, *B* gets at most one word, and it has the length *n* of this round.
8. *Later rounds change nothing.* After round *k* has run $`D_k`$, *B* gets at most one word with *n* letters, about which $`D_k`$ did not ask, and later only words that are longer than all words about which $`D_k`$ asked. So with help from the final *B*, $`D_k`$ gets the same answers on $`1^n`$, and does the same.
9. *Each machine is wrong.* If $`D_k`$ says yes to $`1^n`$, then *B* contains no word with *n* letters: earlier rounds only used shorter words, this round did not put one in, and later ones only use longer ones. So $`1^n`$ is not in $`U_B`$. If it says no, *B* contains a word with *n* letters, so $`1^n`$ is in $`U_B`$.
10. So no $`D_k`$ decides $`U_B`$ with help from *B*. Each language in $`P^B`$ agrees with some $`D_k`$ on all words with *n* ≥ 1 letters, by step 5. So $`U_B`$ is not in $`P^B`$.
11. *B is decidable.* To find out whether a word with *m* letters is in *B*, carry out the rounds until the number *n* of a round is at least *m*. After this round, no word with *m* letters is added any more.

</div>

<figure>
<img src="../figures/fig26-6.svg" width="680" alt="Lengths 1 to 20. Program 1 gets n = 9, says no, and a word of length 9 goes into B. Program 2 gets n = 13 and says yes: no word. Program 3 gets n = 17 and says no: a word of length 17.">
<figcaption><b>Figure 26.6</b> Building <i>B</i> in the lab, for three programs. Each program gets its own length <i>n</i>. If it says "no", there is a word with <i>n</i> letters about which it did not ask, and this word goes into <i>B</i>. The next <i>n</i> is larger than all earlier ones, and larger than all words about which a program asked.</figcaption>
</figure>

Let us be careful about what this means. The theorem does *not* say that P ≠ NP cannot be proved. It says that a certain kind of proof is not enough: each proof that stays right when all machines get the same help. The usual name is a proof that **relativizes**. Such a proof is like a key that would have to open two locks with opposite shapes.

Which of our proofs do *not* have this property? Cook and Levin's Theorem 20.9 is one. Its formula describes each step by a few neighboring cells. The step "ask" depends on the whole question and on *K*. For most *K*, no short formula is known that says whether the answer is right. So there is hope: proofs that look *inside* the machine can do more. The best example is the equation IP = PSPACE in Chapter 33. It is false for some helpers [15], but true without help. In 2009, however, Scott Aaronson and Avi Wigderson showed that a large class of proofs, which contains this one, is also not enough for P and NP [5]. A second barrier, against another kind of proof, comes in Chapter 36.

### Check yourself

1. For which languages *K* is $`P^K`$ = P?
2. In step 7, why is it important that $`D_k`$ asks fewer than $`2^n`$ questions?
3. Somebody says: "$`P^A = NP^A`$ for *A* = TQBF. Without help, this gives P = NP." What is wrong?

<details><summary>Answers</summary>

1. For each *K* in P: the machine can answer the questions without help. (And only for these, because *K* itself is in $`P^K`$.)
2. Otherwise, it could ask about all words with *n* letters. Then it could find the right answer, and we could not change *B* without being noticed.
3. With this help, *both* classes become PSPACE. Two different classes can become equal when both get something very strong. So this says nothing about the classes without help.

</details>

## 26.6 The same tower for undecidable problems

What happens if we remove all time limits from Definition 26.1? Let *R* be any decidable language, and let the words $`t_i`$ have any length. With one ∃, we get exactly the recognizable languages: this is Theorem 13.9. With ∀∃, we get problems such as TOTAL: "for all inputs, there is a number of steps after which the program stops". By Theorem 14.4, neither TOTAL nor its complement is recognizable.

This tower was found long before the other one, by Stephen Kleene in 1943 [6]. It is called the **arithmetical hierarchy**. And there, the main question is answered: each level contains problems that are not in the level below. A diagonal argument like the one in Theorem 14.10 shows it. So the picture is complete where there are no time limits, and open where there are.

| Quantifiers | with polynomial limits | example | without limits | example |
|---|---|---|---|---|
| none | P | the value of a formula | decidable | is this program shorter than 100 letters? |
| ∃ | NP | SAT | recognizable | HALT: there is a number of steps after which it stops |
| ∀ | coNP | UNSAT | complement recognizable | the program never stops |
| ∀∃ | $`\Pi_2^P`$ \| for each input, there is an output that fits \| $`\Pi_2`$ | TOTAL: for each input, there is a number of steps |
| is each level larger than the one below? | nobody knows | | yes | |

### Check yourself

1. "The program *c* stops for only finitely many inputs." Write this with quantifiers over whole numbers, before a decidable statement.
2. Why does the proof that the levels are different not work for the polynomial hierarchy?

<details><summary>Answers</summary>

1. There is a number *m* such that for all inputs *w* and all numbers *t*: if *w* is longer than *m*, then *c* does not stop on *w* within *t* steps. This is ∃∀.
2. A diagonal language must be able to *run* all machines of a level. With time limits, a machine that runs all machines with polynomial time needs more than any fixed polynomial itself. So the diagonal language lies outside of the tower. For P and EXP, this is what we wanted. Here, it tells us nothing about neighbors. (And by Theorem 26.10, no other argument of this kind can decide the first step.)

</details>

## From idea to use

**The idea.** Albert Meyer and Larry Stockmeyer introduced the polynomial hierarchy in 1972 [1], in the same paper as the hard question about regular expressions in Chapter 25. They looked for a class for problems such as "is this the shortest expression?". Stockmeyer worked it out in 1976 [2]. Alternating machines were published in 1981 by Ashok Chandra, Dexter Kozen, and Stockmeyer [7].

**Smallest circuits.** How hard is the first question of this chapter? For formulas of a simple form ("or" of "ands"), Christopher Umans proved that finding a shortest one is complete for $`\Sigma_2^P`$ (journal version 2001 [8]). David Buchfuhrer and he proved it for general formulas, with a more generous kind of translation (2011 [9]). In practice, one cannot hope for smallest circuits of real chips. But small pieces are possible. In 2009, researchers used SAT solvers to find small circuits for functions of a few bits, as in the lab, and built circuits for longer inputs from them [10].

**Programs that write programs.** The conversation of Section 26.3 is the core of a method that is called *counterexample-guided inductive synthesis*. In 2006, Armando Solar-Lezama and others used it to complete programs with holes [11]. The programmer writes a program and leaves out some numbers or expressions. The tool finds values for the holes, such that the program is right for all inputs of a certain size. *There is* a filling, *for all* inputs. The older idea of a "superoptimizer", which searches for the shortest machine program for a small function, is from 1987. It tried all programs, and tested them with a few inputs first [12].

**What is not used.** Classes above level 2 or 3 have few practical uses. An alternating machine is a tool for proofs, and nobody builds one. And Theorem 26.10 has no use outside of theory at all. It is a warning sign for researchers: before you believe your proof of P ≠ NP, check whether it would also work with help.

## Summary

- $`\Sigma_k^P`$ contains questions with *k* alternating quantifiers, beginning with ∃. $`\Pi_k^P`$ begins with ∀. All levels together are PH, and PH ⊆ PSPACE.
- If $`\Sigma_k^P = \Pi_k^P`$, all higher levels fall down to this one. If P = NP, everything falls down to P.
- $`\Sigma_{k+1}^P`$ = NP with help from level *k*. In practice, two solvers talk: one guesses, the other one answers with a counterexample.
- Alternating machines have ∃-states and ∀-states. AP = PSPACE, AL = P, APSPACE = EXP.
- There is a helper with $`P^A = NP^A`$ and one with $`P^B \ne NP^B`$. So a proof that would also work with every help cannot decide whether P = NP.

This chapter leaves out complete problems for the higher levels from practice, the relation to counting (Chapter 29 mentions it: Toda's theorem), and the proofs for the arithmetical hierarchy.

## Lab 26: There is ..., for all ...

**Goal.** Win games, find smallest circuits, and defeat 12 programs with one language. **Time:** about 4 hours. You can stop after each part. **Files:** [lab-26.zip](https://leorium.com/toc/downloads/lab-26.zip). Unpack it, and open a terminal in its folder. The solver of Lab 22 is given.

```bash
sh run.sh
```

**Part 1. Predictions (10 minutes).** Fill in `predict.h`.

**Part 2. Games (45 minutes).** Write `mark`. It finds the good situations of a game, as in step 1 of Theorem 26.9, but in linear time. *Hint:* keep a list of good situations whose edges you still have to follow. For each situation, count how many of its next ones are not known to be good.

**Part 3. Two solvers (90 minutes).** Write `block`. An attack is a formula about *x* and *y*. Find *x* such that no *y* makes it true. *Hint:* when the second solver finds an attack *y*, some clause must become false for this *y*. Use one new variable for each clause that can.

**Part 4. The smallest circuit (75 minutes).** Write `circuit`, with the conversation of Figure 26.3. The unknown things are the table of each gate and the places of its two inputs.

**Part 5. A language against programs (45 minutes).** Write `defeat`, the proof of Theorem 26.10(b) as a program.

**Questions to answer afterward.** (a) In Part 3, you could also exclude only the one *x* that was wrong. What happens in the test with 14 variables? (b) In Part 4, a circuit with 3 gates for the majority does not exist. Which rows did your program need for the proof? (c) In Part 5, could a program defeat *you* if it were allowed to ask $`2^n`$ questions?

<details><summary>Solution and answers (open after trying)</summary>

```c
void mark(const Game *g, char *good) {
    int *open = room((size_t)g->n, sizeof(int)), *list = room((size_t)g->n, sizeof(int)), length = 0;
    for (int v = 0; v < g->n; v++) {
        open[v] = g->outs[v];                                         /* the number of next situations that are not known to be good */
        good[v] = g->kind[v] == YES;
        if (good[v]) list[length++] = v;
    }
    for (int i = 0; i < length; i++)                                  /* each good situation comes into the list once */
        for (int e = g->first[list[i]]; e < g->first[list[i] + 1]; e++) {
            const int u = g->from[e];
            open[u]--;
            if (good[u] || (g->kind[u] == FORALL && open[u] > 0)) continue;
            good[u] = 1; list[length++] = u;
        }
    free(open); free(list);
}
```

```c
int block(const Formula *attack, int nx, const int *x, char *safe) {
    Formula ideas;                                                    /* speaks only about x: what must be true so that no known attack works */
    start(&ideas);
    int *mine = room((size_t)attack->vars + 1, sizeof(int)), *lit = room((size_t)attack->n + 1, sizeof(int));      /* mine[v]: the variable of "ideas" for the variable v of "attack" */
    for (int i = 0; i < nx; i++) mine[x[i]] = new_var(&ideas);
    int answer = -1;
    while (answer < 0) {
        char *v = room((size_t)ideas.vars + 1, 1), *w = room((size_t)attack->vars + 1, 1);
        if (!solve(&ideas, v)) answer = 0;                            /* first solver: "I have no idea left" */
        else {
            Formula test = { attack->vars, 0, 0, NULL };              /* the attack, with these values for x */
            for (long i = 0, j = 0; i < attack->n; i++) if (attack->lit[i] == 0) { clause(&test, attack->lit + j, (int)(i - j)); j = i + 1; }
            for (int i = 0; i < nx; i++) { safe[i] = v[mine[x[i]]]; CLAUSE(&test, safe[i] ? x[i] : -x[i]); }
            if (!solve(&test, w)) answer = 1;                         /* second solver: "I cannot attack this" */
            else {                                                    /* "I attack with these values." So at least one clause must become false for them. */
                int size = 0;
                for (long i = 0, j = 0; i < attack->n; i++) {
                    if (attack->lit[i]) continue;
                    int possible = 1;
                    for (long k = j; k < i; k++) { const int l = attack->lit[k]; if (!mine[abs(l)] && w[abs(l)] == (l > 0)) possible = 0; }
                    if (possible) {
                        const int broken = lit[size++] = new_var(&ideas);
                        for (long k = j; k < i; k++) { const int l = attack->lit[k]; if (mine[abs(l)]) CLAUSE(&ideas, -broken, l > 0 ? -mine[l] : mine[-l]); }
                    }
                    j = i + 1;
                }
                clause(&ideas, lit, size);
            }
            done(&test);
        }
        free(v); free(w);
    }
    done(&ideas); free(mine); free(lit);
    return answer;
}
```

```c
int circuit(int n, unsigned table, int gates, Circuit *c) {
    Formula f;
    int type[MAXGATES][4], from[MAXGATES][2][4 + MAXGATES], answer = -1, row = 0;
    start(&f);
    for (int g = 0; g < gates; g++) {                                 /* there is a circuit ... */
        for (int i = 0; i < 4; i++) type[g][i] = new_var(&f);
        for (int k = 0; k < 2; k++) {
            for (int s = 0; s < n + g; s++) from[g][k][s] = new_var(&f);
            clause(&f, from[g][k], n + g);
        }
    }
    while (answer < 0) {                                              /* ... that is right in this row, too */
        int signal[4 + MAXGATES];
        for (int i = 0; i < n; i++) signal[i] = row >> i & 1 ? TRUE : FALSE;
        for (int g = 0; g < gates; g++) {
            const int in[2] = { new_var(&f), new_var(&f) }, out = signal[n + g] = new_var(&f);
            for (int k = 0; k < 2; k++) for (int s = 0; s < n + g; s++) { CLAUSE(&f, -from[g][k][s], -in[k], signal[s]); CLAUSE(&f, -from[g][k][s], in[k], -signal[s]); }
            for (int i = 0; i < 4; i++) {
                const int a = i & 2 ? -in[0] : in[0], b = i & 1 ? -in[1] : in[1];
                CLAUSE(&f, a, b, -type[g][i], out); CLAUSE(&f, a, b, type[g][i], -out);
            }
        }
        CLAUSE(&f, table >> row & 1 ? signal[n + gates - 1] : -signal[n + gates - 1]);
        char *v = room((size_t)f.vars + 1, 1);
        if (!solve(&f, v)) answer = 0;
        else {
            *c = (Circuit){ .n = n, .gates = gates };
            for (int g = 0; g < gates; g++) {
                for (int i = 0; i < 4; i++) c->type[g] |= v[type[g][i]] << i;
                for (int s = 0; s < n + g; s++) { if (v[from[g][0][s]]) c->a[g] = s; if (v[from[g][1][s]]) c->b[g] = s; }
            }
            for (row = 0; row < 1 << n && value(c, row) == (int)(table >> row & 1); row++) { }     /* for all rows? */
            if (row == 1 << n) answer = 1;
        }
        free(v);
    }
    done(&f);
    return answer;
}
```

```c
static const Word *now;                                               /* B until now */
static int words, asked_n, asked;
static Word question[60 * 60 + 20];
static int ask(Word w) {
    if (w.length == asked_n) question[asked++] = w;
    for (int i = 0; i < words; i++) if (now[i].length == w.length && now[i].letters == w.letters) return 1;
    return 0;
}
int defeat(const Program *program, int count, Word *B, int *at) {
    now = B; words = 0;
    for (int k = 0, n = 9; k < count; k++, n += 4) {                  /* 2^9 > 9 * 9 + 20, and the next n is larger than all words before */
        at[k] = asked_n = n; asked = 0;
        if (program[k](n, ask)) continue;                             /* it says "yes": leave this length empty */
        Word w = { n, 0 };                                            /* it says "no": take a word about which it did not ask */
        for (int i = 0; i < asked; ) if (question[i++].letters == w.letters) { w.letters++; i = 0; }
        B[words++] = w;
    }
    return words;
}
```

The predictions are 0, 1, 2, and 0. (For the second one: the question is in $`\Sigma_2^P`$, and if P = NP, then PH = P.)

(a) There are $`2^{14}`$ = 16,384 values for *x*, and in the worst case, you go through all of them. With the hint, each attack in this test usually excludes one eighth of all *x*. (b) In our solution, the rows 0, 3, 2, 1, 5, 4, 6. Row 7 was not necessary. Your rows can be different. (c) Yes. It asks about all words with *n* letters, and its answer is always right.

</details>

## Quiz 26

Allow 2 hours, on paper. Questions 2, 4, 5, 6, 9, and 11 are well-known results or variants of them. Versions of them are in the textbooks [13] and [14].

1. To which class $`\Sigma_k^P`$ or $`\Pi_k^P`$ do these questions belong? Give the smallest one that you can show. (a) Given a formula, is it a shortest one for its function? (b) Given a graph and *k*: can one remove *k* vertices such that the rest cannot be colored with three colors? (c) The edges of a graph are divided into five groups. Two players take turns. In move *i*, a player colors *all* edges of group *i* red or blue. The first player wins if there is a red triangle at the end. Can the first player win?
2. True, false, or unknown? (a) If NP = PSPACE, then PH = NP. (b) $`\Sigma_2^P`$ ≠ $`\Pi_2^P`$. (c) $`P^{TQBF}`$ = PSPACE. (d) If P ≠ NP, then PH ≠ P.
3. *Find the mistake.* "$`NP^{SAT}`$ = NP. For the machine has a certificate anyway. Instead of asking whether a formula is in SAT, put the values of its variables into the certificate."
4. Show: if $`P^{SAT}`$ = NP, then NP = coNP.
5. Let UNIQUE be the set of all formulas for which *exactly one* choice of values makes them true. Show that two questions to SAT are enough to decide UNIQUE.
6. A formula has *n* variables $`x_1, \dots, x_n`$. Read the values as a number in binary, with $`x_1`$ as the highest digit. Show that a fast machine with help from SAT finds the largest number that makes the formula true, with at most *n* + 1 questions.
7. Decide by hand: ∃$`x_1`$ ∃$`x_2`$ ∀*y* ($`x_1`$ ∨ *y*) ∧ ($`x_2`$ ∨ ¬*y*) ∧ (¬$`x_1`$ ∨ ¬$`x_2`$ ∨ *y*). Play the conversation of Section 26.3. Begin with $`x_1 = x_2 = 0`$.
8. A game is given as a finite graph without cycles, with marks ∃, ∀, *yes*, and *no* as in the lab. Describe an alternating machine that uses at most a constant times log *n* cells and decides whether Exists can win from a given vertex. What does Theorem 26.9 say about this problem?
9. Let an alternating machine need polynomial time, begin with an ∃-state, and change the mark at most *k* − 1 times in each run. Show that its language is in $`\Sigma_k^P`$.
10. Suppose that somebody finds a language *K* such that $`P^K = NP^K`$ and *K* is in P. What follows?
11. Show that there is a language *C* such that $`NP^C`$ is not closed under complement. (*Hint:* change the proof of Theorem 26.10. Fix one certificate for which the check says yes.)
12. If P = NP, how does one *find* a shortest formula with the same values as *F* in polynomial time, and not only its length?

<details><summary>Answers</summary>

1. (a) $`\Pi_2^P`$: for all shorter formulas *G*, there are values for which *F* and *G* are different. (b) $`\Sigma_2^P`$: there is a set of *k* vertices such that all colorings of the rest are wrong. (c) $`\Sigma_5^P`$: ∃∀∃∀∃. (If each move colored only *one* edge, one could try all courses in polynomial time, and the question would be in P.)
2. (a) True: NP ⊆ PH ⊆ PSPACE = NP. (b) Unknown. If it were known to be true, we would know P ≠ NP, by Theorem 26.4(b). If it were known to be false, we would know PH = $`\Sigma_2^P`$. (c) True: see the steps 2 and 3 of the proof of Theorem 26.10. (d) True: if PH = P, then NP ⊆ P.
3. This works only for questions with the answer "yes". If the machine claims that a formula is *not* in SAT, the values prove nothing. A machine without help would have to believe the claim. (If all "no" answers had short certificates, too, we would have NP = coNP. Then $`\Sigma_2^P`$ = NP would be right.)
4. $`P^{SAT}`$ is closed under complement: turn the answer around. So NP is closed under complement, too.
5. First question: is *F* satisfiable? If not, say no. Second question: is there a pair of *different* solutions? This is the formula *F*(*x*) ∧ *F*(*y*) ∧ "*x* and *y* are different". The last part is an "or" over all places. (Translate it into clauses with Theorem 20.9 if necessary.) If the answer is yes, say no. Otherwise, say yes.
6. First ask whether *F* is satisfiable. If yes, set $`x_1`$ = 1 and ask whether the rest is still satisfiable. If yes, keep this value, otherwise take $`x_1`$ = 0. Do the same for $`x_2`$, ..., $`x_n`$. The first possible 1 is always better than all later ones together, because $`2^m`$ is larger than the sum of all smaller powers.
7. $`x`$ = (0, 0): it is false for *y* = 0 (first clause). With *y* = 0, one needs $`x_1`$ = 1 and (third clause) $`x_2`$ = 0. $`x`$ = (1, 0): it is false for *y* = 1 (second clause). With *y* = 1, one needs $`x_2`$ = 1. Now the first player needs $`x_1`$ = 1, $`x_2`$ = 0, and $`x_2`$ = 1. This is impossible. So the statement is false.
8. The machine stores the current vertex. At a vertex with ∃ or ∀, it goes to a state with this mark, chooses the next vertex, and checks in the input that there is an edge. If there is none, it says *no* after a choice of Exists, and *yes* after a choice of All: a wrong choice must not help the one who made it. At *yes* and *no*, it stops. Because there are no cycles, every run stops. So the problem is in AL = P. (The lab does it in linear time.) It is also one of the hardest problems in P, in the sense of small memory: in Theorem 26.9, each language in P becomes such a game. (There are no cycles, because the number *i* gets smaller.)
9. For *i* = 1, ..., *k*, let $`t_i`$ contain the choices of the *i*-th part of the run, in which the mark does not change. The check follows the run with these choices. When the mark changes, it goes on with the next $`t_i`$ and ignores the rest of the old one. (Two choices for each step are enough, if one uses more steps. A choice that does not exist is read as the first one.) By induction from the end, a situation at the beginning of part *i* is good if and only if the statement with the quantifiers from *i* on is true. If a run has fewer parts, the last words are ignored.
10. P = NP. For *K* in P, $`P^K`$ = P and $`NP^K`$ = NP: the check can answer the questions itself.
11. We use $`U_C`$, which is in $`NP^C`$, and make sure that its complement is not. The list now contains the pairs of a check $`D_k`$ and a polynomial for the length of the certificate. In round *k*, choose *n* as before, so that the check makes fewer than $`2^n`$ steps on $`1^n`$ and any certificate. *Case 1:* with help from *C* as it is now, there is a certificate for which the check says yes. Fix one. In this run, some word with *n* letters was not asked about. Put it into *C*. The run does not change. So $`1^n`$ is still accepted, although it is in $`U_C`$, so not in the complement. *Case 2:* there is no such certificate. Put nothing into *C*. Then $`1^n`$ is in the complement of $`U_C`$, but it is not accepted. The next *n* must be larger than all words that *any* certificate can ask about. (The number of steps is a limit for their length.) (A complement also contains words that are not of the form $`1^n`$. They do not matter here.)
12. First find the smallest *k* such that the answer to the question for (*F*, *k*) is yes. The question is in $`\Sigma_2^P`$, and so in P. Then find the formula letter by letter: "is there a formula with *k* signs that begins with this word and has the same values as *F*?" This is also in $`\Sigma_2^P`$. For each place, try all signs, and keep one for which the answer is yes. (Names of variables are written with several signs. This changes nothing.)

If you missed question 1, reread Section 26.1; for 2, 4, and 12, 26.2; for 3, 5, 6, and 7, 26.3; for 8 and 9, 26.4; and for 10 and 11, 26.5.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| polynomial hierarchy | 多項式階層 | collapse | 崩塌 |
| alternating Turing machine | 交替式圖靈機 | oracle | 神諭 |
| relativization | 相對化 | counterexample-guided synthesis | 反例引導合成 |
| arithmetical hierarchy | 算術階層 | logic gate | 邏輯閘 |

## References

1. A. R. Meyer and L. J. Stockmeyer, "The Equivalence Problem for Regular Expressions with Squaring Requires Exponential Space", *13th Annual Symposium on Switching and Automata Theory*, 1972, pp. 125–129. [doi:10.1109/SWAT.1972.29](https://doi.org/10.1109/SWAT.1972.29).
2. Larry J. Stockmeyer, "The Polynomial-Time Hierarchy", *Theoretical Computer Science* 3(1), 1976, pp. 1–22. [doi:10.1016/0304-3975(76)90061-X](https://doi.org/10.1016/0304-3975%2876%2990061-X).
3. Theodore Baker, John Gill, and Robert Solovay, "Relativizations of the P =? NP Question", *SIAM Journal on Computing* 4(4), 1975, pp. 431–442. [doi:10.1137/0204037](https://doi.org/10.1137/0204037).
4. Aviezri S. Fraenkel and David Lichtenstein, "Computing a Perfect Strategy for *n* × *n* Chess Requires Time Exponential in *n*", *Journal of Combinatorial Theory, Series A* 31(2), 1981, pp. 199–214. [doi:10.1016/0097-3165(81)90016-9](https://doi.org/10.1016/0097-3165%2881%2990016-9).
5. Scott Aaronson and Avi Wigderson, "Algebrization: A New Barrier in Complexity Theory", *ACM Transactions on Computation Theory* 1(1), 2009, article 2. [doi:10.1145/1490270.1490272](https://doi.org/10.1145/1490270.1490272).
6. S. C. Kleene, "Recursive Predicates and Quantifiers", *Transactions of the American Mathematical Society* 53(1), 1943, pp. 41–73. [doi:10.1090/S0002-9947-1943-0007371-8](https://doi.org/10.1090/S0002-9947-1943-0007371-8).
7. Ashok K. Chandra, Dexter C. Kozen, and Larry J. Stockmeyer, "Alternation", *Journal of the ACM* 28(1), 1981, pp. 114–133. [doi:10.1145/322234.322243](https://doi.org/10.1145/322234.322243).
8. Christopher Umans, "The Minimum Equivalent DNF Problem and Shortest Implicants", *Journal of Computer and System Sciences* 63(4), 2001, pp. 597–611. [doi:10.1006/jcss.2001.1775](https://doi.org/10.1006/jcss.2001.1775).
9. David Buchfuhrer and Christopher Umans, "The Complexity of Boolean Formula Minimization", *Journal of Computer and System Sciences* 77(1), 2011, pp. 142–153. [doi:10.1016/j.jcss.2010.06.011](https://doi.org/10.1016/j.jcss.2010.06.011).
10. Arist Kojevnikov, Alexander S. Kulikov, and Grigory Yaroslavtsev, "Finding Efficient Circuits Using SAT-Solvers", *SAT* 2009, pp. 32–44. [doi:10.1007/978-3-642-02777-2_5](https://doi.org/10.1007/978-3-642-02777-2_5).
11. Armando Solar-Lezama, Liviu Tancau, Rastislav Bodik, Sanjit Seshia, and Vijay Saraswat, "Combinatorial Sketching for Finite Programs", *ASPLOS* 2006, pp. 404–415. [doi:10.1145/1168857.1168907](https://doi.org/10.1145/1168857.1168907).
12. Henry Massalin, "Superoptimizer: A Look at the Smallest Program", *ASPLOS* 1987, pp. 122–126. [doi:10.1145/36177.36194](https://doi.org/10.1145/36177.36194).
13. Michael Sipser, *Introduction to the Theory of Computation*, 3rd edition, Cengage, 2013, Chapters 9 and 10.
14. Dexter C. Kozen, *Theory of Computation*, Springer, 2006.
15. Lance Fortnow and Michael Sipser, "Are There Interactive Protocols for Co-NP Languages?", *Information Processing Letters* 28(5), 1988, pp. 249–251. [doi:10.1016/0020-0190(88)90199-8](https://doi.org/10.1016/0020-0190%2888%2990199-8).
