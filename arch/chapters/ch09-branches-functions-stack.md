# Chapter 9. Branches, functions, and the stack

So far, every routine ran from its first instruction to its last. Real programs choose, repeat, and call each other. All of that comes down to one ability: changing the `pc`. This chapter covers the eight instructions of RV32I that do it, and the agreement among programmers and compilers that makes functions work together.

This is also where C stops being mysterious. After this chapter you know what `if`, `while`, a call, a local variable, and recursion are to the machine.

By the end of the chapter you should be able to:

- translate `if`, `else`, `&&`, and loops into branches;
- count the instructions of a loop;
- say what happens to `ra`, `sp`, and the `s` registers during a call;
- write a function that calls other functions, and one that calls itself;
- draw the stack at any moment of a running program;
- find violations of the calling convention, a common bug in handwritten assembly;
- decide with numbers whether a branch or a select is better;
- say how structures, 64-bit values, and `printf` arguments travel, and what that costs;
- explain how debuggers and profilers walk the stack, how attackers use it, and what the defenses can and cannot do.

You need Chapter 8, and the call stack of Section 4.2.

## 9.1 Conditional branches

A **branch** compares two registers. If the condition is true, the processor continues at a different place, and the branch is **taken**. If not, it continues with the next instruction.

**Table 9.1** The six branches of RV32I.

| instruction | taken if | instruction | taken if |
|---|---|---|---|
| `beq a,b,L` | `a == b` | `bne a,b,L` | `a != b` |
| `blt a,b,L` | `a < b`, signed | `bge a,b,L` | `a >= b`, signed |
| `bltu a,b,L` | `a < b`, unsigned | `bgeu a,b,L` | `a >= b`, unsigned |

`L` is a **label**, a name for a place in the code. The assembler replaces it with the distance from the branch to that place. A label may be defined only once in a file. The exception is a number, such as `1:`, which may be reused: `1f` means the next `1:` forward, and `1b` the last one backward. A branch can reach about 4 KiB in each direction. If the place is farther away, the assembler turns the condition around and jumps over a `j`: `beq a0,a1,far` becomes `bne a0,a1,1f`, `j far`, `1:`. That reaches 1 MiB and costs one more instruction.

There is no "greater than", because swapping the operands of `blt` does the same. The assembler offers it as a pseudo-instruction: `bgt a,b,L` becomes `blt b,a,L`, and `ble` becomes `bge` in the same way. Comparisons with zero have short names too, such as `beqz`, `bnez`, `bltz`, and `bgez`. They use `x0`.

To jump always, write `j L`.

### If and else

```c
int max(int a, int b) {
    if (a < b) a = b;
    return a;
}
```

A branch *skips* code, so it needs the opposite of the condition in C:

```asm
    bge  a0, a1, done    # skip the next line if a >= b
    mv   a0, a1          # a = b
done:
    ret
```

The opposite of `<` is `>=`, not `>`. The pairs are `beq`/`bne`, `blt`/`bge`, and `bltu`/`bgeu`.

With `else` there are two pieces of code, and exactly one of them must run. The first ends with a jump over the second:

```c
if (x < 0) x = -1;
else if (x > 0) x = 1;
```

```asm
    bgez a0, notneg      # if (x < 0)
    li   a0, -1
    j    end
notneg:
    beqz a0, end         # else if (x > 0)
    li   a0, 1
end:                     # a0 holds the result
    ret
```

At `notneg`, `x` is at least 0, so the opposite of `x > 0` is simply `x == 0`.

C's `&&` and `||` are branches as well. For `if (a > 0 && b > 0) x = 5;`, the code tests `a`, and if the test fails, it jumps over everything, including the test of `b`. That is why `if (p != NULL && p->next == q)` is safe. The load from `p` is never reached if `p` is null.

### Check yourself

1. Translate `if (a == 0 || b < a) c = 1;` with `a`, `b`, `c` in `a0`, `a1`, `a2`.
2. `t0` = `0xFFFFFFFF` and `t1` = 1. Which of `blt t0,t1,L` and `bltu t0,t1,L` is taken?

<details><summary>Answers</summary>

1. If the first test is true, go straight to the assignment. Otherwise the second decides:

    ```text
        beqz a0, yes
        bge  a1, a0, no
    yes:
        li   a2, 1
    no:
    ```

2. Only `blt`. As a signed number, `t0` is -1.

</details>

## 9.2 Loops

A loop is a branch or jump back to an earlier place. Take the sum of an array:

```c
int sum(const int *v, int n) {
    int s = 0;
    for (int i = 0; i < n; i++) s += v[i];
    return s;
}
```

Translated line by line, with `v` in `a0` and `n` in `a1`:

```asm
    li   t0, 0           # s = 0
    li   t1, 0           # i = 0
loop:
    bge  t1, a1, out     # leave when i >= n
    slli t2, t1, 2
    add  t2, a0, t2      # &v[i]
    lw   t2, 0(t2)
    add  t0, t0, t2      # s += v[i]
    addi t1, t1, 1       # i++
    j    loop
out:
    mv   a0, t0
    ret
```

The loop executes 7 instructions for each element. GCC 15, at `-O2`, does better:

```asm
    mv   t0, a0          # t0 points to the next element
    li   a0, 0           # s = 0
    blez a1, out2        # no elements
    slli a1, a1, 2
    add  a1, t0, a1      # the address after the last element
loop2:
    lw   t1, 0(t0)
    addi t0, t0, 4
    add  a0, a0, t1
    bne  t0, a1, loop2   # again, unless the end is reached
out2:
    ret
```

(In this chapter's listings of compiler output, register names, comments, and the order of some instructions are changed, and the empty case of `sum` is simplified.)

Now it is 4 per element. Figure 9.1 compares the two loops. Two changes did it:

- **The test moved to the end.** The first version runs a branch and a jump on every pass. The second needs only the branch. One extra test before the loop handles the case of no elements.
- **The index disappeared.** Instead of computing `v + 4 * i` each time, a pointer moves from element to element. The loop ends when it reaches the address after the last one.

<figure>
<img src="../figures/fig9-1.svg" width="680" alt="Left, the first version of sum: the loop has seven instructions, a branch at the top that leaves the loop and a jump at the end that goes back. Right, the version of GCC: the loop has four instructions, and one branch at the end goes back.">
<figcaption><b>Figure 9.1</b> Both versions of <code>sum</code>. The first one passes a branch and a jump for each element, the second only one branch.</figcaption>
</figure>

For an array of 1000 elements that is about 4000 instructions instead of 7000. The instructions inside a loop (the **loop body**) matter far more than those outside it, so begin there when you read or improve compiled code.

### The price of a wrong guess

Branches have a second cost. A processor starts the next instructions before it knows whether a branch will be taken. It guesses, and a wrong guess wastes the work that was started. Loops are easy to guess, because they nearly always go back. The RISC-V manual even asks software to rely on this: assume that a backward branch is guessed as taken, and a forward branch as not taken, at least the first time. So compilers put the common case on the straight path. With `[[likely]]` in C++ or `__builtin_expect` in GCC, a programmer can say which case that is. The kernel of Linux, the core of the operating system, does so in thousands of places.

Data-dependent branches are harder. This loop adds only the elements that are at least 128:

```c
for (long i = 0; i < n; i++) if (v[i] >= 128) s += v[i];
```

We ran it over a million numbers from 0 to 255 on a Mac with an M3 Max, once in random order and once sorted. The second version replaces the branch by a **select**, an instruction that picks one of two values: Arm's `csel`. It turns every number below 128 into 0 and always adds.

**Table 9.2** Cycles per element, measured.

| version | random order | sorted |
|---|---|---|
| branch | 10.4 | 1.5 |
| select | 1.0 | 1.0 |

The same instructions on the same numbers take seven times as long when their order is random. With sorted numbers, the guess is right except around one place. With random ones, no guess can be better than half. Figure 9.2 shows this with a very simple rule for guessing. The difference is 8.9 cycles per element. If every second guess is wrong, a wrong guess costs about 18 cycles, enough time for more than 50 instructions.

<figure>
<img src="../figures/fig9-2.svg" width="680" alt="Two rows with the same 24 numbers. In random order, the guess 'the same as last time' is wrong at 11 places. In sorted order, it is wrong at 1 place, where the numbers pass 128. Measured with a million numbers: 10.4 and 1.5 cycles per element.">
<figcaption><b>Figure 9.2</b> The same 24 numbers in two orders. With sorted numbers, a guess fails only where the numbers pass 128. The cycles are those of Table 9.2.</figcaption>
</figure>

So should you avoid branches? Not in general. A select always computes both sides, and its result must wait for the comparison. A branch that is guessed right lets the next instructions start at once. A select wins if the branch is hard to guess *and* both sides are cheap. It cannot be used at all if one side is only safe in one case, such as the load in `p ? p->x : 0`.

The base of RISC-V has no select. The extension Zicond builds one from three instructions:

```text
czero.nez a2,a2,a0      # b, or 0 if c is not zero
czero.eqz a0,a1,a0      # a, or 0 if c is zero
add       a0,a0,a2      # c ? a : b
```

Why not a single instruction, as on Arm? Arm's `csel` reads two registers and the flags. RISC-V has no flags (Section 8.3), so the condition would be a third register, and Section 8.5 named the price of that. Chapter 35 explains how the guessing itself works.

### Check yourself

1. How many instructions do both versions execute in total for *n* = 3, including `ret`?
2. Why does the second version compare with `bne`, and not with `blt`?
3. `for (unsigned i = n - 1; i >= 0; i--)` visits an array from its end. What happens? Which branch does the test become?

<details><summary>Answers</summary>

1. The first: 2 before the loop, 3 × 7 = 21, the last `bge`, and 2 after it, in all 26. The second: 5 before the loop, 3 × 4 = 12, and `ret`, in all 18.
2. The pointer meets the end exactly, so both would stop there. But addresses are unsigned, and a signed `blt` would fail for an array that crosses address `0x80000000`. `bne` avoids the question.
3. It never ends, because an unsigned number is always at least 0. After 0, `i` is 4,294,967,295. The test becomes no branch at all, only a `j`. Write `for (unsigned i = n; i-- > 0;)`.

</details>

## 9.3 Function calls

A call differs from a jump in one way: the function must return to where it was called from, and it can be called from many places. So the call has to leave a note. The note is the address of the instruction after the call, the **return address**, and it goes into register `ra`.

Two instructions do all calls and returns:

- `jal rd,L` ("jump and link") writes `pc + 4` into `rd` and jumps to the label `L`, which can be about 1 MiB away in each direction.
- `jalr rd,offset(rs1)` ("jump and link register") does the same, but jumps to the address `rs1 + offset`.

Most programs use pseudo-instructions for them.

**Table 9.3** Jumps, calls, and returns.

| you write | the machine executes | meaning |
|---|---|---|
| `j L` | `jal x0,L` | jump, and forget where from |
| `call f` | `jal ra,f`, or `auipc` and `jalr` if `f` is far away | call |
| `ret` | `jalr x0,0(ra)` | return |
| `jr t0` | `jalr x0,0(t0)` | jump to an address in a register |
| `jalr t0` | `jalr ra,0(t0)` | call the function whose address is in `t0` |

<figure>
<img src="../figures/fig9-3.svg" width="620" alt="A function calls square at address 0x100, so ra is 0x104, and again at 0x10c, so ra is 0x110. Each ret of square jumps to the address in ra.">
<figcaption><b>Figure 9.3</b> Two calls of one function. Each call leaves its own return address in <code>ra</code>, so the same <code>ret</code> goes back to different places.</figcaption>
</figure>

A return is not a special event. It is a jump to whatever address `ra` holds.

There is only one `ra`. If a function calls another, the second call overwrites the note of the first. Unless the function saved it, its own `ret` then jumps to the instruction after its last call, and it goes around in circles. The next two sections solve this problem.

### Check yourself

1. The instruction `jal ra,f` is at address `0x200`. What does `ra` hold afterward?
2. Why can `j L` be a `jal` with destination `x0`?

<details><summary>Answers</summary>

1. `0x204`.
2. Writing to `x0` has no effect, so the return address is thrown away.

</details>

## 9.4 The calling convention

All functions share the same 32 registers. When `f` calls `g`, how can `f` be sure that `g` does not destroy its values? Neither knows the other's code. They may even come from different compilers.

The solution is an agreement, the **calling convention**. It divides the registers into two groups (Figure 9.4). The function that calls is the **caller**, and the called one is the **callee**.

**Table 9.4** Who must preserve which register.

| registers | after a call, the old value is | also named |
|---|---|---|
| `a0` to `a7`, `t0` to `t6`, `ra` | possibly gone. The caller saves what it still needs | caller-saved |
| `s0` to `s11`, `sp` | the same as before. The callee restores what it changes | callee-saved |
| `gp`, `tp` | never changed by ordinary functions. `gp` points to the global variables (Chapter 14), `tp` to data of the current thread | |

<figure>
<img src="../figures/fig9-4.svg" width="680" alt="The 32 registers in four rows of eight. After a call, these 13 are as before: sp and s0 to s11. These 16 may have changed: ra, t0 to t6, and a0 to a7. zero, gp, and tp do not take part.">
<figcaption><b>Figure 9.4</b> The registers after a call, from the view of the caller. The numbers show how the two groups are mixed.</figcaption>
</figure>

The rules for you as a programmer:

1. A value that you need *after* a call must not be in an `a` or `t` register. Put it into an `s` register or on the stack.
2. If you use an `s` register, save its old value first and restore it before you return.
3. If you call anything, save `ra` first.

Why two groups? If the callee had to save all registers, a small function would store many values that nobody needs. If the caller had to, a loop that contains a call would store its variables on every pass. With both groups, each function chooses the cheaper way. A **leaf function**, which calls nothing, can usually work with only `a` and `t` registers, and then it saves nothing at all. All routines in Lab 8 were of this kind.

The exact split is a judgment, and each platform decided differently.

**Table 9.5** Four calling conventions.

| | arguments in registers | callee-saved, without the stack pointer | free space below `sp` |
|---|---|---|---|
| RISC-V | 8 | 12 | none |
| Arm, 64 bits | 8 | 11 with the frame pointer | none; 128 bytes on Apple's systems, 16 on Windows |
| x86-64 on Linux and macOS | 6 | 6 | 128 bytes |
| x86-64 on Windows | 4 | 8 | none; the caller reserves 32 bytes above the return address |

More callee-saved registers help functions that keep many values during calls. More caller-saved ones help leaf functions. x86-64 has only 16 registers to divide. The free space, called the **red zone**, lets a leaf function use the stack without moving `sp`. For normal programs, the operating system skips these bytes when it interrupts them. Inside the operating system itself, an x86 processor writes directly below `sp` at an interrupt and skips nothing. So the operating system is compiled without a red zone.

Two things follow in practice. Object files for Windows and Linux cannot call each other, although the processor is the same. And no one can ever change such a table, because all existing libraries depend on it. It is a contract just like the ISA.

A bug here is unpleasant, because the function that breaks the rule often works. It is the *caller* that fails, later, and only if it had something important in that register.

### Check yourself

1. A loop counts in `t0` and calls `f` on each pass. It works. Later someone changes `f`, and the loop goes wrong, though `f` still returns correct results. What happened?
2. Which registers must a function save that uses `s0`, `s1`, and `t3`, and calls no other function?

<details><summary>Answers</summary>

1. `f` now uses `t0`, which it is allowed to do. The loop broke the rule. Its counter belongs in an `s` register or on the stack.
2. `s0` and `s1`. It need not save `ra`, because nothing overwrites it.

</details>

## 9.5 Stack frames

The place for saved values is the stack. Register `sp` holds the address of its lowest used byte. The stack grows toward lower addresses, so a function makes room by *subtracting* from `sp`. The room it makes is its **stack frame** (Section 4.2).

Here is a function that needs everything from the last section:

```c
int dist(int a, int b) { return square(a) + square(b); }
```

```asm
addi sp, sp, -32     # make a frame of 32 bytes
sw   ra, 28(sp)      # save the return address
sw   s0, 24(sp)      # save the caller's s0
sw   a1, 12(sp)      # keep b in the frame
call square          # a0 = square(a)
mv   s0, a0          # keep it in s0
lw   a0, 12(sp)
call square          # a0 = square(b)
add  a0, s0, a0      # the result
lw   s0, 24(sp)      # restore s0
lw   ra, 28(sp)      # restore the return address
addi sp, sp, 32      # remove the frame
ret
```

The first lines, which make the frame and save registers, are the **prologue**. The last ones, which undo it, are the **epilogue**. In between, two values must survive a call. GCC keeps `b` in the frame, and `square(a)` in `s0`, after saving the old `s0`. Both ways are correct.

<figure>
<img src="../figures/fig9-5.svg" width="620" alt="The frame of dist, 32 bytes. ra at offset 28, s0 at 24, b at 12, the other words are unused. sp points to offset 0. The caller's frame is above.">
<figcaption><b>Figure 9.5</b> The frame of <code>dist</code>. Offsets count from the new <code>sp</code>.</figcaption>
</figure>

Follow `dist(3, 4)`, and let *S* be the value of `sp` at the call.

**Table 9.6** The registers during `dist(3, 4)`. A question mark means that the value can no longer be trusted.

| after | `sp` | `a0` | `a1` | `s0` | `ra` |
|---|---|---|---|---|---|
| the call of `dist` | *S* | 3 | 4 | caller's value | to the caller |
| the prologue | *S* - 32 | 3 | 4 | caller's value | to the caller |
| the first `call square` | *S* - 32 | 9 | ? | caller's value | to `mv` |
| `mv` and `lw` | *S* - 32 | 4 | ? | 9 | to `mv` |
| the second `call square` | *S* - 32 | 16 | ? | 9 | to `add` |
| `add` | *S* - 32 | 25 | ? | 9 | to `add` |
| the epilogue | *S* | 25 | ? | caller's value | to the caller |

Compare the first and the last row. From the caller's view, only `a0` has a new useful value, and `sp` and `s0` are as before.

Local arrays live in the frame as well, and so do local variables whose address is taken. In optimized code, most other local variables never touch memory. They live and die in registers.

Three rules keep the stack in order:

- **`sp` returns to its old value.** What the prologue subtracts, the epilogue adds.
- **Everything below `sp` is free.** Never leave data there. On many systems an interrupt (Chapter 12), which can pause your program at any moment, may overwrite it. This is also why a pointer to a local variable is worthless after the return.
- **`sp` is always a multiple of 16** when a function is called. So a frame has 16, 32, 48, … bytes, even if fewer are needed. Some data types and instructions need this alignment, and the callee relies on it.

### Frame pointers

To print a list of the active functions, a debugger or a profiler must find each frame. But where does a frame begin? `sp` tells it only for the newest one, and the size of a frame is known only to its function. There are two solutions.

The first is a **frame pointer**. With the option `-fno-omit-frame-pointer`, GCC keeps the value that `sp` had at the call in `s0`, also named `fp`:

```text
addi sp,sp,-32
sw   ra,28(sp)
sw   s0,24(sp)       # the caller's frame pointer
addi s0,sp,32        # ours: the end of our frame
```

Now every frame has the same form at its upper end: `ra` at `s0 - 4`, and the caller's `s0` at `s0 - 8`. The saved values form a linked list through the whole stack (Figure 9.6), and a few lines of code can follow it. You will write them in the lab. The price is one register and two or three instructions in each function that makes a frame. In one case, a frame pointer is not a choice: if a function has an array whose size is known only while it runs, the distance from `sp` to the saved registers is not a constant, and only `s0` can find them.

<figure>
<img src="../figures/fig9-6.svg" width="680" alt="Three stack frames, the oldest at the top. At the upper end of each frame are the saved ra and the saved s0. The register s0 points to the upper end of the newest frame. The saved s0 in each frame points to the upper end of the frame above it. The oldest one holds 0, the end of the chain.">
<figcaption><b>Figure 9.6</b> Three frames with frame pointers. A debugger starts at the register <code>s0</code> and follows the colored words. In each frame, it reads the <code>ra</code> just above.</figcaption>
</figure>

The second solution is a table. For each range of addresses in the program, the compiler records how far the frame's end is from `sp` and where `ra` was saved. Table 9.7 shows the entries for `dist`.

**Table 9.7** Unwind information for `dist`, simplified. *S* is the value of `sp` at the call.

| if the `pc` is | *S* is | `ra` is |
|---|---|---|
| at the first instruction | `sp` | in `ra` |
| after `addi sp,sp,-32` | `sp + 32` | in `ra` |
| after `sw ra,28(sp)`, until the epilogue | `sp + 32` | in memory at *S* - 4 |

This costs nothing while the program runs. But it needs space in the file, and reading it is slow and complicated. Exceptions in C++ use such tables, because they are rare and may be slow. A profiler is different: it interrupts the program hundreds or thousands of times per second, on every core, and wants the list of functions at once.

This detail has become a topic in industry. For 20 years, compilers left the frame pointer out by default to win a register. Then companies began to profile all their machines all the time, and the lists of functions broke off in libraries that had none. In 2023 and 2024, Fedora 38 and Ubuntu 24.04 switched frame pointers on again for nearly all packages. Brendan Gregg, who worked on performance at Netflix, reported a cost of usually less than 1%, with rare cases near 10%. A cost of 1% on every machine was judged cheaper than not knowing what the machines were doing.

### Check yourself

1. In `dist`, what would happen without the line `sw a1,12(sp)` and with `mv a0,a1` instead of the `lw`?
2. Write the prologue of a function that saves `ra`, `s0`, `s1`, `s2`, and `s3`.
3. A frame pointer is `0x80000F40`. The word at `0x80000F3C` is `0x80000124`, and the one at `0x80000F38` is `0x80000F80`. Which function called this one, and where does its frame end?

<details><summary>Answers</summary>

1. `square` may overwrite `a1`. If it does, `dist` returns a wrong number. If it happens not to, the bug stays hidden.
2. Five words are 20 bytes, so the frame has 32:

    ```text
    addi sp, sp, -32
    sw   ra, 28(sp)
    sw   s0, 24(sp)
    sw   s1, 20(sp)
    sw   s2, 16(sp)
    sw   s3, 12(sp)
    ```

3. The caller is the function that contains the instruction before `0x80000124`. Its frame ends at `0x80000F80`.

</details>

## 9.6 Recursion

A recursive function calls itself. It needs no new idea. It follows the same rules, and each call gets a frame of its own.

```c
int total(int n) {                     // n + (n - 1) + ... + 1
    if (n == 0) return 0;
    return n + total(n - 1);
}
```

```asm
total:
    addi sp, sp, -16
    sw   ra, 12(sp)
    sw   s0, 8(sp)
    mv   s0, a0          # keep n
    beqz a0, base        # total(0) = 0, and a0 is already 0
    addi a0, a0, -1
    call total           # a0 = total(n - 1)
    add  a0, a0, s0      # n + total(n - 1)
base:
    lw   s0, 8(sp)
    lw   ra, 12(sp)
    addi sp, sp, 16
    ret
```

`n` is needed after the call, so it is in `s0`. The inner call wants to use `s0` too, for its own `n`. It saves the outer value first and restores it at the end. That is the whole secret of recursion.

<figure>
<img src="../figures/fig9-7.svg" width="620" alt="Four frames of 16 bytes, total(3) at the top, then total(2), total(1), total(0). The saved s0 values are main's value, 3, 2, 1. The saved return addresses are in main for total(3), and in total for the others.">
<figcaption><b>Figure 9.7</b> The stack during <code>total(3)</code>, at the deepest point. Each frame keeps the <code>s0</code> of the call above it.</figcaption>
</figure>

From the deepest point, each `ret` removes one frame, and the sum grows on the way up: 0, then 1, 3, and 6.

**Table 9.8** The way back.

| returning from | `a0` | `s0` after its `lw` | next instruction in the caller |
|---|---|---|---|
| `total(0)` | 0 | 1 | 0 + 1 |
| `total(1)` | 1 | 2 | 1 + 2 |
| `total(2)` | 3 | 3 | 3 + 3 |
| `total(3)` | 6 | what `main` had | |

A method for writing recursive functions by hand:

1. Write the C version. Mark every value that is used after a call.
2. Give each of them an `s` register, or a place in the frame.
3. Write prologue and epilogue for these registers and `ra`.
4. Write the simple case, then the recursive one, and trust that the inner call does what its description says. Do not follow it in your head.

### Tail calls

Each level of `total` uses 16 bytes of stack, so a depth of a million needs 16 MB. That is more than many programs have. GCC at `-O2` avoids the problem for this function: it turns the recursion into a loop.

A related case is easy to do by hand. If the *last* act of a function is to return the result of another call, its frame is no longer needed. It can remove the frame and *jump*, and the other function then returns directly to the original caller. This is a **tail call**. For `int last(int x) { return square(x + 1); }`, GCC produces no prologue at all:

```text
addi a0,a0,1
tail square          # a jump. ra still belongs to our caller
```

### The end of the stack

What happens if the recursion is too deep? The stack has a fixed size: 8 MB for the main thread on Linux and macOS, unless it was changed, and often much less for other threads. Below it, the operating system leaves a **guard page**, a piece of address space without memory. The first access there ends the program with an error, usually "segmentation fault". Without the page, the stack would grow silently into other data.

The guard page has a gap of its own. A function with a local array of 100 KB moves `sp` past the whole page in one step, and its first access may land in other data. In 2017, the security company Qualys used this to attack Linux programs ("Stack Clash"). With the option `-fstack-clash-protection`, GCC touches every page on the way down.

A recursion whose depth is bounded, such as a search in a balanced tree, is fine. A recursion whose depth depends on *input*, such as a parser for nested brackets, is a bug that an attacker can trigger. Then use a loop with your own stack on the heap, or count the depth and refuse to go on.

A server with 100,000 threads cannot give each a stack of 8 MB of real memory. Reserving addresses costs little, since memory is only assigned when it is touched (Chapter 31). The language Go goes further. Each of its threads starts with a small stack, 2 KB at the least, and nearly every function first checks whether the rest is enough. If not, the program copies the whole stack to a larger place and adjusts the pointers into it. C cannot do that, because nobody knows where all the pointers are.

### Check yourself

1. How many bytes of stack does `total(10)` use at the deepest point?
2. Is the inner call in `return n + total(n - 1);` a tail call?

<details><summary>Answers</summary>

1. There are 11 calls, `total(10)` to `total(0)`, with 16 bytes each: 176.
2. No. The addition comes after it.

</details>

## 9.7 Other kinds of calls

**Calls through pointers.** A function pointer is an address in a register, and `jalr` calls it. For `int apply(int (*f)(int), int x) { return f(x) + 1; }`:

```text
addi sp,sp,-16
sw   ra,12(sp)
mv   a5,a0           # f
mv   a0,a1           # x
jalr a5              # call the function at this address
lw   ra,12(sp)
addi a0,a0,1
addi sp,sp,16
ret
```

In C++, a structure can carry functions with it, and which one runs is decided while the program runs. Such a call of a *virtual* function goes through *two* pointers (Figure 9.8). The structure contains the address of a table with the functions of its type. For the third function of such a table, GCC produces

```text
lw a5,0(a0)          # the table of its type
lw a5,8(a5)          # its third entry
jr a5                # here a tail call, so no return address
```

<figure>
<img src="../figures/fig9-8.svg" width="680" alt="Two structures of different types. Each begins with the address of the table of its type. The first load reads this address, the second load reads the third entry of the table at offset 8, and the jump goes to the function there. The same three instructions reach a different function for each type.">
<figcaption><b>Figure 9.8</b> A virtual call. The code is the same for both types, and the table decides which function runs.</figcaption>
</figure>

The two loads are cheap if they hit in the cache. The jump is another guess for the processor: it must predict not whether, but *where to*.

**Large `switch` statements.** For many cases with close numbers, a chain of comparisons is slow. The compiler builds a **jump table**, an array of code addresses, loads the right one by index, and jumps to it. For the cases 0 to 5:

```text
li   a5,5
bgtu a0,a5,out       # one unsigned test: larger than 5, or negative
la   a5,table
slli a0,a0,2
add  a0,a0,a5
lw   a5,0(a0)        # the address of the code for this case
jr   a5
```

The first test is necessary. Without it, a number outside the table would load a wrong address and jump there. If each case only yields a constant, GCC stores the constants themselves in the array, and no jump is needed.

### Values that do not fit into one register

Small integers and pointers use one register each. The convention has a rule for everything else.

**Table 9.9** Further rules on RV32.

| case | rule |
|---|---|
| more than 8 arguments | the ninth is at `0(sp)` when the callee starts, the tenth at `4(sp)`, and so on |
| `char`, `short` | extended to 32 bits, according to the type, by whoever passes or returns it |
| `long long`, `uint64_t` | two registers, low half first |
| structure of up to 8 bytes | packed into one or two registers, as it lies in memory |
| larger structure as an argument | the caller makes a copy and passes its address |
| larger structure as a result | the caller passes, in `a0`, the address where it should go, and the other arguments move up by one |

**A structure by value.** Compare two ways to pass a rectangle of four `int`:

```c
int width(struct rect r)            { return r.x1 - r.x0; }
int width_p(const struct rect *r)   { return r->x1 - r->x0; }
```

GCC produces the *same* code for both functions, because `r` arrives as an address in either case. The difference is in the caller. For `width`, it must first copy the structure into its own frame, since the callee may change its parameter:

```text
lw a2,0(a0)          # by_value: load 4 words ...
lw a3,4(a0)
lw a4,8(a0)
lw a5,12(a0)
addi sp,sp,-32
mv a0,sp             # the argument is the address of the copy
sw ra,28(sp)
sw a2,0(sp)          # ... and store them again
sw a3,4(sp)
sw a4,8(sp)
sw a5,12(sp)
call take
```

That is why C programmers pass larger structures as `const struct rect *`. Up to 8 bytes on RV32, and 16 on RV64, the direct way is better: the value travels in registers and never touches memory.

**A structure as a result.** `struct rect make(int a)` has a hidden first parameter. The caller reserves 16 bytes and passes their address in `a0`, so `a` moves to `a1`:

```text
make: addi a3,a1,1
      addi a4,a1,2
      addi a5,a1,3
      sw   a3,4(a0)       # straight into the caller's memory
      sw   a1,0(a0)
      sw   a4,8(a0)
      sw   a5,12(a0)
      ret
```

The C declaration does not show that. No copy is needed here, so returning a structure is cheaper than its reputation.

**Floating-point values.** This book's 32-bit examples use the ABI `ilp32`, in which a `float` travels in an `a` register and a `double` in two. If the processor has the D extension, systems use `ilp32d` or `lp64d`. Then `float` and `double` have argument registers of their own, `fa0` to `fa7`, and `fs0` to `fs11` belong to the callee-saved group. Code for one ABI cannot call code for the other, and the linker refuses to combine them.

### Functions with any number of arguments

How does `printf` find its arguments? It does not know how many there are, or of which types. For `int vsum(int n, ...)`, which adds *n* integers, GCC begins like this:

```text
vsum: addi sp,sp,-48
      sw   a1,20(sp)
      sw   a2,24(sp)
      ...
      sw   a7,44(sp)
```

It stores all argument registers that might be in use, in order, at the *top* of its frame. The ninth argument, if there is one, lies directly above, at `48(sp)`, where the caller has put it. So all unnamed arguments form one array in memory, whether they came in registers or on the stack.

<figure>
<img src="../figures/fig9-9.svg" width="620" alt="The frame of vsum. The registers a1 to a7, with 1 to 7, are stored at offsets 20 to 44. The arguments 8, 9 and 10, which the caller put on the stack, follow at 48, 52 and 56. va_list points to offset 20.">
<figcaption><b>Figure 9.9</b> The frame of <code>vsum(10, 1, 2, …, 10)</code>. The seven saved registers and the three stack arguments become neighbors.</figcaption>
</figure>

A `va_list` on RISC-V is simply a pointer into this array, and `va_arg(ap, int)` is a load and an addition of 4. Nothing checks the types. Suppose that `printf` is told `%d` and receives a 64-bit value. On RV32, it then reads one word where the caller passed two, and perhaps an unused register before them. This and all later arguments come out wrong. A format string that comes from the user is worse: with enough `%x`, it prints the stack, and with `%n`, `printf` even writes to memory. This is why compilers warn about `printf(input)`. Write `printf("%s", input)`.

### Leaving several functions at once

`setjmp` saves the `pc`, `sp`, and the `s` registers in a buffer, and `longjmp` loads them again. The program is then back in the function that called `setjmp`, no matter how many calls deep it was. The frames in between are abandoned. Nobody restored their `s` registers, but the buffer has values for them. The `a` and `t` registers need no care: for the compiler, `setjmp` is a call, so it expects them to be destroyed.

There is a trap, however. The values in the buffer are from the time of `setjmp`. If a local variable of that function lived in an `s` register and changed afterward, it goes back to its old value. If it lived in memory, it keeps the new one. C therefore promises nothing for such a variable, unless you declare it `volatile`. And `longjmp` is only allowed while the function that called `setjmp` is still running. After it has returned, its frame is gone.

The same few lines are the heart of something larger. If you save one set of these registers and load *another*, you have switched to a different thread. The kernel's switch between programs, and the "coroutines" of many languages, work like this.

### Check yourself

1. `struct p { int x, y; };` and `struct p f(struct p a, int k);`. Where are `a.x`, `a.y`, `k`, and the result?
2. The same with `int x, y, z;`.
3. On RV32, `long long v = 5; printf("%d %d %d\n", v, 7);`. A 64-bit argument without a name must start at an even register. What does the program print?

<details><summary>Answers</summary>

1. `a0`, `a1`, `a2`. The result is in `a0` and `a1`.
2. `a0` holds the address for the result, `a1` the address of a copy of `a`, and `a2` holds `k`.
3. The text is in `a0`. `v` goes into `a2` and `a3`, so `a1` stays unused, and 7 is in `a4`. `printf` reads three words from `a1` on: whatever was in `a1`, then 5, then 0, the high half of `v`. The 7 is never printed.

</details>

## 9.8 Return addresses in prediction, debugging, and attacks

The return address is a small thing with three lives. The processor guesses it, debuggers read it, and attackers want to change it.

### Guessing the return

A `ret` jumps to an address from a register, so the processor must guess where it goes. The usual method, "the same place as last time", is poor for a function that is called from many places. But calls and returns come in pairs. The processor therefore keeps its own small stack. Each call pushes `pc + 4`, and each return takes the top entry as its guess. This is the **return address stack**.

How does the hardware know that a `jalr` is a return? By a rule in the manual: a `jal` or `jalr` that writes `x1` or `x5` is a call, and a `jalr` that jumps through one of them, without writing the other, is a return. If you return through `t1`, the program still works, but the processor does not use its stack, and its guesses go wrong. (`x5`, which is `t0`, is there for small helper routines that are called before `ra` is saved.)

The stack in the processor is small. We measured a function on the M3 Max that calls itself to a given depth and then returns through all levels:

**Table 9.10** Cycles for one whole trip, down to the given depth and back.

| depth | 8 | 32 | 47 | 48 | 64 | 96 | 128 |
|---|---|---|---|---|---|---|---|
| cycles | 22 | 71 | 101 | 978 | 1031 | 1096 | 2062 |

<figure>
<img src="../figures/fig9-10.svg" width="680" alt="A chart of the cycles for one trip down and back against the depth. 8: 22. 32: 71. 47: 101. 48: 978. 64: 1031. 96: 1096. 128: 2062. The curve is almost flat up to 47 and jumps by 877 at 48.">
<figcaption><b>Figure 9.10</b> The numbers of Table 9.10. The lines between the points are only a help for the eye.</figcaption>
</figure>

Up to 47 levels, a call and its return cost 2 cycles. With one more level, the whole trip suddenly costs 877 cycles more, the step in Figure 9.10. That is about 48 wrong guesses, not one. A simple stack would lose only its oldest entry and guess one return wrong. So this chip seems to lose *all* its entries when the stack overflows, and again after 48 more. Apple publishes neither the size nor the rule. This is an example of how one learns about a processor by measuring, and also of how careful one must be: the first explanation that comes to mind does not fit the numbers.

Real programs rarely nest that deeply in their fast inner parts. In the questions below, assume the simple stack, which loses only its oldest entries.

### Backtraces

When a program crashes, a debugger prints which function called which. This **backtrace** comes from the stack, with a frame pointer or a table (Section 9.5). If a bug has overwritten the stack, the backtrace is nonsense, and that is itself a clue.

Two more things may surprise you. A tail call removes a frame, so the function that made it is missing from the list. And the list shows where each function will *continue*, which is one instruction after the call.

### Attacks

The saved return address is also a target. A local array lies in the same frame, at a lower address. If the program writes past its end (Section 4.6), it can reach the saved `ra`. The epilogue then loads a value that came from the input, and `ret` jumps there. Figure 9.11 shows such a frame.

<figure>
<img src="../figures/fig9-11.svg" width="680" alt="A frame of 32 bytes, before and after. An array of 12 bytes is at offset 8, the canary at 20, the old s0 at 24, and ra at 28. The input is longer than the array. It fills the array from low to high addresses, then the canary, s0, and ra.">
<figcaption><b>Figure 9.11</b> A frame with an array of 12 bytes and a canary, the first defense in Table 9.11. A copy that is too long changes both the canary and the return address.</figcaption>
</figure>

In the 1990s, attackers put their own machine code into the array and jumped to it. The answer was memory that is either writable or executable, but never both. This was not enough. In 1997, a programmer known as Solar Designer showed that an attacker can jump to a function that is already there, such as one in the C library. In 2007, Hovav Shacham went further: whole functions are not needed either. A large program contains thousands of short pieces that end with a `ret`, called **gadgets**. An example is

```text
lw a0,8(sp)
lw ra,12(sp)
addi sp,sp,16
ret
```

It loads `a0` and then jumps to an address, both from the stack, which the attacker controls. By placing a series of such addresses on the stack, the attacker runs one gadget after the other. This is **return-oriented programming**. Shacham found enough gadgets for *any* computation in one version of the C library for 32-bit x86. Many of them were accidents: x86 instructions have different lengths, so a jump into the middle of one gives a different instruction. If all instructions have one fixed length, only the intended ones remain. That leaves fewer gadgets, but every epilogue is still one.

**Table 9.11** Defenses for the return address.

| defense | how it works | what it misses |
|---|---|---|
| stack canary | the compiler puts a secret number between the arrays and the saved registers, and checks it before the return | a bug that prints the number first; a write with a wrong index, which jumps over it |
| random addresses | the system loads the program, libraries, and stack at random places | a bug that prints one address reveals the place of the whole library, or the whole stack, that it belongs to |
| signed addresses | the processor adds a code computed from the address, `sp`, and a secret key, and checks it at the return. Apple's chips since 2018 | an old signed address may be used again in the same situation |
| shadow stack | a second copy of each return address lies in protected memory, and the two are compared before the return. On x86, `call` and `ret` do this themselves (Intel and AMD chips since about 2020). On RISC-V (Zicfiss), the compiler adds an instruction to the prologue and one to the epilogue | calls through function pointers |

A canary is cheap but not free. For a function with a small array, GCC's `-fstack-protector-strong` adds about 10 instructions and 16 bytes to the frame. The option protects functions that have a local array or that pass on the address of a local variable. It skips all others, so the average cost is small, and most systems use it for everything.

For the last gap in the table, the shadow stack has a partner. Every place that may be the target of an indirect call begins with a special instruction, and a jump to any other place is an error (`lpad` in RISC-V's Zicfilp, `endbr64` on x86). Neither removes the bug that let the attacker write. For that, you need the tools of Chapter 4, or a language that checks every index.

### Check yourself

1. Why does writing past the end of an array reach the saved `ra`, and not the other way around? The stack grows downward.
2. A chip has a return address stack of 16 entries. A function makes 20 nested calls and then returns through all of them. How many returns are guessed wrong at least?
3. Why does `longjmp` need special treatment on a machine with a shadow stack?

<details><summary>Answers</summary>

1. The *stack* grows toward lower addresses, but the elements of an *array* are at increasing addresses. `ra` is saved near the top of the frame, above the array.
2. Four. Only the newest 16 addresses are kept, so the last four returns have no correct entry.
3. It leaves several functions without their returns. The shadow stack still has their addresses on top, so the next `ret` would not match. `longjmp` must remove them too.

</details>

## Summary

- Branches compare two registers. To skip code, use the opposite of the condition in C.
- A good loop has one branch, at its end, and moves a pointer instead of computing an index.
- A call writes the return address into `ra` and jumps. A return is a jump to `ra`.
- After a call, `a` and `t` registers and `ra` may have changed. `s` registers and `sp` have not.
- A function that calls others makes a frame, saves `ra` and the `s` registers it uses, and undoes everything before it returns. Frames are multiples of 16 bytes.
- Recursion needs no special instructions. Each call has its own frame.
- A wrong guess at a branch costs about 18 cycles on a fast core. A select avoids the guess but always computes both sides.
- Large structures are passed as the address of a copy, and returned through a hidden address. Variable arguments become an array in memory, and nobody checks their types.
- Frame pointers or tables let tools walk the stack. The processor predicts returns with a small stack of its own.
- The return address lies on the stack, above the local arrays, where an overflow can reach it. Each defense closes some ways and leaves others open.

This chapter leaves out two topics on purpose: `goto` for cleaning up after errors, which is a matter of C style, and sorting with a stack of your own, which belongs to a book on algorithms.

## Lab 9: Calls, frames, and recursion

**Goal.** Repair three broken routines, then write loops, a loop with a call, a recursive function, and a walk through the stack. **Time:** about 120 minutes. **Files:** [lab-09.zip](https://leorium.com/arch/downloads/lab-09.zip). Unpack it, and open a terminal in its folder.

```bash
sh run.sh
```

The tests do more than check results. The functions that your code calls destroy every `a` and `t` register, and the tests notice if an `s` register or `sp` has changed. At the start, only the null-pointer test of `tree_sum` passes. The run stops after 10 seconds, because one routine never returns.

**Part 1. Three repairs (20 minutes).** The routines `quad`, `add_double`, and `sum_doubles` in `lab.S` each break one rule of Section 9.4. Before you run anything, write down which rule, and what will happen. Then repair them. The test of `quad` comes last, so that its endless loop does not hide the others.

**Part 2. Loops (20 minutes).** Write `find_max` and `count_char`. Both are leaf functions. A string ends with a zero byte, and `lbu` loads one `char`.

**Part 3. A loop with a call (20 minutes).** Write `count_if`. *Hint:* four values must survive the call. Which registers are for that? `test` may return any nonzero number for "yes".

**Part 4. Recursion (30 minutes).** `struct node` has `value` at offset 0, `left` at 4, and `right` at 8. Write `tree_sum` with the method of Section 9.6. No test checks the size of this frame, so check yourself that it is a multiple of 16.

**Part 5. Walking the stack (25 minutes).** Write `walk`, the core of every sampling profiler. It gets a frame pointer as in Section 9.5, follows the chain, and stores the return addresses, newest first. It stops at a frame pointer of 0 or when the array is full. The last test uses real frames of a function that GCC compiled.

**Questions to answer afterward.** (a) Before the repair, `quad` never returned. Follow `ra` and explain the loop. (b) Before the repair, `sum_doubles` returned the right sum, and its test still failed. Who would suffer from this bug? (c) How deep is the stack of your `tree_sum` for the tree of 1000 nodes, in which each node `i` has the children `2i + 1` and `2i + 2`? (d) A profiler interrupts a program at a random instruction and calls `walk` with the current `s0`. The program is in the prologue of a function, after `addi sp` but before `addi s0`. Which function is missing from the list?

<details><summary>Solution and answers (open after trying)</summary>

`quad` did not save `ra`. `add_double` kept `x` in `t0` during a call. `sum_doubles` changed `s0` and `s1` without saving them.

```asm
    .globl quad
quad:
    addi sp, sp, -16
    sw   ra, 12(sp)         # the calls below overwrite ra
    call double_it
    call double_it
    lw   ra, 12(sp)
    addi sp, sp, 16
    ret

    .globl add_double
add_double:
    addi sp, sp, -16
    sw   ra, 12(sp)
    sw   a0, 8(sp)          # keep x on the stack, not in t0
    mv   a0, a1
    call double_it
    lw   t0, 8(sp)
    add  a0, a0, t0
    lw   ra, 12(sp)
    addi sp, sp, 16
    ret

    .globl sum_doubles
sum_doubles:
    addi sp, sp, -16
    sw   ra, 12(sp)
    sw   s0, 8(sp)          # save the caller's s0 and s1
    sw   s1, 4(sp)
    mv   s0, a1             # keep y
    call double_it
    mv   s1, a0             # keep 2x
    mv   a0, s0
    call double_it
    add  a0, a0, s1
    lw   s1, 4(sp)
    lw   s0, 8(sp)
    lw   ra, 12(sp)
    addi sp, sp, 16
    ret
```

```asm
    .globl find_max
find_max:
    slli a1, a1, 2
    add  a1, a0, a1         # the address after the last element
    lw   t0, 0(a0)          # the largest so far
1:  lw   t1, 0(a0)
    bge  t0, t1, 2f
    mv   t0, t1
2:  addi a0, a0, 4
    bne  a0, a1, 1b
    mv   a0, t0
    ret

    .globl count_char
count_char:
    li   t0, 0
1:  lbu  t1, 0(a0)
    beqz t1, 3f             # the end of the string
    bne  t1, a1, 2f
    addi t0, t0, 1
2:  addi a0, a0, 1
    j    1b
3:  mv   a0, t0
    ret
```

```asm
    .globl count_if
count_if:
    addi sp, sp, -32
    sw   ra, 28(sp)
    sw   s0, 24(sp)
    sw   s1, 20(sp)
    sw   s2, 16(sp)
    sw   s3, 12(sp)
    mv   s0, a0             # s0 = address of the next element
    mv   s1, a1             # s1 = elements left
    mv   s2, a2             # s2 = address of test
    li   s3, 0              # s3 = count
1:  blez s1, 2f
    lw   a0, 0(s0)
    jalr s2                 # a0 = test(v[i])
    snez a0, a0             # any value but 0 counts as 1
    add  s3, s3, a0
    addi s0, s0, 4
    addi s1, s1, -1
    j    1b
2:  mv   a0, s3
    lw   s3, 12(sp)
    lw   s2, 16(sp)
    lw   s1, 20(sp)
    lw   s0, 24(sp)
    lw   ra, 28(sp)
    addi sp, sp, 32
    ret
```

```asm
    .globl tree_sum
tree_sum:
    bnez a0, 1f
    ret                     # a null pointer: a0 is already 0
1:  addi sp, sp, -16
    sw   ra, 12(sp)
    sw   s0, 8(sp)
    sw   s1, 4(sp)
    mv   s0, a0             # s0 = t
    lw   a0, 4(s0)
    call tree_sum           # the left subtree
    lw   s1, 0(s0)
    add  s1, s1, a0         # s1 = t->value + left sum
    lw   a0, 8(s0)
    call tree_sum           # the right subtree
    add  a0, a0, s1
    lw   s1, 4(sp)
    lw   s0, 8(sp)
    lw   ra, 12(sp)
    addi sp, sp, 16
    ret
```

```asm
    .globl walk
walk:
    li   t0, 0              # how many so far
1:  beqz a0, 2f
    bge  t0, a2, 2f
    lw   t1, -4(a0)         # the return address of this frame
    lw   a0, -8(a0)         # the frame pointer of the caller
    sw   t1, 0(a1)
    addi a1, a1, 4
    addi t0, t0, 1
    j    1b
2:  mv   a0, t0
    ret
```

(a) The second `call` sets `ra` to the address of the `ret` in `quad`. The callee returns there, and `ret` jumps to `ra`, which is the `ret` itself, forever. (b) Any caller that keeps something in `s0` or `s1`. The test program does so on purpose. (c) The tree has 10 levels, because 1000 is between $2^9$ and $2^{10}$. In this solution a null pointer needs no frame, so there are at most 10 frames of 16 bytes: 160 bytes. (d) `s0` still belongs to the caller, so `walk` begins with the return address of the *caller*. The interrupted function itself is known from the `pc`, but its caller is missing: its address is only in `ra`. Real profilers accept this small error, or look at the instructions around the `pc`.

</details>

## Quiz 9

Allow 50 minutes, on paper, without a computer. Assume RV32I. Questions 9 to 12 are of the kind that a graduate course asks.

1. Translate `while (a != b) { if (a > b) a -= b; else b -= a; }` with `a` in `a0` and `b` in `a1`, both signed.

2. What does this routine compute? Its argument is an `unsigned`. What is the result for 13?

    ```asm
        li   t0, 0
    top:
        beqz a0, stop
        andi t1, a0, 1
        add  t0, t0, t1
        srli a0, a0, 1
        j    top
    stop:
        mv   a0, t0
        ret
    ```

3. `int inside(const int *v, int n, int i)` returns `v[i]` if `0 <= i && i < n`, and otherwise 0. Show how *one* branch can test both conditions, if `n` is not negative.

4. True or false, with a reason: (a) A leaf function may use `s0` without saving it, because it calls nobody. (b) `ret` removes the frame. (c) A function that never uses `s` registers never needs a frame.

5. Find the two errors.

    ```text
    f:  addi sp, sp, -16
        sw   ra, 12(sp)
        sw   s0, 16(sp)
        mv   s0, a0
        call g
        add  a0, a0, s0
        lw   ra, 12(sp)
        addi sp, sp, 16
        lw   s0, 16(sp)
        ret
    ```

6. Write `int power(int x, int n)` by recursion: 1 if `n` is 0, otherwise `power(x, n - 1)` times `x`. Use a given function `int product(int a, int b)`.

7. `sp` is `0x80001000` when `dist` of Section 9.5 is called. Give `sp` inside `square`, assuming that it is a leaf function without a frame, and the address of the saved `ra`.

8. A function has `char name[16];` at `0(sp)` and saves `ra` at `28(sp)`. How many characters of input, copied with `strcpy`, begin to change the saved `ra`?

9. A wrong guess costs 15 cycles. A loop contains `if (x[i] > limit) count++;`. The version with a branch takes 2 cycles per element plus the wrong guesses, and the version with a select 3 cycles. (a) From which rate of wrong guesses on is the select better? (b) The data is such that the condition is true for 2% of the elements, at random places, and the processor always guesses "false". Which version is better? (c) What if you do not know the data?

10. You design a processor whose return address stack has 16 entries and loses only the oldest ones. A program computes `fib(35)` with the usual double recursion. A colleague says: "The recursion is 35 levels deep, so most returns will be guessed wrong. We need 64 entries." Do you agree?

11. A function `struct matrix scale(struct matrix m, double k)` takes and returns a structure of 128 bytes by value. How often are the 128 bytes copied at least, by the convention, for `a = scale(a, 2.0);`? Why may the compiler not simply pass the address of `a` as the hidden result address? Propose a better interface.

12. A server restarts by itself after each crash, and each new process has the *same* canary, because it is made by `fork`. (`fork` makes a new process as an exact copy of the old one, including its memory. `exec` loads a program afresh.) An attacker can overflow an array by any number of bytes and can see whether the server crashed. The canary has 8 bytes, of which the lowest is always 0. How many attempts does the attacker need at most to find it? Name two changes that would stop this.

<details><summary>Answers</summary>

1. A plain version, with the test at the top. (With the test at the end, most passes would save a jump.)

    ```text
    loop:
        beq  a0, a1, done
        blt  a0, a1, less
        sub  a0, a0, a1
        j    loop
    less:
        sub  a1, a1, a0
        j    loop
    done:
    ```

    `blt` after `beq` is enough: if the numbers are not equal and `a` is not smaller, it is larger. (This is Euclid's method for the greatest common divisor.)

2. The number of ones in the binary form. 13 is `1101` in binary, so the result is 3.

3. `bgeu a2,a1,zero_case`. As an unsigned number, a negative `i` is at least $2^{31}$, larger than any `n`. So the one test catches both ends.

4. (a) False. Its *caller* expects `s0` to be unchanged. (b) False. `ret` only jumps. The frame is removed by adding to `sp`. (c) False. It needs one to save `ra` if it calls something, or for local arrays.

5. `s0` is saved at `16(sp)`, which is outside the 16-byte frame and belongs to the caller. It should be `8(sp)`. And it is loaded after `sp` has changed. The `lw s0` belongs before the `addi`.

6. One solution. It ends with a tail call:

    ```asm
        bnez a1, 1f
        li   a0, 1
        ret
    1:  addi sp, sp, -16
        sw   ra, 12(sp)
        sw   a0, 8(sp)       # keep x
        addi a1, a1, -1
        call power           # power(x, n - 1)
        lw   a1, 8(sp)
        lw   ra, 12(sp)
        addi sp, sp, 16
        tail product         # return product(result, x)
    ```

7. `0x80001000` - 32 = `0x80000FE0`. The saved `ra` is at `0x80000FE0` + 28 = `0x80000FFC`.

8. The distance is 28 bytes. With 28 characters, the zero byte at the end of the string is written to the lowest byte of `ra`. So 28 are enough.

9. (a) 2 + 15*r* > 3, so *r* > 1/15 = 6.7%. (b) Only 2% of the guesses are wrong: 2 + 0.3 = 2.3 cycles. The branch is better, although the places are random. What counts is how often the guess fails, not whether the data has a pattern. (c) The select takes 3 cycles in every case, and the branch between 2 and about 9.5. If a bad case would hurt, take the select. Or measure with real data.

10. No. What matters is not the depth, but how often the program returns through *more* than 16 levels without calling again in between. In `fib`, most calls are near the leaves, and the program goes up and down by a few levels. Each time it goes down, it fills the stack with correct entries again. Going far up is rare. A simulation of `fib(27)` with 16 entries counts one wrong guess for about 2,750 calls. So 64 entries would bring almost nothing. (With 8 entries, it is one for 58.)

11. At least once: the caller must make a copy of `a`, because the callee may change its parameter. The result is written to the hidden address. If that were `a` itself, and the callee could reach `a` in another way, for example as a global variable, it would see a half-finished result. So compilers often use a temporary, and copy a second time. Better: `void scale(struct matrix *m, double k)`, which changes the matrix in place.

12. One byte at a time: overwrite only the first unknown byte and try values until the server does not crash, then go on to the next. Seven unknown bytes need at most 7 × 256 = 1792 attempts, instead of $2^{56}$. Against this: start each process anew with `exec`, so that the canary changes; or stop restarting after some crashes and raise an alarm. A shadow stack makes the canary unnecessary for returns.

If you missed question 1, 2, or 3, reread Sections 9.1 and 9.2. For 4 and 5, reread 9.4 and 9.5; for 6, 9.6; for 7, 9.5; and for 8, 9.8. For 9, reread 9.2; for 10 and 12, 9.8; and for 11, 9.7.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| branch (taken) | 分支（成立） | caller, callee | 呼叫者、被呼叫者 |
| label | 標籤 | caller-saved, callee-saved | 呼叫者保存、被呼叫者保存 |
| return address | 返回位址 | prologue, epilogue | 函式序言、函式結語 |
| calling convention | 呼叫慣例 | stack frame | 堆疊框 |
| leaf function | 葉函式 | recursion | 遞迴 |
| tail call | 尾端呼叫 | backtrace | 呼叫回溯 |
| jump table | 跳躍表 | shadow stack | 影子堆疊 |
| select, conditional move | 選擇、條件搬移 | misprediction | 預測錯誤 |
| frame pointer | 框指標 | unwinding | 堆疊回溯展開 |
| variadic function | 可變參數函式 | red zone | 紅區 |
| return address stack | 返回位址堆疊 | return-oriented programming | 返回導向程式設計 |
| stack canary | 堆疊金絲雀 | guard page | 保護頁 |

## References

1. David A. Patterson and John L. Hennessy, *Computer Organization and Design: The Hardware/Software Interface*, RISC-V Edition, 2nd ed., Morgan Kaufmann, 2021. Section 2.7, "Instructions for Making Decisions", pp. 98–103; Section 2.8, "Supporting Procedures in Computer Hardware", pp. 104–114.
2. RISC-V International, *The RISC-V Instruction Set Manual, Volume I: Unprivileged Architecture*, version 20260120, 2026. Section 2.5, "Control Transfer Instructions", pp. 30–33, for branches and jumps; Section 2.5.1, "Unconditional Jumps", p. 30, for the rule by which hardware recognizes calls and returns; Section 34.2, "Shadow Stack (Zicfiss)", pp. 565–576, for RISC-V's shadow stack.
3. RISC-V International, *RISC-V ABIs Specification*, version 1.0. Chapter 2, "Procedure Calling Convention", pp. 8–12: the calling convention, including all cases of Table 9.9.
4. Arm, [*Procedure Call Standard for the Arm 64-bit Architecture*](https://github.com/ARM-software/abi-aa/blob/main/aapcs64/aapcs64.rst). A convention of Table 9.5.
5. Apple, ["Writing ARM64 code for Apple platforms"](https://developer.apple.com/documentation/xcode/writing-arm64-code-for-apple-platforms). Table 9.5.
6. Microsoft, ["x64 calling convention"](https://learn.microsoft.com/en-us/cpp/build/x64-calling-convention). Table 9.5.
7. [*System V Application Binary Interface*, AMD64 Architecture Processor Supplement](https://gitlab.com/x86-psABIs/x86-64-ABI). The convention for x86-64 in Table 9.5.
8. Hovav Shacham, "The Geometry of Innocent Flesh on the Bone: Return-into-libc without Function Calls (on the x86)", *CCS 2007*, pp. 552–561. [doi:10.1145/1315245.1315313](https://doi.org/10.1145/1315245.1315313). Worth reading in full. It introduced return-oriented programming.
9. Brendan Gregg, ["The Return of the Frame Pointers"](https://www.brendangregg.com/blog/2024-03-17/the-return-of-the-frame-pointers.html), March 17, 2024. Worth reading in full. It tells the story of Section 9.5 with numbers.
