# Chapter 34. Approximation and gaps

You plan the routes of 200 trucks. The problem is NP-hard, and your boss says: "I do not need the *best* plan. A plan that is one percent worse is fine."

This is a reasonable wish. Does it help? Sometimes it helps a lot: for some problems, a simple program is never worse than twice the best. For others, it does not help at all: to find an answer that is only a million times worse than the best is as hard as finding the best one. And for one problem, the border is known exactly. A trivial method reaches 7/8, and to reach a tiny bit more than 7/8 is NP-hard.

How can one prove that even a *bad* answer is hard to find? One needs translations of a new kind, with a **gap** between the good and the bad cases. Behind these gaps stands the PCP theorem. We state it here and use it. We also prove that it has a second face, which seems to have nothing to do with approximation: *each proof can be written in such a way that one can check it by reading only a few of its bits*.

By the end of the chapter you should be able to:

- prove that a simple method is never worse than a fixed factor;
- turn a method with coins into one without coins, step by step;
- build a gap into a translation, and say what follows from it;
- explain what the PCP theorem says, in both of its forms;
- say for some famous problems what is possible, what is impossible, and what is open.

You need Chapters 21 and 27. For Section 34.6, it helps to know the beginning of Chapter 28.

## 34.1 Never worse than a factor

In Chapter 20, we asked questions with the answers yes and no. Now we look for a *solution*, and solutions have a value. In a **minimum problem**, small values are good: the number of vertices of a cover, the length of a trip. In a **maximum problem**, large values are good: the number of clauses that are true. We write opt(*x*) for the best possible value for the input *x*. The values in this chapter are integers ≥ 0, and one can calculate the value of a given solution in polynomial time.

<div class="thm" id="thm-34-1" data-status="definition" data-uses="">

**Definition 34.1 (factor).** Let *c* ≥ 1. A program for a minimum problem has the **factor** *c* if it finds, for each input *x*, a solution with a value of at most *c* × opt(*x*). A program for a maximum problem has the factor *c* if it finds, for each input *x*, a solution with a value of at least opt(*x*)/*c*. In this chapter, we ask only for programs with polynomial time.

</div>

So the factor 1 means "always the best". The factor 2 means "at most twice as large" or "at least half as large". This is a promise for *each* input. It says nothing about the average.

### Vertex cover

Remember the cameras from Section 21.2: we choose crossings (vertices) such that each street (edge) has a camera at one end or at both. We want few cameras. Here is a method that looks wasteful. *Go through all edges. If an edge has no camera yet, put a camera at **both** ends.*

<figure>
<img src="../figures/fig34-1.svg" width="680" alt="Edges [(0, 1), (1, 2), (2, 3), (4, 5), (5, 6), (6, 7), (0, 4), (1, 5), (2, 6), (3, 7)]. Taken edges: [(0, 1), (5, 6), (2, 3)], cover [0, 1, 2, 3, 5, 6]. A smallest cover: [0, 2, 5, 7].">
<figcaption><b>Figure 34.1</b> A graph with 8 vertices. Left: the method finds three edges that are not covered yet (thick), and takes all six ends. Right: a smallest cover has four vertices. Each cover must contain at least one end of each thick edge, so three are the minimum that the thick edges alone can promise.</figcaption>
</figure>

<div class="thm" id="thm-34-2" data-status="proved" data-uses="34.1">

**Theorem 34.2 (vertex cover).** This method has the factor 2 for the smallest vertex cover.

</div>
<div class="proof">

1. At the end, each edge has a chosen vertex at one of its ends. So the result is a cover.
2. Let *k* be the number of edges for which the method took both ends. When it took such an edge, neither end was chosen. So no two of these *k* edges have a common end. The result has exactly 2*k* vertices.
3. *Every* cover, also the smallest one, needs at least one end of each of these *k* edges. The ends are all different. So opt ≥ *k*, and 2*k* ≤ 2 opt.

</div>

Look at step 3. We compared our result with the best one *without knowing the best one*. We only had a number *k* that is certainly not larger than opt. Nearly every proof of this kind works like this: find a simple bound for opt, and compare with the bound.

### Clauses, and a method with coins

A **3-formula** is a formula in which each clause has exactly three literals, with three different variables, and which has at least one clause. The problem **MAX-3SAT**: given a 3-formula, find values that make as many clauses true as possible.

Toss a coin for each variable. A clause is false only if all its three literals are false. This has the probability 1/8. So each clause is true with the probability 7/8, and by Theorem 27.2(c), the expected number of true clauses is 7/8 of all.

This is already surprising: we did not even look at the formula. And we can get rid of the coins.

<div class="thm" id="thm-34-3" data-status="proved" data-uses="27.2 34.1">

**Theorem 34.3 (seven eighths).** For each 3-formula with *m* clauses, there are values that make at least 7*m*/8 clauses true. A program without coins finds them in polynomial time. So MAX-3SAT has a program with the factor 8/7.

</div>
<div class="proof">

*Idea.* Choose the values one after the other. At each step, take the value for which the *expected* number, with coins for the rest, is larger.

1. Suppose that some variables have values already. Let *E* be the expected number of true clauses if one tosses coins for the others. *E* is easy to calculate: a clause that contains a true literal counts 1. A clause without a true literal and with *k* open variables counts $`1 - 2^{-k}`$. *E* is the sum over all clauses. (This is again the rule for sums of expected values.)
2. Let *x* be the next variable, and let $`E_0`$ and $`E_1`$ be the numbers that one gets when *x* is 0 or 1. A coin for *x* chooses between these two cases. So $`E = (E_0 + E_1)/2`$. Therefore, the larger one of the two is at least *E*. Take it.
3. At the beginning, *E* = 7*m*/8. It never becomes smaller. At the end, no variable is open, and *E* is the number of clauses that are true.
4. There is one step for each variable, and each step goes through all clauses once. (All numbers are multiples of 1/8.)
5. Because opt ≤ *m*, the result is at least 7/8 × opt.

</div>

This way of removing coins is called the **method of conditional expectations**. Paul Erdős and John Selfridge used the idea in 1973, for a game [27].

<figure>
<img src="../figures/fig34-2.svg" width="680" alt="Expected numbers: (): 4.375; (0,): 4.25; (1,): 4.5; (0, 0): 4.5; (0, 1): 4; (1, 0): 4.5; (1, 1): 4.5; (0, 0, 0): 4; (0, 0, 1): 5; (0, 1, 0): 4; (0, 1, 1): 4; (1, 0, 0): 5; (1, 0, 1): 4; (1, 1, 0): 5; (1, 1, 1): 4">
<figcaption><b>Figure 34.2</b> The method for five clauses. We begin with 5 × 7/8 = 4.375. In each step, the average of the two numbers below is the number above. We follow the larger one. At the end, all five clauses are true.</figcaption>
</figure>

In practice, the method finds more than 7/8. Here are random formulas with 20 variables, measured with the program of the lab. ("Random" is one choice with coins, and the best value was found by trying all $`2^{20}`$ possibilities.)

```text
clauses   7/8 of them   random   Part 3   best
     40          35.0       34       40     40
     80          70.0       67       78     80
    160         140.0      142      154    155
    320         280.0      284      298    305
    640         560.0      556      584    591

```

The more clauses there are, the nearer the best value comes to 7/8. The method always comes close to the best value here. But this is an experiment with random formulas. The *promise* for all formulas is 7/8.

### Check yourself

1. A graph has 10 edges, and no two of them have a common end. What does the method of Theorem 34.2 find? What is the best? So can one prove a smaller factor than 2 for this method?
2. A 3-formula has 7 clauses. Show that it is satisfiable.
3. In step 2 of the proof of Theorem 34.3, could both $`E_0`$ and $`E_1`$ be larger than *E*?

<details><summary>Answers</summary>

1. It takes all 20 vertices, and 10 are enough. So its factor is not smaller than 2.
2. By Theorem 34.3, some values make at least 7 × 7/8 = 6.125 clauses true. The number is an integer, so it is 7.
3. No. *E* is exactly their average.

</details>

## 34.2 A gap makes approximation hard

Now to the other side. TSP is the problem of the shortest round trip (Section 21.4). Is there a program that is never worse than, say, a thousand times the best trip?

<div class="thm" id="thm-34-4" data-status="proved" data-uses="20.7 21.4 34.1">

**Theorem 34.4 (no factor for TSP).** Let *c* ≥ 1 be a whole number. If TSP has a program with the factor *c* (and polynomial time), then P = NP. (Sartaj Sahni and Teofilo Gonzalez, 1976 [1])

</div>
<div class="proof">

*Idea.* In the proof of Theorem 21.4(b), a missing edge got the distance 2. Now it gets an enormous distance.

1. We use HAMILTON PATH for graphs without directions, with a beginning *s* and an end *t*. It is NP-complete by Theorem 21.4(a). Let the graph have *v* vertices.
2. The cities are the vertices and one new city *h*. The distance between two neighbors is 1, and so is the distance from *h* to *s* and to *t*. Let *B* = *v* + 1. All other distances are *cB* + 1. These numbers are short, so the translation is fast.
3. If there is a path from *s* to *t* that visits each vertex exactly once, then *h*, the path, and *h* again make a trip with *v* + 1 steps of length 1. So opt ≤ *B*.
4. If there is no such path, then each trip uses at least one of the other distances. (A trip with steps of length 1 only would have *s* and *t* next to *h*, and the rest would be such a path.) So opt ≥ *cB* + 1 > *cB*.
5. Now run the program with the factor *c* on these cities, and look at the length of its trip. In the first case, it is at most *c* × opt ≤ *cB*. In the second case, each trip is longer than *cB*. So we can decide HAMILTON PATH in polynomial time, and P = NP by Theorem 20.7.

</div>

<figure>
<img src="../figures/fig34-3.svg" width="680" alt="Top: distances 1 and 2, yes means 6, no means 7 or more. Bottom: distances 1 and 13, yes means 6, no means 18 or more; the limit c times B is 12.">
<figcaption><b>Figure 34.3</b> The best trip for a graph with <i>v</i> = 5 vertices, so <i>B</i> = 6. Top: with the distances 1 and 2 of Chapter 21, the cases yes and no are next to each other, and a program with the factor 2 may answer 12 in both cases. Bottom: with a large distance (here <i>c</i> = 2, distance 13), no value between 7 and 17 is possible. The program must show us in which case we are.</figcaption>
</figure>

The proof has a general form. We write it down once and use it for the rest of the chapter.

<div class="thm" id="thm-34-5" data-status="proved" data-uses="20.7 34.1">

**Theorem 34.5 (gap).** Let *K* be an NP-hard language, and let *c* ≥ 1 be a rational number. Suppose that a program with polynomial time makes from each word *w* an input *x* of an optimization problem and a rational number *B* > 0, such that one of these holds.

(a) It is a minimum problem. If *w* ∈ *K*, then opt(*x*) ≤ *B*. If *w* ∉ *K*, then opt(*x*) > *cB*.

(b) It is a maximum problem. If *w* ∈ *K*, then opt(*x*) ≥ *B*. If *w* ∉ *K*, then opt(*x*) < *B*/*c*.

If the problem has a program with the factor *c* and polynomial time, then P = NP.

</div>
<div class="proof">

1. *(a)* Run the program with the factor *c* on *x*, and calculate the value *a* of its solution. If *w* ∈ *K*, then *a* ≤ *c* × opt(*x*) ≤ *cB*. If *w* ∉ *K*, then *a* ≥ opt(*x*) > *cB*. So the comparison of *a* with *cB* decides *K* in polynomial time. If an NP-hard language is in P, then each language in NP can be translated into it and decided in polynomial time. So P = NP.
2. *(b)* If *w* ∈ *K*, then *a* ≥ opt(*x*)/*c* ≥ *B*/*c*. If *w* ∉ *K*, then *a* ≤ opt(*x*) < *B*/*c*. Compare *a* with *B*/*c*.

</div>

Such a translation is called a **gap translation**. Between *B* and *cB* (for a maximum problem, between *B*/*c* and *B*), there is a gap, and no input falls into it.

For TSP, the gap was cheap, because we could choose the distances. The trips in Theorem 34.4 are not like real roads: the direct way from one city to another can be much longer than the way over a third one. If this is not allowed, the situation is completely different. We come back to this in Section 34.5.

### Check yourself

1. It is NP-hard to decide whether a graph has a coloring with three colors (Theorem 21.2). What does this say about programs that find a coloring with few colors?
2. The translation from 3-SAT to CLIQUE in Section 21.2 gives a graph and the number *m* of clauses. If the formula is not satisfiable, the largest clique has at most *m* − 1 vertices. For which factors does this give a gap?

<details><summary>Answers</summary>

1. If the answer is yes, then opt ≤ 3. If it is no, opt ≥ 4. So for each *c* < 4/3, there is a gap with *B* = 3, because 4 > 3*c*. No program has a factor *c* < 4/3, unless P = NP.
2. We need *m* − 1 < *m*/*c*, so *c* < *m*/(*m* − 1). For large formulas, this is as near to 1 as you like. So for no fixed factor larger than 1. We need a better idea.

</details>

## 34.3 The PCP theorem

The second question shows the problem. For clauses, covers, and cliques, the translations of Chapter 21 give no gap.

Look at the source, the Cook–Levin theorem. Its formula describes a complete run of a machine. Take the correct run for a *wrong* certificate. The machine says no at the end. Then all clauses are true, except the one that says "at the end, the state is *yes*". So this formula is not satisfiable, but one can make all clauses true except *one*. For *m* clauses, the values are 1 and 1 − 1/*m*. For a gap, we need a formula in which a small mistake cannot hide: if it is not satisfiable, then *each* choice must make *many* clauses false.

Does a fast translation into such formulas exist? The answer is yes. It was found in 1992, and it was a sensation.

<div class="thm" id="thm-34-6" data-status="cited" data-uses="20.9">

**Theorem 34.6 (PCP theorem, as a gap).** There are a constant *ε* > 0 and a program with polynomial time that makes from each word *w* a 3-formula with the following property. Let *m* be the number of its clauses.

(a) If *w* ∈ SAT, the 3-formula is satisfiable.

(b) If *w* ∉ SAT, each choice of values makes at most (1 − *ε*)*m* clauses true.

(Sanjeev Arora and Shmuel Safra [2]; Sanjeev Arora, Carsten Lund, Rajeev Motwani, Madhu Sudan, and Mario Szegedy [3]; a different proof by Irit Dinur [4])

</div>

<figure>
<img src="../figures/fig34-4.svg" width="680" alt="Largest part of true clauses for inputs outside of SAT: up to 1 - 1/m; at most 1 - epsilon; at most 7/8 + delta. For inputs in SAT it is 1.">
<figcaption><b>Figure 34.4</b> The largest part of the clauses that can be true together. Top: with the formulas of Cook and Levin, an input that is not satisfiable can come as near to 1 as 1 − 1/<i>m</i>. Middle: the PCP theorem leaves a gap of a constant size <i>ε</i>. Bottom: Håstad made the gap as large as possible. By Theorem 34.3, nothing is below 7/8.</figcaption>
</figure>

We do not prove this theorem. Its proofs are long: the first one uses polynomials over finite fields, like Chapters 32 and 33, and the second one uses graphs in which short random walks reach everything. In Chapter 35, we prove a smaller relative of it completely, and there you will see one of the main ideas.

From the theorem and Theorem 34.5(b), with *B* = *m*, we get at once: *there is a constant c > 1 such that MAX-3SAT has no program with the factor c, unless P = NP*. Which constant? The first proofs gave a tiny *ε*. Five years later, the question was settled.

<div class="thm" id="thm-34-7" data-status="cited" data-uses="34.6">

**Theorem 34.7 (Håstad's theorem).** For each *δ* with 0 < *δ* < 1/8, Theorem 34.6 is true with 1 − *ε* = 7/8 + *δ*. (Johan Håstad, 1997; the full paper is from 2001 [5])

</div>

Put this next to Theorem 34.3. A program that does not even look at the formula reaches 7/8. To guarantee 7/8 + *δ*, even for formulas that *are* satisfiable, is NP-hard, for each *δ* > 0. So the best factor is exactly 8/7, unless P = NP. There is nothing between "trivial" and "as hard as everything in NP".

### Check yourself

1. Could somebody prove Theorem 34.6 with 1 − *ε* = 0.8?
2. A program gets a 3-formula and finds values that make 95% of the clauses true. Does this contradict Theorem 34.7?
3. Where does the argument about the Cook–Levin formula use the word "each" of Theorem 34.6(b)?

<details><summary>Answers</summary>

1. No. By Theorem 34.3, in *each* 3-formula, one can make at least 7/8 = 0.875 of the clauses true. So (b) would be false for each word that is not in SAT.
2. No. The theorem is about a guarantee for *all* formulas. Many formulas are easy.
3. One bad choice of values proves nothing. For the gap, no choice at all may come near to *m*. In the Cook–Levin formula, the run with the wrong certificate is one choice that comes too near.

</details>

## 34.4 Gaps can be moved and made larger

As NP-hardness is moved from problem to problem by translations, gaps can be moved, too. But one has to look carefully at what a translation does with the *numbers*.

### From clauses to independent sets

Take a 3-formula with *m* clauses. As in Section 21.2, each literal of each clause becomes a vertex. Two vertices are neighbors if they belong to the same clause, or if their literals are opposite (*x* and ¬*x*). We call this graph *G*, and we write *α*(*G*) for the size of a largest independent set of a graph *G*.

Then *α*(*G*) is *exactly* the largest number of clauses that can be true together. If some values make *k* clauses true, take one true literal from each of them. These are *k* vertices without edges between them. If *k* vertices are independent, they come from *k* different clauses, and their literals do not contradict each other. So one can make them all true.

So the gap of Theorem 34.6 comes over without any loss: *α*(*G*) = *m*, or *α*(*G*) ≤ (1 − *ε*)*m*. And now something new happens. For independent sets, one can make a small gap *larger*.

Let *G* and *H* be graphs. The **product** *G* × *H* has a vertex for each pair (*a*, *b*) of a vertex *a* of *G* and a vertex *b* of *H*. Two different pairs (*a*, *b*) and (*a*′, *b*′) are neighbors if *a* and *a*′ are neighbors in *G*, or *b* and *b*′ are neighbors in *H* (or both).

<figure>
<img src="../figures/fig34-5.svg" width="680" alt="A ring of 5 and its product with itself. Independent: (0,0), (0,2), (2,0), (2,2).">
<figcaption><b>Figure 34.5</b> The product of a ring of five vertices with itself. In the ring, at most two vertices are independent, for example 0 and 2. In the product, the four pairs (0, 0), (0, 2), (2, 0), (2, 2) are independent (dark). The light squares are the neighbors of (0, 0): the row or the column belongs to a neighbor of 0.</figcaption>
</figure>

<div class="thm" id="thm-34-8" data-status="proved" data-uses="34.5 34.6">

**Theorem 34.8 (independent sets).** (a) *α*(*G* × *H*) = *α*(*G*) × *α*(*H*).

(b) Let *c* ≥ 1. If there is a program with the factor *c* for the largest independent set, then P = NP.

</div>
<div class="proof">

1. *(a), at least.* Let *A* be a largest independent set of *G*, and *B* one of *H*. Take all pairs (*a*, *b*) with *a* ∈ *A* and *b* ∈ *B*. For two of these pairs, *a* and *a*′ are not neighbors, and *b* and *b*′ are not neighbors. So the pairs are not neighbors. There are *α*(*G*) × *α*(*H*) of them.
2. *At most.* Let *S* be an independent set of the product. Let *A* be the set of all *a* that stand in the first place of some pair of *S*. Two different vertices of *A* are not neighbors in *G*, because otherwise their pairs would be neighbors. So |*A*| ≤ *α*(*G*).
3. Fix one *a* ∈ *A*. Let *b* and *b*′ be different, and let (*a*, *b*) and (*a*, *b*′) both be in *S*. Then *b* and *b*′ are not neighbors in *H*. So for each *a*, there are at most *α*(*H*) pairs in *S*. Together, |*S*| ≤ *α*(*G*) × *α*(*H*).
4. *(b)* We may suppose that *c* is a whole number, because a program with the factor *c* also has each larger factor. Take *ε* from Theorem 34.6. Choose a number *k* such that $`(1 - \varepsilon)^k \lt 1/c`$. It depends only on *ε* and *c*, not on the input.
5. From a word *w*, make the 3-formula of Theorem 34.6 with *m* clauses, then the graph *G* with 3*m* vertices, and then the product of *k* copies of *G*. It has $`(3m)^k`$ vertices. Because *k* is a constant, this is a polynomial, and the translation is fast. Let $`B = m^k`$.
6. If *w* ∈ SAT, then *α*(*G*) = *m*, and by (a), used *k* − 1 times, the product has an independent set with $`m^k = B`$ vertices. If *w* ∉ SAT, the largest one has at most $`((1-\varepsilon)m)^k \lt B/c`$ vertices. This is a gap as in Theorem 34.5(b).

</div>

So for independent sets, *no* constant factor is possible, not even a million, unless P = NP. (With stronger tools, one can prove much more: for *n* vertices, not even the factor $`n^{1-\delta}`$ is possible, for each *δ* > 0. The first theorem of this strength is by Håstad, with a stronger assumption than P ≠ NP. David Zuckerman proved this form [6]. The whole trivial solution, "take one vertex", has the factor *n*.)

### And back to covers

A set is independent if and only if the rest is a vertex cover. So the best independent set and the best cover are two sides of one thing. For covers, we have a program with the factor 2. For independent sets, there is no program with any constant factor, unless P = NP. How can this be?

The factor does not survive the change of sides. Let a graph have 1,000 vertices, a smallest cover with 500, and so a largest independent set with 500. A cover with 998 vertices has a factor below 2. The rest has *two* vertices, and the factor for the independent set is 250.

For the cover, the gap of the graph *G* gives a small constant.

<div class="thm" id="thm-34-9" data-status="proved" data-uses="34.5 34.6">

**Theorem 34.9 (vertex cover, the other side).** Let *ε* be the constant of Theorem 34.6. If there is a program with a factor *c* < 1 + *ε*/2 for the smallest vertex cover, then P = NP.

</div>
<div class="proof">

1. Translate a word *w* into the 3-formula and then into the graph *G* with 3*m* vertices, as above. The smallest cover has 3*m* − *α*(*G*) vertices.
2. If *w* ∈ SAT, this is 3*m* − *m* = 2*m*. Let *B* = 2*m*.
3. If *w* ∉ SAT, it is at least 3*m* − (1 − *ε*)*m* = (2 + *ε*)*m* = (1 + *ε*/2)*B*. Take a rational number *c*′ with *c* ≤ *c*′ < 1 + *ε*/2. The program also has the factor *c*′. Use Theorem 34.5(a) with *c*′.

</div>

### Check yourself

1. Let *ε* = 0.1. How many copies *k* do we need to exclude the factor 2 for independent sets? How many vertices does the product have for *m* = 1,000?
2. Draw the product of the graph with two vertices and one edge with itself. What is *α*?
3. CLIQUE and INDEPENDENT SET are the same problem in different clothes (Section 21.2). Does Theorem 34.8(b) hold for the largest clique?

<details><summary>Answers</summary>

1. $`0.9^6 \approx 0.531`$ and $`0.9^7 \approx 0.478`$. So *k* = 7, and the product has $`3000^7 \approx 2 \times 10^{24}`$ vertices. This is polynomial, and completely useless as a program. But nobody wants to run it. It is a proof.
2. Four pairs, and each two of them are neighbors: (0, 0) and (0, 1) by the second place, (0, 0) and (1, 1) by both, and so on. So *α* = 1 = 1 × 1.
3. Yes. Exchange edges and missing edges. The cliques of one graph are the independent sets of the other, with the same sizes. So the factor does not change.

</details>

## 34.5 What is known

<figure>
<img src="../figures/fig34-6.svg" width="680" alt="Factors. MAX-3SAT: 8/7 and 8/7. MAX-CUT: 17/16 and 1.138. Metric TSP: 123/122 and 1.5. Vertex cover: 1.41 and 2. Independent set and TSP with any distances: no constant.">
<figcaption><b>Figure 34.6</b> Factors for some problems. Open bar: impossible, unless P = NP (published proofs). Colored bar: reached by a program. Between them is the open area. For MAX-3SAT, there is none.</figcaption>
</figure>

Some details to the picture:

- **MAX-3SAT.** 8/7 on both sides (Theorems 34.3 and 34.7).
- **Vertex cover.** The simple method has the factor 2, and in more than 40 years, nobody has found a program with a fixed factor below 2. Factors below √2 ≈ 1.41 are impossible, unless P = NP. Subhash Khot, Dor Minzer, and Muli Safra showed in 2017 how this follows from a statement about graphs [26], and proved the statement in 2018 [7].
- **MAX-CUT**: divide the vertices of a graph into two groups such that as many edges as possible go from one group to the other. Michel Goemans and David Williamson found a program with a factor of about 1.138 (1/0.878) in 1995. It solves a geometric problem first, and then cuts the space with a random plane [8]. Factors below 17/16 are impossible, unless P = NP [5].
- **Metric TSP**: the direct way is never longer than a way over a third city. Then the method of Nicos Christofides from 1976, which was also found by Anatoliy Serdyukov, has the factor 3/2. In 2021, Anna Karlin, Nathan Klein, and Shayan Oveis Gharan proved that a program with coins reaches 3/2 − *ε* for some *ε* > $`10^{-36}`$ [9]. This is a tiny step, but it was the first one in more than 40 years. Factors below 123/122 are impossible, unless P = NP [10].

**The unique games conjecture.** In 2002, Subhash Khot proposed one conjecture that would close many of these open areas at once [11]. He stated it with games. We use an equivalent form with simple equations [13].

<div class="thm" id="thm-34-10" data-status="conjecture" data-uses="34.5">

**Conjecture 34.10 (unique games).** For each *δ* > 0 there is a prime *p* such that the following is NP-hard. Given is a list of equations of the form $`x_i - x_j \equiv b`$ (mod *p*), and we know that one of two cases holds: some choice of the variables makes at least the part 1 − *δ* of the equations true, or each choice makes at most the part *δ* true. Which case is it?

</div>

("NP-hard" means here: there is a gap translation from SAT, as in Theorem 34.5.) If the conjecture is true, then the factor 2 for vertex cover is the best possible one [12], and so is the factor of Goemans and Williamson for MAX-CUT [13], unless P = NP.

For 24 years, the experts did not even agree on whether it is true. Then, on October 6, 2026, the company OpenAI published several hundred mathematical papers that were written by an AI model. One of them claims a proof of the conjecture, together with a version that the proof checker Lean accepts [14]. (Section 2.7 explains what such a checker does.) Another one claims that coloring a graph with any fixed number of colors is NP-hard, even if we know that three colors are enough. The same statement is in a paper by Yumou Fei, Dor Minzer, and Shuo Wang from the same autumn, which was written by people [25]. Dana Moshkovitz studied the proof of the conjecture with Khot, Håstad, Minzer, and others, and explained it in a public talk and a report in November 2026 [15]. When we wrote this, in December 2026, we did not find that these proofs had been through the usual review by a journal. So we call unique games a conjecture *with an announced proof*, and nothing in this book depends on it. Please look for the present state.

### Check yourself

1. The equations of the conjecture: why is it easy to decide whether *all* of them can be true together?
2. For which *δ* are the two cases of the conjecture really different?

<details><summary>Answers</summary>

1. Choose any value for one variable. Each equation with this variable determines the value of the other one, and so on. (This is where the name "unique" comes from.) Either everything fits, or there is a contradiction. Another first value only moves all values of this connected part by the same amount, so it does not help. Repeat this for each connected part. The difficulty begins when a few equations are wrong, and we do not know which ones.
2. For *δ* < 1/2, no list of equations can be in both cases.

</details>

## 34.6 The second face: proofs that are checked in a few places

A referee gets a proof with 300 pages. Can the referee open the proof at three random places, read one letter at each place, and decide? For an ordinary proof, this is hopeless: one wrong line hides among thousands of good ones. But what if the author must write the proof in a special form?

<div class="thm" id="thm-34-11" data-status="definition" data-uses="">

**Definition 34.11 (verifier with few questions).** A language *L* has a **verifier with few questions** if there are constants *c* and *q*, and a program *V* with polynomial time, as follows.

*V* gets a word *w* of length *n*, and it tosses exactly *c* × (log *n* + 1) coins at the beginning. It may ignore some of them. (Here, log *n* means the number of binary digits of *n*.) There is also a word *π* of zeros and ones, the **proof**. *V* does not get it as an input. It may ask at most *q* questions of the form "what is the bit number *i* of *π*?". The questions may depend on *w*, on the coins, and on the answers before. (If *π* has no bit number *i*, the answer is 0.) At the end, *V* accepts or rejects.

(a) If *w* ∈ *L*, there is a proof *π* such that *V* accepts for all lists of coins.

(b) If *w* ∉ *L*, then for each word *π*, *V* accepts with a probability of at most 1/2.

</div>

(If you have read Chapter 32, compare this with interactive proofs. There, somebody answers who hears the questions one after the other, and could adapt a lie to them.) Here, the proof is written down first and cannot change. The price is that the author must write down the answers to *all* possible questions.

With few questions and few coins, the verifier cannot decide more than NP.

<div class="thm" id="thm-34-12" data-status="proved" data-uses="20.1 34.11">

**Theorem 34.12.** If *L* has a verifier with few questions, then *L* ∈ NP.

</div>
<div class="proof">

1. For a word of length *n* ≥ 1, there are exactly $`R = 2^{c(\log n + 1)}`$ lists of coins, and all have the same probability. Because $`2^{\log n}`$ ≤ 2*n*, *R* is at most $`(4n)^c`$, a polynomial. (For the empty word, a fixed table says the answer.)
2. For one list of coins, the first question is fixed. Each answer has two possibilities, and leads to at most two second questions, and so on. So there are at most $`1 + 2 + \dots + 2^{q-1} = 2^q - 1`$ numbers *i* that *V* could ask for with this list. We call this number *Q*.
3. The certificate is a table with bits for at most *RQ* numbers *i*. Its length is at most a polynomial. The check runs *V* for all lists of coins, and takes the answers from the table. (A number that is missing has the bit 0. A table with two different bits for the same number is refused.) It says yes if *V* accepts each time.
4. If *w* ∈ *L*, the bits of a good proof *π* are such a table. If *w* ∉ *L*, each table describes a word *π*, and *V* rejects for at least half of the lists.

</div>

The surprise is the other direction: *every* language in NP has such a verifier. A constant number of bits is enough, for proofs of any length. And this is the same theorem as the one about gaps.

<div class="thm" id="thm-34-13" data-status="proved" data-uses="20.9 20.10 34.11 34.12">

**Theorem 34.13 (two faces).** These two statements are equivalent.

(a) *Gap.* There is a constant *ε* > 0 and a fast translation of SAT into 3-formulas as in Theorem 34.6.

(b) *Proof.* Each language in NP has a verifier with few questions.

</div>
<div class="proof">

*Idea.* From (a) to (b): the proof is the list of values for the variables, and the verifier looks at one random clause. From (b) to (a): each list of coins becomes a few clauses that say "with these coins, the verifier accepts".

1. *From (a) to (b).* Let *L* be in NP. The verifier translates *w* first into a formula and then into the 3-formula of (a), with *m* clauses. This needs no coins. The proof *π* gives one bit for each variable.
2. Let *k* be the number of binary digits of *m*, so $`m \le 2^k \le 2m`$. The verifier tosses *k* coins. They give a number *i* from 0 to $`2^k - 1`$. It takes the clause with the number *i* mod *m*. (We number the clauses 0, ..., *m* − 1.) Each clause is chosen with a probability of at least $`2^{-k} \ge 1/(2m)`$. The verifier asks for the three bits, and accepts if the clause is true.
3. If *w* ∈ *L*, the 3-formula is satisfiable. With such values as *π*, the verifier accepts always.
4. If *w* ∉ *L*, then for each *π*, at least *εm* clauses are false. So the verifier rejects with a probability of at least *εm*/(2*m*) = *ε*/2. Repeat this *t* times with new coins, and accept if each round accepts. The probability of accepting is at most $`(1 - \varepsilon/2)^t`$. Choose the constant *t* such that this is at most 1/2.
5. There are 3*t* questions and *tk* coins. Because *m* is at most a polynomial in *n*, *k* is at most a constant times log *n* + 1. Toss some more coins and ignore them, until the number has the form of Definition 34.11.
6. *From (b) to (a).* Take the verifier *V* for SAT. We may suppose that it asks at least one question for each list of coins. (Otherwise, let it ask for one bit and ignore the answer.) Let *w* be a word of length *n* ≥ 1. We go through all *R* lists of coins, as in the proof of Theorem 34.12. For each bit number *i* that *V* could ask for with some list, there is a variable $`x_i`$. (*x*ᵢ = 1 means: this bit of *π* is 1.) The numbers *i* can be very large. So we give the variables new numbers, from 1 on.
7. Fix one list of coins. Whether *V* accepts depends on at most *Q* of these variables. Go through all their values, at most $`2^Q`$ combinations, and run *V*. For each combination for which *V* rejects, write one clause with at least one literal that says "not exactly this combination". (To forbid *x* = 1, *y* = 0, *z* = 1, write ¬*x* ∨ *y* ∨ ¬*z*.) So all clauses of this list of coins are true if and only if *V* accepts.
8. *Exactly three literals.* Cut a clause with more than three literals into a chain with new variables, as in Theorem 20.10. Fill up a shorter one with one or two new variables, in all sign patterns: *x* ∨ *y* becomes (*x* ∨ *y* ∨ *u*) ∧ (*x* ∨ *y* ∨ ¬*u*). In both cases: if the old clause is true, one can choose the new variables such that all new clauses are true. If it is false, at least one new clause is false, for each choice. One old clause gives at most 4*Q* new ones.
9. So each list of coins gives at most $`M = 4Q \times 2^Q`$ clauses. This is a constant. The whole 3-formula has *m* ≤ *RM* clauses, and it can be written in polynomial time. (If there is no clause at all, *V* always accepts, so *w* ∈ SAT. Then write one fixed clause. The empty word is translated with a fixed table: a satisfiable 3-formula if it is in SAT, and otherwise the one with all eight sign patterns of three variables. There, each choice makes 1 of 8 clauses false, and *ε* will be smaller than 1/8.)
10. If *w* ∈ SAT, take the values from a good proof *π*. All clauses can be made true.
11. If *w* ∉ SAT, take any values for all variables. The values of the $`x_i`$ describe a word *π*. For at least *R*/2 lists of coins, *V* rejects *π*, and so at least one clause of this list is false. Together, at least *R*/2 ≥ *m*/(2*M*) clauses are false. So (a) is true with *ε* = 1/(2*M*).

</div>

<figure>
<img src="../figures/fig34-7.svg" width="680" alt="Eight clauses with all sign patterns, and the proof 101. Clause by clause: true, true, true, true, true, false, true, true">
<figcaption><b>Figure 34.7</b> The two faces. The values of the variables are the bits of the proof. A clause is a small check of the verifier. "Many clauses are false" means the same as "many lists of coins find a mistake".</figcaption>
</figure>

By Theorem 34.6, statement (a) is true. So (b) is true, too. This is why the theorem is called the **PCP theorem**: PCP stands for *probabilistically checkable proof*, a proof that can be checked with coins. (In Chapter 15, the same letters stood for Post's correspondence problem. The two have nothing to do with each other.) Together with Theorem 34.12, (b) is usually written as NP = PCP(log *n*, 1): at most a constant times log *n* coins, and a constant number of questions.

Think about what this says. Take any proof of a mathematical theorem, written so that a computer can check it. "This statement has a proof with at most *n* letters" is a question in NP, if *n* is written with *n* signs. So there is another way to write such proofs, only polynomially longer. If the statement has no proof of this length, then a reader who looks at a few random bits finds a mistake with a probability of at least 1/2. With ten times as many questions, the probability is above 99.9%. The number of bits does not depend on the length of the proof.

### Check yourself

1. In step 4, let *ε* = 0.02. How many rounds are necessary?
2. A verifier always asks for exactly three bits, and the three places depend only on the coins and on *w*. Which *ε* do we get in the direction from (b) to (a)?
3. In Definition 34.11, what happens if we allow a polynomial number of questions?

<details><summary>Answers</summary>

1. We need $`0.99^t`$ ≤ 1/2. $`0.99^{68} \approx 0.505`$ and $`0.99^{69} \approx 0.4998`$. So 69 rounds, with 207 questions.
2. At most 8 combinations, so at most 8 clauses with exactly three literals for each list. (If two of the places are equal, fill up.) At least one of them is false for half of the lists. So *ε* = 1/16.
3. Then the PCP theorem would be easy: the verifier reads the whole certificate and needs no coins. The interesting part is that a *constant* number is enough.

</details>

## From idea to use

**The idea.** One of the first proofs of a factor is by Ronald Graham, in a paper from 1966 about computers with several processors [16]. He showed: if each processor simply takes the next task on the list when it is free, then with *p* processors, the total time is at most 2 − 1/*p* times the best one. In 1974, David Johnson studied such factors systematically, for several NP-complete problems. The method with 7/8 is a special case of one of his [17]. The hard side stayed almost empty for a long time. In 1991, Uriel Feige, Shafi Goldwasser, László Lovász, Shmuel Safra, and Mario Szegedy connected interactive proofs with the size of cliques [18]. One year later came the PCP theorem.

**A promise, and a variant without it.** The method *k-means* divides points into *k* groups. It is one of the most used programs in data analysis. It begins with *k* centers, and the result depends on them. In 2007, David Arthur and Sergei Vassilvitskii described a simple way to choose them with coins, *k-means++*, and proved that the expected cost is at most 8(ln *k* + 2) times the best cost [19]. In the Python library scikit-learn, this kind of beginning is the default. But its documentation says that it uses a variant that tries several candidates in each step [20]. In practice, this is often better. The promise that is proved for the variant is weaker [24]. This happens often: the theorem is about the simple method, and the program contains an improved one.

**A gap that is measured.** Many large planning problems in practice are given to solvers for *integer programs*: linear conditions with variables that must be whole numbers. Such a solver works from both sides. It has a best solution so far, and a bound that no solution can beat. The user sees the difference in percent and stops when it is small enough, for example at 1%. This is the idea of step 3 in Theorem 34.2, but the bound is calculated for *this* input. In practice, this is often much more useful than a factor for all inputs.

**What the limits are good for.** If your problem contains independent sets of general graphs, you can stop looking for a method with a constant factor for all inputs, and use what you know about *your* graphs. If the limit is 8/7, and your method is as good, you can stop improving the guarantee.

**What is not used.** Nobody runs a translation of the PCP theorem to solve a problem or to check a proof. The factor in the length and the constants were enormous in the first proofs. They have become much smaller, but we know of no product that uses such a construction directly. The proof systems of Chapter 32 use a mixture of the ideas of this chapter and of conversations. Many guarantees in papers are not used either: a program with the factor 1.5 may be slower and worse on real inputs than a simple search without any guarantee.

## Summary

- A program has the factor *c* if its result is never worse than *c* times the best, for each input. To prove it, compare with a simple bound for the best value.
- Vertex cover has the factor 2. MAX-3SAT has the factor 8/7, by coins, and also without coins.
- A gap translation separates the cases yes and no by a factor. Then approximation is as hard as deciding.
- TSP with arbitrary distances has no constant factor, unless P = NP.
- The PCP theorem gives a gap for 3-formulas. Håstad's theorem makes it best possible: 7/8.
- For independent sets, products of graphs make each gap larger. So no constant factor is possible, unless P = NP.
- The PCP theorem also says: each language in NP has proofs that can be checked by reading a constant number of bits. Both forms are equivalent.

The proofs in this chapter follow the usual ways of the field. You find versions of them in the textbooks [21] and [22]. The chapter leaves out the many methods for good approximations (linear programs, rounding, schemes that come as near to 1 as one likes, see [21]), the proof of the PCP theorem, and Fourier methods, which are behind Theorem 34.7 (see [22]).

## Lab 34: Factors and gaps

**Goal.** Write two methods with a guarantee, and three translations that keep or make a gap. **Time:** about 4 hours. You can stop after each part. **Files:** [lab-34.zip](https://leorium.com/toc/downloads/lab-34.zip). Unpack it, and open a terminal in its folder.

```bash
sh run.sh
```

**Part 1. Predictions (10 minutes).** Fill in `predict.h`.

**Part 2. Cover (30 minutes).** Write `cover`, as in Theorem 34.2. The test compares your result with a smallest cover. Two of the large graphs are built against another idea: "always take the vertex with the most neighbors".

**Part 3. Seven eighths (60 minutes).** Write `satisfy`, without coins. *Hint:* you do not need the whole expected number. Only the clauses with the next variable change it.

**Part 4. The gap of TSP (30 minutes).** Write `tour`. Here, the path may begin and end at any vertices. So where should the new city be near?

**Part 5. Independent sets (45 minutes).** Write `literals` and `product`.

**Part 6. From a verifier to clauses (60 minutes).** Write `clauses`: steps 7 and 8 of the proof of Theorem 34.13, for one list of coins.

After the tests, this command prints the table of Section 34.1 with your own `satisfy`:

```bash
build/play
```

**Questions to answer afterward.** (a) What does "take the vertex with the most neighbors, again and again" do on the graphs of the test? (b) In the table, the solution makes all 40 clauses of the first formula true. Is this a guarantee for formulas with 40 clauses? (c) In `clauses`, one could use the same two filling variables for all lists of coins. Why does this do no harm?

<details><summary>Solution and answers (open after trying)</summary>

```c
void cover(const Graph *g, int *in) {
    for (int a = 0; a < g->n; a++) in[a] = 0;
    for (int a = 0; a < g->n; a++) for (int b = a + 1; b < g->n; b++)
        if (edge(g, a, b) && !in[a] && !in[b]) in[a] = in[b] = 1;      /* an edge that is not covered: take both ends */
}
```

```c
void satisfy(const Formula *f, int *value) {
    for (int v = 0; v <= f->vars; v++) value[v] = -1;                  /* -1: not chosen yet */
    for (int v = 1; v <= f->vars; v++) {
        int gain = 0;                                                  /* 8 * (expected number for v = 1, minus the one for v = 0) */
        for (int i = 0; i < f->clauses; i++) {
            int sign = 0, open = 0, done = 0;
            for (int j = 0; j < 3; j++) {
                const int l = f->c[i].lit[j], w = abs(l);
                if (w == v) sign = l > 0 ? 1 : -1;
                else if (value[w] < 0) open++;
                else if (value[w] == (l > 0)) done = 1;
            }
            if (sign && !done) gain += sign * (8 >> open);             /* the clause depends on v only if all others are false: probability 1 / 2^open */
        }
        value[v] = gain >= 0;
    }
}
```

```c
int tour(const Graph *g, int c, int *dist) {
    const int n = g->n, B = n + 1;
    for (int a = 0; a <= n; a++) for (int b = 0; b <= n; b++)          /* city n is the new one: it is near to all others */
        dist[a * (n + 1) + b] = a == b ? 0 : a == n || b == n || edge(g, a, b) ? 1 : c * B + 1;
    return B;
}
```

```c
Graph literals(const Formula *f) {
    Graph g = graph(3 * f->clauses);
    for (int a = 0; a < g.n; a++) for (int b = a + 1; b < g.n; b++)
        if (a / 3 == b / 3 || f->c[a / 3].lit[a % 3] == -f->c[b / 3].lit[b % 3]) join(&g, a, b);
    return g;
}
Graph product(const Graph *g, const Graph *h) {
    Graph p = graph(g->n * h->n);
    for (int x = 0; x < p.n; x++) for (int y = x + 1; y < p.n; y++)
        if (edge(g, x / h->n, y / h->n) || edge(h, x % h->n, y % h->n)) join(&p, x, y);
    return p;
}
```

```c
void clauses(Formula *f, int q, const int *var, unsigned table) {
    int y = 0, z = 0;                                                  /* new variables that fill up short clauses */
    if (q < 3) y = variable(f);
    if (q < 2) z = variable(f);
    for (int k = 0; k < 1 << q; k++) if (!(table >> k & 1)) {
        int l[4]; for (int i = 0; i < q; i++) l[i] = k >> i & 1 ? -var[i] : var[i];     /* "at least one bit is not as in k" */
        if (q == 1) { clause(f, l[0], y, z); clause(f, l[0], y, -z); clause(f, l[0], -y, z); clause(f, l[0], -y, -z); }
        if (q == 2) { clause(f, l[0], l[1], y); clause(f, l[0], l[1], -y); }
        if (q == 3) clause(f, l[0], l[1], l[2]);
        if (q == 4) { const int m = variable(f); clause(f, l[0], l[1], m); clause(f, -m, l[2], l[3]); }
    }
}
```

The predictions are 10, 5, 0 (question 2 of Section 34.1), and 9.

(a) The graph has 360 vertices on one side, which cover everything. On the other side, there are 360/*d* vertices with *d* neighbors, for *d* = 1, ..., 6. At the beginning, the vertices with *d* = 6 have as many neighbors as any other. After them, the ones with *d* = 5 do, and so on. So the method can take the whole other side: 360 + 180 + 120 + 90 + 72 + 60 = 882 vertices. This is more than twice 360. With more groups, it becomes worse than each constant factor. (b) No. The guarantee is only 35. (c) If the old clause is true, each value of the filling variables is fine. If it is false, one of the sign patterns is false for each value. So nobody needs to choose them in a special way.

</details>

## Quiz 34

Allow 2 hours, on paper. Questions 1, 2, 4, 5, 8, and 9 are standard exercises in this field. You find similar ones in [21] and [22].

1. *Find the mistake.* "Vertex cover has a program with the factor 2. The rest of a cover is an independent set. So we also have a program with the factor 2 for independent sets, and with Theorem 34.8, P = NP."
2. MAX-CUT: show that each graph with *e* edges has a cut with at least *e*/2 edges, and that a program without coins finds one in polynomial time. Which factor is this?
3. True, false, or unknown? (a) There is a polynomial-time program for MAX-3SAT with the factor 1.2. (b) There is one with the factor 1.1. (c) If P = NP, there is one with the factor 1. (d) No NP-hard minimum problem has a program with the factor 1.01.
4. Now each clause has exactly *k* literals with different variables. Which part of the clauses can one always make true? For which *k* is this at least 99%?
5. In a formula, each clause has one, two, or three literals (with different variables). Which part of the clauses can one always make true? Show with an example that no better promise is possible for all such formulas.
6. In the proof of Theorem 34.4, replace the large distance by 2, as in Chapter 21. For which factors *c* do we still get a gap?
7. Do the first two steps of Theorem 34.3 for the formula (*x* ∨ *y* ∨ *z*) ∧ (*x* ∨ *y* ∨ ¬*z*) ∧ (¬*x* ∨ *y* ∨ *z*) ∧ (*x* ∨ ¬*y* ∨ *z*), in the order *x*, *y*. Give all expected numbers.
8. BIN PACKING: given are objects with sizes (whole numbers) and boxes of size *s*. Put all objects into as few boxes as possible. Show that no program has a factor *c* < 3/2, unless P = NP. (*Hint:* PARTITION from Chapter 21.)
9. A verifier as in Definition 34.11 asks *no* questions. Which languages have such a verifier?
10. A verifier with few questions reads only *two* bits. Both places depend only on *w* and on the coins, not on the first answer. As in Definition 34.11, a good proof is accepted for all coins. Show that its language is in P. (*Hint:* 2-SAT.)
11. A verifier with few questions uses *q* questions and accepts words outside of *L* with a probability of at most 1/2. We want at most 1/1000. How many questions and coins are enough?
12. Let *ε* = 1/16 in Theorem 34.6. Find the smallest *k* for which the proof of Theorem 34.8 excludes the factor 2, and the one for the factor 1,000.

<details><summary>Answers</summary>

1. The factor is not kept. A cover that is twice as large as the best can leave nearly nothing: with 1,000 vertices and a smallest cover of 500, a cover with 998 vertices is allowed, and only two vertices are left instead of 500.
2. Toss a coin for each vertex. An edge has its ends in different groups with the probability 1/2, so the expected number is *e*/2. Without coins: choose the group of one vertex after the other. Take the group in which it has more edges to vertices that are already in the *other* group. (This is the choice with the larger expected number: an edge with an open end counts 1/2 in both cases.) Because opt ≤ *e*, the factor is 2.
3. (a) True: 8/7 ≈ 1.143 is smaller than 1.2. (b) Unknown: it is true if and only if P = NP. (If P ≠ NP, Theorem 34.7 excludes it, because 1.1 < 8/7.) (c) True: with P = NP, one can find the best value by asking "are *k* clauses possible?", and then fix one variable after the other. (d) False. For some NP-hard problems, one can come as near to 1 as one likes, for example for the best filling of one bag (KNAPSACK, Oscar Ibarra and Chul Kim, 1975 [23]). It is usually stated as a maximum problem. A minimum problem of this kind is scheduling on two machines.
4. A clause is false with the probability $`2^{-k}`$. So $`1 - 2^{-k}`$ of the clauses, by the method of Theorem 34.3. This is at least 0.99 for *k* ≥ 7, because $`2^{-7} \approx 0.0078`$.
5. A clause with one literal is true with the probability 1/2, and longer ones with more. So at least 1/2 of the clauses. The formula (*x*) ∧ (¬*x*) shows that no better promise is possible.
6. If there is a path, opt = *v* + 1. If not, opt ≥ *v* + 2. So only for *c* < (*v* + 2)/(*v* + 1), which comes as near to 1 as you like. No fixed factor *c* > 1 is excluded.
7. At the beginning, 4 × 7/8 = 3.5. For *x* = 1: three clauses are true, and the third one has two open variables: 3 + 3/4 = 3.75. For *x* = 0: the third one is true, and three have two open variables: 1 + 9/4 = 3.25. Take *x* = 1. Then *y* = 1 gives 4, and *y* = 0 gives 3 + 1/2 = 3.5. Take *y* = 1. All four clauses are true, for each *z*.
8. Let the numbers have the sum 2*s*. (If the sum is odd, the answer is no. If one number is larger than *s*, too.) Use boxes of size *s*. If there is a partition, two boxes are enough. If not, one needs at least three. So with *B* = 2, there is a gap for each *c* < 3/2, because 3 > 2*c*.
9. Exactly the languages in P. Without questions, the proof does not matter. The program can go through all lists of coins, because there are only polynomially many: if it accepts for all of them, *w* ∈ *L*, and otherwise not. And a language in P needs neither coins nor questions.
10. For each list of coins, write clauses with at most two literals that forbid the combinations for which the verifier rejects, as in step 7 of Theorem 34.13. There are polynomially many clauses. All of them can be true together if and only if some proof is accepted for all lists of coins, and this is so if and only if *w* ∈ *L*. So *L* is translated into 2-SAT, which is in P (Quiz 20, question 10).
11. Repeat the verifier ten times with new coins, and accept if it accepts each time: $`2^{-10} = 1/1024`$. This needs 10*q* questions and ten times as many coins.
12. $`(15/16)^{10} \approx 0.524`$ and $`(15/16)^{11} \approx 0.492`$, so *k* = 11. For 1/1000: $`(15/16)^{107} \approx 0.001002`$ and $`(15/16)^{108} \approx 0.00094`$, so *k* = 108.

If you missed question 2, 4, 5, or 7, reread Section 34.1; for 3, 6, and 8, 34.2 and 34.3; for 1 and 12, 34.4; and for 9, 10, and 11, 34.6.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| approximation | 近似 | factor (ratio) | 近似比 |
| optimization problem | 最佳化問題 | gap | 間隙 |
| conditional expectation | 條件期望值 | PCP theorem | PCP 定理 |
| probabilistically checkable proof | 機率可檢驗證明 | product of graphs | 圖的乘積 |
| maximum cut | 最大割 | unique games conjecture | 唯一賽局猜想 |

## References

1. Sartaj Sahni and Teofilo Gonzalez, "P-Complete Approximation Problems", *Journal of the ACM* 23(3), 1976, pp. 555–565. [doi:10.1145/321958.321975](https://doi.org/10.1145/321958.321975).
2. Sanjeev Arora and Shmuel Safra, "Probabilistic Checking of Proofs: A New Characterization of NP", *Journal of the ACM* 45(1), 1998, pp. 70–122. (First presented in 1992.) [doi:10.1145/273865.273901](https://doi.org/10.1145/273865.273901).
3. Sanjeev Arora, Carsten Lund, Rajeev Motwani, Madhu Sudan, and Mario Szegedy, "Proof Verification and the Hardness of Approximation Problems", *Journal of the ACM* 45(3), 1998, pp. 501–555. (First presented in 1992.) [doi:10.1145/278298.278306](https://doi.org/10.1145/278298.278306).
4. Irit Dinur, "The PCP Theorem by Gap Amplification", *Journal of the ACM* 54(3), 2007, article 12. [doi:10.1145/1236457.1236459](https://doi.org/10.1145/1236457.1236459).
5. Johan Håstad, "Some Optimal Inapproximability Results", *Journal of the ACM* 48(4), 2001, pp. 798–859. [doi:10.1145/502090.502098](https://doi.org/10.1145/502090.502098).
6. David Zuckerman, "Linear Degree Extractors and the Inapproximability of Max Clique and Chromatic Number", *Theory of Computing* 3, 2007, pp. 103–128. [doi:10.4086/toc.2007.v003a006](https://doi.org/10.4086/toc.2007.v003a006).
7. Subhash Khot, Dor Minzer, and Muli Safra, "Pseudorandom Sets in Grassmann Graph Have Near-Perfect Expansion", *FOCS* 2018, pp. 592–601. [doi:10.1109/FOCS.2018.00062](https://doi.org/10.1109/FOCS.2018.00062).
8. Michel X. Goemans and David P. Williamson, "Improved Approximation Algorithms for Maximum Cut and Satisfiability Problems Using Semidefinite Programming", *Journal of the ACM* 42(6), 1995, pp. 1115–1145. [doi:10.1145/227683.227684](https://doi.org/10.1145/227683.227684).
9. Anna R. Karlin, Nathan Klein, and Shayan Oveis Gharan, "A (Slightly) Improved Approximation Algorithm for Metric TSP", *STOC* 2021, pp. 32–45. [doi:10.1145/3406325.3451009](https://doi.org/10.1145/3406325.3451009).
10. Marek Karpinski, Michael Lampis, and Richard Schmied, "New Inapproximability Bounds for TSP", *Journal of Computer and System Sciences* 81(8), 2015, pp. 1665–1677. [doi:10.1016/j.jcss.2015.06.003](https://doi.org/10.1016/j.jcss.2015.06.003).
11. Subhash Khot, "On the Power of Unique 2-Prover 1-Round Games", *STOC* 2002, pp. 767–775. [doi:10.1145/509907.510017](https://doi.org/10.1145/509907.510017).
12. Subhash Khot and Oded Regev, "Vertex Cover Might Be Hard to Approximate to within 2 − ε", *Journal of Computer and System Sciences* 74(3), 2008, pp. 335–349. [doi:10.1016/j.jcss.2007.06.019](https://doi.org/10.1016/j.jcss.2007.06.019).
13. Subhash Khot, Guy Kindler, Elchanan Mossel, and Ryan O'Donnell, "Optimal Inapproximability Results for MAX-CUT and Other 2-Variable CSPs?", *SIAM Journal on Computing* 37(1), 2007, pp. 319–357. [doi:10.1137/S0097539705447372](https://doi.org/10.1137/S0097539705447372).
14. OpenAI, a collection of mathematical manuscripts written by an AI model, published on October 6, 2026. [github.com/openai/math](https://github.com/openai/math). The collection itself says that results without a formal proof may still have mistakes.
15. Scott Aaronson, "Talk by Dana Moshkovitz: The Unique Games Conjecture – Proved (!!?)", blog post, 2026. [scottaaronson.blog/?p=10232](https://scottaaronson.blog/?p=10232). The report is Dana Moshkovitz, "On the Proof of the Unique Games Conjecture", *Electronic Colloquium on Computational Complexity*, TR26-353, November 2026.
16. Ronald L. Graham, "Bounds for Certain Multiprocessing Anomalies", *Bell System Technical Journal* 45(9), 1966, pp. 1563–1581. [doi:10.1002/j.1538-7305.1966.tb01709.x](https://doi.org/10.1002/j.1538-7305.1966.tb01709.x).
17. David S. Johnson, "Approximation Algorithms for Combinatorial Problems", *Journal of Computer and System Sciences* 9(3), 1974, pp. 256–278. [doi:10.1016/S0022-0000(74)80044-9](https://doi.org/10.1016/S0022-0000%2874%2980044-9).
18. Uriel Feige, Shafi Goldwasser, László Lovász, Shmuel Safra, and Mario Szegedy, "Interactive Proofs and the Hardness of Approximating Cliques", *Journal of the ACM* 43(2), 1996, pp. 268–292. (First presented in 1991.) [doi:10.1145/226643.226652](https://doi.org/10.1145/226643.226652).
19. David Arthur and Sergei Vassilvitskii, "k-means++: The Advantages of Careful Seeding", *SODA* 2007, pp. 1027–1035.
20. scikit-learn, documentation of the class `KMeans`, parameter `init`. [scikit-learn.org](https://scikit-learn.org/stable/modules/generated/sklearn.cluster.KMeans.html). Read in December 2026.
21. Vijay V. Vazirani, *Approximation Algorithms*, Springer, 2001.
22. Sanjeev Arora and Boaz Barak, *Computational Complexity: A Modern Approach*, Cambridge University Press, 2009, Chapters 11 and 22.
23. Oscar H. Ibarra and Chul E. Kim, "Fast Approximation Algorithms for the Knapsack and Sum of Subset Problems", *Journal of the ACM* 22(4), 1975, pp. 463–468. [doi:10.1145/321906.321909](https://doi.org/10.1145/321906.321909).
24. Christoph Grunau, Ahmet Alper Özüdoğru, Václav Rozhoň, and Jakub Tětek, "A Nearly Tight Analysis of Greedy k-means++", 2022. [arXiv:2207.07949](https://arxiv.org/abs/2207.07949).
25. Yumou Fei, Dor Minzer, and Shuo Wang, "On the Hardness of 4-to-1 Games with Perfect Completeness", preprint, October 2026. [arXiv:2610.12378](https://arxiv.org/abs/2610.12378).
26. Subhash Khot, Dor Minzer, and Muli Safra, "On Independent Sets, 2-to-2 Games, and Grassmann Graphs", *STOC* 2017, pp. 576–589. [doi:10.1145/3055399.3055432](https://doi.org/10.1145/3055399.3055432).
27. P. Erdős and J. L. Selfridge, "On a Combinatorial Game", *Journal of Combinatorial Theory, Series A* 14(3), 1973, pp. 298–301. [doi:10.1016/0097-3165(73)90005-8](https://doi.org/10.1016/0097-3165%2873%2990005-8).
