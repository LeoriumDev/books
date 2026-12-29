# Chapter 30. Circuits

A processor adds two numbers with 64 bits in a fraction of a nanosecond. At school, we learned to add from right to left, with a carry that walks through all digits. If a chip did it in this way, the last digit would have to wait for 63 others. Real chips do not wait. How is this possible?

And here is a different question. Let us build a chip for SAT: only for formulas with exactly 1,000 letters, and for nothing else. We may think about this chip for a million years, and find the cleverest tricks for just this length. Can the chip be small? Nobody knows. But we can prove that *if* small chips for SAT exist, something very surprising happens in the tower of Chapter 26.

Both questions are about **circuits**: calculations without loops, without memory, and without a program. A circuit is the simplest thing that computes. So many people hoped that one could finally prove for circuits what one cannot prove for machines: that some problem is hard. We will see how far one gets.

By the end of the chapter you should be able to:

- turn a function into a circuit, and a machine into a list of circuits;
- show by counting that most functions need huge circuits;
- say what P/poly is, and why it contains BPP;
- prove what happens to the hierarchy if SAT has small circuits;
- add two numbers in a few steps, and say which problems probably cannot be done in parallel.

You need Chapters 25, 26, and 28.

## 30.1 Programs without loops

<div class="thm" id="thm-30-1" data-status="definition" data-uses="">

**Definition 30.1 (circuit).** A **circuit** with *n* inputs is a list of **gates**. Its **signals** are the *n* input bits $`x_1, \dots, x_n`$ and the output bits of the gates. Each gate calculates a function of at most two bits, which are inputs of the circuit or outputs of *earlier* gates. One or more signals are marked as the **output** of the circuit.

The **size** of the circuit is the number of its gates. The **depth** of a signal is the largest number of gates on a way from an input to this signal (inputs have depth 0). The depth of the circuit is the largest depth of its outputs.

</div>

There are 16 functions of two bits. Among them are "and", "or", "different" (one also says *exclusive or* or XOR), "not *a*" (which ignores *b*), and the constants 0 and 1. Some books allow only "and", "or", and "not". Each of our gates can be replaced by at most four of those, so this changes sizes only by a constant factor.

One should not think of a circuit only as a piece of hardware. It is also a *program without loops*: each line calculates one bit from two earlier ones, and each line *runs* exactly once. (Its result may be used many times.)

<figure>
<img src="../figures/fig30-1.svg" width="680" alt="Full adder with 5 gates: s = a xor b xor c; carry = (a and b) or ((a xor b) and c). For a, b, c = 1, 1, 0 the sum bit is 0 and the carry is 1.">
<figcaption><b>Figure 30.1</b> A circuit that adds three bits. The two output bits together are the number of ones, from 0 to 3. It has 5 gates and depth 3. The values are for the input 1, 1, 0. Processors contain many copies of this circuit, which is called a <i>full adder</i>.</figcaption>
</figure>

Does every function have a circuit? Yes, but it may be large.

<div class="thm" id="thm-30-2" data-status="proved" data-uses="3.1 30.1">

**Theorem 30.2 (every function has a circuit).** For *n* ≥ 2, each function from {0, 1}$`^n`$ to {0, 1} has a circuit with at most $`2^n - 3`$ gates.

</div>
<div class="proof">

1. We use induction over *n*. For *n* = 2, one gate is enough, and $`2^2 - 3 = 1`$.
2. Let *n* ≥ 3. Let $`f_0`$ be the function that one gets from *f* if one fixes $`x_n`$ = 0, and $`f_1`$ the one for $`x_n`$ = 1. They have *n* − 1 inputs. By the induction hypothesis, each has a circuit with at most $`2^{n-1} - 3`$ gates.
3. *f* is "($`x_n`$ and $`f_1`$) or (not $`x_n`$, and $`f_0`$)". These are three more gates. ("Not *a*, and *b*" is one function of two bits.) All together, there are at most $`2 \times (2^{n-1} - 3) + 3 = 2^n - 3`$ gates.

</div>

For 3 bits, the theorem promises 5 gates. The truth is 4: the lab finds the size of a smallest circuit for each of the 256 functions of three bits. For large *n*, a better method needs only about $`2^n/n`$ gates. Oleg Lupanov showed this in 1958.

<figure>
<img src="../figures/fig30-2.svg" width="680" alt="Number of functions by size: 0 gates: 3, 1 gates: 35, 2 gates: 114, 3 gates: 80, 4 gates: 24">
<figcaption><b>Figure 30.2</b> All functions of three bits, counted by the size of their smallest circuit. The three functions with 0 gates are the inputs themselves. The majority of three bits needs 4 gates, as we saw in Chapter 26.</figcaption>
</figure>

### Check yourself

1. How many gates does one need to find out whether *n* bits are all 1? What is the smallest depth?
2. Why must a gate use only *earlier* signals?
3. A circuit has depth *d* and one output. How many inputs can influence the output, at most?

<details><summary>Answers</summary>

1. *n* − 1 gates "and" are enough. If one joins them as in a tournament, the depth is the smallest *k* with $`2^k \ge n`$. By question 3, it cannot be smaller. (Fewer gates are not possible, because each gate can join only two things, and all *n* inputs must reach the output.)
2. Otherwise, a signal could depend on itself. Real chips use such circles to store bits. Our circuits have no memory, so each signal has a clear value.
3. $`2^d`$. With depth 0, it is one input. A gate of depth *d* has two inputs of depth at most *d* − 1.

</details>

## 30.2 Most functions are hard

In 1949, Claude Shannon found a wonderful argument. It proves that there are functions that need enormous circuits. It proves even that *nearly all* functions do. And it does not name a single one.

The idea: count. There are many functions, and only few small circuits. (Shannon counted networks of switches. We count circuits of gates. The argument is the same.)

<div class="thm" id="thm-30-3" data-status="proved" data-uses="30.1">

**Theorem 30.3 (Shannon).** Let *n* ≥ 8. Of all functions from {0, 1}$`^n`$ to {0, 1}, the fraction of those that have a circuit with at most $`2^n/(3n)`$ gates is less than $`2^{-\frac{1}{3} \times 2^n}`$.

</div>
<div class="proof">

1. *How many functions are there?* Each function is a table with $`2^n`$ rows, and one bit in each row. So there are $`2^{2^n}`$ functions.
2. *How many circuits?* Let *s* be the largest whole number ≤ $`2^n/(3n)`$. First, leave out all gates after the output. Then the circuit can be filled up to exactly *s* gates with gates that copy the output. So we may assume that there are exactly *s* gates, and that the last one is the output. (If the output is an input of the circuit, one gate copies it.) For each gate, there are 16 functions, and fewer than *n* + *s* choices for each of its two inputs. So there are at most $`(16(n + s)^2)^s`$ such circuits.
3. For *n* ≥ 8, we have *s* ≥ *n*, because $`2^n \ge 3n^2`$. (For *n* = 8, 256 ≥ 192. From *n* to *n* + 1, the left side is doubled, and the right side grows by a smaller factor.) So the number of circuits is at most $`(16 \times 4s^2)^s = 2^{s(6 + 2\log_2 s)}`$.
4. We have $`\log_2 s \le n - \log_2(3n)`$, and $`\log_2(3n) \ge \log_2 24 \gt 4`$. So $`6 + 2\log_2 s \lt 2n - 2 \lt 2n`$. The exponent is less than $`2n \times 2^n/(3n) = \frac{2}{3} \times 2^n`$.
5. Each circuit calculates one function. So fewer than $`2^{\frac{2}{3} \times 2^n}`$ functions have such a circuit. Divide by the number of all functions: the fraction is less than $`2^{-\frac{1}{3} \times 2^n}`$.

</div>

<figure>
<img src="../figures/fig30-3.svg" width="680" alt="log2 of the number of functions and of circuits with at most 2^n/(3n) gates, for n = 8, 9, 10">
<figcaption><b>Figure 30.3</b> The two numbers of the proof, as powers of 2. For <i>n</i> = 8, there are 2²⁵⁶ functions, but fewer than 2¹²⁴ circuits with 10 gates. Even if each circuit calculated a different function, nearly all functions would be left over. For larger <i>n</i>, the bars get longer by a factor of about 2 for each step, and the picture stays the same.</figcaption>
</figure>

Let us feel this number. For *n* = 8, a random function has a circuit with 10 gates with a probability of less than $`2^{-85}`$. For *n* = 64, nearly every function needs more than $`9 \times 10^{16}`$ gates. If you choose a function by tossing coins, you get a hard one. But if somebody asks you, "please show me *one* hard function that is useful, and prove that it is hard", you have a problem. Nearly all functions are hard, and still nobody can show one of them.

### Check yourself

1. Does Shannon's theorem show that some language is not in P?
2. Why is it no contradiction that all functions that we use every day have small circuits?

<details><summary>Answers</summary>

1. With the results of the next section, yes: there are languages without polynomial circuits, and P has polynomial circuits. But we knew already that there are undecidable languages. The theorem does not say that a hard function belongs to a language in NP.
2. The functions that we use are not chosen at random. They have a short description, for example a program. Most functions have none.

</details>

## 30.3 One circuit for each length

A circuit has a fixed number of inputs. A language contains words of all lengths. So for a language, we need a list of circuits, one for each length.

<div class="thm" id="thm-30-4" data-status="definition" data-uses="30.1">

**Definition 30.4 (P/poly).** Let *L* be a language over {0, 1}. *L* is in **P/poly** if there are a polynomial *p* and circuits $`C_1, C_2, C_3, \dots`$ with this property: $`C_n`$ has *n* inputs, one output, and at most *p*(*n*) gates, and for each word *w* with *n* ≥ 1 letters, $`C_n`$ gives 1 if and only if *w* is in *L*.

</div>

(We do not care about the empty word. Languages over other alphabets are written with bits first.)

The definition says that the circuits must *exist*. It does not say that anybody can find them. This makes P/poly a strange class. On one side, it contains all of P. On the other side, it contains things that no program can do.

<figure>
<img src="../figures/fig30-4.svg" width="680" alt="Rows: step 0: state even on cell 0; step 1: state odd on cell 1; step 2: state odd on cell 2; step 3: state even on cell 3; step 4: state yes on cell 3">
<figcaption><b>Figure 30.4</b> From a machine to a circuit. Each row is the tape after one more step, and each cell is a few bits. Each new cell depends only on the three cells above it. So the same small circuit (one box) appears again and again. The run of this machine tests whether the word 101 contains an even number of ones.</figcaption>
</figure>

<div class="thm" id="thm-30-5" data-status="proved" data-uses="12.4 13.1 13.4 19.3 19.7 25.12 30.2 30.4">

**Theorem 30.5 (machines and circuits).** (a) P ⊆ P/poly.

(b) P/poly contains undecidable languages.

(c) *L* is in P/poly if and only if there are a language *R* in P, a polynomial *p*, and words $`a_1, a_2, a_3, \dots`$ over {0, 1} with |$`a_n`$| ≤ *p*(*n*) such that for each word *w* with *n* ≥ 1 letters: *w* is in *L* if and only if *w*#$`a_n`$ is in *R*.

</div>
<div class="proof">

1. *(a)* Let *M* be a machine with one tape that decides *L*, and that stops after at most *T* steps for words of length *n*, where *T* ≥ *n* is a polynomial in *n*. If it stops early, the last situation is repeated.
2. As in the proof of Theorem 25.12, let each cell contain a symbol, or, under the head, a pair of the state and the symbol. In *T* steps, the head reaches only the cells from −*T* to *T*. We write each cell with *b* bits, where *b* is a constant that depends only on *M*.
3. The content of a cell after one more step depends only on this cell and its two neighbors. So each of its *b* bits is a function of 3*b* bits. By Theorem 30.2, it has a circuit with at most $`2^{3b}`$ gates. This is a constant.
4. Build this for each cell from −*T* to *T* and for each of the *T* steps. (Take the cells −*T* − 1 and *T* + 1 as always blank.) The cells at the beginning are constants, or depend on one input bit. At the end, find out whether some cell contains the state *yes*, with a constant number of gates for each cell. So there are at most a constant times *T*² gates.
5. *(b)* Let *A* be any set of whole numbers ≥ 1. The language $`U_A`$ = {$`1^n`$ : *n* ∈ *A*} is in P/poly: if *n* is in *A*, $`C_n`$ tests whether all bits are 1, with *n* − 1 gates (or one gate for *n* = 1). Otherwise, $`C_n`$ is the constant 0. There is an undecidable set *A*: for example, let *n* be in *A* if the binary digits of *n* after the first 1 are a word in HALT, written with bits. From a program for $`U_A`$, one could make a program for HALT.
6. *(c)* If *L* is in P/poly, let $`a_n`$ be a description of $`C_n`$: a list of all gates. *R* consists of all *w*#*a* such that *a* describes a circuit with |*w*| inputs that gives 1 for *w*. One can calculate all gates one after the other in polynomial time.
7. In the other direction, let *R*, *p*, and the words $`a_n`$ be given. We may assume that all $`a_n`$ have exactly *p*(*n*) letters: use $`a_n`$10...0 instead (and *p* + 1), and let the machine for *R* first remove the end. By (a), there are circuits of polynomial size for *R*, where each letter of {0, 1, #} is written with two bits. Take the one for words of length *n* + 1 + *p*(*n*), and put in the constant bits of # and of $`a_n`$. The result has only *n* inputs left, and it decides *L* for the length *n*.

</div>

One calls the word $`a_n`$ an **advice**. It is a help that depends only on the *length* of the input. This explains the name P/poly: "P with polynomial advice". So the class describes what is possible if one may prepare for each length as long as one likes, and store the result.

Part (b) sounds like magic. It is not. The answers are simply written into the circuits, one bit for each length. Nobody can calculate these bits. One says that the circuits are **not uniform**.

Then why does one study this class? Because of part (a), read backward: *if a language is not in P/poly, it is not in P.* If SAT needs large circuits, then P ≠ NP. So one can try to prove P ≠ NP without talking about machines, loops, and tapes, only about finite networks of gates.

### Check yourself

1. Is there a language over {0, 1} that is not in P/poly?
2. A friend says: "Each finite language is in P/poly, and each language is finite if one looks at one length. So everything is in P/poly." What is wrong?
3. The lab turns a machine into a circuit. For a machine with *n*³ steps, how does the size grow by the method of (a)?

<details><summary>Answers</summary>

1. Yes. By Shannon's theorem, for each *n* ≥ 8 there is a function without a circuit of size $`2^n/(3n)`$. Take one for each *n*. This is larger than each polynomial for large *n*.
2. For each length, there is a circuit, but the size matters. It must be at most *p*(*n*) for *one* polynomial *p* and all *n*.
3. A constant times $`n^6`$. (There are better methods, with about *T* × log *T* gates.)

</details>

## 30.4 Coins, SAT, and small circuits

Advice can replace coins. The reason is a small miracle of counting: among all lists of coins, there is one that is good for *all words of this length at the same time*.

<div class="thm" id="thm-30-6" data-status="proved" data-uses="27.2 28.1 28.3 30.5">

**Theorem 30.6 (Adleman).** BPP ⊆ P/poly.

</div>
<div class="proof">

1. Let *L* be a language over {0, 1} in BPP. By Theorem 28.3(a), there is a program for *L* with polynomial time that is wrong with a probability of less than $`2^{-n}`$ for each word with *n* letters (take *q*(*n*) = *n* + 1). Let it use *m* coins.
2. Fix *n*, and choose the coins *r* once, uniformly. For each single word *w* with *n* letters, the probability that *r* leads to a wrong answer is less than $`2^{-n}`$. There are $`2^n`$ words. By the union bound, the probability that *r* leads to a wrong answer for *at least one* of them is less than $`2^n \times 2^{-n} = 1`$.
3. So there is a list $`r_n`$ that gives the right answer for all words with *n* letters. Take it as the advice $`a_n`$ in Theorem 30.5(c). The language *R* is the one from Definition 28.1.

</div>

<figure>
<img src="../figures/fig30-5.svg" width="680" alt="16 words, 40 lists of coins, at most two wrong answers in each row. Good columns: [0, 1, 5, 6, 7, 8, 10, 11, 12, 13, 16, 17, 19, 20, 21, 22, 24, 26, 28, 29, 30, 31, 33, 37, 38, 39].">
<figcaption><b>Figure 30.5</b> The proof as a table. Each row is a word, and each column is a list of coins. A dark cell is a wrong answer. Here there are 16 words and 40 lists, and each row contains at most 2 dark cells. So at most 32 columns contain a dark cell, and at least 8 are good for all words. One of the good columns is marked.</figcaption>
</figure>

Leonard Adleman published this in 1978 for RP [2]. The step to BPP, with Theorem 28.3, came a little later. So for each length, one could write the good coins into the program once and for all. The only trouble is finding them.

Now to SAT. Are there small circuits for it? If P = NP, yes. But perhaps P ≠ NP, and there are still small circuits, which are very hard to find. The next theorem says that this is not likely.

<div class="thm" id="thm-30-7" data-status="proved" data-uses="20.1 20.4 20.9 20.11 26.1 26.2 26.4 30.4 30.5">

**Theorem 30.7 (Karp and Lipton).** If NP ⊆ P/poly, then PH = $`\Sigma_2^P`$.

</div>
<div class="proof">

*Idea.* Take a statement "for all $`t_1`$, there is a $`t_2`$". If there is a small circuit for SAT, one can say instead: "*there is* a circuit such that *for all* $`t_1`$, the circuit finds a good $`t_2`$." The two quantifiers have changed their places! And if the circuit is wrong, we notice it, because we test what it finds.

1. *Formulas of one length.* We write formulas with bits in such a way that one can make each formula longer with useless letters, up to any larger length. Suppose that NP ⊆ P/poly. Then there is a polynomial *p* such that for each length *m*, there is a circuit with at most *p*(*m*) gates that decides SAT for formulas of length *m*.
2. *A search with a circuit that one does not trust.* Let *F* be a formula with the variables $`x_1, \dots, x_v`$, and let *D* be *any* circuit with *m* inputs, where *m* is large enough for the formulas that follow. We define a program *find*(*F*, *D*). It fixes one variable after the other. It asks *D* whether "*F* and $`x_1`$" is satisfiable (written with length *m*). If *D* says yes, it chooses $`x_1`$ = 1, and otherwise $`x_1`$ = 0. Then it asks about $`x_2`$ in the same way, for *F* together with the choice for $`x_1`$, and so on. At the end, it has values for all variables. It says **yes** if *F* is true for these values, and **no** otherwise.
3. *Two properties.* (i) If *find*(*F*, *D*) says yes, then *F* is satisfiable. This is true for *each* *D*, because the program has tested the values. (ii) If *D* is right for all formulas of length *m*, and *F* is satisfiable, then *find*(*F*, *D*) says yes: after each choice, the rest is still satisfiable, as in Theorem 20.11.
4. *Changing the quantifiers.* Let *L* be in $`\Pi_2^P`$: *w* is in *L* if and only if $`\forall t_1\ \exists t_2`$: *w*#$`t_1`$#$`t_2`$ ∈ *R*. The set *K* of all *w*#$`t_1`$ with $`\exists t_2`$: *w*#$`t_1`$#$`t_2`$ ∈ *R* is in NP (use another separator before $`t_2`$). So there is a fast translation *f* of *K* into SAT. For all $`t_1`$, the formula *f*(*w*#$`t_1`$) has a length that is at most a polynomial in |*w*|. Choose *m* as a polynomial in |*w*| that is large enough for step 2 for all these formulas.
5. We claim: *w* is in *L* if and only if there is a circuit *D* with *m* inputs and at most *p*(*m*) gates such that for all $`t_1`$, *find*(*f*(*w*#$`t_1`$), *D*) says yes.
6. If *w* is in *L*, take a circuit *D* that is right for length *m*. For each $`t_1`$, *f*(*w*#$`t_1`$) is satisfiable. By (ii), the program says yes. In the other direction, if there is such a *D*, then by (i), all formulas *f*(*w*#$`t_1`$) are satisfiable. So for each $`t_1`$, there is a $`t_2`$, and *w* is in *L*.
7. The statement in step 5 has the form ∃∀, followed by a fast check. A circuit with *p*(*m*) gates has a description of polynomial length. (Fill the words up to the same length, as always.) So *L* is in $`\Sigma_2^P`$. Therefore, $`\Pi_2^P`$ ⊆ $`\Sigma_2^P`$.
8. With complements, we also get $`\Sigma_2^P`$ ⊆ $`\Pi_2^P`$. So both classes are equal, and by Theorem 26.4(a), PH = $`\Sigma_2^P`$.

</div>

Richard Karp and Richard Lipton published the theorem in 1980. The form with level 2 contains an improvement by Michael Sipser [3]. People still make it stronger: a preprint of November 2026 lets the hierarchy fall to an even smaller class [16].

The proof uses a property of SAT that we know from Chapter 20: from a solver that only says "yes" or "no", one can make one that finds values, and *values can be tested*. A liar cannot convince us that a formula is satisfiable if it is not. We will use this idea again for proofs that talk (Chapter 32).

Most researchers believe that the hierarchy does not fall down. So they believe that SAT is not in P/poly. This means: for each list of circuits for SAT and each polynomial *p*, there are infinitely many lengths *n* for which the circuit has more than *p*(*n*) gates.

### Check yourself

1. In Figure 30.5, each row has at most 2 dark cells of 40. What is the largest number of rows for which the argument still works?
2. The error of a BPP program is 1/3. Can we still use the proof of Theorem 30.6 directly, without making the error small?
3. Where does the proof of Theorem 30.7 use the *for all* $`t_1`$ after the circuit?

<details><summary>Answers</summary>

1. 19: then at most 38 columns have a dark cell. With 20 rows, the dark cells could lie in all 40 columns.
2. No. With the error 1/3, already four words could spoil all lists of coins.
3. *One* circuit must be good for all $`t_1`$. This is possible because all formulas have the same length *m*, and there is one circuit for each length. If the circuit could depend on $`t_1`$, we would still have ∀∃.

</details>

## 30.5 Calculating at the same time

In a circuit, all gates of the same depth can work at the same time. So the *size* of a circuit is the amount of work, and the *depth* is the time, if one has as many workers as one likes.

Let us return to the addition. The digit number *i* of a sum depends on the carry that comes from the right. The method from school calculates the carries one after the other. So the depth grows like 2*n*. But one can prepare *before* the carry is known. A block of digits can do only three things with a carry: it makes one in any case, it passes on the one that comes in, or it never lets one out. And from two neighboring blocks, one easily finds out what they do together.

<div class="thm" id="thm-30-8" data-status="proved" data-uses="3.1 30.1">

**Theorem 30.8 (adding fast).** Let *n* ≥ 1, and let *k* be the smallest whole number with $`2^k \ge n`$. There is a circuit with depth at most 2*k* + 2 and at most 3*n*(*k* + 1) gates that adds two numbers with *n* bits.

</div>
<div class="proof">

1. Let $`x_i`$ and $`y_i`$ be the bits, beginning with *i* = 0 for the lowest one. For a block of positions from *j* to *i* (*j* ≤ *i*), let *G*(*i*, *j*) be 1 if the block **makes** a carry: adding only these digits, without a carry from the right, gives a carry to the left. Let *P*(*i*, *j*) be 1 if $`x_l \ne y_l`$ for all *l* from *j* to *i*. Then the block **passes** a carry on.
2. If a carry *c* comes in from the right, the carry that goes out is "*G*, or (*P* and *c*)". For one position, one sees this from the four cases. For a longer block: without *P*, some position has two equal bits, and the carry behind it does not depend on what comes from the right. So the outgoing carry is *G*. With *P*, all digit sums are 1, so *c* walks through, and *G* = 0.
3. *Joining two blocks.* Let the block from *j* to *i* consist of a left part (*l* + 1 to *i*) and a right part (*j* to *l*). By step 2, with *c* = *G* of the right part,

    $$G(i, j) = G(i, l{+}1) \text{ or } (P(i, l{+}1) \text{ and } G(l, j)), \qquad P(i, j) = P(i, l{+}1) \text{ and } P(l, j).$$

    These are three gates. If *G* has depth at most *d* and *P* at most *d* for the parts, the new depth is at most *d* + 2.

4. *The circuit.* First calculate *G*(*i*, *i*) = "$`x_i`$ and $`y_i`$" and *P*(*i*, *i*) = "$`x_i`$ is different from $`y_i`$" for each *i*. These are 2*n* gates with depth 1. Then there are *k* rounds. After round *t*, we have *G* and *P* for each *i* and for the block that ends at *i* and has $`2^t`$ positions (or begins at 0, if there are fewer). By step 3, one round needs at most 3*n* gates, and makes the depth larger by at most 2.
5. After *k* rounds, all blocks begin at 0. *G*(*i*, 0) is the carry that goes from position *i* to position *i* + 1. So the bit number *i* of the sum is "*P*(*i*, *i*) is different from *G*(*i* − 1, 0)" for 1 ≤ *i* < *n*. Bit 0 is *P*(0, 0), and bit *n* is *G*(*n* − 1, 0). These are fewer than *n* gates.
6. The depth is at most 1 + 2*k* + 1. There are at most 2*n* + 3*nk* + *n* = 3*n*(*k* + 1) gates.

</div>

For 64 bits, the theorem gives a depth of at most 14. (The solution of the lab has depth 13 and 1,154 gates.) The method from school has depth 127. But it needs only 317 gates, 5 for each position except the first one.

<figure>
<img src="../figures/fig30-6.svg" width="680" alt="round 0: ppmp–pmp; round 1: pmm––mmp; round 2: mmm––mmp; round 3: mmm––mmp">
<figcaption><b>Figure 30.6</b> The carries of 10110110 + 01100011, with 8 positions. Each cell says what its block does: <i>m</i> makes a carry, <i>p</i> passes it on, – stops it. In each round, a cell is joined with the cell 1, 2, or 4 places to the right (lines for position 7). After three rounds, each cell knows its carry.</figcaption>
</figure>

Which problems can be solved in this way, very fast with many workers? "Very fast" shall mean a power of log *n*. In this section, log *n* is the number of binary digits of *n*, as in Chapter 25.

<div class="thm" id="thm-30-9" data-status="definition" data-uses="25.1 30.1 30.4">

**Definition 30.9 (NC).** Let *i* ≥ 1. A language *L* over {0, 1} is in **NC**$`^i`$ if there are circuits $`C_1, C_2, \dots`$ that decide *L* as in Definition 30.4, such that

- $`C_n`$ has at most *p*(*n*) gates, for a polynomial *p*, and a depth of at most *d* × (log *n*)$`^i`$, for a constant *d*;
- a deterministic machine that uses space log *n* (times a constant) writes $`C_n`$ on an output tape when it gets the word $`1^n`$.

**NC** is the union of all NC$`^i`$.

</div>

The second condition says that the circuits have a simple plan. Without it, the class would contain undecidable languages again. The name NC means "Nick's class", after Nicholas Pippenger, who studied such circuits in 1979 [4].

Can everything in P be done in this way? We do not know. But as in Chapter 20, we can say which problems are the last candidates.

<div class="thm" id="thm-30-10" data-status="proved" data-uses="19.7 25.2 25.8 30.5">

**Theorem 30.10 (the hardest problems in P).** Let CIRCUIT-VALUE be the set of all pairs of a circuit with one output and an input for it, for which the circuit gives 1. CIRCUIT-VALUE is in P, and *L* ≤ₗ CIRCUIT-VALUE for each language *L* in P.

</div>
<div class="proof">

1. *In P:* calculate the gates one after the other, as they stand in the list.
2. *The translation.* Let *L* be in P. If *L* has another alphabet, write its letters with bits first. For the empty word, write a fixed circuit with the right answer. For a word *w* of length *n* ≥ 1, take the circuit from the proof of Theorem 30.5(a) and the input *w*. The circuit gives 1 if and only if *w* is in *L*. We must show that a machine with little memory can write it.
3. The circuit is built from copies of one fixed piece, which depends only on the machine for *L*. For each step *t* and each cell *j*, there is one copy, in this order. Take the number of steps as *T* = *c* × $`n^k`$ + *c*, so that one can calculate it. The numbers of the gates in a copy are found from *t*, *j*, and *T* by a few additions and multiplications. So the machine stores only a constant number of counters, and each is at most a polynomial in *n*. Each has at most a constant times log *n* digits. The last part, the search for *yes*, is a chain of gates, which is written in the same way.

</div>

A language in P with this property is called **P-complete**. Richard Ladner proved this theorem in 1975 [5]. It is the "Cook-Levin theorem" of the class P.

<div class="thm" id="thm-30-11" data-status="proved" data-uses="25.2 25.8 25.9 30.9 30.10">

**Theorem 30.11 (what can be done in parallel).** (a) NL ⊆ NC$`^2`$. (b) NC ⊆ P. (c) If some P-complete language over {0, 1} is in NC, then NC contains each language over {0, 1} that is in P.

</div>
<div class="proof">

1. *(a)* Let *N* be a nondeterministic machine that uses space log *n* and decides *L*. As in Theorem 25.9, we ask for a path in the graph of situations. Let *V* be the number of all words that could describe a situation for inputs of length *n*. It is at most a polynomial in *n*.
2. Make a table *A* with *V* rows and *V* columns. *A*[*u*, *v*] is 1 if *u* = *v*, or if *N* can go from *u* to *v* in one step. The word *u* says where the input head is. So this entry depends on *at most one* letter of the input: it is a constant, an input bit, or its opposite. This has depth at most 1.
3. *Square the table.* Let *A*′[*u*, *v*] be the "or" of all "*A*[*u*, *z*] and *A*[*z*, *v*]" for all *z*. This is 1 if and only if there is a path from *u* to *v* with at most 2 steps. The "or" of *V* bits has depth at most log *V*, as a tournament. So the depth grows by at most 1 + log *V*.
4. Repeat this log *V* times. Then the table tells us about all paths with at most $`2^{\log V} \ge V`$ steps. A shortest path is never longer. At the end, take the "or" of the entries for the situation at the beginning and all situations with *yes*. The depth is at most 1 + (log *V*) × (1 + log *V*) + log *V*, and log *V* is at most a constant times log *n*. There are at most a constant times *V*³ × log *V* gates. The plan is regular, and one needs only a few counters to write it.
5. *(b)* Write the circuit $`C_n`$. This needs little memory, so only polynomial time (Theorem 25.2). Then calculate its value for the input.
6. *(c)* Let *K* be P-complete and in NC$`^i`$, and let *L* be in P. There is a translation *f* from *L* to *K* that needs only log *n* memory. |*f*(*w*)| is at most *q*(*n*) for some polynomial *q*.
7. Write *w* and *j* together as one word over {0, 1}, where *j* always has the same number of digits for the same length of *w*, at most a constant times log *n*. The set of all (*w*, *j*) such that *f*(*w*) has at least *j* letters is *one* language, and so is the set of all (*w*, *j*) such that letter *j* of *f*(*w*) is a 1. A machine with memory log *n* can decide both: it calculates *f*(*w*), counts the letters, and does not store them. So by (a), both languages have circuits with depth at most a constant times (log *n*)². For each *j* from 1 to *q*(*n*) + 1, take a copy, and put in the digits of *j* as constants. One machine can write all these copies. It only has to count *j*.
8. The outputs of these circuits go into the circuits for *K* for all lengths from 1 to *q*(*n*), at the same time. At the end, choose the answer of the circuit for the right length: for each length *m*, take "the length is at least *m*, and not at least *m* + 1, and the circuit for *m* says 1", and join all of them with "or". (An empty *f*(*w*) gives a constant answer.) The depth is at most a constant times (log *n*)² + (log *q*(*n*))$`^i`$ + log *q*(*n*). So *L* is in NC. These circuits, too, can be written with little memory.

</div>

So we have a chain: L ⊆ NL ⊆ NC$`^2`$ ⊆ NC ⊆ P. Most researchers believe that NC ≠ P. Then a P-complete problem has no fast parallel method of this kind: some calculations are sequential by nature. Each step needs the result of the one before. The run of a program is the best example, and this is what CIRCUIT-VALUE says.

### Check yourself

1. A family of circuits has size *n*³ and depth (log *n*)². With one worker who calculates one gate in each step, how long does it take? And with *n*³ workers?
2. Somebody shows that CIRCUIT-VALUE is in L. What follows?
3. Why do we use ≤ₗ and not ≤ₚ for P-complete languages?

<details><summary>Answers</summary>

1. *n*³ steps. With *n*³ workers, (log *n*)² steps, one for each depth.
2. L = P, by Theorem 25.9(a).
3. With ≤ₚ, each language in P could be translated into nearly every other one: the translation solves the problem itself, and writes down a simple "yes" or "no" example.

</details>

## 30.6 Why can nobody prove that SAT is hard?

Shannon's argument of 1949 shows that nearly all functions need more than $`2^n/(3n)`$ gates. For P ≠ NP, it would be enough to show for *one* language in NP that no polynomial is enough. What do we know after more than 70 years?

<div class="thm" id="thm-30-12" data-status="cited" data-uses="20.8 30.1">

**Theorem 30.12 (what is known).** (a) There is a language in P such that for each length *n*, the circuits need at least 3.1*n* − *g*(*n*) gates, where *g*(*n*)/*n* comes as close to 0 as one likes when *n* grows (Jiatu Li and Tianqi Yang, 2022 [6]).

(b) Let *c* < 2 cos(π/7) ≈ 1.80. No program decides SAT for formulas of length *n* in time $`n^c`$ if it may use only memory $`n^{o(1)}`$, which means: less than $`n^\varepsilon`$ for each *ε* > 0 and all large *n* (Ryan Williams, 2008 [7]).

</div>

Read (a) again. We believe that SAT needs more than each polynomial. We can prove, for a specially built function, about *three gates for each input* (with our gates, that is, all 16 functions of two bits). In the autumn of 2026, a report by Om Swostik Mishra and Rahul Santhanam announced a bound of about 4*n* gates [15]. As far as we know, it has not been checked by reviewers yet (December 2026). And for no problem in NP can anybody prove that it needs 5*n* gates of this kind. The distance between what we believe and what we can prove is enormous.

Part (b) is a different kind of result. It does not talk about circuits. It says that SAT cannot be solved with *little time and little memory together*. It is one of the few things that we know for certain about SAT. Its proof uses alternating machines, as in Chapter 26.

Why is it so difficult? A proof for circuits must find a property that all small circuits have, and that SAT does not have. For *weak* kinds of circuits, this works very well. If only a constant depth is allowed (and "and" and "or" with any number of inputs), one can prove that even the *parity* of *n* bits (is the number of ones odd?) needs a size that is larger than all polynomials. Chapter 36 shows this. It also explains why the same kind of proof probably fails for all circuits. This is the second barrier, after the one of Theorem 26.10.

### Check yourself

1. Suppose that somebody proves that SAT needs circuits with *n*² gates. Does P ≠ NP follow?
2. Somebody proves that SAT needs $`n^{\log n}`$ gates. What follows?

<details><summary>Answers</summary>

1. No. A quadratic size is still polynomial. But it would be a sensation.
2. This is larger than each polynomial. So SAT is not in P/poly, and by Theorem 30.5(a), P ≠ NP.

</details>

## From idea to use

**The idea.** In his master's thesis of 1937 (published in 1938), Claude Shannon showed how to describe circuits of switches with the logic of "and", "or", and "not" [8]. (Akira Nakashima, an engineer in Japan, had published similar ideas a few years earlier.) The counting argument is from his paper of 1949 [1].

**Chips.** Today, almost nobody draws gates by hand. An engineer writes a program in a language for hardware, and a tool turns it into gates (*logic synthesis*). The tool must find small and flat circuits. As we saw in Chapter 26, the smallest one is out of reach, so it improves the circuit in many small steps. An open tool of this kind is ABC, from the University of California in Berkeley [9]. After each change, one has to check that the new circuit still calculates the same function. This question is in coNP, and the tools answer it with SAT solvers, as in Chapter 22.

**Adders.** The circuit of Theorem 30.8 is known by the names of Peter Kogge and Harold Stone, who described the general method in 1973 [10]. Richard Brent and H. T. Kung found a version in 1982 with fewer gates and wires, but nearly twice the depth [11]. Designers choose between such versions, because wires need space, too. Our depth counts only gates. In a real chip, long wires also cost time.

**Many inputs at once.** The function `run` of the lab calculates a circuit for 64 inputs at the same time, with ordinary instructions for words of 64 bits. This trick is called *bit slicing*. In 1997, Eli Biham used it to make a program for the encryption method DES much faster [12]. It has another advantage: the time does not depend on the data, because a circuit has no branches. So an enemy with a stopwatch learns nothing.

**Unrolling.** Tools that check programs up to a limit of steps, as in Chapter 23, do what Theorem 30.5(a) does. They turn a loop into many copies of its body, and the whole run into one large circuit or formula.

**What is not used.** P/poly is a class for proofs. Nobody builds a chip only for formulas with 1,000 letters. NC was meant as a theory of parallel computers, but the model is too generous: *n*³ processors do not exist, and in real machines, moving the data often costs more than calculating. What remained is the way of thinking in *work* and *depth*, and the knowledge that a P-complete problem gives little hope for large speedups in general.

## Summary

- A circuit is a program without loops. Size is work, and depth is time with many workers.
- Each function of *n* ≥ 2 bits has a circuit with at most $`2^n`$ − 3 gates. Nearly all functions need more than $`2^n/(3n)`$.
- P/poly: circuits of polynomial size, one for each length, or: polynomial time with advice. It contains P, BPP, and undecidable languages.
- If SAT has small circuits, the polynomial hierarchy falls down to level 2.
- Two numbers with *n* bits can be added with depth about 2 log *n*.
- L ⊆ NL ⊆ NC$`^2`$ ⊆ NC ⊆ P. CIRCUIT-VALUE is P-complete. So it is in NC only if NC = P.
- For no language in NP do we know a proof that it needs more than a small constant times *n* gates.

This chapter leaves out Lupanov's construction, circuits with majority gates, NC$`^1`$ and its many descriptions, and sorting networks. For circuits of constant depth, see Chapter 36.

## Lab 30: Circuits

**Goal.** Run circuits, find all smallest circuits for three bits, build a fast adder, and turn a machine into a circuit. **Time:** about 5 hours. You can stop after each part. **Files:** [lab-30.zip](https://leorium.com/toc/downloads/lab-30.zip). Unpack it, and open a terminal in its folder.

```bash
sh run.sh
```

**Part 1. Predictions (10 minutes).** Fill in `predict.h`.

**Part 2. Run a circuit (45 minutes).** Write `run` and `depth`.

**Part 3. The smallest circuits (60 minutes).** Write `least`. *Hint:* a function of three bits is a number with 8 bits. A list of signals is a list of such numbers. Try all circuits with 1 gate, then with 2, and so on.

**Part 4. A fast adder (75 minutes).** Write `add`, as in Theorem 30.8.

**Part 5. A machine becomes a circuit (90 minutes).** Write `unroll`, as in Theorem 30.5(a). *Hint:* use one signal for "cell *j* contains the symbol *s*", and one for "the head is on cell *j*, and the state is *q*".

**Questions to answer afterward.** (a) How many functions of three bits need 4 gates? Is the majority one of them? (b) Your `add` for *n* = 64 has how many gates and which depth? What would the method from school have? (c) In Part 5, the circuit for 30 steps works for *all* words of length *n*. What must you do for longer words?

<details><summary>Solution and answers (open after trying)</summary>

```c
void run(const Circuit *c, const uint64_t *in, uint64_t *all) {
    for (int i = 0; i < c->n; i++) all[i] = in[i];
    for (int g = 0; g < c->size; g++) {
        const uint64_t a = all[c->g[g].a], b = all[c->g[g].b]; const int t = c->g[g].type;
        all[c->n + g] = (t & 1 ? ~a & ~b : 0) | (t & 2 ? ~a & b : 0) | (t & 4 ? a & ~b : 0) | (t & 8 ? a & b : 0);
    }
}
int depth(const Circuit *c, int signal) {
    int *d = calloc((size_t)signal + 1, sizeof(int));                 /* depths of all signals up to this one; the inputs have 0 */
    if (!d) exit(2);
    for (int s = c->n; s <= signal; s++) { const Gate g = c->g[s - c->n]; d[s] = 1 + (d[g.a] > d[g.b] ? d[g.a] : d[g.b]); }
    const int result = d[signal]; free(d); return result;
}
```

```c
static void more(int *t, int k, int left, int used, int *count) {     /* t[0 ... k-1]: the signals so far, with "used" gates */
    for (int i = 0; i < k; i++) for (int j = 0; j < i; j++) for (int type = 0; type < 16; type++) {
        const int a = t[i], b = t[j];
        const int r = ((type & 1 ? ~a & ~b : 0) | (type & 2 ? ~a & b : 0) | (type & 4 ? a & ~b : 0) | (type & 8 ? a & b : 0)) & 255;
        if (used + 1 < count[r]) count[r] = used + 1;
        if (left > 1) { t[k] = r; more(t, k + 1, left - 1, used + 1, count); }
    }
}
void least(int count[256]) {
    for (int t = 0; t < 256; t++) count[t] = 99;
    count[0xAA] = count[0xCC] = count[0xF0] = 0;
    for (int size = 1, open = 1; open; size++) {                      /* try all circuits with 1, 2, 3, ... gates, until each function has one */
        int t[16] = { 0xAA, 0xCC, 0xF0 }; more(t, 3, size, 0, count);
        open = 0; for (int f = 0; f < 256; f++) open |= count[f] == 99;
    }
}
```

```c
void add(int n, Circuit *c, int *sum) {
    int g[64], p[64], diff[64];                                       /* for a block of positions that ends at i: it makes a carry; it passes a carry on */
    for (int i = 0; i < n; i++) { g[i] = gate(c, AND, i, n + i); p[i] = diff[i] = gate(c, XOR, i, n + i); }
    for (int w = 1; w < n; w *= 2)                                    /* now the blocks have w positions (or begin at 0): join two of them */
        for (int i = n - 1; i >= w; i--) {
            g[i] = gate(c, OR, g[i], gate(c, AND, p[i], g[i - w]));
            p[i] = gate(c, AND, p[i], p[i - w]);
        }
    sum[0] = diff[0]; sum[n] = g[n - 1];
    for (int i = 1; i < n; i++) sum[i] = gate(c, XOR, diff[i], g[i - 1]);
}
```

```c
int unroll(const Machine *m, int n, int steps, Circuit *c) {
    const int off = gate(c, 0, 0, 0), on = gate(c, 15, 0, 0), cells = 2 * steps + 3, zero = steps + 1;       /* cell j of the tape is number zero + j here. One more on each side. */
    const int wide = cells > zero + n ? cells : zero + n;
    typedef struct { int is[4], at[10]; } Cell;                       /* signals: "contains symbol s", "the head is here, in state q" */
    Cell *now = calloc((size_t)wide, sizeof *now), *next = calloc((size_t)wide, sizeof *next); if (!now || !next) exit(2);
    for (int j = 0; j < wide; j++) {
        const int i = j - zero, letter = i >= 0 && i < n;
        now[j].is[0] = letter ? gate(c, 1, i, i) : off; now[j].is[1] = letter ? i : off; now[j].is[2] = letter ? off : on; now[j].is[3] = off;
        for (int q = 0; q < 10; q++) now[j].at[q] = j == zero && q == 0 ? on : off;
    }
    for (int t = 0; t < steps; t++) {
        for (int j = 0; j < wide; j++) {
            for (int s = 0; s < 4; s++) next[j].is[s] = off;
            for (int q = 0; q < 10; q++) next[j].at[q] = q >= YES ? now[j].at[q] : off;
        }
        for (int j = 1; j < wide - 1; j++) {
            int busy = off;                                           /* the head is here, and the machine still works */
            for (int q = 0; q < m->states; q++) {
                busy = gate(c, OR, busy, now[j].at[q]);
                for (int s = 0; s < 4; s++) {
                    const Rule r = m->rule[q][s]; const int fire = gate(c, AND, now[j].at[q], now[j].is[s]);
                    next[j].is[r.write] = gate(c, OR, next[j].is[r.write], fire);
                    next[j + r.move].at[r.next] = gate(c, OR, next[j + r.move].at[r.next], fire);
                }
            }
            for (int s = 0; s < 4; s++) next[j].is[s] = gate(c, OR, next[j].is[s], gate(c, 2, busy, now[j].is[s]));     /* type 2: not busy, and s */
        }
        for (int s = 0; s < 4; s++) { next[0].is[s] = now[0].is[s]; next[wide - 1].is[s] = now[wide - 1].is[s]; }
        Cell *old = now; now = next; next = old;
    }
    int yes = off; for (int j = 0; j < wide; j++) yes = gate(c, OR, yes, now[j].at[YES]);
    free(now); free(next); return yes;
}
```

The predictions are 32, 4, 1, and 2. The last one is the interesting one: small circuits for SAT could exist, although nobody could find them fast.

(a) 24 of the 256, and the majority is one of them. (b) Our solution has 1,154 gates and depth 13. (Blocks that begin at 0 are not joined again.) The method from school needs 5 gates for each position (2 for the first one), so 317, and depth 127. (c) Build a new circuit. This is why we need a list of circuits for a language.

One more remark about Part 3. You may also have looked for the smallest *formulas*, where each signal is used only once. For three bits, this gives the same 256 numbers. For more bits, or for more than one output, it can be better to use a signal twice.

</details>

## Quiz 30

Allow 2 hours, on paper. Questions 2, 4, 5, 6, 7, 8, 10, 11, and 12 are well-known results or variants of them. Versions of them are in many textbooks, for example in [13].

1. Give a circuit with at most 3*n* − 3 gates that finds out whether exactly one of *n* ≥ 2 bits is 1. (*Hint:* go through the bits and remember two things: "at least one so far" and "at least two so far".)
2. Show that each function of *n* bits that depends on all of its inputs needs at least *n* − 1 gates.
3. *Find the mistake.* "By Shannon's theorem, for each *n* there are functions that need more than $`2^n/(3n)`$ gates. Let *f* be the first one of them in the order of their tables. This *f* is a clearly described function. So we have found a hard language in NP, and P ≠ NP."
4. Show that there is a language that can be decided with space $`4^n`$ (times a constant) and is not in P/poly.
5. A language is called *thin* if there is a polynomial *p* such that it contains at most *p*(*n*) words of each length *n*. Show that each thin language over {0, 1} is in P/poly.
6. Suppose that SAT ≤ₚ *K* for a thin language *K*. What follows from Theorem 30.7?
7. Is P/poly closed under complement, union, and intersection?
8. A circuit has depth *d* and one output. Show that it has the same function as a circuit with at most $`2^d - 1`$ gates. (*Hint:* how large can a tree be?)
9. Add 0111 and 0001 with the method of Theorem 30.8. Write down *G* and *P* for each position, and for each block after round 1 and round 2.
10. Multiplying two numbers with *n* bits means adding *n* numbers with at most 2*n* bits. Describe a circuit with depth at most a constant times (log *n*)².
11. Let MONOTONE-CIRCUIT-VALUE be the version of CIRCUIT-VALUE in which only "and" and "or" gates are allowed (and the constants 0 and 1 as inputs). Show that it is P-complete. (*Hint:* for each signal, calculate also its opposite.)
12. In Theorem 30.6, the good coins exist for each length. Why do we not simply let the machine search for them, and get BPP = P?

<details><summary>Answers</summary>

1. Let $`a_i`$ be "at least one of the first *i* bits is 1" and $`b_i`$ "at least two". $`a_1 = x_1`$ and $`b_1`$ = 0. Then $`a_{i+1}`$ = "$`a_i`$ or $`x_{i+1}`$", and $`b_{i+1}`$ = "$`b_i`$, or ($`a_i`$ and $`x_{i+1}`$)". At the end, take "$`a_n`$ and not $`b_n`$". For *i* = 1, $`b_2`$ needs only one gate. So there are (*n* − 1) + 1 + 2(*n* − 2) + 1 = 3*n* − 3 gates for *n* ≥ 2.
2. Leave out all gates from which no way leads to the output. In the rest, each signal except the output is used at least once as an input of a gate. There are *n* + *s* signals, so at least *n* + *s* − 1 uses. The *s* gates have at most 2*s* places. So 2*s* ≥ *n* + *s* − 1, and *s* ≥ *n* − 1.
3. *f* is clearly described, but nothing shows that its language is in NP. The obvious way to calculate *f* goes through all tables and all circuits. This needs an enormous time. And we do not know a short certificate.
4. For each *n* ≥ 8, take the first function (in the order of the tables) that has no circuit with at most $`2^n/(3n)`$ gates. A machine finds it like this: go through all tables with $`2^n`$ bits. For each one, go through all circuits of this size, and test them on all inputs. A table and a circuit need at most a constant times $`2^n \times n`$ cells, and this is at most a constant times $`4^n`$. It is not in P/poly, because $`2^n/(3n)`$ is larger than each polynomial for large *n*.
5. The circuit for length *n* contains all the *p*(*n*) words. For each word, it compares the input with the word (at most 2*n* gates), and it joins the results with "or". Or: take the list of the words as advice.
6. SAT is in P/poly: translate, and then use the circuits for *K*. (The lengths of the translations can be different. Use the advice for all lengths up to the limit.) So NP ⊆ P/poly, and PH = $`\Sigma_2^P`$. (In fact, much more is true: then P = NP. This is a theorem by Stephen Mahaney from 1982 [14].)
7. Yes. For the complement, add one gate "not". For the union, take both circuits and one gate "or", and for the intersection "and".
8. If a signal is used several times, copy the part of the circuit that leads to it. Then each gate has its own two parts. A tree of this kind with depth *d* has at most $`1 + 2 + 4 + \dots + 2^{d-1} = 2^d - 1`$ gates.
9. From position 0 (right) to 3: *x* = 1, 1, 1, 0 and *y* = 1, 0, 0, 0. *G* = 1, 0, 0, 0 and *P* = 0, 1, 1, 0. After round 1 (blocks of 2): *G* = 1, 1, 0, 0 and *P* = 0, 0, 1, 0. (Position 1: *G* = 0 or (1 and 1) = 1.) After round 2: *G* = 1, 1, 1, 0. The sum bits are $`P_0`$ = 0, $`P_1`$ ≠ $`G_0`$: 1 and 1 give 0, $`P_2`$ and $`G_1`$: 0, $`P_3`$ and $`G_2`$: 0 and 1 give 1. The last carry is 0. So the sum is 1000. (*P* after round 2 is 0, 0, 0, 0: no block passes a carry from the outside.)
10. The *n* numbers are "*x* and the bit $`y_i`$", moved by *i* places: depth 1. Add them in pairs, as in a tournament. There are about log *n* rounds, and each has depth at most a constant times log *n* by Theorem 30.8. (With another trick, the total depth can be made a constant times log *n*.)
11. It is in P, as a special case. Translate CIRCUIT-VALUE into it: for each signal *s*, calculate a pair (*s*, not *s*). For the inputs, both constants are known. For each gate, both the function and its opposite can be written with "and" and "or" of the values and the opposites of its inputs, with at most a constant number of gates. For example, "*a* different from *b*" is ("*a* and not *b*") or ("not *a* and *b*"). This translation needs little memory. Two such translations one after the other are again such a translation: as in the proof of Theorem 25.9(a), one does not store the first result, but calculates each letter again when it is needed. So with Theorem 30.10, the problem is P-complete.
12. To test whether a list of coins is good for all words of length *n*, the obvious way is to try $`2^n`$ words. And there are $`2^m`$ lists. We only know that a good list exists. (Finding a program that makes such lists fast is the topic of Chapter 40.)

If you missed question 1, 2, or 8, reread Section 30.1; for 3 and 4, 30.2; for 5, 6, 7, and 12, 30.3 and 30.4; and for 9, 10, and 11, 30.5.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| circuit | 電路 | gate | 邏輯閘 |
| size, depth | 大小、深度 | counting argument | 計數論證 |
| advice | 建議字串 | non-uniform | 非一致 |
| parallel computation | 平行計算 | P-complete | P 完備 |
| carry | 進位 | logic synthesis | 邏輯合成 |

## References

1. Claude E. Shannon, "The Synthesis of Two-Terminal Switching Circuits", *Bell System Technical Journal* 28(1), 1949, pp. 59–98. [doi:10.1002/j.1538-7305.1949.tb03624.x](https://doi.org/10.1002/j.1538-7305.1949.tb03624.x).
2. Leonard Adleman, "Two Theorems on Random Polynomial Time", *FOCS* 1978, pp. 75–83. [doi:10.1109/SFCS.1978.37](https://doi.org/10.1109/SFCS.1978.37).
3. Richard M. Karp and Richard J. Lipton, "Some Connections between Nonuniform and Uniform Complexity Classes", *STOC* 1980, pp. 302–309. [doi:10.1145/800141.804678](https://doi.org/10.1145/800141.804678).
4. Nicholas Pippenger, "On Simultaneous Resource Bounds", *FOCS* 1979, pp. 307–311. [doi:10.1109/SFCS.1979.29](https://doi.org/10.1109/SFCS.1979.29).
5. Richard E. Ladner, "The Circuit Value Problem Is Log Space Complete for P", *ACM SIGACT News* 7(1), 1975, pp. 18–20. [doi:10.1145/990518.990519](https://doi.org/10.1145/990518.990519).
6. Jiatu Li and Tianqi Yang, "3.1*n* − o(*n*) Circuit Lower Bounds for Explicit Functions", *STOC* 2022, pp. 1180–1193. [doi:10.1145/3519935.3519976](https://doi.org/10.1145/3519935.3519976).
7. R. Ryan Williams, "Time-Space Tradeoffs for Counting NP Solutions Modulo Integers", *Computational Complexity* 17(2), 2008, pp. 179–219. [doi:10.1007/s00037-008-0248-y](https://doi.org/10.1007/s00037-008-0248-y).
8. Claude E. Shannon, "A Symbolic Analysis of Relay and Switching Circuits", *Transactions of the American Institute of Electrical Engineers* 57(12), 1938, pp. 713–723. [doi:10.1109/T-AIEE.1938.5057767](https://doi.org/10.1109/T-AIEE.1938.5057767).
9. Robert Brayton and Alan Mishchenko, "ABC: An Academic Industrial-Strength Verification Tool", *CAV* 2010, pp. 24–40. [doi:10.1007/978-3-642-14295-6_5](https://doi.org/10.1007/978-3-642-14295-6_5).
10. Peter M. Kogge and Harold S. Stone, "A Parallel Algorithm for the Efficient Solution of a General Class of Recurrence Equations", *IEEE Transactions on Computers* C-22(8), 1973, pp. 786–793. [doi:10.1109/TC.1973.5009159](https://doi.org/10.1109/TC.1973.5009159).
11. Richard P. Brent and H. T. Kung, "A Regular Layout for Parallel Adders", *IEEE Transactions on Computers* C-31(3), 1982, pp. 260–264. [doi:10.1109/TC.1982.1675982](https://doi.org/10.1109/TC.1982.1675982).
12. Eli Biham, "A Fast New DES Implementation in Software", *Fast Software Encryption* 1997, pp. 260–272. [doi:10.1007/BFb0052352](https://doi.org/10.1007/BFb0052352).
13. Michael Sipser, *Introduction to the Theory of Computation*, 3rd edition, Cengage, 2013, Sections 9.3 and 10.5.
14. Stephen R. Mahaney, "Sparse Complete Sets for NP: Solution of a Conjecture of Berman and Hartmanis", *Journal of Computer and System Sciences* 25(2), 1982, pp. 130–143. [doi:10.1016/0022-0000(82)90002-2](https://doi.org/10.1016/0022-0000%2882%2990002-2).
15. Om Swostik Mishra and Rahul Santhanam, *Electronic Colloquium on Computational Complexity*, Report TR26-260, October 2026, with a revision in November 2026. [eccc.weizmann.ac.il/report/2026/260](https://eccc.weizmann.ac.il/report/2026/260/). Not yet reviewed. We know it from the preprint [arXiv:2611.30887](https://arxiv.org/abs/2611.30887), which cites it.
16. Edward A. Hirsch and Ilya Volkovich, "The Ultimate Karp-Lipton Collapse", preprint, November 2026. [arXiv:2611.16096](https://arxiv.org/abs/2611.16096).
