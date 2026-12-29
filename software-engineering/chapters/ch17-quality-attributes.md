# Chapter 17. Quality attributes and trade-offs

Ana does not want to be the only one who books any more. From July on, the thirty groups should do it themselves, with their phones. Mina asks what is important. "It must be fast and safe," says Ana, "and it must always work." Everybody nods, and everybody writes it down.

Now build two programs. Both have the commands of Chapters 4 to 16, and both pass every test. The first one answers in 90 milliseconds, and when somebody pulls the plug, seven confirmed bookings are gone. The second one needs 240 milliseconds and loses nothing. Which of them is "fast and safe"?

The tests do not know. All of them ask *what* the program does. None asks *how well*.

By the end you should be able to:

- turn words such as "fast" and "always" into sentences that can be measured;
- choose between average, median, and percentile, and say what each one hides;
- calculate how much failure a promise allows;
- find out whether two wishes really are in conflict, and at which number;
- write down a decision in such a way that somebody understands it in two years.

You need requirements (Chapter 4), contracts (Chapter 5), and the store of `slot` (Chapter 6).

## 17.1 How well?

### The same functions, another program

A **quality attribute** says how well a system does what it does: how quickly, how reliably, how safely, how easily for its users, and how cheaply it can be changed. Older books call them "non-functional requirements". It is a misleading name. When researchers looked at 530 such requirements in the documents of 11 projects in five companies, 75% of them described behavior after all, such as "answers within ..." [1].

**Evidence: medium.** Real documents from industry, but only from five companies, and the researchers sorted the sentences by hand.

The idea of a list is old. In the 1970s, people drew trees in which "quality" is split into smaller and smaller parts, down to something that can be counted [2]. Today's standard list, ISO/IEC 25010 of 2023, has nine groups [3]:

| group | a question for `slot` |
|---|---|
| functional suitability | does it book what was asked for? |
| performance efficiency | how long does an answer take? |
| compatibility | does it work next to other programs, and with their data? |
| interaction capability | can Lou book without asking Ana? |
| reliability | does it work when it is needed? |
| security | can a stranger cancel a booking? |
| maintainability | how long does the next change take? |
| flexibility | can it move to another computer? |
| safety | can anybody get hurt? |

A list helps you to *ask*. It does not answer. If you write "the system shall be reliable" for each line, you have nine sentences with which nobody can disagree. That is the sign of an empty sentence: its opposite is something nobody would want.

### From a wish to a scenario

What did Ana mean by "fast"? She did not know herself. So Mina asked when it had annoyed her. "On the first of the month. At seven in the evening, the new month opens, and everybody calls at once."

This is worth more than a number, because it says *when*. Around the year 2000, a group at the Software Engineering Institute in Pittsburgh made a form of it that is still in use, the **quality attribute scenario** [4]. It has six parts:

<figure>
<img src="../figures/fig17-1.svg" width="680" alt="The six parts of a scenario. Source: one of thirty people, by phone. Stimulus: books a room. Environment: the first hour of a new month. Artifact: the server. Response: keeps the booking and confirms it. Measure: 99 of 100 within one second.">
<figcaption><b>Figure 17.1</b> "It must be fast", as a scenario. The two parts in color are the ones that a wish usually leaves out: when, and how one measures it.</figcaption>
</figure>

As a sentence: *When one of thirty people books by phone in the first hour of a new month, the server keeps the booking and confirms it, for 99 of 100 requests within one second.*

Where does the one second come from? Not from a book. Mina watched six people in a trial. After about one second without an answer, they looked up. After two seconds, they pressed again. (And this second press is dangerous: it is a second request. Chapter 23 comes back to it.)

A scenario works like the examples of Chapter 4. It is a sentence that a program can *fail*. And it is allowed to be modest: "The report for the year takes at most an hour" is a good scenario, because now nobody will spend a week on making it quicker.

### Check yourself

1. "The system shall be easy to maintain." Turn it into a scenario with a source, a stimulus, and a measure.
2. Which part is missing? "On the opening evening, 99 of 100 bookings are confirmed quickly."
3. Name a scenario for `slot` whose measure is *not* a time.

<details><summary>Answers</summary>

1. For example: "Ana wants another price for one of the rooms. A developer who has never seen this part changes it, with tests, in less than half a day."
2. The measure. "Quickly" is again a wish. The source ("a member of a group, by phone") is missing, too.
3. For example: "The power fails right after a booking was confirmed. After the restart, the booking is there: 0 of 100 tries lose one."

</details>

## 17.2 What a number hides

### Ten answers

Here are ten answer times in milliseconds:

120, 130, 130, 140, 150, 150, 160, 180, 240, 4600

The average is 600. Not one person has waited for 600 milliseconds. Nine had an answer after a quarter of a second at most, and one thought that the program was broken. The average describes somebody who does not exist.

<figure>
<img src="../figures/fig17-2.svg" width="680" alt="Ten answer times in order: 120, 130, 130, 140, 150, 150, 160, 180, 240, 4600. The median is the fifth, 150. p90 is the ninth, 240. The largest is 4600. The average is 600.">
<figcaption><b>Figure 17.2</b> The ten answers in order. The median tells you about the person in the middle, the 90th percentile about nine of ten, and the maximum about the unluckiest. The average is 600, a time that nobody had.</figcaption>
</figure>

To see more, sort the times. The **median** is the value in the middle: at least half of the times are not larger. Here it is the fifth one, 150. More generally, the **percentile** p is the smallest value that at least p percent of the times do not exceed. For the 90th, written p90, we need 90% of ten, so the ninth value: 240. For p91, nine values are not enough any more. We need the tenth: 4600.

So a goal for answer times usually needs *two* percentiles, for example p50 below 200 and p99 below 1000. The first one is about normal life, the second one about bad luck. For frequent requests, the maximum is a bad goal, because a single hiccup of the network breaks it, and you can do nothing about it. For something rare, such as Ana's report, there is nothing better.

### One percent is not one percent of the people

"Only 1% of the answers are slow." That sounds like few unlucky people. But a person who looks for a free evening asks for twenty lists. The probability that all twenty are quick is 0.99²⁰ ≈ 0.82. So 18% of these people meet at least one slow answer.

In large systems, it goes the other way round, too: one page is put together from the answers of many computers, and it waits for the slowest one. Jeffrey Dean and Luiz Barroso of Google calculated this in 2013 [5]: if each computer is slow in 1 of 100 cases and a page needs 100 of them, then 63% of the pages are slow.

1 − 0.99¹⁰⁰ ≈ 0.63

<figure>
<img src="../figures/fig17-3.svg" width="680" alt="Chance that a page is slow if each answer is slow in 1% of cases: 1 answer 1%, 10 answers 10%, 20 answers 18%, 50 answers 39%, 100 answers 63%.">
<figcaption><b>Figure 17.3</b> Each single answer is slow in 1% of the cases. The more answers a page needs, the more probable it is that at least one of them is slow. (This assumes that they are independent of one another.)</figcaption>
</figure>

### Mixing hides, too

A month of our trial has 2,100 bookings, 600 of them on the opening evening. In one version, 15 bookings took between 1.2 and 1.6 seconds. That is 0.7% of the month. "99 of 100 within a second" is fulfilled!

But all 15 were on the opening evening. There it is 15 of 600, or 2.5%. The one evening that Ana had talked about was bad, and the number for the month had swallowed it.

<figure>
<img src="../figures/fig17-4.svg" width="680" alt="15 slow bookings among 2100 of the month are 0.7%. The same 15 among 600 of the opening evening are 2.5%. The limit is 1%.">
<figcaption><b>Figure 17.4</b> The same 15 slow bookings, divided by the month and by the evening. The scenario says <em>when</em>, so it is the second number that counts.</figcaption>
</figure>

So before you believe a number, ask three questions. *Whose* requests are in it? *Which time* does it cover? And *where* was it measured? A server that measures its own answers knows nothing about the slow phone network in the cellar of the club. Best is a clock in the phone.

### Check yourself

1. Seven times: 10, 10, 20, 20, 30, 40, 400. What are the average, the median, and p90?
2. After a change, the average has fallen from 300 to 200, and p99 has risen from 900 to 2500. How can that be? Is it an improvement?
3. A page needs 10 answers, and each is slow with 1%. How often is the page slow?

<details><summary>Answers</summary>

1. The sum is 530, so the average is about 76. The median is the fourth value: 20. For p90 we need 90% of 7, which is 6.3, so the seventh value: 400.
2. For example, a store of recent answers (a *cache*) makes most requests much quicker, and those that are not in it take longer than before. Whether it is better depends on the scenario. If the limit for p99 is one second, it is now broken.
3. 1 − 0.99¹⁰ ≈ 9.6%.

</details>

## 17.3 "Always" is a number, too

### Counting nines

"It must always work." Nothing always works. The power fails, a drive breaks, somebody installs a new version. The question is how much failure one can live with. The usual measure is **availability**: the share of the time in which the system works, or better the share of the requests that get a good answer.

A month of 30 days has 43,200 minutes. With 99.9%, one in a thousand of them may be lost, which is 43 minutes.

<figure>
<img src="../figures/fig17-5.svg" width="680" alt="Down time in 30 days: 99% 7.2 hours, 99.9% 43 minutes, 99.99% 4.3 minutes, 99.999% 26 seconds.">
<figcaption><b>Figure 17.5</b> How long a system may be down in 30 days. Each additional nine leaves a tenth of the time. With 99.99%, there are four minutes for the whole month. A person who must first wake up cannot repair anything in this time.</figcaption>
</figure>

People speak of "three nines" for 99.9%. In the chapter on risk of its book on operation, Google says that one more step in reliability can cost a hundred times as much as the one before [6]. That is no law of nature, but the reasons are easy to see. For 99%, you need one computer and somebody who looks after it in the morning. For 99.9%, somebody must be reachable in the evening. For 99.99%, no person is quick enough: there must be a second system, and the change to it must work by itself.

What does Ana need? Between 7 and 23, one failure in a thousand. At night nobody is in the house, and she does not care. This half sentence is worth a lot of money: at night, one may install, copy, and repair.

### A chain of parts

A request goes through several parts, and all of them must work. If they fail independently of one another, multiply:

| part | works |
|---|---|
| the phone and its network | 99.5% |
| the connection of the clubhouse | 99.95% |
| our server | 99.9% |
| **all together** | **99.35%** |

Mina could make the server ten times as reliable, 99.99%. Then the user gets 99.44% instead of 99.35%. Nobody would notice. The weakest part decides, and it does not belong to us. That is why the same chapter says that a user with a 99% reliable phone cannot tell 99.99% from 99.999% [6].

With *copies*, it is the other way round: it is enough if one of them works. Two servers with 99% each fail together in 0.01 · 0.01 of the time, which makes 99.99%. This is a wonderful calculation, and it is nearly always wrong, because the two do not fail independently. They stand in the same cellar, hang on the same cable, and got the same faulty version at the same time. Chapter 27 is about this.

### A budget for failure

Turn the promise round: with 99.9% and 5,000 requests a day, five may fail. In 30 days, that is 150. This is an **error budget**. As long as something is left of it, you may take risks: try out a new version, change the drive, experiment. When it is used up, you repair before you build something new. So the number answers a question about which developers and managers otherwise argue with feelings: may we release today?

<figure>
<img src="../figures/fig17-6.svg" width="680" alt="Error budget of a month, 150 lost requests. Day 4: a new version costs 35, 115 left. Day 8: a full drive costs 40, 75 left. Day 12: the second version costs 80, 5 more than there was.">
<figcaption><b>Figure 17.6</b> A month with a budget of 150 lost requests. A new version costs 35, a full drive 40, and a second version 80. On the 12th, nothing is left, and releases stop.</figcaption>
</figure>

Three words are used for this, and they are easily confused. What you *measure* (the share of good answers) is a **service level indicator**, SLI. The *goal* for it (99.9%) is a **service level objective**, SLO. And a *contract* with a customer, which says what happens if the goal is missed, for example that money is paid back, is a **service level agreement**, SLA [13]. Ana needs the first two. Chapters 27 and 28 use them in operation.

### Check yourself

1. How long may a system with 99.5% be down in 30 days?
2. A service needs four other services for each answer, and each of them works 99.9% of the time. What can it promise at best?
3. The error budget of the month is used up on the 12th. What do you do, and what not?

<details><summary>Answers</summary>

1. 0.5% of 43,200 minutes = 216 minutes, or 3.6 hours.
2. If the four fail independently, 0.999⁴ ≈ 99.6%, and that is without its own faults. It can promise more only if it still has a useful answer when one of the four is missing.
3. Look for the causes of the lost requests and repair them. Changes that make the system more reliable are allowed. New functions wait. If this happens every month, the goal or the system is wrong, and one must talk about it.

</details>

## 17.4 Fast or safe?

### A gap in our own program

We often say that one must choose between fast and safe. Let us measure it instead. First, a confession: up to version 0.9, `slot` could lose a confirmed booking.

`store_save` writes all bookings to a new file and then gives it the old name (Chapter 7). When the function returns, the bookings are *in the hands of the operating system*. The system keeps them in the working memory at first and writes them to the drive a little later, because that is quicker. If the program crashes in this moment, nothing happens. If the *power* fails, they are gone, although `slot` has already said "booked: number 7". That something confirmed survives such an event is called **durability**.

There is a call for it, `fsync`. It waits until the bytes have been handed to the drive. But the drive has a quick memory of its own, which forgets everything without power, too. On a Mac, `fsync` does not wait for the permanent one, and its manual says so openly. For that, there is a stronger call, `F_FULLFSYNC` [7]. On Linux, `fsync` also tells the drive to empty its quick memory.

<figure>
<img src="../figures/fig17-7.svg" width="680" alt="Four places of a booking: in slot, lost if the program crashes; in the system's memory, survives a crash of the program; in the drive's quick memory, may be lost in a power cut; in the permanent memory, survives all.">
<figcaption><b>Figure 17.7</b> Four places for a booking on its way, and what each of them survives. Version 0.9 said "booked" after the second one.</figcaption>
</figure>

### What does safety cost?

We measured how long saving 1,000 bookings takes, 300 times for each way and all ways in turns, on a Mac that was very busy with other things:

```text
1000 bookings, 300 times          median       p99
all bookings, no waiting          1.52     98.44 ms
all bookings, fsync               1.14     31.73 ms
all bookings, permanent          20.75    189.29 ms
one line, no waiting              0.26     58.31 ms
one line, fsync                   0.15     14.12 ms
one line, permanent               5.80    118.95 ms

```

Really safe is about fourteen times slower than not waiting. So is it "fast *or* safe"? Look at the scenario again. The limit is 1000 milliseconds. Saving takes 21 instead of 1.5, and in bad cases about 190. *No person can notice this.* For one booking, there is no conflict at all.

Where does it begin? Bookings must be saved one after the other. With 21 milliseconds each, about 48 per second are possible. On the opening evening there are 600 in one hour, one every six seconds, so we seem to be far away. But that is an average, and Section 17.2 has just warned us. Take the worst case instead: all thirty people press at 19:00:00. The first waits 21 milliseconds, and the last one 30 · 21 ≈ 620. This is still below the limit, but not far below. With 48 people it would be a full second. *There* the two wishes collide.

<figure>
<img src="../figures/fig17-8.svg" width="680" alt="Waiting time of the last person if n people press at the same moment. All bookings, permanent: 21 ms each, 30 people 620 ms, limit of 1000 ms at 48 people. One line, permanent: 5.8 ms each, 1000 ms at 172 people. Without waiting: 1.5 ms each.">
<figcaption><b>Figure 17.8</b> How long the last one waits if many people press at the same moment. Each way of saving meets the limit at another number of people.</figcaption>
</figure>

**Evidence: weak.** One laptop with one drive, and it was busy. On a quiet one, all ways are faster, and the factor can be quite different. On Linux, `fsync` and "permanent" are the same call. The program is in [programs.zip](https://leorium.com/software-engineering/downloads/programs.zip), `code/ch17/save.c`, so try it. It measures only the saving: when `slot` starts, it also compares all bookings with each other, and with several thousand of them this takes longer than the drive (Chapter 31).

So for each pair of wishes, ask: **at which number do they collide, and how far away from it are we?** A place where one decision helps one attribute and harms another is called a **trade-off point**. The method ATAM, published by the same institute in 2000, collects the scenarios of all people involved, ranks them, and looks for exactly these points in a design [8]. It takes several days with many people. For `slot`, one table and one hour are enough.

### A third way

Often a trade-off is not a law but a property of *this* design. In the table, the last line is interesting: write only the new booking at the end of a file, instead of all of them. This needs less than a third of the time, because only one thing must be waited for and not two (the folder does not change). And it does not become slower if there are more bookings. Databases work in this way. They have a second trick: if ten bookings are waiting, write all ten and then wait *once*. Then the ten together pay for a single wait.

So why do we not do it? Because it costs something else. The file is then a list of *events* ("booked", "canceled", "moved"). To find out who has the blue room today, one must play them all from the beginning, and sometimes tidy up. That is more code, and more places for mistakes. We would pay with *maintainability* for a speed that nobody needs. Mina's decision for version 0.9.1:

```c
/* Wait until the drive has this file in its permanent memory, so that it survives a power cut. */
static bool settle(int fd) {
#ifdef STORE_NO_WAIT                    /* only for tests that write thousands of files */
    return fd >= 0;
#elif defined F_FULLFSYNC               /* on a Mac, fsync does not wait for the permanent memory */
    if (fcntl(fd, F_FULLFSYNC) == 0) return true;
    return (errno == ENOTSUP || errno == EINVAL || errno == ENOTTY) && fsync(fd) == 0;  /* this drive cannot do more than fsync */
#else
    return fsync(fd) == 0;
#endif
}

/* Write everything into a new file first. Only when it is safe does it take the place of the old one. */
bool store_save(void) {
    assert(valid());
    FILE *f = fopen(NEW, "w");
    if (!f) return false;
    for (int i = 0; i < count; i++)
        fprintf(f, "%d %s %d %d %s %s\n", all[i].id, all[i].day, all[i].from, all[i].to, all[i].room, all[i].name);
    bool written = fflush(f) == 0 && !ferror(f) && settle(fileno(f));
    if (fclose(f) != 0) written = false;
    if (!written || rename(NEW, DATA) != 0) return false;
    int folder = open(".", O_RDONLY);           /* the new name stands in the folder, which must be safe, too */
    bool kept = folder >= 0 && settle(folder);
    if (folder >= 0) close(folder);
    return kept;
}
```

Three details are easy to forget. The *order* matters: first the new file must be safe, then it gets the old name. Otherwise the drive may keep the name before the content, and after a power cut the name leads to an empty file. Then not the last booking is gone, but all of them. The *folder* must be made safe, too, because the name of the file stands in it. And the *result* must be checked: if waiting fails, the user must not read "booked". Look at the error, too. "This drive does not know the stronger call" is harmless, and we take `fsync`. "Writing has failed" is not, and a second attempt that seems to work proves nothing.

<figure>
<img src="../figures/fig17-9.svg" width="680" alt="Right order: write the new file, wait, rename, wait for the folder. After a power cut: old, old, old or new, new. Wrong order: write, rename, wait for both. After a power cut: old, perhaps an empty file, new.">
<figcaption><b>Figure 17.9</b> What is on the drive if the power fails after each step. At every moment, one whole file is there, the old or the new one. In the wrong order, there is a moment without any.</figcaption>
</figure>

How hard this is was shown by a study in 2020: of five widely used programs that store data, among them SQLite and PostgreSQL, none handled a failed `fsync` completely right [9].

If the last wait fails, `store_save` returns false, although the new file is perhaps already in place. So false means "I do not know", not "it did not happen". The user must look before trying again. This third answer, neither yes nor no, will come back with every network (Chapters 23 and 27).

There is also something that `settle` does not protect. If two people start `slot` at the same moment, both read the old file, and the one who saves last wins. The booking of the other is gone, although it was confirmed. As long as Ana is the only user, this is rare. For the groups, there must be one program that takes one booking after the other: the server of Chapter 19.

There is something else that you should know. If you take out both calls of `settle`, *all tests stay green*. A test cannot pull the plug. We know from the manual and from reasoning that the line is needed, not from a test. Chapter 27 shows how to let such faults happen on purpose.

### Check yourself

1. With 21 milliseconds for each save, how many bookings can be saved in a minute? How many if ten always share one wait?
2. Tests with thousands of files would need minutes with `settle`. The `Makefile` therefore switches it off for one of the tests, with `STORE_NO_WAIT`. What is the danger, and what do you do about it?
3. Name a pair of attributes that conflict for a password: what does each side want, and where is the number?

<details><summary>Answers</summary>

1. 60,000 / 21 ≈ 2,860. With ten for each wait, about 28,600, a little less because ten must also be written.
2. The tested program is not the delivered one. So the switch must be used in one test only, the other tests must run without it, and nobody may be able to set it in the normal build by accident.
3. Security wants it long and random, and usability wants to remember and type it. The number is its length, for example. A third way is a password manager, which moves the point.

</details>

## 17.5 Does it work for people?

### Measuring use

"Can Lou book without help?" is a quality attribute, too, and it can be measured. Give a few people a real task ("book the blue room for next Tuesday, 19:00 to 20:30"), watch, and do not help (Chapter 4). Write down four things: did they finish, how long did it take, how many wrong turns were there, and where did they stop?

Five people tried the page, and all five finished. Is it good? If in truth only 55 of 100 people could do it, then five out of five would still happen by chance in 0.55⁵ ≈ 5% of all trials. So five successes say only: *probably more than half*. With 20 of 20, it would be more than 86%, since 0.86²⁰ ≈ 5%.

<figure>
<img src="../figures/fig17-10.svg" width="680" alt="If all of n people succeed, the true rate is probably above: 5 people 55%, 10 people 74%, 20 people 86%, 50 people 94%.">
<figcaption><b>Figure 17.10</b> What a perfect trial tells you. The bar shows which true success rates still fit well with it. Few people are enough to <em>find</em> problems. They are not enough to show that there are none.</figcaption>
</figure>

A small trial is therefore good for finding faults, and bad for a number. If one of five stops at the same button where you had a bad feeling, you do not need statistics.

### When the difference is small

The opposite case is a small effect with many people. In 2009, Google reported an experiment: some users got their search results 100 to 400 milliseconds later, on purpose [10]. They did 0.2% to 0.6% fewer searches. With 400 milliseconds, it was 0.44% in the first three weeks and 0.76% in the next three, and even after the delay was gone, these people searched less for some weeks.

**Evidence: medium.** A large, controlled experiment, but it is the company's own report and leaves out many details. And the effect is small: Ana, with her thirty groups, would never see 0.6%.

Both cases teach the same: **the number of people must fit the size of the effect.** For a coarse fault, five are often enough: if it stops one person in three, then at least one of five meets it in 87% of all trials (1 − (2/3)⁵). If it stops one in ten, only in 41%. For half a percent, you need hundreds of thousands. Between the two, most measurements by small teams show nothing at all, in either direction.

### Check yourself

1. Eight of eight people finish. Which true success rate would still give this in 5% of all trials?
2. Lou says: "The new page is much faster!" The logs say that it takes just as long as before. Who is right?

<details><summary>Answers</summary>

1. The number whose eighth power is 0.05: about 0.69. So probably more than 69 of 100 can do it.
2. Perhaps both. The page may show something at once and finish as late as before. Or fewer steps are needed. For Lou, the time from the wish to the finished booking counts, and not the time of one request.

</details>

## 17.6 A decision that can be read

### The question after two years

In two years, somebody new will read `store_save` and think: "Why is it waiting here? That takes 21 milliseconds, I can make it faster." Git shows *what* was changed, and at best a sentence about it. The three ways that we compared, and the numbers, are in nobody's head any more. Then there are two bad possibilities: to believe blindly, or to change it blindly.

In 2011, Michael Nygard suggested a small remedy, the **architecture decision record**, or ADR: one or two pages of text for each important decision, with a number, in the same place as the code [11]. His form has only a title and four parts. Ours for version 0.9.1 looks like this:

```text
# 1. Wait for the drive before a booking is confirmed

Status: accepted on July 1, 2027 (Ana, Mina, Tomas)

## Context

From July on, the groups book themselves. "What is confirmed must never disappear." Up to
version 0.9, a power cut could take confirmed bookings of the last seconds. An answer may
take 1000 ms. Saving takes 1.5 ms without waiting, 21 ms if we wait until the drive has
written permanently, and 6 ms if only the new line is written. Bookings are saved one after
the other. If all thirty people press at the same moment, the last one waits 620 ms.

## Decision

We save all bookings to a new file as before, and wait for the drive before we confirm.
Not waiting is faster, but nobody can notice 21 ms, and everybody notices a lost booking.
Writing single lines would be three times as fast and need a second program for tidying up.

## Consequences

- good: a power cut takes no confirmed booking. The file can still be read by people.
- bad: if 48 people press at the same moment, the last one waits a full second.
- bad: no test notices if the waiting is removed, and one test must run without it.
- look again when more than thirty groups book, or the file has more than 3,000 bookings.

```

Look at the parts. **Context** names the forces and the numbers, without judging. **Decision** is one full sentence, "we do", and says why the others were not taken. **Consequences** includes the *bad* ones. A decision without a bad consequence was either no decision or was not thought through. **Status** says whether it still holds.

If you later decide differently, do not change the old record. Write a new one and mark the old one as "superseded by 7". Otherwise nobody can see any more what was known at that time.

Our last line, "look again when", is not in Nygard's form. We recommend it. A decision depends on numbers, and it should say at which number it stops being right.

<figure>
<img src="../figures/fig17-11.svg" width="680" alt="Decision 1 is proposed, then accepted. Two years later decision 7 is accepted, and decision 1 is marked as superseded by 7. Both stay in the folder.">
<figcaption><b>Figure 17.11</b> The life of a decision. The old record stays, so that the reasons of both times can be read.</figcaption>
</figure>

### Is it used?

A study of open projects on GitHub in 2023 found that few use such records, but more each year. About half of the projects that have any have between one and five. The authors read this as a sign that many try the idea and do not stay with it [12].

**Evidence: medium.** This is about how often records are used, in public projects. Whether projects with records decide *better*, nobody has shown.

Do not write one for everything. A good filter is the price of turning back. Which library sorts a list can be changed in an afternoon. A file format that thirty groups use, or the promise to customers that nothing gets lost, cannot. Write a record if the decision is hard to undo, or if somebody could reasonably ask "why not differently?".

### What a machine may do here

Give an agent the notes of your talk and let it make a list of scenarios from them, with the question "which numbers are missing?" It is good at that. Let it write the small programs for measuring, and check them with ten values whose percentiles you know. Let it look for the weak places in a decision record: "Argue for design C."

Do not let it invent the numbers. If you ask for a scenario, you will always get one, for example "within 200 milliseconds", and it sounds as if somebody had thought about it. A number that does not come from a user, a measurement, or a contract is a decoration. The decision itself, and the talk with the person who pays for it, stay with you.

### Limits

Scenarios cover what you have thought of. The unpleasant surprise is usually a scenario that nobody wrote. Some attributes resist numbers: whether code is easy to understand can be asked and compared, but hardly measured (Chapter 37 looks at such measures). And a number that becomes a goal changes behavior: if only p99 counts, somebody will let the slowest one percent get even slower.

## Summary

- Two programs can pass the same tests and be of very different use. Quality attributes say how well a system does what it does.
- A scenario has a source, a stimulus, a time or situation, a part of the system, a response, and a measure. "When" and the measure are forgotten most easily.
- The average describes nobody. Use the median for normal life and a high percentile for bad luck, for exactly the people and the time of the scenario.
- 99.9% allows 43 minutes in 30 days. Parts in a row multiply, and the weakest one decides. An error budget turns the promise into a quantity that one can spend.
- "Fast or safe" is an empty question without numbers. Ask at which number the two collide, how far away you are, and whether another design moves the point.
- Five people find faults. They do not prove that there are none.
- Write down important decisions with context, decision, consequences (also bad ones), status, and the number at which one should look again.

## Lab 17. Fast, safe, and always there

You turn Ana's wishes into scenarios that a program can check against the logs of twelve services, and then decide between three designs. It takes about 110 minutes. Download [lab-17.zip](https://leorium.com/software-engineering/downloads/lab-17.zip) and run `sh run.sh`. 0 of 20 checks pass before you start.

1. **`measure.c`** (30 minutes): percentile, error budget, and the chance of a slow page. Each contains a mistake that sounds plausible.
2. **`scenarios.txt`** (45 minutes): your scenarios must accept the five services that are good for Ana and reject the seven others.
3. **`decision.md`** (35 minutes): choose one of three measured designs and write the record.

<details><summary>Hints</summary>

- Begin with the notes and mark each sentence that contains a number or a time. There are about seven scenarios in it.
- If a good service is rejected, you have demanded more than Ana. Look at what she said about the night, and about a few very slow answers.
- If a bad service is accepted, look at `when`. The month hides the evening.
- `100 - 99.9` is not exactly 0.1 in a computer. Print it with `%.17g`.

</details>

## Quiz 17

1. Calculate the average, the median, p90, and p99 of these twenty times: nineteen times 100 and once 2100.
2. A provider promises "99.9% availability, measured over a year". In March, the system was down for 8 hours in a row. Was the promise broken? What should the promise have said?
3. A request passes a gateway (99.99%), a program (99.9%), and a database (99.95%). What does the user get? Which part would you improve first?
4. "Our p99 is 800 milliseconds, measured on the server." Give two reasons why users see something worse.
5. A team wants p99.9 below 100 milliseconds for a page that 200 people a day open. What is wrong with this goal?
6. **Design.** For a program that measures the temperature in a freezer with vaccines, write one scenario each for reliability and for usability, with numbers and a reason for each number.
7. Version B is 5 milliseconds slower than version A for each booking and loses nothing in a power cut. The power fails once in three years, and about one booking is then lost. Which one do you take, and what would change your mind?
8. A page is put together from 30 answers. It should be quick in 95% of the cases. How often may each single answer be slow at most?
9. Find the mistake: "Each of our two servers works 99.9% of the time, so together we have 99.9999%."
10. Your colleague writes a decision record, and the consequences are "good performance, good security, easy to maintain". What do you ask?
11. **For an agent.** Let an agent write five scenarios for a program that you know well. Mark for each number where it comes from. How many come from something that you told it?
12. The error budget of a team is never used up, not even by half, for a whole year. Is this good?

<details><summary>Answers</summary>

1. The sum is 4000, so the average is 200. The median is 100. For p90 we need the 18th value: 100. For p99 we need 19.8, so the 20th: 2100. Only p99 notices anything.

2. A year has 8,760 hours, and 0.1% of them are 8.76. So the promise was kept, if the rest of the year had less than 46 minutes of failures. If a long failure hurts, it must be named: "never longer than 30 minutes at a time", or 99.9% for each month (43 minutes).

3. 0.9999 · 0.999 · 0.9995 ≈ 99.84%. The program loses most: 0.1 of about 0.16 percentage points. So start there, if it can be improved at a similar price.

4. For example: the way through the network is missing, requests that never arrived do not count, waiting in line before the measurement starts is missing, and one page may need several requests.

5. With 200 requests a day, p99.9 is the slowest one: 99.9% of 200 is 199.8, so the 200th value. It jumps with each accident. Measure over a longer time, or take p95.

6. For example, reliability: "The connection to the network is broken for up to three days. No measured value is lost, one for each minute, because a weekend with a holiday lasts so long." Usability: "It gets warmer than 8 degrees at night. The person on duty, who has never seen the program, knows in less than a minute which freezer it is, because the vaccine must be moved within the hour." The numbers must come from the rules for the vaccine and from the people on duty.

7. B. Nobody notices 5 milliseconds, and a lost confirmed booking costs trust and a quarrel at the door. It would change if bookings came so quickly that 5 milliseconds each were too many, or if a lost entry did not matter, as with a log of clicks.

8. (1 − p)³⁰ ≥ 0.95, so 1 − p ≥ 0.95^(1/30) ≈ 0.9983. Each may be slow in at most about 0.17% of the cases, if they are independent.

9. This holds only if they fail independently, and if the change from one to the other always works. The same faulty version, the same power, or the same wrong setting hits both. Chapter 27 has examples.

10. What was the price? Which other possibility was there, and what would it have been better at? And at which number would we decide differently?

11. There is no fixed answer. Usually most numbers come from nowhere. They look reasonable, and that is the danger.

12. Not necessarily. Perhaps the goal is lower than what the team delivers anyway, and users now rely on more than was promised. Perhaps the team is too careful, releases rarely, and spends money on reliability that nobody asked for. Or the measurement does not see the failures.

If you missed question 1, 4, 5, or 8, reread Section 17.2. For questions 2, 3, 9, and 12, reread Section 17.3, for question 7, Section 17.4, for questions 6 and 11, Section 17.1, and for question 10, Section 17.6.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| quality attribute | 品質屬性 | error budget | 錯誤預算 |
| scenario | 情境 | service level objective | 服務水準目標 |
| percentile | 百分位數 | trade-off | 取捨 |
| median | 中位數 | durability | 持久性 |
| availability | 可用性 | architecture decision record | 架構決策紀錄 |

## References

1. J. Eckhardt, A. Vogelsang, and D. Méndez Fernández, ["Are 'Non-functional' Requirements really Non-functional?"](https://arxiv.org/abs/1611.08868), ICSE 2016.
2. B. Boehm, J. Brown, and M. Lipow, "Quantitative Evaluation of Software Quality", ICSE 1976.
3. ISO/IEC 25010:2023, [summary by arc42](https://quality.arc42.org/standards/iso-25010), read in December 2026.
4. L. Bass, P. Clements, and R. Kazman, *Software Architecture in Practice*, Addison-Wesley, 2nd edition, 2003, Chapter 4 (4th edition 2021).
5. J. Dean and L. A. Barroso, ["The Tail at Scale"](https://www.barroso.org/publications/TheTailAtScale.pdf), *Communications of the ACM*, 2013.
6. M. Alvidrez, ["Embracing Risk"](https://sre.google/sre-book/embracing-risk/), in *Site Reliability Engineering*, O'Reilly, 2016.
7. Apple, manual page `fsync(2)` of macOS, read in December 2026 with `man fsync`.
8. R. Kazman, M. Klein, and P. Clements, ["ATAM: Method for Architecture Evaluation"](https://www.sei.cmu.edu/library/atam-method-for-architecture-evaluation/), CMU/SEI-2000-TR-004, 2000.
9. A. Rebello and others, ["Can Applications Recover from fsync Failures?"](https://www.usenix.org/system/files/atc20-rebello.pdf), USENIX ATC 2020.
10. J. Brutlag, ["Speed Matters"](https://research.google/blog/speed-matters/), Google, June 2009.
11. M. Nygard, ["Documenting Architecture Decisions"](https://www.cognitect.com/blog/2011/11/15/documenting-architecture-decisions), November 15, 2011.
12. G. Buchgeher and others, ["Using Architecture Decision Records in Open Source Projects: An MSR Study on GitHub"](https://doi.org/10.1109/access.2023.3287654), *IEEE Access*, 2023.
13. C. Jones and others, ["Service Level Objectives"](https://sre.google/sre-book/service-level-objectives/), in *Site Reliability Engineering*, O'Reilly, 2016.
