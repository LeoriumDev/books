# Chapter 1. Problems, languages, and an impossible program

Your program has been running for ten minutes. Is it slow, or will it never end? It would be good to have a tool for this. You give it any program and any input, and it tells you whether the program will stop.

Nobody has written this tool. That is not because it is difficult. In this chapter you will see a proof that it cannot exist, no matter how clever the programmer is and how fast computers become. The proof is one page long and needs only C.

That a thing is impossible is a strong claim. To prove it, we must first say exactly what a "problem" is, what an "input" is, and what it means to "solve" a problem. The first half of the chapter builds these words. They carry the rest of the book.

By the end of the chapter you should be able to:

- tell a problem from one of its instances;
- write objects such as numbers, pairs, and mazes as strings, so that they can be read back;
- describe a yes-or-no problem as a set of strings, a language;
- say what it means that a program decides a language;
- prove that no program can decide whether programs halt, and find the flaw in "but I could simply try it";
- use this result to show that another problem is impossible, too.

You need basic C: functions, loops, arrays, and strings.

## 1.1 Problems and instances

Here is a question: *is 91 a prime number?* The answer is no, because 91 = 7 × 13. This question is of no interest to a computer scientist. Its answer is one word, and once you know it, you are finished.

Here is another one: *given a number n, is n prime?* This is not one question but endlessly many. An answer to it is not a word. It is a method that works for every *n*.

We call the second kind a **problem**, and each single question in it an **instance**. "Is 91 prime?" is an instance of the problem "is *n* prime?".

A **decision problem** is a problem whose answer is always yes or no. This program solves the one about primes, for all *n* that fit into 64 bits. (For larger numbers, we would have to store the digits in an array.)

```c
#include <stdio.h>
#include <stdlib.h>

int is_prime(unsigned long n) {
    if (n < 2) return 0;
    for (unsigned long d = 2; d <= n / d; d++)
        if (n % d == 0) return 0;
    return 1;
}

int main(int argc, char **argv) {
    unsigned long n = argc > 1 ? strtoul(argv[1], NULL, 10) : 0;
    printf("%lu: %s\n", n, is_prime(n) ? "yes" : "no");
}

```

```text
$ ./prime 91
91: no
97: yes

```

The two lines are the results for 91 and for 97. The function tries all divisors *d* as long as *d* × *d* ≤ *n*. That is enough: if *n* = *a* × *b*, then one of the two factors is not larger than the square root of *n*.

Our second example is about mazes. A maze has rooms and doors, and each door connects two rooms. Two rooms are named, the start and the goal. The problem is: *can you walk from the start to the goal?*

<figure>
<img src="../figures/fig01-1.svg" width="680" alt="One problem with three instances. Each instance is a maze with four rooms, a start, and a goal. In the first maze a way leads from room 1 over room 2 to room 4, so the answer is yes. In the second, rooms 1 and 2 are not connected with 3 and 4: no. In the third, a way leads from 2 over 1 to 3: yes.">
<figcaption><b>Figure 1.1</b> Three instances of one problem. A solution must give the right answer for these and for every other maze.</figcaption>
</figure>

Many problems ask for more than one bit. "Find the shortest way" has a route as its answer. In this book we look mostly at decision problems, for two reasons. They are simple to describe. And a limit on a decision problem is also a limit on the larger problem behind it: if no program can tell whether a way *exists*, then no program can *find* one whenever it exists and say "none" when it does not.

### Check yourself

1. Which of these are problems, and which are instances? (a) Is 2 + 2 = 4? (b) Given two numbers, is the first larger? (c) Given a maze, is there a room without doors?
2. Turn "find the smallest divisor of *n* that is larger than 1" into a decision problem. A fast solution of your decision problem should help to find the divisor.

<details><summary>Answers</summary>

1. (a) is an instance, for example of "given *a*, *b*, *c*, is *a* + *b* = *c*?". (b) and (c) are problems.
2. "Given *n* and *k*, does *n* have a divisor *d* with 1 < *d* ≤ *k*?" With this answer you can search: ask for *k* = *n*/2, and then continue in the lower or upper half. About 20 questions are enough for a number near one million.

</details>

## 1.2 Strings and languages

A program does not receive a number or a maze. It receives characters. So we describe every instance by a string of characters.

An **alphabet** is a finite set of symbols that is not empty. Examples are {0, 1} and the set of all characters on your keyboard. A **string** over an alphabet is a finite sequence of its symbols. The **length** of a string is the number of its symbols: 0110 has length 4. We write |*w*| for the length of the string *w*.

There is exactly one string of length 0. It has no symbols at all, like `""` in C. Because one cannot see it, it gets a name: ε, the Greek letter epsilon. It is called the **empty string**.

How many strings are there over {0, 1}? For each position there are 2 choices, so there are 2 × 2 × 2 = 8 strings of length 3, and $`2^n`$ of length *n*. Up to length 3 there are 1 + 2 + 4 + 8 = 15. Every string is finite, but there is no longest one.

A **language** is a set of strings. It may have three strings, or none, or infinitely many. The word sounds as if it had to do with speaking. Here it has not: any set of strings counts.

<figure>
<img src="../figures/fig01-2.svg" width="680" alt="The 15 strings over 0 and 1 of length at most 3, one row for each length: 1, 2, 4, and 8 strings. Colored are those with an even number of ones: the empty string, 0, 00, 11, 000, 011, 101, and 110.">
<figcaption><b>Figure 1.2</b> All strings over {0, 1} up to length 3. The colored ones belong to the language "the number of ones is even". The empty string has zero ones, and zero is even.</figcaption>
</figure>

### Problems are languages

Now both parts meet. A decision problem says yes to some instances and no to the others. If instances are strings, the problem is completely described by the set of strings with the answer yes. And that is a language.

- "Is the number of ones even?" is the language {ε, 0, 00, 11, 000, 011, 101, 110, ...}.
- "Is *n* prime?", with *n* written in binary, is the language {10, 11, 101, 111, 1011, 1101, ...}. These are 2, 3, 5, 7, 11, and 13.

"Is 101 in the language of primes?" and "is 5 prime?" are the same question. This is only another way to speak, but a useful one. Sets are simple objects that mathematics knows well, and every decision problem whose instances can be written down is now one of them.

**Table 1.1** Three ways to say the same.

| in daily words | in this book | in C |
|---|---|---|
| a question with yes or no | a string | the argument `const char *w` |
| a decision problem | a language *L*, a set of strings | the description of a function: which `w` give 1 |
| a solution of the problem | a program that decides *L* | a function `int f(const char *w)` that always returns, with 1 for exactly the strings in *L* |

### Encodings

To write an object as a string, we need a rule, called an **encoding**. For numbers, binary or decimal notation will do. For a maze, we can list the parts:

<figure>
<img src="../figures/fig01-3.svg" width="680" alt="The first maze as a string. The string 4;1-2,2-4,3-4;1;4 has four parts: the number of rooms 4, the doors 1-2, 2-4, 3-4, the start 1, and the goal 4.">
<figcaption><b>Figure 1.3</b> The first maze of Figure 1.1 as a string over the characters 0 to 9, minus, comma, and semicolon.</figcaption>
</figure>

There are many possible rules, and it rarely matters which one you choose. But one condition matters always: *it must be possible to get the object back*. Two different objects must not have the same string.

It is easy to break this rule. Suppose you want to write a pair of binary strings (*x*, *y*) as one binary string, and you simply write *y* behind *x*. Then (10, 1) becomes 101. But (1, 01) becomes 101, too. The border between the two is lost.

In C, you would use a separator, such as a comma. But what if only the symbols 0 and 1 are allowed? Then we have to build a separator out of them:

- write each symbol of *x* twice;
- then write 01;
- then write *y* as it is.

For (10, 1), this gives 1100 01 1, and for (1, 01) it gives 11 01 01.

<figure>
<img src="../figures/fig01-4.svg" width="680" alt="Two pairs. Written one behind the other, the pair 10, 1 and the pair 1, 01 both give 101. With doubled bits and the separator 01, the first pair gives 1100 01 1, and the second gives 11 01 01.">
<figcaption><b>Figure 1.4</b> Two different pairs. Written one behind the other, they become the same string. The rule with doubled symbols keeps them apart.</figcaption>
</figure>

<div class="thm" id="thm-1-1" data-status="proved" data-uses="">

**Lemma 1.1 (pairs).** Let the code of a pair (*x*, *y*) of binary strings be the string made of *x* with each symbol doubled, then 01, then *y*. Different pairs have different codes.

</div>
<div class="proof">

*Idea.* We give a method that gets *x* and *y* back from the code. If two different pairs had the same code, the method would have to return both of them.

1. Read the code from the left in blocks of two symbols. The first blocks come from *x*. Each of them is 00 or 11, because its two symbols are equal.
2. The next block is 01, the separator. Its two symbols are different. So it is the *first* block with different symbols.
3. Therefore this method works: read blocks as long as their symbols are equal, and note one symbol of each. When a block with different symbols comes, stop. The noted symbols are *x*, and everything behind this block is *y*.
4. The method uses nothing but the code. For one code it returns one pair. So two different pairs cannot have the same code.

</div>

A **lemma** is a statement that is proved because it helps later. A **theorem** is one that we want for its own sake. The sign ∎ marks the end of a proof.

The code of (*x*, *y*) has 2|*x*| + |*y*| + 2 symbols. That is longer than necessary, but it is at most about twice as long as the two strings, and this will always be good enough for us. With pairs, you can write larger things: a triple is a pair whose second part is a pair. For a list, we must also say how many parts it has. For example, write the pair (number of parts, the parts as nested pairs). The quiz shows what goes wrong without the number.

What about strings that are not the code of anything, such as `4;;-1`? We agree that they are instances with the answer no. A program that decides a language about mazes must check this and say no.

Programs are strings, too. The file `prime.c` is one, over the alphabet of your keyboard. So a program can be the *input* of another program. You have used such programs often: a compiler, a text editor, `grep`. In Section 1.4, this harmless fact will become the center of the proof.

### Check yourself

1. How many strings over {a, b, c} have length 4?
2. Is ε a language? Is {ε} the same as the empty set?
3. Take the codes 0001 and 110100 apart by the rule of Lemma 1.1.
4. Someone encodes a pair of numbers (*a*, *b*) as the single number *a* + *b*. Is this an encoding in our sense?

<details><summary>Answers</summary>

1. 3 × 3 × 3 × 3 = 81.
2. ε is a string, not a language. {ε} is a language with one string. The empty set has no strings, so they are different. In C terms: an array with one entry that is `""` is not an array without entries.
3. 00 01: *x* = 0, *y* = ε. And 11 01 00: *x* = 1, *y* = 00.
4. No. (1, 4) and (2, 3) both become 5.

</details>

## 1.3 What it means to solve a problem

A program **decides** a language *L* if, for every string *w* that it gets as input,

- it stops after finitely many steps, and
- it answers yes if *w* is in *L*, and no if *w* is not in *L*.

The definition is strict. There are no exceptions for rare inputs, and "it is still working on it" is not an answer. A language is **decidable** if some program decides it, and **undecidable** if none does.

The definition is also generous. It does not ask for speed. A program that needs a thousand years for ten characters still decides its language. Much of this book is about speed, but first we ask what is possible at all. If something is impossible without any time limit, it is certainly impossible with one.

And it does not ask that we *know* the program. This leads to a surprise. Take this language: it is {1} if the digit 7 occurs a million times in a row somewhere in the decimal digits of π, and {0} if not. Nobody knows which one it is. Is the language decidable? Yes. It is {1} or {0}, and for both there is a program with one comparison. One of the two programs is right. We just cannot say which.

So "decidable" says something about programs, not about our knowledge. The same holds for every single yes-or-no question. It has a constant answer, and a program that prints this constant is right. Only problems with infinitely many instances can be hard in the sense of this book:

<div class="thm" id="thm-1-2" data-status="proved" data-uses="">

**Theorem 1.2 (finite languages).** Every finite language is decidable.

</div>
<div class="proof">

*Idea.* Put the whole language into the program as a table.

1. Let the language contain the *k* strings $`w_1, \ldots, w_k`$ and no others.
2. Write a program with an array of these *k* strings. This is possible because *k* is finite and each string is finite, so the text of the program is finite.
3. The program compares its input *w* with each entry. If one is equal, it answers yes. Otherwise it answers no.
4. It stops after at most *k* comparisons, and each comparison ends, because strings are finite. The answer is yes exactly if *w* is one of the *k* strings. So the program decides the language.

</div>

### What we mean by "a C program"

Real computers have accidental properties: the size of a memory chip, the compiler, the time of day. We do not want them in our theorems. So in this book, "a C program" is a real C program with four agreements.

1. **Memory without a limit.** It may use as much memory as it needs, as if `malloc` never failed and pointers were as wide as necessary. In each step, it uses only a finite part.
2. **Only the input counts.** A program gets one string as its input, through the standard input. It uses nothing else from outside: no clock, no random numbers, no network. So it does the same each time it gets the same input.
3. **Functions calculate.** When a function has returned, it is finished. It leaves nothing behind that could stop or change the rest of the program, such as a timer or a second thread.
4. **Correct means that it compiles.** We choose one compiler and keep it. A text that it accepts is a correct C program, and the program does what the compiled code does.

The first agreement makes programs *stronger* than real ones. So if even these programs cannot do something, real ones cannot either. The other direction needs care, and Section 1.5 looks at it.

### Check yourself

1. This function is supposed to decide "is *n* the sum of two primes?" for even *n* > 2: it tries all pairs of primes in order of size, without an upper bound, and returns 1 when it finds a pair. What is missing?
2. "Will there be a power cut tomorrow?" Is this undecidable?

<details><summary>Answers</summary>

1. If no pair exists, the function never stops, so it does not decide the language. The repair is easy here, because both primes must be smaller than *n*: stop after the pairs with numbers below *n*, and return 0.
2. No. It is a single question with an unknown answer, not a problem with infinitely many instances. "Undecidable" does not mean "unknown".

</details>

## 1.4 An impossible program

Here is the problem from the beginning of the chapter.

**The halting problem.** Given the text *p* of a C program and an input *x*: does *p* stop after finitely many steps when it runs with the input *x*?

If *p* stops, we say that it **halts** on *x*. If *p* is not a correct C program, let the answer be no. (An end by a crash counts as halting. The program has stopped.)

### Attempts

It is worth trying first. Suppose we want to write

```c
/* 1 if the program halts on the input, 0 if it runs forever */
int halts(const char *program, const char *input);
```

**Table 1.2** Four ideas, and why each fails.

| idea | why it is not enough |
|---|---|
| Look for `for (;;)` or `while (1)` in the text. | Loops have many forms. `while (n != 1)` may end for one input and not for another. And a program with `for (;;)` may leave the loop with `break`. |
| Run the program and see whether it stops. | If it stops, we know that it halts. If it does not, we never know whether to wait longer. This attempt can say yes, but never no. |
| Run it for an hour. If it still runs, say no. | Some programs need an hour and a minute. |
| Understand the program as a mathematician would. | Take a program that tries *n* = 4, 6, 8, ... and stops at the first even number that is not the sum of two primes. It halts exactly if a famous conjecture of 1742 by Goldbach is false. Nobody has been able to settle it. |

The last row shows how much we are asking. A function `halts` would answer many open questions of mathematics, one call each. That makes us doubt that it exists. But a doubt is not a proof. Perhaps someone will find a brilliant idea next year.

### The proof

The proof does not look at ideas one by one. It takes *any* function `halts`, about which we know nothing, and builds one program on which it is wrong.

This program is called `trouble`. It reads a text. It asks `halts` what the program with this text does *when it gets its own text as input*. And then it does the opposite.

```c
/* ... here stands the complete text of halts ... */

int main(void) {
    static char text[1 << 20];
    size_t n = fread(text, 1, sizeof text - 1, stdin);    /* the whole input */
    text[n] = '\0';
    if (halts(text, text))
        for (;;) { }
    return 0;
}
```

Now let *t* be the complete text of `trouble`, including the text of `halts` with its `#include` lines. We give `trouble` its own text *t* as input. What happens?

<figure>
<img src="../figures/fig01-5.svg" width="680" alt="The program trouble gets its own text t as input. It asks halts about t with input t. If the answer is yes, trouble loops forever, so yes was wrong. If the answer is no, trouble stops, so no was wrong.">
<figcaption><b>Figure 1.5</b> The program <code>trouble</code> with its own text as input. Whatever <code>halts</code> answers, <code>trouble</code> makes the answer wrong.</figcaption>
</figure>

<div class="thm" id="thm-1-3" data-status="proved" data-uses="">

**Theorem 1.3 (halting).** There is no C function `halts` that always returns and that, for every program text *p* and every input *x*, returns 1 if *p* halts on *x* and 0 if *p* does not halt on *x*. The halting problem is undecidable.

</div>
<div class="proof">

*Idea.* Suppose the function exists. Then `trouble` exists, too, and on its own text it both halts and does not halt. That cannot be, so the supposition was wrong.

1. Suppose that there is such a function `halts`. We will derive a contradiction, that is, two statements that cannot both be true.
2. Write the program `trouble` as above: the text of `halts`, followed by `main`. It is a correct C program. Let *t* be its text. The array in `main` stands for one that is as large as the input needs.
3. Run `trouble` with the input *t*. It copies the input, so `text` contains *t*. Then it calls `halts(t, t)`. By our supposition, this call returns, and the result is 1 or 0.
4. *Case 1: the result is 1.* Then `trouble` enters the endless loop. Nothing can end it: `halts` has returned, and by our agreement it left nothing behind. So the program with the text *t* does not halt on the input *t*. But by our supposition, the result 1 means that it halts. This is a contradiction.
5. *Case 2: the result is 0.* Then `trouble` skips the loop and returns. So the program with the text *t* halts on the input *t*. But the result 0 means that it does not halt. This is a contradiction, too.
6. There is no third case. So the supposition of step 1 is false: there is no such function `halts`.
7. If a program decided the halting problem, we could turn it into such a function. So no program decides it.

</div>

Read the proof a second time and check which properties of `halts` it uses. There are three: it is written in C, so that its text can become a part of `trouble`; it always returns; and it is always right. The proof does not ask how `halts` works, how long it takes, or how long its text is. That is why it covers all functions at once, also those that nobody has thought of.

### Common doubts

**"Nobody would run a program on its own text."** This is true and does not matter. `halts` promised to be right for *all* programs and inputs. One wrong answer is enough to break the promise. Besides, the situation is quite normal: a C compiler written in C can compile its own text.

**"Then let us forbid `trouble`, or treat it as a special case."** You may build a better function `halts2` that recognizes this *t* and gives the right answer. But then there is a new program, `trouble2`, which contains the text of `halts2`. On its own text, `halts2` is wrong, or it does not return. Every repair creates a new gap.

**"Perhaps C is too weak, and another language could do it."** The proof needs two things of a language: a program can read a text and call the function, and it can loop forever. Python, Java, or a language of the year 2100 would do. Chapter 12 defines a very simple machine that can do everything these languages can. Then the theorem will no longer speak of C.

**"So nothing can be known about halting."** That is wrong. For very many programs it is easy to see that they halt, and good tools find this out. The theorem forbids one thing only: a tool that is right for *every* program and never says "I don't know". If you give up one of these promises, much is possible.

### Check yourself

1. `halts` is replaced by a function that sometimes returns 2, for "I don't know", but is right whenever it returns 0 or 1. Write `if (halts(text, text) == 1)` in `trouble`. What must the function return for *t*?
2. Where exactly does the proof fail for a function that runs the program and returns 1 when it stops, and otherwise keeps waiting?

<details><summary>Answers</summary>

1. If it returned 1, `trouble` would loop, so 1 would be wrong. If it returned 0, `trouble` would halt, so 0 would be wrong. So it must return 2. For 2, `trouble` halts, so the function does not know something that is in fact true.
2. In step 3: the call need not return. With this function, `trouble` on *t* starts a run of *t* on *t*, which starts another one, and so on. No call ever returns, and `trouble` runs forever. The function never gives a wrong answer, because it gives none.

</details>

## 1.5 Finite machines

You may object: "My computer has 16 gigabytes of memory. It is a finite thing. Does the theorem apply to it?" It is a good question, and the honest answer has two parts.

Look at a small machine first. Its whole memory has four bits, so it holds a number *s* from 0 to 15. In each step, it replaces *s* by the remainder of *s* × *s* + 1 divided by 16. It is supposed to stop when *s* is 7. It begins with *s* = 0.

<figure>
<img src="../figures/fig01-6.svg" width="680" alt="The states of a machine with four bits: 0, 1, 2, 5, 10, and then again 5. After five steps a state returns, so the machine goes around the circle of 5 and 10 forever.">
<figcaption><b>Figure 1.6</b> The states of the small machine. After 10 comes 5, because 10 × 10 + 1 = 101 = 6 × 16 + 5.</figcaption>
</figure>

The states are 0, 1, 2, 5, 10, 5, 10, and so on. When 5 comes for the second time, we know everything. The next step depends only on the state, so the machine must now repeat what it did before. It will never reach 7, and it will never stop.

This works for each machine with a finite memory. Call everything that determines the future of a machine its **configuration**: the contents of the whole memory and the place in the program.

<div class="thm" id="thm-1-4" data-status="proved" data-uses="">

**Theorem 1.4 (finite memory).** Suppose a machine has at most *N* configurations, gets no input while it runs, and its next configuration depends only on the present one. If it has not halted after *N* steps, it never halts.

</div>
<div class="proof">

*Idea.* More visits than configurations means that one configuration came twice.

1. Suppose the machine has not halted after *N* steps. Together with the start, it has visited *N* + 1 configurations.
2. There are only *N* different ones. So at least one configuration was visited twice: after *i* steps and again after *j* steps, with *i* < *j* ≤ *N*.
3. The next configuration depends only on the present one. So what follows step *j* is the same as what followed step *i*. In particular, *j* − *i* steps after step *j*, the same configuration comes again.
4. So the machine repeats the steps from *i* to *j* forever. It did not halt during these steps the first time, so it never halts.

</div>

So for a real computer, halting *is* decidable, if nothing comes in from outside: no keyboard, no network, no clock. A larger machine watches it and counts to *N*. The first part of the answer is therefore: no, strictly speaking, the theorem does not apply.

The second part is the number *N*. A memory of 16 gigabytes has $`2^{37}`$ bits. It can be filled in $`2^{2^{37}}`$ ways. This number has more than 41 billion digits. A machine that did one step per nanosecond since the beginning of the universe would have made a number of steps with 27 digits. So the decision method exists, and it is worthless. A real computer is far closer to the ideal machine with unlimited memory than to a machine whose circles one can wait for.

That is why theory uses unlimited memory. It is a simplification, as when a physicist ignores the resistance of the air, and it gives the right picture.

### Check yourself

1. A machine has 20 bits of memory and a program with 8 lines, and it executes one line per step. After how many steps without halting are you sure that it never halts?
2. Why does Theorem 1.4 forbid input during the run?

<details><summary>Answers</summary>

1. $`N = 8 \times 2^{20}`$ = 8,388,608 configurations. After so many steps.
2. With input, the next configuration depends also on what arrives from outside. The machine could come to the same configuration twice and then continue in a different way, because another key was pressed.

</details>

## 1.6 One impossible program leads to others

Is the halting problem a strange exception? No. Once one problem is known to be impossible, others follow, and the proofs get shorter.

Take a question that sounds more modest: *given a program and an input, will it ever print the word "hello"?* Suppose we had a function for it:

```c
int prints_hello(const char *program, const char *input);
```

Then we could build `halts`. Given a program *p* and an input *x*, we first write a *new* program *q*. It does what *p* does on *x*, but without any output. When *p* is finished, *q* prints "hello". Then we call `prints_hello` for *q*.

How can *q* do what another program does? With an **interpreter**: a program that reads the text of a program and carries it out, one step at a time. Python is run this way, and there are interpreters for C as well. An interpreter keeps the memory of *p* in its own memory. So it stays in control, whatever *p* does. If *p* calls `exit`, or if *p* crashes, only the *interpreted* program ends, and the interpreter goes on.

<figure>
<img src="../figures/fig01-7.svg" width="680" alt="How a checker for hello would solve the halting problem. From a program p and an input x, build a new program q that runs p on x silently and then prints hello. Ask whether q prints hello. The answer is yes exactly if p halts on x.">
<figcaption><b>Figure 1.7</b> With a function <code>prints_hello</code>, we could decide the halting problem.</figcaption>
</figure>

<div class="thm" id="thm-1-5" data-status="proved" data-uses="1.3">

**Theorem 1.5 (hello).** No C function that always returns can tell, for every program *q* and every input, whether *q* prints the word "hello" at some time.

</div>
<div class="proof">

*Idea.* Such a function would give us a correct `halts`, and Theorem 1.3 says that there is none.

1. Suppose that `prints_hello` is such a function. Let *p* be a program text and *x* an input.
2. If *p* is not a correct C program, return 0. A compiler can check this, and it always stops.
3. Otherwise, write the text of a new program *q*. It consists of a C interpreter, which is always the same, and of two string constants with the texts of *p* and *x*. *q* interprets *p* step by step. When *p* reads its input, *q* gives it the symbols of *x*. When *p* prints something, *q* throws it away. When *p* has stopped, by the end of `main`, by `exit`, or by a crash, *q* prints "hello" and stops. To write this text we only put strings together, and that always ends.
4. If *p* halts on *x*, then the interpretation ends, and *q* prints "hello". If *p* does not halt on *x*, then *q* interprets *p* forever, and it prints nothing at all, because the output of *p* is thrown away.
5. So *q* prints "hello" exactly if *p* halts on *x*. Return the result of `prints_hello` for *q* and the empty input. (*q* does not look at its own input.) This is a function that always returns and is right for all *p* and *x*, so it is the function `halts` of Theorem 1.3.
6. By Theorem 1.3, that function does not exist. So the supposition of step 1 is false.

</div>

Notice what step 3 does *not* do. It does not run *p*. We only write the text of a program that would run it. If our method ran *p*, it could wait forever.

This way of thinking is called a **reduction**: we turn each instance of one problem into an instance of another one with the same answer. A reduction from A to B says that B is at least as hard as A. If A is impossible, B is impossible as well. Be careful with the direction. We used the *new* problem to solve the *known* one. If you solve the new problem with the help of `halts`, you have shown nothing about its difficulty.

In the same way, one can show that no program decides whether two programs always give the same output, whether a certain line of a program is ever reached, or whether a program ever divides by zero. The quiz asks you for one of them. So no tool can mark all unreachable lines, or all bugs of these kinds, without also marking harmless lines.

### Check yourself

1. Why must *q* throw away the output of *p*?
2. A friend says: "To decide whether a program prints hello, first call `halts`. If it halts, run it and look. So `prints_hello` is impossible, because `halts` is." What is wrong with this argument?

<details><summary>Answers</summary>

1. Otherwise *p* itself could print "hello" and then run forever. The function would say yes, although *p* does not halt.
2. The direction. This shows how to get part of `prints_hello` from `halts`. It does not show that `prints_hello` needs `halts`. There could be another way that avoids it. In a proof of impossibility, the *known* impossible problem must be solved with the help of the new one.

</details>

## 1.7 Three kinds of limits

No program can decide halting. But most problems that you meet at work are decidable, and still computers fail at some of them. The reason is time.

Suppose a computer does a billion steps per second. One program needs $`n^2`$ steps for an input of size *n*, and another one needs $`2^n`$, for example because it tries all subsets of *n* things.

<figure>
<img src="../figures/fig01-8.svg" width="680" alt="Time for problems of size n at a billion steps a second. With n squared steps, size 100 takes 10 microseconds. With 2 to the n steps, size 30 takes 1.1 seconds, size 60 takes 36.5 years, and size 100 takes 40 thousand billion years.">
<figcaption><b>Figure 1.8</b> Times at a billion steps per second. Each mark on the scale is far away from the next one: the scale counts zeros, not seconds.</figcaption>
</figure>

For *n* = 30, the second program needs 1.1 seconds. For *n* = 60, it needs 36.5 years, and for *n* = 100 about 40 trillion years. A computer that is a thousand times as fast helps little. It can handle *n* larger by 10 in the same time, because $`2^{10}`$ is about a thousand.

A time that grows like $`2^n`$ is called **exponential**. A time that grows like $`n^2`$ or another fixed power of *n* is much better for large *n*. For now, we call a method *fast* if its time grows no faster than some fixed power of the input size.

So this book looks at three kinds of limits.

**Table 1.3** Three kinds of limits, with one example each.

| limit | example | what is known |
|---|---|---|
| **impossible** | Does a given program halt on a given input? | proved: no program decides it (Theorem 1.3) |
| **possible, but provably slow** | Can the player to move force a win in this position of chess, on a board with *n* × *n* squares? | proved, for a natural extension of the rules: every method needs, on some positions, a time that grows faster than $`n^2`$, $`n^3`$, or any other fixed power of *n* [7] |
| **possible, but perhaps slow** | Given a list of numbers and a target, can some of the numbers be added to exactly the target? | if the numbers may be long, every known method needs exponential time on some inputs. Nobody can prove that a fast one does not exist |

The third row is the most important in practice. It contains many problems, from planning and packing to the design of chips. Thousands of them, the one in the table included, are connected: a fast method for one of these would give a fast method for all of these. Whether it exists is the most famous open question of computer science.

You will also see that limits have a good side. If a problem is hard for everybody, it is hard for an attacker, too. Cryptography is built on that.

### Check yourself

1. A program needs $`2^n`$ steps and handles *n* = 40 within a day. You buy a computer that is 1,000,000 times as fast. Which *n* does it handle in a day?

<details><summary>Answer</summary>

1. About 60, because a million is about $`2^{20}`$.

</details>

## From idea to use

**The question.** In 1928, David Hilbert and Wilhelm Ackermann asked for a method that decides, for every statement in a certain language of logic, whether it is valid, that is, true whatever its symbols stand for. They called it the *Entscheidungsproblem*, German for "decision problem". At that time, one could answer such a question with yes, by giving a method. To answer no, one needed something new: a definition of "method" that covers all methods.

**The answer.** In 1936, two people gave it. Alonzo Church used a system in which everything is a function [2, 3], and Alan Turing described a simple imaginary machine [1]. Turing showed that no machine can tell whether a given machine will print infinitely many digits, or whether it will ever print a certain symbol. From this he concluded that Hilbert's method cannot exist. His paper was printed in the volume that ended in 1937, so you find both years.

**The name.** The words "halting problem" are not in Turing's paper. Stephen Kleene stated the problem in a book of 1952, and Martin Davis used the name in 1958 [5]. The short proof with an ordinary programming language, which this chapter follows, was published by Christopher Strachey in 1965 in a letter of one page with the title "An impossible program" [4].

**The use today.** You cannot build a product out of a theorem that says "impossible". Theorem 1.3 has no direct use. But it tells engineers which promise they must give up, and you can see their choices in real tools:

- *Give up some programs.* The Linux kernel lets users load small programs, called eBPF programs, into the running system. One that never ended would be a disaster. So a part of the kernel, the verifier, examines each program first, and it accepts only those for which it can show within a fixed amount of work that they end. At present, it gives up after one million examined instructions [6]. It refuses some programs that would be harmless. That is the price.
- *Give up certainty.* A compiler warns that a variable "may be used uninitialized". The word "may" is honest: the tool does not know.
- *Give up the end.* A server or an operating system is not supposed to halt at all. There one asks other questions, such as whether each request gets an answer in the end.

## Summary

- A problem is a question with a parameter, and an instance is one concrete case. A decision problem has the answers yes and no.
- With an encoding, instances are strings, and a decision problem is a language: the set of strings with the answer yes. An encoding must be reversible.
- A program decides a language if it stops on every input with the right answer. Finite languages are always decidable, and so is every single question, even if nobody knows the answer.
- The halting problem is undecidable. Whatever function claims to solve it, a program that contains this function can do the opposite of its prediction.
- For a machine with *N* configurations, halting is decidable by waiting *N* steps. For real memories, *N* is so large that this is of no use.
- A reduction uses a supposed solution of a new problem to solve a known one. If the known one is impossible, so is the new one.
- Some limits are absolute, some are about time, and some are only suspected.

This chapter leaves out an exact definition of "program". For the proofs here, your knowledge of C was enough. A later part of the book replaces C by a machine that is small enough to be described in a few lines.

## Lab 1: Trouble for every checker

**Goal.** Encode pairs, defeat five halting checkers, and write one that is always right, for a small machine. **Time:** about 90 minutes. **Files:** [lab-01.zip](https://leorium.com/toc/downloads/lab-01.zip). Unpack it, and open a terminal in its folder. You need a C compiler that accepts `-std=c23`, such as GCC 14 or Clang 18, or a newer one.

```bash
sh run.sh
```

**Part 1. Predictions (10 minutes).** Fill in `predict.h`, on paper first.

**Part 2. Pairs (25 minutes).** Write `encode_pair` and `decode_pair` in `lab.c`. You may use the rule of Lemma 1.1 or your own. The test encodes all 3,969 pairs of strings up to length 5. It also tries some pairs of longer strings. And it gives `decode_pair` strings that are not codes, which it must refuse.

**Part 3. Trouble (20 minutes).** The folder `checkers` has five functions `halts`. All are wrong, each in its own way. Complete `trouble.c` so that it defeats all five. The same text must work for each of them. The test puts your text below each checker, compiles both together, and runs the program with its own text as input. Then it compares what the checker said with what the program did.

The test waits one second and then writes "still runs after a second". By Theorem 1.3, no test could do better in general. Here you know the reason why it runs, so you can be sure.

**Part 4. A checker that is right (25 minutes).** `halts_small` gets a machine with 16 bits of memory: a function `step`, a start, and the state in which the machine stops. Return the right answer for every machine, and call `step` at most 65,536 times. *Hint:* Theorem 1.4.

**Questions to answer afterward.** (a) Put a sixth file with a checker of your own into the folder `checkers`. It should give the right answer for your five programs from Part 3. The test will include it. Does it survive? (b) In Part 4, two tests need 65,535 steps. What happens if your loop is one step too short? (c) Your `halts_small` uses almost no memory. With 65,536 bits of extra memory, it could often stop earlier. How?

<details><summary>Solution and answers (open after trying)</summary>

```c
void encode_pair(const char *x, const char *y, char *out) {
    for (; *x; x++) { *out++ = *x; *out++ = *x; }    /* each bit of x twice */
    *out++ = '0'; *out++ = '1';                      /* the separator */
    strcpy(out, y);
}

int decode_pair(const char *s, char *x, char *y) {
    while (s[0] && s[0] == s[1]) { *x++ = s[0]; s += 2; }
    *x = '\0';
    if (s[0] != '0' || s[1] != '1') return 0;        /* no separator: not a code */
    strcpy(y, s + 2);
    return 1;
}
```

```c
int main(void) {
    static char text[1 << 20];
    size_t n = fread(text, 1, sizeof text - 1, stdin);    /* the whole input */
    text[n] = '\0';
    if (halts(text, text))
        for (;;) { }
    return 0;
}

```

```c
int halts_small(uint16_t (*step)(uint16_t), uint16_t start, uint16_t stop) {
    uint16_t s = start;
    for (long visited = 1; visited <= 65536; visited++) {
        if (s == stop) return 1;
        s = step(s);
    }
    return 0;                                        /* some state came twice */
}
```

The predictions are 256, 15, 128 (each of the 7 strings is in the language or not, so $`2^7`$), 4096 (4 × $`2^{10}`$), and 10 (2 × 3 + 2 + 2).

(a) It can recognize these five texts and give the right answers. But the test puts your `trouble.c` below the sixth checker, too, and this is a new text. The sixth checker is wrong on it. (b) Both machines that count around reach their goal only at the very end. A loop that is one step too short says "runs forever". (c) Keep one bit for each state and set it when the state is visited. When a state comes whose bit is already set, return 0 at once. That needs memory in place of time.

</details>

## Quiz 1

Allow 60 minutes, on paper.

1. Give the alphabet, the language, and three instances (two with yes, one with no) for the problem "is the string a palindrome?" over the letters a and b. A palindrome reads the same in both directions.

2. How many strings over {0, 1} have length at most 10? How many languages contain only strings of length at most 1?

3. (a) Encode the pair (011, 10) by the rule of Lemma 1.1. (b) Take 0011110101 apart. (c) Someone writes a triple (*x*, *y*, *z*) as the pair (*x*, (*y*, *z*)) and a list with two parts as a pair, and does not say which of the two it is. Find a triple and a list with the same code.

4. Which of these languages are certainly decidable? Give a reason of one sentence. (a) All prime numbers with fewer than a million digits. (b) The language {1} if there is life on Mars, and {0} otherwise. (c) All texts of C programs that contain the word `goto`. (d) All pairs (*p*, *x*) such that *p* halts on *x* within 1,000 steps.

5. A machine has a memory of 3 bytes and a program with 100 lines, executes one line per step, and gets no input. How long do you have to wait at a million steps per second, until you know whether it halts?

6. In the proof of Theorem 1.3, someone replaces the endless loop in `trouble` by `return 1;`. Does the proof still work? Why?

7. A company sells a function `halts10` that is only meant for programs whose text has at most 10,000 characters. For these it promises the right answer for every input. The text of `halts10` has 12,000 characters. Does Theorem 1.3 show that it cannot work? Discuss.

8. Prove by a reduction: no C function that always returns can tell for every program *q* and every input whether *q* ever divides by zero. Write the steps as in the proof of Theorem 1.5.

9. A colleague "proves" that the problem "does the program *p* contain more than 100 lines?" is undecidable: "Suppose we could decide it. The number of lines of *p* does not tell whether *p* halts. Halting is undecidable. Contradiction." Find the flaw. Then say what a correct reduction would have to do, and why it cannot exist.

10. Consider the set *K* of all program texts *p* such that *p* halts when its own text is the input. (a) Is *K* undecidable? Look closely at which calls of `halts` the program `trouble` makes. (b) Is there a program that stops with yes for each *p* in *K*, and for the others stops with no *or runs forever*? (c) Is there one that stops with yes for each *p* that is *not* in *K*, and never says yes for a *p* in *K*? You may use that two programs can be run side by side, one step each in turn.

11. Which promise does each of these four tools give up, as in "From idea to use"? Give one situation in which each is the right choice: (a) a test that runs a program for 10 seconds and reports "no problem found"; (b) a programming language without loops and without recursion; (c) a tool that reports every possible endless loop, but also many harmless ones; (d) a tool that may itself run forever, but is right whenever it answers.

<details><summary>Answers</summary>

1. The alphabet is {a, b}. The language is the set of all strings over it that read the same in both directions: ε, a, b, aa, bb, aba, bab, and so on. Yes: abba and a. No: ab.

2. $`2^{11} - 1`$ = 2047. There are 3 strings of length at most 1 (ε, 0, 1), so there are $`2^3`$ = 8 languages, including the empty one.

3. (a) 00 11 11 01 10, so 0011110110. (b) 00 11 11 01 01, so *x* = 011 and *y* = 01. (c) For example, the triple (0, 1, 1): the inner pair (1, 1) has the code 11011, and (0, 11011) has the code 000111011. This is also the code of the list with the two parts 0 and 11011.

4. All four. (a) The language is finite, so Theorem 1.2 applies. Direct tests also work. (b) It is one of two finite languages, although we do not know which. (c) A program can search the text for the word. (d) Run *p* on *x* for at most 1,000 steps, and then answer. This always ends.

5. 3 bytes are 24 bits, so *N* = 100 × $`2^{24}`$ = 1,677,721,600 configurations. At a million steps per second, that is about 1,678 seconds, or 28 minutes.

6. No. In case 1, `trouble` now halts, and `halts` said that it halts. So there is no contradiction. The proof needs a program that does the *opposite* of the prediction.

7. Not directly. `trouble` contains the text of `halts10`, so *t* is longer than 12,000 characters, and `halts10` promised nothing for it. In fact, a correct function *exists* for finitely many instances, and it may be long. If only finitely many inputs are allowed, too, it is a table (Theorem 1.2). For all inputs, the question is harder. Consider an interpreter, as in Section 1.6, that reads the program and its input as a pair. If such a program fits into 10,000 characters, then `halts10` could decide the halting problem for *every* program *p*: ask it about the interpreter, with the pair (*p*, *x*) as input. Then Theorem 1.3 shows that `halts10` cannot work. Interpreters for simple languages with unlimited memory are this short, and those languages can do everything that C can. So the promise is impossible, but the proof needs this extra idea.

8. (1) Suppose the function `divides` exists. Let *p* and *x* be given. (2) If *p* is not a correct program, return 0. (3) Write the text of *q*: an interpreter with *p* and *x* as constants. Before each division of *p*, the interpreter looks at the divisor. If it is zero, *p* crashes at this point, so *q* treats *p* as stopped, without dividing. When *p* has stopped, *q* calculates 1 / 0. (4) If *p* halts on *x*, then the interpretation ends, and *q* divides by zero. If *p* does not halt on *x*, then *q* interprets forever, and because of the check it never divides by zero. (5) So the result of `divides` for *q* says whether *p* halts on *x*. This would be the function of Theorem 1.3, which does not exist. The check in step 3 is the point that is often forgotten.

9. The argument shows only that *one* way to decide halting, by looking at the number of lines, does not work. It never uses the decision about 100 lines to *build* a halting checker, so there is no contradiction. A correct reduction would have to turn each (*p*, *x*) into a program *q* that has more than 100 lines exactly if *p* halts on *x*, by a method that always ends. It cannot exist, because the problem is decidable: count the lines of *q*. Together, this would decide halting.

10. (a) Yes. `trouble` calls `halts` only with two equal arguments. So the proof already works for a function with one argument that decides *K*. (b) Yes: run *p* on its own text, and say yes when it stops. For *p* outside of *K*, it runs forever. (c) No. Suppose it existed. Run it and the program of (b) side by side for the same *p*. If *p* is in *K*, the one of (b) says yes at some time. If not, the one of (c) does. So one of them always stops, and we would know the answer. That would decide *K*, against (a).

11. (a) gives up certainty: "no problem found" is not a proof. Good for everyday testing of many small programs. (b) gives up some programs: every program in this language halts, but much cannot be written in it. Good for configuration files or for code that runs inside a kernel. (c) gives up precision and accepts false alarms. Good when a missed endless loop would be very expensive, as in a medical device, and somebody has the time to look at each report. (d) gives up the guarantee of an answer. Good for a researcher who can wait and stop the tool by hand.

If you missed question 1, 2, or 3, reread Section 1.2. For 4, reread 1.3; for 5, 1.5; for 6, 7, and 10, 1.4; for 8 and 9, 1.6; and for 11, "From idea to use".

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| problem, instance | 問題、問題實例 | decidable, undecidable | 可判定、不可判定 |
| decision problem | 決策問題 | halting problem | 停機問題 |
| alphabet | 字母表 | contradiction | 矛盾 |
| string, empty string | 字串、空字串 | configuration | 組態 |
| language | 語言 | reduction | 歸約 |
| encoding | 編碼 | lemma, theorem | 引理、定理 |

## References

1. A. M. Turing, "On Computable Numbers, with an Application to the Entscheidungsproblem", *Proceedings of the London Mathematical Society* s2-42(1), 1937, pp. 230–265. [doi:10.1112/plms/s2-42.1.230](https://doi.org/10.1112/plms/s2-42.1.230). Read in November 1936. Section 8 has the problems about machines, and Section 11 the answer to Hilbert's question. Worth reading once you know Turing's machines.
2. Alonzo Church, "An Unsolvable Problem of Elementary Number Theory", *American Journal of Mathematics* 58(2), 1936, pp. 345–363. [doi:10.2307/2371045](https://doi.org/10.2307/2371045).
3. Alonzo Church, "A Note on the Entscheidungsproblem", *Journal of Symbolic Logic* 1(1), 1936, pp. 40–41. [doi:10.2307/2269326](https://doi.org/10.2307/2269326). Two pages that carry the result over to Hilbert's question. A correction appeared in the same volume.
4. C. Strachey, "An Impossible Program", *The Computer Journal* 7(4), 1965, p. 313. [doi:10.1093/comjnl/7.4.313](https://doi.org/10.1093/comjnl/7.4.313). One page, and worth reading in full.
5. Salvador Lucas, "The Origins of the Halting Problem", *Journal of Logical and Algebraic Methods in Programming* 121, 2021, article 100687. [doi:10.1016/j.jlamp.2021.100687](https://doi.org/10.1016/j.jlamp.2021.100687). Who said what, and when.
6. The Linux kernel documentation, ["eBPF verifier"](https://docs.kernel.org/bpf/verifier.html) and ["BPF Design Q&A"](https://docs.kernel.org/bpf/bpf_design_QA.html), the question about the limits of the verifier. Read in December 2026.
7. Aviezri S. Fraenkel and David Lichtenstein, "Computing a Perfect Strategy for *n* × *n* Chess Requires Time Exponential in *n*", *Journal of Combinatorial Theory, Series A* 31(2), 1981, pp. 199–214. [doi:10.1016/0097-3165(81)90016-9](https://doi.org/10.1016/0097-3165(81)90016-9).
