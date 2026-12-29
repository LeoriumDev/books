# Chapter 21. Fuzzing

The groups no longer want to type. "I have all our evenings in my phone," says Mei. "Can I not send you the file?" Phones and calendar programs can export their events in a common form, iCalendar [1]. So on August 2, Tomas writes a new command, `slot import ROOM FILE`. He tests it with the files of two programs, in each case with whole days, a series, and a comma in the name. All 17 checks are green. Version 1.3 goes out.

Then he does something that takes ten minutes. He writes a small program that calls the new function with random bytes. It ends in the first run:

```text
$ ./fuzz random 1 1000 phone.ics desk.ics
crash in run 1, crash.txt has 140 bytes
AddressSanitizer: stack-buffer-overflow
WRITE of size 1
    in next_line

```

It is not a rare case. Any text with a line of more than 100 letters is enough. Tomas knew from the standard that a line should have at most 75. He had not thought of a *long* line, so he had not tested one. That is the weakness of all examples: they come from the same head as the code.

Chapter 8 let the machine invent valid cases. In this chapter it invents nonsense, millions of times, and learns from the program itself which nonsense is interesting. That is called **fuzzing**. It has found tens of thousands of faults in programs that everybody uses.

By the end you should be able to:

- write a target that a fuzzer can call, with the right promises in it;
- explain how coverage guides the search, and when this helps and when it does not;
- turn a crash into a small test and a repair;
- say what "a day without a crash" means, and what it does not;
- decide which part of your program should be fuzzed first.

You need contracts and assertions (Chapter 5), sanitizers (Section 3.3), and random tests (Chapter 8).

## 21.1 Random bytes

### A stormy night in 1988

In the fall of 1988, Barton Miller worked at home with a slow telephone line to his university. During a thunderstorm, the noise on the line put wrong letters into his commands. The noise did not surprise him. That programs crashed because of it did [2]. He gave his students an exercise: write a generator of random characters, call it `fuzz`, and send its output into the everyday programs of Unix. Between a quarter and a third of the programs crashed or hung, on each system that they tried [3].

He repeated it over the years. In 2020, with nearly the same simple method, 9 of 74 programs failed on Linux, 12 of 76 on macOS, and 15 of 78 on FreeBSD [3]. The list of programs and the size of the inputs had changed, so the numbers cannot be compared exactly. But the authors' own conclusion is that things have not got better: on Linux it had been 9% in 1995, and on macOS 7% in 2006.

<figure>
<img src="../figures/fig21-1.svg" width="680" alt="Share of programs that crashed or hung. Unix 1990: 25 to 33 percent. Linux 2020: 9 of 74, 12 percent. macOS 2020: 12 of 76, 16 percent. FreeBSD 2020: 15 of 78, 19 percent.">
<figcaption><b>Figure 21.1</b> Programs of the command line that crashed or hung with random input. The method had been public for 30 years when the lower three bars were measured.</figcaption>
</figure>

**Evidence: strong.** Everybody can repeat this, and it has been repeated for 30 years by the same group and by others. Notice how little it says about everyday use, though: people seldom type such input. It says something about *carelessness*, and about what an attacker can find.

### The target

To try it, we need a function between the fuzzer and our code. It is called the **target** (or harness). It gets some bytes, calls the code, and checks promises:

```c
/* What the fuzzer calls: any bytes go into ics_read, and the promises of ics.h are checked. */
#include <assert.h>
#include <stdint.h>
#include <stdlib.h>
#include <string.h>
#include "ics.h"
#include "store.h"
#include "when.h"

int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size);
int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size) {
    struct event e[20] = {0}; int skipped = 0;
    char *text = malloc(size + 1);                      /* exactly as large as needed, so that each step too far is noticed */
    memcpy(text, data, size); text[size] = 0;
    int n = ics_read(text, e, 20, &skipped);
    assert(n >= -1 && n <= 20 && skipped >= 0);
    for (int i = 0; i < n; i++) assert(is_day(e[i].day) && is_time(e[i].from) && is_time(e[i].to) && e[i].from < e[i].to && store_name(e[i].name));
    free(text);
    return 0;
}

```

The name `LLVMFuzzerTestOneInput` is a common agreement. Many fuzzers can call a function with this name. Three things in the target are worth a look.

- **It begins with nothing.** The `= {0}` clears the events. Each call must behave the same for the same bytes. If something remains from the last call, you cannot repeat a crash.
- **The copy has exactly the right size.** With `malloc(size + 1)`, the sanitizer sees each step beyond the end. A large array would hide it.
- **The assertion is the contract.** `ics.h` promises that each event has a real day and a good name. A program that returns February 30 does not crash. The assertion makes it crash.

That is why the contracts of Chapter 5 pay twice. A fuzzer finds what is *visible as a failure*, and nothing else.

### How far do random bytes come?

After the repair of the long line, we send 100,000 more random texts. No crash. Is `ics_read` good now? Look at what the texts have reached. The first line must be `BEGIN:VCALENDAR`, 15 letters. The chance that random bytes give exactly these is 1 in 256¹⁵, which is a number with 37 digits. So 100,000 times we have tested the function that reads a line, and the line `return -1`.

Random bytes test the front door. To come further, one must know something about the form.

<figure>
<img src="../figures/fig21-2.svg" width="680" alt="Doors one after the other: first line BEGIN:VCALENDAR, BEGIN:VEVENT, DTSTART with a time, SUMMARY with a name, then a booking. 100,000 random texts stop at the first door.">
<figcaption><b>Figure 21.2</b> The doors of <code>ics_read</code>, one behind the other. All 100,000 random texts ended at the first one. All faults of this chapter lie behind it, except the long line.</figcaption>
</figure>

### Check yourself

1. Why is `static struct event e[1000]` in a target a bad idea, even if it is fast?
2. A target for a sorting function calls it with random numbers and checks nothing. What can it find, and what can it not find?
3. How would you check a sorting function in the target? You know two promises from Chapter 8.

<details><summary>Answers</summary>

1. What the last call has written is still there. A function that forgets to set a field would look right, or fail only after certain calls. And steps beyond the used part stay inside the large array, so nobody sees them.
2. Crashes, endless loops, and what the sanitizers see. Not a wrong order.
3. The result is in order, and it has the same elements as before, each one as often.

</details>

## 21.2 A search with feedback

### Changing what is good

The first idea: do not begin with nothing. Begin with real files, the **seeds**, and change them at a few places: turn a bit around, put in a letter, leave out a piece, copy a piece from one file into another one. Most of the result is still a calendar, and gets through the front door.

```c
static size_t change(uint8_t *b, size_t n) {
    for (uint32_t times = 1u << dice(5); times > 0; times--) {
        uint32_t at = dice((uint32_t)n + 1), len = 1 + dice(dice(4) ? 8 : 200); const char *signs = "\n\r \t:;,\\0129AZ\"";
        switch (dice(6)) {
        case 0: if (at < n) b[at] ^= (uint8_t)(1 << dice(8)); break;                       /* turn one bit around */
        case 1: if (at < n) b[at] = (uint8_t)signs[dice((uint32_t)strlen(signs))]; break;   /* a sign that often means something */
        case 2: if (n < MOST) { memmove(b + at + 1, b + at, n - at); b[at] = dice(2) ? (uint8_t)dice(256) : (uint8_t)signs[dice((uint32_t)strlen(signs))]; n++; } break;
        case 3: if (at + len <= n) { memmove(b + at, b + at + len, n - at - len); n -= len; } break;                 /* leave out a piece */
        default: {                                                                          /* a piece of a file that was kept, put in here */
            int k = (int)dice((uint32_t)keeps); if (!kept[k].size) break;
            uint32_t from = dice((uint32_t)kept[k].size); if (kept[k].size < 32 && dice(2)) from = 0, len = 32;              /* a small file is a word: often take all of it */
            if (len > kept[k].size - from) len = (uint32_t)kept[k].size - from;
            if (n + len > MOST) break;
            memmove(b + at + len, b + at, n - at); memcpy(b + at, kept[k].bytes + from, len); n += len; }
        }
    }
    return n;
}
```

With the two calendars from the tests as seeds, a crash comes within ten runs: a line without a colon. `strchr` finds nothing and returns `NULL`, and Tomas's code writes to it. An empty line in the middle of an event is enough.

### Which way did it go?

The second idea made fuzzing famous. A change that leads the program to a *new place* is worth more than one that does not. So the fuzzer watches which way each run takes, and keeps the inputs that found something new. They are the parents of the next ones. This is **coverage-guided** fuzzing. You know coverage from Chapter 7 as a number at the end. Here it is a compass.

How does the fuzzer see the way? The compiler helps. With `-fsanitize-coverage=trace-pc`, it puts a call of a function into every piece of the program. We write this function:

```c
static _Alignas(8) uint8_t count[MAP];              /* how often each step from one place to the next was taken in this run */
static uintptr_t last;

/* The compiler puts a call of this function into each piece of the program under test. */
void __sanitizer_cov_trace_pc(void) {
    /* The system puts the program at another address each time. The distance between two of its functions stays the same. */
    uintptr_t place = (uintptr_t)__builtin_return_address(0) - (uintptr_t)&__sanitizer_cov_trace_pc;
    uintptr_t here = place * 0x9E3779B97F4A7C15u >> 51;
    if (count[here ^ last] < 255) count[here ^ last]++;
    last = here >> 1;
}
```

`__builtin_return_address(0)` says from where the function was called, so it is a name for the place. We count *steps*, pairs of places, because "from A to C" and "from B to C" can be different ways. The multiplication and the shift turn a long address into a number below 8,192. The system loads the program at another address each time, so we use the distance to one fixed function. Then the same seed gives the same search. Two steps can by chance get the same number. This is rare, and a little loss does not matter here.

<figure>
<img src="../figures/fig21-3.svg" width="680" alt="A loop. Take a kept input, change it, run the target. If it crashes, write crash.txt. If a new step was seen, keep the input. Otherwise throw it away. Then again.">
<figcaption><b>Figure 21.3</b> The loop. An input that reaches something new is kept and becomes a parent. All others are thrown away. After some thousand rounds, the box on the right holds a collection of small files that together reach everything the fuzzer has ever seen.</figcaption>
</figure>

What counts as new? A step that was never taken. But also a step that was taken a new number of times, in rough classes: once, twice, three times, 4 to 7 times, and so on. So a loop that runs 8 times for the first time is news, and one that runs 9 times instead of 8 is not. This keeps the collection small. These ideas come from the program **AFL** by Michał Zalewski, whose first versions are from 2013 [4].

### Letter by letter

Why does it work so well? Think of a door with a code of six letters, checked one after the other:

```c
if (b[0] == 'O') if (b[1] == 'p') if (b[2] == 'e') if (b[3] == 'n') if (b[4] == 'U') if (b[5] == 'p') open();
```

Without feedback, you need all six at once, one chance in 256⁶, about 280,000,000,000,000. With 100,000 tries per second, this takes about 45 years on average (half of the 89 years for all of them). With feedback, the first right letter is already *news*. The input is kept, and the search goes on from there. Six times one of 256 values, at the right place: that should take some ten thousand tries. Our solution of the lab needed between 14,000 and 180,000 in eight attempts. That is seconds.

<figure>
<img src="../figures/fig21-4.svg" width="680" alt="Left: one jump over six letters, chance 1 in 256 to the power of 6. Right: six steps, each about 1 in 256 at the right place.">
<figcaption><b>Figure 21.4</b> A door with six letters. Without feedback, there is one wall, and a jump must reach its top. With feedback, each right letter is a step on which one can stand.</figcaption>
</figure>

In 2014, Zalewski showed it with a famous experiment. He gave AFL a file with the word "hello" and a program that reads JPEG pictures. Nobody told the fuzzer what a JPEG is. Letter by letter it found the beginning, then the parts, and in the end it had made real pictures "out of thin air" [5].

### Where it does not help

`strcmp(line, "BEGIN:VCALENDAR")` is another kind of door. Seen from our program, it is one step: equal or not. That three letters are already right is no news. So a fuzzer like ours would stand before it for ever. There are three ways out:

- **seeds** that have the right words already;
- a **dictionary**, a list of words that the fuzzer puts in as a whole;
- a fuzzer that looks into comparisons. LLVM's **libFuzzer** watches `strcmp` and remembers what was compared with what. We started it four times with nothing but the word "hello". Each time, it had put the word `BEGIN` into many of its files by itself after 300,000 runs, which took about a minute at most.

### Is the guidance worth it?

Let us measure it. We take the repaired `ics_read` and put the faults of version 1.3 back, one at a time. Then we count the runs until each way finds it. First with good seeds, the two calendars of the tests. The number is the middle one of seven attempts:

| fault | random bytes | changed, blind | changed, guided |
|---|---:|---:|---:|
| a long line | 4 | 3,732 | 1,092 |
| a line without a colon | not found | 4 | 6 |
| an alarm without an end | not found | 9 | 9 |
| a name with a space at its end | not found | 1,126 | 10,349 |
| a day that does not exist | not found | not found | not found |

(At most 100,000 runs each.) Are you surprised? The guidance helps once, twice it makes no difference, and once it is much worse. With two good files, most of the program is reached from the first moment, so there is little news to follow. Meanwhile, the fuzzer collects more than a hundred variants of the two files, and changes those, too. This is probably why it needs longer for the last fault, but we have not proved it.

Now the same with poor seeds: nine files, each with a single word or a line, such as `BEGIN:VEVENT` or `SUMMARY:`.

| fault | random bytes | changed, blind | changed, guided |
|---|---:|---:|---:|
| a long line | 4 | not found | 745 |
| a line without a colon | not found | 35,612 | 4,639 |
| an alarm without an end | not found | not found | 6,685 |

(The middle one of five attempts, at most 200,000 runs. The other two faults were not found by anybody.)

<figure>
<img src="../figures/fig21-5.svg" width="680" alt="Steps reached against runs, on a scale of doublings. 1 runs: blind 8, guided 8. 16 runs: blind 11, guided 11. 256 runs: blind 22, guided 22. 4096 runs: blind 30, guided 35. 65536 runs: blind 35, guided 77. 131072 runs: blind 37, guided 95.">
<figcaption><b>Figure 21.5</b> Steps in the program that have been reached, from single words as seeds. The blind search gets stuck at 37, since it must find everything in one jump. The guided one builds on what it has.</figcaption>
</figure>

So the guidance replaces *knowledge*. Whoever has good examples needs less of it, and whoever has none needs it badly. In practice you do not choose. You take a guided fuzzer and give it all good examples that you can find. Each file in your tests is a seed. The collection that the fuzzer builds from them is called the **corpus**.

### Check yourself

1. Our function counts steps, and not places. Construct a small program in which two runs visit the same places, but take different steps.
2. A program reads a file that begins with a sum over all its bytes and refuses it if the sum is wrong. What happens to a fuzzer, and what can you do?
3. In the first table, "changed, blind" needs 4 runs for the line without a colon, and in the second one 35,612. The program is the same. What is the difference?

<details><summary>Answers</summary>

1. A loop over the letters of a text: `if (c == 'a') A; else B;`. With "aab" and with "abab", both A and B are visited. But the way from B back to A exists only in the second run.
2. Nearly each change makes the sum wrong, so all runs end at the door. Switch the check off for fuzzing (`#ifdef`), or let the target calculate the right sum and write it into the input.
3. The calendars have events. One change in the right line is enough. From single words, the search must first put together a beginning and an event, all in one input.

</details>

## 21.3 From crash to repair

### The tour through version 1.3

The fuzzer stops at the first crash and writes the input into a file. What follows is always the same: understand it, make it small, make a test of it, repair, go on. Tomas needed two days for five faults:

<figure>
<img src="../figures/fig21-6.svg" width="680" alt="A long line writes over foreign memory. A line without a colon stops the program. An alarm without an end never ends. February 30 is stored or stops the program at the contract. A space at the end of a name breaks the contract.">
<figcaption><b>Figure 21.6</b> The five faults in the calendar reader, and what would have happened with each. Only the first two are what one usually calls a crash.</figcaption>
</figure>

Look at the second column. The line of more than 100 letters writes over the memory behind the array. In the best case the program dies. In the worst case somebody writes a calendar that makes the program do what *they* want (Chapter 29). The loop without an end lets Ana's computer stand still. And February 30 would have been stored without a word, if `store_add` did not check its contract.

Here is the repaired function for a line. The repair is one comparison. The comment is longer than it, because the wrong belief behind the fault was a sentence in a standard:

```c
enum { LINE = 1000 };

/* Copies the next line without its end. The standard wants at most 75 letters in a line. A longer one is cut into pieces,
   and each further piece begins with a space or a tab. Here the pieces are put together again, so there is no upper limit
   for the length: what goes beyond LINE - 1 letters is left out. */
static const char *next_line(const char *p, char line[LINE]) {
    int n = 0;
    while (*p) {
        if (*p == '\r') { p++; continue; }
        if (*p == '\n') {
            p++;
            if (*p != ' ' && *p != '\t') break;
            p++; continue;
        }
        if (n < LINE - 1) line[n++] = *p;
        p++;
    }
    line[n] = 0;
    return p;
}
```

### Small, and for ever

A crash from a fuzzer often looks like noise: hundreds of bytes, of which 30 or 40 matter. In Section 9.3 you have made failing inputs small by program. All large fuzzers have this built in. After it, the files of Tomas are nearly readable. This one was the endless loop:

```text
BEGIN:VCALENDAR
BEGIN:VEVENT
BEGIN:VALARM

```

He gives each file a name and puts it into the folder of the tests:

```c
/* Found by the fuzzer in version 1.3. Each file is as small as we could make it. */
CHECK(ics_read(load("../tests/calendars/no-colon.ics"), e, 10, &skipped) == 0);
CHECK(ics_read(load("../tests/calendars/no-end.ics"), e, 10, &skipped) == 0);
CHECK(ics_read(load("../tests/calendars/long-line.ics"), e, 10, &skipped) == 1 && strncmp(e[0].name, "A choir for all who like to", 27) == 0);
CHECK(ics_read(load("../tests/calendars/february-30.ics"), e, 10, &skipped) == 0 && skipped == 1);
CHECK(ics_read(load("../tests/calendars/space-at-end.ics"), e, 10, &skipped) == 1 && strcmp(e[0].name, "Choir") == 0);
```

These tests need no fuzzer. They run in a moment with each `make test`, on every machine. This is an important division. *Searching* takes hours and gives a different result each time, so it does not belong into the gate before a merge. *What has been found* takes milliseconds, and always belongs there.

### The one that nobody found

One row in the table should disturb you. February 30 was not found, neither in 100,000 runs nor in 200,000, and not with guidance either. Why? The reader accepts an event only if it begins and ends on the same day. So the fuzzer has to change *two* places in the same way. A change of only one gives a skipped event, which is not even news.

Such things are everywhere: a length and the bytes that follow, a sum, a number that must occur twice. A search that changes places independently of each other hardly ever gets through. What helps is the way of Chapter 8. We write a generator that knows the form, and lets the numbers be anything:

```c
snprintf(day, sizeof day, "%04d%02d%02d", 2024 + dice(6), dice(14), dice(33));                  /* the same day for both */
int n = snprintf(text, sizeof text, "BEGIN:VCALENDAR\nBEGIN:VEVENT\nDTSTART:%sT%02d%02d00\nDTEND:%sT%02d%02d00\nSUMMARY:%s\nEND:VEVENT\nEND:VCALENDAR\n",
    day, dice(26), dice(3) * 30, day, dice(26), dice(3) * 30, name[dice(7)]);
```

It finds February 30 or a day like it within some ten runs. It would never find the missing colon, because it always writes one.

<figure>
<img src="../figures/fig21-7.svg" width="680" alt="The program as four stages: read bytes, read words, find the structure, use the meaning. Random bytes reach the first. Changed examples reach the first three. Made ones reach the last two.">
<figcaption><b>Figure 21.7</b> Three kinds of input, and which part of the program each of them tests. None can replace the others.</figcaption>
</figure>

The two ways can also be combined. The bytes of the fuzzer are then not the file itself, but the dice for the generator. Each change of the bytes gives another *valid* calendar, and the coverage still guides the search. This is called **structure-aware** fuzzing.

### Check yourself

1. Our fuzzer runs the target in a second process. Before each call, it writes the input into *shared memory*, a piece of memory that both processes see. Why before, and why there?
2. A crash file has 700 bytes. You repair the fault, and the file no longer crashes. Is it still useful to make it small?
3. Somebody proposes to run the fuzzer for five minutes before each merge. What is good about this, and what is bad?

<details><summary>Answers</summary>

1. After a crash, the process and its memory are gone. Only what lies outside of it can still be read.
2. Yes, but do it before the repair, because you need the crash for it. A test should show what it is about. In half a year, nobody understands 700 bytes of noise.
3. Good: it can find a fresh fault in code that has just changed. Bad: it finds something by chance, also old faults that have nothing to do with the change. Then somebody is stopped who has done nothing wrong. Many teams let a short search run and only *report*, and search for hours at night.

</details>

## 21.4 What counts as wrong?

### More than crashes

A fuzzer runs a program millions of times. It must know by itself whether a result is wrong. In Section 8.1, this judge was called an *oracle*. There are more of them than one thinks:

| the judge | what it finds | example |
|---|---|---|
| the operating system | crashes | `NULL` is used |
| sanitizers | wrong use of memory, undefined behavior | the long line |
| a clock | no end, or far too slow | the alarm without an end |
| the contract | a broken promise | February 30 |
| there and back | something gets lost | `unpack(pack(x)) == x` |
| a second program | two that disagree | see below |

The last one is called **differential testing**. Two programs do the same thing in different ways. If they disagree, at least one is wrong, and you need not know which.

### A fault from January

Tomas is curious now and also takes the oldest reader of all, the one for `bookings.txt`. It has existed since the first version. As the second program, he writes ten lines that simply split each line at its spaces. If `slot` accepts a line, then the simple reader must find six words, and the same ones.

After 802 runs, the two disagree:

```text
crash in run 802, crash.txt has 57 bytes
1 2127-05-03 480 510 red A
4 2027-05-03 540 600(blue Lou

```

Look at the last line. Between `600` and the room stands no space, but `(`. `slot` accepts it, and the room is called `(blue`. The simple reader sees only five words. The cause is a detail of `sscanf` that hardly anybody knows: a space in the format means "any number of spaces, *also none*".

```c
static const char *read_line_1(const char *line) {
    struct booking b; int end = 0;
    /* %*[ \t] is at least one space. A space alone in the format would also accept none: "600(blue" would be the room "(blue". */
    int parts = sscanf(line, " %d%*[ \t]%10s%*[ \t]%d%*[ \t]%d%*[ \t]%31s%*[ \t]%31s %n", &b.id, b.day, &b.from, &b.to, b.room, b.name, &end);
    return parts == 6 && line[end] == 0 ? store_put(&b) : "this is not a booking";
}
```

Is this serious? If somebody changes the file by hand and slips, a booking is in a room that does not exist, and the real blue room looks free. No crash, no sanitizer, and no test of a human being had noticed it since January. (Since version 1.2, `slot` writes format 2, and its reader is stricter: it writes each line again and compares. So the danger remained only for files in the old format.)

<figure>
<img src="../figures/fig21-8.svg" width="680" alt="The same bytes go to slot and to a simple reader. slot sees the room (blue. The simple reader sees five words instead of six. They are not the same.">
<figcaption><b>Figure 21.8</b> Differential testing. The simple reader is slow and knows no rules. It only has to be different, so that both do not make the same mistake.</figcaption>
</figure>

Where do you find a second program? An older version of your own. A slow but simple solution. Another library for the same format. The same compiler with and without optimization. In this way, John Regehr's group at the University of Utah found hundreds of faults in C compilers. The program was called Csmith, and it made random C programs that all compilers have to translate in the same way [6].

### False alarms

If the target is wrong, the fuzzer finds faults that are none. The most frequent mistake: the target breaks the contract itself. If a header says "expects: a valid day", and the target gives any bytes, then the crash is the caller's fault. So fuzz first where *everything* is allowed: at the border, where files, requests, and what people have typed come in. There, the contract is "any bytes", and each crash is real.

### Check yourself

1. Which oracle finds that `ics_read` takes 19:00 in Taipei for 19:00 here?
2. Name an oracle for each: (a) a function that makes a picture smaller, (b) a new, faster version of `overlap`, (c) a calculator that prints "1/3" as "0.33".

<details><summary>Answers</summary>

1. None from the table. All promises of `ics.h` hold: a real day, a real time. The *contract* is incomplete. Only somebody who thinks about calendars from other countries finds it, or a comparison with a program that knows time zones.
2. (a) The result has the size that was asked for, no crash, and a picture in one color stays in one color. (b) The old version must say the same for all pairs. (c) Reading it back gives a value that differs from 1/3 by at most half of the last digit, 0.005.

</details>

## 21.5 When are you done?

### More time, less news

The fuzzer has been running for an hour without a crash. What does that mean? Here are the steps that our fuzzer has reached with the two good calendars as seeds:

```text
      1 runs:   44 steps
    256 runs:   88 steps
  4,096 runs:  104 steps
 65,536 runs:  123 steps

```

The first 256 runs brought 44 new steps. The next 3,840 runs, 15 times as many, brought 16. And the next 61,440 brought 19. The search always works equally hard, but the price of one new step rises: from 6 runs to 240, and then to 3,200.

Marcel Böhme and Brandon Falk measured this on a large scale, with more than four CPU years of fuzzing and almost 300 programs. Finding *known* faults twice as fast needs twice as many machines. But finding one more *new* fault in the same time needs about twice as many machines, each time again [7]. **Evidence: strong.** This is for the pattern, with the fuzzers and programs of 2020.

<figure>
<img src="../figures/fig21-9.svg" width="680" alt="Faults found in one day. 1 machine: 5. 2 machines: 6. 4 machines: 7. 8 machines: 8. If it were proportional, 8 machines would find 40.">
<figcaption><b>Figure 21.9</b> The bitter rule in small numbers. If one machine finds 5 faults in a day, 8 machines find about 8, and not 40. The same is true for time.</figcaption>
</figure>

There is a comforting side. The *first* hour is by far the most valuable one. A small team that fuzzes each border function for one night gets most of what there is to get cheaply. And there is a rule for the end: it is worth more to write a second target for another part, or to add a better oracle, than to let the first one run for ten times as long.

"No crash in 10 million runs" is a sentence about *this* target with *these* seeds and *this* oracle. Before you believe it, look at the coverage. If half of the function was never reached, the number of runs says nothing. And try once whether the fuzzer finds a fault that you have planted. That is the lesson of Chapter 8, and we did it in Section 21.2.

### Do not trust one race

Which fuzzer is the best one? Each new paper says "ours". In 2018, George Klees and others read 32 of these papers and found problems in *every* experiment: too few attempts, too short, or seeds that nobody described [8]. Their example is worth remembering. In a single attempt, one fuzzer found 1,200 crashing inputs and the other one 800. The middle of 30 attempts said the opposite: 400 against 1,250.

You have just seen this with your own eyes. For the long line, the guided fuzzer needed 50 runs in one attempt and 5,378 in another. So we wrote down the middle one of seven, and even this is little. **Evidence: strong.** A result that depends on dice needs many attempts, in fuzzing, in measuring speed (Chapter 31), and in judging language models (Chapter 16).

### Check yourself

1. One night of fuzzing found 6 faults. The boss asks: "And if we let it run for a month?" Estimate it with the rule of Figure 21.9, where each doubling brings one more.
2. After an hour, your fuzzer has reached 31% of the lines and finds nothing. What do you do first?

<details><summary>Answers</summary>

1. A month is 30 nights, almost 2⁵ = 32. So about 5 more, not 180. (A rule of thumb, but the direction is right.)
2. Look which lines are missing, and why. Often there is one door before them: a word, a sum, or a mode that the target never switches on. Add a seed or a word, or repair the target. More time does not help.

</details>

## 21.6 From an exercise to a service

**From 1988 on**, fuzzing was a method of a few researchers and testers. The input was random or made by a generator. One needed patience and luck.

**2013 to 2016.** AFL made it easy: compile, start, wait. In 2014, the **Heartbleed** fault in OpenSSL became known. One could read foreign memory from servers all over the web. The cause was a length that was not checked, a kind of fault that fuzzing can find. As an answer, Google started **OSS-Fuzz** in 2016, a service that fuzzes important open programs day and night, free of charge. By August 2023, more than 10,000 vulnerabilities and 36,000 other faults in 1,000 projects had been found and repaired with its help [9].

<figure>
<img src="../figures/fig21-10.svg" width="680" alt="OSS-Fuzz until August 2023: 10,000 vulnerabilities and 36,000 other faults in 1,000 projects.">
<figcaption><b>Figure 21.10</b> Seven years of OSS-Fuzz, until August 2023. For each project, that is about 10 vulnerabilities and 36 other faults.</figcaption>
</figure>

**Today** a fuzzer is part of the tools. Clang has libFuzzer, and Go has it in its standard test command. `curl`, which you know from Chapter 11, is fuzzed all the time. For `slot`, `make fuzz` starts a search of two minutes, if there is a Clang with libFuzzer. (The compiler that Apple ships leaves it out, so on a Mac you need the one from Homebrew. This is the reason why we wrote our own.)

**Since 2023** language models write targets. This was the expensive part: a target needs somebody who understands the library. In November 2024, Google reported that generated targets had reached 370,000 new lines of code in 272 projects and found 26 new vulnerabilities. One was in OpenSSL and had probably been there for twenty years. The old targets, written by humans, could not have reached it [10]. In the same month, Google described an agent that had found a fault in the database SQLite by *reading and thinking*. The fuzzers had missed it, although SQLite is one of the best tested programs that exist. One reason was simple: the target in OSS-Fuzz had been built without this part of the program. But another fuzzer, with the right target, did not find it in 150 hours of computing either [11].

And in May 2026, the author of curl described what a new model had found in his 178,000 lines. The report had five "confirmed" vulnerabilities. His team accepted one, of low severity. Three were false alarms, and one was an ordinary fault. It also described about twenty ordinary faults, nearly all of them real. His judgment has two sides. This model was not a leap for curl: earlier tools of the same kind had led to two to three hundred repairs in the months before. But all of them together are, in his words, "significantly better" at this than the analyzers of the past [12].

<figure>
<img src="../figures/fig21-11.svg" width="680" alt="1988 fuzz, random characters. 2013 AFL, coverage guides. 2016 OSS-Fuzz, machines day and night. 2023 models write the targets.">
<figcaption><b>Figure 21.11</b> From an exercise for students to a service. Each step made one part cheaper: first the input, then the search, then the machines, and now the writing of targets.</figcaption>
</figure>

**Evidence: medium.** The numbers come from the people who run the service or the tool, and nobody can compare them with a world without fuzzing. But each fault is public, with its repair.

### What a machine may do here

Writing targets is among the best tasks for an agent, because a machine can judge the result. The target compiles, or not. It reaches this function, or not. It finds the planted fault, or not. So ask for exactly that: "Write a target for `file_open`. With `make fuzz` it must find the fault in the file `planted.c` within a minute, and be silent for ten minutes with the real one."

Two things you must look at yourself. First the promises: an agent likes to write targets that check nothing, or that check what the code *does* and not what the header says. Second the crash: is it a fault of the program or of the target? An agent that is told "make the crash go away" can also do it by changing the target. That is the gap from Chapter 15 again. The found file belongs to the tests, and is not to be touched.

And be fair to others. Whoever sends a hundred crashes or guesses to an open project without having understood them costs volunteers their evenings. Chapter 34 shows how to do it well.

### Limits

Fuzzing finds faults that show themselves in one run from one input. It is bad at faults that need a certain order of many calls (Chapter 23), at two programs that get in each other's way (Chapter 19), and at everything that no contract mentions. Our own calendar reader still takes the time as it is written and ignores the zone. It has survived all runs, and it is still wrong for a choir from Taipei.

It also needs a function that can be called a million times. Code that asks the network or the clock in the middle cannot be fuzzed well. The division into core and shell from Chapter 19 helps here, too.

## Summary

- Examples come from the same head as the code. Random input does not.
- A fuzzer sees only what fails visibly. Contracts, sanitizers, and a time limit make faults visible.
- Pure random bytes test the front door. Changed examples get inside. Coverage shows which changes are worth going on with.
- With good seeds, simple changes were about as good as the guided search in our experiment. With poor ones, the guidance decided everything.
- What must agree at two places is not found by small changes. For this, write a generator.
- Make each crash small, and keep it as a test. Search at night, and check what was found before each merge.
- The first hour finds most. Each further fault costs about twice as much. A better oracle is worth more than more time.
- Repeat attempts that depend on dice, and report the middle.

## Lab 21. Your own fuzzer

You write the heart of a coverage-guided fuzzer, and let it loose on six programs. It takes about 110 minutes. Download [lab-21.zip](https://leorium.com/software-engineering/downloads/lab-21.zip) and run `sh run.sh`. 1 of 11 checks passes before you start.

1. **The compass** (35 minutes): `__sanitizer_cov_trace_pc`, `start_run`, and `something_new`.
2. **The dice** (30 minutes): `change`. It must never write outside, and it must be able to do several kinds of changes.
3. **The search** (20 minutes): `next_input` and `after_run`. Now it opens a lock with six letters, and finds four faults in a reader for labels.
4. **Your target** (25 minutes): `target.c` for two functions that pack and unpack. It must find five planted faults, and accept the right version.

If you have a Clang with libFuzzer, compare: `mkdir found; clang -fsanitize=fuzzer,address -DFAULT=4 targets/label.c && ./a.out found seeds`. New inputs go into the first folder..

<details><summary>Hints</summary>

- A step is a pair of places. What must be different for "from A to B" and "from B to A"?
- A place can be far more than 8,192. Mix the address before you cut it.
- `change` must also work with 0 bytes and with 1,024.
- The lock does not open? Print how many inputs are kept. If it is one, nothing is new. If it is thousands, everything is.
- The four labels need different kinds of changes. Which one does a note that is freed twice need?

</details>

## Quiz 21

1. Miller's students sent random characters into programs. Why were a quarter to a third of the programs not ready for that?
2. **Calculate.** A lock has four letters, each one of 256 values. A blind search tries 100,000 per second. How long does it take on average? And if each right letter is noticed, and a try hits the right place with the right value once in 2,000 tries?
3. What does the fuzzer keep, and why not everything?
4. A target contains `if (size < 10) return 0;`. When is this sensible, and when is it a mistake?
5. **Find the flaw.** "We have fuzzed it for a week, 2 billion runs, no crash. The reader is correct."
6. Explain in two sentences why February 30 was not found, and name one more example of the same kind.
7. Which judge finds what? (a) a missing `free`, (b) `sort` loses an element, (c) an endless loop, (d) the wrong tax rate.
8. A fuzzer finds one new fault with each doubling of its time. In the first hour it has found 7. How many has it found after 16 hours? How long for 15?
9. Two fuzzers were compared, one attempt each: 31 against 24 faults. What do you want to know before you buy the first one?
10. Where would you begin to fuzz in `slotd`, and why there: `store_add`, `http_read`, or `overlap`?
11. **For an agent.** It has written a target and reports: "Ran 1 million inputs, no crashes." Name three things that you check.
12. In the differential test of Section 21.4, the simple reader itself could have a fault. What happens then?

<details><summary>Answers</summary>

1. Their authors had thought of input that makes sense. For everything else, there was no check and no test: long lines, invisible letters, a missing end. Most failures were wrong use of memory in C.

2. 256⁴ = 4,294,967,296, on average half of it: 2.1 billion tries, about 21,500 seconds, 6 hours. With feedback: 4 · 2,000 = 8,000 tries, less than a tenth of a second.

3. Inputs that reach a new step, or an old step a new number of times. Otherwise the good parents would disappear in a crowd of equal ones, and the search would lose its direction.

4. Sensible if the function really expects at least 10 bytes, by its contract. A mistake if it must accept everything. Then exactly the short inputs, which are often forgotten, are left out.

5. It says something about this target, these seeds, and this oracle. How much of the code was reached? Does the target check the promises? Does it find a planted fault? And even then: no crash is not correct.

6. Begin and end must have the same day, so two places must be changed in the same way at once, and changing one of them is not even news. For example a length that must fit the bytes behind it, or a checksum.

7. (a) A sanitizer (for leaks). (b) A contract: the same elements before and after. (c) A clock. (d) None, unless the target knows the right rate, for example from a second program.

8. 16 hours are four doublings: 7 + 4 = 11. For 15 you need 8 doublings, 256 hours, almost 11 days.

9. How many attempts were there, and how much did they differ? With which seeds, for how long, on which programs? Are the 31 really different faults, or different inputs for the same ones?

10. `http_read`. It gets bytes from anybody, and everything is allowed. `store_add` has a contract that the target would have to obey. `overlap` has only four numbers and has been checked with all pairs of half hours of a day (Section 5.5).

11. For example: the coverage (does it get beyond the first check?), the promises in the target (are there any?), and a planted fault (is it found?). Also whether the target remembers something between two calls.

12. The two disagree, and you look at the case. You find out that the simple reader is wrong, and repair it. This costs time, but no fault stays hidden. It would be bad only if both had the *same* fault.

If you missed question 1, 2, or 3, reread Sections 21.1 and 21.2. For questions 4, 6, and 11, reread Sections 21.1 and 21.3, for questions 7, 10, and 12, Section 21.4, and for questions 5, 8, and 9, Section 21.5.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| fuzzing | 模糊測試 | oracle | 測試判準 |
| target, harness | 測試目標、測試載具 | differential testing | 差異測試 |
| seed, corpus | 種子、語料庫 | structure-aware fuzzing | 結構感知模糊測試 |
| coverage-guided | 覆蓋率導引 | dictionary | 字典 |

## References

1. B. Desruisseaux (editor), ["RFC 5545: Internet Calendaring and Scheduling Core Object Specification (iCalendar)"](https://www.rfc-editor.org/rfc/rfc5545), IETF, September 2009.
2. B. P. Miller, ["Foreword for Fuzz Testing Book"](https://pages.cs.wisc.edu/~bart/fuzz/Foreword1.html), read in December 2026.
3. B. P. Miller, M. Zhang, and E. R. Heymann, ["The Relevance of Classic Fuzz Testing: Have We Solved This One?"](https://arxiv.org/abs/2008.06537), IEEE Transactions on Software Engineering, 2021. It also tells the history since 1988. The first report is from 1990.
4. M. Zalewski, ["Technical whitepaper for afl-fuzz"](https://lcamtuf.coredump.cx/afl/technical_details.txt), read in December 2026.
5. M. Zalewski, ["Pulling JPEGs out of thin air"](https://lcamtuf.blogspot.com/2014/11/pulling-jpegs-out-of-thin-air.html), November 7, 2014.
6. X. Yang, Y. Chen, E. Eide, and J. Regehr, ["Finding and Understanding Bugs in C Compilers"](https://users.cs.utah.edu/~regehr/papers/pldi11-preprint.pdf), PLDI 2011.
7. M. Böhme and B. Falk, ["Fuzzing: On the Exponential Cost of Vulnerability Discovery"](https://mboehme.github.io/paper/FSE20.EmpiricalLaw.pdf), ESEC/FSE 2020.
8. G. Klees, A. Ruef, B. Cooper, S. Wei, and M. Hicks, ["Evaluating Fuzz Testing"](https://arxiv.org/abs/1808.09700), CCS 2018.
9. Google, ["OSS-Fuzz"](https://google.github.io/oss-fuzz/), documentation, read in December 2026.
10. O. Chang, D. Liu, and J. Metzman, ["Leveling Up Fuzzing: Finding more vulnerabilities with AI"](https://security.googleblog.com/2024/11/leveling-up-fuzzing-finding-more.html), Google, November 20, 2024.
11. Big Sleep team, ["From Naptime to Big Sleep"](https://projectzero.google/2024/10/from-naptime-to-big-sleep.html), Google Project Zero, November 1, 2024.
12. D. Stenberg, ["Mythos finds a curl vulnerability"](https://daniel.haxx.se/blog/2026/05/11/mythos-finds-a-curl-vulnerability/), May 11, 2026.
