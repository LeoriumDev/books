# Chapter 13. The universal machine and the halting problem

A Turing machine is made for one task. The machine for adding 1 cannot recognize $`a^nb^nc^n`$. For another task, you need another machine. Your computer is different: it is one machine, and it does whatever its program says.

Turing saw in 1936 how this is possible. A machine can be written down as a text. And a text can be the input of a machine. So he built *one* machine that reads the text of any other machine and does what that one would do. This idea makes interpreters and software possible at all. But it has a second side. If machines can read texts of machines, then they can be asked questions about themselves. And then one can show: for some kinds of questions, no machine is right in every case.

By the end of the chapter you should be able to:

- write a machine as a word, and explain how one machine can run all others;
- prove that the halting problem is undecidable, for every kind of computer at once;
- explain the difference between "decidable" and "recognizable", with examples for each case;
- combine machines that may run forever, without waiting forever;
- say what a tool that checks programs can promise, and what it cannot.

You need Chapters 1, 2, 3, and 12.

## 13.1 Machines as words

We want to give machines to machines. So we need a way to write any machine as a word over one fixed alphabet. The names of the states and symbols do not matter. Let us number them.

<div class="thm" id="thm-13-1" data-status="definition" data-uses="12.1">

**Definition 13.1 (code).** Take a Turing machine with one tape. We number its states: *start* is 0, *yes* is 1, *no* is 2, and the others get 3, 4, 5, ... We number its symbols: the blank is 0, the letters of the input alphabet are 1, 2, 3, ..., and then come the other symbols. All numbers are written in binary, without zeros at the front. (Zero itself is written 0.) We write the rule *q*, *s* → *t*, *r*, *D* as

*q*,*s*:*t*,*r*,*D*;

A **code** of the machine consists of its rules, one after the other, in any order. It is a word over the eight signs 0, 1, comma, colon, semicolon, L, R, S.

Now let *c* be any word over these eight signs. If it is a code, let $`M_c`$ be its machine. If it is not (because it does not have this form, or has two rules for the same case, or a rule for *yes* or *no*), let $`M_c`$ be the machine without rules. As before, a missing rule means: go to *no*.

An input is written as the list of the numbers of its letters, with commas. For any word *c* over the eight signs and any input *w*, the word *c*#*w* is the code of the **pair**.

The code does not say which symbols are input letters. We agree that every number greater than 0 may appear in an input. If no rule mentions it, a rule is missing, and the machine goes to *no* when it sees it.

</div>

<figure>
<img src="../figures/fig13-1.svg" width="680" alt="Six rules of the machine that adds 1, each with its code. For example, start, 0 to start, 0, R becomes 0,1:0,1,R; and all codes together form one word with 70 signs.">
<figcaption><b>Figure 13.1</b> The machine of Figure 12.2 that adds 1, as a word with 70 signs. The input 1011 becomes 10,1,10,10, because the letter 0 has the number 1 and the letter 1 has the number 2.</figcaption>
</figure>

So *every* word over the eight signs stands for a machine. This will be useful: "for all machines" and "for all words" are now the same.

There is one more thing to notice. A code is a word, so it can be an input itself, even of its own machine. For this, we number the eight signs from 1 to 8 in the order above. This looks strange, but you do it all the time. A program that counts the lines of a file can count its own lines.

### Check yourself

1. What does the machine with the code `0,0:1,0,S;` do with the empty word? And with any other word?
2. Is `0,1:0,1,R;0,1:1,1,S;` the code of a machine as in the first part of the definition? What is $`M_c`$?

<details><summary>Answers</summary>

1. On the empty word, the head sees the blank, number 0, and the machine goes to *yes* in one step. On any other word, there is no rule, so it goes to *no*.
2. It has two rules for the same case. So it is not a code, and $`M_c`$ is the machine without rules, which always says no.

</details>

## 13.2 One machine for all

<div class="thm" id="thm-13-2" data-status="proved" data-uses="12.2 12.3 12.4 13.1">

**Theorem 13.2 (universal machine).** There is a Turing machine *U* with several tapes that does the following for every pair *c*#*w*. If $`M_c`$ accepts *w*, then *U* accepts. If $`M_c`$ rejects *w*, then *U* rejects. If $`M_c`$ runs forever on *w*, so does *U*.

For each code *c* and each finite alphabet Σ, there is a constant *C* such that: if $`M_c`$ stops after *T* steps on a word *w* ∈ Σ\* with *n* letters, then *U* stops after at most *C* × (*n* + *T* + 1) steps.

</div>
<div class="proof">

*Idea.* Keep the code on one tape, the state on a second one, and the tape of $`M_c`$ on a third one. For each step, look for the right rule in the code.

1. *Check.* *U* says no if the input does not have the form *c*#*w*, where *w* is a list of numbers greater than 0. Then it checks whether *c* is a code: each rule must have the right form, and for each two rules, it compares their cases. If something is wrong, it says no, as $`M_c`$ does.
2. *Fields.* The numbers of the symbols have different lengths. So *U* finds the longest number that appears in *c* or *w*. Let it have *k* digits. The third tape is divided into fields with *k* digits each. One field stores one symbol of $`M_c`$, with zeros at the front if the number is shorter. So a field with *k* zeros is a blank. *U* writes *w* in this form. If *w* is empty, it writes one field with *k* zeros. It also writes *k* marks on a fourth tape. With them, it can measure a field, although *k* is not limited. It writes 0, the start state, on the second tape.
3. *One step.* The head of the third tape stands on the first digit of the field where the head of $`M_c`$ is. *U* goes through the code from left to right. For each rule *q*,*s*:*t*,*r*,*D*; it compares *q* with the second tape and *s* with the field, without the zeros at the front. (A field with only zeros counts as 0.)
4. If both are equal, *U* writes *t* on the second tape and *r* into the field, with zeros at the front. Then it moves the head on the third tape by one field to the left or right, or not at all, as *D* says. If this field was never used, its cells are blank, and *U* writes *k* zeros first.
5. If *U* comes to # without finding a rule, the state becomes 2, that is, *no*.
6. After each step, *U* looks at the second tape. If the state is 1, it stops in *yes*. If it is 2, it stops in *no*.
7. By induction on the number of steps, the second and the third tape always describe the situation of $`M_c`$. So *U* gives the same answer, or runs forever, too.
8. *Time.* Let *c* and Σ be fixed. Then *k* has a fixed upper bound. The preparation goes over *w* a fixed number of times, and it writes *k* digits for each letter. This takes at most a constant times (*n* + 1) steps. For each step of $`M_c`$, *U* reads the code once, and for each rule it compares at most a fixed number of digits. This is a constant number of steps, because *c* is fixed.

</div>

<figure>
<img src="../figures/fig13-2.svg" width="680" alt="Three tapes of the universal machine. The code, with the third rule marked. The state, 0. The tape of the simulated machine, in fields with two digits: 10, 01, 10, 10, and a new blank field 00 under the head.">
<figcaption><b>Figure 13.2</b> The universal machine, while it runs the machine of Figure 13.1 on 1011, after four steps. The state is 0, and the head sees the blank. The third rule is the right one.</figcaption>
</figure>

By Theorem 12.4, one tape is enough for *U*, too. Look at what this means. *U* has a fixed number of states and a fixed number of symbols. But it runs machines with a million states. The complexity is in the *text*, not in the machine.

You know such machines. An interpreter for Python is a program that reads the text of a program and does what it says. And a processor reads instructions from the memory, one after the other. Neither of them must be built again when somebody has a new idea. *Software* is possible because universal machines exist.

### Check yourself

1. Why can *U* not simply store the state of $`M_c`$ in its own state?
2. $`M_c`$ runs forever on *w*. Could we improve *U* so that it notices this and says so?

<details><summary>Answers</summary>

1. *U* has a fixed number of states, and $`M_c`$ may have more. So *U* must write the number of the state on a tape.
2. Sometimes, for example if the same situation comes twice. The next section shows that no improvement works in every case.

</details>

## 13.3 What no machine can do

In Section 1.4, we proved the halting problem undecidable, for C programs. Now we can do it without any language. We use the same trick as Cantor did (Theorem 3.15): a table, and its diagonal.

Write all machines $`M_c`$ below each other, and all words *c* in the head of the table. In each field, write whether $`M_c`$ accepts this word. Look at the diagonal: there, each machine gets its own code.

<figure>
<img src="../figures/fig13-3.svg" width="680" alt="A table with five machines as rows and their five codes as columns. The diagonal says yes, no, yes, yes, no. The last row is the opposite: no, yes, no, no, yes.">
<figcaption><b>Figure 13.3</b> Five machines and their five codes. The answers come from a program. A dot means "not accepted": the machine says no or runs forever. The last row is the opposite of the diagonal. It differs from each row in at least one field.</figcaption>
</figure>

<div class="thm" id="thm-13-3" data-status="proved" data-uses="12.4 13.1">

**Theorem 13.3 (the diagonal).** Let DIAG be the set of all words *c* over the eight signs such that $`M_c`$ does *not* accept *c*. No Turing machine recognizes DIAG.

</div>
<div class="proof">

*Idea.* A machine for DIAG would be one of the rows. But DIAG differs from each row on the diagonal.

1. Suppose that a machine recognizes DIAG. By Theorem 12.4, we may assume that it has one tape. We number the eight letters of its input alphabet as we agreed, from 1 to 8. Let *d* be its code. So the machine is $`M_d`$.
2. Is *d* in DIAG? Suppose it is. Then $`M_d`$ accepts *d*, because $`M_d`$ recognizes DIAG. But then *d* is not in DIAG, by the definition of DIAG.
3. Suppose *d* is not in DIAG. Then $`M_d`$ does not accept *d*. But then *d* is in DIAG, by the definition.
4. Both cases are impossible. So no machine recognizes DIAG.

</div>

DIAG looks artificial. But two questions that everyone would like to answer are at least as hard.

<div class="thm" id="thm-13-4" data-status="proved" data-uses="12.4 13.1 13.2 13.3">

**Theorem 13.4 (acceptance and halting).** Let ACCEPT be the set of all pairs *c*#*w* such that $`M_c`$ accepts *w*. Let HALT be the set of all pairs *c*#*w* such that $`M_c`$ stops on *w*. Both are recognizable, and both are undecidable.

</div>
<div class="proof">

*Idea.* Whoever could decide one of them could decide DIAG.

1. *Recognizable.* The universal machine recognizes ACCEPT. Change *U* so that it says yes whenever the machine $`M_c`$ stops, in *yes* or in *no*. If *c* is not a code, $`M_c`$ has no rules and stops at once, so the changed machine says yes. It says no only if the input is not a pair. This machine recognizes HALT.
2. *ACCEPT is undecidable.* Suppose that a machine *A* decides it. Build a new machine: for the input *c*, write *c*#, and behind it the numbers of the signs of *c*. Run *A* on this. Say yes if *A* says no, and no if *A* says yes. This always stops. It says yes if and only if $`M_c`$ does not accept *c*. So it decides DIAG, against Theorem 13.3.
3. *HALT is undecidable.* Suppose that a machine *H* decides it. Then this machine decides ACCEPT: for the input *c*#*w*, run *H*. If it says no, say no: a machine that does not stop does not accept. If it says yes, run *U* on *c*#*w*. This stops, and we give its answer. This contradicts step 2.

</div>

What have we gained over Chapter 1? There, one could still hope for a better language. Now, by Chapter 12, the theorem holds for RAM programs and for machines with many tapes or with guesses, too. If the Church-Turing thesis is right, it holds for every method that one can carry out step by step.

**A common mistake.** "The theorem says that we can never know whether a program stops." No. It says that no *single* method is right for *all* programs. For one given program, a simple argument may be enough. (See question 12.)

### Check yourself

1. In step 2 of Theorem 13.4, why must *A* always stop? What would go wrong if *A* only recognized ACCEPT?
2. In Figure 13.3, the last row is the beginning of DIAG. Where would a machine for DIAG have to be in the table?

<details><summary>Answers</summary>

1. If *A* never answers, our new machine never answers. But for these inputs, it should say yes. So we could not exchange yes and no. (And *U* does recognize ACCEPT. So there must be an obstacle here.)
2. In some row, because all machines are in the table. On the diagonal of this row, the field would have to be the opposite of itself.

</details>

## 13.4 Two half answers make a whole one

A machine that recognizes a language gives half an answer: it finds every "yes", but it may be silent for "no". What if we also have a machine that finds every "no"?

<div class="thm" id="thm-13-5" data-status="proved" data-uses="12.2 12.3 12.4">

**Theorem 13.5 (both sides).** A language *L* is decidable if and only if both *L* and its complement are recognizable.

</div>
<div class="proof">

*Idea.* Run both machines at the same time. One of them will answer.

1. Suppose *L* is decidable. The machine that decides *L* also recognizes it. Exchange *yes* and *no*: the new machine decides the complement, because the old one always stops. So the complement is recognizable, too.
2. Now let *A* recognize *L*, and let *B* recognize the complement. A machine with two groups of tapes copies the input. Then it makes one step of *A*, one step of *B*, one step of *A*, and so on. If one of them has stopped, only the other one goes on.
3. If *A* comes to *yes*, the new machine says yes. If *B* comes to *yes*, it says no.
4. Each word is in *L* or in its complement. So *A* or *B* accepts it, after finitely many steps. So the new machine always stops. Its answer is right, because *A* accepts only words of *L*, and *B* accepts only words of the complement.
5. By Theorem 12.4, one tape is enough.

</div>

It is important that we take turns. If we ran *A* first and *B* afterward, we would never come to *B* when *A* runs forever.

<figure>
<img src="../figures/fig13-4.svg" width="680" alt="Bars for seven words: the steps of the machine A for an odd number of a, and of the machine B for an even number. For each word, exactly one bar ends, after one step more than the word has letters. The other one has no end.">
<figcaption><b>Figure 13.4</b> Two machines of the lab, for the words with an odd number of <i>a</i> and for all others. Each one runs forever when its answer would be no. For every word, one of the two bars ends, and the longer one does not matter.</figcaption>
</figure>

So we can say something about languages that no machine even recognizes. The complement of HALT is one of them. For HALT is recognizable. If its complement were recognizable, too, then HALT would be decidable, by Theorem 13.5. But it is not. In words: we can find out that a program *stops*, by waiting. But no method finds all programs that run *forever* without also naming some that stop.

<div class="thm" id="thm-13-6" data-status="proved" data-uses="12.4 13.4 13.5">

**Theorem 13.6 (combining).** (a) If *K* and *L* are decidable, so are *K* ∪ *L*, *K* ∩ *L*, and the complement of *L*. (b) If *K* and *L* are recognizable, so are *K* ∪ *L* and *K* ∩ *L*. But the complement of a recognizable language may be not recognizable.

</div>
<div class="proof">

*Idea.* Run one machine after the other where this is safe, and take turns where it is not.

1. *(a)* Save a copy of the input. Run both machines, one after the other. Both stop. Then combine the answers with "or" or "and". For the complement, exchange *yes* and *no*.
2. *(b), intersection.* Run the machine for *K*, and if it says yes, run the one for *L* on a saved copy of the input. A word in both is accepted by both. For other words, we never come to a second yes.
3. *(b), union.* Take turns, as in the proof of Theorem 13.5, and say yes if one of the machines says yes. If both have stopped in *no*, say no.
4. *(b), complement.* HALT is recognizable (Theorem 13.4). Its complement is not, as we have just seen.

</div>

<figure>
<img src="../figures/fig13-5.svg" width="680" alt="Two overlapping ovals: recognizable languages, and languages with a recognizable complement. The common part is the decidable languages, with a^n b^n c^n. HALT and ACCEPT are only in the first, their complements and DIAG only in the second, and N is outside of both.">
<figcaption><b>Figure 13.5</b> A map of the languages. "Both sides" together is exactly the decidable part. Question 7 shows that there are languages outside both ovals.</figcaption>
</figure>

### Check yourself

1. Is the complement of ACCEPT recognizable?
2. *K* is decidable, and *L* is recognizable. What do you know about the words that are in *L*, but not in *K*?

<details><summary>Answers</summary>

1. No. ACCEPT is recognizable, but not decidable. So by Theorem 13.5, its complement is not recognizable.
2. This is the intersection of *L* with the complement of *K*. The complement of *K* is decidable, so it is recognizable. So the set is recognizable, by (b).

</details>

## 13.5 Lists

There is another way to look at recognizable languages. Imagine a machine without input that prints words, one after the other, perhaps without end.

<div class="thm" id="thm-13-7" data-status="definition" data-uses="12.3">

**Definition 13.7 (enumerator).** An **enumerator** is a Turing machine with several tapes that begins with empty tapes. One of its tapes is for the output: the machine only writes there, from left to right, and it puts the sign # behind each word. The words that are followed by # at some time form the language that it **enumerates**. A word may appear more than once, and the machine may run forever.

</div>

<div class="thm" id="thm-13-8" data-status="proved" data-uses="3.14 12.2 12.4 13.7">

**Theorem 13.8 (recognizing and listing).** A language is recognizable if and only if some enumerator enumerates it.

</div>
<div class="proof">

*Idea.* To recognize a word, wait until it appears in the list. To make the list, run the recognizer on more and more words, for more and more steps.

1. *From a list to a recognizer.* Let *E* enumerate *L*. For the input *w*, a machine runs *E* on its other tapes. Each time *E* finishes a word, the machine compares it with *w*. If they are equal, it says yes. If *E* stops, it says no. If *w* is in *L*, it will appear. If not, it never appears, and the machine never says yes.
2. *From a recognizer to a list.* Let *M* recognize *L*. Put all words over Σ in the order of Theorem 3.14: short ones first, and words of the same length by the alphabet. Call them $`w_1, w_2, w_3, \ldots`$
3. The enumerator works in rounds. In round *n* = 1, 2, 3, ..., it runs *M* on each of the words $`w_1, \ldots, w_n`$, from the beginning, for *n* steps. If *M* accepts one of them within these *n* steps, it prints this word.
4. Each round is finite, because it has *n* words and *n* steps for each. So each round begins at some time.
5. It prints only words of *L*. And if $`w_i`$ is in *L*, then *M* accepts it after some number *s* of steps. In round *n* = max(*i*, *s*), the word $`w_i`$ is printed.

</div>

<figure>
<img src="../figures/fig13-6.svg" width="680" alt="A table with seven words as rows and seven steps as columns. The field in row i and column s has the number max(i, s), the round in which it is reached first. The words a, ab and ba get a yes.">
<figcaption><b>Figure 13.6</b> Rows are words, and columns are steps, for the machine for an odd number of <i>a</i>. A field with a number belongs to the round in which it is reached first. "yes" is the step in which the machine accepts. The word <i>b</i> never gets a "yes", but it does not hold up the others.</figcaption>
</figure>

This technique is called **dovetailing**: many endless jobs share one worker, and each job gets its next step after finitely many other steps. An operating system does something similar when many programs share one processor.

There is a third description, and you will meet its little sister, the class NP, in Chapter 20.

<div class="thm" id="thm-13-9" data-status="proved" data-uses="12.2 12.4">

**Theorem 13.9 (evidence).** A language *L* over Σ is recognizable if and only if there is a decidable language *R* with this property: a word *w* ∈ Σ\* is in *L* if and only if there is a word *t* over {0, 1} such that *w*#*t* is in *R*. (The sign # is not in Σ.)

</div>
<div class="proof">

*Idea.* The evidence is the number of steps after which the machine accepts.

1. Suppose *M* recognizes *L*. Let *R* contain all words *w*#*t* such that *t* is a binary number and *M* accepts *w* after at most *t* steps. *R* is decidable: run *M* for *t* steps, and then stop. And *w* is in *L* if and only if some *t* is large enough.
2. Now suppose *R* is decidable. For the input *w*, a machine goes through all words *t* over {0, 1}, short ones first, and checks whether *w*#*t* is in *R*. Each check stops. If it finds a *t*, it says yes. If there is one, it will be found.

</div>

So a language is recognizable if each of its words has *evidence* that a machine can check. (Textbooks such as [11] have this theorem as an exercise.) For "this program stops", the evidence is the number of steps. For "this statement has a proof", it is the proof. For "this program never stops", there cannot be such evidence in all cases, whatever you choose as evidence.

### Check yourself

1. In step 3 of Theorem 13.8, what goes wrong if we run *M* on $`w_1`$ until it stops, then on $`w_2`$, and so on?
2. The enumerator prints some words very often. How could you avoid this?

<details><summary>Answers</summary>

1. If *M* runs forever on $`w_1`$, we never come to $`w_2`$.
2. Keep a list of the words that were printed, and look there first. Or print $`w_i`$ only in the first round in which it is found: when *i* = *n*, or when *M* accepts in exactly step *n*.

</details>

## 13.6 Living with the limit

People still want tools that check programs. What can such a tool promise? It must be allowed to say "I do not know".

<div class="thm" id="thm-13-10" data-status="proved" data-uses="12.2 13.1 13.4">

**Theorem 13.10 (every checker has gaps).** Let a Turing machine *A* stop for every input. For each code *c*, it says "stops", "runs forever", or "unknown". Suppose it is never wrong about what $`M_c`$ does on the *empty* word. Then it says "unknown" for infinitely many codes *c*.

</div>
<div class="proof">

*Idea.* First, move the input into the machine. Second, finitely many gaps could be filled by a table.

1. *From a pair to a code.* Let *c*#*w* be a pair, *w* with *n* letters. We build a new code *c*′. Its machine begins with an empty tape. It writes the letters of *w* from right to left, with *n* new states. Then its head is on the first letter, and it goes on as $`M_c`$ does. For this, the old start state gets a new number, because 0 is now the start of the new machine. (If *c* is not a code, let *c*′ be the empty word. Otherwise, if *w* is empty, let *c*′ = *c*.) A Turing machine can do this rewriting.
2. So the machine of *c*′ stops on the empty word if and only if $`M_c`$ stops on *w*.
3. Suppose that *A* says "unknown" for only finitely many codes. For each of them, there is a correct answer. We do not know how to find it, but it exists. So there is a finite table with these codes and their correct answers.
4. Then this machine decides HALT: for *c*#*w*, calculate *c*′. If *c*′ is in the table, give the answer of the table. Otherwise, run *A* on *c*′, and give its answer. It always stops, and it is always right. This contradicts Theorem 13.4.

</div>

So you can improve a checker as often as you like. There will always be infinitely many cases left. But "infinitely many" does not mean "most", and it does not mean "the ones that you care about". In the lab, you write a checker for very small machines with two simple rules:

- If the same situation comes twice, the machine runs forever.
- Suppose that the machine began on the empty tape, and that in each of the last steps, the head entered a cell that was never visited before, always on the same side. If there were more such steps than the machine has states, it runs forever. For some state has come twice, each time on a new blank cell, with only blanks beyond. So everything repeats.

**Table 13.1** All machines with the two symbols 0 and 1 and with rules for each case. Each rule goes left or right. Each machine begins on the empty tape.

| states besides *yes* and *no* | machines | stop | longest run | run forever | found by the two rules |
|---|---|---|---|---|---|
| 1 | 144 | 96 | 1 step | 48 | 48 |
| 2 | 65,536 | 42,416 | 6 steps | 23,120 | 22,404 |

<figure>
<img src="../figures/fig13-7.svg" width="680" alt="Three space-time diagrams of machines with two states. The first comes back to the same situation. The second goes away to one side forever. The third goes back and forth, each time farther.">
<figcaption><b>Figure 13.7</b> Three machines with two states on an empty tape. Each row is the tape after one more step, and the frame is the head. The first two are found by the two rules. The third one also runs forever, but it goes back and forth, and each time a little farther.</figcaption>
</figure>

How do we know that the other 716 machines run forever? Nobody can find out by waiting. But one can prove it. We stay with the two symbols 0 and 1 and the empty tape. With two states, no machine that stops needs more than 6 steps. With three states, the limit is 21 steps, as Shen Lin and Tibor Radó proved in 1965 [4]. For five states, it is 47,176,870 steps. This was proved only in 2024, by an international group on the internet, and a computer checked the proof [5]. To do this, they had to treat all machines with five states that run forever, up to simple changes such as other names for the states. For larger numbers of states, no exact value is known.

### Check yourself

1. In step 3, we use a table although we cannot calculate it. Why is this allowed?
2. A colleague sells a checker that says "stops" or "runs forever" for every program and is right in 99.9 percent of all programs that your company has written. Does this contradict the theorem?

<details><summary>Answers</summary>

1. The theorem says that *no* machine decides HALT, whether we can find it or not. For the contradiction, it is enough that the machine with the table exists.
2. No. The theorem is about checkers that are never wrong. This one is sometimes wrong. And it speaks about all programs, not about those of your company.

</details>

## From idea to use

**The idea.** Turing's paper of 1936 describes the universal machine with all its rules, and it uses the diagonal to show that some questions about machines are undecidable [1]. Emil Post studied the recognizable languages for themselves in 1944. He called them *recursively enumerable*, and this name is still common. Theorem 13.5 is in his paper [2].

**The computer.** In 1945, John von Neumann wrote a report about a planned computer, the EDVAC. Its instructions are stored in the same memory as the numbers [3]. (The report names only him, but he had worked on the plans with the group of J. Presper Eckert and John Mauchly.) So a program is data, and one machine is enough for all programs.

**How small can a universal machine be?** Yurii Rogozhin gave one with 4 states and 6 symbols in 1996, among others [6]. (Its input must be written in a special form.) Such machines have no direct use. But they show that you need very little to get everything, and so also all the undecidable questions.

**Interpreters and virtual machines.** The universal machine is an everyday tool now. WebAssembly is a language for a machine that does not exist as hardware. Its standard defines the machine precisely, step by step [7]. Chrome, Edge, Firefox, and Safari contain programs that carry it out [12]. The program QEMU runs software for one kind of processor on another one [8]. To be fast, it translates pieces of the program instead of reading each instruction again and again. In theory, this changes only the constant factor of Theorem 13.2. In practice, it decides whether the tool is useful.

**Two methods at the same time.** The trick of Theorem 13.5 is useful even if both methods always stop. For hard problems, one often cannot say before which program will be fast. So one runs several of them in parallel, and takes the first answer. This is called an **algorithm portfolio** [9].

**Limits in products.** Because no perfect checker exists, tools choose among several ways. They say "unknown" in some cases. They forbid some programs that would be fine, as the eBPF checker of Chapter 12 does. They simply stop the program after some time. Or they accept that they are sometimes wrong.

**What is not used.** Enumerators are mostly a way to think. But taking turns between endless jobs is used in programs that search. The language miniKanren finds answers to logical questions in this way, so that one endless branch of the search does not block the others [13].

## Summary

- A Turing machine can be written as a word over eight signs. Every such word stands for a machine.
- One universal machine runs all others. For a fixed machine, it needs at most a constant times *n* + *T* + 1 steps, if it has several tapes.
- DIAG, the set of codes that their own machine does not accept, is not even recognizable. This follows from the diagonal of a table.
- ACCEPT and HALT are recognizable, but undecidable.
- A language is decidable if and only if it and its complement are recognizable. So the complement of HALT is not recognizable.
- Recognizable languages are those that a machine can list, and those whose words have evidence that can be checked.
- Every checker that is always right and always stops must say "unknown" for infinitely many codes.

This chapter leaves out the "degrees" of undecidable problems: some are harder than HALT, even for a machine that gets the answers for HALT for free. Advanced books such as [10] treat them. The next chapter shows how one undecidable problem leads to many others.

## Lab 13: One machine for all, and what it cannot see

**Goal.** Write a universal machine, and use it to combine, list, and check machines. **Time:** about 4 hours. You can stop after Part 3 and still have a complete exercise. **Files:** [lab-13.zip](https://leorium.com/toc/downloads/lab-13.zip). Unpack it, and open a terminal in its folder.

```bash
sh run.sh
```

**Part 1. Predictions (10 minutes).** Fill in `predict.h`.

**Part 2. A universal machine (75 minutes).** Write `universal`. It reads a code as in Definition 13.1 and an input, and it runs the machine for a limited number of steps. The given function `encode` turns the machine texts of Lab 12 into codes, so you can try your own machines.

**Part 3. Two half answers (30 minutes).** Write `decide`, as in the proof of Theorem 13.5. You get two machines. Each of them may run forever. Your function may not.

**Part 4. A list (45 minutes).** Write `enumerate`. It finds words that a machine accepts, although the machine runs forever on others.

**Part 5. A checker (60 minutes).** Write `checker`. It says STOPS, FOREVER, or UNKNOWN, and it must never be wrong. The test tries all 65,680 machines with one or two states, and a few larger ones. You must find all that stop, and at least 15,000 of the 23,120 that run forever.

**Questions to answer afterward.** (a) Your function `universal` looks through the code for each step. How could you make it faster, and why does this not change the theorem? (b) Your checker says STOPS only after it has seen the machine stop. After how many steps may it give up, for machines with two states, and how do you know this? (c) Find a third rule that catches some of the 716 machines that are left.

<details><summary>Solution and answers (open after trying)</summary>

```c
/* Read a binary number, and move the pointer behind it and behind the next sign. */
static int number(const char **p) {
    int v = 0;
    while (**p == '0' || **p == '1') v = 2 * v + (*(*p)++ - '0');
    if (**p) ++*p;
    return v;
}
/* A run that can be continued: the tape, the place of the head, and the state. */
typedef struct { const char *code; int *tape; long size, head, steps; int q; } Run;

static Run begin(const char *code, const char *input) {
    Run u = { .code = code, .size = 100 + 2 * (long)strlen(input) };
    u.tape = calloc((size_t)u.size, sizeof *u.tape);
    u.head = u.size / 4;
    for (long i = u.head; *input; i++) u.tape[i] = number(&input);
    return u;
}
/* One step: look for the rule in the code. Return 0 if the machine has stopped before. */
static int step(Run *u) {
    if (u->q == 1 || u->q == 2) return 0;
    const int see = u->tape[u->head];
    int next = 2;                                   /* no rule: go to "no" */
    for (const char *p = u->code; *p; ) {
        const int q = number(&p), s = number(&p), t = number(&p), w = number(&p);
        const char d = *p;
        p += 2;
        if (q != u->q || s != see) continue;
        u->tape[u->head] = w;
        u->head += d == 'R' ? 1 : d == 'L' ? -1 : 0;
        next = t;
        break;
    }
    u->q = next;
    u->steps++;
    if (u->head < 0 || u->head == u->size) {
        int *longer = calloc((size_t)(3 * u->size), sizeof *longer);
        memcpy(longer + u->size, u->tape, (size_t)u->size * sizeof *longer);
        free(u->tape);
        u->tape = longer; u->head += u->size; u->size *= 3;
    }
    return 1;
}
static char *binary(int v, char *to) {              /* write v, and return the place behind it */
    if (v > 1) to = binary(v / 2, to);
    *to = (char)('0' + v % 2);
    return to + 1;
}
void universal(const char *code, const char *input, long limit, Result *r) {
    Run u = begin(code, input);
    while (u.steps < limit && step(&u)) { }
    long first = 0, last = u.size;
    while (first < u.size && !u.tape[first]) first++;
    while (last > first && !u.tape[last - 1]) last--;
    char *o = r->out;
    for (long i = first; i < last; i++) { if (i > first) *o++ = ','; o = binary(u.tape[i], o); }
    *o = '\0';
    r->answer = u.q == 1 ? 1 : u.q == 2 ? 0 : -1;
    r->steps = u.steps;
    free(u.tape);
}
```

```c
int decide(const char *a, const char *b, const char *input) {
    Run u = begin(a, input), v = begin(b, input);
    while (u.q != 1 && v.q != 1) { step(&u); step(&v); }     /* one step of a, one step of b */
    const int yes = u.q == 1;
    free(u.tape); free(v.tape);
    return yes;
}
```

```c
/* Word number i in the order: the empty word, 1, 10, 1 1, 1 10, 10 1, ... Write i + 1 in binary and leave out the first digit. */
static void word(int i, char *out) {
    int bit = 1;
    while (2 * bit <= i + 1) bit *= 2;
    for (bit /= 2; bit; bit /= 2) {
        strcpy(out, (i + 1) & bit ? "10" : "1");
        out += strlen(out);
        if (bit > 1) *out++ = ',';
    }
    *out = '\0';
}
void enumerate(const char *code, int k, char words[][64]) {
    enum { MANY = 2000 };
    static Run run[MANY];
    int found = 0, n = 0;
    while (found < k) {                             /* round n: begin with word number n, then one step for each word so far */
        char w[64];
        if (n < MANY) { word(n, w); run[n] = begin(code, w); n++; }
        for (int i = 0; i < n && found < k; i++)
            if (step(&run[i]) && run[i].q == 1) word(i, words[found++]);
    }
    for (int i = 0; i < n; i++) free(run[i].tape);
}
```

```c
/* It never stops if (a) the same situation comes twice, or (b) the head enters new cells only, and always in one direction, for more steps than there are states:
   then some state has come twice, each time on a cell that was never visited, and all goes on like this. */
int checker(const char *code) {
    enum { STEPS = 60, WIDE = 2 * STEPS + 1 };
    int states = 3;
    for (const char *p = code; *p; ) {
        const int q = number(&p); number(&p);
        const int t = number(&p); number(&p);
        p += 2;
        if (q >= states) states = q + 1;
        if (t >= states) states = t + 1;
    }
    Run u = begin(code, "");
    static int old[STEPS][WIDE];
    static long oldhead[STEPS];
    static int oldq[STEPS];
    long low = 0, high = 0, place = 0;
    int right = 0, left = 0, answer = UNKNOWN;      /* how many steps in a row led to a new cell on this side? */
    for (int n = 0; n < STEPS && answer == UNKNOWN; n++) {
        for (int k = 0; k < WIDE; k++) { const long at = u.head - place + k - STEPS; old[n][k] = at >= 0 && at < u.size ? u.tape[at] : 0; }
        oldhead[n] = place; oldq[n] = u.q;
        for (int k = 0; k < n; k++)
            if (oldq[k] == u.q && oldhead[k] == place && memcmp(old[k], old[n], sizeof old[n]) == 0) answer = FOREVER;
        const long before = u.head, size = u.size;
        step(&u);
        if (u.q == 1 || u.q == 2) answer = STOPS;
        place += u.head - before - (u.size == size ? 0 : size);
        right = place > high ? right + 1 : 0;
        left = place < low ? left + 1 : 0;
        if (place > high) high = place;
        if (place < low) low = place;
        if (answer == UNKNOWN && (right > states || left > states)) answer = FOREVER;
    }
    free(u.tape);
    return answer;
}
```

The predictions are 6, 2, 1, and 144.

(a) Read the code once, and store the rules in a table with one field for each state and symbol. Then each step takes constant time, even for large machines. Real interpreters do such a translation, too. The theorem only says that *some* constant factor is enough. (b) After 6 steps. The table in Section 13.6 gives the limit, but this is a fact that was proved for these small machines. It does not come from watching. (c) For example, for a machine that began on the empty tape: look only at the moments when the head enters a new cell on the right side. If the machine is in the same state at two such moments, and between them it never went more than *k* cells to the left of the first of these two cells, and the *k* cells on the left of the head are the same at both moments, then everything repeats. The machine runs forever.

</details>

## Quiz 13

Allow 90 minutes, on paper. Questions 5, 6, 7, 9, and 10 are well-known exercises. Versions of them are in the textbooks [10] and [11].

1. A machine has the code `0,1:11,1,R;0,10:0,10,R;11,1:0,1,R;11,10:11,10,R;11,0:1,0,S;`. Which words over the letters 1 and 2 does it accept? What does it do with 1,2,1,1, and after how many steps does it stop?
2. How many words with exactly 10 signs are codes, in the sense of the first part of Definition 13.1? How many of their machines run forever on the empty word? Is there a shorter code whose machine runs forever on the empty word?
3. *Find the mistake.* "It is decidable whether $`M_c`$ accepts *w* within *t* steps, if *t* is given. So ACCEPT is decidable: try *t* = 1, 2, 3, and so on."
4. *Find the mistake.* "To recognize *K* ∪ *L*, run the machine for *K*. If it says no, run the machine for *L*." Give a language *L* and a machine for *K* = {*a*} for which this method is wrong.
5. An enumerator prints the words of an infinite language *L*, and each new word is longer than the one before, or has the same length and comes later in the alphabet. Prove that *L* is decidable. What about finite languages?
6. Prove that every infinite recognizable language contains an infinite decidable language.
7. Let *N* be the set of all words 0*x* with *x* in HALT and all words 1*x* with *x* not in HALT, where *x* is a word over the nine signs. Prove that neither *N* nor its complement is recognizable.
8. Prove: it is decidable, for given *c*, *w*, and *t* ≥ 1, whether the head of $`M_c`$ visits more than *t* different cells when it runs on *w*. (A run may go on forever.)
9. A **decider** is a code whose machine stops on every word. Prove that no enumerator prints only deciders and, for each decidable language over the eight signs, at least one decider for it.
10. A machine *M* recognizes a language that is not decidable. Prove that *M* runs forever on infinitely many words.
11. Suppose there were a Turing machine that computes a function *g* with this property: if a machine $`M_c`$ stops on the empty word, then it stops after at most *g*(*n*) steps, where *n* is the length of *c*. Prove that this is impossible.
12. *Find the mistake.* "HALT is undecidable. So there is a pair *c*#*w* for which no program can give the right answer."

<details><summary>Answers</summary>

1. State 0 means "an even number of 1 so far", and state 3 (that is 11) means "odd". At the blank, state 3 goes to *yes*. State 0 has no rule for the blank, so it goes to *no*. So it accepts the words with an odd number of the letter 1. The word 1,2,1,1 has three of them. The machine goes over four letters and then makes one more step: *yes* after 5 steps.
2. One rule needs at least 10 signs: four numbers, one direction, and five signs between them. So a word with 10 signs is one rule with four numbers from {0, 1}. The first number cannot be 1, because there are no rules for *yes*. So there are 1 × 2 × 2 × 2 × 3 = 24 codes. To run forever on the empty word, the rule must be for the case 0,0, and it must stay in state 0. If it writes 0, the machine runs forever for L, R, and S. If it writes 1, it runs forever for L and R, but for S, it then sees 1, and there is no rule. So there are 5 machines. A shorter code can only be the empty word, and its machine always stops.
3. The first sentence is true. But the method in the second one does not stop if $`M_c`$ never accepts *w*. So it recognizes ACCEPT, but it does not decide it.
4. The machine for *K* may run forever on words that are not in *K*. Then the machine for *L* is never started. For example, let the machine for {*a*} say yes for *a* and run forever on all other words, and let *L* = {*b*}. Then *b* is in *K* ∪ *L*, but the method never answers.
5. For the input *w*, wait until the enumerator prints *w* or a word that comes later in this order. Because *L* is infinite and there are only finitely many words before *w*, this happens at some time. If it was *w*, say yes. If it was a later word, *w* will never come, so say no. A finite language is always decidable (Theorem 1.2), but by another machine. The method above could wait forever after the last word.
6. Take an enumerator for the language. Build a new one: it prints the first word that it gets, and afterward it prints a word only if it is longer than all words that it has printed. Because the language is infinite, it contains words of any length, so there is always a next one. The new list is infinite, and its words become longer and longer. By question 5, its language is decidable. It is a part of the old one.
7. Suppose *N* is recognizable. Then the complement of HALT is recognizable, too: for the input *x*, run the machine for *N* on 1*x*. But this is not the case (Section 13.4). Now suppose the complement of *N* is recognizable. The word 0*x* is in the complement of *N* if and only if *x* is not in HALT. So again the complement of HALT would be recognizable.
8. Let *Q* contain 0, 1, 2, and all states in *c*. Let Γ contain 0 and all symbols in *c* or in *w*. Run $`M_c`$ on *w*, and count the visited cells. If there are more than *t*, say yes. If it stops, say no. The visited cells always lie next to each other. As long as there are at most *t* of them, a situation is given by the state, the place of the head among these cells, and their content. The other cells have not been changed. Look at the first *m* steps, and let *v* ≤ *t* be the number of cells visited so far. Then all situations so far are among |*Q*| × *v* × $`|\Gamma|^v`$ possible ones. If *m* is at least |*Q*| × *t* × $`|\Gamma|^t`$ and there are still at most *t* visited cells, then some situation has come twice, by the pigeonhole principle. Then the machine repeats itself forever and never visits another cell. So say no.
9. Suppose there is such an enumerator, and let $`d_1, d_2, d_3, \ldots`$ be its list. (It is infinite, because there are infinitely many decidable languages.) Put the words over the eight signs in the usual order $`w_1, w_2, \ldots`$ Let *K* contain $`w_i`$ if and only if the machine of $`d_i`$ does *not* accept $`w_i`$. *K* is decidable: for the input *w*, find its number *i*, wait for the *i*-th word of the list, and run its machine on *w*. It stops, because it is a decider. Give the opposite answer. So some $`d_i`$ in the list decides *K*. But it is wrong for $`w_i`$, a contradiction. (This is the diagonal again. So the set of all deciders is not recognizable.)
10. Suppose *M* runs forever on only finitely many words. Put them into a table. A new machine first looks into the table. If the word is there, it says no. Otherwise, it runs *M*, which stops. So the new machine decides the language, a contradiction.
11. With *g*, we could decide HALT: for *c*#*w*, calculate *c*′ as in the proof of Theorem 13.10. Calculate *g* for the length of *c*′, and run the machine of *c*′ on the empty word for so many steps. If it has not stopped by then, it never stops. So we always get the right answer, and this contradicts Theorem 13.4. So no function that a machine can compute is an upper bound for the longest runs.
12. For each single pair, one of two very short programs is right: the one that always says "yes", or the one that always says "no". We may not know which one, but it exists. "Undecidable" means that no single program is right for *all* pairs.

If you missed question 1 or 2, reread Section 13.1; for 3 and 12, 13.3; for 4, 7, and 10, 13.4; for 5, 6, and 9, 13.5; for 8, 12.1; and for 11, 13.6.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| universal Turing machine | 通用圖靈機 | undecidable | 不可判定的 |
| code (of a machine) | 編碼 | enumerator | 列舉器 |
| halting problem | 停機問題 | dovetailing | 交錯執行 |
| diagonal | 對角線 | interpreter | 直譯器 |
| complement | 補集 | virtual machine | 虛擬機器 |

## References

1. A. M. Turing, "On Computable Numbers, with an Application to the Entscheidungsproblem", *Proceedings of the London Mathematical Society* s2-42(1), 1937, pp. 230–265. [doi:10.1112/plms/s2-42.1.230](https://doi.org/10.1112/plms/s2-42.1.230). Sections 6 to 8.
2. Emil L. Post, "Recursively Enumerable Sets of Positive Integers and Their Decision Problems", *Bulletin of the American Mathematical Society* 50(5), 1944, pp. 284–316. [doi:10.1090/S0002-9904-1944-08111-1](https://doi.org/10.1090/S0002-9904-1944-08111-1).
3. John von Neumann, "First Draft of a Report on the EDVAC", 1945. Printed in *IEEE Annals of the History of Computing* 15(4), 1993, pp. 27–75. [doi:10.1109/85.238389](https://doi.org/10.1109/85.238389).
4. Shen Lin and Tibor Radó, "Computer Studies of Turing Machine Problems", *Journal of the ACM* 12(2), 1965, pp. 196–212. [doi:10.1145/321264.321270](https://doi.org/10.1145/321264.321270).
5. The bbchallenge Collaboration, "Determination of the Fifth Busy Beaver Value", 2025. [arXiv:2509.12337](https://arxiv.org/abs/2509.12337).
6. Yurii Rogozhin, "Small Universal Turing Machines", *Theoretical Computer Science* 168(2), 1996, pp. 215–240. [doi:10.1016/S0304-3975(96)00077-1](https://doi.org/10.1016/S0304-3975%2896%2900077-1).
7. World Wide Web Consortium, [*WebAssembly Core Specification*](https://www.w3.org/TR/wasm-core-2/). Opened in December 2026.
8. The QEMU Project, ["Translator Internals"](https://www.qemu.org/docs/master/devel/tcg.html), developer documentation. Opened in December 2026.
9. Carla P. Gomes and Bart Selman, "Algorithm Portfolios", *Artificial Intelligence* 126(1–2), 2001, pp. 43–62. [doi:10.1016/S0004-3702(00)00081-3](https://doi.org/10.1016/S0004-3702%2800%2900081-3).
10. Dexter C. Kozen, *Automata and Computability*, Springer, 1997, Lectures 31 and following.
11. Michael Sipser, *Introduction to the Theory of Computation*, 3rd edition, Cengage, 2013, Chapters 3 to 5.
12. ["Feature Status"](https://webassembly.org/features/), WebAssembly project page. Opened in December 2026.
13. Dmitry Rozplokhas, Andrey Vyatkin, and Dmitry Boulytchev, "Certified Semantics for Relational Programming", 2020. [arXiv:2005.01018](https://arxiv.org/abs/2005.01018).
