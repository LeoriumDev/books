# Chapter 31. Performance work

Saturday, October 16, 2027, 10:00. In three weeks the center has its open day, on November 6. Ana has already planned the hall, the stage, and the other places. Only the blue room and the green room are left, 24 half hours in each. The groups may book them from ten o'clock on, and some hundred people sit at home with a finger above the button, many of them on two devices at once.

At 10:01, both rooms are full. Now everybody presses again, for another time. The page says "taken, but free from 22:00", and it takes longer and longer to say it. Some phones get no answer at all. We have played these seconds again with the real program: 100 presses per second for 12 seconds, all for a time that is already taken. Half of the answers took more than 1.9 seconds, the slowest almost eight. Of 1,178 presses, 173 got nothing.

On Monday, four people know the reason. Tomas: "It is the drive. Saving is slow, we measured it in Chapter 17." Mina: "It is the login. It calculates a hash for each click." Noor: "One processor is not enough. We need a second computer." Lou, on the phone: "It is your internet."

All four are wrong. This is normal, and it is the reason for this chapter. By the end you should be able to:

- say how fast is fast enough, as a number that a test can check;
- predict from two numbers how long people wait in a line, and see when a measurement hides the waiting;
- find the place where the time goes, before you change anything;
- choose among five ways to make a program faster, and say what each one costs;
- prove that it is faster, with counted steps, repeated runs, and the old tests.

You need the profiler and Amdahl's law from Chapter 3, percentiles and Little's law from Chapter 28, and the goals from Chapter 27.

## 31.1 How fast is fast enough?

### Three limits

A program can always be made faster. So the first question is not "how?" but "when do we stop?"

For people who wait, there is an old answer. In 1968, Robert Miller collected what was known about waiting for a computer, and in 1993, Jakob Nielsen turned it into three limits that are still in use [1]:

- **0.1 seconds**: it feels as if *I* had done it. Nothing has to be shown in between.
- **1 second**: I notice the pause, but I keep my thought.
- **10 seconds**: I begin to do something else. The page has to show that it is still working.

<figure>
<img src="../figures/fig31-1.svg" width="680" alt="A scale from one millisecond to a hundred seconds with the limits 0.1, 1, and 10 seconds. A refused booking alone takes 14 milliseconds, in the rush 1.9 seconds.">
<figcaption><b>Figure 31.1</b> The three limits, on a scale that grows by ten with each step, and our page. One refused booking alone needs 14 ms, and nobody would notice. In the rush, the same work took 1.9 seconds.</figcaption>
</figure>

**Evidence: medium.** The limits agree with experiments on how people perceive and remember, and they have been useful for decades. But they are round numbers, and different tasks have different ones.

Look at the figure again. The program did the same work in both cases. So "how long does it take?" has no answer without "and how much else is going on?" We come back to this in Section 31.2.

### What a tenth of a second is worth

Is it worth paying for speed that people do not notice? Large websites have tested it with controlled experiments. The search engine Bing made its answers *slower* on purpose, by 100 ms for 10% of the users and by 250 ms for another 10%, for two weeks [2]. From the difference, the team calculated that each 100 ms of speed is worth 0.6% of the income. Google saw 0.2% to 0.6% fewer searches with 100 to 400 ms.

**Evidence: medium.** These are large random experiments, and two companies found effects of a similar size. But they are reports about their own business, and the authors themselves warn against carrying the numbers over to other websites. For a search engine, 0.6% is a fortune. For Ana's center, it is nothing. Nobody goes to another center because of 100 ms.

### A goal with three parts

So each program has its own limit, and somebody has to write it down. A useful goal says **what**, **under which load**, and **for how many of the cases**:

> If 100 presses per second arrive for 12 seconds, at least 99 of 100 are answered within 0.2 seconds, and none is lost.

"The page should be fast" cannot be tested. This can, by a program, before each release. And it says when to stop. If the goal is reached, the work is over, although one could go on for months.

There is a famous sentence about this, and it is usually quoted without its neighbors. In 1974, Donald Knuth wrote that we should forget about small gains in speed in about 97% of the cases, since "premature optimization is the root of all evil" [3]. The next sentence says that we should not miss the chances in the other 3%. And a little later comes the important part: programmers who guess where this 3% is are usually wrong, so they should measure first. **Evidence: opinion.** The percentages are not measured. But the order is the one of this chapter: first the goal, then the measurement, and only then the change.

### Check yourself

A colleague writes the goal: "On average, a search takes less than 200 ms." Name two things that are missing, and give a case in which the goal is reached and the users are angry.

<details><summary>Answers</summary>

The load is missing: how many searches at the same time, in how many data? And the average hides the slow ones (Chapter 28). If 95 of 100 searches take 50 ms and five take 2.5 seconds, the average is 172 ms. The goal is reached. A person who searches 20 times in a day meets a slow one on most days.
</details>

## 31.2 Waiting in line

### A small case

Why does 14 ms of work become 1.9 seconds? `slotd` serves one request after the other. Whoever comes while it is busy has to wait. Take a server that needs 10 ms for each request, and five requests that arrive at 0, 3, 6, 30, and 50 ms.

<figure>
<img src="../figures/fig31-2.svg" width="680" alt="Five requests of 10 milliseconds arrive at 0, 3, 6, 30 and 50. The second waits 7, the third 14 milliseconds, the others not at all.">
<figcaption><b>Figure 31.2</b> Five requests, each with 10 ms of work. The second waits 7 ms, and the third waits 14. In these 60 ms, the server is idle for 10, and still two of five had to wait.</figcaption>
</figure>

The answers take 10, 17, 24, 10, and 10 ms. Notice that the server had enough time for everybody. It worked 50 of 60 ms. People had to wait only because three of them came shortly after one another. If all came exactly 12 ms apart, nobody would ever wait. **Waiting comes from irregularity**, long before the server is full.

### The curve

How much waiting is it in general? The share of the time in which the server is busy is called its **utilization**, *ρ* (the Greek letter rho). It is the number of arrivals per second times the time for each one: with 60 requests per second and 12.5 ms each, *ρ* = 60 · 0.0125 = 0.75.

If people come by chance, without knowing of each other, and each request needs the same time *s*, then the average waiting time is

```math
W = s \cdot \frac{\rho}{2\,(1-\rho)}
```

You do not have to be able to derive it. Look at the lower part. At *ρ* = 0.5, it is 1, and one waits for half a request. At 0.9, it is 0.2, and one waits for four and a half. At 0.99, for almost 50. The closer the server gets to full, the more each additional request costs.

We tried it with the old `slotd`. On the day of this test, one booking that is refused took 12.5 ms: one patient client got 80 answers per second. (The 14 ms of Section 31.1 are from another day. Why the same work does not always take the same time is the subject of Section 31.5.) Then we let presses arrive by chance, 10 to 70 per second, three times for 12 seconds each:

<figure>
<img src="../figures/fig31-3.svg" width="680" alt="The average answer over the number of presses per second. It stays near 14 milliseconds until 40, is about 23 at 50, 31 at 60, 56 at 70, and shoots up before 80.">
<figcaption><b>Figure 31.3</b> The curve is the formula, the points are measured. Until 40 presses per second, almost nothing seems to happen. Between 60 and 70, the average nearly doubles, and the three runs no longer agree with each other.</figcaption>
</figure>

| presses per second | busy | average by the formula | measured, three runs |
|---|---|---|---|
| 10 | 12% | 13.4 ms | 14.5 to 14.6 ms |
| 30 | 38% | 16.2 ms | 16.3 to 17.3 ms |
| 50 | 62% | 22.9 ms | 22.7 to 25.0 ms |
| 60 | 75% | 31.2 ms | 29.8 to 40.5 ms |
| 70 | 88% | 56.2 ms | 46.8 to 73.8 ms |

This curve is the most important picture of the chapter. A service that is tested with a few users says nothing about a full one. "The processor is only 60% busy" sounds like a reserve of 40%, but with a third more people, it is 80% busy, and the waiting is 2.7 times as long. So plan the peak well below "full".

### More than full

On Saturday there were 100 presses per second. The server can do 80 at best, and in the crowd it managed about 67. Now there is no average any more. Each second, about 33 more people stand in line, until the line is full. Where is this line? Not in `slotd`. It takes one new connection, answers it, and takes the next, so its 60 places stay nearly empty. The others wait in front of the door, in the kernel, which keeps up to 128 connections for a program that has not taken them yet. After about four seconds, this line is full. Little's law says how long the last one waits: 128 people, 67 served per second, 128 / 67 = 1.9 seconds. This is the 1.9 seconds from the first page.

<figure>
<img src="../figures/fig31-4.svg" width="680" alt="100 presses per second arrive, 128 wait in the kernel, one is served, 67 answers per second leave. 33 per second find no place.">
<figcaption><b>Figure 31.4</b> The rush, after four seconds. The line is not where one would look for it. It stands in the kernel, and <code>slotd</code> has no idea that it exists.</figcaption>
</figure>

Whoever comes then finds no place. Most of the 173 lost presses were turned away at once by the kernel, in less than 0.2 seconds. Others knock again after a second, and then again later. That is where the eight seconds come from. Notice what is missing: `slotd` knows nothing about any of this. Its log shows only presses that it has answered.

In such a state, small differences have great effects. We played the 12 seconds five times. The median was between 1.0 and 2.5 seconds, and between 41 and 298 presses were lost, depending on what else the computer had to do. (The worst run had four profilers beside it.) Near the limit, a measurement is not a number but a range.

### Who waits for whom?

There is a trap here, and many tools for load tests have fallen into it. How does one write a program that "makes load"? The simplest way: ten threads, and each one sends a request, waits for the answer, and sends the next one. We did this with the old `slotd`. Half of the answers came within 118 ms, 99% within 150 ms. That looks harmless.

But ten people who wait politely can never be more than ten in the line. If the server gets slower, they send *less*. This is called a **closed** load. The opposite is an **open** load: people arrive because it is ten o'clock, and not because the previous person has got an answer. Saturday was something between the two. A person presses again after an answer, but also after *no* answer, and on a second device. Our replay is fully open and sends 100 per second, whatever happens. So it is rather too strict than too friendly. A study of 2006 compared both kinds with the same servers and the same load. The average answer in the open system could be longer by a factor of ten or more [4]. **Evidence: strong.** The difference follows from the theory, and it was shown with simulations and with real servers. Little's law gives the same: 10 people = 85 answers per second · 0.118 seconds.

The trap has a second side. Imagine a server that needs 1 ms, but stands still for one second, because it cleans up its memory. A test plans to send a request every 10 ms for ten seconds.

<figure>
<img src="../figures/fig31-5.svg" width="680" alt="Answer times of two clients around a standstill of one second. The patient one has one slow answer of 1,000 milliseconds. The one with a plan has 101 slow ones, from 1,001 milliseconds down.">
<figcaption><b>Figure 31.5</b> The same standstill, seen by two clients. The patient one sends a single request into the gap and then waits, so it reports one slow answer in 900. The other one keeps to its plan, or at least calculates from the planned moment, and sees 101 of 1,000 that took longer than 100 ms.</figcaption>
</figure>

The patient client says: 99% within 1 ms. The one with the plan says: 99% within 911 ms. The first one did not lie. It simply did not ask while it was waiting. The requests that were never sent are missing in its list, and they are exactly the slow ones. Gil Tene gave this mistake the name **coordinated omission** [5]. The remedy: write a plan of the moments first, send at these moments, and measure each answer from its *planned* moment.

So ask three questions about each load test that you read. Is the load open or closed? From when does the clock run? And which percentile is it?

### Check yourself

A shop answers in 20 ms if it is alone. Today, 25 requests per second arrive. The boss says: "For the sale we expect 45 per second. That is less than double, so the page will need at most 40 ms." Calculate the averages for both days. What happens with 55?

<details><summary>Answers</summary>

Today, *ρ* = 25 · 0.02 = 0.5. The average is 20 + 20 · 0.5 / (2 · 0.5) = 30 ms. For the sale, *ρ* = 0.9, and it is 20 + 20 · 0.9 / (2 · 0.1) = 110 ms, almost four times as much. With 55, *ρ* = 1.1, and there is no average. The line grows by 5 people each second, for as long as the sale lasts. After ten minutes, 3,000 people are waiting, and the last one waits for a minute.
</details>

## 31.3 Where does the time go?

### Which resource is full?

Now we know why there was a line. But why does one request need 12.5 ms? A program can be slow because it calculates, or because it waits: for the drive, the network, a lock, another program. Before one looks into the code, one looks at the machine.

Brendan Gregg has made a short method of it, called **USE** [6]: for each resource, look at the utilization, the saturation (is something waiting for it?), and the errors. This was Saturday:

| resource | busy | waiting for it | errors |
|---|---|---|---|
| processor | one of 16 all the time, the others hardly | up to 128 requests | none |
| drive | almost nothing: a refused booking saves nothing | nothing | none |
| network | almost nothing | nothing | none |
| line in the kernel | 128 of 128 | those who knock again | 173 presses without an answer |

This takes five minutes, and two of the four opinions are gone. The drive had nothing to do. And a second computer is a strange idea if 15 processors of the first one are idle. `slotd` is the one that cannot use them.

### Ask the program

What does this one processor do all the time? Chapter 3 has shown how to ask: stop the program again and again, and write down in which function it is. The profiler did it for ten seconds. In 6,027 samples `slotd` was busy. It was in `first_gap`, the function that looks for the next free time, in 5,737 of them. That is 95%. The hash for the session, Mina's suspect, was found in 14 samples.

<figure>
<img src="../figures/fig31-6.svg" width="680" alt="Shares of the time. A refused booking: 95 percent search, 5 percent everything else. A saved booking: 44 percent walk through the store, 19 percent fsync, 34 percent the rest of writing the file.">
<figcaption><b>Figure 31.6</b> Where <code>slotd</code> 1.8 spends its time, with a refused booking and with one that is saved. Above, nearly everything is the search. Below, Tomas is almost right: it is about saving. But the largest part is a calculation, not the drive.</figcaption>
</figure>

The second bar is a surprise. We measured in Chapter 17 that saving is slow, and that the drive is the reason. That was true with a few bookings. Now there are 4,319, and 44% of the time is spent in `store_after`, which only gives out "the next booking" for writing the file. Knowledge about performance has a date on it. It was measured with certain data, on a certain day.

Profiles have their own traps. They show where the time goes, not whether it is wasted. They show only what happens while one is looking, so the program has to do the *real* work, with real amounts of data. With the 20 bookings of our tests, `first_gap` would never have appeared. And a profile that looks only at the running processor does not see the waiting.

### Count, to understand why

The profiler says where. The reason is found by reading and counting (Section 3.5). This is how the old search works. It begins at the wanted time and goes through all bookings of the day. If one is in the way, it moves the start to the end of this booking. Then it begins *from the front*, since the new time could collide with one that it has already passed.

For the next booking of the day, it calls `store_next(day, id)`. And this function goes through *all* bookings, from the first one, until it finds one with a larger number and the right day.

So there are three loops inside each other. 24 times, the start moves. Each time, up to 192 bookings of the open day are visited. For each of them, more than 4,000 bookings are looked at. We added a counter: **10,165,975** looks for one single "taken". No single line is slow. Each of the two functions is short, correct, and clear. The slowness is *between* them, and that is why nobody saw it in a review.

It worked well for months. In the week after October 1, the bookings of the old calendar were imported, 4,127 of them. And the open day has 192 bookings, about twenty times as many as an ordinary day. The cost is a product of three factors, and all three grew.

### Check yourself

A program needs 10 seconds. The profile of the processor shows 1.5 seconds, evenly spread over many functions. A colleague wants to improve the largest of them. What do you say?

<details><summary>Answers</summary>

For 8.5 of 10 seconds, the program is not calculating at all. It waits, and this profile does not show for what. Even if all functions took no time, 8.5 seconds would remain. So look first at what it waits for: `strace` or a trace with times (Chapters 3 and 28), or a profiler that also counts the waiting.
</details>

## 31.4 Five ways

### Do less, once, together, later, elsewhere

If you know the place, there are not many ideas in the world. Nearly every one is one of these five:

<figure>
<img src="../figures/fig31-7.svg" width="680" alt="Five ways: do less, once, together, later, elsewhere, each with an example and its price.">
<figcaption><b>Figure 31.7</b> Five ways to spend less time, with an example from our program and the price. The first one is the only one that often makes the code simpler.</figcaption>
</figure>

**Do less.** Do not do work that is not needed. This is where the large factors are, since it changes how the cost *grows*.

**Do it once.** Keep a result and use it again. This is a **cache**. Its price is a question that never goes away: what if the original changes? A cache that forgets to forget shows a free room that was booked a minute ago.

**Do it together.** Ten things in one trip instead of ten trips. This is good for everything with a fixed price per trip, such as a drive or a network.

**Do it later.** Answer first, and do the rest afterwards. The price: "done" is no longer done. For a mail this is all right. For a booking it broke our promise in Chapter 27.

**Do it elsewhere.** Use a second processor, a second computer, or the phone of the user. The price: two that work at the same time have to agree (Chapter 19).

Small changes to single lines are missing in this list. They exist, and in the inner loop of a video player they decide everything. But compilers do most of them today. And a loop that is twice as fast does not help much if it runs ten million times for nothing.

### Two changes

The new `first_gap` does less. It goes through the bookings of the day once, and marks which half hours are busy. Then it goes through the 48 half hours once, and counts how long it has been free:

```c
int first_gap(const char *room, const char *day, int from, int length) {
    bool busy[HALVES] = {false}; int free = 0;
    for (const struct booking *b = store_next(day, 0); b; b = store_next(day, b->id))
        if (strcmp(b->room, room) == 0)
            for (int h = b->from / 30; h < b->to / 30; h++) busy[h] = true;
    for (int h = from / 30; h < HALVES; h++) {
        free = busy[h] ? 0 : free + 30;                 /* so long has the room been free when half hour h ends */
        if (free >= length) return h * 30 + 30 - length;
    }
    return -1;
}
```

It is not longer than before, and the difficult comment about why the old loop ends is gone. This works because the center books only in half hours, a rule since February 2027 (Chapter 1). With free times to the minute, there would be 1,440 fields, which would still be fine. With times to the microsecond, one would sort the bookings instead.

The second change is in the store. The numbers of the bookings only grow, so the list is sorted by them. To get to number 4,000, one does not need to look at the 3,999 before it:

```c
/* The first place with a number above this one, or count. The numbers grow, so each look halves the places that are left. */
static int above(int id) {
    int low = 0, high = count;          /* always true: all before low are at most id, all from high on are above it */
    while (low < high) { LOOK(); int middle = low + (high - low) / 2; if (all[middle].id <= id) low = middle + 1; else high = middle; }
    return low;
}
```

This is binary search, and you know from Section 5.3 how easily it is written wrong. The comment names what is always true in the loop, and the old tests of the store run over it.

Count again:

| looks at a booking | version 1.8 | new `first_gap` | with both (1.8.1) |
|---|---|---|---|
| one search on the open day | 10,165,975 | 815,039 | 6,462 |
| all bookings for saving, one after the other | 9,329,040 | 9,329,040 | 52,288 |

6,462 is still more than the 4,319 bookings. One could keep a list for each day and get to about 200. We do not do it. It would be one more thing that has to agree with everything else, and a refused booking now costs less than half a millisecond.

### The narrow place moves

The search now does 1,573 times fewer looks. Is the page 1,573 times faster? No. In processor time, a refused booking went from 13.7 to 0.38 ms. That is a factor of 36. What remains is the connection, the session, and the page, which nobody has made faster. A booking that is *saved* took 20.2 ms from the press to the answer, and now takes 10.0.

<figure>
<img src="../figures/fig31-8.svg" width="680" alt="One saved booking: 20.2 milliseconds before, 12.0 of them calculating. 10.0 after, 2.2 of them calculating. The drive and the rest take 8 both times.">
<figcaption><b>Figure 31.8</b> One booking that is saved. The calculation almost disappears, and what remains is the drive. Making the calculation faster still would bring nothing that anybody could measure.</figcaption>
</figure>

This is Amdahl's law from Chapter 3. The profile said that 44% of the time for saving was the walk through the store. Take away 44% completely, and the rest is 56%, so the best factor is 1 / 0.56 = 1.8. We measured 2.0. The two do not agree exactly, since a profile is a sample and the drive has better and worse minutes. But both say the same: about two, not a thousand.

And now Tomas is right. The narrow place is the drive. If we ever need more than 100 savings per second, the next step would be to do it *together*: collect all bookings that arrive while the drive is working, save them with one single trip, and only then answer all of them. Databases call this **group commit**. The first one of the group waits a little longer, and in exchange, one trip serves twenty. We do not build it. On the open day, 48 bookings are saved. Everything else is refused.

### What we leave slow

When `slotd` starts, it compares each booking with each other one, to be sure that the file is sound. With 4,319 bookings, these are more than nine million comparisons, and they take about 60 ms. The command `slot` does it each time, too. It grows with the square, exactly like the mistake that we have just repaired. Should we repair it, too?

Nobody notices 60 ms here. And there is a limit that comes first: the store has room for 10,000 bookings, and then it says that there are too many. Shortly before, the comparison would take (10,000 / 4,319)<sup>2</sup> = 5.4 times as long, a third of a second. So both get a line in the list of known limits, with a number at which somebody should look again: 8,000 bookings. This is Knuth's 97%, and it is a decision, not something forgotten.

### Check yourself

The page of a day is asked for 1,000 times, and in this time 5 bookings are made. Somebody wants to keep the finished page in memory. What is the gain? Name two ways to make sure that nobody sees an old page, and the price of each.

<details><summary>Answers</summary>

At best, the page is built 6 times instead of 1,000 times. Whether this matters depends on what building costs. If it is one millisecond, we save one second per 1,000 requests, and probably nobody needs that.

First way: throw the page away at each change. This is exact, but each place that changes something must do it, also the ones that are written next year. Second way: keep it for five seconds only. This is simple, but for up to five seconds the page is wrong. And notice that the page is not the same for everybody. A group sees names, a stranger does not. If both get the same stored page, the cache has opened a hole in the access control of Chapter 30.
</details>

## 31.5 Prove it

### The same morning again

A change for speed makes two statements: it is *faster*, and it still does *the same*. Both have to be proven.

First, the goal. We play the same 12 seconds, with the same plan of moments:

<figure>
<img src="../figures/fig31-9.svg" width="680" alt="The rush: with version 1.8 the answers take longer and longer, up to almost eight seconds. With 1.8.1 all lie at the bottom.">
<figcaption><b>Figure 31.9</b> Every point is a press on the open day, with 100 per second. With version 1.8, the line grows until all places are taken after a few seconds. With 1.8.1, all 1,178 points lie at the bottom.</figcaption>
</figure>

With 1.8.1, half of the presses are answered within 2.1 ms, 99% within 6.1 ms, and the slowest took 18 ms. None is lost. The goal was 200 ms, so we stop here. We also tried 400 per second, and it was the same picture. The utilization went from "more than full" to about 4%, and with it the line disappeared. This is why the waiting shrank much more than the work.

Second, the same answers. This is where the work of earlier chapters pays off. The properties of `first_gap` in Chapter 8 do not say *how* it searches. They say that the answer is free, that nothing earlier is free, and that `-1` means that there is nothing. They ran over the new version without a change, with thousands of random days. Without such tests, it would be better not to touch a function that works, because a fast wrong answer is worth less than a slow right one.

### Measuring is an experiment

Here the difference was so large that no one can doubt it. Usually it is 5%, and then measuring becomes difficult. We took one program and gave it two names, A and B. Then we ran them in turn, 60 times each. Both *are* the same program.

<figure>
<img src="../figures/fig31-10.svg" width="680" alt="Sixty comparisons of a program with itself. The points lie between minus 3 and plus 5 percent, with the middle at zero.">
<figcaption><b>Figure 31.10</b> The same program against itself. Each point compares one run of B with the run of A just before it. In 24 of 60 pairs, one seems to be more than 2% faster. The two medians, 53.4 and 53.5 ms, say the truth: there is no difference.</figcaption>
</figure>

If you run each version once, you will "find" something between 3% faster and 5% slower here, and this was a calm morning. So:

- **Repeat**, at least ten times, more if the points are far apart.
- **Take turns**: A, B, A, B. If you first run all A and then all B, the computer may have become warm in between, or another program may have started.
- **Compare the medians, and ask chance.** Two clouds can overlap widely and still be different. So mix both lists, deal them out again at random a thousand times, and look how often chance alone gives such a large difference. If it often does, say "no difference that we could measure". You will write this judge in the lab.
- **Run A against A once.** What you find there is your noise. Do not believe any gain that is smaller.

And even this is not enough. In 2009, Todd Mytkowicz and others examined whether the option `-O3` of a compiler is worth it [7]. They changed two things that should not matter at all: the order in which the parts are linked, and the size of the environment variables. Both move the program a little in memory. That alone could turn "faster" into "slower". It happened on all three processors they tried, one of them a simulated one, and with both compilers. And in 133 papers of important conferences, none with measurements dealt with the problem well enough. **Evidence: strong.** It is an experiment that others can repeat, and it needs only one counterexample. How large the effect is on today's processors is a different question. For you, it means: a difference of 1 or 2% between two *builds* can come from nothing. Only a change of the arrangement, in several variants, shows whether it is real.

### Count instead of measuring

How do we keep somebody from making the search slow again next year? A test that says "less than 5 ms" fails on a slow computer and passes on a fast one with a bad program. It is one of the flaky tests of Chapter 7.

But the *number of looks* is the same on every computer and on every day. So the store has a counter that exists only in tests, and there is a new test with the open day in it:

```text
one search for a free time: 6462 of 4319 bookings looked at
all bookings, one after the other: 52288 looks for 4319 bookings
```

It demands fewer than four looks per booking for a search. The limit is loose on purpose. It should not complain about a small detour, but about a loop inside a loop. With version 1.8 it would have failed at 2,354 looks per booking.

<figure>
<img src="../figures/fig31-11.svg" width="680" alt="Looks per booking: version 1.8.1 1.5, limit of the test 4, version 1.8 2,354.">
<figcaption><b>Figure 31.11</b> Looks per booking for one search, on a scale that grows by ten with each step. The limit has room on both sides, so the test neither complains about small things nor misses a loop inside a loop.</figcaption>
</figure>

Large companies count in another way, too. Meta described in 2024 how it watches about 800,000 curves from running services for small steps upwards. It finds regressions down to 0.005% [8]. Not single runs make this possible, but samples from very many computers. **Evidence: medium.** It is a company's report about its own system, reviewed by researchers. The hard part, by their own account, is not finding steps but throwing away false alarms: a simple method would have been wrong in 99.7% of the cases.

### Check yourself

An agent reports: "I have improved the function. Before: 1.31 s, after: 1.24 s, 5% faster." What do you ask?

<details><summary>Answers</summary>

How often did it run, and in which order? How far apart are the runs of one version? What does the same version give against itself? With which data, and are they like the real ones? Does the function matter at all, that is, what is its share of the time that somebody waits for? And do the tests check that the answers are still the same?
</details>

## 31.6 On an ordinary day

### The slowest of a hundred

Until now, one computer gave the answer. In a large service, a page is put together from the answers of many. Then the rare slow answer is no longer rare. Suppose each computer is fast in 99 of 100 cases and needs a full second in one. A page that asks only one of them is slow in 1% of the cases. A page that asks 100 of them and has to wait for *all* is fast only if all 100 are: 0.99<sup>100</sup> = 0.37.

<figure>
<img src="../figures/fig31-12.svg" width="680" alt="The share of slow pages over the number of parts: 1 percent with one, 10 with ten, 39 with fifty, 63 with a hundred.">
<figcaption><b>Figure 31.12</b> The share of slow pages, if each part is slow in 1 of 100 cases. With 100 parts, the slow case is the normal one.</figcaption>
</figure>

Jeffrey Dean and Luiz André Barroso of Google described this in 2013 under the title "The tail at scale" [9]. They do not try to remove every reason for a slow answer, since there are too many. They work around it. If an answer has not arrived after the usual time, send the same question to a second computer, and take whichever answer comes first. In one of their tests, a page needed 1,000 values. The time within which 99.9% of the pages were ready fell from 1,800 to 74 ms, and there were only 2% more questions. **Evidence: medium.** The numbers come from one test in one company, but the arithmetic holds everywhere. Notice the two conditions. It must be harmless to ask twice (Chapter 27). And the slowness must come from chance. If all computers are too full, twice as many questions make it worse.

This is also what Noor's second computer would have been good for: not for the search, which was simply wasteful, but if the honest work ever becomes too much for one. First do less, then buy more. For a small center, it is the difference between two changed functions and a machine that someone has to look after for years. In a large company with thousands of computers, the calculation can be the other way around for a single one. An hour of work costs more than a computer. But 5% of 10,000 computers are 500.

### Can an agent do it?

Collections of real tasks have asked this since 2025. In one with 102 tasks, the leading agents succeeded in fewer than 5% [10]. In a larger one with 498 tasks, they reached on average less than a quarter of the speedup of the human experts [11]. Both reports name the same weakness: the agents often did not find the right place. They improved what was near.

Then came two surprises. In July 2026, others ran the *human* solutions again, on four kinds of rented computers. By the rules of the collections themselves, only 39 of the 102 counted as valid on all of them, 411 of the 498, and in a third collection 11 of 140 [12]. And they looked only at the 450 tasks that remained of the first two. For 85% of these, at least one of ten submitted agents was as fast as the human or faster. So a single try rarely reaches the expert, but the best of ten often does. **Evidence: medium.** The tasks are real and the numbers are public. But the agents change every month, and part of what was measured was noise, exactly as in Section 31.5.

<figure>
<img src="../figures/fig31-13.svg" width="680" alt="Solutions of experts that were valid in every replay: 39 of 102 in the first collection, 411 of 498 in the second, 11 of 140 in the third.">
<figcaption><b>Figure 31.13</b> Solutions by human experts, run again on four kinds of computers. Only the colored part counted as faster everywhere. Whoever compares agents on the rest compares the weather, too.</figcaption>
</figure>

### What a machine may do here

- **Give the goal and the measurement.** A script that plays the load and prints one number is the best task description that you can write.
- **Let it measure first**, and ask for the profile before you allow a change. If the change is not in the place where the time goes, stop.
- **Let it try many ideas.** Here a machine is stronger than you, as long as the measurement decides.
- **Look at what got lost.** A machine that is rewarded for speed likes to remove checks, or to keep results that can become old.
- Not to a machine: how fast is fast enough, and which promise may be weakened for it.

### Limits

Our load came from one computer to itself, without a network, without the program in front, and with phones that all did the same. Real people also give up, get angry, and press five times. The formula of Section 31.2 holds for one server, for arrivals by chance, and for requests of the same size. If the requests differ much in size, the waiting is longer. If people come in a crowd, as they do at ten o'clock, also.

This chapter is about waiting and calculating. Memory, energy, and money can be the narrow place as well. How a processor and its caches work inside, and why the same number of steps can take ten times as long, is a book of its own.

On Monday evening, Tomas installs version 1.8.1. Ana asks what she should tell the groups. "That it was one function," says Tomas. "Which I wrote, and which was correct." In the same week, Noor finds a library for calendars with repeated events. It would save some days of work. Nobody in the team has ever met the person who writes it.

## Summary

- A goal for speed names the action, the load, and the share of cases. It also says when to stop.
- Waiting comes from irregularity and grows with *ρ* / (1 − *ρ*). A server that is 90% busy makes people wait for a multiple of the work. Above 100%, the line grows without end.
- A client that waits politely hides the waiting. Plan the moments, and measure from the planned moment.
- First see which resource is full, then in which function the time goes, then count why. Guesses are usually wrong, also those of experienced people.
- Five ways: do less, once, together, later, elsewhere. Only the first one often makes the program simpler.
- Every repair moves the narrow place. Amdahl's law says beforehand how much can be won.
- Compare versions in turns and many times, and compare one with itself. Put the number of steps into a test, not the seconds.

## Lab 31. The monthly report

Once a month, `report` reads the log of the doors and prints how long each group was in the building. With the log of a small center it needs a moment. The town now wants it for all its buildings. It takes about 180 minutes. Download [lab-31.zip](https://leorium.com/software-engineering/downloads/lab-31.zip) and run `sh run.sh`. 3 of 12 checks pass before you start.

1. **Look** (20 minutes): `sh profile.sh` runs the program and shows where the time goes, with a small profiler of 30 lines that you can read in `where.h`. Write down your guess *before* you look.
2. **Make it faster** (75 minutes): change `report.c` until 400,000 lines take less than about a second, and four times as many lines take about four times as long. The output must stay exactly the same, also for strange input. After each change, look again.
3. **Measure** (60 minutes): complete the three functions in `measure.py`: the answer times of a line in front of a server, the percentile, and a judge that says "faster", "slower", or "cannot say" for two lists of measurements.
4. **Calculate** (25 minutes): answer the six questions in `answers.txt`.

<details><summary>Hints</summary>

- The place that looks worst is not the one that costs most. There is one function in the program that is ugly and harmless.
- What does `strcat` have to do before it can add something?
- There are at most 50,000 groups, but they are not known in advance. `qsort` and `bsearch` are in the C library, and so is everything for a small hash table.
- Two lines with the same time must stay in the old order. `qsort` does not promise this. What can you compare in addition?
- For the judge: mix both lists, deal them out again at random a thousand times, and see how often chance alone gives such a large difference of the medians.

</details>

## Quiz 31

1. A server needs 5 ms per request. How many per second can it answer at most, and at which number of random arrivals is the average answer twice as long as for one alone?
2. A test with 50 threads, which wait for their answers, reports 500 answers per second. Without looking: what was the average answer time?
3. **Find the flaw.** "Our load test shows 99% within 30 ms. Only every ten minutes, when the backup runs, the tool shows one single outlier of 8 seconds. This does not matter."
4. A profile shows: 60% in `parse`, 25% in `save`, 15% in the rest. You can make `parse` three times as fast in a week, or `save` ten times as fast in two days. Which one first, and what do you get with both?
5. A page asks 20 services and needs all answers. Each is slow in 1 of 200 cases. In how many cases is the page slow? How good would each service have to be, if at most 1% of the pages may be slow?
6. **Compare.** To speed up the page with the bookings of a day, there are two designs: (a) a cache of finished pages for ten seconds, (b) a list of bookings for each day in the store. Give the price of each. When do you take which one?
7. A function is called in a loop over all users, and in each call it loops over all users. With 100 users the test takes 2 ms. How long with 10,000 users? Which test would have warned you, and what would it count?
8. **Break-even.** An improvement costs 40 hours of work at 60 euros. It saves 10% of the computers of a service that runs on 30 machines at 200 euros a month each. After how many months has it paid off? What have you left out?
9. You compare two builds, ten runs each. Medians: 812 and 798 ms. The runs of the first one lie between 790 and 850 ms, those of the second between 785 and 840. What do you write in the pull request?
10. Little's law: in a shop there are 12 people on average, and each stays for 6 minutes. How many come per hour? A second desk halves the time for paying, but the number of people in the shop hardly falls. What do you suspect?
11. **Defend or refute.** "Knuth said that premature optimization is the root of all evil. So we choose the data structure later."
12. After a repair, a service is twice as fast. A week later its processors are as busy as before. Give two explanations and a way to tell them apart.

<details><summary>Answers</summary>

1. At most 1 / 0.005 = 200 per second. The answer takes 10 ms if the waiting is 5 ms: *ρ* / (2 (1 − *ρ*)) = 1, so *ρ* = 2/3, and this is 133 per second.

2. Little's law: 50 = 500 · *W*, so *W* = 0.1 seconds. (If the threads pause between requests, it is less.)

3. It is a closed test. The threads were waiting during the 8 seconds and sent nothing. In the real service, people keep arriving during this time, and all of them wait. If the 8 seconds come every 600, about 1.3% of all requests are affected, so the 99th percentile is at least 2 seconds and not 30 ms.

4. `parse`: 1 / (0.4 + 0.2) = 1.67. `save`: 1 / (0.75 + 0.025) = 1.29. Per day of work, `save` is better at first: 22% less time in two days, against 40% less in five. Both together: 0.2 + 0.025 + 0.15 = 0.375, a factor of 2.67. If both will be done anyway, begin with `save`, because its gain arrives earlier.

5. 1 − 0.995<sup>20</sup> = 9.5%. For 1%, each may be slow in at most 1 − 0.99<sup>1/20</sup> = 0.05% of the cases, 1 in 2,000.

6. (a) is simple, and it helps with everything that goes into the page, but for up to ten seconds it is wrong, and it must not mix what different people may see. (b) is always right, but it must be changed with every booking and canceling, so the store has two things that have to agree. If a wrong page does harm, as with free rooms, take (b), or (a) with throwing away at each change. If building the page is expensive for other reasons, and a little age is all right, take (a).

7. 100 times as many users are 10,000 times as many steps: 20 seconds. A test with 10 and 100 users that counts the steps, and demands that the number grows about tenfold and not a hundredfold.

8. The work costs 2,400 euros. It saves 3 machines, 600 euros a month. So after 4 months. Left out: the code may be harder to maintain, the work could have been used for something else, and the machines must really be switched off. On the other side, a growing service saves more each year.

9. "No difference that we could measure": the medians differ by 1.7%, and the ranges cover each other almost completely. If 2% matters, measure more often, in turns, and with several builds.

10. *λ* = *L* / *W* = 12 / 6 = 2 per minute, 120 per hour. If the paying takes half the time and the number hardly falls, the people spend most of their time elsewhere, for example with searching. The desk was not the narrow place.

11. Refute, for the most part. The sentence is about small gains in unimportant places. A data structure that is used everywhere is hard to change later (Chapter 17), and it decides how the cost grows. It is worth thinking for ten minutes about the expected number of items. But for a list of 20 items, any structure will do.

12. More work: the service is asked more often, perhaps *because* it is faster. Or something else has become slow, for example through a change in the same week. The number of requests per second tells them apart, together with the processor time per request.

If you missed question 1, 2, 3, or 10, reread Section 31.2. For 4 or 5, reread 31.4 and 31.6. For 6, 7, 8, or 11, reread 31.1 and 31.4, and for 9 or 12, 31.3 and 31.5.
</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| utilization | 使用率 | saturation | 飽和 |
| queue | 佇列、排隊 | response time | 回應時間 |
| open and closed load | 開放式與封閉式負載 | coordinated omission | 協同遺漏 |
| bottleneck (narrow place) | 瓶頸 | cache | 快取 |
| group commit | 群組提交 | benchmark | 基準測試 |
| measurement bias | 測量偏差 | tail latency | 尾端延遲 |

## References

1. J. Nielsen, ["Response times: the 3 important limits"](https://www.nngroup.com/articles/response-times-3-important-limits/), 1993, read December 25, 2026.
2. R. Kohavi and others, ["Seven rules of thumb for web site experimenters"](https://www.exp-platform.com/Documents/2014%20experimentersRulesOfThumb.pdf), KDD 2014.
3. D. E. Knuth, ["Structured programming with go to statements"](https://dl.acm.org/doi/10.1145/356635.356640), *Computing Surveys* 6(4), 1974.
4. B. Schroeder, A. Wierman, and M. Harchol-Balter, ["Open versus closed: a cautionary tale"](https://www.usenix.org/legacy/event/nsdi06/tech/full_papers/schroeder/schroeder.pdf), NSDI 2006.
5. I. Prisyazhnyy, ["On coordinated omission"](https://www.scylladb.com/2021/04/22/on-coordinated-omission/), ScyllaDB, April 22, 2021.
6. B. Gregg, ["The USE method"](https://www.brendangregg.com/usemethod.html), read December 25, 2026.
7. T. Mytkowicz and others, ["Producing wrong data without doing anything obviously wrong!"](https://dl.acm.org/doi/10.1145/1508244.1508275), ASPLOS 2009.
8. D. Y. Yoon and others, ["FBDetect: catching tiny performance regressions at hyperscale through in-production monitoring"](https://tangchq74.github.io/FBDetect-SOSP24.pdf), SOSP 2024.
9. J. Dean and L. A. Barroso, ["The tail at scale"](https://research.google/pubs/the-tail-at-scale/), *Communications of the ACM* 56(2), 2013.
10. M. Shetty and others, ["GSO: challenging software optimization tasks for evaluating SWE-agents"](https://arxiv.org/abs/2505.23671), version of October 24, 2025.
11. J. Ma and others, ["SWE-fficiency: can language models optimize real-world repositories on real workloads?"](https://arxiv.org/abs/2511.06090), ICML 2026.
12. Z. Chen and others, ["Are performance-optimization benchmarks reliably measuring coding agents?"](https://arxiv.org/abs/2607.01211), version of July 16, 2026.
