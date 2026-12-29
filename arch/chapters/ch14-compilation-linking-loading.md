# Chapter 14. Compilation, linking, and loading

You type one command, and a few files of C become a program that runs. Behind that command are four tools and one part of the operating system. Most of the time you can ignore them. Then a message such as `undefined reference to 'rate'` appears, or a program grows to 50 MB, or a call lands in the wrong function, and you need to know who does what.

This chapter follows two small files from the source text to the running program. The central question is about addresses. When the compiler translates one file, it does not know where the functions of the other files will be. So it leaves holes, and writes down how to fill them. In the lab you write the part of a linker that fills them, and run the program that it produces.

By the end of the chapter you should be able to:

- name the tools between C and a running program, and stop after each of them;
- read the sections and symbols of an object file;
- compute what the linker writes into an instruction, for addresses and for calls;
- explain the messages "undefined reference" and "multiple definition";
- say what the loader does before `main`;
- compare static and shared libraries, and follow a first call through GOT and PLT;
- explain how one program can replace a function of another, for good and for bad;
- say what optimization across files brings, and what it costs.

You need Chapters 8 to 10. The examples are for RV32.

## 14.1 From source text to a program

**Table 14.1** The tools, and the option that stops `gcc` after each one.

| tool | input | output | option |
|---|---|---|---|
| preprocessor | `main.c` | C text with all `#include` and `#define` lines carried out | `-E` |
| compiler | that text | assembly, `main.s` | `-S` |
| assembler | `main.s` | machine code, the **object file** `main.o` | `-c` |
| linker | all object files and libraries | one program | |

The command `gcc` is only a manager. It calls the tools in this order and deletes the files in between.

The first three tools work on one source file at a time. They never look at the others. That is why C needs declarations. A line such as `int with_tax(int price);` tells the compiler the types, so that it can translate the call. It says nothing about where the function is.

The reason for the separation is time. A large program has thousands of files. After a change in one of them, only that file must be translated again, and then everything is linked. Figure 14.1 shows this for our two files.

<figure>
<img src="../figures/fig14-1.svg" width="680" alt="Two lanes. main.c goes through the preprocessor, the compiler, and the assembler and becomes main.o. tax.c goes through the same tools and becomes tax.o. Only the linker sees both, together with the library, and makes one program. The lane of tax.c and the linker are colored: these steps run again after a change in tax.c.">
<figcaption><b>Figure 14.1</b> The way from two source files to one program. The first three tools see one file at a time, the linker sees all.</figcaption>
</figure>

The assembler, too, has a problem with addresses. In `beqz a0,done`, the label `done` may come later in the file. So it reads the file twice. In the first pass, it only counts bytes and writes down where each label is. In the second, it produces the instructions. Distances inside one section are then known. All others remain open. This idea, *first the places, then the contents*, returns in the linker.

Here are our two files:

```c
/* Chapter 14: this file uses a function and a variable of tax.c. */
#include <stdio.h>
extern int rate;
int with_tax(int price);
int main(void) {
    rate = 8;
    printf("%d\n", with_tax(200));
}

```

```c
/* Chapter 14: defines what main.c uses. */
int rate = 5;
static int calls;
int with_tax(int price) {
    calls++;
    return price + price * rate / 100;
}
int customers(void) { return calls; }

```

### Check yourself

1. Which tool reports a missing semicolon, and which one a missing function?
2. You change only `tax.c`. Which tools must run again, and on what?

<details><summary>Answers</summary>

1. The compiler finds the semicolon. The missing function is found by the linker, because only it sees all files.
2. The first three on `tax.c`, and the linker on both object files.

</details>

## 14.2 Object files

On Linux and on most small machines, object files and programs have the format **ELF** (Executable and Linkable Format). A file contains a header, several **sections** with content of the same kind, and tables.

**Table 14.2** The most important sections.

| section | content | in our files |
|---|---|---|
| `.text` | machine code | `main`, `with_tax`, `customers` |
| `.rodata` | constants, "read-only data" | the string `"%d\n"` |
| `.data` | variables with a start value | `rate` |
| `.bss` | variables that start at zero | `calls` |

Local variables without `static` are not in the table. They live in registers or on the stack, and exist only while their function runs.

The section `.bss` has a size but no bytes in the file. It would only contain zeros. An `int a[1000000]` outside all functions makes the program use 4 MB more memory, but the file stays small. If you write `= {1}` after it, the array moves to `.data`, and the file grows by 4 MB. (RISC-V compilers put small variables, here `rate` and `calls`, into `.sdata` and `.sbss`. We count these as parts of `.data` and `.bss`. Section 14.4 explains why they exist.)

### Symbols

A **symbol** is a name with a place: a section, and the distance from its start. The tool `nm` prints the table of symbols:

```text
main.o
00000000 T main
         U printf
         U rate
         U with_tax

tax.o
00000000 b calls
0000003c T customers
00000000 D rate
00000000 T with_tax

```

The letter shows the section: T for `.text`, D for `.data`, B for `.bss`. U means **undefined**: the file uses the name, but does not define it. The compiler does not mind.

A capital letter marks a **global** symbol, which other files can use. A small one marks a **local** symbol. In C, functions and variables outside of functions are global unless you write `static`. So another file can have its own `calls`, and neither disturbs the other. Make everything `static` that only one file needs.

There is a third kind between the two. A **weak** symbol is a definition that gives way to another one. `__attribute__((weak)) void on_error(int c) { }` in a library is used only if the program does not define its own `on_error`. Startup code for small chips defines all its interrupt handlers like this (Chapter 15).

All distances count from zero in every object file. `main` and `with_tax` are both at 0. The final addresses do not exist yet.

### Check yourself

1. In which section is each variable, if any: `int a;` and `const int b = 3;` and `static int c = 4;` outside of functions, and `int d = 5;` inside a function?
2. `nm` prints `U sqrt` for your object file. Is that an error?

<details><summary>Answers</summary>

1. `a` is in `.bss`, `b` in `.rodata`, `c` in `.data`. `d` is in none.
2. No. The file uses `sqrt`, and the linker must find it in a library.

</details>

## 14.3 Relocations

This is a part of `main` in `main.o`, printed by `objdump -dr`. The third column comes from a separate table in the file.

```text
  8: lui    a5,0x0                HI20 rate
  c: li     a4,8
 10: sw     a4,0(a5)              LO12_S rate
 14: li     a0,200
 18: auipc  ra,0x0                CALL_PLT with_tax
 1c: jalr   ra
 20: mv     a1,a0
 24: lui    a0,0x0                HI20 .LC0
 28: mv     a0,a0                 LO12_I .LC0
 2c: auipc  ra,0x0                CALL_PLT printf
 30: jalr   ra

```

Look at the first line. The code wants to load the upper bits of the address of `rate`, but the constant is 0. The assembler did not know the address, so it left a hole, and noted: "at distance 8, put the upper 20 bits of the address of `rate`". Such a note is a **relocation**. It has three parts: the place, the type, and the symbol. There can also be a number to add, the **addend**, for example 8 for `a[2]`.

**Table 14.3** Common types of relocations. *S* is the address of the symbol plus the addend. *P* is the address of the place that is changed.

| type | instruction | value | how it is stored |
|---|---|---|---|
| `32` | none, a pointer in the data | *S* | all 32 bits |
| `HI20` | `lui` | upper 20 bits of *S* + `0x800` | U format |
| `LO12_I` | `addi`, loads | lower 12 bits of *S* | I format |
| `LO12_S` | stores | lower 12 bits of *S* | S format, two pieces |
| `CALL_PLT` | `auipc` and `jalr` | *S* - *P* | upper 20 bits of the value + `0x800`, and its lower 12 bits |

The names begin with `R_RISCV_`, which we leave out. In assembly you can request the same parts yourself. The notation is `lui a5,%hi(rate)` and `sw a4,%lo(rate)(a5)`.

### Two examples

Suppose the linker has put the string `.LC0` at `0x80010d80`. The lower 12 bits are `0xd80`. As a signed 12-bit number, that is `0xd80` - `0x1000` = -640. So `lui` must provide 640 more than the address, which is `0x80011000`. This is what the `0x800` in the table does:

```text
0x80010d80 + 0x800 = 0x80011580      upper 20 bits: 0x80011
0x80011000 - 640   = 0x80010d80      correct
```

For a call, only the distance counts. In the final program, one `auipc` is at `0x8000020c`, and `printf` is at `0x80000740`. The distance is `0x534` = 1332. That gives `auipc ra,0x0` and `jalr 1332(ra)`.

Here is the same part of `main` after linking:

```text
800001e8: lui    a5,0x80012
800001ec: li     a4,8
800001f0: sw     a4,1808(a5)
800001f4: li     a0,200
800001f8: auipc  ra,0x0
800001fc: jalr   44(ra)
80000200: mv     a1,a0
80000204: lui    a0,0x80011
80000208: addi   a0,a0,1584
8000020c: auipc  ra,0x0
80000210: jalr   1332(ra)

```

Compare the lines. Only the constants have changed. (`mv a0,a0` is `addi a0,a0,0`, and `jalr ra` is `jalr 0(ra)`.) In this program the string is at `0x80011630`, so its low part is 1584. The linker does not understand the program. It fills in numbers. Figure 14.2 shows into which bits.

<figure>
<img src="../figures/fig14-2.svg" width="680" alt="In the middle, the address of rate, 0x80012710, in two parts. The upper part 80012 goes into the 20-bit field of lui. The lower part 710, in decimal 1808, is cut into two pieces, 0111000 and 10000, for the two fields of sw. All other bits of the two instructions stay as they were.">
<figcaption><b>Figure 14.2</b> The two relocations for <code>rate = 8;</code>. The linker writes only into the colored fields of the two instruction words.</figcaption>
</figure>

### Addresses and distances

`lui` with `addi` builds a fixed address. The program then only works if it is loaded at the place that the linker planned. `auipc` builds a distance from the current instruction. If the whole program is moved, the distances stay the same. Code that uses only distances is **position-independent**. The pseudo-instruction `la a0,name` uses this form in the assembler's default mode, with the relocation types `PCREL_HI20` and `PCREL_LO12_I`.

The pair with `auipc` hides a difficulty. Its lower part must fit the *same* distance as the upper part, and that distance counts from the `auipc`, not from the second instruction. The linker cannot find the `auipc` by itself, since the compiler may have put other instructions between them. So `PCREL_LO12_I` does not name the variable. It names a label at the `auipc`, and the linker takes the distance from there.

### Code models

The compiler must choose the instructions before anyone knows the distances. So it needs an assumption, called the **code model**.

**Table 14.4** The two usual code models on RV64.

| option | instructions | the program must be |
|---|---|---|
| `-mcmodel=medlow` | `lui` and `addi` | in the lowest or the highest 2 GiB of the address space |
| `-mcmodel=medany` | `auipc` and `addi` | anywhere, but all of it within 2 GiB |

On RV32 both reach everything. If the assumption is wrong, the linker cannot store the number in the field, and stops with a message that has frightened many beginners:

```text
relocation truncated to fit: R_RISCV_HI20 against symbol `v'
```

It means: the value does not fit into the bits of this instruction. Typical causes are a program for address `0x80000000` compiled with `medlow`, or a `jal` written by hand to a place more than 1 MiB away. Very large programs meet the limit too. A static program at a large company can have more than 2 GiB, and then the data must be sorted so that the small, frequently used variables stay near the code.

### Check yourself

1. A variable is at `0x80012abc`. Give the constants of `lui` and `lw`.
2. The linker moves `main` and `with_tax` together by `0x1000`. Does the call between them change?

<details><summary>Answers</summary>

1. The lower part is `0xabc` - `0x1000` = -1348. So `lui a5,0x80013` and `lw a4,-1348(a5)`.
2. No. *S* and *P* grow by the same amount, so *S* - *P* stays the same.

</details>

## 14.4 The linker

A linker works in two passes.

**Pass 1: places and names.** It collects the `.text` sections of all files, one after the other, then all `.rodata`, `.data`, and `.bss`. Now every section has an address, and so does every symbol. For each undefined symbol, the linker looks for a global definition with the same name.

**Pass 2: contents.** It copies the sections to their places and carries out all relocations.

<figure>
<img src="../figures/fig14-3.svg" width="640" alt="main.o has the sections text and rodata, tax.o has text, data and bss. In the program, the two text sections come first, then rodata, then data, then bss, each with its address.">
<figcaption><b>Figure 14.3</b> Two object files become one program. The addresses are those of our example, without the library.</figcaption>
</figure>

Two errors can occur in the search for names. If there is no definition, you see "undefined reference". You forgot a file or a library, or misspelled the name. If there are two, you see "multiple definition". A frequent reason is a variable that is defined in a header file, `int rate = 5;`. Every file that includes the header then defines it. The header should say `extern int rate;`, and exactly one `.c` file should define it.

Older C had an exception that you still meet. Two files could both say `int total;`, without a start value and without `extern`, and the linker silently made one variable of them, even if the types differed. Since GCC 10 (2020), this is an error by default. Many old programs stopped linking on that day. They were always wrong.

The linker compares only names. In C, it does not know types. If one file declares `extern double rate;`, the program is linked without a message, and reads the wrong bytes. A header file that both sides include protects you from this, because then the compiler can compare.

### Libraries

A **static library** such as `libm.a` is an archive of object files. The linker takes only those files that define a symbol which is still missing. Many linkers read their arguments from left to right. So a library must come *after* the files that use it: `gcc main.o -lm`, not `gcc -lm main.o`.

The rule "only what is missing" has two consequences. If you define your own `malloc`, the linker does not need the one in the library and never looks at it. And one file of a library can require others, which require others again. There is a trap in this rule. If your program has a weak `on_error` and a library contains a normal one, the weak one stays, because the name is not missing. If you give the object file itself to the linker, the normal one wins.

A program that calls only `printf` receives dozens of files, because `printf` can print floating-point numbers, and that needs a small library of its own.

### Shorter code

The compiler had to plan for the largest distance. The linker knows the real one. If `with_tax` is close, `auipc` and `jalr` can be replaced with one `jal`. This is **relaxation**. RISC-V linkers do it by default:

```text
800001b8: li     a4,8
800001bc: sw     a4,-1952(gp)
800001c0: li     a0,200
800001c4: jal    800001e8 <with_tax>
800001c8: mv     a1,a0
800001cc: lui    a0,0x80011
800001d0: addi   a0,a0,-640
800001d4: jal    800006b0 <printf>

```

The calls are now one instruction each. The access to `rate` has also become shorter. Figure 14.4 compares the two versions. The register `gp` (Section 8.2) points 2 KiB after the start of the small variables, in `.sdata` and `.sbss`, and one load or store reaches 2 KiB in both directions from there. In our program, relaxation makes `.text` and `.rodata` together 3% smaller.

<figure>
<img src="../figures/fig14-4.svg" width="680" alt="Left, eleven instructions with 44 bytes. Right, the eight that remain, with 32 bytes. The lui for the address of rate is gone, and each pair of auipc and jalr has become one jal.">
<figcaption><b>Figure 14.4</b> The same part of <code>main</code> before and after relaxation. The colored lines show what the linker shortened.</figcaption>
</figure>

When one place shrinks, everything behind it moves closer. So a call that was just too far away may now be in reach. The linker repeats its pass until nothing changes. This always ends, because it only ever removes bytes. The price is that the assembler can no longer finish anything. Even a branch within one file keeps its relocation, because the linker may remove bytes in the middle. RISC-V object files therefore contain many more relocations than those of other processors, and linking takes longer. Arm made the opposite choice. Its call is one instruction and reaches 128 MiB. If that is not enough, the linker inserts a small piece of code on the way, which jumps farther.

### Optimization across files

Relaxation changes a few instructions. But the linker is the first tool that sees the whole program, so more is possible.

**Remove what nobody uses.** With `-ffunction-sections`, the compiler puts each function into a section of its own. With `-Wl,--gc-sections`, the linker starts at the entry point, follows all relocations, and leaves out every section that it never reaches. In our example, this removes 6% of the program. On microcontrollers, it is standard.

**Optimize at link time (LTO).** With `-flto`, the object files contain the compiler's internal form of the program instead of finished code. The linker calls the compiler again with all files together. For our `main.c` and `tax.c`, the result is remarkable:

```text
80000148: li     a1,216
8000014c: lui    a0,0x80011
80000150: addi   a0,a0,636
80000154: jal    80001ea0 <printf>

```

The call is gone, and so is the calculation. The compiler saw across the border of the files that 200 with 8% tax is 216. The price is time: after a change in one file, a large part of the work must be done again. "Thin" variants keep only a summary of each file for the common part, so that most of the work can run in parallel. Chrome, Android, and many server programs are built like this.

**Arrange by use.** A processor is faster if code that runs together also lies together, because its fast memory loads code in blocks (Chapter 27). So a tool measures which parts of a running program are used most, and sorts them. In 2019, engineers at Facebook described such a tool, BOLT, that works on the finished program, after the linker. On the company's server programs it brought 5.4% on average and 8% at best, *on top of* an earlier sorting of functions and, for the largest program, link-time optimization. These programs can have more than 100 MB of code. A small program that fits into the fast memory gains nothing.

### Check yourself

1. Both `a.c` and `b.c` contain `int count = 0;` outside of functions. What happens? Name two ways to repair it.
2. Why can the assembler not relax the call to `with_tax`?
3. You use only one function of a library, but `--gc-sections` hardly makes your program smaller. Name a possible reason.

<details><summary>Answers</summary>

1. The linker reports a multiple definition of `count`. If each file needs its own, write `static`. If they share one, write `extern int count;` in one of them.
2. It sees only one file, so it does not know how far away the function will be.
3. The library may have been compiled without `-ffunction-sections`. Then one used function keeps its whole file. Or a table of function pointers mentions all functions, and each mention counts as a use.

</details>

## 14.5 Loading

The part of the operating system that starts programs is the **loader**. It uses a second table in the program file. For loading, sections do not matter, only what must be copied where, and with which rights. The linker groups sections with the same rights into **segments**, which `readelf -l` prints:

```text
Entry point 0x80000000
Type           Offset   VirtAddr   PhysAddr   FileSiz MemSiz  Flg Align
LOAD           0x000000 0x7ffff000 0x7ffff000 0x12ea4 0x12ea4 R E 0x1000
LOAD           0x013000 0x80012000 0x80012000 0x00720 0x10ac0 RW  0x1000

```

The first segment has the flags R and E, "read" and "execute". It holds `.text` and `.rodata`. It begins a little before our code, because the linker included the headers of the file. The second is R and W, "read" and "write", and holds the variables. In the second one, `MemSiz` is larger than `FileSiz`. The difference is `.bss`, mostly the stack that our startup code reserves there. The loader fills it with zeros. Figure 14.5 shows both segments.

<figure>
<img src="../figures/fig14-5.svg" width="680" alt="Left, the program file: the first segment with the headers, .text, and .rodata, 77,476 bytes, and the second with .data, 1,824 bytes. Right, memory: the first segment at 0x7ffff000 with the rights read and execute, the second at 0x80012000 with read and write. In memory, the second is followed by 66,464 bytes of zeros for .bss, which are not in the file.">
<figcaption><b>Figure 14.5</b> From the program file into memory, with the numbers of the listing above. Not to scale.</figcaption>
</figure>

When you start a program on Linux, the kernel does this:

1. It reads the header, and checks the format and the type of processor.
2. It creates an address space and maps each segment into it, with its rights. Nothing is copied yet. Chapter 31 explains how pages arrive when they are used.
3. It creates a stack, and puts on it, from `sp` upward: `argc`, the pointers of `argv` with a 0 at the end, those of the environment variables with a 0 at the end, and a table with facts about the machine, for example the size of a page.
4. It jumps to the **entry point**, whose address is in the header. (With shared libraries, the dynamic linker of Section 14.6 runs first.)

The entry point is not `main`. It is a short piece of assembly, usually called `_start`, that comes from the C library. It prepares the library, calls `main` with `argc` and `argv`, and passes the result to `exit`. That is why `main` can end with `return`.

### A different address each time

If an attacker knows the address of a function, they can jump there (Section 9.8). So today's systems put the stack, the heap, and the shared libraries at random places. This is called **ASLR**. The program's own code can move too, but only if it is position-independent (a **PIE**). Otherwise its functions stay at fixed addresses, and an attacker can still use those. Print the address of `main` and run the program twice: on Linux and macOS you see two different numbers.

A pointer in the data, such as `const char *shop = "nobody";`, contains a fixed address, however. It is wrong as soon as the program moves. So the linker leaves a list of these places in the file, and at the start every one of them is increased by the distance of the move. Large C++ programs have very many, because each table of virtual functions (Section 9.7) is full of them. This is one reason why large programs start slowly.

On a machine without an operating system, no one performs these steps for you. The next chapter does them by hand.

### Check yourself

1. Why are code and variables in different segments?
2. A program has an array of 100 MB in `.bss`. How large is its file, roughly? And its `MemSiz`?

<details><summary>Answers</summary>

1. They need different rights. Code must not be writable, so that an error or an attacker cannot change it, and data should not be executable.
2. The file contains nothing for the array, so it stays small. `MemSiz` is more than 100 MB.

</details>

## 14.6 Shared libraries

Almost every program uses `printf`. With static libraries, each program contains its own copy. A **shared library** (`.so` on Linux, `.dylib` on macOS, `.dll` on Windows) exists once. The linker only notes its name in the program. When the program starts, the **dynamic linker** maps the library into the address space and connects the names.

**Table 14.5** Two kinds of libraries.

| | static | shared |
|---|---|---|
| program file | larger, contains the code | smaller, contains names |
| memory | one copy for each program | the code is there once for all |
| a repaired library | every program must be linked again | works at the next start |
| start and calls | fast | a little slower |
| missing or wrong version | cannot happen | the program does not start, or fails later |

A shared library is at a different address in every program. So its code must be position-independent. But how does it reach a variable in *another* library, whose distance is unknown? With one more step. Each library has a **global offset table**, GOT for short, in its writable data. The dynamic linker fills it with addresses at the start. The code loads the address from the table, whose distance it knows:

```text
  0: auipc  a5,0x0                GOT_HI20 rate
  4: lw     a5,0(a5)              PCREL_LO12_I .L0 
  8: lw     a0,0(a5)
  c: ret    

```

The first two instructions load the address of `rate` from the table, and the third loads `rate` itself. (`.L0` stands for the place of the `auipc`.) Figure 14.6 shows why the code can still be shared.

<figure>
<img src="../figures/fig14-6.svg" width="680" alt="Two programs that use libtally.so. In each address space, the library has its code and, at a fixed distance, its GOT. In memory, the code of the library is there once, and both programs use it. Each program has its own GOT with its own addresses.">
<figcaption><b>Figure 14.6</b> One library in two programs. The code is the same for both and never changes. Only the tables differ.</figcaption>
</figure>

### The first call

Calls work in a similar way. A call to a function in another library goes to a small piece of code, a **stub**, in the **procedure linkage table**, or PLT. That is the "PLT" in the name `CALL_PLT`. (If the function is in the same program, the linker leaves the detour out.) This stub comes from a program for RISC-V Linux with 64 bits, which calls `tally_add` in the library `libtally.so`:

```text
tally_add's stub:
670: auipc  t3,0x2
674: ld     t3,-1648(t3)     # the slot is at 0x2000
678: jalr   t1,t3

```

The stub loads an address from its **slot** in the GOT and jumps there. It writes the return address to `t1`, not `ra`. So `ra` still points into `main`, and `tally_add` will return directly there.

What is in the slot? A program may use hundreds of library functions, and most runs call only a few of them. So the dynamic linker can wait. At first, every slot leads to the dynamic linker itself. The first call ends up there. It looks for the name, writes the address into the slot, and jumps to the function. From the second call on, the way is direct. This is **lazy binding**.

<figure>
<img src="../figures/fig14-7.svg" width="640" alt="A call through the PLT. main jumps to a stub. The stub loads an address from a slot of the GOT and jumps there. Before the first call the slot leads to the dynamic linker, which finds tally_add, writes its address into the slot, and jumps to it. Afterward the slot leads directly to tally_add.">
<figcaption><b>Figure 14.7</b> The first call goes the colored way through the dynamic linker. Every later one goes from the stub directly to the function.</figcaption>
</figure>

But all slots begin with the same address. How does the dynamic linker know which function is wanted? From two registers. The stub left its own place in `t1`, and `t3` still holds the start of the PLT. For `tally_add`, they are `0x67c` and `0x650`. The difference is 44, and the common code subtracts 44, which gives 0. For another function, `tally_twice`, the stub is at `0x690`, so `t1` is `0x69c`, and the result is 76 - 44 = 32. Each stub has 16 bytes, so this is number 2, counted from 0. A table in the program has one entry for each slot, in the same order, with the name of the function.

A debugger showed the slot in the running program:

**Table 14.6** The slot of `tally_add`. The program was loaded at `0x555555556000`, the library at `0x2aaaab2d5000`.

| moment | content of the slot | meaning |
|---|---|---|
| before the first call | `0x555555556650` | the common start of the PLT, which calls the dynamic linker |
| after the first call | `0x2aaaab2d5526` | `tally_add`, at distance `0x526` in the library |
| after the second call | the same | the dynamic linker was not asked again |

### The price

On the Mac, a call of a tiny function takes 3 cycles, and through a stub into a library 4. That is little. The larger costs are elsewhere. The compiler cannot look into the library, so it cannot optimize across the border. And a function that calls many libraries uses many stubs and slots, which take room in the fast memories. Agrawal and others proposed in 2015 to let the hardware skip the stubs, and measured at most 4%.

The search for names matters more. Each name is compared with one library after the other, through hash tables, until it is found. A program with hundreds of libraries feels this at every start.

There is a cost inside a library as well. In `tally.c`, the function `tally_twice` calls `tally_add` in the same file. Still, GCC does not insert the code of `tally_add`, and the calls go through the stub, because a program may replace `tally_add` (see below). If a library does not want this, it marks a function as hidden with `__attribute__((visibility("hidden")))`. Good libraries hide everything that is not part of their interface.

There is also a security problem. A table of function addresses that can be written at any time is a present for attackers. So some large distributions gave up lazy binding by default. The dynamic linker then fills all slots at the start and then makes the GOT read-only ("full RELRO"). The start is slower, and the program is safer. On Ubuntu 24.04, `gcc` does this for every program, and our example needed the option `-Wl,-z,lazy` to show the first call.

### The search for the file

Where does the dynamic linker look for a library? On Linux, first in the folders of the variable `LD_LIBRARY_PATH`, then in those that the program itself names (`RUNPATH`), then in a list of the system, and last in `/lib` and `/usr/lib`. If a program loads the wrong version, start it with `LD_DEBUG=libs` in front. The dynamic linker then prints every place that it tries. On macOS, `otool -L` shows the libraries that a program names.

### Interposition

On Linux, in which order are the libraries searched? First the program itself, then the libraries in the order in which they were loaded. The first definition wins, often even for calls from *inside* a library. If your program defines `malloc`, then `strdup` in the C library calls yours. This is called **interposition**. A library can protect itself against it. The GNU C library uses hidden names for most of its own calls, so your own `time` does not disturb it.

macOS and Windows work differently. There, the file notes for each name *which library* it comes from, and a second definition elsewhere is ignored. This prevents accidents, but replacing a function needs other methods.

It can be useful. On Linux, the variable `LD_PRELOAD` names a library that is loaded before all others. If it defines `malloc`, every part of the program uses it, without a change to the program. Tools that search for memory errors work like this, and so do fast replacements for `malloc`, such as Google's tcmalloc and Facebook's jemalloc. Figure 14.8 shows the search.

<figure>
<img src="../figures/fig14-8.svg" width="680" alt="Four boxes in the order of the search: a library named by LD_PRELOAD, which defines malloc, the program with main, other libraries, and the C library with strdup and its own malloc. strdup calls malloc. The search begins at the first box and ends there. The malloc of the C library is not used.">
<figcaption><b>Figure 14.8</b> The search for <code>malloc</code> on Linux when <code>LD_PRELOAD</code> names a library. The arrows between the boxes show the order.</figcaption>
</figure>

The dynamic linker can also be attacked directly. In March 2024, the engineer Andres Freund noticed that logging in to a computer took longer than usual, 0.8 instead of 0.3 seconds. The reason was a hidden program in the compression library `liblzma`, prepared over more than two years by someone who had become a trusted developer of the project. On some Linux systems, the server for remote login loaded this library, only because another library needed it. At the start, the hidden code used the dynamic linker to change one slot of the GOT. It belonged to `RSA_public_decrypt`, a function that is used to check keys. The attacker could then have run commands on every such machine. Full RELRO did not help, because the hidden code ran while the libraries were still being connected, *before* the GOT became read-only. By luck, the bad versions had mostly reached only test versions of Linux when they were found. A library that you load, even indirectly, has all the rights of your program.

### The choice

For decades, shared libraries were the normal case, because memory was expensive. Today there are good reasons on both sides. Operating systems and phones share libraries: hundreds of programs use the same ones, and one update repairs all. Servers often do the opposite. A company that builds all its programs itself, and runs a few large ones on each machine, links them statically or packs each with its own libraries into a **container**. Then it knows exactly what runs. The language Go links statically by default. The price appears on the day when a widely used library has a security hole: every program must be found, built again, and distributed.

### Check yourself

1. Why does the code go through the GOT, instead of letting the dynamic linker fill in the instructions themselves?
2. A security problem in a library is repaired. What must happen to programs that use it as a static library, and as a shared one?

<details><summary>Answers</summary>

1. Then the code would be different in every program and could not be shared. It would also have to be writable. The GOT collects all addresses in data, where each program has its own copy.
2. With a static library, each program must be linked again and distributed. With a shared one, it is enough to replace the library and restart the programs.

</details>

## Summary

- The compiler and the assembler translate one file at a time. The linker puts the files together, and the loader starts the result.
- An object file has sections (`.text`, `.rodata`, `.data`, `.bss`), symbols, and relocations. `.bss` takes no space in the file.
- A relocation says: put this part of this address at that place. `%hi` includes a correction, because `%lo` is signed.
- The linker first gives everything an address, then fills the holes. "Undefined reference" means no definition, "multiple definition" means too many.
- Relaxation shortens instructions when the real distance is small.
- The loader maps segments with their rights, clears `.bss`, prepares the stack, and jumps to `_start`, not to `main`.
- The linker sees the whole program. It can remove unused sections, and with LTO the compiler optimizes across files.
- With lazy binding, the first call of a library function goes through the dynamic linker, later ones directly.
- On Linux, the first definition in the search order wins. That allows useful tools and surprising errors. Every library that is loaded has all the rights of the program.
- Shared libraries save memory and are easy to update. They reach other libraries through the GOT and the PLT.

This chapter leaves out the assembler in one pass, the full list of relocations and of relaxations, variables that exist once per thread, symbol versions in detail, and loading a library while the program runs (`dlopen`).

## Lab 14: The heart of a linker

**Goal.** Complete a small linker that turns real object files into a program that runs. **Time:** about 155 minutes. **Files:** [lab-14.zip](https://leorium.com/arch/downloads/lab-14.zip). Unpack it, and open a terminal in its folder.

```bash
sh run.sh
```

The script compiles the small programs in `programs/` for RV32 and builds your linker. The given code opens the object files, gives the sections their addresses, and copies them. You search for names and carry out the relocations. The structures in `link.h` have the same layout as the tables in the file. At the start, 5 of 25 checks pass, because an empty answer is right for them.

**Part 1. Predictions (15 minutes).** Fill in `predict.h`.

**Part 2. Sections (15 minutes).** Write `find_section`. All names are in one long row of characters, each with a zero byte at its end. `sh_name` says where a name starts.

**Part 3. Symbols (40 minutes).** Write `find_definition` and `symbol_address`. *Hint:* a `static` variable in another file must not be found, even if the name is right.

**Part 4. Relocations (50 minutes).** Write `patch` for the five types of Table 14.3. The formats are in Sections 10.2 to 10.4. Then the test links four files with your code and runs the result on the simulated machine.

**Part 5. A static library (35 minutes).** Write `choose`. It receives object files, of which the first few belong to the program and the others to a library. It decides which files of the library are needed. *Hint:* a file that you take can need another one that you have already passed.

To see what your linker has to do, look at an object file yourself:

```bash
riscv64-unknown-elf-objdump -dr build/main.o
```

**Questions to answer afterward.** (a) Leave the `+ 0x800` out. Which checks fail, and would every program fail? (b) `main.c` and `tax.c` both have a static variable `calls`. Which part of your code keeps them apart? (c) The linked program is a file without any headers. What must the simulator know that an ELF file would have told it? (d) Your `choose` goes through the library again and again. How many times at most?

<details><summary>Solution and answers (open after trying)</summary>

```c
#define P1 0x80013
#define P2 (-0x544)
#define P3 3
#define P4 (-0x100)
#define P5 0

```

```c
uint32_t find_section(const Object *o, const char *name) {
    for (uint32_t i = 0; i < o->section_count; i++)
        if (strcmp(o->section_names + o->sections[i].sh_name, name) == 0) return i;
    return NOT_FOUND;
}

int find_definition(Object *const objects[], int n, const char *name, const Object **where, uint32_t *index) {
    int count = 0;
    for (int k = 0; k < n; k++)
        for (uint32_t i = 0; i < objects[k]->symbol_count; i++) {
            const Symbol *s = &objects[k]->symbols[i];
            if (s->st_info >> 4 != GLOBAL || s->st_shndx == UNDEF) continue;
            if (strcmp(objects[k]->strings + s->st_name, name) != 0) continue;
            *where = objects[k]; *index = i;
            count++;
        }
    return count;
}

int symbol_address(Object *const objects[], int n, const Object *o, uint32_t index, uint32_t *address) {
    const Symbol *s = &o->symbols[index];
    if (s->st_shndx == UNDEF) {
        if (find_definition(objects, n, o->strings + s->st_name, &o, &index) != 1) return 0;
        s = &o->symbols[index];
    }
    *address = o->sections[s->st_shndx].sh_addr + s->st_value;
    return 1;
}
```

```c
static uint32_t high(uint32_t v) { return (v + 0x800) & 0xfffff000; }    /* the low part is signed */
static void set_high(uint8_t *p, uint32_t v)  { put(p, (get(p) & 0x00000fff) | high(v)); }
static void set_low_i(uint8_t *p, uint32_t v) { put(p, (get(p) & 0x000fffff) | v << 20); }
static void set_low_s(uint8_t *p, uint32_t v) {
    put(p, (get(p) & 0x01fff07f) | (v >> 5 & 0x7f) << 25 | (v & 0x1f) << 7);
}

int patch(uint8_t *place, uint32_t P, uint32_t type, uint32_t value) {
    switch (type) {
    case R_32:     put(place, value); return 1;
    case R_HI20:   set_high(place, value); return 1;
    case R_LO12_I: set_low_i(place, value); return 1;
    case R_LO12_S: set_low_s(place, value); return 1;
    case R_CALL:   set_high(place, value - P); set_low_i(place + 4, value - P); return 1;
    }
    return 0;
}
```

```c
static int defines(const Object *o, const char *name) {
    const Object *where; uint32_t index;
    return find_definition((Object *const[]){ (Object *)o }, 1, name, &where, &index) > 0;
}

int choose(Object *const objects[], int program, int n, uint8_t used[]) {
    int count = program;
    for (int i = 0; i < n; i++) used[i] = i < program;
    for (int before = 0; before != count; ) {                    /* until a round finds nothing new */
        before = count;
        for (int i = 0; i < n; i++) {
            if (!used[i]) continue;
            for (uint32_t k = 1; k < objects[i]->symbol_count; k++) {        /* symbol 0 is always empty */
                if (objects[i]->symbols[k].st_shndx != UNDEF) continue;
                const char *name = objects[i]->strings + objects[i]->symbols[k].st_name;
                int j = 0;
                while (j < n && !(used[j] && defines(objects[j], name))) j++;
                if (j < n) continue;                             /* a used object defines it already */
                for (j = program; j < n && !defines(objects[j], name); j++) { }
                if (j < n) { used[j] = 1; count++; }
            }
        }
    }
    return count;
}
```

(a) The two checks with `R_HI20`, the one for `R_CALL`, and the run of the linked program. A program works by chance if bit 11 is 0 in all its addresses and distances. (b) The relocation contains the number of the symbol in its own file. The name is only used if that symbol is undefined, and then only global symbols count. (c) Where to put the bytes, and where to start. We tell it the address, and the first instruction is the entry point. The size of `.bss` does not matter here, because our file contains the zeros. (d) Each round except the last takes at least one file. So with *n* files in the library there are at most *n* + 1 rounds. Real linkers keep a list of missing names instead, and an index of the library.

</details>

## Quiz 14

Allow 60 minutes, on paper, without a computer. Questions 9 to 12 are of the kind that a graduate course asks.

1. Say which tool reports each error: (a) a misspelled `#include` file, (b) a call with too few arguments, (c) a function that is declared but defined nowhere, (d) an unknown instruction in a `.S` file.

2. For each name, give the letter that `nm` prints:

    ```c
    int limit = 10;
    static int hits;
    extern int other;
    static int helper(int x) { return x + other; }
    int run(int n) { hits++; return helper(n) + limit; }
    ```

    Assume that the compiler keeps `helper` as a function.

3. A global array `int t[100]` is at `0x80003f80`. Give the constants of `lui` and `lw` that load `t[40]`.

4. A call is at `0x80001000`, and its target is at `0x80000400`. Give the constants of `auipc` and `jalr`. Could relaxation make one `jal` of it?

5. `tax.c` defines `int rate = 5;`. A student writes `extern float rate;` in `main.c` and prints the variable. Which tool complains, and what is printed: 5, 0, or something else? *Hint:* Chapter 5.

6. Why does the command `cc -lm main.o` fail on some systems, while `cc main.o -lm` works?

7. A program has 200 KB of code, 10 KB of constants, 20 KB in `.data`, and 1 MB in `.bss`. Give `FileSiz` and `MemSiz` of the two segments, without headers.

8. A shared library is used by 30 running programs. Which of its sections exist once in memory, and which 30 times? Where is the GOT?

9. A section begins with a call to `far`, 8 bytes long. After it come 10 calls to near functions, 8 bytes each, and then other code that cannot shrink. `far` is 1,048,600 bytes after the first call. `jal` reaches at most 1,048,574 bytes forward. The linker goes through the calls from the first to the last. (a) What does it do with the first call in the first pass, and in the second? (b) Someone proposes to go from the last to the first, to save a pass. Does this always need only one pass?

10. A program defines `int log(const char *text)` for its messages. It is linked with a shared library for statistics that uses the function `log` of the mathematics library, a logarithm. Describe what happens, and in which tool or at which moment an error is reported. Give two ways in which the author of the *library* could have prevented it.

11. A program loads 300 libraries. At the start, 80,000 names must be found. On average, 100 libraries are asked for each name, and each question takes 15 ns. (a) How long does the start take? (b) A run uses 3% of the 60,000 functions among these names. What does lazy binding bring? The other 20,000 are variables. (c) The team links 290 of the libraries statically into the program. What remains, roughly, and what do they lose?

12. A company runs 2,000 different services. Each is linked statically and has 60 MB, of which 8 MB are the same cryptographic library. Would shared libraries be better? Estimate what they would save if each machine runs 5 services, name what else speaks for and against them, and decide.

<details><summary>Answers</summary>

1. (a) The preprocessor. (b) The compiler. (c) The linker. (d) The assembler.

2. `limit` D, `hits` b, `other` U, `helper` t, `run` T.

3. The address is `0x80003f80` + 160 = `0x80004020`. The lower part is `0x020` = 32 and the upper part `0x80004`: `lui a5,0x80004` and `lw a0,32(a5)`.

4. The distance is `0x400` - `0x1000` = `-0xc00` = -3072. The lower 12 bits are `0x400` = 1024, and the rest is -4096: `auipc ra,0xfffff` and `jalr 1024(ra)`. Yes, `jal` reaches 1 MiB in both directions.

5. None. The linker compares only names. The bits of the integer 5 are read as a `float`: a tiny subnormal number, about $7 \times 10^{-45}$. With `%f` it is printed as `0.000000`.

6. The linker reads the library first, when no symbol is missing yet, and takes nothing from it. Then `main.o` needs a function, and no library follows. (It works where `libm` is a shared library and the linker notes it in any case. Ubuntu's linker notes only libraries that are needed *at that point*.)

7. The first segment: 210 KB and 210 KB. The second: 20 KB in the file and about 1 MB + 20 KB in memory.

8. `.text` and `.rodata` exist once. `.data`, `.bss`, and the GOT exist once for each program, because the programs change them independently.

9. (a) In the first pass the distance is 1,048,600, too far, so the call stays. The 10 near calls shrink by 4 bytes each, so `far` comes 40 bytes closer: 1,048,560. In the second pass, the first call becomes a `jal`. A third pass finds nothing more to do. (b) No. Here it would need only one pass that changes something. But calls can also go backward, over code in front of them, and then the other direction would be better. In general the linker must repeat until nothing changes.

10. No tool stops with an error. The compiler gives a warning, because it knows the standard function `log` and its type. With a name that is not in the C standard, even this warning would be missing. The linker finds `log` in the program and is content. When the library calls `log`, the dynamic linker searches the program first and finds the wrong function. It receives a floating-point number where it expects an address, and the program crashes, or prints nonsense, far from the cause. The library could include the logarithm statically and hide the name, so that no search happens. Or it could load the mathematics library itself, ask for the address of `log` in exactly that library, and call through this pointer (`dlopen` and `dlsym`). Two ideas that sound right do not help. The option `-Bsymbolic` binds only functions that the library defines itself. And a version attached to the name does not stop a definition in the program that has no version. The author of the program could make the function `static`, or choose a name with a prefix.

11. (a) $80{,}000 \times 100 \times 15$ ns = 0.12 s. (b) The 20,000 variables must be found at the start: 0.03 s. Of the functions, 1,800 are searched later, less than 0.003 s in total. So the start takes a quarter of the time. (c) Most names are now settled by the linker, once and for all. If the names are spread evenly, about 80,000 × 10 / 300 = 2,700 remain, and at most 11 places are asked for each: 2,700 × 11 × 15 ns = 0.4 ms. They lose the ability to replace one library alone, and memory if several programs use the same ones. Linking takes much longer.

12. On one machine, sharing saves 4 of 5 copies of 8 MB, that is 32 MB, almost nothing on a server with hundreds of gigabytes. For shared libraries speaks the update: a security hole in the library is repaired by replacing one file on each machine, instead of building and distributing 2,000 programs of 60 MB, 120 GB in total. Against them: a new version may break some of the services, and one cannot test all combinations. With static linking, each service moves to the new version when its tests pass, and the running program is exactly the tested one. A company with an automatic system that can rebuild and distribute everything within hours should link statically. Without such a system, the cryptographic library alone could be shared. The important point is to know which programs contain which version.

If you missed question 1 or 5, reread Sections 14.1 and 14.4. For 2, reread 14.2; for 3 and 4, 14.3; for 6, 14.4; for 7, 14.5; and for 8, 14.6. Question 9 belongs to Section 14.4, and questions 10 to 12 to Section 14.6.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| preprocessor | 前置處理器 | static library | 靜態函式庫 |
| assembler | 組譯器 | shared library | 共享函式庫 |
| linker | 連結器 | dynamic linker | 動態連結器 |
| loader | 載入器 | global offset table (GOT) | 全域偏移表 |
| object file | 目的檔 | procedure linkage table (PLT) | 程序連結表 |
| section, segment | 區段、節區 | position-independent code | 位置無關程式碼 |
| symbol | 符號 | entry point | 進入點 |
| relocation | 重定位 | lazy binding | 延遲繫結 |
| code model | 程式碼模型 | interposition | 符號介入 |
| link-time optimization | 連結時最佳化 | weak symbol | 弱符號 |

## References

1. David A. Patterson and John L. Hennessy, *Computer Organization and Design: The Hardware/Software Interface*, RISC-V Edition, 2nd ed., Morgan Kaufmann, 2021. Section 2.12, "Translating and Starting a Program", pp. 131–140.
2. RISC-V International, *RISC-V ABIs Specification*. The chapters on ELF: relocations, relaxation, and the procedure linkage table.
3. Ulrich Drepper, ["How To Write Shared Libraries"](https://www.akkadia.org/drepper/dsohowto.pdf), 2011. Sections 1.5 and 1.6, pp. 4–14, on the costs of dynamic linking; Section 2, pp. 15–33, on reducing them. Worth reading in full. The numbers are old, but the reasons are not.
4. Maksim Panchenko, Rafael Auler, Bill Nell, and Guilherme Ottoni, "BOLT: A Practical Binary Optimizer for Data Centers and Beyond", *CGO 2019*, pp. 2–14. [doi:10.1109/cgo.2019.8661201](https://doi.org/10.1109/cgo.2019.8661201). Worth reading in full. The programs belong to one company and were measured by the authors of the tool.
5. Varun Agrawal, Abhiroop Dabral, Tapti Palit, Yongming Shen, and Michael Ferdman, "Architectural Support for Dynamic Linking", *ASPLOS 2015*, pp. 691–702. [doi:10.1145/2694344.2694392](https://doi.org/10.1145/2694344.2694392). The idea of skipping the stubs.
6. Andres Freund, ["backdoor in upstream xz/liblzma leading to ssh server compromise"](https://www.openwall.com/lists/oss-security/2024/03/29/4), mailing list oss-security, March 29, 2024.
