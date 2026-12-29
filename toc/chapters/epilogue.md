# Epilogue. What is open

In Chapter 1, a few lines of C showed that no program can decide whether programs stop. In the last chapters, impossibility became useful: it keeps secrets, and it can replace coins. This epilogue looks back once, and then at the edge of what is known.

## E.1 Five ideas that did the work

If you keep only five things from this book, take these. Each one appeared again and again under new names.

1. **A program is also a word.** So a program can read, change, and run programs. This gives the universal machine (Chapter 13), compilers, and viruses. It also gives the first impossible problem.
2. **Two different futures need two different states.** A machine with little memory must confuse some inputs. This is the reason why automata cannot count (Chapter 6), why some questions about a long stream need much memory (Chapter 31), and why each lossless compression that makes some file shorter makes another one longer (Chapter 3).
3. **Translate, and the difficulty travels along.** One hard problem is enough. Appendix C shows how far one can go from it.
4. **Finding and checking are different.** A certificate can be short although nobody knows how to find it. Coins and questions make the checker still stronger: with them, it can check a game with exponentially many positions (Chapter 33), or a proof of which it reads only a few places (Chapter 35).
5. **Hardness is also a tool.** A problem that nobody can solve fast protects a message (Chapter 38), and it can replace coins (Chapter 40).

## E.2 What is proved, and what is not

Here are the six most important classes in a row, with everything that is known about how they differ.

<figure>
<img src="../figures/figE-1.svg" width="680" alt="The classes L, NL, P, NP, PSPACE, and EXP in a row. Each step between neighbors has a question mark. Two long brackets show what is proved: NL is not PSPACE, and P is not EXP.">
<figcaption><b>Figure E.1</b> Two long steps are proved. Of the five short steps, not one is.</figcaption>
</figure>

It is a strange picture. We have a proof that P is not EXP, and between them are NP and PSPACE. So at least one of the three steps P–NP, NP–PSPACE, PSPACE–EXP is real. Most experts believe that all three are. After more than fifty years, there is a proof for none of them.

The table lists the questions that this book met. "Closest" means: a statement *in this book* that points toward an answer.

| Question | What most experts expect | Closest | Chapters |
|---|---|---|---|
| P = NP? | no | parity needs large flat circuits (Theorem 36.8) | 20, 36 |
| NP = coNP? | no | resolution needs long refutations for some formulas (Theorem 22.11, cited) | 22 |
| Is factoring in P? | no, but less sure | it is in NP and in coNP (Theorem 22.3) | 22, 38 |
| L = NL? L = P? | no | NL is closed under complement (Theorem 25.10) | 25, 30 |
| BPP = P? | yes | true if some functions are very hard for circuits (Theorems 40.7 and 40.8) | 28, 40 |
| Are there one-way functions? | yes | only if P ≠ NP (Theorem 37.3) | 37 |
| BQP = BPP? | no | different if one may only ask a closed box (Theorem 41.12) | 41 |
| Is the factor 2 the best for VERTEX COVER? | yes, by the unique games conjecture | some factor above 1 is impossible, if P ≠ NP (Theorem 34.9) | 34 |

**Why is it so hard?** Chapters 26 and 36 gave a part of the answer. There are three *barriers*: theorems that say which kinds of proofs cannot work. A proof of P ≠ NP must use something that fails if all machines get the same help (Theorem 26.10). If it shows that SAT needs large circuits, it must not be "natural": it must not use a property that many functions have and that is easy to test (Theorem 36.14, if good pseudorandom functions exist). And it must do more than turn formulas into polynomials [1].

**How to read a proof that P ≠ NP.** People publish such proofs again and again. You can now test them yourself. Ask three questions.

- *Does it also prove something false?* Replace 3-SAT by 2-SAT in the text. 2-SAT is in P (Section 20.5). If the argument still works, it is wrong. Many wrong proofs fail here, because they say "one must try all choices", and nowhere use what the clauses look like.
- *Where does it treat all programs?* A proof must exclude also programs that nobody has thought of. "The best method must first do this, and then that" is not a proof.
- *Which barrier does it cross, and at which line?* If the author does not say it, that is a bad sign.

For a proof that P = NP, there is a shorter test: ask for the program, and for its running time with all constants. If the author says that it is fast in practice, let it factor a number with 2,000 bits. (A right proof could also give a program that is much too slow for this.)

## E.3 The world can still surprise us

It would be wrong to think that only small steps happen. In February 2025, Ryan Williams published a theorem that surprised the experts [2]. Each machine with several tapes that needs *t* steps can be replaced by a machine that uses only about $`\sqrt{t \log t}`$ cells. The best result before was from 1975, and it was about *t* / log *t* cells [3].

<figure>
<img src="../figures/figE-2.svg" width="680" alt="Bars on a scale with powers of ten: for a time of 10 to the 6, 9, and 12, the bound t divided by log t against the bound square root of t log t.">
<figcaption><b>Figure E.2</b> The two bounds for three running times. Each small distance on the axis is a multiplication. For 10¹² steps, the new bound is about 4,000 times smaller. The constant factors are left out, so the numbers show only how the bounds grow.</figcaption>
</figure>

What does it say? Memory can be used again, and time cannot. A long computation *can* be done in little memory, if one is ready to calculate the same things again and again. The new machine is much slower than the old one, so nobody will use it to save memory. But it says something about our map: it gives problems that can be solved with *n* cells, and that need nearly *n*² steps on a machine with several tapes. If somebody finds a way to repeat the method inside itself, so that $`\sqrt{t}`$ becomes $`t^{\varepsilon}`$ for every *ε* > 0, then P ≠ PSPACE follows.

The method came from another surprise, one year earlier. Take a tree in which each inner node applies a small function to the results of its children. The usual way to evaluate it keeps one result for each level. James Cook and Ian Mertz found a way that needs much less, because it uses memory that is *already full of other data* [4]: it adds results on top of the data, and later takes them away.

## E.4 A year with new authors

This book was written at the end of 2026. In this year, companies published many mathematical results that were found by AI models. We have mentioned such announcements where they touch a chapter. Three examples from October 2026: a claimed method for 3-SAT that is faster than each exponential function with a fixed base (Section 24.7), a claimed proof of the unique games conjecture (Section 34.5), and a claimed proof that L = RL (Section 40.4). When we finished, in December 2026, most of these results had no accepted review by a journal. Some were studied by experts who found them convincing, and some came with a proof for the checker Lean, which is reported to accept it. This book does not use any of them in a proof.

What should you do with such news? The tools are in this book.

- **A proof that a machine has checked is strong evidence, but for what?** It is evidence for the *formal* statement. Somebody must still read this statement, and compare it with the sentence in the newspaper. Are the definitions right? Was an axiom added? (Section 2.7)
- **Look at the constants.** The new method for 3-SAT, if it is right, is faster than $`c^n`$ only for inputs of a size that no computer can store, as far as we know in December 2026. It would change what we *believe*, not what we can *solve*.
- **Separate three words.** *Proved* means: there is a proof, and people have checked it. *Believed* means: many people tried to refute it. *Announced* means: somebody says so. The exponential time hypothesis was believed by many for more than 25 years, and hundreds of papers stand on it. Their theorems are still right. But they say "if", and one should read this word.

It may be that some questions in the table above will be closed when you read this. Then take the table as an exercise: which other lines fall with it? Appendix B.3 helps.

## E.5 In which world do we live?

In 1995, Russell Impagliazzo described five worlds [5]. Our knowledge is compatible with all of them. The question is always: how hard is NP, and *when*?

| World | What is true there | What one can do there |
|---|---|---|
| Algorithmica | P = NP, or something nearly as good | Find proofs, plans, and designs by pressing a key. No secrets with short keys. |
| Heuristica | NP is hard, but only for inputs that are hard to *find* | Nearly the same. Hard inputs exist, but in practice, you will not meet them. |
| Pessiland | there are inputs that are hard on average, but no one-way functions | The worst case for us: we cannot solve the problems, and we cannot use them for secrets either. |
| Minicrypt | there are one-way functions, but no public keys | Encryption with a common key, signatures, zero-knowledge proofs. |
| Cryptomania | public-key encryption is possible | The Internet as we know it. |

When you open a page with `https`, you bet on the last world. This bet is not a theorem. NP-completeness does not help directly, because it speaks about the *worst* inputs. A key needs problems that are hard for *random* inputs, together with their solution (Chapter 37). Nobody knows how to get the second kind of hardness from P ≠ NP.

## E.6 When a new problem lies on your desk

Theory is most useful *before* one writes the program. The figure is a rough guide. It is not a decision method: Chapter 14 tells you why there cannot be one.

<figure>
<img src="../figures/figE-3.svg" width="690" alt="A decision path for a new problem: is it decidable, is it in P, is it NP-hard, and what to do in each case.">
<figcaption><b>Figure E.3</b> Four questions for a new problem. The numbers are chapters. Go through them from the top, and try the last box also if an earlier answer was "yes".</figcaption>
</figure>

Here is an example. A team has 300 tests, and each test needs some of 200 machines for one hour. Tests that need the same machine cannot run in the same hour. Can all of them run in 3 hours?

- It does not ask about programs. Small answers cannot simply be put together, because each choice limits others far away.
- There is a choice for each test (hour 1, 2, or 3) and a rule between pairs. This is 3-COLORING, with tests as vertices. Can every graph appear? Yes: take one machine for each edge. So the general problem is NP-complete.
- But *our* inputs are not general. A machine that is needed by 4 tests makes 3 hours impossible, so one looks for such machines first. (And the 3 hours have only 3 × 200 = 600 places for all tests together.) For the rest, write the clauses of Chapter 22 and give them to a SAT solver: 900 variables are little.
- And must it be exactly 3? If 4 hours are also acceptable, say so. Then a simple method may be enough.

The first two steps protect you from searching for a perfect fast method for weeks. The last two show that "NP-complete" is where the work begins, and not where it ends.

## E.7 Where to go from here

**Other books.** These are good after this one, or next to it.

- Michael Sipser, *Introduction to the Theory of Computation*: the usual course book, with many exercises. It covers about our Chapters 4 to 6, 9 to 15, 19 to 21, and 25, and parts of many others.
- Sanjeev Arora and Boaz Barak, *Computational Complexity: A Modern Approach* (2009): the next step for everything after our Chapter 19. It proves many theorems that we only cite.
- Oded Goldreich, *Foundations of Cryptography* (2001 and 2004): Chapters 37 to 39 with all details.
- Michael Nielsen and Isaac Chuang, *Quantum Computation and Quantum Information*: the standard work for Chapters 41 and 42.
- Salil Vadhan, *Pseudorandomness* (2012): expanders, extractors, and generators in one theory.

**Topics that we left out.** Expander graphs and Reingold's theorem. The full theory of hardness on average. Circuits that calculate polynomials, and the permanent against the determinant. Logic as a description of classes: NP is exactly what one can say with "there is a relation such that ..." (Ronald Fagin, 1974). The correction of errors in quantum computers. Games of several players, and their equilibria. Machines that learn: what can be learned from examples in polynomial time? Each of these has its own books, and with the 42 chapters behind you, you can read them.

**A last exercise.** Choose one theorem of this book that you did not believe at first. Close the book, and explain it to somebody who knows how to program but has never heard of it. Use a pen, and begin with a small case. If you get stuck, you have found the place that you should read again.

## References

1. Scott Aaronson and Avi Wigderson, "Algebrization: A New Barrier in Complexity Theory", *ACM Transactions on Computation Theory* 1(1), 2009, article 2. [doi:10.1145/1490270.1490272](https://doi.org/10.1145/1490270.1490272).
2. R. Ryan Williams, "Simulating Time with Square-Root Space", *STOC* 2025, pp. 13–23. [doi:10.1145/3717823.3718225](https://doi.org/10.1145/3717823.3718225). Journal version: *Journal of the ACM* 73(3), 2026. [doi:10.1145/3798104](https://doi.org/10.1145/3798104). Preprint of February 2025: [arXiv:2502.17779](https://arxiv.org/abs/2502.17779).
3. John Hopcroft, Wolfgang Paul, and Leslie Valiant, "On Time Versus Space", *Journal of the ACM* 24(2), 1977, pp. 332–337. (First version 1975.) [doi:10.1145/322003.322015](https://doi.org/10.1145/322003.322015).
4. James Cook and Ian Mertz, "Tree Evaluation Is in Space O(log n · log log n)", *STOC* 2024, pp. 1268–1278. [doi:10.1145/3618260.3649664](https://doi.org/10.1145/3618260.3649664).
5. Russell Impagliazzo, "A Personal View of Average-Case Complexity", *Structure in Complexity Theory* 1995, pp. 134–147. [doi:10.1109/SCT.1995.514853](https://doi.org/10.1109/SCT.1995.514853).
