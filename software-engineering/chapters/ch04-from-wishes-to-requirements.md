# Chapter 4. From wishes to requirements

The double booking of Chapter 1 is repaired. Version 0.2.1 compares every pair of times, and nobody has stood in front of a taken room since. Then Ana, at the front desk, has a new wish: "The chess club wants the green room every Tuesday until June. Can the program do that?"

It sounds like an hour of work. This chapter shows that the sentence describes at least nine different programs, and how to find out which one Ana needs. Most of the work is not programming. It is asking, writing down, and checking what was written.

By the end of the chapter you should be able to:

- find the need behind a wish, and the questions that nobody has answered;
- write a requirement so that a wrong program can be recognized;
- build a table of examples that rejects wrong programs and accepts all right ones;
- separate what a program must do from what you assume about the world;
- say what surveys and experiments know about all this, and what they do not.

You need Chapter 1, and from Chapter 2 how to start a program by typing.

## 4.1 One sentence, nine programs

### Counting the meanings

The next Tuesday is March 23, 2027. "Until June" can mean three things. The last evening is in May. Or it is June 1, the first Tuesday of June. Or it is June 29, because "until June" includes June. And there is a problem that Ana does not know: on April 20, a yoga course has the green room. A program can then refuse the whole request, skip this evening, or give the club another room for one evening.

<figure>
<img src="../figures/fig4-1.svg" width="680" alt="Fifteen Tuesdays from March 23 to June 29, 2027. April 20 is taken. If until June means before June, there are 10 Tuesdays, up to the first in June 11, through June 15. If one is taken, a program can refuse everything, skip that day, or take another room. So the number of booked evenings is 0, 9, or 10; 0, 10, or 11; 0, 14, or 15.">
<figcaption><b>Figure 4.1</b> Three meanings of "until June", times three ways to treat a taken evening. The numbers in the boxes say how many evenings are booked. Each of the nine programs does what the sentence says.</figcaption>
</figure>

If you begin to program now, you choose one of the nine without noticing. Perhaps you never see that there was a choice. The chess club will see it, on an evening in June, in front of a closed door.

No tool can find this fault. The program compiles, all its tests pass, and it does exactly what its author meant. It is the wrong program.

### What a requirement is

A **requirement** is a statement about what must be true when the program is in use, written so that one can decide whether it is true. "Weekly bookings should work well" is a wish. "The booking includes the last day that the person names" is a requirement: take any program, name a last day, look.

A good requirement does two jobs. It rejects wrong programs. And it *leaves open* what nobody needs to decide, so that the programmer can choose the simplest way. We will measure both.

A **constraint** is something else: a limit on *how* the program is made, such as "in the language C" or "with the computer at the desk".

### Check yourself

1. Ana adds: "And every group may have at most two evenings a week." Find two different meanings.
2. Which of these can be decided by looking at a running program? (a) "The list is easy to read." (b) "The list shows the earliest booking first." (c) "The program is written in C."

<details><summary>Answers</summary>

1. For example: is a week Monday to Sunday, or any seven days? Does a canceled evening count? Is a group the same as the name that somebody types?
2. Only (b). For (a), you would first have to agree on a test, for example that five of six people find their booking within ten seconds. (c) can be decided, but by reading the source, not by running it. It is a constraint, and a constraint needs a reason: who needs C, and why?

</details>

## 4.2 The need behind the wish

### Five questions

Mina does not ask Ana "What exactly do you want?" People can seldom answer that. She asks about the past and about real cases:

> **Mina:** How do you do it today, for a group that comes every week?<br>
> **Ana:** I type it in fifteen times. For fourteen groups.<br>
> **Mina:** When did that last go wrong?<br>
> **Ana:** In January. One evening was taken, the program said "sorry", and I didn't see it, because I was already typing the next one. The dance group stood outside.<br>
> **Mina:** If one evening of fifteen is taken, what do you want?<br>
> **Ana:** The other fourteen, of course! And I must know which one is missing, so that I can call them.<br>
> **Mina:** And "until June"?<br>
> **Ana:** I asked them. Their last evening is June 1, and they do want that one.<br>
> **Mina:** What if it can't find a room for that one evening?<br>
> **Ana:** No, no other room. They have their boards in the green one.

After two minutes, one of the nine programs is left.

<figure>
<img src="../figures/fig4-2.svg" width="680" alt="Four pictures of the nine programs. At first all nine are possible. After the answer the other fourteen, of course, six are left. After June 1, that one too, two are left. After no other room, one is left.">
<figcaption><b>Figure 4.2</b> The nine programs of Figure 4.1, and what three answers do to them. Each answer costs seconds. Each of the removed programs would have cost days.</figcaption>
</figure>

And something more important has come out. The first need was not "less typing". It was that *no group stands in front of a taken room without knowing it*. A program that saves all the typing and skips April 20 in silence would make things worse.

These questions work in most conversations of this kind:

1. How do you do it today? Show me.
2. When did it last go wrong? What happened then?
3. What happens if ...? (Take the special cases: nothing, one, many, twice, too late, somebody else.)
4. Who else is touched by this? (Here: the groups, the cleaners, and whoever is at the desk when Ana is on vacation.) People with an interest in the result are called **stakeholders**.
5. If we could do only half of it, which half?

A wish is often a solution in disguise. "I want a button that forbids late canceling" is a solution. The need behind it is that the room does not stay empty. You will take that conversation apart in the lab.

Where you can, do not only ask, but watch. People leave out what they do without thinking. Ana never mentioned that she reads the list aloud on the phone.

### The program and the world

Look at the need again: no group stands in front of a taken room without knowing it. Can the program guarantee that? No. It can only name the taken day on Ana's screen. Then Ana has to read it and call the club.

Michael Jackson, an English researcher of software methods, described this in a series of papers in the 1990s [1]. He separates three kinds of statements:

- **R**, the requirement: what we want to be true *in the world*. No member comes to a taken room.
- **S**, the specification: what the program does at its border, where the world can see it. It names every day that is taken.
- **E**, facts about the environment: what is true there anyway, whatever the program does. Ana reads the answer and calls the club, and the club tells its members.

<figure>
<img src="../figures/fig4-3.svg" width="680" alt="Three boxes. In the world: what people need, for example nobody stands in front of a taken room. At the border: what the program sees and says, for example it names each day that is taken. Below: facts about the world on which both rest, for example Ana reads the answer and calls the club, and the club tells its members. Specification and facts together must give the requirement.">
<figcaption><b>Figure 4.3</b> The program alone never fulfills the need. It does so only together with facts about the world. These facts cannot be programmed, so somebody has to check them.</figcaption>
</figure>

The three belong together: *if E is true, and the program does S, then R follows.* So there are two ways to fail. The program can break S. Or S is perfect, and E is not true.

### An ambulance service that needed a perfect world

The second way sounds harmless. In October 1992 it was not.

The London Ambulance Service carried over 5,000 patients a day. Until then, people in the control room had decided which ambulance goes where. For some months, a computer had helped them, with paper as a backup. Now the new system was to decide alone, without paper. It knew the position of each vehicle by radio, and its state by buttons that the crews pressed: on the way, arrived, free. It went into full use on October 26. The next day, the service gave up and went back to a half-manual way. An official inquiry reported four months later [2].

Its main result is surprising. On these two days, the computer system "itself did not fail in a technical sense". It worked as its designers had planned. The written specification was very detailed. But the design needed nearly perfect information about where each vehicle was and what it was doing, all the time. In terms of Figure 4.3, E said: *the positions are right, and every crew presses the right button at the right moment*.

That was not true in London. There were places without radio contact. Crews under pressure pressed the wrong button, or none, or took another vehicle. And each mistake made the next one more likely:

<figure>
<img src="../figures/fig4-4.svg" width="680" alt="A circle that makes itself stronger. The system knows fewer correct positions. So it sends wrong or doubled ambulances. So people wait and call again. So there are more messages and calls, and the staff cannot correct the positions. The circle begins again.">
<figcaption><b>Figure 4.4</b> A circle that feeds itself, drawn after the report. With the paper system, people had noticed and corrected wrong positions. In the new way of working, this was hardly possible any more.</figcaption>
</figure>

The number of accidents on these days was normal. Many of the calls came from people who called again because no ambulance had arrived. The report lists eleven possible reasons why the system did not know the right place or state of an ambulance, often several at once. Other causes were that the software was not finished, not fully tested, and had known faults; that the training was incomplete; that the time was far too short; and that the crews had hardly been asked about a system that changed their daily work. Newspapers wrote about deaths. The report asks them to make clear that in no case had a court found that a late ambulance caused a death.

(A week later, on November 4, the system also failed in the first way: a small mistake in a program stopped it completely, and the change to the second machine had not been tested.)

What should you take from this? Write down E, not only S. For each fact, ask who can confirm it, and what the program does when it is not true for once. "The crew presses the button" should have led to the next question: and if not?

**Evidence: medium.** This is one incident, examined carefully by three experts from outside the service, for the health authority that was responsible for it. It shows how such a failure works, not how often it happens.

### Check yourself

1. A program opens the door of the center at 8:00 and locks it at 22:00. R: nobody is locked in at night. What is S? Name two facts E that must be true.
2. Which question to the ambulance crews could have shown the problem early?

<details><summary>Answers</summary>

1. S: the program locks the door at 22:00 every day. E, for example: everybody has left by 22:00, or the door can always be opened from inside; the clock of the computer is right; there is electric power. The first one is doubtful, so ask for a door that opens from inside.
2. For example: "Show me what you do on your last call of a busy night, with the buttons." Or: "When did you last use another vehicle than the one on the plan?"

</details>

## 4.3 Writing it down

### The parts of a requirement

Memory is short, and Mina is not the only one who has to know. So she writes. In 2009, engineers at Rolls-Royce, who had to read rules for the control of jet engines, published a simple pattern that helps [3]. It is known as EARS. A requirement names a condition, the system, and what the system does, always in this order:

- *When* something happens, the program must do this.
- *While* some state lasts, the program must do this.
- *If* something unwanted happens, *then* the program must do this.
- Without a condition: the program must always do this.

(EARS has one more word, *Where*, for functions that only some versions have, and the conditions can be combined.)

<figure>
<img src="../figures/fig4-5.svg" width="680" alt="The parts of requirement R2. A number, R2. A condition, If the room is taken on one of the days. The system, the program. The strength, must. The response, skip this day and name it. The rows that check it, 2.">
<figcaption><b>Figure 4.5</b> One requirement and its parts. A part that you cannot fill shows a question that nobody has asked yet.</figcaption>
</figure>

The words for strength, *must*, *should*, and *may*, have a fixed meaning in many documents. It comes from a note of three pages for the people who write the rules of the internet, from 1997 [4]. If everything is a *must*, nobody knows what to give up when time gets short.

These are Mina's requirements for the weekly booking:

> **R1.** When somebody asks for a weekly booking, the program must book the room on the first day and on the same weekday of every following week, up to and including the last day that the person names, for at most one year. [1, 3, 4]<br>
> **R2.** If the room is taken on one of these days, the program must skip this day and name it. [2]<br>
> **R3.** If the last day is before the first day, the program must book nothing and say why. [5]<br>
> **R4.** With 1,000 bookings in the file, the answer must come within one second on the computer at the desk.<br>
> **R5.** The program should not need more typing than a single booking plus the last day.<br>
> **Assumed:** whoever types reads the answer and calls the group if a day is missing. *(Ana, March 19)*<br>
> **Open:** what happens with a request for more than a year? *(ask Ana)*<br>
> **Not now:** bookings every two weeks; other rooms as a replacement.

The numbers in brackets are explained in the next section. R1 to R3 say what the program does. R4 is about *how well* it does it. Such a requirement is called a **quality requirement** (also *nonfunctional*). It needs a number and a situation, or it is only a wish. Chapter 17 is about these.

The last three lines are worth as much as the others. "Assumed" is E. "Open" is a question that nobody has answered yet, and it says so. "Not now" lists what a reader could reasonably expect and will not get. It saves the discussion in April about why there is no button for every second week.

### Words that hide a question

Some words sound like an answer and are a question:

| It says | Ask |
|---|---|
| fast, quickly | How many seconds, with how much data, on which machine? |
| easy, user-friendly | Who, doing what, how often successful? |
| normally, usually | And otherwise? |
| and so on, etc. | What else exactly? |
| the user | Ana, the chess club, or the treasurer? |
| is refused | With which message? What stays as it was? |
| all, never, always | Really? Also on the first day, and when the disk is full? |

### The price

Writing everything exactly costs time, and most of it is wasted if the wish changes next week. The specification of the ambulance system was detailed and prescriptive, and still wrong where it mattered. So how much is enough?

Compare two costs: writing the line now, and finding the misunderstanding later. For "which color is the heading", a wrong guess costs a minute to change. For "does the last day count", it costs an evening of the chess club and some trust. For the button in the ambulance, it helped to bring down the ambulance system of a city. Write down first what is *expensive to get wrong and easy to misunderstand*, and what several people have to build on. Leave open what one person can decide and change alone.

<figure>
<img src="../figures/fig4-6.svg" width="680" alt="Where writing pays. To the right: easy to misunderstand. Upward: expensive if it is wrong. The color of a heading is at the bottom left: decide alone. The message text is easy to misunderstand and cheap. The file format is expensive and rarely misunderstood. Does the last day count, and which button does the crew press, are at the top right: write these down first.">
<figcaption><b>Figure 4.6</b> Two questions decide how much to write: what does a mistake cost, and how easily does it happen? The effort belongs in the upper right corner.</figcaption>
</figure>

### Check yourself

1. Rewrite with the pattern of Figure 4.5: "Bookings in the past are obviously not allowed."
2. What is wrong with this requirement? "R9. The program must store the bookings in a text file with one line for each."

<details><summary>Answers</summary>

1. For example: "If the day of a booking is before today, then the program must book nothing and say that the day has passed." It raises a question at once: what about today at 9:00, if it is now 9:20?
2. It describes a solution, not a need. Perhaps the need is that Ana can read the bookings when the program does not run, or make a copy. If another program must read this file, the form is a real constraint, and then "one line for each" is not exact enough.

</details>

## 4.4 Examples that decide

### A row is a small test

R1 says "up to and including the last day". That is clear to you and me. Is it clear to somebody who reads English as a third language, at the end of a long day? An example is clear to everybody:

| | First day | Last day | Already taken | Answer |
|---|---|---|---|---|
| 1 | April 6, 2027 | April 20 | | booked: April 6, 13, 20 |
| 2 | April 6 | April 20 | April 13 | booked: April 6, 20; taken: April 13 |
| 3 | April 27 | May 4 | | booked: April 27, May 4 |
| 4 | February 22, 2028 | March 7 | | booked: February 22, 29, March 7 |
| 5 | April 6 | March 30 | | nothing booked; a message says why |

Ana can check this table without knowing anything about programs. And a machine can check it too: each row says what goes in and what must come out. In 2002, Ward Cunningham built a tool called Fit for this idea. The customers write tables, and the tool compares the program with them [5].

### How good is a table?

Any table looks convincing. We can measure it. We wrote eight wrong programs for the weekly booking. Each contains a mistake that a person could really make: one stops a week too early, one skips a taken day in silence, one believes that April has 31 days. A good table must reject all eight.

<figure>
<img src="../figures/fig4-7.svg" width="680" alt="Eight wrong programs and three right ones against five examples. A cross means that the program fails on this row. The first row rejects two wrong programs. After five rows, all eight are rejected, and no right one is.">
<figcaption><b>Figure 4.7</b> Eight wrong programs and three right ones, tried on the five rows. The easy example in row 1 finds only two of the eight. Each further row is there because it finds something that the others miss.</figcaption>
</figure>

Row 1 is the example that comes to mind first, and it lets six of eight wrong programs pass. The others come from asking where something changes: a day is taken, a month ends, February has 29 days, the two days are in the wrong order. Such places are called **boundaries**, and mistakes gather there. Chapter 7 makes a method of this.

### Too strict is wrong, too

One more row would be easy to add: a request for more than a year. What should the answer be? R1 speaks only about requests up to one year, and the rest is on Mina's list as open. If you write down your own guess, the table rejects programs with which Ana would be just as happy.

<figure>
<img src="../figures/fig4-8.svg" width="680" alt="Three tables against the same eleven programs. With one row, 6 wrong programs are accepted: too loose. With five rows, all 3 right and no wrong ones are accepted. With a sixth row about a question that nobody has decided, 2 right programs are rejected: too strict.">
<figcaption><b>Figure 4.8</b> The same eleven programs against three tables. The three right programs differ in one thing: what they do with a request for more than a year. A row about this question decides something that nobody has decided.</figcaption>
</figure>

So a table can fail in two directions, and each has its cure. If wrong programs pass, it is **too loose**, and you add a row. If right programs are rejected, it is **too strict**, and you have found a question for Ana, not for you. The honest places for such a question are the lines "Open" and "Not now". This way of judging, by the wrong programs that are rejected and the right ones that are accepted, will come back for specifications (Chapter 5), for tests (Chapters 7 and 8), and for tasks that you give to a coding agent (Chapter 15).

A table never replaces the sentences. Five rows are true for infinitely many strange programs, for example one that knows only these five answers. The sentence says the rule, and the rows show that we understand the rule in the same way. If they disagree, ask.

### From the requirement to the program and back

The brackets after R1 to R3 name the rows that check them. This is a **trace**: a link from the requirement to its proof. It answers two questions quickly. Is there a requirement that nobody checks? (R4 and R5 have no row. R4 needs a measurement, and for R5 it is enough to look.) And if Ana changes her mind about R2, what must change with it?

<figure>
<img src="../figures/fig4-9.svg" width="680" alt="The trace of one need. Need: no group at a taken room. Requirement R2: skip the day and name it. Row 2 of the table: April 13 is taken. Code: the line that prints taken. Output: taken: 2027-04-20. Arrows go in both directions.">
<figcaption><b>Figure 4.9</b> One trace, from the need to the program. Read to the right, it shows what is not checked yet. Read to the left, it explains to a stranger why a line of code exists.</figcaption>
</figure>

In version 0.3, `slot` has the new command. The function behind it is 22 lines long, and most of them come directly from a requirement:

```text
$ ./slot repeat green 2027-03-23 18 20 chess 2027-06-01
taken:  2027-04-20
booked: 10 days, numbers 2 to 11

```

### Check yourself

1. Which row of the table rejects a program that books the club twice on the same day if somebody types the request twice?
2. Somebody proposes the row "April 6 to April 20, message must be: *booked: 3 days*". Is this too strict?

<details><summary>Answers</summary>

1. None. We found a gap. A new row would say: April 6 is already taken *by the chess club itself*. The answer follows from R2: it is taken, so it is skipped and named.
2. It depends on who reads the message. If only people read it, the exact words are the programmer's choice, and the row rejects right programs. If another program reads it, the words are a part of the interface and must be fixed.

</details>

## 4.5 From thick documents to short cards, and back a little

### Documents

In the classic way of working, the requirements were a document, finished and signed before the design began. In 1970, Winston Royce, who managed large software projects for space flight, wrote that a program for 5 million dollars needs a description of about 1,500 pages, compared with 30 pages for hardware of the same price [6]. His reason is easy to understand. As long as nothing else exists, the document *is* the software, and one can only discuss what is written. Where many companies build one system together, or where a mistake can kill, large documents are still normal.

The price is known, too. The people who know what is needed do not read 1,500 pages. The document is old before it is finished. And a signature does not make a sentence true.

### Cards

Around 2000, teams that wanted to work in short rounds went to the other extreme. In *Extreme Programming*, a requirement is a **user story**: one or two sentences on a card. A form that many teams use is:

> As the person at the desk, I want to book a room for every week, so that no group stands in front of a taken room.

Ron Jeffries explained in 2001 that the card is not the requirement [7]. It is a reminder. It has three parts: the *card*, the *conversation* with the customer about it, and the *confirmation*, which are examples that show when it is done, preferably as automatic tests. Teams that take over only the card keep the form and lose what makes it work. In our case, the card alone would have allowed all nine programs.

### Today

Many teams mix both. A story or a ticket describes a small wish. For larger ones, somebody writes a document *before* the work begins, and others comment on it. An engineer described in 2020 how this is done at Google [8]. Such a **design document** has one to three pages for a small change, and ten to twenty for a larger project. It is mostly about the solution: above all, the alternatives and their trade-offs. But it begins with the context, the goals, and the *non-goals*, and these are the requirements. Non-goals are not things like "it must not crash". They are what one could reasonably want and what is deliberately left out, just like Mina's "Not now".

**Evidence: opinion.** We know of no good experiment that compares a document, a card, and a design document on the same project. What we have are reports by people who were content with their way. Choose by the price of a misunderstanding, by the number of people, and by how easily you can ask again.

### What goes wrong, according to those who do it

How often are requirements the problem? You will meet the claim that most projects fail because of them. Be careful, since numbers of this kind often come from surveys with unclear definitions. Two researchers examined the best known one, the "Chaos Report" on failed projects, and found its definition of success so one-sided that the numbers mean little [9]. A project counts as a success if it keeps to its first estimate of time, cost, and functions, even if the estimate was nonsense.

A more careful survey asked 228 organizations in 10 countries in 2014 and 2015 which problems with requirements they have [10].

<figure>
<img src="../figures/fig4-10.svg" width="680" alt="Problems with requirements that 228 organizations named among their five most important: incomplete or hidden requirements 48 percent, communication between team and customer 41, goals that keep changing 33, requirements that are too abstract 33, not enough time 32.">
<figcaption><b>Figure 4.10</b> The five problems named most often. The first is about what is <em>missing</em>, not about what is written badly. The pattern of Figure 4.5 finds a missing part of a sentence, but not a missing sentence. For that, you have to ask.</figcaption>
</figure>

**Evidence: medium.** The survey is large and its method is open. But one person answered for each organization, those who were invited were not a random choice, and people tend to see the causes of trouble outside their own work.

### Check yourself

1. A story says: "As a user, I want a fast search." Name three things that are missing.
2. A project was planned for 100 days and took 100 days, because the team left out the half that turned out to be difficult. Success?

<details><summary>Answers</summary>

1. Who searches, and for what? What is the benefit, the "so that"? And the confirmation: how fast, with how much data? "As a user" is also a sign that nobody thought of a real person.
2. For somebody who only looks at time and money, yes. The Chaos Report also counts the planned functions, so there it is not. For the users, that depends on which half it was. This is why "success" needs a definition before you count.

</details>

## 4.6 Is it the right thing at all?

### Watching people use it

You can fulfill every requirement and still have built something that people cannot use. The cheapest way to find out is a **usability test**: give the program to a few people, or a drawing of it on paper, name a task, and be silent. "Book the green room for the chess club, every Tuesday until June 1." Do not help. Write down where they stop, what they try, and what they say. It is hard to watch without explaining. But you cannot sit next to every user later.

How many people do you need? Jakob Nielsen gave the famous answer: five [11]. In his data, one user met on average 31% of the problems. If that is so, five users find $`1 - 0.69^5 = 84\%`$. It is better, he says, to watch five, repair, and watch five others, than to watch fifteen at once.

<figure>
<img src="../figures/fig4-11.svg" width="680" alt="The share of the known problems found by a number of users. The curve of the formula with 31 percent per user reaches 84 percent at 5 users. In another study, single groups of 5 found between 55 and 99 percent, groups of 10 at least 80, groups of 20 at least 95.">
<figcaption><b>Figure 4.11</b> The gray curve is Nielsen's formula. The colored marks come from a study by Laura Faulkner with 60 users, in which many groups were drawn by chance: some groups of five found 99% of the problems, others only 55%.</figcaption>
</figure>

**Evidence: disputed.** Faulkner's study shows what the average hides: with five people you *may* find nearly everything, or only half [12]. The 31% also differs from program to program. What both sides agree on is more useful. Watching a few people is much better than watching nobody, and one should do it more than once. If a missed problem can hurt somebody, five are not enough.

### Asking the numbers

Can experienced people tell in advance which idea will help? Large websites can test this, because they show the new version to one half of their visitors, chosen by chance, and the old one to the other half. This is the randomized trial of Chapter 1 again, here called an **A/B test**. A group at Microsoft reported in 2009 that only about one third of the ideas improved the number that they were meant to improve [13]. All of them had been considered good enough to build.

**Evidence: medium.** These are a company's own numbers, from websites with many visitors, and one tests mainly ideas that are in doubt. The authors also run the platform for such experiments, so they have an interest in showing that experiments are needed. But they name similar reports from other companies.

For our community center, an A/B test makes no sense: too few users. The conclusion holds all the same. *An idea is a guess, and your own idea, too.* So make the guess cheap: a drawing, a list on paper for two weeks, one room instead of three.

### Choosing

Wishes always come faster than programs. To choose, estimate the benefit and the cost with numbers, even rough ones. Mina asks how often something happens and how long it takes:

| Wish | Benefit in half a year | Work |
|---|---|---|
| weekly bookings | 14 groups × 14 saved bookings × 1 minute = about 200 minutes, and fewer groups at a taken room | 2 days |
| a fee for late canceling | about 10 empty evenings less, says Ana | 2 days, and a talk with Lou, who keeps the money |
| print a nice bill | 14 bills × 5 minutes = 70 minutes | 3 days |

Look at the first row. (For each group, one of the 15 bookings still has to be typed.) The saved typing alone, 3.3 hours in half a year, would pay for two days of work only after more than two years:

<figure>
<img src="../figures/fig4-12.svg" width="680" alt="Saved typing against the cost of the work. The work costs 16 hours at once. The program saves 3.3 hours in each half year. After 5 half years it has saved 16.3 hours, so the work is paid back after about two and a half years.">
<figcaption><b>Figure 4.12</b> The saved typing against the work, in hours. By this argument alone, the weekly booking is a bad idea.</figcaption>
</figure>

If the typing were the need, the right answer would be: do not build it. What decides is the group that does not stand outside any more. A number that is only roughly right can still show which argument carries the weight.

### Check yourself

1. You watch five people. All five manage the task, but three first type the days in the wrong order. Success?
2. Use the formula with 20% instead of 31% for each user. How many users do you need to find 80%?

<details><summary>Answers</summary>

1. The task was done, so the requirement is fulfilled. But three of five is a clear sign. Either accept both orders, or show the right one in the message. Next time, watch five people with the new version.
2. $1 - 0.8^n \ge 0.8$ means $0.8^n \le 0.2$. $0.8^7 = 0.21$ and $0.8^8 = 0.17$, so 8.

</details>

## 4.7 Tools and limits

### What a machine may do here

A language model is a good partner for finding gaps. Give it your requirements and ask: which questions are open, which words are vague, which cases have no example? It will name many, some of them useless, and choosing takes you minutes. It can turn a conversation that you wrote down into a first list, propose rows for the table, and write the eight wrong programs that test your table.

Keep two things. First, *the answers*. A model that is asked what Ana wants will answer, fluently and without having met Ana. Its guess about the last day in June is one of the nine programs. Mark each line with its source, as in "Ana, March 19", and treat a line without a source as a question. Second, *the visit*. No model sees that Ana reads the list aloud on the phone.

This chapter matters more with such tools, not less. If the program is written in minutes, a wrong wish also becomes a wrong program in minutes.

### Limits

We had one customer who was friendly, close by, and had time. With a thousand users, nobody can ask everybody, and wishes contradict each other. With a contract between two companies, a change of a requirement is a question of money. And in fields such as medicine or flight, laws say which documents must exist. The questions of this chapter stay the same there. The forms get longer.

## Summary

- A wish usually describes many programs. Count the meanings before you choose one.
- Ask about the past, about special cases, and about the last failure. A wish is often a solution, so look for the need.
- The need lies in the world. The program can fulfill it only together with **facts about the world**. Write these down and check them.
- A requirement has a condition, a strength (must, should, may), and an effect that one can see. Vague words hide questions.
- Examples decide what sentences leave unclear. Judge a table by the wrong programs that it rejects *and* by the right ones that it accepts.
- "Not now" and the list of open questions are part of the result.
- Watch real people, more than once. Even experienced people are often wrong about their own ideas.

## Lab 4. When is it too late?

"Make people cancel earlier" is Ana's next wish. The lab contains the conversation about it, with all its detours. It takes about 60 minutes. Download [lab-04.zip](https://leorium.com/software-engineering/downloads/lab-04.zip) and run `sh run.sh`. 5 of 25 checks pass before you start.

1. **Read** (15 minutes). `interview.txt` is the conversation of Mina, Ana, and Lou, who keeps the money. In `said.txt` are eight statements. Does the conversation ask for it in the end, does it say the opposite, or has nobody decided it?
2. **Write** (20 minutes). At least five requirements in `requirements.txt`, in the form of Figure 4.5, each with the rows that check it. The test only looks at the form. Whether they are true, and whether the named rows really check them, you have to judge yourself, or ask a friend who has read the conversation.
3. **Decide by examples** (25 minutes). Fill `table.txt`. Eight wrong programs must fail in at least one row, and three right ones, which differ only in what nobody has decided, must agree with all. If the test says that you and a right program disagree, read the conversation again before you change anything.

<details><summary>Hints</summary>

- Part 1: people change their minds. Only the end of the conversation counts.
- Part 3: go through your requirements. For each one, ask how a careless programmer would get it wrong, and write a row in which that shows.
- Part 3: for a first late cancellation, every fee is hidden. Use a group that has canceled late before.
- Part 3: at a limit, use two rows, one exactly on it and one just beyond it.

</details>

## Quiz 4

Work on paper. Plan 60 minutes.

1. "The program sends a reminder one day before the booking." Find four questions that this sentence leaves open.
2. Divide into R, S, and E: (a) The traffic light shows green for only one direction at a time. (b) No two cars crash at the crossing. (c) Drivers stop at red.
3. Rewrite so that it can be decided: "The list should load quickly even if there are many bookings."
4. A requirement reads: "If the disk is full, then the program must keep the old bookings and say that the new one was not saved." Name the parts of Figure 4.5. Why is this better than "The program must handle a full disk"?
5. A table for the rule "rooms can be booked from 8:00 to 22:00" has one row: 10:00 to 12:00, allowed. Write four more rows that reject as many wrong programs as possible. Which wrong program does each of them reject?
6. **Calculate.** A table rejects 6 of 8 wrong programs and accepts 1 of 3 right ones. Which kind of mistake does it have? What do you do first, and why?
7. **Find the flaw.** "Our requirement is complete: it has 40 pages, all agreed on by the customer." Give two reasons why the ambulance system speaks against this.
8. **Compare.** A team of three builds a website for a shop on the same street. A team of 200 in four companies builds the brakes of a train. For each, choose between cards, a design document, and a full specification, and give the price of your choice.
9. **Calculate.** A mistake about the meaning of a sentence happens in 1 of 10 requirements. Finding it by an example takes 6 minutes for each requirement. Repairing it after the release takes 5 hours. Is it worth writing examples for all of 50 requirements? At which rate of mistakes does it stop being worth it?
10. **Design.** The center wants to charge groups that do not come. Write the need, two solutions, and one fact about the world for each solution that must be true.
11. **Judge.** A manager says: "Microsoft found that two thirds of all ideas are useless. So we should build only what the customers ask for." What does the study say, and what does it not say?
12. **Decide.** Mina has three days. Ana wants the bill, because Lou keeps asking. Two groups have complained about the door that is locked too early. A teacher asks for bookings every two weeks. Which three questions do you ask before you choose, and which answer would make each of the wishes the first one?

<details><summary>Answers</summary>

1. For example: One day before means 24 hours before, or on the day before at a fixed time? To whom, if a group has five members? By which way: e-mail, phone? What if the booking is made on the same day, or was canceled? What if the reminder cannot be delivered? For weekly bookings, every week?

2. (a) is S, what the machine does at its border. (b) is R, the need in the world. (c) is E, a fact about the environment, and it is not always true, which is why there is a short time in which all directions are red.

3. For example: "With 10,000 bookings in the file, the list of one day must appear within one second on the computer at the desk." The numbers have to come from somebody who knows the center. They are the first thing to ask.

4. Condition: the disk is full. System: the program. Strength: must. Effect: the old bookings are still there, and a message is shown. "Handle" says nothing about what one can see. A program that writes half a file and prints "error" has also handled it.

5. For example: 8:00 to 9:00, allowed, rejects a program that uses "later than 8:00". 21:00 to 22:00, allowed, rejects one that does not allow the last hour. 7:30 to 8:30, refused, rejects one that only looks at the end. 21:30 to 22:30, refused, rejects one that only looks at the beginning.

6. Both. It is too loose, since 2 wrong ones pass, and too strict, since 2 right ones are rejected. Start with the right ones that are rejected: find the row that they fail, and ask whether somebody has decided this point. A row that is wrong can also make it look as if wrong programs were rejected for a good reason. After removing it, count the wrong ones again.

7. The specification there was also very detailed. What was missing was not a page but a doubt: the facts about the world on which it rested were not checked. And the people who had to press the buttons were hardly asked, so "the customer" who agreed was not the one who knew. Also, the number of pages measures work, not truth.

8. The shop: cards and conversations, because asking again costs a walk across the street. Price: little is written down, so knowledge is lost if one of the three leaves. Perhaps a page of design for the payment. The brakes: a full specification, because lives depend on it, the companies cannot ask each other every day, and the law asks for proof. Price: much time, and each change is slow. Within one of the companies, design documents are useful in addition.

9. Examples: 50 × 6 minutes = 5 hours. Expected mistakes: 5, times 5 hours of repair = 25 hours. So yes, if the examples find most of them: even if they find only one in five, they save 5 hours, which is break-even. With perfect examples, the break-even rate is where 50 × rate × 5 hours = 5 hours, so 2%, or 1 in 50. The calculation leaves out that a mistake after the release also costs trust.

10. For example. Need: no room stays empty while others want it. Solution 1: a fee for groups that do not come. Fact: somebody notices that the room was empty. Solution 2: a group confirms on the day before, or the room becomes free. Fact: groups read messages on the day before, and others can come at short notice. The second one fulfills the need better, since a fee brings money but does not fill the room.

11. It says: of the ideas that were tested at one company, on websites with many visitors, about one third improved the number that they were aimed at. The rest either changed little or made it worse. It does not say that customers have better ideas. Their wishes are ideas as well, and often solutions in disguise. What follows is: test ideas cheaply before you build them completely, whoever had them.

12. How often does it happen, and to how many people? What happens if we do nothing? What is the smallest thing that would help? The door comes first if people stand outside or, worse, are locked in, and then it may not be a question for the program at all, but one for the caretaker. The bill comes first if without it money is lost or a rule is broken. The bookings every two weeks come first if several groups need them and type a lot today. If you have no answers, the smallest step is to ask, which takes an hour, not three days.

If you missed question 1, 2, or 7, reread Section 4.2. For 3 and 4, reread 4.3; for 5 and 6, 4.4; for 8, 4.5; and for 9 to 12, Sections 4.3 and 4.6.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| requirement | 需求 | user story | 使用者故事 |
| quality (nonfunctional) requirement | 品質(非功能性)需求 | design document | 設計文件 |
| constraint | 限制條件 | goal, non-goal | 目標、非目標 |
| stakeholder | 利害關係人 | boundary | 邊界 |
| specification | 規格 | trace | 追溯 |
| environment | 環境 | usability test | 易用性測試 |
| assumption | 假設 | A/B test | A/B 測試 |

## References

1. Michael Jackson, ["The Meaning of Requirements"](https://homepages.uc.edu/~niunn/courses/RE-refs/Meaning-of-Reqs.pdf), *Annals of Software Engineering* 3, 1997, pp. 5–21.
2. *[Report of the Inquiry into the London Ambulance Service](https://www.dcs.gla.ac.uk/~johnson/teaching/safety/reports/las.pdf)*, South West Thames Regional Health Authority, February 1993. Electronic version by Anthony Finkelstein. The short quotation is from paragraph 4016. Worth reading: Section 4.
3. Alistair Mavin, [EARS, the Easy Approach to Requirements Syntax](https://alistairmavin.com/ears/), read on December 24, 2026. The method was first published in 2009.
4. Scott Bradner, [RFC 2119, "Key words for use in RFCs to Indicate Requirement Levels"](https://www.rfc-editor.org/rfc/rfc2119.txt), 1997.
5. Rick Mugridge and Ward Cunningham, *Fit for Developing Software: Framework for Integrated Tests*, Prentice Hall, 2005.
6. Winston W. Royce, ["Managing the Development of Large Software Systems"](https://www.praxisframework.org/files/royce1970.pdf), *IEEE WESCON*, 1970.
7. Ron Jeffries, ["Essential XP: Card, Conversation, Confirmation"](https://ronjeffries.com/xprog/articles/expcardconversationconfirmation/), August 30, 2001.
8. Malte Ubl, ["Design Docs at Google"](https://www.industrialempathy.com/posts/design-docs-at-google/), 2020.
9. J. Laurenz Eveleens and Chris Verhoef, ["The Rise and Fall of the Chaos Report Figures"](https://www.cs.vu.nl/~x/chaos/chaos.pdf), *IEEE Software* 27(1), 2010, pp. 30–36.
10. Daniel Méndez Fernández and others, ["Naming the Pain in Requirements Engineering"](https://arxiv.org/pdf/1611.10288), *Empirical Software Engineering* 22, 2017. Table 9.
11. Jakob Nielsen, ["Why You Only Need to Test with 5 Users"](https://www.nngroup.com/articles/why-you-only-need-to-test-with-5-users/), March 18, 2000.
12. Laura Faulkner, ["Beyond the five-user assumption"](https://doi.org/10.3758/BF03195514), *Behavior Research Methods, Instruments, & Computers* 35, 2003, pp. 379–383. We read only its summary.
13. Ron Kohavi, Thomas Crook, and Roger Longbotham, ["Online Experimentation at Microsoft"](https://ai.stanford.edu/~ronnyk/ExPThinkWeek2009Public.pdf), 2009.
