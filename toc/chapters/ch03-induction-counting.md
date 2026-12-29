# Chapter 3. Induction, graphs, counting, and infinity

Here is a claim about numbers. "For every *n* ≥ 1, the number 61 × *n* × *n* + 1 is not the square of an integer." You can test it. For *n* = 1 you get 62, for *n* = 2 you get 245, for *n* = 3 you get 550. None of them is a square. A program finds no counterexample among the first million values, and none among the first hundred million.

The claim is false. In the lab you will find the first counterexample, a number with nine digits.

A statement about infinitely many cases needs a proof that covers all of them at once. This chapter gives you the main tool for that, *induction*, and four more tools that the rest of the book uses all the time: graphs, counting, a language for growth, and a way to compare infinite sets. The last one gives a surprise. There are more languages than programs, so nearly all languages are undecidable.

By the end of the chapter you should be able to:

- prove a statement for all integers, all strings, or all trees by induction, and find the hole in a false induction;
- find an invariant of a loop, and use it to prove that a program is correct for inputs of any length;
- use the basic words for graphs, and prove that a shortest route repeats no vertex;
- count strings, sets, and orders, and use the pigeonhole principle;
- compare the growth of functions with *O*, Ω, and Θ;
- show that a set is countable, and prove by a diagonal that another one is not.

You need Chapter 2.

## 3.1 Induction

Imagine a long row of dominoes. You know two things: the first one falls, and whenever one falls, it pushes over the next. Then all of them fall. You need not watch each one.

<div class="thm" id="thm-3-1" data-status="proved" data-uses="">

**Theorem 3.1 (induction).** Let *a* be an integer, and let *P* be a predicate on the integers from *a* upward. Suppose that

- **(base)** *P*(*a*) is true, and
- **(step)** for every integer *n* ≥ *a*: if *P*(*n*) is true, then *P*(*n* + 1) is true.

Then *P*(*n*) is true for every integer *n* ≥ *a*.

</div>
<div class="proof">

*Idea.* Look at the smallest counterexample. The number before it is not a counterexample.

1. Suppose that *P*(*n*) is false for some integers *n* ≥ *a*. Let *m* be the smallest of them. (Every non-empty set of integers from *a* upward has a smallest element. We take this fact about the integers as known.)
2. *m* is not *a*, because *P*(*a*) is true by the base. So *m* ≥ *a* + 1, and *m* − 1 ≥ *a*.
3. *m* − 1 is smaller than the smallest counterexample. So *P*(*m* − 1) is true.
4. By the step with *n* = *m* − 1, *P*(*m*) is true. This contradicts step 1.
5. So there is no counterexample.

</div>

A proof by induction has always the same form. You prove the base. Then you prove the step: you take *any* *n* ≥ *a*, you suppose *P*(*n*), and you derive *P*(*n* + 1). The supposition *P*(*n*) is called the **induction hypothesis**.

Is this not circular? We suppose *P*(*n*), and we want to prove *P*(*n*) for all *n*! No. In the step, we prove only an implication, "*if* *P*(*n*), *then* *P*(*n* + 1)", and an implication says nothing about whether its first part is true.

Here is a first example.

<div class="thm" id="thm-3-2" data-status="proved" data-uses="3.1">

**Lemma 3.2 (sum of the first numbers).** For every integer *n* ≥ 1, 1 + 2 + ... + *n* = *n*(*n* + 1)/2.

</div>
<div class="proof">

*Idea.* The sum for *n* + 1 is the sum for *n*, plus one more term.

1. *Base, n = 1.* The left side is 1. The right side is 1 × 2/2 = 1.
2. *Step.* Let *n* ≥ 1, and suppose 1 + 2 + ... + *n* = *n*(*n* + 1)/2.
3. Then 1 + 2 + ... + *n* + (*n* + 1) = *n*(*n* + 1)/2 + (*n* + 1), by the hypothesis.
4. The right side is (*n* + 1)(*n*/2 + 1) = (*n* + 1)(*n* + 2)/2. This is the claimed formula for *n* + 1.
5. By Theorem 3.1, the formula holds for every *n* ≥ 1.

</div>

<figure>
<img src="../figures/fig03-1.svg" width="680" alt="A rectangle of 5 rows and 6 columns, 30 squares. The colored staircase has 1, 2, 3, 4, 5 squares, 15 in all. The other half is the same staircase turned around.">
<figcaption><b>Figure 3.1</b> The same fact as a picture, for <i>n</i> = 5. Two staircases with 15 squares each make a rectangle with 5 × 6 = 30 squares.</figcaption>
</figure>

This sum appears whenever a loop runs inside a loop: 1 step for the first round, 2 for the second, and so on. For *n* = 1000, that is 500,500 steps.

### A stronger hypothesis

Sometimes the case just before is not the one you need. Then you may suppose *all* earlier cases.

<div class="thm" id="thm-3-3" data-status="proved" data-uses="">

**Theorem 3.3 (strong induction).** Let *a* be an integer, and let *P* be a predicate on the integers from *a* upward. Suppose that for every integer *n* ≥ *a*: if *P*(*k*) is true for every integer *k* with *a* ≤ *k* < *n*, then *P*(*n*) is true. Then *P*(*n*) is true for every integer *n* ≥ *a*.

</div>
<div class="proof">

*Idea.* The smallest counterexample again.

1. Suppose there is a counterexample, and let *m* be the smallest one.
2. Then *P*(*k*) is true for every *k* with *a* ≤ *k* < *m*.
3. By the assumption with *n* = *m*, *P*(*m*) is true. This is a contradiction.

</div>

Where is the base? It is hidden. For *n* = *a*, there are no earlier cases, so you must prove *P*(*a*) from nothing. In practice you treat the smallest cases separately.

<div class="thm" id="thm-3-4" data-status="proved" data-uses="3.3">

**Lemma 3.4 (products of primes).** Every integer *n* ≥ 2 is a prime number or a product of prime numbers.

</div>
<div class="proof">

*Idea.* If *n* is not prime, it splits into two smaller numbers, and for those we know the claim.

1. We use strong induction with *a* = 2. Let *n* ≥ 2, and suppose that the claim holds for every integer from 2 to *n* − 1.
2. If *n* is prime, there is nothing to do.
3. If *n* is not prime, it has a divisor *b* with 1 < *b* < *n*. Then *n* = *b* × *c*, and *c* = *n*/*b* also lies between 1 and *n*.
4. Both *b* and *c* are integers from 2 to *n* − 1. By the hypothesis, each is a prime or a product of primes.
5. So *n* = *b* × *c* is a product of primes.

</div>

For 60, the proof splits 60 = 6 × 10, then 6 = 2 × 3 and 10 = 2 × 5. With ordinary induction we would only know something about 59, and that does not help at all with 60.

If this looks like recursion to you, you are right. A proof by induction is a recursive function that produces proofs. The base is the case where the function returns directly, and the hypothesis is the recursive call. And a recursive call is only allowed on something *smaller*.

### A false induction

This "proof" is a variant of an old joke. *Claim: in every group of n ≥ 1 people, all have the same birthday.*

1. *Base.* In a group of one person, all have the same birthday.
2. *Step.* Suppose the claim holds for groups of *n* people. Take a group of *n* + 1 people, and put them in a row.
3. The first *n* people form a group of *n*. By the hypothesis, they all have the same birthday.
4. The last *n* people form a group of *n*. By the hypothesis, they all have the same birthday, too.
5. The people in the middle belong to both groups. So all *n* + 1 have the same birthday.

Take a minute, and find the wrong step.

<figure>
<img src="../figures/fig03-2.svg" width="680" alt="On the left five people. The first four and the last four share three people in the middle. On the right two people. The first one and the last one are different groups that share nobody.">
<figcaption><b>Figure 3.2</b> The two groups in the step from 4 to 5 people and in the step from 1 to 2. With two people, nobody is in the middle.</figcaption>
</figure>

Step 5 needs somebody who belongs to both groups. For *n* + 1 = 2 there is nobody. So the step fails for *n* = 1, and only for *n* = 1. From 2 to 3, from 3 to 4, and so on, it is correct! But one missing domino is enough, and everything behind it stands.

So check the step with the smallest *n* first. This is where many false inductions break. Question 12 of the quiz shows another way.

### Check yourself

1. Prove by induction: $`2^0 + 2^1 + \ldots + 2^n = 2^{n+1} - 1`$ for every *n* ≥ 0.
2. For which positive integers is $`2^n \gt n^2`$? You have a proof of the step for every *n* ≥ 3. Where can the induction begin?
3. In the proof of Lemma 3.4, why must *c* be smaller than *n*?

<details><summary>Answers</summary>

1. Base, *n* = 0: 1 = 2 − 1. Step: suppose it holds for *n*. Then the sum up to $`2^{n+1}`$ is $`2^{n+1} - 1 + 2^{n+1} = 2 \times 2^{n+1} - 1 = 2^{n+2} - 1`$.
2. For *n* = 1 it is true (2 > 1). For 2, 3, 4 it is false (4 and 4, 8 and 9, 16 and 16). For 5 it is true (32 > 25). So the base must be *a* = 5, and then it holds for all *n* ≥ 5.
3. The hypothesis speaks only about numbers smaller than *n*. If *c* = *n* were possible, we would use the claim to prove itself.

</details>

## 3.2 Invariants, strings, and trees

Induction is not only for numbers. It works for everything that is built step by step, and that includes the work of a program.

### A loop that is correct forever

Here is a function that reads a binary number of any length and returns its remainder when divided by 3. The number may have a thousand digits, much more than fit into an `int` or a `long`. Apart from its place in the input, the function still needs only one small variable.

```c
int mod3(const char *s) {
    int r = 0;
    for (size_t i = 0; s[i]; i++)
        r = (2 * r + (s[i] - '0')) % 3;
    return r;
}
```

```text
110101 (53):       remainder 2
1000 ones:         remainder 0
999 ones:          remainder 1

```

Why is that right? We cannot test all strings. We need a statement that is true before the first round of the loop and after each round. Such a statement is called an **invariant**.

First we say what the value of a binary string is. The empty string has the value 0. If you add a digit *b* at the right end of a string *w*, the value of *wb* is 2 × value(*w*) + *b*. For example, 110 has the value 6, and 1101 has the value 2 × 6 + 1 = 13.

<div class="thm" id="thm-3-5" data-status="proved" data-uses="3.1">

**Lemma 3.5 (the loop of `mod3`).** Let the input be a string over {0, 1}. After the loop has read the first *k* digits of the string, *r* is the remainder of their value when divided by 3. This holds for every *k* from 0 to the length of the string.

</div>
<div class="proof">

*Idea.* Induction on the number of digits read. One round of the loop does to the remainder what one digit does to the value.

1. *Base, k = 0.* No digit was read. The value of the empty string is 0, and *r* is 0.
2. *Step.* Let *w* be the first *k* digits, and suppose *r* is the remainder of value(*w*). So value(*w*) = 3*q* + *r* for an integer *q*.
3. Let *b* be the next digit. Then value(*wb*) = 2(3*q* + *r*) + *b* = 3 × 2*q* + (2*r* + *b*).
4. So value(*wb*) and 2*r* + *b* differ by a multiple of 3. So they have the same remainder when divided by 3.
5. The loop stores exactly this remainder of 2*r* + *b* in *r*. So the statement holds for *k* + 1 digits.

</div>

<figure>
<img src="../figures/fig03-3.svg" width="680" alt="Reading 110101 digit by digit. The value is 0, 1, 3, 6, 13, 26, 53. The variable r is 0, 1, 0, 0, 1, 2, 2, always the remainder of the value.">
<figcaption><b>Figure 3.3</b> The run on 110101, which is 53. The values in the second row grow without limit. The program knows only the last row, and that is enough.</figcaption>
</figure>

With *k* equal to the length, the lemma says that the function returns the right answer. So we have proved that a program is correct for infinitely many inputs. A good invariant has three properties: it is true before the loop starts, each round keeps it true, and at the end it says what you want.

Look at the figure once more. The variable *r* can only be 0, 1, or 2. Apart from its place in the input, this program needs three states of memory, for inputs of any length. The next part of the book is about programs of this kind.

### Induction on strings

The same works without a program. Every string is either empty, or it is *wb* for a shorter string *w* and one symbol *b*. So a statement about all strings can be proved by induction on the length.

In a string over {0, 1}, let us count the places where the symbol changes: *up* is the number of places with 0 directly before 1, and *down* is the number of places with 1 directly before 0. In 0110100, *up* is 2 and *down* is 2.

<div class="thm" id="thm-3-6" data-status="proved" data-uses="3.1">

**Lemma 3.6 (ups and downs).** For every non-empty string over {0, 1}, *up* − *down* is equal to the last digit minus the first digit.

</div>
<div class="proof">

*Idea.* A new digit at the end changes both sides by the same amount.

1. We use induction on the length *n* ≥ 1. *Base, n = 1.* There are no changes, so *up* − *down* = 0. The first and the last digit are the same, so the difference is 0.
2. *Step.* Let the string be *wb*, where *w* has the length *n* ≥ 1. Let *f* be the first and *e* the last digit of *w*. Suppose that for *w*, *up* − *down* = *e* − *f*.
3. The string *wb* has the same first digit *f*, and the last digit *b*. We must show that *up* − *down* is *b* − *f*. That means it must grow by *b* − *e*.
4. If *b* = *e*, there is no new change, and *b* − *e* = 0.
5. If *e* = 0 and *b* = 1, there is one more *up*, and *b* − *e* = 1.
6. If *e* = 1 and *b* = 0, there is one more *down*, and *b* − *e* = −1.
7. These are all cases. So the claim holds for *wb*.

</div>

So the two numbers never differ by more than 1, however long the string is. Lemma 2.8 is a special case: if a string begins with 0 and ends with 1, *up* − *down* = 1, so there is at least one 01.

### Trees

A **binary tree** is either a single **leaf**, or an **inner node** with one or two binary trees below it, its **subtrees**. The **height** of a tree is the number of steps on the longest way from the top (the **root**) down to a leaf. A single leaf has the height 0.

<div class="thm" id="thm-3-7" data-status="proved" data-uses="3.3">

**Lemma 3.7 (leaves of a binary tree).** A binary tree of height *h* has at most $`2^h`$ leaves.

</div>
<div class="proof">

*Idea.* Cut off the root. What remains is at most two trees that are less high.

1. We use strong induction on *h*. Suppose the claim holds for all heights smaller than *h*.
2. If *h* = 0, the tree is a single leaf, and $`2^0 = 1`$.
3. If *h* ≥ 1, the tree is an inner node with one or two subtrees. Each of them has a height of at most *h* − 1.
4. By the hypothesis, each subtree has at most $`2^{h-1}`$ leaves.
5. The leaves of the tree are the leaves of its subtrees. So there are at most $`2 \times 2^{h-1} = 2^h`$.

</div>

<figure>
<img src="../figures/fig03-4.svg" width="680" alt="Two binary trees of height 3. The full one has 8 leaves. The other one has 4 leaves at different depths.">
<figcaption><b>Figure 3.4</b> Two trees of height 3. The left one has all 8 possible leaves, the right one only 4.</figcaption>
</figure>

This little lemma is used in many places. Think of a program that asks yes-or-no questions, and gives its answer at the end. Its possible runs form a binary tree. If it must be able to give 1000 different answers, the tree needs at least 1000 leaves. Since $`2^9`$ = 512 is not enough, some run asks at least 10 questions.

### Check yourself

1. A colleague gives the invariant "*r* is 0, 1, or 2" for the loop of `mod3`. Is it an invariant? Is it a useful one?
2. How do you change `mod3` to calculate the remainder when divided by 7? Which steps of the proof change?
3. A tree in which each inner node has at most three subtrees has the height *h*. How many leaves can it have?

<details><summary>Answers</summary>

1. It is an invariant: it holds after each round. But at the end it does not say what we want.
2. Replace 3 by 7 in the program and in the proof. Nothing else changes.
3. At most $`3^h`$, with the same proof.

</details>

## 3.3 Graphs

A **graph** consists of finitely many **vertices** (points) and **edges** between them. In an **undirected** graph, an edge connects two different vertices, and there is at most one edge for each pair. In a **directed** graph, an edge goes *from* a vertex *to* a vertex, and it may go back to the same one.

Graphs are everywhere in this book, because they show what can happen next. Take the states of a program with finite memory as vertices, and draw an edge from each state to the one that follows. Then a run of the program is a way through a graph.

In C, a graph with *n* vertices can be stored as a table of *n* × *n* bits: `edge[u][v]` is 1 if there is an edge from *u* to *v*. This table is called the **adjacency matrix**. So a graph is a string of bits, and a question about graphs is a language as in Chapter 1.

For undirected graphs, the **neighbors** of a vertex are the vertices connected to it by an edge. The number of neighbors is its **degree**.

<div class="thm" id="thm-3-8" data-status="proved" data-uses="">

**Lemma 3.8 (degrees and edges).** In every undirected graph, the sum of all degrees is twice the number of edges. So the number of vertices with an odd degree is even.

</div>
<div class="proof">

*Idea.* Each edge is counted twice, once at each end.

1. The degree of *v* is the number of edges with an end at *v*. So the sum of all degrees counts the ends of edges.
2. Each edge has two ends, at two different vertices. So the sum is twice the number of edges. In particular, it is even.
3. The vertices with an even degree contribute an even number to this sum. So the vertices with an odd degree must contribute an even number, too.
4. A sum of odd numbers is even only if there is an even number of them. So the number of these vertices is even.

</div>

It is impossible, for example, that seven people at a party each shake hands with exactly three others.

### Walks and paths

A **walk** from *u* to *v* is a list of vertices that begins with *u* and ends with *v*, such that there is an edge from each one to the next. Its **length** is the number of edges it uses. A list with one vertex is a walk of length 0. A **path** is a walk that repeats no vertex. A **cycle** is a walk of length at least 1 whose first and last vertex are the same, and whose vertices are otherwise all different. In an undirected graph, the length must also be at least 3.

<div class="thm" id="thm-3-9" data-status="proved" data-uses="">

**Lemma 3.9 (short routes).** Let a graph, directed or not, have *n* vertices. If there is a walk from *u* to *v*, then there is a path from *u* to *v*, and its length is at most *n* − 1.

</div>
<div class="proof">

*Idea.* A shortest walk makes no detour.

1. Among all walks from *u* to *v*, take one with the smallest length. Let it be $`x_0, x_1, \ldots, x_k`$, with $`x_0 = u`$ and $`x_k = v`$.
2. Suppose that a vertex appears twice, $`x_i = x_j`$ with *i* < *j*. Cut out the part between them: $`x_0, \ldots, x_i, x_{j+1}, \ldots, x_k`$.
3. This is still a walk. If *j* < *k*, the edge from $`x_j`$ to $`x_{j+1}`$ is an edge from $`x_i`$ to $`x_{j+1}`$. If *j* = *k*, the list ends with $`x_i = v`$. It is shorter by *j* − *i* ≥ 1 edges, a contradiction to step 1.
4. So no vertex repeats, and the walk is a path.
5. The *k* + 1 vertices on it are all different. So *k* + 1 ≤ *n*, and *k* ≤ *n* − 1.

</div>

<figure>
<img src="../figures/fig03-5.svg" width="680" alt="A directed graph with the vertices 0 to 6. The walk 0 1 2 3 1 4 6 goes around the triangle 1 2 3. Without it, the path is 0 1 4 6.">
<figcaption><b>Figure 3.5</b> A directed graph with 7 vertices. The walk 0 1 2 3 1 4 6 uses 6 edges and visits vertex 1 twice. Without the detour (dashed), it is the path 0 1 4 6 with 3 edges.</figcaption>
</figure>

You have seen a relative of this lemma. A program with finite memory that does not halt must come back to an earlier state (Theorem 1.4). There, a repeated state meant "forever", because each state had only one successor. Here, a vertex may have many successors, and a repetition can be avoided.

An undirected graph is **connected** if there is a path between any two vertices. A connected graph without cycles is also called a **tree**. If you choose one vertex as the root and let it hang down from there, you get trees like those above, but with any number of subtrees at each node.

### Check yourself

1. How many edges does an undirected graph with 6 vertices have if there is an edge between any two?
2. A directed graph has 1000 vertices. You want to know whether there is a walk from *u* to *v*. How many edges must a program follow at most in one attempt?
3. In a directed graph with *n* vertices, each vertex has exactly one edge going out. You start somewhere and follow the edges. What must happen?

<details><summary>Answers</summary>

1. The sum of the degrees is 6 × 5 = 30, so there are 15 edges.
2. At most 999. If there is a walk, there is a path with at most 999 edges.
3. After at most *n* steps you are at a vertex where you have been before. From then on you go around the same cycle forever.

</details>

## 3.4 Counting

How many strings, graphs, or functions of a certain kind are there? If the number is small, a program can try all of them. If it is large, that is often the reason why a problem is hard. And sometimes the number alone proves something.

The basic rule: if you make a choice with *a* possibilities and then a choice with *b* possibilities, and the number *b* does not depend on the first choice, there are *a* × *b* ways to choose. Different ways may give the same result, as in the fourth line of the table.

**Table 3.1** What the rule gives.

| things | number | example |
|---|---|---|
| strings of length *n* over *k* symbols | $`k^n`$ | 256 strings of 8 bits |
| subsets of a set with *n* elements | $`2^n`$: each element is in or out | 1024 for *n* = 10 |
| orders of *n* different things | *n*! = *n* × (*n* − 1) × ... × 1 | 3,628,800 for *n* = 10 |
| subsets with exactly *k* elements | *n*! / (*k*! (*n* − *k*)!) | 45 for *n* = 10, *k* = 2 |
| undirected graphs with vertices 1 to *n* | $`2^{n(n-1)/2}`$: each possible edge is there or not | 32,768 for *n* = 6 |
| functions from *n* bits to one bit | $`2^{2^n}`$: one bit for each of the $`2^n`$ inputs | 256 for *n* = 3 |

For the fourth line: choose the *k* elements one after the other. There are *n* × (*n* − 1) × ... × (*n* − *k* + 1) = *n*!/(*n* − *k*)! ways. But each subset appears *k*! times, once for each order. So we divide by *k*!. This number is written $`\binom{n}{k}`$ and read "*n* choose *k*".

The last line grows faster than anything else in the table. There are more than $`10^{19}`$ functions from 6 bits to one bit. So most tables with 64 entries have never been looked at by anybody.

### The pigeonhole principle

If you put 13 letters into 12 boxes, some box gets at least two. This is all, and it is one of the most useful facts in this book.

<div class="thm" id="thm-3-10" data-status="proved" data-uses="">

**Theorem 3.10 (pigeonhole principle).** If *n* things are put into *k* ≥ 1 boxes, then some box contains at least *n*/*k* things. In particular, if *n* > *k*, some box contains at least two.

</div>
<div class="proof">

*Idea.* If all boxes had fewer, there would not be enough things.

1. Suppose each of the *k* boxes contains fewer than *n*/*k* things.
2. Then all boxes together contain fewer than *k* × *n*/*k* = *n* things. But there are *n*, a contradiction.
3. So some box contains at least *n*/*k* things. If *n* > *k*, this number is larger than 1. A number of things is an integer, so it is at least 2.

</div>

The principle tells you that two things share a box. It does not tell you which ones. A first use:

<div class="thm" id="thm-3-11" data-status="proved" data-uses="3.10">

**Lemma 3.11 (equal degrees).** In every undirected graph with *n* ≥ 2 vertices, two different vertices have the same degree.

</div>
<div class="proof">

*Idea.* There are *n* possible degrees, one too many for the pigeonhole principle. But two of them exclude each other.

1. The degree of a vertex is one of the *n* numbers 0, 1, ..., *n* − 1.
2. A vertex with degree 0 has no neighbor. A vertex with degree *n* − 1 has all others as neighbors. Since *n* ≥ 2, the numbers 0 and *n* − 1 are different, and there cannot be a vertex of each kind in the same graph.
3. So at most *n* − 1 different degrees appear in the graph.
4. The *n* vertices are the things, and the degrees that appear are the boxes. By Theorem 3.10, two vertices have the same degree.

</div>

The second use is about files. A **lossless** compression turns each string of bits into a string of bits, in such a way that the original can be recovered. So two different strings never become the same.

<div class="thm" id="thm-3-12" data-status="proved" data-uses="3.10">

**Theorem 3.12 (no compression for all).** Let *n* ≥ 0. There is no lossless compression, from strings of bits to strings of bits, that makes every string of *n* bits shorter.

</div>
<div class="proof">

*Idea.* There are not enough shorter strings.

1. There are $`2^n`$ strings of *n* bits.
2. The strings with fewer than *n* bits number $`2^0 + 2^1 + \ldots + 2^{n-1} = 2^n - 1`$ (question 1 of Section 3.1; for *n* = 0 there are none, and $`2^0 - 1 = 0`$).
3. Suppose that each string of *n* bits becomes a shorter one. If *n* = 0, this is impossible, because there is no shorter string. If *n* ≥ 1, the $`2^n`$ strings are the things, and the $`2^n - 1`$ shorter strings are the boxes.
4. By Theorem 3.10, two different strings become the same. So the original cannot be recovered from it. This is a contradiction.

</div>

<figure>
<img src="../figures/fig03-6.svg" width="680" alt="Above, the eight strings of three bits. Below, the seven shorter strings: the empty string, 0, 1, 00, 01, 10, 11. Seven arrows go to seven different boxes. The eighth arrow must go to a box that is taken.">
<figcaption><b>Figure 3.6</b> Eight strings with 3 bits, and only seven shorter ones. (The first box is the empty string.) However you draw the arrows, two of them meet.</figcaption>
</figure>

So why do compression programs work? Because the files that people use are not arbitrary strings. A program such as `gzip` makes the common ones shorter, and pays for it with strings that nobody has.

### Check yourself

1. How many strings of length 5 over {0, 1} contain exactly two 1s?
2. A program has 10 variables of type `bool` and one variable that holds a number from 0 to 99. How many states are possible?
3. A web service stores 32-bit check values of 5 billion different files. Must two files have the same check value?

<details><summary>Answers</summary>

1. Choose the two places of the 1s: 5!/(2! 3!) = 10.
2. $`2^{10}`$ × 100 = 102,400.
3. Yes. There are only $`2^{32}`$, about 4.29 billion, different values.

</details>

## 3.5 Growth

How long does a program take? The exact number of nanoseconds depends on the computer, on the compiler, and on many details. For the questions in this book we need something coarser and more stable: how does the number of steps grow if the input grows?

```text
       n             n       n log n           n^2           n^3           2^n
      10         10 ns       33.2 ns        100 ns          1 us       1.02 us
      30         30 ns        147 ns        900 ns         27 us        1.07 s
      60         60 ns        354 ns        3.6 us        216 us    36.5 years
     100        100 ns        664 ns         10 us          1 ms   4e+13 years
    1000          1 us       9.97 us          1 ms           1 s             -
 1000000          1 ms       19.9 ms      16.7 min    31.7 years             -

```

The program assumes one nanosecond for each step, and it leaves out times that are too large to print. (log is the logarithm to the base 2, as always in this book, and `us` is a microsecond.) Look at the last line and the last column. A computer that is a thousand times faster divides every number by a thousand. It does not change the picture: 4 × 10¹⁰ years are still too many.

### The notation

Let *f* and *g* be functions from the positive integers to the real numbers that are never negative. The statement ***f*(*n*) = *O*(*g*(*n*))** means:

> There are numbers *c* > 0 and *N* such that for every *n* ≥ *N*, *f*(*n*) ≤ *c* × *g*(*n*).

In words: from some point on, *f* is at most a constant times *g*. Note the order of the quantifiers. The constant *c* comes first, and it must work for all large *n*.

*Example.* 3*n*² + 10*n* + 5 = *O*(*n*²). For *n* ≥ 1 we have *n* ≤ *n*² and 1 ≤ *n*². So 3*n*² + 10*n* + 5 ≤ 3*n*² + 10*n*² + 5*n*² = 18*n*². We may take *c* = 18 and *N* = 1.

*Counterexample.* *n*² is not *O*(*n*). Otherwise there would be *c* and *N* with *n*² ≤ *c* × *n* for every *n* ≥ *N*. Divide by *n*: then *n* ≤ *c* for every *n* ≥ *N*. But this is false for any *n* larger than both.

**Table 3.2** Four ways to compare.

| we write | it means | roughly |
|---|---|---|
| *f* = *O*(*g*) | *f*(*n*) ≤ *c* × *g*(*n*) for some *c* > 0 and all large *n* | at most |
| *f* = Ω(*g*) | *f*(*n*) ≥ *c* × *g*(*n*) for some *c* > 0 and all large *n* | at least |
| *f* = Θ(*g*) | both | the same order |
| *f* = *o*(*g*) | for *every* *c* > 0: *f*(*n*) ≤ *c* × *g*(*n*) for all large *n* | much smaller |

"For all large *n*" means: there is an *N* such that it holds for every *n* ≥ *N*.

Three warnings. First, the sign = is not an equality here. *n* = *O*(*n*²) is true, and "*O*(*n*²) = *n*" has no meaning. Second, *O* gives only an upper bound. A program with *n* steps also takes *O*(*n*³) steps. To say that a program is slow, you need Ω. Third, constants disappear. $`10^{9}`$ × *n* is *O*(*n*), and it is still slow.

Two rules follow directly from the definition. If a program does one part with *O*(*f*) steps and then another with *O*(*g*) steps, it takes *O*(*f* + *g*) steps. If it runs *O*(*f*) rounds, and each round takes at most *c* × *g*(*n*) steps, with the same *c* for all rounds, it takes *O*(*f* × *g*) steps.

### Polynomials and exponentials

A function such as *n*, *n*², or *n*¹⁰⁰, where *n* stands below and the exponent is constant, is called **polynomial**. (So are sums of such terms with constant factors.) A function such as $`2^n`$, or $`b^n`$ with any constant *b* > 1, where *n* stands in the exponent, is **exponential**. The difference between them is the most important one in the second half of this book.

<div class="thm" id="thm-3-13" data-status="proved" data-uses="">

**Theorem 3.13 (exponential beats polynomial).** For every integer *k* ≥ 0 and every real number *b* > 1, $`n^k = o(b^n)`$.

</div>
<div class="proof">

*Idea.* When *n* grows by 1, the exponential function is multiplied by *b* each time. The polynomial is multiplied by a number that gets closer and closer to 1.

1. Let $`q(n) = n^k / b^n`$. We show that *q*(*n*) becomes smaller than every *c* > 0 and stays there. This is the claim.
2. $`q(n+1)/q(n) = \left(\frac{n+1}{n}\right)^k / b = \left(1 + \frac1n\right)^k / b`$.
3. For growing *n*, 1 + 1/*n* gets as close to 1 as we like, and so does its *k*-th power, because *k* is constant. So there is an *N* such that $`(1 + 1/n)^k \le \sqrt{b}`$ for every *n* ≥ *N*. (√*b* is larger than 1.)
4. So for every *n* ≥ *N*, $`q(n+1) \le q(n) \times \sqrt b / b = q(n)/\sqrt b`$.
5. By induction, $`q(N + j) \le q(N) / (\sqrt b)^j`$ for every *j* ≥ 0.
6. Let √*b* = 1 + *e* with *e* > 0. Then $`(1+e)^j \ge 1 + je`$ for every *j* ≥ 0, again by induction: $`(1 + je)(1 + e) = 1 + (j+1)e + je^2 \ge 1 + (j+1)e`$.
7. So $`(\sqrt b)^j`$ grows beyond every limit. So the right side of step 5 becomes smaller than any *c* > 0, and it stays smaller.

</div>

The theorem is about large *n*. Before that, the polynomial can be ahead for a long time. $`2^n`$ is larger than $`n^2`$ from *n* = 5 on, larger than $`n^3`$ from *n* = 10 on, and larger than $`n^{10}`$ only from *n* = 59 on.

<figure>
<img src="../figures/fig03-7.svg" width="680" alt="Growth of n, n squared, n cubed, and 2 to the n for n from 1 to 60, on a logarithmic scale up to 10 to the 18. The exponential is a straight line and crosses n cubed near n = 10.">
<figcaption><b>Figure 3.7</b> Four functions. Each line of the grid is a thousand times the one below. On such a scale, an exponential function is a straight line, and every polynomial finally bends away below it.</figcaption>
</figure>

### Measure the input by its length

The input of a program is a string, and *n* is its *length*. For numbers this is a trap. Our `prime.c` from Chapter 1 tries all divisors *d* with *d* × *d* ≤ *m*. For the number *m*, these are about √*m* rounds. That looks harmless. But a number *m* with *n* binary digits is about as large as $`2^n`$. So there are about $`2^{n/2}`$ rounds, and this is exponential in the length *n*. For a number with 200 digits, the program is hopeless.

### Check yourself

1. True or false? (a) 5*n* + 1000 = *O*(*n*). (b) $`2^{n+1} = O(2^n)`$. (c) $`2^{2n} = O(2^n)`$. (d) log *n* = *o*(*n*).
2. A loop runs over all pairs (*i*, *j*) with 1 ≤ *j* ≤ *i* ≤ *n*. How many rounds are there, in the notation Θ?
3. A program adds two numbers with *n* digits each by the method from school. How many steps does it take, as a function of the length of the input?

<details><summary>Answers</summary>

1. (a) True: *c* = 1005, *N* = 1. (b) True: *c* = 2. (c) False: $`2^{2n}/2^n = 2^n`$ grows beyond every constant. (d) True. This is Theorem 3.13 with *k* = 1, seen from the other side: for every *b* > 1, *n* ≤ $`b^n`$ for all large *n*, so log *n* ≤ *n* × log *b*, and log *b* can be made as small as we like.
2. By Lemma 3.2, there are *n*(*n* + 1)/2 rounds, and that is Θ(*n*²).
3. Θ(*n*). The numbers themselves are huge, but the method works on the digits.

</details>

## 3.6 Comparing infinite sets

Are there more integers than even integers? Are there more strings than integers? For infinite sets, "more" needs a definition.

Two finite sets have the same number of elements if you can pair them up, so that nobody remains alone. We use the same idea. A set is **countable** if one can put its elements on a list with the places 0, 1, 2, 3, ..., such that each element of the set appears at some place. The list may be finite, and elements may repeat. A set that is not countable is called **uncountable**.

The important word is *some*. Each element must have a place with a finite number. "First all even numbers, and then all odd numbers" is not a list: the number 1 has no place, because infinitely many come before it.

But a different order works: 0, 1, −1, 2, −2, 3, −3, ... is a list of all integers. So the integers are countable. Every subset of a countable set is countable, too. Just skip the elements that you do not want.

<div class="thm" id="thm-3-14" data-status="proved" data-uses="">

**Theorem 3.14 (two large countable sets).** (a) For every finite alphabet, the set of all strings over it is countable. (b) The set of all pairs (*x*, *y*) of integers *x*, *y* ≥ 0 is countable.

</div>
<div class="proof">

*Idea.* Divide the set into finite groups, and list one group after the other.

1. (a) There are only finitely many strings of each length: $`k^n`$ for *k* symbols and length *n*.
2. List the empty string, then all strings of length 1, then all strings of length 2, and so on. Within one length, take them in the order of a dictionary.
3. A string of length *n* has only finitely many strings before it. So it has a place on the list.
4. (b) There are *d* + 1 pairs with *x* + *y* = *d*: (*d*, 0), (*d* − 1, 1), ..., (0, *d*).
5. List the pairs with the sum 0, then those with the sum 1, then those with the sum 2, and so on.
6. The pair (*x*, *y*) has only finitely many pairs before it. So it has a place on the list.

</div>

<figure>
<img src="../figures/fig03-8.svg" width="680" alt="A grid of pairs, x to the right from 0 to 4 and y downward from 0 to 4. The numbers run along the diagonals: 0; 1, 2; 3, 4, 5; 6, 7, 8, 9; 10 to 14.">
<figcaption><b>Figure 3.8</b> The list of pairs. The number in each square is the place of the pair. It is <i>d</i>(<i>d</i> + 1)/2 + <i>y</i> with <i>d</i> = <i>x</i> + <i>y</i>, by Lemma 3.2. For example, (1, 2) has <i>d</i> = 3 and the place 6 + 2 = 8.</figcaption>
</figure>

Going row by row would fail. The first row never ends, and the second row would never get a place. The trick of the diagonals returns whenever a program has to work on infinitely many tasks at the same time: give each task some time, but never wait for one task to end.

So pairs of numbers are not "more" than numbers. The program in the lab turns a pair into one number and back. In the same way, one number can hold a whole string, a graph, or a program. A C program is a string, so there are only countably many C programs.

### More languages than programs

Now we come to the set of all languages. A language over {0, 1} is a set of strings, and it can be infinite. So a language is a decision, yes or no, for *each* of infinitely many strings.

<div class="thm" id="thm-3-15" data-status="proved" data-uses="3.14">

**Theorem 3.15 (Cantor).** The set of all languages over {0, 1} is uncountable.

</div>
<div class="proof">

*Idea.* For any list of languages, build a language that differs from the first in one string, from the second in another string, and so on.

1. By Theorem 3.14, there is a list of all strings. Skip repetitions, so that each string appears exactly once. Call them $`s_0, s_1, s_2, \ldots`$.
2. Suppose there is a list $`L_0, L_1, L_2, \ldots`$ on which each language over {0, 1} appears.
3. Let *D* be the following language. For every *i*: $`s_i \in D`$ if and only if $`s_i \notin L_i`$. This says for each string whether it belongs to *D*, because each string is $`s_i`$ for exactly one *i*.
4. *D* is a language over {0, 1}. By step 2, *D* = $`L_k`$ for some *k*.
5. Look at the string $`s_k`$. By step 3, it is in *D* if and only if it is not in $`L_k`$. But *D* = $`L_k`$. This is a contradiction.
6. So there is no such list.

</div>

(If a list is finite, repeat its last element forever. So step 2 covers finite lists as well.)

<figure>
<img src="../figures/fig03-9.svg" width="680" alt="A table with six languages as rows and strings as columns. The diagonal entries are 1, 0, 1, 1, 0, 1. The language D has the opposite entries 0, 1, 0, 0, 1, 0, so it differs from every row.">
<figcaption><b>Figure 3.9</b> The beginning of a possible list of languages. A 1 means that the string is in the language. The last row turns the diagonal around. It is different from each row at the place with the frame.</figcaption>
</figure>

You know this trick. The program `trouble` in Chapter 1 asked what a program does on its own text, and then did the opposite. A program meets *itself*: that is the diagonal, too.

<div class="thm" id="thm-3-16" data-status="proved" data-uses="3.14 3.15">

**Theorem 3.16 (nearly all languages are undecidable).** The set of decidable languages over {0, 1} is countable. The set of undecidable languages over {0, 1} is uncountable.

</div>
<div class="proof">

*Idea.* Each program decides at most one language, and there are only countably many programs.

1. A C program is a string over a finite alphabet. By Theorem 3.14, there is a list of all these strings.
2. Cross out all strings that are not C programs, and all programs that do not decide a language over {0, 1}. In place of each remaining program, write the language that it decides.
3. Each decidable language is decided by some program, by definition. So it appears on this list, and the set of decidable languages is countable.
4. Suppose the set of undecidable languages were countable, too, with a list $`U_0, U_1, \ldots`$. Let the list of step 3 be $`E_0, E_1, \ldots`$. (If a list is finite, repeat its last element forever. If there were no undecidable language, the first list alone would contain all languages.) Then $`E_0, U_0, E_1, U_1, \ldots`$ would be a list of all languages.
5. This contradicts Theorem 3.15.

</div>

In step 2, we did not say *how* to find out which programs decide a language. A list in the definition of "countable" only has to exist. No program has to print it.

This proof is much shorter than the one for the halting problem. But it is weaker in one respect. It says that there are very many undecidable languages, and it does not show you a single one. And most of them are languages that nobody can even describe: a description is a string, and there are only countably many strings. The theorem of Chapter 1 names an undecidable language, and it is one that people care about.

### Check yourself

1. Is the set of all finite sets of integers countable?
2. Someone says: "The diagonal language *D* was not on the list. So I put it at the beginning of the list. Now the list is complete." What do you answer?
3. The set of all programs is countable. By the diagonal trick, someone builds a program that differs from each program on the list, and concludes that the programs are uncountable. Where is the mistake?

<details><summary>Answers</summary>

1. Yes. Each finite set can be written as a string, such as {-3,0,17}, over a finite alphabet of digits, commas, minus signs, and braces.
2. For the new list there is a new diagonal language that is missing. The proof works for every list.
3. The diagonal gives a new *language* (or function), not a new program. Nothing says that a program can calculate it. Theorem 3.16 shows that this must fail.

</details>

## From idea to use

**Proofs about programs.** Induction is old. Alan Turing proved a small program correct in 1949, with statements attached to the places of its flow diagram, but his paper had little influence [10]. In 1967, Robert Floyd worked out the same idea as a method, and in 1969 Tony Hoare gave rules for proving programs [1]. Tools for program verification still ask the programmer for the invariants of loops, or try to guess them.

A case from practice shows what an invariant is worth. The method with which Java sorts objects used an algorithm called TimSort, which came from Python. Android used it, too. In 2015, a group of researchers tried to prove it correct with a verification tool. The proof failed, because the invariant on which the code relied did not always hold. The researchers found an input that crashes the program. The code had been in use on very many devices for years [2].

**Trying all small cases.** At the beginning of this chapter, a claim survived a hundred million tests. The equation behind it is famous. In 1657, Pierre de Fermat gave it to other mathematicians as a challenge, and the Indian mathematician Bhaskara II had solved it already in 1150 [3]. But for errors in software, small cases are often enough. A study of 198 failures in five large distributed systems found that 98% of them could be reproduced with at most three machines [4]. That is a fact about these systems, not a theorem. Exhaustive testing of small cases finds many errors. But alone it proves nothing about large ones, unless a separate argument connects them, as in question (a) of the lab. Use both: test first, because it is cheap, and then prove.

**The pigeonhole principle in file formats.** Theorem 3.12 is respected by every compression format. DEFLATE, the method inside `gzip`, ZIP files, and PNG images, has a special kind of block for data that cannot be compressed. It is copied without change, and the standard states the price: 5 bytes for each 32 kilobytes in the worst case [5].

**Growth in contracts.** The notation *O* came from number theory. Donald Knuth gave Ω its present meaning in computer science and made Θ known [6]. Today it is part of the documentation of programming languages. The C++ standard promises that `std::sort` makes *O*(*N* log *N*) comparisons for *N* elements [7]. A library that makes *N*² comparisons for some rare input breaks this promise, even if nobody notices.

**Orders of infinity.** Georg Cantor proved in 1874 that the real numbers are uncountable [8], and published the diagonal argument around 1891 [9]. There is no direct practical use of uncountable sets that we know of. But the *method*, to build something that differs from each entry of a list, is behind the halting problem, and behind the proof that more time lets a computer solve more problems. You will see it in several later chapters.

## Summary

- Induction proves a statement for all integers from *a* upward: a base, and a step from *n* to *n* + 1. Strong induction may use all smaller cases. Check the step for the smallest *n*.
- An invariant is a statement that each round of a loop keeps true. It turns a proof about a program into an induction.
- Strings and trees are built step by step, so induction works for them, too. A binary tree of height *h* has at most $`2^h`$ leaves.
- If a walk leads from *u* to *v* in a graph with *n* vertices, then a path with at most *n* − 1 edges does.
- If there are more things than boxes, two things share a box. So no lossless compression makes every string shorter.
- *f* = *O*(*g*) means "at most a constant times *g*, for all large *n*". Every function $`b^n`$ with *b* > 1 finally beats every polynomial. *n* is the length of the input, not the size of a number.
- All strings, all pairs of numbers, and all programs can be put on a list. All languages cannot. So nearly all languages are undecidable.

This chapter leaves out much of the mathematics that has the same names: how to solve recurrences, generating functions, the theory of trees and colorings, and infinite sets larger than the set of all languages. They are important, but this book does not need them. Probability and calculation with remainders come later, when we need them.

## Lab 3: Lists of everything, and a claim that fails late

**Goal.** Turn strings, pairs, and graphs into numbers and back, test claims on all small cases, and meet a claim for which this is not enough. **Time:** about 2 hours. **Files:** [lab-03.zip](https://leorium.com/toc/downloads/lab-03.zip). Unpack it, and open a terminal in its folder.

```bash
sh run.sh
```

**Part 1. Predictions (10 minutes).** Fill in `predict.h`, on paper first.

**Part 2. Numbering (40 minutes).** Write `string_of` and `number_of` for the list "", 0, 1, 00, 01, 10, 11, 000, and so on. Counting up to number *i* works, but it is slow. *Hint:* write *i* + 1 in binary, and look at it next to string number *i*. Then write `pair_number` and `pair_of` for the list of Figure 3.8.

**Part 3. All small graphs (30 minutes).** A graph with up to 6 vertices is stored in the bits of one number, at most 15 of them. Write `degree`, two predicates on graphs, and `counterexamples`, which tries a claim on *all* graphs with *n* vertices. The first claim is Lemma 3.11. The second one is: "among any *n* people, there are three who all know each other, or three of whom no two know each other". For which *n* is it true?

**Part 4. A claim that fails late (20 minutes).** Write `is_square` for numbers up to $`2^{64} - 1`$, and `first_square`, which looks for the first counterexample to the claim at the beginning of this chapter. Be careful with `sqrt`. A `double` has a precision of only 53 bits, so near $`2^{64}`$ the root of a number that is *not* a square can come out as an integer.

**Part 5. The diagonal (10 minutes).** A language is a C function that gets the number of a string and returns 1 or 0. Write `diagonal`. It is one line.

**Questions to answer afterward.** (a) Part 3 checked the second claim for *n* = 6 completely. Does this *prove* it for 6? For 7? (b) Your program needs a second or so to find the counterexample in Part 4. Replace 61 by 109. The first counterexample is then *n* = 15,140,424,455,100. How long would your program run, and what else goes wrong? (c) In Part 5, `diagonal` is a C function, so it can be calculated. Why does this not contradict Theorem 3.16?

<details><summary>Solution and answers (open after trying)</summary>

```c
/* Write i + 1 in binary, and leave out the first 1. */
void string_of(uint32_t i, char *s) {
    uint64_t v = (uint64_t)i + 1;
    int len = 0;
    while (v >> (len + 1)) len++;
    for (int k = 0; k < len; k++) s[k] = (char)('0' + (v >> (len - 1 - k) & 1));
    s[len] = '\0';
}
uint32_t number_of(const char *s) {
    uint64_t v = 1;
    for (; *s; s++) v = 2 * v + (uint64_t)(*s - '0');
    return (uint32_t)(v - 1);
}

/* The diagonal x + y = d begins after 1 + 2 + ... + d pairs. */
uint64_t pair_number(uint32_t x, uint32_t y) {
    uint64_t d = (uint64_t)x + y;
    return d * (d + 1) / 2 + y;
}
void pair_of(uint64_t k, uint32_t *x, uint32_t *y) {
    uint64_t lo = 0, hi = UINT32_MAX;
    while (lo < hi) {         /* find the largest d with d(d+1)/2 <= k */
        uint64_t d = (lo + hi + 1) / 2;
        if (d * (d + 1) / 2 <= k) lo = d; else hi = d - 1;
    }
    *y = (uint32_t)(k - lo * (lo + 1) / 2);
    *x = (uint32_t)(lo - *y);
}
```

```c
int degree(int n, uint32_t g, int v) {
    int d = 0;
    for (int u = 0; u < n; u++) d += edge(g, u, v);
    return d;
}

int equal_degrees(int n, uint32_t g) {
    for (int u = 0; u < n; u++)
        for (int v = 0; v < u; v++)
            if (degree(n, g, u) == degree(n, g, v)) return 1;
    return 0;
}
int three_alike(int n, uint32_t g) {
    for (int a = 0; a < n; a++)
        for (int b = 0; b < a; b++)
            for (int c = 0; c < b; c++) {
                int e = edge(g, a, b) + edge(g, a, c) + edge(g, b, c);
                if (e == 0 || e == 3) return 1;
            }
    return 0;
}
long counterexamples(int (*claim)(int n, uint32_t g), int n) {
    long count = 0;
    for (uint32_t g = 0; g < 1u << (n * (n - 1) / 2); g++) count += !claim(n, g);
    return count;
}
```

```c
int is_square(uint64_t v) {
    uint64_t r = (uint64_t)sqrt((double)v);   /* can be wrong by a little */
    while (r > UINT32_MAX || r * r > v) r--;
    while (r < UINT32_MAX && (r + 1) * (r + 1) <= v) r++;
    return r * r == v;
}
uint64_t first_square(uint64_t limit) {
    for (uint64_t n = 1; n <= limit; n++)
        if (is_square(61 * n * n + 1)) return n;
    return 0;
}
```

```c
int diagonal(Language *const *list, uint32_t i) { return !list[i](i); }
```

The predictions are 7, 1024, 15, 13, and 5.

Part 3: with 5 vertices there are 12 counterexamples to the second claim, all of them a cycle through the five vertices. With 6 there are none. The first counterexample in Part 4 is *n* = 226,153,980: 61 × *n*² + 1 = 1,766,319,049².

(a) For 6 it is a proof, a proof by cases with 32,768 cases, if we trust the program. It also proves it for 7 and for every larger number: any 6 of the people already contain such three. (b) The new *n* is about 67,000 times larger. If your program needs one second for the first claim, it would need most of a day for the second, with exact arithmetic. But from *n* = 411,383,258 on, 109 × *n*² + 1 does not fit into 64 bits, and only the last 64 bits are kept. They look random, and soon one of them happens to be a square. Our solution stops after some seconds with *n* = 2,387,410,668. This is wrong, and there is no warning. (c) If a program can find entry *i* of a list for every *i*, and all entries are functions that stop with an answer, then the diagonal language is decidable, and it is not on the list. So no list that a program can produce in this way contains *all* decidable languages. The list in the proof of Theorem 3.16 contains all of them. So no program can produce it.

</details>

## Quiz 3

Allow 80 minutes, on paper.

1. Prove by induction: the sum of the first *n* odd numbers, 1 + 3 + ... + (2*n* − 1), is *n*².

2. A function reverses a string: rev("") = "", and rev(*wb*) = *b* rev(*w*) for a string *w* and a symbol *b*. Prove by induction on the length of *y*: rev(*xy*) = rev(*y*) rev(*x*) for all strings *x* and *y*.

3. How many strings of length 8 over {0, 1} (a) begin with 1 or end with 00 (or both), (b) contain at least one 1?

4. Order by growth, from slow to fast: $`n^3`$, $`2^{n/2}`$, *n* log *n*, 1000*n*, *n*!, (log *n*)².

5. The following program calculates $`a^k`$ for an integer *a* and an integer *k* ≥ 0. (We ignore overflow.) Find an invariant with *p*, *x*, *j*, *a*, and *k*, and prove that the program is right.

    ```c
    p = 1; x = a; j = k;
    while (j > 0) {
        if (j % 2 == 1) p = p * x;
        x = x * x;
        j = j / 2;
    }
    return p;
    ```

6. Show that among any 11 different numbers from 1 to 20, there are two whose sum is 21.

7. Prove: among any six people, there are three who all know each other, or three of whom no two know each other. ("To know" goes in both directions.) *Hint:* begin with one person and the other five.

8. Prove that the union of countably many countable sets is countable: if each of the sets $`A_0, A_1, A_2, \ldots`$ is countable, then so is the set of all elements that are in at least one of them.

9. An infinite sequence of bits is a function that gives a bit for each place 0, 1, 2, .... Prove that the set of all infinite sequences of bits is uncountable. And the set of those that contain only finitely many 1s?

10. Prove or give a counterexample, for functions with positive values. (a) If *f* = *O*(*g*), then *g* = Ω(*f*). (b) If *f* = *O*(*g*), then $`2^{f} = O(2^{g})`$. (c) For all *f* and *g*, *f* = *O*(*g*) or *g* = *O*(*f*).

11. A lossless compression from strings of bits to strings of bits makes at least one string of length *n* shorter. Prove that it makes some string (of any length) longer.

12. Find the error. *Claim: take a word with n ≥ 1 zeros and n ones, and cut it into blocks of two symbols, from the left. Then each block has one 0 and one 1.* "Induction on *n*. For *n* = 1, the words are 01 and 10, and the claim holds. Step: suppose the claim holds for *n*. To get a word with *n* + 1 zeros and *n* + 1 ones, we add one 0 and one 1 at the end of a word with *n* of each. By the hypothesis, all old blocks are good. The new block is 01 or 10, so it is good, too. So the claim holds for *n* + 1." Also give a counterexample to the claim.

<details><summary>Answers</summary>

1. Base, *n* = 1: 1 = 1². Step: suppose the sum of the first *n* odd numbers is *n*². The next odd number is 2(*n* + 1) − 1 = 2*n* + 1. The new sum is *n*² + 2*n* + 1 = (*n* + 1)².

2. Base: *y* is empty. Then rev(*xy*) = rev(*x*), and rev(*y*) rev(*x*) = rev(*x*), because rev(*y*) is empty. Step: let *y* = *wb*, and suppose rev(*xw*) = rev(*w*) rev(*x*). Then rev(*xwb*) = *b* rev(*xw*) = *b* rev(*w*) rev(*x*) = rev(*wb*) rev(*x*). The first and the last step use the definition.

3. (a) 128 strings begin with 1, and 64 end with 00. The 32 strings that do both are counted twice. So there are 128 + 64 − 32 = 160. (b) All but one: 255.

4. (log *n*)², 1000*n*, *n* log *n*, $`n^3`$, $`2^{n/2}`$, *n*!. For the first one, let *m* be log *n*, rounded up. Then (log *n*)² ≤ *m*² and *n* ≥ $`2^m/2`$, and *m*² = *o*($`2^m`$) by Theorem 3.13. Note that *n* log *n* is larger than 1000*n* only if log *n* > 1000, but then it stays larger. *n* log *n* ≤ *n*² for every *n* ≥ 1, and that is *o*($`n^3`$). $`n^3`$ comes before $`2^{n/2} = (\sqrt 2)^n`$ by Theorem 3.13 with *b* = √2. For the last one: at least *n*/2 of the factors of *n*! are at least *n*/2, so *n*! ≥ $`(n/2)^{n/2}`$, and that is far more than $`2^{n/2}`$ if *n*/2 is large.

5. The invariant is $`p \times x^j = a^k`$ and *j* ≥ 0. (We take $`0^0`$ = 1, as in the program.) *Before the loop:* $`1 \times a^k = a^k`$. *A round:* let *p*, *x*, *j* be the values before it, with *j* > 0. If *j* = 2*i* is even, the new values are *p*, *x*², *i*, and $`p \times (x^2)^i = p \times x^{2i} = p \times x^j`$. If *j* = 2*i* + 1 is odd, the new values are *px*, *x*², *i*, and $`px \times (x^2)^i = p \times x^{2i+1} = p \times x^j`$. So the invariant stays true. *The end:* *j* gets smaller in each round, because *j* > 0, so the loop ends, with *j* = 0. Then $`p = p \times x^0 = a^k`$.

6. Take the 10 boxes {1, 20}, {2, 19}, ..., {10, 11}. Each number from 1 to 20 lies in exactly one box. There are 11 numbers and 10 boxes, so two different numbers are in the same box. Their sum is 21.

7. Take one person *p*. The other five are divided into two boxes: those who know *p*, and those who do not. By Theorem 3.10, one box has at least 5/2, so at least 3 people. *First case:* three people *a*, *b*, *c* know *p*. If two of them know each other, they are together with *p* three who all know each other. If no two of them know each other, *a*, *b*, *c* are three of whom no two know each other. *Second case:* three people do not know *p*. This is the same with "know" and "do not know" exchanged.

8. For each *i*, let $`a_{i0}, a_{i1}, a_{i2}, \ldots`$ be a list of the elements of $`A_i`$. (If the list is finite, repeat its last element forever. If $`A_i`$ is empty, it contributes nothing, and we skip its entries.) By Theorem 3.14, there is a list of all pairs (*i*, *j*). Replace each pair (*i*, *j*) on it by $`a_{ij}`$. An element of the union lies in some $`A_i`$, and there it has some place *j*. So it appears on the new list, at the place of the pair (*i*, *j*).

9. Suppose there is a list $`t_0, t_1, \ldots`$ of all infinite sequences. Let *d* be the sequence whose bit at place *i* is 1 minus the bit of $`t_i`$ at place *i*. If *d* were $`t_k`$, then the bit at place *k* would be equal to 1 minus itself. This is a contradiction. The second set is countable: a sequence with only finitely many 1s is determined by the finite string up to its last 1, and there are only countably many strings.

10. (a) True. If *f*(*n*) ≤ *c* × *g*(*n*) for all *n* ≥ *N*, then *g*(*n*) ≥ (1/*c*) × *f*(*n*) for all *n* ≥ *N*. (b) False: *f* = 2*n* and *g* = *n*. Then *f* = *O*(*g*), but $`2^{2n}/2^n = 2^n`$ is not bounded by a constant. (c) False: let *f*(*n*) be *n* for even *n* and 1 for odd *n*, and let *g*(*n*) be 1 for even *n* and *n* for odd *n*. For even *n*, *f*(*n*)/*g*(*n*) = *n*, and for odd *n*, *g*(*n*)/*f*(*n*) = *n*. So no constant works for all large *n*, in either direction.

11. Suppose that no string gets longer. Look at all strings with length at most *n* − 1. There are $`2^n - 1`$ of them, and they become strings with length at most *n* − 1 again. By assumption, there is also a string of length *n* that becomes one of length at most *n* − 1. So these $`2^n`$ different strings become strings from a set with only $`2^n - 1`$ elements. By the pigeonhole principle, two of them become the same. This contradicts "lossless".

12. The step begins with a word of length 2*n* and builds a longer one. It must go the other way: take *any* word with *n* + 1 zeros and *n* + 1 ones, and get to a shorter one. If you remove the last two symbols of such a word, the rest need not have equally many zeros and ones. So not every longer word is built in this way. The counterexample is 0011, with the blocks 00 and 11. The step from 1 to 2 is already wrong, but not because of a small number: the same error is in every step.

If you missed question 1 or 12, reread Section 3.1; for 2 and 5, 3.2; for 3, 6, 7, and 11, 3.4; for 4 and 10, 3.5; and for 8 and 9, 3.6.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| induction | 數學歸納法 | path, cycle | 路徑、環 |
| base, step | 基底、歸納步驟 | connected | 連通 |
| induction hypothesis | 歸納假設 | factorial | 階乘 |
| strong induction | 強歸納法 | pigeonhole principle | 鴿籠原理 |
| invariant | 不變量 | lossless compression | 無失真壓縮 |
| binary tree, leaf, root | 二元樹、葉節點、根節點 | polynomial, exponential | 多項式、指數 |
| graph, vertex, edge | 圖、頂點、邊 | countable, uncountable | 可數、不可數 |
| degree | 度數 | diagonal argument | 對角線論證 |

## References

1. Robert W. Floyd, "Assigning Meanings to Programs", *Proceedings of Symposia in Applied Mathematics* 19, 1967, pp. 19–32; and C. A. R. Hoare, "An Axiomatic Basis for Computer Programming", *Communications of the ACM* 12(10), 1969, pp. 576–580. [doi:10.1145/363235.363259](https://doi.org/10.1145/363235.363259).
2. Stijn de Gouw, Jurriaan Rot, Frank S. de Boer, Richard Bubel, and Reiner Hähnle, "OpenJDK's Java.utils.Collection.sort() Is Broken: The Good, the Bad and the Worst Case", *CAV 2015*, pp. 273–289. [doi:10.1007/978-3-319-21690-4_16](https://doi.org/10.1007/978-3-319-21690-4_16).
3. John J. O'Connor and Edmund F. Robertson, ["Pell's Equation"](https://mathshistory.st-andrews.ac.uk/HistTopics/Pell/), MacTutor History of Mathematics Archive.
4. Ding Yuan and others, ["Simple Testing Can Prevent Most Critical Failures"](https://www.usenix.org/conference/osdi14/technical-sessions/presentation/yuan), *OSDI 2014*. Finding 3.
5. L. Peter Deutsch, ["DEFLATE Compressed Data Format Specification version 1.3"](https://www.rfc-editor.org/rfc/rfc1951), RFC 1951, 1996.
6. Donald E. Knuth, "Big Omicron and Big Omega and Big Theta", *ACM SIGACT News* 8(2), 1976, pp. 18–24. [doi:10.1145/1008328.1008329](https://doi.org/10.1145/1008328.1008329).
7. [Working draft of the C++ standard, section "sort"](https://eel.is/c++draft/sort). Opened in December 2026.
8. Georg Cantor, "Ueber eine Eigenschaft des Inbegriffs aller reellen algebraischen Zahlen", *Journal für die reine und angewandte Mathematik* 77, 1874, pp. 258–262. [doi:10.1515/crll.1874.77.258](https://doi.org/10.1515/crll.1874.77.258). In German.
9. Georg Cantor, "Ueber eine elementare Frage der Mannigfaltigkeitslehre", *Jahresbericht der Deutschen Mathematiker-Vereinigung* 1, 1890/91, pp. 75–78. In German.
10. F. L. Morris and C. B. Jones, "An Early Program Proof by Alan Turing", *Annals of the History of Computing* 6(2), 1984, pp. 139–143. [doi:10.1109/MAHC.1984.10017](https://doi.org/10.1109/MAHC.1984.10017).
