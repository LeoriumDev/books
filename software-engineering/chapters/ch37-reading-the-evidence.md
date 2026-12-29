# Chapter 37. Reading the evidence

Monday, April 10, 2028. Kofi comes into the office with a printed page. "Large study: programs in some languages have fewer faults. C is among the worst." Then the sentence that everybody has expected: "Should we not write `slot` in another language?"

Tomas laughs. Mina does not. "It is a study," she says, "with 729 projects. We have one. Who are we to say that it is wrong?"

This is a fair question, and it deserves a better answer than laughing. In this book, each important claim has carried a small label: strong, medium, weak, disputed, opinion. Section 1.5 has shown you three questions behind these labels. In this extra chapter, you learn to give them yourself. We follow Kofi's study to its end, test some popular conclusions on real data, and finish with the question of what one does if the evidence is weak, as it nearly always is. After this chapter you should be able to:

- name four ways in which an honest study can come to a wrong result;
- calculate how often pure chance looks like a discovery;
- find a third cause behind two numbers that rise together;
- recognize when a measure has stopped measuring;
- decide something sensible although nobody knows for sure.

## 37.1 One study, read twice

### What it said

In 2014, researchers looked at 729 projects on GitHub, in 17 languages, with 80 million lines of code [1]. For each project, they counted how many of its changes were repairs. Then they calculated which languages had more repairs than the average, and tried to remove other influences, such as the size and the age of the projects. The result: C, C++, JavaScript, and some others had more, and Haskell, Scala, TypeScript, and some others had fewer. The authors themselves called the effect modest. More than a hundred papers cited the study, and many blogs passed the result on. The word "modest" was often lost on the way.

### What was left of it

In 2019, a second group took the same data and tried to get the same results [2]. It is worth following what they found, step by step.

<figure>
<img src="../figures/fig37-1.svg" width="680" alt="2014: 11 languages connected with faults. Checks: wrong files, wrong repairs, many comparisons. 2019: 4 languages remain, with a very small effect.">
<figcaption><b>Figure 37.1</b> The way of a result. The original study connected eleven languages with more or fewer faults. After the second look, four remained, and their effect was very small.</figcaption>
</figure>

**Which files were counted?** Of the 41 projects of the language TypeScript, only 16 contained any TypeScript. The others, such as Bitcoin, had files with the ending `.ts`, too. But in these projects, such files hold translations of the menus. A program had counted them as code.

**What is a repair?** The study took a change as a repair if its message contained a word such as "fix", "error", or "bug". The second group let developers read a sample. In their judgment, 36% of the changes with this mark were no repairs of a fault.

**Could it be chance?** The study tested many languages at the same time, and it did not take into account that among many tests, some always succeed by chance. We come to this in the next section.

After all corrections, four of the eleven languages were still connected with the number of repairs: C++ with more, and Clojure, Haskell, and Ruby with fewer. C, the reason for Kofi's visit, was no longer among them. And for these four, the second group calls the effect exceedingly small.

### The answer of the first group

The story does not end here. In the same year, the authors of 2014 replied [6]. They examined twelve of the changes that the others had rejected as repairs, and found that ten of them were real repairs. So the 36% are in doubt as well. They also pointed out that they had always spoken of a weak connection, and had warned that it could have other causes. And they wrote that both groups agree on the main point: the effect is small, and perhaps there is none.

**Evidence: disputed.** The two groups do not agree on how good the counting was. But nobody in this dispute says what Kofi's headline says. Whoever reads only the first paper believes too much, and whoever reads only the second one believes that everything was wrong. One learns most from the third.

Was the first study bad? No. Its authors gave the second group their data and a part of their programs when it asked, and only for this reason could others examine it. A study whose data nobody can see may have the same faults, and one will never know.

### We try it ourselves

Is the thing with the word "fix" really so serious? We took the changes of curl from 2021 to 2026 in `lib` and `src`. 1,191 messages contain a word that begins with "fix". (We left out changes of more than ten files, and those that a program had made.) We drew 40 of them by lot and read them.

<figure>
<img src="../figures/fig37-2.svg" width="680" alt="40 messages: 19 faults in the behavior, 17 about building and warnings, 4 about words in comments.">
<figcaption><b>Figure 37.2</b> Forty messages of curl with "fix", sorted by us. Only about half of them speak of a fault that a user of the finished program could meet.</figcaption>
</figure>

Four repaired a word in a comment. 17 made the program compile in some unusual environment, or silenced a warning. 19 seem to be real faults in the behavior, such as "http2: fix GOAWAY message sent to server". Another reader would sort a few of them differently, and in fact our second reader did. Forty messages are also few: with another 40, the share could easily be one third or 60% instead of 48%. But a program that counts "fix" as "fault" is certainly wrong very often.

This does not matter much if it is wrong in every language *in the same way*. It matters if the C projects have many "fix the build" messages, because C is compiled in so many environments. Then C looks bad for a reason that has nothing to do with faults.

### Check yourself

Somebody wants to find out whether teams with many tests have fewer faults, and counts the entries with the mark "bug" in their public lists. Name two reasons why a *better* team could have more entries.

<details><summary>Answers</summary>

A team with many tests finds more faults and writes them down before a user meets them. A careful team notes everything, and a careless one repairs without an entry, or not at all. A project with many users gets more reports, and perhaps it has many users because it is good. The entries count *found and written* faults, and not the faults that exist.
</details>

## 37.2 What chance can do

### Eleven languages without any difference

Let us invent a world in which the language does not matter at all. There are 11 languages, and 30 projects for each. In each project, about 35% of the changes are repairs, sometimes more, sometimes less, by pure chance. Now a researcher comes and compares each language with all others. The usual rule says: a difference counts as **significant** if chance alone would bring one so large in at most 5% of the cases.

We let a program invent this world 4,000 times. In 42% of the worlds, at least one language came out as "significantly better" or "significantly worse".

<figure>
<img src="../figures/fig37-3.svg" width="680" alt="Probability of at least one false discovery: 1 comparison 5 percent, 5: 23, 11: 43, 20: 64, 50: 92 percent.">
<figcaption><b>Figure 37.3</b> The probability that at least one of several comparisons looks like a discovery, although there is nothing to discover.</figcaption>
</figure>

You can almost calculate it by hand. For *one* comparison, chance stays quiet with a probability of 0.95. For eleven, it stays quiet everywhere with 0.95<sup>11</sup> = 0.57. So in 43% of the cases, something seems to be there.

This is no trick of bad people. Whoever looks at eleven languages, four kinds of faults, and three age groups has made 132 comparisons, and finds six or seven "discoveries" in pure noise. If only these are printed, each of them looks convincing. So ask: *how many things were compared, and which ones do I not see?* A good study says beforehand what it will test. This is called **preregistration**. Or it demands much more from each comparison if there are many.

### Small studies shout

A second effect is less known. Suppose that a new way of working really helps, by 5 points of 100. People differ a lot: about two thirds of them are within 20 points of the average. (Statistics calls these 20 points the **standard deviation**.) Many teams test it, each with 20 people on each side. We let the program play this 4,000 times, too.

- In only 13% of the studies is the difference significant. All others find "nothing", although there is something.
- And in these 13%, the difference is about 16 points on average, instead of 5.

<figure>
<img src="../figures/fig37-4.svg" width="680" alt="True effect 5 points. 20 people per side: clear in 13 percent of the studies, then 16 points. 80: 36 percent, 8 points. 320: 89 percent, 5 points.">
<figcaption><b>Figure 37.4</b> The true effect is 5 points. The bars show how large it is on average in those studies that report a clear result. The smaller the study, the larger the exaggeration.</figcaption>
</figure>

How does this happen? With 20 people, only a difference of about 12 points or more counts as significant. A small study can find the truth only if luck exaggerates it. If journals then prefer clear results, the small effects vanish, and the reader sees one impressive number after another. This is **publication bias**.

So a surprising, large effect from a small study is not twice as interesting. It is a reason to wait for the second study.

### Significant is not the same as large

With enough data, even a tiny difference becomes significant. If one compares a million changes, a difference of 0.3% can be certain, and still nobody needs it. Ask for the *size*, and for an interval around it: "between 1% and 24% faster" says more than "significant". If a report gives only the word and not the number, assume that the number was disappointing.

### Check yourself

A company tests 20 new colors for a button, each against the old one. One color brings 4% more clicks, "significant at the 5% level". What do you say, and what do you propose?

<details><summary>Answers</summary>

With 20 comparisons and no effect at all, one expects 20 · 0.05 = 1 such success, and at least one appears in 1 − 0.95<sup>20</sup> = 64% of the cases. So this is what one would see if colors did not matter. Proposal: test exactly this one color again, with new visitors, and decide before the test how many are needed. If it wins again, believe it. Expect less than 4%.
</details>

## 37.3 The third thing

### Many cooks

Let us now take a claim that everybody believes: "If many people work on the same file, it gets more faults." We test it with curl. There are 432 files that were changed between 2021 and 2026. We sort them by the number of people who changed them, and cut the list in the middle.

The files with few people had 0.33 repairs on average, and those with many people 6.43. This is more than 19 times as many! (We count messages with "fix". You know by now what this is worth, but it is the same for both groups.) One could write a headline.

<figure>
<img src="../figures/fig37-5.svg" width="680" alt="Many people compared with few people. Repairs per file: 19.5 times. Per line: about 4 times. Per change: 1.8 times.">
<figcaption><b>Figure 37.5</b> The same 432 files, the same repairs, three ways to compare. What was more than 19 times as many shrinks to less than two times.</figcaption>
</figure>

But the files with many people are also larger: 770 lines on average, against 147. More lines have more room for faults. If we count the repairs *per line*, 19 becomes about 4. And they are changed more often. If we count the repairs *per change*, it is 15% against 8%, so 1.8 times.

This is a **confounder**: a third thing that is connected with both. Important files are large, are changed often, *and* attract many people. So the headline "19 times" is worthless. But be careful with the opposite headline, too. If we compare only files of similar *size*, those with many people still have about four to eight times as many repairs. And with a similar number of *changes*, it is about two to four times. Something may be left for the people. And the comparison per change has a weakness of its own: a file with one single change can have only one person. The two numbers can hardly be separated here. The honest result is: much of the effect comes from other causes, and this count cannot tell whether all of it does.

And there is a second trap. Which way does the arrow point? Perhaps many people cause faults. Or a file with many faults brings many people, since everybody has to repair something in it. The numbers are the same in both cases. To find the direction, one needs something that happens *before* the other, or better, a trial in which chance decides.

### When the parts say the opposite

It can be worse. The following numbers are invented, but the effect is real. A team reviews some changes with a checklist and others without. It counts how many changes had a fault later:

| | with the checklist | without it |
|---|---|---|
| small changes | 10 of 100 (10%) | 45 of 300 (15%) |
| large changes | 90 of 300 (30%) | 35 of 100 (35%) |
| **all** | **100 of 400 (25%)** | **80 of 400 (20%)** |

With the checklist, small changes have fewer faults. Large changes have fewer faults as well. And all together have *more*. There is no error in the table. Please check it.

<figure>
<img src="../figures/fig37-6.svg" width="680" alt="Share of changes with a fault. Small: with checklist 10, without 15 percent. Large: 30 and 35 percent. All: 25 and 20 percent.">
<figcaption><b>Figure 37.6</b> The checklist wins in both groups and loses in the sum, because it was used mostly for the large changes.</figcaption>
</figure>

The reason is that people took the checklist mainly when a change was large, and large changes have more faults anyway. This is called **Simpson's paradox** [3]. Which row is right? Here the two upper ones, since the size was given before somebody chose the checklist. But no formula tells you this. You must know how the numbers came about.

### Chance as a tool

The best remedy is old and simple: let a coin decide who gets the checklist. Then small and large changes, careful and careless people, Mondays and Fridays are distributed equally on both sides, on average, and also all the things that nobody has thought of. This is why a good **randomized trial** can say more about causes than a much larger number of observed projects.

In our field, trials are rare. They cost a lot, and so they are often small, short, and done with students. Then the other weakness appears: the question is answered cleanly, but for a situation that is not yours.

### Check yourself

"Developers who write many comments in reviews are promoted more often. So I will write more comments." Draw two other explanations as arrows.

<details><summary>Answers</summary>

For example: experience → many comments, and experience → promotion. Or: promoted soon (already chosen for a leading role) → gets more changes to review → writes more comments. In both cases, more comments without the cause bring nothing, except annoyed colleagues. (And as soon as the comments are counted for a promotion, the next section begins.)
</details>

## 37.4 When a number becomes a target

### The points of the team

In Section 33.4, velocity was a useful number: a team counts the points that it finishes in two weeks, and so it knows how much to take next time. Then a manager sees the curve and says: "Very good. Next quarter, please 20% more."

<figure>
<img src="../figures/fig37-7.svg" width="680" alt="Ten sprints. Points: 30, 31, 29, 30, then 33, 36, 39, 42, 45, 48. Finished wishes: always about 6.">
<figcaption><b>Figure 37.7</b> An invented team. From the fifth sprint on, its velocity is a target. The points rise by more than half. The number of finished wishes stays the same.</figcaption>
</figure>

Nobody has cheated. When somebody asks "five points or eight?", and eight is good for everybody, it becomes eight, a little more often each time. The number still rises and falls, but it no longer tells how much was done. The team has lost its own instrument as well: it does not know any more how much it can take.

The observation has a name, **Goodhart's law**, after an economist who wrote about it in 1975. In its popular form, it says that a measure which becomes a target is no longer a good measure [4]. You have already met it several times: coverage as a target brings tests without checks (Chapter 7), and a minimum number of comments per review brings remarks about spaces (Chapter 13).

### What one can do

Not measuring is no solution. But one can make it harder for the number to lose its meaning.

- **Let it belong to those who can use it.** A team may measure itself. As soon as the number goes to the boss's boss, it changes.
- **Use pairs that pull in opposite directions.** Speed together with the share of failed deployments. One of them alone is easy to improve.
- **Prefer results to activity.** Not lines, changes, or points, but "how long does Ana wait for a wish?".
- **Look behind it at times.** Read five entries. A number for which nobody reads the cases any more is already half dead.

### Check yourself

A company with AI tools measures "the share of the code that was written by a machine" and wants it to be 50% by summer. What will happen? Which two numbers would you use instead?

<details><summary>Answers</summary>

It will be 50% by summer. People will let the machine write what they would have written faster themselves, will accept longer code, and will not delete anything. Whether the work became faster or better, the number does not say. Instead, for example: the time from the wish to its use, together with the share of changes that had to be repaired or taken back within a month. Both existed before the tool, so one can compare.
</details>

## 37.5 Measuring what one cannot see

Some things in this book are called "easy to understand". Can one measure this? There are many formulas: the number of lines, of branches, of names, the length of the names, and so on. Tools give marks with them, and some companies refuse a change if the mark is too bad.

A group of researchers tested it in the only honest way [5]. They let 63 people, more than half of them students, read pieces of code, and measured whether they had understood them: by questions about the code, by the time needed, and by asking them. In all, there were 444 such readings. Then they compared this with 121 different numbers that one can calculate from the code, its documentation, and its readers.

<figure>
<img src="../figures/fig37-8.svg" width="680" alt="121 numbers from the code against 444 readings by 63 people: none captures understanding.">
<figcaption><b>Figure 37.8</b> 121 numbers, compared with what people had really understood. None of them could stand in for it.</figcaption>
</figure>

None of the 121 numbers captured it. When several were combined, it became a little better. How much better is disputed: another group analyzed an earlier part of the same data and was more hopeful, and the authors looked again and found it still far from useful. **Evidence: medium.** It is one set of data, with short pieces of code. But the study examined many of the formulas that are used in practice, and those who sell them should have to show the opposite.

There is a general question behind this. A **proxy** is a number that stands for something that one cannot measure directly: "fix" for faults, points for work, a mark for understanding. A proxy is allowed. But somebody must have tested *once* whether it goes together with the real thing. If you do not find this test, you do not know what the number measures.

For your own team, there is a cheaper way. Give a colleague the code, ask what it does for a certain input, and look at the clock. It takes five minutes, and it measures the thing itself.

## 37.6 Deciding anyway

### How good is our evidence?

Now we turn the instrument on ourselves. This book has graded its important claims. Here they are, all together.

<figure>
<img src="../figures/fig37-9.svg" width="680" alt="Grades of the claims: strong 13, medium 81, weak 42, disputed 12, opinion 18.">
<figcaption><b>Figure 37.9</b> The grades of all claims in this book that got one.</figcaption>
</figure>

Not even one in ten is strong. A quarter is weak. This is the real state of our field, and not a weakness of single authors. Software changes quickly, companies keep their numbers secret, good trials are expensive, and people cannot forget what they have already learned in the first half of an experiment.

Is everything just a matter of taste, then? No. "We do not know exactly" is something different from "anything goes". There are four ways to use weak evidence well.

**Ask what a mistake costs.** Small steps and a way back make most decisions cheap. If you can undo it in an hour, you need no study. Try it.

**Look for reasons that do not depend on studies.** That a race between two threads can lose a booking is not a statistical claim. One can show it. Much of this book rests on such mechanisms: what a compiler does, how a queue grows, why a copy on the same disk does not help. Studies are needed where people are involved.

**Let several weak things add up**, if they are independent. Three studies with the same fault are one study. An experiment with students, a count from a large company, and the experience of an old project, each with *different* weaknesses, are together much more than each one alone.

**Measure at home.** Your own numbers are small, but they come from your situation.

### Back to Kofi

What does this mean for `slot`? The team writes it down on half a page:

<figure>
<img src="../figures/fig37-10.svg" width="680" alt="Four questions lead from the study to the decision: study, mechanism, own numbers, price. Decision: stay. The calendar reader would move first, after the next fault of this kind.">
<figcaption><b>Figure 37.10</b> From a headline to a decision. The study itself decides almost nothing. What decides is what the team knows about its own faults.</figcaption>
</figure>

1. *What does the study say?* That languages differ very little in the share of repairs, and that C does not stand out. This does not support a change.
2. *Is there a mechanism?* Yes, and a strong one. In C, a name of 38 letters can be written behind a record of 32 bytes. In many other languages, this cannot happen. In Android, 76% of all *security* holes in 2019 were faults in the memory, and the share fell when new code was written in safer languages (Chapter 29).
3. *What do our own numbers say?* The team looks at its last 40 repairs. Four of them were faults in the memory, and three of these were in the reader of calendars: a line without a colon and a line that was too long (Chapter 21), and the name of 38 letters (Chapter 36).
4. *What does it cost?* A rewrite would take many months in which Ana gets nothing new (Section 36.5). A new module in another language would take some days of learning.

The decision: `slot` stays as it is. The part that reads calendars, the one that takes apart whole files from strangers, is the first candidate for a safer language. The decision ends with a sign: "We move it as soon as the next fault of this kind is found there."

Kofi's page did not decide this. But without it, nobody would have asked.

### Check yourself

Your team argues about whether pair programming should become the rule. You find four studies: two with students, small, with a positive result; one of a company that sells training; and one large count without a difference. Write a recommendation in three sentences.

<details><summary>Answers</summary>

For example: "The studies do not show a clear advantage. We try it for four weeks with the kind of work where a second head should help most by its mechanism, difficult changes in unknown code, and note the time and the faults found later. After that, those who did it decide, and until then nobody is forced." The point is to say how certain you are, to make the step small, and to name what would change your mind.
</details>

## 37.7 Two more questions

### What a machine may do here

- **Good:** finding the second study. "Has anybody repeated or contradicted this?" is a question that people forget to ask. Open each source that it names, since invented ones look just like real ones.
- **Good:** explaining a method in a paper that you do not know, and writing a small simulation for it. You check the simulation with a case whose answer you know.
- **Dangerous:** "What do studies say about X?" The answer is smooth. It mixes strong and weak studies in the same tone, and prefers what is repeated often. The headline about languages is repeated much more often than its correction.
- **Dangerous:** letting it search in your data until something turns up. It can make 1,000 comparisons in a minute. You have seen what eleven can do.

### Limits

This chapter is no course in statistics. We have used one simple rule for "significant", and in our invented worlds, all projects follow the same smooth distribution. Real data are rougher. There are better methods for several causes at the same time. All of them need the same thing first: somebody who knows how the data came about.

Our own examples are small. Two readers sorted the 40 messages, and curl is one project. The table with the checklist and the team with its points are invented, in order to show an effect clearly. The number of 40 repairs is invented, too.

And the grades in this book are judgments. Another careful reader would give some of them differently. The sources stand at the end of each chapter so that you can do exactly that.

## Summary

- Ask what was really counted. "Fix" in a message is not a fault, and an ending of a file is not a language.
- Many comparisons always find something. With eleven and no effect at all, it happens in more than 40% of the cases.
- Small studies that report a clear result exaggerate it. Wait for the second one, and ask for the size, not for the word "significant".
- Two numbers can rise together because of a third one. Compare equal with equal, ask which came first, and say what remains open.
- A measure that becomes a target stops measuring. A proxy must have been tested against the real thing.
- Weak evidence is no excuse for doing nothing. Look for the mechanism, count at home, take small steps, and write down what would change your mind.

## Lab 37. Two headlines

You examine two claims with real and invented data and write the tools for it yourself. It takes about 120 minutes. Download [lab-37.zip](https://leorium.com/software-engineering/downloads/lab-37.zip) and run `sh run.sh`. 0 of 12 checks pass before you start.

1. **Many cooks** (45 minutes): with `files.csv`, the 432 files of curl, repeat the comparison of Section 37.3 with `halves`, `ratio`, and `within`.
2. **Chance** (40 minutes): `shuffled` tells how often a difference as large as yours arises when chance deals the cards, and `any_of` calculates what many comparisons do.
3. **The checklist** (15 minutes): `flips` finds out whether a table says the opposite in its parts.
4. **The questions** (20 minutes): `answers.txt`.

<details><summary>Hints</summary>

- For `halves`, files with the same number need a fixed order. The docstring names it.
- `shuffled`: put both groups into one pot, mix it, and deal two new groups of the same sizes.
- Compare with `>=`, since the real difference is one of the possible ones.
- For `flips`, compare fractions, not only their numerators.

</details>

## Quiz 37

1. A tool compares 8 independent measures between two teams that work equally well. How probable is at least one "significant" difference at the 5% level?
2. **Find the flaw.** "Projects with a security policy have reported more security faults than those without. So the policy does harm."
3. A study with 12 people finds that a new editor makes them 60% faster. What do you expect from a repetition with 200 people, and why?
4. In the table of Section 37.3, how large would the total shares be if the checklist had been used for 200 small and 200 large changes, and the same without it?
5. Why does it not help to simply take more projects from GitHub if the way of counting "repairs" is wrong?
6. A manager wants to reduce the time until a request is reviewed, and makes it a target. What will happen, and which second number do you place next to it?
7. Somebody shows that code with long functions has more faults per *file*. Which third thing do you suspect first? What do you compare instead?
8. **Defend or refute.** "The study on languages was corrected, so one cannot believe studies at all."
9. What is the difference between "we found no effect" and "there is no effect"? Use the study with 20 people on each side.
10. **Compare.** A trial with 30 students for one hour, and the numbers of a company over two years with 3,000 developers and without a comparison group. For which question would you trust which one more?
11. Your own team had 9 faults in the last month before a new rule, and 5 in the month after it. What do you conclude?
12. **Design.** Your team wants to know whether an AI tool makes it faster. Plan a small trial for six weeks: who decides which task is done with it, what do you measure, and what do you write down beforehand?

<details><summary>Answers</summary>

1. 1 − 0.95<sup>8</sup> = 0.34, so about one third.

2. *Reported* faults. A project with a policy tells people where to report, and it is probably larger and more in use, so more people search. The arrow may also point backward: after many faults, one writes a policy.

3. A much smaller effect, perhaps none. With 12 people, only a very large difference is seen as clear, so a study that is printed has probably had luck in this direction. In addition, novelty is fun for an hour.

4. With: 200 · 10% + 200 · 30% = 80 of 400, 20%. Without: 200 · 15% + 200 · 35% = 100 of 400, 25%. Now the total agrees with the parts, since both sides have the same mixture.

5. More data make chance smaller, but not a fault in the way of counting. The wrong number only becomes more precise.

6. The first answer comes quickly ("I'll look at it tomorrow"), or requests are waved through. Next to it: the time until the change is *merged*, or the share of changes that need a repair within a month.

7. The size of the file. Long functions stand in long files, and these have more of everything. Compare files of similar length, or faults per 1,000 lines, and also ask how often they are changed.

8. Refute. It was examined and partly corrected *because* it was a study: with data, a method, and other people who could repeat it. An opinion cannot be corrected in this way. What one should not do is believe a single one.

9. With 20 people on each side, a real effect of 5 points was missed in 87% of the studies. "Not found" there means almost nothing. One can say "there is no large effect" only if the interval around the result excludes large values.

10. The trial for a clean "does this cause that?" in a small task, since chance has dealt the groups. The company for "what does it look like in real work, over a long time?". But without a comparison, one does not know what would have happened anyway. If both point in the same direction, this is worth more than either alone.

11. Hardly anything. Numbers this small vary strongly from month to month: 9 and 5 can come from the same process. And one often introduces a rule after a bad month, and then the next month is better even without it. Wait for more months, and look at the single faults: would the rule have prevented them?

12. For example: before each task, estimate its size, and then let a coin decide "with" or "without". Measure the time until it is merged, and the repairs within the following two weeks. Write down beforehand: the main number, how many tasks there will be, how you treat tasks that are broken off, and which difference would be large enough to pay for the tool. Do not count what people feel, but ask them as well, since the two often disagree (Section 1.5).

If you missed question 1, 3, or 9, reread Section 37.2. For 2, 4, 7, or 10, reread 37.3, for 5, reread 37.1, for 6, reread 37.4, and for 8, 11, or 12, reread 37.6.
</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| significant | 顯著 | confounder | 干擾因子 |
| randomized trial | 隨機試驗 | publication bias | 發表偏誤 |
| preregistration | 預先註冊 | proxy (measure) | 替代指標 |
| Simpson's paradox | 辛普森悖論 | Goodhart's law | 古德哈特定律 |
| standard deviation | 標準差 | | |

## References

1. B. Ray, D. Posnett, V. Filkov, and P. Devanbu, ["A large scale study of programming languages and code quality in GitHub"](https://web.cs.ucdavis.edu/~filkov/papers/lang_github.pdf), FSE 2014.
2. E. Berger, C. Hollenbeck, P. Maj, O. Vitek, and J. Vitek, ["On the impact of programming languages on code quality: a reproduction study"](https://arxiv.org/abs/1901.10220), *ACM TOPLAS* 41(4), 2019.
3. ["Simpson's paradox"](https://en.wikipedia.org/wiki/Simpson%27s_paradox), Wikipedia, read December 28, 2026. It tells several real cases.
4. ["Goodhart's law"](https://en.wikipedia.org/wiki/Goodhart%27s_law), Wikipedia, read December 28, 2026, with the original words of 1975.
5. S. Scalabrino, G. Bavota, C. Vendome, M. Linares-Vásquez, D. Poshyvanyk, and R. Oliveto, ["Automatically assessing code understandability"](https://www.cs.wm.edu/~denys/pubs/TSE'19-Understandability.pdf), *IEEE Transactions on Software Engineering*, 2019. It also discusses the analysis by the other group.
6. B. Ray, P. Devanbu, and V. Filkov, ["Rebuttal to Berger et al., TOPLAS 2019"](https://arxiv.org/abs/1911.07393), 2019.
