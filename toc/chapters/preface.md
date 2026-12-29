# Preface

Some problems cannot be solved by any program, on any computer, in any future. Others can be solved, but not before the sun burns out. And for one large family of problems, nobody knows to which side it belongs, although a proof would be worth a million dollars. This book explains how one can know such things.

It is a book about proofs, but it begins with programs. You will see a C function of a few lines that cannot exist. You will build machines that are so simple that one can say everything about them. Then you will make them a little stronger, again and again, until they can do what every computer can do. At each step, the book asks two questions. What can this machine do? And how does one *prove* that it cannot do more?

## Who this book is for

You need to know basic C: variables, loops, arrays, functions, and pointers. That is all. You do not need a course about proofs, algorithms, probability, or algebra. Chapters 2, 3, and 27 teach the mathematics, and every new word is explained where it first appears.

The later chapters contain the proof that interactive proofs are as strong as polynomial memory, codes that can be checked in a few places, zero-knowledge proofs, and quantum search. Three kinds of readers may find it useful:

- **students** who take a course in automata, computability, or complexity;
- **programmers** who want to know why a regular expression can stop a server, why no tool finds all bugs, and what to do if a problem is NP-complete;
- **future researchers** who want to see which questions are open.

## What you will be able to do

After the core chapters, you should be able to:

- build an automaton, a grammar, or a Turing machine for a language, and prove that it is right;
- prove that no such machine exists;
- recognize a problem that no program can decide, and explain it to a colleague with a reduction;
- recognize an NP-complete problem, prove it, and then still solve the inputs that you really have;
- read a claim such as "secure", "optimal", or "impossible", and say which assumption is behind it;
- find the wrong step in a proof.

## How a chapter works

Each chapter has the same shape, so that you always know where you are.

1. **A short introduction** says what the chapter answers, and which chapters you need before it.
2. **The sections** explain one idea at a time. At the end of most sections, a few questions under *Check yourself* tell you whether to go on.
3. **From idea to use** tells the story: who had the idea, what became of it, and where it is used today. If there is no use, it says so.
4. **The summary** fits on one screen. It also says what we left out. Many summaries say where you can read more.
5. **The lab** lets you build something in C.
6. **The quiz** has questions of several kinds: calculate, prove, find the mistake, design.
7. **Key terms and references** come last. The terms are also given in Traditional Chinese.

### The boxes

Each definition and each theorem is in a box with a word in its corner. Look at this word. It tells you how far you can trust the statement.

| Word | What it means |
|---|---|
| definition | We choose a meaning. A definition cannot be false, but it can be a bad choice. |
| proved | The proof is in the book, step by step. |
| cited | Experts have proved it, and the box names the source. The book does not show the proof. |
| conjecture | There is no accepted proof. |

Many proofs begin with their *idea*, in one or two sentences. If you read the book for the first time, read the idea, look at the figure, and go through the steps with a small example. Come back later for each step.

### The labs

A lab takes between one and five hours, and you can stop after each part. You download a small archive from the chapter and unpack it. In it are files to complete and a test program. One command builds everything and tells you what is right so far:

```text
sh run.sh
```

First you **predict** a few numbers on paper, because a wrong prediction teaches more than a right one that you only read. Then you **build**: a regex engine, a universal machine, a SAT solver, a liar who tries to cheat a verifier. At the end you **explain**, with questions that a test cannot check. A solution is included, closed until you open it. Try for at least half an hour before you do.

## How to read it

The order of the chapters is one good way. It is not the only one. The figure shows what each chapter really needs.

<figure>
<img src="../figures/figP-1.svg" width="708" alt="Map of the 42 chapters. A line goes down from each chapter to the chapters that need it. Extra chapters have a gray, dashed frame.">
<figcaption><b>Figure P.1</b> A line leads down to a chapter that needs the upper one. The dashed chapters are marked <i>extra</i>: the core chapters do not need them.</figcaption>
</figure>

These are the shortest ways to some goals:

| Goal | Chapters |
|---|---|
| Why a regular expression can be slow | 1 to 7 |
| What no program can decide | 1 to 6, 9, 10, 12 to 15 |
| NP-complete problems, and how to live with them | 1 to 7, 9, 10, 12 to 14, 19 to 22 |
| Proofs that are checked in a few places | the same without 22, and 27, 34, 35 |
| Interactive proofs | 1 to 7, 9, 10, 12 to 15, 19 to 22, 25 to 28, 32, 33 |
| What "secure" means | 1 to 7, 9, 10, 12 to 15, 19 to 22, 25 to 28, 37, 38 |
| Quantum computers | 1 to 7, 9, 10, 12 to 15, 19 to 22, 25 to 28, 30, 41, 42 |

Plan about a week of evenings for a chapter: two or three for the text, one or two for the lab, and an hour for the quiz a few days later, when you have begun to forget.

If you already know a part, take its quiz first. If you can answer it, move on.

## What you need on your computer

The labs need only a C compiler for C23, called `cc`, on a Mac or on Linux. On a Mac, these are Apple's command line tools, version 21 or later. On Linux, take GCC 14 or later. On Windows, the Windows Subsystem for Linux gives you a Linux.

The whole book is also [one PDF](https://leorium.com/toc/downloads/theory-of-computation.pdf). Each chapter links to its lab. [labs.zip](https://leorium.com/toc/downloads/labs.zip) contains all of them.
