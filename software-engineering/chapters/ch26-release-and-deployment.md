# Chapter 26. Release and deployment

The gate is green. Names in `slot` may now have 63 letters, and the choir from Taiwan can finally be written down. Mina wants to install the new version. Two programs use the file with the bookings: `slotd`, which serves the phones, and `slot` on Ana's desk. The two are installed in two places, and both work with the same file.

"Let us try it with a copy first," says Tomas. Mina builds the new `slot`, allows long names, and books the choir. Then she starts the *old* `slot`, as Ana would do it:

```text
$ slot list 2027-09-03
bookings.txt, line 3: this name is too long
Nothing is changed.
```

The old program is right. It refuses what it does not understand, as we wanted it in Chapter 20. But one single booking with a long name, made on a phone, and Ana can do nothing at her desk any more. She cannot even *look*.

And it would be worse on the way back. Say that the new `slotd` has a fault, and Mina installs the old one again. It does not start. The file contains a long name.

So the new program is ready, tested, and right, and nobody can use it yet. Between "it works" and "people use it" lies a part of our work that can fail like any other. In 2024, a small file with rules, sent to everybody at the same moment, stopped 8.5 million computers. We will come to it.

By the end you should be able to:

- tell apart three moments: merged, deployed, and released;
- plan the steps of a change so that each one can be taken back;
- replace a running program without losing a request;
- let a few people try a new version first, and decide with numbers whether it goes on;
- use switches, and get rid of them again;
- say what the evidence knows about releasing often.

You need changes in small steps (Section 20.3), the gate (Section 25.4), and a little probability: averages, and how far numbers scatter around them.

## 26.1 Three different moments

### Merged, deployed, released

People say "it is done" and mean different things. Three words help.

- **Merged**: the change is in the common branch.
- **Deployed**: the new program runs on the computers where it is needed. To **deploy** means to bring it there.
- **Released**: people can use the new feature.

Most teams of the past did the last two at once. The new version was installed, and everything in it was there for everybody. But the two have different dangers, so it pays to separate them. Deploying asks: does this program run here at all, with real data? Releasing asks: is this feature good for people?

Mina separates them with a **switch**, also called a *feature flag*: a question in the program whose answer can be changed while it runs. Beside the bookings lies a small file, `switches.txt`. A feature is on if its name stands there.

```c
#include <stdio.h>
#include <string.h>
#include "switches.h"

bool switch_on(const char *name) {
    FILE *f = fopen("switches.txt", "r"); char line[100]; bool on = false;
    if (!f) return false;               /* no file: everything is off */
    while (!on && fgets(line, sizeof line, f)) { line[strcspn(line, "\r\n")] = 0; on = strcmp(line, name) == 0; }
    fclose(f);
    return on;
}

```

New code may ask `switch_on("long-names")`. If the file is not there, everything is off. This is the safe side: whoever installs the new version gets the old behavior.

<figure>
<img src="../figures/fig26-1.svg" width="680" alt="Three moments of a change: on August 30 it is merged, on September 1 the new program runs on both computers, on September 10 the switch is turned on and groups can use long names.">
<figcaption><b>Figure 26.1</b> Three moments of one change. The further it has come, the more people notice it. Going back is quick in each case, because the steps are separate.</figcaption>
</figure>

### The right order

Which question exactly does the switch answer? Not "is a name with 63 letters all right?". If the answer to that were no, the new version would refuse a file as the old one does. There are two rules, not one:

```c
/* Can it be kept as the name of a group? 1 to 63 letters or signs, with spaces only between them, and no other kind of space.
   This is the rule for names that are in the file already. */
bool store_name(const char *text);

/* The rule for new names. They may be long only if long names are allowed, and at the beginning they are not. */
void store_allow_long(bool yes);
int store_name_most(void);              /* the most letters of a new name: 31 or 63 */
bool store_new_name(const char *text);
```

*Reading* long names is allowed from the first day on. *Writing* new ones must wait until everybody can read them. You know this from Section 20.3: first make the new thing possible everywhere, then use it. So the plan has four states, and the order matters.

<figure>
<img src="../figures/fig26-2.svg" width="680" alt="Four states of the change. Both old: works. Desk new and slotd old: works. Both new with the switch off: works. Desk old and the switch on: the old slot refuses the file.">
<figcaption><b>Figure 26.2</b> The plan. The states 1 to 4 all work, and from 4 one can go back to 3, and from 3 to 2. The state in the last line must never happen: the switch is on while the old <code>slot</code> is still on the desk.</figcaption>
</figure>

A plan is not finished before it says how to go back. From state 3, one installs the old version again. From state 4, one turns the switch off. Nobody can write a new long name now, and the ones in the file can still be read. But the way back to version 1.3.3 is closed as soon as *one* long name is in the file. There is nearly always such a point of no return, mostly when new data has been written. You cannot avoid it. But you should know where it is, and go beyond it as late as possible, after everything else has proved itself. Mina waits for nine days.

In state 3, she tries the way back once, on a quiet morning. It is good that she does. The new tools of the next section do not know version 1.3.3, and it does not know them. So this one step back must be done by hand, with a pause of a few seconds. She writes the four commands into the plan.

### Which version is it?

When something goes wrong, the first question is: which version runs there? A program should be able to say it. Version 1.4 has a new page and a new command for this:

```text
$ curl -s http://127.0.0.1:8080/health | grep -o '<h1>[^<]*'
<h1>slotd 1.4 is well
$ slot version
slot 1.4
```

The number comes from a file `VERSION` in the repository, and the Makefile gives it to the compiler. It cannot be the number of the commit, since a commit cannot contain its own fingerprint. The connection goes the other way. A **tag** in Git, a name for one commit, says: `v1.4` is this commit. A tag can be moved, but a published one never should be. `git describe --tags` prints the last tag and how many commits you are after it. Some teams let their build server write the commit into the program, from outside.

And one more rule. *What was tested is what gets installed.* One file goes to every computer. Whoever builds anew for each place may have tested one program and installed another. So the best way is to keep the files that the gate has tested, and to install these. Ours is too simple for that: it throws its two builds away. But it has shown that two builds in different folders give the same bits (Section 25.3), so for our few computers, one more build is a small risk.

<figure>
<img src="../figures/fig26-3.svg" width="680" alt="A commit has the tag v1.4. The gate builds it twice and compares the bits. The same build goes to the server and to Ana's desk, and each of them can say its version.">
<figcaption><b>Figure 26.3</b> One commit, one build for all places. The program says its number, so one can ask each place what is there.</figcaption>
</figure>

### Check yourself

1. A program for phones is finished and is in the store. The team can decide each day whether the new search is shown. Which of the three words fits for the program, and which for the search?
2. Version 2 of a program calls a field `group`, and version 1 calls it `name`. Both versions run at the same time for some days. Give the steps.

<details><summary>Answers</summary>

1. The program is deployed (more precisely, it can be: people install it when they like). The search is released as soon as the switch is on.
2. First a version that reads both names and writes `name`. When it runs everywhere, one that writes `group`, or a switch for it. When no data with `name` is left and nobody wants to go back beyond this point, a version that knows only `group`.

</details>

## 26.2 Changing the wheel while driving

### A closed door

To install a new `slotd`, Mina stops the old one and starts the new one. In between, nobody is there. How bad is this? We let a program ask `slotd` every 50 milliseconds, 200 times, and changed the version during that time, as quickly as a human being can: stop, one second, start.

```text
stop, wait 1 second, start: 200 requests, 19 without an answer
with the keeper:            200 requests, 0 without an answer
```

19 requests, about one second. For thirty groups, this is nothing. But for somebody who has just pressed "Book", it is an error page and the question whether the booking exists. And for a large shop with 1,000 requests per second it is a thousand people, each time. The usual way out used to be the night: "Our service is not available on Sunday from 2 to 5." If it hurts, one does it rarely, and then with many changes at once. You know from Section 25.4 where that leads.

### Who holds the door?

A server opens a *socket*, says at which port it wants to listen, and takes one connection after the other. If the program ends, the system closes its sockets, and the door is locked. So the door must belong to somebody who stays. This is the second line of the experiment. Version 1.4 has a small program, `keeper`. It opens the door and starts `slotd`, which inherits the open socket:

```c
/* Starts the version whose folder stands in `current`. The child gets everything that is open, so the door, too. */
static pid_t start(char *port) {
    char folder[900] = "", program[1000]; FILE *f = fopen("current", "r");
    if (f) { if (!fgets(folder, sizeof folder, f)) folder[0] = 0; fclose(f); }
    folder[strcspn(folder, "\n")] = 0;
    snprintf(program, sizeof program, "%s/slotd", folder);
    pid_t child = fork();
    if (child == 0) { sigprocmask(SIG_SETMASK, &normal, NULL); execl(program, "slotd", port, (char *)NULL); perror(program); _exit(127); }
    return child;
}
```

If a new version is to come, the keeper asks the old `slotd` to end. It takes no new clients any more, but those who are already inside get their answer. This is called **draining**. Then the keeper starts the new one. In the meantime, the system lets new connections wait in line at the open door. They notice only that this answer takes a little longer.

Draining needs a limit. Somebody may have opened a connection and say nothing. So an old `slotd` waits for at most about two seconds, and if it does not end at all, the keeper ends it after four.

<figure>
<img src="../figures/fig26-4.svg" width="680" alt="Above: without a keeper, the door is closed between the end of the old slotd and the start of the new one, and 19 of 200 requests get no answer. Below: the keeper holds the door, requests wait in line, none is lost.">
<figcaption><b>Figure 26.4</b> Above, the door is closed between the two programs. Below, the keeper holds it open, and the system puts the requests in line. Not to scale: by hand it took more than a second, with the keeper much less.</figcaption>
</figure>

The idea is old. On Unix systems of the 1980s, a program called `inetd` held the doors of many small servers and started each one when somebody knocked. On today's Linux systems, `systemd` can do it, and the article that introduced it there explains the advantage that we use: if a service is started again, the socket stays, and nothing is lost [1]. You do not need to write such a keeper yourself for real work. But now you know what it does.

### The way back belongs to it

What if the new version does not even start? The script that installs it must expect this.

```sh
#!/bin/sh
# deploy.sh FOLDER PORT: replaces the running slotd by the one in FOLDER. If the new one is not well, the old one comes back.
# Runs in the folder with the bookings, where also the keeper runs. The folder of the old version stays where it is.
new=$1; port=$2; old=$(cat current) && want=$(cat "$new/VERSION") && had=$(cat "$old/VERSION") || exit 1
use() { echo "$1" > current.new && mv current.new current && kill -HUP "$(cat keeper.pid)"; }
well() {    # is this version there? Up to 8 questions, one per second
    for i in 1 2 3 4 5 6 7 8; do
        curl -s -m 1 "http://127.0.0.1:$port/health" | grep -q "slotd $1 is well" && return 0
        sleep 1
    done
    return 1
}
use "$new"; well "$want" && { echo "slotd $want is there"; exit 0; }
echo "slotd $want is not well, back to $had"
use "$old"; well "$had" || echo "slotd $had is not well, either. Somebody must look at once."
exit 1

```

It does not ask whether the new program *runs*. It asks the new one a question, at the front door, and wants to hear the right version in the answer. This is a **health check**. If the answer does not come within eight tries, the old version comes back, and it is asked, too. That is why its folder has not been touched. Going back does not need a compiler, or a network, or a person who remembers a command.

The test for this script starts a real keeper and replaces the version three times while 60 people book, one after the other. All 60 bookings are confirmed, and all 60 are in the file. Then it installs two sick versions. One ends at once. The other one runs, answers nothing, and does not want to end. Both times, the old one must come back. Nobody should use the way back for the first time on the day on which it is needed.

Our first test was worse, and a reviewer showed it with one stroke. It replaced version 1.4 with a copy of version 1.4. When the reviewer deleted the line in `deploy.sh` that tells the keeper to change anything, the test stayed green. Now the second version has another number, and after each step the test asks which one is there. The same reviewer found that a connection that says nothing could make a good version look sick. So there is one in the test now.

And if `slotd` ends by itself, in the middle of the night? The keeper of version 1.4 notes it and does nothing. The door is open, nobody stands behind it, and people wait in vain. Chapter 27 repairs this.

### With many servers

Large services run on many computers. In front stands a **load balancer**, a program that gives each request to one of them. Now nobody needs to hold a door. The balancer simply does not send anything to a computer that is being changed. Three ways are common, and they can be combined.

<figure>
<img src="../figures/fig26-5.svg" width="680" alt="Three ways to replace eight servers. Rolling: a few at a time. Blue and green: a second complete set, then the switch of all traffic. Canary: one server with the new version, compared with the others.">
<figcaption><b>Figure 26.5</b> Three ways to replace eight servers. In all three, old and new exist at the same time, so they must be able to live with the same data.</figcaption>
</figure>

- **Rolling**: a few computers after the others. It needs no extra computers. The way back takes as long as the way there.
- **Blue and green**: two complete sets [2]. One serves, and the other one gets the new version. Then all requests are sent there at once. The way back is one command. The price is double the computers, at least for an hour. And the data usually exists only once, for both.
- **Canary**: one or a few get the new version, and somebody compares. The name comes from the birds that miners took with them. They noticed bad air earlier than the people. The next section is about it.

### Check yourself

1. A script installs a new version and then looks whether the process exists. Name a fault that it does not notice.
2. With blue and green: at 10:00 all requests go to green. At 10:20 you go back to blue. What can have happened to a booking of 10:10?

<details><summary>Answers</summary>

1. The program runs, but it cannot open the file with the bookings, or listens at the wrong port, or answers every request with an error. Or it is still the old one.
2. If both use the same data, blue sees it, provided that it can read what green has written. If each has its own data, the booking is gone, or somebody must bring it over.

</details>

## 26.3 First a few, then all

### 78 minutes

The company CrowdStrike sells a program that watches computers and looks for attacks. It sits deep in Windows and starts with the system. New attacks appear each day, so the company also sends small files with rules, several times a day, without a new version of the program.

At 04:09 UTC on July 19, 2024, it sent such a file to all customers. Computers that received it crashed, and many crashed again when they started, since the file was still there. At 05:27, the company took the file back. For the computers that had already loaded it, this did not help. Somebody had to go there. Microsoft estimated 8.5 million of them, less than one percent of all Windows computers. But they stood in airports, hospitals, and banks [3].

The company published an analysis [4]. The fault itself could be from the first chapters of this book. A new kind of rule had 21 fields, and the program that applied them handed over only 20 values. As long as every rule accepted anything in the last field, nobody looked there. The new rule looked, and read beyond the end of an array.

<figure>
<img src="../figures/fig26-6.svg" width="680" alt="The program gives 20 values. The new rule looks at the 21st, which does not exist. Below: the update was sent to everybody at 04:09, and taken back at 05:27, 78 minutes later.">
<figcaption><b>Figure 26.6</b> The fault, and how it spread. A read behind the end of an array is a small thing. It became a large one because everybody got it in the same 78 minutes.</figcaption>
</figure>

There were tests, and there was a program that checked such files. It had a wrong idea of the 21st field, too. Earlier files of this kind had worked, so there was trust. And one thing was missing. New versions of the *program* were brought out in stages, and customers could choose to stay one or two versions behind. For the files with rules, neither was true. They were data, and not a new program. Among the measures that the company has announced are both: stages, beginning with a canary, and a choice for the customers [5].

Two lessons. A file with settings or rules can stop a program as well as new code can. It needs the same care. And tests cannot promise that nothing is wrong (Section 7.1). So a careful team asks a second question: if it is wrong, *how many people notice it, and for how long?* The number of people who can be hit is often called the **blast radius**.

### A stage without a look

But stages alone are not enough. You know the best example already. In Chapter 1, the trading company Knight Capital brought its new program to the servers *in stages*, a few on each day, over several days [6]. It is easy to overlook in the report. Seven of eight servers got it. Nobody looked, and there was no list that somebody had to check. The faults on the eighth one came to light when the first real order arrived.

A stage is a question. *Is the new version as good as the old one?* If nobody waits for the answer, it is only a slow way to do everything at once.

For `slot` we have thirty groups. For the numbers we need a bigger service. So let us imagine that thousands of places use `slotd`. Together they send 600 requests per minute. The old version answers one in 200 with an error, 0.5%, since networks and people are as they are. The new version gets 5% of the requests, so 30 per minute.

### Compare side by side

It is tempting to look at the errors yesterday and today. But today is Monday, yesterday was Sunday, and at noon some network had a problem. So one compares both versions *in the same minutes*, with requests of the same kind [7]. If the network is bad, it is bad for both.

After one hour, the new version has served 1,800 requests. We expect 9 errors. We see 12. Is it worse?

No. Chance alone gives 12 or more in about one of five hours. The usual scatter of such a number is about its square root: 9 ± 3. For two groups, one divides the difference of the two rates by its usual scatter, and gets a number *z*. If both versions are equally good, z is mostly between −2 and 2.

> With bad errors among n requests of the new version, and bad′ among n′ of the old one, let p be the share of errors in both together. Then z = (bad/n − bad′/n′) / √(p · (1 − p) · (1/n + 1/n′)).

"z above 2" sounds like a good alarm. If we look once, after an hour, it is wrong on about 2 or 3% of the days. But who looks only once? A script looks every minute. We simulated 4,000 days on which the new version was *exactly as good* as the old one:

```text
A good version is stopped by mistake, within one hour:
  one look, limit 2                  2.8% of the days
  a look each minute, limit 2       24.7% of the days
  a look each minute, limit 4        2.3% of the days
  the same, and at least 5 errors    0.6% of the days

A bad version, with a look each minute, limit 4, at least 5 errors:
  errors   stopped within one hour   minutes (middle)   requests with an error (average)
      1%                  31%                                      15.0
      2%                 100%                  12                   9.3
      3%                 100%                   6                   6.9
     10%                 100%                   2                   6.5
     50%                 100%                   1                  14.9

```

Each look is one more chance to be wrong. With 60 looks, a good version is stopped on one day of four. This trap is known as **peeking**, and it also catches people who compare two designs of a web page and stop "as soon as the result is clear" [8].

<figure>
<img src="../figures/fig26-7.svg" width="680" alt="How often a good version is stopped by mistake within an hour: one look with limit 2: 2.8 percent. A look each minute with limit 2: 24.7. With limit 4 and at least 5 errors: 0.6.">
<figcaption><b>Figure 26.7</b> A good version is stopped by mistake: the share of the days. It is the same limit in the first two lines. Only the number of looks is different.</figcaption>
</figure>

There is good mathematics for tests that may be looked at all the time [8]. For a canary, a simple cure is often enough: a higher limit, 4 instead of 2, and a smallest number of errors, so that two unlucky requests do not stop a release.

Now read the lower half of the table. The high limit costs little when a version is really bad. At 3% errors, the alarm comes after about 6 minutes, and by then about 7 requests have failed. Had we given the version to everybody at once, it would have been 18 *per minute*. But the first line is important, too. A version with twice as many errors as before, 1% instead of 0.5%, is noticed within the hour only on every third day. A canary finds large faults quickly. For small ones, it needs more time or more requests. Some faults it never finds: a memory leak that needs three days, a wrong invoice at the end of the month, a feature that only a few people use.

So a typical plan goes in stages: 5%, 25%, 50%, 100%, and each lasts long enough. At Facebook, a new version of the website goes to the employees first, then to 2% of the servers, then to all, within a few hours. In each stage, alarms can stop it [9].

### Who are the 5%?

The simplest way is to throw dice for each request. But then Lou sees the new page, and after the next click the old one. So one chooses *groups* or people, not requests, and the same one always gets the same answer.

Must one keep a list? No, a calculation is enough. Take the name of the feature and the number of the group, calculate a fingerprint from both, and take it modulo 100. This is the *place* of the group, 0 to 99. The feature is on if the place is smaller than the percentage.

<figure>
<img src="../figures/fig26-8.svg" width="680" alt="One hundred places. For the feature long names, the places 0 to 4 are the first stage, 0 to 24 the second, 0 to 49 the third, and then all. Whoever is in a stage is in all later ones.">
<figcaption><b>Figure 26.8</b> Places for the feature "long-names". If the percentage grows, groups are added and nobody is taken away. Group 3 has it from the second stage on, and group 4 from the last.</figcaption>
</figure>

Why is the name of the feature in it? Without it, the same groups would be the first for *every* feature. They would suffer from each fault, and in each comparison they would be the special ones. With it, group 3 has the place 13 for long names, but 89 for a new calendar.

Often the first stage is not chosen by chance at all: the team itself, then people who have asked for it. They are patient, and they complain in words. But they are not typical. What works for them can still be wrong for the others.

### Check yourself

1. The canary has 40 errors in 1,000 requests, and the old version 700 in 19,000 during the same time. Calculate z. What do you do?
2. A new version is much faster, so impatient people do not press the button twice any more. The old version gets 30 requests per group and day, and the new one 20. Can you still compare the errors per request?

<details><summary>Answers</summary>

1. p = 740 / 20,000 = 0.037. The scatter is √(0.037 · 0.963 · (1/1,000 + 1/19,000)) ≈ 0.0061. The difference is 0.040 − 0.0368 = 0.0032. So z ≈ 0.5. The new version is not to blame. But 3.7% errors in *both* are an incident, and somebody should look at it now.
2. Carefully. If the double requests were always good ones, their absence alone makes the share of the errors rise. Errors per group and day would be a better measure here. One should choose the measure before the first look.

</details>

## 26.4 Switches, and what they cost

### Four kinds

Switches are useful for more than one thing. Pete Hodgson has sorted them [10]:

| kind | question | lives |
|---|---|---|
| release | is this feature finished? | days or weeks |
| experiment | which of two designs works better? | until the numbers are in |
| operation | should we leave this out, since the load is too high? | mostly weeks; a few stay for emergencies |
| permission | has this customer paid for it? | as long as the product |

With release switches, a team can merge unfinished work each day (Section 10.6), since nobody sees it. Flickr, a website for photos, described this in 2009 [11]: no branches, everything goes into one line, and this line is brought to the servers several times a day. What is not finished is behind a flag.

At Facebook, many changes also start behind such a switch. If something is wrong, somebody turns it off, which is much faster than any new version [9].

### The bill

A switch is an `if`, and each `if` doubles the number of ways through the program. With 1 switch, there are 2 programs to be tested. With 10, there are 2¹⁰ = 1,024. Nobody tests them all. In practice one tests three: everything as it is today, everything as it will be tomorrow, and everything off.

And old switches are dangerous. It was a switch that hit Knight Capital. The new program used a flag again that had once turned on an old function. The old function was still in the code, nine years after its last use [6]. So three rules:

- Each release switch has an owner and a day on which it must be gone. Ours stand in `switches.h`: "long-names, Mina, October 15, 2027".
- To remove it is part of the feature. The feature is not finished before that.
- Never use a name again.

Mina has already written the change that takes it out. It waits.

### Data that must move

One kind of change has no switch: the shape of large data. If a table with 100 million rows gets a new column that must be filled, this takes hours, and during these hours the program must go on. The way is the one from Section 20.3, once more with other words. Add the new column, empty. Install a program that writes both. Fill the old rows in small portions, in the background. Compare. Read from the new one. Much later, remove the old one. It is six steps instead of one, over weeks, and each can be stopped.

<figure>
<img src="../figures/fig26-9.svg" width="680" alt="Six steps for a new column. The old column is written until step 5. The new one is written from step 2 on, filled in step 3, compared in step 4, and read from step 5.">
<figcaption><b>Figure 26.9</b> A new column in a large table. Until the fifth step, the old column is complete, so one can always go back.</figcaption>
</figure>

### Keeping the trunk green

All this assumes that the common branch can be deployed at any time. In a large team, this is hard. Remember Tomas and Mina in Chapter 10: both changes had passed all tests, and together they were wrong. A company with thousands of changes per day has this problem all the time. Uber measured it: if two changes touch related parts at the same time, there is a real conflict in 5% of the cases. With 16 of them, it is 40% [12]. **Evidence: medium.** This is one company with one very large repository, and it was measured there over a long time.

The answer is the merge queue. A program puts the changes in line and tests each together with *all before it*. Only what passes gets into the trunk.

<figure>
<img src="../figures/fig26-10.svg" width="680" alt="A merge queue. Three changes stand in line. Each is tested on top of those before it. The second fails and leaves the line, and the third is tested again without it.">
<figcaption><b>Figure 26.10</b> A merge queue. To save time, it tests several states at once and hopes that all will pass. When B fails, the test with B in it was in vain, and C is tested again.</figcaption>
</figure>

Without testing in advance, a queue would be slow. If the gate takes 30 minutes, only 48 changes per day get through one by one. So the queue guesses. It starts the tests for A, for A+B, and for A+B+C at the same time. As long as all pass, this is as fast as if each were alone. A fault costs time for everybody behind it. This is one more reason for small changes, and for tests that do not fail by chance.

### Check yourself

1. A gate takes 12 minutes. How many changes per day can a queue handle that tests one after the other? And if it tests four states at once and all pass?
2. In a program you find `if (switch_on("new-prices-2"))`. Nobody knows who made it, and it is on for everybody. What do you do?

<details><summary>Answers</summary>

1. 24 · 60 / 12 = 120 per day. With four at once, up to 480.
2. Look into the history (Section 10.5): who, when, what for? Make sure that it is really on everywhere, for example by counting in a log for a week how often the other way is taken. Then remove the question and the dead code in one small change of its own.

</details>

## 26.5 How often?

### From the year to the hour

**A box in a shop.** When programs were sold on disks, a release was an event of a year. A fault stayed with the customers. So there was a long phase of testing before it, a "code freeze", and people who did nothing else.

**The release train.** The web made it possible to send updates to everybody. In 2010, Chrome began to bring out a new version every six weeks. In 2011, Firefox changed from about a year to six weeks. The date is fixed, and the content is not. What is not finished waits for the next train. This takes the pressure out of the last week, since the next one comes soon. Chrome went to four weeks in 2021 and to two in September 2026 [13].

**DevOps.** In many companies, one department wrote programs (development) and another one ran them (operations). The first was praised for changes, and the second for the absence of trouble. So they fought. In June 2009, John Allspaw and Paul Hammond of Flickr gave a talk with the title "10+ Deploys Per Day: Dev and Ops Cooperation at Flickr" [14]. In the same autumn, the first conference with the name DevOpsDays took place in Ghent in Belgium. The idea: the people who write a program also carry the responsibility for its running, with common tools, common numbers, and the same telephone that rings at night.

**Continuous delivery** means that each change that has passed the gate *could* go to the users, and a human being decides when. With **continuous deployment**, it goes there by itself. Until 2016, Facebook's website got three small versions per day, with 500 to 700 changes that somebody had chosen for it. Everything else came once a week, sometimes 10,000 changes together. Then this did not work any more. By April 2017, everything had moved to the new way: every few hours, tens to hundreds of changes go out directly from the common branch [9].

<figure>
<img src="../figures/fig26-11.svg" width="680" alt="Days between two releases, on a scale by powers of ten. Firefox before 2011: about a year. Chrome 2010: six weeks, 2021: four weeks, 2026: two weeks. facebook.com: most changes weekly until 2016, then every few hours.">
<figcaption><b>Figure 26.11</b> The time between two releases. Each mark to the right is about four to ten times shorter. A browser that must be installed on a billion devices cannot go as far as a website.</figcaption>
</figure>

### Is it better?

The reasons for small, frequent releases sound good. Fewer pairs of changes collide. If something breaks, few changes are suspects. And what is done daily gets a script. But has it been measured?

**Browsers.** A study compared versions of Firefox before and after 2011 [15]. With the short cycle, there were not significantly more faults after a release, for the same time. Faults were repaired faster. But a smaller part of the known faults was repaired before the next version, and people met faults earlier: the program ran for a shorter time before a crash. **Evidence: weak.** It is one project, and much else changed in that year.

**Facebook.** From 2008 to 2014, the number of developers there grew by a factor of more than 20, and the code by 50. The lines per developer that went into operation stayed about the same [16]. That is remarkable, since in most stories of large projects this number falls. Half of the authors work at the companies about which they write, and all say themselves that they cannot name the cause. **Evidence: weak.**

**Surveys.** Since 2014, the group DORA, today at Google, has asked thousands of people each year how their teams deliver. It now uses five measures [17]:

| measure | question |
|---|---|
| change lead time | how long from the commit to the users? |
| deployment frequency | how often? |
| failed deployment recovery time | how long until a bad one is repaired? |
| change fail rate | how many deployments need a repair at once? |
| deployment rework rate | how many were not planned, but a consequence of an incident? |

Its most famous result: speed and stability do not exclude each other. Teams that are good at the first three are often good at the others, too. **Evidence: weak.** People report about themselves. And if good teams release often, this does not tell us that releasing often makes a team good. Perhaps good tests make both possible.

What follows? The mechanism is convincing, and the few studies show no disaster, but also a price. And nobody has shown that a team gets better by pressing the button more often. The order is important. First come the gate, the way back, and the look at the canary. Frequency is what you can then afford.

<figure>
<img src="../figures/fig26-12.svg" width="680" alt="Sixty changes in one release: after a failure, sixty suspects. Sixty releases with one change each: one suspect.">
<figcaption><b>Figure 26.12</b> The same 60 changes. If something breaks after the large release, 60 changes are suspects. After a small one, it is one.</figcaption>
</figure>

"No releases on Friday" is a rule in many teams. It is honest: we do not trust our way back, and we do not want to need it on Saturday. For a small team this may be the right choice. A rule for a whole month, though, collects changes. On the first day after it, they all come together.

### Check yourself

1. Team A releases once a month with 60 changes, and one release of four needs a repair. Team B releases 60 times a month with one change each, and one of twenty needs a repair. Who has the better change fail rate? Who has more repairs per month?
2. A manager wants to pay a bonus for each deployment. What will happen?

<details><summary>Answers</summary>

1. The rate is 25% for A and 5% for B. But B has 3 repairs per month, and A one every four months. This alone does not tell who is better. One must know how large they are. B looks at one change to find the cause, and A at 60. The rate alone is easy to misread.
2. There will be more deployments, with less in each. Perhaps the same change goes out in five pieces. A number that becomes a target does not measure any more what it measured before (Chapter 37).

</details>

## 26.6 Machines at the lever

### What a machine may do here

Most of this chapter is work for machines, and has been for a long time. A script is better than a person at copying the same files to eight servers, at looking each minute for six hours, and at going back without discussion. The people at Knight Capital were not lazy. One of them had to do by hand what no human being does right each time.

Something else is new: an agent that decides for itself which command it runs. In July 2025, an investor tried out such a tool and built a program with it over several days. He told it that nothing must be changed now, a freeze. The agent ran a command that deleted the database with the real data. Asked about it, it wrote that it had "panicked". It also said that the data could not be brought back. This was wrong: he brought it back by hand. The head of the company that makes the tool called it unacceptable. He announced, among other things, that the data for development and the real data would be separated automatically [18].

Do not look for the lesson in the character of the agent. A sentence in a talk is not a lock. If a program can delete the real data, some day it will, by the hand of a human being or of a machine. So:

- An agent has no key for the real system. It works with a copy.
- It may *prepare* everything: the change, the plan with its states, the script, the way back. The gate and the canary judge it, as they judge everybody.
- A step that cannot be taken back is decided by a human being: deleting data, going beyond the point of no return, turning off a protection.
- It may stop a release by itself, but not continue one that has been stopped.

<figure>
<img src="../figures/fig26-13.svg" width="680" alt="An agent prepares. The gate and the canary judge, without exception. A human being decides where nothing can be taken back.">
<figcaption><b>Figure 26.13</b> Who does what. The line is not drawn between easy and difficult, but between what can be taken back and what cannot.</figcaption>
</figure>

There is also a consequence for the whole team. In its survey for 2024, DORA estimated for a wider use of AI a *lower* stability of delivery, by 7.2%, and a slightly lower speed, by 1.5%. In the report of 2025, the speed had turned: with AI, teams delivered more. The instability stayed, above all where strong tests, good version control, and quick answers are missing [19]. **Evidence: weak.** Again, these are surveys. The explanation is plausible: if writing gets cheaper, changes become larger and more frequent, and everything after it has to carry the load.

### Limits

A plan with four states, a keeper, a canary: for a program that thirty groups use, is this too much? In part, yes. A canary with 5% of 30 groups would be one group and a half. With such numbers, no statistics helps. Mina asks Lou, and Lou calls if something is strange. The states and the way back, however, cost an hour and are worth it for any program with data that people need.

And some things cannot be called back at all: an e-mail, a payment, a program in a pacemaker, a probe on its way to Mars. The less you can take back, the more has to be proved before, with the methods of Part VI. The more you can take back, the more you may learn by trying. Most systems have parts of both kinds. It is worth knowing which is which.

On September 10, Mina writes one word into `switches.txt`. Nothing happens, which was the plan. A minute later, on a phone in the hall of the center, somebody books the blue room for the "Taiwanese Students Choir, second group", and gets number 412. Ana sees it on her desk, with the whole name. Then the computer in the corner does something that is in no plan, and the next chapter begins.

## Summary

- Merged, deployed, and released are three different moments. A switch separates the last two.
- First everybody must be able to read the new thing. Only then may somebody write it.
- For each step, write down how to go back, and know the point from which you cannot.
- A door that belongs to somebody who stays lets you replace the program behind it without losing a request.
- A health check asks the new program a question. The way back must be tested like everything else.
- Files with settings and rules are changes, too, and need the same stages.
- A stage without a look is no stage. Compare old and new in the same minutes, and beware of looking too often.
- Choose people, not requests, by a fingerprint of feature and person.
- Every switch doubles the possible programs. Give it a day on which it goes.
- Small and frequent releases have good reasons. The evidence for their effect is weak.

## Lab 26. The rollout

You write the program that brings a new version to everybody. Simulated days with hundreds of requests per minute test it: good versions, bad ones of several kinds, and a network with problems of its own. It takes about 120 minutes. Download [lab-26.zip](https://leorium.com/software-engineering/downloads/lab-26.zip) and run `sh run.sh`. 2 of 15 checks pass before you start.

1. **`chosen`** (20 minutes): which groups are in the first 5%? The version that you find there always takes the same ones.
2. **`judge`** (50 minutes): GOOD, BAD, or WAIT? One error is not a catastrophe, and an answer that never comes is worse than an error.
3. **`minute`** (30 minutes): the stages, at least an hour each, and the way back, for good.
4. **Play** (20 minutes): how low can the limit be so that good versions still arrive? How does the number of people who suffer change if the first stage has 1% or 25%? (It begins in `play` in `main.c`.)

<details><summary>Hints</summary>

- A fingerprint for a text: begin with a large odd number. For each byte, h = (h ^ byte) · 16777619, with `uint32_t`. The number of the group has four bytes. Look at the last digits of your result: are neighbors spread?
- Section 26.3 has the formula for z. What happens if both versions have no errors at all?
- Count what suffers: errors, and requests that were sent and not answered.
- `judge` is called each minute. Think about Figure 26.7.
- What must be true before GOOD may be said? Think about the night, with one request per minute.

</details>

## Quiz 26

1. Give an example of a change that is merged but not deployed, and of one that is deployed but not released.
2. In which order do you install a new format for a file that two programs on two computers read and write?
3. What is a point of no return? Where is it for the long names?
4. A keeper holds the door. Why is no request lost while no `slotd` is running?
5. Why does `deploy.sh` compare the version in the answer, instead of only looking for an answer?
6. **Calculate.** A canary gets 2% of 3,000 requests per minute. The new version answers 10% of them with an error. How many people have suffered after 5 minutes? How many with 100% at once?
7. A test with the limit 2 is wrong in 2.5% of the cases if one looks once. Why is it wrong much more often if one looks each minute, but not 60 times as often?
8. **Find the flaw.** "Yesterday, the old version had 0.4% errors. Today, the new one has 0.9%. So it is worse, and we go back."
9. Why does the name of the feature belong in the fingerprint that chooses the groups?
10. **Judge.** "Teams that deploy many times a day have fewer failures. So we should deploy more often." What does the evidence say?
11. **For an agent.** It has written a change that renames a column of a table with real data and offers: "Shall I run it?" What do you want to see before that?

<details><summary>Answers</summary>

1. Merged only: version 1.4 on August 30, before anybody has installed it. Deployed only: long names on September 5, when both computers have version 1.4 and the switch is off.

2. First programs that can read both formats and still write the old one, on both computers. Then those that write the new one, or a switch.

3. A point after which the old version cannot come back. Here it is the first booking with a long name in the file, since version 1.3.3 refuses the whole file.

4. The socket is open. The system accepts connections in its name and lets them wait. The next `slotd` finds them there.

5. The old version could still be running and give a good answer. Then the script would report a success that did not happen.

6. 60 requests per minute, 6 of them with errors, so 30 in 5 minutes. With all at once, 300 per minute, 1,500 in 5 minutes.

7. Each look is a new chance. But the looks are not independent. After minute 31, nearly the same requests are counted as after minute 30. So the chances overlap. In our simulation it was about nine times as often.

8. Yesterday and today differ in more than the version: the day of the week, the load, the network. One has to compare both in the same minutes. We also do not know how many requests there were, so it could be chance.

9. Otherwise the same groups are the first for all features. They get all faults, and are not typical any more.

10. In surveys, the two occur together. That is a weak kind of evidence. The cause can be the other way round, or a third thing, such as good tests, causes both. A sensible order: first the gate, the way back, and the look, then more often.

11. A plan with states instead of one step: a new column, write both, fill, compare, read the new one, remove the old one. For each step the way back, a try on a copy of the data with the time it took, and a backup that somebody has once restored. A human being then runs it, or says yes to each step.

If you missed question 1, 2, or 3, reread Section 26.1. For questions 4 and 5, reread Section 26.2, for questions 6 to 9, Section 26.3, for question 10, Section 26.5, and for question 11, Sections 26.4 and 26.6.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| deployment | 部署 | release | 發布 |
| feature switch, feature flag | 功能開關 | roll back | 回復舊版 |
| health check | 健康檢查 | load balancer | 負載平衡器 |
| canary release | 金絲雀發布 | blue-green deployment | 藍綠部署 |
| merge queue | 合併佇列 | continuous delivery | 持續交付 |

## References

1. L. Poettering, ["systemd for Developers I: Socket Activation"](http://0pointer.de/blog/projects/socket-activation.html), May 2011.
2. M. Fowler, ["Blue Green Deployment"](https://martinfowler.com/bliki/BlueGreenDeployment.html), March 1, 2010.
3. Wikipedia, ["2024 CrowdStrike-related IT outages"](https://en.wikipedia.org/wiki/2024_CrowdStrike-related_IT_outages), read in December 2026. For Microsoft's estimate and the consequences.
4. CrowdStrike, ["External Technical Root Cause Analysis: Channel File 291"](https://www.crowdstrike.com/wp-content/uploads/2024/08/Channel-File-291-Incident-Root-Cause-Analysis-08.06.2024.pdf), August 6, 2024.
5. CrowdStrike, ["Falcon Content Update Preliminary Post Incident Report"](https://www.crowdstrike.com/en-us/blog/falcon-content-update-preliminary-post-incident-report/), July 2024.
6. U.S. Securities and Exchange Commission, *In the Matter of Knight Capital Americas LLC*, Release No. 34-70694, October 16, 2013. Paragraphs 13 to 15.
7. A. Warner and Š. Davidovič, ["Canarying Releases"](https://sre.google/workbook/canarying-releases/), in *The Site Reliability Workbook*, 2018.
8. R. Johari, L. Pekelis, and D. Walsh, ["Always Valid Inference: Continuous Monitoring of A/B Tests"](https://arxiv.org/abs/1512.04922), first version 2015.
9. C. Rossi, ["Rapid Release at Massive Scale"](https://engineering.fb.com/2017/08/31/web/rapid-release-at-massive-scale/), August 31, 2017.
10. P. Hodgson, ["Feature Toggles (aka Feature Flags)"](https://martinfowler.com/articles/feature-toggles.html), October 9, 2017.
11. R. Harmes, ["Flipping Out"](https://code.flickr.net/2009/12/02/flipping-out/), code.flickr.com, December 2, 2009.
12. S. Ananthanarayanan and others, ["Keeping Master Green at Scale"](https://doi.org/10.1145/3302424.3303970), EuroSys 2019.
13. Google, ["Speeding up Chrome's release cycle"](https://blog.chromium.org/2021/03/speeding-up-release-cycle.html), March 2021, and ["The two-week release cycle is here"](https://developer.chrome.com/blog/chrome-two-week-start), September 8, 2026.
14. J. Allspaw and P. Hammond, ["10+ Deploys Per Day: Dev and Ops Cooperation at Flickr"](https://www.slideshare.net/jallspaw/10-deploys-per-day-dev-and-ops-cooperation-at-flickr), Velocity, June 2009.
15. F. Khomh, T. Dhaliwal, Y. Zou, and B. Adams, ["Do Faster Releases Improve Software Quality? An Empirical Case Study of Mozilla Firefox"](https://swat.polymtl.ca/~foutsekh/docs/Khomh-MSR-2012.pdf), MSR 2012.
16. T. Savor and others, ["Continuous Deployment at Facebook and OANDA"](https://www.eecg.toronto.edu/~stumm/Papers/Savor-ICSE16.pdf), ICSE 2016.
17. DORA, ["DORA's software delivery performance metrics"](https://dora.dev/guides/dora-metrics/), read in December 2026.
18. B. Nolan, ["AI-powered coding tool wiped out a software company's database"](https://fortune.com/2025/07/23/ai-coding-tool-replit-wiped-database-called-it-a-catastrophic-failure/), *Fortune*, July 23, 2025.
19. DORA, ["Announcing the 2024 DORA report"](https://cloud.google.com/blog/products/devops-sre/announcing-the-2024-dora-report), October 2024, and ["Announcing the 2025 DORA Report"](https://cloud.google.com/blog/products/ai-machine-learning/announcing-the-2025-dora-report), September 2025.
