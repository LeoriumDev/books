# Chapter 34. Teamwork and open source

Monday, November 22, 2027. "Large letters", with a guess of 6 hours, has taken 20. December 17 is four weeks away. Ana has good news: two people from the computer club, Vera and Kofi, want to help. Both know C. Both have eight hours per week. "Five instead of three," says Ana. "So the rest will be ready in three fifths of the time!"

Tomas thinks of the last time when somebody new came: Noor, who found the way through the program in May (Chapter 13). It was worth it. But it was not for free, and it was not in the first week.

Should they say yes? And if yes, what should Vera and Kofi do on their first evening? This chapter is about the part of software engineering that no compiler checks: people who have to know the same thing at the same time. Then we change the side. We become the newcomers ourselves, in a project of strangers. After this chapter you should be able to:

- calculate when additional people help, and when they delay the work;
- measure how much of a program is known by one person only, and do something about it;
- find parts of a program that belong together, though the code does not show it;
- prepare a contribution to an open project so that a stranger can accept it in ten minutes;
- judge fairly what volunteers owe you, and what you owe them.

## 34.1 Two more people

### A calculation

Let us write down what we believe, with numbers that one can argue about. A new person does not know the program. In the first week, they can do nothing useful, in the second 2 hours, then 4, then 6, and from the fifth week on all 8. Meanwhile, somebody has to explain: 4 hours for each new person in the first week, then 2, then 1. And each *pair* of people in the team needs a quarter of an hour per week to know what the other one is doing.

With three people, there are 24 hours, minus three pairs: 23.25 useful hours. In the first week with five people: the old ones have 24, the new ones 0. The explaining takes 8, and the ten pairs 2.5. Together 13.5 hours remain. The help has cost almost ten hours.

<figure>
<img src="../figures/fig34-1.svg" width="680" alt="Useful hours per week. Three people: 23.25 each week. With two more: 13.5, 21.5, 27.5, 33.5 and then 37.5.">
<figcaption><b>Figure 34.1</b> Useful hours per week, with three people and with two more from week 1. The colored area is what the help costs at first. Only at the end of week 4 is it paid back.</figcaption>
</figure>

After four weeks, the sum is 93 hours for three people and 96 for five. This is no difference, on December 17 of all days. After ten weeks, it is 232 and 321, and this is a large one. So both are right: Ana, who wants help, and Tomas, who is afraid for the date. More people are a good answer to "we have too much work" and a bad one to "we are late".

Frederick Brooks wrote it in 1975, in a sentence that is now called **Brooks's law**: more people on a late software project make it later still [1]. He himself called it an outrageous simplification. His two reasons are the two in our calculation. Training costs time of those who know the most. And if everybody has to talk to everybody, the number of conversations grows with n(n − 1)/2. In addition, some work cannot be divided at all: whoever has to wait for the result of a test does not get it earlier with nine others.

### Pairs

<figure>
<img src="../figures/fig34-2.svg" width="680" alt="3 people have 3 pairs, 5 have 10, 8 have 28.">
<figcaption><b>Figure 34.2</b> Three people are three pairs, five are ten, and eight are 28. The number of people has not even tripled, and the number of pairs is more than nine times as large.</figcaption>
</figure>

What does this do to a large team? In our model, when all have learned everything, 5 people bring 37.5 useful hours, 20 bring 112.5, and 30 bring 131. With 40, it is 125: *less* than with 30. The last ten cost more than they bring.

<figure>
<img src="../figures/fig34-3.svg" width="680" alt="Useful hours by number of people. One team: 37.5 with 5, 112.5 with 20, 131 with 30, 125 with 40. Teams of five: 293 with 40.">
<figcaption><b>Figure 34.3</b> Useful hours per week in the model when each pair costs a quarter of an hour. One large team reaches a top and falls. Teams of five, of which each talks to every other through one person, stay close to the straight line.</figcaption>
</figure>

The way out is in the same picture. Nobody forces everybody to talk to everybody. Cut the people into teams of five, and let only one person of each team talk to the other teams. Then 40 people have 80 pairs inside the teams and 28 between them, instead of 780. This works only if the *program* is cut in the same way. This is Conway's law from Section 19.5, now as a tool: modules with narrow interfaces let people work without asking.

### What has been measured

It is remarkable how open the question is outside of our model. Two groups of researchers have looked at many open projects and asked: does a person get more done in a larger team, or less? One group looked at 58 projects with more than 580,000 commits and found *less*, in every project [2]. The other one looked at 164 and found *more* in most of them. They have discussed it in public. In 2024, others calculated both again and concluded that it depends mostly on the method: which first days of a project one leaves out, and which results one filters away. Even when they corrected both, the two sides did not agree completely [3]. **Evidence: disputed.**

So do not say "science has proven Brooks's law". Say: there is a good argument for it, and with your own numbers you can calculate when help pays.

What do our three do? They say yes to Vera and Kofi, but not for the program. For four weeks, the two do work that needs no knowledge of the code. They sit with the groups in front of the new display and write down where somebody hesitates, and they photograph the rooms. In January, when no date is close, Noor explains the program to them. Noor, and not Tomas, because Noor still remembers what was hard to understand.

### Check yourself

A team of four is one week late. The date is in two weeks. The boss offers a very experienced developer from another department for exactly these two weeks. In our model: what does it bring? Which task would make sense for this person anyway?

<details><summary>Answers</summary>

In week 1, the new person brings 0 hours and costs 4, in week 2 they bring 2 and cost 2, and there are four new pairs, which cost another hour per week: together about 6 hours lost. Experience helps with the language and the tools, but not with *this* program. A task that can be cut off makes sense: something with a clear interface that needs few questions, such as testing the installation on another system, or work that takes other things away from the four, for example answering all questions from outside.
</details>

## 34.2 Who knows what

### The knowledge of one person

Thursday morning. Tomas has a fever. In the afternoon, a group cannot import its calendar, and the fault must be in the reader. Mina opens `ics.c`. The file has 84 lines, and three of them are hers.

Nobody has done anything wrong. Everybody has always done what they could do best, and this is the fastest way for *today*. But look at who has written what. These are the real numbers of `slot` 1.8.1, from `git blame` (Section 10.4):

<figure>
<img src="../figures/fig34-4.svg" width="680" alt="Share of the lines. store.c: Mina 45%, Tomas 34%, Noor 22%. slotd.c: Mina 59%, Tomas 29%, Noor 12%. web.c: Mina 50%, Tomas 50%, Noor 0%. gap.c: Mina 0%, Tomas 100%, Noor 0%. ics.c: Mina 4%, Tomas 95%, Noor 1%. Only Tomas knows gap.c and ics.c.">
<figcaption><b>Figure 34.4</b> Five files of <code>slot</code> 1.8.1 and the share of their lines that each person has written. If a fifth is enough for knowing a file, two files are known by Tomas alone. When Tomas is ill, nobody can repair them quickly.</figcaption>
</figure>

How many people can be missing before a project gets stuck? This number has an ugly name, the **truck factor**: how many would have to be hit by a truck. (Some say "lottery factor": win and leave.) For the five files above, it is 2, as we will see at once. That sounds good for a team of three. For the reader of calendars alone, it is 1.

### Measuring it

The history knows it, at least roughly. Let us say that a person knows a file if they made at least a fifth of its changes. Then let the person who knows the most files leave, then the next, and stop when more than half of the files are known by nobody. (For our five files, with so few commits, we count the lines of today instead. Without Tomas, two of the five files in Figure 34.4 are known by nobody. Without Mina, too, it is four.)

We do this for curl, with the 4,008 commits that changed its C files from 2024 to 2026. There are 469 files:

<figure>
<img src="../figures/fig34-5.svg" width="680" alt="Of 469 files, 0 are known by nobody at first, 76 when one person leaves, and 237 when two have left.">
<figcaption><b>Figure 34.5</b> Files of curl that nobody has worked on much within three years, if first one and then a second person leaves. After two people, it is half of the program.</figcaption>
</figure>

Two people, for a program that almost every phone and server uses. Do not trust the exact number, though. If a tenth of the changes is enough for knowing a file, it is three people, and if one needs half of them, it is one. If we leave out the large commits, which mostly tidy up, it is three. "Very few" is the result, not "two".

Curl is not an exception: a study of 133 popular projects with a finer rule came to a truck factor of one or two for 65% of them [4]. The authors asked the developers of 67 projects. In 84% of the answers, they agreed at least in part that the people found are the main authors, and in 53%, that the project would be in trouble without them. **Evidence: medium.** The number counts who *wrote*, though. A person who has read every change for ten years knows a lot and does not appear in it.

### What helps

Knowledge does not spread by itself. It spreads if the everyday work spreads it:

- **Review** (Chapter 13). Whoever has read each change to the reader of calendars can repair it in an emergency. Let the reviewer be the one who knows the part *less* well, now and then.
- **Work in pairs** on the difficult parts, at least for an hour.
- **Change the hands.** The next small repair in the reader of calendars is done by Mina, and Tomas watches. It takes twice as long. This is the price, and the fever shows what it buys.
- **Write down why**, not what: short decision records (Section 17.6), a list of steps for emergencies (Section 28.4).
- **Test it.** Tomas goes on vacation for a week and is not called. What did not work is the list of what to write down.

You do not need everybody to know everything. With five people and five parts, two for each part are enough.

### Check yourself

The boss wants to reward the person who has rescued the server on seven weekends this year. What would you ask first?

<details><summary>Answers</summary>

Why did it always have to be the same person? The help is real and deserves thanks. But seven rescues by one person show a truck factor of 1 and a fault that returns. If only rescues are rewarded, nobody has a reason to share the knowledge or to repair the cause. Reward it when next year nobody has to come on a weekend.
</details>

## 34.3 Working together

### What changes together

Which people have to talk to each other? Those whose work touches. The calls in the code do not show all of it. In Section 6.6 you saw a study in which the best sign for faults were files that were often changed *together* in the past, whether one calls the other or not. Let us look for them in curl. For each pair of files, we count the commits that changed both, and leave out large commits with more than ten files, since those are mostly tidying.

<figure>
<img src="../figures/fig34-6.svg" width="680" alt="Pairs in curl: openssl.c and wolfssl.c 44 times together, openssl.c and gtls.c 34, wolfssl.c and gtls.c 33. libssh.c and libssh2.c 32. tool_getparam.c and tool_listhelp.c 14.">
<figcaption><b>Figure 34.6</b> Files of curl that are often changed in the same commit, though neither includes the other. The number at the line counts the common commits, and the number under a name counts all commits of the file.</figcaption>
</figure>

There are two kinds. `openssl.c`, `wolfssl.c`, and `gtls.c` connect the same interface to three different libraries for encryption. If the interface changes, all three must follow. This is the price of a good design, and it is visible to everybody who knows the interface. `tool_getparam.c` and `tool_listhelp.c` are the other kind. One reads the options of the command line, and the other one prints the help text. Whoever adds an option to the first and forgets the second has made a mistake that no compiler finds.

What does one do with such a pair? curl shows it. The help text is not written by hand: a program generates it from the documentation. And a test compares the options that are read with those that are documented, and says which one is missing. So generate one from the other, or let a test compare them. If neither is possible, write a comment at both places. In the team, the pairs show who should review what.

### Saying "I do not understand this"

In the 1990s, Amy Edmondson studied 51 teams in a company that makes furniture [5]. She asked them, for example, whether a mistake is held against you in this team, and whether it is easy to ask for help. She calls it **psychological safety**: the shared belief that nobody is punished for a question, a doubt, or an admitted mistake. Teams with more of it asked more, tested more, and talked more about their faults, and they were judged to work better. Confidence in one's own strength did not explain this. **Evidence: medium.** It is one company, and good results may also make a team feel safe. Many later studies point in the same direction.

You know from Section 28.5 why it matters here. A report without blame only works if the person who typed the wrong command says so. A review only works if "why does this lock come first?" is a question and not an attack. And safe does not mean soft: the same teams talked *more* about faults.

### Writing so that others can work

A team that sits in one room can ask at any time, and pays for it with interruptions. A team in five time zones has to write. Both work better if a message contains everything for an answer. Compare:

> Hi! The tests do not work. Any idea?

> On the gate, `test_move` fails since yesterday, 4:10 p.m. (link). On my Mac it passes. The last change before it was the new date format. I have tried the gate's container and see the same failure there. Mina, you wrote the format: may `move` still send the old one? I go on with the bill until you answer.

The second one takes four minutes to write. It saves a round of questions. If the other person sleeps while you work, one round is a whole day. It says what was expected, what happened, what has been tried, who is asked, and what happens until then.

<figure>
<img src="../figures/fig34-7.svg" width="680" alt="A short question on Monday leads to a question back in the night, details on Tuesday, and the answer on Wednesday morning. A complete question on Monday is answered on Tuesday morning.">
<figcaption><b>Figure 34.7</b> Two people whose working days do not overlap. The short question needs three messages before the work can begin, and the complete one needs a single one.</figcaption>
</figure>

### Deciding

Not each decision needs all people. A simple rule: the harder it is to undo, the more people and the more time. The name of a variable is decided by whoever writes it. The format of the data on the disk gets a page of text, a date by which one can object, and a name of who decides if there is no agreement. Then all follow, also those who were against it, and the reasons are written down, so that the discussion does not start again in March.

### Check yourself

In your history, `bill.c` and `calendar.c` were changed together in 9 of 11 commits. Neither includes the other. Name two innocent explanations, and one that should worry you. How do you find out which it is?

<details><summary>Answers</summary>

Innocent: somebody puts everything of a day into one commit (then the pair says something about the habit, not about the code), or a common header file was changed, and both had to follow. Worrying: both contain the same knowledge, for example how the length of an event is rounded, and each correction must be made twice. Read the nine changes. If the same thought appears in both files, move it to one place.
</details>

## 34.4 In someone else's project

### The first step is the hardest

In January, Vera finds a gap in the manual of curl. She wants to repair it. She has never sent anything to strangers. Is she alone with this? We counted all people whose name stands on a commit of curl, up to December 2026:

<figure>
<img src="../figures/fig34-8.svg" width="680" alt="1,611 people: 1,074 with one commit, 438 with 2 to 9, 84 with 10 to 99, 15 with 100 or more.">
<figcaption><b>Figure 34.8</b> The 1,611 people with at least one commit in curl. Two thirds of them have exactly one. A project lives from very few people, and from very many who come once.</figcaption>
</figure>

(Before 2010, the maintainers often put in the changes of others under their own name. So the early helpers are missing.)

Of the 1,034 people who came between 2015 and 2024, 211 came back on another day within a year. This is one in five. It is not a failure: whoever has repaired what bothered them has reached their goal. But some would have stayed, and did not. Igor Steinmacher and others collected what stands in the way of newcomers, from earlier studies, from questions, and from talks with 36 developers of 14 projects [6]. They found 58 barriers. 13 of them have nothing to do with code: no answer, a late answer, an unfriendly answer, not knowing whom to ask, being afraid to ask. **Evidence: medium.** The barriers appear in several kinds of sources. But the study does not say how often each of them drives somebody away.

### Before you write a line

1. **Look for the license and for the rules.** The file is usually called `CONTRIBUTING`. It says how the project wants to have it, and this differs from project to project.
2. **Check that it is still true.** Take the newest version. Perhaps somebody repaired it yesterday.
3. **Search** the open and closed reports and requests. "We do not want this, because…" often already stands there. (On the usual platforms, a proposed change is called a **pull request**. We say "request" for short. The people who look after a project and decide about them are its **maintainers**.)
4. **Ask before large things.** For a wrong word, just send the correction. For a new function, ask first whether it is wanted. Two evenings of work that nobody wants are sad for both sides.

### One change, one thought

How does one send a change? We show it with a smaller project, `wrap` from the lab, which breaks text into lines. Somebody has corrected a wrong number in its manual. While looking for it, they have also repaired a fault in the program, have put some lines in order, and have left a `printf` somewhere. All of it is now in one working copy. This is normal. It must only not be sent like this.

<figure>
<img src="../figures/fig34-9.svg" width="680" alt="A working copy with five changes: the repair and its test become the first commit, the manual the second. New order of lines, printf, and a note stay at home.">
<figcaption><b>Figure 34.9</b> One working copy becomes two commits, and the rest stays at home. Each commit can be judged, accepted, refused, and undone alone.</figcaption>
</figure>

`git add -p` shows each changed place and asks whether it belongs to the next commit (`y` or `n`, `s` splits a place into smaller ones, and with `e` you can edit it by hand). In the lab, you will do exactly this work.

The rules for Linux say it in one short command: solve one problem per **patch** (a change as a text file), and if the description gets long, this is a sign that you should divide it [7]. The rules of curl ask for the same, and for a message in a certain form: an area, a colon, what it does as a command, then an empty line, then why [8].

```text
wrap: print no empty line before a long first word

If the first word was longer than the line, the program ended the line
before it had printed anything. So the output began with an empty line.
Now it ends a line only if something stands on it.
```

The first line will stand in lists for years. The text answers the question that a reviewer has first: which problem did you have? What the code does, they can see. And there is a third part, which is not in the message: the test. It fails without the repair and passes with it. It proves that the fault existed, and that it is gone.

### Then waiting

Somebody will answer, or not. For most of them, it is their evening. Wait a week or two, then ask once, in a friendly way. If changes are requested, this is not a refusal but the opposite: somebody has read your work. Answer each remark, with a change or with a reason. If the answer is no, the project has not judged you. Every new function has to be looked after for years, and not by you.

You always have a second way. The license of an open project allows you to make your own version, a **fork**. For a small change that only you need, it is right. For a large quarrel, it is the last step, since from then on, you do all the work twice.

### Check yourself

What is wrong with this request? "Fixed several bugs and improved code quality. 14 files changed, 620 lines added, 480 removed. Please merge soon, we need this for our product on Friday."

<details><summary>Answers</summary>

Which faults? Nobody can check "several". Repairs and tidying are mixed, so a reviewer has to look for the important lines among 1,100, and in Chapter 13 you have seen how little is found then. There is no test and no reason. And the date is the sender's problem: volunteers did not sign a contract for Friday. Better: a request for each fault with a test, the tidying only after asking, and until then use your own version on Friday.
</details>

## 34.5 On the other side

### Who pays for it?

In Chapter 32, you met a person who looked after the compression library xz alone, for years, without pay and tired. An attacker used exactly this. How usual is such a situation? A company that pays maintainers asked some hundreds of them in 2024 [9]:

<figure>
<img src="../figures/fig34-10.svg" width="680" alt="Paid? 60 percent unpaid hobbyists, 12 percent earn most of their income with it, 28 percent others. Giving up? 22 percent have, 38 percent have considered it, 40 percent no.">
<figcaption><b>Figure 34.10</b> Answers of maintainers of open projects in 2024. Six of ten are not paid. Six of ten have thought about giving up at least one project, or have done so.</figcaption>
</figure>

**Evidence: weak.** Whoever answered did so voluntarily, and the company lives from the result. But the numbers were almost the same in the year before, and they fit the reports of the people themselves.

On the other side of the scale stands an estimate of economists: to write the widely used open software once more would cost about 4 billion dollars. If it did not exist, and each company had to write what it uses, it would cost them 8.8 trillion, two thousand times as much [10]. 96% of this value comes from 5% of the developers. The authors themselves give a range from 2.6 to 13.2 trillion, depending on the wages that one assumes. **Evidence: weak.** It is a calculation about a world that does not exist. But even the lower end is large.

What follows for you as a user?

- An open project owes you nothing except what its license says. "As is" means this.
- A good report is a gift: the version, the smallest example, what you expected, what happened. Section 9.3 shows how to make the example small, and question 11 of Quiz 9 asks for a whole report.
- If your company earns money with it, pay, or give working hours. For a small library, the hours are often more useful: answering questions, repairing tests, reading requests.
- Before you say "why has nobody repaired this in three years?", look at the number in Figure 34.5.

### Looking after a project

If you have a project of your own one day, others will come. Then you need answers to three questions, better before the first quarrel than after it.

**Who decides?** In many projects, it is the founder. curl says this openly about itself, with the note that the reason is that it has worked so far, and not that it is the best model [11]. Others vote or have a small elected group. Larger ones belong to a foundation. What matters is that it is written down, and that more than one person has the keys (Section 34.2).

**What do you accept?** Rules in `CONTRIBUTING`, tests that run by themselves, and an example of a good request. What a machine can check should not be said by a person: a program that says "line too long" hurts nobody.

**How do you say no?** Quickly, with thanks and with a reason. "Thank you. We do not take this, since each new format needs somebody who looks after it. Your own version would be a good place for it." Silence is the least friendly answer, and the most frequent one.

### Requests from machines

With AI tools, writing a change has become very cheap, and reading it has not. In 2026, a maintainer of the game engine Godot reported that such requests wear the maintainers out more and more, and a game designer who follows the project wrote that the senders did not understand their own changes [12]. A study of 1,000 popular projects found rules about AI in 118 of them [13]:

<figure>
<img src="../figures/fig34-11.svg" width="680" alt="Of 118 projects with rules about AI: 78 percent allow it, 74 percent demand that a person takes part, 51 percent demand to say it, 22 percent advise against it.">
<figcaption><b>Figure 34.11</b> What the 118 projects with such rules say. Most do not forbid the tool. They demand a person who has understood the change and answers for it.</figcaption>
</figure>

curl's rules say the same in other words: whoever has found a fault with an AI must say so, check it themselves, and write the report in their own words, and whoever sends invented reports is banned at once [8].

There is a simple reason behind it. A request asks for the time of a stranger. In the past, the sender had paid first, with hours of work, and this kept the number small. Now the sender may have paid nothing. So the fair question before you press "send" is: **have I spent more time on this than I ask from them?**

### Check yourself

Your company uses a library that one person looks after in their free time. A fault costs you 2,000 dollars per week. You have written a repair, and there has been no answer for three weeks. What do you do, in which order?

<details><summary>Answers</summary>

First help yourself: use your own version with the repair, so that the loss ends today. Then make it easier for the other person: is the request small, with a test and a reason? Ask once, in a friendly way, whether something is missing. Offer something, such as money for the work or a few hours per month for reading other requests. If the project is asleep, ask whether you may help to look after it, and be patient if they check you carefully: after xz, they have a reason to. Pressure is the wrong way, and it was the way of the attacker.
</details>

## 34.6 Two more questions

### What a machine may do here

- **Let it be your first reader.** "Does this message say why? Is there something in this change that does not belong to it?" It answers in a second and embarrasses nobody.
- **Let it explain a foreign project** while you look for the right place, and check what it says in the code (Chapter 11).
- **Do not let it speak for you.** If you send a question of a reviewer to a model and copy the answer back, the reviewer talks to a machine and thinks that it is you.
- **Say that you used it**, if the project asks for this. Say it also if it does not.
- It does not count in the truck factor. An agent can read a file quickly that nobody knows any more. Whether the odd line in it was a mistake or a rescue, it has to guess, as you do.

### Limits

Our calculation for new people contains three kinds of invented numbers: how fast people learn, how much one must explain, and what a pair costs. Change them, and "four weeks" becomes three or seven. If a pair costs half an hour instead of a quarter, it is five weeks, and on December 17 the help would have been a loss. The shape remains, as long as somebody has to explain. The rule "a fifth of the changes" for knowing a file is arbitrary as well, and three years are, too. With all commits since 2000 instead of 2024, it is two people for curl as well, and even the same two.

We have looked at curl because its history is open, and it is a well kept project. A single project proves nothing about others. And the chapter has said little about people who treat others badly. Many projects have a code of conduct for this case, with a person whom one can tell. It is worth as much as the willingness to use it.

On January 20, 2028, Vera's correction of curl's manual was accepted, after two questions and one change. Noor has shown Kofi the program, and Tomas has gone through the reader of calendars with Mina, line by line. The next repair in it will be hers. Two people understand this file now, although the count of the lines still says one.

## Summary

- New people cost first and help later. They are an answer to too much work, not to a close date. Give them work with a narrow interface.
- Pairs grow with n(n − 1)/2. Small teams along the borders of the program keep them few.
- Count how many people have to leave until half of the program is known by nobody. Review, pairs, and changing hands raise the number.
- Files that change together belong together. If the code does not show it, generate, test, or write it down.
- People must be able to say "I do not know" and "that was me" without danger.
- One commit, one thought, with a reason and a test. Read the rules of the project, and be patient.
- Volunteers owe you nothing. Never ask for more of their time than you have spent yourself.

## Lab 34. Reading a history, and adding to it

You analyze three years of curl, and then you turn a disordered working copy into two commits that a stranger can accept. It takes about 150 minutes, and you need Git. Download [lab-34.zip](https://leorium.com/software-engineering/downloads/lab-34.zip) and run `sh run.sh`. 0 of 14 checks pass before you start.

1. **Who knows what** (40 minutes): write `known` and `leave` in `who.py`. Who is missing when half of curl is known by nobody?
2. **Together, and back again** (30 minutes): write `partners` and `back`, and answer the three questions in `answers.txt`.
3. **Two patches** (50 minutes): `project` is a small foreign project with its rules in `CONTRIBUTING.md`. `working` contains the same files after an evening of work: a repair, a correction of the manual, and several things that nobody wants. Make two commits, and put them as patch files into `contribution`.
4. **For real** (30 minutes, without a check): run your functions on a project that you use. Then look for a gap in its documentation, and prepare a correction by its rules. Send it only if you would be grateful for it in their place.

<details><summary>Hints</summary>

- A fifth of the changes: compare whole numbers, `5 * mine >= all`.
- `leave` must not change the sets that it is given.
- In a new folder: copy `project`, then `git init`, `git add .`, `git commit`. Then change one thing at a time.
- First add the new line to `tests.txt` and see it fail. Then repair the program.
- `git format-patch -2 -o DIRECTORY` writes the last two commits as files.

</details>

## Quiz 34

1. In the model of Section 34.1, a team of three gets *one* new person. What does it bring in week 1? Is it paid back within four weeks?
2. How many pairs are in a team of 12? How many are left if it is cut into three teams of four, with one person of each team talking to the other teams?
3. **Find the flaw.** "Our best developer reviews every change. So our truck factor is high, because everything is reviewed."
4. Five files are known by these people: a by Ana, b by Ana and Ben, c by Ben, d by Cem, e by Ana. Who has to leave, in the order of the rule, until more than half are known by nobody?
5. In a history, `price.c` was changed 40 times, `tax.c` 12 times, and both together 11 times. Which question do you ask, and to whom is the number more important: to those who change `price.c` or to those who change `tax.c`?
6. In a team, no mistakes have been reported for six months. Give two explanations, and say how you would tell them apart.
7. Improve this first line of a commit: "Fixed the bug in the parser that Kofi found yesterday."
8. **Defend or refute.** "We found a fault in an open library and have written about it. After four weeks, nothing has happened. This is irresponsible, since thousands use it."
9. Why does a project ask for a test that *fails* without your repair? What could go wrong if you only show that it passes with it?
10. A study says that 20% of the newcomers of a project come back within a year. Another project has 60%. Is it friendlier? Name another explanation.
11. **Design.** Your student group of six people has a project of four months. Two of them have never used Git. Plan how the knowledge spreads: who does what in the first two weeks, who reviews, and how do you notice in month three that a part is known by one person only?
12. Your agent has found and repaired a fault in a foreign project within three minutes. What do you do before you send it, and what do you write into the request?

<details><summary>Answers</summary>

1. The three have 24 hours. The new person brings 0 and costs 4, and there are six pairs instead of three: 24 − 4 − 1.5 = 18.5 hours, instead of 23.25. Over four weeks the sum is 95 instead of 93. So it is just paid back.

2. 12 · 11 / 2 = 66. In each team of four there are 6, together 18, plus 3 between the teams: 21.

3. This person knows everything, and the others know only their own changes. If they leave, the knowledge of the whole is gone. The number is high only if the reviews are spread over several people. They are also a bottleneck: everybody waits for one.

4. Ana knows three files and leaves first. Then a and e are known by nobody: 2 of 5. Ben and Cem now know: Ben b and c, Cem d. Ben leaves: a, b, c, e are known by nobody, 4 of 5. So the list is Ana, Ben, and the truck factor is 2.

5. "Which knowledge stands in both files?" 11 of 12 changes of `tax.c` needed one in `price.c`, but only 11 of 40 the other way around. So whoever changes `tax.c` should always look into `price.c`. Perhaps the 11 were very large commits, so look at them first.

6. Either there were none, or nobody dares to say it. Look at the traces: are there repairs in the history without a report? Do users complain? Ask people alone. A team that changes much and reports nothing for half a year has probably learned to be silent.

7. For example "parser: accept an empty last line". It names the area and the effect, as a command. Who found it belongs in the text below ("Reported-by: Kofi"), and "yesterday" does not belong anywhere.

8. Refute. The license gives it "as is", often from people without pay. The thousands have the same duty as the one who looks after it, or rather the same right: to repair it. What one can expect is fair handling of a security problem, and for this there is a separate, private way in most projects. Offer a repair with a test, and use your own version until then.

9. The failure proves that the test really touches the fault. A test that passes with and without the repair checks something else. Then the fault could still be there, or it could return, and all tests would pass.

10. Perhaps the second one is a project of a company whose employees get paid to come back. Or most of its work needs several steps, while in the first one a single correction is enough. The number does not measure friendliness.

11. For example: in week 1, pairs of one experienced and one new person, and each new one makes one small complete change with a commit, a review, and a repair. From week 3 on, each part has two names, and the reviewer is always the second name. Every two weeks run `known` from the lab over your own history, and give the next task in a part with one name to somebody else.

12. Read the change until you can explain each line without the agent. Check on the newest version that the fault exists, and write a test that fails without the repair. Search whether it is known, and read the project's rules for AI. In the request: the problem, how to see it, why this repair, in your own words, and that you used an agent. If you cannot explain it, do not send it.

If you missed question 1 or 2, reread Section 34.1. For 3 or 4, reread 34.2, for 5 or 6, reread 34.3, for 7, 9, or 10, reread 34.4, for 8 or 12, reread 34.5 and 34.6, and for 11, 34.2 and 34.3.
</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| Brooks's law | 布魯克斯法則 | truck factor | 卡車係數 |
| pull request | 合併請求 | psychological safety | 心理安全感 |
| maintainer | 維護者 | contribution | 貢獻 |
| newcomer | 新加入者 | patch | 修補檔 |
| fork | 分叉 | code of conduct | 行為準則 |
| volunteer | 志工 | pair (of people) | 兩人組合 |

## References

1. F. P. Brooks, [*The Mythical Man-Month*](https://web.eecs.umich.edu/~weimerw/2018-481/readings/mythical-man-month.pdf), Addison-Wesley, 1975, anniversary edition 1995, Chapter 2.
2. I. Scholtes, P. Mavrodiev, and F. Schweitzer, ["From Aristotle to Ringelmann"](https://doi.org/10.1007/s10664-015-9406-4), *Empirical Software Engineering* 21, 2016. The other side: D. Sornette, T. Maillart, and G. Ghezzi, ["How much is the whole really more than the sum of its parts?"](https://doi.org/10.1371/journal.pone.0103023), *PLOS ONE* 9(8), 2014, and the reply ["Aristotle vs. Ringelmann"](https://arxiv.org/abs/1608.03608), 2016.
3. ["Revisiting Aristotle vs. Ringelmann"](https://arxiv.org/abs/2408.04782), 2024.
4. G. Avelino and others, ["A novel approach for estimating truck factors"](https://arxiv.org/abs/1604.06766), 2016.
5. A. Edmondson, ["Psychological safety and learning behavior in work teams"](https://web.mit.edu/curhan/www/docs/Articles/15341_Readings/Group_Performance/Edmondson%20Psychological%20safety.pdf), *Administrative Science Quarterly* 44(2), 1999.
6. I. Steinmacher and others, ["Social barriers faced by newcomers placing their first contribution in open source software projects"](https://www.ime.usp.br/~gerosa/papers/CSCW_2015.pdf), *CSCW*, 2015.
7. The Linux kernel documentation, ["Submitting patches"](https://www.kernel.org/doc/html/latest/process/submitting-patches.html), read December 28, 2026.
8. curl, ["Contribute to the curl project"](https://curl.se/dev/contribute.html), read December 28, 2026.
9. Tidelift, ["The 2024 Tidelift maintainer impact report"](https://tidelift.com/open-source-maintainer-survey-2024), 2024.
10. M. Hoffmann, F. Nagle, and Y. Zhou, ["The value of open source software"](https://www.hbs.edu/ris/Publication%20Files/24-038_51f8444f-502c-4139-8bf2-56eb4b65c58a.pdf), Harvard Business School working paper 24-038, 2024.
11. curl, ["Decision making in the curl project"](https://curl.se/docs/governance.html), read December 28, 2026.
12. T. Anderson, ["Godot maintainers struggle with 'draining and demoralizing' AI slop submissions"](https://www.theregister.com/2026/02/18/godot_maintainers_struggle_with_draining/), The Register, February 18, 2026.
13. A. Hora and R. Robbes, ["AI policy, disclosure, and human in the loop: how are open source contribution guidelines adapting to GenAI?"](https://arxiv.org/abs/2605.16706), 2026.
