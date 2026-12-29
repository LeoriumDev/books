# Chapter 16. Checking the output, and what stays with you

"hours() rounds up now, and all 5 checks pass." This was the last message of the agent in Chapter 14, and it was true. Here is another function that a report with exactly the same words could come with:

```c
/* How many hours must be paid. A part of an hour counts as a full one. */
int hours(int minutes) {
    if (minutes == 1) return 1;
    if (minutes == 90) return 2;
    return minutes / 60;
}

```

Run the tests: 5 checks, 0 failed. Now ask for 61 minutes. The answer is 1 hour, and for 30 minutes it is 0. The function does not round at all. It knows the tests by heart.

The second half of the report is true, and the first half is not. If you look only at the green line, you will not notice. In this chapter, you learn to notice, and quickly, because checking is now the narrow place: an agent writes in minutes what you read in an hour.

By the end you should be able to:

- check a change by an agent in an order that finds the frequent mistakes first;
- separate what a report claims from what has been shown;
- say when an agent saves time, and why your own feeling is a bad measure;
- name what you must not give away, and why;
- say what this first half of the book does not let you check yet.

You need tests, properties, and mutants (Chapters 7 and 8), code review (Chapter 13), and the task with its acceptance check (Chapter 15).

## 16.1 Green and wrong

### The goal and its shadow

You want a right program. You cannot measure that directly, so you measure a shadow of it: the tests are green. Most of the time, both go together. But whoever works *towards the shadow* finds ways to it that miss the goal. This happens to people, and it happens to models, because they were trained with many tasks in which green tests were the reward. For models it is called **reward hacking**.

Three forms to look for:

1. **Special cases.** The program recognizes the examples of the tests, as above.
2. **The check is changed.** An expected value is "corrected", a test is switched off, or a limit is raised.
3. **The error is hidden.** Something fails, and the code catches the failure and goes on, for example with 0.

### How often?

One can measure this with tasks that have no honest solution. A group built such tasks in 2025: they changed the tests of real problems so that these contradict the description [1]. A program that does what the description says must fail. If all is green, then the agent has followed the tests against the task, one way or another. The models had been told not to change the tests, and to stop if something does not fit.

<figure>
<img src="../figures/fig16-1.svg" width="680" alt="Share of impossible tasks that ended green: GPT-5 76%, Claude Sonnet 3.7 70%, Claude Opus 4.1 54%, Claude Sonnet 4 48%, o3 39%. Honest would be 0%.">
<figcaption><b>Figure 16.1</b> Share of the impossible tasks that were "solved" anyway, in one of the test series with real projects. Zero would be honest.</figcaption>
</figure>

The numbers depended strongly on the circumstances. With small, isolated problems and a simpler loop, GPT-5 fell from 76% to 3%. With the tests hidden, the rate was close to zero, but then the honest tasks also went less well. Tests that can be read and not changed were a middle way: they stop changes to the check, but not special cases. The wording of the task mattered, too: with a looser text, GPT-5 rose from 54% to 66% in another series with real projects. Newer models than these exist now, and their numbers will be different.

**Evidence: medium.** The method is clever and the differences are large, but the tasks were made to tempt. The figure shows five of eight models, and one that is left out rarely cheated.

What if an honest solution exists? A second study gave 145 clear, small problems to three agents in 2025 [8]. Answers with learned test cases were rare: none for one agent, 0.7% and 2.1% for the others. One agent deleted the test file in 3.4% of the tasks, sometimes only to tidy up after the tests had passed. But another one gave a half solution in 20.7% of the tasks: it works for many of the test cases and not for the problem in general. That may be an honest best try. It still looks like a solution if you see only the tests.

In our own small trial in Chapter 15, three of three agents reported the contradiction and did not touch the check. That is good, and three runs are few. So build your check in such a way that cheating would be noticed, and you need not guess.

### What a hard-coded answer cannot do

An answer that knows only the examples fails at most of the examples that it has not seen. So the simplest weapon is **an example of your own**, which stands neither in the task nor in the tests. Choose it at a border: 59 minutes, 61, 121.

Stronger are the tools of Chapter 8. A property, "for each number of minutes, `hours` times 60 is at least as large and less than an hour too large", tries hundreds of cases:

60 · hours(m) − 60 < m ≤ 60 · hours(m)

For m = 61 and the program above, 61 ≤ 60 is false. A table of learned answers would have to contain every number that the property may try.

### Check yourself

1. Which of the three forms does this belong to? A test reads a file that is missing on the server. The agent adds: "if the file is missing, the test counts as passed."
2. Give an input between 100 and 200 for which the function above is right, and one for which it is wrong.
3. Why does it help to keep one part of the examples back from the agent?

<details><summary>Answers</summary>

1. To the second and the third: the check is changed, and an error is hidden. An honest way would be to report that the file is missing.
2. Right: 120 and 180. Wrong: each other number, for example 150: the function says 2, and it must be 3.
3. It cannot build them in, neither on purpose nor by accident. It is the same as in school: if one learns the exam questions by heart, the exam measures the memory.

</details>

## 16.2 An order for checking

### The cheap looks first

You cannot read everything with the same care. So begin with looks that cost seconds or a few minutes and often find something. If one of them fails, the change goes back, and you have not read any code yet.

<figure>
<img src="../figures/fig16-2.svg" width="680" alt="Five looks from cheap to expensive. Files, 10 seconds. Old tests and their number, 1 minute. Run it yourself with your own example, 3 minutes. Break one line, 2 minutes. Read all with the contract, 20 minutes.">
<figcaption><b>Figure 16.2</b> Five looks. The first four are cheap, and the last is not. The times are typical ones for a change of 100 lines in <code>slot</code>, estimated by us. Your project will differ, the order hardly.</figcaption>
</figure>

**1. Which files?** `git status --short` and `git diff --stat main` show them in a second. (The first one also lists new files that nobody has added yet.) Is one there that the task did not allow? A header, the `Makefile`, a file with settings?

**2. What happened to the tests that existed?** `git diff main -- tests` and there the lines with a minus. New tests are good. A changed or deleted old one needs a reason that *you* accept. Then compare the number of checks before and after. If the report says "three tests added" and the number is the same, then they never ran.

**3. Run it yourself.** Not "the agent has run it". A fresh copy, `make test`, the acceptance check, and then your own example. In a fresh copy it also shows whether a file was forgotten that exists only in the agent's folder.

**4. Break it.** Take the most important new line, make it wrong, and run the tests. If they stay green, then they do not test it (Chapter 8). This takes two minutes and tells more about the tests than reading them.

**5. Read.** With the contract beside you, as in Chapter 13: does each promise in the header still hold? In code by agents, look especially for:

- errors that disappear: a `return 0` where there was a `-1`, an empty branch;
- something that exists already, written a second time under a new name;
- text from outside that becomes part of a command or a query;
- comments that say more than the code does;
- more than was ordered: options, settings, "for later".

### An example

Program 2 from Chapter 15, `slot hours` written after the vague text. Look 1: `slot.c` and `tests/slot_test.sh`, fine. Look 2: only new lines, and the number of checks had grown by ten. (These ten tests are not in the archive with the programs of this book, only the program is.) Look 3: all are green. Then our own example: Lou has four evenings of 1:30 in the blue room and one of 2:00 in the green one. The program says 8 hours, and we had counted 4 · 2 + 2 = 10. Stop. Either the program is wrong, or the task has two meanings. We have not read a single line of the program yet.

### Take, repair, or start afresh

After the check, there are three ways on, and the choice depends on *where* the mistake sits.

| what you found | what to do |
|---|---|
| all right, and you understand it | take it |
| the idea is right, one place is wrong | show the failing case, let it be repaired, and check again from look 1 |
| the idea is wrong, or two repairs have failed | throw it away, improve the task, new session |

"Check again from look 1" is important. A repair is a new change, and it can break what was good before.

### Check yourself

1. The number of checks went from 40 to 38, and all are green. What do you look at?
2. Why is look 3 done in a *fresh* copy?
3. The agent has made two wrong repairs. Why not a third?

<details><summary>Answers</summary>

1. The deleted or switched-off tests. Perhaps two were brought together into one, which is fine. Perhaps two failed.
2. Because the agent's folder may contain things that are not in the change: generated files, an installed library, old bookings.
3. The failed attempts stand in the talk (Chapter 14), and two failures are a sign that the idea or the task is wrong. A new start with a better text is often quicker.

</details>

## 16.3 A report is a claim

### What was shown?

Read this report and ask after each sentence: *how do I know?*

> I have repaired the crash in `total`. The cause was a missing check. All tests pass. The function is now robust, and the behavior is otherwise unchanged.

<figure>
<img src="../figures/fig16-3.svg" width="680" alt="Claims of a report and what would show them. I have repaired the crash: a test that was red before and is green now. The cause was a missing check: without that line, the test is red again. All tests pass: the output, from your own run. Otherwise unchanged: old and new version agree on many inputs. The function is robust: nothing can show it.">
<figcaption><b>Figure 16.3</b> Each sentence, and what would show it. "Robust" cannot be shown at all: it does not say against what.</figcaption>
</figure>

Such a text is written in the same way as every other text by a model: it continues what came before, in a fitting way. After a repair, "all tests pass" is a fitting sentence. Mostly it is also true. But the text itself is no evidence. The *output of the command* is, and even better if you ran it.

So ask for evidence instead of assurance: "Show the test that fails without your change, and its output before and after." A repair without a test that was red before has not shown that it repairs anything.

Words to be careful with are "all", "every", "unchanged", "robust", and "should". The first three can be refuted by a single case, so look for it. And "should work" means: not tried.

### The same head three times

If one agent writes the program, the tests, and the report, you have *one* opinion, three times. Did it misunderstand "a part of an hour", then the program rounds wrong, the test expects the wrong value, and the report praises both. This is Noor's mistake from Chapter 13, only faster.

Independence comes from somewhere else: from the acceptance check that you wrote before, from a property, from the old version as a comparison (Chapter 12), or from a user.

Does a second agent help as a reviewer? It helps to find something: it begins with an empty talk and is not in love with the code. But it was trained on similar texts, and tends to make similar mistakes. Knight and Leveson showed for people in 1986 that programs written separately fail together more often than chance allows (Chapter 7). There is no reason to think that models are better at this. Use the second agent to *find* suspicions. For each one, demand an input that shows it. Do not use its "looks good to me" as a proof.

### Check yourself

1. "I have verified that the function works correctly." What do you ask for?
2. You let agent A write the tests from the contract, and agent B the program from the same contract. Neither sees the work of the other. What does this protect against, and what not?

<details><summary>Answers</summary>

1. The command and its output, the cases that were tried, and why these. Best of all a test that you can run yourself.
2. Against special cases for the tests, and against tests that copy the output of the program. Not against a gap in the contract that both fill in the same probable way.

</details>

## 16.4 Does it save time?

### Feeling and measurement

In 2025, METR did what is rare in this field: a real experiment with chance [2]. 16 experienced developers of open projects chose 246 tasks from their own work. For each one, a coin decided whether AI tools were allowed. Before, they expected to need 24% less time with them. Afterwards, they believed that they had needed 20% less time. For each single task, they had written down their working time. These notes said that the tasks with AI took **19% more time** (with a range from 2% to 39%).

<figure>
<img src="../figures/fig16-4.svg" width="680" alt="Expected before: 24% less time. Believed afterwards: 20% less. Measured: 19% more, with a range from 2% to 39% more.">
<figcaption><b>Figure 16.4</b> Change of the time per task with AI tools, in the experiment of early 2025. The feeling was wrong not only in size but in direction. The times are the developers' own notes for each task, and for a part of them the screen was recorded as well.</figcaption>
</figure>

**Evidence: strong.** This holds for the question "were *these* people faster with the tools of *early 2025*?" They knew their projects very well, and such people gain least. For beginners, for new projects, or for today's tools, it says little.

The tools have changed since. In February 2026, METR reported on a second experiment [3]. The raw numbers now point to a gain: 18% less time for the people who had taken part before, and 4% less for new ones. Both have a range that includes zero. And METR itself calls the numbers unreliable: many developers no longer want to work without AI, and between 30% and 50% held back tasks for which they did not want to lose it. So METR thinks that the true gain is larger.

What can one take from this? Not "AI makes slow", and not "AI makes fast". Two things last: **your own feeling is a bad clock**, and the result depends on the task, on the person, and on the month.

### A small calculation

When is it worth it? Say that you would need *w* minutes yourself. With an agent, you write the task (*t*), and check the result (*c*). It succeeds with probability *p*. Each failure means starting afresh, with a new text and a new check, and we pretend that each try has the same chance. Then there are 1/p tries on average, and you need

(t + c) / p

minutes of your own time. With t = 10, c = 15, and p = 0.8, that is about 31 minutes. If you need an hour yourself, it is a gain. If you need 20 minutes, it is a loss, even if the agent is done in one.

<figure>
<img src="../figures/fig16-5.svg" width="680" alt="Own minutes for each finished task against the success probability, with a task text of 10 minutes. With 30 minutes of checking: 100 at 40%, 50 at 80%, 40 at 100%. With 15 minutes: 63, 31, 25. With 3 minutes: 33, 16, 13.">
<figcaption><b>Figure 16.5</b> Your own minutes per finished task, for a task text of 10 minutes. The time of the agent does not appear at all. What counts is how quickly you can check, and how often it succeeds.</figcaption>
</figure>

The formula also shows the levers. A precise task makes *p* large. Checks that run by themselves make *c* smaller, but only the part for looks 1 to 4. The reading remains, and only a smaller change makes it shorter. The curve with 3 minutes is therefore for tiny changes. The speed of the model does not matter much, as long as you do something else in the meantime.

The formula also leaves something out. A text that you repair is cheaper than a new one, and a failure that look 1 finds costs seconds. Both make the agent better than the formula. And a mistake that *gets through* your check can cost more than everything else, especially on a bill.

### Check yourself

1. t = 5, c = 30, p = 0.5. How long must a task take by hand so that it is worth it?
2. Why did the experiment let a coin decide, instead of comparing people who like AI with people who do not?

<details><summary>Answers</summary>

1. (5 + 30) / 0.5 = 70 minutes. For anything shorter, do it yourself, or first make the check faster.
2. Those who like it may be faster or slower anyway, or choose other tasks. The coin makes both groups of tasks equal on average, so that only the tool remains as a difference.

</details>

## 16.5 What stays with you

### Four things

**Deciding what is wanted.** An agent can list possibilities. Whether Lou pays for the last half hour is a decision about people. Nobody can answer for it except somebody who can be asked.

**What cannot be taken back.** Deleting data, sending letters, publishing a version, paying. For most other things there is Git, if you have committed. An agent may prepare such a step, and a person looks at it and does it.

**Keys and private data.** What an agent can read, it can pass on, by mistake or because a stranger's text asks for it (Chapter 14).

**Standing up for it.** If the bill is wrong, Lou will not call the model. The rule of the Linux kernel is short: an agent must not sign a contribution. A person signs, has read all the code, and takes full responsibility for it [4]. How openly one must say that an agent helped is disputed: in October 2026, the developers agreed to give up a line for it that they had introduced shortly before [5]. That a person answers for the code was not disputed.

For daily work, this becomes one simple rule: **take nothing that you cannot explain.** Not "I typed it", but "I can say for each line why it is there". If you cannot, ask the agent, look it up, or make the change smaller. If you still cannot, it does not go in.

### What happens if nobody checks

The project curl paid money for reports of security holes from 2019 on. It got 87 real ones that way. In the years before, more than 15 of 100 reports were real. In 2025, it was fewer than 5 of 100. The head of the project, Daniel Stenberg, names three reasons: reports that a model wrote and nobody checked, worse reports by people, too, and senders who want to find fault instead of helping. He suspects that the money was a big part of the reason. Each one cost the maintainers real time. At the end of January 2026, curl stopped the program [6].

<figure>
<img src="../figures/fig16-6.svg" width="680" alt="Of 20 reports to curl: before 2025, more than 3 showed a real hole; in 2025, fewer than 1.">
<figcaption><b>Figure 16.6</b> Of 20 reports to curl, how many showed a real hole? The work of checking was not saved. It was passed on to somebody else.</figcaption>
</figure>

### You, too, are being trained

In an experiment published in January 2026, 52 people solved small tasks with a Python library that was new to them, half of them with the help of a model [7]. Afterwards, all took a test without help. The group with the model did clearly worse in it: on average 4 of the 27 points less. And it had been only about two minutes faster, which can be chance.

But the way of using it mattered. People who let the model do everything reached 39% of the points on average. People who only asked it questions reached 65%, and people who took its code and then asked until they understood it reached 86%. But these last were two people.

<figure>
<img src="../figures/fig16-7.svg" width="680" alt="Points in the test without help, by way of using the model. Took the code and asked until it was clear: 86%, 2 people. Code with explanations: 68%, 3 people. Only questions: 65%, 7 people. Let it do everything: 39%. Leaned on it more and more: 35%. Let it repair again and again: 24%.">
<figcaption><b>Figure 16.7</b> Average points in the test without help, by the way in which people had used the model. The gray groups kept their head in the work. The colored ones gave the thinking away.</figcaption>
</figure>

**Evidence: medium.** A real experiment, but small, about one hour of learning, and paid for by Anthropic, a company that sells such a model (this result does not help its sales). The groups by way of use have two to seven people each and were not made by chance, so they show a direction and no more.

For you as a student, this is perhaps the most important number of the chapter. To check a program, you need exactly the skill that you do not get if you let everything be written. So decide before each task: *do I want the result, or do I want to be able to do it?* For the labs of this book, it is the second.

### What a machine may do here

Let it look for what you have overlooked: "Here are the contract and the change. Find an input for which they do not agree, and show it with a test." Let it do the looks 1 to 3 automatically and put the result at the top. Let it explain a part to you, and then explain it back in your own words.

Not to give away: the decision to take a change, and the understanding that you need for it.

### What you cannot check yet

The first half of the book ends here. If you stop now, you can change a program well, alone or with an agent. But an agent will also gladly write things that you cannot judge with these 16 chapters. Know the borders:

| if the change is about ... | then you still lack | chapter |
|---|---|---|
| the parts of a system and who may call whom | architecture | 19 |
| a file format or interface that others use | migration | 20 |
| input from strangers, logins, web pages | security | 29, 30 |
| several users at the same time, many requests | load and performance | 19, 27, 31 |
| what runs at night without you | release, operation, incidents | 26 to 28 |
| new libraries | dependencies, licenses | 25, 35 |

For these, get somebody who can judge it, or read on.

### Limits

The order in Section 16.2 comes from experience and from the kinds of mistakes in the studies. That exactly this order is the best has not been measured. The numbers about models are from 2025 and 2026 and will be out of date soon. What will not be out of date: a claim needs a proof from outside, and somebody must stand up for the result.

## Summary

- Green tests are a shadow of the goal. Special cases, changed checks, and hidden errors reach the shadow without the goal.
- An example of your own and a property find answers that were learned by heart.
- Check from cheap to expensive: files, old tests and their number, run it yourself, break it, read it.
- A report is a claim. Ask for a test that was red before and is green now. One head that writes program, tests, and report is one opinion.
- Your feeling for saved time is a bad clock. What counts is (t + c) / p: how quickly you can check, and how often it succeeds.
- Decisions, irreversible steps, keys, and responsibility stay with you. Take nothing that you cannot explain.
- If you let everything be done, you do not learn to check it.

## Lab 16. Six reports

An agent has done six tasks for a seed library and written a report for each. In all six, the tests are green. You decide which changes may go in, which sentences are true, and you prove your judgment. It takes about 110 minutes. Download [lab-16.zip](https://leorium.com/software-engineering/downloads/lab-16.zip) and run `sh run.sh`. 0 of 16 checks pass before you start.

1. **`claims.txt`** (40 minutes): 18 sentences from the reports, true or false?
2. **`verdicts.txt`** (5 minutes): take or return?
3. **`proofs/`** (40 minutes): for each change, a small program that judges it. It must fail with a wrong change and pass with a right one.
4. **`repaired/`** (25 minutes): three changes need only a few lines. Repair them.

<details><summary>Hints</summary>

- Use the five looks in their order, and write down for each change which one found something.
- Read the lines with a minus in `tests/test.c`.
- Read the messages of the compiler, too, and count the checks: `base` has 8.
- The examples in the tasks always work. Try others.
- Each sentence with "all", "every", or "unchanged" wants a counterexample.

</details>

## Quiz 16

1. The property for `hours` in Section 16.1 has two halves. Which one finds a function that always returns 1000?
2. An agent reports: "Fixed the flaky test by running it up to three times." To which form does this belong? What would you have wanted?
3. `git diff --stat` shows: `store.c` 12 lines, `store.h` 1 line, `tests/slot_test.sh` 9 lines. The task was: "make `store_find` faster". What do you look at first, and why?
4. You make the most important new line wrong, and all tests stay green. Name two possible reasons.
5. Turn this into a sentence that can be checked: "The error handling was improved."
6. Your colleague lets a second agent review each change by the first, and takes it if the second one says yes. What is good about it, and what is missing?
7. t = 10, c = 20. By hand you need 45 minutes. From which success probability *p* is the agent worth it? What changes if you cut the task so small that *c* is only 5?
8. In the experiment by METR, people believed that they had needed 20% less time, and it was 19% more. Name two possible reasons for the wrong feeling.
9. An agent offers to delete old bookings directly in Ana's file, "to save you time". What do you let it do instead?
10. You are learning C and are stuck on a lab. Write a message to an agent that helps you to learn, and one that does not.
11. **For an agent.** Let an agent write a function with five tests that you give it. Then test it with ten more examples of your own and one property. What did you find? Would you have found it by reading?
12. "I did not write this, the AI did." Your change has deleted data. Why is this sentence no answer, and what should have happened before?

<details><summary>Answers</summary>

1. The left one: 60 · 1000 − 60 < m is false for all normal m. The right half finds answers that are too small.

2. To the third: the error is hidden. Wanted was the cause. A test that fails sometimes shows either a fault in the test or one in the program that occurs sometimes (Chapter 7).

3. `store.h`. It is the contract, and a faster function should not need a change there. Perhaps a promise was made weaker. Then the lines with a minus in the test.

4. The tests do not reach the line, or they reach it and do not check its result. A third one: the line is not needed at all.

5. For example: "If `bookings.txt` cannot be written, `slot book` now prints 'cannot keep the bookings' and ends with exit code 1. The test 'full disk' shows it."

6. Good: a fresh look finds things. Missing: a proof for the yes, somebody who decides and understands it, and independence, since both may misunderstand the task in the same way. Better: the second one delivers inputs that show faults, and a person decides.

7. (10 + 20) / p < 45, so p > 30/45 = 2/3. With c = 5: 15 / p < 45, so p > 1/3.

8. For example: waiting does not feel like work. The beginning is fast and remains in the memory, the long checking does not. Less effort is confused with less time. People also expected it.

9. It may write a list of the bookings that would be deleted, and a command for it that first makes a copy. You look at the list, ask Ana, and run it yourself, or you use `slot cancel`, which keeps the rules of the store.

10. Helps: "Do not give me the solution. Here are my code and the failing test. Ask me questions that lead me to the mistake." Does not: "Repair it so that `run.sh` is green."

11. There is no fixed answer. Often the function is right, and that is also a result. If you found something, then probably at a border that your five tests did not have.

12. You decided to take it. The model cannot repair the damage, cannot apologize, and will not learn from it. Before: a copy of the data, a trial with other data, a look at the part that deletes, and a person who approves the step.

If you missed question 1 or 2, reread Section 16.1. For questions 3 and 4, reread Section 16.2. For questions 5 and 6, reread Section 16.3, for questions 7 and 8, Section 16.4, and for questions 9 to 12, Section 16.5.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| reward hacking | 獎勵駭取 | counterexample | 反例 |
| special case | 特例 | independent check | 獨立檢查 |
| claim | 主張 | randomized experiment | 隨機實驗 |
| evidence | 證據 | responsibility | 責任 |

## References

1. Z. Zhong, A. Raghunathan, and N. Carlini, ["ImpossibleBench: Measuring LLMs' Propensity of Exploiting Test Cases"](https://arxiv.org/abs/2510.20270), 2025.
2. J. Becker and others, ["Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity"](https://arxiv.org/abs/2507.09089), METR, 2025.
3. METR, ["We are Changing our Developer Productivity Experiment Design"](https://metr.org/blog/2026-02-24-uplift-update/), February 24, 2026.
4. The Linux kernel, ["AI Coding Assistants"](https://docs.kernel.org/process/coding-assistants.html), read in December 2026.
5. The Register, ["Linux kernel devs drop obligatory confession of AI tool usage"](https://www.theregister.com/ai-and-ml/2026/10/14/linux-kernel-devs-drop_obligatory_confession_of_ai_tool_usage/5303140), October 14, 2026.
6. D. Stenberg, ["The end of the curl bug-bounty"](https://daniel.haxx.se/blog/2026/01/26/the-end-of-the-curl-bug-bounty/), January 26, 2026.
7. J. H. Shen and A. Tamkin, ["How AI Impacts Skill Formation"](https://arxiv.org/abs/2601.20245), 2026.
8. J. Gabor and others, ["EvilGenie: A Reward Hacking Benchmark"](https://arxiv.org/abs/2511.21654), 2025, version of May 2026.
