# Chapter 16. Other definitions of computation

In 1936, nobody had a computer, and three people answered the question "what can be calculated?" in three ways. Alan Turing took a machine with a tape. Stephen Kleene took functions that are built from smaller functions. Alonzo Church took a language with only one idea: a function without a name.

Chapter 12 promised that all three give the same result. Now we prove it. On the way, we answer two questions that every programmer meets:

- Suppose a language has only `for` loops, and the number of rounds is fixed when a loop begins. Then every program stops. What have we lost?
- Suppose a language has only functions: no numbers, no `if`, no loops, no recursion. What is left?

The answers are surprising. The first language loses something, although it can calculate almost everything that you will ever need. The second one loses nothing.

By the end of the chapter you should be able to:

- say which functions can be calculated with `for` loops only, and prove that Ackermann's function is not one of them;
- explain why every language in which all programs stop, and that has an interpreter, must miss something;
- show that one `while` loop is enough for any program;
- evaluate terms of the lambda calculus by hand, and write numbers, `if`, and recursion with functions alone;
- translate a program with counters into one term, and explain why questions about terms are undecidable;
- remove all variables from a term.

You need Chapters 12, 13, and 14. In this chapter, "number" means a whole number ≥ 0.

## 16.1 Only for loops

<div class="thm" id="thm-16-1" data-status="definition" data-uses="">

**Definition 16.1 (loop program).** A **loop program** uses finitely many registers *X*, *Y*, *Z*, ..., each of which contains a number. It is a list of instructions of four kinds:

`X = 0`;  `X = X + 1`;  `X = Y`;  and `loop X { ... }`, where the dots are again a list of instructions.

`loop X` reads *X* once, at the beginning, and then executes its list as many times as this number says. (It does not matter if the list changes *X*.) The program **computes** a function *f* of *k* numbers if the following holds: when it starts with the arguments in the first *k* registers and 0 in all others, *f* of these arguments is in the register *Z* at the end. (*Z* is only for the result. It is never one of the first *k* registers.)

</div>

There is no subtraction, no `if`, and no `while`. Here is multiplication, and next to it a little trick:

```c
/* Z = X * Y */              /* Z = X - 1, or 0 if X is 0 */
Z = 0                        Z = 0
loop X {                     T = 0
    loop Y {                 loop X {
        Z = Z + 1                Z = T
    }                            T = T + 1
}                            }
```

<figure>
<img src="../figures/fig16-1.svg" width="680" alt="The program for minus one with X = 4. Z always gets the old value of T, so it stays one behind.">
<figcaption><b>Figure 16.1</b> The trick on the right side for <i>X</i> = 4. <i>Z</i> is always one step late.</figcaption>
</figure>

With "minus one" in a loop, we get subtraction. We write *x* ∸ *y* for *x* − *y*, or 0 if this would be negative. With subtraction, we get tests: 1 ∸ *x* is 1 if *x* = 0, and otherwise 0. So `loop C { ... }` with *C* = 1 or 0 is an `if`.

Every loop program stops. The reason: a loop repeats a list that stops, and the number of rounds is fixed.

**The same functions, without registers.** Mathematicians had described these functions long before there were programs, as follows.

<div class="thm" id="thm-16-2" data-status="definition" data-uses="">

**Definition 16.2 (primitive recursive).** The following functions are **primitive recursive**, and no others. (A function may also have 0 arguments. Then it is a constant.)

1. the constant 0; the function that adds 1; and for 1 ≤ *i* ≤ *k*, the function of *k* arguments that returns the *i*-th one;
2. *putting functions into a function*: if *g* (with *m* arguments) and $`h_1, \ldots, h_m`$ (with *k* arguments) are primitive recursive, then so is $`f(\bar x) = g(h_1(\bar x), \ldots, h_m(\bar x))`$, where $`\bar x`$ is short for the *k* arguments;
3. *simple recursion*: if *g* and *h* are primitive recursive, then so is the function *f* with

```math
f(0, \bar y) = g(\bar y), \qquad f(n + 1, \bar y) = h(n, f(n, \bar y), \bar y).
```

</div>

For example, *x* + *y* is given by 0 + *y* = *y* and (*n* + 1) + *y* = (*n* + *y*) + 1. Multiplication uses addition: 0 · *y* = 0 and (*n* + 1) · *y* = *n* · *y* + *y*. "Minus one" is *p*(0) = 0 and *p*(*n* + 1) = *n*. Here *h* throws its second argument away. This is the trick of Figure 16.1 again.

A loop changes many registers at the same time, but a simple recursion makes only one number. So we first pack several numbers into one.

<div class="thm" id="thm-16-3" data-status="proved" data-uses="16.2">

**Theorem 16.3 (pairs).** Let *T*(*n*) = 0 + 1 + 2 + ... + *n*, and pair(*a*, *b*) = *T*(*a* + *b*) + *b*. Every number *p* is pair(*a*, *b*) for exactly one pair of numbers. The function pair and the two functions left(*p*) = *a* and right(*p*) = *b* are primitive recursive.

</div>
<div class="proof">

1. *T*(*s* + 1) = *T*(*s*) + *s* + 1. So for each *p*, there is exactly one *s* with *T*(*s*) ≤ *p* < *T*(*s* + 1), and then *p* = *T*(*s*) + *b* with 0 ≤ *b* ≤ *s*. So *p* = pair(*s* − *b*, *b*). If *p* = pair(*a*, *b*), then *T*(*a* + *b*) ≤ *p* < *T*(*a* + *b* + 1), so *a* + *b* is this *s*. So there is only one pair.
2. Addition, "minus one", and *x* ∸ *y* are primitive recursive: *x* ∸ 0 = *x*, and *x* ∸ (*n* + 1) = *p*(*x* ∸ *n*). (Here the recursion is over the second argument. Rule 2 allows us to change the order of arguments.) *T* is, too: *T*(0) = 0 and *T*(*n* + 1) = *T*(*n*) + *n* + 1. So pair is primitive recursive.
3. The number 1 ∸ (*x* ∸ *y*) is 1 if *x* ≤ *y*, and otherwise 0.
4. Let *w*(*p*) be the number *s* of step 1. We have *w*(0) = 0. From *p* to *p* + 1, it grows by 0 or 1: *T*(*w*(*p*) + 1) ≥ *p* + 1, and the next number of the form *T*(*s*) is at least 2 larger, so it is more than *p* + 1. So *w*(*p* + 1) = *w*(*p*) + (1 ∸ (*T*(*w*(*p*) + 1) ∸ (*p* + 1))). This is a simple recursion.
5. right(*p*) = *p* ∸ *T*(*w*(*p*)), and left(*p*) = *w*(*p*) ∸ right(*p*).

</div>

For more numbers, use pairs of pairs: pair(*a*, pair(*b*, *c*)), and so on. So a list with a fixed length is one number.

<div class="thm" id="thm-16-4" data-status="proved" data-uses="16.1 16.2 16.3">

**Theorem 16.4 (loops and recursion; Meyer and Ritchie, 1967 [23]).** A function is computed by a loop program if and only if it is primitive recursive.

</div>
<div class="proof">

1. *From functions to programs.* We show that each primitive recursive function has a loop program that also leaves its arguments as they were. For this, it copies them first, and it sets all its helper registers to 0. For the three functions of rule 1, one or two instructions are enough.
2. For rule 2, calculate $`h_1(\bar x), \ldots, h_m(\bar x)`$ one after the other, store them in new registers, and then calculate *g* from these.
3. For rule 3, with the first argument in *N*: calculate *F* = $`g(\bar y)`$, set *I* = 0, and then `loop N { F = h(I, F, y); I = I + 1 }`. After *i* rounds, *I* = *i* and *F* = $`f(i, \bar y)`$.
4. *From programs to functions.* Let the program have the registers $`X_1, \ldots, X_r`$. We show for each list of instructions: there is a primitive recursive function that takes the pack of all register values before, and returns the pack of all values after it. The *pack* is the one number of Theorem 16.3, and unpacking is primitive recursive.
5. For the three simple instructions: unpack, change one value, and pack again. The empty list changes nothing. For two lists one after the other, put one function into the other.
6. For `loop X { P }`, let *h* be the function for *P*. The function *f*(0, *s*) = *s* and *f*(*n* + 1, *s*) = *h*(*f*(*n*, *s*)) gives the pack after *n* rounds. The loop makes the pack *s* into *f*(*x*, *s*), where *x* is the value of *X* in *s*.
7. For the whole program: pack the arguments and the zeros, use this function, and unpack *Z*.

</div>

Which functions of everyday life are of this kind? Nearly all. Sorting a list, testing whether a number is prime, multiplying matrices, checking a proof: for all of these, one can say before each loop how many rounds are enough. More generally, if a program needs at most $`2^n`$ steps, or $`2^{2^n}`$, then a loop program can do its work: it calculates this number first, and then simulates so many steps. (The simulation is in the proof of Theorem 16.7.)

### Check yourself

1. Write a loop program for *Z* = 1 if *X* > 0, and otherwise *Z* = 0.
2. In `loop X { X = X + 1 }`, *X* is 5 at the beginning. What is it at the end?
3. What are left(17) and right(17)?
4. Write *x*! as a simple recursion.

<details><summary>Answers</summary>

1. `Z = 0`, `loop X { Z = 0; Z = Z + 1 }`. If *X* = 0, the loop does nothing.
2. The number of rounds is fixed at 5. So 10.
3. *T*(5) = 15 ≤ 17 < 21 = *T*(6). So *s* = 5, right = 2, and left = 3. Check: *T*(5) + 2 = 17.
4. We have 0! = 1 and (*n* + 1)! = (*n* + 1) · *n*!. So *h*(*n*, *f*) = (*n* + 1) · *f*.

</details>

## 16.2 What for loops cannot do

Is there a function that a program can calculate, but no loop program can? Yes, and there are two proofs. The first one is short and works for *every* language of this kind.

<div class="thm" id="thm-16-5" data-status="proved" data-uses="">

**Theorem 16.5 (a language that always stops misses something).** Let *L* be a programming language in which every program takes one number and stops with one number. Let its programs be numbered 0, 1, 2, ..., and suppose that there is an interpreter *U*: a program in some other language that stops for all *p* and *n*, with *U*(*p*, *n*) = the result of program number *p* for the input *n*. Then the function *D*(*n*) = *U*(*n*, *n*) + 1 can be calculated by a program that always stops, but not by any program in *L*.

</div>
<div class="proof">

1. *U* always stops, so the program for *D* does, too.
2. Suppose that program number *d* of *L* computes *D*. Then *D*(*d*) = *U*(*d*, *d*), by the definition of *U*. But *D*(*d*) = *U*(*d*, *d*) + 1. This is a contradiction.

</div>

<figure>
<img src="../figures/fig16-8.svg" width="680" alt="A table of programs and inputs in a language whose programs all stop. The function that adds one on the diagonal is in no row.">
<figcaption><b>Figure 16.2</b> The first five programs of such a language (with invented results). <i>D</i> differs from program 0 at input 0, from program 1 at input 1, and so on.</figcaption>
</figure>

This is the diagonal argument of Theorem 13.3 again. Loop programs can be numbered (write them as texts, and sort them by length and alphabet), and an interpreter for them is an exercise for an afternoon. So some function that always has a value is not primitive recursive. But the theorem says more: we cannot repair this by adding better loops. **If all programs of a language stop, and one can write an interpreter for it, then the language is not complete.** The possibility to run forever is the price for being able to say everything.

Why does the argument not break languages such as C? There, *U*(*d*, *d*) can run forever, and then "+ 1" changes nothing.

**A natural example.** The function *D* is artificial. In 1928, Wilhelm Ackermann found a function that simply grows too fast [1]. We use a simpler version with two arguments. It goes back to Rózsa Péter, 1935 [2], and the first line in this form to Raphael Robinson, 1948 [21]:

```math
A(0, n) = n + 1, \quad A(m + 1, 0) = A(m, 1), \quad A(m + 1, n + 1) = A(m, A(m + 1, n)).
```

It has a value for all *m* and *n*, by induction on *m*, and for each *m* by induction on *n*: the first line needs nothing, the second one only a smaller *m*, and in the third one, the inner value has the same *m* and a smaller *n*, and the outer one has a smaller *m*.

<figure>
<img src="../figures/fig16-2.svg" width="680" alt="Values of Ackermann's function. Row 0 adds one, row 1 adds two, row 2 doubles, row 3 makes powers of two, and row 4 makes towers of powers.">
<figcaption><b>Figure 16.3</b> Values of <i>A</i>(<i>m</i>, <i>n</i>). <i>A</i>(4, 2) = 2<sup>65,536</sup> − 3 has 19,729 digits. <i>A</i>(4, 3) = 2<sup><i>A</i>(4, 2) + 3</sup> − 3.</figcaption>
</figure>

<figure>
<img src="../figures/fig16-3.svg" width="680" alt="A(3, 3) as a chain. Begin with 1, and use the row above four times: 1, 5, 13, 29, 61.">
<figcaption><b>Figure 16.4</b> Each row repeats the row above it. So for each <i>fixed m</i>, a loop program can do it, with one more loop inside another for each row. For the whole table, the number of loops inside each other would have to depend on the input. A program cannot do this.</figcaption>
</figure>

The figure gives the idea. Now the proof.

<div class="thm" id="thm-16-6" data-status="proved" data-uses="16.1 16.4">

**Theorem 16.6 (Ackermann).** (a) For each loop program *P*, there is a number *m* with this property: if all registers contain numbers ≤ *t* at the beginning, then they contain numbers ≤ *A*(*m*, *t*) at the end, for every *t*.

(b) So the functions *A*(*n*, *n*) and *A*(*m*, *n*) are not primitive recursive.

</div>
<div class="proof">

*Idea.* A loop climbs at most two rows in the table, and so does "one list after the other". A program has only finitely many parts.

1. *For all m and n: A(m, n) > n and A(m, n + 1) > A(m, n).* We use induction on *m*. For *m* = 0, it says *n* + 1 > *n* and *n* + 2 > *n* + 1. Now let it be true for *m*. We have *A*(*m* + 1, *n* + 1) = *A*(*m*, *A*(*m* + 1, *n*)) > *A*(*m* + 1, *n*), by the first part for *m*. So row *m* + 1 grows with each step. It begins with *A*(*m* + 1, 0) = *A*(*m*, 1) > 1. A row of whole numbers that begins above 0 and grows with each step has values greater than *n* at place *n*.
2. *A(m + 1, n) ≥ A(m, n + 1).* We use induction on *n*. For *n* = 0, both are equal. For *n* + 1: by induction and step 1, *A*(*m* + 1, *n*) ≥ *A*(*m*, *n* + 1) ≥ *n* + 2. So *A*(*m* + 1, *n* + 1) = *A*(*m*, *A*(*m* + 1, *n*)) ≥ *A*(*m*, *n* + 2). With step 1, it follows that *A*(*m* + 1, *n*) > *A*(*m*, *n*). So the table grows downward, too.
3. *A(a, A(b, n)) ≤ A(c + 2, n) for c = the larger one of a and b.* By steps 1 and 2, the left side is at most *A*(*c*, *A*(*c* + 1, *n*)) = *A*(*c* + 1, *n* + 1) ≤ *A*(*c* + 2, *n*).
4. *Now (a), by induction on the program.* One simple instruction (or an empty list) gives at most *t* + 1 = *A*(0, *t*).
5. *Two lists one after the other*, with the numbers *b* and *a*: the values are at most *A*(*b*, *t*) after the first list, and so at most *A*(*a*, *A*(*b*, *t*)) after the second one. By step 3, there is a number for both together.
6. *A loop* `loop X { P }`, where *P* has the number *a*. Let $`B_0`$ = *t* and $`B_{k+1}`$ = *A*(*a*, $`B_k`$). After *k* rounds, all values are at most $`B_k`$. We show $`B_k`$ ≤ *A*(*a* + 1, *t* + *k*) by induction: $`B_0`$ = *t* < *A*(*a* + 1, *t*), and $`B_{k+1}`$ = *A*(*a*, $`B_k`$) ≤ *A*(*a*, *A*(*a* + 1, *t* + *k*)) = *A*(*a* + 1, *t* + *k* + 1).
7. There are at most *t* rounds, because *X* ≤ *t*. So all values are at most *A*(*a* + 1, 2*t*). This is at most *A*(*a* + 2, *t*), so the loop has the number *a* + 2. For *t* = 0, this is step 2. For *t* ≥ 1, *A*(*a* + 2, *t*) = *A*(*a* + 1, *A*(*a* + 2, *t* − 1)), and *A*(*a* + 2, *t* − 1) ≥ *A*(2, *t* − 1) = 2(*t* − 1) + 3 > 2*t*. (Row 2 is 2*n* + 3: *A*(1, 0) = 2, and each step adds 1, so *A*(1, *n*) = *n* + 2. Then *A*(2, 0) = 3, and each step adds 2.)
8. *(b)* Suppose that a loop program computes *A*(*n*, *n*). By (a), there is an *m* with *A*(*n*, *n*) ≤ *A*(*m*, *n*) for all *n*. But for *n* = *m* + 1, this says *A*(*m* + 1, *m* + 1) ≤ *A*(*m*, *m* + 1), and step 2 says the opposite. By Theorem 16.4, *A*(*n*, *n*) is not primitive recursive. If *A*(*m*, *n*) were, we could put *n* in both places.

</div>

A C program for *A* has three lines, or one stack and one `while` loop. With the stack, it needs (a step is one round of the loop, and the stack contains the values of *m* that still wait):

| call | value | steps | largest stack |
|---|---|---|---|
| *A*(2, 3) | 9 | 44 | 8 |
| *A*(3, 3) | 61 | 2,432 | 60 |
| *A*(3, 5) | 253 | 42,438 | 252 |
| *A*(3, 7) | 1,021 | 693,964 | 1,020 |

**Is this of any use?** The function itself is not. But its opposite appears in a data structure that almost every programmer knows. The *union-find* structure keeps groups of things: "put these two groups together", "are these two in the same group?" Robert Tarjan proved in 1975 that *m* operations take at most about *m* × α steps, where α is the first row in which a function like *A* passes the size of the problem [3]. Since *A*(4, 4) is larger than any number that one could write down with all its digits in our universe, α is at most 4 or 5 in practice. But it is not a constant.

### Check yourself

1. Where does the proof of Theorem 16.5 break if we allow programs that run forever?
2. Calculate *A*(1, 3) and *A*(2, 1) from the definition.
3. Why does Theorem 16.6 not say that Ackermann's function is hard because its values are large? Is there a function that is not primitive recursive and has only the values 0 and 1?

<details><summary>Answers</summary>

1. In step 2. If program *d* runs forever on *d*, then *U*(*d*, *d*) and *D*(*d*) both have no value, and there is no contradiction.
2. *A*(1, 3) = *A*(0, *A*(1, 2)) = *A*(1, 2) + 1 = 5, because *A*(1, 2) = 4. *A*(2, 1) = *A*(1, *A*(2, 0)) = *A*(1, 3) = 5.
3. Yes, there is one. Use the diagonal: number all loop programs, and let *D*(*n*) = 1 if *U*(*n*, *n*) = 0, and otherwise 0. The values are small, but *D* differs from each program. Ackermann's proof uses the size only because this is easy to compare.

</details>

## 16.3 One while loop

Now we add the missing instruction: `while X { ... }` repeats its list as long as *X* is not 0 when a round begins. A **while program** may use this and everything that a loop program has. Such a program may run forever. Then the function that it computes has *no value* for this input. We say that two such functions are equal if they have values for the same inputs, and the same values.

For the functions of Definition 16.2, Kleene added one more rule in 1936 [4], and in 1938 also for functions that do not always have a value [22]. It is the **search**:

```math
f(\bar y) = \text{the smallest } n \text{ with } g(n, \bar y) = 0.
```

It tries *n* = 0, 1, 2, ... If there is no such *n*, or if some *g*(*n*, ȳ) on the way has no value, then *f*(ȳ) has no value. (Also in rules 2 and 3, the result now has a value only if all values on the way have one, even those that are thrown away.) The functions that we get with this rule are called **recursive** (some books say *partial recursive*, or *μ-recursive*).

Third, we have the counter programs of Theorem 12.10. As a program for a function, such a program starts with the arguments in its first counters and 0 in all others. The value is in the first counter when it stops.

<div class="thm" id="thm-16-7" data-status="proved" data-uses="12.4 12.10 16.1 16.2 16.3 16.4">

**Theorem 16.7 (one while loop is enough; Kleene).** Let *f* be a function with *k* numbers as arguments, which may have no value for some of them. The following are equivalent:

(a) a while program computes *f*; (b) a counter program computes *f*; (c) *f* is recursive; (d) a while program with exactly one `while` instruction computes *f*; (e) a Turing machine computes *f*, if numbers are written in binary, and runs forever where *f* has no value.

</div>
<div class="proof">

*Idea.* The situation of a program is a line and a few numbers. One step is a small calculation, without any loop that could run forever. Only the question "did it stop?" needs the `while`.

1. *(a) → (b).* Replace the instructions one by one. `X = 0`: subtract 1 until *X* is 0. `X = Y`: set *X* and a helper to 0, move *Y* to both of them one by one, and then move the helper back to *Y*. (For `X = X`, do nothing.) `while X {P}`: "if *X* is 0, go to the line behind the loop, otherwise go on", then *P*, then go back. (To test without changing, subtract 1 and add it again.) `loop X {P}`: copy *X* to a new counter *C*, and then do `while C {C = C − 1; P}`. At the end, set the first counter to 0, and move *Z* to it.
2. *(b) → (d).* Give the lines of the counter program the numbers 0, 1, 2, ... Take registers for the counters, a register *L* for the line, and a register *G* that is 1 as long as the program has not stopped. One step is a loop program: for each line *l*, test whether *L* = *l*, and if so, do its instruction and calculate the new *L*. (Find the line first, and then do only this one.) If it is a stop, set *G* = 0. Now take `while G { one step }`. After it, copy the register of the first counter to *Z*. This is the only `while`.
3. *(d) → (a).* The program of (d) is a while program.
4. *(b) → (c).* Pack the line and all counters into one number, by Theorem 16.3. By step 2 and Theorem 16.4, the function *h* that maps the pack before a step to the pack after it is primitive recursive. If the program has stopped, let *h* change nothing. Then the function *F*(0, ȳ) = the pack at the beginning, *F*(*n* + 1, ȳ) = *h*(*F*(*n*, ȳ)) is primitive recursive, too. Let *g*(*n*, ȳ) be 0 if the line in *F*(*n*, ȳ) is a stop, and otherwise 1. Then *n* = "the smallest *n* with *g*(*n*, ȳ) = 0" is the number of steps, and *f*(ȳ) is the first counter in *F*(*n*, ȳ).
5. *(c) → (a).* For the rules of Definition 16.2, do as in the proof of Theorem 16.4. If a function in the middle has no value, the program runs forever, and this is right. For the search: set *N* = 0 and calculate *V* = *g*(*N*, ȳ). Then `while V { N = N + 1; V = g(N, y) }`.
6. *(b) → (e).* Write the counters on different tapes in binary. Adding and subtracting 1 is easy (Figure 12.2). By Theorem 12.4, one tape is enough.
7. *(e) → (b).* Steps 1 to 3 in the proof of Theorem 12.10 simulate a Turing machine with counters, with a number *R* for the tape. With a few more counters, a counter program can also calculate this number *R* from the arguments at the beginning, and the value from it at the end. For this, it needs only the multiplications and divisions of step 3 there. For example, the last binary digit of *x* is the remainder for 2.

</div>

<figure>
<img src="../figures/fig16-4.svg" width="680" alt="A counter program that halves A, and its run for A = 5. The line number is only one more number.">
<figcaption><b>Figure 16.5</b> A program with jumps in all directions, and its run as a list of situations. Its value is in <i>A</i> at the end: half of 5, rounded down. This table is all that <i>F</i>(<i>n</i>, <i>x</i>) in step 4 calculates.</figcaption>
</figure>

**What the theorem says about code.** In 1966, Corrado Böhm and Giuseppe Jacopini showed that programs do not need `goto` [5]. Their paper became an argument in the debate about "structured programming". Our step 2 shows even more, one single `while`. But look at the price: the one loop asks in each round "where am I?" This is not better code. It is an interpreter. (Real tools use it: programs that hide how other programs work turn them into this form, called *control-flow flattening*. A compiler whose *output* language has no `goto`, such as WebAssembly, can also need it.)

**One program for all.** The number of the counter program can also be an argument: by Theorem 16.3, a whole program is a list of numbers. So there is *one* step function for all programs, and one single `while` program that can do the work of every other one, if it gets its number. This is the universal machine of Theorem 13.2 again.

**A form for every function.** Step 4 shows that each computable function has the form "search for the first number that passes a simple test, and then read off the value". Test and reading are primitive recursive. This is Kleene's *normal form*. It is the same idea as in Theorem 13.9: every "yes" has evidence that is easy to check.

### Check yourself

1. In step 4, what does the number *n* that the search finds tell us about the counter program?
2. Is there a number *N* such that one can replace the `while` of step 2 by a `loop` with *N* rounds, if *N* may depend on the arguments?

<details><summary>Answers</summary>

1. It is the number of steps until the program stops.
2. If the program stops for these arguments, then there is such a number: the number of its steps. But the loop program must *calculate* it before the loop. If this were always possible with a loop program, then every computable function that always has a value would be primitive recursive, against Theorem 16.6. For Ackermann's function, already the number of steps grows too fast.

</details>

## 16.4 Only functions

Now we throw away the registers, the numbers, and the loops. What remains is this: one can write a function, and one can call it. In Python, `lambda x: x` is a function without a name. In the same way, Church wrote $`\lambda x.\,x`$. (λ is the Greek letter *lambda*.)

<div class="thm" id="thm-16-8" data-status="definition" data-uses="">

**Definition 16.8 (term).** A **term** of the lambda calculus is one of the following:

- a variable, such as *x*;
- a *function* λ*x*. *B*, where *x* is a variable and *B* is a term, its **body**;
- a *call* *M* *N*, where *M* and *N* are terms: the function *M* gets the argument *N*.

In λ*x*. *B*, each *x* in *B* is **bound** by this λ, if no other λ*x* inside *B* is nearer to it. A variable that is bound by no λ is **free**. A term without free variables is **closed**.

$`B[x := V]`$ is the term that we get if we replace every free *x* in *B* by the term *V*. We will use this only for closed terms *V*.

</div>

Two short forms save brackets. *M* *N* *K* means (*M* *N*) *K*: first call *M* with *N*, and then call the result with *K*. And λ*x* *y*. *B* means λ*x*. λ*y*. *B*: a function that takes *x* and returns a function that takes *y*. So each function has one argument. A function with two arguments is a function that returns a function. In Python: `lambda x: lambda y: x`, and the call is `f(3)(4)`. The body of a λ goes as far to the right as possible.

The *names* of bound variables are not important: λ*x*. *x* and λ*y*. *y* are the same function, and we treat them as the same term.

**Only one rule.** A call (λ*x*. *B*) *V* becomes $`B[x := V]`$. This is what "call a function" means.

<figure>
<img src="../figures/fig16-5.svg" width="680" alt="The term (lambda x. x x) (lambda y. y) as a tree. A step puts a copy of the argument in the place of each x.">
<figcaption><b>Figure 16.6</b> One step. The argument (colored) goes to both places of <i>x</i>. A function can be an argument, even for itself.</figcaption>
</figure>

*A trap.* What if *V* has a free variable? In (λ*x*. λ*y*. *x*) *y*, the inner function should ignore its argument and return the *outer* *y*. But simple replacing gives λ*y*. *y*, which returns its argument. The free *y* was **captured**. One must rename the bound *y* first: λ*z*. *y*. We avoid this problem completely. In a closed program, we never evaluate inside a function that has not been called, so each argument is closed. Ordinary programming languages do it like this, too.

If there are several calls in a term, which one comes first? We fix it.

<div class="thm" id="thm-16-9" data-status="definition" data-uses="16.8">

**Definition 16.9 (evaluation).** A **value** is a closed term of the form λ*x*. *B*. A closed term that is no value is a call *M* *N*, and its **next step** is:

1. if *M* is not a value: the next step in *M*;
2. if *M* is a value, but *N* is not: the next step in *N*;
3. if *M* = λ*x*. *B* and *N* are values: replace the whole call by $`B[x := N]`$.

To **evaluate** a term means to make steps until it is a value, its **result**. We write *M* ⇒ *N* if zero or more steps lead from *M* to *N*.

</div>

After each step, the term is closed again. (Why is a closed term either a function or a call? A variable alone is not closed.) So a closed term has either one next step, or it is a value. This order is named **call by value**: first the function, then the argument, then the call. Python, Java, and JavaScript do it like this. (C also evaluates the arguments before the call, but it does not fix the order among the parts.) A step of the form 3 has the name *β-step* in the literature.

Does every evaluation end? Look at Ω = (λ*x*. *x* *x*) (λ*x*. *x* *x*). One step replaces both *x* in the body *x* *x* by λ*x*. *x* *x*. The result is Ω again. So here is an endless loop with 2 functions and without any loop instruction.

**The order can decide whether it ends.** (λ*x*. λ*y*. *y*) Ω throws its argument away. If we call first and evaluate later, we get λ*y*. *y* in one step. In our order, the argument comes first, and it never ends. Some languages, such as Haskell, evaluate an argument only when it is needed. Section 16.5 says more about other orders.

**Numbers.** Everything is a function, so a number must be one, too. What do we *do* with a number *n*? We ask "is it 0?", and if not, we need *n* − 1. So let a number be a function that answers exactly this.

<figure>
<img src="../figures/fig16-6.svg" width="680" alt="A number is a function that takes two arguments and chooses. Zero returns the first. Every other number gives the number before it to the second.">
<figcaption><b>Figure 16.7</b> The numbers of Dana Scott. A number takes two arguments, one for the case 0 and one for the other case.</figcaption>
</figure>

We define $`\bar 0`$ = λ*z*. λ*s*. *z*, and $`\overline{n+1}`$ = λ*z*. λ*s*. *s* $`\bar n`$. If the bar is not needed, we leave it out. For values *a* and *b*, two steps give

```math
\bar 0\ a\ b \Rightarrow a, \qquad \overline{n+1}\ a\ b \Rightarrow b\ \bar n.
```

SUCC = λ*n*. λ*z*. λ*s*. *s* *n* adds 1, in one step. And the predecessor of *n* is *n* 0 (λ*p*. *p*).

**If.** To do *P* if *n* = 0 and *Q* otherwise, we would like to write *n* *P* (λ*p*. *Q*). But in our order, *P* is evaluated *before* the call, also if *n* is not 0. If *P* never ends, this is a disaster. So we pack both cases into functions with an argument *d* that nobody uses, and start the chosen one with some value, for example I = λ*x*. *x*:

```math
n\ (\lambda d.\,P)\ (\lambda p.\,\lambda d.\,Q)\ I.
```

The body of a function waits until the function is called. You know this trick from other languages: `lambda: f(x)` in Python and `() => f(x)` in JavaScript mean "do this later".

**Recursion without names.** A function wants to call itself, but it has no name. The solution is in Ω: a function can get *itself* as an argument.

<div class="thm" id="thm-16-10" data-status="proved" data-uses="16.8 16.9">

**Theorem 16.10 (recursion).** Let *F* be a value. Let *W* = λ*x*. *F* (λ*v*. *x* *x* *v*), and REC *F* = λ*v*. *W* *W* *v*. Then for every value *V*, exactly two steps lead from (REC *F*) *V* to *F* (REC *F*) *V*.

</div>
<div class="proof">

1. *F* is closed, so *W* and REC *F* are values. The first step puts *V* in the place of *v*: (λ*v*. *W* *W* *v*) *V* becomes *W* *W* *V*.
2. This is (*W* *W*) *V*. The function part *W* *W* is not a value, so it comes first. It is a call of *W* with the value *W*. We must replace the free *x* in *F* (λ*v*. *x* *x* *v*). *F* has none. So we get *F* (λ*v*. *W* *W* *v*), and this is *F* (REC *F*).

</div>

So if *F* has the form λ*r*. λ*n*. *B*, then in *B*, the variable *r* is the function itself. For example:

```math
\text{ADD} = \text{REC}\ (\lambda r\,n\,m.\ n\ (\lambda d.\,m)\ (\lambda p\,d.\ \text{SUCC}\ (r\,p\,m))\ I).
```

In words: if *n* = 0, the answer is *m*. Otherwise, *n* is *p* + 1, and the answer is 1 + (*p* + *m*). Here is 2 + 1. It takes 28 steps in total (29 in the lab, where REC is a function that must be called, too), and this is what happens in larger pieces:

| the term | why |
|---|---|
| ADD 2 1 | |
| 2 (λ*d*. 1) (λ*p* *d*. SUCC (ADD *p* 1)) I | recursion, and *n* = 2, *m* = 1 |
| SUCC (ADD 1 1) | 2 calls its second argument with *p* = 1 |
| SUCC (SUCC (ADD 0 1)) | the same again |
| SUCC (SUCC 1) | 0 takes its first argument |
| 3 | SUCC two times |

This is not a game for paper only. You can try it in Python, which has the same order of evaluation:

```python
REC = lambda f: (lambda x: f(lambda v: x(x)(v)))(lambda x: f(lambda v: x(x)(v)))
fact = REC(lambda r: lambda n: 1 if n == 0 else n * r(n - 1))
print(fact(5))                     # 120
```

There is no `def`, no loop, and no function that uses its own name.

**How much can one say in this way?** Everything.

<div class="thm" id="thm-16-11" data-status="proved" data-uses="12.4 12.10 16.7 16.9 16.10">

**Theorem 16.11 (functions are enough).** (a) For every counter program *P* with *k* counters, one can write a closed term *C* such that for all numbers $`n_1, \ldots, n_k`$: if *P*, started with these numbers, stops with the number *m* in its first counter, then $`C\ \bar n_1 \ldots \bar n_k`$ ⇒ $`\bar m`$. If *P* runs forever, the evaluation never ends. There is a constant *c* for *P* such that *t* steps of *P* need at most *c* × (*t* + 1) steps of evaluation.

(b) A Turing machine can evaluate terms: it gets a closed term as a text, and stops with its result if the evaluation ends.

So a function from numbers to numbers can be written as a term if and only if a Turing machine computes it.

</div>
<div class="proof">

1. *(a) The term.* The lines of *P* are 0, 1, ..., *q*. We write a function *R* that takes the number of a line and the values of the counters, does this line, and calls itself: *R* = REC (λ*r*. λ*l*. λ*c*₁ ... *c*ₖ. *B*). And *C* = *R* $`\bar 0`$, if the program begins in line 0.
2. *The three kinds of lines.* For "add 1 to counter *i*, go to line *m*", let the term be *r* $`\bar m`$ *c*₁ ... (SUCC *c*ᵢ) ... *c*ₖ. For "if counter *i* is 0, go to *m*, otherwise subtract 1 and go to *m*′", take

    $$c_i\ (\lambda d.\ r\ \bar m\ c_1 \ldots c_k)\ (\lambda p.\thinspace \lambda d.\ r\ \bar m'\ c_1 \ldots p \ldots c_k)\ I,$$

    where *p* stands in the place of *c*ᵢ. For a stop, take *c*₁.

3. *The body B* must choose the right line. Let $`T_0, \ldots, T_q`$ be the terms of the lines. *B* asks "is *l* = 0?" Then it is $`T_0`$. Otherwise, it asks the same about the predecessor and $`T_1`$, and so on: *B* = *l* (λ*d*. $`T_0`$) (λ*l*. λ*d*. $`B_1`$) I, where $`B_1`$ is the same for $`T_1, \ldots, T_q`$. The last one, $`T_q`$, needs no question.
4. *One step of P.* Let *P* be in line *l* with the counters $`n_1, \ldots, n_k`$. We evaluate *R* $`\bar l\ \bar n_1 \ldots \bar n_k`$. By Theorem 16.10, two steps give (λ*r* *l* ...) *R* $`\bar l`$, and *k* + 2 calls later we have *B* with *R* and all numbers put in. At most *q* questions with at most four steps each lead to $`T_l`$.
5. If line *l* is a stop, $`T_l`$ is now $`\bar n_1`$, the right result. Otherwise, after at most four more steps, we have a call of *R* with the number of the next line and the new counter values, where one of them may still be SUCC $`\bar n_i`$. This one needs one step when its turn comes, because arguments are evaluated before the call. (The calls of *R* with the first arguments may already begin before that. This does not matter: they only put in values, and *B* waits for the last argument.) So we are in the same situation as in step 4, with the next line of *P*.
6. So each step of *P* costs at least one step of evaluation, and at most a constant number that depends on *q* and *k*. If *P* stops, the evaluation ends with the right number. If *P* runs forever, so does the evaluation.
7. *(b)* Definition 16.9 is an algorithm: find the next call in the text, copy the argument to all places of the variable, and repeat. A machine with several tapes can do this: it finds the ends of *M* and *N* by counting brackets, writes the new text on a second tape with a copy of *N* for each free *x*, and copies the text back. By Theorem 12.4, one tape is enough.
8. *The last sentence.* If a Turing machine computes the function, a counter program does, by Theorem 16.7, and (a) gives a term *C* that takes values for all counters of the program. The additional ones begin with 0. So for one argument, take λ*x*. *C* *x* 0 ... 0. For the other direction, a Turing machine writes the term with its arguments, evaluates it by (b), and counts how often the result contains "one more".

</div>

<figure>
<img src="../figures/fig16-7.svg" width="680" alt="A circle of translations between while programs, counter programs, Turing machines, and lambda terms.">
<figcaption><b>Figure 16.8</b> All definitions are connected. To prove a circle of translations is less work than to prove every pair.</figcaption>
</figure>

So Church's language with one rule can do everything that Turing's machine can do. And therefore, it has the same limits:

<div class="thm" id="thm-16-12" data-status="proved" data-uses="14.2 14.6 16.11">

**Theorem 16.12 (questions about terms).** The following questions are undecidable: (a) given a closed term, does its evaluation end? (b) Given two closed terms, do both evaluations end, with the same result?

</div>
<div class="proof">

1. *(a)* By Theorem 14.6, no program can decide whether a given program with two counters stops if both counters are 0 at the beginning. Translate this program into the term *C* of Theorem 16.11(a). The evaluation of *C* 0 0 ends if and only if the counter program stops. The translation is computable. So the question of (a) is undecidable, by Theorem 14.2.
2. *(b)* Let *M* be a closed term. Compare the terms (λ*x*. I) *M* and I, where I = λ*x*. *x*. If the evaluation of *M* ends, both have the result I. If it does not, the first one has no result. So whoever can answer (b) can answer (a).

</div>

In April 1936, some months before Turing's paper, Church published a proof that no algorithm can answer the question "can these two terms be turned into each other?" [8]. When Turing heard of it, he added an appendix to his own paper, which shows in outline that the two definitions agree. In 1937, he gave the full proof [9].

### Check yourself

1. Evaluate (λ*x* *y*. *x*) I (λ*z*. *z* *z*), step by step.
2. Write a term AND for two truth values, where "true" is λ*a* *b*. *a* and "false" is λ*a* *b*. *b*.
3. The well-known *Y combinator* is λ*f*. (λ*x*. *f* (*x* *x*)) (λ*x*. *f* (*x* *x*)). What happens if you use it in our order in place of REC?
4. In Python, `ifzero(n, f(x), g(x))` calls both `f` and `g`. How do you repair it, without changing Python?

<details><summary>Answers</summary>

1. The first call gives (λ*y*. I) (λ*z*. *z* *z*), and the second one gives I = λ*x*. *x*. The second argument is a value already, and it is thrown away.
2. AND = λ*p* *q*. *p* *q* *p*. If *p* is true, the answer is *q*. If *p* is false, the answer is *p*, which is false.
3. It never ends. With *W* = λ*x*. *F* (*x* *x*), the call *W* *W* becomes *F* (*W* *W*). The argument *W* *W* is evaluated before *F* is called, and gives *F* (*W* *W*) again, and so on. In REC, the inner λ*v* stops this. The argument is then a value, and it waits.
4. Give it functions: `ifzero(n, lambda: f(x), lambda: g(x))`, and `ifzero` calls only one of them.

</details>

## 16.5 Other orders, and types

What happens if we allow a step at *any* place of a term, also inside functions that have not been called, and with arguments that are not values? (Then one must rename bound variables where needed.) Such a term can have many next steps. Do they lead to different results?

<div class="thm" id="thm-16-13" data-status="cited" data-uses="16.8">

**Theorem 16.13 (Church and Rosser; Tait).** Allow steps at any place of a term. (a) If a term *M* can be turned into $`N_1`$ and also into $`N_2`$, then there is a term *K* such that both can be turned into *K* [10].

(b) Give each variable a *type*, and allow a call only if the type of the argument fits. (These are the *simple types*, explained below.) Then no term has an endless list of steps, in any order [6]. (The method of the proof is Tait's [7].)

</div>

Part (a) says that the order can decide *whether* we come to an end, but never *which* end. If two orders both lead to terms without any further step, these terms are equal: from them, one can only reach themselves. (Proofs of both parts are in the book of Barendregt [6].)

If there is an end, how does one find it? Not with our order: (λ*x*. λ*y*. *y*) Ω showed this. But the order "always the leftmost call, also if its argument is no value" finds the end whenever there is one. This is also proved in [6]. It is named *normal order*. Without the steps inside functions, it is *call by name*. If a program also remembers the result of an argument after the first use, it is *lazy evaluation*, as in Haskell.

*Simple types* are the types that you know. There is a basic type, for example N, and if *A* and *B* are types, then *A* → *B* is the type of functions that take an *A* and return a *B*. In a call *M* *N*, *M* must have a type *A* → *B*, *N* the type *A*, and then the result has the type *B*. Now look at *x* *x*. If *x* has the type *A*, it must also have a type *A* → *B* with the same *A*. But the type *A* → *B* is longer than *A*, so they are never equal. **No variable can get itself as an argument.** This kills Ω, and also REC.

<figure>
<img src="../figures/fig16-10.svg" width="680" alt="Types of the parts of the term lambda f x. f (f x), and the failure for x x.">
<figcaption><b>Figure 16.9</b> Left: every part of λ<i>f</i> <i>x</i>. <i>f</i> (<i>f</i> <i>x</i>) gets a type. Right: for <i>x</i> <i>x</i>, one would need a type that is longer than itself.</figcaption>
</figure>

*Types are statements.* Read *A* → *B* as "if *A*, then *B*". Then the type *A* → (*B* → *A*) is a statement that is always true, and the term λ*x* *y*. *x* is its proof: a method that turns a proof of *A* and a proof of *B* into a proof of *A*. This idea carries the names of Haskell Curry and William Howard. Proof assistants use it: to check a proof means to check a type. It also shows the danger of free recursion. With REC, there would be a term of *every* type: a function that only calls itself. So every statement would have a "proof".

So here is Theorem 16.5 again. The language with simple types has an interpreter, and all its programs stop. So it has lost something. Real typed languages, such as Java, ML, and Haskell, put recursion back as a separate thing: a function may use its own name. With this, endless programs come back, too.

## 16.6 No variables

Can we throw away even the variables? In 1920, more than ten years before the lambda calculus, Moses Schönfinkel had this idea. His talk was published in 1924 [11]. Two functions are enough:

```math
K\,a\,b \to a, \qquad S\,a\,b\,c \to a\,c\,(b\,c).
```

As terms, *K* is λ*a* *b*. *a*, and *S* is λ*a* *b* *c*. *a* *c* (*b* *c*). *K* throws something away. *S* gives *c* to two parts. A **combinator term** is a term made of *S*, *K*, and perhaps variables, by calls only. There is no λ.

<div class="thm" id="thm-16-14" data-status="proved" data-uses="16.8">

**Theorem 16.14 (removing a variable).** Let *M* be a combinator term and *x* a variable. There is a combinator term [*x*]*M* without *x* such that for every combinator term *N*, steps with the two rules lead from ([*x*]*M*) *N* to $`M[x := N]`$.

</div>
<div class="proof">

We use induction on the length of *M*. There are three cases.

1. *M is x.* Let [*x*]*x* = *S* *K* *K*. Then *S* *K* *K* *N* → *K* *N* (*K* *N*) → *N*.
2. *M is S, K, or another variable.* Let [*x*]*M* = *K* *M*. Then *K* *M* *N* → *M*, and there is no *x* to replace.
3. *M is a call A B.* Let \[*x*\](*A* *B*) = *S* ([*x*]*A*) ([*x*]*B*). Then *S* ([*x*]*A*) ([*x*]*B*) *N* → ([*x*]*A*) *N* (([*x*]*B*) *N*). By induction, steps lead from this to $`A[x := N]\ B[x := N]`$, which is $`M[x := N]`$. In no case does the new term contain *x*.

</div>

So every closed λ-term has a translation. Begin with the innermost λ, and replace λ*x*. *M* by [*x*]*M*. (The two rules never look at a variable. So the steps stay right if one later replaces a variable by a term everywhere.) For example, λ*x*. λ*y*. *y* *x*, which exchanges two things, becomes a term with 18 signs (we count only *S*, *K*, and variables, not brackets). If one always takes the leftmost step first, *b* *a* comes after 15 steps. This is a good test for your lab.

<figure>
<img src="../figures/fig16-9.svg" width="680" alt="The number of signs S and K for the function that takes k arguments and turns their order around: 3, 18, 81, 324, 1215.">
<figcaption><b>Figure 16.10</b> The price. Each variable that we remove makes the term about three times longer.</figcaption>
</figure>

A program without variables sounds like a joke. But there is a serious point. To replace variables by copies of arguments, a machine must search through the body of a function. With *S* and *K*, there is nothing to search. Each step only moves a few pointers. In 1979, David Turner used this to build a compiler for a functional language [12], with some more combinators to keep the terms short. In 2024, Lennart Augustsson published a small Haskell compiler that works in the same way [13].

### Check yourself

1. Give a type for λ*x* *y*. *x* and for λ*f* *x*. *f* (*f* *x*).
2. Calculate \[*x*\](*x* *x*), and test it with an argument *N*.
3. In a combinator term with *n* signs, *x* appears *o* times. How many signs does [*x*]*M* have?

<details><summary>Answers</summary>

1. *A* → (*B* → *A*), and (*A* → *A*) → (*A* → *A*), for any types *A* and *B*.
2. *S* (*S* *K* *K*) (*S* *K* *K*). With *N*: *S* *K* *K* *N* (*S* *K* *K* *N*), and after more steps *N* *N*.
3. It has 3*n* − 1 + *o* signs. Each *x* becomes 3 signs, and each other sign becomes 2. There are *n* − 1 calls, and each one adds an *S*. So 3*o* + 2(*n* − *o*) + *n* − 1.

</details>

## From idea to use

**Functions as values.** In the 1960s, Peter Landin showed how to describe programming languages with the lambda calculus [14]. His paper of 1966 speaks about "the next 700 programming languages", which differ in their basic data, but share this core [15]. He was right. Today, Python and C++ even use the word *lambda*, and JavaScript, Java, Rust, Go, and many others have the same thing. What they add to our evaluation is speed: they do not copy the argument into the body. They keep a list of the values of the variables, next to the code of the function. Such a pair is called a **closure**. The tests of the lab use this method, and it gives the same results as ours.

**A spreadsheet.** In December 2020, Microsoft announced the function `LAMBDA` for Excel, and since February 2022 it has been in the normal version [16]. Researchers of the company explained what had changed: with it, the formula language became Turing-complete. They also wrote that one of the early tests was the recursion trick, in the version for call by value, and they show a factorial with it [17]. This is our REC. So now you know a precise reason why no tool can say for every spreadsheet whether it will ever finish.

**Languages that always stop, on purpose.** Proof assistants such as Lean check mathematical proofs, and for them an endless "proof" would be dangerous: with free recursion, one could prove anything. So a recursive function that is used in a proof needs a reason why it stops. (Lean also lets you mark a function as `partial`. Then it may run forever, but proofs cannot look inside it.) Is Ackermann's function too much for them? No. It is an example in Lean's own textbook [18]. The reason is the one that we gave: in each call, either *m* becomes smaller, or *m* stays and *n* becomes smaller. So these languages can do much more than loop programs. But Theorem 16.5 holds for them, too: some function that always stops has no program there.

**Code inside the Linux kernel.** Users can load small eBPF programs into the kernel, for example to filter network packets. A program that runs forever would stop the computer. So a *verifier* checks each program before it may run. Up to version 5.2, it accepted no loops at all. Since 5.3, it accepts a loop if it can follow every round to the end. Since 5.17, there is a function `bpf_loop` for up to 2²³ rounds, about 8 million [19]. The largest number of rounds is fixed before the loop begins. This is `loop X`, in 2022, in a real system. Since 2024, there is also another way: with the instruction `may_goto`, the kernel itself counts the rounds *while* the program runs, and leaves the loop when there are too many [24]. And the lesson of Section 16.2 also holds: "it always stops" does not mean "it stops soon". So there are limits on the size, too.

**What is not used.** Nobody calculates with Scott's numbers or with *S* and *K* alone in a real program. A processor adds two numbers in one step. The use of these ideas is in the design of languages and in proofs: a core with three kinds of terms is small enough to reason about.

## Summary

- Loop programs have only `for` loops with a fixed number of rounds. They compute exactly the primitive recursive functions, and they always stop.
- Every language in which all programs stop, and for which one can write an interpreter, misses some function that always has a value. The proof is a diagonal argument.
- Ackermann's function is a natural example. It grows faster than every primitive recursive function.
- With one `while` loop around a loop program, one gets everything: while programs, counter programs, recursive functions, and Turing machines compute the same functions.
- The lambda calculus has variables, functions, and calls, and one rule. Numbers are functions that answer "0 or not?", and recursion comes from a function that gets itself as an argument.
- With one fixed order (call by value), each closed term has at most one next step. Questions about evaluation are undecidable.
- Types forbid that a function gets itself. With simple types, everything stops, and recursion must be added by hand.
- Variables can be removed completely, with *S* and *K*, but the terms grow.

*To read more.* The book of Davis, Sigal, and Weyuker [20] builds the whole theory on primitive recursive functions. We leave out: the full theory of types, how to compile functional languages, the proof of Theorem 16.13, and the finer steps between primitive recursive functions and all others.

## Lab 16: A language with one idea

**Goal.** Write an interpreter for the lambda calculus in about 20 lines of C. Then write programs in it, and a compiler into it. **Time:** about 4 hours. You can stop after each part. **Files:** [lab-16.zip](https://leorium.com/toc/downloads/lab-16.zip). Unpack it, and open a terminal in its folder.

```bash
sh run.sh
```

The terms are explained in `term.h`, and all rules are in `lab.h`. A variable has a number in the place of a name: 0 means "bound by the nearest λ", 1 "by the next one", and so on. So nobody must rename anything.

**Part 1. Predictions (15 minutes).** Fill in `predict.h`.

**Part 2. Evaluation (70 minutes).** Write `put` for $`B[x := V]`$, and `eval`. *Hint:* when `put` goes into one more λ, the number of the variable that it looks for grows by 1.

**Part 3. Numbers (20 minutes).** Write `numeral` and `number`.

**Part 4. Programs (45 minutes).** Write subtraction, power, and factorial as terms.

**Part 5. A compiler (60 minutes).** Write `compile`, the translation of Theorem 16.11. *Hint:* first write on paper which number each variable has in the body *B*.

**Part 6. No variables (30 minutes).** Write `no_variables`, the method of Theorem 16.14.

**Questions to answer afterward.** (a) Your `eval` copies the body of a function in each call. A real interpreter keeps a list of values. Give a term for which this saves much time. (b) Why must `eval` use a loop for a call at the end of a function? What do C compilers do about this, and what does Python do? (c) Compile the counter program of Figure 16.5, and evaluate it for 4 and 8. Compare the numbers of steps with the program's own steps.

<details><summary>Solution and answers (open after trying)</summary>

```c
const Term *put(const Term *t, int depth, const Term *v) {
    if (t->open <= depth) return t;                        /* the argument does not appear here */
    if (t->kind == 'v') return v;
    if (t->kind == 'l') return lam(put(t->a, depth + 1, v));
    return app(put(t->a, depth, v), put(t->b, depth, v));
}
static const Term *go(const Term *t, long limit, long *steps) {
    while (t->kind == 'a') {
        const Term *f = go(t->a, limit, steps), *x = f ? go(t->b, limit, steps) : NULL;
        if (!x || f->kind != 'l' || *steps == limit) return NULL;
        ++*steps;
        t = put(f->a, 0, x);                               /* the call at the end: go on with the new term */
    }
    return t;
}
const Term *eval(const Term *t, long limit, long *steps) { *steps = 0; return go(t, limit, steps); }
```

```c
const Term *numeral(int n) {
    const Term *t = lam(lam(var(1)));
    while (n--) t = lam(lam(app(var(0), t)));
    return t;
}
int number(const Term *t) {
    for (int n = 0;; n++) {
        if (t->kind != 'l' || t->a->kind != 'l') return -1;
        const Term *b = t->a->a;
        if (b->kind == 'v') return b->i == 1 ? n : -1;
        if (b->kind != 'a' || b->a->kind != 'v' || b->a->i != 0) return -1;
        t = b->b;
    }
}
```

```c
const char *MINUS = "REC (\\r a b. b (\\d. a) (\\q d. a (\\e. a) (\\p e. r p q) ID) ID)";
const char *POWER = "REC (\\r a b. b (\\d. SUCC (\\z s. z)) (\\q d. MUL a (r a q)) ID)";
const char *FACT = "REC (\\r a. a (\\d. SUCC (\\z s. z)) (\\p d. MUL a (r p)) ID)";
```

```c
/* Inside the body, the variables are: counters k-1 to 0 have the numbers 0 to k-1, the line is k, and r is k + 1. extra counts the \ that we added since then. */
static const Term *go_to(int m, int k, int extra, int c, const Term *instead) {
    const Term *t = app(var(k + 1 + extra), numeral(m));
    for (int j = 0; j < k; j++) t = app(t, j == c ? instead : var(k - 1 - j + extra));
    return t;
}
static const Term *line(const Line *p, int k, int extra) {
    const Term *id = lam(var(0)), *x = p->op == 's' ? var(k - 1 + extra) : var(k - 1 - p->c + extra);
    if (p->op == 's') return x;
    if (p->op == '+') return go_to(p->m, k, extra, p->c, app(parse("SUCC"), x));
    return app(app(app(x, lam(go_to(p->l, k, extra + 1, -1, NULL))), lam(lam(go_to(p->m, k, extra + 2, p->c, var(1))))), id);
}
static const Term *choose(const Line *p, int lines, int k, int extra, const Term *l) {     /* l: the number of the line, counted from p */
    if (lines == 1) return line(p, k, extra);
    return app(app(app(l, lam(line(p, k, extra + 1))), lam(lam(choose(p + 1, lines - 1, k, extra + 2, var(1))))), lam(var(0)));
}
const Term *compile(const Line *p, int lines, int counters) {
    const Term *t = choose(p, lines, counters, 0, var(counters));
    for (int i = 0; i < counters + 2; i++) t = lam(t);     /* r, the line, and the counters */
    return app(app(parse("REC"), t), numeral(0));
}
```

```c
/* Remove the variable with the number 0 from a term without \. All other variables lose one \ around them. */
static const Term *take(const Term *t) {
    if (t->kind == 'v' && t->i == 0) return app(app(con('S'), con('K')), con('K'));
    if (t->kind == 'v') return app(con('K'), var(t->i - 1));
    if (t->kind == 'c' || !t->open) return app(con('K'), t);
    return app(app(con('S'), take(t->a)), take(t->b));
}
const Term *no_variables(const Term *t) {
    if (t->kind == 'l') return take(no_variables(t->a));
    if (t->kind == 'a') return app(no_variables(t->a), no_variables(t->b));
    return t;
}
```

The predictions are 2, 0, 0, and 9. For the second one: the argument *w* *w* is evaluated first, and this never ends, although the function would throw it away.

(a) A function with a very long body of which only a small part is executed, because the rest is in the case that was not chosen. `put` copies all of it, except the closed parts. (b) Otherwise, a program that runs for a long time, such as a compiled counter program, needs more and more stack, although nothing waits for the result. C compilers usually turn such a call into a jump when they optimize, but the language does not promise it. Python does not do it, and stops after about 1,000 open calls. Some functional languages promise it. (c) For 4 and 8, the program makes 12 and 22 steps, and the evaluation 270 and 478. So it is about 22 steps for one, with all the questions for the number of the line.

</details>

## Quiz 16

Allow 100 minutes, on paper. The facts in questions 6, 7, and 9 are standard in this field.

1. Write loop programs for: (a) the larger one of *X* and *Y*; (b) *X*!.

2. True or false? Give a reason. (a) Every function that is computed by a while program that always stops is primitive recursive. (b) For every primitive recursive function *g*, a loop program can find the smallest *n* ≤ *y* with *g*(*n*) = 0 (or *y*, if there is none). (c) A closed term without a next step is a function. (d) If the evaluation of *M* *N* ends, then the evaluation of *N* ends.

3. *Find the mistake.* "Users of my service may upload programs in a language that has only loops with a fixed number of rounds. All programs stop, so my server is safe."

4. *Find the mistake.* A student writes `ifzero = lambda n, a, b: a if n == 0 else b` and `f = lambda n: ifzero(n, 0, f(n - 1))` in Python. What happens for `f(3)`? Which idea of Section 16.4 is missing?

5. Prove: a loop program in which no loop is inside another loop cannot calculate *x*².

6. The **Church number** of *n* is λ*f*. λ*x*. *f* (*f* (... (*f* *x*))) with *n* times *f*. (a) What does it do, in words? (b) Write addition and multiplication for Church numbers without REC. (c) Which instruction of Section 16.1 does it remind you of?

7. Prove that a language as in Theorem 16.5 cannot contain its own interpreter, if it can also do the following: copy its input, call one program after another, and add 1.

8. Why is there no simple type for REC? Point to the exact place in the term.

9. Let *k* ≥ 1. The function that takes *k* arguments and returns them in the opposite order, λ$`x_1 \ldots x_k`$. $`x_k \ldots x_1`$, is translated by the method of Theorem 16.14. Prove that the result has exactly $`k \cdot 3^k`$ signs.

10. Give a computable function that has a value for every input and grows faster than *A*(*n*, *n*). Then explain why there is no "fastest" computable function.

11. A company plans a language for configuration files. Files should always be processed completely, and the authors want to add functions and recursion later. Which three possibilities do they have, according to this chapter? Give an advantage and a disadvantage of each.

12. In C, a structure can contain a pointer to a function that takes such a structure: `struct F { int (*f)(struct F, int); };`. Write factorial with it, so that no function calls itself by name and there is no loop. Which step in the argument "*A* → *B* is longer than *A*" does not hold here?

13. In Theorem 16.11, a term needs a constant number of steps for each step of the counter program. Can we conclude that the lambda calculus is as fast as a Turing machine, up to a constant? Look at what a step of evaluation costs, and at what a counter program costs.

<details><summary>Answers</summary>

1. (a) Calculate *Y* ∸ *X* and add it to *X*. In detail: `Z = X`, `U = Y`, `loop X { P = 0; T = 0; loop U { P = T; T = T + 1 }; U = P }`, `loop U { Z = Z + 1 }`. (b) `Z = 1`, `I = 0`, `loop X { I = I + 1; Z = I * Z }`, with the multiplication written out as two loops and a helper register.

2. (a) False. Ackermann's function is a counterexample. (b) True: go through *n* = 0, ..., *y* with one loop, and remember the first one. A search with a known limit needs no `while`. (c) True. A closed term that is not a function is a call. Its two parts are closed. If they are both values, rule 3 gives a step, and otherwise rule 1 or 2 does, by induction. (d) True in our order: a call happens only after the argument has become a value. (With other orders, it would be false.)

3. "It stops" does not say when. With two loops inside each other, one gets powers of two (`loop X { loop Z { Z = Z + 1 } }` doubles *Z* in each round), and with three, towers of powers. A program with ten lines can run longer than the universe is old. The server needs a limit on the number of steps, too. But with such a limit, one could also allow `while`.

4. It never ends (Python stops it with an error, because there are too many open calls). `f(n - 1)` is an argument, and it is evaluated before the call of `ifzero`, also for *n* = 0. Then come `f(-1)`, `f(-2)`, and so on. Pass functions instead: `ifzero(n, lambda: 0, lambda: f(n - 1))()`.

5. Let all registers be ≤ *t* at the beginning, with *t* ≥ 1. A simple instruction makes the largest value larger by at most 1. A loop without a loop inside has a list with *b* simple instructions and at most *t* rounds. So after it, all values are ≤ *t* + *bt* = (*b* + 1)*t*. The program is a list of such parts. So at the end, all values are ≤ *ct* for a constant *c* of the program (a simple instruction gives at most *t* + 1 ≤ 2*t*). For the input *x* > *c*, *x*² is larger than *cx*. (Meyer and Ritchie showed that this goes on: with each further level of loops inside loops, one gets new functions [23].)

6. (a) It takes a function *f* and does it *n* times, beginning with *x*. (b) ADD = λ*m* *n* *f* *x*. *m* *f* (*n* *f* *x*): first *n* times, then *m* times more. MUL = λ*m* *n* *f*. *m* (*n* *f*): do "*n* times *f*" *m* times. (c) `loop X { ... }`. A Church number *is* a loop with a fixed number of rounds. This is why addition needs no recursion. But the predecessor is hard: one needs the trick of Figure 16.1, with a pair of numbers.

7. Suppose that the interpreter *U* is a program of the language (with pairs packed into one number). Then the language also has a program that copies its input *n* to the pair (*n*, *n*), calls *U*, and adds 1. This program computes *D* of Theorem 16.5. But no program of the language does.

8. In *W* = λ*x*. *F* (λ*v*. *x* *x* *v*), the part *x* *x* gives *x* as an argument to itself. Its type would have to be equal to a longer type.

9. By question 3 of "Check yourself" in Section 16.6, removing a variable that appears once makes *n* signs into 3*n* − 1 + 1 = 3*n*. The body has *k* signs. Each of the *k* variables appears exactly once at the moment when it is removed, because removing another variable does not copy or delete it. So we multiply *k* times by 3.

10. For example, *A*(*A*(*n*, *n*), *n*). There is no fastest one: if *f* always has a value and is computable, then *g*(*n*) = *f*(0) + ... + *f*(*n*) + *n* + 1 is computable, too, and larger than *f* everywhere.

11. *First:* only loops with a fixed number of rounds, no recursion. All files end, and it is simple to check. But some things are uncomfortable to write, and "ends" does not mean "soon". *Second:* recursion only with a proof or a rule that shows why it stops, for example "some argument becomes smaller". This is stronger, but the authors of files must understand the messages of the checker, and by Theorem 16.5, some programs that stop are refused. *Third:* free recursion, and a limit for steps or time. Everything can be written, but a file can fail because of the limit, and no tool can say in general whether it will.

12. `int g(struct F s, int n) { return n ? n * s.f(s, n - 1) : 1; }`, and the call is `g((struct F){ g }, 5)`. This is *x* *x* in C. The type `struct F` has a name, and the name may appear in its own definition. So the type "function that takes an `F` and an `int`" is not longer than `F`: it is what `F` contains. Such *recursive types* bring REC back.

13. No, for two reasons. First, a step of evaluation is not one step of a machine: it copies an argument, which can be long, to many places. Second, a counter program is itself very slow compared with a Turing machine: Theorem 12.10 counts through huge numbers. So the theorem is about *what* can be computed, not about *how fast*. (With better translations, one can show that the two are not too far from each other: each can simulate the other with a polynomial loss, if one measures the cost of the lambda calculus in the right way. We do not prove it.)

If you missed question 1 or 5, reread Section 16.1; for 2, 16.1, 16.2, and 16.4; for 3, 7, 10, and 11, 16.2; for 4, 6, and 13, 16.4; for 8 and 12, 16.5; and for 9, 16.6.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| primitive recursive | 原始遞迴 | lambda calculus | λ 演算 |
| recursive function | 遞迴函數 | call by value | 傳值呼叫 |
| Ackermann's function | 阿克曼函數 | free, bound variable | 自由變數、約束變數 |
| closure | 閉包 | combinator | 組合子 |

## References

1. Wilhelm Ackermann, "Zum Hilbertschen Aufbau der reellen Zahlen", *Mathematische Annalen* 99, 1928, pp. 118–133. [doi:10.1007/BF01459088](https://doi.org/10.1007/BF01459088).
2. Rózsa Péter, "Konstruktion nichtrekursiver Funktionen", *Mathematische Annalen* 111, 1935, pp. 42–60. [doi:10.1007/BF01472200](https://doi.org/10.1007/BF01472200).
3. Robert Endre Tarjan, "Efficiency of a Good But Not Linear Set Union Algorithm", *Journal of the ACM* 22(2), 1975, pp. 215–225. [doi:10.1145/321879.321884](https://doi.org/10.1145/321879.321884).
4. S. C. Kleene, "General Recursive Functions of Natural Numbers", *Mathematische Annalen* 112, 1936, pp. 727–742. [doi:10.1007/BF01565439](https://doi.org/10.1007/BF01565439).
5. Corrado Böhm and Giuseppe Jacopini, "Flow Diagrams, Turing Machines and Languages with Only Two Formation Rules", *Communications of the ACM* 9(5), 1966, pp. 366–371. [doi:10.1145/355592.365646](https://doi.org/10.1145/355592.365646).
6. Hendrik P. Barendregt, *The Lambda Calculus: Its Syntax and Semantics*, revised edition, North-Holland, 1984.
7. W. W. Tait, "Intensional Interpretations of Functionals of Finite Type I", *Journal of Symbolic Logic* 32(2), 1967, pp. 198–212. [doi:10.2307/2271658](https://doi.org/10.2307/2271658).
8. Alonzo Church, "An Unsolvable Problem of Elementary Number Theory", *American Journal of Mathematics* 58(2), 1936, pp. 345–363. [doi:10.2307/2371045](https://doi.org/10.2307/2371045).
9. A. M. Turing, "Computability and λ-Definability", *Journal of Symbolic Logic* 2(4), 1937, pp. 153–163. [doi:10.2307/2268280](https://doi.org/10.2307/2268280).
10. Alonzo Church and J. B. Rosser, "Some Properties of Conversion", *Transactions of the American Mathematical Society* 39(3), 1936, pp. 472–482. [doi:10.1090/S0002-9947-1936-1501858-0](https://doi.org/10.1090/S0002-9947-1936-1501858-0).
11. M. Schönfinkel, "Über die Bausteine der mathematischen Logik", *Mathematische Annalen* 92, 1924, pp. 305–316. [doi:10.1007/BF01448013](https://doi.org/10.1007/BF01448013).
12. D. A. Turner, "A New Implementation Technique for Applicative Languages", *Software: Practice and Experience* 9(1), 1979, pp. 31–49. [doi:10.1002/spe.4380090105](https://doi.org/10.1002/spe.4380090105).
13. Lennart Augustsson, "MicroHs: A Small Compiler for Haskell", *Haskell Symposium* 2024, pp. 120–124. [doi:10.1145/3677999.3678280](https://doi.org/10.1145/3677999.3678280).
14. P. J. Landin, "The Mechanical Evaluation of Expressions", *The Computer Journal* 6(4), 1964, pp. 308–320. [doi:10.1093/comjnl/6.4.308](https://doi.org/10.1093/comjnl/6.4.308).
15. P. J. Landin, "The Next 700 Programming Languages", *Communications of the ACM* 9(3), 1966, pp. 157–166. [doi:10.1145/365230.365257](https://doi.org/10.1145/365230.365257).
16. Microsoft, Excel blog: "Announcing LAMBDA: Turn Excel Formulas into Custom Functions", December 2020, and "Announcing LAMBDAs to Production and Advanced Formula Environment", February 2022. [techcommunity.microsoft.com](https://techcommunity.microsoft.com/blog/excelblog/announcing-lambda-turn-excel-formulas-into-custom-functions/1925546).
17. Andy Gordon and Simon Peyton Jones, "LAMBDA: The Ultimate Excel Worksheet Function", Microsoft Research blog, January 25, 2021. [microsoft.com/research](https://www.microsoft.com/en-us/research/blog/lambda-the-ultimatae-excel-worksheet-function/). A report by the company's own researchers.
18. Jeremy Avigad, Leonardo de Moura, Soonho Kong, and Sebastian Ullrich, *Theorem Proving in Lean 4*, chapter "Induction and Recursion", read in December 2026. [leanprover.github.io](https://leanprover.github.io/theorem_proving_in_lean4/Induction-and-Recursion/).
19. eBPF documentation, "Loops", read in December 2026. [docs.ebpf.io](https://docs.ebpf.io/linux/concepts/loops/).
20. Martin D. Davis, Ron Sigal, and Elaine J. Weyuker, *Computability, Complexity, and Languages*, 2nd edition, Academic Press, 1994.
21. Raphael M. Robinson, "Recursion and Double Recursion", *Bulletin of the American Mathematical Society* 54(10), 1948, pp. 987–993. [doi:10.1090/S0002-9904-1948-09121-2](https://doi.org/10.1090/S0002-9904-1948-09121-2).
22. S. C. Kleene, "On Notation for Ordinal Numbers", *Journal of Symbolic Logic* 3(4), 1938, pp. 150–155. [doi:10.2307/2267778](https://doi.org/10.2307/2267778).
23. Albert R. Meyer and Dennis M. Ritchie, "The Complexity of Loop Programs", *Proceedings of the 22nd National Conference of the ACM*, 1967, pp. 465–469. [doi:10.1145/800196.806014](https://doi.org/10.1145/800196.806014).
24. "A Proposed New Loop Instruction for BPF", LWN.net, March 2024. [lwn.net/Articles/964381](https://lwn.net/Articles/964381/).
