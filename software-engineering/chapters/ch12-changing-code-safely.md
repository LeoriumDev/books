# Chapter 12. Changing code safely

The sports hall in the next town rents its rooms, too, and Tomas helps there in the evenings. What a group pays is calculated by a function that a former member wrote years ago:

```c
/* What a group pays for a room, in euros. Or -1 if there is no such room. */
int fee(int room, int minutes, int weekend, int member) {
    int f = 0, h = minutes / 60;
    if (minutes % 60 > 0) h = h + 1;
    if (room == 1) {
        if (weekend) { f = h * 15; if (h > 4) f = f - 10; if (member) f = f / 2; }
        else { f = h * 10; if (h > 4) { f = f - 10; } if (member) { f = f / 2; } }
    } else if (room == 2) {
        if (weekend) { f = h * 25; if (h >= 4) f = f - 10; if (member) f = f / 2; }
        else { f = h * 20; if (h > 4) f = f - 10; if (member) f = f / 2; }
    } else { return -1; }
    if (member && f < 10) f = 10;
    return f;
}

```

It is not pretty. The same lines stand there four times, and one letter `h` hides an hour. Tomas cleans it up one evening: a table with four prices, and the discount in one place. The new function is short, and it looks right.

Two weeks later, a dance group writes: "Four hours on Saturday always cost us 90 euros. Why is it 100 now?"

Look at the four lines again. Three of them say `h > 4`, and one says `h >= 4`. Perhaps that was a mistake of the former member. Perhaps it was a promise to the dance group. Tomas did not decide this. He did not even see it.

By the end of this chapter you should be able to:

- say what a change of the form must leave as it is, and what it may change;
- nail down the behavior of code that has no tests and no description;
- change ugly code in small steps that are checked one by one;
- prepare a feature so that it becomes easy, and keep the two kinds of change apart;
- replace a part that many others use, without a day on which nothing works.

You need testing (Chapters 7 and 8), Git (Chapter 10), and what you know about interfaces (Chapter 6).

## 12.1 Two kinds of change

### Form and behavior

To change the inside of a program so that it is easier to understand and to change, while everything that one can observe from outside stays the same, is called **refactoring** [1]. William Opdyke examined it in his doctoral thesis in 1992, and Martin Fowler's book of 1999 made the word common. In everyday talk, people use it for any larger rebuilding. We keep the strict meaning, since only the strict one can be checked.

So there are two kinds of change:

| | a feature or a repair | a refactoring |
|---|---|---|
| goal | the program does something else | the program does the same |
| the tests | get new cases, and some old ones may change | stay as they are, and stay green |
| how you know that you are done | the new cases pass | nobody can see a difference, except those who read the code |
| the reviewer asks | is the new behavior right? | is the behavior really the same? |

What Tomas did was meant to be a refactoring. It was a refactoring *and* a change of the price, and nobody knew about the second part.

<figure>
<img src="../figures/fig12-1.svg" width="680" alt="Room 2 on a weekend. Hours 1 to 8. Old program: 25, 50, 75, 90, 115, 140, 165, 190. After the cleanup: 25, 50, 75, 100, 115, 140, 165, 190. They differ at 4 hours: 90 and 100.">
<figcaption><b>Figure 12.1</b> Room 2 on a weekend, before and after the cleanup. Seven of eight prices are the same. If Tomas tries 1, 2, and 6 hours, he sees nothing.</figcaption>
</figure>

### What can be observed?

More than you think. Hyrum Wright, who changed common code at Google for years, noticed that with enough users, everything that your code does will be used by somebody, whatever you have promised [2]. This is known as **Hyrum's law**. Someone reads the text of your error message in a script. Someone relies on the order of a list that was never said to be sorted.

So "the same" needs a border, and you must draw it before you begin. For a function in the middle of a program: the result, the changes to data, and the files. For a program: also the output, the exit code, and the messages, since scripts read them. Time and memory belong to it only if somebody needs them. What lies inside the border must stay. What lies outside is your freedom.

### Even the best stumble

Chapter 11 showed a real case. In May 2025, a developer of curl moved a block of code from a long function into a new one of its own, `retrycheck`. The message said "Simplifies". Inside the long function, the error of the transfer had lain in the variable `result`, and the block had simply not touched it.

<figure>
<img src="../figures/fig12-2.svg" width="680" alt="Before: the result 7 of the transfer goes through the block about retries, which has no reason to try again, and stays 7 to the end. After: the function retrycheck gets 7 and returns CURLE_OK, which is 0. The caller stores this 0 as the result, so the program ends with 0.">
<figcaption><b>Figure 12.2</b> The moved lines are nearly the same letters as before. What was lost is the thing that stood <em>nowhere</em> in them: the error stays as it is. The new function had to return something, and it returned "no error".</figcaption>
</figure>

All existing tests had passed, because none of them looked at the exit code in this case. The first repair, a few weeks later, returned `result` at the end of the function. But the function had a second exit, for a server that asks for a very long wait, and there it still said "no error". Nobody noticed until a user wrote again. That repair is from November 2026, a year and a half after the cleanup [13].

Both mistakes, the 100 euros and the lost error, have the same shape: a small, silent fact in the old code that the author of the change did not notice. The rest of this chapter is about a way of working that makes such facts loud.

### Check yourself

1. Is it a refactoring? (a) A function gets a better name. (b) A list is printed faster, the output is the same. (c) An error message gets clearer words. (d) A division by zero no longer crashes.
2. Why can the compiler not warn about the 90 and the 100?

<details><summary>Answers</summary>

1. (a) yes, if all callers are changed as well. For a library, no: the programs of others no longer compile. (b) Usually it is called an optimization. The rules for safety are the same. (c) no: somebody sees it, and a script may read it. (d) no, it is a repair, although a welcome one.
2. Both programs are right as C. That the four prices follow one rule and one exception is a fact about the sports hall. It stands in no type and in no comment.

</details>

## 12.2 Nail it down first

### Ask the old program

You want tests before you change something. But what is the expected value, if there is no description and nobody to ask? Chapter 7 took it from the specification. Here, we take it from the old program itself. Whatever it does today is "right", for now. Michael Feathers called such tests **characterization tests** in his book of 2004: they do not say what the code *should* do, but describe what it *does*.

For `fee`, this is very cheap. Three rooms (one of them does not exist), 48 half hours, weekend or not, member or not: 3 · 48 · 2 · 2 = 576 inputs. We need no clever choice. A program with four loops prints all of them, once with the old function and once with the new one, and `diff` compares:

```text
$ sh same.sh clean.c
219,220c219,220
< room 2,  210 min, weekend 1, member 0: 90
< room 2,  210 min, weekend 1, member 1: 45
---
> room 2,  210 min, weekend 1, member 0: 100
> room 2,  210 min, weekend 1, member 1: 50
223,224c223,224
< room 2,  240 min, weekend 1, member 0: 90
< room 2,  240 min, weekend 1, member 1: 45
---
> room 2,  240 min, weekend 1, member 0: 100
> room 2,  240 min, weekend 1, member 1: 50

```

Two evenings of discussion, saved by four loops. The lines `<` are the old prices, the lines `>` the new ones.

### When there are too many inputs

Usually you cannot try everything. Then do this:

1. **Run it and write down what comes out**, for a few normal inputs. Do not calculate the expected value yourself. Put in something wrong, such as 0, let the test fail, and copy the true value from the message.
2. **Read the code for borders.** Each `if` splits the inputs into two groups. Take a value on each side, and the border itself: for `h > 4`, take 4 and 5 hours.
3. **See which lines were never reached**, with the tool for coverage from Chapter 7. For each one, find an input that gets there.
4. **Ask whether the tests would notice.** Break the code on purpose in one place, such as `>` to `>=`, and see whether a test fails. These are the mutants of Chapter 8. Coverage alone does not find the exception of the dance group: a test with 6 hours reaches the line as well.

<figure>
<img src="../figures/fig12-3.svg" width="680" alt="Hours 1 to 8. The old program gives the discount from 4 hours on, the changed one from 5 on. Tests with 2 and 6 hours give the same in both. A test with 4 hours differs.">
<figcaption><b>Figure 12.3</b> Room 2 on a weekend: from how many hours on is there a discount? Tests with 2 and 6 hours reach every line and see no difference between the two programs. Only the border itself shows it.</figcaption>
</figure>

Keep the old function in the project for a while, and you have an oracle for free: draw 100,000 random inputs and compare old and new (Sections 8.2 and 8.3). For a program that produces files or long texts, save the whole output of the old version and compare it with that of the new one. This is called a **golden master** or snapshot test. It is quickly made and has a price: it breaks with each wanted change of the output, and people get used to saying "accept" without looking.

### When the code does not let you in

A function that reads the clock or writes to a real printer cannot be tested like this. Feathers' word for the way out is **seam**: a place at which you can change what the program does, without editing the code there [3]. In C, four are common, from cheap to expensive:

- a file or an address that comes from outside. The tests of `slot` run in a folder of their own, and so they never touch Ana's bookings;
- the linker: compile the test with another file `clock.c` that has the same functions and always says 9:00;
- the preprocessor: `-Dtime=fake_time`;
- a function pointer as a parameter (Chapter 18).

<figure>
<img src="../figures/fig12-4.svg" width="680" alt="report.c calls now. In the program it is linked with clock.c and gets the real time, 9:47 and later 9:48. In the test it is linked with fake_clock.c and always gets 9:00.">
<figcaption><b>Figure 12.4</b> A seam at the linker. The file <code>report.c</code> is not touched. Which <code>now()</code> it calls is decided by the list of files on the command line. The test always has the same time, so its output is always the same.</figcaption>
</figure>

The first three need no change in the code that has no tests yet. That is why they are good for the beginning.

### What if it is wrong?

While you nail things down, you find strange things. Is `h >= 4` for room 2 on a weekend a mistake? You do not know. Three answers are honest:

- **Keep it and make it visible.** The new code says in one line what was hidden before. Now somebody can ask about it.
- **Ask** the person who knows the rule. The caretaker says: "Oh. We once promised that to the dancers."
- **Repair it separately**: another commit, with its own message and its own test, *after* the refactoring or before it.

What you should not do is to repair it in passing. If something goes wrong afterwards, nobody can tell whether the cleanup was wrong or the repair.

### Check yourself

1. In our 576 inputs, `minutes` runs from 30 to 1,440. The last form of `fee` in the next section calculates the hours with `(minutes + 59) / 60`. For which kind of input do the old and the new function still differ?
2. Someone writes characterization tests with a coverage of 100%, all green. Then they change `h > 4` to `h > 5` in the first line, and all stay green. What was missing?

<details><summary>Answers</summary>

1. For −60 minutes and less. With −90, the old one calculates −90 / 60 = −1 hours, the new one (−90 + 59) / 60 = 0. (Also near the largest `int`, where `minutes + 59` no longer fits.) If the callers can never pass this (Section 5.2: "Expects"), it does not matter. But one must say so, and not just be lucky. "No difference" was only proved for what was tried.
2. An input at the border, 5 hours for room 1 on a weekend. The line was reached, for example with 8 hours, but no value lay where the two versions differ.

</details>

## 12.3 Small steps

### Five steps for one function

Now Tomas starts again, from the old function. The rule is simple: **change one thing, compare all, commit.** If the comparison fails, do not search. Go back to the last good state with `git restore` and take a smaller step.

**Step 1.** Each of the four lines ends with "a member pays half". What is the same at the end of all branches can go behind them. **Step 2.** The unknown room leaves at the beginning. **Step 3.** Now each line has a price and a discount. The discounts are not all the same, and in this step one *must* see it, because one line has to take the place of four:

```c
/* What a group pays for a room, in euros. Or -1 if there is no such room. */
int fee(int room, int minutes, int weekend, int member) {
    if (room != 1 && room != 2) return -1;
    int f = 0, h = minutes / 60;
    if (minutes % 60 > 0) h = h + 1;
    if (room == 1) {
        if (weekend) { f = h * 15; }
        else { f = h * 10; }
    } else {
        if (weekend) { f = h * 25; }
        else { f = h * 20; }
    }
    int is_long = room == 2 && weekend ? h >= 4 : h > 4;
    if (is_long) f = f - 10;
    if (member) f = f / 2;
    if (member && f < 10) f = 10;
    return f;
}

```

There it is, `is_long`, with the exception in the open. The evening before, the exception had drowned in the rebuilding of everything at once. **Step 4** puts the four prices into a table. **Step 5** gives good names, and drops what is no longer needed:

```c
/* What a group pays for a room, in euros. Or -1 if there is no such room. */
int fee(int room, int minutes, int weekend, int member) {
    if (room != 1 && room != 2) return -1;
    static const int price[3][2] = {{0, 0}, {10, 15}, {20, 25}};        /* an hour in room 1 or 2, on a weekday and on a weekend */
    int hours = (minutes + 59) / 60;                                    /* a part of an hour counts as a full one */
    int euros = hours * price[room][weekend != 0];
    int is_long = room == 2 && weekend ? hours >= 4 : hours > 4;
    if (is_long) euros -= 10;
    if (member) euros = euros / 2 < 10 ? 10 : euros / 2;
    return euros;
}

```

After each step, the comparison says: `576 inputs, no difference`.

<figure>
<img src="../figures/fig12-5.svg" width="680" alt="Changed lines in each of five steps: 9, 5, 10, 11, 14, with a check after each. All at once: 19 changed lines and one check.">
<figcaption><b>Figure 12.5</b> The same way, in five steps and in one. The steps change 49 lines altogether, and the jump only 19. But when a check fails after a step, the mistake lies in at most 14 lines, and the last good state is minutes away.</figcaption>
</figure>

### Why small steps are faster

It looks slower: 49 changed lines instead of 19, five checks instead of one. A small calculation shows the other side. Say that you make a mistake once in 50 changed lines, and that you notice it at the next check. In a step of 10 lines, you undo it and lose three minutes. In a jump of 500 lines, there are about ten mistakes in it at the same time, they hide each other, and undoing means to lose the day. So you search instead of undoing, and searching is what takes the time (Chapter 9).

The numbers are invented, but the direction holds as long as two conditions are true: a check takes seconds, and going back is free. If your tests take an hour, small steps are torture. Then the first job is to make a fast check for the part that you want to change.

Two more advantages come with it. You can stop after every step, because the program always works. And each step is so small that it can have a *name*. Fowler's book is a catalog of such named steps, with a recipe for each: "Extract Function", "Inline Variable", "Move Function". Modern editors do the simple ones for you. A rename by a tool that understands the language is safer than one by search and replace, since it knows the difference between two variables with the same name. It does not know about names in texts, scripts, and `#ifdef` parts that are not compiled here (Section 11.6).

### Check yourself

1. After step 3 the comparison shows a difference, and you are sure that you will find the mistake in a minute. What do you do?
2. Why did step 1 come before step 3, and not the other way round?

<details><summary>Answers</summary>

1. Take the minute, but look at the clock. After it, undo. "In a minute" is what everybody says at the beginning of a lost afternoon. The step costs only its few lines again, and the second time you know where the difficulty lies.
2. In the old lines, the discount stands *before* the halving: (75 − 10) / 2 is not 75 / 2 − 10. Only when the halving stands behind the branches is there room for the discount between them. The order of steps is often found backwards: what must be gone so that the next step becomes easy?

</details>

## 12.4 Make the change easy first

### Ana wants to move a booking

A group is ill and wants to come on Wednesday instead of Monday. Up to now, Ana cancels the booking and makes a new one. The number changes, and if somebody is faster, both times are lost. She would like to type `slot move 5 2027-05-26 10 12`.

Tomas looks at the code (Chapter 11) and sees that three things are in the way:

- reading a day and two times is buried in the function for a new booking;
- reading a booking number is buried in `cancel`;
- `taken` says whether a room is occupied. If a booking moves from 9–11 to 10–12, it is in its own way.

He could copy what he needs. Instead, he first changes the form, and `slot` does exactly the same as before. Then he adds the feature, and it is short. Kent Beck put this order into one sentence: "make the change easy (warning: this may be hard), then make the easy change" [12]. The two belong into two commits:

<figure>
<img src="../figures/fig12-6.svg" width="680" alt="Version 0.6.1, refactor: 41 lines added, 22 removed, no old test changed. Version 0.7, feature: 38 lines added, 3 removed, seven new tests.">
<figcaption><b>Figure 12.6</b> Lines added and removed in the C code of the two commits. The first one moves things and is checked by "nothing has changed". The second one only adds. A reviewer can read each with one question in mind.</figcaption>
</figure>

After the preparation, the feature reads like the wish:

```c
/* The same room for the same group, at another time: a is NUMBER DAY FROM TO. */
static int move(char **a) {
    int id = read_number(a[0]);
    if (id < 0) return 1;
    const struct booking *old = store_find(id);
    if (!old) { printf("no booking has the number %d\n", id); return 1; }
    struct booking b = *old;
    if (!read_when(a + 1, &b)) return 1;
    if (!store_move(&b)) { printf("sorry, %s is taken\n", b.room); return 1; }
    if (keep() != 0) return 1;
    printf("moved: number %d\n", id);
    return 0;
}
```

### The trap in the preparation

The first commit was not as harmless as it looks. So that a moved booking is not in its own way, `taken` should now skip the booking with the same number. One more condition: `all[i].id != b->id`. Tomas adds it, and all 108 checks and the 2,500 random cases pass.

Then he reads the comments at the function's callers. `store_add` calls `taken`, too, with a *new* booking. What is its number? The header says: "The id does not matter." So a caller may leave anything in it. If it happens to be the number of an existing booking, then exactly this one is skipped now, and the same room is booked twice:

```text
tests/store_test.c:34: not true: store_add(&b) == STORE_TAKEN
store: 43 checks, 1 failed

```

All the old tests always came with a 0 in the number, which no booking has. They could not see it. Tomas writes the missing test first, sees it fail as above, and then lets `store_add` give the number *before* it asks `taken`.

The lesson is not "be careful". It is a question that you can ask each time: **who else calls the function that I am changing, and what may they pass?** `git grep taken` takes two seconds. The other half of the answer is in the contract (Chapter 5), and not in what the callers happen to do today.

### What studies say

Does refactoring cause faults? In 2012, researchers looked at about 13,000 refactorings in three Java projects, and then at repairs in the same places [4]. About 15% of the classes that had been changed in this way were later part of a repair. For most kinds, the risk was moderate. For those that move something within a hierarchy of classes, it was clearly higher.

A newer study followed 27,450 refactorings in 12 projects [5]. On the whole, code that was refactored had fewer faults later than other code. The kinds with the highest risk were not the same as in 2012.

And what about refactoring that is mixed with a feature or a repair in the same commit? The authors call it *floss* refactoring, like cleaning your teeth a little every day. Their summary says that it is often followed by faults. How soon? That depends on which of their numbers you take. In the middle, a fault came after 16.5 further changes, and after 20 if the refactoring was pure. The slowest cases were the other way around: 271 changes against 61. So this study does not settle it.

**Evidence: disputed.** So nobody should tell you that studies have proved the rule "never mix". The reason for two commits is a simpler one, and you can check it yourself. A mixed commit can be tested neither by "nothing has changed" nor by "only this has changed", and whoever reads it must hold two questions in mind for each line.

### Check yourself

1. Your boss says: "We have no time for refactoring, we need the feature." What do you offer?
2. How do you find out whether a commit "refactor: ..." contains a hidden change of behavior? Name two ways.

<details><summary>Answers</summary>

1. No separate week with the title "refactoring". Prepare only the place where the feature goes, as part of its work, and in commits of its own. If the preparation is larger than the feature would be with a copy, say so with numbers, and decide together (Chapter 36).
2. Look whether tests were changed in it: in a pure refactoring, old expected values stay. Build the version before and after it and compare them on many inputs. Besides, read it with the question "what did the old lines do that stands nowhere in the new ones?"

</details>

## 12.5 When many others depend on it

### Never a day on which nothing works

`fee` has one caller, who sits in the same room. What if a function has 400 callers in 30 programs, or the old part is a whole system? One big commit that changes everything at once is long, nobody can review it, and while you write it, the others go on working. Every day brings new conflicts (Section 10.3).

The way out is always the same figure in three movements. **Add** the new beside the old. **Move** the users one after the other. **Remove** the old when nobody uses it any more. It is called *expand and contract*, or *parallel change*.

<figure>
<img src="../figures/fig12-7.svg" width="680" alt="Four stages. 1: only the old function, four callers use it. 2: the new function exists, too, and the old one calls it. 3: the callers move one after the other. 4: nobody uses the old one, and it is deleted. The program works at the end of each stage.">
<figcaption><b>Figure 12.7</b> Four callers move from an old function to a new one. The arrows never point to something that is not there. Whoever stops in the middle has a working program, but two ways to do the same thing.</figcaption>
</figure>

For example: `read_time(text)` returns −1 for an error, and you want `bool read_time2(text, &minutes)`. In the first commit, the new function comes, and the old one becomes three lines that call it. So there is only one place with the real work from the first day. Then you change caller by caller, one commit for each part of the program. At the end, delete the old one, and the compiler tells you whom you have forgotten.

The same figure exists in all sizes:

- **Inside one program: branch by abstraction** [6]. You want to exchange the way in which bookings are saved. First put all accesses behind one interface (for `slot`, this is `store.h`). Then write the second version behind it, switch over with a setting, and delete the first one. In spite of the name, it needs no branch in Git. That is its purpose: the work happens on `main`, in small pieces.
- **A whole system: the strangler fig** [7]. Fowler took the name in 2004 from a plant that grows around an old tree until it stands alone. New functions are built beside the old system, and a layer in front of both decides for each request who answers. The old one shrinks until it can be switched off.
- **A file or a database:** first write both forms and read the old one, then convert what is there, then read the new one, then stop writing the old one (Chapter 20).

The danger of all three is the last movement. The new part works, and the old one stays for years. Then every newcomer has to learn both. Write down at the beginning who removes it.

### Half a million places

At Google, nearly all code lies in one repository. When C++ got a better type for the owner of an object, `std::unique_ptr`, more than 500,000 places still used Google's own older one. A few engineers moved all of them within some months, at the peak with more than 700 independent changes a day [8]. A program makes the change, a second one cuts it into small pieces that can be tested, reviewed, and undone separately, and the pieces go to those who own the code. The team that wants the new thing does the moving, and not the many teams that use the old one. Otherwise it never ends.

**Evidence: weak.** It is the report of one company about itself, in a book by those who built the tools. But it shows that large changes and small steps are not opposites.

### Starting anew?

Why not simply write the old system again, clean and modern? Because the old code contains years of `h >= 4`: exceptions for real people that stand in no document. A rewrite loses them all at once, and you notice it on the day of the change, from all users at the same time. Meanwhile, the old system goes on changing, and the new one must catch up. A rewrite may still be right, if the program is small, if its behavior is well described by tests, or if the ground is breaking away, such as a language that nobody supports. Then do it piece by piece as well.

### Check yourself

1. You add a parameter to a function with 400 callers. How do the three movements look?
2. In which movement of the change can you still give up without a repair?

<details><summary>Answers</summary>

1. Add: a new function with the additional parameter. The old one calls it with the value that means "as before". Move: the callers in groups. Remove: the old function, and if you like, a last mechanical commit that gives the new one the old name.
2. In the first two. After "add", the new one can simply be deleted. During "move", each caller can go back alone, since the old one is still there. After "remove", it is work. That is why some time passes before the last one.

</details>

## 12.6 Compare in real use

Your tests contain what you thought of. Real users do the rest. In the years before 2016, GitHub had to replace the code that decides who may read and write which repository. A mistake there would show private code to strangers or lock people out. Tests alone were not enough for them. So they let both versions run in real use, side by side, and published the tool for it, **Scientist**, in 2016 [9].

<figure>
<img src="../figures/fig12-8.svg" width="680" alt="A real request goes to the old code and, as a copy, to the new code. The user gets the old answer. Both answers are compared, and differences are written down.">
<figcaption><b>Figure 12.8</b> Both versions get the same request. The user always gets the old answer. Only when the list of differences has been empty for long enough do the two change places.</figcaption>
</figure>

Each difference has one of three meanings: the new code is wrong, the *old* code is wrong and nobody had noticed, or the comparison is unfair, for example because the data changed between the two calls. All three are worth knowing.

The tool also catches an error of the new code, so that the user does not notice it. In Ruby, this is easy. In C, a crash or an endless loop of the new function would take the old one with it. There, let the new code run in a process of its own, with a copy of the request and a time limit.

The method has clear borders:

- The new code must **not change anything**. If both versions send an e-mail, the user gets two. So it suits questions ("may this person read this?") and calculations, but not actions. For actions, let the new code only write down what it *would* do, and compare that.
- It **costs** the time and the computing power of a second answer. Usually one takes only a part of the requests, such as 1 in 100.
- Rare cases take **time**. If something happens once in 10,000 requests, and you compare 1 in 100 of 50,000 requests a day, you compare 500 a day and see it on average every 20 days.

For our `fee`, one could have put the old and the new function side by side for a month. Loops over 576 inputs are cheaper. But the 576 were possible only because there are so few.

### Check yourself

1. You want to replace the function that sorts search results. Why is a comparison of the lists too strict, and what could you compare?
2. In the example with 1 in 10,000: which part of the requests must you compare to see the case once a day on average?

<details><summary>Answers</summary>

1. Results with the same score may come in any order, and both are right. Compare the scores in their order, or the set of the first ten. But remember Hyrum's law: somebody may have got used to the order.
2. 50,000 a day contain 5 such cases on average. So one in five, 20%.

</details>

## 12.7 With a machine, and without illusions

### What a machine may do here

Changes of form look like ideal work for a coding agent: much typing, no new idea, and a check that says yes or no. How far does it go? A test collection of 2026 took 100 large refactorings that people had really done in open projects and gave them to several agents [10].

<figure>
<img src="../figures/fig12-9.svg" width="680" alt="A task in full detail: up to 70 percent agree with the people. Only the hint where to look: below 8 percent.">
<figcaption><b>Figure 12.9</b> How well the best agent matched the refactoring that the developers of the project had done. If the tests failed, a task counted as 0. With an exact task, it reached 70%. With only a hint where to look, it seldom chose the same improvement.</figcaption>
</figure>

**Evidence: medium.** The first bar is the best of several agents. The next three reached only 30% to 34%, and even the best one left a test failing or a result that could not be tested in 24 of 100 exact tasks. The second bar is harder to read, since another choice than that of the developers need not be a worse one. Still, it fits what this chapter says. *What* should become better, and what must stay, is your part. The steps can be given away:

- Let it write the characterization tests first, in a commit of their own, and look at the strange ones yourself.
- Tell it: only the form, no old expected value may change, one named step for each commit.
- Do not trust the sentence "the behavior is unchanged". Run the comparison yourself, with the old function as the judge. Break something on purpose to see that it would notice.
- Forbid improvements in passing. In a large collection of commits by agents, 26% said that they were refactorings [11]. How many of them were pure, a title does not tell.

### Limits

**Not all code deserves it.** Ugly code that works and that nobody touches costs nothing. Clean up where you will work anyway. A camper's rule fits: leave the place a little better than you found it.

**A better form is an opinion until somebody uses it.** For `slot`, the preparation was useful, because the feature became short. "It might be needed one day" is the reason for many layers that never were.

**The check is only as good as its border.** Our 576 comparisons say nothing about time, about memory, or about negative minutes. For programs with several threads, the same input can give different outputs, and comparing becomes hard.

## Summary

- A refactoring changes the form and leaves the behavior as it is. Say first what belongs to the behavior: output, exit code, and messages often do.
- Without a description, the old program is the truth for the moment. Try all inputs if there are few. If not, take the borders of each `if`, and check with mutants that your tests would notice.
- Keep strange behavior, make it visible, and ask. Repair it in a commit of its own.
- One step, one check, one commit. If the check fails, go back and do not search.
- Make the change easy first, then make the easy change. Ask who else calls what you change, and what they may pass.
- If many depend on it: add, move, remove. Plan the last movement from the beginning.
- Where a mistake is expensive, let the old and the new code answer side by side.

## Lab 12. The price of a parcel

You get a function that has calculated the postage of a shop for eleven years. Nobody knows its rules. From July on, there will be a new weight class. It takes about 100 minutes. Download [lab-12.zip](https://leorium.com/software-engineering/downloads/lab-12.zip) and run `sh run.sh`. 1 of 12 checks passes before you start.

1. **`cases.txt`** (30 minutes). With at most 24 inputs, notice 16 planted mistakes. The expected values come from the old program.
2. **`steps/`** (50 minutes). At least five small steps to a function without repetition. The script compares every step with the old program for all weights up to 20 kg: 1,800,360 comparisons each.
3. **`new.c`** (20 minutes). Add the new class in at most 8 changed lines. If it needs more, part 2 is not finished.

<details><summary>Hints</summary>

- Write a table on paper first: three zones, three weights. Then look at each comparison in the code, and not only at the numbers. Is `<` the same as `<=` everywhere?
- `(value - 500 + 99) / 100` rounds up. Which values show it?
- Begin with what is the same in all three branches. Do not change the indentation and the content in the same step: `diff` counts both.
- "Abroad and insured" is a small rule of its own. Give it a name.

</details>

## Quiz 12

Work on paper. Plan 60 minutes.

1. Name three things, apart from the return value, that a caller of a C function can observe.
2. **Calculate.** A function has four parameters: a weekday (7 values), an hour (24), a room (5), and the number of persons (1 to 200). One call takes 2 microseconds. Would you try all inputs?
3. **Find the flaw.** "I wrote the tests after the refactoring, and they all pass. So I have broken nothing."
4. Here is a function: `int discount(int n) { if (n >= 10) { if (n < 100) return 5; return 12; } return 0; }`. Which inputs do you nail down, and why these?
5. In a commit "refactor: simplify report", 14 lines of code and two expected values in the tests are changed. What do you write as a reviewer?
6. **Find the fault.** After "extract function", a program always prints 0 as the total, and the last price as the average. Before: `sum += price; count++; average = sum / count;` inside a loop. After: `average = add(price, sum, count);`, and in `add`: `sum += price; count++; return sum / count;`. What happened, and which fact of the old code was silent?
7. **Design.** The function `log_message(text)` has 900 callers. It must get a level ("info", "error"). Write the plan with commits, and say after which one you can stop for a month.
8. **Compare.** Replace the calculation of wages for 8,000 employees: tests from the old program, or both side by side for some months? What does each find that the other does not?
9. **Calculate.** In Section 12.6, comparing costs 30% more computing time for each request that is compared. At 1 in 100, how much more is it in all? And how long do you wait on average for a case that happens once in 200,000 requests, with 50,000 requests a day?
10. **For an agent.** Write the task for a coding agent: split a function of 300 lines. Name what it must do first, what it must not do, and what you will check yourself.
11. **Refute or defend.** "A system of 20 years without tests should be written anew."

<details><summary>Answers</summary>

1. For example: changes to memory behind pointers and to global variables, output and files, the value of `errno`, whether it crashes or ends the program, how long it takes, how much stack it uses.

2. 7 · 24 · 5 · 200 = 168,000 calls, a third of a second. Yes, at once, and compare with the old version. With a fifth parameter, "minutes since 1970", it would be hopeless.

3. The tests describe the *new* code. If the refactoring changed something, the tests now demand the mistake. The expected values must come from the old version. Check out the old commit in a second folder (`git worktree add ../old HASH`), copy the new tests into it, and run them there as well.

4. 9 and 10, 99 and 100: both sides of both borders. Perhaps also 0 and a negative number, to see what happens there. With 9, 10, 99, and 100, every change of `>=` to `>` and of `<` to `<=` is noticed, and each `return` is reached.

5. For example: "Two expected values have changed, so this is not a pure refactoring. Is the change wanted? If yes, please put it into a commit of its own that says who wants it. If not, the old values are right."

6. In C, parameters are copies. `sum` and `count` of the caller are no longer increased, so each call begins from the same values. The silent fact: the block *changed* two variables that are used later. Before you extract, ask for each variable: is it read, is it written, and is it used afterwards? With a tool, it would have become pointers or a struct.

7. (1) Add `log_at(level, text)`, and let `log_message(text)` call it with "info". (2 to n) Move the callers, folder by folder, a commit for each, beginning with those that report errors. (last) Delete `log_message`, perhaps after a warning by the compiler (`deprecated`). You can stop after each one. After (1), all is as before, and new code can already use levels.

8. Tests from the old program find differences for the cases that you choose, also for rare ones such as somebody who leaves on February 29. They do it at once, before anyone is affected. Side by side finds the cases that you did not think of, but only those that occur in these months. The end of the year may be missing. For wages, do both: they are calculated once a month and can be compared before the money goes out.

9. 0.3% more in all. You compare 500 a day, so 200,000 / 500 = 400 days. That is too long: compare a larger part, or test this case on purpose.

10. For example: "First write tests that nail down today's behavior of `report()`, also errors, output, and exit codes, and commit them alone. Then split the function in small steps, one commit for each, and name the step in the message. Do not change expected values, messages, or the order of the output. If you find something that looks wrong, do not repair it: list it with file and line. Run all tests after each step and show the output." Yourself: read the list, break one line to see that the tests notice, compare old and new on many inputs, and look at the diffs for lines that have disappeared.

11. Mostly to be refuted. That there are no tests is a reason *against* it, because then nobody knows what the new system must do. First nail down from outside, then replace piece by piece, and begin where changes are most frequent. To be defended if it is small, or if the old one can no longer be operated.

If you missed question 3 or 4, reread Section 12.2. For questions 5 and 6, reread Sections 12.1 and 12.4. For questions 7 to 9, reread Sections 12.5 and 12.6.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| refactoring | 重構 | seam | 接縫 |
| observable behavior | 可觀察行為 | expand and contract | 先擴充後收縮 |
| Hyrum's law | 海勒姆定律 | branch by abstraction | 抽象分支 |
| characterization test | 特徵測試 | strangler fig | 絞殺榕模式 |
| golden master | 黃金樣本 | to rewrite | 重寫 |

## References

1. Martin Fowler, ["Definition of Refactoring"](https://martinfowler.com/bliki/DefinitionOfRefactoring.html), 2004. The book is *Refactoring: Improving the Design of Existing Code*, 1999, second edition 2018. The thesis: William F. Opdyke, *Refactoring Object-Oriented Frameworks*, University of Illinois, 1992.
2. Hyrum Wright, ["Hyrum's Law"](https://www.hyrumslaw.com/).
3. Martin Fowler, ["Legacy Seam"](https://martinfowler.com/bliki/LegacySeam.html), 2024. The book is Michael Feathers, *Working Effectively with Legacy Code*, 2004.
4. Gabriele Bavota and others, ["When Does a Refactoring Induce Bugs? An Empirical Study"](https://people.lu.usi.ch/bavotg/papers/scam2012.pdf), *SCAM*, 2012.
5. Isabella Ferreira and others, ["Assessing the Bug-Proneness of Refactored Code: A Longitudinal Multi-Project Study"](https://arxiv.org/pdf/2505.08005), *EASE*, 2025.
6. Martin Fowler, ["Branch by Abstraction"](https://martinfowler.com/bliki/BranchByAbstraction.html), 2014.
7. Martin Fowler, ["Strangler Fig Application"](https://martinfowler.com/bliki/StranglerFigApplication.html), 2004, rewritten 2024.
8. Hyrum Wright, ["Large-Scale Changes"](https://abseil.io/resources/swe-book/html/ch22.html), in *Software Engineering at Google*, 2020, Chapter 22.
9. Jesse Toth, ["Scientist: Measure Twice, Cut Once"](https://github.blog/developer-skills/application-development/scientist/), February 3, 2016.
10. Alex Thillen and others, ["CodeTaste: Can LLMs Generate Human-Level Code Refactorings?"](https://arxiv.org/pdf/2603.04177), 2026.
11. Kosei Horikawa and others, ["Agentic Refactoring: An Empirical Study of AI Coding Agents"](https://arxiv.org/pdf/2511.04824), 2025.
12. Martin Fowler, ["An Example of Preparatory Refactoring"](https://martinfowler.com/articles/preparatory-refactoring-example.html), January 5, 2015, with the sentence by Kent Beck.
13. The curl project, commits [`dd22442e3`](https://github.com/curl/curl/commit/dd22442e3) (May 2025), `b42776b4f` (the first repair), and [`72a604529`](https://github.com/curl/curl/commit/72a604529) (November 9, 2026).
