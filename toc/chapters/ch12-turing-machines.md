# Chapter 12. Turing machines

In Chapter 1, we proved that no C program can solve the halting problem. But is this perhaps the fault of C? Could a better language, or a faster computer, or a completely new kind of machine do it?

To answer such a question, we need a definition of "computing" that does not depend on any product. In 1936, Alan Turing gave one. He asked what a person does who calculates with a pencil on paper: look at one symbol, remember a little, write a symbol, move on. He turned this into a machine with a tape. It is very simple, and it is terribly slow. But everything that your computer can compute, this machine can compute, too. We will prove this step by step.

By the end of the chapter you should be able to:

- write a Turing machine as a list of rules, and run it by hand;
- explain why more tapes, guessing, or a memory with addresses do not make new problems solvable;
- say what each of these changes costs in time;
- turn a tape into two stacks, and even into two numbers;
- say what the Church-Turing thesis claims, and why it is not a theorem.

You need Chapters 5 and 10.

## 12.1 A machine with a tape

A finite automaton has a finite memory and reads its input once. A pushdown automaton also has a stack, but it can only see the top. Our new machine has a **tape**: a row of cells with no end in either direction. Each cell contains one symbol. A **head** stands on one cell. In each step, the machine reads the symbol under the head, writes a symbol there, moves the head by at most one cell, and changes its state.

<figure>
<img src="../figures/fig12-1.svg" width="680" alt="A tape with the cells blank, blank, 1, 0, 1, 1, blank, blank. The head is on the second 1 and is connected to a box, the finite control, in the state start.">
<figcaption><b>Figure 12.1</b> A Turing machine. The blank is written as _. Only finitely many cells are not blank at any time.</figcaption>
</figure>

<div class="thm" id="thm-12-1" data-status="definition" data-uses="">

**Definition 12.1 (Turing machine).** A **Turing machine** has a finite set *Q* of states with three different special ones, *start*, *yes*, and *no*; an input alphabet Σ; and a finite tape alphabet Γ. It contains Σ, the blank \_, which is not in Σ, and perhaps more symbols. For each state *q* except *yes* and *no*, and each symbol *s* ∈ Γ, there is exactly one **rule** *q*, *s* → *t*, *r*, *D* with a state *t*, a symbol *r* ∈ Γ, and a direction *D*, which is L, R, or S.

A **situation** consists of the state, the content of the tape, and the place of the head. At the beginning, the word *w* ∈ Σ\* stands on the tape, all other cells are blank, the state is *start*, and the head is on the first character of *w* (or on some cell, if *w* is empty). In one **step**, the machine uses the rule for its state *q* and the symbol *s* under its head: it writes *r* in the place of *s*, moves the head one cell to the left (L) or to the right (R) or not at all (S), and goes to the state *t*. In *yes* and in *no*, it stops.

</div>

Here is a machine that adds 1 to a binary number. It goes to the right end. Then it goes back to the left and does what you do on paper: 1 plus 1 is 0, carry 1.

<figure>
<img src="../figures/fig12-2.svg" width="680" alt="Left, the state diagram of a machine that adds 1 to a binary number. Right, its run on 1011: nine rows. The head goes to the right end, then back, turns two 1s into 0, and turns the 0 into 1. The result is 1100.">
<figcaption><b>Figure 12.2</b> The machine, and its run on 1011. The label "1 → 0, L" means: read 1, write 0, move left. The result is 1100: eleven plus one is twelve.</figcaption>
</figure>

As a text, the same machine looks like this. In the lab, you will write such texts.

```text
start  0 0 R  start
start  1 1 R  start
start  _ _ L  carry
carry  1 0 L  carry
carry  0 1 S  yes
carry  _ 1 S  yes

```

By the definition, there must be a rule for each state and each symbol. To keep the lists short, we agree: if a rule is missing, the machine goes to *no*.

A finite automaton always gives an answer. A Turing machine has a third possibility. It can run forever.

<div class="thm" id="thm-12-2" data-status="definition" data-uses="12.1">

**Definition 12.2 (accept, recognize, decide, compute).** A Turing machine **accepts** *w* if it stops in *yes*, and it **rejects** *w* if it stops in *no*. It **recognizes** the language of all words that it accepts. It **decides** this language if it also stops on every word. It **computes** a function *f* from words to words if for each input *w* it stops in *yes*, and then the tape contains exactly the word *f*(*w*), and otherwise blanks. A language is **decidable** if some Turing machine decides it, and **recognizable** if some Turing machine recognizes it.

</div>

So a machine that recognizes a language may answer "no" or never answer, if the word does not belong to it. Whoever waits cannot tell the difference between "never" and "not yet". Chapter 13 shows that this difference is real: some languages are recognizable, but not decidable.

### Check yourself

1. What does the machine of Figure 12.2 do with the empty word?
2. Where does the definition use that *Q* and Γ are finite?

<details><summary>Answers</summary>

1. The head sees a blank. So the machine moves left and goes to *carry*. There it sees a blank again and writes 1. The result is 1, as if the empty word were the number 0.
2. A machine must have a finite description, a list with |*Q* \ {*yes*, *no*}| × |Γ| rules. With infinitely many states, one could put every answer into the rules, and each language would be decidable.

</details>

## 12.2 Programming with a tape

By Theorem 10.6, the language of all $`a^nb^nc^n`$ is not context-free. For a Turing machine, it is no problem. In each round, the machine crosses off one *a*, one *b*, and one *c*. It writes X, Y, and Z instead, so that it can see later what was there.

```text
start  a X R  find-b
start  Y Y R  check
start  _ _ S  yes
find-b a a R  find-b
find-b Y Y R  find-b
find-b b Y R  find-c
find-c b b R  find-c
find-c Z Z R  find-c
find-c c Z L  back
back   a a L  back
back   b b L  back
back   Y Y L  back
back   Z Z L  back
back   X X R  start
check  Y Y R  check
check  Z Z R  check
check  _ _ S  yes

```

<figure>
<img src="../figures/fig12-3.svg" width="680" alt="The tape of the machine for a^n b^n c^n at the beginning of each round: aabbcc, XabYbcZ in the first round, then all crossed off.">
<figcaption><b>Figure 12.3</b> The tape for <i>aabbcc</i> at the beginning of each round, and at the end. The thick frame is the head.</figcaption>
</figure>

Why is this right? At the beginning of each round, the tape contains $`X^ia^{n-i}Y^ib^{n-i}Z^ic^{n-i}`$, if the input was $`a^nb^nc^n`$, and the head is on the cell after the last X. When no *a* is left, the state *check* makes sure that only Y and Z are left. If the input is a different word, some state finds a symbol for which it has no rule, for example an *a* after a *b*, or a *c* that is left over at the end.

This machine has 17 rules, and five states besides *yes* and *no*. For larger tasks, nobody wants to read such lists. So we describe machines in words: "go to the right end", "cross off", "compare the two parts". This is allowed as long as it is clear how to turn each phrase into rules. These building blocks are enough for nearly everything in this book:

- **Remember something finite.** Put it into the state. A machine that must remember one letter of {*a*, *b*} while it walks has two copies of the walking states.
- **Mark a cell.** Add symbols to the alphabet, such as *a* with a dot. The machine can come back to the mark later.
- **Several tracks.** A symbol can be a pair (*x*, *y*). So one cell can store two things, as if the tape had an upper and a lower half.
- **Use another machine.** The state *yes* of the first machine becomes the start state of the second one.
- **Make space.** To insert a cell, move everything on its right by one cell. While the machine walks, it remembers one symbol in its state.

What it cannot do is remember "the number of the cell where I was" in its state. There are infinitely many cells, but only finitely many states. It must use marks.

### Check yourself

1. How does the machine above reject *aabbc*?
2. Describe a machine in words that decides whether the input has the form *w*#*w*, where *w* is a word over {*a*, *b*}.

<details><summary>Answers</summary>

1. The first round is fine: *XaYbZ*. In the second round, it marks the second *a* and the second *b*. In *find-c*, it passes the Z and finds a blank. There is no rule, so it goes to *no*.
2. Remember the first letter that is not crossed off in the state, and cross it off. Go right, pass the sign #, and pass all crossed cells behind it. The next cell must contain the same letter. Cross it off, go back, and repeat. If no letter is left before #, check that none is left behind it. If something is missing or different, or if there is not exactly one #, reject.

</details>

## 12.3 More tapes

The machine for $`a^nb^nc^n`$ walks a lot. How many steps does it need? In each round, it goes over 2*n* cells and back. The exact number is 4*n*² + 3*n* + 1 for *n* ≥ 1 (question 2).

With *two* tapes, the task is much easier. Let each tape have its own head. In each step, the machine sees one symbol on each tape, and it can write on both and move both heads. It copies the *a* to the second tape, goes back on the second tape while it reads the *b*, and goes forward again while it reads the *c*.

**Table 12.1** The number of steps for $`a^nb^nc^n`$, counted by a program.

| *n* | one tape | two tapes |
|---|---|---|
| 1 | 8 | 6 |
| 10 | 431 | 33 |
| 100 | 40,301 | 303 |

Is the machine with two tapes stronger? It is faster. But it cannot solve more problems.

<div class="thm" id="thm-12-3" data-status="definition" data-uses="12.1 12.2">

**Definition 12.3 (several tapes).** A Turing machine with *k* ≥ 1 tapes has one head for each tape. A rule depends on the state and on the *k* symbols under the heads. It gives the new state, *k* new symbols, and *k* directions. At the beginning, the input is on the first tape, and all other tapes are blank. All other terms are as before. If the machine computes a function, the result is on the first tape.

</div>

<div class="thm" id="thm-12-4" data-status="proved" data-uses="12.3">

**Theorem 12.4 (one tape is enough).** For each machine *M* with *k* tapes there is a machine *M'* with one tape that stops for exactly the same words and gives the same answers. There is a constant *c* that depends only on *M* such that: if *M* stops after *T* steps for a word with *n* characters, then *M'* stops after at most *c* × (*n* + *T* + 1)² steps.

</div>
<div class="proof">

*Idea.* One cell stores one symbol of each tape. The heads become marks. For each step, walk over everything once.

1. *The tape.* Besides the symbols of *M*, the machine *M'* uses new symbols. Each of them consists of *k* symbols of *M* and *k* marks "a head is here", which are on or off. These are finitely many: $`(2|Γ|)^k`$. We call a cell with a new symbol *used*. The used cells are always next to each other, without a gap. Cell number *i* of the tape stores what is in the cells number *i* of all *k* tapes.
2. *Preparation.* *M'* goes over the input once and replaces each character *a* by (*a*, \_, ..., \_). In the first cell, it also sets all marks. (If the input is empty, it writes the symbol with *k* blanks and all marks.)
3. *One step of M, first walk.* *M'* goes from the right end of the used cells to the left end. When it finds a mark, it remembers the symbol there in its state. There are only finitely many possibilities for *k* symbols. At the left end, it knows all *k* symbols and the state of *M*, so it knows the rule.
4. *Second walk.* *M'* goes back to the right end. When it finds the mark of a tape that it has not treated yet, it writes the new symbol of this tape, takes the mark away, goes to the neighbor cell in the direction of the rule, sets the mark there, and comes back. (For S, the mark stays.) If the neighbor cell was not used, it first writes the symbol with *k* blanks. It remembers in its state which tapes are done.
5. If *M* stops, *M'* stops with the same answer. (If a result is wanted, *M'* first goes over the tape once more and replaces each new symbol by the symbol of the first tape.)
6. *Time.* In *T* steps, no head of *M* goes farther than *T* cells from its first place. So there are at most *n* + 2*T* + 1 used cells. Each walk needs at most as many steps as there are used cells, and a few more: at most 2 for each tape, and 2 at the ends. The number of walks is at most 2*T* + 2. So the total is at most a constant times (*n* + *T* + 1)².

</div>

<figure>
<img src="../figures/fig12-4.svg" width="680" alt="Above, two tapes: aabbcc with the head on the second b, and AA with the head on the first A. Below, one tape: each cell contains one symbol of each tape, and a mark where a head is.">
<figcaption><b>Figure 12.4</b> Two tapes, and how one tape stores them. Here the machine has just compared the first <i>b</i> and will compare the second one.</figcaption>
</figure>

If *M* reads its whole input, then *T* ≥ *n*, and the bound says: from *T* to about *T*². For most of this book, this is a small price, because the square of a polynomial is a polynomial. So we may use as many tapes as we like. Must it be so expensive? For one tape, yes: there are languages for which two tapes need about *n* steps and one tape needs about *n*² (question 8).

### Check yourself

1. Why does *M'* not simply store the places of the heads in its state?
2. The marks move while *M'* walks to the right. How does it avoid treating the same mark twice?

<details><summary>Answers</summary>

1. The places can be any numbers, and there are only finitely many states.
2. It remembers for each tape whether it is done. If a mark moves to the right, *M'* meets it again, but this tape is already done.

</details>

## 12.4 Machines that guess

We can give a Turing machine the power to guess, as in Chapters 5 and 10.

<div class="thm" id="thm-12-5" data-status="definition" data-uses="12.2 12.3">

**Definition 12.5 (nondeterministic Turing machine).** In a **nondeterministic** Turing machine, there may be several rules for the same state and the same symbols, or none. A **run** uses one of the possible rules in each step. If there is none, it stops as in *no*, and this does not count as a step. The machine **accepts** *w* if *some* run stops in *yes*. It **recognizes** the language of the words that it accepts. It **decides** this language if, in addition, *every* run on *every* word stops.

</div>

For finite automata, guessing adds nothing new. For pushdown automata, it does (Section 11.6). Here it is again as with finite automata.

<div class="thm" id="thm-12-6" data-status="proved" data-uses="12.3 12.4 12.5">

**Theorem 12.6 (guessing can be replaced by searching).** Let *N* be a nondeterministic Turing machine with at most *b* ≥ 2 rules for each case. There is a deterministic machine *D* that recognizes the same language. If all runs of *N* on *w* stop, then *D* stops on *w*, too. If they all stop after at most *t* ≥ 1 steps, then *D* tries out fewer than 2$`b^t`$ lists of choices.

</div>
<div class="proof">

*Idea.* A run is fixed by the list of its choices. Try all lists, short ones first.

1. Number the possible rules in each case: 1, 2, ..., up to at most *b*. A list of *m* numbers from 1 to *b* describes the first *m* steps of a run. If a number does not exist in some case, or if the run stops before the list is finished, we say that the list *ends early*. If the whole list was carried out and there is no rule for the last situation, this counts as *no*.
2. *The machine D.* It has the tapes of *N* and two more: one keeps the input, and one contains the current list. For *m* = 1, 2, 3, ..., it goes through all $`b^m`$ lists with length *m*. For each list, it cleans the tapes of *N*, copies the input, and follows the list. (To find everything that must be cleaned, *D* writes a second kind of blank wherever *N* writes a blank. So the visited cells of each tape have no gap.) If this run comes to *yes*, *D* stops in *yes*. If all lists of the same length *m* end early or come to *no*, *D* stops in *no*.
3. *It says yes only when it should.* If *D* stops in *yes*, it has found a run of *N* that accepts.
4. *It finds each accepting run.* Suppose that *N* has an accepting run with *m* steps, *m* ≥ 1. (Because *start* is not *yes*, each accepting run has a step.) For each smaller length, the beginning of this run is a list that does not end early and does not come to *no*. So *D* does not stop in *no* before. Each list needs only finitely many steps. So *D* comes to the length *m* and stops in *yes*, there or before.
5. *It stops if all runs stop.* Suppose that all runs of *N* on *w* stop, but *D* does not. Then for each *m*, there is a run with at least *m* steps. Look at the tree of all runs. Its root is the first situation, and below each situation, there are the at most *b* next ones. The tree has infinitely many nodes. So below at least one of the at most *b* children of the root, there are infinitely many. Go there. Again, below one of its children there are infinitely many, and so on. In this way, we get a run that never stops. This contradicts the assumption.
6. *The number of lists.* If all runs stop after at most *t* steps, *D* stops at the latest at the length *t*. It has tried at most $`b + b^2 + \ldots + b^t`$ lists. For *b* ≥ 2, this is less than 2$`b^t`$. (The sum of the smaller powers is less than the last one, by the formula for such sums.)
7. By Theorem 12.4, one can replace the several tapes by one.

</div>

<figure>
<img src="../figures/fig12-5.svg" width="680" alt="A tree of runs with two choices at each step. The choice words are tried in the order 1, 2, 11, 12, 21, 22, 111 and so on. The run 212 ends in yes. The run that always chooses 1 never ends.">
<figcaption><b>Figure 12.5</b> The tree of the runs. The numbers in the circles show the order of the search. Numbers 9 and 10, the lists 121 and 122, are missing, because the run 12 has already stopped. The list 212 leads to <i>yes</i>.</figcaption>
</figure>

There is a mistake that one likes to make here: follow the first choice as far as possible, and then go back and try the next one. In Figure 12.5, this search would go down on the left side forever, and it would never find the run 212.

So guessing makes no new language recognizable. But look at the price: from *t* steps to about $`b^t`$ runs. For *b* = 2 and *t* = 100, there is no hope. Is there always a way whose time is only a polynomial in *t*? No one knows. This is the question of P and NP, and Chapter 20 is about it.

### Check yourself

1. Why does *D* need a tape that keeps the input?
2. Does *D* always stop if *N* accepts *w*? And if it does not?

<details><summary>Answers</summary>

1. Each new run begins with the same input, and the run before may have overwritten it.
2. If *N* accepts, *D* stops in *yes* by step 4. If *N* does not accept, *D* stops only if all runs of *N* stop. Otherwise it runs forever. So it recognizes the language, but perhaps it does not decide it.

</details>

## 12.5 A real computer

A real computer does not walk along a tape. It has registers and a memory with addresses, and it can add numbers in one instruction. We now define a simple machine of this kind. The only thing in which it is stronger than a real one: its numbers can be as large as you like, and its memory has no end.

<div class="thm" id="thm-12-7" data-status="definition" data-uses="">

**Definition 12.7 (RAM).** A **RAM program** (for *random access machine*) is a finite list of numbered instructions. It uses finitely many registers and the memory cells *M*[0], *M*[1], *M*[2], ... Each of them contains a whole number ≥ 0, at first 0. The instructions are, for registers *X*, *Y*, *Z*, a constant *c* ≥ 0, and a line *l*:

*X* = *c*; *X* = *Y*; *X* = *Y* + *Z*; *X* = *Y* − *Z* (or 0, if this would be negative); *X* = *M*[*Y*]; *M*[*X*] = *Y*; *if X = 0 go to l*; *stop with yes*; *stop with no*.

Each *l* is a line of the program, and the last instruction is a stop.

The input is a word *w* with *n* characters. The characters have the numbers 1, 2, 3, ... At the beginning, a register *N* contains *n*, and *M*[1], ..., *M*[*n*] contain the numbers of the characters of *w*.

</div>

You can see that the C programs of this book are not far away. A `while` loop is a test and a jump. An array is a part of the memory. A function call puts registers and a line number into a part of the memory that is used as a stack.

<div class="thm" id="thm-12-8" data-status="proved" data-uses="12.4 12.7">

**Theorem 12.8 (RAM programs and Turing machines).** For every RAM program there is a Turing machine that stops for the same words and gives the same answers. And for every Turing machine there is such a RAM program.

</div>
<div class="proof">

*Idea.* Write the memory as a list of pairs "address:value". Something new is added at the right end. When searching from the right, one finds the newest value first.

1. *From RAM to Turing machine.* We use several tapes: one for the input, one for the memory, one for each register, and a few for calculations. All numbers are written in binary, without zeros at the left end. The line of the program is in the state.
2. The memory tape contains a list #*a*:*v*#*a*:*v*#...#, where *a* is an address and *v* is a value. An address that is not in the list has the value 0. In the preparation, the machine goes over the input and writes 1:$`v_1`$#2:$`v_2`$#... It has a counter on a work tape, to which it adds 1 for each character. At the end, this counter is *n*, and it is copied to the tape of the register *N*.
3. *X* = *c* and *X* = *Y*: write or copy to the tape of *X*. *X* = *Y* + *Z* and *X* = *Y* − *Z*: calculate from right to left with a carry, as on paper. If the subtraction needs a carry at the left end, the result is 0. Then remove the zeros at the left end. (Otherwise 100 − 011 would give 001, and step 5 would not find the address 1.) *if X = 0 go to l*: look whether the tape of *X* contains a 1.
4. *M*[*X*] = *Y*: go to the right end of the memory tape and add the pair with the address *X* and the value *Y*. Old pairs with the same address stay.
5. *X* = *M*[*Y*]: go to the right end of the memory tape. Go from pair to pair to the left, and compare each address with the tape of *Y*. At the first pair with the same address, copy its value to *X*. This is the newest one, so it is the right one. If there is none, *X* becomes 0.
6. By induction on the number of instructions, the tapes always store the registers and the memory of the RAM. So the machine stops with the same answer, or both never stop. By Theorem 12.4, one tape is enough.
7. *From Turing machine to RAM.* Let the machine have one tape. The blank gets the number 0, and the other symbols of Γ get numbers from 1 on, first those of Σ. We number the cells of the tape: the first character of the input is in cell 0, and cells on the left have negative numbers. A register *H* contains the distance of the head from cell 0. A register *P* contains 0 if the head is on cell *H* ≥ 0, and 1 if it is on cell −*H* < 0. The symbol of this cell is in *M*[2*H* + *P*]. So all cells have different addresses.
8. *Preparation.* For *i* = *n*, *n* − 1, ..., 1: read *X* = *M*[*i*], set *M*[*i*] to 0, and then set *M*[2*i* − 2] to *X*. Nothing that is still needed is overwritten, because 2*i* − 2 ≥ *i* for *i* ≥ 2, and for *i* = 1 nothing else is left. And no written symbol is set to 0 later, because at the time of *i*, all written addresses are at least 2(*i* + 1) − 2 = 2*i* > *i*.
9. *The steps.* For each state *q*, the program has a block of lines. It calculates *H* + *H* + *P*, reads the symbol *s*, and compares it with each number of a symbol. (*s* = *c* if both *s* − *c* and *c* − *s* are 0.) For each case, there are lines that write the new symbol, change *H* and *P*, and jump to the block of the next state. (To jump always, test a register that is always 0.) To move right: if *P* = 0, add 1 to *H*. If *P* = 1, subtract 1 from *H*, and if *H* is 0 now, set *P* = 0. To move left: if *P* = 1, add 1 to *H*. If *P* = 0 and *H* = 0, set *H* = 1 and *P* = 1. If *P* = 0 and *H* > 0, subtract 1 from *H*. The blocks for *yes* and *no* stop the program.

</div>

<figure>
<img src="../figures/fig12-6.svg" width="680" alt="The memory of a computer as a list on a tape: 5:7; 2:40; 5:8; 9:1;. To read address 5, the machine searches from the right and finds 5:8 first.">
<figcaption><b>Figure 12.6</b> The memory as a list on a tape, in binary. To read <i>M</i>[5], the machine searches for 101 from the right. It finds the value 8 and never sees the old value 7.</figcaption>
</figure>

What about the time? In each instruction, the length of the longest number grows by at most one digit. So the numbers do not get too long, and the Turing machine needs only a polynomial number of steps. In Chapter 19, we will count exactly. For now, only this is important: what a RAM can compute, a Turing machine can compute.

### Check yourself

1. The list on the memory tape contains old pairs that are never used again. Why do we not delete them?
2. Where does the proof use that the registers are only finitely many?

<details><summary>Answers</summary>

1. We could, but the proof would become longer, and it would not become better. We need no more than a correct machine. Its tape has no end.
2. In step 1. Each register has its own tape, and a machine has a fixed number of tapes.

</details>

## 12.6 How little is enough?

We have made the machine stronger, and nothing changed. Now let us make it weaker. When does it lose its power?

With one stack, there are things that a machine cannot do (Theorem 10.6). With *two* stacks, it can do everything. The proofs of this section are classical. Versions of them are in textbooks such as [13] and [15], and the idea with the prime numbers is due to Marvin Minsky [4].

<div class="thm" id="thm-12-9" data-status="proved" data-uses="12.2 10.1">

**Theorem 12.9 (two stacks).** For each Turing machine *M* with one tape there is a deterministic machine with a finite control and two stacks that reads its input once, like a pushdown automaton with an end sign, and gives the same answers.

</div>
<div class="proof">

*Idea.* Cut the tape at the head. What is on the left is one stack, and what is on the right is the other one.

1. The left stack contains the symbols left of the head, with the nearest one on top. The right stack contains the symbol under the head on top, and below it the symbols on its right. At the bottom of each stack, there is a special sign. When the machine finds it, it acts as if a blank were there, and it leaves the sign in place. So both stacks are always finite, but they stand for a tape without an end.
2. *Beginning.* The machine puts the input on the left stack, character by character. At the end sign, it takes all characters from the left stack and puts them on the right one. Now the first character of the input is on top of the right stack.
3. *A step.* The machine takes the symbol *s* from the right stack and finds the rule *q*, *s* → *t*, *r*, *D* of *M*. If the head stays, it puts *r* on the right stack. If the head moves to the right, it puts *r* on the left stack. If it moves to the left, it puts *r* on the right stack, takes a symbol from the left stack, and puts it on the right one.
4. After each step, the stacks again describe the tape as in step 1. So by induction, the machine does the same as *M*. When *M* stops, it stops with the same answer.

</div>

Can we go on? A stack is a list of symbols. But a list of digits is a number. Let the blank be the digit 0, and give the other symbols of Γ the digits 1, 2, ..., *b* − 1, where *b* = |Γ|. Then a stack is a number in base *b*, with the top symbol as its last digit. The endless blanks below are leading zeros, and these change nothing.

<figure>
<img src="../figures/fig12-7.svg" width="680" alt="The tape 1 0 1 1 with the head on the third cell. The part left of the head is the first stack, the rest is the second stack, with the head's symbol on top. With digits 0 for blank, 1 for 0, and 2 for 1, in base 3, the stacks are the numbers 7 and 8.">
<figcaption><b>Figure 12.7</b> A tape, its two stacks, and two numbers. Here _ is the digit 0, the symbol 0 is the digit 1, and the symbol 1 is the digit 2, in base 3.</figcaption>
</figure>

To put a symbol with the digit *d* on the stack means: multiply by *b* and add *d*. To take a symbol means: divide by *b*, and the remainder is the symbol. And for this, one needs almost nothing.

<div class="thm" id="thm-12-10" data-status="proved" data-uses="12.2 12.9">

**Theorem 12.10 (two counters).** A *counter program* has a fixed number of counters, which contain whole numbers ≥ 0. Its instructions are: "add 1 to a counter, and go to line *l*"; "if a counter is 0, go to line *l*, otherwise subtract 1 and go to line *l'*"; and the two stops *yes* and *no*.

For each Turing machine *M* with one tape there is a counter program with only two counters such that for every input *w*: if the program begins with $`3^{R(w)}`$ in the first counter and 0 in the second one, it stops with *yes*, stops with *no*, or runs forever, just as *M* does on *w*. Here *R*(*w*) is the number whose digits in base *b* = |Γ| are the characters of *w*, with the first character as the last digit.

</div>
<div class="proof">

*Idea.* First two stacks become two numbers *L* and *R*, with a third counter as a helper. Then the three numbers become one number, $`2^L3^R5^C`$.

1. *Two numbers.* Let *L* be the number for the symbols on the left of the head, where the nearest one is the last digit. Let *R* be the number for the symbol under the head, which is the last digit, and those on its right. At the beginning, *L* = 0 and *R* = *R*(*w*).
2. *A step of M.* Divide *R* by *b*. The remainder is the digit of the symbol *s* under the head, and it is remembered in the line of the program. Let *q*, *s* → *t*, *r*, *D* be the rule. If the head stays: multiply *R* by *b* and add the digit of *r*. If it moves to the right: do this with *L* instead. If it moves to the left: do it with *R*, then divide *L* by *b*, multiply *R* by *b*, and add the remainder. This is what the proof of Theorem 12.9 does with stacks.
3. *Three counters.* We store *L*, *R*, and a helper *C*, which is 0 between two operations. To multiply *L* by *b*: as long as *L* is not 0, subtract 1 from *L*, and then add 1 to *C* *b* times. Then move *C* back to *L* in the same way, one by one. To add a digit *d*, add 1 *d* times. To divide *L* by *b*: subtract 1 from *L* *b* times, and then add 1 to *C*. Repeat this. At some time, *L* is 0 after only *r* < *b* of the *b* subtractions. Then *r* is the remainder, and the program knows it, because it depends on the line where it is. *C* is the result. Move it back to *L*.
4. *Two counters.* We store $`N = 2^L 3^R 5^C`$ in the first counter. The second one is 0 between two operations. We must replace the two kinds of instructions. "Add 1 to *L*" means: multiply *N* by 2. This works as in step 3, now with the second counter as the helper. For *R* and *C*, multiply by 3 and by 5.
5. "If *L* is 0, go to *l*, otherwise subtract 1 and go to *l'*": divide *N* by 2 as in step 3. If the remainder is 0, *N*/2 is the new number: go to *l'*. If it is 1, then *L* = 0. Bring *N* back to its old value: multiply the result by 2 and add the remainder. Then go to *l*. For *R* and *C*, use 3 and 5.
6. *Why does the remainder show whether the counter is 0?* If *L* > 0, then *N* is divisible by 2. If *L* = 0, then $`N = 3^R5^C`$ is a product of odd numbers, so it is odd. For 3: the remainders of 2 and 5 are 2 and 2. A product of two numbers with remainders 1 or 2 has again a remainder 1 or 2, because 1 × 1 = 1, 1 × 2 = 2, and 2 × 2 = 4 = 3 + 1. So $`2^L5^C`$ is not divisible by 3. For 5: the product of any two of the numbers 1, 2, 3, 4 is 1, 2, 3, 4, 6, 8, 9, 12, or 16. None of these is divisible by 5. So $`2^L3^R`$ is not, either.
7. At the beginning, *L* = 0, *R* = *R*(*w*), and *C* = 0, so *N* = $`3^{R(w)}`$. By induction, the counters always describe the tape of *M* between two simulated steps. Each simulated step takes only finitely many instructions. So the program stops exactly if *M* stops, with the same answer.

</div>

**Table 12.2** One number for three counters. The counters are 3, 1, and 2 at the beginning.

| instruction | *L*, *R*, *C* | *N* |
|---|---|---|
| (begin) | 3, 1, 2 | 8 × 3 × 25 = 600 |
| add 1 to *R* | 3, 2, 2 | 600 × 3 = 1,800 |
| subtract 1 from *L* | 2, 2, 2 | 1,800 / 2 = 900 |
| subtract 1 from *C* | 2, 2, 1 | 900 / 5 = 180 |

This is no way to build a computer. For a tape with 10 symbols in base 3, *R* can be more than 50,000, and *N* is then a number with more than 20,000 digits. The program counts up to it one by one. But the theorem says something about the *limits* of programs. A question such as "does this little program with two counters ever stop?" is as hard as the same question for every program in the world. We will use such translations in Chapter 14.

One detail is important. The input must be given in the form $`3^{R(w)}`$. A program with two counters that begins with the plain number *n* in the first counter cannot even calculate $`2^n`$. Rich Schroeppel proved this in the early 1970s [8]. (We do not prove it here.)

With *one* counter, the power is gone. A counter is a stack with only one kind of symbol, so the machine is a pushdown automaton, and a program can decide whether it stops (question 9).

### Check yourself

1. In Figure 12.7, the machine writes 0 and moves right. What are *L* and *R* afterward?
2. In the proof of Theorem 12.9, what happens if the head goes left from the first cell of the input? Why is this right?

<details><summary>Answers</summary>

1. *R* = 8 becomes 8 / 3 = 2, remainder 2. *L* becomes 7 × 3 + 1 = 22. The tape is 1 0 0 1 with the head on the last 1. Check: *L* has the digits 2, 1, 1, and 2 × 9 + 1 × 3 + 1 = 22.
2. The left stack is empty except for the bottom sign. So the machine puts a blank on the right stack. This is right, because all cells that the machine has never visited outside the input are blank. It need not store them.

</details>

## 12.7 The Church-Turing thesis

In 1936, there was no computer, but the question "what can be calculated by a fixed method?" was in the air. Several people gave definitions, and some of these looked completely different.

**Table 12.3** Definitions of computing from the 1930s and later. All of them give the same functions.

| who | what |
|---|---|
| Alonzo Church, 1936 [2] | functions that are defined by rules for replacing letters (the lambda calculus), and recursive functions |
| Alan Turing, 1936 [1] | machines with a tape |
| Emil Post, 1936 [3] | a worker who marks boxes in a row, by a fixed list of instructions |
| John Shepherdson and Howard Sturgis, 1963 [6] | programs with registers |
| your C programs | with a memory of unlimited size |

Turing showed in outline that his machines and Church's functions agree (in an appendix of [1]). We have proved it for several tapes and for RAM programs, for questions with the answer yes or no. For two counters, we have proved one direction. The other one is simple: each instruction for a counter is a few RAM instructions. For the other rows of the table, we only cite it.

> **The Church-Turing thesis.** Whatever can be computed by a fixed, step-by-step method can be computed by a Turing machine.

Why is this called a thesis, and not a theorem? A theorem needs exact terms on both sides. "Turing machine" is exact. "A fixed, step-by-step method" is not. It is an idea in our heads. So nobody can prove the thesis. But one could disprove it, by showing a method that everyone accepts and that no Turing machine can follow. In 90 years, no such method has been accepted.

What the thesis does *not* say:

- *It does not say that all machines are equally fast.* A quantum computer might be much faster than a Turing machine for some tasks. But it solves no problem that a Turing machine cannot solve at all. We prove this in Chapter 41.
- *It does not say that everything can be computed.* On the contrary: because all definitions agree, a proof that no Turing machine can do something is a proof about all of them.
- *It is about questions and answers.* A Turing machine gets a word and gives an answer. An operating system reacts to the world and shall never stop. One can describe each of its reactions by a Turing machine, but the definition needs more care.

A language or a system is called **Turing complete** if one can simulate every Turing machine in it, provided that it has enough memory. C is Turing complete in this sense, if one ignores that its pointers have a fixed size. Regular expressions are not, not even with the backreferences of Chapter 7: a program can try all ways to cut the finite word.

From now on, we use the thesis in one way only, as a shortcut. If we have a clear method, we say "there is a Turing machine for it", and we do not write down the rules. In each such place, you could write a RAM program and then use Theorem 12.8.

### Check yourself

1. Somebody shows you a new programming language that has only one kind of instruction. Can it be Turing complete?
2. Somebody claims to have a machine that decides whether any given C program stops. What does the thesis say?

<details><summary>Answers</summary>

1. Yes. Programs with two counters have only two kinds of instructions, and there are languages with one.
2. No Turing machine can do this (Chapter 13 proves it for Turing machines). If the machine works by a fixed method, this would contradict the thesis. It is much more likely that the claim is false.

</details>

## From idea to use

**The idea.** Turing's paper appeared in 1936 and 1937 [1]. It was not written to build a machine. It answered a question of logic: is there a method that decides for each statement of logic whether it can be proved? To show that there is none, he first had to say what a method is.

**The development.** In 1961, Marvin Minsky showed that a program with two counters is enough [4]. In the 1960s, people began to ask not only *whether*, but *how fast*. Juris Hartmanis and Richard Stearns measured time with Turing machines with several tapes in 1965. Their paper also shows that one tape can do the work with the square of the time [5]. Frederick Hennie and Stearns proved in 1966 that *two* tapes can replace any number of tapes with a much smaller loss: from *T* to about *T* log *T* [7]. Stephen Cook and Robert Reckhow gave exact definitions for RAM programs and their time in 1973 [9].

**Turing completeness by accident.** In 2021, a program that attacked iPhones hid a small computer in a picture. The format for the picture has no programming language, only operations that combine parts of an image. But the program that reads this format had an error (a number became too large), and this allowed the operations to read and write memory outside the picture. With over 70,000 of these operations, the attackers built registers and a circuit for adding and comparing, and they ran their code on it. Google's Project Zero, which took the attack apart, wrote that it was among the most technically sophisticated ones that they had seen [10]. (The memory of this machine is limited, so strictly speaking, it is a very large finite one.) For security, the lesson is: a rich input format together with one error in the memory can become a programming language.

**Turing completeness avoided.** Some systems give up power in order to get guarantees. The Linux kernel can run small programs from users, in a language called eBPF. Before a program is loaded, a checker follows its paths, and it gives up after 1 million instructions [11]. A program that the checker cannot understand is refused, even if it is harmless. The system Ethereum goes another way. Its programs may contain any loop, but each step costs a fee, called gas, and a program stops when its gas is used up. The documentation names infinite loops as a reason [12]. You will see in Chapter 14 why there is no perfect checker.

**What is not used.** We know of nobody who computes with Turing machines in practice. They are a tool for proofs. A machine that is so simple makes it easier to say "whatever it does, it does it in such small steps". Some of the most important proofs in later chapters depend on this.

## Summary

- A Turing machine has a finite control and a tape without an end. In each step, it changes one cell and moves by at most one cell.
- It can stop with *yes*, stop with *no*, or run forever. *Decide* means: always stop. *Recognize* means: stop in *yes* exactly for the words of the language.
- Several tapes can be stored on one. The time grows at most to about its square.
- Guessing can be replaced by a search through all lists of choices, short ones first. The search may take exponential time.
- RAM programs and Turing machines can compute the same.
- Two stacks are enough. Even two counters are enough, if the input is given in the right form.
- The Church-Turing thesis says that Turing machines can do everything that a fixed method can do. It cannot be proved, but there is much evidence for it.

This chapter leaves out Post's own systems of rules, cellular automata such as the Game of Life, and the smallest possible universal machines. The lambda calculus and recursive functions have their own chapter later.

## Lab 12: Four machines and a compiler

**Goal.** Run Turing machines, program them, and translate machines into weaker ones. **Time:** about 5 hours. You can stop after Part 3 and still have a complete exercise. **Files:** [lab-12.zip](https://leorium.com/toc/downloads/lab-12.zip). Unpack it, and open a terminal in its folder.

```bash
sh run.sh
```

**Part 1. Predictions (10 minutes).** Fill in `predict.h`.

**Part 2. A simulator (60 minutes).** Write `run`. The tape has no end in either direction. A machine in the test walks 300,000 cells to the left. So your array must grow, or it must be large enough.

**Part 3. Two machines (45 minutes).** Write the rules for a machine that adds 1, and for a machine that decides $`a^nb^nc^n`$. Try to do it without looking at the text above.

**Part 4. Two tapes on one tape (90 minutes).** Write `one_tape`. It simulates any machine with two tapes, but it may use only one tape, with the functions `look`, `put`, and `go`. A cell can store a number up to 65,535. That is enough for two symbols and two marks. The rule is important: do not store positions in variables. The test counts the moves of the head.

**Part 5. From three counters to two (90 minutes).** Write `two_counters`. It reads a program for three counters and *writes* a program for two, as in steps 4 to 6 of the proof of Theorem 12.10. So this is a small compiler. The test runs both programs and compares the results.

**Questions to answer afterward.** (a) In Part 4, a palindrome with 201 characters needs about 248,000 moves. How many would you expect for 402 characters? (b) Your compiler in Part 5 translates a program with 6 instructions into one with about how many? And how does the *time* grow? (c) Where does your function `one_tape` have a finite memory, and where would it be cheating?

<details><summary>Solution and answers (open after trying)</summary>

```c
void run(const Machine *m, const char *w, long limit, Result *r) {
    long size = 1000 + 2 * (long)strlen(w), head = size / 2, first, last;
    char *tape = malloc((size_t)size);
    memset(tape, '_', (size_t)size);
    memcpy(tape + head, w, strlen(w));
    int q = START;
    long steps = 0;
    while (q != YES && q != NO && steps < limit) {
        const Rule *a = &m->rule[q][(int)tape[head]];
        tape[head] = a->write;
        head += a->move;
        q = a->next;
        steps++;
        if (head < 0 || head == size) {             /* the tape is too short: a new one, with the old one in the middle */
            char *longer = malloc((size_t)(3 * size));
            memset(longer, '_', (size_t)(3 * size));
            memcpy(longer + size, tape, (size_t)size);
            free(tape);
            tape = longer; head += size; size *= 3;
        }
    }
    for (first = 0; first < size && tape[first] == '_'; ) first++;
    for (last = size; last > first && tape[last - 1] == '_'; ) last--;
    r->answer = q == YES ? 1 : q == NO ? 0 : -1;
    r->steps = steps;
    memcpy(r->out, tape + first, (size_t)(last - first));
    r->out[last - first] = '\0';
    free(tape);
}
```

```c
const char *const ADD_ONE =
    "# go to the right end                \n"
    "start  0 0 R  start                  \n"
    "start  1 1 R  start                  \n"
    "start  _ _ L  carry                  \n"
    "# from there to the left: 1 becomes 0\n"
    "carry  1 0 L  carry                  \n"
    "carry  0 1 S  yes                    \n"
    "carry  _ 1 S  yes                    \n";

const char *const ABC =
    "# mark one a with X, one b with Y, one c with Z, and go back\n"
    "start  a X R  find-b \n"
    "start  Y Y R  check  \n"
    "start  _ _ S  yes    \n"
    "find-b a a R  find-b \n"
    "find-b Y Y R  find-b \n"
    "find-b b Y R  find-c \n"
    "find-c b b R  find-c \n"
    "find-c Z Z R  find-c \n"
    "find-c c Z L  back   \n"
    "back   a a L  back   \n"
    "back   b b L  back   \n"
    "back   Y Y L  back   \n"
    "back   Z Z L  back   \n"
    "back   X X R  start  \n"
    "# no a is left: is anything else left?\n"
    "check  Y Y R  check  \n"
    "check  Z Z R  check  \n"
    "check  _ _ S  yes    \n";
```

```c
/* One cell stores a symbol of tape 0, a symbol of tape 1, and for each tape a bit: is its head here? */
enum { HEAD = 1 << 14 };                            /* HEAD for tape 0, 2 * HEAD for tape 1 */
#define PAIR(a, b) ((a) + 128 * (b))
static int symbol(int cell, int k) { return k == 0 ? cell % 128 : cell / 128 % 128; }

int one_tape(const Machine2 *m, Tape *t) {
    int q = START;
    const int a = look(t) ? look(t) : '_';
    put(t, PAIR(a, '_') + 3 * HEAD);                /* both heads are on the first cell */
    for (go(t, 1); look(t); go(t, 1)) put(t, PAIR(look(t), '_'));
    for (;;) {
        /* the head is on the first unused cell on the right. Go to the left end, and find out what the two heads see */
        int see[2] = { 0, 0 };
        for (go(t, -1); look(t); go(t, -1))
            for (int k = 0; k < 2; k++) if (look(t) & HEAD << k) see[k] = symbol(look(t), k);
        const Rule2 *r = &m->rule[q][see[0]][see[1]];
        /* go back to the right end. On the way, write the new symbols and move the marks */
        int done[2] = { 0, 0 };
        for (go(t, 1); look(t); go(t, 1))
            for (int k = 0; k < 2; k++) {
                const int c = look(t);
                if (done[k] || !(c & HEAD << k)) continue;
                done[k] = 1;
                put(t, (k == 0 ? PAIR(r->write[0], symbol(c, 1)) : PAIR(symbol(c, 0), r->write[1])) + (c & (HEAD << (1 - k))));
                if (r->move[k]) go(t, r->move[k]);
                put(t, (look(t) ? look(t) : PAIR('_', '_')) | HEAD << k);
                if (r->move[k]) go(t, -r->move[k]);
            }
        q = r->next;
        if (q == YES || q == NO) return q == YES;
    }
}
```

```c
void two_counters(const Program *p, Program *out) {
    static const int prime[3] = { 2, 3, 5 };
    int start[MAXI], n = p->n;                      /* the new instructions 0 ... p->n - 1 are only jumps to the real work */
    out->n = 0;
    /* a jump is a SUB from counter 1. It is always 0 between two old instructions */
    for (int k = 0; k < p->n; k++) {
        const Instruction *o = &p->i[k];
        const int f = o->op == STOP ? 1 : prime[o->counter];
        start[k] = n;
        if (o->op == STOP) out->i[n++] = (Instruction){ STOP, 0, 0, 0 };
        else if (o->op == ADD) {                    /* counter 0 times f */
            const int s = n, back = s + 1 + f;
            out->i[n++] = (Instruction){ SUB, 0, s + 1, back };             /* for each 1 in counter 0 ... */
            for (int j = 0; j < f; j++) { out->i[n] = (Instruction){ ADD, 1, j == f - 1 ? s : n + 1, 0 }; n++; }   /* ... f times 1 into counter 1 */
            out->i[n++] = (Instruction){ SUB, 1, back + 1, o->next };       /* move all back */
            out->i[n++] = (Instruction){ ADD, 0, back, 0 };
        } else {                                    /* counter 0 divided by f, if there is no remainder */
            const int s = n, plus = s + f, good = plus + 1, repair = good + 2;
            for (int j = 0; j < f; j++) { out->i[n] = (Instruction){ SUB, 0, n + 1, j == 0 ? good : repair + 1 + f - j }; n++; }     /* take f at once. If only j were left, there is a remainder */
            out->i[n++] = (Instruction){ ADD, 1, s, 0 };
            out->i[n++] = (Instruction){ SUB, 1, good + 1, o->next };       /* counter 1 is the result: move it back */
            out->i[n++] = (Instruction){ ADD, 0, good, 0 };
            out->i[n++] = (Instruction){ SUB, 1, repair + 1, o->zero };     /* the old value was f * (counter 1) + j. First f for each 1 ... */
            for (int j = 0; j < f; j++) { out->i[n] = (Instruction){ ADD, 0, j == f - 1 ? repair : n + 1, 0 }; n++; }            /* ... and those who enter in the middle add j */
        }
    }
    for (int k = 0; k < p->n; k++) out->i[k] = (Instruction){ SUB, 1, start[k], start[k] };
    out->n = n;
}
```

The predictions are 8, 1024, 600, and 1.

(a) About four times as many, because the number of steps doubles and the length of each walk doubles, too. (b) In our solution, each instruction becomes at most 14 instructions (for *C*, where the factor is 5), and one more for the jump. So the length grows only by a constant factor. But the time explodes: one step of the old program takes a small multiple of *N* steps, and this is exponential in the values of the counters. (c) The variables `q`, `see`, `done`, and `c` have only finitely many values, which do not depend on the length of the input. A variable for "the number of the cell with the mark", or an array with a copy of the tape, would be cheating.

</details>

## Quiz 12

Allow 90 minutes, on paper. Questions 4, 5, 6, and 11 are well-known exercises. Versions of them, and of question 2 in Section 12.2, are in the textbook [13]. The result of question 8 is due to Frederick Hennie [14].

1. Write down all situations of the machine in Figure 12.2 for the input 11.

2. Prove that the machine in Section 12.2 needs exactly 4*n*² + 3*n* + 1 steps for $`a^nb^nc^n`$ with *n* ≥ 1.

3. Give the rules of a machine that subtracts 1 from a binary number that is greater than 0. (It may leave zeros at the left end of the result.)

4. Suppose that the tape has an end on the left: there are only the cells 0, 1, 2, ..., and a machine that wants to go left from cell 0 stays there. For the empty input, the head begins on cell 0. Prove that these machines recognize every recognizable language.

5. A *queue machine* has a finite control and a queue instead of a tape. It can put a symbol at the back and take the symbol at the front. At the beginning, the input is in the queue. Prove that queue machines can recognize every recognizable language.

6. Prove: a Turing machine with one tape whose rules never contain the direction L recognizes a regular language.

7. *Find the mistake.* "To simulate a nondeterministic machine, follow the first possible choice in each step. If the run stops in *no*, go back to the last place with an open choice. The machine stops and says yes when some run says yes. So it recognizes the same language, and it needs no list of choices of growing length."

8. Prove that each machine with one tape that decides the palindromes over {0, 1} needs at least *c* × *m*² steps for some word with 3*m* characters, for some constant *c* > 0 and every large *m*. *Hint:* take the words $`x0^mx'`$, where *x* has *m* characters and *x'* is *x* backward. For each border between two cells in the middle part, write down the list of the states in which the head crosses it.

9. Prove that a program can decide for each counter program with only *one* counter, and each first value of the counter, whether it stops. *Hint:* Theorem 10.10.

10. Write a counter program with two counters that begins with (*n*, 0) and stops with (⌊*n*/2⌋, 0), and says *yes* exactly if *n* is even. How many instructions are carried out for *n* = 10?

11. A machine *M* with one tape never leaves the *n* cells of its input, for any input of length *n* ≥ 1. (a) How many different situations are possible for one input at most? (b) Show that a program can decide whether *M* accepts a given word.

12. *Find the mistake.* "A real computer has a finite memory. So it is a finite automaton. So the halting problem for real computers is decidable, and Turing machines are the wrong model for computer science."

<details><summary>Answers</summary>

1. We write the head as brackets: *start* [1]1, *start* 1[1], *start* 11[\_], *carry* 1[1], *carry* [1]0, *carry* [\_]00, *yes* [1]00. These are 6 steps.

2. Look at round number *i* + 1, which begins with the head on cell *i* (the first cell is cell 0). The machine marks the *a* in cell *i*, walks to the right, and marks the *c* in cell 2*n* + *i*. These are 2*n* + 1 steps, one for each cell from *i* to 2*n* + *i*. The last step moves left. Then it walks from cell 2*n* + *i* − 1 to the X in cell *i*: 2*n* steps, and the last of them moves right. So a round has 4*n* + 1 steps, and *n* rounds have 4*n*² + *n*. Now the head is on cell *n*, on the first Y. The machine passes 2*n* cells with Y and Z and sees a blank: 2*n* + 1 steps. The sum is 4*n*² + 3*n* + 1.

3. *start* 0 → 0, R, *start*; *start* 1 → 1, R, *start*; *start* \_ → \_, L, *borrow*; *borrow* 0 → 1, L, *borrow*; *borrow* 1 → 0, S, *yes*.

4. Fold the tape. Cell *i* ≥ 0 of the new tape has two tracks: the upper one stores the old cell *i*, and the lower one stores the old cell −*i* − 1. The state contains the information whether the old head is on the upper or the lower track. On the upper track, the directions are the same. On the lower one, L and R are exchanged. Cell 0 gets a mark, which the machine never deletes. If the head is on the upper track of the marked cell and the old machine goes left, the new one stays in this cell and changes to the lower track. In the same way, it changes from the lower to the upper track if the old machine goes right from cell −1. A cell without tracks that the machine enters for the first time is read as (*a*, \_) for its symbol *a*.

5. Let *M* be a Turing machine with one tape. The queue contains the used part of the tape, from left to right, with one marked symbol for the head, and a sign # behind the last cell. For one step of *M*, the queue goes around once: the machine takes each symbol from the front and puts it at the back. It always holds back one symbol in its state. So when it takes the marked symbol, it still has the left neighbor. It finds the rule of *M*, writes the new symbol, and puts the mark on this symbol, on its left neighbor, or on the symbol that comes next. If the next one is #, or if there is no left neighbor, it adds a blank cell with the mark. When # has gone from the front to the back, the round is finished. *Beginning:* the machine puts # at the back and takes the first symbol. If this is #, the input is empty, and it puts a marked blank and # into the queue. Otherwise, it puts the symbol back with the mark, and then moves all other symbols and # from the front to the back.

6. The head never comes back to a cell that it has left. What it writes can only be read again while it stays. Take the pair (state, symbol under the head). As long as the rules say S, the next pair depends only on this pair. There are at most |*Q*| × |Γ| pairs. So after at most so many steps, the machine moves right, or it stops, or it stays forever. So for each state *q* and each input symbol *a*, there is a fixed result: a state in which it enters the next cell, or *yes*, or *no*, or "forever". Build a DFA with the states of *M* and two more, "accepted" and "failed", which are never left again, and with these results as arrows. (*no* and "forever" lead to "failed".) After the input, the machine sees only blanks. From each state *q*, it then does something fixed: it comes to *yes* or it never does. Let *q* be accepting in the first case. So the language is regular.

7. If some run never stops, the search follows it forever. It never comes to the other choices, and one of these may lead to *yes*. In Figure 12.5, this happens on the left side. There is a second mistake: to go back, the machine must remember all open choices, and this is again a list that grows.

8. Let the machine have *q* states, and let it need at most *T* steps for each of the words $`x0^mx'`$. Look at *m* borders: the one on the right of each 0. For a word and a border, the *list* contains the states of the machine just after each step that crosses this border. Each step crosses at most one border. So the *m* lists of one word have together at most *T* entries, and one of them has at most *T*/*m* entries. There are at most $`(q+1)^{T/m}`$ lists with at most *T*/*m* entries (fill up with a new sign). Suppose that $`m(q+1)^{T/m} \lt 2^m`$. Then by the pigeonhole principle, there are two different words *x* and *y* with the same border number *j* and the same list. Now run the machine on $`x0^my'`$. On the left of the border, everything looks as in the run for *x*, and on the right as in the run for *y*. Each time the head crosses the border, it is in the same state as in both runs. So by induction on the crossings, the machine does the same on the left as for *x*, and on the right as for *y*. The run ends on the side that is given by the number of crossings, which is the same for both. There it says *yes*, as in both runs. But $`x0^my'`$ is not a palindrome. This is a contradiction. So $`m(q+1)^{T/m} \geq 2^m`$. This gives *T* ≥ *m*(*m* − log₂ *m*) / log₂(*q* + 1). For large *m*, log₂ *m* ≤ *m*/2. So *T* ≥ *c* × *m*² with *c* = 1 / (2 log₂(*q* + 1)).

9. The counter is a stack: a sign <span>$</span> at the bottom, and one symbol *A* for each 1. Adding puts an *A*. "If it is 0" means that <span>$</span> is on top: take it and put it back. Subtracting takes an *A*. For the first value *m*, add *m* + 1 states at the beginning that put <span>$</span> and *m* symbols *A*. The program is deterministic. So it stops if and only if the state for one of the two stops can be reached. By Theorem 10.10(a), a program can decide this.

10. Call the counters *X* and *Y*. Line 0: if *X* = 0 go to 3, otherwise subtract 1 and go to 1. Line 1: if *X* = 0 go to 5, otherwise subtract 1 and go to 2. Line 2: add 1 to *Y*, go to 0. Line 3: if *Y* = 0 go to 7, otherwise subtract 1 and go to 4. Line 4: add 1 to *X*, go to 3. Lines 5 and 6 are the same as 3 and 4, but at the end they go to 8. Line 7: *yes*. Line 8: *no*. For *n* = 10: five rounds with 3 instructions, one test, five rounds with 2, one test, and the stop: 15 + 1 + 10 + 1 + 1 = 28.

11. (a) |*Q*| states, *n* places, and |Γ|ⁿ contents of the tape: |*Q*| × *n* × |Γ|ⁿ. (b) Simulate *M* and count the steps. If *M* has not stopped after so many steps, some situation has appeared twice, by the pigeonhole principle. The next steps depend only on the situation. So *M* repeats itself forever, and it never accepts. Then the answer is no.

12. The first two sentences are true, and the halting problem for a machine with a fixed finite memory is decidable, by counting situations as in question 11. But this is useless: a memory with 1 gigabyte has more than $`2^{8000000000}`$ situations. No one can wait for this. And the DFA would be a different one for each size of the memory. A model with unlimited memory describes the *program*, not the box in which it runs. Its theorems tell us what programs can do that work for all sizes of inputs. It is a simplification, as every model, and it is a good one for this question.

If you missed question 1 or 3, reread Section 12.1; for 2, 12.2; for 4, 5, 6, and 11, 12.1 to 12.3; for 7, 12.4; for 8, 12.3; for 9 and 10, 12.6; and for 12, 12.7.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| Turing machine | 圖靈機 | nondeterministic | 非確定性的 |
| tape | 紙帶 | counter | 計數器 |
| head | 讀寫頭 | recognize | 辨識 |
| blank | 空白符號 | decide | 判定 |
| Church-Turing thesis | 邱奇－圖靈論題 | Turing complete | 圖靈完備 |

## References

1. A. M. Turing, "On Computable Numbers, with an Application to the Entscheidungsproblem", *Proceedings of the London Mathematical Society* s2-42(1), 1937, pp. 230–265. [doi:10.1112/plms/s2-42.1.230](https://doi.org/10.1112/plms/s2-42.1.230). (Read in November 1936. The first parts were printed in 1936.)
2. Alonzo Church, "An Unsolvable Problem of Elementary Number Theory", *American Journal of Mathematics* 58(2), 1936, pp. 345–363. [doi:10.2307/2371045](https://doi.org/10.2307/2371045).
3. Emil L. Post, "Finite Combinatory Processes – Formulation 1", *Journal of Symbolic Logic* 1(3), 1936, pp. 103–105. [doi:10.2307/2269031](https://doi.org/10.2307/2269031).
4. Marvin L. Minsky, "Recursive Unsolvability of Post's Problem of 'Tag' and Other Topics in Theory of Turing Machines", *Annals of Mathematics* 74(3), 1961, pp. 437–455. [doi:10.2307/1970290](https://doi.org/10.2307/1970290).
5. Juris Hartmanis and Richard E. Stearns, "On the Computational Complexity of Algorithms", *Transactions of the American Mathematical Society* 117, 1965, pp. 285–306. [doi:10.1090/S0002-9947-1965-0170805-7](https://doi.org/10.1090/S0002-9947-1965-0170805-7).
6. John C. Shepherdson and Howard E. Sturgis, "Computability of Recursive Functions", *Journal of the ACM* 10(2), 1963, pp. 217–255. [doi:10.1145/321160.321170](https://doi.org/10.1145/321160.321170).
7. Frederick C. Hennie and Richard E. Stearns, "Two-Tape Simulation of Multitape Turing Machines", *Journal of the ACM* 13(4), 1966, pp. 533–546. [doi:10.1145/321356.321362](https://doi.org/10.1145/321356.321362).
8. Rich Schroeppel, "A Two Counter Machine Cannot Calculate 2^N", AI Memo 257, Massachusetts Institute of Technology. [hdl:1721.1/6202](https://hdl.handle.net/1721.1/6202).
9. Stephen A. Cook and Robert A. Reckhow, "Time Bounded Random Access Machines", *Journal of Computer and System Sciences* 7(4), 1973, pp. 354–375. [doi:10.1016/S0022-0000(73)80029-7](https://doi.org/10.1016/S0022-0000%2873%2980029-7).
10. Ian Beer and Samuel Groß, ["A Deep Dive into an NSO Zero-Click iMessage Exploit: Remote Code Execution"](https://projectzero.google/2021/12/a-deep-dive-into-nso-zero-click.html), Google Project Zero, December 2021.
11. The kernel development community, ["BPF Design Q&A"](https://docs.kernel.org/bpf/bpf_design_QA.html), *The Linux Kernel documentation*. Opened in December 2026.
12. Ethereum Foundation, ["Gas and Fees"](https://ethereum.org/developers/docs/gas/), developer documentation. Opened in December 2026.
13. Michael Sipser, *Introduction to the Theory of Computation*, 3rd edition, Cengage, 2013, Chapters 3 and 5.
14. Frederick C. Hennie, "One-Tape, Off-Line Turing Machine Computations", *Information and Control* 8(6), 1965, pp. 553–578. [doi:10.1016/S0019-9958(65)90399-2](https://doi.org/10.1016/S0019-9958%2865%2990399-2).
15. John E. Hopcroft, Rajeev Motwani, and Jeffrey D. Ullman, *Introduction to Automata Theory, Languages, and Computation*, 3rd edition, Pearson, 2006, Chapter 8.
