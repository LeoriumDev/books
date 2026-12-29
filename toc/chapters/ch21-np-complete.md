# Chapter 21. NP-complete problems

At work, you get a task: "Write a program that finds the best plan. It must be fast, and the plan must really be the best." You try for two weeks. Every idea fails for some input. Are you not clever enough? Or is the task itself the problem?

This chapter gives you a way to find out. You take a problem that is known to be NP-complete, and you translate it into your task. If this works, then a fast and exact program for your task would also solve SAT, and all other problems in NP. So far, nobody has such a program. This does not finish your work, but it tells you to look for another kind of solution.

We translate eleven times. The problems come from graphs, routes, numbers, text patterns, and software packages. Each one is tested by a program of this chapter, on yes-inputs and on no-inputs.

By the end of the chapter you should be able to:

- prove that a problem is NP-complete, in a fixed order of steps;
- build small parts ("gadgets") that force a choice or check a clause;
- find the mistake in a wrong translation;
- see the difference between hard problems and their easy neighbors;
- say what to do when your own problem is NP-hard.

You need Chapters 19 and 20, and Section 7.4 about backreferences.

## 21.1 The recipe

To show that a problem *X* is NP-complete, do this:

1. **Show that *X* is in NP.** Say what the certificate is, and how one checks it.
2. **Choose a problem *K* that is known to be NP-complete.** Often 3-SAT is a good choice.
3. **Describe the translation** from *K* to *X*. Each input *w* of *K* becomes an input *f*(*w*) of *X*.
4. **Prove: if *w* is a yes-input, *f*(*w*) is a yes-input.** Usually, one takes a solution of *w* and builds a solution of *f*(*w*).
5. **Prove: if *f*(*w*) is a yes-input, *w* is a yes-input.** Here one takes *any* solution of *f*(*w*), also a strange one that you did not think of, and gets a solution of *w*.
6. **Say why the translation is fast.** Usually, a few loops write the result.

Then *X* is NP-hard by Theorem 20.7(b), and with step 1 it is NP-complete.

There are two classic mistakes. The first one is the wrong *direction*. A translation from *X* to 3-SAT is useful too, because it lets a SAT solver work for you. But it does not show that *X* is hard. The second one is to forget step 5. We will see wrong translations of this kind in the lab.

<figure>
<img src="../figures/fig21-1.svg" width="680" alt="From 3-SAT, arrows lead to CLIQUE, 3-COLORING, HAMILTON PATH, SUBSET-SUM, BACKREF, and INSTALL. From CLIQUE an arrow leads to INDEPENDENT SET, and from there to VERTEX COVER. From HAMILTON PATH one leads to the version without directions, and from there to TSP. From SUBSET-SUM one leads to PARTITION.">
<figcaption><b>Figure 21.1</b> The translations of this chapter. An arrow from <i>K</i> to <i>X</i> means <i>K</i> ≤ₚ <i>X</i>. So the hardness of 3-SAT flows along the arrows.</figcaption>
</figure>

In this chapter, a word that is not a correct input (for example, a formula with a missing bracket) counts as a no-input. A translation first checks this, and then writes some fixed no-input. For formulas, we also assume that there is at least one clause, that no clause is empty, and that the variables that appear have the numbers 1 to *n*. (Without clauses, a formula is true. With an empty clause, it is never true. In both cases, the translation writes a fixed input with the right answer. And it can give new numbers to the variables.) We do not mention this again.

### Check yourself

1. Somebody shows *X* ≤ₚ SAT and says: "So *X* is NP-complete." What is wrong?
2. A lazy translation writes the same yes-input for *every* word *w*. Which of the six steps fails?

<details><summary>Answers</summary>

1. The direction. Every problem in NP can be translated into SAT, also the easy ones. For the hardness, one needs SAT ≤ₚ *X*.
2. Step 5: *f*(*w*) is a yes-input also if *w* is a no-input. Step 4 is right.

</details>

## 21.2 Three problems with one idea

The translations in Sections 21.2 to 21.5 are classic. You find similar ones in the textbooks [10], [11], [12], and, for the sums, in [13].

In this section, a **graph** has vertices and edges without directions, and no edge from a vertex to itself. Two vertices with an edge between them are **neighbors**.

- **CLIQUE.** Given a graph and a number *k*: are there *k* vertices such that each two of them are neighbors?
- **INDEPENDENT SET.** Given a graph and a number *k*: are there *k* vertices such that no two of them are neighbors?
- **VERTEX COVER.** Given a graph and a number *k*: are there at most *k* vertices such that each edge has at least one of them as an end?

For example, the vertices are people, and an edge means "these two know each other". A clique is a group in which everybody knows everybody. If the vertices are exams, and an edge means "some student takes both", then an independent set is a group of exams that can take place at the same time. If the vertices are crossings and the edges are streets, a vertex cover is a set of places for cameras that see each street.

<div class="thm" id="thm-21-1" data-status="proved" data-uses="20.4 20.7 20.10">

**Theorem 21.1 (clique, independent set, vertex cover).** CLIQUE, INDEPENDENT SET, and VERTEX COVER are NP-complete.

</div>
<div class="proof">

1. All three are in NP. The certificate has one bit for each vertex, which says whether it is chosen. The check counts the chosen vertices, compares this number with *k*, and goes through all pairs or all edges.
2. *3-SAT ≤ₚ CLIQUE: the translation.* Let the formula have *m* clauses. For each literal in each clause, there is one vertex. (So a literal that appears in three clauses gives three vertices.) Two vertices are neighbors if they are in *different* clauses, and their literals are not opposite, that is, not *x* and ¬*x*. The number is *k* = *m*.
3. *If the formula is satisfiable, there is a clique.* Take values that make it true. In each clause, choose one literal that is true. These are *m* vertices from different clauses. Two true literals are never opposite. So each two of them are neighbors.
4. *If there is a clique with m vertices, the formula is satisfiable.* Vertices of the same clause are not neighbors. So the clique has exactly one vertex in each clause. No two of its literals are opposite. So one can make all of them true at the same time. (Variables that are not used get any value.) Then each clause has a true literal.
5. The graph has at most 3*m* vertices. A double loop writes the edges.
6. *CLIQUE ≤ₚ INDEPENDENT SET.* Keep the vertices and *k*. Remove all edges, and put edges exactly where there were none. A group of vertices is a clique in the old graph if and only if it is an independent set in the new graph.
7. *INDEPENDENT SET ≤ₚ VERTEX COVER.* Let the graph have *v* vertices. Keep the graph, and ask for a cover with at most *v* − *k* vertices. (If *k* > *v*, the answer is no; write a fixed no-input.) A set *S* is independent if and only if no edge has both ends in *S*. This is so if and only if each edge has at least one end in the rest, that is, if the rest is a cover. So there is an independent set with *k* vertices if and only if there is a cover with *v* − *k* vertices. And if there is a cover with fewer vertices, add any others.

</div>

<figure>
<img src="../figures/fig21-2.svg" width="680" alt="Six vertices in three boxes: x and y, not x and y, not y and z. The clique is y, y, z. There are 9 edges.">
<figcaption><b>Figure 21.2</b> The graph for (<i>x</i> ∨ <i>y</i>) ∧ (¬<i>x</i> ∨ <i>y</i>) ∧ (¬<i>y</i> ∨ <i>z</i>). Each box is a clause. There is no edge inside a box, and none between opposite literals. The colored triangle is a clique with three vertices: <i>x</i> does not matter, <i>y</i> and <i>z</i> are true.</figcaption>
</figure>

<figure>
<img src="../figures/fig21-3.svg" width="680" alt="The same six vertices three times. Left: vertices 0, 1, 2 form a triangle. Middle: the graph with the opposite edges, in which 0, 1, 2 are independent. Right: the same graph, in which 3, 4, 5 cover all edges.">
<figcaption><b>Figure 21.3</b> One group, three problems. Left: a clique with three vertices. Middle: the same vertices are independent in the graph with the other edges. Right: the remaining three vertices cover all edges of the middle graph.</figcaption>
</figure>

### Check yourself

1. Why must vertices of the same clause not be neighbors in step 2?
2. How many vertices and edges does the graph for the formula (*x*) ∧ (¬*x*) have? What is *k*?
3. For a *fixed* number *k* = 3, is CLIQUE in P?

<details><summary>Answers</summary>

1. Otherwise, a clique could take two literals from one clause and none from another one. Then step 4 fails.
2. Two vertices, no edge, and *k* = 2. There is no clique with two vertices, and the formula cannot be true.
3. Yes. With *v* vertices, there are fewer than *v*³ groups of three. Try all of them. For each fixed *k*, this gives a polynomial, but with *k* in the exponent. The problem is hard when *k* is a part of the input.

</details>

## 21.3 Three colors

**3-COLORING.** Given a graph: can one give each vertex one of three colors, such that neighbors always have different colors?

This is about conflicts. The vertices are radio stations, and the colors are frequencies. Or the vertices are variables in a program, and the colors are registers of the processor.

<div class="thm" id="thm-21-2" data-status="proved" data-uses="20.4 20.7 20.10">

**Theorem 21.2 (coloring).** 3-COLORING is NP-complete.

</div>
<div class="proof">

*Idea.* Three vertices fix the names of the colors: "true", "false", and "base". A gadget with three vertices calculates "or".

1. The problem is in NP: the certificate gives two bits for the color of each vertex.
2. *The names.* The graph contains three vertices T, F, and B, and each two of them are neighbors. So in each correct coloring, they have three different colors. We call these colors true, false, and base.
3. *The variables.* For each variable *x*, there are two vertices, *x* and ¬*x*. They are neighbors of each other and of B. So one of them is true, and the other one is false.
4. *The gadget.* Let *u* and *w* be two vertices that are neighbors of B, so each is true or false. We add three new vertices *p*, *q*, *o* and the edges *u*–*p*, *w*–*q*, *p*–*q*, *p*–*o*, *q*–*o*, and *o*–B. So *o* is true or false, too.
5. *If u and w are both false, then o is false.* *p* and *q* are not false, and they have different colors. So one of them is true, and the other one is base. *o* is a neighbor of both, so it is false. (And such a coloring exists: *p* true, *q* base, *o* false.)
6. *If u or w is true, then o can be true.* Let *u* be true. Color *p* false, *q* base, and *o* true. (*q* is base, so it differs from *w*.) If *u* is false and *w* is true, color *p* base, *q* false, and *o* true.
7. *The clauses.* For a clause with two literals, put the gadget on their vertices. For three literals, put a gadget on the first two, and then a second gadget on the result *o* and the third literal. For one literal, use its vertex itself as the result. Join the result of each clause to F and to B. So the result must be true.
8. *If the formula is satisfiable, there is a coloring.* Color the literals with their values. In each clause, some literal is true. By step 6, one can color its gadgets so that the result is true. (If the first gadget has two false literals, its result is false, and the third literal is true.)
9. *If there is a coloring, the formula is satisfiable.* Give each variable the value of its color (step 3). Suppose that all literals of some clause are false. By step 5, the result of each gadget is false. But the result of the clause must be true. This is a contradiction.
10. The graph has 3 vertices, two for each variable, and at most six for each clause.

</div>

<figure>
<img src="../figures/fig21-4.svg" width="680" alt="Two copies of the gadget. Left: u and w are false, p is true, q is base, o is false. Right: u is true, w is false, p is false, q is base, o is true.">
<figcaption><b>Figure 21.4</b> The gadget for "or". Letters show the colors: T for true, F for false, B for base. Left: both inputs are false, so <i>p</i> and <i>q</i> must be true and base, and only false is left for <i>o</i>. Right: one input is true, and <i>o</i> can be true.</figcaption>
</figure>

With *two* colors, the problem is easy. Color some vertex, then its neighbors must have the other color, then their neighbors, and so on. If some vertices have no color at the end, begin again with one of them. If this leads to a conflict, there is no coloring. So this is in P.

### Check yourself

1. In step 6, *o can* be true. Why is it not a problem that *o* could also be false in some coloring?
2. Is 4-COLORING NP-complete? Translate 3-COLORING into it.

<details><summary>Answers</summary>

1. For step 8, we need only one good coloring. For step 9, we use only the other direction: if all inputs are false, the result cannot be true.
2. Yes. It is in NP for the same reason. For the translation, add one new vertex that is a neighbor of all others. It uses up one color, so the rest must be colored with three.

</details>

## 21.4 Round trips

**HAMILTON PATH.** Given a directed graph and two different vertices *s* and *t*: is there a path from *s* to *t* that visits each vertex exactly once?

The name comes from William Rowan Hamilton, who invented a game about such paths in the 1850s. There is an old and easy neighbor: a walk that uses each *edge* exactly once. For this, one only has to check that all edges hang together, and to count the edges at each vertex. The idea goes back to Leonhard Euler in 1736. One word is different, and the easy problem becomes NP-complete.

<div class="thm" id="thm-21-3" data-status="proved" data-uses="20.4 20.7 20.10">

**Theorem 21.3 (Hamilton path).** HAMILTON PATH is NP-complete.

</div>
<div class="proof">

*Idea.* For each variable, there is a row of cells, and one can walk through it to the right or to the left. This is the choice "true" or "false". On the way, one can make a short visit to the clauses that become true.

1. The problem is in NP. The certificate is the list of the vertices in the order of the path.
2. *The rows.* Let the formula have the variables $`x_1, \ldots, x_n`$ and the clauses $`c_1, \ldots, c_m`$. There are *n* + 1 vertices $`u_0, \ldots, u_n`$, called **joints**, with *s* = $`u_0`$ and *t* = $`u_n`$. For each variable $`x_i`$, there is a row with 3*m* + 1 cells, with the numbers 0 to 3*m*. Neighboring cells in a row are joined in both directions. There are edges from the joint $`u_{i-1}`$ to both ends of row *i*, and from both ends of row *i* to the joint $`u_i`$.
3. *The clauses.* For each clause $`c_k`$, there is one vertex. In each row, the cells 3*k* − 2 and 3*k* − 1 belong to the clause $`c_k`$. The cells 0, 3, 6, ... are **separators**. If $`x_i`$ appears in $`c_k`$, there are the edges from cell 3*k* − 2 of row *i* to $`c_k`$, and from $`c_k`$ to cell 3*k* − 1. If ¬$`x_i`$ appears in $`c_k`$, there are the opposite ones: from cell 3*k* − 1 to $`c_k`$, and from $`c_k`$ to cell 3*k* − 2.
4. *If the formula is satisfiable, there is a path.* Take values that make it true. Go from $`u_0`$ through all rows to $`u_n`$. Go through row *i* to the right if $`x_i`$ is true, and to the left if it is false. This visits everything except the clauses. For each clause, choose one true literal. It belongs to some row *i*. If the literal is $`x_i`$, we go to the right there, and on the way from cell 3*k* − 2 to cell 3*k* − 1, we can visit $`c_k`$. If it is ¬$`x_i`$, we go to the left, and we can visit $`c_k`$ between cell 3*k* − 1 and cell 3*k* − 2.
5. *From a path to values.* Now let there be any path from *s* to *t* that visits each vertex exactly once. Let *p* be one of the two cells for $`c_k`$ in some row, and let *p*′ be the other one, its **partner**. We first show: if the path goes from *p* to $`c_k`$, then it goes next to *p*′. Suppose not. We look at the case *p* = 3*k* − 2, *p*′ = 3*k* − 1. (The other case is the mirror image.)
6. The path visits *p*′ at some other time. The beginning *s* and the end *t* are joints. So before and after each cell comes another vertex. Which edges can it use there? The edges at *p*′ lead only from and to *p*, the separator 3*k*, and perhaps $`c_k`$. After $`c_k`$ comes another vertex than *p*′, and before $`c_k`$ comes *p*. So $`c_k`$ is not before or after *p*′. After *p* comes $`c_k`$, so *p* is not before *p*′. So before *p*′ comes the separator 3*k*, and after it comes *p*.
7. Now look at the separator 3*k* − 3 on the other side of *p*. Before *p* comes *p*′, and after *p* comes $`c_k`$. So the path does not use the edges between this separator and *p*. If *k* > 1, the only other neighbor of the separator is the cell 3*k* − 4. The path cannot come from there and also go back there. This is a contradiction.
8. If *k* = 1, this separator is cell 0, the left end of the row. Its other edges are the one from $`u_{i-1}`$ and the one to $`u_i`$. So the path goes from $`u_{i-1}`$ to cell 0 and then to $`u_i`$. Now look at the right end, cell 3*m*. The path comes there from $`u_{i-1}`$ or from the cell 3*m* − 1. $`u_{i-1}`$ is not possible, because after it comes cell 0. So it comes from cell 3*m* − 1. After it, it must go to $`u_i`$, but before $`u_i`$ comes cell 0. This is a contradiction, too.
9. *The path without the visits.* So each visit to a clause is a short way from a cell to its partner, and we can replace it by the direct edge. We get a path from $`u_0`$ to $`u_n`$ that visits all joints and all cells, and uses only the edges of step 2. From $`u_{i-1}`$, it goes to one end of row *i*. From there, it must go through the whole row to the other end. For if it left the row before, it could never come back to the other cells: a row can be entered only from $`u_{i-1}`$.
10. Let $`x_i`$ be true if the path goes through row *i* to the right, and false otherwise. Each clause $`c_k`$ is visited, from a cell *p* to its partner. If *p* = 3*k* − 2 in row *i*, the path goes to the right there, and the edge from *p* to $`c_k`$ exists only because $`x_i`$ appears in $`c_k`$. So $`c_k`$ has a true literal. If *p* = 3*k* − 1, the path goes to the left, $`x_i`$ is false, and ¬$`x_i`$ appears in $`c_k`$. So the formula is true.
11. The graph has *n* + 1 + *n*(3*m* + 1) + *m* vertices. A few loops write it.

</div>

<figure>
<img src="../figures/fig21-5.svg" width="680" alt="Three joints, two rows with seven cells each, and two vertices for the clauses. The path goes through row x to the right with a visit to clause 1, and through row y to the right with a visit to clause 2.">
<figcaption><b>Figure 21.5</b> The graph for (<i>x</i> ∨ ¬<i>y</i>) ∧ (<i>y</i>), with two rows. Colored: a path through all vertices. It goes to the right in both rows, so <i>x</i> and <i>y</i> are true. It visits the first clause from row <i>x</i> and the second clause from row <i>y</i>. The gray squares are the separators.</figcaption>
</figure>

The separators look like a detail. But step 7 uses them, and without them this proof does not work. In step 5 of the recipe, one must think about paths that nobody wants.

**The traveling salesperson.** A person has to visit *v* cities, each exactly once, and come back to the first one. The input gives the distance between each two cities, a whole number ≥ 0, and a limit *B*. Is there a round trip with a length of at most *B*? This problem is called **TSP**.

<div class="thm" id="thm-21-4" data-status="proved" data-uses="20.7 21.3">

**Theorem 21.4 (no directions, and distances).** (a) HAMILTON PATH is NP-complete also for graphs *without* directions.

(b) TSP is NP-complete, even if all distances are 1 or 2.

</div>
<div class="proof">

1. Both are in NP. The certificate is the order of the vertices.
2. *(a)* We translate from the problem with directions. Each vertex *v* becomes three vertices $`v_{in}`$, $`v_{mid}`$, $`v_{out}`$, with edges $`v_{in}`$–$`v_{mid}`$ and $`v_{mid}`$–$`v_{out}`$. Each directed edge from *v* to *w* becomes the edge $`v_{out}`$–$`w_{in}`$. The new path must go from $`s_{in}`$ to $`t_{out}`$.
3. A path in the old graph gives a path in the new one: go through each group of three from in to out.
4. For the other direction, take a path from $`s_{in}`$ to $`t_{out}`$ through all vertices. We show that it goes through the groups one after the other, each in the order in, mid, out. It begins with $`s_{in}`$. Suppose that it has just come to some $`v_{in}`$, and that all groups before are complete. $`v_{mid}`$ is not an end of the path. So it has a vertex before it and one after it, and these must be its only two neighbors, $`v_{in}`$ and $`v_{out}`$. So $`v_{mid}`$ stands next to $`v_{in}`$ in the path, and because it was not visited before, it comes directly after it. Then comes $`v_{out}`$. The neighbors of $`v_{out}`$ are $`v_{mid}`$ and vertices $`w_{in}`$ for edges from *v* to *w*. So if the path goes on, it comes to such a $`w_{in}`$. The groups in this order are a path in the old graph.
5. *(b)* We translate from (a). Let the graph have *v* vertices. The cities are the vertices and one new city *h*. The distance between two vertices is 1 if they are neighbors, and 2 if not. The distance from *h* to *s* and to *t* is 1, and to all others 2. The limit is *B* = *v* + 1.
6. A path from *s* to *t* through all vertices becomes a round trip: *h*, then the path, then back to *h*. It has *v* + 1 steps of length 1.
7. A round trip has *v* + 1 steps, and each has a length of at least 1. If the sum is at most *v* + 1, each step has the length 1. So the cities before and after *h* are *s* and *t*. The rest is a path between them that uses only edges of the graph.
8. Both translations are fast: they need one pass over the edges, or over all pairs of vertices.

</div>

### Check yourself

1. In Theorem 21.4(a), what goes wrong if we use only two vertices, $`v_{in}`$ and $`v_{out}`$, for each vertex?
2. TSP asks: "is there a round trip with length at most *B*?" In practice, one wants the shortest trip. Suppose that a fast program answers the question. How do you find the *length* of the shortest trip quickly?

<details><summary>Answers</summary>

1. The path could go backward through a group. Take the graph with the edges from *s* to *a*, from *a* to *s*, and from *s* to *t*. There is no path from *s* to *t* that visits *a*. But the new graph has the path $`s_{in}, a_{out}, a_{in}, s_{out}, t_{in}, t_{out}`$. With the vertex $`s_{mid}`$, this is not possible: after $`s_{in}`$ must come $`s_{mid}`$.
2. Search with halving: ask for *B* in the middle between 0 and twice the sum of all distances, then for the middle of the half that remains, and so on. If this number has *d* binary digits, these are about *d* questions.

</details>

## 21.5 Numbers

SUBSET-SUM was our first example in Chapter 20: given numbers and a target, is there a group with exactly this sum? Numbers have no edges and no clauses. How can a sum check a formula? The trick is to use the *digits* as separate columns.

<div class="thm" id="thm-21-5" data-status="proved" data-uses="20.4 20.7 20.10">

**Theorem 21.5 (sums).** (a) SUBSET-SUM is NP-complete.

(b) PARTITION is NP-complete: given is a list of whole numbers ≥ 0. Can one divide it into two groups with the same sum?

</div>
<div class="proof">

1. Both are in NP. The certificate gives one bit for each number.
2. *(a) The translation.* Let the formula have the variables $`x_1, \ldots, x_n`$ and the clauses $`c_1, \ldots, c_m`$. All numbers have *n* + *m* decimal digits: one column for each variable and one column for each clause.
3. For each literal ($`x_i`$ and ¬$`x_i`$), there is one number. It has a 1 in the column of the variable $`x_i`$. In the column of each clause, it has the number of times that this literal appears there (usually 0 or 1). For each clause, there are two more numbers: one has a 1 in the column of this clause, and the other one has a 2. All other digits are 0. The target has a 1 in each column of a variable, and a 4 in each column of a clause.
4. *There is never a carry.* The sum of all digits in the column of a clause is at most 3 + 1 + 2 = 6, because a clause has at most three literals. In the column of a variable it is 2. So the digits of a sum are the sums of the digits, for each group of the numbers.
5. *If the formula is satisfiable, there is a group.* Take the number of each literal that is true. This gives a 1 in each column of a variable. In the column of a clause, it gives 1, 2, or 3, because at least one literal is true. With the two extra numbers, one can add 3 = 1 + 2, or 2, or 1. So one gets 4.
6. *If there is a group with this sum, the formula is satisfiable.* Because of the columns of the variables, the group contains exactly one of the numbers for $`x_i`$ and ¬$`x_i`$. Make this literal true. In the column of a clause, the extra numbers give at most 3. The digit is 4, so at least 1 comes from a literal in the group. This literal is true, and it appears in the clause.
7. The numbers have *n* + *m* digits, and there are 2*n* + 2*m* of them. This is a polynomial length.
8. *(b)* We show SUBSET-SUM ≤ₚ PARTITION. Let the numbers have the sum *A*, and let *s* be the target. Add one more number, *d* = |*A* − 2*s*|.
9. Let *A* ≥ 2*s*. Then all numbers together have the sum 2*A* − 2*s*, so each of the two groups needs *A* − *s*. The group *without* *d* consists of old numbers with the sum *A* − *s*. The other old numbers have the sum *s*. And if some old numbers have the sum *s*, put *d* to them: *s* + *A* − 2*s* = *A* − *s*.
10. Let *A* < 2*s*. Then all numbers together have the sum 2*s*, so each group needs *s*. The group without *d* consists of old numbers with the sum *s*. And if some old numbers have the sum *s*, all the others together with *d* have the sum *A* − *s* + 2*s* − *A* = *s*.

</div>

<figure>
<img src="../figures/fig21-6.svg" width="680" alt="Twelve numbers with six digits. The columns are x, y, z, and the three clauses. The chosen numbers have the sum 111444.">
<figcaption><b>Figure 21.6</b> The numbers for (<i>x</i> ∨ <i>y</i>) ∧ (¬<i>x</i> ∨ <i>y</i>) ∧ (¬<i>y</i> ∨ <i>z</i>). The colored rows belong to <i>x</i>, <i>y</i>, <i>z</i> = true and to the extra numbers that fill up each column to 4. Their sum is the target 111444.</figcaption>
</figure>

If numbers are small, SUBSET-SUM is easy.

<div class="thm" id="thm-21-6" data-status="proved" data-uses="19.8">

**Theorem 21.6 (a table for small numbers).** A RAM program decides SUBSET-SUM for *n* ≥ 1 numbers and a target *s* with at most a constant times *n* × (*s* + 1) instructions. So the problem is in P if all numbers are written in *unary*, that is, the number 5 is written as 11111.

</div>
<div class="proof">

1. Use a table with the fields 0 to *s*. At first, only field 0 is marked. For each number *a*, go through the fields from *s* down to *a*. If field *j* − *a* is marked, mark field *j*, too. At the end, look at field *s*.
2. After the first *i* numbers, field *j* is marked if and only if a group of these numbers has the sum *j*. This follows by induction: such a group contains the last number or not. (Going down makes sure that field *j* − *a* still belongs to the numbers before *a*.)
3. For each number, these are at most *s* + 1 fields with a constant number of instructions each. (A number larger than *s* is skipped.) In unary, the input has at least *s* letters and at least *n* signs, because the numbers are separated. So *n* × (*s* + 1) is a polynomial in the length of the input. The numbers in the program are at most as long as the input. So by Theorem 19.8, the problem is in P.

</div>

There is no contradiction to Theorem 21.5. The numbers in its proof have *n* + *m* digits, so *s* is about $`10^{n+m}`$, and the table would be enormous. Problems of this kind are called *weakly* NP-complete: with short numbers, they are easy. CLIQUE is different. Its hardness does not come from long numbers.

The **knapsack** problem is a close relative: each object has a weight and a value, and one wants the largest value with a limited weight. SUBSET-SUM is the special case in which weight and value are the same.

### Check yourself

1. Why does the proof of Theorem 21.5 use decimal digits and not binary digits, with the same columns?
2. Somebody has 200 numbers below 10,000, and a target below 2,000,000. Is SUBSET-SUM a problem for a computer here?

<details><summary>Answers</summary>

1. In base 2, the sum of a column could be 2 or more, and then there is a carry into the next column. The columns would disturb each other. Any base larger than 6 is good.
2. No. The table has at most 2,000,000 fields, and 200 passes over it are 400 million simple steps, less than a few seconds.

</details>

## 21.6 Two problems from programming

**Patterns with backreferences.** In Chapter 7, we saw that `\1` in a pattern means: here comes the same text that group 1 has matched. We promised a reason why nobody knows an engine for such patterns that is always fast. Here it is.

**BACKREF.** Given are a pattern with groups and backreferences, and a text. Does the pattern match the whole text?

<div class="thm" id="thm-21-7" data-status="proved" data-uses="20.4 20.7 20.10">

**Theorem 21.7 (backreferences).** BACKREF is NP-hard, even for patterns that contain no star.

</div>
<div class="proof">

*Idea.* Give the pattern one letter x and two groups that want it. Exactly one of them gets it. This is the choice between true and false.

1. *The translation.* For each variable, the pattern contains `(x?)(x?),` and the text contains `x,`. Here `x?` means "x or nothing". So the variable number *i* has the groups number 2*i* − 1 and 2*i*. For each clause, the pattern contains, for example, `(?:\1|\4|\5),`, and the text contains `x,`. The brackets `(?: )` only hold the alternatives together. They are not a numbered group. The literal $`x_i`$ becomes the backreference with the number 2*i* − 1, and ¬$`x_i`$ the one with the number 2*i*.
2. *What a match looks like.* The pattern can produce a comma only with its own commas, and it has as many commas as the text. So each piece of the pattern between two commas must match exactly one letter x.
3. So for each variable, exactly one of the two groups contains x, and the other one is empty. Call the variable true if it is the first one.
4. In the piece of a clause, a backreference to a group with x matches x, and a backreference to an empty group matches nothing. So the piece can match x if and only if one of its literals is true.
5. So the pattern matches the text if and only if the formula is satisfiable. Pattern and text are written in one walk over the formula.

</div>

You can try this in Python, with fewer than 50 variables. (Python reads `\100` as something else.) Figure 21.7 shows the time that Python needs for a formula that *cannot* be true. With each new variable, the time is about twice as long.

<figure>
<img src="../figures/fig21-7.svg" width="680" alt="Time over the number of variables: 4: 1.3e-05 s, 6: 5.2e-05 s, 8: 0.00021 s, 10: 0.0011 s, 12: 0.0036 s, 14: 0.014 s, 16: 0.048 s, 18: 0.23 s, 20: 1.2 s, 22: 3.8 s">
<figcaption><b>Figure 21.7</b> Python's engine on patterns for formulas that cannot be true, measured on one computer. From line to line, the time is 10 times as long. The pattern for 20 variables has only 308 characters.</figcaption>
</figure>

So an engine that is always fast (in polynomial time) *and* offers backreferences would prove P = NP. The engines RE2 and those of Go and Rust promise to be always fast. So they leave backreferences out. (The theorem was already in Alfred Aho's overview from 1990 [1]. A translation that is very similar to ours, by Abigail, is on a web page of Mark Jason Dominus [14].)

**Software packages.** You want to install an app. It needs a library, in one of several versions. The library needs other packages, and some of them cannot be installed at the same time. Is there any set of packages that fits?

**INSTALL.** Given is a finite list of packages. Each package has a list of *needs*. Each need is a list of packages, and at least one of them must be installed. There is also a list of *conflicts*: pairs of packages that must not both be installed. Can one install the package *a*?

<div class="thm" id="thm-21-8" data-status="proved" data-uses="20.4 20.7 20.10">

**Theorem 21.8 (installing software).** INSTALL is NP-complete.

</div>
<div class="proof">

1. It is in NP. The certificate is the set of installed packages.
2. *The translation from 3-SAT.* For each variable *x*, there are two packages, "*x* version 1" and "*x* version 0", with a conflict between them. For each clause, there is a package that has one need: a list with one package for each literal of the clause, version 1 for *x* and version 0 for ¬*x*. And there is the package *a*, which has one need for each clause: the package of this clause.
3. The translation is one pass over the formula. *If the formula is satisfiable,* install *a*, all clause packages, and for each variable the version that is its value. All needs are fulfilled, and there is no conflict.
4. *If a can be installed,* all clause packages are installed. For each clause, at least one version package of its literals is installed. For no variable, both versions are installed. So give each variable the value of its installed version (or any value, if there is none). Then each clause has a true literal.

</div>

So "dependency hell" is a real mathematical difficulty. The European project EDOS showed the hardness in a report of 2005, for the packages of the Linux system Debian. Then its members used a SAT solver to check all these packages [2]. Russ Cox wrote about this for the package managers of programming languages in 2016 [3], and our proof follows his idea. There are two ways out, and both are used. Some package managers contain a SAT solver, or a program that works like one (Chapter 22). The Go language takes the other way, which Cox proposed: it changed the problem. A package may only say "at least this version", and it cannot forbid other packages. Then there is always a simple answer: for each package, take the largest version that somebody asks for [15].

### Check yourself

1. Write the pattern and the text for (*x* ∨ *y*) ∧ (¬*x*).
2. In INSTALL, suppose that each need is a list with exactly one package. Is the problem still hard?

<details><summary>Answers</summary>

1. Pattern: `(x?)(x?),(x?)(x?),(?:\1|\3),(?:\2),` and text: `x,x,x,x,`. It matches: group 2 and group 3 contain x, so *x* is false and *y* is true.
2. No. Then there is no choice. Begin with *a*, and add all packages that are needed, until nothing new comes. Then look whether there is a conflict. This is a path problem as in Theorem 19.9(c).

</details>

## 21.7 The border, and what to do behind it

A small change can turn an easy problem into a hard one.

| in P | NP-complete |
|---|---|
| 2-SAT | 3-SAT |
| 2-COLORING | 3-COLORING |
| walk over each edge once (Euler) | visit each vertex once (Hamilton) |
| shortest path from *s* to *t*, distances ≥ 0 | longest path without repetition |
| CLIQUE for a fixed *k* | CLIQUE with *k* in the input |
| cover all vertices with few edges | cover all edges with few vertices |
| SUBSET-SUM in unary | SUBSET-SUM in binary |
| patterns without backreferences | patterns with backreferences (NP-hard) |

**Table 21.1** Neighbors on both sides of the border (if P ≠ NP). For the easy problems that this book does not treat, see a book about algorithms.

Are there problems between the two sides, in NP, not in P, and not NP-complete? If P ≠ NP, the answer is yes.

<div class="thm" id="thm-21-9" data-status="cited" data-uses="20.6">

**Theorem 21.9 (Ladner).** If P ≠ NP, there is a language in NP that is neither in P nor NP-complete. (Richard Ladner, 1975 [4].)

</div>

Ladner's language is made only for this purpose. For problems from practice, we do not know such a proof. A candidate is the question whether a number *N* has a divisor between 2 and a given limit. It is in NP, and no polynomial method is known. But there is a good reason to believe that it is not NP-complete: here, also the answer "no" has a short certificate. (We come back to this in Chapter 22.)

**What to do if your problem is NP-hard?** The theorem says: no program is always fast, always exact, and good for all inputs, unless P = NP. So give up one of these three things.

- *Not all inputs.* Look at your own inputs. Are the numbers small (Theorem 21.6)? Is the graph a tree, or are there only a few conflicts? Then there may be a fast and exact method.
- *Not always fast.* Use a solver: a SAT solver, or a solver for equations with whole numbers. They try all possibilities in a clever way. For many inputs from practice, they are fast. This is Chapter 22.
- *Not exact.* Accept a solution that is close to the best one. For some problems, one can prove how close. For the vertex cover, a simple method is never worse than twice the best (question 7). For other problems, even this is NP-hard (Chapter 35).

And there is a fourth way, as in the example of Go: change the task.

### Check yourself

1. In Table 21.1, "longest path" is hard. Show that HAMILTON PATH can be translated into it.
2. Your boss says: "Our problem is NP-complete, so we do not need to try." Is this right?

<details><summary>Answers</summary>

1. Take the same graph with *v* vertices, and ask: is there a path from *s* to *t* without repetition with at least *v* − 1 edges? Such a path visits all vertices.
2. No. NP-complete says: a method that is fast and exact for *every* input would prove P = NP. Your inputs may be small or special, and a solver or an approximation may be good enough.

</details>

## From idea to use

**The idea.** In 1972, Richard Karp published a paper with 21 NP-complete problems, connected by translations as in Figure 21.1 [5]. CLIQUE, VERTEX COVER, coloring, Hamilton circuits, SUBSET-SUM (under the name "knapsack"), and PARTITION are among them. In 1979, the book by Michael Garey and David Johnson collected more than 300 problems [6]. For many years, people have used it like a dictionary: look for your problem, or for one that is similar.

**Registers.** A compiler has to put the variables of a program into the few registers of the processor. Two variables that are needed at the same time must not share a register. This is a coloring problem. In the early 1980s, Gregory Chaitin and his group at IBM built a register allocator on this idea. They did not look for the best coloring, but used a simple rule that usually works, and moved some variables to the memory if it failed [7].

**Traveling salesperson.** The problem appears in delivery, in drilling holes into circuit boards, and in many other places. It is NP-complete, and still people have solved very large inputs exactly. In 2006, a group around William Cook proved for a round trip through 85,900 points of a chip that no other trip is shorter [8], [16]. This took many years of computer time. "NP-complete" does not mean that a given input cannot be solved.

**Databases.** A table in a database is a list of rows. A query is a question to the database. For example, it can ask: "find rows in these tables that fit together". The question whether there is any answer is NP-complete, if the query is a part of the input. This is a theorem from 1977 [9] (question 9). In practice, queries are short and tables are long, so this is not a big problem, but the database must also choose a good order for the work, and this is a real difficulty.

**What is not used.** We know of no product that uses these translations in this direction, for example to solve a formula by coloring a graph. They are used in proofs. In products, one goes in the other direction: from the problem to a formula, because the SAT solvers are so good.

## Summary

- To show that *X* is NP-complete: show that it is in NP, translate a known NP-complete problem *into X*, and prove both directions.
- CLIQUE, INDEPENDENT SET, and VERTEX COVER are three views of one problem.
- 3-COLORING, HAMILTON PATH, TSP, SUBSET-SUM, PARTITION, and INSTALL are NP-complete. Patterns with backreferences are NP-hard.
- SUBSET-SUM is easy if the numbers are small, because a table has one field for each possible sum.
- Hard problems often have an easy neighbor. Look at your own inputs.
- If the problem is NP-hard, give up one of three things: all inputs, always fast, or always exact. Or change the task.

This chapter leaves out most of the known NP-complete problems (see [6]), the proof of Ladner's theorem (see [10]), and Fagin's theorem. Fagin's theorem describes NP without machines, by formulas of logic that begin with "there is a relation such that".

## Lab 21: Translations

**Goal.** Write six translations as programs, and find inputs that show the mistake in four wrong ones. **Time:** about 4 hours. You can stop after Part 4 and still have a complete exercise. **Files:** [lab-21.zip](https://leorium.com/toc/downloads/lab-21.zip). Unpack it, and open a terminal in its folder.

```bash
sh run.sh
```

The test has slow programs that solve small inputs of each problem. It compares the answer before and after your translation, for hundreds of random inputs. Your translation may be different from the one in the text.

**Part 1. Predictions (10 minutes).** Fill in `predict.h`.

**Part 2. From 3-SAT to CLIQUE (30 minutes).** Write `to_clique`.

**Part 3. Three problems with one idea (20 minutes).** Write `clique_to_independent` and `independent_to_cover`.

**Part 4. Coloring (60 minutes).** Write `to_coloring`, with the gadget of Figure 21.4.

**Part 5. Sums (40 minutes).** Write `to_sum`.

**Part 6. Patterns (30 minutes).** Write `to_pattern`. A small matcher with backreferences is given.

**Part 7. Four wrong translations (50 minutes).** They are described in `lab.h`. For each one, find an input for which the answer changes. Look for the direction of the proof that fails.

**Questions to answer afterward.** (a) The test compares hundreds of random inputs. Is this a proof that your translation is right? (b) For each wrong translation of Part 7, which step of the recipe fails: step 4 or step 5? (c) Why does the test need yes-inputs *and* no-inputs?

<details><summary>Solution and answers (open after trying)</summary>

```c
void to_clique(const Formula *f, Graph *g, int *k) {
    int clause[3 * MAXC], lit[3 * MAXC];
    memset(g, 0, sizeof *g);
    for (int c = 0; c < f->clauses; c++)
        for (int j = 0; j < 3; j++)
            if (f->lit[c][j]) { clause[g->v] = c; lit[g->v++] = f->lit[c][j]; }
    for (int a = 0; a < g->v; a++)
        for (int b = 0; b < g->v; b++) g->edge[a][b] = clause[a] != clause[b] && lit[a] != -lit[b];
    *k = f->clauses;
}
void clique_to_independent(const Graph *g, int k, Graph *out, int *k2) {
    *out = *g;
    for (int a = 0; a < g->v; a++)
        for (int b = 0; b < g->v; b++) out->edge[a][b] = a != b && !g->edge[a][b];
    *k2 = k;
}
void independent_to_cover(const Graph *g, int k, Graph *out, int *k2) { *out = *g; *k2 = g->v - k; }
```

```c
static void join(Graph *g, int a, int b) { g->edge[a][b] = g->edge[b][a] = 1; }
static int vertex(int lit) { return 3 + 2 * (abs(lit) - 1) + (lit < 0); }

void to_coloring(const Formula *f, Graph *g) {
    enum { TRUE, FALSE, BASE };
    memset(g, 0, sizeof *g);
    g->v = 3 + 2 * f->vars;
    join(g, TRUE, FALSE); join(g, TRUE, BASE); join(g, FALSE, BASE);
    for (int x = 1; x <= f->vars; x++) { join(g, BASE, vertex(x)); join(g, BASE, vertex(-x)); join(g, vertex(x), vertex(-x)); }
    for (int c = 0; c < f->clauses; c++) {
        int out = -1;                                   /* has the color TRUE only if some literal until now is true */
        for (int j = 0; j < 3; j++) {
            if (!f->lit[c][j]) continue;
            const int in = vertex(f->lit[c][j]);
            if (out < 0) { out = in; continue; }
            const int a = g->v++, b = g->v++, o = g->v++;
            join(g, out, a); join(g, in, b); join(g, a, b); join(g, a, o); join(g, b, o); join(g, BASE, o);
            out = o;
        }
        join(g, FALSE, out); join(g, BASE, out);
    }
}
```

```c
/* Decimal digits: one for each variable, then one for each clause. No column has a sum above 6, so there is no carry. */
void to_sum(const Formula *f, long *a, int *n, long *target) {
    *n = 0; *target = 0;
    for (int k = 0; k < f->vars + f->clauses; k++) *target = 10 * *target + (k < f->vars ? 1 : 4);
    for (int x = 1; x <= f->vars; x++)
        for (int sign = 1; sign >= -1; sign -= 2) {
            long v = 0;
            for (int y = 1; y <= f->vars; y++) v = 10 * v + (x == y);
            for (int c = 0; c < f->clauses; c++) {
                v *= 10;
                for (int j = 0; j < 3; j++) v += f->lit[c][j] == sign * x;
            }
            a[(*n)++] = v;
        }
    long digit = 1;
    for (int c = 0; c < f->clauses; c++, digit *= 10) { a[(*n)++] = digit; a[(*n)++] = 2 * digit; }
}
```

```c
/* For "x,", exactly one of the groups in (x?)(x?), contains the x: the first one means true, the second one means false. */
void to_pattern(const Formula *f, char *pattern, char *text) {
    *pattern = *text = '\0';
    for (int x = 0; x < f->vars; x++) { strcat(pattern, "(x?)(x?),"); strcat(text, "x,"); }
    for (int c = 0; c < f->clauses; c++) {
        const char *before = "(?:";
        for (int j = 0; j < 3; j++) {
            const int l = f->lit[c][j];
            if (l) { snprintf(pattern + strlen(pattern), 16, "%s\\%d", before, 2 * abs(l) - (l > 0)); before = "|"; }
        }
        strcat(pattern, "),"); strcat(text, "x,");
    }
}
```

```c
void fool_clique(Formula *f) { *f = (Formula){ .vars = 1, .clauses = 2, .lit = { { 1 }, { -1 } } }; }       /* x and not x */
void fool_cover(Graph *g, int *k) { memset(g, 0, sizeof *g); g->v = 3; join(g, 0, 1); join(g, 1, 2); join(g, 0, 2); *k = 1; }      /* a triangle: one independent vertex, but a cover needs two */
void fool_partition(long *a, int *n, long *target) { a[0] = 1; a[1] = 3; *n = 2; *target = 1; }              /* 1, 3, 1 has an odd sum */
void fool_directions(Graph *g, int *s, int *t) { memset(g, 0, sizeof *g); g->v = 2; g->edge[1][0] = 1; *s = 0; *t = 1; }     /* the only arrow goes the wrong way */
```

The predictions are 1, 6, 0, and 0.

(a) No. It is a good way to find mistakes, but larger inputs could still be wrong. When we wrote this chapter, a translation to HAMILTON PATH without separators passed all random tests, but we could not prove it. So we changed it. (b) `wrong_clique`: step 5, because opposite literals can be neighbors. `wrong_cover`: both can fail. A triangle has an independent set with one vertex, but no cover with one vertex (step 4). A graph with two vertices and one edge has no independent set with two vertices, but a cover with two (step 5). `wrong_partition`: step 4 fails for 1, 3 and the target 1. Step 5 fails for 1, 3 and the target 2: no group has the sum 2, but 1 + 2 = 3. `wrong_directions`: step 5, because the path may go against an arrow. (c) A translation that always gives a yes-input passes all tests with yes-inputs.

</details>

## Quiz 21

Allow 2 hours, on paper. Most of questions 3 to 12 are well-known results. Versions of them are in the textbooks [10], [11], and [12], and in [6].

1. Translate (*x* ∨ ¬*y*) ∧ (*y*) into numbers as in Theorem 21.5. Which group has the target sum?
2. *Find the mistake.* "2-COLORING is NP-complete: it is in NP, and I translate it into 3-COLORING by adding a new vertex that is a neighbor of all others."
3. **SET COVER.** Given are a finite set *U*, a list of subsets, and a number *k*. Are there *k* of the subsets that contain all elements of *U* together? Show that this is NP-complete.
4. **HALF CLIQUE.** Given is a graph with *v* vertices, and *v* is even. Is there a clique with *v*/2 vertices? Show that this is NP-complete.
5. **NOT-ALL-EQUAL.** Given is a formula with at most *four* literals in each clause. Can one choose values such that in each clause, at least one literal is true *and* at least one literal is false? Show that this is NP-complete. (Hint: use one new variable for the whole formula.)
6. A company has jobs with given lengths and two equal machines. Each job runs on one machine without a break. Is there a plan in which no machine works longer than a given time? Show that this is NP-complete. For which inputs is it easy?
7. A simple method for VERTEX COVER: as long as there is an edge without a chosen end, choose *both* its ends. Show that the result has at most twice as many vertices as the smallest cover.
8. The numbers in the proof of Theorem 21.5 are long. Explain why there is no translation from 3-SAT to SUBSET-SUM in which all numbers are at most a polynomial in the length of the formula, unless P = NP.
9. A database has one table `edge(a, b)`. Write a query (in words) that has an answer if and only if the graph has a clique with 3 vertices. How does this generalize, and what does it show?
10. **HAMILTON CIRCUIT**: a round trip in a directed graph that visits each vertex exactly once. Show that it is NP-complete, using Theorem 21.3.
11. In 3-SAT, let each variable appear in at most two places of the formula. Show that this problem is in P.
12. Suppose that a fast program decides CLIQUE. Use it to *find* a largest clique in polynomial time.

<details><summary>Answers</summary>

1. The columns are *x*, *y*, *c*₁, *c*₂. *x*: 1010. ¬*x*: 1000. *y*: 0101. ¬*y*: 0110. The extra numbers: 0010, 0020, 0001, 0002. The target: 1144. Both variables must be true: 1010 + 0101 = 1111. In both columns of clauses, 3 is missing, so take all four extra numbers: 0033. The sum is 1144.
2. The direction. This translates 2-COLORING into 3-COLORING, so it shows only that 2-COLORING is not harder than 3-COLORING. 2-COLORING is in P.
3. In NP: the certificate says which subsets are chosen. From VERTEX COVER: *U* is the set of edges. For each vertex, there is the subset of the edges that end there. *k* is the same. (If *k* is larger than the number of vertices, use this number.) Then *k* vertices cover all edges if and only if their subsets contain all of *U*. ("At most *k*" and "exactly *k*" give the same answer, because one can add more.)
4. In NP as CLIQUE. From CLIQUE, with *v* vertices and the number *k*: if 2*k* < *v*, add *v* − 2*k* new vertices that are neighbors of all vertices and of each other. Now there are 2*v* − 2*k* vertices, and a clique with *k* old vertices becomes one with *v* − *k*, which is half. In the other direction, a clique with *v* − *k* vertices contains at most *v* − 2*k* new ones, so at least *k* old ones. If 2*k* ≥ *v*, add 2*k* − *v* new vertices without edges. Then there are 2*k* vertices, and we ask for a clique with *k*. (For *k* ≥ 2, the new vertices are in no such clique. The cases *k* ≤ 1 and *k* > *v* are easy: write a fixed input with the right answer.)
5. In NP: the certificate gives the values. From 3-SAT: take one new variable *z* and add the literal *z* to each clause. If the formula is satisfiable, take these values and *z* = false. Then each clause has a true literal and the false literal *z*. In the other direction, take values that fulfill the condition. If *z* is false, each clause has another true literal, so the old formula is true. If *z* is true, exchange *all* values. The condition is still fulfilled, because each clause still has a true and a false literal, and now *z* is false.
6. In NP: the certificate says for each job on which machine it runs. From PARTITION: the lengths are the numbers, and the time is half of their sum. (If the sum is odd, write a fixed no-input.) Then such a plan exists if and only if both machines can work exactly half of the sum. With small numbers it is easy, by a table as in Theorem 21.6.
7. The chosen edges have no common ends, because an edge is chosen only if both its ends are not chosen yet. A cover must contain at least one end of each of them. So if the method chooses *r* edges, the smallest cover has at least *r* vertices, and the method gives 2*r*.
8. If all numbers and the target were at most a polynomial in the length of the formula, the table of Theorem 21.6 would solve the translated input in polynomial time. So 3-SAT would be in P, and so P = NP.
9. Find *a*, *b*, *c* such that the table contains the rows (*a*, *b*), (*b*, *c*), and (*a*, *c*). (Each edge is stored in both directions.) For a clique with *k* vertices, use *k* names and *k*(*k* − 1)/2 conditions. So the question whether a query of this kind has an answer is NP-hard, if the query is a part of the input. For a fixed query, it is in P.
10. In NP: the certificate is the order of the vertices. From HAMILTON PATH: add one new vertex *h* and the edges from *t* to *h* and from *h* to *s*. A path from *s* to *t* becomes a round trip. In a round trip, *h* has only the neighbors *t* before and *s* after it. Remove *h*, and a path from *s* to *t* is left. (In the new graph, there is no other way to visit *h*.)
11. If a variable appears only as *x* or only as ¬*x*, give it the value that makes its literals true, and remove these clauses. If *x* appears in a clause (*x* ∨ *A*) and ¬*x* in another clause (¬*x* ∨ *B*), replace both by (*A* ∨ *B*). The new formula is satisfiable if and only if the old one is: if *A* or *B* is true, one can choose *x*. And if both old clauses are true, then *A* or *B* must be true. Clauses may become longer than three, but this does not matter for this method. If both are in the same clause, this clause is always true; remove it. If an empty clause appears, the formula is not satisfiable. If no clause is left, it is satisfiable. In each step, one variable disappears, and no variable appears more often than before.
12. First ask for *k* = 1, 2, 3, ... to find the size *k* of the largest clique. Then go through the vertices. For each vertex, ask whether the graph without this vertex still has a clique with *k* vertices. If yes, remove it for good. At the end, exactly the vertices of one clique are left: each of them is needed.

If you missed question 1, 6, or 8, reread Section 21.5; for 2, 21.1; for 3, 4, 7, and 12, 21.2; for 5, 21.3; for 10, 21.4; for 9, 21.6 and "From idea to use"; and for 11, 20.5.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| gadget | 構件 | Hamilton path | 漢米頓路徑 |
| clique | 團 | traveling salesperson problem | 旅行推銷員問題 |
| independent set | 獨立集 | partition | 劃分 |
| vertex cover | 頂點覆蓋 | knapsack problem | 背包問題 |
| graph coloring | 圖著色 | dependency, conflict | 相依性、衝突 |

## References

1. Alfred V. Aho, "Algorithms for Finding Patterns in Strings", in *Algorithms and Complexity* (Handbook of Theoretical Computer Science), Elsevier, 1990, pp. 255–300. [doi:10.1016/B978-0-444-88071-0.50010-2](https://doi.org/10.1016/B978-0-444-88071-0.50010-2).
2. Fabio Mancinelli and others, "Managing the Complexity of Large Free and Open Source Package-Based Software Distributions", *ASE* 2006, pp. 199–208. [doi:10.1109/ASE.2006.49](https://doi.org/10.1109/ASE.2006.49).
3. Russ Cox, ["Version SAT"](https://research.swtch.com/version-sat), 2016. Opened in December 2026.
4. Richard E. Ladner, "On the Structure of Polynomial Time Reducibility", *Journal of the ACM* 22(1), 1975, pp. 155–171. [doi:10.1145/321864.321877](https://doi.org/10.1145/321864.321877).
5. Richard M. Karp, "Reducibility among Combinatorial Problems", in *Complexity of Computer Computations*, Plenum, 1972, pp. 85–103. [doi:10.1007/978-1-4684-2001-2_9](https://doi.org/10.1007/978-1-4684-2001-2_9).
6. Michael R. Garey and David S. Johnson, *Computers and Intractability: A Guide to the Theory of NP-Completeness*, W. H. Freeman, 1979.
7. Gregory Chaitin, "Register Allocation and Spilling via Graph Coloring", 1982; printed again in *ACM SIGPLAN Notices* 39(4), 2004, pp. 66–74. [doi:10.1145/989393.989403](https://doi.org/10.1145/989393.989403).
8. David L. Applegate, Robert E. Bixby, Vašek Chvátal, and William J. Cook, *The Traveling Salesman Problem: A Computational Study*, Princeton University Press, 2006. [doi:10.1515/9781400841103](https://doi.org/10.1515/9781400841103).
9. Ashok K. Chandra and Philip M. Merlin, "Optimal Implementation of Conjunctive Queries in Relational Data Bases", *STOC* 1977, pp. 77–90. [doi:10.1145/800105.803397](https://doi.org/10.1145/800105.803397).
10. Dexter C. Kozen, *Theory of Computation*, Springer, 2006.
11. Michael Sipser, *Introduction to the Theory of Computation*, 3rd edition, Cengage, 2013, Chapter 7.
12. John E. Hopcroft, Rajeev Motwani, and Jeffrey D. Ullman, *Introduction to Automata Theory, Languages, and Computation*, 3rd edition, Pearson, 2006, Chapter 10.
13. Thomas H. Cormen, Charles E. Leiserson, Ronald L. Rivest, and Clifford Stein, *Introduction to Algorithms*, 4th edition, MIT Press, 2022, chapter "NP-Completeness".
14. Mark Jason Dominus, ["Perl Regular Expression Matching is NP-Hard"](https://perl.plover.com/NPC/). Opened in December 2026.
15. ["Go Modules Reference"](https://go.dev/ref/mod), section "Minimal version selection". Opened in December 2026.
16. David L. Applegate and others, "Certification of an Optimal TSP Tour Through 85,900 Cities", *Operations Research Letters* 37(1), 2009, pp. 11–15. [doi:10.1016/j.orl.2008.09.006](https://doi.org/10.1016/j.orl.2008.09.006).
