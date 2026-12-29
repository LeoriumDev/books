# Chapter 23. Program verification

You test a program with 20 inputs, and all results are right. What do you know now? You know that the program is right for 20 inputs.

In June 2006, Joshua Bloch, who had written the binary search in the Java library, published a report about it. In this short piece of code, there had been an error for about nine years [1]. For all these years, nobody had reported it, because it needs an array with about a billion elements. The same error was in a book about good programming, whose author had proved the method to be right. (The proof was about whole numbers. The machine has only 32 bits.)

Can we do better than testing? Chapter 14 says that no program can answer all questions about programs. This chapter shows what is still possible. The programmer gives a small hint for each loop, and a program does the rest: it proves that the result is right for *all* inputs, or it shows an input that breaks the proof. The engine for this is the SAT solver of Chapter 22.

By the end of the chapter you should be able to:

- say exactly what "this program is right" means;
- prove a program with the rules of Hoare, and prove that the rules themselves are right;
- find an invariant for a simple loop, and show that the loop ends;
- translate a program with 8-bit numbers into clauses, and find its errors with a SAT solver;
- say what is proved about a verified system, and what is only assumed.

You need Chapters 13, 14, 20, and 22.

## 23.1 What does "right" mean?

We use a very small language. Its name is **W**, for "while". All variables contain whole numbers.

| statement | what it does |
|---|---|
| `x = e;` | calculates *e* and stores the value in *x* |
| `if (b) { ... } else { ... }` | as in C (`else` can be missing) |
| `while (b) { ... }` | as in C |
| `assume (b);` | if *b* is false, the run ends here, and we do not look at it any more |
| `assert (b);` | if *b* is false, the run **fails** |

**Table 23.1** The language W. Expressions use `+`, `-`, `*`, and `/ 2` (which rounds down). Conditions use `<`, `<=`, `==`, `!=`, `!`, `&&`, and `||`.

There are two versions of W. In the first one, numbers have no limit, as in mathematics. In the second one, all numbers have *w* bits, and they behave like unsigned numbers in C: with 4 bits, 15 + 1 is 0. A number in the program that is too large is cut, too: with 4 bits, 16 means 0. We say "W without limits" and "W with *w* bits". If we do not say which one, a statement holds for both.

The language has no functions, arrays, or pointers. But it has loops, and loops are the difficult part.

The **memory** gives each variable its value. A run begins with some memory. There are four possibilities: it comes to the end of the program, with a new memory; it fails at an `assert`; it is stopped by an `assume`; or it never ends. A **condition** is a statement about the memory that is true or false, such as *x* < *y* + 1.

<div class="thm" id="thm-23-1" data-status="definition" data-uses="">

**Definition 23.1 (triple).** Let *P* and *Q* be conditions, and let *c* be a program. The **triple** {*P*} *c* {*Q*} is **true** if the following holds for every memory in which *P* is true: the run of *c* from this memory does not fail, and if it comes to the end of *c*, then *Q* is true in the memory at the end.

</div>

*P* is what the program may expect. It is called the **precondition**. *Q* is what the program promises, the **postcondition**. A condition inside of the program, behind `assert`, is called an **assertion**. For example, {*x* < 10} `x = x + 1;` {*x* < 11} is true.

A triple says nothing about a run that never ends. So {0 = 0} `while (0 == 0) { }` {0 = 1} is true! It promises that 0 = 1 holds at the end, and there is no end. This is strange, but useful: it lets us treat two questions one after the other. First: is the result right, *if* there is a result? (This is called **partial correctness**.) Second: does the program end? (Both together are called **total correctness**.)

Can a program find out which triples are true?

<div class="thm" id="thm-23-2" data-status="proved" data-uses="13.5 13.9 14.2 14.6 23.1">

**Theorem 23.2 (no perfect checker).** Look at the triples {*P*} *c* {*Q*} in which *P* and *Q* are written as conditions of W.

(a) For W without limits, the set of all true triples is not recognizable.

(b) For W without limits, there is no decidable language *R* with this property: a triple is true if and only if there is a word *t* over {0, 1} (its "proof") such that the triple, the sign #, and *t* form a word in *R*.

(c) For W with *w* bits, a program can decide which triples are true.

</div>
<div class="proof">

1. *Programs with two counters become programs of W.* Let *p* be a program with two counters as in Theorem 14.6. We write a program *c* of W with the variables *x*, *y* (the counters) and *z* (the number of the current line). It begins with `x = 0; y = 0;`, and *z* gets the number of the first line. Then comes a loop, which runs as long as *z* is not the number of a line with a stop. In the loop, one `if` for each line of *p* does what this line says. For example, if line 3 is "if *x* is 0, go to line 5, otherwise subtract 1 and go to line 7", we write `if (z == 3) { if (x == 0) { z = 5; } else { x = x - 1; z = 7; } } else { ... }`. Each round of the loop does one instruction of *p*.
2. So the run of *c* ends if and only if *p* stops when both counters are 0 at the beginning. *c* contains no `assert`. So the triple {0 = 0} *c* {0 = 1} is true if and only if the run of *c* never ends, and this is the case if and only if *p* never stops.
3. Let *N* be the set of all programs with two counters that never stop from 0 and 0. The function that writes the triple of step 2 for *p* is a reduction from *N* to the set of true triples. (Words that are not such programs go to a false triple, for example {0 = 0} `assert (0 == 1);` {0 = 0}.)
4. *N* is not recognizable. For its complement is recognizable: carry out the program, and say yes when it stops. (This also needs a test whether the input is such a program at all, which is easy.) If *N* were recognizable, too, both would be decidable by Theorem 13.5. This contradicts Theorem 14.6.
5. By Theorem 14.2(b), the set of true triples is not recognizable. This shows (a).
6. *(b)* Suppose that such an *R* exists. The alphabet of the triples does not contain #. Remove from *R* all words in which the part before the first # is not a triple. *R* is still decidable. Then the set of true triples would be recognizable by Theorem 13.9. This contradicts (a).
7. *(c)* Let *v* be the number of variables in the triple. There are only $`2^{wv}`$ memories. For each one in which *P* is true, carry out *c*. The next step depends only on the place in the program and on the memory. If *c* has *k* places, there are at most $`k \times 2^{wv}`$ such pairs. So a run with more steps comes to the same pair twice, and it never ends. Stop it then. In all other cases, look whether the run fails, and whether *Q* is true at the end.

</div>

Part (b) is worth a second look. It says more than "our tools are not good enough". Whatever we accept as a proof: as long as a program can check it, and as long as no false triple has a proof, some true triples have no proof. (Chapter 18 tells the same story for statements about numbers.)

Part (c) sounds better, but the method is hopeless in practice. Three variables with 32 bits have $`2^{96}`$ memories. We need a better way to talk about many memories at once.

### Check yourself

1. True or false? (a) {*x* = 3} `x = x + 1; assert (x == 5);` {0 = 0}. (b) {0 = 1} `assert (0 == 1);` {*x* = 7}. (c) {0 = 0} `assume (x < 5);` {*x* < 5}.
2. Is {*x* < 10} `x = x + 1;` {*x* < 11} still true for W with 4 bits? And {0 = 0} `x = x + 1;` {0 < *x*}, for 4 bits?
3. Write a triple that says: "*c* never ends normally, whatever the memory at the beginning is."

<details><summary>Answers</summary>

1. (a) False: *x* is 4, and the run fails. (b) True: there is no memory in which 0 = 1, so there is nothing to check. (c) True: only runs with *x* < 5 come to the end.
2. The first one is true: with *x* < 10, nothing wraps around. The second one is false: from *x* = 15, one gets 0.
3. {0 = 0} *c* {0 = 1}. (It also says that *c* never fails.)

</details>

## 23.2 The rules of Hoare

In 1969, Tony Hoare gave a small set of rules for proving triples [2]. He used ideas that Robert Floyd had published for flowcharts in 1967 [3]. The rules below are a version for our language, with one rule for each kind of statement. (`assume`, `assert`, and runs that fail were not in Hoare's paper.) So a proof follows the structure of the program.

The first rule is for `x = e;`, and it goes *backward*. We want *Q* to be true afterward. What must be true before?

<div class="thm" id="thm-23-3" data-status="definition" data-uses="23.1">

**Definition 23.3 (replacing).** Let *Q* be a condition, *x* a variable, and *e* an expression. ***Q*[*x* ← *e*]** is the condition that is true in a memory *m* if and only if *Q* is true in the memory that one gets from *m* by storing the value of *e* (calculated in *m*) in *x*.

</div>

If *Q* is written as a formula, one gets *Q*[*x* ← *e*] by writing (*e*) at each place where *x* stands in *Q*. For example, let *Q* be *x* < 11, and let the statement be `x = x + 1;`. Then *Q*[*x* ← *x* + 1] is (*x* + 1) < 11. For numbers without limits, this is *x* < 10. This is no guess. It is a calculation.

Many people first try it forward: "before, *P* is true, so afterward, *P* and *x* = *e* are true". This is wrong (quiz, question 3).

| statement | rule |
|---|---|
| assignment | {*Q*[*x* ← *e*]} `x = e;` {*Q*} is always true. |
| two parts | From {*P*} *c* {*R*} and {*R*} *d* {*Q*} follows {*P*} *c* *d* {*Q*}. |
| `if` | From {*P* and *b*} *c* {*Q*} and {*P* and not *b*} *d* {*Q*} follows {*P*} `if (b) {` *c* `} else {` *d* `}` {*Q*}. |
| `while` | From {*I* and *b*} *c* {*I*} follows {*I*} `while (b) {` *c* `}` {*I* and not *b*}. |
| `assume` | {*P*} `assume (b);` {*P* and *b*} is always true. |
| `assert` | {*P* and *b*} `assert (b);` {*P* and *b*} is always true. |
| logic | If *P* implies *P*′, and *Q*′ implies *Q*, then from {*P*′} *c* {*Q*′} follows {*P*} *c* {*Q*}. |

**Table 23.2** The rules in the style of Hoare for W. "*P* implies *P*′" means: in each memory in which *P* is true, *P*′ is true, too. The empty program is treated like `assume (0 == 0);`.

The rule for `while` is the important one. *I* is called an **invariant**: a condition that each round keeps true. If it is true before the loop, it is true after 1 round, after 2 rounds, and after any number of rounds. So one proof for *one* round is enough for *all* rounds. This is induction, in the clothes of a programmer.

<figure>
<img src="../figures/fig23-1.svg" width="680" alt="The program for the sum, with a condition between any two statements. The invariant 2s = i(i+1) and i at most n stands before the loop and at the end of the body.">
<figcaption><b>Figure 23.1</b> A proof with the rules. The program adds the numbers from 1 to <i>n</i>. Conditions stand between the statements. Inside the loop, one calculates from the bottom to the top. The two colored conditions are the invariant.</figcaption>
</figure>

Let us read Figure 23.1. The invariant is 2*s* = *i*(*i* + 1). At the end of the round, it must be true again. Go backward over `s = s + i;`: we need 2(*s* + *i*) = *i*(*i* + 1). Go backward over `i = i + 1;`: we need 2(*s* + *i* + 1) = (*i* + 1)(*i* + 2). Is this true if the invariant is true? The left side is 2*s* + 2(*i* + 1) = *i*(*i* + 1) + 2(*i* + 1) = (*i* + 1)(*i* + 2). Yes. After the loop, *i* < *n* is false. Together with *i* ≤ *n*, this gives *i* = *n*, and so 2*s* = *n*(*n* + 1).

Are the rules themselves right? Rules with this property are called **sound**.

<div class="thm" id="thm-23-4" data-status="proved" data-uses="23.1 23.3">

**Theorem 23.4 (the rules are right).** If one can derive {*P*} *c* {*Q*} with the rules of Table 23.2, then {*P*} *c* {*Q*} is true.

</div>
<div class="proof">

*Idea.* We show for each rule: if the triples above are true, the new one is true, too. Then the theorem follows by induction over the number of steps in the derivation.

1. *Assignment.* Let *Q*[*x* ← *e*] be true in *m*. The statement changes *m* into exactly the memory of which Definition 23.3 speaks. So *Q* is true there.
2. *Two parts.* Let *P* be true at the beginning. The run of *c* does not fail. If it comes to its end, *R* is true there, so the run of *d* does not fail, and at its end, *Q* is true.
3. *If.* Let *P* be true at the beginning. If *b* is true, too, the run goes through *c*, and the first triple says what we want. Otherwise, it goes through *d*, and the second triple says it.
4. *While.* Let *I* be true at the beginning. We show by induction over *k*: if the run comes to the condition *b* for the (*k* + 1)-th time, it has not failed before, and *I* is true at this moment. For *k* = 0, this is what we assume. For the step, *I* is true at one visit. If the run comes there again, *b* was true, so *I* and *b* were true at the beginning of a round. By the first triple, the round did not fail, and *I* is true at its end.
5. So the run never fails: a failure would happen in some round, and this round began with *I* and *b*. If the loop ends, the run was at the condition *b* for the last time, *I* was true, and *b* was false.
6. *Assume.* If the run comes to the end, *b* was true, and the memory did not change. So *P* and *b* are true. *Assert.* *b* is true at the beginning, so the run does not fail, and the memory does not change.
7. *Logic.* If *P* is true at the beginning, *P*′ is true. By the triple for *P*′ and *Q*′, the run does not fail, and at its end, *Q*′ is true, and so *Q*.

</div>

And the other direction? Can one derive *every* true triple? This seems to contradict Theorem 23.2(b). It does not, because of the rule "logic". This rule uses statements such as "*P* implies *P*′", and nothing says that a program can find out whether they are true. If somebody tells us all these facts, the rules are enough. In this sense, they are **complete**. The proof below is a standard one (see for example [18], Chapter 7).

<div class="thm" id="thm-23-5" data-status="proved" data-uses="23.1 23.3">

**Theorem 23.5 (the rules are enough).** Let conditions be *any* sets of memories, and let the rule "logic" be allowed whenever its two implications are true. Then one can derive every true triple.

</div>
<div class="proof">

1. For a program *c* and a condition *Q*, let *W*(*c*, *Q*) be the set of all memories from which the run of *c* does not fail and, if it comes to the end, ends with *Q*. If {*P*} *c* {*Q*} is true, then *P* implies *W*(*c*, *Q*). So with "logic", it is enough to derive {*W*(*c*, *Q*)} *c* {*Q*} for all *c* and *Q*. We do this by induction over the structure of *c*.
2. *Assignment.* *W*(`x = e;`, *Q*) is *Q*[*x* ← *e*]. Use the rule.
3. *Two parts.* Let *R* = *W*(*d*, *Q*). A run of *c* *d* from *m* is good if and only if the run of *c* does not fail and, if it ends, ends in *R*. So *W*(*c* *d*, *Q*) = *W*(*c*, *R*). By the induction hypothesis, we have derived {*W*(*c*, *R*)} *c* {*R*} and {*R*} *d* {*Q*}.
4. *If.* Let *P* = *W*(`if (b) {` *c* `} else {` *d* `}`, *Q*). If *P* and *b* are true in a memory, then the run goes through *c*, so the memory is in *W*(*c*, *Q*). With the induction hypothesis and "logic", we get {*P* and *b*} *c* {*Q*}. The same works for *d*.
5. *While.* Let *I* be *W*(`while (b) {` *c* `}`, *Q*). We show that {*I* and *b*} *c* {*I*} is true. Take a memory in *I* in which *b* is true. The run of the loop begins with a round. This round does not fail. If it ends with a memory *m*, then the rest of the run is a run of the loop from *m*, and it is good. So *m* is in *I*.
6. By step 1 and the induction hypothesis for *c*, we can derive {*I* and *b*} *c* {*I*}. The rule for `while` gives {*I*} `while (b) {` *c* `}` {*I* and not *b*}. If *I* is true and *b* is false, the loop ends at once with this memory, so *Q* is true. "Logic" gives {*I*} `while (b) {` *c* `}` {*Q*}.
7. *Assume.* *W*(`assume (b);`, *Q*) contains the memories in which *b* is false or *Q* is true. With *P* = *W*(...), the rule gives *P* and *b* at the end, and this implies *Q*. *Assert.* *W*(`assert (b);`, *Q*) contains the memories in which *b* and *Q* are true. Use the rule with *P* = *Q*, and then "logic".

</div>

This proof uses sets that nobody has to write down. If conditions must be written in some language, the question becomes: can this language express the sets *W*(*c*, *Q*)? In 1978, Stephen Cook proved a theorem of this form [4]. It is called *relative completeness*: complete, if the language of conditions is strong enough, and if all true implications are given for free.

### Check yourself

1. Calculate what must be true before `x = x + y;` so that *x* < 2*y* is true afterward.
2. Calculate what must be true before `x = x + 1; y = x + y;` so that *y* = 10 is true afterward.
3. The condition 0 = 0 is an invariant of every loop without `assert`. What does the rule for `while` give for it?

<details><summary>Answers</summary>

1. *x* + *y* < 2*y*. For numbers without limits, this is *x* < *y*.
2. Begin at the end. Before `y = x + y;`: *x* + *y* = 10. Before `x = x + 1;`: *x* + 1 + *y* = 10.
3. That *b* is false after the loop. This is true, but often it is not enough.

</details>

## 23.3 Finding the invariant, and coming to an end

The rules do most of the work. Only for the `while` rule, one needs an idea: the invariant. How does one find it?

**Look at a table.** Write down the variables each time when the run comes to the condition of the loop. Then ask: what do all rows have in common? Here is a program that multiplies *a* and *b*, using only additions, doubling, and halving.

```text
x = a;  y = b;  p = 0;
while (0 < y) {
    if (y != y / 2 * 2) { p = p + x; }       // if y is odd
    x = x + x;  y = y / 2;
}
```

| visit | *x* | *y* | *p* | *p* + *x* × *y* |
|---|---|---|---|---|
| 1 | 11 | 13 | 0 | 143 |
| 2 | 22 | 6 | 11 | 143 |
| 3 | 44 | 3 | 11 | 143 |
| 4 | 88 | 1 | 55 | 143 |
| 5 | 176 | 0 | 143 | 143 |

**Table 23.3** The values for *a* = 11 and *b* = 13. Three columns change all the time, but the last one does not.

So the invariant is *p* + *xy* = *ab*. (For numbers without limits, we need 0 ≤ *b*, and add 0 ≤ *y* to the invariant.) At the end, *y* = 0, so *p* = *ab*.

**Think of the goal.** At the end, we want *Q*. Often the invariant is *Q* with something open, which the loop closes step by step. The binary search in Figure 23.2 looks for a number *r*. The goal is *l* = *r*. The invariant is "*r* is in the interval from *l* to *h*", more exactly *l* ≤ *r* < *h*. The loop makes the interval smaller.

<figure>
<img src="../figures/fig23-2.svg" width="680" alt="The interval from l to h in each round: 0 to 16; 8 to 16; 8 to 12; 10 to 12; 11 to 12">
<figcaption><b>Figure 23.2</b> A binary search for <i>r</i> = 11 among 16 numbers. In each round, the search asks one question, "is <i>m</i> ≤ <i>r</i>?", and keeps the half with <i>r</i>. The invariant <i>l</i> ≤ <i>r</i> &lt; <i>h</i> is true in every row.</figcaption>
</figure>

**True is not enough.** Here is a trap. Look at this program:

```text
a = 0;  b = 0;
while (a < 5) { a = a + 1;  if (b == 1) { a = 9; } }
```

In its run, *a* ≤ 5 is true at each visit. But *a* ≤ 5 is *not* an invariant. The rule asks: does *one round* keep it, from *every* memory in which *a* ≤ 5 and *a* < 5 are true? From *a* = 0 and *b* = 1, the round goes to *a* = 9. This memory never appears in the real run, but the condition *a* ≤ 5 does not know this. We have to tell it: *a* ≤ 5 and *b* = 0. So sometimes, one must prove *more* to be able to prove it at all. (You know this from induction.)

<figure>
<img src="../figures/fig23-3.svg" width="680" alt="Left: the area a at most 5 contains the run from (0,0) to (5,0), but from (0,1) a round goes to (9,1) outside. Right: the area a at most 5 and b = 0 contains the run, and no round leaves it.">
<figcaption><b>Figure 23.3</b> Left: the condition contains all memories of the real run, but one round can leave it. It is true, but it is no invariant. Right: a smaller condition that no round leaves. It must still contain the memory at the beginning of the loop.</figcaption>
</figure>

**Does it end?** For this, find a number that becomes smaller in each round and that cannot become smaller forever.

<div class="thm" id="thm-23-6" data-status="proved" data-uses="23.1">

**Theorem 23.6 (coming to an end).** Let *I* be a condition, let `while (b) {` *c* `}` be a loop, and let *t* be an expression whose values are whole numbers. Suppose that for every memory in which *I* and *b* are true: *t* ≥ 0; the run of *c* comes to the end of *c*; and at the end, *I* is true, and *t* is smaller than before. Then the loop ends for every memory in which *I* is true. If *t* has the value *k* ≥ 0 at the beginning, there are at most *k* + 1 rounds.

</div>
<div class="proof">

1. By induction, *I* is true at each visit of the condition *b*, and each round that begins comes to its end.
2. Let *t* be *k* at the beginning. In each round, *t* loses at least 1. So after *j* rounds, *t* ≤ *k* − *j*.
3. If another round begins after *j* rounds, then *I* and *b* are true, so *t* ≥ 0. With step 2, *j* ≤ *k*. So a round can begin only after 0, 1, ..., *k* rounds. These are at most *k* + 1 rounds.
4. If *t* < 0 at the beginning, then *b* is false, and there is no round.

</div>

For the addition, *t* is *n* − *i*. For the multiplication, it is *y*. For the binary search, it is *h* − *l*. (All this is for numbers without limits. In Section 23.6, we will see what can happen with *w* bits.) No program can decide for every loop whether it ends (Theorem 14.6). So a tool that looks for such a *t* must sometimes say "I do not know". There are even short loops for which nobody has been able to answer the question: for the loop "halve an even number, and replace an odd number *n* by 3*n* + 1, until it is 1", nobody knows whether it ends for every number ≥ 1. (This is called the Collatz problem.)

### Check yourself

1. Find an invariant that shows *y* = 3*n* at the end: `x = 0; y = 0; while (x < n) { x = x + 1; y = y + 3; }`. Let 0 ≤ *n*.
2. Which number becomes smaller in the loop of question 1?
3. In the program for multiplication, is *x* ≥ *a* an invariant for *a* ≥ 0? Is it useful?

<details><summary>Answers</summary>

1. *y* = 3*x* and *x* ≤ *n*. At the end, *x* < *n* is false, so *x* = *n*.
2. *n* − *x*. It is ≥ 0 (even ≥ 1) as long as *x* < *n*.
3. Yes, for numbers without limits: if *x* ≥ *a* ≥ 0, then 2*x* ≥ *a*. But it says nothing about *p*, so it does not help.

</details>

## 23.4 A loop becomes a program without loops

Now we want a program to do these proofs. It gets the program and, for each loop, the invariant. We write it behind the word `inv`:

```text
while (i < n) inv (i <= n && s + s == i * (i + 1)) { i = i + 1; s = s + i; }
```

The idea is to replace the loop by a piece of program *without* a loop, which checks the invariant. For this, we need one new statement: `x = any;` stores some value in *x*, and we do not say which. So from now on, a program can have many runs from one memory. A triple {*P*} *c* {*Q*} must then hold for *all* runs of *c*.

<figure>
<img src="../figures/fig23-4.svg" width="680" alt="Left: while (b) inv (I) { body }. Right: assert I; x, y = any; assume I; if (b) { body; assert I; assume false; }">
<figcaption><b>Figure 23.4</b> The loop on the left becomes the program on the right. <i>x</i>, <i>y</i>, ... are all variables that get a value somewhere in the body. The statement <code>assume (0 == 1)</code> ends the run: one round is enough.</figcaption>
</figure>

Why does it look like this? The first `assert` checks that the invariant is true at the beginning. Then the program forgets everything about the variables that the loop changes, and it only keeps the invariant. (It still knows the variables that the loop does *not* change.) So it stands at the beginning of *any* round, not of a special one. If *b* is true, it does one round and checks the invariant again. If *b* is false, it goes on behind the loop, and about the changed variables, it knows only *I* and not *b*. This is exactly the rule for `while`. The construction is well known. Barnett and Leino describe a version of it for programs with jumps [19].

<div class="thm" id="thm-23-7" data-status="proved" data-uses="23.1">

**Theorem 23.7 (loops with invariants).** Let *c* be a program in which each loop has an invariant. Let *c*′ be the program without loops that one gets when each loop is replaced as in Figure 23.4. If no run of *c*′ from a memory *m* fails, then no run of *c* from *m* fails. And if a run of *c* from *m* then comes to the end, there is a run of *c*′ from *m* that ends with the same memory.

</div>
<div class="proof">

*Idea.* The new program has *more* runs than the old one. If none of them is bad, then none of the old ones is.

1. For two programs *c* and *d*, let us say that *d* **covers** *c* if this holds for each memory *m*: if no run of *d* from *m* fails, then no run of *c* from *m* fails, and each memory with which a run of *c* from *m* can end is also possible for *d*. The theorem says that *c*′ covers *c*.
2. *One loop.* Let *L* be `while (b) {` *c* `}` with the invariant *I*, and let *L*′ be its replacement, with the same body *c*. We show that *L*′ covers *L*. Suppose that no run of *L*′ from *m* fails. Look at a run of *L* from *m*, and let $`m_0 = m, m_1, m_2, \dots`$ be the memories at its visits to the condition *b*.
3. We show by induction that *I* is true in each $`m_i`$. In $`m_0`$ it is true, because the first `assert` of *L*′ does not fail. Let *I* be true in $`m_i`$, and let there be another visit. So *b* is true in $`m_i`$. The memories *m* and $`m_i`$ differ only in variables that the body can change. So there is a run of *L*′ that chooses exactly the values of $`m_i`$. It passes `assume (I)`, goes into the body, and can do the same as our run of *L* does there. It comes to the end with the memory $`m_{i+1}`$. The second `assert` does not fail. So *I* is true in $`m_{i+1}`$.
4. In the same way, our run of *L* cannot fail in the round that begins with $`m_i`$: a run of *L*′ would fail, too.
5. If our run of *L* ends, then *b* is false in the last memory $`m_k`$. A run of *L*′ can choose the values of $`m_k`$. It passes `assume (I)` by step 3, does not go into the body, and ends with $`m_k`$. So *L*′ covers *L*.
6. *Parts of programs.* If *d* covers *c*, then one can replace *c* by *d* inside of a larger program, and the new one covers the old one. For two parts one after the other: suppose that no run of *d* *e* from *m* fails. Then no run of *d* from *m* fails. So no run of *c* fails, and each end of *c* is an end of *d*. From there, *e* does not fail, and it can end in the same way. For *e* *c* and *e* *d*, and for `if`, the argument is the same. For a loop with the body *c* or *d*: use the argument for each round, one after the other.
7. If *e* covers *d*, and *d* covers *c*, then *e* covers *c*. So we can replace all loops one after the other, beginning with the ones that contain no other loop. After each replacement, the new program covers the old one, by steps 5 and 6.

</div>

The theorem has only one direction. If a run of *c*′ fails, there are three possible reasons. The program has an error. Or the invariant is false at some visit. Or it is true, but too weak. A tool cannot always tell us which one it is.

What do we have now? *c*′ is a program without loops. So each run is short, and there is a fixed number of statements. But there are still very many memories. This is a job for a SAT solver.

### Check yourself

1. In Figure 23.4, what happens if we leave out the first `assert`? Give a wrong program that would be accepted.
2. What happens if we forget one variable in the list of `any`? Use `a = 0; while (a < 5) inv (0 == 0) { a = a + 1; } assert (a == 0);`.
3. The invariant is 0 = 0. When is this enough?

<details><summary>Answers</summary>

1. For example `a = 7; while (a < 5) inv (a <= 5) { a = a + 1; } assert (a <= 5);`. The invariant is not true at the beginning. But the new program would only assume it.
2. Without `a = any;`, *a* is 0 also behind the loop. The run with *b* = "*a* < 5" true ends after one round. There is no run that goes on. So the tool finds no failure, although the `assert` fails in the real run.
3. If we only need that *b* is false after the loop, and if the body needs no knowledge about the variables that change.

</details>

## 23.5 From programs to clauses

From now on, numbers have *w* bits. We write one formula that says "some run fails". A solution of the formula is such a run. If there is no solution, no run fails.

**Numbers.** A number is a list of *w* literals, the lowest bit first. The formula has a variable for each bit of each program variable at the beginning. And it gets new variables for everything that the program calculates. A **gate** adds one new variable *r* and a few clauses that fix its value:

| gate | *r* is | clauses |
|---|---|---|
| both(*a*, *b*) | *a* and *b* | (¬*r* ∨ *a*), (¬*r* ∨ *b*), (*r* ∨ ¬*a* ∨ ¬*b*) |
| choose(*c*, *a*, *b*) | *a* if *c*, otherwise *b* | (¬*c* ∨ ¬*a* ∨ *r*), (¬*c* ∨ *a* ∨ ¬*r*), (*c* ∨ ¬*b* ∨ *r*), (*c* ∨ *b* ∨ ¬*r*) |
| differ(*a*, *b*) | exactly one of *a*, *b* | choose(*a*, ¬*b*, *b*) |

**Table 23.4** Three gates. "Not" needs no gate: we use the opposite literal.

With them, we add as on paper, from right to left, with a carry. Look at one place with the bits *a* and *b* and the carry *c*. The result bit is differ(differ(*a*, *b*), *c*). The next carry is choose(differ(*a*, *b*), *c*, *a*): if *a* and *b* are different, the old carry decides. If they are equal, both are 1 (carry) or both are 0 (no carry), so *a* decides.

<figure>
<img src="../figures/fig23-5.svg" width="680" alt="Adding 1100 and 1110 from right to left: result 1010, the carry out of the last place is lost">
<figcaption><b>Figure 23.5</b> 12 + 14 with 4 bits. The carry goes from right to left. The last carry has no place, so the result is 10, not 26.</figcaption>
</figure>

To compare *x* < *y*, go from the lowest bit to the highest one, and keep a literal *r*, "smaller until now". At the beginning, *r* is false. At each place, *r* becomes choose(differ(*a*, *b*), *b*, *r*): if the bits are different, then *x* is smaller exactly if *y* has the 1. The highest place comes last, so it has the last word. For *x* − *y*, calculate *x* + (*y* with all bits turned around) + 1.

<div class="thm" id="thm-23-8" data-status="proved" data-uses="">

**Theorem 23.8 (calculating with clauses).** Let *x* and *y* be numbers with *w* bits, given by literals. For each choice of values for these literals, there is exactly one way to choose the values of the new variables so that all clauses of the gates are true. And then the results of the calculations above are *x* + *y* and *x* − *y* (without the carry out of the highest place) and the answer to "*x* < *y*?".

</div>
<div class="proof">

1. *One gate.* For both: if *a* and *b* are true, the third clause forces *r*, and the others are true. If one of them is false, one of the first two clauses forces ¬*r*, and the third one is true. For choose: if *c* is true, the last two clauses are true, and the first two say that *r* has the value of *a*. If *c* is false, it is the other way around, with *b*. For differ: if *a* is true, *r* is ¬*b*, and otherwise it is *b*. So *r* is true if and only if exactly one of them is true.
2. *Many gates.* Each gate only uses literals that exist already. So the values of the new variables are fixed one after the other, each in exactly one way.
3. *Adding.* Let $`c_0`$ be the carry at the beginning, and $`c_i`$ the carry into place *i*. We show by induction: the first *i* result bits, read as a number, plus $`c_i \times 2^i`$, are the sum of the first *i* bits of *x*, the first *i* bits of *y*, and $`c_0`$. For *i* = 0, both sides are $`c_0`$. For the step, we must see that the result bit *s* and the new carry $`c_{i+1}`$ satisfy *s* + 2$`c_{i+1}`$ = *a* + *b* + $`c_i`$. If *a* and *b* are different, the right side is 1 + $`c_i`$: then *s* is ¬$`c_i`$, and the new carry is $`c_i`$. Both sides are 1 for $`c_i`$ = 0, and both are 2 for $`c_i`$ = 1. If *a* = *b*, the right side is 2*a* + $`c_i`$: then *s* is $`c_i`$, and the new carry is *a*. For *i* = *w*, this is the claim: the lost carry counts $`2^w`$.
4. *Subtracting.* The number *y* with all bits turned around is $`2^w - 1 - y`$. So the sum is *x* + $`2^w`$ − 1 − *y* + 1 = *x* − *y* + $`2^w`$. Without multiples of $`2^w`$, this is *x* − *y*.
5. *Comparing.* By induction over *i*, *r* says after *i* places whether the first *i* bits of *x* form a smaller number than those of *y*. If the next bits are different, they decide, because $`2^i`$ is larger than every number with *i* bits. If they are equal, nothing changes.

</div>

Multiplication is a sum of shifted numbers, as on paper. It needs about *w* additions, so about *w*² gates. The condition *x* = *y* needs one differ and one both for each place. Dividing by 2 needs no gate: each bit moves one place down. The other conditions are built from these: *x* ≤ *y* is not (*y* < *x*), and "*a* or *b*" is not (not *a* and not *b*).

**Statements.** While we go through the program, we keep three things: the literals for the current value of each variable; a literal *here*, "the run comes to this place"; and a literal *fail*, "some `assert` has failed until now".

- `x = e;` changes nothing in the formula except for the gates of *e*. We only remember: from now on, *x* is this list of literals. (A new name for each new value. Compilers do the same.)
- `x = any;` gives *x* new variables without any clause.
- `assume (b);` changes *here* to both(*here*, *b*).
- `assert (b);` changes *fail* to "*fail*, or *here* and not *b*", and *here* to both(*here*, *b*).
- `if` goes through both parts, once with both(*here*, *b*) and once with both(*here*, ¬*b*). Afterward, each bit that has two different literals gets a choose with *b*, and so does *here*.
- `while` without an invariant: we write down at most *k* rounds, one behind the other, each as an `if` inside of the one before. If *b* is still true after *k* rounds, the run is stopped, as with an `assume`.

<div class="thm" id="thm-23-9" data-status="proved" data-uses="23.8">

**Theorem 23.9 (bounded model checking).** Let *c* be a program of W with *w* bits and without `inv` (it may contain `any`), and let *k* ≥ 0. We translate it as described, and we add the clause (*fail*). The formula is satisfiable if and only if some run of *c* fails in which each loop, each time when the run comes to it, begins at most *k* rounds. The values of the bits at the beginning (and of the bits for `any`) describe such a run.

</div>
<div class="proof">

1. Replace each `while (b) {` *c* `}` by *k* rounds: let $`L_0`$ be `assume (!b);`, and let $`L_{j+1}`$ be `if (b) {` *c* $`L_j`$ `}`. A run of $`L_k`$ does the same as the loop if at most *k* rounds begin. Otherwise, the run is stopped by the `assume` in $`L_0`$. So the runs of the new program that fail are exactly the runs in the theorem. From now on, *c* has no loops.
2. Fix values for the bits at the beginning and for all bits of `any`. This fixes one run. By Theorem 23.8, the values of all other variables are then fixed, too.
3. We show by induction over the structure of *c*: suppose that the literals before a piece *c* describe the situation correctly. This means: *here* is true if and only if the run comes to this place; *fail* is true if and only if the run has failed before; and *if* the run comes to this place, the literals of the variables have the values in the memory. Then the literals behind *c* describe the situation there correctly.
4. *Assignment, any, assume, assert:* this is what the description says, with Theorem 23.8 for the calculations. (If the run does not come to this place, *here* is false and stays false, and *fail* does not change.)
5. *Two parts:* use the induction hypothesis twice.
6. *If:* If the run comes to the `if`, it goes into exactly one part, and for this part, both(*here*, *b*) or both(*here*, ¬*b*) is true. For the other part, the literal is false, so nothing there changes *fail*. By the induction hypothesis, the literals behind the part that was used are right, and choose with *b* takes exactly these. If the run does not come to the `if`, both literals are false. So *here* is false afterward, and *fail* does not change.
7. At the beginning, the literals are right: *here* is true, and *fail* is false. So at the end, *fail* is true if and only if the run fails. The clause (*fail*) can be satisfied if and only if this happens for some values at the beginning.

</div>

We have met bounded model checking in Chapter 20, for machines with a fixed number of states. Here, the same idea works for programs. A loop with `inv` is first replaced as in Section 23.4.

This is a finished tool. In the lab, you will build it. Here is what the solution of the lab says about a small program. It claims that 1 + 2 + ... + *n* is at least *n*, for numbers with 4 bits.

```text
i = 0;  s = 0;
while (i < n) { i = i + 1;  s = s + i; }
assert (n <= s);
```

```text
$ build/tool 4 5 < sum.txt
no failure
$ build/tool 4 6 < sum.txt
failure: i = 0 n = 6 s = 0

```

With 5 rounds, there is no failure. With 6 rounds, the tool finds *n* = 6: the sum is 21, and with 4 bits, this is 5. So a bounded check is a very good *test*. It finds every error that needs at most *k* rounds. But "no failure" is no proof for all runs.

With one loop, the formula grows in proportion to *k*. For *d* loops inside of each other, there are about $`k^d`$ copies of the innermost body. This is one reason why *k* is often small.

### Check yourself

1. How many clauses and new variables does one place of the addition need?
2. Which values of *here* and *fail* does one get for `assume (0 == 1); assert (0 == 1);`? And for the two statements in the other order?
3. How can one change the translation so that "no failure" is a proof for *all* runs, if *k* was large enough?

<details><summary>Answers</summary>

1. Three gates (differ, differ, choose) with 4 clauses each: 12 clauses and 3 new variables.
2. First order: *here* becomes false at once. Then *here* and not *b* is false, so *fail* stays false. Second order: *fail* becomes true.
3. Replace the last `assume (!b);` by `assert (!b);`. Then a run that needs more than *k* rounds is a failure. If the tool finds no failure, no run needs more rounds, and all runs were checked. (Real tools can do this, too.)

</details>

## 23.6 Invariants and solver together

Now we put Sections 23.4 and 23.5 together. The invariant removes the loop, and the solver looks at all memories. Then "no failure" is a proof for all runs with any number of rounds. (All numbers have *w* bits, of course.)

Here is the binary search of Figure 23.2 with the line that looks most natural:

```text
assume (r < n);  l = 0;  h = n;
while (1 < h - l) inv (l <= r && r < h && h <= n) {
    m = (l + h) / 2;
    if (m <= r) { l = m; } else { h = m; }
}
assert (l == r);
```

For 8 bits, the tool answers:

```text
$ build/tool 8 1 < search.txt
no failure

```

So the program is right? Remember what a triple says: *if* the run ends, the result is right. We must also show that the loop ends. The number that becomes smaller should be *h* − *l*. We store the old length at the beginning of the round and check it at the end:

```text
    d = h - l;
    m = (l + h) / 2;
    if (m <= r) { l = m; } else { h = m; }
    assert (h - l < d);
```

Now there is a failure. Here is the answer for 4 bits, which is easier to follow by hand:

```text
$ build/tool 4 1 < search2.txt
failure: d = 0 h = 0 l = 0 m = 0 n = 10 r = 8

```

(*n* and *r* are what matters. The other variables get new values before they are used.) Is this a real error, or is only the invariant not good enough? We carry out the program for *n* = 10 and *r* = 8:

| visit | *l* | *h* | *l* + *h* | with 4 bits | *m* | *m* ≤ 8? |
|---|---|---|---|---|---|---|
| 1 | 0 | 10 | 10 | 10 | 5 | yes: *l* = 5 |
| 2 | 5 | 10 | 15 | 15 | 7 | yes: *l* = 7 |
| 3 | 7 | 10 | **17** | **1** | 0 | yes: *l* = 0 |
| 4 | 0 | 10 | 10 | 10 | 5 | the same again |

**Table 23.5** A binary search that never ends. In the third round, the sum does not fit into 4 bits (an **overflow**), and *l* jumps back to 0.

The error is real. The loop runs forever, and so the first check could not see it. This is the error in the Java library that we met at the beginning. The sum *l* + *h* can be too large for the number of bits. (In Java, the numbers have a sign. There, the sum becomes negative, and the program reads outside of the array and stops with an error.) One repair is `m = l + (h - l) / 2;` [1]. With this line, the tool finds no failure for 8 bits. And this is now a proof, for all *n* and all *r* with 8 bits, that the loop ends with the right result.

Be careful with the answer "failure", though. For the wrong program and 8 bits, our tool answers *n* = 193 and *r* = 65. But for these two values, the real run ends correctly! The tool has only found *some* round, with *l* = 65 and *h* = 193, that satisfies the invariant and does not make the interval smaller. The real run with *r* = 65 never comes there. (With *n* = 193 and *r* = 128, the real run is endless.) To see only real errors, one can leave out the invariant and check a fixed number of rounds.

**What does it cost?** The solver does not try all inputs. But there are formulas that are hard for it.

<figure>
<img src="../figures/fig23-6.svg" width="680" alt="Conflicts for each number of bits. sum: 28, 52, 132, 248, 360, 820, 1726. multiplication: 105, 564, 3392, 14435, 67333. binary search: 37, 91, 172, 326, 380, 521, 680">
<figcaption><b>Figure 23.6</b> The number of conflicts that our solver needs for a proof, for numbers with 2 to 8 bits. One step up means ten times as many. The binary search (with the repaired line, the invariant <i>l</i> ≤ <i>r</i> &lt; <i>h</i>, and no check that it ends) stays easy. The multiplication becomes about five times as hard with each bit; we stopped at 6 bits.</figcaption>
</figure>

For the multiplication, the solver has to prove that (*p* + *x*) + 2*x* × ⌊*y*/2⌋ and *p* + *x* × *y* are equal for odd *y*. For a human, this is one line of algebra, for any number of bits. The solver sees only bits. This is why modern tools do not translate everything into clauses. They combine a SAT solver with special programs that know the rules for numbers, arrays, and other things. Such a combination is called an **SMT solver** ("satisfiability modulo theories"). The SAT solver chooses which conditions are true, and the special programs say whether these conditions fit together.

### Check yourself

1. The tool finds no failure for the binary search with an invariant. What do we still have to trust or to check? Name three things.
2. We leave out `h <= n` in the invariant. The tool then still says "no failure" for the first program. For the second one, could it report a failure that does not happen in any real run?

<details><summary>Answers</summary>

1. For example: that the `assert` says what we really want; that the tool itself is right (its translation, and the solver, which could write a proof log); that the real program does the same as our small model, with the same number of bits; and that compiler and computer work correctly.
2. Yes. The program of Figure 23.4 can begin a round with any *l* and *h* that satisfy the invariant. Without `h <= n`, it can choose *h* larger than *n*, and this never happens in a real run.

</details>

## From idea to use

**The idea.** In 1949, Alan Turing gave a short talk about the question how one can check a large program. He proposed to write claims into the program that can be checked one by one, and a number that becomes smaller to show that it ends [5]. The talk had little influence. Floyd's paper appeared in 1967 [3], and Hoare's in 1969 [2]. In 1975, Edsger Dijkstra turned the rules around: he calculated the condition before a statement from the condition behind it, and used this to develop programs together with their proofs [6]. Our sets *W*(*c*, *Q*) are a version of his conditions. (His also demanded that the run ends.)

**From paper to machines.** Proofs on paper did not become normal for programmers. They are long, and they have errors, too. The change came with tools. In the 2000s, Microsoft used the tool SLAM to check whether drivers for Windows follow the rules of the system [7]. A driver that takes a lock twice, for example, can stop the whole computer. SLAM finds its conditions itself, but it answers only this kind of question. CBMC, published in 2004, translates C programs into formulas, as in Section 23.5, and checks for example that no array access is outside of the array [8].

**Processors.** In 2009, a group at Intel reported that they had used formal proofs instead of the usual tests as the main way to check the part of the Core i7 processor that calculates [9].

**Large proofs.** Two projects, described in papers of 2009, showed that large programs can be verified. CompCert is a C compiler with a proof that the translated program does the same as the C program [10]. In 2011, researchers looked for errors in compilers with random C programs. They found errors in every compiler that they tested. In CompCert, they were in the parts that had no proof [11]. And seL4 is the core of an operating system with a proof that its C code does what its description says [12]. The project lists what it assumes: among other things, that the hardware works correctly, and that some lines in assembly language and the code that starts the system are right [13]. This is the honest form of such a claim. A proof connects a program with a description, under assumptions. It does not say "there are no errors".

**Every day.** Dafny is a programming language in which the programmer writes invariants, and an SMT solver checks them while the program is being written [14]. Amazon Web Services reported in 2022 that one of its tools asks SMT solvers a billion questions a day. It checks rules about who may read which data [15]. And the eBPF checker in Linux (Chapter 12) follows all paths of a small program and keeps for each register the smallest and the largest possible value, as in Section 14.6 [16].

**What is not used.** Most programs in the world are tested, not proved. A full proof needs much more time than the program itself, and somebody has to write the exact description first. So full proofs are used where errors are very expensive. For normal programs, one uses weaker tools: types, checks of single properties, and bounded checks.

## Summary

- {*P*} *c* {*Q*} means: from *P*, no run of *c* fails, and each run that ends, ends with *Q*. It does not say that a run ends.
- For numbers without limits, the true triples are not recognizable. So each system of proofs that a program can check misses some of them.
- The rules of Hoare are right. They are also enough, if all true implications are given.
- A loop needs an invariant: true at the beginning, and kept by *every* round that begins with it. To show that the loop ends, one needs a number that becomes smaller.
- With invariants, a loop becomes a program without loops. This program becomes a formula, and a SAT solver finds a failure or proves that there is none.
- Without invariants, one can check a fixed number of rounds. This finds errors, but it is no proof for all runs.
- What is proved depends on the description and on the assumptions.

This chapter leaves out functions, arrays, and pointers (for pointers, there is an extension called separation logic), programs with several threads, and tools that find invariants themselves. The interval checker of Section 14.6 is the simplest example of the last kind. Its general theory is called abstract interpretation [17]. Properties of programs that run forever, such as "each question is answered at some time", need another kind of logic.

## Lab 23: A program that checks programs

**Goal.** Build a checker for W with 1 to 8 bits: from gates to loops with invariants. **Time:** about 5 hours. You can stop after the loops without invariants in Part 5 and still have a complete bounded checker. **Files:** [lab-23.zip](https://leorium.com/toc/downloads/lab-23.zip). Unpack it, and open a terminal in its folder. The solver, the parser, and the multiplication are given. The statement `x = any;` is not part of the lab.

```bash
sh run.sh
```

**Part 1. Predictions (10 minutes).** Fill in `predict.h`.

**Part 2. Gates (30 minutes).** Write `both`, `differ`, and `choose`. The test tries all inputs, and it also checks that your clauses allow no wrong result.

**Part 3. Numbers (45 minutes).** Write `add`, `minus`, `less`, and `equal`.

**Part 4. Expressions (30 minutes).** Write `number` and `condition`. They follow the tree of the expression.

**Part 5. Statements (120 minutes).** Write `follow`. *Hint:* begin with programs without loops. Then write a function for *k* rounds that calls itself with *k* − 1. Do the loops with invariants last. The test compares your answers with a simple interpreter that tries all memories, for many random programs.

**Part 6. Invariants (45 minutes).** Find the invariants for three programs. Your own tool tells you whether they are good enough.

After this, `build/tool` is a real tool. Write a program into a file, and look for its errors:

```bash
echo 'x = a; if (x < b) { x = b; } assert (a <= x && b <= x);' | build/tool 8 0
```

**Questions to answer afterward.** (a) Why does `follow` have to give new values to *all* variables that get a value in the loop, also to those that are inside of an `if`? (b) Your tool says "no failure" for a loop without an invariant and 10 rounds. What did you prove? (c) The solver says that the formula has no solution. How could you make this answer safer?

<details><summary>Solution and answers (open after trying)</summary>

```c
int both(Formula *f, int a, int b) {
    const int r = new_var(f);
    clause(f, -r, a, 0); clause(f, -r, b, 0); clause(f, r, -a, -b);
    return r;
}
int choose(Formula *f, int c, int a, int b) {
    const int r = new_var(f);
    clause(f, -c, -a, r); clause(f, -c, a, -r);
    clause(f, c, -b, r); clause(f, c, b, -r);
    return r;
}
int differ(Formula *f, int a, int b) { return choose(f, a, -b, b); }
```

```c
Number add(Formula *f, Number x, Number y, int carry) {
    Number r = x;
    for (int i = 0; i < bits; i++) {
        const int a = x.bit[i], b = y.bit[i], d = differ(f, a, b);
        r.bit[i] = differ(f, d, carry);
        carry = choose(f, d, carry, a);          /* a and b differ: the old carry decides. They are equal: a decides. */
    }
    return r;
}
static Number turned(Number x) { for (int i = 0; i < bits; i++) x.bit[i] = -x.bit[i]; return x; }
Number minus(Formula *f, Number x, Number y) { return add(f, x, turned(y), TRUE); }
int less(Formula *f, Number x, Number y) {
    int r = FALSE;
    for (int i = 0; i < bits; i++) r = choose(f, differ(f, x.bit[i], y.bit[i]), y.bit[i], r);      /* the highest bit that differs decides */
    return r;
}
int equal(Formula *f, Number x, Number y) {
    int r = TRUE;
    for (int i = 0; i < bits; i++) r = both(f, r, -differ(f, x.bit[i], y.bit[i]));
    return r;
}
```

```c
Number number(Formula *f, const Expr *e, const Memory *m) {
    Number r;
    for (int i = 0; i < MAXBITS; i++) r.bit[i] = FALSE;
    switch (e->kind) {
        case NUMBER: for (int i = 0; i < bits; i++) r.bit[i] = e->number >> i & 1 ? TRUE : FALSE; return r;
        case VARIABLE: return m->of[e->number];
        case ADD: return add(f, number(f, e->a, m), number(f, e->b, m), FALSE);
        case SUB: return minus(f, number(f, e->a, m), number(f, e->b, m));
        case MUL: return times(f, number(f, e->a, m), number(f, e->b, m));
        case HALF: { const Number a = number(f, e->a, m); for (int i = 0; i + 1 < bits; i++) r.bit[i] = a.bit[i + 1]; return r; }
        default: return r;
    }
}
int condition(Formula *f, const Expr *e, const Memory *m) {
    switch (e->kind) {
        case LESS: return less(f, number(f, e->a, m), number(f, e->b, m));
        case EQUAL: return equal(f, number(f, e->a, m), number(f, e->b, m));
        case NOT: return -condition(f, e->a, m);
        case AND: return both(f, condition(f, e->a, m), condition(f, e->b, m));
        case OR: return -both(f, -condition(f, e->a, m), -condition(f, e->b, m));
        default: return FALSE;
    }
}
```

```c
static int claim(Formula *f, int c, int here, int *fail) {         /* assert c */
    *fail = -both(f, -*fail, -both(f, here, -c));
    return both(f, here, c);
}
static void forget(Formula *f, const Stmt *s, Memory *m) {         /* new values for all variables that get a value in s */
    for (; s; s = s->next) {
        if (s->what == ASSIGN) for (int i = 0; i < bits; i++) m->of[s->variable].bit[i] = new_var(f);
        forget(f, s->yes, m); forget(f, s->no, m);
    }
}
static int loop(Formula *f, const Stmt *s, Memory *m, int here, int left, int rounds, int *fail) {
    const int c = condition(f, s->e, m);
    if (left > 0) {
        Memory again = *m;
        int back = follow(f, s->yes, &again, both(f, here, c), rounds, fail);
        back = loop(f, s, &again, back, left - 1, rounds, fail);
        for (int v = 0; v < 26; v++) for (int i = 0; i < bits; i++) if (m->of[v].bit[i] != again.of[v].bit[i]) m->of[v].bit[i] = choose(f, c, again.of[v].bit[i], m->of[v].bit[i]);
        return choose(f, c, back, here);
    }
    return both(f, here, -c);
}
int follow(Formula *f, const Stmt *s, Memory *m, int here, int rounds, int *fail) {
    for (; s; s = s->next) {
        if (s->what == ASSIGN) m->of[s->variable] = number(f, s->e, m);
        else if (s->what == ASSUME) here = both(f, here, condition(f, s->e, m));
        else if (s->what == ASSERT) here = claim(f, condition(f, s->e, m), here, fail);
        else if (s->what == IF) {
            const int c = condition(f, s->e, m);
            Memory other = *m;
            const int yes = follow(f, s->yes, m, both(f, here, c), rounds, fail);
            const int no = follow(f, s->no, &other, both(f, here, -c), rounds, fail);
            for (int v = 0; v < 26; v++) for (int i = 0; i < bits; i++) if (m->of[v].bit[i] != other.of[v].bit[i]) m->of[v].bit[i] = choose(f, c, m->of[v].bit[i], other.of[v].bit[i]);
            here = choose(f, c, yes, no);
        } else if (!s->inv) here = loop(f, s, m, here, rounds, rounds, fail);
        else {
            here = claim(f, condition(f, s->inv, m), here, fail);
            forget(f, s->yes, m);
            here = both(f, here, condition(f, s->inv, m));
            const int c = condition(f, s->e, m);
            Memory round = *m;
            const int end = follow(f, s->yes, &round, both(f, here, c), rounds, fail);
            claim(f, condition(f, s->inv, &round), end, fail);
            here = both(f, here, -c);
        }
    }
    return here;
}
```

```c
const char *INVARIANT_1 = "i <= n && s + s == i * (i + 1)";
const char *INVARIANT_2 = "p + x * y == a * b";
const char *INVARIANT_3 = "l <= r && r < h";
```

The predictions are 1, 0, 0, and 5.

(a) Some round may go through this `if`. After the loop, the variable can have the new value or the old one. If we do not forget it, the tool believes that it always has the old value, and it can accept wrong programs. (b) That no run fails in which the loop needs at most 10 rounds, for this number of bits. (c) Let the solver write a proof log (Section 22.5), and check it with a separate program. Then one still has to trust the translation from the program to the formula.

</details>

## Quiz 23

Allow 2 hours, on paper. If nothing else is said, numbers have no limits. Questions 4, 5, 6, and 8 are of a kind that is common in courses on this subject. Versions of them are in many textbooks, for example in [18].

1. Calculate the condition before `x = x + y; y = x - y;` for *Q*: *x* = 7 and *y* = 2. Simplify it.
2. True or false, for all *P*, *Q*, *R*, *c*? (a) {*P*} *c* {0 = 0} is true. (b) If {*P*} *c* {*Q*} and {*P*} *c* {*R*} are true, then {*P*} *c* {*Q* and *R*} is true. (c) If {*P*} *c* {*Q*} and {*R*} *c* {*Q*} are true, then {*P* or *R*} *c* {*Q*} is true. (d) If {*P*} *c* {*Q*} is not true, then {*P*} *c* {not *Q*} is true.
3. *Find the mistake.* "A simpler rule for assignments is: {*P*} `x = e;` {*P* and *x* = *e*}." Give an example in which this rule is wrong. For which *P* and *e* is it right?
4. Let 0 ≤ *n*. Find an invariant and a number that becomes smaller for `r = 0; while ((r + 1) * (r + 1) <= n) { r = r + 1; }`. At the end, *r* must be the square root of *n*, rounded down.
5. Let 0 < *a* and 0 < *b*. The program is `x = a; y = b; while (x != y) { if (x < y) { y = y - x; } else { x = x - y; } }`. Show that it ends, and that *x* is then the largest number that divides both *a* and *b*.
6. Look at `x = 0; y = 0; while (x < 100) { x = x + 2; y = y + 1; } assert (x == 100);`. Why is *x* ≤ 100 no invariant? Find one that proves the `assert`.
7. Let *c* be the program `x = x + x;`, *n* times one after the other, and let *Q* be *x* < 5. How long is the condition before *c* if one always writes (*x* + *x*) for *x*? Why does the formula of Section 23.5 not have this problem?
8. The input is a program of W without loops and a number *w*, written with *w* signs 1. The question is: does some run with *w* bits fail? Show that this problem is NP-complete. (Here and in question 9, `any` is not allowed.)
9. Now programs with loops are allowed (without `inv`), and *w* = 1. Show that the question "does some run fail?" is in EXP. Why does the proof of question 8 not show that it is in NP?
10. Look at `a = 0; while (a < 5) inv (I) { a = a + 1; } assert (a == 5);`. We translate it as in Figure 23.4. For each of these invariants *I*, say which `assert` can fail, and for which *a*: (a) *a* < 5; (b) 0 = 0; (c) *a* ≤ 5. (d) For 4 bits, a tool proves that some program has no failure. Does this also hold for 8 bits?
11. Show that the set of all triples that are *not* true is recognizable. What does this say about testing? What does it say about proving?
12. A company sells a tool that reads a program and an `assert`. It always stops. It says "right", with a proof that a program can check, or "wrong", with an input that fails, or "I do not know". Show that for infinitely many programs without an error, it says "I do not know".

<details><summary>Answers</summary>

1. Before `y = x - y;`: *x* = 7 and *x* − *y* = 2. Before `x = x + y;`: *x* + *y* = 7 and *x* + *y* − *y* = 2. So *x* = 2 and *y* = 5. (The program begins an exchange of the two values.)
2. (a) False: *c* can fail at an `assert`. (b) True: at the end of each run, both are true. (c) True: each memory at the beginning satisfies *P* or *R*, and then one of the two triples helps. (d) False: from some memories, the run can end with *Q*, and from others with not *Q*. For example, *P* is 0 = 0, *c* is empty, and *Q* is *x* = 1.
3. Let *P* be *x* = 1, and let *e* be *x* + 1. The rule promises *x* = 1 and *x* = *x* + 1 at the end. Both are false. The mistake: *P* and *e* speak about the old *x*, but at the end, *x* is the new one. The rule is right if *x* appears neither in *P* nor in *e*.
4. *I*: 0 ≤ *r* and *r*² ≤ *n*. True at the beginning, because 0 ≤ *n*. A round begins only if (*r* + 1)² ≤ *n*, so *I* is true for the new *r*. At the end, *r*² ≤ *n* < (*r* + 1)². The number is *n* − *r*: it loses 1 in each round. If a round begins, *r* + 1 ≤ (*r* + 1)² ≤ *n*, so it is ≥ 0.
5. *I*: 0 < *x*, 0 < *y*, and *x* and *y* have the same common divisors as *a* and *b*. For a round with *x* < *y*: each number that divides *x* and *y* divides *x* and *y* − *x*. And each number that divides *x* and *y* − *x* divides *x* and (*y* − *x*) + *x* = *y*. Also, *y* − *x* > 0. The other case is the same, because *x* ≠ *y*. The number *x* + *y* is ≥ 0 and becomes smaller, because *x* and *y* are > 0. At the end, *x* = *y*, and the largest common divisor of *x* and *x* is *x*.
6. From *x* = 99, a round begins and gives 101. An invariant is *x* ≤ 100 and *x* = 2*y*. If *x* < 100 and *x* = 2*y*, then *x* is even, so *x* ≤ 98. The new *x* is at most 100, and *x* + 2 = 2(*y* + 1). At the end, *x* ≥ 100 and *x* ≤ 100.
7. Each step replaces each *x* by two. So there are $`2^n`$ letters *x*. In the formula, the value of *x* + *x* gets a name (the new variables), and the next statement uses the name. So each statement adds only one addition.
8. *In NP:* the certificate is the memory at the beginning, for the variables that appear in the program. It has at most *w* × (length of the program) bits. The check carries out the program. There are no loops, so each statement runs at most once, and calculations with *w* bits are polynomial. *Hard:* let *F* be a formula of SAT with the variables $`x_1, \dots, x_n`$. Take *w* = 1 and the program `assert (!(F));`, in which each literal $`x_i`$ is written as `x_i == 1`, and ¬$`x_i`$ as `x_i == 0`. Some run fails if and only if some values make *F* true. The translation is fast. (W has only the names *a* to *z* in the lab. Here we allow names with numbers.)
9. Let the program have *v* variables and *k* places. As in step 7 of Theorem 23.2, each run can be stopped after $`k \times 2^v`$ steps. There are $`2^v`$ memories at the beginning. So there are at most $`k \times 4^v`$ steps together, and each takes polynomial time. This is in EXP, because *k* and *v* are at most the length of the input. In question 8, the check was fast because each run is short. A run with loops can have exponentially many steps. (For this problem, nobody knows a short certificate.)
10. (a) The one at the end of the round: from *a* = 4, the round gives *a* = 5. This invariant is false at the last visit. (b) The one behind the loop: *a* can be any number that is at least 5, for example 9. This invariant is true, but too weak. (c) None. After the loop, *a* ≤ 5 is true and *a* < 5 is false. (d) Not always. For example, `assert (x <= 15);` never fails with 4 bits, but it fails with 8 bits for *x* = 16.
11. A triple is not true if and only if there is a memory with *P* from which the run fails, or ends with a memory in which *Q* is false. For *k* = 1, 2, 3, ..., take all memories in which the variables of the triple are between −*k* and *k*, and carry out *k* steps from each. If such a run is found, say yes. *Testing:* a program that tests more and more inputs for more and more steps finds every error at some time. *Proving:* if there is no error, this search never ends. By Theorem 23.2(a), there is no search that always finds a sign that all is well.
12. Suppose that it says "I do not know" only for finitely many programs without an error. Then we recognize the programs without an error: if the program is in this finite list, say yes. Otherwise, start the tool, and say yes if it says "right". (The proofs are checked, so it is never wrong.) But for a program *c* as in the proof of Theorem 23.2, `c assert (0 == 1);` has no error if and only if *c* never ends. We would recognize the set *N* there, and this is impossible.

If you missed question 2, 11, or 12, reread Section 23.1; for 1, 3, and 7, 23.2; for 4, 5, and 6, 23.3; for 10, 23.4 and 23.6; and for 8 and 9, 23.5.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| program verification | 程式驗證 | invariant | 不變式 |
| Hoare triple | 霍爾三元組 | partial, total correctness | 部分正確性、完全正確性 |
| precondition, postcondition | 前置條件、後置條件 | bounded model checking | 有界模型檢查 |
| soundness, completeness | 健全性、完備性 | overflow | 溢位 |
| assertion | 斷言 | SMT solver | SMT 求解器 |

## References

1. Joshua Bloch, ["Extra, Extra - Read All About It: Nearly All Binary Searches and Mergesorts are Broken"](https://research.google/blog/extra-extra-read-all-about-it-nearly-all-binary-searches-and-mergesorts-are-broken/), Google Research Blog, June 2, 2006. Opened in December 2026.
2. C. A. R. Hoare, "An Axiomatic Basis for Computer Programming", *Communications of the ACM* 12(10), 1969, pp. 576–580. [doi:10.1145/363235.363259](https://doi.org/10.1145/363235.363259).
3. Robert W. Floyd, "Assigning Meanings to Programs", *Mathematical Aspects of Computer Science*, Proceedings of Symposia in Applied Mathematics 19, 1967, pp. 19–32. [doi:10.1090/psapm/019/0235771](https://doi.org/10.1090/psapm/019/0235771).
4. Stephen A. Cook, "Soundness and Completeness of an Axiom System for Program Verification", *SIAM Journal on Computing* 7(1), 1978, pp. 70–90. [doi:10.1137/0207005](https://doi.org/10.1137/0207005).
5. F. L. Morris and C. B. Jones, "An Early Program Proof by Alan Turing", *Annals of the History of Computing* 6(2), 1984, pp. 139–143. [doi:10.1109/MAHC.1984.10017](https://doi.org/10.1109/MAHC.1984.10017).
6. Edsger W. Dijkstra, "Guarded Commands, Nondeterminacy and Formal Derivation of Programs", *Communications of the ACM* 18(8), 1975, pp. 453–457. [doi:10.1145/360933.360975](https://doi.org/10.1145/360933.360975).
7. Thomas Ball, Vladimir Levin, and Sriram K. Rajamani, "A Decade of Software Model Checking with SLAM", *Communications of the ACM* 54(7), 2011, pp. 68–76. [doi:10.1145/1965724.1965743](https://doi.org/10.1145/1965724.1965743).
8. Edmund Clarke, Daniel Kroening, and Flavio Lerda, "A Tool for Checking ANSI-C Programs", *TACAS* 2004, pp. 168–176. [doi:10.1007/978-3-540-24730-2_15](https://doi.org/10.1007/978-3-540-24730-2_15).
9. Roope Kaivola and others, "Replacing Testing with Formal Verification in Intel Core i7 Processor Execution Engine Validation", *CAV* 2009, pp. 414–429. [doi:10.1007/978-3-642-02658-4_32](https://doi.org/10.1007/978-3-642-02658-4_32).
10. Xavier Leroy, "Formal Verification of a Realistic Compiler", *Communications of the ACM* 52(7), 2009, pp. 107–115. [doi:10.1145/1538788.1538814](https://doi.org/10.1145/1538788.1538814).
11. Xuejun Yang, Yang Chen, Eric Eide, and John Regehr, "Finding and Understanding Bugs in C Compilers", *PLDI* 2011, pp. 283–294. [doi:10.1145/1993498.1993532](https://doi.org/10.1145/1993498.1993532).
12. Gerwin Klein and others, "seL4: Formal Verification of an OS Kernel", *SOSP* 2009, pp. 207–220. [doi:10.1145/1629575.1629596](https://doi.org/10.1145/1629575.1629596).
13. The seL4 project, ["Frequently Asked Questions"](https://sel4.systems/About/FAQ.html). Opened in December 2026.
14. K. Rustan M. Leino, "Dafny: An Automatic Program Verifier for Functional Correctness", *LPAR* 2010, pp. 348–370. [doi:10.1007/978-3-642-17511-4_20](https://doi.org/10.1007/978-3-642-17511-4_20).
15. Neha Rungta, "A Billion SMT Queries a Day", *CAV* 2022, pp. 3–18. [doi:10.1007/978-3-031-13185-1_1](https://doi.org/10.1007/978-3-031-13185-1_1).
16. The Linux kernel documentation, ["eBPF verifier"](https://docs.kernel.org/bpf/verifier.html). Opened in December 2026.
17. Patrick Cousot and Radhia Cousot, "Abstract Interpretation: A Unified Lattice Model for Static Analysis of Programs by Construction or Approximation of Fixpoints", *POPL* 1977, pp. 238–252. [doi:10.1145/512950.512973](https://doi.org/10.1145/512950.512973).
18. Glynn Winskel, *The Formal Semantics of Programming Languages*, MIT Press, 1993, Chapters 6 and 7.
19. Mike Barnett and K. Rustan M. Leino, "Weakest-Precondition of Unstructured Programs", *PASTE* 2005, pp. 82–87. [doi:10.1145/1108792.1108813](https://doi.org/10.1145/1108792.1108813).
