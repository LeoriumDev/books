# Chapter 24. Program proofs

Tomas reads `first_gap` again, the function that finds the first free time in a room. One comment in it makes him nervous:

```c
#include <string.h>
#include "gap.h"
#include "store.h"
#include "when.h"

int first_gap(const char *room, const char *day, int from, int length) {
    int start = from;
    const struct booking *b = NULL;
    while ((b = store_next(day, b ? b->id : 0)))
        if (strcmp(b->room, room) == 0 && overlap(start, start + length, b->from, b->to)) {
            start = b->to;
            b = NULL;                   /* The new time may overlap a booking that we have already passed. So look at all of them again. */
        }
    return start + length <= 24 * 60 ? start : -1;
}

```

"If a booking is in the way, it goes behind it and starts from the beginning. *Again.* Mina, can it happen that it starts from the beginning for ever?" Mina says no. "All tests end." Tomas has read Chapter 23 as well as you have. "All *tests* end. TLC would tell me that it ends for three bookings. I would like to know it for *all* days."

It sounds like too much. There are more possible days than atoms in the earth. No program can try them. But you know a way to say something about all triangles without looking at each one. It is called a proof. In this chapter, we prove that `first_gap` always ends, that the time is free, and that it is the first one. And a machine checks every step.

By the end you should be able to:

- ask a solver whether a formula holds for all numbers, and read its counterexample;
- calculate backward through a piece of program: what must hold before, so that something holds after?
- find the invariant of a loop, and the number that shows that it ends;
- say what a proof has proved, and what it has silently assumed;
- judge when a proof is worth its price.

You need contracts and invariants of loops (Sections 5.2 and 5.3). This is an extra chapter. Nothing in the core path depends on it.

## 24.1 A question about all numbers

### Trying is not enough

Begin with one line, the rule that has carried this book since Chapter 1. Two times overlap if

```text
a_from < b_to  and  b_from < a_to
```

Is this right? In Chapter 5, we compared it with a simple count of minutes, for many pairs of times. For *all* pairs within one day, there are 1,440⁴ combinations, about 4.3 million million. A fast computer needs about an hour for a thousand million per second. For all values of four `int`s, it is 2¹²⁸, and no computer will ever finish.

Now we do it differently. First we say what we *mean* by "overlap", in a second sentence that is as simple as possible: there is a minute that belongs to both. Then we ask a machine:

```text
; Two bookings, in minutes since midnight. Both end after they begin.
(declare-const a_from Int) (declare-const a_to Int)
(declare-const b_from Int) (declare-const b_to Int)
(assert (< a_from a_to))
(assert (< b_from b_to))

; what the program computes
(define-fun program () Bool (and (< a_from b_to) (< b_from a_to)))

; what we mean: there is a minute that belongs to both
(define-fun meaning () Bool
  (exists ((m Int)) (and (<= a_from m) (< m a_to) (<= b_from m) (< m b_to))))

; Is there a case in which they differ?
(assert (not (= program meaning)))
(check-sat)

```

This is **SMT-LIB**, a language for formulas. (SMT stands for *satisfiability modulo theories*: can these formulas be true, if we know the rules of numbers and arrays?) It looks strange, since the sign comes first: `(< a_from a_to)` is a_from < a_to. But it has only this one rule, and brackets decide everything. `declare-const` introduces a number that can be anything. `assert` says what must hold. `define-fun` gives a formula a name, and `exists` means "there is". `check-sat` asks the question.

Look at the last `assert`. We do not write "they are always equal". We write: they are *not* equal. The question to the machine is: **is there a counterexample?**

The program Z3 answers after a fraction of a second:

```text
unsat
```

`unsat` is short for *unsatisfiable*: there are no such numbers. Not in one day, not in a million years, none at all. The rule is proved.

### The other answer

Suppose somebody had written `<=` instead of `<`. Then Z3 says `sat`. With one more line, `(get-model)`, it shows numbers. Here they are, shortened:

```text
sat
((a_from (- 1))
 (a_to 0)
 (b_from (- 2))
 (b_to (- 1))
 (program true)
 (meaning false))

```

Booking A is from -1 to 0, and booking B from -2 to -1. They only touch, but the wrong rule says "overlap". (Negative minutes do not disturb Z3. Nobody has told it that a day begins at 0.)

<figure>
<img src="../figures/fig24-1.svg" width="680" alt="Horizontal: beginning of B, from 7 to 13. Vertical: end of B. The area where B overlaps A, 9 to 11, is beginning before 11 and end after 9. Nine tests are single points in it and around it.">
<figcaption><b>Figure 24.1</b> Booking A is fixed, from 9:00 to 11:00. Each point is a possible booking B. Tests look at single points. A proof is a statement about the whole area, up to its border. The two rules differ only on the border.</figcaption>
</figure>

A tool like Z3 is called an **SMT solver**. It comes from two old lines of research: programs that solve puzzles of "and", "or", "not", and methods for equations, arrays, and other things. It does not try numbers one by one. It calculates with the formulas themselves. For example, it can add two inequalities and see that the result contradicts a third one. It often needs milliseconds. But it cannot always answer. For some questions, it says `unknown`, or runs for ever. For formulas that multiply unknown whole numbers, it is even proved that no program can always answer.

### Check yourself

1. You want to prove that x² is never negative. What do you `assert`?
2. In `overlap.smt2`, somebody forgets the two lines that say that each booking ends after it begins. What will Z3 answer, and is it right?
3. A friend writes two assertions that contradict each other by mistake, and then asks. What does the friend get, and why is it dangerous?

<details><summary>Answers</summary>

1. `(assert (not (>= (* x x) 0)))`, or simply `(assert (< (* x x) 0))`. The answer must be `unsat`.
2. `sat`. For example, an empty booking from 10 to 10 inside another one from 5 to 15. The rule says "overlap", but no minute belongs to both. You know this hole from Section 5.4.
3. `unsat`, for every question. From a contradiction, everything follows. So one asks first *without* the question whether the assumptions alone are `sat`. It is the same idea as "never booked" in Section 23.5.

</details>

## 24.2 Backward through a program

### What must hold before?

A program is no formula. It changes things. How do we get from one to the other?

Take the contract in the notation of Tony Hoare, from Section 5.7: {P} C {Q}. If P holds and the piece of program C runs, then Q holds afterward. The trick is to go *backward*: take Q, and ask what must hold *before* C so that Q holds after it.

For an assignment, this is surprisingly easy. After `x = x + 1`, we want x ≤ 10. What must hold before? The new x is the old x + 1. So put `x + 1` in every place where the wish says `x`:

```text
{ x + 1 <= 10 }   x = x + 1;   { x <= 10 }
```

That is all: **replace the variable by the expression.** Many people first want to go forward: "x was 9, so now it is 10". But forward, you must remember an old and a new x. Backward, nothing new appears.

An example with three steps. This program swaps two numbers without a third variable. We want x = B and y = A at the end, if x = A and y = B was at the beginning. Read it from below:

<figure>
<img src="../figures/fig24-2.svg" width="680" alt="Backward: x = B and y = A. Before x = x - y: x - y = B and y = A. Before y = x - y: y = B and x - y = A. Before x = x + y: y = B and x = A.">
<figcaption><b>Figure 24.2</b> From the wish at the bottom to the condition at the top. Each step only replaces one variable. What comes out at the top is exactly what was given, so the program is right for all whole numbers. (In C, <code>x + y</code> can become too large, see Section 24.4.)</figcaption>
</figure>

### Four rules

Here are the rules for everything that has no loop. "Need(C, Q)" stands for what must hold before C.

| program | what must hold before, so that Q holds after |
|---|---|
| `x = e;` | Q, but with e in place of x |
| `C1; C2` | first go back through C2, then through C1: Need(C1, Need(C2, Q)) |
| `if (c) C1 else C2` | if c, then Need(C1, Q). If not c, then Need(C2, Q) |
| `check(p);` | p and Q |

`check` stands for everything that must be true at a place for other reasons: the index is inside the array, the divisor is not 0.

Edsger Dijkstra called the result the **weakest precondition** in 1975. *Weakest* means: it asks for nothing more than necessary. For the contract, there is now exactly one question left, and it contains no program any more:

> Does the precondition P imply Need(C, Q)?

And such questions we can give to Z3.

Let us do one by hand. "The larger one": `if (a > b) m = a; else m = b;`, and afterward m ≥ a and m ≥ b. The rule for `if` gives: if a > b, then a ≥ a and a ≥ b. If not a > b, then b ≥ a and b ≥ b. Both are true for all numbers. The program is proved, and it was no thinking at all, only replacing.

### Check yourself

1. Calculate Need(`x = 2 * x; x = x + 3;`, x > 10).
2. Calculate Need(`if (x < 0) x = -x;`, x ≥ 0). (Without `else`, nothing happens in the other case.)
3. Why does the rule for assignments fail in C if `x` and `*p` can be the same variable?

<details><summary>Answers</summary>

1. Backward: first x + 3 > 10, then 2x + 3 > 10, so x > 3.5. For whole numbers, x ≥ 4.
2. If x < 0, then -x ≥ 0. If not x < 0, then x ≥ 0. Both are always true, so nothing is needed. (For an `int` in C, there is one exception, the smallest one. See Section 24.4.)
3. After `x = 5`, the value of `*p` has changed as well, but the letters `*p` contain no x that could be replaced. Tools for C must know which pointers can point to the same place. This is a large part of their difficulty.

</details>

## 24.3 Loops

### The one thing that a machine needs from you

With a loop, going backward does not end. Before the last round? Before the one before that? Nobody knows how many rounds there are. So we need one sentence that holds before *each* round: the invariant I from Section 5.3. Then the loop falls apart into pieces without a loop:

<figure>
<img src="../figures/fig24-3.svg" width="680" alt="Before the loop, then the invariant I. From I, if the condition holds, the body, and back to I with a smaller variant. From I, if the condition does not hold, to the wish.">
<figcaption><b>Figure 24.3</b> A loop is cut open at one place, where the invariant stands. Four small proofs remain, and none of them contains a loop.</figcaption>
</figure>

1. **At the beginning:** what comes before the loop makes I true.
2. **A round keeps it:** if I and the condition c hold, then after the body, I holds again.
3. **After the loop:** if I holds and c does not, then we have what we want.
4. **It ends:** there is a whole number that is never negative while the loop runs, and gets smaller with each round. It is called the **variant**.

Backward calculation does the rest. Everything after the invariant is work for the machine. But the invariant itself must come from a human being, or from a good guess.

### How to find an invariant

Take a simple loop. It finds the latest end of n bookings, or `open` if this is later:

```c
int last = open;
for (int k = 0; k < n; k++)
    if (to[k] > last) last = to[k];
```

One thing that we want at the end: `last` is not before any of the n ends. (This wish is not complete. Do you see what is missing? Section 24.4 comes back to it.) Now the most useful trick: **take the wish, and replace the end by the present.** In the middle of the work, the wish is true for the first `k` bookings instead of all `n`:

> I: `last` is not before any of the first k ends, and 0 ≤ k ≤ n.

At the end, k = n, and I becomes the wish. The variant is n - k, the number of bookings that are left. (The part 0 ≤ k ≤ n looks boring. But without it, nobody knows that `to[k]` is inside the array.)

If you do not see the wish in an unfinished state, watch the loop: write down all variables for three rounds, and ask what stays the same.

### `first_gap`

Now the real one. Let `start` be the time that we are thinking about, and k the number of bookings that we have passed since the last jump. We want two things at the end:

- **free:** no booking is in the way of [`start`, `start + length`);
- **first:** each earlier time, from `from` on, has a booking in its way.

What is true in the middle? For "free", the trick works again: none of the first *k* bookings is in the way. And "first" is true all the time! We never skip a time without a reason:

<figure>
<img src="../figures/fig24-4.svg" width="680" alt="Bookings: 1 from 13 to 14, 2 from 10 to 12, 3 from 16 to 18. Search for 2 hours from 9. 9 to 11 meets booking 2, so jump to 12. 12 to 14 meets booking 1, so jump to 14. 14 to 16 is free.">
<figcaption><b>Figure 24.4</b> A search for two hours, from 9:00. Booking 2 is in the way, so the search jumps from 9:00 to 12:00. All times in between are lost for the same reason: whoever starts there also runs into booking 2.</figcaption>
</figure>

Why is each time s between the old start and the end of booking b blocked by the same b? s is before the end of b. And b begins before start + length, so also before s + length. That is the overlap rule. This argument is the heart of the function, and it stood nowhere in the code.

Does it end? n - k does not always get smaller, since a jump sets k back to 0. That was Tomas' fear. But a jump goes *forward*: b is in the way, so `start` is before the end of b, and the new start is later than the old one. And never later than the last end of all bookings. So there are only so many jumps, and between two jumps, only n steps. As one number, with "last" for the latest end:

> (last - start, or 0 if this is negative) · (n + 1) + (n - k)

A jump makes the first part smaller by at least n + 1, and the second one larger by at most n. All other rounds make the second part smaller by 1.

We wrote the loop, the wish, and the invariant into a file, and let a small program calculate backward with the rules from this chapter. You will write this program in the lab. Z3 checked the four parts in less than a second:

```text
at the beginning: proved
a round keeps the invariant: proved
after the loop: proved
each round comes closer to the end: proved

```

"Now I know it," says Tomas. "For every day and any number of bookings."

And what if somebody makes a mistake? We replaced `start = b->to` by `start = start + 1`, so that the search goes minute by minute. That is slower, but not wrong, and all four parts are still proved. Then we tried `start = b->to + 1`. Now "a round keeps the invariant" fails. If a booking ends at 12:00, the search jumps to 12:01, and 12:00 was skipped without a reason. A test finds this only if it asks whether the time is really the *first* one.

### Check yourself

1. Find the invariant for `s = 0; for (i = 0; i < n; i++) s = s + a[i];`.
2. The contract of `first_gap` needs "each booking ends after it begins". Where exactly in the proof of the end do we use it?
3. For a loop, somebody proves parts 1, 2, and 3, but not part 4. What has been proved?

<details><summary>Answers</summary>

1. s is the sum of the first i elements, and 0 ≤ i ≤ n.
2. Not where one expects it. A jump goes forward because `start < b->to`, and this comes from the overlap rule, not from this condition. The proof of the end works without it. The condition is needed for the *meaning* of the overlap rule (Section 24.1): only then does "in the way" mean that a minute belongs to both.
3. *If* the loop ends, the result is right. This is called partial correctness. `while (1);` satisfies every contract in this sense.

</details>

## 24.4 What has been proved?

### Numbers without an end

In Section 5.3 you read of a binary search that was proved in a textbook, and was wrong anyway for twenty years, because `(low + high) / 2` can be too large. The proof was not wrong. It was about whole numbers, which have no end. An `int` has 32 bits [1].

Our own proof has the same hole! `Int` in SMT-LIB is a mathematical number. For `slot`, this does no harm: before the function is called, all times and lengths have been checked, and none is above 1,440 minutes. With a length of two thousand million, `start + length` would be too large, and the answer could be wrong. For the middle of a search, let us look closely. Z3 can also calculate as the processor does, with 32 bits:

```text
; int has 32 bits. bvadd, bvsub, and bvsdiv calculate as the processor does, bvslt and bvsle compare numbers with a sign.
(declare-const lo (_ BitVec 32))
(declare-const hi (_ BitVec 32))
(assert (bvsle #x00000000 lo))
(assert (bvslt lo hi))
(define-fun mid () (_ BitVec 32) (bvsdiv (bvadd lo hi) #x00000002))

; Is there a case in which mid is not between lo and hi?
(assert (not (and (bvsle lo mid) (bvslt mid hi))))
(check-sat)
(get-model)

```

```text
sat
((lo #x793473c0)
 (hi #x7b183840)
 (mid #xfa265600))

```

As decimal numbers: lo = 2,033,480,640 and hi = 2,065,184,832. Their sum needs more than 31 bits, and the processor gets -196,301,824. (The C standard does not even promise this. A signed number that gets too large is undefined behavior, and the compiler may do anything.) The middle would be at -98,150,912. With `lo + (hi - lo) / 2`, Z3 answers `unsat`. This is a proof for all of the more than two million million million pairs, with all their bits. The smallest `int` is another trap: -2,147,483,648 has no positive partner, so `-x` is too large as well.

<figure>
<img src="../figures/fig24-5.svg" width="680" alt="Whole numbers: lo, hi, and lo + hi on a line. int: a ring, where lo + hi lands among the negative numbers.">
<figcaption><b>Figure 24.5</b> Whole numbers are a line without an end. For the processor, an <code>int</code> is a ring: whoever goes too far to the right comes back from the left.</figcaption>
</figure>

### The rest that one must believe

A proof says: *if* the assumptions hold, the contract holds. So each proof has a list of what one still has to believe:

- **The contract** says what we want. In Section 24.3, the wish for "latest end" was not complete. It did not say that `last` is one of the ends, or `open`. So a function that returns a time one hour after everything would be proved as well.
- **The model of the machine** is right: numbers, memory, the order in which two threads write.
- **The code is the one that was proved.** We have copied the loop of `first_gap` by hand into the language of our prover, with arrays instead of `store_next`.
- **The tools** are right: the prover, the compiler, the processor.

How strong is this in practice? There are few areas where one can measure it so well.

**A kernel.** In 2009, a group in Sydney finished the proof of seL4, an operating system kernel with 8,700 lines of C. The C code does what a specification says. They assumed that the compiler and the hardware are right, and also about 600 lines of assembler and 1,200 lines of C that start the machine. Before, students had used the kernel, and somebody had adapted it to another processor. This had brought up 16 faults. The work on the proof found 144 more [2].

**A compiler.** The researchers of Csmith wrote random C programs for years and found faults in every compiler that they tried. One compiler, CompCert, has a proof for its middle part. After six years of computer time, they had found no fault in the proved part, while they had found some in parts that were not proved [3].

**Three distributed systems.** In 2017, a group searched for faults in three systems whose code had been proved. They found 16. None was in the proved protocols. They sat at the *borders*: 11 in the small layer that talks to the network and the drive, 3 in the tools, and 2 in a specification and an example [4].

<figure>
<img src="../figures/fig24-6.svg" width="680" alt="CompCert: 0 faults in the proved middle part, some in the parts around it. Three distributed systems: 0 in the proved protocols, 11 in the layer to network and drive, 3 in tools, 2 in specification and examples.">
<figcaption><b>Figure 24.6</b> Where faults were found, in proved programs. The proof holds what it promises. The faults have moved to its borders.</figcaption>
</figure>

**Evidence: medium.** The grade is for one statement: a proof really keeps faults out of the part that it covers. Two groups that had not written the proofs searched hard, in four different programs, and found nothing there. But there are few such programs, and very careful people write them. The studies also do not say whether the price was right.

### Check yourself

1. For the parts of `first_gap`, name one more assumption that our proof makes about `store_next`.
2. A company writes: "Our app is mathematically proved." Ask three questions.

<details><summary>Answers</summary>

1. For example: it gives each booking of the day exactly once, in a fixed order, and nobody changes the list during the search.
2. What exactly was proved (which contract)? For which part of the code? What was assumed about the rest: compiler, libraries, network, the people who use it?

</details>

## 24.5 From pencil to today

### A short history

**1949 to 1969.** Alan Turing already showed how to check a program with sentences between its steps. Robert Floyd (1967) and Tony Hoare (1969) made a system out of it. The proofs were written with a pencil, and people checked them. You have seen how well this works (Section 5.3).

**1970s and 1980s.** Dijkstra taught to develop the program and its proof *together*, hand in hand. Good as an education. In companies, hardly anybody did it.

**From 2000 on.** The solvers became much faster. Now a tool could calculate backward, as in this chapter, and give the small questions to Z3 (published in 2008). Languages such as **Dafny** are built around this. You write contract and invariants beside the code, and the editor underlines what is not proved. For C, Frama-C works in this way. For the largest proofs, such as seL4, people guide a **proof assistant** (Isabelle, Lean, Rocq) by hand, step by step.

### The price

For seL4, the group counted honestly. Design and code took 2.2 person-years. The proof took about 20, of which 11 were for the kernel itself, and the rest for tools that others can use again. 8,700 lines of C stand opposite 200,000 lines of proof [2].

<figure>
<img src="../figures/fig24-7.svg" width="680" alt="Design and code 2.2 person-years. Proof of the kernel 11. Tools for proofs 9.">
<figcaption><b>Figure 24.7</b> The effort for seL4 in person-years. For a kernel on which everything else in a machine relies, this may be cheap. For a program that books rooms, it is not.</figcaption>
</figure>

Therefore a middle way is popular today. Amazon's language Cedar decides who may do what in a cloud service. Its developers wrote the program *twice*: a short model in the language Lean, and the fast one in Rust. About the model, they prove things. The proofs found 4 faults in one part of the design. Then the machine makes millions of random requests and compares the fast program with the model, as in Section 21.4. Such comparisons found 10 more faults, and random tests of other properties, without the model, 11 [5]. The proof made sure that they compared with something right. **Evidence: weak.** It is a report by the developers about one project, and nobody counted what tests alone would have found.

### When does it pay?

- A small core that everything relies on: rights, encryption, money, a file format, a scheduler.
- The contract is much simpler than the code. For "sorted" and "free time", this is true. For "a nice page", there is no contract.
- A fault is expensive, and tests can only try a tiny part.

For everything else, take the *ideas* without the proof. Write the contract. Say the invariant in a comment. Ask why a loop ends. Mina adds two lines to `first_gap`:

```c
/* Always true here: no booking up to b is in the way of start, and each time from `from` until start has one in its way.
   It ends: start only grows, and never beyond the latest end of a booking. */
```

It cost two minutes, and the next Tomas does not have to be nervous.

### What a machine may do here

Proofs and language models fit together better than almost anything else in this book. A model may guess an invariant, and it does not matter whether it "hallucinates". The solver says yes or no, and cannot be persuaded. In a test from September 2025, nine models got thousands of specifications and had to write the program *and* its proof. In one language for proofs, the best model solved 67% of the tasks, in another one 18%. If only the proof was missing, the best rate had grown from 68% to 89% within about a year [6]. **Evidence: medium.** The number of tasks is large, and the judge is a machine. But most tasks are small, like exercises in programming contests.

So what remains for you? The contract. The same group read some of the solved tasks by hand. About 9% of the specifications were too weak, and another 15% had been translated badly from other languages. A solver never notices this. And watch the back doors: every such tool has a command that means "believe me", often called `assume`. After `assume(false)`, everything is proved. A gate must refuse these words.

### Limits

Our prover knows nothing about pointers, function calls, recursion, or two threads. Real tools do, and each of these makes the invariants longer. A proof also says nothing about time and memory: `first_gap` is proved, and with a million bookings it is still slow. And when the program changes, the proof must change, too. For seL4, small local changes were cheap, and new features that touch many old ones were expensive [2].

## Summary

- To prove something for all numbers, ask a solver for a counterexample. `unsat` means that there is none.
- Go backward: for an assignment, replace the variable by the expression. So a program and a wish become one formula.
- A loop needs an invariant from you. Four small proofs then remain: beginning, one round, after the end, and that it ends.
- To find an invariant, take the wish and replace "all" by "those that we have seen".
- A number that is never negative and gets smaller with each round shows that a loop ends.
- A proof is about its assumptions: the contract, the model of the machine, the tools. In proved programs, faults were found at these borders.
- Proofs pay for a small core with a simple contract. The ideas pay everywhere.

## Lab 24. A small prover

You write the heart of a prover, and then you let it prove three functions. It takes about 150 minutes. You need Z3 (`README.md` tells you how to get it). Download [lab-24.zip](https://leorium.com/software-engineering/downloads/lab-24.zip) and run `sh run.sh`. 0 of 10 checks pass before you start.

1. **The rules** (60 minutes): `rules.c`. Write `replace` and then `needed`, one kind of statement after the other. Programs and formulas are the same thing here: lists in brackets. The checks contain right programs that must be proved, and wrong ones where something must stay open.
2. **`before`** (30 minutes): the binary search from Section 5.3. Find the invariant and what gets smaller.
3. **`first_gap`** (30 minutes): the function of `slot`. Section 24.3 has all ideas. You only need to write them down precisely.
4. **`latest_end`** (30 minutes): here you also write the contract. Six wrong programs must not satisfy it.

<details><summary>Hints</summary>

- `replace` goes through a list and all lists in it. Only whole words count.
- For `do`, begin with the last statement. A function that calls itself with the rest of the list helps.
- "Smaller than before" speaks about two moments. Give the old value a new name, and say: for all numbers with this name, if the variant has this value now, then after the body it is smaller.
- The three questions about a loop stand alone. What was true before the loop is known in them only if the invariant or `requires` says it.
- Read the examples of Z3. If one looks impossible, such as k = -1, then your invariant does not forbid it.
- `(ite c x y)` is `c ? x : y` in formulas.
- The conditions in `requires` hold everywhere, since they speak only about variables that never change. You need not repeat them.

</details>

## Quiz 24

1. What is the difference between "Z3 found no counterexample after ten seconds" and `unsat`?
2. Calculate Need(`t = x; x = y; y = t;`, x = B and y = A) step by step.
3. Calculate Need(`if (n % 2 != 0) n = n - 1;`, n is even).
4. **Find the invariant** and the variant: `i = 0; p = 1; while (i < n) { p = p * 2; i = i + 1; }`, with the wish p = 2ⁿ, for n ≥ 0.
5. The loop `while (low < high)` of the binary search sets `low = middle` by mistake. Which of the four parts fails? Give a small example.
6. For the binary search, a student proves only this contract: "afterward, 0 ≤ lo ≤ n". Name a wrong program that satisfies it.
7. **Calculate.** 1,440⁴ combinations at 10⁹ per second. How many minutes? And for the 2⁶⁴ pairs of two `int`s, how many years?
8. **Find the flaw.** "seL4 has a proof, so a computer with seL4 cannot be hacked."
9. Why can one accept an invariant from a language model without understanding it, but not a contract?
10. In which of these would you write a proof, and in which only an invariant as a comment? (a) the function that decides whether a group may cancel a booking, (b) a script that you use once, (c) the free list of a memory allocator.

<details><summary>Answers</summary>

1. The first one means "I do not know". The second one means that there is certainly none.

2. Before `y = t`: x = B and t = A. Before `x = y`: y = B and t = A. Before `t = x`: y = B and x = A. That is what is given at the beginning.

3. If n is odd, then n - 1 is even. If n is even, n is even. Both are always true, so nothing is needed. (With `n % 2 == 1`, this would be wrong in C: for n = -3, the rest is -1, and n stays odd.)

4. p = 2ⁱ and 0 ≤ i ≤ n. The variant is n - i.

5. Part 4, it need not end. With low = 3 and high = 4, the middle is 3. If `a[3] < x`, then low stays 3 for ever. The other three parts still hold.

6. For example `lo = 0;` without any search.

7. 4.3 · 10¹² / 10⁹ = 4,300 seconds, about 72 minutes. 2⁶⁴ / 10⁹ is 1.8 · 10¹⁰ seconds, about 585 years.

8. The proof is about the kernel, under assumptions about compiler, hardware, and assembler. The programs on top can have holes. Somebody can choose a bad password. And perhaps the specification does not forbid what the attacker does.

9. The solver checks the invariant: a wrong one makes the proof fail. Nobody checks the contract. It is the question itself.

10. (a) A proof can pay: a small core with a clear contract, and much depends on it. (b) Neither. (c) At least the invariant, and with many users a proof. A fault there destroys the memory of all others.

If you missed question 1 or 7, reread Section 24.1. For questions 2 and 3, reread Section 24.2, for questions 4 and 5, Section 24.3, and for questions 6, 8, 9, and 10, Sections 24.4 and 24.5.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| proof | 證明 | loop invariant | 迴圈不變式 |
| SMT solver | SMT 求解器 | variant | 變式 |
| satisfiable | 可滿足的 | partial correctness | 部分正確性 |
| weakest precondition | 最弱前置條件 | proof assistant | 證明輔助器 |

## References

1. J. Bloch, ["Extra, Extra - Read All About It: Nearly All Binary Searches and Mergesorts are Broken"](https://research.google/blog/extra-extra-read-all-about-it-nearly-all-binary-searches-and-mergesorts-are-broken/), June 2, 2006.
2. G. Klein and others, ["seL4: Formal Verification of an OS Kernel"](https://www.sigops.org/s/conferences/sosp/2009/papers/klein-sosp09.pdf), SOSP 2009.
3. X. Yang, Y. Chen, E. Eide, and J. Regehr, ["Finding and Understanding Bugs in C Compilers"](https://users.cs.utah.edu/~regehr/papers/pldi11-preprint.pdf), PLDI 2011.
4. P. Fonseca, K. Zhang, X. Wang, and A. Krishnamurthy, ["An Empirical Study on the Correctness of Formally Verified Distributed Systems"](https://www.cs.purdue.edu/homes/pfonseca/papers/eurosys2017-dsbugs.pdf), EuroSys 2017.
5. C. Disselkoen and others, ["How We Built Cedar: A Verification-Guided Approach"](https://arxiv.org/abs/2407.01688), FSE Companion 2024.
6. ["A Benchmark for Vericoding: Formally Verified Program Synthesis"](https://arxiv.org/abs/2509.22908), September 2025.
