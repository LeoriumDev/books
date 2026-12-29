# Chapter 32. Interactive proofs

How can you convince a friend that a formula has no solution? If it had one, you could write the solution on a card, and your friend would check it in a second. But there is no solution. What do you write on the card?

For all we know, every *written* proof that a formula is unsatisfiable can be hopelessly long. In this chapter, your friend may do two more things: ask questions, and toss coins. This changes everything. After a short conversation, your friend will be convinced, although you have unlimited computing power, may lie as cleverly as you can, and your friend has only a small computer.

The main tool is the *sum-check protocol*. It is also one of the few ideas in this part that run in products today.

By the end of the chapter you should be able to:

- say what a prover and a verifier may do, and what completeness and soundness mean;
- explain why a conversation without random numbers brings nothing new;
- show that two graphs are different by a protocol, and prove that a liar fails;
- turn a formula into a polynomial;
- run the sum-check protocol by hand on a small example, and prove that a false sum is caught;
- build the best possible cheating prover, and measure how rarely it wins.

You need Chapters 20, 22, 27, and 28.

## 32.1 Proof as conversation

Look at NP once more. A language is in NP if each word in it has a short proof that a fast program can check. We can tell this as a story with two persons.

- The **prover** knows everything and has unlimited time. It wants to convince the verifier that a word *w* is in the language *L*. It may lie.
- The **verifier** is a program that runs in polynomial time. It does not trust the prover.

The prover's **claim** is always the sentence "*w* is in *L*". If *w* is really in *L*, we speak of a **true claim**, and otherwise of a **false claim**. An **honest prover** has a true claim and follows the plan of the protocol.

For NP, the story is short. The prover sends one message, the certificate. The verifier checks it and says yes or no.

Now let them talk. The verifier may ask a question, get an answer, ask the next question depending on this answer, and so on.

<figure>
<img src="../figures/fig32-1.svg" width="680" alt="A conversation in time. On the left the verifier with a coin and little time, on the right the prover with unlimited time. Messages go back and forth, and at the end the verifier says accept or reject.">
<figcaption><b>Figure 32.1</b> An interactive proof. The verifier must finish in polynomial time, so there are only polynomially many messages, and it can read only a polynomial number of signs.</figcaption>
</figure>

Does the conversation help? Not yet, as long as the verifier tosses no coins.

<div class="thm" id="thm-32-1" data-status="proved" data-uses="20.1">

**Theorem 32.1 (without random numbers, a conversation is a certificate).** Let *V* be a verifier that uses no random numbers and runs in polynomial time. Suppose that for each *w* in *L* there is a prover that makes *V* accept *w*, and that for *w* not in *L* no prover can do this. Then *L* is in NP.

</div>
<div class="proof">

*Idea.* Without coins, the questions can be predicted. So the prover can write all answers on one card.

1. As certificate for *w* we take the list of all messages of the prover in a conversation in which *V* accepts. If *V* stops reading a long message before its end, only the part that it has read is in the list. *V* runs in polynomial time, so the list has polynomial length.
2. The checker for the certificate simulates *V* on *w*. Each time *V* waits for a message, the checker hands over the next one from the list. At the end it accepts if *V* accepts. If the list ends too early, or if the time of *V* is over, the checker rejects. This takes polynomial time.
3. If *w* is in *L*, some prover makes *V* accept. Its messages are a certificate that the checker accepts.
4. If the checker accepts some list for *w*, then consider the prover that simply sends the messages of this list one after the other. *V* has no coins, so against this prover it does exactly what it did in the simulation, and it accepts. So *w* is in *L*.
5. By steps 3 and 4, *w* is in *L* if and only if some certificate is accepted. That is the definition of NP.

</div>

So questions alone are worth nothing. What the prover must fear is a question that it *cannot predict*.

### The definition

Now the verifier gets random bits. Then it can make mistakes, so we have to allow a small probability of error, as in Chapter 28.

<div class="thm" id="thm-32-2" data-status="definition" data-uses="19.7 27.1">

**Definition 32.2 (interactive proof, IP).** A **verifier** is a program *V* that exchanges messages with a prover and runs in polynomial time in the length of its input *w*. It may toss coins, and it may choose a number uniformly from 0 to *N* − 1 for any *N* that it has calculated. Each such choice is independent of everything before. It reads each message letter by letter, from its beginning. A **prover** is any function that, from *w* and all messages so far, gives the next message. *V* is an **interactive proof** for the language *L* if

- **completeness:** for every *w* in *L* there is a prover such that *V* accepts with probability at least 2/3;
- **soundness:** for every *w* not in *L* and *every* prover, *V* accepts with probability at most 1/3.

IP is the class of all languages that have an interactive proof.

</div>

Read the two quantifiers (Chapter 2). For a true claim, there must be *one* prover who can convince *V*. For a false claim, *all* provers must fail, also those who know the program of *V* and calculate for a thousand years. The rule "letter by letter" is not a small detail. If *V* could jump to any place of an enormously long message, it would be a different and much stronger model. Chapter 35 is about it.

The one thing that a prover does not see is the random choices of *V*, unless *V* sends them.

May a prover toss coins, too? It would not help. For each fixed result of its coins, the prover is a function, and the bound 1/3 holds for it. So the bound also holds for the average. And if a prover with coins wins with a probability of at least 2/3, then some fixed result of its coins wins at least as often.

In Chapter 28, a program had only coins. With coins alone, one cannot choose exactly uniformly from three numbers in a fixed time. But one can choose a number with enough binary digits, and try again if it is too large. Each try succeeds with a probability of at least 1/2. If the verifier needs at most *t* numbers, it tries at most 100 + log *t* times for each, and if this is not enough, it stops and *accepts*. This has a probability of at most $`2^{-100}`$ in all. So a true claim that was always accepted is still always accepted, and a false claim wins at most $`2^{-100}`$ more often. All protocols of this chapter have room for this. For any other verifier, one first makes the error smaller by repeating (see below). So the class IP stays the same.

The probability is over the random choices of *V* only. The input *w* is not random. A false claim is caught with probability at least 2/3 for the *worst* input and the *cleverest* liar.

All protocols in this chapter have a stronger completeness: a true claim with an honest prover is *always* accepted. This is called **perfect completeness**. Then the error is easy to reduce.

<div class="thm" id="thm-32-3" data-status="proved" data-uses="32.2">

**Theorem 32.3 (repetition).** Let *V* be a verifier with perfect completeness that accepts each false claim with probability at most *e*, whatever the prover does. Let *V*′ run *V* *k* times, one run after the other, each with new random bits, and accept if all *k* runs accept. Then *V*′ has perfect completeness, and it accepts each false claim with probability at most $`e^k`$, whatever the prover does.

</div>
<div class="proof">

*Idea.* A cheating prover may remember earlier runs. But this memory does not help it to predict new coins.

1. If the claim is true and the prover is honest in each run, all runs accept. So *V*′ accepts.
2. Let the claim be false, and take any prover for *V*′. Look at run number *i*. Fix everything that happened in the runs before it.
3. With the past fixed, what the prover does in run *i* depends only on the messages of run *i*. So it behaves like a prover for a single run of *V*. The random bits of run *i* are new, so *V* accepts in this run with probability at most *e*.
4. Step 3 holds for each possible past. So, given that the runs 1 to *i* − 1 have accepted, run *i* accepts with probability at most *e*.
5. The probability that all *k* runs accept is the product of these *k* conditional probabilities. So it is at most $`e^k`$.

</div>

With *e* = 1/2 and *k* = 100, a liar succeeds with probability at most $`2^{-100}`$. Without perfect completeness, one takes a majority vote as in Chapter 28. This also makes the error as small as one likes, but it needs a gap, such as 2/3 against 1/3, and more runs. (The runs are not independent if the prover remembers, but step 3 gives a bound for each run, whatever happened before, and this is enough.)

### Check yourself

1. In Definition 32.2, someone exchanges the quantifiers in soundness: "for every *w* not in *L* there is a prover such that *V* accepts with probability at most 1/3". Why is this useless?
2. Why is NP a subset of IP?
3. Where does the proof of Theorem 32.1 fail if *V* tosses coins?

<details><summary>Answers</summary>

1. A prover that sends nonsense always exists. The condition would hold for nearly every verifier, and it would say nothing about clever liars.
2. The verifier waits for one message, the certificate, and checks it. It needs no random bits. True claims are accepted with probability 1, false ones with probability 0.
3. First in step 2: the checker has no coins, so it cannot simulate *V*. One could write the coins into the certificate, too. Then step 4 fails: in the real conversation, *V* has other coins and asks other questions, and the prepared answers do not fit.

</details>

## 32.2 Two graphs that are not the same

A first example shows the power of secret coins. A graph has vertices, numbered 0 to *n* − 1, and edges between some of them. Two graphs are **isomorphic** if one can be turned into the other by giving the vertices new numbers. Such a renaming is a permutation π, and we write π(*G*) for the renamed graph.

<figure>
<img src="../figures/fig32-2.svg" width="680" alt="Three graphs with six vertices and six edges. G0 is a ring. G1 is two triangles. H is G0 with new names and a new drawing. H looks different from both, but it is a ring as well.">
<figcaption><b>Figure 32.2</b> G₀ and G₁ both have 6 vertices and 6 edges, and each vertex has 2 neighbors. But they are not isomorphic: in G₀ you can walk from every vertex to every other one. H was made from G₀ with the permutation written below it.</figcaption>
</figure>

To prove that two graphs *are* isomorphic is easy: show the permutation. So this problem is in NP. To prove that they are *not* isomorphic is different. There are *n*! permutations, and none of them works. Nobody knows short certificates for this. But there is a short conversation. The verifier has the two graphs, $`G_0`$ and $`G_1`$:

1. The verifier tosses a coin and gets *b*, 0 or 1. It chooses a random permutation π, each with the same probability, and sends *H* = π($`G_b`$). It keeps *b* and π secret.
2. The prover answers with a bit *c*.
3. The verifier accepts if *c* = *b*.

"I mixed one of your graphs. Tell me which one it was." If the graphs are not isomorphic, the prover can find out. If they are isomorphic, nobody can.

<div class="thm" id="thm-32-4" data-status="proved" data-uses="32.2 32.3">

**Theorem 32.4 (graph non-isomorphism).** The language of all pairs of graphs that are not isomorphic is in IP.

</div>
<div class="proof">

*Idea.* For different graphs, *H* tells where it comes from. For isomorphic graphs, *H* has the same distribution in both cases, so it tells nothing.

1. If the input is not a pair of graphs with the same number *n* of vertices, the verifier decides alone. Otherwise it runs the protocol above. It runs in polynomial time: it chooses a permutation and renames the vertices.
2. *Completeness.* Let $`G_0`$ and $`G_1`$ be not isomorphic. *H* is isomorphic to $`G_b`$. If it were also isomorphic to the other graph, then the two graphs would be isomorphic to each other, by one renaming after the other. So *H* is isomorphic to exactly one of them. The prover has unlimited time. It tries all permutations, finds out which one, and answers *c* = *b*. The verifier always accepts.
3. *Soundness.* Let the graphs be isomorphic, with $`\sigma(G_0) = G_1`$. Take any graph *H*. We compare two sets of permutations: *A*, those with $`\pi(G_0) = H`$, and *B*, those with $`\pi(G_1) = H`$.
4. If π is in *B*, then "first σ, then π" turns $`G_0`$ into $`\pi(G_1) = H`$, so it is in *A*. If ρ is in *A*, then "first σ backward, then ρ" turns $`G_1`$ into $`\rho(G_0) = H`$, so it is in *B*. These two steps undo each other. So *A* and *B* have the same number of elements.
5. All permutations have the same probability. So the probability to see *H* is the same for *b* = 0 and for *b* = 1. Since both values of *b* have the probability 1/2, after seeing *H* each of them still has the probability 1/2.
6. The answer *c* depends only on the two graphs and *H*. (If the prover tosses coins, fix them first.) So for each *H*, *c* = *b* with probability exactly 1/2. The verifier accepts with probability 1/2.
7. Two runs reduce this to 1/4 by Theorem 32.3, and 1/4 ≤ 1/3. So the two runs together are an interactive proof.

</div>

This program plays 10,000 rounds, for two different graphs and for two isomorphic ones. The prover counts how many of the 720 permutations lead from each graph to *H*:

```text
a ring and two triangles: 10000 of 10000 answers are right
    in the last round, 12 permutations turn G0 into H, and 0 turn G1 into H
a ring and the same ring, renamed: 5006 of 10000 answers are right
    in the last round, 12 permutations turn G0 into H, and 12 turn G1 into H

```

<figure>
<img src="../figures/fig32-3.svg" width="680" alt="How many of the 720 renamings lead to a given ring H? Left, G0 a ring and G1 two triangles: 12 from G0 and 0 from G1, so the answer is known. Right, both are rings: 12 and 12, so the answer can only be guessed.">
<figcaption><b>Figure 32.3</b> The sets <i>A</i> and <i>B</i> of the proof. Each square is one permutation that turns the graph into <i>H</i>. A ring of 6 has 12 such permutations: 6 rotations, and 6 with a change of direction.</figcaption>
</figure>

It is essential that the prover does not see the coin *b*. If it could look over the verifier's shoulder, it would answer correctly in every case. We say that the protocol uses **private coins**.

### Check yourself

1. The verifier is lazy and always uses the same permutation π, which the prover knows. Which part of the proof breaks?
2. Is graph non-isomorphism in coNP?

<details><summary>Answers</summary>

1. Soundness. If $`G_0`$ and $`G_1`$ are isomorphic but not equal, the prover calculates π($`G_0`$) and π($`G_1`$). If they differ, it knows which one was sent. Completeness still holds.
2. Yes. Its complement, isomorphism, is in NP. (Words that are not a pair of graphs cause no trouble: they are easy to recognize.)

</details>

## 32.3 Checking a sum

Now we come to the main tool. Let *p* be a prime number. All numbers in this section are the remainders 0, 1, ..., *p* − 1, and we calculate modulo *p*.

Let $`g(x_1, \ldots, x_n)`$ be a polynomial in *n* variables. Its degree in the variable $`x_i`$ is the largest exponent of $`x_i`$ in *g*. For example, $`x_1^2x_2 + x_2`$ has degree 2 in $`x_1`$ and degree 1 in $`x_2`$. Suppose the verifier can evaluate *g* at any single point. The prover claims:

```math
\sum_{x_1 \in \{0,1\}} \; \sum_{x_2 \in \{0,1\}} \cdots \sum_{x_n \in \{0,1\}} g(x_1, \ldots, x_n) = K .
```

The sum has $`2^n`$ terms. For *n* = 100, the verifier can never add them up itself. It has time for one term, or a few. How can it check the claim?

### One variable at a time

Take our running example, with *n* = 3, *p* = 101, and a certain polynomial *g* that comes from a formula. (You will see it in Section 32.4.) Here are its eight values and their partial sums:

<figure>
<img src="../figures/fig32-4.svg" width="680" alt="The eight assignments of x1, x2, x3 as a tree. The leaves are the values of g. Each inner number is the sum of the two below it. At the top is 4.">
<figcaption><b>Figure 32.4</b> The sum as a tree. The leaves are the eight values of <i>g</i>. Each inner node is the sum of the two nodes below it. The claim is about the root, <i>K</i> = 4.</figcaption>
</figure>

A first idea: the prover says "4, because the left half gives 2, and the right half gives 2". The verifier checks 2 + 2 = 4. Then it follows *one* branch, chosen by a coin, and asks for the two parts of this half, and so on to a leaf. The leaf it checks itself.

Suppose that the claim is false. Then in each step at least one of the two parts must be false. But a clever liar puts the lie into one branch only. The verifier takes this branch with probability 1/2 in each round, and it meets the lie at the leaf with probability only $`2^{-n}`$. For *n* = 100, that is nothing.

The trick is to have *p* branches instead of two. The polynomial *g* has values also for $`x_1`$ = 2, 3, 4, ..., although these have no meaning for the formula. And if the degree is small, a polynomial that is false must be false *almost everywhere*. A lie cannot hide in one branch.

### The protocol

Let *d* ≥ 1 be a number with *d* < *p* such that *g* has degree at most *d* in each variable. The verifier knows *p*, *n*, *d*, and *K*. It keeps a **current claim** *C*. At the beginning *C* = *K*.

In round *i*, for *i* = 1, ..., *n*:

1. The prover sends a polynomial $`s_i(X)`$ in one variable with degree at most *d*. It is written as the list of its values at 0, 1, ..., *d*. If the prover is honest, it sends the partial sum in which the earlier variables have the values $`r_1, \ldots, r_{i-1}`$, the variable $`x_i`$ is left open, and the later ones run through 0 and 1:

    $$g_i(X) = \sum_{x_{i+1} \in \lbrace 0,1\rbrace } \cdots \sum_{x_n \in \lbrace 0,1\rbrace } g(r_1, \ldots, r_{i-1}, X, x_{i+1}, \ldots, x_n) .$$

2. The verifier checks that the message has *d* + 1 numbers, that each number is from 0 to *p* − 1, and that $`s_i(0) + s_i(1) = C`$. If not, it rejects.
3. The verifier chooses a number $`r_i`$ uniformly from 0 to *p* − 1, independently of everything before, and sends it. Now $`C = s_i(r_i)`$ is the new claim.

After round *n*, the verifier evaluates *g* itself, once, at the point $`(r_1, \ldots, r_n)`$. It accepts if the result is *C*.

By Theorem 27.9(b), *d* + 1 values belong to exactly one polynomial of degree at most *d*. So with this way of writing, a message *cannot* have a degree that is too large. Here is a run for our example with an honest prover. The degree is at most 4, so each message has five numbers:

```text
claim: the formula has 4 solutions
round 1, values at 0..4:   2   2   0  97  91   (2 + 2 = 4 modulo 101)
   random number 29, new claim 99
round 2, values at 0..4:  98   1  31  21   6   (98 + 1 = 99 modulo 101)
   random number 14, new claim 9
round 3, values at 0..4:  10 100  67  48 100   (10 + 100 = 9 modulo 101)
   random number 33
last check passes: ACCEPT

```

In the first line, $`s_1(0) = 2`$ and $`s_1(1) = 2`$ are the numbers from the second level of the tree. The other three values belong to branches that do not exist in the tree. The random number is 29, and $`s_1(29) = 99`$ modulo 101. So the claim is now: "the sum over $`x_2`$ and $`x_3`$ of $`g(29, x_2, x_3)`$ is 99." One variable has disappeared.

### Why a liar fails

And this is a run with the false claim 5. The prover cheats as well as it can:

```text
claim: the formula has 5 solutions
round 1, values at 0..4:  87  19   0  97  91   (87 + 19 = 5 modulo 101)
   random number 29, new claim 95
round 2, values at 0..4:  61  34  31  21   6   (61 + 34 = 95 modulo 101)
   random number 14, new claim 83
round 3, values at 0..4:  38  45  67  48 100   (38 + 45 = 83 modulo 101)
   random number 33
last check fails: REJECT

```

It passes each check in the middle. The sums are always right, because the prover can choose its polynomial to fit. But the last check fails. The proof needs one fact about polynomials from Chapter 27:

<div class="thm" id="thm-32-5" data-status="proved" data-uses="27.7 27.8 27.9">

**Lemma 32.5 (two polynomials).** Let *s* and *t* be polynomials in one variable modulo a prime *p*, both of degree at most *d*, and not the same polynomial. Then there are at most *d* numbers *r* from 0 to *p* − 1 with *s*(*r*) = *t*(*r*).

</div>
<div class="proof">

1. By Theorem 27.7, the numbers modulo *p* are a field (Definition 27.8): one can add, subtract, multiply, and divide by everything except 0.
2. So the statement is Theorem 27.9(c) for this field.

</div>

<figure>
<img src="../figures/fig32-5.svg" width="680" alt="The values of the true polynomial of round 1 and of a false one, modulo 31, at the points 0 to 30. They agree only at the four points 2, 3, 4, and 5.">
<figcaption><b>Figure 32.5</b> Round 1 of the example modulo 31. The circles are the true polynomial, with the sum 4. The crosses are the best false one, with the sum 5. Both have degree at most 4, so they agree at no more than 4 of the 31 points.</figcaption>
</figure>

<div class="thm" id="thm-32-6" data-status="proved" data-uses="27.2 32.5">

**Theorem 32.6 (sum-check).** Let *g* be a polynomial in *n* variables modulo a prime *p*, with degree at most *d* in each variable. Let *T* be the sum of *g* over all points with coordinates 0 and 1, modulo *p*.

- If *K* = *T*, the verifier accepts the honest prover with probability 1.
- If *K* ≠ *T*, then for every prover the verifier accepts with probability at most *nd*/*p*.

</div>
<div class="proof">

*Idea.* At the beginning the claim is false, and if the verifier accepts, the claim is true at the end. So in some round it changed from false to true. In that round, the random number hit one of at most *d* points.

1. We compare the claims with the truth. Let $`C_0 = K`$, and let $`C_i = s_i(r_i)`$ be the claim after round *i*. Let $`T_0 = T`$, and let $`T_i`$ be the sum of $`g(r_1, \ldots, r_i, x_{i+1}, \ldots, x_n)`$ over all values 0 and 1 of the remaining variables. In particular, $`T_n = g(r_1, \ldots, r_n)`$.
2. Let $`g_i`$ be the honest polynomial of round *i*, as in the protocol. By its definition, $`g_i(0) + g_i(1) = T_{i-1}`$ and $`g_i(r_i) = T_i`$. It is a sum of polynomials with degree at most *d* in *X*, so its degree is at most *d*.
3. *Completeness.* Let *K* = *T* and $`s_i = g_i`$ in each round. Then $`C_0 = T_0`$. If $`C_{i-1} = T_{i-1}`$, then $`s_i(0) + s_i(1) = T_{i-1} = C_{i-1}`$, so the check passes, and $`C_i = g_i(r_i) = T_i`$. So claim and truth stay equal through all rounds. At the end $`C_n = T_n = g(r_1, \ldots, r_n)`$, and the verifier accepts.
4. *Soundness.* Let *K* ≠ *T*, so $`C_0 \ne T_0`$. Suppose that the verifier accepts. Then its last check gives $`C_n = T_n`$. So there is a first round *i* with $`C_i = T_i`$, and before it $`C_{i-1} \ne T_{i-1}`$. We say that the liar is *lucky* in round *i*.
5. How probable is this for a fixed *i*? Fix all messages and random numbers before $`r_i`$. Suppose $`C_{i-1} \ne T_{i-1}`$, and that the check of round *i* passes. Then $`s_i(0) + s_i(1) = C_{i-1} \ne T_{i-1} = g_i(0) + g_i(1)`$. So $`s_i`$ and $`g_i`$ are not the same polynomial.
6. Both have degree at most *d*. By Lemma 32.5, there are at most *d* numbers *r* with $`s_i(r) = g_i(r)`$. The number $`r_i`$ is chosen *after* $`s_i`$ was sent, and all *p* values have the same probability. So $`C_i = T_i`$, that is, $`s_i(r_i) = g_i(r_i)`$, happens with probability at most *d*/*p*.
7. This holds for each possible past, so the liar is lucky in round *i* with probability at most *d*/*p*.
8. By step 4, the verifier accepts only if the liar is lucky in at least one of the *n* rounds. By the union bound, the probability is at most *n* × *d*/*p*.

</div>

<figure>
<img src="../figures/fig32-6.svg" width="680" alt="Two runs with the false claim 5. In the first, claim and truth differ after each round, and the last check fails. In the second, the random number 3 in round 2 is one of the four lucky points, and from then on claim and truth are equal.">
<figcaption><b>Figure 32.6</b> Claims and truths modulo 101 in two other runs with the false claim 5. In the upper run, the claim is false to the end. In the lower run, the random number 3 of round 2 is one of the 4 points where the false polynomial agrees with the true one. From then on the liar can be honest.</figcaption>
</figure>

How much work is it? The prover sends *n*(*d* + 1) numbers in all. The verifier does a few calculations with each, and it evaluates *g* once. For *n* = 100, *d* = 300, and a prime near $`2^{101}`$, these are 30,100 numbers of 13 bytes, or about 390 kilobytes. The sum has $`2^{100}`$ terms. The probability that a lie survives is at most 30,000/$`2^{101}`$, which is less than $`10^{-25}`$.

The prover, on the other hand, has to add up exponentially many terms if it uses the simple method, and nobody knows a fast one for all formulas. This is typical for this chapter: the verifier is weak and the prover is strong.

### Check yourself

1. In the second run above, the first message begins with 87 and 19. Check the verifier's calculation.
2. What goes wrong if the verifier sends all its random numbers $`r_1, \ldots, r_n`$ at the beginning?
3. A friend wants another way of writing: the prover may send any short expression in *X*, for example 1 − $`X^{p-1}`$. What goes wrong if the verifier does not check the degree?

<details><summary>Answers</summary>

1. 87 + 19 = 106, and 106 − 101 = 5, the claim.
2. In step 6, $`r_i`$ must be chosen after $`s_i`$. If the liar knows $`r_i`$, it sends a false polynomial that agrees with the true one at $`r_i`$. For *d* ≥ 2, this always works, so a false claim becomes true with certainty in round 1. (For *d* = 1, there is one exception: a polynomial of degree 1 with the sum *C* always has the value *C*/2 at the point 1/2.)
3. For *X* = 0, the expression 1 − $`X^{p-1}`$ is 1. For all other values it is 0, by Fermat's little theorem (Theorem 27.13). So the liar can add a multiple of it to the true polynomial. This changes only the value at 0, and the sum fits. A random number hits 0 only with probability 1/*p*. In every other case the lie survives.

</details>

## 32.4 From formulas to polynomials

We want to use sum-check for formulas. So we need a polynomial that counts solutions: it must be 1 for an assignment that satisfies the formula, and 0 for the others.

Write 1 for true and 0 for false. Then:

**Table 32.1** Logic as arithmetic. This translation is called **arithmetization**.

| logic | polynomial | why it is right for 0 and 1 |
|---|---|---|
| *x* | *x* | |
| not *x* | 1 − *x* | exchanges 0 and 1 |
| *A* and *B* | *a* × *b* | 1 only if both are 1 |
| *A* or *B* or *C* | 1 − (1 − *a*)(1 − *b*)(1 − *c*) | "or" is false only if all are false (De Morgan) |

For example, the clause ($`x_1`$ or not $`x_2`$ or $`x_3`$) becomes $`1 - (1 - x_1)\,x_2\,(1 - x_3)`$. In the middle, 1 − (1 − $`x_2`$) = $`x_2`$. The formula of our example is

```math
(x_1 \lor x_2 \lor x_3) \land (\lnot x_1 \lor x_2 \lor x_3) \land (x_1 \lor \lnot x_2 \lor x_3) \land (\lnot x_1 \lor \lnot x_2 \lor \lnot x_3) .
```

It has 4 solutions: 001, 011, 101, and 110, as you see at the leaves of Figure 32.4. As a program:

```c
num g(const Cnf *f, const num *x) {
    num product = 1;
    for (int c = 0; c < f->m; c++) {
        num all_false = 1;
        for (int k = 0; k < 3; k++) {
            int l = f->lit[c][k];
            all_false = mul(all_false, l > 0 ? sub(1, x[l - 1]) : x[-l - 1]);
        }
        product = mul(product, sub(1, all_false));
    }
    return product;
}

num sum(const Cnf *f, num *x, int fixed) {
    if (fixed == f->n) return g(f, x);
    x[fixed] = 0; num a = sum(f, x, fixed + 1);
    x[fixed] = 1; num b = sum(f, x, fixed + 1);
    return add(a, b);
}

void honest(const Cnf *f, const num *r, int i, num, num *s) {
    num x[MAXN];
    for (int k = 0; k < i; k++) x[k] = r[k];
    for (int t = 0; t <= f->m; t++) { x[i] = (num)t; s[t] = sum(f, x, i + 1); }
}
```

The function `g` never multiplies the product out. Written as a sum of terms, the polynomial could have exponentially many of them. As a product of clauses, it is as short as the formula, and one evaluation is fast.

<div class="thm" id="thm-32-7" data-status="proved" data-uses="20.8">

**Lemma 32.7 (arithmetization).** Let φ be a formula in conjunctive normal form with *n* variables and *m* clauses, such that no variable occurs twice in the same clause. Let *g* be the product of its *m* clause polynomials, modulo a prime *p*. Then

- for each assignment of 0 and 1, *g* is 1 if the assignment satisfies φ, and 0 if not;
- *g* has degree at most *m* in each variable;
- *g* can be evaluated at any point in polynomial time in the length of φ and the number of digits of *p*;
- the sum of *g* over all $`2^n`$ assignments is the number of solutions of φ, modulo *p*.

</div>
<div class="proof">

*Idea.* Check the table line by line, and count degrees.

1. For the values 0 and 1, a literal's polynomial has the value of the literal. The product of the factors 1 − (literal) is 1 exactly if all literals of the clause are 0, and 0 otherwise. So the clause polynomial is 0 if the clause is false, and 1 if it is true.
2. φ is true if all clauses are true. So the product *g* is 1 for a solution, and 0 if at least one clause is false. This is the first part.
3. In a clause, each variable occurs at most once, in one factor of degree 1. So the clause polynomial has degree at most 1 in each variable. The product of *m* clause polynomials has degree at most *m* in each variable.
4. An evaluation needs a few additions and multiplications modulo *p* for each literal, and each of them takes polynomial time in the number of digits of *p*.
5. By the first part, the sum of *g* adds one 1 for each solution. So it is the number of solutions, and calculating modulo *p* takes its remainder.

</div>

The condition about the clauses costs nothing. If a literal occurs twice in a clause, remove one of them. If a clause contains both *x* and not *x*, it is always true, so remove the clause. After this, some variable may occur nowhere. We still count it: *n* stays the number of variables of the original formula. A variable that occurs nowhere doubles the number of solutions, and it also doubles the sum of *g*.

### Check yourself

1. Write ($`x_1`$ or $`x_2`$) as a polynomial, and multiply it out.
2. Your friend writes "or" as *a* + *b*. For which values is this wrong? What would the sum of *g* count then?

<details><summary>Answers</summary>

1. 1 − (1 − $`x_1`$)(1 − $`x_2`$) = $`x_1 + x_2 - x_1 x_2`$.
2. For *a* = *b* = 1 it gives 2. An assignment that satisfies both literals of a clause would be counted more than once.

</details>

## 32.5 Convinced that there is no solution

Everything is ready for the result of the introduction. We even get more: the prover can convince the verifier of the *exact number* of solutions.

<div class="thm" id="thm-32-8" data-status="cited" data-uses="">

**Theorem 32.8 (Bertrand's postulate, proved by Chebyshev in 1852).** For every integer *N* > 1 there is a prime number *p* with *N* < *p* < 2*N* [9].

</div>

<div class="thm" id="thm-32-9" data-status="proved" data-uses="28.7 32.2 32.6 32.7 32.8">

**Theorem 32.9 (counting solutions).** The language of all pairs (φ, *K*) such that φ is a 3CNF formula with exactly *K* solutions is in IP, with perfect completeness.

</div>
<div class="proof">

*Idea.* Run sum-check on the polynomial of φ, modulo a prime that is larger than every possible count.

1. Let φ have *n* variables. Prepare it as described after Lemma 32.7, and let *m* be the number of clauses that are left. *n* does not change. If no clause is left, φ has exactly $`2^n`$ solutions, and the verifier decides alone. It also decides alone if *K* is not between 0 and $`2^n`$. In the other cases, *n* ≥ 1 and *m* ≥ 1. Let *N* be the larger one of $`2^n`$ and 6*nm*.
2. *The prime.* The prover sends a number *p*. The verifier checks that *N* < *p* < 2*N*. Then it tests with two rounds of the Miller-Rabin test whether *p* is prime. By Theorem 28.7, a composite number passes with probability at most 1/4. (Even numbers are easy: *p* > 6, so they are rejected at once.) If a check fails, it rejects. An honest prover finds a prime by Theorem 32.8, and a prime always passes the test.
3. *The sum.* Prover and verifier run sum-check for the polynomial *g* of Lemma 32.7, with *d* = *m* and the claim *K*, modulo *p*. The verifier can evaluate *g* itself.
4. *Time.* *p* has about *n* digits in binary, plus a few for 6*nm*. There are *n* rounds with *m* + 1 numbers each. So the verifier runs in polynomial time.
5. *Completeness.* If φ has exactly *K* solutions, then the sum of *g* is *K* modulo *p*. By Theorem 32.6, the honest prover is accepted with probability 1.
6. *Soundness.* Let the true number of solutions be *T* ≠ *K*. Both are between 0 and $`2^n`$, and $`2^n`$ < *p*. So they are also different modulo *p*.
7. If the prover sends a composite number, the verifier accepts with probability at most 1/4, by step 2.
8. If it sends a prime, the verifier accepts with probability at most *nm*/*p* < *nm*/(6*nm*) = 1/6, by Theorem 32.6.
9. The prover sends *p* before the verifier tosses any coins, so one of the two cases holds, and in both the probability is at most 1/3.

</div>

With *K* = 0, this is an interactive proof that a formula has no solution.

<div class="thm" id="thm-32-10" data-status="proved" data-uses="20.4 20.10 22.1 32.9">

**Theorem 32.10 (coNP is in IP).** Every language in coNP has an interactive proof.

</div>
<div class="proof">

*Idea.* Translate into formulas without a solution.

1. Let *L* be in coNP. Then its complement is in NP. 3-SAT is NP-complete (Theorem 20.10). So there is a fast translation *f* such that *w* is in the complement of *L* if and only if the formula *f*(*w*) is satisfiable.
2. So *w* is in *L* if and only if *f*(*w*) has exactly 0 solutions.
3. The verifier for *L* computes *f*(*w*). Then it runs the verifier of Theorem 32.9 with φ = *f*(*w*) and *K* = 0.
4. If *w* is in *L*, the honest prover is accepted with probability 1. If not, every prover is accepted with probability at most 1/3. So this is an interactive proof for *L*.

</div>

Compare this with what we know about written proofs. If every unsatisfiable formula had a certificate of polynomial length, then NP would be equal to coNP, and most researchers do not believe that. The power comes from three things together: the conversation, the coins, and the step from {0, 1} to a large field, that is, to the numbers modulo a large prime. If you take away one of them, the proof breaks.

How far does it go? Chapter 33 shows that IP contains exactly the problems that can be solved with a polynomial amount of *memory*.

### Check yourself

1. Why must *p* be larger than $`2^n`$? Give an example of what goes wrong with a small prime.
2. Can the verifier of Theorem 32.10 find a solution of a satisfiable formula in this way?

<details><summary>Answers</summary>

1. With *p* = 7, a formula with 7 solutions has the sum 0 modulo 7. The honest protocol would "prove" that it has none.
2. Not directly. The verifier learns only the number of solutions. But it can ask for the number of solutions with $`x_1`$ = 1, then fix $`x_1`$ accordingly, and so on. After *n* such conversations it has a solution. Of course, the prover could also just send one.

</details>

## 32.6 Measuring the best liar

Theorem 32.6 gives an upper bound for the success of a liar. Is a liar really that strong? In the lab you will build the best one. Its idea is in Figure 32.5: take the true polynomial and add a "bump" that is zero at as many points as possible, that is, at *d* of them. The size of the bump is chosen such that the sum fits. (For example, take the points 0, 2, 3, ..., *d*. The bump is 0 at 0 and not 0 at 1, so its two values never add up to 0.)

As long as the claim is false, this liar is lucky in the next round with probability exactly *d*/*p*. After that, it can be honest, and it wins. So it wins with probability $`1 - (1 - d/p)^n`$, where *d* < *p*. No liar does better: by step 6 of the proof, a false claim stays false in each round with probability at least 1 − *d*/*p*, whatever happened before. So it stays false through all *n* rounds with probability at least $`(1 - d/p)^n`$. This is the exact truth behind the bound *nd*/*p*, which is a little larger. An experiment with 4 variables and 5 clauses:

```text
    p      runs   measured   1-(1-5/p)^4   bound 20/p
   11    100000     0.9118        0.9115       1.8182
   31    100000     0.5029        0.5052       0.6452
  101    100000     0.1834        0.1838       0.1980
 1009   1000000     0.0199        0.0197       0.0198
10007   1000000     0.0020        0.0020       0.0020

```

<figure>
<img src="../figures/fig32-7.svg" width="680" alt="Measured success of the best cheating prover for the primes 11, 31, 101, 1009, 10007: 0.9118, 0.5029, 0.1834, 0.0199, 0.0020. A dashed line shows the bound 20 over p.">
<figcaption><b>Figure 32.7</b> The measured success of the best liar. Both scales are logarithmic. With a larger prime, the liar wins less often. For <i>p</i> = 11, the bound is larger than 1 and says nothing.</figcaption>
</figure>

The measured rates differ from the exact ones only in the last digits, as expected by chance. (For *p* = 1009, the measured rate is even a tiny bit larger than the bound. The theorem speaks about the probability, not about each experiment.) For *p* = 11 the protocol is worthless: the liar wins in 9 of 10 runs. Protocols like this one are safe only with a large field. With a prime near $`2^{101}`$, as in the example after Theorem 32.6, the chance is tiny.

## 32.7 Public coins, and two provers

This section reports three results without proof.

In the graph protocol, the verifier had to hide its coin. In sum-check, it sends each random number to the prover at once. A proof system in which the verifier's messages are nothing but its random bits is said to use **public coins**. Are private coins stronger?

<div class="thm" id="thm-32-11" data-status="cited" data-uses="32.2">

**Theorem 32.11 (Goldwasser and Sipser 1986).** Every language with an interactive proof has one with public coins. The number of rounds of the conversation grows only by a small constant [4].

</div>

So there is also a proof with public coins that two graphs are not isomorphic. It lets the prover show that a certain set of graphs is *large*.

What if there are two provers who cannot talk to each other during the protocol? The police use this idea when they question two suspects in separate rooms. The verifier can compare the answers. Michael Ben-Or, Goldwasser, Joe Kilian, and Avi Wigderson introduced such proofs in 1988 [13]. The class of languages with such proofs is called MIP. The class **NEXP** is like NP, but with certificates of exponential length, $`2^{p(n)}`$ for a polynomial *p*, and with the time to read them.

<div class="thm" id="thm-32-12" data-status="cited" data-uses="">

**Theorem 32.12 (Babai, Fortnow, and Lund 1991).** MIP = NEXP [5].

</div>

A verifier with polynomial time can check proofs of exponential length, if it can question two provers separately. This theorem led to the PCP theorem and to the theory of how *hard* approximation is, the subject of later chapters.

In 2020, a group of five researchers looked at two provers who share *entangled* quantum particles. The provers still cannot send messages to each other. The result was a surprise: the class of languages is then equal to RE, the recognizable languages, and it contains the halting problem [6]. With such provers, a verifier with polynomial time can be convinced that a program halts.

## From idea to use

**The idea.** In 1985, two papers introduced proofs as conversations. Shafi Goldwasser, Silvio Micali, and Charles Rackoff [1] wanted to measure how much *knowledge* a proof gives away. László Babai [2] was looking for a class for certain problems about groups, and he let the verifier use public coins. The protocol for different graphs is from Oded Goldreich, Micali, and Avi Wigderson [3].

**The breakthrough.** For some years it was open whether interaction helps with coNP. Many expected that it does not. At the end of 1989, Carsten Lund, Lance Fortnow, Howard Karloff, and Noam Nisan found the method of fixing one variable after the other with random numbers. They used it to check the *permanent* of a matrix, a sum with *n*! terms that is hard to calculate. The journal version appeared in 1992 [7]. László Babai and Fortnow [14] and Adi Shamir [8] showed how to turn formulas into polynomials, and how to count solutions in this way without the permanent. Shamir settled the question completely, less than two weeks after the first result had been sent around by e-mail.

**From theory to engineering.** Two steps were necessary.

- *The honest prover must be fast.* In 2008, Goldwasser, Yael Kalai, and Guy Rothblum used sum-check to let a weak computer check the work of a strong one, for computations that can be done well in parallel. There, the honest prover needs only polynomial time [10].
- *No conversation at run time.* In 1986, Amos Fiat and Adi Shamir proposed to replace the verifier's random numbers by a cryptographic hash of all earlier messages [11]. The prover can then calculate the "random" numbers itself and write the whole conversation into one file. This works only for public coins, and its security rests on assumptions about the hash function. It is not covered by the theorems of this chapter.

**Today.** Sum-check is a part of several proof systems for computations. One example with a public description: in July 2025, Google published a library for showing properties of an identity document, such as "over 18", without showing the document. Its specification builds on sum-check [12]. According to Google, its purpose is age checks with digital identity documents. In October 2026, the specification became a draft of a research group for standards on the internet. It is a proposal, not a standard.

**What is not used.** We know of no product that uses Theorem 32.9 itself to show that a large formula is unsatisfiable. The honest prover would need exponential time. SAT solvers write a proof file instead (Chapter 22). It can be long, but it can be checked without any probability.

## Summary

- In an interactive proof, a verifier with polynomial time and random bits questions a prover with unlimited power. True claims can be proved, and false claims are accepted with small probability, whatever the prover does.
- Without random bits, interaction adds nothing to NP.
- Two graphs are different if the prover can always tell which one was mixed. For isomorphic graphs, it can only guess.
- Sum-check verifies a sum with $`2^n`$ terms in *n* rounds. In each round, one variable is replaced by a random number. A false polynomial of degree at most *d* agrees with the true one at no more than *d* points, so a lie survives with probability at most *nd*/*p*.
- With arithmetization, the number of solutions of a formula is such a sum. So every language in coNP has an interactive proof.
- The verifier must choose each random number after the message it belongs to, and each message must have a small degree.

This chapter leaves out the proof that public coins are enough, and it only reports the results on several provers. The question which languages have interactive proofs *at all* is answered in Chapter 33.

## Lab 32: The verifier and the liar

**Goal.** Write a sum-check verifier that is fooled only as often as Theorem 32.6 allows, and a prover that reaches this limit. **Time:** about 2 hours. **Files:** [lab-32.zip](https://leorium.com/toc/downloads/lab-32.zip). Unpack it, and open a terminal in its folder.

```bash
sh run.sh
```

The file `field.c` is given. It has the functions `add`, `sub`, `mul`, and `inverse` modulo the prime `P`, and `coin` for a random number.

**Part 1. Predictions (10 minutes).** Fill in `predict.h`, on paper first.

**Part 2. The honest prover (30 minutes).** Write `g`, `sum`, and `honest` in `lab.c`. A message is the list of the values at 0, 1, ..., *m*.

**Part 3. The verifier (40 minutes).** Write `at`, which finds the value of a polynomial at a point from its values at 0, ..., *d*. Then write `verify`. Call `coin` exactly once in each round, after the message. Do not trust the message: the prover may also send numbers that are not smaller than `P`. The test uses honest and dishonest provers, and some of them lie only until a certain round.

**Part 4. The liar (40 minutes).** Write `cheat`. It gets a claim that may be false. It must pass the check $`s(0) + s(1) = C`$, and it should be lucky as often as possible. *Hint:* which polynomial of degree *m* is zero at *m* points of your choice? Its values at 0 and 1 must not add up to 0. For the points 2, 3, ..., *m* + 1, this is true if `P` is larger than *m* + 2, and the tests use only such primes.

You can watch a run with your own functions. The first number is the claim, and the second one, if you give it, chooses other random numbers:

```bash
build/play 5 3
```

**Questions to answer afterward.** (a) Find a second number for `build/play 5` such that the false claim is accepted. In which round was the liar lucky? (b) Why must the values of the bump at 0 and 1 not add up to 0? (c) The honest prover evaluates *g* about $`(m + 1) \times 2^n`$ times in all rounds together. Why not more?

<details><summary>Solution and answers (open after trying)</summary>

```c
num at(const num *s, int d, num r) {                   /* Lagrange's formula */
    num result = 0;
    for (int j = 0; j <= d; j++) {
        num up = 1, down = 1;
        for (int k = 0; k <= d; k++)
            if (k != j) { up = mul(up, sub(r, (num)k)); down = mul(down, sub((num)j, (num)k)); }
        result = add(result, mul(s[j], mul(up, inverse(down))));
    }
    return result;
}

int verify(const Cnf *f, num claim, Prover *prover) {
    num r[MAXN], s[MAXM + 1];
    for (int i = 0; i < f->n; i++) {
        prover(f, r, i, claim, s);                     /* first the message ... */
        for (int t = 0; t <= f->m; t++) if (s[t] >= P) return 0;      /* never trust a message */
        if (add(s[0], s[1]) != claim) return 0;
        r[i] = coin();                                 /* ... and only then the coin */
        claim = at(s, f->m, r[i]);
    }
    return claim == g(f, r);                           /* the only look at the formula itself */
}
```

```c
/* Send the true polynomial plus c (x - 2)(x - 3)...(x - (m + 1)). It agrees with the truth at m points. c makes the sum right. */
void cheat(const Cnf *f, const num *r, int i, num claim, num *s) {
    honest(f, r, i, claim, s);
    num lie = sub(claim, add(s[0], s[1])), bump[MAXM + 1];
    for (int t = 0; t <= f->m; t++) {
        bump[t] = 1;
        for (int a = 2; a <= f->m + 1; a++) bump[t] = mul(bump[t], sub((num)t, (num)a));
    }
    num c = mul(lie, inverse(add(bump[0], bump[1])));
    for (int t = 0; t <= f->m; t++) s[t] = add(s[t], mul(c, bump[t]));
}
```

The solution of Part 2 is in Section 32.4. The predictions are 0, 4, 4, 410 (10 rounds with 41 numbers), and 5. For the second one: 1 − (1 − 2) × 3 × (1 − 0) = 1 + 3 = 4.

(a) Try the numbers 0, 1, 2, ... in a loop. With the bump of our solution (zeros at 2, 3, 4, 5), the numbers up to 20 are 0, 5, 14, and 19. With other zeros, you get other numbers. The liar was lucky in the round in which its random number was one of the zeros. From the next round on, its messages are the honest ones. (b) Then the bump would add nothing to $`s(0) + s(1)`$, and the sum could not be repaired. For the zeros 2, ..., *m* + 1, the two values add up to *m*! × (*m* + 2), up to the sign. If the prime `P` is larger than *m* + 2, it divides none of these factors. (c) In round *i*, for each of the *m* + 1 points, the later *n* − *i* variables run through all values. That is $`(m+1) \times 2^{n-i}`$ evaluations. The sum over *i* = 1, ..., *n* is $`(m+1)(2^{n-1} + \cdots + 2 + 1)`$, which is less than $`(m+1) \times 2^n`$.

</details>

## Quiz 32

Allow 2 hours, on paper. Questions 6, 7, 9, 10, and 11 are well-known facts or variants of them. Versions of them are in many textbooks, for example in [15].

1. For each statement say whether it is about completeness or soundness. (a) No liar is accepted too often. (b) An honest prover with a true claim is accepted. (c) If this fails, the verifier rejects true claims.

2. In the protocol for two graphs, let $`G_0`$ and $`G_1`$ be isomorphic. The prover wins 20 rounds in a row. What is the probability of that?

3. Arithmetize ($`x_1`$ or not $`x_2`$) and ($`x_2`$ or $`x_3`$). What is the degree in each variable? What is the sum over all 8 assignments?

4. A sum-check has *n* = 50 variables, *d* = 150, and a prime near $`2^{61}`$. Give the bound for the success of a liar. How many numbers does the prover send?

5. Do the sum-check for $`g(x_1, x_2) = x_1 x_2 + 2 x_1 + 3`$ modulo 101 by hand. (a) What is the true sum? (b) Give the honest polynomials $`g_1(X)`$ and, for $`r_1 = 10`$, $`g_2(X)`$. (c) With $`r_2 = 20`$, carry out the last check.

6. A student simplifies the protocol. The verifier chooses each $`r_i`$ from {0, 1} only. (a) Is it still complete? (b) Describe a liar for a false claim whose success is at least 1/2, for *n* = 1 and *d* = 1.

7. Find the flaw. "Theorem: IP = NP. Proof. NP is in IP. For the other direction, let *L* be in IP with the verifier *V*. As a certificate for *w*, take the random bits of *V* and the messages of the prover in a run in which *V* accepts. This has polynomial length, and one can check in polynomial time that *V* accepts with these bits and messages. So *L* is in NP."

8. The verifier in Theorem 32.9 lets the *prover* choose the prime. A friend worries: "The liar will choose a prime for which it can cheat better." Explain why the proof covers this.

9. Prove: if *L* is in IP with perfect *soundness* (a false claim is never accepted, whatever the prover does), then *L* is in NP.

10. Prove that IP is closed under union: if $`L_1`$ and $`L_2`$ are in IP, then so is $`L_1 \cup L_2`$. *Hint:* let the prover say for which language it wants to give the proof. What do you need for soundness?

11. Three numbers per message. Let *M* be an *n* × *n* matrix modulo *p*, where *n* = $`2^k`$, and *u* a vector. Write the index of a row as *k* bits. Let $`\tilde{u}`$ be the polynomial in *k* variables with degree at most 1 in each that has the values of *u* at the points with coordinates 0 and 1, and in the same way $`\tilde{M}`$ for the matrix, with 2*k* variables. The prover claims that the sum of all $`M_{ij} u_j`$ over all *i* and *j* is *K*. Design a protocol with 2*k* rounds. Why are three numbers per message enough? What must the verifier calculate itself at the end?

12. A program stores the numbers modulo *p* < $`2^{31}`$ in variables with 64 bits, and it calculates (*a* + *b*) mod *p* and (*a* × *b*) mod *p*. It does not check that the numbers in a message are smaller than *p*. "This does not matter", says a friend, "because we calculate modulo *p* anyway." Why can this be dangerous?

<details><summary>Answers</summary>

1. (a) Soundness. (b) Completeness. (c) Completeness.

2. $`2^{-20}`$, which is about one in a million. Each round is won with probability exactly 1/2, whatever happened before.

3. (1 − (1 − $`x_1`$) $`x_2`$) × (1 − (1 − $`x_2`$)(1 − $`x_3`$)). The degree is 1 in $`x_1`$, 2 in $`x_2`$, and 1 in $`x_3`$. The solutions: if $`x_2`$ = 1, then $`x_1`$ = 1 is needed, and $`x_3`$ is free: 2 solutions. If $`x_2`$ = 0, then $`x_3`$ = 1 is needed, and $`x_1`$ is free: 2 solutions. The sum is 4.

4. *nd*/*p* = 7500/$`2^{61}`$, about 3 × $`10^{-15}`$. The prover sends 50 × 151 = 7550 numbers.

5. (a) *g*(0, 0) = 3, *g*(0, 1) = 3, *g*(1, 0) = 5, *g*(1, 1) = 6. The sum is 17. (b) $`g_1(X) = g(X, 0) + g(X, 1) = (2X + 3) + (3X + 3) = 5X + 6`$. Check: 6 + 11 = 17. $`g_1(10) = 56`$. $`g_2(X) = g(10, X) = 10X + 23`$. Check: 23 + 33 = 56. (c) $`g_2(20) = 223`$, which is 21 modulo 101. And *g*(10, 20) = 200 + 20 + 3 = 223, also 21. The verifier accepts.

6. (a) Yes. The proof of completeness works for any choice of the $`r_i`$. (b) Let *g*(0) = *a* and *g*(1) = *b*, and let the false claim be *K* ≠ *a* + *b*. The liar sends the polynomial of degree 1 with *s*(0) = *a* and *s*(1) = *K* − *a*. The check passes. With probability 1/2, *r* = 0, and *s*(0) = *g*(0). The verifier accepts.

7. The certificate shows only that *V* accepts for *one* choice of random bits. For *w* not in *L*, this can also happen: *V* may accept with probability up to 1/3. So false claims can have such certificates. The mistake is to take "there are random bits" for "for at least 2/3 of the random bits".

8. The liar chooses *p* before any random number is chosen. Theorem 32.6 holds for *every* prime and every prover, and the bound *nm*/*p* < 1/6 uses only that *p* > 6*nm*, which the verifier checks. If the number is not a prime, step 7 applies. So whatever the liar chooses, the probability is at most 1/3.

9. Use the certificate of question 7: random bits and the messages of the prover. If *w* is in *L*, some prover makes *V* accept with probability at least 2/3, so there is at least one accepting run, and a certificate exists. It has polynomial length. If *w* is not in *L*, then no accepting run exists: if there were random bits and messages with which *V* accepts, then the prover that sends these messages would be accepted with a probability larger than 0, at least when *V* happens to have these random bits. That contradicts perfect soundness. So the certificates show exactly that *w* is in *L*.

10. The new verifier waits for a bit from the prover that says 1 or 2. If the message is something else, it rejects. Then it runs the verifier $`V_1`$ for $`L_1`$, or $`V_2`$ for $`L_2`$, on *w*. If *w* is in the union, it is in one of the languages. The prover names this one and is accepted with probability at least 2/3. If *w* is not in the union, it is in neither language. Whatever the prover says, the chosen verifier is asked about a false claim, and it accepts with probability at most 1/3. So we need the soundness of *both* verifiers.

11. The claim is $`\sum_{i} \sum_{j} \tilde{M}(i, j)\, \tilde{u}(j) = K`$, where *i* and *j* run through all words of *k* bits. This is a sum over 2*k* variables with values 0 and 1. The polynomial $`\tilde{M}(x, y)\, \tilde{u}(y)`$ has degree 1 in each variable of *x*, and degree at most 2 in each variable of *y*, because two factors of degree 1 are multiplied. So it has degree at most 2 in each variable, and three values determine a message. Run sum-check with 2*k* rounds and *d* = 2. A liar succeeds with probability at most 4*k*/*p*. At the end, the verifier must evaluate $`\tilde{M}`$ and $`\tilde{u}`$ at one random point. It can do this by reading the matrix once, in about $`n^2`$ steps up to a factor of *k*. 

12. The computer calculates modulo $`2^{64}`$ if a sum is too large. If *a* and *b* are near $`2^{64}`$, then "(*a* + *b*) modulo $`2^{64}`$, and then modulo *p*" is not *a* + *b* modulo *p*. The check of the sum and the calculation of $`s_i(r_i)`$ can then see *different* polynomials, and Lemma 32.5 says nothing about this. (In the first version of our own lab, a prover could win every run in this way.) The verifier must reject each number that is not from 0 to *p* − 1.

If you missed question 1, 2, 7, or 9, reread Sections 32.1 and 32.2. For 3, reread 32.4; for 4, 5, 6, 11, and 12, 32.3; for 8, 32.5; and for 10, Definition 32.2.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| interactive proof | 互動式證明 | polynomial, degree | 多項式、次數 |
| prover, verifier | 證明者、驗證者 | finite field | 有限體 |
| completeness | 完備性 | arithmetization | 算術化 |
| soundness | 可靠性 | sum-check protocol | 求和驗證協定 |
| graph isomorphism | 圖同構 | public coins, private coins | 公開擲幣、私有擲幣 |
| permutation | 排列 | union bound | 聯集上界 |

## References

1. Shafi Goldwasser, Silvio Micali, and Charles Rackoff, "The Knowledge Complexity of Interactive Proof Systems", *SIAM Journal on Computing* 18(1), 1989, pp. 186–208. [doi:10.1137/0218012](https://doi.org/10.1137/0218012). First presented in 1985.
2. László Babai, "Trading Group Theory for Randomness", *STOC 1985*, pp. 421–429. [doi:10.1145/22145.22192](https://doi.org/10.1145/22145.22192).
3. Oded Goldreich, Silvio Micali, and Avi Wigderson, "Proofs That Yield Nothing but Their Validity", *Journal of the ACM* 38(3), 1991, pp. 690–728. [doi:10.1145/116825.116852](https://doi.org/10.1145/116825.116852).
4. Shafi Goldwasser and Michael Sipser, "Private Coins versus Public Coins in Interactive Proof Systems", *STOC 1986*, pp. 59–68. [doi:10.1145/12130.12137](https://doi.org/10.1145/12130.12137).
5. László Babai, Lance Fortnow, and Carsten Lund, "Non-deterministic Exponential Time Has Two-Prover Interactive Protocols", *Computational Complexity* 1, 1991, pp. 3–40. [doi:10.1007/BF01200056](https://doi.org/10.1007/BF01200056).
6. Zhengfeng Ji, Anand Natarajan, Thomas Vidick, John Wright, and Henry Yuen, "MIP* = RE", *Communications of the ACM* 64(11), 2021, pp. 131–138. [doi:10.1145/3485628](https://doi.org/10.1145/3485628). A readable report by the authors.
7. Carsten Lund, Lance Fortnow, Howard Karloff, and Noam Nisan, "Algebraic Methods for Interactive Proof Systems", *Journal of the ACM* 39(4), 1992, pp. 859–868. [doi:10.1145/146585.146605](https://doi.org/10.1145/146585.146605).
8. Adi Shamir, "IP = PSPACE", *Journal of the ACM* 39(4), 1992, pp. 869–877. [doi:10.1145/146585.146609](https://doi.org/10.1145/146585.146609).
9. Martin Aigner and Günter M. Ziegler, *Proofs from THE BOOK*, chapter "Bertrand's postulate". A short proof, by Paul Erdős.
10. Shafi Goldwasser, Yael Tauman Kalai, and Guy N. Rothblum, "Delegating Computation: Interactive Proofs for Muggles", *Journal of the ACM* 62(4), 2015. [doi:10.1145/2699436](https://doi.org/10.1145/2699436). First presented in 2008.
11. Amos Fiat and Adi Shamir, "How to Prove Yourself", *CRYPTO 1986*, pp. 186–194. [doi:10.1007/3-540-47721-7_12](https://doi.org/10.1007/3-540-47721-7_12).
12. Google, ["Longfellow ZK"](https://github.com/google/longfellow-zk), the company's own description, and Matteo Frigo and abhi shelat, ["Longfellow ZK"](https://datatracker.ietf.org/doc/draft-irtf-cfrg-longfellow/), Internet-Draft of 19 October 2026, whose abstract names sum-check. Read in December 2026.
13. Michael Ben-Or, Shafi Goldwasser, Joe Kilian, and Avi Wigderson, "Multi-Prover Interactive Proofs: How to Remove Intractability Assumptions", *STOC* 1988, pp. 113–131. [doi:10.1145/62212.62223](https://doi.org/10.1145/62212.62223).
14. László Babai and Lance Fortnow, "Arithmetization: A New Method in Structural Complexity Theory", *Computational Complexity* 1, 1991, pp. 41–66. [doi:10.1007/BF01200057](https://doi.org/10.1007/BF01200057).
15. Sanjeev Arora and Boaz Barak, *Computational Complexity: A Modern Approach*, Cambridge University Press, 2009, Chapter 8.
