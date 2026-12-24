# Chapter 17. Compiler construction

A compiler looks like magic: text goes in, and a fast program comes out. Inside, it is a chain of small translations, and none of them is mysterious. After this chapter, you can write each of them yourself, and in the lab you will.

There is a second reason to know them. Whoever designs a processor decides what a compiler must be able to do. Whoever writes fast programs must know what a compiler can see, and what it cannot.

By the end of this chapter, you can:

- cut a text into tokens, and turn tokens into a tree with the right order of operations
- write a program in a form in which each value is calculated once, and simplify it
- decide which values live in registers and which in memory
- write machine code with jumps whose targets are not yet known
- explain with numbers what an interpreter costs, and when a program should be translated while it runs
- say why you can trust a compiler, and where this trust ends

You need Chapters 8 to 11, 14, and 16.

## 17.1 From characters to tokens

### The stages

We follow one line through a whole compiler: `a + b * 2`.

<figure>
<img src="../figures/fig17-1.svg" width="700" alt="a + b * 2 as text, as five tokens, as a tree, as a list of five values, and as three RISC-V instructions.">
<figcaption><b>Figure 17.1</b> The same calculation in five forms. The front half knows the language, the back half knows the processor.</figcaption>
</figure>

The first half is called the **front end**. It reads the language, finds errors, and builds a form that the compiler can calculate with, the **intermediate representation**, IR. The second half, the **back end**, turns it into instructions. In between, the IR is improved.

This division has a practical reason. Suppose there are 10 languages and 6 kinds of processors. With a direct translation for each pair, one needs 60 compilers. With a common IR, one needs 10 front ends and 6 back ends. This is the idea behind LLVM. Clang (C and C++), Rust, Swift, and Julia all produce its IR, and a company with a new processor writes only one back end.

### Tokens

A **token** is the smallest unit with a meaning: a name, a number, an operator. The **lexer** reads the characters and forms tokens, and throws spaces and comments away.

How does it know where a token ends? The rule in C is: *take as many characters as possible.* So `a<<=b` is `a`, `<<=`, `b`, and not `a`, `<`, `<=`, `b`. The rule does not ask what would make sense later. `a+++b` becomes `a ++ + b`, which is fine. `a+++++b` becomes `a ++ ++ + b`, which is an error, although `a++ + ++b` would have been possible.

The advantage is that the lexer never needs to look at the rest of the program. It is also fast, and it must be. It is the only stage that touches each character, and a small C file can include 50,000 lines of header files.

### Check yourself

1. Cut into tokens: `x=y--->z;`
2. Why does `a / *p` need the space in C?

<details><summary>Answers</summary>

1. `x`, `=`, `y`, `--`, `->`, `z`, `;`. (Legal, if `y` is a pointer to a structure: use the old value, then move the pointer back.)
2. Without it, `/*` begins a comment. The longest token wins.

</details>

## 17.2 From tokens to a tree

### A grammar

The order of operations must come from somewhere. A **grammar** describes it with rules that name each other:

```text
sum     = product { ("+" | "-") product }
product = operand { ("*" | "/") operand }
operand = number | name | "(" sum ")" | "-" operand
```

The braces mean "any number of times". Read `a + b * 2` with it: a sum consists of products. The first product is `a`. After the `+` comes the product `b * 2`. So `*` is stronger than `+`, only because `product` stands *inside* `sum`. And parentheses begin again from the top.

### One function per rule

Now write a function for each rule. `sum` calls `product`, and `product` calls `operand`, which may call `sum` again. This is a **recursive descent** parser. GCC and Clang both work this way, by hand, not with a generator. The reasons are good error messages, and the many special cases of C and C++, which are easier to write in ordinary code. In a function written by hand, one knows what the user probably wanted to say. (GCC's was also faster than the generated one that it replaced in 2006.)

C has ten levels for operators with two sides, and thus ten nearly identical functions. A shorter form treats all of them with one function. It gets a number, the weakest operator that it may take:

```c
int expression(int least) {
    int left = operand();
    while (strength(next()) >= least) {
        op = take();
        int right = expression(strength(op) + 1);
        left = make(op, left, right);
    }
    return left;
}
```

This is **precedence climbing**. `strength` gives 0 for everything that is not such an operator, also for `)` and for the end of the text, so the loop stops there. Let us follow `a - b * 2 - c`, with strength 1 for `-` and 2 for `*`:

| call | sees | does |
|---|---|---|
| expression(1) | `a`, then `-` | calls expression(2) for the right side |
| expression(2) | `b`, then `*` | 2 ≥ 2: calls expression(3) |
| expression(3) | `2`, then `-` | 1 < 3: gives 2 back |
| expression(2) | `-` | makes `b * 2`. 1 < 2: gives it back |
| expression(1) | `-` | makes `a - (b * 2)`, and goes on with `- c` |

Figure 17.2 shows which part of the text each call reads.

<figure>
<img src="../figures/fig17-2.svg" width="680" alt="The text a - b * 2 - c. The call expression(1) covers all of it. Inside it, one call expression(2) covers b * 2, and a second one covers c. Inside the first of these, expression(3) covers only the 2. On the right, the tree: the second minus at the top, with the first minus and c below, then a and the multiplication, then b and 2.">
<figcaption><b>Figure 17.2</b> The calls for <code>a - b * 2 - c</code>, each with the part of the text that it reads, and the tree that they build.</figcaption>
</figure>

The `+ 1` makes the operators group from the left: the right side may not take an operator of the same strength. For operators that group from the right, such as `=` in C, one leaves it out.

### Meaning

After the tree is built, the compiler checks what the grammar cannot say: is the name declared, do the types fit, is this a place that can be assigned to? It also adds the conversions of Section 2.7. In C, one even needs this knowledge *during* parsing: `a * b;` is a multiplication, or the declaration of a pointer `b`, if `a` is a type.

### Check yourself

1. Change the grammar so that it also allows `2 ^ 3 ^ 2` = 2 ^ (3 ^ 2), stronger than `*`.
2. What does the function `expression` calculate for `8 - 4 - 2` if one forgets the `+ 1`?

<details><summary>Answers</summary>

1. `product = power { ("*" | "/") power }` and `power = operand [ "^" power ]`. The rule names itself on the right, so it groups from the right. (The brackets mean "perhaps once".)
2. The right side takes `4 - 2` as well: 8 - (4 - 2) = 6 instead of 2.

</details>

## 17.3 An intermediate form

### Each value once

One could walk through the tree and write instructions at once. Small compilers do that. But a tree is bad for improvements. If `a * b` occurs twice, the tree has two copies that know nothing of each other.

So compilers use a list in which each value gets its own name, and exactly one place in the list sets it:

```text
v0 = a
v1 = b
v2 = v0 * v1
v3 = v2 + v2
```

This is **static single assignment**, SSA. In ordinary C, one must ask at each use of `x` which of the assignments was the last. In SSA, there is only one. *Static* means: one place in the program *text*. In a loop, this place runs many times, and each round gives the name a new value. But within one round, a name cannot change between two uses.

### Loops need one more idea

A loop assigns to `s` again and again. How can there be a single assignment? At a place where two ways meet, SSA has a special value, **phi**: "take the one that belongs to the way by which we came". This is the inner part of a loop over an array, from Clang, slightly shortened:

```text
body:
  i   = phi [ 0, entry ], [ i2, body ]
  s   = phi [ 0, entry ], [ s2, body ]
  p   = getelementptr a, i     ; a + 4 * i
  x   = load p
  s2  = add x, s
  i2  = add i, 1
  end = icmp eq i2, n
  br end, exit, body
```

`s` is 0 in the first round and `s2` of the round before in all others. In the machine, there is no phi. It becomes a copy at the end of the round, or, better, nothing at all: `s` and `s2` get the same register. Figure 17.3 follows the values through three rounds.

<figure>
<img src="../figures/fig17-3.svg" width="680" alt="Left, the block entry leads to the block body, body leads back to itself or on to the block exit. Right, the values for the array 5, 7, 9. In round 1, i and s are 0, from entry. s2 is 5 and i2 is 1. In round 2, i and s take these values from body: 1 and 5. s2 becomes 12. In round 3, s is 12 and s2 is 21.">
<figcaption><b>Figure 17.3</b> The loop as basic blocks, and its values for the array 5, 7, 9. In round 1, phi takes the value from <code>entry</code>. After that, it takes the one from the round before.</figcaption>
</figure>

With several phis, the copies belong together, as if all happened at the same moment. Take a loop that exchanges two values, `a = phi […, b]` and `b = phi […, a]`. If the copy `a = b` runs first, the old `a` is lost, and `b = a` copies the wrong value. So the compiler must choose the order of the copies, and for a real exchange, it needs a third register. Real compilers have had errors in exactly this place.

A list of instructions without a jump in the middle, such as `body`, is a **basic block**. The blocks and the jumps between them form the **control-flow graph**.

### Improvements

With SSA, the classic improvements become short programs:

- **Constant folding.** If all operands are numbers, calculate now. (With the rules of the *target*, not of the compiler's own processor.)
- **Rules of calculation.** x + 0 = x, x · 1 = x, x · 0 = 0, x · 8 = x << 3, x - x = 0, x ^ x = 0.
- **Value numbering.** Before a value is added, look for one with the same operation and the same operands. If it exists, use it. (For `+` and `*`, exchanged operands are the same, so sort them first.) This is legal because no name changes in between. In a program with branches, there is one more condition: the earlier calculation must lie on *every* way to the new one. One says that its block **dominates** the other. In `if (c) x = a / b; y = a / b;`, the first quotient may not be used for `y`, since on the other way it does not exist.
- **Dead code.** Begin at the result and mark everything that is needed. Throw the rest away.

Each step makes new work for the others. In `(a - a) * b + c`, the first rule gives 0 · b, the second one 0 + c, the third one c, and then `a` and `b` are dead. This is why real compilers run through dozens of such **passes**, some of them several times. Figure 17.4 shows the list after each step.

<figure>
<img src="../figures/fig17-4.svg" width="680" alt="The list for (a - a) * b + c after each step. First v1 = v0 - v0 becomes 0. Then v3 = v1 * v2 becomes 0. Then v5 = v3 + v4 becomes v4. At the end, only v4 = c is needed, and the other values are crossed out.">
<figcaption><b>Figure 17.4</b> The list for <code>(a - a) * b + c</code>. Each rule changes one line, and only then does the next rule fit.</figcaption>
</figure>

The most important improvement is not in this list: **inlining** (Section 16.3). It is not so valuable because it saves a call. It brings two functions into one list, and there, all the other rules find something.

### Loops

Most of the time is spent in loops, so they get special care. Two improvements are always made:

- **Move out what does not change.** In `for (…) s += a[i] * (x / y);`, the quotient is the same in each round. It is calculated once, in front of the loop. (But only if this cannot do harm. See question 11 of the quiz.)
- **Replace a multiplication by an addition.** The address of `a[i]` is `a + 4 * i`. In the next round, it is 4 larger. So one moves a pointer by 4 each time, and often `i` disappears completely. This is why you rarely see `slli` in the machine code of a simple loop.

Both need the same fact: which values change in the loop, and how? In SSA, this is easy to read. What is defined outside does not change. And `i = phi [0], [i + 1]` is a counter with step 1.

### What must not be changed

An improvement must keep what can be observed (Chapter 7). For integers, `x * 0` is 0. For floating point, it is not, because of NaN, infinity, and -0 (Section 5.6). Two loads from the same address are the same value only if no store in between can change it. That is the hard question of the whole business, and often the answer must be "perhaps". You know the consequences from Section 16.3.

### Check yourself

1. Write `(a + b) * (b + a)` as a list, and simplify it.
2. May a compiler replace `x / 2` by `x >> 1` for an `int`?

<details><summary>Answers</summary>

1. v0 = a, v1 = b, v2 = v0 + v1; the second sum is the same after sorting; v3 = v2 * v2. Four values instead of seven.
2. Not in general: -3 / 2 = -1, but -3 >> 1 = -2. It must first add 1 if x is negative. If it knows that x is not negative, it may.

</details>

## 17.4 Registers

### Many values, few registers

The list has as many values as it likes. The processor has 31 registers, of which some are taken. A value needs a register from its calculation to its last use. In between, it is **live**.

<figure>
<img src="../figures/fig17-5.svg" width="560" alt="Seven values as horizontal bars from their calculation to their last use, with the register of each one: a 0, b 1, a plus b 0, c 1, d 2, c plus d 1, product 0.">
<figcaption><b>Figure 17.5</b> The live ranges of the seven values of <code>(a + b) * (c + d)</code>. At no moment are more than three of them live, so three registers are enough.</figcaption>
</figure>

For a straight list, this is found in one pass from the back. With loops, one needs a small calculation that is repeated until nothing changes. For each block:

- live at the end = everything that is live at the beginning of one of the following blocks
- live at the beginning = what the block uses before it sets it, and what is live at the end and not set in the block

*Example:* a loop `body` with `s = s + x; i = i + 1; if (i < n) goto body;`, and then a block `exit` that uses only `s`. (Here with ordinary variables.) Begin with empty sets.

| round | live at the end of `body` | live at its beginning |
|---|---|---|
| 1 | from `exit`: s. From `body` itself: nothing yet. {s} | uses s, x, i, n: {s, x, i, n} |
| 2 | now `body` adds all four: {s, x, i, n} | {s, x, i, n} |
| 3 | nothing changes: ready | |

The first round alone would have said that `x` is dead at the end of the block, and its register would have been given away. In the second round of the program, the value would be gone. The sets can only grow, so this always ends.

### Choose

**Linear scan** goes through the list from top to bottom. At each new value:

1. Registers whose value has been used for the last time become free.
2. If one is free, take it.
3. If not, one value must live in memory. This is called **spilling**. Compare all values in registers *and the new one*, and choose the one that is needed for the longest time from now on, since it would block a register the longest. If it is an old one, it lives in memory for its whole life, and the new value takes its register.

For a straight list and whole ranges, this gives the fewest spilled values possible. (The best rule for memory pages has the same form: give up what is needed latest, Section 31.6.) A real compiler counts differently. A value that is used in an inner loop costs a load in each round. So it weighs each use by how often it is probably executed.

**Graph coloring** is the older and more thorough method. Draw a point for each value, and a line between two if they are live at the same time. Now give each point one of *k* colors, so that connected points have different ones. In 1981, Gregory Chaitin and others at IBM showed that this describes the problem exactly, for general programs with whole ranges. Whether *k* colors are enough is an NP-complete question for graphs in general: no fast method is known that always answers it. So one uses rules of thumb. Around 2005, several groups noticed that programs in SSA form give only graphs of a simple kind, which can be colored quickly. What remains hard is to choose what to spill, and to avoid copies. Figure 17.6 shows both methods for the seven values of Figure 17.5.

<figure>
<img src="../figures/fig17-6.svg" width="680" alt="Left, a graph with a point for each of the seven values and a line between two that are live together: v0 and v1; v2 with v3, v4, and v5; v3 and v4. The triangle v2, v3, v4 needs three colors. Right, linear scan with two registers. When v4 is calculated, both are taken. v2 is needed the longest, so it lives in memory, and v4 takes its register.">
<figcaption><b>Figure 17.6</b> Left: three values that are all connected need three colors. Right: with two registers, linear scan gives up <code>v2</code>, which is needed the longest.</figcaption>
</figure>

How much does the difference matter? Massimiliano Poletto and Vivek Sarkar presented linear scan in 1999. In seven of nine larger benchmarks, the programs were at most 12% slower than those made with graph coloring. In the other two, they were 18% and 43% slower. The allocation itself was up to several times faster, and over 600 times faster for artificial programs with 512 values live at the same time. They measured small and medium programs on two kinds of processors, SPARC and Alpha, both with rather many registers. With few registers, the choice is more important.

### Choosing instructions

At the end, values become instructions. Often there are several possibilities. `a + 5` is one `addi`, and the value 5 needs no register. `x * 9` can be a shift and an addition, on RISC-V with Zba a single `sh3add`. For x86, a load and an addition may become one instruction. The compiler covers the list with patterns and takes the cheapest cover. This is where the knowledge of Chapter 8 becomes a table in a program.

Then the instructions are put into a good order, so that a load is not followed directly by its use (Section 23.3). These two steps disturb each other. A better order often makes values live longer, and thus needs more registers. There is no perfect sequence of the two. Compilers usually order, allocate, and then order once more.

### What a designer of processors learns from this

A compiler can only use what fits its patterns. It loves many equal registers. It hates a register with a special task, since a value must then be moved there and another one must get out of the way. An instruction with two results does not fit into a list in which each entry is one value. An instruction that does five things at once is found only if the program contains exactly these five things in a form that the compiler recognizes.

This was one of the main arguments for RISC. John Cocke's group at IBM built the 801 together with its compiler (Section 8.1), and Chaitin's coloring was made for exactly this machine. The question "How will the compiler find this instruction?" belongs in every proposal for a new one, together with the questions of Section 13.6.

### Check yourself

1. In which order should `(a + b) * (c + d)` be calculated on a machine with two registers, without memory? The machine can add a variable from memory directly.
2. A function has 40 values that are all live at the same time, and 28 registers. How many are spilled? Which ones do you choose?

<details><summary>Answers</summary>

1. r0 = a; r0 = r0 + b; r1 = c; r1 = r1 + d; r0 = r0 * r1. Two registers are enough, because `b` and `d` never get their own.
2. At least 12. Those that are used least often, counted with the loops: a value that is only read once at the end of the function is a good choice.

</details>

## 17.5 Machine code

### A jump to an unknown place

For a loop or an `if`, the compiler writes a jump forward before it knows how long the skipped part will be. The solution is **backpatching**: leave a gap, remember its place on a stack, and fill it when the target is reached. The stack fits because loops are nested. The last one opened is the first one closed. Figure 17.7 shows this for the loop `[>+]` of the language that comes next.

<figure>
<img src="../figures/fig17-7.svg" width="680" alt="The program [&gt;+]. Left, after the opening bracket: the branch at address 0x04 has a gap for its distance, and the stack holds 0x04. Right, at the closing bracket: 0x04 is taken from the stack, the branch back gets -20, and the gap is filled with +28, the distance to 0x20.">
<figcaption><b>Figure 17.7</b> Backpatching. The branch at 0x04 is written with a gap. At the closing bracket, the target 0x20 is known, and the distance +28 goes into the gap.</figcaption>
</figure>

The language Brainfuck is made for practice. It has eight commands, and only two of them jump:

| command | meaning | RV32I (pointer in `s0`) |
|---|---|---|
| `>` `<` | one cell to the right, to the left | `addi s0, s0, ±1` |
| `+` `-` | cell plus 1, minus 1 | `lbu t0`, `addi`, `sb t0` |
| `.` `,` | write, read | a call to the outside |
| `[` | if the cell is 0, go behind the matching `]` | `lbu t0`, `beqz t0, …` |
| `]` | if the cell is not 0, go back behind the `[` | `lbu t0`, `bnez t0, …` |

Even here, improvements are worth it. Sixteen times `+` becomes one `addi` with 16. The loop `[-]` counts a cell down to 0, and becomes one `sb zero`.

### Too far

There is a trap. A branch in RISC-V reaches only ±4 KiB (Section 9.1). If the loop is longer, the compiler must write

```text
      bnez t0, near      # the opposite condition
      j    far           # reaches 1 MiB
near:
```

But when the compiler writes the first instruction, it does not know the distance yet. And if it uses the long form, all distances around it grow, and perhaps another branch no longer reaches. One can always leave room for two instructions. That is simple and wastes space. Or one begins with all branches short, makes those longer that do not reach, and repeats this until nothing changes. This is guaranteed to end, because branches only grow. It is called **branch relaxation**. Assemblers do it, too. (The linker does the opposite: it begins with long forms and shortens them, Section 14.4.)

### Check yourself

1. Why is a stack enough for the open loops, but not for `goto`?
2. Translate `[->+<]` with the table, with all improvements. How many instructions run per round? What does the loop calculate?

<details><summary>Answers</summary>

1. The targets of `goto` are not nested. One needs a table: for each name, its place, or a list of the gaps that wait for it.
2. `lbu, beqz`; in the loop `lbu, addi, sb` (-1), `addi` (>), `lbu, addi, sb` (+1), `addi` (<), `lbu, bnez`: 10 instructions per round. It adds the cell to its right neighbor and clears it. (So a clever compiler makes one addition out of the whole loop.)

</details>

## 17.6 Interpreters and compilers at run time

### Five ways to calculate the same

A program need not become machine code. An **interpreter** reads a form of the program and does what it says. We let one line, `x = (x * 3 + i) ^ (x >> 5)`, be calculated a million times in five ways:

A walk through the tree calls one function per node. The second way is **stack code** (Section 13.1 has more about it): a number or a variable is put on a stack, and an operation takes the upper two values and puts the result back. `a + b * 2` becomes `push a; push b; push 2; mul; add`. This is the tree, written with each operation *after* its operands. One loop executes it:

```c
uint32_t bytecode(const uint8_t *p, const uint32_t *var) {
    uint32_t s[16], *t = s;
    for (;;) switch (*p++) {
    case NUM: *t++ = *p++; break;
    case VAR: *t++ = var[*p++]; break;
    case ADD: t--; t[-1] += *t; break;
    case MUL: t--; t[-1] *= *t; break;
    case XOR: t--; t[-1] ^= *t; break;
    case SHR: t--; t[-1] >>= *t; break;
    default: return t[-1];
    }
}
```

Figure 17.8 shows the stack after each operation.

<figure>
<img src="../figures/fig17-8.svg" width="680" alt="The stack while a + b * 2 runs with a = 3 and b = 4. After push a: 3. After push b: 3, 4. After push 2: 3, 4, 2. After mul: 3, 8. After add: 11.">
<figcaption><b>Figure 17.8</b> The stack code of <code>a + b * 2</code> with <i>a</i> = 3 and <i>b</i> = 4. <code>mul</code> and <code>add</code> take the upper two values and put one back.</figcaption>
</figure>

The other three ways are machine code.

**Table 17.1** One round of the calculation, on an Apple laptop. For the machine code, a program writes Arm instructions into memory and starts them.

| method | ns |
|---|---|
| walk through the tree, one call per node | 13 |
| stack code in a loop with `switch` | 10.9 |
| machine code, all values on a stack in memory (25 instructions) | 6.6 |
| machine code with registers (8 instructions) | 1.5 |
| Clang `-O2` | 1.2 |

<figure>
<img src="../figures/fig17-9.svg" width="680" alt="Five bars in nanoseconds per round. Interpreters: walk through the tree 13, stack code 10.9. Machine code: with a stack in memory 6.6, with registers 1.5, from Clang -O2 1.2. From stack code to simple machine code, the factor is 1.6. From there to registers, it is 4.4.">
<figcaption><b>Figure 17.9</b> The times of Table 17.1. The step to registers is the largest one.</figcaption>
</figure>

Look at the jumps in this table (Figure 17.9). From the interpreter to simple machine code: factor 1.6. From there to registers: factor 4.4. *In this program, the largest gain comes from the allocation of registers.* Each round needs the result of the one before, and on the stack this result makes a detour through memory. In a program with other habits, the translation itself brings more. A compiler for Brainfuck that keeps every cell in memory was still 6 times as fast as a good interpreter on the same laptop.

Both machine programs were produced by 40 lines of C, at run time, in less than 0.05 milliseconds. After a few thousand rounds, this is paid back.

### Translate while running

A **just-in-time compiler** (JIT) translates the program while it runs. This has a price, since the user waits for it. So it pays to translate only what runs often. Systems therefore have several stages. The JavaScript engine V8 in Chrome has four: an interpreter; Sparkplug, which translates almost without improvements; Maglev, which uses SSA and a fast register allocation; and TurboFan, which tries everything. According to V8's own report (2023), Maglev compiles about 10 times more slowly than Sparkplug, and 10 times faster than TurboFan.

A JIT also has an advantage over a normal compiler. *It has seen the program run.* If `x + y` has added two small integers a thousand times, it writes code for integers, with a short check in front. If the check fails one day, the engine goes back to the interpreter in the middle of the function. This is **deoptimization**. An ordinary compiler can only get this knowledge from a profile of an earlier run (Section 16.2).

There are two costs that one easily forgets. Memory in which one can write code and then execute it is what an attacker wishes for. So systems demand that a page is writable *or* executable, never both at the same moment. Apple's system forbids it completely to most apps on the iPhone. And on many processors, the instruction cache does not notice that the code has changed. On RISC-V, one needs `fence.i`, and it works only for the core that executes it (Section 10.9). If one thread translates and another one executes, every core that will run the code must do it. On Linux, the program asks the kernel for this.

### What do improvements bring?

**Table 17.2** Four small programs, Clang on an Apple laptop, milliseconds

| program | `-O0` | `-O1` | `-O2` | `-O3` |
|---|---|---|---|---|
| multiply two matrices, 200 × 200 | 8.8 | 4.6 | 4.6 | 4.6 |
| insertion sort, 4,000 numbers | 4.4 | 1.5 | 1.5 | 1.5 |
| 200,000 insertions into a tree | 40 | 32 | 32 | 32 |
| count words in 1 MB | 3.1 | 1.3 | 1.3 | 1.3 |

The first step brings a factor of 2 to 3, mostly from registers, as above. The next steps bring nothing *here*. (With integers, vectors would help. A sum of floating-point numbers must not be reordered, Section 16.4.) The tree hardly changes, because it waits for memory, and the compiler does not change where data lie. This is the usual picture. Todd Proebsting estimated in 1998, from a factor of about 4 in 36 years of research, that compilers double the speed of programs every 18 years. Machines did it in 18 months at that time. What remains is: *the compiler does the small things reliably, and the data structure is your job.*

### Check yourself

1. A function takes 100 µs in the interpreter and 10 µs as good machine code. The translation takes 5 ms. After how many calls does it pay?
2. Why does a JIT compile in a separate thread?

<details><summary>Answers</summary>

1. 90 µs are saved per call: 5,000 / 90 = 56 calls.
2. The program goes on in the interpreter in the meantime, and the user sees no pause. This needs a second core, and the result comes a little later.

</details>

## 17.7 Trust

### Errors in compilers

You will blame the compiler ten times, and nine times it will be you, mostly because of undefined behavior (Chapter 7). But the tenth time exists. In 2011, Xuejun Yang, Yang Chen, Eric Eide, and John Regehr presented Csmith, a program that writes random C programs without undefined behavior. They compiled each one with several compilers and compared the results. If two differ, at least one compiler is wrong. They reported more than 325 errors, and *every* compiler they tested was among them. The limit of the method is that it finds only errors in what the generator can write.

The lab tests your compiler in the same way: random programs, and a second, slow method that is simple enough to be believed.

One can go further. CompCert is a C compiler whose core was *proved* correct with a computer. Csmith found errors in it as well, but only in the parts that had not been proved. The price is less speed, and years of work. The control of emergency generators in nuclear power plants is an example of where this pays (2017).

### A compiler that compiles itself

Many C compilers are written in C or C++, and translate themselves. So who compiles the first one? One starts with a simpler compiler, or one on another machine. This is **bootstrapping**. With three stages, one gets a strong test: the old compiler translates the new source, giving stage 1. Stage 1 translates the same source, giving stage 2, and stage 2 gives stage 3. Stages 1 and 2 may differ, because different compilers wrote them. But both are translations of the *same source*. If both are correct, they behave alike, so from the same input they must write the same bytes: stage 2 equals stage 3. GCC makes this comparison in its normal build. It is a strong test, not a proof. An error in a part that the compiler's own source never uses stays hidden. Figure 17.10 shows the three stages.

<figure>
<img src="../figures/fig17-10.svg" width="680" alt="One source text goes into three compilers in a row. The old compiler makes stage 1 from it, stage 1 makes stage 2, and stage 2 makes stage 3. Stages 1 and 2 may differ. Stages 2 and 3 must have the same bytes.">
<figcaption><b>Figure 17.10</b> A compiler that translates itself. Stages 2 and 3 come from the same source and from two compilers that should behave alike.</figcaption>
</figure>

Does that prove the compiler honest? No. In his Turing Award lecture of 1984, Ken Thompson described a compiler that recognizes two programs: the login program, into which it builds a back door, and *itself*, into which it builds this trick again. After one round, the source code can be clean. The back door lives only in the binary, and every new compiler made with it gets it, too. All stages are the same, bit for bit.

There is a defense by David Wheeler (2005): translate the source of the compiler with a second, independent compiler, and let the result translate the source again. If the outcome is equal to the suspicious binary, it corresponds to the source, unless both compilers have the same trick. This works only if builds are exactly **reproducible**: no date in the file, no random order. Debian and others have made this their goal, for reasons of security.

### Check yourself

1. Why must Csmith avoid undefined behavior?
2. Stages 2 and 3 differ in one byte: the compiler writes the time of the build into the file. What do you do?

<details><summary>Answers</summary>

1. With it, two correct compilers may give different results. The comparison would prove nothing.
2. Remove the time from the output, or take it from a fixed value, such as the date of the last change in the source. Otherwise one gets used to differences, and a real one is overlooked.

</details>

## Summary

- A front end knows the language, a back end the processor. An intermediate form lies between them.
- The lexer takes the longest token. The parser gets the order of operations from the grammar.
- In SSA, each name is assigned once. So equal operations on equal names are equal values, wherever the first one is certain to have run.
- A value needs a register from its calculation to its last use. Linear scan is simple and nearly as good as graph coloring.
- Jumps forward are filled later. Branches that do not reach become two instructions.
- In our example, registers brought most of the speed, and the interpreter cost a factor of about 9.
- Random tests find errors in all compilers. Equal stages do not prove honesty.

This chapter leaves out parser generators and the theory of grammars, the calculation of where phis must stand, block parameters (another way to write phis), improvements of whole loops (exchange, tiling, vectors: Sections 28.2 and 39.7), exceptions, garbage collection, and debugging information. The parts of an ELF file are in Chapter 14.

## Lab 17. A compiler in four parts

The files are in [lab-17.zip](https://leorium.com/arch/downloads/lab-17.zip). Start with `compiler.h`. `sh run.sh` runs 21 tests.

1. **Predictions.** Answer the six questions in `predict.h` on paper.
2. **From text to values.** Write `parse` in `parse.c`. The list is the tree and the intermediate form in one.
3. **The optimizer.** Write `simplify` in `simplify.c`. The tests check the five promises in `compiler.h`, and compare results for random programs.
4. **Registers.** Write `allocate` in `allocate.c`. The tests search for the best answer by trying everything.
5. **A compiler for Brainfuck.** Write `compile` in `bf.c`. The tests execute your machine code in a small RV32I processor, and count the instructions.
6. **Without points: look at a real one.** Put `int f(int a, int b) { return a * b + b * a; }` in a file, and look at `clang -O0 -S -emit-llvm -o - f.c` and the same with `-O1`. Find each improvement of Section 17.3.

<details><summary>Hints</summary>

- `parse`: write `operand` first, with numbers only. Then add the loop of precedence climbing.
- `simplify`: build a second list. A function `make(op, a, b)` applies the rules, and otherwise looks for an equal value before it adds one. For each old value, remember its new index.
- `allocate`: calculate the last use of every value first.
- `compile`: write small functions that build one instruction each. Test them with `.` before you begin with loops.
- Long jumps: always leave room for two instructions at `[`.

</details>

## Quiz 17

Allow 70 minutes, on paper, without a computer. Questions 9 to 12 are of the kind that a graduate course asks.

1. Cut into tokens by the rule of C: `if(a&&&b)x>>=1;`
2. Draw the tree of `a - b / c - d`, and write the stack code.
3. Which calls of `expression` happen for `a * b + c`? (Strength 2 for `*`, 1 for `+`.)
4. Write as a list and simplify: `(a * 4 + 0) - (4 * a)`.
5. A list has the values v0 = a, v1 = b, v2 = v0 + v1, v3 = v2 * v0, v4 = v3 - v1. Until when is each one live? How many registers are needed?
6. Translate `+++[>++<-]` with the table of Section 17.5 and contraction. How many instructions are in the program? How many run? (Count one instruction for each branch, and none for the end.)
7. Bytecode of a program has 12 operations per round. The interpreter needs 5 cycles per operation for reading and jumping, and 1 for the work. Machine code needs 1.5 instructions per operation, at 3 instructions per cycle. What is the ratio?
8. In SSA, why does value numbering need no check whether an operand has changed in between? For which operation is the statement wrong all the same?
9. **An allocator under pressure.** A loop runs 1,000 times. In it, 10 values are live. Another 6 values are set before the loop and used once after it. There are 12 registers. (a) Linear scan with the rule "the latest end is spilled": which values go to memory? What does this cost? (b) Now assume that the 6 values are also used once in every round, and that 4 of the 10 are only carried through the loop and used directly after it, before the 6. What does the rule choose, and what does it cost? What must an allocator know? (c) What is the idea of cutting a live range into pieces? (d) A colleague spills to a vector register instead of to memory. When is this good?
10. **An option for the JIT.** An engine has an interpreter (100 ns per call of a function) and two compilers: fast (0.1 ms, then 20 ns per call) and good (2 ms, then 8 ns per call). (a) After how many calls does each one pay against the interpreter? (b) After how many calls is the good one better than the fast one? (c) The number of future calls is unknown. A simple rule is: translate when as much time has been spent in the lower stage as the translation costs. Show that one then never needs more than about twice the time of the best decision, for one compiler. (d) The good compiler assumes that a value is an integer. In 0.01% of the calls, this is wrong and costs 10 µs. Is it still worth it?
11. **A wrong optimization.** A compiler moves `x / n` out of a loop, because neither `x` nor `n` changes in it: `for (i = 0; i < m; i++) if (n != 0) s += x / n;` (a) What can happen on x86? On RISC-V? (b) What condition must hold for moving an operation in front of a branch? (c) Which of these may be moved in any case: addition, load, floating-point division (with standard settings), a call? (d) How would you have found this error by random tests? What must the generator be able to produce?
12. **A compiler for a new accelerator.** A startup has a chip with 16 vector units and 1 MB of memory on the chip, managed by the program. It wants to run models from PyTorch. (a) Why does it use an existing IR and not its own language? (b) Which tasks of this chapter return, and in what form: registers, spilling, order of instructions? (c) The IR of LLVM knows only loads, additions, and jumps. Why is this too low as the only form for matrices? (d) The compiler supports 180 of 200 operations. Why can this be worth almost nothing? What is the usual way out, and its price?

<details><summary>Answers</summary>

1. `if` `(` `a` `&&` `&` `b` `)` `x` `>>=` `1` `;`: 11 tokens.
2. ((a - (b / c)) - d). push a; push b; push c; div; sub; push d; sub.
3. expression(1) reads `a`, sees `*` (2 ≥ 1), calls expression(3). This reads `b`, sees `+` (1 < 3), returns. Makes a * b. Sees `+`, calls expression(2), which reads `c`. Three calls.
4. v0 = a, v1 = 4, v2 = v0 * v1, plus 0, ... The product becomes a << 2, the sum with 0 disappears, the second product is the same value, and x - x = 0. One value remains: 0.
5. v0 until v3, v1 until v4, v2 until v3, v3 until v4, v4 until the end. After v2 is calculated, v0, v1, and v2 are live: three registers.
6. `lbu, addi, sb`; `lbu, beqz`; `addi`; `lbu, addi, sb`; `addi`; `lbu, addi, sb`; `lbu, bnez`: 15 instructions. 5 + 3 · 10 = 35 run.
7. 72 cycles against 12 · 1.5 / 3 = 6: a factor of 12.
8. Each name is set once. So equal names have equal values, as long as both uses lie in the same round of a loop. Wrong for a load: the memory can change without a name changing. (The same holds for calls.)
9. (a) The 6 values with the latest ends: at 16 values and 12 registers, 4 of the 6 are spilled. 4 stores before, 4 loads after the loop: nothing, compared with 1,000 rounds. (b) The 6 still end last, so 4 of them go to memory, and each costs a load in every round: 4,000 loads. The 4 idle values would have cost 4 stores and 4 loads. The end of a range says nothing about the cost. An allocator must weigh the uses by their frequency: loop depth, or a profile. (c) A value can live in a register in one part of the program and in memory in another: store before the loop, load after it. Then a value blocks a register only where it is used. (d) If moving between the two kinds of registers is faster than a store and a load, and vector registers are free. Not in a function that calls others, if these registers are not saved.
10. (a) Fast: 100,000 / 80 = 1,250 calls. Good: 2,000,000 / 92 = 21,739. (b) 0.1 ms + 20n = 2 ms + 8n: n = 158,333. (c) Let the compilation cost C. If the calls end before C is spent in the interpreter, the rule was the best decision. Otherwise it has cost C in the interpreter, C for compiling, and *r* fast calls. The best decision cannot be cheaper than C plus *r* fast calls: compiling at once costs that or more, and interpreting everything costs C plus *r* slow calls. So the rule loses at most C, and the best costs at least C: at most twice. The worst case is a function that is never called again after its translation: 0.2 ms instead of 0.1 ms. (d) On average, 0.0001 · 10,000 = 1 ns per call: 9 instead of 8 ns. Yes. (But not at 1%: 100 ns.)
11. (a) With n = 0, the test in the loop had protected the division. On x86, the moved division traps, and the program ends. On RISC-V, it gives -1 and never traps, and the value is not used: harmless. (b) The operation must be harmless when it is executed too often: no trap, no visible effect, no undefined behavior in the IR. Or it must be certain that it would be executed anyway. (c) Addition: yes. Load: no, the address could be invalid. Floating-point division: yes, it gives infinity or NaN, except for the flags. Call: only if the function is known to have no effects and to come back. (d) A program with a division behind a test of the divisor, in a loop, with 0 as a possible value. A generator that avoids undefined behavior by making every divisor nonzero, `x / (n | 1)`, never finds it.
12. (a) The front ends exist already, and so do many improvements, tools, and people who know them. (b) The 1 MB takes the place of the registers: which matrix is there at which time? Spilling is a transfer to the large memory, and costs thousands of cycles. The order of operations decides how much must be held, and transfers should run at the same time as calculations. (c) It is no longer visible that three nested loops are a matrix product. Cutting the matrices into blocks that fit (Section 28.2), and combining an operation with the following one, are simple on the level of whole operations and very hard afterward. So one uses several levels, for example with MLIR. (d) One missing operation in the middle of a model stops it. The way out is to run this operation on the CPU. Then the data go back and forth, and the transfer can cost more than the accelerator gains.

</details>

If you missed question 1, go back to Section 17.1; 2 or 3: 17.2; 4 or 8: 17.3; 5 or 9: 17.4; 6: 17.5; 7 or 10: 17.6; 11: 17.3 and 17.7; 12: 17.1 and 17.4.

## Key terms

| Term | 中文 | Meaning |
|---|---|---|
| front end, back end | 前端、後端 | the part that knows the language, and the part that knows the processor |
| intermediate representation, IR | 中間表示 | the form on which a compiler works between the two |
| token | 詞彙單元 | the smallest unit of a program text with a meaning |
| lexer | 詞法分析器 | turns characters into tokens |
| parser | 語法分析器 | turns tokens into a tree |
| grammar | 文法 | rules that describe all legal programs |
| recursive descent | 遞迴下降 | a parser with one function per rule |
| precedence climbing | 優先順序爬升 | one function for all operators with two sides |
| static single assignment, SSA | 靜態單一賦值 | a form in which each name is assigned exactly once |
| basic block | 基本區塊 | a list of instructions without a jump in or out in the middle |
| constant folding | 常數摺疊 | calculating at compile time |
| value numbering | 值編號 | finding values that are calculated twice |
| liveness | 活躍性 | a value will still be needed |
| spilling | 溢出 | keeping a value in memory for lack of registers |
| linear scan | 線性掃描 | register allocation in one pass over the live ranges |
| graph coloring | 圖著色 | register allocation by giving neighbors different colors |
| backpatching | 回填 | filling in a jump target later |
| interpreter | 直譯器 | a program that carries out another one step by step |
| just-in-time compiler, JIT | 即時編譯器 | translates while the program runs |
| deoptimization | 去最佳化 | going back to slower code when an assumption fails |
| bootstrapping | 自舉 | building a compiler with itself |
| reproducible build | 可重現建置 | the same source always gives the same file, bit for bit |

## References

1. Massimiliano Poletto and Vivek Sarkar, "Linear Scan Register Allocation", *ACM Transactions on Programming Languages and Systems* 21(5), 1999, pp. 895–913. [doi:10.1145/330249.330250](https://doi.org/10.1145/330249.330250). Worth reading in full: it has 19 pages, and your `allocate.c` is its core.
2. Ken Thompson, "Reflections on Trusting Trust", *Communications of the ACM* 27(8), 1984, pp. 761–763. [doi:10.1145/358198.358210](https://doi.org/10.1145/358198.358210). Worth reading in full: 3 pages.
3. Gregory J. Chaitin, Marc A. Auslander, Ashok K. Chandra, John Cocke, Martin E. Hopkins, and Peter W. Markstein, "Register Allocation via Coloring", *Computer Languages* 6(1), 1981, pp. 47–57. [doi:10.1016/0096-0551(81)90048-5](https://doi.org/10.1016/0096-0551%2881%2990048-5).
4. Ron Cytron, Jeanne Ferrante, Barry K. Rosen, Mark N. Wegman, and F. Kenneth Zadeck, "Efficiently Computing Static Single Assignment Form and the Control Dependence Graph", *ACM Transactions on Programming Languages and Systems* 13(4), 1991, pp. 451–490. [doi:10.1145/115372.115320](https://doi.org/10.1145/115372.115320). The construction of SSA.
5. Xuejun Yang, Yang Chen, Eric Eide, and John Regehr, "Finding and Understanding Bugs in C Compilers", *PLDI 2011*, pp. 283–294. [doi:10.1145/1993498.1993532](https://doi.org/10.1145/1993498.1993532).
6. David A. Wheeler, "Countering Trusting Trust through Diverse Double-Compiling", *ACSAC 2005*, pp. 33–48. [doi:10.1109/csac.2005.17](https://doi.org/10.1109/csac.2005.17).
7. Toon Verwaest, Leszek Swirski, Victor Gomes, Olivier Flückiger, Darius Mercadier, and Camillo Bruni, ["Maglev - V8's Fastest Optimizing JIT"](https://v8.dev/blog/maglev), V8 blog, December 5, 2023.
8. Todd Proebsting, ["Proebsting's Law: Compiler Advances Double Computing Power Every 18 Years"](https://proebsting.cs.arizona.edu/law.html), web page.
