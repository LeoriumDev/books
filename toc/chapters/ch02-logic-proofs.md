# Chapter 2. Logic and proofs

Chapter 1 proved that a certain program cannot exist. The proof had seven numbered steps, and you had to agree to each of them. But how do you know that a step is allowed? And how do you find a proof of your own, when the page is still empty?

This chapter answers both questions. The first half is about the language of proofs: small words such as *not*, *or*, *if*, *every*, and *some*, which have a precise meaning here. The second half is about the work: the usual ways to build a proof, the usual ways to get it wrong, and a program that checks proofs for you.

You use this kind of thinking already. Every `if` in a program is a small piece of logic, and a wrong `!` or a wrong `&&` is a bug. In this chapter you learn to find such bugs in arguments, too.

By the end of the chapter you should be able to:

- say in which cases an "if ... then" statement is true, and find its contrapositive and its converse;
- negate a statement with *and*, *or*, *every*, and *some*, without guessing;
- read "for every ... there is ..." and explain why the order of these words matters;
- choose between a direct proof, a proof of the contrapositive, a proof by contradiction, a proof by cases, and a construction, and carry it out;
- find the first wrong step in a false proof;
- explain why a program can check a proof with complete certainty.

You need Chapter 1.

## 2.1 Statements and worlds

A **statement** is a sentence that is either true or false. "7 is a prime number" is a true statement, and "7 is even" is a false one. "Is 7 prime?" is a question, and "*n* is prime" is not a statement as long as we do not know what *n* is.

We build larger statements from smaller ones with a few words. In C you know three of them:

- *not a* is true if *a* is false. In C: `!a`.
- *a and b* is true if both are true. In C: `a && b`.
- *a or b* is true if at least one is true. In C: `a || b`. It is also true if *both* are true. In daily language, "tea or coffee" often means only one of them. In this book, *or* never means that.

The fourth word has no sign of its own in C, and it is the most important one in proofs.

### If ... then

"If *a*, then *b*" is called an **implication**. We write *a* ⇒ *b* and say "*a* implies *b*". What does it claim? Think of a promise next to a door:

> If you pay, then the door opens.

There are four cases. When has the promise been broken?

<figure>
<img src="../figures/fig02-1.svg" width="680" alt="The promise: if you pay, then the door opens. Four cases. Paid and open: kept. Paid and closed: broken. Not paid and open: not broken. Not paid and closed: not broken.">
<figcaption><b>Figure 2.1</b> The promise "if you pay, then the door opens" is broken in one case only: you paid, and the door stayed closed.</figcaption>
</figure>

If you did not pay, the promise says nothing about the door. Whether it opens or not, nobody lied to you. So the implication *a* ⇒ *b* is false if *a* is true and *b* is false, and it is true in all other cases. In C, you can write it as `!a || b`.

This program prints all cases:

```text
  a     b     !a    a && b  a || b  !a || b
  true  true  false true    true    true
  true  false false false   true    false
  false true  true  false   true    true
  false false true  false   false   true

```

The last column looks strange at first. "If 7 is even, then 100 is prime" is a true statement, because 7 is not even. An implication whose first part is false is called **vacuously true**. It claims nothing, so it cannot be wrong. Note also that ⇒ does not speak about causes. It speaks only about which cases occur.

One more word: "*a* **if and only if** *b*" means that both are true or both are false. We write *a* ⇔ *b*. It is the same as (*a* ⇒ *b*) and (*b* ⇒ *a*). Chapter 1 used "exactly if" for it.

### Worlds

A pattern such as "*a* and not *b*", with letters in place of statements, is called a **formula**. By itself it is neither true nor false, because the letters are open. A **world** fixes for each letter whether it is true or false. Then the formula becomes a statement. For two letters there are four worlds, the four lines of the table. For *n* letters there are $`2^n`$. (Many books say *truth assignment* in place of "world".)

The formula (*a* ⇒ *b*) or (*b* ⇒ *a*) is true in *every* world. Try to make it false: then *a* ⇒ *b* must be false, so *a* is true and *b* is false. But then *b* ⇒ *a* is true. A formula that is true in every world is called a **tautology**. A formula that is true in at least one world is called **satisfiable**. For example, *a* and *b* is satisfiable, but *a* and not *a* is not.

Two formulas are **equivalent** if they have the same value in every world. This is something a program can check: try all worlds. For 3 letters there are 8 of them. For 100 letters there are more than $`10^{30}`$, and this way of checking is hopeless. Whether there is a much better way is an open question to which a later part of the book is devoted.

### Check yourself

1. In which worlds is "(not *a*) ⇒ *b*" false? Which shorter formula is equivalent to it?
2. A shop says: "If you find a lower price, we pay the difference." You find no lower price, and the shop gives you money anyway. Did it break its promise?
3. How many worlds are there for the letters *a* to *f*?

<details><summary>Answers</summary>

1. Only where *a* and *b* are both false. So it is equivalent to "*a* or *b*".
2. No. The first part is false, so the implication is true.
3. $`2^6`$ = 64.

</details>

## 2.2 Turning statements around

Many proofs begin with replacing a statement by an equivalent one that is easier to handle. Two such rules are used again and again.

<div class="thm" id="thm-2-1" data-status="proved" data-uses="">

**Theorem 2.1 (De Morgan's laws).** For all statements *a* and *b*: "not (*a* and *b*)" is equivalent to "(not *a*) or (not *b*)", and "not (*a* or *b*)" is equivalent to "(not *a*) and (not *b*)".

</div>
<div class="proof">

*Idea.* Compare when each side is false or true.

1. "not (*a* and *b*)" is false exactly if "*a* and *b*" is true, that is, if both *a* and *b* are true.
2. "(not *a*) or (not *b*)" is false exactly if both parts of the *or* are false, that is, if both *a* and *b* are true.
3. By steps 1 and 2, the two statements are false in the same worlds. So they are true in the same worlds, too, and they are equivalent.
4. "not (*a* or *b*)" is true exactly if "*a* or *b*" is false, that is, if both *a* and *b* are false.
5. "(not *a*) and (not *b*)" is true exactly if both parts are true, that is, if both *a* and *b* are false. So these two are equivalent as well.

</div>

In words: to negate an *and*, negate the parts and write *or*, and the other way around. "The file is not both open and writable" means that it is not open *or* not writable. In C, `!(p != NULL && n > 0)` is the same as `p == NULL || n <= 0`.

What is the negation of an implication? "If you pay, the door opens" is false in exactly one case: you pay *and* the door does not open. So "not (*a* ⇒ *b*)" is equivalent to "*a* and not *b*". Note that the negation is not an implication.

### Contrapositive and converse

From *a* ⇒ *b* you can make two other implications:

- the **contrapositive**: (not *b*) ⇒ (not *a*);
- the **converse**: *b* ⇒ *a*.

They look similar, but one of them says the same as the original, and the other does not.

<div class="thm" id="thm-2-2" data-status="proved" data-uses="">

**Theorem 2.2 (contrapositive).** For all statements *a* and *b*, the implication *a* ⇒ *b* is equivalent to its contrapositive (not *b*) ⇒ (not *a*).

</div>
<div class="proof">

*Idea.* An implication is false in one case only, so we compare these cases.

1. *a* ⇒ *b* is false exactly if *a* is true and *b* is false.
2. (not *b*) ⇒ (not *a*) is false exactly if "not *b*" is true and "not *a*" is false. That means that *b* is false and *a* is true.
3. These are the same worlds. So both implications have the same value in every world.

</div>

The converse is a different statement. Here is an example with numbers.

<figure>
<img src="../figures/fig02-2.svg" width="680" alt="The numbers from 1 to 12. Multiples of 4, which are 4, 8, and 12, lie inside the even numbers 2, 4, 6, 8, 10, 12. The odd numbers lie outside of both.">
<figcaption><b>Figure 2.2</b> An implication, its contrapositive, and its converse for the numbers 1 to 12. What lies in the inner region also lies in the outer one. So what is not in the outer region cannot be in the inner one.</figcaption>
</figure>

To take the converse for the original is one of the most common errors in arguments. "If the server is down, the page does not load. The page does not load. So the server is down." Perhaps your cable is unplugged.

### Check yourself

1. Write the contrapositive and the converse of "if a program never repeats a line, then it halts". Which of the two is false? Give an example.
2. Negate: "The password is long and it contains a digit."
3. Negate: "If the test passes, the program is correct."

<details><summary>Answers</summary>

1. Contrapositive: if a program does not halt, then it repeats a line. Converse: if a program halts, then it never repeats a line. The converse is false: `prime.c` from Chapter 1 repeats the lines of its loop for 91, and it halts.
2. The password is not long, or it contains no digit.
3. The test passes, and the program is not correct.

</details>

## 2.3 For every, there is

"*n* is prime" becomes a statement as soon as *n* has a value. Such a sentence with a gap is called a **predicate**. We write *P*(*n*) for it. In C it is a function that returns true or false, such as `is_prime(n)`.

There are two ways to make one statement out of a predicate without choosing a value:

- "**for every** *n*, *P*(*n*)" is true if *P*(*n*) is true for each value of *n*. The sign is ∀.
- "**there is** an *n* with *P*(*n*)" is true if *P*(*n*) is true for at least one value of *n*. The sign is ∃.

These two are called **quantifiers**. We always have to say which values are meant: for every *integer*, for every *string*, for every *program*.

If there are only finitely many values, quantifiers are loops. ∀ is a loop that looks for a failure, and ∃ is a loop that looks for a success. If there are infinitely many values, the loop for ∀ ends only if it finds a failure, and the loop for ∃ only if it finds a success. If ∀ is true, or ∃ is false, we wait forever. Then we need a proof.

What if there are *no* values at all? "Every student in this empty room is a genius" is true, because nobody contradicts it. The loop for ∀ does not find a failure. And "there is a genius in this empty room" is false.

### The order matters

Most statements in this book have more than one quantifier. Read them slowly, from left to right.

Consider four users of a website where everybody may follow everybody, also themselves. Compare these two statements:

- For every user *x* there is a user *y* such that *x* follows *y*.
- There is a user *y* such that for every user *x*, *x* follows *y*.

The first says that everybody follows *somebody*, perhaps each a different one. The second says that there is one star, the *same* for all.

<figure>
<img src="../figures/fig02-3.svg" width="680" alt="Two tables of who follows whom, for four users. On the left, each row has a mark, but no column is full: each user follows somebody, but nobody is followed by all. On the right, column 2 is full: user 2 is followed by all.">
<figcaption><b>Figure 2.3</b> A dot in row <i>x</i> and column <i>y</i> means that <i>x</i> follows <i>y</i>. For "for every x there is a y", each row needs a dot. For "there is a y such that for every x", one column must be full.</figcaption>
</figure>

In C, the difference is which loop is outside:

```c
/* follows[x][y] is true if user x follows user y */
static const bool follows[4][4] = {
    { 0, 1, 0, 0 }, { 0, 0, 1, 0 }, { 0, 1, 0, 0 }, { 0, 0, 1, 0 } };

/* for every x there is a y */
bool everyone_follows_someone(void) {
    for (int x = 0; x < 4; x++) {
        bool found = false;
        for (int y = 0; y < 4; y++) found = found || follows[x][y];
        if (!found) return false;
    }
    return true;
}

/* there is a y such that for every x */
bool someone_is_followed_by_everyone(void) {
    for (int y = 0; y < 4; y++) {
        bool all = true;
        for (int x = 0; x < 4; x++) all = all && follows[x][y];
        if (all) return true;
    }
    return false;
}
```

```text
for every x there is a y:             true
there is a y such that for every x:   false

```

It helps to think of a game. For "for every *x* there is a *y*", your opponent chooses *x* first. You see it, and then you choose a *y* that fits. For "there is a *y* such that for every *x*", you must choose *y* first, and your opponent can answer with the worst possible *x*. So the second is harder to reach. If it is true, the first is true as well: just always play your star. The other direction fails.

You have met such statements already. "The language *L* is decidable" means:

> There is a program *M* such that for every string *w*, *M* stops on *w* with the right answer.

Turn the quantifiers around, and you get: "for every string *w* there is a program *M* that stops on *w* with the right answer." This is true for *every* language, and it is worthless. For each *w* we may take a program that always says yes, or one that always says no. One of them is right for this single *w*. The whole difficulty of a decidable language lies in the order of two quantifiers.

### Negation

When is "every test passes" false? It is not necessary that all tests fail. One failure is enough.

<div class="thm" id="thm-2-3" data-status="proved" data-uses="">

**Theorem 2.3 (negation of quantifiers).** For every predicate *P* and every collection of values: "not (for every *x*, *P*(*x*))" is equivalent to "there is an *x* with not *P*(*x*)". And "not (there is an *x* with *P*(*x*))" is equivalent to "for every *x*, not *P*(*x*)".

</div>
<div class="proof">

*Idea.* We only have to look at what the words mean.

1. "For every *x*, *P*(*x*)" is true if *P*(*x*) is true for each value. So it is false exactly if there is at least one value *x* for which *P*(*x*) is false.
2. That *P*(*x*) is false means that "not *P*(*x*)" is true for this *x*. So the negation says exactly: there is an *x* with not *P*(*x*). This is the first part.
3. "There is an *x* with *P*(*x*)" is true if at least one value has a true *P*(*x*). So it is false exactly if no value has one, that is, if *P*(*x*) is false for each value.
4. That says: for every *x*, not *P*(*x*). This is the second part.

</div>

So a negation moves through a row of quantifiers from left to right. It turns each ∀ into ∃ and each ∃ into ∀, and at the end it negates the predicate. An example with the definition above:

**Table 2.1** Negating "*L* is decidable", step by step.

| step | statement |
|---|---|
| start | not (there is a program *M* such that for every string *w*, *M* is right on *w*) |
| past ∃ | for every program *M*, not (for every string *w*, *M* is right on *w*) |
| past ∀ | for every program *M* there is a string *w* such that *M* is not right on *w* |

Here "*M* is right on *w*" means that it stops with the right answer. The last line tells you how to prove that a language is undecidable. You get an arbitrary program *M*, and you must find a string on which it fails. This is exactly what `trouble` did in Chapter 1.

### Check yourself

1. True or false, for the integers? (a) For every *x* there is a *y* with *y* > *x*. (b) There is a *y* such that for every *x*, *y* > *x*. (c) There is a *y* such that for every *x*, *x* × *y* = *y*.
2. Negate: "For every lock there is a key that opens it."
3. "All prime numbers between 24 and 28 are even." True or false?

<details><summary>Answers</summary>

1. (a) True: take *y* = *x* + 1. (b) False: whatever *y* is, the number *x* = *y* is a counterexample. (c) True: *y* = 0.
2. There is a lock that no key opens. In detail: there is a lock such that for every key, the key does not open it.
3. True, vacuously. The numbers 25, 26, and 27 are not prime, so there are no such primes.

</details>

## 2.4 Sets

Chapter 1 used the word *set* for languages and alphabets. A **set** is a collection of things, its **elements**. We write *x* ∈ *A* if *x* is an element of *A*, and *x* ∉ *A* if it is not. A set is determined by its elements alone. Neither order nor repetition counts: {2, 3}, {3, 2}, and {2, 3, 3} are the same set.

A large set is described by a predicate: {*n* : *n* is a prime number} is the set of all *n* with this property. So sets and predicates are two views of the same thing, and the words of logic have partners for sets.

**Table 2.2** Logic and sets.

| for sets | in words | *x* is in it exactly if |
|---|---|---|
| *A* ∪ *B*, **union** | elements of *A* or *B* | *x* ∈ *A* or *x* ∈ *B* |
| *A* ∩ *B*, **intersection** | elements of both | *x* ∈ *A* and *x* ∈ *B* |
| the **complement** of *A* | everything else | not *x* ∈ *A* |
| *A* ∖ *B*, **difference** | in *A*, but not in *B* | *x* ∈ *A* and not *x* ∈ *B* |

For the complement we must know what "everything" is. For languages over {0, 1}, it is the set of all strings over {0, 1}. The set without elements is the **empty set**, ∅.

*A* is a **subset** of *B*, written *A* ⊆ *B*, if every element of *A* is an element of *B*. In other words: for every *x*, *x* ∈ *A* ⇒ *x* ∈ *B*. In Figure 2.2, the multiples of 4 are a subset of the even numbers. The empty set is a subset of every set, vacuously.

Two sets are equal if they have the same elements. So a proof of *A* = *B* shows for every *x*: *x* ∈ *A* if and only if *x* ∈ *B*. Here is an example.

<div class="thm" id="thm-2-4" data-status="proved" data-uses="2.1">

**Theorem 2.4 (De Morgan for sets).** For all sets *A* and *B* of elements of a set *U*, the complement of *A* ∪ *B* is the intersection of the complements of *A* and *B*. And the complement of *A* ∩ *B* is the union of their complements.

</div>
<div class="proof">

*Idea.* Translate to logic, use Theorem 2.1, and translate back.

1. Let *x* be any element of *U*. Then *x* is in the complement of *A* ∪ *B* exactly if not (*x* ∈ *A* or *x* ∈ *B*).
2. By Theorem 2.1, this is equivalent to: (not *x* ∈ *A*) and (not *x* ∈ *B*).
3. That says that *x* is in the complement of *A* and in the complement of *B*, so *x* is in the intersection of the complements.
4. Steps 1 to 3 hold for every *x* in *U*, so the two sets have the same elements. They are equal.
5. The second part is the same with *and* in place of *or*: *x* is not in *A* ∩ *B* exactly if not (*x* ∈ *A* and *x* ∈ *B*), exactly if (not *x* ∈ *A*) or (not *x* ∈ *B*), exactly if *x* is in the union of the complements.

</div>

<figure>
<img src="../figures/fig02-4.svg" width="680" alt="Sets as rows of bits over the elements 0 to 7. A is 1, 2, 3, 5. B is 2, 3, 6. The complement of the union is 0, 4, 7. The intersection of the two complements is also 0, 4, 7.">
<figcaption><b>Figure 2.4</b> Sets of the numbers 0 to 7 as rows of bits. The complement of the union (fourth row) is the intersection of the complements (last row). In C, with sets stored in the bits of integers, this is <code>~(a | b) == (~a &amp; ~b)</code>.</figcaption>
</figure>

### Check yourself

1. Let *A* = {1, 2, 3, 5} and *B* = {2, 3, 6}. What are *A* ∪ *B*, *A* ∩ *B*, and *A* ∖ *B*?
2. Is ∅ ∈ {1, 2}? Is ∅ ⊆ {1, 2}?
3. The language *L* is decidable. Is its complement decidable, too?

<details><summary>Answers</summary>

1. {1, 2, 3, 5, 6}, {2, 3}, and {1, 5}.
2. No: the elements are 1 and 2. Yes: every element of ∅ is in {1, 2}, because there is none.
3. Yes. Take the program that decides *L*, and exchange the answers yes and no. It still stops on every string.

</details>

## 2.5 Ways to build a proof

A **proof** is a list of steps that leads from what we already know to the claim, such that each step follows from the ones before. This section shows five ways to build one. They are not five kinds of logic. They are five first moves.

We use whole numbers for the examples, because everybody knows them. An integer *n* is **even** if *n* = 2*k* for an integer *k*, and **odd** if *n* = 2*k* + 1 for an integer *k*. Every integer is one of the two, and never both: divide by 2, and look at the remainder.

### Direct proof

Start with the assumption, use the definitions, and calculate until the claim appears.

<div class="thm" id="thm-2-5" data-status="proved" data-uses="">

**Lemma 2.5 (odd products).** If *m* and *n* are odd integers, then *m* × *n* is odd.

</div>
<div class="proof">

*Idea.* Write both numbers in the form of the definition, and multiply.

1. Since *m* and *n* are odd, there are integers *j* and *k* with *m* = 2*j* + 1 and *n* = 2*k* + 1.
2. Then *m* × *n* = (2*j* + 1)(2*k* + 1) = 4*jk* + 2*j* + 2*k* + 1 = 2(2*jk* + *j* + *k*) + 1.
3. The number 2*jk* + *j* + *k* is an integer. So *m* × *n* is of the form 2 × (integer) + 1, and by definition it is odd.

</div>

Two details in step 1 are important. The lemma says something about *all* odd numbers, so we may not choose *m* and *n*. We take arbitrary ones and use only that they are odd. And there are two letters, *j* and *k*, because the two numbers may be different.

### Proof of the contrapositive

Sometimes the assumption gives you nothing to calculate with. Then try the contrapositive. By Theorem 2.2, it says the same.

<div class="thm" id="thm-2-6" data-status="proved" data-uses="2.2 2.5">

**Lemma 2.6 (even squares).** If *n* is an integer and $`n^2`$ is even, then *n* is even.

</div>
<div class="proof">

*Idea.* From "$`n^2`$ is even" it is hard to get to *n*, because we would have to take a root. The other direction is a multiplication.

1. The contrapositive is: if *n* is not even, then $`n^2`$ is not even.
2. An integer that is not even is odd. So we have to show: if *n* is odd, then $`n^2`$ is odd.
3. This is Lemma 2.5 with *m* = *n*.
4. By Theorem 2.2, the original statement is true as well.

</div>

### Proof by contradiction

Assume that the claim is false. Show that then two things would be true that cannot both be true. So the assumption was wrong, and the claim holds. The proof of the halting theorem was of this kind. Here is another one: the diagonal of a square with side 1 has the length √2, and no fraction is equal to it.

<div class="thm" id="thm-2-7" data-status="proved" data-uses="2.6">

**Theorem 2.7 (√2 is irrational).** There are no integers *p* and *q*, with *q* not 0, for which $`(p/q)^2`$ is equal to 2.

</div>
<div class="proof">

*Idea.* If there were such a fraction, we could take a shortened one. But then we could divide by 2 once more.

1. Assume that there are such integers. As long as both are even, divide both by 2. The fraction *p*/*q* does not change, *q* does not become 0, and the process ends, because *q* gets closer to 0 each time. So we may assume that *p* and *q* are not both even.
2. From $`(p/q)^2 = 2`$ we get $`p^2 = 2q^2`$. So $`p^2`$ is even.
3. By Lemma 2.6, *p* is even. So *p* = 2*k* for an integer *k*.
4. Then $`4k^2 = 2q^2`$, and so $`q^2 = 2k^2`$. So $`q^2`$ is even.
5. By Lemma 2.6, *q* is even.
6. By steps 3 and 5, both are even. This contradicts step 1. So the assumption was wrong, and there are no such integers.

</div>

A real number that is not a fraction of integers is called **irrational**. No `double` can hold √2 exactly, because every finite `double` is a fraction.

A warning: a mistake can also produce a contradiction, and then it looks like success. So these proofs need the greatest care. If you never use the assumption, or use it only at the very end, write a direct proof.

### Proof by cases

Divide the situation into cases, and prove the claim in each. You must show that the cases cover everything. Example: *n*(*n* + 1) is even for every integer *n*. If *n* is even, *n* = 2*k*, then *n*(*n* + 1) = 2 × *k*(*n* + 1), an even number. If *n* is odd, then *n* + 1 is even, and the same argument works with the other factor. Every integer is even or odd, so there are no more cases.

### Construction and existence

A claim of the form "there is an *x* with *P*(*x*)" is proved best by showing such an *x*. The proof is then a recipe. The next statement is about strings.

<div class="thm" id="thm-2-8" data-status="proved" data-uses="">

**Lemma 2.8 (a border).** Every string over {0, 1} that begins with 0 and ends with 1 contains the two symbols 01 next to each other.

</div>
<div class="proof">

*Idea.* Go to the first 1, and look one place back.

1. The string ends with 1, so it contains a 1. Take the *first* one, counted from the left.
2. The string begins with 0. So the first 1 is not at the first place, and there is a symbol directly before it.
3. This symbol is not a 1, because we took the first 1. So it is a 0.
4. This 0 and the first 1 stand next to each other, and they are 01.

</div>

<figure>
<img src="../figures/fig02-5.svg" width="680" alt="The string 0001101. Reading from the left, the first 1 is at position 4. The symbol before it must be a 0. Together they are 01.">
<figcaption><b>Figure 2.5</b> The construction of Lemma 2.8 for the string 0001101.</figcaption>
</figure>

Both conditions are necessary: 10 has a 0 and a 1, but not in the right places, and it does not contain 01.

The trick of step 1, to take the *first* or the *smallest* thing of a kind, is worth remembering. It gives you one more fact for free: nothing before it is of this kind. It works because every non-empty set of whole numbers from 0 upward has a smallest element.

The next proof puts several moves together. It is more than two thousand years old, from Euclid's *Elements*.

<div class="thm" id="thm-2-9" data-status="proved" data-uses="">

**Theorem 2.9 (primes never end).** For every finite list of prime numbers, there is a prime number that is not in the list. So there are infinitely many primes.

</div>
<div class="proof">

*Idea.* Multiply the primes of the list and add 1. No prime of the list divides the result, but some prime does.

1. Let the list be $`p_1, \ldots, p_k`$. Let *N* be their product plus 1. (If the list is empty, let the product be 1.) Then *N* ≥ 2.
2. *N* has a divisor larger than 1, for example *N* itself. Let *d* be the *smallest* divisor of *N* that is larger than 1.
3. *d* is a prime number. Otherwise *d* had a divisor *e* with 1 < *e* < *d*. Then *e* would also divide *N*, and *d* would not be the smallest.
4. *d* is not in the list. If *d* were one of the $`p_i`$, then *N* − 1, the product, would be a multiple of *d*. Then *N* would have the remainder 1 when divided by *d*, but *d* divides *N* without a remainder. This is a contradiction.
5. So *d* is a prime that is not in the list.
6. If there were only finitely many primes, we could put all of them on a list. By step 5, one would be missing. So there are infinitely many.

</div>

<figure>
<img src="../figures/fig02-6.svg" width="680" alt="From a list of primes, multiply and add 1. 2 gives 3, a new prime. 2, 3 gives 7. 2, 3, 5, 7 gives 211, itself prime. 3, 5 gives 16, whose smallest prime factor is 2. 2, 3, 5, 7, 11, 13 gives 30031, whose smallest prime factor is 59.">
<figcaption><b>Figure 2.6</b> The construction for five lists. The product plus 1 need not be prime itself: 16 and 30031 are not. But its smallest factor is always a new prime.</figcaption>
</figure>

**Table 2.3** How to begin.

| the claim looks like | a good first line | what you must reach |
|---|---|---|
| for every *x*, ... | "Let *x* be any ..." | the rest, for this *x*, without special properties |
| *a* ⇒ *b* | "Suppose *a*." | *b* |
| *a* ⇒ *b*, and *a* gives you nothing | "Suppose not *b*." | not *a* |
| *a* ⇔ *b* | two proofs, one for each direction | *a* ⇒ *b*, and *b* ⇒ *a* |
| there is an *x* with ... | "Take *x* = ..." | the property for this *x* |
| something does not exist | "Suppose there is one." | a contradiction |
| *A* ⊆ *B* | "Let *x* be in *A*." | *x* is in *B* |
| a claim is false | "Here is a counterexample: ..." | that the example breaks the claim |

### Check yourself

1. Prove: the sum of two odd numbers is even.
2. Prove: if $`n^2`$ + 5 is odd, then *n* is even.
3. In the proof of Theorem 2.7, where do we use that *p* and *q* are not both even?

<details><summary>Answers</summary>

1. Let the numbers be 2*j* + 1 and 2*k* + 1 with integers *j* and *k*. The sum is 2*j* + 2*k* + 2 = 2(*j* + *k* + 1), which is even.
2. The contrapositive: if *n* is odd, then $`n^2`$ + 5 is even. By Lemma 2.5, $`n^2`$ is odd. 5 is odd. By question 1, the sum is even.
3. In step 6, for the contradiction. Without it, steps 2 to 5 would only show that both numbers are even, and that alone is not impossible.

</details>

## 2.6 How proofs go wrong

A false proof usually looks good. Its errors come from a small number of families, and it is worth knowing them by name.

**Table 2.4** Eight common errors.

| error | example | why it is wrong |
|---|---|---|
| examples as a proof | "$`2^{2^n}+1`$ is prime for *n* = 0, 1, 2, 3, 4 (3, 5, 17, 257, 65537), so it is always prime." Fermat believed this. | For *n* = 5 it is 4,294,967,297 = 641 × 6,700,417, as Euler found. |
| using the converse | "Correct programs pass the tests. Mine passes. So it is correct." | The implication goes in the other direction. |
| assuming the claim | "Suppose the claim holds. Then 1 = 1, which is true. So the claim holds." | From a false statement one can get true ones: −1 = 1, squared, gives 1 = 1. |
| exchanged quantifiers | "Every program that halts needs some number of steps. So there is a number of steps that is enough for all." | The number may depend on the program. |
| wrong negation | "Not all inputs work. So none works." | One failing input is enough (Theorem 2.3). |
| a missing case | "If *x* > 0 ..., and if *x* < 0 ... So for every *x* ..." | What about 0? |
| one letter for two things | "Let *m* = 2*k* and *n* = 2*k* be even numbers." | This says that *m* = *n*. |
| a forbidden operation | "Divide both sides by *a* − *b*." | Not allowed if *a* = *b*. |

How do you check a proof, also your own?

- Read it as an enemy. For each step ask: *from which earlier lines does it follow, and by which rule?* If you cannot name them, you have found a gap.
- Test the claim on small and extreme cases: 0, 1, the empty string, two equal things.
- Look for the assumptions. Was each one used? If not, either the theorem is stronger than you thought, or the proof is wrong.
- Watch the word "clearly". It often stands at the place where the author was not sure.

One thing is *not* an error: to suppose something, as long as the proof remembers that it is only a supposition. "Suppose *a*" is always allowed. The error comes later, when somebody uses *a* as if it had been proved.

Every proof of a false claim contains an error. But a proof of a *true* claim can contain one, too. In the lab, you will find an example of that.

### Check yourself

1. Find the error: "Let *x* = 1. Then $`x^2 = x`$. So $`x^2 - 1 = x - 1`$, that is, (*x* + 1)(*x* − 1) = *x* − 1. So *x* + 1 = 1 and *x* = 0."
2. Someone proves "for every *n*, *P*(*n*)" and begins: "Let *n* be a number, for example 6." What is wrong?

<details><summary>Answers</summary>

1. The last step divides by *x* − 1, which is 0.
2. "For example 6" may be there to help the reader. But if a later step uses a property of 6, such as that it is even, the proof covers only the numbers with this property.

</details>

## 2.7 Proofs that a machine can check

"From which earlier lines does it follow, and by which rule?" is a question so exact that a program can answer it. In this section we build that program.

We write formulas with `!` for not, `&` for and, `|` for or, and `>` for implies. With more than one of `&`, `|`, and `>`, parentheses are necessary: `a > (b > c)`, not `a > b > c`.

A **formal proof** is a list of formulas. For each line, it says where the line comes from. Either the line is **given**, or a **rule** makes it from one or two earlier lines.

**Table 2.5** The rules of our checker. The letters *p*, *q*, and *r* stand for any formulas.

| rule | from these lines | you may write | why this is safe |
|---|---|---|---|
| `and` | *p*, *q* | *p* & *q* | the meaning of *and* |
| `part` | *p* & *q* | *p*, or *q* | the meaning of *and* |
| `or` | *p* | *p* \| *q*, or *q* \| *p* | one true part is enough |
| `mp` | *p* > *q*, *p* | *q* | if *q* were false, *p* > *q* would be false |
| `mt` | *p* > *q*, !*q* | !*p* | if *p* were true, *p* > *q* would be false |
| `chain` | *p* > *q*, *q* > *r* | *p* > *r* | if *p* is true, then *q* is, and so *r* is |
| `ds` | *p* \| *q*, !*p* | *q* (and with !*q*, you get *p*) | one part is true, and it is not that one |
| `nn` | !!*p* | *p* (and the other way around) | two negations cancel |
| `dm` | !(*p* & *q*) | !*p* \| !*q* (and the other way around, and with & and \| exchanged) | Theorem 2.1 |

The names `mp` and `mt` are short for the old Latin names *modus ponens* and *modus tollens*. Write the numbers of the lines in the order of the table: for `mp`, first the line *p* > *q*, then the line *p*.

All rules have one property in common. In each world in which the lines *used by the rule* are true, the new line is true as well. We call such a rule **truth-preserving**.

Here is a puzzle. Three services run on a server. If *a* runs, then *b* runs. The services *b* and *c* never run together. Now *c* is running. Is *a* running? This is a formal proof that it is not, together with the output of the checker from the lab:

```text
  1  a > b                    given          ok
  2  !(b & c)                 given          ok
  3  c                        given          ok
  4  !b | !c                  dm 2           ok
  5  !!c                      nn 3           ok
  6  !b                       ds 4 5         ok
  7  !a                       mt 1 6         ok
accepted: line 7 follows from the 3 given lines

```

The checker does not understand servers. It does not even know what "true" means. For each line it compares the shape of some formulas. Why can we trust the last line?

<div class="thm" id="thm-2-10" data-status="proved" data-uses="2.1">

**Theorem 2.10 (the checker is sound).** Suppose a list of formulas in which each line is either given or made from *earlier* lines by a rule of Table 2.5. Then in every world in which all given lines are true, every line is true.

</div>
<div class="proof">

*Idea.* Look at the first false line. It cannot be given, and it cannot come from a rule.

1. Each rule of Table 2.5 is truth-preserving. The last column of the table gives the reason. For `dm`, it is Theorem 2.1. The formulas *p*, *q*, and *r* may be long, but only their truth values matter.
2. Take any world in which all given lines are true. Suppose that some line of the list is false in this world. Let line *n* be the *first* false line.
3. Line *n* is not a given line, because the given lines are true in this world.
4. So line *n* was made by a rule from one or two earlier lines. These come before the first false line, so they are true.
5. The rule is truth-preserving, by step 1. So line *n* is true. This contradicts step 2.
6. So no line is false in this world. Since the world was arbitrary among those in which the given lines are true, the statement holds.

</div>

<figure>
<img src="../figures/fig02-7.svg" width="680" alt="The proof of the lab as seven lines. Arrows show which earlier lines each line uses: 4 uses 2, 5 uses 3, 6 uses 4 and 5, 7 uses 1 and 6.">
<figcaption><b>Figure 2.7</b> The proof about the three services. Each arrow goes from an earlier line to a later one, so truth can only flow downward.</figcaption>
</figure>

A system of rules with the property of Theorem 2.10 is called **sound**: it proves nothing that does not follow. There is also the opposite question: can it prove *everything* that follows? A system that can is called **complete**. Ours is not. For example, `a | !a` is true in every world, but with no given lines our checker does not accept any line at all, because every rule needs an earlier line. Real systems have more rules, above all one to say "suppose *p*", to work with this supposition for some lines, and to give it back at the end.

### Checking and finding

Notice the difference between two tasks. To *check* a proof, the program goes through the list once. That is fast. To *find* a proof is another matter. For formulas with *n* letters, we could try all $`2^n`$ worlds to see whether something follows. For 7 lines and 3 letters, both are easy. For thousands of letters, checking stays easy, and trying all worlds becomes impossible.

This difference between checking and finding is one of the great themes of this book. It will come back under the name P and NP.

### Check yourself

1. Someone adds the rule "from *p* > *q* and *q*, write *p*". Give a world that shows that it is not truth-preserving. Which error of Table 2.4 is it?
2. Why must a rule use only *earlier* lines? Which step of the proof of Theorem 2.10 would fail otherwise?
3. Give a formal proof of `b & c` from the given lines `a`, `a > b`, and `!(a & !c)`.

<details><summary>Answers</summary>

1. *p* false, *q* true: both lines are true, and *p* is false. It is the error of using the converse.
2. Step 4. Otherwise two false lines could support each other: *p* because of *q*, and *q* because of *p*.
3. Line 4: `b` by `mp` 2 1. Line 5: `!a | !!c` by `dm` 3. Line 6: `!!a` by `nn` 1. Line 7: `!!c` by `ds` 5 6. Line 8: `c` by `nn` 7. Line 9: `b & c` by `and` 4 8.

</details>

## From idea to use

**Rules for arguments.** In the 4th century BC, Aristotle collected patterns of arguments that are valid whatever they speak about. For two thousand years, this was a subject for philosophers.

**Logic becomes calculation.** In 1854, George Boole published a book in which statements are handled like numbers in algebra, with laws for *and*, *or*, and *not* [1]. In 1879, Gottlob Frege added what was missing for mathematics: the quantifiers. In 1935, Gerhard Gentzen described systems of rules that stay close to the way in which people write proofs, with suppositions that are made and given back [2]. Many checkers of today follow this style.

**Logic becomes hardware.** Claude Shannon noticed as a student that circuits of switches follow Boole's laws. Two switches in series are an *and*, and two in parallel are an *or*. His paper of 1938 [3] showed how to simplify circuits by calculation. Digital circuits are still designed with these laws. De Morgan's laws are especially useful, because the simplest gates in common chips calculate "not (*a* and *b*)" and "not (*a* or *b*)".

**Proof checkers at work.** A program that checks formal proofs, and helps to write them, is called a **proof assistant**. Its core is a small checker, as in the lab, so that people have to trust only a small piece of code. Some results:

- *Mathematics.* The four color theorem has a proof with so many cases that no human can read all of them. Georges Gonthier and others checked it completely in the proof assistant Coq, which is called Rocq since 2025 [4]. The proof of the Kepler conjecture, about the densest way to pack balls, was formally checked by a team of 22 authors, published in 2017 [5].
- *Operating systems.* In 2009, the kernel seL4 had 8,700 lines of C and 600 lines of assembly code. Its developers reported a machine-checked proof that the C code does what its specification says [6]. The proof effort was large: they give about 20 person-years for the proof with its tools and methods, and 2.2 person-years for designing and writing the kernel.
- *Compilers.* CompCert is a C compiler with a formal proof that its translation keeps the meaning of the program [7]. In 2011, researchers tested eleven C compilers with random programs and found errors in all of them. In CompCert, they found errors only in parts that were not covered by the proof [8].
- *Cloud services.* Amazon's language Cedar describes who may do what in an application. Its developers report that they wrote a model of it in the proof assistant Lean, proved properties of the model, and test the production code against it [9].

**The limits.** Most software has no formal proof, because of the cost. And a proof covers what was written down, nothing more. If the specification forgets a case, the proof does not notice. The proof of 2009 for seL4, for example, took it for granted that the compiler, the 600 lines of assembly code, and the hardware are correct.

## Summary

- An implication *a* ⇒ *b* is false only if *a* is true and *b* is false. It is equivalent to its contrapositive, but not to its converse.
- A negation turns *and* into *or*, *for every* into *there is*, and the other way around.
- In "for every *x* there is a *y*", the *y* may depend on *x*. In "there is a *y* such that for every *x*", it may not.
- Sets follow the same laws as statements. To show that *A* = *B*, show that each element of *A* is in *B*, and that each element of *B* is in *A*.
- The first moves of a proof: calculate directly, prove the contrapositive, assume the opposite, split into cases, or construct an example. To take the first or smallest thing of a kind often helps.
- Most false proofs contain one of a few well-known errors.
- A formal proof can be checked by a small program, because each rule leads from truth to truth. Finding a proof is a different task.

This chapter leaves out the most important method for statements about all natural numbers and all strings: induction. It gets a chapter of its own. It also leaves out rules for quantifiers in the checker, and the question which true statements have a formal proof at all.

## Lab 2: A checker for proofs

**Goal.** Write a program that checks formal proofs, and find the wrong step in nine of ten proofs. **Time:** about 2 hours. **Files:** [lab-02.zip](https://leorium.com/toc/downloads/lab-02.zip). Unpack it, and open a terminal in its folder.

```bash
sh run.sh
```

The file `formula.c` is given. It reads a formula such as `a > (b | !c)` and builds a tree. You need not change it.

**Part 1. Predictions (10 minutes).** Fill in the first half of `predict.h`, on paper first.

**Part 2. Truth (25 minutes).** Write `value`, which finds out whether a formula is true in a world. Then write `follows`, which tries all worlds for the six letters *a* to *f*.

**Part 3. Rules (40 minutes).** Write the seven missing rules in `lab.c`. The test tries each rule on some examples. Then it takes all formulas with the letters *a* and *b* and at most two connectives. There are 198 of them. For every step that your rule accepts, it checks in all worlds that the step does not lead from true lines to a false one. If your rule leads from true to false, the test shows you the step. The rule must also refuse steps that are true but do not have its shape.

**Part 4. Ten proofs (30 minutes).** The file `proofs.txt` contains ten proofs in words. In nine of them, there is a step that does not follow. ("Suppose ..." is not such a step.) Write the number of the *first* wrong step into `predict.h`, and 0 for the correct proof. Do not stop at "the claim is false". Say to yourself *why* the step does not follow.

**Part 5. A proof of your own (15 minutes).** The file `puzzle.txt` has the puzzle about the three services. Write the proof without looking at Section 2.7, and check it with your own checker:

```bash
build/check puzzle.txt
```

**Questions to answer afterward.** (a) Which of the claims in `proofs.txt` with a wrong proof are nevertheless true? (b) Your `follows` can tell directly that `!a` follows in Part 5. Why would anyone write a proof? (c) Put `follows` into the checker as a rule: a line is accepted if it follows from all given lines. Is the new checker sound? Is it complete? What is its price?

<details><summary>Solution and answers (open after trying)</summary>

```c
int value(const Formula *f, unsigned w) {
    switch (f->op) {
    case '!': return !value(f->l, w);
    case '&': return value(f->l, w) && value(f->r, w);
    case '|': return value(f->l, w) || value(f->r, w);
    case '>': return !value(f->l, w) || value(f->r, w);
    default:  return w >> (f->op - 'a') & 1;
    }
}

int follows(const Formula *const *given, int n, const Formula *conclusion) {
    for (unsigned w = 0; w < 1u << 6; w++) {           /* all worlds for six letters */
        int all = 1;
        for (int i = 0; i < n; i++) all = all && value(given[i], w);
        if (all && !value(conclusion, w)) return 0;    /* a counterexample */
    }
    return 1;
}
```

```c
static int is_not(const Formula *f, const Formula *g) { return f->op == '!' && same(f->l, g); }     /* f is !g */

int rule_mp(const Formula *x, const Formula *y, const Formula *new) {
    return x->op == '>' && same(x->l, y) && same(x->r, new);
}

int rule_mt(const Formula *x, const Formula *y, const Formula *new) {
    return x->op == '>' && is_not(y, x->r) && is_not(new, x->l);
}

int rule_chain(const Formula *x, const Formula *y, const Formula *new) {
    return x->op == '>' && y->op == '>' && new->op == '>' && same(x->r, y->l) && same(new->l, x->l) && same(new->r, y->r);
}

int rule_or(const Formula *x, const Formula *, const Formula *new) {
    return new->op == '|' && (same(new->l, x) || same(new->r, x));
}

int rule_ds(const Formula *x, const Formula *y, const Formula *new) {
    return x->op == '|' && ((is_not(y, x->l) && same(new, x->r)) || (is_not(y, x->r) && same(new, x->l)));
}

int rule_nn(const Formula *x, const Formula *, const Formula *new) {
    return (x->op == '!' && is_not(x->l, new)) || (new->op == '!' && is_not(new->l, x));
}

/* f is !(p & q) or !(p | q), and g is !p | !q or !p & !q. */
static int de_morgan(const Formula *f, const Formula *g) {
    if (f->op != '!') return 0;
    const Formula *in = f->l;
    return ((in->op == '&' && g->op == '|') || (in->op == '|' && g->op == '&')) && is_not(g->l, in->l) && is_not(g->r, in->r);
}
int rule_dm(const Formula *x, const Formula *, const Formula *new) { return de_morgan(x, new) || de_morgan(new, x); }
```

The predictions are 16, 3, 5, 1, and 0. For the third one: (*a* > *b*) > *c* is false only if *a* > *b* is true and *c* is false, and these are 3 of the 8 worlds.

**Table 2.6** The ten proofs.

| proof | first wrong step | error |
|---|---|---|
| 1 | 5 | 4*m* × *m* is divisible by 4, but nothing was said about *n* = 2*m*. Counterexample: *n* = 2 |
| 2 | 5 | division by *a* − *b* = 0 |
| 3 | 3 | examples as a proof. The formula is from Euler. For *n* = 40 the value is 1681 = 41 × 41 |
| 4 | 3 | the converse. 91 = 7 × 13 |
| 5 | 2 | exchanged quantifiers |
| 6 | 2 | wrong negation |
| 7 | 3 | a missing case: 0 < *x* < 1. For *x* = 0.5, the square is 0.25 |
| 8 | 5 | the claim was supposed in step 1 and is used as if it were proved. A true end does not prove the beginning |
| 9 | 0 | correct |
| 10 | 2 | one letter for two things. Counterexample: 2 + 4 = 6 |

(a) Claim 8 is true. A correct proof reads the lines in the opposite order: begin with $`(a-b)^2 \ge 0`$, which is always true, add 2*ab* on both sides, and divide by *ab*, which is allowed because *ab* is positive. All the other claims with a wrong proof are false. (b) For three letters, there is no need. But `follows` tries $`2^n`$ worlds for *n* letters, and a proof can be checked in one pass. A proof also shows a person *why* something is true. (c) For formulas with the letters *a* to *f*, it is sound, by the definition of "follows", and complete for the same reason: everything that follows is accepted. With other letters, our `follows` would be wrong, because it never tries worlds in which *g* is true. The price is time: for *n* letters, one needs $`2^n`$ worlds.

</details>

## Quiz 2

Allow 75 minutes, on paper.

1. In which worlds is (*a* ⇒ *b*) and (*b* ⇒ *a*) true? What is the short sign for this formula?

2. Negate: "For every program there is an input on which it runs forever." Is the original true?

3. Chapter 1 showed: if a language is finite, then it is decidable. State the contrapositive and the converse. Is the converse true?

4. True or false for the *positive* integers? Give a reason. (a) For every *x* there is a *y* with *y* < *x*. (b) There is an *x* such that for every *y*, *x* ≤ *y*. (c) For every *x* and every *y* there is a *z* with *x* × *z* > *y*.

5. Prove for all sets *A*, *B*, and *C*: *A* ∖ (*B* ∪ *C*) = (*A* ∖ *B*) ∩ (*A* ∖ *C*).

6. The program `prime.c` of Chapter 1 tries only divisors *d* with *d* × *d* ≤ *n*. Prove what it needs: if *n* = *a* × *b* with positive integers *a* and *b*, then *a* × *a* ≤ *n* or *b* × *b* ≤ *n*.

7. Find the first wrong step, and give a counterexample to the claim. *Claim: if a program halts on every input, then there is a number N such that it halts on every input after at most N steps.* (1) Let *M* be a program that halts on every input. (2) So for every input *x* there is a number *N* such that *M* halts on *x* after at most *N* steps. (3) So there is a number *N* such that for every input *x*, *M* halts on *x* after at most *N* steps.

8. Prove that there are no positive integers *p* and *q* with $`2^p = 3^q`$. The *logarithm of 3 to the base 2* is the number *y* with $`2^y = 3`$, about 1.585. Conclude that it is not a fraction of integers.

9. Prove or give a counterexample, for arbitrary predicates *P* and *Q*: (a) If (for every *x*, *P*(*x*)) or (for every *x*, *Q*(*x*)), then for every *x*, *P*(*x*) or *Q*(*x*). (b) The converse of (a). (c) If there is an *x* with *P*(*x*) and there is an *x* with *Q*(*x*), then there is an *x* with *P*(*x*) and *Q*(*x*).

10. We add a rule `cases` to the checker. It uses three lines: from *p* | *q*, *p* > *r*, and *q* > *r*, you may write *r*. (a) Show that the rule is truth-preserving. (b) What must be changed in the proof of Theorem 2.10? (c) A friend proposes to add the rule "from *p*, write *q* > *p*". Is it truth-preserving? (d) And the rule "from *p* | *q*, write *p*"? What would happen to the checker?

11. Prove: for every positive integer *n*, there are *n* consecutive integers none of which is prime. Use a construction. *Hint:* 4! = 1 × 2 × 3 × 4 = 24, and look at 26, 27, 28.

12. Prove that there are irrational numbers *x* and *y* such that $`x^y`$ is an integer. *Hint:* let *x* = √3, and let *y* be the logarithm of 4 to the base 3, that is, the number with $`3^y = 4`$. You must show that both are irrational.

<details><summary>Answers</summary>

1. In the two worlds in which *a* and *b* have the same value. The sign is *a* ⇔ *b*.

2. "There is a program that halts on every input." This is true, for example for a program that does nothing. So the original statement is false.

3. Contrapositive: if a language is not decidable, then it is infinite. Converse: if a language is decidable, then it is finite. The converse is false. The language of all strings over {0, 1} is infinite, and the program that always says yes decides it.

4. (a) False: for *x* = 1 there is no smaller positive integer. (b) True: *x* = 1. (c) True: take *z* = *y* + 1. Then *x* × *z* ≥ *y* + 1 > *y*, because *x* ≥ 1.

5. Let *x* be any element. *x* is in the left side exactly if *x* ∈ *A* and not (*x* ∈ *B* or *x* ∈ *C*). By Theorem 2.1, this is equivalent to: *x* ∈ *A* and *x* ∉ *B* and *x* ∉ *C*. This is equivalent to (*x* ∈ *A* and *x* ∉ *B*) and (*x* ∈ *A* and *x* ∉ *C*), because it does no harm to say *x* ∈ *A* twice. And that says that *x* is in the right side. So the two sets have the same elements.

6. By contradiction. Suppose *a* × *a* > *n* and *b* × *b* > *n*. (This is the negation, by Theorem 2.1.) All numbers are positive, so we may multiply: (*a* × *a*) × (*b* × *b*) > *n* × *n*. But the left side is (*a* × *b*) × (*a* × *b*) = *n* × *n*. So *n* × *n* > *n* × *n*, a contradiction.

7. Step 3. It exchanges the quantifiers: in step 2, *N* may depend on *x*. Counterexample: a program that reads its input to the end and then halts. It halts on every input, but for each *N* there is an input with more than *N* symbols, and there it needs more than *N* steps. (We assume that it reads one symbol per step.)

8. Suppose there are such *p* and *q*. *p* ≥ 1, so $`2^p`$ is even. $`3^q`$ is a product of *q* threes, with *q* ≥ 1. We multiply them one after the other: 3 is odd, and by Lemma 2.5 each further product is odd. So $`3^q`$ is odd. A number cannot be both, a contradiction. Now suppose that the logarithm is a fraction *p*/*q*. It is positive, because $`2^0 = 1 \lt 3`$, so we may take *p* and *q* positive. Then $`2^{p/q} = 3`$, and so $`2^p = 3^q`$, which is impossible.

9. (a) True. Suppose the first part holds, say *P*(*x*) for every *x*. Then for every *x*, the statement "*P*(*x*) or *Q*(*x*)" is true. The other case is the same with *Q*. (b) False. For the integers, let *P*(*x*) be "*x* is even" and *Q*(*x*) "*x* is odd". Every integer is even or odd, but not every integer is even, and not every integer is odd. (c) False, with the same example. There is an even number, and there is an odd number, but no number is both.

10. (a) Take a world in which the three lines are true. Then *p* or *q* is true. If *p* is true, then *r* is true because of *p* > *r*. If *q* is true, then *r* is true because of *q* > *r*. In both cases *r* is true. (b) Step 1 needs the argument of part (a) for the new rule. In step 4, the rule may use one, two, or three earlier lines. Nothing else changes. (c) Yes. If *p* is true, then *q* > *p* is true whatever *q* is. (d) No. In the world with *p* false and *q* true, *p* | *q* is true, but *p* is false. The checker would no longer be sound. It would accept a proof of a false statement: from *b*, write *a* | *b* by `or`, and then *a* by the new rule. So everything could be proved from anything.

11. Let *m* = (*n* + 1)!, the product of all integers from 1 to *n* + 1. Look at the *n* numbers *m* + 2, *m* + 3, ..., *m* + (*n* + 1). Let *m* + *k* be one of them, with 2 ≤ *k* ≤ *n* + 1. Then *k* is one of the factors of *m*, so *k* divides *m*, and *k* divides *m* + *k*. Also 1 < *k* < *m* + *k*. So *m* + *k* has a divisor that is neither 1 nor the number itself, and it is not prime. For *n* = 3, this gives 26, 27, and 28.

12. $`x^y = (3^{1/2})^y = (3^y)^{1/2} = 4^{1/2} = 2`$, an integer. *y is irrational:* suppose *y* = *p*/*q* with integers. *y* is positive, because $`3^0 = 1 \lt 4`$, so we may take *p* and *q* positive. Then $`3^p = 4^q`$. The left side is odd, as in question 8, and the right side is even, a contradiction. *x is irrational:* suppose $`(p/q)^2 = 3`$ with integers, not both divisible by 3 (divide by 3 as long as both are). Then $`p^2 = 3q^2`$. If *p* were not divisible by 3, then $`p^2`$ would have the remainder 1 when divided by 3 (proof 9 of the lab), but it is divisible by 3. So *p* = 3*k*. Then $`9k^2 = 3q^2`$, so $`q^2 = 3k^2`$, and in the same way *q* is divisible by 3. This is a contradiction.

If you missed question 1, reread Section 2.1. For 2, 4, 7, and 9, reread 2.3; for 3, 2.2; for 5, 2.4; for 6, 8, 11, and 12, 2.5; and for 10, 2.7.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| statement | 命題 | quantifier | 量詞 |
| implication | 蘊涵 | set, element, subset | 集合、元素、子集 |
| if and only if | 若且唯若 | union, intersection, complement | 聯集、交集、補集 |
| world (truth assignment) | 真值指派 | direct proof | 直接證明 |
| tautology | 恆真式 | proof by contradiction | 反證法 |
| satisfiable | 可滿足 | counterexample | 反例 |
| contrapositive | 對偶命題（逆否命題） | irrational | 無理數 |
| converse | 逆命題 | sound, complete | 健全、完備 |
| predicate | 述詞 | proof assistant | 證明輔助工具 |

## References

1. George Boole, *An Investigation of the Laws of Thought*, 1854. [doi:10.5962/bhl.title.29413](https://doi.org/10.5962/bhl.title.29413).
2. Gerhard Gentzen, "Untersuchungen über das logische Schließen. I", *Mathematische Zeitschrift* 39, 1935, pp. 176–210. [doi:10.1007/BF01201353](https://doi.org/10.1007/BF01201353). In German.
3. Claude E. Shannon, "A Symbolic Analysis of Relay and Switching Circuits", *Transactions of the American Institute of Electrical Engineers* 57(12), 1938, pp. 713–723. [doi:10.1109/T-AIEE.1938.5057767](https://doi.org/10.1109/T-AIEE.1938.5057767).
4. Georges Gonthier, "The Four Colour Theorem: Engineering of a Formal Proof", in *Computer Mathematics*, Lecture Notes in Computer Science 5081, 2008. [doi:10.1007/978-3-540-87827-8_28](https://doi.org/10.1007/978-3-540-87827-8_28).
5. Thomas Hales and others, "A Formal Proof of the Kepler Conjecture", *Forum of Mathematics, Pi* 5, 2017. [doi:10.1017/fmp.2017.1](https://doi.org/10.1017/fmp.2017.1).
6. Gerwin Klein and others, "seL4: Formal Verification of an OS Kernel", *SOSP 2009*, pp. 207–220. [doi:10.1145/1629575.1629596](https://doi.org/10.1145/1629575.1629596). A report by the developers.
7. Xavier Leroy, "Formal Verification of a Realistic Compiler", *Communications of the ACM* 52(7), 2009, pp. 107–115. [doi:10.1145/1538788.1538814](https://doi.org/10.1145/1538788.1538814).
8. Xuejun Yang, Yang Chen, Eric Eide, and John Regehr, "Finding and Understanding Bugs in C Compilers", *PLDI 2011*, pp. 283–294. [doi:10.1145/1993498.1993532](https://doi.org/10.1145/1993498.1993532).
9. Kesha Hietala and Emina Torlak, ["Lean Into Verified Software Development"](https://aws.amazon.com/blogs/opensource/lean-into-verified-software-development/), AWS Open Source Blog, April 8, 2024. A company's own report.
