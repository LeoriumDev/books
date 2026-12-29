# Chapter 18. Design patterns and models

Lou calls Ana. "My group stood before a locked door. The booking was moved to Thursday, and nobody told us." Mina looks at the program that will send messages to the groups. Who books gets a mail. Who cancels gets a mail. Who moves a booking gets nothing:

```c
static void book(const struct booking *b) {
    /* ... keep the booking ... */
    draw_screen(b);
    write_log(b, "booked");
    send_mail(b, "booked");
}

static void cancel(const struct booking *b) {
    /* ... take the booking out ... */
    draw_screen(b);
    write_log(b, "canceled");
    send_mail(b, "canceled");
}

static void move(const struct booking *b) {
    /* ... change the booking ... */
    draw_screen(b);
    write_log(b, "moved");
}
```

Nobody decided that. Somebody added the mail in two places, and there were three. In a list of thirty commands, with five parts that want to know about each change, this will happen again.

Programmers have met this problem many times, and it has a known solution with a name. This chapter is about such solutions. They are called design patterns. It is also about their price, because a known solution to a problem that you do not have is only more code. In the second half you use drawings, which are the other old help for design: which drawing answers which question, and how you keep it from telling lies.

By the end you should be able to:

- replace a repeated list of calls by a list of listeners, and say what you pay for it;
- replace ifs that grow by a table, and say when the ifs are better;
- explain what a design pattern is, and judge whether one is worth it here;
- draw the states of a thing, find the arrows that must not exist, and test code against the drawing;
- choose between a state diagram, a sequence diagram, and boxes with arrows.

You need modules and interfaces (Chapter 6) and the idea of a function pointer (Section 11.3). We repeat the second one here.

## 18.1 Who must be told?

### The problem in numbers

Three commands change a booking: `book`, `cancel`, and `move`. Three parts want to know: the screen at the door, the log, and the mail. That makes 3 × 3 = 9 calls. Eight are there.

<figure>
<img src="../figures/fig18-1.svg" width="680" alt="Three commands, book, cancel, and move, each with arrows to draw_screen, write_log, and send_mail. The arrow from move to send_mail is missing.">
<figcaption><b>Figure 18.1</b> Every command knows every part that wants to be told. With 3 and 3 there are 9 connections, and one was forgotten.</figcaption>
</figure>

A fourth part, for example a calendar, needs a new line in every command: 3 lines in 3 places. A fourth command must remember all parts. In general, *c* commands and *p* parts need *c* × *p* calls. With thirty commands and five parts, that is 150.

There is a second problem. Look at the direction of the arrows. `book` is the core of the program, and now it depends on mail. Whoever wants to test `book` needs something that takes the mail (Chapter 6).

### Turn it around

The commands should only say: "something has happened". And whoever wants to know should ask to be told. So we put a small module between them. It keeps a list, and it has two functions. One puts somebody on the list. The other tells everybody on it.

<figure>
<img src="../figures/fig18-2.svg" width="680" alt="The three commands each point to events_tell. From there, arrows lead to draw_screen, write_log, and send_mail.">
<figcaption><b>Figure 18.2</b> The same program with a list in the middle. 3 + 3 = 6 connections, and no command knows who is listening.</figcaption>
</figure>

What stands in this list? Functions. In C, the name of a function without parentheses is its address, and a variable can hold it. Such a variable is a **function pointer**. You have used one if you have ever called `qsort`: you give it your function for comparing. This is the type for our list:

```c
/* A function that wants to be called after each change. `data` is what it gave to events_add. */
typedef void listener(const struct booking *b, const char *what, void *data);
```

Read it from the middle: `listener` is a function that takes a booking, a word, and a pointer called `data`, and returns nothing. With this type, `listener *f` is a pointer to such a function, and `f(b, what, data)` calls it.

The module itself is short:

```c
static struct { listener *f; void *data; } all[10];
static int count;

bool events_add(listener *f, void *data) {
    if (count == 10) return false;
    all[count].f = f;
    all[count++].data = data;
    return true;
}

void events_tell(const struct booking *b, const char *what) {
    for (int i = 0; i < count; i++) all[i].f(b, what, all[i].data);
}
```

And this is what is left of the commands. The list is filled once, at the start of the program:

```c
static void book(const struct booking *b)   { /* ... */ events_tell(b, "booked"); }
static void cancel(const struct booking *b) { /* ... */ events_tell(b, "canceled"); }
static void move(const struct booking *b)   { /* ... */ events_tell(b, "moved"); }

static void draw_screen(const struct booking *b, const char *what, void *data) { (void)what; (void)data; printf("  screen: %s changes\n", b->room); }
static void write_log(const struct booking *b, const char *what, void *data) { fprintf(data, "  log: %d %s\n", b->id, what); }
static void send_mail(const struct booking *b, const char *what, void *data) { (void)data; printf("  mail to %s: %s\n", b->name, what); }

int main(void) {
    events_add(draw_screen, NULL);
    events_add(write_log, stdout);
    events_add(send_mail, NULL);
```

Now `move` sends a mail, without anybody having thought about it. A calendar would be one more function and one more line in `main`. No command changes.

### Why there is a `data`

The log wants to write into a file, and the screen does not need one. How does `write_log` learn which file? The module `events` knows nothing about files, and it should not. So each listener may leave a pointer when it signs up, and it gets the same pointer back with every call. The module carries it around without looking inside. Its type is `void *`, "a pointer to something".

<figure>
<img src="../figures/fig18-3.svg" width="680" alt="The array all. Entry 0: f points to draw_screen, data is NULL. Entry 1: f points to write_log, data points to stdout. Entry 2: f points to send_mail, data is NULL. count is 3.">
<figcaption><b>Figure 18.3</b> The list in memory after three calls of <code>events_add</code>. Each entry has two pointers: what to call, and what to give back to it.</figcaption>
</figure>

A function that you give to somebody else, so that it is called later, is a **callback**. Nearly every C library with callbacks has this second pointer. If one does not have it, the callback can only reach its data through global variables. `qsort` is such a case.

The compiler cannot help you here. If you sign up `write_log` with the address of a number instead of a file, it says nothing, because a pointer to any kind of data fits to `void *`. The program will probably crash at the first event.

### What it costs

You have won something and paid for it:

- **The path is harder to follow.** Before, you read `book` and saw what happens. Now you see `events_tell`, and "go to the definition" leads into a loop that calls `all[i].f`. To find out who is called, you must search for `events_add` (Chapter 11).
- **The order is hidden.** Listeners are called in the order in which they signed up. If the mail must come after the log, this rule stands nowhere, or only in the order of lines in `main`.
- **The list can change while you go through it.** What happens if a listener takes itself off the list during a call? In a simple loop, the entries behind it move up, and the next one is missed. Our small module avoids the question: nobody can leave. The lab does not.
- **One slow listener makes everybody wait.** If sending a mail takes three seconds, `book` takes three seconds. Is the booking gone if the mail fails? You must decide.

The Linux kernel has had this mechanism for many years, under the name *notifier chains* [1]. The comment at the beginning gives our reason: without it there would be fixed lists of calls, and parts that are loaded later could not get in. And it has our problems, too. There are four kinds. They differ, among other things, in whether a listener may wait and in who protects the list. For three of them it says that a listener must not sign off from inside the call.

### Check yourself

1. A program has 12 commands and 4 parts that want to know. How many calls are there without a list? How many connections with one?
2. The screen at the door should only be drawn anew if the blue room changes. Where do you put this rule: into `events_tell`, or into `draw_screen`?
3. Why is `write_log` in the second program allowed to use `data` as a `FILE *` without a check?

<details><summary>Answers</summary>

1. 48 and 16.
2. Into `draw_screen`. Only this listener has the wish. In `events_tell`, the rule would hold for all, and the module would have to know about rooms and screens.
3. Because the same person who wrote `write_log` also wrote the line `events_add(write_log, stdout)`. The two belong together. This is a contract that only a comment can hold, not the compiler.

</details>

## 18.2 A solution with a name

### Four parts

What we built is called the **Observer** pattern. A **design pattern** is a solution to a design problem that has proven itself again and again, written down so that others can use it. The description has four parts: a name, the problem, the solution, and the consequences.

<figure>
<img src="../figures/fig18-4.svg" width="680" alt="Name: Observer. Problem: several parts must be told about each change, and there will be more. Solution: a list of functions; whoever wants to know signs up. Consequences: new listeners cost one line; the path is harder to follow, the order is hidden.">
<figcaption><b>Figure 18.4</b> The four parts of a pattern, for the Observer. If you know only the third part, you know the code and not the pattern.</figcaption>
</figure>

A pattern is not a library. You do not install it, you write it again, a little different each time. The **name** is perhaps the most useful part. "Let us make the screen an observer of the bookings" is a whole design in one sentence, if all in the room know the word.

### Where it comes from

The idea comes from building houses. In 1977 the architect Christopher Alexander and his colleagues published 253 patterns for towns, houses, and rooms, for example that people like rooms with light from two sides. Ten years later, programmers took over the form. In 1994, Erich Gamma, Richard Helm, Ralph Johnson, and John Vlissides collected 23 patterns that they had seen in several real programs [2]. Their book was a great success, and the four are often called the Gang of Four.

The book is about languages with objects, such as C++ and Smalltalk. Do the patterns exist in C? Some of them have been in your programs for a long time:

| pattern | the problem | in C | you have seen it |
|---|---|---|---|
| **Observer** | several parts want to know about a change | a list of function pointers | `events`, Section 18.1 |
| **Strategy** | one step differs, the rest is the same | a function pointer as a parameter | the comparison for `qsort` |
| **Facade** | a complicated inside needs a simple front | a header with few functions | `store.h`, Chapter 6 |
| **Adapter** | a part fits, but its interface does not | a small function that translates | the comparison for `qsort`, if it only turns two `void *` into bookings and calls your `compare_bookings` |
| **Decorator** | something is to be added before or after, without a change inside | a function with the same interface that calls the first one | a `malloc` that counts, and then calls the real one |
| **State** | the behavior depends on what happened before | one table of functions for each state; often a simple `enum` is enough | Section 18.5 has the simple form |
| **Singleton** | there must be exactly one of it | a `static` variable in a module | `all` in `events.c` |

The last one deserves a warning. A Singleton is a global variable with a good name, and it has the problems of a global variable: tests influence each other, and a second one is impossible, although one day you will want two. One of the four authors said in an interview 15 years later that he would drop it, because its use is nearly always a sign of a design problem [3].

### Some patterns disappear

In 1996, Peter Norvig went through the 23 patterns and asked how they look in languages in which functions and types are ordinary values, such as Lisp [4]. His count: compared with C++, 16 of the 23 become simpler or invisible, for at least some of their uses. For four of them, the reason is the functions: a Strategy is then only a function that you pass. No class, no diagram, no name.

<figure>
<img src="../figures/fig18-5.svg" width="680" alt="23 patterns: 6 become simpler because types are values, 4 because functions are values, 6 because of other parts of the language, and 7 stay.">
<figcaption><b>Figure 18.5</b> Why 16 patterns become simpler, by Norvig's count of 1996. Seven stay as they are.</figcaption>
</figure>

This has continued. In many languages of today, "call this for every element" is a loop in the language, and functions can be passed everywhere. So a pattern also says something about the language: it shows a place where people must write by hand what they mean. Do not carry the C++ form of 1994 into a language that does not need it.

### Check yourself

1. A colleague describes: "We have a function `log_and_save`. It has the same parameters as `save`, writes a line, and calls `save`." Which pattern is it?
2. Why is it not enough to know the solution part of a pattern?
3. Somebody says that a program with 15 patterns is well designed. What do you ask?

<details><summary>Answers</summary>

1. A Decorator: the same interface, something added, and the work goes to the first function.
2. Then you cannot say whether you have the problem, nor what you pay. You would use it where it fits by its shape and not by its reason.
3. Which problem each of them solves, and what the next three changes cost with it and without it.

</details>

## 18.3 Ifs or a table?

### Prices that grow

The second growing pain is about money. A guest pays 12 euros for an hour in the blue room and 8 in the green one. Then youth groups got half the price. Members pay nothing:

```c
static int price_ifs(const char *kind, const char *room, int hours) {
    if (strcmp(kind, "guest") == 0) {
        if (strcmp(room, "blue") == 0) return 12 * hours;
        else return 8 * hours;
    } else if (strcmp(kind, "youth") == 0) {
        if (strcmp(room, "blue") == 0) return 6 * hours;
        else return 4 * hours;
    } else return 0;
}
```

This is easy to read. But look at the kinds of statements in it. There are six facts, "a guest pays 12 in the blue room", and they are wrapped in decisions. The next wish of Ana will probably be another fact. Facts belong in data:

```c
static const struct { const char *kind, *room; int euros; } prices[] = {
    {"guest", "blue", 12}, {"guest", "green", 8},
    {"youth", "blue", 6},  {"youth", "green", 4},
    {"member", "blue", 0}, {"member", "green", 0},
};

/* Returns -1 if there is no price. */
static int price_table(const char *kind, const char *room, int hours) {
    for (size_t i = 0; i < sizeof prices / sizeof prices[0]; i++)
        if (strcmp(prices[i].kind, kind) == 0 && strcmp(prices[i].room, room) == 0) return prices[i].euros * hours;
    return -1;
}
```

<figure>
<img src="../figures/fig18-6.svg" width="680" alt="On the left a tree of decisions: guest? then blue? 12 else 8; youth? then blue? 6 else 4; else 0. On the right a table with six rows: guest blue 12, guest green 8, youth blue 6, youth green 4, member blue 0, member green 0.">
<figcaption><b>Figure 18.6</b> The same six facts. On the left you go through decisions to find one. On the right you look for a row, and a missing row is noticed.</figcaption>
</figure>

Do both do the same? For the right questions, yes. We also asked for a room and a kind that do not exist:

```text
kind    room     ifs  table   (3 hours)
guest   blue      36     36
guest   green     24     24
guest   red       24     -1
youth   blue      18     18
youth   green     12     12
youth   red       12     -1
member  blue       0      0
member  green      0      0
member  red        0     -1
gest    blue       0     -1
gest    green      0     -1
gest    red        0     -1

```

Look at the last three lines. Somebody has typed `gest`, and with the ifs the group pays nothing. The red room does not exist, and it costs 24 euros. Each `else` was meant as "the other one" and means "everything else in the world". The table says −1: I have no price for that. You could repair the ifs. But with the table, the question "what is missing?" is one that you can see.

### When a table is not enough

"The choir never pays for more than two hours in the hall." This is no number, it is a calculation. Three ways:

1. Give the table another column, "most hours". That is good if more such rules will come.
2. Give it a column with a function pointer. It is `NULL` for nearly all rows, and one row has its own function. That is a Strategy inside a table.
3. Write an `if` before the table is asked. For exactly one exception that is honest and short.

If every row gets its own function for its price, then the table has won nothing. You have ifs again, in a form that is harder to read. And if you invent more and more columns, for days of the week, for "except", and for "but not in July", then you are building a small programming language without a debugger. Stop before that.

### The next change decides

How do you choose? Not by beauty. Ask what will probably come next, and count what it costs in both designs:

| the next wish | with ifs | with the table |
|---|---|---|
| the youth price rises by one euro | 2 numbers, in the right branches | 2 numbers |
| bands get their own price | a new branch, and you must find its place | 2 rows |
| Ana wants to change prices herself | impossible | the table can come from a file |
| on Sundays all costs double | five `return` lines, or a new function around the old one | one line |
| two prices, and never more | nothing | you wrote a table for nothing |

Section 6.1 called this hiding a decision that will change. A table hides *how many cases there are*, and *which*. It does not hide the *form* of the rule. If the form changes, you pay in both designs.

### Check yourself

1. For which of these would you use a table, and for which an `if`? (a) the number of days of each month, (b) "if the file does not exist, begin with an empty list", (c) the name of each command, its function, and its line in the help.
2. In the table, somebody writes `{"guest", "blue", 12}` and, forty lines later, `{"guest", "blue", 14}`. What happens? Which check would help?

<details><summary>Answers</summary>

1. (a) A table, with an `if` for February. (b) An `if`: there is one case. (c) A table, with a function pointer. Here each row has its own function, and that is fine, because the name and the line of the help are data that belong to it. Many command-line programs do it like that, also the ones that you read in Chapter 11.
2. The first row wins, and 14 is never found. A test that goes through all pairs of rows and complains about equal ones finds it. Data need tests, too.

</details>

## 18.4 Does a pattern help?

### An experiment, twice

Is a program with patterns easier to change? This can be tested. In 1997, 29 professional programmers got four small programs [5]. Each program existed in two versions, one with a pattern and one with a simpler solution that did the same. In each program, at least a part of what the pattern can do was *not needed*. Then the people changed the programs on paper.

A few years later, a group in Norway repeated it with 44 paid professionals who worked with a real compiler [6]. One of the first authors took part again.

<figure>
<img src="../figures/fig18-7.svg" width="680" alt="Effect of the pattern compared with the simpler program. Observer: harmful in one task of the first experiment, helpful after training in the second. Visitor: neutral, then harmful. Decorator: helpful in both, in the second mainly with training. Abstract Factory: small differences in both.">
<figcaption><b>Figure 18.7</b> The same programs, two groups of professionals. For two of the four patterns, the results do not agree. Observer was harmful in one of the two tasks of 1997. In the other task, windows had to be added while the program runs. That is exactly what the pattern is made for, and it won.</figcaption>
</figure>

*Visitor*, by the way, is a pattern for going through a structure with parts inside parts and doing something with each part. *Abstract Factory* is one for making objects without saying their exact type.

What do we learn? The first authors say: it is usually good to use the pattern, but not always, and common sense finds most of the exceptions. The second ones say: patterns are neither good nor bad in general, each has its own nature. Observer was understood even by people who did not know patterns, and a clear gain came after a course. Visitor confused many. And in 2011, the experiment was repeated three more times, once by the first author of the original. One of these could not confirm it, and two got mixed results. One group wrote that the question remains wide open [7].

**Evidence: disputed.** Good experiments with professionals disagree about single patterns. The programs were small, with a few hundred lines, and the people saw them for the first time.

### A rule that can be defended

If the experiments leave it open, then the pattern must earn its place in *your* program. We use this order:

1. **Write the plain solution first.** Two cases are no pattern.
2. **Wait for the pain.** The same change in three places, or a forgotten place, as with Lou's mail. Now you know what varies. Before, you guess.
3. **Try the next change on paper**, with both designs. Which files, how many lines, what could be forgotten?
4. **Take the smallest form that removes the pain.** An array of function pointers, not a framework.
5. **Name it in the comment**, if it has a known name. "Observer: tells everybody …" saves the next reader ten minutes.

This is an opinion, but not only ours: in the interview, one of the four authors describes that a design can also be brought *towards* a pattern later, when one knows that one needs it [3]. What makes this possible are the tests of Chapter 7 and the small steps of Chapter 12. If changing a design is dangerous, people build in everything at the beginning.

The other direction is allowed, too. A list of listeners that has had exactly one entry for three years is a detour. Replace it by a call.

### Check yourself

1. The first experiment used programs in which the flexibility was not needed. Is that fair to the patterns?
2. An agent has solved your task "send a mail after moving" with an event system of 240 lines in five files. All tests pass. What do you say in the review?

<details><summary>Answers</summary>

1. It answers another question than "do patterns help?", namely "does it hurt to use one too early?" The advantage, a later change that becomes cheap, could not show itself in many tasks. The authors say so.
2. That the task was one line in `move`. Ask which other parts want to know about changes today. If there are three, then ask for the small form with one array. If there is only the mail, take the one line.

</details>

## 18.5 The life of a wish

### Drawing states

Ana has a new idea. If a room is taken, a group can leave a wish on a waiting list. "When it becomes free, we offer it to them. They have a day to accept. Then it is theirs. Too late, and they are waiting again. They can cancel whenever they want."

What can such a wish be? It *waits*, it has been *offered* a room, it is *booked*, or it is *gone*. These are its **states**. It is always in exactly one of them. What moves it from one to the next is an **event**: *free*, *accept*, *late*, *cancel*. Draw each state as a box and each move as an arrow, and you have a **state diagram**:

<figure>
<img src="../figures/fig18-8.svg" width="680" alt="States waiting, offered, booked, gone. Start to waiting. waiting free offered; offered accept booked; offered late waiting; waiting, offered, and booked cancel gone.">
<figcaption><b>Figure 18.8</b> The life of a wish. The black dot is the beginning. Six arrows, and no other moves are allowed.</figcaption>
</figure>

Show this to Ana, and she will notice in half a minute what she would not find in the code: "Wait. If they cancel after it has been offered, then the next one should get it!" Such a drawing is a question that she can answer.

### The arrows that are missing

The drawing shows six moves. But 4 states × 4 events are 16 pairs. What happens with the other ten? For example, a group accepts, but the day is over and the wish is waiting again. A drawing does not force you to think about it. A table does, because an empty field is visible:

<figure>
<img src="../figures/fig18-9.svg" width="680" alt="A table of states and events. waiting: free to offered, cancel to gone. offered: accept to booked, late to waiting, cancel to gone. booked: cancel to gone. gone: nothing. The ten other fields are not allowed.">
<figcaption><b>Figure 18.9</b> All 16 pairs. Six are arrows of the drawing. For each of the ten others, somebody must say: this cannot happen, or this is to be refused.</figcaption>
</figure>

In C, the table can simply be the program:

```c
enum state { WAITING, OFFERED, BOOKED, GONE, STATES, WRONG = -1 };
enum event { FREE, ACCEPT, LATE, CANCEL, EVENTS };

static const enum state next[STATES][EVENTS] = {
    /*             FREE      ACCEPT   LATE      CANCEL */
    [WAITING] = {  OFFERED,  WRONG,   WRONG,    GONE  },
    [OFFERED] = {  WRONG,    BOOKED,  WAITING,  GONE  },
    [BOOKED]  = {  WRONG,    WRONG,   WRONG,    GONE  },
    [GONE]    = {  WRONG,    WRONG,   WRONG,    WRONG },
};
```

`next[OFFERED][ACCEPT]` is `BOOKED`. The `WRONG` entries are not a hole, they are a decision: this event is not allowed now, and the caller must handle it. Usually it is no fault of the program. The message was slow, or somebody pressed twice.

### Why not four flags?

The first version by a colleague had four variables: `waiting`, `offered`, `booked`, `canceled`, each true or false. It looks simpler. Four flags have 2⁴ = 16 combinations, and only four of them make sense:

<figure>
<img src="../figures/fig18-10.svg" width="680" alt="The 16 combinations of the flags waiting, offered, booked, canceled. Only 1000, 0100, 0010, and 0001 make sense.">
<figcaption><b>Figure 18.10</b> The 16 combinations of four flags. A wish that is booked and waiting at the same time can be stored, and one day it will be.</figcaption>
</figure>

Every function must set all flags right. If one forgets a flag, then the wish is, for example, booked *and* canceled, and each part of the program believes the flag that it happens to read. In the lab you will find two such ways. With one variable of type `enum state`, the twelve senseless combinations cannot even be written. (C does not stop you from putting 17 into it. But then the value is plainly wrong, and an `assert` at one place finds it.) This is a good rule beyond this case: **choose data in such a way that wrong states have no form.**

### Test the code against the drawing

A drawing that nobody compares with the program becomes wrong with the next change. For a state diagram there is a simple cure. Write the arrows as text, one per line:

```text
waiting -free-> offered
offered -accept-> booked
```

A test reads these lines and asks the program for all 16 pairs. An arrow without code is a failure, and so is code without an arrow. Sixteen questions, and the drawing is again a fact. There are also tools that make the picture from such lines, so that text, picture, and test have one source.

### When there are too many arrows

Three of our six arrows say the same: *cancel* leads to *gone*, wherever you are. With twenty states there would be twenty. David Harel met this problem in 1983, when he worked with engineers on the electronics of an airplane. His answer was the **statechart** [8]: states may contain states. Draw a box around the three, call it *alive*, and one arrow from the outer box is enough:

<figure>
<img src="../figures/fig18-11.svg" width="680" alt="A box alive around waiting, offered, and booked. Inside: free, late, accept. One arrow cancel from the outer box to gone.">
<figcaption><b>Figure 18.11</b> The same life, with a box around three states. One arrow <em>cancel</em> holds for everything inside: four arrows instead of six.</figcaption>
</figure>

State diagrams are no toy for lectures. The specification of TCP, the protocol under most of the web, has one with 11 states [9]. The authors write next to it that it is only a summary, and that the text counts. That is honest, and it is the right attitude to any drawing that is not tested.

### Check yourself

1. Ana says: "If they have booked, they should also be able to give the room back and wait for another one." What do you add to the drawing? Which field of the table changes?
2. A door has the states open, closed, and locked. How many pairs are there with the events *open*, *close*, *lock*, *unlock*? How many are allowed, if a locked door cannot be opened, an open one cannot be locked, and an event must change something?
3. What does the test of all pairs *not* find?

<details><summary>Answers</summary>

1. An arrow from *booked* to *waiting* with a new event, for example *exchange*. The table gets a new column, and only its field for *booked* is not `WRONG`.
2. 12 pairs. Allowed are 4: open to closed (*close*), closed to open (*open*), closed to locked (*lock*), locked to closed (*unlock*).
3. Whether the drawing is what Ana wants. And whether the caller does the right thing with the new state, for example sends the offer.

</details>

## 18.6 Which drawing, for which question?

### The great language

In the 1980s and 1990s, many authors had their own signs for classes, states, and messages. Three of them put theirs together, and in 1997 it became a standard: the **UML**, the Unified Modeling Language. The version of 2017 is still the current one, with 14 kinds of diagrams. Some hoped that one would first draw a complete model and then get the program from it nearly without work.

What happened? In 2013, Marian Petre published what 50 professional developers from 50 companies had told her over two years [10]:

<figure>
<img src="../figures/fig18-12.svg" width="680" alt="Of 50 developers, 35 did not use UML, 11 used parts, 3 generated code from it, 1 drew it afterwards for the customer, and 0 used it completely.">
<figcaption><b>Figure 18.12</b> How 50 developers used UML. Nobody used it as it was planned: completely, in all steps.</figcaption>
</figure>

The reasons against it: too much notation to learn, no view of the whole system, and drawings that did not stay equal to the program. The 11 who used parts of it used them to think and to talk. Class diagrams (boxes with fields, and lines for what belongs to what) were the most frequent with 7 people. Then came sequence diagrams, which you will see in a moment, and activity diagrams (the steps of a process, with branches) with 6 each.

**Evidence: medium.** The interviews were careful, but 50 people were not chosen by chance, and it is more than ten years ago. In some fields, such as cars and airplanes, models from which code is generated are ordinary work.

### Drawing for one question

So draw less, and draw for a question:

| your question | drawing | what it leaves out |
|---|---|---|
| Who depends on whom? | boxes and arrows (Chapter 6) | time |
| In what order do they talk? | sequence diagram | all other orders |
| What can become of one thing? | state diagram | who does it |
| What belongs to what? How many? | boxes with fields, and numbers at the lines | behavior |
| What is around the system? | one box for the system, with people and other systems | everything inside |

You know the first and the third. The second is worth learning, because it shows what no other one shows: time. A **sequence diagram** has one line for each participant, and time runs down:

<figure>
<img src="../figures/fig18-13.svg" width="680" alt="Time runs down. Lou presses book. The phone sends it to the server, which saves in the file. The answer yes, number 7, gets lost on the way to the phone. Lou presses again. The server says: taken. The phone shows: sorry, taken.">
<figcaption><b>Figure 18.13</b> Lou books by phone, and the answer gets lost. Lou presses again. The room was free the first time, and now it is taken, by Lou.</figcaption>
</figure>

Follow the lines down. Nothing here is wrong in any single part. The server is right that the room is taken. The fault is between them, in the order of the messages. You will not see it in a drawing of boxes, and hardly in the code. Check yourself below asks for the solution, Chapter 27 builds it, and in Chapter 23 a program will search through *all* orders, not only the one that we thought of.

For the last row of the table there is a widely used proposal by Simon Brown, called C4 [11]. It has four levels, like a map that you zoom into: the system and its surroundings, the programs that run separately, the parts inside one of them, and the code. For most teams, he says, the first two are enough. Chapter 19 draws them for our server.

### Keep it alive or throw it away

Most drawings are for a conversation. They live on a whiteboard for an hour, and then they have done their work. Take a photo and throw it away without a bad conscience.

A few should live longer. Give them a chance:

- **As text, next to the code.** Several tools draw from a few lines of text. Then a change of the drawing appears in the same review as the change of the program.
- **With a date and an owner**, or with a test like the one above.
- **Without what changes often.** The names of five programs hold for years, the names of all functions for a week.

A drawing that is wrong is worse than none. The reader believes it, because somebody took the trouble.

### Check yourself

1. Which drawing would you use? (a) A new colleague wants to know which programs run at Ana's house. (b) Two threads sometimes wait for each other forever. (c) A loan of a book can be ordered, lent, late, returned, or lost.
2. In Figure 18.13, what would the server need in order to answer the second request with "yes, you have it"?

<details><summary>Answers</summary>

1. (a) One box for each program, with the people and arrows. (b) A sequence diagram with one line for each thread and each lock. (c) A state diagram.
2. It must be able to see that it is the *same* request. The phone could send a number with it that it makes once and repeats. The server keeps the number with the booking.

</details>

### What a machine may do here

Agents know all 23 patterns and like to use them. So say in the task which form you want: "one array of function pointers in `events.c`, no more". Good jobs for an agent: turn ifs into a table and prove with all inputs that both give the same. Make a list of all pairs of state and event that the code does not handle. Draw a first state diagram from the code, which you then compare with the wish.

What stays with you is the question whether there is a problem at all, and the ten fields of the table that are not in Ana's text. An agent fills them with something plausible and does not tell you that it was a decision.

### Limits

Nearly all in this chapter is experience and not proof. The experiments are few and small, and they do not measure the main promise of the patterns, which is that a program stays easy to change for years. State diagrams are good for one thing with a few states. If several things influence each other, such as two phones and a server, then the number of combinations explodes, and one needs the tools of Chapter 23.

## Summary

- If every command calls every part that wants to know, one will be forgotten. A list of function pointers turns *c* × *p* connections into *c* + *p*.
- You pay with a path that is harder to follow, a hidden order, and a list that may change while it is being used.
- A pattern is a name, a problem, a solution, and a price. Some of them become simpler or invisible in other languages.
- Facts belong in a table, decisions into code. `else` means "everything else in the world".
- Experiments do not agree on whether single patterns help. Write it plainly, wait for the pain, and count what the next change costs.
- A state diagram shows what can happen, a table also what must not. Test the code against it.
- One variable with a state is better than several flags: wrong combinations have no form.
- Draw for one question. Keep a drawing only if something keeps it true.

## Lab 18. Three growing pains

You solve three problems of the booking program that you know from this chapter, in a new form. It takes about 120 minutes. Download [lab-18.zip](https://leorium.com/software-engineering/downloads/lab-18.zip) and run `sh run.sh`. 0 of 10 checks pass before you start.

1. **`events.c`** (45 minutes): the list of listeners. This time, a listener may sign off while the list is being told.
2. **`price.c`** (30 minutes): turn the prices of `old.c`, which have grown over two years, into a table. Then compare what a new wish costs in both.
3. **`states.txt` and `wait.c`** (20 minutes): the drawing as text, and the program that is compared with it.
4. **`path1.txt` and `path2.txt`** (25 minutes): a program with four flags has two faults. Find a way of at most four events to each.

<details><summary>Hints</summary>

- Draw the list with four entries. The second one is being called and removes the first one. Where does the loop stand now?
- A copy of the list looks like a solution. Read the sentence in `events.h` about who is removed.
- In `old.c`, begin with the choir. Which of its prices are its own?
- For the faults, look at each `case` in `flags.c` and ask which flags it does *not* touch.

</details>

## Quiz 18

1. A module `events` has 5 listeners. `events_tell` is called in 14 places. How many calls would stand in the program without the module?
2. What is wrong? `int total = 0; events_add(write_log, &total);`, with the `write_log` of Section 18.1.
3. In `events_tell`, the third of five listeners fails and cannot send its mail. The function type returns nothing. Name two ways to deal with it.
4. Name the pattern: (a) your header `mail.h` with the one function `mail_send`, which does the right ten calls of a library with 200 functions; (b) `sort(list, by_name)`; (c) a function `store_find_timed`, which looks at the clock, calls `store_find`, looks at the clock again, and returns the same result.
5. Norvig found that 16 of 23 patterns become simpler or invisible in some languages. Does that mean that the problems disappear?
6. The price for a kind that does not exist was 0 euros with the ifs. Which line is responsible, and what is the shortest repair?
7. In both experiments the programs were small. In which direction could this change the result for the Observer?
8. A wish can be `waiting`, `offered`, `booked`, or `gone`. Now the event *new time* is added, which is allowed only while waiting and changes no state. Which pairs are new, and what stands in the table?
9. A download has the flags `started`, `paused`, `finished`, `failed`. How many combinations are possible? Name the states that make sense.
10. Your team has a drawing of all 40 modules on the wall, from last year. What do you do with it?
11. **For an agent.** Give an agent the ifs of `old.c` and ask for a table with the same results. Which proof do you demand before you read the code? What is the smallest set of inputs that you trust?
12. Ana wants a mail one day before each booking. A colleague proposes to use `events` for it. Does the pattern fit?

<details><summary>Answers</summary>

1. 5 × 14 = 70.

2. `write_log` uses `data` as a `FILE *`, and it gets the address of a number. The compiler does not notice. The behavior is undefined, and probably the program crashes at the first event.

3. For example: the listener writes the failure into the log and keeps the mail for a second attempt. Or the type returns a `bool`, and `events_tell` counts the failures and tells the caller. In both cases the booking stays, because it is already kept.

4. (a) Facade. (b) Strategy. (c) Decorator. Whoever calls it does not notice the difference.

5. No. Somebody must still decide who is told about a change, and in which order. Only the code for it becomes shorter.

6. The last `else return 0;`. Shortest repair: `else if (strcmp(kind, "member") == 0) return 0; else return -1;`. Then the `else` lines for the rooms have the same problem.

7. In a small program, the direct calls can be found quickly, so the plain version looks good. With 30 commands in 20 files, the advantage of the list should be larger. But the path is then also harder to follow. The experiment cannot say it.

8. Four new pairs: `waiting` stays `waiting`, and the three others are `WRONG`. An arrow may lead back to its own state.

9. 16 combinations. Sensible states: not started, running, paused, finished, failed. That is five of 16. "Not started" is all four false, and "running" is only `started`.

10. Ask who has used it in the last month. If nobody: take it down. If somebody: keep the part that answers their question, make it from the code by a program if possible, and put a date on it.

11. A comparison of both functions over all inputs that matter: every kind, every room, one unknown of each, and minutes around the borders: 1, 59, 60, 61, 119, 120, 121, 180, 181. Better: every minute of a day. That is quickly done, 5 × 4 × 1440 = 28,800 questions.

12. Only half. `events` tells what has just happened. Here something must happen at a time at which nothing changes. You need something that looks at the clock, for example a program that runs once a day and goes through the bookings. The listeners can help to keep a list of what is planned.

If you missed question 1, 2, or 3, reread Section 18.1. For questions 4 and 5, reread Section 18.2, for question 6, Section 18.3, for question 7, Section 18.4, for questions 8 and 9, Section 18.5, and for question 10, Section 18.6. Question 11 belongs to Section 18.3, and question 12 to Section 18.1.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| design pattern | 設計模式 | state | 狀態 |
| function pointer | 函式指標 | event | 事件 |
| callback | 回呼函式 | state diagram | 狀態圖 |
| Observer | 觀察者模式 | statechart | 階層式狀態圖 |
| Strategy | 策略模式 | sequence diagram | 循序圖 |
| Decorator | 裝飾者模式 | UML | 統一塑模語言 |

## References

1. The Linux kernel, [`include/linux/notifier.h`](https://github.com/torvalds/linux/blob/master/include/linux/notifier.h), read in December 2026.
2. E. Gamma, R. Helm, R. Johnson, and J. Vlissides, *Design Patterns: Elements of Reusable Object-Oriented Software*, Addison-Wesley, 1994.
3. L. O'Brien, ["Design Patterns 15 Years Later: An Interview with Erich Gamma, Richard Helm, and Ralph Johnson"](https://www.informit.com/articles/article.aspx?p=1404056), InformIT, 2009.
4. P. Norvig, ["Design Patterns in Dynamic Programming"](https://norvig.com/design-patterns/design-patterns.pdf), Object World, 1996.
5. L. Prechelt and others, ["A Controlled Experiment in Maintenance Comparing Design Patterns to Simpler Solutions"](https://ps.ipd.kit.edu/english/779.php), IEEE Transactions on Software Engineering 27(12), 2001.
6. M. Vokáč and others, ["A Controlled Experiment Comparing the Maintainability of Programs Designed with and without Design Patterns"](https://ps.ipd.kit.edu/886.php), Empirical Software Engineering 9, 2004.
7. FORRT Replication Atlas, ["A controlled experiment in maintenance: comparing design patterns to simpler solutions"](https://forrt.org/flora-replication-atlas/doi/10.1109/32.988711/), with three replications of 2011, read in December 2026.
8. D. Harel, "Statecharts: A Visual Formalism for Complex Systems", Science of Computer Programming 8, 1987. On its history: D. Harel, ["Statecharts in the Making: A Personal Account"](https://cacm.acm.org/research/statecharts-in-the-making), Communications of the ACM, 2009.
9. W. Eddy (editor), ["RFC 9293: Transmission Control Protocol"](https://www.rfc-editor.org/rfc/rfc9293), IETF, August 2022, Section 3.3.2.
10. M. Petre, ["UML in Practice"](https://neverworkintheory.org/2013/06/13/uml-in-practice-2.html), ICSE 2013. The link leads to a summary with the numbers.
11. S. Brown, ["The C4 model for visualising software architecture"](https://c4model.com/), read in December 2026.
