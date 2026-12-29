# Chapter 19. Time and the class P

Until now, one question was important: can a machine solve the problem at all? The machine had as much time as it wanted. But a program that needs a million years is no help, even if it always stops.

From here on, we count steps. This sounds simple, but there is a difficulty. The number of steps depends on the machine. A program in C needs fewer steps than a Turing machine that walks along a tape. So what can we say about a *problem*, and not only about one machine?

This chapter gives the usual answer. The exact number of steps depends on the model. But the question "polynomial or not?" has the same answer for Turing machines with one tape, with several tapes, and for RAM programs. (The two counters of Chapter 12 are a different case. They are far too slow.) The problems with a polynomial method form the class **P**. At the end, we use the diagonal of Chapter 13 again. It shows that more time really helps: some problems are decidable, but no machine can solve them in polynomial time.

By the end of the chapter you should be able to:

- count the steps of a machine, and compare one tape, two tapes, and a RAM;
- prove that a machine with one tape is slow for some problem, with crossing sequences;
- explain why numbers have a cost, and why the input length of a number is its number of digits;
- show that a problem is in P, and say what this promises and what it does not;
- prove that more time makes more problems solvable.

You need Chapters 3, 4, 9, and 12 to 14. From Chapter 3, the most important things are logarithms, *O*(*f*), and *o*(*f*).

## 19.1 Counting steps

<div class="thm" id="thm-19-1" data-status="definition" data-uses="12.1 12.2 12.3">

**Definition 19.1 (time).** Let *M* be a Turing machine with one or more tapes that stops on every word. Let *t* be a function from the whole numbers *n* ≥ 1 to the numbers ≥ 1. *M* **runs in time** *t*(*n*) if for each *n* ≥ 1 and for each word with *n* letters, it stops after at most *t*(*n*) steps.

**TIME**(*t*(*n*)) is the set of all languages that are decided by a machine with any number of tapes that runs in time *c* × *t*(*n*), for some constant *c*.

</div>

Three things are important here.

- We count the *worst* word of each length. If a machine is quick for most words and slow for one, the slow one counts.
- *c* may be different for each machine, but it must be the same for all words.
- The empty word is not in the definition. It is only one word, so it changes nothing important.

Let us look at the language of all words $`a^nb^n`$, and at three machines for it.

**Machine 1: cross out pairs.** It has one tape. It deletes the first *a*, goes to the right end, deletes the last *b*, goes back, and repeats this. For $`a^nb^n`$, it needs exactly (2*n* + 1)(*n* + 1) steps. (See question 1 below.)

**Machine 2: cross out every second letter.** It has one tape, too. In each round, it goes over the word once. Among the letters *a* that are still there, it crosses out number 1, 3, 5, and so on. It does the same with the letters *b*. And it checks one thing: are the numbers of remaining *a* and of remaining *b*, before this crossing out, both even or both odd? If not, it says no. When no *a* is left, it says yes if no *b* is left either.

**Machine 3: use a second tape.** It copies the letters *a* to the second tape. Then it goes back on the second tape, one cell for each *b*.

The second machine is the interesting one. These three machines, and the idea with the even and odd numbers, are in Sipser's textbook [1]. Why is it right?

<figure>
<img src="../figures/fig19-1.svg" width="680" alt="The tape of machine 2 with 11 letters a and 11 letters b after each round. The numbers of remaining letters are 11, 5, 2, 1, and 0 on both sides.">
<figcaption><b>Figure 19.1</b> Machine 2 on 11 letters <i>a</i> and 11 letters <i>b</i>. A cross stands for X. The numbers of remaining letters are 11, 5, 2, 1, 0. Odd, odd, even, odd: read from below, this gives the binary number 1011, which is 11.</figcaption>
</figure>

<div class="thm" id="thm-19-2" data-status="proved" data-uses="19.1">

**Theorem 19.2 (pairs without counting).** A machine with one tape decides { $`a^nb^n`$ : *n* ≥ 0 } in time *O*(*n* log *n*), where *n* now stands for the length of the word (and *n* ≥ 2). A machine with two tapes decides it in time *O*(*n*).

</div>
<div class="proof">

*Idea.* The answers "even or odd" of all rounds are the binary digits of the number of letters. Two numbers with the same digits are equal.

1. First, Machine 2 checks in one walk that no *a* comes after a *b*. This needs at most 2(*n* + 2) steps, together with the way back.
2. Suppose that *p* letters *a* and *q* letters *b* are left before a round. Among *p* letters, the numbers 2, 4, 6, ... stay. These are ⌊*p*/2⌋ letters, the whole part of *p*/2. In the same way, ⌊*q*/2⌋ letters *b* stay.
3. In binary, going from *p* to ⌊*p*/2⌋ means: delete the last digit. "Even or odd" is this last digit. So the rounds compare the last digits of *p* and *q*, then the digits before them, and so on.
4. If the machine says no because of such a comparison, *p* and *q* have a different digit, so they are different. If the rounds end because no *a* is left, all digits of *p* have been compared. Then *p* = *q* if and only if no *b* is left either. This is what the machine checks. (If only letters *b* or none are left, it does not begin another round. If letters *a* are left but no *b*, it says no.)
5. The number *p* ≤ *n* has at most $`\log_2 n + 1`$ binary digits. Each round has one walk to the right and one to the left, and each walk has at most *n* + 2 steps. At the end there is one more walk. Together, these are *O*(*n* log *n*) steps.
6. Machine 3 walks over the word once, and it walks back on the second tape at the same time as it reads the letters *b*. So it needs at most *n* + 2 steps. If an *a* comes after a *b*, or if the numbers are different, it notices it on the way.

</div>

The table shows real steps, counted by the program of this chapter.

| *n* | Machine 1 | Machine 2 | Machine 3 |
|--:|--:|--:|--:|
| 4 | 45 | 81 | 10 |
| 16 | 561 | 429 | 34 |
| 64 | 8,385 | 2,193 | 130 |
| 256 | 131,841 | 10,773 | 514 |

**Table 19.1** Steps for the word $`a^nb^n`$, which has 2*n* letters. For short words, the simple machine is faster than Machine 2. *O*(...) says nothing about short words.

**Can one tape do it in time *O*(*n*)?** No. If a machine with one tape runs in a time that grows more slowly than *n* log *n*, then its language is regular. Juris Hartmanis proved this in 1968 [2]. We do not prove it here. But the next section proves a similar result with the same tool.

**Constants.** Why do we not care about the constant *c*? One reason is that one can buy it. Put four neighboring cells into one, with a new symbol for each group of four. A machine with these large symbols can do several steps at once. In a real computer, this is what happens when a 64-bit processor replaces an 8-bit one. It is useful, but it does not change how the time grows.

### Check yourself

1. Machine 1 needs (2*n* + 1)(*n* + 1) steps for $`a^nb^n`$. Why is this about 2*n*²? What happens to the time when *n* becomes ten times as large?
2. Machine 2 begins with 13 letters *a* and 9 letters *b*. In which round does it notice that the numbers are different?
3. Is a language in TIME(*n*²) also in TIME(*n*³)? Can it be in TIME(*n*), too?

<details><summary>Answers</summary>

1. Written out, it is 2*n*² + 3*n* + 1, and for large *n*, the part 2*n*² is much larger than the rest. With 10*n* in the place of *n*, the time becomes about 100 times as long.
2. 13 is 1101 and 9 is 1001 in binary. The last digits are 1 and 1, then 0 and 0, then 1 and 0. So it is the third round. (The remaining letters are 13 and 9, then 6 and 4, then 3 and 2.)
3. Yes, because *n*² ≤ *n*³. And yes, it can. TIME(*n*²) contains all languages for which time *c* × *n*² is *enough*. Perhaps a faster machine exists.

</details>

## 19.2 What a second tape saves

For $`a^nb^n`$, the second tape saved a factor of about log *n*. How much can it save? Chapter 12 gave a limit in one direction.

<div class="thm" id="thm-19-3" data-status="proved" data-uses="12.4 19.1">

**Theorem 19.3 (at most the square).** Let *T*(*n*) ≥ *n*. If a machine with *k* tapes runs in time *T*(*n*), then there is a machine with one tape that decides the same language in time *c* × *T*(*n*)², for some constant *c*.

</div>
<div class="proof">

1. Theorem 12.4 gives a machine with one tape and a constant *d* such that it needs at most *d* × (*n* + *T*(*n*) + 1)² steps.
2. We have *n* ≤ *T*(*n*) and 1 ≤ *T*(*n*). So this is at most *d* × (3*T*(*n*))² = 9*d* × *T*(*n*)².

</div>

Is the square necessary, or was our proof in Chapter 12 only clumsy? For some languages, it is necessary. A **palindrome** is a word that is the same forward and backward, like *abba*.

With two tapes, palindromes are easy: copy the word to the second tape, bring one head back, and compare the two tapes in opposite directions. This takes about 3*n* steps. With one tape, the machine has to carry information from one end of the word to the other, again and again, and it can carry only a little each time, because it has only finitely many states. This is the reason. Now we make a proof out of it.

Look at the line between two neighboring cells. Each time the head crosses this line, we write down the state in which the machine is directly after this step. The list of these states is called the **crossing sequence** at this line. It contains everything that one side ever learns about the other side.

<figure>
<img src="../figures/fig19-2.svg" width="680" alt="Three runs of a machine that compares the outer letters. At the line in the middle, the runs on abbbba and aabbaa have the same crossing sequence: seen-a, back. The joined word abbbaa is accepted, too.">
<figcaption><b>Figure 19.2</b> A machine that compares only the two outer letters, so it is wrong about palindromes. Above: its runs on two palindromes. Time goes down. At the colored line, both runs have the same crossing sequence. Below: the left half of the first word and the right half of the second one, joined at this line. The two halves of the runs fit together, and the machine says yes, but the word is not a palindrome.</figcaption>
</figure>

<div class="thm" id="thm-19-4" data-status="proved" data-uses="19.1 12.1">

**Theorem 19.4 (palindromes are slow with one tape).** Let *M* be a machine with one tape that decides the palindromes over {*a*, *b*}. Then there is a constant *d* > 0 such that for every *m* ≥ 2, *M* needs at least *d* × *m*² steps for some word of length 3*m*.

</div>
<div class="proof">

*Idea.* Two different palindromes of a certain form must have different crossing sequences, or one could cut and join them. There are many palindromes, and only few short sequences. So most sequences are long. And long sequences at many lines mean many steps.

1. *The words.* For a word *x* with *m* letters, let $`x^R`$ be *x* written backward, and let *w*(*x*) = *x* $`b^m`$ $`x^R`$. This is a palindrome with 3*m* letters. There are $`2^m`$ such words. The middle part contains *m* + 1 lines, if we count its left and its right border.
2. *Cut and join.* Let *x* ≠ *y*. Suppose that *w*(*x*) and *w*(*y*) have the same crossing sequence at one of these lines. Look at the word *x* $`b^m`$ $`y^R`$. Left of the line, it looks like *w*(*x*), and right of it, it looks like *w*(*y*).
3. Run *M* on this word. As long as the head is on the left, everything is as in the run on *w*(*x*). When it crosses the line for the first time, it is in the first state of the crossing sequence. The right side has not been touched yet. So now everything is as in the run on *w*(*y*), at the moment when the head arrives there for the first time. When the head comes back, it is in the second state of the sequence, and this is also the second state for *w*(*x*). So the run on *w*(*x*) goes on. This continues in the same way until the end of the sequence.
4. After the last crossing, the head stays on one side. (It is the same side for both words, because the sequences have the same length.) There, the run ends as for *w*(*x*) or as for *w*(*y*). Both are palindromes, so it ends in *yes*. But *x* $`b^m`$ $`y^R`$ is not a palindrome, because its last *m* letters backward are *y* and not *x*. This is a contradiction. So for each of these lines, the $`2^m`$ words have $`2^m`$ different crossing sequences.
5. *Few short sequences.* Let *M* have *s* states. The number of sequences with at most *r* states is $`1 + s + s^2 + \dots + s^r \le (s + 1)^r`$. (Multiply out the right side: each $`s^j`$ appears at least once.)
6. Let $`K = \log_2(s + 1)`$ and *r* = ⌊(*m* − 1)/*K*⌋. Then $`(s + 1)^r = 2^{Kr} \le 2^{m-1}`$. So at each line, at most half of the $`2^m`$ words have a sequence with at most *r* states. For the other words, at least $`2^{m-1}`$, it is longer than *r*, so it has more than (*m* − 1)/*K* states.
7. *Add up.* Take the sum of the lengths over all *m* + 1 lines and all $`2^m`$ words. It is at least (*m* + 1) × $`2^{m-1}`$ × (*m* − 1)/*K*. So for at least one of the $`2^m`$ words, the lengths at all lines together are at least (*m* + 1)(*m* − 1)/(2*K*).
8. In one step, the head crosses at most one line. So *M* needs at least (*m*² − 1)/(2*K*) steps for this word. For *m* ≥ 2, we have *m*² − 1 ≥ *m*²/2. So *d* = 1/(4*K*) is good.

</div>

With *n* = 3*m*, this is a constant times *n*². So a second tape can save a lot, but by Theorem 19.3, never more than the square.

You have met this theorem as a question in Chapter 12. Fred Hennie used this method in 1965 [3]. It is one of the rare cases in which we can prove that a simple problem *needs* much time on some general kind of machine. For machines with two tapes, such proofs are much harder. You will see in later chapters how little is known there.

### Check yourself

1. Where does the proof use that the word is on *one* tape?
2. Why do the words have the letters $`b^m`$ in the middle?
3. A machine with one tape has 7 states. It never needs more than 3 crossings at the line in the middle. Can it be right about all palindromes with 30 letters of the form *x* $`b^{10}`$ $`x^R`$?

<details><summary>Answers</summary>

1. In step 3. With two tapes, the machine could be on the left side of the first tape and at the same time on any place of the second tape. So one state does not contain everything that is carried over the line.
2. They give many lines at which the two sides must differ, and so many places where the head has to pass. Without them, there would be only one line in the middle for which all pairs *x*, *y* can be cut.
3. No. There are at most 1 + 7 + 49 + 343 = 400 sequences with at most 3 states, but $`2^{10}`$ = 1,024 words. So two words have the same sequence, and one can cut and join them.

</details>

## 19.3 What a number costs

Real programs do not run on tapes. They run on a machine like the RAM of Definition 12.7. How many steps does a RAM program need? The first idea is to count 1 for each instruction. But the numbers in a RAM can be as long as you like. Is it honest to count only 1 for adding two numbers with a million digits each?

Suppose we give the RAM one more instruction, *X* = *Y* × *Z*. Then this program squares a number 20 times:

*X* = 2; *X* = *X* × *X*; *X* = *X* × *X*; ... ; stop with yes.

These are only 22 instructions. But the result is $`2^{2^{20}}`$, a number with 1,048,577 binary digits. With 100 squares, the result would have more than $`10^{30}`$ digits, far more than fit into any computer. A model in which this costs 102 steps does not describe a computer.

<div class="thm" id="thm-19-5" data-status="definition" data-uses="12.7">

**Definition 19.5 (cost).** The **length** of a whole number is the number of its binary digits. (The number 0 has length 1.) In a run of a RAM program, each instruction **costs** 1, plus the lengths of all numbers that it uses:

- *X* = *c*: the length of *c*. *X* = *Y*: the length of the number in *Y*.
- *X* = *Y* + *Z* and *X* = *Y* − *Z*: the lengths of the numbers in *Y* and *Z*.
- *X* = *M*[*Y*]: the lengths of the address in *Y* and of the number in this cell. *M*[*X*] = *Y*: the lengths of the address in *X* and of the number in *Y*.
- *if X = 0 go to l*: the length of the number in *X*. A stop costs only 1.

The **cost** of a run is the sum over all instructions that are carried out. A program that stops on every word **has cost** *T*(*n*) if for each *n* ≥ 1 and each word with *n* letters, the run costs at most *T*(*n*).

</div>

This is called *logarithmic cost*, because the length of a number *v* ≥ 1 is ⌊log₂ *v*⌋ + 1. Stephen Cook and Robert Reckhow studied machines of this kind in 1972 [4].

<figure>
<img src="../figures/fig19-3.svg" width="680" alt="The length of X after 0 to 10 instructions. With X = X + X, it grows from 2 to 12 digits. With X = X times X, it is 2, 3, 5, 9, 17, and so on up to 1025 digits.">
<figcaption><b>Figure 19.3</b> The length of the number in <i>X</i> after each instruction. With <i>X</i> = <i>X</i> + <i>X</i>, one digit is added each time. With <i>X</i> = <i>X</i> × <i>X</i>, the length almost doubles. From one line to the next, the scale on the left becomes four times as large.</figcaption>
</figure>

Now we can compare the RAM and the Turing machine exactly. In Chapter 12, we promised this.

<div class="thm" id="thm-19-6" data-status="proved" data-uses="12.8 19.1 19.5">

**Theorem 19.6 (tapes and memory).** (a) Let a RAM program have cost *T*(*n*), with *T*(*n*) ≥ *n* × log₂(*n* + 1). Then there is a Turing machine with several tapes that gives the same answers in time *c* × *T*(*n*)², for some constant *c*.

(b) Let a machine with one tape run in time *T*(*n*) ≥ *n*. Then there is a RAM program that gives the same answers and has cost *c* × *T*(*n*) × log₂(*T*(*n*) + 1), for some constant *c*.

</div>
<div class="proof">

*Idea.* Use the machines from the proof of Theorem 12.8, and look at how long everything becomes.

1. *(a) How long is the memory tape?* At the beginning, the machine writes *n* pairs "address:value". Each address has at most ⌊log₂ *n*⌋ + 1 ≤ 2 log₂(*n* + 1) digits, and the values of letters are at most a constant. So these pairs need at most a constant times *n* × log₂(*n* + 1) cells, and this is at most a constant times *T*(*n*).
2. After this, each *M*[*X*] = *Y* writes one more pair. Its length is at most twice the cost of the instruction. (The two signs : and # are paid by the 1.) So all these pairs together have at most 2*T*(*n*) signs. The memory tape never has more than a constant times *T*(*n*) signs.
3. *How long are the registers?* A number in a register was written by some instruction. It is at most one digit longer than the longest number that this instruction used. Or it is the length *n* of the input in the register *N*. So it has at most a constant times *T*(*n*) digits.
4. *One instruction.* The longest work is *X* = *M*[*Y*]. The head goes back over the memory tape. At each pair, the machine compares the address with the number in *Y*. It stops the comparison when one of them ends, so this costs at most a constant times the length of the pair. Together, one walk over the memory tape costs at most a constant times *T*(*n*) steps. All other instructions are walks over a few registers and to the end of the memory tape. So each instruction needs at most a constant times *T*(*n*) steps.
5. Each instruction costs at least 1, so there are at most *T*(*n*) instructions. The preparation is one walk over the input with a counter; it writes *O*(*T*(*n*)) signs, and for each letter it walks a few times over a number that it writes. So all together, the time is at most a constant times *T*(*n*)².
6. *(b)* In the RAM program of Theorem 12.8, one step of the machine becomes a constant number of instructions. After *j* steps, the head is at most *j* cells away from cell 0. So the addresses are at most 2*T*(*n*) + 1, and all other numbers are at most this or a constant. The length of each number is at most a constant times log₂(*T*(*n*) + 1). (Here, *T*(*n*) ≥ 1, so this logarithm is at least 1.) So each instruction costs at most a constant times log₂(*T*(*n*) + 1).
7. The preparation has a loop with *n* rounds and a constant number of instructions in each round, with numbers up to 2*n*. Because *n* ≤ *T*(*n*), its cost has the same limit. So all together, the cost is at most a constant times *T*(*n*) × log₂(*T*(*n*) + 1).

</div>

The condition in (a) is not strange. A program that reads all its *n* letters uses the addresses 1 to *n*, and only for them, it pays about *n* log₂ *n*.

**What do people count in practice?** Most often, books about algorithms count 1 for each instruction, and they assume that the numbers fit into a machine word, which is 64 bits today. This is a good approximation as long as it is true. If numbers become long, as in cryptography, one must count their digits again.

### Check yourself

1. In a RAM without multiplication, how long can a number be after *t* instructions, if all numbers at the beginning have at most *k* digits?
2. Give the cost of *X* = *M*[*Y*] if *Y* contains 5 and *M*[5] contains 8.
3. Suppose we count only 1 for each instruction, but there is no multiplication. A program needs *T*(*n*) ≥ *n* instructions. Is its cost still at most a polynomial in *T*(*n*)?

<details><summary>Answers</summary>

1. At most *k* + *t* digits, if the constants of the program are counted in *k*, too. Each instruction makes the longest number longer by at most one digit.
2. 1 + 3 + 4 = 8, because 5 is 101 and 8 is 1000 in binary.
3. Yes. By question 1, every number has at most *k* + *T*(*n*) digits, where *k* is at most a constant plus the length of *n*. An instruction uses at most two numbers. So the cost is at most *T*(*n*) × (1 + 2(*k* + *T*(*n*))). So without multiplication, both ways of counting give the same answer to "polynomial or not".

</details>

## 19.4 The class P

One tape or two tapes: the square. A RAM or tapes: again about the square. These differences are large. But they have something in common. If the time is a polynomial in one model, such as *n*³, then it is a polynomial in the others, too, such as *n*⁶ or *n*¹².

<div class="thm" id="thm-19-7" data-status="definition" data-uses="19.1">

**Definition 19.7 (P).** **P** is the set of all languages that are in TIME($`n^k`$) for some whole number *k* ≥ 1. We say that such a language can be decided **in polynomial time**.

</div>

<div class="thm" id="thm-19-8" data-status="proved" data-uses="19.3 19.5 19.6 19.7">

**Theorem 19.8 (P does not depend on the model).** For a language *L*, these statements are equivalent:

(a) *L* is in P.

(b) A machine with *one* tape decides *L* in time *c* × $`n^k`$, for some constants *c* and *k*.

(c) A RAM program decides *L* with cost *c* × $`n^k`$, for some constants *c* and *k*.

</div>
<div class="proof">

1. *From (a) to (b).* If several tapes need time *c* × $`n^k`$ with *c* ≥ 1 and *k* ≥ 1, then by Theorem 19.3, one tape needs a constant times $`n^{2k}`$.
2. *From (b) to (c).* We may assume *c* ≥ 1 and *k* ≥ 1. By Theorem 19.6(b), the cost is at most a constant times $`n^k`$ × log₂(*c* $`n^k`$ + 1). For *v* ≥ 1, we have log₂(*v* + 1) ≤ *v*, so this is at most a constant times $`n^{2k}`$.
3. *From (c) to (a).* If the cost is at most *c* × $`n^k`$, it is also at most *c* × $`n^{k+1}`$, and we may assume *c* ≥ 1 and *k* ≥ 1. This limit is at least *n* × log₂(*n* + 1), because log₂(*n* + 1) ≤ *n*. So by Theorem 19.6(a), several tapes need at most a constant times $`n^{2k+2}`$ steps.

</div>

So we can write programs as in C and count roughly. If the number of simple steps is a polynomial, and the numbers do not get too long, the problem is in P.

<figure>
<img src="../figures/fig19-4.svg" width="680" alt="Three boxes: one tape, several tapes, RAM with cost. From several tapes to one tape: T squared. From one tape to several tapes: T. From one tape to RAM: T log T. From RAM to several tapes: T squared.">
<figcaption><b>Figure 19.4</b> What it costs to change the model. Each arrow says how the time grows at most. Polynomials stay polynomials along every arrow.</figcaption>
</figure>

**The length of the input.** The *n* in $`n^k`$ is the length of the input as a word. For a number, this is the number of its digits, and *not* its value. This is a famous trap. Look at this program, which decides whether *N* ≥ 2 is a prime number:

```c
for (d = 2; d < N; d++)
    if (N % d == 0) return 0;
return 1;
```

It looks as if it needed *N* steps, "so it is linear". But the input *N* has only about log₂ *N* digits. With *n* digits, *N* can be almost $`2^n`$. So the loop has up to about $`2^n`$ rounds, and the program is not polynomial.

<div class="thm" id="thm-19-9" data-status="proved" data-uses="4.1 9.9 9.11 19.8">

**Theorem 19.9 (members of P).** These languages are in P:

(a) every regular language;

(b) every context-free language;

(c) the set of all triples (*G*, *s*, *t*) such that *G* is a directed graph with a path from the vertex *s* to the vertex *t* (written as a list of vertices and edges);

(d) the set of all pairs of numbers *x*, *y* ≥ 1, in binary, whose only common divisor is 1.

</div>
<div class="proof">

1. *(a)* A DFA is a Turing machine that only goes to the right. It needs *n* + 1 steps, one more for the blank after the word.
2. *(b)* Take a grammar in normal form for the language without the empty word (Theorem 9.9). By Theorem 9.11, a table with fewer than (*n* + 1)² cells contains the answer. For each cell, a program looks at fewer than *n* places to cut the piece, and at each rule of the grammar, and the number of rules is a constant. These are *O*(*n*³) instructions with numbers up to a constant times *n*². So the cost is a polynomial. (For the empty word, the answer is written into the program.)
3. *(c)* Mark *s*. Then go through all edges again and again: if the beginning of an edge is marked, mark its end. Stop when a whole round marks nothing new. A vertex is marked exactly if there is a path to it. (By induction on the rounds, each marked vertex has a path from *s*. And if a path led to a vertex without a mark, look at the first edge from a marked vertex to an unmarked one. The last round would have marked its end.) Each round except the last one marks at least one vertex, so there are at most as many rounds as vertices. Each round goes once over the list, and for each edge, it looks up two vertices. This is a polynomial.
4. *(d)* Use Euclid's method: as long as *y* > 0, replace the pair (*x*, *y*) by (*y*, *x* mod *y*). At the end, *x* is the greatest common divisor. For *x* mod *y* = *x* − *qy*, so a number divides both *x* and *y* if and only if it divides both *y* and *x* mod *y*.
5. How many rounds? If *y* ≤ *x*, then *x* mod *y* < *x*/2: if *y* ≤ *x*/2, this is true because the remainder is smaller than *y*, and if *y* > *x*/2, the remainder is *x* − *y* < *x*/2. After the first round, the first number is always larger than the second one. After two rounds, the first number *x* has been replaced by *x* mod *y*, so it is less than half as large. So the number of rounds is at most about twice the number of digits.
6. In each round, one division with remainder is enough. On paper, one can divide numbers with *n* digits in *O*(*n*²) simple steps. So all together, the time is a polynomial.

</div>

These examples are in most textbooks about this subject, for example in [1] and [5]. Compare (d) with the program for primes above. To find out whether two numbers have a common divisor larger than 1 is easy, even if they have thousands of digits. And what about the question "is *N* prime?"

<div class="thm" id="thm-19-10" data-status="cited" data-uses="19.7">

**Theorem 19.10 (primes).** The set of all prime numbers, written in binary, is in P. (Manindra Agrawal, Neeraj Kayal, and Nitin Saxena, published in 2004 [6].)

</div>

This does not mean that one can *find the factors* of a number in polynomial time. The method can show that a number is not prime without telling a factor. We know of no published polynomial method for finding factors on the machines of this chapter.

**Why polynomials?** There are three good reasons.

- P does not depend on the details of the machine, as we have just seen.
- Polynomials are closed under everyday programming. A polynomial number of calls of a polynomial function is polynomial, if the numbers and texts stay short. So P has no strange borders.
- A polynomial method usually has an idea behind it. An exponential one often only tries all possibilities.

**What P does not promise.** A method with *n*¹⁰⁰ steps is polynomial, and it is useless. And "worst case" is a strict judge: a method can be exponential for a few strange inputs, and very good for all inputs that you will ever meet. Table 19.2 shows why people still like the border.

| *n* | *n* log₂ *n* | *n*² | *n*³ | $`2^n`$ |
|--:|--:|--:|--:|--:|
| 20 | 0.00000009 s | 0.0000004 s | 0.000008 s | 0.001 s |
| 50 | 0.0000003 s | 0.0000025 s | 0.000125 s | 13 days |
| 100 | 0.0000007 s | 0.00001 s | 0.001 s | 40,000,000,000,000 years |
| 1,000 | 0.00001 s | 0.001 s | 1 s | |
| 1,000,000 | 0.02 s | 17 minutes | 32 years | |

**Table 19.2** Time for so many steps on a machine that does 1,000,000,000 steps in a second. In the empty fields, the time has hundreds of digits. The idea of such a table is old; you can find similar ones in many books.

### Check yourself

1. A program gets a number *N* in binary and counts from 1 to the square root of *N*. Is this polynomial in the length of the input?
2. Is a language with only finitely many words in P?
3. Let *K* and *L* be in P. Show that *K* ∪ *L* and the complement of *L* are in P.

<details><summary>Answers</summary>

1. No. With *n* digits, *N* is about $`2^n`$, and its square root is about $`2^{n/2}`$. This is still exponential.
2. Yes. It is regular, so Theorem 19.9(a) is enough.
3. For the union: run the first machine, and then the second one on a copy of the input. Say yes if one of them says yes. The sum of two polynomials is at most a polynomial. For the complement: exchange *yes* and *no*. This works because the machine always stops.

</details>

## 19.5 More time, more languages

Is there a decidable language that is not in P? Perhaps every decidable problem has a polynomial method, and we are only not clever enough. The answer is: such languages exist. And we already have the tool: the diagonal. This time, the universal machine gets a clock.

<div class="thm" id="thm-19-11" data-status="definition" data-uses="19.1">

**Definition 19.11 (clock).** A function *f* with *f*(*n*) ≥ *n* is a **clock** if there are a machine with several tapes and a constant *c* such that for every *n* ≥ 1 and for every word with *n* letters, the machine writes exactly *f*(*n*) signs 1 on an empty tape and stops after at most *c* × *f*(*n*) steps.

</div>

Other books call such a function *time-constructible*. Most functions *f*(*n*) ≥ *n* that you meet in practice are clocks, if one rounds them to whole numbers. The machine first copies the input to another tape, so that it does not lose it. For *f*(*n*) = *n*, write one sign for each letter. If *f* is a clock, so is *n* × *f*(*n*): first write *f*(*n*) signs, and then, for each letter of the input, copy them once to the result tape. So *n*², *n*³, and so on are clocks. For $`2^n`$, begin with one sign, and for each letter, double the number of signs. This needs a constant times 1 + 2 + 4 + ... + $`2^n`$ < $`2^{n+1}`$ steps. For $`8^n`$, double three times for each letter.

<div class="thm" id="thm-19-12" data-status="proved" data-uses="12.3 13.1 13.2 13.3 19.3 19.11">

**Theorem 19.12 (time hierarchy).** Let *f* be a clock, and let *g*(*n*) ≥ *n* be a function such that *g*(*n*)² = *o*(*f*(*n*)). Then there is a language in TIME(*f*(*n*)) that is not in TIME(*g*(*n*)).

</div>
<div class="proof">

*Idea.* The machine *D* runs the machine $`M_c`$ on its own code and says the opposite, as in Theorem 13.3. The clock makes sure that *D* is not too slow. A slow start, or a large constant, could spoil this for short words. So each code gets infinitely many longer versions. (This trick is common in textbooks, for example in [1].)

1. *Longer versions.* We use words *x* over the eight signs of codes. Let *c* be the word that is left when all signs S at the right end of *x* are deleted. A code that contains at least one rule ends with a semicolon. So from *x* = *c*SSS...S, one gets back exactly this code *c*, for any number of signs S.
2. *The machine D.* For the empty word, it says no at once. On an input *x* with *n* ≥ 1 letters, it copies *x* to another tape, and it writes *f*(*n*) signs 1 on a tape. This is the clock. It finds *c*, and writes the pair *c*#*x* for the universal machine *U* of Theorem 13.2. In this pair, the letters of *x* are written as the numbers 1 to 8, with commas, as in Chapter 13. So it has at most a constant times *n* signs. Then it does the steps of *U*, and for each step, it deletes one sign of the clock.
3. If *U* says yes before the clock is empty, *D* says no. If *U* says no before the clock is empty, *D* says yes. If the clock is empty first, *D* says no.
4. *D* is fast enough. The clock costs a constant times *f*(*n*) steps, the preparation costs a constant times *n* ≤ *f*(*n*) steps, and then there is one step for each sign of the clock. So the language of *D* is in TIME(*f*(*n*)).
5. *No machine with time g(n) decides this language.* Suppose there is one, with several tapes, and it runs in time *a* × *g*(*n*). We may assume *a* ≥ 1. By Theorem 19.3, there is one with one tape that runs in time *b* × *g*(*n*)², for a constant *b*. It has a code *c*, with the same numbers 1 to 8 for the eight signs. We may assume that it has at least one rule. (Otherwise, add a rule for a new state that is never reached.)
6. Now take *x* = *c*S...S with *n* letters. By Theorem 13.2, *U* stops on *c*#*x* after at most *C* × (*n* + *b* × *g*(*n*)² + 1) steps. This is at most *C*(*b* + 2) × *g*(*n*)². The constant *C* depends on *c*, but not on the number of signs S.
7. Because *g*(*n*)² = *o*(*f*(*n*)), there is a length *n* from which on *C*(*b* + 2) × *g*(*n*)² < *f*(*n*). Take such an *n* that is larger than the length of *c*. Then *U* stops before the clock is empty. So *D* says yes to *x* if and only if $`M_c`$ says no to *x*. So $`M_c`$ does not decide the language of *D*. This is a contradiction.

</div>

<figure>
<img src="../figures/fig19-5.svg" width="680" alt="Bars for the lengths 150 to 700: the universal machine needs 400 times n plus 1 steps. The line n squared is below the bars up to 400, and above them from 401 on.">
<figcaption><b>Figure 19.5</b> One code <i>c</i> with more and more signs S. Bars: the steps of the universal machine. Line: the clock. The code <i>c</i> of this example has 116 signs. The machine <i>M<sub>c</sub></i> needs <i>n</i> + 1 steps, and we suppose that the universal machine is 400 times as slow. The clock is <i>n</i>². For short words, the clock is empty too early, and the answer of <i>D</i> means nothing. From <i>n</i> = 401 on, <i>D</i> says the opposite of <i>M<sub>c</sub></i>.</figcaption>
</figure>

Let **EXP** be the set of all languages that are in TIME($`2^{p(n)}`$), where *p* is a polynomial.

<div class="thm" id="thm-19-13" data-status="proved" data-uses="3.13 19.7 19.12">

**Theorem 19.13 (P is not everything).** (a) For every *k* ≥ 1, there is a language in P that is not in TIME($`n^k`$). (b) P is a proper part of EXP: there is a language in EXP that is not in P.

</div>
<div class="proof">

1. *(a)* Use Theorem 19.12 with *g*(*n*) = $`n^k`$ and the clock *f*(*n*) = $`n^{2k+1}`$. We have $`n^{2k} = o(n^{2k+1})`$.
2. *(b)* For every *k*, $`n^k`$ is at most a constant times $`2^n`$, by Theorem 3.13. So P is a part of TIME($`2^n`$).
3. Use Theorem 19.12 with *g*(*n*) = $`2^n`$ and the clock *f*(*n*) = $`8^n`$. We have $`(2^n)^2 = 4^n = o(8^n)`$. So there is a language in TIME($`8^n`$) that is not in TIME($`2^n`$), and so it is not in P. And $`8^n = 2^{3n}`$, so it is in EXP.

</div>

In the same way, one gets a decidable language that is not even in EXP. Take $`g(n) = 2^{2^n}`$ and the clock $`f(n) = g(n)^4`$. Every function $`2^{p(n)}`$ with a polynomial *p* is at most a constant times *g*(*n*), so EXP is a part of TIME(*g*(*n*)). (Why is *f* a clock? We have $`f(n) = 2^{2^{n+2}}`$. Write $`2^{n+2}`$ signs on one tape. Begin with one sign on another tape, and double it once for each of them.)

The language of *D* looks artificial. Here is a more natural one: does a program stop *within a given time*?

<div class="thm" id="thm-19-14" data-status="proved" data-uses="13.1 13.2 19.3 19.8 19.13">

**Theorem 19.14 (the halting problem with a time limit).** Let BOUNDED be the set of all words *c*#*w*#*t* such that $`M_c`$ accepts *w* after at most *t* steps, where *t* is a number in binary. BOUNDED is in EXP, but it is not in P.

</div>
<div class="proof">

*Idea.* The number *t* is short, but the time is long. If this could be decided quickly, everything in TIME($`8^n`$) could be decided quickly.

1. *It is in EXP.* Let *m* be the length of *c*#*w*#*t*. Then *t* < $`2^m`$. Run $`M_c`$ on *w* as the universal machine does, and count the steps. In each step, a machine has to look through the code and to change one field of the tape. The numbers in the fields are not longer than *c*, or they stand for a letter of *w*. So one step needs at most a polynomial number of steps in *m*. All together, the time is at most $`2^m`$ times a polynomial in *m*, and this is at most $`2^{2m}`$ times a constant.
2. *It is not in P.* Suppose it is. Let *L* be any language in TIME($`8^n`$). By Theorem 19.3, a machine with one tape decides *L* in time *b* × $`64^n`$, for a whole number *b*. Let *c* be its code.
3. For a word *w* with *n* ≥ 1 letters, let *t* = *b* × $`64^n`$. In binary, this is the number *b* followed by 6*n* zeros. So one can write the word *c*#*w*#*t* in a time that is a constant times *n*, and it has at most a constant times *n* letters.
4. *w* is in *L* if and only if this word is in BOUNDED. So a polynomial method for BOUNDED gives a polynomial method for *L*. So all languages in TIME($`8^n`$) would be in P. This contradicts step 3 of the proof of Theorem 19.13.

</div>

So there is a natural question for which we know that no polynomial method exists. Simply running the program is, roughly, the best that one can do. Step 4 is a reduction as in Chapter 14, but this time the translation has to be *fast*. In the next chapter, this idea will be the main tool.

**Two remarks.** First, Theorem 19.12 needs more than *g*², because of the change from many tapes to one. With a better simulation by Hennie and Stearns, it is enough that *g*(*n*) log *g*(*n*) = *o*(*f*(*n*)) [7]. Second, the condition that *f* is a clock is really necessary. Allan Borodin showed in 1972 (and Boris Trakhtenbrot some years before him) that there are strange computable functions *g* for which a huge amount of extra time gives nothing new: TIME(*g*(*n*)) = TIME($`2^{g(n)}`$) [8]. Such functions are made only for this purpose.

<figure>
<img src="../figures/fig19-6.svg" width="680" alt="Nested areas: regular languages, P, EXP, decidable, recognizable, all languages, each with an example that lies in it and not in the smaller one.">
<figcaption><b>Figure 19.6</b> The languages that we know so far. Each area is really larger than the one inside. The examples are proved to be in the area in which they stand, and not in a smaller one.</figcaption>
</figure>

### Check yourself

1. Why does *D* need the longer versions of each code?
2. What would go wrong if *D* had no clock?
3. In BOUNDED, write the number *t* as *t* signs 1 instead of in binary. Is the new language in P?

<details><summary>Answers</summary>

1. The constant *C* × (*b* + 2) can be large. For a short word, *U* is perhaps not ready when the clock is empty, and then *D* does not say the opposite of $`M_c`$. With enough signs S, the word is long enough.
2. $`M_c`$ may run forever, and then *D* would, too. And if $`M_c`$ is slow, the language of *D* would not be in TIME(*f*(*n*)).
3. Yes. Now the input itself has at least *t* letters. So running $`M_c`$ for *t* steps takes only a polynomial time in the length of the input. The same question, written with longer inputs, becomes easy.

</details>

## From idea to use

**The idea.** In 1965, Juris Hartmanis and Richard Stearns published "On the Computational Complexity of Algorithms" [9]. It defined classes of problems by the time on Turing machines with several tapes, and it proved a first hierarchy theorem. Its title contains the name that the field still has: computational complexity. In the same year, Jack Edmonds wrote about a method for a problem on graphs, and he explained why he called it a "good" one: its work grows only algebraically with the size, that is, like a polynomial [10]. Alan Cobham suggested the same border at about the same time, in a talk of 1964 [11].

**An exponential method that people use.** Many companies have to make plans with thousands of conditions such as "at most 40 hours for each worker". If all conditions are linear, this is called *linear programming*. In 1947, George Dantzig invented the simplex method for it. In 1972, Victor Klee and George Minty showed inputs for which a common form of it needs exponentially many steps. In 1979, Leonid Khachiyan showed that another method is polynomial, so the problem is in P [12]. But his method was slow in practice. Programs today use the simplex method and newer polynomial methods next to each other. In 2004, Daniel Spielman and Shang-Hua Teng gave an explanation for one form of the simplex method: if one changes the numbers of any input a little, at random, then the expected time is polynomial [13]. (The history of the older results is told there, too.)

**A type checker with exponential time.** In languages such as OCaml and Haskell, the compiler finds the types of all functions by itself. For the core of such a language, Harry Mairson, and independently another group, proved in 1990 that this problem needs exponential time in the worst case: it is one of the hardest problems in the class TIME($`2^{p(n)}`$) [14]. Programmers use it every day, because people do not write the programs for which it is slow.

**A polynomial method that people do not use.** Two *n* × *n* tables of numbers can be multiplied with *O*($`n^{2.372}`$) multiplications and additions, by a result that was published in 2025 [15]. We know of no program that uses this method. The *O* hides a very large constant. Programs use the method from school, in blocks that fit the caches of the processor, or an older trick by Volker Strassen from 1969 with $`n^{2.81}`$.

**What is used, and what is not.** The word "polynomial" is used every day by people who design algorithms: it says when it is worth looking for a better method, and when not. The time hierarchy theorem itself is not used in any product. It says only that there are problems without fast methods. It does not help you to find out whether *your* problem is one of them. For this, we need the next chapters.

## Summary

- TIME(*t*(*n*)) contains the languages that several tapes can decide in time *O*(*t*(*n*)). Time is counted for the worst word of each length.
- A machine with one tape can need the square of the time of two tapes, but never more than that (up to a constant). For palindromes, it does need it. The proof counts crossing sequences.
- In a RAM, an instruction costs as much as the lengths of its numbers. Otherwise, multiplication would allow absurd calculations.
- P is the set of languages with a polynomial method. One tape, several tapes, and RAM programs give the same P.
- The length of a number is the number of its digits. A loop from 1 to *N* is exponential.
- With enough more time, one can decide more. So P is not the same as EXP, and the halting problem with a time limit in binary is not in P.

This chapter leaves out a full proof of the linear speedup theorem, which makes the remark about constants precise, and Blum's speedup theorem, which says that some artificial problems have no best machine at all. The first one is already in [9], and the second one is in [16].

## Lab 19: Counting steps

**Goal.** Build two fast machines, write a RAM that counts its cost, and cut and join palindromes until a machine is caught. **Time:** about 4 hours. You can stop after Part 3 and still have a complete exercise. **Files:** [lab-19.zip](https://leorium.com/toc/downloads/lab-19.zip). Unpack it, and open a terminal in its folder.

```bash
sh run.sh
```

**Part 1. Predictions (10 minutes).** Fill in `predict.h`.

**Part 2. One tape, but fast (60 minutes).** Write Machine 2 of Section 19.1 as a text with rules. The test counts the steps.

**Part 3. Two tapes (20 minutes).** Write Machine 3. The test accepts at most 2*n* + 10 steps for a word with *n* letters.

**Part 4. A RAM that counts (60 minutes).** Write an interpreter for RAM programs. It counts the instructions and the cost of Definition 19.5.

**Part 5. Cut and join (80 minutes).** The test gives you a machine with one tape that says yes to every palindrome, but is too fast. Write a program that finds a word for which it is wrong. For the simple machines of the test, trying many words would work, too. But use the method of the proof, because it works for *every* machine with fewer than 1,024 different sequences. As in Theorem 19.4, calculate the crossing sequences of the 1,024 words *w*(*x*) at the line in the middle, and find two equal ones.

**Questions to answer afterward.** (a) Your program for Part 5 looks at 1,024 words at most. Why must it find two equal sequences for each machine of the test? (b) What does your program do if the machine is right about all palindromes? (c) In Part 4, is the cost of a run always at least twice the number of instructions, except for the stop?

<details><summary>Solution and answers (open after trying)</summary>

```c
/* Each round goes over the tape once. It crosses out the letters number 1, 3, 5, ... of the a, and the same for the b. It remembers whether the number of a was even or odd, and compares this with the b. */
const char *const FAST =
    "start a a R start\n"
    "start b b R form\n"
    "start _ _ L back\n"
    "form b b R form\n"
    "form _ _ L back\n"
    "back a a L back\n"
    "back b b L back\n"
    "back X X L back\n"
    "back _ _ R none\n"
    "none X X R none\n"
    "none _ _ S yes\n"
    "none a X R odd\n"
    "odd X X R odd\n"
    "even X X R even\n"
    "odd a a R even\n"
    "even a X R odd\n"
    "odd b X R odd1\n"
    "even b X R even1\n"
    "odd1 X X R odd1\n"
    "odd0 X X R odd0\n"
    "even1 X X R even1\n"
    "even0 X X R even0\n"
    "odd1 b b R odd0\n"
    "odd0 b X R odd1\n"
    "even1 b b R even0\n"
    "even0 b X R even1\n"
    "odd1 _ _ L back\n"
    "even0 _ _ L back\n";

/* Copy the a to tape 1. Then go back on tape 1, one step for each b. */
const char *const TWO =
    "start __ __ SS yes\n"
    "start a_ aa RR more\n"
    "more a_ aa RR more\n"
    "more b_ b_ SL back\n"
    "back ba bb RL back\n"
    "back __ __ SS yes\n";
```

```c
static long digits(long v) {                        /* how many binary digits */
    long d = 1;
    while (v > 1) { v /= 2; d++; }
    return d;
}
void ram(const Line *p, int lines, const long *input, int n, Count *c) {
    static long mem[100000];
    long r[10] = { n };
    memset(mem, 0, sizeof mem);
    for (int i = 0; i < n; i++) mem[i + 1] = input[i];
    *c = (Count){ -1, 0, 0 };
    for (int k = 0; k < lines; ) {
        const Line *l = &p[k++];
        long *x = &r[l->x];
        c->steps++; c->cost++;
        switch (l->op) {
            case CONST: *x = l->y; c->cost += digits(l->y); break;
            case COPY:  c->cost += digits(r[l->y]); *x = r[l->y]; break;
            case PLUS:  c->cost += digits(r[l->y]) + digits(r[l->z]); *x = r[l->y] + r[l->z]; break;
            case MINUS: c->cost += digits(r[l->y]) + digits(r[l->z]); *x = r[l->y] > r[l->z] ? r[l->y] - r[l->z] : 0; break;
            case LOAD:  c->cost += digits(r[l->y]) + digits(mem[r[l->y]]); *x = mem[r[l->y]]; break;
            case STORE: c->cost += digits(*x) + digits(r[l->y]); mem[*x] = r[l->y]; break;
            case JZERO: c->cost += digits(*x); if (*x == 0) k = l->y; break;
            case STOPYES: c->answer = 1; return;
            case STOPNO:  c->answer = 0; return;
        }
    }
}
```

```c
enum { LONG = 200 };
/* The states in which the head crosses the line on the right of cell number place. Returns how many. */
static int crossings(const Machine *m, const char *w, int place, short *out) {
    char tape[400];
    int h = 100, q = START, n = 0;
    memset(tape, '_', sizeof tape); memcpy(tape + h, w, strlen(w));
    while (q != YES && q != NO) {
        const Rule r = m->rule[q][(int)tape[h]];
        const int before = h - 100;
        tape[h] = r.write; h += r.move; q = r.next;
        const int after = h - 100;
        if (((before == place && after == place + 1) || (before == place + 1 && after == place)) && n < LONG) out[n++] = (short)q;
    }
    return n;
}
static void word(int x, int left, int k, char *w) {  /* fill the left or the right part of x b^k x^R */
    for (int i = 0; i < k; i++) {
        const char c = x >> i & 1 ? 'b' : 'a';
        if (left) w[i] = c; else w[3 * k - 1 - i] = c;
    }
}
void cut(const Machine *m, int k, char *wrong) {
    static short seen[1 << 10][LONG];
    static int length[1 << 10];
    memset(wrong, 'b', (size_t)(3 * k)); wrong[3 * k] = '\0';
    for (int x = 0; x < 1 << k; x++) {
        word(x, 1, k, wrong); word(x, 0, k, wrong);
        length[x] = crossings(m, wrong, k + k / 2, seen[x]);
        for (int y = 0; y < x; y++)
            if (length[y] == length[x] && memcmp(seen[y], seen[x], (size_t)length[x] * sizeof(short)) == 0) { word(y, 0, k, wrong); return; }
    }
}
```

The predictions are 4, 2, 33, and 1.

(a) The machines go over the middle line only a few times, and each time they carry only the letter that they compare. The machine that compares *r* outer pairs has only $`2^r`$ different sequences for these words, and $`2^5`$ = 32 is less than 1,024. (b) By step 4 of the proof, all sequences are different. So it finds nothing. This is no proof that the machine is right: words of another form or another length could still be wrong. (c) Yes. Each number has at least one digit, so each instruction except a stop costs at least 2.

</details>

## Quiz 19

Allow 90 minutes, on paper. Question 10 is a well-known exercise; versions of it are in [1] and other textbooks.

1. A machine needs exactly 5*n* + 1000 steps for each word with *n* letters. Is its language in TIME(*n*)? In TIME(*n*²)?
2. True or false? If a machine runs in time *n*², it needs *n*² steps for every word of length *n*.
3. A machine with 3 tapes runs in time *n*³. What does Theorem 19.3 say about one tape? What does it not say?
4. Machine 2 of Section 19.1 gets the word $`a^{100}b^{100}`$. How many rounds does it need until no letter is left?
5. The runs of a machine on two words have the same crossing sequence at some line. In both runs, the sequence has 3 states, and the machine stops in *yes* for the first word and in *no* for the second word. You join the left part of the first word and the right part of the second one. What does the machine say? (The head begins on the left of the line.)
6. Calculate the cost of this run: *X* = 3; *Y* = *X* + *X*; *M*[*Y*] = *X*; *Z* = *M*[*Y*]; stop with yes.
7. A program gets a list of *n* numbers. Each has at most *n* digits. It adds them all. Is this polynomial in the length of the input?
8. A program for the language "the number *N* in binary is a power of 2" divides *N* by 2 as often as possible. Is it polynomial? And what if it calculates 1, 2, 4, 8, ... until it reaches *N* or a larger number?
9. Somebody says: "I have a program that decides my problem in time $`n^{\log_2 n}`$. So the problem is not in P." Give two reasons why this sentence is a problem or is wrong.
10. Let *L* be in P. Show that *L*\* is in P. (Hint: for each *i*, calculate whether the first *i* letters are in *L*\*.)
11. Is there a language in TIME(*n*⁷) that is not in TIME(*n*³)? Prove your answer with a theorem of this chapter.
12. In the proof of Theorem 19.12, *D* says no if the clock is empty. Suppose it says yes instead. Is the theorem still proved?

<details><summary>Answers</summary>

1. Yes, both. For *n* ≥ 1, 5*n* + 1000 ≤ 1005*n* ≤ 1005*n*².
2. False. *n*² is an upper limit. For some words, or for all, it may stop earlier.
3. There is a machine with one tape that decides the same language in time *c* × *n*⁶. It does not say that *n*⁶ is necessary. Perhaps there is a much faster one.
4. The numbers of letters *a* are 100, 50, 25, 12, 6, 3, 1, 0. So there are 7 rounds. (100 is 1100100 in binary, with 7 digits.)
5. It says no. After 3 crossings, the head is on the right. There, the run is as in the run on the second word, which ends in *no*. So we need the same answer in both runs only because we do not want to care about the side.
6. *X* = 3 costs 1 + 2 = 3. *Y* = *X* + *X* costs 1 + 2 + 2 = 5. *M*[*Y*] = *X* costs 1 + 3 + 2 = 6, because *Y* is 6, or 110. *Z* = *M*[*Y*] costs 1 + 3 + 2 = 6. The stop costs 1. Together: 21.
7. Yes. The length *m* of the input is at least *n*. The sum has at most 2*n* digits. So these are *n* additions of numbers with at most 2*n* digits.
8. Yes, in both cases. A number with *n* digits is divided by 2 at most *n* times. And the numbers 1, 2, 4, 8, ... reach *N* after at most *n* steps. The trap of Section 19.4 is a loop in which the number grows by 1, and not by a factor.
9. First, one slow program says nothing about other programs. Perhaps there is a polynomial one. Second, the time of this program may be smaller than its limit. (It is true that $`n^{\log_2 n}`$ itself is not at most a constant times a polynomial.)
10. Let *w* have *n* letters. Set *T*[0] to yes. For *i* = 1 to *n*: *T*[*i*] is yes if there is a *j* < *i* such that *T*[*j*] is yes and the letters *j* + 1 to *i* of *w* form a word in *L*. The answer is *T*[*n*]. These are at most *n*² tests, each for a word with at most *n* letters. So the time is a polynomial.
11. Yes. Use Theorem 19.12 with *g*(*n*) = *n*³ and *f*(*n*) = *n*⁷. The function *n*⁷ is a clock, and *n*⁶ = *o*(*n*⁷).
12. Yes. The proof uses only words for which the clock is not empty before *U* stops. What *D* says for the other words is not important. It must only say something in time.

If you missed question 1, 2, or 4, reread Section 19.1; for 3 and 5, 19.2; for 6, 19.3; for 7 to 10, 19.4; and for 11 and 12, 19.5.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| running time | 執行時間 | polynomial time | 多項式時間 |
| worst case | 最壞情況 | exponential time | 指數時間 |
| crossing sequence | 跨越序列 | time hierarchy theorem | 時間階層定理 |
| palindrome | 迴文 | time-constructible | 時間可建構的 |
| logarithmic cost | 對數成本 | greatest common divisor | 最大公因數 |

## References

1. Michael Sipser, *Introduction to the Theory of Computation*, 3rd edition, Cengage, 2013, Sections 7.1, 7.2, and 9.1.
2. Juris Hartmanis, "Computational Complexity of One-Tape Turing Machine Computations", *Journal of the ACM* 15(2), 1968, pp. 325–339. [doi:10.1145/321450.321464](https://doi.org/10.1145/321450.321464).
3. F. C. Hennie, "One-Tape, Off-Line Turing Machine Computations", *Information and Control* 8(6), 1965, pp. 553–578. [doi:10.1016/S0019-9958(65)90399-2](https://doi.org/10.1016/S0019-9958%2865%2990399-2).
4. Stephen A. Cook and Robert A. Reckhow, "Time-Bounded Random Access Machines", *STOC* 1972, pp. 73–80. [doi:10.1145/800152.804898](https://doi.org/10.1145/800152.804898).
5. John E. Hopcroft, Rajeev Motwani, and Jeffrey D. Ullman, *Introduction to Automata Theory, Languages, and Computation*, 3rd edition, Pearson, 2006, Chapters 8 and 10.
6. Manindra Agrawal, Neeraj Kayal, and Nitin Saxena, "PRIMES Is in P", *Annals of Mathematics* 160(2), 2004, pp. 781–793. [doi:10.4007/annals.2004.160.781](https://doi.org/10.4007/annals.2004.160.781).
7. F. C. Hennie and R. E. Stearns, "Two-Tape Simulation of Multitape Turing Machines", *Journal of the ACM* 13(4), 1966, pp. 533–546. [doi:10.1145/321356.321362](https://doi.org/10.1145/321356.321362).
8. Allan Borodin, "Computational Complexity and the Existence of Complexity Gaps", *Journal of the ACM* 19(1), 1972, pp. 158–174. [doi:10.1145/321679.321691](https://doi.org/10.1145/321679.321691).
9. J. Hartmanis and R. E. Stearns, "On the Computational Complexity of Algorithms", *Transactions of the American Mathematical Society* 117, 1965, pp. 285–306. [doi:10.1090/S0002-9947-1965-0170805-7](https://doi.org/10.1090/S0002-9947-1965-0170805-7).
10. Jack Edmonds, "Paths, Trees, and Flowers", *Canadian Journal of Mathematics* 17, 1965, pp. 449–467. [doi:10.4153/CJM-1965-045-4](https://doi.org/10.4153/CJM-1965-045-4).
11. Alan Cobham, "The Intrinsic Computational Difficulty of Functions", in Yehoshua Bar-Hillel (editor), *Logic, Methodology and Philosophy of Science*, Proceedings of the 1964 International Congress, North-Holland, 1965, pp. 24–30.
12. L. G. Khachiyan, "Polynomial Algorithms in Linear Programming", *USSR Computational Mathematics and Mathematical Physics* 20(1), 1980, pp. 53–72. [doi:10.1016/0041-5553(80)90061-0](https://doi.org/10.1016/0041-5553%2880%2990061-0).
13. Daniel A. Spielman and Shang-Hua Teng, "Smoothed Analysis of Algorithms: Why the Simplex Algorithm Usually Takes Polynomial Time", *Journal of the ACM* 51(3), 2004, pp. 385–463. [doi:10.1145/990308.990310](https://doi.org/10.1145/990308.990310).
14. Harry G. Mairson, "Deciding ML Typability Is Complete for Deterministic Exponential Time", *POPL* 1990, pp. 382–401. [doi:10.1145/96709.96748](https://doi.org/10.1145/96709.96748).
15. Josh Alman, Ran Duan, Virginia Vassilevska Williams, Yinzhan Xu, Zixuan Xu, and Renfei Zhou, "More Asymmetry Yields Faster Matrix Multiplication", *SODA* 2025, pp. 2005–2039. [doi:10.1137/1.9781611978322.63](https://doi.org/10.1137/1.9781611978322.63).
16. Dexter C. Kozen, *Theory of Computation*, Springer, 2006.
