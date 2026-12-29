# Chapter 36. Technical debt

Monday, March 6, 2028. Noor imports the calendar of the largest group into `slot`. The program answers:

```text
booked: 0, taken: 0, skipped: 1
```

The date is right, the hall is free, and the file is fine. With other groups, it works. Noor tries, compares, and after an hour finds the difference: the name. "Taiwanese Students Choir, second group" has 38 letters. But long names have been allowed since September!

In `switches.h`, Noor finds this line:

```text
long-names   new names may have 63 letters                      Mina, October 15, 2027
```

Until October 15, Mina wanted to remove the switch (Section 26.4). The change was ready. Then came the calendars, the logins, and the report for the city. Today, the switch is 143 days late. It has not hurt anybody. That is what everybody thought.

This chapter is about such leftovers: what they cost, how one finds the expensive ones, and when one pays. After it you should be able to:

- say what a debt costs with two numbers, and calculate when paying pays off;
- distinguish debt from faults, from missing features, and from code that is merely ugly;
- find the places in a large program where work is concentrated, and say how much this method can tell;
- judge studies and stories about bad code and about starting again;
- remove something old without breaking what still depends on it.

## 36.1 A loan

### Where the word comes from

In 1992, Ward Cunningham described a program for managing securities. Releasing the first version of some code, Cunningham wrote, is like taking a loan: one gets something earlier, and it is fine as long as one pays back soon, by rewriting it. Whoever does not pay back pays interest: each minute that one spends with code that is not quite right [1].

The picture has two parts, and both are numbers:

- The **principal** is what the repair costs, once.
- The **interest** is what every later work costs *more*, as long as nothing is repaired.

Let us calculate it for the switch. To remove it, Mina estimates 2 hours. As long as it is there, everybody who touches a name has to think about two cases and test both. Say this is a quarter of an hour, and it happens twice a month. So the interest is half an hour per month, and after 2 / 0.5 = 4 months the repair has paid for itself.

<figure>
<img src="../figures/fig36-1.svg" width="680" alt="Hours over twelve months. Paying at once: 2 hours and no more. Never paying: half an hour more each month, 6 hours after a year. They meet after 4 months.">
<figcaption><b>Figure 36.1</b> The hours that the switch costs, if one pays at once and if one never pays. After four months, both have cost the same. From then on, only one of the lines goes up.</figcaption>
</figure>

The numbers are estimates, and rough ones. This does not matter much. If the true interest is twice as large, it is two months, and the answer is the same. If the result were 15 years, it would not matter either whether it is really 10. An estimate that is wrong by a factor of two is good enough for most of these decisions.

### What is not debt

Today, people say "technical debt" to everything that they do not like about a program. Then the word says nothing any more. Ask two questions: *does it make later work more expensive?* And: *would the users notice the repair?*

<figure>
<img src="../figures/fig36-2.svg" width="680" alt="Users notice it and later work is dearer: a fault in a bad place. Users notice it, work not dearer: a fault or a wish. Users do not notice, work dearer: debt. Neither: only ugly.">
<figcaption><b>Figure 36.2</b> Four things that are often called debt. This book uses the word only for the one in the lower left.</figcaption>
</figure>

A fault is not debt. Whoever writes "double booking" into the list of debts has hidden it there. An ugly file that nobody has to touch costs nothing. One may leave it alone with a good conscience. And a missing feature is a wish.

Martin Fowler has added another distinction [2]. A debt can be taken *on purpose* ("we ship now and repair in October") or *without knowing it* ("now we see how we should have done it"). And it can be *prudent* or *reckless*. The switch was on purpose and prudent, with a name and a date. It became reckless on October 16, without anybody deciding it.

### Check yourself

A copied function stands in three places. To join them would take 6 hours. Each change in it costs 40 minutes more than necessary, and there are about 3 changes per year. When does the repair pay off? What would change your answer?

<details><summary>Answers</summary>

The interest is 3 · 40 minutes = 2 hours per year, so after 3 years. This is a weak reason, and you could use the 6 hours better elsewhere. The answer changes if more changes are coming (perhaps the function belongs to the next big wish), or if one of the three places is forgotten now and then. Then the interest is not only time, but also faults. And if somebody has to work on it anyway, joining may cost much less than 6 hours.
</details>

## 36.2 How interest looks

### The hidden fault

Back to Noor. The part that reads calendars keeps each event in a record:

```c
struct event {
    char day[11];                       /* like 2027-03-01 */
    int from, to;                       /* minutes after midnight */
    char name[32];
};
```

There is room for 31 letters and the 0 at the end. When Mina built in the switch, the function that copies the name got a new limit: `store_name_most()`, which is 31 or 63. The record kept its 32 bytes. So with the switch on, the 38 letters and the 0 go into a space for 32.

<figure>
<img src="../figures/fig36-3.svg" width="680" alt="The record has 32 bytes for the name. The first 32 letters fill them, six letters and the zero stand behind the record.">
<figcaption><b>Figure 36.3</b> The end of the record in the memory. Seven bytes of the name are written behind it, over whatever stands there.</figcaption>
</figure>

What stands there? On our computer, it was the day on which the event ends, which the program had read just before. Seven bytes of it were overwritten. After that, the first day and the last day were no longer the same. `slot` does not book events over several days, so it skipped this one. Hence the message, which has nothing to do with the cause.

We tried the same calendar with the name *before* the two times. Now the times are read last and overwrite the end of the name. The name has no 0 any more where it should have one, the program outside notices it, and says something quite different: "this calendar cannot be read, nothing is booked". One fault, two messages, and with another compiler there may be a third one. This is typical of faults in the memory.

Writing behind the end of a piece of memory is called a **buffer overflow**. It is also a dangerous fault, since the text comes from outside. Since version 1.7, one wall has stood around it: the calendar is read in a process of its own without rights (Chapter 29). For the weeks before that, there was none.

We did not invent this fault for the chapter. It was in the program of this book from version 1.4 on, through ten chapters with tests, a fuzzer, and reviews, and we found it only when we removed the switch. Why did nobody see it?

<figure>
<img src="../figures/fig36-4.svg" width="680" alt="Booking by hand: tested with the switch off and on. Importing a calendar: tested with the switch off, not tested with the switch on.">
<figcaption><b>Figure 36.4</b> Two ways in for a name, two positions of the switch. Three of the four cases had a test.</figcaption>
</figure>

There were tests for the import, and there was a test for the switch, which asked only the rule for names itself. There was none for both together. The fuzzer of Chapter 21 had tried very many calendars, all of them with the switch off, since a limit of 31 letters is what the program starts with.

### Ten good changes

One switch gives two programs, two give four, and ten give 1,024 (Section 26.4). The same happens without switches, by small, sensible steps. Think of a function that prints the bookings:

1. Ana wants to see only one room: a parameter `room`.
2. The city wants a table: a parameter `csv`.
3. The page on the wall must not show names: a parameter `hide`.
4. The choir wants only its own bookings: `group`.
5. Old bookings should disappear: `future`.

Each change is five lines, and each one is the cheapest solution on its day. The reviewer sees a good small change and says yes. After five of them, the function has 2⁵ = 32 ways through it, and nobody can say whether `csv` with `hide` and `future` is right.

<figure>
<img src="../figures/fig36-5.svg" width="680" alt="One function with 0 to 5 parameters: 1, 2, 4, 8, 16, 32 ways. Pieces: three filters, one that removes names, two printers: six pieces.">
<figcaption><b>Figure 36.5</b> Above: each yes-or-no parameter doubles the ways through one function. Below: the same abilities as separate pieces, which one tests one by one.</figcaption>
</figure>

The other design has two kinds of pieces. *Filters* take a list of bookings and return a shorter one. *Printers* take a list and write it down. Three filters, one that removes names, and two printers are six pieces. Each one is tested alone. They work together because they all speak the same language, a list of bookings.

At which change should somebody have said it? Not at the first. For a single wish, the parameter is right. A useful sign is the *second* change of the same kind at the same place, and at the latest the third. The review of a single change cannot see it, because each change is good. You must look at the *file* from time to time, and not only at the difference.

### Check yourself

Mina says: "With the sanitizers on, our tests would have found the fault at once." They were on. What does this tell you about such tools?

<details><summary>Answers</summary>

A sanitizer watches the execution. It sees every wrong access that *happens*, and nothing of the others. No test ran an import with the switch on and a name of more than 31 letters, so nothing happened. A tool that watches is only as good as the cases that one runs. Here, a rule for the tests helps: for each switch, run the *whole* suite once with everything on. This would have needed one more case with a long name, but it would have been the first place to look.
</details>

## 36.3 What studies say

### How much it costs

How large is the interest in real companies? Two studies are cited again and again.

In the first, 43 developers from six companies wrote down during seven weeks, two times in each week, what part of their time technical debt had cost them [3]. The result was 23%, more than one day per week. Most often, it went into additional testing. A second group, 47 developers of one company, came to a similar size with a somewhat different question, but not to the same picture of where the time goes. **Evidence: medium.** But these are estimates by the people themselves, and nobody can measure how fast they would have been without the debt.

The second one looked at 30,737 files from 39 closed programs [4]. A tool gave each file a mark for its quality. Then the authors compared the marks with the lists of faults and with the time that the work on each file took.

<figure>
<img src="../figures/fig36-6.svg" width="680" alt="Faults per file: best mark 0.25, worst mark 3.70, 15 times as many. Time for one task: best 100 percent, worst 224 percent.">
<figcaption><b>Figure 36.6</b> Files with the best and with the worst mark. Values from [4]. The worst group contains only 350 of the 30,737 files.</figcaption>
</figure>

It sounds overwhelming. Before you show the figure to your boss, ask the questions of Section 1.5:

- **Who measured?** One author works at the company that sells the tool.
- **What was compared?** Faults *per file*. Bad files are often large, and a large file has more of everything.
- **What is the cause?** Perhaps bad code makes work slow. Perhaps difficult tasks lead to both, long work and ugly code. Perhaps files that are changed under pressure for years become bad.

**Evidence: weak.** This is about the sentence "bad code *causes* fifteen times more faults". That files with bad marks also have more faults and take longer is well supported by it. What a repair would bring, the study does not say. Nobody repaired anything in it.

### What follows

Interest exists, and it is not small. More precise numbers do not transfer from other companies to yours. So measure at home, which is easier than it sounds. For two weeks, everybody notes one line whenever something old has held them up: where, and how many minutes. In our team, this list had eleven lines. Five of them were about the same file.

### Check yourself

A manager reads that developers lose 23% to debt, and says: "Then we stop all features for three months, remove the debt, and are 23% faster afterwards." Name two faults in this calculation.

<details><summary>Answers</summary>

First, the 23% are spread over many places, most of which are not worth repairing (Figure 36.2). In three months, one removes a part of them, and perhaps not the expensive part. Second, the number says how much time people *believe* to lose, and not what a repair gives back. In addition, new debt arises during the repair, and three months without any feature have a price of their own. (Even the arithmetic is off: whoever loses 23% and gets everything back is 100 / 77 = 1.30 times as fast, so 30% faster.)
</details>

## 36.4 Where does it hurt?

### A map of the work

Interest is paid only where somebody works. So the first question about a large program is not "what is ugly?" but "where do we work?". The answer is in Git. We counted it for curl, with the 471 files in `lib` and `src` that end in `.c` or `.h`, for the three years from 2024 to 2026. As in Section 34.3, we leave out commits that change more than ten files.

<figure>
<img src="../figures/fig36-7.svg" width="680" alt="471 files: 35 have half of the changes, the next 86 another 30 percent, 301 the last 20 percent, 49 none.">
<figcaption><b>Figure 36.7</b> The 471 files of curl, sorted by the number of changes in three years. 35 files have half of all changes. Only commits with at most ten files are counted.</figcaption>
</figure>

35 files, 7%, have half of the changes, and 121 files have 80% of them. 49 were not changed by any of these commits. (Almost all of them were touched by some large commit, for example when a name was changed everywhere.) If you make one of the 49 files beautiful, hardly anybody will ever save a minute.

### And tomorrow?

The past is only useful if the future is like it. This can be tested. We took the 20 files with the most changes from 2021 to 2023, and looked at what happened to them later. 15 of them were again among the first 20 in the following three years.

Then we did what one should always do with a clever method, and compared it with a stupid one: take simply the *largest* files. (For this, we use only the 251 files that were changed at all in the first three years.)

<figure>
<img src="../figures/fig36-8.svg" width="680" alt="Largest files: 39 percent of later changes. Most changes before: 41 percent. Both multiplied: 43 percent.">
<figcaption><b>Figure 36.8</b> Three ways to choose 20 files at the end of 2023, and the share of the later changes that fell on them.</figcaption>
</figure>

The clever method wins, but by very little: 41% against 39%. Whoever multiplies both, size and number of changes, gets 43%. (The 20 most changed files have one advantage: together they are shorter, so there is less to read.) **Evidence: weak.** It is one program, and the order is not stable: with 40 files instead of 20, size and changes are equally good. And we have measured where people *work*, not where they suffer. A file can be changed often because it is a list to which everybody adds a line. `lib/urldata.h` is the fifth in the number of changes, and most of them are harmless.

So use such a **hotspot** list, as it is usually called, as what it is: a list of places where it is worth *looking*. Read the first ten, and ask those who work there. The method saves you from the other 461.

### Check yourself

Your list shows a file at the top that contains only the texts of the program in five languages. What do you do? And which file could be missing in the list although it is the most expensive one?

<details><summary>Answers</summary>

Leave it. It is changed often because texts are changed often, and each change is easy. (If the five languages often get out of step, that would be a reason.) Missing is a file that everybody *avoids*. People build around it, copy from it, and write the new code somewhere else, because nobody dares to touch it. It has few changes. You find it only by asking: "Where do you not want to work?"
</details>

## 36.5 When to pay

### Four answers

For each entry, there are four answers.

- **On the way.** Whoever works at the place anyway repairs what is in the way, in a commit of its own, before the real change (Section 12.4). Most debts should be paid like this. It needs no meeting and no permission.
- **As a job of its own**, if it is too large for that, and if it pays off within a time that you can plan for. Then it stands in the list of wishes like all others, with its number.
- **Not now, but with a sign.** Write down at which value you will look at it again.
- **Never.** This is an answer too. Say it aloud, and delete the entry.

<figure>
<img src="../figures/fig36-9.svg" width="680" alt="The switch: 2 hours, half an hour a month, 4 months, pay now. The store: 12 hours, nothing until 10,000 bookings, alarm at 8,000. The old reader: 30 hours, 2 hours a year, 15 years, leave it.">
<figcaption><b>Figure 36.9</b> Three debts of <code>slot</code>, with the estimates of the team. The first one pays off in four months. The second costs nothing yet, and then everything at once. The third would pay off in 15 years.</figcaption>
</figure>

The middle one is interesting. The store has a fixed room for 10,000 bookings (Section 31.4). As long as there are fewer, this limit costs nothing at all. On the day with booking 10,001, it costs everything: nobody can book any more. The interest does not grow slowly here. It jumps. For such a debt, one does not need a calculation, but an alarm. Ours stands at 8,000.

### The big rewrite

At some point, somebody always says it: "We should write everything again, and properly this time." In 2000, Joel Spolsky called this the worst strategic mistake that a software company can make. The example was Netscape, whose browser got no new large version for almost three years, while its competitors took over the market [5]. **Evidence: opinion.** It is a strong story by one author, and there were other reasons for the end of Netscape. There are successful rewrites, too. Nobody has counted both.

But one can calculate what one gets into. A program has 100 features. Three people can each build one per week, in the old or in the new program. While the new one is being built, one person goes on adding features to the old one, because the customers do not wait. The new one must have these as well. So two people work off 100 + *t* features in *t* weeks: 2*t* = 100 + *t*, and *t* = 100. Two years, in which nobody has anything from it.

The alternative is known to you from Section 12.5: replace one part after another, behind a surface that stays the same. Each part then costs more, say 20%, because one has to build bridges between old and new. In return, new features in finished parts are built only once.

<figure>
<img src="../figures/fig36-10.svg" width="680" alt="Rewrite: 0 until week 100, then everything. Piece by piece: 30 percent at week 20, 56 percent at week 40, all at week 83.">
<figcaption><b>Figure 36.10</b> The share of the program that is new *and in use*. The rewrite takes 100 weeks and helps nobody before that. Piece by piece, it takes 83 weeks, and more than half is done after 40.</figcaption>
</figure>

Do not trust the 83. It assumes that new features are needed in all parts equally, and that two people replace while one goes on building. If the bridges cost 50% more instead of 20%, it is 113 weeks, longer than the rewrite. And if the customers do accept a stop, three people finish the rewrite in 33 weeks. What is certain is the *form* of the curves. If the project is stopped after a year, and many are, then one way has replaced two thirds of the program, and the other one nothing.

### How much per week?

Many teams reserve a fixed part of their time for debts, for example one day in ten. This is a rule of habit, and we know of no study that proves a number. Its use is a different one: nobody has to beg for every hour. Its danger is that the time goes into what is fun, not into what costs. So the list with the numbers decides there as well.

And how do you explain it to somebody who does not program? Not with the word "ugly". Say it like this: "Each change to the prices takes three days instead of one. We make two per month. With one week of work, this ends." Everybody who runs a business understands this sentence.

### Check yourself

The tests of a program take 12 minutes. With 10 hours of work, one could bring them down to 2. The four developers wait for them five times a day each. When does it pay off? And why does this debt stand in hardly any list?

<details><summary>Answers</summary>

4 · 5 · 10 minutes = 200 minutes per day, so 3.3 hours. The 10 hours are back after three days. (Not all of the waiting is lost, since one can do something else. But even if it is only a fifth of it, it is three weeks.) It is missing in the list because it hurts everybody a little and nobody much, because it has become slower by a few seconds each week, and because no file is "ugly".
</details>

## 36.6 Taking things away

### Who still needs it?

To add something, one asks: who needs it? To remove something, one must ask: who *still* needs it? This is harder, since those who do need it do not know that you are asking. Section 5.6 has shown that every behavior of a program finds somebody who depends on it.

At Google, where thousands of programs use the same libraries, they distinguish two kinds of saying goodbye [6]. **Advisory**: "please use the new one". This stops few people, and the old one lives on for years. **Compulsory**: there is a day, and somebody whose job it is to move the users over. The experience described there is that only the second one really ends. So a **deprecation**, the announcement that something will disappear, needs three things: a replacement that works, a date, and a person who helps.

For our two switches, the question was easy to answer. The file `switches.txt` exists on two computers. Both names have stood in it since the autumn. Nobody uses the old behavior any more.

### Four steps

<figure>
<img src="../figures/fig36-11.svg" width="680" alt="August 30, 2027: everybody can read long names. September: the switch is on. October 15: remove it, planned. March 7, 2028: removed, 144 days late.">
<figcaption><b>Figure 36.11</b> The way of the switch, from the first long name to its end. The third step was planned for October.</figcaption>
</figure>

Mina does it in two commits, because there are two things (Section 34.4). First the fault: the record gets room for 63 letters, and there is a test with a long name in a calendar. This is version 1.8.2, one changed line and a test. It could be installed on the same evening.

On the next day, the switches go. For each one, the rule is: *the "on" branch stays, the "off" branch disappears, and then everything disappears that served only the choice.* The second half is the one that is forgotten. If one only deletes the `if`, there remain a variable that always has the same value, a function that returns a constant, and a second name for the same check.

```diff
-static int most = NAME_OLD - 1;
-void store_allow_long(bool yes) { most = (yes ? NAME_SIZE : NAME_OLD) - 1; }
-int store_name_most(void) { return most; }
-bool store_new_name(const char *text) { return store_name(text) && strlen(text) <= (size_t)most; }
```

The compiler helps. Delete the *declaration* first, and it names every place that still uses it. In our case, it found one in `ics.c` that we had overlooked. The tests help as well, and here in an unusual way: two of them failed, because they demanded the old message "a name has 1 to 31 letters". A test that fails after a removal is either a warning or a part of the thing that is being removed. One has to look, each time.

<figure>
<img src="../figures/fig36-12.svg" width="680" alt="On the choice between 31 and 63 letters hung: a variable, three functions, a constant, a test, two calls in the main programs, and the module switches.">
<figcaption><b>Figure 36.12</b> What hung on one choice. When the last user of <code>switches.c</code> is gone, the whole module goes, too.</figcaption>
</figure>

The result is version 1.9: 16 files, 21 lines added, 68 removed. No user notices anything. And one door is closed forever. As long as the switch existed, one could turn it off. Now the only way back is a new version.

### So that it does not happen again

Why was the switch forgotten? Not because Mina is careless. The day stood in a comment, and nobody reads comments on a certain day. So the team lets the computer read it. A small script looks at the lines in `switches.h` and compares the days with today. You will write its heart in the lab.

Should the build *fail* when a day has passed? Then one cannot install an urgent repair on October 16, because of something that is not broken. Or somebody moves the date by a year, in order to get through. We let the script write a line at each release, and the release goes on:

```text
warning: the switch long-names should be gone since October 15, 2027 (Mina)
```

The rest is a habit. On the first Monday of the month, when they test the copies, they also read the list of debts. It has never more than ten entries. What does not fit is not important enough.

### Check yourself

A function in your library is marked "deprecated, please use `open2`" for three years. The compiler prints a warning at each use. There are still 140 uses. What went wrong, and what do you do?

<details><summary>Answers</summary>

It was advisory: no date, no person, and a warning that everybody has learned to overlook. Count first: who are the 140, and what keeps them? Perhaps `open2` lacks something. Then: stop *new* uses, by a check that fails when the number rises above 140. Change the uses yourselves, as far as you can reach them, since you know both functions and the others do not. For the rest, name a day and a contact. Remove the function first for one hour or one day, to see who calls. Only then delete it.
</details>

## 36.7 Two more questions

### What a machine may do here

- **Good:** searching. "Where does this program decide between the same two cases a second time?" is a question for which it reads the whole code, and you check the answers one by one.
- **Good:** the many equal steps of a removal, one place per commit, with the tests after each.
- **Dangerous:** more code for the same price. If a copy costs nothing, the copies multiply. Interest is paid by whoever must understand them later, and this can also be the machine, which then reads four versions and picks the wrong one.
- **Dangerous:** "clean up this file". It has no goal and no end. It changes behavior in small places that no test covers. Say what should be easier afterwards.
- **It does not know the price.** Which debt hurts, only your list can say. It knows what other programs usually call ugly.

### Limits

All the hours in this chapter are estimates, and the estimates in Section 33.1 were often wrong. They are good enough to separate 4 months from 15 years, but not 4 months from 6.

The picture of the loan also has a limit. With a bank, one knows the interest in advance, and one can be asked to pay. Here, nobody sends a bill. Some debts disappear by themselves, because the program is replaced. Others come due in one night, like the copy of a name that has 38 letters.

And our curl numbers show where changes happen, not where the pain is. For this, you still have to ask people.

On the evening of March 7, Noor imported the calendar again. "booked: 1, taken: 0, skipped: 0." Then Noor took the comment with the two dates, which was no longer needed, and hung it on the wall next to the coffee machine.

## Summary

- A debt has a principal (the repair, once) and an interest (every later work costs more). Cost divided by interest per month is the time after which paying pays off.
- Faults, wishes, and ugly files that nobody touches are not debts.
- Interest often hides in combinations. Every switch and every yes-or-no parameter doubles them.
- Studies agree that files with bad marks have more faults and take longer. How much a repair brings, they do not show.
- Work concentrates in few files. Their list tells you where to look, and size alone tells you almost as much.
- Pay most debts on the way. Give the large ones a calculation, the sudden ones an alarm, and delete the rest.
- Replacing piece by piece brings something early. A big rewrite brings nothing until the end.
- Removing needs a day, a person, and a look at everything that served only the old choice.

## Lab 36. The switch that should be gone

You write the small tools of this chapter, use them on the history of curl, and remove an old switch from a program with 70 lines, together with the fault that it has hidden. It takes about 130 minutes. Download [lab-36.zip](https://leorium.com/software-engineering/downloads/lab-36.zip) and run `sh run.sh`. 0 of 15 checks pass before you start.

1. **The map** (35 minutes): `changes`, `rank`, and `fewest` find the files in which the work is concentrated.
2. **The price** (15 minutes): `payback` says after how many months a repair has paid for itself.
3. **The calendar** (20 minutes): `overdue` reads the comment in `switches.h`.
4. **The removal** (40 minutes): in the folder `sign`, the switch `wide` is on everywhere. Take it out, and everything that served only it. The switch `late` stays.
5. **The questions** (20 minutes): `answers.txt`.

<details><summary>Hints</summary>

- Before you change `sign`, turn the switch on (`echo wide > switches.txt`), and try long names with other bookings *after* them.
- `payback`: how do you round 12 / 2.5? And try 4.2 / 0.7 in Python.
- Delete the declarations in the header first, and let the compiler find the rest.
- What does `width` still tell when it always has the same value?

</details>

## Quiz 36

1. A repair costs 9 hours. Without it, each of 6 changes per month takes 15 minutes longer. After how many months has it paid off?
2. **Find the flaw.** "Our program has 300 warnings of the checking tool. This is our technical debt: 300."
3. A program has three switches and four yes-or-no parameters in one function that also asks the switches. How many ways are there? Which few would you test?
4. A name has 31 letters, and the record has 32 bytes for it. How many bytes are written behind the record? And with 40 letters?
5. The switch was on for half a year, the tests used sanitizers, and the fault stayed hidden. Name two changes in the *way of working* that would have found it earlier.
6. A study finds that files with many comments of the kind "TODO" have more faults. Give an explanation in which the comments do no harm at all.
7. In a program with 200 files, 10 files have 60% of the changes. Somebody wants to rewrite these 10. What do you ask first?
8. **Compare.** (a) 20 hours of work, saves 5 hours per month. (b) 3 hours of work, saves 1 hour per month. (c) 40 hours of work, saves 1 hour per month. You have 20 hours in this month, and the program will be used for at least two more years. What do you do?
9. In the calculation of the rewrite, *two* people instead of one add features to the old program, and one works on the new one. What happens?
10. Why did the team split the work of March 6 and 7 into two versions? Name two advantages.
11. **Defend or refute.** "The build must fail when the day of a switch has passed. Otherwise nobody takes it seriously."
12. **Design.** Your web page still supports an old address `/calendar?d=…` beside the new one `/day/…`. Nobody knows who uses the old one. Plan its end in four steps.

<details><summary>Answers</summary>

1. The interest is 6 · 15 = 90 minutes, so 1.5 hours per month. 9 / 1.5 = 6 months.

2. The number says nothing about cost. Some warnings are faults, some stand in files that nobody touches, and some are matters of taste. A debt has a principal and an interest, and neither is known here. Take the warnings in the files that are changed often, and look at those first.

3. 2⁷ = 128. Test everything off, everything as it is in use today, everything on, each switch alone, and the combinations that people really use. For the many others, tests with random combinations help (Chapter 8). Better still, separate the parameters into pieces.

4. 31 letters and the 0 are 32 bytes, so none. 40 letters and the 0 are 41, so 9 bytes.

5. For example: run all tests also with every switch on. Let the fuzzer choose the switches as a part of its input. Change the size of the record and the limit in one place, `sizes.h`, so that no second number exists. Or simply remove the switch on October 15: we found the fault in the hour in which we did it.

6. Difficult and new places get both more TODO comments and more faults. The comments are a sign of the difficulty, and perhaps they even help. Whoever deletes them makes nothing better.

7. Why are they changed so often? If they are lists or texts, nothing needs to be done. Then: what do the changes there cost more than elsewhere, and who says so? And whether one can begin with one of them, and with a part of it.

8. (a) pays off after 4 months, (b) after 3, (c) after 40, which is longer than the two years that are certain. So not (c). Both others are worth it, but they need 23 hours together, so 3 hours remain for next month. If (b) waits, you lose its 1 hour. If you do (b) first and then 17 hours of (a), (a) is finished a few days later, which costs a little less than an hour. So the order hardly matters. What matters is that you leave out (c), and do not begin three things at the same time.

9. *t* = 100 + 2*t* has no solution. The new program never catches up. The distance grows by one feature every week.

10. The repair was urgent and tiny, and could be installed at once. If the removal causes trouble, one goes back to 1.8.2, and the repair stays. Whoever searches later for the cause of something finds two small changes with two reasons.

11. Refute, in this form. A build that fails because of the date also stops urgent repairs, and the easiest way out is to change the date. But the sentence has a good core: a warning that nobody reads is worth nothing. In between: the warning goes to the person by name, and it is on the list for the next planning. Or the check fails only for *new* switches as long as an old one is overdue.

12. For example: (1) Count in the log who uses the old address, for at least a month, since some use it only once a month. (2) Answer old addresses with a redirection to the new one, and tell those whom you know. (3) Name a day, and turn the old one off for one hour or one day before it, and look at who calls. (4) Remove it, with everything that served only it, and let the old address say for a while where the new one is.

If you missed question 1, 2, or 8, reread Sections 36.1 and 36.5. For 3 to 5, reread 36.2, for 6 or 7, reread 36.3 and 36.4, for 9, reread 36.5, and for 10 to 12, reread 36.6.
</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| technical debt | 技術債 | principal | 本金 |
| interest | 利息 | hotspot | 熱點 |
| rewrite | 重寫 | deprecation | 棄用 |
| switch (feature flag) | 功能開關 | buffer overflow | 緩衝區溢位 |

## References

1. W. Cunningham, ["The WyCash portfolio management system"](https://c2.com/doc/oopsla92.html), OOPSLA experience report, 1992.
2. M. Fowler, ["Technical debt quadrant"](https://martinfowler.com/bliki/TechnicalDebtQuadrant.html), 2009.
3. T. Besker, A. Martini, and J. Bosch, ["Software developer productivity loss due to technical debt: a replication and extension study"](https://research.chalmers.se/publication/511450), *Journal of Systems and Software* 156, 2019.
4. A. Tornhill and M. Borg, ["Code red: the business impact of code quality"](https://arxiv.org/abs/2203.04374), TechDebt 2022.
5. J. Spolsky, ["Things you should never do, part I"](https://www.joelonsoftware.com/2000/04/06/things-you-should-never-do-part-i/), April 6, 2000.
6. H. Wright, ["Deprecation"](https://abseil.io/resources/swe-book/html/ch15.html), in *Software Engineering at Google*, O'Reilly, 2020.
