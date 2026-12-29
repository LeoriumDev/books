# Chapter 42. Quantum search and period finding

In 1994, Peter Shor found a fast quantum program for factoring. In 1996, Lov Grover found a quantum program that searches through $`2^n`$ boxes with about $`2^{n/2}`$ questions. These two results are the reason why the world changes its encryption today, although no machine can run them at full size.

They are very different. Grover's method works for every search problem, and it gains only a square root. Shor's method works for one special structure, a *period*, and it gains everything. This chapter proves both. It also proves that no quantum program searches much faster than Grover's: only a constant factor can be gained. So "quantum" is no magic word: we will know exactly what it can do in a closed box, and where the structure comes in.

By the end of the chapter you should be able to:

- explain a round of Grover's search as a turn of an arrow, and calculate the number of rounds;
- prove that no quantum program searches a closed box much faster;
- build the Fourier transform with a few gates, and say what it does to a period;
- factor 21 step by step, as a quantum computer does it;
- judge claims about broken codes and new records.

You need Chapters 27, 28, and 41. The text also mentions results of Chapters 19, 20, 24, and 38.

## 42.1 Search as a turn

You have *N* = $`2^n`$ boxes, numbered by words with *n* bits. *M* of them are *good*. A function *f* says which: *f*(*x*) = 1 for a good word, and otherwise 0. For SAT, a box is an assignment, and *f* tests it. An ordinary program without any other knowledge needs about *N*/*M* tests.

As in Chapter 41, a **question** is one use of |*x*, *y*⟩ → |*x*, *y* + *f*(*x*)⟩. With the state (|0⟩ − |1⟩)/√2 in the last qubit, it puts the answer into the sign: |*x*⟩ becomes $`(-1)^{f(x)}`$|*x*⟩ (step 2 of the proof of Theorem 41.10). In the rounds of the search, we use only this form. So a question *turns the bars of the good words around*. To *test* a word *x*, we ask in the usual way, with |*x*, 0⟩, and read the last qubit: it is *f*(*x*).

A sign alone is invisible. Grover's idea is a second step that makes the difference visible: the **mirror**. Calculate the average *m* of all amplitudes, and replace each amplitude *a* by 2*m* − *a*. What was above the average is then as far below it, and the other way around.

<figure>
<img src="../figures/fig42-1.svg" width="680" alt="Grover's search with eight words. The good word is 101. The question makes its bar negative. The mirror at the average makes it long. After two rounds, its amplitude is 0.97.">
<figcaption><b>Figure 42.1</b> Two rounds with <i>N</i> = 8 and the good word 101. Each round is a question and a mirror. The good bar is far below the average, so the mirror makes it long. After two rounds, a measurement finds it with probability 0.97² ≈ 0.95. An ordinary program finds it with two questions only in 2 or 3 of 8 cases.</figcaption>
</figure>

Is the mirror a gate? We build it. Use *H* on each qubit. Change the sign of all words except 0...0. Use *H* on each qubit again. Why is this the mirror? Let |*s*⟩ be the state with all amplitudes 1/√*N*. The gates *H* exchange |0...0⟩ and |*s*⟩. So together, the three steps keep |*s*⟩, and they change the sign of every list whose product with |*s*⟩ is 0, that is, whose average is 0. Each list is a constant part, with the average *m* everywhere, plus a rest with average 0. The constant part stays and the rest changes its sign: *m* + (*a* − *m*) becomes *m* − (*a* − *m*) = 2*m* − *a*. The sign for 0...0 is a small "or" of *n* bits, made with Theorem 41.6 (and one more common sign, which nobody can see).

How many rounds are best? The picture becomes simple if we look at only two numbers.

<div class="thm" id="thm-42-1" data-status="proved" data-uses="41.1 41.2 41.3 41.6 41.10">

**Theorem 42.1 (Grover).** Let 1 ≤ *M* ≤ *N*, and let *θ* be the angle between 0° and 90° with sin *θ* = √(*M*/*N*). Start with |*s*⟩, and use *k* rounds.

(a) A measurement then gives a good word with probability sin²((2*k* + 1)*θ*).

(b) For *k* = ⌊(*π*/4)/*θ*⌋, with *θ* measured in the usual units where 90° is *π*/2, this probability is at least 1 − *M*/*N*, and *k* ≤ (*π*/4)√(*N*/*M*).

</div>
<div class="proof">

1. Let |*G*⟩ be the state with the amplitude 1/√*M* for all good words, and |*B*⟩ the one with 1/√(*N* − *M*) for all bad words. (If *M* = *N*, then *θ* = 90° and *k* = 0, and nothing is to be shown for (b). For (a), the state is always |*s*⟩ or −|*s*⟩.) Both have the length 1, and ⟨*G*, *B*⟩ = 0.
2. |*s*⟩ = sin *θ* |*G*⟩ + cos *θ* |*B*⟩. So |*s*⟩ is an arrow in the plane of |*B*⟩ and |*G*⟩, with the angle *θ* above the axis of |*B*⟩.
3. The question changes the sign of the part with |*G*⟩. In the plane, this is a reflection at the axis |*B*⟩: the angle *φ* becomes −*φ*.
4. The mirror keeps |*s*⟩ and changes the sign of everything at a right angle to it. In the plane, this is a reflection at the line of |*s*⟩: the angle *φ* becomes 2*θ* − *φ*.
5. So a round changes *φ* to 2*θ* + *φ*. After *k* rounds, the angle is (2*k* + 1)*θ*. The amplitude of |*G*⟩ is sin((2*k* + 1)*θ*), and its square is the probability of the good words together. This is (a).
6. *(b)* By the choice of *k*, 2*kθ* ≤ *π*/2 < 2*kθ* + 2*θ*. So the angle (2*k* + 1)*θ* differs from *π*/2 by at most *θ*. The probability of a bad word is the square of the cosine of this angle, so it is at most sin² *θ* = *M*/*N*.
7. An angle is at least as large as its sine: *θ* ≥ √(*M*/*N*). So *k* ≤ (*π*/4)/*θ* ≤ (*π*/4)√(*N*/*M*).

</div>

<figure>
<img src="../figures/fig42-2.svg" width="680" alt="The state is an arrow in a plane. It starts at the angle theta above the axis of the bad words. Each round turns it by two theta.">
<figcaption><b>Figure 42.2</b> For 16 words and one good word, sin <i>θ</i> = 1/4 and <i>θ</i> ≈ 14.5°. Three rounds give the first and cheapest peak. The fourth round turns the arrow too far. (It comes back later: nine rounds give 99.2%, for three times the questions.)</figcaption>
</figure>

<figure>
<img src="../figures/fig42-3.svg" width="680" alt="Chance of success after k rounds, for 1,024 words. With one good word, it is largest after 25 rounds and nearly zero after 50. With four good words, everything is twice as fast.">
<figcaption><b>Figure 42.3</b> The search for one word among 1,024. Unlike an ordinary search, it gets worse if you continue. One must know when to stop, and this depends on the number of good words.</figcaption>
</figure>

**If the number of good words is unknown,** choose the number of rounds at random. This idea is from Michel Boyer, Gilles Brassard, Peter Høyer, and Alain Tapp [3].

<div class="thm" id="thm-42-2" data-status="proved" data-uses="27.1 42.1">

**Theorem 42.2 (unknown number).** Let *K* be the smallest power of 2 with *K* ≥ √*N*. One **try** does the following. Choose a uniform word, and test it. If it is not good, choose *k* uniformly from 0, ..., *K* − 1, start again with |*s*⟩, do *k* rounds, measure, and test the result. If *M* ≥ 1, a try finds a good word with a probability of at least 1/4. It needs at most *K* + 1 questions.

So 20 tries need at most 40√*N* + 20 questions, and if there is a good word, they find one with a probability of more than 99%.

</div>
<div class="proof">

1. The questions: one test, at most *K* − 1 rounds, and one test.
2. If *M* ≥ *N*/4, the first test is successful with probability 1/4 or more. So let 1 ≤ *M* < *N*/4. Then sin *θ* < 1/2, and *θ* < 30°.
3. The probability for a random *k* is the average of sin²((2*k* + 1)*θ*) = 1/2 − cos((2*k* + 1) × 2*θ*)/2. There is a formula for sums of such cosines:

    $$\sum_{k=0}^{K-1} \cos((2k+1)\alpha) = \frac{\sin(2K\alpha)}{2\sin\alpha} .$$

    To see it, multiply the left side by 2 sin *α*, and use 2 sin *α* cos *β* = sin(*β* + *α*) − sin(*β* − *α*). All terms except two cancel.

4. With *α* = 2*θ*, the average is 1/2 − sin(4*Kθ*)/(4*K* sin 2*θ*). This is at least 1/2 − 1/(4*K* sin 2*θ*).
5. sin 2*θ* = 2 sin *θ* cos *θ* ≥ 2 × (1/√*N*) × (√3/2) = √3/√*N*. So *K* sin 2*θ* ≥ √3 > 1, and the average is more than 1/2 − 1/4 = 1/4.
6. *K* < 2√*N*, so 20 tries need less than 20 × (2√*N* + 1) questions. All of them fail with a probability of at most (3/4)²⁰ < 0.4%.

</div>

If all tries fail, one says "there is no good word". This is the only possible error, because every result is tested.

**What this means for SAT.** With *n* variables and a formula of polynomial length, a question costs polynomial time. So a quantum computer solves SAT in about $`2^{n/2}`$ steps, instead of $`2^n`$ for the simplest ordinary program. This is a real gain and still exponential. It means that one can do twice as many variables, and no more.

### Check yourself

1. Four boxes, one is good. How many questions are needed, and with which probability is the result right?
2. A good word was found with 25 rounds among 1,024. How many rounds are needed among 1,048,576, for one good word?
3. *Find the mistake.* "After 25 rounds, the result is wrong in 0.05% of the cases. To be sure, I do 50 rounds."

<details><summary>Answers</summary>

1. sin *θ* = 1/2, so *θ* = 30°. After one round, the angle is 90°. One question gives the good box for certain. (An ordinary program needs three questions to be certain.)
2. *N* is 1,024 times larger, so √*N* is 32 times larger. ⌊(*π*/4) × 1,024⌋ = 804 rounds.
3. After 50 rounds, the arrow has turned past the good word and points at the bad ones (0.02%). To be surer, *test* the result, and if it is wrong, start again.

</details>

## 42.2 No quantum program is much faster

Is the square root a weakness of this method? Perhaps a cleverer program finds the box with *n* questions, as in the case of the hidden word. The answer is no, and it was known *before* Grover's method. Charles Bennett, Ethan Bernstein, Gilles Brassard, and Umesh Vazirani proved it in 1994 [4].

The idea is a budget. In each question, the program spreads its attention over the boxes. The total attention is 1 for each question. With few questions, some box gets very little. If we hide the good word there, the program hardly notices.

<figure>
<img src="../figures/fig42-4.svg" width="680" alt="Four questions, twelve words. Each question spreads the weight 1 over the words. The sum of all weights is 4. So some word gets at most 4/12.">
<figcaption><b>Figure 42.4</b> The weights of a program with <i>T</i> = 4 questions and <i>N</i> = 12 words, in a run in which no word is good. The area of a dot shows the probability that a measurement right before the question would show this word. The weights are invented. But whatever they are, some column has a sum of at most <i>T</i>/<i>N</i> = 4/12.</figcaption>
</figure>

We need one fact about lengths. For two lists of complex numbers, |*a* + *b*| ≤ |*a*| + |*b*|: a side of a triangle is not longer than the other two together.

<div class="thm" id="thm-42-3" data-status="proved" data-uses="41.1 41.2">

**Theorem 42.3 (search needs √*N* questions).** Let a quantum program ask *T* questions about a function *f* on *N* words, and then say yes or no. Suppose:

- if no word is good, it says yes with a probability of at most 1/3;
- if exactly one word is good, no matter which one, it says yes with a probability of at least 2/3.

Then *T* ≥ √*N*/12.

</div>
<div class="proof">

*Idea.* Compare the run without a good word and the run with the single good word *x*. Each question makes the two states a little more different, depending on the weight of *x*.

1. The program is: gates $`U_0`$, a question, gates $`U_1`$, a question, ..., gates $`U_T`$, and then a measurement. The gates $`U_t`$ do not depend on *f*. (Measurements in between can be moved to the end, by question 5 of Quiz 41. If later gates depend on a result, they become gates controlled by the qubit that keeps it. The number of questions stays the same.) And *T* ≥ 1: without a question, the answer cannot depend on *f*.
2. Let $`\psi_t`$ be the state right before question *t*, *if no word is good*. Let $`q_t(x)`$ be the sum of the |amplitude|² of all words of $`\psi_t`$ in which the question is *x*. This is the weight of *x*. For each *t*, the sum of all $`q_t(x)`$ is 1.
3. *One changed answer.* Let the good word be *x*. Compare the two versions of question *t* on the same state $`\psi_t`$: one for "no word is good", which changes nothing, and one for "*x* is good". They treat all words the same way, except those in which the question is *x*. This part of $`\psi_t`$ has the length $`\sqrt{q_t(x)}`$, and after the question, it still has this length. So the two results differ by a list of length at most $`2\sqrt{q_t(x)}`$.
4. *All answers changed.* Let $`\varphi_t`$ be the final state if questions 1 to *t* are answered as if no word were good, and the later ones as if *x* were good. $`\varphi_{t-1}`$ and $`\varphi_t`$ come from the same state $`\psi_t`$. Question *t* is answered in the two different ways, and after it, the same gates follow. Gates keep lengths, so also the length of the difference. So |$`\varphi_{t-1} - \varphi_t`$| ≤ $`2\sqrt{q_t(x)}`$.
5. $`\varphi_T`$ is the final state $`\varphi`$ without a good word, and $`\varphi_0`$ is the final state $`\varphi^x`$ with the good word *x*. By the triangle fact, |$`\varphi^x - \varphi`$| ≤ $`2\sum_t \sqrt{q_t(x)}`$.
6. For *T* real numbers, the square of the average is at most the average of the squares. (Let *a* be the average of the *T* numbers. The average of (number − *a*)² is not negative, and it is the average of the squares minus *a*².) So $`\left(\sum_t \sqrt{q_t(x)}\right)^2 \le T\sum_t q_t(x)`$.
7. The sum of $`q_t(x)`$ over all *t* and all *x* is *T*. So there is a word *x* with $`\sum_t q_t(x) \le T/N`$. For this *x*, |$`\varphi^x - \varphi`$| ≤ $`2\sqrt{T \times T/N}`$ = 2*T*/√*N*.
8. *From states to probabilities.* Let *P* and $`P^x`$ be the probabilities of yes. *P* is the square of the length of the part of *φ* with the answer yes. Call these lengths *l* and $`l^x`$. Both are at most 1, and |$`l^x - l`$| ≤ |$`\varphi^x - \varphi`$|. So |$`P^x - P`$| = |$`l^x - l`$| × ($`l^x + l`$) ≤ 2 × |$`\varphi^x - \varphi`$| ≤ 4*T*/√*N*.
9. The program must have $`P^x - P`$ ≥ 1/3. So 4*T*/√*N* ≥ 1/3, and *T* ≥ √*N*/12.

</div>

The constant 1/12 is not the best one. In 1999, Christof Zalka showed that Grover's method is *exactly* optimal for up to about (*π*/4)√*N* questions: no program with the same number of questions has a larger chance of success [5]. The limit matters. With *N* = 4 and two questions, two rounds succeed with probability 1/4, but one round and one wasted question succeed for certain.

**What does this say about NP?** Not that NP ⊄ BQP. The theorem is about a closed box. A formula is not a closed box, because one can read it. But it says that a fast quantum program for SAT must *use* the formula. "Try all assignments in superposition" is not enough. This is the precise form of the warning in Chapter 41.

### Check yourself

1. Where does the proof use that the program does not know *x*?
2. An ordinary program with coins is a special case. What does the same budget argument give for it?
3. In step 3, the weight $`q_t(x)`$ is a probability, but the difference is its *square root*. For $`q_t(x)`$ = 0.0001, how large can the difference be? Why is this the reason for Grover's gain?
4. *Find the mistake.* "In step 3, the two results differ by at most $`2q_t(x)`$. Then step 7 gives |$`\varphi^x - \varphi`$| ≤ 2*T*/*N*, so *T* ≥ *N*/12. A quantum program needs as many questions as an ordinary one."

<details><summary>Answers</summary>

1. In step 7. The word *x* is chosen *after* the program, as the one that gets the least weight. A program for one fixed *x* could look there at once.
2. Each question looks at one word. There is a word *x* that is looked at with a probability of at most *T*/*N*. If it is not looked at, the run is the same as without a good word. So *T*/*N* ≥ 1/3, and *T* ≥ *N*/3.
3. 2 × 0.01 = 0.02, which is 200 times as large. Amplitudes are square roots of probabilities. *T* differences of size 1/√*N* add up to a constant after √*N* steps. Probabilities of size 1/*N* need *N* steps.
4. The part of $`\psi_t`$ in which the question is *x* has the length $`\sqrt{q_t(x)}`$, not $`q_t(x)`$. Lengths are square roots of probabilities. For $`q_t(x)`$ = 1/*N*, the true bound $`2/\sqrt N`$ is √*N* times larger. And the conclusion is false: Grover's method needs only about √*N* questions.

</details>

## 42.3 The Fourier transform

Now to the second method. In Simon's problem, the gates *H* turned the unknown difference *s* into equations. They used the signs $`(-1)^{x \cdot y}`$, which fit sums of bits modulo 2. For ordinary addition, we need finer turns.

Let *Q* = $`2^m`$. We read a word with *m* bits as a number from 0 to *Q* − 1. Let *ζ* (zeta) be the turn by 360°/*Q*. So $`\zeta^Q = 1`$. In Chapter 41, we had *ω*, with *Q* = 8.

<div class="thm" id="thm-42-4" data-status="definition" data-uses="41.1">

**Definition 42.4 (Fourier transform).** The **Fourier transform** for *Q* = $`2^m`$ is the linear map *F* with

```math
F|x\rangle = \frac{1}{\sqrt Q}\sum_{y=0}^{Q-1} \zeta^{xy}\,|y\rangle .
```

</div>

For *Q* = 2, *ζ* = −1, and *F* is the gate *H*. In general, the bar at *y* collects all amplitudes $`a_x`$, each turned by *y* steps for each unit of *x*. If the state has a *rhythm* that fits *y*, all turned arrows point in the same direction, and the bar is long.

<figure>
<img src="../figures/fig42-5.svg" width="680" alt="Two states with 64 words and their Fourier transforms. Period 8 divides 64: exactly eight peaks. Period 6 does not: six peaks with small neighbors.">
<figcaption><b>Figure 42.5</b> The bars are probabilities. A state that contains every <i>r</i>-th word becomes a state with peaks near the multiples of <i>Q</i>/<i>r</i>. On the left, <i>r</i> divides <i>Q</i>, and everything else cancels completely. On the right, it does not, and the peaks have small feet.</figcaption>
</figure>

The place of the first word (3 in the figure) has disappeared: it is only in the angles, and the measurement does not see them. (This is exact if *r* divides *Q*. Otherwise the start changes the number of words by one, and the bars change a little.) This is what we need. In Simon's problem, the random $`x_0`$ also moved into the sign.

An ordinary computer calculates the Fourier transform of a list with *Q* numbers in about *Q* log *Q* steps, with the famous *fast Fourier transform*. A quantum computer needs only about (log *Q*)²/2 gates.

<div class="thm" id="thm-42-5" data-status="proved" data-uses="41.2 41.8 42.4">

**Theorem 42.5 (a small circuit).** *F* is made by *m* gates *H* and *m*(*m* − 1)/2 controlled turns, and by exchanging the qubits so that their order is reversed. So *F* is a gate.

Here, a **controlled turn** by the angle *α* works on two qubits: it turns the amplitude by *α* if both are 1, and otherwise it does nothing.

</div>
<div class="proof">

1. Write *x* = $`\sum_j x_j 2^j`$ and *y* = $`\sum_k y_k 2^k`$ with bits $`x_j`$ and $`y_k`$, where *j* and *k* go from 0 to *m* − 1. Then

    $$\zeta^{xy} = \prod_{j,k} \zeta^{\thinspace x_j y_k 2^{j+k}} .$$

2. If *j* + *k* ≥ *m*, the exponent is a multiple of *Q*, and the factor is 1. If *j* + *k* = *m* − 1, the factor is a half turn for $`x_j`$ = $`y_k`$ = 1. So it is $`(-1)^{x_jy_k}`$. If *j* + *k* = *m* − 1 − *d* with *d* ≥ 1, it is a turn by 180°/$`2^d`$ if $`x_j`$ = $`y_k`$ = 1.
3. *The circuit.* Go through *j* = *m* − 1, *m* − 2, ..., 0. First use *H* on qubit *j*. Then, for each *i* < *j*, use a controlled turn by 180°/$`2^{j-i}`$ on the qubits *i* and *j*.
4. Follow a way from |*x*⟩, as in Theorem 41.8. The *H* on qubit *j* replaces $`x_j`$ by a new bit. Call it $`y_k`$ with *k* = *m* − 1 − *j*. The factor is $`(-1)^{x_jy_k}/\sqrt2`$. This is the factor for *j* + *k* = *m* − 1 in step 2.
5. At this moment, a qubit *i* < *j* still contains $`x_i`$. So the controlled turn gives a turn by 180°/$`2^{j-i}`$ if $`x_i`$ = $`y_k`$ = 1. Because *i* + *k* = *m* − 1 − (*j* − *i*), this is the factor for the pair (*i*, *k*) in step 2, with *d* = *j* − *i*.
6. So each pair (*j*, *k*) with *j* + *k* < *m* gives its factor exactly once. For each *x* and *y*, there is exactly one way, and its amplitude is $`\zeta^{xy}/\sqrt Q`$. At the end, qubit *j* contains $`y_{m-1-j}`$. Exchange the qubits to get the right order.
7. *H* and the controlled turns are gates, so all of them together keep the length.

</div>

<figure>
<img src="../figures/fig42-6.svg" width="680" alt="The circuit of the Fourier transform for three qubits: three gates H and three controlled turns.">
<figcaption><b>Figure 42.6</b> The circuit for <i>m</i> = 3. The numbers in brackets are the values of the bits. The bit with the largest value becomes the one with the smallest.</figcaption>
</figure>

The turns become tiny for a large *m*. By Theorem 41.5, our five gates come as near as we like, with few gates. In practice, one simply leaves out the smallest turns.

**Do not misunderstand the speed.** The circuit does not give you the list of *Q* numbers. It changes the amplitudes, and a measurement shows one *y*. For sound or pictures, where one wants the list, it is no replacement for the fast Fourier transform.

### Check yourself

1. Write the four numbers of *F*|1⟩ and of *F*|2⟩ for *Q* = 4.
2. How many gates does the circuit have for *Q* = $`2^{4096}`$, without the exchanges?
3. A state contains the words 5, 21, 37, and 53 with equal amplitudes, and *Q* = 64. Where are the peaks of its Fourier transform?

<details><summary>Answers</summary>

1. *ζ* = i. *F*|1⟩: ½ × (1, i, −1, −i). *F*|2⟩: ½ × (1, −1, 1, −1).
2. 4,096 + 4,096 × 4,095/2 = 8,390,656. The list itself would have more entries than there are atoms in the universe.
3. The period is 16, and it divides 64. So the peaks are at the multiples of 64/16 = 4: 0, 4, 8, ..., 60. These are 16 peaks, each with probability 1/16.

</details>

## 42.4 From a period to a factor

What does a period have to do with factoring? This part is ordinary mathematics, without any quantum physics. Gary Miller showed in 1976 that a fast method for the order would give a fast method for factoring [15].

Let *N* be the number that we want to factor, and let *b* be a number without a common factor with *N*. Look at the powers of *b* modulo *N*. For *N* = 21 and *b* = 2:

| *x* | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|---|
| $`2^x`$ modulo 21 | 1 | 2 | 4 | 8 | 16 | 11 | **1** | 2 | 4 |

They repeat after 6 steps. The **order** of *b* modulo *N* is the smallest *r* ≥ 1 with $`b^r \equiv 1`$. It exists by Theorem 27.13(a). Then $`b^x \equiv b^{x'}`$ if and only if *r* divides *x* − *x*′. So *r* is the period of the powers.

Now $`2^6 \equiv 1`$ means that 21 divides $`2^6 - 1`$ = ($`2^3`$ − 1)($`2^3`$ + 1) = 7 × 9. But 21 divides neither 7 nor 9. So the factors of 21 are spread over both: gcd(7, 21) = 7 and gcd(9, 21) = 3. We have factored 21.

This can fail in two ways: *r* may be odd, or *N* may divide $`b^{r/2} + 1`$. How often does this happen?

<div class="thm" id="thm-42-6" data-status="proved" data-uses="27.12 27.13 27.14 28.7">

**Theorem 42.6 (half of all numbers are good).** Let *N* be odd, with at least two different prime factors. For at least half of all *b* in $`\mathbb{Z}_N^\ast`$, the order *r* is even, and $`b^{r/2} \not\equiv -1`$ (mod *N*). For such a *b*, gcd($`b^{r/2} - 1`$, *N*) is a factor of *N* that is not 1 and not *N*.

</div>
<div class="proof">

*Idea.* As for the prime test (Theorem 28.7): all bad numbers lie in a closed set that is not everything.

1. *Good numbers give factors.* Let *s* = $`b^{r/2}`$. Then *s*² ≡ 1, so *N* divides (*s* − 1)(*s* + 1). It does not divide *s* − 1, because *r* is the *smallest* exponent with the result 1. It does not divide *s* + 1. So gcd(*s* − 1, *N*) is not *N*. It is not 1 either, because otherwise *N* would divide *s* + 1.
2. Let *G* = $`\mathbb{Z}_N^\ast`$, and let *g* be the number of its elements. *g* is even: the elements form pairs *a*, −*a*. Write *g* = $`2^kd`$ with *d* odd and *k* ≥ 1. For each *b*, $`b^g \equiv 1`$ (Theorem 27.13(a)), and so *r* divides *g*.
3. There is an *a* in *G* with $`a^{2^id} \equiv -1`$ for some *i* ≥ 0: take *a* = −1 and *i* = 0. Let *i* be the largest number for which such an *a* exists. (It is less than *k*, because $`a^{2^kd} \equiv 1`$.) Let *e* = $`2^id`$, and let *H* be the set of all *b* in *G* with $`b^e \equiv 1`$ or $`b^e \equiv -1`$. This set is closed: the product of two elements is in *H*, too.
4. *All bad numbers are in H.* Write *r* = $`2^vu`$ with *u* odd. By step 2, *u* divides *d*. If *r* is odd, then *v* = 0, $`b^d \equiv 1`$, and so $`b^e \equiv 1`$. If *r* is even and $`b^{r/2} \equiv -1`$, then $`b^{2^{v-1}d} \equiv (-1)^{d/u} = -1`$, because *d*/*u* is odd. By the choice of *i*, *v* − 1 ≤ *i*. So $`b^e`$ is −1 or a square of it, that is, −1 or 1.
5. *H is not everything.* Write *N* = *m* × *n* with gcd(*m*, *n*) = 1 and both at least 3. This is possible, because *N* is odd and has two different prime factors. Take *a* from step 3. By Theorem 27.12, there is a *c* in *G* with *c* ≡ *a* (mod *m*) and *c* ≡ 1 (mod *n*). Then $`c^e`$ is −1 modulo *m* and 1 modulo *n*. Because *m* and *n* are at least 3, $`c^e`$ is neither 1 nor −1 modulo *N*. So *c* is not in *H*.
6. By Theorem 27.14, *H* contains at most half of *G*.

</div>

So a program can choose random numbers *b*. If gcd(*b*, *N*) > 1, it already has a factor. Otherwise it needs the order of *b*. With probability at least 1/2, this gives a factor.

This does not help an ordinary computer. *r* can be about as large as *N*/2, and nobody knows a method that finds it much faster than by factoring *N*.

### Check yourself

1. Find the order of 7 modulo 15, and use it to factor 15.
2. What goes wrong for *b* = 14 and *N* = 15?
3. Why must we exclude prime powers such as 27 in Theorem 42.6? How do you factor them?

<details><summary>Answers</summary>

1. The powers: 7, 49 ≡ 4, 28 ≡ 13, 91 ≡ 1. So *r* = 4 and *s* = 7² ≡ 4. gcd(3, 15) = 3 and gcd(5, 15) = 5.
2. 14 ≡ −1, so *r* = 2 and $`b^{r/2}`$ ≡ −1. It is a bad number.
3. Step 5 needs two parts *m* and *n* without a common factor. For a prime power, *s*² ≡ 1 has only the solutions 1 and −1. But prime powers are easy: for each exponent *e* from 2 to log *N*, calculate the *e*-th root by binary search, and test it.

</details>

## 42.5 Shor's method

The last piece is to find the order *r*. We follow Simon's plan. One round:

1. Choose *m* so that *N*² < *Q* ≤ 2*N*² for *Q* = $`2^m`$. (There is exactly one such power of 2.) Make all numbers *x* < *Q* with equal amplitudes, and calculate $`b^x`$ modulo *N* in a second register.
2. Measure the second register. One sees some value, and the first register keeps all *x* with this value: $`x_0`$, $`x_0 + r`$, $`x_0 + 2r`$, and so on.
3. Use the Fourier transform on the first register, and measure it.

For *N* = 21 and *b* = 2, we need 441 < *Q*, so *Q* = 512. The two registers have 9 and 5 qubits.

<figure>
<img src="../figures/fig42-7.svg" width="680" alt="The probabilities of the 512 results of the period finder for 2 modulo 21. Six peaks, near the multiples of 512/6.">
<figcaption><b>Figure 42.7</b> The probabilities of the 512 results for 2 modulo 21. The six numbers below the peaks have the probability 0.79 together. The denominators of the fractions show the period 6, or a part of it.</figcaption>
</figure>

So a measurement gives with high probability a number *y* near a multiple *cQ*/*r*, where *c* is random. Then *y*/*Q* is near the fraction *c*/*r*. We know *y* and *Q*, and we want *r*. For example, 85/512 = 0.16602, and 1/6 = 0.16667. How do we find 1/6? There is only one fraction with a small denominator so close by. We need a method that finds the *simplest* fraction in an interval, without trying all denominators.

<div class="thm" id="thm-42-7" data-status="proved" data-uses="27.6">

**Theorem 42.7 (the simplest fraction).** Let 0 ≤ *u* < *v* be fractions whose numerators and denominators have at most *l* bits. Define *S*(*u*, *v*) like this. Let *f* = ⌊*u*⌋.

- If *u* = *f*, the result is *f*/1.
- Otherwise, if *f* + 1 ≤ *v*, the result is (*f* + 1)/1.
- Otherwise, let *a*/*b* = *S*(1/(*v* − *f*), 1/(*u* − *f*)). The result is *f* + *b*/*a* = (*fa* + *b*)/*a*.

This stops after at most 2*l* + 1 rounds. The result *p*/*q* lies in the interval from *u* to *v*, and for each fraction *p*′/*q*′ in this interval, *p* ≤ *p*′ and *q* ≤ *q*′. (Numerators are ≥ 0, denominators are ≥ 1.)

</div>
<div class="proof">

1. *It stops.* In a round, *u* = *g*/*h* is replaced by 1/(*u* − *f*) = *h*/(*g* − *fh*). This is one division with rest of Euclid's method for *g* and *h*. The same holds for *v*, because *f* = ⌊*v*⌋ in the third case. The two bounds change places in each round, but each of them does its own Euclid's method. By Theorem 27.6, this ends after at most 2*l* + 1 divisions: then one of the two is a whole number. If it is the lower one, the first case applies. If it is the upper one, then *v* ≥ *f* + 1, because *v* > *u* > *f*, and the second case applies.
2. *It is right.* We use induction on the number of rounds. In the first two cases, the result is the smallest whole number *w* ≥ *u*, and *w* ≤ *v*. Each *p*′/*q*′ ≥ *u* has *p*′ ≥ *uq*′ ≥ *u*, so *p*′ ≥ *w*. And *q*′ ≥ 1.
3. In the third case, *f* < *u* < *v* < *f* + 1, so there is no whole number in the interval. A fraction *p*′/*q*′ lies in it if and only if (*p*′ − *fq*′)/*q*′ lies between *u* − *f* and *v* − *f*. All these numbers are positive. So this holds if and only if *q*′/(*p*′ − *fq*′) lies between 1/(*v* − *f*) and 1/(*u* − *f*).
4. By induction, *a*/*b* is in this new interval, so (*fa* + *b*)/*a* is in the old one. And *a* ≤ *q*′ and *b* ≤ *p*′ − *fq*′. So the denominator *a* is at most *q*′, and the numerator *fa* + *b* is at most *fq*′ + *p*′ − *fq*′ = *p*′.

</div>

This is the old method of *continued fractions* in a form that is easy to program. Your lab uses it.

<div class="thm" id="thm-42-8" data-status="proved" data-uses="19.9 27.2 41.5 41.6 42.3 42.5 42.7">

**Theorem 42.8 (Shor: finding the order).** Let *N* ≥ 15, and let *b* be in $`\mathbb{Z}_N^\ast`$ with the order *r*. For each *k* ≥ 1, a quantum program finds *r* with a probability of at least $`1 - e^{-k}`$. The number of its gates and of its other steps is at most a polynomial in log *N* and *k*.

</div>
<div class="proof">

*Idea.* For *y* near *cQ*/*r*, the arrows of all *x* turn so slowly that they stay within half a circle. So they cannot cancel.

1. *The round is fast.* An ordinary circuit calculates $`b^x`$ modulo *N* by squaring again and again, in polynomial time in log *N*. Theorem 41.6 makes a quantum circuit from it, and Theorem 42.5 gives the Fourier transform.
2. *After the first measurement*, the first register has equal amplitudes 1/√*A* for the *A* words $`x_0 + jr`$ with *j* = 0, ..., *A* − 1. Here, $`x_0 \lt r`$, and *A* is the largest number with $`x_0 + (A-1)r \lt Q`$. So (*A* − 1)*r* < *Q* ≤ $`x_0 + Ar`$, and thus *Q*/*r* − 1 < *A* < *Q*/*r* + 1. Because *r* < *N* and *Q* > *N*², we have *Q*/*r* > *N* and *A* ≥ 15. (The proof uses only *Q* > *N*², never *Q* ≤ 2*N*². So a larger power of 2 works, too, with more qubits.)
3. *The probability of y.* The Fourier transform gives the amplitude $`\frac{1}{\sqrt{QA}}\sum_j \zeta^{(x_0+jr)y}`$. The common factor $`\zeta^{x_0y}`$ has length 1. So the probability of *y* is |*Z*|²/(*QA*) with *Z* = $`\sum_{j=0}^{A-1} \zeta^{jry}`$. This is a sum of *A* arrows. Each is turned against the one before by the same angle.
4. *A good y.* Let *c* be one of the numbers 0, ..., *r* − 1, and let *y* be the whole number nearest to *cQ*/*r*. Then |*ry* − *cQ*| ≤ *r*/2. Whole turns do not matter. So the angle of each step is *δ* = 2*π*(*ry* − *cQ*)/*Q*, and |*δ*| ≤ *πr*/*Q*. From the first arrow to the last one, this is (*A* − 1)|*δ*| < *π*, less than half a circle.
5. *The length of the sum.* Measure all angles from the middle direction. Then arrow *j* has the angle $`t_j`$ = (*j* − (*A* − 1)/2)*δ*, and |$`t_j`$| < *π*/2. The part of an arrow in the middle direction is cos $`t_j`$, and cos *t* ≥ 1 − 2|*t*|/*π* for |*t*| ≤ *π*/2. (From 0 to *π*/2, the curve of the cosine lies above the straight line between its ends. For negative *t*, use cos(−*t*) = cos *t*.)
6. The sum of all |*j* − (*A* − 1)/2| is ⌊*A*²/4⌋, so at most *A*²/4. (For even *A*, it is 2 × (1/2 + 3/2 + ... + (*A* − 1)/2) = *A*²/4.) So, with |*δ*| < *π*/(*A* − 1),

    $$|Z| \ge \sum_j \left(1 - \frac{2|t_j|}{\pi}\right) \ge A - \frac{2}{\pi}\cdot\frac{\pi}{A-1}\cdot\frac{A^2}{4} = A\thinspace \frac{A-2}{2(A-1)} \ge \frac{4A}{9}$$

    for *A* ≥ 10.

7. So the probability of this *y* is at least (16/81) × *A*/*Q*. By step 2, *A*/*Q* > 1/*r* − 1/*Q*, and 1/*Q* < 1/(*rN*) because *rN* < *N*² < *Q*. So *A*/*Q* > (1/*r*)(1 − 1/*N*) ≥ (14/15)/*r*. Together, the probability is more than 1/(6*r*). This holds for each of the *r* numbers *c*. They have different *y*, because *Q*/*r* > 1.
8. *From y to the fraction.* If *y* = 0, then *c* = 0, and the denominator is 1. Otherwise, |*y*/*Q* − *c*/*r*| ≤ 1/(2*Q*). So *c*/*r* lies in the interval from (2*y* − 1)/(2*Q*) to (2*y* + 1)/(2*Q*). The interval has the length 1/*Q* < 1/*N*². Two different fractions with denominators less than *N* differ by more than 1/*N*². So *c*/*r* is the only such fraction in the interval, and Theorem 42.7 finds it, in lowest terms: its denominator is *r*/gcd(*c*, *r*).
9. *Two rounds.* Suppose that two rounds give good results with the numbers *c* and *c*′. The least common multiple of *r*/gcd(*c*, *r*) and *r*/gcd(*c*′, *r*) is *r* if no prime divides *c*, *c*′, and *r*: then for each prime *p*, one of the two gcds is not divisible by *p*, so its quotient contains all factors *p* of *r*.
10. *How many pairs (c, c′) are of this kind?* For a prime *p* that divides *r*, both numbers are divisible by *p* for (*r*/*p*)² of the *r*² pairs. So the fraction of bad pairs is at most the sum of 1/*p*² over all primes *p*. This is less than 1/2:

    $$\frac14 + \frac1{3^2} + \frac1{5^2} + \frac1{7^2} + \dots \lt \frac14 + \frac1{2\cdot4} + \frac1{4\cdot6} + \frac1{6\cdot8} + \dots = \frac14 + \frac14 .$$

    (On the right, 1/(2*i*(2*i* + 2)) = (1/*i* − 1/(*i* + 1))/4, and the sum of all these is 1/4.)

11. So at least *r*²/2 pairs are good, and each appears with a probability of more than 1/(6*r*)². Two rounds give *r* with a probability of at least 1/72.
12. Do this 72*k* times. Each time, test whether the result *R* fulfils *R* ≥ 1 and $`b^R \equiv 1`$. Take the smallest *R* that passes, and if none passes, say "failed". No number smaller than *r* passes. So the final result is wrong only if *r* never appeared. This has a probability of at most $`(1 - 1/72)^{72k} \le e^{-k}`$.
13. The controlled turns must be built from our five gates. The reserve in step 7 is (224/1215 − 1/6)/*r* = 43/(2430*r*), more than 1/(57*N*). A probability changes by at most twice the distance of the two final states (step 8 of Theorem 42.3). Each replaced gate adds at most its own error to this distance, because the later gates keep lengths. So if the circuit has *G* controlled turns, make each with the error 1/(114*GN*). By Theorem 41.5, this costs at most *c* × (log(114*GN*))⁴ gates for each, a polynomial in log *N*.

</div>

The estimate is careful and far from the truth. For 21, one round shows the 6 directly with probability 0.23. With two rounds, the least common multiple of the two denominators is 6 with probability 0.38.

**Using the runs well.** Step 12 tries disjoint pairs of rounds, because they are independent, and that makes the proof short. But a program may try *every* pair, and also each round alone. It still takes the smallest *R* that passes. Nothing smaller than *r* passes, and the disjoint pairs are among the tried ones, so the bound of the proof still holds. More pairs only add chances. For 21, two rounds then give the 6 with probability 0.48 instead of 0.38. With twelve rounds, disjoint pairs give a wrong order with probability 0.055, and all pairs only 0.003. The price: 78 tests $`b^R`$ instead of 6, which is cheap. One more trick keeps the numbers small: a denominator of *N* or more cannot divide *r*, because *r* < *N*, so replace it by 1. With all pairs and single rounds, this never changes a right result. (Such a denominator gives only candidates of *N* or more. And each candidate after the change is a single denominator, which was a candidate before.) With disjoint pairs, it even helps: for 21 and twelve rounds, the error falls from 0.055 to 0.021. Your lab uses both ideas.

<figure>
<img src="../figures/fig42-8.svg" width="680" alt="Why the result 85 is likely and 100 is not. For 85, the arrows turn slowly and add up. For 100, they turn around many times and cancel.">
<figcaption><b>Figure 42.8</b> The sum <i>Z</i> for <i>N</i> = 21, <i>r</i> = 6, and <i>Q</i> = 512. The thin lines are the arrows, and the thick one is their average. For <i>y</i> = 85, they fill a third of the circle. For <i>y</i> = 100, they go around the circle many times.</figcaption>
</figure>

<div class="thm" id="thm-42-9" data-status="proved" data-uses="19.10 20.1 27.2 41.6 41.7 41.8 42.6 42.8">

**Theorem 42.9 (Shor: factoring).** (a) A quantum program finds all prime factors of a number *N* with probability at least 2/3. The number of its steps is at most a polynomial in log *N*.

(b) Let FACTOR be the set of all pairs (*N*, *k*) such that *N* has a factor *d* with 1 < *d* ≤ *k*. FACTOR is in BQP and in NP.

</div>
<div class="proof">

1. *(a)* Divide by 2 as long as possible. If the rest is 1, a prime (Theorem 19.10), or a power of a prime (test all roots), it is done. Otherwise it is odd, at least 15, and has two different prime factors. Let it have *n* bits, so *n* ≥ 4.
2. An *attempt* chooses a uniform word *b* with *n* bits. If *b* = 0 or *b* ≥ *N*, it fails. This happens with a probability of at most 1/2 + 1/16, because $`N \ge 2^{n-1}`$. If gcd(*b*, *N*) > 1, the gcd is a factor. Otherwise *b* is uniform in $`\mathbb{Z}_N^\ast`$. Run Theorem 42.8 with *k* = 1 to get a number *R*. If *R* is even, calculate *d* = gcd($`b^{R/2} - 1`$, *N*). The attempt succeeds if 1 < *d* < *N*, which is easy to test. By Theorems 42.6 and 42.8, it succeeds with a probability of at least (7/16) × (1/2)(1 − 1/*e*) > 0.13.
3. Let *L* = 3 log *N*. Make up to ⌈5 log *L*⌉ attempts for each number. All of them fail with a probability of at most $`0.87^{5\log L} \lt 2^{-\log L} = 1/L`$, because 0.87⁵ < 1/2. Continue with the two parts. There are at most log *N* prime factors, so at most log *N* numbers must be split. By Theorem 27.2(a), the total error is less than log *N* × 1/(3 log *N*) = 1/3.
4. *(b)* A factor *d* is a certificate. So FACTOR is in NP. For BQP: if *N* = 1, the answer is no. Otherwise find the smallest prime factor with (a), and compare it with *k*. Definition 41.7 asks for one circuit with one measurement, written by an ordinary program. All bounds in (a) are fixed: at most log *N* splits, ⌈5 log *L*⌉ attempts for each, and the rounds of Theorem 42.8 with *k* = 1 in each attempt. The number that is split changes, but one circuit serves all of them. Let the input *N* have $`n_0`$ bits. Keep the number *N*′ that is split, and *b*, in registers of $`n_0`$ bits. An attempt takes the lowest *n* of $`n_0`$ new coins, where *n* is the number of bits of *N*′, so step 2 holds as written. Use *Q* = $`2^{2n_0}`$ for every part: *N*′² < *Q*, and the proof of Theorem 42.8 uses only this (step 2 there). Theorem 41.6 makes one circuit that calculates $`b^x`$ modulo *N*′ with *N*′ as an input. So for each input length, the program of (a) can be written out as one long list of ordinary steps and quantum circuits, in polynomial time. The ordinary steps become gates as in the proof of Theorem 41.8, by Theorem 41.6. The coins are gates *H* on new qubits, and measurements in between can be moved to the end.

</div>

FACTOR is also in coNP: the list of all prime factors is a certificate for "no", because one can test that they are primes. So if FACTOR were NP-complete, NP would be equal to coNP (Chapter 20). Hardly anybody believes this. So Shor's theorem gives no fast quantum program for SAT.

The same method finds *discrete logarithms*, the problem behind the key exchange of Section 38.6. There, the function has two inputs, $`h^xg^y`$, and its "period" is a pair.

<div class="thm" id="thm-42-10" data-status="cited" data-uses="41.7">

**Theorem 42.10 (Shor: discrete logarithms).** Let *p* be a prime, *g* a number whose powers reach all of $`\mathbb{Z}_p^\ast`$, and *h* in $`\mathbb{Z}_p^\ast`$. A quantum program finds *e* with $`g^e \equiv h`$ (mod *p*) with probability at least 2/3 and a polynomial number of steps in log *p* [1]. The same is true for the elliptic curves that are used in practice [16].

</div>

### Check yourself

1. For *N* = 21 and *b* = 2, one round gives *y* = 171, and a second one gives *y* = 256. What do you calculate?
2. Why does *Q* have to be larger than *N*², and not only larger than *N*?
3. *Find the mistake.* "Shor's method tries all possible factors at the same time and lets the wrong ones cancel."

<details><summary>Answers</summary>

1. 171/512 ≈ 1/3 and 256/512 = 1/2. The denominators are 3 and 2, and their least common multiple is 6. Test: 2⁶ ≡ 1. This alone only shows that *r* divides 6, so *r* could be 1, 2, 3, or 6. If both rounds were good, 3 and 2 divide *r*, but the program cannot see whether a round was good. So, as in step 12, test the smaller candidates 1, 2, and 3: none passes. So *r* = 6.
2. In step 8, *c*/*r* must be the only fraction with a denominator less than *N* near *y*/*Q*. Two such fractions can be as near as about 1/*N*². With a smaller *Q*, we could not say which one it is.
3. Possible factors do not appear anywhere. The superposition contains exponents *x*, and what cancels are results *y* that do not fit the period. The factor comes from ordinary mathematics at the end. For a problem without a period, this plan does not work.

</details>

## From idea to use

**The size of the threat.** Figure 42.9 compares the steps. For the best known ordinary method, the *number field sieve*, there is only a rough formula. For 2,048 bits, the quantum circuit in a well-known design from 2019 has about 2.6 billion Toffoli gates [6].

<figure>
<img src="../figures/fig42-9.svg" width="680" alt="Steps for factoring a number with n bits, on a logarithmic scale. For 2,048 bits, the best known ordinary method needs about ten to the 35 steps, and the quantum circuit about ten to the 9.4 gates.">
<figcaption><b>Figure 42.9</b> Two curves with very different shapes. The upper one is the usual formula for the number field sieve without its unknown factors. The lower one is 0.3<i>n</i>³ + 0.0005<i>n</i>³ log <i>n</i> from [6]. One quantum gate with error correction is much slower than one step of a processor, but this shifts the lower curve only by a constant.</figcaption>
</figure>

But billions of gates need qubits that make practically no errors, and each such *logical* qubit consists of many real ones. How large must the machine be? The estimates have fallen quickly:

| year | what | real qubits | time | source |
|---|---|---|---|---|
| 2019 | RSA with 2,048 bits | 20 million | 8 hours | Gidney and Ekerå [6] |
| May 2025 | the same | less than 1 million | less than a week | Gidney [7] |
| March 2026 | an elliptic curve with 256 bits | less than 500,000 | minutes | Babbush and others [9] |
| March 2026 | an elliptic curve with 256 bits | 26,000 single atoms | some days | Cain and others [10] |
| April 2026 | RSA with 2,048 bits | 381,000 | 9 days | Mundada and others [8] |

All of these are calculations on paper, with assumptions about machines that do not exist. Compare this with the experiments of 2026. In February 2026, a preprint reported computations with 48 to 94 logical qubits on Helios, a machine of the company Quantinuum with 98 qubits [18]. Its codes detect errors, or correct one error, and runs with a detected error are thrown away. The experiment of Chapter 41 had 70 qubits with detected errors. Nobody knows when, or if, the two numbers will meet. Note that the elliptic curve is the *easier* target, because its numbers are shorter.

**What has been factored?** In 2001, a group at IBM and Stanford factored 15 with seven qubits [11]. Reports about larger numbers need care. In 2013, John Smolin, Graeme Smith, and Alexander Vargo showed that one can "factor" arbitrarily large numbers with two qubits, if the circuit is built by somebody who already knows the factors [12]. The right question is therefore not how large *N* was, but how long the period was, and whether the circuit was made without knowing it. In this sense, your lab, which factors 35 with 17 simulated qubits, is an honest run.

**The answer of the world.** Somebody can store encrypted messages today and decrypt them when the machine exists. So secrets that must last for many years need new methods *now*. In October 2026, the American standards institute NIST published its plan [13]. All methods of this chapter's victims, RSA, Diffie–Hellman, and elliptic curves, are *deprecated* after 2030, for every key size: they may still be used, but only if the owner of the data accepts the risk. After 2035, they are *disallowed*. Chapter 38 described the replacement ML-KEM, and that most connections to a large network provider already use it.

**Grover in practice.** For a key of 128 bits, Grover's method needs about $`2^{64}`$ rounds, one *after* the other. With one microsecond for each round, this is about 580,000 years. More machines help little: with *S* machines, each one searches a part of the keys, and the time falls only by √*S* (question 9 of the quiz). So the usual advice is simple: use keys with 256 bits if you want to be very safe. For search in daily problems, a group at Google calculated in 2021 that a square root is eaten up by the cost of the error correction, for the machines that one can expect first [14]. As of December 2026, we know of no practical use of Grover's method.

**Other uses of the Fourier transform.** The same circuit measures the energies of a molecule in a simulation. This is the use that Feynman had in mind, and the one that chemists hope for. The nearest relatives of factoring that are *not* solved are lattice problems. This is why the new standards use them. As Chapter 38 reported, a new quantum method for some of them was announced on November 30, 2026. It does not break the standards, but it shows that the list of structures that quantum computers can use is not complete.

## Summary

- A round of Grover's search is a question and a mirror. It turns an arrow by 2*θ*, where sin *θ* = √(*M*/*N*). The first and cheapest peak comes after about (*π*/4)√(*N*/*M*) rounds, and more rounds make it worse at first.
- No quantum program can search a closed box with fewer than about √*N* questions. The proof hides the good word where the program looks least.
- The Fourier transform for $`2^m`$ numbers needs about *m*²/2 gates. It turns a period *r* into peaks near the multiples of *Q*/*r*.
- If *N* is odd and not a power of a prime, the order of a random number modulo *N* gives a factor of *N* with a probability of at least 1/2. Shor's method finds the order in polynomial time. So factoring and discrete logarithms are in BQP.
- RSA, Diffie–Hellman, and elliptic curves would fall to a large quantum computer. Good ciphers with 256 bits would not.

This chapter contains the classic results on quantum algorithms. We left out the general form of Shor's method (the *hidden subgroup problem*), the better constants, lower bounds for other problems, and error correction. Nielsen and Chuang [2] treat most of them. Arora and Barak [17] prove Theorems 42.1 and 42.9 in their Chapter 10, as we do, with some differences: our proof of Theorem 42.8 avoids estimates for the number of good *c*, by combining two rounds.

## Lab 42: Search and factor

**Goal.** Run Grover's search and the period finder on a simulated quantum computer, and factor 15, 21, and 35 with it. The part after the measurement must also work for numbers with 30 bits. **Time:** about 4 hours. You can stop after each part. **Files:** [lab-42.zip](https://leorium.com/toc/downloads/lab-42.zip). Unpack it, and open a terminal in its folder.

```bash
sh run.sh
```

The simulator is given in `lab.h`. You need not have done Lab 41.

**Part 1. Predictions (10 minutes).** Fill in `predict.h`.

**Part 2. Search (40 minutes).** Write `mirror` and `search`. Stop at the right moment.

**Part 3. The Fourier transform (40 minutes).** Write `fourier` with the given gates. *Hint:* follow Figure 42.6 from left to right, and do not forget the order of the bits.

**Part 4. One run (30 minutes).** Write `one_run`. You may fill in the state after the calculation of $`b^x`$ directly. *Hint:* the measurement of the second register can wait until the end.

**Part 5. From the result to the order (70 minutes).** Write `simplest`, as in Theorem 42.7, and then `order_from`. In the test, some runs give useless results. *Hint:* twelve runs are enough if you use them well ("Using the runs well" after Theorem 42.8).

**Part 6. A factor (30 minutes).** Write `factor`. The last test puts everything together: your search for the order, on your simulated quantum computer, inside your factoring program.

**Questions to answer afterward.** (a) In Part 4, we did not measure the second register before the Fourier transform. Why is this allowed? (b) How many qubits does one run need for a number *N* with 2,048 bits, with this simple design? (c) Your simulated factoring of 35 is much slower than trying 3, 5, 7. Where exactly is the exponential cost in your program, and which of these steps would be cheap on a real machine?

<details><summary>Solution and answers (open after trying)</summary>

```c
void mirror(amp *a, int n) {
    amp sum = 0;
    for (long x = 0; x < 1L << n; x++) sum += a[x];
    const amp average = sum / (double)(1L << n);
    for (long x = 0; x < 1L << n; x++) a[x] = 2 * average - a[x];
}
static amp *start(int n) {                                 /* 0...0, and then H on all qubits */
    amp *a = calloc(1UL << n, sizeof *a);
    if (!a) exit(1);
    a[0] = 1;
    for (int q = 0; q < n; q++) hadamard(a, n, q);
    return a;
}
long search(int n, long good, Ask *ask) {
    const double angle = asin(sqrt((double)good / (double)(1L << n)));
    amp *a = start(n);
    for (int rounds = (int)(M_PI / 4 / angle); rounds > 0; rounds--) { ask(a); mirror(a, n); }
    const long x = measure_all(a, n);
    free(a);
    return x;
}
```

```c
void fourier(amp *a, int n, int m) {
    for (int j = m - 1; j >= 0; j--) {
        hadamard(a, n, j);                                 /* qubit j now holds bit m - 1 - j of y */
        for (int i = j - 1; i >= 0; i--) turn(a, n, i, j, M_PI / (double)(1L << (j - i)));
    }
    for (int j = 0; j < m / 2; j++) swap(a, n, j, m - 1 - j);
}
```

```c
long one_run(int N, int b, int m, int k) {
    amp *a = calloc(1UL << (m + k), sizeof *a);
    if (!a) exit(1);
    long v = 1 % N;
    for (long x = 0; x < 1L << m; x++) { a[x | v << m] = 1 / sqrt((double)(1L << m)); v = v * b % N; }
    fourier(a, m + k, m);
    const long y = measure_all(a, m + k) & ((1L << m) - 1);
    free(a);
    return y;
}
```

```c
Fraction simplest(Fraction low, Fraction high) {
    const long long f = low.top / low.bottom;
    if (low.top % low.bottom == 0) return (Fraction){ f, 1 };
    if (high.top >= (f + 1) * high.bottom) return (Fraction){ f + 1, 1 };
    /* no whole number in the interval: remove f, and turn the fractions around */
    const Fraction r = simplest((Fraction){ high.bottom, high.top - f * high.bottom }, (Fraction){ low.bottom, low.top - f * low.bottom });
    return (Fraction){ f * r.top + r.bottom, r.top };
}
static long long gcd(long long a, long long b) { return b ? gcd(b, a % b) : a; }
static long long power(long long b, long long e, long long N) {
    long long r = 1 % N;
    for (b %= N; e; e >>= 1, b = b * b % N) if (e & 1) r = r * b % N;
    return r;
}
long long order_from(long long N, long long b, int m, Run *run) {
    const long long Q = 1LL << m;
    long long seen[12], best = 0;
    for (int t = 0; t < 12; t++) {
        const long long y = run();
        seen[t] = y == 0 ? 1 : simplest((Fraction){ 2 * y - 1, 2 * Q }, (Fraction){ 2 * y + 1, 2 * Q }).bottom;
        if (seen[t] >= N) seen[t] = 1;                     /* a bad run */
        for (int i = 0; i <= t; i++) {                     /* the least common multiple of two results */
            const long long r = seen[t] / gcd(seen[t], seen[i]) * seen[i];
            if (r < N && (!best || r < best) && power(b, r, N) == 1 % N) best = r;
        }
    }
    return best;
}
```

```c
long long factor(long long N, long long (*find_order)(long long b)) {
    for (int t = 0; t < 100; t++) {
        const long long b = 1 + (long long)(random_number() * (double)(N - 1)), g = gcd(b, N);
        if (g > 1) return g;
        const long long r = find_order(b);
        if (r % 2) continue;
        const long long s = power(b, r / 2, N);            /* s * s = 1, and s is not 1 if r is the order */
        const long long d = gcd(s - 1, N);                 /* a wrong order can give 1 or N: try again */
        if (s != N - 1 && 1 < d && d < N) return d;
    }
    return 1;
}
```

The predictions are 2 (25 rounds), 0 (Figure 42.3), 6, and 2 (4,096 qubits, because *N*² has twice as many bits as *N*).

(a) The Fourier transform does not touch the second register. The probability of a result *y* is a sum over all values of the second register, and it does not matter when they are measured. (b) 4,096 for *x* and 2,048 for the value, plus helpers for the calculation. (The designs in the table need far fewer, with clever tricks.) (c) The state has $`2^{m+k}`$ numbers, and each gate goes through all of them. On a real machine, each gate is one step. The calculation of all powers $`b^x`$ in the loop would be one circuit that works on the superposition. The parts `simplest`, `order_from`, and `factor` are fast on ordinary computers for any size.

</details>

## Quiz 42

Allow 2 hours, on paper. Questions 1, 4, 5, 9, and 10 are standard exercises in this field. You find similar ones in [2].

1. Half of all words are good. What does Grover's method do, for each number of rounds? Find a repair that uses one more qubit.
2. True, false, or unknown? (a) SAT is in BQP, by Theorem 42.1. (b) NP is not contained in BQP, by Theorem 42.3. (c) FACTOR is NP-complete. (d) If P = NP, ordinary computers can factor fast. (e) If factoring is easy for quantum computers, then all encryption is broken when such a machine is built.
3. A friend measures after each round of Grover's search, "to see whether it is already finished". What happens?
4. Write *F* for *Q* = 4 as a table with 4 rows. Show that *F* used twice maps |*x*⟩ to |−*x* modulo *Q*⟩, for every *Q*.
5. The period finder for *N* = 21 and an unknown *b* gives *y* = 427 with *Q* = 512. Use the method of Theorem 42.7 to find the fraction. What do you know about the order of *b*?
6. For *N* = 15, find all good *b* in the sense of Theorem 42.6.
7. In the proof of Theorem 42.3, how does the bound change if the program must find out whether there are exactly 4 good words or none?
8. *Find the mistake.* "The Fourier transform circuit needs 1,275 gates for *Q* = $`2^{50}`$. So a quantum computer can calculate the Fourier transform of a list with $`2^{50}`$ measured numbers in no time."
9. You have *S* quantum computers that cannot talk to each other. How many rounds does each need to find a key with *n* bits? Calculate it for *n* = 128 and *S* = $`2^{20}`$, and compare with *S* ordinary computers.
10. Let the good word *x* be chosen uniformly, and let a program with *T* questions write a word at the end. Show that it writes *x* with a probability of at most (2*T* + 1)²/*N*. *Hint:* use step 5 of Theorem 42.3, and the average over all *x*.
11. A hospital stores patient data for 40 years. It uses (a) an elliptic curve to exchange keys with its laboratories, (b) an elliptic curve to sign the updates of its software, and (c) AES with 256 bits for the archive. Which one is the most urgent? Why?
12. You read: "Quantum computer factors a number with 48 bits." Which four questions do you ask?

<details><summary>Answers</summary>

1. *θ* = 45°. After *k* rounds, the angle is an odd multiple of 45°, so the probability is always 1/2. The method does nothing useful. Repair: add a qubit *z*, and call (*x*, *z*) good if *x* is good and *z* = 1. Now a quarter of all words is good, *θ* = 30°, and one round gives probability 1. (Or simply try random words.)
2. (a) False. $`2^{n/2}`$ steps are not polynomial. Whether SAT is in BQP is unknown. (b) False. The theorem is only about closed boxes. The statement itself is unknown. (c) Unknown. If yes, NP = coNP. (d) True: with P = NP, one finds the smallest factor bit by bit, by asking FACTOR for different *k*. (e) False. It breaks methods with this structure. Ciphers such as AES and the standard methods from lattices have none that is known to be usable in this way. (A quantum method for some structured lattices was announced on November 30, 2026. It is far too slow for the standard sizes, and it has not been reviewed yet.)
3. Each measurement changes the state into a single word. The next round starts from this word, not from the turned arrow. From a bad word, one round gives the good word only the amplitude 2/*N*, and the state stays near the bad word. So the program gets stuck: for *N* = 1,024 and 25 rounds, it succeeds with probability 0.009, less than 25 random guesses (0.024), and Grover's method without the measurements succeeds with 0.9995.
4. The rows for *y* = 0, 1, 2, 3 are ½(1, 1, 1, 1), ½(1, i, −1, −i), ½(1, −1, 1, −1), ½(1, −i, −1, i). Twice: the amplitude from *x* to *z* is (1/*Q*) $`\sum_y \zeta^{xy}\zeta^{yz}`$ = (1/*Q*) $`\sum_y \zeta^{(x+z)y}`$. If *Q* divides *x* + *z*, all terms are 1, and the result is 1. Otherwise, the arrows go around the circle and cancel, because the result for *z* = −*x* already has the whole length 1.
5. The interval goes from 853/1024 to 855/1024. *f* = 0. The next interval is from 1024/855 ≈ 1.1977 to 1024/853 ≈ 1.2005. *f* = 1. The next one is from 1/0.2005 ≈ 4.99 to 1/0.1977 ≈ 5.06. It contains 5. Going back: 1 + 1/5 = 6/5, and then 5/6. So the order is a multiple of 6, if this was a good run.
6. The numbers without a common factor with 15 are 1, 2, 4, 7, 8, 11, 13, 14. 1 has the order 1, and 14 is −1. The others are good: 4 and 11 have the order 2, and they are not −1. 2, 7, 8, 13 have the order 4, and their squares are 4. So 6 of 8 are good.
7. Split the words into groups. For a set *X* of 4 good words, step 3 has the weight of the whole set, $`q_t(X)`$. Divide the *N* words into *N*/4 sets of 4 words. The sum of all weights is still *T*, so some set gets at most 4*T*/*N*. The bound becomes √(*N*/4)/12, half of the old one. This fits Grover's √(*N*/*M*).
8. The numbers must first become the amplitudes of a state. Reading $`2^{50}`$ numbers takes $`2^{50}`$ steps. And at the end, one cannot read the result: a measurement gives one *y*.
9. Each searches $`2^n/S`$ keys, with (*π*/4)√($`2^n/S`$) rounds. For the numbers: about 0.8 × $`2^{54}`$ rounds, compared with 0.8 × $`2^{64}`$ for one machine. A million machines are only about a thousand times faster. For ordinary computers, a million machines are a million times faster: $`2^{108}`$ keys each.
10. Let $`\varphi`$ and $`\varphi^x`$ be as in step 5, and let $`l_x`$ and $`l^x_x`$ be the lengths of their parts in which the program writes *x*. Then $`l^x_x \le l_x + d_x`$ with $`d_x = 2\sqrt{T\sum_t q_t(x)}`$. The average of $`l_x^2`$ over all *x* is at most 1/*N*, because the parts for different *x* have together at most the length 1. The average of $`d_x^2`$ is 4*T* × *T*/*N*. The square root of the average of squares is also a length (divided by √*N*), so the triangle fact holds for it: the square root of the average of $`(l^x_x)^2`$ is at most 1/√*N* + 2*T*/√*N*. Square this.
11. (a). Somebody can record the exchange today and decrypt it when a machine exists, and the data must stay secret for 40 years. For (b), an attacker must have the machine at the time of the update. It is enough to change the method before that, but devices that will be in use for a long time must be able to check new signatures. (c) is safe, as far as anybody knows.
12. For example: Had the number a special form, such as two factors that are nearly equal? Did the people who built the circuit know the factors or the period? How many qubits and gates did it have, and how does this grow? How long would an ordinary laptop need? (For 48 bits, less than a second.)

If you missed question 1, 3, or 9, reread Section 42.1; for 7 and 10, 42.2; for 4 and 8, 42.3; for 6, 42.4; for 2 and 5, 42.5; and for 11 and 12, "From idea to use".

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| quantum search | 量子搜尋 | lower bound | 下界 |
| Fourier transform | 傅立葉轉換 | period | 週期 |
| order (of a number modulo *N*) | 階 | continued fraction | 連分數 |
| discrete logarithm | 離散對數 | logical qubit | 邏輯量子位元 |

## References

1. Peter W. Shor, "Polynomial-Time Algorithms for Prime Factorization and Discrete Logarithms on a Quantum Computer", *SIAM Journal on Computing* 26(5), 1997, pp. 1484–1509. (First presented in 1994.) [doi:10.1137/S0097539795293172](https://doi.org/10.1137/S0097539795293172).
2. Michael A. Nielsen and Isaac L. Chuang, *Quantum Computation and Quantum Information*, 10th anniversary edition, Cambridge University Press, 2010, Chapters 5 and 6. [doi:10.1017/CBO9780511976667](https://doi.org/10.1017/CBO9780511976667).
3. Michel Boyer, Gilles Brassard, Peter Høyer, and Alain Tapp, "Tight Bounds on Quantum Searching", *Fortschritte der Physik* 46(4–5), 1998, pp. 493–505. The method itself: Lov K. Grover, "A Fast Quantum Mechanical Algorithm for Database Search", *STOC* 1996, pp. 212–219. [doi:10.1145/237814.237866](https://doi.org/10.1145/237814.237866).
4. Charles H. Bennett, Ethan Bernstein, Gilles Brassard, and Umesh Vazirani, "Strengths and Weaknesses of Quantum Computing", *SIAM Journal on Computing* 26(5), 1997, pp. 1510–1523. (Written in 1994.) [doi:10.1137/S0097539796300933](https://doi.org/10.1137/S0097539796300933).
5. Christof Zalka, "Grover's Quantum Searching Algorithm Is Optimal", *Physical Review A* 60(4), 1999, pp. 2746–2751. [doi:10.1103/PhysRevA.60.2746](https://doi.org/10.1103/PhysRevA.60.2746).
6. Craig Gidney and Martin Ekerå, "How to Factor 2048 Bit RSA Integers in 8 Hours Using 20 Million Noisy Qubits", *Quantum* 5, 2021, 433. (Announced in 2019.) [doi:10.22331/q-2021-04-15-433](https://doi.org/10.22331/q-2021-04-15-433).
7. Craig Gidney, "How to Factor 2048 Bit RSA Integers with Less Than a Million Noisy Qubits", May 2025. [arXiv:2505.15917](https://arxiv.org/abs/2505.15917). For [7] to [10], we read the summaries. They are preprints.
8. Pranav S. Mundada and others, "Heterogeneous Architectures Enable a 138x Reduction in Physical Qubit Requirements for Fault-Tolerant Quantum Computing under Detailed Accounting", April 2026. [arXiv:2604.06319](https://arxiv.org/abs/2604.06319).
9. Ryan Babbush and others, "Securing Elliptic Curve Cryptocurrencies against Quantum Vulnerabilities: Resource Estimates and Mitigations", March 2026. [arXiv:2603.28846](https://arxiv.org/abs/2603.28846).
10. Madelyn Cain and others, "Shor's Algorithm Is Possible with as Few as 10,000 Reconfigurable Atomic Qubits", March 2026. [arXiv:2603.28627](https://arxiv.org/abs/2603.28627).
11. Lieven M. K. Vandersypen, Matthias Steffen, Gregory Breyta, Costantino S. Yannoni, Mark H. Sherwood, and Isaac L. Chuang, "Experimental Realization of Shor's Quantum Factoring Algorithm Using Nuclear Magnetic Resonance", *Nature* 414, 2001, pp. 883–887. [doi:10.1038/414883a](https://doi.org/10.1038/414883a).
12. John A. Smolin, Graeme Smith, and Alexander Vargo, "Oversimplifying Quantum Factoring", *Nature* 499, 2013, pp. 163–165. [doi:10.1038/nature12290](https://doi.org/10.1038/nature12290).
13. Dustin Moody, Ray Perlner, Andrew Regenscheid, Angela Robinson, and David Cooper, *Transition to Post-Quantum Cryptography Standards*, NIST IR 8547, October 2026. [doi:10.6028/NIST.IR.8547](https://doi.org/10.6028/NIST.IR.8547).
14. Ryan Babbush, Jarrod R. McClean, Michael Newman, Craig Gidney, Sergio Boixo, and Hartmut Neven, "Focus beyond Quadratic Speedups for Error-Corrected Quantum Advantage", *PRX Quantum* 2, 2021, 010103. [doi:10.1103/PRXQuantum.2.010103](https://doi.org/10.1103/PRXQuantum.2.010103).
15. Gary L. Miller, "Riemann's Hypothesis and Tests for Primality", *Journal of Computer and System Sciences* 13(3), 1976, pp. 300–317. [doi:10.1016/S0022-0000(76)80043-8](https://doi.org/10.1016/S0022-0000(76)80043-8).
16. Dan Boneh and Richard J. Lipton, "Quantum Cryptanalysis of Hidden Linear Functions (Extended Abstract)", *CRYPTO 1995*, Lecture Notes in Computer Science 963, pp. 424–437. [doi:10.1007/3-540-44750-4_34](https://doi.org/10.1007/3-540-44750-4_34). Shor's paper [1] treats numbers modulo *p* and other finite fields. Boneh and Lipton extend the method to other groups, including elliptic curves. A circuit for elliptic curves: John Proos and Christof Zalka, "Shor's Discrete Logarithm Quantum Algorithm for Elliptic Curves", 2003. [arXiv:quant-ph/0301141](https://arxiv.org/abs/quant-ph/0301141).
17. Sanjeev Arora and Boaz Barak, *Computational Complexity: A Modern Approach*, Cambridge University Press, 2009, Chapter 10.
18. Shival Dasu, Matthew DeCross, Andrew Y. Guo, and others, "Computing with Many Encoded Logical Qubits beyond Break-Even", February 2026. [arXiv:2602.22211](https://arxiv.org/abs/2602.22211). A preprint. We read the summary.
