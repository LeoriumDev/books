# Chapter 39. Zero-knowledge proofs

You want to enter a website for adults. It asks for your identity card. Now the website knows that you are over 18. It also knows your name, your address, the day of your birth, and the number of your card. It needed one bit, and it got everything.

Must a proof always show more than the statement? A certificate for an NP problem shows a lot: whoever sees your coloring of a graph can use it, and can show it to others as their own work. In 1985, Shafi Goldwasser, Silvio Micali, and Charles Rackoff asked for proofs that show *nothing but the truth of the statement* [1]. This sounds impossible, or like a phrase from an advertisement. In this chapter it gets an exact meaning, and we prove that every problem in NP has such proofs, if strong enough one-way functions exist.

By the end of the chapter you should be able to:

- say exactly what "the verifier learns nothing" means, with a simulator;
- run the coloring protocol, count its rounds, and build its simulator;
- explain why the simulator does not help a cheater;
- prove that you know a secret number, and find the secret of somebody who makes one typical mistake;
- turn a conversation into a signature with a hash function, and say what may go wrong.

You need Chapters 21, 32, and 38.

## 39.1 A proof with six locks

Ada knows a coloring of a graph with three colors: the two ends of each edge have different colors. She wants to convince Ben that a coloring exists, and to show nothing about it. She can do it with locked boxes.

<figure>
<img src="../figures/fig39-1.svg" width="680" alt="One round of the coloring protocol. The prover renames the colors, locks all of them, and opens the two ends of the edge that the verifier chose.">
<figcaption><b>Figure 39.1</b> One round. The numbers in the circles are the colors. Ben chooses the edge himself, after all boxes are locked.</figcaption>
</figure>

One round goes like this:

1. Ada gives the three colors new names, at random. There are 6 ways.
2. She puts the new color of each vertex into its own locked box, and gives all boxes to Ben.
3. Ben chooses an edge.
4. Ada opens the two boxes at its ends. Ben checks that they contain two different colors.

*Why is Ben convinced?* Suppose that the graph has no coloring. The boxes are locked, so Ada cannot change them any more. Whatever they contain, for at least one edge the two ends are equal, or a box contains no color at all. With *m* edges, Ben finds such an edge with a probability of at least 1/*m*. This is small, but they repeat the round many times.

*What does Ben learn?* He sees two different colors. Because of the new names, each of the 6 ordered pairs of different colors is equally likely, whatever the coloring is. Ben could have thrown a die instead. In the next round, there are new names and new boxes, so he cannot put the pieces together.

<figure>
<img src="../figures/fig39-2.svg" width="680" alt="Left: a graph with four vertices, all connected. With three colors, one of the six edges must have two equal ends. Right: the chance of a cheater falls with the number of rounds.">
<figcaption><b>Figure 39.2</b> Left: the best that a cheater can do for this graph is one bad edge. Right: she survives <i>r</i> rounds with probability (1 − 1/<i>m</i>)<sup><i>r</i></sup>.</figcaption>
</figure>

A program plays the cheater of Figure 39.2 with 6 edges:

```text
rounds   passes (theory)   passes (10,000 runs)
     1           83.33 %               83.30 %
     6           33.49 %               33.41 %
    12           11.22 %               11.08 %
    24            1.26 %                1.10 %
    48            0.02 %                0.01 %

```

How many rounds are necessary for an error of at most $`2^{-k}`$? By the inequality 1 − *u* ≤ $`e^{-u}`$ (Chapter 27), $`(1 - 1/m)^r \le e^{-r/m}`$. So *r* ≥ *mk* ln 2 ≈ 0.7 *mk* rounds are enough.

The boxes are not made of wood. They are the *commitments* of Section 38.5: *hiding* (nobody who is fast can see the bit) and *binding* (nobody can open it in two ways).

### Check yourself

1. Ada forgets step 1 and uses the same names in all rounds. What does Ben know after many rounds?
2. Ada wants to save work, and lets Ben choose *two* edges in the same round. What may he learn?
3. A graph has 100 edges. How many rounds are enough for an error of at most $`2^{-20}`$?

<details><summary>Answers</summary>

1. Everything. As soon as he has asked for an edge at each vertex, he has the complete coloring.
2. Take the edges *uv* and *vw*. Then he sees whether *u* and *w* have the same color. The graph does not tell him this (if *u* and *w* are not neighbors), so it is new knowledge about the coloring.
3. By the formula: 100 · 20 · 0.6931... = 1386.3, so 1387 rounds.

</details>

## 39.2 What does "learns nothing" mean?

We want to say that Ben learns nothing, *even if he does not follow the rules*. Perhaps he chooses the edge in a clever way that depends on the boxes. What could "nothing" mean for such a Ben?

The idea of Goldwasser, Micali, and Rackoff is this. Suppose that Ben could have written the whole conversation *himself*, alone, without Ada. Then the conversation gave him nothing that he could not have made at home. So we demand a program that writes such conversations, a **simulator**. It does not know the secret.

<div class="thm" id="thm-39-1" data-status="definition" data-uses="32.2 37.1">

**Definition 39.1 (view, perfect zero knowledge).** Let *V* be an interactive proof for a language *L*, and let *P* be a prover that convinces *V* for all *w* in *L*. Let *V*\* be any program with coins and polynomial time that talks with *P* in the place of *V*. It gets *w* and an **extra word** *z*, whose length is at most polynomial in the length of *w*. The **view** of *V*\* consists of *w*, *z*, its coins, and all messages from *P*. It is random, because *P* and *V*\* toss coins.

The proof is **perfect zero knowledge** if for each *V*\* there is a program *S* with coins, the **simulator**, such that for all *w* in *L* and all *z*:

- *S* needs polynomial time on average over its coins, and
- the result of *S*(*w*, *z*) has *exactly* the same distribution as the view of *V*\*.

</div>

The word *z* stands for everything that Ben knows already: earlier conversations, or notes about Ada. Knowledge from before must not help him to get more now.

Note three things. The definition protects the *prover*, and soundness protects the *verifier*. It speaks only about true statements: for *w* outside of *L*, there is no secret. And it speaks about each program *V*\*, not only about the honest *V*.

A first example works without locks. Two graphs $`G_0`$ and $`G_1`$ are isomorphic if one can be turned into the other by a renaming *φ* of the vertices (Section 32.2). Ada knows *φ*, with $`\varphi(G_0) = G_1`$, and wants to keep it secret. Finding *φ* is not known to be possible in polynomial time.

<figure>
<img src="../figures/fig39-3.svg" width="680" alt="One round for two isomorphic graphs. The prover mixes G1 to H and shows either the way from G1 to H or the way from G0 to H.">
<figcaption><b>Figure 39.3</b> One round. Ada mixes <i>G</i>₁ with a random <i>π</i> and sends <i>H</i>. Ben chooses 0 or 1, and she shows how to get <i>H</i> from this graph.</figcaption>
</figure>

The protocol for two graphs with *n* vertices has *n* rounds, one after the other. In each round:

1. *P* chooses a permutation *π* of the vertices uniformly and sends *H* = $`\pi(G_1)`$.
2. *V* sends a random bit *b*.
3. If *b* = 1, *P* sends *ρ* = *π*. If *b* = 0, it sends *ρ* = *πφ* (first *φ*, then *π*). An answer other than 1 counts as 0.
4. *V* checks that *ρ* is a permutation and that $`\rho(G_b) = H`$.

<div class="thm" id="thm-39-2" data-status="proved" data-uses="32.3 39.1">

**Theorem 39.2 (isomorphism).** This is an interactive proof for the language of all pairs of isomorphic graphs with *n* ≥ 2 vertices. It has perfect completeness, it accepts each false claim with a probability of at most $`2^{-n}`$, and it is perfect zero knowledge.

</div>
<div class="proof">

1. *Completeness.* $`\pi(G_1) = H`$, and $`\pi(\varphi(G_0)) = \pi(G_1) = H`$. So both answers pass.
2. *Soundness.* Let the graphs be not isomorphic. Then *H* is isomorphic to at most one of them. So for at least one bit *b*, no *ρ* passes. In each round, *V* chooses this bit with probability 1/2. By Theorem 32.3, *n* rounds give $`2^{-n}`$.
3. *The simulator* chooses the coins of *V*\* and runs *V*\* itself. For each round, it first saves the complete state of *V*\*. Then it makes tries. In one try, it guesses a bit *b*′, chooses a permutation *ρ* uniformly, and gives *H* = $`\rho(G_{b'})`$ to *V*\*. If *V*\* answers *b* = *b*′, it writes down *H* and *ρ*, and goes on to the next round. If not, it puts *V*\* back into the saved state and tries again.
4. *H does not show the guess.* Let the graphs be isomorphic, and fix a graph *H*. For each *ρ* with $`\rho(G_1) = H`$, we have $`\rho\varphi(G_0) = H`$. The map from *ρ* to *ρφ* can be undone, by $`\varphi^{-1}`$. So exactly as many permutations lead from $`G_0`$ to *H* as from $`G_1`$. So for both values of *b*′, *H* has the same distribution, namely the one of the honest prover.
5. *The time.* In one try, the answer *b* depends on the state of *V*\* and on *H*. By step 4, *b*′ is independent of both. So *b* = *b*′ has probability exactly 1/2, for each *H*. So there are 2 tries on average in each round, and 2*n* altogether. (The simulator uses *φ* nowhere. Only the proof does.)
6. *The distribution of one round.* Since the probability 1/2 is the same for each *H*, the *H* of the successful try is distributed like the *H* of the real prover. For given *H* and *b*, the simulator's *ρ* is uniform among all permutations with $`\rho(G_b) = H`$. The real one is so, too: for *b* = 1, it is a uniform *π* with $`\pi(G_1) = H`$. For *b* = 0, it is *πφ*, and step 4 says that this map reaches each *ρ* with $`\rho(G_0) = H`$ exactly once.
7. *All rounds.* So if the past has the same distribution, the past together with the next round has it, too. By induction, the complete result has the distribution of the view.

</div>

The simulator has one power that a real prover does not have: it can turn back the time of *V*\*. Who talks with a real Ben cannot do this. This is why a simulator does not break the soundness.

<figure>
<img src="../figures/fig39-4.svg" width="680" alt="Above: a real conversation. Boxes first, then the question, then the opening. Below: the simulator guesses the question first and throws away the tries that do not fit.">
<figcaption><b>Figure 39.4</b> The same idea for the coloring protocol. Real: the question comes last. Simulated: first the guess, then boxes that fit to it. Bad tries are thrown away.</figcaption>
</figure>

This also answers a surprising question. Ben records everything and shows it to Carl: "Look, the graph has a coloring." Carl should not believe a word. Ben could have made the record alone, even for a graph without any coloring. Ben was convinced only because he knows that he chose his questions *after* the boxes were locked.

### Check yourself

1. In the protocol of Figure 39.3, Ben always asks *b* = 0. He is not honest. Does he learn something?
2. Is a proof zero knowledge if the prover sends nothing and *V* decides alone?
3. Where does step 5 use that the graphs are isomorphic?

<details><summary>Answers</summary>

1. No. Step 3 of the proof builds the simulator for *each* *V*\*, also for this one. He sees random renamings of $`G_0`$, and he can make them himself. (He is also not convinced of anything.)
2. Yes, the simulator is trivial. So all languages in P have such proofs. The definition is interesting only where *V* cannot decide alone.
3. In "*b*′ is independent of *H*". For graphs that are not isomorphic, *H* shows from which graph it came. The simulator may then need forever, for example if *V*\* always answers with the wrong bit. This does not matter: we need the simulator only for true statements.

</details>

## 39.3 Three colors, with a proof

Now we replace the wooden boxes by commitments. They are hidden only from *fast* programs. So we cannot expect exactly the same distribution. We demand that no fast program sees the difference.

<div class="thm" id="thm-39-3" data-status="definition" data-uses="37.1 39.1">

**Definition 39.3 (computational zero knowledge).** An **attacker with extra words** is an attacker that gets one more word for each length *n*. This word depends only on *n*, and its length is at most polynomial in *n*.

A proof is **computational zero knowledge** if for each *V*\* there is a simulator *S* with polynomial time such that for each such attacker *D* there is a negligible *ε* with the following property. For all *w* in *L* with *n* letters and all *z*, *D* says 1 for the result of *S*(*w*, *z*) and for the view of *V*\* with nearly the same probability. The difference is at most *ε*(*n*).

</div>

Why extra words? In the proof, the attacker must know a coloring of the graph. It exists, but no fast program may be able to find it. So we give it to the attacker as a present. (By Theorem 30.5, extra words make programs as strong as circuits of polynomial size.) In the same way, we now say that a generator is *pseudorandom against attackers with extra words*. The proof of Theorem 38.10 does not change: if *G* has this property, then Naor's commitment hides its bit from attackers with extra words.

**The protocol.** The input is a graph with *m* ≥ 1 edges, written with *n* letters, so *m* ≤ *n*. (A graph without edges always has a coloring, so *V* accepts it at once, and the simulator writes an empty conversation.) There are *mn* rounds. In each round:

1. *V* sends 3*n* coins *a*, the first message of Naor's commitment. All boxes of this round use the same *a*. (If a dishonest *V*\* sends a word with another length, *P* cuts it or fills it with zeros.)
2. *P* renames its coloring at random, writes each color with two bits (00, 01, 10), and commits to all these bits, each with its own seed of *n* bits.
3. *V* sends a random edge. (If a dishonest *V*\* sends anything else, *P* takes the first edge.)
4. *P* opens the four bits at the two ends. *V* checks the openings, and that they are two different colors.

<div class="thm" id="thm-39-4" data-status="proved" data-uses="27.2 32.2 37.6 38.10 39.3">

**Theorem 39.4 (Goldreich, Micali, and Wigderson).** Let *G* be a generator from *n* to 3*n* bits that is pseudorandom against attackers with extra words. Then the protocol is an interactive proof for 3-COLORING, with perfect completeness and computational zero knowledge.

</div>
<div class="proof">

1. *Completeness.* A right coloring stays right after renaming. So each round passes.
2. *Soundness.* Let the graph have no coloring. By the proof of Theorem 38.10, with a probability of at least $`1 - 2^{-n}`$, *a* is such that no box *at all* opens in two ways. Then after step 2 each vertex has at most one color that can be shown. As there is no right coloring, at least one edge does not pass, and *V* asks for it with a probability of at least 1/*m*. So whatever happened before, one round passes with a probability of at most $`1 - 1/m + 2^{-n}`$.
3. By $`1 + u \le e^u`$, all *mn* rounds pass with a probability of at most $`e^{-n + mn2^{-n}}`$. For *n* ≥ 5, *mn*$`2^{-n}`$ ≤ *n*²$`2^{-n}`$ < 1, so this is less than $`e^{-4}`$ < 1/3. And *n* is always large enough: in a smallest part of the graph that has no coloring, each vertex has at least three neighbors. So this part has at least 4 vertices and at least 4 · 3/2 = 6 edges, and *n* ≥ *m* ≥ 6.
4. *The simulator S* runs *V*\* with random coins. It treats strange messages exactly like *P*: a word *a* with a wrong length is repaired, and any answer that is not an edge counts as the first edge. If *V*\* stops early, the rest of its messages count as empty, and its view ends at this place. For each round, it saves the state of *V*\* and makes at most *mn* tries. In one try, it gets *a* from *V*\*, guesses an edge uniformly, and chooses two different colors at random for its ends. All other vertices get the color 0. It commits to everything and gives the boxes to *V*\*. If *V*\* asks for the guessed edge, *S* opens it, writes the round down, and goes on. Otherwise it puts *V*\* back. If all tries of a round fail, *S* gives up. All this needs polynomial time. (To choose uniformly from 6 or from *m* cases with fair coins, *S* takes new coins if a number is too large, as in Chapter 29. It gives up after 2*n* failures in a row. This has a probability of at most $`2^{-2n}`$ for each choice, so it adds only a negligible difference. We do not write it down each time.)
5. *The helper H* is a program that exists only in this proof. It knows a right coloring. It works like *S*, with one change: in each try, it renames the right coloring at random and commits to it. It also guesses an edge, but uses the guess only to decide whether to keep the try.
6. *H against the view.* The boxes of *H* do not depend on its guess. So the guess is right with probability exactly 1/*m*, whatever the boxes are. So a try that is kept has exactly the distribution of a real round. *H* gives up in one round with a probability of at most $`(1 - 1/m)^{mn} \le e^{-n}`$. So the result of *H* and the view differ, for each *D*, by at most $`mne^{-n}`$.
7. *S against H.* In both programs, the two ends of the guessed edge get two different colors, and all 6 pairs are equally likely. For given colors of the two ends, the other vertices have fixed colors in *H*, and the color 0 in *S*. So the programs differ only in bits that are *never opened*.
8. Now go from *H* to *S* in small steps. Number all places for bits in advance: round, try, vertex, and first or second bit. There are at most *T* = 2*n* · *mn* · *mn* of them. (We may assume that the graph has at most *n* vertices.) Let $`H_i`$ be the program that uses the first *i* bits like *S* and all others like *H*. So $`H_0`$ = *H* and $`H_T`$ = *S*.
9. *One step.* The rules of $`H_{i-1}`$ and $`H_i`$ differ at one place only, and only if the bit there is not opened. (After this place, *V*\* may behave differently, because it has seen another box. But both programs react to it by the same rules. And if a run never comes to place *i*, there is no difference at all.) An attacker on the commitment can imitate them: its extra word contains *i*, *w*, *z*, the coloring, and the extra word of *D*. It chooses the guess and the renaming itself, so it knows which bit *H* has at place *i*. If bit number *i* belongs to an end of the guessed edge, or if *H* has the bit 0 there, then $`H_{i-1}`$ and $`H_i`$ do the same, and the attacker makes this box itself. Otherwise, *H* has the bit 1, and *S* has 0. Now the attacker sends the *a* of *V*\* to the sender and takes the box that comes back in the place of this bit. At the end, it says what *D* says about the result. If the sender's boxes contain 1, the whole run is $`H_{i-1}`$. If they contain 0, it is $`H_i`$. By Theorem 38.10, the two probabilities differ by at most a negligible *ε*(*n*).
10. This holds with one *ε* for all *i*, *w*, and *z* with this *n*, because the extra word can contain the worst ones. So *D* sees *S* and the view with a difference of at most $`T\varepsilon(n) + mne^{-n}`$, plus the tiny error of step 4 from choosing with fair coins. A polynomial times a negligible function is negligible.

</div>

<figure>
<img src="../figures/fig39-5.svg" width="680" alt="Five rows of six boxes. From row to row, one more hidden color is replaced by 0. The two opened boxes never change.">
<figcaption><b>Figure 39.5</b> Steps 7 to 9 for one try, with whole colors instead of single bits. The opened edge is the one of Figure 39.1. From the helper to the simulator, only locked boxes change, one by one. If the color was 0 already, as for vertex 2, nothing changes: this is the easy case of step 9.</figcaption>
</figure>

A program compares the colors that Ben sees in 6,000 real rounds and in 6,000 simulated rounds, for a ring with 7 vertices:

```text
colors shown      real   simulated
     0 and 1      1022        1003
     0 and 2       994         998
     1 and 0       974         994
     1 and 2      1039         977
     2 and 0       963        1029
     2 and 1      1008         999

```

All numbers are near 1,000.

One coloring problem is enough for everything:

<div class="thm" id="thm-39-5" data-status="proved" data-uses="20.4 21.2 39.4">

**Theorem 39.5 (all of NP).** If a generator as in Theorem 39.4 exists, then every language in NP has an interactive proof with perfect completeness and computational zero knowledge.

</div>
<div class="proof">

1. Let *L* be in NP. By Theorem 21.2, there is a fast translation *f* from *L* to 3-COLORING. For an input *w*, both sides calculate the graph *f*(*w*) and run the protocol for it, with |*w*| + |*f*(*w*)| in the place of *n*.
2. *w* is in *L* if and only if *f*(*w*) has a coloring. So completeness and soundness follow from Theorem 39.4.
3. The simulator calculates *f*(*w*) and then works as before. The word *w* is a part of what *V*\* knows from before, so it goes into the extra word *z*. The security number of the commitments is at least |*w*|, so the difference is still negligible in |*w*|.

</div>

Where does the generator come from? Take a one-way function that is hard even for attackers with extra words. By Theorem 37.10 (which we only cited), there is a generator, and Theorem 37.8 makes its output long enough. The proofs of these theorems work with extra words, too.

The prover need not be all-powerful. If Ada has a certificate for *w*, the translations of Chapters 20 and 21 turn it into a coloring in polynomial time, and she can play her part with an ordinary computer. So she can prove that a formula is satisfiable, that a Sudoku has a solution, or that a hidden payment follows the rules. She shows nothing about how.

This goes even further. Every language with an interactive proof has one with computational zero knowledge, if one-way functions exist [2]. By Chapter 33, this is all of PSPACE.

### Check yourself

1. Why do we not let the simulator choose *all* colors at random, instead of 0 for the hidden ones?
2. In step 6, why is it important that the boxes of *H* do not depend on the guess? What is different for *S*?
3. Is the proof still sound if the prover has unlimited time? Is it still zero knowledge if the verifier has unlimited time?

<details><summary>Answers</summary>

1. We could. The hidden boxes may contain anything. The proof would be the same.
2. Then *V*\* cannot react to the guess, so each try succeeds with probability 1/*m*, and the kept tries are not a distorted selection. For *S*, the boxes depend on the guess. A *V*\* that could look into boxes could avoid the guessed edge. Step 9 covers this, too: if *S* gave up more often than *H*, then *D* would see it, and the lock would be broken.
3. Sound: yes, because the binding of Naor's commitment needs no assumption. Zero knowledge: no. Such a verifier tries all seeds, opens all boxes, and reads the coloring.

</details>

## 39.4 "I know the secret number"

The coloring protocol is general, but slow. For special statements, there are much faster protocols. The most useful one is from Claus Schnorr, 1989 [3].

Let *p* and *q* be primes such that *q* divides *p* − 1, and let *g* be a number whose powers modulo *p* repeat after exactly *q* steps: $`g^q = 1`$ and *g* ≠ 1. (All calculations with *g* are modulo *p*, and all calculations with exponents are modulo *q*.) Ada's secret is a number *x* from 0 to *q* − 1. Public is *y* = $`g^x`$. To find *x* from *y* is a *discrete logarithm* (Section 38.6). For large and well-chosen numbers, nobody knows a fast way.

The statement "there is an *x* with $`g^x`$ = *y*" is not interesting. Ben can check it alone: $`y^q`$ must be 1. Ada wants to prove that she *knows* *x*. Then Ben is sure that he talks with Ada, and not with somebody who only read *y*.

1. Ada chooses *r* uniformly from 0 to *q* − 1 and sends *t* = $`g^r`$.
2. Ben sends a question *c*, uniform from 0 to *q* − 1.
3. Ada sends *s* = *r* + *cx* modulo *q*.
4. Ben checks that $`g^s = t \cdot y^c`$.

<figure>
<img src="../figures/fig39-6.svg" width="680" alt="Left: the eleven powers of 2 modulo 23 on a circle. Right: two answers on a line with the slope 7, the secret.">
<figcaption><b>Figure 39.6</b> A toy with <i>p</i> = 23, <i>q</i> = 11, <i>g</i> = 2 and the secret <i>x</i> = 7. The answers for one <i>t</i> lie on a line whose slope is the secret. (The line jumps back to the bottom at 11.)</figcaption>
</figure>

```text
public y = 13
first answer   t = 9, c = 3, s = 4   right
second answer  t = 9, c = 8, s = 6   right
secret from both: 7

```

What does it mean that a *program* knows something? We cannot look into its mind. But we can define: it knows *x* if *x* can be calculated from it, by running it a few times.

<div class="thm" id="thm-39-6" data-status="proved" data-uses="27.1 27.7 39.1">

**Theorem 39.6 (Schnorr's protocol).** Let *y* = $`g^x`$.

(a) If Ada follows the rules, Ben accepts.

(b) From two accepted conversations with the same *t* and with different questions *c* and *c*′, one can calculate *x* in polynomial time.

(c) Let *A* be any program that makes an honest Ben accept with probability *e*, over the coins of both. Then a program that runs *A* two times finds *x* with a probability of at least *e*(*e* − 1/*q*).

(d) There is a program that writes conversations with an *honest* Ben, with exactly the right distribution, without *x*.

</div>
<div class="proof">

1. *(a)* $`g^{r+cx} = g^r \cdot (g^x)^c = t \cdot y^c`$. We may calculate modulo *q* in the exponent, because $`g^q = 1`$.
2. *(b)* $`g^s = ty^c`$ and $`g^{s'} = ty^{c'}`$. Divide: $`g^{s-s'} = y^{c-c'} = g^{x(c-c')}`$. The powers of *g* repeat only after *q* steps, so *s* − *s*′ = *x*(*c* − *c*′) modulo *q*. Since *q* is a prime and *c* ≠ *c*′, *c* − *c*′ has an inverse modulo *q* (Theorem 27.7). So $`x = (s - s')(c - c')^{-1}`$.
3. *(c)* Choose the coins of *A* once. Run *A* with a random question *c*. Then put it back into the state after its first message *t*, and run it with a new random question *c*′. If both answers are right and *c* ≠ *c*′, use (b).
4. For fixed coins *ω* of *A*, let $`e_\omega`$ be the part of all questions that *A* answers rightly. Then both answers are right with probability $`e_\omega^2`$. Both are right *and* *c* = *c*′ with probability $`e_\omega/q`$. So we succeed with probability $`e_\omega^2 - e_\omega/q`$.
5. Now take the average over *ω*. The average of $`e_\omega`$ is *e*. The average of $`(e_\omega - e)^2`$ is at least 0, and it is equal to the average of $`e_\omega^2`$ minus *e*². So the average of $`e_\omega^2`$ is at least *e*². Together: at least *e*² − *e*/*q*.
6. *(d)* Choose *c* and *s* uniformly and independently, and calculate *t* = $`g^s \cdot y^{-c}`$. In a real conversation, *r* and *c* are uniform and independent. For each fixed *c*, *s* = *r* + *cx* is uniform, too. So (*c*, *s*) has the same distribution in both cases. And *t* is determined by *c* and *s* in the same way.

</div>

So a program that succeeds noticeably often without knowing *x* would calculate discrete logarithms. Part (d) says that an honest Ben learns nothing. For a dishonest Ben, whose *c* depends on *t*, the proof does not work: the simulator would have to guess *c*, and *q* is enormous. Nobody knows an attack. There are small changes of the protocol that repair the proof. For example, Ben first commits to his question.

**The mistake that opens every lock.** Part (b) is not only a tool for the proof. It is an attack. If Ada ever uses the same *r* twice, with different questions, everybody can calculate her secret. In December 2010, a group showed that Sony had signed the software for its game console PlayStation 3 with a constant in the place of the random number [4]. (The signatures were of a related type, ECDSA. Two of them give two linear equations with two unknowns.) So the secret key of Sony could be calculated from two signatures, and everybody could sign programs for the console.

### Check yourself

1. In the toy of Figure 39.6, Ada sends *t* = 9 again, Ben asks *c* = 0, and she answers 5. What does he know now, with the first conversation (*c* = 3, *s* = 4)?
2. Eve does not know *x*, but she guesses Ben's question *c* before she sends *t*. How can she then pass?
3. Why must *c* come from a large set?

<details><summary>Answers</summary>

1. *r* = 5, and 3*x* = 4 − 5 = −1 = 10 modulo 11. The inverse of 3 is 4, because 12 = 1. So *x* = 40 = 7.
2. With the program of part (d): she chooses *s*, and sends *t* = $`g^sy^{-c}`$. If her guess is right, *s* is a right answer.
3. Because of question 2. With only 2 possible questions, she passes with probability 1/2. With $`2^{128}`$ or more, never in practice, and one round is enough.

</details>

## 39.5 Without a conversation

A conversation is not always possible. Ada wants to sign a document today, and people will read it in ten years. Who asks the question *c*?

In 1986, Amos Fiat and Adi Shamir had a simple idea [5]: let a *hash function* ask. A cryptographic **hash function**, such as SHA-256, maps words of any length to words with, for example, 256 bits. It is public and has no coins. But its values look as if they were chosen at random. Ada calculates

```math
c = \text{hash}(g, y, \text{message}, t),
```

and then *s* = *r* + *cx*. The pair (*t*, *s*) is her **signature**. Everybody can calculate *c* and check $`g^s = ty^c`$.

<figure>
<img src="../figures/fig39-7.svg" width="680" alt="Above: the verifier chooses the question. Below: a hash function of the statement and the first message gives the question.">
<figcaption><b>Figure 39.7</b> The question comes from a hash of everything that was fixed before. Ada cannot choose <i>t</i> after she knows <i>c</i>, because <i>c</i> depends on <i>t</i>.</figcaption>
</figure>

Is this secure? If the hash function is replaced by a *random* function that all sides can ask, one can prove it, as long as discrete logarithms are hard. This picture is the **random oracle** model. But a real hash function is a fixed program, not a random function. So for real signatures of this type, security is an *assumption* with good reasons, and not a theorem from simpler assumptions.

**Forget nothing.** The hash must contain the complete statement. Suppose that somebody forgets *y* and uses *c* = hash(*t*). Then Eve takes a power *t* of *g* whose exponent she does not know, for example $`t = u^{(p-1)/q}`$ for a random *u*, and calculates *c*. (If *c* is 0, she takes another *t*.) She chooses any *s*, and solves the equation $`g^s = ty^c`$ for *y*:

```math
y = (g^s \cdot t^{-1})^{1/c},
```

where 1/*c* is the inverse modulo *q*. Now she has a right proof that she "knows the secret of *y*", and she does not know it. This does not look dangerous, because she could not choose *y*. But in larger systems it is. In 2012, David Bernhard, Olivier Pereira, and Bogdan Warinschi showed that this mistake was in the voting system Helios, and that in some cases dishonest participants could have used it to change the result of an election [6]. In April 2022, the company Trail of Bits reported the same type of mistake in several programs for modern proofs, among them programs for the systems Bulletproofs and PlonK. They call it *Frozen Heart* [7].

**Is the hash necessary?** Could Ada perhaps send one message that convinces Ben and shows nothing, without any trick? No.

<div class="thm" id="thm-39-7" data-status="proved" data-uses="28.1 28.3 32.2 39.3">

**Theorem 39.7 (one message is not enough).** Suppose that a language *L* has an interactive proof in which the prover sends one message and the verifier sends none, and that it is computational zero knowledge. Then *L* is in BPP.

</div>
<div class="proof">

1. Let *S* be the simulator for the honest verifier *V*. Here is a program for *L*. For an input *w*, run *S*(*w*) (with the empty word *z*), and take the message *μ* of the prover from its result. Then run *V* on *w* and *μ*, with *new* coins. Accept if *V* accepts.
2. Let *w* be outside of *L*. By the soundness, *V* accepts *each* message with a probability of at most 1/3, so also the message *μ*. (The new coins are independent of *μ*.)
3. Let *w* be in *L*. If *μ* came from the true prover, *V* would accept with a probability of at least 2/3. "Run *V* on the message with new coins" is an attacker in the sense of Definition 39.3. So with the message of *S*, the probability is at least 2/3 − *ε*(*n*), with a negligible *ε*. For all large *n*, this is at least 7/12.
4. The finitely many shorter words are stored in a table. So the program is right with a probability of at least 7/12 in all cases (2/3 is more than 7/12). By Theorem 28.3(c), with *q* = 12, *L* is in BPP. (If *V* also chooses uniform numbers from 0 to *N* − 1, one makes them from coins with a tiny error.)

</div>

So if NP contains more than BPP, then no NP-complete problem has such a proof. For if one had it, this problem would be in BPP, and with it all of NP. Something must give the prover less freedom: a conversation, a hash function, or a random word that both sides have before the start. (Oded Goldreich and Yair Oren proved this and related facts [8].)

**And many rounds at once?** Conversations over a network are slow. It would be nice to play all rounds of the coloring protocol at the same time: Ada sends all boxes, Ben asks for one edge in each round, and Ada opens them all. The soundness stays. But our simulator would have to guess *all* questions at once. For *k* rounds, it needs $`m^k`$ tries. Is this only a weakness of our proof? Goldreich and Hugo Krawczyk showed: suppose that a protocol with a tiny error is zero knowledge, and that the simulator uses *V*\* only as a *black box*: it may run it and put it back, but not read its program. If the protocol has three messages, or any fixed number of messages in which the honest *V* sends only its coins (as in ours), then the language is in BPP [9]. So one needs other protocols. They exist: there, *V* first locks its questions into boxes of its own.

### Check yourself

1. A program calculates *c* = hash(*g*, *y*, *t*) and forgets the *message*. What can Eve do?
2. Step 2 of Theorem 39.7 fails for the coloring protocol. Why? (Take the boxes, the questions, and the openings from the simulator.)
3. A signature (*t*, *s*) convinces everybody, also Carl. Is it zero knowledge in the sense of Definition 39.1?

<details><summary>Answers</summary>

1. She takes one signature of Ada and puts it under another message. It is still right.
2. There, the questions of *V* belong to the conversation. The simulator chooses the questions and the boxes together. If the verifier now asked *new* questions, the boxes would not fit. With only one message, there is no question that could come first.
3. No. If anybody could make such a pair alone, it would not be a signature. In the random oracle model, one uses another definition, in which the simulator may also choose the values of the hash function.

</details>

## From idea to use

**The idea.** The paper of Goldwasser, Micali, and Rackoff was first presented in 1985 [1]. It introduced interactive proofs *and* zero knowledge. Goldreich, Micali, and Wigderson showed in 1986 that all of NP can be proved in this way [10].

**Is the coloring protocol used?** No. Let us calculate why. Take a graph with 1,000 vertices and 5,000 edges, and an error of at most $`2^{-40}`$. This needs 138,630 rounds. In each round, 2,000 bits are committed. With seeds of 128 bits, one box has 384 bits, or 48 bytes. Together: 13.3 gigabytes. And a real statement, such as "this payment follows the rules", would become a graph with millions of vertices.

<figure>
<img src="../figures/fig39-8.svg" width="680" alt="Sizes on a logarithmic scale: 64 bytes for a signature, 192 bytes for a proof of Groth, 13.3 gigabytes for the coloring protocol.">
<figcaption><b>Figure 39.8</b> The price of three ways. The scale is logarithmic. The three do not prove the same type of statement, and they need different assumptions.</figcaption>
</figure>

**Schnorr's protocol is everywhere.** Signatures of the type **Ed25519** are "a variant of Schnorr's signature system", says their standard RFC 8032 from 2017 [11]. They are used for logging in to servers, among many other things. The number *r* is not random there. It is a hash of a part of the secret key and of the message. So the mistake of Sony cannot happen by a broken source of random numbers. Bitcoin accepts Schnorr signatures with 64 bytes since the block number 709,632, in November 2021 [12]. All these systems use *elliptic curves* in the place of the numbers modulo *p*, because shorter numbers are enough there. A large quantum computer would break all of them.

**Short proofs for large statements.** Modern systems do not go through a coloring. They write the calculation as a circuit or as equations (Chapter 35), and combine this with cryptography. The digital currency **Zcash** uses proofs of Groth with 192 bytes since its version *Sapling* of October 2018 [13]. Each proof says: "this payment uses money that exists and was not spent before, and no money was created", without the sum, the sender, or the receiver. These are not proofs in the sense of Chapter 32. They are sound only against provers that are too slow to break the cryptography. (One calls them **arguments**.) Groth's proofs also need secret random numbers at the start, which must be deleted. Whoever keeps them can make false proofs. Newer systems do not need this.

**Your age without your name.** In July 2025, Google published the source code of a library with which a person can prove to be over 18 and show nothing else [14]. The interesting part is what it proves: "I have an identity document with a correct signature of the state, and the date of birth in it is early enough." So the offices that sign the documents need not change anything. Its method is described in a paper of Matteo Frigo and abhi shelat [15]. It combines the *sum-check protocol* of Chapter 32 with commitments. So an idea from the proof of IP = PSPACE now runs on telephones. The European Union plans digital identity wallets, and encourages its members to use such techniques.

**What the mathematics does not promise.** Zero knowledge speaks about the messages of the protocol. The website still sees your network address. A friend may borrow your telephone. And the statement itself may say too much: "I am older than 18" every day for a year shows your birthday on the day when it becomes true. Also, the program must prove the right statement. Most real mistakes are there, not in the theorems.

## Summary

- Zero knowledge means: for each verifier, there is a simulator that writes the same conversation without the secret. The simulator may put the verifier back into an earlier state. A real cheater cannot.
- The renaming protocol for isomorphic graphs is perfect zero knowledge: the first message does not show the guess of the simulator.
- With commitments, 3-COLORING has a proof with computational zero knowledge. The proof goes from the real conversation to the simulated one, and changes one locked bit at a time. By NP-completeness, all of NP has such proofs.
- "To know" means that the secret can be calculated from the program. In Schnorr's protocol, two answers to one first message give the secret. This proves the theorem, and it breaks systems that repeat a random number.
- A hash function can ask the questions. It must see the complete statement. A single message without any such help has zero knowledge only for languages in BPP.

*To read more.* Arora and Barak give the definition and the protocol for isomorphic graphs in Chapter 9. Goldreich's *Foundations of Cryptography* [16] has the complete theory, with all details, in a chapter of its own. We leave out: how to compose protocols, zero knowledge when many conversations run at the same time, quantum verifiers, and how modern short proofs work inside.

## Lab 39: Prove it and show nothing

**Goal.** Build the coloring protocol and its simulator, and steal a key from careless signatures. **Time:** about 4 hours. You can stop after each part. **Files:** [lab-39.zip](https://leorium.com/toc/downloads/lab-39.zip). Unpack it, and open a terminal in its folder.

```bash
sh run.sh
```

The locked boxes and the numbers in this lab are toys. Never use your own code for real secrets.

**Part 1. Predictions (10 minutes).** Fill in `predict.h`.

**Part 2. One round (40 minutes).** Write `lock_colors` for the prover and `round_ok` for the verifier.

**Part 3. Cheating (30 minutes).** Find the best way to cheat for small graphs, and the number of rounds that stops it.

**Part 4. The simulator (45 minutes).** Write `simulate`. The test program uses honest and dishonest verifiers. It compares the colors that you show with real ones.

**Part 5. Schnorr (60 minutes).** Write the prover, the verifier, the program that finds the secret from two answers, and the program that writes a conversation without the secret. *Hint:* products have up to 122 bits. The type `wide` can hold them.

**Part 6. Two mistakes (45 minutes).** Find a key in a list with 300,000 signatures, and make a false proof against a hash that forgets *y*.

**Questions to answer afterward.** (a) Your function `simulate` makes right rounds for a graph with *no* coloring, too. Try to use it in the place of an honest prover. Where exactly does it fail? (b) Why does `find_key` need two *different* questions? (c) `pretend` and `forge` both make right conversations without the secret. Why does only one of them break something?

<details><summary>Solution and answers (open after trying)</summary>

```c
void lock_colors(const Graph *g, const int *coloring, int *color, num *salt, Boxes *x) {
    static const int name[6][3] = { { 0, 1, 2 }, { 0, 2, 1 }, { 1, 0, 2 }, { 1, 2, 0 }, { 2, 0, 1 }, { 2, 1, 0 } };
    const int *to = name[below(6)];
    for (int v = 0; v < g->n; v++) { color[v] = to[coloring[v]]; salt[v] = coins(64); x->box[v] = lock(color[v], salt[v]); }
}
int round_ok(const Graph *g, const Boxes *x, int e, const Opening *o) {
    const int v[2] = { g->a[e], g->b[e] };
    for (int i = 0; i < 2; i++) if (o->color[i] < 0 || o->color[i] > 2 || lock(o->color[i], o->salt[i]) != x->box[v[i]]) return 0;
    return o->color[0] != o->color[1];
}
```

```c
int best_cheat(const Graph *g) {
    int most = 0; long all = 1; for (int v = 0; v < g->n; v++) all *= 3;
    for (long k = 0; k < all; k++) {
        int c[12]; long r = k; for (int v = 0; v < g->n; v++) { c[v] = (int)(r % 3); r /= 3; }
        int good = 0; for (int e = 0; e < g->m; e++) good += c[g->a[e]] != c[g->b[e]];
        if (good > most) most = good;
    }
    return most;
}
long rounds(int good, int m, int bits) {
    long k = 0; double pass = 1; int halves = 0;        /* the true probability is pass / 2^halves */
    while (halves < bits && !(good == 0 && k > 0)) {
        pass *= (double)good / m; k++;
        while (pass <= .5 && halves < bits) { pass *= 2; halves++; if (pass == 0) break; }
    }
    return k;
}
```

```c
int simulate(const Graph *g, int (*ask)(void *state, const Graph *g, const Boxes *x), void *state, Round *out) {
    for (long t = 0; t < 60L * g->m; t++) {
        const int guess = below(g->m), first = below(3), second = (first + 1 + below(2)) % 3; num salt[MAX_N];
        for (int v = 0; v < g->n; v++) { salt[v] = coins(64); out->x.box[v] = lock(v == g->a[guess] ? first : v == g->b[guess] ? second : 0, salt[v]); }
        if (ask(state, g, &out->x) != guess) continue;  /* bad luck: forget this try */
        out->e = guess; out->o = (Opening){ { first, second }, { salt[g->a[guess]], salt[g->b[guess]] } }; return 1;
    }
    return 0;
}
```

```c
static num times(num a, num b, num m) { return (num)((wide)a * b % m); }
static num raise(num b, num e, num m) { num r = 1; for (b %= m; e; e >>= 1, b = times(b, b, m)) if (e & 1) r = times(r, b, m); return r; }
static num exponent(void) { num r; do r = coins(60); while (r >= Q); return r; }        /* uniform from 0 to Q - 1 */
static num minus(num a, num b) { return a >= b ? a - b : a + Q - b; }                   /* modulo Q */
static num inverse(num a, num m) { return raise(a, m - 2, m); }                         /* Fermat, for a prime m */

num power(num b, num e) { return raise(b, e, P); }
Talk answer(num x, num c) { const num r = exponent(); return (Talk){ power(G, r), c, (num)(((wide)c * x + r) % Q) }; }
int talk_ok(num y, Talk k) { return k.t > 0 && k.t < P && k.c < Q && k.s < Q && power(G, k.s) == times(k.t, power(y, k.c), P); }
num secret(Talk a, Talk b) { return times(minus(a.s, b.s), inverse(minus(a.c, b.c), Q), Q); }
Talk pretend(num y) { const num c = exponent(), s = exponent(); return (Talk){ times(power(G, s), inverse(power(y, c), P), P), c, s }; }
```

```c
static int by_t(const void *a, const void *b) { const Talk *x = a, *y = b; if (x->t != y->t) return x->t < y->t ? -1 : 1; return (x->c > y->c) - (x->c < y->c); }
num find_key(const Talk *list, int n) {
    Talk *a = malloc(((size_t)n + 1) * sizeof *a); num x = Q; if (!a) exit(1);
    if (n > 0) memcpy(a, list, (size_t)n * sizeof *a);
    qsort(a, (size_t)n, sizeof *a, by_t);
    for (int i = 1; i < n && x == Q; i++) if (a[i].t == a[i - 1].t && a[i].c != a[i - 1].c) x = secret(a[i], a[i - 1]);
    free(a); return x;
}
Talk forge(num t, num *y) {                             /* choose s first. Then t y^c = G^s is an equation for y. */
    const num c = weak_hash(t); num s;
    do { s = exponent(); *y = power(times(power(G, s), inverse(t, P), P), inverse(c, Q)); } while (*y == 1);
    return (Talk){ t, c, s };
}
```

The predictions are 1, 0, 100, 7, and 0. For the first one: with only one bad edge of 100, the verifier notices it with 1 percent. For the fourth one: *x* = (4 − 6)/(3 − 8) = (−2)/(−5) = 2/5 = 2 · 9 = 18 = 7 modulo 11.

(a) It must send the boxes before it knows the question. If the question is not its guess, it must throw the round away. A real verifier does not go back. It would see a prover that stops, and refuse. (b) With the same *t* and the same *c*, both answers are equal. This is one equation for two unknowns, *r* and *x*. (c) `pretend` chooses *c* itself. Nobody who asks his own questions, or calculates *c* with a hash, is impressed by it. `forge` gives a pair that passes the complete check of a real verifier, the one with the weak hash.

</details>

## Quiz 39

Allow two hours, on paper. Questions 3, 5, 7, and 8 are standard exercises in this field. You find similar ones in [16].

1. For each sentence, name the property (completeness, soundness, zero knowledge) that is violated. (a) A prover without a coloring is accepted. (b) The verifier can print the coloring after the conversation. (c) A prover that has a coloring and follows all rules is refused in half of all conversations.
2. True or false? (a) If P = NP, every language in NP has a perfect zero-knowledge proof. (b) After a zero-knowledge proof, the verifier does not know whether the statement is true. (c) In the coloring protocol, a verifier that sees all *mn* rounds sees each edge many times and can put the coloring together. (d) If a simulator exists for the honest verifier, then the protocol is zero knowledge.
3. A path that visits every vertex exactly once and returns to its start is a Hamiltonian cycle. Ada knows one in the graph *G* with *n* vertices. In one round, she renames the vertices at random, and commits to each entry (0 or 1) of the table of edges of the renamed graph. Ben sends a bit. For 0, she opens everything and shows the renaming. For 1, she opens only the *n* entries of the cycle. (a) Show that a cheater passes one round with probability at most 1/2 if the boxes are binding. (b) Describe the simulator.
4. *Find the mistake.* "The simulator convinces every verifier without knowing a coloring, and also for graphs without coloring. So the protocol is not sound."
5. In the isomorphism protocol, Ada's source of random numbers is broken, and she sends the same *H* in two rounds. What can Ben do?
6. A programmer changes the coloring protocol. "To save time, the prover commits once, and then the verifier asks for *k* random edges, one after the other." Is it still sound? Is it still zero knowledge?
7. Let *g* and *h* be two numbers whose powers modulo *p* repeat after exactly *q* steps, where *q* is a prime. Public are *y* = $`g^x`$ and *z* = $`h^{x}`$. Ada wants to prove that the same *x* was used in both, without showing it. She sends $`t_1 = g^r`$ and $`t_2 = h^r`$, gets *c*, and answers *s* = *r* + *cx*. (a) What does Ben check? (b) Let *y* = $`g^x`$ and *z* = $`h^{x'}`$ with *x* ≠ *x*′. Show that for each pair ($`t_1`$, $`t_2`$), at most one *c* has a right answer.
8. All *k* rounds of the coloring protocol are played at once. (a) How many tries does our simulator need on average for *m* = 10 and *k* = 20? (b) Why is the protocol with one round after the other not affected?
9. To save the random numbers, a program for Schnorr signatures uses *r* = hash(message). Show how to find *x* from one signature. How does Ed25519 avoid this?
10. A company writes: "Our app proves with zero knowledge that you are over 18, so the shop learns nothing else about you." Name three things that the shop, or somebody else, may still learn or abuse.
11. *Find the mistake.* Somebody writes step 9 of Theorem 39.4 like this: "If the bit is not at an end of the guessed edge, the attacker *always* takes the box of the sender." Look at one hidden vertex with the old color 2, and at the lower bit of its new color. Suppose that *D* can look into boxes and knows the renaming. If *H* has the bit 1 there, *D* says what is in the box. If *H* has the bit 0, *D* says the opposite of what is in the box for two of these four renamings, and 0 for the other two. Calculate the probability that *D* says 1 for $`H_{i-1}`$ and for $`H_i`$. What does this attacker see, and why is it useless?
12. In the proof of Theorem 39.4, which step fails if the attackers do not get extra words?
13. In the proof of Theorem 39.7, the program runs *V* with *new* coins on the message of the simulator. Why not with the coins that the simulator wrote down?

<details><summary>Answers</summary>

1. (a) Soundness. (b) Zero knowledge. (c) Completeness.
2. (a) True. Then *V* decides alone, and the prover sends nothing. (b) False. It is convinced of exactly this. It learns nothing *besides* it. (c) False. The names of the colors are new in each round. So "edge 5 has the colors 0 and 2" in one round and "edge 6 has 0 and 1" in another one do not belong together. (d) False. Definition 39.1 demands a simulator for each *V*\*. For example, take the language of *all* words. The honest *V* sends 0, gets the answer 0, and accepts. This conversation is easy to simulate. But the prover has one more rule: if *V* sends 1, *P* answers whether the word *w* is in HALT. (By Definition 32.2, a prover may do this.) A dishonest *V*\* sends 1. A perfect simulator for this *V*\* would decide HALT, and no program can do this. (For Schnorr's protocol, we have a simulator only for the honest verifier. This does not show that it is broken.)
3. (a) Suppose that the boxes allow right answers for both bits. By the answer to 0, the boxes contain a renaming of *G*. By the answer to 1, the *n* opened ones form a cycle through all vertices. So the renamed graph has a Hamiltonian cycle, and *G* has one, too. So if *G* has none, at most one of the bits has a right answer. (b) Guess the bit. For 0, rename *G* at random and commit to it honestly. For 1, commit to a random cycle through all *n* vertices, and to 0 everywhere else. If *V*\* asks for the other bit, put it back and try again. For the guess 1, the boxes with 0 instead of the true entries are never opened, so the hiding property covers them. About 2 tries are necessary.
4. The simulator does not convince a verifier. It runs the program *V*\* itself, and sets it back after a wrong guess. A verifier on another computer cannot be set back. In the conversation, the boxes come *before* the question.
5. He asks 1 in the first of the two rounds and 0 in the second one, and gets *π* and *πφ*. He calculates $`\pi^{-1}(\pi\varphi) = \varphi`$. This is the secret. (If $`G_1`$ looks the same after some renaming of its own vertices, Ada may use another *π* for the same *H*. Then Ben gets another isomorphism between the two graphs. It is just as good for him.)
6. It is still sound: the boxes are fixed, and each random edge finds a bad one with a probability of at least 1/*m*. It is not zero knowledge. All openings use the same names of the colors. After some questions, the verifier has the whole coloring.
7. (a) $`g^s = t_1y^c`$ and $`h^s = t_2z^c`$. (b) Suppose that *c* and *c*′ both have right answers *s* and *s*′. From the first equations, as in Theorem 39.6(b): *s* − *s*′ = *x*(*c* − *c*′). From the second ones: *s* − *s*′ = *x*′(*c* − *c*′). Since *c* ≠ *c*′, *x* = *x*′, a contradiction. So a false claim passes with a probability of at most 1/*q*.
8. (a) $`10^{20}`$. (b) There, the simulator saves the state after each successful round. A wrong guess costs only this one round. So the numbers of tries are added, not multiplied: 200 on average.
9. Everybody can calculate *r* = hash(message) and *c*. Then *x* = (*s* − *r*)/*c* modulo *q* (if *c* ≠ 0). In Ed25519, a secret part of the key goes into the hash together with the message, so nobody else can calculate *r*. It repeats only if the message is the same, and then *c* is the same, too.
10. For example: the network address and the model of the telephone; the time and place of the visit; that two visits come from the same telephone, if the app sends some fixed number; which state signed the document, if the statement says it. A younger person may use a telephone of an adult. And the program may contain a mistake, for example a hash that forgets a part of the statement.

11. The lower bit is 1 only for the new color 1, which is the case for 2 of the 6 renamings. For $`H_{i-1}`$, the box contains the bit of *H*: 2/6 · 1 + 2/6 · 1 + 2/6 · 0 = 2/3. For $`H_i`$, it contains 0: 0 + 2/6 · 1 + 0 = 1/3. So *D* sees a large difference. But the attacker compares other things: always 1 in the box, or always 0. For 1: 2/6 · 1 + 2/6 · 0 = 1/3. For 0: 0 + 2/6 · 1 = 1/3. Its advantage is 0. If *H* has the bit 0 and the sender has 1, the run is neither $`H_{i-1}`$ nor $`H_i`$. The right attacker uses the sender's box only if *H* has the bit 1.

12. Step 9. To imitate $`H_i`$, the attacker needs a right coloring, and no fast program may be able to find one. (It also needs *i*, *w*, and *z* for the worst case. Theorem 38.10 would then say nothing about the difference.)

13. The simulator may choose the coins and the message *together*, so that they fit. For a word outside of *L*, it could write down coins for which *V* accepts by mistake. The soundness only says something about coins that are independent of the message.

If you missed question 1 or 2, reread Section 39.2; for 3, 4, and 6, 39.1 and 39.3; for 5, 39.2; for 11 and 12, 39.3; for 7 and 9, 39.4; for 8 and 13, 39.5; and for 10, "From idea to use".

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| zero-knowledge proof | 零知識證明 | simulator | 模擬器 |
| view (of the verifier) | （驗證者的）視圖 | computational zero knowledge | 計算零知識 |
| proof of knowledge | 知識證明 | digital signature | 數位簽章 |
| hash function | 雜湊函數 | random oracle | 隨機預言機 |
| argument | 論證（計算可靠的證明） | discrete logarithm | 離散對數 |

## References

1. Shafi Goldwasser, Silvio Micali, and Charles Rackoff, "The Knowledge Complexity of Interactive Proof Systems", *SIAM Journal on Computing* 18(1), 1989, pp. 186–208. (First presented in 1985.) [doi:10.1137/0218012](https://doi.org/10.1137/0218012).
2. Michael Ben-Or, Oded Goldreich, Shafi Goldwasser, Johan Håstad, Joe Kilian, Silvio Micali, and Phillip Rogaway, "Everything Provable is Provable in Zero-Knowledge", *CRYPTO* 1988, pp. 37–56. [doi:10.1007/0-387-34799-2_4](https://doi.org/10.1007/0-387-34799-2_4).
3. Claus P. Schnorr, "Efficient Signature Generation by Smart Cards", *Journal of Cryptology* 4(3), 1991, pp. 161–174. (First presented in 1989.) [doi:10.1007/BF00196725](https://doi.org/10.1007/BF00196725).
4. "Elliptic Curve Digital Signature Algorithm", *Wikipedia*, section "Security". [en.wikipedia.org](https://en.wikipedia.org/wiki/Elliptic_Curve_Digital_Signature_Algorithm). Read in December 2026.
5. Amos Fiat and Adi Shamir, "How To Prove Yourself: Practical Solutions to Identification and Signature Problems", *CRYPTO* 1986, pp. 186–194. [doi:10.1007/3-540-47721-7_12](https://doi.org/10.1007/3-540-47721-7_12).
6. David Bernhard, Olivier Pereira, and Bogdan Warinschi, "How Not to Prove Yourself: Pitfalls of the Fiat-Shamir Heuristic and Applications to Helios", *ASIACRYPT* 2012, pp. 626–643. [doi:10.1007/978-3-642-34961-4_38](https://doi.org/10.1007/978-3-642-34961-4_38).
7. Jim Miller, "Coordinated disclosure of vulnerabilities affecting Girault, Bulletproofs, and PlonK", Trail of Bits, April 13, 2022. [blog.trailofbits.com](https://blog.trailofbits.com/2022/04/13/part-1-coordinated-disclosure-of-vulnerabilities-affecting-girault-bulletproofs-and-plonk/).
8. Oded Goldreich and Yair Oren, "Definitions and Properties of Zero-Knowledge Proof Systems", *Journal of Cryptology* 7(1), 1994, pp. 1–32. [doi:10.1007/BF00195207](https://doi.org/10.1007/BF00195207).
9. Oded Goldreich and Hugo Krawczyk, "On the Composition of Zero-Knowledge Proof Systems", *SIAM Journal on Computing* 25(1), 1996, pp. 169–192. [doi:10.1137/S0097539791220688](https://doi.org/10.1137/S0097539791220688).
10. Oded Goldreich, Silvio Micali, and Avi Wigderson, "Proofs that Yield Nothing But Their Validity or All Languages in NP Have Zero-Knowledge Proof Systems", *Journal of the ACM* 38(3), 1991, pp. 690–728. (First presented in 1986.) [doi:10.1145/116825.116852](https://doi.org/10.1145/116825.116852).
11. Simon Josefsson and Ilari Liusvaara, "Edwards-Curve Digital Signature Algorithm (EdDSA)", RFC 8032, January 2017. [rfc-editor.org](https://www.rfc-editor.org/rfc/rfc8032).
12. Pieter Wuille, Jonas Nick, and Anthony Towns, "Taproot: SegWit version 1 spending rules", BIP 341. [github.com/bitcoin/bips](https://github.com/bitcoin/bips/blob/master/bip-0341.mediawiki). The signatures are described in BIP 340.
13. Electric Coin Company, "Sapling Activation Complete", October 2018. [electriccoin.co](https://electriccoin.co/blog/sapling-activation-complete). For the size of the proofs, see reference 12 of Chapter 35.
14. Google, "Opening up 'Zero-Knowledge Proof' technology to promote privacy in age assurance", July 3, 2025. [blog.google](https://blog.google/technology/safety-security/opening-up-zero-knowledge-proof-technology-to-promote-privacy-in-age-assurance/).
15. Matteo Frigo and abhi shelat, "Anonymous credentials from ECDSA", Cryptology ePrint Archive, paper 2024/2010. [eprint.iacr.org](https://eprint.iacr.org/2024/2010).
16. Oded Goldreich, *Foundations of Cryptography*, volume 1, Cambridge University Press, 2001, Chapter 4. [doi:10.1017/CBO9780511546891](https://doi.org/10.1017/CBO9780511546891).
