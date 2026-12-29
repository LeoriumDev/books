# Chapter 35. Licenses, privacy, and ethics

Wednesday, January 26, 2028. Lou is moving to another city. Before leaving, Lou writes to Ana: "It was a good time. Please delete everything that you have about me. Good luck, Lou."

Mina cancels all bookings of the group "Lou Choir" and answers after five minutes: "Done!" Noor looks into the folder. In the file with the keys of the groups, the name is still there. In a file `debug.txt`, which somebody forgot in October, the program had written down what "Lou Choir" typed. And since the new year, a script copies all files each night, and not only the bookings. There are 25 of these copies, and in each of them is everything. (Five older ones contain at least the bookings.)

On the same day, Vera wants to install her page with the photos. The part that brings a photo to the right size comes from a forum. "It was just there," she says. And in Ana's mail is a wish from the city: a list of the people who come to the self-help group on Thursday evenings.

All three things *work*. No test fails. What is missing is the question of whether one may do it, and whether one should. After this chapter you should be able to:

- say what you may do with code that others have written, and what you have to do for it;
- find all places in which a program keeps something about a person, and plan the deletion;
- explain why a number without a name can still point to a person, and publish tables that do not;
- recognize when a program does what was ordered, and the order is the problem;
- object in time, and in a way that has a chance.

One remark first. This chapter was written by engineers, not by lawyers. It shows what to look for. Laws differ from country to country and change. If much depends on it, ask somebody who does this for a living.

## 35.1 Whose code is it?

### Nothing is free by itself

Whoever writes something has the **copyright** for it, in almost all countries, without having to do anything for it. Others may not copy, change, or pass it on, unless the author allows it. This permission is the **license**. Now the surprising part: if there is *no* license, you may in general do nothing of this [1]. (There are exceptions. For example, a platform may demand in its terms that others can at least look at the code.) A public repository is a shop window, not a gift.

Vera's part from the forum had an author. Many forums have a rule for this. The largest one for programmers puts everything under a license that demands the name of the author and the same license for what is made from it. In 2018, a study looked at how it is done in reality [2]. It searched the public projects of one large platform for longer pieces of Java code from this forum. Of the projects that contained such code, at most 1.8% used it as the license demands.

<figure>
<img src="../figures/fig35-1.svg" width="680" alt="One hundred squares, two of them colored: at most two of a hundred projects follow the license.">
<figcaption><b>Figure 35.1</b> One hundred projects with code from the forum. At most two of them did what the license asks for. The others did not fulfill its conditions.</figcaption>
</figure>

**Evidence: medium.** The numbers come from a careful search in three ways, but for a single language. Whether a snippet of three lines is protected at all, the study cannot say, and often even a court would have to think about it.

### Three families

There are hundreds of licenses, and each has a short name in a common list, such as `MIT` or `GPL-3.0-only`. For almost all of them, one question is enough: *what do you have to do if you give the program to others?*

<figure>
<img src="../figures/fig35-2.svg" width="680" alt="Duties: permissive: nothing, nothing, keep name and license text. Copyleft: nothing, nothing, give the source. Network copyleft: nothing, offer the source if changed, give the source.">
<figcaption><b>Figure 35.2</b> What three families demand. It depends on what you do with the program: run it yourself, let others use it over the network, or give it away.</figcaption>
</figure>

**Permissive** licenses (MIT, BSD, Apache-2.0) allow nearly everything. You have to keep the text of the license and the name of the author. Apache-2.0 wants a little more: files that you have changed must say so, and if there is a file `NOTICE`, you pass it on. In return, it also gives a permission for the patents of the authors, which matters to companies.

**Copyleft** licenses (the GPL) want the freedom to travel with the program. You may use and change it. If you give the program to others, you have to give them the source as well, all of it, under the same license. If you only run it yourself, you do not have to. The LGPL is a softer form for libraries.

**Network copyleft** (the AGPL) closes a gap. A server is never given away, so the GPL asks for nothing there. The AGPL says: whoever changes the program and lets others use it over the network must offer them the source, too. (Whether employees on an internal page are such users is a question for a lawyer.)

This is no play of words. In 2008, an American court of appeal decided that whoever ignores the conditions of a free license can violate the copyright, and not only a contract [3].

### Mixing

Can one put parts with different licenses into one program? Think of conditions that add up. The whole must fulfill all of them at the same time.

<figure>
<img src="../figures/fig35-3.svg" width="680" alt="MIT and BSD to Apache-2.0, to GPL-3.0, to AGPL-3.0. MIT also to GPL-2.0-only. No arrow between GPL-2.0-only and the others.">
<figcaption><b>Figure 35.3</b> Code can move along the arrows into a program with the other license, also over several arrows. If no path leads from one to the other, the whole program cannot be given away under the other license. Between GPL-3.0 and AGPL-3.0, both texts allow a combination in which each part keeps its own license.</figcaption>
</figure>

For `slot`, which other centers may get as well, this means: MIT fits in any case, and Apache-2.0 in all cases except one: a `slot` under GPL-2.0-only. (Many projects say "GPL-2.0 *or later*". They may be treated as GPL-3.0, and then it fits.) A part under the GPL fits only if `slot` itself is given away under the GPL. This is not bad, it is a decision. One must only make it *before* the part is built in, and not one week before the sale.

### Licenses can change

In March 2024, the company behind the database Redis gave up its open license. The reason, in its own words: large cloud companies sold the program as a service and gave too little back. Some of those companies now maintain their own version, made from the last free one. In May 2025, Redis offered an open license again, the AGPL, as one of several to choose from, and wrote that the change had hurt the relationship with its community [4].

What does this teach? A license that you have *received* cannot be taken away for the old version. But the next version can be different. So the automatic update of Chapter 32 should also compare the license, and stop if it changes.

### And code from a machine?

Two questions are open, and the answers move. (This is the state of December 2026, and mostly of the law in the United States.)

*Does it belong to me?* The Copyright Office of the United States wrote in January 2025: whoever only gives instructions to a model has, with today's tools, not enough control over the result to be its author. Whoever changes and arranges it has the rights for this human part [5]. So possibly nobody can forbid others to copy a page that a model has written alone.

*Does it belong to somebody else?* Models have learned from public code. In September 2026, an American court of appeal decided a case of programmers against a code assistant: a newly generated text without the author's name is not the same as a copy from which the name was removed [6]. This answers one narrow question, and not whether learning from the code is allowed, or whether a result that is equal to somebody's code violates their rights.

In practice: treat a long passage from a model like one from a colleague whose memory is very good. If it looks like a complete known algorithm with unusual names, search for a line of it.

### Check yourself

Your company sells a closed program. A colleague has found the perfect library, under GPL-3.0. "We do not change it, and we write its name into the help." Is this enough? Name three ways out.

<details><summary>Answers</summary>

No. The program is given to others, and it contains the library, so the whole would have to be under the GPL. The name alone fulfills the condition of a permissive license, not this one. Ways out: ask the authors for a second license (many sell one), take or write another library, or publish your program under the GPL. Sometimes a fourth one: run the part as an independent program and talk to it only from outside. Whether this counts as separate depends on the details, so ask a lawyer.
</details>

## 35.2 What do we know about Lou?

### Looking for one person

We tried it out with `slot` 1.8.1. Two groups book, one of them gets a key, and then its booking is canceled. After this, the name is gone from `bookings.txt`. In `groups.txt` it still stands next to its key. This is no fault of the program. It does what it was told. Nobody had ever told it what "everything" means.

<figure>
<img src="../figures/fig35-4.svg" width="680" alt="Two places inside the program: bookings and keys. Six around it: a forgotten debug file, nightly copies, mails, the report for the city, exported calendars, a test in the repository.">
<figcaption><b>Figure 35.4</b> Where a name can be after one year. The program itself knows only the first two places. All others have grown around it.</figcaption>
</figure>

**Personal data** is every piece of information about a person whom one can recognize: a name, a telephone number, a photo, but also "the person in the wheelchair who comes on Thursdays". Many countries have a law about it. The one of the European Union, the **GDPR**, has applied since May 2018, and Taiwan has its Personal Data Protection Act, last changed in November 2025. In the basic ideas, they agree [7, 8]:

- Collect data only for a purpose that you have named, and only what you need for it.
- Do not keep it longer than this purpose lasts.
- People may ask what you know about them, have it corrected, and have it deleted.
- Protect it. If it gets lost, tell those who are affected and the authorities. In the EU, the authority has to know within 72 hours, if there is a risk.

There are exceptions. An invoice may have to be kept for years because of the tax law, even if the customer wants to disappear. "Delete everything" therefore begins with a list, in which each entry has a purpose and an end.

### Deleting from a copy

Then there are the nightly copies, 25 with everything and five older ones with the bookings. One could open each of them and remove Lou. This is dangerous: a copy that one changes is no longer a copy, and a mistake would destroy the last rescue. The usual way is another one. Every copy has a limited life, here 30 days. One deletes the person in the running system, waits, and writes down who has been deleted, so that a restored old copy does not bring them back.

<figure>
<img src="../figures/fig35-5.svg" width="680" alt="Copies with Lou from January 2 to 26. Deleted on January 27. The last old copy goes on February 26.">
<figcaption><b>Figure 35.5</b> Lou is deleted on January 27. The copy of the night before lives until February 25 and is deleted on the day after. Only then is Lou gone from all of our copies. (The five older ones go earlier.)</figcaption>
</figure>

So the honest answer to Lou is: "It is deleted from the program and from our mails today. The old copies are gone by February 26. The invoices of the hall we must keep for the tax office. The report for the city contains your group with its hours, and we have asked them to remove the name. We cannot reach the calendars that others have saved." This is longer than "Done!", and it is true.

How much easier it is if the data was never there! Section 28.1 left all names out of the log of `slotd` on purpose. We tried it: somebody types "lou choir" with a wrong key, and the log has a line about a refused login, but no name. So there was nothing to delete, not in the log and not in its copies. Of all remedies, this one is the best and the cheapest: **do not collect what you do not need**.

### A hash is not a mask

Mina has an idea for the telephone numbers: "We only store the SHA-256 of them. Nobody can calculate it backwards." (Section 30.1 did it like this with the keys.)

The second sentence is right, and it does not help. Nobody needs to go backwards. One goes *forward*, over all numbers that exist. A key of `slot` has 100 bits, and one would never finish. Mobile numbers in Taiwan begin with 09 and have eight more digits: 100 million possibilities. We tried a million of them with ten lines of Python on a laptop. It took between 4 and 5 seconds. For all of them, it is seven or eight minutes.

<figure>
<img src="../figures/fig35-6.svg" width="680" alt="PIN of four digits: 10 thousand values, 0.04 seconds. Mobile numbers: 100 million, about 7 minutes. Key with 100 bits: ten to the 30, 170 thousand million million years.">
<figcaption><b>Figure 35.6</b> Possible values, and the time to try them all with our slow program. Hashing hides only what has too many possibilities to be tried.</figcaption>
</figure>

This has happened. In 2014, the city of New York gave out the data of 173 million taxi rides, with the numbers of the cars and of the drivers as hashes. A developer needed less than two hours to calculate all of them back [9]. With them, one could see where each driver had been, and what they had earned. In the words of the law, a hash is a **pseudonym**: the data still belongs to a person, and all duties remain.

### A number without a name

The city wants to know how many people use the entrance without steps, for a good reason: money for a second one. Ana sends a number each month. In January it is 12, and in February 11.

<figure>
<img src="../figures/fig35-7.svg" width="680" alt="January 12 people, February 11 people, and Lou has moved away: so people conclude that Lou used the entrance without steps.">
<figcaption><b>Figure 35.7</b> Two harmless numbers, and one fact that everybody knows. Whoever knows it will conclude something about Lou, rightly or wrongly, that Lou has never told the city.</figcaption>
</figure>

The conclusion can be wrong: perhaps three people have left, and two have come. But people do conclude, and here they are probably right. Each number alone was harmless. Danger came from combining it with something that others knew already. In 2000, Latanya Sweeney calculated that date of birth, gender, and postal code together probably point to a single person for 87% of the people in the United States [10]. In 2006, Philippe Golle repeated the calculation. It gave 61% for the same census and 63% for the next one, and Golle could not explain the difference [11]. **Evidence: strong.** This holds for "most people", and not for the exact 87%. So "we have removed the names" does not mean that a table is anonymous.

What helps for small tables is simple. Do not publish numbers from 1 to 4. (The limit is a choice, and 5 is a common one.) If the total is published as well, one hidden number can be calculated from the others, so hide a second one. This does not help against Figure 35.7, since 12 and 11 are both large enough. There, only something else helps: do not publish each month what is enough once a year, or say "about ten". For larger data, there are stronger methods, which add a little chance to each answer.

### Check yourself

The center puts a photo wall on its page: "Our groups, live!" A camera takes a picture of the hall every hour. Everybody who enters sees a sign. Name three questions that you ask before you write a line of code.

<details><summary>Answers</summary>

For example: What is it for, and is there a way without people in the picture (an empty hall, a drawing, one photo per year for which all have been asked)? Can one see who comes to which group, for example on Thursday evening? How long do the pictures remain, on our server and in the copies that others make? And who can say no? A sign at the door is no free choice for somebody who has to enter.
</details>

## 35.3 The program works, and that is the problem

### An order

James Liang was an engineer at Volkswagen, and led the group for diesel engines in the United States. The software of these engines recognized when a car was being tested. In the test, a car stands on rollers: the wheels turn, but the car does not move. Then the engine ran clean. On the road, it did not, and gave off up to 40 times more than the law allows. This software was in 11 million cars [12].

<figure>
<img src="../figures/fig35-8.svg" width="680" alt="On rollers the wheels turn and the car stands. On the road it moves. Is this a test? Yes: run clean. No: run dirty.">
<figcaption><b>Figure 35.8</b> The decision in the software of the cars, simplified. As code, there is nothing wrong with it: one condition, two settings. Its only purpose was to pass the test.</figcaption>
</figure>

Liang had overseen this function, and pleaded guilty. In 2017, the sentence was 40 months in prison and a fine of 200,000 dollars. The defense had argued that Liang followed orders out of misguided loyalty to the employer. The judge gave a fine ten times as high as the prosecutors had asked for. And Liang was not at the top: among the eight people who had been charged until then, Liang was the lowest in rank.

Look at it with the eyes of the earlier chapters. The software did what was wanted from it, in 11 million cars, for years. No test in this book would have found a fault. Some engineers objected inside the company, but they did not go to an authority [17].

### No order at all

The second case does not begin with a plan to deceive. From 1999 on, the British Post Office used a program called Horizon for the accounts of its branches. Sometimes it showed that money was missing. The people who ran the branches were held responsible for it. Between 1999 and 2015, more than 900 of them were prosecuted, for theft or false accounts [13]. Many said that they had taken nothing. In February 2006, somebody at the maker of the program wrote about one of its faults that it had been around for years [14]. From 2013 on, experts whom the Post Office itself had asked criticized the program in their reports, and the Post Office rejected this [14].

<figure>
<img src="../figures/fig35-9.svg" width="680" alt="The program says that money is missing. Explanation one: the person took it, examined from 1999, more than 900 prosecuted until 2015. Explanation two: the program is wrong, signs known for years and disputed, examined by a court in 2019.">
<figcaption><b>Figure 35.9</b> Money is missing in the program. There are two explanations. People were prosecuted for the first one. Signs of the second one were known for years, and were disputed until a court examined them.</figcaption>
</figure>

In December 2019, a court examined the faults of the program one by one, with the lists that its makers had kept themselves. The judge found that the first version had not been even remotely robust, and that the makers had known of faults that could change the accounts [14]. Hundreds of convictions were later canceled by a law.

No single line of code was a crime here. Faults are normal, as you know from this book. The injustice against these people grew out of a sentence: "the computer is right". Every engineer who had a list of faults on the desk, and knew what the accounts were used for, held a piece of the truth. So a duty follows for you that stands in no specification: **say what your program does not know.** If people can lose money, work, or freedom by a number, there must be a way to doubt it, and somebody who has to look.

### A small order

Most cases are smaller. "Make the button for leaving gray, and the other one large and green." In 2019, researchers searched some 11,000 shops on the web with a program and found 1,818 cases of such pressure. On 183 of the shops, it was openly false, for example a countdown that begins again, or an invented buyer (our example: "Anna from Berlin has just bought this") [15]. They are called **dark patterns**: a page that is built in such a way that people do what they did not want to do.

Somebody ordered each of them, somebody programmed it or bought it ready-made, and the tests were green.

### Check yourself

For the self-help group on Thursday, the city wants "only the names, in order to plan the rooms better". What do you answer, and what do you offer?

<details><summary>Answers</summary>

No to the names. That somebody comes to this group is information about their health, which is especially protected in most laws, and planning does not need it. Ask what the goal is: the size of the room. Offer what serves it: "between 8 and 15 people, every Thursday from 6 to 8 p.m.". And ask yourselves why you have such a list at all. If only the leader of the group knows the names, nobody can demand them from you.
</details>

## 35.4 What to do on such a day

### Do rules help?

The ACM, the largest society of computer scientists, has a code of ethics [16]. It says, among other things, that one should avoid harm, be honest, and respect privacy, and that the public good comes first. It is short and worth reading. Does it change what people do?

Researchers of an American university tried it in 2018 [17]. 63 students and 105 developers got eleven short stories in which a developer has to decide something. By chance, half of them were first shown the code and asked to use it. The other half was only told that the company has high standards. Earlier trials in other professions had disagreed: in several, people decided better with a code in front of them, and in others, it changed nothing.

<figure>
<img src="../figures/fig35-10.svg" width="680" alt="168 people, 63 students and 105 developers, by chance in two groups. One was shown the code. Both decided about eleven stories. No clear difference.">
<figcaption><b>Figure 35.10</b> The experiment on the code of ethics. The decisions of the two groups did not differ in a way that one could distinguish from chance.</figcaption>
</figure>

**Evidence: disputed.** It was a real trial with a comparison group, but with invented stories, a short text, one moment, and too few people to see a small effect. It does not show that rules are useless. It only warns against the hope that a page to read is enough. The authors ask for research on other ways, for example with cases from the news, like the two that you have just read.

### Before, not after

What can one do that has a chance? After ten years, nobody at Volkswagen could simply switch the function off. So the best moment is the first one, when nothing has been built. Four questions belong into the talk about a new wish, next to "what does it cost?":

1. **Who is affected** and does not sit at this table?
2. **What happens to them if it is wrong?** Can they notice it, and object?
3. **What could somebody do with it** for whom it was not made?
4. **Would we tell them** openly how it works?

The fourth one is the strongest. Volkswagen could not have written the condition of Figure 35.8 into the manual.

### If the answer is bad

<figure>
<img src="../figures/fig35-11.svg" width="680" alt="Five steps: ask, propose something else, write it down, say no, go outside.">
<figcaption><b>Figure 35.11</b> Five steps, from the cheapest to the most expensive. Most cases end at the second one. Nobody has to begin at the bottom, and for danger to life, one may jump.</figcaption>
</figure>

**Ask.** "What is this for?" Often the wish was not thought through, and everybody is glad about the question. **Propose something else** that reaches the goal, as with the rooms for Thursday. **Write it down**, with a date, to the person who decides: what the risk is, and what you recommend. This is no trick for later. A written risk needs an answer. **Say no** for yourself, and look for others who see it in the same way, since two are more than twice as strong as one. **Go outside**, to an authority or a journalist, if people are in danger and nobody inside listens. This can cost you a lot. In many countries, a law protects such people, but not from everything. Get advice before.

You will not win each time. And not each thing that you dislike is wrong. The purpose of the steps is a different one: that nobody has to say later "I had a bad feeling, but nobody asked me".

### Check yourself

You find out that a program of your company calculates the wages of 3,000 drivers, and that it rounds down each trip to full minutes. Per trip, it is on average half a minute. "It has always been like this," says your colleague. Is it a fault, a decision, or a wrong? What do you do first?

<details><summary>Answers</summary>

You do not know yet, and this is why you ask first. Calculate the size: with 20 trips a day, it is 10 minutes per driver, and 500 hours for all, every day. Then ask who has decided it, and whether the drivers know. If it is written in the contract and the law allows it, it is a decision, about which one can have an opinion. If nobody knows of it, it is a fault with a victim, and it belongs in writing to somebody who can decide, with the number and a proposal: calculate in seconds, and pay the difference.
</details>

## 35.5 Two more questions

### What a machine may do here

- **Let it search**: for places in which a name is stored, for licenses in the list of parts, for files without any. It reads faster than you, and you check its list against a real search.
- **Do not give it what you may not give to anybody.** A log with names that you copy into a foreign service has left the house. Ask first where the text goes and how long it stays there. An invented example with the same form does the job as well.
- **Do not ask it whether something is legal**, and stop there. It gives a confident answer for the wrong country or the wrong year. "Which questions should I ask a lawyer?" is a good use.
- **The responsibility does not move.** "The agent has proposed it" is the new "I was following orders".

### Limits

We have looked at two laws from far away, and at one side of each license. Patents, trademarks, contracts, and rules for special fields such as medicine or finance are missing completely. The lab uses rules that are simpler than the real ones.

For ethics, the chapter has given you questions and cases, but no measuring instrument. People with good reasons can come to different answers. What one can demand is that the question is asked, by somebody, before the program is installed.

On February 26, 2028, a job in the night deleted the last of our copies with Lou's name. Vera has written the function for the photos herself. It has 30 lines. And the city got its number for Thursday: "8 to 15".

## Summary

- Without a license, you may do almost nothing. Permissive licenses want a name, copyleft wants the source when you give the program away, and network copyleft wants it also for a service with a changed program.
- Decide about a license before you build a part in. Conditions add up.
- Data about a person is in more places than the program knows. A deletion needs a list, a date for the copies, and an honest answer.
- A hash of something that one can guess hides nothing. Two harmless numbers can point to one person. The best protection is not to collect.
- A program can fulfill its specification and do wrong. Ask who is affected, what happens if it is wrong, and whether you would explain it openly.
- Ask early, propose something else, write it down. "The computer is right" is not an argument.

## Lab 35. Letting go

You write five small tools for this chapter's duties and use them on a folder in which Lou has left traces. It takes about 120 minutes. Download [lab-35.zip](https://leorium.com/software-engineering/downloads/lab-35.zip) and run `sh run.sh`. 0 of 12 checks pass before you start.

1. **Licenses** (25 minutes): `problems` says which parts do not fit into a program, by simplified rules.
2. **Forgetting** (30 minutes): `forget` removes a person from a text without touching Louise, and `expired` finds the copies whose time is over.
3. **Guessing** (15 minutes): `crack` finds telephone numbers behind their hashes.
4. **A table for the public** (30 minutes): `safe` hides small numbers, and also those from which one can calculate them.
5. **The folder** (20 minutes): answer the five questions in `answers.txt`.

<details><summary>Hints</summary>

- A word ends where no letter, digit, or `_` follows. In Python's `re`, `(?!\w)` says exactly this.
- A name can contain signs with a special meaning: `re.escape`.
- Which copy must never be deleted, even if all are too old?
- For `safe`: what does a reader know who has the total and all numbers that are not hidden?

</details>

## Quiz 35

1. You find a useful program in a public repository. There is no file with a license. The author has not been seen for five years. What may you do, and what do you do?
2. A company changes a program under the AGPL and uses it (a) only for its own accounts, (b) as a page for its customers. In which case does it have to offer the source, and to whom?
3. **Find the flaw.** "Our app is legal: we use only open-source parts, and open source means free."
4. A list has the postal code, the year of birth, and the illness of 400 people, without names. What do you ask before you publish it?
5. A company stores the four-digit PIN of its doors as SHA-256. How many hashes does an attacker need at most? Does a random addition (a *salt*) for each PIN help?
6. A table says: group A 14, group B hidden, group C 9, total 26. What was hidden, and how do you repair the table?
7. A user asks for deletion. Three weeks later, a disk fails, and you restore a copy that is four weeks old. What has happened, and which small list prevents it?
8. **Defend or refute.** "The engineers of the diesel software are not guilty. They fulfilled the specification of their employer."
9. In the Horizon case, the makers had a list of known faults. Who should have learned of it, and at which moment?
10. **Compare.** A shop shows "only 2 left!". When is this information, and when is it a dark pattern? How would you test it?
11. The trial with the code of ethics found no difference. Somebody concludes: "So teaching ethics is useless." Give two reasons why this does not follow.
12. **Design.** The center wants to unlock its doors by face recognition, "since keys get lost". Go through the four questions of Section 35.4, and propose something else that reaches the goal.

<details><summary>Answers</summary>

1. You may look at it, and in general not copy, change, or pass it on. Write to the author, and ask for a license. Without an answer, write your own from the description of what it does, or look for another one. Five years of silence are no permission.

2. (a) To nobody outside: only the company itself uses it. (b) To the customers who use the page. They must be offered the source of the changed version.

3. "Open source" means that one gets the source and certain rights, under conditions. A part under the GPL in a closed app that is given away violates them, and even MIT demands that its text be kept. Being free of charge is a different thing.

4. How many people share each combination of postal code and year? If it is one or a few, neighbors will recognize them, and then they know the illness. Is the full postal code needed for the purpose, or would the region and an age range of ten years be enough? And have these people agreed to a publication?

5. 10,000. With a salt that is stored next to it, the attacker needs 10,000 *for each door*, instead of 10,000 for all together. This is still nothing. Too few possibilities cannot be repaired by hashing. Limit the number of attempts at the door, and protect the list.

6. 26 − 14 − 9 = 3. Hide a second number as well (the smallest of the others, 9). Then one only knows that B and C have 12 together. Or write them as one row, "B and C: 12". Or do not publish the total.

7. The person is back. A list of the deletions, with a number or another sign instead of the name and the date, must live outside the copies, and be applied after each restoring. It contains as little as possible, and it can be emptied when the oldest copy is younger than the deletion.

8. Refute, but look at the shares. Whoever knowingly writes something for deceiving takes part in it. Liang pleaded guilty, and the argument of loyalty did not prevent prison. The company and those who ordered it bear more. The specification says what is ordered, not what is allowed.

9. At the latest, each time when an account was used as proof against a person: this person, their lawyer, and the court. Before that, the Post Office as the customer, regularly, and the branches ("known faults" on a page). Support must not answer "you are the only one" if there is a list.

10. It is information if it is true and helps with the decision. It is a trick if the number is invented or chosen in order to press. Test: reload the page some times, on several days, or from another computer. Does the number fit a real stock? Would the shop explain openly where it comes from?

11. It tested the reading of one code at one moment, and not teaching with cases over a longer time. It measured answers to invented stories, and not behavior in a company. And "no difference found" with 168 people does not exclude a small one.

12. Affected are also children, visitors, and people who do not want this. If it is wrong, somebody stands outside in the rain, perhaps more often the same people. A list of faces can be used to follow people, and a stolen face cannot be changed like a key. Would we tell all this openly at the door? Another way: a code on paper or on the telephone that is valid only for the time of the booking. It reaches the goal, and nothing needs to be stored.

If you missed question 1, 2, or 3, reread Section 35.1. For 4 to 7, reread 35.2, for 8, 9, or 10, reread 35.3, and for 11 or 12, reread 35.4.
</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| copyright | 著作權 | permissive license | 寬鬆授權 |
| copyleft | 著佐權 | network copyleft | 網路著佐權 |
| personal data | 個人資料 | pseudonym | 假名 |
| anonymous | 匿名 | dark pattern | 黑暗模式 |
| code of ethics | 倫理守則 | license | 授權條款 |

## References

1. GitHub, ["No license"](https://choosealicense.com/no-permission/), Choose a License, read December 28, 2026.
2. S. Baltes and S. Diehl, ["Usage and attribution of Stack Overflow code snippets in GitHub projects"](https://arxiv.org/abs/1802.02938), *Empirical Software Engineering*, 2018.
3. ["Jacobsen v. Katzer"](https://en.wikipedia.org/wiki/Jacobsen_v._Katzer), 535 F.3d 1373 (Fed. Cir. 2008), summary in Wikipedia, read December 28, 2026.
4. R. Trollope, ["Redis is now available under the AGPLv3 open source license"](https://redis.io/blog/agplv3/), May 1, 2025.
5. United States Copyright Office, [*Copyright and Artificial Intelligence, Part 2: Copyrightability*](https://www.copyright.gov/ai/Copyright-and-Artificial-Intelligence-Part-2-Copyrightability-Report.pdf), January 2025.
6. J. Mullin, ["Victory! Appeals court rejects expansive new copyright claim"](https://www.eff.org/deeplinks/2026/09/victory-appeals-court-rejects-expansive-new-copyright-claim), Electronic Frontier Foundation, September 16, 2026. The EFF had supported the winning side.
7. European Union, General Data Protection Regulation, articles [4](https://gdpr-info.eu/art-4-gdpr/), [5](https://gdpr-info.eu/art-5-gdpr/), [17](https://gdpr-info.eu/art-17-gdpr/), and [33](https://gdpr-info.eu/art-33-gdpr/).
8. Taiwan, [Personal Data Protection Act](https://law.moj.gov.tw/ENG/LawClass/LawAll.aspx?pcode=I0050021), changed November 11, 2025.
9. D. Goodin, ["Poorly anonymized logs reveal NYC cab drivers' detailed whereabouts"](https://arstechnica.com/tech-policy/2014/06/poorly-anonymized-logs-reveal-nyc-cab-drivers-detailed-whereabouts/), Ars Technica, June 2014.
10. L. Sweeney, ["Simple demographics often identify people uniquely"](https://dataprivacylab.org/projects/identifiability/paper1.pdf), Carnegie Mellon University, 2000.
11. P. Golle, ["Revisiting the uniqueness of simple demographics in the US population"](https://crypto.stanford.edu/~pgolle/papers/census.pdf), 2006.
12. K. McCarthy, ["VW engineer sent to the clink for three years for emissions-busting code"](https://www.theregister.com/2017/08/25/vw_engineer_gets_3yrs_for_emissionbusting_sw/), The Register, August 25, 2017.
13. BCS, ["Post Office Horizon scandal report volume one"](https://www.bcs.org/articles-opinion-and-research/post-office-horizon-scandal-report-volume-one-bcs-response/), July 2025. On the canceled convictions: [speech of the minister](https://www.gov.uk/government/speeches/post-office-minister-responds-to-horizon-it-inquiry-report), July 2025.
14. High Court of Justice, [*Bates and others v Post Office Limited*, judgment no. 6](https://www.judiciary.uk/wp-content/uploads/2019/12/bates-v-post-office-judgment.pdf), December 2019.
15. A. Mathur and others, ["Dark patterns at scale"](https://arxiv.org/abs/1907.07032), *CSCW*, 2019.
16. ACM, [*Code of Ethics and Professional Conduct*](https://www.acm.org/binaries/content/assets/about/acm-code-of-ethics-booklet.pdf), 2018.
17. A. McNamara, J. Smith, and E. Murphy-Hill, ["Does ACM's code of ethics change ethical decision making in software development?"](https://jssmith1.github.io/assets/pdf/FSE18_NIER.pdf), *ESEC/FSE*, 2018.
