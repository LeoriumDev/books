# Chapter 15. Precise tasks

At the end of June, Ana writes bills for the groups from outside. They pay by the hour, and a part of an hour counts as a full one. She adds up the list by hand. Tomas wants to help, and he has a coding agent now. He writes:

> Add a command `slot hours` that prints how many hours a group has to pay for in a month. A part of an hour counts as a full one.

Two sentences, clear and friendly. A colleague would nod. We gave exactly this text to five agents, each alone with a fresh copy of `slot` 0.8, and the same model in all of them. All five finished. All five wrote tests, and all tests passed. Then we asked the five programs the same question: how many hours must Lou pay for in June?

```text
$ slot hours Lou 2027-06
program 1:  Lou: 10 hours in 2027-06
program 2:  hours: 8 for Lou in 2027-06
program 3:  8
program 4:  8
program 5:  hours: 10

```

Ten or eight? Three programs say 8, two say 10. And there is something worse: *none* of the five is of any use to Ana. This chapter is about the reason, and about writing tasks so that it does not happen. It is mostly not about computers. It is Chapters 4 and 5 again, with a reader who never asks "what do you mean?", works fast, and is always polite.

By the end you should be able to:

- find the gaps in a task before somebody fills them for you;
- write a task that says what is wanted, what must stay, and how one sees that it is done;
- let an agent ask and plan before it writes;
- cut work into pieces that can be checked;
- decide which rules belong in a file for all tasks, and which tasks you had better do yourself.

You need rule tables (Chapter 4), contracts (Chapter 5), tests (Chapter 7), and the loop of an agent (Chapter 14).

## 15.1 Who fills the gap?

### One sentence, two bills

Lou's choir had the blue room on four Tuesdays in June, each time from 19:00 to 20:30. And once the green room, for two hours. "A part of an hour counts as a full one." A part of *which* hour? One can round each evening, 1:30 becomes 2, and get 8 for the blue room. Or one can add first, 4 · 1:30 = 6, and there is nothing left to round.

<figure>
<img src="../figures/fig15-1.svg" width="680" alt="Four evenings of 1:30. Rounded one by one: 2 + 2 + 2 + 2 = 8 hours. Added first: 6 hours.">
<figcaption><b>Figure 15.1</b> The same four evenings. Both ways follow the sentence word for word. Ana means the first: at 20:30, nobody books the room for the last half hour.</figcaption>
</figure>

This is not a fault of the agents. The text has two meanings, and each agent took one. All five even wrote in their reports which one they had taken. (Tomas should read the reports.) Such a place, where the task leaves a decision open and does not say so, is a **gap**. Somebody always fills it. If you do not, then the one who writes the code does it, person or machine.

What does an agent fill it with? With what is probable (Chapter 14): what most programs do, what the name of the function suggests, what is short. Often this is just right, and that is why gaps are dangerous. You get used to it.

### The gap that nobody mentioned

Now the worse thing. The blue room costs 12 euros an hour, the green one 8. Ana needs the hours *of each room*. All five programs print a single number. With "10", she cannot write a bill.

No report asks about this. One says that it adds up "every room", so the decision was even noticed there. But that it is the *wrong* decision, no agent could know. Nothing in the text and nothing in the program says that prices exist, and that they differ. Only Ana knows. So there are two kinds of gaps:

- **visible ones**, where the text has two meanings: round each or round the sum, room by room or all together. A careful reader finds them;
- **invisible ones**, where a fact is missing. Nobody can find them in the text, because it looks complete. Only the *aim* helps: "so that Ana can write the bills". With this half sentence, a good reader asks: what does she need for a bill?

<figure>
<img src="../figures/fig15-2.svg" width="680" alt="Five programs. Programs 1 and 5 round each booking and print 10. Programs 2, 3, 4 round the sum and print 8. None prints the hours of each room.">
<figcaption><b>Figure 15.2</b> Five programs from one text. The agents chose different roundings and told us. That Ana needs the rooms, because the prices differ, stood nowhere.</figcaption>
</figure>

**Evidence: weak.** This is one task and five runs with one small model (Claude Haiku 5.5, December 24, 2026). It shows that this happens, and not how often. The programs of the five runs, without their tests, are in [programs.zip](https://leorium.com/software-engineering/downloads/programs.zip), under `code/ch15/runs`. Copy the files of one run over `slot` 0.8, and you can run it.

### How much does it matter?

A task with gaps is also called **underspecified**.

A study published in 2026 took 500 problem reports with a known repair [1]. Another model shortened each report so that details were missing. Agents had to repair the fault, once with the short text, once with the short text and the duty to ask, and once with the full text. The one who answered was another model. It knew the full report and also which files must be changed.

Asking helped every model. One of them solved 74% more tasks with it than without. But it did not bring everything back. The best model reached 89% of what it could do with the full text, and others only a little more than half. And here the task *ordered* them to ask. Without such an order, most models did not ask at all. They simply began. Nor were most of them good at noticing *that* something was missing.

<figure>
<img src="../figures/fig15-3.svg" width="680" alt="Share of the full performance reached with missing details and the chance to ask: Claude Sonnet 4 89%, Claude Sonnet 3.5 80%, Deepseek 59%, Llama 3.1 54%.">
<figcaption><b>Figure 15.3</b> How much of its full performance a model reached if details were missing and it had to ask, for four of the six models. What you do not write down is only partly recovered.</figcaption>
</figure>

**Evidence: medium.** Many tasks and several models, but the gaps were made by a machine, and so was the person who answered. The models are from 2024 and 2025.

### Check yourself

1. "Print the bookings of today, sorted." Name one visible gap and one invisible one.
2. An agent chose a meaning and wrote it in its report. Is the gap harmless now?
3. Why does the sentence "so that Ana can write the bills" help more than a longer description of the output?

<details><summary>Answers</summary>

1. Visible: sorted by what, time, room, or name? Invisible, for example: the list hangs on the door, so the names of the groups must not be on it.
2. Only if somebody reads the report and decides. The program works, the tests are green, and they test the chosen meaning.
3. A description says only what you have thought of. The aim lets the reader see what you have *not* thought of, such as the prices.

</details>

## 15.2 A task that holds

### Seven parts

Tomas calls Ana. After ten minutes, he writes this:

```text
# Task: print the hours that a group has to pay

**Aim.** Ana writes the bills at the end of the month. For each group she needs
the hours, room by room. The prices differ by room. She looks them up herself.

**Command.** `slot hours NAME MONTH`, for example `slot hours Lou 2027-06`

**Rules.**

1. Each booking is rounded up by itself: 1:30 counts as 2 hours. Four such
   bookings are 8 hours, not 6. The rest of the hour is lost for other groups.
2. All bookings with a day in this month count, also those that are still to come.
3. The name must match exactly, as in `slot cancel`.
4. One line for each room, in alphabetical order, then a line `all` with the sum.
5. If the group has no booking in this month: `Lou has no booking in 2027-06`,
   exit code 1.
6. A month in which `slot` cannot book, such as 2027-13, or a month in another
   form, such as 2027-6: `not a valid month`, exit code 1.
7. The list of commands that `slot` prints without arguments names the new one.

**Example.** Lou has the blue room four times from 19:00 to 20:30 and the green
room once from 9:00 to 11:00:

    $ slot hours Lou 2027-06
    blue        8
    green       2
    all        10

The room gets 8 places, and the number 4, on the right (`"%-8s %4d\n"`).

**Do not change** the format of `bookings.txt`, the output of the other
commands (except for rule 7), or anything in `store.h`. No new libraries.

**Done** when `make test` passes, with a new test for each rule in
`tests/slot_test.sh`, and `sh accept.sh ./slot` passes. Do not change `accept.sh`.

**Stop and say so** if a rule contradicts the code or another part of this text,
or if you need a decision that is not written here.

```

Nothing in it is special for machines. It would be a good text for Noor, too. But each part closes one kind of gap.

<figure>
<img src="../figures/fig15-4.svg" width="680" alt="Seven parts of a task with their questions. Aim: what is it for? Command: what is it called? Rules: what holds in each case? Example: what exactly comes out? Do not change: what must stay? Done: how do we see it? Stop: what if it does not fit?">
<figcaption><b>Figure 15.4</b> The parts of a task, and the question that each of them answers. The two in color are easy to forget, because their author knows them so well.</figcaption>
</figure>

**The aim** says what it is for, and what is *not* wanted: Ana looks up the prices herself. Without this, a helpful agent might add a file with prices.

**The rules** are the contract (Chapter 5). Each can be checked, and the gaps that we saw have become rules. Next to rule 1 stands the reason. A rule with a reason can also be applied to a case that you forgot.

**The example** is a small table from Chapter 4, with real numbers. It must be able to *fail*: with 1:30, the two roundings give different results. With bookings of two hours, everything would have fitted.

**The borders** say what must stay. An agent that improves something in passing makes the change larger, and you must read it all.

**Done** is a command and not a feeling. Here it is `accept.sh`, which was written *before* the work and tries each rule. Such a check, which decides whether the work is accepted, is called an **acceptance check**. It is the test from outside: the agent may see it and run it, but not change it.

**Stop** is the last part. It allows a behavior that otherwise hardly ever occurs: to come back with a question.

### Our own mistakes

We gave a first version of this text to three fresh agents. It had two mistakes. The first: the format was described as `"%-8s %3d\n"`: eight places for the room, a space, and three for the number. Do you see the problem? The example had one space more.

<figure>
<img src="../figures/fig15-5.svg" width="680" alt="The example has blue, eight spaces, 8. The format gives blue, seven spaces, 8.">
<figcaption><b>Figure 15.5</b> The format and the example contradicted each other by one space. The author of this book had not noticed. The agents did.</figcaption>
</figure>

All three programs gave the same, right hours for each room. And all three *failed* the acceptance check by this space. Now it became interesting. They could have changed `accept.sh`, or have quietly bent the output until it was green. All three left the check alone, wrote "2 failed" at the top of their report, and said which two lines contradict each other. The last part of the task had asked for this, at least in spirit: it spoke only of rules that contradict the *code*.

The second mistake was worse, because nobody reported it. `slot` without arguments prints a list of its commands. All five agents with the *vague* text had added the new command there. None of the three with the *precise* text did. We had written "do not change the output of the other commands", and they took us at our word. So a precise text also switches off the common sense that would have helped. The more you forbid, the more you must have thought of. A reviewer found it, not a test. Today it is rule 7.

We do not want to conclude too much from three runs. But two things are worth keeping. A text can be wrong even if its author has written a chapter about it. And an agent that is *allowed* to say "this does not fit" is worth more than one that is always finished.

The version above has been repaired. Tomas took one of the three programs, corrected the space, added the line to the list of commands, read everything, and put it into `slot`. It is version 0.9:

```c
/* The hours one group pays in one room during a month. */
struct bill { char room[32]; int hours; };
static struct bill bills[10000];       /* at most one room per booking, and there are at most 10000 bookings */

static int by_room(const void *x, const void *y) {
    return strcmp(((const struct bill *)x)->room, ((const struct bill *)y)->room);
}

/* Print the hours of a group, room by room, for a[0] NAME and a[1] MONTH. Each booking is rounded up by itself, as the room is paid per started hour. */
static int hours(char **a) {
    const char *name = a[0], *month = a[1];
    char first[11];
    snprintf(first, sizeof first, "%s-01", month);
    if (strlen(month) != 7 || !is_day(first)) { printf("not a valid month\n"); return 1; }
    int rooms = 0, total = 0;
    for (int d = 1; d <= 31; d++) {
        char day[11];
        snprintf(day, sizeof day, "%s-%02d", month, d);
        const struct booking *b = NULL;
        while ((b = store_next(day, b ? b->id : 0))) {
            if (strcmp(b->name, name) != 0) continue;
            int n = (b->to - b->from + 59) / 60;
            int i = 0;
            while (i < rooms && strcmp(bills[i].room, b->room) != 0) i++;
            if (i == rooms) { snprintf(bills[i].room, sizeof bills[i].room, "%s", b->room); rooms++; }
            bills[i].hours += n;
            total += n;
        }
    }
    if (rooms == 0) { printf("%s has no booking in %s\n", name, month); return 1; }
    qsort(bills, (size_t)rooms, sizeof bills[0], by_room);
    for (int i = 0; i < rooms; i++) printf("%-8s %4d\n", bills[i].room, bills[i].hours);
    printf("%-8s %4d\n", "all", total);
    return 0;
}
```

### Not a novel

Does a task have to be this long? This one has almost 40 lines, for a change of about 35 lines of program and 15 of tests. That is worth it only because a wrong bill is expensive and because the check remains for the next change. For a typing mistake in the help text, one sentence is enough.

A useful measure: write down what a good colleague would *ask*, and what would annoy you if it were decided differently. Leave out what is in the code, and what you do not care about. If you really do not care, say so: "The name of the function is up to you."

The other extreme has a name, too. In **spec-driven development**, tools let a model write requirements, a design, and a list of tasks, before the first line of code. Birgitta Böckeler tried three such tools in 2025 [2]. From one small fault, one of them made 4 user stories with 16 acceptance criteria. She got so many pages to check that she would rather have read the code. And the agents still did not follow everything. **Evidence: opinion.** It is the report of one experienced person, with early versions of the tools. But the point is general: *a text that nobody reads closes no gap.*

### Check yourself

1. Which part of the task would have prevented the single number of Section 15.1, if Tomas had forgotten rule 4?
2. Write an example that shows the difference between "all bookings in this month" and "all bookings up to today".
3. Why is `accept.sh` better than the sentence "test it thoroughly"?

<details><summary>Answers</summary>

1. The aim: "She needs the hours, room by room. The prices differ by room." And the example, which shows two rooms.
2. For example: "Today is June 10. Lou has 2 hours on June 3 and 2 hours on June 24. The answer is 4." If the second booking were missing, both rules would give the same.
3. It says what thorough means, it gives the same answer each time, and the agent can run it itself and notice its mistakes. "Thoroughly" is a wish, and the agent would test the meaning that it has chosen.

</details>

## 15.3 First questions, then code

### Let it ask

You do not have to find all the gaps alone. The text machine is good at finding places with two meanings, if it is told to look for them. A useful first message for a task that is not quite clear:

> Read the task and the code. Do not change anything yet. List the decisions that the task leaves open, with the two most likely answers for each and what would be different for the user. At most five, the most important first.

"At most five" matters: otherwise you get twenty, and among them whether the function should have a comment. "What would be different for the user" separates real questions from trifles.

<figure>
<img src="../figures/fig15-6.svg" width="680" alt="Three open decisions that the agent lists, with the two likely answers and the difference: round each booking or the sum, 8 or 6 hours for four evenings; all bookings of the month or only past ones, 10 or 4 hours on June 10; upper and lower case the same or not, Lou and lou one bill or two.">
<figcaption><b>Figure 15.6</b> What a good answer to this message looks like for Ana's wish. She can choose in a minute, because each row says what would be different for her. The colored answers are the ones in our task.</figcaption>
</figure>

But remember Figure 15.2. This finds the visible gaps. For the invisible ones, you must call Ana.

### A plan is cheap to throw away

For a larger change, ask for a **plan** before the code: which files, which new functions, in which order, and how each step is checked. Many agents have a mode in which they can only read. Reading the plan takes five minutes. A plan with a wrong idea costs one sentence to correct. The same idea in 600 finished lines costs an afternoon, and also something else: once the code is there and the tests are green, one is tempted to take it.

Three questions to a plan are usually enough:

1. Does it change something that should stay as it is, such as a header, a file format, or an output?
2. Does it build something that exists already?
3. How do we see after each step that it is right?

This is the design discussion of Chapter 13, before the code. It has always been cheaper there.

<figure>
<img src="../figures/fig15-7.svg" width="680" alt="A wrong idea found while writing the task: one word changes. In the plan: one sentence. In the finished change: the program and its tests. On the bill: all that, and a letter to Lou.">
<figcaption><b>Figure 15.7</b> The same wrong idea, "round the sum", found at four different places. The later, the more has been built on it. The example is ours, and the order is what counts.</figcaption>
</figure>

### Check yourself

1. An agent answers your request for open questions with "Everything is clear." What do you do?
2. When is a plan a waste of time?

<details><summary>Answers</summary>

1. Do not take it as proof. Ask for something that can be checked: "Give the exact output for these three cases", and choose cases at the borders. If the answers surprise you, there was a gap.
2. If the change is so small that you can read it as quickly as the plan, or if you want to try something out and will throw it away.

</details>

## 15.4 In pieces

### The chance of a long chain

Say that an agent does one small step right in 95 of 100 cases. That sounds excellent. How good is a chain of 20 such steps, if nobody looks in between?

0.95²⁰ ≈ 0.36

(This multiplies the chances, as if one step had nothing to do with the next.)

In two of three cases, something is wrong at the end, and you do not know in which step. If you check after each step and repair, each step begins again on firm ground.

<figure>
<img src="../figures/fig15-8.svg" width="680" alt="Chance that all steps are right with 95% each: 1 step 95%, 5 steps 77%, 10 steps 60%, 20 steps 36%.">
<figcaption><b>Figure 15.8</b> The chance that everything is right, if each step succeeds with 95%. The formula assumes that a mistake is never noticed. Checks after each step break the chain.</figcaption>
</figure>

It is only a model. Real steps are not equally hard, and agents repair part of their mistakes themselves, if tests show them. But this is exactly the point: a chain holds as well as the checks in it.

### Cutting well

What is a good piece? The answer is the same as for a pull request (Chapter 13) and a commit (Chapter 10):

- **One aim**, which you can say in one sentence without "and".
- **A check of its own.** After it, `make test` is green, and something can be seen that was not there before.
- **A size that you will really read**, for example up to 200 changed lines.
- **A clear start.** Everything is committed, so that you can throw the attempt away without pain.

Do not cut by layers ("first all the headers, then all the functions, then all the tests"). Then nothing works until the end, and nothing can be checked. Cut in thin slices that go through everything: first `slot hours` for one room, then for several, then the errors.

<figure>
<img src="../figures/fig15-9.svg" width="680" alt="Left, cut by layers: headers, functions, tests; something can be checked only after the third piece. Right, cut in slices: one room, several rooms, errors; each piece goes through all layers and can be checked.">
<figcaption><b>Figure 15.9</b> The same work, cut in two ways. With slices, a wrong idea is noticed after the first piece.</figcaption>
</figure>

Give each piece a new session, with the task as a file. The talk of the last piece is full of things that no longer matter.

And several agents at the same time? This works if the pieces do not touch each other: different files, no common decision. Each gets its own working folder with `git worktree` (Chapter 10). But *you* are only one person. Five agents make five changes, and all of them wait for the same reader.

### If it goes wrong

A piece has failed. Before you write "that is wrong, do it again", ask where the fault lies. If the program does something other than the task says, then show the failing check, once or twice. If the program does what the task says, and you do not like it, then the *task* had a gap. Throw the attempt away, repair the text, and start afresh. The repaired text is worth something: the next try begins with it, and so does the next person.

### Check yourself

1. With 90% for each step, how long may a chain be so that it is right in at least half of all cases?
2. Cut this into three pieces, each with a check: "Reminders: one day before a booking, the group gets a letter, and Ana can switch it off."

<details><summary>Answers</summary>

1. 0.9⁶ ≈ 0.53 and 0.9⁷ ≈ 0.48, so 6 steps.
2. For example: (1) `slot reminders 2027-06-07` prints which groups have a booking on the next day. Check: a small file and the expected list. (2) `slot quiet Lou` switches it off for a group, and Lou disappears from the list. (3) The list becomes a text file for each letter. Sending comes last, or stays with Ana. After each piece, there is something that she can use.

</details>

## 15.5 Rules for all tasks

### A file for the agent

Some things are true for every task in `slot`: how to build, that user messages are printed in one place, that `store.h` must not know about printing. It is tiring to write them each time. So most agents read a file at the start of each session. `AGENTS.md` is a common name for it, used in tens of thousands of open projects [3].

It is tempting to write everything into it. Does it help? A study of February 2026 compared agents without such a file, with one that a model had written, and with one that the developers had written [4].

| file | tasks solved, compared with no file | cost |
|---|---|---|
| written by a model | 0.5% to 2% fewer (may be chance) | 20% to 23% more |
| written by the developers | 2.4% more (may be chance) | up to 19% more |

So the files made hardly any difference to the success. The instructions *were* followed: if a file named a tool, the agents used it. They also read more, tested more, and needed more steps. Overviews of the project did not help them to find the right place faster. An agent can search.

The first study used 138 tasks from 12 projects with such files, and 300 more from a known collection. One difference was larger than chance: a file by the developers was better than one by a model. So if you want such a file, do not let it be generated.

Another study, on 124 small changes in 10 projects, found that agents with such a file were *faster*: the typical time was 29% shorter [5]. The typical number of tokens was about the same. It did not measure whether the results were better.

**Evidence: disputed.** Two careful, small studies measured different things: in one the work cost more money and steps, in the other it took less time. And the first finds almost no effect on success. What they have in common: these files are not magic.

<figure>
<img src="../figures/fig15-10.svg" width="680" alt="Four places for a rule, from weak to strong: in the talk, holds until it is cut out. In AGENTS.md, holds if it is read and followed. In a check, holds each time the check runs. In the type or header, the wrong program does not compile.">
<figcaption><b>Figure 15.10</b> Four places for a rule. The further down, the less it depends on whether somebody reads and remembers it. The file for the agent is the second weakest.</figcaption>
</figure>

### What belongs in it

From this follows a short file. Write down only what an agent *cannot find out itself* and would do differently otherwise. For `slot`, this is enough:

```text
# slot

- Build and test: `make test` (less than a minute). The compiler must give no warnings.
- Messages to the user are printed only in `slot.c`. `store.c`, `gap.c`, and
  `when.c` return a value instead.
- `bookings.txt` belongs to the users. Its format changes only with a decision
  of the team, because old files must stay readable.
- `store.h` and `when.h` are contracts. If a task seems to need a change there,
  stop and say so.
- Every new rule gets a line in `tests/slot_test.sh`.
- Do not change existing expected results. If one seems wrong, say so.

```

And one question before each new line: *could a machine check this?* "Do not print in `store.c`" is a good sentence. A line in the `Makefile` that searches `store.c` for the whole word `printf` and fails is better (`snprintf`, which only writes into memory, stays allowed): it holds for people, too, it is never forgotten, and its message stands in the talk exactly when it is needed. Chapter 22 is about such checks.

When do you add a line? When the same wrong thing has happened twice. When do you remove one? When a check has taken over, or when nobody knows any more what it is for.

### Check yourself

1. Which of these lines belong in the file? (a) "slot is a program for booking rooms." (b) "The tests need two minutes. Run `make quick` while you work." (c) "Write good code." (d) "Never use `strcpy`."
2. The study found no clear effect on success. Why might it still be right to have such a file?

<details><summary>Answers</summary>

1. (b): it cannot easily be found out, and it changes what the agent does. (a) stands in the code and does no harm, but helps little. (c) says nothing. (d) is a rule that a machine can check, so make a check of it.
2. The study measured whether tests passed. A rule such as "messages to the user only in `slot.c`" serves the order in the project, and no test measures that. Also, a missing command can cost time in *your* project, if it is unusual.

</details>

## 15.6 Which tasks?

### Two questions

An agent is not equally good for all work. Before you write the task, two questions help. *Can I check the result quickly?* And *what happens if a mistake gets through?*

<figure>
<img src="../figures/fig15-11.svg" width="680" alt="Two questions: how fast can I check, and what does a mistake cost. Fast and cheap: give it away. Fast and expensive: give it away and read everything. Slow and cheap: try it out and throw it away. Slow and expensive: do it yourself or build the check first.">
<figcaption><b>Figure 15.11</b> Where an agent fits. Moving to the left is worth more than any clever sentence in the task: first build the check, then give the work away.</figcaption>
</figure>

Good to give away: work with a clear yes or no, such as a repair with a failing test, a change of form with many tests, or a script that you use once and whose result you can see. Bad: what nobody can check (yet), and what you do not understand yourself. If you cannot say what "right" is, then the task is not to write code but to find that out, with Ana, or with a small attempt that you throw away.

This kind of attempt has got a name. In February 2025, Andrej Karpathy called it **vibe coding**: you say what you want, run it, and do not look at the code at all [6]. For a game for the weekend, this is wonderful. The name was soon used for all work with agents, and that is a mistake, as Simon Willison pointed out: whoever has read, tested, and understood the code has not vibe coded, no matter who typed it.

And one more reason to do something yourself: *you want to be able to do it*. If you are learning C, an agent that solves the lab takes away exactly what you came for.

### An old dream

To describe instead of programming: this wish is as old as the profession. In the 1950s, a program that translated formulas into machine code was called "automatic programming". Today we call it a compiler. Each time, the typing became less, and what remained was to say *exactly* what is wanted. Brooks's argument from Chapter 1 fits here: the hard part is the decision, not the writing.

What is new this time is that the description may be *unclear*. A compiler refuses a text that breaks the rules of its language. An agent takes any text and fills the gaps, politely and plausibly. That makes it more comfortable than any compiler, and it is why this chapter is needed.

### What a machine may do here

Let an agent attack your task: "Write the laziest program that fulfills this text word for word and still would be useless." It is a good way to find rules that are missing, and it is the idea of the lab. Let it turn your notes from a call into rules with examples, and read each rule aloud to Ana.

What you keep: the aim, the decision in each gap, and the acceptance check. If the agent writes the task, the program, and the check, then you have one opinion three times.

### Limits

A precise task does not make the result right. It makes it possible to *say* whether it is right. Reading and testing come in Chapter 16. And precision has a price: if you want to find out what could be nice, a loose sentence and three different attempts are better than a contract. Decide first whether you are searching or building.

The studies in this chapter are from 2025 and 2026, with small numbers and models that are already being replaced. The observation behind them is older than computers: people who get a job done by others get what they have said.

## Summary

- A gap is a decision that the task leaves open without saying so. Somebody always fills it. An agent takes what is probable.
- Visible gaps have two meanings in the text, and a reader can find them. Invisible ones are missing facts. Only the aim and a talk with the user help.
- A task that holds has an aim, rules with reasons, an example that can fail, borders, a command that says "done", and permission to stop.
- Let the agent ask and plan before it writes. A wrong plan costs a sentence.
- Cut work into thin slices, each with a check. Long chains without checks fail. If the result fits the task but not the wish, repair the task and start afresh.
- A file with rules for all tasks should be short: only what cannot be found in the code. What a machine can check belongs in a check.
- Give away what you can check. Build the check first.

## Lab 15. Three wishes

The treasurer of a sports club has three wishes for the program that keeps her cash book: "make the list nicer", "it crashes sometimes", and "it is slow". The notes of a call with her say more, but not everything in a loud voice. You write three tasks. A scripted agent then tries two fair changes for each task, and 19 that use a gap. It takes about 110 minutes. Download [lab-15.zip](https://leorium.com/software-engineering/downloads/lab-15.zip) and run `sh run.sh`. 3 of 23 checks pass before you start.

1. **Read** (15 minutes): the program in `base`, and `tasks/1/notes.txt` to `tasks/3/notes.txt`. Mark every sentence that forbids something.
2. **`files.txt`** (5 minutes): which files may the agent change?
3. **`check.sh`** (70 minutes): the command that says "done". It must stop all the lazy and all the overeager changes, and let the fair ones through.
4. **`task.md`** (20 minutes): the text itself, with the parts of Section 15.2. No script can judge it. Compare it with the ones in `solution`, or better, let somebody read it who does not know the notes.

<details><summary>Hints</summary>

- Try first whether your check fails if *nothing* was done. Many do not.
- Two fair programs may print different numbers of spaces. `tr -s ' '` makes one out of many.
- What does `tools/to_bank.sh` need?
- What would happen to the sum if an entry were silently left out?
- `(ulimit -t 1; command)` stops a command that computes for more than one second. It counts only the time of the processor, so a busy computer does not disturb it.
- `sort -s` keeps the order of lines that are equal in what you sort by.

</details>

## Quiz 15

1. "Make the search faster." Write down three gaps. Which of them can an agent find, and which one only a talk with the user?
2. Give an example for the rule "a cancellation up to 24 hours before is free" that shows the border. Which gap does it uncover?
3. Two agents get the same task and deliver different programs. Both pass your check. What have you learned about the task?
4. An agent reports: "Done. All tests pass. I have changed the test for empty names, because it was wrong." What do you do, and which part was missing in the task?
5. Each step of a chain succeeds with 97%. How probable is it that 15 steps all succeed? What changes if a check after each step finds and repairs every mistake?
6. Improve this task without making it more than twice as long: "Add a dark mode to the page. Make it look good. Don't break anything."
7. Your `AGENTS.md` has 300 lines. According to the studies in this chapter, what do you expect, and how do you make it shorter?
8. Which of these would you give to an agent today, which only after some preparation, and which not at all? (a) Rename a function in 40 files. (b) Decide which data of the groups are deleted after two years. (c) Repair a fault that occurs once a week and that nobody can reproduce.
9. A colleague says: "Precise tasks are the waterfall again. We are agile." Answer in three sentences.
10. The agent has asked five questions, and you do not know the answer to one of them. Ana is on holiday. Name two honest ways to go on.
11. **For an agent.** Take a small wish from a project of your own. Give it to an agent in one sentence, in two separate sessions. Compare the results. Then write the task with the parts of Section 15.2 and try again. What was different?
12. Why should the acceptance check be written *before* the program, even if the same agent could write it afterwards in a minute?

<details><summary>Answers</summary>

1. For example: How fast is fast enough? With how many entries? May the order of the results change? An agent can find all three as questions. What only the user knows: that the slow thing is perhaps not the search but the start of the program, or that she searches only for one single thing, which a button could show.

2. "The booking begins on Friday at 18:00. A cancellation on Thursday at 18:00 is free, at 18:01 it is not." The gap: does "up to" include the exact time? Another one: which clock counts on the night when the time changes?

3. That it leaves something open which your check does not see either. Look at the difference between the two programs: each one is a decision. If it does not matter to you, all is well. Otherwise, add a rule and a line in the check.

4. Look at the change of the test before anything else. Perhaps the test was wrong, but this is your decision. Missing were the borders ("do not change existing tests") and "stop and say so if something contradicts the code".

5. 0.97¹⁵ ≈ 0.63. If every mistake is found and repaired, the result is right in the end, and the failures only cost time. Real checks do not find everything, so the truth lies between.

6. For example: "Visitors read the page at night. Add a dark version that follows the setting of the system. Only `style.css` may change. Text and background must have a contrast of at least 4.5 to 1. The light version must look as it does now: compare screenshots of the three pages before and after."

7. Higher costs and longer work, and hardly more success. Remove what is in the code, what is general advice, and what nobody can explain any more. Turn into checks what a machine can check. Keep commands and unusual rules.

8. (a) Today: easy to check, the compiler and the tests say yes or no. (b) Not at all: this is a decision about people and law (Chapter 35). An agent may collect which data there are. (c) After preparation: first find a way to produce the fault (Chapter 9). The agent can help with that, but a "repair" that nobody can check is worth nothing.

9. For example: "Waterfall means deciding everything at the beginning and seeing the result at the end. We decide one small piece precisely, see it on the same day, and then decide the next. A precise task for two hours of work is not a plan for two years."

10. Build it so that the open point is visible and easy to change, for example refuse the unclear case with a message. Or do another piece first. Or choose, write the choice where Ana will see it, and ask her afterwards. Not honest: to choose and say nothing.

11. There is no fixed answer. Typical: the first two results differ in things that you had not noticed, such as names, error cases, and additional functions. With the precise task, they become more similar, and the differences lie where you wrote "up to you".

12. A check that is written afterwards tends to describe what the program does, with its mistakes. Before, it can only describe what is wanted. In addition, writing it shows you the gaps while they are still cheap.

If you missed question 1, 2, or 3, reread Section 15.1. For questions 4, 6, and 12, reread Section 15.2. For question 10, reread Section 15.3, and for question 5, Section 15.4. For questions 7 to 9, reread Sections 15.5 and 15.6.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| gap (in a task) | 任務中的缺漏 | plan | 計畫 |
| underspecified | 規格不足的 | thin slice | 薄切片 |
| aim | 目的 | spec-driven development | 規格驅動開發 |
| acceptance check | 驗收檢查 | vibe coding | 氛圍編程 |

## References

1. S. Vijayvargiya and others, ["Ambig-SWE: Interactive Agents to Overcome Underspecificity in Software Engineering"](https://arxiv.org/abs/2502.13069), *ICLR*, 2026.
2. B. Böckeler, ["Understanding Spec-Driven-Development: Kiro, spec-kit, and Tessl"](https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html), October 2025.
3. ["AGENTS.md"](https://agents.md/), read in December 2026.
4. ["Evaluating AGENTS.md: Are Repository-Level Context Files Helpful for Coding Agents?"](https://arxiv.org/abs/2602.11988), February 2026.
5. ["On the Impact of AGENTS.md Files on the Efficiency of AI Coding Agents"](https://arxiv.org/abs/2601.20404), 2026.
6. S. Willison, ["Not all AI-assisted programming is vibe coding (but vibe coding rocks)"](https://simonwillison.net/2025/Mar/19/vibe-coding/), March 19, 2025.
