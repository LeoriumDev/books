# Chapter 13. Code review

A choir has reserved the green room for three Mondays with `slot repeat`. Now it dissolves, and Ana has to cancel the numbers 2, 3, and 4 one by one. For a dance group it was 40 numbers. Noor, who is new in the team, builds something for it. She sends her change with one sentence:

> **feat: cancel several bookings at once**
>
> `slot cancel 2 4` cancels a whole series. All tests pass.

```diff
--- a/slot.c
+++ b/slot.c
@@ -99,0 +100,11 @@
+/* Cancel the bookings from first to last. */
+static int cancel_range(const char *first, const char *last) {
+    int n = 0;
+    for (int id = atoi(first); id < atoi(last); id++) {
+        if (store_cancel(id)) n++;
+        if (keep() != 0) return 1;
+    }
+    printf("canceled: %d bookings\n", n);
+    return 0;
+}
+
@@ -133,0 +145 @@
+    if (argc == 4 && strcmp(argv[1], "cancel") == 0) return cancel_range(argv[2], argv[3]);
--- a/tests/slot_test.sh
+++ b/tests/slot_test.sh
@@ -44,0 +45,2 @@
+expect 0 "booked: 3 days, numbers 7 to 9" repeat green 2027-06-07 9 11 Lou 2027-06-21
+expect 0 "canceled: 2 bookings" cancel 7 9

```

It is short, and the tests are green. Take five minutes before you read on. Would you say yes?

It contains at least four faults that a user will meet, and one of them deletes the bookings of a stranger. Mina finds them in a quarter of an hour. This chapter shows how she reads, how she writes it down so that Noor's second version becomes good, and how much one may expect from it.

By the end you should be able to:

- read a change in an order that finds the important things first;
- write comments that lead to a better version and not to a quarrel;
- cut and describe your own change so that a review of it is worth something;
- say what reviews find and what they do not find, with numbers;
- decide what a machine may review, and what remains with people.

You need contracts (Chapter 5), testing (Chapter 7), and the difference between changes of form and of behavior (Chapter 12).

## 13.1 Reading a change

### What it is

**Code review** means that somebody else reads a change before it becomes part of the product. In most teams it happens in a tool: the author pushes a branch and asks for the merge. This request, with the text, the difference, and the discussion, is called a **pull request** or merge request; at Google it is a *change list*. The automatic tests run first. Then a person reads and writes comments, the author answers with a new version, and at some point the person says yes. Only then does it go to `main`.

### First the question, then the code

Most people start at the first changed line and read to the last one. That is the order of the file, and not the order of importance. Mina reads in four rounds.

**Round 1: what is it for, and is it the right thing?** She reads the message, and no code. "Cancels a whole series." Ana has asked for this, good. Then she thinks about how it will be used. The numbers of a series lie one after the other, because `repeat` books them in one go. But the person types two numbers, and a typing mistake is quick. What lies between 2 and 40? Perhaps the bookings of others. The old `cancel` removed one booking. This one removes all that stand in the way, and there is no "undo". It is a gap in the idea, and the most important finding of all.

**Round 2: the tests.** What do they claim? Three bookings, numbers 7 to 9. Then `cancel 7 9`, and the expected answer is "canceled: **2** bookings". Two of three! The test has nailed down a fault. Noor had written the program first and then copied what it said into the test.

**Round 3: the heart of the change.** With the numbers 2 and 4 in her head, Mina follows the loop: `id` is 2, then 3, then `id < 4` is false. The last one stays. That explains the test. Then the borders: what if the text is not a number? `atoi("1o")` is 1, without any complaint. What if nothing is in the range, or the larger number comes first? Then "canceled: 0", and the exit code says that all is well.

**Round 4: the surroundings.** What is *not* in the difference? The help text of the program does not know the new command. And there is a function `read_number`, seventy lines above, which does exactly what is missing here (Chapter 12). Noor cannot know this yet. Such a hint is worth more to her than all others.

<figure>
<img src="../figures/fig13-1.svg" width="680" alt="Four rounds of reading: 1 aim: is it the right thing. 2 tests: what do they claim. 3 heart: the few lines that decide. 4 surroundings: what is missing. With the finding in Noor's change for each.">
<figcaption><b>Figure 13.1</b> Four rounds, from the outside to the inside. If a finding in the first round changes the idea, half of the code will be written again, and remarks about its details would have been wasted time.</figcaption>
</figure>

### Try it

Reading gives suspicions. A run gives proof, and it takes a minute. Mina gets Noor's branch and does what Ana would do, including a typing mistake. She wants to cancel the numbers 10 to 12 and types the letter `o` instead of a zero.

```text
$ slot book blue 2027-06-01 9 11 Sam
booked: number 1
$ slot repeat green 2027-06-07 9 11 Lou 2027-06-21
booked: 3 days, numbers 2 to 4
$ slot cancel 2 4
canceled: 2 bookings
$ slot list 2027-06-21
  4  2027-06-21   9:00-11:00  green    Lou
$ slot cancel 1o 12
canceled: 2 bookings
$ slot list 2027-06-01
$ slot cancel 50 60
canceled: 0 bookings
$ echo $?
0

```

The second `cancel` was meant for the numbers 10 to 12, which do not even exist yet. It has removed everything from 1 to 11, also the booking of Sam, who has nothing to do with the choir.

<figure>
<img src="../figures/fig13-2.svg" width="680" alt="Numbers 1 of Sam and 2, 3, 4 of Lou. Command cancel 2 4 should remove 2, 3, 4, and removes 2 and 3. Command cancel 1o 12 should remove nothing, and removes 1 of Sam and 4 of Lou.">
<figcaption><b>Figure 13.2</b> What the two commands should do and what they do. All 33 checks of the test script were green, because the only one about the new command expected the wrong number.</figcaption>
</figure>

There is one more, which one sees only if one knows the promise of `keep`: it writes the whole file. Here it stands *inside* the loop. With 40 numbers, the file is written 40 times. That is slow, but the worse thing is what happens when the disk is full at the twentieth: half of the series is gone, and the other half is not. Before, each command did everything or nothing.

### Questions that find much

A list does not replace thinking, but it helps when you are tired. These questions work for nearly every change:

| question | in this change |
|---|---|
| Who could be harmed by it, and how? | the owners of numbers in between |
| What is the smallest, the largest, the empty case? | first = last; nothing in the range |
| What if the input is wrong? | `atoi` |
| What if it breaks off in the middle? | `keep` in the loop |
| Does the test fail if the code is wrong? | no, it demands the fault |
| Does something like this already exist? | `read_number` |
| What should have changed as well, and did not? | the help text |
| Can the next person understand *why*? | what a "series" is, is said nowhere |

### Check yourself

1. Why does Mina read the tests before the code?
2. A change only adds a function that nobody calls yet. What do you look at?

<details><summary>Answers</summary>

1. The tests say in examples what the author wants, without the "how". One sees more quickly which cases are missing if one does not yet know how the code works. After the code, one tends to find exactly those cases that the code handles.
2. At its contract: name, parameters, what it promises, and what happens in the case of an error. This will be expensive to change later, when there are callers. And ask for the first caller. An interface without a user is a guess (Chapter 6).

</details>

## 13.2 Writing and answering

### What a comment must do

Compare two ways to say the same thing:

> This is wrong, please check your loops.

> `cancel 2 4` leaves number 4: the loop ends with `id < 4`. I think that a user reads "2 4" as "both included". And the test expects 2 of 3, so it would keep the fault.

The second one says *where*, *with which input*, *what happens*, and *why it matters*. Noor can begin at once. It also speaks about the code and not about her. That is no question of politeness alone: whoever feels attacked defends the code instead of looking at it.

Mina marks each comment with its weight, so that Noor knows what she must do and what she may decide herself:

<figure>
<img src="../figures/fig13-3.svg" width="680" alt="Seven comments. Must: numbers of others, the last number and its test, a number with a letter is taken, the file is written in the loop. Question: what if nothing is there. Could: the help text. Good: short, with one aim, and easy to try.">
<figcaption><b>Figure 13.3</b> The review of Noor's change, sorted by weight. The first comment is about the idea, the last one is praise with a reason. Without the marks, the missing help text would look as important as the bookings of a stranger.</figcaption>
</figure>

- **must**: with this, it should not go to `main`. Give the reason and, if you can, the input that shows it.
- **could**: a proposal. The author decides. Many teams, Google among them [11], write "nit" (for nitpicking) in front of trifles.
- **question**: you do not understand something. It is often the most useful comment. If the author has to explain it, the explanation belongs into the code, and not only into the discussion.

Say also what is good, if you mean it and can say why. A review is one of the few places where a newcomer learns what the team values.

What does *not* belong into a review by people: spaces, the order of includes, the length of lines. A program can format the code and refuse everything else (Chapter 22). Each such remark costs attention that is then missing for the loop.

### The answer of the author

Noor answers every comment, also with "done" or with a reason why not. The largest one changed the design. She and Mina talked about it for five minutes, which was faster than writing ten comments, and then she wrote the result into the change. The name of the group is now part of the command: `slot cancel 2 4 Lou`. Numbers of other groups in between stay. The store removes all of them in one pass, and the file is written once:

```c
/* Cancel all bookings of one group with the numbers FIRST to LAST, such as a series that `repeat` has made. a is FIRST LAST NAME.
   Numbers of other groups in between stay. The file is written once: all of them, or none. */
static int cancel_series(char **a) {
    int first = read_number(a[0]);
    int last = first < 0 ? -1 : read_number(a[1]);
    if (last < 0) return 1;
    int canceled = store_cancel_series(first, last, a[2]);
    if (canceled == 0) { printf("%s has no booking from %d to %d\n", a[2], first, last); return 1; }
    if (keep() != 0) return 1;
    printf("canceled: %d of %s\n", canceled, a[2]);
    return 0;
}
```

```c
int store_cancel_series(int first, int last, const char *name) {
    int kept = 0;
    for (int i = 0; i < count; i++) {
        bool gone = all[i].id >= first && all[i].id <= last && strcmp(all[i].name, name) == 0;
        if (!gone) all[kept++] = all[i];
    }
    int canceled = count - kept;
    count = kept;
    return canceled;
}
```

<figure>
<img src="../figures/fig13-4.svg" width="680" alt="slot cancel 8 10 Lou. Number 7 of Lou: outside the range, stays. 8 and 9 of Lou: canceled. 10 of Sam: in the range, but another name, stays.">
<figcaption><b>Figure 13.4</b> The new command on the bookings of the test. A booking disappears only if both are right, the number and the name. Number 10 belongs to Sam and stays, although it lies in the range.</figcaption>
</figure>

The new tests contain the cases from the review: a wrong name, the wrong order, a letter instead of a number, both ends, and Sam's booking in the middle.

```sh
expect 0 "booked: 3 days, numbers 7 to 9" repeat green 2027-06-07 9 11 Lou 2027-06-21
expect 0 "booked: number 10" book green 2027-06-14 11 12 Sam
expect 1 "Mina has no booking from 7 to 9" cancel 7 9 Mina
expect 1 "Lou has no booking from 9 to 7" cancel 9 7 Lou
expect 1 "not a number: x" cancel x 9 Lou
expect 0 "canceled: 2 of Lou" cancel 8 10 Lou               # number 10 is Sam's booking, and stays
expect 0 "  7  2027-06-07   9:00-11:00  green    Lou" list 2027-06-07
expect 0 "" list 2027-06-21
expect 0 "booked: number 11" book green 2027-06-28 9 11 Lou
expect 0 "canceled: 1 of Lou" cancel 11 11 Lou              # both ends are included
expect 0 " 10  2027-06-14  11:00-12:00  green    Sam" list 2027-06-14
```

So a finding of a review does not only repair the line. It becomes a test and stays. One of them did not: that the file is written only once. A disk that gets full in the middle of a command is hard to arrange in a test. Mina wrote this into the discussion, and the next person who touches the loop will hopefully read it. Where a test is missing, one should at least know it.

Something else remains, too. If Lou has a single booking whose number lies inside the range, it is canceled as well. Noor and Mina decided that this is acceptable: it is Lou's own, and the answer says "4 of Lou" when Ana expected 3. A review does not remove every weakness. But the ones that stay were seen and chosen.

### When you do not agree

Facts and tests come before opinions. If there is a written rule of the team, it decides. If several ways are equally good, the author's way counts, since the author has thought about it longer. Google's public guide for reviewers puts the aim like this: say yes as soon as the change clearly makes the code better as a whole, even if it is not perfect [1]. Perfect code does not exist, and a review that demands it teaches people to send fewer and larger changes.

If two rounds bring nothing new, stop writing and talk. If talking does not help, somebody else decides, and quickly. A change that lies there for a week because of a name has already cost more than a bad name.

### Check yourself

1. Write a better comment for: "Why didn't you use a table here??"
2. The author answers: "That case never happens." What do you reply?

<details><summary>Answers</summary>

1. For example: "could: the four `if`s differ only in the price. With a table, a new room would be one line instead of four. Does something speak against it?" It names the place, the advantage, and leaves the decision open.
2. For example: "Good, then let us write it down: an `assert`, or a sentence in the contract. Who makes sure of it?" Either the author finds the place that guarantees it, or both see that nobody does. A promise that stands only in a discussion is forgotten in a month.

</details>

## 13.3 What reviews really find

### From the meeting to the tool

In 1976, Michael Fagan at IBM described the **inspection**: several people with fixed roles read the printed code line by line, in meetings, with a list of typical faults and a protocol. It found many faults before the first test. But it also cost many hours, and everybody had to have time at the same moment. In the following decades, the meeting and the paper disappeared. Open projects sent changes by e-mail, and the Linux kernel still does. Companies built tools, and in 2008 GitHub made the pull request popular. What remained is lighter: one or two readers, when they have time, before each change. Researchers call it **modern code review**.

### Fewer faults than you hope

In 2013, a study at Microsoft compared what people expect from it with what comes out [2]. The first reason that programmers and managers named most often was to find faults: 44% of each group. Then the researchers sorted 570 real comments from 200 discussions.

<figure>
<img src="../figures/fig13-5.svg" width="680" alt="Microsoft, 570 comments: better code 29 percent, faults 14 percent, other 57 percent. Older study, 759 findings: 75 percent about reading and changing, 25 percent about what the program does.">
<figcaption><b>Figure 13.5</b> What comments in reviews are about. At Microsoft, twice as many asked for better code as named a fault. In an older study of 759 findings, three quarters were about how easily the code can be understood and changed.</figcaption>
</figure>

Most of the faults that were found were small ones: a forgotten case, a wrong comparison. The deep ones are rarely found by somebody who sees the code for the first time. The people who were asked named the same reason again and again: to find something, one must *understand* the change, and that is the hard part.

The other study classified 759 findings from 32 reviews [3]. 75% did not concern what the program does, but how well it can be read and changed. That is not a failure. It is another product than the one on the label. Besides, there are effects that no comment shows: two people know the code now, and Noor has learned about `read_number`.

**Evidence: medium.** The comments were sorted by hand, and 23 of the 32 reviews in the older study were done by students. But both point in the same direction.

Does it help the product? In a few releases of large open projects, researchers estimated what happens in parts where changes were waved through [4]. In the worst case of their model, parts without a review had two more faults after the release, and parts without discussion five more.

**Evidence: weak.** These are the largest values and not averages. Whether changes had been reviewed at all made a clear difference in only two of the four releases, and difficult parts may simply have both, less discussion and more faults.

### How many were missed?

You know what a review has found. What it has missed, you do not know. But two readers who work alone can estimate it. Biologists count fish in a lake in this way.

Say that Mina finds 8 faults and Tomas finds 6, and that 4 of them are the same. Of the 6 of Tomas, Mina has found 4, two thirds. If this is true for all faults, then her 8 are two thirds of all, so there are about 12. Together they have found 8 + 6 − 4 = 10. About two are still there.

<figure>
<img src="../figures/fig13-6.svg" width="680" alt="Mina finds 8 faults, Tomas 6, 4 of them the same. Estimate 8 times 6 divided by 4 is 12. Found together 10. About 2 are left.">
<figcaption><b>Figure 13.6</b> Two readers, alone. The overlap says how thorough each of them is. If they had found 8 and 6 faults without a single one in common, one would have to fear that there are very many.</figcaption>
</figure>

In general: all ≈ *a* · *b* / *c*, where *a* and *b* are the numbers of the two readers and *c* is what both have found. The price is a second reader, who must not see the comments of the first. The estimate assumes that all faults are equally hard to find. They are not: some are easy and both find them, and others are so well hidden that nobody has a chance. This makes it too low. With such small numbers, chance can also make it too high. Certain is only what has been found, here 10. For daily work, this is too expensive. For the login of a bank, it is not.


### Attention is limited

A company that sells a review tool evaluated 2,500 reviews at Cisco in 2006 [5]. It left out one in five, for example those that had taken only seconds. In 61% of the rest, nobody found any fault. When people went through more than 450 lines in an hour, they found fewer than the average in 87% of the cases. The report also quotes older results that after about an hour, hardly anything more is found. The company advises fewer than 200 lines at once, and never more than 400.

**Evidence: weak.** A seller of review tools counted and chose what to count, and large changes may be different in other ways as well.

A cleaner experiment shows how fine the effect is [6]. 106 people had to review the same change of five files, with two faults in two of them. For half of them, one file came first, for the other half it came last.

<figure>
<img src="../figures/fig13-7.svg" width="680" alt="The file first: 34 of 56 people found the fault, 61 percent. The file last: 18 of 50, 36 percent.">
<figcaption><b>Figure 13.7</b> The same fault, a wrong border in an <code>if</code>, in the first or in the last file of the same small change. For a second fault, a missing <code>break</code>, the position made no clear difference.</figcaption>
</figure>

**Evidence: medium.** It was a real experiment with random groups, but the change was small and artificial. And the second fault behaved differently. The conclusion costs nothing: do not read in the order of the alphabet, which is the usual one in the tools. Begin with the file that matters most. As the author, say which one that is.

### Check yourself

1. "Our reviews find a fault in only 14 of 100 comments, so they are useless." What do you answer?
2. You have two hours for a change of 1,200 lines. What do you do?
3. Two readers find 5 and 9 faults, 3 of them in common. How many are probably still there?

<details><summary>Answers</summary>

1. The number says what the comments are about, not what they are worth: a single comment like the one about Sam's booking pays for many hours. Besides, there are the better readable code and a second person who knows it. If finding faults is the main aim, though, tests and tools find more for the same money, and one should not rely on the review.
2. First ask whether it can be divided. If not: with the author, find the 200 lines that matter and read them carefully, on two occasions. For the rest, look at tests and structure, and *say* that you have not read it closely. A silent yes claims something else.
3. 5 · 9 / 3 = 15 in all. Found are 5 + 9 − 3 = 11, so perhaps 4 are left. With such small numbers, one more in common would give 11.25 and nearly nothing left. So it is a reason to look again, and not a measurement.

</details>

## 13.4 Making it work every day

### Small changes

What does it look like at a company that takes it seriously? At Google, nearly every change is reviewed by at least one other person. Researchers looked at 9 million of them in 2018 [7]. Half of the changes had at most 24 changed lines. More than 10% had a single one. In 80% of the cases, it went through at most one round of changes, and usually there was one reviewer.

<figure>
<img src="../figures/fig13-8.svg" width="680" alt="Median of changed lines: Google 24, AMD 44, Lucent 263. Noor's first version: 14.">
<figcaption><b>Figure 13.8</b> Changed lines in the middle change (the median). An older survey counted the other companies in a similar way. Noor's first version changes 14 lines, and one can hold it in one's head.</figcaption>
</figure>

A large feature is not a contradiction. It is cut into pieces that make sense alone:

1. first the preparation without a change of behavior (Section 12.4);
2. then a new part with its tests, which nobody calls yet;
3. then the use of it, perhaps behind a switch (Chapter 26).

Each piece must build and pass the tests. If piece 2 is waiting, you can already begin with piece 3 on top of it. This is called a **stack**. The price is that a change in the first piece must be carried up through all others.

### Quick answers

At Google, half of the changes were through in less than 4 hours, from the first request to the last yes. For small ones, the first answer came within an hour. For other companies and projects, older studies had found 15 to 24 hours. Is this only comfort? Let us calculate. Noor's work needs three rounds. Each round consists of one hour of work and of waiting for the other side.

<figure>
<img src="../figures/fig13-9.svg" width="680" alt="Three rounds of one hour of work. Answers after 1 hour: through after 6 working hours. Answers after 8 working hours: through after 27 working hours, on the fourth day.">
<figcaption><b>Figure 13.9</b> Three rounds with the same hour of work in each. If an answer takes one hour, the change is through on the same day. If it takes a day of 8 working hours, it takes until the fourth day. The work is the same.</figcaption>
</figure>

While Noor waits, she begins something else, and with each answer she must find back into the old thing. After a week of this, she draws her own conclusion: fewer rounds, so larger changes. These wait even longer, since nobody likes to begin with them. So slow answers and large changes feed each other. The advice in Google's guide is one working day at most for a first answer, but not to interrupt one's own concentrated work for it [1].

What it costs is known as well. Developers at Google spent 3.2 hours a week on reviews on average, and half of them less than 2.6. In a team of eight, that is about 26 hours a week, more than half a person. This is the reason not to spend it on spaces.

**Evidence: medium.** It is a great amount of data, but from one company with its own tool and its own researchers. That *speed* is the reason for good results, the study does not show.

### Your own change

The author does more for a good review than the reader:

- **Read your own difference first**, in the tool in which the others will see it. You find a forgotten `printf` yourself.
- **Say why**, and what you are not sure about. "I do not know whether both ends should be included" would have saved Noor a round.
- **Show how you tried it**, with the command and the output.
- **One matter for each change.** If the message needs an "and", there are perhaps two.

### Rules and their holes

Teams can let the tool enforce rules: nothing goes to `main` without green tests and the yes of a second person. For important folders, somebody who *owns* them must agree. A review is also a protection against bad intent: nobody can slip something in alone. In some branches, a second pair of eyes is demanded by law or by contract.

But a rule only produces a yes, and not attention. In the curl project, all changes are to be read by an experienced person, tests and tools have their say first, and the guide asks for kindness to newcomers [8]. Still, the fault of Section 12.1 went through. If a review were a wall, one could leave out the others. It is one of several nets with holes in different places: types, tests, tools, review, careful delivery. Something falls through one of them every day. The art is to have the holes not in one line.

### Check yourself

1. A colleague always writes "looks good to me" after two minutes, also for 600 lines. What could the team change, without talking about this person's character?
2. Calculate: in a team of six, everybody sends 4 changes a week, each is read by two people for 25 minutes. How many hours a week is that? What would change with one reader?

<details><summary>Answers</summary>

1. Smaller changes, so that an honest review is possible at all. Ask the author to name the difficult place. Let the reader write what was looked at ("I tried the empty case, and I did not read the tests"). Share the work, so that not one person gets everything.
2. 6 · 4 · 2 · 25 minutes = 1,200 minutes = 20 hours. With one reader, 10. What is lost is the third pair of eyes, and one person fewer knows the code. One could ask for two readers only where a mistake is expensive, such as in the login.

</details>

## 13.5 With machines on both sides

### More to read

Reading was the narrow place already when people wrote all the code. An agent writes 500 lines in minutes, and they look tidy: good names, comments, tests. Noor's change looked tidy, too. The usual signs of carelessness, by which a reader notices where to look more closely, are missing. So the author's duty becomes larger: whoever sends a change has read it and can explain every line of it, no matter who typed it (Chapter 16).

### A machine as reader

Today, tools comment on each change by themselves. How good are the comments? A study of 2026 looked at 300 open projects and compared concrete proposals for other code, from people and from machines [9].

<figure>
<img src="../figures/fig13-10.svg" width="680" alt="Proposals by people: 56.5 percent taken over. Proposals by machines: 16.6 percent.">
<figcaption><b>Figure 13.10</b> How many of the proposed changes to the code were taken over. Of the machine's proposals that were not taken, more than a quarter were simply wrong: they would have broken the build or did not fit the project.</figcaption>
</figure>

One in six is not nothing. A forgotten check for an empty list, found at night within a minute, is a gift. But somebody has to read the other five, and the study found that code became longer and more complex where the machine's proposals were taken.

A second study asks what the machine does to the *person* [10]. 29 developers reviewed programs into which faults had been put, sometimes alone and sometimes beginning with a review by a language model. With the model, they kept 89% of its remarks and found more small things, but *not* more serious ones, and they were not faster. And they looked mostly where the machine had pointed.

**Evidence: medium.** The first study has many projects, but the reasons can only be guessed. The second one is weaker, with few people and an older model. They fit the experiment with the order of files: attention goes where something leads it.

### What a machine may do here

Let it do the round that tires people: compare names with the contract, look for missing error checks, read the tests against the message, list all callers of a changed function. Three rules keep the advantage:

- **First you, then the machine.** Do rounds 1 and 2 yourself before you open its remarks. Afterwards it may show what you missed.
- **Demand the input.** "Possible overflow" is not a finding. Let it write the call that shows the fault, and run it. What cannot be shown, you read as a question.
- **It does not say yes.** Whether the command should exist at all, whether Sam's booking may be touched, and who answers for it if it goes wrong: a person decides that. And the machine that has written the code is not a second pair of eyes, even if you ask it in a new window. It has the same gaps.

### Limits

A review sees the change, not the whole. That ten good changes together make a bad design, nobody notices in any of them. For this, one needs other occasions (Chapters 19 and 36). It hardly finds faults that arise from time, load, or many threads (Chapters 19, 28, and 31). It comes late: when the code is written, nobody likes to hear that the idea was wrong. For large things, let people review the *plan*, one page, before the first line. And it depends on trust. Where people count comments to judge others, they stop asking.

## Summary

- Read from the outside to the inside: aim, tests, heart, surroundings. An idea that is wrong makes remarks about its lines worthless.
- Ask who could be harmed, what happens at the borders, and what is missing. Try it, also with a typing mistake.
- A good comment names the place, the input, the effect, and the weight. Facts before opinions, and yes as soon as the code gets better.
- Reviews produce mostly better readable code and shared knowledge, and fewer found faults than people believe. They are one net among several.
- Attention is limited: small changes, the important file first, at most an hour.
- Slow answers and large changes feed each other.
- A machine reads tirelessly and is often wrong. Look yourself first, demand an input that shows the fault, and keep the yes.

## Lab 13. Four changes

Four people send changes to the program of a repair cafe that lends tools. In all four, the tests are green. They contain 13 faults, and at least one is right as it is. It takes about 100 minutes. Download [lab-13.zip](https://leorium.com/software-engineering/downloads/lab-13.zip) and run `sh run.sh`. 0 of 9 checks pass before you start.

1. **`review.txt`** (60 minutes). Each fault with its place and the input that shows it. The script also counts false alarms.
2. **`verdicts.txt`** (5 minutes). Approve, or ask for a change?
3. **`proofs/`** (35 minutes). For three changes, a small program that fails with the fault and passes when it is repaired.

<details><summary>Hints</summary>

- Read `tools.h` slowly. Every sentence there is a question to the code.
- Before you read a loop, write the first and the last index on paper.
- One of the messages says "No change in behavior". Which part of the difference can show in five seconds whether this is true?
- For change 4, write the file on paper that is created for two tools, one of which is at home.
- If you find nothing in a change, what have you tried?

</details>

## Quiz 13

Work on paper. Plan 60 minutes.

1. In which order do you read a pull request, and which finding lets you stop reading?
2. **Review it.** `/* The average, or 0 if n is 0. */ int average(const int *v, int n) { int sum = 0; for (int i = 0; i < n; i++) sum += v[i]; return sum / n; }`. The message: "Add average. Tested with 1, 2, 3." Write your comments with their weights.
3. Rewrite as a comment that helps: "This function is a mess."
4. **Find the flaw.** "We have had 30% fewer comments since we use smaller changes. So the quality of our reviews has become worse."
5. **Calculate.** A change of 900 lines, at 300 lines an hour. How many sessions of at most an hour? Now it is cut into nine changes of 100 lines. Name two costs that become larger.
6. **Calculate.** A machine writes 12 remarks for each change. 1 in 6 is useful. Reading a remark costs 2 minutes. How long do you read for one useful one? When is it worth it?
7. In the experiment with 106 people, 34 of 56 found the fault in the first file and 18 of 50 in the last. Calculate the odds (found : not found) for both, and their ratio. Why is "64% lower odds" not the same as "64% fewer people"?
8. **Judge.** "The parts with little discussion had more faults. So we demand at least three comments for each change."
9. **Design.** You are three people. Write review rules that fit on half a page: what must be reviewed, how fast, what the tool checks, and what happens with an urgent repair at night.
10. Two reviewers want opposite things from you. What do you do?
11. **For an agent.** Write the task for an agent that is to read a change before you send it to a person. What must its answer contain, and what must it not do?
12. **Refute or defend.** "With good tests, one does not need code review."

<details><summary>Answers</summary>

1. Aim and message, tests, heart, surroundings. If the aim or the design is wrong, stop and say so at once. More remarks about lines would be written for code that will disappear.

2. must: for `n` = 0, it divides by zero, and the contract promises 0. With a test. must (or a question): `sum` overflows for large values, for example two values of 2,000,000,000; is this possible here? question: the result is cut, so the average of 1 and 2 is 1. Is this wanted? Then it belongs into the comment. could: `n` negative: "Expects: n >= 0". Good: there is a contract at all, only because of it can one see the first fault.

3. For example: "I had to read `report` three times. It reads the file, calculates, and prints. Could the calculation become a function of its own? Then one could also test it without a file."

4. Fewer comments *per change* are to be expected if the changes are smaller. Compare per 100 lines. And even then, the number does not measure quality: better prepared changes bring fewer comments as well. One should look at faults that were found later, and that needs a longer time.

5. Three sessions. Larger costs: nine times opening, understanding the context, and waiting; and the whole is no longer visible in one place, so somebody must explain how the pieces fit together.

6. 12 minutes for one useful remark, in 6 remarks. It is worth it if a useful one saves more than 12 minutes on average, which is quickly true for a real fault and never for a remark about a name. So: switch off the kinds of remarks that you never take over, and measure again.

7. 34 : 22 = 1.55 and 18 : 32 = 0.56. The ratio is 0.56 / 1.55 = 0.36, so the odds are 64% lower. The shares are 61% and 36%, so the share is 41% lower. Odds and shares are about the same only for rare events.

8. The rule makes people write three comments, and not discuss. What was measured was a sign of attention, not its cause. As soon as a sign becomes a target, it stops being a sign (Chapter 37). Better: look at who reviews the difficult parts, and whether they have time.

9. For example: everything that goes to `main` is read by one other person. First answer within a working day; whoever waits longer calls. The tool checks format, build, and tests, and nobody comments on what it checks. Changes of more than 300 lines need a word in advance. Urgent repair: the person on duty may merge alone with green tests, writes down why, and the change is read on the next day like any other.

10. Bring them together, in one discussion and not in two. State the question and the two positions with their reasons, and what you would do. It is not your job to carry messages. If they do not agree, the owner of this part decides.

11. For example: "Here are the task, the difference, and the contract. List only faults for which you can name an input and the wrong result, with file and line. For each, write a test and show that it fails. After that, list at most five questions separately. Do not change any files, nothing about style, no summary." It must not say "approved", and must say what it could not check.

12. Tests check what somebody thought of. In Noor's change they were green *because* the same wrong idea was in the code and in the test. No test asks whether a command should exist, whether a name is misleading, or whether the same function already exists. To be defended is the reverse: what a test can check, a person should not have to check.

If you missed question 1, 2, or 8, reread Sections 13.1 and 13.3. For questions 3 and 10, reread Section 13.2. For questions 5, 6, and 11, reread Sections 13.4 and 13.5.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| code review | 程式碼審查 | median | 中位數 |
| pull request | 合併請求（PR） | false alarm | 誤報 |
| reviewer | 審查者 | code owner | 程式碼負責人 |
| inspection | 正式審查 | stacked changes | 堆疊式變更 |
| to approve | 核准 | odds | 勝算 |

## References

1. Google, ["The Standard of Code Review"](https://google.github.io/eng-practices/review/reviewer/standard.html) and ["Speed of Code Reviews"](https://google.github.io/eng-practices/review/reviewer/speed.html), read in December 2026.
2. Alberto Bacchelli and Christian Bird, ["Expectations, Outcomes, and Challenges of Modern Code Review"](https://sback.it/publications/icse2013.pdf), *ICSE*, 2013. It also describes Fagan's inspections of 1976.
3. Mika Mäntylä and Casper Lassenius, ["What Types of Defects Are Really Discovered in Code Reviews?"](https://mmantyla.github.io/wiki/What+Types+of+Defects+Are+Really+Discovered+in+Code+Reviews%253F.html), *IEEE Transactions on Software Engineering* 35(3), 2009.
4. Shane McIntosh and others, ["The Impact of Code Review Coverage and Code Review Participation on Software Quality"](https://rebels.cs.uwaterloo.ca/papers/msr2014_mcintosh.pdf), *MSR*, 2014.
5. SmartBear Software, ["Code Review at Cisco Systems"](https://static0.smartbear.co/support/media/resources/cc/book/code-review-cisco-case-study.pdf), 2006.
6. Enrico Fregnan and others, ["First Come First Served: The Impact of File Position on Code Review"](https://arxiv.org/pdf/2208.04259), *ESEC/FSE*, 2022.
7. Caitlin Sadowski and others, ["Modern Code Review: A Case Study at Google"](https://sback.it/publications/icse2018seip.pdf), *ICSE-SEIP*, 2018.
8. The curl project, ["How to Do Code Reviews for curl"](https://github.com/curl/curl/blob/curl-8_24_0/docs/CODE_REVIEW.md), in version 8.24.0, December 2026.
9. Suzhen Zhong and others, ["Human-AI Synergy in Agentic Code Review"](https://arxiv.org/pdf/2603.15911), 2026.
10. Rosalia Tufano and others, ["Deep Learning-based Code Reviews: A Paradigm Shift or a Double-Edged Sword?"](https://arxiv.org/pdf/2411.11401), *ICSE*, 2025.
11. Google, ["How to Write Code Review Comments"](https://google.github.io/eng-practices/review/reviewer/comments.html), read in December 2026.
