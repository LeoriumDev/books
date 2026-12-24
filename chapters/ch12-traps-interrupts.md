# Chapter 12. System instructions, traps, and interrupts

Until now, the running program decided everything. The next instruction was the one below, or the target of its own branch. Real machines need more. A program must be able to ask the operating system for a service. The processor must react when an instruction makes no sense. And a clock or a network card must be able to get attention, whatever is running.

RISC-V handles all three with one mechanism, the **trap**. The processor saves where it was, and jumps to a function that was prepared for this moment. This chapter shows the mechanism from the point of view of software. In the lab you write a trap handler that serves system calls, adds an instruction that the processor does not have, and counts the ticks of a timer.

By the end of the chapter you should be able to:

- name the kinds of traps, and find the reason in `mcause`;
- list what the hardware does at a trap and at `mret`, and what it leaves to software;
- write the entry and exit code of a trap handler;
- explain how a system call crosses from user mode to the operating system;
- set up a timer interrupt;
- find races between a program and its interrupt handler, and repair them;
- explain how a kernel, a firmware, and a program share one processor;
- estimate what traps cost, and say when polling is better.

You need Chapters 9 and 10. We work on RV32 with no operating system, on the simulated machine that the labs already use.

## 12.1 Three reasons for a trap

**Table 12.1** Traps, by their cause.

| kind | caused by | example | what usually follows |
|---|---|---|---|
| system call | the instruction `ecall` | the program wants to write to a file | the request is served, and the program continues |
| exception | an instruction that cannot be completed | an illegal instruction, a load from a bad address | the program is stopped, or the problem is repaired |
| interrupt | something outside the program | the timer, a key, a network packet | the event is served, and the program continues |

System calls and exceptions are **synchronous**: they belong to one instruction and happen every time it runs in the same situation. Interrupts are **asynchronous**. They can come between any two instructions. (The RISC-V manuals count `ecall` among the exceptions, because the hardware treats it like one.)

A trap looks like a function call that the program did not write. That comparison is useful, with one important difference. The interrupted program did not prepare for the call. It has not saved its `a` and `t` registers. So a trap handler must preserve *every* register.

### Privilege modes

A user program must not be able to change the handler or switch off the timer. For this the processor has **privilege modes**. At any moment it is in one of them:

- **M** (machine) mode may do everything. The processor starts in it.
- **S** (supervisor) mode is meant for the kernel of an operating system. Small processors do not have it.
- **U** (user) mode is for ordinary programs. It cannot use `mret` or the registers of machine mode.

A trap is the only way from U mode to a more powerful one, and it always leads to the address that the system has chosen. The program can knock at the door, but it cannot choose where the door opens.

### Check yourself

1. Which of these are synchronous: a division by zero in RISC-V, a load from a bad address, a timer tick, `ecall`?
2. An ordinary function may change `t0`. Why may a trap handler not?

<details><summary>Answers</summary>

1. The bad load and `ecall`. The tick is asynchronous. The division causes no trap at all (Section 11.3).
2. The interrupted code did not call anything. It may be using `t0` in the middle of a calculation.

</details>

## 12.2 Control and status registers

The state that controls traps is not in `x0` to `x31`. It is in separate **control and status registers**, or CSRs. Each has a name and a 12-bit number. [Appendix B](appB-risc-v-instructions.md) lists more of them, and all fields of `mstatus`.

**Table 12.2** The CSRs of this chapter. The `m` stands for machine mode.

| name | number | content |
|---|---|---|
| `mstatus` | `0x300` | bit 3, MIE: interrupts allowed. Bit 7, MPIE: its old value. Bits 12 and 11, MPP: the old mode |
| `mie` | `0x304` | which kinds of interrupts are allowed, one bit for each |
| `mtvec` | `0x305` | the address of the trap handler |
| `mscratch` | `0x340` | free for the handler |
| `mepc` | `0x341` | the `pc` of the interrupted program |
| `mcause` | `0x342` | the reason for the trap |
| `mtval` | `0x343` | more about it, for example a bad address |
| `mip` | `0x344` | which interrupts are waiting |
| `mcycle`, `mcycleh` | `0xb00`, `0xb80` | a 64-bit count of clock cycles, low and high half |

Three instructions access them. Each reads the old value into `rd` and changes the CSR in one step:

- `csrrw rd,csr,rs1` writes `rs1` ("read and write");
- `csrrs rd,csr,rs1` sets the bits that are 1 in `rs1`;
- `csrrc rd,csr,rs1` clears the bits that are 1 in `rs1`.

Three more, `csrrwi`, `csrrsi`, and `csrrci`, take a 5-bit constant in place of `rs1`. Pseudo-instructions cover the common cases: `csrr a0,mcause` only reads, `csrw mtvec,a0` only writes, and `csrs` and `csrc` set and clear bits without returning the old value (`csrsi` and `csrci` with a constant). These instructions form the extension Zicsr. In U mode, using a machine CSR is an illegal instruction.

### Rights in the number

The number of a CSR says who may use it. Bits 9 and 8 name the lowest mode that has access: `00` for U, `01` for S, `11` for M. If bits 11 and 10 are both 1, the register can only be read. So the hardware needs no table of rights. Take `mstatus`, `0x300` = `0011 0000 0000`: machine mode only, and writable. The counter `cycle`, `0xc00`, allows reading in U mode, and nobody can write it. But the number is only the first test. Machine mode must also set a bit in the register `mcounteren`, and a kernel in S mode one in `scounteren`. Otherwise, reading `cycle` is an illegal instruction. A system may want this, because an exact clock helps an attacker to measure what other programs do. The same count has a second name for machine mode, `mcycle`, `0xb00`, which can be written. Figure 12.1 takes three numbers apart.

<figure>
<img src="../figures/fig12-1.svg" width="680" alt="The 12-bit numbers of three CSRs. Bits 11 and 10 are 11 if the register can only be read. Bits 9 and 8 name the lowest mode with access: 00 is U, 01 is S, 11 is M. mstatus, 0x300, is 001100000000: reading and writing, only M mode. mcycle, 0xb00, is 101100000000: reading and writing, only M mode. cycle, 0xc00, is 110000000000: only reading, from U mode up.">
<figcaption><b>Figure 12.1</b> The rights are in the upper four bits of the number.</figcaption>
</figure>

The rights explain a detail of the instructions. `csrrs rd,csr,x0` sets no bits, but is it a write? For a read-only register that would be an error. The manual decides: if `rs1` is `x0`, `csrrs` and `csrrc` do not write at all. That is why `csrr` can be built from `csrrs`.

### Registers that do not keep every value

An ordinary register returns what you have written. A CSR need not. Many fields are **WARL**: "write any values, reads legal values". You may write anything, but you read back only something that the processor supports. The lowest two bits of `mtvec`, for example, choose a mode. Only 0 and 1 have a meaning. After our simulated processor was asked for mode 3, it reported mode 0.

This is useful. A program can find out what a processor supports: write a wish, and read what became of it.

A CSR that lists the abilities is `misa`. Its bits 0 to 25 stand for the letters A to Z. Our machine reports `0x401411ad`. The lowest twelve bits are `0001 1010 1101`, so bits 0, 2, 3, 5, 7, and 8 are set: A, C, D, F, H, and I. Most newer extensions have no bit of their own. Bit 1, B, says only that Zba, Zbb, and Zbs are all there. And user programs cannot read `misa` at all. They ask the kernel. On Linux, the system call `riscv_hwprobe` answers, and the C library uses it to choose the fastest version of a function.

Reading and writing in one step has an advantage: nothing can come between the two. `csrrw sp,mscratch,sp` even exchanges two registers without a third. You will need exactly that.

### Check yourself

1. Which instruction sets bit 3 of `mstatus` and leaves the others alone?
2. Why is setting bits with `csrs` safer than `csrr`, `ori`, `csrw`?

<details><summary>Answers</summary>

1. `csrsi mstatus,8`, or `li t0,8` and `csrs mstatus,t0`.
2. An interrupt could change the register between the read and the write, and the write would undo that change. `csrs` does everything in one step.

</details>

## 12.3 Trap entry and return

When a trap occurs, the hardware does five things in one step:

1. It copies the `pc` into `mepc`: the address of the instruction that caused the trap, or, for an interrupt, of the next one that has not run yet.
2. It writes the reason into `mcause`, and details into `mtval`.
3. It copies MIE to MPIE and clears MIE. So no interrupt can disturb the handler.
4. It stores the current mode in MPP and switches to M mode.
5. It puts the address from `mtvec` into the `pc`.

That is all. It saves no other register, and it does not touch the stack. Everything here is something that software could not do afterward, because the jump destroys it.

The instruction `mret` goes back. It restores MIE from MPIE and the mode from MPP, and jumps to the address in `mepc`. Afterward MPIE is 1 and MPP is U.

<figure>
<img src="../figures/fig12-2.svg" width="640" alt="A program runs add at 0x120. Then an interrupt comes. The hardware sets mepc to 0x124, mcause to 0x80000007 and MIE to 0, and jumps to the handler. The handler saves the registers, does its work, restores the registers and runs mret, which jumps back to 0x124.">
<figcaption><b>Figure 12.2</b> An interrupt between two instructions. The program does not notice, except that time has passed.</figcaption>
</figure>

### Reasons

In `mcause`, bit 31 is 1 for an interrupt and 0 for an exception. The other bits are a code.

**Table 12.3** Common values of `mcause`.

| exception | code | interrupt | code |
|---|---|---|---|
| illegal instruction | 2 | software, from another core | `0x80000003` |
| breakpoint, `ebreak` | 3 | timer | `0x80000007` |
| misaligned load, store | 4, 6 | external, from a device | `0x8000000b` |
| access fault: bad address of a load, a store | 5, 7 | | |
| `ecall` from U, S, M mode | 8, 9, 11 | | |
| page fault (Chapter 31) | 12, 13, 15 | | |

Read as a signed number, `mcause` is negative exactly for interrupts. One `bltz` separates the two groups.

A program that causes traps on purpose shows what the handler sees:

```text
the word 0              mcause 00000002  mtval 00000000
a custom instruction    mcause 00000002  mtval 00c5850b
ebreak                  mcause 00000003  mtval 8000033c
ecall in machine mode   mcause 0000000b  mtval 00000000
load from address 4     mcause 00000005  mtval 00000004
store to address 8      mcause 00000007  mtval 00000008
read of a missing CSR   mcause 00000002  mtval 5c0022f3

```

For a bad address, `mtval` holds the address. For an illegal instruction, it holds the instruction itself. For `ebreak`, it holds the address of the `ebreak`. (A processor may also leave `mtval` at 0. Then a handler that needs the instruction must read it from memory at `mepc`.)

### Precise traps

"All instructions before `mepc` are complete, and this one and all later ones have done nothing." A trap with this property is **precise**. It sounds natural, but it is a promise that costs the designer much work. Fast processors execute many instructions at once and out of order. When an old one fails, some younger ones have already calculated, and their results must disappear without a trace (Chapter 36).

The IBM System/360 Model 91 of 1967 did not keep this promise. After an error in a calculation, the programmer learned only that it had happened somewhere nearby. Today common processors have precise traps, with rare exceptions, because an operating system needs them. It can only repair a page fault and continue if it knows exactly where.

### Where to continue

After an exception, `mepc` points to the instruction that caused it. If the handler repaired the problem, that is right: the instruction runs again, and this time it works. Virtual memory depends on this.

After an `ecall`, running it again would be an endless loop. The handler must add 4 to `mepc`. After an interrupt, `mepc` is already correct, because the instruction there has not run yet.

### Check yourself

1. The handler for an illegal instruction does nothing but `mret`. What happens?
2. `mcause` is `0x80000007`, and `mepc` is `0x80000120`. Has the instruction at `0x80000120` been executed?

<details><summary>Answers</summary>

1. The same instruction runs again and causes the same trap, forever.
2. Not yet. The interrupt came just before it.

</details>

## 12.4 A trap handler

The handler has a short part in assembly and a longer one in C. The assembly part saves all registers in memory, calls the C function, restores the registers, and returns. The saved registers form a **trap frame**, which C sees as a structure:

```c
struct frame { uint32_t x[32]; uint32_t pc; };     /* x[1] = ra, x[2] = sp, ..., x[10] = a0, ... */
```

The first instructions are the difficult ones. To save a register, you need an address, and an address must be in a register. But all of them belong to the interrupted program. Even `sp` cannot be trusted. A user program can put anything there.

This is what `mscratch` is for. While the program runs, it holds the end of a separate stack for the handler. One instruction exchanges it with `sp`:

```text
trap_entry:
    csrrw sp, mscratch, sp     # sp = the handler's stack, mscratch = the old sp
    addi  sp, sp, -144         # room for the frame
    sw    x1, 4(sp)
    sw    x3, 12(sp)
    ...                        # x4 to x31 in the same way
    csrr  t0, mscratch
    sw    t0, 8(sp)            # the old sp is x2
    csrr  t0, mepc
    sw    t0, 128(sp)
    mv    a0, sp
    call  handle               # void handle(struct frame *f)
```

The way back does the same in reverse order. It writes `mepc` from the frame, sets `mscratch` to the end of the handler's stack again, loads all registers, `sp` last, and executes `mret`. Figure 12.3 shows where everything is when the C function starts.

<figure>
<img src="../figures/fig12-3.svg" width="680" alt="Left, three moments. While the program runs, sp holds the stack of the program and mscratch the end of our stack. After csrrw sp,mscratch,sp they are exchanged. After addi sp,sp,-144, sp points 144 bytes below the end. Right, the frame in memory: offset 0 is not used, x1 is at 4, the old sp at 8, x3 at 12, and so on to x31 at 124, the pc at 128, and 12 unused bytes up to the end at 144.">
<figcaption><b>Figure 12.3</b> Left: one instruction exchanges the two stacks, and the next one makes room. Right: the trap frame, with the lowest address at the bottom.</figcaption>
</figure>

Since the saved registers are in memory, the C function can read and *change* them. When it writes to `f->x[10]`, the program finds a new value in `a0`. When it adds 4 to `f->pc`, the program continues one instruction later. In the following function, `READ`, `SET`, and `CLEAR` are macros for `csrr`, `csrs`, and `csrc`, and `leave_user` is a piece of assembly that ends the user program.

```c
void handle(struct frame *f) {
    cause = READ(mcause); value = READ(mtval); status = READ(mstatus); where = f->pc;
    if (cause == 0x80000007) {                       /* the timer */
        ticks++;
        shared++;
        set_alarm(time_now() + period);
    } else if (cause == 8 && f->x[17] == 64) {       /* ecall from user mode, a7 = 64: write */
        text = (const char *)f->x[11];           /* a real kernel would write it; we only remember it */
        f->x[10] = f->x[12];                         /* the result, in a0 */
        f->pc += 4;                                  /* continue after the ecall */
    } else if (cause == 8 && f->x[17] == 93) {       /* a7 = 93: exit */
        SET(mstatus, 0x1800);                        /* return to machine mode instead */
        f->pc = (uint32_t)leave_user;
    } else {
        f->pc += 4;                                  /* for this demonstration: skip the instruction */
    }
}
```

The program must point the hardware to this code once, at the start:

```text
    la   t0, handler_stack_end
    csrw mscratch, t0
    la   t0, trap_entry
    csrw mtvec, t0             # must be a multiple of 4
```

### One door or many

The two lowest bits of `mtvec` choose how the hardware jumps. In mode 0, *direct*, every trap leads to the same address, and software looks at `mcause`. In mode 1, *vectored*, interrupt number *n* leads to the address plus 4*n*. There stands a table of `j` instructions, one for each kind. That saves a few instructions for each interrupt. Exceptions still go to the first entry. Linux uses the direct mode.

### Traps inside a trap

What if the handler itself causes an exception? If that happens early, `mepc` and `mcause` are overwritten before they were saved, and the way back is lost. So the first instructions must be simple and correct. Most kernels check at the very start whether the trap came from user mode or from the kernel itself. In the second case, `sp` is already good, and exchanging it would destroy it. Linux keeps 0 in its scratch register while the kernel runs, and tests for that.

For errors in the critical phase, there is a newer extension, Smdbltrp. A second trap at this point is no longer silent. The processor reports it as a *double trap*, or stops.

A handler can also allow interrupts while it runs, so that a more urgent one does not have to wait. Our entry code is too simple for such **nested** interrupts. While `handle` runs, `mscratch` still holds the stack pointer of the interrupted program. The first line of the entry would exchange the two again, and the second frame would land on the stack of that program, which the handler must not trust. Three things are needed. The handler first saves `mepc`, `mstatus`, and what it needs from `mcause` and `mtval`. The entry code tests whether the trap came from the handler itself, and if so, continues on the current `sp`. And the stack must be large enough for all levels.

### Attacks on the handler

The handler is the border between a program that nobody trusts and the kernel that may do everything. So look at the entry code with the eyes of an attacker. They control all 31 registers and the `pc`.

- They set `sp` to an address inside the kernel, and execute `ecall`. A handler that stores registers at the user's `sp` would write there for them. `mscratch` prevents this.
- They look at their registers after the trap. If the handler forgets to restore one, they see a number from the kernel, perhaps an address or a part of a key.
- They put strange values into `a7`. If the kernel uses it as an index into a table of functions without a test, they choose where the kernel jumps.

### Other processors

**Table 12.4** The same mechanism in three families.

| | RISC-V | Arm Cortex-M (controllers) | x86-64 |
|---|---|---|---|
| hardware saves | `pc`, mode, and reason, in CSRs | 8 registers, on the stack | 5 words, on the kernel's stack |
| handlers | one address, or a table of jumps | a table of addresses | a table of 256 entries |
| handler's stack | software, with `mscratch` | a second `sp` in the hardware | its address is in a table in memory |
| system call | `ecall` | `svc` | `syscall`, a faster way than other traps |

On a Cortex-M4, the hardware saves exactly the caller-saved registers. So a handler can be an ordinary C function, and it starts 12 cycles after the event. RISC-V gives the hardware as little work as possible, and lets software decide what to save. A handler in assembly that needs only two registers can be faster than any fixed scheme. One that calls C must save 16 registers itself.

### Check yourself

1. Why does the entry code save `mepc`, though the hardware has already saved the `pc` there?
2. Why must `sp` be loaded last?

<details><summary>Answers</summary>

1. A second trap would overwrite `mepc`. And in the frame, the C code can change it.
2. All other loads use `sp` as their address.

</details>

## 12.5 System calls

In U mode a program cannot access devices or the memory of others. It asks the kernel. By agreement, the number of the service goes into `a7` and the arguments into `a0` to `a5`. Then `ecall` causes a trap, and the result comes back in `a0`. This is how `write` can look on RISC-V. The `__asm__` lines tell GCC to put the variables into `a0`, `a1`, `a2`, and `a7`, and to run `ecall`. You do not have to write this yourself.

```c
static int user_write(int fd, const char *s, int n) {
    register int a0 __asm__("a0") = fd;
    register const char *a1 __asm__("a1") = s;
    register int a2 __asm__("a2") = n, a7 __asm__("a7") = 64;
    __asm__ volatile("ecall" : "+r"(a0) : "r"(a1), "r"(a2), "r"(a7) : "memory");
    return a0;
}
```

The numbers 64 for `write` and 93 for `exit` are those of Linux. Our demonstration runs a small program in U mode that uses this function, and then tries to read `mstatus`:

```text
write(1, "hello from user mode", 20) returned 20
csrr t0,mstatus in user mode: mcause 2

```

How did the program get into U mode? There is no special instruction for it. The kernel pretends that a trap came from there. It writes 0 into MPP and the start address of the program into `mepc`, loads the program's `sp`, and executes `mret`. One step is needed before. On a processor with PMP, U mode may use no memory until machine mode allows it. Our demonstration opens all of the memory. A real system opens only what belongs to the program.

The system call was served. The attempt to read a machine register ended in the handler with cause 2, an illegal instruction. That is protection at work. Figure 12.4 follows the program from beginning to end.

<figure>
<img src="../figures/fig12-4.svg" width="680" alt="Time runs down. The program in U mode sets a7 to 64 and a2 to 20 and runs ecall. The handler in M mode sees cause 8, does the work, writes 20 into the saved a0, adds 4 to the saved pc and runs mret. The program goes on with a0 = 20. Then it runs csrr t0,mstatus, which is not allowed. The handler sees cause 2, adds 4 and returns. With a7 = 93 and ecall, the program ends.">
<figcaption><b>Figure 12.4</b> Three traps of one small program. All three enter the handler at the address in <code>mtvec</code>.</figcaption>
</figure>

A system call costs much more than a function call: the trap, 32 stores and as many loads, the decision in the handler, and `mret`. That is why `printf` first collects its output in a buffer, and calls `write` only from time to time.

The kernel must also distrust the arguments. An address in `a1` may point into the kernel's own memory. A real `write` checks that the program is allowed to read there, before it touches a single byte.

A handler can go further. It can *do* what an illegal instruction was meant to do, write the result into the frame, and step over it. The program never learns that the processor lacked the instruction. This is called **trap and emulate**. Processors without a floating-point unit can run programs that use one, slowly.

How slowly? We gave our machine a custom instruction that counts the 1 bits of a number, and measured with `0xF0F0`, which has eight of them. The loop in C runs once for each 1.

**Table 12.5** One bit count, in three ways.

| way | instructions |
|---|---|
| the instruction `cpop`, if the processor has it | 1 |
| a loop in C, called as a function | 37 |
| the unknown instruction, emulated in the trap handler | 131 |
| for comparison: a trap that does nothing | 81 |

If a program often needs the operation, compile it without the instruction. Emulation is for what is rare. Firmware for RISC-V, for example, often emulates loads from misaligned addresses, so that old programs work, and nobody notices as long as they are few. The largest use of the idea is a virtual machine: a guest system runs with fewer rights, and every privileged instruction traps to the real one (Chapter 32).

### Three layers

Larger processors run three layers of software, one in each mode.

<figure>
<img src="../figures/fig12-5.svg" width="620" alt="Three layers. A program in U mode calls the kernel in S mode with ecall. The kernel returns with sret. The kernel calls the firmware in M mode with ecall, which returns with mret. With delegation, traps of the program go directly to the kernel. Without it they go to the firmware.">
<figcaption><b>Figure 12.5</b> Program, kernel, and firmware. Each layer asks the one below with <code>ecall</code>.</figcaption>
</figure>

The kernel works in S mode, with registers of its own: `stvec`, `sepc`, `scause`, `sscratch`, and the return instruction `sret`. They work like those of machine mode. The **firmware** in M mode belongs to the chip or the board. It hides the differences between machines. The kernel asks it, also with `ecall`, for example to start another core or to turn the machine off. This interface is standardized and is called SBI. The usual program that provides it is OpenSBI.

By default, every trap goes to M mode. That would be a detour for a page fault, which the kernel must handle. So the firmware sets bits in `medeleg` and `mideleg`, one for each kind. Traps of these kinds then go directly to S mode. This is called **delegation**. It applies only to traps from S and U mode. A trap in M mode stays there.

Small chips have only M and U mode, or only M. To protect memory without a kernel, they use a short list of regions with rights, **PMP** (physical memory protection), which only M mode can change (Chapter 32).

### Check yourself

1. How does the handler know which system call is wanted?
2. Why can the kernel not simply be a set of functions that programs `call`?

<details><summary>Answers</summary>

1. From `a7`, which it finds in the frame as `f->x[17]`.
2. A `call` does not change the mode. Either the functions could not use the devices, or every program could.

</details>

## 12.6 Timer interrupts

An operating system must get control back even from a program in an endless loop. A timer interrupt guarantees that. On RISC-V, two 64-bit registers that are accessed like memory make up the timer:

- `mtime` counts up at a constant rate, on our simulated machine 10 million times per second (the addresses of the timer are those of QEMU's `virt` machine and differ on other systems);
- `mtimecmp` is the alarm. While `mtime` is greater than or equal to `mtimecmp`, the timer interrupt is waiting.

On many systems, they belong to a small unit called the **CLINT** (core-local interruptor). It also has one register for each core that raises the software interrupt there. One core wakes another by writing 1 into it.

An interrupt that is waiting is not yet taken. Three switches must agree:

<figure>
<img src="../figures/fig12-6.svg" width="620" alt="The hardware compares mtime with mtimecmp and sets bit 7 of mip. The interrupt is taken if bit 7 of mip, bit 7 of mie, and MIE in mstatus are all 1.">
<figcaption><b>Figure 12.6</b> The timer interrupt is taken when all three bits are 1. In U mode, MIE does not matter, so a user program cannot block the timer.</figcaption>
</figure>

The hardware sets bit 7 of `mip`. Software sets bit 7 of `mie` once, to allow this kind of interrupt, and uses MIE in `mstatus` to block all interrupts for a short time. An interrupt that arrives while it is blocked is not lost. It waits. Figure 12.7 shows such a case.

<figure>
<img src="../figures/fig12-7.svg" width="680" alt="Three signals over the time mtime from 700 to 2700. At 1000 the alarm time passes: bit 7 of mip becomes 1, the handler runs at once and sets the next alarm to 2000, and the bit becomes 0. From 1800 to 2300 the program has cleared MIE. At 2000 bit 7 becomes 1 again and stays 1. Only at 2300, when MIE is 1 again, the handler runs.">
<figcaption><b>Figure 12.7</b> Two alarms. The first is served at once. The second comes in a critical section and waits until MIE is 1 again. The length of the handler is an assumption.</figcaption>
</figure>

The handler counts the tick, or switches to another program, and sets the next alarm. It has to do that. Otherwise `mtime` is still past the alarm, and the interrupt returns as soon as `mret` has run. Software cannot clear bit 7 of `mip` directly. It goes away when its cause does. On some processors, this takes a moment, and after a very short handler the same interrupt can come a second time. A careful handler compares `mtime` with `mtimecmp` first, and counts a tick only if the time has really come.

```c
#define MTIMECMP ((volatile uint32_t *)0x02004000)   /* two words, low one first */
#define MTIME    ((volatile uint32_t *)0x0200bff8)

uint64_t time_now(void) {
    uint32_t high, low;
    do { high = MTIME[1]; low = MTIME[0]; } while (high != MTIME[1]);
    return (uint64_t)high << 32 | low;
}
void set_alarm(uint64_t when) {
    MTIMECMP[1] = 0xffffffff;                        /* no alarm while the two halves do not match */
    MTIMECMP[0] = (uint32_t)when;
    MTIMECMP[1] = (uint32_t)(when >> 32);
}
```

Both functions deal with the same problem: RV32 can access only half of a 64-bit register at a time. Suppose `mtime` is `0x00000001ffffffff`. The program reads the high half, 1. Then the clock advances to `0x0000000200000000`, and the program reads the low half, 0. Together that is `0x0000000100000000`, about 4 billion too small. The loop in `time_now` reads the high half again, and repeats if it has changed. `set_alarm` first sets the high half to the largest value, so that no wrong alarm can occur between its stores. The counter `mcycle` needs the same loop.

### Several interrupts at once

There are three kinds of interrupts for machine mode, each with its bit in `mie` and `mip`: *software* (bit 3), which one core uses to wake another; *timer* (bit 7); and *external* (bit 11). If several are waiting, the hardware takes external first, then software, then timer. But a handler that is already running is not interrupted by a higher one, because MIE is 0. Priority decides only who is next.

All devices share the one external bit. In front of it sits an **interrupt controller**, on many RISC-V systems the PLIC. It has an input for each device, a priority for each input, and a rule which core receives it. The handler reads a register of the PLIC to learn which device is calling ("claim"), serves it, and writes the number back when it is done ("complete"). Chapter 33 programs one.

How long can a device have to wait? Add up: the longest time that software keeps interrupts blocked, all handlers that come first, and the entry code. The first part is usually the largest, and it depends on the worst piece of code in the whole system. That is why makers of cars and motors ask for it, and why the Linux kernel has been rebuilt over about twenty years so that it can be interrupted almost everywhere ("PREEMPT_RT", part of the standard kernel since version 6.12 of 2024).

### Sleep

An idle processor does not have to run in circles while it waits. The instruction `wfi` ("wait for interrupt") allows it to sleep until an interrupt is waiting. Using it correctly is harder than it looks:

```text
wait: lw   t0,0(a0)      # has the handler set the flag?
      bnez t0,done
      wfi                # no: sleep
      j    wait
```

If the interrupt comes after the `lw` and before the `wfi`, the handler sets the flag, but the program does not look again. It goes to sleep, and if no other interrupt follows, it sleeps forever. This is a *lost wake-up*, and the same bug exists with threads (Chapter 41).

The designers of RISC-V left a way out. `wfi` ends when an interrupt is *waiting* and its bit in `mie` is 1, even if MIE is 0. So clear MIE before you look at the flag. An interrupt in the dangerous moment is not taken, but remains waiting, and `wfi` ends at once. Then set MIE, and the handler runs. Go back and look at the flag again in any case, because a processor may end `wfi` early, or treat it as an instruction that does nothing. Figure 12.8 compares the two orders.

<figure>
<img src="../figures/fig12-8.svg" width="680" alt="Two orders of events. Above, MIE stays 1: lw reads the flag as 0. The interrupt comes, and the handler sets the flag to 1. Then wfi begins, nothing is waiting, and the program sleeps, perhaps forever. Below, MIE is cleared before the lw: the interrupt comes at the same moment but waits. wfi ends at once. Then MIE is set, the handler runs, and the program reads the flag again: 1.">
<figcaption><b>Figure 12.8</b> The same interrupt at the same moment. Above, it is served too early, and <code>wfi</code> knows nothing about it. Below, it is still waiting when <code>wfi</code> begins.</figcaption>
</figure>

Sleep is also the reason why the timer should not tick without need. Linux used to interrupt every core 100 to 1000 times per second. Today, it stops the tick on an idle core and sets the alarm to the next real event. A phone in a pocket depends on this.

### Check yourself

1. MIE is 0, bit 7 of `mie` is 1, and the alarm time passes. What happens, and what happens when the program sets MIE later?
2. A handler sets the next alarm to `mtime + 1000`, another one to `mtimecmp + 1000`. Which keeps better time over an hour?

<details><summary>Answers</summary>

1. Bit 7 of `mip` becomes 1, but no trap occurs. As soon as MIE is 1, the interrupt is taken.
2. The second. In the first, the delay before the handler runs is added to each period.

</details>

## 12.7 Data shared with a handler

An interrupt can come between any two instructions. That creates a kind of bug that no test finds reliably. Take a counter that both the program and the handler increase:

```c
shared++;
```

It is one line of C, but three instructions on RISC-V (Section 8.5).

**Table 12.6** How an addition is lost. The interrupt comes after the load.

| program | handler | `t0` in the program | `shared` in memory |
|---|---|---|---|
| `lw t0,0(a0)` | | 5 | 5 |
| | adds 1 | 5 | 6 |
| `addi t0,t0,1` | | 6 | 6 |
| `sw t0,0(a0)` | | 6 | 6 |

Two additions, but the counter went up by only one. This is a **race condition**: the result depends on the exact moment of the interrupt. Our demonstration lets the program and 3000 ticks of the timer add to one counter. It runs on a simulated RV32 machine (QEMU) in a mode that checks for interrupts after every instruction:

```text
shared++ in both:            999 of 3000 additions of the handler lost
interrupts off during it:    0 of 3000 lost

```

About a third of the handler's additions disappeared. The exact number changes from run to run.

Two rules prevent such bugs.

**Rule 1: declare shared variables `volatile`.** The compiler sees no connection between the program and the handler. In `while (ticks == 0) { }`, it may load `ticks` once and then loop forever. `volatile` makes it access memory every time.

This has a limit. The compiler keeps the order of `volatile` accesses among themselves, but it may move ordinary accesses across them. If a handler fills an ordinary array and then sets a `volatile` flag, the compiler may set the flag first. So declare the array `volatile` too, or write `atomic_signal_fence(memory_order_seq_cst);` from `<stdatomic.h>` between the two steps. It costs no instruction, but the compiler must not move memory accesses across it.

**Rule 2: make the critical steps indivisible.** `volatile` does *not* repair `shared++`. It guarantees the load and the store, but not that nothing comes between them. The simple remedy is to block interrupts for these few instructions:

```c
uint32_t old = READ(mstatus);        // remember whether interrupts were allowed
CLEAR(mstatus, MIE_BIT);
shared++;
if (old & MIE_BIT) SET(mstatus, MIE_BIT);
```

Code that must not be interrupted in this way is a **critical section**. Restore the old state instead of simply switching interrupts on, because the caller may have switched them off for a reason. And keep it short, since all interrupts have to wait.

The same thought applies to functions. If an interrupt arrives while `malloc` is changing its lists, and the handler calls `malloc` too, the lists are destroyed. A handler may only call functions that were written for this. Most handlers do very little: they store the data, set a flag, and let the program do the rest.

### A queue without blocking

The best critical section is none. A handler that receives characters, and a program that reads them, can share a **ring buffer**: an array of, say, 8 places and two counters. `tail` counts how many items were ever put in, `head` how many were ever taken out. Item number *n* is in place *n* modulo 8. The buffer is empty if the counters are equal, and full if they differ by 8.

The trick is who writes what. Only the handler writes `tail`, and only the program writes `head`. Each may read the other's counter at any time. If it has just changed, the reader sees an old value, and the old value is safe: at worst, the buffer seems a little fuller to one side, or emptier to the other, than it is. No addition can get lost, because no counter has two writers. Figure 12.9 shows a moment in the life of such a buffer.

<figure>
<img src="../figures/fig12-9.svg" width="680" alt="A ring buffer with 8 places, numbered 0 to 7. head is 13 and tail is 18, so 5 items are inside: item 13 in place 5, item 14 in place 6, item 15 in place 7, item 16 in place 0, item 17 in place 1. The program takes item 13 from place 5 next. The handler puts item 18 into place 2 next.">
<figcaption><b>Figure 12.9</b> A ring buffer after 18 items were put in and 13 were taken out.</figcaption>
</figure>

One order is important. The program must first read the item and then increase `head`. In the opposite order, the interrupt could come between the two, and the handler would put a new item into the place before the old one was read. In the handler, the order does not matter on one core, because the program cannot come between its steps. Store the item first anyway. As soon as the two sides run on two cores, both orders matter, and you need more than C's order of lines to guarantee them (Chapter 43). You will write this queue in the lab. The same structure, in larger form, connects network cards, disks, and graphics processors to their drivers.

### Signals

Ordinary programs on Linux or macOS know the same problem under another name. A **signal** interrupts a program between two instructions and calls a function in it, for example when the user presses Ctrl-C. Everything in this section applies. The C standard allows a signal handler very little: in essence, to write a variable of type `volatile sig_atomic_t`, or a lock-free atomic one. Even `printf` is forbidden there, for the same reason as `malloc` above.

### Several cores

Blocking interrupts works on one core. With several cores, another core can still come between, and you need the atomic instructions of Chapter 41. If ordinary variables are used between `CLEAR` and `SET`, put the fence of Rule 1 at both ends.

### Check yourself

1. The program reads a 64-bit time that the handler updates. Is `volatile uint64_t` enough on RV32? And on RV64?
2. Why does the handler itself not need to block interrupts for its own `shared++`?

<details><summary>Answers</summary>

1. On RV32 it is not. The value is read with two loads, and an interrupt between them gives a mixture of old and new. On RV64 one load reads all of it.
2. The hardware cleared MIE on entry, so the handler cannot be interrupted.

</details>

## 12.8 The cost of traps

We measured system calls on the Mac, with a small program.

**Table 12.7** Time on an M3 Max under macOS.

| operation | time |
|---|---|
| a function call | 1.4 ns |
| `getppid`, a service that does almost nothing | 68 ns |
| `write` of 1 byte to the empty device `/dev/null` | 550 ns |
| `write` of 4096 bytes to the same | 550 ns |
| `clock_gettime`, reading the time | 14 ns |

The trap itself is not the most expensive part. The path through the kernel is: finding the file, checking rights and addresses. The size of the data does not matter here, because `/dev/null` throws the data away. A real file must copy it, so a large `write` takes somewhat longer. But the fixed part is paid for each call, and with 4096 calls of one byte you pay it 4096 times. This is the first rule: **cross the border rarely, and carry much each time.** It is why `printf` has a buffer.

The last row shows a second way: do not cross at all. The kernel keeps the numbers for the clock in a page of memory that every program may read. Reading the time is then a function call without a trap. Linux has the same and calls it vDSO.

### The hidden part

In 2010, Livio Soares and Michael Stumm measured what happens *after* a system call. On their Intel processor, entering and leaving the kernel took only 150 cycles. But when a program returned from the call `pwrite`, it ran more slowly for up to 14,000 cycles. The kernel had filled the caches and tables of the processor with its own data, and the program had to load its own again. This was one program on one processor, chosen as an example. Still, the lesson has held: a benchmark that measures only the call misses a part of the price.

Their proposal was to do without the trap. The program writes its requests into shared memory, and kernel threads work on many of them together, on the same core or on another. The web server Apache served up to 86% more requests on one core, and up to 116% more on several. The idea returned in Linux in 2019 as `io_uring`: two ring buffers, one for requests and one for answers.

Security has made the border more expensive. The attack Meltdown (Chapter 38) forced kernels on many processors, from 2018 on, to change the page tables at every entry and exit. Brendan Gregg, then at Netflix, estimated the cost: less than 0.5% for a server with 10,000 system calls per second on each core, about 2% at 50,000, and more beyond that. The number of calls is the first factor, but not the only one. A program that often switches threads, or uses much memory at the same time, pays more.

### Too many interrupts

Interrupts are good if events are rare. What if they are not? In 1996, Jeffrey Mogul and K. K. Ramakrishnan sent more and more packets through a computer that worked as a router and filter. It forwarded about 2000 packets per second. When more arrived, it forwarded *fewer*. At 6000 per second, it forwarded none at all. Every packet caused an interrupt, and the interrupts took all the time. No packet was ever finished. They called this state **receive livelock**. Figure 12.10 shows the shape.

<figure>
<img src="../figures/fig12-10.svg" width="620" alt="Packets forwarded per second over packets that arrive per second. Up to about 2000, every packet is forwarded. Above that, the line falls, and at 6000 arriving packets none is forwarded. A dashed line stays at 2000: the wish.">
<figcaption><b>Figure 12.10</b> Receive livelock. The two marked points are from the text. The line between them is simplified.</figcaption>
</figure>

The repair is to change the method under load. The first packet causes an interrupt. The handler switches this interrupt off and wakes a thread, which then looks for packets by itself, a limited number in each round, until there are none. Only then does it switch the interrupt on again. Looking for events in a loop is called **polling**. So a quiet system reacts at once, and a busy one wastes nothing. Linux has worked like this since 2003 or so ("NAPI"). Network cards help: they collect several packets before they interrupt.

At the extreme, a program never uses interrupts. A connection of 10 Gbit/s can deliver a small packet every 67 ns, which is about the time of the smallest system call in Table 12.7. Programs for such rates give whole cores to polling and speak to the network card directly, without the kernel. The open-source library DPDK, begun at Intel, does this. The price is a core that runs at full power even if nothing arrives.

### Check yourself

1. A program writes a log with 200,000 lines per second, and calls `write` for each. What part of a core does this take, with the numbers of Table 12.7? What changes if it collects 100 lines first?
2. Why does polling without interrupts make no sense for a keyboard?

<details><summary>Answers</summary>

1. 200,000 × 550 ns = 0.11 s in each second, 11% of a core. With 100 lines per call, it is about 0.1%. But if the program crashes, up to 100 lines are lost, and they are the most interesting ones.
2. A key comes a few times per second. The core would look millions of times in vain, and could not sleep. An interrupt costs a microsecond per key, which is nothing.

</details>

## Summary

- Traps cover system calls, exceptions, and interrupts. All lead to the address in `mtvec`.
- The hardware saves only the `pc`, the reason, the mode, and MIE. Software must save all the registers it uses, and that includes finding a safe stack with `mscratch`.
- After an `ecall`, the handler adds 4 to `mepc`. After an interrupt, or a repaired exception, it does not.
- U mode cannot use the machine CSRs or devices. It asks with `ecall`, the number in `a7`, and the result comes back in `a0`.
- A timer interrupt is taken if it is waiting in `mip`, allowed in `mie`, and MIE is 1 or the processor is in U mode. The handler must set the next alarm.
- Kernel and firmware use the same mechanism in two layers. Delegation sends a trap directly to the kernel.
- The trap is cheap compared with what follows: the work in the kernel, and the caches that must be filled again. Cross the border rarely. Under heavy load, poll.
- Data shared with a handler must be `volatile`, and updates of it must not be interrupted. A ring buffer with one writer for each counter needs no blocking.

This chapter leaves out S mode in detail (Chapters 31 and 32), interrupts that cannot be blocked, the registers that name the maker of a processor, and the newer controllers for interrupts, AIA and CLIC.

## Lab 12: A trap handler with system calls and a timer

**Goal.** Write a complete trap handler. **Time:** about 180 minutes, or two evenings. **Files:** [lab-12.zip](https://leorium.com/arch/downloads/lab-12.zip). Unpack it, and open a terminal in its folder.

```bash
sh run.sh
```

The machine is simulated in a way that lets interrupts arrive between any two instructions, so races show up quickly. The code runs in M mode. The file `lab.h` contains the frame, macros for the CSRs, and the timer functions. At the start, 1 of 23 checks passes: the given `trap_entry` steps over the instruction and changes no register.

**Part 1. Predictions (10 minutes).** Fill in `predict.h`.

**Part 2. Entry and exit (45 minutes).** Replace the code in `trap.S`. The frame must have the layout of `struct frame`. The test gives every register a different value, causes a trap, and looks for changes. *Hint:* the assembler can repeat a line for you. Between `.irp n, 3,4,5` and `.endr`, it writes the line `sw x\n, 4*\n(sp)` once for each number.

**Part 3. Exceptions (45 minutes).** Complete `handle` in `lab.c`: system calls from M mode with cause 11, and a custom instruction `popcount rd, rs1` in the R format of Chapter 10. The processor does not know it. Your handler decodes it from `mtval` and does the work. *Hint:* remember that `rs1` can be `x0`.

**Part 4. The timer (50 minutes).** Add the timer to `handle`, and write `start_timer` and `take_ticks`. The last test compares your count with the number of alarms.

**Part 5. A queue (30 minutes).** Write `put` and `get` for the ring buffer of Section 12.7, without blocking interrupts. The counters may run past $2^{32}$ and start again at 0. Then call `on_tick()` for each timer interrupt. This function is in the test. It puts three numbers into a queue at every tick, while the main program takes them out. *Be careful:* no test can tell you reliably whether `get` does its two steps in the right order. The dangerous moment is one instruction long, and the queue must be full at that time. Use your head.

**Questions to answer afterward.** (a) Your handler does not save `mstatus`. Under which condition would it have to? (b) Remove the protection in `take_ticks`, and describe the exact moment at which a tick is lost. (c) What would the emulated `popcount` do if `rd` were `sp`? Does your entry code allow it? (d) Why must the size of the queue be a power of two, if the counters may wrap around?

<details><summary>Solution and answers (open after trying)</summary>

```c
#define P1 5
#define P2 8
#define P3 0x80000007
#define P4 4
#define P5 0

```

```asm
trap_entry:
    csrrw sp, mscratch, sp      # sp = handler's stack, mscratch = the old sp
    addi  sp, sp, -144
    sw    x1, 4(sp)
    .irp n, 3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20,21,22,23,24,25,26,27,28,29,30,31
    sw    x\n, 4*\n(sp)         # the assembler repeats this line for each n
    .endr
    csrr  t0, mscratch
    sw    t0, 8(sp)             # the old sp is x2
    csrr  t0, mepc
    sw    t0, 128(sp)
    mv    a0, sp
    call  handle
    lw    t0, 128(sp)
    csrw  mepc, t0              # handle may have changed f->pc
    addi  t0, sp, 144
    csrw  mscratch, t0          # ready for the next trap
    lw    x1, 4(sp)
    .irp n, 3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20,21,22,23,24,25,26,27,28,29,30,31
    lw    x\n, 4*\n(sp)
    .endr
    lw    sp, 8(sp)             # last, because all other loads need sp
    mret
```

```c
static volatile uint32_t ticks;

static uint32_t popcount(uint32_t x) { uint32_t n = 0; for (; x != 0; x &= x - 1) n++; return n; }

void handle(struct frame *f) {
    uint32_t cause = READ(mcause);
    if (cause == 0x80000007) {
        ticks++;
        set_alarm(alarm() + PERIOD);             /* not time_now(): then delays would add up */
        on_tick();
        return;
    }
    if (cause == 11) {
        f->x[10] = f->x[17] == 64 ? console_write((const char *)f->x[11], f->x[12]) : (uint32_t)-38;
        f->pc += 4;
        return;
    }
    if (cause == 2) {
        uint32_t w = READ(mtval), rd = w >> 7 & 31, rs1 = w >> 15 & 31;
        if ((w & 0xfe00707f) == 0x0000000b) {    /* opcode, funct3 and funct7 */
            f->x[0] = 0;                         /* so that rs1 = x0 reads 0 */
            f->x[rd] = popcount(f->x[rs1]);      /* rd = x0 is harmless: x[0] is never loaded */
            f->pc += 4;
            return;
        }
    }
    fatal(f, cause);
}

void start_timer(void) {
    set_alarm(time_now() + PERIOD);
    SET(mie, MTIE_BIT);
    SET(mstatus, MIE_BIT);
}

uint32_t take_ticks(void) {
    uint32_t old = READ(mstatus);
    CLEAR(mstatus, MIE_BIT);
    uint32_t n = ticks;
    ticks = 0;
    if (old & MIE_BIT) SET(mstatus, MIE_BIT);    /* leave it as it was */
    return n;
}

int put(struct queue *q, uint32_t v) {
    uint32_t t = q->tail;
    if (t - q->head == 8) return 0;
    q->item[t % 8] = v;                          /* first the item, */
    q->tail = t + 1;                             /* then the counter */
    return 1;
}
int get(struct queue *q, uint32_t *v) {
    uint32_t h = q->head;
    if (q->tail == h) return 0;
    *v = q->item[h % 8];                         /* first take the item, */
    q->head = h + 1;                             /* then give the place back */
    return 1;
}
```

(a) If another trap could come while it runs, for example because it allows interrupts. Each trap overwrites MPIE and MPP. It would also need entry code that does not start at the end of the stack again. (b) The interrupt comes after the load of `ticks` and before the store of 0. The new tick is counted in memory and then overwritten. (c) It would change the program's stack pointer, as the instruction demands. The entry code loads `sp` from the frame, so it works. (d) After the counter 4,294,967,295 comes 0. With 8 places, these are places 7 and 0, neighbors, as they should be. With 10 places, they would be places 5 and 0, and items would be overwritten.

</details>

## Quiz 12

Allow 60 minutes, on paper, without a computer. Questions 9 to 12 are of the kind that a graduate course asks.

1. For each event, say whether the handler must change `mepc`: (a) `ecall`, (b) a timer interrupt, (c) an illegal instruction that the handler emulates, (d) a load from a page that the kernel has just brought into memory.

2. MIE is 1 and the processor is in U mode when a trap occurs. Give MIE, MPIE, and MPP inside the handler, and again after `mret`.

3. Decode these pairs: (a) `mcause` = 5, `mtval` = 0. (b) `mcause` = `0x80000007`. (c) `mcause` = 2, `mtval` = `0x02a5d533`, on a processor without the M extension.

4. Find the two errors in this entry code.

    ```text
    trap_entry:
        addi  sp, sp, -144
        csrr  t0, mepc
        sw    t0, 128(sp)
        sw    x1, 4(sp)
        sw    x5, 20(sp)
        ...
    ```

5. A student's timer handler counts the tick and returns without setting a new alarm. What does the main program experience?

6. The handler sets `done = 1`. The program waits with `while (!done) { }`, compiled with `-O2`, and never continues. Why, and what is the repair?

7. A program needs the 64-bit cycle count on RV32. Write the loop in assembly with `csrr`, `mcycle`, and `mcycleh`.

8. A program puts items into a buffer and does `count = count + 1`. The handler takes items out and does `count = count - 1`. Show an order of events after which `count` is wrong, and say by how much.

9. A serial line delivers a byte every 87 µs. The device has room for one byte. The longest critical section in the program takes 60 µs. Two other devices have a higher priority in the interrupt controller. Their handlers take 20 µs and 15 µs. Can a byte be lost? Name three different repairs.

10. A colleague repairs the lost wake-up of Section 12.6 like this. Is it correct? What is the longest time that the program can sleep too long?

    ```text
    wait: lw    t0,0(a0)
          bnez  t0,done
          csrci mstatus,8
          wfi
          csrsi mstatus,8
          j     wait
    ```

11. The kernel's `write` receives an address `p` and a length `n` from the program, both 32 bits and unsigned. User memory ends at `USER_END`. The kernel tests `if (p + n > USER_END) return -14;`. Give values of `p` and `n` that pass the test but read the kernel's memory, and write a correct test. Why is it also dangerous to read a length from user memory twice?

12. A network card receives between 100 and 5,000,000 packets per second. An interrupt costs 1 µs, and handling a packet 0.15 µs. (a) At which rate do interrupts alone take a whole core? (b) What part of a core is needed at 5,000,000 packets with polling? (c) The card can also wait and send one interrupt for up to 32 packets, but at most 50 µs after the first. What does this cost at 1,000 packets per second, and what does it save at 5,000,000?

<details><summary>Answers</summary>

1. (a) Yes, add 4. (b) No. (c) Yes, add 4, because the work is done. (d) No. The load must run again.

2. Inside: MIE = 0, MPIE = 1, MPP = U (0). After `mret`: MIE = 1, MPIE = 1, MPP = U, and the processor is in U mode again.

3. (a) A load from address 0, probably through a null pointer. (b) A timer interrupt. (c) An illegal instruction. Its opcode is `0x33` and its `funct7` is 1, so it belongs to the M extension: `funct3` 5 is `divu`, with `rd` = 10, `rs1` = 11, `rs2` = 10: `divu a0,a1,a0`.

4. It trusts the `sp` of the interrupted program, which can be anything in U mode. And it overwrites `t0` (`x5`) with `mepc` before saving it.

5. The interrupt returns immediately after each `mret`, since `mtime` is still past the alarm. The main program makes almost no progress, or none.

6. The compiler sees that nothing in the loop changes `done`, so it loads it once. Declare it `volatile`.

7.
    ```text
    again:
        csrr a1, mcycleh
        csrr a0, mcycle
        csrr t0, mcycleh
        bne  t0, a1, again
    ```

8. `count` is 5. The program loads 5. The interrupt comes, and the handler stores 4. The program adds 1 to its 5 and stores 6. The right value is 5, so it is 1 too large.

9. Yes. In the worst case the byte waits for the critical section, then for both handlers: 60 + 20 + 15 = 95 µs, more than 87. Repairs: shorten the critical section; give the serial line the highest priority; allow nested interrupts in the slow handlers; or use a device with a longer queue, which almost all have today.

10. No. The program looks at the flag before it clears MIE. If the interrupt comes between `lw` and `csrci`, the handler runs, sets the flag, and nothing is waiting anymore when `wfi` begins. It sleeps until the next interrupt of any kind. With a regular timer tick, that is at most one period, so the bug looks like an occasional delay. Without one, it is forever. The `csrci` must come before the `lw`, and the way to `done` must set MIE again.

11. For example `p = 0xFFFFF000` and `n = 0x2000`. The sum wraps around to `0x1000`, which is small. Correct: `if (n > USER_END || p > USER_END - n)`. Here nothing can wrap. The second danger: another thread of the program can change the length between the first read, which is tested, and the second, which is used. So the kernel copies all arguments once and then uses only its copy.

12. (a) At 1,000,000 per second. Together with the handling, at $1 / 1.15$ million, about 870,000. (b) $5{,}000{,}000 \times 0.15$ µs = 0.75 s in each second, 75% of a core. (c) At 1,000 per second, packets come 1000 µs apart, so each waits the full 50 µs for nothing: the delay grows, and no interrupt is saved. At 5,000,000 per second, 32 packets arrive in 6.4 µs. So there are 156,250 interrupts, 16% of a core, and with the handling 91%. It just works, but polling is still better. This is why cards change the waiting time according to the load.

If you missed question 1, 2, or 3, reread Section 12.3. For 4, reread 12.4; for 5, 7, 9, and 10, 12.6; for 6 and 8, 12.7; for 11, 12.4 and 12.5; and for 12, 12.8.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| trap | 陷阱 | control and status register (CSR) | 控制與狀態暫存器 |
| exception | 例外 | trap handler | 陷阱處理程式 |
| interrupt | 中斷 | trap frame | 陷阱框 |
| system call | 系統呼叫 | race condition | 競爭條件 |
| privilege mode | 特權模式 | critical section | 臨界區段 |
| trap and emulate | 陷入並模擬 | volatile | 易變（關鍵字） |
| precise trap | 精確陷阱 | delegation | 委派 |
| firmware | 韌體 | interrupt controller | 中斷控制器 |
| ring buffer | 環形緩衝區 | polling | 輪詢 |

## References

1. David A. Patterson and John L. Hennessy, *Computer Organization and Design: The Hardware/Software Interface*, RISC-V Edition, 2nd ed., Morgan Kaufmann, 2021. Section 4.10, "Exceptions", pp. 333–339. Exceptions, with the registers of supervisor mode.
2. RISC-V International, *The RISC-V Instruction Set Manual, Volume II: Privileged Architecture*, version 20250508, 2025. Chapter 3, "Machine-Level ISA", pp. 24–71: the machine-mode registers, trap entry, `mret`, the codes of `mcause`, and the timer.
3. RISC-V International, *The RISC-V Instruction Set Manual, Volume I: Unprivileged Architecture*, version 20260120, 2026. Chapter 6, "'Zicsr' Extension for Control and Status Register (CSR) Instructions", pp. 47–50.
4. Jeffrey C. Mogul and K. K. Ramakrishnan, "Eliminating Receive Livelock in an Interrupt-Driven Kernel", *USENIX 1996 Annual Technical Conference*, 1996. A longer version appeared in *ACM Transactions on Computer Systems* 15(3), 1997, pp. 217–252. [doi:10.1145/263326.263335](https://doi.org/10.1145/263326.263335). Worth reading in full, and easy to read. It measured one DEC Alpha workstation on a network of 10 Mbit/s, so take the method from it and not the numbers.
5. Livio Soares and Michael Stumm, "FlexSC: Flexible System Call Scheduling with Exception-Less System Calls", *OSDI 2010*. Worth reading in full, and easy to read. It measured one Intel processor of the Nehalem family, so take the method from it and not the numbers.
6. Brendan Gregg, ["KPTI/KAISER Meltdown Initial Performance Regressions"](https://www.brendangregg.com/blog/2018-02-09/kpti-kaiser-meltdown-performance.html), blog, February 9, 2018. The source of the estimate of the cost of the repair.
