# Chapter 8. Properties and mutants

Ana asks for something new: "When is the green room free for two hours on Monday, from 8 o'clock on?" Tomas writes a function that finds the first gap, and tests it with a day that has three bookings, 9 to 11, 11 to 12, and 14 to 16:

```c
static int gap(int from, int length) { int t = first_gap("green", "2027-05-03", from * 60, length * 60); return t < 0 ? t : t / 60; }

static void a_day_with_three_bookings(void) {
    remove("bookings.txt");
    store_open();
    add(9, 11); add(11, 12); add(14, 16);
    CHECK(gap(8, 1) == 8);
    CHECK(gap(8, 2) == 12);
    CHECK(gap(8, 3) == 16);
    CHECK(gap(17, 7) == 17);
    CHECK(gap(17, 8) == -1);
}
```

All tests pass, with a gap at the beginning, in the middle, at the end, and none at all. Those are good classes and borders, as in Chapter 7. Two days later Mina plays with it in a folder of her own and books a day in another order. The program says that the room is free from 9 to 10, and there is a chess club in it.

The function was wrong from the beginning. All examples of Tomas had something in common that he did not see. This chapter has two answers to that. We let the machine invent the examples, and we let the machine plant faults, to see whether our tests are any good.

By the end of the chapter you should be able to:

- write a rule that must hold for *every* input, and tell a strong rule from a weak one;
- build random inputs that meet the interesting cases often;
- reduce a failing case with 44 numbers to one that you can read;
- test a part that remembers things, against a simple model;
- measure a set of tests with planted faults, and use those that survive.

You need Chapter 7, and `store.h` from Chapter 6.

## 8.1 Rules instead of examples

### The function

```c
int first_gap(const char *room, const char *day, int from, int length) {
    int start = from;
    const struct booking *b = NULL;
    while ((b = store_next(day, b ? b->id : 0)))
        if (strcmp(b->room, room) == 0 && overlap(start, start + length, b->from, b->to))
            start = b->to;              /* so look from its end on */
    return start + length <= 24 * 60 ? start : -1;
}
```

It starts at `from` and goes through the bookings of the day. If one is in the way, it continues at its end. Read it again and look for the fault before you go on.

### What must always be true?

An example says what the answer is for one input. A **property** says something about the answer for *all* inputs. The contract of `first_gap` has two such statements:

1. The time that it returns is really free, for the whole length.
2. No earlier time, from `from` on, is free.

If the answer is -1, no time at all is free. We do not have to know the right answer to check this. We ask the store, which has its own tests, by trying to book. (Both use `overlap`. If that were wrong, the two could agree on a mistake, so it needs tests of its own, from Chapter 7.)

```c
static bool the_first_free_time(void) {
    int begin = pick(0, 1) * 18 * 60;           /* in the night, or in the evening until the day ends */
    some_bookings(begin);
    int from = begin + 30 * pick(0, 12), length = 30 * pick(1, 8);
    int gap = first_gap("green", DAY, from, length);
    note("  first_gap(green, from %d:%02d, %d minutes) = %d:%02d\n", from / 60, from % 60, length, gap / 60, gap % 60);
    if (gap != -1 && (gap < from || gap % 30 != 0)) return false;
    for (int t = from; t < (gap == -1 ? 24 * 60 : gap); t += 30)
        if (add("green", t, length)) { note("  but %d:%02d is free and earlier\n", t / 60, t % 60); return false; }
    if (gap != -1 && !add("green", gap, length)) { note("  but this time is not free\n"); return false; }
    return true;
}
```

`pick(low, high)` gives a random number, and `note` prints something, but only when the rule is broken. This function is called 2,000 times, each time with a new day full of bookings. It is over in a moment. The case that it prints is called a **counterexample**, because it refutes a statement about all inputs:

```text
BROKEN: first_gap finds the first free time. Case 3 with seed 11, shrunk from 44 numbers to 12:
  green is booked from 2:30 to 3:00
  green is booked from 0:00 to 0:30
  first_gap(green, from 0:00, 150 minutes) = 0:30
  but this time is not free

```

<figure>
<img src="../figures/fig8-1.svg" width="680" alt="Booking 1 is from 2:30 to 3:00, booking 2 from 0:00 to 0:30. Wanted: 150 minutes. Step 1: 0:00 to 2:30, booking 1 is not in the way. Step 2: booking 2 is in the way, the start becomes 0:30. Result: 0:30 to 3:00, which runs into booking 1.">
<figcaption><b>Figure 8.1</b> The fault. Booking 1 is not in the way of 0:00, so the loop passes it. Booking 2 is in the way and moves the start to 0:30. Now the time lasts until 3:00 and runs into booking 1, which is never looked at again.</figcaption>
</figure>

So the fault shows only if a later booking *in the list* is earlier *in the day*. Tomas had typed his three bookings in the order of the clock, as everybody would. The repaired function begins again from the first booking whenever the start has moved.

This is the strength of random cases: they do not share our habits.

### Check yourself

1. Why does the rule also need `gap < from`? Which wrong function would pass without it?
2. A friend writes the rule "`first_gap` returns the same as `my_first_gap`", and has copied the second from the first. What can this rule find?

<details><summary>Answers</summary>

1. A function that starts at 0:00 instead of `from`. It would return a free time that is too early for Ana. No time between `from` and the answer would be tried, since the answer lies before `from`.
2. Nothing now. Both have the same faults. It will find *changes* in one of them later, like a comparison with an old version.

</details>

## 8.2 Where do rules come from?

"What is always true?" is a hard question in front of an empty file. In interviews with 30 experienced users at the company Jane Street, most rules belonged to a few kinds [1]. These help to begin:

- **Checking is easier than finding.** To find the first gap is work. To check that a time is free is simple. The same is true for sorting (is each element at most as large as the next, and are they the same elements?), for the way out of a maze, and for solving an equation.
- **There and back.** What is written can be read again and is the same: a file, a compressed picture, a day as text. In the lab, you use this for a table format.
- **A simple twin.** A slow and obvious program must give the same answer as the fast one. In the interviews, this was the most common kind.
- **It never breaks.** After any commands, no two bookings of a room overlap. An assertion like `valid()` in Chapter 5 becomes much more useful when random commands run into it.
- **Two inputs, two outputs.** You may not know the answer, but how it must *change*. One more booking can never make the first gap earlier.

### Weak and strong rules

We built six wrong versions of `first_gap` and tried three of these rules and Tomas' examples, separately:

<figure>
<img src="../figures/fig8-2.svg" width="680" alt="Faults and who finds them. looks at each booking only once: rule 1. does not look at the room: rule 2. ignores from, begins at 0:00: the five examples, rule 1. leaves 30 minutes too much: the five examples, rule 2. forgets that the day ends: the five examples, rule 1. always answers -1: the five examples, rule 2">
<figcaption><b>Figure 8.2</b> Who finds which fault? Neither half of our rule is enough alone, both together find all six. The last rule sounds clever, is true, and finds nothing.</figcaption>
</figure>

A function that always answers -1 satisfies rule 1 perfectly. A function that returns a taken time too early satisfies rule 2. And "one more booking never makes it earlier" holds for all six. It is true, but it forbids too little.

So after each rule, ask the question of Chapter 7: *which wrong program would still pass?* Try the stupid ones first: one that always returns the same, one that returns its input, one that does nothing. For sorting, a program that returns an empty list satisfies "each element is at most as large as the next".

**Evidence: medium.** Interviews with experts of a single company, who like the method. They said that they gain most for complicated code, and that good rules and good random inputs are the hard part.

### Check yourself

1. Give two rules for a function that reverses a list. Is "twice reversed is the same as before" enough?
2. Which rules would you use for a route planner?

<details><summary>Answers</summary>

1. "Twice is the same as before" holds for a function that does nothing. Add: the first element of the result is the last of the input (and so on for each place), and the length is the same. Then nothing wrong is left.
2. Each step of the route is a real street that begins where the last one ended (check). The route is not shorter than the straight line, and not longer than another one that we find by random walking (weak, but useful). From A to B by way of C is never shorter than A to B. On small maps: a simple twin that tries all routes.

</details>

## 8.3 Good random inputs

### Making things meet

Where do the bookings come from? This is a **generator**, code that builds a random input from random numbers:

```c
static bool add(const char *room, int from, int length) {
    struct booking b = {.from = from, .to = from + length, .name = "Ana"};
    strcpy(b.room, room);
    strcpy(b.day, DAY);
    return b.to <= 24 * 60 && store_add(&b) > 0;
}

/* A day with some bookings, all in the same six hours after `begin`. Few times and few rooms, so that they often touch. */
static void some_bookings(int begin) {
    remove("bookings.txt");
    store_open();
    while (pick(0, 5) > 0) {
        int from = begin + 30 * pick(0, 12), length = 30 * pick(1, 6); const char *room = pick(0, 3) < 3 ? "green" : "blue";
        if (add(room, from, length)) note("  %s is booked from %d:%02d to %d:%02d\n", room, from / 60, from % 60, (from + length) / 60, (from + length) % 60);
    }
}
```

There are only two rooms, one day, and nine hours. Is that not too little? A real community center has ten rooms and a whole month. We measured how many random cases it takes until the fault from Section 8.1 shows:

<figure>
<img src="../figures/fig8-3.svg" width="680" alt="Cases until the fault shows, middle of 15 attempts: 1 rooms and 1 days: 10, 3 rooms and 1 days: 19, 3 rooms and 7 days: 103, 10 rooms and 30 days: 2420. Logarithmic scale.">
<figcaption><b>Figure 8.3</b> The middle one of 15 attempts each. The more "realistic" the input, the longer it takes, because two bookings rarely meet. One of the attempts in the last row had found nothing after 20,000 cases.</figcaption>
</figure>

Faults live where things touch. So choose a *small world*: few rooms, few hours, names of one or two letters, numbers near the borders. A second trick is to choose on purpose: three times out of four `green`, else `blue`.

But a small world can also be too small. Our first generator had only bookings between midnight and 9 in the morning. All 2,000 cases passed. Section 8.6 shows what we had missed, and how we noticed it.

Look at what your generator makes. Print twenty cases. Count how often the function said -1, and how many bookings there were. If 95 of 100 cases are an empty day, the 2,000 runs are worth 100.

### How many cases?

Assume that a fault shows in one of 100 random cases. With 100 cases, the chance to miss it is $0.99^{100}$ = 37%. With 500, it is 0.7%.

<figure>
<img src="../figures/fig8-4.svg" width="680" alt="Chance to miss a fault after n cases. Fault in 1 of 10 cases: nearly zero after 50. 1 of 100: 37 percent after 100, 0.7 after 500. 1 of 1,000: 61 percent after 500, 37 after 1,000.">
<figcaption><b>Figure 8.4</b> The chance that all cases pass, although there is a fault. For rare faults, more cases help little. A better generator, which moves a fault from the third line to the first, helps a lot.</figcaption>
</figure>

The other direction is useful, too. If 1,000 cases have passed, how frequent can a fault still be? With 95% confidence, less than about 3 in 1,000. The general rule is "3 divided by the number of cases", the **rule of three**. It holds for inputs *as your generator makes them*. About all others it says nothing.

### All of them

Sometimes there are so few inputs that you need no chance at all. `is_day` and `next_week` work on days, and the calendar repeats after 400 years. That makes 146,097 days. We can try all, and compare with a calendar that others have written, the one of the C library:

```c
/* The text of the day that is `n` days after January 1, 2000, which began 946,684,800 seconds after 1970. No time zone is involved. */
static void day_number(int n, char text[11]) {
    time_t t = 946684800 + (time_t)n * 24 * 60 * 60;
    strftime(text, 11, "%Y-%m-%d", gmtime(&t));
}

int main(void) {
    int days = 0, accepted = 0; char day[11], later[11], text[40];
    for (; day_number(days, day), strcmp(day, "2400") < 0; days++) {
        day_number(days + 7, later);
        next_week(day);
        if (strcmp(day, later) != 0) { CHECK(!"next_week is one week later"); printf("%s instead of %s\n", day, later); break; }
    }
    for (int y = 2000; y <= 2399; y++) for (int m = 0; m <= 13; m++) for (int d = 0; d <= 32; d++) {
        snprintf(text, sizeof text, "%04d-%02d-%02d", y, m, d);
        accepted += is_day(text);
    }
    printf("%d days, %d accepted\n", days, accepted);
    CHECK(accepted == days);
    return report("all days");
}
```

This takes less than a second. For `next_week` it is as strong as a proof for these years, if the library is right. For `is_day` it covers all texts that look like a day. A text like `2027-3-1` still needs an example.

### Repeatable chance

A failure that nobody can repeat is worth little. So the random numbers come from a formula that begins with a **seed**. The same seed gives the same 2,000 cases, on every computer. (Take care in C: in `f(pick(0, 9), pick(0, 9))`, the language does not say which call comes first. Write two lines.) The report names the seed. It is common to run with a fixed seed while you work, and with a new one each night, so that more cases are tried over time. If a night finds something, the case becomes an ordinary example, forever.

### Check yourself

1. A generator makes random days as three numbers from 0 to 99, 0 to 99, and 0 to 9999, and throws away those that do not exist. What is wrong?
2. 10,000 cases have passed. A user types something that breaks the program. How is that possible? Give two reasons.

<details><summary>Answers</summary>

1. Only about 12 · 30 / 10,000 = 4% of the pairs of month and day are good, and only one year in ten lies from 2000 to 2999. So more than 99% of the work is thrown away. And February 29 in a year that can be divided by 100 almost never comes. Better: pick the month from 1 to 12, then the day from 1 to its length, and often a year from a short list such as 2000, 2027, 2028, 2100.
2. The generator never makes such an input (an empty text, a letter like `ü`). Or it makes it too rarely. Or the rule is too weak and did not notice.

</details>

## 8.4 Smaller, please

### A case that nobody wants to read

This is the first broken case, as chance made it:

```text
  green is booked from 5:00 to 8:00
  blue is booked from 2:30 to 5:00
  green is booked from 1:30 to 2:30
  green is booked from 4:00 to 4:30
  green is booked from 0:00 to 1:00
  first_gap(green, from 0:00, 150 minutes) = 4:30
  but this time is not free

```

Which of the five bookings matter? Is the blue room important, or the 150 minutes? You would now begin to leave things out by hand and try again. That is slow and simple, so the machine should do it. This is called **shrinking**.

<figure>
<img src="../figures/fig8-5.svg" width="680" alt="Before: green 5:00 to 8:00, blue 2:30 to 5:00, green 1:30 to 2:30, green 4:00 to 4:30, green 0:00 to 1:00, answer 4:30 to 7:00. After: green 2:30 to 3:00 and green 0:00 to 0:30, answer 0:30 to 3:00.">
<figcaption><b>Figure 8.5</b> The same fault before and after shrinking. Three bookings are gone, and the times that are left have moved to the beginning.</figcaption>
</figure>

### A case is a list of numbers

How can one program shrink bookings, texts, and mazes? The idea is to shrink something that all have in common. *Everything* that is random in a case has come from `pick`. So we write down the numbers. The list is the case. If the rule runs again and gets the same numbers from the list, it builds the same case:

```c
int pick(int low, int high) {
    int most = high - low;
    if (used == MOST) return low;
    int n = used < given ? number[used] : chance ? random_below(most + 1) : 0;
    if (n > most) n = most;             /* possible while shrinking, when other numbers before it have changed */
    number[used++] = n;
    return low + n;
}
```

<figure>
<img src="../figures/fig8-6.svg" width="680" alt="The list 0, 1 5 0 0, 1 0 0 0, 0, 0 4. Meaning: begin in the night; one more, from 2:30, 30 minutes, green; one more, from 0:00, 30 minutes, green; no more; search from 0:00 for 150 minutes.">
<figcaption><b>Figure 8.6</b> The small case as the list of its 12 numbers, each counted from its lowest value. Leave out four numbers in a row, and one booking is gone.</figcaption>
</figure>

Now shrinking is simple. Leave out some numbers in a row, or make one lower, and call the rule again. If it is still broken, keep the shorter list, else go back. Repeat this until nothing helps any more. If the list ends too early, `pick` gives its lowest value.

Two details make it work.

**Ask before each element.** The generator does not pick the number of bookings first. It asks "one more?" before each. Then a booking is four numbers that stand together, and leaving them out leaves a good list. With a number at the beginning, that number would have to change at the same time.

**Really simpler.** Our own first version ran forever with one of the seeds. It accepted every list that still broke the rule. But a rule can pick more numbers than the list has. Leave out one, and `pick` adds a zero at the end. The list is as long as before, "still broken", so try again. Now a list is only accepted if it is shorter, or has the same length and a lower number at the first difference. Such a sequence of steps must end.

With this, 29 of 30 seeds that we tried led to two bookings. The last one stopped at three (see the limits below). For the case above, the smallest one was reached after 162 calls of the rule. It took 241 in total, because at the end every step must be tried once more without success.

This way is due to the library Hypothesis for Python [2]. In older tools, you write a shrinking function for each type. The small case can then break promises that the generator had kept, for example a day that does not exist. Here every small case comes from the generator itself.

### Limits

Shrinking finds a case where no *single* small step helps. That is not always the smallest. With seed 25, three bookings were left, from 2 to 4, from 6 to 6:30, and from 4 to 6 o'clock. Leave out any of them, or move only one, and the fault no longer shows. And the small case may show another fault than the first one. Our tester has one more limit: if the program *crashes*, it is gone, and nothing is shrunk. Real tools run each case in a way that survives this. Chapter 21 comes back to it.

### Check yourself

1. A rule about a list of numbers is broken if the sum is 150 or more. What will shrinking make of 82, 14, 58, 85, 44, 12? Is there only one possible result?
2. Why should `pick(0, 3)` for a color have the most ordinary color at 0?

<details><summary>Answers</summary>

1. First, numbers are left out as long as the sum stays at 150 or more. Then the others are lowered, until the sum is exactly 150. Which numbers remain depends on the order of the attempts: 82, 14, 54 is possible, or 66, 84. All have the sum 150, and that is what tells you something.
2. Shrinking goes toward 0. In the end, all colors that do not matter are the ordinary one. If one is not, you know that it matters.

</details>

## 8.5 Things that remember

### A model

`first_gap` gets an input and gives an answer. The store is different. What `store_cancel(3)` does depends on everything before. The input is a whole *sequence* of commands.

The simple twin helps here. We write the most stupid store that we can think of: an array, without a file, without speed, without a limit. It is called a **model**. Random commands go to both. After each one, both must know the same:

<figure>
<img src="../figures/fig8-7.svg" width="680" alt="Commands: add, save, add, cancel 1, open. The store and the model know: 1; 1; 1 and 2; 2; and after open again only 1.">
<figcaption><b>Figure 8.7</b> One random sequence, sent to the store and to the model. After <code>open</code>, both must be back at the last <code>save</code>.</figcaption>
</figure>

```c
static bool store_and_model_agree(void) {
    remove("bookings.txt");
    count = kept_count = 0;
    if (!store_open()) return false;
    for (int n = 0; n < 90 && pick(0, 20) > 0; n++) {
        int command = pick(0, 9);
        if (command <= 4) {
            struct booking b = {.from = 30 * pick(0, 6)};
            b.to = b.from + 30 * pick(1, 4);
            snprintf(b.room, sizeof b.room, "%s", ROOM[pick(0, 1)]);
            snprintf(b.day, sizeof b.day, "%s", DAY[pick(0, 1)]);
            snprintf(b.name, sizeof b.name, "name%d", n);
            bool free = model_free(&b); int id = store_add(&b), highest = count ? known[count - 1].id : 0;
            note("  add %s %s %d to %d: %d\n", b.room, b.day, b.from, b.to, id);
            if (free ? id <= highest : id != STORE_TAKEN) return false;
            if (free) { known[count] = b; known[count++].id = id; }
        } else if (command <= 6) {
            int id = pick(1, 8); bool done = store_cancel(id);
            note("  cancel %d: %d\n", id, done);
            if (done != model_cancel(id)) return false;
        } else if (command <= 8) {
            note("  save\n");
            if (!store_save()) return false;
            memcpy(kept, known, sizeof kept);
            kept_count = count;
        } else {
            note("  open\n");
            if (!store_open()) return false;
            memcpy(known, kept, sizeof known);
            count = kept_count;
        }
        if (!same()) { note("  now the store and the model differ\n"); return false; }
    }
    return true;
}
```

The store of version 0.5 passed 500 sequences with up to 90 commands. We were a little disappointed, and it is a good sign for the tests of Chapter 7.

### The rule that nobody had written

What about the numbers? `store.h` promises that a new one is "higher than all others". We tried a stronger rule: no number is ever given twice. It broke in the first case:

```text
BROKEN: no number is given twice. Case 1 with seed 1, shrunk from 12 numbers to 9:
  book green on 2027-05-01: number 1
  cancel number 1
  book green on 2027-05-01: number 1

```

Is this a fault? The contract is kept. But think of Ana. Lou has a note, "number 1". Lou's booking is canceled, and Sam's new booking gets number 1. Then Lou calls again: "Please cancel number 1." Ana types it, and Sam's booking is gone.

No test can decide what is right here. The random case only asked a good question, and the person to answer it is Ana. She wants a number to be used only once. To keep this promise, the file must remember the highest number, even if its booking is gone. That changes the form of the file, and old files exist. We put it on the list and do it in Chapter 20.

### What this has found elsewhere

John Hughes, one of the inventors of the method, tells of a project for Volvo [3]. Cars contain programs of many suppliers that must fit together, as described in 3,000 pages of standards. His team wrote the standards as rules for sequences of commands, 20,000 lines, and ran them against a million lines of C from six suppliers. They found more than 200 problems. Over 100 were in the standards themselves: sentences that contradicted each other or could be read in two ways.

**Evidence: medium.** The story comes from the people who sell the tool. But it fits our small case. A rule that a machine must run leaves no space for vague words.

### Check yourself

1. Why must the model be simple? It could be fast and short on memory, too.
2. The store and the model differ. Which one is wrong?

<details><summary>Answers</summary>

1. Because it is the oracle. The more clever it is, the more faults it has, and the more it resembles the real one, with the same faults.
2. You do not know yet. Look at the small case and ask the contract. Often it is the model, sometimes the contract itself, as with the numbers above.

</details>

## 8.6 Testing the tests

### Small faults, on purpose

How good are our tests? Chapter 7 planted seven faults by hand. A machine can plant all of them. It makes one small change in the program, for example `<=` for `<`. The result is called a **mutant**. Then it runs the tests. If they fail, the mutant is **killed**. If all pass, it **survives**, and you have learned something: here is a wrong program that your tests accept.

```c
/* Longer ones first, so that <= is not read as < */
static const struct { const char *old, *new; } swap[] = {
    {"<=", "<"}, {">=", ">"}, {"==", "!="}, {"!=", "=="}, {"&&", "||"}, {"||", "&&"}, {" < ", " <= "}, {" > ", " >= "},
    {" + ", " - "}, {" - ", " + "}, {"++", "--"}, {"true", "false"}, {"false", "true"}};
```

Our tool also adds 1 to each number, and leaves out single statements. It is a file of 70 lines and does not even understand C. For `gap.c` it makes 12 mutants. All 2,000 random cases had passed with the right version, and we were sure of ourselves. (`gap_first.c` is our first version of the property test.)

```text
$ sh tests/mutants.sh gap.c tests/gap_first.c
missed: gap.c, line 14, column 17:  +  becomes  - 
missed: gap.c, line 14, column 27: <= becomes <
missed: gap.c, line 14, column 30: 24 becomes 25
missed: gap.c, line 14, column 35: 60 becomes 61
missed: gap.c, line 14, column 49: 1 becomes 2
gap.c: 12 mutants, 7 killed, 5 missed

```

Five of twelve survive, all in the last line. This line is about the end of the day, and our generator never got there: its latest booking ended at 9:00 in the morning. That is easy to repair. In half of the cases, the small world now begins at 18:00. Then only one is left: `24 * 61` instead of `24 * 60`. It allows gaps until 24:24, and as all times are multiples of 30 minutes, there is no such gap. *No* test can kill this mutant. It is another way to write the same program, an **equivalent mutant**.

<figure>
<img src="../figures/fig8-8.svg" width="680" alt="A mutant survives. Either a test is missing: write it, as for the end of the day. Or the line is not needed: delete it. Or it is the same program: note it and go on.">
<figcaption><b>Figure 8.8</b> What to do with a survivor. Only a person can decide between the three, and only the first two are useful.</figcaption>
</figure>

### Slot, measured

Now the tests of Chapter 7, which looked so good. For `when.c`, 15 of 103 mutants survived. Ten of them changed the calendar: July with 32 days, September with 31. We had tested February with care, and a typing error in the table of the other months would have gone unnoticed. With all days of 400 years, only five are left.

All five are the same program again, we thought, and wrote it down here. A reviewer of this chapter tried to disprove it, and found a time that one of the five reads and `slot` does not: `009`. So this was no equivalent mutant. It was a missing test, and now it is there. The other four really change nothing, for example an array that is one letter longer than needed.

For `store.c`, the examples killed 71 of 89. The random commands killed six more. One of those left out `count--` in `store_cancel`, so that the last booking stood in the list twice. No example had looked at the *end* of the list after a cancellation. And one survivor said that a name must have at least two letters. No test had ever used a name with one. We added a line, and two more mutants were dead.

Ten remain, and only *one* of them is the same program. Reading them is worth more than counting them:

- Three read or write behind the end of the array, but only in two cases: a file with more than 10,000 bookings is read, or a full store loses one. One of our tests fills the store. It stops there.
- Two choose other numbers for the bookings, for example 2 before 1. The contract allows it.
- One forgets to close the file after reading. Nobody notices, as `slot` ends a moment later. In Part V it becomes a server that runs for months, and then it matters.
- One says that the disk is not full when it is. The test of the whole program kills it, but the tool did not run that one.
- One says that all is well when the new file cannot even be created, for example in a folder without the right to write. We had no test for this.
- One reads a damaged file with a booking that ends in the minute when it begins. We had no test for this either.

The last two are the harvest: two tests that are really missing. We add them in the next version.

<figure>
<img src="../figures/fig8-9.svg" width="680" alt="Killed mutants. gap.c, 2,000 random mornings: 7 of 12. same file, and evenings: 11 of 12. when.c, weak tests: 14 of 103. same file, examples, Chapter 7: 88 of 103. same file, all days, and 009: 99 of 103. store.c, examples, Chapter 7: 71 of 89. same file, and random commands: 79 of 89">
<figcaption><b>Figure 8.9</b> The share of killed mutants, for each file and set of tests. Remember the weak tests: they had 100% line coverage.</figcaption>
</figure>

### Do mutants resemble real faults?

A real fault is rarely a `<=` in place of `<`. The hope behind the method is old. Richard DeMillo, Richard Lipton, and Frederick Sayward wrote in 1978 that tests which are sensitive enough for simple faults will also catch most complicated ones [4]. They called it the **coupling effect**.

René Just and others looked at 357 real faults in five Java programs [5]. For 73% of them, a test that found the real fault also killed mutants that no other test had killed. For 27% there was no such mutant. The authors looked at each of these by hand. For about a third of them, better or additional kinds of small changes would help. For the rest, 17% of all faults, they saw none: the programmer had chosen the wrong algorithm, or there was code that had to go. At Google, it was 70% of 1,502 important faults [6].

There is a doubt. A larger set of tests kills more mutants *and* finds more faults, simply because it is larger. Mike Papadakis and others compared sets of the same size, with real faults in C and Java [11]. Now the connection between the two numbers was weak. But the sets that killed the most mutants still found clearly more faults than random sets of the same size.

**Evidence: medium.** The studies agree that a surviving mutant is a good hint at a missing test. They disagree on how much the *number* says.

### Why not everybody does it

The first reason is time. A program of 10,000 lines has many thousands of mutants, and each needs a run of the tests. The second is worse. When Google first showed mutants to its programmers, they called 85% of them useless [7]: equivalent ones, or changes in lines whose effect nobody would test, such as the size of a buffer or the text of a log.

<figure>
<img src="../figures/fig8-10.svg" width="680" alt="From many possible mutants to a few questions: only changed lines, only lines that a test runs, no boring lines, only a few survivors per file. Useful in the eyes of the programmers: 15 percent before, 89 percent after.">
<figcaption><b>Figure 8.10</b> Google's way to make mutants useful: only for lines that have just been changed and are run by a test, not in lines that are known to be boring, and only a few at a time.</figcaption>
</figure>

They no longer calculate a number for a program. When somebody asks for a review of a change, a few surviving mutants appear next to the lines, as a question: "If this were `<=`, no test would notice. Is that all right?" After some years of this, the programmers wrote more tests, and fewer mutants survived [6].

That is good advice for small programs, too. Do not aim for 100%. Take the lines that matter, look at the survivors one after the other, and stop when they no longer teach you anything.

### Check yourself

1. In a program that saves a file, a mutant leaves out `fclose(f)`. No test notices. Is it equivalent?
2. Your tests kill 60% of the mutants. A colleague's program has 85%. Whose tests are better?

<details><summary>Answers</summary>

1. No. Without it, the last part of the file may still be in memory when the file is renamed, and a full disk is noticed too late. In small tests it often goes well, since the end of the program writes the rest. A test can kill it that reads the file again *before* the program ends, as `store_prop.c` does with `store_open`.
2. You cannot say. The programs and the tools differ, and so does the share of equivalent mutants. Compare a program with itself, before and after, and look at the list of survivors rather than at the number.

</details>

## 8.7 From an idea to a tool

### History

Random testing was long seen as the cheap method for people without a plan. In 2000, Koen Claessen and John Hughes published QuickCheck, a library of about 300 lines for the language Haskell [8]. It joined three things: rules as ordinary functions, generators that can be put together from smaller ones, and a counterexample at the end. Shrinking followed soon. For files that make a program fail, Andreas Zeller and Ralf Hildebrandt had a similar idea at the same time. We use it in Chapter 9. Today there is a similar library for almost every language. For Python it is Hypothesis, for Java jqwik, for Rust proptest. In C, you find some, but as you have seen, 80 lines are enough for a start.

Mutation testing had its first papers in the 1970s and was too slow for decades. Faster computers, and the idea to look only at changed lines, brought it into daily work.

### What a machine may do here

This chapter fits well with coding agents, because its tools check what an agent claims.

In 2025, a group let an agent read 100 popular Python packages, guess rules from the documentation, and run them with Hypothesis [9]. It wrote 984 reports. The authors checked 50 of them, chosen by chance from the better four fifths. Of these, 56% were real faults, and with so few, the true share may lie between 42% and 70%. Three repairs were accepted by the projects. So a large part of the reports was wrong. In one, the agent had guessed from a name that an object must behave like a dictionary, and nobody had ever promised that. This is our case with the numbers: a broken rule is a question.

At Meta, a system asks a language model for faults of one chosen kind, for example that private data gets into a log. It keeps those that no test finds, and then lets the model write a test that kills each one [10]. Engineers accepted 73% of these tests. Here, the mutant is a clear task with a check that a machine can do: before, the test does not exist, and after, it fails for the mutant and passes for the right program.

**Evidence: medium.** Both reports are by the makers of the systems, with checks by people on a part of the results. The direction is plausible, the numbers are for their own settings.

A good division of work: *you* decide the rules, since they say what the program promises. The agent writes generators, runs the mutants, and explains the survivors. Do not accept "this mutant is equivalent" without the reason.

### Limits

Rules need something that can be said briefly. For the layout of a page or the sound of a voice, there is no such rule. Random cases find what the generator can make, and Chapter 21 shows a way that learns from the program where to go next. And a program can satisfy all rules and still be useless for Ana.

## Summary

- An example says what is right for one input, a property for all. Checking an answer is often easier than finding it.
- After each rule, ask which wrong program would still pass. Rules can be true and weak.
- Build small worlds in which things meet. If there are few inputs, try all.
- Shrink failing cases by machine. With the list of random numbers as the case, this works for every rule.
- Test a part that remembers things with random commands against a simple model.
- Mutants show what your tests would accept. Look at the survivors, not only at the percentage. Some cannot be killed.
- A broken rule is a question. Sometimes the contract is wrong, not the program.

## Lab 8. A tester that shrinks

You write the shrinking yourself and then use your tool on a program that reads and writes tables. It takes about 120 minutes. Download [lab-08.zip](https://leorium.com/software-engineering/downloads/lab-08.zip) and run `sh run.sh`. 4 of 15 checks pass before you start.

1. **`shrink` in `prop.c`** (50 minutes). The rest of the tester is there. Six small rules with known smallest cases try it, each with six seeds. One of them makes a careless version run forever.
2. **`csv_prop.c`** (55 minutes). `csv.h` describes a common form for tables as text, with commas and quotes. The first rule, there and back, is written, but its generator is far too tame. 17 mutants wait, and only one is killed at the beginning. Improve the generator, then add rules.
3. **`same.txt`** (15 minutes). Some mutants cannot be killed by any test. Find them, and write down their numbers. For each, you need a reason, not only failed attempts.

<details><summary>Hints</summary>

- Part 1: lengths first, then values. After a success, begin again. Keep a copy before each attempt.
- Which letters are special in this form? Let them be a third of all letters. How long may a field be, how many fields may there be?
- There and back never shows what `csv_read` does with a *wrong* text. That needs a second rule or some examples.
- A fault that writes *and* reads in the same wrong way passes "there and back". Look at the text itself, too.
- What was in the memory before? Fill it with something ugly.

</details>

## Quiz 8

Work on paper. Plan 60 minutes.

1. Write two rules for a function `median` that returns the middle value of a list with an odd number of elements, without calculating the median in the rule.
2. A rule for sorting says: "the result is in order, and has as many elements as the input". Give a wrong function that passes.
3. **Calculate.** A fault shows in one of 200 random cases. How many cases do you need to find it with a chance of 95%? What does the rule of three (Section 8.3) say?
4. **Calculate.** `first_gap` has the parameters `from` (48 half hours), `length` (48), and a day with at most two bookings, each with a beginning and an end. About how many inputs are there? A case takes 2 microseconds. Would you try all?
5. A generator picks a random text of 0 to 20 letters from all 128 ASCII signs. You want to test a function that finds `--` in a text. How often does a text of 20 letters contain it? Improve the generator.
6. **Shrink by hand.** The list of numbers is 1, 5, 1, 7, 1, 2, 0 and means "one more, 5, one more, 7, one more, 2, end". The rule is broken if the list has two different elements. Show the steps to a smallest case.
7. **Find the flaw.** "Our random tests use the current time as seed and do not print it, so that they are really random."
8. **Model.** A counter has `up`, `down`, and `reset`, and never goes below 0. Write the model, and a sequence of commands that finds a counter which forgets the limit only after a `reset`.
9. In `return n >= 1 && n <= 31;` a tool changes `31` to `32`, `>=` to `>`, and `&&` to `||`. For each mutant, give an input that kills it.
10. **Judge.** A mutant survives in a line that writes a message to a log. What do you do?
11. **Design.** Rules for a function that splits a bill among friends: `split(total in cents, number of people)` returns a list of amounts. Which rules make it nearly unique?
12. **Refute or defend.** "With property-based tests we no longer need examples."

<details><summary>Answers</summary>

1. The result is an element of the list. And at most half of the elements are smaller, and at most half are larger. Together, they fix the value. (One could add: another order of the list gives the same result.)

2. A function that returns as many zeros as the input has elements. The rule needs "the same elements, each as often as before".

3. (1 − 1/200)ⁿ = 0.05, so n = ln 0.05 / ln 0.995 = 598. The rule of three: 3 · 200 = 600.

4. A booking is one of 48 · 49 / 2 = 1,176 pairs of beginning and end. No booking, one, or two in order: 1 + 1,176 + 1,176² ≈ 1.38 million (a part of these overlap and are refused). Times 48 · 48 = 2,304 gives about 3.2 billion, and with 2 microseconds nearly 1.8 hours. Better: a small world of 8 half hours: 36 pairs, 1 + 36 + 1,296 = 1,333 days, times 8 · 8, is 85,000 cases and a sixth of a second. The code treats all hours alike, except near 24:00, so place this small world at the end of the day.

5. There are 19 places, each with a chance of 1/128² = 1/16,384, so about 0.12%, one text in 860. Pick each letter from a set of three, `-`, `a`, and a space. Then a pair at one place has a chance of 1/9.

6. For example: leave out "1, 5": 1, 7, 1, 2, 0 is still broken (7 and 2). Leave out another pair: only one element, holds, go back. Lower 7 to 0: 0 and 2, broken. Lower 2 to 1: 0 and 1, broken. Lower it to 0: both are equal, holds. The result is 1, 0, 1, 1, 0: the list with 0 and 1.

7. If a test fails, nobody can repeat it, and it will be called flaky. A changing seed is fine, but it must be printed.

8. The model is one variable `m`: `up` adds 1, `down` takes 1 away if `m > 0`, `reset` sets it to 0. After each command, the counter must show `m`. `reset, down` finds the fault: the model says 0, the counter -1. An example with `down` at the beginning would not have found it. Random commands find it at once, and shrinking leaves exactly these two.

9. `32` for `31`: n = 32. `>` for `>=`: n = 1. `||` for `&&`: n = 0 or n = 32, since then everything is accepted.

10. Ask whether anyone would suffer if the message were wrong. If it is a debugging text, leave it, and tell the tool to skip such lines. If other programs read the log, or the law requires the entry, it is a promise, and there should be a test.

11. The sum is exactly the total. There are as many amounts as people. The largest and the smallest differ by at most 1 cent. Then only the order is open: who pays the extra cent? The contract should say it, for example "larger amounts first".

12. Refute. Examples show a reader what is meant, and they come from Ana. They hold on to faults that were once there. And they work where no short rule exists. Rules find what nobody has thought of. The first example is often what tells you that the rule is wrong.

If you missed question 1, 2, 11, or 12, reread Section 8.2. For 3, 4, 5, and 7, reread 8.3; for 6, 8.4; for 8, 8.5; for 9 and 10, 8.6.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| property | 性質 | model | 模型 |
| property-based testing | 基於性質的測試 | mutant | 變異體 |
| generator | 產生器 | mutation testing | 變異測試 |
| seed | 亂數種子 | equivalent mutant | 等價變異體 |
| shrinking | 縮減 | coupling effect | 耦合效應 |

## References

1. Harrison Goldstein, Joseph W. Cutler, Daniel Dickstein, Benjamin C. Pierce, and Andrew Head, ["Property-Based Testing in Practice"](https://andrewhead.info/assets/pdf/pbt-in-practice.pdf), *ICSE*, 2024.
2. David R. MacIver and Alastair F. Donaldson, ["Test-Case Reduction via Test-Case Generation: Insights from the Hypothesis Reducer"](https://drmaciver.github.io/papers/reduction-via-generation-preview.pdf), *ECOOP*, 2020.
3. John Hughes, ["Experiences with QuickCheck: Testing the Hard Stuff and Staying Sane"](https://www.cs.tufts.edu/~nr/cs257/archive/john-hughes/quviq-testing.pdf), 2016.
4. Richard A. DeMillo, Richard J. Lipton, and Frederick G. Sayward, ["Hints on Test Data Selection: Help for the Practicing Programmer"](https://doi.org/10.1109/C-M.1978.218136), *Computer* 11(4), 1978.
5. René Just and others, ["Are Mutants a Valid Substitute for Real Faults in Software Testing?"](https://homes.cs.washington.edu/~rjust/publ/mutants_real_faults_fse_2014.pdf), *FSE*, 2014.
6. Goran Petrović, Marko Ivanković, Gordon Fraser, and René Just, ["Does Mutation Testing Improve Testing Practices?"](https://homes.cs.washington.edu/~rjust/publ/mutation_testing_practices_icse_2021.pdf), *ICSE*, 2021.
7. Goran Petrović, Marko Ivanković, Gordon Fraser, and René Just, ["Practical Mutation Testing at Scale: A View from Google"](https://arxiv.org/pdf/2102.11378), *IEEE Transactions on Software Engineering*, 2021.
8. Koen Claessen and John Hughes, ["QuickCheck: A Lightweight Tool for Random Testing of Haskell Programs"](https://www.cs.tufts.edu/~nr/cs257/archive/john-hughes/quick.pdf), *ICFP*, 2000.
9. Muhammad Maaz and others, ["Agentic Property-Based Testing: Finding Bugs Across the Python Ecosystem"](https://arxiv.org/pdf/2510.09907), 2025.
10. Christopher Foster and others, ["Mutation-Guided LLM-based Test Generation at Meta"](https://arxiv.org/pdf/2501.12862), *FSE Companion*, 2025.
11. Mike Papadakis, Donghwan Shin, Shin Yoo, and Doo-Hwan Bae, ["Are Mutation Scores Correlated with Real Fault Detection?"](https://orbilu.uni.lu/handle/10993/34950), *ICSE*, 2018.
