# Chapter 3. Pointers, arrays, and data layout

A processor does not know what an array or a structure is. It knows memory as a long row of numbered bytes, and it can load or store a few of them at a given address. Everything else in this chapter is built by the C compiler on top of that row. A variable names a few bytes, a pointer holds an address, an array is a block of equal pieces, a string is an array that ends in a zero byte, and a structure is a block with fixed slots. Whenever something in this chapter seems strange, draw the row of bytes. Nearly every rule can be read from the picture.

By the end of the chapter you should be able to:

- draw any C object as bytes in memory, in the order the machine stores them;
- follow a program with pointers line by line, and say which variable each line changes;
- change a caller's variable, including a caller's pointer, from inside a function;
- predict the result of pointer arithmetic, `sizeof`, and `strlen`;
- walk a linked list;
- lay out a structure by hand and reorder it to waste less space;
- read function pointer declarations, and pass a function to other code;
- say which RISC-V instructions a member access or an array index becomes.

You need Chapter 1 (registers, memory, loads and stores) and Chapter 2 (hexadecimal, shifts, conversions, and undefined behavior). Where memory comes from, and how long an object lives, is the subject of Chapter 4.

The model machine of this book is RV32. Your own computer is almost certainly a 64-bit machine, so where the two differ, the text gives both answers.

## 3.1 Memory as a row of bytes

### Byte order

Picture a street of mailboxes, numbered from 0. Memory is that street: each mailbox holds one byte, and its number is the byte's address. A value larger than one byte fills several neighboring mailboxes, and *the address of the value is the address of the first one*, the lowest.

That leaves a question. When the 32-bit number `0x12345678` is stored at address `0x1000`, which of its four bytes goes into the first mailbox?

<figure>
<img src="../figures/fig3-1.svg" width="620" alt="0x12345678 at address 0x1000. Little-endian: 78 at 0x1000, 56 at 0x1001, 34 at 0x1002, 12 at 0x1003. Big-endian: 12, 34, 56, 78.">
<figcaption><b>Figure 3.1</b> The number <code>0x12345678</code> stored at address <code>0x1000</code> in the two byte orders.</figcaption>
</figure>

In **little-endian** order the least significant byte, `0x78`, comes first. The RISC-V machines in this book, x86 machines, and nearly all phones and laptops work this way. In **big-endian** order the most significant byte comes first.

Byte order is invisible as long as a program stores and loads the number as a whole, because the load undoes what the store did. It shows when the bytes are looked at one at a time, or when they travel to another machine. If a little-endian machine sends these four bytes in address order and a big-endian machine reads them as one number, it gets `0x78563412`. Network protocols therefore fix one order for everyone. They chose big-endian, which is also called network byte order.

A program can put a number together from single bytes with the shifts of Chapter 2. The result does not depend on the byte order of the machine that runs it:

```c
/* b[0] to b[3] arrived from a network, highest byte first */
uint32_t x = (uint32_t)b[0] << 24 | (uint32_t)b[1] << 16
           | (uint32_t)b[2] <<  8 | (uint32_t)b[3];
```

The casts are needed for the reason given in Section 2.7: without them, `b[0]` would become a signed `int` before the shift.

### Types and sizes

The **type** of a variable tells the compiler two things: how many bytes the variable occupies, and how to interpret them. The operator `sizeof` gives the number of bytes. C fixes only `sizeof(char)`, at 1. The other sizes are chosen by each platform's **application binary interface** (ABI), the set of rules that lets separately compiled code work together.

**Table 3.1** Sizes in bytes.

| type | RV32 | RV64, and Arm64 Macs |
|---|---|---|
| `char` | 1 | 1 |
| `short` | 2 | 2 |
| `int`, `float` | 4 | 4 |
| `long` | 4 | 8 |
| `long long`, `double` | 8 | 8 |
| any address, `size_t` | 4 | 8 |

Two rows differ between the columns, `long` and the addresses. When the width of a number matters, use the types from `<stdint.h>`, such as `int32_t`.

The result of `sizeof` has the unsigned type `size_t`, which `printf` prints with `%zu`. Because it is unsigned, the conversion rule of Section 2.7 applies when you compare it with an `int`: `-1 < sizeof x` is false.

One more name for sizes: a word is 32 bits in RISC-V, on RV64 as well. A **halfword** is 16 bits and a **doubleword** is 64. Some books use "word" for the width of an address instead, so check which meaning a book uses.

### Check yourself

1. `uint32_t x = 0xCAFE0042;` is stored at address `0x1000`. Which byte is at `0x1000` and which is at `0x1003`, on a little-endian machine and on a big-endian one?
2. A little-endian machine shows the bytes `2C 01 00 00` at the address of an `int`. What is its value?

<details><summary>Answers</summary>

1. Little-endian: `0x42` at `0x1000` and `0xCA` at `0x1003`. Big-endian: `0xCA` at `0x1000` and `0x42` at `0x1003`.
2. The first byte is the least significant one, so the number is `0x0000012C` = 256 + 44 = 300.

</details>

## 3.2 Pointers

### A variable that holds an address

A **pointer** is a variable whose value is an address. You have already met one: in Table 1.2, register `a0` held the address of `v[1]`, and the instruction `lw a4,0(a0)` went to that address to fetch a number. C has two operators for these two steps.

- `&x`, read "address of `x`", gives the address of the variable `x`.
- `*p`, read "what `p` points at", goes to the address held in `p` and names the variable found there. This is called **dereferencing** `p`.

A pointer must be declared with the type of the thing it points at. `int *p;` declares `p`, a pointer to an `int`. Here the star is part of the *type* and does not go anywhere. So `int *p = &x;` puts the address of `x` into `p`, exactly as `int *p; p = &x;` does.

Follow these lines one at a time. They are worth the effort, since everything later in the chapter repeats the same few moves.

```c
int x = 7, y = 20;
int *p = &x;         /* 1. p holds the address of x        */
*p = 42;             /* 2. write 42 where p points: into x */
y = *p + 1;          /* 3. read where p points             */
p = &y;              /* 4. change p itself                 */
*p = 5;              /* 5. now this writes into y          */
```

**Table 3.2** The three variables after each line. On this imaginary run, `p` is stored at address `0x1000`, `x` at `0x1004`, and `y` at `0x1008`.

| after line | `p` | `x` | `y` | what happened |
|---|---|---|---|---|
| 1 | `0x1004` | 7 | 20 | the address of `x` went into `p` |
| 2 | `0x1004` | **42** | 20 | `p` leads to `x`, so `x` changed. `p` did not |
| 3 | `0x1004` | 42 | **43** | the value at `0x1004` was read, and 1 was added |
| 4 | **`0x1008`** | 42 | 43 | `p` changed. Neither number did |
| 5 | `0x1008` | 42 | **5** | the same `*p = ` now changes `y` |

<figure>
<img src="../figures/fig3-2.svg" width="620" alt="After line 3, p at 0x1000 holds 0x1004 and its arrow leads to x, which is 42; y is 43. After line 5, p holds 0x1008 and its arrow leads to y, which is 5; x is still 42.">
<figcaption><b>Figure 3.2</b> The variables after line 3 and after line 5. Assigning to <code>p</code> moves the arrow. Assigning to <code>*p</code> changes the number at its end.</figcaption>
</figure>

Lines 4 and 5 show the difference that causes most confusion. Without a star on the left, `p = ...` changes *where the pointer leads*. With a star, `*p = ...` changes *what is there*.

The type of a pointer matters to `*`. An `unsigned char *` and an `int *` may hold the same address, but the first reads one byte there and the second reads four.

### Pointer parameters

Why use an address when the variable has a name? The first reason is function calls. C passes arguments **by value**: a function receives copies. This function therefore does nothing useful:

```c
void swap_copies(int a, int b) { int t = a; a = b; b = t; }
```

After `swap_copies(x, y)`, the function has exchanged its own two copies, and `x` and `y` are as before. To change the caller's variables, the function must know where they are:

```c
void swap_ints(int *a, int *b) {
    int t = *a;      /* read the first number, through a    */
    *a = *b;         /* copy the second over the first      */
    *b = t;          /* put the first where the second was  */
}
```

The call is `swap_ints(&x, &y)`. The two addresses are copied as well, but a copy of an address leads to the same place. This is what the `&r` in `ckd_add(&r, a, b)` was for in Section 2.6: the function returns whether the sum overflowed, and it writes the sum itself into the caller's `r`.

### The null pointer

A **null pointer** points at nothing. Write it as `NULL`, or `nullptr` in C23, and use it to say "not found" or "end of the list". It never equals the address of a variable. Dereferencing it is undefined behavior. Most operating systems stop the program with a segmentation fault, but C does not promise even that, so test a pointer that may be null before you follow it.

### Pointers to pointers

A pointer is itself a variable, so it has an address, and another pointer can hold that address. After

```c
int x = 0x12345678;
int *p = &x;        /* p holds the address of x */
int **pp = &p;      /* pp holds the address of p */
```

`*pp` is `p`, and `**pp` is `x`. Read `**pp` as two steps: go to where `pp` leads and find `p`, then go to where `p` leads and find `x`.

<figure>
<img src="../figures/fig3-3.svg" width="620" alt="Twelve bytes from address 0x1000. pp holds 04 10 00 00, the address of p. p holds 08 10 00 00, the address of x. x holds 78 56 34 12.">
<figcaption><b>Figure 3.3</b> The variables <code>pp</code>, <code>p</code>, and <code>x</code> of this code on RV32, one cell per byte, in little-endian order. The bytes of <code>pp</code> are the address <code>0x00001004</code>, where <code>p</code> begins.</figcaption>
</figure>

There is no new rule here, and no new reason either. A function that should change a caller's `int` receives an `int *`. A function that should change a caller's `int *` receives an `int **`. Section 3.4 has an example.

### Check yourself

1. What do `a`, `b`, and `*q` hold at the end? `int a = 1, b = 2; int *q = &a; *q = b; q = &b; *q = 9;`
2. `void reset(int *p) { p = NULL; }` is called as `reset(q);`. What is `q` afterward, and why?
3. In Figure 3.3, what are `pp`, `*pp`, and `&x` as addresses?

<details><summary>Answers</summary>

1. `*q = b` copies 2 into `a`. Then `q` moves to `b`, and `*q = 9` changes `b`. So `a` is 2, `b` is 9, and `*q` is 9.
2. Unchanged. The function received a copy of the address and changed only that copy. It is `swap_copies` again, with a pointer as the value that is copied. To change `q` itself, the function would need its address, `&q`, and a parameter of type `int **`.
3. `0x1004`, `0x1008`, and `0x1008`. `*pp` is `p`, which holds the address of `x`.

</details>

## 3.3 Arrays and pointer arithmetic

An **array** is a fixed number of elements of one type, stored side by side with no gaps. `int a[5]` occupies 5 × 4 = 20 bytes.

Adding an integer to a pointer moves it by that many *elements*, not bytes. If houses are 4 meters wide, "three houses further" means 12 meters further. For a pointer `p` to a type `T`,

$$\text{address held in } (p + n) = \text{address held in } p + n \times \texttt{sizeof(T)}.$$

<figure>
<img src="../figures/fig3-4.svg" width="640" alt="int a[5] at 0x1000, five 4-byte elements holding 10, 20, 30, 40 and 50. p points at a[0], p + 1 four bytes later, p + 3 twelve bytes later at a[3], and a + 5 one past the end at 0x1014.">
<figcaption><b>Figure 3.4</b> <code>int a[5] = {10, 20, 30, 40, 50}</code> stored at <code>0x1000</code>, with <code>p = &amp;a[0]</code>. Adding 1 moves the pointer 4 bytes. The address one past the end is <code>0x1014</code>.</figcaption>
</figure>

In Figure 3.4, `p + 3` is `0x1000` + 3 × 4 = `0x100C`, the address of `a[3]`. Subtraction runs the rule backward: the difference of two pointers is the distance in bytes divided by the element size, so `&a[3] - p` is 12 / 4 = 3.

Indexing is defined by this arithmetic: `p[i]` means exactly `*(p + i)`. Start at `p`, move `i` elements, and dereference. This is why the first element has index 0. It is zero elements away from the start.

With an `unsigned char *`, one step is one byte. That makes it possible to look inside any variable. This program prints the bytes of Figure 3.1:

```c
uint32_t x = 0x12345678;
unsigned char *b = (unsigned char *)&x;   /* view x one byte at a time */
for (int i = 0; i < 4; i++)
    printf("byte %d: 0x%02x\n", i, b[i]);
```

```text
byte 0: 0x78
byte 1: 0x56
byte 2: 0x34
byte 3: 0x12

```

The cast `(unsigned char *)&x` keeps the address and changes only the type, and so the size of a step and the number of bytes that `b[i]` reads.

A two-dimensional array is an array of arrays. `int m[3][4]` is three rows of four `int`s, stored one row after another. Element `m[i][j]` therefore starts (4*i* + *j*) × 4 bytes from the beginning. For `m[1][2]` that is (4 + 2) × 4 = 24 bytes. The row length, 4, appears in the formula and the number of rows does not, so a function that receives such an array must know the row length: `void f(int m[][4])`.

### The limits

Pointer arithmetic is defined only inside one array. The result must point at an element or at the position just past the last one. (A single variable counts as an array of one element.) The one-past-the-end pointer may be computed and compared but not dereferenced, and it makes this loop correct. (Here `a` alone means `&a[0]`. Section 3.4 explains why.)

```c
int sum = 0;
for (int *r = a; r != a + 5; r++)
    sum += *r;
```

`r` stops at `a + 5` without reading there. Going any further is undefined behavior, and so is subtracting pointers into two different arrays.

C checks none of this. The loop below runs one step too far:

```c
for (int i = 0; i <= 5; i++)      /* bug: should be i < 5 */
    sum += a[i];
```

Compiled normally, it reports no error. It prints some number, and the number may change with the optimization level. In Section 2.6, `-fsanitize=undefined` made the program report an overflow. Adding `address` to it catches bad memory accesses as well. With `cc -g -fsanitize=address,undefined`, the same program stops at the bad read and names the line:

```text
oob.c:8:16: runtime error: index 5 out of bounds for type 'int[5]'
```

Use these two checkers for every C program you write while learning.

### Check yourself

1. `int *p`, `char *c`, and `double *d` all hold `0x1000`. What addresses are `p + 3`, `c + 3`, and `d + 3`?
2. `int a[10];` What is `&a[7] - &a[2]`? What is `(char *)&a[7] - (char *)&a[2]`?

<details><summary>Answers</summary>

1. `0x100C`, `0x1003`, and `0x1018`: 3 steps of 4, 1, and 8 bytes. (24 is `0x18`.)
2. 5 elements, and 5 × 4 = 20 bytes.

</details>

## 3.4 Array-to-pointer decay

An array and a pointer are different things. The array `int a[5]` is 20 bytes of data. A pointer is one address. They look alike in C because of one conversion: when the name of an array appears in an expression, the compiler almost always replaces it with a pointer to the first element. This is called **array-to-pointer decay**. It makes `int *p = a;` a short way to write `int *p = &a[0];`, and it is why `a[i]` works by the rule for `p[i]`.

The array stays an array in only a few places. The two that matter in practice are the operand of `sizeof` and the operand of `&`. (The others are C23's `typeof` and a string literal that initializes a `char` array.) For `short nums[5]`:

**Table 3.3** Decay and its exceptions.

| expression | meaning | result |
|---|---|---|
| `sizeof nums` | no decay: the size of the whole array | 10 |
| `nums + 1` | decay: a pointer to a `short`, moved by one `short` | 2 bytes on |
| `&nums + 1` | no decay: a pointer to a whole `short[5]`, moved by one of those | 10 bytes on |

`nums` and `&nums` lead to the same address. They differ in type, and the type decides how far one step goes.

### Array parameters

Decay has its largest effect in function calls. What does this program print on RV32?

```c
void inside(short arr[], int n) {
    printf("%zu %d\n", sizeof arr, n);
}

int main(void) {
    short nums[5] = {1, 2, 3, 99, 100};
    printf("%zu\n", sizeof nums);
    inside(nums, sizeof nums / sizeof nums[0]);
    return 0;
}
```

Take it one step at a time.

1. In `main`, `nums` is the operand of `sizeof`, so it does not decay. The first line of output is 5 × 2 = 10.
2. `sizeof nums / sizeof nums[0]` is 10 / 2 = 5, the number of elements. This is the standard way to count the elements of an array.
3. In the call, `nums` decays, so `inside` receives an address. C has no array parameters at all. The declaration `short arr[]` is silently rewritten to `short *arr`, and `sizeof arr` is the size of a pointer.

The output on RV32 is `10`, then `4 5`. On a 64-bit machine it is `10`, then `8 5`. Figure 3.5 shows why. The ten bytes stay in `main`, and only an address is copied.

<figure>
<img src="../figures/fig3-5.svg" width="620" alt="Above, main's array nums, ten bytes holding five shorts. Below, inside's parameter arr, a 4-byte pointer to the first element of nums, and n, which is 5.">
<figcaption><b>Figure 3.5</b> The call <code>inside(nums, 5)</code> on RV32. The array stays where it is, and the parameter <code>arr</code> is a 4-byte pointer to its first element.</figcaption>
</figure>

Two rules of C programming follow. First, a function can change the elements of an array passed to it, because it works on the caller's array and not on a copy. Second, a function cannot find out how long the array is, so the length must be passed as a separate argument.

### A pointer as a result

The next function receives an array and its length. It should make the caller's pointer point at the largest element, so its third parameter is the address of that pointer:

```c
/* Makes *out point at the largest of a[0] ... a[n-1]. */
void point_at_max(int *a, int n, int **out) {
    int *best = a;
    for (int i = 1; i < n; i++)
        if (a[i] > *best) best = &a[i];
    *out = best;
}
```

After `int *m; point_at_max(a, 4, &m);` with `a` holding `{6, 18, 8, 2}`, `m` points at `a[1]`. Had the parameter been `int *out`, the assignment `out = best` would have changed only the function's own copy.

### Check yourself

1. On RV32, `void f(int arr[]) { printf("%zu\n", sizeof arr); }` is called as `f(nums)` after `int nums[6]; printf("%zu ", sizeof nums);`. What is printed?
2. For `int a[4]`, how many bytes past `a` are `a + 1` and `&a + 1`?

<details><summary>Answers</summary>

1. `24 4`. In the caller, 6 × 4 = 24. In `f`, `arr` is a pointer. On a 64-bit machine the second number is 8.
2. 4 and 16. `a + 1` moves one `int`, and `&a + 1` moves one whole `int[4]`.

</details>

## 3.5 Strings

C has no string type. A **string** is a sequence of `char` values that ends with a byte of value 0, the **terminator**, written `'\0'`. Functions such as `strlen` and `printf("%s")` read bytes until they meet it.

<figure>
<img src="../figures/fig3-6.svg" width="620" alt="s is six bytes, 68 65 6c 6c 6f 00: strlen 5, sizeof 6. buf is eight bytes, 68 69 and six zeros: strlen 2, sizeof 8.">
<figcaption><b>Figure 3.6</b> The bytes of <code>char s[] = "hello"</code> and <code>char buf[8] = "hi"</code>. <code>strlen</code> counts the bytes before the first <code>00</code>. <code>sizeof</code> counts every byte of the array.</figcaption>
</figure>

`sizeof` and `strlen` answer different questions. `sizeof` gives the space an object occupies and is known at compile time. `strlen` walks the bytes at run time and does not count the terminator.

**Table 3.4** `sizeof` and `strlen`. The third row depends on the machine. (`const` is explained at the end of this section.)

| declaration | `sizeof` | `strlen` | why |
|---|---|---|---|
| `char s[] = "hello"` | 6 | 5 | five letters and the terminator |
| `char buf[8] = "hi"` | 8 | 2 | the rest of the array is filled with zeros |
| `const char *t = "hello"` | 4 on RV32, 8 on 64-bit | 5 | `t` is a pointer, not an array |
| `char e[] = "ab\0cd"` | 6 | 2 | `strlen` stops at the first zero byte |

Copying a string takes `strlen(s) + 1` bytes. Forgetting the `+ 1` is one of the most common errors in C. The copy looks right, and the terminator lands one byte outside the destination.

### Two ways to declare a string

`char s[] = "hello"` creates an array and copies the letters into it, so `s[0] = 'J'` is fine. `const char *t = "hello"` creates only a pointer. It leads to the **string literal** itself, which a program must not modify. The compiler may keep literals in read-only memory and may store equal ones only once.

### `const`

The keyword `const` makes the compiler reject an assignment. With a pointer there are two things that could be protected, the pointer and what it points at, and the position of the word decides. To the left of the star it protects the target. To the right of the star it protects the pointer.

**Table 3.5** `const` and pointers, for `int x, y;` and a `p` that starts as `&x`.

| declaration | `*p = 5` | `p = &y` |
|---|---|---|
| `const int *p` | error | allowed |
| `int *const p` | allowed | error |

The first form is far more common. A parameter such as `const char *s` is a promise to the caller: this function reads your string and does not change it.

### Check yourself

1. On RV32, `char s[] = "risc-v";` and `const char *t = "risc-v";`. Give `sizeof s`, `strlen(s)`, and `sizeof t`. Which of `s[0] = 'R'` and `t[0] = 'R'` compiles?
2. The library function `strcpy(dst, src)` copies the string `src` to `dst`. How many bytes does `strcpy(dst, "pipeline")` write?

<details><summary>Answers</summary>

1. 7, 6, and 4. Only `s[0] = 'R'` compiles, because `t` points at `const char`.
2. 9: eight letters and the terminator.

</details>

## 3.6 Structures

### Members and pointers to structures

A **structure** groups values of possibly different types into one object. Its parts are its **members**, and each sits at a fixed **offset**, a distance in bytes from the start.

```c
struct node {
    int          value;
    struct node *next;       /* the next node, or NULL at the end */
};
```

If `a` is a `struct node`, then `a.value` names its first member. If `n` is a pointer to a `struct node`, then `(*n).value` does: follow the pointer, then pick the member. This is needed so often that it has its own notation, `n->value`.

Unlike an array, a structure does not decay. Assigning it or passing it to a function copies all of its members, so a function that should change the caller's structure needs its address, as with any other variable.

### Linked lists

The second member of `struct node` looks odd at first: how can a node contain a node? It does not. It contains a *pointer*, 4 bytes on RV32, whatever that pointer leads to. Structures that hold the addresses of other structures can form chains of any length. The simplest is the **linked list**:

```c
struct node c = {30, NULL};
struct node b = {20, &c};
struct node a = {10, &b};
printf("%d\n", sum_list(&a));     /* 60 */
```

<figure>
<img src="../figures/fig3-7.svg" width="620" alt="Three nodes in memory. a at 0x2000 holds 10 and the address 0x2040. c at 0x2010 holds 30 and a null pointer. b at 0x2040 holds 20 and the address 0x2010. Following next from a leads to b and then to c.">
<figcaption><b>Figure 3.7</b> The list on RV32, with addresses chosen for the example. Each <code>next</code> holds the address of the following node, and the last one is null.</figcaption>
</figure>

The nodes need not be neighbors in memory. Only the addresses connect them. In Figure 3.7, take `a.next->value` one step at a time: `a.next` is `0x2040`, and the member `value` of the structure at `0x2040` is 20. In the same way, `a.next->next->value` goes on to `0x2010` and finds 30.

An array is walked by adding to a pointer. A list is walked by *replacing* the pointer with the address stored in the node:

```c
int sum_list(const struct node *head) {
    int sum = 0;
    for (const struct node *n = head; n != NULL; n = n->next)
        sum += n->value;
    return sum;
}
```

The loop ends at the null pointer. It works for an empty list too, because then `head` itself is null and the body never runs. A list has a price: its nodes may lie far apart, so walking it has little of the spatial locality of Section 1.7. Chapter 4 creates and removes nodes while the program runs.

### Check yourself

1. In Figure 3.7, what are `b.next`, `b.next->value`, and `b.next->next`?
2. Write a function `int length(const struct node *head)` that counts the nodes of a list.

<details><summary>Answers</summary>

1. `0x2010`, 30, and the null pointer.
2. `int n = 0; for (; head != NULL; head = head->next) n++; return n;`. Changing `head` is safe, since it is the function's own copy.

</details>

## 3.7 Alignment and padding

### Offsets with gaps

Here is a structure with three members of different sizes.

```c
struct foo {
    int32_t     a;
    char        b;
    struct foo *c;
};
```

Members are stored in the order in which they are declared. On RV32, `a` takes 4 bytes, `b` takes 1, and the pointer `c` takes 4, which adds up to 9. The compiler reports that `sizeof(struct foo)` is 12. The missing 3 bytes are **padding**, unused bytes that the compiler inserted, and the reason for them lies in the hardware.

### Alignment

The **alignment** of a type is the number that its addresses must be multiples of. An `int` with alignment 4 may start at address 0, 4, or 8, but not at 5 or 6. In this book's ABIs, every basic type is aligned to its own size.

Even for a single byte, memory hardware usually fetches a whole block, and each block starts at a multiple of its own size. The cache lines of Chapter 1 are such blocks. Figure 3.8 shows a simple memory with blocks of 4 bytes. An `int` at address 4 fills one block and arrives in one access. An `int` at address 1 lies partly in one block and partly in the next, so the hardware needs two accesses and must then join the pieces.

<figure>
<img src="../figures/fig3-8.svg" width="620" alt="Bytes 0 to 11 in three 4-byte blocks. An int at address 4 fills the middle block. An int at address 1 covers bytes 1 to 3 of the first block and byte 4 of the second.">
<figcaption><b>Figure 3.8</b> A memory that delivers aligned 4-byte blocks. The aligned <code>int</code> needs one access, and the misaligned one needs two.</figcaption>
</figure>

With larger blocks, fewer addresses cause trouble, but a value that crosses the edge of a block can still cost extra. If every value starts at a multiple of its size, and all sizes are powers of 2, no value can cross the edge of a block at least as large as itself. That is why compilers align everything.

RISC-V leaves the treatment of a misaligned load to each system. The hardware may perform it, perhaps slowly, or the program may be stopped, or a software handler may put the value together from smaller pieces. In a simulation made for this chapter, such a handler ran 194 instructions to replace one load. C is stricter: converting an address to a pointer type whose alignment it does not satisfy is already undefined behavior.

### The layout rules

The compiler lays out a structure with three rules:

1. Place the members in order, each at the next offset that is a multiple of its alignment. An array has the alignment of its elements.
2. The alignment of the structure is the largest alignment among its members.
3. Round the total size up to a multiple of the structure's alignment.

**Table 3.6** The rules applied to `struct foo` on RV32.

| member | size and alignment | next free offset | placed at | ends before |
|---|---|---|---|---|
| `int32_t a` | 4 | 0 | 0 | 4 |
| `char b` | 1 | 4 | 4 | 5 |
| `struct foo *c` | 4 | 5 | 8 | 12 |

The free offset 5 is not a multiple of 4, so `c` moves up to 8 and leaves 3 bytes of padding. The structure's alignment is 4, and 12 is already a multiple of 4. On a 64-bit machine, `c` has size and alignment 8. It still starts at 8, but the size becomes 16.

<figure>
<img src="../figures/fig3-9.svg" width="620" alt="struct foo. On RV32: a at 0, b at 4, three bytes of padding, c at 8, size 12. On a 64-bit machine: a at 0, b at 4, three bytes of padding, c at 8 to 15, size 16.">
<figcaption><b>Figure 3.9</b> <code>struct foo</code> on a 32-bit and on a 64-bit machine. Hatched bytes are padding.</figcaption>
</figure>

Rule 3 can add padding after the last member. `struct tail { int a; char b; }` ends before offset 5, yet its size is 8. The reason is arrays. In `struct tail t[2]`, the second element begins `sizeof(struct tail)` bytes after the first. If that were 5, the member `t[1].a` would start at offset 5, which is not a multiple of 4.

Never compute an offset by adding member sizes. Ask the compiler, with `offsetof(struct foo, c)` from `<stddef.h>`.

### Member order

The compiler may not reorder members, so the order you choose decides how much space is lost. These two structures hold the same data:

```c
struct bad  { char b; int a; char c; };
struct good { int a; char b; char c; };
```

<figure>
<img src="../figures/fig3-10.svg" width="620" alt="struct bad: b at 0, three bytes of padding, a at 4, c at 8, three bytes of padding, size 12. struct good: a at 0, b at 4, c at 5, two bytes of padding, size 8.">
<figcaption><b>Figure 3.10</b> The same three members in two orders. <code>struct bad</code> takes 12 bytes, 6 of them padding. <code>struct good</code> takes 8, with 2 of padding.</figcaption>
</figure>

Ordering the members from the largest alignment to the smallest removes all internal padding. Each member then ends at a multiple of its own alignment, which is also a multiple of every smaller one, so the next member can start right there. Only padding at the end can remain. In an array of a million elements, the difference between `bad` and `good` is 4 million bytes, and Chapter 28 shows that smaller structures also make programs faster.

Reorder only when the layout is yours to choose. The layout of a file header, a network packet, or a device's registers is fixed from outside.

### Unions

A **union** looks like a structure, but all its members start at offset 0 and share the same bytes. It is as large as its largest member, rounded up to its alignment.

```c
union bits {
    float         f;
    uint32_t      u;
    unsigned char b[4];
};
```

Storing `1.0f` in `f` and then reading `u` gives `0x3f800000`, and `b` holds the bytes `00 00 80 3f`. C allows this way of reinterpreting bytes, and Chapter 5 explains why that pattern means 1.0.

It does *not* allow the same thing through a pointer cast, as in `*(uint32_t *)&g` for a variable `float g`. Compilers assume that pointers to unrelated types, such as `float *` and `uint32_t *`, never lead to the same object. They optimize with this **strict aliasing** rule, so such code may work in one build and fail in the next. Pointers to character types are the exception, which is why the byte-printing loop of Section 3.3 was allowed.

### Check yourself

1. Lay out `struct S { char a; int b; short c; char d; };` Give each offset and the size. Then reorder the members to make it as small as possible.
2. Lay out `struct T { char a; double b; short c; };` on RV32.

<details><summary>Answers</summary>

1. Offsets 0, 4, 8, and 10. The members end before 11, and the size is rounded up to 12. In the order `b`, `c`, `a`, `d`, the offsets are 0, 4, 6, and 7, and the size is 8.
2. Offsets 0, 8, and 16. The members end before 18, the alignment is 8, and the size is 24. Even on RV32, a `double` is aligned to 8.

</details>

## 3.8 Function pointers

### Functions as values

The instructions of a function are stored in memory too, so a function has an address. A **function pointer** holds that address and can be called.

```c
int add(int a, int b) { return a + b; }
int mul(int a, int b) { return a * b; }

int (*op)(int, int) = add;    /* op holds the address of add */
printf("%d\n", op(6, 7));     /* 13 */
op = mul;
printf("%d\n", op(6, 7));     /* 42 */
```

The name of a function, used without a call, converts to a pointer to it, so `= add` needs no `&`.

### Declaration syntax

The declaration `int (*op)(int, int)` looks strange until you know the order in which to read it. Start at the name. Go right as far as possible, then left, and leave a pair of parentheses only when everything inside them has been read. On the right, `[N]` means "array of N" and `(...)` means "function taking ... and returning". On the left, `*` means "pointer to". The type at the far left comes last. For `op`:

1. Start: `op` is ...
2. To the right is a closing parenthesis, so go left: `*`, "a pointer to ..."
3. The parentheses are finished. Go right: `(int, int)`, "a function taking two `int`s and returning ..."
4. Only the far left remains: `int`.

**Table 3.7** Four declarations that differ only in their parentheses and brackets.

| declaration | read as |
|---|---|
| `int *p[5]` | `p` is an array of 5 pointers to `int` |
| `int (*q)[5]` | `q` is a pointer to an array of 5 `int`s |
| `int *f(int, int)` | `f` is a function taking two `int`s and returning a pointer to `int` |
| `int (*op)(int, int)` | `op` is a pointer to a function taking two `int`s and returning `int` |

A `typedef` gives such a type a name. After `typedef int (*binop)(int, int);` the declaration becomes `binop op = add;`.

### Callbacks

A function pointer lets general code call specific code. The library function `qsort` sorts an array of *any* type:

```c
int v[] = {40, 7, 150, 9, 300};
qsort(v, 5, sizeof v[0], cmp_int);
```

Its arguments are the start of the array, the number of elements, the size of one element, and a function that compares two elements. `qsort` does not know the type of the elements. It knows only addresses and sizes, and it finds element `i` by counting in bytes: `(char *)v + i * size`.

For an address without a known type, C has `void *`, "pointer to anything". Any pointer to data converts to `void *` and back unchanged. A `void *` cannot be dereferenced, because the compiler would not know how many bytes to read. So `qsort` hands the comparison function two `void *`, each the address of an *element*, and the comparison function, which does know the type, converts them back:

```c
int cmp_int(const void *x, const void *y) {
    int a = *(const int *)x;
    int b = *(const int *)y;
    return (a > b) - (a < b);     /* 1, 0, or -1 */
}
```

Read `*(const int *)x` from the inside: `(const int *)x` is the same address with the type "pointer to a constant `int`", and the star in front then fetches the `int`. The function must return a negative number, zero, or a positive number when the first element is smaller, equal, or larger. A function handed to other code to be called later, like `cmp_int`, is a **callback**.

It is tempting to write `return a - b;`. For `a` = -2000000000 and `b` = 2000000000 that overflows. The expression `(a > b) - (a < b)` cannot.

An array of function pointers selects code by index:

```c
int (*table[2])(int, int) = {add, mul};
printf("%d\n", table[1](3, 4));   /* 12 */
```

Such a **dispatch table** replaces a chain of `if` statements. Operating systems use the same idea to let one `read` call reach the right code for a disk, a keyboard, or a network connection.

### Check yourself

1. Read `double *d[4]` and `double (*e)[4]`, and give `sizeof d` and `sizeof e` on RV32.
2. What does `int *cmp(const void *, const void *);` declare?

<details><summary>Answers</summary>

1. `d` is an array of 4 pointers to `double`, 16 bytes. `e` is a pointer to an array of 4 `double`s, 4 bytes.
2. A function named `cmp` that returns an `int *`. A pointer to a comparison function is `int (*cmp)(const void *, const void *)`.

</details>

## 3.9 Compiled code for pointers and structures

Pointers, arrays, and structures all disappear in the machine code. What remains is address arithmetic, and you have already read some. In Table 1.1, the array access `v[k]` became `slli a1,a1,2`, `add a0,a0,a1`, and `lw a4,0(a0)`: multiply the index by 4, add the start, and load. That is the rule `address + k × sizeof(int)` of Section 3.3, one instruction per step.

A member access is even shorter. The offset of the member is known when the program is compiled, and a load instruction has room for a small constant (up to 2047), so one instruction is usually enough.

**Table 3.8** GCC's output for RV32 at `-O2`, without the final `ret`. The first argument arrives in `a0`, the second in `a1`, and the result goes into `a0`. `struct foo` is the one from Section 3.7.

| C | instructions | what the numbers are |
|---|---|---|
| `p->b` | `lbu a0,4(a0)` | 4 is the offset of `b` |
| `p->c` | `lw a0,8(a0)` | 8 is the offset of `c` |
| `a[i]`, `int *a` | `slli a1,a1,2`<br>`add a0,a0,a1`<br>`lw a0,0(a0)` | 2 because `sizeof(int)` is $2^2$ |
| `a[i]`, `short *a` | `slli a1,a1,1`<br>`add a0,a0,a1`<br>`lh a0,0(a0)` | 1 because `sizeof(short)` is $2^1$ |
| `a[i]`, `char *a` | `add a0,a0,a1`<br>`lbu a0,0(a0)` | no shift, since `sizeof(char)` is 1 |

`lh` loads a halfword and sign-extends it. The `char` loads are `lbu`, with zero extension, because plain `char` is unsigned on RISC-V (Section 2.4).

When the size is not a power of 2, one shift is not enough. The address of `a[i]` for the 12-byte `struct foo` is `a` + 12*i*, and GCC builds 12*i* as 4 × (2*i* + *i*):

```text
slli a5,a1,1     # a5 = 2i
add  a1,a5,a1    # a1 = 3i
slli a1,a1,2     # a1 = 12i
add  a0,a0,a1    # a0 = a + 12i
```

You can also read such code backward. A single shift by 3, with no other arithmetic on the index, says that the elements are 8 bytes long, and an offset of 4 in the load says that the member starts 4 bytes in. The quiz asks for this skill, and so does every exercise in reading compiled code.

### Check yourself

1. `a0` holds the address of an array of 14-byte records, and `a1` holds an index `k`. Compute the address of record `k` with shifts, additions, and subtractions only.

<details><summary>Answer</summary>

1. 14*k* = 2 × (8*k* - *k*): `slli a5,a1,3` (8*k*), `sub a1,a5,a1` (7*k*), `slli a1,a1,1` (14*k*), `add a0,a0,a1`.

</details>

## 3.10 Data layout in large programs

### Structures of arrays

A program has 4 million users and wants the sum of their ages. There are two ways to store them:

```c
struct user { int age; char name[60]; };        /* 64 bytes */
struct users { int *age; char (*name)[60]; };   /* two separate arrays */
```

The first is an **array of structures**, the second a **structure of arrays**. The C code for the sum is equally short. On our Mac, the first takes 2.4 cycles per user, and the second 0.16, about fifteen times less.

Section 1.7 has the first reason. Memory comes in whole lines. In the first layout, a line of 128 bytes brings two ages and 120 bytes that nobody wants. In the second, it brings 32 ages. The compiler can also add several neighbors with one instruction.

<div class="side">
**Sidenote.** Our first measurement said 0.04 cycles. The compiler had noticed that five equal calls give the same result, and made only one. This is the trap of Section 1.9, and it caught us too.
</div>

The second layout is not always better. To show *one* user, the first needs one line, and the second one line per member. So the question is always: which members are used together, and for how many elements at once? Databases have the same choice. Those for single orders store rows, and those for analysis store columns.

There is a way in between. In 1999, Trishul Chilimbi and others *split* structures: the members that are used often stay together, and the others move to a second structure behind a pointer. Five Java programs became 6% to 18% faster, in addition to what an earlier technique had already gained. For Microsoft's database SQL Server, a first measurement showed 2% to 3% from just changing the order of the members in five structures. The authors needed a *profile*, a record of how often each member was used. Without one, such changes are a guess. On Linux, the tool `pahole` prints the padding and the cache lines of every structure in a program.

### Lists inside structures

The list of Section 3.6 has nodes that hold a value. What if a task must be in several lists at once? Linux does it the other way around. The structure contains the link:

```c
struct link { struct link *next; };
struct task { int id; int priority; struct link ready; };

#define container_of(p, type, member) ((type *)((char *)(p) - offsetof(type, member)))

int sum_ids(struct link *l) {
    int sum = 0;
    for (; l != NULL; l = l->next)
        sum += container_of(l, struct task, ready)->id;
    return sum;
}
```

The list knows only links. `container_of` goes back from the address of a member to the address of the structure around it: it subtracts the distance of the member, which `offsetof` gives. On RV32, `ready` has the distance 8. If the link is at `0x2008`, the task is at `0x2000`.

This has two advantages. The same list functions work for every structure, and putting a task into a list needs no `malloc`, so it cannot fail. The price is that the compiler cannot check it. If you name the wrong type or the wrong member, you get an address in the middle of something. (Linux's version has an additional check of the member's type.)

### Numbers instead of pointers

On a 64-bit machine, a pointer takes 8 bytes. In a tree with small nodes, most of the memory is pointers. If all nodes are in one array, a 32-bit *index* does the same work with half the space. More nodes then fit into each cache line. There are other advantages. The array may move, for example with `realloc` (Chapter 4), and it can be written to a file, because an index means the same in every process.

An index has the same danger as a pointer: the element may have been replaced by another one. Game engines and databases therefore add a *generation* to it. The array counts how often each place has been used again, and an index with an old generation is refused. That is a check that a plain pointer cannot do.

### Data from outside

Data from a file or a network has a fixed layout. It is tempting to point a `struct` at the bytes. This fails for four reasons: the address may not be aligned, the byte order may be different, there may be padding, and the strict aliasing rule of Section 3.7 forbids reading an array of bytes through a pointer to a `struct`. Network protocols send the most significant byte first. So read each number from its bytes:

```c
uint32_t read_big(const uint8_t *p) {
    return (uint32_t)p[0] << 24 | (uint32_t)p[1] << 16 | (uint32_t)p[2] << 8 | p[3];
}
```

This is correct on every machine, whatever its own order. It looks slow, but Clang recognizes the pattern and makes two instructions of it on Arm: one load, and one that reverses the bytes.

In the other direction, never write a `struct` with padding to a file or a network. The padding contains whatever was in memory before, perhaps part of a password. The Linux kernel has had many such leaks.

### Check yourself

1. A program needs only `x` and `y` of a million particles, each with 16 members of 4 bytes. How many bytes does it load with an array of structures, and with a structure of arrays?
2. `struct item { char name[20]; struct link l; };` The link is at `0x3014` on RV32. Where is the item?

<details><summary>Answers</summary>

1. 64 MB and 8 MB.
2. `l` has the distance 20 = `0x14`, so the item is at `0x3000`.

</details>

## Summary

- Memory is a row of numbered bytes. On the machines in this book, the least significant byte of a value is at the lowest address (little-endian).
- A pointer holds an address, 4 bytes on RV32 and 8 on a 64-bit machine. `p = ...` changes where it leads, and `*p = ...` changes what is there.
- Arguments are copied. To let a function change your variable, pass its address. To let it change your pointer, pass the pointer's address.
- `p[i]` means `*(p + i)`, and `p + n` is `n` × `sizeof *p` bytes past `p`. Arithmetic is defined only from the start of an array to one past its end.
- An array decays to a pointer to its first element, except under `sizeof` and `&`. An array parameter is a pointer, so pass the length too.
- A string ends with a zero byte. `strlen` does not count that byte, and `sizeof` of an array does.
- `n->m` is `(*n).m`. A linked list is walked by following `next` until it is null.
- Structure members keep their order. Each starts at a multiple of its alignment, and the total size is a multiple of the largest alignment.
- In machine code, a member is a constant offset, and an index is a multiplication by the element size.
- What is used together should be stored together. An array for each member is fast for sums, and a structure for single elements.
- `container_of` leads from a member back to its structure. Outside data is read byte by byte.

This chapter leaves out flexible array members and bit-fields, whose layout the C standard leaves to the compiler.

## Lab 3: The bytes of C objects

**Goal.** Predict three memory layouts, then write three small functions that work on raw bytes, on strings, and on arrays of any type. **Time:** about 45 minutes. **Files:** [lab-03.zip](https://leorium.com/arch/downloads/lab-03.zip). Unpack it, and open a terminal in its folder.

The tests are already written. This command builds your code with the memory checkers on and runs them:

```bash
sh run.sh
```

At the start, 4 of the 16 checks pass, because doing nothing happens to be right in four cases.

**Part 1. Layouts on paper (10 minutes).** Open `lab.h` and lay out `struct packet`, `struct sample`, and `struct node` by hand with the three rules. Enter your numbers in `predict.h` and run the tests. `struct node` contains a pointer, so give the answer for your own 64-bit machine. Then work out its RV32 layout as well; the answer is in the box below.

**Part 2. `to_hex` (15 minutes).** From here on, your code goes into `lab.c`. Write the bytes of any object as text, so that the bytes `68 69 00` become the string `"68 69 00"`. The parameter is a `const void *`. Decide which pointer type lets you read single bytes from 0 to 255. *Hint:* for a byte `b`, `b >> 4` and `b & 0xf` are its two hexadecimal digits (Section 2.5), and indexing the string `"0123456789abcdef"` turns a digit into a character.

**Part 3. `find_last` (5 minutes).** Return a pointer to the last occurrence of a character in a string, or `NULL`. Move a pointer along the string, and do not call `strlen`.

**Part 4. `max_by` (15 minutes).** Return a pointer to the largest element of an array whose type you do not know. As with `qsort`, you receive the start, the number of elements, the size of one element, and a comparison callback. *Hint:* you cannot add to a `void *` in standard C. Section 3.8 shows how `qsort` finds element `i`.

**Questions to answer afterward.** (a) In Part 2, what goes wrong if you read the bytes through a plain `char *` on a machine where `char` is signed (Section 2.4)? (b) In Part 4, which line of your code does the work that `slli` does in Table 3.8? (c) Why can `max_by` not check that the callback matches the array's type?

<details><summary>Solution and answers (open after trying)</summary>

```c
/* Lab 3: one correct solution. Open it only after trying. */
#include "lab.h"

void to_hex(const void *p, size_t n, char *out) {
    const char *digits = "0123456789abcdef";
    const unsigned char *b = p;
    for (size_t i = 0; i < n; i++) {
        if (i > 0) *out++ = ' ';
        *out++ = digits[b[i] >> 4];
        *out++ = digits[b[i] & 0xf];
    }
    *out = '\0';
}

const char *find_last(const char *s, char c) {
    const char *last = NULL;
    for (; *s != '\0'; s++)
        if (*s == c) last = s;
    return last;
}

void *max_by(void *base, size_t n, size_t size,
             int (*cmp)(const void *, const void *)) {
    char *best = base;
    for (size_t i = 1; i < n; i++) {
        char *e = (char *)base + i * size;
        if (cmp(e, best) > 0) best = e;
    }
    return best;
}

```

Part 1: `struct packet` has `length` at 4, `flag` at 8, and size 12. `struct sample` has `value` at 8, `id` at 16, and size 24. `struct node` has `next` at 8, `id` at 16, and size 24 on a 64-bit machine; on RV32 the numbers are 4, 8, and 12.

(a) A byte such as `0xff` is read as -1. Then `b >> 4` is still negative, and it indexes outside the digit string. The checker reports it. (b) `(char *)base + i * size`, the multiplication of the index by the element size. (c) Only addresses arrive. A `void *` carries no type, so a wrong callback misreads the bytes without any warning.

</details>

## Quiz 3

Allow 60 minutes, on paper, without a compiler. Assume RV32 unless a question says otherwise. Questions 9 to 12 are of the kind that a graduate course asks.

1. `short v[6]; short *p = &v[1], *q = &v[5];` Give `q - p`, `(char *)q - (char *)p`, and `sizeof v / sizeof *p`.

2. What does this program print?

    ```c
    void g(char s[]) { printf("%zu %zu\n", sizeof s, strlen(s)); }
    
    int main(void) {
        char w[10] = "cache";
        printf("%zu ", sizeof w);
        g(w + 2);
        return 0;
    }
    ```

3. Give the size of each structure and the offset of `lru`. How many of the bytes in `struct set` are padding?

    ```c
    struct entry { char valid; uint32_t tag; uint8_t data[6]; };
    struct set   { struct entry way[2]; char lru; };
    ```

4. A function `short f(struct r *a, int i)` returns one member of `a[i]`. It compiles to the four instructions below. What is `sizeof(struct r)`, and at which offset is the member? Write a possible `struct r`.

    ```text
    slli a1,a1,3
    add  a0,a0,a1
    lh   a0,6(a0)
    ret
    ```

5. `struct node { int v; struct node *next; };` The pointer `n` holds `0x2000`, and memory there contains, from low addresses to high, `05 00 00 00 10 20 00 00`. What is `n->v`? At which addresses are `n->next->v` and `n->next->next`?

6. This function should count the positive elements of the caller's array. Find its two bugs. How many elements does it examine when the caller passes an `int[100]`?

    ```c
    int count_positive(int a[]) {
        int n = 0;
        for (int i = 0; i <= sizeof a / sizeof a[0]; i++)
            if (a[i] > 0) n++;
        return n;
    }
    ```

7. Write `swap_ptr` so that `swap_ptr(&s, &t)` exchanges two `char *` variables. Why can no function called as `swap_ptr(s, t)` do it?

8. `const char *words[4]` holds four strings. Write the comparison function that makes `qsort(words, 4, sizeof words[0], by_length)` sort them from shortest to longest. The elements of `words` are pointers, so each argument is the address of a pointer. You may start with `const char *s = *(const char *const *)x;`, which fetches the first string.

9. A program stores 10 million orders with 128 bytes each: `customer`, `price`, `date`, and `status` with 4 bytes each, and 112 bytes of text. Memory comes in lines of 64 bytes. (a) How many lines does it load to add up all prices, with an array of structures and with a structure of arrays? (b) And to print one order with everything? (c) The program sums the prices of all orders with a certain date once a minute, and shows 5,000 single orders per second. Propose a layout.

10. ```c
    #define container_of(p, type, member) ((type *)((char *)(p) - offsetof(type, member)))
    ```
    (a) Why is the cast to `char *` necessary? (b) A structure contains two links, `ready` and `all`. A function walks the list of `all` links but writes `ready` in `container_of`. What does it get? Will a test find it? (c) Name one situation in which an ordinary list with separate nodes is better.

11. A search tree has 100 million nodes. Each holds an 8-byte key and two children. Compare pointers with 32-bit indexes into one array: memory, limits, growth, deletion, and use from several threads.

12. A colleague saves a game with `fwrite(&state, sizeof state, 1, f)`, where `state` is a large `struct` with some pointers. List at least five problems that can appear over the next years, and design a better format. What does it cost?

<details><summary>Answers</summary>

1. 4 elements, 8 bytes, and 12 / 2 = 6.

2. `10 4 3`. `w` is an array of 10 bytes. In `g`, `s` is a pointer, 4 bytes on RV32. It points at the third letter, so `strlen` sees `"che"`.

3. In `struct entry`, `valid` is at 0, `tag` at 4, and `data` at 8 to 13. The members end before 14, and the size is rounded up to 16. In `struct set`, `way` takes 2 × 16 = 32 bytes, `lru` is at offset 32, and the size is rounded up from 33 to 36. The data take 2 × (1 + 4 + 6) + 1 = 23 bytes, so 13 of the 36 are padding.

4. The shift by 3 multiplies `i` by 8, so `sizeof(struct r)` is 8. The offset is 6. One possibility is `struct r { int key; short x; short m; };`, where `f` returns `a[i].m`.

5. `n->v` is 5. The next four bytes, lowest first, are the pointer `0x00002010`. So `n->next->v` is at `0x2010`, and `n->next->next` is at `0x2014`.

6. `sizeof a` is the size of a pointer, because `a` is a parameter. And `<=` runs one step too far. The limit is 4 / 4 = 1, so the loop runs for `i` = 0 and 1 and examines 2 elements. The function needs a length parameter `n` and the condition `i < n`.

7. `swap_ptr(s, t)` passes copies of the two addresses. The function can change the characters they lead to, but not the caller's variables `s` and `t`.

    ```c
    void swap_ptr(char **x, char **y) {
        char *t = *x;
        *x = *y;
        *y = t;
    }
    ```

8. As in `cmp_int`, convert each argument to a pointer to an element and dereference it. An element is a `const char *`, so the converted type has two stars.

    ```c
    int by_length(const void *x, const void *y) {
        size_t a = strlen(*(const char *const *)x);
        size_t b = strlen(*(const char *const *)y);
        return (a > b) - (a < b);
    }
    ```

    Converting `x` directly to `const char *` compiles without a warning. It would measure the bytes of the pointer instead of the string.

9. (a) Each order takes two lines, but the prices are all in the first, so 10 million lines. As an array: 40 MB / 64 = 625,000 lines, 16 times fewer. (b) Two lines, against one for each of the four members and two or three for the text. (c) Split it: `price` and `date` in two arrays of their own, for the sum (1.25 million lines), and the rest in one structure of 120 bytes. A single order then costs two or three lines and two more for price and date. At 5,000 per second, that does not matter, while the sum becomes 8 times cheaper. An even better idea for the sum is an index by date.

10. (a) Arithmetic on a `type *` or `struct link *` would count in whole elements. The distance is in bytes. (b) An address that is wrong by the distance between the two links. The members then read as other members or as neighboring memory, for example `id` is really `priority`. The program does not crash at once, so only a test that checks the values finds it. (c) If an element can be in any number of lists, if you cannot change its type, or if the elements are very small and rarely in a list.

11. Pointers: 8 + 2 × 8 = 24 bytes per node, 2.4 GB. Indexes: 8 + 2 × 4 = 16, 1.6 GB, and 4 nodes instead of 2.7 per line of 64 bytes. The limit is about 4 billion nodes. Growth: the array must be enlarged, which may copy 1.6 GB at a bad moment. A list of large pieces avoids this, at the price of one more step per access. Deletion: free places need a list of their own, and the array never gets smaller. With pointers, `free` does it. Threads: with one array, all threads compete for the next free place, and nobody may use an address while the array moves. Each thread can take a whole range of places in advance.

12. Pointers have no meaning in the next run. A new version adds a member, and all old files are read wrongly. Another compiler or machine uses other sizes, padding, or byte order. The padding can contain private data. A damaged or manipulated file is accepted without a check, so a length in it can lead to an overflow. Better: a header with a fixed mark, a version number, and the length; then each member written separately with a fixed size and byte order; indexes instead of pointers; and a checksum. The reader checks every length and every index before it uses them. Unknown parts carry their length, so an old version can skip them. The cost is more code, or a tool that generates it, and slower loading.

If you missed question 1, reread Section 3.3. For 2, reread 3.4 and 3.5; for 6, 3.4; for 3, 3.7; for 4, 3.9; for 5, 3.1 and 3.6; for 7, 3.2; and for 8, 3.8. For 9 to 12, reread 3.7 and 3.10.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| little-endian, big-endian | 小端序、大端序 | structure, member | 結構、成員 |
| application binary interface (ABI) | 應用程式二進位介面 | offset | 偏移量 |
| halfword, doubleword | 半字組、雙字組 | linked list, node | 鏈結串列、節點 |
| pointer, null pointer | 指標、空指標 | alignment, padding | 對齊、填充 |
| dereference | 解參考 | union | 聯合 |
| pass by value | 傳值 | strict aliasing | 嚴格別名規則 |
| array | 陣列 | function pointer | 函式指標 |
| array-to-pointer decay | 陣列退化為指標 | callback | 回呼函式 |
| string, terminator | 字串、結束字元 | dispatch table | 分派表 |
| string literal | 字串字面值 | | |
| array of structures | 結構陣列 | structure of arrays | 陣列結構 |

## References

1. John L. Hennessy and David A. Patterson, *Computer Architecture: A Quantitative Approach*, 6th ed., Morgan Kaufmann, 2019. Section A.3, "Memory Addressing", pp. A-7–A-13. The explanation of alignment follows it.
2. ISO/IEC 9899:2024, *Programming Languages: C* (C23), cited from the draft N3220. Clauses 6.5.4.4, "The sizeof and alignof operators"; 6.3.2.1, "Lvalues, arrays, and function designators" (decay); 6.3.2.3, "Pointers" (conversions and null pointers); 6.5.1, "General" (aliasing); 6.5.3.2, "Array subscripting"; 6.5.7, "Additive operators" (pointer arithmetic); 6.7.7.4, "Function declarators" (array parameters); 6.7.3.2, "Structure and union specifiers", and 6.2.8, "Alignment of objects" (layout); 6.2.6.1, "General" (copies of structures); 6.4.5, "String literals"; 6.5.3.4, "Structure and union members" (reading another union member); 7.24.5.2, "The qsort function".
3. RISC-V International, *RISC-V ABIs Specification*, version 1.0. Section 4.1, "C/C++ type sizes and alignments", p. 14: sizes, alignments, and the rounding rule.
4. RISC-V International, *The RISC-V Instruction Set Manual, Volume I: Unprivileged Architecture*, version 20260120, 2026. Section 1.4, "Memory", pp. 17–18; Section 2.6, "Load and Store Instructions", pp. 33–35: the meaning of "word", the allowed byte orders, and misaligned accesses.
5. Trishul M. Chilimbi, Bob Davidson, and James R. Larus, "Cache-Conscious Structure Definition", *PLDI 1999*, pp. 13–24. [doi:10.1145/301618.301635](https://doi.org/10.1145/301618.301635). Worth reading in full. Its machines are old, but caches have become more important since then, not less.
6. Jim Huang, ["你所不知道的 C 語言：指標篇"](https://hackmd.io/@sysprog/c-pointer), lecture notes (in Chinese). Reading declarations from the name outward and several examples of decay follow this lecture.
7. The Linux kernel source, [include/linux/container_of.h](https://github.com/torvalds/linux/blob/master/include/linux/container_of.h) and [include/linux/list.h](https://github.com/torvalds/linux/blob/master/include/linux/list.h). `container_of` and the lists of Linux.
