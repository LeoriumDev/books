# Chapter 33. Processes, planning, and estimation

Monday, November 8, 2027. The open day is over, and Ana has collected what everybody wants. There are ten wishes. "The center closes on December 17," she says. "That is six weeks. Will it all be ready?"

Mina has written a number of hours next to each wish. They add up to 106. Together, the three of them have 24 hours per week for the program. 106 / 24 = 4.4 weeks. "Yes," says Mina. "We even have more than a week to spare."

It will not be ready. We can say this today, without knowing which wish will go wrong. We can even say roughly how sure we are: in about 55 of 100 cases, six weeks are not enough. How can one know that? And if we know it, how should the three of them work, so that December 17 is still a good day? By the end of this chapter you should be able to:

- turn guesses and past experience into a promise with a probability;
- name the biases that make guesses too low, and what helps against them;
- explain stages, rounds, and flow by the question of *when you learn that you were wrong*;
- calculate what the order of work and the number of open tasks cost;
- choose a way of working for a team, and say which parts of Scrum or Kanban you need for it.

In Section 1.6, you have seen the outline of these ways of working. Here come the numbers.

## 33.1 How long will it take?

### Ten wishes and a past

This is the list. The benefit is Ana's opinion: how many points a wish is worth in each week in which it is already running.

<figure>
<img src="../figures/fig33-1.svg" width="680" alt="The ten wishes with guessed hours and points per week.">
<figcaption><b>Figure 33.1</b> The ten wishes with Mina's guesses in hours, and Ana's points for the benefit per week. Together, 106 hours. The guesses are honest, and nobody has put anything on top.</figcaption>
</figure>

The team also has a past. For the last 24 finished wishes, somebody wrote down the guess before, and the hours afterward. For each, divide the needed hours by the guessed ones:

<figure>
<img src="../figures/fig33-2.svg" width="680" alt="24 past wishes: needed divided by guessed, from 0.8 to 3.4. The median is 1.18, the average 1.43.">
<figcaption><b>Figure 33.2</b> Needed hours divided by guessed hours, for 24 past wishes. The middle is at 1.18. To the left there is little room, and to the right there is a lot: three wishes took about three times as long.</figcaption>
</figure>

Look at the shape. It is not a bell. Work can hardly take less than half of the guess, but it can take three times as long, and then one wish eats the time of three others. The median is 1.18, and the average is 1.43, because a few large ones pull it up. A plan that adds up guesses pays the *average*, not the median. So even a team whose typical guess is almost right will be late.

### A thousand futures

What does this mean for the ten new wishes? We do not know which of them will be the bad one. So let chance decide. Give each wish the surprise of one of the 24 past wishes, drawn by lot. "Weekly events" draws 1.5 and takes 24 hours, "photos" draws 0.9 and takes 11. Add everything up: this is one possible future. Then do it again, 10,000 times. It is called a **Monte Carlo simulation**, after the casino. It takes ten lines of a program, and you will write them in the lab.

<figure>
<img src="../figures/fig33-3.svg" width="680" alt="Finish of 10,000 futures. 45 percent within six weeks, 85 percent within 7.4 weeks. The plan says 4.4.">
<figcaption><b>Figure 33.3</b> The finish in 10,000 futures. Mina's plan of 4.4 weeks almost never comes true. Six weeks are enough in 45% of them. Whoever wants to be right in 85 of 100 cases has to say 7.4 weeks.</figcaption>
</figure>

Now "will it be ready?" has an honest answer: "probably not, 45%". And a better question appears. Ana does not need everything on December 17. She needs to know what she can promise. So we turn it around. We keep the date and ask what fits. If the team does the seven best wishes, 78 hours of guesses, then six weeks are enough in 91% of the futures. The other three are not refused. They are announced as "if there is time".

A good plan has two parts, then: a promise that is almost certain, and a list for the rest. Never give one number for both.

### What this method assumes

It assumes that all three work together, on one wish after the other, so that each wish gets all 24 hours of a week. This is not a small detail. If each of them takes a wish alone, the last one is ready later, because at the end one person works and two have nothing to do. Then the seven best wishes are ready within six weeks in only 56% of the futures instead of 91%.

It also assumes that the next wishes are of the same kind as the past ones, and that their surprises have nothing to do with each other. If everybody gets the flu, all ten wishes are late together, and the picture is too friendly. It knows nothing about vacations. And with 24 past wishes, a surprise that happens once in 100 times is probably not in it. We can even calculate how much 24 numbers can say: draw 24 *other* past wishes by lot from the same list, and do everything again, 300 times. Then the 45% for all ten wishes lies anywhere between 15% and 86%. The 91% for the seven best lies between 71% and 100%. So say "about half" and "very probably", and not "44.7%". The simulation does not make the future certain. It only makes the past count.

If you have no past, begin today. Write down two numbers per task. After a month, you know more about your team than any book can tell you.

### Check yourself

Mina says: "My median is only 1.18. So I multiply the sum by 1.18, and we are done: 125 hours, 5.2 weeks." In about how many of 100 cases will this be enough? Look at Figure 33.3. Where is the mistake?

<details><summary>Answers</summary>

Below 5.2 weeks lie only about 14 of 100 futures. The median says what happens to a single typical wish. In a sum of ten, there is nearly always one with a large surprise, and the others do not balance it: a wish can save a fifth of its guess, but it can need two guesses more. For a sum, the average counts, 1.43. That gives 6.3 weeks, and even this is not enough in 45 of 100 futures.
</details>

## 33.2 Why we guess too low

### Students and their theses

In 1994, Roger Buehler and two colleagues asked 37 students when they would hand in their thesis [1]. They asked for three dates: the most probable one, one if everything went as well as possible, and one if everything went as badly as possible. Then they waited.

<figure>
<img src="../figures/fig33-4.svg" width="680" alt="Predicted days: 27.4 if all goes well, 33.9 most probable, 48.6 if all goes badly. Actual: 55.5.">
<figcaption><b>Figure 33.4</b> The averages of the predictions, and what happened, for the 33 students who finished. Four others had still not finished two semesters later. Even the date for the worst case was not safe: only half of them kept it.</figcaption>
</figure>

Only 30% were ready on the day that they had called the most probable. For the worst case, it was 49%. This is called the **planning fallacy**. The interesting part comes in the other experiments of the paper. When people make a plan, they tell themselves a story of how the work will go, step by step. They do not think of their earlier projects, or they explain why this time is different. In one experiment, people first had to remember similar tasks and then to say how the new one would go if it went as usual. Their predictions were no longer too early. People who predicted for somebody *else* used the past, too, and guessed even a little too late. **Evidence: strong.** For the most probable date, the effect was found in several experiments of this paper, and often since, though its size is different from task to task. That even the worst case is guessed too early was seen in one of them only.

So the remedy is to look at it from the outside, as a stranger would: how long did such things take in the past? This is just what our 24 numbers do.

### In software

Magne Jørgensen has studied the guesses of software teams for many years. In 2014, he summed up what is known [2]:

- On average, projects need about 30% more than was estimated, and this did not get better between the 1980s and the surveys of later years.
- The overrun comes mostly from situations in which companies compete by price. Whoever has guessed too low wins the contract. For work inside a company, there is often no such tendency.
- When people name a lowest and a highest value, the range is much too narrow.
- A number that one has heard before pulls the guess toward it, even if it has nothing to do with the matter. This is called **anchoring**. "I hope it takes no more than a week, what do you think?" has already spoiled the answer, and no reliable remedy is known, except not to hear it.
- Several independent guesses are better, on average, than most single ones.
- The complicated formulas that calculate hours from the size of a program are not better than experts.

**Evidence: medium.** It is a review of many studies by one expert. The parts about anchoring and narrow ranges come from experiments, the average from surveys of different quality.

A larger collection shows the danger on the right side of our picture. Bent Flyvbjerg and others compared the estimated and the real cost of 4,677 IT projects from many countries that were completed between 2002 and 2014 [3]. The most frequent result was "about as expected", and there were as many cheaper ones as more expensive ones. But the *average* was 1.8 times the estimate, since a few cost many times as much. The authors conclude that whoever calculates with a bell curve underestimates the extreme cases by far. For us, this means: a reserve of 10% protects against the small surprises, which are harmless, and not against the large ones, which can ruin a company. **Evidence: medium.** It is a large sample, but one of projects whose numbers somebody was able or obliged to give, and projects that were stopped are not in it.

The two averages, 1.3 and 1.8, do not agree. This is no scandal. They come from different projects, and with such a shape, the average depends on whether one of the giants is in the sample.

<figure>
<img src="../figures/fig33-5.svg" width="680" alt="Needed divided by guessed, on average: surveys of software projects 1.3, our team 1.43, the students 1.64, the large collection of IT projects 1.8.">
<figcaption><b>Figure 33.5</b> Needed divided by guessed, on average: hours, days, or money. The three gray bars are real, and the colored one is our invented team. All averages lie above 1. The *typical* project in the largest collection cost just what was expected.</figcaption>
</figure>

### A number to be careful with

You will meet a much worse one: "Only 16% of all software projects succeed." It comes from a report of a consulting company of 1994, and it is still quoted. Two researchers looked at what is behind it in 2010 [4]. "Success" meant that a project kept its first estimates of time, cost, and functions. So a team that guesses twice of what it needs is successful, and a team that builds something wonderful for 10% more is not. The number measures the guessing, not the software. (In one large company, they found that people had learned to steer their guesses by this definition.) Always ask what was counted.

### What helps

- **Smaller pieces.** Not because one guesses them better, but because one *learns* earlier. After three of twenty pieces you have a first hint of your factor, and after ten a usable number.
- **Guess separately, then talk.** In **planning poker**, everybody puts down a card at the same moment. If one says 3 and the other 20, they do not take the average. They ask each other what they know. Mina says 6 hours for "large letters". Noor says 20, because she knows that the display in the hall has no room for them.
- **Say ranges, and check them.** "8 to 20 hours" is honest. And count afterwards how often you were inside.
- **Never bargain about a guess.** One can bargain about the content, the date, the number of people. If the boss says "make it 60 hours", the work does not become shorter. Only the information is lost.
- **Do not add people to a late project.** This is Brooks's law, and we come to it in the next chapter.

And sometimes the best guess is none at all. A guess is worth its price if a decision depends on it: a date that others need, a choice between two wishes. If all wishes will be done anyway and nobody waits for a date, begin with the first one.

### Check yourself

A manager gives each developer the same task to estimate, one after the other in a meeting, and writes the numbers on the board. They say 10, 11, 10, and 12 hours. The manager is happy: "Four independent opinions, and they agree!" What is wrong, and how would you do it?

<details><summary>Answers</summary>

They are not independent. After the first number is on the board, it is an anchor for all others, and nobody likes to say 30 after three times 10. The agreement shows how polite they are. Let everybody write the number down alone, and turn the papers over together. Then listen to the lowest and the highest first.
</details>

## 33.3 When do we learn that we were wrong?

### The same work, twice

Back to the six weeks. The team can go through the work in two ways. **In stages**: first plan all ten wishes with Ana, then write all ten, then test all ten, then install. **In rounds**: finish one wish completely, install it, and take the next.

Assume the same total work in both cases, and let chance decide again how long each wish takes. With one of these futures we get this picture:

<figure>
<img src="../figures/fig33-6.svg" width="680" alt="Points per week in use, for three ways through the same work. Stages: nothing before week 6.5. Rounds in the order of the list: 80 points until week 6. Rounds with the best first: 99.5.">
<figcaption><b>Figure 33.6</b> The same 156 hours of work, in three ways. In stages, everything would be ready in week 6.5, and on December 17 there is nothing. In rounds, nine of ten wishes are running, and it matters which ones came first. The areas are the points that the groups have really got.</figcaption>
</figure>

Over 3,000 futures, the stages bring 8 points on average, because in 56% of them not a single wish is ready in time. The rounds bring 79 points in the order of the list, and 93 if the wishes with the most benefit per hour come first. The lead of the rounds is a fixed number of points, not a factor: after a year, it is about 1,380 against 1,280. It counts most if there is a date, or if the work is stopped early.

You may object that the example is unfair, and you are right in part. If only the complete product is worth something, as with a bridge, then nine tenths of it are worth nothing, and the picture looks different. And rounds have a price, too: each round needs its own tests and its own installation. With a gate and a deployment that run by themselves (Chapters 25 and 26), this price is small. When a release cost three weeks of testing by hand, it was not. The way of working and the tools belong together.

The deeper difference is not in the picture. In stages, the groups see the program for the first time at the end. If "waiting list" was understood wrongly, one learns it in week 6. In rounds, one learns it on the day after it was installed. **A process decides when you learn that you were wrong**, and this is the best question to ask about any of them.

### How the profession learned it

The history is told too simply almost everywhere: first there was the stupid waterfall, then came the clever people of 2001. In fact, both ideas are as old as the profession.

<figure>
<img src="../figures/fig33-7.svg" width="680" alt="Rounds: 1957 small steps at IBM, early 1960s Mercury, 1988 spiral, 1995 Scrum, 2001 Agile Manifesto, 2004 Kanban for software. Stages: 1970 picture of Royce, 1985 military standard.">
<figcaption><b>Figure 33.7</b> Above, the idea of working in rounds. Below, the idea of stages and documents. They ran side by side for decades.</figcaption>
</figure>

Craig Larman and Victor Basili collected the early cases in 2003 [5]. Teams at IBM worked in small steps already in 1957. In the early 1960s, the software of the first American space flights with people was built in short rounds, with tests written before each small step. Winston Royce, who drew the famous stages in 1970, warned against using them in the simple form. But the picture was easier to remember than the warning, and it was easy to put into a contract. In the 1980s, a standard of the American military demanded documents after each stage, and others copied it.

In 1988, Barry Boehm described the **spiral** [6]. His question at the beginning of each round is: what is the largest **risk** now? If nobody knows whether the users will like the screens, build a model of them. If the speed is in doubt, measure a small version. Only when the large risks are gone, the rest can go in stages. He also says where stages work well: for programs such as compilers, where one knows exactly at the beginning what is wanted. For programs with screens for people, they had led to thick documents about things that nobody understood yet, and then to a lot of code that nobody could use.

In February 2001, 17 developers met in a ski resort and wrote down what their different methods had in common. The **Agile Manifesto** has four sentences [7]. They value people and their conversations more than processes and tools, a running program more than complete documents, working together with the customer more than contracts, and reacting to change more than following a plan. And the sentence that is usually forgotten: the second things have value, too.

### Does it work?

A trial with a thousand teams, half of them with each method, does not exist. It is hard even to say what "agile" is. In a study of 2015 with about 1,000 projects, people were asked to choose two projects of their own, one that had gone well and one that had gone less well, and to say how much of the method was agile and how good the result was. The more agile ones were more successful, both in time and money and in the eyes of the customers [8]. **Evidence: weak.** The same people have chosen the projects and judged both the method and the success. Perhaps good teams choose agile methods, or a successful project looks more agile in memory. The study also found that these projects did as much planning at the beginning as others. "Agile" does not mean "without a plan".

What is better supported are the parts: small changes instead of large ones, tests that run by themselves, and early answers from real users. You have met their evidence in Chapters 6, 13, and 26.

### Check yourself

Which way fits, and why? (a) The software for a pacemaker, with rules from a law. (b) An app for sharing tools among neighbors. (c) Bringing 40,000 customers into a new system that can do the same as the old one, by June 30.

<details><summary>Answers</summary>

(a) Much can and must be fixed at the beginning, and a mistake cannot be repaired cheaply after the operation. Stages with documents make sense for the whole, but inside there are still rounds with a simulator. (b) Rounds, as short as possible. The largest risk is that nobody wants it, and only users can answer that. (c) What it should do is known. The risk is in the data and in the switch. So go in rounds over the *customers*: first 50, then 1,000, then the rest, as in Chapter 26. In no case does the answer follow from the name of a method. It follows from the largest risk.
</details>

## 33.4 Scrum, and what people make of it

### What is in the guide

**Scrum** is the best known of the frameworks with rounds. Its two authors have written down the rules in a short guide, last in 2020 [9]. The core fits into one picture:

<figure>
<img src="../figures/fig33-8.svg" width="680" alt="One sprint of a month: planning at most 8 hours, each day 15 minutes, review at most 4, retrospective at most 3.">
<figcaption><b>Figure 33.8</b> One sprint, with the longest permitted times for a sprint of one month. For a person who works 160 hours in this month, the meetings take at most about 20.</figcaption>
</figure>

A **sprint** has a fixed length of one month or less. It begins with a plan and a goal. Each day, the developers look for 15 minutes at whether they still get to this goal. At the end, they show the result to those who wanted it (the review), and talk about their own way of working (the retrospective). Three kinds of responsibility are named. The **product owner** decides what is most valuable, one person and not a committee. The **developers** decide how it is done and how much fits in. The **scrum master** looks after the way of working. And nothing counts as done before it meets a common **definition of done**, which the team has written down: tested, reviewed, installed, or whatever they agree on.

Each part answers a question that you know by now. The fixed length limits how long one can be wrong. The single owner settles the order. The definition of done prevents "90% ready", a state in which wishes can remain for months.

Would it fit our three? Take the full meetings: 20 hours a month, and each of them has 32 hours. That would be madness. The guide says that shorter sprints have shorter meetings. For a team of three with eight hours a week, a meeting of 45 minutes every second Friday does the same.

### What is not in it

Many people know Scrum from work, and what they know is often not in the guide. It does not mention **story points**. It does not mention **velocity**. It does not demand that everybody stands during the daily meeting.

Story points come from another method, Extreme Programming. As Ron Jeffries, one of those who were there, tells it [10], they first guessed "ideal days", days without any interruption. One ideal day took about three real ones, and this confused everybody outside the team: how can a day take three days? So they called them "points".

<figure>
<img src="../figures/fig33-9.svg" width="680" alt="Tasks of 1, 2 and 3 points, once ideal days, take about 3, 6 and 9 real days.">
<figcaption><b>Figure 33.9</b> Where the points come from. A task of three ideal days took about nine real ones. Whoever hears "three days" is disappointed. Whoever hears "three points" asks how many points fit into two weeks.</figcaption>
</figure>

Today, points usually mean a relative size: "this is about twice as much work as that". The number of points that a team finishes in one sprint is its velocity, and it tells how much to take next time. So far, this is our method from Section 33.1 in another form: the past decides. The trouble begins when somebody *outside* sees the number. If points are compared between teams, or if "more velocity" becomes a goal, the points get larger and the work stays the same. Jeffries wrote in 2019 that he may have invented the points, and that he is sorry if he did. He goes further: he would not compare guesses with results at all, but cut the work into small pieces and always do the most valuable one next. **Evidence: opinion.** But it comes from somebody who should know. We follow him in the order of the work, and not in the first point, because Ana needs a date. In Chapter 37, we look at the general rule behind this.

### Companies are not recipes

In 2012, two coaches described how the music service Spotify organized its teams, with "squads" and "tribes". Companies all over the world copied it. In 2020, a former employee, Jeremiah Lee, wrote that the model had never been fully in use at Spotify itself, that it had been more of a wish, and that the freedom of the teams had made it hard to work together [11]. It is the view of one person, but the text quotes others who were there.

Another example, described by the company itself: the maker of the project tool Basecamp works in cycles of six weeks with two quieter weeks after each, for repairs and for thinking [12]. Before a cycle, a small group decides what is worth six weeks. They do not ask "how long does it take?" but "how much time is it worth to us?" The date is fixed, and the content is cut until it fits. If it is not ready after six weeks, it is not automatically continued. There is no long list of old wishes. What is important will come back.

This is a report about their own house, and it sells a book and a tool. But the thought is useful, and we have already used it: fix the date and let the content vary. The other way around, "all ten, and by the 17th", there is only one thing left that can give way, and that is the quality.

<figure>
<img src="../figures/fig33-10.svg" width="680" alt="Two ways to plan: date and content fixed, then quality gives way. Date and quality fixed, then the content gives way.">
<figcaption><b>Figure 33.10</b> Which side gives way? If date and content are both fixed, and the guess was too low, the difference is taken from what nobody sees at first: tests, reviews, and sleep.</figcaption>
</figure>

### Check yourself

A team has been "doing Scrum" for a year. Each sprint ends on time. The wishes that are not ready go into the next sprint. The review takes place without users, since "they have no time". The velocity rises by 5% per month. What do you look at first?

<details><summary>Answers</summary>

At the review. Without users, the team does not learn whether it builds the right thing, and that was the reason for working in rounds. Then at the wishes that move on: how old are they? Work that is "nearly done" for three sprints has brought nothing to anybody. The velocity says nothing. In a year it has grown by 80%, and it is more probable that the points have become smaller than that the team is almost twice as fast. Count the wishes that are in use.
</details>

## 33.5 Flow

### Stop starting, start finishing

Mina works on the waiting list. She has a question for Ana and waits for the answer, so she begins with the bill. Then a review comes from Tomas. Then she remembers the letters. In the evening, four things are begun and none is finished. Everybody was busy all day.

We can calculate what this costs. Take a team of three with full days of eight hours and an endless list of wishes of 4 to 20 hours. In every second wish, there is a question in the middle, and the answer takes two days. Everybody divides the day evenly among the wishes that they have begun and that do not wait, and each change between two wishes costs half an hour, until one is back in the matter. Two days and half an hour are assumptions. Now vary only one number: how many wishes each person may have open at once.

<figure>
<img src="../figures/fig33-11.svg" width="680" alt="Open wishes per person 1, 2, 3, 4, 6: 2.7, 3.7, 5.5, 7.8, 13.9 days per wish. Finished per week 5.5, 7.7, 7.7, 7.2, 6.2.">
<figcaption><b>Figure 33.11</b> More open wishes per person: the bars show how long a wish takes from beginning to end, and the line shows how many are finished per week. The second open wish fills the time of waiting. From the third one on, only the bars grow.</figcaption>
</figure>

With one open wish each, the team finishes only 5.5 per week, since people sit and wait for answers. With two, it is 7.7. So Mina was right to begin something else. But the third wish brings nothing, and with six open ones, each wish takes 13.9 days instead of 3.7, and the team finishes fewer.

Which number is best depends on the assumptions. If nobody ever has to wait, one open wish is best. If the answers take four days, it is three. If a change costs nothing, more open wishes do not reduce the number that is finished. Only one thing was the same in all our variants: the time per wish grows with each open wish.

This is Little's law from Chapter 28 once more. The time is the number of open wishes divided by the number that are finished per day. With three each: 8.4 are open in the team, 7.7 are finished per week or 1.54 per day, and 8.4 / 1.54 = 5.5 days. If the team cannot finish more per day, there is only one way to make wishes *arrive* earlier: begin fewer of them. And if waiting is the reason for the many open ones, make the answers faster: Ana now looks at the questions each day at noon.

This is the idea of **Kanban**. The work hangs on a board with columns, such as "waiting", "in work", "review", "installed". Each column has a limit, the **WIP limit** (*work in progress*). If "review" is full, nobody may begin something new. One helps with the reviews. This feels wrong on the first day, since somebody has "nothing to do". But what the groups get is not busy people. It is finished wishes.

The Kanban Guide asks for four numbers [13]: how many are open, how many are finished per week, how long a finished one took, and how old each open one is *today*. The last one is the most useful. A card that has been in work for twelve days, when most take three, needs a conversation now. And instead of guessing each wish, one can promise from the past. The guide's example is a sentence like "85% of all wishes are finished within eight days".

### Which one first?

If there is little room, the order matters. Take two wishes: A needs 20 hours and brings 4 points per week, B needs 6 hours and brings 3. A is worth more. But if A goes first, B waits for 20 hours, and this **cost of delay** is 20 · 3 = 60 (in hours times points per week). If B goes first, A waits only for 6 hours: 6 · 4 = 24.

<figure>
<img src="../figures/fig33-12.svg" width="680" alt="A first: B waits 20 hours at 3 points, 60 lost. B first: A waits 6 hours at 4 points, 24 lost.">
<figcaption><b>Figure 33.12</b> What the waiting costs. While one wish is being done, the other one brings nothing. Not the more valuable one goes first, and not the shorter one, but the one with more benefit per hour of work: 3 / 6 is more than 4 / 20.</figcaption>
</figure>

So divide the benefit per week by the hours, and begin with the largest result. If the tasks are done one after the other, do not depend on each other, and each week of waiting costs the same, this order is the best possible, as W. E. Smith proved in 1956 [14]. For our ten wishes it was worth 93 instead of 79 points. The numbers for the benefit are rough, but the hours differ by a factor of five, and so even rough numbers separate the first from the last.

The rule has a hole, and Ana finds it at once. "The report for the city is number eight on your list. If it is not there on December 15, we lose the money for next year." The rule assumes that waiting costs the same in each week. For the report, it costs nothing until the 15th, and then everything. Such wishes with a hard date are planned backwards: the report has a guess of 10 hours, and even with the worst surprise so far, 34 are enough. This is almost a week and a half for the whole team. So it must be begun by the end of November.

With it, the promise for December 17 has these seven: move a booking, large letters, reminders, weekly events, removing the old switch, bills, and the report. They fit in 98% of the futures. The waiting list, time zones, and photos come if there is time. Ana thinks for a moment. "That is fine. Until today, I had believed that I had to choose between everything and nothing."

### Check yourself

A support team has 40 open tickets. It closes 8 per day, and 8 new ones arrive per day. How long does a ticket take on average? The boss suggests that everyone should work on more tickets at the same time, "so that nobody has to wait for the first answer". What happens? What would really halve the time?

<details><summary>Answers</summary>

40 / 8 = 5 days. If more tickets are in work at the same time, and each change costs something, fewer than 8 are closed per day, while 8 still arrive. The pile grows, and with it the time for each. The first answer comes earlier, but the solution later. To halve the time, the pile must fall to 20: close a few more than arrive for some days, for example by taking no new projects for a week, or make sure that fewer tickets arrive, by repairing the cause of the most frequent ones.
</details>

## 33.6 Choosing

### Three questions

There is no best process, as there is no best shoe. Ask:

1. **What is the largest risk**, and in which way do we learn about it earliest? If it is "nobody wants this", you need users in short rounds. If it is "it must never fail", you need proofs and documents.
2. **How does the work arrive?** A stream of small, unplanned things (repairs, questions, incidents) fits a flow with limits. A large goal that several people must reach together fits rounds with a common goal.
3. **What does a round cost?** Lower this price first. A team that needs two days for a release cannot learn every week, whatever its process is called.

<figure>
<img src="../figures/fig33-13.svg" width="680" alt="Stages, rounds and flow compared.">
<figcaption><b>Figure 33.13</b> The same questions for all three ways. Real teams mix them: a large project in stages, the teams in it in rounds, and the group that repairs faults as a flow.</figcaption>
</figure>

Our three take from each what they need. A board with a limit of two for the whole team: the wish on which all three work, and one to go on with while the first one waits for an answer. Every second Friday 45 minutes with Ana: show what is running, look at the order, ask what got in the way. And a file with two numbers for each finished wish.

### What a machine may do here

- **Do not let it guess hours.** A model has read thousands of plans and very few honest results. It will give you a confident number without your team's past. Let it run your simulation instead.
- **Let it look for forgotten work.** "What is missing in this list?" is a good question. Migration, documents, permissions, the change of the help page: here, much reading is a strength.
- **Count its work in your numbers.** If agents write half of the code, the past from last year does not hold any more. Begin a new list. In the experiment of Section 1.5, developers expected to be faster with AI by 24%, and measured they were slower.
- **Limit what is open.** Ten agents can begin ten wishes in one minute. Then ten changes wait for one person who can read. The WIP limit belongs at the review.
- Not to a machine: what is worth doing, and what you promise to somebody.

### Limits

All numbers about our team come from a model with a few rules. It does not know that people learn, get tired, or help each other. The points for the benefit are opinions. The simulation of the open wishes contains assumptions about switching and waiting, and the best limit depends on them. Little's law does not. It says how long a wish takes if one knows how many are open and how many are finished, but not why.

We have also left out the very large: programs with fifty teams. There are frameworks for them, with much advertising and little independent evidence. What we know from Chapters 18 and 26 points in another direction: cut the system so that the teams need each other as little as possible. Then many small processes are enough.

On December 17, seven of the ten wishes were running. The waiting list was one of them. The old switch had been forgotten, although it was promised, and the photos and the time zones had to wait. You will meet all three again, in Chapters 35, 36, and 38. (The wishes belong to the story. Into the program of this book went only what a chapter needs. Its reader of calendars, for example, still skips weekly events.) And "large letters" had taken 20 hours.

## Summary

- Surprises go to one side. So a sum of typical guesses is too low, and the average of the past counts, not the median.
- Draw the surprises of the past by lot, a thousand times. Then promise with a probability: a date for everything, or, better, a content for a fixed date.
- People plan from the inside and forget their own past. Guess alone, without a number that somebody has said before, and compare with what similar things took.
- A process decides when you learn that you were wrong. Rounds bring value earlier, and they bring errors to light earlier. They need a cheap release.
- Royce warned against simple stages, and rounds are as old as the profession. Scrum fixes the length of a round, and Kanban limits what is open.
- Time = open wishes / finished per day. Begin less, finish more. Do first what brings the most benefit per hour, and plan hard dates backwards.

## Lab 33. A promise for six weeks

You write the tools of this chapter and use them for another team. It takes about 130 minutes. Download [lab-33.zip](https://leorium.com/software-engineering/downloads/lab-33.zip) and run `sh run.sh`. 0 of 12 checks pass before you start.

1. **Futures** (35 minutes): complete `futures`, `chance`, and `promise` in `plan.py`. The lots are already drawn, so everybody gets the same result.
2. **Order and board** (45 minutes): `order` finds the best sequence. `board` calculates from a list of events what the board says about the team.
3. **Are the ranges honest?** (20 minutes): `widen` says by how much the ranges of a person must be widened, so that they are right in, for example, 80% of the cases.
4. **Promise something** (30 minutes): use your functions for the eight wishes in `team.py`, and answer the five questions.
5. **Your own past** (from today on): write down a guess and the result for your next ten pieces of homework. Then calculate your factor.

<details><summary>Hints</summary>

- A future is one row of lots: one place in the past for each wish.
- For `promise`: sort, and count how many futures have to be covered. What does your computer say to `0.07 * 100`?
- For `order`: compare two neighbors. When does it help to exchange them?
- A wish that starts on day 1 and ends on day 6 was open on six days.
- For `widen`: first calculate for each single range which factor it would need.

</details>

## Quiz 33

1. Five past tasks had the factors 1, 1, 1, 1, and 6. Give the median and the average. A new project has 20 such tasks of 5 hours each. What do you expect for the sum, and why is the median useless here?
2. In 1,000 simulated futures, a project is ready within 10 weeks in 500 and within 14 weeks in 850. The boss says: "So we promise 10 weeks." Write the two sentences that you answer.
3. **Find the flaw.** "Our estimates have become much better. A year ago, only 40% of the tasks were ready within the estimate, and today it is 95%."
4. A team has 12 open tasks and finishes 3 per week. How old is a task when it is finished, on average? The team sets a limit of 6. What changes after some weeks, and what does not?
5. Three tasks: P needs 2 weeks and brings 6 points per week. Q needs 1 week and brings 2. R needs 4 weeks and brings 10. In which order do you do them? How many points are lost by waiting in your order, and how many in the opposite one?
6. A salesperson promises a customer five functions by March 1, and then tells the team. Which of the four sides in Figure 33.10 will give way? What would you propose to the salesperson?
7. **Defend or refute.** "We are agile, so we do not plan."
8. A company compares its ten teams by velocity and pays a bonus to the best. Describe what the numbers look like after half a year, and what the company knows then.
9. Royce's picture of 1970 and his text say different things. Why has the picture won? Name another case from this book in which a short form has replaced a careful text.
10. A guess for a task is "between 2 and 4 days". Of the last 20 such ranges, 9 contained the real value. What do you do with the next range, and what do you tell the person?
11. **Design.** A team of five gets 30% of its time taken by unplanned repairs, at irregular moments. In every sprint, a third of the plan is left over, and everybody is frustrated. Propose a change of the process, and say how you would see after two months whether it helped.
12. An agent has written a plan for you, with 14 tasks and hours for each, 61.5 in total. Which parts do you use, and which not?

<details><summary>Answers</summary>

1. The median is 1, and the average is 2. For 20 tasks: 20 · 5 · 2 = 200 hours. With the median one would plan 100, but among 20 tasks there are on average four with the factor 6, and nothing balances them.

2. For example: "In half of the cases, we will not keep 10 weeks. If a broken promise is expensive, say 14 weeks, and we will probably be earlier, or tell us which part may be missing after 10."

3. If the estimates are twice as high as before, 95% are kept, too. "Within the estimate" can be reached by guessing high. Look at the factor of needed and guessed hours: its average should be near 1, and its spread should be smaller than a year ago.

4. 12 / 3 = 4 weeks. With 6 open ones and still 3 per week, it is 2 weeks. The number of finished tasks per week stays about the same at first, and may rise a little, because of fewer changes. New wishes wait longer *before* the board. This waiting existed before as well, but nobody saw it.

5. Points per week of work: P 3, R 2.5, Q 2. So P, R, Q. R waits 2 weeks, 2 · 10 = 20, and Q waits 6, 6 · 2 = 12, together 32. The other way around, Q, R, P: 1 · 10 + 5 · 6 = 40. (If you also count the time in which a task itself is being done, both numbers are larger by 54, and the difference is the same.) It is small, because the three ratios are close to each other.

6. Date and content are promised, and the team cannot grow overnight, so the quality gives way. Propose: promise March 1 with the two most important functions, and name the others as "in the order that you want, about one per month". And the next time, ask the team before.

7. Refute. The manifesto says that reacting to change has more value than following a plan, and that plans have value. In the study of 2015, agile projects planned as much at the beginning as others. The difference is that they change the plan when they have learned something.

8. All velocities have risen, the bonus goes to those with the largest points, and nobody can say whether more was finished. The company has lost its numbers for planning as well, since the past no longer fits.

9. A picture with seven boxes and arrows can be understood in ten seconds, taught, and written into a contract. The warnings need reading. Another case: Knuth's sentence about optimization (Section 31.1), which is quoted without the sentence after it.

10. 9 of 20 is 45%. Widen the range with a factor from the past, until about 80% would have been inside, for example to "1.3 to 6 days". Do not blame the person. Nearly everybody gives ranges that are too narrow. Show them the list, since only results help.

11. For example: take the repairs out of the sprint plan. One person per week looks after repairs only, as a flow with a limit, and four plan a sprint with four fifths of the time. Or plan only 70%. After two months, look at the share of the plan that is finished, the age of the repairs, and whether the same kinds of faults return. If the repairs do not get fewer, look at their causes (Chapter 28).

12. Use the list of tasks: check it against your own, and look for things that you had forgotten. The hours have no basis in your past, and "61.5" pretends to an exactness that nobody has. Give the tasks your own guesses, before you read the agent's numbers.

If you missed question 1, 2, or 12, reread Section 33.1. For 3 or 10, reread 33.2. For 7 or 9, reread 33.3, for 6 or 8, reread 33.4, for 4 or 5, 33.5, and for 11, 33.6.
</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| estimate | 估算 | planning fallacy | 規劃謬誤 |
| Monte Carlo simulation | 蒙地卡羅模擬 | anchoring | 錨定效應 |
| planning poker | 規劃撲克 | spiral model | 螺旋模型 |
| sprint | 衝刺 | product owner | 產品負責人 |
| definition of done | 完成的定義 | velocity | 團隊速率 |
| WIP limit | 在製品限制 | cost of delay | 延遲成本 |

## References

1. R. Buehler, D. Griffin, and M. Ross, ["Exploring the 'planning fallacy': why people underestimate their task completion times"](https://bear.warrington.ufl.edu/brenner/mar7588/Papers/buehler-et-al-1994.pdf), *Journal of Personality and Social Psychology* 67(3), 1994.
2. M. Jørgensen, ["What we do and don't know about software development effort estimation"](https://www.infoq.com/articles/software-development-effort-estimation), *IEEE Software*, 2014.
3. B. Flyvbjerg and others, ["The empirical reality of IT project cost overruns: discovering a power-law distribution"](https://arxiv.org/abs/2210.01573), *Journal of Management Information Systems* 39(3), 2022.
4. J. L. Eveleens and C. Verhoef, ["The rise and fall of the Chaos report figures"](https://www.cs.vu.nl/~x/chaos/chaos.pdf), *IEEE Software* 27(1), 2010.
5. C. Larman and V. R. Basili, ["Iterative and incremental development: a brief history"](https://www.craiglarman.com/wiki/downloads/misc/history-of-iterative-larman-and-basili-ieee-computer.pdf), *IEEE Computer*, June 2003.
6. B. W. Boehm, ["A spiral model of software development and enhancement"](https://www.cse.msu.edu/~cse435/Homework/HW3/boehm.pdf), *IEEE Computer*, May 1988.
7. K. Beck and others, ["Manifesto for Agile Software Development"](https://agilemanifesto.org/), 2001.
8. P. Serrador and J. K. Pinto, ["Does agile work? A quantitative analysis of agile project success"](https://apm.org.uk/media/r01fph3t/does-agile-work-a-quantitative-analysis-of-agile-project-success.pdf), summary of the article in the *International Journal of Project Management* 33(5), 2015.
9. K. Schwaber and J. Sutherland, [*The Scrum Guide*](https://scrumguides.org/scrum-guide.html), November 2020.
10. R. Jeffries, ["Story points revisited"](https://ronjeffries.com/articles/019-01ff/story-points/Index.html), May 23, 2019.
11. J. Lee, ["Failed #SquadGoals"](https://www.jeremiahlee.com/posts/failed-squad-goals/), April 19, 2020.
12. R. Singer, ["Bets, not backlogs"](https://basecamp.com/shapeup/2.1-chapter-07), in *Shape Up*, Basecamp, 2019, read December 28, 2026.
13. [*The Kanban Guide*](https://kanbanguides.org/english/), May 2025.
14. W. E. Smith, ["Various optimizers for single-stage production"](https://doi.org/10.1002/nav.3800030106), *Naval Research Logistics Quarterly* 3, 1956.
