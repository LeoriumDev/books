# Chapter 28. Observability and incidents

Forty thousand lines, and this is what they look like:

```text
200 GET /
200 GET /
409 POST /book
200 GET /
```

Tomas had written this line in July: the status, the method, and the path of each request. It was enough on his own desk, where he saw a line appear when he pressed a button. Now it is Tuesday, and the question is what happened on *Sunday evening*. None of the lines has a time. All of them say 200 or 409, so for `slotd` everything was fine. Two groups say that it was not.

"I can tell you nothing," Tomas has to say to Ana. This is the worst part of it. A fault that one sees can be repaired. Here we do not even know whether the fault was in our program, in the program in front of it, in the network of the building, or on two phones.

Chapter 27 made the service come back by itself. But whoever comes back by himself also hides what happened. A service in use needs a second ability: it must let us see from outside what is going on inside, also afterward, and also for questions that nobody had thought of. This ability is called **observability**. And when it does go wrong, people have to work together under pressure, and learn from it later. Both are the subject of this chapter.

By the end you should be able to:

- write logs, metrics, and traces that answer questions, and say which of the three answers which question;
- read averages and percentiles without being misled;
- decide when a program may wake a person, and calculate the rule;
- lead a small incident: first make it better, then understand it;
- write a report from which others can learn, without looking for somebody to blame.

You need the ideas of availability and of an error budget (Section 27.1), the way of searching from Chapter 9, and the picture of a line of waiting requests from Section 27.4.

## 28.1 What a program tells about itself

### A line that can be asked

Noor takes the task. "What should have been in the file, so that we could answer Ana?" They write down questions, not solutions:

- When was it, and how long did it last?
- Which requests got no good answer, and how many were there?
- Was `slotd` slow, or did the requests never arrive?
- What was different from an hour before?

A file into which a program writes one line for each event is a **log**. For these questions, a line needs more than it had. This is what `slotd` 1.6 writes:

```text
2027-09-26T18:32:14.302+0200 answer id=4b1-2207 status=200 method=GET path=/ waited=0.003 took=0.0002 open=51
2027-09-26T18:32:14.655+0200 left why=silent bytes=0 after=10.1
```

The first word is the **time**, with the zone. In Chapter 38 you will see how much trouble an hour without a zone makes. Then comes *what* happened, always as the same word. Everything else stands there as `name=value`. This form is called a **structured log**. A person can read it, and a program can count in it without guessing. "Booking of Lou for blue took a bit long today" can be read, too, but nobody can sort by it.

<figure>
<img src="../figures/fig28-1.svg" width="680" alt="A log line in parts: time, event, number of the request, result, waited, took, open, each with the question it answers.">
<figcaption><b>Figure 28.1</b> The parts of a line. Each one answers a question that somebody asks on the evening of a failure.</figcaption>
</figure>

The function behind it is short. It takes the time once, in one place, so nobody can forget it:

```c
void watch_line(const char *what, const char *details, ...) {
    char text[600], day[30], zone[8]; struct timeval now; struct tm t; va_list list;
    gettimeofday(&now, NULL); localtime_r(&now.tv_sec, &t);
    strftime(day, sizeof day, "%Y-%m-%dT%H:%M:%S", &t); strftime(zone, sizeof zone, "%z", &t);
    int n = snprintf(text, sizeof text, "%s.%03d%s %s ", day, (int)(now.tv_usec / 1000), zone, what);
    va_start(list, details); vsnprintf(text + n, sizeof text - (size_t)n, details, list); va_end(list);
    fprintf(stderr, "%s\n", text);
}
```

Look at `waited` and `took`. The first is the time from the start of the connection until the request was complete. The second is the time that `slotd` itself needed. If our drive is slow, `took` grows for this request. If `waited` grows, there are two possible reasons: the phone is slow, or `slotd` was busy with somebody else, since it serves one request after the other. The `took` of the neighboring lines says which of the two it was. Someone who only writes one time for both has nothing to compare.

And look at what is missing. There is no name of a group, no key, and nothing from the forms. Only the path is written by strangers, and it can contain anything. So `slotd` replaces each space in it, since otherwise somebody could ask for a page called `/x status=200` and forge a detail in our log. Logs are copied, kept for months, sent to other firms, and read by more people than the bookings themselves. The comment in `watch.h` says so to everybody who adds a line. We come back to this in Chapters 29 and 35.

### A number for each request

One wish passes through several programs: the phone, the program in front, and `slotd`. Each has its own log. Which lines belong together? The time does not help when thirty requests arrive in the same second.

So the first program that sees a request gives it a number, and everybody passes it on. `slotd` reads it from the line `X-Request-Id` of the request, writes it into its log as `id`, and makes up one if there is none. If something goes wrong, the page for the user shows it, too: "Something went wrong. Number of this request: 4b1-2207." If Ana reads this number out on the telephone, Noor finds the one line among 40,000.

### Three kinds of data

A log keeps each event. This is precise, but it has a price. Eight displays that ask once per second make 691,200 requests per day. At 120 bytes for a line, this is 83 MB per day, for a service that hardly anybody uses at night. So a log needs a largest size, and the oldest part must go. One of the incidents in the lab is what happens if somebody forgets it.

If we only want to know *how many* and *how fast*, we do not need each event. A number that is measured again and again is a **metric**. `slotd` counts in memory, and whoever asks for the page `/metrics` gets the present state:

```text
slotd_answers_total{status="2xx"} 13873
slotd_answers_total{status="5xx"} 0
slotd_refused_total 0
slotd_open_connections 51
slotd_answer_seconds_bucket{le="0.001"} 13106
slotd_answer_seconds_bucket{le="0.003"} 13790
```

Another program fetches this page every few seconds and keeps the numbers with the time. The counters only grow. That is on purpose: if the collecting program misses one page, nothing is lost, because the difference between two later pages still contains everything. Only a new start sets them back to zero, and the collecting program must notice that a number has become smaller. A counter "requests in the last second" would have a hole there.

<figure>
<img src="../figures/fig28-2.svg" width="680" alt="Three kinds of data: a log has a line for each event, a metric is one number at each time, and a trace shows the parts of one request.">
<figcaption><b>Figure 28.2</b> The three kinds of data. A log can answer a question about one event, a metric shows how things change, and a trace shows in which part of one request the time went.</figcaption>
</figure>

Metrics are small, and they stay small when there are more requests. But they do not stay small when there are more *labels*. A label is the part in braces, such as `status="2xx"`. Each combination of labels is a number of its own. With 5 kinds of status, 8 limits for the time, and 3 paths, there are 120 numbers. If somebody adds a label for the group, and there are 400 groups, it becomes 48,000. So a label may only have few different values. The question "what happened to *this* group?" belongs to the log.

### One slow answer among ten

How fast is `slotd`? Here are ten answers, in milliseconds:

```text
1.4  1.5  1.5  1.6  1.6  1.7  1.7  1.8  2.0  290
```

The average is 30.5. Not a single request took anything like 30 milliseconds. Nine were 15 to 20 times faster, and one was almost ten times slower. The average describes nobody.

Better are **percentiles**. Sort the times. The *50th percentile*, or median, is the value that half of the requests do not exceed: 1.6. It says what is usual. The *99th percentile*, short **p99**, is the value that 99 of 100 do not exceed. It says how bad it gets for the unlucky ones.

<figure>
<img src="../figures/fig28-3.svg" width="680" alt="Ten answers on an axis where each step means ten times as much: nine lie between 1.4 and 2 milliseconds, one at 290. The average of 30.5 lies alone in the middle.">
<figcaption><b>Figure 28.3</b> The ten answers on an axis where each step means ten times as much. The average lies at a place where there was no answer at all.</figcaption>
</figure>

One in a hundred sounds rare. But think of a page that needs 100 answers before it is complete, as large pages do. If the slow ones are spread by chance, the probability that all of them are among the fast 99% is 0.99<sup>100</sup> = 37%. So 63% of the visitors wait for at least one of the slow ones. Whoever builds a large page out of many small answers must care for the slowest of them.

Percentiles have a trap of their own: they cannot be averaged. If one server has a p99 of 10 ms and another one of 500 ms, the common p99 is not 255 ms. It depends on how many requests each one had. For this reason, `slotd` does not write out a percentile. It counts how many answers took at most 1, 3, 10, 30, … milliseconds. Such counts can be added, for all servers and for any hour, and the percentile is calculated in the end. The price is that one only knows between which two limits it lies.

### Where the time went

Now an example for the third kind. One booking took 312 milliseconds, as the phone has measured it. Which program was to blame? Because all of them have written down the number of the request and the beginning and end of their work, the parts can be put together:

<figure>
<img src="../figures/fig28-4.svg" width="680" alt="One booking of 312 milliseconds as a trace: the front program waits for slotd for 298, slotd waits 6 for the rest of the request, decides in less than 1, and saves for 287.">
<figcaption><b>Figure 28.4</b> A trace: one request, and all its parts, on one axis. The program in front takes long only because it waits. Almost all of the time goes into the last bar, saving to the drive.</figcaption>
</figure>

This is a **trace**, and each bar is a **span**. Every span knows its number, the number of the request, and the span that has started it. With three programs, one can do this by hand from the logs. Google had the same problem with a search in which hundreds of computers take part, and described its system *Dapper* in 2010 [1]. Two decisions made it usable. First, the number is passed on by the common libraries, so that the teams do not have to change their programs. Second, Dapper did not keep every request. The first version kept one of 1,024.

That sounds careless. But whoever wants to know why requests are slow *in general* sees it in one of a thousand as well, if there are millions. In a test with the search, keeping everything made the answers 16.3% slower, and with one of 1,024 the difference could not be told apart from chance. **Evidence: weak.** It is one company's report about its own system. The price is clear, though: a single unusual request is probably not among those that were kept.

Since 2019, a common project called OpenTelemetry has defined how programs write down logs, metrics, and traces, and how the number is passed on [2]. So a team can use one library in its programs and still choose later where the data go. For `slotd` with its two neighbors, a number in the log is enough.

### Does it help?

Ding Yuan and others took 198 failures of five large systems for data, such as Cassandra and HBase, and looked at what the logs had to say [3]. In 76% of the cases, there was a clear error message. In 84%, all events that had led to the failure were in the log. **Evidence: medium.** The cases were drawn by chance and examined one by one, but all five systems are of the same kind. In an earlier study of the same authors with programs that run on one computer, such as a web server and a database, only 43% of the failures had a clear message. `slotd` is nearer to those.

The same study shows why it is still hard. In 77% of the cases, *one* event was not enough. Two or three harmless things had to come together, in the right order. No line says "this is the cause". Remember this for Sunday evening.

### Check yourself

A colleague proposes two changes. (a) `slotd_answers_total` gets a label with the number of the request, "so that we can find everything". (b) The log line for a failed booking contains the whole request, "so that we can repeat it". What do you say?

<details><summary>Answers</summary>

(a) The number is different for each request, so each request becomes a metric of its own with the value 1. After a day, there are half a million of them. The number belongs into the log.

(b) The request contains the name of the group and, later, the cookie of a login. Both would be kept for months, where many can read them. Write the number, the path, the status, and the *kind* of the mistake. If you really need the contents, keep them separately, for a short time, and with few people who may read them.
</details>

## 28.2 The second Sunday

### It happens again

Version 1.6 is installed on Wednesday. On Sunday, September 26, Noor sits at home with a cup of tea. At 18:52, Ana calls. "It is back. Every second person here gets an error."

This time there is something to look at. We have played the evening again with the real program, so that you can see all of it in one minute. Two phones ask once per second. In addition, there are the *displays*. The center has hung up eight small screens at the doors of its rooms and offices, on Friday the 17th. Each shows what is going on today, and it loads the page once per second. A display goes dark if nobody walks past it. On most evenings, five are awake at the same time.

<figure>
<img src="../figures/fig28-5.svg" width="680" alt="Open connections of slotd 1.6: with five displays the number stays at 50, with eight it reaches the limit of 60. From then on, requests of phones fail.">
<figcaption><b>Figure 28.5</b> The evening in one minute. With five displays, about 50 connections are open. With eight, the number climbs to 60, and there it stops. The line has many gaps: often, the page with the counters could not be fetched, either.</figcaption>
</figure>

From second 30 on, 27 of the 60 requests of the phones failed. Who gets the next free place is a matter of luck. We have played this minute six times. In five of them, between 16 and 55 requests of the phones failed. In the sixth, 153 connections were refused, and by chance all of them belonged to the displays. That was an evening on which nobody would have called. And the log has a new kind of line:

```text
2027-09-26T18:40:31.383+0200 refused count=1 open=60
```

### Sixty

What do we know for sure? `slotd` has places for 60 connections. All are taken, and it refuses the next one. In version 1.5, it did the same, but *without a word*. There was only a `close`. This is why 40,000 lines said that all was well: a request that was refused had never become a request.

But why should 60 places be taken? Ten clients ask once per second, and an answer takes less than a millisecond. The first idea is an attack. Somebody from outside, who opens connections? The other lines speak against it. Between the answers, there are hundreds like this one:

```text
left why=silent bytes=0 after=10.1
```

Connections on which nobody ever said anything. `slotd` waited ten seconds for each of them. How many start per second? Noor counts the lines: about five on a quiet evening. Five displays, five silent connections per second. Tonight, all eight are awake.

A browser does this on purpose. Opening a connection takes time, so some browsers open one more in advance, in case they need it soon. If the page then needs nothing else, it stays silent. The program in front could keep such connections to itself, and many do. Ours is set so that it opens a connection to `slotd` at once for each one that it gets. For one phone, this does not matter. A display that loads the page each second does it each second.

Now the numbers fit. If 5 connections arrive per second, and each stays for 10 seconds, there are 5 · 10 = 50 at the same time. With 8 per second, there would be 80. But there are only 60 places.

<figure>
<img src="../figures/fig28-6.svg" width="680" alt="Silent connections as bars of ten seconds. With five displays, five begin each second, and at any moment 50 are there. With eight displays, it would be 80.">
<figcaption><b>Figure 28.6</b> Why it is exactly the number of arrivals times the time to stay. Each bar is a silent connection. At any moment, those of the last ten seconds are there: 50 with five displays. With eight, it would be 80, and 20 of them find no place.</figcaption>
</figure>

This rule is so useful that it has a name. **Little's law** says: the average number of guests is the number of arrivals per second times the average time that each one stays, *L* = *λ* · *W*. It holds for a shop, for a line in memory, and for places in a server, no matter how irregularly people come, if one looks for long enough and nothing piles up without end. We use it again in Chapter 31. Here it says something at once. Four displays need 40 places, and five need 50. Six need all 60, so it depends on chance whether a phone still finds one. Eight need 80. There was never a slow decline that anybody could have noticed. With five displays, all was well, and with eight, it was over.

### Which one was the cause?

Let us collect what had to be true at the same time:

<figure>
<img src="../figures/fig28-7.svg" width="680" alt="What had to come together: 60 places since July, ten seconds of patience since July, no line about refusals since July, displays since September 17, all eight awake only on Sunday evenings.">
<figcaption><b>Figure 28.7</b> Six conditions, and since when they were true. Four had been there since July. Take away any one of them, and there is no error on Sunday evening, or at least we would have known on Monday.</figcaption>
</figure>

Were the displays the cause? They were the last thing that changed. But a page that loads once per second is allowed. Was it the limit of 60? It protects `slotd` from having too much to do, and we were glad about it in Chapter 27. The ten seconds? They are there for phones with a bad connection. Each part was reasonable. Each had been tested. And no line of the program is *wrong*.

In Chapter 9, Tomas searched for a fault, and we said that sometimes there is no single one. This is such a case. Richard Cook, a doctor who studied accidents in hospitals and in other complicated systems, put it sharply in a short text of 1998 [4]: such systems always contain several hidden weaknesses, a catastrophe needs several of them at once, and therefore it is wrong to look for *the* root cause. **Evidence: opinion.** It is the experience of an expert, not a measurement. But it fits the 77% in the study above. And it is practical. Whoever finds six conditions has six places at which something can be changed.

### What to change

Tomas and Noor write down what each repair would do:

| change | what it does | what is wrong with it |
|---|---|---|
| 600 places | almost 60 displays instead of 6 | the same fault, later, and more memory |
| wait for 2 seconds only | almost 30 displays | slow phones are cut off in the middle |
| displays load every 30 seconds | the displays disappear from the bill | the next program that asks often brings it back |
| if all places are taken, the oldest *silent* connection goes | whoever says something gets a place | a little more code |

They take the last two. A silent connection has no right to its place if somebody else has something to say:

```c
static void new_client(int listener) {
    int fd = accept(listener, NULL, NULL); struct timeval limit = {.tv_sec = 2};
    if (fd < 0) return;
    setsockopt(fd, SOL_SOCKET, SO_SNDTIMEO, &limit, sizeof limit);
    int place = -1, silent = -1;
    for (int i = 0; i < CLIENTS; i++) {
        if (client[i].fd < 0) { place = i; break; }
        if (client[i].used == 0 && (silent < 0 || client[i].since < client[silent].since)) silent = i;
    }
    /* All places are taken. Browsers open connections in advance and say nothing on them, so the oldest silent one has to go. */
    if (place < 0 && silent >= 0) { place = silent; watch_left(0, watch_now() - client[place].since, "place-needed"); leave(&client[place]); }
    if (place < 0) { close(fd); watch_refused(); return; }
    client[place].fd = fd; client[place].used = 0; client[place].since = watch_now();
}
```

The played evening once more, with version 1.6.1: all 60 places are taken, and *none* of the 120 requests of the phones fails. The log has about 250 lines with `why=place-needed`. The program does what it did before, and it also says that it was close to its limit. A phone with a slow connection usually keeps its place. Either it has already said something, or there are silent ones that are older. Only if hundreds come at the same moment can it lose the place before its first letter has arrived.

<figure>
<img src="../figures/fig28-8.svg" width="680" alt="Sixty places, nearly all taken by silent connections. In version 1.6, the new phone is refused. In 1.6.1, it takes the place of the oldest silent one.">
<figcaption><b>Figure 28.8</b> All 60 places are taken, and a phone comes. Version 1.6 sends it away. Version 1.6.1 lets the silent connection go that has been there for the longest time.</figcaption>
</figure>

Is it over? For friendly browsers, yes. Somebody who opens 60 connections and sends *one letter* on each of them can still keep everybody else out for ten seconds, again and again. This is an attack, and it has an old name. It waits for us in Chapter 29.

### Check yourself

The program in front of `slotd` keeps a connection open for 5 seconds after the last answer. On average, 30 new phones come per second. How many places does it need? What changes if each connection stays open for 60 seconds?

<details><summary>Answers</summary>

30 · 5 = 150 on average, and somewhat more, since phones do not come evenly. With 60 seconds, it is 1,800. The number of phones has not changed at all. Only our patience has. This is why a harmless looking change of a timeout is one of the most frequent things to look for after "nothing has changed".
</details>

## 28.3 When may a program wake somebody?

### Ana should not be the alarm

On both Sundays, *Ana* noticed it, and not we. So Noor wants an **alert**: a program that looks at the numbers and calls somebody. The first list is long. An alert if the drive is 80% full, if the processor is busy, if a request takes longer than a second, if `slotd` starts again, if more than 50 places are taken.

Each of these seems reasonable. Together, they are a disaster. In the first night, the telephone rings three times. The backup had used the processor. All was well for the groups. In the third week, Noor turns the sound off, and in the fourth week it is real.

The book of Google's reliability teams gives two rules for this [5]. First, separate **symptoms** from causes. A symptom is what a user notices: errors, waiting. A cause is what may be behind it: a full drive, a busy processor. Wake people for symptoms, since there are few of them and they always matter. Causes are for the page that one opens afterward. Second, whoever is called must be able to do something, and do it now. If the answer is always the same movement, a program should do it. If it can wait until tomorrow, it should be a note for tomorrow.

There is one exception to "symptoms only": a cause that will *certainly* become a symptom soon, and is then hard to repair. A drive that will be full in four hours is one.

If you may only measure four things, the same chapter says, take these: how long answers take (latency), how many requests come (traffic), how many fail (errors), and how full the narrowest part is (saturation). Look at Figure 28.5 again. The first three were fine until phones were refused. The fourth one had said for the whole evening that five of six places were taken, and it climbed for seconds before the first error.

### How fast is the budget burning?

How many errors are enough to wake somebody? "More than ten" is nonsense: ten of 20 are terrible, and ten of a million are nothing. "More than 1%" is better, but for how long? One bad minute at night would ring, too.

We already have a measure: the budget. The goal of the center is that 99.5% of the requests in 30 days succeed, so 0.5% may fail. Call the **burn rate** the share of failures divided by the share that is allowed. If 0.5% fail, the burn rate is 1, and the budget lasts for exactly 30 days. If 3% fail, it is 6, and the budget is gone after 5 days.

<figure>
<img src="../figures/fig28-9.svg" width="680" alt="The error budget over 30 days at three burn rates: at 1 it lasts for 30 days, at 6 for 5 days, at 14.4 for a little more than 2 days.">
<figcaption><b>Figure 28.9</b> What is left of the budget at three burn rates. The steeper the line, the sooner somebody must come. At a burn rate of 1, it lasts for exactly the 30 days, and a note for the next working day is enough.</figcaption>
</figure>

Now one can say what is urgent. Google recommends these numbers as a beginning [6]:

| measured over | burn rate | for a goal of 99.5%: failures | part of the budget used | what happens |
|---|---|---|---|---|
| 1 hour | 14.4 | 7.2% | 2% | wake somebody |
| 6 hours | 6 | 3% | 5% | wake somebody |
| 3 days | 1 | 0.5% | 10% | a note for the next working day |

Check the first row. 30 days have 720 hours. In one hour at a rate of 14.4, we use 14.4 / 720 = 2% of the budget. And 14.4 · 0.5% = 7.2%. If nothing works at all, the share over the last hour passes 7.2% after 0.072 · 60 = 4.3 minutes. That is quick enough. If 10% fail, it takes 43 minutes. This is slower, and it may be, since it does less damage.

### It must also stop

One hour has a disadvantage. After an outage of 40 minutes, the bad minutes stay in the last hour for a long time. The alarm would go on for most of an hour, although all is well again. And whoever hears an alarm for nothing learns not to listen.

So there is a second, short window. The alarm rings only if the last hour *and* the last five minutes are over the limit. The long one says that it matters, and the short one says that it is still going on.

<figure>
<img src="../figures/fig28-10.svg" width="680" alt="An outage of 40 minutes. The share of failures in the last hour crosses the limit after 5 minutes and stays above it for almost an hour after the end. The share of the last 5 minutes falls back at once.">
<figcaption><b>Figure 28.10</b> An outage of 40 minutes. The last hour is over the limit after 4 minutes, but it stays there for 56 minutes after the end. The last five minutes notice the end within five minutes. Both together ring at the right time.</figcaption>
</figure>

### Three things that the formula does not know

**Little traffic.** At three o'clock in the night, `slotd` gets one request, and it fails. This is a share of 100%. For small services, a rule needs a least number of failures. Or one sends requests of one's own: a small program that looks at the page once per minute, from outside, like a guest.

**Where one measures.** On that Sunday, how many errors did `slotd` 1.5 count? None. The refused requests were not in its numbers. If the building has no network, or the whole computer is off, the errors that `slotd` counts fall to *zero*, and every curve looks wonderful. So measure as close to the user as you can: in the program in front, or on the phone, or with the guest from outside.

**Silence.** The alarm itself is a program, too. If it has stopped, it looks exactly like a quiet night. Turn it around: the alarm sends a sign of life each minute to somebody else, and *that* one rings if the sign does not come.

### People who are woken

Somebody has to be reachable: they are **on call**. With only Noor, this does not work for long. The reliability teams at Google count about six hours of work for one incident, including the report and the repair. So they plan for at most two incidents in a shift of 12 hours, and expect none on a usual day [7]. **Evidence: opinion.** This is what one company has decided from its experience. I know of no study that has compared limits. But the calculation is worth copying: if the average night has two alarms, nobody has time to repair their cause, and so there will be two in the next night as well.

The center is no place for shifts. Ana, Tomas, Mina, and Noor agree on this: the service is watched from 8 to 23 o'clock, one of the three developers has the telephone for a week, and whoever was woken comes later the next day. At night, nobody comes, and the groups know it. A promise that one can keep is better than one that sounds good.

### Check yourself

The goal is 99.9% in 30 days. For two hours, 2% of the requests fail. What is the burn rate? How much of the budget is gone? Which row of the table rings?

<details><summary>Answers</summary>

2% / 0.1% = 20. In two hours, 20 · 2 / 720 = 5.6% of the budget. The first row rings, since 20 is more than 14.4, after about 43 minutes: the share over the last hour must reach 1.44%, and 0.0144 / 0.02 · 60 = 43. The second row rings, too, but later. With a rate of 20, the share over six hours reaches 0.6% after 0.006 / 0.02 · 6 = 1.8 hours.
</details>

## 28.4 During an incident

### First better, then understood

Back to Sunday, 18:52. Noor has Ana on the telephone, the curve with the 60 on the screen, and an idea about displays. What now?

A developer wants to understand. In the evening of an **incident**, an event that disturbs the service so much that somebody must act at once, this is the wrong order. Ten people stand in the hall and do not get into their rooms. First make it *better*, with whatever is known and can be taken back: go back to the last version, turn off a switch, turn away part of the traffic. Then look for the reasons.

So Noor asks: "Ana, can you pull out the plugs of the displays?" That is ugly, it takes one minute, and it changes nothing that cannot be undone. At 18:55, all phones work again. Before that, Noor has done one other thing, in ten seconds: saved a copy of the log and of the page with the counters. A new start would have deleted the counters. Whoever makes it better destroys traces, so secure them first, if it takes seconds and not minutes.

<figure>
<img src="../figures/fig28-11.svg" width="680" alt="Sunday evening: from 18:40 errors, 18:52 the call, 18:54 the log is saved, 18:55 the displays are off and all is well, 19:25 understood.">
<figcaption><b>Figure 28.11</b> Sunday evening. It is better at 18:55 and understood half an hour later. The repair comes the next day, in peace.</figcaption>
</figure>

### Who does what

With one person, this works. With five in one call, it soon does not. All look at the same curve, two change something at the same time, and now nobody knows which change has helped. Meanwhile, nobody has told the users anything. So teams give out three roles, often following the rules of fire departments. GitLab, for example, publishes its own rules, with a lead, responders, and somebody for the communication [8].

<figure>
<img src="../figures/fig28-12.svg" width="680" alt="Three roles in an incident: the lead decides and keeps the overview, the responder searches and changes the system, the third one talks to everybody outside.">
<figcaption><b>Figure 28.12</b> Three roles. In a small team, one person can have two of them. What matters is that everybody can say at any time who has which.</figcaption>
</figure>

- The **lead** decides, asks who does what until when, and keeps the overview. The lead does *not* search. Whoever has their head in a log does not see that nobody has called the town hall.
- The **responders** search and repair. One change at a time, announced before it is made.
- One person **speaks** to those outside: what is not working, what still works, what people can do meanwhile, and *when they will hear more*. "We do not know the cause yet. The next message comes at 19:15" is a good message.

All of it goes into one common text, with times. This helps whoever joins later, and tomorrow it is half of the report.

### Two hours with the wrong suspect

How this goes in a large company can be read in public. On November 18, 2025, a good part of the web was hardly reachable for hours, because Cloudflare, which stands in front of very many websites, answered with errors. The company published its report on the same day [9].

<figure>
<img src="../figures/fig28-13.svg" width="680" alt="Cloudflare on November 18, 2025: change at 11:05, first errors 11:28, detected 11:31, for two hours the wrong suspect, at 13:37 the right one, stopped at 14:24, mostly well at 14:30, all well at 17:06.">
<figcaption><b>Figure 28.13</b> Cloudflare on November 18, 2025, times in UTC. The fault was noticed after three minutes. The right suspect was found after two hours, and from then on it took 53 minutes.</figcaption>
</figure>

At 11:05, somebody changed the permissions of a database. This was a sensible improvement. A query elsewhere had silently relied on the old state, and now returned lines twice. From this query, a file with features for recognizing robots was made every five minutes. The file doubled in size, says the report. The program that read it had space for 200 features. Usually there were about 60, so this was plenty. Now there were more than 200, and the program stopped with an error. (Twice 60 is not more than 200. The report does not explain this, so there must be something that we do not know.)

Do you recognize it? A limit that had always been far away. A harmless change in another place. And a program that did not expect to be at its limit.

Why did the search take two hours? There were two wrong suspects. The errors showed first in a service that stores data for many others, so the team worked on that one. And there was the suspicion of an attack. The file was made anew every five minutes, sometimes by a part of the database that had the change already, and sometimes by one that did not. So the service failed, recovered, and failed again. Programs with a fault of their own usually do not do this. An attack does. In the same minutes, the page on which Cloudflare reports its state was down, too, although it does not run at Cloudflare. That was chance, and it made the attack look even more probable.

Three things are worth taking along. The first automatic test had noticed it after three minutes: noticing was not the problem. The impact became smaller at 13:05, *before* the cause was known, because they found a way around a part. And what ended it was the simplest repair of all: stop making new files, bring back an old one that was good, and start the program again that had read the bad one. **Evidence: medium.** The report is detailed and quick, but it is written by the company itself, and nobody outside can check all of it.

### A way to search under pressure

Under pressure, people look for what confirms their first idea. Chapter 9 has the remedy, in a short form for the evening:

1. **What exactly does not work, since when, and for whom?** Look for the first bad minute. Is it all or a part: one path, one version, one building?
2. **What changed before that minute?** Versions, settings, data, traffic, the calendar. "Nothing" is almost never true. On our Sunday, it was displays that nobody had thought of as a change of *software*.
3. **Say the idea aloud, and what one should see if it is wrong.** "If it is an attack, the connections come from outside." The log of the program in front has the addresses. They came from the hall.
4. **After 20 minutes without progress, ask somebody new.** Whoever comes fresh asks the question that all others have already answered wrongly.

### Check yourself

At 14:00, version 2.3 was installed. At 14:20, the errors rise. A developer says: "I think I know what it is. Give me half an hour, and I will write a repair." You are the lead. What do you say?

<details><summary>Answers</summary>

"First go back to 2.2, now. Then take the half hour." Going back is quick and tested (Chapter 26). It helps even if the idea is wrong, as long as the version has to do with it. If it does not help, this is a result as well: then it was not the version, and one suspect less remains. Ask before: did 2.3 change data that 2.2 cannot read? And save the log of 2.3 first.
</details>

## 28.5 After the incident

### A report for those who were not there

On Monday morning, all is well. Now comes the part that is easiest to leave out. Noor writes a report, often called a *postmortem*. It has a fixed form.

<figure>
<img src="../figures/fig28-14.svg" width="680" alt="The five parts of a report: impact, timeline, conditions, what went well, changes. Each condition leads to a change with a person and a day.">
<figcaption><b>Figure 28.14</b> The parts of a report and the question that each one answers. The third and the last one belong together: each change takes away a condition, or makes it visible.</figcaption>
</figure>

Noor's report is short:

> **On two Sunday evenings, about every second phone got no answer**
>
> *Impact.* On September 19, for an unknown time, and on September 26 from about 18:40 to 18:55. Phones in the hall got an error. No booking was lost.
>
> *Timeline.* Sept 17: eight displays are installed. Sept 19: two groups report errors, and the log cannot say anything. Sept 22: version 1.6. Sept 26, 18:52: Ana calls. 18:54: log saved. 18:55: displays unplugged, no more errors. Sept 27: version 1.6.1.
>
> *What had to come together.* The six conditions of Figure 28.7.
>
> *What went well.* After the first evening, the log was improved first, and this gave the answer within minutes. Ana had a telephone number.
>
> *What we change.* Silent connections make room (done, Tomas). Displays load every 30 seconds (Mina, Oct 1). An alert when phones get no answer, measured in front of `slotd` (Noor, Oct 8). Whoever installs a device that uses the bookings tells us before (Ana, Oct 1).

Look at the last part. Each line has a person and a day, and one can check whether it is done. "We will be more careful" is not a change. Neither is "testing must be improved".

### Nobody to blame

There was a moment on Friday the 17th at which one person hung up eight displays without telling anybody. The report does not say who it was. It says that nobody had a reason to think that this mattered to the bookings, and that there was no place to ask.

This is not politeness. It is a calculation. The report needs to know what people saw and thought. If telling the truth leads to trouble, the next report will be shorter, and the next one will not be written. Reports of this kind are called **blameless**. They ask *why it seemed right at that moment*, and not who was wrong [10].

The hardest opponent is our own mind. Afterward, we know the end, and everything points to it. Before, there were many paths, and nothing marked the bad one. This is **hindsight bias**: once one knows how it ended, one believes that it could have been foreseen.

<figure>
<img src="../figures/fig28-15.svg" width="680" alt="The same Friday twice. Afterward: one line from the displays to the failure. On that day: five small changes, all alike, each with its own future.">
<figcaption><b>Figure 28.15</b> The same Friday, twice. Afterward, one path leads straight to the failure, and all others have been forgotten. On that day, the displays were one of many small changes.</figcaption>
</figure>

A test for a sentence in a report: could one have said it on the day before? "The limit of 60 was too low" fails. On the day before, 60 was ten times as much as we had ever needed. "Nobody would have noticed when the limit was reached" passes, and it leads to a change that also helps against the next thing.

Does the blameless way lead to fewer failures? Many good teams say so. **Evidence: opinion.** I know of no study that has compared software teams with and without it, and teams that write good reports differ in other ways, too.

### When is a report worth it?

Not after each small thing. Teams decide beforehand: for example if users could not work for more than 15 minutes, if data were lost, if somebody had to act by hand, or if one was only told by a user. The last one is the most valuable. It means that there are eyes missing.

Then somebody must read it, and look after a month whether the changes were made. A folder full of reports that nobody opens is work for nothing. The best place that I know for them is the first week of a new colleague. There is no quicker way to learn where a system is thin.

### What a machine may do here

A log of 40,000 lines seems to be made for a machine that never gets tired. How good are language models at finding causes? By now, this has been measured with failures that were caused on purpose, so that the right answer is known.

In 2025, a group from several universities and Microsoft published a test with 335 failures and 68 GB of logs, metrics, and traces. The best combination found the complete answer in 11.34% of the cases [11]. In 2026, a harder and more realistic test followed: 1,079 tasks in a shop made of many small services, with access to the source code, and with the vague descriptions that people really give [12]. The best of five programs named all plausible causes in 25.3% of the realistic cases, and in 10.0% if the description was poor.

<figure>
<img src="../figures/fig28-16.svg" width="680" alt="Five agents on 1,079 tasks: the best one named all plausible causes in 25.3 percent of the realistic tasks and in 10 percent of the difficult ones. A cause that fits nothing was named in 7 to 40 percent of the reports.">
<figcaption><b>Figure 28.16</b> The results of the test of 2026. The lowest bar is the dangerous one: in 7% to 40% of the reports, depending on the program, there was a cause that fits nothing, told as fluently as a right one.</figcaption>
</figure>

**Evidence: medium.** Two separate groups come to a similar result, with known answers. But the failures were made for the test, the programs did not know the system as its own team does, and the numbers get old quickly. Another study of 5,000 such searches found that even a right answer often came without a right explanation of how one thing had led to the other [13]. For the repair, the explanation is what matters.

So this is a division that fits what is known:

- **Collecting is a good task.** "Make a table with all changes of the last 24 hours, and the first minute with more than ten errors for each path." Each line can be checked against the log.
- **Ideas are a good task, if they come with a test.** Ask for three possible causes, and for each one: which line in the log would prove it wrong? Then *you* look at that line.
- **Do not take a cause without evidence.** Ask for the exact lines, and open them yourself. If a time or a number in the answer is not in the log, throw the whole answer away.
- **Changing the running system stays with a person**, who can say what is happening in the building. A tested action that can be taken back, such as going back to the last version, can be started by a simple rule, and for that you do not need a language model.
- **The report is yours.** A machine can order the times. But why something seemed right to somebody, one has to ask that person.

And before you give a log to a machine that belongs to somebody else: does it contain names, addresses, or keys? If you have followed Section 28.1, it does not.

### Limits

We have found the cause of the second Sunday. About the first one, we do not know. It fits: the same hour, the same displays. But there is no log that could prove it. The report says "for an unknown time", and that is how it stays. What was not written down cannot be brought back.

Everything that watches costs something, too. It needs space, it needs time, and it can fail. At Cloudflare, programs that collected information about the errors took a good deal of the processors on top. And one can drown in one's own curves. A team with 40 screens of them does not see more than a team with one good one. Begin with the questions, as Noor did.

At the end of the week, Noor reads the log with new eyes. It is quiet. One line stands out, though:

```text
2027-10-01T03:12:44.518+0200 answer id=5c2-88 status=404 method=GET path=/../../etc/passwd waited=0.001 took=0.0001 open=2
```

No display asks for such a page. And neither does any group.

## Summary

- A log keeps events, a metric keeps numbers over time, and a trace keeps the parts of one request. Begin with the questions, and give each request a number that everybody passes on.
- An average can describe nobody. Use percentiles, and count in steps, since percentiles cannot be averaged.
- What is refused or never arrives is missing in the numbers of the server. Measure near the user, and make every refusal leave a line.
- Little's law: the number of guests is arrivals per second times the time to stay. 6 · 10 = 60.
- Large failures usually need several harmless conditions. Each of them is a place for a repair.
- Wake people for symptoms, by the speed at which the budget burns, with a long and a short window. All else can wait until morning.
- In an incident: secure the traces in seconds, make it better, and only then understand it. One leads, one speaks, and one change is made at a time.
- A report names conditions and changes with a person and a day. It asks why something seemed right.

## Lab 28. Three evenings on call

You are on call for another center. It uses `slotd` as well, installs new versions later, and has a second small program that gives out codes for the doors. You get the logs, a table with numbers for each minute, and a list of possible causes. It takes about 150 minutes. Download [lab-28.zip](https://leorium.com/software-engineering/downloads/lab-28.zip) and run `sh run.sh`. 3 of 12 checks pass before you start, because an alarm that never rings never rings wrongly, either.

1. **A normal Monday** (25 minutes): the number of answers and failures, the median, p99, and average, and the busiest minute. You need to know what is normal before you can see what is not.
2. **Three incidents** (60 minutes): for each one, the minute of the change, the first bad minute, the cause from the list, and how many were hit. In each of them, something else happened as well, and it had nothing to do with it.
3. **An alarm** (40 minutes): write the function `alarm`. It must ring quickly if all fails, soon if a tenth fails, never for two bad minutes, and it must stop in time. 14 normal days must be quiet.
4. **A report** (25 minutes): the first incident, in the form of Section 28.5. The program checks only the form. For the contents, compare with the solution, and ask a friend whether they would dare to work with you.

<details><summary>Hints</summary>

- `grep`, `sort`, `uniq -c`, and `cut -c12-16` for the minute go a long way. For percentiles, a few lines of Python are easier.
- The first bad minute and the minute of the change can be far apart. What had to run full first?
- If one program reports errors, and the other one has none, look at the same request in both, by its number.
- A server that does one thing after the other makes everybody wait behind one slow request. Compare `waited` and `took`.
- For the alarm: what does your rule say at three in the night, with one request in ten minutes?

</details>

## Quiz 28

1. A log has the line "error while saving". Which four things would you add, and which one would you never add?
2. One server has 9,900 requests with a p99 of 10 ms, and another one has 100 requests with a p99 of 500 ms. Why is the p99 of both together not 255 ms? Is it nearer to 10 or to 500?
3. Someone wants to find out why *one* certain booking failed yesterday. Do you use the log, a metric, or a trace with one of 1,024 kept?
4. A server has 200 places. Each request takes 0.5 seconds. How many requests per second can it take at most? What happens to this number if the database becomes four times slower?
5. Why do counters that only grow survive a missed measurement?
6. The goal is 99.9% in 30 days, and nothing works any more. After how many minutes does the rule "burn rate over 14.4 during the last hour" ring?
7. Find the mistake: "The number of errors fell to zero at 19:00, so the repair of 18:58 has worked."
8. An alert "processor over 90%" rang 14 times in one month, and each time nobody had to do anything. What do you do with it?
9. During an incident, two developers find two probable causes at the same time, and each one repairs theirs at once. The errors stop. What is the problem?
10. Rewrite for a report: "The failure happened because T. forgot to tell us about the displays."
11. An agent has examined your logs and writes: "The root cause is a memory leak in the cache module." What do you ask for before you change anything?
12. At Cloudflare, a file was twice as large as usual. Name two places at which a check could have kept the failure small.

<details><summary>Answers</summary>

1. The time with its zone, the number of the request, the kind of error (for example "no space left"), and how long it took, or the version of the program. Never the contents of the booking, names, or passwords.

2. All 10,000 requests have to be sorted together. 100 may lie above the common p99. At most 99 of the large server were slower than 10 ms, and of the small one perhaps all 100, perhaps few. So the result depends on the distributions and not on the two numbers. Here is an example. If the small server has 98 requests of 1 ms and 2 of 500 ms, and exactly 99 of the large one took 1,000 ms, the common p99 is 500 ms. If no request of the large server took longer than 10 ms, the common p99 is 10 ms, even if the small one is slow. The average of the two percentiles is wrong in both cases.

3. The log, with the number of the request or the time. A metric does not know single requests. The trace was kept with a probability of 0.1%.

4. By Little's law, 200 = λ · 0.5, so 400 per second. With 2 seconds for each request, it is 100. A slow database makes the server *full*, although the server itself is healthy.

5. The next measurement contains everything that has happened in between. Only the exact moment is lost.

6. The limit is 14.4 · 0.1% = 1.44% over one hour, so 0.0144 · 60 = 0.9 minutes.

7. The number of *requests* may have fallen to zero, too. Without requests, there are no errors. Look at the traffic, and ask from outside.

8. Delete it as an alert, and keep the number as a curve for the search. If a busy processor hurts users, the alert for slow answers rings. If it announces something that is hard to repair later, make a note for the working day out of it.

9. Nobody knows which of the two has helped, and perhaps one of them does harm. Both have to be watched now. The lead decides on one, one waits for its effect, and then comes the next.

10. "The displays were installed on September 17. There was no rule that a device that uses the bookings has to be announced, and nobody in the center could see that it mattered. We change: …"

11. The lines in the log or the curve that show it, with times. Then something that one should see if it is *not* the leak, for example that memory does not grow before the failures. Then what changed before, and how one can produce it on purpose.

12. For example, where the file is made: a file with twice as many entries, or with entries that appear twice, is not sent out. Where it is sent: first to a few computers, with a comparison (Section 26.3). Where it is read: if the new file is not valid, the program goes on with the last good one and says so.

If you missed question 2, reread Section 28.1. For 4, reread 28.2. For 6, 7, or 8, reread 28.3. For 9, reread 28.4, and for 10, 28.5.
</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| observability | 可觀測性 | structured log | 結構化日誌 |
| metric | 指標 | trace, span | 追蹤、跨度 |
| percentile | 百分位數 | Little's law | 利特爾法則 |
| alert | 警報 | burn rate | 消耗速率 |
| on call | 值班 | incident | 事故 |
| postmortem | 事後檢討報告 | hindsight bias | 後見之明偏誤 |

## References

1. B. Sigelman and others, ["Dapper, a large-scale distributed systems tracing infrastructure"](https://research.google/pubs/dapper-a-large-scale-distributed-systems-tracing-infrastructure/), Google, 2010.
2. OpenTelemetry, ["Traces"](https://opentelemetry.io/docs/concepts/signals/traces/), read December 25, 2026.
3. D. Yuan and others, ["Simple testing can prevent most critical failures"](https://www.usenix.org/system/files/conference/osdi14/osdi14-paper-yuan.pdf), OSDI 2014.
4. R. Cook, ["How complex systems fail"](https://how.complexsystems.fail/), 1998, revised 2000.
5. R. Ewaschuk, ["Monitoring distributed systems"](https://sre.google/sre-book/monitoring-distributed-systems/), in *Site Reliability Engineering*, 2016.
6. S. Thurgood, ["Alerting on SLOs"](https://sre.google/workbook/alerting-on-slos/), in *The Site Reliability Workbook*, 2018.
7. A. Spadaccini, ["Being on-call"](https://sre.google/sre-book/being-on-call/), in *Site Reliability Engineering*, 2016.
8. GitLab, ["Incident management"](https://handbook.gitlab.com/handbook/engineering/infrastructure-platforms/incident-management/), handbook, read December 25, 2026.
9. M. Prince, ["Cloudflare outage on November 18, 2025"](https://blog.cloudflare.com/18-november-2025-outage/), November 18, 2025.
10. J. Lunney and S. Lueder, ["Postmortem culture: learning from failure"](https://sre.google/sre-book/postmortem-culture/), in *Site Reliability Engineering*, 2016.
11. J. Xu and others, ["OpenRCA: can large language models locate the root cause of software failures?"](https://proceedings.iclr.cc/paper_files/paper/2025/file/d29b8d53678015079e1d245c023e49d2-Paper-Conference.pdf), ICLR 2025.
12. A. Gong and others, ["ORCA-bench: how ready are language model agents for oncall?"](https://arxiv.org/abs/2607.28545), version of September 29, 2026.
13. Q. Lu and others, ["Beyond fault localization: a trajectory-level study of LLM agents for microservice root cause analysis"](https://arxiv.org/abs/2608.21310), version of October 9, 2026.
