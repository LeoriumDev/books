# Appendix A. Notation and mathematics

This appendix has two tables. The first one says what a sign means and where it is explained. The second one says where the book teaches a tool from mathematics, and where the tool is used in an important proof. Use it if a later chapter says "by Theorem 27.9" and you do not remember what that was.

## A.1 Signs

| Sign | Meaning | Explained in |
|---|---|---|
| *a* ⇒ *b* | if *a*, then *b* | Section 2.1 |
| ∃*x*, ∀*x* | there is an *x*; for all *x* | Section 2.3 |
| ∧, ∨, ¬ | and, or, not (the words are in Section 2.1) | Sections 18.1, 20.3 |
| *x* ∈ *A*, *A* ⊆ *B* | *x* is in *A*; each element of *A* is in *B* (*A* = *B* is allowed) | Section 2.4 |
| *A* ∪ *B*, *A* ∩ *B*, *A* ∖ *B* | in one of them; in both; in *A* but not in *B* | Section 2.4 |
| ∅ | the empty set | Section 2.4 |
| \|*w*\| | the length of the word *w*. For a set, the number of its elements | Section 1.2 |
| ε | the empty word. In chapters on probability and approximation, *ε* is a small number > 0 | Section 1.2 |
| Σ, Σ\* | an alphabet; the set of all words over it | Section 1.2 |
| *KL*, *L*\* | a word of *K* and then a word of *L*; any number of words of *L*, one after the other | Chapter 5 |
| δ(*q*, *a*) | the next state of an automaton | Section 4.1 |
| *A* → α | a rule of a grammar | Section 9.1 |
| *O*(*f*), *o*(*f*) | at most a constant times *f*, for large *n*; smaller than each constant part of *f*, for large *n* | Section 3.5 |
| Ω(*f*), Θ(*f*) | at least a constant times *f*, for large *n*; both *O*(*f*) and Ω(*f*) | Section 3.5 |
| log *n* | the logarithm to the base 2, if nothing else is said. For ln, the base is *e* = 2.718... | Section 3.5 (log), here (ln) |
| ⌊*x*⌋, ⌈*x*⌉ | the largest whole number that is at most *x*; the smallest one that is at least *x* | here |
| $`M_c`$, *c*#*w* | the machine with the code *c*; a code and an input | Section 13.1 |
| *K* ≤ *L* | reduction: a machine translates questions about *K* into questions about *L* | Section 14.1 |
| *K* ≤ₚ *L*, *K* ≤ₗ *L* | the translation needs polynomial time; it needs logarithmic space | Sections 20.2, 25.5 |
| TIME(*f*), SPACE(*f*) | what can be decided with a constant times *f*(*n*) steps, or cells | Sections 19.1, 25.1 |
| $`\Sigma_k^P`$, $`\Pi_k^P`$ | the levels of the polynomial hierarchy | Section 26.1 |
| $`\mathrm{NP}^A`$ | NP with help: questions about *A* are answered in one step | Section 26.3 |
| P(*A*), E(*X*), Var(*X*) | probability, expected value, variance | Sections 27.1, 27.2 |
| gcd(*a*, *b*) | the greatest common divisor | Section 27.3 |
| *a* ≡ *b* (mod *m*) | *a* and *b* have the same remainder | Section 27.3 |
| $`\mathbb{Z}_m`$, $`\mathbb{Z}_m^\ast`$, $`\mathbb{F}_p`$ | the numbers 0 to *m* − 1; those with an inverse; the same as a field, if *p* is a prime | Sections 27.3, 27.6 |
| *a* · *x* | the sum of the products $`a_i x_i`$ | Section 27.5 |
| *x* ⊕ *y* | exclusive or, bit by bit. This is + in $`\mathbb{F}_2`$ | Section 28.5 |
| \|*x*⟩ | the state of a quantum machine that is surely in *x* | Section 41.1 |

## A.2 Tools

| Tool | Taught in | One important use |
|---|---|---|
| Contrapositive, De Morgan's laws | Theorems 2.1 to 2.4 | every "not regular" and "not in P" |
| Induction, strong induction | Theorems 3.1, 3.3 | nearly every proof about words |
| Invariants | Section 3.2 | loops of programs (Chapter 23) |
| Walks and paths in graphs | Lemma 3.9 | questions about automata (Theorem 6.8) |
| Pigeonhole principle | Theorem 3.10 | the pumping lemma (Theorem 6.4), too few messages (Chapter 31) |
| Growth of functions | Section 3.5, Theorem 3.13 | the time hierarchy (Theorem 19.12) |
| Countable, not countable, diagonal | Theorems 3.14, 3.15 | the halting problem (Theorem 13.4) |
| Union bound, cases, independence | Theorem 27.2 | amplification (Chapter 28) |
| Markov and Chebyshev | Theorem 27.3 | samples that are only pairwise independent (Theorem 27.4) |
| Hoeffding's bound | Theorem 27.5 | errors of $`2^{-100}`$ from about 1,250 runs (Section 27.2) |
| Greatest common divisor, inverses | Theorems 27.6, 27.7 | keys (Chapter 38) |
| Fields, polynomials with few roots | Definition 27.8, Theorem 27.9 | IP = PSPACE (Theorem 33.5) |
| Linear equations, random vectors | Theorems 27.10, 27.11 | a hidden bit (Chapter 37), few coins (Chapter 40) |
| Chinese remainder theorem | Theorem 27.12 | tests for primes (Chapter 28) |
| Powers and square roots modulo *m* | Theorem 27.13 | tests for primes (Theorem 28.8) |
| Polynomials with many variables | Theorem 28.5 | are two formulas equal? (Section 28.3) |
| Rank of a table | Section 31.3 | lower bounds for messages (Theorem 31.7) |
| Fourier coefficients | Section 35.2 | the linearity test (Theorem 35.3) |
| Lists of complex numbers, maps that keep the length | Sections 41.1, 41.2 | quantum circuits |

A tool that is missing here is explained where it is used.
