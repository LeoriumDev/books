# Chapter 7. Testing

Ana wants to cancel a booking for the 12th of April. She types the day after the word `cancel`:

```text
$ ./slot cancel 12.4.2027
canceled: number 12
```

Booking number 12 belonged to somebody else, on another day. The program read the text up to the first point, found a number, and did its work.

Each version of `slot` was tried before somebody else got it, also the newest one, 0.4, which Ana does not have yet. Mina typed a few commands, saw the right answers, and was satisfied. The commands that would have gone wrong did not come to mind. Nobody types what they do not think of. This chapter is about thinking of them in a systematic way, and about letting the machine repeat it all after every change.

By the end of the chapter you should be able to:

- write a test that fails for one clear reason, and say where its expected answer comes from;
- find the few cases that matter among millions, with classes and borders;
- test what happens when the disk is full, without filling a disk;
- say what a coverage number tells you, and what it does not;
- find out why a test fails only sometimes, and repair the cause.

You need Chapters 5 and 6. A test compares a contract with what the program really does. And you can test a part alone only if it *is* a part.

## 7.1 What a test can show

### Five faults in version 0.4

Version 0.4 had passed 300 random commands in Chapter 6. That test only asked whether it behaves *like version 0.3.1*. We now ask whether it behaves *well*, and look at places where people make mistakes. An afternoon later, we know this:

<figure>
<img src="../figures/fig7-1.svg" width="680" alt="Five faults. cancel 12.4.2027: meant the booking on that day, but it cancels number 12. book ... 9pm 11pm: meant in the evening, but it books 9 to 11 in the morning. repeat ... 9999-12-31: meant until the last day, but it stops with an assertion. the disk is full: meant the old bookings stay, but it all bookings are gone. two book at once: meant two bookings, but it sometimes, one is lost.">
<figcaption><b>Figure 7.1</b> Five faults of version 0.4. Each one had been there for weeks. In the last two, Ana loses bookings that she has already made.</figcaption>
</figure>

Three words help to keep apart what is often mixed up. A person makes a *mistake*. It leaves a **fault** in the program, a wrong or missing piece of code. When the fault is executed under the right conditions, users see a **failure**, a wrong behavior. The fault in `cancel` sat there for three months. The failure came on the day when somebody typed a date. "Bug" can mean any of the three, so we use it seldom.

A test tries to turn faults into failures *before* the users do. That gives it a strange goal: a good test is one that has a chance to fail.

### The limit

In Chapter 5, we tried all pairs of times and *proved* one line right. For `slot`, that is hopeless. With 26 letters and up to 31 places, there are about 10⁴⁴ names. A machine that tries a billion per second would need far longer than the age of the universe. In 1970, Edsger Dijkstra put it into a sentence that every programmer knows: testing can show that there are faults, but never that there are none [1].

This is true, and it is often used as an excuse. The practical question is another one. Of all possible inputs, we can try perhaps a thousand. *Which thousand?*

### Check yourself

1. In Figure 7.1, a booking gets lost when two people book at once. Which is the fault, and which is the failure?
2. Your test has never failed since it was written two years ago. Is this good?

<details><summary>Answers</summary>

1. The failure is that one booking is missing, although the program said "booked". The fault is in the design: the program reads the file, changes the list, and writes the file, and between reading and writing nothing keeps another one from doing the same. (Section 7.6 shows it.)
2. You cannot know. Either the code has always been right, or the test cannot fail at all. Break the code on purpose for a minute and see whether the test notices. Chapter 8 does this by machine.

</details>

## 7.2 A test, piece by piece

### Three parts

Here is a test of `store`, from version 0.4.1. The helper `add` fills a `struct booking` and calls `store_add`:

```c
static void taken_only_in_this_room_on_this_day(void) {
    fresh();
    CHECK(add("green", "2027-04-12", 9, 11) > 0);
    CHECK(add("green", "2027-04-12", 10, 12) == STORE_TAKEN);
    CHECK(add("green", "2027-04-12", 11, 12) > 0);
    CHECK(add("blue", "2027-04-12", 10, 12) > 0);
    CHECK(add("green", "2027-04-13", 10, 12) > 0);
}
```

Each test has three parts. It brings the world into a **known state** (`fresh()`: an empty store). It **does** something. It **compares** the result with an expected one. The name says what is true if it passes, so that a failure can be read without opening the code.

The tools for this are few. `CHECK` is a macro, a text that the preprocessor replaces before compiling. It passes on the condition, its own text, and the place:

```c
/* What a test needs: CHECK(something that should be true), and a report at the end. */
#include <stdbool.h>
#include <stdio.h>

static int checks, failed;

static void check(bool good, const char *what, const char *file, int line) {
    checks++;
    if (good) return;
    failed++;
    printf("%s:%d: not true: %s\n", file, line, what);
}

#define CHECK(x) check((x), #x, __FILE__, __LINE__)

/* The exit code of the program: 0 only if every check was good. */
static int report(const char *name) {
    printf("%s: %d checks, %d failed\n", name, checks, failed);
    return failed != 0;
}

```

`#x` makes a string of the condition, and so the failure says what was not true. The program goes on after a failure and shows the others, too. At the end, its exit code is 0 only if all checks were good. That is how `make` and every other tool learns the result. For C and for all other common languages, there are ready frameworks with the same three ideas, a check, a runner, and a report. A test like this, of one part alone, is called a **unit test**.

<figure>
<img src="../figures/fig7-2.svg" width="680" alt="A known state: green is booked from 9 to 11. One action: add green from 10 to 12. A comparison: the contract says taken, the program says taken, so the test passes.">
<figcaption><b>Figure 7.2</b> One test. If the state at the beginning is not known, or the expected answer comes from the program itself, the comparison means nothing.</figcaption>
</figure>

### Where does the expected answer come from?

The part of a test that knows the right answer is called its **oracle**. This is where most bad tests go wrong. It is easy to run the program, copy what it prints, and call it "expected". If the program is wrong, the test now protects the fault.

Good oracles, from strong to weak: the contract ("touching is allowed"), an example that Ana has confirmed, a second program that does the same in a simpler way, an earlier version. The last one finds only changes. That is useful when you want no change, as in Chapter 6, and this is what it is for.

### Independent tests

Every test that uses the store begins by bringing it into a known state, usually with `fresh()`. Why not go on with what the last test left? It would be shorter. But then test 7 passes only after test 6. If test 3 fails, all others fail as well, and you search in the wrong place. And one day, somebody runs test 7 alone.

For this, `store_open` got a small change in version 0.4.1: it now forgets what it knew. Before, it could be called only once in the life of a program. That is a common experience. *What is hard to test is often hard to use.* A hidden state that nobody can reset, a clock that nobody can set, a function that does five things at once: the first test is the first user that complains.

### Check yourself

1. A test calls `add("green", "2027-04-12", 9, 11)` and checks that the result is `1`. What does it demand too much?
2. What is wrong with `CHECK(read_time("9:30") == 9 * 60 + 30 && read_time("x") == -1);`?

<details><summary>Answers</summary>

1. The contract promises "higher than all others", not that numbers begin with 1. A store that begins with 1000 is right, too, and this test would reject it. (The test of the whole program may demand "number 1", if Ana has asked for it.)
2. It is one check for two facts. If it fails, you do not know which. Write two.

</details>

## 7.3 Which cases?

### Classes

`read_time` gets a text and returns minutes, or -1. There are endless texts. But the contract treats most of them alike. If it works for `9` and `10`, it will hardly fail for `11`. So divide the inputs into **classes** in which you expect the same behavior, and take one or two from each. This is called **equivalence partitioning**.

Classes come from the contract, *and* from thinking about how the code might be wrong. For `read_time`: a full hour with one digit or two, with `:00`, with `:30`, other minutes, a number that is too large, no number at all, and something behind a good beginning. The last class found the fault:

```text
$ ./slot book green 2027-04-12 9pm 11pm Ana
booked: number 1
```

The room was booked from 9 to 11 in the *morning*. `sscanf` had read the 9 and stopped at the `p`, content.

### Borders

Faults like to sit at the edges of classes. `<` instead of `<=`, a loop that runs once too often, an array that is one too short. In the middle, both versions do the same. Only at the border, they differ:

<figure>
<img src="../figures/fig7-3.svg" width="680" alt="The line of hours. Below 0: refused, test -1. From 0:00 to 24:00: allowed, test 0, 9 and 24. Above: refused, test 24:30 and 25.">
<figcaption><b>Figure 7.3</b> The hours as a line. Take the last value inside and the first one outside at each end. A program with <code>&lt; 24</code> instead of <code>&lt;= 24</code> passes every test except the one at 24.</figcaption>
</figure>

So test **boundary values**: the last one that is allowed, and the first one that is not. For names in `slot`: 31 letters and 32, and 0. For the list: empty, one element, full. And for days: what is the last day of all?

```text
$ ./slot repeat green 9999-12-28 9 10 Ana 9999-12-31
Assertion failed: (good(b)), function store_add, file store.c, line 46.
```

One week after `9999-12-28` begins the year 10000. It needs eleven letters, and the array has space for ten and the end. Only the assertion of Chapter 5 made this visible. Nobody will book a room in the year 9999. But the same fault, with two digits for the year, cost the world billions before the year 2000. Version 0.4.1 allows the years 2000 to 2999. This has a price, since it also refuses an old file with any other year in it. Mina has looked: in Ana's file, there is none. The last two lines below test both sides of both borders.

Here are the tests for days. For each line, ask: which wrong program would pass all others and fail here?

```c
static void days(void) {
    CHECK(is_day("2027-03-01"));
    CHECK(is_day("2028-02-29"));        /* a leap year */
    CHECK(!is_day("2027-02-29"));
    CHECK(!is_day("2100-02-29"));       /* no leap year, although 2100 can be divided by 4 */
    CHECK(is_day("2400-02-29"));
    CHECK(!is_day("2027-04-31"));
    CHECK(!is_day("2027-13-01"));
    CHECK(!is_day("2027-00-10"));
    CHECK(!is_day("2027-03-00"));
    CHECK(!is_day("2027-3-1"));         /* the zeros matter: days are compared like words */
    CHECK(!is_day("2027-03-01x"));
    CHECK(!is_day("1999-12-31") && is_day("2000-01-01"));
    CHECK(is_day("2999-12-31") && !is_day("3000-01-01"));
    CHECK(!is_day(""));
}
```

### Combinations

`book` has five arguments. With only three classes for each, there are 3⁵ = 243 combinations. Mostly, you can test each argument alone, with good values for the rest. Then 11 tests are enough: one with all good, and two bad classes for each of the five. This finds every fault that depends on *one* argument.

Some faults need two: a booking that ends at 24:00 *and* on the last day of the month. For this, tools choose sets in which each *pair* of classes appears at least once. For five arguments with three classes, 11 to 15 tests cover all pairs, instead of 243.

### When things go wrong

Look at your own programs, and you will find many tests of good input, a few of bad input, and none of a full disk. Ding Yuan and others read 198 reports about failures of large distributed systems, in which 48 brought down the whole system or lost data [2].

<figure>
<img src="../figures/fig7-4.svg" width="680" alt="48 catastrophic failures as squares. 92 percent, 44 of them: a small error was noticed and handled wrongly. 58 percent, 28 of them: a simple test of the error handling would have found it. 8 percent, 4: other causes.">
<figcaption><b>Figure 7.4</b> The 48 catastrophic failures. Almost always, something small went wrong first, the program <em>noticed</em> it, and then reacted wrongly. For more than half, a simple test of the reaction would have been enough.</figcaption>
</figure>

The first error was harmless and expected: a machine did not answer, a file was missing. The code that should have dealt with it did the wrong thing. In a third of the 48 cases, the mistake was trivial: the code was empty, or only wrote a line into a log, or had a comment that said "TODO".

**Evidence: medium.** One careful study of five systems. All were distributed, and the reports were chosen from those that users had written. How far it holds for a program on a single machine is open. But our own fourth fault is of this kind.

So put these on your list for every function that can fail: *what if it does?*

### Check yourself

1. Choose test cases for `is_free(room, day, from, to)` with one booking from 9:00 to 11:00 in the list. How many do you need?
2. A discount applies "from 10 pieces". Which values do you test?

<details><summary>Answers</summary>

1. For the times: before without touching, touching at 9:00, overlapping the beginning, inside, equal, around, overlapping the end, touching at 11:00, after. That is 9, and a few can be left out (equal and inside are close). Then the same time in another room, and on another day: 11 in all.
2. 9 and 10. Also 0 and 1, if they are special, and a very large number if the total could overflow. 11 tells nothing that 10 did not.

</details>

## 7.4 How much is enough?

### Coverage

You cannot see from a list of tests what is missing. A tool can show at least which lines no test has ever run. The compiler adds a counter to each piece of the program, and afterward you see the lines with a zero. This is **line coverage**. **Branch coverage** counts, for each decision, whether it went both ways.

A line that no test runs is surely untested. That is worth knowing. What about the other direction? We wrote a second test program for `when.c`. It calls every function once or twice and checks *one* result:

<figure>
<img src="../figures/fig7-5.svg" width="680" alt="Weak tests with 1 check and real tests with 41 checks. Lines covered: 100 and 100 percent. Branches: 54 and 89 percent. Planted faults found: 0 of 7 and 7 of 7.">
<figcaption><b>Figure 7.5</b> Both test programs run every line of <code>when.c</code>. We put seven faults into the file, one at a time. The real tests found all of them, the weak ones none.</figcaption>
</figure>

*Covered* means executed, not checked. A program that is told "at least 80%" can reach it without looking at any result. And a single line can hide much. A single valid day runs this one, for example one in March:

```c
bool leap = (year % 4 == 0 && year % 100 != 0) || year % 400 == 0;
```

To see that it is right, you need at least four years: 2027, 2028, 2100, and 2400. A stricter measure asks for something like this: for each *condition* in a decision, two tests in which only this condition matters, and the result changes. It is called **MC/DC** and is required for the most critical software in airplanes.

### What studies say

Laura Inozemtseva and Reid Holmes made 31,000 sets of tests for five large Java programs, and compared their coverage with the share of planted faults that they found [3]. Sets with more coverage found more. But they were also larger. Among sets of the *same size*, the connection was only low to moderate. A later study, with Holmes among its authors, objected that size cannot be treated like this [4]. A test set grows *because* somebody wants more coverage. And tests that were chosen to reach more of the code found more than the same number chosen by chance.

**Evidence: disputed.** What the number says about a set of tests is open. As a *guide* it is useful: it shows what is not tested, and so where the next test should go. As a goal for people, it invites tests like our weak one.

### A program that goes all the way

SQLite is a small database in a library. It runs in every phone and browser. Its authors describe how they test it [5]: 156,000 lines of C, and 590 times as many lines of tests. Every branch is taken both ways, and MC/DC is reached, too. Tests let every single request for memory fail, one after the other, and then every write to the disk. They cut the power in simulation. Before each release, all of this runs for many hours.

Is this right for you? The cost of a failure decides. A fault in SQLite reaches billions of devices, and most of them cannot be updated quickly. A fault in `slot` costs Ana a phone call. A sensible order for most programs is: first the contract and its borders, then the errors, then look at the coverage to find what you forgot. Stop when the next test would tell you nothing new.

### Check yourself

1. A team has 92% line coverage. Name two things that you would look at before you trust the tests.
2. In `store.c`, no test in `store_test.c` runs the line of `store_save` that notices a failed write. Which test in this chapter does?

<details><summary>Answers</summary>

1. What the missing 8% are: often it is the error handling. And whether tests check results: open a few, or plant a fault and see. Also how many are switched off or are repeated until they pass.
2. The one in `slot_test.sh` that lets no file grow, in the next section.

</details>

## 7.5 Small and large tests

### Three sizes

`when_test` calls functions directly. `store_test` uses real files. `slot_test.sh` starts the program, as Ana does:

```sh
# expect EXITCODE "OUTPUT" ARGUMENTS...
expect() {
    code=$1; want=$2; shift 2
    got=$("$slot" "$@" 2>&1); c=$?; checks=$((checks + 1))
    if [ $c != "$code" ] || [ "$got" != "$want" ]; then failed=$((failed + 1)); echo "slot $*: expected $code \"$want\", got $c \"$got\""; fi
}

rm -rf bookings.txt
expect 0 "booked: number 1" book green 2027-04-12 9 11 Ana
expect 1 "sorry, green is taken" book green 2027-04-12 10 12 Lou
expect 1 "not a valid time" book green 2027-04-12 9pm 10 Lou
expect 1 "not a number: 1.4.2027" cancel 1.4.2027
expect 0 "  1  2027-04-12   9:00-11:00  green    Ana" list 2027-04-12
```

It is the only one that can notice that `cancel 1.4.2027` was understood wrongly, because the fault was in `slot.c`, between the parts. Against version 0.4, it fails eight times:

```text
$ sh slot_test.sh ./slot-0.4
slot book green 2027-04-12 9pm 10 Lou: expected 1 "not a valid time", got 1 "sorry, green is taken"
slot cancel 1.4.2027: expected 1 "not a number: 1.4.2027", got 0 "canceled: number 1"
slot list 2027-04-12: expected 0 "  1  2027-04-12   9:00-11:00  green    Ana", got 0 ""
slot repeat green 2027-04-05 10 12 Lou 2027-04-19: expected 0 "taken:  2027-04-12
booked: 2 days, numbers 2 to 3", got 0 "booked: 3 days, numbers 1 to 3"
slot list 2027-04-12: expected 0 "", got 0 "  2  2027-04-12  10:00-12:00  green    Lou"
slot repeat green 9999-12-28 9 10 Ana 9999-12-31: expected 1 "not a valid day", got 134 "Assertion failed: ...
disk full: the old bookings are gone
slot list 2027-04-12: expected 1 "the bookings cannot be read. Nothing is changed.", got 0 ""
slot: 17 checks, 8 failed

```

Not every line shows a new cause. The third, fourth, and fifth only follow from the second: booking 1 is gone, so later answers differ. That is the price of a long story in one test, and the reason why we usually keep tests independent.

Large tests are close to what users see. But they are slow, their failures are hard to read, and they depend on more things. At Google, two questions are kept apart [6]. The **size** of a test says what it may *use*. A small test runs in one process, without files, network, or waiting. A medium one may use several processes on one machine. A large one may use many machines. The **scope** says how much code it *checks*: one part (unit test), a few parts together (**integration test**), or the whole system from end to end. Our `slot_test.sh` is of medium size, and its scope is everything.

<figure>
<img src="../figures/fig7-6.svg" width="680" alt="The pyramid: 5 percent tests of the whole system, 15 percent of some parts together, 80 percent of one part. For slot: 17 checks of the whole program in 0.3 seconds, 30 checks of the store with files, 41 checks of when in 0.02 seconds.">
<figcaption><b>Figure 7.6</b> The usual pyramid: many tests with a narrow scope, few of the whole system. The shares are Google's rough goal. On the right, the tests of <code>slot</code>, with the time that they took on our machine.</figcaption>
</figure>

**Evidence: opinion.** The pyramid is the experience of many teams, not a measured law. If the difficult part of your program lies between the parts, you need more tests there. The question behind it is always the same: *what is the smallest test that can still notice this fault?*

### A stand-in

How do you test what `slot` does when the disk is full? You could fill the disk. It is easier to forbid a program to write. The shell can set a limit for the size of all files:

```sh
# A full disk: no file of this shell and its programs can get longer than 0 bytes. Ana's old bookings must survive that.
before=$(cat bookings.txt)
got=$(trap '' XFSZ; ulimit -f 0; "$slot" book green 2027-04-13 9 11 Ana 2>&1); c=$?; checks=$((checks + 1))
case "$c $got" in "1 cannot keep the bookings"*) ;; *) failed=$((failed + 1)); echo "disk full: got $c \"$got\"";; esac
checks=$((checks + 1)); if [ "$(cat bookings.txt)" != "$before" ]; then failed=$((failed + 1)); echo "disk full: the old bookings are gone"; fi
```

Version 0.4 passed the first check and failed the second. It said politely that it could not keep the new booking. But `fopen` with `"w"` had already emptied the file, and *all old bookings were gone*. This is the fourth fault of Figure 7.1, exactly of the kind that Yuan found. The program noticed the error and reacted wrongly. Version 0.4.1 writes to a second file, and only a complete one takes the place of the first:

```c
/* Write everything into a new file first. Only when that has worked does it take the place of the old one. */
bool store_save(void) {
    assert(valid());
    FILE *f = fopen(NEW, "w");
    if (!f) return false;
    for (int i = 0; i < count; i++)
        fprintf(f, "%d %s %d %d %s %s\n", all[i].id, all[i].day, all[i].from, all[i].to, all[i].room, all[i].name);
    bool written = !ferror(f);
    if (fclose(f) != 0) written = false;
    return written && rename(NEW, DATA) == 0;
}
```

But what if the store is full after the second of seven weeks? Then `repeat` must save nothing. To see this with the real store, a test must first add 9,998 bookings. There is an easier way. `slot.c` knows only `store.h`. So we can link it with another store, one that does what the *test* needs:

```c
/* A stand-in for store.c. It has space for two bookings, and prints when it is asked to save. */
#include <stdio.h>
#include "store.h"

static int added;

bool store_open(void) { return true; }
bool store_word(const char *text) { return text[0] != 0; }
int store_add(const struct booking *b) { (void)b; return added < 2 ? ++added : STORE_FULL; }
bool store_cancel(int id) { return id == 1; }
const struct booking *store_next(const char *day, int after) { (void)day; (void)after; return NULL; }
bool store_save(void) { printf("[save]\n"); return false; }
```

```bash
cc -std=c17 -o slot-fake slot.c fake_store.c when.c
```

```text
$ ./slot-fake repeat green 2027-04-12 9 10 Ana 2027-05-30
no more space, nothing is booked
$ ./slot-fake book green 2027-04-12 9 10 Ana
[save]
cannot keep the bookings: ...

```

The first command prints no `[save]`: right. The second shows what Ana sees when saving fails. Such a stand-in is called a **test double**, and one like this, with a simple life of its own, a **fake**.

<figure>
<img src="../figures/fig7-7.svg" width="680" alt="slot.o uses store.h. Behind it stands either store.o with the real file, or fake_store.o, which has space for two bookings and cannot save.">
<figcaption><b>Figure 7.7</b> The border of Chapter 6 pays again. <code>slot.o</code> is the same file in both programs. Behind the header, there is once the real store, once an obedient one.</figcaption>
</figure>

The price is that a fake can be wrong. Ours accepts names with spaces, the real one does not. A test with it says "`slot` works, *if* the store behaves like this". Use doubles for what is slow, random, or hard to provoke: the clock, the network, a payment, a full disk. For the rest, take the real thing.

### Check yourself

1. Where would you test each of these? (a) A year that is no leap year. (b) `list` prints times as `9:00`, not `540`. (c) After a restart, the bookings are still there.
2. A test replaces *all* parts around one function with doubles, and checks that the function calls them in the right order. What can go wrong?

<details><summary>Answers</summary>

1. (a) Small, `when_test`. (b) The printing is in `slot.c`, so a test of the program. (c) `store_test`, by saving and opening again, and once in the test of the program, which does it at each command anyway.
2. It repeats the code instead of the contract. If you improve the function, the test fails although nothing is wrong. And if the real parts behave differently from the doubles, it passes although all is wrong.

</details>

## 7.6 Tests that fail sometimes

### A test that is right

Two people book two different rooms at the same moment. We wrote a test for this: start both programs, wait, count the lines of the file. There should be two. We ran it 100 times, and sometimes there was one. The next day, all was green.

A test that passes and fails with the same code is called **flaky**. The first reaction is always the same: "run it again, it is only the test". But look at what happens:

<figure>
<img src="../figures/fig7-8.svg" width="680" alt="Time from left to right. Ana's program reads the file, empty, adds green, writes 1 green. Lou's program reads the file before Ana's has written, also empty, adds blue, and writes 1 blue. The file has only blue at the end.">
<figcaption><b>Figure 7.8</b> Both programs read the file before either has written it. The second one writes what it knows, and Ana's booking is lost. Whether it happens depends on a few thousandths of a second.</figcaption>
</figure>

The test was right, and the fault is in `slot`. It is a **race**: the result depends on who is faster.

Then we looked more closely, and it was worse. A test that counts lines asks too little. We now ask for each person: did the program say "booked", and is this name in the file? In 500 pairs, 56 bookings were confirmed and not there. Nearly every time, the *other* person got an error message, and *their* booking was in the file. So the count looked right. The cause is a second race. Both programs write to the same new file, `bookings.new`. The second one empties it and writes its own bookings, and the first one gives this file its final name and says "booked".

 For both, the repair is the same: only one program at a time may read, change, and write. Ana's program is used by one person at a desk, so we leave it and write it down. In Chapter 19, `slot` becomes a server, and the race must go.

### Tests that are wrong

Often the cause *is* in the test. Qingzhou Luo and others read 201 repairs of flaky tests in open source projects [7]. Among the 161 whose cause was clear, three kinds stood out:

- **Waiting** (45%). The test starts something, sleeps for one second, and checks. On a busy machine, one second is not enough. Better: ask again and again until it is ready, with a generous limit.
- **Races** (20%), as above, in the test or in the program.
- **Order** (12%). A test needs what another one has left, or stumbles over it. That is why each of ours begins with `fresh()`.

The rest are the usual sources of chance: the clock, random numbers, the network, the order of elements in a hash table, memory that nobody has set. In the lab, you repair a test that asks for the time. It fails whenever somebody runs it in the last minutes of an hour.

For all of them, the repair has the same shape. *Take the source of chance out of the code and pass it in from outside.* A function that asks the clock can be tested only now. A function that *gets* the time can be tested for every minute of the year.

### Why it matters more with many tests

Assume that each test fails falsely only once in 1,000 runs. With 10 tests, you hardly notice.

<figure>
<img src="../figures/fig7-9.svg" width="680" alt="Share of runs with at least one false failure, each test 1 in 1,000: 10 tests 1 percent, 100 tests 10 percent, 1,000 tests 63 percent, 5,000 tests 99 percent.">
<figcaption><b>Figure 7.9</b> How often is at least one test red without a reason, if each one fails falsely once in 1,000 runs? With 1,000 tests, in 63 of 100 runs. With 5,000, it is almost always red.</figcaption>
</figure>

Google reported in 2016 that about 1.5% of all its test runs gave a flaky result. When a test that had passed began to fail, the cause was a flaky one in 84% of the cases [8]. These are a company's own numbers, but the consequence is easy to believe: people stop looking. A red light that is usually wrong is worse than none, because the real failures hide behind it.

Repeating a failed test up to three times makes the light green. It is cheap, and it hides exactly those faults that happen seldom, such as our race. If you do it, count the repetitions, and give each flaky test a person and a date.

### Check yourself

1. A test fails in 2 of 100 runs because of a real race. The system repeats failed tests up to twice more. How often will you see a red light?
2. A test checks that a report has today's date. It fails about once a month, always at night. Why?

<details><summary>Answers</summary>

1. Only if it fails three times in a row: 0.02³ = 0.000008, so 8 times in a million runs. The race is still there for your users, in 2 of 100 cases.
2. The program and the test ask the clock separately. If midnight lies between, they get two different days. Pass the day to both.

</details>

## 7.7 When to write them, and what teams do

### First the test?

In the style of **test-driven development** (TDD), you write a test before the code. It fails. You write just enough code to make it pass. Then you clean up, and all tests must still pass. One round takes a few minutes. Kent Beck made it popular around 2000.

Many who work like this love it. The first thing you write is how a function will be *used*, and each test has been seen to fail once. Does it also give fewer faults? Davide Fucci and others watched 39 professionals solve tasks, some with the test first, some with the code first [9]. The order had no important influence. What went together with better results was working in *small, even steps*.

**Evidence: disputed.** Other studies in companies found fewer faults with TDD, and more time. But the teams knew what was compared, and often other things differed, too.

One situation has a clear answer. **When you repair a fault, write the test first.** You see it fail, so you know that it catches the fault. Then you repair, and see it pass. All repairs in version 0.4.1 were made this way. Such a test is called a **regression test**: it makes sure that the fault does not come back.

### From trying to machines

<figure>
<img src="../figures/fig7-10.svg" width="680" alt="1970 Dijkstra: tests cannot prove. 1979 Myers: classes and borders in a book, testers at the end. 1990s SUnit and JUnit: programmers write tests as code. 2005 Google's web server: no change without a test. 2010s: machines run them at every change.">
<figcaption><b>Figure 7.10</b> Who tests, and when? Classes and borders are from the 1970s. What changed since then is that the programmers themselves write the tests, and a machine runs them all the time.</figcaption>
</figure>

In 1979, Glenford Myers wrote the first well-known book about testing [10]. Classes, borders, and the idea that a test should *want* to fail are in it. Testing was a phase at the end, often done by other people. In the 1990s, Kent Beck wrote a small framework for the language Smalltalk, and with Erich Gamma one for Java, JUnit. From then on, tests were code, next to the code.

Today, most teams run all small tests at every change, before anybody else sees it. Google has told how that began with one of its most important programs, the web server behind the search [6]. In 2005, it was so hard to change that most releases had to be taken back. Then the team made a rule: no change without a test. Within a year, the number of emergency releases halved, although there were more changes than ever. It is a story from the company itself, without a comparison group. But it says what the main benefit is. It is not that tests find faults. It is that people *dare to change* the code.

### What a machine may do here

Writing tests is the task that many people give to coding agents first. Agents are fast at it and do not get bored. Ask for the classes and borders of a contract as a table, and you will often find a case that you had not thought of. Let them write the fakes and the long lists.

Then read the tests more carefully than any other code. An agent that sees the program tends to take its output as the expected answer, so the tests confirm the faults. Give it the *contract*, and if possible not the body. If a test fails, an agent may "repair" the test, or weaken the check, until all is green. Say that tests must not be changed without telling you, and look at that part of the difference first. A good question for each new test is the one from Section 7.3: which wrong program would it catch? Plant that fault and see.

### Limits

Tests with examples check what somebody thought of. Chapter 8 lets the machine invent the examples, Chapter 21 lets it search for crashes. Tests say little about speed under load, about security, and about whether Ana finds the button. And a test costs something for its whole life: it must be read, repaired, and run. Delete those that nobody can explain.

## Summary

- A mistake leaves a fault, and a fault can become a failure. A test tries to make that happen before the users do.
- Known state, one action, a comparison. The expected answer comes from the contract, not from the program.
- Divide inputs into classes, and test the borders between them. Test every reaction to an error.
- Coverage shows what is not tested. It does not show that something is.
- Take the smallest test that can still notice the fault. Replace what is slow or random with a stand-in.
- A flaky test has a cause, in the test or in the program. Take time and chance out of the code and pass them in.
- For each fault that you repair, write the failing test first.

## Lab 7. Tests that bite

In the first part you write tests, and 16 wrong programs try to slip through. In the second you repair a test that fails about once in twelve runs. It takes about 100 minutes. Download [lab-07.zip](https://leorium.com/software-engineering/downloads/lab-07.zip) and run `sh run.sh`. 3 of 27 checks pass before you start.

1. **Read the contract** (10 minutes): `queue.h`, the waiting list for a room that is taken. For each sentence, write down the classes and borders on paper.
2. **`queue_test.c`** (45 minutes). Your tests must pass with two right programs, which are built in different ways, and fail with 16 wrong ones. All are compiled with the sanitizers, so a program that damages memory fails by itself, *if* a test leads it there.
3. **`remind_test.c`** (30 minutes). When does it fail, and why? Change `remind.c`, its header, its test, and `main.c`, so that the time comes from outside: `bool reminder_due(int from, int now);`. Then test the borders: five wrong reminders wait.
4. **Look back** (15 minutes). Which wrong versions did you find only after the script told you about them? To which class did they belong?

Do not read the folder `versions` before the end. The script tells you only the number of a wrong version that got through.

<details><summary>Hints</summary>

- The contract has nine or ten separate promises. Is there a test for each?
- Borders: empty, one, two, many. First, middle, last. 30 letters and 31.
- "Nothing changes" and "all others keep their order" are promises, too.
- "There can be several lists at the same time."

</details>

## Quiz 7

Work on paper. Plan 60 minutes.

1. Mistake, fault, or failure? (a) Ana's screen shows a wrong total. (b) A programmer believes that February always has 28 days. (c) Line 40 says `<=` instead of `<`, but no user has noticed anything.
2. Choose test values for a password rule: "8 to 64 characters, at least one digit". Say which class each value stands for.
3. A test calls a function 50 times and has no check. Is it worth anything? What if it runs with AddressSanitizer?
4. Two test programs have 100% line coverage of the same file. One finds 9 of 10 planted faults, the other 3. Give two reasons how that is possible.
5. **Calculate.** A company has 4,000 tests, and each fails falsely once in 2,000 runs. In how many of 100 runs is everything green, if the code is right? How good must each test be so that it is 95 of 100?
6. **Find the cause.** A test passes when it runs alone, and fails when all tests run. Another one passes only when all tests run. Explain both.
7. **Compare.** To test a program that sends mail, you can (a) send real mail to a test address, (b) use a fake that stores the mails in a list, or (c) run a small mail server on your own machine. Which faults does each find, and what does it cost?
8. **Find the flaw.** "To be sure that the export is right, we compare it with the file from last week. If it differs, we look at it and accept the new one."
9. **Design.** `slot` gets a new command: `slot free ROOM DAY LENGTH FROM` prints the first time, not before FROM, at which the room is free for so long. Write a list of test cases, each with the wrong program that it would catch. Which size has each test?
10. **Judge.** Your team wants the rule "no change is accepted if line coverage falls below 85%". Give one good effect, one bad effect, and a better rule.
11. **Order.** You have two hours for testing a program of 3,000 lines that has no tests, before a change next week. What do you do first?
12. **Refute or defend.** "We found 40 faults with our tests last month, and only 10 this month. The program is getting better."

<details><summary>Answers</summary>

1. (a) Failure. (b) Mistake. (c) Fault, without a failure so far.

2. For example: 7 characters with a digit (too short, border), 8 with a digit (good, border), 64 (good, border), 65 (too long, border), 10 without a digit (class "no digit"), 0 characters. Perhaps also a digit at the first and at the last place, and letters such as `ü`, which may count as one character or two bytes.

3. A little: it fails if the program crashes or never ends. With the sanitizer, it is worth more, since every wrong memory access is a check. It still says nothing about right results.

4. The second may run lines without checking results. Or it checks, but with values from the middle of a class, where the faults do not show: a line that is run once with `9` is covered.

5. (1 − 1/2,000)^4,000 = e^−2 = 13.5%, so 13 or 14 of 100. For 95%: p must satisfy (1 − p)^4,000 = 0.95, so p = 0.0513 / 4,000 = 1.3 in 100,000. Each test may fail falsely once in about 78,000 runs.

6. The first is disturbed by something that another test leaves behind: a file, a global variable, an open port. The second *needs* something that another one leaves behind. The cause is the same: state that is shared and not brought to a known value at the beginning.

7. (a) Finds everything, also wrong passwords and wrong addresses. But it is slow, depends on others, and is flaky, and a fault may send mail to real people. (b) Fast and exact: is the right text sent to the right person, once? It does not notice that a real server would refuse the mail. (c) In between: finds errors in the conversation with a server, costs some setup. A good mix is many of (b), few of (c), and one of (a) before a release.

8. The oracle is the program of last week. If it was wrong, the test protects the fault. If the export changes often, people accept without looking. It is good for finding *unwanted* changes, with small files that a person can really read. A few cases with answers worked out by hand belong next to it.

9. For example: an empty day (FROM itself); one booking at the beginning (a program that always says FROM); a gap that is exactly as long as wanted (`<` for `<=`); one that is half an hour too short; two gaps, of which the second is longer (a program that takes the longest); a booking in another room at this time (does not look at the room); the whole day full (prints nonsense instead of "no such time"); a gap that ends exactly at 24:00, and one that would end later; bookings that were not made in the order of time; the same time on another day. Most can be small tests, if a function gets the store and returns a result. One or two for the printed text.

10. Good: a new part without any test is noticed. Bad: people write tests that only run lines, or refuse to delete well-tested old code, because the share would fall. Better: look at the lines of *this* change that are not covered, and let a person ask why. And count the faults that users found and no test did.

11. Not "cover everything". Ask what the change will touch and what must not break. Write a few tests of the whole program around that part, with typical inputs and today's output, after looking whether it is right. Then the borders of the function that you will change. Chapter 12 follows this path.

12. The numbers cannot tell. Perhaps fewer tests were written, or the same tests are repeated and have nothing more to find, or less has changed. What counts is what users find, compared with how much was changed and used.

If you missed question 3, 4, or 10, reread Section 7.4. For 2 and 9, reread 7.3; for 7 and 8, 7.2 and 7.5; for 5 and 6, 7.6.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| fault / failure | 缺陷 / 失效 | line coverage | 行覆蓋率 |
| test oracle | 測試準則 | branch coverage | 分支覆蓋率 |
| equivalence partitioning | 等價劃分 | test double, fake | 測試替身 |
| boundary value | 邊界值 | flaky test | 不穩定的測試 |
| unit test | 單元測試 | integration test | 整合測試 |
| race | 競爭情況 | condition coverage, MC/DC | 條件覆蓋 |
| regression test | 迴歸測試 | test-driven development | 測試驅動開發 |

## References

1. Edsger W. Dijkstra, ["Notes on Structured Programming"](https://www.cs.utexas.edu/~EWD/ewd02xx/EWD249.PDF), EWD249, 2nd edition, April 1970, Section 3.
2. Ding Yuan and others, ["Simple Testing Can Prevent Most Critical Failures"](https://www.usenix.org/system/files/conference/osdi14/osdi14-paper-yuan.pdf), *OSDI*, 2014.
3. Laura Inozemtseva and Reid Holmes, ["Coverage Is Not Strongly Correlated with Test Suite Effectiveness"](https://www.cs.ubc.ca/~rtholmes/papers/icse_2014_inozemtseva.pdf), *ICSE*, 2014.
4. Yiqun T. Chen and others, ["Revisiting the Relationship Between Fault Detection, Test Adequacy Criteria, and Test Set Size"](https://homes.cs.washington.edu/~mernst/pubs/test-set-size-ase2020.pdf), *ASE*, 2020.
5. ["How SQLite Is Tested"](https://www.sqlite.org/testing.html), numbers for version 3.42.0 of 2023, read on December 24, 2026.
6. Adam Bender, ["Testing Overview"](https://abseil.io/resources/swe-book/html/ch11.html), in *Software Engineering at Google*, 2020, Chapter 11.
7. Qingzhou Luo, Farah Hariri, Lamyaa Eloussi, and Darko Marinov, ["An Empirical Analysis of Flaky Tests"](https://mir.cs.illinois.edu/marinov/publications/LuoETAL14FlakyTestsAnalysis.pdf), *FSE*, 2014.
8. John Micco, ["Flaky Tests at Google and How We Mitigate Them"](https://testing.googleblog.com/2016/05/flaky-tests-at-google-and-how-we.html), May 27, 2016.
9. Davide Fucci and others, ["A Dissection of the Test-Driven Development Process"](https://arxiv.org/pdf/1611.05994), *IEEE Transactions on Software Engineering* 43(7), 2017.
10. Glenford J. Myers, *The Art of Software Testing*, 1979.
