# Chapter 15. Bare-metal programs

A washing machine contains a small computer, and so do a keyboard, a toothbrush, and every disk. Many of them have no operating system. The program runs directly on the hardware, on **bare metal**. No one loads it, no one gives it a stack, and there is no `printf`, because there is no one who could print.

Such programs are also the clearest way to understand what an operating system and a C library do for you every day. In this chapter you do it yourself. We write a complete program that starts from reset, sets up its own memory, and talks to a serial port. It has 516 bytes. In the lab you write the same three parts: a linker script, a startup file, and a small **driver**, the functions that operate a device.

By the end of the chapter you should be able to:

- list what must happen between reset and `main`;
- read and write a linker script;
- explain why `.data` has two addresses;
- send and receive characters through device registers, by polling and with interrupts;
- say what the compiler still expects when there is no C library;
- find an error on a machine that gives no error message;
- say what a program needs that must run for years without help.

You need Chapters 9, 12, and 14. All programs run on the simulated RV32 machine.

## 15.1 From reset to `main`

After you switch it on, a processor knows almost nothing. The manual of RISC-V promises only a few things after a **reset**. The core is in M mode, MIE is 0, `mcause` says why the reset happened (if the chip can tell), and the `pc` has a fixed value that the maker of the chip has chosen. All other registers can contain anything: `x1` to `x31`, `mtvec`, `mscratch`. So can the main memory.

But C code relies on certain things. A function needs a stack. The variable `int answer = 42;` must be 42 when `main` begins, and `int counter;` must be 0. The language promises that. With an operating system, the kernel and the C library keep the promise (Section 14.5). Here, a few lines of assembly have to.

**Table 15.1** Who does the work before `main`.

| task | with an operating system | on bare metal |
|---|---|---|
| put code and constants in memory | the loader | they are in ROM or flash permanently |
| set `sp` | the kernel | startup code |
| give `.data` its values | the loader, from the file | startup code copies them |
| clear `.bss` | the loader | startup code |
| call `main` | the C library | startup code |
| after `main` returns | the kernel ends the process | startup code: stop, or restart |

**ROM** is memory that keeps its content without power and cannot be changed by ordinary stores. Most small systems use **flash** memory for it. **RAM** is the ordinary memory. It loses its content when the power goes off. In the programs of this chapter, "ROM" is ordinary memory of the simulated machine that we do not write to.

### The chain of programs

On most chips, your program is not the first one to run. The makers put a small program into real ROM, the **boot ROM**. On our simulated machine, it is at address `0x1000` and has six instructions. It puts the number of the core into `a0` and jumps to `0x80000000`. On a phone or a laptop, the chain is longer. The boot ROM finds and starts a loader in flash. The loader switches on the main memory, which on such machines needs a complicated procedure, and loads the firmware. The firmware starts the kernel.

The chain has a second purpose. How can a phone be sure that nobody has replaced the kernel? Each program checks the digital signature of the next one before it starts it. This is called **secure boot**. The first program cannot be checked by anyone, so it must be impossible to change. That is the strength of the boot ROM, and also its weakness. In September 2019, an error in the boot ROM of Apple's chips A5 to A11 became public under the name checkm8. Anyone with the phone in their hands can use it. Apple can repair an error in the kernel in a week. This one stays in those phones forever.

### Start values

The table says that the startup code copies `.data`. Why? The value 42 must survive without power, so it must be in ROM. But the program wants to change `answer`, so the variable must be in RAM. The solution is to store the start values in ROM and copy them to RAM at each start.

### Check yourself

1. Why can `.rodata` stay in ROM, while `.data` cannot?
2. A global `int errors;` shows the value -1515870811 at the start of `main`. What is probably missing?

<details><summary>Answers</summary>

1. The program only reads `.rodata`. It writes to `.data`.
2. The loop that clears `.bss`. The value is `0xa5a5a5a5`, whatever happened to be in memory.

</details>

## 15.2 The linker script

The linker needs to know where ROM and RAM are. It gets this from a **linker script**. On a normal system a default script is used, and you never see it. This is ours. The option `-T link.ld` selects it:

```text
MEMORY {
    ROM : ORIGIN = 0x80000000, LENGTH = 1M
    RAM : ORIGIN = 0x80200000, LENGTH = 1M
}
SECTIONS {
    .text   : { *(.text.start) *(.text*) }  > ROM
    .rodata : { *(.rodata*) *(.srodata*) . = ALIGN(4); }  > ROM
    .data   : {
        __data_start = .;
        *(.data*) *(.sdata*)
        . = ALIGN(4);
        __data_end = .;
    } > RAM AT > ROM
    __data_load = LOADADDR(.data);
    .bss : {
        __bss_start = .;
        *(.bss*) *(.sbss*)
        . = ALIGN(4);
        __bss_end = .;
    } > RAM
    __stack_top = ORIGIN(RAM) + LENGTH(RAM);
}
```

`MEMORY` describes the machine. `SECTIONS` says what goes into the program, in this order. A line such as `.rodata : { *(.rodata*) ... } > ROM` means: take the sections whose names begin with `.rodata` from all files (the `*` in front stands for any file), join them, and put them into ROM. `.text.start` is listed first, because our processor begins at the first address of ROM. The startup code must be exactly there. Our startup file puts it into a section of this name, with the line `.section .text.start, "ax"`.

The dot stands for the current address. `__data_start = .;` creates a symbol with this address, and `. = ALIGN(4);` moves the address up to the next multiple of 4. A symbol like this has no memory of its own. It is only a name for an address. In C, you declare it as `extern char __data_start[];` and use the name as a pointer.

### Two addresses

The interesting line is `> RAM AT > ROM`. It gives `.data` two addresses:

- the address where the program *uses* it, in RAM. All instructions are linked for this address.
- the **load address**, where its values are *stored*, in ROM. `LOADADDR(.data)` returns it.

<figure>
<img src="../figures/fig15-1.svg" width="640" alt="ROM holds the code and constants from 0x80000000 and the values of data at 0x80000200. RAM starts at 0x80200000 with data, then bss, then free space, and the stack at the end, 0x80300000. An arrow shows the copy of data from ROM to RAM.">
<figcaption><b>Figure 15.1</b> Our program in memory. The startup code copies the 4 bytes of <code>.data</code> from ROM to RAM. Not to scale.</figcaption>
</figure>

### Checks at link time

A small chip has a fixed amount of memory, and the script is the best place to watch over it. The linker reports by itself if ROM or RAM overflow. It knows nothing about the stack, however, which needs what is left. One line makes sure that something is left:

```text
ASSERT(__stack_top - __bss_end >= 2K, "less than 2 KB for the stack")
```

The option `-Wl,--print-memory-usage` prints how full each area is. Many companies let their build system record these numbers for every change. Then they see at once which change made the program 3 KB larger.

One more use of two addresses: flash is often slower than RAM. So a time-critical function, or the function that erases the flash itself, is put into a section that the startup code copies to RAM like `.data`.

Why does `.rodata` end with `ALIGN(4)`? In an earlier version of this program, the strings ended at `0x800001fe`, and the values of `.data` were stored directly after them. The copy loop then loaded words from an address that is not a multiple of 4. Some processors handle that, others cause a trap. This is a typical error of a linker script. It disappears and returns when someone changes the length of a string.

### Check yourself

1. `.data` begins at `0x80200000` in RAM, and its values are stored at `0x80000200`. Which address does `lui` with `lw` use to read `answer`?
2. How large is `.bss` in ROM?

<details><summary>Answers</summary>

1. `0x80200000`. The address in ROM matters only to the startup code.
2. It takes no space there. Only its two symbols are needed.

</details>

## 15.3 Startup code

The startup code follows Table 15.1 line by line. It is in assembly because C code cannot run before there is a stack. First the stack:

```asm
_start:
    lui  sp, %hi(__stack_top)
    addi sp, sp, %lo(__stack_top)
```

`__stack_top` is the first address after the RAM. That is right, because a push subtracts before it stores. Then two loops:

```asm
    la   t0, __data_load        # copy .data from ROM to RAM
    la   t1, __data_start
    la   t2, __data_end
1:  bgeu t1, t2, 2f
    lw   t3, 0(t0)
    sw   t3, 0(t1)
    addi t0, t0, 4
    addi t1, t1, 4
    j    1b
2:  la   t1, __bss_start        # clear .bss
    la   t2, __bss_end
3:  bgeu t1, t2, 4f
    sw   zero, 0(t1)
    addi t1, t1, 4
    j    3b
4:
```

`la` loads the address of a symbol. Both loops test before they store, so they are also correct for an empty section. They work with whole words. That is safe because the linker script rounds the ends to multiples of 4. Finally:

```asm
    call main
    li   t0, 0x100000           # ask the simulated machine to switch off
    li   t1, 0x5555
    sw   t1, 0(t0)
5:  j    5b                     # if it does not: stay here
```

`main` on a small device usually never returns. If it does, something must happen, because after the last instruction the processor would continue with whatever comes next in memory. Our simulated machine has a register that switches it off. On real hardware, you would stop in the endless loop or restart.

Is all this necessary? We ran the program twice on a machine whose RAM was filled with `0xa5`. The second time, the two loops were left out:

```text
$ hello
hello
answer:  0000002a
counter: 00000001

$ hello, without the two loops
hello
answer:  a5a5a5a5
counter: a5a5a5a6

```

The program runs in both cases. Only the variables are wrong. That makes this error unpleasant. On a simulator whose memory is zero at the start, the counter would have looked right, and only `answer` would have been wrong. Figure 15.2 shows how each step of the complete startup code repairs one value.

<figure>
<img src="../figures/fig15-2.svg" width="680" alt="Five moments. After the reset, sp is unknown, and answer and counter are a5a5a5a5. Then sp becomes 0x80300000. Then answer becomes 0000002a. Then counter becomes 00000000. In main, counter becomes 00000001.">
<figcaption><b>Figure 15.2</b> From reset to <code>main</code>. The RAM was filled with <code>0xa5</code>, as in the experiment. Each step makes one more thing right.</figcaption>
</figure>

### What a real startup file adds

- **`mtvec`**, as early as possible, so that an error does not jump into nothing (Section 15.7).
- **`gp`**, if the linker uses it for relaxation (Section 14.4). This has two traps. `la gp,__global_pointer$` is itself an access to a symbol close to `gp`, so a linker may shorten it to `mv gp,gp`, and `gp` keeps its random value. Current GNU linkers avoid this, older ones did not. So the line stands between `.option norelax` and its end. And it must come *before* every other `la`, because the linker may shorten those to use `gp`.
- **The other cores.** On a chip with several cores, all of them may start at the same address. The register `mhartid` contains the number of the core. The startup code lets number 0 continue and sends the others to sleep with `wfi`, or gives each one its own stack. If all use the same `sp`, they overwrite each other's stack.
- **Functions before `main`.** In C++, global objects have constructors. The compiler collects pointers to them in the section `.init_array`, and the startup code calls one after the other. If this loop is missing, `main` runs, but the objects are empty.
- **Clocks and power.** Many chips start with a slow internal clock. The switch to the fast one belongs here, and also the switch for the main memory if it is on a separate chip.

### Check yourself

1. Why can the loop that clears `.bss` not simply be a C function called `clear_bss`?
2. The two loops are written before `sp` is set. Does the startup code still work?

<details><summary>Answers</summary>

1. It can, if `sp` is set before. But the function may not use global variables, since these are not ready. Assembly avoids the question.
2. Yes. They use only registers and never the stack. But `sp` must be set before `call main`.

</details>

## 15.4 Device registers

How does a program without an operating system send a character? With ordinary loads and stores. Certain addresses do not lead to memory but to a device. A store sends a value to it, and a load asks it for one. This is **memory-mapped I/O**, and the places are called **device registers**. Figure 15.3 shows where the addresses of our machine lead. The timer of Section 12.6 was a first example.

<figure>
<img src="../figures/fig15-3.svg" width="680" alt="The addresses of the machine from low to high. 0x40: nothing. 0x00001000: boot ROM. 0x00100000: the switch for turning off. 0x0200bff8: the timer. 0x0c000000: the interrupt controller PLIC. 0x10000000: the UART. 0x80000000: ROM. 0x80200000: RAM. A store to 0x10000000 sends a character, a load from 0x80200000 reads answer, a load from 0x40 causes a trap.">
<figcaption><b>Figure 15.3</b> The same two instructions, load and store, reach memory and devices. Only the address decides.</figcaption>
</figure>

A **UART** is a serial port. It sends the bits of a byte one after another over a wire. Ours is compatible with an old and very common part, the 16550. Two of its registers are enough for us:

**Table 15.2** Two registers of the UART at address `0x10000000`. Each is one byte.

| distance | read | write |
|---|---|---|
| 0 | the byte that has arrived | send this byte |
| 5 | status: bit 0 = a byte has arrived, bit 5 = ready to send | |

On the simulator, this is enough. (The addresses of the UART, the timer, and the switch-off register are those of QEMU's `virt` machine.) A real driver first sets up the device: the speed, which is a divisor of the UART's clock, the format (usually 8 bits, no parity, one stop bit), and the queue, which is off after a reset. For a clock of 1.8432 MHz and 115,200 bits per second, the divisor is 1,843,200 / (16 × 115,200) = 1. If the speed is wrong, you see random characters.

Reading and writing at the same address do different things. That is normal for devices. Reading can even change something: when you read the data register, the byte is taken out. So a debugger that displays the registers of a device can steal characters from your program.

The UART needs time. At 115,200 bits per second and 10 bits per character, one character takes 87 microseconds. A processor executes many thousands of instructions in that time. So the program must look at the status first, and wait until the UART is ready:

```c
#define UART   ((volatile uint8_t *)0x10000000)
#define DATA   0                    /* write: send a byte; read: the received byte */
#define STATUS 5                    /* bit 5: ready to send; bit 0: a byte has arrived */

void put(char c) {
    while (!(UART[STATUS] & 0x20)) { }
    UART[DATA] = (uint8_t)c;
}

char get(void) {
    while (!(UART[STATUS] & 0x01)) { }
    return (char)UART[DATA];
}
```

Asking again and again is called **polling**. It is simple, but it keeps the processor busy. Section 15.5 does better.

Larger drivers describe the registers of a device with a `struct`, whose members are at the right distances:

```c
struct uart {
    volatile uint8_t data, enable, id, line, modem;     /* distances 0 to 4 */
    const volatile uint8_t status;                      /* distance 5, only for reading */
};
static struct uart *const uart = (struct uart *)0x10000000;
_Static_assert(__builtin_offsetof(struct uart, status) == 5, "wrong layout");
```

`const volatile` looks like a contradiction. It means that the program must not write to it, but it can change by itself. The last line lets the compiler check the layout. It is worth writing, because a wrong distance leads to another register, and no tool complains.

### Bits in a register

Often one register holds switches for different things, one bit each. Then `*control = 4;` sets bit 2 and clears all others. The usual form is `*control |= 4;`. It is a load, a calculation, and a store, so an interrupt handler that changes the same register in between loses its change (Section 12.7). For this reason, some chips have separate addresses for setting and for clearing: a store of 4 to the first sets bit 2 and leaves the others alone.

There is a second trap. In many status registers, you clear a bit by writing a *1* to it, and a 0 changes nothing. Here `*status |= 4;` is wrong. It loads all bits that are set and writes them back as 1, so it clears *all* of them, also events that nobody has seen yet. Write `*status = 4;`. The manual of the device marks such bits "W1C", "write 1 to clear".

### Why `volatile`

To the compiler, a device register looks like ordinary memory. Ordinary memory does not change by itself, and of two stores to the same place, only the last counts. For a device, both assumptions are wrong. This is what GCC makes at `-O2` of a function that sends `'a'` and then `'b'`:

```text
without volatile:
    li a5,98
    sb a5,0(a0)
    ret

with volatile:
    li a5,97
    sb a5,0(a0)
    li a5,98
    sb a5,0(a0)
    ret

```

Without `volatile`, the letter `a` is never sent. A loop that waits for the status bit suffers in the same way. It loads the register once, and if the bit is 0, it loops forever.

`volatile` tells the compiler that each access in the source text must really happen, and in the order of the source text. It does not make `x++` indivisible (Section 12.7). And it says nothing about *other* accesses.

### A message and a bell

That last limit causes real errors. Fast devices such as disks and network cards read their orders from ordinary memory. This is **direct memory access**, DMA for short. The program writes a message into memory and then stores to a register, the "bell", which tells the device to read it:

```c
#define MAIL (*(uint32_t *)0x80002000)              /* a word of ordinary memory */
#define BELL (*(volatile uint32_t *)0x10001000)     /* write 1: "read the message now" */
#define BUSY (*(volatile uint32_t *)0x10001004)     /* 1 until the device has read it */

void send(uint32_t message) {
    MAIL = message;
    BELL = 1;
    while (BUSY) { }
    MAIL = 0;
}
```

The register is `volatile`, so everything seems right. This is what GCC makes of it:

```text
send:
        li      a5,268439552
        li      a3,1
        sw      a3,0(a5)
        addi    a4,a5,4
.L2:
        lw      a5,0(a4)
        bne     a5,zero,.L2
        li      a5,-2147475456
        sw      zero,0(a5)
        ret

```

The message is never stored. `a0` does not appear at all. The compiler sees two stores to `MAIL`, and between them nothing that reads it. It does not know that the device does. So only the last one counts.

If you repair this, the processor can still make the same mistake. A store to memory may wait in a queue inside the processor, while the store to the device goes out at once. Then the device reads the old message. The instruction `fence w,o` stops this: all writes to memory before it must be visible before any output to a device after it. Figure 15.4 compares the two cases. Written in the following way, it also stops the compiler, because of the word `"memory"`:

```c
__asm__ volatile("fence w, o" : : : "memory");
```

<figure>
<img src="../figures/fig15-4.svg" width="680" alt="Two cases. Without the fence, the store to MAIL waits in the core, and the store to BELL goes out at once. The device reads MAIL while it still holds the old message. With the fence, MAIL is written first. Only then does the store to BELL go out, and the device reads the new message.">
<figcaption><b>Figure 15.4</b> The message and the bell. Without the fence, the bell can overtake the message.</figcaption>
</figure>

It stands between the store to `MAIL` and the store to `BELL`. The other direction needs a fence as well. When a device has written data into memory and then sets a status bit, the program reads the bit first and the data second. The processor may read the data earlier, and then it gets the old content. `fence i,r` between the two stops this.

One danger remains. If the device cannot see the processor's fast memory (Chapter 27), the program must also order this memory to write the message out. Whether that is necessary is in the manual of the chip.

You will hardly find such errors by testing. The simulator executes every instruction completely before the next one, and many boards show the error once a month. In Linux, drivers therefore do not use `volatile` pointers directly. They call functions such as `writel`, which contain the fence.

### Check yourself

1. What happens if `put` does not check the status?
2. Which is right for a register, `volatile uint8_t *p` or `uint8_t *volatile p`?

<details><summary>Answers</summary>

1. If the UART is still busy, the new byte replaces the old one, and characters get lost. On a simulator it may work, because its UART is always ready.
2. The first. The bytes that `p` points to are volatile. In the second, only the pointer itself is.

</details>

## 15.5 Input with interrupts

Our `get` waits until a byte arrives. While it waits, the program does nothing else. And while the program does something else, nobody looks at the UART. It has room for only a few bytes, 16 on the 16550 and on simpler ones just one. What comes after them is lost.

So let the UART interrupt the program. Three parts are needed: the device must ask, the interrupt controller must pass the question on, and the core must listen. The controller of our machine is the PLIC of Section 12.6. The UART is its device number 10.

```c
static void setup(void) {
    __asm__ volatile("csrw mtvec, %0" : : "r"(handler));
    PLIC(4 * 10) = 1;                                   /* priority of device 10 */
    PLIC(0x2000) = 1 << 10;                             /* core 0 wants to hear from it */
    PLIC(0x200000) = 0;                                 /* and from every priority above 0 */
    uart->enable = 1;                                   /* the UART reports each byte that arrives */
    __asm__ volatile("csrs mie, %0" : : "r"(1 << 11));  /* external interrupts */
    __asm__ volatile("csrsi mstatus, 8");
}
```

The handler follows a fixed form. It *claims* the interrupt, which means that it asks the controller which device it was. It takes *all* waiting bytes from the device and puts them into a queue. Then it reports *completion*, and the device may ask again.

```c
#define SIZE 64                                         /* a power of two */
static volatile char queue[SIZE];
static volatile uint32_t in, out;                       /* the handler writes in, the program out */
static volatile uint32_t lost;

__attribute__((interrupt("machine"), aligned(4))) static void handler(void) {
    uint32_t who = PLIC(0x200004);                      /* claim: which device was it? */
    if (who == 10) while (uart->status & 1) {           /* 10 is the UART; empty it completely */
        char c = (char)uart->data;
        if (in - out < SIZE) { queue[in % SIZE] = c; in = in + 1; }
        else lost = lost + 1;
    }
    PLIC(0x200004) = who;                               /* complete: the device may ask again */
}
```

The queue is the ring buffer from Section 12.7. The handler changes only `in`, and the main program changes only `out`, so interrupts never have to be blocked. We gave the program a long calculation and sent it 26 letters in the meantime:

```text
arrived during the calculation: 26 bytes, lost: 0
abcdefghijklmnopqrstuvwxyz

```

Read this result with care. It shows that the handler took all 26 bytes while the program was calculating (the calculation ends as soon as they are there). It does not show that they would be lost without it, because our simulator holds a byte back until the UART has room. A real wire does not wait. With a queue of 8 places instead of 64, and a calculation that does not end early, the same program reports 8 bytes and 18 lost. Figure 15.5 shows this case.

<figure>
<img src="../figures/fig15-5.svg" width="680" alt="A byte arrives at the UART. The UART asks the interrupt controller PLIC, which interrupts the core. The handler takes the byte and puts it into the queue. The queue has 8 places and holds a to h. The main program is still calculating and has taken nothing, so the 18 letters i to z are lost.">
<figcaption><b>Figure 15.5</b> The way of a byte from the UART to the main program, here with a queue of only 8 places after 26 bytes. The next byte would go into place 0, but <code>a</code> is still there.</figcaption>
</figure>

To keep it short, this handler assumes that every trap comes from a device. A real one first looks at `mcause`. After an error such as a wrong address, ours would find no device, return to the same instruction, and trap again, forever and without a word.

### What the handler must not do

A handler should take the data away from the device and return. Interpreting the command, calculating, or printing belongs in the main program. While the handler runs, MIE is 0, and no other interrupt is served, not even a more important one (Section 12.6). Somewhere else a byte is waiting. Large systems have a fixed structure for this. In Linux, a short first half runs at once, and a second half runs later, often in an ordinary thread, and can be interrupted.

And what if the queue is full? Then a byte *is* lost. No size prevents this if data comes faster than the program can use it. A good driver counts the losses, as ours does, and an even better one tells the sender to stop. For a serial port there is an additional wire for this purpose.

### Sizes from numbers

The size of a queue is not a matter of taste. Suppose the main program can be busy for 20 ms, for example because it erases flash memory. At 11,520 bytes per second, 230 bytes arrive in that time. So 64 places are not enough, and 256 are.

### Check yourself

1. Why does the handler use `while (uart->status & 1)` and not `if`?
2. What happens if the line that reports completion is missing?

<details><summary>Answers</summary>

1. Several bytes can be waiting. Also, another one can arrive while the handler takes the first. The loop leaves nothing behind.
2. The first interrupt works. After it, the controller waits for the report and passes on no further interrupt of this device. The program receives a few bytes and then is deaf.

</details>

## 15.6 C without its library

The C standard knows two kinds of environments. In a **hosted** one, the complete library exists, and the program begins at `main`. A **freestanding** one offers only headers that need no operating system, such as `<stdint.h>`, `<stddef.h>`, and `<limits.h>`. Since C23, most of `<string.h>` belongs to it too, for example `memcpy` and `strlen`, but not `strdup`, which needs `malloc`. GCC itself delivers neither the functions nor `<string.h>`. They must come from you or from a library. The option `-ffreestanding` tells GCC about this. `-nostdlib` keeps the linker from adding the library and its startup code.

So you write even simple things yourself:

```c
int answer = 42;                    /* .data */
int counter;                        /* .bss  */

void print(const char *s) { while (*s) put(*s++); }

void print_hex(uint32_t x) {
    for (int shift = 28; shift >= 0; shift -= 4) put("0123456789abcdef"[x >> shift & 15]);
}

int main(void) {
    print("hello\nanswer:  "); print_hex((uint32_t)answer);
    print("\ncounter: "); print_hex((uint32_t)++counter);
    print("\n");
    return 0;
}
```

Some calls can still appear that are not in your source text:

- GCC may use `memcpy`, `memmove`, `memset`, and `memcmp`, for example `memset` for a large local array with `= {0}`. A freestanding program must provide them if they are needed. Without `-ffreestanding`, GCC even turns your own clearing loop into a call of `memset`.
- An operation that the processor lacks becomes a call to `libgcc`, GCC's helper library: an unsigned 64-bit division on RV32 calls `__udivdi3`, and `float` arithmetic without the F extension calls `__addsf3` and others. Add `-lgcc` at the end of the command.

If the linker reports an undefined reference to a name that you never wrote, look here first.

There is a middle way. **Newlib** is a C library for small machines. It contains `printf`, `malloc`, and `strlen`, and leaves out only what the machine must do itself. You write about ten small functions, such as `_write`, which sends characters, and `_sbrk`, which gives memory to `malloc`. This is comfortable, but it has a price. The little program of Chapter 14, which prints one number with `printf`, has 71 KB. The one in this chapter has 516 bytes. Between them lies *newlib-nano*, a smaller build of the same library, which normally leaves out floating-point numbers in `printf`. With `--specs=nano.specs` and `-Os`, the same program has 10 KB.

### Check yourself

1. You write your own `memset` with a simple loop and compile it without `-ffreestanding`. What could go wrong?
2. Can a freestanding program use `uint32_t`? And `malloc`?

<details><summary>Answers</summary>

1. The compiler may recognize the loop and replace it with a call to `memset`. The function then calls itself forever.
2. `uint32_t` yes, it is only a type from a header. `malloc` no, unless you write or add an allocator.

</details>

## 15.7 Errors without an operating system

A program that crashes under Linux gives you a message. On bare metal, there is only silence. This small program reads from address `0x40`, where our machine has nothing:

```c
/* Chapter 15: a program with an error, and no handler. */
#include <stdint.h>
int main(void) {
    volatile uint32_t *p = (volatile uint32_t *)0x40;
    return (int)*p;
}

```

It prints nothing and never ends. The simulator can keep a log of all traps (option `-d int`). The log begins like this:

```text
cause:00000005, epc:0x80000074, tval:0x00000040
cause:00000001, epc:0x0, tval:0x00000000
cause:00000001, epc:0x0, tval:0x00000000
...

```

The first line is the real error: cause 5, a load, from address `0x40`. No handler is set. On this simulator `mtvec` begins with 0, so the processor jumps to address 0. There is no memory there either, so the next trap occurs, and so on, hundreds of thousands of times per second. Figure 15.6 shows the circle. Always look at the *first* trap.

<figure>
<img src="../figures/fig15-6.svg" width="680" alt="The load at 0x80000074 reads from 0x40, where nothing is: trap with cause 5. The processor jumps to the address in mtvec, which is 0. There is no memory, so the fetch fails: trap with cause 1. The processor jumps to 0 again, without end.">
<figcaption><b>Figure 15.6</b> A trap without a handler. After the first error, the processor only runs in a circle.</figcaption>
</figure>

The value `epc` says where it happened. The tool `addr2line` finds the line, if the program was compiled with `-g`:

```text
$ riscv64-unknown-elf-addr2line -e crash 0x80000074
/.../crash.c:5
```

**Table 15.3** Silence on bare metal: causes and tests.

| what could be wrong | how to find out |
|---|---|
| the program does not start | is `_start` at the reset address? (`nm`, `readelf -l`) |
| no stack, or it runs into `.bss` | print or inspect `sp`; compare with the symbols |
| a trap without a handler | set `mtvec` first; print `mcause`, `mepc`, and `mtval` |
| wrong variables | is `.data` copied and `.bss` cleared? |
| an endless wait for a device | right address? right bit? `volatile`? |

### The debugger

A **debugger** can do more. A small adapter connects your computer to a few pins of the chip, usually with a standard called JTAG. Inside the chip sits a debug unit. It can stop the core, read and write its registers and memory, and execute single instructions. The core is then in a special *Debug Mode*, above M mode. Traps do not occur there, so `mepc` and `mcause` remain as they were, and you can look at the error in peace.

A **breakpoint** stops the program at a chosen place. There are two kinds.

- For a *software* breakpoint, the debugger replaces the instruction with `ebreak`, and later puts the old one back. There can be any number of them, but only in memory that can be written.
- For a *hardware* breakpoint, the core compares the `pc` with a special register. This also works in flash and ROM. Many chips have only between two and eight of them. That is why your debugger sometimes says that no more breakpoints are available.

The same comparators can watch a data address. "Stop when someone writes to `counter`" finds in a minute the line that destroys a variable. Without them, this can take days.

Stopping has a limit, too. A motor does not wait, and a network partner gives up after a second. Then you need a program that writes short messages into a ring buffer in RAM while it runs, and you read them afterward.

### Errors that nobody sees

Under Linux, an access to a wrong address usually ends the program at once. A small chip has no page tables, and all of RAM is writable for everyone. In 2018, Marius Muench and others put five typical memory errors, for example a write past the end of a buffer, into two libraries, and ran them on different devices. On a desktop computer, all ten cases ended in a crash at once. On a small board without an operating system, none did. Three cases made the board hang, two gave wrong results, and five had no visible effect at all. The authors tested one device of each kind and placed the errors by hand, but the lesson is general: **on bare metal, "it runs" proves little.** So test as much of the code as possible on your computer, with `-fsanitize=address`, as our labs do. And if the chip has physical memory protection (PMP, Section 12.5), use it: forbid access to address 0 and to a small area below the stack, and writing to the code. One detail decides whether this works. A normal PMP entry limits only U mode, and our program runs in M mode. Set the bit L ("lock") in the entry. Then the rule also applies to M mode, and nobody can change it until the next reset.

### The first sign of life

Write the function that sends one character first, and use it for everything else. Before it works, a single store to the UART, directly after `_start`, shows whether you got that far.

### Check yourself

1. Why does the log show cause 1 from the second line on?
2. Why is setting `mtvec` one of the first things to do in a startup file?

<details><summary>Answers</summary>

1. The processor tries to fetch an instruction from address 0, where there is no memory. Cause 1 is the access fault of an instruction fetch.
2. Any later error, also in the startup code itself, then ends in a handler that can report it.

</details>

## 15.8 Programs that run for years

A device in a wall or in a satellite has no user who restarts it. Such programs follow stricter rules than ordinary ones.

### Memory

**The stack.** Without page tables, a stack that grows too large runs silently into `.bss`. So its size must be known. There are two ways. GCC's option `-fstack-usage` writes down how much each function needs. Add up the longest chain of calls, and then the deepest handler. In our small program `stack.c`, `main` calls `fib(20)`, and each of the 21 functions needs 16 bytes, together 336. The other way is to measure. Fill the memory with a known value before the start, let the program run, and look how far it has been changed:

```c
uint32_t stack_used(void) {
    const volatile uint8_t *p = (const volatile uint8_t *)__bss_end;
    while (*p == 0xa5) p++;
    return (uint32_t)(__stack_top - (const char *)p);
}
```

The result is 328. Eight bytes at the end belong to the last function, but it never wrote to them. Measuring shows only what happened in *this* run. The calculation covers all runs, but it fails with recursion of unknown depth and with function pointers. This is why rules for critical programs, such as MISRA C in cars, forbid recursion.

**The heap.** Many of these programs never call `malloc` after the start, or never at all. After months, free memory can consist of many small pieces, and a request for a large one fails, although enough is free in total. With fixed arrays, you know when linking that everything fits.

Memory is not growing as it does in PCs. Levy and others compared typical chips for sensors: in more than ten years, RAM grew only from 10 KB to 64 KB, because every kilobyte uses current even while the device sleeps.

### The watchdog

A **watchdog** is a timer that resets the chip when it runs out. The program has to set it back regularly, and so proves that it is alive. If the program hangs, the device starts again after a second.

Set it back in one place only, in the main loop, and only if all parts of the program have reported that they work. In a timer interrupt it would be useless, since interrupts still work when the main program hangs. After a reset, the startup code should read the reason and store it, or you will never learn that it happened.

A famous case is NASA's Mars Pathfinder of 1997. A few days after the landing, it began to restart by itself. An important task needed a lock that an unimportant task held. The unimportant one did not get to run, because tasks of medium importance were busy all the time. This is **priority inversion**. Figure 15.7 shows it. The important task did not finish in time. Another task checked this in every cycle, like a watchdog written in software, and it reset the computer. That kept the mission alive. Data already collected was safe, but the rest of the day's work had to wait until the next day. The team reproduced the error on an identical computer on Earth, and sent a small change through space that switched on a protection against it: whoever holds the lock inherits the importance of the one who waits. The team had seen such a restart before the landing, but could not make it happen again, and other work was more urgent. An error that you cannot repeat is still an error. Record it.

<figure>
<img src="../figures/fig15-7.svg" width="680" alt="Two time lines with three tasks. Above, the unimportant task holds the lock, the important one waits for it, and the task of medium importance runs so long that the unimportant one cannot go on: restart. Below, the unimportant task inherits the importance, finishes with the lock, and the important task runs in time.">
<figcaption><b>Figure 15.7</b> Priority inversion, and the protection against it. In the second case, the task with the lock counts as important, so the medium one must wait.</figcaption>
</figure>

### Updates

Every connected device needs updates, and the power can fail in the middle of one. A device with half a program is dead. The usual solution is two **slots** in flash, A and B. The program runs from A while it writes the new version to B. Then it restarts, and a small loader decides which slot to use:

1. Is the content complete? The loader calculates a checksum, or better, verifies a signature.
2. Of the complete ones, take the newer.
3. The new one is on trial. If it does not report within a few starts that it works, the loader returns to the old one.

Figure 15.8 shows an update from version 1 to version 2.

<figure>
<img src="../figures/fig15-8.svg" width="680" alt="Five states of the slots A and B. First, version 1 runs from A. Then it writes version 2 into B while it runs. After the restart, version 2 runs from B on trial, and one of three tries is used. If it works, it is confirmed and stays. If it does not, all tries are used up, and version 1 runs from A again.">
<figcaption><b>Figure 15.8</b> An update with two slots. The three bits are the tries that are left: each start on trial clears one.</figcaption>
</figure>

Two details make this harder than it sounds. First, flash is not written like RAM. You can only *erase* a whole block, often several KB, which sets all bits to 1. After that, writing can only turn a 1 into a 0. So a counter of tries is often a row of 1 bits, and each start clears one. A block also wears out, typically after 10,000 to 100,000 erasures. Second, a program is linked for one address (Section 15.2), so the same file cannot run from A and from B. There are several ways out: build it twice, let the hardware exchange the addresses of the slots, copy the chosen program to RAM, or always run from A and let the loader exchange the contents. The open-source loader MCUboot offers several of these.

Many phones, cars, and network devices work this way. The simple form costs twice the flash. Newer Android phones keep only the parts needed for starting twice, and store the other changes in a temporary area until the new version has started successfully. In the lab, you write the loader's decision.

### Bare metal, a small system, or Linux

**Table 15.4** Three ways to build a device.

| | bare metal | real-time system, for example FreeRTOS or Zephyr | Linux |
|---|---|---|---|
| memory | from 1 KB | from about 10 KB | from several MB |
| several tasks | one loop and handlers | yes, with priorities | yes, protected from each other |
| reaction time | short, limited by the longest handler and the longest step of the loop | short, with a known limit | usually short |
| network, files, displays | write or add each part | libraries | everything is there |
| start | milliseconds or less | milliseconds | seconds |

The numbers are orders of magnitude. The decision usually depends on two questions: how many things happen at the same time, and how much energy there is. One loop is easy to understand as long as each step in it is short. When a step has to wait in the middle, the loop becomes a tangle, and a small system pays off.

### Check yourself

1. A colleague sets the watchdog back in the handler of the timer interrupt, "then it is always on time". What do you answer?
2. The power fails while the device writes slot B. What does the loader do at the next start?

<details><summary>Answers</summary>

1. The handler also runs when the main loop hangs, so the watchdog would never notice. It then only finds errors that stop the timer interrupt.
2. The checksum of B is wrong, so the loader starts A, the old version. The update can be repeated.

</details>

## Summary

- On bare metal, startup code does what the loader and the C library do elsewhere: set `sp`, copy `.data`, clear `.bss`, call `main`.
- The linker script describes the memory, places the sections, and defines symbols for the startup code.
- `.data` has two addresses. Its start values are stored in ROM, and the variables are used in RAM.
- Devices are accessed with loads and stores. Check the status before you send or receive, and use `volatile`.
- `volatile` does not order ordinary memory. A message for a device needs a fence before the bell.
- With interrupts and a queue, the program can work while bytes arrive. The handler only empties the device.
- A freestanding program has no library. GCC may still call `memcpy` and similar functions, and helpers from `libgcc`.
- When a program is silent, look for the first trap. On bare metal, many errors have no visible effect at first.
- Programs that run for years need a known stack size, a watchdog in the main loop, and two slots for updates.

This chapter leaves out the details of the debug unit and of JTAG, the caches of devices (Chapter 33), `#embed`, newlib's own startup file, the measurement of interrupt latency, and the construction of a real-time system. Experiments with the order of memory accesses on real cores belong to Chapter 43.

## Lab 15: A program from reset

**Goal.** Bring a program to life on a machine that has nothing but memory and a serial port. **Time:** about 170 minutes. **Files:** [lab-15.zip](https://leorium.com/arch/downloads/lab-15.zip). Unpack it, and open a terminal in its folder.

```bash
sh run.sh
```

RAM is filled with random values before each run, so nothing works by luck. The tests are in `test.c`. They report through the simulator's debugging channel and do not need your serial port. At the start, the program cannot be linked.

**Part 1. Predictions (15 minutes).** Fill in `predict.h`. The script checks it as soon as the program runs.

**Part 2. The linker script (40 minutes).** Complete `lab.ld`. When all names are defined, the program is linked, but it does not print anything yet, because the startup code is empty.

**Part 3. The startup code (35 minutes).** Complete `start.S`. Now the first tests appear. *Hint:* write steps 1, 4, and 5 first. Then the tests already tell you what is wrong with the variables.

**Part 4. The serial port (50 minutes).** Complete `lab.c`. The tests use a slow device in memory in addition to the real UART. It becomes ready only after a while.

**Part 5. The loader's decision (30 minutes).** Write `slot_ok` and `choose_slot` in `lab.c`. The structure `slot` and the exact rules are in `lab.h`. *Hint:* check `length` before you use it. An erased flash memory contains only 1 bits.

**Questions to answer afterward.** (a) In a copy of the lab folder, remove `volatile` from `uart_put` in `lab.c` and `lab.h`, and run `riscv64-unknown-elf-gcc -march=rv32im_zicsr -mabi=ilp32 -std=c23 -O2 -ffreestanding -S lab.c -o -`. Ignore the warnings and look at the loop. What happened? (b) How would you change the linker script if the machine had only RAM and a loader? (c) Your `print_hex` has no `printf` to help. How could you print a number in decimal? What does it need that hexadecimal does not? (d) The checksum in `lab.h` rotates its value before each addition. Which error would a plain sum of all bytes not notice? And why does neither help against an attacker?

<details><summary>Solution and answers (open after trying)</summary>

```c
#define P1 2140
#define P2 6040
#define P3 0x80000834
#define P4 0x80200028
#define P5 0x21

```

```text
MEMORY {
    ROM : ORIGIN = 0x80000000, LENGTH = 1M
    RAM : ORIGIN = 0x80200000, LENGTH = 1M
}
SECTIONS {
    .text   : { *(.text.start) *(.text*) }  > ROM
    .rodata : { *(.rodata*) *(.srodata*) . = ALIGN(4); }  > ROM
    .data   : {
        __data_start = .;
        *(.data*) *(.sdata*)
        . = ALIGN(4);
        __data_end = .;
    } > RAM AT > ROM
    __data_load = LOADADDR(.data);
    .bss : {
        __bss_start = .;
        *(.bss*) *(.sbss*)
        . = ALIGN(4);
        __bss_end = .;
    } > RAM
    __stack_top = ORIGIN(RAM) + LENGTH(RAM);
}
```

```asm
_start:
    lui  sp, %hi(__stack_top)
    addi sp, sp, %lo(__stack_top)
    la   t0, __data_load        # copy .data from ROM to RAM
    la   t1, __data_start
    la   t2, __data_end
1:  bgeu t1, t2, 2f
    lw   t3, 0(t0)
    sw   t3, 0(t1)
    addi t0, t0, 4
    addi t1, t1, 4
    j    1b
2:  la   t1, __bss_start        # clear .bss
    la   t2, __bss_end
3:  bgeu t1, t2, 4f
    sw   zero, 0(t1)
    addi t1, t1, 4
    j    3b
4:
    call main
    li   t0, 0x100000           # ask the simulated machine to switch off
    li   t1, 0x5555
    sw   t1, 0(t0)
5:  j    5b                     # if it does not: stay here
```

```c
void uart_put(volatile uint8_t *uart, char c) {
    while (!(uart[5] & 0x20)) { }
    uart[0] = (uint8_t)c;
}

char uart_get(volatile uint8_t *uart) {
    while (!(uart[5] & 0x01)) { }
    return (char)uart[0];
}

void print(volatile uint8_t *uart, const char *s) {
    while (*s) uart_put(uart, *s++);
}

void print_hex(volatile uint8_t *uart, uint32_t x) {
    for (int shift = 28; shift >= 0; shift -= 4)
        uart_put(uart, "0123456789abcdef"[x >> shift & 15]);
}

int read_line(volatile uint8_t *uart, char *line, int size) {
    int n = 0;
    for (char c = uart_get(uart); c != '\n'; c = uart_get(uart))
        if (n < size - 1) line[n++] = c;
    line[n] = 0;
    return n;
}

int slot_ok(const struct slot *s) {
    if (s->valid != VALID || s->length > SLOT_SIZE) return 0;
    uint32_t sum = 0;
    for (uint32_t i = 0; i < s->length; i++)
        sum = (sum << 1 | sum >> 31) + s->program[i];
    return sum == s->checksum;
}

int choose_slot(struct slot slots[2]) {
    int best = -1;
    for (int i = 0; i < 2; i++) {
        if (!slot_ok(&slots[i]) || (!slots[i].confirmed && slots[i].tries == 0)) continue;
        if (best < 0 || slots[i].version > slots[best].version) best = i;
    }
    if (best >= 0 && !slots[best].confirmed) slots[best].tries--;
    return best;
}
```

(a) The status is loaded once, before the loop. If the port is not ready at that moment, the loop never ends. (b) Remove `AT > ROM` and put everything into RAM. Then the two addresses of `.data` are the same, and the copy loop is not needed. (c) Divide by 10 repeatedly. The remainders are the digits, the last one first, so you need a small buffer to reverse them. In hexadecimal, shifts give the digits directly, from the first to the last. (d) Two bytes that have changed places. An attacker who changes the program simply calculates the new checksum. A signature needs a secret key that is not in the device.

</details>

## Quiz 15

Allow 60 minutes, on paper, without a computer. Questions 9 to 12 are of the kind that a graduate course asks.

1. Put in the right order, and say which step may be exchanged with which: clear `.bss`, call `main`, set `sp`, copy `.data`.

2. A program has 12 KB in `.text`, 3 KB in `.rodata`, 1 KB in `.data`, and 6 KB in `.bss`. The chip has 32 KB of flash and 8 KB of RAM. Does it fit? How much is left for the stack?

3. Someone writes `extern int __bss_start;` in C and then uses `__bss_start` as the address where clearing begins. What do they really get? Write it correctly.

4. A student forgets `AT > ROM`. On the simulator, the program works. On the real chip, all initialized variables are wrong. Explain both.

5. Write a function `int ready(void)` that returns 1 if a byte has arrived at the UART of Table 15.2, and 0 otherwise, without waiting.

6. The UART sends 11,520 characters per second. A program prints a line of 60 characters in each of its loops, with polling. How many loops per second are possible at most?

7. `for (;;) { if (flag) break; }` where `flag` is set by an interrupt handler, and `*led = 1; *led = 0;` where `led` points to a device register. For each, say what can go wrong without `volatile`.

8. A program hangs immediately after the start. The log of traps begins with `cause:00000007, epc:0x80000158, tval:0x801ffffc`. RAM starts at `0x80200000`. `nm` shows that `main` begins at `0x80000154`. What is wrong?

9. A UART receives 11,520 bytes per second and has a queue of 16 bytes. It can be set to interrupt when 1, 4, 8, or 14 bytes are waiting. In the worst case, the handler starts 500 µs after the request. Which setting do you choose, and how many interrupts per second does it cause? What happens to the last 3 bytes of a message, and what must the device offer to solve this?

10. A device updates itself in slot B in these steps: (1) erase B, (2) write the header with the word that marks it as valid, the version, and the checksum, (3) write the program. The loader looks only at the valid word and the version, because "the checksum takes too long". For each step, say what happens if the power fails during it. Repair the order without calculating the checksum at each start. What else can go wrong while the new program is running well?

11. A chip has 8 KB of RAM. `.data` and `.bss` have 5,600 bytes together. The longest chain of calls is `main` (96 bytes), `receive` (320), and then `parse`, which calls itself once for each open bracket in the message (48 bytes each). One handler can interrupt at any time and needs 160 bytes. How many open brackets are possible? What happens with a message of 100 brackets, and why might no test show it? Name two repairs.

12. A sensor has a battery of 200 mAh. Once a minute, it works for 5 ms and uses 10 mA. The rest of the time it sleeps with 2 µA. (a) How long does the battery last? (b) A new version also looks at a button every 10 ms, which takes 20 µs at 10 mA. How long does it last now? (c) Suggest something better. (d) The marketing department would like to use a Linux board that needs 50 mA all the time. Answer with a number.

<details><summary>Answers</summary>

1. Set `sp`, copy `.data`, clear `.bss`, call `main`. The copy and the clearing can be exchanged. `sp` can also be set later, as long as it is before `call main`. `main` must be last.

2. Flash: 12 + 3 + 1 = 16 KB, it fits. RAM: 1 + 6 = 7 KB, so 1 KB is left for the stack. That is little.

3. The name of an `int` variable means its value, so they get the word that is stored at this address, random data. Correct: `extern char __bss_start[];`, or `&__bss_start` with the first declaration.

4. The linker then puts the values of `.data` at the RAM address in the file. Both addresses are now the same, so the startup code copies the values onto themselves. The simulator loads the file and writes them there, like an operating system. On the chip, only the flash keeps its content, and the RAM is random after switching on.

5. `int ready(void) { return UART[STATUS] & 1; }`

6. 11,520 / 60 = 192.

7. The compiler may load `flag` once and never again, so the loop does not end. It may leave out the store of 1, because the store of 0 follows directly, and the LED never lights up.

8. Cause 7 is an access fault of a store. The address is just *below* RAM, and the instruction is the second one of `main`, where it saves a register on the stack. So `sp` was set to the start of RAM (`0x80200000`) instead of its end.

9. In 500 µs, 11,520 × 0.0005 = 5.8, so up to 6 more bytes arrive. With 8 waiting, there are at most 14, which fits. With 14 waiting, bytes would be lost. So choose 8, with 11,520 / 8 = 1,440 interrupts per second. The last 3 bytes never reach the limit of 8 and would remain in the device. It must also interrupt if bytes are waiting and nothing new has come for some time. The 16550 does this after the time of four characters.

10. Power failure in (1): B holds an older version than A. If its header is untouched or completely erased, the loader starts A, and nothing bad happens. But the header can be half erased. If the valid word is still there and the version already reads `0xffffffff`, as erased flash does, B looks like the newest version, and the loader starts an erased program. In (2): B is valid and newer, but has no program, so the loader starts garbage. In (3): the same with half a program. Repair: first erase the valid word, then the rest, write the program, read it back and compare the checksum, and write the valid word last, as a single step. Then it is there only if everything before is complete. Even so, the new version may run but no longer be able to receive updates, for example because its network part is broken. So it should confirm itself only after it has reached the server. (An attacker could also offer an old version with a known error. So a device should refuse versions that are lower than a stored minimum.)

11. 8,192 - 5,600 = 2,592 bytes remain for the stack. Without `main`, `receive`, and the handler, there are 2,592 - 96 - 320 - 160 = 2,016 for `parse`, which is 42 calls. The first call comes from `receive`, before any bracket, so 41 open brackets are possible. With 100 brackets, there are 101 calls. They need 4,848 bytes, and 2,016 are free, so the stack grows 2,832 bytes into `.bss` and overwrites variables there. A test may not show it, because perhaps nobody uses these variables soon, or because the handler did not come at the deepest point. Repairs: count the depth and refuse messages with more than, say, 20; or write `parse` with a loop and a small array of its own. In addition, an area below the stack can be protected with a locked PMP entry, so that the error at least becomes a trap.

12. (a) The average is 10 mA × 5 / 60,000 = 0.83 µA, plus 2 µA, together 2.83 µA. 200 mAh / 2.83 µA = 70,600 hours, about 8 years. (Real batteries lose some charge by themselves.) (b) 20 µs in 10 ms is 0.2% of the time, 20 µA. Together 22.8 µA, so 8,760 hours, one year. (c) Let the button cause an interrupt that wakes the chip. Then it costs nothing while nobody presses it. (d) 200 / 50 = 4 hours.

If you missed question 1, 3, or 4, reread Sections 15.1 to 15.3. For 2, reread 15.2; for 5 to 7, 15.4; for 8, 15.7; for 9, 15.5; and for 10 to 12, 15.1 and 15.8.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| bare metal | 裸機 | device register | 裝置暫存器 |
| linker script | 連結器腳本 | memory-mapped I/O | 記憶體映射輸入輸出 |
| startup code | 啟動程式碼 | polling | 輪詢 |
| reset | 重置 | serial port (UART) | 序列埠 |
| ROM, flash | 唯讀記憶體、快閃記憶體 | hosted, freestanding | 託管環境、獨立環境 |
| load address | 載入位址 | driver | 驅動程式 |
| boot ROM | 開機唯讀記憶體 | secure boot | 安全開機 |
| direct memory access (DMA) | 直接記憶體存取 | watchdog | 看門狗計時器 |
| breakpoint | 中斷點 | priority inversion | 優先權反轉 |

## References

1. RISC-V International, *The RISC-V Instruction Set Manual, Volume II: Privileged Architecture*, version 20250508, 2025. Section 3.4, "Reset", p. 60. The state of a core after reset.
2. ISO/IEC 9899:2024, *Programming Languages: C* (C23), cited from the draft N3220. Clause 5.1.2, "Execution environments", p. 12: the two environments of C. Clause 6.7.4, "Type qualifiers", p. 120: the meaning of `volatile`.
3. Free Software Foundation, [*Using the GNU Compiler Collection*](https://gcc.gnu.org/onlinedocs/gcc/Standards.html), chapter "Language Standards Supported by GCC". It lists the four functions that a freestanding program must provide.
4. Free Software Foundation, [*The GNU Linker*](https://sourceware.org/binutils/docs/ld/Scripts.html), chapter "Linker Scripts". The language of linker scripts.
5. Marius Muench, Jan Stijohann, Frank Kargl, Aurélien Francillon, and Davide Balzarotti, "What You Corrupt Is Not What You Crash: Challenges in Fuzzing Embedded Devices", *NDSS 2018*. [doi:10.14722/ndss.2018.23166](https://doi.org/10.14722/ndss.2018.23166). The source of the experiment in Section 15.7. Worth reading in full.
6. Amit Levy and others, "Multiprogramming a 64kB Computer Safely and Efficiently", *SOSP 2017*, pp. 234–251. [doi:10.1145/3132747.3132786](https://doi.org/10.1145/3132747.3132786). Describes Tock, an operating system for small chips that keeps its parts apart with the language Rust and with memory protection. It shows how much of a large system is possible in 64 KB. The numbers on the growth of RAM are from here. Worth reading in full.
7. Glenn E. Reeves, ["What Really Happened on Mars?"](https://www.cs.cornell.edu/courses/cs614/1999sp/papers/pathfinder2.html), email, December 15, 1997. The story of Mars Pathfinder, told by the leader of the software team.
8. National Vulnerability Database, [CVE-2019-8900](https://nvd.nist.gov/vuln/detail/CVE-2019-8900). The error in Apple's boot ROM.
