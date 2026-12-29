# Chapter 41. Quantum states and circuits

Toss a fair coin, and toss it again. The first toss does not matter: the second result is 0 or 1 with probability 1/2. More tosses never make the result *more* certain.

Now do an experiment with light. Send one particle of light, a *photon*, to a mirror that lets half of the light pass. Behind it, a detector finds the photon on one of two paths, each time at random. It looks like a coin. Next, let the two paths meet in a second mirror of the same kind. If each mirror were a coin, the result would be random again. But with paths of the right length, the photon *always* leaves on the same side. In 1986, Philippe Grangier, Gérard Roger, and Alain Aspect showed this with single photons [1].

So nature has something like coins that can *cancel* each other. In this chapter, we make a model of computation from it. We will use very little physics: two rules on one page. What follows is mathematics about vectors, and you can check all of it with a simulator that you write yourself.

By the end of the chapter you should be able to:

- calculate what a small quantum circuit does, and with which probabilities;
- explain why a quantum state cannot be copied, and why helpers must be cleaned;
- prove that quantum computers solve no problem that an ordinary computer cannot solve with enough time;
- find a secret with exponentially fewer questions than any ordinary program;
- say what "all answers at the same time" gets wrong.

You need Chapters 27, 28, and 30. One theorem uses the class PSPACE of Chapter 25, and the text mentions results of Chapters 20, 26, and 38.

## 41.1 Numbers that can cancel

A program with coins has, at each moment, a list of probabilities: one for each possible content of its memory. A step changes the list. For one bit and a fair toss, the new probability of 0 is ½ times the old one of 0, plus ½ times the old one of 1.

A quantum computer has such a list, too. But its numbers, the **amplitudes**, may be negative. Figure 41.1 compares the coin with a step named *H*.

<figure>
<img src="../figures/fig41-1.svg" width="680" alt="Left: a coin that is tossed twice, with probabilities. Right: the gate H twice, with positive and negative numbers. On the right, the two ways to 1 cancel.">
<figcaption><b>Figure 41.1</b> Multiply along a way, and add over the ways. Two tosses give ½ for each result. With the gate <i>H</i>, one arrow has a minus sign. The two ways to 0 add up, and the two ways to 1 cancel. (0.71 stands for 1/√2 ≈ 0.7071.)</figcaption>
</figure>

One calls this **interference**. The number 0.71 cannot be a probability, because two of them would have the sum 1.42. The rule is: *square it*. (1/√2)² = ½. So after one *H*, a measurement gives 0 or 1 like a coin. After two, it gives 0 for certain, as in the experiment with the photon.

**Complex numbers.** Negative numbers would be enough for a part of the theory. But the general rules use complex numbers, and we need only a little about them. A **complex number** is a pair of real numbers, written as *a* + *b*i. Think of it as a point, or as an arrow, in a plane. One adds two of them part by part. One multiplies them like polynomials in i, with the rule i² = −1. So (*a* + *b*i)(*c* + *d*i) = (*ac* − *bd*) + (*ad* + *bc*)i.

The **length** of *z* = *a* + *b*i is |*z*| = √(*a*² + *b*²). The **conjugate** of *z* is $`\bar z`$ = *a* − *b*i. It is the mirror image. Then $`\bar z z`$ = |*z*|². A number with length 1 is a turn: to multiply by it means to turn the plane by its angle. If you multiply two numbers, the lengths are multiplied and the angles are added.

<figure>
<img src="../figures/fig41-2.svg" width="680" alt="The plane of complex numbers. The eight powers of omega lie on the circle with radius 1, 45 degrees apart.">
<figcaption><b>Figure 41.2</b> The only complex numbers that we need in most of this chapter. ω (omega) is a turn by 45°. Eight such turns are a full circle, so ω⁸ = 1.</figcaption>
</figure>

**States.** A **qubit** is a thing that gives 0 or 1 when it is measured: a photon on two paths, or a single atom with two energies. A memory of *n* qubits gives a word of *n* bits. One writes |*x*⟩ for the state in which the word is *x* for certain, for example |011⟩. The general state is a **superposition**, a sum of such states with amplitudes, like this one:

```math
0.6\,|00\rangle + 0.48\,|01\rangle - 0.64\,|10\rangle .
```

<div class="thm" id="thm-41-1" data-status="definition" data-uses="27.1">

**Definition 41.1 (state, measurement).** A **state** of *n* qubits is a list of $`2^n`$ complex numbers $`a_x`$, one for each word *x* with *n* bits, such that the sum of all |$`a_x`$|² is 1. The number $`a_x`$ is the **amplitude** of *x*. We write the state as $`\sum_x a_x |x\rangle`$.

To **measure** one qubit means:

- The result is *b* with the probability $`p_b`$, the sum of |$`a_x`$|² over all words *x* that have the bit *b* at this place.
- Afterward, the state is changed: the amplitudes of all other words become 0, and the rest is divided by $`\sqrt{p_b}`$.

</div>

In the example, 0.36 + 0.2304 + 0.4096 = 1. If you measure the first qubit, you see 1 with probability 0.41. Then the state is −|10⟩, and the second qubit is 0 for certain. If you see 0, the state becomes (0.6 |00⟩ + 0.48 |01⟩)/0.768. So the second qubit is still open.

If you measure all qubits, one after the other, you see the word *x* with probability |$`a_x`$|², in any order of the qubits. You see *one* word, and all other amplitudes are lost. Nobody can read the list. It exists on paper, and in the memory of a simulator. This is the first thing that popular descriptions get wrong.

**Two registers together.** Let one group of qubits have the state $`\sum_x a_x|x\rangle`$ and another one $`\sum_y b_y|y\rangle`$, with nothing in common. Then the state of all together is $`\sum_{x,y} a_xb_y|xy\rangle`$. This is the rule for independent probabilities, used for amplitudes. But most states of two qubits are not of this kind. For example, take

```math
\tfrac{1}{\sqrt2}|00\rangle + \tfrac{1}{\sqrt2}|11\rangle .
```

If it were a product, $`a_0b_1`$ = 0 and $`a_1b_0`$ = 0. So one of the four numbers $`a_0`$, $`b_1`$ is 0, and one of $`a_1`$, $`b_0`$. Then $`a_0b_0`$ or $`a_1b_1`$ would be 0, too, but both are 0.71. One says that the two qubits are **entangled**. Each one alone behaves like a coin, and both always give the same result.

### Check yourself

1. The state is ½ |00⟩ + ½ |01⟩ + ½ |10⟩ − ½ |11⟩. What is the probability that both bits are 1? What if the minus sign were a plus?
2. Calculate (1 + i)², and find it in the plane.
3. *Find the mistake.* "In Figure 41.1, somebody measures the qubit between the two gates *H*, but does not tell us the result. We did not learn anything. So the final result is still 0 for certain."

<details><summary>Answers</summary>

1. |−½|² = ¼ in both cases. One measurement cannot see the sign. A gate before the measurement can.
2. 1 + 2i + i² = 2i. The number 1 + i has the length √2 and the angle 45°. The square has the length 2 and the angle 90°.
3. The measurement changes the state, no matter who looks at the result. Afterward it is |0⟩ or |1⟩. The second *H* then gives 0 or 1 with probability ½ each. The two ways can only cancel if nothing in the world remembers which way it was.

</details>

## 41.2 Gates

What may happen to a state between two measurements? The second rule of nature is short: the change is *linear*, and the sum of the squares stays 1.

The **length** of a list *a* is |*a*| = $`\sqrt{\sum_x |a_x|^2}`$. Linear means: if *U* changes *a* to *Ua* and *b* to *Ub*, then it changes *ca* + *db* to *cUa* + *dUb*, for all complex numbers *c* and *d*. So it is enough to know what *U* does with each |*x*⟩.

<div class="thm" id="thm-41-2" data-status="definition" data-uses="41.1">

**Definition 41.2 (gate, quantum circuit).** A linear map *U* from lists of $`2^k`$ complex numbers to such lists is a **gate** for *k* qubits if |*Ua*| = |*a*| for every list *a*. (The usual name is **unitary** map.)

A gate for *k* qubits can be used on *k* chosen qubits of a larger state. Then it works separately on each group of $`2^k`$ words that are equal in all other qubits.

A **quantum circuit** is a list of gates with their places. In this book, we name five gates:

- *X*: |0⟩ → |1⟩, |1⟩ → |0⟩.
- *H*: |0⟩ → (|0⟩ + |1⟩)/√2, |1⟩ → (|0⟩ − |1⟩)/√2.
- *T*: |0⟩ → |0⟩, |1⟩ → ω|1⟩.
- *CNOT*: |*c*, *t*⟩ → |*c*, *t* + *c*⟩. It flips the target *t* if the control *c* is 1.
- *Toffoli*: |*c*, *d*, *t*⟩ → |*c*, *d*, *t* + *cd*⟩. It flips *t* if both controls are 1.

If nothing else is said, a circuit consists of these five.

Here and in the rest of the chapter, sums of bits are modulo 2.

</div>

*X*, *CNOT*, and *Toffoli* only move amplitudes to other places. *T* turns some amplitudes and does not change their length. For *H*, the new pair is (*a* + *b*)/√2, (*a* − *b*)/√2, and |*a* + *b*|² + |*a* − *b*|² = 2|*a*|² + 2|*b*|². So all five are gates. On a larger state, each group keeps its length, so the whole state does, too.

One often writes a gate as a table of numbers, a **matrix**. The first column is what |0⟩ becomes, and the second column is what |1⟩ becomes:

```math
H = \frac{1}{\sqrt2}\begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix}, \qquad T = \begin{pmatrix} 1 & 0 \\ 0 & \omega \end{pmatrix}.
```

The first row then says how to calculate the new amplitude of 0: multiply its entries with the old amplitudes, and add. For *H*, this is (*a* + *b*)/√2.

<figure>
<img src="../figures/fig41-3.svg" width="680" alt="A state of three qubits as eight bars, before and after the gate H on the middle qubit. The gate combines four pairs of words that differ only in the middle bit.">
<figcaption>

<b>Figure 41.3</b> One gate <i>H</i> on the middle qubit of three. It changes all eight amplitudes, but only within four pairs. For the colored pair, (0.60 + 0.60)/√2 = 0.85 and (0.60 − 0.60)/√2 = 0. A simulator does exactly this work: $`2^n`$ numbers for each gate.

</figcaption>
</figure>

<figure>
<img src="../figures/fig41-4.svg" width="680" alt="A circuit with two qubits: H on the first qubit, and then a CNOT. Below, the state at three times.">
<figcaption><b>Figure 41.4</b> A circuit is read from left to right. Each line is a qubit. The dot is the control of the CNOT, and the circle is its target. Two gates make an entangled pair.</figcaption>
</figure>

Which maps keep all lengths? There is a simple test. For two lists, let ⟨*a*, *b*⟩ be the sum of all $`\bar a_x b_x`$. So ⟨*a*, *a*⟩ = |*a*|².

<div class="thm" id="thm-41-3" data-status="proved" data-uses="27.10 41.2">

**Theorem 41.3 (gates).** Let *U* be a linear map from lists of *N* complex numbers to such lists. Let $`u_x`$ = *U*|*x*⟩.

(a) *U* keeps all lengths if and only if |$`u_x`$| = 1 for each *x*, and ⟨$`u_x`$, $`u_y`$⟩ = 0 for all *x* ≠ *y*.

(b) Each gate can be undone: there is a gate *V* with *VUa* = *a* for each list *a*.

</div>
<div class="proof">

1. *(a), first direction.* Let *U* keep all lengths. Then |$`u_x`$| = 1, because |*x*⟩ has the length 1.
2. For any two lists, |*a* + *b*|² = |*a*|² + |*b*|² + ⟨*a*, *b*⟩ + ⟨*b*, *a*⟩. The last two terms are conjugates of each other, so their sum is twice the real part of ⟨*a*, *b*⟩.
3. Use step 2 for *a* = |*x*⟩ and *b* = |*y*⟩, and for $`u_x`$ and $`u_y`$. All lengths are the same, so the real parts are the same, too: the real part of ⟨$`u_x`$, $`u_y`$⟩ is 0. Use it again with i|*y*⟩ instead of |*y*⟩. Because ⟨$`u_x`$, i$`u_y`$⟩ = i⟨$`u_x`$, $`u_y`$⟩, the other part is also 0.
4. *(a), second direction.* Let the $`u_x`$ have the two properties. For *a* = $`\sum_x a_x|x\rangle`$, linearity gives *Ua* = $`\sum_x a_xu_x`$. So |*Ua*|² = $`\sum_{x,y}\bar a_xa_y\langle u_x, u_y\rangle`$ = $`\sum_x |a_x|^2`$ = |*a*|².
5. *(b)* Let *V* be the linear map that makes from *b* the list with the entries ⟨$`u_x`$, *b*⟩. By (a), *V*$`u_y`$ is the list with 1 at the place *y* and 0 elsewhere, so *VU*|*y*⟩ = |*y*⟩. By linearity, *VUa* = *a* for each *a*. (As a matrix, *V* is the mirror image of *U*, with rows and columns exchanged, and with conjugate entries.)
6. *V* keeps lengths, too. *U* maps different lists to different lists, because it has the inverse *V*. A linear map of this kind from *N* numbers to *N* numbers reaches every list (Theorem 27.10, whose proof works for complex numbers as well). So each *b* is some *Ua*, and |*Vb*| = |*VUa*| = |*a*| = |*Ua*| = |*b*|.

</div>

Part (b) has a surprising consequence: a quantum circuit *never forgets*. "Set this qubit to 0" is not a gate, because it maps |0⟩ and |1⟩ to the same state. Only a measurement throws information away.

There is a second thing that a circuit cannot do. In 1982, William Wootters and Wojciech Zurek, and independently Dennis Dieks, noticed it [2, 3].

<div class="thm" id="thm-41-4" data-status="proved" data-uses="41.1 41.2">

**Theorem 41.4 (no copies).** There is no quantum circuit that starts with a qubit in an unknown state *ψ* and with other qubits that are 0, and that ends with two qubits that both have the state *ψ*, for each *ψ*. This holds even if other qubits may end in any state.

</div>
<div class="proof">

1. Suppose that *U* does this. For |0⟩ it gives |00⟩ times some state $`g_0`$ of the other qubits, and for |1⟩ it gives |11⟩ times some state $`g_1`$.
2. *U* is linear. So for *ψ* = (|0⟩ + |1⟩)/√2, it gives (|00⟩$`g_0`$ + |11⟩$`g_1`$)/√2.
3. Measure the first two qubits of this state. The result 01 has the probability 0.
4. But two independent qubits with the state *ψ* give 01 with the probability ½ × ½ = ¼. So the result of *U* does not consist of two copies.

</div>

A CNOT with the target 0 copies the *bits* 0 and 1. For ψ it makes the entangled pair of Figure 41.4 instead. So you cannot make 1,000 copies of the state before you measure, to find out the amplitudes. You must run the whole circuit 1,000 times.

**Is five enough?** There are infinitely many gates, already for one qubit: turns by any angle. Our five are only a selection. But they are enough in the following sense.

<div class="thm" id="thm-41-5" data-status="cited" data-uses="41.2">

**Theorem 41.5 (five gates are enough; Solovay and Kitaev).** For each *k*, there is a constant *c* such that the following holds for each gate *U* for *k* qubits and each *ε* < 1/2. A circuit with at most *c* × (log(1/*ε*))⁴ of our five gates, on the *k* qubits and at most one helper qubit, gives for each state a result that differs from the one of *U* by a list of length at most *ε* (up to a common factor of length 1). (For one qubit, a proof is in Appendix 3 of [4]. For more, see its Section 4.5.)

</div>

The proof also gives a fast method to *find* the circuit. So a computer with other gates is not essentially stronger, if there are finitely many of them, and if a program can calculate their numbers quickly to many digits. (This condition is needed. The digits of an angle could contain the answers to the halting problem.) The errors only add up: with *m* gates, let each error be 1/(100*m*).

### Check yourself

1. Write the lists for *HX*|0⟩ and *XH*|0⟩ (the gate next to the state is used first). Are they equal?
2. Which are gates? (a) |0⟩ → |0⟩, |1⟩ → −|1⟩. (b) |0⟩ → |0⟩, |1⟩ → (|0⟩ + |1⟩)/√2. (c) The swap |*x*, *y*⟩ → |*y*, *x*⟩.
3. How do you undo the circuit "*H* on qubit 1, then *T* on qubit 1, then CNOT"? You have only the five gates.

<details><summary>Answers</summary>

1. *HX*|0⟩ = *H*|1⟩ = (|0⟩ − |1⟩)/√2. *XH*|0⟩ = (|1⟩ + |0⟩)/√2. They are different: the order of the gates matters.
2. (a) Yes. It is *T* used four times, because ω⁴ = −1. (b) No. Both lists have the length 1, but ⟨$`u_0`$, $`u_1`$⟩ = 1/√2. (c) Yes, it only moves amplitudes. (Three CNOTs do it.)
3. Go backward: CNOT, then the inverse of *T*, then *H*. CNOT and *H* are their own inverses. The inverse of *T* is *T* used seven times.

</details>

## 41.3 Ordinary programs as quantum circuits

A quantum circuit cannot forget. But "and" forgets: from *x* and *y* = 0, you cannot find *x*. Can a quantum computer do what every small processor can do?

Yes, with helpers. The Toffoli gate with the target 0 writes *x* and *y* into the target, and keeps *x* and *y*. But a long calculation then leaves many helpers behind, filled with results in between. This is *garbage*, and here garbage is dangerous. It remembers the way, so that two ways to the same result cannot cancel any more (question 3 of Section 41.1). In 1973, Charles Bennett found the solution, for ordinary computers that never forget [5]: *calculate, copy the result, and calculate backward*.

<figure>
<img src="../figures/fig41-5.svg" width="680" alt="A circuit for x1 and x2 and x3. Two Toffoli gates calculate, a CNOT copies the result, and the same two Toffoli gates in reverse order clean the helpers.">
<figcaption><b>Figure 41.5</b> The product of three bits. The first two gates put it into the lowest helper. The CNOT adds it to <i>y</i>. The last two gates bring the helpers back to 0.</figcaption>
</figure>

<div class="thm" id="thm-41-6" data-status="proved" data-uses="30.1 41.2">

**Theorem 41.6 (Bennett).** Let a circuit with *s* gates "and", "or", "not", and "different" calculate a function *f* from *n* bits to *m* bits. Then there is a quantum circuit with at most 12*s* + *m* gates *X*, CNOT, and Toffoli that does the following with *s* helpers, for all words *x* and *y*:

```math
|x, 0^s, y\rangle \to |x, 0^s, y + f(x)\rangle .
```

</div>
<div class="proof">

1. *Calculate.* Give each gate of the circuit its own helper, which is 0. Go through the gates in their order, and write the value of each gate into its helper. The inputs of the gate are qubits that already have their final values.
2. For "and", use a Toffoli gate. For "different", use two CNOTs. For "not", use a CNOT and an *X* on the helper. For "or", use *X* on both inputs, a Toffoli, *X* on both inputs again, and *X* on the helper, because *a* or *b* = not (not *a* and not *b*). If both inputs of "and" or "or" are the same signal, one CNOT is enough. So each gate needs at most 6 steps.
3. *Copy.* For each of the *m* output signals, use a CNOT from its qubit to the bit of *y*. Now *y* has become *y* + *f*(*x*).
4. *Clean up.* Use all gates of step 1 again, in reverse order. Each gate *X*, CNOT, and Toffoli is its own inverse. The bits of *y* are not touched. So all helpers become 0 again, and *x* is as before.
5. The number of gates is at most 6*s* + *m* + 6*s*.

</div>

By linearity, this circuit also works for a superposition. If the start is $`\sum_x a_x|x, 0, 0\rangle`$, the result is $`\sum_x a_x|x, 0, f(x)\rangle`$. One calls this "to calculate *f* for all *x* at the same time". But remember what you can see of it: one measurement gives one pair (*x*, *f*(*x*)) for a random *x*. You can have this more cheaply. All the art is in what comes *between* the calculation and the measurement.

Now we can define the class of problems that quantum computers solve fast.

<div class="thm" id="thm-41-7" data-status="definition" data-uses="19.7 41.2">

**Definition 41.7 (BQP).** A language *L* over {0, 1} is in **BQP** if there is an ordinary program without coins that writes, for *n* signs 1, a quantum circuit $`C_n`$ of our five gates in polynomial time, with this property. Start $`C_n`$ with a word *w* with *n* bits and with helpers 0, and measure its first qubit at the end.

- If *w* is in *L*, the result is 1 with a probability of at least 2/3.
- If *w* is not in *L*, the result is 1 with a probability of at most 1/3.

</div>

The letters stand for *bounded-error quantum polynomial time*. Ethan Bernstein and Umesh Vazirani defined the class in 1993 [6]. As in Chapter 28, the numbers 1/3 and 2/3 are not important. First copy the word *w* with CNOTs. (This is allowed: *w* is a word, not an unknown state.) Then run *k* copies of the circuit next to each other, on different qubits, and calculate the majority of the *k* results with Theorem 41.6. The results are independent. So by Theorem 27.5, the error becomes exponentially small.

You may also measure in the middle of a circuit. It does not help: question 5 of the quiz replaces each measurement by a CNOT.

### Check yourself

1. How many gates does the method of Theorem 41.6 need for the "and" of *n* bits? How many helpers?
2. After step 3 of the proof, somebody saves time and leaves out step 4. For which use is this harmless?
3. Why does the program in Definition 41.7 get only the length of *w*, and not *w*?

<details><summary>Answers</summary>

1. The circuit has *n* − 1 "and" gates. Each needs one Toffoli. So it is 2(*n* − 1) + 1 gates and *n* − 1 helpers.
2. If one measures immediately afterward. The probabilities of the results are the same. It is harmful if more gates follow that should make ways cancel.
3. It is only a convention. A program that sees *w* could write a circuit for this one word, and the class would be the same. The idea: by Theorem 41.6, $`C_n`$ can itself calculate the list of gates for *w*, and then carry it out, with gates that are switched on and off by the bits of this list. (We leave out how to build a switched *H* and a switched *T*.)

</details>

## 41.4 The price of a simulation

You can simulate *n* qubits with a list of $`2^n`$ numbers. Your lab does this. With 16 bytes for each amplitude, 30 qubits need 16 gigabytes, and each further qubit doubles it. 50 qubits need 16 million gigabytes.

So everything that a quantum computer can do, an ordinary computer can do, too, slowly. In particular, *quantum computers do not decide the halting problem*. The Church–Turing thesis of Chapter 12 is not touched. What is in question is only its fast version: is everything that nature computes fast in P or BPP?

The list needs exponential memory. Is this necessary? Surprisingly, no. Look again at Figure 41.1: multiply along each way, and add over the ways. One can do this one way after the other.

<figure>
<img src="../figures/fig41-6.svg" width="680" alt="The circuit H, T, H, T, H on one qubit, from 0 to 0. There are four ways, with four arrows. Their sum is the amplitude.">
<figcaption><b>Figure 41.6</b> Five gates, three of them <i>H</i>. The last <i>H</i> must end in 0, so there are 2 × 2 ways, named by the bit after each <i>H</i>. Each way is a power of ω: a factor ω for each <i>T</i> that sees a 1, and a factor −1 = ω⁴ for each <i>H</i> from 1 to 1. The arrows are added.</figcaption>
</figure>

<div class="thm" id="thm-41-8" data-status="proved" data-uses="25.1 27.1 28.1 30.5 41.6 41.7">

**Theorem 41.8 (Bernstein and Vazirani).** BPP ⊆ BQP ⊆ PSPACE.

</div>
<div class="proof">

*Idea.* For the first part, use gates *H* as coins. For the second part, the probability is a sum with exponentially many terms. Each term is easy to calculate, and we need to keep only eight counters.

1. *BPP ⊆ BQP.* Let *L* be in BPP, with *R* and *p* as in Definition 28.1. By the proof of Theorem 30.5(a), an ordinary program writes in polynomial time a circuit that decides from *w* and *r* whether *w*#*r* is in *R*. (The proof builds the circuit from many copies of one small constant circuit.) Its gates can be made from "and", "or", and "not".
2. The quantum circuit starts with *w*, *p* = *p*(*n*) qubits for *r*, helpers, and one qubit for the result, all 0. First, use *H* on each qubit of *r*. This gives $`2^{-p/2}\sum_r |w, r, 0, 0\rangle`$. Then use the circuit of Theorem 41.6.
3. The state is now $`2^{-p/2}\sum_r |w, r, 0, R(w, r)\rangle`$, where *R*(*w*, *r*) is 1 if *w*#*r* is in *R*, and otherwise 0. The probability to measure 1 in the last qubit is the number of accepting *r*, divided by $`2^p`$. This is the probability of Definition 28.1. (Use three CNOTs to move this qubit to the first place.)
4. *BQP ⊆ PSPACE.* Let *L* be in BQP. Given *w*, write the circuit $`C_n`$. Let *h* be the number of its gates *H*. A **way** is a choice of *h* bits $`c_1, \dots, c_h`$: they are the values of the qubit after each *H*. Start with *w* and helpers 0, and go through the gates with *one* word: *X*, CNOT, and Toffoli change the word, *T* does not change it, and the *j*-th *H* writes $`c_j`$ into its qubit.
5. During this, count: add 1 for each *T* whose qubit is 1, and add 4 for each *H* whose qubit was 1 and becomes 1. Let *k*(*c*) be the sum modulo 8, and let *e*(*c*) be the word at the end.
6. *Claim:* the amplitude of each word *y* at the end is $`2^{-h/2}`$ times the sum of $`\omega^{k(c)}`$ over all ways *c* with *e*(*c*) = *y*. We show this for the first *j* gates of the circuit, for *j* = 0, 1, 2, ..., where *h* counts only the gates *H* among them. For *j* = 0, there is one way. If it holds before a gate, it holds after the gate, by linearity: *H* makes two ways from each one, with the factor 1/√2, and with the sign −1 = ω⁴ exactly for "1 becomes 1". *T* multiplies by ω exactly if the qubit is 1. The other three gates only change the word.
7. Let *P* be the probability that the first qubit is 1 at the end. For a list of numbers, |$`z_1 + \dots + z_q`$|² is the sum of all $`\bar z_i z_j`$. The conjugate of $`\omega^k`$ is $`\omega^{-k}`$. So
    
    $$P = 2^{-h}\sum_{c, c'} \omega^{k(c') - k(c)} = 2^{-h}\sum_{j=0}^{7} N_j\thinspace  \omega^j ,$$

    where the first sum is over all pairs of ways that end in the same word with first bit 1, and $`N_j`$ is the number of such pairs with *k*(*c*′) − *k*(*c*) = *j* modulo 8.

8. A program with polynomial space can go through all pairs (*c*, *c*′), one after the other, follow both ways, and count. The eight counters are at most $`2^{2h}`$, so they have at most 2*h* + 1 bits each.
9. *P* is a real number. The real parts of 1, ω, ω², ..., ω⁷ are 1, 1/√2, 0, −1/√2, −1, −1/√2, 0, 1/√2. So $`P = 2^{-h}(A + B/\sqrt2)`$ with the whole numbers *A* = $`N_0 - N_4`$ and *B* = $`N_1 + N_7 - N_3 - N_5`$.
10. The program must find out whether *P* > 1/2. This means *B*/√2 > *D* with the whole number *D* = $`2^{h-1} - A`$ (for *h* = 0, compare *A* with 1/2 directly). If *B* ≥ 0 and *D* < 0, the answer is yes. If *B* ≤ 0 and *D* ≥ 0, it is no. If both are positive, or *D* = 0 < *B*, it is yes if and only if *B*² > 2*D*². If both are negative, it is yes if and only if *B*² < 2*D*². So it decides *L* without any rounding.

</div>

This proof has a famous spirit. Richard Feynman described quantum physics as a sum over all ways, long before there were quantum computers.

Where is BQP exactly? Figure 41.7 shows what is known. It would be a great surprise to find a proof that BQP ≠ BPP soon. By Theorem 41.8, it would show P ≠ PSPACE.

<figure>
<img src="../figures/fig41-10.svg" width="680" alt="What is known about the class BQP. It contains BPP and is contained in PSPACE. Nothing is known about its relation to NP.">
<figcaption><b>Figure 41.7</b> The classes in the picture may be equal or different: no proof separates any two of them. Factoring (as a yes-no question) is in NP and in BQP, and nobody knows a fast ordinary program for it. For NP-complete problems such as SAT, nobody knows a fast quantum program.</figcaption>
</figure>

**What about NP?** The sentence "a quantum computer tries all answers at the same time" suggests that it solves SAT. Look at what really happens. After the calculation, the state is $`2^{-n/2}\sum_x |x, R(x)\rangle`$. If one of the $`2^n`$ assignments is good, you see it with probability $`2^{-n}`$. Guessing is as good. To do better, the wrong answers must cancel. Chapter 42 shows how far one gets if one knows nothing about *R*: from $`2^n`$ to about $`2^{n/2}`$ steps, and no further. To do *exponentially* better, one needs a *structure* that gives opposite signs to the wrong answers. For SAT, nobody knows one. In the other direction, Ran Raz and Avishay Tal showed in 2018 that in a world with a suitable oracle (Chapter 26), BQP is not even inside the polynomial hierarchy [7].

### Check yourself

1. A circuit has 60 qubits, 5,000 gates, and 20 of them are *H*. Which of the two simulations would you use? What if it has 25 qubits and 5,000 gates *H*?
2. In step 7, why do we count *pairs* of ways?
3. The proof gives time about $`2^{2h}`$. Can you get one amplitude with time about $`2^h`$?

<details><summary>Answers</summary>

1. For 60 qubits, the list is impossible, but $`2^{20}`$ ways are easy. (Go through them once, and keep a table of the end words with their sums. All $`2^{40}`$ pairs would take much longer.) For 25 qubits, the list has 32 million entries (half a gigabyte), and $`2^{5000}`$ ways are impossible.
2. The probability is the *square* of a sum. The square of a sum is a sum over pairs. If one adds the squares instead, one gets the result of ordinary coins, without any cancelling.
3. Yes: go once through all ways, and add up those that end in *y*. Your lab does this in Part 6. The pairs are only needed because the last measurement looks at one qubit, and there may be exponentially many words *y*.

</details>

## 41.5 One question is enough

Now let us see the cancelling at work. The first example is a toy: a guessing game with a secret word. It shows the pattern that later breaks codes.

The game: somebody has a function *f* from *n* bits to *m* bits. You may ask questions, and you want to learn a secret about *f*. An ordinary program sends *x* and gets *f*(*x*). For the quantum program, a **question** is one use of the map

```math
|x, y\rangle \to |x, y + f(x)\rangle .
```

Is this fair? Yes. If somebody can calculate *f* with a circuit, then by Theorem 41.6, they can also do this, for about 12 times the price. We count only the questions.

First we need a formula for many gates *H* in a row. For two words with *n* bits, *x* · *y* is the sum of all $`x_iy_i`$ modulo 2, as in Chapter 27.

<div class="thm" id="thm-41-9" data-status="proved" data-uses="41.2">

**Theorem 41.9 (*H* on each qubit).** If one uses *H* on each of *n* qubits, |*x*⟩ becomes

```math
2^{-n/2}\sum_{y} (-1)^{x \cdot y}\,|y\rangle ,
```

where the sum is over all words *y* with *n* bits.

</div>
<div class="proof">

1. For one qubit, *H*|*b*⟩ = (|0⟩ + (−1)$`^b`$|1⟩)/√2. So the amplitude from *b* to *c* is (−1)$`^{bc}`$/√2.
2. For *n* qubits, there is exactly one way from *x* to *y*: the qubit number *i* goes from $`x_i`$ to $`y_i`$. Its amplitude is the product of all $`(-1)^{x_iy_i}/\sqrt2`$. This is $`2^{-n/2}(-1)^{x\cdot y}`$.

</div>

<div class="thm" id="thm-41-10" data-status="proved" data-uses="27.1 41.6 41.9">

**Theorem 41.10 (the hidden word; Bernstein and Vazirani).** Let *s* be a secret word with *n* bits, and *f*(*x*) = *s* · *x*.

(a) A quantum program finds *s* with one question, for certain.

(b) If *s* is chosen uniformly, each ordinary program that asks at most *q* questions finds *s* with a probability of at most $`2^{q-n}`$, even if it tosses coins.

</div>
<div class="proof">

1. *(a)* Start with *n* qubits 0 and with the last qubit 1. Use *H* on all of them. By Theorem 41.9, the state is $`2^{-n/2}\sum_x |x\rangle`$ times (|0⟩ − |1⟩)/√2.
2. *The question moves the answer into the sign.* For a fixed *x*, it changes |*x*⟩(|0⟩ − |1⟩) to |*x*⟩(|*f*(*x*)⟩ − |1 + *f*(*x*)⟩). If *f*(*x*) = 0, nothing has changed. If *f*(*x*) = 1, the two terms are exchanged, and this is the same as the factor −1. So the result is $`(-1)^{f(x)}|x\rangle(|0\rangle - |1\rangle)`$.
3. So the first *n* qubits have the state $`2^{-n/2}\sum_x (-1)^{s\cdot x}|x\rangle`$. By Theorem 41.9, this is *exactly* the state that one gets from |*s*⟩ with *H* on each qubit.
4. *H* is its own inverse. So use *H* again on each of the *n* qubits. The state is |*s*⟩. Measure it.
5. *(b)* Fix the coins of the program. Then its behavior depends only on the answers. Each answer is one bit, so there are at most $`2^q`$ different runs, and at most $`2^q`$ different words that it can write at the end.
6. *s* is uniform among $`2^n`$ words. So it is one of these $`2^q`$ with a probability of at most $`2^q/2^n`$. This holds for all fixed coins, so also for random ones.

</div>

<figure>
<img src="../figures/fig41-7.svg" width="680" alt="The hidden word 101. Before the question, all eight bars are equal. The question turns half of them around. After the gates H, only the bar of 101 is left.">
<figcaption><b>Figure 41.8</b> The secret 101. The bars are the amplitudes of the eight words. The single question changes only signs. If you measured now, you would see a random word. The last three gates let all words cancel except one.</figcaption>
</figure>

An ordinary program needs *n* questions (ask for 10...0, then 010...0, and so on). So we saved a factor *n*. It is a small victory. In 1994, Daniel Simon found a problem where the difference is exponential [8].

**Simon's problem.** *f* is a function from *n* bits to *n* bits. There is a secret word *s* ≠ 0 such that for all *x* ≠ *y*: *f*(*x*) = *f*(*y*) if and only if *y* = *x* + *s*. So *f* takes each of its values exactly twice, and the two places always differ by the same *s*. Find *s*.

How would you do it with an ordinary program? Ask for many values until you see one twice. Then you have *s*. As in the birthday problem (Chapter 27), this needs about $`2^{n/2}`$ questions.

<div class="thm" id="thm-41-11" data-status="proved" data-uses="27.10 27.11 41.9">

**Theorem 41.11 (Simon).** For each *k* ≥ 0, a quantum program with *n* + *k* questions and a polynomial number of other steps finds *s* with a probability of at least $`1 - 2^{-(k+1)}`$.

</div>
<div class="proof">

1. *One round.* Start with 2*n* qubits 0. Use *H* on each of the first *n* qubits, and ask one question. The state is $`2^{-n/2}\sum_x|x, f(x)\rangle`$.
2. Measure the last *n* qubits. One sees some value *z*, and exactly two words have this value: some $`x_0`$ and $`x_0 + s`$. So the first *n* qubits have the state $`(|x_0\rangle + |x_0 + s\rangle)/\sqrt2`$.
3. If we measured now, we would see one of the two words. This tells us nothing, because $`x_0`$ is random. Instead, use *H* on each of the *n* qubits. By Theorem 41.9 and linearity, the amplitude of a word *y* is

    $$2^{-(n+1)/2}\left((-1)^{x_0\cdot y} + (-1)^{(x_0+s)\cdot y}\right) = 2^{-(n+1)/2}\thinspace (-1)^{x_0\cdot y}\left(1 + (-1)^{s\cdot y}\right).$$

4. If *s* · *y* = 1, this is 0. If *s* · *y* = 0, it is ±2 × $`2^{-(n+1)/2}`$, and the probability is $`2^{1-n}`$. So the result is a uniform word among all *y* with *s* · *y* = 0. The random $`x_0`$ is only in the sign, and the sign disappears.
5. *All rounds.* Do *n* + *k* rounds, each with one question. This gives equations $`y_i`$ · *t* = 0 with the solution *t* = *s*. If 0 and *s* are the only solutions, elimination finds *s* (Theorem 27.10).
6. *The chance of failure.* Let *t* be a word with *t* ≠ 0 and *t* ≠ *s*. Then *s* and *t* are linearly independent. By Theorem 27.11(b), for a uniform word *y*, the pair (*s* · *y*, *t* · *y*) takes all four values equally often. So among the *y* with *s* · *y* = 0, exactly half have *t* · *y* = 0. The probability that *t* fits all *n* + *k* equations is $`2^{-(n+k)}`$.
7. Because *s* · *y* = 0, the word *t* + *s* fits if and only if *t* fits. So the $`2^n - 2`$ words *t* come in $`2^{n-1} - 1`$ pairs. The probability that some pair fits is less than $`2^{n-1} \times 2^{-(n+k)} = 2^{-(k+1)}`$.

</div>

<figure>
<img src="../figures/fig41-8.svg" width="680" alt="Simon's problem with three bits and the secret 110. One question, and a measurement of the value, leave a pair of words. The gates H turn this pair into four possible results.">
<figcaption><b>Figure 41.9</b> One round for <i>n</i> = 3 and <i>s</i> = 110. The value 110 belongs to the two words 010 and 100. After the gates <i>H</i>, four words <i>y</i> are possible. Each of them says something about <i>s</i>: here, that its first two bits are equal.</figcaption>
</figure>

Now the other half: no ordinary program can do this.

<div class="thm" id="thm-41-12" data-status="proved" data-uses="27.2">

**Theorem 41.12 (ordinary programs need many questions).** Choose *s* ≠ 0 uniformly, and then choose *f* uniformly among all functions of Simon's problem with this *s*. Each ordinary program that asks *q* questions finds *s* with a probability of at most

```math
\frac{q(q-1)/2 + 1}{2^n - 1} .
```

</div>
<div class="proof">

*Idea.* As long as all answers are different, they are only random words. They say nothing about *s* except "none of the differences so far".

1. Fix the coins of the program. We may assume that it never asks the same question twice, and that it asks exactly *q* questions. (For *q* > $`2^n`$, the bound is larger than 1, and there is nothing to show.)
2. *Another way to choose f.* Choose *s* uniformly, and independently a random list $`v_1, v_2, \dots`$ of different words with *n* bits. Answer the questions like this: if the question is *x*, and *x* + *s* was asked before, repeat that answer. Otherwise, give the next word of the list. The answers have the same probabilities as with a uniform *f*, because a new pair {*x*, *x* + *s*} gets a uniform value among those that are not used yet.
3. *A run without s.* Give the program simply $`v_1, v_2, \dots, v_q`$ as answers. Let $`x_1, \dots, x_q`$ be its questions and *g* the word that it writes at the end. All this depends only on the list, not on *s*.
4. If *s* is not one of the sums $`x_i + x_j`$ with *i* < *j*, the real run is the same as the run of step 3: in no moment, *x* + *s* was asked before. Then the program is right only if *s* = *g*.
5. So the program can be right only if *s* is one of at most *q*(*q* − 1)/2 sums, or *s* = *g*. The word *s* is independent of the list and uniform among $`2^n - 1`$ words. This gives the bound, for each list and for all coins.

</div>

For *n* = 256, a program with $`2^{100}`$ questions is right with a probability of less than $`2^{-56}`$. The quantum program needs about 270 questions. Figure 41.10 shows smaller cases from our own experiment.

<figure>
<img src="../figures/fig41-9.svg" width="680" alt="Average number of questions to find the secret, for 4 to 20 bits. With an ordinary program, it doubles with every two more bits. The quantum method needs a little more than n.">
<figcaption><b>Figure 41.10</b> Average numbers from 2,000 random secrets for each <i>n</i>. The ordinary program asks for random places until a value repeats. For the quantum method, we counted the rounds until the equations have only one solution. Note the scale: each line is 10 times the line below.</figcaption>
</figure>

**What have we proved?** Not that BQP ≠ BPP. The theorem is about a *closed box*. If *f* is given as a program text, an ordinary program could read the text instead of asking, and we have no proof that this does not help. It is the same gap as with the oracles of Chapter 26. But the closed box is a good guide: where questions are expensive, look for a real problem of the same form. Peter Shor did this in the same year. He replaced "*x* and *x* + *s* have the same value" by "*x* and *x* + *r* have the same value", for ordinary addition. This breaks factoring, and it is the subject of the next chapter.

### Check yourself

1. In the proof of Theorem 41.10, the last qubit is never measured. What is its state at the end?
2. For *n* = 3, two rounds gave *y* = 011 and *y* = 110. What is *s*?
3. *Find the mistake.* "In step 2 of Theorem 41.11, we measured a pair $`x_0`$, $`x_0 + s`$. So we know both words, and *s* is their sum."

<details><summary>Answers</summary>

1. Still (|0⟩ − |1⟩)/√2. The question changed only the sign of the whole term. So one could use the qubit again for another question.
2. $`s_2 + s_3 = 0`$ and $`s_1 + s_2 = 0`$. So all three bits are equal, and *s* = 111.
3. The two words are in the *state*, but we cannot read a state. A measurement gives only one of them. If we start again, we get another pair with another $`x_0`$, and by Theorem 41.4, we cannot copy the state.

</details>

## From idea to use

**The idea.** In 1981, Richard Feynman said in a talk that simulating quantum physics on ordinary computers seems to need exponential effort, and asked whether a machine that is itself made from quantum parts could do it [9]. In 1985, David Deutsch defined a universal quantum computer and gave a first small example of an advantage [10]. Theorem 41.10 is from 1993, Simon's problem from 1994. His result inspired Shor, as Shor writes himself in his paper.

**Machines.** Real qubits make errors. Superconducting circuits, single atoms, and charged atoms in electric fields are the main candidates. A state cannot be copied, so for some years it looked as if errors could never be corrected. In 1995, Shor showed that one can spread *one* qubit over nine without copying it, and measure only where an error happened [11]. In 2022, a group at Google saw for the first time that such a code became a little *better* when they made it larger. In December 2024, the gain was clear: with each step, the error was about halved [12].

**Be careful with announcements.** They compare a quantum computer with the best ordinary method *that is known today*. In 2019, Google estimated that a sampling task of its 53 qubits would take 10,000 years on the largest computer. In 2022, three researchers made samples of the same quality in about 15 hours with 512 graphics processors [14].

The newest story is a good exercise in reading. On July 30, 2026, IBM and the University of Chicago announced a calculation with 70 protected qubits, 2,415 gates for two qubits, and 468 gates *T*. The quantum computer needed about 15 minutes, and the task was called infeasible for the leading ordinary methods [13]. On August 13, three researchers calculated the probabilities of all 2,051 published results of this circuit in 37 minutes, on 256 graphics processors [15]. They had not only bought more hardware. They had found a better order in which to add up the ways. In September, the new version of the first paper contained another circuit, with 64 qubits and 314 gates *T*, and a note about the simulation. (There is also a word to watch: the errors in this experiment are *detected*, and bad runs are thrown away. They are not corrected.)

This is no scandal. It is the normal way to find out where the border is, and by the time you read this, the border has moved again. The task itself, a random circuit, was chosen because it is hard to simulate, not because somebody needs the answers.

**Simulators.** The list of $`2^n`$ amplitudes is used every day: people test quantum programs on ordinary computers before they run them on a machine. The sum over ways and cleverer versions of it are the competitors in the announcements above. So Theorem 41.8 is, in a sense, the most used theorem of this chapter.

**What is not used.** Nobody needs the hidden word or Simon's problem in practice. There is one connection to security: in 2016, Marc Kaplan and others showed that Simon's method breaks several usual tags (Chapter 38), if the attacker may ask the machine with the key a question in *superposition* [16]. No real server answers such questions. The result is a warning for designers. As of December 2026, we know of no problem from daily practice that a quantum computer solves better than ordinary computers. The good candidates are the simulation of molecules and materials, as Feynman suggested, and the attack on codes in Chapter 42.

## Summary

- A state of *n* qubits is a list of $`2^n`$ complex amplitudes. A measurement gives a word with the probability |amplitude|², and destroys the rest.
- Gates are linear and keep the length. So a quantum circuit can always be undone, and it cannot copy an unknown state.
- Ordinary circuits become quantum circuits with a constant factor more gates: calculate, copy, clean up. Without cleaning, the garbage prevents interference.
- BPP ⊆ BQP ⊆ PSPACE. Quantum computers solve nothing that ordinary computers cannot solve with enough time.
- A question in superposition can put the answers into signs. Gates *H* then let the wrong words cancel. This finds a hidden word with one question, and Simon's secret with about *n* questions instead of about $`2^{n/2}`$.
- "All answers at the same time" is half of the truth. You see one of them. An algorithm must make the others cancel. For an exponential gain, this needs structure.

The standard textbook is by Nielsen and Chuang [4]. It has much more about physics, noise, error correction, and information. We left out mixed states (density matrices), teleportation, and the proof of Theorem 41.5. Arora and Barak treat quantum computers in their Chapter 10. Our proof of BQP ⊆ PSPACE uses exact numbers instead of rounding.

## Lab 41: A quantum computer in memory

**Goal.** Write a simulator for up to 20 qubits, run the two algorithms of Section 41.5 on it, and then calculate an amplitude for 60 qubits, where no list fits into any memory. **Time:** about 4 hours. You can stop after each part. **Files:** [lab-41.zip](https://leorium.com/toc/downloads/lab-41.zip). Unpack it, and open a terminal in its folder.

```bash
sh run.sh
```

C has complex numbers: `lab.h` includes `complex.h` and says which functions you need. In the lab, qubit 0 is the *lowest* bit of the number *x*.

**Part 1. Predictions (10 minutes).** Fill in `predict.h`.

**Part 2. Gates (60 minutes).** Write `gate`, `cnot`, and `toffoli`. Look at Figure 41.3 first. *Hint:* a pair must be read completely before you write one of its two numbers.

**Part 3. Measurement (30 minutes).** Write `chance` and `measure`.

**Part 4. The hidden word (40 minutes).** Write `hidden_word`. The function `ask` works on your state, and it counts. You have one question. In Parts 4 and 5, your program must *not read the array* after `ask`: a real quantum computer has no such array. Use only gates and `measure`.

**Part 5. Simon (60 minutes).** Write `simon`. After the quantum part, you need elimination modulo 2, or a search through all *s* (they have at most 8 bits).

**Part 6. Sixty qubits (40 minutes).** Write `amplitude` with the sum over ways of Theorem 41.8. *Hint:* go *backward* from the last gate, with a function that calls itself. Which words before the gate can lead to *y*? For all gates except *H*, there is only one.

**Questions to answer afterward.** (a) In Part 5, you may measure the *y* part before or after the last gates *H*, or never. Why does nothing change? (b) With 20 gates *H*, your `amplitude` goes through $`2^{20}`$ ways. In the test, 10 of these gates come first, before all others. Which ways could a cleverer program give up early? (c) Why is your simulator no proof that quantum computers are impossible to simulate?

<details><summary>Solution and answers (open after trying)</summary>

```c
void gate(amp *a, int n, int q, const amp g[2][2]) {
    const long size = 1L << n, bit = 1L << q;
    for (long x = 0; x < size; x++) if (!(x & bit)) {      /* each pair of words that differ only in qubit q */
        const amp zero = a[x], one = a[x | bit];
        a[x] = g[0][0] * zero + g[0][1] * one;
        a[x | bit] = g[1][0] * zero + g[1][1] * one;
    }
}
static void flip(amp *a, int n, long controls, int target) {
    const long size = 1L << n, bit = 1L << target;
    for (long x = 0; x < size; x++) if (!(x & bit) && (x & controls) == controls) {
        const amp zero = a[x];
        a[x] = a[x | bit]; a[x | bit] = zero;
    }
}
void cnot(amp *a, int n, int control, int target) { flip(a, n, 1L << control, target); }
void toffoli(amp *a, int n, int c1, int c2, int target) { flip(a, n, 1L << c1 | 1L << c2, target); }
```

```c
static double square(amp z) { return creal(z) * creal(z) + cimag(z) * cimag(z); }
double chance(const amp *a, int n, int q) {
    double p = 0;
    for (long x = 0; x < 1L << n; x++) if (x >> q & 1) p += square(a[x]);
    return p;
}
int measure(amp *a, int n, int q, double u) {
    const double p = chance(a, n, q);
    const int result = u < p;
    const double length = sqrt(result ? p : 1 - p);
    for (long x = 0; x < 1L << n; x++) a[x] = (x >> q & 1) == result ? a[x] / length : 0;
    return result;
}
```

```c
static void hadamard(amp *a, int n, int q) {
    const double r = sqrt(0.5);
    const amp H[2][2] = { { r, r }, { r, -r } };
    gate(a, n, q, H);
}
static amp *start(int n, long x) {
    amp *a = calloc(1UL << n, sizeof *a);
    if (!a) exit(1);
    a[x] = 1;
    return a;
}
int hidden_word(int n, Ask *ask) {
    amp *a = start(n + 1, 1L << n);                        /* x = 0...0, y = 1 */
    for (int q = 0; q <= n; q++) hadamard(a, n + 1, q);
    ask(a);
    int s = 0;
    for (int q = 0; q < n; q++) hadamard(a, n + 1, q);
    for (int q = 0; q < n; q++) s |= measure(a, n + 1, q, random_number()) << q;
    free(a);
    return s;
}
```

```c
int simon(int n, Ask *ask) {
    int row[20] = { 0 }, rank = 0;                         /* row[i]: an equation whose highest bit is i */
    for (int t = 0; t < n + 20 && rank < n - 1; t++) {
        amp *a = start(2 * n, 0);
        for (int q = 0; q < n; q++) hadamard(a, 2 * n, q);
        ask(a);
        for (int q = 0; q < n; q++) hadamard(a, 2 * n, q);
        int y = 0;
        for (int q = 0; q < n; q++) y |= measure(a, 2 * n, q, random_number()) << q;
        free(a);
        for (int i = n - 1; i >= 0 && y; i--) if (y >> i & 1) {
            if (row[i]) y ^= row[i];
            else { row[i] = y; rank++; y = 0; }
        }
    }
    for (int s = 1; s < 1 << n; s++) {                     /* the only s != 0 that fits to all equations */
        int fits = 1;
        for (int i = 0; i < n; i++) fits = fits && !__builtin_parity((unsigned)(s & row[i]));
        if (fits) return s;
    }
    return 1;
}
```

```c
amp amplitude(const Gate *g, int m, word x, word y) {
    if (m == 0) return x == y;
    const Gate z = g[m - 1];                               /* go backward: which words before the last gate lead to y? */
    const word t = 1ULL << z.t;
    if (z.kind == 'X') return amplitude(g, m - 1, x, y ^ t);
    if (z.kind == 'C') return amplitude(g, m - 1, x, y >> z.c1 & 1 ? y ^ t : y);
    if (z.kind == 'F') return amplitude(g, m - 1, x, y >> z.c1 & y >> z.c2 & 1 ? y ^ t : y);
    if (z.kind == 'T') return amplitude(g, m - 1, x, y) * (y & t ? cexp(I * M_PI / 4) : 1);
    const amp zero = amplitude(g, m - 1, x, y & ~t), one = amplitude(g, m - 1, x, y | t);
    return sqrt(0.5) * (y & t ? zero - one : zero + one);
}
```

The predictions are 0 (the two ways to 1 cancel), 50 (the measurement in between destroys the interference), 16 ($`2^{30}`$ × 16 bytes), and 0.

(a) The probability of a result *y* of the first part is a sum over all values *z* of the second part. The gates *H* do not touch the second part. So it does not matter when somebody looks at it, or if nobody looks. (b) Going backward, the first 10 gates come at the end. Before them, the word must be the start word 0...0. So for each of them, only one of the two choices can lead to the start. A program that notices this goes through only $`2^{10}`$ ways. (c) It is one method. That one method is slow says nothing about others. A proof would have to speak about all programs, as in Theorem 41.12, and there it needed the closed box.

</details>

## Quiz 41

Allow 2 hours, on paper. Questions 3, 5, 8, and 9 are standard exercises in this field. You find similar ones in [4].

1. The state is ½ |00⟩ + ½ |01⟩ − ½ |10⟩ + ½ |11⟩. (a) What is the probability of 1 for the second qubit? (b) Use *H* on the second qubit. What is the new state? What are the possible results now?
2. True, false, or unknown? (a) A quantum computer can decide the halting problem with a small error. (b) BQP = BPP. (c) Theorem 41.12 shows that BQP ≠ BPP. (d) NP ⊆ BQP. (e) If P = PSPACE, then BQP = P.
3. Ada and Ben have the two qubits of the pair (|00⟩ + |11⟩)/√2, and are far apart. (a) Show: whatever gate Ada uses on her qubit, the probability that Ben measures 1 stays ½. Why is this important? (b) What if Ada *measures* her qubit first?
4. Which of these are gates for one qubit? (a) |0⟩ → |1⟩, |1⟩ → |1⟩. (b) |0⟩ → i|0⟩, |1⟩ → |1⟩. (c) |0⟩ → 0.6|0⟩ + 0.8|1⟩, |1⟩ → 0.8|0⟩ − 0.6|1⟩. (d) |0⟩ → 0.6|0⟩ + 0.8|1⟩, |1⟩ → 0.8|0⟩ + 0.6|1⟩.
5. A circuit measures a qubit in the middle, and then goes on. Replace the measurement by a CNOT from this qubit to a new qubit 0, which is never touched again. Show that all probabilities at the end stay the same.
6. A circuit uses *H*, then *T* four times, then *H*, on one qubit that starts with 0. Find the final state with the sum over ways.
7. *Find the mistake.* "To solve SAT, prepare all $`2^n`$ assignments in one state. Check all of them with one use of the circuit of Theorem 41.6. Then measure. The good assignment has the result bit 1, so we see it."
8. *f* is a function from one bit to one bit. You want to know whether *f*(0) = *f*(1). How many questions does an ordinary program need, and how many a quantum program?
9. Use *H* on a qubit that is 0. Then use a CNOT from it to a helper 0. Then use *H* on the first qubit again. What is the probability of 0 for the first qubit? Compare with Figure 41.1 and explain why Theorem 41.6 cleans up.
10. (a) Simon's problem with *n* = 4. The rounds gave *y* = 1100, 0000, 0110, and 1010. Which secrets are possible? What do you do? (b) Make a yes-no question from Simon's problem: "Is there an *s* ≠ 0 as described, or are all values of *f* different?" How does the quantum program answer it? What does the proof of Theorem 41.12 say about ordinary programs?
11. A friend simulates 40 qubits with a list of amplitudes with 16 bytes each. (a) How much memory is this? (b) The friend says: "Next year, my computer is twice as large. Then I can do 80 qubits." What do you answer?
12. You read: "Our quantum computer solved in 5 minutes a problem for which a supercomputer needs $`10^{25}`$ years." Which four questions do you ask?

<details><summary>Answers</summary>

1. (a) ¼ + ¼ = ½. (b) For the first bit 0, the pair (½, ½) becomes (1/√2, 0). For the first bit 1, the pair (−½, ½) becomes (0, −1/√2). So the state is (|00⟩ − |11⟩)/√2. The results are 00 and 11.
2. (a) False: an ordinary program can simulate it with the list of all amplitudes. (b) Unknown. (c) False. The theorem is about a function in a closed box. (d) Unknown. (e) True, by Theorem 41.8 and P ⊆ BPP ⊆ BQP.
3. (a) Split the state into the part where Ben's bit is 0 and the part where it is 1. Ada's gate works separately on each part (Definition 41.2), and it keeps the length of each part. So the sum of the squares for Ben's bit 1 stays ½. If it changed, Ada could send a message to Ben at once, faster than light. (b) She sees 0 or 1 with probability ½ each. After 1, Ben sees 1 for certain, and after 0, never. Together, this is ½ again. The results agree, but Ada cannot choose them, so there is still no message.
4. (a) No, two states become equal. (b) Yes. (c) Yes: both lengths are 1, and 0.6 × 0.8 − 0.8 × 0.6 = 0. (d) No: 0.6 × 0.8 + 0.8 × 0.6 ≠ 0.
5. Let the state before the measurement be the sum of a part $`S_0`$, where the qubit is 0, and a part $`S_1`$, where it is 1. The CNOT makes $`S_0`$|0⟩ + $`S_1`$|1⟩, where the last bit is the new qubit. The later gates do not touch the new qubit, so they work separately on the two parts. The probability of a result at the end is the sum of the squares from the first part plus the one from the second part. With the measurement, the state is $`S_b/\sqrt{p_b}`$ with probability $`p_b`$. The factor $`p_b`$ and the division by $`p_b`$ cancel, so we get the same sum.
6. *T* four times is a factor ω⁴ = −1 for the bit 1. The ways to 0: ½ × 1 (over 0) + ½ × (−1) (over 1) = 0. The ways to 1: ½ × 1 + ½ × (−1) × (−1) = 1. So the state is |1⟩ for certain.
7. We see a *random* assignment and its result bit. For one good assignment, the result bit is 1 with probability $`2^{-n}`$. The measurement does not look for ones.
8. Two for an ordinary program: with *f*(0) alone, both cases are possible. One for the quantum program: use the method of Theorem 41.10. We have *f*(*x*) = *f*(0) + *s* · *x* with *s* = *f*(0) + *f*(1). The part *f*(0) gives the same sign to all terms, and this does not change any probability. So the result is *s*. (This is Deutsch's example from 1985, in a later and better form.)
9. After the CNOT: (|00⟩ + |11⟩)/√2. After *H* on the first qubit: ½(|00⟩ + |10⟩ + |01⟩ − |11⟩). The probability of 0 is ¼ + ¼ = ½. The two ways to 1 end now in different words, 10 and 11, because the helper remembers the way. So they do not cancel.
10. (a) The equations: $`s_1 = s_2`$, $`s_2 = s_3`$, and $`s_1 = s_3`$, which is only the sum of the first two. So $`s_1 = s_2 = s_3`$, and $`s_4`$ is open. Possible secrets: 0001, 1110, and 1111. Do more rounds. (Or test them with an ordinary question: *f*(0000) and *f*(0001), and so on.) (b) Do *n* + *k* rounds and calculate *s*. Then ask for *f*(0...0) and *f*(*s*). If they are equal, say yes. If all values are different, this never happens. (There, the results *y* are uniform among all words.) For ordinary programs: give it either a function with a random *s*, or a function with random different values. As long as it does not see an equal pair, both are the same for it: it sees $`v_1, v_2, \dots`$. So it can only notice a difference with a probability of at most *q*(*q* − 1)/2/($`2^n`$ − 1).
11. (a) $`2^{40} \times 2^4 = 2^{44}`$ bytes, about 17.6 × $`10^{12}`$, or 16,384 gigabytes of $`2^{30}`$ bytes. (b) Twice the memory is one more qubit: 41. For 80 qubits, one needs $`2^{40}`$ times as much.
12. For example: Which problem was it, and does anybody need the answer? With which ordinary method was it compared, and who looked for a better one? How do they know that the result is right? How many errors did the machine make, and how did they correct them?

If you missed question 1 or 9, reread Section 41.1; for 3, 4, and 5, 41.2; for 7, 41.3 and 41.4; for 2, 6, and 11, 41.4; for 8 and 10, 41.5; and for 12, "From idea to use".

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| qubit | 量子位元 | amplitude | 振幅 |
| superposition | 疊加 | interference | 干涉 |
| entangled | 糾纏 | measurement | 測量 |
| unitary map | 么正變換 | quantum circuit | 量子電路 |
| complex number | 複數 | no-cloning theorem | 不可複製定理 |

## References

1. Philippe Grangier, Gérard Roger, and Alain Aspect, "Experimental Evidence for a Photon Anticorrelation Effect on a Beam Splitter: A New Light on Single-Photon Interferences", *Europhysics Letters* 1(4), 1986, pp. 173–179. [doi:10.1209/0295-5075/1/4/004](https://doi.org/10.1209/0295-5075/1/4/004).
2. William K. Wootters and Wojciech H. Zurek, "A Single Quantum Cannot Be Cloned", *Nature* 299, 1982, pp. 802–803. [doi:10.1038/299802a0](https://doi.org/10.1038/299802a0).
3. Dennis Dieks, "Communication by EPR Devices", *Physics Letters A* 92(6), 1982, pp. 271–272. [doi:10.1016/0375-9601(82)90084-6](https://doi.org/10.1016/0375-9601%2882%2990084-6).
4. Michael A. Nielsen and Isaac L. Chuang, *Quantum Computation and Quantum Information*, 10th anniversary edition, Cambridge University Press, 2010. [doi:10.1017/CBO9780511976667](https://doi.org/10.1017/CBO9780511976667).
5. Charles H. Bennett, "Logical Reversibility of Computation", *IBM Journal of Research and Development* 17(6), 1973, pp. 525–532. [doi:10.1147/rd.176.0525](https://doi.org/10.1147/rd.176.0525).
6. Ethan Bernstein and Umesh Vazirani, "Quantum Complexity Theory", *SIAM Journal on Computing* 26(5), 1997, pp. 1411–1473. (First presented in 1993.) [doi:10.1137/S0097539796300921](https://doi.org/10.1137/S0097539796300921).
7. Ran Raz and Avishay Tal, "Oracle Separation of BQP and PH", *STOC* 2019, pp. 13–23. (Announced in 2018.) [doi:10.1145/3313276.3316315](https://doi.org/10.1145/3313276.3316315).
8. Daniel R. Simon, "On the Power of Quantum Computation", *SIAM Journal on Computing* 26(5), 1997, pp. 1474–1483. (First presented in 1994.) [doi:10.1137/S0097539796298637](https://doi.org/10.1137/S0097539796298637).
9. Richard P. Feynman, "Simulating Physics with Computers", *International Journal of Theoretical Physics* 21, 1982, pp. 467–488. [doi:10.1007/BF02650179](https://doi.org/10.1007/BF02650179).
10. David Deutsch, "Quantum Theory, the Church–Turing Principle and the Universal Quantum Computer", *Proceedings of the Royal Society of London A* 400, 1985, pp. 97–117. [doi:10.1098/rspa.1985.0070](https://doi.org/10.1098/rspa.1985.0070).
11. Peter W. Shor, "Scheme for Reducing Decoherence in Quantum Computer Memory", *Physical Review A* 52(4), 1995, pp. R2493–R2496. [doi:10.1103/PhysRevA.52.R2493](https://doi.org/10.1103/PhysRevA.52.R2493).
12. Google Quantum AI and collaborators, "Quantum Error Correction below the Surface Code Threshold", *Nature* 638, 2025, pp. 920–926. (Online in December 2024.) [doi:10.1038/s41586-024-08449-y](https://doi.org/10.1038/s41586-024-08449-y). The result of 2022: "Suppressing Quantum Errors by Scaling a Surface Code Logical Qubit", *Nature* 614, 2023, pp. 676–681. [doi:10.1038/s41586-022-05434-1](https://doi.org/10.1038/s41586-022-05434-1).
13. IBM, "IBM and The University of Chicago Demonstrate Quantum Advantage, Establishing Trusted Quantum Computation on Logical Circuits", press release, July 30, 2026. [newsroom.ibm.com](https://newsroom.ibm.com/2026-07-30-ibm-and-the-university-of-chicago-demonstrate-quantum-advantage,-establishing-trusted-quantum-computation-on-logical-circuits). The paper: Simon Martiel and others, "Sampling Hard Circuits with Verifiably High Fidelity", [arXiv:2607.25941](https://arxiv.org/abs/2607.25941). Version 1 has the numbers of the press release. Version 3 (September 2, 2026) has the changed circuit.
14. Feng Pan, Keyang Chen, and Pan Zhang, "Solving the Sampling Problem of the Sycamore Quantum Circuits", *Physical Review Letters* 129, 2022, 090502. [doi:10.1103/PhysRevLett.129.090502](https://doi.org/10.1103/PhysRevLett.129.090502). The first experiment: Frank Arute and others, "Quantum Supremacy Using a Programmable Superconducting Processor", *Nature* 574, 2019, pp. 505–510. [doi:10.1038/s41586-019-1666-5](https://doi.org/10.1038/s41586-019-1666-5).
15. Hidetaka Manabe, Hanfeng Gu, and Feng Pan, "Classical Simulation and Design Frontiers for IBM's Doped Clifford Sampling Experiment", August 2026. [arXiv:2608.13110](https://arxiv.org/abs/2608.13110). A preprint. We read the summaries of [13] and [15] and the note in version 3 of [13].
16. Marc Kaplan, Gaëtan Leurent, Anthony Leverrier, and María Naya-Plasencia, "Breaking Symmetric Cryptosystems Using Quantum Period Finding", *CRYPTO* 2016, pp. 207–237. [doi:10.1007/978-3-662-53008-5_8](https://doi.org/10.1007/978-3-662-53008-5_8).
