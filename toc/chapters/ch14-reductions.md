# Chapter 14. Reductions and Rice's theorem

In Chapter 13, one problem turned out to be undecidable: does this program stop on this input? Programmers have many other questions. Do these two programs do the same? Can this line ever be reached? Is this program a virus? Is this grammar the same as that one?

We do not need a new diagonal for each of them. If a program for a new question could be used to answer an old, impossible one, then the new question is impossible, too. This way of thinking is called a *reduction*. It is one of the most useful tools in this book. Here, it separates the possible from the impossible. In Part V, the same tool will separate the fast from the slow.

At the end of the chapter stands a surprising result: *every* question about what a program computes is undecidable, if it is a real question at all. So how do tools that check programs work? We will look at that, too.

By the end of the chapter you should be able to:

- translate one problem into another, in the right direction;
- write programs that change programs;
- use Rice's theorem, and recognize the questions to which it does not apply;
- show that questions about grammars and about very small programming languages are undecidable;
- explain the two kinds of mistakes of program checkers, and why one cannot avoid both.

You need Chapters 10, 12, and 13.

## 14.1 Translating questions

Suppose you have a program that can tell whether a number is even. How do you find out whether the *sum* of two numbers *a* and *b* is even? You calculate *a* + *b* and ask your program. You have translated the new question into the old one.

<div class="thm" id="thm-14-1" data-status="definition" data-uses="12.2">

**Definition 14.1 (reduction).** A function *f* from words to words is **computable** if some Turing machine computes it. Let *K* and *L* be languages. A **reduction** from *L* to *K* is a computable function *f* such that for every word *x*:

*x* is in *L* if and only if *f*(*x*) is in *K*.

If there is one, we write *L* ≤ *K*, and say "*L* can be reduced to *K*".

</div>

The function must be computable for *every* word *x*, and it must always stop. It must send a "yes" to a "yes", and a "no" to a "no". But it need not know which of the two it has.

<figure>
<img src="../figures/fig14-1.svg" width="680" alt="Above: a word x goes into the translation f, then f(x) goes into a machine for K, which answers yes or no; together this is a machine for L. Below: f sends words of L to words of K and other words to words outside of K.">
<figcaption><b>Figure 14.1</b> A reduction. Above: whoever can answer questions about <i>K</i> can answer questions about <i>L</i>. Below: the function sends words of <i>L</i> into <i>K</i>, and all others outside of <i>K</i>. Not every word of <i>K</i> must be hit.</figcaption>
</figure>

Read the sign ≤ as "is not harder than".

<div class="thm" id="thm-14-2" data-status="proved" data-uses="12.4 14.1">

**Theorem 14.2 (what a reduction carries over).** Let *L* ≤ *K*.

(a) If *K* is decidable, so is *L*. If *K* is recognizable, so is *L*.

(b) If *L* is undecidable, so is *K*. If *L* is not recognizable, neither is *K*.

(c) The complement of *L* can be reduced to the complement of *K*.

(d) If also *K* ≤ *J*, then *L* ≤ *J*.

</div>
<div class="proof">

*Idea.* First translate, then ask.

1. *(a)* Let *A* be a machine for *K*. For the input *x*, a new machine calculates *f*(*x*) and then runs *A* on it. It accepts if and only if *f*(*x*) is in *K*, that is, if and only if *x* is in *L*. If *A* always stops, so does the new machine.
2. *(b)* This is the contrapositive of (a).
3. *(c)* The same function works: *x* is not in *L* if and only if *f*(*x*) is not in *K*.
4. *(d)* First apply the function from *L* to *K*, then the one from *K* to *J*. Both are computable, so the combination is computable, too.

</div>

**The direction.** Most mistakes with reductions are mistakes in the direction. To show that *K* is hard, translate a problem that is known to be hard *into K*. The sentence to remember is: "If I could solve *K*, then I could solve HALT." A translation of *K* into HALT shows nothing of this kind. It only says that *K* is not harder than HALT.

### Check yourself

1. *L* ≤ *K*, and *L* is decidable. What do you know about *K*?
2. Let EVEN be the set of all binary numbers that are even, and ODD the set of all binary numbers that are odd. (A binary number here is any non-empty word over {0, 1}.) Give a reduction from EVEN to ODD.

<details><summary>Answers</summary>

1. Nothing. For example, EVEN ≤ HALT: send each even number to a fixed pair that stops, and every other word to one that does not. EVEN is decidable, and HALT is not.
2. Exchange the last digit: 0 becomes 1, and 1 becomes 0. Send every word that is not a binary number to itself.

</details>

## 14.2 Programs that change programs

The words in HALT are programs with an input. So a reduction from HALT reads a program and writes another program. It does not run the program. It only changes the text. You do such things in every lab: a compiler, too, reads a program and writes one.

We already have one example. In Theorem 13.10, we moved the input into the program. The machine of *c*′ writes *w* on the empty tape and then goes on as $`M_c`$. So HALT can be reduced to the question "does this machine stop on the empty word?", and this question is undecidable, too.

The next step is a small trick with large effects. We write a machine that *ignores* its input at first. First, it does something that may take forever. Only if it comes back, it looks at its input.

<figure>
<img src="../figures/fig14-2.svg" width="680" alt="Left, three texts: the program p, its input w, and a program b. The reduction only copies texts and writes a new program: for the input x, run p on w; if this stops, run b on x. If p runs forever on w, the new program never comes to b.">
<figcaption><b>Figure 14.2</b> The reduction writes the program on the right. If <i>p</i> runs forever on <i>w</i>, then the new program never answers, for any <i>x</i>. Otherwise it does the same as <i>b</i>. In the lab, you write this translation.</figcaption>
</figure>

<div class="thm" id="thm-14-3" data-status="proved" data-uses="13.1 13.4 13.10 14.1 14.2">

**Theorem 14.3 (four questions about programs).** The following sets are undecidable:

(a) SOMETHING: all codes *c* such that $`M_c`$ accepts at least one word;

(b) EVERYTHING: all codes *c* such that $`M_c`$ accepts every word over {1, 2};

(c) SAME: all pairs of codes, written *c*#*d*, such that $`M_c`$ and $`M_d`$ accept the same words;

(d) LINE: all pairs *c*#*q* of a code and the number *q* of a state, such that $`M_c`$, started with the empty word, comes to the state *q* at some time.

</div>
<div class="proof">

*Idea.* Let the program run first, and make the rest depend on it.

1. *(a) and (b).* For a pair *c*#*w*, write the code *d* of this machine: "If the input is not a word over {1, 2}, say no. Otherwise, erase it, write *w*, and run $`M_c`$ on it. If this stops, in *yes* or in *no*, go to *yes*." To write *d*, one takes the rules of $`M_c`$. A missing rule means "go to *no*", so one adds these rules, for all symbols that appear in *c* or *w*. Then one replaces *yes* and *no* by a jump to the new *yes*, and adds the rules that erase the input and write *w*. A Turing machine can do this.
2. If $`M_c`$ stops on *w*, then $`M_d`$ accepts exactly the words over {1, 2}. If not, it accepts nothing. So *c*#*w* is in HALT if and only if *d* is in SOMETHING, and also if and only if *d* is in EVERYTHING. Words that are not pairs are sent to the empty code, whose machine accepts nothing.
3. So HALT ≤ SOMETHING and HALT ≤ EVERYTHING. By Theorem 14.2(b), both are undecidable.
4. *(c)* Let *e* be the code of a machine that accepts exactly the words over {1, 2}. By step 2, *d*#*e* is in SAME if and only if *c*#*w* is in HALT. So HALT ≤ SAME, by sending *c*#*w* to *d*#*e*. (Send words that are not pairs to the empty code, followed by #*e*.)
5. *(d)* Take the code *c*′ of Theorem 13.10, whose machine stops on the empty word if and only if $`M_c`$ stops on *w*. Let all rules to *yes* and *no* go to a new state *q* instead, and send missing rules there, too. Give *q* one rule for each symbol, which goes to *yes*. The new machine comes to *q* if and only if $`M_c`$ stops on *w*. (Send words that are not pairs to the empty code with the state 3, which it never reaches.)

</div>

Part (c) says that no tool can compare any two programs. Part (d) says that no tool can decide, for every program and every line, whether the line is ever reached.

Is there anything harder than HALT? Yes. The next question is important for people who write libraries: does my program stop for *all* inputs?

<div class="thm" id="thm-14-4" data-status="proved" data-uses="12.4 13.4 13.5 14.1 14.2 14.3">

**Theorem 14.4 (stopping always).** Let TOTAL be the set of all codes *c* such that $`M_c`$ stops on every word. Neither TOTAL nor its complement is recognizable.

</div>
<div class="proof">

*Idea.* Two reductions from HALT. The first one makes a program that stops everywhere if *p* stops. The second one makes a program that stops everywhere if *p* does *not* stop.

1. By Theorems 13.4 and 13.5, HALT is recognizable and its complement is not.
2. *The complement of TOTAL.* The machine $`M_d`$ of Theorem 14.3, step 1, stops on every word if and only if $`M_c`$ stops on *w*. So HALT ≤ TOTAL. (Send words that are not pairs to the code of a machine that runs forever.) By Theorem 14.2(c), the complement of HALT can be reduced to the complement of TOTAL. So the complement of TOTAL is not recognizable.
3. *TOTAL.* For a pair *c*#*w*, write the code *d* of this machine: "If the input *x* is not a word over {1, 2}, say no. Otherwise, let *n* be its length. Run $`M_c`$ on *w* for *n* steps. If it has stopped by then, run forever. Otherwise, stop." (This is easy to do with a second tape. By Theorem 12.4, we can write it with one tape, too. We will not say this again.)
4. If $`M_c`$ never stops on *w*, then $`M_d`$ stops for every *x*. If $`M_c`$ stops after *s* steps, then $`M_d`$ runs forever on every *x* over {1, 2} with at least *s* letters.
5. So *c*#*w* is *not* in HALT if and only if *d* is in TOTAL. (Send words that are not pairs to the code of a machine that always stops.) So the complement of HALT can be reduced to TOTAL. So TOTAL is not recognizable.

</div>

<figure>
<img src="../figures/fig14-3.svg" width="680" alt="Bars for the inputs with 0 to 8 letters. Left, p stops after 5 steps: the new program stops for n from 0 to 4, and it runs forever from 5 on. Right, p runs forever: the new program stops for every n.">
<figcaption><b>Figure 14.3</b> The program of step 3, for two programs <i>p</i>. The bars show the steps that the lab's version needs. If <i>p</i> stops after 5 steps, it runs forever from <i>n</i> = 5 on.</figcaption>
</figure>

So for "this program stops for all inputs", there is no evidence in the sense of Theorem 13.9 that works in all cases, and for its opposite, there is none either.

### Check yourself

1. In step 1 of Theorem 14.3, does the reduction stop if $`M_c`$ runs forever on *w*?
2. Why does the program in step 3 of Theorem 14.4 not solve the halting problem?

<details><summary>Answers</summary>

1. Yes. It only writes a text. It never runs $`M_c`$.
2. It is a *question* about a program, not an answer. To use it, one would have to know whether it stops for all *x*, and this cannot be decided.

</details>

## 14.3 Rice's theorem

In Theorem 14.3, we proved some questions undecidable, one after the other. Henry Gordon Rice saw in 1953 that the proofs of (a) and (b), and many others like them, are the same. Here is the key difference:

- A question about the **text** of a program: "Does it have more than 100 lines?" "Does it contain the word `goto`?"
- A question about its **behavior**: "Which words does it accept?" "Does it accept the empty word?"

The second kind does not change if we replace the program by a completely different one that accepts the same words.

<div class="thm" id="thm-14-5" data-status="proved" data-uses="13.4 13.5 14.1 14.2">

**Theorem 14.5 (Rice).** Let *P* be a set of recognizable languages over an alphabet Σ. Suppose that at least one recognizable language over Σ is in *P*, and at least one is not. For a word *c* over the eight signs, let $`L_\Sigma(c)`$ be the set of all words over Σ that $`M_c`$ accepts. Then the set *S* of all *c* such that $`L_\Sigma(c)`$ is in *P* is undecidable.

More exactly: if the empty language is not in *P*, then the complement of *S* is not recognizable. If the empty language is in *P*, then *S* itself is not recognizable.

</div>
<div class="proof">

*Idea.* Build a program that recognizes one of two languages: one that is in *P*, or one that is not. Which one it is depends on whether *p* stops.

1. First suppose that the empty language ∅ is *not* in *P*. Choose a language *L* in *P*, and a machine *B* that recognizes it.
2. For a pair *c*#*w*, write the code *d* of this machine: "For the input *x*, keep *x* on one track. Run $`M_c`$ on *w* on another track. If this stops, erase this track, go back to the beginning of *x*, and run *B* on *x*."
3. If $`M_c`$ stops on *w*, then $`L_\Sigma(d)`$ = *L*, which is in *P*. If not, $`L_\Sigma(d)`$ = ∅, which is not in *P*. So *c*#*w* is in HALT if and only if *d* is in *S*. (Send words that are not pairs to the empty code.) So HALT ≤ *S*. So *S* is undecidable, and by Theorem 14.2(c), its complement is not recognizable.
4. Now suppose that ∅ is in *P*. Look at the set *P*′ of all recognizable languages over Σ that are not in *P*. It also satisfies the conditions, and ∅ is not in *P*′. Each word *c* has exactly one language $`L_\Sigma(c)`$, and it is recognizable. So the set for *P*′ is the complement of *S*. By step 3, the complement of *S* is undecidable, and the complement of this complement, which is *S*, is not recognizable. So *S* is undecidable, too.

</div>

The theorem needs two conditions. The question must be about the language only. And there must be a program with "yes" and one with "no": otherwise, the answer is always the same, and that is easy to decide.

**Table 14.1** Which questions does Rice's theorem cover?

| question about a program *p* | covered? | decidable? |
|---|---|---|
| Does *p* accept the word 1? | yes, about the language | no |
| Is the language of *p* regular? | yes | no |
| Does *p* accept the same words as *q*, for a fixed *q*? | yes | no |
| Is the language of *p* recognizable? | no: the answer is always yes | yes |
| Does *p* have more than 100 states? | no, about the text | yes |
| Does *p* stop on the word 1 after at most 1,000 steps? | no, about steps | yes: try it |
| Does *p* stop on the word 1? | no, about stopping | no, but by another proof |
| Does *p* ever move its head to the left when it runs on the word 1? | no, about the run | yes (question 5) |

The last lines are important. Rice's theorem says nothing about questions that are not about the language. Some of these are decidable and some are not. There, you need your own proof.

**What does it mean for you?** The theorem is about all programs. It does not say that you cannot prove something about *your* program. It says that no tool can do it for everyone, always, without help, and without mistakes.

### Check yourself

1. "Does *p* accept at least 5 words?" Is this decidable? Is it recognizable?
2. "Does *p* contain a state that no rule goes to?" Does Rice's theorem apply?

<details><summary>Answers</summary>

1. The question is about the language. The empty language does not have 5 words, and the language of all words does. So by Rice's theorem, it is undecidable. It is recognizable: use dovetailing, and wait until 5 different words are accepted.
2. No. It is a question about the text. One can look through the rules. So it is decidable.

</details>

## 14.4 Small languages do not help

Perhaps the problem is that Turing machines and C are too powerful? What about a tiny language?

<div class="thm" id="thm-14-6" data-status="proved" data-uses="12.10 13.4 14.1 14.2">

**Theorem 14.6 (two counters).** The following question is undecidable: given a program with only two counters, as in Theorem 12.10, does it stop if both counters are 0 at the beginning?

</div>
<div class="proof">

*Idea.* Theorem 12.10 translates machines into such programs. The input becomes a long list of "add 1".

1. Let *c*#*w* be a pair. The proof of Theorem 12.10 tells us how to write a program with two counters that stops if and only if $`M_c`$ stops on *w*, if the first counter begins with the number $`m = 3^{R(w)}`$.
2. Put *m* instructions "add 1 to the first counter" before it. This is a long program, but it is finite, and a machine can write it.
3. The new program begins with 0 in both counters. It stops if and only if $`M_c`$ stops on *w*. So this is a reduction from HALT. (Send words that are not pairs to an endless loop.)

</div>

So if your new configuration language has two variables without a limit, +1, −1, a test for 0, and jumps, then nobody can write a perfect checker for it. This is a real decision for people who design such languages. If you want perfect checkers, you must leave something out, for example loops, or variables without a limit, or the second variable (Theorem 10.10).

What about grammars? They have no counters, and they do not run. In Chapter 9, we could decide whether a grammar produces a given word, and whether it produces any word at all. Other questions are impossible. The proof uses a beautiful idea: write the whole *run* of a machine as one word. Textbooks such as [11] and [12] call such a word a *computation history*. An early source is a paper by Juris Hartmanis [13].

<div class="thm" id="thm-14-7" data-status="proved" data-uses="10.1 12.1 12.2">

**Theorem 14.7 (records of runs).** Let *M* be a Turing machine with one tape, and *w* an input. Write a situation as a word: the symbols of a part of the tape, and the state directly before the symbol under the head. A **record** is a word

$`u_0`$ # $`u_1`$′ # $`u_2`$ # $`u_3`$′ # ... #

in which every second situation is written backward (this is what ′ means), such that all $`u_i`$ show the same part of the tape, $`u_0`$ is the first situation for *w*, each $`u_{i+1}`$ is the situation after $`u_i`$, and the last one has the state *yes*. (The part of the tape contains *w* and all cells that the head visits.)

(a) *M* accepts *w* if and only if there is a record.

(b) A pushdown automaton can recognize all words that are *not* records, over the alphabet of the symbols, the states, and #.

</div>
<div class="proof">

*Idea.* To accept a word that is not a record, it is enough to guess *one* mistake. And for a mistake in one step, one must compare only two neighbors. A stack can do this, because one of them is backward.

1. *(a)* If *M* accepts *w*, take the cells of *w* and all cells that are visited in this run, and write down the situations. If there is a record, it shows a run that accepts.
2. *(b)* The machine guesses which of the following mistakes it will find.
3. *Mistakes of form.* The word does not end with #; or it has fewer than two situations; or some situation does not contain exactly one state, directly before a symbol (or directly behind it, in the backward ones); or the first situation is not *start* and *w* with some blanks around them; or the last one does not contain *yes*. A finite automaton can find each of these.
4. *A mistake in a step.* The machine guesses a number *i*, and reads until $`u_i`$ begins. (It cannot count so far. It just decides at some # that "here it begins". It remembers whether this situation is written backward.) It puts the whole $`u_i`$ on the stack, up to #.
5. Then it reads $`u_{i+1}`$ and takes one symbol from the stack for each symbol that it reads. One of the two is backward. So the symbols of the *same* cells meet. (A special sign marks the bottom of the stack, so the machine sees where $`u_i`$ ends.)
6. The situation after $`u_i`$ is equal to $`u_i`$ except near the head: only the state, the symbol under it, and one neighbor can change. So the machine can calculate the correct symbols while it takes $`u_i`$ from the stack. For this, it may take up to three more symbols from the stack in advance, and keep them in its state. If a symbol of $`u_{i+1}`$ is wrong, or if the lengths are different, or if the head leaves the part of the tape, or if there is no next situation because *M* has stopped, it accepts.
7. If the word is not a record, one of these mistakes exists, and some guess finds it. If the word is a record, no guess finds anything.

</div>

<figure>
<img src="../figures/fig14-4.svg" width="680" alt="The record of the machine that adds 1 on the input 1: five situations with the state before the symbol under the head, every second one backward. Below, the second situation on the stack is compared with the third one.">
<figcaption><b>Figure 14.4</b> The record of the machine that adds 1, for the input 1. Every second situation is backward. Below: the machine has put the second situation on the stack, and compares it with the third one.</figcaption>
</figure>

<div class="thm" id="thm-14-8" data-status="proved" data-uses="10.4 13.1 13.4 13.5 14.1 14.2 14.7">

**Theorem 14.8 (grammars).** The following questions about context-free grammars are undecidable:

(a) Does a given grammar produce *every* word over its characters?

(b) Do two given grammars produce the same words?

(c) Is there a word that both of two given grammars produce?

For (a) and (b), not even the set of all "yes" cases is recognizable.

</div>
<div class="proof">

*Idea.* The grammar for the words that are *not* records produces every word if and only if there is no record.

1. *(a)* For a pair *c*#*w*, write the pushdown automaton of Theorem 14.7(b) for $`M_c`$ and *w*, and turn it into a grammar as in Theorem 10.4. Both are fixed methods that a machine can carry out.
2. The grammar produces every word if and only if there is no record, that is, if and only if $`M_c`$ does not accept *w*. (Send words that are not pairs to a grammar that produces everything.) So the complement of ACCEPT can be reduced to (a). ACCEPT is recognizable, but undecidable. So its complement is not recognizable, by Theorem 13.5. So the "yes" cases of (a) are not recognizable.
3. *(b)* One of the two grammars can be a simple one that produces every word. So (a) can be reduced to (b).
4. *(c)* Take two pushdown automata, and turn them into grammars at the end. Both check the form as in step 3 of the last proof. The first one also checks the steps from $`u_0`$ to $`u_1`$, from $`u_2`$ to $`u_3`$, and so on. The second one checks the steps from $`u_1`$ to $`u_2`$, from $`u_3`$ to $`u_4`$, and so on. After each pair, the stack is empty again. So each of them can check *all* its pairs, one after the other.
5. A word that both accept has the right form, and all its steps are right. So it is a record. So there is a common word if and only if $`M_c`$ accepts *w*. (Send words that are not pairs to two grammars without a common word.) This is a reduction from ACCEPT to (c).

</div>

So no tool can tell you, in all cases, whether your improved grammar still describes the same language. For finite automata, this was possible (Chapter 6).

**Table 14.2** What a program can decide, for a given description.

| question | finite automaton | context-free grammar | Turing machine |
|---|---|---|---|
| Does it contain a given word? | yes | yes | no |
| Is it empty? | yes | yes | no |
| Does it contain every word? | yes | **no** | no |
| Are two of them equal? | yes | **no** | no |

This is a trade that you will see everywhere: the more a language can express, the less one can find out about its texts.

### Check yourself

1. In step 4 of Theorem 14.7, the machine only checks one step of the record. Why is this enough?
2. A machine can recognize the "yes" cases of question (c). How?

<details><summary>Answers</summary>

1. It must *accept* all words with a mistake. One mistake is enough for that, and a machine that guesses finds it if it exists.
2. Go through all words, short ones first. For each one, decide whether both grammars produce it (Section 9.6). Stop when one is found. The common word is evidence for "yes".

</details>

## 14.5 Questions with help

Look again at the complement of HALT. Is it "harder" than HALT? If somebody gave us the answers for HALT, we could just exchange yes and no. But there is no reduction from the complement to HALT in the sense of Definition 14.1: otherwise, the complement would be recognizable, by Theorem 14.2(a). The reason is that a reduction may ask only *once*, and it must give the answer *unchanged*. Here is a more generous idea.

<div class="thm" id="thm-14-9" data-status="definition" data-uses="12.3">

**Definition 14.9 (help).** Let *K* be a language. A **machine with help from *K*** is a Turing machine with an additional tape for questions and three special states *ask*, *in*, and *out*. When it comes to the state *ask*, the next state is *in* if the word on the question tape is in *K*, and *out* if it is not. This is one step. We say that *L* is **decidable with help from *K*** if such a machine decides *L*.

</div>

The usual name for the help is an **oracle**, and "decidable with help from *K*" is also called a *Turing reduction* from *L* to *K*. For a programmer, it is simple: *K* is a function in a library. You may call it as often as you like, and you may use its answers as you like. You do not ask how it works.

If *K* is decidable, the help is worth nothing: replace each question by a run of the machine for *K*. So if *L* is undecidable, but decidable with help from *K*, then *K* is undecidable, too. This is what we did in Theorem 13.4, step 3: a machine with help from HALT decides ACCEPT.

Does help from HALT make everything decidable? No. The diagonal comes back.

<div class="thm" id="thm-14-10" data-status="proved" data-uses="13.1 14.9">

**Theorem 14.10 (the next halting problem).** Let *K* be any language. Machines with help from *K* have codes, too: we write them as in Definition 13.1, with special numbers for the three states and with codes for several tapes. No machine with help from *K* can decide, for each such code *c*, whether the machine of *c* with help from *K* stops on the input *c*.

</div>
<div class="proof">

*Idea.* Do the opposite of what the answer says.

1. Suppose that a machine *A* with help from *K* decides this. Build a new machine *B*: for the input *c*, run *A* on *c*. If *A* says yes, run forever. If *A* says no, stop. *B* is also a machine with help from *K*.
2. Let *b* be the code of *B*. Does *B* stop on *b*? If it does, then *A* says yes for *b*, so *B* runs forever. If it does not, then *A* says no, so *B* stops. Both are contradictions. So *A* does not exist.

</div>

So there is a ladder without an end: HALT; the halting problem for machines with help from HALT; the halting problem for machines with help from *that*; and so on. Each level can also answer the questions of the level below. To decide *K* with help from the halting problem for *K*, take the word *x*, and write a machine that asks whether *x* is in *K* and stops only if the answer is *in*. Then ask whether this machine stops.

<figure>
<img src="../figures/fig14-5.svg" width="680" alt="Four levels. Lowest: decidable without help. Then with help from HALT, with help from the next halting problem, and so on. Each halting problem lies one level above its machines.">
<figcaption><b>Figure 14.5</b> The ladder. Each level can solve everything below it, but not its own halting problem.</figcaption>
</figure>

### Check yourself

1. *L* ≤ *K* in the sense of Definition 14.1. Is *L* decidable with help from *K*?
2. *L* is decidable with help from a recognizable language *K*. Is *L* recognizable?

<details><summary>Answers</summary>

1. Yes. Calculate *f*(*x*), ask once, and give the answer.
2. Not always. The complement of HALT is decidable with help from HALT, but it is not recognizable. This is why the simple reductions of Definition 14.1 are still useful: they carry over more.

</details>

## 14.6 How checkers live with this

A tool looks for errors in a program, such as a division by 0. We can see an error as a line that the program should never reach. By Theorem 14.3(d), no tool can decide this for all programs. So it must give up something. There are four things that one would like to have:

1. it reports *every* error (it misses nothing);
2. it reports *only* real errors (no false alarms);
3. it always stops;
4. it works for every program, without help.

No tool has all four. If you give up one of them, a lot is possible. In fact, you use such tools every day.

**Allow false alarms.** Suppose we want to find all possible errors. Then we calculate not the exact set of the values that a variable can have, but a *larger* set that is easier to describe, for example an interval. If no value in the larger set is bad, then no real value is bad either. This is a proof. If a bad value is in the larger set, we do not know. The tool must give an alarm, and it may be a false one. This method is called **abstract interpretation**. Patrick and Radhia Cousot introduced it in 1977 [5].

<figure>
<img src="../figures/fig14-6.svg" width="680" alt="A small program with a loop, and for four lines the real values of i and s as dots, and the intervals of the checker as bars. For i, the intervals are exact. For s, the interval has no upper limit, although the largest real value is 45.">
<figcaption><b>Figure 14.6</b> A small program, the values that <i>i</i> and <i>s</i> really have at each line, and the intervals that a simple checker finds. It can prove that <i>i</i> is 10 at the end, and that <i>s</i> is never negative. But it cannot prove that <i>s</i> ≤ 45.</figcaption>
</figure>

**Allow misses.** A test finds only real errors, but it sees only some runs. Some commercial checkers also miss errors, because their makers want few false alarms [9].

**Allow "I do not know", or no end.** Such a tool looks for a *proof*. Here is a useful one for programs with counters. It shows that a program runs forever, although no situation comes twice.

<div class="thm" id="thm-14-11" data-status="proved" data-uses="12.10">

**Theorem 14.11 (a proof of "forever").** Let a program with counters come to the same line at two moments, first at moment *A* and later at moment *B*. Suppose that no counter is smaller at *B* than at *A*. Look at all moves from *A* to *B*, including the one at *A*, but not the one at *B*. Suppose that each counter that was tested in one of these moves and found to be 0 has the same value at *B* as at *A*. Then the program runs forever.

</div>
<div class="proof">

*Idea.* What happened between *A* and *B* can happen again, and again.

1. Let *d* be the list of the differences: for each counter, its value at *B* minus its value at *A*. No difference is negative. For each counter that was found to be 0 in a move from *A* to *B*, the difference is 0.
2. *Claim:* from *B* on, the program makes the same moves as from *A* on (up to *B*), and the counters are always larger by *d*. We use induction on the moves. At the beginning, this is true.
3. "Add 1" does not depend on the value. If a counter was not 0 at the test after *A*, it is at least as large now, so it is not 0, and 1 is subtracted again. If a counter was 0 at the test, then its difference is 0, so it is 0 now, too. So in each case, the next line is the same, and the differences stay the same.
4. So after the same number of moves, the program comes to the same line again, at a moment *C*. The differences between *B* and *C* are again *d*, and the same counters were found to be 0. So *B* and *C* also satisfy the conditions. This goes on without an end.

</div>

**Forbid programs.** The compiler of Java refuses a program that may read a local variable before it has a value. The language standard describes a simple check for this. Apart from constant conditions such as `true`, the check does not look at the values of conditions. So it refuses `int k; int n = 5; if (n > 2) k = 3;` followed by a use of `k`, although nothing could go wrong here. The standard gives this example itself [6]. Programmers can live with this, because it is easy to write such a program in another way.

**Ask for help.** The programmer writes down *why* the program is right, and the tool checks this. Chapter 23 is about this way.

### Check yourself

1. Theorem 14.11 finds many endless programs. By Theorem 14.6, it cannot find all of them. Why not?
2. In Figure 14.6, the checker says that *s* may be 1,000. Is this an error of the checker?

<details><summary>Answers</summary>

1. If each endless program had two such moments, then one could decide whether a program stops: run it, and after each step, look for a stop or for two such moments. One of them would come. This contradicts Theorem 14.6.
2. No. It promises that the real values are *inside* the interval. It does not promise that each value in the interval is real.

</details>

## From idea to use

**The idea.** Alan Turing used a reduction already in 1936: he translated questions about machines into statements of logic. In 1939, he described machines with an oracle [1]. Emil Post studied reductions for themselves in 1944 (the paper is in Chapter 13). Rice published his theorem in 1953 [2]. In 1961, Yehoshua Bar-Hillel, Micha Perles, and Eli Shamir published a study of questions about context-free grammars, with several undecidable ones [3].

**Viruses.** Fred Cohen wrote one of the first scientific studies of computer viruses. He used an argument like the one in Theorem 13.3 to show that no program can recognize every virus [4]. So products that look for viruses use lists of known patterns, and rules of experience. They miss some viruses, and they sometimes give false alarms.

**Proofs about airplanes.** The checker Astrée is built on abstract interpretation [7]. In November 2003, it proved that a program of 132,000 lines, the primary flight control software of the Airbus A340, contains no error of certain kinds, such as a division by 0 [8]. It did not even give a false alarm. This was possible because it was made for one family of programs: it gives up "every program", and not "every error".

**Checkers for everybody.** The company Coverity sold a checker that was used on billions of lines of code. Its developers wrote openly that it misses errors, and why: what counts is whether people use the results [9]. The compiler GCC has a warning for variables that are perhaps not initialized. Its manual says that this warning is optional because GCC may not be able to see that the code is correct [10].

**What is not used.** Nobody uses Rice's theorem to write a program. It is useful in another way. If somebody promises a tool that finds all errors, without false alarms, for every program, then you know that this is not true. And you can ask the right question: which of the four things does it give up?

## Summary

- A reduction *L* ≤ *K* translates questions about *L* into questions about *K*. If *L* is hard, then *K* is hard. The direction is important.
- Reductions from HALT are programs that change programs. They do not run them.
- It is undecidable whether a program accepts something, accepts everything, reaches a line, or does the same as another program. "It always stops" is not even recognizable, and its opposite is not either.
- Rice: every question about the language of a program is undecidable, if the answer is not the same for all languages.
- Two counters are enough for undecidable questions. For context-free grammars, "every word?" and "the same words?" are undecidable.
- With help from HALT, some more problems become decidable, but there is always a next halting problem.
- A checker must give up one of four things: all errors, only errors, always stopping, or every program without help.

This chapter leaves out the theory of what lies between the steps of the ladder. For example, there are undecidable recognizable languages that are strictly easier than HALT, even with help in the sense of Definition 14.9. This is the Friedberg-Muchnik theorem. See Lecture 38 in [14].

## Lab 14: Programs that change programs

**Goal.** Write three reductions as real program transformations, and fool five analyzers. **Time:** about 4 hours. You can stop after Part 3 and still have a complete exercise. **Files:** [lab-14.zip](https://leorium.com/toc/downloads/lab-14.zip). Unpack it, and open a terminal in its folder.

```bash
sh run.sh
```

The programs of this lab are written in a tiny language with ten counters, as in Theorem 12.10.

**Part 1. Predictions (10 minutes).** Fill in `predict.h`.

**Part 2. Put the input into the program (30 minutes).** Write `fix_input`. The new program does on the input 0 what the old one does on *x*.

**Part 3. First one program, then another (75 minutes).** Write `first_run`. This is the machine in the proof of Rice's theorem. Be careful: *p* leaves its numbers in the counters.

**Part 4. Stop only if the other one does not (60 minutes).** Write `patient`. This is the machine in step 3 of Theorem 14.4.

**Part 5. Five analyzers (60 minutes).** Somebody wrote five functions that decide whether a program stops. Read them in `given.c`, and write for each one a program for which it is wrong. The test uses Theorem 14.11 to confirm that your endless programs are really endless.

**Questions to answer afterward.** (a) Your function `first_run` never runs *p*. Why is this important? (b) Analyzer 2 allows more time for longer programs. Could one repair it with 2 to the power of *n* steps, or with any other formula? (c) Analyzer 4 is right whenever it says "forever". When is it wrong?

<details><summary>Solution and answers (open after trying)</summary>

```c
static int put(Program *q, Op op, int counter, int next, int zero) {
    q->i[q->n] = (Instruction){ op, counter, next, zero };
    return q->n++;
}
/* Empty counter a, and add its value to counter b. (If b is -1, only empty a.) Then go on with the next instruction. */
static void move(Program *q, int a, int b) {
    const int s = q->n;
    if (b < 0) put(q, SUB, a, s, s + 1);
    else { put(q, SUB, a, s + 1, s + 2); put(q, ADD, b, s, 0); }
}
/* Copy p to the end of q. If stop is not -1, a YES or NO becomes a jump to instruction stop. */
static void copy(Program *q, const Program *p, int stop) {
    const int s = q->n;
    for (int k = 0; k < p->n; k++) {
        const Instruction *i = &p->i[k];
        if (i->op == ADD || i->op == SUB) put(q, i->op, i->counter, s + i->next, s + i->zero);
        else if (stop < 0) put(q, i->op, 0, 0, 0);
        else put(q, SUB, 9, stop, stop);            /* counter 9 is always 0, so this is a jump */
    }
}
void fix_input(const Program *p, int x, Program *q) {
    q->n = 0;
    for (int k = 0; k < x; k++) put(q, ADD, 0, q->n + 1, 0);
    copy(q, p, -1);
}
void first_run(const Program *p, const Program *b, Program *q) {
    q->n = 0;
    move(q, 0, 8);                                  /* keep the own input in counter 8 */
    copy(q, p, q->n + p->n);
    for (int c = 0; c < 4; c++) move(q, c, -1);     /* remove what p has left behind */
    move(q, 8, 0);
    copy(q, b, -1);
}
void patient(const Program *p, Program *q) {
    q->n = 0;
    move(q, 0, 8);                                  /* counter 8: how many steps may p still make? */
    const int s = q->n, yes = s + 2 * p->n;         /* two instructions for each one of p */
    for (int k = 0; k < p->n; k++) {
        const Instruction *i = &p->i[k];
        const int here = s + 2 * k;
        if (i->op == ADD || i->op == SUB) {
            put(q, SUB, 8, here + 1, yes);
            put(q, i->op, i->counter, s + 2 * i->next, s + 2 * i->zero);
        } else {
            put(q, SUB, 9, here, here);             /* p has stopped: stay here forever */
            put(q, SUB, 9, here, here);
        }
    }
    put(q, YES, 0, 0, 0);
}
```

```c
int fool(int k, Program *p) {
    p->n = 0;
    if (k == 1 || k == 2) {                         /* 1 becomes 2, 4, 8, ..., 2 to the power of 24, and then it stops */
        put(p, ADD, 0, 1, 0);
        for (int j = 0; j < 24; j++) {              /* counter a = j % 2 is emptied, and the other one gets twice its value */
            const int s = p->n;
            put(p, SUB, j % 2, s + 1, s + 3);
            put(p, ADD, 1 - j % 2, s + 2, 0);
            put(p, ADD, 1 - j % 2, s, 0);
        }
        put(p, YES, 0, 0, 0);
        return STOPS;
    }
    /* add 1, subtract 1, and so on: the loop contains a SUB, and the way out is never taken */
    put(p, ADD, 0, 1, 0);
    put(p, SUB, 0, 0, 2);
    put(p, YES, 0, 0, 0);
    if (k == 4) p->i[1] = (Instruction){ ADD, 1, 0, 0 };     /* both counters grow: no situation comes twice */
    return FOREVER;
}
```

The predictions are 1, 2, 1, and 0.

(a) If *p* runs forever, `first_run` would never write its result. A reduction must always stop. (b) No. With such a formula, one could decide whether a program stops: run it for so many steps, and then give up. This contradicts Theorem 14.6. (Here we think of programs without a limit for the number of instructions.) (c) If all counters together grow without a limit, no situation comes twice, and after 1,000,000 steps it guesses "stops". It is also wrong if the program repeats itself, but only after a very long time.

</details>

## Quiz 14

Allow 90 minutes, on paper. Questions 2 and 5 to 10 are well-known results. Versions of them are in the textbooks [11] and [12].

1. *Find the mistake.* "The language {*a*} can be reduced to HALT: send *a* to a pair in HALT, and every other word to a pair that is not in HALT. HALT is undecidable. So {*a*} is undecidable, too."
2. Prove: if *L* is decidable, and *K* is neither empty nor the set of all words, then *L* ≤ *K*.
3. For each question about a given machine *M* with inputs over {1, 2}, say whether Rice's theorem applies, and whether the question is decidable. (a) *M* accepts infinitely many words. (b) *M* has a rule with the direction S. (c) *M* accepts exactly the words that some other machine accepts. (d) *M* accepts the word 1 after an even number of steps.
4. A program is given as the text of a C function `int f(int x)`. Describe a reduction that shows: "does `f` return `x` for every `x`?" is undecidable. (Assume that C has unlimited memory.)
5. Prove that it is decidable whether a given machine with one tape ever moves its head to the left when it runs on a given word.
6. Prove: a language *L* is recognizable if and only if *L* ≤ HALT.
7. Prove that HALT cannot be reduced to its complement.
8. Let *P* be a set of recognizable languages over Σ such that the set *S* of Theorem 14.5 is *recognizable*. Prove: if *L* is in *P*, and *L*′ is a recognizable language over Σ that contains all words of *L*, then *L*′ is in *P*, too.
9. An optimizer for a language reads a program and always writes the *shortest* program that does the same. (Among several shortest ones, it chooses one.) Prove that such an optimizer cannot exist for the counter programs of the lab, if there is no limit for the number of instructions. "The same" means: for each input, it gives the same answer or runs forever, too.
10. Let *G* be a context-free grammar, and *A* a finite automaton over the same alphabet. One of these two questions is decidable, and the other one is not. Which one? Prove it. (a) Does *A* accept every word that *G* produces? (b) Does *G* produce every word that *A* accepts?
11. *Find the mistake.* "A pushdown automaton can check whether $`u_{i+1}`$′ is the situation after $`u_i`$, with its stack. So it can check all steps of a record, one after the other. So the set of all records is context-free. By Theorem 9.8, one can decide whether a grammar produces any word. So ACCEPT is decidable."
12. A checker for counter programs always stops and says "stops" or "runs forever". It is wrong for only finitely many programs. Prove that it does not exist.

<details><summary>Answers</summary>

1. The direction is wrong. {*a*} ≤ HALT says that {*a*} is not harder than HALT. To show that {*a*} is undecidable, one would need HALT ≤ {*a*}.
2. Choose a word *y* in *K* and a word *z* that is not in *K*. Decide whether *x* is in *L*. If yes, let *f*(*x*) = *y*, otherwise *f*(*x*) = *z*. This is computable, because *L* is decidable.
3. (a) Rice applies: the empty language does not have infinitely many words, and the language of all words does. So it is undecidable. (b) About the text, decidable. (c) The answer is always yes, because one can add an unused state to *M* and get another machine. So Rice does not apply, and the question is decidable. (d) Rice does not apply, because two machines for the same language can need different numbers of steps. But the question is undecidable: change a machine so that it makes two steps for each old one. Then it accepts after an even number of steps if and only if the old one accepts at all. And "does *M* accept the word 1?" is undecidable by Rice's theorem.
4. Let *p* be a program and *w* an input. Write the text of this function: `int f(int x) { run p on w; return x; }`, where "run *p* on *w*" stands for the text of *p*, with *w* written into it. (Its variables and functions get new names, and what it prints is thrown away. Where *p* would end, this part ends.) If *p* stops on *w*, then `f` returns `x` for every `x`. If not, `f` never returns. So a program that decides the question would decide the halting problem.
5. As long as the head never goes left, it never comes back to a cell that it has left. Run the machine on *w*, which has *n* letters. If it moves to the left, say yes. If it stops, say no. If the head stays in a cell for more than |*Q*| × |Γ| steps, then some pair of state and symbol comes twice, and it stays there forever: say no. After at most *n* moves to the right, the head is behind the input. From then on, each new cell is blank. If it enters more than |*Q*| such cells, some state comes twice at an entry, and everything repeats: say no. So we always have an answer after finitely many steps.
6. If *L* ≤ HALT, then *L* is recognizable by Theorem 14.2(a). For the other direction, let *M* recognize *L*. Change it so that it runs forever instead of stopping in *no*. Let *c* be the code of the new machine, with one tape. Then *x* is in *L* if and only if the new machine stops on *x*, that is, if and only if *c*#*x* is in HALT. The function that writes *c*# before the numbers of the letters of *x* is computable.
7. If HALT ≤ complement of HALT, then by Theorem 14.2(c), complement of HALT ≤ HALT. HALT is recognizable. So its complement would be recognizable, by (a). But it is not.
8. Suppose *L*′ is not in *P*. We reduce the complement of HALT to *S*. For a pair *c*#*w*, write the code of this machine: "For the input *x*, run two jobs in turns. Job 1 is the machine for *L* on *x*. Job 2 runs $`M_c`$ on *w*, and if it stops, it runs the machine for *L*′ on *x*. Say yes as soon as one of the jobs says yes." If $`M_c`$ does not stop on *w*, this machine recognizes *L*, which is in *P*. If it stops, the machine recognizes the union of *L* and *L*′, which is *L*′, because *L*′ contains *L*. This is not in *P*. (Send words that are not pairs to a code for *L*.) So the complement of HALT can be reduced to *S*. Then it would be recognizable, a contradiction.
9. Look at the programs that run forever on every input. The shortest one has one instruction: a SUB that goes to itself in both cases. (An ADD that goes to itself has one instruction, too. A program with one instruction YES or NO stops.) So for a program *p*, the optimizer writes such a program if and only if *p* runs forever on every input. Looking at the result, we could decide this question. But for a program *q*, apply the construction of `first_run` in the lab to *q* and to a program *b* that says YES at once. The result runs forever on every input if and only if *q* runs forever on 0. This is undecidable by Theorem 14.6.
10. (a) is decidable. Build the automaton for the complement of the language of *A* (Theorem 4.6). By Theorem 10.7, the words that *G* produces and that this automaton accepts form a context-free language, and we can calculate a grammar for it. Then check whether it is empty (Theorem 9.8). (b) is undecidable: let *A* accept every word. Then it is the question of Theorem 14.8(a).
11. To check the step from $`u_0`$ to $`u_1`$, the machine takes $`u_0`$ from the stack while it reads $`u_1`$. But then $`u_1`$ must be compared with $`u_2`$, and it is no longer there: the machine could not put $`u_1`$ on the stack at the same time, because $`u_0`$ was still below. So a pushdown automaton can check every *second* step, but not all of them. This is why Theorem 14.8(c) needs two grammars. (This only explains why the simple plan fails. But no other plan can work for every machine: otherwise, ACCEPT would be decidable, as the text says.)
12. Suppose it exists. Put the finitely many programs for which it is wrong into a table, together with the right answers. A new checker first looks into the table, and otherwise asks the old one. It is always right, and it always stops. This contradicts Theorem 14.6. (So a checker that always gives one of the two answers is wrong infinitely often.)

If you missed question 1 or 2, reread Section 14.1; for 4, 14.2; for 3, 5, and 8, 14.3; for 6 and 7, 14.1 and 14.5; for 10 and 11, 14.4; and for 9 and 12, 14.6.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| reduction | 歸約 | oracle | 神諭 |
| computable function | 可計算函數 | abstract interpretation | 抽象解釋 |
| Rice's theorem | 萊斯定理 | false alarm | 誤報 |
| behavior | 行為 | computation history | 計算歷程 |
| undecidable | 不可判定的 | optimizer | 最佳化器 |

## References

1. A. M. Turing, "Systems of Logic Based on Ordinals", *Proceedings of the London Mathematical Society* s2-45(1), 1939, pp. 161–228. [doi:10.1112/plms/s2-45.1.161](https://doi.org/10.1112/plms/s2-45.1.161). Section 4.
2. H. G. Rice, "Classes of Recursively Enumerable Sets and Their Decision Problems", *Transactions of the American Mathematical Society* 74(2), 1953, pp. 358–366. [doi:10.1090/S0002-9947-1953-0053041-6](https://doi.org/10.1090/S0002-9947-1953-0053041-6).
3. Yehoshua Bar-Hillel, Micha Perles, and Eli Shamir, "On Formal Properties of Simple Phrase Structure Grammars", *Zeitschrift für Phonetik, Sprachwissenschaft und Kommunikationsforschung* 14, 1961, pp. 143–172. [doi:10.1524/stuf.1961.14.14.143](https://doi.org/10.1524/stuf.1961.14.14.143).
4. Fred Cohen, "Computer Viruses: Theory and Experiments", *Computers & Security* 6(1), 1987, pp. 22–35. [doi:10.1016/0167-4048(87)90122-2](https://doi.org/10.1016/0167-4048%2887%2990122-2).
5. Patrick Cousot and Radhia Cousot, "Abstract Interpretation: A Unified Lattice Model for Static Analysis of Programs by Construction or Approximation of Fixpoints", *POPL* 1977, pp. 238–252. [doi:10.1145/512950.512973](https://doi.org/10.1145/512950.512973).
6. James Gosling and others, [*The Java Language Specification*, Java SE 21 Edition](https://docs.oracle.com/javase/specs/jls/se21/html/jls-16.html), 2023, Chapter 16, "Definite Assignment".
7. Bruno Blanchet and others, "A Static Analyzer for Large Safety-Critical Software", *PLDI* 2003, pp. 196–207. [doi:10.1145/781131.781153](https://doi.org/10.1145/781131.781153).
8. [The Astrée Static Analyzer](https://www.astree.ens.fr/), École normale supérieure, Paris. Opened in December 2026.
9. Al Bessey and others, "A Few Billion Lines of Code Later: Using Static Analysis to Find Bugs in the Real World", *Communications of the ACM* 53(2), 2010, pp. 66–75. [doi:10.1145/1646353.1646374](https://doi.org/10.1145/1646353.1646374).
10. Free Software Foundation, ["Options to Request or Suppress Warnings"](https://gcc.gnu.org/onlinedocs/gcc/Warning-Options.html), GCC manual. Opened in December 2026.
11. Dexter C. Kozen, *Automata and Computability*, Springer, 1997, Lectures 32 to 38.
12. Michael Sipser, *Introduction to the Theory of Computation*, 3rd edition, Cengage, 2013, Chapters 5 and 6.
13. Juris Hartmanis, "Context-Free Languages and Turing Machine Computations", *Mathematical Aspects of Computer Science*, Proceedings of Symposia in Applied Mathematics 19, 1967, pp. 42–51. [doi:10.1090/psapm/019/0235938](https://doi.org/10.1090/psapm/019/0235938).
14. Dexter C. Kozen, *Theory of Computation*, Springer, 2006.
