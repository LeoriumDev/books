# Chapter 18. Logic and incompleteness

In Chapter 2, you wrote a small program that checks proofs. It knew only "and", "or", "not", and "if". This chapter adds "for every" and "there is". With them, one can write down almost all of mathematics, and also the meaning of programs.

Then we ask three questions. Is there a set of rules that proves *everything* that follows from given assumptions? Can a program find out whether something follows? And can one choose assumptions about the numbers 0, 1, 2, ... such that every true statement about them has a proof? The answers are yes, no, and no. The last "no" is Gödel's incompleteness theorem, and with the tools of the last chapters, its proof is short.

Between them stands a surprise: if one takes away the multiplication, everything about numbers can be decided, by finite automata.

By the end of the chapter you should be able to:

- say in which worlds a formula with quantifiers is true;
- find a proof with five rules, or read a counterexample from a failed search;
- explain why truth in all worlds is recognizable, but not decidable;
- decide statements about addition with automata;
- write the run of a program as a formula about numbers;
- state exactly what the incompleteness theorem says, and what it does not say.

You need Chapters 2, 4, 5, 13, 14, and 15, and Section 17.2.

## 18.1 Formulas and worlds

Take the sentence "for every task there is a machine that can run it". And now this one: "there is a machine that can run every task". They look alike, but the second one says much more. In signs, with *R*(*x*, *y*) for "*y* can run *x*":

∀*x* ∃*y* *R*(*x*, *y*)  and  ∃*y* ∀*x* *R*(*x*, *y*).

<div class="thm" id="thm-18-1" data-status="definition" data-uses="">

**Definition 18.1 (formula).** A **term** is a variable, or a name for a fixed thing such as *c*, or a function name with terms, such as *f*(*x*, *c*). An **atomic formula** is a relation name with terms, such as *R*(*x*, *f*(*c*)). **Formulas** are atomic formulas, and everything that one builds from formulas *A* and *B* with

¬*A* (not), *A* ∧ *B* (and), *A* ∨ *B* (or), *A* → *B* (if *A*, then *B*), ∀*x* *A* (for every *x*), ∃*x* *A* (there is an *x*).

A variable *x* in *A* is **bound** if it belongs to a ∀*x* or ∃*x* around it. Otherwise it is **free**. A formula or term without free variables is **closed**. We write *A*[*x* := *t*] for *A* with the term *t* in the place of the free *x*. (Here *t* is always closed.)

</div>

A formula has no meaning until we say what the names stand for.

<div class="thm" id="thm-18-2" data-status="definition" data-uses="18.1">

**Definition 18.2 (world, truth).** A **world** consists of a set that is not empty (its **elements**), an element for each name, a function on the elements for each function name, and for each relation name a table that says for which elements it is true. In a world, each closed term has an element as its **value**, and each closed formula is true or false:

- An atomic formula is true if the table says so for the values of its terms.
- For ¬, ∧, ∨, and →, use the truth tables of Chapter 2.
- ∀*x* *A* is true if *A* is true for every element in the place of *x*. ∃*x* *A* is true if *A* is true for at least one element in the place of *x*.

A closed formula is **valid** if it is true in every world. A formula *F* **follows** from the formulas in a list *T* if *F* is true in every world in which all formulas of *T* are true.

</div>

Logicians say *structure* or *model* for what we call a world. The language is named **first-order logic**. "First-order" means: the quantifiers speak about elements, not about sets of elements.

<figure>
<img src="../figures/fig18-1.svg" width="680" alt="Two worlds for the relation R, with three elements each. In the first one, every element has an arrow, but no element gets all arrows. In the second one, one element gets all arrows.">
<figcaption><b>Figure 18.1</b> Two worlds with three elements. An arrow from <i>x</i> to <i>y</i> means that <i>R</i>(<i>x</i>, <i>y</i>) is true. World 1 shows that the second formula does not follow from the first.</figcaption>
</figure>

In Chapter 2, one could test a formula in all worlds, because there were only finitely many: one for each row of the truth table. Now there are infinitely many worlds, and many of them are infinite. So how can we ever know that a formula is valid? By a proof.

### Check yourself

1. Is ∀*x* *P*(*x*) → ∃*x* *P*(*x*) valid? Which part of the definition of a world do you need?
2. Give a world in which ∃*x* *P*(*x*) and ∃*x* *Q*(*x*) are true, but ∃*x* (*P*(*x*) ∧ *Q*(*x*)) is false.

<details><summary>Answers</summary>

1. Yes. A world has at least one element. If *P* is true for all elements, it is true for this one.
2. Two elements, *a* and *b*. *P* is true only for *a*, and *Q* only for *b*.

</details>

## 18.2 Five rules are enough

To keep the rules few, we first bring each formula into a **simple form**: the sign ¬ stands only directly before atomic formulas, and there is no →. This is always possible, with laws from Chapter 2. We replace *A* → *B* by ¬*A* ∨ *B*, and we move each ¬ to the inside: ¬(*A* ∧ *B*) becomes ¬*A* ∨ ¬*B*, ¬∀*x* *A* becomes ∃*x* ¬*A*, ¬¬*A* becomes *A*, and so on (Theorems 2.1 and 2.3). The new formula is true in the same worlds. From now on, if *A* is in simple form, then ¬*A* means the simple form of its negation.

<div class="thm" id="thm-18-3" data-status="definition" data-uses="2.1 2.3 18.1">

**Definition 18.3 (goal, proof).** A **goal** is a finite list of closed formulas in simple form. We read it as "at least one of these formulas is true". A **proof** of a goal is a finite tree that one builds with five rules. Γ stands for the other formulas of the goal.

1. **close**: a goal that contains *A* and ¬*A* for an atomic formula *A* is proved.
2. **or**: for Γ, *A* ∨ *B*, prove Γ, *A*, *B*.
3. **and**: for Γ, *A* ∧ *B*, prove both Γ, *A* and Γ, *B*.
4. **name**: for Γ, ∀*x* *A*, prove Γ, *A*[*x* := *c*], where *c* is a *new* name, one that does not appear in Γ or *A*.
5. **term**: for Γ, ∃*x* *A*, prove Γ, ∃*x* *A*, *A*[*x* := *t*], for some closed term *t*.

A proof of a formula *F* is a proof of the goal that contains only its simple form.

</div>

These are the steps that people use. To prove "for every *x*", we say "let *c* be any element". We know nothing else about it, so the name must be new. To prove "there is an *x*", we show one. In rule 5, the formula with ∃ stays in the list, because we may need a second example.

<figure>
<img src="../figures/fig18-2.svg" width="680" alt="A proof that the formula there is y for all x R(x,y) implies for all x there is y R(x,y). Each line is a goal, and at least one formula in it must be true.">
<figcaption><b>Figure 18.2</b> A proof of (∃<i>y</i> ∀<i>x</i> <i>R</i>(<i>x</i>, <i>y</i>)) → ∀<i>x</i> ∃<i>y</i> <i>R</i>(<i>x</i>, <i>y</i>). The first line is the simple form.</figcaption>
</figure>

In rule 4, the word "new" is important. Without it, one could go from the goal ∀*x* *P*(*x*), ¬*P*(*a*) to *P*(*a*), ¬*P*(*a*), and this would be proved. But the first goal is false in a world in which *P* is true only for *a*.

<div class="thm" id="thm-18-4" data-status="proved" data-uses="18.2 18.3">

**Theorem 18.4 (the rules are sound).** If a goal has a proof, then in every world, at least one of its formulas is true. In particular, a formula with a proof is valid.

</div>
<div class="proof">

*Idea.* Go through the tree from the ends to the root. We use induction on the number of steps in the proof.

1. *close.* In every world, *A* or ¬*A* is true.
2. *or.* If one of Γ, *A*, *B* is true, then one of Γ, *A* ∨ *B* is true.
3. *and.* Suppose that in some world, all formulas in Γ are false. Then *A* is true (first new goal), and *B* is true (second one). So *A* ∧ *B* is true.
4. *name.* Suppose that in some world, all formulas in Γ are false. Let *e* be any element. Change the world so that the name *c* stands for *e*. Because *c* does not appear in Γ, all formulas in Γ are still false. The new goal has a proof, so by induction, one of its formulas is true in the changed world, and this must be *A*[*x* := *c*]. So *A* is true for *e*. Since *c* does not appear in *A* either, *A* means the same in both worlds, so it is true for *e* in the old one, too. And *e* was arbitrary. So ∀*x* *A* is true.
5. *term.* If *A*[*x* := *t*] is true in a world, then *A* is true for the value of *t*, so ∃*x* *A* is true.

</div>

Now the opposite direction. It is much more surprising: these five rules miss *nothing*. Kurt Gödel proved this in 1929 for another system of rules [1].

<div class="thm" id="thm-18-5" data-status="proved" data-uses="18.2 18.3 18.4">

**Theorem 18.5 (completeness; Gödel, 1930 [1]).** Let $`A_1, A_2, \ldots`$ be a finite or infinite list of closed formulas (the *axioms*), and *F* a closed formula. If *F* follows from the axioms, then there is a number *n* such that the goal ¬$`A_1`$, ..., ¬$`A_n`$, *F* has a proof.

In particular (without axioms), every valid formula has a proof.

</div>
<div class="proof">

*Idea.* Search in a systematic way. If the search never succeeds, then it has built a world in which the axioms are true and *F* is false.

1. *The search.* All formulas are in simple form. Begin with the goal *F*, and work in rounds. In round *m*:
    - Add ¬$`A_m`$ to the goal, if there is an *m*-th axiom.
    - Use *close*, *or*, *and*, and *name* as long as possible. This ends, because each time, a formula is replaced by shorter ones. After the rule *and*, the search goes on in each of the two new goals. For *name*, choose names that appear nowhere else, not in any axiom either. (If the axioms use up all names, add new ones to the language.)
    - Look at the goal as it is now. For each formula ∃*x* *A* in it, and each closed term *t* that has appeared so far on the way to this goal (also inside other terms), use *term*, if this was not done before. If no term has appeared at all, take one new name. (Terms and formulas that appear during this step wait for the next round. So each round ends.)
2. *If the search ends with all branches closed*, then only finitely many axioms were used, say up to $`A_n`$. Put ¬$`A_1`$, ..., ¬$`A_n`$ into the goal from the beginning. The same steps give a proof. (Additional formulas do no harm: the new names do not appear in them.)
3. *Otherwise*, call a goal *hopeless* if the search below it never ends with all branches closed. The first goal is hopeless. If a goal is hopeless, then after each rule, one of the new goals is hopeless, too. (If the search below each of them ended with all branches closed, so would the search below the old goal.) So we can follow hopeless goals from the first one on, without end, or until nothing is left to do. Let *H* be the set of all formulas that appear on this way. Then:
    - *H* does not contain both *A* and ¬*A* for an atomic *A*. For no rule removes such formulas from a goal. So at some time, both would be there, and *close* could be used.
    - If *A* ∨ *B* is in *H*, so are *A* and *B*. If *A* ∧ *B* is in *H*, so is *A* or *B*.
    - If ∀*x* *A* is in *H*, so is *A*[*x* := *c*] for some name *c*.
    - If ∃*x* *A* is in *H*, so is *A*[*x* := *t*] for *every* closed term *t* that appears in *H*. For formulas with ∃ never leave the goal, and at the latest in the round after both have appeared, the rule is used.
4. *The world.* Its elements are the closed terms that appear in *H*, also inside other terms. There is at least one. (The only exception: all relation names in *H* have no terms, and there is no ∃. Then take any one element. Nothing in *H* depends on it.) Each name stands for itself. The value of *f* for the elements $`t_1, \ldots, t_k`$ is the term *f*($`t_1, \ldots, t_k`$) if it appears in *H*, and otherwise any fixed element. (Names that do not appear in *H* also stand for a fixed element.) So each term in *H* has itself as its value. And we say: an atomic formula *A* with elements as its terms is true if and only if ¬*A* is in *H*.
5. *Every formula in H is false in this world.* We use induction on the number of signs ∧, ∨, ∀, ∃. If ¬*A* is in *H*, then *A* is true, so ¬*A* is false. If the atomic formula *A* is in *H*, then ¬*A* is not (step 3), so *A* is false. For *A* ∨ *B*, both parts are in *H* and so false. For *A* ∧ *B*, one part is. For ∀*x* *A*, *A*[*x* := *c*] is false. For ∃*x* *A*: each element is a term *t* that appears in *H*, and *A*[*x* := *t*] is in *H* and so false. So *A* is false for every element.
6. *F* is in *H*, so it is false. Each ¬$`A_i`$ is in *H*, so each axiom is true. So *F* does not follow from the axioms.

</div>

<figure>
<img src="../figures/fig18-3.svg" width="680" alt="The search for a proof of a false formula ends with an open goal. From it, one reads a world in which the formula is false.">
<figcaption><b>Figure 18.3</b> The proof of Theorem 18.5 on a small example. The search for a proof of (∃<i>x</i> <i>P</i>(<i>x</i>)) → ∀<i>x</i> <i>P</i>(<i>x</i>) stops with an open goal, and this goal tells us how to build a world in which the formula is false.</figcaption>
</figure>

So the search is useful in both cases: it finds a proof, or it describes a counterexample. In the lab, you write this search. (The search can also go on forever. Then the counterexample is infinite.)

**What about "="?** We treated = like any other relation. If it shall mean "is the same element", add axioms: *x* = *x*; if *x* = *y*, then *y* = *x*; if *x* = *y* and *y* = *z*, then *x* = *z*; and equal elements may be exchanged in each function and each relation. In a world in which these are true, put all elements that are "equal" to each other together into one. Then = really means "the same".

**Two consequences.** First, a chain that you will use without noticing: if a statement follows from infinitely many axioms, then already from finitely many of them. (This is named *compactness*.) Second, validity can be recognized:

<div class="thm" id="thm-18-6" data-status="proved" data-uses="13.5 13.8 18.4 18.5">

**Theorem 18.6 (following is recognizable).** The set of all valid formulas is recognizable. More generally: if a program can list the axioms in *T*, then the set of all closed formulas that follow from *T* is recognizable.

</div>
<div class="proof">

*Idea.* Proofs are finite texts, and a program can check them.

1. For a closed formula *F*, a program goes through all pairs (*n*, *text*), one after the other. It lists the first *n* axioms (if the list has so many) and checks whether the text is a proof of the goal ¬$`A_1`$, ..., ¬$`A_n`$, *F*. If yes, it accepts.
2. If it accepts, *F* follows from *T*, by Theorem 18.4: in a world in which the axioms are true, all ¬$`A_i`$ are false, so *F* is true.
3. If *F* follows from *T*, it accepts at some time, by Theorem 18.5.
4. One detail: to list the first *n* axioms may take forever, if the list is shorter. So the program works on all pairs at the same time, as in Theorem 13.8.

</div>

### Check yourself

1. Find a proof of ∃*x* (*D*(*x*) → ∀*y* *D*(*y*)). ("In every bar there is a person such that, if this person drinks, everybody drinks.") You need rule 5 twice.
2. Which rules can make a goal have more than one new goal? Which rule can be used forever?

<details><summary>Answers</summary>

1. The simple form is ∃*x* (¬*D*(*x*) ∨ ∀*y* *D*(*y*)). *term* with *c*, then *or*: ¬*D*(*c*), ∀*y* *D*(*y*). *name* with *d*: ¬*D*(*c*), *D*(*d*). Now *term* again, with *d*, and *or*: ¬*D*(*d*), ∀*y* *D*(*y*). The goal contains *D*(*d*) and ¬*D*(*d*). (In words: if everybody drinks, take anybody. Otherwise, take somebody who does not drink.)
2. Only *and*. Only *term* can be used forever, because it does not remove its formula.

</details>

## 18.3 Can a program decide what follows?

In 1928, David Hilbert and Wilhelm Ackermann called this the main problem of mathematical logic: find a method that decides for each formula whether it is valid. In German, it is the *Entscheidungsproblem*, the "decision problem". It is the question for which Alan Turing invented his machines. Alonzo Church and he answered it independently in 1936 [2, 3].

<div class="thm" id="thm-18-7" data-status="proved" data-uses="14.2 15.1 15.2 18.2">

**Theorem 18.7 (Church, Turing).** The set of all valid formulas is undecidable.

</div>
<div class="proof">

*Idea.* Write the steps of a system of rules (Chapter 15) as formulas.

1. We give a reduction from this question, which is undecidable by Theorem 15.2: given a system of rules and two words *v* and *w*, can *v* be turned into *w*?
2. Take one name *e*, and for each letter *a* a function name with one argument. A word becomes a term: *abb* becomes *a*(*b*(*b*(*e*))). For a word *u* and a term *t*, we write *u*(*t*) for the letters of *u* around *t*. So the term for *u* is *u*(*e*).
3. Take one relation name *T* ("can be turned into"), and these axioms:
    - for each rule *l* → *r*: ∀*z* *T*(*l*(*z*), *r*(*z*));
    - for each letter *a*: ∀*x* ∀*y* (*T*(*x*, *y*) → *T*(*a*(*x*), *a*(*y*)));
    - ∀*x* *T*(*x*, *x*), and ∀*x* ∀*y* ∀*z* (*T*(*x*, *y*) ∧ *T*(*y*, *z*) → *T*(*x*, *z*)).
4. Let *F* be the formula "(all axioms, connected with ∧) → *T*(*v*(*e*), *w*(*e*))". A program can write it. We show: *F* is valid if and only if *v* can be turned into *w*.
5. *If v can be turned into w.* Take a world in which the axioms are true. One step of the system turns *slt* into *srt*, for some words *s* and *t*. By the first axiom with *z* = *t*(*e*), *T* is true for *l*(*t*(*e*)) and *r*(*t*(*e*)). By the second one, used for each letter of *s*, it is true for *slt* and *srt*. The last two axioms connect several steps, or no step. So *T*(*v*(*e*), *w*(*e*)) is true, and *F* is true in every world.
6. *If F is valid.* Look at one special world: its elements are all words, *e* is the empty word, the function *a* puts the letter *a* in front of a word, and *T*(*s*, *t*) is true if and only if the word *s* can be turned into the word *t*. All axioms are true there. Since *F* is true, *T*(*v*(*e*), *w*(*e*)) is true. So *v* can be turned into *w*.

</div>

<figure>
<img src="../figures/fig18-4.svg" width="680" alt="A system with the rule ab to ba, and the formulas that describe it.">
<figcaption><b>Figure 18.4</b> An example for the proof. The rules on the left and the formulas on the right say the same.</figcaption>
</figure>

So the valid formulas are like the programs that stop: one can recognize them, but not decide. If a formula is not valid, then no method will always tell us so. This is what users of automatic provers see every day: the prover finds a proof, or it runs until the time is over, and then one knows nothing.

### Check yourself

1. The set of formulas that are *not* valid: is it recognizable?
2. Step 6 uses only one world. Why is this enough?

<details><summary>Answers</summary>

1. No. If it were, then by Theorem 13.5, the set of valid formulas would be decidable, because it is recognizable, too.
2. "Valid" means true in *every* world. So we may choose the world that tells us the most.

</details>

## 18.4 Numbers with addition: automata decide

So far, we asked about all worlds. Now we fix one world: the numbers 0, 1, 2, ... with + and ×, and with = and <.

<div class="thm" id="thm-18-8" data-status="definition" data-uses="18.2">

**Definition 18.8 (arithmetic).** A **formula about numbers** uses the names 0 and 1, the functions + and ×, and the relations = and <. Its elements are the whole numbers 0, 1, 2, ..., and all names have their usual meaning. (Other numbers and signs are short forms: 3 is 1 + 1 + 1, *x* ≤ *y* is *x* < *y* + 1.) Let TRUE be the set of all closed formulas about numbers that are true.

</div>

One can say a lot in this language. "*p* is a prime number" is

1 < *p* ∧ ∀*d* ∀*e* (*p* = *d* × *e* → *d* = 1 ∨ *e* = 1).

Goldbach's conjecture (Section 17.3) is one line. So it would be nice to have a program that decides TRUE. First, we forbid ×. (Something like 3*x* is still allowed. It is short for *x* + *x* + *x*.) Mojżesz Presburger showed in 1929 that these formulas can be decided. We use an idea of Richard Büchi from 1960 [4]: write the numbers in binary, and let automata read them.

<figure>
<img src="../figures/fig18-5.svg" width="680" alt="An automaton for x + y = z that reads the three numbers in binary, the last digit first. Its two states are the carry.">
<figcaption><b>Figure 18.5</b> This automaton checks an addition as you do it on paper: from the last digit to the first, with a carry.</figcaption>
</figure>

<div class="thm" id="thm-18-9" data-status="proved" data-uses="4.6 4.7 5.3 18.8">

**Theorem 18.9 (addition is decidable; Presburger).** There is a program that decides for each closed formula about numbers without × whether it is true.

</div>
<div class="proof">

*Idea.* For each part of the formula, build an automaton that accepts exactly the numbers for which this part is true.

1. *Numbers as words.* Let $`x_1, \ldots, x_k`$ be all variables of the formula. (We give different names to variables of different quantifiers.) A letter is a column of *k* bits. A word is a list of columns. Row *i* is the number $`x_i`$ in binary, with the last digit first. Zeros at the end of a row do not change the number. We say that an automaton *fits* a formula *A* if it accepts a word if and only if *A* is true for the numbers in the rows. So additional zero columns at the end never change its answer.
2. *Atomic formulas.* Bring all variables to the left side. Then we have $`a_1x_1 + \ldots + a_kx_k = c`$ or $`\le c`$, where the $`a_i`$ and *c* are whole numbers, perhaps negative. (*s* < *t* is *s* + 1 ≤ *t*.) The state of the automaton is a whole number *s*: "the rest must be = *s*", or "≤ *s*". It begins with *c*.
3. Suppose that it reads the column $`b_1, \ldots, b_k`$. Let $`s' = s - (a_1b_1 + \ldots + a_kb_k)`$. Since $`x_i = b_i + 2x_i'`$, where $`x_i'`$ is the number in the remaining digits, the condition becomes $`a_1x_1' + \ldots + a_kx_k' = s'/2`$, or $`\le s'/2`$. For =, go to the state *s*′/2 if *s*′ is even. If *s*′ is odd, go to a dead state that never accepts. For ≤, go to ⌊*s*′/2⌋.
4. If nothing remains, all $`x_i'`$ are 0. So the state *s* accepts if *s* = 0, or if 0 ≤ *s*.
5. There are only finitely many states. Let *m* be the largest one of |*c*| and $`|a_1| + \ldots + |a_k|`$. If |*s*| ≤ *m*, then |*s*′| ≤ 2*m*, so the new state is again between −*m* and *m*.
6. *¬, ∧, ∨, →.* Exchange accepting and other states (Theorem 4.6), or use the product construction (Theorem 4.7).
7. *∃$`x_i`$ A.* Take the automaton that fits *A*, and erase row *i* from all letters. Now one letter can lead to several states: we have an NFA that guesses the digits of $`x_i`$. But the number $`x_i`$ may have more digits than all other numbers. So we also make each state accepting from which one can come to an accepting state by columns in which all rows except row *i* are 0. Then the subset construction (Theorem 5.3) gives a DFA. (Put row *i* back into the letters. The automaton ignores it. So all automata have the same letters, and step 6 always works.) It accepts the word if and only if there is a number $`x_i`$ for which *A* is true.
8. *∀$`x_i`$ A* is ¬∃$`x_i`$ ¬*A*.
9. The closed formula has an automaton, too. Its answer does not depend on any row. So look only whether the start state accepts: this is the answer for the empty word, where all rows are 0.

</div>

<figure>
<img src="../figures/fig18-6.svg" width="680" alt="From the automaton for x = 3y to the automaton for: there is a y with x = 3y. One erases the digits of y.">
<figcaption><b>Figure 18.6</b> Step 7 of the proof. "There is" means: forget a row, and guess it.</figcaption>
</figure>

So the four constructions of Chapters 4 and 5 (complement, product, guessing, subsets) are exactly the four things that logic needs: not, and, there is, and back to a deterministic machine.

Here is an example. With coins of 6, 9, and 20, which amounts can one pay? 43 is not possible. But every larger amount is:

∀*n* (44 ≤ *n* → ∃*a* ∃*b* ∃*c* 6*a* + 9*b* + 20*c* = *n*).

This speaks about infinitely many *n*. The program from the lab proves it in a moment.

<figure>
<img src="../figures/fig18-8.svg" width="680" alt="The number of states of the automata for each part of the formula about 6, 9, and 20.">
<figcaption><b>Figure 18.7</b> The number of states on the way to the whole formula, after removing unnecessary states. In between, the automata grow. At the end, one state is left.</figcaption>
</figure>

**The price.** The subset construction can make an automaton exponentially larger. With many quantifiers, one might fear a tower of powers. It is not that bad: with some care, the automata have at most about $`2^{2^{2^{n}}}`$ states for a formula with *n* signs (with a constant factor at the *n*) [5]. But it cannot be good: Michael Fischer and Michael Rabin showed in 1974 that every method needs at least about $`2^{2^{n}}`$ steps for some formula of each large length [6] (again with a constant factor at the *n*, a small one). So this problem is decidable, and nevertheless too hard in the worst case. In practice, one uses it for formulas with few quantifiers, and there it is very useful.

**Real numbers.** For the real numbers, the situation is different again: there, formulas with + *and* × can be decided. Alfred Tarski proved this around 1930, and published it in 1948. The method of George Collins from 1975 [7] is built into computer algebra systems. So the multiplication alone does not make the trouble. It is multiplication in a world in which one can describe the *whole* numbers. (In the world of all fractions, one can do this with + and ×. So there, truth is undecidable, too, as Julia Robinson showed in 1949 [20].)

### Check yourself

1. In Figure 18.6, which words does the right automaton accept if one forgets the condition about additional digits in step 7?
2. Can one say "*x* is a power of 2" in this language without ×?

<details><summary>Answers</summary>

1. The same ones. If *x* = 3*y*, then *y* is not larger than *x*, so it never needs more digits. For ∃*y* *x* + 5 = *y*, it would matter.
2. No, but this needs a proof. In fact, each set that one can describe without × repeats itself from some number on (it is *periodic*), and the powers of 2 do not. (Automata *can* recognize the powers of 2 in binary: exactly one digit is 1. So automata can do a little more than these formulas.)

</details>

## 18.5 With multiplication: programs become numbers

Now we allow × again. Then the formulas are strong enough to speak about programs. This is Gödel's great idea from 1931 [8]: a statement about numbers can have a second meaning, as a statement about texts, proofs, or programs.

<div class="thm" id="thm-18-10" data-status="proved" data-uses="2.9 12.10 14.6 18.8">

**Theorem 18.10 (programs in arithmetic).** There is a computable function that gives for each code *p* a closed formula Stops(*p*) about numbers. It is true if and only if the machine $`M_p`$ stops on the empty word.

</div>
<div class="proof">

*Idea.* A run is a table with one column for each moment. Read each row of the table as the digits of one large number. "There is a run that stops" becomes "there are numbers such that ...".

1. By the proof of Theorem 14.6, we can calculate from *p* a program *P* with two counters *A* and *B* that begins with 0 in both, and stops if and only if $`M_p`$ stops on the empty word. We number its lines from 0, and it begins with line 0.
2. Suppose that *P* stops after *h* steps. For each moment *t* from 0 to *h*, there are three numbers: the line and the two counters. Choose a prime number *p* that is larger than all of them. There is one, by Theorem 2.9. Let the number *L* have the digit "line at the moment *t*" at the place *t* in base *p*. (The place 0 is the last digit.) In the same way, *A* and *B* are the numbers for the counters. And let $`q = p^h`$.
3. So we want to say in our language: "there are numbers *p*, *q*, *L*, *A*, *B* such that *p* is prime, *q* is a power of *p*, and the digits describe a run that begins with 0, 0, 0 and stops at the place of *q*." We need formulas for the parts.
4. "*p* is prime": see Section 18.4.
5. "*y* is a power of *p*", for a prime number *p*, is the formula ∀*d* ∀*e* (*y* = *d* × *e* → *d* = 1 ∨ ∃*f* *d* = *p* × *f*). In words: each divisor of *y* is 1 or a multiple of *p*. For $`y = p^i`$, this is true. If *y* > 0 is not a power of *p*, it has a prime divisor other than *p*, and this is not a multiple of *p*. And *y* = 0 has every number as a divisor, so it is excluded, too.
6. "The digit of *N* at the place of *y* is *d*", where *y* = $`p^i`$, is the formula ∃*r* ∃*u* (*N* = *r* + *d* × *y* + *u* × *p* × *y* ∧ *r* < *y* ∧ *d* < *p*). Here *r* is the number made of the digits after this place, and *u* the one of the digits before it. There is exactly one such *d*. We write Digit(*N*, *y*, *d*).
7. *One step.* Let *l*, *a*, *b* be the digits of *L*, *A*, *B* at the place of *y*, and *l*′, *a*′, *b*′ those at the next place, the one of *p* × *y*. Step(*l*, *a*, *b*, *l*′, *a*′, *b*′) is a formula with one part for each line of *P*, connected with ∨. For example, if line 0 is "add 1 to *A* and go to line 1", the part is *l* = 0 ∧ *l*′ = 1 ∧ *a*′ = *a* + 1 ∧ *b*′ = *b*. A line with a test for 0 gives two parts.
8. *Everything together.* Stops(*p*) says: there are *p*, *q*, *L*, *A*, *B* such that *p* is prime, *q* is a power of *p*, all three digits at the place of 1 are 0, for every power *y* of *p* with *y* < *q* the digits at *y* and at *p* × *y* fulfill Step, and the digit of *L* at *q* is the number of a line that says stop.
9. If *P* stops, the numbers of step 2 make this true. If it is true, then the digits describe a run, step by step, from the beginning to a stop. So *P* stops.

</div>

<figure>
<img src="../figures/fig18-7.svg" width="680" alt="The run of a counter program, written as the digits of three numbers in base 5.">
<figcaption><b>Figure 18.8</b> A program that moves 2 from <i>A</i> to <i>B</i>, and its run with <i>p</i> = 5. The formula Stops for this program has 1,162 signs when one writes it out. These three numbers, together with <i>p</i> = 5 and <i>q</i> = 5⁷ = 78,125, make it true.</figcaption>
</figure>

(In the proof, the letter *p* has two meanings, a code and a prime number. The prime number appears only inside the formula.)

<div class="thm" id="thm-18-11" data-status="proved" data-uses="13.5 13.10 14.2 18.8 18.10">

**Theorem 18.11 (truth cannot be listed).** TRUE is not recognizable. So it is not decidable either.

</div>
<div class="proof">

*Idea.* The formulas ¬Stops(*p*) are as hard as "runs forever".

1. Let *K* be the set of all codes *p* such that $`M_p`$ stops on the empty word. It is undecidable, by the first steps in the proof of Theorem 13.10. It is recognizable (run the machine). So by Theorem 13.5, its complement is not recognizable.
2. *p* is in the complement of *K* if and only if ¬Stops(*p*) is in TRUE. So the function that sends *p* to ¬Stops(*p*) is a reduction from the complement of *K* to TRUE. By Theorem 14.2, TRUE is not recognizable.

</div>

### An overview

| the closed formulas that are true ... | recognizable? | decidable? | why |
|---|---|---|---|
| in every world | yes | no | Theorems 18.6 and 18.7 |
| in every *finite* world | no | no | Trakhtenbrot; quiz question 7 |
| for the numbers 0, 1, 2, ... with + | yes | yes | Theorem 18.9 |
| for the real numbers with + and × | yes | yes | Tarski |
| for the numbers 0, 1, 2, ... with + and × | no | no | Theorem 18.11 |

## 18.6 True, but not provable

Mathematicians do not decide truth with a program. They choose axioms and prove theorems. For the numbers, the usual axioms are the ones of Giuseppe Peano: some simple laws for + and ×, and the principle of induction for each formula. For almost all of mathematics, one uses the axioms ZFC about sets. In both cases, a program can list all axioms. By Theorem 18.6, a program can then list all formulas that have a proof.

So let us call any program that lists closed formulas about numbers a **system**. We say that it *proves* the formulas in its list. We do not care how it works inside: perhaps there are axioms and proofs, perhaps a clever new method, or an AI model.

<div class="thm" id="thm-18-12" data-status="proved" data-uses="17.2 18.10">

**Theorem 18.12 (first incompleteness theorem).** Let *S* be a system. From *S*, one can calculate a code *r* with the following properties.

(a) If *S* proves only true formulas, then ¬Stops(*r*) is true, but *S* proves neither ¬Stops(*r*) nor Stops(*r*).

(b) Suppose only this: *S* never proves both a formula and its negation, and it proves every true formula of the form Stops(*p*). Then also ¬Stops(*r*) is true, and *S* does not prove it.

</div>
<div class="proof">

*Idea.* The program *r* searches for a proof that it never stops. If it finds one, it stops.

1. By the recursion theorem (17.2), there is a program *r* that knows its own code and does this on every input: "Calculate the formula ¬Stops(*r*). Start *S*. If ¬Stops(*r*) appears in the list, stop. Otherwise, go on forever."
2. So *r* stops if and only if *S* proves ¬Stops(*r*).
3. *(a)* Suppose that *r* stops. Then *S* proves ¬Stops(*r*), so this formula is true, so *r* does not stop. Contradiction. So *r* never stops. Hence ¬Stops(*r*) is true, and *S* does not prove it, by step 2. And Stops(*r*) is false, so *S* does not prove it either.
4. *(b)* Suppose that *r* stops. Then *S* proves ¬Stops(*r*). And Stops(*r*) is true, so *S* proves it as well. This is a formula together with its negation. Contradiction. So *r* never stops, and the rest is as in (a).

</div>

<figure>
<img src="../figures/fig18-9.svg" width="680" alt="All closed formulas about numbers. Left the true ones, right the false ones. A sound system proves a part of the true ones and refutes a part of the false ones.">
<figcaption><b>Figure 18.9</b> A sound system and the formulas about numbers.</figcaption>
</figure>

Read (a) slowly. *We* know that ¬Stops(*r*) is true, because we assumed that *S* proves only true formulas. If you believe in a system, you must also believe this formula, but the system does not prove it.

The second condition in (b) is easy to fulfill: if a program stops, then its run is a finite calculation, and Peano's axioms are strong enough to check every finite calculation with fixed numbers. The other condition is called **consistency**. So: every consistent system that can check calculations misses a true formula.

Why does (b) not say that *S* proves neither? Because a consistent system can still prove false formulas. Take Peano's axioms and add the false formula Stops(*r*). There is no contradiction, because otherwise Peano's axioms alone would prove ¬Stops(*r*). So this strange system proves Stops(*r*). Theorem 18.13 (a) below closes this gap with a more careful formula.

**Can one repair it?** Take ¬Stops(*r*) as a new axiom. The new system proves it, of course. But it is again a system, so it has its own *r*′. There is always a next gap.

**Does this contradict the completeness theorem?** No, and the names are unfortunate. Theorem 18.5 says: whatever is true in *all worlds* in which the axioms are true, has a proof. But axioms about numbers are also true in other worlds than the usual numbers. In some of them, there are additional elements that are "larger than all numbers". By Theorem 18.5, since ¬Stops(*r*) has no proof from the axioms, there *is* a world in which the axioms are true and Stops(*r*) is true. There, "the program stops after *h* steps", where *h* is one of the additional elements.

Where do such elements come from? Take *any* set of axioms that is true for the usual numbers, even all of TRUE. Add a new name *h* and infinitely many axioms: 0 < *h*, 1 < *h*, 2 < *h*, and so on. Could one prove a contradiction? By Theorem 18.5, the proof would use only finitely many of the axioms. But these are all true in the usual world, if *h* stands for a large enough number. So there is no contradiction, and therefore a world in which all these axioms are true. In it, *h* is larger than 0, 1, 2, and every other usual number.

<figure>
<img src="../figures/fig18-10.svg" width="680" alt="The usual numbers, and another world for the same axioms, with additional elements after all usual numbers.">
<figcaption><b>Figure 18.10</b> Axioms cannot say "and nothing else". (The picture is simplified: the additional elements form infinitely many such lines.)</figcaption>
</figure>

Two more results complete the picture.

<div class="thm" id="thm-18-13" data-status="cited" data-uses="18.6 18.12">

**Theorem 18.13 (Rosser; second incompleteness theorem).** Let *T* be a set of axioms that a program can list, that contains Peano's axioms, and from which one cannot prove a formula together with its negation.

(a) There is a formula *G* such that neither *G* nor ¬*G* can be proved from *T* (Barkley Rosser, 1936 [9]).

(b) Let Con(*T*) be the formula about numbers that says: "there is no proof of 0 = 1 from *T*". It has no proof from *T* (Kurt Gödel, 1931 [8]).

</div>

Why is (b) plausible? The proof of Theorem 18.12 (b) is short. One can write it down inside *T*: "if *T* is consistent, then *r* does not stop." So if *T* could prove Con(*T*), it could also prove ¬Stops(*r*). But it cannot. To check that *T* itself can follow each step of this argument is long work, and we leave it out.

### What it does not say

The theorem is often used for claims that it does not support.

- It does not say "some truths can never be known". It says that *each fixed system* misses some. Another system may prove them.
- It does not say that people are better than machines. A person who claims "¬Stops(*r*) is true" uses the assumption that the system is sound. A stronger system can use the same assumption.
- It does not speak about the systems of Section 18.4: numbers with + only, or real numbers. There, everything can be decided.
- It does not mean that a particular open problem has no proof. For Goldbach's conjecture, for example, nobody knows.

Does it touch ordinary mathematics? Rarely, but yes. In 1963, Paul Cohen completed the proof that ZFC, if it contains no contradiction, cannot decide the *continuum hypothesis*, a natural question about the sizes of infinite sets [10]. In 1977, Jeff Paris and Leo Harrington found a rather natural statement about finite sets that is true, but has no proof from Peano's axioms [11]. (It can be proved with ZFC.) And in Chapter 17, you met small machines that run forever, although ZFC cannot prove it.

### Check yourself

1. A company sells an AI model that prints theorems about numbers, and promises that all of them are true. What does Theorem 18.12 tell you about it?
2. Is there a system that proves *all* true formulas about numbers, if it may also prove some false ones?

<details><summary>Answers</summary>

1. The model with its computer is a program that lists formulas, so it is a system. If the promise is right, there is a true formula ¬Stops(*r*) that it will never print. And one can calculate it from the program. (If the model uses random bits from outside, look at the program that tries all bits. Then the promise must hold for all of them.)
2. Yes, a useless one: it proves every formula.

</details>

## From idea to use

**Provers.** The search of Theorem 18.5 is too slow for real use, because it tries all terms. In 1965, John Alan Robinson had the idea to leave the terms open and to choose them only when two formulas shall become *A* and ¬*A*. This is called *unification*, and his rule *resolution* [12]. Modern provers for first-order logic, such as Vampire and E, are built on it. The type checkers of languages like Haskell and Rust also use unification: they, too, look for terms that make two expressions equal.

**Arithmetic in compilers and checkers.** Formulas about whole numbers with + are everywhere in programs: indices, lengths, loop counters. In 1991, William Pugh described the *Omega test* for compilers [13]. It decides, for example, whether two rounds of a loop can touch the same cell of an array. If not, the compiler may exchange them or run them in parallel. SMT solvers such as Z3 [14] contain a part for linear integer arithmetic, and the checkers in Chapter 23 send such questions to them thousands of times. They do not use automata, but the simplex algorithm with cuts, because most of these formulas have no ∀. If a formula contains products of variables, then by Theorem 18.11 and Theorem 15.9, there is no complete method, and the solver may answer "unknown".

**Automata as a proof tool.** The method of Theorem 18.9 is really used, too. The free program *Walnut* [15] decides statements about famous infinite words, such as the one with the Thue–Morse rule. One writes a formula, Walnut builds the automata, and the answer is a proof. Jeffrey Shallit's book from 2022 [16] contains hundreds of theorems that were proved like this.

**Databases.** The query language SQL is, at its core, first-order logic: `EXISTS` is ∃, and the tables are the relations. So the question "do these two queries always give the same result?" is undecidable in general. (One must take care: tables are finite, and Theorem 18.7 speaks about all worlds. Boris Trakhtenbrot showed in 1950 that the question for finite worlds is undecidable, too [17].)

**Proof assistants.** Programs like Lean [18], Rocq, and Isabelle check proofs that people or programs write. They are built around a small *kernel*, a checker like yours in Part 3 of the lab. Everything else (search, tactics, AI models) may contain mistakes, because the kernel looks at the finished proof. In 2024, the system AlphaProof solved three of the six problems of the International Mathematical Olympiad (two more were left open, and one was solved by another system), with proofs in Lean [19]. The search is hard and may use any trick. The check is simple. This is the same difference as between finding and checking in the class NP (Chapter 20).

**Incompleteness itself has no direct practical use.** Nobody builds a product with it. But it tells people what to expect. No programming language, no set of rules, and no AI model will settle all questions about programs. A tool must be allowed to say "I do not know".

## Summary

- A formula is true or false in a world. It is valid if it is true in all worlds.
- Five rules are enough to prove every valid formula. A search that fails builds a world in which the formula is false.
- So the valid formulas are recognizable. But they are not decidable: the steps of a system of rules can be written as formulas.
- Formulas about numbers with + only can be decided with finite automata. ∃ means "forget a row, and guess it".
- With + and ×, the run of a program can be written as the digits of a few numbers. So truth about numbers cannot even be listed.
- Every system that proves only true formulas misses some true formula, and one can calculate it: "the program *r* never stops", where *r* searches for a proof of this sentence.
- Completeness is about all worlds, incompleteness about the usual numbers.

*To read more.* The course book of Sipser proves that arithmetic with + is decidable, and that truth with + and × is not. Books about logic treat proofs with rules and the completeness theorem. In place of Gödel's original coding of texts, we used counter programs and prime numbers. We leave out: the proof of Theorem 18.13, the theory of worlds (*model theory*), and logic with quantifiers over sets.

## Lab 18: Check, search, decide

**Goal.** Write a checker for proofs, a program that finds proofs, and a program that decides statements about addition. **Time:** about 4 hours. You can stop after each part. **Files:** [lab-18.zip](https://leorium.com/toc/downloads/lab-18.zip). Unpack it, and open a terminal in its folder.

```bash
sh run.sh
```

First read `logic.h`: it describes the trees for formulas and the given functions. The rules are in `lab.h`.

**Part 1. Predictions (15 minutes).** Fill in `predict.h`.

**Part 2. Simple form (20 minutes).** Write `simple_form`.

**Part 3. The checker (50 minutes).** Write `check`. *Hint:* what can go wrong with a name?

**Part 4. The search (75 minutes).** Write `prove`. Your program must remember which terms it has already used for which formula.

**Part 5. Addition (80 minutes).** Write `automaton` and `decide`. *Hint:* in C, −3 / 2 is −1, but step 3 of the proof needs ⌊−3/2⌋ = −2. And think about hidden numbers that are longer than the others, also when a 0 is among their additional digits.

**Questions to answer afterward.** (a) Which part of your program must be right so that one can trust the results of Part 4? (b) Give `prove` the formula "*R* is symmetric and transitive, and every element is related to something, so every element is related to itself". What happens? (c) In Part 5, what does `decide` cost for a formula with 8 variables, even if it is simple? (d) Use `decide` to find the largest amount that one cannot pay with coins of 7, 11, and 13.

<details><summary>Solution and answers (open after trying)</summary>

```c
Node *simple_form(const Node *f, int yes) {
    Node *a = f->part[0], *b = f->part[1];
    switch (f->op) {
    case NOT: return simple_form(a, !yes);
    case AND: return node(yes ? AND : OR, simple_form(a, yes), simple_form(b, yes));
    case OR:  return node(yes ? OR : AND, simple_form(a, yes), simple_form(b, yes));
    case IMP: return node(yes ? OR : AND, simple_form(a, !yes), simple_form(b, yes));
    case ALL: return quantifier(yes ? ALL : EX, f->id, simple_form(a, yes));
    case EX:  return quantifier(yes ? EX : ALL, f->id, simple_form(a, yes));
    default:  return yes ? (Node *)f : node(NOT, (Node *)f, NULL);
    }
}
```

```c
static int has_var(const Node *t) { if (t->op == VAR) return 1; for (int i = 0; i < t->n; i++) if (has_var(t->part[i])) return 1; return 0; }
int check(const Goal *g, const Proof *p) {
    if (!p || p->i < 0 || p->i >= g->n || g->n > LINES) return 0;
    const Node *f = g->f[p->i]; Goal h = *g;
    switch (p->rule) {
    case CLOSE: return p->j >= 0 && p->j < g->n && f->op == REL && g->f[p->j]->op == NOT && same(f, g->f[p->j]->part[0]);
    case SPLIT_OR: if (f->op != OR || g->n == LINES) return 0;
        h.f[p->i] = f->part[0]; h.f[h.n++] = f->part[1]; return check(&h, p->a);
    case SPLIT_AND: if (f->op != AND) return 0;
        h.f[p->i] = f->part[0]; if (!check(&h, p->a)) return 0;
        h.f[p->i] = f->part[1]; return check(&h, p->b);
    case NAME: if (f->op != ALL || !p->t || p->t->op != FUN || p->t->n) return 0;
        for (int i = 0; i < g->n; i++) if (contains(g->f[i], p->t)) return 0;
        h.f[p->i] = put(f->part[0], f->id, p->t); return check(&h, p->a);
    case TERM: if (f->op != EX || g->n == LINES || !p->t || p->t->op != FUN || has_var(p->t)) return 0;
        h.f[h.n++] = put(f->part[0], f->id, p->t); return check(&h, p->a);
    }
    return 0;
}
```

```c
enum { TERMS = 400 };
typedef struct { Goal g; int done[LINES], terms; Node *t[TERMS]; } State;      /* done[i]: with how many terms of the list was the formula i already used? */
static int full;
static void collect(State *s, Node *f) {                           /* add all terms in f that are not yet in the list */
    for (int i = 0; i < f->n; i++) collect(s, f->part[i]);
    if (f->op != FUN || has_var(f)) return;
    for (int i = 0; i < s->terms; i++) if (same(s->t[i], f)) return;
    if (s->terms < TERMS) s->t[s->terms++] = f; else full = 1;
}
static Proof *step(int rule, int i, Node *t, Proof *a, Proof *b) { if (!a || (rule == SPLIT_AND && !b)) return NULL; Proof *p = room(sizeof *p); *p = (Proof){ rule, i, 0, t, a, b }; return p; }
static Proof *search(State *s, int rounds);
static Proof *use_terms(State *s, int rounds, int i, int end, int terms) {      /* one round: the formulas from i to end - 1, with the first terms terms */
    while (i < end && (s->g.f[i]->op != EX || s->done[i] >= terms)) i++;
    if (i == end) return search(s, rounds);
    if (s->g.n == LINES) { full = 1; return NULL; }
    Node *t = s->t[s->done[i]++]; const Node *f = s->g.f[i]; s->done[s->g.n] = 0; s->g.f[s->g.n++] = put(f->part[0], f->id, t);
    return step(TERM, i, t, use_terms(s, rounds, i, end, terms), NULL);
}
static Proof *search(State *s, int rounds) {
    Goal *g = &s->g;
    for (int i = 0; i < g->n; i++) for (int j = 0; j < g->n; j++) if (g->f[i]->op == REL && g->f[j]->op == NOT && same(g->f[i], g->f[j]->part[0])) { Proof *p = room(sizeof *p); p->rule = CLOSE; p->i = i; p->j = j; return p; }
    for (int i = 0; i < g->n; i++) {
        Node *f = g->f[i];
        if (f->op == OR) { if (g->n == LINES) { full = 1; return NULL; } g->f[i] = f->part[0]; s->done[i] = 0; s->done[g->n] = 0; g->f[g->n++] = f->part[1]; return step(SPLIT_OR, i, NULL, search(s, rounds), NULL); }
        if (f->op == ALL) { Node *t = new_name(); g->f[i] = put(f->part[0], f->id, t); s->done[i] = 0; return step(NAME, i, t, search(s, rounds), NULL); }
    }
    for (int i = 0; i < g->n; i++) if (g->f[i]->op == AND) {
        Node *f = g->f[i]; State *copy = malloc(sizeof *copy); s->done[i] = 0; *copy = *s;
        copy->g.f[i] = f->part[0]; Proof *a = search(copy, rounds); free(copy); if (!a) return NULL;
        g->f[i] = f->part[1]; return step(SPLIT_AND, i, NULL, a, search(s, rounds));
    }
    for (int i = 0; i < g->n; i++) collect(s, g->f[i]);
    if (!s->terms) s->t[s->terms++] = new_name();
    for (int i = 0; i < g->n; i++) if (g->f[i]->op == EX && s->done[i] < s->terms) {
        if (!rounds) { full = 1; return NULL; }
        return use_terms(s, rounds - 1, 0, g->n, s->terms);
    }
    return NULL;                                                   /* nothing is left to do: this branch describes a world in which f is false */
}
Proof *prove(Node *f, int rounds, int *ended) {
    State *s = calloc(1, sizeof *s); s->g.n = 1; s->g.f[0] = f; full = 0;
    Proof *p = search(s, rounds); free(s); *ended = p || !full; return p;
}
```

```c
static Auto *atom(const Node *f, int k) {                          /* the state is what is left for the remaining digits */
    int c[8], rest, big = 1; const int le = linear(f, c, &rest); for (int i = 0; i < 8; i++) big += abs(c[i]);
    big += abs(rest); const int dead = 2 * big + 1; Auto *a = new_auto(2 * big + 2, k), *b;
    for (int q = 0; q < dead; q++) {
        a->yes[q] = le ? q - big >= 0 : q == big;
        for (int x = 0; x < 1 << k; x++) { int v = q - big; for (int i = 0; i < k; i++) if (x >> i & 1) v -= c[i];
            a->to[(q << k) + x] = !le && v % 2 ? dead : (v - (v & 1)) / 2 + big; }
    }
    for (int x = 0; x < 1 << k; x++) a->to[(dead << k) + x] = dead;
    const int start = rest + big; b = new_auto(a->n, k);           /* the start state must have the number 0: exchange two states */
    #define N(q) ((q) == start ? 0 : (q) == 0 ? start : (q))
    for (int q = 0; q < a->n; q++) { b->yes[N(q)] = a->yes[q]; for (int x = 0; x < 1 << k; x++) b->to[(N(q) << k) + x] = N(a->to[(q << k) + x]); }
    return smaller(b);
}
```

```c
static Auto *no(Auto *a) { for (int q = 0; q < a->n; q++) a->yes[q] = !a->yes[q]; return a; }
static Auto *both(const Auto *a, const Auto *b) {                  /* the product: state p of a and q of b together are p * b->n + q */
    Auto *c = new_auto(a->n * b->n, a->k);
    for (int p = 0; p < a->n; p++) for (int q = 0; q < b->n; q++) {
        c->yes[p * b->n + q] = a->yes[p] && b->yes[q];
        for (int x = 0; x < 1 << a->k; x++) c->to[((p * b->n + q) << a->k) + x] = a->to[(p << a->k) + x] * b->n + b->to[(q << a->k) + x]; }
    return smaller(c);
}
static Auto *exists(const Auto *a, int v) {
    const int k = a->k, bit = 1 << v, n = a->n; int cap = 64, m = 1; unsigned char *good = room((size_t)n), *set = calloc((size_t)cap, (size_t)n), *new = malloc((size_t)n); memcpy(good, a->yes, (size_t)n);
    for (int again = 1; again;) { again = 0; for (int q = 0; q < n; q++) if (!good[q] && (good[a->to[q << k]] || good[a->to[(q << k) + bit]])) good[q] = again = 1; }   /* the hidden number may be longer than the others */
    int *to = malloc(((size_t)cap << k) * sizeof(int)); set[0] = 1;
    for (int i = 0; i < m; i++) for (int x = 0; x < 1 << k; x++) {                                 /* the subset construction (Theorem 5.3) */
        memset(new, 0, (size_t)n); for (int q = 0; q < n; q++) if (set[i * n + q]) new[a->to[(q << k) + (x | bit)]] = new[a->to[(q << k) + (x & ~bit)]] = 1;
        int j = 0; while (j < m && memcmp(set + j * n, new, (size_t)n)) j++;
        if (j == m) { if (m == cap) { cap *= 2; set = realloc(set, (size_t)cap * (size_t)n); to = realloc(to, ((size_t)cap << k) * sizeof(int)); } memcpy(set + m++ * n, new, (size_t)n); }
        to[(i << k) + x] = j;
    }
    Auto *b = new_auto(m, k); memcpy(b->to, to, ((size_t)m << k) * sizeof(int)); for (int i = 0; i < m; i++) for (int q = 0; q < n; q++) b->yes[i] |= set[i * n + q] && good[q];
    free(set); free(new); free(to); return smaller(b);
}
Auto *automaton(const Node *f, int k) {
    switch (f->op) {
    case NOT: return no(automaton(f->part[0], k));
    case AND: return both(automaton(f->part[0], k), automaton(f->part[1], k));
    case OR:  return no(both(no(automaton(f->part[0], k)), no(automaton(f->part[1], k))));
    case IMP: return no(both(automaton(f->part[0], k), no(automaton(f->part[1], k))));
    case EX:  return exists(automaton(f->part[0], k), f->id);
    case ALL: return no(exists(no(automaton(f->part[0], k)), f->id));
    default:  return atom(f, k);
    }
}
int decide(const Node *f, int k) { return automaton(f, k)->yes[0]; }
```

The predictions are 0, 1, 1, 1, and 0. For the first one, see World 1 in Figure 18.1.

(a) Only `check` and `simple_form` (and the given functions that they use). If `prove` has a mistake, it finds no proof, or a wrong one that `check` refuses. But this holds only for the answer "here is a proof". For the answer "there is no proof", you must trust `prove`, unless it also prints the world, and a second small program checks it. (b) The formula is valid. With one or two rounds, the search gives up. With three, our solution finds a proof, but it has 329 steps. A person needs only a few: *x* is related to some *y*, so *y* to *x*, so *x* to itself. The search uses every term for every ∃, and nearly all of these steps are useless. A real prover chooses the terms by unification. (c) There are 2⁸ = 256 letters, so each state needs a table with 256 entries. Real tools store these tables in a compressed form. (d) 30. Try the formula "every *n* ≥ *N* can be paid" for growing *N*, until it is true for the first time. This is *N* = 31.

</details>

## Quiz 18

Allow 100 minutes, on paper. The facts in questions 7, 8, 10, and 11 are standard in this field.

1. Bring into simple form: ¬∀*x* (*P*(*x*) → ∃*y* (*R*(*x*, *y*) ∧ ¬*Q*(*y*))).
2. Valid or not? Give a proof with the five rules, or a world in which the formula is false. (a) (∀*x* (*P*(*x*) ∨ *Q*(*x*))) → (∀*x* *P*(*x*)) ∨ (∀*x* *Q*(*x*)). (b) (∃*x* (*P*(*x*) ∨ *Q*(*x*))) → (∃*x* *P*(*x*)) ∨ (∃*x* *Q*(*x*)).
3. Write as a formula about numbers: (a) "*x* and *y* have no common divisor except 1"; (b) "there are infinitely many pairs of primes with the difference 2".
4. True or false? (a) If *F* is not valid, then ¬*F* is valid. (b) If *F* is a closed formula about numbers, then *F* or ¬*F* is in TRUE. (c) The set of all formulas that can be proved from Peano's axioms is recognizable. (d) It is decidable. (e) Find the mistake: "By Theorem 18.5, Peano's axioms are complete. So every true formula about numbers has a proof from them."
5. A student changes the rule *term*: the formula ∃*x* *A* is removed after its use. Is the new system sound? Is it complete?
6. Build the automaton of Theorem 18.9 for the formula *x* ≤ 2*y* (that is, *x* − 2*y* ≤ 0). Give all states that can be reached and the accepting ones, and test it with *x* = 5, *y* = 3.
7. Show: the set of all closed formulas that are false in at least one *finite* world is recognizable.
8. Give a formula that is true in some infinite world, but in no finite one. What does this say about question 7 and the set of formulas that are not valid?
9. Show: for formulas without function names in which the simple form has all quantifiers in front, first only ∀, then only ∃, validity is decidable.
10. Let *T* be a set of axioms that a program can list, and suppose that for each closed formula *F* about numbers, either *F* or ¬*F* follows from *T*, but not both. Show that it is decidable whether *F* follows from *T*. What does this mean for Peano's axioms?
11. (Tarski.) Suppose that there were a formula True(*x*) about numbers with one free variable such that for each closed formula *F* with the number *n* (all formulas are numbered by a program), True(*n*) is true if and only if *F* is true. Show that this is impossible. You may use that for each computable function *f*, there is a formula that says "*y* = *f*(*x*)".
12. *Transfer.* A team wants to check automatically whether two versions of a function always return the same value. The function has no loops, and it uses only `if`, comparisons, +, and multiplication by constants, on whole numbers. Can this be decided? Now the machine calculates with 64 bits, so that sums can overflow. What changes in theory, and what in practice?
13. *Design.* You build a tool that lets an AI model write proofs about your company's programs. Which part must you check most carefully? Name two ways in which a bad result can still get through, although each proof was accepted.

<details><summary>Answers (open after finishing the whole quiz)</summary>

1. ∃*x* (*P*(*x*) ∧ ∀*y* (¬*R*(*x*, *y*) ∨ *Q*(*y*))).

2. (a) Not valid: two elements *a* and *b*, *P* true only for *a*, *Q* true only for *b*. (b) Valid. The simple form is ∀*x* (¬*P*(*x*) ∧ ¬*Q*(*x*)) ∨ (∃*x* *P*(*x*) ∨ ∃*x* *Q*(*x*)). *or* twice, *name* with *a*, then *and*. First goal: ¬*P*(*a*), ∃*x* *P*(*x*), ∃*x* *Q*(*x*). *term* with *a* gives *P*(*a*), *close*. The second goal is the same with *Q*.

3. (a) ∀*d* ((∃*e* *x* = *d* × *e*) ∧ (∃*e* *y* = *d* × *e*) → *d* = 1). (b) With Prime(*p*) as in Section 18.4: ∀*n* ∃*p* (*n* < *p* ∧ Prime(*p*) ∧ Prime(*p* + 2)).

4. (a) False: *P*(*c*) is true in some worlds and false in others. (b) True: here, there is only one world. (c) True, by Theorem 18.6. (d) False: all formulas in it are true, and it contains Stops(*p*) whenever this is true. So one could decide whether *p* stops. (e) Theorem 18.5 speaks about formulas that are true in *every* world in which the axioms are true. A formula can be true for the usual numbers and false in another such world.

5. It is sound: step 5 in the proof of Theorem 18.4 still works, with one formula less. It is not complete: the formula in question 1 of Section 18.2 needs the rule twice for the same formula. With one use, no proof closes.

6. The start state is 0. From the state *s* with the digits *x*, *y*, one goes to ⌊(*s* − *x* + 2*y*)/2⌋. From 0: (0,0) → 0, (1,0) → −1, (0,1) → 1, (1,1) → 0. From −1: (0,0) → −1, (1,0) → −1, (0,1) → 0, (1,1) → 0. From 1: (0,0) → 0, (1,0) → 0, (0,1) → 1, (1,1) → 1. So the states are −1, 0, 1, and 0 and 1 accept. For *x* = 5 = 101 and *y* = 3 = 011, the last digit first: (1,1) → 0, (0,1) → 1, (1,0) → 0. It accepts, and 5 ≤ 6.

7. For *n* = 1, 2, 3, ..., go through all worlds with the elements 1 to *n* for the names in the formula. There are finitely many for each *n*, and in each one, the truth value can be calculated with loops. If one is found in which the formula is false, accept.

8. For example, "*R* is transitive, no element is related to itself, and every element is related to some element": ∀*x* ∀*y* ∀*z* (*R*(*x*, *y*) ∧ *R*(*y*, *z*) → *R*(*x*, *z*)), ∀*x* ¬*R*(*x*, *x*), and ∀*x* ∃*y* *R*(*x*, *y*), connected with ∧. The numbers with < are such a world. In a finite world, follow the arrows until an element comes twice. By transitivity, it is related to itself. The negation of this formula is not valid, but true in all finite worlds. So the search in question 7 does not find all formulas that are not valid. (It cannot: this set is not recognizable.)

9. Use the search of Theorem 18.5. The rule *name* removes all ∀ and gives finitely many names. Afterward, there are only ∃ and formulas without quantifiers, so no new names appear. Without function names, there are no other terms. So there are only finitely many terms to use, and the search ends.

10. To decide *F*, start the program of Theorem 18.6 for *F* and for ¬*F* at the same time. One of them accepts, and only one. For Peano's axioms, everything that follows is true in the usual world. If they decided every formula, then what follows would be exactly TRUE, and TRUE would be decidable. This contradicts Theorem 18.11. So some formula is left undecided. (This is a second proof of a weaker form of Theorem 18.12.)

11. Number all formulas with one free variable, $`F_0(x), F_1(x), \ldots`$. Let *f*(*n*) be the number of the closed formula $`F_n(n)`$ (the number *n* in the place of *x*). This function is computable. If True exists, then "∃*y* (*y* = *f*(*x*) ∧ ¬True(*y*))" is a formula with one free variable, say $`F_k(x)`$. Then $`F_k(k)`$ is true if and only if True(*f*(*k*)) is false, that is, if and only if $`F_k(k)`$ is false. Contradiction.

12. Yes. Both functions can be written as formulas with + and ≤. "There is an input for which the results are different" is a closed formula without ×, and Theorem 18.9 decides it. (Theorem 18.9 is about 0, 1, 2, ... For whole numbers that may be negative, write each one as *a* − *b*, and bring the subtracted parts to the other side.) With 64 bits, there are only finitely many inputs, so in theory everything is decidable, even with multiplication. In practice, one needs other methods, for example a translation into a formula of propositional logic and a SAT solver (Chapters 22 and 23). And the answer can be different: *x* + 1 > *x* is true for whole numbers, but not with overflow.

13. The checker (the kernel), and the way in which programs and claims are translated into formulas. A bad result can get through if the *claim* is not what you wanted, for example because it forgets a case. It can also get through if somebody added a false axiom, or if the model of the program does not fit to the real machine (overflow, compiler, hardware).

If you missed question 1, 2, 5, or 9, reread Sections 18.1 and 18.2; for 7 and 8, 18.3; for 3, 6, and 12, 18.4; for 11, 18.5; for 4 and 10, 18.6; and for 13, "From idea to use".

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| first-order logic | 一階邏輯 | completeness theorem | 完備性定理 |
| structure, model | 結構、模型 | incompleteness theorem | 不完備定理 |
| valid | 恆真、有效 | consistent | 一致的 |
| free, bound variable | 自由變數、約束變數 | unification | 合一 |

## References

1. Kurt Gödel, "Die Vollständigkeit der Axiome des logischen Funktionenkalküls", *Monatshefte für Mathematik und Physik* 37, 1930, pp. 349–360. [doi:10.1007/BF01696781](https://doi.org/10.1007/BF01696781).
2. Alonzo Church, "A Note on the Entscheidungsproblem", *Journal of Symbolic Logic* 1(1), 1936, pp. 40–41. [doi:10.2307/2269326](https://doi.org/10.2307/2269326).
3. A. M. Turing, "On Computable Numbers, with an Application to the Entscheidungsproblem", *Proceedings of the London Mathematical Society* s2-42, 1937, pp. 230–265. [doi:10.1112/plms/s2-42.1.230](https://doi.org/10.1112/plms/s2-42.1.230).
4. J. Richard Büchi, "Weak Second-Order Arithmetic and Finite Automata", *Zeitschrift für mathematische Logik und Grundlagen der Mathematik* 6, 1960, pp. 66–92. [doi:10.1002/malq.19600060105](https://doi.org/10.1002/malq.19600060105).
5. Felix Klaedtke, "Bounds on the Automata Size for Presburger Arithmetic", *ACM Transactions on Computational Logic* 9(2), 2008, pp. 1–34. [doi:10.1145/1342991.1342995](https://doi.org/10.1145/1342991.1342995).
6. Michael J. Fischer and Michael O. Rabin, "Super-Exponential Complexity of Presburger Arithmetic", 1974; reprinted in *Quantifier Elimination and Cylindrical Algebraic Decomposition*, Springer, 1998, pp. 122–135. [doi:10.1007/978-3-7091-9459-1_5](https://doi.org/10.1007/978-3-7091-9459-1_5).
7. George E. Collins, "Quantifier Elimination for Real Closed Fields by Cylindrical Algebraic Decomposition", *Automata Theory and Formal Languages*, 1975, pp. 134–183. [doi:10.1007/3-540-07407-4_17](https://doi.org/10.1007/3-540-07407-4_17).
8. Kurt Gödel, "Über formal unentscheidbare Sätze der Principia Mathematica und verwandter Systeme I", *Monatshefte für Mathematik und Physik* 38, 1931, pp. 173–198. [doi:10.1007/BF01700692](https://doi.org/10.1007/BF01700692).
9. Barkley Rosser, "Extensions of Some Theorems of Gödel and Church", *Journal of Symbolic Logic* 1(3), 1936, pp. 87–91. [doi:10.2307/2269028](https://doi.org/10.2307/2269028).
10. Paul J. Cohen, "The Independence of the Continuum Hypothesis", *Proceedings of the National Academy of Sciences* 50(6), 1963, pp. 1143–1148. [doi:10.1073/pnas.50.6.1143](https://doi.org/10.1073/pnas.50.6.1143).
11. Jeff Paris and Leo Harrington, "A Mathematical Incompleteness in Peano Arithmetic", *Handbook of Mathematical Logic*, 1977, pp. 1133–1142. [doi:10.1016/S0049-237X(08)71130-3](https://doi.org/10.1016/S0049-237X%2808%2971130-3).
12. J. A. Robinson, "A Machine-Oriented Logic Based on the Resolution Principle", *Journal of the ACM* 12(1), 1965, pp. 23–41. [doi:10.1145/321250.321253](https://doi.org/10.1145/321250.321253).
13. William Pugh, "The Omega Test: A Fast and Practical Integer Programming Algorithm for Dependence Analysis", *Supercomputing* 1991, pp. 4–13. [doi:10.1145/125826.125848](https://doi.org/10.1145/125826.125848).
14. Leonardo de Moura and Nikolaj Bjørner, "Z3: An Efficient SMT Solver", *TACAS* 2008, pp. 337–340. [doi:10.1007/978-3-540-78800-3_24](https://doi.org/10.1007/978-3-540-78800-3_24).
15. Hamoon Mousavi, "Automatic Theorem Proving in Walnut", 2016. [arXiv:1603.06017](https://arxiv.org/abs/1603.06017).
16. Jeffrey Shallit, *The Logical Approach to Automatic Sequences*, Cambridge University Press, 2022. [doi:10.1017/9781108775267](https://doi.org/10.1017/9781108775267).
17. Leonid Libkin, *Elements of Finite Model Theory*, Springer, 2004. (Chapter 9 contains Trakhtenbrot's theorem.) [doi:10.1007/978-3-662-07003-1](https://doi.org/10.1007/978-3-662-07003-1).
18. Leonardo de Moura and Sebastian Ullrich, "The Lean 4 Theorem Prover and Programming Language", *CADE* 2021, pp. 625–635. [doi:10.1007/978-3-030-79876-5_37](https://doi.org/10.1007/978-3-030-79876-5_37).
19. Thomas Hubert and others, "Olympiad-Level Formal Mathematical Reasoning with Reinforcement Learning", *Nature*, 2025. [doi:10.1038/s41586-025-09833-y](https://doi.org/10.1038/s41586-025-09833-y).
20. Julia Robinson, "Definability and Decision Problems in Arithmetic", *Journal of Symbolic Logic* 14(2), 1949, pp. 98–114. [doi:10.2307/2266510](https://doi.org/10.2307/2266510).
