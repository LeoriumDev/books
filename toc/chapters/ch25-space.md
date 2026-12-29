# Chapter 25. Space

Time is used once. When a second is over, it does not come back. Memory is different. A program can write into a cell, erase it, and write again.

This small difference changes everything. In this chapter, a program tries $`2^{1000}`$ possibilities with a few thousand cells of memory. Guessing, which seems to be so powerful when time is short, gives almost nothing when memory is short. And there will be a problem that is *proved* to be hard, without any "if P ≠ NP": a question about regular expressions, the friendly objects of Chapter 5.

The chapter also contains one of the most surprising proofs of the subject. A machine with tiny memory convinces itself that there is *no* way through a maze, although it cannot remember where it has been.

By the end of the chapter you should be able to:

- measure the memory of a machine, also when it is smaller than the input;
- replace guessing by a recursion that uses little memory (Savitch's theorem);
- prove that some problems need more memory than others;
- explain why games are connected with PSPACE, and prove that TQBF is PSPACE-complete;
- explain how counting shows that a vertex can *not* be reached.

You need Chapters 5, 12, 13, 15, 19, and 20.

## 25.1 Measuring memory

How much memory does a program need to check that a word has as many *a* as *b*? It can count both. For a word with a million letters, it needs two numbers with 20 binary digits, 40 bits together. The word itself is 25,000 times longer. We do not want to count it, because the program only reads it.

So we give the machine a separate tape for the input.

<div class="thm" id="thm-25-1" data-status="definition" data-uses="12.3 12.5">

**Definition 25.1 (space).** In this chapter, a machine has an **input tape** and one or more **work tapes**. The input tape contains the word and a blank on each side. The machine can only read it, and the head never leaves these cells. The work tapes are empty at the beginning. (So the cell under each work head counts as visited from the beginning on.) The machine may be nondeterministic.

Let *s* be a function from the whole numbers *n* ≥ 1 to the whole numbers ≥ 1. The machine **uses space** *s*(*n*) if for every word, every run stops, and for each word with *n* ≥ 1 letters, every run visits at most *s*(*n*) cells on the work tapes together.

**SPACE**(*s*(*n*)) is the set of all languages that are decided by a deterministic machine that uses space *c* × *s*(*n*), for some constant *c*. **NSPACE**(*s*(*n*)) is the same for nondeterministic machines.

</div>

<figure>
<img src="../figures/fig25-1.svg" width="680" alt="Input tape: abaababb between two blanks, the head on letter 8. Work tape: 100#11, the head on the first cell. Only the work cells are counted.">
<figcaption><b>Figure 25.1</b> A machine that compares the numbers of <i>a</i> and <i>b</i>. The input tape is only read, and its cells are not counted. On the work tape, there are two numbers in binary. After 7 letters, the numbers are 4 and 3.</figcaption>
</figure>

One word can never make a difference for the space, because a machine can store the answer for it in its states. So in this chapter, we give the empty word its right answer in this way, and then talk only about words with *n* ≥ 1 letters.

We write log *n* for the length of the number *n* in binary. So log 1 = 1, and log 1,000,000 = 20. Three classes have their own names:

- **L** = SPACE(log *n*),
- **NL** = NSPACE(log *n*),
- **PSPACE** is the set of all languages that are in SPACE($`n^k`$) for some whole number *k* ≥ 1.

What can one do with a constant times log *n* cells? One can store a fixed number of counters and of *positions in the input*. This is like a C program that reads a file and has 10 variables and no arrays. (The variables must be large enough for the numbers up to *n*.) Here are two examples.

*Pairs.* { $`a^nb^n`$ : *n* ≥ 0 } is in L: look that no *a* stands behind a *b*, count the letters *a*, count the letters *b*, and compare.

*Paths.* **PATH** is the set of all triples (*G*, *s*, *t*) such that the directed graph *G* has a path from the vertex *s* to the vertex *t*. We write a graph with *m* ≥ 1 vertices as a table with *m* rows and *m* columns, with a 1 for each edge. So the input has at least *m* letters, and the number of a vertex needs at most a constant times log *n* cells. PATH is in NL. The machine first checks that the input has the right form. Then it stores one vertex, at first *s*. If this is *t*, it says yes. Otherwise, it guesses the next vertex, checks in the input that there is an edge, and goes on in the same way. It also counts the steps, and says no after as many steps as there are vertices. (If there is a path, there is one without repetition.) It never knows where it has been. The usual deterministic programs use a table of visited vertices, and this needs much more memory.

Is PATH in L? Nobody knows. We come back to this question in Section 25.5.

How are space and time connected? A **situation** now consists of the state, the places of all heads, the content of the work tapes, and, for each work tape, the leftmost and the rightmost cell that were visited until now. (We need the last part because a visited cell can be blank. One cannot see that it was visited.) The word on the input tape does not change.

<div class="thm" id="thm-25-2" data-status="proved" data-uses="12.3 19.1 19.7 19.8 20.1 20.3 25.1">

**Theorem 25.2 (space and time).** Let *s*(*n*) ≥ log *n*.

(a) For each machine that uses space *s*(*n*), there is a constant *c* such that for each word with *n* letters, at most $`2^{c \times s(n)}`$ different situations are possible.

(b) Every language in NSPACE(*s*(*n*)) is decided by a deterministic machine in time $`2^{d \times s(n)}`$, for some constant *d*.

(c) If *t*(*n*) ≥ *n*, then TIME(*t*(*n*)) is a part of SPACE(*t*(*n*)).

(d) L ⊆ NL ⊆ P ⊆ NP ⊆ PSPACE ⊆ EXP.

</div>
<div class="proof">

1. *(a)* Let there be *q* states, *k* work tapes, and *g* symbols. The input head has *n* + 2 places. Let *s* = *s*(*n*), and let each work head begin on cell 0 of its tape. The visited cells of one tape stand side by side, and there are at most *s* of them. So they lie between the cells −*s* and *s*. These are *r* = 2*s* + 1 cells. There are at most $`g^r`$ contents, at most *r* places for the head, and at most *r* places each for the leftmost and the rightmost visited cell. All together, this is at most $`q \times (n+2) \times (r^3 \times g^r)^k`$.
2. Each factor is at most 2 to the power of a constant times *s*: we have *n* < $`2^{\log n}`$ ≤ $`2^s`$, so *n* + 2 ≤ $`2^s`$ + 1 ≤ $`2^{s+1}`$, and *r* = 2*s* + 1 ≤ $`2^{2s}`$. This shows (a).
3. *(b)* A deterministic program makes a list of situations. It begins with the first one. It goes through the list, and for each situation, it writes all possible next ones at the end of the list, if they are not in it already. It says yes if an accepting situation appears, and no if it comes to the end of the list.
4. The list has at most $`2^{c \times s(n)}`$ entries, and each has a length of at most a constant times *s*(*n*). To look for an entry, the program goes once through the list. So the number of steps is a polynomial in $`2^{c \times s(n)}`$, and this is at most $`2^{d \times s(n)}`$ for some *d*. Note that the program does not need to know the number *s*(*n*).
5. *(c)* Copy the word to a work tape, and then do the same as the fast machine. In a constant times *t*(*n*) steps, each head visits at most one cell more than this number.
6. *(d)* A deterministic machine is a special nondeterministic one, so L ⊆ NL. With *s*(*n*) = log *n*, (b) gives the time $`2^{d \log n}`$. Because $`2^{\log n}`$ ≤ 2*n*, this is at most $`(2n)^d`$, a polynomial. So NL ⊆ P. P ⊆ NP is Theorem 20.3.
7. *NP ⊆ PSPACE:* try all certificates with at most *p*(*n*) letters, one after the other, in the same cells. The check needs polynomial time for each, and so polynomial space by (c). *PSPACE ⊆ EXP:* this is (b) with a polynomial *s*(*n*).

</div>

Step 7 is the first place where memory shows its strength. There can be exponentially many words that could be certificates, but they all use the same cells.

### Check yourself

1. Is { $`a^nb^nc^n`$ : *n* ≥ 0 } in L? And the palindromes over {*a*, *b*}?
2. A program stores a copy of the input, but it reads it only once. Is this space log *n*?
3. The machine for PATH guesses a path. Why does it not store the path?

<details><summary>Answers</summary>

1. Yes, both. For the first one, check the order of the letters, and use three counters. For the palindromes, use a position *i*: compare letter *i* from the left with letter *i* from the right, for all *i*. The machine stores only *i* and one letter.
2. No. The copy needs *n* cells on a work tape.
3. A path can have as many vertices as the graph. To check it, one needs only two neighbors at a time.

</details>

## 25.2 Guessing does not save much memory

For time, we do not know how to replace guessing without a huge loss. For space, Walter Savitch found a way in 1970 [1].

The question is always: can one come from situation *A* to situation *B* in at most $`2^i`$ steps? If yes, there is a situation *C* in the middle. So try *all* possible *C*, one after the other. For each one, ask two smaller questions: from *A* to *C*, and from *C* to *B*, each in at most $`2^{i-1}`$ steps. The trick: the second question uses the same memory as the first one.

<figure>
<img src="../figures/fig25-2.svg" width="680" alt="Level 3: from 0 to 8 in at most 8 steps, middle 4. Level 2: from 4 to 8 in at most 4 steps, middle 6. Level 1: from 4 to 6 in at most 2 steps, middle 5. Level 0: is there an edge from 4 to 5?">
<figcaption><b>Figure 25.2</b> One moment in Savitch's search, for a path with at most 8 steps in the graph 0 → 1 → 2 → ... → 8. The program stores only the colored boxes: one row for each level. All other possibilities come later in the same cells, or were there before.</figcaption>
</figure>

<div class="thm" id="thm-25-3" data-status="proved" data-uses="25.1 25.2">

**Theorem 25.3 (Savitch).** Let *s*(*n*) ≥ log *n*. Then NSPACE(*s*(*n*)) ⊆ SPACE(*s*(*n*)²).

In particular, a language that some nondeterministic machine decides with polynomial space is in PSPACE.

</div>
<div class="proof">

1. Let *N* be a nondeterministic machine that uses space *a* × *s*(*n*). Take a word with *n* letters. For a number *b* ≥ 1, we look at the situations with at most *b* visited cells on the work tapes. The count of Theorem 25.2(a) shows: there is a constant whole number *c* such that there are at most $`2^{c(b + \log n)}`$ of them, and one can write each of them as a word with exactly *c*(*b* + log *n*) letters. Let *i*(*b*) = *c*(*b* + log *n*). "Try all situations" means: go through all words of this length, and skip those that do not describe a situation.
2. Let REACH(*A*, *B*, *i*) mean: there is a way of at most $`2^i`$ steps from *A* to *B*, and all situations on it have at most *b* visited cells. For *i* = 0, look whether *A* = *B*, or whether one step leads from *A* to *B*. For *i* > 0, try all situations *C* with at most *b* visited cells. The answer is yes if for some *C*, both REACH(*A*, *C*, *i* − 1) and REACH(*C*, *B*, *i* − 1) are true.
3. This is right. The situations contain the leftmost and the rightmost visited cell, so one can see from a situation and a step how many cells are visited afterward. A way of at most $`2^i`$ steps can be cut at a situation *C* such that both parts have at most $`2^{i-1}`$ steps. And two such ways can be put together.
4. *How do we find out how much space N needs?* Let *k* be the number of work tapes. The situation at the beginning has *k* visited cells. We try *b* = *k*, *k* + 1, *k* + 2, ... For each *b*, we do two things. First, for all accepting situations *B* with at most *b* cells, we ask REACH(*start*, *B*, *i*(*b*)). If one answer is yes, we say yes. Then, for all situations *B* with at most *b* cells from which some step visits a new cell, so that there would be more than *b* cells, we ask the same question. If one answer is yes, we go on with *b* + 1. If all answers are no, we say no.
5. *The answers are right.* If there is a way from the start to *B*, there is one without repetition, and it has fewer than $`2^{i(b)}`$ steps. So REACH with *i*(*b*) finds out whether there is a way that visits at most *b* cells. If we say yes, there is an accepting run. If we say no, no run ever leaves the situations with at most *b* cells, and none of them accepts.
6. *The program stops.* No run of *N* visits more than *a* × *s*(*n*) cells, and we go on with *b* + 1 only if some run visits more than *b*. So at the latest for this *b*, the answer to the second question is no for all *B*.
7. *The space.* The recursion has *i*(*b*) + 1 levels. Each one stores the three situations *A*, *B*, *C* and the number *i*. This is at most a constant times *i*(*b*) cells. So the program needs at most a constant times *i*(*b*)² cells. And *i*(*b*) ≤ *c*(*a* × *s*(*n*) + log *n*) ≤ *c*(*a* + 1) × *s*(*n*).

</div>

For classes with polynomials, the square does not matter. For NL, we get a deterministic machine with a constant times (log *n*)² cells. But the *time* is terrible. For 1,000 vertices and paths of up to 1,024 steps, there are ten levels that try a middle, and each of them tries 1,000 vertices. So this is no good way to search a graph. The theorem tells us what is possible with little memory. It is no advice for programmers.

### Check yourself

1. How many vertices are stored at the same time for a graph with 1,000,000 vertices? How many bits is this? Compare it with a table that has one bit for each vertex.
2. Where does the proof use that the second question can use the same memory as the first one? What would come out if it could not?

<details><summary>Answers</summary>

1. A path without repetition has fewer than $`2^{20}`$ steps, so there are 21 levels with 3 vertices each, at most 63 vertices with 20 bits: 1,260 bits, and a few small numbers. (One can save some of them, because neighbors in the recursion share vertices.) The table has 1,000,000 bits.
2. In step 7. With new memory for each question, both halves would stay in the memory. There would be about $`2^i`$ parts instead of about *i* levels. This is as much as writing down the whole path.

</details>

## 25.3 More memory, more power

Is there a problem that needs more than logarithmic memory? The method of Chapter 19 works again: a machine runs other machines and says the opposite. For time, we needed a clock. Now we need a ruler.

<div class="thm" id="thm-25-4" data-status="definition" data-uses="25.1">

**Definition 25.4 (ruler).** A function *f* with *f*(*n*) ≥ log *n* is a **ruler** if there is a deterministic machine that uses space *c* × *f*(*n*), for some constant *c*, and that marks exactly *f*(*n*) cells side by side on a work tape for each word with *n* ≥ 1 letters.

</div>

Books call such functions *space constructible*. The functions log *n*, (log *n*)², *n*, $`n^k`$, $`2^n`$, and $`4^n`$ are rulers. For log *n*, for example, count the letters of the input in binary.

<div class="thm" id="thm-25-5" data-status="proved" data-uses="12.4 13.1 19.12 25.2 25.3 25.4 3.13">

**Theorem 25.5 (space hierarchy).** (a) Let *f* be a ruler, and let *g*(*n*) ≥ log *n* with *g*(*n*) = *o*(*f*(*n*)). Then there is a language in SPACE(*f*(*n*)) that is not in SPACE(*g*(*n*)).

(b) NL ≠ PSPACE.

(c) For each whole number *k* ≥ 1, there is a language in PSPACE that is not in SPACE($`n^k`$).

</div>
<div class="proof">

1. *Codes.* We only need machines with *one* work tape. For *k* work tapes can be put on one tape with *k* tracks, as in Theorem 12.4, and the marks for the heads are part of the symbols. (The input tape stays as it is.) The number of visited cells is at most the sum of the old ones and 2*k*. We write codes for these machines over the eight signs of Definition 13.1. A rule now names two symbols that are read, one symbol that is written, and two directions. The eight signs are also the input alphabet.
2. *The machine D.* As in Theorem 19.12, the input *x* has the form *c*SSS...S. *D* finds the code *c* in it. If there is no code of a deterministic machine, *D* says no. (It reads the code several times, and stores only a few places in the input.) It marks *f*(*n*) cells on each of two work tapes. On the first one, it simulates the machine $`M_c`$ on the input *x*. It writes each symbol and each state of $`M_c`$ as a number, and all symbols with the same number of digits. This number of digits depends on *c*, but not on the letters S behind it. The code *c* itself stays on the input tape. To find a rule, *D* compares it with the simulation, sign by sign. If a number in the code is too long for the marked cells, *D* says no. The second tape contains a counter in binary, for the steps.
3. If the head of the simulation leaves the marked cells on one side, *D* moves the whole content, as long as there is room. *D* stops and says no in three cases: if the simulation needs more than the marked cells; if the counter has no room for the next number; or if $`M_c`$ moves its input head too far. Otherwise, $`M_c`$ stops, and *D* says the opposite.
4. *D* always stops, and it uses at most a constant times *f*(*n*) cells. (It also needs a few places in the input, such as the place of the head of $`M_c`$. They need a constant times log *n* cells each, and log *n* ≤ *f*(*n*).) So its language is in SPACE(*f*(*n*)).
5. *No machine with space g(n) decides this language.* Suppose there is one that uses *a* × *g*(*n*) cells. By step 1, there is one with one work tape, with a code *c* and a constant *a*′. The simulation of $`M_c`$ needs at most $`C_1`$ × *g*(*n*) cells, where $`C_1`$ depends only on *c*. $`M_c`$ stops, so it repeats no situation. By Theorem 25.2(a), it makes at most $`2^{C_2 \times g(n)}`$ steps.
6. A counter with *f*(*n*) cells can count up to $`2^{f(n)} - 1`$. Because *g*(*n*) = *o*(*f*(*n*)), there is a length *n*, longer than *c*, with $`C_1`$ × *g*(*n*) ≤ *f*(*n*) and $`C_2`$ × *g*(*n*) < *f*(*n*). Take *x* = *c*S...S with *n* letters. Then *D* finishes the simulation and says the opposite of $`M_c`$. So $`M_c`$ does not decide the language of *D*.
7. *(b)* By Theorem 25.3, NL ⊆ SPACE((log *n*)²). Take *g*(*n*) = (log *n*)² and *f*(*n*) = *n*. By Theorem 3.13, with *b* = 2 and with log *n* in the place of *n*, (log *n*)² = *o*($`2^{\log n}`$). And $`2^{\log n}`$ ≤ 2*n*. So *g*(*n*) = *o*(*f*(*n*)). The language that we get is in SPACE(*n*), so in PSPACE, but not in NL.
8. *(c)* Take *g*(*n*) = $`n^k`$ and *f*(*n*) = $`n^{k+1}`$.

</div>

<figure>
<img src="../figures/fig25-3.svg" width="680" alt="Input: the code c of a machine and many letters S. Work tape 1: f(n) marked cells with the simulation of the machine on this input. Work tape 2: f(n) marked cells with a counter for the steps.">
<figcaption><b>Figure 25.3</b> The machine <i>D</i>. The input contains the code of <i>M<sub>c</sub></i> and many letters S. They make <i>n</i> large, so that there is enough room for the simulation and for the counter.</figcaption>
</figure>

For time, there was a square in the hierarchy theorem. For space, there is none: it is enough that the larger limit grows faster by a factor that becomes larger and larger, for example by the factor log *n*. (A constant factor gives nothing new, by Definition 25.1.) The reason is that a simulation with one tape can lose time, but it loses only a constant factor in space.

Look at the chain L ⊆ NL ⊆ P ⊆ NP ⊆ PSPACE ⊆ EXP again. We know that NL ≠ PSPACE and that P ≠ EXP. So some of the signs ⊆ must be proper. But for no single one of these five steps does anybody know whether it is proper!

### Check yourself

1. In the proof, *D* counts the steps of $`M_c`$. Why is this necessary?
2. If P = PSPACE were true, which of the other classes would be equal to P?

<details><summary>Answers</summary>

1. $`M_c`$ may run forever in a few cells. *D* must stop on every input.
2. NP. It lies between P and PSPACE. (EXP would not, by Theorem 19.13. L and NL would not, by Theorem 25.5(b).)

</details>

## 25.4 Quantified formulas and games

SAT asks: can one choose values so that the formula becomes true? This is a game for one person. What happens with two persons?

**Exists** and **All** play with a formula φ(*x*, *y*, *z*). First, Exists chooses a value for *x*. Then All chooses *y*. Then Exists chooses *z*. Exists wants φ to be true at the end, and All wants it to be false. Can Exists always win? This is the question whether the following statement is true:

```math
\exists x\ \forall y\ \exists z\ \ \varphi(x, y, z)
```

The sign ∃ means "there is a value", and ∀ means "for both values". A formula with such a list of **quantifiers** at its beginning, exactly one for each variable, is called a **quantified formula**. Inside, φ is built from the variables with "and", "or", and "not". **TQBF** is the set of all true quantified formulas. ("True quantified boolean formulas".)

<figure>
<img src="../figures/fig25-4.svg" width="680" alt="Game tree. Values of the leaves for x, y, z from 000 to 111: 0 0 1 0 0 1 1 0">
<figcaption><b>Figure 25.4</b> The game for ∃<i>x</i> ∀<i>y</i> ∃<i>z</i> (<i>x</i> ∨ <i>y</i>) ∧ (<i>y</i> ∨ <i>z</i>) ∧ (¬<i>y</i> ∨ ¬<i>z</i>). A vertex of Exists is true if <i>one</i> child is true. A vertex of All is true if <i>both</i> are. The colored moves are a plan for Exists: choose <i>x</i> = 1, and then the opposite of what All has chosen.</figcaption>
</figure>

The order matters. ∀*x* ∃*y* (*x* ≠ *y*) is true: *y* can answer. ∃*y* ∀*x* (*x* ≠ *y*) is false: *y* must be chosen first.

<div class="thm" id="thm-25-6" data-status="definition" data-uses="20.4 25.1">

**Definition 25.6 (PSPACE-complete).** A language *K* is **PSPACE-hard** if *L* ≤ₚ *K* for every language *L* in PSPACE. It is **PSPACE-complete** if it is also in PSPACE itself.

</div>

As for NP: if a PSPACE-complete language is in P, then P = PSPACE. Because NP lies between them, this would be even more surprising than P = NP.

<div class="thm" id="thm-25-7" data-status="proved" data-uses="12.4 20.4 20.9 25.2 25.3 25.6">

**Theorem 25.7 (Stockmeyer and Meyer).** TQBF is PSPACE-complete.

</div>
<div class="proof">

*Idea.* We write "one comes from *A* to *B* in at most $`2^i`$ steps" as a formula, with a middle *C* as in Savitch's theorem. The two halves would double the length in each step. One ∀ makes a single copy do both jobs.

1. *TQBF is in PSPACE.* Go through the game tree with a recursion. To find the value of $`\exists x_j \dots`$, calculate the value of the rest with $`x_j`$ = 0, store the result, calculate it with $`x_j`$ = 1 *in the same cells*, and combine the two results with "or". For ∀, use "and". At the end, all variables have values, and one calculates φ. The recursion has as many levels as there are variables. Each stores two bits and a place in the formula. For φ, one needs a stack that is not longer than φ. All this is polynomial.
2. *The machine.* Let *L* be in PSPACE. A machine with *one* tape, on which the input stands at the beginning, decides *L* and visits at most *q* = *q*(*n*) cells to the left and to the right of its start, for a polynomial *q*. (Put all tapes on tracks of one tape, as in the proof of Theorem 12.4. This needs only the cells of the input and as many cells as the work tapes had.) It never repeats a situation, because it stops. So for some constant *c*, it stops after at most $`2^{t}`$ steps with *t* = *c* × *q*. (As in Theorem 25.2(a). We may assume that *q*(*n*) ≥ *n*.)
3. *Variables for one situation.* As in the proof of Theorem 20.9, we use variables cell[*j*, *s*] ("cell *j* contains the symbol *s*"), head[*j*], and state[*r*], for −*q* ≤ *j* ≤ *q*, all symbols *s*, and all states *r*. Here, there is no number for the time. One such group of variables is called *A*. It has *v* variables, where *v* is at most a constant times *q*. Other groups are called *B*, *C*, *X*, *Y*.
4. *Three formulas.* Legal(*A*) says: each cell contains exactly one symbol, the head is on exactly one cell, and the machine is in exactly one state. Step(*A*, *B*) says that *B* follows from *A* in one step: for each *j*, *r*, and *s*, if in *A* the head is on cell *j*, the state is *r*, and the cell contains *s*, then *B* is as the rule for *r*, *s* demands, and all other cells of *B* are as in *A*. (If the rule would leave the cells −*q* to *q*, or if there is no rule, for example because *r* is *yes* or *no*, the formula demands something false.) Same(*A*, *B*) says that all variables have the same values. The lengths of these formulas are polynomial in *n*.
5. *One or no step.* $`F_0(A, B)`$ is: Legal(*A*) and Legal(*B*) and (Same(*A*, *B*) or Step(*A*, *B*)).
6. *From i − 1 to i.* We could say: there is a *C* with $`F_{i-1}(A, C)`$ and $`F_{i-1}(C, B)`$. But then $`F_i`$ would be twice as long as $`F_{i-1}`$. Instead, we write

    $$F_i(A, B) = \exists C\ \forall X\ \forall Y\ \big[\ \big( (\text{Same}(X, A) \land \text{Same}(Y, C))$$

    $$\lor\ (\text{Same}(X, C) \land \text{Same}(Y, B)) \big) \to F_{i-1}(X, Y)\ \big].$$

    "∃*C*" means one ∃ for each of the *v* variables in the group. For each *i*, the groups *C*, *X*, *Y* have new names. "*G* → *H*" is short for "(not *G*) or *H*".

7. *It says the right thing.* We show by induction: $`F_i(A, B)`$ is true if and only if *A* and *B* are legal, and one comes from *A* to *B* in at most $`2^i`$ steps without leaving the cells −*q* to *q*. For *i* = 0, this is step 5. For the step, look at the values of *X* and *Y*. If they are neither the pair (*A*, *C*) nor the pair (*C*, *B*), the part before the arrow is false, and nothing is demanded. For these two pairs, $`F_{i-1}`$ must be true. So $`F_i(A, B)`$ is true if and only if for some *C*, both $`F_{i-1}(A, C)`$ and $`F_{i-1}(C, B)`$ are true. With the induction hypothesis, this is the claim. (Every way of at most $`2^i`$ steps has such a middle, as in Theorem 25.3.)
8. *It is short.* $`F_i`$ contains $`F_{i-1}`$ only once. In addition, there are 3*v* quantifiers and four parts "Same", with a length of at most a constant times *v*, times the length of a name. There are at most (3*t* + 2) × *v* variables, so a name with a number in binary is short. So $`F_t`$ has at most polynomial length, because *t* and *v* are at most polynomials.
9. *The whole formula.* Let Start(*A*) say that *A* is the situation at the beginning, with the word *w* on the tape. Let Accept(*B*) say that the state in *B* is *yes*. The formula for *w* is: ∃*A* ∃*B* [Start(*A*) and Accept(*B*) and $`F_t(A, B)`$]. It is true if and only if the machine accepts *w*: by step 2, the real run stays in the cells −*q* to *q* and has at most $`2^t`$ steps.
10. *Quantifiers to the front.* Each group has its own names for its variables. So a quantifier inside of $`F_{i-1}`$ speaks about variables that appear nowhere outside of it. Then "*G* → ∃*C* *H*" says the same as "∃*C* (*G* → *H*)" if *C* does not appear in *G*. The same is true for ∀, and for "*G* and ∃*C* *H*". So one can move all quantifiers to the front, in the same order.
11. A machine writes this formula from left to right: the quantifiers, Start and Accept, then for *i* = *t*, ..., 1 the part before the arrow, then $`F_0`$ once, and the brackets at the end. The loops and the names are short, so this needs polynomial time. So *L* ≤ₚ TQBF.

</div>

<figure>
<img src="../figures/fig25-5.svg" width="680" alt="Left: A to C and C to B, two copies of the formula for i-1. Right: one copy with X, Y, which stands for both pairs.">
<figcaption><b>Figure 25.5</b> The trick of step 6. Left: two copies of <i>F</i><sub><i>i</i>−1</sub>. After 10 levels, there are 1,024 copies. Right: one copy, which must be true for two pairs. Each level adds only a short part.</figcaption>
</figure>

**Real games.** Many games for two persons have this structure: I have a move such that for each of your moves, I have a move such that... For a board of a fixed size, there are only finitely many positions, so a table could contain all answers, and our theory has nothing to say. So one looks at games with boards of *any* size. Suppose that a position has a polynomial length, that one can find the possible moves and the winner at the end with polynomial space, and that the game ends after a polynomial number of moves. Then the question "can the first player win?" is in PSPACE, by the recursion of step 1. For several games of this kind, Thomas Schaefer proved in 1978 that the question is PSPACE-complete [5]. This is the reason why nobody expects a short certificate for "White can win", as we said in Chapter 20. A plan must give an answer to *each* move of the opponent. And if there were always a short certificate that one can check fast, then NP = PSPACE.

PSPACE-complete problems also exist without an opponent. In sliding puzzles, one moves blocks in a box until one of them can leave it. The shortest solution can have exponentially many moves. Robert Hearn and Erik Demaine proved in 2005 that the question "is there a solution?" is PSPACE-complete, even for blocks of size 1 × 2 [6].

### Check yourself

1. True or false? (a) ∀*x* ∃*y* ((*x* ∨ *y*) ∧ (¬*x* ∨ ¬*y*)). (b) ∃*y* ∀*x* ((*x* ∨ *y*) ∧ (¬*x* ∨ ¬*y*)).
2. SAT is a special case of TQBF. Which one?
3. In step 6, exchange the order: ∀*X* ∀*Y* ∃*C*. Why is this wrong?

<details><summary>Answers</summary>

1. (a) True: choose *y* as the opposite of *x*. (b) False.
2. All quantifiers are ∃.
3. Then *C* can depend on *X* and *Y*. For each pair (*X*, *Y*), one can choose a *C* that is different from both. Then (*X*, *Y*) is neither (*A*, *C*) nor (*C*, *B*). So the part before the arrow is false, and nothing is demanded. The formula would always be true. (More in question 6 of the quiz.)

</details>

## 25.5 How to know that there is no path

PATH is in NL: guess a path. What about **NO-PATH**, the question whether there is *no* path from *s* to *t*? (Words that do not describe a graph belong to NO-PATH, too. So it is exactly the complement of PATH. They are easy to recognize.) A nondeterministic machine accepts if *some* run says yes. A run that has guessed badly and did not find *t* proves nothing. This looks like a good reason to believe that NO-PATH is not in NL. But in 1987, Neil Immerman and Róbert Szelepcsényi found, independently of each other, a short proof that it is [7, 8].

First, we need a finer kind of translation. A translation in polynomial time is too strong for the small classes.

<div class="thm" id="thm-25-8" data-status="definition" data-uses="25.1">

**Definition 25.8 (translation with little memory).** *L* ≤ₗ *K* means: there is a function *f* such that *w* ∈ *L* if and only if *f*(*w*) ∈ *K*, and a deterministic machine that always stops computes *f* with space log *n* (times a constant). The machine has one more tape for the output. It writes there from left to right, never reads it, and we do not count its cells. A language *K* is **NL-complete** if it is in NL and *L* ≤ₗ *K* for each language *L* in NL.

</div>

<div class="thm" id="thm-25-9" data-status="proved" data-uses="25.1 25.2 25.8">

**Theorem 25.9 (paths).** (a) Let *L* ≤ₗ *K*. If *K* is in L, then *L* is in L. If *K* is in NL, then *L* is in NL.

(b) PATH is NL-complete. So PATH is in L if and only if L = NL.

</div>
<div class="proof">

1. *(a)* We would like to calculate *f*(*w*) and then run the machine *M* for *K* on it. But *f*(*w*) may be too long to be stored. So we never store it. We only keep the place *i* of the input head of *M*. When *M* wants to read letter *i* of *f*(*w*), we run the machine for *f* from the beginning, throw away its output, and count the letters until number *i* comes. Then we stop it, and *M* does one step. If the machine for *f* stops before letter *i* comes, or if *i* = 0, then *M* reads a blank. (If *f*(*w*) is empty, we use the fixed answer for the empty word.)
2. The machine for *f* always stops, and what it writes on the output tape has no influence on its later steps. So we need not count the output tape in its situations, and it repeats none of them. By Theorem 25.2(a), it makes at most a polynomial number of steps, and *f*(*w*) has at most polynomial length *m*. So the counter needs a constant times log *n* cells, and *M* needs a constant times log *m*, which is also a constant times log *n*.
3. *(b)* PATH is in NL by Section 25.1. Let *L* be in NL, decided by *N* with at most *b* = *a* × log *n* work cells. The vertices of the graph are all words over {0, 1} of a fixed length *D*, and one more vertex *t*. We choose *D* as a constant times *b* + log *n*, such that one can describe each situation with at most *b* visited work cells by exactly one of these words. There is an edge from *A* to *B* if both words describe situations and one step of *N* leads from *A* to *B* on the input *w*. From each accepting situation, there is an edge to *t*. All other words have no edges. The vertex *s* is the situation at the beginning. So there is a path from *s* to *t* if and only if *N* accepts *w*.
4. The graph has *m* = $`2^D`$ + 1 vertices, at most polynomially many. A machine writes its table with little memory: it goes through all pairs (*A*, *B*) and tests each one. Is there an edge from *A* to *B*? If *A* = *t*, no. If *B* = *t*, yes if and only if *A* describes an accepting situation. In all other cases, look whether both words describe situations with at most *b* visited cells, and try all rules of *N*, one after the other. The machine also writes the numbers of *s* and *t*. It never stores more than two of these words and a few numbers. Each needs a constant times log *n* cells.
5. If PATH is in L, then by (a), every language in NL is in L. And if L = NL, then PATH is in L.

</div>

Now to the surprising theorem. The idea: if you know *how many* vertices can be reached, you can prove that *t* is not one of them. Show exactly this many *other* vertices that can be reached. Then there is no place left for *t*.

<figure>
<img src="../figures/fig25-6.svg" width="680" alt="Graph with 8 vertices. R(0) = s; R(1) adds a, b; R(2) adds c, d; R(3) adds e. The vertices t and g cannot be reached.">
<figcaption><b>Figure 25.6</b> Counting in rounds. <i>R</i>(<i>i</i>) contains the vertices that can be reached from <i>s</i> with at most <i>i</i> steps. From round to round, the machine only keeps the number <i>c</i>(<i>i</i>): 1, 3, 5, 6. At the end, six vertices can be reached, and one can show six vertices that are not <i>t</i>.</figcaption>
</figure>

<div class="thm" id="thm-25-10" data-status="proved" data-uses="25.1 25.2 25.4 25.9">

**Theorem 25.10 (Immerman and Szelepcsényi).** (a) NO-PATH is in NL.

(b) Let *s*(*n*) be a ruler. If a language is in NSPACE(*s*(*n*)), so is its complement.

</div>
<div class="proof">

1. *Notation.* If the input does not describe a graph with *s* and *t*, say yes. Otherwise, let the graph have *m* vertices. *R*(*i*) is the set of all vertices that can be reached from *s* with at most *i* steps, and *c*(*i*) is their number. So *R*(0) = {*s*} and *c*(0) = 1. In this proof, "give up" means: this run says no.
2. *To show that v is in R(i).* Guess a way that begins at *s*: store the current vertex and the number of steps. If the current vertex is *v*, this is done. After *i* steps without success, or if a guessed step is no edge, give up.
3. *To show that u is not in R(i + 1), if c(i) is known.* Set a counter to 0. Go through all vertices *v* of the graph, in their order. For each one, guess whether *v* is in *R*(*i*). If the guess is yes, show it with step 2, add 1 to the counter, and also look: if *v* = *u*, or if there is an edge from *v* to *u*, give up. After the last vertex, compare the counter with *c*(*i*). If they are different, give up.
4. *Why this is a proof.* The counter only counts vertices that are really in *R*(*i*), and each one at most once. If it is *c*(*i*) at the end, *all* vertices of *R*(*i*) were counted. None of them is *u* or has an edge to *u*. So *u* is not in *R*(*i* + 1). On the other hand, if *u* is not in *R*(*i* + 1), then there is a run that does not give up: the one with all guesses right.
5. *From c(i) to c(i + 1).* Set a new counter to 0. Go through all vertices *u*. For each one, guess whether *u* is in *R*(*i* + 1). If the guess is yes, show it with step 2, and add 1 to the new counter. If the guess is no, show it with step 3. At the end, the new counter is *c*(*i* + 1) in every run that has not given up, because each guess was proved. And there is a run that does not give up.
6. *The whole machine.* Begin with *c*(0) = 1. Calculate *c*(1), *c*(2), ..., *c*(*m* − 1), always forgetting the number before. A shortest path has at most *m* − 1 edges, so *R*(*m* − 1) contains all vertices that can be reached. Now show that *t* is not in *R*(*m*), with step 3 and the number *c*(*m* − 1). If this succeeds, say yes.
7. *Right.* If some run says yes, *t* is not in *R*(*m*), so there is no path. If there is no path, the run with all guesses right says yes.
8. *Memory.* The machine stores *m*, *i*, *u*, *v*, the current vertex of a way, the next one, the number of its steps, three counters (*c*(*i*), the new counter, and the one of step 3), and a few places in the input. These are a fixed number of numbers, and each needs at most a constant times log *n* cells. Each run stops, because all loops have limits. This shows (a).
9. *(b)* Let *N* use at most *b* = *a* × *s*(*n*) work cells. Mark *b* cells, with the ruler. Take the graph from step 3 of the last proof, with this *b*. Its vertices are the words of length *D* and *t*, where *D* is at most a constant times *s*(*n*). So the machine knows the number *m* = $`2^D`$ + 1, and it can write it with *D* + 1 digits. *N* does *not* accept *w* if and only if there is no path from *s* to *t* in this graph. Do the steps 1 to 8 for it, but do not write it down. When the machine wants to know whether there is an edge from *A* to *B*, it does the test from step 4 of the last proof. This is no guess, so the answer is right in each run. The machine stores a fixed number of vertices and of numbers up to *m*. Each needs a constant times *s*(*n*) cells.

</div>

In (b), choose *s*(*n*) = log *n*: NL is closed under complement. If **coNL** is the set of all complements of languages in NL, this says NL = coNL. Compare this with NP. Whether NP is closed under complement is the open question "NP = coNP?" of Chapter 22. For space (with a ruler as the limit), the answer is known, and it is yes.

What is known about PATH and L? For graphs *without* directions, Omer Reingold proved that the problem is in L. (He presented it at a conference in 2005, and the full paper appeared in 2008 [9].) For directed graphs, the question is open. (A manuscript of October 2026 claims something about it, see Section 40.4. This book does not use it.)

### Check yourself

1. In step 3, why must the machine compare the counter with *c*(*i*)?
2. In Figure 25.6, how large is *c*(1)? Which vertices are counted for *c*(2)?
3. Suppose that a run guesses in step 5 that *u* is not in *R*(*i* + 1), but this is wrong. What happens?

<details><summary>Answers</summary>

1. Otherwise, a run could simply guess "*v* is not in *R*(*i*)" for a *v* that has an edge to *u*. Nobody checks this kind of guess directly.
2. *c*(1) = 3: *s* and its two neighbors *a* and *b*. For *c*(2), the vertices are *s*, *a*, *b*, *c*, and *d*.
3. It must show it with step 3. If it counts all vertices of *R*(*i*), it meets *u* itself, or one with an edge to *u*, and it gives up. If it leaves one out, the counter is too small, and it gives up, too.

</details>

## 25.6 The missing level of the Chomsky hierarchy

In Table 15.1, one line had no proof: the grammars whose rules never make a row shorter. Now we can fill the gap. We ignore the empty word here.

<div class="thm" id="thm-25-11" data-status="proved" data-uses="10.6 12.4 15.1 15.3 25.1 25.3 25.5 25.10">

**Theorem 25.11 (grammars that never shorten).** Let *L* be a language without the empty word.

(a) *L* is the language of a general grammar in which for every rule α → β, β is at least as long as α, if and only if *L* is in NSPACE(*n*).

(b) The complement of such a language (without the empty word) is again such a language.

(c) There are such languages that are not context-free, and there are decidable languages that are not of this kind.

</div>
<div class="proof">

1. *From the grammar to the machine.* The machine writes the start variable on its work tape. Then it guesses a rule and a place, and it replaces α by β, again and again. If the row gets longer than the input, it gives up, because the row can never get shorter. If the row is equal to the input, it says yes. Let the grammar have *k* symbols. There are at most $`(k+1)^n`$ rows with at most *n* symbols, and a shortest derivation repeats none. So the machine counts the steps with *n* digits in base *k* + 1, and gives up when the counter is full. Now every run stops. The space is a constant times *n*.
2. *From the machine to one tape with n cells.* Let *N* use space *a* × *n* and accept *L*. We first build a machine *N*′ with one tape that never leaves the *n* cells of the word. It has a larger alphabet with many tracks. Look at one work tape of *N*. Number the cells that the run uses from left to right: 1, 2, ..., at most *a* × *n*. The cells 1 to *a* go into cell 1 of *N*′, the next *a* cells into cell 2, and so on. So each cell of *N*′ contains the letter of the input, *a* symbols of each work tape, and marks for the heads. The first and the last cell also have a mark from the beginning on, so that *N*′ sees the ends, and they can store that the input head of *N* stands on the blank beside the word. *N*′ does one step of *N* by going over the *n* cells, as in the proof of Theorem 12.4. How does *N*′ know on which of the numbered cells the work head begins? It guesses this. If a work head later leaves the *a* × *n* cells, *N*′ gives up. For an accepting run of *N*, some guess is right.
3. *From N′ to the grammar.* A row describes a situation of *N*′. It has one symbol for each cell: a variable that contains the letter of the input at this place, the current symbol of the tape, and, for one cell, also the state of *N*′. The first rules produce the situation at the beginning, for *any* word with *n* ≥ 1 letters. They build it from right to left, with a special variable at the unfinished left end. The last one of these rules replaces the special variable by the first cell, with the state at the beginning. So no other rule can begin too early. The rules also write the marks for the first and the last cell. (If *n* = 1, one cell gets both.)
4. For each rule of *N*′, the grammar has rules that replace two variables side by side by two others (or one by one, if the head stays). In all these rules, the letter of the input is only copied.
5. If the state is *yes*, the variable with the state may be replaced by its letter of the input. And a variable beside a letter of Σ may be replaced by its own letter. So the row turns into the word *w*, one cell after the other.
6. No rule makes the row shorter. A letter of Σ can appear only after *N*′ has accepted. So the grammar produces exactly the words that *N* accepts. This shows (a).
7. *(b)* *n* is a ruler. Use Theorem 25.10(b) and (a).
8. *(c)* The words $`a^nb^nc^n`$ with *n* ≥ 1 are in L, so in NSPACE(*n*), but they are not context-free by Theorem 10.6. (The empty word makes no difference.) By Theorem 25.5, there is a language in SPACE($`n^3`$) that is not in SPACE($`n^2`$). By Theorem 25.3, NSPACE(*n*) ⊆ SPACE($`n^2`$). So this language is decidable but not of this kind.

</div>

<figure>
<img src="../figures/fig25-7.svg" width="680" alt="Derivation of ab in 7 rows: a over a in state start b over b; X over a b over b in state r; X over a in state l Y over b; X over a Y over b in state start; X over a Y over b in state yes; X over a b; a b">
<figcaption><b>Figure 25.7</b> A grammar that never shortens produces the word <i>ab</i>. Each cell has the letter of the input below and the symbol of the tape above. The colored cell contains the state. The machine replaces an <i>a</i> by X and a <i>b</i> by Y. Only after <i>yes</i>, the cells turn into letters.</figcaption>
</figure>

So the machines for this level are nondeterministic machines that use only the cells of the input, up to a constant factor. They are called *linear bounded automata*. The languages are called *context-sensitive*. In 1964, Sige-Yuki Kuroda proved part (a) and asked two questions [10]. Is this class closed under complement? (Part (b) answered it 23 years later.) And is NSPACE(*n*) = SPACE(*n*)? No generally accepted answer to this one is known (December 2026).

### Check yourself

1. Why does the argument of step 1 not work for general grammars?
2. Is every context-free language without the empty word in this class?

<details><summary>Answers</summary>

1. There, a row can be longer than the input and get shorter later. So we cannot give up when a row gets too long: we could lose the only derivation of the word.
2. Yes. Take a grammar in normal form (Theorem 9.9). Its rules *A* → *BC* and *A* → *a* never shorten a row.

</details>

## 25.7 A question that is provably hard

Until now, PSPACE-complete problems were only "probably hard". P = PSPACE is still possible. Now we come to a problem for which we *know* that no fast method exists.

The question is simple. The input is an alphabet Δ and a regular expression *e* over it. **ALL-WORDS** is the set of all such pairs for which *e* describes *all* words over Δ. (For grammars, the same question is undecidable, by Theorem 14.8.) In the second version, **ALL-WORDS-WITH-NUMBERS**, one may also write $`e^{k}`$ for *e* repeated *k* times, where *k* is a number in binary. In tools, this is written as `e{1000}`. This does not describe any new languages. But it makes expressions shorter: $`(a)^{1000000}`$ has about 20 signs instead of a million.

<div class="thm" id="thm-25-12" data-status="proved" data-uses="5.3 5.5 5.7 12.4 20.4 25.2 25.3 25.5 25.6">

**Theorem 25.12 (Meyer and Stockmeyer).** (a) ALL-WORDS is PSPACE-complete.

(b) ALL-WORDS-WITH-NUMBERS is not in PSPACE. So it is not in P, and not in NP.

</div>
<div class="proof">

*Idea.* We write down a run of a machine as one long word. A regular expression looks for mistakes. It misses exactly those words that begin like a run, contain no mistake, and already contain *yes*. So it describes everything if and only if there is no accepting run.

1. *ALL-WORDS is in PSPACE.* We look for a word that *e* does *not* describe. Turn *e* into an NFA with *q* states, with the construction of Theorem 5.7. So *q* is at most a polynomial. Guess a word letter by letter, and store only the set of states in which the NFA can be. These are *q* bits. If at some moment (also at the beginning, for the empty word) the set contains no accepting state, the word is found. There are $`2^q`$ sets, so stop after $`2^q`$ letters. This nondeterministic machine uses polynomial space. By Theorem 25.3, a deterministic one exists. Exchange yes and no.
2. *Runs as words.* Let *M* be a deterministic machine with one tape, on which the input *w* stands. On inputs with *n* letters, let it use only *m* cells (with *m* > *n* ≥ 1): the cell of the first letter and the *m* − 1 cells to its right. A situation is a row of *m* symbols: the content of the cells, and the cell under the head contains a pair of the state and the symbol. A run is written as #*C*₀#*C*₁#*C*₂#...#, with a sign # between the rows. Let Δ be the set of all these symbols, with #.
3. *What must be wrong?* The symbol at one place in the next row depends only on three symbols: the one above it, and its two neighbors. It stands exactly *m* + 1 places later. Let *N*(*a*, *b*, *c*) be the symbol that must stand below *b*, if *a* and *c* are its neighbors. (If *b* = #, then always *N*(*a*, *b*, *c*) = #, whatever *a* and *c* are. If *b* is not #, the three symbols lie in one row or at its border. If they contain two heads, choose any symbol, because this does not appear in a real run.) If the state is *yes* or *no*, the situation does not change any more.
4. The expression is the union of three parts. (See Figure 25.8.) **Bad step:** for all *a*, *b*, *c*, and all *d* ≠ *N*(*a*, *b*, *c*), the expression $`\Delta^* abc\,\Delta^{m-1} d\,\Delta^*`$. **No yes:** all words without a symbol that contains the state *yes*. **Bad beginning:** all words that do not begin with #*C*₀#. This means: the word is too short, $`(\Delta \cup \varepsilon)^{m+1}`$, or some place *j* = 0, ..., *m* + 1 is wrong, $`\Delta^{j}\,(\Delta - s_j)\,\Delta^*`$. Here $`s_j`$ is the symbol that should stand at place *j*, and Δ − $`s_j`$ is the union of all other symbols.
5. *This is right.* If *M* accepts *w*, write down its run until *yes* appears, and finish the row and the #. This word belongs to none of the three parts. On the other hand, take a word that belongs to none of them. It begins with #*C*₀#. Because there is no bad step, each symbol that follows is the right one, place by place. So the word is the beginning of the run of *M*. And it contains *yes*. So *M* accepts *w*.
6. *(a)* Let *L* be in PSPACE. The complement of *L* is also in PSPACE. Let *M* decide it with a polynomial *m*. The expression for *w* has polynomial length, and it describes everything if and only if *M* does *not* accept *w*. This means *w* ∈ *L*. (The empty word needs a special case: write a fixed expression with the right answer.) So ALL-WORDS is PSPACE-hard.
7. *(b)* With numbers, *m* may be exponential! $`\Delta^{m-1}`$ is written with the number *m* − 1 in binary. For $`m = 2^{an}`$, with a constant whole number *a*, this has *an* digits. Only the bad beginning needs care: *C*₀ consists of *n* symbols for *w* and then *m* − *n* blanks. For the places in *w* and for the two signs #, we write one expression each. For all blanks together, one is enough (here $`e^0`$ describes only the empty word): $`\Delta^{n+1}\,(\Delta \cup \varepsilon)^{m-n-1}\,(\Delta - \_)\,\Delta^*`$. So the expression has a polynomial length, and one can write it in polynomial time.
8. By Theorem 25.5, there is a language *L* in SPACE($`4^n`$) that is not in SPACE($`2^n`$). Its complement is in SPACE($`4^n`$), too. A machine for it with one tape needs at most $`m = 2^{an}`$ cells, for some constant *a* and all *n* ≥ 1. (Only cells to the right are used: put the left side on a second track.) So by steps 5 and 7, *L* ≤ₚ ALL-WORDS-WITH-NUMBERS.
9. Suppose that ALL-WORDS-WITH-NUMBERS is in PSPACE. Then *L* is in PSPACE: the translation needs polynomial time, so polynomial space, and its result has polynomial length. But every polynomial is at most a constant times $`2^n`$, so PSPACE ⊆ SPACE($`2^n`$). This contradicts the choice of *L*. By Theorem 25.2(d), P and NP are parts of PSPACE. So the problem is in none of them.

</div>

<figure>
<img src="../figures/fig25-8.svg" width="680" alt="The word: # (start,a) a _ _ # _ (odd,a) _ _ # _ _ (start,_) _ # _ (yes,_) _ _ #">
<figcaption><b>Figure 25.8</b> The beginning of a run as a word, for a machine with <i>m</i> = 4 cells and the input <i>aa</i>. The sign <i>d</i> is fixed by the three signs <i>a</i>, <i>b</i>, <i>c</i>, which stand one row earlier. A colored cell with two parts contains the head. If <i>d</i> were any other sign, the word would have a bad step.</figcaption>
</figure>

There is no "if" in part (b). It says: no program answers this question in polynomial time for all inputs, today or in a million years. The reason is not that we have not found it yet. How large is the difference between (a) and (b)? One can always write $`e^k`$ as *e*, *k* times. So a program can solve the second version. But the expressions can become exponentially long, and then this method needs exponential space. (Meyer and Stockmeyer used a sign for "twice" instead of numbers [2]. The idea is the same.)

### Check yourself

1. Why are there exactly *m* − 1 symbols between *c* and *d* in the bad step?
2. Let Δ = {*a*, *b*}. Does $`(a \cup b)^{5}(a \cup b)^* \cup (a \cup b \cup \varepsilon)^{3}`$ describe everything?

<details><summary>Answers</summary>

1. One row with its # has *m* + 1 symbols. So *d* stands *m* + 1 places after *b*. Between them are *c* and *m* − 1 more symbols.
2. No. The first part describes the words with at least 5 letters, the second one those with at most 3. A word with 4 letters is missing.

</details>

## From idea to use

**The idea.** A paper on machines with limited memory appeared in 1965, in the same year as the first large paper about time [16]. Savitch's theorem appeared in 1970 [1]. In 1972 and 1973, Albert Meyer and Larry Stockmeyer proved Theorem 25.12 and introduced quantified formulas as a standard problem [2, 3]. In 1987, two people solved the question about complements in the same year: Immerman, a researcher in the United States, and Szelepcsényi, a student in Bratislava [7, 8].

**News.** In 2025, Ryan Williams proved that every machine with several tapes that needs time *t* can be replaced by one that needs only about $`\sqrt{t \times \log t}`$ cells [4]. Before, one could only save a factor of log *t* [17]. The new proof uses a method for evaluating trees by James Cook and Ian Mertz [18]. In it, intermediate results are added *on top of* other data in the same cells, and are removed later. It has no direct use yet, but it changed what people think about time and space.

**Checking systems.** Does a system with many small parts ever come into a bad state? Such a system has exponentially many states, and the question is PATH in a graph that nobody can write down. It is in PSPACE by Theorem 25.3. It is also PSPACE-hard, because a Turing machine with *m* cells is itself such a system with *m* small parts. A second source of difficulty is the property. For properties written in *linear temporal logic*, with words such as "always" and "at some time", A. Prasad Sistla and Edmund Clarke proved in 1985 that the question is PSPACE-complete, even for graphs that one can write down [11]. This does not stop anybody. Tools store the visited states in compressed form, or use a SAT solver for a limited number of steps (Chapter 20). But if P ≠ PSPACE, no tool can be fast on all inputs.

**Planning.** A robot has a list of possible actions. Each one needs some facts and changes some facts. Is there a list of actions that leads to the goal? Tom Bylander showed in 1994 that this is PSPACE-complete [12]. As for sliding puzzles, the shortest plan can be exponentially long.

**Regular expressions with numbers.** Theorem 25.12(b) is about a question that search tools do not ask. But the numbers are a real problem for them, too. An automaton for `(a|b)*a(a|b){1000}` needs more than 1,000 states, and a deterministic one needs more than $`2^{1000}`$. So tools set limits. The library RE2, for example, refuses numbers above 1,000 [13].

**What is not used.** We know of no program that searches graphs with Savitch's method, because of the time. The method of Theorem 25.10 is not used, either: a program with a table for the visited vertices is simpler and much faster. Solvers for quantified formulas exist, and there are competitions for them, but they are used much less than SAT solvers.

## Summary

- We count only the cells of the work tapes. With log *n* cells, one can store a fixed number of counters and places.
- With space *s*(*n*), a machine has at most $`2^{c \times s(n)}`$ situations. So L ⊆ NL ⊆ P ⊆ NP ⊆ PSPACE ⊆ EXP. We know NL ≠ PSPACE and P ≠ EXP, but for no single step whether it is proper.
- Memory can be used again. So guessing can be replaced with the square of the space.
- More space gives more languages.
- TQBF is PSPACE-complete. The trick is one ∀ that lets one short formula speak about two halves. Games for two persons have the same structure.
- PATH is NL-complete. Whoever knows the number of reachable vertices can prove that one is not reachable. So nondeterministic space is closed under complement.
- Grammars that never shorten correspond to nondeterministic machines with linear space.
- For regular expressions with numbers, "does it describe everything?" is provably not in P.

This chapter leaves out space below log *n*, proofs for concrete games (see [5]), and Reingold's proof. Machines that combine ∃ and ∀ come in Chapter 26.

## Lab 25: Much time, little memory

**Goal.** Build the algorithms of this chapter and watch their memory. **Time:** about 4 hours. You can stop after each part. **Files:** [lab-25.zip](https://leorium.com/toc/downloads/lab-25.zip). Unpack it, and open a terminal in its folder.

```bash
sh run.sh
```

**Part 1. Predictions (10 minutes).** Fill in `predict.h`.

**Part 2. Savitch (30 minutes).** Write `reach`. The graph is hidden behind a function `edge(a, b)`. The test looks at the number of function calls that are open at the same time.

**Part 3. A proof for "no path" (75 minutes).** Write `prove` and `check`. The proof is a long list of numbers that contains all right guesses of Theorem 25.10. `prove` may use as much memory as it likes. `check` gets the numbers one by one and can never go back. It may keep only a few variables, and no array. The test tries to cheat it.

**Part 4. Quantified formulas (30 minutes).** Write `truth`, with the recursion of Theorem 25.7.

**Part 5. The short formula (75 minutes).** Write `squeeze`. It writes "one comes from *s* to *t* in at most $`2^i`$ steps" as a quantified formula, with the trick of Figure 25.5. Then your `truth` decides it.

**Questions to answer afterward.** (a) How long is your proof for "no path" in a graph with *m* vertices, at most? Why does its length not matter for NL? (b) What goes wrong if `check` does not compare the counter with *c*(*i*)? (c) `truth` needs a very long time for the formulas of Part 5, even for small graphs. Why is this no contradiction to Theorem 25.7?

<details><summary>Solution and answers (open after trying)</summary>

```c
int reach(Edge edge, int m, int a, int b, int i) {
    if (i == 0) return a == b || edge(a, b);
    for (int c = 0; c < m; c++)
        if (reach(edge, m, a, c, i - 1) && reach(edge, m, c, b, i - 1)) return 1;
    return 0;
}
```

```c
enum { MAXM = 50 };
static void put_way(int s, int v, const int *before, void (*put)(int)) {      /* before[v]: the vertex before v on a shortest way */
    if (v == s) return;
    put_way(s, before[v], before, put);
    put(v);
}
static void put_list(int m, int s, int i, const int *steps, const int *before, void (*put)(int)) {
    for (int v = 0; v < m; v++) {
        if (steps[v] < 0 || steps[v] > i) { put(0); continue; }
        put(1); put_way(s, v, before, put); put(-1);
    }
}
int prove(Edge edge, int m, int s, int t, void (*put)(int)) {
    int steps[MAXM], before[MAXM] = { 0 };
    for (int v = 0; v < m; v++) steps[v] = v == s ? 0 : -1;
    for (int i = 0; i < m; i++)
        for (int v = 0; v < m; v++)
            for (int u = 0; u < m && steps[v] == i; u++)
                if (steps[u] < 0 && edge(v, u)) { steps[u] = i + 1; before[u] = v; }
    if (steps[t] >= 0) return 0;
    for (int i = 0; i + 1 < m; i++)
        for (int u = 0; u < m; u++)
            if (steps[u] >= 0 && steps[u] <= i + 1) { put(1); put_way(s, u, before, put); put(-1); }
            else { put(0); put_list(m, s, i, steps, before, put); }
    put_list(m, s, m - 1, steps, before, put);
    return 1;
}

static int is_way(Edge edge, int m, int s, int v, int most, int (*next)(void)) {        /* read a way: does it lead to v with at most "most" steps? */
    int now = s;
    for (int k = 0; ; k++) {
        const int u = next();
        if (u == -1) return now == v;
        if (u < 0 || u >= m || k == most || !edge(now, u)) return 0;
        now = u;
    }
}
static int is_list(Edge edge, int m, int s, int u, int i, int count, int (*next)(void)) {     /* read a list for i: does it show that u is not in R(i + 1)? */
    int seen = 0;
    for (int v = 0; v < m; v++) {
        const int guess = next();
        if (guess == 0) continue;
        if (guess != 1 || !is_way(edge, m, s, v, i, next) || v == u || edge(v, u)) return 0;
        seen++;
    }
    return seen == count;
}
int check(Edge edge, int m, int s, int t, int (*next)(void)) {
    int count = 1;                                                    /* c(0) */
    for (int i = 0; i + 1 < m; i++) {
        int larger = 0;                                               /* c(i + 1) */
        for (int u = 0; u < m; u++) {
            const int guess = next();
            if (guess == 1) { if (!is_way(edge, m, s, u, i + 1, next)) return 0; larger++; }
            else if (guess != 0 || !is_list(edge, m, s, u, i, count, next)) return 0;
        }
        count = larger;
    }
    return is_list(edge, m, s, t, m - 1, count, next);
}
```

```c
int truth(const Form *f, char *value) {
    switch (f->kind) {
        case CONSTANT: return f->v;
        case VAR: return value[f->v];
        case NOT: return !truth(f->a, value);
        case AND: return truth(f->a, value) && truth(f->b, value);
        case OR: return truth(f->a, value) || truth(f->b, value);
        case EXISTS: case FORALL: {
            const char old = value[f->v];
            value[f->v] = 0; const int zero = truth(f->a, value);
            value[f->v] = 1; const int one = truth(f->a, value);      /* the same cells again */
            value[f->v] = old;
            return f->kind == EXISTS ? zero || one : zero && one;
        }
    }
    return 0;
}
```

```c
/* A group of variables is given by the number of its first variable. It stands for one vertex. */
static const Form *is(int x, int vertex, int bits) {
    const Form *f = constant(1);
    for (int k = 0; k < bits; k++) f = and(f, vertex >> k & 1 ? var(x + k) : not(var(x + k)));
    return f;
}
static const Form *same(int x, int y, int bits) {
    const Form *f = constant(1);
    for (int k = 0; k < bits; k++) f = and(f, or(and(var(x + k), var(y + k)), and(not(var(x + k)), not(var(y + k)))));
    return f;
}
static const Form *way(Edge edge, int bits, int a, int b, int i, int fresh) {     /* F_i(a, b). The variables from "fresh" on are not used yet. */
    if (i == 0) {
        const Form *f = same(a, b, bits);
        for (int p = 0; p < 1 << bits; p++) for (int q = 0; q < 1 << bits; q++) if (edge(p, q)) f = or(f, and(is(a, p, bits), is(b, q, bits)));
        return f;
    }
    const int c = fresh, x = c + bits, y = x + bits;
    const Form *left = and(same(x, a, bits), same(y, c, bits)), *right = and(same(x, c, bits), same(y, b, bits));
    const Form *f = or(not(or(left, right)), way(edge, bits, x, y, i - 1, y + bits));
    for (int k = 0; k < bits; k++) f = forall(x + k, forall(y + k, f));
    for (int k = 0; k < bits; k++) f = exists(c + k, f);
    return f;
}
const Form *squeeze(Edge edge, int bits, int s, int t, int i) {
    const Form *f = and(and(is(0, s, bits), is(bits, t, bits)), way(edge, bits, 0, bits, i, 2 * bits));
    for (int k = 0; k < 2 * bits; k++) f = exists(k, f);
    return f;
}
```

The predictions are 2, 1, 0, and 3.

(a) There are *m* rounds with *m* vertices *u*. For each one, there is a list with *m* vertices *v* and a way of at most *m* steps for each. So the length is at most a constant times $`m^4`$. A nondeterministic machine does not store its guesses. It uses each one at once and forgets it. (b) A cheater can say "*v* cannot be reached" about each vertex with an edge to *t*. Then the proof is accepted, although there is a path. (c) The theorem says that the formula is short and that `truth` needs little *memory*. It says nothing good about the time.

</details>

## Quiz 25

Allow 2 hours, on paper. Questions 4, 5, 6, 7, 8, 10, and 11 are well-known results or variants of them. Versions of them are in the textbooks [14] and [15].

1. Give the best class among L, NL, P, NP, PSPACE that this chapter shows for: (a) the words over {(, )} with matching parentheses; (b) graphs (directed) in which each vertex can be reached from each other one; (c) formulas (without quantifiers) that are true for all values.
2. True, false, or unknown? (a) NL ≠ P. (b) PSPACE is closed under complement. (c) SPACE(*n*) = SPACE($`n^2`$). (d) If L = P, then NP ≠ PSPACE or P ≠ NP.
3. *Find the mistake.* "PATH can be solved by a program that marks visited vertices. Each mark is one bit. Bits are the smallest unit of memory, so this is logarithmic space."
4. Show that the sum of two binary numbers can be computed with a constant times log *n* cells. (The output tape does not count. The output may be written with the lowest digit first.)
5. Show that the set of all directed graphs with a cycle is in NL and NL-hard. (*Hint for the second part:* make copies of the graph, one for each step.)
6. In the proof of Theorem 25.7, replace step 6 by ∀*X* ∀*Y* ∃*C* (...). Give a small graph, with *i* = 1, for which the new formula is true although there is no way of at most 2 steps from *A* to *B*. ($`F_0`$ says "same or one edge".)
7. Show that 2-SAT is in NL. (*Hint:* look at the graph of implications from Chapter 20, and use Theorem 25.10.)
8. Show that TQBF is not in NL.
9. No run of a machine visits more than *s*(*n*) work cells, but some runs go on forever. How can one change it so that every run stops and it accepts the same words, if *s* is a ruler?
10. Show: if every language in SPACE(*n*) is in P, then P = PSPACE. (*Hint:* make words longer.)
11. Show that P ≠ SPACE(*n*). (*Hint:* one of them is closed under ≤ₚ.) Do we know which one contains something that the other does not?
12. Show that there is a language in NSPACE($`n^3`$) that is not in NSPACE(*n*). Do you need Theorem 25.10 for this?

<details><summary>Answers</summary>

1. (a) L: count the open parentheses; the number never goes below 0 and is 0 at the end. (b) NL: go through all pairs of vertices, and guess a path for each. (c) PSPACE: try all values. (It is in coNP, and nobody knows whether it is in NP.)
2. (a) Unknown. (b) True: exchange yes and no. A deterministic machine always stops here. (c) False, by Theorem 25.5. (d) True. If all three equalities L = P, P = NP, and NP = PSPACE were true, then L = PSPACE, and so NL = PSPACE. This contradicts Theorem 25.5(b).
3. The number of *cells* is counted, not their size. There is one mark for each vertex, so *m* bits for *m* vertices. This is far more than log *m*.
4. Let a counter *i* go through the places from the lowest one on. For each *i*, find digit *i* in both numbers by counting, and add the carry, which is one bit. Write the result digit, and store the new carry. The memory: *i*, a counter for finding the digit, the lengths of the two numbers, and the carry.
5. *In NL:* guess a vertex *v*, and guess a path with at least one edge from *v* back to *v*, with at most *m* steps. *NL-hard:* given (*G*, *s*, *t*) with *m* vertices. The new graph has the vertices (*v*, *j*) for 0 ≤ *j* ≤ *m*. There are edges from (*v*, *j*) to (*u*, *j* + 1) if *v* = *u* or *G* has an edge from *v* to *u*. Each edge increases *j*, so there is no cycle yet. Add one edge from (*t*, *m*) to (*s*, 0). Now each cycle must use this edge, so there is a cycle if and only if there is a path from *s* to *t* in *G*. The new graph can be written with little memory.
6. Take a graph with the vertices *A* and *B* and without edges. The formula says: for each pair (*X*, *Y*) there is a *C* such that, if (*X*, *Y*) = (*A*, *C*) or (*X*, *Y*) = (*C*, *B*), then *X* and *Y* are the same or have an edge. For a pair with *X* = *Y*, the end is true. For *X* ≠ *Y*, we want a *C* with (*X*, *Y*) ≠ (*A*, *C*) and (*X*, *Y*) ≠ (*C*, *B*), so *C* ≠ *Y* if *X* = *A*, and *C* ≠ *X* if *Y* = *B*. For (*A*, *B*): *C* must be neither *B* nor *A*. So we need one more vertex, *D*, without edges. Then *C* = *D* works. For (*A*, *D*), take *C* = *A*. For (*D*, *B*), take *C* = *A*. For all other pairs, the condition is false for every *C*. So the formula is true for the graph with *A*, *B*, *D* and no edges, but there is no way from *A* to *B*.
7. The formula is *not* satisfiable if and only if for some variable *x*, there is a path from *x* to ¬*x* and a path from ¬*x* to *x* in the graph of implications. A nondeterministic machine guesses *x* and both paths. It can find the edges directly in the formula. So the complement of 2-SAT is in NL. By Theorem 25.10(b), 2-SAT is in NL.
8. Every language *L* in PSPACE has *L* ≤ₚ TQBF. If TQBF were in NL, it would be in P, and we would get only PSPACE = P. This is no contradiction yet. But look at the translation again: it writes the same parts again and again, with different numbers, and one can write it with little memory (counters for *i*, *j*, *s*, and *r* are enough). So *L* ≤ₗ TQBF. By Theorem 25.9(a), *L* would be in NL. Then NL = PSPACE, which contradicts Theorem 25.5(b).
9. Mark *s*(*n*) cells, and use them for a counter in base $`2^c`$, with the constant *c* of Theorem 25.2(a). A run with more than $`2^{c \times s(n)}`$ steps must have repeated a situation. If it is deterministic, it runs forever, so stop and say no. If it is nondeterministic: an accepting run without repetition is shorter, so stopping does not lose any word.
10. Let *L* be in SPACE($`n^k`$). Let *L*′ be the set of all words *w*#111...1 with *w* ∈ *L* and with total length at least $`|w|^k`$. The machine for *L*, on *w*, needs at most a constant times the length of the new word. So *L*′ is in SPACE(*n*), and so in P. To decide *w* ∈ *L* in polynomial time, write *w*#1...1 with the right length, which is polynomial, and use the method for *L*′. So *L* is in P.
11. P is closed under ≤ₚ (Theorem 20.5). Suppose that SPACE(*n*) = P. Then the condition in question 10 is true, so P = PSPACE. So SPACE(*n*) = PSPACE. This contradicts Theorem 25.5(c). We do not know which one is not contained in the other. Perhaps both are not.
12. NSPACE(*n*) ⊆ SPACE($`n^2`$) by Theorem 25.3. By Theorem 25.5, there is a language in SPACE($`n^3`$), and so in NSPACE($`n^3`$), that is not in SPACE($`n^2`$). We do not need Theorem 25.10 at all. (With it, one can prove finer statements, because a nondeterministic machine can then also say the opposite of a nondeterministic one. For example, one can separate NSPACE(*n*) and NSPACE($`n^2`$).)

If you missed question 1, 3, or 4, reread Section 25.1; for 2, 9, 10, 11, and 12, 25.3; for 6 and 8, 25.4; and for 5 and 7, 25.5.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| space complexity | 空間複雜度 | quantifier | 量詞 |
| work tape | 工作帶 | quantified boolean formula | 量化布林公式 |
| logarithmic space | 對數空間 | PSPACE-complete | PSPACE 完備 |
| space hierarchy theorem | 空間階層定理 | reachability | 可達性 |
| linear bounded automaton | 線性有界自動機 | context-sensitive language | 上下文有關語言 |

## References

1. Walter J. Savitch, "Relationships between Nondeterministic and Deterministic Tape Complexities", *Journal of Computer and System Sciences* 4(2), 1970, pp. 177–192. [doi:10.1016/S0022-0000(70)80006-X](https://doi.org/10.1016/S0022-0000%2870%2980006-X).
2. A. R. Meyer and L. J. Stockmeyer, "The Equivalence Problem for Regular Expressions with Squaring Requires Exponential Space", *13th Annual Symposium on Switching and Automata Theory*, 1972, pp. 125–129. [doi:10.1109/SWAT.1972.29](https://doi.org/10.1109/SWAT.1972.29).
3. L. J. Stockmeyer and A. R. Meyer, "Word Problems Requiring Exponential Time (Preliminary Report)", *STOC* 1973, pp. 1–9. [doi:10.1145/800125.804029](https://doi.org/10.1145/800125.804029).
4. R. Ryan Williams, "Simulating Time with Square-Root Space", *STOC* 2025, pp. 13–23. [doi:10.1145/3717823.3718225](https://doi.org/10.1145/3717823.3718225). Journal version: *Journal of the ACM* 73(3), 2026. [doi:10.1145/3798104](https://doi.org/10.1145/3798104).
5. Thomas J. Schaefer, "On the Complexity of Some Two-Person Perfect-Information Games", *Journal of Computer and System Sciences* 16(2), 1978, pp. 185–225. [doi:10.1016/0022-0000(78)90045-4](https://doi.org/10.1016/0022-0000%2878%2990045-4).
6. Robert A. Hearn and Erik D. Demaine, "PSPACE-Completeness of Sliding-Block Puzzles and Other Problems through the Nondeterministic Constraint Logic Model of Computation", *Theoretical Computer Science* 343(1–2), 2005, pp. 72–96. [doi:10.1016/j.tcs.2005.05.008](https://doi.org/10.1016/j.tcs.2005.05.008).
7. Neil Immerman, "Nondeterministic Space is Closed under Complementation", *SIAM Journal on Computing* 17(5), 1988, pp. 935–938. [doi:10.1137/0217058](https://doi.org/10.1137/0217058).
8. Róbert Szelepcsényi, "The Method of Forced Enumeration for Nondeterministic Automata", *Acta Informatica* 26(3), 1988, pp. 279–284. [doi:10.1007/BF00299636](https://doi.org/10.1007/BF00299636).
9. Omer Reingold, "Undirected Connectivity in Log-Space", *Journal of the ACM* 55(4), 2008, article 17. [doi:10.1145/1391289.1391291](https://doi.org/10.1145/1391289.1391291).
10. S.-Y. Kuroda, "Classes of Languages and Linear-Bounded Automata", *Information and Control* 7(2), 1964, pp. 207–223. [doi:10.1016/S0019-9958(64)90120-2](https://doi.org/10.1016/S0019-9958%2864%2990120-2).
11. A. P. Sistla and E. M. Clarke, "The Complexity of Propositional Linear Temporal Logics", *Journal of the ACM* 32(3), 1985, pp. 733–749. [doi:10.1145/3828.3837](https://doi.org/10.1145/3828.3837).
12. Tom Bylander, "The Computational Complexity of Propositional STRIPS Planning", *Artificial Intelligence* 69(1–2), 1994, pp. 165–204. [doi:10.1016/0004-3702(94)90081-7](https://doi.org/10.1016/0004-3702%2894%2990081-7).
13. ["RE2 syntax"](https://github.com/google/re2/wiki/Syntax). Opened in December 2026.
14. Michael Sipser, *Introduction to the Theory of Computation*, 3rd edition, Cengage, 2013, Chapters 8 and 9.
15. Dexter C. Kozen, *Theory of Computation*, Springer, 2006.
16. R. E. Stearns, J. Hartmanis, and P. M. Lewis II, "Hierarchies of Memory Limited Computations", *6th Annual Symposium on Switching Circuit Theory and Logical Design*, 1965, pp. 179–190. [doi:10.1109/FOCS.1965.11](https://doi.org/10.1109/FOCS.1965.11).
17. John Hopcroft, Wolfgang Paul, and Leslie Valiant, "On Time Versus Space", *Journal of the ACM* 24(2), 1977, pp. 332–337. [doi:10.1145/322003.322015](https://doi.org/10.1145/322003.322015).
18. James Cook and Ian Mertz, "Tree Evaluation Is in Space O(log n · log log n)", *STOC* 2024, pp. 1268–1278. [doi:10.1145/3618260.3649664](https://doi.org/10.1145/3618260.3649664).
