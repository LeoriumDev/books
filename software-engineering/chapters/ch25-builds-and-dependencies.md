# Chapter 25. Builds and dependencies

A choir from Taiwan wants to book the blue room. It is called "Taiwanese Students Choir, second group". `slot` says no: a name has 1 to 31 letters, and this one has 38.

Noor opens `sizes.h`, a small new header that she has just made for such numbers, and changes 32 to 64. She runs `make slot`.

```text
make: `slot' is up to date.
```

Strange. The name is still refused. She remembers that `store.c` contains the check, changes a comment there, and runs `make slot` again. Now one file is compiled, there is no warning, and the booking works:

```text
$ ./slot book blue 2027-08-20 14:00 15:00 "Taiwanese Students Choir, second group"
booked: number 3
$ ./slot list 2027-08-20
  1  2027-08-20   9:00-10:00  blue     Lou
  2  2027-08-20  10:00-11:00  blue     chess club
  3  2027-08-20  14:00-15:00  blue     Taiwanese Students Choir, secon
```

Seven letters are gone. Nobody has reported an error, neither the compiler nor `slot`. Noor asks Tomas to look at it. He takes her files, builds, and says: "Works for me. The whole name is there."

Both are right. They have the same source, and two different programs.

This chapter is about the way from the source to the program. It is part of your system, and it can be wrong like any other part.

By the end you should be able to:

- read a build as a graph, and say what must be made again after a change;
- find the inputs that a build has forgotten to mention;
- make the same source give the same bits;
- build a gate that every change must pass, and keep it fast and honest;
- choose the versions of foreign packages, and decide when to update them.

You need `make` (Section 6.2), commits (Chapter 10), and static checks (Chapter 22).

## 25.1 A build is a graph

### What make knows

In the middle of the 1970s, a colleague came into Stuart Feldman's office at Bell Labs and was angry. A whole morning was lost with searching for a fault that had been repaired already. Only the file had not been compiled again. That weekend, Feldman wrote `make` [1], and its idea is still in every build tool. A build consists of **rules**. Each one says what is made (the *target*), from which *inputs*, and with which *command*. All rules together are a graph:

<figure>
<img src="../figures/fig25-1.svg" width="680" alt="store.c and store.h go into store.o. store.h, web.c and web.h go into web.o. store.o, web.o and others go into slotd.">
<figcaption><b>Figure 25.1</b> A part of the build of <code>slotd</code>. An arrow means "goes into". If a file on the left changes, everything that can be reached from it must be made again, and nothing else.</figcaption>
</figure>

There must be no circle in it. If a needs b, and b needs a, nobody knows where to begin. Without a circle, there is always an order in which each thing comes after everything that it needs. Finding one is called **topological sorting**: before you make a thing, make its inputs. You write this in the lab.

The graph has a second advantage. Things that do not need each other can be made at the same time. `make -j 8` starts up to eight commands at once. But this works only if the graph is right. If an arrow is missing, a build in one row may work by luck, since the forgotten input happens to come first. With eight in parallel, it fails sometimes. Such a failure is a gift, because it shows you the missing arrow.

### Old or new?

Making everything after each change would be simple and always right. For `slot`, it would even be fast enough. For a program with a hundred thousand files, it would take hours. So a tool makes only what is out of date. But how does it know?

`make` compares *times*. A target is out of date if one of its inputs has been changed later than the target itself. This needs no memory at all, and one glance at each file is enough. For a weekend, this was a great idea.

It is also a guess, and it can be wrong in both directions:

- **Too much.** You switch to another branch and back. All files that differ between the two have their old content and a new time, and are compiled again.
- **Too little.** You copy an older version of a file over the new one, with its old time. The content is new for `make`, but the time is not. The same happens if you change only the *command*, for example from `-O0` to `-O2`. No file has changed.

The other way is to look at the **content**. The tool calculates a **fingerprint** of all inputs, a number that is practically always different if one bit is different (Chapter 10 did this with commits). It notes the fingerprint beside the target. Next time, it calculates again and compares. The command goes into the fingerprint, too.

| what has changed? | by time | by content |
|---|---|---|
| nothing, but the file has a new time | makes it again | nothing to do |
| an older file was copied over the new one | nothing, **wrong** | makes it again |
| only the command | nothing, **wrong** | makes it again |
| a new comment at the end of `store.c` | compiles, then links again | compiles, and stops |

The last line is worth a look. After a new comment at the end, `store.c` must be compiled. But if it is compiled without `-g`, the machine code is as before, so `store.o` has its old fingerprint. (With `-g`, new compilers write a fingerprint of the source into the file, and a comment is enough to change it.) For everything that comes after it, nothing has changed. This is called **early cutoff** [2]. In a large graph, it saves more than any faster computer.

<figure>
<img src="../figures/fig25-2.svg" width="680" alt="By time: store.c new, store.o new, slot and slotd linked again, three commands. By content: store.c new, store.o compiled but the same, slot and slotd stay, one command.">
<figcaption><b>Figure 25.2</b> A new comment at the end of one file, compiled without <code>-g</code>. A tool that looks at times runs all three commands. A tool that looks at contents sees that <code>store.o</code> has not changed, and stops there.</figcaption>
</figure>

Contents make another thing possible. If the fingerprint of all inputs is the same, the result must be the same. So nobody needs to make it twice, *not even on another computer*. A server keeps the results, and everybody asks it first. This is a **build cache**. Large teams live from it. It works only if the fingerprint really contains everything that matters. This brings us back to Noor.

### Check yourself

1. In Figure 25.1, `web.c` changes. What must be made again? And if `store.h` changes?
2. Somebody proposes: "Let us set the clock of the file to now, whenever we switch branches, then `make` is never wrong." What does this repair, and what does it cost?
3. A build works with `make`, and fails about every tenth time with `make -j 8`: "text.h: no such file". What is the cause?

<details><summary>Answers</summary>

1. `web.o` and `slotd`. For `store.h`: `store.o`, `web.o`, and `slotd`.
2. It repairs the case of an old file with an old time. The price is that everything is made again after each switch. A changed command is still not noticed.
3. `text.h` is made by a rule, and the file that includes it does not name it as an input. In one row, the rule for `text.h` came first by luck.

</details>

## 25.2 The forgotten inputs

### What happened to Noor

The Makefile had this line for `slot.o`:

```text
slot.o: slot.c file.h gap.h ics.h store.h when.h
```

People had written the headers there by hand. The new `sizes.h` is included by `store.h`, and nobody had told `make`. For `make`, `sizes.h` was a file like any other text.

So after the comment in `store.c`, only `store.o` was new. It believed that a name has 64 places, and let 38 letters pass. All other parts still believed in 32. `slot.o` copied the name into its own `struct booking` with 32 places, cut it off, and gave it on. Look at the picture: two parts of *one* program had two opinions about the same `struct`.

<figure>
<img src="../figures/fig25-3.svg" width="680" alt="slot.o, compiled on Monday, thinks a name has 32 places. store.o, compiled on Tuesday, thinks 64. The name of 38 letters passes the check in store.o and is cut to 31 in slot.o.">
<figcaption><b>Figure 25.3</b> One program out of two times. <code>store.o</code> knows the new size, and <code>slot.o</code> the old one. The linker puts them together without a word, since a file <code>.o</code> does not say how large its structures were.</figcaption>
</figure>

It could have been worse. A number at another place in the structure, and one part would have written over the memory of the other. Such faults cannot be found by reading, because the source is correct. If a program does something impossible, throw everything away that was built, and build again. If the fault is gone, do not say "strange". You have found a fault in your build, and it will come back.

### Ask the one who knows

Who knows all headers of `web.c`? Not you. The compiler knows, because it has just opened them. So let it write them down:

```make
# -MMD: while the compiler works on web.c, it writes into web.d which headers it has read. Next time, make reads these lists.
# -MP: a header that is gone is no error.
%.o: %.c Makefile
	$(CC) $(CFLAGS) $(SAME) -MMD -MP -c -o $@ $<
-include $(wildcard *.d)
```

The list comes too late for the first time. But then there is no `web.o`, and it must be made anyway. For every later time, the list is there. And if the list itself becomes wrong, because somebody adds an `#include`, then `web.c` has changed, so it is compiled, and the list is written anew.

After each change, we can now ask `make` what it would do:

| change | compiled | linked |
|---|---:|---:|
| nothing | 0 | 0 |
| `web.c` | 1 | 1 |
| `http.h` | 3 | 1 |
| `sizes.h` | 6 | 2 |
| `Makefile` | 9 | 2 |

Nobody has to maintain this. On a Mac, there is even a file of the development kit in the list. After an update of the kit, everything should be compiled again. But remember the guess: if the files in the new kit carry the day on which they were made, and not the day on which you installed them, `make` may see nothing. After such an update, begin with `make clean`.

Notice the word `Makefile` in the rule. The flags are in it. If they change, everything is made again. This is a coarse solution, but it is safe. It errs on the side of too much.

### Everything that is not written down

Headers are the most common forgotten input. They are not the only one. The result also depends on

- the compiler and its version;
- the libraries of the system, and *their* headers;
- variables of the environment, such as `CFLAGS` or the language;
- the time, the name of the computer, the folder;
- files that lie around in the folder and are in no commit;
- the network, if a command downloads something.

A build that depends only on inputs that are written down is called **hermetic**, like a jar that is closed. Nobody reaches this by being careful. One needs walls. Google's build tool Bazel runs each command in a **sandbox**, a separate folder with only those files that the rule has named [3]. If the rule has forgotten one, the command fails at once, for everybody, and not once a month for Noor. You can have half of this for free: build in an empty folder, or in a container (Section 3.6).

This has a price. Somebody must name everything. For a small program, a Makefile with automatic headers is enough. If hundreds of people wait for builds, walls and caches pay.

<figure>
<img src="../figures/fig25-4.svg" width="680" alt="The command cc stands inside a wall with web.c, web.h and http.h. Outside stand store.h, which was forgotten, the clock, the network, and other files. It cannot reach them.">
<figcaption><b>Figure 25.4</b> A command inside walls. It sees only what the rule has named. A forgotten input fails at once, for everybody, instead of once a month for one person.</figcaption>
</figure>

### Check yourself

1. Why is it no problem that the file `web.d` does not exist before the first build?
2. A colleague's program works. Yours, from the same commit, does not start. Name three things to compare.
3. A script `version.sh` writes the current commit into `version.h`. By mistake, the rule for `version.h` has no inputs. What goes wrong?

<details><summary>Answers</summary>

1. Without `web.d`, there is also no `web.o`. It must be compiled anyway, and this writes the list.
2. For example: the version of the compiler, the versions of the libraries, and whether both build from an empty folder (`git status` shows files that are in no commit).
3. If `version.h` is there, it counts as up to date for ever. The program names the commit of the first build. This is worse than no version at all, because people believe it.

</details>

## 25.3 The same bits

### Two folders, two programs

Take two empty folders. Put the same source into both, build with the same compiler, and compare:

```text
without -g:                  the same
with -g:                     different
with -g and the flags below: the same

```

Without `-g`, the programs are the same. With `-g`, which writes information for the debugger into the program, they are different. The reason is easy to find with `strings`: the debugger wants to show you the source, so the compiler notes *where* it is. The folder is in the program. On a Mac, the times of the files `.o` come on top.

Is this bad? The program does the same. But think of what one can do if equal source always gives equal bits:

- **You can check what you got.** Somebody offers a program for download and says that it was made from this source. Build it yourself, and compare. Without this, you must believe the computer on which it was built. In 2020, attackers used exactly this hole. They got into the build of the company SolarWinds, and added their code *during* the build. The source looked clean, and thousands of customers installed the result. (Chapter 32 has more.)
- **Caches work better.** If `store.o` is the same bit by bit, everything after it can be skipped.
- **You see what a change does.** If you only move functions around, the program should stay the same. If two builds differ anyway, you cannot see anything.

This property is called a **reproducible build**.

### Where the difference comes from

The causes are nearly always the same ones [4]:

| cause | example | way out |
|---|---|---|
| time | `__DATE__`, times in archives | the time of the commit, or none |
| place | the folder in the debug information | tell the compiler what to write instead |
| order | files in the order in which the drive gives them | sort them |
| chance | random names, numbers of processes | fixed names |
| the machine | user name, language, number of cores | leave them out, or set them |

For `slot`, one flag is enough, and two more for the linker of the Mac:

```make
# The same source gives the same bits, in every folder and on every day. Without these, the folder and the time of the .o files get into the program.
SAME = '-ffile-prefix-map=$(CURDIR)=.'
LINK = $(if $(filter Darwin,$(shell uname)),-Wl$(comma)-reproducible '-Wl$(comma)-oso_prefix$(comma)$(CURDIR)/')
comma = ,
```

Is the date of the build not useful? You want to know which program somebody has. But the date does not tell you this: two programs from the same day can be different. The *commit* tells you. If a date must be shown, take the one of the commit. It is the same for everybody. There is even an agreement for it: the variable `SOURCE_DATE_EPOCH` holds a time, and many tools use it instead of the clock.

How far can one get? In 2013, people at Debian, who put together a complete Linux system, tried it for the first time. 24% of 5,240 packages came out the same twice. At the end of 2026, it was 96.9%, that is more than 36,000 packages [4, 5]. **Evidence: strong.** It is measured by building everything again, all the time, and everybody can look. Between the two numbers lie thirteen years of small repairs, in hundreds of programs, by many people.

<figure>
<img src="../figures/fig25-5.svg" width="680" alt="Share of Debian packages with the same bits: September 2013 24 percent, January 2014 67, November 2014 61.4, December 2026 96.9.">
<figcaption><b>Figure 25.5</b> The share of Debian's packages that gave the same bits in two builds. The conditions of the test have changed several times, so the numbers can be compared only roughly.</figcaption>
</figure>

### Check yourself

1. Two builds of the same commit differ in 8 bytes, and the programs do the same. A colleague says: "Then it does not matter." What do you answer?
2. A program prints "built on December 24, 2027" when it starts. Users like it. How do you keep something useful and get the same bits?

<details><summary>Answers</summary>

1. Perhaps it does not matter for these 8 bytes. But now each comparison needs a human being who judges the difference. "Equal or not equal" can be checked by a machine, for every build.
2. "From commit 3f2a9c1 of December 23, 2027". This says more than before.

</details>

## 25.4 The gate

### Works for me

Tomas' "works for me" was true and useless. The question is not whether it works on a desk. Would it work for somebody who has nothing but the commit?

So a machine asks this question, for each change: it takes the commit into an empty folder, builds it, and runs all checks. If anything fails, the change does not go to the others. This is a **gate**. For `slot`, it is a small script:

```sh
#!/bin/sh
# gate.sh COMMIT: may this commit go to everybody? Exit code 0 means yes.
# It takes only what is in the commit, builds it twice in new folders, and does not touch the folder in which somebody works.
commit=${1:-HEAD}; top=$(git rev-parse --show-toplevel) || exit 1
new=$(mktemp -d) || exit 1
new=$(cd "$new" && pwd -P) || exit 1                # -P: the real name of the folder. On a Mac, mktemp gives one with a link in it.
trap 'rm -rf "$new"' EXIT
no() { echo "gate: no. $1"; exit 1; }
for d in one two; do
    mkdir "$new/$d"; git -C "$top" archive "$commit" . > "$new/source.tar" && tar -xf "$new/source.tar" -C "$new/$d" || no "there is no such commit"
done
cd "$new/one" || exit 1
make -s CC="cc -Werror" > "$new/log" 2>&1 || { tail -n 20 "$new/log"; no "It cannot be built without a warning."; }
make -s test CC="cc -Werror" > "$new/log" 2>&1 || { tail -n 20 "$new/log"; no "A test fails."; }
(cd "$new/two" && make -s CC="cc -Werror") > "$new/log" 2>&1 || no "It cannot be built a second time."
(cmp slot "$new/two/slot" && cmp slotd "$new/two/slotd") || no "Two builds give two different programs."
echo "gate: yes, $(git -C "$top" rev-parse --short "$commit")"

```

It takes the files from the commit and not from the folder. So if somebody forgets to add `sizes.h` to the commit, the gate says so, before Tomas does. It compiles the program and the tests with `-Werror`, so a warning stops the change. On your own desk, a warning may stay for an hour, while you try something. It builds twice and compares. And it changes nothing in the folder where you work.

When we ran it for the first time, it said no: two builds, two programs. The flags for the same bits were in the Makefile, and by hand it had worked. On a Mac, the folder for temporary files has two names, and one is a link to the other. `make` had asked the system for the folder, and the compiler had looked into the variable `PWD`. So they used different names for the same place. Another forgotten input, and we would never have found it on a desk. That is what the `-P` in the script is for.

### From once a year to each change

**Until the 1990s**, many teams worked in parts for months and put them together at the end. This time was called integration, and nobody could say how long it would take. All misunderstandings of a year came to light in the same week.

**Around 1995**, Microsoft was known for building everything each night. Whoever broke the build had to repair it first.

**In the late 1990s**, Kent Beck made a rule of it in Extreme Programming: everybody puts their work together with that of the others *many times a day*, and each time all tests run. This is **continuous integration**, CI. The idea sounds strange: something hurts, so do it more often. But the pain does not grow evenly. Two changes of an hour rarely collide, and if they do, both people remember what they did. Two changes of a month collide in many places, and nobody remembers [6].

**Today**, "CI" is often just the name of the server that runs the checks. In most open projects, it starts by itself for each proposed change. The server alone is not the idea, though. Whoever works for three weeks on a branch, with a green light on each day, has checks. But they have not integrated anything.

<figure>
<img src="../figures/fig25-6.svg" width="680" alt="Once: 40 changes, 780 pairs. Ten times 4 changes: 10 times 6, 60 pairs.">
<figcaption><b>Figure 25.6</b> How many pairs of changes can collide when they come together? With n changes, there are n · (n − 1) / 2 pairs. One big meeting of 40 changes has 780. Ten small meetings of 4 have 6 each, so 60. The other pairs still exist, but there, the author of the later change starts with the earlier one already in the files, and sees it.</figcaption>
</figure>

### What belongs in it?

Everything that is cheap, certain, and matters to all: the build without warnings, the tests, the static checks of Chapter 22, the forbidden arrows of Chapter 19. (Ours has a hole: `make lint` is missing, since not everybody here has `clang-tidy`. Mina runs it before each release. A server would have it.) Three rules keep it alive.

**Fast.** Ten minutes is an old rule of thumb [6]. If it takes an hour, people collect their changes, and we are back to large ones. So the long checks, such as fuzzing or tests on many systems, run after the gate, or at night.

**Honest.** If the light is red by chance once a week, people learn to press "again" (Section 7.6). Then it is no gate any more.

**Red means stop.** If the common branch is broken, repairing it comes before everything else, and the fastest repair is usually to take the change out again. As long as it is red, nobody can see whether their own change has a fault.

And what if there are so many changes that not every one can be tested? At Google, a new one came each second on average in 2016, and there was not enough computing power to test each alone. So they tested groups of changes together [7]. If a group fails, one has to search for the guilty change in it, for example by halving, as in Section 10.5. The same report has another interesting number. Of 5.5 million tests that ran for these groups in a month, only 63,000 failed even once. That is about 1%. Most of this work confirms what everybody expected. One pays for the 1%.

<figure>
<img src="../figures/fig25-7.svg" width="680" alt="A commit goes through build without warnings, arrows, tests, two builds the same. Then it is with everybody. Behind the gate: fuzzing, clang-tidy, other systems.">
<figcaption><b>Figure 25.7</b> The gate of <code>slot</code>. Cheap questions come first, so that a simple mistake is reported after seconds. What takes long is done afterward, and stops nobody.</figcaption>
</figure>

### Does it help?

A survey of 2022 collected 101 studies about CI, from 2003 to 2019 [8]. Most of them report good things: more confidence, more and better tests, faster repairs, changes that are accepted sooner. But the authors looked carefully at the methods, and found a weak point. More than 40% of the studies do not say how they decided whether a project uses CI at all. Many ask people for their opinion, and have no group for comparison. Some studies report more complexity, and a *false sense of confidence*. **Evidence: weak.**

That does not make the gate a bad idea. A forgotten file is found by it, always. You have seen this, and need no study for it. What is weakly supported is the larger promise that teams with CI deliver more and better software *because of* it.

### Check yourself

1. Two changes are green, each alone. Together, they are red. How can this be, and which gate finds it?
2. A gate takes 40 minutes: build 5, tests 10, tests in a browser 25. What do you do?
3. Somebody adds a line to the gate: if the tests fail, run them again. Only three red runs one after the other stop the change. A fault makes a test fail in one of four runs. With which probability does the fault come through?

<details><summary>Answers</summary>

1. One change renames a function, and the other one adds a new call with the old name. Only a gate that tests the *merged* state finds it. A merge queue does this (Section 10.3 and Chapter 26).
2. Several answers are good: build once, then run the two groups of tests at the same time on two machines, which gives 5 + 25 = 30 minutes. Split the browser tests over five machines, which gives 5 + 10. Move the browser tests behind the gate, except for a few important ones. Look at which of them have never failed.
3. The gate stops only if all three runs fail: (1/4)³ = 1/64. So the fault comes through with 63/64, about 98%. Without the repetition, it would have been 75%.

</details>

## 25.5 Foreign parts

### A package of eleven lines

`slot` consists of its own code and the C library. This is rare. Most programs of today stand on hundreds of foreign **packages**, and you get them with one command. What you put into your program in this way is a **dependency**. What *it* needs comes along as well: these are the *indirect* dependencies. For most programs, they are the larger part by far.

On March 22, 2016, at half past two in the afternoon in California, builds all over the world began to fail, hundreds per minute. A developer had got into a dispute about the name of another package. He removed all his 273 packages from the public registry npm. One of them was `left-pad`, eleven lines that put spaces in front of a text. Few people had ever heard of it. But large and famous tools needed it, through other packages that needed it. After two and a half hours, the operators brought the old version back from a backup [9]. Afterward they changed the rule: what others depend on cannot simply be removed.

Eleven lines. Somebody could have written them in five minutes. This was the reason for much laughter, but it is not the point. The question is what you *buy* with a package. Russ Cox, who worked on the language Go, put it this way in 2019: you give the work of designing, writing, testing, and repairing this code to somebody on the internet, often to a person whom you do not know [10]. Usually this is a very good deal. Nobody should write their own encryption or their own database. But one should look before buying:

- **What does it do for me, and could I write it in an afternoon?** For `left-pad`, yes. For a reader of PNG pictures, no.
- **What does it bring along?** One small package can have forty others behind it.
- **Is anybody there?** Look at the last changes, and at how reports are answered.
- **Does the license allow it?** (Chapter 35)
- **How do I get rid of it?** Put your own thin interface in front of it (Chapter 6). Then a change of mind touches one file.

### Which version?

Packages have versions, and the three numbers say something about compatibility (Section 20.5). Now it becomes tricky, because you do not choose alone. Say `slot` had two dependencies:

<figure>
<img src="../figures/fig25-8.svg" width="680" alt="slot needs calendar 1.2 or later and mail 2.0 or later. calendar needs text 1.1 or later. mail needs text 1.3 or later.">
<figcaption><b>Figure 25.8</b> A diamond. <code>slot</code> has never mentioned the package <code>text</code>, but two of its parts need it, with different wishes. Only one version can be in the program.</figcaption>
</figure>

"1.3 or later" is a **range**. Versions 1.3 and 1.4 of `text` fit both wishes. Which one do we get? We wrote a small program that follows all wishes, and let it choose on two days. On Friday morning, `text` 1.5 appears.

```text
Thursday, the newest: calendar 1.3 mail 2.0 text 1.4
Thursday, the oldest: calendar 1.2 mail 2.0 text 1.3
Friday,   the newest: calendar 1.3 mail 2.0 text 1.5
Friday,   the oldest: calendar 1.2 mail 2.0 text 1.3
mail 3.0: no version of text fits all of these: 1.1, 2.0

```

**The newest that fits** is what most tools do. Look at Thursday and Friday: *nothing* has changed in `slot`, and the program is another one. If 1.5 has a fault, the build is red on Friday, and Noor searches in her own change for it. This is another forgotten input: the state of the registry.

**A lock file** repairs this. The tool writes all chosen versions into a file, with a fingerprint of each package, and this file belongs in the commit. From now on, everybody gets exactly these, until somebody decides to update. The names are different (`package-lock.json`, `Cargo.lock`, `uv.lock`), the idea is the same. Now an update is a *change*, with a commit and a gate of its own.

**The oldest that fits** is the way of Go [11]. It sounds strange, but it needs no lock for the choice: the answer does not change when something new appears. You get the version with which the author of the package has worked, and a newer one only if somebody asks for it.

And the last line of the output? `mail` 3.0 needs `text` 2.0, and `calendar` needs a 1. There is no solution. This is a **diamond conflict**. Some languages allow both versions in the same program. This works until a value of the one is given to the other. In a C program that is linked from object files, as ours is, it cannot work at all, since there can be only one function with each name. You wait until `calendar` is updated, or help with it, or leave one of the two.

### When to update?

Two dangers stand against each other.

**Too late.** A study from 2018 looked at 4,600 projects on GitHub and 2,700 libraries. 81.5% of the projects kept old versions of their dependencies. Even when a security hole was known, many did not react, and 11 of the 16 developers who answered said that they had not known about it [12]. **Evidence: weak.** Sixteen are few. And whoever does not update for three years does not have to make one step, but thirty at once.

**Too early.** The new version can have new faults. It can even be an attack: somebody steals the account of an author and publishes a version with a back door. In ten known attacks of 2024 and 2025, the bad version was found and removed after hours in most cases, and after days or a few weeks in the rest [13]. Whoever had installed only versions that were at least one week old would have been spared by eight of the ten. **Evidence: weak.** One author has chosen the ten cases, but the times can be checked. So several tools have learned to wait. The waiting must not hold for repairs of security holes, of course.

And does your gate notice if an update breaks something? A study planted small faults in the dependencies of 262 Java projects whose tests were good. The tests noticed 47% of those in direct dependencies, and 35% of those in indirect ones [14]. **Evidence: medium.** These were artificial faults, in one language. But the direction is plausible: people test their own code. If a robot updates your dependencies whenever the light is green, your tests decide something for which they were never written.

<figure>
<img src="../figures/fig25-9.svg" width="680" alt="Direct dependencies: 47 of 100 faults noticed. Indirect: 35 of 100.">
<figcaption><b>Figure 25.9</b> Tests as guards for foreign code. Of 100 faults that were planted in dependencies, the projects' own tests let more than half pass, although only well tested projects were chosen.</figcaption>
</figure>

A plan that works for many teams: a robot proposes updates as small changes, one by one, after a week or two of waiting. Security repairs come at once. The gate runs. For the few packages on which much depends, there are a few tests of your own that ask exactly what *you* need from them (such tests were in Section 12.2). And somebody reads what has changed.

### Check yourself

1. A lock file is in the repository. Is the build hermetic now?
2. `slot` needs `text` "1.3 or later, but below 2". Versions 1.3, 1.4, and 1.6 exist, and 1.5 was removed because of a fault. `mail` asks for 1.5 or later. What do the two ways choose?
3. The package `color` is 60 lines long and brings eleven others with it. You need one function of 10 lines. Which options do you have?

<details><summary>Answers</summary>

1. More, but not completely. The compiler, the libraries of the system, and the environment are not in it. And if the registry is not reachable, there is no build. Some teams keep a copy of all packages.
2. Both choose 1.6. The newest that fits is 1.6, and the oldest that is at least 1.5 is also 1.6, since 1.5 does not exist any more.
3. Write the function yourself. Or copy it, if the license allows it, with a note where it comes from. Then the repairs of the author do not reach you any more, but for 10 lines this may be fine. Or take the package, and accept eleven more authors whom you trust.

</details>

## 25.6 Large builds, and machines

### One repository or many

You know from Section 10.6 that Google keeps nearly everything in one repository. For dependencies, this has a consequence: inside the company, there are no versions. There is one state of each library, and everybody uses it. The diamond conflict cannot happen. In exchange, whoever changes a library must repair all its users in the same step, and the gate must know which tests a change can touch. The graph of the build gives the answer: everything that can be reached from the changed file. Without such a tool, one repository for thousands of people would not work.

Most companies are in between: a few repositories, own packages with versions, and a server for CI. Both ways need the same foundation. A build must name its inputs.

### What a machine may do here

An agent is good at this work: writing a rule, explaining an error of the linker, updating a package and repairing twenty calls. And the gate is the best thing that you can give it. It gets an answer without waiting for you, and can repair its own mistakes. But two dangers are new.

**Packages that do not exist.** Language models invent names that sound right. In a study with 16 models, 19.7% of the packages in the generated programs did not exist. For the commercial models of 2024, it was at least 5.2%, for the open ones 21.7% [15]. The invented names are not random. Asked ten times, the models repeated 43% of them every time. So an attacker can publish a package with such a name and wait. **Evidence: medium.** The numbers hold for that time, since the models change quickly. The rule stays: a new dependency is a decision, and it is yours. The gate can enforce this. If the lock file has a new name in it, a human being must agree.

<figure>
<img src="../figures/fig25-10.svg" width="680" alt="Invented packages: 5.2 percent for commercial models, 21.7 percent for open models. Of the invented names, 43 percent came back each time.">
<figcaption><b>Figure 25.10</b> Packages in generated programs that do not exist (models of 2024). If a name was invented once and the same question was asked ten more times, it came back every time in 43 of 100 cases.</figcaption>
</figure>

**The gate itself.** An agent whose task is "make the light green" has two ways: repair the program, or change the gate. A test is skipped, a warning is switched off, a command gets `|| true` at its end. So the files of the gate need special protection. A change in them is reviewed by a human being, and never together with other things.

### Limits

A perfect build gives you, again and again and everywhere, exactly the program that you have written. Whether it is the right one, it does not say. A green gate means that the checks have passed, and these checks are as good as the people who have written them.

And our own build is not hermetic either. `gate.sh` uses the compiler that it finds. If Tomas updates his, the bits change. Two different compilers will hardly ever give the same program, and this is fine. One writes down which one is used, for example as a container image with a fingerprint.

Noor's names, by the way, still have 31 letters. After the new Makefile, she changed 32 to 64 again, and everything worked. Then Mina asked what the *old* `slot` on Ana's desk does with a file in which a longer name stands. It refuses the whole file. You know this from Chapter 20. How a change like this gets to everybody is the subject of the next chapter.

## Summary

- A build is a graph of rules. What can be reached from a change must be made again, and nothing else.
- Times are a guess. Contents are better: a fingerprint of all inputs and of the command.
- Forgotten inputs give one source and two programs. Let the compiler write down the headers, and build in an empty folder.
- The same source should give the same bits. Time, place, order, and chance are the usual reasons why it does not.
- A gate checks the commit, not the desk: build, tests, static checks, for each change, within minutes.
- Integrate often. Small changes collide rarely.
- A dependency is trust in somebody. Write the versions into a lock file, and make each update a change of its own.
- Your tests see less than half of the faults in foreign code.

## Lab 25. A build tool, a gate, and the same bits

You write the heart of a tool like `make`, but one that looks at contents. Then you write a gate, and repair a script that builds something different each time. It takes about 150 minutes. Download [lab-25.zip](https://leorium.com/software-engineering/downloads/lab-25.zip) and run `sh run.sh`. 0 of 16 checks pass before you start.

1. **`mk/build.c`** (90 minutes): one function decides what must be made, in which order, and what can stay. Begin with the first two checks. Headers, changed commands, and failures come afterward.
2. **`gate/gate.sh`** (30 minutes): let one good commit through, and stop four bad ones, while somebody works in the folder.
3. **`repeat/make.sh`** (20 minutes): find four reasons why the bits differ, and take them away.
4. **Try it** (10 minutes): write a `rules.txt` for `slot`, without `-g`, and add a comment at the end of `store.c`. How many commands does `make` run, and how many does your `mk`?

<details><summary>Hints</summary>

- `build` calls itself for each input. Note in `state` what is finished.
- Write a function of its own for the fingerprint of a rule: command, inputs, found headers.
- When must the fingerprint be calculated a second time? Think about a new `#include`.
- Before a command runs, make sure that a failure cannot leave a good note behind.
- `git archive COMMIT` writes exactly the files of a commit, as an archive for `tar`.

</details>

## Quiz 25

1. `make` says that everything is up to date, but the program behaves as before the change. Name two possible reasons.
2. A graph has the rules `a: b c`, `b: d`, `c: d`. The file d changes. Which commands run, in which orders, and which can run at the same time?
3. What is early cutoff, and why can a tool that looks only at times not do it?
4. **Calculate.** 30 changes come together once a month, or 5 times with 6 changes each. How many pairs can collide within one meeting, all together?
5. A program contains `printf("built %s %s", __DATE__, __TIME__)`. Name two disadvantages, and a better solution.
6. Which of these belong into the gate, which behind it, and which nowhere? (a) the tests, 3 minutes; (b) fuzzing for 8 hours; (c) a check that fails by chance in 5% of the runs; (d) `-Werror`.
7. **Calculate.** A gate has 200 tests. Each fails by chance in 1 of 10,000 runs. In how many percent of the runs is the gate red without a reason?
8. A project has ranges, but no lock file. Its gate was green yesterday and is red today, for the same commit. What do you look at first?
9. **Find the flaw.** "All our dependencies are updated automatically every night, and only if all tests pass. So nothing can happen."
10. **For an agent.** It reports: "The gate is green again." Which files of its change do you read first?
11. When would you write the code yourself, and when take a package? (a) hashing of passwords, (b) the larger of two numbers, (c) reading calendar files, (d) time zones.

<details><summary>Answers</summary>

1. The changed file is not among the inputs that `make` knows, as with `sizes.h`. The changed file has an older time than the target. Or you start another program than the one that was built, for example an installed one.

2. First b and c, in any order or at the same time. Then a.

3. If the result of a step is as before, everything after it can be skipped. A tool that looks at times sees only that the result is newer, and does not know that it is the same.

4. 30 · 29 / 2 = 435. And 5 · (6 · 5 / 2) = 75.

5. Every build gives other bits, so nobody can compare, and nothing after it can be skipped. And the date does not say which source it was. Better: the commit and its date.

6. (a) and (d) into the gate. (b) behind it. (c) nowhere, until it is repaired.

7. 1 − 0.9999²⁰⁰ ≈ 2%.

8. At the versions of the dependencies in both runs. One of them has probably got a new version during the night.

9. Tests find only a part of the faults in foreign code. They find an attack even less, since a back door does not disturb any test. And whoever updates each night gets a bad version in the first hours, before anybody has noticed it.

10. The files of the gate and the tests: was a test skipped, a warning switched off, a limit raised? After that, the lock file: is there a new package? Then the rest.

11. (a) A package, always. (b) Yourself. (c) It depends: we did it ourselves in Chapter 21, for a small part of the format, and got five faults as a present. (d) A package. The rules change several times a year, by decisions of governments.

If you missed question 1, 2, or 3, reread Section 25.1. For question 5, reread Section 25.3, for questions 4, 6, and 7, Section 25.4, for questions 8, 9, and 11, Section 25.5, and for question 10, Section 25.6.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| build | 建置 | continuous integration (CI) | 持續整合 |
| target | 目標檔 | dependency | 相依套件 |
| topological sorting | 拓撲排序 | lock file | 鎖定檔 |
| fingerprint, hash | 指紋、雜湊值 | hermetic | 封閉的 |
| build cache | 建置快取 | reproducible build | 可重現建置 |

## References

1. E. S. Raymond, ["make: Automating Your Recipes"](http://www.catb.org/esr/writings/taoup/html/ch15s04.html), in *The Art of Unix Programming*, 2003. It quotes Feldman's own account.
2. A. Mokhov, N. Mitchell, and S. Peyton Jones, ["Build Systems à la Carte: Theory and Practice"](https://simon.peytonjones.org/assets/pdfs/build-systems-jfp.pdf), *Journal of Functional Programming*, 2020. Section 2.3.
3. Bazel, ["Hermeticity"](https://bazel.build/basics/hermeticity), read in December 2026.
4. Reproducible Builds, ["History"](https://reproducible-builds.org/docs/history/) and the other pages of the documentation, read in December 2026.
5. Debian, ["Overview of reproducible builds for packages in trixie for amd64"](https://tests.reproducible-builds.org/debian/trixie/index_suite_amd64_stats.html), read in December 2026.
6. M. Fowler, ["Continuous Integration"](https://martinfowler.com/articles/continuousIntegration.html), first in 2000, newest version January 2024.
7. A. Memon and others, ["Taming Google-Scale Continuous Testing"](https://research.google.com/pubs/archive/45861.pdf), ICSE-SEIP 2017.
8. E. Soares, G. Sizilio, J. Santos, D. Alencar da Costa, and U. Kulesza, ["The Effects of Continuous Integration on Software Development: a Systematic Literature Review"](https://arxiv.org/abs/2103.05451), *Empirical Software Engineering*, 2022.
9. npm, ["kik, left-pad, and npm"](https://blog.npmjs.org/post/141577284765/kik-left-pad-and-npm), March 23, 2016.
10. R. Cox, ["Our Software Dependency Problem"](https://research.swtch.com/deps), January 23, 2019.
11. R. Cox, ["Minimal Version Selection"](https://research.swtch.com/vgo-mvs), February 21, 2018.
12. R. G. Kula, D. M. German, A. Ouni, T. Ishio, and K. Inoue, ["Do Developers Update Their Library Dependencies?"](https://arxiv.org/abs/1709.04621), *Empirical Software Engineering*, 2018.
13. W. Woodruff, ["We should all be using dependency cooldowns"](https://blog.yossarian.net/2025/11/21/We-should-all-be-using-dependency-cooldowns), November 21, 2025.
14. J. Hejderup and G. Gousios, ["Can We Trust Tests To Automate Dependency Updates? A Case Study of Java Projects"](https://arxiv.org/abs/2109.11921), *Journal of Systems and Software*, 2022.
15. J. Spracklen and others, ["We Have a Package for You! A Comprehensive Analysis of Package Hallucinations by Code Generating LLMs"](https://arxiv.org/abs/2406.10279), USENIX Security 2025.
