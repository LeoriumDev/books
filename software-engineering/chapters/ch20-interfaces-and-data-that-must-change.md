# Chapter 20. Interfaces and data that must change

On July 9, 2027, Sam books the blue room by mistake. The page cannot cancel yet, so Sam writes to Ana: "please cancel booking 1". Ana does it. (She stops the server for a moment, because only one program may change the file.) Mei sees that the room is free, and books it. In the evening, a volunteer at the desk finds Sam's mail, does not know that it is done, and does it again. The next day, Mei's group stands before a locked room. In a small copy, it looks like this:

```text
$ slot book blue 2027-07-10 19 20 Sam
booked: number 1
$ slot cancel 1
canceled: number 1
$ slot book blue 2027-07-10 19 20 Mei
booked: number 1
$ slot cancel 1
canceled: number 1
$ slot list 2027-07-10

```

Each command does what it promises. But `slot` gives the next booking the highest number plus 1. If the highest one has just been canceled, its number is given out again. Nobody noticed that for half a year, because Ana was the only one who used the numbers, and always at once. Now they are in mails, and mails stay.

The repair looks small: remember which number comes next. But where? The program ends, and only the file remains. So the *file* must change. And this file is read by the version on Ana's desk, by the server, by the backup from March, and by a little script that nobody has thought of.

This is the most delicate kind of change. You cannot change everything at one moment, since the old data, the old programs, and the old expectations are still there. This chapter shows how you do it anyway, step by step, without a night on which everything stands still.

By the end you should be able to:

- say for a change which old and new programs and files still fit together;
- design a format that can be changed later;
- split a dangerous change into steps, and know up to which one you can go back;
- say what a version number promises, and how often the promise is kept;
- take an old interface away without breaking the people who use it.

You need contracts (Chapter 5), modules (Chapter 6), and the server of Chapter 19.

## 20.1 Who else reads it?

### The screen at the door

Mina asks around before she changes the file. At the entrance hangs an old tablet that shows who is in which room. Sam's group built it in March. It runs one line of `awk`:

```sh
#!/bin/sh
# The screen at the door: who is here on this day? Sam's group has written it in March. Usage: sh door.sh DAY
awk -v day="$1" '$2 == day { printf "%-8s %s\n", $5, $6 }' bookings.txt

```

Nobody had promised Sam that the file has this form. But it always had, so the script worked, and now it is a part of the building. You know this from Section 5.6 as Hyrum's law: with enough users, everything that can be observed will be used by somebody. "Enough" can be two.

<figure>
<img src="../figures/fig20-1.svg" width="680" alt="bookings.txt in the middle. Known: slotd reads and writes it, slot 1.0 on Ana's desk reads it, tests read it. Found by asking: the screen at the door reads it, and a backup from March may one day be read again.">
<figcaption><b>Figure 20.1</b> Who reads or writes <code>bookings.txt</code>. Three were known. The script and the copy from March were found by asking and by searching.</figcaption>
</figure>

So the first step of each change of an interface is a list: who uses this? Search in the code, look into the logs, ask people, and look at what runs at night. For things that you cannot find, there is a trick: make the change visible for an hour, at a quiet time, and see who calls.

### Two directions

Now put old and new side by side. There is a program that writes and a program that reads, and each can be old or new. That gives four combinations:

<figure>
<img src="../figures/fig20-2.svg" width="680" alt="Four fields. Old program and old file: works. New program and old file: must be backward compatible. Old program and new file: must be forward compatible. New program and new file: works.">
<figcaption><b>Figure 20.2</b> Old and new programs and files. Without help, only the diagonal works. The two other fields have names, and the one at the bottom left is forgotten most often.</figcaption>
</figure>

- **Backward compatible**: the new program can read what the old one has written. Nearly everybody thinks of that, since otherwise the old data would be lost.
- **Forward compatible**: the *old* program can work with what the new one writes. This is needed whenever both run at the same time, and whenever you want to go back to the old version after the first day.

"We will never need that, we replace all at once" is often said and seldom true. On Ana's desk the old `slot` stays until somebody installs the new one. A phone still shows the form that it loaded yesterday. And a new version can have a fault (Chapter 26), so you must be able to go back, with the data that has been written since then.

You know the most expensive example. In Chapter 1, seven servers of Knight Capital had the new program and one had the old one. Both understood the same message, but the word in it had a new meaning. The old program followed the old one, and the company lost more than 460 million dollars in 45 minutes.

### Three kinds of change

| change | example | old readers |
|---|---|---|
| **add** something | one more line at the beginning | see something unknown |
| **remove** or rename | `name` is now called `group` | miss something, and mostly complain |
| **change the meaning** | times are now in seconds | notice nothing, and are wrong |

The third one is the worst. Nothing crashes. The form is right, only the meaning is wrong. So there is a strict rule for it: *never give an old name a new meaning.* Take a new name, and let the old one die. In **Protocol Buffers**, a format that Google uses for data between programs, each field has a number. The manual says that these numbers should never be used again after a field has been removed, and names what can happen otherwise: time lost with searching for faults, damaged data, and private data that gets out [1].

The booking number of Sam was exactly this fault. The old name "1" got a new meaning.

### Check yourself

1. The new `slotd` adds the line `next 213` to the file. The old `slot` ignores lines that it does not understand, and writes the file again without them. Is this forward compatible?
2. For each change of a function `int price(int minutes)`, say what a caller notices: (a) a second parameter is added, (b) it now returns cents instead of euros, (c) it is now faster.

<details><summary>Answers</summary>

1. Only for reading. As soon as the old program writes, the number is lost, and the fault with Sam's mail is back. Whoever ignores something unknown must at least *keep* it, or must not write.
2. (a) The compiler refuses the old calls, so all are found, as far as they are compiled again. (b) Nothing, and all bills are a hundred times too high. (c) Nothing, as a rule. But a caller could have relied on the slowness, for example as a pause.

</details>

## 20.2 A format that can grow

### What format 1 lacks

The old file begins with the first booking:

```text
3 2027-07-12 1140 1230 blue chess-club
7 2027-07-13 540 600 green Lou
```

There is no place in it to say anything about the file as a whole, not even which format it is. Mina and Noor design format 2. When a file must be changed anyway, one can solve a second problem with it: names may have spaces from now on.

<figure>
<img src="../figures/fig20-3.svg" width="680" alt="A file of three kinds of lines. slot 2: which format is this. next 213: the number for the next booking, also if the last one is canceled. Bookings: the name goes to the end of the line and may have spaces.">
<figcaption><b>Figure 20.3</b> Format 2. The first line says which format it is, the second one what is true for the whole file. Each part has a reason.</figcaption>
</figure>

The most important part is the most boring one: `slot 2`. A **version number** in the data costs seven bytes here. With it, each program can say "I know this", or "this is newer than I am". Without it, a program has to guess. Put one into every file format and every message on the first day, when it seems unnecessary. Our format 1 had none. We were lucky that no booking can begin with the word `slot`.

And here is a good test for a new format: what does the *old* program do with it?

```text
the file in format 1
  1.0:   1  2027-07-12  19:00-20:30  blue     chess-club
  1.1:   1  2027-07-12  19:00-20:30  blue     chess-club
  1.2:   1  2027-07-12  19:00-20:30  blue     chess-club
  door: blue     chess-club
the file in format 2, and a name with a space
  1.0: bookings.txt, line 1: this is not a booking
  1.0: Nothing is changed.
  1.1:   1  2027-07-12  19:00-20:30  blue     chess-club
  1.1:   2  2027-07-12  19:00-21:00  green    yoga course
  1.2:   1  2027-07-12  19:00-20:30  blue     chess-club
  1.2:   2  2027-07-12  19:00-21:00  green    yoga course
  door: blue     chess-club
  door: green    yoga

```

Version 1.0 refuses the new file. It says so, and it changes nothing. That is not comfortable, but safe. We did not plan it in January. It is the reward for the careful reading in Chapter 5. The script at the door does not refuse. It shows "yoga" instead of "yoga course". Nobody is hurt by it, but it is wrong without a word.

### Tolerant or strict?

What should a program do with something that it does not expect? There is a famous old answer. It is known as the **robustness principle** and goes back to the first descriptions of the internet in 1980. In the rules for its computers of 1989 it reads: "Be liberal in what you accept, and conservative in what you send" [2]. The early internet was built like that, by many people who all made small mistakes, and it worked.

Over the years, the price became visible. If everybody accepts wrong messages, nobody notices that they send them. The wrong form becomes normal, and one day a newcomer must imitate it, because otherwise nothing works with them. In 2023, the Internet Architecture Board wrote this down. Tolerance hides faults, and the protocol decays. Better are exact rules for what happens to unknown and wrong input, and somebody who maintains them [3].

<figure>
<img src="../figures/fig20-4.svg" width="680" alt="Three cases. Wrong: refuse with a message. New and may be ignored: ignore, but keep it when writing. New and important: stop and say that this program is too old.">
<figcaption><b>Figure 20.4</b> Three different cases that are often mixed up. For each, the format should say what is to be done.</figcaption>
</figure>

So separate the cases. What is *wrong* is refused, with a message. What is *new, and may be ignored,* is ignored, but kept if you write the data again. What is *new and important* must stop an old program. How does the old program know which one it is? The format must say it from the beginning. Protocol Buffers keeps unknown fields in its own format, but loses them if somebody turns the data into another format in between. The picture format PNG uses capital letters: each part of a file has a name of four letters, and if the first one is a capital, a program that does not know this part must not show the picture as if all were well [4].

**Evidence: opinion.** This is experience of people who have maintained formats for decades, and not an experiment. But the reasons are easy to check in every old format.

For `slot`, we take the simplest rule: everything unknown is refused. We have two programs, both our own, and what is in the file are promises to people. The function for one line reads it, writes it again, and compares:

```c
/* Expects: a whole line of format 2. Whatever is not exactly what we would write is refused: better a question today than nonsense tomorrow. */
static const char *read_line_2(const char *line, int next) {
    struct booking b; int end = 0; char again[200]; size_t n;
    if (sscanf(line, "%d %10s %d %d %31s %n", &b.id, b.day, &b.from, &b.to, b.room, &end) != 5) return "this is not a booking";
    n = strcspn(line + end, "\n");
    if (n >= sizeof b.name) return "this name is too long";
    memcpy(b.name, line + end, n); b.name[n] = 0;
    snprintf(again, sizeof again, "%d %s %d %d %s %s\n", b.id, b.day, b.from, b.to, b.room, b.name);
    if (strcmp(line, again) != 0) return "this is not a booking";
    return b.id < next ? store_put(&b) : "this number is not lower than the next one";
}
```

This is a nice trick. We do not need to list all wrong forms: two spaces, a missing one, a zero before a number, something behind the name. A line is right only if it is exactly what we would write ourselves.

### Check yourself

1. Why is `next 213` in a line of its own at the top, and not a number at the end of the last booking?
2. A colleague proposes a file name instead of the first line: `bookings2.txt`. What is good about it, what is bad?
3. In the lab of this chapter, a line that begins with `?` is unknown and must be kept. Which of the three cases is this?

<details><summary>Answers</summary>

1. It belongs to the whole file and not to one booking. If all bookings are canceled, it must still be there. That was the fault of format 1.
2. Good: old programs do not even open it. Bad: an old program finds no `bookings.txt`, believes that there are no bookings, and creates a new, empty one. Then there are two truths. A number inside travels with the data, also if somebody renames or mails the file.
3. New, and may be ignored. If the program writes the file, it must put the line back.

</details>

## 20.3 Never in one step

### The one big evening

This would be the plan of an impatient person: on Monday evening, stop everything, convert the file, install the new version everywhere, start again. For a community center it might even work. What if something goes wrong on Tuesday at noon? The new version loses bookings of a certain kind, and you want to go back. But the old version cannot read the new file. And the file from Monday lacks the bookings of Tuesday.

The dangerous thing is not the change. It is that there is no way back.

### Three steps

The way out has been described many times, under the names **expand and contract** and **parallel change** [5]. First make the new thing possible, then move, then take the old one away. Between the steps, both are allowed.

<figure>
<img src="../figures/fig20-5.svg" width="680" alt="Version 1.0 reads and writes format 1. Version 1.1 reads formats 1 and 2 and writes the one it has read. Version 1.2 reads 1 and 2 and writes 2. 1.0 and 1.1 fit together, 1.1 and 1.2 fit together, 1.0 and 1.2 do not.">
<figcaption><b>Figure 20.5</b> Which version reads and writes which format. Two versions that stand next to each other can always work with the same file. So the step from 1.1 to 1.2 can be taken back, and so can the one from 1.0 to 1.1, but only one at a time.</figcaption>
</figure>

1. **Expand.** Version 1.1 can read both formats. It still *writes* format 1. For the users, nothing changes. It is installed everywhere, on the server and on Ana's desk, and runs for two weeks.
2. **Migrate.** Version 1.2 writes format 2. The first change converts the file. If something is wrong with it, we go back to 1.1, which can read the new file, too. That is why it had to come first.
3. **Contract.** When nobody needs the old way any more, it is removed. In our case, this is what writes format 1, and it already went with version 1.2. What *reads* it stays, because Ana has backups in format 1, and a backup that nobody can read is none.

The order of the first two is the whole secret. *First everybody must be able to read the new form. Only then may anybody write it.* If you remember one sentence of this chapter, take this one. It holds for files, for messages between servers, and for tables in a database.

There is one trap in step 1. What does version 1.1 write if it has read a file in format 2, because we have come back from 1.2? If it wrote format 1, "yoga course" would not fit, and the number 213 would be gone. So its rule is: write what you have read.

```c
bool file_save(void) {
    FILE *f = fopen(NEW, "w");
    if (!f) return false;
    if (format == 2) fprintf(f, "slot 2\nnext %d\n", store_next_id());     /* write the format that was read, so that nothing gets lost */
    for (const struct booking *b = store_after(0); b; b = store_after(b->id))
        fprintf(f, "%d %s %d %d %s %s\n", b->id, b->day, b->from, b->to, b->room, b->name);
```

And one more trap. For step 1, Noor also had tidied up a rule: names must not contain invisible letters. A reviewer asked: "And if somebody has such a name already?" Version 1.0 had accepted it. So 1.1 would have refused the whole file, and all groups would have stood before a closed door because of one of them. A rule that gets stricter is a change of the format, too. For new names you may do it, for old data not. Noor took it out.

You can see the result in the table above. Versions 1.1 and 1.2 show the same for both files. Version 1.0 and 1.2 do not fit together, and that is fine as long as they never meet. So 1.1 needs its two weeks. How do you know that nobody runs 1.0 any more? Look: count the installations, and let each program write its version into the log.

### Proving it

In a normal test, one version meets its own files. Here, the interesting faults are between versions. So the tests get files that were written by the *old* program. They are copied into the test once, and never touched again:

```c
static void format_1_can_still_be_read(void) {
    put(FORMAT_1); CHECK(file_open());
    CHECK(store_find(3) && strcmp(store_find(3)->name, "chess-club") == 0 && store_find(7) && store_next_id() == 8);
    put("3 2027-07-12 1140 1230 blue a\x01z\n"); CHECK(file_open());     /* 1.0 has accepted this name, so it must stay readable */
}

static void the_first_change_writes_format_2_and_keeps_the_old_file(void) {
    remove("bookings.format1"); put(FORMAT_1); CHECK(file_open() && file_save());
    CHECK(strcmp(get(), "slot 2\nnext 8\n3 2027-07-12 1140 1230 blue chess-club\n7 2027-07-13 540 600 green Lou\n") == 0);
    remove("bookings.txt"); CHECK(file_open() && file_save());      /* no file at all is fine, too, and the old one stays */
    CHECK(rename("bookings.format1", "bookings.txt") == 0 && strcmp(get(), FORMAT_1) == 0);
}

static void format_2_comes_back_as_it_was(void) {
    put(FORMAT_2); CHECK(file_open() && strcmp(store_find(3)->name, "chess club") == 0);
    CHECK(file_save()); CHECK(strcmp(get(), FORMAT_2) == 0);
    CHECK(add() == 213 && store_cancel(213) && file_save() && file_open() && add() == 214);     /* no number is given twice */
}
```

Such fixed examples are called **golden files**. Take one from each version that was ever outside. If a test with a golden file fails, never repair the file. It is on somebody's drive.

The second test lets two versions take turns. Old and new get the same file and random commands, one after the other, and a simple list says what must be there. In the lab, you use such a test. It is good at finding what gets lost on the way. It knows nothing about rare names and broken files, so it does not replace the golden files.

<figure>
<img src="../figures/fig20-6.svg" width="680" alt="Version 1.1 and 1.2 take turns: 1.2 books Lou, 1.1 books Sam, 1.2 cancels Lou, 1.1 lists. The list says: Lou; Lou and Sam; Sam; Sam.">
<figcaption><b>Figure 20.6</b> Two versions take turns with one file. After each command, the file must hold what the simple list holds. Whatever one version writes and the other one loses shows itself here.</figcaption>
</figure>

### Check yourself

1. You have versions 1.0, 1.1, and 1.2 as above. On Monday 1.2 was installed. On Tuesday somebody goes back to 1.0. What do they see, and what helps them?
2. Somebody wants to save two weeks and put steps 1 and 2 into one version, which reads both and writes format 2. When does this go well, and when not?
3. A message between two servers gets a new required field. In which order do you change sender and receiver? And if the field is to be removed later?

<details><summary>Answers</summary>

1. "bookings.txt, line 1: this is not a booking. Nothing is changed." They have to install 1.1 and not 1.0. If they really need 1.0: version 1.2 has kept the last file in format 1 under the name `bookings.format1`. The bookings since Monday are missing in it.
2. It goes well if there is only one program, if it is replaced at one moment, and if you never have to go back. As soon as two programs use the file, the first one converts it, and the other one stands before a closed door.
3. First the receiver, which accepts messages with and without the field. Then the sender. Then the receiver may demand it. For removing it is the other way around: first the receiver stops demanding it, then the sender stops sending it.

</details>

## 20.4 Large data that never rests

### When rewriting takes years

Our file has some thousand lines, and rewriting takes milliseconds. In a large system, one cannot simply convert "at the first change". Stripe, a company for payments, described in 2017 how it moved hundreds of millions of records from one table to another, while customers were paying all the time. They give a small calculation: if one record took one second, one after the other, 100 million would take more than three years [6]. (100,000,000 / 86,400 = 1,157 days.)

So the migration runs in the background, for weeks, while old and new values change all the time. The usual form has four steps:

<figure>
<img src="../figures/fig20-7.svg" width="680" alt="Four steps. One: write both, read old. Two: write both, fill up the new, read old. Three: write both, compare, then read new. Four: write new, read new, the old one is removed.">
<figcaption><b>Figure 20.7</b> Four steps for moving data that is in use. Old and new exist side by side for a while. Until the third step, the old one is the truth. Up to the fourth, one can go back.</figcaption>
</figure>

1. **Write both.** Each change goes to the old place and to the new one. From now on, the new place no longer falls behind.
2. **Fill up.** A program in the background copies everything that existed before, in small portions, so that the customers do not notice it.
3. **Read the new one.** But first compare: for a while, each question is answered from the old place, and also asked at the new one. Each difference is written down. If there has been none for a week, you switch. From then on, the new place is the truth, and the old one is written second, so that you can still go back.
4. **Remove the old one.** Stop writing it, and later delete it.

This is our three steps again. "Write both" is the special thing, and it has a trap: two places cannot be written at the same instant. If the program dies in between, they differ. So one of them must be the truth, and the comparison must run until the end.

### How long is long enough?

The comparison is the most valuable part, and it gives numbers. Assume that one record in a million is copied wrongly, because it has a strange form from the year of the foundation. You compare 1,000 random records and find no difference. What does it tell you? Almost nothing: the chance to meet the bad one is 1 in 1,000. You know the rule from Section 8.3: if *n* trials show no fault, the true rate can still be about 3/*n*. With 1,000 records, up to 3,000 of a million could be wrong (with a certainty of 95%). So compare all of them if you can. A computer has time.

### Check yourself

1. In step 2, the program that fills up copies record 77. At the same moment, a customer changes record 77, and "write both" writes it to both places. How can the new place end up with the old value?
2. A migration handles 200 records per second. There are 100 million. How long does it take, and what do you do if that is too long?

<details><summary>Answers</summary>

1. The filler reads the old value. Then the customer writes the new value to both places. Then the filler writes the old value to the new place. It is the race of Section 19.1. Repair: reading and writing happen under one lock. The rule "write only if there is nothing yet" is not enough: if the customer *deletes* the record in between, the filler brings it back.
2. 500,000 seconds, so 5.8 days. That may be fine. If not: several fillers for different parts, as long as the customers do not feel it.

</details>

## 20.5 Promises to strangers

### What a version number says

Up to now, we knew all programs. A library or an interface in the web is used by people whom you will never meet. All that they see is a number. The most widely used rule for it is **semantic versioning** [7]. A version has three numbers, such as 2.4.1:

<figure>
<img src="../figures/fig20-8.svg" width="680" alt="2.4.1. The first number, major: old uses may break, read the notes and change your code. The second, minor: something new, old uses work. The third, patch: a repair, just take it.">
<figcaption><b>Figure 20.8</b> What the three numbers promise. The question is always the same: must somebody who uses it do anything?</figcaption>
</figure>

- a **patch** repairs something and changes nothing else: 2.4.1 → 2.4.2;
- a **minor** version adds something, and all old uses still work: 2.4.2 → 2.5.0;
- a **major** version may break old uses: 2.5.0 → 3.0.0.

Before 1.0.0, everything may change at any time.

Is the promise kept? This has been counted. Lina Ochoa and others compared 119,879 pairs of versions of Java libraries by program. 83.4% kept the rule. But of the minor and patch versions, which should never break anything, 20.1% did contain a change that can break old uses. It is getting better: 67.7% in 2005, 16.0% in 2018. And most of these changes hit parts that nobody used. Only 7.9% of the users would have to change something if they took the next version [8]. An older study of the same collection had come to a gloomier result, mainly because its data ended in 2011.

<figure>
<img src="../figures/fig20-9.svg" width="680" alt="Share of versions with a change that can break old uses: major 61.8 percent, minor 37.9 percent, patch 14.6 percent.">
<figcaption><b>Figure 20.9</b> Changes that can break old uses, by kind of version. A patch should have none at all. The tool finds only changes of names and types. A function that now does something else does not appear here.</figcaption>
</figure>

**Evidence: medium.** The numbers are large, but they come from one language, and the tool sees only the declarations. So read a version number as what it is: a statement of the author about their intention. Whether it works for *you*, only your own tests can say (Chapter 25).

For `slot` itself, the numbers 1.0, 1.1, and 1.2 are not strict. Was 1.2 a major version? For Ana, it only added something. For the script at the door, it broke something. Compatibility is always a statement about certain users.

### Where the border runs

Nobody can keep everything stable. So decide where the promise ends, and say it. The Linux kernel is a famous example with two answers in one project. The calls that programs use, such as `open` and `read`, are kept stable for decades. Programs from the 1990s still run. The interfaces *inside* the kernel, for drivers, change at any time, and there is even a document that explains why [9]. Whoever has their driver in the kernel gets it changed by whoever changes the interface. Whoever keeps it outside has to run behind.

It is a good pattern: *stable outside, free inside.* The smaller the outside is, the more freedom remains. This is why Chapter 6 made so much of a small header.

### Old versions for ten years

Stripe also publishes an interface for the programs of its customers. A shop that connected its checkout in 2011 does not want to change it each year. In 2017 the company described its way: each change that could break something gets a version named by its date. A customer stays on the version of their first request, until they decide to move. Inside, there is only the newest program. In front of it stands a chain of small translators, and each one turns the answer of one version into that of the one before. In six years there had been almost a hundred of them [10].

<figure>
<img src="../figures/fig20-10.svg" width="680" alt="The program gives the answer in the form of 2017. A translator turns it into the form of 2016, another into the one of 2014, another into the one of 2011. The customer from 2011 gets the form of 2011.">
<figcaption><b>Figure 20.10</b> The program itself knows only the newest form. An answer for an old customer walks back in time, step by step. The rule "one step at a time" makes each translator small.</figcaption>
</figure>

This is a lot of work, and it is part of the price of having customers. For a program with two users, one mail is the better solution.

### Taking something away

And how do you end something? In a way that nobody is surprised:

1. **Announce it** with a date, and name the new way. This is called **deprecation**: it still works, but it should no longer be used.
2. **Measure who still uses it.** Let the program count each use of the old way, with the version of the caller. Without this number, step 4 is a bet.
3. **Remind** those who are left, personally if possible.
4. **Remove it** when the number is zero, or when you have decided what the rest is worth to you.

Most teams do the first one and forget the others. Then the old way stays for ever, and each change must consider it. Sam's script gets a better answer, by the way. Noor gives `slot list` a promise about its output, and the script now asks the program and no longer the file. The file has one owner again.

### Check yourself

1. A function `find(name)` returned `NULL` if there is nothing. Now it returns an empty record. All types are the same. Which of the three numbers must go up?
2. Your library has version 0.9. Somebody complains that 0.10 has broken their program. Are they right?
3. The old path `/book` of `slotd` still gets 3 requests a week. How do you find out from whom, and what could be the reason?

<details><summary>Answers</summary>

1. The first one, major. Old callers that ask `if (r == NULL)` no longer notice that nothing was found. A tool that compares declarations sees nothing.
2. By the rules, no: before 1.0.0, everything may change. As a human being, perhaps yes. If many people already use it seriously, it is time for 1.0.0.
3. Write the address and the kind of browser into the log for some weeks. Possible reasons: a saved bookmark, a page that has been open for a month, or a script of one of the groups.

</details>

### What a machine may do here

Agents are good at the tiring part. "Find all places that read `bookings.txt`, also in scripts and documentation" is an excellent task, since you can check each hit. The same is true for "write a test that lets these two versions take turns", and for the conversion of a hundred calls from the old form to the new one.

They are weak at what is not in the repository. An agent does not see the tablet at the door, the backup from March, or the version that still runs on Ana's desk. If you ask for "a new format with spaces in names", you will probably get one version that reads the old form and writes the new one. All tests are green, and there is no way back. So give it the steps, one at a time, as single tasks, with the table of Figure 20.5 as the acceptance check: "1.1 and 1.0 must be able to take turns with the same file".

And do not let it touch the golden files. A failing test with an old file has two easy repairs, and one of them is to change the file.

### Limits

We changed a file with a few thousand lines and one owner. Our format 2 has a weakness of its own: if the file is cut off exactly at the end of a line, nobody notices that bookings are missing. In the lab, the last line is `end` for this reason. Databases have their own tools for this, which number each change of the tables and carry it out once. The rules stay the same. We also decided that everything unknown is refused. That is right for two programs of our own, and it would be wrong for a format that a hundred companies use.

One thing is not solved. If Sam presses "book" and the answer gets lost on the way, a second press is a second booking. The numbers of this chapter do not help, because Sam has never seen one. Chapter 23 shows the problem in full, and Chapter 27 solves it.

## Summary

- Before you change an interface or a format, find out who uses it. There is always one more.
- Backward compatible: new programs read old data. Forward compatible: old programs survive new data. For going back, you need both.
- Never give an old name a new meaning.
- Put a version number into each format on the first day, and say what is to be done with unknown things.
- First everybody must be able to read the new form, then somebody may write it, then the old one goes. Until this last step, you can go back.
- Keep files from old versions as tests, and let old and new versions take turns.
- A version number is a statement about an intention. In a fifth of the small updates of Java libraries, it did not hold.
- Keep a small outside stable, and change the inside freely. Remove old things by counting their users.

## Lab 20. Two formats, three releases

The program of a tool shed must get a new file format, while the old release still runs on another computer. It takes about 100 minutes. Download [lab-20.zip](https://leorium.com/software-engineering/downloads/lab-20.zip) and run `sh run.sh`. 1 of 15 checks passes before you start.

1. **`load`** (35 minutes): read both formats, and refuse everything that is neither, without changing it.
2. **`save` for release B** (25 minutes): it keeps the format that it has found, and also the lines that it does not understand.
3. **`save` for release C** (25 minutes): it converts at the first change and keeps a way back.
4. **`together.txt`** (15 minutes): which releases may run at the same time, and in which order do you install them? The script lets them take turns.

<details><summary>Hints</summary>

- Begin with format 1 alone, until the first check is green.
- A line of format 2 is right if you would write it in exactly the same way.
- What must be true at the end of a file in format 2, and what may not come after it?
- If "take turns" fails, the script says after which command. Play this command by hand with both programs.

</details>

## Quiz 20

1. Backward or forward compatible? (a) The new word processor opens letters from 2019. (b) A letter from the new word processor opens in the one of 2019, without the new kind of table. (c) A server understands the forms of yesterday's page.
2. A program stores a color as `1` = red, `2` = green. Red is no longer needed. The new version uses `1` for blue. What happens, and what is right instead?
3. Format 1 had no version number. How does version 1.1 know which format it reads? Under which condition is this safe?
4. You go from 1.0 to 1.1 to 1.2 as in this chapter. Fill in: which pairs may use the same file at the same time? What does version 1.1 write if it finds no file?
5. **Find the flaw.** "Our new version reads the old and the new format, and writes the new one. So we can install it on the ten servers one after the other."
6. A migration compares 500 random records of 2 million and finds no difference. How many wrong ones could there still be?
7. Which number goes up, starting from 3.7.2? (a) A crash with empty input is repaired. (b) A new function is added. (c) A function that nobody seems to use is removed.
8. In the study about Java, 20.1% of minor and patch versions contained a change that can break something, but only 7.9% of the users would have a problem after an update. How can both be true?
9. "Be liberal in what you accept." Give one example in which it helps, and one in which it does harm.
10. A golden file from version 0.4 makes a test fail since yesterday. A colleague says: "Nobody uses 0.4 any more, I will update the file." What do you answer?
11. **For an agent.** Write the task for step 1 of this chapter (version 1.1) in at most five sentences, with a check that a machine can run.
12. Ana wants to rename the rooms: "blue" is now "Klee". Old bookings, bookmarks, and mails contain "blue". Plan it in steps.

<details><summary>Answers</summary>

1. (a) Backward. (b) Forward. (c) Backward: the new server understands old messages.

2. All old data with red things becomes blue, without a message. Take `3` for blue, and never give `1` out again.

3. It looks at the first line. If it begins with `slot`, there is a version number. This is safe because a line of format 1 always begins with a number.

4. 1.0 and 1.1, and 1.1 and 1.2, but not 1.0 and 1.2. Without a file, 1.1 writes format 1, so that 1.0 could still read it.

5. As soon as the first server writes the new format, the nine others cannot read it. First install a version everywhere that reads both and writes the old one.

6. About 3/500 = 0.6% of 2 million, so up to 12,000 (with a certainty of 95%).

7. (a) 3.7.3. (b) 3.8.0. (c) 4.0.0. "Seems" is not enough. You cannot see all users.

8. Most changes hit parts that hardly anybody calls. The first number counts versions, the second one users.

9. It helps, for example, if a phone sends times as "19:00" and "7 pm", and both are clear. It does harm if a wrong date such as February 30 is quietly turned into March 2. The sender never learns of it.

10. "The file shows what 0.4 wrote. If we no longer support it, let us remove the *reading* on purpose, with a decision, and look whether backups from that time exist. But let us first find out what has changed yesterday, because nobody wanted to change the reading."

11. For example: "Version 1.1 reads `bookings.txt` in format 1 and format 2 (see `FORMAT.md`). It writes the format that it has read, and format 1 if there is no file. Everything else is refused with the number of the line, and the file stays as it is. Do not change the output of any command. Done when `make test` passes and the program of version 1.0 and the new one can take turns with the same file for 200 random commands."

12. For example: (1) The program knows both names for the same room and shows the old one. (2) It shows "Klee (blue)", and new bookings are kept under a number for the room that never changes. Old ones are converted. (3) After some months it shows only "Klee", but still understands "blue" in links. (4) When the log shows no more "blue", it is removed. The lesson: names for people change, so keep something under them that does not.

If you missed question 1, 2, or 12, reread Section 20.1. For questions 3 and 9, reread Section 20.2, for questions 4, 5, 10, and 11, Section 20.3, for question 6, Section 20.4, and for questions 7 and 8, Section 20.5.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| backward compatible | 向後相容 | expand and contract | 擴充與收縮（平行變更） |
| forward compatible | 向前相容 | migration | 資料遷移 |
| version number | 版本號 | semantic versioning | 語意化版本 |
| robustness principle | 穩健性原則 | breaking change | 破壞性變更 |
| golden file | 黃金檔案（基準檔） | deprecation | 棄用 |

## References

1. Google, ["Language Guide (proto 3)"](https://protobuf.dev/programming-guides/proto3/), Protocol Buffers documentation, sections on field numbers and unknown fields, read in December 2026.
2. R. Braden (editor), ["RFC 1122: Requirements for Internet Hosts"](https://www.rfc-editor.org/rfc/rfc1122), IETF, October 1989, Section 1.2.2.
3. M. Thomson and D. Schinazi, ["RFC 9413: Maintaining Robust Protocols"](https://www.rfc-editor.org/rfc/rfc9413), Internet Architecture Board, June 2023.
4. W3C, ["Portable Network Graphics (PNG) Specification"](https://www.w3.org/TR/png/), section on chunk naming conventions.
5. D. Sato, ["Parallel Change"](https://martinfowler.com/bliki/ParallelChange.html), May 2014.
6. J. Xu, ["Online migrations at scale"](https://stripe.com/blog/online-migrations), Stripe, February 2, 2017.
7. T. Preston-Werner, ["Semantic Versioning 2.0.0"](https://semver.org/), read in December 2026.
8. L. Ochoa, T. Degueule, J.-R. Falleri, and J. Vinju, ["Breaking Bad? Semantic Versioning and Impact of Breaking Changes in Maven Central"](https://arxiv.org/abs/2110.07889), Empirical Software Engineering, 2022. A repetition of a study by Raemaekers and others.
9. G. Kroah-Hartman, ["The Linux Kernel Driver Interface"](https://www.kernel.org/doc/html/latest/process/stable-api-nonsense.html), Linux kernel documentation, read in December 2026.
10. B. Leach, ["APIs as infrastructure: future-proofing Stripe with versioning"](https://stripe.com/blog/api-versioning), Stripe, 2017.
