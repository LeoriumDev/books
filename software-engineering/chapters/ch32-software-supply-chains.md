# Chapter 32. Software supply chains

Some groups want to send a calendar file with "every Friday until Christmas". `slot repeat` can book such a series, but the reader of calendar files refuses it. So the reader needs repeated events. Noor finds a small library, `almanac`. It is free, it does exactly this, and it would save some days of work. The page shows green tests and a friendly person named Rin, who answers questions within an hour.

"Shall I put it in?" asks Noor. Mina asks back: "Who is Rin?"

Nobody knows. And this is not an insult. Nobody knows who has written most of the code that runs on their computer. We trust it because everybody does. This chapter asks what this trust consists of, how it has been abused, and which walls hold.

This is an extra chapter. It goes on from Chapter 25, which has explained lock files, waiting before an update, and builds that give the same bits, and from Chapter 29. By the end you should be able to:

- draw the way from an author's keyboard to your program, and name what can happen at each station;
- explain a real attack on a build, step by step;
- say for each measure what it stops, and also what it does *not* stop;
- keep a list of parts and find in minutes where a bad part is used;
- decide whether to take, to copy, or to write.

## 32.1 Whom do we trust?

### Counting

Take a real case: the program that turns the text of this book into web pages. I installed one package. It needs 11 others. These need more, and in the end there are 28 additional packages, by about two dozen authors and groups.

<figure>
<img src="../figures/fig32-1.svg" width="680" alt="One chosen package brings 11 direct ones, and these bring 17 more in three further steps: 28 in all.">
<figcaption><b>Figure 32.1</b> One package was chosen, 28 came along. Those on the right were never chosen by anybody who writes this book. They have the same rights on my computer as the first one.</figcaption>
</figure>

The parts that a program names itself are its **direct dependencies**. Those that come along with them are **indirect** (or *transitive*). A tool fetches them all from a **registry**, a public store of packages. With many tools, a package may run a program of its own already while it is being installed, and in any case it runs when it is used, with all rights of the user. So each of the 29 could have read my files, at any update.

How dangerous is this? Suppose that in one year, one of 1,000 authors has the account stolen or turns bad. This number is invented, only to calculate with. With one author, the danger is 0.1% per year. With 100 authors who do not depend on each other, it is 1 − 0.999<sup>100</sup> = 9.5%, and with 1,000 it is 63%.

<figure>
<img src="../figures/fig32-2.svg" width="680" alt="With 1 author 0.1 percent, with 100 authors 9.5, with 500 39, with 1,000 63 percent.">
<figcaption><b>Figure 32.2</b> The chance that at least one of <i>n</i> people fails you in a year, if it is 1 in 1,000 for each. Every single one is trustworthy. The chain is not.</figcaption>
</figure>

It is the same curve as in Section 31.6. There, one slow part of 100 made the whole page slow. Here, one bad part of 100 makes the whole program bad. The whole way from the authors to you is called the **software supply chain**.

### How far down?

"Then I read the source." This helps, but how far does it go? Ken Thompson, one of the two inventors of Unix, showed a trick in his speech for the Turing Award, printed in 1984 [1]. A compiler is a program, too. Change it so that it recognizes when it is compiling the login program, and then adds a second password. Such a hidden second entrance is called a **back door**. Whoever reads the source of the login program sees nothing. But whoever reads the source of the compiler sees it.

So Thompson went one step further. The changed compiler also recognizes when it is compiling *the compiler*, and adds both tricks again. Now one can take them out of the source. The compiler that is installed puts them into each new one.

<figure>
<img src="../figures/fig32-3.svg" width="680" alt="The changed compiler makes a login program with a second password from clean source, and from the clean source of the compiler a new changed compiler.">
<figcaption><b>Figure 32.3</b> Thompson's trick. Both sources are clean. The dirt is only in the finished compiler, and it hands itself on to the next one.</figcaption>
</figure>

The conclusion of the speech: reading the source of a program is not enough if you have not made the tools yourself. And nobody makes all of them. So the question is never "do I trust strangers?" but "which ones, how many, and what would I notice?"

There is an answer to Thompson's compiler, by the way. Build the source of the compiler with a second, independent compiler, and use the result to build it once more. If both ways end with the same bits, both compilers would have to contain the same trick. David A. Wheeler worked this out in his doctoral thesis of 2009 [12]. It needs a compiler that makes the same bits each time, so it is the idea of *repeatable builds* from Section 25.3, used as a test.

### Check yourself

A colleague says: "We use only packages with more than a million downloads. They are safe, since so many people look at them." What is right about this, and what is wrong?

<details><summary>Answers</summary>

A name with a million downloads is probably no trap with a similar name, and a bad version is noticed quickly, since many tools and people look. But downloading is not looking. Machines make most downloads. And for an attacker, a package with a million downloads is the better goal. The cases in Section 32.3 concern some of the most used packages of all.
</details>

## 32.2 The patient helper

### Two and a half years

The attack that has taught the profession most did not steal anything at first. It *helped*. The library xz compresses files, and it is a part of nearly every Linux system. For many years, one person looked after it in their free time, Lasse Collin. Such a person is called the **maintainer**: they decide what goes into the project, and they make the releases. Russ Cox has put the public traces in order [2].

<figure>
<img src="../figures/fig32-4.svg" width="680" alt="xz: first change October 2021, pressure May and June 2022, first own release March 2023, hidden files February 23, 2024, release February 24, discovery March 29.">
<figcaption><b>Figure 32.4</b> From the first friendly change to the discovery: two years and five months. The dangerous part of it lasted five weeks.</figcaption>
</figure>

On October 29, 2021, somebody with the name Jia Tan sent a small, harmless change. More followed, and they were useful. From April to June 2022, other names that nobody knew wrote to the mailing list. They complained that everything took so long, and that the project needed another maintainer. Collin answered that there were health problems, and that this was an unpaid hobby. The pressure went on. Step by step, Jia Tan got more rights. In March 2023, they made their first release.

On February 23, 2024, Jia Tan added two files to the *tests*. The folder contains strange archives, broken ones and good ones, many of them made by hand. Nobody expects to be able to read them. One day later, version 5.6.0 appeared.

### Not in the repository

Whoever read the repository found nothing that called these files. The rest was somewhere else. Like many projects, xz offers its releases as an archive, and such an archive contains some additional files that tools have generated. In this one, a file for the preparation of the build was different [3]. It looked at the test files, took a program out of the "broken" data, and slipped it into the build. And it did so only if a package for one of the large Linux systems was being built.

<figure>
<img src="../figures/fig32-5.svg" width="680" alt="The repository contains the test files with the hidden program. The archive contains the same and a changed build file, which takes the program out and puts it into the library.">
<figcaption><b>Figure 32.5</b> Two halves, and each looks harmless. In the repository lies a program that nobody calls. In the archive there is one more changed build file, and it calls it.</figcaption>
</figure>

The result was in the library. On some systems, the program `sshd`, through which one logs in to a computer from far away, loads this library. So whoever had the right key could have run commands on such computers, all over the world.

It was discovered by accident. Andres Freund, a developer, noticed on a test system that logins took too much processor time. On an older computer, the start of the program needed about 0.5 seconds instead of 0.01 [4]. Freund did not accept this and kept looking. On March 29, 2024, the message went out. The bad versions had reached mostly the test versions of the large systems, and not yet the ones that everybody uses.

**Evidence: strong.** This holds for what happened: the files, the mails, and the changes are public, and several people have examined them independently. Who Jia Tan is, and whether the impatient names belonged to them, is not proven.

### What this case breaks

Go through the walls that you know:

- **Tests** ask whether the program does what it should. Nobody asked whether it does something *more*. And there were signs: on some systems the new version crashed, and a memory checker complained. Each time there was an explanation, and a "repair".
- **Review** of the repository showed two test files with an innocent explanation.
- **A signature** would not have helped. The release was made by the person who was allowed to make it.
- **A lock file** would have kept exactly this version, faithfully.
- **Many eyes**: for five weeks, nobody saw it, in one of the most used libraries.

What would have helped? Building from the repository and not from the archive, since then the second half is missing. After the discovery, one of the Linux systems changed exactly this on the same day. Comparing the archive with the repository. And a lighter load on one tired person, whom nobody had helped but the attacker. We come back to this in Chapter 34.

In the lab, you get a small library in which something similar is hidden. It is harmless, but it takes the same way.

### Check yourself

Why did the attacker put one half into the repository and the other half into the archive, and not everything into the archive?

<details><summary>Answers</summary>

The hidden program is large. A large unknown block in the archive that is missing in the repository would be found by a simple comparison, and it would have to be explained. In the repository, it had a good excuse, as a broken test file. The small half, a few changed lines in a file that is generated anyway and that hardly anybody reads, was the one that could be missing in the repository without surprising anybody.
</details>

## 32.3 The other doors

### Four stations

The patient helper is one door of several. Follow a package from the left to the right:

<figure>
<img src="../figures/fig32-6.svg" width="680" alt="Author, account, build, and you. Cases: event-stream and xz, axios, SolarWinds and TanStack, look-alike and invented names.">
<figcaption><b>Figure 32.6</b> The way of a package, and a known case at each station. Whoever protects only one of them moves the attacker to the next.</figcaption>
</figure>

**The author gives it away.** Somebody asked the author of the package `event-stream` whether they could take over the care of it, and got it. About 1,600 other packages used it, and it was downloaded 1.5 million times per week [5]. The new owner added a dependency with a hidden program.

**The author's account is stolen.** `axios` is a package with which programs fetch web pages. At the end of March 2026, attackers won the trust of the main maintainer over about two weeks, and got a program for remote control onto their computer [6]. With this, they published two versions. The code of `axios` was hardly changed. Only one new dependency was added, a package that had been put there one day before, and that ran a program when it was installed. After about three hours, the versions were gone. The report says honestly: there was no automatic way to notice it. It depended on people paying attention.

**The build is taken over.** In 2020, attackers sat in the computers of the company SolarWinds. Their program waited until the build of the product Orion began. Then it exchanged one source file, let the compiler run, and put the old file back [7]. It even checked that its version fitted, so that no error message would make somebody curious. The repository was clean, before and after. The signature was that of the company.

**The name is wrong.** Somebody publishes `reqeusts` and waits for typing mistakes. In a collection of 174 malicious packages from 2015 to 2019, 61% used a name that looks like a known one, and 56% began their work already while they were being installed. On average, they were available for 209 days. Half of them were found within 67 [5]. **Evidence: medium.** The collection contains what was found, and the best hidden ones are missing by definition. Today, machines add their own mistakes: names of packages that a language model has invented, and that somebody then registers (Section 25.6).

### Six minutes in May

The case of TanStack, a family of packages for web pages, deserves a closer look, because the project had done much right [8]. There was no key that one could steal. Its build ran in public on a service, and the service itself proved to the package registry: "this comes from the release script of this project". This is what is recommended today.

On May 11, 2026, somebody opened a pull request from a copy of the project. One of the automatic checks ran the code of the stranger, in order to measure its size. And this check shared a **cache** with the release build, a store of finished parts that saves time. The strange code put a changed tool into the cache. Then the pull request was made empty and closed. Almost eight hours later, a normal change of the project was built. It took the changed tool out of the cache. This tool read the short-lived permission out of the memory of the build computer, and published.

<figure>
<img src="../figures/fig32-7.svg" width="680" alt="TanStack after the first publication: 6 minutes of publishing, noticed at 26 minutes, all marked at 1 hour 43, the last one removed at 4 hours 35.">
<figcaption><b>Figure 32.7</b> TanStack on May 11, 2026. The publishing took six minutes. It was noticed after about 26, and it took more than four hours until the last package was gone.</figcaption>
</figure>

84 versions of 42 packages were published within six minutes. A stranger who watches such things noticed it after about 26 minutes. After an hour and 43 minutes, all were marked as bad, and the last one was removed after four hours and 35 minutes. The program in them collected keys, and tried to publish itself in other packages for which it found a permission. Such a program is called a *worm*. **Evidence: strong.** For the course of events, the project has published a minute-by-minute report with public traces. Such a report is a rare gift, and we learn from it only because somebody wrote down their own mistakes (Chapter 28).

Notice that three weaknesses were needed, and each of them alone would have been harmless. You know this pattern from the evening with the displays.

### Check yourself

The bad packages of TanStack carried a valid proof that they came from the release build of the project [11]. What did this proof say, and what did it not say?

<details><summary>Answers</summary>

It said *where* the package was built: in this project, by this script, from this version of the source. This was true. It did not say that the build did only what stands in the source. A strange tool was running inside. A proof of origin moves the trust from a person with a key to a build computer. Then the build computer has to be protected.
</details>

## 32.4 Walls, and what they stop

### Each wall has a side

There is a long list of recommended measures, and whoever tries to do all of them does none properly. More useful is the question of which wall would have stopped which case:

<figure>
<img src="../figures/fig32-8.svg" width="680" alt="Which measure would have protected a user in which case.">
<figcaption><b>Figure 32.8</b> Measures and cases, for a user of the package. No measure stops everything. Waiting a week costs little and stops both fast attacks. The proof of origin helps only where the maker normally gives one. Only the comparison with an independent build from the source helps against a stolen build that nobody notices for months, and for a product whose source is closed, as in the case of SolarWinds, only the maker can do it.</figcaption>
</figure>

**A lock file** (Section 25.5) keeps what one has. Attacks through new versions do not reach you until you update. This gives time, and nothing else.

**Waiting.** Most bad versions live for hours. In Section 25.5, eight of ten cases would not have reached a user who waits for a week. `axios` and TanStack in 2026 would have been two more. It does not help against a wrong name that has been there for months, or against a patient helper. And a repair for a known hole must not wait. So a rule needs two cases, and in the lab you write it.

**Do not run anything at the installation.** Many tools can switch off the scripts of packages. This stops the simplest way. But the package itself will run later.

**Proof of origin.** A signed note says from which source and on which build service a package was made. The standard SLSA describes levels for it: at level 1, there is such a note. At level 2, a build service signs it. At level 3, the service must also separate the builds, so that one cannot influence another [9]. If a package normally carries such a note, and suddenly somebody publishes a version from their own computer, a tool that demands the note will notice it. But the bad packages of TanStack had a valid note that said level 3 [11]. Through the shared cache, one build had influenced another all the same, which is exactly what level 3 is meant to prevent. A level is a promise about the service. It is not a proof about each package.

**Build it again.** If somebody independent builds the same source and gets the same bits, then the build has added nothing, unless both have used the same bad tool. This is the only wall in the table that would have caught SolarWinds at once, and it needs builds that give the same bits.

**Fewer rights.** All other walls try to keep the bad part out. This one assumes that it is already inside. A library that reads calendars needs no network and no keys. In `slotd`, this work happens in a cell (Section 29.4). There, even a bad `almanac` could return a wrong date, but it could not send anything home.

### What is in it?

In December 2021, a severe hole became known in Log4j, a library with which Java programs write their logs. One line of text in a log was enough to run a foreign program. The hole was repaired quickly. The hard question was a different one: *where* do we use it? It was inside of programs, which were inside of other programs. One American ministry reported 33,000 hours of work for the whole matter [10].

So since then, many customers and authorities have demanded a **list of parts**, an SBOM (*software bill of materials*): name, version, origin, and fingerprint of everything that is in a program, including what comes along. With such a list for each program, "where is version 2.14 of this library?" is a search and not a project.

<figure>
<img src="../figures/fig32-9.svg" width="680" alt="slot needs almanac, which needs net, which needs zip. door needs net directly. bell needs nothing.">
<figcaption><b>Figure 32.9</b> The search in a list of parts. <code>zip</code> has a hole. Two of three programs contain it, though none of them has ever named it. The way shows which direct part has to be updated.</figcaption>
</figure>

It sounds as if this had solved the problem. The board that examined Log4j spoke with groups that represent organizations with such lists. None of them reported that a list had helped to find the library [10]. The lists differed in their fields, versions were missing, and little was automatic. **Evidence: medium.** It is an official investigation with interviews, and it describes the state of 2022. The lesson is an old one: a list that nobody uses is wrong without anybody noticing. Write it with the build, by a program, and ask it a question every month.

### Check yourself

The report about a hole says: "All versions before 4.2 are affected. An attacker needs to control the file name of an uploaded archive." Your program contains version 4.0, three levels deep. What do you do, in which order?

<details><summary>Answers</summary>

First, ask whether the hole can be reached: does our program open archives whose names come from strangers? If yes, it is urgent. Then find the way to it: which direct part brings it along, and is there already a version of this part with 4.2? If not, one can often force the version of the indirect part, with a test run, or switch the function off. If the hole cannot be reached, write this down with the reason, and update with the next normal change. "Not reachable" is a claim about the present program, and it can become wrong with the next feature.
</details>

## 32.5 Take, copy, or write?

### Six questions

Before a foreign part goes in, somebody should be able to answer these questions. They take less than an hour, and that is little for something that stays for years:

1. **What do we need of it?** One function of two hundred?
2. **What comes along?** How many indirect parts, and what do they run when they are installed?
3. **Who looks after it?** One tired person, a group, a company? When was the last repair, and how long did the last reports of holes wait?
4. **What may it do here?** Can it run in a cell, without network and files?
5. **What if it ends tomorrow?** Can we go on with the last version by ourselves, and does the license allow it (Chapter 35)?
6. **What does it cost to write it?** Including the mistakes that others have already made.

The last question has two sides. A beginner writes a function for dates in an afternoon, and it is wrong in leap years. For encryption, for pictures, for the reading of complicated formats, somebody else's code that has been attacked for years is much better than your own. The danger of a supply chain is real, but the danger of a home-made cipher is greater.

There is a third way between taking and writing: **copy** the code into your own repository, with its license and its origin, and read it once. This is called *vendoring*. You update when you want to, and each update is a normal change with a review. The price is that nobody tells you about a hole. You have to look for it yourself.

<figure>
<img src="../figures/fig32-10.svg" width="680" alt="Take, copy, or write: who decides about updates, who finds holes, and what it costs.">
<figcaption><b>Figure 32.10</b> Three ways to the same function. The further to the right, the less trust you need, and the more is your own work. The questions decide, not the taste.</figcaption>
</figure>

### The decision

Mina and Noor go through the list for `almanac`:

| question | answer |
|---|---|
| what do we need? | "every week until a certain day". The library does this, and nothing more |
| what comes along? | nothing. That is good |
| who? | Rin makes the releases since June. Per, who had written it, no longer answers |
| rights? | it would run in the cell. But it also contains a function that decides who may change a calendar |
| the end? | 20 lines, we could go on with it |
| writing it? | about 40 lines with tests, two days |

Then Noor builds it twice, from the repository and from the archive, and compares the two files `almanac.o`. They are different.

Why? That is your task in the lab. For the center, the matter is settled: weekly events are enough, and Tomas puts "every Friday" on the list of the next weeks. The other groups have also put something on this list. It has become long.

### What a machine may do here

A coding agent installs packages as easily as it writes a line. It does so with your rights, and often faster than you can read. Worms of 2026 have collected the keys of such agents, and have put files with settings for such agents into the repositories of their victims [11].

- **A new part is a decision, not a detail.** Tell the agent that it may only use what stands in the lock file. If it wants something else, it should ask, with answers to the six questions.
- **Let it work in a cell** without your keys, as in Section 14.5. An installation then runs in there, too.
- **Let it do the tedious part**: read the difference between two versions of a library and list what is new in network, files, and installation scripts. It is good at this, and people never do it.
- **Do not believe a text in a package.** The README of a foreign package can contain sentences that are meant for your agent and not for you.
- Not to a machine: whom you trust.

### Limits

We have looked at code. The same questions hold for finished images of containers, for extensions of an editor, for the services that run your build, and for the weights of language models, where one cannot even read what is inside.

And all measures have the same limit as Thompson's answer. They move the trust to fewer places that are watched better. They do not remove it. Somebody at the end is a person whom you have never met. Most of them are friendly, and many are tired. If you want to do something for your supply chain, help one of them.

## Summary

- A program consists mostly of code that nobody in the team has chosen. One weak link in a hundred is enough, and all links have your rights.
- Bad code can come in at four places: by an author, by a stolen account, in the build, and through a wrong name.
- In the xz case, tests, review, signature, and lock file all said yes. The archive was different from the repository.
- Proof of origin says where something was built, not that it is harmless. Only a second, independent build shows that the build has added nothing.
- Waiting a week stops the fast attacks, and a known hole must not wait. Fewer rights help against all of them.
- A list of parts is worth something only if a program writes it, and somebody asks it.
- Before you take a part, ask what comes along, who looks after it, and what it may do.

## Lab 32. The friendly library

You examine `almanac` and build small tools against such surprises. It takes about 120 minutes. Download [lab-32.zip](https://leorium.com/software-engineering/downloads/lab-32.zip) and run `sh run.sh`. 0 of 12 checks pass before you start.

1. **Find it** (40 minutes): in `almanac/release` is the archive that everybody downloads, in `almanac/repo` the repository of the same version. Build both. What is different, how does it get into the program, and what does it do? Answer the five questions.
2. **A lock** (20 minutes): `fingerprint` and `compare` say what has changed in a folder.
3. **When to update** (20 minutes): `choose` waits for new versions, but not if the present one has a known hole.
4. **A list of parts** (25 minutes): `parts` finds everything that comes along, and `affected` says which program contains a bad part, and in which way.
5. **Wrong names** (15 minutes): `lookalike` warns before a name that is one typing mistake away from a known one.

<details><summary>Hints</summary>

- `diff -r` compares two folders. Then follow the build script line by line, by hand.
- Look into the files that the build *makes*, too.
- `rglob("*")` finds files in all folders. Hidden ones as well?
- `"1.9" > "1.10"` is true for texts.
- For the shortest way: first all direct parts, then those of the second step. Remember where you have already been.

</details>

## Quiz 32

1. A project has 12 direct and 340 indirect parts. Whom should one ask first about a new hole in one of the 340, and why can one not simply update this part?
2. Each of 400 authors loses the account with a chance of 1 in 2,000 per year. How probable is at least one case per year? What does the calculation assume?
3. In Thompson's trick, somebody finds the changed compiler and compiles the clean source of the compiler with it. Is the result clean?
4. **Find the flaw.** "Our updates are safe: the tool checks the signature of the author for each package."
5. The archive of a release contains a file that is not in the repository. Name an innocent reason. What do you do?
6. In the `axios` case, the attackers changed almost nothing in the code, and added a dependency. What did they gain by this?
7. A team waits 14 days before each update. On Monday, a hole is published that is already being used by attackers. The repair is one hour old. What should the rule say, and which danger remains?
8. At TanStack, a check of a stranger's change and the release build shared a cache. State the general rule that was broken, in the words of Chapter 29.
9. **Compare.** A small function for the edit distance of two words: (a) a package with 3 indirect parts, (b) copied with its license, (c) written by yourself. When do you choose which one?
10. A supplier sends you a list of parts with 212 entries as a PDF. Name three questions that you cannot answer with it.
11. **Design.** Your build may only fetch parts from a server of your own. Describe what this server does when a new package is asked for, and which cases of Figure 32.8 it stops.
12. An agent proposes the package `python-dateutils`. Suppose that it exists. What do you check?

<details><summary>Answers</summary>

1. The maintainers of the direct part that brings it along. This part was tested with certain versions, and it may demand them. Often one can force another version, but then one has to test the combination oneself.

2. 1 − (1 − 1/2,000)<sup>400</sup> = 18%. It assumes that all have the same chance, and that the cases do not depend on each other. If many of them use the same mail service or the same trick works against all, this is wrong.

3. No. The changed compiler recognizes that it is compiling *its own* source, and puts the trick in again. One needs a different compiler to get out of the circle.

4. A signature says who has made the package. With a stolen key or a stolen build (SolarWinds, TanStack), the signature is right. It also says nothing about the intentions of the author (xz).

5. Files that a tool generates, such as the script that prepares the build, are often only in the archive. Generate them yourself from the repository, and compare. If that is not possible, build from the repository.

6. We can only guess, since they have not told us. The report says that it installed a program for remote control. Somebody who compares two versions of `axios` sees one harmless looking line, and the bad program is in another package. And the installation of this package can start a program at once, before anybody uses `axios`.

7. For a known hole that is in use, the waiting time does not hold. The danger that remains: the "repair" itself could be a trap. So look at the difference before you install it. If one can switch the function off for a day, that is a third way.

8. Data of a stranger crossed the trust boundary without a check, and ran with the rights of the release. Things with different rights must not share a store in which both can write.

9. (c) if one can write and test it in an hour, as here, and it is not critical. (b) if a tested version exists and hardly changes. (a) only if one needs much more of the package, and it is well looked after. Three indirect parts for 20 lines are a bad trade.

10. For example: is a certain version of a library in it, today, also in our other programs? By which way did it get in? Is it complete, and does it belong to exactly the version that we have installed? A list must be readable by a program, and carry fingerprints.

11. It takes the package once from the public registry, keeps it, and gives it to everybody. Before that, it checks: is the version at least seven days old (or does it repair a known hole), does a proof of origin exist if there was one for earlier versions, does the name look like a more famous one, is there a known hole? This stops the fast attacks and part of the wrong names. It does not stop a stolen build that nobody has noticed for weeks, or a patient helper.

12. Whether this is the package that you mean: the well known one is called `python-dateutil`. Then its age, its authors, its repository, and the number of its users. That it exists proves nothing. It may have been registered because machines or people make this mistake.

If you missed question 2 or 3, reread Section 32.1. For 5, reread 32.2, for 4, 6, or 8, reread 32.3, for 7, 10, or 11, reread 32.4, and for 9 or 12, 32.5.
</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| software supply chain | 軟體供應鏈 | direct and indirect dependency | 直接與間接相依 |
| back door | 後門 | maintainer | 維護者 |
| release archive (tarball) | 發行壓縮檔 | registry | 套件登錄庫 |
| provenance | 來源證明 | software bill of materials (SBOM) | 軟體物料清單 |
| worm | 蠕蟲 | vendoring | 將相依程式碼納入版本庫 |

## References

1. K. Thompson, ["Reflections on trusting trust"](https://www.cs.cmu.edu/~rdriley/487/papers/Thompson_1984_ReflectionsonTrustingTrust.pdf), *Communications of the ACM* 27(8), 1984.
2. R. Cox, ["Timeline of the xz open source attack"](https://research.swtch.com/xz-timeline), updated April 3, 2024.
3. R. Cox, ["The xz attack shell script"](https://research.swtch.com/xz-script), April 2, 2024.
4. A. Freund, ["Backdoor in upstream xz/liblzma leading to ssh server compromise"](https://www.openwall.com/lists/oss-security/2024/03/29/4), March 29, 2024.
5. M. Ohm and others, ["Backstabber's knife collection: a review of open source software supply chain attacks"](https://arxiv.org/abs/2005.09535), 2020.
6. Axios project, ["Post mortem: axios npm supply chain compromise"](https://github.com/axios/axios/issues/10636), 2026.
7. CrowdStrike, ["SUNSPOT: an implant in the build process"](https://www.crowdstrike.com/en-us/blog/sunspot-malware-technical-analysis/), January 11, 2021.
8. TanStack, ["Postmortem: TanStack npm supply-chain compromise"](https://tanstack.com/blog/npm-supply-chain-compromise-postmortem), May 2026.
9. OpenSSF, ["SLSA 1.2: build track basics"](https://slsa.dev/spec/v1.2/build-track-basics), read December 28, 2026.
10. Cyber Safety Review Board, ["Review of the December 2021 Log4j event"](https://www.cisa.gov/sites/default/files/publications/CSRB-Report-on-Log4-July-11-2022_508.pdf), July 11, 2022.
11. Palo Alto Networks, Unit 42, ["The npm threat landscape: attack surface and mitigations"](https://unit42.paloaltonetworks.com/monitoring-npm-supply-chain-attacks/), version of July 15, 2026.
12. D. A. Wheeler, ["Fully countering trusting trust through diverse double-compiling"](https://dwheeler.com/trusting-trust/), doctoral thesis, George Mason University, 2009.
