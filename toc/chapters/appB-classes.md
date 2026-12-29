# Appendix B. A map of the classes

The book meets about twenty classes of languages. This appendix puts them into one picture. It also collects what would follow if some of the open questions were answered.

## B.1 The map

<figure>
<img src="../figures/figB-1.svg" width="680" alt="Map of the classes, from the regular languages at the bottom to the recognizable languages at the top. Each line is a proved inclusion with the number of its theorem. Thick lines are proper inclusions.">
<figcaption><b>Figure B.1</b> A line means: the lower class is a part of the upper one. The number is the theorem. Lines without a number follow from the definitions. A thick line means that they are proved to be different. A thin line means that nobody has proved this for these two neighbors.</figcaption>
</figure>

Some notes on the lines:

- *Regular languages and L.* A finite automaton is a machine that uses no work cell at all. The language of all words $`0^n1^n`$ is in L (count, with a binary counter) but it is not regular.
- *Context-free languages and P.* The language of all words $`a^nb^nc^n`$ is in P but not context-free (Theorem 10.6).
- *EXP and the decidable languages.* Theorem 19.12 gives a decidable language that needs more time than $`2^{n^k}`$ for every *k*. Use the clock $`2^{2^n}`$, and $`2^{2^{n/2}}`$ (rounded up) as the smaller function.
- *BPP and P/poly.* P/poly contains undecidable languages, and BPP does not. So P/poly does not fit between the other classes. The circuit classes NC and P/poly are defined for languages over {0, 1}.
- Some true inclusions are not in the picture, because this book does not prove them. Two examples: the polynomial hierarchy can be decided in polynomial time with help from #SAT (Theorem 29.10, cited), and BQP is a part of PP. (We mention this only here. Leonard Adleman, Jonathan DeMarrais, and Ming-Deh Huang proved it in 1997 [1].)

Look at the middle of the picture. From L to PSPACE, there is *no* thick line between neighbors. All of these classes could still be equal in many combinations. This book proves two brackets: somewhere between NL and PSPACE there is a real step, and somewhere between P and EXP, too. (The first one can be made a little smaller: NC ≠ PSPACE, because a circuit of NC can be evaluated with $`(\log n)^i`$ cells for some *i*, and then Theorem 25.5 helps.)

## B.2 What each class means

| Class | In one sentence | A typical member | Hardest members |
|---|---|---|---|
| regular | finite memory, one pass | "contains 101" | |
| context-free | one stack | brackets that match | |
| L | a constant number of pointers and counters | $`0^n1^n`$ | |
| NL | the same, with guesses | PATH | PATH (25.9) |
| NC | a small circuit with a depth of $`(\log n)^i`$ | adding numbers | |
| P | polynomial time | all context-free languages (19.9) | CIRCUIT-VALUE (30.10) |
| ZPP, RP, BPP | polynomial time with coins: never wrong; wrong on one side; wrong on both sides | primes, in coRP (28.8) | none is known |
| NP | "yes" has a short certificate | FACTOR | SAT (20.9), Appendix C |
| coNP | "no" has a short certificate | FACTOR | UNSAT (22.2) |
| $`\Sigma_2^P`$ \| there is ..., such that for all ... \| all of BPP (28.9) \| QSAT$`_2`$ (26.3) |
| PH | a fixed number of changes between "there is" and "for all" | all levels | none, unless it falls (26.4) |
| PP | more than half of the words say yes | all of NP (29.9) | |
| BQP | polynomial time on a quantum computer | all of BPP (41.8) | |
| PSPACE | polynomial memory; games; interactive proofs | "do two regular expressions differ?" | TQBF (25.7), ALL-WORDS (25.12) |
| EXP | time $`2^{n^k}`$ | halting with a time limit (19.14) | |
| P/poly | small circuits, one for each length, and nobody asks who builds them | all of BPP (30.6) | |
| decidable | some machine always gives the right answer | every class above, except P/poly | |
| recognizable | a machine says yes, or perhaps never answers | HALT (13.4) | HALT (Quiz 14, question 6) |

An empty cell means only that this book does not name a hardest member. Some of these classes have one: EXP, for example, has many. "Hardest" always needs a notion of translation. For NL and P, it is ≤ₗ. For NP and above, it is ≤ₚ. For the recognizable languages, it is the reduction of Chapter 14.

## B.3 If ..., then ...

Nearly all we know about the open questions has the form "if one thing is so, then so is another". These sentences are proved.

| If ... | then ... | Theorem |
|---|---|---|
| one NP-complete language is in P | P = NP | 20.7 |
| P = NP | PH = P, and BPP = P, and there are no one-way functions | 26.4, 28.10, 37.3 |
| one NP-complete language is in coNP | NP = coNP | 22.2 |
| FACTOR is NP-complete | NP = coNP | 22.3 |
| P ≠ NP | some languages in NP are neither in P nor NP-complete (cited) | 21.9 |
| P ≠ NP | TSP has no program with polynomial time and a constant factor | 34.4 |
| PH = PSPACE | PH is equal to one of its levels | 26.4 |
| NP ⊆ P/poly | PH = $`\Sigma_2^P`$ | 30.7 |
| PATH is in L | L = NL | 25.9 |
| a P-complete language over {0, 1} is in NC | NC contains every language over {0, 1} that is in P | 30.11 |
| a function with time $`2^{kl}`$ is so hard that no circuit of size $`2^{cl}`$ can guess it clearly better than a coin | BPP = P | 40.7 |
| a language with time $`2^{kn}`$ needs circuits of size $`2^{cn}`$ (only for the worst inputs) | BPP = P (cited) | 40.8 |

Use such a table in both directions. If you do not believe the right side, do not try to prove the left side. A person who shows that FACTOR is NP-complete has also shown NP = coNP. So either this is a great discovery, or there is a mistake.

## References

1. Leonard M. Adleman, Jonathan DeMarrais, and Ming-Deh A. Huang, "Quantum Computability", *SIAM Journal on Computing* 26 (5), 1997, pp. 1524–1540. [doi:10.1137/S0097539795293639](https://doi.org/10.1137/S0097539795293639).
