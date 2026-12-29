# Chapter 4. The heap and memory errors

In Chapter 3 every variable already existed, and a pointer only had to lead to it. This chapter asks where the bytes come from and how long they stay yours. C leaves much of that to you: a program asks for memory, uses it, and gives it back, and nothing in the language checks that it does so correctly. The mistakes have a bad habit. They often do nothing visible on the day you make them, and they surface later, somewhere else in the program.

By the end of the chapter you should be able to:

- say in which region of memory an object lives, and when its life ends;
- explain why a function must not return the address of a local variable;
- allocate, grow, and free memory, and say which code must free each block;
- insert and remove list nodes through a pointer to a pointer, with no special case for the first node;
- describe how `malloc` finds a free block, splits it, and merges it again;
- name the common memory errors, and find them with a memory checker.

You need Chapter 3 (pointers, `sizeof`, structures, and linked lists) and, from Chapter 2, unsigned wraparound and undefined behavior.

## 4.1 Memory regions and lifetimes

### The four regions

The memory of a running program is divided by purpose.

**Table 4.1** Where a C program keeps things.

| region | holds | exists |
|---|---|---|
| code | the instructions, and usually string literals and other constants | the whole run |
| static data | variables declared outside functions, or inside with `static` | the whole run |
| heap | blocks requested with `malloc` | from `malloc` to `free` |
| stack | local variables and other data of the active function calls | during the call |

<figure>
<img src="../figures/fig4-1.svg" width="620" alt="Memory from low to high addresses: code and literals, static data, the heap growing toward higher addresses, unused space, and the stack growing toward lower addresses.">
<figcaption><b>Figure 4.1</b> A common arrangement, not to scale. The heap and the stack grow toward each other, so that either can use the space between them.</figcaption>
</figure>

A program can print one address from each region:

```c
int counter = 7;

int main(void) {
    int local = 5;
    int *block = malloc(sizeof *block);
    printf("code      %#12jx  main\n",      (uintmax_t)(uintptr_t)main);
    printf("literal   %#12jx  \"hello\"\n", (uintmax_t)(uintptr_t)"hello");
    printf("static    %#12jx  counter\n",   (uintmax_t)(uintptr_t)&counter);
    printf("heap      %#12jx  *block\n",    (uintmax_t)(uintptr_t)block);
    printf("stack     %#12jx  local\n",     (uintmax_t)(uintptr_t)&local);
    free(block);
}
```

(`uintptr_t` is an integer type that can hold an address, and `%#12jx` prints it in hexadecimal.) On a simulated 64-bit RISC-V machine the output is

```text
code           0x101e8  main
literal        0x19328  "hello"
static         0x1b7e0  counter
heap           0x1c010  *block
stack     0x3ffffffafc  local

```

The addresses rise in the order of Figure 4.1, and the stack lies far above everything else. The arrangement is a convention of the operating system, not a rule of C. Other systems use other addresses, and many, including macOS and Linux, choose new ones on every run to make attacks harder.

### Lifetimes

The **lifetime** of an object is the part of the run during which its memory is guaranteed to be reserved for it. C calls the usual three kinds of lifetime static, automatic, and allocated, and they match the last three rows of the table. Watch the first two side by side:

```c
void count(void) {
    static int s = 0;
    int a = 0;
    s++;
    a++;
    printf("s = %d, a = %d\n", s, a);
}
```

Three calls print

```text
s = 1, a = 1
s = 2, a = 1
s = 3, a = 1

```

`s` is one object that lives for the whole run. It is set to 0 once, before `main` starts. `a` is a new object in every call. A static variable that is not given a value starts at zero, while a local variable without a value holds garbage. Figure 4.2 shows both lifetimes.

<figure>
<img src="../figures/fig4-2.svg" width="680" alt="A time line of the whole run with three calls of count. The static variable s is one bar over the whole run, with the values 0, 1, 2, and 3. The local variable a is three short bars, one in each call. Each time it starts at 0 and becomes 1. Between the calls there is no a.">
<figcaption><b>Figure 4.2</b> The lifetimes of <code>s</code> and <code>a</code> in the three calls, with their values. Between the calls, there is no <code>a</code>.</figcaption>
</figure>

When the lifetime of an object ends, pointers to it do not change. They still hold the old address, but the memory there no longer belongs to the object. Such a pointer is called a **dangling pointer**, and using it is undefined behavior. Most of this chapter is about not creating one.

### Check yourself

1. In which region is each of these? `int total; void f(void) { static int n; int *p = malloc(40); char *s = "key"; }`: `total`, `n`, `p`, the 40 bytes, the four bytes of `"key"`.
2. `int next_id(void) { static int id = 100; int step = 0; step++; id += step; return id; }` What do three calls return?

<details><summary>Answers</summary>

1. `total` and `n` are static data, `p` is on the stack, the 40 bytes are on the heap, and the letters of `"key"` are with the code and constants.
2. 101, 102, and 103. `step` starts at 0 in every call, but `id` keeps its value.

</details>

## 4.2 The stack

### Frames

A function call needs room for its local variables, and it needs that room only until it returns. Calls end in the reverse order in which they began: the last one to start is the first to finish. A pile of plates has the same property, since you add and remove plates only at the top. This is why the region is called the **stack**. Each active call has one block on it, its **frame**.

<figure>
<img src="../figures/fig4-3.svg" width="620" alt="Five moments. First only main's frame. Then main and area. Then main, area and square. After square returns, main and area. After area returns, only main.">
<figcaption><b>Figure 4.3</b> Frames while <code>main</code> calls <code>area</code>, which calls <code>square</code>. The running function's frame is colored. New frames appear at lower addresses.</figcaption>
</figure>

Creating a frame takes one subtraction from an address kept in a register, and removing it takes one addition. That makes local variables extremely cheap. Chapter 9 shows the instructions. Nothing erases the old frame. Its bytes stay as they were until the next call writes over them.

The stack is also small. The Mac used for this book gives a program about 8 MiB, and a function that keeps calling itself (**recursion**) can use it up. So can a local array of several million `int`s. The program then usually stops with a **stack overflow**.

### Addresses of local variables

Passing the address of a local variable *down*, to a function you call, is safe, because your frame stays while that function runs. `swap_ints(&x, &y)` did this. Passing it *up* is a bug:

```c
char *make_greeting(void) {
    char buf[16] = "hello";
    return buf;              /* bug: buf ends its life here */
}
```

The array is gone before the caller sees its address. The compiler warns, and you should never ignore this warning:

```text
warning: address of stack memory associated with local variable 'buf' returned
```

It cannot see every such case, for example when the address leaves through a structure. There are two correct designs. If the caller knows how much room is needed, let the caller provide it:

```c
void write_greeting(char *out, size_t size) {
    snprintf(out, size, "hello");
}
```

The caller writes `char mine[16]; write_greeting(mine, sizeof mine);`. The array lives in the caller's frame, and its address went down, not up. (`snprintf` writes like `printf`, but into an array, and never more than `size` bytes.) If the size is known only inside the function, or the object must outlive the call, neither frame will do. That is the job of the heap.

### Check yourself

1. In Figure 4.3, may `square` use a pointer to a local variable of `main`? May `main` use a pointer to a local variable of `square`?
2. `make_greeting` could be repaired by writing `static char buf[16]`. Why is that legal? What could go wrong if the function wrote a different text in each call, and a caller kept two results?

<details><summary>Answers</summary>

1. Yes: `main`'s frame exists as long as `square` runs. No: when `main` runs again, the frame of `square` is gone.
2. A static array lives for the whole run, so its address stays valid. But there is only one array. Both results are the same address, so the second text would replace the first.

</details>

## 4.3 Dynamic allocation

### `malloc` and `free`

The function `malloc(n)`, from `<stdlib.h>`, reserves `n` bytes on the heap and returns their address as a `void *`. The block belongs to you until you pass the same address to `free`. No function return ends its life.

```c
int *make_squares(size_t n) {
    int *a = malloc(n * sizeof *a);
    if (a == NULL)
        return NULL;
    for (size_t i = 0; i < n; i++)
        a[i] = (int)(i * i);
    return a;                /* the caller must free it */
}
```

Three habits are visible in this function.

- **The size is written `n * sizeof *a`.** `malloc` counts bytes, not elements. `sizeof *a` is the size of whatever `a` points at, so the line stays right if the type of `a` changes. (`sizeof` does not follow the pointer here. It only looks at the type.)
- **The result is tested.** `malloc` returns a null pointer when it cannot provide the memory.
- **Every element is written before it is read.** `malloc` does not clear the memory. Until you store something, the contents are garbage, often left over from an earlier block.

The caller uses the array and gives it back once:

```c
int *sq = make_squares(5);
if (sq != NULL)
    printf("%d %d\n", sq[2], sq[4]);    /* 4 16 */
free(sq);
```

After `free(sq)`, the variable `sq` still holds the address. It has become a dangling pointer. `free(NULL)` is allowed and does nothing, which is why the last line needs no test.

### `calloc` and sizes that wrap around

The multiplication `n * sizeof *a` can wrap around, as in Section 2.6. On RV32, `size_t` has 32 bits. If `n` comes from a file and is `0x40000001`, then `n * 4` is `0x100000004`, and only the low 32 bits are kept: 4. `malloc` succeeds, with room for a single `int`, and the loop writes far beyond it. Attackers have used exactly this.

`calloc(n, size)` takes the two factors separately. It returns a null pointer if the product wraps around, and it sets all bytes to zero. Use it when the count comes from outside, or when you want zeros.

### `realloc` and growable arrays

Often the final size is not known in advance. `realloc(p, n)` returns a block of `n` bytes that begins with the contents of the old one. It may enlarge the block where it stands, or allocate a new block, copy, and free the old one. In both cases, use only the returned address afterward. `realloc(NULL, n)` works like `malloc(n)`, so an empty array can start as `{NULL, 0, 0}`.

A **growable array** stores three things: the address of its block, the number of elements in use, and the number that fit.

<figure>
<img src="../figures/fig4-4.svg" width="620" alt="On the stack, struct vec v has data, len 5 and cap 8. data points to a heap block of 8 ints, of which 5 hold 0, 1, 4, 9, 16 and 3 are unused.">
<figcaption><b>Figure 4.4</b> A growable array holding five numbers. There is room for three more before the block must grow.</figcaption>
</figure>

```c
struct vec { int *data; size_t len, cap; };

bool vec_push(struct vec *v, int x) {
    if (v->len == v->cap) {
        size_t cap = v->cap == 0 ? 4 : 2 * v->cap;
        int *bigger = realloc(v->data, cap * sizeof *bigger);
        if (bigger == NULL)
            return false;    /* the old block is still there */
        v->data = bigger;
        v->cap = cap;
    }
    v->data[v->len++] = x;
    return true;
}
```

Look at the variable `bigger`. The shorter `v->data = realloc(v->data, ...)` is a trap. When `realloc` fails, it returns a null pointer and leaves the old block alone. The short form would overwrite the only copy of the old block's address, and all the data would be lost.

Why double the capacity rather than add one place each time? Because every enlargement may copy all elements. If the capacity grows by one, pushing 1000 numbers copies up to 0 + 1 + ... + 999 = 499,500 elements. With doubling, copies happen only at 4, 8, 16, ..., 512 elements, and the sum is 1020, about one copy per push. The price is some unused space, at most about half of the block after a doubling. Figure 4.5 compares the two ways.

<figure>
<img src="../figures/fig4-5.svg" width="680" alt="Sixteen pushes, one row each. On the left the capacity grows by one, so push 2 copies 1 element, push 3 copies 2, and so on up to 15: a triangle of 120 copies. On the right the capacity doubles. Only push 5, with 4 copies, and push 9, with 8 copies, copy anything: 12 copies in all.">
<figcaption><b>Figure 4.5</b> Sixteen pushes, one row for each. A bar is a new block, and its colored part must be copied from the old one. A row without a bar copies nothing.</figcaption>
</figure>

### Ownership

Every block must be freed exactly once, and not before its last use. In a program of any size, that works only if one part of the code is responsible for each block. That part **owns** the block. C has no notation for ownership, so write it in a comment, as `make_squares` does: "the caller must free it".

When a structure owns other blocks, order matters. Free the inner blocks first, since their addresses are stored in the outer one:

```c
free(v->data);
free(v);          /* only if v itself came from malloc */
```

A block with no owner left is a **leak**: it can never be freed. A short program can afford that, because the operating system takes back all memory at exit. A server that leaks 100 bytes per request grows until it fails.

### Check yourself

1. A growable array starts empty and grows like `vec_push`, to 4 and then by doubling. After 20 pushes, what is its capacity, and how many elements were copied at most?
2. Why is `char *t = malloc(strlen(s)); strcpy(t, s);` wrong?

<details><summary>Answers</summary>

1. The capacity goes 4, 8, 16, 32. Copies happen when 4, 8, and 16 elements are full: 28 elements.
2. `strlen` does not count the terminator, so `strcpy` writes one byte past the block. It must be `strlen(s) + 1`. The result of `malloc` should be tested too.

</details>

## 4.4 Linked lists on the heap

### Insertion at the front

The list in Section 3.6 was built from three variables. With `malloc`, a list can have any length. Inserting at the front must change the caller's variable `head`, so the function takes that variable's address, a pointer to a pointer:

```c
bool push_front(struct node **head, int value) {
    struct node *n = malloc(sizeof *n);
    if (n == NULL)
        return false;
    n->value = value;
    n->next = *head;         /* the old first node comes second */
    *head = n;               /* the caller's variable now leads to n */
    return true;
}
```

The call is `push_front(&head, 10)`. Follow it on a list that holds 20 and 30. The new node gets the value 10. Its `next` receives `*head`, the address of the node 20. Then `*head`, which is the caller's `head`, receives the address of the new node. In an empty list `*head` is null, so the new node's `next` becomes null, which is correct for a last node.

### Removal through a pointer to a link

To remove a node, the pointer that leads *to* it must be changed to lead *past* it. For most nodes that pointer is the `next` of the node before. For the first node it is `head`. Beginners therefore write two cases. But both are variables of the type `struct node *`, and one `struct node **` can point at either:

```c
void remove_value(struct node **head, int value) {
    struct node **link = head;
    while (*link != NULL) {
        struct node *n = *link;
        if (n->value == value) {
            *link = n->next;      /* go around n */
            free(n);
        } else {
            link = &n->next;      /* move to the next link */
        }
    }
}
```

`link` holds the address of the pointer that leads to the current node. It starts as the address of the caller's `head`. After a step it is the address of some node's `next`.

<figure>
<img src="../figures/fig4-6.svg" width="620" alt="Before: head leads to 10, 10 leads to 20, 20 leads to 30, and link leads to the next field of 10. After: the next field of 10 leads to 30, and the node 20 is freed.">
<figcaption><b>Figure 4.6</b> Removing 20. <code>link</code> points at the <code>next</code> of node 10, and the assignment <code>*link = n-&gt;next</code> changes that one pointer.</figcaption>
</figure>

**Table 4.2** `remove_value(&head, 20)` on the list 10, 20, 30.

| step | `link` points at | `*link` leads to | action |
|---|---|---|---|
| 1 | `head` | 10 | no match: `link` moves to the `next` of 10 |
| 2 | the `next` of 10 | 20 | match: the `next` of 10 now leads to 30, and 20 is freed |
| 3 | the `next` of 10 | 30 | no match: `link` moves to the `next` of 30 |
| 4 | the `next` of 30 | null | the loop ends |

After a removal `link` stays where it is, because it already leads to the next node to examine. The order of the two lines inside the `if` matters as well: `n->next` must be read before `free(n)`.

### Freeing a whole list

The same order decides how to free a list. This loop looks natural and is wrong:

```c
for (struct node *n = head; n != NULL; n = n->next)
    free(n);                    /* bug: n->next is read after free(n) */
```

The step `n = n->next` runs after the body, so it reads a member of a node that has just been freed. Save the address first:

```c
void free_list(struct node *n) {
    while (n != NULL) {
        struct node *next = n->next;   /* read it while n is alive */
        free(n);
        n = next;
    }
}
```

### Check yourself

1. In Table 4.2, what would happen if `link = &n->next` were also executed after a removal?
2. Trace `remove_value(&head, 10)` on the list 10, 20. Which variable does `*link = n->next` change?

<details><summary>Answers</summary>

1. `n` has been freed, so `link` would point into a freed block, and the next `*link` would read it.
2. The caller's `head`, because `link` still points at it. It now leads to 20. No special case was needed.

</details>

## 4.5 Inside `malloc`

`malloc` is not part of the hardware. It is ordinary C code that manages one large piece of memory, which it obtains from the operating system. In the lab you will write a small one.

### Block sizes

How does `free(p)` know how many bytes to free, when it receives only an address? The allocator stored the size just before the block. Every block begins with a small **header**, and the address returned to the program is the one after it. The program's part is called the **payload**.

```c
struct header {              /* stands right before every block's payload */
    alignas(16) size_t size; /* bytes in the payload, a multiple of 16    */
    bool used;
};                           /* sizeof(struct header) is 16               */
```

A payload may be used for any type, so it must be aligned for all of them. Our allocator makes every header 16 bytes long and rounds every payload up to a multiple of 16. If the heap begins at a multiple of 16, then so does every header and every payload. (`alignas(16)` asks the compiler for that alignment.) A request for 20 bytes gets 32. The 12 extra bytes are called **internal fragmentation**, space wasted inside a block (Figure 4.7).

<figure>
<img src="../figures/fig4-7.svg" width="680" alt="The block for my_malloc(20), to scale. Bytes 0 to 15 are the header, with size 32 and used. The payload is bytes 16 to 47: the program asked for 20 bytes, and 12 more are wasted by rounding up. my_malloc returns the address of byte 16. The next header is at byte 48, which is 0 + 16 + 32.">
<figcaption><b>Figure 4.7</b> The block for a request of 20 bytes, to scale. The program sees only the payload.</figcaption>
</figure>

The blocks stand end to end, so the header also leads to the next block:

```c
struct header *next_block(struct header *h) {
    char *next = (char *)h + sizeof *h + h->size;
    return next < heap_end ? (struct header *)next : NULL;
}
```

This is a linked list without pointers. The size does the work of `next`.

### Search, split, and merge

Where is there enough room? The simplest rule is **first fit**: walk the blocks from the start and take the first free one that is large enough. If it is much larger than needed, **split** it: shrink it to the requested size, and write a header for the rest, which becomes a free block of its own.

Freeing marks the block as unused. That alone is not enough. Look at a heap of 192 bytes in which `my_malloc` and `my_free` follow these rules.

**Table 4.3** Each entry is `[offset of the header: payload size, state]`.

| call | the heap afterward |
|---|---|
| (start) | `[0: 176 free]` |
| `a = my_malloc(20)` | `[0: 32 used] [48: 128 free]` |
| `b = my_malloc(40)` | `[0: 32 used] [48: 48 used] [112: 64 free]` |
| `c = my_malloc(16)` | `[0: 32 used] [48: 48 used] [112: 16 used] [144: 32 free]` |
| `my_free(a)` | `[0: 32 free] [48: 48 used] [112: 16 used] [144: 32 free]` |
| `my_malloc(60)` | returns `NULL`. Nothing changes |
| `my_free(b)` | `[0: 96 free] [112: 16 used] [144: 32 free]` |
| `my_malloc(60)` | `[0: 64 used] [80: 16 free] [112: 16 used] [144: 32 free]` |

<figure>
<img src="../figures/fig4-8.svg" width="620" alt="The 192-byte heap at four moments, to scale. After three allocations: used 32, used 48, used 16, free 32. After free a: free 32, used 48, used 16, free 32. After free b: free 96, used 16, free 32. After my_malloc(60): used 64, free 16, used 16, free 32.">
<figcaption><b>Figure 4.8</b> The same heap at four moments, to scale. Solid bars are the 16-byte headers.</figcaption>
</figure>

Check the second row. The free payload of 176 bytes gives up 32 for `a` and 16 for a new header, and 176 - 32 - 16 = 128 remain.

The first `my_malloc(60)` needs 64 bytes. There are 32 + 32 = 64 free bytes, but in two pieces, so the request fails. This is **external fragmentation**. The allocator cannot move `b` or `c` out of the way, because the program holds their addresses.

When `b` is freed, its block and the free one before it are neighbors. The allocator **merges** them. The new payload is 32 + 16 + 48 = 96 bytes, because the header between them is no longer needed. Now the request succeeds.

### Allocators in practice

Our allocator walks over all blocks for every call, so it gets slower as the heap fills. Real ones avoid the walk. They keep separate lists of free blocks for different size ranges, so that a typical `malloc` just takes the first block of a short list. And they arrange the bookkeeping so that `free` finds both neighbors of a block at once. The ideas are the same: headers or similar records, rounding, splitting, and merging.

Two consequences matter when you use any `malloc`. First, a call costs far more than a local variable does, so avoid allocating many tiny blocks in a loop that must be fast. Second, the allocator's records often lie right beside your data. A program that writes past the end of a block may destroy the header of the next one, and then a later, innocent call to `malloc` or `free` crashes.

### Check yourself

1. How many payload bytes does our allocator reserve for requests of 1, 16, 17, and 100 bytes?
2. A free block has a 48-byte payload, and a request needs 32. Why does the allocator not split the block?

<details><summary>Answers</summary>

1. 16, 16, 32, and 112.
2. The rest is 48 - 32 = 16 bytes. A header alone needs all 16, so the new block would have no payload. The request gets the whole 48 bytes.

</details>

## 4.6 Memory errors

**Table 4.4** The common errors.

| error | what happens | typical cause |
|---|---|---|
| buffer overflow | access outside a block or array | `<=` for `<`, a forgotten `'\0'` |
| use after free | access to a freed block | a second pointer to the block |
| double free | the same block is freed twice | two parts of the code both think they own it |
| invalid free | `free` gets an address that did not come from `malloc` | freeing `p` after `p++`, or a local array |
| uninitialized read | a value is used before one was stored | forgetting that `malloc` does not clear |
| leak | a block is never freed | the last pointer to it was overwritten |

All of them except the leak, and some uninitialized reads, are undefined behavior. The program may crash, but often it does something worse: it continues with wrong data.

### A silent use after free

```c
int *price = malloc(sizeof *price);
*price = 100;
uintptr_t old = (uintptr_t)price;
free(price);

int *seats = malloc(sizeof *seats);
*seats = 4;
printf("same address: %d\n", old == (uintptr_t)seats);

*price = 250;            /* bug: this block was freed */
printf("seats = %d\n", *seats);
```

Compiled without optimization, on the Mac and on the simulated RISC-V machine, this prints

```text
same address: 1
seats = 250
```

The allocator did its job. It handed the freed block to the next request of the same size. Now two pointers with unrelated names lead to the same four bytes, and a change to `price` alters `seats` (Figure 4.9). Nobody who looks for the reason of a wrong seat count will search in the code for prices. Compiled with `-O2`, the same program prints `seats = 4`: the compiler assumed, as C permits, that a write through a dead pointer cannot matter. (On the Mac it even removes both `malloc` calls, and the first line becomes `same address: 0`.) The result of undefined behavior can change with the compiler, its options, and the system.

<figure>
<img src="../figures/fig4-9.svg" width="680" alt="Four moments. First price points at a block that holds 100. After free(price), the block is free, but price still points at it. Then seats gets the same block and stores 4, so both pointers lead to it. After the assignment of 250 through price, seats also reads 250.">
<figcaption><b>Figure 4.9</b> The pointers and the block in the program above. The same four bytes are first a price, then a number of seats, and then both.</figcaption>
</figure>

The wrong loop of Section 4.4 behaves differently again. On the RISC-V machine it runs to the end and looks correct. On the Mac, the system library notices damage and stops the program, without saying which line is to blame. "It works on my machine" says very little about memory errors.

These errors are also a security problem. An attacker who controls what is stored in a reused block can control what the dangling pointer reads. In 2020, the Chromium project examined 912 serious security bugs in its browser. About 70% were memory errors, and half of those were use after free.

### Habits that prevent errors

- Allocate and free in matching places. If `list_create` allocates, `list_destroy` frees.
- Write down who owns each block.
- Set a pointer to `NULL` right after freeing it, if the variable lives on. A later use then usually crashes at once, which is easier to find. This protects only that one variable, not other copies of the address.
- Pass the length together with every array.

### Check yourself

1. Name the error: (a) `int *p = malloc(4 * sizeof *p); p[4] = 0;` (b) `free(p); free(p);` (c) `p = malloc(10); p = malloc(20);` (d) `int a[4]; free(a);`
2. In the program above, would `price = NULL;` right after `free(price);` have prevented the wrong seat count?

<details><summary>Answers</summary>

1. (a) buffer overflow, (b) double free, (c) leak of the first block, (d) invalid free.
2. Yes. `*price = 250` would then dereference a null pointer, and on most systems the program stops at that line. A second copy of the old address would still be dangerous.

</details>

## 4.7 Tools for finding memory errors

### AddressSanitizer

You used `-fsanitize=address` in Chapter 3. **AddressSanitizer** makes the compiler add a check before the loads and stores of your program. It keeps a map of all memory, with one byte of notes for every eight bytes, that says which bytes may be used. Its `malloc` puts forbidden zones around every block, and its `free` marks the block as forbidden and does not reuse it for a while. A program runs about half as fast this way, which is fine for testing.

Here is its report for the wrong `free_list` loop, with the less important lines removed:

```text
ERROR: AddressSanitizer: heap-use-after-free
READ of size 8
    #0 in free_list uaf.c:14
    #1 in main uaf.c:20
located 8 bytes inside of 16-byte region
freed by thread T0 here:
    #1 in free_list uaf.c:15
    #2 in main uaf.c:20
previously allocated by thread T0 here:
    #1 in make uaf.c:7
    #2 in main uaf.c:19

```

Read such a report in this order:

1. **What.** The first line names the error: `heap-use-after-free`.
2. **Where.** The first line below `READ` that names a file of yours. `uaf.c:14` is the head of the `for` loop, where `n = n->next` is.
3. **Which block.** The address is 8 bytes inside a block of 16 bytes. In `struct node` on a 64-bit machine, the member at offset 8 is `next`.
4. **Its history.** The block was freed at line 15 and allocated at line 7.

Together that is the whole story: line 15 freed the node, and line 14 read its `next` (Figure 4.10). Below each line, the report shows the chain of calls that led there, the innermost first. For a buffer overflow the report has the same form, but without the "freed by" part.

<figure>
<img src="../figures/fig4-10.svg" width="680" alt="Four pieces of 8 bytes: a forbidden zone, bytes 0 to 7 of the node with value, bytes 8 to 15 with next, and another forbidden zone. After malloc in line 7, the two pieces of the node are allowed. After free in line 15, all four are forbidden. The read of next in line 14 hits a forbidden piece and is reported.">
<figcaption><b>Figure 4.10</b> The notes of AddressSanitizer for one node of the list. Each box stands for 8 bytes. The step of the loop reads <code>next</code> after the whole node became forbidden.</figcaption>
</figure>

### The limits of checkers

AddressSanitizer checks the code that *runs*. An error in a branch that your tests never take stays hidden, so good tests still matter. It also has blind spots, and other tools cover some of them.

**Table 4.5** Tools for C programs.

| tool | finds | notes |
|---|---|---|
| compiler warnings, `-Wall -Wextra` | some returned addresses and uninitialized variables | costs nothing. Always on |
| `-fsanitize=address` | overflow, use after free, double free, invalid free | Mac and Linux. On Linux it also reports leaks |
| `-fsanitize=undefined` | signed overflow, bad shifts, array indexes out of range | combine it with the line above |
| `leaks --atExit -- ./prog` | leaks | Mac only. Build without AddressSanitizer |
| `valgrind ./prog` | leaks, uninitialized reads, and most heap errors | Linux. No special build, but many times slower |

On the Mac, `leaks` finds the block that this program loses when `line` is assigned a second time:

```c
char *line = malloc(100);
/* ... */
line = malloc(200);          /* the first block is lost */
```

It prints `1 leak for 112 total leaked bytes` and names the line of the lost `malloc`. The 112 is not a mistake: the Mac's allocator, like ours, rounds 100 up to a multiple of 16.

### A method for debugging

1. Make the error happen every time, with the smallest input you can find.
2. Build with `-g -O0` and both sanitizers, and read the *first* report. Later ones may only be results of it.
3. Find the line where the memory became invalid, not only the line where it was used. The repair usually belongs there.
4. Say in one sentence what was wrong. If you cannot, you have not found the cause yet.
5. Repair it, run all tests again, and keep the small input as a new test.

Without a report, use a debugger. `lldb ./prog`, or `gdb` on Linux, starts the program under its control. `run` runs it until it crashes, `bt` prints the chain of calls, and `p n->next` prints any expression at that point.

### Check yourself

1. A report says `heap-buffer-overflow`, `WRITE of size 4`, `0 bytes after 40-byte region`. The block was allocated as `int *a = malloc(10 * sizeof *a)`. Which element was written?
2. A program passes all its tests under AddressSanitizer on a Mac. Name two kinds of memory errors it may still contain.

<details><summary>Answers</summary>

1. `a[10]`. The write starts right after byte 39, the last byte of `a[9]`.
2. For example leaks, uninitialized reads, and any error on a path that the tests did not run.

</details>

## 4.8 Allocation and safety in large programs

### Size classes

The operating system gives memory to a program in **pages**, pieces of a fixed size, for example 4 KB, or 16 KB on our Mac. An allocator asks for many pages at once and cuts them into blocks. The system usually finds real memory for a page only when the program first touches it. So a successful `malloc` does not prove that the memory is there.

Section 4.5 mentioned lists for different sizes. In most allocators today, for example Google's TCMalloc or Facebook's jemalloc, these are **size classes**. A request is rounded up to one of about a hundred sizes. All blocks of a class are cut from the same pages. So a block needs no header, because its page tells its size. And `malloc` takes the first block of a list, without searching.

The classes decide how much is wasted. With only powers of two, a request for 129 bytes gets 256, and almost half is lost. If there are four steps between a power of two and the next, 128, 160, 192, 224, and 256, it gets 160. Just above 128, 31 of 160 bytes are lost, 19%. For larger sizes, the worst case comes close to 20%, as Figure 4.11 shows.

<figure>
<img src="../figures/fig4-11.svg" width="680" alt="The wasted share of a block for requests from 129 to 512 bytes. With powers of two, it jumps to 50 percent just above 128 and just above 256 and then falls to 0. With four steps between two powers of two, it jumps up at each class, but never above 20 percent.">
<figcaption><b>Figure 4.11</b> The waste for every request from 129 to 512 bytes. It is largest just above a class.</figcaption>
</figure>

In a program with several *threads* (parts that run at the same time), two of them could take the same block from a common list. A *lock* prevents this: only one thread may use the list, and the others wait. To avoid the waiting, each thread, or each processor core, keeps a small stock of its own. That makes `malloc` fast, but memory lies unused in the stocks. If one thread allocates and another frees, blocks also collect in the wrong place and must be sent back.

### The whole is more than malloc

How good is an allocator? The obvious answer is its own speed. In 2021, Andrew Hunter and others at Google showed that this is the wrong measure. Only a few percent of the time of their programs is in the allocator. But it decides *where* all data lies, and this affects all the rest. Their new version keeps blocks close together in large pages of 2 MB, so that the processor finds their addresses faster (Chapter 31). In one service, the time in the allocator itself *rose* from 2.7% to 3.5%, and yet the service answered 3.4% more requests. In eight programs that regularly give memory back to the operating system, the gain was 7.7% on average, with 2.4% less memory. Four others had this switched off. They mainly saved memory, and the paper gives no speed for them. These are programs of one company, and most are large and long-running. A small tool would notice nothing.

### Arenas

Many programs allocate a lot of small blocks and need none of them after a certain point: a compiler after each function, or a server after each request. An **arena** uses this:

```c
struct arena { char *memory; size_t used, size; };

void *arena_alloc(struct arena *a, size_t n) {
    if (n > a->size - a->used) return NULL;     /* before rounding, which could wrap around */
    n = (n + 15) / 16 * 16;                     /* rounded up, as in our malloc */
    void *p = a->memory + a->used;
    a->used += n;
    return p;
}
void arena_free_all(struct arena *a) { a->used = 0; }
```

`memory` must begin at a multiple of 16, and `size` must be a multiple of 16. Allocating is little more than one addition, and freeing everything is one assignment. For lists with 100,000 nodes, we measured on a 64-bit Arm Mac about 51 cycles per node with `malloc` and `free`, including the use of the list, and 2 to 3 with the arena (the best of 15 rounds each). The arena had its memory from the start. Getting it from the system is not included.

But an arena cannot free a single block. In 2002, Emery Berger and others examined eight programs with allocators of their own. In six of them, a good general allocator was about as fast, so the extra code brought no speed. Five of the eight used arenas, and only two of these really gained, up to 44%. Arenas could also need much more memory, because nothing is freed before the end. So measure first, and use an arena where the lives of the blocks really end together.

### Memory errors as a security problem

An attacker does not see a memory error as a crash but as a tool. Take a use after free. The program frees a block and keeps a pointer to it. The attacker sends data for which the program allocates a block of the same size, and gets the same place. Now the program uses the attacker's bytes as its own structure. If there is a function pointer in it (Section 3.8), the attacker decides what runs next.

There are three kinds of defense, and large projects use all of them:

- **Find errors earlier.** A *fuzzer* sends millions of changed inputs to a program that was built with AddressSanitizer. Google runs one permanently for over a thousand open-source projects.
- **Make errors harder to use.** Newer Arm processors can give every 16 bytes of memory a tag of 4 bits. The pointer carries the same tag in its unused upper bits. The allocator changes the tag when a block is freed, and an old pointer no longer fits. With random tags, one wrong access in 16 still goes through. Since 2025, Apple uses this in new iPhones for the *kernel*, the core of the operating system, and for many system programs.
- **Make errors impossible.** Languages with a garbage collector (Java, Go, Python) free a block only when no pointer leads to it. This costs memory and time. In **Rust**, the compiler checks the rules that Section 4.3 called ownership: every block has one owner, and no reference may live longer than the block. The check costs nothing at run time, but programmers must write their code so that the compiler can follow it.

How much does the last one help? In Android, 76% of the security errors were memory errors in 2019, 24% in 2024, and less than 20% in 2025. In these years, Google moved most *new* code to languages such as Rust, Java, and Kotlin, and did not rewrite the old on a large scale. That was enough, because old code has already lost most of its errors. These are the company's own numbers. The share also depends on how many other errors are found.

### Check yourself

1. The size classes are 16, 32, 48, 64, 80, 96, 112, 128, and then 160, 192, 224, 256. How much is wasted, in percent of the block, for requests of 65 and of 130 bytes?
2. Why is an arena wrong for the messages of a chat program, where users delete single messages?

<details><summary>Answers</summary>

1. 65 of 80: 19%. 130 of 160: also 19%.
2. Their lives do not end together. An arena could not free any message before all can go, so the memory would only grow.

</details>

## Summary

- Static data lives for the whole run, a local variable until its function returns, and a heap block from `malloc` to `free`.
- A dangling pointer holds the address of an object whose life has ended. Using it is undefined behavior. Never return the address of a local variable.
- Write `malloc(n * sizeof *p)`, test the result, and store before you load. Assign the result of `realloc` to a second pointer first.
- Doubling the capacity makes a growable array cost about one copy per element.
- Every block has one owner, which frees it once. Free inner blocks first.
- A `struct node **` that points at the link to a node removes the first node and any other node with the same code.
- An allocator keeps a header for each block. It rounds sizes up, splits large free blocks, and merges free neighbors.
- Memory errors are often silent, and their effects depend on the compiler and the system. Test with AddressSanitizer, and look for leaks separately.
- Allocators round to size classes and keep stocks for each thread. Where they put the data can matter more than their own speed.
- An arena frees everything at once. It fits only if all lives end together.
- Memory errors are the raw material of attacks. Testing finds them, tags make them harder to use, and languages such as Rust prevent them.

This chapter leaves out how garbage collectors work and the details of attacks on the records of an allocator.

## Lab 4: A small `malloc`, and a use after free

**Goal.** Write the allocator of Section 4.5, then find and repair two planted bugs in a to-do list. **Time:** about 60 minutes. **Files:** [lab-04.zip](https://leorium.com/arch/downloads/lab-04.zip). Unpack it, and open a terminal in its folder.

```bash
sh run.sh
```

At the start, all 15 checks of the allocator fail, and the to-do list stops with an AddressSanitizer report.

**Part 1. `my_malloc` (20 minutes).** The top of `lab.c` gives you `heap_init`, `first_block`, `next_block`, and `heap_print`. Write `my_malloc` at the end, in the four steps of the comment. *Hints:* the payload of `h` begins one header further, at `h + 1`. When you split, the new header is at `(char *)h + sizeof *h + n`. Set its two members *before* you shrink `h->size`, because you need the old size. A failed check prints your heap, so compare it with Table 4.3. One check requests `SIZE_MAX` bytes, the largest `size_t`: what does rounding up do to that number (Section 4.3)?

**Part 2. `my_free` (15 minutes).** From the payload address, step back to the header and mark the block free. Then walk over the heap and merge free neighbors. *Hint:* after a merge, the same block may have another free neighbor, so do not move on too early.

**Part 3. The to-do list (20 minutes).** `tasks.c` keeps tasks in a linked list, and each task owns a copy of its name. Read the report as in Section 4.7. Write down the three lines in `tasks.c`, for the bad access, the `free`, and the `malloc`, before you change anything. (Skip the lines in `test.c`, which only count the calls.) Repair the bug. Then a second one shows up in the last check. AddressSanitizer does not report it on the Mac, so ask who owns each block.

**Questions to answer afterward.** (a) What does your `my_free` do if the program passes it `p + 16` by mistake? (b) A program writes 40 bytes into a payload of 32. Which of your allocator's data is damaged, and when will you notice? (c) First fit always starts at the beginning of the heap. Why does that become slow, and what do real allocators do instead?

<details><summary>Solution and answers (open after trying)</summary>

```c
void *my_malloc(size_t n) {
    if (n == 0 || n > SIZE_MAX - 15)
        return NULL;
    n = (n + 15) / 16 * 16;
    for (struct header *h = first_block(); h != NULL; h = next_block(h)) {
        if (h->used || h->size < n)
            continue;
        if (h->size - n >= sizeof *h + 16) {
            struct header *rest = (struct header *)((char *)h + sizeof *h + n);
            rest->size = h->size - n - sizeof *h;
            rest->used = false;
            h->size = n;
        }
        h->used = true;
        return h + 1;            /* one header further: the payload */
    }
    return NULL;
}

void my_free(void *p) {
    if (p == NULL)
        return;
    struct header *h = (struct header *)p - 1;
    h->used = false;
    for (h = first_block(); h != NULL; h = next_block(h)) {
        struct header *next;
        while (!h->used && (next = next_block(h)) != NULL && !next->used)
            h->size += sizeof *next + next->size;
    }
}
```

Part 3: in `remove_done`, `*link = t->next` stood after `free(t)`. It must come first. In `free_tasks`, each task's name was never freed, so `free(head->name)` belongs before `free(head)`.

(a) It treats 16 bytes of the program's own data as a header, and it changes the byte where `used` would be. Our allocator cannot notice, which is why an invalid free is undefined behavior. (b) The header of the next block. Nothing happens at once. A later walk over the heap reads a wrong size and goes to a wrong place. (c) Many small used blocks collect at the front, and every search walks past them. Real allocators keep lists of only the free blocks, sorted by size range.

</details>

## Quiz 4

Allow 60 minutes, on paper, without a compiler. Assume RV32 unless a question says otherwise. Questions 9 to 12 are of the kind that a graduate course asks.

1. For each variable or block, name its region and the moment its life ends.

    ```c
    static int hits;
    char *load(void) { char tmp[64]; char *text = malloc(64); /* ... */ return text; }
    ```

2. `struct item { char tag; double price; int count; };` A programmer writes `struct item *t = malloc(10 * sizeof t);`. How many bytes are requested, and how many are needed? Which elements of `t` fit completely?

3. Find two bugs in this function. The caller expects the array to have room for `n` numbers afterward.

    ```c
    void resize(int *a, size_t n) {
        a = realloc(a, n);
    }
    ```

4. The allocator of Section 4.5 manages a new heap of 256 bytes. Write down the blocks after `p = my_malloc(100)`, `q = my_malloc(30)`, `r = my_malloc(64)`, then after `my_free(p)` and `my_free(r)`, and then after `s = my_malloc(50)`. How many bytes are free at the end, and would `my_malloc(80)` succeed?

5. Write `insert_sorted(struct node **head, int value)`, which keeps an increasing list in order. Use a pointer to a link and the function `push_front`.

6. AddressSanitizer reports `heap-buffer-overflow`, `WRITE of size 2`, `0 bytes after 5-byte region`, in `strcat`, called from `join`. Explain the size 2, find the mistake, and say who must free the result.

    ```c
    char *join(const char *a, const char *b) {      /* join("risc", "v") */
        char *s = malloc(strlen(a) + strlen(b));
        if (s == NULL) return NULL;
        strcpy(s, a);
        strcat(s, b);                               /* appends b to s */
        return s;
    }
    ```

7. `struct person { char *name; char *email; };` An array `struct person **p` of `n` pointers was allocated with `malloc`, and so were each person and both strings. Write the function that frees everything. How many calls to `free` does it make for `n` = 3?

8. A program works on your Mac and crashes on a Linux server inside `malloc`. A colleague says that the server's `malloc` is broken. Give a more likely explanation, and the first two steps you would take.

9. An allocator uses classes that grow by a constant factor *f*, for example 1.25. (a) What share of a block is wasted in the worst case, and roughly on average if the sizes are spread evenly between two classes? (b) How many classes are needed from 16 bytes to 32 KB for *f* = 2 and for *f* = 1.25? (c) What speaks against *f* = 1.05?

10. A server handles 10,000 requests per second. Each allocates 200 small blocks, 50 cycles for each pair of `malloc` and `free`, and the processor has 3 GHz. (a) Which share of one core does this take? (b) How much would an arena per request save, with 3 cycles per block? (c) After the change, memory use rises from 2 GB to 9 GB in some hours. Give a likely reason, and a repair.

11. A processor uses tags of 4 bits. (a) What is the probability that a single access with an old pointer is noticed? (b) An attack needs three such accesses, each to a block with a new random tag. How often does it succeed? (c) The attacker may try again after each crash. After how many attempts does (b) succeed on average, and what must the system do besides crashing? (d) A buffer of 20 bytes is overrun by 5 bytes. Does the tag notice it?

12. A company has 10 million lines of C++, and writes 1 million new ones per year. The number of undiscovered memory errors per line falls with age as $e^{-t/2.5}$, with *t* in years. The team can either translate 1 million lines of 10-year-old code to Rust per year, or write the new code in Rust. Compare the effect, and name reasons why the answer could still be different in one part of the code.

<details><summary>Answers</summary>

1. `hits` is static data and lives for the whole run. `tmp` and the variable `text` are on the stack and end when `load` returns. The 64 bytes that `text` points at are on the heap and live until someone frees them. The caller owns them now.

2. `sizeof t` is the size of a pointer, 4, so 40 bytes are requested. The structure has `tag` at 0, `price` at 8, and `count` at 16, and its size is 24, so 240 bytes are needed. Only `t[0]` fits. The fix is `sizeof *t`.

3. `realloc` counts bytes, so the size must be `n * sizeof *a`. And `a` is a copy of the caller's pointer, so the caller never learns the new address and is left with one that may be dangling. The function should return the new pointer or take an `int **`. (It also cannot report a failure.)

4. Rounded up, the requests are 112, 32, and 64.

    ```text
    [0: 112 used] [128: 32 used] [176: 64 used]
    [0: 112 free] [128: 32 used] [176: 64 free]
    [0: 64 used] [80: 32 free] [128: 32 used] [176: 64 free]
    
    ```

    First fit gives `s` the first free block and splits it: 112 - 64 - 16 = 32. At the end, 32 + 64 = 96 payload bytes are free. `my_malloc(80)` fails, because no single block has 80.

5. The loop stops at the link that leads to the first node that is not smaller, or at the final null link. Inserting "at the front" of the rest of the list is all that remains.

    ```c
    bool insert_sorted(struct node **head, int value) {
        struct node **link = head;
        while (*link != NULL && (*link)->value < value)
            link = &(*link)->next;
        return push_front(link, value);
    }
    ```

6. The two bytes are `'v'` and the terminator. The block holds 4 + 1 = 5 bytes, and `"riscv"` needs 6. The size must be `strlen(a) + strlen(b) + 1`. `strcpy` had already written `"risc"` and its terminator into the 5 bytes. `strcat` starts at that terminator, so `'v'` still fits and the new terminator does not, but the checker reports the whole 2-byte write. The caller owns the result and must free it.

7. Ten calls: three for each person and one for the array.

    ```c
    struct person { char *name; char *email; };
    
    void free_people(struct person **p, size_t n) {
        for (size_t i = 0; i < n; i++) {
            free(p[i]->name);
            free(p[i]->email);
            free(p[i]);
        }
        free(p);
    }
    ```

8. The program probably damages the heap itself, for example by writing past a block or by using a freed one. That is undefined behavior, so it can seem to work on one system and fail on another, and the crash appears in a later call that finds the damaged records. Make the crash repeatable, then build with `-g -fsanitize=address,undefined` and read the first report.

9. (a) Just above a class, the request gets *f* times what it needs, so the worst waste is $1 - 1/f$: 20% for 1.25 and 50% for 2. On average about half of it, 10% and 25%. (b) 32 KB / 16 = 2,048 = $2^{11}$. For 2: 12 classes. For 1.25: $\ln 2048 / \ln 1.25 = 34.2$, so about 36. (c) About 158 classes. Each class keeps its own partly filled pages and its own stock in each thread. With many classes, more memory lies unused there than is saved by the better fit.

10. (a) 10,000 × 200 × 50 = 100 million cycles per second, 3.3% of a core. (b) 6 million instead of 100, so it saves about 3.1% of a core. (c) Something holds on to memory longer than a request. For example, a block that must survive the request, such as an entry in a cache, was taken from its arena, so the whole arena cannot be freed. Or each arena starts with the largest size ever needed, and slow requests hold many of them. Repair: copy what must survive into memory from `malloc`, start with small arenas that grow in pieces, and measure how long they live. For 3% of a core, it may also be right to leave everything as it was.

11. (a) 15/16 = 94%. (b) $(1/16)^3 = 1/4096$. (c) After 4,096 attempts on average. The system must limit attempts: wait longer after each crash, report the crashes, and choose new tags. For an attack on many devices, one attempt per device is enough to break into every 4,096th. (d) No. Tags belong to 16 bytes, so a block for 20 bytes has 32 with the same tag, and bytes 20 to 24 are inside. An access from byte 32 on would be noticed if the neighbor has another tag. Good allocators make sure of that.

12. Code that is 10 years old has $`e^{-4} = 1.8\%`$ of the errors per line that new code has. So a million new lines contain about 55 times as many as a million old ones. New code in Rust has by far the larger effect, and it does not cost a translation, which could also introduce new errors of other kinds. The answer can be different for old code that is directly exposed to attackers, such as the part that reads images or messages, for old code that is still changed often (then its age does not count), and for code where one single error is very serious. The formula is an average over everything.

If you missed question 1, reread Section 4.1. For 2 and 3, reread 4.3; for 4, 4.5; for 5, 4.4; for 6 and 8, 4.6 and 4.7; and for 7, 4.3. For 9 to 12, reread 4.5 and 4.8.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| lifetime | 生命週期 | header, payload | 標頭、有效負載 |
| static data | 靜態資料 | first fit | 首次適配 |
| stack, frame | 堆疊、堆疊框 | split, merge | 分割、合併 |
| heap | 堆積 | internal, external fragmentation | 內部碎片、外部碎片 |
| stack overflow | 堆疊溢位 | buffer overflow | 緩衝區溢位 |
| dangling pointer | 懸置指標 | use after free | 釋放後使用 |
| dynamic allocation | 動態配置 | double free | 重複釋放 |
| growable array | 可增長陣列 | memory leak | 記憶體洩漏 |
| ownership | 所有權 | debugger | 除錯器 |
| size class | 大小類別 | arena | 記憶體區域配置（arena） |
| fuzzing | 模糊測試 | memory tagging | 記憶體標記 |

## References

1. Donald E. Knuth, *The Art of Computer Programming, Volume 1: Fundamental Algorithms*, 3rd ed., Addison-Wesley, 1997. Section 2.5, "Dynamic Storage Allocation": boundary tags, the origin of storing block sizes so that free neighbors can be merged quickly.
2. ISO/IEC 9899:2024, *Programming Languages: C* (C23), cited from the draft N3220. Clauses 6.2.4, "Storage durations of objects"; 6.8.7.5, "The return statement"; 7.24.3, "Memory management functions", with 7.24.3.2, "The calloc function" (the product that wraps around), 7.24.3.3, "The free function", and 7.24.3.7, "The realloc function".
3. Konstantin Serebryany, Derek Bruening, Alexander Potapenko, and Dmitry Vyukov, ["AddressSanitizer: A Fast Address Sanity Checker"](https://www.usenix.org/conference/atc12/technical-sessions/presentation/serebryany), *USENIX ATC 2012*, pp. 309–318. The method of AddressSanitizer.
4. Andrew Hunter, Chris Kennelly, Paul Turner, Darryl Gove, Tipp Moseley, and Parthasarathy Ranganathan, ["Beyond malloc efficiency to fleet efficiency: a hugepage-aware memory allocator"](https://www.usenix.org/conference/osdi21/presentation/hunter), *OSDI 2021*, pp. 257–273. Worth reading in full. The source for Google's allocator.
5. Emery D. Berger, Benjamin G. Zorn, and Kathryn S. McKinley, "Reconsidering Custom Memory Allocation", *OOPSLA 2002*, pp. 1–12. [doi:10.1145/582419.582421](https://doi.org/10.1145/582419.582421). Worth reading in full. It is about allocators inside programs.
6. The Chromium Projects, ["Memory safety"](https://www.chromium.org/Home/chromium-security/memory-safety/). The figures about Chromium: an analysis of 912 bugs of high or critical severity since 2015.
7. LLVM Project, Clang documentation, ["AddressSanitizer"](https://clang.llvm.org/docs/AddressSanitizer.html). The typical slowdown.
8. Linus Torvalds, ["The mind behind Linux"](https://www.ted.com/talks/linus_torvalds_the_mind_behind_linux), TED interview, 2016. The removal through a pointer to a link follows this well-known example.
9. Jeff Vander Stoep and Alex Rebert, ["Eliminating Memory Safety Vulnerabilities at the Source"](https://security.googleblog.com/2024/09/eliminating-memory-safety-vulnerabilities-Android.html), Google Security Blog, September 25, 2024. Worth reading in full. A source of the numbers for Android.
10. Jeff Vander Stoep, ["Rust in Android: move fast and fix things"](https://blog.google/security/rust-in-android-move-fast-fix-things/), Google, November 13, 2025. The later numbers for Android.
11. Apple Security Engineering and Architecture, ["Memory Integrity Enforcement: A complete vision for memory safety in Apple devices"](https://security.apple.com/blog/memory-integrity-enforcement/), September 9, 2025. Apple's description of its use of memory tags.
