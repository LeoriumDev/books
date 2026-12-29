# Chapter 1. Programs that live

A program that you write for a course has a short life. You write it, it prints the right answer, somebody grades it, and nobody runs it again. This chapter is about the other kind: a program that people use on Tuesday, want changed on Wednesday, and blame on Friday.

We start with one small program and one small change that breaks it. Then we look at an incident in which mistakes of the same kinds ran for 45 minutes and cost a company more than 460 million dollars. Between the two stands the question of this book: what can people do so that programs stay useful and safe, and how do we know that it helps?

By the end of the chapter you should be able to:

- explain how a change can break a program although all old tests still pass;
- keep apart a fault, an error, and a failure;
- say what makes software hard, and which part of that no tool removes;
- read the report of an incident and find more than one cause;
- read the result of a study, with its size, its interval, and its limits.

You need basic C. Everything else starts here.

## 1.1 A wish on Monday

### The first version

A small community center has three rooms: blue, green, and red. People reserve them by phone, and Ana at the front desk writes the reservations into a paper calendar. Last week two groups stood in front of the same door. So on Monday, Ana asks Mina, who can program: *"Can you make something that doesn't let me give a room away twice?"*

Mina writes `slot`, 98 lines of C. You talk to it by typing. A line that starts with `$` is what Ana types into a window called the **terminal**, and the lines under it are the answer:

```text
$ ./slot book blue 2027-03-01 9 11 ana
booked: number 1
$ ./slot book blue 2027-03-01 10 12 ben
sorry, blue is taken
$ ./slot book blue 2027-03-01 11 12 ben
booked: number 2
$ ./slot list 2027-03-01
  1  2027-03-01   9:00-11:00  blue     ana
  2  2027-03-01  11:00-12:00  blue     ben

```

`slot` is the name of the program, and `./` in front of it means "the one in this folder". The words after it are handed to `main` as an array of strings, which C programmers call `argv`. Ben wants the blue room from 10 to 12. Ana has it until 11, so the program refuses. From 11 to 12 is fine.

The program keeps its reservations in a text file with one line for each. In memory, one reservation is a `struct` with a number, a day, a start, an end, a room, and a name. All of them together are an array, `all`, with `count` entries. The heart of the program is the function that decides whether a room is free:

```c
/* Is the room free on this day, for each hour from `from` up to `to`? */
static bool is_free(const char *room, const char *day, int from, int to) {
    bool busy[24] = {false};
    for (int i = 0; i < count; i++)
        if (strcmp(all[i].room, room) == 0 && strcmp(all[i].day, day) == 0)
            for (int h = all[i].from; h < all[i].to; h++)
                busy[h] = true;
    for (int h = from; h < to; h++)
        if (busy[h]) return false;
    return true;
}
```

It has an array `busy` with one place for each hour of the day. The first loop goes through all reservations of this room on this day and marks their hours. The second loop looks at the hours that somebody wants now. If one of them is marked, the room is taken.

<figure>
<img src="../figures/fig1-1.svg" width="660" alt="The array busy for the hours 8 to 13. Ana's booking from 9 to 11 marks the places 9 and 10 as true. Ben's first request, 10 to 12, looks at the places 10 and 11. Place 10 is true, so the answer is no. His second request, 11 to 12, looks at place 11 only, which is false, so the answer is yes.">
<figcaption><b>Figure 1.1</b> Version 0.1 at work. Hour 9 means the time from 9:00 to 10:00. The end is not included, so a reservation until 11 and one from 11 on can stand side by side.</figcaption>
</figure>

Is it correct? For full hours, yes. There are 24 full hours, so there are 300 possible pairs of a start and an end, and 300 × 300 = 90,000 ways to combine two reservations. We tried them all, and the function is right every time. (There is one more condition: people must always type a room and a day in the same way. For this program, `Blue` is another room than `blue`.)

### Check yourself

1. The green room is reserved from 14 to 16. Which places of `busy` become true, and what is the answer to a request from 16 to 18?
2. Why does the program not store the array `busy` in the file?

<details><summary>Answers</summary>

1. The places 14 and 15. The request looks at 16 and 17, which are both false, so the room is free.
2. It can always be calculated from the reservations. If both were stored, they could disagree, and then nobody would know which one is right.

</details>

## 1.2 A change three weeks later

### Half hours

The program works, so people like it, so they want more. On February 3, Ana asks for reservations by the half hour, because the chess club only needs the room from 9:30 to 11. Mina is on vacation, and Tomas makes the change.

His plan is reasonable. A time is now a number of minutes after midnight: 9:30 becomes 9 × 60 + 30 = 570. The function that reads a time learns the form `9:30`. The function that prints one shows the minutes. And where `is_free` needs hours, he divides by 60:

```c
/* Is the room free on this day from `from` up to `to`? */
static bool is_free(const char *room, const char *day, int from, int to) {
    bool busy[24] = {false};
    for (int i = 0; i < count; i++)
        if (strcmp(all[i].room, room) == 0 && strcmp(all[i].day, day) == 0)
            for (int h = all[i].from / 60; h < all[i].to / 60; h++)
                busy[h] = true;
    for (int h = from / 60; h < to / 60; h++)
        if (busy[h]) return false;
    return true;
}
```

He compiles it without a warning and tries it:

```text
$ ./slot book blue 2027-03-01 9:30 11 ana
booked: number 1
$ ./slot book blue 2027-03-01 10 12 ben
sorry, blue is taken
$ ./slot book blue 2027-03-01 11:00 12:30 ben
booked: number 2
$ ./slot list 2027-03-01
  1  2027-03-01   9:30-11:00  blue     ana
  2  2027-03-01  11:00-12:30  blue     ben

```

Half hours work. The request that overlaps is refused. All the old examples with full hours still give the old answers. In fact, all 90,000 combinations of full hours do. One more thing needs care: the file. Its old lines say `9 11` and mean hours, and the new program would read them as minutes, nine and eleven minutes after midnight. Tomas thinks of it and multiplies the old numbers by 60. Then he gives the new version to Ana. (Chapter 20 shows how to do such a change without a person who has to think of it.)

### The same room, twice

On Monday, March 1, Dee and Eva stand in front of the same door. This is what had happened:

```text
$ ./slot book blue 2027-03-01 13:00 13:30 dee
booked: number 1
$ ./slot book blue 2027-03-01 13:00 13:30 eva
booked: number 2
$ ./slot list 2027-03-01
  1  2027-03-01  13:00-13:30  blue     dee
  2  2027-03-01  13:00-13:30  blue     eva

```

In C, dividing two `int` values drops the rest. So 13:00 is 780 / 60 = 13, and 13:30 is 810 / 60 = 13 as well. The loop runs from 13 up to, but not including, 13. It never runs. Dee's reservation marks nothing, and Eva's request looks at nothing.

<figure>
<img src="../figures/fig1-2.svg" width="680" alt="Four bookings on a line from 9:00 to 17:00, and the hours that version 0.2 marks for each. 9:30 to 11:00 marks hours 9 and 10. 13:00 to 13:30 marks nothing. 15:30 to 16:30 marks hour 15 only, although the room is also used in hour 16. 16:00 to 17:00 marks hour 16.">
<figcaption><b>Figure 1.2</b> What people booked, and what version 0.2 remembers. The first row marks too much, which is harmless here. The second marks nothing. The third forgets the half hour from 16:00 to 16:30, so the fourth reservation is accepted although the two overlap.</figcaption>
</figure>

How bad is it? With half hours, a day has 48 steps and 1,176 pairs of a start and an end. That gives 1,382,976 ways to combine two reservations, and in 922,376 of them the two overlap. Version 0.2 accepts 36,872 of these, which is 4 in 100. That is a dangerous number: large enough to happen, and small enough that a few tries will probably not show it.

Look at what did *not* go wrong. The first version was correct. The change was small, 14 new lines for 8 old ones. The programmer was careful, and tried the new feature and the old ones. The compiler had no complaint. What broke was a thought on which the loops depend: *a reservation always covers full hours*. In the first version, this was true, so the array of hours was a good idea. The change made it false.

Mina had even written a comment that times are full hours. Tomas read it and changed it to "minutes after midnight", as he should. But a comment does not say which lines depend on it, and no compiler checks it. The loops still ran, and still looked right.

A thought like this, on which a program depends, is an **assumption**. Much of this book is about finding assumptions, writing down what depends on them, and letting a machine check them.

### Fault, error, failure

People say *bug* for everything that goes wrong. It helps to have three words, because each asks for a different defense. We use them as a well-known paper by Avizienis and others does [1]:

- A **failure** is what comes out: the service is not what it should be. Two people have the same room.
- An **error** is a wrong state inside the running program, which may lead to a failure. While the program works on Eva's request, `is_free` gives the answer "true" for a room that is taken.
- A **fault** is the cause of an error. Here it is the loop that counts in hours while the times are half hours.

<figure>
<img src="../figures/fig1-3.svg" width="680" alt="The chain from a fault to a failure. The fault: a loop that counts hours, although times are now half hours. It is in the program from February 3. While the program works on Eva's request, it leads to an error: is_free answers true for a room that is taken. The answer leads to a failure: Eva gets a room that Dee already has.">
<figcaption><b>Figure 1.3</b> The chain in our example. The fault was in the program for almost four weeks before anybody noticed. As long as nobody asks for a taken half hour, the fault causes no error and no failure.</figcaption>
</figure>

A chain can be cut in several places. Better design and a second reader keep faults out. Tests make them show themselves before users do. And a program can check itself while it runs: before saving, `slot` could compare the new reservation with every old one in a second, simpler way and stop if they overlap. The fault would still be there, but nobody would stand in front of a taken room.

### What to call this work

**Programming** is writing instructions so that a computer does the right thing. **Software engineering** is everything that keeps the program right and useful when three things grow:

- **time**: the program lives longer than anyone's memory of how it works;
- **change**: people want something new, and computers, laws, and other programs change too;
- **people**: more than one person writes it, and those who use it did not write it.

Our program has all three after three weeks. It has 104 lines.

### Check yourself

1. Version 0.2 has one reservation, from 13:30 to 14:30. Which hours are marked? Name a request that is accepted although it overlaps.
2. Tomas had tried half hours, but only reservations longer than an hour. Give one test with half hours that also shows no problem, and one that does.

<details><summary>Answers</summary>

1. 810 / 60 = 13 and 870 / 60 = 14, so only hour 13 is marked. A request from 14:00 to 15:00 looks at hour 14 only and is accepted, although the room is in use until 14:30.
2. For example, 9:30 to 11:00 and then 10:00 to 12:00 is refused correctly. A test of 13:00 to 13:30, twice, shows the problem.

</details>

## 1.3 Why it is hard

### A crisis, or not

In October 1968, more than 50 people from universities, computer makers, and users met in Garmisch, Germany, at a conference on software paid for by NATO. The title was *Software Engineering*. The report says that the phrase was meant to provoke: it claimed that software should rest on theory and practice as the older fields of engineering do [2]. That was a wish, not a description.

The report is still good reading, because the people in it disagree. Several were alarmed by large systems that were late, expensive, and full of faults. Others answered that nearly all computers did their daily work well enough, and that only the largest systems were in trouble. Both can be true. The people who worked with large systems and those who worked with small ones had seen different things.

### What no tool removes

In 1986, Frederick Brooks, who had led the development of a large operating system at IBM, asked why no single invention would make software ten times better within the next ten years [3]. He divided the difficulties into two kinds.

**Accidental** difficulties come from our tools. In the 1960s, people waited hours to see whether their program compiled. That was painful, but it had nothing to do with the problem that the program should solve. Better tools removed it.

**Essential** difficulties are part of the problem itself. Brooks names four, and our 104 lines have them all:

| Brooks's word | What it means | In `slot` |
|---|---|---|
| complexity | Many parts depend on each other, and hardly two are alike. | How a time is stored matters in four functions and in the file. |
| conformity | Software must fit things that people invented without a plan. | Hours have 60 minutes, and the chess club starts at 9:30. |
| changeability | Useful software gets new wishes, because changing it looks easy. | The first change came after three weeks. |
| invisibility | It has no shape that you can look at. | Nobody *sees* that the loop does not run. |

His argument is simple arithmetic. Suppose that deciding *what* the program should do takes half of the work, and typing it in a programming language takes the other half. A tool that makes the typing free only makes the whole twice as fast. For a factor of ten, the accidental part would have to be more than nine tenths of all work, and Brooks doubted that it was.

<figure>
<img src="../figures/fig1-4.svg" width="680" alt="How many times faster the whole work gets if a tool makes its share of the work free. A share of 50 percent gives 2 times, 75 percent gives 4 times, 90 percent gives 10 times.">
<figcaption><b>Figure 1.4</b> What a perfect tool can do for the whole. As long as half of the work remains, nothing makes it more than twice as fast. The curve gets steep only when almost all of the work is of the kind that the tool removes.</figcaption>
</figure>

**Evidence: opinion.** Brooks had deep experience and a good argument, but no measurement of the two parts. Keep the argument in mind when somebody promises you ten times the speed today. Ask: ten times of which part?

### What happens after the first version

In 1980, Meir Lehman described what he had seen in the history of several large systems [4]. A program that is used in the real world has to change all the time, or it becomes less and less useful. This goes on until a new program is cheaper than the next change. The program does not wear out like a shoe. The world around it moves.

**Evidence: weak.** He had good data, but from few systems.

Work on a program after its first delivery is called **maintenance**. The word sounds like oiling a machine, but most people picture repairing faults. How much of it is repair? A survey of 1978 collected answers from 69 managers. They became famous: only 17.4% of the effort was for corrections, and 60.3% for improvements. In 2003, Schach and others stopped asking managers and counted changes in three real products: a commercial one, the core of Linux, and the compiler GCC. They found 53% to 57% corrections, three times as many [5].

<figure>
<img src="../figures/fig1-5.svg" width="680" alt="The share of corrections in maintenance. Managers in the survey of 1978 said 17.4 percent of the time. Counted in three products in 2003: 53.4 percent of the changes by module and 56.7 percent by entry in the change log.">
<figcaption><b>Figure 1.5</b> How much of maintenance is correction? The two studies did not measure the same thing, time in one and number of changes in the other, so the bars cannot simply be compared.</figcaption>
</figure>

**Evidence: disputed.** The two studies measured different things: one asked for time, the other counted changes. But Schach and others show that this does not explain the gap, because a correction takes longer than an improvement of the same size. They suspect the old answers. Only half of the managers said that they had reasonably accurate data. On the other side, three products are few. What we can say is this: maintenance is not only repair, the share differs a lot, and a number that everybody repeats may come from 69 questionnaires.

A second famous claim says that a mistake costs up to 100 times more to repair late than early. It goes back to Barry Boehm, who collected numbers from projects of the 1970s. Two companies later reported factors of 117 and 137 for large projects, without publishing their data. The claim seems obvious, and our example supports it: on February 3, one more test would have been enough. But in 2016, Menzies and others compared the effort for repairs in 171 projects and found no general rule of this kind [6].

**Evidence: disputed.** Their projects all used the same careful way of working, which the employer of two of the authors had developed and teaches, and they counted work before delivery only. So the study says little about a fault that has already met the users. It does say that nobody should put "100 times" in a plan as if it were a law of nature.

### Check yourself

1. A new editor completes your words while you type. Does it reduce an essential or an accidental difficulty? What about a conversation in which Ana explains what "half hour" means for the cleaning staff?
2. Your work is 30% typing and 70% deciding and checking. A tool makes the typing five times faster. How much faster is the whole?

<details><summary>Answers</summary>

1. The editor reduces an accidental one. The conversation is about what the program should do, so it is work on the essential part.
2. Before: 100 units. After: 30 / 5 + 70 = 76. The whole is 100 / 76 = 1.32 times as fast.

</details>

## 1.4 Forty-five minutes

### What happened

Knight Capital bought and sold shares, for itself and for customers. In 2012, about one tenth of all trading in shares listed in the United States went through this company. On August 1, 2012, one of its programs went wrong. The Securities and Exchange Commission, the authority that watches the American stock market, later published an order that describes the morning in detail [7]. All facts in this section come from it.

The New York Stock Exchange was going to start something new on that day, a special service for small investors. Knight changed its program that sends orders to the exchanges. The program ran on eight computers. Computers that do work for others are called **servers**.

What did this program do? A customer wants 1,000 shares. Nobody sells 1,000 at once, so the program sends small orders, for example for 100, to several exchanges. A counter adds up what it has got: 100, 200, 300. At 1,000 the program stops. Without the counter, it does not know when to stop.

<figure>
<img src="../figures/fig1-6.svg" width="680" alt="One order for 1,000 shares, sent as small orders of 100. With the counter, the program adds 100, 200, and so on, and stops at 1,000 after ten small orders. Without the counter, it sends the eleventh, the twelfth, and never stops.">
<figcaption><b>Figure 1.6</b> One order for 1,000 shares, sent in pieces of 100. (The sizes are our example.) Each piece is correct. Only the counter knows that the tenth is the last.</figcaption>
</figure>

The history begins much earlier:

- **2003.** The program had a function called *Power Peg*. Knight stopped using it, but the code stayed in the program.
- **2005.** Power Peg used such a counter. In 2005, somebody moved it to another place in the program. Nobody tested whether Power Peg still stopped. It was not used anyway.
- **July 2012.** The new function needed a **flag**, a yes-or-no value inside each order. The programmers reused the flag that had once started Power Peg. The old code was to be removed at the same time.
- **From July 27.** The new version was copied to the eight servers over several days. On one of them, a technician did not copy it. No second person looked at the work, and no written rule asked for that.

<figure>
<img src="../figures/fig1-7.svg" width="680" alt="Knight Capital, 2012. Of eight servers, seven have the new code and one still has the old one. An order with the reused flag starts the new function on seven servers and the old function, unused since 2003, on the eighth. Below, the morning of August 1: from 8:01, 97 e-mails name the error. At 9:30 the market opens. For about 45 minutes, the program makes 4 million trades. Getting rid of the shares later costs more than 460 million dollars.">
<figcaption><b>Figure 1.7</b> Eight servers and one morning, New York time. The same flag means one thing on seven servers and another on the eighth.</figcaption>
</figure>

On August 1, orders with the flag had arrived before the stock market opened at 9:30. Then it opened. Seven servers did the right thing. The eighth started Power Peg, which had no working counter any more. For 212 orders from customers, it sent millions of orders to the exchanges and did not stop.

People at Knight saw that something was wrong and searched for the cause while the program kept running. In one attempt, they removed the new version from the seven good servers. That made it worse, because now the old function started there too. After about 45 minutes, Knight had traded more than 397 million shares of 154 companies in 4 million trades, and it owned or owed shares worth billions that nobody had wanted. Getting out of this cost it over 460 million dollars. It later paid a penalty of 12 million as well.

There had been a warning. From about 8:01, a system had sent 97 e-mails to a group of employees. They named the error: "Power Peg disabled." But the e-mails had not been made as alarms, and nobody acted on them.

### Not one cause

It is tempting to say that the technician was the cause. Then the lesson would be: hire people who do not forget. Such people do not exist. Table 1.1 asks a better question: at which points could the chain have been cut?

**Table 1.1** Six links of the chain, and the chapters about them.

| Link | A practice that could have cut it | Chapter |
|---|---|---|
| Unused code stayed for nine years. | Remove what is not used. Know what old decisions cost. | 12, 36 |
| The counter was moved, and nothing was tested. | Tests that run after every change. | 7, 12 |
| A flag got a second meaning. | Rules for changing data that several versions read. | 20 |
| One server of eight was left out. | A machine copies and compares. Start with one server and watch it. | 26 |
| 97 e-mails were not understood as a warning. | Real alarms, sent to a person who must react. | 28 |
| Taking the new version back made it worse. | A way to stop everything, practiced before the bad day. | 26, 27, 28 |

Compare this with `slot`. An old assumption, a small change, a test that was missing, a failure in front of users: the parts are the same. The distance between a double-booked room and 460 million dollars lies mostly in what the program is connected to.

Be careful with such stories, though. We know the end, so every step looks foolish. This is **hindsight**. On July 27, the same people saw a normal week. And one incident shows what *can* happen, not how often it does. For that we need to count, and counting is the topic of the next section.

### Check yourself

1. Which were the fault, the error, and the failure at Knight? There is more than one good answer.
2. Somebody proposes: "From now on, two people must check every server." Which links of the chain does this cut, and which stay?

<details><summary>Answers</summary>

1. For example. Faults: the old code on the eighth server, and the counter in the wrong place. Error: the program's belief that a complete order still needs shares. Failure: millions of orders that no customer had asked for.
2. It would probably have caught the server that was left out. The unused code, the untested counter, the reused flag, the unread e-mails, and the missing way to stop everything would still be there, waiting for the next occasion.

</details>

## 1.5 How to read a study

### An example with an answer that surprised people

Do tools with artificial intelligence make programmers faster? In 2025, a research organization called METR tested it [8]. 16 experienced programmers worked on 246 real tasks in open source projects that they had known for 5 years on average. For each task, a random draw decided whether AI tools were allowed.

Before the start, the programmers expected to need 24% less time with AI. Afterwards, they believed that they had needed 20% less. The times that they had written down for each task said 19% *more*.

<figure>
<img src="../figures/fig1-8.svg" width="680" alt="The change of the time per task with AI tools. The programmers expected 24 percent less before the start, believed in 20 percent less afterwards, and the times that they had written down showed 19 percent more.">
<figcaption><b>Figure 1.8</b> The same 246 tasks, seen three times. The feeling after the work is almost as far from the clock as the hope before it.</figcaption>
</figure>

Three questions help you to read any result like this.

**1. Compared with what, and who decided?** If programmers choose themselves when to use AI, they may use it for easy tasks. Then these tasks are faster because they are easy. Two things that move together have a **correlation**. That does not mean that one causes the other. A random draw solves this: easy and hard tasks land in both groups about equally. A study with such a draw is a **randomized controlled trial**. In software engineering, it is rare, because it is expensive.

<figure>
<img src="../figures/fig1-9.svg" width="680" alt="Eight tasks, four easy ones of 2 hours and four hard ones of 6 hours. The tool changes nothing. If programmers choose the tool for the easy tasks, the averages are 2 hours with the tool and 6 without. If a draw gives each group two easy and two hard tasks, both averages are 4 hours.">
<figcaption><b>Figure 1.9</b> Eight invented tasks and a tool that changes nothing. Above, the programmers use it for the easy tasks, and it seems to save two thirds of the time. Below, a draw decides, and the difference is gone. With so few tasks, a real draw is not always this even. That is the next question.</figcaption>
</figure>

**2. Could it be chance?** Tasks differ a lot. Even without any AI, one half of the tasks would take longer than the other half. We can try how much. A small program invents tasks whose times vary strongly: for two thirds of them, the time lies between 0.4 and 2.5 times the typical one. It puts them into two groups at random, does nothing else, and repeats this 20,000 times. How often do the groups differ by 19% or more?

```text
   10 tasks:   76 of 100 studies
   20 tasks:   67 of 100 studies
   50 tasks:   49 of 100 studies
  246 tasks:   13 of 100 studies
 1000 tasks:    0 of 100 studies

```

<figure>
<img src="../figures/fig1-10.svg" width="680" alt="How large a difference chance alone produces. With 20 tasks, the results spread widely, and 67 of 100 studies show a difference of 19 percent or more. With 246 tasks, the results lie close to zero, and 13 of 100 do.">
<figcaption><b>Figure 1.10</b> The results of many studies in which nothing is different. In color: the studies that show 19% more, or the same distance in the other direction, by chance alone. More tasks make the hill narrow. The drawing is for the same strong spread as in the program.</figcaption>
</figure>

With 10 or 20 tasks, a difference of 19% means nothing. With 246 it is possible by chance, but not likely. This is why the number of tasks matters as much as the result. The real study does better than our simple model, because it also uses the programmers' own estimates of how hard each task is.

Instead of one number, a good study gives an **interval**. The interval for the 19% runs from +2% to +39%. A 95% interval, the usual kind, is made by a method that catches the true value in 95 of 100 studies. If it contains zero, the study cannot say whether there is an effect.

**3. For whom does it hold?** For 16 people who know their projects very well, with the tools of early 2025. The study says nothing about beginners, new projects, or later tools.

### One year later

A result is only safe when somebody repeats it. This is called **replication**. METR tried it itself, from August 2025 on, with newer tools and 57 programmers [9]. Figure 1.11 shows what came out in February 2026.

<figure>
<img src="../figures/fig1-11.svg" width="680" alt="Change of the time per task with AI tools, with the intervals that the study gives. The trial of early 2025: 19 percent more time, from 2 to 39 percent more. The later study, developers who took part again: 18 percent less, from 38 percent less to 9 percent more. New developers: 4 percent less, from 15 percent less to 9 percent more. Only the first interval does not contain zero.">
<figcaption><b>Figure 1.11</b> The change of the time per task when AI tools are allowed. A bar is the interval, a dot the best estimate. Only the first bar does not touch zero.</figcaption>
</figure>

The best estimates now point the other way. But both intervals contain zero, and METR itself calls the numbers unreliable, for an interesting reason. Many programmers no longer wanted to take part, because they did not want to work without AI for half of their tasks. So the people who gain most from AI may be missing. The study also paid 50 dollars an hour instead of 150, which may have kept others away, and some held back the tasks that they did not want to do by hand. A repeated study is never quite the same study.

**Evidence: medium.** This is for the first result, with such people and such tools: one careful trial. **Evidence: weak.** This is for the second. One lesson is more solid than both numbers. In the first study, people were wrong about their own speed by about 40 percentage points. Do not trust the feeling of being fast. Measure.

### The five labels

Claims that matter get one of five labels in this book: *strong*, *medium*, *weak*, *opinion*, and *disputed*. The [preface](preface.md) defines them. A label is not a school grade for the authors. An opinion can be right, and a strong result can be useless for your project. The label tells you how surprised you should be if it turns out to be wrong.

### Check yourself

1. A company reports: "Teams that write more tests have fewer failures." Name two explanations other than "tests prevent failures".
2. A study finds that method A is 30% faster than method B, with an interval from −10% to +85%. What do you conclude?

<details><summary>Answers</summary>

1. For example, teams with more time may write more tests and also review more carefully. Or easy programs are easy to test and rarely fail. Or good programmers do both.
2. Very little. The data fit a slower A as well as a much faster one. The study was too small, or the tasks were too different. It does not show that there is no effect.

</details>

## 1.6 How teams organize the work

Between the wish and the running program lie several kinds of work: finding out what is needed, designing, writing code, testing. How should a team divide them over time? This question has its own history. Chapter 33 tells it with evidence. You need only the outline now, because the words appear everywhere.

**In stages.** In 1970, Winston Royce drew the kinds of work as steps, one after the other, like a waterfall. Many texts name him as the inventor of the **waterfall model**. They should read on. Under the picture he writes that he believes in the concept, but that doing it in this simple way "is risky and invites failure" [10]. The tests come last, and only then does one learn that the design cannot work. He recommends, among other things, to build a small first version and to involve the customer.

**In rounds.** The next idea is to do a little of everything, show it, and repeat. This has many names. **Agile** is the family name, from a [short manifesto](https://agilemanifesto.org/) of 2001. **Scrum** is its best-known member: a small team works in rounds of at most a month, called sprints, and after each it shows a usable result and looks at its own way of working [11].

<figure>
<img src="../figures/fig1-12.svg" width="680" alt="Twelve weeks of work, organized in two ways. In stages: requirements, design, code, and tests, three weeks each, and people use the program for the first time after week 12. In rounds of two weeks, each round has a little of everything, and people use something after week 2. A wrong guess of week 1 is noticed after 12 weeks in the first case and after 2 in the second.">
<figcaption><b>Figure 1.12</b> The same twelve weeks in two ways. The amount of each kind of work is the same. What differs is when you learn that you were wrong.</figcaption>
</figure>

**As a flow.** **Kanban** comes from car factories. David Anderson used it for a software team at Microsoft in 2004 [12]. It drops the rounds. Tasks move over a board from "to do" to "done", and a rule limits how many may be in work at once. **DevOps**, a name from a conference in 2009, adds that those who write a program should also help to run it [13]. Then a change can reach users in small steps every day, instead of one big step every half year.

**What teams do today** is mixed. In a large international survey, fewer than 15% held to one style in everything that they did, and earlier studies by the same group had found that about three quarters mix traditional and agile parts [14]. **Evidence: medium.** The authors used 556 of 1,467 answers, from people who chose to answer, collected in 2017. Newer surveys come mostly from companies that sell agile tools or training.

Rounds are not always better. That they show a wrong guess earlier is almost a matter of definition. That projects become cheaper or better by it is much harder to show, and Chapter 33 tries. If a mistake can only be found at the end, or a law demands documents before the work begins, stages have their place. And a team that works in rounds but never shows its result to anybody has only the names, not the effect.

## 1.7 What a machine may do here, and a map

### What a machine may do here

Programs called **coding agents** can read a project, change its files, and run its tests, all from a description in normal language. Chapters 14 to 16 explain how to work with them. Before that, each chapter says in a few lines what you can hand over.

In this chapter's story, an agent could have written the half-hour change, and probably faster than Tomas. It could also list the assumptions in `is_free`, if you ask for that before the change, or write the program that tries all 1,382,976 combinations. Such work is good for a machine, because you can check the result.

Do not hand over two things. The first is the decision *what is right*: whether reservations may touch, or whether the cleaning staff need 15 minutes between them. Only Ana knows that. The second is the responsibility. When two groups stand in front of one door, "the machine wrote it" helps nobody.

### The road of a change

Figure 1.13 shows how the chapters belong together. A change to a living program travels in a circle: from a wish to a design, to code, through checks, to a release, into daily operation, where the next wish is born. The book follows this road, but not strictly in order. You learn tools first, because you need them everywhere, and tests before architecture, because small programs need tests too.

<figure>
<img src="../figures/fig1-13.svg" width="680" alt="The road of one change through the book. A wish becomes a requirement and a specification, Chapters 4 and 5. Then design, 6 and 17 to 20. Then code, 10 to 12, by people or by coding agents, 14 to 16. Then checks, 7 to 9, 13, and 21 to 24. Then release, 25 and 26. Then operation, 27 to 32, which leads to new wishes. People and time, 33 to 38, concern every step.">
<figcaption><b>Figure 1.13</b> The road of one change. The numbers are the chapters of this book.</figcaption>
</figure>

`slot` travels along. It is at version 0.2 now, and you will repair it in the lab.

## Summary

- A program can be correct, get a small and careful change, and be wrong. The change breaks an **assumption** on which other lines depend. Here it was "a reservation covers full hours". A comment said so, but nothing checked it.
- Old tests check old behavior. All 90,000 combinations of full hours still worked, while 36,872 combinations with half hours booked a room twice.
- A **fault** in the program can cause an **error** in its state, which can cause a **failure** of the service. Each step can be stopped in a different way.
- **Software engineering** is what keeps programs right and useful while time passes, wishes change, and people come and go.
- **Accidental** difficulties come from tools and can disappear. **Essential** ones belong to the problem: complexity, conformity, changeability, invisibility.
- Large incidents have several causes. At Knight Capital there were at least six points at which the chain could have been cut. "Somebody forgot" is where an analysis begins, not where it ends.
- Ask of each study: compared with what, could it be chance, and for whom does it hold? An interval that contains zero does not decide.
- Working in rounds does not save work. It tells you earlier that you were wrong.

## Lab 1. The room that was booked twice

You get both versions of `slot` and the difference between them, and you do what Tomas should have done on February 3. The lab takes about 75 minutes.

**What you need.** A C compiler. Type `cc --version` in a terminal. If the answer is a version, you have one. If not, the [preface](preface.md) says how to get it. Chapter 2 explains the terminal properly. For now, four commands are enough:

| You type | It means |
|---|---|
| `cd ` and then drag the folder of the lab into the window, then Enter | go to this folder |
| `ls` | show the files here |
| `sh run.sh` | compile everything and run the tests |
| `cat twice.txt` | show a file |

Change the files with any editor for plain text. In TextEdit on a Mac, choose *Format > Make Plain Text* first. Download [lab-01.zip](https://leorium.com/software-engineering/downloads/lab-01.zip), unpack it, and run it once. Three of 16 checks pass before you start, because even an empty answer is right sometimes.

1. **Predict** (15 minutes). `predict.h` has six requests to version 0.2. Decide with paper and Figure 1.2 which ones it accepts, *before* you run anything. Do not hurry: the six look alike and are not.
2. **Provoke the failure** (15 minutes). In `twice.txt`, write two reservations that book the blue room twice. Find your own times, not those of this chapter. In `partly.txt`, do it with two different start times.
3. **Find the cause** (10 minutes). `given/change.txt` shows what changed between the versions: `-` marks a line that was removed, `+` a line that was added. Two of the new lines lose the half hours. Copy one of them into `cause.txt`.
4. **Find a rule for all times** (15 minutes). Write `overlap` in `overlap.c`: do two reservations need the room at the same moment? You need neither an array nor a loop. The test compares your function with a slow and simple one for all 1,382,976 combinations.
5. **Repair the program** (10 minutes). Use your function in `is_free` in `slot.c`. The new function has no idea how long an hour is. Why is that good for the *next* change?
6. **Write a report** (10 minutes, no test). Explain the failure to Ana in at most eight sentences: what happened, since when, who may be affected, what you did, and what will keep it from happening again. Then compare it with the checklist in `solution/REPORT.md`.

<details><summary>Hints</summary>

- Part 1: write down `from / 60` and `to / 60` for both, and then the hours that each loop visits.
- Part 4: it is easier to say when two reservations do *not* overlap. There are only two ways. Then turn the sentence around.
- Part 5: the array `busy` is no longer needed. One loop over all reservations is enough.

</details>

## Quiz 1

Work on paper. You may use a calculator. Plan 45 minutes.

1. Give the difference between a fault, an error, and a failure in one sentence each, and name the three for a pocket calculator that shows 5 for 2 + 2 because of a broken wire.
2. Version 0.2 of `slot` has one reservation in the green room, from 10:30 to 12:30. Which hours are marked? Which of these requests are accepted: 10:00 to 10:30, 12:00 to 13:00, 12:30 to 13:00, 9:00 to 10:30?
3. Is this an essential or an accidental difficulty? (a) A compiler takes ten minutes. (b) The tax law changes each January. (c) Nobody can say what should happen when a reservation is canceled during the event. (d) A file format of 1990 stores a year in two digits.
4. Name three of the six links in the incident at Knight Capital, and one practice against each.
5. In one sentence each: what is a randomized controlled trial, and what does it protect you from?
6. Why did Royce criticize the picture that made him famous?
7. Two reservations of one hour each are allowed to touch. Now the center wants 15 minutes for cleaning between two reservations. Change the rule of Lab 1, `from1 < to2 && from2 < to1`. What do you have to ask Ana before you write it?
8. **Calculate.** Version 0.2 accepts 4% of all overlapping combinations. A tester tries overlapping combinations at random. How many accepted ones must the tester see to be sure that there is a fault? And how many tries does the tester need to find at least one with a probability of 95%? (The chance that *n* tries all miss is 0.96 to the power of *n*.) Why is a tester who thinks better than one who tries at random?
9. **Judge a claim.** A company that sells a testing tool writes: "Projects with our tool have 40% fewer failures. We compared 25 customers before and after they bought it." List four reasons for doubt, and design a better study that a company could afford.
10. **Find the flaw.** After an incident, a manager writes: "Cause: human error. Action: the employee was trained again." What is missing? Write three questions that you would ask instead.
11. **Decide.** Your team spends its time like this: 20% finding out what is needed, 15% design, 25% typing code, 30% testing and debugging, 10% release. Tool A makes typing 4 times as fast, but adds 5 points of testing. Tool B makes testing and debugging 1.5 times as fast. Which one gives more, and how much? How many times faster could the whole get if typing were free?
12. **Design.** `slot` should check itself while it runs, so that a fault in `is_free` never again leads to a double booking. Where do you put the check, what does it do when it finds a problem, and what does it cost? What happens if the check itself has a fault?

<details><summary>Answers</summary>

1. A fault is the cause in the system, an error is a wrong state inside, and a failure is a wrong result that the user gets. Calculator: the broken wire, the wrong bits in the sum, the 5 on the display.

2. 630 / 60 = 10 and 750 / 60 = 12, so hours 10 and 11 are marked. 10:00 to 10:30 looks at no hour and is accepted, and correctly so, because the room is free. 12:00 to 13:00 looks at hour 12 and is accepted, which is wrong. 12:30 to 13:00 looks at hour 12, too, which is not marked, and is accepted, correctly. 9:00 to 10:30 looks at hour 9 and is accepted, correctly. So all four are accepted, and one of them books the room twice.

3. (a) Accidental. (b) Essential: conformity and changeability. (c) Essential: somebody has to decide it. (d) Accidental for the first program, which could have chosen another format, but a program that must read such files today has to conform. Good answers say from whose point of view.

4. See Table 1.1. For example: unused code, and removing it; a counter moved without a test, and tests after every change; a server left out, and a machine that copies and compares.

5. A random draw decides who or what gets the treatment. It protects you from groups that were different before the study began.

6. In the simple picture, tests come at the end. If they show that the design does not work, the work starts again from the beginning, and nearly everything must be paid twice.

7. `from1 < to2 + 15 && from2 < to1 + 15`. If the gap is exactly 15 minutes, both reservations are allowed. Ask Ana whether the first reservation of the day and the last one need cleaning time too, and whether all rooms need it.

8. One is enough. A single overlapping combination that is accepted proves the fault. The probability that a try does *not* find it is 0.96. After n tries it is 0.96 to the power of n. This is below 0.05 for n = 74, because 0.96⁷³ = 0.0508 and 0.96⁷⁴ = 0.0488. A tester who thinks asks where the change could matter, and starts with one half hour: the first try finds it.

9. For example: other things changed at the same time; companies buy tools after a bad year, and the next year would have been better anyway; customers who were unhappy left and are not counted; "failure" may be counted differently afterwards; 25 is a small number; the seller has an interest. Better: of 20 similar teams in one company, a random draw gives the tool to 10 for half a year. The definition of a failure is written down before, and somebody who does not know the groups counts.

10. The report ends where the analysis should start. People make mistakes every day, and the system let this one through. For example: Why was it possible to do this by hand, without a check? Why did it look like the right thing at that moment? What would have shown the mistake within a minute? Training one person changes nothing for the next person.

11. Today: 100. Tool A: 25 / 4 = 6.25, so 20 + 15 + 6.25 + 35 + 10 = 86.25, which is 1.16 times as fast. Tool B: 30 / 1.5 = 20, so 20 + 15 + 25 + 20 + 10 = 90, which is 1.11 times. Tool A is a little better, if its 5 points are right. Without the extra testing it would be 1.23. If typing were free, the whole would take 75, or 1.33 times as fast. The estimate of 5 points decides much, so measure it first.

12. In `book`, just before `save`: compare the new reservation with every old one by a rule that shares no code with `is_free`, such as the one from question 7 without the 15 minutes. If it finds an overlap, refuse the reservation, tell the user that the program has a fault, and write the details to a file. The cost is one more loop over at most 1,000 reservations, far below a millisecond, and some lines that somebody must read and maintain. If the check has a fault, it may refuse good requests, which people notice at once, or miss bad ones, and then you are where you were before. It only helps if both parts do not have the *same* fault. That is why it should be written differently, best by another person. A fair objection: if the simple rule is so good, use only that one. For `slot`, this is the better answer, and Lab 1 does it.

If you missed question 1 or 2, reread Section 1.2. For 3 and 11, reread 1.3; for 4 and 10, 1.4; for 5, 8, and 9, 1.5; for 6, 1.6; and for 7 and 12, do Lab 1 first.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| software engineering | 軟體工程 | hindsight | 後見之明 |
| assumption | 假設 | randomized controlled trial | 隨機對照試驗 |
| fault, error, failure | 故障、錯誤、失效 | correlation | 相關 |
| essential, accidental difficulty | 本質性、附屬性困難 | interval (confidence interval) | 信賴區間 |
| maintenance | 維護 | replication | 重複驗證 |
| server | 伺服器 | waterfall model | 瀑布模型 |
| flag | 旗標 | agile, Scrum, sprint | 敏捷、Scrum、衝刺 |
| terminal | 終端機 | coding agent | 程式代理 |

## References

1. Algirdas Avizienis, Jean-Claude Laprie, Brian Randell, and Carl Landwehr, "Basic Concepts and Taxonomy of Dependable and Secure Computing", *IEEE Transactions on Dependable and Secure Computing* 1(1), 2004, pp. 11–33. [Copy of an author](https://www.landwehr.org/2004-aviz-laprie-randell.pdf). Section 2 defines fault, error, and failure.
2. Peter Naur and Brian Randell (editors), *Software Engineering: Report on a Conference Sponsored by the NATO Science Committee, Garmisch, Germany, 7th to 11th October 1968*, NATO, 1969. The introduction explains the title. The argument about a crisis is in the first chapters. Worth reading in parts.
3. Frederick P. Brooks, ["No Silver Bullet: Essence and Accidents of Software Engineering"](https://techreports.cs.unc.edu/papers/86-020.pdf), Technical Report TR86-020, University of North Carolina at Chapel Hill, September 1986. Worth reading in full.
4. Meir M. Lehman, "Programs, Life Cycles, and Laws of Software Evolution", *Proceedings of the IEEE* 68(9), 1980, pp. 1060–1076. [doi:10.1109/proc.1980.11805](https://doi.org/10.1109/proc.1980.11805). The first law, "Continuing Change".
5. Stephen R. Schach, Bo Jin, Liguo Yu, Gillian Z. Heller, and Jeff Offutt, "Determining the Distribution of Maintenance Categories: Survey versus Measurement", *Empirical Software Engineering* 8, 2003, pp. 351–365. [doi:10.1023/A:1025368318006](https://doi.org/10.1023/A:1025368318006). We take the numbers of the survey of 1978 (Lientz, Swanson, and Tompkins) from this paper, and did not read the survey itself.
6. Tim Menzies, William Nichols, Forrest Shull, and Lucas Layman, ["Are Delayed Issues Harder to Resolve? Revisiting Cost-to-Fix of Defects throughout the Lifecycle"](https://arxiv.org/abs/1609.04886), 2016. Also our source for the history of the claim.
7. U.S. Securities and Exchange Commission, *In the Matter of Knight Capital Americas LLC*, Release No. 34-70694, October 16, 2013. With a [press release](https://www.sec.gov/newsroom/press-releases/2013-222). Paragraphs 13 to 19 and 26 to 27 are the core. Knight agreed to the order without admitting or denying the findings. Worth reading in full.
8. Joel Becker, Nate Rush, Elizabeth Barnes, and David Rein, ["Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity"](https://arxiv.org/abs/2507.09089), METR, July 2025.
9. METR, ["We are Changing our Developer Productivity Experiment Design"](https://metr.org/blog/2026-02-24-uplift-update/), February 24, 2026. The source of all three intervals in Figure 1.11. The page does not say of which kind they are. The paper of 2025 uses 95% intervals.
10. Winston W. Royce, ["Managing the Development of Large Software Systems"](https://www.praxisframework.org/files/royce1970.pdf), *Proceedings of IEEE WESCON*, August 1970. Eleven pages, worth reading in full.
11. Ken Schwaber and Jeff Sutherland, [*The Scrum Guide*](https://scrumguides.org/scrum-guide.html), November 2020.
12. David J. Anderson, ["A History of Kanban for Creative Knowledge Work"](https://djaa.com/?p=9477). His own account of his own method.
13. John Allspaw and Paul Hammond, "10+ Deploys per Day: Dev and Ops Cooperation at Flickr", talk at the Velocity conference, June 2009, and Patrick Debois, who organized the first DevOpsDays in Ghent in the same year. We know both from summaries, not from recordings.
14. Marco Kuhrmann and others, "What Makes Agile Software Development Agile?", *IEEE Transactions on Software Engineering*, 2021. [arXiv 2109.11435](https://arxiv.org/abs/2109.11435).
