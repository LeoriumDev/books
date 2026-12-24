# Chapter 38. Speculation attacks and secure hardware

For fifty years, architects had one promise to keep: *the result is as if the instructions ran one after the other.* Caches, predictors, and out-of-order execution all kept it. In January 2018, the world learned that the promise was too weak. It speaks about results. It says nothing about time. And time can be measured.

This chapter shows how programs lose secrets without a single wrong instruction, what hardware and software do against it, and which other protections modern processors contain. All attacks here run in a small simulated machine or on our own data. The aim is to be able to judge a defense, and for that, one must know the attack.

By the end of this chapter, you can:

- find the places where a program tells a secret through time or through the cache;
- write code whose trace does not depend on a secret, and check it;
- explain Spectre and Meltdown step by step, and the difference between them;
- compare defenses: fences, masks, separation, new hardware, and their prices;
- say what memory tags and capabilities protect, and what they do not;
- explain on what the trust in a computer finally rests.

You need Chapters 9, 27, 31, 35, and 36.

## 38.1 Secrets and time

### Who attacks whom?

"Is this secure?" has no answer without a second question: against whom? A **threat model** says what is protected, what the attacker can do, and what they cannot. In this chapter, it is mostly this:

- The victim has a secret, such as a key, a password, or the data of another customer.
- The attacker can run a program on the same processor, or send requests. They cannot read the victim's memory. The page tables forbid it, and they work.
- The attacker can measure *time*.

This is the normal situation today. A browser runs code from strangers in every tab, and a cloud runs programs of many customers on one machine.

### A comparison

A server compares a password, or a signature of 32 bytes, with the right one:

```c
int equal(const uint8_t *a, const uint8_t *b, int n) {
    for (int i = 0; i < n; i++) if (a[i] != b[i]) return 0;
    return 1;
}
```

This is correct, and it is a hole. The function stops at the first difference. So the time tells how many bytes at the beginning are right.

<figure>
<img src="../figures/fig38-1.svg" width="680" alt="Time to compare 32 bytes against the number of equal bytes at the beginning. The version that stops at the first difference takes from 1 to 9.4 nanoseconds, on a straight line. The constant version always takes 9.4.">
<figcaption><b>Figure 38.1</b> Comparing 32 bytes on an Apple M3 Max. The program reads only its own memory.</figcaption>
</figure>

Each right byte costs 0.26 ns more. This is not much, but with many repetitions, one can see it. Attacks of this kind have worked even through a network, if the differences were larger.

What is this worth to an attacker? Without the time, they must guess all 32 bytes together: $256^{32}$ possibilities, hopeless. With the time, they try 256 values for the first byte, keep the slowest, go on to the second, and so on. That is at most 32 × 256 = 8,192 values. *The time has cut one impossible task into 32 easy ones.*

Such an unwanted path for information is called a **side channel**. Others are the power consumption, the electromagnetic field, or the noise of a machine. We stay with time.

### The cache as a witness

A second channel is more general. A victim loads from an address that depends on the secret:

```c
y = table[secret];
```

After that, one line of the table is in the cache. Who finds out *which line*, knows something about the secret. With entries of 4 bytes and lines of 64, there are 16 entries per line. So the line tells 4 of the 8 bits of an index from 0 to 255.

How does the attacker see it? There are two basic ways:

- **Flush and reload.** Attacker and victim share memory, for example the code and tables of a library (Section 31.3). The attacker throws the lines out of the cache, lets the victim run, and then loads each line and measures. A fast one was used by the victim.
- **Prime and probe.** Without shared memory, the attacker fills a set of the cache with their own lines. If the victim uses this set, one of them is pushed out. Later, the attacker's own load is slow.

The second way works because different addresses share a set (Section 27.1). The cache keeps the *data* of both apart, but not the *places*. Figure 38.2 shows both ways for the same secret.

<figure>
<img src="../figures/fig38-2.svg" width="680" alt="The victim loads entry 183 of its table, which is in line 11. Flush and reload: first, all 16 lines are out of the cache. The victim brings in line 11. The attacker loads all lines, and line 11 is fast. Prime and probe: first, all 16 sets are full of the attacker's lines. The victim pushes one out of set 11. The attacker loads their own lines again, and set 11 is slow.">
<figcaption><b>Figure 38.2</b> The secret is 183, an index into 256 entries of 4 bytes. Colored: the line of the victim. Gray: the attacker's own lines.</figcaption>
</figure>

Can one measure a single load? On our Mac, the timer advances only every 42 ns. In a test with our own memory, a load that hits took 0 or 42 ns, and two thirds of those to far places took 125 ns or more. But about a quarter of the far loads also showed only 0 or 42 ns. So one measurement is not enough: among 256 lines, about 70 would look like hits by mistake. An attacker repeats the whole attack, and counts which line is fast *every* time. In 2018, browsers made their timers coarser for this reason. It helped only a little: a thread that counts in a loop is a timer, too.

### Check yourself

1. A PIN has 6 digits. How many tries are needed at most, with and without a side channel that tells each digit?
2. A table has 256 entries of 1 byte, and starts at a line boundary. How many bits of the index does the cache tell?
3. Why does it not help to add a random waiting time to `equal`?

<details><summary>Answers</summary>

1. 60 with it, a million without.
2. 4 lines, so 2 bits.
3. The average of many measurements removes the random part. The attacker needs more tries, but the difference is still there.

</details>

## 38.2 Constant-time code

### Three rules

Against these two channels, programmers can defend themselves. Code for cryptography follows three rules:

1. **No branch depends on a secret.**
2. **No address depends on a secret**, neither of a load nor of a store.
3. **No instruction whose time depends on its values gets a secret.** On many processors, this includes division, on some small ones also multiplication.

This is called **constant-time** programming. The name is not quite right. The time may vary, for example with the length of a message, but not with a *secret*.

The comparison then looks like this:

```c
uint32_t d = 0;
for (int i = 0; i < n; i++) d |= a[i] ^ b[i];
return d == 0;
```

It always goes through all bytes, and collects differences. In Figure 38.1, it takes 9.4 ns, whatever the bytes are.

And for the table, one loads *all* entries, and keeps the right one with a mask:

```c
uint32_t v = 0;
for (uint32_t i = 0; i < 256; i++) {
    uint32_t same = -(uint32_t)(i == secret);   // all ones or all zeros
    v |= table[i] & same;
}
```

That is 256 loads instead of one. This is why processors got special instructions for ciphers such as AES. They need no table in memory, so they are fast *and* safe.

### The compiler is not on your side

C knows no secrets. The standard speaks of results, not of time. So the compiler may replace your careful mask with a branch if it thinks that this is faster. In 2024, this was found in the reference code of the new cipher Kyber: certain versions of Clang had turned a constant-time piece into a branch.

Programmers use tricks: assembly, or a "barrier" that hides from the compiler what it could know about a value. In the lab, you will need one. The only certain way is to check the machine code that comes out.

The same happens with *deleting* secrets. A program sets a key to zero with `memset` before it frees the memory. The compiler sees that nobody reads these zeros and removes the call. C23 therefore has a new function, `memset_explicit`, which must really write.

### A contract with the hardware

Rule 3 needs help from below. Which instructions are independent of their values? The manuals did not say, for a long time. Since a faster multiplication for small numbers would be correct, any new chip could bring it.

So there are now contracts. In RISC-V, the extension **Zkt** is a list of instructions. A processor that claims Zkt promises that the time of these does not depend on their values. Additions, logic, shifts, and multiplications are on the list. Divisions, loads, stores, and branches are not. Arm has a similar list, and a bit named DIT that a program turns on for its secret parts. Intel followed with a mode named DOITM.

### When the hardware surprises everyone

The rules must be taken literally. The same *line* is not enough, it must be the same *address*. OpenSSL once loaded from every line of a table, but at a secret place inside each line. In 2016, **CacheBleed** used small differences in time between such places, and got whole RSA keys out of it. Figure 38.3 compares the versions.

<figure>
<img src="../figures/fig38-3.svg" width="680" alt="A table of 64 entries in 4 lines of 16, and the secret index 37, which is place 5 of line 2. The simple lookup touches one entry, so the line shows the secret. The second version touches place 5 in all four lines: the lines look the same for each secret, but the place does not. The third touches all 64 entries and shows nothing.">
<figcaption><b>Figure 38.3</b> What three versions of a lookup touch in a table of 64 entries, if the secret is 37. In the second one, all lines look the same, but the place in the line does not.</figcaption>
</figure>

The rules also assume that a value that is only *data* stays data. In 2024, Boru Chen and others showed that this fails on Apple's M1. Its prefetcher looks at the *contents* of memory. If a loaded value looks like an address, it loads from there in advance, to speed up linked lists. So a value that looks like an address leaves a trace in the cache, although the program never used it as one. A key itself rarely looks like an address. But the attacker can choose the *input* of the calculation, so that a value in the middle of it looks like an address only if a guess about some bits of the key is right. If the prefetcher then loads, the guess was right. Piece by piece, this gives the key. With this attack, **GoFetch**, they got keys out of correct constant-time programs. On the M3, the bit DIT turns off this prefetcher, but on the M1 and M2 it does not.

The lesson goes further than one company. *Each new optimization that depends on values can break an old contract, even one that nobody wrote down.*

### Check yourself

1. Which rule does each line break, if `k` is secret? (a) `if (k & 1) x = x * y;` (b) `t = box[k ^ m];` (c) `r = m % k;`
2. Write `x = k ? a : b` without a branch, for `k` = 0 or 1.
3. A colleague tests a function with a million random keys. The average time is the same for all. Is it safe?

<details><summary>Answers</summary>

1. (a) Rule 1, a branch. (b) Rule 2, an address. (c) Rule 3, a division.
2. `m = -(uint32_t)k; x = (a & m) | (b & ~m);`
3. Not proved. The total time may be equal while the *lines* in the cache differ. Rare keys may behave differently. And another compiler or processor may give another result. Checking the trace of branches and addresses is stronger.

</details>

## 38.3 Spectre

### Code that is right and leaks

Constant-time rules protect programs that handle secrets knowingly. Now look at an ordinary function:

```c
if (i < size)
    y = shared[values[i] * 64];
```

`values` has 16 entries. Behind it in memory is a secret. The value `i` comes from an attacker, and the program checks it. No bad index can pass. Every review would accept this code.

But Chapters 35 and 36 told what the processor does. If `size` is not in the cache, the comparison must wait. The processor does not. It *guesses* that the check succeeds, as so often before, and works on. In 2018, Paul Kocher and others published what follows from that. They called it **Spectre**.

<figure>
<img src="../figures/fig38-4.svg" width="680" alt="Spectre variant 1 in four steps. 1: the attacker calls the function with good indexes, and the predictor learns that the test succeeds. 2: the attacker flushes all 256 lines. 3: a bad index: the guess says yes, the wrong path loads the secret s and then line s of the shared table; registers are repaired, the line stays. 4: the attacker loads each line and measures: only line s is fast.">
<figcaption><b>Figure 38.4</b> Spectre, variant 1. The boxes on the right are lines of the shared table, dark if they are in the cache.</figcaption>
</figure>

1. **Train.** The attacker calls the function with good indexes. The predictor learns: the check succeeds.
2. **Flush.** They throw the lines of `shared` (and `size`) out of the cache.
3. **The bad index.** Say `i` = 20. The guess is "inside". On the wrong path, the processor loads `values[20]`, a byte *s* of the secret, and then line *s* of `shared`. Now the check is finished: wrong guess! All registers are put back. The program goes on and returns nothing wrong.
4. **Measure.** The attacker loads all 256 lines. One is fast: number *s*.

The byte is read. No rule of the instruction set was broken. The program did not make a mistake, and neither did the processor, by the definition of that time.

The two loads belong together. The first gets the secret into a register, where the attacker cannot see it. The second turns it into a *place*, and the place survives. The first part is called access, the second **transmission**. Any effect that is not undone can transmit: the cache, the TLB, the predictor itself, the units that are busy. Figure 38.5 follows one byte on this way.

<figure>
<img src="../figures/fig38-5.svg" width="680" alt="Memory. The array values has the entries 0 to 15, and the secret lies right behind it. With i = 20, the first load reads byte 4 of the secret, for example 83, into a register. The second load reads shared at 83 times 64 = 5,312, which is line 83 of 256. The register is put back, but line 83 stays in the cache.">
<figcaption><b>Figure 38.5</b> The two loads on the wrong path, for <code>i</code> = 20 and a secret byte of 83. The register is put back, the line is not.</figcaption>
</figure>

In our simulated machine, the attack finds all 16 bytes of the secret. This machine is much simpler than a real one: its cache never gets full, and measuring has no noise. In a real attack, these two make up most of the work. The authors read about 10 KB per second on a real laptop of that time.

### Variants

This was variant 1. The others differ in *what is guessed*:

**Table 38.1** What is guessed, and what the attacker gains.

| | the guess | what the attacker does |
|---|---|---|
| variant 1 | direction of a branch | passes a check on the wrong path |
| variant 2 | target of an indirect jump | trains the BTB so that the victim jumps, on the wrong path, to a place of the attacker's choice in the victim's own code |
| return stack | target of a return | the same, with a wrong or empty return stack |
| store bypass | "no older store matters" (Section 36.5) | gets an old value that should have been overwritten |

Variant 2 is the most dangerous for kernels and virtual machines. The attacker does not need a fitting `if` in the victim. Any short piece of code in it that loads twice will do, as with the gadgets in Section 9.8.

### Why it is not a bug

It would be nice to say: "This chip has an error, the next one will not." But Spectre needs only three things: the processor guesses, it executes on the guess, and something remains that can be measured. This holds for every fast processor, from every company. To remove the cause, one must give up speculation, or undo *everything*, or keep secrets away from wrong paths.

### Check yourself

1. Which two loads are needed in variant 1, and what is the job of each?
2. The attacker forgets step 1 and starts with a bad index. What happens?
3. Does it help to clear `y` after the function?

<details><summary>Answers</summary>

1. The first loads the secret byte into a register. The second loads from an address that depends on it, and leaves the trace.
2. It depends on the state of the predictor. If it expects a failed check, the guess is right, and there is no wrong path.
3. No. `y` never got a wrong value. The trace is in the cache.

</details>

## 38.4 Meltdown

### A permission that comes too late

At the same time, another attack became known. Until 2018, most systems had the whole kernel in the address space of each process, protected by a bit in the page table (Section 31.7). A user program that loads from there gets a page fault.

But when? The trap must be precise. So the processor only *notes* the fault, and takes the trap when the load is the oldest instruction (Section 36.4). Many processors, nearly all from Intel since about 2010 among them, did even more: they passed the loaded value on to the following instructions, *although the permission was missing*. After all, these would be thrown away with the trap.

You know what comes. The next instruction uses the value as an address, and leaves a line in the cache. This is **Meltdown**, by Moritz Lipp and others. They read kernel memory with up to 503 KB per second, and through it, nearly all memory of the machine. Figure 38.6 shows it, and also what new chips do differently.

<figure>
<img src="../figures/fig38-6.svg" width="680" alt="Three instructions of the attacker: load a byte s from a kernel page, multiply it by 64, and load that line. In an old chip, the value s is passed on although the permission is missing, and line s comes into the cache before the first load is the oldest instruction and the trap is taken. In a new chip, 0 is passed on, so line 0 is loaded and tells nothing. The trap comes in both.">
<figcaption><b>Figure 38.6</b> Meltdown on an old and on a new chip. The trap comes in both, but the old chip has already passed the value on.</figcaption>
</figure>

The page fault still comes, and it would end the attacking program. So the attacker lets a child process do the load, and measures in the parent. Or they install a handler for the fault. Or they put the load on a wrong path, where the fault never becomes real.

### Two different things

**Table 38.2** Spectre and Meltdown.

| | Spectre | Meltdown |
|---|---|---|
| speculation about | a branch, a target, a store | nothing: the instruction *will* fail |
| who loads the secret? | the *victim*, tricked | the *attacker's* own instruction |
| crossed border | the logic of a program | the permission in the page table |
| cause | speculation itself | a value is passed on without permission |
| repaired in new chips? | only in parts | yes: return 0 instead of the value |

Meltdown *was* a design error, and easy to correct in new hardware. For old processors, the kernel had to leave the address space. When a user program runs, its page table now contains almost nothing of the kernel. The price is an additional change of the page table for each system call (Section 12.8).

In the years after, researchers found many relatives. In all of them, some buffer inside the core passes on a value that does not belong to the reader: the first cache (L1TF, 2018), or buffers for lines under way and for stores (2019). Each cost new microcode and often some percent of speed.

### What the RISC-V manual says

The instruction sets had said nothing about wrong paths. Now they begin to. The RISC-V manual allows an implementation to translate *any* virtual address speculatively, at any time. But this must not cause a trap, and it must not leave a translation in the TLB that an `sfence.vma` has already thrown out. The accessed bit A may be set by speculation. The dirty bit D may not. The manual does not promise that a wrong path leaves no trace in the cache. Regions with devices, where a load has effects, must not be read speculatively at all (Section 33.1).

And one of our earlier choices looks different now. In Section 31.3, address space numbers let the TLB keep the entries of several processes. That is fast, and every such sharing is also a possible channel.

### Check yourself

1. Why does Meltdown not work against another *process*, if its memory is not mapped at all?
2. A processor returns the value 0 for loads without permission, until the trap comes. Does this stop Meltdown? Does it stop Spectre?

<details><summary>Answers</summary>

1. The load needs a translation. Without an entry in the page table, there is no physical address to read from. But on systems whose kernel maps all physical memory, the other process is reachable *through the kernel's* pages.
2. Meltdown, yes: the wrong path gets only 0. Spectre, no: there, the victim loads its own data, with permission.

</details>

## 38.5 Defenses

### Stop

The simplest defense against variant 1 is an instruction that waits until all older branches are decided. x86 has `lfence`, and Arm has `sb`:

```c
if (i < size) { barrier(); y = shared[values[i] * 64]; }
```

It is safe, and it throws away exactly what Chapter 36 has won. We measured, on a MacBook Pro with M3 Max, a loop that adds up entries of a table, with a check for each index:

**Table 38.3** The price of protection on the Mac, per element.

| version | time |
|---|---|
| check only | 0.25 ns |
| check and mask | 0.31 ns |
| check and barrier | 8.14 ns |

The barrier makes it 33 times as slow. So nobody puts one after every branch.

### Mask

The better idea: let the wrong path run, but take away its poison. After the check, the index is calculated once more, *without* a branch:

```c
if (i < size) {
    i &= -(uint32_t)(i < size);      // stays i, or becomes 0
    y = shared[values[i] * 64];
}
```

On the right path, nothing changes. On the wrong path, `i` becomes 0, and only a harmless entry is loaded. The mask is *data*, and must be waited for. A guess for the branch does not help the attacker. The bad index may also be huge. Then the address wraps around and reaches memory *before* the table, so the comparison must be one without a sign. Figure 38.7 compares the three versions.

<figure>
<img src="../figures/fig38-7.svg" width="680" alt="The bad index i = 20 in three versions, while the check waits for size. Check only: values[20] and then line s are loaded before the check is decided. Check and mask: the mask also waits for size, and then i is 0, so only values[0] can be loaded. Check and barrier: nothing starts before the check is decided. The prices per element are 0.25, 0.31, and 8.14 nanoseconds.">
<figcaption><b>Figure 38.7</b> The three versions of Table 38.3 with a bad index. The mask and the barrier both stop the leak, at very different prices.</figcaption>
</figure>

The Linux kernel does this with the macro `array_index_nospec`, at the places that people and tools have found. Its documentation says openly that this may not be all of them.

There are three traps in it. The first: the compiler sees that inside of the `if`, the condition is always true, and removes the whole line! In our lab, exactly this happens, and the test finds it. The second: the compiler may turn the mask into *another branch*. This happened to us as well. In a variant of the solution, GCC replaced `x & -(j < size)` with a jump around the load. And a second branch can be guessed wrong like the first. Our simulated machine did not notice at first, because its wrong paths decided all further branches correctly. A real processor guesses there, too, and now, so does ours. The third: a processor could also *guess* the result of the comparison. Arm recommends an additional instruction (`csdb`) that forbids it. On our Mac, that costs as much as the barrier. And guessing data is no longer only a theory. In 2025, Jason Kim and others showed with **FLOP** that Apple's M3 guesses the *value* of some loads and works on with it. We know of no attack on a mask by this way. But "data is never guessed" is not a law, only a property of a given chip.

### Separate

For a program of a million lines, nobody finds all dangerous places. So one asks a different question: *which secrets are in the same address space as the attacker's code?*

- Browsers have moved each web site into a **process of its own**. Then a page can only read its own secrets. Chrome did this in 2018, and it needed 10 to 13% more memory at that time.
- Amazon states for its cloud that two customers never use the same core at the same time.
- At a change from one program to another, the kernel can clear or separate the predictors. x86 has special commands for it.
- Against variant 2, compilers replaced indirect jumps in kernels by a trick with a return, the **retpoline**. Its guess is meant to lead into an endless loop. In 2022, **Retbleed** showed that some processors also guess *returns* like other indirect jumps, so there the trick fails. Newer processors separate the predicted targets of user and kernel themselves. But in the same year, others showed that the branch *history* was still shared (BHI). So the kernel now clears the history, too, on such processors.

### New hardware

Researchers have proposed more thorough solutions. One, *InvisiSpec* (2018), puts lines from speculative loads into a separate buffer, and into the cache only when the load is certain. Another, *Speculative Taint Tracking* or STT (2019), follows the data: a value loaded on an uncertain path may be used for calculations, but not as an address or for a branch until it is certain. In the simulations of its authors, STT cost 8.5% against Spectre and 14.5% under a stricter promise. As far as we know, no large processor contains the strict version.

The open problem is a *contract*. What may a program assume, and what must the hardware guarantee, so that both can be checked? Without that, each new chip is a new experiment.

### How to judge a defense

A company cannot switch on everything, for the sum of all costs is large. So ask:

1. Does code from strangers run here at all? A computer for simulations with one user may switch off a lot.
2. Which border would be crossed: inside of a process, between processes, from user to kernel, between virtual machines?
3. What does the defense cost with *our* work? A program with many system calls suffers from other defenses than one that only calculates.
4. What remains? Write it down.

### Check yourself

1. The mask turns a bad index into 0. Why is this better than the check alone, although both compare `i` with `size`?
2. Which defense helps against Meltdown: a mask, a separate process for each site, the kernel out of the address space?
3. A server runs only programs of its owner, but it handles requests from the Internet. Is Spectre a danger?

<details><summary>Answers</summary>

1. The check is a branch, and it can be guessed. The mask is a calculation. The load needs its result, so it cannot start with the bad index.
2. The third. The first two concern Spectre, where the victim's own code loads.
3. Less than in a browser or cloud, but not zero. Requests can also train branches and carry bad indexes. In 2018, researchers showed such a leak over a network, but only with 15 to 60 bits per hour. The other holes, such as `equal`, are more urgent.

</details>

## 38.6 Memory errors

### The usual way in

Speculation attacks are famous, and rare. Most real break-ins still use simple errors: a write behind the end of an array, or the use of memory that was already freed. Microsoft and the Chrome project have both reported that about 70% of their serious security errors were of this kind.

Section 9.8 showed what such an error does to the return address, and the defenses: canaries, random addresses, signed addresses, shadow stacks, and landing pads. In the lab, you will build a shadow stack.

<figure>
<img src="../figures/fig38-8.svg" width="680" alt="The stack frame of the function receive. Left: 16 bytes for the copy, 12 other bytes, and the return address. Middle: after a message of 32 bytes, everything including the return address contains the address of open_door. Right: the shadow stack still holds the true return address; the two differ, and the processor stops the program.">
<figcaption><b>Figure 38.8</b> The function <code>receive</code> of the lab. A message that is too long overwrites the return address. The copy in the shadow stack is out of reach.</figcaption>
</figure>

These defenses protect the *flow* of the program. The error itself remains. An attacker can still change a variable such as `is_admin`. So newer hardware tries to catch the bad access itself.

### Memory tags

Each piece of 16 bytes in memory gets a small **tag** of 4 bits, a color. And each pointer carries a color as well, in its upper bits, which are not needed for the address. At each load and store, the hardware compares both. If they differ, the program is stopped.

`malloc` gives each block a random color, different from its neighbors, and `free` changes it. A write behind the end meets a different color. So does an old pointer to memory that was freed, unless the new color happens to be the same: with 16 colors, that is one case in 16, or somewhat more often if some colors are reserved.

Is 15 of 16 enough? For *finding errors*, it is excellent. If a million telephones run an app, an error is seen soon. Against an attacker, it depends on whether they can try again, and whether they can find out the color. In 2024, researchers found out the colors on a telephone with Arm's version, MTE, in less than 4 seconds, by speculation: a wrong color on a wrong path changes the traces in the cache, but does not stop the program. When Apple introduced its version in the iPhone 17 (September 2025), it wrote that the tags must not influence speculation. The two halves of this chapter belong together.

### Capabilities

The University of Cambridge and SRI have gone further with **CHERI**. There, a pointer is no longer a number. It is a **capability**: an address, together with the *bounds* of its memory and the *permissions*, and a hidden bit that says "valid". The hardware checks the bounds at each access. An instruction can make the bounds of a pointer narrower, but never wider. If a program writes to the memory of a capability like to normal data, the valid bit is cleared. Figure 38.9 compares both ideas.

<figure>
<img src="../figures/fig38-9.svg" width="680" alt="A block p of 32 bytes in pieces of 16 bytes. Its two pieces have tag 5, the neighbors 3 and 9. The pointer p carries tag 5. p[0] is allowed; p[32] meets tag 9, and the program is stopped. After free, the two pieces have tag 12, and the old pointer with tag 5 is stopped at p[0]. Below, a capability: valid bit, permissions, bounds 0 to 31, and address. p[32] is outside of the bounds and always stopped.">
<figcaption><b>Figure 38.9</b> A block of 32 bytes with memory tags, and the same block with a capability. The numbers of the tags are examples.</figcaption>
</figure>

So nobody can build a pointer out of a number, and there is no luck involved: *each* access outside of the bounds fails. The price: pointers are twice as large, 128 bits on a 64-bit machine, and a program that keeps many pointers needs more memory and cache. Most C programs need only small changes. Use after free needs additional work, for the hardware does not know that a block was freed.

There are test chips by Arm (Morello, 2022), and for RISC-V, a standard is being made.

**Table 38.4** Four kinds of protection.

| | finds | certain? | price |
|---|---|---|---|
| shadow stack | changed return addresses | yes | very small |
| tags (4 bits) | access outside, use after free | next block: yes; elsewhere: about 15 of 16 | 3% more memory, some time |
| capabilities | access outside | yes | larger pointers, new hardware |
| a safe language | both, in checked code | yes, except in "unsafe" parts | rewriting the program |

(3%: 4 bits for each 128.)

### Check yourself

1. An array of 20 bytes has tags for 16 bytes each. Which write behind its end does the tag not find?
2. An attacker can try as often as they like. The program restarts after each crash with new random colors. How many tries do they need on average to pass a 4-bit tag?
3. Does a capability protect against Spectre?

<details><summary>Answers</summary>

1. Bytes 20 to 31. They lie in the same piece as the last bytes of the array.
2. 16, if all colors are equally likely. So the restart itself must be limited, or reported.
3. Not by itself. If the hardware checks the bounds late and passes the value on, it is like Meltdown. If the check comes *before* the value is used, also on wrong paths, a load outside of the bounds gets nothing, and variant 1 is much harder.

</details>

## 38.7 The root of trust

### Who checks the first program?

A processor starts at a fixed address (Section 15.1). Whoever controls the first program controls everything after it. So the chain must begin with something that nobody can change.

This is a small program in a read-only memory *inside of the chip*, together with a public key (or a fingerprint of one). It loads the next program, checks its signature, and starts it only if the signature is right. This one checks the next, down to the kernel. This is **secure boot**. The unchangeable beginning is the **root of trust**. An error in it cannot be repaired, except with a new chip.

An open design of this kind is **OpenTitan**: a small RISC-V core, with units for ciphers, a guarded memory for keys, and a boot program that everyone can read. Large companies build such chips into their servers and telephones, since they do not want to trust each supplier of a board.

### Randomness and identity

Keys must be random, and a computer that always does the same is bad at that. So chips contain a source of noise, for example ring oscillators whose edges tremble with heat. In RISC-V, a program reads it through the CSR `seed`, 16 bits at a time. The upper two bits say whether they are good, not yet there, or whether the source is broken. The number is erased when it is read, so no two programs get the same. These bits only *start* a generator, which then makes as many as are needed.

Some chips use tiny differences from manufacturing as an identity. A memory cell without power falls to 0 or 1 when it is switched on, and each cell has a preference. This pattern is different in each chip, and nearly the same each time. It is called a **PUF** (*physically unclonable function*). A key can be derived from it, after correcting the few bits that change. It is stored nowhere while the chip is off.

### Not trusting the owner of the machine

In the cloud, your program runs on a machine that belongs to someone else. Their kernel can read all of your memory. So can their **hypervisor**, the program that runs several virtual machines on one computer. Can hardware protect a program from its own operating system?

There are two answers. An **enclave** (Intel SGX, 2015) is a part of a process. Its memory is encrypted, and not even the kernel can read it. It is small, and the program must be divided. A **confidential virtual machine** (AMD SEV, Intel TDX, Arm CCA) is a complete system with its own kernel, protected from the hypervisor. Existing programs run unchanged, but there is far more code to trust.

In both cases, the customer asks: is my program really running there, on a genuine chip? The chip answers with a signature over a fingerprint of the program. This is called **attestation**. Two details make it work. First, the customer sends a fresh random number, and the chip signs it together with the fingerprint. Otherwise, the cloud could send an old answer. Second, the program puts its own public key into the signed text. The customer encrypts their secrets with this key, so only this program can read them. Figure 38.10 shows the messages.

<figure>
<img src="../figures/fig38-10.svg" width="680" alt="Three parties: customer, program in the cloud, and chip. 1: the customer sends a fresh random number. 2: the program gives the number and its own public key to the chip. 3: the chip signs the fingerprint of the program, the number, and the key. The customer checks this. 4: the customer sends the secrets, encrypted with the public key of the program.">
<figcaption><b>Figure 38.10</b> Attestation. The machine in the cloud carries all these messages, but it can neither change the signed statement nor read the secrets.</figcaption>
</figure>

What remains? The processor and its company must be trusted. And the side channels of this chapter are still there. Foreshadow (2018), a relative of Meltdown, read the secrets of SGX enclaves, even the keys for the signatures. The one who controls the kernel is the best attacker that one can imagine: they can stop the victim after each instruction and measure.

The owner can also open the machine. In 2025, researchers put a device for less than 1,000 dollars between the memory and the board (**TEE.fail**). The encryption turns equal data at the same address into equal patterns. From these, they got keys with which Intel's chips sign their statements. Intel and AMD say that such physical attacks are outside of what they promise.

### Check yourself

1. Why must the first boot program be in read-only memory? What is the disadvantage?
2. Two programs read `seed` one after the other. Why must they not get the same 16 bits?
3. An enclave is attacked by the kernel. Which of its secrets are safe, if the program follows the three rules of Section 38.2?

<details><summary>Answers</summary>

1. If it could be changed, an attacker would change it, and all later checks would be worthless. An error in it cannot be corrected either.
2. One would know the start of the other's generator, and so its keys.
3. Those that are only used in constant-time code, as long as the hardware has no error like Meltdown. The kernel sees which pages and lines are used, and when, but they do not depend on the secret.

</details>

## Summary

- A correct program can tell secrets through time and through the cache. A threat model says who could see it.
- Constant-time code has no branches, no addresses, and no variable instructions that depend on a secret. The compiler and the hardware must cooperate.
- Spectre: a victim is led onto a wrong path, loads a secret there, and leaves a trace in the cache. It follows from speculation itself.
- Meltdown: a load without permission passes its value on before the trap. This was an error, and it has been corrected.
- Fences stop speculation at a high price. Masks make the wrong path harmless. Separate processes limit what can be lost.
- Tags find most memory errors, and capabilities find all accesses outside of the bounds.
- Trust begins with a small program and a key in the chip. Enclaves protect against the software of the machine's owner, except for side channels. Against an owner who opens the machine, they protect much less.

This chapter leaves out attacks by power and radiation, on the hardware itself (such as Rowhammer, Chapter 30), and all of cryptography.

## Lab 38. Attack and defense

The files are in [lab-38.zip](https://leorium.com/arch/downloads/lab-38.zip). `machine.h` describes a small machine with a cache, a predictor, and wrong paths. `victims.c` contains functions with holes, compiled for it. `sh run.sh` runs 14 tests. Nothing leaves the simulation.

1. **Predictions.** Answer the five questions in `predict.h`.
2. **Attack.** In `lab.c`, write `spy`, which reads the secret behind the table (Figure 38.4), and `first_byte`, which uses the time of `equal_unsafe`.
3. **Defense.** In `safe.c`, repair the functions: once with a fence, once with a mask, then a constant-time comparison and lookup. The test runs each with many secrets and compares the *complete trace*: each instruction and each address, on right and wrong paths. If two secrets give different traces, the function fails.
4. **A shadow stack.** Write `on_call` and `on_return`. A message that is too long opens a door in the machine. Your stack must stop it.
5. **Numbers.** Write `tries_all` and `tries_each`.

<details><summary>Hints</summary>

- Part 2: train more than once. A counter needs two steps to change its opinion.
- Part 2: for `first_byte`, call each value twice and use the second time. The first call may load lines into the cache.
- Part 3: if your mask has no effect, look at the machine code: `riscv64-unknown-elf-objdump -d build/target.elf`. Is it still there? Then read about `HIDE` in `target.h`.
- Part 3: `-(u32)(a < b)` is all ones or all zeros, without a branch. Use such masks, and no multiplication: our RV32I has none, so the compiler calls a function for it, and that one has branches.

</details>

## Quiz 38

Allow 45 minutes, on paper, without a computer. Questions 9 to 12 are of the kind that a graduate course asks.

1. What belongs to a threat model? Give one for a web browser, in three sentences.
2. A signature has 16 bytes. How many values must an attacker try at most, if the comparison stops at the first wrong byte, and the time can be measured? And if it does not stop?
3. Name the three rules of constant-time code.
4. Explain flush and reload, and prime and probe. When is only the second possible?
5. Which four steps does Spectre variant 1 have?
6. Give two differences between Spectre and Meltdown.
7. Why does a mask protect, while a check does not?
8. What does a 4-bit tag find, and with which probability? What does it certainly not find?
9. Here is a function for a modular power, with a secret exponent *e*. (a) Name every place where it tells something about *e*. (b) Write it so that the trace does not depend on *e*, only on the number of its bits. (c) What does the change cost, for a random *e*?

    ```c
    uint32_t r = 1;
    for (int i = 31; i >= 0; i--) {
        r = mulmod(r, r, n);
        if (e >> i & 1) r = mulmod(r, b, n);
    }
    ```

10. A core puts lines from speculative loads into a separate buffer. When the load is certain, the line moves to the cache; otherwise, it is thrown away. (a) Why does this stop the attack in Figure 38.4? (b) Give two other ways in which a wrong path could still transmit a secret. (c) Another design forbids using a value from an uncertain load as an *address*. Compare the two: what does each protect, and which programs become slow?
11. A company runs a database for many customers. Each customer may send small programs (user-defined functions), which run in the same process as the database, in a safe language with checked bounds. (a) Why is this dangerous since 2018? (b) Compare three measures: masks after each check, a process for each customer, a coarser timer. (c) Which do you choose, and what do you measure first?
12. "Our cloud encrypts the memory of each virtual machine, and the hypervisor cannot read it. So customers need not trust us any more." Discuss this statement. Name at least two things that customers still have to trust, one attack that remains, and what a customer could demand as evidence.

<details><summary>Answers</summary>

1. What is protected, what the attacker can do, and what not. Browser: protected are the data of other sites and of the user. The attacker can run any script in a tab and measure time. They cannot run machine code of their choice or read the memory of other processes directly.
2. 16 × 256 = 4,096. Otherwise $256^{16} = 2^{128}$.
3. No branch, no address, and no instruction with variable time depends on a secret.
4. Flush and reload: throw a shared line out, let the victim run, load it and measure; fast means used. Prime and probe: fill a set with your own lines, let the victim run, load your own again; slow means that the victim used the set. Without shared memory, only the second is possible.
5. Train the predictor, flush the lines, call with a bad index, measure all lines.
6. In Spectre, the victim's own code loads the secret, after a wrong guess. In Meltdown, the attacker's instruction does it, without permission. Spectre follows from speculation; Meltdown was a design error and is corrected in new chips.
7. The check is a branch, and the processor may go on with a guess. The masked index is a value that the load must wait for. On the wrong path, it is 0.
8. Accesses to the next block certainly, if `malloc` gives neighbors different colors. Accesses to distant blocks, or to memory that was freed and used again, with about 15/16. It does not find accesses inside the same 16 bytes or inside the same block, such as from one field of a structure into the next.
9. (a) The branch: whether the second `mulmod` is executed shows in the time, in the instruction lines, and in the predictor. If `mulmod` uses a division, its time may depend on the values, too. (b)

    ```c
    for (int i = 31; i >= 0; i--) {
        r = mulmod(r, r, n);
        uint32_t t = mulmod(r, b, n), m = -(e >> i & 1);
        r = (t & m) | (r & ~m);
    }
    ```

    `mulmod` must be constant-time as well, and the machine code must be checked. (c) Always 64 multiplications instead of 32 + 16 = 48 on average: a third more.
10. (a) The line *s* does not get into the cache on the wrong path, so step 4 finds nothing. (b) For example, the time for which a unit such as the divider or a port is busy, seen by another thread of the same core; the TLB, if it is filled; changes in the predictors by branches on the wrong path; lines pushed out in an outer cache or requests to memory. (c) The first protects only the cache (and what is included in the buffer), against secrets from everywhere, also those that were already in a register. The second stops the use as an address, so all channels that depend on addresses, but it needs similar rules for branches and variable instructions, and it does not cover secrets that were already in registers, unless extended. The first costs additional moves and checks when a load becomes certain, for all programs with many loads. The second delays chains of dependent loads: linked lists, trees, hash tables. Array loops lose little.
11. (a) A function of a customer can contain a checked access that leaks on the wrong path (variant 1). It reads everything in the process: data of other customers and keys. The safe language checks only the right path. (b) Masks: the compiler of the functions inserts them everywhere, at the cost of some percent in loops with arrays, but only variant 1 is covered, and one forgotten place is enough. A process for each customer: the border is the page table, which covers all variants inside a process, but it costs memory, changes between processes, and copying of data. A coarser timer: cheap, but it only makes the attack slower, and other clocks exist. (c) A process for each customer (or a separate machine for the most sensitive), masks as a second line. Measure first: the number of calls per second and the data per call, for that decides the cost of the change between processes. If the calls are many and small, collect them in groups.
12. The statement is too strong. Still to be trusted: the company that made the processor, its keys, and its microcode; the customer's own system and software in the virtual machine; and the service that checks the attestation. The operator still controls when the machine runs, and can stop it at any time, so there is no guarantee of service. Attacks that remain: side channels by the hypervisor, which sees page faults, cache sets, and timing, and errors in the hardware as in Foreshadow. Physical attacks on the memory, as in TEE.fail. Evidence: an attestation signed by the chip, over a fresh random number of the customer, with a fingerprint of the software that was started and the version of the microcode, checked by the customer *before* they send keys. In addition, published firmware and independent examinations.

</details>

If you missed question 1, 2, or 4, read Section 38.1 again. For 3 and 9, read 38.2, for 5 and 7, read 38.3 and 38.5, for 6, read 38.4, for 8, read 38.6, for 10 and 11, read 38.5, and for 12, read 38.7.

## Key terms

| term | 中文 | meaning |
|---|---|---|
| threat model | 威脅模型 | what is protected, and what the attacker can do |
| side channel | 側通道 | unwanted path for information, such as time |
| flush and reload | 清除並重新載入 | attack with shared lines |
| prime and probe | 填滿並探測 | attack with the attacker's own lines in the same set |
| constant-time code | 固定時間程式碼 | code whose trace does not depend on secrets |
| Spectre | 幽靈漏洞 | attack through a victim's wrong path |
| Meltdown | 熔毀漏洞 | attack through values passed on without permission |
| transmission | 傳送 | turning a secret into something that can be measured |
| speculation barrier | 推測執行屏障 | instruction that waits for older branches |
| memory tag | 記憶體標籤 | small color of a piece of memory, compared with that of the pointer |
| capability | 能力（指標） | pointer with bounds and permissions, protected by hardware |
| root of trust | 信任根 | unchangeable beginning of the chain of checks |
| enclave | 安全飛地 | part of a program that the kernel cannot read |
| attestation | 遠端證明 | signed statement of a chip about the program that it runs |

## References

1. Paul Kocher, Jann Horn, Anders Fogh, Daniel Genkin, Daniel Gruss, Werner Haas, and others, "Spectre Attacks: Exploiting Speculative Execution", *IEEE Symposium on Security and Privacy 2019*, pp. 1–19. [doi:10.1109/sp.2019.00002](https://doi.org/10.1109/sp.2019.00002). Published in January 2018. Worth reading in full. It also explains why the authors expect the problem to stay for a long time. The numbers are from processors of 2013 to 2017.
2. Moritz Lipp, Michael Schwarz, Daniel Gruss, Thomas Prescher, Werner Haas, Anders Fogh, and others, "Meltdown: Reading Kernel Memory from User Space", *USENIX Security 2018*, pp. 973–990. Worth reading in full. Read Section 5 for the attack and Section 7 for the defense. Processors made since then are not affected in this form.
3. RISC-V International, *The RISC-V Instruction Set Manual, Volume I: Unprivileged Architecture*, version 20260120, 2026. Section 32.4, "Entropy Source", pp. 437–440; Section 32.5, "Data Independent Execution Latency Subset: Zkt", pp. 440–445; Section 34.1, "Landing Pad (Zicfilp)", pp. 561–565; Section 34.2, "Shadow Stack (Zicfiss)", from p. 565.
4. RISC-V International, *The RISC-V Instruction Set Manual, Volume II: Privileged Architecture*, version 20250508, 2025. Section 12.3.2, "Virtual Address Translation Process", from p. 137. What may be translated speculatively.
5. ISO/IEC 9899:2024, *Programming Languages: C* (C23), cited from the draft N3220. Clause 7.26.6.2, "The memset_explicit function".
6. Boru Chen, Yingchen Wang, Pradyumna Shome, Christopher W. Fletcher, David Kohlbrenner, Riccardo Paccagnella, and others, "GoFetch: Breaking Constant-Time Cryptographic Implementations Using Data Memory-Dependent Prefetchers", *USENIX Security 2024*, pp. 1117–1134.
7. Jo Van Bulck, Marina Minkin, Ofir Weisse, Daniel Genkin, Baris Kasikci, Frank Piessens, and others, "Foreshadow: Extracting the Keys to the Intel SGX Kingdom with Transient Out-of-Order Execution", *USENIX Security 2018*, pp. 991–1008.
8. Michael Schwarz, Martin Schwarzl, Moritz Lipp, Jon Masters, and Daniel Gruss, "NetSpectre: Read Arbitrary Memory over Network", *ESORICS 2019*, pp. 279–299. [doi:10.1007/978-3-030-29959-0_14](https://doi.org/10.1007/978-3-030-29959-0_14).
9. Juhee Kim, Jinbum Park, Sihyeon Roh, Jaeyoung Chung, Youngjoo Lee, Taesoo Kim, and others, "TikTag: Breaking ARM's Memory Tagging Extension with Speculative Execution", *IEEE Symposium on Security and Privacy 2025*, pp. 4063–4081. [doi:10.1109/sp61157.2025.00039](https://doi.org/10.1109/sp61157.2025.00039).
10. Yuval Yarom, Daniel Genkin, and Nadia Heninger, "CacheBleed: A Timing Attack on OpenSSL Constant Time RSA", *CHES 2016*, pp. 346–367. [doi:10.1007/978-3-662-53140-2_17](https://doi.org/10.1007/978-3-662-53140-2_17).
11. Jason Kim, Jalen Chuang, Daniel Genkin, and Yuval Yarom, "FLOP: Breaking the Apple M3 CPU via False Load Output Predictions", *USENIX Security 2025*, pp. 2595–2614.
12. Jiyong Yu, Mengjia Yan, Artem Khyzha, Adam Morrison, Josep Torrellas, and Christopher W. Fletcher, "Speculative Taint Tracking (STT): A Comprehensive Protection for Speculatively Accessed Data", *MICRO 2019*, pp. 954–968. [doi:10.1145/3352460.3358274](https://doi.org/10.1145/3352460.3358274).
13. Robert N. M. Watson, Simon W. Moore, Peter Sewell, and Peter G. Neumann, [*An Introduction to CHERI*](https://www.cl.cam.ac.uk/techreports/UCAM-CL-TR-941.html), Technical Report UCAM-CL-TR-941, University of Cambridge, 2019.
14. Amazon Web Services, [*The Security Design of the AWS Nitro System*](https://docs.aws.amazon.com/whitepapers/latest/security-design-of-aws-nitro-system/security-design-of-aws-nitro-system.html), white paper, 2024.
15. The Linux kernel documentation, ["Spectre Side Channels"](https://docs.kernel.org/admin-guide/hw-vuln/spectre.html).
16. The Linux kernel documentation, ["Hardware vulnerabilities"](https://docs.kernel.org/admin-guide/hw-vuln/index.html).
17. Apple Security Engineering and Architecture, ["Memory Integrity Enforcement: A complete vision for memory safety in Apple devices"](https://security.apple.com/blog/memory-integrity-enforcement/), September 2025.
