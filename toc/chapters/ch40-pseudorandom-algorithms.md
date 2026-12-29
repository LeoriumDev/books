# Chapter 40. Pseudorandomness for algorithms

A program tosses 1,000 coins and gives the right answer with probability 2/3. Can we run it without coins? We could try all $`2^{1000}`$ results and take the majority. This is exact, and hopeless.

But perhaps the program does not need *true* coins. Suppose that a function *G* makes 1,000 bits from only 10 bits, and the program cannot tell the difference. Then we try all 1,024 words with 10 bits and count the votes. No coin is left, and the work has grown only by a factor of about 1,000.

This chapter asks where such a function could come from. The answer is one of the most beautiful ideas of the theory: from *hardness*. Suppose that some problem can be solved by a program with much time, but not by circuits that are much smaller than this time. Then every program with coins and polynomial time can be replaced by one without coins. The last part goes in the other direction and into practice: how to get good random bits out of a bad source.

By the end of the chapter you should be able to:

- remove the coins from a simple program with a small set of seeds;
- say exactly what "looks random for a small circuit" means, and how it gives BPP = P;
- build sets that meet rarely, and the generator of Nisan and Wigderson from them;
- turn a test that notices a generator into a program that calculates a hard function, step by step;
- measure how random a bad source is, and calculate how many good bits it can give.

You need Chapters 27, 28, 30, and 37.

<figure>
<img src="../figures/fig40-1.svg" width="680" alt="Above: one run with 1000 coins. Below: each of the 1024 seeds with 10 bits is stretched to 1000 bits, the program runs with each result, and the majority decides.">
<figcaption><b>Figure 40.1</b> The plan of this chapter. The function <i>G</i> may be slow, but it must have few seeds.</figcaption>
</figure>

## 40.1 A program that needs only a few coins

Sometimes, we can look into a program and see that it uses its coins carelessly. Here is an example. A **cut** of a graph gives each vertex one of two sides. An edge is *cut* if its ends are on different sides. We want to cut many edges. To find the *largest* cut is NP-hard (Chapter 34). But half of the edges are easy: toss a coin for each vertex. Then each edge is cut with probability 1/2, so on average, half of the edges are cut.

The calculation looks at each edge alone. So it needs only that the coins of each *two* vertices are independent. Chapter 27 shows how to make many such *pairwise* independent coins from a few true ones.

<div class="thm" id="thm-40-1" data-status="proved" data-uses="27.1 27.11">

**Theorem 40.1 (half of the edges).** Let a graph have *n* ≥ 1 vertices and *m* edges, where each edge has two different ends. Let *k* be the smallest number with $`2^k \gt n`$.

(a) For a seed *z* with *k* bits, put vertex number *v* (1 ≤ *v* ≤ *n*) on the side *v* · *z*. This is the parity of the bits that *v* and *z*, written in binary, have in common. For at least one of the $`2^k \le 2n`$ seeds, at least *m*/2 edges are cut.

(b) Place the vertices one after the other. Put each one on the side where more of its edges to earlier vertices are cut. This cuts at least *m*/2 edges, too.

</div>
<div class="proof">

1. *(a)* The numbers 1, ..., *n* are different vectors in $`\mathbb{F}_2^k`$, and none of them is 0. By Theorem 27.11(b), for a uniform *z* the values *v* · *z* are uniform and pairwise independent.
2. So for each edge *uv*, the four pairs of sides are equally likely, and the edge is cut with probability 1/2. The average of the number of cut edges over all seeds is the sum of these probabilities (linearity of the expected value). It is *m*/2.
3. Not all seeds can be below the average. So at least one seed cuts *m*/2 edges or more. We try all $`2^k`$ of them. As *k* is the smallest number, $`2^{k-1} \le n`$, so $`2^k \le 2n`$.
4. *(b)* Count each edge at the moment when its *second* end is placed. If the vertex *v* has *e* edges to earlier vertices, each such edge is cut for exactly one of the two sides of *v*. So the better side cuts at least *e*/2 of them. The sum over all vertices is at least *m*/2.

</div>

<figure>
<img src="../figures/fig40-2.svg" width="680" alt="A graph with 6 vertices and 8 edges. The seed 010 puts vertices 1, 2 and 5 on one side and cuts 6 edges. On the right, the number of cut edges for all 8 seeds.">
<figcaption><b>Figure 40.2</b> The vertices are numbered from 0, so vertex <i>v</i> uses the number <i>v</i> + 1. Dashed edges are not cut.</figcaption>
</figure>

```text
seed   sides of 0 to 5   cut edges
 000   0 0 0 0 0 0               0
 001   1 0 1 0 1 0               4
 010   0 1 1 0 0 1               6
 011   1 1 0 0 1 1               6
 100   0 0 0 1 1 1               2
 101   1 0 1 1 0 1               6
 110   0 1 1 1 1 0               4
 111   1 1 0 1 0 0               4
average: 4 of 8

```

Both methods are general. Method (a) is the *small set of seeds*: find out which kind of independence the proof really needs, and use the smallest supply of coins that has it. Michael Luby used it in 1986 for a famous parallel program [1]. The seeds can all be tried at the same time.

Method (b) is called **conditional expectations**. Look at it again: we fix the coins one after the other. Each time, we choose the value for which the *average over the coins that are still free* is not smaller than before. At the end, no coin is free, and the result is at least as good as the average at the beginning.

But both methods need a proof about the special program. Is there a method that works for *every* program with coins?

### Check yourself

1. For a graph with 1,000,000 vertices, how many seeds does method (a) try?
2. The graph is a triangle. Which numbers of cut edges are possible for the seeds of method (a)?
3. Why can we not use this *G*, from *k* bits to *n* bits, for every program with *n* coins?

<details><summary>Answers</summary>

1. $`2^{20}`$ = 1,048,576.
2. The seed 00 cuts 0 edges. Each other seed cuts 2. The average is 6/4 = 3/2, half of 3.
3. Another program could test whether the coins number 1, 2, and 3 have an even sum. For *G*, this is always true, because 1 + 2 = 3 as vectors. For true coins, it has probability 1/2.

</details>

## 40.2 Good enough for every small circuit

What is a program for a *fixed* input, as a function of its coins? It is a circuit (Theorem 30.5). So we want a function *G* whose output cannot be distinguished from coins by *any* small circuit.

<div class="thm" id="thm-40-2" data-status="definition" data-uses="27.1 30.1">

**Definition 40.2 (fooling circuits).** Let *G* be a function from {0, 1}$`^d`$ to {0, 1}$`^m`$, and let *ε* > 0. Choose a **seed** *z* with *d* bits and a word *r* with *m* bits uniformly. *G* **fools** circuits of size *S* with error *ε* if for each circuit *C* with *m* inputs, one output, and at most *S* gates:

```math
|\,P(C(G(z)) = 1) - P(C(r) = 1)\,| \le \varepsilon.
```


</div>

Compare this with the pseudorandom generators of Chapter 37. There, the generator is fast, and the attacker may use *more* time than the generator, by any polynomial. This is necessary for secrets: Eve may buy a faster computer. Here, the "attacker" is our own program, which we know. So *G* may use more time than the circuits that it fools. This small change makes a great difference.

<figure>
<img src="../figures/fig40-8.svg" width="680" alt="Two chains. One-way functions give generators for cryptography. A hard function in exponential time gives a generator that removes coins.">
<figcaption><b>Figure 40.3</b> Two theories with the same shape. The numbers in the second one are explained below.</figcaption>
</figure>

<div class="thm" id="thm-40-3" data-status="proved" data-uses="28.1 30.5 40.2">

**Theorem 40.3 (try all seeds).** Suppose that for all large *m* there is a function $`G_m`$ from *d*(*m*) bits to *m* bits that fools circuits of size *m* with error 1/10. Suppose that $`2^{d(m)}`$ is at most a polynomial in *m*, and that a program calculates the list of the words $`G_m(z)`$ for all seeds *z*, with repetitions, in polynomial time in *m*. Then BPP = P.

</div>
<div class="proof">

1. Let *L* be in BPP. For a word *w* with *n* letters, the program uses *p*(*n*) coins *r*. Fix *w*. By Theorem 30.5(a) and its proof, there is a circuit that calculates the answer from *r* and has at most *q*(*n*) gates, for a polynomial *q* that does not depend on *w*. We may take *q*(*n*) ≥ *p*(*n*) and *q*(*n*) ≥ *n*.
2. Let *m* = *q*(*n*). We see the circuit as one with *m* inputs that ignores all but the first *p*(*n*). It has at most *m* gates.
3. The new program calculates all values $`G_m(z)`$. For each one, it runs the old program with the first *p*(*n*) bits as coins. It accepts if more than half of the runs accept. It needs polynomial time, and no coins.
4. If *w* is in *L*, the part of the seeds with "accept" is at least 2/3 − 1/10 > 1/2. If *w* is not in *L*, it is at most 1/3 + 1/10 < 1/2. So the answer is always right. (The finitely many small *n* go into a table.)

</div>

Note that the new program never builds the circuit. The circuit appears only in the proof.

The error 1/10 for one circuit becomes *no* error at the end. This is typical: we do not need perfect coins. We need only that the majority stays on the right side.

### Check yourself

1. Show that such a *G* cannot fool *all* circuits, if *d* < *m*. How large is the difference for the best test?
2. In Theorem 40.3, why may $`G_m`$ need more than *m* steps? Where would the generators of Chapter 37 have a problem with this?
3. A program needs 10⁶ coins, and *d* = 40. How often do we run it?

<details><summary>Answers</summary>

1. The test "is *y* a value of *G*?" says 1 for *G* always, and for coins with a probability of at most $`2^d/2^m`$ ≤ 1/2. So the difference is at least 1 − $`2^{d-m}`$. This test needs a large circuit.
2. We calculate its values before we run the program, and the program cannot react. A generator of Chapter 37 must resist attackers with more time than itself, so its seed must be longer than each multiple of log *m*. Otherwise, the attacker could try all seeds. Here, we *want* to try all seeds.
3. $`2^{40}`$ times, about 10¹². Here *m* is about $`2^{20}`$, so this is about $`m^2`$: a polynomial factor in theory, and a lot in practice.

</details>

## 40.3 From one hard bit to many

Now we need something that is hard. Let *f* be a function from *l* bits to one bit. If small circuits cannot calculate *f*(*x*), then *f*(*x*) looks like a coin to them, even if they see *x*.

"Cannot calculate" must have a strong sense here. It is not enough that each circuit makes one mistake. It must be wrong nearly half of the time.

<div class="thm" id="thm-40-4" data-status="definition" data-uses="30.1">

**Definition 40.4 (hard on average).** A function *f* from {0, 1}$`^l`$ to {0, 1} is **hard** for size *S* with advantage *δ* if each circuit with at most *S* gates has the same value as *f* on at most a part 1/2 + *δ* of all $`2^l`$ inputs.

</div>

One circuit always reaches 1/2: one of the two constant functions. So hard means: one can do hardly better than to guess.

With one hard function, the function $`G(x) = x_1x_2\cdots x_lf(x)`$ makes *l* + 1 bits from *l* bits. We need many more. An idea: apply *f* to many *different parts of the same seed*.

If the parts do not meet at all, the output bits are independent, but we need *l* new seed bits for each one. If they are nearly equal, the output bits depend on each other. In 1988, Noam Nisan and Avi Wigderson found the right middle: the parts may meet, but only in a few places [2].

<figure>
<img src="../figures/fig40-3.svg" width="680" alt="A square of 25 places in 5 blocks. Three of the 25 sets are shown. Each has one place in each block, and two sets meet in at most one place.">
<figcaption><b>Figure 40.4</b> Theorem 40.5(a) for <i>q</i> = 5 and <i>a</i> = 2. The sets are lines modulo 5.</figcaption>
</figure>

<div class="thm" id="thm-40-5" data-status="proved" data-uses="27.2 27.9">

**Theorem 40.5 (designs).** (a) Let *q* be a prime and 1 ≤ *a* ≤ *q*. Among *q*² places, there are $`q^a`$ sets with *q* places each, such that each two of them have fewer than *a* places in common.

(b) Let 1 ≤ *a* ≤ *l*, and let *B* be the smallest whole number with *B* ≥ 6*l*/*a*. Among *lB* places, there are $`2^a`$ sets with *l* places each, such that each two of them have fewer than *a* places in common. A program finds the first *m* of them in a time of at most $`B^l`$ times a polynomial in *m* and *lB*.

</div>
<div class="proof">

1. *(a)* The places are the pairs (*x*, *y*) of numbers modulo *q*. For each polynomial *p* with *a* coefficients modulo *q*, take the set of all (*x*, *p*(*x*)). There are $`q^a`$ polynomials.
2. If two sets share the places with *a* different *x*, then the two polynomials are equal at *a* points. Their difference has a degree of at most *a* − 1 and *a* roots. By Theorem 27.9, it is the zero polynomial. So different polynomials give sets with fewer than *a* common places.
3. *(b)* Form *l* blocks with *B* places. We use only sets with exactly one place in each block. Suppose that we already have fewer than $`2^a`$ such sets. Choose a new one at random: in each block, one place, uniformly and independently.
4. Compare it with one old set. In a fixed block, they agree with probability 1/*B*. If they agree in *a* or more blocks, then there are *a* blocks in which they agree. There are $`\binom{l}{a}`$ choices of *a* blocks. So by the union bound, this has a probability of at most

    $$\binom{l}{a}\frac{1}{B^a} \le \frac{l^a}{a!}\cdot\Big(\frac{a}{6l}\Big)^a = \frac{a^a}{a!}\cdot\frac{1}{6^a} \lt \Big(\frac{e}{6}\Big)^a \lt 2^{-a}.$$

    (In the series $`e^a = 1 + a + a^2/2! + \dots`$, one term is $`a^a/a!`$. So $`a^a/a! \lt e^a`$.)

5. There are fewer than $`2^a`$ old sets. So the probability that the new set meets *any* of them in *a* or more places is less than 1. So a good new set exists.
6. The program needs no luck. For each new set, it tries all $`B^l`$ choices and compares each one with the old sets.

</div>

Part (a) is simple and practical. But it needs *q*² places for sets of *q* places. For our purpose, *d* must be only a constant times *l*. Part (b) gives this, if *l*/*a* is a constant.

<figure>
<img src="../figures/fig40-4.svg" width="680" alt="A seed of 9 bits. Each output bit is the majority of three bits of the seed, chosen by a set of the design.">
<figcaption><b>Figure 40.5</b> The generator with a toy design (<i>q</i> = 3, <i>a</i> = 2) and a toy function: the majority of three bits. Majority is easy, so this <i>G</i> is not secure. The figure shows only how the parts are connected.</figcaption>
</figure>

Now the generator. Let $`S_1, \dots, S_m`$ be sets of *l* places from 1 to *d*. For a seed *z* with *d* bits, let $`z|S_i`$ be the word with *l* bits that consists of the bits of *z* at the places of $`S_i`$. Then

```math
G(z) = f(z|S_1)\; f(z|S_2)\; \cdots\; f(z|S_m).
```

<div class="thm" id="thm-40-6" data-status="proved" data-uses="27.2 30.1 30.2 40.2 40.4">

**Theorem 40.6 (Nisan and Wigderson).** Let each two of the sets have at most *a* ≥ 1 places in common. Let *f* be hard for size $`S + 2 + m2^a`$ with advantage *ε*/*m*. Then *G* fools circuits of size *S* with error *ε*.

</div>
<div class="proof">

1. *Suppose not.* Then there is a circuit *C* with at most *S* gates and a difference of more than *ε*. If *C* says 1 less often for *G*, we negate its output, with one more gate. So we have a circuit *C* with at most *S* + 1 gates and

    $$P(C(G(z)) = 1) - P(C(r) = 1) \gt \varepsilon.$$

2. *Mixtures.* Let $`y_1 \dots y_m`$ be the bits of *G*(*z*). For *i* = 0, ..., *m*, let $`p_i`$ be the probability that *C* says 1 for the word $`y_1 \dots y_i\,r_{i+1} \dots r_m`$, whose first *i* bits come from *G* and whose other bits are coins. So $`p_0`$ belongs to coins, and $`p_m`$ to *G*. The *m* steps $`p_i - p_{i-1}`$ have a sum of more than *ε*. So for some *i*, $`p_i - p_{i-1} \gt \varepsilon/m`$. From now on, *i* is fixed.
3. *From a test to a guess.* We want to guess $`y_i`$ from $`y_1 \dots y_{i-1}`$. Toss the coins $`r_i, \dots, r_m`$, and give $`y_1 \dots y_{i-1}\,r_i \dots r_m`$ to *C*. If *C* says 1, guess $`r_i`$. Otherwise, guess $`1 - r_i`$. (If it looks like *G*, then $`r_i`$ was probably the right bit.)
4. *How good is the guess?* Let *u* be the probability that *C* says 1 if the bit number *i* is the right one, $`y_i`$, and let *v* be the probability that *C* says 1 if it is the wrong one, 1 − $`y_i`$. Then *u* = $`p_i`$. The coin $`r_i`$ is right or wrong with probability 1/2 each, so $`p_{i-1} = (u + v)/2`$. The guess is right in two cases: the coin is right and *C* says 1, or the coin is wrong and *C* says 0. So

    $$P(\text{right}) = \frac{u}{2} + \frac{1 - v}{2} = \frac12 + u - \frac{u+v}{2} = \frac12 + p_i - p_{i-1} \gt \frac12 + \frac{\varepsilon}{m}.$$

5. *Fix the coins.* This is an average over $`r_i, \dots, r_m`$ and *z*. So there are *fixed* values for $`r_i, \dots, r_m`$ for which the probability over *z* alone is still more than 1/2 + *ε*/*m*. With them, the guess is *C* with some constant inputs, or its negation. Constant inputs cost no gates: a gate may be any function of two bits (Definition 30.1), so a constant only changes the function of the gate that gets it. (If the whole guess becomes a constant, one gate is enough.) So the guess needs at most *S* + 2 gates.
6. *Fix the rest of the seed.* The bits of *z* at the places of $`S_i`$ form the word *x* = $`z|S_i`$, and $`y_i`$ = *f*(*x*). In the same way, there are fixed values for all bits of *z outside* of $`S_i`$ for which the probability over *x* alone is still more than 1/2 + *ε*/*m*.
7. *The other bits are easy now.* For *j* < *i*, the bit $`y_j = f(z|S_j)`$ depends only on the bits of *z* in $`S_j`$. Those outside of $`S_i`$ are fixed. So $`y_j`$ is a function of at most *a* bits of *x*. By Theorem 30.2, it has a circuit with at most $`2^a`$ gates. (For *a* = 1, one gate is enough.) This holds although *f* is hard.
8. *Together.* We put these at most *m* − 1 small circuits before the circuit of step 5. The result has at most $`S + 2 + m2^a`$ gates, gets *x*, and gives *f*(*x*) for more than a part 1/2 + *ε*/*m* of all *x*. This contradicts the hardness of *f*.

</div>

<figure>
<img src="../figures/fig40-6.svg" width="680" alt="The seed positions. The set S i holds the free word x. All other positions are fixed. Each earlier set shares few positions with S i, so its bit is a function of few bits of x.">
<figcaption><b>Figure 40.6</b> Steps 6 to 8. The figure is only about sizes. The fixed bits need not be known to anybody. They exist, and this is enough for a circuit.</figcaption>
</figure>

The numbers of steps 2 to 4 can be calculated exactly for the toy of Figure 40.5. As a test, we take "is this word a possible output of *G*?":

<figure>
<img src="../figures/fig40-5.svg" width="680" alt="Ten bars. The probability that the test says 1 rises from the value for coins to 1 for the generator. The largest step is marked.">
<figcaption><b>Figure 40.7</b> The probabilities <i>p</i><sub>0</sub>, ..., <i>p</i><sub>9</sub> for all 512 seeds. The first bits of <i>G</i> do not meet, so they are perfect coins. The last bit is easy to guess from the others.</figcaption>
</figure>

### Check yourself

1. In step 7, *f* is hard, and still we have small circuits for *f* at the other sets. How is this possible?
2. Why does the theorem need circuits, and not only programs? Which steps produce something that a program would not know?
3. Let *f* be the parity of three bits, with the design of Figure 40.5. The first six sets are three with the same slope and three with another slope. Find a simple test that *G* does not pass.

<details><summary>Answers</summary>

1. Only at most *a* of the *l* inputs are free there. The number of gates, $`2^a`$, is small, because *a* is much smaller than *l*.
2. Steps 5 and 6 fix values "that exist". Nobody says how to find them, and for each *l*, they are different. A circuit may contain such constants. (Steps 1 and 2 also choose a *C* and an *i* that exist.)
3. The three sets with the same slope cover each of the 9 places exactly once. So $`y_1 + y_2 + y_3`$ is the parity of the whole seed, and $`y_4 + y_5 + y_6`$ is so, too. The test "is the parity of the first six bits 0?" is always true for *G*, and only half of the time for coins.

</details>

## 40.4 Hardness or coins

Now we choose the numbers so that *d* = *O*(log *m*).

<div class="thm" id="thm-40-7" data-status="proved" data-uses="40.3 40.5 40.6">

**Theorem 40.7 (a hard function removes the coins).** Suppose that there are constants *c* > 0 and *k*, and for each *l* a function $`f_l`$ from {0, 1}$`^l`$ to {0, 1}, such that

- one program gets *l* and *x* and calculates $`f_l(x)`$, in time at most $`2^{kl}`$ for all large *l*, and
- for all large *l*, $`f_l`$ is hard for size $`2^{cl}`$ with advantage $`2^{-cl}`$.

Then BPP = P.

</div>
<div class="proof">

1. We build the functions $`G_m`$ for Theorem 40.3. Let *m* ≥ 4 be large. Let *a* be the smallest whole number with $`2^a \ge m`$, so $`2^a \lt 2m`$. Let *l* be the smallest whole number with *l* ≥ 4*a*/*c*. We may replace *c* by a smaller number, so let *c* = 1/*j* for a whole number *j* ≥ 1. Then *l* = 4*aj* is easy to calculate, and *l* ≥ *a*. Take *m* sets from Theorem 40.5(b), with *d* = *lB* places, and the generator with $`f_l`$.
2. *It fools.* We use Theorem 40.6 with *S* = *m* and *ε* = 1/10. It needs hardness for size $`m + 2 + m2^a \le m + 2 + 2m^2`$. For *m* ≥ 4, this is at most $`m^4 \le 2^{4a} \le 2^{cl}`$. It needs the advantage 1/(10*m*). For *m* ≥ 4, $`10m \le m^4 \le 2^{cl}`$, so $`2^{-cl} \le 1/(10m)`$.
3. *Few seeds.* *l* ≤ 4*a*/*c* + 1 ≤ (4/*c* + 1)*a*. So *l*/*a* is at most the constant 4/*c* + 1. So *B* is at most a constant, too: *B* < 6(4/*c* + 1) + 1. So *d* = *lB* is at most a constant times *a*, and *a* < log₂ *m* + 1. So $`2^d`$ is at most a polynomial in *m*.
4. *Time.* The search for the sets takes $`B^l`$ times a polynomial. As *B* is a constant and *l* is at most a constant times log *m*, this is a polynomial in *m*. The table of $`f_l`$ needs $`2^l \cdot 2^{kl}`$ steps, again a polynomial. Then all $`2^d`$ values of $`G_m`$ can be written down in polynomial time. By Theorem 40.3, BPP = P.

</div>

The hypothesis asks for a function that is wrong for small circuits *nearly half of the time*. Impagliazzo and Wigderson showed in 1997 that much less is enough: one wrong input for each circuit.

<div class="thm" id="thm-40-8" data-status="cited" data-uses="28.1 30.1">

**Theorem 40.8 (Impagliazzo and Wigderson, 1997 [3]).** Suppose that there are a language *L* and constants *c* > 0 and *k* such that a program decides *L* in time at most $`2^{kn}`$ for all large *n*, and for all large *n*, each circuit that decides *L* for the words of length *n* has more than $`2^{cn}`$ gates. Then BPP = P.

</div>

The step from "hard for some input" to "hard for nearly half of all inputs" is called **hardness amplification**. One way uses the polynomials of Chapter 27: write the table of *f* as a part of the table of a polynomial. If a circuit is right for a little more than half of a suitable longer table, one can repair it and find the right values everywhere. We leave out this proof.

**What should we believe?** A program for *L* with time $`2^{kn}`$ works for all lengths. Theorem 40.8 needs only that circuits cannot do it in much less, say $`2^{n/1000}`$ gates. Nearly everybody believes that such languages exist. (An example could be the language of all triples of a program, an input, and a number *t* in binary such that the program accepts the input within *t* steps. A word with *n* letters can ask about nearly $`2^n`$ steps. Suppose that circuits with $`2^{n/1000}`$ gates were enough. Then each question "does this program accept within *t* steps?", for a short program and input and an enormous *t*, could be answered with a tiny part of *t* steps, if one may prepare one circuit for each length. SAT is not a good example. In a word with *n* letters, there is only room for about *n*/log *n* different variables, so trying all values takes fewer than $`2^{n/1000}`$ steps for very large *n*. And hypotheses about *exponents* are less safe than they looked, see Section 24.7.) So nearly everybody believes that BPP = P. But we have a hypothesis about circuits, and Chapters 30 and 36 told us how far we are from proving such things.

**Is hardness necessary?** Perhaps there is another way to remove the coins, without circuits. In one sense, no. Quiz question 7 shows that a generator as in Theorem 40.3 *gives* a hard function. And Valentine Kabanets and Impagliazzo showed in 2004: even a fast program without coins for *one* problem, the test whether two expressions are equal (Section 28.3), would imply new lower bounds for circuits [4]. So to remove coins is not only a matter of clever programming.

**Honest numbers.** Theorem 40.7 gives a polynomial. Let us look at it, for *c* = 1/4:

```text
       m    a     l   blocks of   seed bits d
      16    4    64          96         6,144
   1,000   10   160          96        15,360
1,000,000   20   320          96        30,720

```

For *m* = 1000, the program would run for $`2^{15360}`$ seeds. This is about $`m^{1541}`$. It is a polynomial, and it is absurd. Better constructions are known. But nobody removes coins in practice in this way.

**Small memory.** For programs with little *memory*, one can prove much more, without any hypothesis. In 1990, Nisan built a generator that fools all programs with coins and logarithmic memory [5]. Its seeds have about (log *n*)² bits. (This is too long to try all seeds in polynomial time or in logarithmic space. But it is short enough for other good results.) In 2005, Omer Reingold showed that one can find out *without coins* and with logarithmic memory whether two points of an *undirected* graph are connected [6]. With coins, a random walk does it. In October 2026, a manuscript that was written by an AI model claimed that coins never help in logarithmic space: L = RL = BPL [7]. As of December 2026, we do not know of an accepted review, and we have not checked it. So this book does not use it.

### Check yourself

1. Suppose that somebody proves BPP = P. Does it follow that hard functions as in Theorem 40.8 exist?
2. Suppose that hard functions as in Theorem 40.7 do *not* exist. Does it follow that BPP ≠ P?
3. In the proof, why is Theorem 40.5(a) not enough?

<details><summary>Answers</summary>

1. We do not know. Some lower bounds follow (Kabanets and Impagliazzo), but not this strong one.
2. No. The theorem says "if hard, then BPP = P". The theorem has only one direction. Perhaps every program with coins can be replaced for a reason that gives us no such function. Nobody knows.
3. There, *d* = *l*², which is about (log *m*)² times a constant. So the number of seeds would be about $`m^{\log m}`$, more than each polynomial.

</details>

## 40.5 Good bits from bad ones

Until now, we had a few perfect coins and wanted to have more. In a real computer, the problem is often the opposite. There are many bits from the physical world: the times of key presses, the noise in a circuit. They are not perfect. A 1 may be more likely than a 0, and neighbors may depend on each other. How do we get perfect coins from them?

John von Neumann gave a simple answer in 1951 for the simplest case [8]. Let the bits be independent, all with the same unknown probability for a 1. Take them in pairs. Turn 01 into 0 and 10 into 1, and throw 00 and 11 away. Since 01 and 10 are equally likely, the output is perfect.

If the bits depend on each other, this fails. For 010101..., it gives only zeros. We need a measure of randomness that does not need independence.

<div class="thm" id="thm-40-9" data-status="definition" data-uses="27.1">

**Definition 40.9 (min-entropy, distance).** A random word *X* has at least *k* bits of **min-entropy** if P(*X* = *x*) ≤ $`2^{-k}`$ for each word *x*.

The **statistical distance** of two random words *Y* and *Y*′ with values in the same finite set is

```math
\frac12\sum_{y}\,|P(Y = y) - P(Y' = y)|.
```


</div>

The min-entropy asks: how well can one guess the word with *one* try? A password that 1 percent of all people use has less than 7 bits, however long it is.

The distance is the largest advantage of *any* test, without any limit for its time. The best test says 1 exactly for those *y* that are more likely for *Y*. Its advantage is the sum of the positive differences. Both distributions have the sum 1, so the positive and the negative differences have the same size, and each is half of the sum of all |differences|. So if a word has the distance $`2^{-64}`$ from fair coins, you may use it in the place of coins. Everything that happens afterward has the same probability as with true coins, up to $`2^{-64}`$.

<div class="thm" id="thm-40-10" data-status="proved" data-uses="27.1 27.2 27.11 40.9">

**Theorem 40.10 (from a bad source).** Let *n* ≥ 1.

(a) *One fixed function is not enough.* For each function *g* from {0, 1}$`^n`$ to {0, 1}, there is a source *X* with *n* − 1 bits of min-entropy for which *g*(*X*) is constant.

(b) *A random table is enough.* Let *X* have values in {0, 1}$`^n`$ and at least *k* bits of min-entropy. Choose a table *A* of bits with *t* rows and *n* columns uniformly, independently of *X*. For each fixed *A*, let $`\delta_A`$ be the distance of *AX* (modulo 2) from *t* fair coins. Then the average of $`\delta_A`$ over all *A* is at most $`\frac12 \cdot 2^{-(k-t)/2}`$.

</div>
<div class="proof">

1. *(a)* One of the two values, say *b*, is taken by at least half of all words, that is, by at least $`2^{n-1}`$ words. Let *X* be uniform on these words. Then each word has a probability of at most $`2^{-(n-1)}`$, and *g*(*X*) is always *b*.
2. *(b)* Fix *A*, and let $`P_A(y)`$ be the probability of *AX* = *y*. Let $`D_A`$ be the sum over all *y* of $`(P_A(y) - 2^{-t})^2`$. For any $`2^t`$ real numbers, the square of their sum is at most $`2^t`$ times the sum of their squares. (The average of the squares is at least the square of the average.) So $`(2\delta_A)^2 \le 2^tD_A`$.
3. Multiply out: $`D_A = \sum_y P_A(y)^2 - 2 \cdot 2^{-t}\sum_y P_A(y) + 2^t \cdot 2^{-2t} = \sum_y P_A(y)^2 - 2^{-t}`$.
4. Let *X*′ be a second, independent copy of *X*. Then $`\sum_y P_A(y)^2`$ is the probability of a *collision*: *AX* = *AX*′. We take the average over *A*. There are two cases.
5. *X* = *X*′. This has the probability $`\sum_x P(X = x)^2 \le 2^{-k}\sum_x P(X = x) = 2^{-k}`$.
6. *X* ≠ *X*′. Then *X* + *X*′ is a vector that is not 0. By Theorem 27.11(a), each row of *A* times this vector is 0 with probability 1/2, and the rows are independent. So *AX* = *AX*′ has probability $`2^{-t}`$.
7. So the average of the collision probability is at most $`2^{-k} + 2^{-t}`$, and the average of $`D_A`$ is at most $`2^{-k}`$. By step 2, the average of $`\delta_A^2`$ is at most $`\frac14 \cdot 2^{t-k}`$.
8. The square of the average of $`\delta_A`$ is at most the average of $`\delta_A^2`$. So the average of $`\delta_A`$ is at most $`\frac12 \cdot 2^{(t-k)/2}`$.

</div>

This is the **leftover hash lemma** of Impagliazzo, Leonid Levin, and Luby, from 1989 [9]. The table *A* may be public: the average of $`\delta_A`$ is exactly the distance between the pair (*A*, *AX*) and the pair (*A*, coins), so a test may look at *A*, too. One may use *A* again for other independent sources. The errors add up: for *r* sources, the distance is at most *r* times as large. Only one thing is forbidden: the source must not depend on *A*.

<figure>
<img src="../figures/fig40-7.svg" width="680" alt="The distance from fair coins for 1 to 10 output bits, for a source with 9 bits of min-entropy. The measured values stay below the promised curve.">
<figcaption><b>Figure 40.8</b> Measured with 40 random tables for each <i>t</i>. The source is uniform on 512 random words with 16 bits.</figcaption>
</figure>

To get a distance of $`2^{-e}`$, we need *t* ≤ *k* − 2*e* + 2. So the price is about 2*e* bits: from 256 bits of min-entropy, we get 130 bits with a distance of at most $`2^{-64}`$.

The table has *tn* coins. This is more than we get out, although we can use them again. A function that turns a bad word and a few true coins into many good coins is called an **extractor**. In 1999, Luca Trevisan saw something surprising [10]: the generator of Nisan and Wigderson *is* an extractor. Take the bad word *X* itself as the *table of the hard function f*.

<div class="thm" id="thm-40-11" data-status="cited" data-uses="40.9">

**Theorem 40.11 (Trevisan's extractor, 1999 [10]).** Let 0 < *γ* < *β* ≤ 1 be constants. There is a program with polynomial time that gets a word *X* with *n* bits and a seed *z* with *O*(log *n*) bits, and gives at least $`n^\gamma`$ bits, for all large *n*. If *X* has at least $`n^\beta`$ bits of min-entropy and *z* consists of independent coins, then the result has a distance of at most 1/*n* from uniform coins.

</div>

The idea is short. Suppose that a test noticed the output for many words *X*. By the proof of Theorem 40.6, each such *X* could then be described by at most *m* small tables and a few constants, together much shorter than the min-entropy of *X*: the parts from which the test calculates "*f*". But there are not many short descriptions, and *X* has a lot of min-entropy. So most values of *X* have no short description. (To repair the errors "for nearly half of the inputs", one first encodes *X* with an error-correcting code.) Here, a statement about *calculation* became a statement about *information*, without any hypothesis.

### Check yourself

1. A source gives a word of 100 bits. The first 60 are always 0, and the others are fair coins. What is its min-entropy? And if the word is 0...0 with probability 1/2, and otherwise uniform?
2. How many good bits with a distance of at most $`2^{-20}`$ do we get from *k* = 100?
3. Why does part (b) not contradict part (a)?

<details><summary>Answers</summary>

1. 40 bits. In the second case, only about 1 bit, because one word has a probability of slightly more than 1/2. (Other measures of entropy give about 51 bits. They are averages. For secrets, the most likely word counts.)
2. *t* = 100 − 40 + 2 = 62.
3. In (a), the source is chosen *after* the function. In (b), the table is chosen independently of the source, by true coins. For each fixed table, there are bad sources.

</details>

## From idea to use

**What is not used.** We know of no program in practice whose coins were removed with the generator of Nisan and Wigderson. The numbers of Section 40.4 show why. And there is no need: practical programs take a fast generator with a short seed (Chapter 37), although no theorem says that this is safe for *their* calculation. The theorem has another use. It tells us what to believe about BPP, and it tells people who look for fast programs without coins that they have a good chance.

**A few coins, on purpose.** Programs do not try all seeds, but many of them choose *one* random seed for a function with pairwise independent values, as in Section 40.1. Such functions are the basis of the theory of hash tables, of the memory-saving programs of Chapter 31, and of approximate counting in Chapter 29. The seed has a second advantage: a run can be *repeated*. Who tests a program with random inputs writes down the seed, so that each mistake can be found again.

**Where your computer's coins come from.** The random number generator of the Linux kernel collects data from many sources that are partly unpredictable, such as the times of interrupts. It puts all of this into a hash function, BLAKE2s, and estimates the entropy. "When enough bits of entropy are available, the hash is finalized", says the comment in the program, and the result becomes the key of a stream cipher [11]. This is the structure of this chapter: first extract, then stretch. But the hash function is a fixed function. By Theorem 40.10(a), it cannot be right for *every* source. One *assumes* that the physical world does not know BLAKE2s well enough to be a bad source for it. The American standard SP 800-90B, which describes how to build and test such sources, measures them by their min-entropy [12].

**Public coins.** Sometimes many people must agree on random numbers that nobody could choose: for a lottery, or to select which voting machines are checked. In June 2025, a group with NIST and the University of Colorado published CURBy, a public source of such numbers [13]. It measures pairs of photons at two places, more than 100 meters apart. The rules of quantum physics guarantee that the results contain fresh randomness, even if one does not trust the machines that measure. (The settings of the measurement must still be chosen by independent coins.) But the raw bits are very uneven. An extractor turns them into 512 good bits. It is a version of Trevisan's [14]. It needs a seed, and the group takes it from another public source. So a construction that came from the question "BPP = P?" is used in a laboratory.

**Development.** 1951: von Neumann's pairs. 1982: Andrew Yao shows that unpredictable means pseudorandom, with the mixtures of step 2. 1988: Nisan and Wigderson. 1989: the leftover hash lemma. 1997: Impagliazzo and Wigderson. 1999: Trevisan connects the two halves of this chapter. 2005: Reingold.

## Summary

- Some programs need only pairwise independent coins. Then a small set of seeds is enough, and one can try them all. Or one fixes one coin after the other and never lets the average fall.
- *G* fools small circuits if no small circuit notices the difference to coins. With *O*(log *m*) seed bits, this gives BPP = P. *G* may need more time than the circuits.
- The generator of Nisan and Wigderson applies one hard function to many parts of a seed that meet in few places. If a circuit notices the difference, one can guess one output bit from the earlier ones. With the rest of the seed fixed, the earlier bits are easy, and we get a small circuit for the hard function.
- So: if a function with time $`2^{kl}`$ needs circuits of exponential size, coins are not necessary for polynomial time. Nobody has proved this hypothesis, and one cannot avoid lower bounds completely.
- Min-entropy measures how well one can guess. A random linear table gets nearly all of it out. One fixed function cannot do this for all sources.

*To read more.* Arora and Barak treat it in Chapters 20 and 21, with hardness amplification by error-correcting codes in Chapter 19. The standard text is Salil Vadhan's *Pseudorandomness* [15], which also connects it with expanders and codes. We leave out: the proof of Theorem 40.8, the proof of Trevisan's theorem, expander graphs, and Nisan's generator for small memory.

## Lab 40: Fewer coins

**Goal.** Remove coins from a program, build the generator, and use a test against it. **Time:** about 4 hours. You can stop after each part. **Files:** [lab-40.zip](https://leorium.com/toc/downloads/lab-40.zip). Unpack it, and open a terminal in its folder.

```bash
sh run.sh
```

**Part 1. Predictions (10 minutes).** Fill in `predict.h`.

**Part 2. A large cut (45 minutes).** Write both methods of Theorem 40.1.

**Part 3. Designs (40 minutes).** Write `design` with polynomials, and `largest_meeting`, which checks any list of sets.

**Part 4. The generator (25 minutes).** Write `stretch`.

**Part 5. From a test to a guess (60 minutes).** Calculate the probabilities $`p_0, \dots, p_m`$ exactly, and write the guess of step 3. The test program checks that it is right with probability exactly 1/2 + $`p_i - p_{i-1}`$. *Hint:* many seeds can have the same first *i* bits. Count them first.

**Part 6. A bad source (45 minutes).** Write von Neumann's method, the random table, the distance, and the number of bits that Theorem 40.10 allows.

**Questions to answer afterward.** (a) `careful_cut` and `best_seed` both promise *m*/2 edges. Which one is faster for a graph with 10⁶ vertices and 10⁷ edges, and by how much? (b) The test program accepts your `guess` for *every* test, also for silly ones. Why does the formula hold for them, too? (c) You use `squeeze` with a table that you have printed in a book. An enemy builds the source after reading the book. What can he do?

<details><summary>Solution and answers (open after trying)</summary>

```c
int cut_size(const Graph *g, uint64_t side) {
    int size = 0;
    for (int e = 0; e < g->m; e++) size += (int)((side >> g->a[e] ^ side >> g->b[e]) & 1);
    return size;
}
uint64_t cut_from_seed(const Graph *g, unsigned seed) {
    uint64_t side = 0;
    for (int v = 0; v < g->n; v++) side |= (uint64_t)__builtin_parity(seed & (unsigned)(v + 1)) << v;
    return side;
}
unsigned best_seed(const Graph *g) {
    unsigned seeds = 1, best = 0; int most = -1;
    while (seeds <= (unsigned)g->n) seeds *= 2;
    for (unsigned s = 0; s < seeds; s++) {
        const int size = cut_size(g, cut_from_seed(g, s));
        if (size > most) { most = size; best = s; }
    }
    return best;
}
uint64_t careful_cut(const Graph *g) {
    uint64_t side = 0;
    for (int v = 1; v < g->n; v++) {
        int on[2] = { 0, 0 };                           /* earlier neighbors on each side */
        for (int e = 0; e < g->m; e++) {
            const int a = g->a[e], b = g->b[e];
            if (a == v && b < v) on[side >> b & 1]++;
            if (b == v && a < v) on[side >> a & 1]++;
        }
        if (on[0] > on[1]) side |= (uint64_t)1 << v;
    }
    return side;
}
```

```c
void design(int q, int a, int m, int *set) {
    for (int i = 0; i < m; i++) for (int x = 0; x < q; x++) {
        int value = 0, power = 1, rest = i;
        for (int k = 0; k < a; k++) { value = (value + rest % q * power) % q; rest /= q; power = power * x % q; }
        set[i * q + x] = q * x + value;
    }
}
int largest_meeting(const int *set, int l, int m) {
    int most = 0;
    for (int i = 0; i < m; i++) for (int k = 0; k < i; k++) {
        int both = 0;
        for (int x = 0; x < l; x++) for (int y = 0; y < l; y++) both += set[i * l + x] == set[k * l + y];
        if (both > most) most = both;
    }
    return most;
}
```

```c
uint32_t stretch(const uint8_t *f, int l, const int *set, int m, uint64_t z) {
    uint32_t y = 0;
    for (int i = 0; i < m; i++) {
        unsigned x = 0;
        for (int j = 0; j < l; j++) x |= (unsigned)(z >> set[i * l + j] & 1) << j;
        y |= (uint32_t)f[x] << i;
    }
    return y;
}
```

```c
void mixtures(Test t, void *state, int m, const uint32_t *out, int seeds, double *p) {
    double *has = malloc(sizeof *has << m); if (!has) exit(1);
    for (int i = 0; i <= m; i++) {
        const uint32_t low = ((uint32_t)1 << i) - 1;
        for (uint32_t y = 0; y < (uint32_t)1 << m; y++) has[y] = 0;
        for (int z = 0; z < seeds; z++) has[out[z] & low] += 1.0 / seeds;       /* the probability of each beginning */
        p[i] = 0;
        for (uint32_t y = 0; y < (uint32_t)1 << m; y++) if (has[y & low] > 0 && t(state, y)) p[i] += has[y & low] / (1 << (m - i));
    }
    free(has);
}
int guess(Test t, void *state, int m, int i, uint32_t first, uint32_t rest) {
    const int coin = (int)(rest >> i & 1); (void)m;
    return t(state, first | rest) ? coin : 1 - coin;    /* "looks like the generator": keep the coin */
}
```

```c
int neumann(const uint8_t *in, int n, uint8_t *out) {
    int k = 0;
    for (int i = 0; i + 1 < n; i += 2) if (in[i] != in[i + 1]) out[k++] = in[i];
    return k;
}
uint32_t squeeze(const uint64_t *row, int t, uint64_t x) {
    uint32_t y = 0;
    for (int j = 0; j < t; j++) y |= (uint32_t)__builtin_parityll(row[j] & x) << j;
    return y;
}
double distance(const double *p, int size) {
    double sum = 0;
    for (int i = 0; i < size; i++) sum += fabs(p[i] - 1.0 / size);
    return sum / 2;
}
int safe_bits(int k, int e) { const int t = k - 2 * e + 2; return t > 0 ? t : 0; }     /* 1/2 * 2^(-(k-t)/2) <= 2^-e */
```

The predictions are 1024, 1, 25, 4, 20, and 0. For the fourth one: the sum of the 100 steps is 0.4, so one step is at least 0.004.

(a) `best_seed` looks at all edges for each of $`2^{20}`$ seeds, about 10¹³ steps. A good version of `careful_cut` looks at each edge twice, about 2 · 10⁷ steps. So it is about 500,000 times faster. (Ours looks at all edges for each vertex. For large graphs, store the neighbors of each vertex.) But the seeds can be tried in parallel. (b) Step 4 of the proof uses only the definitions of *u* and *v*. It never uses that the test is good. For a silly test, $`p_i - p_{i-1}`$ is small or negative, and then the guess is bad, too. (c) He chooses only words *x* with *Ax* = 0. There are at least $`2^{n-t}`$ of them. So the source has at least *n* − *t* bits of min-entropy, and your output is always 0.

</details>

## Quiz 40

Allow 100 minutes, on paper. Questions 2, 3, 4, 7, and 9 are standard exercises in this field. You find similar ones in [15].

1. True, false, or unknown? (a) BPP = P. (b) If P = NP, then BPP = P. (c) If BPP = P, then nobody needs random numbers any more. (d) There is a function with *l* input bits that is hard for size $`2^{l/10}`$ with advantage 1/4, for each large *l*.
2. Let a graph be a circle with 4 vertices, with the numbers 1, 2, 3, 4 in this order. Calculate the number of cut edges for all 8 seeds of Theorem 40.1(a), and their average.
3. A formula has *m* clauses. Each has three literals with three different variables. (a) Show that a random assignment satisfies 7*m*/8 clauses on average. (b) Describe a program without coins that always finds an assignment that satisfies at least 7*m*/8 clauses.
4. You need 300 sets such that each two have at most 2 places in common. Use Theorem 40.5(a) with the smallest possible prime. How many places are there, and how large are the sets?
5. *Find the mistake.* "In step 6 of Theorem 40.6, we fix most of the seed. But then the seed is not random any more, and the generator needs a random seed. So the proof says nothing about the generator."
6. Let *G* fool circuits of size *S* with error *ε*. We flip the first output bit of *G*. Does the new function fool circuits of size *S* − 1? What if we replace the first output bit by the second one?
7. *Hardness is necessary.* Let $`G_m`$ be as in Theorem 40.3, with *d* = *d*(*m*) < *m*. Let *T* be the set of all words with *d* + 1 bits that are the beginning of some $`G_m(z)`$. (a) Show that no circuit with at most *m* gates decides *T* for the words with *d* + 1 bits. (b) Why is this an exponential lower bound?
8. Calculate the seed length *d* of Theorem 40.7 for *c* = 1/2 and *m* = 1024. Write $`2^d`$ as a power of *m*.
9. A source gives independent bits that are 1 with probability 0.9. (a) How much min-entropy has one bit? (b) How many bits must we take to get 128 bits with a distance of at most $`2^{-64}`$ by Theorem 40.10? (c) How many output bits does von Neumann's method give on average for 1,000 input bits?
10. A programmer writes: "The password is hashed with SHA-256. So the key has 256 random bits." What is wrong? Use the word *min-entropy*.
11. For each of the following, say whether you would use true coins, a generator of Chapter 37, or a pairwise independent function, and why: (a) the key of an encryption; (b) the side of each vertex in a cut; (c) the starting points in a simulation of the weather; (d) the hash function of a table whose inputs are chosen by strangers on the Internet.
12. *Redo steps 2 to 4 of Theorem 40.6.* For a test *C* and a generator with *m* = 4, somebody has measured about $`p_0, \dots, p_4`$ = 0.50, 0.50, 0.58, 0.55, 0.70. Calculate as if these numbers were exact. (a) What is the advantage of *C*? (b) Which bit should one guess from the earlier ones, how, and how often is the guess right? (c) At one place, the step is negative. Can one use it, too?
13. *Why the sets must meet in few places.* Let *l* = 80, *m* = 1024, and let *f* be hard for size $`2^{40}`$ with a small enough advantage. Does the proof of Theorem 40.6 work with sets that meet in fewer than *a* = 40 places? And with *a* = 10?
14. *Find the mistake.* "By Theorem 40.10, the average of $`\delta_A`$ over all tables is tiny. So nearly every table *A* is good for every source with min-entropy *k*. So we choose one good table, print it in the standard, and never need a seed again."
15. *Hard, but easy on average.* Suppose that the functions $`g_l`$ from {0, 1}$`^l`$ to {0, 1} have no small circuits. Build functions $`h_l`$ from {0, 1}$`^{2l}`$ to {0, 1} that have no small circuits either, although a program without any work is right for all but a part $`2^{-l}`$ of the inputs. What does this say about Theorems 40.7 and 40.8?

<details><summary>Answers</summary>

1. (a) Unknown. (b) True, by Theorem 28.10. (c) False. Secrets need them, and programs with coins are often faster and simpler. (d) True. Counting shows it: for a fixed circuit, only a tiny part of all functions agrees with it on 3/4 of the inputs (Theorem 27.5), and there are far fewer small circuits than functions. The difficult part is a hard function *that can be calculated in time* $`2^{kl}`$.
2. The edges are 12, 23, 34, and 41. An edge *uv* is cut if (*u* + *v*) · *z* = 1, with the bitwise sum: 001 + 010 = 011, 010 + 011 = 001, 011 + 100 = 111, and 100 + 001 = 101. For *z* = 000: 0. For 001: 4. For 010: 2, namely 12 and 34. For 011: 2, namely 23 and 41. For 100: 2, namely 34 and 41. For 101: 2, namely 12 and 23. For 110: 2, namely 12 and 41. For 111: 2, namely 23 and 34. The sum is 16, and the average is 2, half of the edges.
3. (a) A clause is false for exactly one of the 8 assignments of its three variables. So it is true with probability 7/8, and the average is the sum. (b) Conditional expectations: go through the variables. For both values of the next variable, calculate the average number of true clauses if all later variables are random. (For each clause, this is 1 if it is already true. Otherwise, it is 1 − $`2^{-j}`$ if *j* of its variables are still free.) Take the better value. The average never falls. At the end, nothing is random, and the number is at least 7*m*/8.
4. *a* = 3, and $`q^3 \ge 300`$, so *q* = 7 (343 sets). There are 49 places, and each set has 7.
5. The probability for a random seed is an average over all ways to fix the bits outside of $`S_i`$. An average is never larger than its largest value. So for at least one way to fix them, the probability over *x* is at least as large. The proof does not say that the generator is used with fixed bits. It says: *if* a test is good on average, *then* there is a good circuit for *f*.
6. Flipped: yes. Let *C* be a circuit of size *S* − 1 for the new function. Put a negation before its first input. This is a circuit of size *S* for *G*, and coins stay coins. For the copied bit: no. The test "are the first two bits equal?" is always true, and for coins it has probability 1/2. (It needs one gate, so this holds for *S* − 1 ≥ 1 and *ε* < 1/2.)
7. (a) Suppose that a circuit with at most *m* gates decides *T*. Use it as a test for the first *d* + 1 bits. For *G*, it always says 1. For coins, it says 1 with a probability of at most $`2^d/2^{d+1}`$ = 1/2. The difference is at least 1/2 > 1/10, a contradiction. (b) $`2^d`$ is at most a polynomial in *m*, say $`m^b`$ for large *m*. So *m* ≥ $`2^{d/b}`$. So for words of length *d* + 1, circuits need more than $`2^{d/b}`$ gates. And one can decide *T* in polynomial time in *m* by writing down all outputs. This time is only exponential in *d*: by Theorem 30.2, *T* has a circuit with fewer than $`2^{d+1}`$ gates, so by (a), *m* < $`2^{d+1}`$. (To get a bound for *all* lengths, one needs a little more care.)
8. *a* = 10, *l* = 80, *B* = 48, *d* = 3840. Since $`2^{10}`$ = *m*, $`2^{3840} = m^{384}`$.
9. (a) −log₂ 0.9 = 0.152 bits. (b) We need *k* = 128 + 128 − 2 = 254 bits of min-entropy. Since the bits are independent, the probabilities are multiplied, and the min-entropies are added. 254/0.1520 = 1671.0..., so 1672 bits. (c) A pair gives an output with probability 2 · 0.9 · 0.1 = 0.18. There are 500 pairs, so 90 bits on average.
10. A function cannot add randomness. If 1 percent of all people use a certain password, then the key has a certain value with probability 1/100, so it has less than 7 bits of min-entropy. An attacker tries the hash values of the most common passwords. The 256 bits look random only to somebody who does not try this.
11. (a) True coins (extracted from a good source), perhaps stretched by a generator of Chapter 37. An attacker looks for each weakness. (b) Pairwise independent: the proof needs no more. (c) A generator with a written seed. One wants to repeat the run. There is no proof for the special calculation, so one compares several generators. (d) A function with a secret random seed. Pairwise independence is enough if strangers cannot learn anything about the seed from the times. If they can, one uses a pseudorandom function (Chapter 38).
12. (a) $`p_4 - p_0`$ = 0.20. (b) The largest step is $`p_4 - p_3`$ = 0.15. So guess bit 4: give the bits 1 to 3 and a coin *r* to *C*. If *C* says 1, guess *r*, otherwise 1 − *r*. This is right with probability 0.50 + 0.15 = 0.65. (c) Yes. For bit 3, the guess is right with probability 0.50 − 0.03 = 0.47. Turn it around, and it is right with probability 0.53.
13. With *a* = 40, no. Two sets may have 39 common places. For the small circuits, the proof then only promises at most 1023 · $`2^{39}`$ gates, which is nearly $`2^{49}`$. A circuit of this size for *f* does not contradict hardness for size $`2^{40}`$, so the proof says nothing. With *a* = 10, they need at most $`2^{20}`$ gates. Then the proof works for all tests with *S* + 2 + $`2^{20}`$ ≤ $`2^{40}`$ gates.
14. The order is wrong. The theorem says: for each source, nearly all tables are good. The bad tables can be different ones for each source. For *every* fixed table and *k* ≤ *n* − 1, there is a bad source: all words *x* for which the *first row* of *A* gives 0, each with the same probability. These are at least $`2^{n-1}`$ words, so the min-entropy is at least *n* − 1. But the first output bit is always 0. If the table is in the standard, then an opponent who can influence the source knows it. The table must be chosen independently of the source.
15. Let $`h_l(x, y)`$ = $`g_l(x)`$ if *y* consists of zeros only, and 0 otherwise. A small circuit for $`h_l`$ gives a small circuit for $`g_l`$: set *y* to zeros. But the answer "0" is right whenever *y* is not zero, so for all but at most a part $`2^{-l}`$ of the inputs. So "no small circuit is always right" (Theorem 40.8) is much weaker than "no small circuit is right for clearly more than half" (Theorem 40.7). This is why Theorem 40.8 needs one more idea, the encoding with an error-correcting code.

If you missed question 1, 5, 7, 12, or 13, reread Sections 40.2 to 40.4; for 2 and 3, 40.1; for 4, 6, 8, and 15, 40.3 and 40.4; for 9, 10, and 14, 40.5; and for 11, "From idea to use".

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| derandomization | 去隨機化 | seed | 種子 |
| fooling circuits | 騙過電路 | hard on average | 平均情況困難 |
| (combinatorial) design | 組合設計 | conditional expectations | 條件期望值法 |
| min-entropy | 最小熵 | statistical distance | 統計距離 |
| extractor | 隨機性提取器 | hardness amplification | 困難度放大 |

## References

1. Michael Luby, "A Simple Parallel Algorithm for the Maximal Independent Set Problem", *SIAM Journal on Computing* 15(4), 1986, pp. 1036–1053. [doi:10.1137/0215074](https://doi.org/10.1137/0215074).
2. Noam Nisan and Avi Wigderson, "Hardness vs Randomness", *Journal of Computer and System Sciences* 49(2), 1994, pp. 149–167. (First presented in 1988.) [doi:10.1016/S0022-0000(05)80043-1](https://doi.org/10.1016/S0022-0000%2805%2980043-1).
3. Russell Impagliazzo and Avi Wigderson, "P = BPP if E Requires Exponential Circuits: Derandomizing the XOR Lemma", *STOC* 1997, pp. 220–229. [doi:10.1145/258533.258590](https://doi.org/10.1145/258533.258590).
4. Valentine Kabanets and Russell Impagliazzo, "Derandomizing Polynomial Identity Tests Means Proving Circuit Lower Bounds", *Computational Complexity* 13, 2004, pp. 1–46. [doi:10.1007/s00037-004-0182-6](https://doi.org/10.1007/s00037-004-0182-6).
5. Noam Nisan, "Pseudorandom Generators for Space-Bounded Computation", *Combinatorica* 12(4), 1992, pp. 449–461. (First presented in 1990.) [doi:10.1007/BF01305237](https://doi.org/10.1007/BF01305237).
6. Omer Reingold, "Undirected Connectivity in Log-Space", *Journal of the ACM* 55(4), 2008, article 17. (First presented in 2005.) [doi:10.1145/1391289.1391291](https://doi.org/10.1145/1391289.1391291).
7. OpenAI, collection of mathematical manuscripts written by an AI model, October 2026, family 103. [github.com/openai/math](https://github.com/openai/math). The collection itself says that some parts may contain mistakes. Seen in December 2026.
8. John von Neumann, "Various Techniques Used in Connection with Random Digits", in *Monte Carlo Method*, National Bureau of Standards Applied Mathematics Series 12, 1951, pp. 36–38.
9. Russell Impagliazzo, Leonid A. Levin, and Michael Luby, "Pseudo-random Generation from One-way Functions", *STOC* 1989, pp. 12–24. [doi:10.1145/73007.73009](https://doi.org/10.1145/73007.73009).
10. Luca Trevisan, "Extractors and Pseudorandom Generators", *Journal of the ACM* 48(4), 2001, pp. 860–879. (First presented in 1999.) [doi:10.1145/502090.502099](https://doi.org/10.1145/502090.502099).
11. The Linux kernel, file `drivers/char/random.c`. [github.com/torvalds/linux](https://github.com/torvalds/linux/blob/master/drivers/char/random.c). Read in December 2026.
12. Meltem Sönmez Turan and others, *Recommendation for the Entropy Sources Used for Random Bit Generation*, NIST Special Publication 800-90B, January 2018. [csrc.nist.gov](https://csrc.nist.gov/pubs/sp/800/90/b/final).
13. Gautam A. Kavuri and others, "Traceable random numbers from a non-local quantum advantage", *Nature*, June 2025. [doi:10.1038/s41586-025-09054-3](https://doi.org/10.1038/s41586-025-09054-3).
14. The preprint of the same paper, November 2024. [arXiv:2411.05247](https://arxiv.org/abs/2411.05247).
15. Salil P. Vadhan, "Pseudorandomness", *Foundations and Trends in Theoretical Computer Science* 7(1–3), 2012, pp. 1–336. [doi:10.1561/0400000010](https://doi.org/10.1561/0400000010).
