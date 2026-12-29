# Chapter 6. Modules and interfaces

Tomas has an idea. `slot` looks through all its bookings for each question. If the list were sorted by day, the program could find a day by halving, as in Section 5.3. The change is small: only the list in memory gets another order. Tomas opens `slot.c` and begins to look for the places.

There are more than expected. `is_free` goes through the list. So do `list` and `cancel`. `book` and `repeat` take the last element to find the highest number, which is wrong as soon as the list is sorted by day. `load`, `save`, and `valid` know the list, too. Eight functions, for one idea about how to keep things in memory.

This chapter is about a program in which the same idea costs one function, or one file. The program does not do anything new. It only has other borders inside.

By the end of the chapter you should be able to:

- split a C program into several files, compile them one by one, and read the errors of the linker;
- choose the borders by asking what will change;
- judge an interface: what does it hide, and what does it still give away?
- draw the dependencies of a program and find the ones that hurt;
- say what modules cost, and when they are not worth it.

You need Chapters 3 and 5. A contract said what one function promises. Now a group of functions makes promises together.

## 6.1 Who knows what

### Counting

A **decision** is something that could have been done in another way: the list in memory is sorted by number, a line of the file has six parts, a time is counted in minutes. Each decision is *known* by some functions, which means that they would be wrong if it changed.

A small script went through version 0.3.1 and looked for functions that use the list or its length:

<figure>
<img src="../figures/fig6-1.svg" width="680" alt="Version 0.3.1 has one file with 18 functions, 8 of them know the list in memory. Version 0.4 has three files. In slot.c, none of 8 functions knows it, in store.c 7 of 9, in when.c none of 5.">
<figcaption><b>Figure 6.1</b> Every box is a function. The filled ones know how the bookings stand in memory. In version 0.3.1, these are 8 of 18, all over the program. In version 0.4, there are 7, but they stand behind one border, and no function of <code>slot.c</code> or <code>when.c</code> is among them.</figcaption>
</figure>

Version 0.4 has *not* fewer functions that know the decision. Somebody has to know it. The difference is that you can say where they are, without reading the rest.

In a program of 200 lines, you find eight places in five minutes. But the work grows in an unpleasant way. If each new command also touches the list, then the number of places grows with the program. After ten years, "sort the list by day" is a project of a month, and nobody dares to begin.

### A border that holds

A **module** is a part of a program with a border. What others may use is its **interface**. Everything behind it is its **implementation**. In version 0.4, the interface of the module `store` is one page:

```c
/* store: keeps the bookings of all rooms, from one run of the program to the next. How and where is its secret. */
#ifndef STORE_H
#define STORE_H
#include <stdbool.h>

struct booking {
    int id;                             /* store_add gives it */
    char day[11];                       /* like 2027-03-01 */
    int from, to;                       /* minutes after midnight: 9:30 is 570 */
    char room[32], name[32];
};

enum { STORE_TAKEN = 0, STORE_FULL = -1 };

/* Read what earlier runs have kept. Call it once, before all others.
   False if it cannot be read: then stop, so that nothing is lost. */
bool store_open(void);

/* Can this text be kept as a room or a name? */
bool store_word(const char *text);

/* Expects: a real day, real times with from < to, and words that can be kept. The id does not matter.
   Promises: the number of the new booking, higher than all others. Or STORE_TAKEN or STORE_FULL, and nothing has changed. */
int store_add(const struct booking *b);

/* Promises: now there is no booking with this number, and all others are as before. True if there was one. */
bool store_cancel(int id);

/* The bookings of one day, one after the other: the one with the smallest number above `after`, or NULL if there are no more.
   What it points to is good until the next store_open, store_add, or store_cancel. */
const struct booking *store_next(const char *day, int after);

/* Make all changes last. Until then, they exist only in this run. False if that was not possible. */
bool store_save(void);

#endif

```

Read it as the contracts of Chapter 5. It says what a booking is, how to add, cancel, and find one. It does not say that there is an array, or a file, or in which order the bookings stand. And here is how `slot.c` uses it to print a day:

```c
static int list(const char *day) {
    const struct booking *b = NULL;
    while ((b = store_next(day, b ? b->id : 0)))
        printf("%3d  %s  %2d:%02d-%2d:%02d  %-8s %s\n", b->id, b->day, b->from / 60, b->from % 60, b->to / 60, b->to % 60, b->room, b->name);
    return 0;
}
```

Did the split change what the program does? We gave both versions the same 300 random commands, half of them nonsense. After each one, the output, the exit code, and the file were the same. That is good evidence, but look at what the test never reached: a full list, and a disk that refuses. There, a few messages of version 0.4 do differ. We wanted that, but a user should be told.

Then came the test of the border. We wrote a second `store`, in which the bookings are sorted by day. `slot.c` was not opened, and not even compiled again. The same 300 commands gave the same results. Adding 9,600 bookings and reading them all back took 0.38 seconds with the first store and 0.02 seconds with the second.

That is the purpose of a border: *you can change your mind on one side, and the other side does not notice.*

### Check yourself

1. The text says that `book` and `repeat` would be wrong with a sorted list. Why exactly?
2. Which decision does `store.h` still give away about the names of rooms?

<details><summary>Answers</summary>

1. They take the number of the *last* booking and add 1. In a list sorted by day, the last booking is the one on the latest day, and it may have a low number. The new number could be in use already.
2. That a room has at most 31 letters (`char room[32]`), and, through `store_word`, that not every text can be kept. The first is visible to the compiler. The second shows in the program's message, "one word of 1 to 31 letters". Section 6.4 returns to this.

</details>

## 6.2 How C builds a program from parts

### Compile, then link

C has no word for "module". It has files, and two programs that you usually start with one command.

The **compiler** translates one `.c` file into an **object file**, `.o`. It sees only this file and the headers it includes. When `slot.c` calls `store_add`, the compiler does not know the function. It knows only its declaration from `store.h`, so it can check the call, and leaves an open place: *here comes the address of `store_add`*. The **linker** then puts all object files together and fills the open places.

<figure>
<img src="../figures/fig6-2.svg" width="680" alt="slot.c and store.c both include store.h. The compiler makes slot.o with the open place store_add, and store.o which offers store_add. when.c becomes when.o. The linker joins the three object files into the program slot.">
<figcaption><b>Figure 6.2</b> From three files to one program. The header is read twice: by the compiler of the caller, and by the compiler of the module. This way, both must agree with it. The object files have open places (○) and offers (●).</figcaption>
</figure>

The tool `nm` lists both. This is `store.o`, with `T` for a function that others may use, `t` for one that only this file sees, `b` for a variable of this file only, and `U` for an open place. We have sorted the output and left out the addresses and a few helpers of the compiler:

```text
$ nm store.o
T  store_add, store_cancel, store_next, store_open, store_save, store_word
t  good, taken, valid
b  all, count
U  fclose, fopen, fprintf, fscanf, is_day, is_time, memcpy, overlap, strcmp, strcspn, strlen

```

The word `static` in front of a function or a variable makes the difference between `T` and `t`. It is the cheapest tool for borders that C has: *everything in a `.c` file is `static`, unless it stands in the header* (or is `main`).

### Three errors

If you know the two steps, you can read the errors.

But who offers `fopen`? The linker always adds the library of C, which has it.

**Undefined symbol.** An open place stays open. You forgot a file on the command line, or a name is spelled in two ways:

```text
$ cc -o slot slot.o when.o
Undefined symbols for architecture arm64:
  "_store_add", referenced from:
      _book in slot.o
      _repeat in slot.o
...
ld: symbol(s) not found for architecture arm64

```

**Duplicate symbol.** Two files offer the same name. It happens if both stores are linked at once, or if a function is written *into* a header that two files include.

**Implicit declaration.** This one comes from the compiler: you call a function that no header has declared. The header is missing at the top.

One more habit prevents trouble. A header may be included twice in the same file, by two other headers, and then `struct booking` would be defined twice. So each header begins with `#ifndef STORE_H` and `#define STORE_H`, with a name of its own, and ends with `#endif`. The second time, the compiler skips everything between. This is called an **include guard**.

### Not everything again

After a change in `when.c`, only `when.o` has to be made again. With three files, who cares? With 30,000, compiling all of them takes an hour. The tool **make** does the comparing. A file called `Makefile` says what is made from what:

```make
CC = cc
CFLAGS = -std=c17 -Wall -Wextra -g

slot: slot.o store.o when.o
	$(CC) $(CFLAGS) -o slot slot.o store.o when.o

slot.o: slot.c store.h when.h
store.o: store.c store.h when.h
when.o: when.c when.h

clean:
	rm -f slot *.o

```

`slot: slot.o store.o when.o` means: `slot` depends on these three. If one of them is newer than `slot`, run the command below. How to make a `.o` from a `.c`, `make` knows by itself. The lines with the headers matter most: if `store.h` changes, all files that include it must be compiled again. If you forget such a line, the program is built from parts that disagree about a struct. Then it crashes in ways that look like magic. Chapter 25 shows how real projects avoid writing these lines by hand.

The first `make` runs four commands. After a change in `when.c`, it runs two.

### Check yourself

1. `store_add` gets a new parameter. You change `store.c` and `slot.c`, but forget `store.h`. Who complains, and why? What if `store.c` did not include `store.h`?
2. You remove `static` from `taken` in `store.c`. Does anything break today? What may happen in a year?

<details><summary>Answers</summary>

1. The compiler, twice. In `store.c`, the definition contradicts the declaration in the header. In `slot.c`, the call has too many arguments. If `store.c` had its own copy of the struct instead of including the header, it would compile without a word. If `slot.c` had been forgotten as well, the linker would be happy, too, since it compares only names. The function would read an argument that nobody has passed. So each module includes its own header, first.
2. Nothing breaks today. In a year, another file may have a function called `taken`, and the linker complains. Or worse, somebody has declared and used yours, and now you cannot change it.

</details>

## 6.3 Where to put the border

### By steps

The most natural way to split a program is by what happens first, second, and third. `slot` reads a command, checks it, changes the list, writes the file, prints an answer. That would make five modules, one for each step. It looks tidy. But four of the five work on the same list.

In 1971, David Parnas compared two ways to split a small program, one that makes an alphabetical index of lines [1]. The first way followed the steps of the work, like a flowchart. Parnas called it typical for the time. The second way began with a list of *decisions that are difficult or likely to change*, and gave each module one of them to hide. Both programs would do the same. The difference appeared when Parnas asked what each change would cost. Moving the lines from memory to a disk, for example, touched every module of the first design, and one of the second.

Let us repeat this for `slot`, with five changes that could really come:

<figure>
<img src="../figures/fig6-3.svg" width="680" alt="Changes and the modules that they touch, cut by steps (read, check, change, write, print) and cut by decisions (slot, store, when). the list in memory is sorted by day: 4 and 1; names may have spaces: 2 and 2; days are written 2.3.2027: 5 and 3; quarter hours: 2 and 2; a new command: move a booking: 4 and 2">
<figcaption><b>Figure 6.3</b> Five possible changes, and the modules that each would touch. Left, the program is cut by steps. Right, it is cut by decisions. The order of the list touches four modules on the left and one on the right.</figcaption>
</figure>

Look at the other rows as well. Quarter hours touch two modules on both sides. A new command, "move a booking", needs a function in `store` and one in `slot`. *No border helps against every change.* You choose the ones that you expect.

The third row shows holes in our own border. How a day is written should be the secret of `when` alone. But the file of `store` is full of days in the old form, which must be converted. And in `slot.c`, `repeat` asks with `strcmp` whether a day is already past the last one. That works only because the year comes first in `2027-03-01`. So `slot` knows the form, too. `when.h` could offer `bool is_before(const char *day1, const char *day2)`, and this second hole would be closed.

### Secrets

So here is the rule of this chapter. **Give each module a secret.** Write it down in one sentence, before the code:

- `when`: how a day and a time are written and calculated.
- `store`: how bookings are kept, in memory and between two runs.
- `slot`: what people type, and what they read.

If you cannot name a secret, the module is only a pile of functions. If two modules have the same secret, both must change together, and the border runs through the wrong place. If the sentence needs the word "and" for two things that have nothing to do with each other, there may be two modules.

This idea is called **information hiding**. "Hiding" sounds unfriendly, as if someone wanted to keep others out. But it is a service. Whoever uses `store` has 6 functions to learn, and may forget the rest.

How do you know what will change? You do not. But you can ask four questions. What has changed before? The history in Chapter 10 will tell. What did we decide without being sure? What comes from outside, such as the format of another program, a law, or a device? And what differs between two customers? The wishes under "Not now" in Chapter 4 are good candidates, too.

### Check yourself

1. A program for a weather station has the modules `read_sensor`, `convert`, `average`, and `show`. All use an array of raw values between 0 and 1,023. A new sensor gives values up to 4,095. What must change? Propose a better border.
2. "Module `util`: helper functions." What is the secret?

<details><summary>Answers</summary>

1. Everything that knows the range: surely `convert`, probably `average` (sums may overflow), and `show` if it scales the picture. Better: a module `sensor` that gives degrees. Its secret is which device is used and what its numbers mean.
2. There is none. Such a module grows for years, and everything depends on it. Put each helper to the decision that it belongs to. A few that belong to none, such as "smaller of two numbers", may stay together.

</details>

## 6.4 What makes an interface good

### Deep and shallow

Here is another interface for the same bookings:

```c
int  store_count(void);
void store_set_count(int count);
struct booking *store_at(int place);
void store_read_file(void);
void store_write_file(void);
```

There is a header, the array is `static`, and nobody touches it directly. Still, it hides nothing. The caller must know that the bookings have places from 0, that a new one goes to the end, that canceling means moving the others, and that all checks are the caller's work. To sort the list by day, we would have to change all callers, as before.

John Ousterhout calls modules like this **shallow**, and good ones **deep** [2]. Compare two things: how much a user has to learn, and how much is done for it.

<figure>
<img src="../figures/fig6-4.svg" width="680" alt="Three rectangles. The shallow store: wide interface, little behind it. Our store: 6 functions, and behind them the array, the file, and the rules. Files of Unix: 5 calls, and behind them disks, caches, rights, devices.">
<figcaption><b>Figure 6.4</b> The width is what a caller must know, the height is what the module does alone. The shallow store has almost as much edge as content. The files of Unix have five basic calls, and behind them a whole world.</figcaption>
</figure>

**Evidence: opinion.** This is the judgment of an experienced designer, and many agree. Nobody has counted "depth" in many projects and compared it with the cost.

The most famous deep interface is that of files in Unix, described in 1974 [3]. A program needs little more than `open`, `read`, `write`, `close`, and one call to move to another place in the file. Behind them lie disks with blocks, caches, rights, and many different devices. A screen and a printer look like a file, too. So a program from 1974 that reads a file and writes text can, in principle, work with a disk that nobody could imagine then. That is why the pipes of Chapter 2 work.

### What still gives something away

A secret can leak without any line of code that looks wrong. When you check an interface, look for five kinds of leaks.

**Names and types.** `store_write_csv` tells the format. `FILE *store_file(void)` tells that there is a file.

**Order.** Does the caller have to call things in a certain order? `store_open` must come first. That is a small leak, and `store.h` says it. Could we do without? In the lab, you can let the module open itself at the first call.

**Time.** `store_next` returns a pointer into the inside of the module. How long is it good? "Until the next `store_add` or `store_cancel`." The second store frees its memory in `store_cancel`. A caller who keeps the pointer silently gets the wrong booking with the first store. With the second, anything can happen. If such a sentence is missing in a header, ask.

**Errors.** What can go wrong is part of the interface. `store_save` can fail, and returns that. If it stopped the program with a message, as `save` did in version 0.3.1, then `store` would also decide what the user sees, which is the secret of `slot`. The best error is one that cannot happen. `store_cancel` with an unknown number is no error, it answers "there was none".

**Behavior.** Remember Hyrum's law. The bookings of a day come in the order of their numbers, and `store.h` promises it. If it did not, somebody would rely on it anyway. We did it ourselves. In a first version of `slot.c`, `repeat` printed the first number of a series as "last number minus the count, plus 1". That is right with both stores. But `store.h` promises only that a new number is *higher* than all others, not that it is the next one. A reviewer found it, no test did.

<figure>
<img src="../figures/fig6-5.svg" width="680" alt="A pointer to booking 7 is kept, then 7 is canceled. In the first store, the places move: the pointer now shows booking 8. In the second store, the memory is given back: the pointer shows memory that belongs to nobody.">
<figcaption><b>Figure 6.5</b> The same mistake with two stores. A caller keeps the pointer to booking 7, then cancels it. In the first store, the place now holds booking 8. In the second, the memory has been given back.</figcaption>
</figure>

And one leak in version 0.4 is there on purpose. Names cannot have spaces, because of the form of the file. Ana sees that in a message. We could hide the cause, but not the effect. `store_word` is the honest solution: the caller can *ask* whether a text can be kept, without knowing why not. The message itself, "one word of 1 to 31 letters", stands in `slot.c`, and will have to change when the store does.

### Making the secret harder to break

With `static`, nobody can reach the array. But everybody can see the fields of `struct booking`. That is right here, since a booking *is* its fields. In other cases, one wants to give out a thing without showing its inside. C can do it. The header only says that a type exists:

```c
struct store;                                   /* what is inside stands only in store.c */
struct store *store_open(void);
int store_add(struct store *s, const struct booking *b);
```

A caller can hold a pointer to it and pass it on. If they write `s->count`, the compiler refuses, because it does not know any fields. This is called an **opaque type**. You have used something similar for a long time: nobody looks into a `FILE`, although some compilers would let you. There is a second gain here. The program can now have two stores at once, for example one for a test and one for real.

### Check yourself

1. What does a caller of `store_next` need to know to print a day? Could it be simpler?
2. A function `const char *last_error(void)` returns the text of the last error. Name two leaks.

<details><summary>Answers</summary>

1. That it begins with 0, passes the number of the last booking each time, stops at `NULL`, and must not keep the pointer. One could pass a function that is called for each booking. That is less to know about order and time, but more about C. A third way is to copy the bookings into an array of the caller, which then needs a size. Each has a price.
2. Time: the text is good only until the next error, or the next call. Order: the caller must ask right after the failed call, before another one succeeds or fails. With several threads, "the last" is not even clear.

</details>

## 6.5 Dependencies

### Coupling and cohesion

Module A **depends** on module B if A can become wrong because B changes. Usually that is so because A calls B or uses its types.

Two old words help to talk about it. They are from an article of 1974 by Wayne Stevens, Glenford Myers, and Larry Constantine [4]. **Coupling** is how strongly two modules depend on each other. **Cohesion** is how well the parts of one module belong together. The goal is low coupling between modules and high cohesion within one. You get both at once by the right border: things that change together stand together.

There are degrees of coupling. From harmless to dangerous:

| A and B are coupled by | example | what A must know |
|---|---|---|
| a call with simple values | `is_time(570)` | the contract |
| a shared struct | `struct booking` | the contract and all fields |
| a flag that controls the inside | `print(b, 3)`, 3 = "short, no day" | how B works |
| a shared variable that both change | `count` in version 0.3.1 | who changes it, and when |
| nothing that you can see | both know the form of the same file | that the other exists |

The last kind is the worst. No compiler and no linker will find it, and a search for a name helps only if you already know what to look for. In the lab, four functions share the knowledge of one file in this way.

### One arrow

Draw each module as a box and each dependency as an arrow. The picture says how far a change *can* spread: to everybody who depends on the changed module, and to those who depend on them.

<figure>
<img src="../figures/fig6-6.svg" width="680" alt="Six modules with their arrows, without and with an arrow from store to mail, and below the table of who is hit by a change in whom: 18 of 36 squares, then 24 of 36.">
<figcaption><b>Figure 6.6</b> A larger <code>slot</code> as it could be next year. The tables show who can be hit (row) by a change in whom (column), directly or through others. One new arrow, from <code>store</code> to <code>mail</code>, closes a cycle, and the share of filled squares rises from 50% to 67%.</figcaption>
</figure>

Somebody had a small wish: "send a mail whenever something is saved". The shortest way is a call in `store_save`. But now `store` depends on `mail`, `mail` on `book`, and `book` on `store`. These three form a **cycle**. You cannot understand, test, or build one of them without the other two. To use `store` in another program, you must take the mail with it.

The way out is to remove this arrow and let somebody above do both. `ui` calls first `book` and then `mail`: one more arrow, but it points down like the others. (If `book` itself called `mail`, there would be a new cycle, because `mail` already needs `book`.) Or `store` accepts a function that it calls after saving, and does not know what that function does. Chapter 18 shows this. The rule in short: *arrows point from what changes often to what changes seldom, and never in a circle.*

### Check yourself

1. In Figure 6.6, calculate the share by hand for the picture without the new arrow: how many modules can be hit by a change in each one? (Count the module itself.)
2. Two programs of different teams read the same table of a database. Which kind of coupling is it?

<details><summary>Answers</summary>

1. By a change in `ui`: 1 (itself), `mail`: 1, `report`: 2 (`report`, `ui`), `book`: 3 (`book`, `ui`, `mail`), `store`: 5 (all but `when`), `when`: 6. Sum 18 of 36, that is 50%.
2. The last one: both know the form of the same data, and neither sees the other. If one team renames a column, the other finds out at night. Many companies forbid it for this reason: only one program may touch a table, and all others ask that program.

</details>

## 6.6 What we know about it

### A large program that was rebuilt

Is it possible to measure whether a program has good borders? Alan MacCormack, John Rusnak, and Carliss Baldwin took the source files of large programs, collected all calls between them, and calculated the share of Figure 6.6, for all pairs of files [5]. They call it the **propagation cost**: how large a part of the files can a change in one file reach, on average?

In 1998, the company Netscape published the code of its web browser, as the project Mozilla. Volunteers were expected to help, and few came. One reason was that the code was hard to work on in pieces. In the fall of that year, a small team rebuilt its structure and removed a third of the files:

<figure>
<img src="../figures/fig6-7.svg" width="680" alt="Propagation cost: Mozilla in April 1998 17.35 percent, Linux 2.1.105 5.82 percent, Mozilla in December 1998 after the redesign 2.78 percent.">
<figcaption><b>Figure 6.7</b> The propagation cost of three programs of similar size, about 1,500 to 1,700 files. Before the redesign, a change in a file of Mozilla could reach 17.35% of all files on average, about 290 of them. Afterward, it was 2.78%, about 40.</figcaption>
</figure>

Structure is not fate: a few people could change it within months. And Linux, built by people all over the world, had a third of the cost of a program that one company had built in one place. The authors suspect that such a team *needs* better borders, since its members cannot talk all day.

**Evidence: medium.** The numbers are exact, but they are about a few programs. And they measure how far a change *could* reach, not what it did cost.

### Do dependencies cause faults?

Marcelo Cataldo and others studied two products of two companies, over several releases, and asked which files later had faults that customers reported [6]. They compared three kinds of dependencies. Calls and shared data between files explained little. Much more was explained by *changes together*: with how many other files had this file been changed for the same task, whether or not one called the other? When a file had about 2.7 times as many such partners, the odds of a fault were about 2.3 times as high. (Odds are the chance that something happens, divided by the chance that it does not. If 10 of 100 files have faults, the odds are 10 to 90. With 2.3 times these odds, it is about 20 of 100.) How the work was divided between people also counted.

**Evidence: medium.** Two companies with different products, the same result, and a large effect. But it was observed, not tried: files with a difficult job may be both changed with others and faulty.

This fits our table. The dependencies that hurt most are those that you cannot see in the code. The history of changes shows them. You will search for them in Chapter 34.

What about the number of calls that one can see? Since the 1990s, tools have counted "coupling" for each class of a program, and many studies found more faults where it is high. But large classes have more of everything: more calls and more faults. A study from 2021 checked again how much of the connection is due to size [7]. For coupling, size explained part of it in 13 of 23 cases. For other numbers, it varied even more.

**Evidence: disputed.** So do not set a limit such as "at most 10 dependencies" and expect fewer faults from it.

### Check yourself

1. A tool shows that the propagation cost has dropped from 20% to 10% after a year. Your colleague says that changes are now twice as cheap. What do you answer?

<details><summary>Answer</summary>

The number says how far a change can reach, if everything that depends on a file is really hit. Most changes stay inside. If the costly changes of last year crossed borders that are still there, nothing has become cheaper. Also, the share drops by itself when many new files are added that nothing depends on. Better compare real changes: how many files did each one touch before and after?

</details>

## 6.7 What a border costs

### Four prices

**Time to run.** A call into another file cannot be optimized by a compiler that sees only one file. We asked `overlap` 500 million times. From another file, each question took 1.4 nanoseconds. When the compiler was allowed to look into all files at link time (`-flto`), it was 0.4 nanoseconds. A nanosecond is nothing if a function does real work. It matters in the inner loop of a video player. Parnas saw this problem already in 1971, and hoped for tools that remove the call. Today they exist.

**Code to write and read.** `slot` had 189 lines in one file. It has 263 in six files, because of headers, comments, and includes. Whoever reads it for the first time has to jump between files.

**A wrong border is worse than none.** Suppose we had expected that days are written differently in other countries, and had built a border for that. The wish never comes. Instead comes "bookings after midnight", and the border between days runs right through the middle of it. Now every change has to climb over a wall that protects nothing.

**It hides from you, too.** If `store_next` looks through the whole list for each booking, then printing a long day is slow, and the header does not tell. Then the speed belongs into the contract.

<figure>
<img src="../figures/fig6-8.svg" width="680" alt="Hours spent after 0 to 5 changes. Without the border: 8 hours for each change, 40 after five. With it: 12 hours at the start and 2 for each, 22 after five. They meet at 2 changes and 16 hours.">
<figcaption><b>Figure 6.8</b> When does a border pay? Suppose that a change without it costs 8 hours, with it 2, and that building it costs 12 hours. After the second change, both are equal. If only one such change ever comes, the border was a loss of 6 hours.</figcaption>
</figure>

### So when?

The numbers in Figure 6.8 are invented, but the calculation is real, and it gives simple advice. Do not build borders for changes that you can only imagine. Build one when

- the second change of the same kind has come, because then the third is likely;
- something is hard to undo later: a file format, an interface that strangers use;
- a part must be replaced in tests, such as the clock, the network, or the disk (Chapter 7);
- two people want to work at the same time without waiting for each other.

A cheap middle way is to keep things *ready*: one file, but with short functions and few places that know a decision. Splitting such a file later takes an hour. We did it with `slot`.

### Check yourself

1. In Figure 6.8, the border is wrong, and each change now costs 10 hours instead of 8. What do you lose after 5 changes?

<details><summary>Answer</summary>

12 hours for building it and 5 × 2 = 10 hours for climbing over it, so 22 hours. Removing it costs time as well, and is usually still right. Few teams do it, because a border looks like order.

</details>

## 6.8 From 1971 to today

### In the languages

<figure>
<img src="../figures/fig6-9.svg" width="680" alt="1971 Parnas: hide decisions. 1974 coupling and cohesion. Around 1980 Modula-2 and Ada: modules in the language. 2017 modules in Java. 2020 modules in C++, and Shopify's Packwerk checks arrows in a program of 2.8 million lines.">
<figcaption><b>Figure 6.9</b> The same idea at three sizes. In 1971, it was about a program of one person. Later, languages got words for it. Today, the same questions are asked about services and teams.</figcaption>
</figure>

Parnas had only a rule. Then languages took it up. Modula-2 in the late 1970s and Ada in the early 1980s had a word for modules, with an interface that the compiler checks. In many languages since then, such as C++ and Java, one writes `private` in front of what others should not see. In others, it is the other way around, and one marks what they *may* see. Java got modules above its packages in 2017, C++ in 2020. The compiler can check that nobody touches the inside. It cannot check that the border is in the right place.

At a larger size, a module can be a program of its own, a **service**, with calls through the network. The border is then strong, since nobody can read the memory of another program. (If both use the same table of a database, the shortcut is back, see Section 6.5.) The price is, too: a call takes about a million times longer and can fail halfway. Chapter 19 weighs this.

### In a large company

Shopify builds software for online shops. In 2020, the company described its main program: 2.8 million lines of Ruby in one piece [8]. Instead of cutting it into services, it wanted borders *inside* the program. Its engineers sorted thousands of files into a few dozen components, such as "Checkouts" and "Delivery", and gave each a public interface. Then they measured the arrows. Every component depended on more than half of all others.

So in 2020 they published a tool, Packwerk. Each part declares on which others it may depend, and the tool reports new forbidden arrows before a change is accepted. It sees only those that stand in the text of the program. In 2024, the team looked back [9]. Three of its lessons fit this chapter well:

- Sorting files by *names* of the business is not the same as cutting by how the code works. A setting that says whether a shop is a fraud went into "billing", because of its name. Many other parts needed it, and billing was the wrong place.
- The tool could also check that others call only the public functions. People liked this check, because it is simple, and wrote public functions around everything. The forbidden arrows stayed. Shopify removed the check.
- A list of thousands of forbidden arrows does not tell you how to fix one.

One company reports about itself here: experience, not proof.

An opposite case is Linux. Its interface to programs is kept stable for decades. But *inside* the kernel, there is no stable interface, and the developers explain why they refuse one [10]. If the inside were promised to strangers, it could never be improved. So the border that is promised lies where strangers are.

<figure>
<img src="../figures/fig6-10.svg" width="680" alt="Three layers: programs of strangers, the kernel, and drivers in the same source tree. The border between programs and kernel, the system calls, is stable. The border between kernel and drivers may change with every version.">
<figcaption><b>Figure 6.10</b> Two borders of Linux. The upper one is promised to everybody and stays for decades. The lower one can change with every version, and whoever changes it repairs both sides.</figcaption>
</figure>

### What a machine may do here

Splitting a file along a border that you have drawn is good work for a coding agent. It is long, dull, and can be checked: the program must behave as before. Give it the header with the contracts, and demand that the old and the new version answer thousands of random commands in the same way. You can also ask for *all* places that know a decision. Agents search patiently, but check the count with a tool.

Keep the choice of the border. A model proposes what is common in the programs it has seen, often by steps or by names: `utils`, `helpers`, `manager`. It does not know what Ana will want next year. And watch for quiet shortcuts. An agent that needs a value will gladly make a `static` variable public, or add an arrow from `store` to `mail`, because its task then works. A script that lists the allowed arrows, as in Chapter 19, stops this better than a sentence in the task.

### Limits

Some decisions cannot be hidden, because they touch everything by nature: that several users work at the same time, that a call can fail, how fast it must be, who may see what. You will not find a module `security`. Such things need a decision for the whole program, early. Part V begins with them.

## Summary

- A decision is known by every function that would be wrong if it changed. Count them.
- A module has a secret, an interface, and an implementation. Name the secret in one sentence.
- Cut by decisions that may change, not by the steps of the work.
- In C: contracts in the header, `static` for everything else, and a linker that knows only names.
- A good interface is small compared with what it does. Look for leaks in names, order, time, errors, and behavior.
- Arrows point to what changes seldom, and never in a circle. The most dangerous dependencies are not visible in the code.
- A border costs time and lines. Build it for the second change of a kind, not for one that you only imagine.

## Lab 6. Change your mind

`lend` keeps track of who has borrowed which tool of the community center. It works, but four functions know the form of its file, and "Ana Lin" with a space breaks it. You give the program a border, and then a second store with another file. It takes about 100 minutes. Download [lab-06.zip](https://leorium.com/software-engineering/downloads/lab-06.zip) and run `sh run.sh`. 6 of 24 checks pass before you start.

1. **The secret** (10 minutes). Write one sentence for `store` and one for `lend`. Mark all lines of `lend.c` that know something about the file.
2. **The interface** (25 minutes). Write `store.h`: functions and contracts, no code. You decide what they are called. Think about errors: what if the disk is full, or a name cannot be kept?
3. **`store.c`** (25 minutes). Move the old form of the file behind your interface. Files from yesterday must still work.
4. **`store2.c`** (30 minutes). The same interface with a new form, in which spaces, quotes, and commas survive. The test links the *same* `lend.o` with it. If you want to change `lend.c` now, your interface has a leak. Find it.
5. **Look back** (10 minutes). Read `solution/store.h`. What does it give away that yours hides, and what is the other way around?

<details><summary>Hints</summary>

- Begin with what `lend.c` would *like* to say: is this tool out? who has it? add this loan, remove it, give me all loans one by one.
- Who decides whether a name with a space is allowed? Not `lend.c`: with the second store it is.
- If writing fails in the middle, the old file must still be there. Write a new file and rename it, as `back` does already, but check each step.
- `nm build/lend.o` shows what `lend.c` still uses from outside.

</details>

## Quiz 6

Work on paper. Plan 60 minutes.

1. Name the secret of each: (a) `printf`, (b) the calendar module `when`, (c) a web browser's module for passwords.
2. The linker says `undefined symbol: store_ad`. Give two possible causes. Can the compiler have warned before?
3. You add a field `phone` to `struct booking` in `store.h`. Which of the three `.c` files must be compiled again, and which must be changed? What happens if `make` does not know that `slot.o` depends on `store.h`?
4. **Compare.** A module for the state of a game offers (a) `get_x`, `set_x`, `get_y`, `set_y`, `get_lives`, `set_lives`, or (b) `move(direction)` and `hit()`. Which one keeps "a player with 0 lives does not move" true, and at what price?
5. **Find the leaks.** `/* Returns the row of the customers.csv table, or -1. Call parse_all() first. Do not free. */ char **find_customer(int row);` Find at least four.
6. **Calculate.** Five modules in a chain: A → B → C → D → E, each calls the next. What is the propagation cost, with each module counted itself? And if E also calls A?
7. **Break-even.** A border costs 20 hours. Each change of this kind takes 6 hours without and 1 hour with it. You expect such a change with a chance of 50% in each half year. After how many years does it pay, on average?
8. **Design.** `slot` should also run on the web, with the same bookings. Name the modules, the secret of each, and draw the arrows. Which existing file changes?
9. **Judge.** "We split the program into 12 services, so now the parts are independent." After the split, most features need changes in 5 services, and these must be released together. What has happened?
10. **Find the flaw.** "Our tool shows that classes with more than 10 dependencies have three times as many faults. So we split all these classes, and will have a third of the faults."
11. Section 6.2 says that a linker compares only names. Construct a case in which a wrong program is linked without an error, and say which habit would have prevented it.
12. **Refute or defend.** "Good modules never need to change their interface."

<details><summary>Answers</summary>

1. For example. (a) How numbers become letters, and how they are collected before they reach the screen. (b) How a day is written, how long months are, and how a time is counted. (c) Where and how passwords are kept safe, and what checks who may read them.

2. The name is misspelled in a call *and* somewhere declared like that, or the file that defines it is missing. If it is only misspelled in the call, the compiler has already complained that the function is not declared. Since C99 that is not allowed, but old compilers only warned.

3. All that include `store.h` must be compiled again: `slot.c` and `store.c`. `when.c` does not. `store.c` must change, since it writes the file, and `slot.c`, since somebody has to type the number. If `make` does not know, the danger comes when you change `store.h` and `store.c` first and try whether all still works. `slot.o` is not made again and has the old size of the struct. It passes a smaller booking than `store.o` reads. The program compiles, links, and reads memory that is not its own.

4. (b). With (a), each caller must remember the rule, and one forgets it. The price of (b): every new action needs a new function in the module, and a test that wants a player in a certain place has to walk there, or gets a special function.

5. The file and its format (`customers.csv`). A customer is known by a row, so the row is known, too, and changes when the file is sorted. An order of calls (`parse_all` first). All fields are texts, in the order of the columns. "Do not free" says something about time, but not how long the result is good. -1 as an error for a function that returns a pointer is unusual. A caller will test for `NULL` and miss it.

6. A change in E can hit all 5, in D 4, C 3, B 2, A 1: 15 of 25, so 60%. With E → A, everybody depends on everybody: 25 of 25, 100%.

7. Each change saves 5 hours. One comes every year on average, so 5 hours a year, and 20 hours are back after 4 years. If you are not sure that the program will live for four years, wait for the first change.

8. For example: `rules` or `store` as now (how bookings are kept), `when` (as now), `slot` (typed commands), `web` (what comes from the browser, and how pages look). Arrows: `slot` → `store`, `when`, and `web` → `store`, `when`. None between `slot` and `web`. No existing file must change for the arrows. But two programs may now save at the same time, and that touches the promise of `store_open` and `store_save`. A border does not hide this, see "Limits".

9. The borders are in the wrong places: things that change together lie in five parts. The coupling is the same as before, but now each call goes through the network, and each change needs five releases in the right order. This is sometimes called a distributed monolith.

10. Three flaws. Large classes have more dependencies *and* more faults, so size may explain it. If a class is cut in two, the faults are cut in two as well, but their sum stays the same. And the parts now depend on each other, so there are new dependencies. An observation does not tell what a treatment will do.

11. File `a.c` declares by hand `int area(int w, int h);`. File `b.c` defines `double area(double w, double h)`. Each file compiles, the name is the same, and the linker is content. The result is nonsense. If the declaration stands only in `b.h`, and both files include it, the compiler sees the contradiction.

12. Defend in part: if a hidden decision changes, the interface stays, that is what it is for. Refute: an interface also says what the module is good for, and when the wish itself changes, it must grow. `store` needs a new function for "move a booking". A team that is proud of never changing an interface soon has callers who build around it.

If you missed question 2, 3, or 11, reread Section 6.2. For 1, 7, and 8, reread 6.3 and 6.7; for 4 and 5, 6.4; for 6 and 9, 6.5; and for 10, 6.6.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| module | 模組 | linker | 連結器 |
| interface | 介面 | object file | 目的檔 |
| implementation | 實作 | symbol | 符號 |
| information hiding | 資訊隱藏 | include guard | 標頭檔保護 |
| coupling | 耦合 | opaque type | 不透明型別 |
| cohesion | 內聚 | dependency | 相依性 |
| cycle | 循環 | propagation cost | 傳播成本 |

## References

1. David L. Parnas, ["On the Criteria to Be Used in Decomposing Systems into Modules"](https://prl.khoury.northeastern.edu/img/p-tr-1971.pdf), Carnegie Mellon University, 1971. In *Communications of the ACM* 15(12), 1972, pp. 1053–1058.
2. John Ousterhout, *A Philosophy of Software Design*, 2nd edition, 2021, Chapter 4.
3. Dennis M. Ritchie and Ken Thompson, ["The UNIX Time-Sharing System"](https://dsf.berkeley.edu/cs262/unix.pdf), *Communications of the ACM* 17(7), 1974, Section 3.
4. Wayne P. Stevens, Glenford J. Myers, and Larry L. Constantine, "Structured Design", *IBM Systems Journal* 13(2), 1974, pp. 115–139.
5. Alan MacCormack, John Rusnak, and Carliss Baldwin, ["Exploring the Structure of Complex Software Designs"](https://www.hbs.edu/ris/Publication%20Files/05-016.pdf), working paper, tables 1 to 3. In *Management Science* 52(7), 2006, pp. 1015–1030.
6. Marcelo Cataldo, Audris Mockus, Jeffrey A. Roberts, and James D. Herbsleb, ["Software Dependencies, Work Dependencies, and Their Impact on Failures"](https://herbsleb.org/web-pubs/pdfs/cataldo-software-2009.pdf), *IEEE Transactions on Software Engineering* 35(6), 2009, pp. 864–878.
7. Amjed Tahir and others, ["Does class size matter?"](https://arxiv.org/pdf/2106.04687), *Empirical Software Engineering*, 2021.
8. ["Under Deconstruction: The State of Shopify's Monolith"](https://shopify.engineering/shopify-monolith), Shopify, 2020.
9. Gannon McGibbon, Chris Salzberg, and others, ["A Packwerk Retrospective"](https://railsatscale.com/2024-01-26-a-packwerk-retrospective/), January 26, 2024.
10. ["The Linux Kernel Driver Interface"](https://www.kernel.org/doc/html/latest/process/stable-api-nonsense.html), read on December 24, 2026.
