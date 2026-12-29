# Chapter 38. One change, from wish to production

Tuesday, April 25, 2028, 19:00. Two groups stand in front of the blue room. The dance group has booked it. Mei's choir wants to practice there with a singer in New York, over a video call. Mei holds up a phone: "Here it is. Tuesday, one o'clock in New York. That is seven o'clock here. I imported it myself!"

Vera looks at the list. The blue room was reserved for Mei, but from 13:00 to 14:00. For one hour at noon, it stood empty. Nobody had made a typing error, and no program had complained.

This is the last chapter, and it teaches almost nothing new. It follows one small change through everything that you have learned, from two annoyed groups to a version that is in use nine days later. Each step is short, since you know it already. What is new is how they fit together: what one step gives to the next, and what happens if it is left out. After this chapter you should be able to:

- carry a wish through all stages yourself, and say at each one what you hand over;
- decide which of the many tools a certain change needs, and which not;
- say why a tested change can still do harm, and plan its way into service;
- do the whole journey once more, alone, in the lab.

## 38.1 What is the matter?

### See it yourself

Noor begins as in Chapter 9: not with a guess, but with the smallest file that shows the fault.

```text
BEGIN:VCALENDAR
BEGIN:VEVENT
DTSTART;TZID=America/New_York:20280425T130000
DTEND;TZID=America/New_York:20280425T140000
SUMMARY:Practice with New York
END:VEVENT
END:VCALENDAR
```

`slot import blue one.ics` prints `booked: 1, taken: 0, skipped: 0`, and `slot list 2028-04-25` shows `13:00-14:00`. The file says where the clock hangs that shows one o'clock. The program reads the time and drops the place.

<figure>
<img src="../figures/fig38-1.svg" width="680" alt="The blue room on April 25. 13 to 14: booked for the choir, empty. 19 to 20: the dance group has booked, and the choir comes, too.">
<figcaption><b>Figure 38.1</b> April 25, on the clocks of the hall. The booking of the choir is six hours too early. So the store saw no conflict with the dance group.</figcaption>
</figure>

This is worse than the fault of Chapter 36. There, the program did nothing and said something unclear. Here it says "booked: 1", and it is wrong.

### Since when, and who else?

`git log` for `ics.c` answers the first question: since version 1.3 of August 2, 2027, the first one that could read calendars. So it is not a mistake in a later change. And nobody had seen that something was wrong. "Time zones" has stood on the list of wishes since November (Section 33.1), six hours, something nice for later. Nobody had asked what the program does *until then*. For nearly nine months, all tests passed, the fuzzer ran, and the reader was read again and again. (In Section 21.4, under "Check yourself", you have met this fault already.)

For the second question, Noor needs data. Vera still has the mails with the calendars that groups have sent, 31 files. A search with `grep` finds a place other than ours in four of them. One of these events is still to come. (Two more files contain a strange name, "W. Europe Standard Time". That is our own time, so Noor does not count them.)

The four files decide how urgent it is. It is no emergency as in Chapter 28. But it can happen again every day, it is silent, and it puts two groups in front of one door. Until there is a repair, Vera gets a sentence by mail within the hour: "Please do not import a file if `grep -i TZID` shows a place other than Vienna. Send it to me." That is no solution. But it is there at once, and it costs nothing.

### Check yourself

Why did the fuzzer of Chapter 21 never find this in millions of runs? Would more time have helped?

<details><summary>Answers</summary>

A fuzzer needs somebody who says what is wrong: a crash, or a broken promise. `ics.h` promised a real day and a real time, and 13:00 is both. The promise itself was incomplete. More time finds more inputs, but no missing sentence in a contract.
</details>

## 38.2 What should happen?

### Three kinds of time

It is tempting to begin with the code now. "Add six hours" would even be right, for this event. Noor reads the standard first [1]. It has three ways to write down a time, and our program understands one of them:

<figure>
<img src="../figures/fig38-2.svg" width="680" alt="Three ways to write a time: without a place, with Z, with a zone. Version 1.9: right, skipped, wrong. It should be: as it stands, moved, moved.">
<figcaption><b>Figure 38.2</b> The same moment can be written in three ways. Version 1.9 got the first one right, left out the second one, and got the third one wrong, unless the place was our own.</figcaption>
</figure>

A time without a place is "one o'clock, wherever you are". A `Z` at the end means **UTC**, the common time of the world, from which all others are counted. With `TZID`, the file names a **time zone**: an area whose clocks have gone together since 1970. Such zones have names like `America/New_York`.

### Two nights in the year

Why not simply note "New York: minus six hours"? Because it is not true all year. The clocks of New York change to summer time on March 12, 2028, and ours on March 26. In the two weeks between, the difference is five hours.

And there are two strange nights:

<figure>
<img src="../figures/fig38-3.svg" width="680" alt="March 26: after 1:30 comes 3:00, the hour from 2 to 3 is missing. October 29: 2:00 and 2:30 come twice.">
<figcaption><b>Figure 38.3</b> The clocks of the hall in 2028. On March 26, 2:30 does not exist. On October 29, it comes twice.</figcaption>
</figure>

Nobody practices at 2:30 in the night. But 2:30 in New York is 8:30 here, and 7:30 in the few weeks in which only one of the two places has summer time. The standard says that a time that comes twice means the first one, and that a time that is jumped over should be moved by the jump.

Now the team can write down what it wants. It talks to Mei and to Ana, for ten minutes each. Ana says something that was in nobody's mind: "I don't mind if it calculates. But I want to *see* it." So this becomes a part of the wish:

1. A time without a place is a time on the clocks of the hall, as before.
2. A time in UTC or in a zone that we know is booked at the same moment on our clocks.
3. If this changes the time, the program prints both times.
4. If the zone is not known, or the time does not exist there, the event is not booked, and the program says which one it is.
5. An event is skipped if it is not on full or half hours, in the file and on our clocks, if it ends on another day on our clocks, or if its two times have different zones. Seconds are ignored, as before.

Point 4 differs from the standard on purpose, which would move a time that does not exist. A human being has probably made a mistake there, and we have one we can ask.

And three things are *not* part of it: whole series, a hall in another city, and names of zones that only one calendar program knows. A series is counted as skipped, as before. An event with an unknown name is reported.

### Check yourself

A colleague says: "Point 3 is a comfort. Leave it out, then we are finished sooner." Which fault in *our own* future code would point 3 uncover?

<details><summary>Answers</summary>

Nearly every fault in the calculation. (Not the one that wrongly leaves the time as it is, since then no line appears.) Mei knows when the practice is. If the program prints "19:00-20:00 (in the file: 13:00-14:00, America/New_York)", the one person who can judge it sees it at the right moment. Without the line, a wrong result is as silent as before. It is the cheapest test of all: it runs in each use.
</details>

## 38.3 Where does it go?

### Four places

The calculation must stand somewhere. The team knows four possibilities, and each touches something else that was built earlier.

<figure>
<img src="../figures/fig38-4.svg" width="680" alt="The calendar goes into the cell with the reader. Out comes 13:00 and America/New_York. Outside, zone.c reads the rules from the disk and gives 19:00.">
<figcaption><b>Figure 38.4</b> The reader runs in a cell without any rights. The rules of the system are files on the disk. Who wants to use them must calculate outside.</figcaption>
</figure>

**In the reader**, `ics.c`. This seems natural. But since version 1.7, the reader has run in a cell in which it may not open any file (Chapter 29), and the rules of the zones are in files. One would have to make a hole in the wall for them.

**In the reader, with the rules from the calendar.** The standard has thought of this: a file with `TZID` must also contain the rules of the zone. Then no other file is needed. But these rules are a small language of their own ("the last Sunday in October"), and we would have to write a second reader for it, for text from strangers.

**With a table of our own.** "Vienna, New York, and Taipei are enough!" There would be no file and no new dependency. But governments change the rules. We would have to follow the news of the whole world, for ever.

**Outside of the cell**, in a new module `zone`, with the rules that every Mac and nearly every Linux system already has. They come from the **tz database**, which volunteers keep up to date, and arrive with the updates of the system [2]. The reader only hands over the name of the zone.

The team takes the last one. It writes the decision with its reason down, five lines, as in Section 17.6. The new module has a single function, and its promise fits into a comment:

```c
/* Expects: a real day, and minutes from 0 to 1439, on the clocks of `zone`, for example Asia/Taipei or UTC.
   Promises: day and minutes are now those on the clocks of the hall, at the same moment. If a time comes twice, because the
   clocks go back in the night, the first one counts. False, and both stay as they are: this computer does not know the zone,
   or the clocks there jump over this time. The name can be anything, since it comes from outside. */
MUST_USE bool zone_move(const char *zone, char day[11], int *minutes);
```

The last sentence of the comment is from Chapter 29. The name of the zone comes out of a stranger's file, and we turn it into the name of a file that we open. What if it is `../../../etc/passwd`? So only letters, digits, and a few signs are allowed.

One limit remains. In the night in October in which an hour comes twice, a booking only says "2:30", and not which one. That was so before.

### A trap in the library

Before writing it, Noor tries out the tool that she wants to rely on. One can ask `date` for the time in each zone, here for the same moment:

```text
TZ=Asia/Taipei       2028-05-06 01:00 CST
TZ=Europe/Atlantis   2028-05-05 17:00 UTC
```

There is no zone called Atlantis. The library does not say so. It takes UTC and goes on. If we trusted it, a typing error in a file would give us the same kind of fault as the one we are repairing: a wrong time, silently. This is why `zone_move` first looks whether there is a file for the zone.

A two-minute experiment has found this. **Try the foundation before you build on it.**

### Check yourself

In April 2028, a country decides to give up summer time from October on. What has to happen until our program calculates correctly? What if the update comes too late?

<details><summary>Answers</summary>

The tz database must be changed, the maker of the system must deliver it, and the computer of the hall must install the update. Our program needs no new version. If the update is late, events in this country are wrong by one hour, and the printed line of point 3 is the only place where somebody can notice it. Bookings that were already made do not change by themselves: we store the time on our clocks, and not the original one.
</details>

## 38.4 Building it

### Small steps, tests first

The change is made in four commits on a branch, each of which passes all tests: the module `zone` with its tests, the reader that hands over the name, the command that puts both together, and the version number. (In the public history, they are one.)

A coding agent writes the first version of `zone.c`, from the comment above and the list of cases. This is the kind of task for which Chapter 15 found it useful: small, with an exact contract, and easy to check. It takes a few minutes. The checking takes longer.

<figure>
<img src="../figures/fig38-5.svg" width="680" alt="126 new lines of program, 93 of tests, 6 of other files.">
<figcaption><b>Figure 38.5</b> What the change consists of. More than a third of the new lines are tests. The line that repairs Mei's booking is one of 126.</figcaption>
</figure>

### A second opinion about time

With which times does one compare? If Noor calculates the expected values with the same library, she tests the library against itself. The answer in Section 21.4 names the remedy: a comparison with a program that knows time zones and is not ours.

Python has its own code for the zones. A script chooses 20,000 random times between 2010 and 2030 in 597 zones, and in addition, for each zone, all half hours of the days in 2028 on which its clocks change. On our Mac, these are 38,240 times in all. 380 of them never come, since the clocks jump. The result: no difference.

(Both programs read the same rules of the tz database. If a rule in it is wrong, both are wrong. The comparison tests our *calculation*, not the world.)

### Do the tests notice anything?

A result without any difference is beautiful, and suspicious. Perhaps the comparison compares nothing. So the team makes ten mistakes on purpose, one at a time, as in Chapter 8, and looks at who notices.

<figure>
<img src="../figures/fig38-6.svg" width="680" alt="Ten planted faults and who catches them: tests of zone 6, tests of the reader 3, tests of the whole program 6, comparison with Python 4 of 6.">
<figcaption><b>Figure 38.6</b> Ten planted faults and four nets. No net catches everything. Each fault is caught by at least one, but the fifth and the eighth only since a test was added.</figcaption>
</figure>

The fifth one was a surprise. Without the check of the letters, a name could climb out of the folder of the zones, and *all* tests still passed. The reason: a second check further down reads the first four letters of the file and refuses everything that does not begin with `TZif`, the mark of these files. So `/etc/passwd` was refused anyway, but by the wrong wall. (On a Mac, the folder of the zones is a link to another place, and there this path leads to nothing. That is luck, and no wall at all.) The test only seemed to test the first one. A new test takes a way out of the folder and back in, to a file that is a real zone. Now only the first wall can stop it.

Two walls, one behind the other, are good. But each needs a test that the other one cannot pass in its place.

### Another pair of eyes

Now all tests are green, and Tomas reads the change (Chapter 13). There are four remarks:

- *"What if somebody writes `tzid` in small letters?"* The program looked for `TZID=`, and the standard allows both. Noor tries it: `booked: 1`, at 13:00, without a word. It is *the very fault that we are repairing*, in a second spelling. All tests had passed, 38,240 comparisons too, since they begin behind the reader. The eighth fault in the figure is this one, put back in.
- *"The message prints the name of the zone. Where does it come from?"* From the stranger. A name can contain invisible letters that a terminal obeys, for example "clear the screen". The reader now puts a question mark in their place.
- *"`setenv` changes the zone of the whole program. Is anybody else asking for the time?"* In `slot`, nobody is. In `slotd`, it would be a real fault, since several things run there. The module is not linked there, and `arrows.sh` complains if a file of `slotd` includes `zone.h`.
- *"Why is the name of the hall's zone in the code and not in a setting?"* There is one hall. If there are two, it is one line. This remark leads to no change, and that is fine as well.

### Check yourself

The comparison with Python has found nothing. Was it a waste of time? What would you say if it had cost three days instead of one hour?

<details><summary>Answers</summary>

No. Before it, we believed that the calculation was right. Now we know it for 38,240 times, among them the nights of 2028 in which the clocks change. (It says nothing about the reader, as we have just seen.) And it can run again after each change. With three days, one would have to compare: what does a mistake cost here, and is there something cheaper, such as 50 chosen times from a table on the web? For a hall, probably. For an airline, three days are cheap.
</details>

## 38.5 Into service

### A repair that broke more

On February 29, 2012, a part of Microsoft's cloud did not work, because of a date [3]. A program created certificates that were valid for one year. For the end, it took today's date and added one to the year. On this day, that gave February 29, 2013. There is no such day.

The fault itself was found in less than three hours. What came then is the reason for this section. Seven groups of servers were in the middle of an update, and needed a special repair, a mixture of an old and a new version. It was tried on one server. The programs on it started and seemed to be well. The team felt sure enough, and at 2:47 in the night, it sent the repair to all servers of the seven groups *at the same time*, and not step by step as usual. But the two parts did not fit together, and no program could reach the network any more, including those that had been healthy before. The test had looked at whether they started, and not at whether one could reach them.

<figure>
<img src="../figures/fig38-7.svg" width="680" alt="16:00 fault begins. 18:38 cause found. 18:55 administration switched off. 2:11 first group repaired. 2:47 wrong repair to seven groups. 8:00 mostly running.">
<figcaption><b>Figure 38.7</b> The night of February 29, 2012 (Pacific time, beginning on the evening of February 28). The first fault was a wrong date. The second one was a repair that went to everybody at once.</figcaption>
</figure>

**Evidence: medium.** This is one incident, told by the company itself, but in detail, with times and with its own mistakes. That a repair should go out in steps does not rest on this night alone (Chapter 26).

These were experts under pressure, who wanted to help quickly. Exactly for such moments, the way into service must be so easy that nobody wants to go around it.

### Our way

**The gate** (Chapter 25) builds the commit twice in empty folders and runs all tests. It takes one minute. `gate: yes, 917211e`.

**The fuzzer** runs for a minute on the changed reader, since this part has met strangers' files: 2.4 million inputs, no crash. In the night, it runs longer.

**Old files, both versions.** This step costs almost nothing, and is often forgotten. Vera's 31 files go through version 1.9 and through 1.10, each time into an empty store, and `diff` compares the results. For 27 files, there must be *no* difference. For four, there must be one, and a person looks at each.

There are *six*. The other two are those with "W. Europe Standard Time", the name that an office program gives to our own zone. Noor had seen them on the first day and thought: that is us, nothing to do. Version 1.9 had booked them at the right time, by luck, since it ignored every name. Version 1.10 refuses them: "unknown time". For the people behind these files, the repair would have been a new fault. So the module learns this one name, and now there are four differences. A changed module means: back to the gate and to the fuzzer, from the beginning. (The hash and the numbers above are those of the second round.) No invented case had shown this. The old files know what people really send.

**One computer first.** On Wednesday, May 3, version 1.10 runs on Vera's computer only. On Thursday, everybody gets it. Chapter 26 has a script for this: `deploy.sh` replaces the version and asks whether it is well. If it is not, the old one comes back by itself.

But whom does it ask? It asks `slotd`, and it replaces only `slotd`. Our change is in the command `slot`. With a completely wrong `zone.c`, the answer would still be "well". This is the test of 2012 once more: it looks at something that works anyway. So here, people must do both. Vera keeps version 1.9 beside the new one, imports Mei's file on Wednesday, and reads `19:00-20:00` in the output. If not, she takes the old one again. **Ask the question that the change was about.**

<figure>
<img src="../figures/fig38-8.svg" width="680" alt="Gate, fuzzer, old files, one computer, all. From each a way back.">
<figcaption><b>Figure 38.8</b> The stations of the change. Each one can stop it, and from each one there is a way back.</figcaption>
</figure>

Is there a way back for the *data*, too? Version 1.10 writes the same kind of file as 1.9. So yes: one can return at any time. If it had changed the file, this question would have been the largest one of all (Chapter 20).

### The bookings that are already wrong

A repaired program does not repair its old results. In the store, there is perhaps still a booking at 13:00 that should be at 19:00. The program cannot find it, because the place was never stored. This is where Vera's old files help: one of the four has an event in the future, on May 16. She writes to the group and moves it by hand.

It is easy to forget this step, because the tests are green and the entry is closed. Ask after each repair: **what has the fault left behind?**

### Telling people

Three texts go out, each for somebody else:

- For developers, the message of the commit. Below its first line, it should say what was wrong, why it is solved outside of the cell, and what is left out on purpose. (The history in our archive keeps only first lines.)
- For users, one line in the list of changes: "Events from other time zones are now booked at the right time, if the program knows the zone. It shows you both times."
- For Mei and the dance group, a mail from Ana. It has no technical word in it, and it says sorry.

### Check yourself

A manager says: "The change has 126 lines. Why does it take nine days?" Answer in three sentences.

<details><summary>Answers</summary>

For example: "The people worked on it for about two days in all, and the rest was waiting: for a talk with Mei, for the review, and for one day on a single computer. We could shorten the waiting, and next time we will ask for the review on the same day. The day on one computer we want to keep, since it is what protects the others if we are wrong." (Compare with Section 33.5: look at the waiting first, not at the working.)
</details>

## 38.6 Looking back

### Where the time went

On May 9, the team talks for half an hour, without looking for somebody to blame. Noor has written down her hours:

<figure>
<img src="../figures/fig38-9.svg" width="680" alt="Hours: understanding 3.5, talking and specification 2.5, design and trying 2, writing 2, tests and checking 3.5, release and old bookings 1.5.">
<figcaption><b>Figure 38.9</b> The hours of the change, as in Noor's notes. Writing the code is one of the smaller parts.</figcaption>
</figure>

Two hours of 15 went into writing the code. If a tool made this part ten times as fast, the change would be finished about two hours sooner, and not ten times as fast. (This is the calculation of Amdahl from Chapter 31, for people.) If the same tool helps with understanding and checking, it counts more. And if it writes code that nobody understands, it makes the large parts larger.

What do they change? One thing only: the team's list of questions for each new input from outside gets a line. "In which *unit*, and whose *clock*?" It would have found this fault in August 2027, in a minute.

### The whole book on one page

<figure>
<img src="../figures/fig38-10.svg" width="680" alt="Seven stations with their chapters: understand, specify, design, build, check, release, run and learn. An arrow leads back to the start.">
<figcaption><b>Figure 38.10</b> The chapters of this book along the way of a change. What is learned at the end goes back to the beginning.</figcaption>
</figure>

The figure looks like a line. In reality, each station sends you back at times. The trap in the library changed the design. The planted fault changed a test. And if Ana's answer had been different, there would have been no change at all, but only a sentence on a sheet of paper next to the computer. This would have been engineering, too.

Do you need all of it each time? No. For a wrong word on a page, you need a commit, a look, and the gate. How much is right depends on two questions, which have followed us since Chapter 1: **What does it cost if this is wrong? And how would we notice?** When the answers are "little" and "at once", go quickly. If they are "much" and "never", take every station.

### Check yourself

Choose for each change the stations that you would leave out: (a) a new color for a button, (b) a faster search in the store, (c) a new form for the passwords.

<details><summary>Answers</summary>

(a) No specification, no planted faults, no fuzzer. A look, the check of the contrast (Section 19.6), the gate, and the way back are enough. (b) No talk with users, if nothing changes for them. But measure before and after, compare old and new with random inputs, and look at the data. (c) Leave out nothing. Mistakes there are silent and expensive, and it is better not to invent the form yourself.
</details>

## 38.7 What a machine changes, and what it does not

### What a machine may do here

- **Good:** every single station has a part that it does well: a small file that shows the fault, a first version from an exact contract, a list of strange cases, the comparison of old and new results.
- **Good:** asking it after each station, "what have we forgotten?" It has read about many more incidents than you have. Many answers will not fit your case. One that does is worth the reading.
- **Dangerous:** letting it walk the whole way alone. It might add six hours, write a test that expects six hours, and report success. Then all nets have been made by the one who made the fault.
- **Not possible:** answering for it. When two groups stand in front of one door, somebody has to say "that was us", and to decide what is owed to them.

### Limits

This was a small change in a small program, and everybody involved sat in one building. In a large company, the design would be read by other teams, the change would go to one user in a hundred first, and the zone of the hall would be a setting from the first day. The stations are the same. There are more people at each.

The story is invented, like all of `slot`: the 31 files, the hours, and the talks. The programs are real, and so are the first two remarks of the review and the surprise with the old name: a reviewer of this chapter found them in our own change, after all tests had passed. The comparison with Python and the script that plants the ten faults are in [programs.zip](https://leorium.com/software-engineering/downloads/programs.zip), under `code/ch38`. The fuzzer starts with `make fuzz`, if there is a Clang with libFuzzer (Chapter 21). And there are kinds of software for which this book has said little: programs that must hold a deadline of a millisecond, that can hurt people, or that learn from data. Their engineers need everything from here, and in addition rules of their own.

### Where to go from here

You have seen one program from its first wish to its 35th step. The best next thing is not another book. Take a program that somebody else really uses, even if it is only one person, and keep it alive for a year. Most of what is in these chapters makes sense only when you get a mail on a Tuesday evening from somebody who stands in front of a locked door.

## Summary

- Begin with the smallest case that shows the fault. Then ask since when, who else, and what helps until the repair is there.
- A wrong result without a message is worse than a crash. Print what the program has decided, so that somebody can object.
- Find out what the words mean before you calculate. A time without its clock is not a time.
- Try the foundation. A library may answer a wrong question silently.
- Compare with something independent, and plant faults to see whether your nets hold. Then let somebody else look.
- A tested change can still do harm. Send it out in steps, test it with old data, ask the question that the change was about, keep the way back, and repair what the fault has left behind.
- How much of this you need depends on what a mistake costs, and on how it would be noticed.

## Lab 38. Your change

Now it is your turn, from the wish to the plan for its release. Mei writes: "I cancelled Thursday's practice in my phone and imported the calendar again. The room is still booked, and now the drama group has no place." It takes about 180 minutes. Download [lab-38.zip](https://leorium.com/software-engineering/downloads/lab-38.zip) and run `sh run.sh`. 3 of 13 checks pass before you start.

1. **Understand** (30 minutes): find in the standard how a calendar marks a cancelled event, and decide seven cases in `spec.txt`.
2. **Build** (40 minutes): change `slot/ics.c`, and nothing else in the program.
3. **Test** (50 minutes): write your own calendars in `cases/`. They are tried on five readers with planted faults, and must catch each of them.
4. **Review** (25 minutes): an agent has written the change, too. Find in `agent.diff` what must not go in.
5. **Release** (35 minutes): the message of the commit, and the order of the stations.

<details><summary>Hints</summary>

- The standard says something about large and small letters in names and in values.
- An alarm inside of an event is a part of its own. It can have lines with the same names.
- What does your reader remember when the next event begins?
- A case for a planted fault is best if it fails for one reason only.

</details>

## Quiz 38

1. The fault existed for nearly nine months. Name three nets of this book that could not find it, and the reason that they have in common.
2. **Calculate.** A meeting is at 9:00 in New York on March 20, 2028, and again at 9:00 on April 3. When is it on the clocks of the hall?
3. Why does `zone_move` give back "false" instead of a guess if the zone is unknown?
4. **Find the flaw.** "Our tests use the function `localtime_r` to calculate the expected values, so they are certainly right."
5. Suppose version 1.10 had stored the zone of each event in the file of the bookings. Which question of Section 38.5 would have got another answer, and what would the team have had to do?
6. In the night of 2012, one server was tested before the repair went out. What was wrong with this test, and what would have limited the damage even so?
7. A change takes 20 hours, 3 of them for writing code. A tool halves the writing and adds 2 hours of checking. What is the result?
8. **Defend or refute.** "Since the four files with other zones are only 13%, we should tell people not to import such files, and leave the program as it is."
9. Which station finds each fault first: (a) the program does not compile on Linux, (b) the new version refuses a file that the old one accepted, (c) nobody understands the message on the screen, (d) the wish was a misunderstanding?
10. **Transfer.** A shop stores prices as numbers without the currency. What are the parallels to this chapter: the fault, the promise that is missing, the line on the screen, and what is left behind?
11. Why does the team test old files with both versions, although all tests pass?
12. **Design.** Your program gets a new button "delete my account". Write down the stations, with one sentence each about what you would do there.

<details><summary>Answers</summary>

1. For example the fuzzer, the sanitizers, and the static analysis. The tests by hand and the reviews could have found it, but did not. The common reason: all compare the program with a promise, and the promise did not mention other clocks.

2. On March 20, New York already has summer time, and we do not: five hours, so 14:00. On April 3, both have it: six hours, so 15:00.

3. It cannot know the right time. A guess would look like a result, and nobody would check it. "False" forces the caller to do something, and the person sees a message.

4. The program uses the same function. If it is used wrongly, for example with the wrong zone, both are wrong in the same way. The expected values must come from somewhere else: another program, a table, a calculation by hand.

5. Whether there is a way back for the data. The old version could not read the new file. The team would first have to release a version that can read both, and write the new form later (Chapter 20).

6. It asked whether the programs started, and not whether they could be reached, so it did not test what users need. Even with this weak test, going to one group of servers first, and waiting, would have limited the damage.

7. 20 − 1.5 + 2 = 20.5 hours. Slower, although the writing is twice as fast.

8. One can defend it for a week, as the mail to Vera did. As a solution, it is weak: it depends on people who remember to look, the mistake is silent, and it puts two groups in front of one door. The repair costs two days, once. With one such file in ten years, the sentence on paper would be the better solution.

9. (a) The gate, if it runs on Linux as well. (b) The comparison with old files. (c) The first computer, or better, showing it to one person beforehand. (d) The talk before the specification, if it takes place. Otherwise the release.

10. The fault: 100 yen are taken for 100 euros. The promise: "a number" instead of "an amount with its currency". The line: "100 JPY = … EUR" for the person who can judge it. Left behind: all old orders, in which the currency was never stored.

11. The tests contain what somebody has thought of. The old files contain what people really send, such as the name "W. Europe Standard Time". The step answers a different question: does anything change for those who were content?

12. For example: *wish*: what do people expect, at once or after 30 days? *Law*: what must we keep (Chapter 35)? *Specification*: what happens to bookings in the future? *Design*: where is data about a person? *Building*: mark first, delete later. *Tests*: another person with a similar name stays. *Review*: somebody who asks how an attacker would use the button. *Release*: for a few people first. The way back is the hard part here, since deleted is deleted. *After*: count how often somebody asks for the data back.

If you missed question 1, 3, or 4, reread Sections 38.1 to 38.4. For 2, reread 38.2, for 5, 6, 9, or 11, reread 38.5, and for 7, 8, 10, or 12, reread 38.6.
</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| time zone | 時區 | UTC | 世界協調時間 |
| summer time | 夏令時間 | tz database | 時區資料庫 |
| workaround | 暫時解法 | way back (rollback) | 回復 |

## References

1. B. Desruisseaux (editor), ["RFC 5545: Internet Calendaring and Scheduling Core Object Specification (iCalendar)"](https://www.rfc-editor.org/rfc/rfc5545), IETF, September 2009. Section 3.3.5 has the three kinds of time.
2. ["Theory and pragmatics of the tz code and data"](https://data.iana.org/time-zones/theory.html), IANA, read December 28, 2026.
3. Microsoft, ["Summary of Windows Azure Service Disruption on Feb 29th, 2012"](https://azure.microsoft.com/en-us/blog/summary-of-windows-azure-service-disruption-on-feb-29th-2012/), March 2012.
