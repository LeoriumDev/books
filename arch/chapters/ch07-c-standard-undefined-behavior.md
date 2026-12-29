# Chapter 7. The C standard and undefined behavior

This function adds a test for a null pointer, to be safe. GCC deletes the test:

```c
int first(int *p) { int x = *p; if (!p) return -1; return x; }
```

This is not an error in GCC. It follows from the text of the C standard. A similar deletion in a Linux driver gave ordinary users full control of the machine, in 2009.

So far, this book has told you "this is undefined behavior" in many places. This chapter explains what stands behind the word: a contract between two parties, who both rely on it. You will read the contract, and you will also change sides. In the lab, you write a small optimizer that deletes tests, as GCC does.

By the end of this chapter, you can:

- tell four kinds of rules in the C standard apart
- say what a compiler must preserve and what it may change
- decide whether the order of two evaluations is fixed
- follow the conclusions of an optimizer step by step, forward and backward
- judge what undefined behavior brings, and what it costs
- choose checks, options, and patterns that make a C program safe

You need Chapters 2 to 4. Some examples show a few lines of RISC-V assembly. If you have not read Part II yet, read only the comments.

## 7.1 A contract

### Two parties

A program is written by one person and translated by a compiler that somebody else has written. The two never meet. The C standard, published by ISO, is their contract. It says what a program means. The current edition is C23, with about 750 pages.

You promise to follow the rules. The compiler promises that a program that follows them behaves as described. The important point is the reverse: *if you break a rule, the compiler has promised nothing.*

### Four kinds of rules

Not everything is laid down. There are machines with 16-bit `int`s and machines without an operating system, and C wants to run on all of them. So for some questions, the standard gives only part of an answer:

| kind | what the standard says | example |
|---|---|---|
| defined | exactly one result | `0u - 1` is the largest `unsigned` |
| implementation-defined | the compiler chooses, and *documents* it | `sizeof(long)`; is `char` signed? |
| unspecified | one of several; nobody must say which | which function runs first in `f() + g()`? |
| undefined | nothing at all | `INT_MAX + 1` |

The step from the third to the fourth line is the large one. In the case of `f() + g()`, you do not know the order, but one of two sensible things happens. With undefined behavior, *the program has no meaning from this operation on*. The standard does not say "the result is wrong". It says that it "imposes no requirements".

What the program had already shown to the outside before must still be right. C23 says so in a note. (In C++, the whole run loses its meaning, from the first line.) But everything that cannot be seen from outside may be affected earlier, as Section 7.4 shows. Figure 7.1 compares the two languages.

<figure>
<img src="../figures/fig7-1.svg" width="640" alt="One run of a program with four steps: print A, change the variable n, calculate INT_MAX plus 1, print B. In C23, A must appear. The change of n, which nobody can see from outside, may be missing. From INT_MAX plus 1 on, nothing is promised. In C++, nothing is promised for the whole run.">
<figcaption><b>Figure 7.1</b> One run with an overflow in its third step. In C23, output that has already been shown stays. An ordinary variable that was changed before may still have its old value. In C++, there is no promise at all for this run.</figcaption>
</figure>

There is a fifth word, the **constraint**. If a program violates one, such as `int x = "a" * 2;`, the compiler must print a message. For undefined behavior, it need not say a word, and often it cannot know.

### Reading the text

The standard has the reputation of being unreadable. A few habits help. Search for the operator or function, and read *Constraints* and *Semantics* separately. "Shall" is a duty. If it stands *outside* a constraint and is violated, the behavior is undefined, even if the word "undefined" does not appear. Also undefined is whatever the text simply does not mention. Annex J collects lists of all kinds. The one for undefined behavior has more than 200 entries.

The final drafts are free. N3220 is close to C23. The rest of this chapter cites its clauses in References.

### Why leave holes?

There are three reasons, and they are of different value.

- **Machines differed.** Around 1989, some computers stored negative numbers in other ways, and some stopped at an overflow. Today, all count in two's complement, and C23 even requires it.
- **A check would cost time.** Is this address valid? Is this index in range? C was made for people who do not want to pay for that.
- **The compiler can draw conclusions.** This reason came later, and it is the most important one today. Section 7.4 is about it.

### Check yourself

1. To which of the four kinds do these belong: `-7 / 2`; `-7 >> 1`; `1 << 40` with a 32-bit `int`; the bytes between the members of a structure?
2. A colleague says: "I tested it with GCC and Clang, so it is not undefined." What is your answer?

<details><summary>Answers</summary>

1. Defined: -3 (division cuts toward 0). Implementation-defined: -4 on all common compilers. Undefined. Unspecified.
2. A test shows what *this* version did with *these* inputs and options. Undefined behavior allows the expected result as well. The next version, or a small change in another function, can give another one.

</details>

## 7.2 The abstract machine

### Two machines

The standard does not describe your processor. It describes an **abstract machine**, which executes your program slowly and literally: each statement after the other, each variable in memory. No real compiler works like this. It must only obey one rule, the **as-if rule**: the real program must behave *as if* the abstract machine had run it, as far as one can see from outside.

What can one see from outside? The standard gives a short list, the **observable behavior**:

- all accesses to `volatile` objects, exactly as in the abstract machine
- what the program has written into files when it ends
- the dialog with the user: a question appears before the program waits for the answer

That is all. Not on the list: how long it takes, which variables exist, what is in memory, and in which order ordinary variables are written. So the compiler may remove a loop, merge two functions, or calculate a result in advance.

### The password that stays

```c
void check(char *); void login(void) { char password[32]; check(password); memset(password, 0, sizeof password); }
```

GCC 15.1 translates `login` like this:

```text
addi sp,sp,-48      room for the password
sd   ra,40(sp)      save the return address
mv   a0,sp
call check
ld   ra,40(sp)
addi sp,sp,48       done
ret
```

The `memset` is gone. After it, nobody reads the array, and its life is over. In the abstract machine, the difference cannot be observed. But an attacker who reads the memory of this process later (Section 4.8) is not an abstract machine. The password is still there. Figure 7.2 shows the stack.

<figure>
<img src="../figures/fig7-2.svg" width="620" alt="The 48 bytes that login used on the stack, after it has returned. In both pictures the return address is in the bytes 40 to 47, and the bytes 32 to 39 are unused. If memset runs, the bytes 0 to 31 are zero. In the program that GCC made, they still contain the password. The stack pointer is above, but nobody has erased the bytes.">
<figcaption><b>Figure 7.2</b> The 48 bytes of <code>login</code> on the stack, after it has returned. The stack pointer has moved up, but this erases nothing. The bytes stay until another function writes over them.</figcaption>
</figure>

The compiler is right, and the program is not secure. The standard has no word for "secret". The remedy is a function that expresses the intention: C23 has `memset_explicit`, and earlier there were `explicit_bzero` and others. Even they cannot erase copies that the compiler has put into registers or other places on the stack.

### Time is not observable

The same is true for time. A comparison of passwords should take equally long, no matter where the first difference is. Otherwise one can guess it letter by letter. A programmer writes a loop without an early exit. But the compiler may add one, since the result is the same. Libraries for cryptography therefore check the finished machine code or write such parts in assembly.

### Check yourself

1. `for (int i = 0; i < 1000000000; i++) { }` is meant as a pause. What remains at `-O2`? What changes with `volatile int i`?
2. May a compiler calculate `strlen("hello")` itself?

<details><summary>Answers</summary>

1. Nothing: the loop has no observable effect. With `volatile`, each load and store of `i` is observable, so the loop stays. (It is still a bad pause, since its duration depends on the machine.)
2. Yes. `strlen` belongs to the standard library, so its meaning is known, and the result cannot be distinguished: 5.

</details>

## 7.3 The order of evaluation

### Grouping is not time

In `f() + g() * h()`, the multiplication belongs to `g()` and `h()`. This is **grouping**, and it is fixed. In what order the three functions are *called* is a different question, and the answer is: in any order. Brackets do not change this.

An expression does two kinds of things. It calculates **values**, and it has **side effects**: it changes an object or a file. `i++` has the value of the old `i`, and as a side effect, `i` grows. When does the side effect happen? The standard only gives some guarantees. For two evaluations A and B, there are three cases:

- A is **sequenced before** B: A is completely over when B begins.
- They are **indeterminately sequenced**: one after the other, but one does not know which is first. This is the case for two function calls in one expression.
- They are **unsequenced**: anything goes. Their steps may even be mixed.

**The rule:** if a side effect on a variable is unsequenced relative to another side effect on it, or to a use of its value, the behavior is undefined.

### Who guarantees what

| construct | what is certain |
|---|---|
| end of a statement, of an `if` condition, of an initializer | everything before it is over |
| `a, b` as an operator; `a && b`; <code>a &#124;&#124; b</code>; `a ? b : c` | everything in `a` is over before the next part starts |
| a function call | all arguments, with their side effects, are over before the function starts. Among each other, the arguments are unsequenced. |
| all other operators | the *values* of the operands come before the value of the result. Nothing is said about side effects. |
| `x = a` | the values on both sides come before the change of `x` |

*Example 1:* `i = i + 1`. The value of `i` is needed for the sum, and the sum is needed for the assignment. So the use is sequenced before the change. Defined.

*Example 2:* `i = i++`. The *value* of `i++` comes before the assignment. But its *side effect* only comes at some time, and the assignment is another side effect on `i`. There is no order between the two. Undefined.

*Example 3:* `i = (i++, 5)`. The comma operator finishes everything on its left first. So `i++` is over, and then `i` becomes 5. Defined, and pointless.

*Example 4:* `i = f(i++)`. The increment is over before `f` starts, and `f` is over before the assignment. Defined.

<figure>
<img src="../figures/fig7-3.svg" width="680" alt="Left, i = i++: the value of i++ is before both changes of i, but there is no arrow between the change by ++ and the change by the assignment. Right, i = (i++, 5): the comma puts the change by ++ before the 5, and the 5 before the assignment.">
<figcaption><b>Figure 7.3</b> An arrow means "certainly before". In the left picture, there is no path between the two changes of <code>i</code>.</figcaption>
</figure>

### A procedure

How can a program check this? Write for each part of an expression three sets of variables: those that are *touched* (read or changed), those that are *changed*, and those that are still **open**. A variable is open if its change is perhaps not over when the value of the part is already known.

- `i++` and `++i`: `i` is in all three sets.
- `x = a`: undefined if `x` is open in `a`. Afterward, `x` is open too.
- `a + b`: undefined if one side changes what the other side touches. Open is what is open in one of them.
- `a, b`: always fine at this point. Open is only what is open in `b`.
- `a ? b : c`: always fine at this point, too. `b` and `c` are never compared with each other, since only one of them runs. Open is what is open in `b` or in `c`.
- `f(a, b)`: the two arguments are checked like `a + b`. Afterward, nothing is open.

In all cases, *touched* and *changed* of the whole are those of the parts together, and `x = a` adds `x` to both. Only *open* can shrink. And if one part is undefined, the whole is. Figure 7.4 follows the set of open variables in two of the examples.

<figure>
<img src="../figures/fig7-4.svg" width="640" alt="Two expression trees with the set of open variables at each node. Left, i = i++: the part i++ has the open variable i, and the assignment finds i open on its right side: undefined. Right, i = f(i++): the part i++ has the open variable i, but the call finishes everything, so nothing is open after it, and the assignment is defined.">
<figcaption><b>Figure 7.4</b> The set of open variables, from the inside to the outside. On the left, <code>i</code> is still open when it is assigned. On the right, the call has closed it.</figcaption>
</figure>

This is all that Part 3 of the lab needs. Compilers do something similar for the warning `-Wsequence-point` (GCC) or `-Wunsequenced` (Clang). They miss many cases, since `*p = (*q)++` is undefined only if `p` and `q` point to the same object.

### Function calls and output

`printf("%d %d\n", next(), next())` is a frequent mistake of another kind. The calls are indeterminately sequenced. So the behavior is not undefined, but it is unspecified which number is printed first. Write the calls into separate statements.

### Check yourself

1. Defined or undefined: `a[i] = i++`; `x = x++ + 1`; `i = j = i + 1`?
2. `if (i++ && a[i] == 0)`: is the order fixed?

<details><summary>Answers</summary>

1. The first is undefined: the index `i` is read without an order relative to the side effect. The second as well: `x` is open in `x++ + 1`. The third is defined: `i` is only read on the right, and this value is needed before both assignments.
2. Yes. `&&` finishes its left side, including the side effect. So `a[i]` uses the new `i`.

</details>

## 7.4 The conclusions of an optimizer

### One sentence

The compiler uses undefined behavior through one single argument:

> *This program has no undefined behavior, since its author promised it. So every situation that would lead to undefined behavior cannot occur.*

Everything else is ordinary logic. Take the function from the beginning:

1. `int x = *p;` reads through `p`.
2. If `p` were null, this would be undefined. So `p` is not null.
3. Then `!p` is always false.
4. So `return -1` can never be reached. Delete both.

```text
first:  lw  a0,0(a0)     load, without a test
        ret
```

Each step is small and useful. After inlining, code is full of tests that have already been made, and step 3 removes thousands of them. The compiler cannot see that *this* test was meant as protection.

In the Linux case of 2009, a driver for network tunnels read `tun->sk` first and tested `tun` on the next line. An attacker could place their own data at address 0, which was possible then. So the read did not crash, and the test, which would have stopped everything, no longer existed.

### Forward and backward

A fact such as "`p` is not null" is valid from its source on, until `p` changes. This is the forward direction. But there is also a *backward* direction, and it surprises even experienced people:

```c
int x;
int f(int a, int b) { x = b ? 42 : 43; return a / b; }
```

The division comes for sure. So `b` cannot be 0 *here* either, before the division. Clang stores 42 without looking at `b`. (GCC 15 does look.) This is meant when people say that undefined behavior can "travel back in time".

<figure>
<img src="../figures/fig7-5.svg" width="680" alt="Seven lines of a program. From x = *p on, p is known to be good, forward, until p changes. Backward from y = *p, p is certain to be used, up to the call of a function that might not return. A warning inside that region can be deleted.">
<figcaption><b>Figure 7.5</b> Two tests can be deleted, one forward and one backward. The test in line 4 must stay. The function <code>warn</code> only counts in an ordinary variable, and always comes back.</figcaption>
</figure>

There are two limits. If a function between them might never come back (it could call `exit`), then the error is not certain, and the test must stay. And a message that the user can see must still appear if it comes before the error (Section 7.1). For these reasons, the backward direction is rarer. But do not rely on it: a message in a file buffer has not been seen by anybody yet.

### More examples

All of this was compiled with GCC 15 at `-O2`:

| source | what remains | conclusion |
|---|---|---|
| `x + 1 > x` with `int x` | `return 1` | no overflow happens |
| `x * 10 / 10` | `return x` | the same |
| `uint32_t x = a * b; return x >= 0x80000000u;` with `uint16_t a, b` | `return 0` | the product is calculated as `int`! It does not overflow, so it is not negative. |
| `for (i = 0; ; i++) if (i + 1 < i) return i;` | an endless loop | the condition is never true |

The third row is mean. Nobody sees a signed number there. But `uint16_t` is promoted to `int` (Section 2.7), and 65,535 · 65,535 does not fit. The remedy is `(uint32_t)a * b`. Figure 7.6 shows the range.

<figure>
<img src="../figures/fig7-6.svg" width="640" alt="A number line from 0 to 2 to the 32. The int range ends in the middle, at 2,147,483,647. 40,000 times 40,000 is 1.6 billion and fits. 50,000 times 50,000 is 2.5 billion, and 65,535 times 65,535 is 4,294,836,225. Both lie beyond the int range. The test asks for the upper half, but the compiler assumes that no product gets there.">
<figcaption><b>Figure 7.6</b> The products of two <code>uint16_t</code> numbers, to scale. The test asks whether a product lies in the right half. But the right half is exactly where an <code>int</code> overflows, so the compiler assumes that nothing is there.</figcaption>
</figure>

### Two pointers, two types

```c
int set(int *count, float *price) { *count = 1; *price = 0; return *count; }
```

GCC returns 1, without reading `*count` again. An `int` object may only be accessed through an `int` type, a signed or unsigned variant of it, or a character type. This is the rule of **effective types**, usually called *strict aliasing*. So `price` cannot point to the same place, or the program would be undefined. Whoever calls `set(&n, (float *)&n)` gets 1 although `n` is 0.

This rule is worth something: without it, each store through a pointer forces the compiler to load everything again (Section 16.3). It is also the one that is broken most often in practice. The correct way to read the bits of a `float` is `memcpy`, which costs nothing (Section 3.7).

### A function that nobody calls

```c
static action todo;
static void erase_all(void) { puts("everything is erased (only a message)"); }
void never_called(void) { todo = erase_all; }
int main(void) { todo(); }

```

`todo` starts as a null pointer. Calling it is undefined. With Clang at `-O0`, the program crashes. At `-O2`, it prints the message. The compiler reasons: `todo` is only visible in this file. It is either null or `erase_all`. Null cannot be, since it is called. So it is `erase_all`.

Not even malice is necessary for undefined behavior to do something that is written nowhere in the program's logic.

### Check yourself

1. `int f(int *p, int n) { if (n > 0) *p = 0; if (!p) return -1; return n; }` May the compiler delete the test?
2. `int d = a / b; if (b == 0) return ERROR;` What may happen? On RISC-V, a division by zero does not stop the program (Section 11.3). Does this help?
3. Why is `if (x + 100 < x) error();` never a good test for overflow, not even with `unsigned short x`?

<details><summary>Answers</summary>

1. No, only on the path with n > 0. For n ≤ 0, nothing was accessed. (The compiler may divide the paths and delete the test on one of them.)
2. The test may be deleted, since `b` cannot be 0 after the division. It does not help, because the rule belongs to C and not to the machine. The conclusion is made before any machine code exists.
3. With `int`, it is undefined, and the test is deleted. An `unsigned short` is promoted to `int`. There, x + 100 fits, and the comparison is always false. Correct: `x > MAX - 100`, or `ckd_add` (Section 2.6).

</details>

## 7.5 What each compiler decides

Not everything that is left open is dangerous. Implementation-defined behavior is documented. It becomes a problem only when the program moves.

**Table 7.1** The same source on different systems

| question | Mac (Arm) | RISC-V, GCC | also possible |
|---|---|---|---|
| is `char` signed? | yes | no | Linux on Arm: no; x86: yes |
| `sizeof(long)` | 8 | 4 (RV32), 8 (RV64) | Windows, 64 bits: 4 |
| `sizeof(long double)` | 8 | 16 | x86: 10 bytes used in 16 |

The first row has a classic victim. `char c = getchar();` stores the result in one byte. `getchar` gives 0 to 255, or `EOF`, which is -1. That is 257 possibilities. With a signed `char`, the byte 0xFF looks like the end of the file. With an unsigned one, the end is never recognized. Always use `int`.

### Bit-fields

A structure can have members with single bits:

```c
struct tcp { unsigned ns : 1, reserved : 3, offset : 4, flags : 8, window : 16; };
```

This is practical for packing small values. But is `ns` the lowest or the highest bit of the byte? May a field cross the border of its unit? Is a plain `int x : 3` signed? All of this is up to the implementation. On our machines, ns = 1 and offset = 5 give the first byte 0x51, so the first member is at the bottom. On many big-endian systems, it is at the top. That is why the header files of Linux contain such structures twice, once for each byte order. Figure 7.7 shows the first byte in both ways.

<figure>
<img src="../figures/fig7-7.svg" width="620" alt="The first byte of the structure tcp with ns = 1, reserved = 0, and offset = 5, on two kinds of systems. If the first member is at the bottom, as on our machines, the bits are 0101 000 1, and the byte is 0x51. If the first member is at the top, the bits are 1 000 0101, and the byte is 0x85.">
<figcaption><b>Figure 7.7</b> The first byte of <code>struct tcp</code> with ns = 1, reserved = 0, and offset = 5. The values are the same, but the bytes in the file are not.</figcaption>
</figure>

So: bit-fields are fine for data that stay inside one program. For files, networks, and device registers, use shifts and masks (Section 3.10).

There is one more trap. A store to a small bit-field is a load, a change, and a store of more than the field. For `ns`, GCC loads and stores the whole word of 32 bits, with `window` in it. The standard says that neighboring bit-fields are *one* memory location. If two threads write two neighboring fields, this is a data race (Section 41.2), although the names are different.

### Alignment

Every type has an alignment. In C, already the cast that makes a misaligned pointer, such as `(int *)(buffer + 1)`, is undefined, no matter what the processor can do. An x86 programmer may never notice: the hardware reads any address. Then the compiler uses vector instructions for the loop, and some of them demand alignment. The program crashes after an update of the compiler. The safe form is again `memcpy`, or bytes and shifts.

### Check yourself

1. A program uses `char` as a small number from -10 to 10. It works on a PC and fails on a phone with Linux. Why? What is the smallest correction?
2. A protocol has a field with 12 bits that crosses a byte border. Two colleagues write a `struct` with bit-fields and test it between two PCs. Name two ways in which this can fail later.

<details><summary>Answers</summary>

1. On Arm under Linux, `char` is unsigned, so -10 becomes 246. Write `signed char` or `int8_t`.
2. A device with another byte order or with another compiler places the fields differently. And reading the received bytes through a pointer to the `struct` can be misaligned and violates the rule of effective types.

</details>

## 7.6 Living with it

### Is it worth it?

Does undefined behavior make programs faster? For single loops, one can show it. Here is a sum over `a[from + i]`:

| type of `from` and `i` | instructions per round (RV64, GCC) |
|---|---|
| `int` | 4 |
| `int`, with `-fwrapv` | 6 |
| `uint32_t` | 7 |

`-fwrapv` tells GCC that signed numbers wrap around. Then `from + i` could jump from the largest to the smallest number, and the compiler must calculate each address anew. Without it, one pointer simply moves on.

For whole programs, it looks different. In 2025, Lucian Popescu and Nuno Lopes published the first large study. They taught the compiler LLVM to give up these conclusions, one kind after the other, and measured many real programs on Intel, AMD, and Arm. Their result: the gain is "minimal". Many losses could be avoided by small improvements in the compiler, or by optimizing the whole program at link time. On Arm without this, the losses were larger than on the large x86 cores, which execute a few additional instructions for free. (They measured one compiler and 24 programs, from video encoding to databases, on three servers. The authors say themselves that this does not cover all fields.)

On the other side stand the errors. In 2013, Xi Wang and others at MIT built a program that searches for code that a compiler may delete because of undefined behavior. They found 160 new errors in well-known systems, among them the Linux kernel and the database PostgreSQL, and the developers fixed them. In 40% of the 8,575 packages with C or C++ code in the Debian distribution, their program reported at least one suspicious place.

### Option one: change the language

A compiler option can define what the standard leaves open. The Linux kernel does this:

| option | effect |
|---|---|
| `-fno-strict-overflow` | signed numbers and pointers wrap around |
| `-fno-strict-aliasing` | any pointer may access any type |
| `-fno-delete-null-pointer-checks` | an access proves nothing about null |

Then the program is written in a slightly different language, "C as GCC and Clang understand it with these options". That is honest, as long as everybody knows it. In our own two test loops on a Mac, `-fwrapv` made no measurable difference.

### Option two: check while testing

`-fsanitize=undefined` adds a check to each dangerous operation (Section 2.6), and `-fsanitize=address` finds bad accesses (Section 4.7). Both see only what really happens in the run. So they need good tests, or a **fuzzer**, a program that invents millions of inputs.

They have gaps. Violations of effective types and of the evaluation order are found by neither. For effective types, Clang has had `-fsanitize=type` since version 20 (2025).

### Option three: check always

The overflow checks can also stay in the finished program. If one fails, the program stops, which is better than being taken over. The price depends on the code:

**Table 7.2** Time per element on an Apple laptop, in ns

| loop | normal | overflow stops the program | all checks (address, undefined) |
|---|---|---|---|
| sum of an array | 0.03 | 0.27 | 0.78 |
| longest rising run | 0.28 | 0.56 | 1.8 |

<figure>
<img src="../figures/fig7-8.svg" width="620" alt="Bars of the time per element in nanoseconds. Sum of an array: 0.03 normal, 0.27 with overflow checks, 0.78 with all checks. Longest rising run: 0.28, 0.56, and 1.8. The overflow checks make the first loop 9 times slower and the second one 2 times.">
<figcaption><b>Figure 7.8</b> Table 7.2 as bars. The same check costs a factor of 9 in one loop and a factor of 2 in the other.</figcaption>
</figure>

Figure 7.8 shows the same numbers. The first row is the bad case. A sum without checks uses vector instructions. The check in each step prevents it. In a program that mostly waits for memory or calls functions, the same check disappears in the noise. So one can turn such checks on for the parts that read data from strangers, and not everywhere. Android does this. Since version 7.0 of 2016, its media code is compiled with overflow checks that stop the process, and version 9 extended them to more parts.

### Option four: another language

Rust defines overflow: it stops the program in test builds and wraps in release builds. Null pointers do not exist in the normal part of the language, and the type system excludes most aliasing errors. There is still undefined behavior, but only in blocks marked with `unsafe`. C++26 goes a small step: reading an uninitialized variable is no longer undefined but "erroneous". The program is still wrong, but the compiler may no longer draw conclusions from it.

### Check yourself

1. A team compiles its tests with `-O0` and the product with `-O2`. Which errors will it find only at the customer's? What do you suggest?
2. A library is compiled with `-fno-strict-aliasing`. One of its functions is defined in a header file and gets inlined into a program without this option. What may happen?

<details><summary>Answers</summary>

1. All those in which the optimizer draws a conclusion: at `-O0`, the machine often does what the author imagined. Test with the options of the product, and in addition with the sanitizers, best also at `-O2`.
2. In the program, the function is translated under the strict rules, and its pointer casts can go wrong. An option belongs to the compilation, not to the source text. In the header, use `memcpy`, or the attribute `may_alias` of GCC.

</details>

## 7.7 Patterns of large C programs

C has no classes, no generic types, and no exceptions. Large programs replace them by patterns. You will meet three of them in every kernel and every database.

### Macros that behave like functions

A macro replaces *text* (strictly: tokens), before the compiler looks at the meaning.

```c
#define SMALLER(a, b) a < b ? a : b
```

`2 * SMALLER(3, 4)` becomes `2 * 3 < 4 ? 3 : 4`, and that is 4. With brackets around everything, this is repaired. But `SMALLER(i++, 9)` still increments `i` twice. The full solution evaluates each argument once and works for each type:

```c
#define SMALLER(a, b) ({ typeof(a) x_ = (a); typeof(b) y_ = (b); x_ < y_ ? x_ : y_; })
```

`typeof` is standard since C23. `({ … })` is an extension of GCC and Clang: a block with a value. The kernel's `min` is built on this pattern, and it also checks that both types fit together. An `inline` function is better whenever *one* type is enough.

A macro with several statements needs `do { … } while (0)` around it. Otherwise, `if (x) SWAP(a, b); else …` does not compile, or only the first statement belongs to the `if`.

### Tables of functions

A file on a disk, a network connection, and a keyboard are read in completely different ways. Yet the kernel only calls `read`. Each kind of file has a constant table with pointers to its functions, and each open file has a pointer to the table of its kind:

```c
struct file_ops { long (*read)(struct file *, char *, long); /* … */ };
struct file { const struct file_ops *ops; /* … */ };

long n = f->ops->read(f, buffer, size);
```

This is what C++ calls a virtual function. In Linux, the table is called `file_operations`. A null pointer in it means "not supported", and `const` puts the table into memory that the program itself cannot change, so an attacker cannot easily change it either. The type of the function must match the type of the pointer. A call through a pointer to another function type is undefined, even if only one parameter differs. Figure 7.9 shows the pointers.

<figure>
<img src="../figures/fig7-9.svg" width="660" alt="Three open files on the left, two tables in the middle, functions on the right. Two files on a disk point to the same table, and its entries read and write point to the functions disk read and disk write. The keyboard points to another table. Its entry read points to keyboard read, and its entry write is null: not supported.">
<figcaption><b>Figure 7.9</b> To read from an open file, the kernel follows two pointers: from the file to the table of its kind, and from the table to the function. The function names are examples.</figcaption>
</figure>

What does the detour cost? We called four tiny functions with it:

| call | ns |
|---|---|
| inlined | 0.6 |
| direct call | 1.2 |
| through the table, always the same function | 1.1 |
| through the table, four functions in random order | 5.2 |

Not the two additional loads are expensive, since they hit the cache, and the processor guesses the target. Expensive are a *wrong guess* and the lost inlining. For reading from a disk, both are nothing. For each pixel of an image, it is too much. Then one puts the loop *inside* the function.

### Errors as values

A function in C reports an error through its result. There are several conventions: -1 and the reason in `errno`; a null pointer; or, in the Linux kernel, a negative number such as `-ENOMEM`. `errno` has a trap: *a successful call does not set it to 0*. So look at the result first, and at `errno` only after a failure. If the result does not tell (as with `strtol`, where the largest `long` is also a possible number), set `errno` to 0 before the call.

Some errors come late. `fprintf` only writes into a buffer. The disk is perhaps full, but this shows itself only in `fflush` or `fclose`. So the results of these two are not decoration.

### Check yourself

1. `#define SQUARE(x) ((x) * (x))` and `SQUARE(i++)`. Is this only wrong, or undefined?
2. Why does the kernel put the function pointers into a table per *kind* and not into each file object?

<details><summary>Answers</summary>

1. Undefined: `(i++) * (i++)` has two unsequenced side effects on `i`.
2. Memory: a hundred pointers per open file would be 800 bytes instead of 8. And protection: the table can be constant, while a file object must be writable.

</details>

## Summary

- The standard is a contract. If the program breaks a rule, the compiler has promised nothing.
- Defined, implementation-defined, unspecified, undefined: only for the last one does the standard require nothing, from that operation on.
- The compiler must preserve the observable behavior. Time, memory, and erased secrets are not part of it.
- Values are calculated in the order of need. Side effects come later, at an unknown time, unless `;`, `,`, `&&`, `||`, `?:`, or a call finishes them.
- The optimizer assumes that undefined behavior does not happen, and draws conclusions forward and sometimes backward.
- The gain for whole programs is small. Change the language with options, check while testing, or leave checks in the product.
- Bit-fields, `char`, and `long` differ between systems. Data for others are read and written byte by byte.

This chapter leaves out most of the preprocessor (`##`, X-macros, `_Generic`, `#embed`), the buffering of files and the ways to end a program, sized `free`, pointer provenance in detail, and the exact rules for uninitialized values. It also leaves out `unreachable()`, conditional compilation and include guards, opaque pointers and reference counting, designated initializers and compound literals, the end-of-file state of streams, and how the compiler cuts `a+++b` into pieces.

## Lab 7. On both sides of the contract

The files are in [lab-07.zip](https://leorium.com/arch/downloads/lab-07.zip). Start with `rules.h`. `sh run.sh` runs 26 tests, with the checkers of the compiler.

1. **Predictions.** Classify the ten lines in `predict.h` on paper.
2. **Eight repairs.** The functions in `repair.c` work for most inputs. Each one breaks a rule for some. Repair them without a comparison with special values, where possible.
3. **Is the order fixed?** Write the procedure of Section 7.3 in `sequence.c`.
4. **The optimizer that believes you.** Write the deletion of tests in `believe.c`, forward and backward.
5. **A number from a text.** Write `number` in `number.c`, with all errors.
6. **Three macros.** Repair `macros.h`.
7. **Without points: your compiler.** Compile the original `repair.c` with `-O2 -S`, and look for functions in which the compiler has used a conclusion.

<details><summary>Hints</summary>

- `rotate`: which shift is too large if *k* is 0? What does `% 32` do to it?
- `fits`: do not calculate an address that might lie outside. Compare lengths.
- `sequence.c`: a recursive function that returns three sets as bits.
- `believe.c`: give each *value* a number, not each register. A copy has the same number, and a changed register gets a new one. Then no fact ever becomes false, and both directions are one loop each.
- `read_little`: a `memcpy` passes the tests on your computer. On which computer would it fail?
- `SWAP`: what happens if one of the variables has the same name as your help variable?

</details>

## Quiz 7

Allow 70 minutes, on paper, without a computer. Questions 9 to 12 are of the kind that a graduate course asks.

1. Classify: (a) reading an array element that was never written; (b) `sizeof(int)`; (c) `(unsigned char)300`; (d) `printf("%d", 3.5)`; (e) the order in which `f(a(), b())` calls `a` and `b`.
2. Which of these may a compiler remove: (a) a store to a local variable that is never read; (b) a store to a `volatile` variable that is never read; (c) `malloc(100)` with a `free` right after it; (d) a call of a function in another file whose result is not used?
3. Defined or undefined? (a) `i = ++i + 1`; (b) `a[i++] = b[j++]`; (c) `i = (j = 3) + j`; (d) `f(&i, i++)`; (e) `x = y = x++`
4. What can the compiler conclude at the marked place about `n`? `int a[8]; int s = a[n]; /* here */`
5. `bool same(const char *a, const char *b, int n)` compares with `*(long *)a == *(long *)b` in steps of 8 bytes. Name two rules that it breaks.
6. Expand and evaluate: `#define TWICE(x) x + x`; `int r = 3 * TWICE(4) * 2;`
7. A program prints "saved" when `fprintf` was successful. Why can the data still be lost, and at which places must it check?
8. `long total(const int *a, unsigned n) { long s = 0; for (int i = 0; i < n; i++) s += a[i]; return s; }` What happens for n = 3,000,000,000? Which conversion is involved?
9. **Delete the tests.** Which tests can be deleted, and why? `warn` only counts in an ordinary variable and comes back for sure. `other` is unknown.
   (1) `x = *p;` (2) `if (!p) return;` (3) `q = p;` (4) `p = p->next;` (5) `if (!q) warn();` (6) `if (!p) warn();` (7) `other();` (8) `if (!p) warn();` (9) `y = *p;`
10. **An option for everybody.** A company with 50 million lines of C considers compiling everything with `-fwrapv`. (a) Which errors become harmless, and which remain errors, but of another kind? (b) Name a tool that becomes weaker through this decision. (c) How would you measure the cost? Name two mistakes that one can make. (d) Compare with "overflow stops the program". For which programs would you choose which one?
11. **Constant time.** `int equal(const uint8_t *a, const uint8_t *b, int n) { uint8_t d = 0; for (int i = 0; i < n; i++) d |= a[i] ^ b[i]; return d == 0; }` (a) Why is it written like this? (b) Show an optimization that is allowed by the as-if rule and destroys the property. (c) Which parts of the contract would have to change so that a compiler must preserve it? (d) What can a team do today? Name two ways and their prices.
12. **A new rule.** Someone proposes for the next C standard: "Reading through a null pointer stops the program." (a) What does this cost on a computer with virtual memory, and on a small controller without? (b) What about `p->member` if the member lies 1 MB behind the start? (c) Which optimizations of this chapter are no longer allowed, and which one is still allowed for a test *after* the access? (d) Would the Linux error of 2009 have been prevented?

<details><summary>Answers</summary>

1. (a) Undefined for a local array in most cases (at best an unspecified value). Static arrays are zero. (b) Implementation-defined. (c) Defined: 44. (d) Undefined: the type does not fit the format. (e) Unspecified.
2. (a) Yes. (b) No. (c) Yes, and compilers do it. (d) No, unless it knows the function, for example through link-time optimization: it could print something.
3. (a) Undefined: the change by `++i` is open when the assignment changes `i`. (b) Defined, for different variables. (c) Undefined: `j` is changed on one side and read on the other. (d) Defined: `&i` does not read the value of `i`. (e) Undefined: `x` is open in `x++`, and the inner assignment to `y` does not close it.
4. 0 ≤ n ≤ 7.
5. Alignment and effective types (if the bytes are not `long` objects). If the length is not a multiple of 8, it also reads past the end.
6. `3 * 4 + 4 * 2` = 20.
7. The data are in a buffer of the program. Check `fflush` or `fclose`. After them, the data are in the operating system. Only `fsync` asks for the disk, and it has a result, too.
8. In `i < n`, `i` is converted to `unsigned`. So the loop runs on until `i` should become $2^{31}$. This is an overflow of an `int`: undefined. A compiler may use a 64-bit pointer and give the expected sum by luck. Correct: `size_t i`.
9. (2): p was used in (1). (5): `q` has the value of the old `p`, which was used. (4) is itself a use of the old `p`, and makes a new value. (6): the new `p` is not known to be good. Between it and the access in (9) stands `other`, which perhaps never comes back. It must stay. (8): from here, (9) follows for certain. It can be deleted.
10. (a) Tests such as `x + 1 < x` work as they were meant. An overflow is still a wrong result: a wrong size, a negative index. Only it is now the *same* wrong result every time. (b) The overflow check of `-fsanitize=undefined`: wrapping is now allowed, so it is no longer an error. (Newer versions of Clang still report it if one asks for `-fsanitize=signed-integer-overflow` by name.) (c) Whole programs with real inputs, on all processors used, with repetitions. Mistakes: only small loops; differences that come from the placement of the code (Section 16.1). (d) Stop: for programs that read data from strangers, and can be restarted. Wrap: where a stop is worse than a wrong number, such as in a kernel or a motor control, or where speed in inner loops counts. Unsigned types show intended wrapping in the source.
11. (a) The time does not depend on the place of the first difference. (b) If `d` is 255, no more bit can be added, so the loop may stop early. Or: stop at the first difference, since the result is then certain. (c) Time would have to be observable, or there would have to be a type for secret values whose use in branches and addresses is forbidden. (d) Write in assembly: secure, but for each processor anew. Check the machine code after each build: works with every compiler version, but needs a tool. `volatile` for `d`: simple, slower, and only a habit of compilers, not a promise about time.
12. (a) With virtual memory, nearly nothing: page 0 is not mapped, and the access traps. On the controller, address 0 is often valid memory, so each access through an unknown pointer needs a test. (b) The address is 1 MB and may be mapped. The compiler must add a test for large distances. Java compilers do exactly this. (c) No longer allowed: deleting tests *before* the access (backward), moving an access to an earlier place, and removing an unused read. Still allowed: deleting a test after the access, because the program would have stopped. (d) Only partly. The attacker had mapped page 0, so the hardware did not trap. With a rule that the compiler guarantees by its own tests, yes.

</details>

If you missed question 1 or 2, go back to Sections 7.1 and 7.2; 3: 7.3; 4, 8, or 9: 7.4; 5: 7.5; 10 or 12: 7.6; 6 or 7: 7.7; 11: 7.2.

## Key terms

| Term | 中文 | Meaning |
|---|---|---|
| undefined behavior | 未定義行為 | the standard requires nothing |
| unspecified behavior | 未指定行為 | one of several possibilities, without a note which |
| implementation-defined | 實作定義的 | the compiler chooses and documents |
| constraint | 約束 | a rule whose violation the compiler must report |
| abstract machine | 抽象機器 | the imagined computer that gives a C program its meaning |
| as-if rule | 如同規則 | only the observable behavior must be the same |
| observable behavior | 可觀察行為 | volatile accesses, files, and the dialog with the user |
| side effect | 副作用 | a change of an object or a file |
| sequenced before | 先序於 | certainly over before the other begins |
| effective type | 有效型別 | the type through which an object may be accessed |
| bit-field | 位元欄位 | a structure member with a given number of bits |
| sanitizer | 檢查器 | checks added by the compiler that report errors at run time |
| fuzzer | 模糊測試工具 | a program that tests with invented inputs |
| table of functions | 函式表 | one constant table of function pointers per kind of object |

## References

1. ISO/IEC 9899:2024, *Programming Languages: C* (C23), cited from the draft N3220. Clauses 3.5, "behavior" (the kinds of behavior); 5.1.2.4, "Program semantics" (the abstract machine and observable behavior); 6.5.1, "General" (order of evaluation and effective types); 6.5.3.3, "Function calls"; 6.5.17, "Assignment operators"; 6.7.3.2, "Structure and union specifiers" (bit-fields); 7.26.6.2, "The memset_explicit function"; Annex J, "Portability issues" (lists).
2. Xi Wang, Nickolai Zeldovich, M. Frans Kaashoek, and Armando Solar-Lezama, "Towards Optimization-Safe Systems: Analyzing the Impact of Undefined Behavior", *SOSP 2013*, pp. 260–275. [doi:10.1145/2517349.2522728](https://doi.org/10.1145/2517349.2522728). Worth reading in full. It explains how one can search for code that is deleted against the intention of its author. Your `believe.c` is the inner part of the question.
3. Lucian Popescu and Nuno P. Lopes, "Exploiting Undefined Behavior in C/C++ Programs for Optimization: A Study on the Performance Impact", *Proceedings of the ACM on Programming Languages* 9 (PLDI), 2025, pp. 348–371. [doi:10.1145/3729260](https://doi.org/10.1145/3729260). Read Sections 1, 2, 5, and 6.
4. Chris Lattner, ["What Every C Programmer Should Know About Undefined Behavior"](https://blog.llvm.org/2011/05/what-every-c-programmer-should-know.html), LLVM Project Blog, 2011. In three parts.
5. John Regehr, ["A Guide to Undefined Behavior in C and C++"](https://blog.regehr.org/archives/213), 2010. In three parts.
6. Krister Walfridsson, ["Why undefined behavior may call a never-called function"](https://kristerw.blogspot.com/2017/09/why-undefined-behavior-may-call-never.html), 2017.
7. National Vulnerability Database, [CVE-2009-1897](https://nvd.nist.gov/vuln/detail/CVE-2009-1897). The report on the `tun` driver.
8. The Linux kernel, version 6.12, [Makefile](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/Makefile?h=v6.12).
9. Martin Uecker, ["Taming the Demons -- Undefined Behavior and Partial Program Correctness"](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n3128.pdf), WG14 paper N3128, 2023. On "time travel".
10. Android Open Source Project, ["UndefinedBehaviorSanitizer"](https://source.android.com/docs/security/test/ubsan).
11. Sándor Dargó, ["C++26: erroneous behaviour"](https://www.sandordargo.com/blog/2025/02/05/cpp26-erroneous-behaviour), 2025.
