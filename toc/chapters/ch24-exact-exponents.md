# Chapter 24. Exact exponents and small parameters

"NP-complete" is a rough word. It says: probably no polynomial method. But it does not say whether you can solve your problem with 30 variables, with 100, or with a million vertices. In practice, this is the question.

This chapter looks more closely. A method with $`1.84^n`$ steps is exponential, but it is much better than $`2^n`$. A method with $`2^k`$ × *n* steps is excellent for a graph with a million vertices, if *k* is 10. And for problems in P, the same finer question comes back: must it be *n*², or is there something much faster?

For the last question, the field built a large theory on one hypothesis about 3-SAT. In October 2026, two companies announced that it is false. So this chapter also tells a story about what we know and what we only believed.

By the end of the chapter you should be able to:

- design a method with cases, and calculate its number of cases;
- say what "small parameter" means, and why $`n^k`$ is not good enough;
- shrink an input with rules, and prove that the answer stays the same;
- decide in time *O*(*n* × *d*) whether two texts have an edit distance of at most *d*;
- translate SAT into quadratic problems, and say what follows, and what does not follow;
- read the statement "hard under a hypothesis" with the right amount of doubt.

You need Chapters 20 and 21.

## 24.1 Exponential, but how much?

Trying all choices for *n* variables means $`2^n`$ cases. But a clause with three literals tells us something. Take (*x* ∨ *y* ∨ *z*). There are three possibilities:

1. *x* is true. (One variable is decided.)
2. *x* is false, and *y* is true. (Two are decided.)
3. *x* and *y* are false, and *z* is true. (Three are decided.)

So we never look at the case in which all three are false. This saves more than one might think.

<figure>
<img src="../figures/fig24-1.svg" width="680" alt="The clause x or y or z gives three cases. They decide one, two, and three variables.">
<figcaption><b>Figure 24.1</b> One clause, three cases. In the second and third case, more variables are decided, so less work is left.</figcaption>
</figure>

<div class="thm" id="thm-24-1" data-status="proved" data-uses="20.8">

**Theorem 24.1 (3-SAT with three cases).** There is a method that decides for each formula with *n* variables and *m* clauses, each with at most three literals, whether it is satisfiable, and that needs at most a constant times (*n* + 1) × (*m* + *n* + 1) × $`1.84^n`$ steps.

</div>
<div class="proof">

*Idea.* Use the three cases again and again. Count the ends of the tree.

1. Clauses that contain *x* and ¬*x* are always true. Remove them. Remove literals that appear twice in the same clause.
2. *The method.* Look for a clause that has no true literal yet. If there is none, the formula is satisfiable. Otherwise, let its literals without a value be $`l_1, \ldots, l_j`$, with *j* ≤ 3. (The others are false.) If *j* = 0, this case fails. Otherwise, try *j* cases, one after the other: in case *i*, the literals $`l_1, \ldots, l_{i-1}`$ are false, and $`l_i`$ is true.
3. *It is right.* In every solution, one of $`l_1, \ldots, l_j`$ is true. Look at the first one that is true. This is one of our cases. So no solution is missed.
4. *Counting.* Let *E*(*n*) be the largest possible number of ends of the tree with *n* variables without a value. Case *i* gives values to *i* variables. So *E*(*n*) ≤ *E*(*n* − 1) + *E*(*n* − 2) + *E*(*n* − 3), where parts with a negative number are left out, and *E*(0) = 1.
5. Let *c* = 1.8393 be the number with *c*³ = *c*² + *c* + 1 (rounded). Then *E*(*n*) ≤ $`c^n`$, by induction: $`c^{n-1} + c^{n-2} + c^{n-3} = c^{n-3}(c^2 + c + 1) = c^n`$.
6. The tree has at most *n* + 1 levels, so at most (*n* + 1) × *E*(*n*) points. At each point, the work is one walk through the clauses and variables.

</div>

The number *c* in step 5 comes from the three cases alone. For any method with cases, one can calculate it in the same way: if the cases decide $`a_1, \ldots, a_j`$ variables, solve $`c^{-a_1} + \ldots + c^{-a_j} = 1`$.

The next table shows a measurement with our program `measure.c`. For each *n*, there are 20 random formulas with 5*n* clauses. If a formula has no solution, the program must look at all cases.

```text
3-SAT with 5n random clauses, 20 formulas for each n
  n         2^n    1.84^n    most ends  average  no solution
 10        1024       443           89       45           12
 15       32768      9328          691      399           18
 20     1048576    196359         5178     2497           16
 25    33554432   4133465        33476    14484           16
 30  1073741824  87011594       283744   113281           17

```

The real numbers are even much smaller than the bound, because values from earlier clauses make later clauses shorter.

Better methods exist. Uwe Schöning found a very short one with coins in 1999 [1]. Begin with random values, and repeat 3*n* times: take a false clause, and change the value of one of its variables, chosen at random. If no solution has appeared, start again with new random values. If there is a solution, about $`(4/3)^n`$ rounds (times a polynomial) find one with high probability. If none appears, the answer "not satisfiable" can be wrong with a very small probability. Until October 2026, the best known bound for 3-SAT was about $`1.307^n`$, also with coins [2].

<figure>
<img src="../figures/fig24-2.svg" width="680" alt="How many variables one can handle in one second and in one year with 10 to the 9 cases per second, for four bases.">
<figcaption><b>Figure 24.2</b> What the base of the power means. The table counts only the number of cases, with 10⁹ cases per second.</figcaption>
</figure>

A better base means: with the same time, one can solve inputs that are longer by a constant *factor*. From $`2^n`$ to $`1.307^n`$, the factor is about 2.6.

### Check yourself

1. A method for a graph problem tries two cases: in the first one, 1 vertex is decided, in the second one, 3 vertices. What is the base *c*?
2. Why does Theorem 24.1 not say $`1.84^n`$ alone?

<details><summary>Answers</summary>

1. *c*³ = *c*² + 1, so *c* is about 1.466.
2. At each point of the tree, the method also reads the formula. This is a polynomial factor. For large *n*, it does not matter much: $`1.84^n`$ × *n*² is smaller than $`1.85^n`$ for all large *n*.

</details>

## 24.2 A small number helps

**A story.** You have 1000 servers, and some pairs of them do not work together (a conflict). You want to switch off at most 10 servers such that no conflict is left. This is VERTEX COVER with *n* = 1000 and *k* = 10: choose at most *k* vertices such that each edge has at least one of them.

Trying all groups of 10 means about 2.6 × 10²³ cases. That is hopeless. But look at one edge {*u*, *v*}. One of its two ends must be chosen. So there are two cases, and after each choice, *k* is smaller by 1. After 10 choices, it is over. So there are at most 2¹⁰ = 1024 ends, no matter how large the graph is.

<figure>
<img src="../figures/fig24-3.svg" width="680" alt="A graph with five vertices and the search tree for a cover with two vertices. Each step takes an edge that is not covered and tries both ends.">
<figcaption><b>Figure 24.3</b> The search for a cover with <i>k</i> = 2. Each step takes an edge that is not covered. The depth is at most <i>k</i>.</figcaption>
</figure>

<div class="thm" id="thm-24-2" data-status="definition" data-uses="19.7">

**Definition 24.2 (parameter, FPT).** A **problem with a parameter** is a set *L* of pairs (*x*, *k*), where *x* is a word and *k* ≥ 0 is a whole number, the **parameter**. *L* is **fixed-parameter tractable**, or in **FPT**, if there are a computable function *f*, a constant *c*, and a program that decides for each pair whether it is in *L*, with at most

*f*(*k*) × (|*x*| + 1)$`^c`$ steps.

</div>

The important point is that *k* does not stand in the exponent of |*x*|. Compare: $`n^k`$ is polynomial for each fixed *k*, but the exponent grows. $`2^k`$ × *n* is much better.

| *n* = 1000 | *k* = 5 | *k* = 10 | *k* = 20 |
|---|---|---|---|
| $`n^k`$ | 10¹⁵ | 10³⁰ | 10⁶⁰ |
| $`2^k`$ × *n* | 32,000 | 1,024,000 | 1.05 × 10⁹ |

(The function *f* may be terrible. For some problems, it is a tower of powers. Then "in FPT" does not mean "practical".)

<div class="thm" id="thm-24-3" data-status="proved" data-uses="24.1 24.2">

**Theorem 24.3 (vertex cover).** For a graph with *n* vertices and *m* edges and a number *k*, one can decide whether there is a cover with at most *k* vertices

(a) in at most a constant times $`2^k`$ × (*n* + *m* + 1) steps,

(b) in at most a constant times (*k* + 1) × $`1.47^k`$ × (*n* + *m* + 1) steps.

So VERTEX COVER with the parameter *k* is in FPT.

</div>
<div class="proof">

1. *(a)* Take an edge {*u*, *v*} that is not covered. If there is none, say yes. If there is one, but *k* = 0, say no. Otherwise, try two cases: choose *u*, or choose *v*, each time with *k* − 1. Every cover contains *u* or *v*, so nothing is missed. The tree has depth at most *k*, so it has fewer than $`2^{k+1}`$ points. At each point, one walk through the graph is enough.
2. *(b)* Take a vertex *v* with the most neighbors that are not yet chosen. Let *d* be their number.
3. *If d ≥ 3 and k = 0*, say no. *If d ≥ 3 and k ≥ 1*, there are at most two cases. Either *v* is in the cover, and *k* − 1 choices are left. Or *v* is not in the cover. Then all its *d* neighbors must be, and *k* − *d* are left. (If *d* > *k*, this second case is impossible. We do not even start it, so it is not a point of the tree.)
4. *If d ≤ 2*, no more cases are necessary. Each connected part of the rest is a path or a ring. A path with *s* vertices needs ⌊*s*/2⌋ vertices, and a ring with *s* vertices needs ⌈*s*/2⌉. (A path has ⌊*s*/2⌋ edges without a common end, and each needs its own vertex. Every second vertex is enough. In a ring, there are *s* edges, and each vertex covers only two. Every second vertex is enough here, too, with one more if *s* is odd.) Add these numbers, and compare with *k*.
5. *Counting.* Let *E*(*k*) be the largest number of ends of the tree, for all graphs and all numbers of choices up to *k*. So *E*(*k* − *d*) ≤ *E*(*k* − 3) for *d* ≥ 3. Then *E*(*k*) ≤ *E*(*k* − 1) + *E*(*k* − 3), with *E*(0) = 1 (and without the last term for *k* < 3). For *c* = 1.4656, we have *c*³ = *c*² + 1 (rounded), so *E*(*k*) ≤ $`c^k`$, as in Theorem 24.1. The tree has at most *k* + 1 levels.

</div>

In our measurement, the graph has 60 vertices and 120 random edges:

```text
vertex cover, 60 vertices, 120 random edges
  k   sets with k vertices        2^k   two cases  vertex or neighbors  answer
 12               1.40e+12       4096        8191                    1  no
 14               1.73e+13      16384       32767                    1  no
 16               1.50e+14      65536      131071                    3  no
 18               9.25e+14     262144      524287                    3  no
 20               4.19e+15    1048576     2097151                   13  no
 22               1.42e+16    4194304     8388607                   21  no
 24               3.61e+16   16777216           -                   73  no
 26               6.99e+16   67108864           -                  169  no
 28               1.04e+17  268435456           -                  483  no
 30               1.18e+17 1073741824           -                 1423  no
 32               1.04e+17 4294967296           -                 1397  yes
 34               6.99e+16 17179869184           -                   22  yes

```

The smallest cover has 31 or 32 vertices. With *k* = 32, the method with two cases may need about 8.6 × 10⁹ points, and trying all sets needs 10¹⁷. The method of part (b) needs 1,397 points. It uses one more trick: if the rest has more edges than *k* times the largest number of neighbors, it says no at once.

With more ideas of this kind, the base for VERTEX COVER becomes smaller and smaller: 1.2738 in 2010 [3], and about 1.253 in 2022 [4].

**A trick with coins: color coding.** Is there a path with *k* different vertices in a graph? For *k* = *n*, this is HAMILTON PATH. Noga Alon, Raphael Yuster, and Uri Zwick found a beautiful method in 1995 [9]. Give each vertex a random color from 1 to *k*. Then look only for a path whose *k* colors are all different. This is easy with a table: for each set of colors and each vertex *v*, is there a path that ends in *v* and uses exactly these colors, each one once? A path can never use a vertex twice, because it would use its color twice. The table has $`2^k`$ × *n* cells, and one round needs about $`2^k`$ × (*n* + *m*) steps, times a small polynomial in *k*.

How often does it work? If there is a path with *k* vertices, there are $`k^k`$ ways to color it, and *k*! of them use all colors. So a round is successful with a probability of at least *k*!/$`k^k`$. This is more than $`e^{-k}`$, because $`k^k/k!`$ is only one term of the sum $`e^k = 1 + k + k^2/2! + \dots`$ So after $`5e^k`$ rounds, the method has missed the path with a probability of less than $`e^{-5}`$ < 1 %. For *k* = 10, these are about 110,000 rounds, for a graph of any size.

### Check yourself

1. INDEPENDENT SET with *k* vertices is the same as VERTEX COVER with *n* − *k* vertices (Theorem 21.1). Does Theorem 24.3 show that INDEPENDENT SET with the parameter *k* is in FPT?
2. Which parameter is probably small in your own project: the number of files, the number of authors, the number of changes per day?

<details><summary>Answers</summary>

1. No. It gives about $`1.47^{n-k}`$ steps. For small *k*, this is exponential in *n*. The translation changes a small parameter into a large one. (Section 24.5 comes back to this.)
2. There is no single right answer. The point is to look for numbers that stay small when the project grows.

</details>

## 24.3 Make the input small first

Let us look at the servers once more. One server has a conflict with 11 others. If you keep it on, you must switch off all 11. That is too much. So this server must go off. No search is needed for this decision.

This idea is usually credited to Sam Buss. It appeared in a paper in 1993 [5].

<div class="thm" id="thm-24-4" data-status="proved" data-uses="">

**Theorem 24.4 (small graphs are enough).** There is a method with polynomial time that turns each graph *G* and number *k* into a graph *G*′ and a number *k*′ ≤ *k*, or says no, such that:

- *G* has a cover with at most *k* vertices if and only if *G*′ has a cover with at most *k*′ vertices. If the method says no, *G* has no such cover.
- *G*′ has at most *k*′² edges and at most 2*k*′² vertices.

</div>
<div class="proof">

1. *Rule 1.* If a vertex has more than *k* neighbors, take it into the cover: remove it with its edges, and make *k* smaller by 1. (If *k* is already 0, say no.) Repeat this as long as possible. Why is it right? A cover without this vertex contains all its neighbors, and these are more than *k*. So each cover with at most *k* vertices contains it, and the rest of this cover has at most *k* − 1 vertices and covers the rest of the graph. The other direction is clear: add the vertex again.
2. *Rule 2.* Remove all vertices without edges. A cover does not need them.
3. *Rule 3.* Now each vertex has at most *k*′ neighbors. So *k*′ vertices cover at most *k*′ × *k*′ edges. If there are more than *k*′² edges, say no.
4. Otherwise, there are at most *k*′² edges. Each vertex that is left is the end of an edge. So there are at most 2*k*′² vertices.

</div>

<figure>
<img src="../figures/fig24-4.svg" width="680" alt="A graph with 17 vertices and k equal to 3. Rule 1 takes a vertex with six neighbors, then a vertex with three neighbors. One edge is left.">
<figcaption><b>Figure 24.4</b> The rules on a graph with 17 vertices and <i>k</i> = 3. After two steps, a small graph and <i>k</i>′ = 1 are left.</figcaption>
</figure>

So for *k* = 10, a graph with a million vertices becomes a graph with at most 200 vertices, or the answer is no. After that, any method may be used, even a slow one. Such a small rest is called a **kernel**.

<div class="thm" id="thm-24-5" data-status="definition" data-uses="14.1 24.2">

**Definition 24.5 (kernel).** A problem *L* with a parameter **has a kernel** if there are a computable function *g* and a program with polynomial time that turns each pair (*x*, *k*) into a pair (*x*′, *k*′) such that

- (*x*, *k*) is in *L* if and only if (*x*′, *k*′) is in *L*, and
- |*x*′| ≤ *g*(*k*) and *k*′ ≤ *g*(*k*).

</div>

This looks like one trick among many. But it is *the* trick:

<div class="thm" id="thm-24-6" data-status="proved" data-uses="13.1 24.2 24.5">

**Theorem 24.6 (kernels are everywhere).** Let *L* be a decidable problem with a parameter. *L* is in FPT if and only if it has a kernel.

</div>
<div class="proof">

1. *From a kernel to FPT.* First calculate (*x*′, *k*′), in polynomial time. Then decide (*x*′, *k*′) with any program that decides *L*. There are only finitely many pairs with |*x*′| ≤ *g*(*k*) and *k*′ ≤ *g*(*k*). Let *f*(*k*) be the largest number of steps that the program needs for one of them. This number is computable: run the program on all these pairs. So the total time is a polynomial plus *f*(*k*).
2. *From FPT to a kernel.* If *L* contains all pairs or none, always give the pair (empty word, 0). Otherwise, choose one fixed pair in *L* and one fixed pair that is not in *L*.
3. Let *A* be a program that needs at most *f*(*k*) × (|*x*| + 1)$`^c`$ steps. Run *A* on (*x*, *k*), but only for (|*x*| + 1)$`^{c+1}`$ steps. This is polynomial.
4. If *A* has finished, we know the answer. Give the fixed pair with the same answer. Its size does not depend on anything.
5. If *A* has not finished, then *f*(*k*) × (|*x*| + 1)$`^c`$ > (|*x*| + 1)$`^{c+1}`$, so |*x*| + 1 < *f*(*k*). So the input itself is already small. Give (*x*, *k*) back.
6. *The function g.* Let *g*(*k*) be the largest of these numbers: *f*(*k*), *k*, and the sizes and parameters of the two fixed pairs. It is computable, because *f* is. The result has at most the size *g*(*k*), and its parameter is at most *g*(*k*).

</div>

Step 5 is short and surprising: either the input is large, and then the slow factor *f*(*k*) does not matter, or it is small, and then it is already the kernel. But the kernel from this proof has the size *f*(*k*), which is usually exponential. A kernel of *polynomial* size, as in Theorem 24.4, is something better. For VERTEX COVER, one can even reach 2*k* vertices, with methods from linear programming. But for some problems in FPT, there is no kernel of polynomial size, unless every language in NP has polynomially large certificates for the answer *no*, with one advice word for each length (NP ⊆ coNP/poly). For example, this holds for "is there a path with *k* vertices?" [26]. By a theorem like the one of Karp and Lipton (Theorem 30.7), the polynomial hierarchy would then fall down to its third level.

### Check yourself

1. In rule 1, could one also take vertices with *exactly k* neighbors?
2. Theorem 24.4 gives a kernel for VERTEX COVER. Which method do you get if you combine it with Theorem 24.3 (b)? How many steps?

<details><summary>Answers</summary>

1. No. A cover could contain the *k* neighbors and not the vertex. For example, take a star with *k* arms in which each outer vertex has one more edge to a vertex of its own. The *k* outer vertices are a cover. If one takes the center, there are still *k* edges without a common end, so *k* more are needed.
2. First the rules, in polynomial time, and then the search on a graph with at most *k*² edges: about (polynomial in *n*) + (*k* + 1) × $`1.47^k`$ × 3*k*². So the large graph appears only once, and it is not multiplied with the exponential part.

</details>

## 24.4 The same idea inside P: edit distance

A small parameter also helps for problems that are already polynomial. Here is one that you use every day.

The **edit distance** of two texts *a* and *b* is the smallest number of edits that turn *a* into *b*. One edit inserts a character, removes a character, or replaces a character. For `kitten` and `sitting`, the distance is 3.

It is useful to write the two texts above each other, with gaps:

```text
k i t t e n -
s i t t i n g
```

Each column with a difference costs 1. Every sequence of edits gives such a picture with at most the same cost: put each character of *a* that survives above the character of *b* that it has become. The characters that survive keep their order. And each other column needed at least one edit. In the other direction, each picture gives edits with the same cost: one edit for each column with a difference.

So let *D*(*i*, *j*) be the distance of the first *i* characters of *a* and the first *j* characters of *b*. In the best picture, look at the last column. There are three possibilities, so for *i*, *j* ≥ 1:

*D*(*i*, *j*) is the smallest one of
*D*(*i* − 1, *j*) + 1,  *D*(*i*, *j* − 1) + 1,  and *D*(*i* − 1, *j* − 1) + (0 if $`a_i = b_j`$, otherwise 1).

And *D*(*i*, 0) = *i*, *D*(0, *j*) = *j*. This gives a table with (*n* + 1) × (*m* + 1) cells. For two files with a million characters, these are 10¹² cells. That is too much.

But often we only want to know whether the distance is *small*.

<figure>
<img src="../figures/fig24-5.svg" width="680" alt="The table of edit distances for kitten and sitting. The cells more than three away from the diagonal are not needed.">
<figcaption><b>Figure 24.5</b> The table for <code>kitten</code> and <code>sitting</code>. For <i>d</i> = 3, only the cells near the diagonal matter. The path with the colored cells costs 3.</figcaption>
</figure>

<div class="thm" id="thm-24-7" data-status="proved" data-uses="">

**Theorem 24.7 (edit distance with a small answer).** Let *a* and *b* be texts with *n* and *m* characters.

(a) For each *d* ≥ 0, one can decide whether their distance is at most *d*, and calculate it in this case, with at most a constant times (*d* + 1) × (*n* + 1) steps.

(b) If *D* is their distance, one can calculate *D* with at most a constant times (*D* + 1) × (*n* + 1) steps, without knowing *D* in advance.

</div>
<div class="proof">

1. A path through the table goes from the cell (0, 0) to the cell (*n*, *m*). A step to the right or down changes *i* − *j* by 1, and it costs 1. A diagonal step does not change *i* − *j*. So a path that reaches a cell (*i*, *j*) has cost at least |*i* − *j*| there.
2. *(a)* So a path with cost at most *d* uses only cells with |*i* − *j*| ≤ *d*. Calculate only these cells. If a neighbor outside is needed, use *d* + 1 for it. Then each value ≤ *d* at the end is right, and if the real distance is larger than *d*, the result is larger than *d*, too.
3. Each row has at most 2*d* + 1 such cells, and there are *n* + 1 rows. If |*n* − *m*| > *d*, the answer is no at once.
4. *(b)* Try *d* = 1, 2, 4, 8, ... until the answer is yes. The last *d* is less than 2*D* (or 1). The costs grow like 2 + 3 + 5 + ... + (*d* + 1). This sum is smaller than a constant times the last part.

</div>

For *d* = 40 and a million characters, these are about 81 million cells in place of 10¹². In the lab, this takes one or two seconds.

So the time is *n* × *D*: the more similar two files are, the faster it goes. This is exactly the situation of version control. The program `git diff` compares *lines* in place of characters, and its standard method is a relative of Theorem 24.7 (b), found by Eugene Myers in 1986 [6]. It knows only two edits: insert a line and remove a line.

**Two more tricks from practice.** *Memory:* for the distance alone, two rows of the table are enough. For the edits, Daniel Hirschberg found a method in 1975 that also needs only a few rows [27]. It calculates the first half of the table forward and the second half backward, finds the cell in the middle row where the best path crosses, and solves the two smaller problems in the same way. The number of cells only doubles. *Speed:* neighboring cells differ by at most 1. So one can store a column as bits, and calculate 64 cells with a few operations on a 64-bit number (Myers, 1999 [28]).

### Check yourself

1. What happens in Theorem 24.7 (b) if the two texts are completely different?
2. The proof of (a) says "use *d* + 1 for cells outside". Why does this never make the result too small?

<details><summary>Answers</summary>

1. Then *D* is about *n*, and the method needs about *n*² steps, like the full table.
2. By step 1, the real values outside are at least *d* + 1. So the replacement is never larger than the real value, but it is at least *d* + 1. A path through such a cell therefore never gives a value ≤ *d*.

</details>

## 24.5 When the parameter does not seem to help

Not every parameter is a good one.

<div class="thm" id="thm-24-8" data-status="proved" data-uses="21.2 24.2">

**Theorem 24.8 (colors do not help).** Let COLORING be the problem "can one color the graph with *k* colors, such that neighbors have different colors?", with the parameter *k*. If it is in FPT, then P = NP.

</div>
<div class="proof">

Put *k* = 3 into the bound *f*(*k*) × (|*x*| + 1)$`^c`$. The number *f*(3) is a constant. So 3-COLORING would be in P. But it is NP-complete (Theorem 21.2).

</div>

For CLIQUE, this argument does not work: for each fixed *k*, one can try all groups of *k* vertices in about $`n^k`$ steps, which is polynomial. The question is whether *k* can leave the exponent. For this, we need translations that keep the parameter small.

<div class="thm" id="thm-24-9" data-status="definition" data-uses="24.2">

**Definition 24.9 (translation that keeps parameters small).** Let *L* and *K* be problems with a parameter. A program translates *L* into *K* **with small parameters** if it turns each pair (*x*, *k*) into a pair (*x*′, *k*′) in at most *f*(*k*) × (|*x*| + 1)$`^c`$ steps, with the same answer, such that *k*′ ≤ *g*(*k*). Here *f* and *g* are computable functions, and *c* is a constant.

</div>

If *K* is in FPT, then so is *L*: translate, and decide the result. (We may assume that the function in the bound for *K* grows with *k*.) The translation from CLIQUE to INDEPENDENT SET in Theorem 21.1 keeps *k*. So one of these two is in FPT if and only if the other one is. The translation from INDEPENDENT SET to VERTEX COVER changes *k* to *n* − *k*, so it is not of this kind.

Here is a problem that looks completely different.

**SHORT.** Given a nondeterministic Turing machine *N* with one tape (its rules are the input) and a number *k*: can *N*, started on the empty tape, accept after at most *k* steps?

<div class="thm" id="thm-24-10" data-status="proved" data-uses="12.5 24.9">

**Theorem 24.10 (cliques and short runs).** There is a translation from CLIQUE into SHORT with small parameters. So if SHORT with the parameter *k* is in FPT, then CLIQUE is, too.

</div>
<div class="proof">

1. Given a graph with *n* vertices and a number *k*. If *k* > *n*, write a machine that never accepts. If *k* = 0, write one that accepts at once. Otherwise, build a machine *N* whose tape alphabet contains the *n* vertices as letters.
2. *N* first writes *k* letters, and it guesses each one. This takes *k* steps.
3. Then, for each *i* from 1 to *k*, it goes to the *i*-th letter, remembers it in its state, and goes through all other letters. At each one, it tests with its rules whether this vertex is a neighbor of the remembered one. If not, this run ends without accepting. (A vertex is not its own neighbor. So the same letter twice also fails.)
4. For each *i*, this takes at most 4*k* steps. So all together, there are at most *k* + 4*k*² + 1 ≤ 6*k*² steps. Let the new parameter be 6*k*².
5. The state contains *i*, the position, a vertex, and a constant number of phases. So there are at most a constant times *n* × *k*² states, and *n* + 1 letters. The machine can be written in polynomial time.
6. *N* can accept if and only if the graph has a clique with *k* vertices.

</div>

The class of all problems that can be translated into SHORT with small parameters has the name **W[1]**. So CLIQUE is in W[1]. The opposite direction is harder:

<div class="thm" id="thm-24-11" data-status="cited" data-uses="24.9 24.10">

**Theorem 24.11 (Downey and Fellows; with Cai and Chen).** There is also a translation from SHORT into CLIQUE with small parameters. So CLIQUE and INDEPENDENT SET are **W[1]-complete**: if one of them is in FPT, then every problem in W[1] is. (Rod Downey and Michael Fellows, 1995 [7]; for machines, with Liming Cai and Jianer Chen, 1997 [8].)

</div>

Is SHORT in FPT? A machine with *n* rules can choose among up to *n* possibilities in each step, so there are up to $`n^k`$ runs. To decide it with *f*(*k*) × $`n^c`$ steps, one would have to understand the runs without following them. Nobody knows how. So "W[1]-complete" is a sign that a parameter does not help, in the same sense as "NP-complete" is a sign against polynomial methods. It is not a proof.

### Check yourself

1. Your manager wants a method that finds 12 people in a company of 5000 such that each two of them have worked together. What do you say?
2. Is LONG PATH, "is there a path with *k* different vertices?", like CLIQUE? Look it up after you have a guess.

<details><summary>Answers</summary>

1. This is CLIQUE with *k* = 12, so no method with *f*(*k*) × $`n^c`$ is known. Trying all groups is hopeless (about 5 × 10³⁵). But real data is not the worst case. For example, most people have worked with few others: if each one has at most 100 partners, search only among the partners of each person. Then the number of partners is the small parameter.
2. No, it is in FPT. A beautiful method colors the vertices at random with *k* colors and then looks for a path with all colors, with a table. (Noga Alon, Raphael Yuster, and Uri Zwick, 1995 [9].)

</details>

## 24.6 Must it be quadratic?

Now to problems inside P. The full table for the edit distance needs *n*² steps. This method is known since the 1970s, and the only improvements for the general case are factors like log *n* or (log *n*)², for a fixed alphabet [10]. Is there a method with $`n^{1.9}`$ steps?

Nobody can prove a lower bound like this (see Chapter 20: not even for SAT). So one does what one did for NP: *translate*. Around 2005, Ryan Williams found a translation that goes from SAT to a quadratic problem [11].

<div class="thm" id="thm-24-12" data-status="definition" data-uses="">

**Definition 24.12 (orthogonal vectors).** A **vector** of dimension *d* is a list of *d* bits. Two vectors are **orthogonal** if there is no place at which both have a 1. ORTHOGONAL VECTORS: given two lists with *N* vectors each, all of dimension *d*. Is there a vector in the first list that is orthogonal to a vector in the second list?

</div>

Trying all pairs takes about *N*² × *d* steps.

<div class="thm" id="thm-24-13" data-status="proved" data-uses="20.8 24.12">

**Theorem 24.13 (from SAT to vectors; Williams).** Let *ε* > 0. If there is a method that decides ORTHOGONAL VECTORS with at most a constant times $`N^{2-\varepsilon}`$ × *p*(*d*) steps, where *p* is a polynomial, then one can decide whether a formula with *n* variables and *m* clauses (of any length, without repeated literals) is satisfiable with at most $`2^{(1-\varepsilon/2)n}`$ × *q*(*n* + *m*) steps, for some polynomial *q*.

</div>
<div class="proof">

*Idea.* Cut the variables into two halves. A solution is a pair: a choice for the first half and a choice for the second half.

1. We may assume that *n* is even (otherwise, add a variable that is not used). For each of the $`N = 2^{n/2}`$ choices for the first *n*/2 variables, write a vector with one place for each clause. The bit is 0 if this choice already makes the clause true, and 1 if it does not.
2. Do the same for the choices for the other *n*/2 variables. This gives the second list.
3. Two choices together make all clauses true if and only if for each clause, at least one of them makes it true. So at each place, at least one of the two bits is 0. This means: the vectors are orthogonal.
4. So the formula is satisfiable if and only if there is an orthogonal pair. The lists have $`N = 2^{n/2}`$ vectors of dimension *m*. The method needs at most a constant times $`N^{2-\varepsilon} p(m) = 2^{(n/2)(2-\varepsilon)} p(m) = 2^{(1-\varepsilon/2)n} p(m)`$ steps. (For odd *n*, the additional variable costs at most a factor 2.) To write the lists takes about $`2^{n/2}`$ steps, times a polynomial. This is not more, because *ε* ≤ 1: every method must at least read the lists.

</div>

<figure>
<img src="../figures/fig24-6.svg" width="680" alt="Four choices for x and y, and four choices for z and w. Each choice becomes a vector with one bit per clause.">
<figcaption><b>Figure 24.6</b> The translation for (<i>x</i> ∨ <i>y</i>) ∧ (¬<i>x</i> ∨ <i>z</i>) ∧ (¬<i>y</i> ∨ ¬<i>z</i>) with four variables <i>x</i>, <i>y</i> | <i>z</i>, <i>w</i>. The colored vectors are orthogonal. So the choice <i>x</i> true, <i>y</i> false, <i>z</i> true, <i>w</i> false is a solution.</figcaption>
</figure>

This translation makes the input *exponentially longer*. For NP-completeness, it would be useless. But here, we count exactly, and exponential time is allowed.

From vectors, one can go on. Here is an example with graphs (Liam Roditty and Virginia Vassilevska Williams, 2013 [12]). The **diameter** of a graph is the largest distance between two of its nodes. To calculate it, one usually starts a search from each node. With *s* nodes and edges, this takes about *s*² steps.

<div class="thm" id="thm-24-14" data-status="proved" data-uses="24.12 24.13">

**Theorem 24.14 (from vectors to diameters).** Two lists with *N* vectors of dimension *d* ≥ 1 can be turned into a graph with 2*N* + *d* + 2 nodes and at most 2*Nd* + 2*N* + 2*d* + 1 edges, whose diameter is 3 if there is an orthogonal pair, and otherwise 2.

So if there is a method that can tell the diameters 2 and 3 apart in $`O(s^{2-\varepsilon})`$ steps for graphs with *s* nodes and edges, then ORTHOGONAL VECTORS has a method as in Theorem 24.13, and SAT, too.

</div>
<div class="proof">

1. *The nodes:* one node for each vector *a* of the first list and each vector *b* of the second list, one node for each place 1, ..., *d*, and two more nodes *p* and *q*.
2. *The edges:* each vector is joined to the places at which it has a 1. All *a* are joined to *p*. All *b* are joined to *q*. All places are joined to *p* and to *q*. And *p* is joined to *q*.
3. *Distances that are at most 2.* Two vectors of the first list: over *p*. A vector *a* and a place: over *p*. Two places: over *p*. *a* and *q*: over *p*. In the same way for *b*, with *q*. Between *p*, *q*, and the places, there are edges.
4. *A pair a, b.* There is no edge between them, so the distance is at least 2. The way *a*, *p*, *q*, *b* has length 3. The distance is 2 if and only if they have a common neighbor. *p* is not a neighbor of *b*, and *q* is not a neighbor of *a*. So the common neighbor is a place at which both have a 1. This exists if and only if they are not orthogonal.
5. So the diameter is 3 if there is an orthogonal pair. Otherwise, all distances are at most 2, and the distance between an *a* and a *b* is exactly 2.
6. *The time.* The graph has *s* ≤ 12*Nd* nodes and edges. So $`s^{2-\varepsilon}`$ is at most a constant times $`N^{2-\varepsilon} d^2`$. To build the graph takes about *Nd* steps. This is not more, because *ε* ≤ 1, as in Theorem 24.13.

</div>

<figure>
<img src="../figures/fig24-7.svg" width="680" alt="Nodes for the vectors a1, a2, b1, b2, the places 1, 2, 3, and two more nodes p and q.">
<figcaption><b>Figure 24.7</b> The graph for two lists with two vectors of dimension 3. The vectors 110 and 001 are orthogonal. The colored way between them has length 3, and there is no shorter one.</figcaption>
</figure>

In the same spirit, but with much more work:

<div class="thm" id="thm-24-15" data-status="cited" data-uses="24.7 24.13">

**Theorem 24.15 (Backurs and Indyk, 2015 [13]).** If the edit distance of two texts of length *n* can be calculated in $`O(n^{2-\delta})`$ steps for some *δ* > 0, then there is an *ε* > 0 such that the satisfiability of formulas with *n* variables and *m* clauses can be decided in $`2^{(1-\varepsilon)n}`$ × *q*(*m*) steps, for some polynomial *q*. In fact, they show more: such a method would decide ORTHOGONAL VECTORS in $`N^{2-\delta}`$ × *p*(*d*) steps, for some polynomial *p*.

</div>

All these theorems have the form "*if* this is fast, *then* SAT is fast". They are proved, and they stay true, whatever is discovered about SAT.

### Check yourself

1. Two lists: 1100, 1010 and 0110, 0101. Is there an orthogonal pair?
2. Somebody finds a method for the diameter with $`s^{1.9}`$ steps. What follows from Theorems 24.13 and 24.14?
3. Somebody finds a method for SAT with $`1.5^n`$ steps. What follows for the diameter?

<details><summary>Answers</summary>

1. 1100 and 0110 share the second place. 1100 and 0101 share the second one. 1010 and 0110 share the third one. 1010 and 0101 are orthogonal.
2. *ε* = 0.1. So SAT with *n* variables can be decided in $`2^{0.95n}`$ steps, which is about $`1.93^n`$, times a polynomial. As far as is known, this would be new for clauses of any length.
3. Nothing. The theorem goes only in the other direction.

</details>

## 24.7 A hypothesis in doubt

If a translation from SAT shows that a quick method for *X* gives a quick method for SAT, then *X* is slow, *if SAT is slow*. So one needs an assumption that says how slow SAT is. P ≠ NP is too weak for this. It does not even exclude $`n^{\log n}`$.

In 1999, Russell Impagliazzo and Ramamohan Paturi wrote down two hypotheses [14]. Let *n* be the number of variables.

- **Exponential time hypothesis (ETH):** there is a constant *c* > 1 such that no method decides 3-SAT in $`c^n`$ steps (times a polynomial).
- **Strong version (SETH):** for each *c* < 2, there is a *k* such that no method decides *k*-SAT in $`c^n`$ steps (times a polynomial).

One theorem made the first one very useful. It says that only formulas with few clauses matter:

<div class="thm" id="thm-24-16" data-status="cited" data-uses="20.8">

**Theorem 24.16 (sparsification; Impagliazzo, Paturi, and Zane, 2001 [15]).** For each *k* and each *ε* > 0, there is a constant *C* such that each formula with *n* variables and at most *k* literals per clause can be turned into at most $`2^{\varepsilon n}`$ formulas with the same variables and at most *C* × *n* clauses each, again with at most *k* literals per clause. The formula is satisfiable if and only if one of the new formulas is. The time is at most $`2^{\varepsilon n}`$ times a polynomial.

</div>

Why is this important? The translation from 3-SAT to INDEPENDENT SET in Chapter 21 makes 3*m* vertices for *m* clauses. A formula may have *n*³ clauses. So one learns only little about $`c^{\text{vertices}}`$. But after sparsification, *m* ≤ *C* × *n*, and the graph has at most 3*Cn* vertices. So if INDEPENDENT SET could be solved in $`c^v`$ steps for *every* *c* > 1 (*v* is the number of vertices), then 3-SAT, too. Many NP-complete problems are connected in this way. ETH also says something about parameters: if it were true, CLIQUE would have no method with *f*(*k*) × $`n^{g(k)}`$ steps, where *g*(*k*)/*k* comes as close to 0 as one likes.

On this ground, a large building was made. Hundreds of papers proved: "under ETH, this method is the best possible", or "under SETH, the edit distance needs about *n*² steps". The best known methods agreed with the predictions again and again. This looked like strong evidence.

<figure>
<img src="../figures/fig24-8.svg" width="680" alt="Arrows between problems. SAT leads to orthogonal vectors, and this leads to diameter and edit distance. 3-SAT leads to independent set and coloring.">
<figcaption><b>Figure 24.8</b> What leads to what. An arrow from <i>X</i> to <i>Y</i> means: a quick method for <i>Y</i> gives a quick method for <i>X</i>. So a quick method for SAT says nothing about the problems on the right.</figcaption>
</figure>

**What happened in October 2026.** We write this on December 25, 2026. The story is only weeks old, so read it with this date in mind.

- On October 5, Josh Alman and Virginia Vassilevska Williams announced faster methods for two other problems of this kind, in a preprint [16]: *3SUM* (are there three numbers in a list of whole numbers with the sum 0?) in $`O(n^{1.9992})`$ steps, and the shortest paths between all pairs of nodes, with whole numbers as lengths, in $`O(n^{2.9995})`$. (The numbers may be at most a polynomial in *n*.) For both problems, a hypothesis had said that this is impossible. The method was found by an AI model of the company Anthropic.
- On October 26, the companies OpenAI and Anthropic each announced a method for 3-SAT, found by their AI models. They claim that it needs fewer than $`c^n`$ steps for *every* *c* > 1 and all large *n* [17], [18]. If they are right, ETH is false, and SETH, too. Why SETH? Take formulas with at most *k* literals per clause. By Theorem 24.16, we may assume at most *Cn* clauses. Cut the long clauses with new variables (Theorem 20.10). This gives a 3-SAT formula with at most a constant times *n* variables. A method that is faster than *every* $`c^n`$ does not care about this constant.
- For both methods, a proof in the language of the proof assistant Lean was published, and it is reported to pass the check. For the one of OpenAI, a few people report that they have run the check again on their own computers [17]. Ryan Williams, one of the best experts for such methods, wrote notes with his own proof that SETH fails, and says that both hypotheses are false [29]. (He also says that an AI model helped much with a part of the text.) Impagliazzo himself now speaks of the hypothesis as wrong [18]. We have found no review by a journal yet. So in this book, we use neither ETH nor its negation in any proof.

**What would this mean?** Go through the claims one by one.

| Claim | State in December 2026 |
|---|---|
| "If the edit distance is subquadratic, SAT is faster than $`2^n`$" (24.15) | a theorem, untouched |
| "So no method for the edit distance needs only $`n^{2-\delta}`$ steps, for a fixed *δ* > 0" | the reasons were SETH and the hypothesis for orthogonal vectors. If the announced methods are right, the first reason is gone. The second one still stands. So it is open, with less evidence |
| the hypothesis for orthogonal vectors: no method with $`N^{2-\varepsilon}`$ × *p*(*d*) | not refuted. In the article [18], Impagliazzo expects that it will fall soon |
| CLIQUE is not in FPT | open. ETH was one reason to believe it, and this reason is now in doubt. That it is W[1]-complete stays true |
| P ≠ NP | open, as before. The announced methods are far from polynomial |
| SAT solvers in practice | no change today. By the estimates so far, the announced methods would win only for inputs of astronomical size. One paper improves a method, and still estimates about 2⁴²⁰ clauses, for one kind of formulas [19]. Some ideas may become useful later |

There is a lesson in this about evidence. "Hundreds of problems, and no better method for any of them" is not hundreds of independent facts, if all problems are connected by translations. It is closer to *one* fact: many people looked, and did not find it. This is also the kind of evidence that we have for P ≠ NP.

### Check yourself

1. A paper from 2020 says: "Under SETH, problem *X* has no method with $`n^{1.99}`$ steps." What is still worth something in this paper?
2. Suppose that ETH is false. Why does this not show that P = NP?

<details><summary>Answers</summary>

1. The translation from SAT (or from orthogonal vectors) to *X*. It still shows how the problems are connected: a quick method for *X* would give a quick method for the other problem. If the announcements are right, the conclusion "*X* is slow" has lost its reason, unless the paper starts from orthogonal vectors. That hypothesis still stands in December 2026.
2. Between polynomial and $`c^n`$, there is much room. For example, $`2^{n/\log n}`$ is smaller than $`c^n`$ for every *c* > 1 and all large *n*, but it is larger than every polynomial.

</details>

## From idea to use

**Version control and databases.** A relative of Theorem 24.7 is at work whenever you type `git diff`. The documentation of Git names the method of Myers as the default [20]. The database PostgreSQL has a function `levenshtein_less_equal(a, b, max_d)`. Its documentation calls it "an accelerated version" for the case that only small distances are of interest [21]. This is part (a) of the theorem, as a function in a product.

**Rules before the search.** In industry, optimization programs such as Gurobi solve planning problems with whole numbers. Before the real search, they use a long list of rules that make the problem smaller, called *presolve*. Four authors at Gurobi and one at the University of Erlangen-Nürnberg described and measured these rules in a paper in 2020 [22]. Usually, one has no guarantee for the size of the rest. A kernel is such a set of rules *with* a guarantee.

**Compilers.** The programs that people write have a structure that is close to a tree. One can measure this with a number, the *treewidth*. Mikkel Thorup showed in 1998 that structured programs have a small treewidth, and gave the bound 6 for C without `goto` [23]. In 2020, a paper corrected this: there is an example with 7 [30]. For the methods, only one thing matters: the number is a small constant. Many hard graph problems are in FPT with this parameter, also the choice of registers for variables. Such a method was built into SDCC, a free C compiler for small processors [24].

**Where the hypotheses were used.** Lower bounds under ETH or SETH have no direct use in products. They told researchers where *not* to search. If the announcements of October 2026 are right, a part of this advice was wrong.

**What has no practical use.** For some problems, "in FPT" is known only through very deep theorems about graphs, with functions *f* that are far too large for any computer.

## Summary

- A method with cases has a number of ends that one can calculate from the sizes of the cases. For 3-SAT, three cases give $`1.84^n`$.
- FPT means *f*(*k*) × (polynomial): the parameter does not stand in the exponent of the input size. VERTEX COVER is in FPT, with $`2^k`$ or $`1.47^k`$ cases.
- A kernel is a small rest with the same answer. A decidable problem is in FPT if and only if it has a kernel.
- The edit distance *D* of two texts can be calculated in *O*(*n* × *D*) steps.
- CLIQUE is W[1]-complete. So probably the parameter *k* does not help there.
- SAT can be translated into quadratic problems. A clearly subquadratic method for orthogonal vectors, the diameter, or the edit distance gives a faster method for SAT.
- In October 2026, two companies announced methods that would make ETH and SETH false, the hypotheses that turned these translations into lower bounds. The translations stay true. If the methods are right, the lower bounds that depend only on ETH or SETH have lost their ground. The hypothesis for orthogonal vectors still stands (December 2026).

*To read more.* The book *Parameterized Algorithms* [25] has 600 pages about parameters, and it uses ETH in several chapters. We leave out: treewidth, the proofs that some kernels cannot be small, the classes above W[1], and the proofs of Theorems 24.11, 24.15, and 24.16.

## Lab 24: Small parameters and quadratic problems

**Goal.** Solve vertex cover for large graphs, compare texts with a million characters, and turn formulas into graphs. **Time:** about 3 hours. You can stop after each part. **Files:** [lab-24.zip](https://leorium.com/toc/downloads/lab-24.zip). Unpack it, and open a terminal in its folder.

```bash
sh run.sh
```

**Part 1. Predictions (10 minutes).** Fill in `predict.h`.

**Part 2. Cover (30 minutes).** Write `cover` with two cases for each edge.

**Part 3. Kernel (45 minutes).** Write `kernel` with the three rules. *Hint:* after one step with rule 1, *k* is smaller. So other vertices can have more than *k* neighbors now.

**Part 4. Edit distance (50 minutes).** Write `distance` with memory for one row only. *Hint:* the cell (*i*, *j*) can be stored at the place *j* − *i* + *d*. Where are its three neighbors then?

**Part 5. From formulas to graphs (45 minutes).** Write `split` and `far`.

**Questions to answer afterward.** (a) In the test with 400 vertices and *k* = 14, how many ends can your search tree have at most? How many groups of 14 vertices are there? (b) How could `distance` find the edits themselves, and not only their number? What does this cost in memory? (c) Use `split` and `far` as a SAT solver for 24 variables, with a search from each node. Compare the work with trying all 2²⁴ choices. Who wins, and why?

<details><summary>Solution and answers (open after trying)</summary>

```c
/* gone[v]: v is in the cover. Look for an edge that is not covered, beginning at vertex u. */
static int search(const Graph *g, int k, unsigned char *gone, int u) {
    for (; u < g->n; u++) {
        if (gone[u]) continue;
        for (int v = u + 1; v < g->n; v++) if (g->edge[u][v] && !gone[v]) {
            if (k == 0) return 0;
            gone[u] = 1; if (search(g, k - 1, gone, u + 1)) return 1; gone[u] = 0;
            gone[v] = 1; if (search(g, k - 1, gone, u)) return 1; gone[v] = 0;
            return 0;                                   /* one of the two must be in the cover */
        }
    }
    return 1;
}
int cover(const Graph *g, int k, unsigned char *in) { memset(in, 0, (size_t)g->n); return search(g, k, in, 0); }
```

```c
int kernel(Graph *g, int k) {
    static int degree[MAX_V]; static unsigned char out[MAX_V];
    for (int v = 0; v < g->n; v++) { out[v] = 0; degree[v] = 0; for (int u = 0; u < g->n; u++) degree[v] += g->edge[v][u]; }
    for (int again = 1; again; ) {
        again = 0;
        for (int v = 0; v < g->n; v++) if (!out[v] && degree[v] > k) {      /* rule 1: v must be in the cover */
            if (k == 0) return -1;
            out[v] = 1; k--; again = 1;
            for (int u = 0; u < g->n; u++) if (g->edge[v][u] && !out[u]) degree[u]--;
            degree[v] = 0;
        }
    }
    int edges = 0; for (int v = 0; v < g->n; v++) { if (out[v]) continue; edges += degree[v]; if (degree[v] == 0) out[v] = 1; }     /* rule 2 */
    if (edges / 2 > k * k) return -1;                                       /* rule 3 */
    int m = 0; static int old[MAX_V]; for (int v = 0; v < g->n; v++) if (!out[v]) old[m++] = v;
    for (int i = 0; i < m; i++) for (int j = 0; j < m; j++) g->edge[i][j] = g->edge[old[i]][old[j]];
    g->n = m;
    return k;
}
```

```c
/* Row i of the table, but only the cells j = i - d ... i + d. Cell j is at the place j - i + d. */
int distance(const char *a, const char *b, int d) {
    const long n = (long)strlen(a), m = (long)strlen(b), wide = 2L * d + 1, big = (long)d + 1;
    if (n - m > d || m - n > d) return -1;
    long *row = malloc((size_t)(wide + 1) * sizeof *row);
    for (long p = 0; p <= wide; p++) { const long j = p - d; row[p] = p < wide && j >= 0 && j <= m ? j : big; }
    for (long i = 1; i <= n; i++) for (long p = 0; p < wide; p++) {
        const long j = i + p - d;
        if (j < 0 || j > m) { row[p] = big; continue; }
        long best = row[p + 1] + 1;                                         /* remove a[i-1]: cell (i-1, j) */
        if (j > 0) {
            const long same = row[p] + (a[i - 1] != b[j - 1]), insert = p > 0 ? row[p - 1] + 1 : big;
            if (same < best) best = same;
            if (insert < best) best = insert;
        }
        row[p] = best < big ? best : big;
    }
    const long last = row[m - n + d]; free(row); return last <= d ? (int)last : -1;
}
```

```c
/* One list for the variables first+1 ... first+count: coordinate c is 1 if the choice does NOT make clause c true. */
static unsigned char *half(const Formula *f, int first, int count) {
    unsigned char *all = malloc(((size_t)1 << count) * (size_t)f->clauses);
    for (int choice = 0; choice < 1 << count; choice++) for (int c = 0; c < f->clauses; c++) {
        int made_true = 0;
        for (const int *l = f->clause[c]; *l; l++) { const int x = abs(*l) - 1 - first; if (x >= 0 && x < count && (choice >> x & 1) == (*l > 0)) made_true = 1; }
        all[(size_t)choice * (size_t)f->clauses + (size_t)c] = !made_true;
    }
    return all;
}
void split(const Formula *f, Vectors *v) {
    const int left = f->vars / 2, right = f->vars - left;
    v->na = 1 << left; v->nb = 1 << right; v->dim = f->clauses; v->a = half(f, 0, left); v->b = half(f, left, right);
}
```

```c
Net *far(const Vectors *v) {
    const int first_b = v->na, first_c = first_b + v->nb, x = first_c + v->dim, y = x + 1;
    Net *g = new_net(y + 1);
    for (int i = 0; i < v->na; i++) { join(g, i, x); for (int c = 0; c < v->dim; c++) if (v->a[i * v->dim + c]) join(g, i, first_c + c); }
    for (int i = 0; i < v->nb; i++) { join(g, first_b + i, y); for (int c = 0; c < v->dim; c++) if (v->b[i * v->dim + c]) join(g, first_b + i, first_c + c); }
    for (int c = 0; c < v->dim; c++) { join(g, x, first_c + c); join(g, y, first_c + c); }
    join(g, x, y);
    return g;
}
```

The predictions are 0, 0, 1, and 0. For the third one: 11 cells in each of about 1000 rows.

(a) At most 2¹⁴ = 16,384. There are about 2 × 10²⁵ groups. (b) Keep all rows of the band: about (2*d* + 1) × *n* cells. Then go back from the last cell, each time to a neighbor from which the value came. (Hirschberg's method in Section 24.4 needs less memory.) (c) Trying all choices wins. The graph has about 2 × 2¹² nodes, and up to 2 × 2¹² × *m* edges, where *m* is the number of clauses. A search from each node costs about 2²⁶ × *m*, and random access to memory. The translation shows a connection. It is not meant as a method.

</details>

## Quiz 24

Allow 100 minutes, on paper. The facts in questions 5, 6, 8, and 9 are standard in this field.

1. A method has two cases, which decide 2 and 3 variables. Give the equation for the base *c*, and find *c* with one digit after the point.
2. True or false? (a) $`n^k`$ × $`2^k`$ is of the form that FPT needs. (b) $`2^{2^k}`$ × *n*³ is of this form. (c) $`(n + k)^3`$ is, too. (d) $`n^{\sqrt{k}}`$ is, too.
3. Use the rules of Theorem 24.4 for the graph with the edges 1–2, 1–3, 1–4, 1–5, 5–6, 6–7 and *k* = 3, and then for *k* = 2.
4. Fill in the band of the table for `abcde` and `acdef` with *d* = 2. What is the distance?
5. TRIANGLES: can one remove at most *k* vertices from a graph such that no triangle is left? Show that it is in FPT.
6. HITTING SET with sets of size at most 3: given sets with at most 3 elements each, choose at most *k* elements such that each set contains at least one of them. Give (a) a method with $`3^k`$ cases, and (b) a kernel rule for elements that are contained in very many sets. Why is it right?
7. *Find the flaw.* "INDEPENDENT SET is in FPT with the parameter *k*. For by Theorem 24.3, I can find the smallest cover in $`1.47^{k'}`$ × polynomial steps, where *k*′ is its size, and the rest is a largest independent set. The number *k*′ is the parameter."
8. Show: a problem with a parameter that has a method with $`(\log n)^k`$ × *n* steps (*n* ≥ 2) is in FPT. *Hint:* compare log *n* with a function of *k*.
9. *k*-ORTHOGONAL: given *k* lists with *N* vectors each, is there one vector from each list such that at each place, at least one of the *k* chosen vectors has a 0? Generalize Theorem 24.13: what follows for SAT from a method with $`N^{k-\varepsilon}`$ × *p*(*d*) steps?
10. *Compare.* You need the edit distance of (a) two DNA sequences with 3 × 10⁹ letters each that differ in about 0.1 percent of the places, (b) two random texts with 10⁵ letters. For each, estimate the number of cells for the full table and for Theorem 24.7 (b).
11. *Transfer.* A service checks whether a new user name is too similar to one of 10 million existing names (distance at most 1). Comparing with all names one after the other is too slow. Find a method in the spirit of this chapter. *Hint:* cut a name into two halves.
12. *Judge.* A colleague writes in a design document: "This cannot be done in less than quadratic time; that is proved." The source is a paper from 2017 with a lower bound under SETH. Write a better sentence, and say what you would do about the design.

<details><summary>Answers (open after finishing the whole quiz)</summary>

1. $`c^{-2} + c^{-3} = 1`$, so *c*³ = *c* + 1. For *c* = 1.3: 2.197 < 2.3. For *c* = 1.4: 2.744 > 2.4. So *c* is between them, about 1.32, or 1.3 with one digit.

2. (a) False: *k* is in the exponent of *n*. (b) True. (c) True: (*n* + *k*)³ ≤ (*n* + 1)³ × (*k* + 1)³. (d) False: the exponent of *n* still grows with *k*.

3. *k* = 3: the vertex 1 has 4 > 3 neighbors. Take it, *k* = 2. The rest has the edges 5–6 and 6–7. The vertex 6 has 2 neighbors, not more than 2. The vertices 2, 3, 4 have no edges and go away. 2 edges ≤ 4. The rest is 5, 6, 7 with *k*′ = 2, and the answer is yes. For *k* = 2: take 1, *k* = 1. Now 6 has 2 > 1 neighbors. Take it, *k* = 0. No edge is left. So *k*′ = 0, the empty graph, and the answer is yes with {1, 6}.

4. Cells with |*i* − *j*| ≤ 2. The rows are: 0 1 2 (*i* = 0); 1 0 1 2 (*i* = 1); 2 1 1 2 3 (*i* = 2); 2 1 2 3 3 (*i* = 3, *j* = 1 to 5); 2 1 2 3 (*i* = 4, *j* = 2 to 5); 2 1 2 (*i* = 5, *j* = 3 to 5). (With *d* + 1 = 3 in place of larger values.) The distance is 2: remove `b`, and insert `f` at the end.

5. Look for a triangle. If there is none, say yes. If there is one and *k* = 0, say no. Otherwise, one of its three vertices must be removed: three cases with *k* − 1 each. So there are at most $`3^k`$ ends, and finding a triangle takes at most *n*³ steps. The total time is a constant times $`3^k`$ × *n*³ (times *k* + 1).

6. (a) Take a set that is not hit. One of its at most 3 elements must be chosen: at most three cases, depth *k*. (b) If two elements *u* and *v* are together in more than *k* sets {*u*, *v*, *w*} with different *w*, then every solution contains *u* or *v* (otherwise it needs all these *w*). So add the set {*u*, *v*} and remove these sets. After that, each pair is in at most *k* sets of size 3. If now one element *u* is in more than *k*² sets of size 3 or in more than *k* sets of size 2, it must be chosen: without *u*, one needs to hit more than *k*² pairs {*v*, *w*}, but each element is in at most *k* of them, so *k* elements hit at most *k*² of them. (For sets of size 2, more than *k* single elements.) Remove elements that are in no set, and if a set has one element, take it. Then the rest has at most *k*³ + *k*² sets that *k* elements can hit, and at most *k* sets with one element. If there are more, the answer is no.

7. The method is right, but the parameter is a different one. The time depends on the size of the *cover*, *k*′ = *n* − (size of the independent set). For INDEPENDENT SET with the parameter *k*, one needs a bound with the size *k* of the *independent set*. If *k* is small, *k*′ is nearly *n*, and the time is about $`1.47^n`$.

8. If log₂ *n* ≤ *k*², then $`(\log_2 n)^k \le k^{2k}`$, and this is a function of *k* (for *k* ≥ 1). If log₂ *n* > *k*², then *k* < $`\sqrt{\log_2 n}`$, so $`(\log_2 n)^k = 2^{k \log_2\log_2 n} \le 2^{\sqrt{\log_2 n}\,\log_2\log_2 n}`$. For *L* ≥ 1, the number $`\sqrt{L}\,\log_2 L`$ is at most *L* + 1. (The difference to *L* is largest near *L* = 9, where it is about 0.5.) So this is at most 2*n*, and the time is at most ($`k^{2k}`$ + 2) × *n*² in all cases.

9. Cut the variables into *k* groups of *n*/*k*. Each list has $`N = 2^{n/k}`$ vectors, with a 1 for each clause that the choice does not make true. A method with $`N^{k-\varepsilon}`$ × *p*(*d*) steps gives $`2^{(n/k)(k-\varepsilon)} = 2^{(1-\varepsilon/k)n}`$ steps for SAT, times a polynomial. (Add unused variables until *n* is divisible by *k*. The chosen vectors have a 0 at each place if and only if each clause is made true by at least one group. To write the lists takes about $`2^{n/k}`$ steps. This is not more than the bound, because *ε* ≤ *k* − 1: the method must read the lists.)

10. (a) Full: 9 × 10¹⁸ cells. The distance *D* is about 3 × 10⁶. With *d* up to at most 2*D* and 2*d* + 1 cells in each row, the last attempt needs up to about 4 × 10¹⁶ cells. This is better, but still far too much. (Programs for DNA first look for exact common pieces and use the band only between them.) (b) Full: 10¹⁰ cells, a few seconds to a minute. Random texts are very different, so *D* is a large part of *n*, and part (b) needs even more cells than the full table. Use the full table, with one row in memory, and with the method that calculates 64 cells at once: then it takes about a second.

11. If two names have distance at most 1, then the one edit is in the first half or in the second half of the existing name. So one half is unchanged: the new name begins with the first half of the existing name, or it ends with its second half. Store each existing name in two hash tables, under (first half, length) and under (second half, length). For a new name with length *l*, look for existing names with the lengths *l* − 1, *l*, *l* + 1: take the beginning and the end of the new name with the fitting length. This gives 6 lookups. Check the candidates with Theorem 24.7 (a) and *d* = 1. The small parameter *d* = 1 has replaced 10 million comparisons. (Short halves are a weak point: many names begin with the same three letters. Then the list of candidates is long, and one needs a better key for short names.)

12. For example: "No method that is clearly faster than quadratic is known. A paper from 2017 showed that one would give a faster method for SAT. The hypothesis that made this a lower bound (SETH) is reported as refuted since October 2026. A weaker reason, the hypothesis for orthogonal vectors, still stands, if the paper uses it. So it is open whether a faster method exists." For the design: nothing changes today, because no better method is known. But look for a small parameter in the real data, do not write "impossible" into the document, and put the component behind an interface so that it can be exchanged.

If you missed question 1 or 5, reread Sections 24.1 and 24.2; for 2, 7, and 8, 24.2 and 24.5; for 3 and 6, 24.3; for 4, 10, and 11, 24.4; for 9, 24.6; and for 12, 24.7.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| fixed-parameter tractable (FPT) | 固定參數可解 | edit distance | 編輯距離 |
| parameter | 參數 | orthogonal vectors | 正交向量 |
| kernel (small rest) | 核（化簡後的小實例） | diameter | 直徑 |
| branching (method with cases) | 分支法 | exponential time hypothesis | 指數時間假設 |

## References

1. Uwe Schöning, "A Probabilistic Algorithm for k-SAT and Constraint Satisfaction Problems", *FOCS* 1999, pp. 410–414. [doi:10.1109/SFFCS.1999.814612](https://doi.org/10.1109/SFFCS.1999.814612).
2. Thomas Dueholm Hansen, Haim Kaplan, Or Zamir, and Uri Zwick, "Faster k-SAT Algorithms Using Biased-PPSZ", *STOC* 2019, pp. 578–589. [doi:10.1145/3313276.3316359](https://doi.org/10.1145/3313276.3316359).
3. Jianer Chen, Iyad A. Kanj, and Ge Xia, "Improved Upper Bounds for Vertex Cover", *Theoretical Computer Science* 411, 2010, pp. 3736–3756. [doi:10.1016/j.tcs.2010.06.026](https://doi.org/10.1016/j.tcs.2010.06.026).
4. David G. Harris and N. S. Narayanaswamy, "A Faster Algorithm for Vertex Cover Parameterized by Solution Size", 2022. [arXiv:2205.08022](https://arxiv.org/abs/2205.08022).
5. Jonathan F. Buss and Judy Goldsmith, "Nondeterminism within P", *SIAM Journal on Computing* 22(3), 1993, pp. 560–572. [doi:10.1137/0222038](https://doi.org/10.1137/0222038).
6. Eugene W. Myers, "An O(ND) Difference Algorithm and Its Variations", *Algorithmica* 1, 1986, pp. 251–266. [doi:10.1007/BF01840446](https://doi.org/10.1007/BF01840446).
7. Rod G. Downey and Michael R. Fellows, "Fixed-Parameter Tractability and Completeness II: On Completeness for W[1]", *Theoretical Computer Science* 141, 1995, pp. 109–131. [doi:10.1016/0304-3975(94)00097-3](https://doi.org/10.1016/0304-3975%2894%2900097-3).
8. Liming Cai, Jianer Chen, Rodney G. Downey, and Michael R. Fellows, "On the Parameterized Complexity of Short Computation and Factorization", *Archive for Mathematical Logic* 36, 1997, pp. 321–337. [doi:10.1007/s001530050069](https://doi.org/10.1007/s001530050069).
9. Noga Alon, Raphael Yuster, and Uri Zwick, "Color-Coding", *Journal of the ACM* 42(4), 1995, pp. 844–856. [doi:10.1145/210332.210337](https://doi.org/10.1145/210332.210337).
10. Robert A. Wagner and Michael J. Fischer, "The String-to-String Correction Problem", *Journal of the ACM* 21(1), 1974, pp. 168–173. [doi:10.1145/321796.321811](https://doi.org/10.1145/321796.321811). William J. Masek and Michael S. Paterson, "A Faster Algorithm Computing String Edit Distances", *Journal of Computer and System Sciences* 20(1), 1980, pp. 18–31. [doi:10.1016/0022-0000(80)90002-1](https://doi.org/10.1016/0022-0000%2880%2990002-1).
11. Ryan Williams, "A New Algorithm for Optimal 2-Constraint Satisfaction and Its Implications", *Theoretical Computer Science* 348, 2005, pp. 357–365. [doi:10.1016/j.tcs.2005.09.023](https://doi.org/10.1016/j.tcs.2005.09.023).
12. Liam Roditty and Virginia Vassilevska Williams, "Fast Approximation Algorithms for the Diameter and Radius of Sparse Graphs", *STOC* 2013, pp. 515–524. [doi:10.1145/2488608.2488673](https://doi.org/10.1145/2488608.2488673).
13. Arturs Backurs and Piotr Indyk, "Edit Distance Cannot Be Computed in Strongly Subquadratic Time (Unless SETH Is False)", *STOC* 2015, pp. 51–58. [doi:10.1145/2746539.2746612](https://doi.org/10.1145/2746539.2746612).
14. Russell Impagliazzo and Ramamohan Paturi, "On the Complexity of k-SAT", *Journal of Computer and System Sciences* 62(2), 2001, pp. 367–375. (First version 1999.) [doi:10.1006/jcss.2000.1727](https://doi.org/10.1006/jcss.2000.1727).
15. Russell Impagliazzo, Ramamohan Paturi, and Francis Zane, "Which Problems Have Strongly Exponential Complexity?", *Journal of Computer and System Sciences* 63(4), 2001, pp. 512–530. [doi:10.1006/jcss.2001.1774](https://doi.org/10.1006/jcss.2001.1774).
16. Josh Alman and Virginia Vassilevska Williams, "Truly Subquadratic 3SUM and Truly Subcubic APSP via Triangles in Sparse Lopsided Graphs", 2026. [arXiv:2610.06783](https://arxiv.org/abs/2610.06783).
17. ["ETH: Community Examination and Discussion"](https://ethdiscussion.blog/), a page where experts collect their results about the claimed refutation, read on December 25, 2026.
18. Erica Klarreich, ["Disproof of a Flagship Hypothesis Leaves Computer Scientists Reeling"](https://www.quantamagazine.org/disproof-of-a-flagship-hypothesis-leaves-computer-scientists-reeling-20261221/), *Quanta Magazine*, December 21, 2026.
19. Ruhollah Majdoddin, "Lowered Crossover Points of Anthropic's Subexponential 3-SAT Algorithm", 2026. [arXiv:2610.41622](https://arxiv.org/abs/2610.41622).
20. ["git-diff"](https://git-scm.com/docs/git-diff), the documentation of Git, read in December 2026.
21. ["fuzzystrmatch"](https://www.postgresql.org/docs/current/fuzzystrmatch.html), the documentation of PostgreSQL, read in December 2026.
22. Tobias Achterberg, Robert E. Bixby, Zonghao Gu, Edward Rothberg, and Dieter Weninger, "Presolve Reductions in Mixed Integer Programming", *INFORMS Journal on Computing* 32(2), 2020, pp. 473–506. [doi:10.1287/ijoc.2018.0857](https://doi.org/10.1287/ijoc.2018.0857).
23. Mikkel Thorup, "All Structured Programs Have Small Tree Width and Good Register Allocation", *Information and Computation* 142(2), 1998, pp. 159–181. [doi:10.1006/inco.1997.2697](https://doi.org/10.1006/inco.1997.2697).
24. Philipp Klaus Krause, "Optimal Register Allocation in Polynomial Time", *Compiler Construction* 2013, pp. 1–20. [doi:10.1007/978-3-642-37051-9_1](https://doi.org/10.1007/978-3-642-37051-9_1).
25. Marek Cygan and others, *Parameterized Algorithms*, Springer, 2015. [doi:10.1007/978-3-319-21275-3](https://doi.org/10.1007/978-3-319-21275-3).
26. Hans L. Bodlaender, Rodney G. Downey, Michael R. Fellows, and Danny Hermelin, "On Problems without Polynomial Kernels", *Journal of Computer and System Sciences* 75(8), 2009, pp. 423–434. [doi:10.1016/j.jcss.2009.04.001](https://doi.org/10.1016/j.jcss.2009.04.001). With Lance Fortnow and Rahul Santhanam, "Infeasibility of Instance Compression and Succinct PCPs for NP", *Journal of Computer and System Sciences* 77(1), 2011, pp. 91–106. [doi:10.1016/j.jcss.2010.06.007](https://doi.org/10.1016/j.jcss.2010.06.007).
27. D. S. Hirschberg, "A Linear Space Algorithm for Computing Maximal Common Subsequences", *Communications of the ACM* 18(6), 1975, pp. 341–343. [doi:10.1145/360825.360861](https://doi.org/10.1145/360825.360861).
28. Gene Myers, "A Fast Bit-Vector Algorithm for Approximate String Matching Based on Dynamic Programming", *Journal of the ACM* 46(3), 1999, pp. 395–415. [doi:10.1145/316542.316550](https://doi.org/10.1145/316542.316550).
29. Ryan Williams, ["Refuting SETH and ETH: My Understanding So Far"](https://people.csail.mit.edu/rrw/ai-findings/eth-notes.pdf), notes, 2026, read on December 25, 2026.
30. Philipp Klaus Krause, Lukas Larisch, and Felix Salfelder, "The Tree-Width of C", *Discrete Applied Mathematics* 278, 2020, pp. 136–152. [doi:10.1016/j.dam.2019.01.027](https://doi.org/10.1016/j.dam.2019.01.027).
