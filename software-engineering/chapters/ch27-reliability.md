# Chapter 27. Reliability

It is Friday, September 10, 2027, at 19:20. In the hall of the center, somebody needs a socket for a coffee machine. They pull out a plug, and the computer in the corner goes dark. At that moment, Mei stands at the door with a phone and has just pressed "Book". The page never answers.

Five minutes later, somebody notices the mistake. The plug goes back in, and the computer starts by itself. Everything looks as before. Only the keeper and `slotd` are not running, since nobody has told the computer to start them. All weekend long, thirty groups see an empty page. On Monday at 9:00, Ana comes in, reads eleven messages, and starts them by hand.

Now Mei tries again, and gets this answer:

```text
Sorry, taken. Free: 20:00 to 21:00
```

Taken by whom? Ana looks. Booking 413, blue room, the coming Thursday, 19:00, *Mei*.

Nobody has made a mistake with the program here, and the file with the bookings is whole. Still, two things went wrong. A fault of five minutes became a failure of 62 hours. And a person who did the natural thing, and asked again, was told something that sounded wrong.

<figure>
<img src="../figures/fig27-1.svg" width="680" alt="Friday 19:20: the plug is pulled. 19:25: the computer is on again. Monday 9:00: Ana starts slotd. The computer was away for 5 minutes, the service for 61 hours and 40 minutes.">
<figcaption><b>Figure 27.1</b> The weekend. The fault lasted for five minutes. The rest of the time was not spent on repairing anything. It was spent on waiting until somebody came. (The two bars are not to scale.)</figcaption>
</figure>

A drive breaks, a cable is pulled out, a neighbor's service is slow. You will not prevent all of that. This chapter is about systems that stay useful all the same, although their parts fail.

By the end you should be able to:

- say in numbers how often a service may fail, and what helps more, fewer failures or quicker repairs;
- find what two copies have in common, and why they fail together;
- test what is left after a power cut at any moment;
- make it safe to ask twice;
- say why polite clients can keep a healthy server down, and stop such a storm;
- decide what should still work when something else does not, and prove it by trying.

You need saving in steps (Section 17.4), the server and its clients (Chapter 19), design 5 of Section 23.4, and the keeper (Section 26.2).

## 27.1 How often may it fail?

### Two ways to be there

**Availability** is the share of time in which a service does its work. Two times decide it: how long it runs until it fails, on average, and how long it takes to come back.

- The mean time to failure, **MTTF**: up.
- The mean time to repair, **MTTR**: down.

availability = MTTF / (MTTF + MTTR)

Say that something goes wrong once in 30 days, which makes 720 hours. If it takes 62 hours to come back, as on this weekend, then the service is there for 720 / 782 of the time, or 92.1%. If somebody is called and comes within one hour, it is 720 / 721, or 99.86%. If a program notices it and starts `slotd` again after five seconds, it is 99.9998%. A simulation of 2,000 years with failures by chance gives the same three numbers.

<figure>
<img src="../figures/fig27-2.svg" width="680" alt="Availability is the time between failures divided by that time plus the time to come back. With one failure per 30 days: 62 hours to come back give 92.1 percent, one hour gives 99.86, five seconds give 99.9998.">
<figcaption><b>Figure 27.2</b> The same number of failures, and three times to come back. Nothing has been made more robust here. The system only comes back sooner.</figcaption>
</figure>

The formula has two levers, and they are equally strong. Half as many failures of one hour give 99.93%. The same number of failures, each half as long, gives 99.93%, too. But the price differs. Nobody knows how to make a program with half the failures. How to come back in seconds instead of hours is known, and mostly cheap.

### What is enough?

In Section 17.3 you met the goal for such a number, the service level objective, and its other side, the error budget. For `slotd`, Ana and the groups agree on 99.5% in 30 days. That sounds low. Is it? 30 days have 43,200 minutes, and 0.5% of them are 216. This weekend took 3,700.

<figure>
<img src="../figures/fig27-3.svg" width="680" alt="With a goal of 99.5 percent, 30 days have a budget of 216 minutes. The weekend took 3,700 minutes, 17 times as much.">
<figcaption><b>Figure 27.3</b> The budget of 30 days, and the weekend, which used 17 times as much. If the program comes back by itself, only the time without power is left.</figcaption>
</figure>

A budget is only useful if something happens when it is gone. In an example of such a rule that Google published, there are no new versions after a budget of four weeks is used up, except repairs of urgent faults and security holes, until the service meets its goal again [1]. It settles in advance a quarrel that comes up in every team: one person wants to bring out new features, another one wants to touch nothing. As long as there is budget, the first one is right.

And too good is a problem, too. A central service of Google was so reliable that other teams forgot that it could fail at all. When it did, their programs were not prepared. Since then, if a quarter has passed without enough real failures, the operators switch it off for a while on purpose [2]. People do not rely on what you promise. They rely on what they experience. This is Hyrum's law from Section 5.6 once more.

### What the data sheet says

Drives are sold with a mean time to failure between 1,000,000 and 1,500,000 hours. A year has 8,760 hours. So of 1,000,000-hour drives, 8,760 / 1,000,000 = 0.88% should fail each year.

Bianca Schroeder and Garth Gibson counted what was really replaced, in seven collections of data from large computer centers and internet services, with about 100,000 drives [3]. It was usually more than 1%, often 2 to 4%, and on some systems up to 13%. **Evidence: medium.** The number of drives is large, but they were of the years before 2007, and "replaced" is not the same as "broken". What stays is the lesson: a number from a test in a laboratory says little about your cellar.

### What really stops systems

In 1985, Jim Gray looked at 107 failures of computers in which every part of the hardware existed twice [4]. A minority came from the hardware. 42% came from administration: installing, setting up, operating. 25% came from software. **Evidence: weak.** Only one manufacturer was examined, new products with their first troubles were left out, and by Gray's own guess half of all failures were never reported. The conclusion is still true: whoever has doubled the hardware is left with people and programs.

Thirty years later, the picture had not changed much. Haryadi Gunawi and others read 1,247 news and reports about 597 outages of 32 large services, from 2009 to 2015 [5].

<figure>
<img src="../figures/fig27-4.svg" width="680" alt="The seven most frequent named causes of public outages: installing something new 16 percent, network 15, faults in the program 15, wrong settings 10, too much load 9, a service of somebody else 8, power 6.">
<figcaption><b>Figure 27.4</b> The seven most frequent causes, as a share of all causes that were named. The two colored ones are changes made by the operators. "A service of somebody else" means that a service failed on which this one depends.</figcaption>
</figure>

**Evidence: weak.** For 355 of the 597 outages, no cause was made public, and only large failures are in the news. But the first place goes together with everything that you read in Chapter 26: the most dangerous thing for a running system is a new version of it.

### Two of everything

Two servers, and one is enough. If each works 99% of the time, both are down in 0.01 · 0.01 = 0.0001 of the time, so one of them is there in 99.99%. This is the calculation of Section 17.3, and it has a condition: the two must fail *independently*. One failure must not make the other one more likely.

<figure>
<img src="../figures/fig27-5.svg" width="680" alt="Two servers look like two chances. But both have the same version, the same settings, and the same power. One fault in any of these stops both.">
<figcaption><b>Figure 27.5</b> What two servers share. One fault in any of the lower boxes stops both. This is called a <b>common cause</b>.</figcaption>
</figure>

How much does it spoil? Say that of the 1% in which a server is down, a tenth is due to something that both share. Then both are down together in 0.1% of the time, and the pair reaches at most 99.9% instead of 99.99%. That is ten times as much time without service, because of a small part that one easily forgets.

The authors of the study asked why services stop at all, although everything in them exists several times. Their answer: a copy only helps if a whole chain works. The failure must be *noticed*, the switch to the copy must *work*, and the copy must be *healthy* [5]. Each link of this chain is a program that hardly ever runs. So it is the part with the least practice.

For the center, Tomas decides against a second server. It would stand in the same corner, at the same socket. He looks for what brings `slotd` back.

### Again, please

The keeper of version 1.4 notices that `slotd` has ended, writes a line about it, and does nothing. In 1.5, it starts `slotd` again:

```c
for (;;) {
    if (child < 0 || (child > 0 && waitpid(child, NULL, WNOHANG) == child)) {       /* -1: the system could not make a child */
        if (time(NULL) - begin > 60) pause = 1;                     /* it was well for a minute, so this is a new story */
        fprintf(stderr, "keeper: slotd has ended by itself, again in %u s\n", pause);
        child = 0; ring = 0; alarm(pause); pause = pause < 32 ? 2 * pause : 60;
    }
    if (ring && !child && !change && !ending) { child = start(argv[1]); begin = time(NULL); }
    ring = 0;
    if (!change && !ending) { sigsuspend(&normal); continue; }
    if (child > 0) stop(child);
    if (ending) return 0;
    change = 0; pause = 1; alarm(0); child = start(argv[1]); begin = time(NULL);
}
```

The pauses grow: 1 second, 2, 4, up to a minute. After a minute without trouble, they begin at 1 again. Why not at once each time? If the program ends immediately after each start, a keeper without pauses would start it hundreds of times per second, and the computer would have no time left for the person who wants to look what is wrong.

And who starts the keeper? The system itself. Each one has a program that starts first and looks after the others: `systemd` on most Linux systems, `launchd` on a Mac. A small file tells it what to start with the computer, and what to start again if it ends. A service that need not be replaced without a gap can do without a keeper.

Does starting again help, if the program has a fault? Surprisingly often. Gray saw two kinds of faults. Some come each time in the same situation, and can be found by a test. Others need a rare moment: two things at once, memory that is just full. After a new start, that moment is over. In the log of one program, a second process that took over and tried once more succeeded in 131 of 132 cases [4]. Gray's explanation: the faults of the first kind had already been found by the tests. But know the limit. If the *data* make the program crash, it crashes again after each start.

### Check yourself

1. A service fails twice a day for 30 seconds. Another one fails once a year for six hours. Which one has the higher availability? Which one would you prefer for a booking page, and which one for an emergency call?
2. Your team has two servers in two cities. Name three things that both could still have in common.
3. Why does the pause of the keeper stop growing at one minute?

<details><summary>Answers</summary>

1. The first one is down 365 minutes per year, the second one 360. Both have 99.93%. For a booking page, 30 seconds hardly matter: one presses again. For emergency calls, it depends on what happens during these 30 seconds, but six hours without calls would be a catastrophe. An average does not say how long the longest failure is.
2. The version, the settings, the certificate that expires on a certain day, the provider of names (DNS), the script that installs on both, the person who runs it, the bill that nobody has paid.
3. The longest pause is added to the time to come back. If the cause is gone after an hour, nobody should wait another hour for the next try.

</details>

## 27.2 The plug at any moment

### What a power cut leaves behind

The file with the bookings was whole on Friday. Was this luck?

In Section 17.4, Mina wrote the saving in four steps (today `file_save`). It writes everything into a new file. It waits until the drive has the contents in its permanent memory, which we call *settle*. Then the new file gets the name of the old one, and at last the folder settles, too. There, we could only argue. If you remove a `settle`, all tests stay green, because no test pulls the plug.

Now we play the drive. What exactly may be left after a cut? Not more than this is certain: what was settled is there. A file that was not settled can be whole, or empty, or half. A new name is there or not, as long as the folder has not settled. The order does not matter to the drive. It may write the name first, and the contents later.

<figure>
<img src="../figures/fig27-6.svg" width="680" alt="Saving in four steps: write the new file, settle it, rename it, settle the folder. What is on the drive if the power fails after each step: until the rename the old bookings, after the rename the old or the new ones, after the last step the new ones.">
<figcaption><b>Figure 27.6</b> What is on the drive if the power fails after each step. Below: the same without the first settle. The new name may be there before the contents, and then the bookings are gone, the old ones as well.</figcaption>
</figure>

### A drive that is a program

The test replaces the two functions that matter, waiting and renaming, with its own. They count the steps, and one of them can be told to fail:

```c
static int next_step(int now) { step++; if (step == fail_at) return 0; reached = now; return 1; }
static int power_settle(int fd) {
    struct stat s; if (fstat(fd, &s) != 0) return 0;
    if (S_ISDIR(s.st_mode)) return next_step(KEPT);
    settled = (long)s.st_size; return next_step(WRITTEN);
}
static int power_rename(const char *from, const char *to) {
    struct stat s; stat(from, &s);
    if (reached != WRITTEN || s.st_size != settled) { step++; reached = NAMED + 10; return rename(from, to); }  /* not all of this file is settled, and it gets the name */
    return next_step(NAMED) ? rename(from, to) : -1;
}
```

Then the test saves again and again. Each time it stops after another step, puts on the drive what could be there, and starts the program with it:

```c
for (int stop = 0; stop <= steps; stop++) {         /* the power fails after so many steps */
    begin(); fail_at = stop + 1; bool said_yes = file_save(); int r = reached; size_t n = strlen(new_text);
    CHECK(said_yes == (stop == steps));             /* nobody hears "booked" before the last step */
    if (r != KEPT) CHECK(fine(old_text, strlen(old_text), said_yes));
    if (r >= NAMED) CHECK(fine(new_text, n, said_yes));
    if (r > KEPT) CHECK(fine("", 0, false) && fine(new_text, n / 2, false));        /* the name came before the contents */
}
```

Look at what is demanded. It is not "the new booking is there". It is: the old state or the new one, never something in between, and if somebody has heard *yes*, then the new one. This sentence is a specification in the sense of Chapter 23, and the test goes through all moments, not through a few.

Does the test find what it is for? Remove the first `settle`:

```text
power: 18 checks, 3 failed
```

Instead, forget the folder: two checks fail. So the gap from Chapter 17 is closed.

### Who else gets this wrong?

Everybody. Thanumalayan Sankaranarayana Pillai and others built a tool that does the same with real programs: it records their steps and tries out which states a power cut could leave on different file systems [6]. They examined eleven widely used programs, among them databases, Git, and Mercurial. They found 60 weak places. How many of them can do harm depends on the file system: 31 on one that was common on Linux, 17 on another, and 10 on the most careful one. **Evidence: medium.** The study is careful, but the programs and file systems are those of 2014.

The next trap is what to do if `settle` itself says no. For many years, a well-known database asked again. That sounds sensible, but on Linux it was wrong. After a failed `fsync`, the system marks the data in memory as written, although they are not. The second call then finds nothing to do and says "all is well". Since 2018, PostgreSQL stops completely in this case, and rebuilds its state from its log when it starts [7]. In 2020, a study showed that three file systems of Linux behaved in this way, and that none of five widely used stores, from Redis to PostgreSQL, was safe against all such failures [8].

What does `slotd` do? It never repeats a `settle`. It says that something went wrong, reads again what is there now, and with the next booking writes everything into a *new* file. This costs more work than necessary. For 3,000 bookings, that is a good price for a program that one can understand.

### The other copy

All of this protects against a cut. It does not protect against a drive that dies, a thief, water, or Ana, who deletes the wrong folder. A copy on the same drive helps with nothing of this. A second drive that always contains the same helps only with the first case: it copies the wrong deletion at once.

<figure>
<img src="../figures/fig27-7.svg" width="680" alt="Settling helps against a power cut. A mirror helps against a broken drive. A copy of last night at another place helps against a broken drive, a wrong deletion, and a fire, but loses up to one day.">
<figcaption><b>Figure 27.7</b> What helps against what. No single one of them covers all columns.</figcaption>
</figure>

So there must be a **backup**, a copy from an earlier time, at another place, which the daily programs cannot change. Two questions decide how it has to look:

- *How much may be lost?* One copy each night: up to one day of bookings. This number is called the recovery point objective, RPO.
- *How long may it take until everything works again?* This is the recovery time objective, RTO.

The people of the center can live with one lost day, since most groups remember their bookings. They cannot live with a week. So each night at 3:00, a script copies the file to a computer in the town hall, with the date in its name, and the copies of 30 days stay.

You remember GitLab from Chapter 2, whose daily copies did not exist on the day when they were needed. Nobody had looked. A backup that has never been read back is a hope. Each first Monday of the month, Mina therefore takes the newest copy, starts a `slotd` with it on their own computer, and looks at one day. The first time, it took them 50 minutes, because nobody knew the password of the computer in the town hall. The second time, it took 6.

### Check yourself

1. A program writes `slot 3` into the *existing* file, at the beginning, and settles it. What can be left after a cut?
2. Why must the folder settle, if the file itself has settled?
3. Two drives always contain the same (a mirror). Which of these does it protect against: a broken drive, a power cut in the middle of writing, a fault in `slotd` that writes nonsense, a fire?

<details><summary>Answers</summary>

1. The old beginning, the new one, or, in bad cases, a mixture. If the old file was changed at the place where it stood, there is no old state any more to which one could go back. That is why we write a new one.
2. The name of the file stands in the folder. After a cut, the drive may still have the old folder, in which the name leads to the old file. Nothing is broken, but the booking that was confirmed is gone.
3. Only against the broken drive. Everything else happens on both at the same moment. In a fire, too, if they are in the same room.

</details>

## 27.3 Asking twice

### Three things that silence can mean

Mei pressed "Book", and nothing came back. What has happened?

1. The request has never arrived.
2. The request has arrived, and the booking was not kept.
3. The booking was kept, and only the answer was lost.

From outside, the three look exactly alike. In the first two cases, asking again is right. In the third, it books twice, or, with us, it says "taken".

<figure>
<img src="../figures/fig27-8.svg" width="680" alt="Three cases of silence: the request is lost on the way, the server ends before it has saved, or only the answer is lost. Only in the third case there is a booking.">
<figcaption><b>Figure 27.8</b> Three stories with the same end. The phone hears nothing in each of them. The cross shows where something was lost.</figcaption>
</figure>

There is no way to find out by waiting longer. This was the problem of Section 23.3, and in Section 23.4, design 5 solved it on paper: each wish carries a number, and the server remembers which numbers it has fulfilled.

Tomas builds it. When the page with the form is made, `slotd` puts 16 random digits into a hidden field of it. Whoever sends the form sends the number, too, and whoever sends the same form twice sends the same number twice.

```c
char text[100], key[WISH_SIZE] = ""; const char *number = http_field(r, "wish");
if (remember && *number) {
    wish_key(number, &b, key);
    int done = wish_find(key);
    if (done) {                     /* we have heard this before, so say again what we said */
        snprintf(text, sizeof text, store_find(done) ? "Booked: number %d" : "Number %d has been canceled", done);
        web_say(a, 200, text);
        a->changed = true;          /* nothing is new, but was the last file_save certain? Save again before anybody hears "booked" */
        return;
    }
}
/* Only a new wish must keep the rules of today. */
if (strcmp(day, today) < 0) { web_say(a, 400, "This day is not possible"); return; }
if (!store_new_name(name)) { snprintf(text, sizeof text, "The name of a group has 1 to %d letters", store_name_most()); web_say(a, 400, text); return; }
int id = store_add(&b), length = b.to - b.from, gap;
if (id == STORE_FULL) { web_say(a, 503, "There is no more space"); return; }
if (id != STORE_TAKEN) snprintf(text, sizeof text, "Booked: number %d", id);
else if ((gap = first_gap(room, day, b.from, length)) < 0) snprintf(text, sizeof text, "Sorry, the room is taken");
else snprintf(text, sizeof text, "Sorry, taken. Free: %d:%02d to %d:%02d", gap / 60, gap % 60, (gap + length) / 60, (gap + length) % 60);
web_say(a, id == STORE_TAKEN ? 409 : 200, text);
a->changed = id != STORE_TAKEN;
if (a->changed && *key) (void)wish_add(key, id);    /* file_save writes both, the booking and the wish, in one step */
```

<figure>
<img src="../figures/fig27-9.svg" width="680" alt="Mei sends wish 77. slotd books number 413 and saves the booking and the wish in one step. The answer is lost. Mei sends wish 77 again, and slotd says: Booked, number 413.">
<figcaption><b>Figure 27.9</b> Mei's evening with version 1.5. The second request changes nothing, and gets the answer that belongs to the first one.</figcaption>
</figure>

### Four details that decide

**Together or not at all.** The number of the wish and the booking are saved in *one* step, in the same file. If the booking were saved first, and the number a moment later, a power cut could come in between. Then the booking is there and the number is not, and we have our old problem back, only more rarely, and much harder to find. This is why the file format got a new line, `wish`, and its number is 3 now. The people who plan ahead have again installed first the version that can read it, and switched it on later, as in Section 26.1. And there is again a point of no return: after the first wish in the file, version 1.4 refuses it.

**Nobody hears "booked" before it is certain, not even the second time.** Our first version had a fault here, and a reviewer found it. Suppose that the very last step fails, settling the folder. Mei hears "something went wrong". The new file already has its name, so `slotd` reads it and finds the wish in it. Mei asks again. The wish is known, so the answer is "Booked", at once. But nobody has made it certain in the meantime. If the power fails now, the old folder comes back, and the booking is gone. Now a known wish is saved once more before the answer. The rule "after a yes, the new state" had stood in our test all the time, but the test had never asked twice.

<figure>
<img src="../figures/fig27-10.svg" width="680" alt="Time from left to right: the last step of saving fails, Mei hears that something went wrong, asks again, and hears Booked. Then the power fails, and the booking is gone. The repair saves once more before the second answer.">
<figcaption><b>Figure 27.10</b> The fault of our first version. The second answer relies on something that nobody has made certain. The colored save closes the gap.</figcaption>
</figure>

**The same number, another wish.** Mei goes back to the old page, chooses 20:00 instead of 19:00, and sends it. The number is the same, the wish is not. If the server only looked at the number, it would say "Booked: number 413", and the group would stand in front of a locked door at 20:00. So the key under which the server remembers a wish is made of the number *and* of everything that was asked for.

**When may it forget?** A file that keeps every number forever grows forever. `slotd` keeps the newest 200. With 40 bookings on a busy day, that is five days. Whoever sends a page again after a week can be told "taken", as in the old days. This is a decision, so it stands in `wish.h`, and not only in the head of Tomas.

The big services do the same. If a program asks the payment service Stripe to charge a card, it can send a key along that it has chosen itself. If the answer is lost, it repeats the request with the same key, and the card is charged once [9]. Look for such a key whenever you use somebody else's service for something that costs money.

### Some things may be repeated without a number

"Set the price of the blue room to 12 euros" may arrive five times. "Raise the price by 1 euro" may not. "Cancel booking 413" may, since our numbers are never used again. "Cancel my last booking" may not. So before you build a memory for numbers, look whether you can *say the wish differently*. Name the state that you want, and not the step.

### Check yourself

1. Why does the page get its number when it is made, and not when somebody presses the button?
2. The server saves the number of the wish first, in one step, and then the booking, in a second step. The power fails in between. What does Mei hear when they ask again?
3. Which of these may be repeated without a number: `DELETE /booking/413`, `POST /book`, "add Lou to the group", "send Lou a reminder"?

<details><summary>Answers</summary>

1. If the number were made when the form is sent, by the server, then each request would have a new one, and nothing would be won. It must exist before the first try and stay the same for all tries. A program on the phone could make it, too.
2. "Booked", although there is no booking. This is worse than the other order.
3. The first, since the number 413 is never given to somebody else. Not the second. The third, if a group is a set: Lou is a member or not. Not the fourth: Lou gets two messages.

</details>

## 27.4 When everybody asks again

### Eight hundred who have left already

Now that asking twice is safe, may everybody do it as often as they like? Let us calculate. Our example is larger than the center: a server manages 100 requests per second, and 80 new wishes arrive each second. So it has some room. People wait for one second, then they give up.

For ten seconds, the server does not answer. The requests stand in line in the meantime: 10 · 80 = 800. Then it is healthy again. What happens?

It takes the first one of the line. This person left nine seconds ago, but the server cannot see that. It does the work, and nobody reads the answer. Then the next one. With 100 per second, it needs eight seconds for the 800, and during this time 640 new ones arrive. The line gets shorter by only 20 per second. Only after about 36 seconds is it so short that somebody gets an answer within a second.

This is what happens if nobody asks again. The server was sick for 10 seconds, and the people without an answer for 46.

<figure>
<img src="../figures/fig27-11.svg" width="680" alt="The number of waiting requests grows to 800 within ten seconds, and then falls by 20 per second. It is below 100 only after 36 seconds.">
<figcaption><b>Figure 27.11</b> The line of waiting requests, if nobody asks again. While it is longer than 100, the server works only for people who have left.</figcaption>
</figure>

### The storm

Now all are polite and patient. Whoever hears nothing for one second asks again, three tries in all. Then each wish makes three requests, and instead of 80, 240 per second arrive. The server manages 100. The line grows by 140 per second, *although the server is healthy*. No request is answered in time, so all ask again, so no request is answered in time.

<figure>
<img src="../figures/fig27-12.svg" width="680" alt="Requests per second over two minutes for three rules. If everybody asks again at once, the arriving requests grow far beyond the 100 per second that the server manages, and it fulfills nothing any more. With few tries, a growing pause and a short line it is well again after a second.">
<figcaption><b>Figure 27.12</b> Two minutes, simulated. Gray: requests that arrive per second. Color: wishes that are fulfilled in time. In the middle, the server is healthy again after 20 seconds, but it works only for people who have already left.</figcaption>
</figure>

```text
wishes fulfilled per second   before   at 30 s   at 60 s   at 110 s   well again after   fulfilled of all
never ask again                   80         0        80         80               36 s               62%
ask again at once                 80         0         0          0              never                8%
3 tries, at once                  80         0         0          0              never                8%
3 tries, after 1, 2 s             80         0         0          0              never                8%
the same, a short line            80        80        80         80                1 s               92%
8 tries, with chance, short line  80       100        88         80                1 s              100%

```

Look at the third and fourth row. It does not help to wait for one second and then two before the next try. Pauses move the requests to a later time, but the number stays: three per wish.

Such a state has a name. A **metastable failure** is one that keeps itself alive after its cause is gone [10]. A trigger pushes the system over an edge, here the ten seconds. Then a loop holds it there. It ends only if somebody takes away load. Look at the calculation again to see where the edge lies: with 80 wishes per second, one try each is safe (80 < 100), and three are not (240 > 100). With 30 wishes per second, three tries make 90, so this storm would end by itself, although slowly. The same program is healthy in the morning and cannot recover in the evening.

This happens to the best. In October 2025, a part of AWS failed because names could not be resolved any more (Section 23.6). When this was repaired, at 2:25 at night, another part had to renew its contracts with a very large number of machines. There were so many that a contract expired before the work on it was finished. So the work was put into the line again. In the words of the report, the system was in a "congestive collapse". At 4:14, people began to hold back the incoming work and to start machines again, which emptied the lines. At 5:28, all contracts were there [11].

Lexiang Huang and others collected 22 such failures from 11 organizations. In more than half of them, it was repeated requests that kept the failure alive, and the outages took between 1.5 and 73 hours, most often 4 to 10 [12]. **Evidence: weak.** They looked for this pattern in public reports, so we do not know how frequent it is among all failures. That it exists, and how it works, is well shown, since the authors also built three such failures themselves.

### Four things that help

**Do not wait in a line that is too long.** If 50 requests stand in line, the server needs half a second for them. Whoever comes now still gets an answer in time. If 100 or more stand there, whoever comes now waits for nothing. So the server refuses them at once: "too much to do, please later". This is called **load shedding**. It feels wrong to turn people away. But the server fulfills 80 wishes per second in this way, and none otherwise. In the table, it is the largest single step, from "never" to one second.

**Bring chance into it.** If a thousand phones lose the connection at the same moment, and all wait for exactly one second, they come back at the same moment. The pause must grow, and it must be drawn by chance: between 0 and 1 second, then between 0 and 2, then between 0 and 4. This is called **exponential backoff** with jitter. In simulations of AWS, chance saved much time and many calls. Whether one draws from the full range or waits for at least half of it made little difference for the number of calls, but the full range was much quicker [13].

<figure>
<img src="../figures/fig27-13.svg" width="680" alt="Twenty phones fail at the same moment. Without chance, all come back at 1, 3, and 7 seconds. With chance, they are spread over the time.">
<figcaption><b>Figure 27.13</b> Twenty phones fail at the same moment and try three more times. Above, they come in three blows. Below, the same number of requests is spread out.</figcaption>
</figure>

**Limit the number of repeated requests.** A try per wish is the wrong thing to count. Count for all wishes together: repeated requests may be at most a tenth of all. Then 80 become 89, and not 240, and 89 is still below 100. One lost request is repeated as before. If everything is down, almost nothing is. The program library of AWS works in a similar way: a repetition takes a token out of a jar, and when the jar is empty, only a fixed small number per second is allowed [14].

**Ask again at one place only.** Suppose that five programs stand one behind the other, and each tries three times.

<figure>
<img src="../figures/fig27-14.svg" width="680" alt="Five layers stand one behind the other, and each tries three times. One wish of a person becomes 3, 9, 27, 81, and at the end 243 requests to the sick database.">
<figcaption><b>Figure 27.14</b> The same careful rule in five layers. The numbers above the arrows say how many requests one single wish becomes.</figcaption>
</figure>

3 · 3 · 3 · 3 · 3 = 243, for a database that is already in trouble. The example is from an engineer at AWS [14]. No team has done something foolish. Each has added three tries. Only the sum is foolish, and nobody has seen it. The rule: only one layer asks again, and the others report the failure at once. Which one? The one nearest to the person knows whether somebody is still waiting. But if it asks again, all layers below it do their work a second time. If only the last step is shaky, and the steps before it are expensive, it is better to repeat there.

### How long is "too long"?

A **timeout** is the time after which somebody stops waiting. It belongs to every request that leaves your program. Without one, a slow neighbor is worse than a dead one: a dead one refuses, but a slow one holds on to everything that you have until you are slow, too.

How long should it be? Measure how long answers take on a normal day, and take a value that only one of a thousand exceeds (p99.9, Section 17.2). Shorter, and you repeat work that would have been ready in a moment. Longer, and you wait for something that does not come. And what nobody is waiting for any more should not be started at all: some systems send along until when the answer is needed, and each layer looks at it before it begins.

For `slotd`, Tomas does surprisingly little. At most 60 clients are connected at once, so the line is short, and a person presses the button, not a program. They write the limit into the design notes with the calculation, and leave it at that.

### Check yourself

1. A server manages 500 requests per second. At noon, 200 wishes per second arrive. Up to how many tries per wish can it recover from a short failure?
2. A colleague says: "Our clients wait longer and longer between the tries, so we are safe from storms." What is missing?
3. Why is it better to refuse a request at once than to let it wait for three seconds and refuse it then?

<details><summary>Answers</summary>

1. Two: 2 · 200 = 400 < 500. With three, 600 arrive if none succeeds in time. A shorter line or a limit for repetitions removes the problem.
2. A longer pause moves the requests to a later time. If new wishes keep arriving, the tries of earlier wishes come on top of them. What counts is the number of tries, together with a limit for all, and whether the server sorts out what is too old. And chance is missing: with equal pauses, all come at once.
3. It takes up a place in the line, so others wait longer. The person does not learn anything for three seconds. And if they have a timeout of two seconds, the refusal arrives at nobody, and they have already asked again.

</details>

## 27.5 Smaller, but still there

### Not everything at once

What should a group still be able to do if a part is missing? Mina goes through the parts with Ana, on a sheet of paper.

<figure>
<img src="../figures/fig27-15.svg" width="680" alt="Four parts can fail: the list of free times, the drive, the network of the center, the whole computer. In each case something smaller still works.">
<figcaption><b>Figure 27.15</b> For each part that can fail, something smaller that still works. The last row needs no computer at all. It is the oldest idea on this page.</figcaption>
</figure>

This is **graceful degradation**: the service becomes smaller and does not disappear. It must be decided beforehand, and with the people who need it, since a programmer does not know what is important on a Friday evening. Ana did not think of `slotd` at all. She said: "I print the list for the next day each evening. Then everybody at least gets into their room."

A related question: how many people does *one* fault hit? This is the **blast radius**. If all 30 groups depend on one program, it is 30. A company with a million customers can divide them into 50 cells, each with its own servers and its own data. A broken cell then hits 2%. This does not make failures rarer. There will be more of them, since there are more parts. But no single one is a catastrophe. A canary (Section 26.3) is the same thought, applied to new versions.

### Break it yourself

Back to the chain: notice, switch over, come back. All of these are programs that hardly ever run, and what is never run does not work. The way out is simple and takes courage: let it happen on purpose, on a Tuesday morning, when all are there.

Under the name **chaos engineering**, this became known through Netflix. A program there, Chaos Monkey, chooses servers of the running system by chance and switches them off, but only during working hours, when people can react [15]. The word sounds like destruction. The method is an experiment, as in Section 9.1 [16]:

1. Say what is normal, as something that one can measure: "requests are answered within a second".
2. Suppose that it stays so if *this* happens: a server gone, a slow network, a full drive.
3. Do it, but with a small blast radius, and with a hand on the switch.
4. Compare. If nothing has changed, trust is now justified. If something has, you have found it on a Tuesday, and not on a Friday evening.

Tomas does this for ten minutes. First with a program: at the end of its test, `deploy_test.sh` kills `slotd` with the signal that cannot be refused, and asks after it. A second later it is there again. Then with Ana's permission, on a Wednesday at 10: he pulls out the plug, waits, and puts it back in. After 70 seconds, the page is there. Nobody has touched a key.

Is it worth it? Large companies tell of faults that they have found in this way. I know of no study that compares teams with and without it. **Evidence: opinion.** The reason behind it is strong, though: a way back that has never been used is a guess.

### What a machine may do here

The faults of this chapter are hard to find, because the bad case hardly ever happens by itself. Bogdan Stoica and others examined 70 reports of faults in code that asks again, from eight large programs. About a third asked again in cases in which it could not help, or not where it would have helped. A third had wrong pauses or no end. A third asked again and left something half done from the first try [17].

The existing tests hardly help. About 10% of them run through a place that could ask again, but almost never does anything fail there. So the authors combined two ways. A language model and an ordinary analyzer read the code and said where it asks again, which is hard to see, since it is written differently each time. Then an ordinary program let exactly these places fail, in the tests that were already there. The model and the analyzer also looked for faults alone, without running anything. Together, they reported more than 100 new faults.

<figure>
<img src="../figures/fig27-16.svg" width="680" alt="New faults: 22 were found only by tests with failures on purpose, 20 in both ways, and 67 only by reading.">
<figcaption><b>Figure 27.16</b> The new faults in eight programs, by the way in which they were found. Most were found by only one of the two ways. Reading and running see different things. The reading was done by a language model and an ordinary analyzer.</figcaption>
</figure>

**Evidence: medium.** These are eight programs, all in Java. And there were many false alarms: of 63 reports from the tests, 21 were wrong, and of 139 reports of the model, 60.

This is a good division of labor, and it fits this chapter in general:

- Let a machine *list*: each place where your program waits, repeats, or saves. For each of them, let it ask: what if this fails here? A machine does not get tired at the fortieth place.
- Let a *test* decide which of the answers are true, with a drive or a network that fails on purpose. `power_test.c` has fewer than 80 lines.
- If a machine writes a request to another service, look for four things that are often missing: a timeout, a limit for the tries, chance in the pauses, and a number for the wish.
- What may be lost, what must still work, and how much it may cost are questions for Ana.

Do not let a machine break your running system on its own. An experiment needs somebody who knows what is happening in the building at that moment.

### Limits

The formulas count time, and people count disappointment. Ten minutes on Friday evening are worse than two hours on Monday night, and no availability shows it.

Everything against failures is itself something that can fail. A keeper, a copy, a switch to the copy: more parts, more states, more that nobody has tried. In Gunawi's study, failures in the recovery itself appear again and again. So the simplest thing that is enough is not only cheaper. It is also more reliable. For the center, this was one loop in the keeper, one hidden number, one copy in the town hall, and a printed list.

A week later, on Tuesday, Mei stands in the hall again. The page has loaded slowly, so Mei has pressed three times. It says "Booked: number 431". There is one booking. Ana, however, has a question. On Sunday evening, two groups saw an error for a while, they say, and then it was gone. What was it? Tomas opens the file with the messages of `slotd`. It has 40,000 lines, and none of them has a time.

## Summary

- Availability is time up divided by all time. Coming back sooner counts as much as failing less often, and is usually cheaper.
- A goal like 99.5% gives a budget: 216 minutes in 30 days. Decide beforehand what happens when it is gone.
- Copies help only against what they do not share. The most frequent causes are changes, and both copies get them.
- Test each moment of a power cut with a drive that is a program. Demand: the old state or the new one, and after a "yes", the new one.
- If waiting for the drive fails, do not ask again. Write anew, or stop.
- A backup is only one after it has been read back. Say how much may be lost and how long it may take.
- Silence does not say what has happened. A number for each wish, saved together with its effect, makes it safe to ask twice.
- Repeated requests multiply the load. If tries times wishes is more than the server manages, a short failure can last forever.
- Against storms: short lines, chance, a common limit for repetitions, and only one layer that asks again.
- Decide what still works without each part, and pull the plug yourself while all are there.

## Lab 27. One evening without power

You write the part of a small booking server that must survive: saving, answering, and asking again. A drive that is played by a program loses its power at each step, and a crowd of phones repeats requests as *you* have told them. It takes about 120 minutes. Download [lab-27.zip](https://leorium.com/software-engineering/downloads/lab-27.zip) and run `sh run.sh`. 2 of 12 checks pass before you start.

1. **`keep_save` and `keep_open`** (35 minutes): with the four functions of `drive.h`, after each cut either the old or the new state.
2. **`serve`** (40 minutes): each wish has a number. The same wish gets the same answer, also after a cut, and also if the room has been canceled in the meantime. The same number for another room is another wish. If the drive fails, the memory must say the same as the drive.
3. **`ask_again` and `may_wait`** (25 minutes): after how many seconds does a phone try again, when does it give up, and how long may the line get? The crowd shows whether the server recovers after 15 seconds of silence.
4. **Play** (20 minutes): let the phones ask again at once, but keep your short line. Then take a line without a limit, but with good pauses. Which of the two protects better?

<details><summary>Hints</summary>

- Write down, for each step, what is on the drive if the power fails directly after it. If you find a moment with neither the old nor the new state, the order is wrong.
- A step that reports a failure may have done its work all the same. What do you know after that? How can you find out?
- Change a copy of the state first. When may it take the place of the old one?
- `struct state` has space for 20 wishes. Which one do you forget?
- How long does the last one in a line of 50 wait, if 100 per second are served? How long does the phone wait?

</details>

## Quiz 27

1. A service fails every 10 days on average, and it takes 2 hours to come back. What is its availability? What would you get if it came back after 10 minutes?
2. The goal is 99.9% in 30 days. On the third day, the service was down for 40 minutes. What is left, and what does the team do now?
3. Two drives contain the same data. Each fails in 3% of all years. Why is the probability of losing both in a year not simply 0.03 · 0.03?
4. A program writes a new file, renames it, and then settles it. Which state can a power cut leave behind?
5. Why was it wrong to repeat a failed `fsync`?
6. Explain to a colleague why "nothing came back" and "it did not work" are different things.
7. Find the mistake: "We save the booking, answer the phone, and then save the number of the wish in the background, so that it is faster."
8. 60 wishes per second, a server for 150, four tries per wish. Can a short failure last forever? What is the smallest change that prevents it?
9. A server refuses requests, although it has enough memory for a longer line. Why could that be right?
10. Four layers try twice each. How many requests can one wish become at the end? Which layer should ask again?
11. A team wants to switch off a server in the running system on Friday at 17:00, "to be close to reality". What do you propose?
12. An agent has written a function that sends an order to a supplier, and repeats it up to five times if there is no answer. Which three questions do you ask first?

<details><summary>Answers</summary>

1. 10 days are 240 hours: 240 / 242 = 99.17%. With 10 minutes: 240 / 240.17 = 99.93%.

2. 0.1% of 43,200 minutes are 43.2 minutes, so 3.2 are left for 27 days. The team works on what caused the failure, brings out only urgent repairs, and does not take risks until the service meets its goal again.

3. Because they are not independent: the same age and series, the same power supply, the same room, the same program that writes nonsense. Also, after the first failure, the second one must hold out while its contents are copied, with much more work than usual.

4. The new name may be there, and the contents not yet: an empty or half file, and the old one is gone. First settle, then rename.

5. After the failure, the system marked the data in memory as written. The second call had nothing to do any more and reported success, although the data had never reached the drive.

6. If nothing came back, the work may have been done, and only the answer was lost. "It did not work" is something that one *knows*, for example because the server has said so. After silence, one may only repeat what is safe to repeat.

7. Between the two steps, the power can fail, or the program can end. Then the booking is there and its number is not, and the repeated wish is refused or fulfilled twice. Both belong in one step, before the answer.

8. Yes. 4 · 60 = 240 > 150. With two tries, it is 120 < 150. A limit for all repetitions together or a short line helps, too, and keeps the four tries for single losses.

9. Because the people at the end of a longer line would not wait so long. The server would work for people who have left, and those who come now would not get an answer, either.

10. 2 · 2 · 2 · 2 = 16. Only one. Often it is the one nearest to the person, since it knows whether somebody is still waiting. If the work of the upper layers is expensive and only the lowest one fails now and then, it is the one directly above it.

11. Tuesday morning, when all are there. First say what should stay normal, begin with a small part, and have a hand on the switch. If this has worked a few times, one can think about less comfortable moments.

12. Does the order carry a number, so that the supplier recognizes the second one? How long does it wait, and by which rule do the pauses grow, with chance? In which cases does it repeat at all: silence, or also "this article does not exist"? Good fourth question: what happens after the fifth try, and who learns of it?

If you missed question 1, 2, or 3, reread Section 27.1. For questions 4 and 5, reread Section 27.2, for questions 6, 7, and 12, Section 27.3, for questions 8, 9, and 10, Section 27.4, and for question 11, Section 27.5.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| reliability | 可靠性 | availability | 可用性 |
| mean time to repair | 平均修復時間 | common cause | 共同原因 |
| backup | 備份 | recovery time objective | 復原時間目標 |
| timeout | 逾時 | exponential backoff | 指數退避 |
| load shedding | 卸除負載 | metastable failure | 亞穩態故障 |
| graceful degradation | 優雅降級 | chaos engineering | 混沌工程 |

## References

1. S. Thurgood, ["Example Error Budget Policy"](https://sre.google/workbook/error-budget-policy/), in *The Site Reliability Workbook*, 2018.
2. C. Jones, J. Wilkes, and N. Murphy, ["Service Level Objectives"](https://sre.google/sre-book/service-level-objectives/), in *Site Reliability Engineering*, 2016. The planned failure stands in a box by M. Alvidrez.
3. B. Schroeder and G. A. Gibson, ["Disk Failures in the Real World: What Does an MTTF of 1,000,000 Hours Mean to You?"](https://www.usenix.org/legacy/events/fast07/tech/schroeder/schroeder.pdf), FAST 2007.
4. J. Gray, ["Why Do Computers Stop and What Can Be Done About It?"](https://jimgray.azurewebsites.net/papers/TandemTR85.7_WhyDoComputersStop.pdf), Tandem Technical Report 85.7, 1985.
5. H. S. Gunawi and others, ["Why Does the Cloud Stop Computing? Lessons from Hundreds of Service Outages"](https://ucare.cs.uchicago.edu/pdf/socc16-cos.pdf), SoCC 2016.
6. T. S. Pillai and others, ["All File Systems Are Not Created Equal: On the Complexity of Crafting Crash-Consistent Applications"](https://www.usenix.org/system/files/conference/osdi14/osdi14-paper-pillai.pdf), OSDI 2014.
7. PostgreSQL Wiki, ["Fsync Errors"](https://wiki.postgresql.org/wiki/Fsync_Errors), read in December 2026.
8. A. Rebello and others, ["Can Applications Recover from fsync Failures?"](https://www.usenix.org/system/files/atc20-rebello.pdf), USENIX ATC 2020.
9. B. Leach, ["Designing robust and predictable APIs with idempotency"](https://stripe.com/blog/idempotency), Stripe, February 22, 2017.
10. N. Bronson, A. Aghayev, A. Charapko, and T. Zhu, ["Metastable Failures in Distributed Systems"](https://sigops.org/s/conferences/hotos/2021/papers/hotos21-s11-bronson.pdf), HotOS 2021.
11. Amazon Web Services, ["Summary of the Amazon DynamoDB Service Disruption in the Northern Virginia (US-EAST-1) Region"](https://aws.amazon.com/message/101925/), October 2025.
12. L. Huang and others, ["Metastable Failures in the Wild"](https://www.usenix.org/system/files/osdi22-huang-lexiang.pdf), OSDI 2022.
13. M. Brooker, ["Exponential Backoff And Jitter"](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/), AWS Architecture Blog, March 4, 2015.
14. M. Brooker, ["Timeouts, retries, and backoff with jitter"](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/), Amazon Builders' Library, read in December 2026.
15. A. Basiri and others, ["Chaos Engineering"](https://arxiv.org/abs/1702.05843), *IEEE Software*, 2016.
16. ["Principles of Chaos Engineering"](https://principlesofchaos.org/), last changed in March 2019.
17. B. A. Stoica and others, ["If At First You Don't Succeed, Try, Try, Again...? Insights and LLM-informed Tooling for Detecting Retry Bugs in Software Systems"](https://par.nsf.gov/servlets/purl/10634705), SOSP 2024.
