# Chapter 22. Static analysis

On the morning of August 9, 2027, an empty sheet of paper hangs on the door of the community center. Every night, Ana's computer writes the bookings of the next day into a file and prints it:

```bash
slot list 2027-08-09 > sheet.txt && print sheet.txt
```

The `&&` means "only if it went well". It did not go well. The drive was full. `slot` wrote nothing, and then reported exit code 0: success. Mina can repeat it in a second. Linux has a file `/dev/full` for this purpose, which behaves like a full drive:

```text
$ ./slot list 2027-08-10 > /dev/full; echo "exit code $?"
exit code 0
```

`printf` has a result that says whether it worked. In `slot.c` it is called 41 times, and nobody looks at the result. The tests did not notice, since they always had space. Fuzzing did not notice, since nothing crashed. But the mistake is *visible in the text of the program*. One must only read it completely, each line, each time. People are bad at that. Programs are good at it.

A program that reads another program and looks for mistakes, without running it, does **static analysis**. "Static" means: the program stands still. Tests and fuzzers are **dynamic**, they watch it run.

By the end you should be able to:

- say what a tool can see in the text, in the tree, and in the flow of a program;
- calculate by hand which stored values are never read, also in a loop;
- explain why every such tool must be wrong sometimes, and choose in which direction;
- decide which checks your team switches on, and how, without drowning in remarks;
- judge what a check is worth from its true reports, false alarms, and misses.

You need error handling (Chapter 5), tests (Chapter 7), and a little of graphs: points and arrows.

## 22.1 What can a program see in a program?

### Three ways to look

Mina's first idea is a search in the text. Chapter 19 has a rule: the modules in the core must not print. So she searches for `printf` in the six files of the core:

```text
$ grep -n printf when.c store.c gap.c http.c web.c ics.c | wc -l
10
```

Ten hits, and all are wrong. Each one is `snprintf`, which writes into an array and prints nothing. If she searches for the whole word, there is no hit. But then she also misses `puts`, or a `printf` that hides behind a macro.

A text search sees letters. A compiler sees more. It first cuts the text into words, then builds a **syntax tree**: this is a call, this is its first argument, this is an `if` with its two parts. At the end it knows the type of everything. Whoever asks the *tree* for "calls of a function that prints" gets no comments, no strings, and no `snprintf`.

And there is a third view. The tree says how the program is *written*. Many questions are about how it *runs*: "is this value looked at later?" For this, the compiler draws the ways through a function as a graph. Each box is a piece without branches, a **block**. The arrows say where the program can go on. It is called the **control-flow graph**.

<figure>
<img src="../figures/fig22-1.svg" width="680" alt="Text: bool ok = head(out); for each day ok = row(out, day); return ok. Tree: function with declaration, for, return. Graph: head, then condition, then row and next day and back to the condition, or return.">
<figcaption><b>Figure 22.1</b> The same function as text, as a tree, and as a graph. Each view answers another kind of question. In the graph, you see that the program can go from the box "row" back to the condition.</figcaption>
</figure>

### Your compiler is the first tool

You have used static analysis since Chapter 2. `-Wall -Wextra` lets the compiler look for things that are allowed, but probably wrong. A famous example shows what this is worth. In February 2014, Apple had to repair the check of signatures in iOS and macOS. One line stood there twice [1]. This is the same mistake in a small form:

```c
#include <stdbool.h>
int update(int x); int final(int x);
int verify(int random, int params) {
    int err;
    if ((err = update(random)) != 0)
        goto fail;
    if ((err = update(params)) != 0)
        goto fail;
        goto fail;
    if ((err = final(params)) != 0)
        goto fail;
fail:
    return err;
}

```

The second `goto fail` does not belong to the `if`, although it looks like it. It is always executed. The check `final` never happens, `err` is 0 at this moment, and 0 means "the signature is good". So a wrong signature was accepted.

At that time, neither GCC nor Clang said a word with `-Wall` [1]. Clang had a check for code that is never reached, but it was not part of `-Wall`. Today both warn: "misleading indentation". A tool had the answer, and nobody had switched it on. That is the topic of this chapter, much more than the technique.

### Check yourself

1. Which view is needed for each question: text, tree, or graph? (a) Does a line have more than 140 letters? (b) Is there a `switch` without a `default`? (c) Can `f` be used after `fclose(f)`?
2. The script `arrows.sh` from Chapter 19 compiles each module of the core and reads which functions it wants from outside. What does it see that a text search does not? What does it still miss?

<details><summary>Answers</summary>

1. (a) Text. (b) Tree. (c) Graph: "after" is a question about ways through the program.
2. It sees calls that come from macros, and it is not confused by comments and by names such as `snprintf`. It misses a call through a pointer to a function, and a function that calls a forbidden one in another module.

</details>

## 22.2 Following a value

### The question

Here is a function that writes a list of days. Both `head` and `row` return whether it worked:

```c
bool write_days(int out, int days) {
    bool ok = head(out);
    for (int day = 0; day < days; day++) ok = row(out, day);
    return ok;
}
```

We want to know for each stored result: *is it read later, on some way, before the variable gets another value?* If not, the result is forgotten.

A human being looks ahead from the call and follows the arrows. A program turns this around. It begins at the end and goes **backward**, because there it is clear: after the end, nothing is needed any more. For each block it calculates one fact: "at the beginning of this block, `ok` is still *needed*." The rules are simple. Going backward through a block,

- a read makes `ok` needed;
- a new value makes it not needed, since the old one is lost;
- at the end of a block, `ok` is needed if it is needed at the beginning of *at least one* of the next blocks.

### Round and round

In a loop, there is a problem. To know the end of block 2, you need the beginning of block 4, and for block 4 you need the blocks 3 and 1. The arrows run in a circle. The way out is surprisingly simple. Assume "not needed" everywhere. Calculate all blocks. If something has changed, calculate all blocks again. Stop when a round changes nothing.

<figure>
<img src="../figures/fig22-2.svg" width="680" alt="Blocks of write_days: 6 begin, 5 head to ok, 4 one more day, 3 row to ok, 2 next day, 1 read ok. Needed at the beginning, round 1: block 1 yes, 2 no, 3 no, 4 yes, 5 no, 6 no. Round 2: block 2 becomes yes. Round 3: no change.">
<figcaption><b>Figure 22.2</b> The graph of <code>write_days</code>, and what each round finds out. Round 1 thinks that the result of <code>row</code> is lost, because it does not know yet that block 4 follows. Round 2 corrects this. Round 3 changes nothing, so it is finished.</figcaption>
</figure>

Follow block 2, the step `day++`. In round 1 we ask block 4, which has not been calculated yet and still says "no". Then block 4 becomes "yes", because of the way over block 1. In round 2, block 2 asks again and gets "yes".

Now comes the last step. For each call that stores its result, look at the place directly *after* it. In block 5, that is the end of the block, so we ask the beginning of block 4: "yes". The result of `head` is needed there, and there is no report. That block 5 itself says "no" at its *beginning* is normal. Before the call, nobody needs the old value of `ok`.

Why does it end at all? A "no" can become a "yes", but never the other way around. With 6 blocks and 1 variable, there are at most 6 such changes. So there are at most 6 rounds that change something, plus one that does not. With *b* blocks and *v* variables, it is *b · v* + 1 in the worst case. In practice, two to five rounds are enough.

This way of calculating is called **data-flow analysis**. Gary Kildall described it in general in 1973. You find it in every compiler, under this same question: whether a value is still needed decides whether a register is free. Only the facts and the rules change. "May this pointer be `NULL` here?", "Is this file still open?", "Does this text come from outside?": all of these go through the graph in the same way.

### What the answer means

The result for our function: `head` to `ok` is needed if there are no days, and `row` to `ok` is needed after the last day. So there is no report. Is the function right?

No. If `row` fails on Monday and succeeds on Tuesday, `ok` is `true` in the end. Monday is lost, and nobody hears about it.

The analysis has answered exactly what we asked: is the result read on *some* way? The better question seems to be: is it read on *every* way? Only a little changes. A value is needed at the end of a block if it is needed in *all* next blocks, not in at least one. And we must start with "needed" everywhere except at the end of the function, so that a loop cannot invent a "no" by asking itself. Then the tool reports two calls: `row`, and also `head`, whose failure is forgotten as soon as there is one day. We had not seen the second one. Is this question better? We tried both questions on two programs:

| | calls | stored in a variable | not read on any way | not read on some way |
|---|---:|---:|---:|---:|
| `slot` 1.3.1 (1,019 lines) | 349 | 58 | 0 | 9 |
| curl 8.24.0 (176,576 lines) | 9,092 | 3,753 | 0 | 202 |

All 9 reports for `slot` are harmless. One is typical: `length = read_time(...)`, then the program finds a wrong room name and stops. The length was not needed any more. In curl we read ten of the 202, spread evenly, and found no fault. Most are such early ends. One shows how hard this is for a tool. In short, it says `if (A) result = f(); if (B) result = g();`. If both are true, the result of `f` is lost. But A means "the word is Basic" and B "the same word is Bearer". Both are never true together, and the graph does not know it.

<figure>
<img src="../figures/fig22-3.svg" width="680" alt="Question: read on some way? Reports in curl 0, in slot 0, the lost Monday is missed. Question: read on every way? Reports in curl 202, in slot 9, the lost Monday is found.">
<figcaption><b>Figure 22.3</b> Two questions: "some" or "every". The careful question misses the lost Monday. The strict one finds it, among many reports about code that is fine.</figcaption>
</figure>

So neither question is "the right one". You choose between missed faults and false alarms. The next section shows that this is no weakness of our small tool. Nobody can escape it.

### Check yourself

1. Repair `write_days` so that no failure is lost.
2. Calculate for `x`, with "some way": block 3 → 2, 1; block 2: `x = f()`, → 1; block 1: `x = 0`, read `x`, → 0. Is the result of `f` read?
3. In which order would you calculate the blocks so that few rounds are enough, if you go backward?

<details><summary>Answers</summary>

1. `ok = row(out, day) && ok;`. The order matters: with `ok && row(out, day)`, no row would be written after the first failure. That can also be right, but it is another decision.
2. Block 1: backward, first the read (needed), then `x = 0` (not needed). So `x` is not needed at the beginning of block 1. After `f`, block 1 follows. The result is never read.
3. Begin near the end, so that the next blocks have been calculated already. Only for the arrows that go back in a loop, a second round is needed.

</details>

## 22.3 Why every tool is wrong sometimes

### A question that no program can answer

Let us dream: a tool that says for every C program and every line whether the line can be reached. Always right, no "maybe". Call it `reaches`. Then somebody could write this:

```c
int main(void) {
    if (reaches("this program", "the line with X")) return 0;
    printf("X");
}
```

The program asks the tool about itself, and does the opposite. If the tool says "X is reached", the program ends before it. If it says "never", X is printed. In both cases the tool is wrong. So this tool cannot exist.

That is the **halting problem** of Alan Turing (1936) in a small dress. Henry Rice showed in 1951 that it holds for every interesting question about what programs *do*. This is not far from practice. The manual of `lint`, the first tool of this kind for C, says on its first pages that deciding whether `exit` is ever called is as hard as the halting problem. Therefore most of its methods "are a compromise" [2].

### Two ways to be wrong

A tool that must always answer has to say something when it does not know. There are two directions.

- It reports whenever it cannot exclude a fault. Then it misses nothing, but it also reports good code. Such a tool is called **sound**. A report about good code is a **false alarm**, or false positive.
- It reports only if it has a clear case. Then it is mostly right, but some faults stay silent. A silent fault is a **miss**, or false negative.

A sound tool answers: "there is certainly no fault of this kind." For the software of an aircraft, that is worth many false alarms. A tool for daily work usually chooses the other direction. Dawson Engler's group, who founded the company Coverity, gave up soundness on purpose. They wanted as many serious faults as possible with as few false reports as possible. Among researchers, this was controversial at first [3].

### Three numbers

You can describe any check with three numbers: true reports, false alarms, and misses. From these come two shares. **Precision** is the share of the reports that are true. **Recall** is the share of the faults that were found.

An example: a check gives 15 reports, 6 of them true, and 2 more faults of this kind stay silent. Its precision is 6/15 = 40%, and its recall is 6/8 = 75%.

The precision is easy to measure: read the reports. The recall is hard, since nobody knows all faults. Andrew Habib and Michael Pradel found a clever way in 2018. They took 594 faults that were known already, since somebody had repaired them, in 15 Java projects. Then they let three popular tools loose on the old versions. Together, the tools found 27 of them, 4.5% [4]. **Evidence: medium.** The faults come from projects in which tests had to show the fault, and the tools may already have prevented others before.

<figure>
<img src="../figures/fig22-4.svg" width="680" alt="297 squares, each for two known faults. About 13 are dark: 27 of 594 faults were found.">
<figcaption><b>Figure 22.4</b> Each square is about two of the 594 known faults. The dark ones were found by at least one of three tools. The authors looked closely at 20 of the others. In 14 of them, one had to know what the program is for.</figcaption>
</figure>

Why so few? Look at the faults that you know from this book. The bill for a month counted a group's hours wrongly. The page confirmed a booking that was not kept. For a tool, these are ordinary programs. What is *wrong* about them stands in no line, but in the head of the user. Static analysis finds faults for which no wish is needed: used after it was freed, forgotten, never reached, two types confused.

### Check yourself

1. A check has 40 reports, 10 of them true. A test with planted faults shows that it finds half of them. Estimate how many faults there are.
2. A team says: "Our tool has no false alarms at all." What do you ask?
3. A compiler refuses to add a number to a `struct`. Why can one call this check sound? Which good programs does it refuse?

<details><summary>Answers</summary>

1. 10 true reports are about half, so about 20.
2. How much does it miss? A tool that never reports anything has no false alarms either.
3. If it accepts the program, this addition certainly never happens. It also refuses a program in which this line is never executed, and which would therefore work.

</details>

## 22.4 How deep do the tools look?

### One way at a time

Our analysis throws all ways together: "needed on some way". For more precise answers, a tool can follow each way separately and remember what holds on it: "here `f` is `NULL`, because we came through the `if`." This is what Clang's analyzer does. It is called **path-sensitive**. Its reports read like a story: "assuming that `fopen` fails", "taking the false branch", "`f` is used here".

The price is the number of ways. After 1 `if` there are 2 ways, after 2 there are 4, after 20 more than a million, and a loop has any number. So such tools stop after some time, and what they have not seen, they do not report.

<figure>
<img src="../figures/fig22-5.svg" width="680" alt="Three ifs in a row. Put together: 1 state after each if. Kept apart: 2, 4, 8 ways. After 20: more than a million.">
<figcaption><b>Figure 22.5</b> Together or separately? If the ways are put together after each <code>if</code>, the work grows with the length of the program. If they are kept apart, it doubles with each <code>if</code>.</figcaption>
</figure>

### Over the border of the function

Most faults that hurt go through several functions: one opens, another one forgets to close. Following every call into its function would again be too many ways. The trick is a **summary**: analyze `file_open` once, write down "returns false or true, leaves no file open", and use only this sentence at each call. You know this idea. It is the contract from Chapter 5, written by a machine. Facebook's tool Infer works like this. After a change, it analyzes only the functions that the change touches, and uses stored summaries for the ones that they call [5].

You can write such a summary yourself, in one word. Mina adds it to `file.h`:

```c
/* Whoever calls such a function and does not look at the answer gets a remark of the compiler, which our Makefile makes an error. */
#define MUST_USE __attribute__((warn_unused_result))
```

Now stands `MUST_USE bool file_save(void);` in the header, and the compiler reports each caller who ignores the answer. No extra tool is needed. (Newer C has `[[nodiscard]]` for this.) She marks 9 functions this way. The compiler finds two places at once. Both are in our *tests*. One books 400 rooms, in order to look at a very long page, and ignores the answers. If they had been refused, it would have tested a short page, and nobody would know.

### The rule that nobody wrote down

For your own functions, you know which results matter. What about 176,576 lines that you do not know? In 2001, Engler's group had a beautiful idea: let the program say it itself. If a result is checked at 67 places and ignored at one, then the 68th is suspicious, even if you do not know what the function does. They called it "bugs as deviant behavior" [6].

Our small checker does this, too. A result counts as important if there are at least 5 calls and at least 75% of them look at it:

| | results that nobody looks at | after the learned rule |
|---|---:|---:|
| `slot` 1.3.1 | 99 | 1 |
| curl 8.24.0 | 1,488 | 6 |

From 1,488 to 6. Five minutes are enough to read them. And? None is a fault. For example, curl reads a date and ignores whether it could be read, but the variable already has a value that means "too old". That is no surprise. The project uses several analyzers, and new ones are tried on it all the time (Section 21.6). With our tests included, `slot` has 6 deviants. Five are in the tests, among them the two that `MUST_USE` has just found.

<figure>
<img src="../figures/fig22-6.svg" width="680" alt="curl: 9,092 calls, 1,488 results that nobody looks at, 6 deviants, 0 faults.">
<figcaption><b>Figure 22.6</b> From all calls to a list that somebody can read. The learned rule needs no knowledge about the program, only the assumption that most of it is right.</figcaption>
</figure>

### Check yourself

1. The rule wants "at least 75%". What happens with 50%, and what with 99%?
2. A summary says: "`get(i)` may return `NULL`." At 30 of 30 places, nobody checks it. What does the learned rule say, and what would a check with this summary say?

<details><summary>Answers</summary>

1. With 50%, many functions count as important whose result is often ignored for good reasons, so there are more false alarms. With 99%, a function needs 100 calls before a single exception is reported, so rare functions are never reported.
2. The learned rule is silent: if everybody does it wrong, it looks like the rule. The check reports all 30.

</details>

## 22.5 Choosing checks

### 540 remarks

Clang has a second tool, **clang-tidy**, with hundreds of checks. Tomas switches six large groups on for `slot` 1.3.1, together almost 400 checks:

```text
 148 readability-braces-around-statements
 136 readability-magic-numbers
 121 readability-identifier-length
  35 misc-include-cleaner
  18 readability-isolate-declaration
  14 cert-err33-c
  14 clang-analyzer-security.insecureAPI.DeprecatedOrUnsafeBufferHandling
  13 readability-implicit-bool-conversion
  10 readability-inconsistent-ifelse-braces
   9 bugprone-unchecked-string-to-number-conversion
   4 bugprone-easily-swappable-parameters
   4 readability-function-cognitive-complexity
   4 readability-math-missing-parentheses
   3 bugprone-assignment-in-if-condition
   3 bugprone-reserved-identifier
   2 bugprone-signed-bitwise
   1 clang-analyzer-security.ArrayBound
   1 readability-avoid-nested-conditional-operator
540 remarks

```

540 remarks for 1,019 lines. "This is a waste of time," says Tomas, and wants to delete the tool again. He is right about the list and wrong about the tool. Mina sorts it into two heaps.

The first heap, 490 remarks, is about **style** and order: braces, names, numbers without a name, a header that is only included by another one. None is a fault. Many teams give this work to a **formatter**, a program that does not report but simply writes the text in one form, and end the discussion in reviews for ever (Chapter 13).

The second heap, 50 remarks, looks for faults. She reads all of them. It takes one hour. 14 want functions such as `memcpy_s`, which Linux does not even have. 14 are about results that nobody looks at, such as `fclose` after reading. 9 are about `atoi` and `sscanf`, which do not report bad numbers. At 8 of these places, the text was checked before or after. At one place it was not: `slotd 8080x` starts a server at port 8080 without a word. It is a real fault, if a small one.

**One in 540.** And the fault on the door? No remark. The check for forgotten results has a long list of functions from the standard library: `fprintf` is on it, `printf` is not [7]. For a good reason: each small program would get ten false alarms. The makers have decided between misses and false alarms, and our fault fell on the wrong side.

<figure>
<img src="../figures/fig22-7.svg" width="680" alt="540 remarks: 490 about style, 50 that look for faults. The 50: 14 wanted other functions, 14 ignored results, 9 numbers that are not checked, 13 others. One of the nine is a real fault.">
<figcaption><b>Figure 22.7</b> What 540 remarks consist of. Somebody who reads all of them finds one fault, at the end of the last bar.</figcaption>
</figure>

### Few, and always clean

Mina does not switch on what is *interesting*. She switches on what will be *obeyed*. Her rules:

1. **Try each check on the whole program first.** Read what it says. If less than half is useful for us, leave it out and write down why.
2. **Then repair everything, and let the machine refuse new ones.** Zero remarks is the only number that a team notices when it changes. Nobody sees the difference between 540 and 541.
3. **Each exception stands in the code, with a reason.**

```c
        /* NOLINTNEXTLINE(clang-analyzer-security.ArrayBound): strspn stops at the end of the text, so this is inside the line. */
```

4. **What you know better than the tool, you write as your own check.** `MUST_USE` is one, and `arrows.sh` is another one.

And the lost output? No check finds it, so it is repaired by hand, at one place for all commands:

```c
int main(int argc, char **argv) {
    int code = run(argc, argv);
    /* printf only puts the text into memory. Whether it has arrived, for example in a file on a full drive, is known here for the first time. */
    if (fflush(stdout) == 0 && !ferror(stdout)) return code;
    fprintf(stderr, "slot: the answer could not be written completely\n");
    return 1;
}
```

`printf` first collects the text in memory. Often, it is written only when the program ends. So it would not even help to look at the result of each `printf`. Only `fflush` tells the truth, and `ferror` remembers earlier failures. The fault is old and widespread. Many "Hello, world" programs in many languages have it [8].

### In an old program

What if the first run says 54,000 remarks, and the program is twenty years old? Do not repair them all. Each repair is a change, and changes bring faults. Freeze the number instead: store the list, and refuse only what is *not* on it. New code is clean, and old code gets clean when somebody touches it anyway. This is called a **baseline**, or a ratchet, after the wheel that turns in only one direction.

### Check yourself

1. Tomas proposes: "All 540 remarks stay switched on, but as warnings. Then nothing is lost." What will happen?
2. A check has a precision of 20%. In which situation do you still use it?
3. Why does `slot list` still print at once in the terminal, although `printf` collects the text?

<details><summary>Answers</summary>

1. After a week, nobody reads the output. A new, true remark disappears among 540 old ones.
2. If a miss is very expensive, for example a hole for attackers, and few reports come. Or once, as a search through the whole program by somebody who has the time.
3. If the output goes to a terminal, the library usually writes after each line. If it goes to a file, only after a large piece or at the end.

</details>

## 22.6 From lint to today

### The tool must come at the right moment

**1978.** Stephen Johnson at Bell Labs publishes `lint`. The C compiler of that time was small and trusting, and `lint` took over the strict part [2]. Much of it is in every compiler today.

**2000 to 2010.** Companies sell analyzers for programs with millions of lines. The founders of Coverity later described what surprised them: not the analysis was hard, but everything around it. Which files belong to the program at all? What does this strange compiler accept? And the user who does not understand a message calls it a false alarm [3].

**2014.** At Facebook, Infer runs each night over the whole Android app. The team reads the reports and sends 20 to 30 of them to the developers who know the code best. Almost nothing is repaired. Then they change the place: the same tool now writes its remarks into the *code review*, on average 15 to 20 minutes after somebody has sent a change, and only about problems that the change brings in. Now more than 70% are repaired. The share of false alarms had not changed [5].

<figure>
<img src="../figures/fig22-8.svg" width="680" alt="Nightly list: near 0 percent repaired. In the review: over 70 percent repaired.">
<figcaption><b>Figure 22.8</b> The same tool at two moments. In the review, the author still has the code in the head, and the remark is about the author's own change.</figcaption>
</figure>

**Evidence: medium.** One company tells about its own tool, and two things changed at once: the moment, and that only new problems were shown. But the effect is huge, and Google came to the same conclusion. Its platform Tricorder shows remarks in the review, only for changed lines. There is a button "Not useful". A check with more than 10% such clicks is repaired or switched off. All together, they are at just below 5% [9][10]. Notice their definition. A false alarm is what the *developer* does not want to act on, even if the tool is right. For one check, three quarters of the complaints were only about the words of the message [9].

### Into the language

The strongest static analysis is the one that nobody can switch off: the type system. Rust checks at each compilation who may use a piece of memory and for how long. Memory that is used after it was freed, or by two threads at once, does not compile there. (An index behind the end of an array does. It stops the program when it happens.) In November 2025, Google compared both in Android. In about 5 million lines of Rust, one possible memory vulnerability had been found, before it was released. For C and C++, they had counted about 1,000 per million lines over the years. Their share of all vulnerabilities fell below 20% for the first time [11]. **Evidence: medium.** The difference is far too large for chance, but new code is compared with old code, and the numbers come from those who promote the change.

<figure>
<img src="../figures/fig22-9.svg" width="680" alt="A field of 1,000 dots for C and C++, and a fifth of one dot for Rust.">
<figcaption><b>Figure 22.9</b> Possible memory vulnerabilities in one million lines of Android. On the left, about 1,000 in C and C++ over the years. On the right, 1 in 5 million lines of Rust, so a fifth of a dot.</figcaption>
</figure>

It has its price, and you know it: a sound tool refuses good programs. One has to write them differently, or mark a piece as `unsafe`.

### With language models

A classic tool reads everything, but understands nothing. A language model understands a comment and a name, but it does not read everything reliably. Since 2024, the two are combined: the tool searches, and the model sorts. A study with Tencent from January 2026 used 433 reports about the programs of one large division, 328 of them false. A person needs 10 to 20 minutes for each. The best combinations of classic analysis and a model removed 94 to 98% of the false alarms, for at most 12 US cents per report. The price is hidden in the other number: the best method also threw away 12 to 25% of the *true* reports, depending on the kind of fault [12]. **Evidence: weak.** One company, three kinds of faults, and not yet reviewed by others.

### What a machine may do here

Static analysis and agents fit together well. An agent writes much code, and a check reads much code and never gets tired. So give the agent the command, and make it part of the gate: `make lint` must say nothing.

But look at *how* the remark disappears. The easiest way is always to silence it: a `(void)` before the call, a `NOLINT`, one more exception in the configuration. For the tool, everything is fine then. (With `MUST_USE`, it depends on the compiler. Clang accepts the `(void)`, GCC still warns.) So the configuration and each new exception belong to a human being, as in Chapter 15. A second good task: "Here are 9 remarks. Say for each one whether it is a fault, and show an input that proves it." The input can be checked. An opinion cannot.

### Limits

A tool without remarks says: *these* patterns are not there. It says nothing about wrong results, about missing features, or about what two programs do to each other. It cannot read your specification. Chapter 23 writes one that a machine can read.

And our own checker has seen only what the compiler has compiled. Code for another system, behind `#ifdef`, was never read. Calls through pointers are missing from its lists, too. "No check = no bug", as the people from Coverity put it [3].

## Summary

- Static analysis reads a program without running it. It sees the text, the tree, or the ways through the graph.
- Data-flow analysis carries facts through the graph until nothing changes. A fact can only change in one direction, so it ends.
- No tool can always be right about what programs do. It chooses between false alarms and misses. The question can decide it: "some way" or "every way".
- Tools find faults that need no wish. Of 594 known faults in Java projects, three tools together found 4.5%.
- A program can teach you its own rules: what is nearly always done is probably meant so.
- Few checks, zero remarks, and each exception with a reason. In an old program, freeze the old remarks and refuse new ones.
- Moment and place decide. Reports of the same tool were ignored in a nightly list and obeyed in the review of a change.

## Lab 22. A checker for forgotten results

You write the checker from this chapter. It takes about 110 minutes. Download [lab-22.zip](https://leorium.com/software-engineering/downloads/lab-22.zip) and run `sh run.sh`. 0 of 10 checks pass before you start.

1. **Lost** (10 minutes): `report_lost` prints the calls whose result nobody looks at. The lists of calls and blocks are ready. A script has made them with the graph of the compiler.
2. **Never read** (50 minutes): `report_never_read` follows the values backward, through branches and loops.
3. **The learned rule** (25 minutes): `learn` and `should_look`. Then your checker reads `slot`, and `slot` with its tests.
4. **The judge** (25 minutes): `sheet.c` is a small program with ten interesting reports. Which are faults? And which forgotten result does your checker not see? Write it into `judge.txt`.

If `clang-tidy` is installed, the script also shows what it says about `sheet.c`. Compare: what did it find that yours did not, and the other way around?

<details><summary>Hints</summary>

- Two functions help in part 2: one that takes a set of variables backward over one event, and one that calculates the set at the end of a block from the next blocks.
- `far_around` in `cases/4-loop.flow` needs several rounds. If you stop after two, it fails.
- A call that stores into `x` both *produces* something to check and *ends* the old value of `x`.
- For the learned rule, "stored and never read" also counts as not looked at. So `learn` needs part 2.
- In part 4, ask for each report: what happens if this call fails? Does somebody hear of it later?

</details>

## Quiz 22

1. Why did neither the tests nor the fuzzer find the empty sheet on the door?
2. **Calculate** by hand, "needed on some way": block 4 → 3; block 3 → 2, 0; block 2: read `x`, then `x = f()`, → 3; block 4: `x = g()`. Give the sets at the beginning of each block after each round (order 0, 2, 3, 4). Is something forgotten?
3. Why does the calculation with rounds always end? What would go wrong if a rule could turn "yes" back into "no"?
4. A check gives 60 reports. 45 are true. Later, 30 more faults of the same kind are found by other means. Calculate precision and recall.
5. **Find the flaw.** "Our analyzer is sound and has found nothing. So the program has no faults."
6. The boss wants a list each Monday with all remarks, and a prize for the team with the fewest. What will happen? Propose something better, with a number from this chapter.
7. For each fault, say who finds it first: compiler, clang-tidy with our choice of checks, fuzzer, or only a test with an expected value? (a) `if (a = b)`, (b) the bill rounds down instead of up, (c) a read one place behind an array if the name has 32 letters, (d) the result of `file_save` is ignored.
8. The learned rule found six deviants in curl, and none is a fault. Was the search useless?
9. An agent repairs 14 remarks "result ignored" by writing `(void)` before each call. When is this right?
10. After 10 `if` in a row, how many ways are there? A tool looks at 1,000 ways per second. How long does it need after 30?
11. Choose for a program with 300,000 lines, 15 years old, and five developers: which three steps do you take in the first month?

<details><summary>Answers</summary>

1. The tests always had space on the drive, and nobody had thought of the opposite. The fuzzer sees crashes and broken promises in the code. An exit code of 0 after a lost output looks normal to it.

2. Round 1: block 0 {}, block 2 {x} (after it: block 3, still {}; the assignment removes x, the read adds it), block 3 {x}, block 4 {} (g writes x). Round 2: block 2 the same {x}, but now x is needed at its end. No set changes, so it ends. The result of `f` is read in the next round of the loop, or it is lost at the end: on some way it is read, so there is no report. The same is true for `g`.

3. Each round that changes something turns at least one "no" into "yes", and there are only blocks · variables of them. If "yes" could become "no" again, two blocks could push each other back and forth for ever.

4. Precision 45/60 = 75%. Recall 45/75 = 60%.

5. Sound holds only for one kind of fault, such as "no use after free". It says nothing about other kinds, and nothing about wrong results. Besides, one must know which files and which `#ifdef` it has read.

6. The teams will silence remarks or change the settings. A list outside of the work is ignored: at Facebook, almost none of 20 to 30 selected reports were repaired, but over 70% in the review. So show few checks in the review, only for changed lines.

7. (a) The compiler. (b) Only a test with an expected value. (c) A fuzzer with a sanitizer, perhaps an analyzer if the length is visible. (d) The compiler, thanks to `MUST_USE`.

8. No. For a few minutes of reading, one knows that 9,092 calls contain no obvious fault of this kind. But it says nothing about functions whose result is ignored by most callers.

9. If it is really unimportant, or if the failure is noticed elsewhere, as with `ferror` at the end. Then a sentence with the reason is better than `(void)`. If nobody has looked, the agent has only hidden the remark.

10. 2¹⁰ = 1,024. After 30, there are 2³⁰, about 1.07 billion ways, and at 1,000 per second this takes about 12 days.

11. For example: try the checks on the whole program and choose few with many true reports; freeze what is there as a baseline, and let the build refuse new remarks; show them in the review. Do not repair 15 years at once.

If you missed question 2 or 3, reread Section 22.2. For questions 4, 5, and 7, reread Section 22.3, for questions 8 and 10, Section 22.4, for questions 1, 9, and 11, Section 22.5, and for question 6, Section 22.6.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| static analysis | 靜態分析 | false positive, false alarm | 偽陽性、誤報 |
| syntax tree | 語法樹 | false negative, miss | 偽陰性、漏報 |
| control-flow graph | 控制流程圖 | precision, recall | 精確率、召回率 |
| data-flow analysis | 資料流分析 | baseline | 基準線 |
| sound | 健全的 | formatter | 格式化工具 |

## References

1. A. Langley, ["Apple's SSL/TLS bug"](https://www.imperialviolet.org/2014/02/22/applebug.html), February 22, 2014.
2. S. C. Johnson, ["Lint, a C Program Checker"](https://wolfram.schneider.org/bsd/7thEdManVol2/lint/lint.html), Bell Laboratories, 1978.
3. A. Bessey and others, ["A Few Billion Lines of Code Later: Using Static Analysis to Find Bugs in the Real World"](https://web.stanford.edu/~engler/BLOC-coverity.pdf), Communications of the ACM, February 2010.
4. A. Habib and M. Pradel, ["How Many of All Bugs Do We Find? A Study of Static Bug Detectors"](https://software-lab.org/publications/ase2018_static_bug_detectors_study.pdf), ASE 2018.
5. D. Distefano, M. Fähndrich, F. Logozzo, and P. W. O'Hearn, ["Scaling Static Analyses at Facebook"](https://discovery.ucl.ac.uk/10084236/), Communications of the ACM, August 2019.
6. D. Engler, D. Y. Chen, S. Hallem, A. Chou, and B. Chelf, ["Bugs as Deviant Behavior"](https://web.stanford.edu/~engler/deviant-sosp-01.pdf), SOSP 2001.
7. LLVM project, ["cert-err33-c"](https://clang.llvm.org/extra/clang-tidy/checks/cert/err33-c.html), documentation of clang-tidy, read in December 2026.
8. sunfishcode, ["Bugs in Hello World"](https://blog.sunfishcode.online/bugs-in-hello-world/), 2022.
9. C. Sadowski, J. van Gogh, C. Jaspan, E. Söderberg, and C. Winter, ["Tricorder: Building a Program Analysis Ecosystem"](https://research.google.com/pubs/archive/43322.pdf), ICSE 2015.
10. C. Sadowski, ["Static Analysis"](https://abseil.io/resources/swe-book/html/ch20.html), Chapter 20 of *Software Engineering at Google*, O'Reilly, 2020.
11. J. Vander Stoep, ["Rust in Android: move fast and fix things"](https://security.googleblog.com/2025/11/rust-in-android-move-fast-fix-things.html), Google, November 13, 2025.
12. X. Du, J. Feng, Y. Zou, and others, ["Reducing False Positives in Static Bug Detection with LLMs"](https://arxiv.org/abs/2601.18844), preprint, January 2026.
