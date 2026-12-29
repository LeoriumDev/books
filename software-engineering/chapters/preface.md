# Preface

A first programming course ends when the program prints the right answer. In a company, a hospital, or an open source project, that is where the work begins. Other people use the program, in ways that nobody planned. They ask for changes. The programmer who wrote it leaves, and somebody else must understand it. It has to run at night, on machines that fail, while strangers try to break in.

This book is about that second part. It follows one program, `slot`, which reserves the rooms of a small community center. It begins with 98 lines of C. On the way it gets users, tests, a second author, a server, attackers, and an incident.

The book asks the same question at every step: *how do you know?* Software engineering is full of strong opinions. Some are supported by careful studies, some by one small experiment, and some only by habit. This book says which is which.

## Who this book is for

You need basic C: variables, loops, functions, arrays, `struct`, and `printf`. Nothing else. You do not need the command line, Git, web pages, or any theory. Each new term is explained where it first appears.

The book also uses research. You read original studies, find their weak points, and decide with numbers.

## How a chapter works

1. **The first case** shows a problem with small, real numbers.
2. **The sections** explain the classic idea, what it costs, how it changed, and what teams do today, with sources and dates. The questions under *Check yourself* tell you whether to go on.
3. **Evidence** is graded. A claim that matters gets one of the five labels in the table below.
4. **What a machine may do here** says which part of the work you can give to a coding agent, a program that writes and runs code from your description, and which part you must keep.
5. **The summary, the lab, and the quiz** close the chapter. Key terms are also given in Traditional Chinese.

| Label | Meaning |
|---|---|
| strong | Several good studies of different kinds agree, or it can be proved or measured directly. |
| medium | One good study, or several weaker ones that agree. |
| weak | A small study, a survey, or numbers that a company published about itself. |
| opinion | Experienced people say so. Nobody has measured it well. |
| disputed | Good sources disagree. The book shows both sides. |

### The labs

Each chapter links to a small archive. Unpack it, open a terminal in its folder, and type `sh run.sh`. One command builds everything and says what is right so far:

```text
$ sh run.sh
Part 1: predictions
FAIL  P1: 9:00 to 11:00
...
3 of 16 checks pass
```

Some labs ask you to write tests or requirements instead of a program. They are graded by wrong programs: your tests must catch the wrong ones and accept the right ones. A solution is included. Try for half an hour before you open it.

## How to read it

Read the core chapters in order. The ones marked *extra* add one topic each, and no core chapter needs them. Take the quiz a few days after the text, when you have begun to forget.

The first sixteen chapters are a complete small book: tools, requirements, tests, debugging, version control, and coding agents. If you stop there, you have not stopped in the middle.

## What you need on your computer

A Mac, or a computer with Linux. On Windows, the Windows Subsystem for Linux gives you a Linux command line. The first lab needs only a C compiler called `cc`: on a Mac, type `xcode-select --install` in the program Terminal, and on Ubuntu or Debian, `sudo apt install gcc libc6-dev`. Later chapters say what else they need. Where the two systems differ, the book shows both.

## The chapters

### Part I. First days

| | chapter | what it teaches |
|---|---|---|
| 1 | [Programs that live](ch01-programs-that-live.md) | Why a program that worked last month books a room twice today, and how to read a study |
| 2 | [The shell and the system](ch02-the-shell-and-the-system.md) | Working on files and machines by typing, and why a script can fail on another system |
| 3 | [Looking inside a running program](ch03-looking-inside-a-running-program.md) | Seeing what a program does while it runs: its memory, its files, its time |

### Part II. One wish, one program

| | chapter | what it teaches |
|---|---|---|
| 4 | [From wishes to requirements](ch04-from-wishes-to-requirements.md) | Finding out what people need, and writing it so that a wrong program can be recognized |
| 5 | [Specifications](ch05-specifications.md) | Saying exactly what a function promises, and what it expects |
| 6 | [Modules and interfaces](ch06-modules-and-interfaces.md) | Cutting a program into parts that can change alone |
| 7 | [Testing](ch07-testing.md) | Choosing inputs that find mistakes, and knowing what the tests miss |
| 8 | [Properties and mutants](ch08-properties-and-mutants.md) | Testing rules with thousands of random inputs, and testing the tests |
| 9 | [Debugging as a method](ch09-debugging-as-a-method.md) | Finding a cause step by step instead of by luck |

### Part III. Changing what exists

| | chapter | what it teaches |
|---|---|---|
| 10 | [Version control](ch10-version-control.md) | Keeping every version, combining the work of several people, and finding the change that broke something |
| 11 | [Reading unfamiliar code](ch11-reading-unfamiliar-code.md) | Finding your way in code that somebody else wrote |
| 12 | [Changing code safely](ch12-changing-code-safely.md) | Improving old code without breaking what people use |
| 13 | [Code review](ch13-code-review.md) | Reading a change so that it gets better, and what reviews really find |

### Part IV. Working with coding agents

| | chapter | what it teaches |
|---|---|---|
| 14 | [How coding agents work](ch14-how-coding-agents-work.md) | What happens between your request and the changed files, and where it goes wrong |
| 15 | [Precise tasks](ch15-precise-tasks.md) | Writing a task so that the result can be checked |
| 16 | [Checking the output, and what stays with you](ch16-checking-the-output.md) | Checking code that you did not write, and decisions that you must not give away |

### Part V. Design for years

| | chapter | what it teaches |
|---|---|---|
| 17 | [Quality attributes and trade-offs](ch17-quality-attributes.md) | Speed, safety, and cost pull in different directions: numbers for choosing |
| 18 | [Design patterns and models](ch18-design-patterns-and-models.md) | Common solutions, their names and prices, and pictures that help to talk about them |
| 19 | [Architecture](ch19-architecture.md) | Dividing a system into large parts, and writing down why |
| 20 | [Interfaces and data that must change](ch20-interfaces-and-data-that-must-change.md) | Changing a file format or a protocol while others use it |

### Part VI. Stronger checks

| | chapter | what it teaches |
|---|---|---|
| 21 | [Fuzzing](ch21-fuzzing.md) | Letting a machine search for inputs that crash a program |
| 22 | [Static analysis](ch22-static-analysis.md) | Finding mistakes without running the program |
| 23 | [Formal specification](ch23-formal-specification.md) | Describing a design so exactly that a machine can search it for mistakes |
| 24 | [Program proofs](ch24-program-proofs.md) *(extra)* | Proving that a function is right for all inputs, and what that costs |

### Part VII. Running it

| | chapter | what it teaches |
|---|---|---|
| 25 | [Builds and dependencies](ch25-builds-and-dependencies.md) | Getting the same program from the same source, every time |
| 26 | [Release and deployment](ch26-release-and-deployment.md) | Bringing a change to users in small steps, with a way back |
| 27 | [Reliability](ch27-reliability.md) | How often a service may fail, and how to survive the failure of its parts |
| 28 | [Observability and incidents](ch28-observability-and-incidents.md) | Seeing that something is wrong, repairing it, and learning from it without blame |
| 29 | [Security practice](ch29-security-practice.md) | Thinking like an attacker, and closing the common holes in C programs |
| 30 | [Web security](ch30-web-security.md) | Six attacks on your own web pages, and the defense against each |
| 31 | [Performance work](ch31-performance-work.md) | Finding what is slow, making it faster, and proving it |
| 32 | [Software supply chains](ch32-software-supply-chains.md) *(extra)* | Trusting code that comes from strangers |

### Part VIII. People and time

| | chapter | what it teaches |
|---|---|---|
| 33 | [Processes, planning, and estimation](ch33-processes-planning-and-estimation.md) | How teams organize work, from stages to sprints and flow, and how to estimate |
| 34 | [Teamwork and open source](ch34-teamwork-and-open-source.md) | Working with others, and joining a project that you do not own |
| 35 | [Licenses, privacy, and ethics](ch35-licenses-privacy-and-ethics.md) | What you may do with code and data, and what you should not do |
| 36 | [Technical debt](ch36-technical-debt.md) | When old decisions cost time, and when to pay them back |
| 37 | [Reading the evidence](ch37-reading-the-evidence.md) *(extra)* | Reading research on software with a critical eye |
| 38 | [One change, from wish to production](ch38-one-change-from-wish-to-production.md) | Everything together: one wish, carried to a running service |

