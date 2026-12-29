# Appendix C. A catalog of reductions

A reduction is a small invention. After twenty of them, one sees that the same few ideas return. This appendix lists the most important reductions of the book with their ideas. Use it as a place to look for a starting point if you want to prove that your own problem is hard.

## C.1 Undecidable problems

<figure>
<img src="../figures/figC-1.svg" width="700" alt="Tree of the undecidable problems: the diagonal argument gives HALT and ACCEPT, and arrows lead to all other problems, with theorem numbers.">
<figcaption><b>Figure C.1</b> Only one problem is attacked directly, with the diagonal method. All others get their hardness from it.</figcaption>
</figure>

| From | To | The idea | Theorem |
|---|---|---|---|
| ACCEPT, HALT | questions about what a program does | write a new program that runs the old one first and then does something visible | 14.3 to 14.5 |
| HALT | programs with two counters | the whole situation of a machine becomes one number | 14.6 |
| complement of ACCEPT | does a grammar produce every word? | the words that are *not* records of a run | 14.8 |
| ACCEPT | rewriting | a step of the machine is a change near the head | 15.2 |
| rewriting | Post's tiles | the bottom is one step ahead, and the top must follow | 15.5 |
| Post's tiles | ambiguity | one variable produces the tops, another one the bottoms | 15.6 |
| *not* halting on the empty tape | squares with a given one | each row of squares is a situation | 15.7 |
| two counters | terms | numbers and loops as functions | 16.12 |
| rewriting | valid formulas | letters become functions, and "can be reached" becomes a relation | 18.7 |

**Which one should you start from?** If your problem contains *programs*, use HALT. If it contains *words and local rules*, use rewriting. If two things must *agree*, use Post's tiles. If it is about a *plane or a grid*, use squares.

## C.2 NP-hard problems

<figure>
<img src="../figures/figC-2.svg" width="700" alt="Tree of the NP-hard problems: every language in NP leads to SAT, then to 3-SAT, and from there to nine other problems and to counting problems, with theorem numbers.">
<figcaption><b>Figure C.2</b> 3-SAT is the center, because its clauses are small. For the counting problems, the number of solutions must be kept, or one must be able to calculate it back.</figcaption>
</figure>

| From | To | The idea | Theorem |
|---|---|---|---|
| any language in NP | SAT | a table of the run; each clause looks at a small window | 20.9 |
| SAT | 3-SAT | cut a long clause; new variables carry "somebody else will do it" | 20.10 |
| 3-SAT | CLIQUE | choose one literal in each clause; edges between literals that do not contradict each other | 21.1 |
| CLIQUE | INDEPENDENT SET, VERTEX COVER | exchange edges and gaps; take the rest of the vertices | 21.1 |
| 3-SAT | 3-COLORING | three vertices give names to the colors; a gadget calculates "or" | 21.2 |
| 3-SAT | HAMILTON PATH | a row that can be walked in two directions is a variable | 21.3 |
| HAMILTON PATH | TSP | a missing edge gets a larger distance | 21.4 |
| the same | TSP with a factor | a missing edge gets an enormous distance | 34.4 |
| 3-SAT | SUBSET-SUM | decimal digits as columns, without carries | 21.5 |
| SUBSET-SUM | PARTITION | one more number balances the target | 21.5 |
| 3-SAT | BACKREF | two groups want the same letter | 21.7 |
| 3-SAT | INSTALL | two versions of a package that exclude each other | 21.8 |
| 3-SAT | QUADRATIC-EQUATIONS | a clause is false if a product of three factors is 1 | 35.6 |

**Which one should you start from?** Look for the *choice* in your problem.

- If one of two things is chosen again and again, and rules forbid combinations: 3-SAT.
- If *k* objects are chosen: INDEPENDENT SET or VERTEX COVER.
- If everything must be divided into a few groups: 3-COLORING, or PARTITION if there are weights.
- If an order is chosen: HAMILTON PATH.
- If large numbers must fit exactly: SUBSET-SUM. (But then the problem may be easy for small numbers, Theorem 21.6.)

## C.3 Other levels

| From | To | The idea | Theorem |
|---|---|---|---|
| any language in coNP | UNSAT | the translation for the complement, which is in NP | 22.2 |
| any language in PSPACE | TQBF | one ∀ lets a formula be used twice | 25.7 |
| any language in PSPACE | ALL-WORDS | an expression that finds the mistakes in a run | 25.12 |
| any language in NL | PATH | situations are vertices | 25.9 |
| any language in P | CIRCUIT-VALUE | the table of the run, built from copies of one piece | 30.10 |
| any language in $`\Sigma_k^P`$ \| QSAT$`_k`$ | the helper variables have only one right value | 26.3 |
| any function in #P | #SAT | the formula of SAT has one solution for each certificate | 29.5 |
| #SAT | #DNF, #NFA | count the others and subtract | 29.6 |
| CLIQUE | SHORT, with a small parameter | guess *k* letters and compare them | 24.10 |
| SAT | ORTHOGONAL VECTORS, with exponents | two halves of the variables | 24.13 |
| ORTHOGONAL VECTORS | the diameter of a graph | a path of length 2 is a common place | 24.14 |

## C.4 A checklist for your own proof

1. **Direction.** The *known* hard problem comes first: translate *it* into *your* problem.
2. **Both answers.** Show "yes becomes yes" and "no becomes no". The second one is usually shown as: a solution of the new input gives a solution of the old one. Begin with an *arbitrary* solution, not with one of the kind that you built.
3. **Size and time.** How long is the output? Numbers may have many digits, but their *value* cannot be written in unary.
4. **Edge cases.** An empty formula, a clause that contains the same variable twice, a graph without edges, a word that is no input at all.
5. **Inside the class.** "Complete" needs also that your problem is in the class. For NP: what is the certificate, and how long is it?
6. **Run it.** Write the translation as a program. Try all small inputs, and compare with a slow, simple program for both sides. Many reductions of this book were tested in this way, and several labs let you do it.
