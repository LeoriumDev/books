# Chapter 17. Self-reference, busy beavers, and incompressible strings

Can a program print its own text, without opening its own file? Can it ask questions about itself? This chapter begins with the answer: yes, always. From this, we get many impossibility proofs in a few lines, and also a famous attack on compilers.

Then we look at the limits of computing in numbers. How long can a very small machine run before it stops? The first answers are 1, 6, and 21. The fifth is 47,176,870. The sixth is so large that no ordinary notation can write it. You will prove the first three in the lab, with a program that finds proofs for "runs forever".

At the end, we ask: what is the shortest program that prints a given text? This gives an exact meaning to the word "random" for a single string, and a first proof that some true statements have no proof.

By the end of the chapter you should be able to:

- write a program that prints itself, and explain why this is possible in every language;
- use the recursion theorem to show that something cannot be decided;
- explain how a clean source text can produce a bad compiler, and how one can notice it;
- prove that a given small machine runs forever, in two ways;
- explain why the longest runs grow faster than every computable function;
- show that a string cannot be compressed by any method, and why nobody can prove this for a given long string.

You need Chapters 13 and 14. Section 17.4 also uses Section 3.4.

## 17.1 A program that prints itself

Try it first. In Python, `print("hello")` prints `hello`. To print the whole program, the text between the quotation marks would have to contain the whole program, *and* the quotation marks. It seems that the text must be longer than itself.

The way out: the text has a gap, and the program fills the gap with the text.

<figure>
<img src="../figures/fig17-1.svg" width="680" alt="A Python program that prints itself. Its first line stores a text with a gap, and its second part prints this text with the text itself in the gap.">
<figcaption><b>Figure 17.1</b> A program that prints itself. In Python, <code>%r</code> is a gap for a value that is printed with its quotation marks, and <code>%%</code> prints one percent sign.</figcaption>
</figure>

Such a program is called a **quine**, after the philosopher Willard Van Orman Quine, who wrote about sentences that talk about themselves. Every general programming language has quines. The reason is a small tool that you know from Chapter 13: one can build an input into a program.

<div class="thm" id="thm-17-1" data-status="proved" data-uses="13.1 13.10">

**Theorem 17.1 (building in an input).** There is a computable function *join* with this property: for all words *p* and *u* over the eight signs and every input *w*, the machine of *join*(*p*, *u*) does on *w* the same as $`M_p`$ does on *u*#*w*.

</div>
<div class="proof">

*Idea.* First write *u*# in front of the input. Then be *p*.

1. The new machine begins with its head on the first letter of *w*. It goes one cell to the left, writes #, goes to the left, writes the last letter of *u*, and so on, until it has written the first letter of *u*. This needs one state for each letter, one for the sign #, and the start state.
2. Now the tape contains *u*#*w*, and the head is on the first letter, just as at the beginning of a run of $`M_p`$. The machine goes on with the rules of *p*. The old start state gets a new number, as in the proof of Theorem 13.10.
3. A Turing machine can write down these rules, if it gets *p* and *u*. (If *p* is not a code, $`M_p`$ has no rules. Then the new machine writes *u*# and says no.)

</div>

"Does the same" means: it accepts, or rejects, or runs forever, or stops with the same result on the tape.

In Python, *join* is one line. If a program is a text that defines a function `main`, then *join*(*p*, *u*) is the text "define `main(w)` as: run the program *p* with the input (*u*, *w*)". Here *p* and *u* stand in the text as constants.

### Check yourself

1. What does `s = 'x = %r'; print(s % s)` print?
2. A program opens the file with its own source text and prints it. Why does this not count as a quine? Why would it not work for a program in C after compilation?

<details><summary>Answers</summary>

1. `x = 'x = %r'`. The output is a line of Python, but not the same line.
2. It reads its text from outside. If the file is moved or changed, it does not work any more. In the case of C, the source text need not even exist on the computer where the program runs. A real quine has all it needs inside.

</details>

## 17.2 Every program may know itself

A quine only prints its text. But if a program can get its own text, it can also do other things with it: count its letters, run it, or change it. The following theorem says: you may begin any program with the line "let *r* be my own text".

<div class="thm" id="thm-17-2" data-status="proved" data-uses="13.2 17.1">

**Theorem 17.2 (recursion theorem; Kleene, 1938 [1]).** For every program *t*, there is a program *r* such that for every input *w*, *r* does on *w* the same as *t* does on *r*#*w*. And one can calculate *r* from *t*.

</div>
<div class="proof">

*Idea.* Do with a program what the quine does with its text: use it twice.

1. Let *d* be the following program. Its input has the form *x*#*w*, and it splits it at the first sign #. It calculates *y* = *join*(*x*, *x*). Then it does what *t* does on *y*#*w*.
2. Let *r* = *join*(*d*, *d*).
3. By Theorem 17.1, *r* does on *w* the same as *d* does on *d*#*w*.
4. In this run, *x* is *d*. So *y* = *join*(*d*, *d*), and this is *r*. So *d* does on *d*#*w* what *t* does on *r*#*w*.
5. Each step (from *t* to *d*, and from *d* to *join*(*d*, *d*)) is a calculation with texts.

</div>

<figure>
<img src="../figures/fig17-2.svg" width="680" alt="The recursion theorem. The program r is d with the text d filled in. When it runs, it calculates its own text and gives it to t.">
<figcaption><b>Figure 17.2</b> The proof as a picture. Nothing is infinite here: <i>r</i> contains the text of <i>d</i>, and from this it <i>calculates</i> its own text.</figcaption>
</figure>

If *t* ignores *w* and prints *r*, we get a quine. Our file `code/ch17/selfref.py` contains this proof in Python. The program that it builds for the task "tell me your text and your input" works.

So from now on, we may write programs that use their own text. Here are three proofs that become very short.

<div class="thm" id="thm-17-3" data-status="proved" data-uses="13.4 13.8 17.2">

**Theorem 17.3 (three uses).**

(a) HALT is undecidable.

(b) (Rogers.) For every computable function *f* from words to words, there is a program *r* such that *r* and *f*(*r*) do the same on every input.

(c) Call a program *shortest* if no shorter program does the same on every input. No program can list an infinite set of shortest programs. So the set of all shortest programs is not recognizable.

</div>
<div class="proof">

*Idea.* The program looks at itself, and then does the opposite of what was said about it.

1. *(a)* Suppose that a program *h* decides HALT. Let *r* be this program: "On the input *w*: ask *h* whether I (*r*) stop on *w*. If *h* says yes, run forever. If it says no, stop." Then *h* is wrong about *r*. Contradiction.
2. *(b)* Let *r* be this program: "On the input *w*: calculate *f*(*r*), and run this program on *w*."
3. *(c)* Suppose that a program lists an infinite set of shortest programs. Let *r* be this program: "On the input *w*: start the list, and wait until it contains a program *c* that is longer than I am. Then run *c* on *w*." There are only finitely many programs up to a given length, and the list is infinite. So such a *c* comes at some time.
4. Now *r* does the same as *c* on every input, but it is shorter. So *c* is not shortest. Contradiction.
5. The set of all shortest programs is infinite, because there are infinitely many different behaviors, and for each there is a shortest program. If it were recognizable, some program would list it, by Theorem 13.8.

</div>

Part (b) sounds impossible. Take the function *f* that adds a harmful line to each program. There is a program for which this changes nothing: for example, one that never reaches the line. Part (b) says: no change of texts that a program can carry out changes the behavior of *all* programs.

Part (c) is about optimizing compilers. A compiler that always produces the shortest possible program cannot exist: with such a compiler, we could list all shortest programs: a program is shortest exactly if the compiler's output for it is not shorter than the program itself. So compiler authors will never run out of work: every compiler can be improved.

### Trusting trust

In 1983, Ken Thompson received the Turing Award together with Dennis Ritchie for the operating system Unix. In his talk, he began with a quine. Then he described an attack [2].

A C compiler is written in C. So one needs a compiler file (a program that runs) to translate the source text of the compiler. Suppose that somebody changes a compiler file, so that it does two additional things:

- When it translates the program that checks passwords, it adds a secret password.
- When it translates *the compiler itself*, it adds these two changes to the output.

After this, the source text of the compiler can be completely clean. Everybody may read it. But each new compiler file, made from the clean text, is bad again. The second change is a quine: a program that carries its own text and inserts it.

<figure>
<img src="../figures/fig17-3.svg" width="680" alt="Above: a bad compiler file translates the clean source text of the compiler into a bad compiler again. Below: a check with a second compiler.">
<figcaption><b>Figure 17.3</b> Thompson's attack, and the check that David Wheeler described.</figcaption>
</figure>

How can one defend oneself? In 2005, David Wheeler described a check with a second compiler that one does not have to trust completely [3]. It is enough that the two were not changed *in the same way*. A more radical way is to build everything from the beginning. In April 2023, the project Guix announced a system in which the chain of compilers begins with one program of 357 bytes, and more than 22,000 packages are built on it [4]. This program is so short that a person can check it by hand, byte by byte. (The authors also name what is still missing: a ready-made program of 25 megabytes directs the first steps.)

### Check yourself

1. In Theorem 17.3 (c), where does the proof use that the list is infinite?
2. Is there a program that prints its own text backward?
3. In the check of Figure 17.3, the second compiler is slow and produces slow files. Why does this not matter?

<details><summary>Answers</summary>

1. When *r* waits for a program that is longer than itself. In a finite list, there might be none, and *r* would run forever. (And finite sets of shortest programs can be listed: a program can contain them as a table.)
2. Yes. Use the recursion theorem with the program *t* that, for the input *r*#*w*, prints *r* backward.
3. Compiler file 2 may be slow, but it does the same as the compiler's source text says. So its *output* must be the same file that a correct first compiler would produce.

</details>

## 17.3 Busy beavers

By Theorem 13.10, every checker for "does it stop?" has gaps. Where do they begin? Let us take the smallest machines.

<div class="thm" id="thm-17-4" data-status="definition" data-uses="12.1">

**Definition 17.4 (small machines and *S*(*n*)).** A **small machine** with *n* states has the symbols 0 and 1, where 0 is also the blank. For each state and each symbol, it has a rule (write 0 or 1, go one cell to the left or right, go to one of the *n* states), or no rule. It begins in the first state, A, on a tape that contains only 0. If it needs a rule that it does not have, it stops. This last moment also counts as one step.

*S*(*n*) is the largest number of steps of all small machines with *n* states that stop.

</div>

There are only finitely many small machines with *n* states: for each of the 2*n* cases, there are 4*n* rules and "no rule", so $`(4n+1)^{2n}`$ in total. At least one of them stops: the one without rules. So *S*(*n*) is a well-defined number. Tibor Radó invented this in 1962 and named it the *busy beaver* problem [5] (a good overview is [11]): a beaver is an animal that works all the time.

<figure>
<img src="../figures/fig17-4.svg" width="680" alt="All steps of the best machines with two and three states. They stop after 6 and 21 steps.">
<figcaption><b>Figure 17.4</b> The best machines with two and with three states. Each row is the tape after one more step. Row 0 is the beginning, and the stop itself counts as the last step. So the run on the right has 21 steps. It looks like chaos, but then it is over: in state A, the head sees a 1, and there is no rule.</figcaption>
</figure>

Why is *S* interesting? Suppose you know the number *S*(*n*). Then you can decide for every small machine with *n* states whether it stops: run it for *S*(*n*) steps. If it has not stopped by then, it never will. So if *S* were computable, we could decide halting for all small machines. (And the other way around: with a program that decides halting, one could calculate *S*(*n*): sort out the machines that run forever, and run the others.) The next theorem shows directly that *S* is not computable, and even more.

<div class="thm" id="thm-17-5" data-status="proved" data-uses="12.4 17.4">

**Theorem 17.5 (faster than everything; Radó).** Let *f* be a computable function from numbers to numbers that has a value for every *n*. Then there is a number *N* such that *S*(*n*) > *f*(*n*) for all *n* ≥ *N*.

</div>
<div class="proof">

*Idea.* A machine with few states can write a large number *n*, calculate *f*(*n*), and then count to it.

1. Let *F* be a machine with one tape (Theorem 12.4) that begins with *n* in binary, calculates *f*(*n*) in binary, then counts it down to 0 on this tape, and stops. Each count needs at least one step. So *F* makes at least *f*(*n*) steps.
2. *Two symbols are enough.* Write each symbol of *F* as a group of *k* bits, the blank as *k* zeros. A machine with the symbols 0 and 1 can work on such groups: it reads a group bit by bit, remembers it in its state, goes back, writes the new group, and goes to the neighbor group. (Where *F* stops, the small machine has a missing rule. Where the head of *F* stays, it goes one group away and comes back.) Let *m* be its number of states. It depends on *f*, but not on *n*.
3. For each *n* ≥ 1, let $`P_n`$ be the small machine that first writes the number *n*, with groups of bits, and then works as in step 2. The number *n* has at most $`\log_2 n + 1`$ binary digits, so there are at most $`k(\log_2 n + 1)`$ bits to write. One state for each bit is enough, if it writes them from right to left, and perhaps a few more to put the head in the right place. So $`P_n`$ has at most $`k(\log_2 n + 1) + m + c`$ states, for a constant *c*.
4. If *n* is large enough, this is less than *n*. We add states that are never used, until there are exactly *n*.
5. $`P_n`$ stops, after more than *f*(*n*) steps (it also needed steps for writing). So *S*(*n*) > *f*(*n*).

</div>

So in the end, *S* grows faster than 2ⁿ, faster than Ackermann's function (Chapter 16), and faster than anything that a program can calculate. Even an upper bound for *S*(*n*) is not computable.

### How to prove "runs forever"

If a machine stops, one sees it by running it. If it does not stop, one needs a proof. Here are two kinds of proofs that a program can find.

<div class="thm" id="thm-17-6" data-status="proved" data-uses="4.1 17.4">

**Theorem 17.6 (two proofs for "runs forever").** Take a small machine.

(a) *Repetition.* Suppose that it has made at least *e* steps, and that *b* < *e*. If the state, the place of the head, and the tape are the same at the moments *b* and *e*, the machine runs forever. It also runs forever if all of the following is true:

- At *b* and at *e*, the state is the same.
- At each of these two moments, the head is on a cell to the right of all cells where it was before.
- Let *k* be the largest distance to the left of its place at *b* that the head reaches between *b* and *e*. Then the cell of the head and the *k* cells to the left of it have the same contents at *b* as at *e*.

(The same is true with left and right exchanged.)

(b) *A closed set.* Take two finite automata over {0, 1}, each with a start state 0 that goes to itself for the symbol 0. The first one reads the part of the tape to the left of the head, from far away toward the head. The second one reads the part to the right, also from far away toward the head. A *situation* consists of the state *q* of the machine, the symbol *s* under its head, and the states *l* and *r* of the two automata after reading their parts. Let *G* be a set of situations, and let *L* and *R* be two sets of pairs (state of the automaton, symbol). Suppose:

1. The situation (A, 0, 0, 0) is in *G*, and the pair (0, 0) is in *L* and in *R*.
2. For each (*q*, *s*, *l*, *r*) in *G*, there is a rule for *q* and *s*. Say that it writes *x*, goes to the state *t*, and goes to the right. Then (*l*, *x*) is in *L*. And for every pair (*r*′, *y*) in *R* such that the second automaton goes from *r*′ to *r* with the symbol *y*, the situation (*t*, *y*, *l*′, *r*′) is in *G*, where *l*′ is the state to which the first automaton goes from *l* with *x*.
3. The same is true for rules to the left, with the two sides exchanged.

Then the machine runs forever.

</div>
<div class="proof">

*Idea.* (a) What a machine cannot see does not change its steps. (b) The set *G* contains all situations that ever come, and none of them is a stop.

1. *(a), first case.* A machine has no choice. So after the moment *e*, it makes the same steps as after *b*, again and again.
2. *(a), second case.* Let *d* be the distance from the head at *b* to the head at *e*. To the right of the head, all cells are 0 at both moments, because the head was never there. From *b* to *e*, the machine looks only at the cell of its head, at the *k* cells to the left, and at cells farther to the right. All these are equal at *b* and at *e*, if one moves the picture by *d* cells. So after *e*, the machine makes the same steps as after *b*, up to a moment *e*′ = *e* + (*e* − *b*), but *d* cells farther to the right.
3. At *e*′, the state is the same again. The head is on a new cell: at *e*, it was to the right of all cells where it was before, and from *e* to *e*′ it did the same as from *b* to *e*. And the cells that we compare are equal: at *b* and at *e*, the pictures from the *k*-th cell left of the head to the right were the same. The same steps were made in both. So at *e* and at *e*′, these two parts are again the same. The head has moved to the right, so they contain the cell of the head and the *k* cells to the left of it.
4. So the moments *e* and *e*′ fulfill the same conditions as *b* and *e*, with the same *k*. We can repeat this forever.
5. *(b)* We show that the following is true at each moment: the current situation is in *G*, for each cell to the left of the head, with the symbol *y*, the pair (*l*′, *y*) is in *L*, where *l*′ is the state of the first automaton *before* it reads this cell; and the same for the right side and *R*.
6. *At the beginning*, all cells are 0, and the automata stay in the state 0. So condition 1 says it.
7. *One step to the right.* By condition 2, there is a rule. The left part gets one new cell, the one with *x*. The automaton was in *l* before it, so the pair for this cell is (*l*, *x*), and it is in *L*. For the other cells on the left, nothing changes. The new state of the first automaton is *l*′.
8. The nearest cell on the right, with the symbol *y*, comes under the head. Let *r*′ be the state of the second automaton before it read this cell. Then the pair (*r*′, *y*) is in *R*, and with *y*, the automaton went from *r*′ to *r*. So the new situation (*t*, *y*, *l*′, *r*′) is in *G* by condition 2. For the remaining cells on the right, nothing changes.
9. A step to the left is the same with the sides exchanged. So at each moment, the situation is in *G*, and there is a rule. The machine never stops.

</div>

<figure>
<img src="../figures/fig17-6.svg" width="680" alt="A machine that repeats itself farther to the right.">
<figcaption><b>Figure 17.5</b> Method (a). This machine goes back and forth, but at the moments 4 and 11, everything that it can see before the next repetition is the same.</figcaption>
</figure>

For method (b), one need not guess *G*, *L*, and *R*. Begin with what condition 1 wants, and add what condition 2 and 3 want, until nothing is new. All three sets are finite, so this ends. If no situation without a rule has come into *G*, we have a proof. Otherwise, one tries other automata.

Which automata? Often, "remember the last *k* cells" is good enough. But look at Figure 17.6. This machine stops only if it is in the state C and sees a 0. It runs over a growing block of 1s, and changes between B and C with each cell. So whether it stops depends on *even or odd*. No automaton that remembers only the last few cells can see this. An automaton with two states can.

<figure>
<img src="../figures/fig17-7.svg" width="680" alt="A machine that sweeps over a growing block of ones, and an automaton that counts the ones of each half, even or odd.">
<figcaption><b>Figure 17.6</b> Method (b) with a very small set. Six situations are enough for a run that never ends. Check one line: from (B, 0, odd, even), the rule 1LA writes a 1 and goes left. The right part gets one more 1 and is odd now. The left part loses its last 1 and is even. So we come to (A, 1, even, odd), and this is in the list.</figcaption>
</figure>

If you know Chapter 8, you have seen this idea there: a set that contains the start, is closed under all steps, and contains nothing bad. Tools for verification call it an *inductive invariant*.

### The first three values

<div class="thm" id="thm-17-7" data-status="proved" data-uses="17.4 17.6">

**Theorem 17.7.** *S*(1) = 1, *S*(2) = 6, and *S*(3) = 21.

</div>
<div class="proof">

*Idea.* Go through all machines, but choose a rule only when it is needed. (The cases are checked by a program.)

1. Begin with the machine that has no rule. In general, take a machine with some missing rules, and run it. If it comes to a missing rule, it stops, and we write down its number of steps. Then we choose this rule in all possible ways, and do the same with each new machine.
2. Two savings, which go back to Brady: if a rule goes to a state that was not used before, we may take the first unused one, because the names of the states do not matter. And we may assume that the first step goes to the right, because a machine and its mirror image make the same number of steps.
3. *Nothing is forgotten.* Let *M* be any small machine that stops. Rename its states in the order of their first use, and take the mirror image if necessary. Then follow *M* through the tree: we begin with no rules, and whenever a rule is missing that *M* has, we choose the rule of *M*. After at most 2*n* choices, we come to a machine that stops at a rule that is missing in *M*, too. It has made the same steps as *M*. And no machine on this path runs forever, because each one makes the same steps as *M* until it stops. So by Theorem 17.6, the program cannot find a proof for it in step 5, and does not end the path too early. (If one of them needed more than 400 steps, we would see it in the column "no proof found".)
4. A machine with all 2*n* rules never stops, so it need not be looked at.
5. If a machine does not stop within 400 steps, the program must find a proof as in Theorem 17.6. We do not go on from there, because more rules would never be used.
6. Table 17.1 shows the result. For each machine that did not stop, a proof was found: with method (a), with windows of one or two cells, or with automata of two or three states. The longest runs that end have 1, 6, and 21 steps.

</div>

<figure>
<img src="../figures/fig17-5.svg" width="680" alt="The beginning of the tree of all machines with two states. A rule is chosen only when a machine needs it.">
<figcaption><b>Figure 17.7</b> The tree for two states, the first three levels.</figcaption>
</figure>

**Table 17.1** All small machines with *n* states, as the program `code/ch17/bb.c` goes through them. The last line took about seven seconds.

| *n* | all machines | in the tree | stop | forever by (a) | forever by (b) | no proof found | longest run |
|---|---|---|---|---|---|---|---|
| 1 | 25 | 3 | 1 | 2 | 0 | 0 | 1 |
| 2 | 6,561 | 61 | 19 | 42 | 0 | 0 | 6 |
| 3 | 4,826,809 | 5,417 | 1,772 | 3,553 | 92 | 0 | 21 |
| 4 | 6,975,757,441 | 858,909 | 249,693 | 588,651 | 19,898 | 667 | 107 |

Is a proof by a program a proof? You must trust the program. For this reason, we wrote the search twice: once in C, and once in Python in a different way. For one, two, and three states, the counts are the same. (The last line comes from the C program alone.) And in the lab, you write a third version.

In the last line, 667 machines are left. So this program does *not* prove that *S*(4) = 107. It only shows *S*(4) ≥ 107. The rest needs more kinds of proofs.

<div class="thm" id="thm-17-8" data-status="cited" data-uses="17.4">

**Theorem 17.8 (the next two values).** *S*(4) = 107 (Allen Brady [6]). *S*(5) = 47,176,870 (the bbchallenge group [7]).

</div>

Shen Lin and Tibor Radó proved the value for three states in 1965 [8]. Brady published the one for four states in 1983. The machine with 47,176,870 steps was found by Heiner Marxen and Jürgen Buntrock in 1989, and for more than 30 years, nobody knew whether it was the best one. The proof came in 2024 from a group of volunteers on the internet, most of them without a university position. It goes through 181,385,789 machines in a tree like ours. About 95 percent of the machines that run forever fall to a repetition as in Theorem 17.6 (a). Most of the other methods are of the kind of (b), an idea that goes back to Marxen and Buntrock. Some machines needed proofs of their own. Everything was checked by the proof assistant Coq, which is now named Rocq. So one need not trust the authors' programs, only this checker.

### Where it ends

What about six states? In June 2025, a machine was found that stops after more steps than one can write even with towers of powers: a tower 10^10^10^... whose *height* is again such a tower [9]. But the exact value of *S*(6) is a problem of another kind. Look at the following game.

Begin with the number *h* = 8 and a counter *c* = 0. In each round: if *h* is even, add 2 to *c*. If *h* is odd, take 1 away. Then replace *h* by *h* + ⌊*h*/2⌋. The numbers are 8, 12, 18, 27, 40, 60, 90, 135, ... The game stops when *c* falls below 0.

A small machine with six states plays this game. It is named *Antihydra*, and was found in June 2024 [10]. Does it stop?

<figure>
<img src="../figures/fig17-8.svg" width="680" alt="The counter of Antihydra during the first 20,000 rounds. It grows by about one half per round.">
<figcaption><b>Figure 17.8</b> The counter in the first 20,000 rounds. If even and odd come equally often, it grows by one half per round on average. After 20,000 rounds, it is 9,919.</figcaption>
</figure>

If the numbers behaved like coins, then the counter would never come back from there, except with a chance so small that one can forget it. So nobody believes that Antihydra stops. But the numbers are not coins, and nobody can prove that "even" comes often enough. Mathematicians know such questions: the *Collatz problem* (halve an even number, replace an odd one *n* by 3*n* + 1; do you always reach 1?) has been open since the 1930s. To know *S*(6), one must solve a problem of this kind first.

At the end of October 2026, 608 kinds of machines with six states were still open in the list of the group, and much of the recent progress there came with the help of AI programs [9]. The list is work in progress, not a published proof.

**One number for many questions.** Take a famous open question that has the form "no number has the property *E*", for example Goldbach's conjecture: every even number greater than 2 is the sum of two primes. Write a small machine that tries all numbers and stops when it finds one with the property *E*. For Goldbach's conjecture, 25 states are enough, and the proof assistant Lean has checked this [7]. So whoever knows *S*(25), and could wait so long, could answer this question by running one machine. This shows how much knowledge is hidden in the numbers *S*(*n*).

It goes even further. In Chapter 18, we will see: every system of axioms that a program can list, and that proves only true statements about numbers, leaves some true statement without a proof. There are small machines that run forever, but the usual axioms of mathematics (they are named ZFC, or ZF without one of them) cannot prove it, if they contain no contradiction. In 2016, Adam Yedidia and Scott Aaronson built one with 7,910 states [12] (with a somewhat stronger assumption). By 2023, 745 states were enough [13]. In autumn 2026, several people announced much smaller ones, below 200 states, most of them built with AI programs [13]. For some, a proof assistant checked the main steps. Others exist only as text, and none had gone through the review of a journal when we wrote this. On December 12, 2026, the smallest one with a checked proof had 155 states. So somewhere between 6 and such a number, *S*(*n*) stops being a number that mathematics with these axioms can determine.

### Check yourself

1. A friend says: "*S*(100) is a fixed number. So there is a program that prints it: `print(...)` with this number. So *S* is computable." What is wrong?
2. In Theorem 17.6 (a), why must the head be on a *new* cell at both moments?
3. In Figure 17.6, what would happen if we took the automaton with one state for both sides?

<details><summary>Answers</summary>

1. For each single *n*, there is such a program. "Computable" asks for *one* program that works for *all* *n*. By Theorem 17.5, there is none.
2. Because then we know that everything beyond is 0 at both moments. Otherwise, there could be different old symbols, and the machine might meet them later.
3. Then *G* would contain (C, 0, 0, 0): with one state, every symbol that was ever put on a side could come back at any time. A 0 on the right is always possible, because of the empty part of the tape. This situation has no rule, so there would be no proof.

</details>

## 17.4 What cannot be made shorter

Which of these two strings with 20 bits is random: 01010101010101010101 or 01101000110111100101? A fair coin gives both with the same probability, one in a million. But the first one has a short description: "ten times 01". For the second one, one can perhaps not do better than writing it down.

Around 1964, three people had the same idea independently: Ray Solomonoff [14], Andrey Kolmogorov [15], and Gregory Chaitin [16]. Measure a string by its shortest description. A description is a program, together with its input.

<div class="thm" id="thm-17-9" data-status="definition" data-uses="12.2">

**Definition 17.9 (description).** A **description language** is a Turing machine *V* that gets words over {0, 1} and, when it stops, leaves a word over {0, 1} as its result. If *V* stops for *d* with the result *x*, then *d* **describes** *x*. We write $`C_V(x)`$ for the length of the shortest word that describes *x*. (If there is none, $`C_V(x) = \infty`$.)

</div>

You know such languages. The program that unpacks zip files is one: the packed file describes the original one. In the lab, you use a tiny one, in which `(01)9` stands for nine copies of 01. (It has more signs than 0 and 1, but signs can be written in bits.)

<figure>
<img src="../figures/fig17-9.svg" width="680" alt="All 16,384 words with 14 characters by the length of their shortest description in the small language of the lab. Most need 12 or more.">
<figcaption><b>Figure 17.9</b> The language of the lab, for all 16,384 words with 14 characters. A few words become much shorter. Most do not.</figcaption>
</figure>

But which language should one take? It does not matter much.

<div class="thm" id="thm-17-10" data-status="proved" data-uses="13.2 17.9">

**Theorem 17.10 (one language is enough).** There is a description language *V* such that for every description language *W*, there is a constant *c* with $`C_V(x) \le C_W(x) + c`$ for all *x*.

</div>
<div class="proof">

*Idea.* First say which language you use, then give the description in this language.

1. We number all words over the eight signs: first the empty word, then those of length 1, and so on. So each program has a number.
2. *V* works like this: it reads the 1s at the beginning of its input up to the first 0. If there are *i* of them, and *d* is the rest, then *V* runs the program with the number *i* on *d*, like the universal machine. If there is no 0, or if the result is not a word over {0, 1}, *V* runs forever.
3. Let *W* be a description language, and *i* its number. If *d* describes *x* in *W*, then $`1^i 0 d`$ describes *x* in *V*. So $`C_V(x) \le C_W(x) + i + 1`$.

</div>

The constant *c* depends on *W*, but not on *x*. For long strings, it hardly matters. From now on, we choose one such language *V* and write *C*(*x*) for $`C_V(x)`$. This is the **Kolmogorov complexity** of *x*. With another choice, all values change by at most a constant.

<div class="thm" id="thm-17-11" data-status="proved" data-uses="3.12 17.9 17.10">

**Theorem 17.11 (upper and lower bounds).**

(a) There is a constant *c* with *C*(*x*) ≤ |*x*| + *c* for all *x*. (Here |*x*| is the length.)

(b) For every computable function *f* there is a constant *c* with *C*(*f*(*x*)) ≤ *C*(*x*) + *c* for all *x* for which *f*(*x*) exists.

(c) Let 0 ≤ *k* ≤ *n*. Of the $`2^n`$ words with *n* bits, fewer than $`2^{n-k}`$ have a complexity below *n* − *k*. This is less than 1 in $`2^k`$. In particular, for every *n* there is a word *x* with *n* bits and *C*(*x*) ≥ *n*.

</div>
<div class="proof">

*Idea.* (c) There are too few short descriptions.

1. *(a)* Take the language *W* in which each word describes itself. Then $`C_W(x) = |x|`$. Use Theorem 17.10.
2. *(b)* Let *W* be the language that first does what *V* does, and then applies *f*. If *d* describes *x* in *V*, it describes *f*(*x*) in *W*. So $`C_W(f(x)) \le C(x)`$. Use Theorem 17.10.
3. *(c)* There are $`2^{n-k} - 1`$ words with fewer than *n* − *k* bits (see Theorem 3.12). Each describes at most one word. So at most $`2^{n-k} - 1`$ of the $`2^n`$ words with *n* bits have a complexity below *n* − *k*.
4. For *k* = 0: fewer than all.

</div>

A word with *C*(*x*) ≥ |*x*| is called **incompressible**. By (c), if you throw a coin 1,000 times, then with a probability of more than 1 − 1/1,024 (more than 99.9 percent), no description with fewer than 990 bits exists for the result, in our language. So a random string is almost surely nearly incompressible, by *every* method, also by those that nobody has found yet.

### Nobody can compute it

<div class="thm" id="thm-17-12" data-status="proved" data-uses="13.8 17.10 17.11">

**Theorem 17.12 (*C* is not computable).** No program calculates *C*(*x*) for every *x*. But a program can list all pairs (*x*, *k*) with *C*(*x*) ≤ *k*.

</div>
<div class="proof">

*Idea.* "The first word that cannot be described with fewer than a thousand bits." This was a description with far fewer than a thousand bits.

1. Suppose that a program calculates *C*. Let *W* be the following language. It reads its input as a number *n* in binary. Then it goes through all words, the short ones first, and calculates *C* for each, until it finds a word *x* with *C*(*x*) ≥ *n*. This is its result. By Theorem 17.11 (c), there is such a word.
2. So this *x* has a description in *W* with at most $`\log_2 n + 1`$ bits. By Theorem 17.10, *C*(*x*) ≤ $`\log_2 n + 1 + c`$, for a constant *c* that does not depend on *n*.
3. But *C*(*x*) ≥ *n*. For large *n*, *n* is greater than $`\log_2 n + 1 + c`$. Contradiction.
4. *The list.* Run *V* on all words *d* at the same time, as in Theorem 13.8. When *V* stops for *d* with the result *x*, write down (*x*, *k*) for all *k* ≥ |*d*|, one after the other in between the other work.

</div>

The sentence in the idea is the *Berry paradox*. Bertrand Russell published it in the first years of the 20th century, and named it after G. G. Berry, a librarian. In plain language, it is a riddle. Here it becomes a proof: the word "described" now has an exact meaning.

So a compression program can always be improved for some files. The second part of the theorem says that one can approach *C*(*x*) from above: every description that one finds is an upper bound. But one never knows for sure whether it is already the best. (A function with this property is called *upper semicomputable*. It is the counterpart of "recognizable" for numbers.) Figure 17.10 shows a drastic example.

<figure>
<img src="../figures/fig17-10.svg" width="680" alt="Four texts with 20,000 characters, compressed by zlib. The digits of pi look as random as real dice, although a very short program prints them.">
<figcaption><b>Figure 17.10</b> Digits have ten values, so 20,000 random digits contain 20,000 × log₂ 10 bits, about 8,305 bytes. No method can go below this on average. For the digits of π, a short program is a much better description than the zip file. (A code for each digit alone needs about 8,740 bytes. zlib also replaces short pieces that appear again by references. Here they cost more than they save.)</figcaption>
</figure>

### True, but without a proof

Now we use the same idea for *proofs*. What is a system for proofs? In the end, it is a program that can list all statements that have a proof in the system. Take only the statements of the form "*C*(*x*) ≥ *k*".

<div class="thm" id="thm-17-13" data-status="proved" data-uses="17.10 17.11">

**Theorem 17.13 (Chaitin, 1974 [21]).** Let *P* be a program that lists statements of the form "*C*(*x*) ≥ *k*", with words *x* and numbers *k*. Suppose that all statements in the list are true. Then there is a number *K* such that the list contains no statement "*C*(*x*) ≥ *k*" with *k* ≥ *K*.

</div>
<div class="proof">

*Idea.* "The first word for which *P* proves that it needs a thousand bits" is again too short.

1. Suppose that there is no such *K*. Then for each *n*, the list contains a statement "*C*(*x*) ≥ *k*" with *k* ≥ *n*.
2. Let *W* be the language that reads a number *n* in binary, starts *P*, and waits for the first statement "*C*(*x*) ≥ *k*" with *k* ≥ *n*. Its result is this *x*.
3. The statement is true, so *C*(*x*) ≥ *n*. But by Theorem 17.10, *C*(*x*) ≤ $`\log_2 n + 1 + c`$ for a constant *c*. For large *n*, this is a contradiction.

</div>

Think about what this says. Choose any system of axioms for mathematics that a program can list and that proves only true statements. It has a number *K*. Now throw a coin *K* + 20 times. With a probability of more than 99.9999 percent, the result *x* has a complexity of at least *K*. So the statement "*C*(*x*) ≥ *K*" is true, and the system cannot prove it. True statements without a proof are not rare. You can produce them with a coin. In Chapter 18, we come back to this with the famous theorem of Kurt Gödel.

### Counting with descriptions

Incompressible strings are also a tool for proofs about quite different things. The pattern: if something were too simple, one could describe a random string with it, too briefly.

<div class="thm" id="thm-17-14" data-status="proved" data-uses="17.10 17.11">

**Theorem 17.14.** There are infinitely many prime numbers.

</div>
<div class="proof">

*Idea.* With only finitely many primes, each number would have a very short description: the list of its exponents.

1. Suppose there are only *k* primes, $`p_1`$ to $`p_k`$. Let *x* be a word with *m* bits and *C*(*x*) ≥ *m*, and let *N* be the number with the binary digits 1*x*. So $`2^m \le N \lt 2^{m+1}`$.
2. Each number is a product of primes, so $`N = p_1^{e_1} \cdots p_k^{e_k}`$. Each $`e_i`$ is at most *m*, because $`2^{e_i} \le N \lt 2^{m+1}`$.
3. Write each $`e_i`$ as a binary number with exactly $`b = \lceil \log_2 (m+1) \rceil`$ digits, and all of them one after the other. This is a word with *kb* bits.
4. A program that knows the *k* primes can get *x* from this word: it divides the length by *k*, cuts the word into the *k* exponents, multiplies, and takes away the first digit 1.
5. So *C*(*x*) ≤ *k* · $`\lceil \log_2 (m+1) \rceil`$ + *c*, where *k* and *c* do not depend on *m*. For large *m*, this is less than *m*. Contradiction.

</div>

There are shorter proofs of this very old theorem. But this one also tells us something about *how many* primes there are: among the numbers up to *N*, there must be at least about log *N* / log log *N*. (The truth is much more, about *N* / ln *N*.)

### Check yourself

1. Give a rough upper bound for the complexity of the word with a billion ones.
2. *C*(*xx*) can be only a little larger than *C*(*x*). Which part of Theorem 17.11 says this?
3. A company sells a chip that produces random bits. You get one million bits from it, and compress them with the best program you know. The result is not shorter. Is the chip good?

<details><summary>Answers</summary>

1. log₂ of a billion is about 30. So it is 30 plus a constant.
2. Part (b), with the function *f*(*x*) = *xx*.
3. You cannot know. The bits could be the binary digits of π, or the output of a pseudorandom generator (Chapter 37) with a short secret key. Then the complexity is tiny, but no program that you have finds this out. A test can only show that bits are *bad*.

</details>

## From idea to use

**Trust in software.** The lesson of Thompson's talk is now part of everyday work. A *reproducible build* means: from the same source text, everybody gets the same file, bit for bit. Then many people can check independently that a file belongs to its source text, and the check of Figure 17.3 becomes possible. In December 2020, it became known that attackers were inside the company SolarWinds. A program of theirs waited on the computer that built the product. It exchanged one source file just before the compiler read it. So the source text that the developers saw was clean, but the delivered files were not [17]. This was not Thompson's attack (the compiler did not copy itself), but the same weak point: people read source texts, and computers run other files.

**Proofs found by programs.** The methods in Theorem 17.6 are of the same kind as in tools that check drivers and other software (Chapters 8, 14, and 23): find a set that contains the start, is closed under steps, and contains nothing bad. Busy beavers have no direct practical use. But they became a test field for large proofs by many people and programs, with a proof assistant as the judge. This way of working is now used for other mathematics as well.

**Compression as a ruler.** *C*(*x*) is not computable, but a real compressor gives an upper bound. In 2004 and 2005, Ming Li, Rudi Cilibrasi, Paul Vitányi, and others used this to compare files of any kind [18, 19]. If *x* and *y* have much in common, then the compressed file for *xy* is hardly longer than the one for *x* alone. With this one idea and ordinary compressors, they sorted the DNA of animals, languages, and music into families, without any knowledge about biology, languages, or music. Note what is lost: the theory speaks about the *best* compressor. With a real one, a bad result can also mean that the compressor did not see the similarity.

**A simple model explains better.** In statistics and machine learning, a related rule is in use, the *minimum description length*: choose the model for which the model plus the errors of the model have the shortest description. It protects against models that only learn the data by heart.

**Randomness for one string.** Tests for random generators look for descriptions that are too short, of certain simple kinds. By Theorem 17.12, no test finds all. Cryptography takes another way: it does not ask for incompressible strings, but for strings that no *fast* program can tell from random ones (Chapter 37). We mentioned there that the two worlds meet: one-way functions exist if and only if a version of *C* with a time limit is hard to calculate for average strings.

## Summary

- One can build an input into a program (*join*). With this, one can write for every program *t* a program that knows its own text and gives it to *t*.
- So HALT is undecidable in three lines, no change of texts that a program can carry out changes the behavior of all programs, and nobody can list infinitely many shortest programs.
- A compiler file can carry a change that is not in any source text. Building with a second compiler can uncover it.
- *S*(*n*) is the longest run of a small machine with *n* states that stops. It grows faster than every computable function. *S*(1) to *S*(5) are 1, 6, 21, 107, and 47,176,870.
- One can prove "runs forever" with a repetition, or with a closed set of situations.
- *C*(*x*) is the length of the shortest description of *x*. Another language changes it only by a constant.
- Most strings can hardly be compressed. But *C* is not computable, and a system of axioms can prove "*C*(*x*) ≥ *k*" only up to some fixed number *k*.

*To read more.* The course book of Sipser has the recursion theorem, a section about Kolmogorov complexity, and an exercise about busy beavers. The standard work for the second topic is the book of Li and Vitányi [20]. The proofs about small machines come from research papers and a wiki. We leave out: the many finer versions of *C* (for example, with descriptions that mark their own end), Chaitin's number Ω, the definition of random infinite sequences by Per Martin-Löf, and lower bounds for running times with incompressible strings.

## Lab 17: The beaver hunt

**Goal.** Write a quine in C, prove *S*(3) = 21 with your own program, and find shortest descriptions. **Time:** about 4 hours. You can stop after each part. **Files:** [lab-17.zip](https://leorium.com/toc/downloads/lab-17.zip). Unpack it, and open a terminal in its folder.

```bash
sh run.sh
```

All rules are in `lab.h`.

**Part 1. Predictions (15 minutes).** Fill in `predict.h`.

**Part 2. A quine (40 minutes).** Write `quine.c`. The script compiles a copy, deletes the copy of the text, and compares the output. *Hint:* the function `printf` can fill gaps. Characters like quotation marks and new lines can be given as numbers: 34 and 10.

**Part 3. Run (30 minutes).** Write `run`.

**Part 4. Closed sets (65 minutes).** Write `closed`, for method (b) of Theorem 17.6. *Hint:* a new pair in *L* or *R* can make a new situation follow from an *old* one.

**Part 5. All machines (55 minutes).** Write `longest`. Method (a) is given in `given.c`, together with a list of automata.

**Part 6. Shortest descriptions (35 minutes).** Write `shortest`.

**Questions to answer afterward.** (a) In Part 4, what does it mean if `closed` returns 0? (b) In Part 5, you try the first five automata before the others. Why does the order not matter for the result, but for the time? (c) How long is the shortest description of a word with 60 equal characters, and why is it not the one with only one pair of brackets? (d) Your language for descriptions has a computable *C*. Why does the proof of Theorem 17.12 not work for it?

<details><summary>Solution and answers (open after trying)</summary>

```c
#include <stdio.h>
int main(void) { const char *s = "#include <stdio.h>%cint main(void) { const char *s = %c%s%c; printf(s, 10, 34, s, 34, 10); }%c"; printf(s, 10, 34, s, 34, 10); }

```

```c
long run(const Machine *m, long limit, int *q, int *s) {
    unsigned char *tape = calloc((size_t)(2 * limit + 3), 1), *head = tape + limit + 1; int state = 0; long steps = 0;
    for (; steps < limit; steps++) {
        const Rule r = m->rule[state][*head];
        if (r.next < 0) { *q = state; *s = *head; free(tape); return steps + 1; }
        *head = (unsigned char)r.write; head += r.right ? 1 : -1; state = r.next;
    }
    free(tape); return 0;
}
```

```c
typedef struct { unsigned char in[STATES][2][SIZE][SIZE]; int list[STATES * 2 * SIZE * SIZE][4], n; } Set;
static void add(Set *g, int q, int s, int l, int r) {
    if (g->in[q][s][l][r]) return;
    g->in[q][s][l][r] = 1; const int t[4] = { q, s, l, r }; memcpy(g->list[g->n++], t, sizeof t);
}
int closed(const Machine *m, const Half *left, const Half *right) {
    static Set g; memset(&g, 0, sizeof g);
    int put[2][SIZE][2] = { 0 }, change = 1;                       /* put[side][a][x]: x may lie directly before a part with the state a */
    put[0][0][0] = put[1][0][0] = 1; add(&g, 0, 0, 0, 0);
    while (change) {                                               /* until nothing is new any more */
        change = 0;
        for (int i = 0; i < g.n; i++) {
            const int *t = g.list[i], l = t[2], r = t[3]; const Rule u = m->rule[t[0]][t[1]]; if (u.next < 0) return 0;
            const int behind = u.right ? l : r, ahead = u.right ? r : l, side = u.right ? 0 : 1; const Half *back = u.right ? left : right, *front = u.right ? right : left;
            if (!put[side][behind][u.write]) put[side][behind][u.write] = change = 1;
            const int b = back->to[behind][u.write];
            for (int f = 0; f < front->size; f++) for (int x = 0; x < 2; x++) if (put[1 - side][f][x] && front->to[f][x] == ahead) {
                const int before = g.n; if (u.right) add(&g, u.next, x, b, f); else add(&g, u.next, x, f, b);
                change |= g.n > before; }
        }
    }
    return 1;
}
```

```c
static int forever(const Machine *m) {
    if (repeats(m)) return 1;
    for (int most = halves < 5 ? halves : 5; ; most = halves) {
        for (int a = 0; a < most; a++) for (int b = 0; b < most; b++) if (closed(m, &half[a], &half[b])) return 1;
        if (most == halves) return 0;
    }
}
static long search(Machine *m, int used, int missing, int first, long *open) {
    int q, s; long best = run(m, 400, &q, &s);
    if (!best) { *open += !forever(m); return 0; }
    if (missing == 1) return best;                                 /* without any missing rule, a machine cannot stop */
    for (int next = 0; next <= used && next < m->n; next++) for (int w = 0; w < 2; w++) for (int right = first; right < 2; right++) {
        m->rule[q][s] = (Rule){ next, w, right };
        const long t = search(m, next == used ? used + 1 : used, missing - 1, 0, open); if (t > best) best = t;
    }
    m->rule[q][s].next = -1; return best;
}
long longest(int n, long *open) {
    Machine m = { .n = n }; for (int q = 0; q < STATES; q++) m.rule[q][0].next = m.rule[q][1].next = -1;
    *open = 0; return search(&m, 1, 2 * n, 1, open);
}
```

```c
int shortest(const char *w) {
    const int n = (int)strlen(w); static int best[61][61];         /* best[i][k]: for the k characters from place i */
    for (int k = 1; k <= n; k++) for (int i = 0; i + k <= n; i++) {
        int b = k;
        for (int j = 1; j < k; j++) if (best[i][j] + best[i + j][k - j] < b) b = best[i][j] + best[i + j][k - j];
        for (int d = 2; d <= 9; d++) if (k % d == 0 && !memcmp(w + i, w + i + k / d, (size_t)(k - k / d)) && best[i][k / d] + 3 < b) b = best[i][k / d] + 3;
        best[i][k] = b;
    }
    return best[0][n];
}
```

The predictions are 0, 0, 1023, and 1. The third one: there are 2¹⁰ − 1 descriptions with fewer than 10 bits.

(a) Nothing about the machine. It can stop or not. Only these two automata did not give a proof. (b) Each success is a proof, so it does not matter which one comes first. But most machines are settled by the first automata, and to try all pairs costs much more. (c) It has 8 characters, for example `((00)5)6`. With one pair of brackets and one digit, one gets at most 9 copies, so the part inside would have at least 7 characters. (d) The proof describes the word *x* by a *program* that searches. This language has no programs, only copies. So "the first word with *C*(*x*) ≥ *n*" has no short description in it.

</details>

## Quiz 17

Allow 100 minutes, on paper. The facts in questions 5, 7, 8, and 10 are standard in this field.

1. Write a quine in a language of your choice. Mark the part that is used twice.
2. Complete the missing rule of `1RB1LB_1LA---` with 1RA. Does the new machine stop? Which part of Theorem 17.6 proves it?
3. Put in order, for large *n*: *S*(*n*), 2ⁿ, *A*(*n*, *n*), *n*!. Give a reason for each neighbor.
4. True or false? (a) *S*(1000) is computable. (b) Some word *x* has *C*(*x*) = 0, if the language *V* describes something with the empty word. (c) If *C*(*x*) and *C*(*y*) are small, then *C*(*xy*) is small. (d) Each long word that zlib cannot shorten has a high complexity.
5. Use the recursion theorem to show: (a) the set of all programs that accept the empty word is undecidable; (b) Rice's theorem, in this form: if a property of programs depends only on what the program does, and some programs have it and others do not, then it is undecidable.
6. A colleague has a program that optimizes programs. It changes each text, and it never changes the behavior. "By Theorem 17.3 (b), there is a program on which my optimizer changes nothing." Is this conclusion right?
7. Let Σ(*n*) be the largest number of 1s that a small machine with *n* states leaves on the tape when it stops. Show that Σ(*n*) ≤ *S*(*n*) for all *n* ≥ 1, and that no program calculates Σ. (You may use the ideas of the proof of Theorem 17.5.)
8. Is there a computable function *g* with a value for every *n* such that *S*(*n*) ≤ *g*(*n*) for infinitely many *n*? Read Theorem 17.5 carefully.
9. For a machine, the set *G* of method (b) is found, with 40 situations. Then somebody adds one more rule to the machine, for a case that was missing. Is the proof still valid? What if somebody changes an existing rule?
10. Show: there is a constant *c* such that *C*(*xy*) ≤ *C*(*x*) + *C*(*y*) + 2 log₂ *C*(*x*) + *c* for all *x* and *y* with *C*(*x*) ≥ 1. Why is *C*(*x*) + *C*(*y*) + *c* not what you get from simply writing the two descriptions one after the other?
11. *Transfer.* Let *x* be a word with *n* bits and *C*(*x*) ≥ *n*. Show: if *n* is large enough, *x* contains no block of 3 log₂ *n* zeros in a row. (So a word that has a longer block can be compressed.)
12. *Design.* Your team delivers a program to customers. They want to be sure that the file belongs to the published source text. Write down what you would do, in three steps, and one thing that these steps do not protect against.

<details><summary>Answers (open after finishing the whole quiz)</summary>

1. For example, the program in Figure 17.1. The text in the quotation marks is used twice: as the pattern, and as the value for the gap.

2. It never stops, because now it has no missing rule at all. One does not even need Theorem 17.6.

3. 2ⁿ, *n*!, *A*(*n*, *n*), *S*(*n*). For large *n*, *n*! has more and more factors greater than 2. *A*(*n*, *n*) grows faster than every primitive recursive function (Theorem 16.6), and *n*! is one. *A*(*n*, *n*) is computable, so *S*(*n*) is larger from some *n* on, by Theorem 17.5.

4. (a) True: it is one number, and a program can print it. We do not know which program. (b) True: the empty word has the length 0. (c) True: from the two short descriptions, one gets a short one for *xy* (question 10). (d) False: the binary digits of π, eight in each byte.

5. Suppose a program *a* decides it. Let *r* be: "Ask *a* whether I accept the empty word. If it says yes, reject. If it says no, accept." Then *a* is wrong about *r*. (b) Let *y* be a program with the property, and *n* one without it. Suppose *a* decides the property. Let *r* be, for the input *w*: "Ask *a* whether I have the property. If it says yes, do what *n* does on *w*. If it says no, do what *y* does on *w*." If *a* says yes, *r* does the same as *n*, so it does not have the property. If *a* says no, *r* does the same as *y* and has it. So *a* is wrong.

6. No. The theorem gives a program *r* such that *r* and *f*(*r*) *do the same*. For this optimizer, this is true for every program anyway. Nothing says that the *texts* are equal. For example, an optimizer that adds an empty line to each text changes every text.

7. Each step writes at most one 1. The last moment is counted as a step, but it writes nothing. So the number of 1s is at most the number of steps minus 1. (Many authors let the last step write a 1, too. Then all values of Σ are larger by 1.) For the second part, change the proof of Theorem 17.5: after calculating *f*(*n*), the machine writes a block of *f*(*n*) + 1 ones on the tape and stops. So Σ(*n*) > *f*(*n*) for all large *n*, for every computable *f*. If Σ were computable, take *f* = Σ. Contradiction.

8. No. Let *g* be computable, with a value for every *n*. By Theorem 17.5, *S*(*n*) > *g*(*n*) for *all* *n* from some *N* on. So *S*(*n*) ≤ *g*(*n*) is possible only for finitely many *n*.

9. *Adding a rule:* yes, still valid. In *G*, no situation with a missing rule appears, so the new rule is never used. *Changing a rule:* one must check again all situations in *G* that use this rule. If their next situations and pairs are in the sets, the proof is still valid. Otherwise not.

10. Let *d* and *e* be shortest descriptions of *x* and *y*, and let *n* = |*d*| = *C*(*x*). Write *n* in binary, with each digit doubled, then 01, then *d*, then *e*. A program can read this: it reads pairs until 01 comes, so it knows *n*. Then it knows where *d* ends. The binary number has at most log₂ *n* + 1 digits. So the length is at most 2 log₂ *n* + 2 + 2 + |*d*| + |*e*|, and the choice of the language adds a constant. If one simply writes *de*, then a program does not know where *d* ends and *e* begins. (One can show that some such additional term is really necessary for this *C*. It is a main reason for the versions of *C* with descriptions that mark their own end.)

11. Suppose that *x* = *u*0ᵗ*v*. One can describe *x* by the numbers |*u*| and *t* and the word *uv*. Write each of the two numbers with exactly *b* = ⌈log₂(*n* + 1)⌉ bits, and then *uv*, which has *n* − *t* bits. The program must also know *b*. So put *b* in front, in binary with doubled digits and then 01, as in question 10. This costs at most 2 log₂ *b* + 4 bits. Together: *C*(*x*) ≤ *n* − *t* + 2*b* + 2 log₂ *b* + *c*. But *C*(*x*) ≥ *n*. So *t* ≤ 2*b* + 2 log₂ *b* + *c*. Here, *b* is about log₂ *n*, and log₂ *b* is much smaller. So for large *n*, *t* < 3 log₂ *n*.

12. First, make the build reproducible: fix the versions of all tools, and remove dates and random names from the output. Second, publish the source text, the description of the build, and the hash of the file. Third, let several independent parties build it and publish their hashes, if possible with different compilers for the compiler. This does not protect against a mistake or a bad change *in the source text itself*, which everybody then builds faithfully.

If you missed question 1, 5, or 6, reread Sections 17.1 and 17.2; for 2, 3, 7, 8, and 9, 17.3; for 4, 10, and 11, 17.4; and for 12, "Trusting trust".

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| quine | 自我複製程式 | busy beaver | 忙碌海狸 |
| recursion theorem | 遞迴定理 | inductive invariant | 歸納不變量 |
| fixed point | 不動點 | Kolmogorov complexity | 柯氏複雜度 |
| reproducible build | 可重現建置 | incompressible | 不可壓縮的 |

## References

1. S. C. Kleene, "On Notation for Ordinal Numbers", *Journal of Symbolic Logic* 3(4), 1938, pp. 150–155. [doi:10.2307/2267778](https://doi.org/10.2307/2267778).
2. Ken Thompson, "Reflections on Trusting Trust", *Communications of the ACM* 27(8), 1984, pp. 761–763. [doi:10.1145/358198.358210](https://doi.org/10.1145/358198.358210).
3. David A. Wheeler, "Countering Trusting Trust through Diverse Double-Compiling", *Annual Computer Security Applications Conference*, 2005, pp. 33–48. [doi:10.1109/CSAC.2005.17](https://doi.org/10.1109/CSAC.2005.17).
4. "The Full-Source Bootstrap: Building from Source All the Way Down", blog of GNU Guix, April 2023. [guix.gnu.org](https://guix.gnu.org/blog/2023/the-full-source-bootstrap-building-from-source-all-the-way-down/).
5. Tibor Radó, "On Non-Computable Functions", *Bell System Technical Journal* 41(3), 1962, pp. 877–884. [doi:10.1002/j.1538-7305.1962.tb00480.x](https://doi.org/10.1002/j.1538-7305.1962.tb00480.x).
6. Allen H. Brady, "The Determination of the Value of Rado's Noncomputable Function Σ(k) for Four-State Turing Machines", *Mathematics of Computation* 40(162), 1983, pp. 647–665. [doi:10.1090/S0025-5718-1983-0689479-6](https://doi.org/10.1090/S0025-5718-1983-0689479-6).
7. The bbchallenge Collaboration, "Determination of the Fifth Busy Beaver Value", 2025, version of March 2026. [arXiv:2509.12337](https://arxiv.org/abs/2509.12337).
8. Shen Lin and Tibor Radó, "Computer Studies of Turing Machine Problems", *Journal of the ACM* 12(2), 1965, pp. 196–212. [doi:10.1145/321264.321270](https://doi.org/10.1145/321264.321270).
9. "BB(6)", BusyBeaverWiki, read on December 25, 2026. [wiki.bbchallenge.org/wiki/BB(6)](https://wiki.bbchallenge.org/wiki/BB%286%29).
10. "Antihydra", BusyBeaverWiki, read on December 25, 2026. [wiki.bbchallenge.org/wiki/Antihydra](https://wiki.bbchallenge.org/wiki/Antihydra).
11. Scott Aaronson, "The Busy Beaver Frontier", *ACM SIGACT News* 51(3), 2020, pp. 32–54. [doi:10.1145/3427361.3427369](https://doi.org/10.1145/3427361.3427369).
12. Adam Yedidia and Scott Aaronson, "A Relatively Small Turing Machine Whose Behavior Is Independent of Set Theory", 2016. [arXiv:1605.04343](https://arxiv.org/abs/1605.04343).
13. "Logical independence", BusyBeaverWiki, read on December 25, 2026. [wiki.bbchallenge.org/wiki/Logical_independence](https://wiki.bbchallenge.org/wiki/Logical_independence).
14. Ray J. Solomonoff, "A Formal Theory of Inductive Inference, Part I", *Information and Control* 7(1), 1964, pp. 1–22. [doi:10.1016/S0019-9958(64)90223-2](https://doi.org/10.1016/S0019-9958%2864%2990223-2).
15. A. N. Kolmogorov, "Three Approaches to the Quantitative Definition of Information", 1965; reprinted in *International Journal of Computer Mathematics* 2, 1968, pp. 157–168. [doi:10.1080/00207166808803030](https://doi.org/10.1080/00207166808803030).
16. Gregory J. Chaitin, "On the Length of Programs for Computing Finite Binary Sequences", *Journal of the ACM* 13(4), 1966, pp. 547–569. [doi:10.1145/321356.321363](https://doi.org/10.1145/321356.321363).
17. CrowdStrike, "SUNSPOT: An Implant in the Build Process", January 2021. [crowdstrike.com](https://www.crowdstrike.com/en-us/blog/sunspot-malware-technical-analysis/).
18. Ming Li, Xin Chen, Xin Li, Bin Ma, and Paul M. B. Vitányi, "The Similarity Metric", *IEEE Transactions on Information Theory* 50(12), 2004, pp. 3250–3264. [doi:10.1109/TIT.2004.838101](https://doi.org/10.1109/TIT.2004.838101).
19. Rudi Cilibrasi and Paul M. B. Vitányi, "Clustering by Compression", *IEEE Transactions on Information Theory* 51(4), 2005, pp. 1523–1545. [doi:10.1109/TIT.2005.844059](https://doi.org/10.1109/TIT.2005.844059).
20. Ming Li and Paul Vitányi, *An Introduction to Kolmogorov Complexity and Its Applications*, 4th edition, Springer, 2019. [doi:10.1007/978-3-030-11298-1](https://doi.org/10.1007/978-3-030-11298-1).
21. Gregory J. Chaitin, "Information-Theoretic Limitations of Formal Systems", *Journal of the ACM* 21(3), 1974, pp. 403–424. [doi:10.1145/321832.321839](https://doi.org/10.1145/321832.321839).
