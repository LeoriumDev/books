# Chapter 9. Debugging as a method

It is Tuesday, May 11, 2027. Ana has installed version 0.5, after using 0.3 for some weeks. Her first command is a list for today:

```text
$ ./slot list 2027-05-11
the bookings cannot be read. Nothing is changed.
```

Yesterday everything worked. There are 800 bookings in the file. People will stand in front of the door at nine.

Many programmers now open the source code and stare at it. Or they change something that looks suspicious, try again, change something else. Sometimes that works. This chapter is about a way that you can use when you have no idea: ask a question that has an answer, and let the program answer it.

By the end of the chapter you should be able to:

- find a cause by hypotheses and experiments, with a diary;
- reduce a failing input by a program;
- follow the way from a failure back to its fault, over hours or months;
- choose between a debugger, `printf`, an assertion, and an old version;
- tell a repair of the cause from a repair of the symptom.

You need Chapter 3 for the debugger, and the words mistake, fault, and failure from Chapter 7.

## 9.1 Like a scientist

### The loop

You have a failure and do not know its cause. The way to find it is the one of the natural sciences:

<figure>
<img src="../figures/fig9-1.svg" width="680" alt="A loop: observation, hypothesis, prediction, experiment, conclusion. If the prediction was wrong, a new hypothesis. If it was right, a sharper hypothesis, until the cause can be switched on and off.">
<figcaption><b>Figure 9.1</b> The loop. A hypothesis that turns out to be wrong is a success, since it makes the space of causes smaller. A guess that you never test is the only thing that costs time without a result.</figcaption>
</figure>

1. **Observe.** What exactly happens, and what should happen? With which version, which input, which computer?
2. **Hypothesis.** A statement about the cause that fits everything you have seen: "One line of the file is damaged."
3. **Prediction.** If it is true, what must be visible somewhere else? "Then some line has not exactly six parts."
4. **Experiment.** Look. Change only one thing at a time.
5. **Conclusion.** The prediction was wrong: the hypothesis is dead. It was right: the hypothesis survives, and gets sharper.

A good experiment can kill the hypothesis. "Let us add a check here and see" is no experiment, if you cannot say beforehand what each result would mean.

### The diary

After twenty minutes, nobody remembers what was tried. So write it down, in one line for each step. This is Mina's diary of that Tuesday. We follow it through the chapter:

| | hypothesis | prediction | experiment | result |
|---|---|---|---|---|
| 1 | a line is damaged | a line without six parts | `awk 'NF != 6' bookings.txt` | none. *Wrong*: each line has six |
| 2 | one booking is no longer allowed | this line alone is refused | shrink the file (9.3) | *two* lines are left, each alone is fine. *Wrong* |
| 3 | the two overlap | `taken` says true for them | debugger (9.4) | true. *Right* |
| 4 | an old version has let them in | 0.2 accepts the second one, 0.2.1 does not | run both (9.4) | yes. *Right* |

It took her 25 minutes. The diary is worth more than that. It is the text for the report, it shows a colleague what is already excluded, and it stops you from going around in circles.

### Why not just think?

Experienced programmers often guess right. This is quick, and you should allow it: *one* good guess, tested at once. If it fails, change to the slow way. The danger is the second, third, and tenth guess, each with a small change in the code that stays there. After an hour, you have the old fault and three new ones.

**Evidence: opinion.** That a systematic way is faster has hardly been measured. It is the advice of nearly all experienced authors, and of the engineers who run Google's systems [1]. They, too, recommend writing down what did *not* work.

### Check yourself

1. "The server is slow. I think the database is overloaded, so I will give it more memory." What is wrong with this experiment?
2. Your hypothesis predicts that a counter is 7. It is 7. Is the hypothesis proved?

<details><summary>Answers</summary>

1. It changes something before it has looked. If the server gets faster, many reasons are possible, for example the restart. A prediction would be: "Then most of the time of a request is spent waiting for the database." This can be measured without changing anything.
2. No. Other causes may lead to 7 as well. Ask what the other hypotheses predict, and look at a place where the predictions differ.

</details>

## 9.2 Make it happen again

You can only experiment with a failure that you can **reproduce**, that is, make happen again. And in the end, only then can you show that it is gone. So the first goal is a command that fails every time, best without a person: a small script that says yes or no.

```sh
#!/bin/sh
# Does slot 0.5 refuse this file? Exit code 0 if yes.
dir=$(mktemp -d) || exit 2
cp "$1" "$dir/bookings.txt"
(cd "$dir" && "$SLOT" list 2027-04-14 | grep -q "cannot be read"); code=$?
rm -r "$dir"
exit $code

```

`$SLOT` is the path of the program. The script copies the file into an empty folder, runs the program, and looks for the message. Note three details. It works on a *copy*, since Ana's file is the only one. It looks for the *message*, not for any error. And it cleans up.

If a failure does not repeat, some input is still unknown. Chapter 7 named the usual ones: time, chance, the order of threads, what other programs do, memory that was never set. Go through them, and compare the place where it fails with one where it does not: version, system, language settings, the content of the folder, the rights of the user. The *difference* contains the cause.

Some failures come only now and then. If one shows once in 100 runs, you need about 300 good runs before you may believe that it is gone (Section 8.3).

<figure>
<img src="../figures/fig9-2.svg" width="680" alt="A failure shows in one of 100 runs. The chance that it is still there and was only not seen: after 10 good runs 90.4 percent, after 50 good runs 60.5 percent, after 100 good runs 36.6 percent, after 200 good runs 13.4 percent, after 300 good runs 4.9 percent, after 500 good runs 0.7 percent.">
<figcaption><b>Figure 9.2</b> A failure that shows in one of 100 runs, and a repair that changes nothing. How likely is it that you see only good runs all the same? After 50 runs, it is still more likely than not. Only at about 300 does it fall under 5%.</figcaption>
</figure>

For the script, let the program run 20 times, or a thousand times in a loop, and say yes if one of the runs fails.

A strange kind disappears when you look: with `printf`, with the debugger, or without optimization. This is not magic. Your looking changes the time or the place of things in memory. So it is a hint: suspect a race or a wrong memory access, and use the sanitizers of Chapter 3.

### Check yourself

1. A program fails on Ana's computer and not on yours. Give four differences that you would check first.
2. Why must the script look for the message and not only for exit code 1?

<details><summary>Answers</summary>

1. The version of the program, the data (the file), the exact command, and the system with its settings (language, time zone, free space on the disk). The data is the most frequent one, and the easiest to copy.
2. Other failures end with 1, too, for example a wrong command or a file that does not exist. When we shrink the file in the next section, we could slip from this failure to another one and find the cause of that.

</details>

## 9.3 Make it small

### Leaving out

The file has 800 lines. Which of them does the program not like? We could read them all. But we have a script that answers yes or no, so a program can search, as in Section 8.4: leave out a part, and see whether the failure is still there.

```c
int size = count / 2 > 0 ? count / 2 : 1;
for (;;) {
    bool smaller = false;
    for (int at = 0; at < count; ) {
        int n = at + size <= count ? size : count - at;
        if (!still_there(argv[1], argv[2], at, n)) { at += n; continue; }
        memmove(line + at, line + at + n, (size_t)(count - at - n) * sizeof line[0]);
        count -= n;
        smaller = true;
    }
    if (size > 1) size /= 2;
    else if (!smaller) break;       /* no single line can be left out any more */
}
```

`count` is the number of lines that are left, and the array `line` says which. The function `still_there(file, command, at, n)` writes them into a new file without the `n` lines from `at` on, and runs the script. The variable `at` goes through the list in steps of `size`. If the failure stays without a piece, the piece is gone for good. After each pass, the pieces are half as large. In the end, every single line is tried, again and again, until all that are left are needed.

```text
$ SLOT=$PWD/slot ./shrink bookings.txt "sh refused.sh"
2 lines are left after 41 runs
214: 214 2027-05-19 540 630 green judo
655: 655 2027-05-19 600 660 green Mei

```

<figure>
<img src="../figures/fig9-3.svg" width="680" alt="Ten runs. Each leaves out a part of lines 1 to 800: 1 to 400: must stay, 401 to 800: must stay, 1 to 200: out for good, 201 to 400: must stay, 401 to 600: out for good, 601 to 800: must stay, 201 to 300: must stay, 301 to 400: out for good, 601 to 700: must stay, 701 to 800: out for good. Lines 214 and 655 are needed.">
<figcaption><b>Figure 9.3</b> The first steps with 800 lines. The two runs with halves fail to help: each half contains one of the two important lines. With quarters, the first pieces go. After 41 runs, two lines are left.</figcaption>
</figure>

Two lines! Could the failure have changed on the way? `slot` 0.5 prints the same message for a damaged line. But our tool only leaves out whole lines, and they stay in order, so it cannot create a damaged one.

The result kills hypothesis 2, which said that *one* booking was the problem. At least, it kills it for these two lines: together they are enough for the failure. Whether a third line is wrong as well, we see when the first cause is gone. We did not know this before, and no reading of the file would have told us, because each of the two lines is perfectly fine.

It also shows why cutting in half, the first idea of most people, is not enough. If two things are needed together, and they are far apart, each half alone is innocent.

### Delta debugging

Andreas Zeller and Ralf Hildebrandt published this idea in 2002 under the name **delta debugging** [2]. Their method is a little cleverer than ours, and the result is of the same kind: no single piece can be left out any more. (There may still be a smaller case, if two pieces can only go together.) One of their examples was a web page with 896 lines that crashed the browser Mozilla. After 57 runs, one line was left. Of a sequence of 95 clicks and keys, three remained.

It works for everything that can be cut into pieces: lines of data, words of a command, settings, and also *changes* between two versions. For programming languages, cutting lines is too coarse, since most pieces are no longer programs. The tool C-Reduce knows C, and people use it to report faults of compilers. Its results were on average 25 times smaller than those of a tool that only leaves out lines, as its authors measured on 98 faults of compilers [3].

The effort pays even if you find the cause without it. A report with two lines is read today. One with 800 lines waits.

### How many runs?

If a few lines are needed out of $n$, each halving costs a few runs, so about as many as $\log_2 n$ times a small number: 41 for 800 lines, and about 70 for 100,000. If all 800 lines are needed, it takes 1,332 runs. The worst case is a file where each pass can take out only one line. Then the number grows with the *square* of $n$ [2]. We built such a file with 200 lines, and it took 15,284 runs. This is rare, but a limit for the time is useful.

<figure>
<img src="../figures/fig9-4.svg" width="680" alt="800 lines, 2 of them needed: 41 runs. 100,000 lines, a few needed: about 70. 800 lines, all needed: 1,332. 200 lines, the worst kind: 15,284.">
<figcaption><b>Figure 9.4</b> Runs of the tool, on a scale where each line is ten times more. What counts is not how long the file is, but how much of it is needed.</figcaption>
</figure>

### Check yourself

1. The program needs line 3 *or* line 700 to fail, one of them is enough. What will the tool leave?
2. Each run takes 20 minutes. What do you do?

<details><summary>Answers</summary>

1. One of the two. As soon as the first is gone, the other one cannot go any more. Here it is 700: at the beginning, the first half is left out, and the failure is still there.
2. First make one run faster: a smaller part of the program, no pauses, only the step that fails. Several pieces can be tried at the same time on several machines. And 41 runs of 20 minutes are 14 hours without you, over night.

</details>

## 9.4 From the failure back to the fault

### A chain

Between the fault and the failure lies a chain. The fault is executed and makes a wrong value. The value is copied, used for others, stored in a file. Long after, something becomes visible. The first link of the chain is also called the **root cause**. Zeller calls the wrong values in between an **infection** [4]. (Chapter 1 called them errors.) To debug means to follow the chain backward: this is wrong, where does it come from?

With two lines instead of 800, we can look into the program at the place where it says no:

```text
$ gdb -q ./slot
(gdb) break valid
Breakpoint 1 at 0x1cb4: file store.c, line 31.
(gdb) run list 2027-05-11
Breakpoint 1, valid () at store.c:31
31	    for (int i = 0; i < count; i++)
(gdb) print count
$1 = 2
(gdb) print all[0]
$2 = {id = 214, day = "2027-05-19", from = 540, to = 630, room = "green", name = "judo"}
(gdb) print all[1]
$3 = {id = 655, day = "2027-05-19", from = 600, to = 660, room = "green", name = "Mei"}
(gdb) print good(&all[1])
$4 = true
(gdb) print taken(&all[1], 1)
$5 = true

```

We stop in `valid` and ask with the program's own functions. `good` says the second booking is fine. `taken` says true: the time is already taken. Number 214 lasts from 540 to 630 minutes, that is 9:00 to 10:30, and number 655 begins at 600, that is 10:00. Two groups were promised the green room for the same half hour.

So the program is *right* to refuse. The infection is in the file. Who has put it there?

### Asking old versions

The file must have been written by an earlier version. We have them all. Each gets the first booking, and then the second one as a command:

```text
$ ./slot book green 2027-05-19 10 11 Mei
version 0.2    booked: number 215
version 0.2.1  sorry, green is taken
version 0.3    sorry, green is taken
version 0.5    sorry, green is taken

```

<figure>
<img src="../figures/fig9-5.svg" width="680" alt="Timeline 2027. February 3: version 0.2, the fault. Between then and March 1: booking 655 overlaps with 214. March 1: version 0.2.1, the fault is repaired. April 2: version 0.3.1 checks the file. May 19: the two groups would meet. May 11: Ana installs 0.5, the failure.">
<figcaption><b>Figure 9.5</b> The whole chain. The fault lived for 26 days and was repaired. What it left behind waited in the file until a stricter program came. The two groups are to meet on May 19, eight days after the failure.</figcaption>
</figure>

Version 0.2 brought the half hours, and it compared only the full ones. Tomas repaired this in March, in version 0.2.1. But a repair of the program does not repair the *data*. The wrong booking stayed in the file, and versions 0.2.1 and 0.3 read it without a word. Then, in April, Chapter 5 taught `slot` to check what it reads.

Ana had 0.2 in February and 0.3 from March on. Only Mina and Tomas had tried out the versions after that, so for Ana, 0.5 is the first new version since March.

This is why "it worked yesterday, so the last change is to blame" is often right and sometimes wrong. The last change *showed* it. A quick "repair", to take out the check again, would have made the message go away, and on May 19 two groups would have met in the green room.

### Halving the way

When the chain is long, do not follow it step by step. Look in the middle: is the state still right there? If yes, the fault comes later. If not, earlier. Ten such questions narrow 1,000 steps to one.

<figure>
<img src="../figures/fig9-6.svg" width="680" alt="Sixteen steps from the fault to the failure. Look at step 8: right. Step 12: wrong. Step 10: wrong. Step 9: right. So step 10 made the first wrong value.">
<figcaption><b>Figure 9.6</b> Halving works for steps in time, for layers of a program, and for versions. It needs a question with a clear answer at each place: is this value right?</figcaption>
</figure>

This is what assertions are for. Each one asks the question at its place, at every run. The closer they stand to where wrong values are born, the shorter the chain. For versions, Git has a command that does the halving. It is part of Chapter 10.

### Comparing good runs with bad ones

There is a second way to narrow the place, and a program can do it alone. Run many tests, and note which lines take part in each. A line that takes part in the bad runs and not in the good ones is suspicious. Here is a small function with a fault:

```c
/* An hour costs 10, from 5 hours on only 9. On a weekend 5 more. Members pay half. */
static int fee(int hours, int weekend, int member) {
    int price = hours * 10;                         LINE(1)
    if (weekend)    { price += 5;                   LINE(2) }
    if (hours >= 5) { price -= 5;                   LINE(3) }
    if (member)     { price /= 2;                   LINE(4) }
    return price;
}
```

<figure>
<img src="../figures/fig9-7.svg" width="680" alt="Lines and runs. 2 h, right: lines 1. 2 h, weekend, right: lines 1, 2. 5 h, right: lines 1, 3. 2 h, member, right: lines 1, 4. 8 h, wrong: lines 1, 3. 6 h, both, wrong: lines 1, 2, 3, 4">
<figcaption><b>Figure 9.7</b> Six tests, two of them fail. The line with the fault takes part in both bad runs, and in only one good run. It would be right for 5 hours, by chance: 50 − 5 = 5 · 9.</figcaption>
</figure>

The numbers at the bottom come from a formula called **Ochiai**. With $b$ bad and $g$ good runs through the line, and $B$ bad runs in total, it is

$$\frac{b}{\sqrt{B \cdot (b+g)}}.$$

For the third line this is $2/\sqrt{2 \cdot 3} = 0.82$. It would be 1 if the line were in all bad runs and in no good one. The method is known as **fault localization**.

Does it help? A comparison with 395 real faults in Java programs is sobering [6]. Even a mixture of the best methods had a line that must be repaired among its first ten suspects in only 45% of the cases. Half of all such lines were there in 31%. In an experiment with 34 graduate students, a list of suspects made the ten best ones faster in the easier task, and did not help in the harder one [7]. Most of them did not walk down the list line by line. They jumped to the lines that fitted an idea.

**Evidence: medium.** Real faults and real people, but one language, and two small tasks. The list is a source of hypotheses.

### Which tool?

| question | tool |
|---|---|
| Where does it crash, and who has called this function? | debugger, the call stack (`bt`) |
| What are the values at this place? | debugger, breakpoint with a condition; or `printf` |
| Who changes this variable? | debugger, watchpoint (`watch x`; in lldb `watchpoint set variable x`) |
| How does a value develop over 10,000 steps? | `printf` into a file, then `grep` and `awk` |
| What does the program ask the system for? | `strace` (Linux), Chapter 3 |
| A wrong memory access? A race? | the sanitizers, before anything else |
| Since when? | old versions, Chapter 10 |

On a server that runs for many people, you can stop nothing. There, only what the program writes about itself helps (Chapter 28).

### Check yourself

1. A total at the end of a report is wrong by 0.30. The report goes through five functions. Describe two experiments that halve the way.
2. A variable has the right value at line 40 and a wrong one at line 90, and none of the lines between mentions it. What do you suspect, and which tool do you take?

<details><summary>Answers</summary>

1. Check by hand what the third function returns for a small input that fails. If it is right, the fault is in the fourth or fifth. Or give the third function a right input that you have calculated by hand, and see whether the end is right.
2. Someone writes through a pointer or past the end of an array that lies next to it. First run with the sanitizers. If they say nothing, set a watchpoint: the debugger stops at the instruction that changes it.

</details>

## 9.5 Repair the cause

### When do you know it?

You have found the cause when you can switch the failure on and off, and when your explanation covers *all* observations. Why only since today? Why only this file? If one thing does not fit, the diary is not finished.

Before the repair, write the test that fails (Section 7.7). Then repair, and see the test pass. Then ask three more questions.

- **Are there more of the same?** Whoever compared only full hours here may have done it elsewhere. Search for the pattern. Here: does the file contain more such pairs? No, `shrink` would have needed only one, so we took one of the two lines out and ran the program again. It read the rest.
- **What has it already damaged?** Files, prices, letters that were sent. This is often more work than the repair.
- **Why did it take so long to find?** Make the next time easier.

For the last question, there was a clear answer. The program *knew* what was wrong. It had the two bookings in its hands and said only "cannot be read". Mina's version 0.5.1 needs no debugger any more:

```text
$ ./slot list 2027-05-11
bookings.txt, line 655: number 655 overlaps with number 214
Nothing is changed.

```

```c
/* The first thing that is wrong with this booking as the next one of the list, in words. Or NULL if it is right. */
static const char *wrong(const struct booking *b) {
    static char text[100];
    if (!good(b) || b->id < 1) return "this is not a booking";
    if (count == MAX) return "there are too many bookings";
    if (count && b->id <= all[count - 1].id) return "the number must be higher than the one before";
    int other = taken(b, count);
    if (!other) return NULL;
    snprintf(text, sizeof text, "number %d overlaps with number %d", b->id, other);
    return text;
}

static char problem[200];
const char *store_problem(void) { return problem; }

bool store_open(void) {
    count = 0;
    FILE *f = fopen(DATA, "r");
    if (!f && errno == ENOENT) return true;     /* no file yet: no bookings */
    if (!f) { snprintf(problem, sizeof problem, "%s cannot be opened", DATA); return false; }
    char line[200]; const char *why = NULL; int number = 0;
    while (!why && fgets(line, sizeof line, f)) {
        struct booking b; int end = 0;
        number++;
        if (!strchr(line, '\n') && !feof(f)) { why = "this line is too long"; break; }
        if (line[strspn(line, " \t\r\n")] == 0) continue;        /* somebody may have opened the file and left an empty line */
        int parts = sscanf(line, "%d %10s %d %d %31s %31s %n", &b.id, b.day, &b.from, &b.to, b.room, b.name, &end);
        why = parts == 6 && line[end] == 0 ? wrong(&b) : "this is not a booking";
        if (!why) all[count++] = b;
    }
    if (why) snprintf(problem, sizeof problem, "%s, line %d: %s", DATA, number, why);
    else if (ferror(f)) { why = "error"; snprintf(problem, sizeof problem, "%s cannot be read", DATA); }
    fclose(f);
    return !why;
}
```

Which of the two groups gets the room is not for a program to decide. Ana calls them both. Then she takes one line out of the file.

### Plausible and correct

Marcel Böhme and others gave 27 real faults in C programs to eleven professional programmers and one researcher, with a test that failed [5].

<figure>
<img src="../figures/fig9-8.svg" width="680" alt="Repairs by 12 programmers: written repairs: 290, make the test pass: 282, really correct: 182">
<figcaption><b>Figure 9.8</b> Of 290 repairs, nearly all made the failing test pass. After a careful review, more than a third were still wrong. Most of these broke something else or did not repair the whole fault.</figcaption>
</figure>

**Evidence: medium.** The programmers did not know the programs before, the group was small, and they worked at home and wrote down their own results. But the faults are real, and so is the experience of the people.

One test is one example. A repair that only makes this example pass may be a repair of the symptom: an `if` for the special case, a larger array, a second attempt after an error. Ask of each repair whether it removes the place where the *first* wrong value was born.

### Check yourself

1. A program crashes when a name is `NULL`. Repair A: `if (!name) return;`. When is this right, and when does it hide the cause?
2. After a restart, the failure is gone. What have you learned?

<details><summary>Answers</summary>

1. It is right if the contract allows a missing name and says that nothing happens then. If the contract demands a name, the fault is where the `NULL` comes from. The new line makes the crash silent, and a booking will be missing without a message.
2. That the cause is in a state that a restart clears: memory, a file that was open, a connection. This is a real hint. But the failure will come back. Before the next restart, save what you need: the logs, the state of the memory, the list of processes.

</details>

## 9.6 How it is really done

### Time

How much time goes into debugging? People like to say "half". Abdulaziz Alaboudi and Thomas LaToza watched 15 sessions of professional programmers who showed their work live [8]. It was 48% of the time on average, but between 13% and 95% in the single sessions. After about eight minutes of programming, the next search for a fault began. Most were short: faults of the last minutes, found at once. For the few faults that somebody had reported, it took 51 minutes on average.

Moritz Beller and others recorded the work of 458 programmers in their editors [9]. In 91 of 100 sessions, nobody started the debugger. (Not every session had something to debug.) In a survey by the same authors, most knew its main features well. Those who did not use it found tests, `printf`, or other ways more effective.

**Evidence: medium.** Both studies watched real work, with different methods. That few start a debugger does not show that they are right.

`printf` is not a shame. It is fast, works everywhere, and shows a development over time. Use it like an experiment: print the value that your hypothesis is about, together with its name and place. And take it out afterward.

### Talking

An old piece of advice says: explain the problem to someone, line by line, even to a rubber duck on the desk. It works surprisingly often. In explaining, you must say what you *assume*, and one of the assumptions is wrong. The second pair of eyes helps for the same reason. If you ask a colleague, bring the small case and the diary.

And stop after some time. Many causes were found on the way home.

### From "bug" to tools

<figure>
<img src="../figures/fig9-9.svg" width="680" alt="Timeline: 1947 moth in the Mark II; 1986 gdb; 2002 delta debugging; 2012 AddressSanitizer and C-Reduce; 2014 rr records a run; 2025 language models with a debugger.">
<figcaption><b>Figure 9.9</b> The tools became better at each step of the loop: seeing, repeating, making small. The hypothesis is still the work of a person, or, since a few years, partly of a model.</figcaption>
</figure>

The word was used by engineers long before computers. In 1947, people at Harvard found a real moth in a relay of the Mark II computer and taped it into the diary: "First actual case of bug being found." So one of the oldest records of debugging a computer is a page of a diary.

Newer tools attack the hardest part, the failure that does not repeat. The program rr records one run of a program on Linux, and you can play it back as often as you like, also *backward*: from the wrong value to the instruction that wrote it.

### What a machine may do here

Finding faults is one of the tasks that are used to measure coding agents. They are good at reading 50 files quickly and at having many hypotheses. They are weaker where the program must be *asked*. In a study at Microsoft in 2025, language models had to repair 300 faults of real Python projects [10]. The best of the tested models repaired 37% when it could read, change, and run the code, and 48% when it could also stop it in a debugger. Weaker models gained nothing or got worse. The tool alone does not help. One must also know what to ask.

**Evidence: medium.** One study with older models and one kind of task. A test decided what counted as repaired, so read "repaired" as "plausible".

Give an agent the small case and the script that says yes or no. Ask for the *cause* first, with an experiment that shows it, and only then for a repair. Typical bad repairs are the same as with people, only faster: a check that hides the symptom, a longer waiting time, or a changed test. If the agent says "the problem was probably", ask for the prediction.

### Limits

The method finds the cause of a failure that you can observe. It does not tell you which failures you have not seen yet. With a large system, "the" cause may not exist: three harmless things came together. Chapter 28 is about that. And sometimes finding the cause is not worth it. A small program that you will throw away tomorrow can be restarted today.

## Summary

- Observe, state a hypothesis, predict, experiment, conclude. Write each step into a diary.
- First make the failure repeatable, with a script that says yes or no.
- Then make it small. A program can leave out pieces until only the needed ones are left. Halves alone are not enough.
- Follow the chain of wrong values back to the first one, best by halving. The last change often only shows the fault.
- A repair of the program does not repair its data.
- Repair the cause, write the test first, look for more of the same, and make the next failure easier to understand.
- A test that passes makes a repair plausible, not correct.

## Lab 9. Three wrong evenings

The till of a small museum gives wrong numbers on three days, for three different reasons. You write the tool that makes the days small, find the causes, and repair them. It takes about 110 minutes. Download [lab-09.zip](https://leorium.com/software-engineering/downloads/lab-09.zip) and run `sh run.sh`. 1 of 16 checks passes before you start.

1. **`shrink.c`** (35 minutes). Everything but the main loop is there. The checks count your runs. Careful: when a line is gone, one that was tried before may have become unnecessary.
2. **Three causes** (45 minutes). Shrink each day. Then find the place where the first wrong value is born, with a debugger or with `printf`. Keep a diary. Write for each fault a case of at most four lines that shows this fault and no other.
3. **Repair** (30 minutes). `till.c` is compared with a slow twin, on the three days and on 40 random ones. So a repair of the symptom will not pass.

<details><summary>Hints</summary>

- Part 1: after you take out a piece, the next one is already at `at`. If you move on, you skip it, and need more runs.
- Day 1: what is the difference between the last line that is left and all other sales?
- Day 2: the income is right, but guests are missing. From which hour?
- Day 3: the wrong number appears at a sale. Which *earlier* line made the price wrong?

</details>

## Quiz 9

Work on paper. Plan 60 minutes.

1. Put in order: write a failing test, form a hypothesis, make the input small, repair, look for more of the same, make the failure repeatable, look at other data that is damaged. Which one can you exchange with its neighbor?
2. "The program crashes on Mondays." Write two hypotheses, and for each a prediction that the other one does not make.
3. **Do it by hand.** A file has lines 1 to 8. The failure needs lines 2 and 7. Use the program of Section 9.3 with sizes 4, 2, 1. Write down each run and what is left. How many runs, without the first and the last one?
4. **Calculate.** A failure shows in 1 of 20 runs. You have changed something, and 30 runs are good. How probable is that if the change did nothing? How many good runs do you want?
5. **Find the flaw.** "I added a `sleep(1)` before the read, and the error is gone. Fixed."
6. **Find the flaw.** A diary says: "10:05 changed the buffer to 200 and the compiler to `-O0`, updated the library. Works now."
7. A sorting program gives a wrong order for one file with 50,000 numbers. The result has all numbers. Describe your first four steps.
8. **Choose the tool** and say why: (a) an index is sometimes 1 too large in a loop with a million rounds; (b) a program stops with "Segmentation fault"; (c) a global variable changes, and nobody knows where; (d) a customer's report from a server on which you may not stop anything.
9. In Figure 9.5, name the mistake, the fault, the infection, and the failure. At which three places could the chain have been cut?
10. **Judge.** Ana wants the program to work *now*. Would you take out the check in `store_open` for today? Give an alternative that takes 10 minutes.
11. **Design.** Write the text of a good report for the failure of this chapter, in at most eight lines, for a programmer who does not know Ana.
12. **Refute or defend.** "A good programmer does not need a debugger."

<details><summary>Answers</summary>

1. Make the failure repeatable, make the input small, hypothesis, failing test, repair, more of the same, damaged data. The last two can be exchanged. A first hypothesis often comes earlier and helps to make the input small, and the failing test can come right after the small input.

2. For example: (a) the weekly report runs on Mondays and needs the memory. Prediction: if we start the report on a Thursday, it crashes on Thursday. (b) The text of the day has more letters or another number (Monday = 0 or 1), and code handles it badly. Prediction: on another computer without the report, with the clock set to a Monday, it crashes.

3. Size 4: without 1–4, no failure, keep. Without 5–8, keep. Size 2: without 1–2, keep; without 3–4, still there, out; without 5–6, out; without 7–8, keep. Left: 1, 2, 7, 8. Size 1: without 1, out; without 2, keep; without 7, keep; without 8, out. Left: 2, 7. One more pass, because something was taken out: 2 keep, 7 keep. That is 2 + 4 + 4 + 2 = 12 runs.

4. 0.95³⁰ = 21%. That is not rare at all. For 1%, you need ln 0.01 / ln 0.95 = 90 runs, for 5% about 59 (rule of three: 60).

5. It changed the time, and so it is a hint at a race: somebody else writes the file, and one second is usually enough. On a slow day, it will not be. The experiment is good, the conclusion is wrong. Now look for who writes, and wait for the *event*, not for a time.

6. Three changes at once. Nobody knows which one helped, and `-O0` can hide a wrong memory access. Go back, and make one change at a time, each with a prediction.

7. A script that answers whether the output is in order. Make the file small with it, until two or three numbers are left. Look at them: are they large, negative, equal? State a hypothesis, for example that the comparison calculates `a - b` and overflows. Test it with two numbers that you have made up to fit it.

8. (a) A breakpoint with a condition (`if i >= n`), or an assertion. A million stops or lines would be useless. (b) The sanitizer or the call stack in the debugger: they name the place at once. (c) A watchpoint. (d) Its logs, and a copy of its data on your own machine, to make it happen again there.

9. Mistake: Tomas thought of full hours only. Fault: the comparison in version 0.2. Infection: booking 655 in the file. Failure: Ana's message in May. Cut: a test with half hours before 0.2 was given out; a check of the old file together with the repair in 0.2.1; and a message in 0.3.1 that names the lines, or a hint in the release to try it on a copy first. (An assertion in 0.2 with its own wrong comparison would not have helped.)

10. No. `slot` would then work with data that it was not made for, and nobody would talk to the two groups. Alternative: a copy of the file, one of the two lines out, Ana calls the groups today. Or she goes back to version 0.3 for this day, which still reads everything, if no booking is lost by that.

11. For example: "slot 0.5 (from the web page, macOS 27) refuses my file, 0.3 reads it. `slot list 2027-05-11` prints 'the bookings cannot be read' and ends with 1. I expected the list. The attached file has two lines, and each alone is accepted. Numbers 214 and 655 are in the green room on May 19 and share the time from 10:00 to 10:30. The second one was accepted by version 0.2. I think 0.5 is right to refuse, but the message should name the lines."

12. Partly. For many faults, tests, assertions, and `printf` are enough, and most sessions of the study had no debugger. But a watchpoint, or the state of a program at the moment of a crash, can save hours. Someone who does not know the tool cannot judge when it would have been faster.

If you missed question 1, 2, or 6, reread Section 9.1. For 4 and 5, reread 9.2; for 3 and 7, 9.3; for 8 and 9, 9.4; for 10, 9.5.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| hypothesis | 假說 | delta debugging | 差異除錯 |
| to reproduce | 重現 | breakpoint | 中斷點 |
| infection (wrong state) | 錯誤狀態的感染 | watchpoint | 監看點 |
| root cause | 根本原因 | symptom | 症狀 |
| fault localization | 錯誤定位 | regression test | 迴歸測試 |

## References

1. Chris Jones, ["Effective Troubleshooting"](https://sre.google/sre-book/effective-troubleshooting/), in *Site Reliability Engineering*, 2016, Chapter 12.
2. Andreas Zeller and Ralf Hildebrandt, ["Simplifying and Isolating Failure-Inducing Input"](https://www.cs.purdue.edu/homes/xyzhang/fall07/Papers/delta-debugging.pdf), *IEEE Transactions on Software Engineering* 28(2), 2002.
3. John Regehr and others, ["Test-Case Reduction for C Compiler Bugs"](https://users.cs.utah.edu/~regehr/papers/pldi12-preprint.pdf), *PLDI*, 2012.
4. Andreas Zeller, *Why Programs Fail: A Guide to Systematic Debugging*, 2nd edition, 2009.
5. Marcel Böhme and others, ["Where Is the Bug and How Is It Fixed? An Experiment with Practitioners"](https://mboehme.github.io/paper/FSE17.pdf), *ESEC/FSE*, 2017.
6. Spencer Pearson and others, ["Evaluating and Improving Fault Localization"](https://homes.cs.washington.edu/~rjust/publ/fault_localization_effectiveness_icse_2017.pdf), *ICSE*, 2017.
7. Chris Parnin and Alessandro Orso, ["Are Automated Debugging Techniques Actually Helping Programmers?"](https://doi.org/10.1145/2001420.2001445), *ISSTA*, 2011.
8. Abdulaziz Alaboudi and Thomas D. LaToza, ["An Exploratory Study of Debugging Episodes"](https://arxiv.org/pdf/2105.02162), 2021.
9. Moritz Beller, Niels Spruit, Diomidis Spinellis, and Andy Zaidman, ["On the Dichotomy of Debugging Behavior Among Programmers"](https://doi.org/10.1145/3180155.3180175), *ICSE*, 2018.
10. Xingdi Yuan and others, ["debug-gym: A Text-Based Environment for Interactive Debugging"](https://arxiv.org/pdf/2503.21557), 2025.
