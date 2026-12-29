# Chapter 20. NP and the Cook-Levin theorem

You get 40 numbers and a target. Is there a group of these numbers with exactly this sum? You try for an hour, and you find nothing. Then a friend writes down eleven of the numbers. You add them up, and one minute later you know: yes, there is.

*Finding* the group was hard. *Checking* it was easy. Many problems from practice have this form: timetables, routes, packing, puzzles, the layout of chips. This chapter gives them a common name, the class **NP**. The question whether finding is really harder than checking is the most famous open question of computer science: is P equal to NP?

We cannot answer it. But we can prove something surprising. There is one problem about small logical formulas, called SAT, that is as hard as every other problem in NP. If you solve this one quickly, you solve all of them quickly. The proof turns a whole run of a machine into one formula. It is not only theory: tools that search for errors in programs do the same thing every day.

By the end of the chapter you should be able to:

- say what NP is, in two ways: with checking, and with guessing;
- show that a problem is in NP;
- use fast translations, and explain what "NP-complete" means;
- prove the theorem of Cook and Levin, and build such a formula with a program;
- explain what is known about P and NP, and what people only believe.

You need Chapters 12, 13, 14, and 19. (Question 11 of the quiz also needs Chapter 15.)

## 20.1 Checking and finding

Here is the problem from the beginning.

**SUBSET-SUM.** Given are whole numbers $`a_1, \ldots, a_k`$ ≥ 0 and a target *s*, all in binary. Is there a group of them (each number used at most once) whose sum is *s*?

There are $`2^k`$ groups. Trying all of them takes too long, already for *k* = 60. But if somebody gives you a group, you only have to add. A group is easy to write down: one bit for each number, 1 for "take it" and 0 for "leave it".

<figure>
<img src="../figures/fig20-1.svg" width="680" alt="The numbers 22, 9, 31, 17, 12, 14 with the certificate 001110: the sum grows to 60. Below, a dot for each of the 64 groups at its sum from 0 to 105; two groups have the sum 60.">
<figcaption><b>Figure 20.1</b> Six numbers with the target 60. Above: one certificate, and the check, which needs six small steps. Below: the sums of all 64 groups. Only two of them hit the target.</figcaption>
</figure>

<div class="thm" id="thm-20-1" data-status="definition" data-uses="19.7">

**Definition 20.1 (NP).** A language *L* over an alphabet Σ is in **NP** if there are a language *R* in P and a polynomial *p*, whose coefficients are whole numbers ≥ 0, with this property: a word *w* ∈ Σ\* is in *L* if and only if there is a word *t* over {0, 1} with at most *p*(|*w*|) letters such that *w*#*t* is in *R*. (The sign # is not in Σ.) Such a word *t* is called a **certificate** for *w*.

</div>

So *R* is the check, and *t* is what your friend writes down. For SUBSET-SUM, *t* has *k* bits.

Compare this with Theorem 13.9. There, a language is recognizable if and only if there is a check for evidence, and the evidence may be as long as it wants. Now the evidence must be short, and the check must be fast. NP is to P what "recognizable" is to "decidable". But there is one large difference. We could *prove* that some recognizable languages are not decidable. For NP and P, nobody has proved such a thing.

Three more examples:

- **Coloring.** Can the vertices of a graph be colored with three colors, such that two neighbors never have the same color? The certificate gives the colors, with two bits for each vertex.
- **Not prime.** Is the number *N* ≥ 2 a product of two smaller numbers? The certificate is a divisor *d* with 1 < *d* < *N*.
- **Sudoku** with $`n^2 \times n^2`$ cells. The certificate is the filled grid.

And here is a question that does not seem to fit: is there *no* group with the sum *s*? What would you write down as evidence? A list of all $`2^k`$ groups is too long. For some inputs, there is a simple reason, for example if *s* is larger than the sum of all numbers. But nobody knows a kind of short certificate that works for *all* inputs and that can be checked in polynomial time. "Yes" and "no" are not treated equally in this definition. We come back to this in Chapter 22.

**The name.** NP does *not* mean "not polynomial". The letters stand for *nondeterministic polynomial time*. This is the older definition, with guessing machines.

<div class="thm" id="thm-20-2" data-status="proved" data-uses="12.5 12.6 19.8 20.1">

**Theorem 20.2 (checking is guessing).** A language *L* is in NP if and only if there are a nondeterministic Turing machine *N* and a polynomial *q* (with whole numbers as coefficients) such that *N* recognizes *L*, and for each word with *n* letters, every run of *N* stops after at most *q*(*n*) steps.

</div>
<div class="proof">

*Idea.* A guessing machine can guess the certificate. And the list of all guesses is itself a certificate.

1. *From checking to guessing.* Let *R* and *p* be as in the definition. We may assume that *p*(*n*) = *c* × $`n^k`$ + *c* with whole numbers *c* and *k* ≥ 1. For every polynomial is at most such a function. We can use this longer limit, if we first change the check: the new check also counts the letters of *t*, and says no if there are more than the *old* limit allows. The machine *N* writes *p*(*n*) marks on a work tape. Then it writes # behind the input and guesses letters 0 or 1, at most one for each mark. At any time, it may stop guessing.
2. Then *N* runs the machine for *R* on *w*#*t* and gives its answer. Some run says yes if and only if a certificate exists. Each run needs a polynomial number of steps, because *w*#*t* has at most *n* + 1 + *p*(*n*) letters.
3. *From guessing to checking.* Let *N* have at most $`2^d`$ rules for each case, for some *d* ≥ 1. We number them with *d* bits. The certificate is a list of at most *q*(*n*) such numbers, one for each step.
4. The check is deterministic. It says no to words that are not of the form *w*#*t*. For *w*#*t*, it does this: run *N* on *w*, and in each step, read the next *d* bits of *t*, and use the rule with this number. Say yes if *N* reaches *yes*. Say no if *N* stops in any other way, if there is no rule with this number, or if the list ends too early. This needs at most a polynomial number of steps in the length of *w*#*t*, because each step uses *d* ≥ 1 letters of *t*.
5. If some run of *N* says yes, its choices are a certificate with at most *d* × *q*(*n*) letters. And if the check says yes, there is a run that says yes.

</div>

<figure>
<img src="../figures/fig20-2.svg" width="680" alt="A tree with three levels. Left means leave the number out, right means take it. The eight sums are 0, 2, 5, 7, 3, 5, 8, 10. Only the path 0, 1, 1 ends with 7.">
<figcaption><b>Figure 20.2</b> A guessing machine for the numbers 3, 5, 2 and the target 7. Each path is a run. A path says yes if the sum is 7. The bits along the colored path, 011, are the certificate.</figcaption>
</figure>

<div class="thm" id="thm-20-3" data-status="proved" data-uses="19.13 20.1">

**Theorem 20.3 (between P and EXP).** Every language in P is in NP, and every language in NP is in EXP.

</div>
<div class="proof">

1. *From P to NP.* Let *L* be in P. The check ignores the certificate: let *R* be the set of all *w*#*t* with *w* ∈ *L* and *t* ∈ {0, 1}\*. If *w* ∈ *L*, the empty word is a certificate.
2. *From NP to EXP.* Try all words *t* over {0, 1} with at most *p*(*n*) letters. These are fewer than $`2^{p(n)+1}`$. For each one, write *w*#*t* on a tape and run the check. This needs at most *r*(*n*) steps for each word, for a polynomial *r*, and we may assume that *r*(*n*) ≥ 1.
3. All together, the time is at most a constant times $`2^{p(n)+1}`$ × *r*(*n*). Because *r*(*n*) ≤ $`2^{r(n)}`$, this is at most a constant times $`2^{p(n)+r(n)+1}`$. The exponent is a polynomial. This is the definition of EXP.

</div>

By Theorem 19.13, P and EXP are different. So at least one of these is true: P is not the same as NP, or NP is not the same as EXP. Nobody knows which. Most people expect both.

### Check yourself

1. Show that this is in NP: given a graph and a number *k*, are there *k* vertices such that each two of them are neighbors?
2. In Definition 20.1, somebody forgets the limit *p*. What class would we get?
3. A problem in NP has certificates with at most 3 log₂ *n* bits for words with *n* ≥ 1 letters. Is it in P?

<details><summary>Answers</summary>

1. The certificate has one bit for each vertex, which says whether the vertex is chosen. The check tests that exactly *k* vertices are chosen, and looks up each pair of them in the list of edges. For *v* vertices, these are at most *v*² pairs. (This problem is called CLIQUE. We need it in Chapter 21.)
2. The certificates could be very long, and the check may use a time that is polynomial in the length of *w*#*t*. Then we get exactly the recognizable languages. By Theorem 13.9, every language of this kind is recognizable. And if a machine *M* recognizes *L*, use *s* signs 0 as a certificate for "*M* accepts *w* after at most *s* steps". The check runs *M* for *s* steps, and this is fast, because *s* is a part of the length.
3. Yes. For the empty word, the machine knows the answer. For *n* ≥ 1, there are fewer than 2 × $`2^{3 \log_2 n}`$ = 2*n*³ possible certificates. Trying all of them, with a polynomial check, is a polynomial method.

</details>

## 20.2 Fast translations

In Chapter 14, we compared problems by translating one into another. Every computable translation was good enough. Now we want to compare the *time*, so the translation itself must be fast.

<div class="thm" id="thm-20-4" data-status="definition" data-uses="14.1 19.7">

**Definition 20.4 (fast translation).** Let *L* be a language over Σ, and *K* a language over Δ. We write *L* ≤ₚ *K* if there is a function *f* from Σ\* to Δ\* such that

- a Turing machine (with any number of tapes) computes *f* in polynomial time, and
- for every word *w* ∈ Σ\*: *w* is in *L* if and only if *f*(*w*) is in *K*.

</div>

The usual name is *polynomial-time reduction*, or *Karp reduction*, after Richard Karp.

<div class="thm" id="thm-20-5" data-status="proved" data-uses="19.8 20.1 20.4">

**Theorem 20.5 (using fast translations).** Let *L* ≤ₚ *K*.

(a) If *K* is in P, then *L* is in P.

(b) If *K* is in NP, then *L* is in NP.

(c) If also *K* ≤ₚ *M*, then *L* ≤ₚ *M*.

</div>
<div class="proof">

1. Let *f* be the translation. Let its machine need at most *c* × $`n^k`$ + *c* steps for words with *n* letters. In each step, it writes at most one letter of the result on its first tape. So *f*(*w*) has at most *n* + *c* × $`n^k`$ + *c* letters. This is a polynomial. (This step is easy to forget. A fast machine cannot write a long word.)
2. *(a)* Calculate *f*(*w*), and decide with the machine for *K* whether it is in *K*. If this machine needs at most *d* × $`m^l`$ + *d* steps for *m* letters, put the limit of step 1 in the place of *m*. A polynomial of a polynomial is a polynomial. (Between the two runs, the machine copies *f*(*w*) to a clean tape and brings the head to its beginning. For this, it goes once over all cells that the first run can have visited. Their number is also at most a polynomial.)
3. *(b)* Let *R* and *p* belong to *K*. A certificate for *f*(*w*) is also the certificate for *w*. The new check calculates *f*(*w*). It says yes if *t* has at most *p*(|*f*(*w*)|) letters *and* *f*(*w*)#*t* is in *R*. By step 1, *p*(|*f*(*w*)|) is at most a polynomial in *n*, because *p* never becomes smaller when its argument grows. We take this polynomial as the new limit. (The check must test the old limit. Otherwise a longer *t* could be in the game, and for longer words *t*, we know nothing about *R*.)
4. *(c)* Use the two translations one after the other. Again by step 1, the time of the second one is a polynomial in *n*. And *w* ∈ *L* if and only if *f*(*w*) ∈ *K*, if and only if *g*(*f*(*w*)) ∈ *M*.

</div>

<div class="thm" id="thm-20-6" data-status="definition" data-uses="20.1 20.4">

**Definition 20.6 (NP-complete).** A language *K* is **NP-hard** if *L* ≤ₚ *K* for *every* language *L* in NP. It is **NP-complete** if it is NP-hard and is itself in NP.

</div>

This is a strong condition. An NP-complete problem contains all the others: timetables, coloring, SUBSET-SUM, and problems that nobody has thought of yet.

<div class="thm" id="thm-20-7" data-status="proved" data-uses="20.3 20.5 20.6">

**Theorem 20.7 (one for all).** (a) Let *K* be NP-complete. Then *K* is in P if and only if P = NP.

(b) If *K* is NP-hard and *K* ≤ₚ *M*, then *M* is NP-hard, too.

</div>
<div class="proof">

1. *(a)* If P = NP, then *K* is in P, because it is in NP. For the other direction, let *K* be in P, and let *L* be any language in NP. Then *L* ≤ₚ *K*, so *L* is in P by Theorem 20.5(a). With Theorem 20.3, P = NP.
2. *(b)* For each *L* in NP, we have *L* ≤ₚ *K* and *K* ≤ₚ *M*. So *L* ≤ₚ *M* by Theorem 20.5(c).

</div>

<figure>
<img src="../figures/fig20-3.svg" width="680" alt="Left: P and the NP-complete problems are two separate areas inside of NP, and NP lies inside of EXP. Right: P and NP are one area, which is also the area of the NP-complete problems, inside of EXP.">
<figcaption><b>Figure 20.3</b> The two possible worlds. Left: P and NP are different, and the NP-complete problems lie outside of P. Right: P = NP. We do not know in which world we live. (On the right, we leave out the empty language and the language of all words. No other language can be translated into them. On the left, NP could also be all of EXP.)</figcaption>
</figure>

Part (b) is a comfortable tool: as soon as we have one NP-hard problem, we get more by translating it. (To show that the new problem is NP-complete, one must also show that it is in NP.) But for the first one, we have to translate *every* language in NP, and we know nothing about it, except that there is a fast machine that checks. So the first problem must be able to speak about machines.

### Check yourself

1. *L* ≤ₚ *K*, and *L* is in P. What do we know about *K*?
2. Somebody proves CLIQUE ≤ₚ *K*, where *K* is a problem at work. Is this good news or bad news for a person who looks for a fast method for *K*?
3. HALT is undecidable. Is it NP-hard?

<details><summary>Answers</summary>

1. Nothing about how hard *K* is. An easy problem can be translated into a hard one, or into another easy one.
2. Bad news, because CLIQUE is NP-complete (Chapter 21). A fast method for *K* would give a fast method for all of NP.
3. Yes. Let *L* be in NP. Write a machine $`M_c`$ that tries all certificates for its input, stops if it finds one, and runs forever if there is none. The translation of *w* is the pair *c*#*w*, with *w* in the code of Chapter 13. It is easy to write, because *c* is always the same. HALT is not NP-complete, because it is not in NP: by Theorem 20.3, everything in NP is decidable.

</details>

## 20.3 Formulas as a language

A **variable** is a name for a value that is true or false. A **literal** is a variable *x* or its opposite ¬*x* ("not *x*"). A **clause** is a list of literals, joined by "or", written ∨. A clause is true if at least one of its literals is true. A **formula** (in this chapter) is a list of clauses, joined by "and", written ∧. It is true if *all* its clauses are true. So an empty clause is false, because it has no true literal, and a formula without clauses is true. In books, this form is called *conjunctive normal form*, or CNF.

For example, (*x* ∨ *y*) ∧ (¬*x* ∨ *y*) ∧ (¬*y* ∨ *z*) is true if *y* and *z* are true. And (*x* ∨ *y*) ∧ (¬*x* ∨ *y*) ∧ (¬*y*) cannot be true: ¬*y* makes *y* false, and then the first clause needs *x*, and the second one needs ¬*x*.

<div class="thm" id="thm-20-8" data-status="definition" data-uses="">

**Definition 20.8 (SAT).** A formula is **satisfiable** if one can choose true or false for each variable such that the formula is true. **SAT** is the set of all satisfiable formulas, written as words. The variables have numbers, which are written in binary.

</div>

SAT is in NP. The certificate gives one bit for each variable that appears in the formula, in the order of their first appearance, and the check goes through the clauses.

A clause is a small thing. What can one say with clauses? More than you might think.

| what we want to say | clauses |
|---|---|
| *a* is true | (*a*) |
| if *a*, then *b* | (¬*a* ∨ *b*) |
| if *a* and *b* and *c*, then *d* | (¬*a* ∨ ¬*b* ∨ ¬*c* ∨ *d*) |
| *a* and *b* are not both true | (¬*a* ∨ ¬*b*) |
| at least one of *a*, *b*, *c* | (*a* ∨ *b* ∨ *c*) |
| exactly one of *a*, *b*, *c* | (*a* ∨ *b* ∨ *c*), (¬*a* ∨ ¬*b*), (¬*a* ∨ ¬*c*), (¬*b* ∨ ¬*c*) |

**Table 20.1** Small sentences as clauses. The third line is the most important one: "if this is so, then that must follow".

Why is the third line right? The sentence "if *a* and *b* and *c*, then *d*" is wrong in only one case: *a*, *b*, *c* are true, and *d* is false. The clause is false in exactly this case.

For "exactly one" of *k* variables, we use one clause with all of them and one clause for each pair. Together these are 1 + *k*(*k* − 1)/2 clauses.

### Check yourself

1. Write "*a* is true if and only if *b* is true" with clauses.
2. Is this formula satisfiable? (*x* ∨ *y* ∨ *z*) ∧ (¬*x* ∨ ¬*y*) ∧ (¬*z*) ∧ (*x* ∨ ¬*y*)
3. Write as clauses: "if *a* or *b*, then *c*."

<details><summary>Answers</summary>

1. (¬*a* ∨ *b*) ∧ (¬*b* ∨ *a*).
2. Yes. *z* must be false. If *y* were true, the last clause would need *x*, and the second one ¬*x*. So *y* is false, and *x* is true.
3. (¬*a* ∨ *c*) ∧ (¬*b* ∨ *c*). There are two cases that must be forbidden: *a* without *c*, and *b* without *c*.

</details>

## 20.4 The run of a machine as a formula

Now comes the main theorem. Stephen Cook published it in 1971 [1] (with another kind of translation; the form that we use came one year later with Karp), and Leonid Levin published a similar theorem in 1973, independently, in the Soviet Union [2].

The idea can be said in one sentence: a step of a Turing machine changes only a small part of the situation, so "this step is right" can be said with small clauses. It is the same reason why machines could be simulated by rules for words and by colored squares in Chapter 15.

Let us look at an example first. The machine that adds 1 (Chapter 12) runs on the input 11. We write its situations one below the other.

<figure>
<img src="../figures/fig20-4.svg" width="680" alt="Seven rows for the times 0 to 6 and thirteen columns for the cells -6 to 6. The machine goes right over 11, turns around, writes 0 and 0 and then 1, and is in the state yes at time 6.">
<figcaption><b>Figure 20.4</b> The run on 11, with <i>T</i> = 6 steps. For each row and each symbol of a cell there is a variable. The colored cell shows the head. Right: some of the variables that are true. Below: one rule of the machine, as three clauses for time 4 and cell 0.</figcaption>
</figure>

We use three kinds of variables:

- *cell*[*i*, *j*, *s*]: at time *i*, cell *j* contains the symbol *s*;
- *head*[*i*, *j*]: at time *i*, the head is on cell *j*;
- *state*[*i*, *q*]: at time *i*, the state is *q*.

<div class="thm" id="thm-20-9" data-status="proved" data-uses="12.1 19.8 20.1 20.2 20.4 20.6 20.8">

**Theorem 20.9 (Cook and Levin).** SAT is NP-complete.

</div>
<div class="proof">

*Idea.* The formula says: "There is a certificate, and this is the run of the checking machine on it, and the run ends in *yes*."

1. SAT is in NP, as we have seen. Now let *L* be any language in NP, with *R* and *p* as in Definition 20.1. We must translate each word *w* into a formula that is satisfiable if and only if *w* ∈ *L*.
2. *The machine.* As in step 1 of the proof of Theorem 20.2, we may assume that *p*(*n*) = *c*′ × $`n^{k'}`$ + *c*′ ≥ 1: we take a larger limit, and the check *R* itself refuses certificates that are longer than the old limit. Now fix this *R*. By Theorem 19.8, a machine *V* with *one* tape decides *R* in time *c* × $`m^k`$ for words with *m* ≥ 1 letters, where *c* ≥ 1 and *k* ≥ 1 are whole numbers. In the picture, every run gets the same number of rows. So if *V* stops early, we repeat its last situation: for the states *yes* and *no*, we use the rules "stay, and change nothing". (These rules belong to the picture. *V* itself stops.)
3. *The size of the picture.* Let *w* have *n* letters, and let *P* = *p*(*n*). For each certificate *t* with at most *P* letters, the word *w*#*t* has at most *n* + 1 + *P* letters. Let *T* = *c* × (*n* + 1 + *P*)$`^k`$. So after *T* steps, *V* is in *yes* or in *no*. And *T* is at least *n* + 1 + *P*.
4. The head begins on cell 0. In *T* steps, it cannot leave the cells −*T* to *T*. So the picture has the rows *i* = 0, ..., *T* and the columns *j* = −*T*, ..., *T*. The word *w*#*t* begins in cell 0. So the sign # is in cell *n* (for the empty word, this is cell 0), and the certificate begins in cell *n* + 1.
5. *Clauses 1: each row is a situation.* For each *i* and *j*: exactly one of the variables *cell*[*i*, *j*, *s*] is true. For each *i*: exactly one of the variables *head*[*i*, *j*] is true, and exactly one of the variables *state*[*i*, *q*].
6. *Clauses 2: the beginning.* *state*[0, *start*] and *head*[0, 0] are true. The cells 0 to *n* contain *w*#. For this, there are *n* + 1 clauses, one for each cell, and each has only one literal. The cells *n* + 1 to *n* + *P* are for the certificate. Each of them contains 0, 1, or a blank: for this, there is one clause with three literals for each of these cells. And after a blank, there are only blanks: (¬*cell*[0, *j*, \_] ∨ *cell*[0, *j* + 1, \_]) for *j* = *n* + 1, ..., *n* + *P* − 1. All other cells are blank: one clause with one literal for each.
7. *Clauses 3: where the head is not, nothing changes.* For all *i* < *T*, all *j*, and all symbols *s*: if *cell*[*i*, *j*, *s*] and not *head*[*i*, *j*], then *cell*[*i* + 1, *j*, *s*]. As a clause: (¬*cell*[*i*, *j*, *s*] ∨ *head*[*i*, *j*] ∨ *cell*[*i* + 1, *j*, *s*]).
8. *Clauses 4: where the head is, the rule is used.* For all *i* < *T*, all *j*, and each rule *q*, *s* → *q*′, *s*′, *D*: if *state*[*i*, *q*] and *head*[*i*, *j*] and *cell*[*i*, *j*, *s*], then *state*[*i* + 1, *q*′], and *cell*[*i* + 1, *j*, *s*′], and *head*[*i* + 1, *j* + *d*]. Here *d* is −1, 0, or 1 for L, S, or R. These are three clauses with four literals each. (If *j* + *d* is outside of the picture, we leave out the third one.) For *yes* and *no*, there are the rules from step 2 that change nothing.
9. *Clauses 5: the end.* *state*[*T*, *yes*] is true.
10. *If w is in L, the formula is satisfiable.* There is a certificate *t* with at most *P* letters. Run *V* on *w*#*t* for *T* steps, and give each variable the value that it has in this run. All clauses are true: the clauses 1 to 4 describe what a run is, and *V* accepts, so it is in *yes* after *T* steps.
11. *If the formula is satisfiable, w is in L.* Take values for which all clauses are true. By the clauses 1, each row *i* describes one symbol for each cell, one place of the head, and one state. By the clauses 2, row 0 is the beginning of the run of *V* on *w*#*t*, where *t* consists of the signs in the cells from *n* + 1 up to the first blank. So *t* is a word over {0, 1} with at most *P* letters.
12. We show by induction: for each *i* ≤ *T*, row *i* is the situation of this run after *i* steps. For *i* = 0, this is step 11. Let it be true for some *i* < *T*. The head is on a cell *j* with |*j*| ≤ *i* < *T*. By the clauses 3, all other cells keep their symbols. By the clauses 4 for the state, the place, and the symbol of row *i*, row *i* + 1 has the right symbol in cell *j*, the right state, and the right place of the head. (|*j* + *d*| ≤ *T*, so the clause for the head is there.) By the clauses 1, there is nothing else in row *i* + 1. So it is the next situation.
13. By the clause 5, *V* is in *yes* after *T* steps. So *V* accepts *w*#*t*, and *w* is in *L*.
14. *The translation is fast.* The numbers of symbols and of states of *V* do not depend on *w*. There are (*T* + 1)(2*T* + 1) cells in the picture. The clauses 1 for the cells, and the clauses 3 and 4, are at most a constant number for each cell. For the head, "exactly one" of 2*T* + 1 variables needs 1 + (2*T* + 1)*T* clauses in each row. So there are *O*(*T*³) clauses. Only the *T* + 1 long clauses for the head have more than a constant number of literals, and each has 2*T* + 1. The numbers of the variables have *O*(log *T*) digits. So the whole formula has *O*(*T*³ log *T*) signs. How does a machine write it? It calculates *P* and *T* from *n* with a fixed number of additions and multiplications. It keeps *T*, *i*, *j*, and the number of a variable in binary on work tapes, counts through all cases, and writes one clause after the other on another tape. For each sign of the formula, it needs at most a polynomial number of steps. *T* is at most a polynomial in *n*, so all this is polynomial.

</div>

Read step 12 once more. It is the heart of the proof. The formula has no idea what a "run" is. But each small clause forbids one kind of wrong step, and all together, they leave only one possibility for each row, if the first row is given. The only freedom is in the certificate.

**How large is such a formula?** Table 20.2 gives the numbers for a small machine. It solves SUBSET-SUM for the target 7 and small numbers, and it has 18 states and four symbols. The number of clauses for the head grows like *T*³. So this formula is good for a proof, but in practice, one uses shorter ones. Cook himself showed in 1988 how to use only about *T* log *T* clauses [3].

| steps *T* | variables | clauses |
|--:|--:|--:|
| 14 | 2,445 | 100,154 |
| 100 | 103,323 | 6,605,366 |
| 1,000 | 10,033,023 | 2,457,352,166 |

**Table 20.2** The size of the formula for a machine with 18 states and four symbols, for the word with holes that comes next. (The numbers are for the machine of the program `code/ch20/tools.py`.)

**An example with a certificate.** In the lab, the certificate stands not behind the input, but in holes *between* its letters. This makes the machine simple. The numbers 3, 5, and 2 are written as ?xxx?xxxxx?xx, and each ? stands for "0 or 1". The machine walks once over the word. Its state remembers how many letters x it has counted behind a 1.

<figure>
<img src="../figures/fig20-5.svg" width="680" alt="Above, the word with three holes. Below, the solver has filled in 0, 1, 1. The states count the letters behind a 1: from 0 to 7, and then yes.">
<figcaption><b>Figure 20.5</b> Which of the numbers 3, 5, 2 have the sum 7? Above: the question. Below: row 0 of the solution that a SAT solver found, and the state of the machine on each cell. The solver knows nothing about sums. It only made all clauses true.</figcaption>
</figure>

If we ask for the sum 6 instead, the solver says that the formula cannot be true. This is right: the possible sums are 0, 2, 3, 5, 5, 7, 8, and 10.

### Check yourself

1. In the clauses 2, somebody forgets the rule "after a blank, there are only blanks". Which step of the proof fails?
2. In the clauses 4, why do we not need a clause that says "all other states are false"?
3. Somebody forgets the clauses 3. Give a machine and a word *w* that is not in the language, such that the formula is satisfiable.

<details><summary>Answers</summary>

1. Step 11. The cells could contain 01\_1, for example. This is not the beginning of a run on a word *w*#*t*, and *V* may do anything on such a tape. We know nothing about it.
2. The clauses 1 say that exactly one state is true in each row.
3. Take a machine that goes to the right, says yes if it finds a letter *b*, and says no at the first blank. Let *w* = *aa*. (To keep it short, we need no certificate.) Without the clauses 3, the second cell may contain *a* in row 0 and *b* in row 1, although the head was on the first cell. So the formula is satisfiable, but the machine says no.

</details>

## 20.5 Short clauses

For the translations in the next chapter, it is good if the clauses are short. **3-SAT** is the set of all satisfiable formulas in which each clause has *at most three* literals.

<div class="thm" id="thm-20-10" data-status="proved" data-uses="20.7 20.8 20.9">

**Theorem 20.10 (three literals are enough).** 3-SAT is NP-complete.

</div>
<div class="proof">

*Idea.* Cut a long clause into pieces. A new variable says: "somebody further to the right will do it".

1. 3-SAT is in NP, for the same reason as SAT. We show SAT ≤ₚ 3-SAT. Then Theorem 20.7(b) and Theorem 20.9 say that it is NP-hard. (A word that is not a formula becomes the formula (*x*) ∧ (¬*x*), which is not satisfiable.)
2. Clauses with at most three literals stay as they are. Take a clause ($`l_1`$ ∨ $`l_2`$ ∨ ... ∨ $`l_k`$) with *k* ≥ 4. We use *k* − 3 new variables $`z_2, z_3, \ldots, z_{k-2}`$, which appear nowhere else. The new clauses are: ($`l_1`$ ∨ $`l_2`$ ∨ $`z_2`$), then (¬$`z_{i-1}`$ ∨ $`l_i`$ ∨ $`z_i`$) for *i* = 3, ..., *k* − 2, and at the end (¬$`z_{k-2}`$ ∨ $`l_{k-1}`$ ∨ $`l_k`$).
3. *If the old clause is true, the new variables can be chosen so that all new clauses are true.* Let $`l_j`$ be a true literal. Let $`z_i`$ be true for all *i* < *j*, and false for all *i* ≥ *j*. The clause with $`l_j`$ is true. Each clause to the left of it ends with a variable $`z_i`$ with *i* < *j*, which is true. Each clause to the right of it begins with ¬$`z_{i-1}`$ with *i* − 1 ≥ *j*, which is true.
4. *If all new clauses are true, the old clause is true.* Suppose that all $`l_1, \ldots, l_k`$ are false. Then the first new clause makes $`z_2`$ true. Each clause in the middle, for *i* = 3, ..., *k* − 2, passes this on from $`z_{i-1}`$ to $`z_i`$. (For *k* = 4, there is no such clause.) So $`z_{k-2}`$ is true, and the last clause is false. This is a contradiction.
5. We do this for each long clause, each time with new variables. So the new formula is satisfiable if and only if the old one is. A clause with *k* literals becomes *k* − 2 clauses. So the number of literals grows at most by a constant factor. The numbers of the new variables follow after the largest old one, so they have at most as many digits as the whole old formula. All this is done in polynomial time.

</div>

<figure>
<img src="../figures/fig20-6.svg" width="680" alt="The clause l1 or ... or l6 as four clauses: l1, l2, z2; not z2, l3, z3; not z3, l4, z4; not z4, l5, l6. Only l4 is true. z2 and z3 are true, z4 is false.">
<figcaption><b>Figure 20.6</b> A clause with six literals becomes four clauses with three literals. Here only <i>l</i><sub>4</sub> is true. The new variables pass the question to the right, until the clause with <i>l</i><sub>4</sub> answers it.</figcaption>
</figure>

What about at most *two* literals? This problem is in P. A clause (*a* ∨ *b*) says: if ¬*a*, then *b*, and if ¬*b*, then *a*. So a formula with two literals in each clause is a graph with arrows, and one can use the method for paths from Theorem 19.9. Question 10 of the quiz shows how. So the border between easy and probably hard lies between 2 and 3.

### Check yourself

1. Cut the clause (*a* ∨ ¬*b* ∨ *c* ∨ *d* ∨ ¬*e*) into clauses with three literals.
2. Why do the new variables of different clauses have to be different?

<details><summary>Answers</summary>

1. (*a* ∨ ¬*b* ∨ $`z_2`$) ∧ (¬$`z_2`$ ∨ *c* ∨ $`z_3`$) ∧ (¬$`z_3`$ ∨ *d* ∨ ¬*e*).
2. The choice of $`z_i`$ in step 3 depends on which literal of *this* clause is true. Another clause may need the opposite choice.

</details>

## 20.6 Deciding, finding, and the big question

NP is about questions with the answer yes or no. In practice, you do not want to hear "yes, there is a timetable". You want the timetable. For SAT, this makes no difference.

<div class="thm" id="thm-20-11" data-status="proved" data-uses="19.8 20.8 20.9">

**Theorem 20.11 (if P = NP, one can also find).** Suppose that P = NP. Let *L* be in NP, with a check *R* and a polynomial *p*. Then there is a machine that needs only polynomial time, and that writes a certificate for each word *w* ∈ *L*.

</div>
<div class="proof">

*Idea.* Ask for the first bit, then for the second bit, and so on.

1. *For SAT.* If P = NP, a fast machine decides SAT. Let *F* be a formula, and let $`x_1, \ldots, x_v`$ be the variables that appear in it. First ask whether *F* is satisfiable. If not, stop. If yes, ask whether *F* together with the clause ($`x_1`$) is satisfiable. If yes, keep this clause. If no, add (¬$`x_1`$) instead. In both cases, the new formula is satisfiable, because *F* is true for some values, and $`x_1`$ is true or false there.
2. Go on with $`x_2`$, and so on. After these *v* questions, the value of each variable is fixed, and the formula is still satisfiable. So these values make *F* true. These are *v* questions about formulas that are only a little longer than *F*.
3. *For L.* Translate *w* into the formula *F* of Theorem 20.9, with the check *R*. Find values for *F* as in steps 1 and 2. By step 11 of that proof, the certificate can be read from row 0. (If *w* is not in *L*, then *F* is not satisfiable, and the machine stops in step 1.)

</div>

This is a statement about P = NP as a whole. For a single problem, finding may be much harder than deciding. "Is *N* a product of two smaller numbers?" is in P (Theorem 19.10), but no polynomial method is known that finds the two numbers.

So "P = NP" would mean: whenever a *short* solution can be checked quickly, it can be found quickly. This would change the world of computing. For example, public-key cryptography, which protects the traffic in the web, would not be possible in its present form: the secret key is a short solution, and with the public key, one can check it in polynomial time. The same holds for mathematics, if proofs are written in a form that a machine checks in polynomial time: then a program could find a proof with *n* signs in a time that is polynomial in *n*, if there is one. (Polynomial does not always mean fast in practice. But for a start, the wall would be gone.)

**What do we know?** Very little.

- We know that P is a part of NP, and NP is a part of EXP, and that P and EXP are different.
- We do not know any proof that some problem in NP needs more than polynomial time. In fact, for SAT, nobody has proved even that a machine with several tapes needs more than, say, *n*² steps.
- The diagonal method of Chapters 13 and 19 is not enough. We will see why in Chapter 26.

The Clay Mathematics Institute made this question one of its seven Millennium Problems in the year 2000, with a prize of one million dollars [4].

**What do people believe?** William Gasarch asked people in the field in three polls. In the last one, taken in 2018 and published in 2019, 109 of 124 people (88 percent) said that P and NP are different [5]. The main reason is experience. Very many NP-complete problems are known, from many fields, and in more than 50 years, no polynomial method for any of them has become known. But this is a belief and not a proof.

**A belief that may have fallen.** For a long time, most people in the field also believed something stronger: that for 3-SAT with *n* variables, every method needs at least $`c^n`$ steps on some inputs, for some constant *c* > 1. (Here and below, we leave out factors that are polynomial in the length of the formula.) This is called the *exponential time hypothesis*, and many other results were built on it. On October 26, 2026, the companies OpenAI and Anthropic each published a method, found by their AI models, that is claimed to be faster than $`c^n`$ for *every* *c* > 1. For both, a proof was published that is reported to pass the check of a program. When we write this (December 2026), experts are still examining the work [14], [15]. If it is right, the hypothesis is false. But three things stay as they are. The claimed methods are not polynomial. According to [15], they would be faster than the old ones only for inputs of an astronomical size. And P against NP is still open. Section 24.7 tells more of this story.

**A warning.** "NP-complete" does not mean "hopeless". It is a statement about the *worst* inputs and about *exact* solutions. Chapter 22 shows programs that solve formulas with a million variables, if the formulas come from practice.

### Check yourself

1. Somebody shows a program for SAT that needs $`1.3^n`$ steps, where *n* is the number of variables. (More exactly: $`1.3^n`$ × $`m^d`$ steps, where *m* is the length of the formula, and *d* is a constant.) Does this show P = NP?
2. Suppose somebody proves that SUBSET-SUM needs at least $`2^{k/100}`$ steps, for *k* numbers and a target with at most 2*k* digits each. What follows for P and NP?

<details><summary>Answers</summary>

1. No, this is still exponential. But it is much better than $`2^n`$. For *n* = 100, $`1.3^n`$ is about 2.5 × 10¹¹, and $`2^n`$ is about 1.3 × 10³⁰. (For 3-SAT, methods with about $`1.31^n`$ steps are known [14]. For the newest claims, see above.)
2. The input has a length of at most a constant times *k*², and $`2^{k/100}`$ is more than any polynomial in *k*². So SUBSET-SUM would not be in P. It is in NP, so P and NP would be different.

</details>

## From idea to use

**The idea.** In 1956, Kurt Gödel wrote a letter to John von Neumann. He asked how fast a machine can find out whether a statement of logic has a proof with at most *n* signs, and whether a linear or quadratic number of steps could be enough. The letter became known only much later [6]. In 1971, Cook published his theorem at a conference [1]. In 1972, Karp showed that 21 well-known problems are all equally hard in this sense [7]. This made many people interested, because these were problems from practice. In the Soviet Union, people had studied the question under the name *perebor*, which means searching through all possibilities [8].

**A run as a formula, in practice.** In 1999, Armin Biere, Alessandro Cimatti, Edmund Clarke, and Yunshan Zhu used the same construction to look for errors in the design of circuits [9]. Write down the first *k* steps of the circuit as a formula, and add: "and in one of these steps, something bad happens". If a SAT solver finds values, they are a run that shows the error. If it finds none, there is no such error within *k* steps. This is called **bounded model checking**. The tool CBMC does this for C programs [10]. It is the proof of the Cook-Levin theorem as a product: variables for each time, clauses for each step, and a certificate, which is the input that makes the program fail. You will build a small one in Chapter 23.

**Knowing when to stop.** The most common use of this chapter is a decision. A programmer needs an exact and fast method for some planning problem. If the problem turns out to be NP-hard, it is not a good plan to go on looking for a method that is always fast and always exact. One can use a SAT solver or another tool that searches cleverly, one can accept a solution that is only good, or one can use a special property of the own inputs. Chapter 21 trains this decision.

**What is not used.** We know of no tool that uses the formula in the form of Theorem 20.9, with a Turing machine inside. Real tools translate circuits and programs directly. The theorem says that this is always possible. It does not say that it is a good way.

## Summary

- NP is the class of problems whose solutions can be checked in polynomial time, if somebody gives us a short certificate. Guessing machines give the same class.
- P is a part of NP, and NP is a part of EXP. Whether P = NP is not known.
- A fast translation *L* ≤ₚ *K* carries fast methods from *K* back to *L*, and hardness from *L* to *K*.
- A problem in NP is NP-complete if every problem in NP can be translated into it. If one of them is in P, all are.
- SAT is NP-complete (Cook and Levin). The formula has variables for each cell, the head, and the state at each time, and its small clauses forbid every wrong step.
- 3-SAT is NP-complete, too. With two literals in each clause, the problem is in P.
- If P = NP, one can also *find* certificates in polynomial time.

This chapter leaves out Levin's version with tiles in detail. (Question 11 shows its idea.) It also leaves out the other kind of fast translation, in which a program may ask several questions, as in Definition 14.9.

## Lab 20: A machine becomes a formula

**Goal.** Write a compiler from Turing machines to formulas, and a small SAT solver. Then let the solver find a run. **Time:** about 5 hours. You can stop after Part 3 and still have a complete exercise. **Files:** [lab-20.zip](https://leorium.com/toc/downloads/lab-20.zip). Unpack it, and open a terminal in its folder.

```bash
sh run.sh
```

**Part 1. Predictions (10 minutes).** Fill in `predict.h`.

**Part 2. Exactly one (15 minutes).** Write `exactly_one`.

**Part 3. A solver (110 minutes).** Write `solve`. Begin like this: if a clause has only one literal that is not false, this literal must be true. Repeat this as long as possible. If nothing more follows, choose a value for the variable with the smallest number that has none, and go on. If a clause becomes false, go back to the last choice, and try the other value. *Hint:* keep for each literal a list of the clauses in which it appears.

**Part 4. The compiler (75 minutes).** Write `translate`, with the five kinds of clauses of Theorem 20.9. In the lab, the certificate stands in holes, which are written as `?`.

**Part 5. Read the run (20 minutes).** Write `read_row`. The test compares each row with a real run.

**Part 6. Short clauses (30 minutes).** Write `three`, as in Theorem 20.10.

**Questions to answer afterward.** (a) For a word without holes, your solver does not need a single choice. Why? (b) How could you use your program to run a machine *backward*: given the tape at the end, find an input? (c) Your solver says that a formula cannot be true. Why is this harder to believe than the answer "yes"?

<details><summary>Solution and answers (open after trying)</summary>

```c
void exactly_one(Formula *f, const int *x, int k) {
    for (int a = 0; a < k; a++) add(f, x[a]);                       /* at least one */
    add(f, 0);
    for (int a = 0; a < k; a++)
        for (int b = 0; b < a; b++) { add(f, -x[a]); add(f, -x[b]); add(f, 0); }    /* no two */
}
```

```c
/* For each literal, a list of the clauses that contain it. If the literal becomes false, only these clauses must be looked at.
   left[c] counts the literals of clause c that are not false. */
int solve(const Formula *f, char *value) {
    const int V = f->vars;
    long clauses = 0;
    for (long i = 0; i < f->n; i++) clauses += f->lit[i] == 0;
    long *first = calloc((size_t)(2 * V + 3), sizeof *first), *in = malloc((size_t)(f->n + 1) * sizeof *in), *begin = malloc((size_t)(clauses + 1) * sizeof *begin);
    int *left = calloc((size_t)(clauses + 1), sizeof *left), *trail = malloc((size_t)(V + 1) * sizeof *trail), *tried = calloc((size_t)(V + 1), sizeof *tried);
    long *at = first + V + 1;                                       /* at[l]: where the list of literal l begins. l goes from -V to V. */
    int known = 0, done = 0, answer = 1;
    memset(value, -1, (size_t)V + 1);
    for (long i = 0; i < f->n; i++) if (f->lit[i]) at[f->lit[i]]++;
    for (int l = -V + 1; l <= V + 1; l++) if (l <= V) at[l] += at[l - 1];           /* now at[l] is the end of the list */
    for (long i = f->n - 1, c = clauses; i >= 0; i--) {
        if (f->lit[i] == 0) c--;
        else { in[--at[f->lit[i]]] = c; left[c]++; }
        begin[c] = i;
    }
#define END(l) ((l) == V ? f->n - clauses : at[(l) + 1])
#define TRUE_NOW(l) (value[abs(l)] == ((l) > 0))
#define SET(l) (value[abs(l)] = (l) > 0, trail[known++] = (l))
    for (long c = 0; c < clauses && answer; c++) {                  /* clauses with one literal */
        if (left[c] == 0) answer = 0;
        else if (left[c] == 1) {
            const int l = f->lit[begin[c]];
            if (value[abs(l)] < 0) SET(l);
            else if (!TRUE_NOW(l)) answer = 0;
        }
    }
    for (int next = 1; answer; ) {
        int wrong = 0;
        while (done < known) {                                      /* unit propagation */
            const int l = -trail[done++];
            for (long k = at[l]; k < END(l); k++) {
                const long c = in[k];
                if (--left[c] > 1) continue;
                int open = 0, good = 0;
                for (long i = begin[c]; f->lit[i]; i++) {
                    if (value[abs(f->lit[i])] < 0) open = f->lit[i];
                    else if (TRUE_NOW(f->lit[i])) good = 1;
                }
                if (good) continue;
                if (open) SET(open); else wrong = 1;
            }
            if (wrong) break;
        }
        if (!wrong) {
            while (next <= V && value[next] >= 0) next++;
            if (next > V) break;
            tried[known] = 1;                                       /* a free choice: first true */
            SET(next);
            continue;
        }
        for (;;) {                                                  /* go back to the last choice that was tried only with true */
            if (known == 0) { answer = 0; break; }
            const int l = trail[--known], choice = tried[known];
            value[abs(l)] = -1; tried[known] = 0;
            if (known < done) for (long k = at[-l]; k < END(-l); k++) left[in[k]]++;
            if (choice) { done = known; next = 1; SET(-l); break; }
        }
    }
    free(first); free(in); free(begin); free(left); free(trail); free(tried);
    return answer;
}
```

```c
Size translate(const Machine *m, const char *w, const char *symbols, int T, Formula *f) {
    const Size z = { T, (int)strlen(symbols), m->states };
    const int n = (int)strlen(w);
    int x[1000];
#define NUMBER(c) ((int)(strchr(symbols, (c)) - symbols))
    for (int i = 0; i <= T; i++) {                                  /* 1. each cell has one symbol, and there is one head and one state */
        for (int j = -T; j <= T; j++) {
            for (int s = 0; s < z.symbols; s++) x[s] = cell(z, i, j, s);
            exactly_one(f, x, z.symbols);
        }
        for (int j = -T; j <= T; j++) x[j + T] = head(z, i, j);
        exactly_one(f, x, 2 * T + 1);
        for (int q = 0; q < z.states; q++) x[q] = state(z, i, q);
        exactly_one(f, x, z.states);
    }
    add(f, state(z, 0, START)); add(f, 0);                          /* 2. the beginning */
    add(f, head(z, 0, 0)); add(f, 0);
    for (int j = -T; j <= T; j++) {
        const char c = 0 <= j && j < n ? w[j] : '_';
        if (c == '?') { add(f, cell(z, 0, j, NUMBER('0'))); add(f, cell(z, 0, j, NUMBER('1'))); }
        else add(f, cell(z, 0, j, NUMBER(c)));
        add(f, 0);
    }
    for (int i = 0; i < T; i++)
        for (int j = -T; j <= T; j++)
            for (int s = 0; s < z.symbols; s++) {
                add(f, -cell(z, i, j, s)); add(f, head(z, i, j)); add(f, cell(z, i + 1, j, s)); add(f, 0);    /* 3. no head, no change */
                for (int q = 0; q < z.states; q++) {                /* 4. the rules. In yes and in no, nothing changes. */
                    const Rule r = q == YES || q == NO ? (Rule){ symbols[s], 0, (short)q } : m->rule[q][(int)symbols[s]];
                    const int then[3] = { state(z, i + 1, r.next), cell(z, i + 1, j, NUMBER(r.write)), j + r.move < -T || j + r.move > T ? 0 : head(z, i + 1, j + r.move) };
                    for (int k = 0; k < 3; k++) if (then[k]) {
                        add(f, -state(z, i, q)); add(f, -head(z, i, j)); add(f, -cell(z, i, j, s)); add(f, then[k]); add(f, 0);
                    }
                }
            }
    add(f, state(z, T, YES)); add(f, 0);                            /* 5. the end */
    return z;
}
```

```c
/* (a or b or c or d or e) becomes (a or b or n) and (not n or c or m) and (not m or d or e), with new variables n and m. */
void three(const Formula *f, Formula *out) {
    out->vars = f->vars;
    for (long i = 0; i < f->n; i++) {
        long k = i;
        while (f->lit[k]) k++;
        int old = 0;                                                /* the last new variable */
        while (k - i + (old != 0) > 3) {
            const int fresh = out->vars + 1;
            if (old) add(out, -old); else add(out, f->lit[i++]);
            add(out, f->lit[i++]); add(out, fresh); add(out, 0);
            old = fresh;
        }
        if (old) add(out, -old);
        while (i < k) add(out, f->lit[i++]);
        add(out, 0);
    }
}
```

The predictions are 0, 46, 2, and 0.

(a) Row 0 is fixed by clauses with one literal. Then the clauses 3 and 4 have only one literal left that can be true, and they fix row 1, and so on. The solver follows the run, step by step, as in the induction of step 12. (b) Put holes into the whole input, and add clauses that fix the cells of the last row. The solver looks for an input that leads there. For a machine that multiplies two numbers, this would find factors, so do not expect that it is always fast. (c) For "yes", the solver gives values, and you can check them in a moment. For "no", it gives nothing. You must trust the program. In Chapter 22, the solver will write down a proof.

</details>

## Quiz 20

Allow 90 minutes, on paper. Questions 1(b), 4, 5, 6, 10, and 11 are well-known results, like Theorem 20.11. Versions of them are in the textbooks [11], [12], and [13].

1. Which of these problems are in NP? Give the certificate, or say what the difficulty is. (a) Given a graph, is there a round trip that visits each vertex exactly once? (b) Given two graphs, are they the same graph with other names for the vertices? (c) Given a chess-like game and a position, can White win, whatever Black does?
2. True or false? (a) Every NP-complete problem is NP-hard. (b) If *L* ≤ₚ *K* and *K* ≤ₚ *L*, then *L* = *K*. (c) If P ≠ NP, then no NP-complete problem is in P. (d) If P ≠ NP, then every problem that is in NP and not in P is NP-complete.
3. *Find the mistake.* "SUBSET-SUM is in P. Make a table with *s* + 1 fields, one for each possible sum. For each number, go once over the table, and mark the sums that one can reach. These are *k* × (*s* + 1) steps, so this is polynomial."
4. Show: if *K* and *L* are in NP, then *K* ∪ *L*, *K* ∩ *L*, and *KL* are in NP.
5. Show that NP is closed under the star: if *L* is in NP, so is *L*\*.
6. Suppose that P = NP. Show that then *every* language in P is NP-complete, except for two.
7. How many clauses does the formula of Theorem 20.9 need in order to say that each cell contains exactly one symbol, for *T* = 10 and 4 symbols?
8. In the proof of Theorem 20.9, somebody replaces the clauses 5 by "*state*[*i*, *yes*] is true for at least one *i*". Is the proof still right?
9. In the proof of Theorem 20.9, the machine *V* is deterministic. Change the construction so that it works directly with a guessing machine *N* with one tape that has at most two rules for each case, without a certificate on the tape. Which clauses change, and which new variables do you need?
10. In **2-SAT**, each clause has one or two literals. (With an empty clause, the answer is clearly no.) Draw a graph whose vertices are all literals. For each clause (*a* ∨ *b*), draw the arrows ¬*a* → *b* and ¬*b* → *a*. (For a clause (*a*), take *b* = *a*.) (a) Show: if there is a path from *x* to ¬*x* and also a path from ¬*x* to *x*, the formula is not satisfiable. (b) Show: if there is no such variable *x*, it is satisfiable. (c) Conclude that 2-SAT is in P.
11. Take a finite set of Wang tiles (Chapter 15), one marked square, and an odd number *n*, written as *n* signs 1. The question is: can one cover a floor with *n* rows and *n* columns, such that the marked square is in the middle of the lowest row, and the lower edge of the floor has only the color "ground"? Show that this is in NP. Explain, without details, why it is NP-hard.
12. SAT is in NP. Is the set of all formulas that are *not* satisfiable in NP? Say what is easy, what is difficult, and what is known.

<details><summary>Answers</summary>

1. (a) Yes. The certificate is the order of the vertices. (b) Yes. The certificate says which vertex of the second graph belongs to each vertex of the first one. The check compares all edges. (c) We do not know a short certificate. White needs a plan that answers *every* move of Black, and such a plan is usually very long. We come back to this kind of question in Chapter 25.
2. (a) True, by definition. (b) False. For example, two different languages in P can often be translated into each other, such as {*a*} and {*b*}. (c) True, by Theorem 20.7(a). (d) False. If P ≠ NP, there are problems between P and the NP-complete ones. This is a theorem of Richard Ladner from 1975 (Chapter 21).
3. The number *s* is written in binary. With *n* digits, it can be almost $`2^n`$. So *k* × (*s* + 1) is not a polynomial in the length of the input. The method is good if the numbers are small. This is the trap of Section 19.4.
4. Union: the first bit of the certificate says which language, and the rest is a certificate for this one. Intersection: the certificate consists of both certificates. (To mark the border, write each bit of the first one twice, and then 01.) *KL*: the certificate gives the place where the word is cut, and the two certificates.
5. The certificate gives the places where the word is cut into pieces, and a certificate for each piece. There are at most *n* pieces that are not empty. So the length is at most a polynomial. The empty word is always in *L*\*.
6. Let *K* be in P, but not empty and not the language of all words. Choose a word *y* in *K* and a word *z* that is not in *K*. Let *L* be in NP. Because P = NP, a fast machine decides *L*. The translation: calculate whether *w* is in *L*, and write *y* if yes, and *z* if no. So *K* is NP-hard, and it is in NP. The two exceptions are the empty language and the language of all words: for them, *z* or *y* does not exist.
7. There are 11 rows and 21 columns, so 231 cells. For each one, 1 + 4 × 3/2 = 7 clauses. Together: 1,617.
8. Yes. After reaching *yes*, the machine stays there. So if *yes* appears in some row, it is also in row *T*. And if it is in row *T*, it is in at least one row. The clause is longer: it has *T* + 1 literals.
9. For each time *i* < *T*, add a variable *choice*[*i*]. In the clauses 4, for the first rule of a case, add the condition *choice*[*i*], and for the second rule, ¬*choice*[*i*]. (If there is only one rule, add nothing. If there is no rule, the run stops without yes, so use a rule that goes to *no*.) In the clauses 2, all cells behind *w* are blank. All other clauses stay the same. The values of *choice* are the certificate.
10. (a) An arrow *a* → *b* means: if *a* is true, then *b* must be true. This is so along a path, too. So if *x* is true, ¬*x* must be true, and if ¬*x* is true, *x* must be true. One of them is true, so this is impossible. (b) Take a variable *x* without a value. For *x* or for ¬*x*, there is no path to its opposite. Take this literal *l*, and make it true, together with all literals that can be reached from it. This gives no contradiction: if *m* and ¬*m* were both reachable from *l*, then, because each arrow *a* → *b* has a partner ¬*b* → ¬*a*, there would be a path from *m* to ¬*l*, and so from *l* to ¬*l*. It also does not contradict the values from before: if a literal *m* with a path from *l* to *m* were false already, ¬*m* would be true, and there is a path from ¬*m* to ¬*l*, so ¬*l* would have a value already. Repeat this until all variables have values. Then no arrow goes from a true literal to a false one, so all clauses are true. (c) For each variable, look for the two paths. By Theorem 19.9(c), this is polynomial.
11. In NP: the certificate is the whole floor. It has *n*² squares, and *n* is at most the length of the input, because *n* is written with *n* signs. NP-hard: use the squares of Theorem 15.7 for a guessing machine *N*, with one square for each rule. The lowest row must show the input *w*, so take special squares for the first cells. A machine that has said yes gets squares that copy its situation, and a machine that has said no gets no squares. Then a floor exists if and only if some run says yes, for an *n* that is large enough. How large? The left and the right edge of the floor are free, so a wrong second head may come in from the side. It moves at most one square in each row. So choose *n* larger than four times the number of steps. Then nothing from the side can reach the true head before it says yes or no. This is the version of the theorem with tiles.
12. Easy: if a formula is satisfiable, this is easy to show. Difficult: to show that it is *not* satisfiable, we know no short certificate that always exists. It is not known whether this set is in NP. If P = NP, it is, because then it is even in P. Most people believe that it is not in NP.

If you missed question 1, 3, 4, or 5, reread Section 20.1; for 2 and 6, 20.2; for 7, 8, 9, and 11, 20.4; for 10, 20.5; and for 12, 20.6.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| certificate, verifier | 證書、驗證器 | clause, literal | 子句、文字 |
| nondeterministic polynomial time | 非決定性多項式時間 | conjunctive normal form | 合取範式 |
| polynomial-time reduction | 多項式時間歸約 | satisfiable | 可滿足的 |
| NP-hard | NP 困難 | subset sum | 子集合加總 |
| NP-complete | NP 完備 | bounded model checking | 有界模型檢查 |

## References

1. Stephen A. Cook, "The Complexity of Theorem-Proving Procedures", *STOC* 1971, pp. 151–158. [doi:10.1145/800157.805047](https://doi.org/10.1145/800157.805047).
2. L. A. Levin, "Universal Sequential Search Problems", *Problemy Peredachi Informatsii* 9(3), 1973, pp. 115–116 (in Russian). An English translation is in [8].
3. Stephen A. Cook, "Short Propositional Formulas Represent Nondeterministic Computations", *Information Processing Letters* 26(5), 1988, pp. 269–270. [doi:10.1016/0020-0190(88)90152-4](https://doi.org/10.1016/0020-0190%2888%2990152-4).
4. Clay Mathematics Institute, ["P vs NP"](https://www.claymath.org/millennium/p-vs-np/). Opened in December 2026.
5. William I. Gasarch, "Guest Column: The Third P =? NP Poll", *ACM SIGACT News* 50(1), 2019, pp. 38–59. [doi:10.1145/3319627.3319636](https://doi.org/10.1145/3319627.3319636).
6. Michael Sipser, "The History and Status of the P versus NP Question", *STOC* 1992, pp. 603–618. [doi:10.1145/129712.129771](https://doi.org/10.1145/129712.129771). It contains a translation of Gödel's letter.
7. Richard M. Karp, "Reducibility among Combinatorial Problems", in *Complexity of Computer Computations*, Plenum, 1972, pp. 85–103. [doi:10.1007/978-1-4684-2001-2_9](https://doi.org/10.1007/978-1-4684-2001-2_9).
8. B. A. Trakhtenbrot, "A Survey of Russian Approaches to Perebor (Brute-Force Searches) Algorithms", *Annals of the History of Computing* 6(4), 1984, pp. 384–400. [doi:10.1109/MAHC.1984.10036](https://doi.org/10.1109/MAHC.1984.10036).
9. Armin Biere, Alessandro Cimatti, Edmund Clarke, and Yunshan Zhu, "Symbolic Model Checking without BDDs", *TACAS* 1999, pp. 193–207. [doi:10.1007/3-540-49059-0_14](https://doi.org/10.1007/3-540-49059-0_14).
10. Edmund Clarke, Daniel Kroening, and Flavio Lerda, "A Tool for Checking ANSI-C Programs", *TACAS* 2004, pp. 168–176. [doi:10.1007/978-3-540-24730-2_15](https://doi.org/10.1007/978-3-540-24730-2_15).
11. Michael Sipser, *Introduction to the Theory of Computation*, 3rd edition, Cengage, 2013, Chapter 7.
12. John E. Hopcroft, Rajeev Motwani, and Jeffrey D. Ullman, *Introduction to Automata Theory, Languages, and Computation*, 3rd edition, Pearson, 2006, Chapter 10.
13. Dexter C. Kozen, *Theory of Computation*, Springer, 2006.
14. Erica Klarreich, ["Disproof of a Flagship Hypothesis Leaves Computer Scientists Reeling"](https://www.quantamagazine.org/disproof-of-a-flagship-hypothesis-leaves-computer-scientists-reeling-20261221/), *Quanta Magazine*, December 21, 2026.
15. ["Exponential time hypothesis"](https://en.wikipedia.org/wiki/Exponential_time_hypothesis), *Wikipedia*. Opened on December 24, 2026. It lists the papers and the state of the examination.
