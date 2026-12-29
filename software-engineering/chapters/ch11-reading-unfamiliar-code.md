# Chapter 11. Reading unfamiliar code

The sports hall of the town keeps a list of closed days on a web page. Every night at three, a script on Ana's computer gets this list, so that nobody can book on such a day:

```sh
curl --retry 3 -o days.txt https://hall.example.org/days.txt
```

Now the hall writes a letter: "From next month, our server restarts every night at three. It takes about ten seconds." Ana asks Mina: "Will our script survive this?"

`curl` is a program that gets files from the network. It is in every Mac and in most Linux systems. It is written in C, and everybody may read it: 4,641 files, with 200,767 lines of C in the program itself. Mina did not write a single one of them. After about 20 minutes, she has an answer, a proof, and a surprise that is worth more than both.

By the end of this chapter you should be able to:

- turn a vague wish to "understand the code" into a question that has an answer;
- draw a rough map of a large project in five minutes;
- follow one word from the command line to the line that decides;
- check with an experiment, and with the history, what you believe that you have read;
- write down what you know in a form that the next person can trust.

You need Chapter 2 (the command line), 9 (hypotheses and predictions), and 10 (Git). In the text we use curl version 8.24.0 of December 2026 [7]. Section 11.2 shows how to get it.

## 11.1 A question, not a book

### Most of the work is reading

A team in China recorded for weeks what 78 professional programmers of two companies did on their screens, 3,148 hours altogether [1]. Each piece of time was put into one of four groups.

<figure>
<img src="../figures/fig11-1.svg" width="680" alt="Working time of 78 programmers: understanding 57.6 percent, finding the way 24.0 percent, typing code 5.0 percent, other 13.4 percent.">
<figcaption><b>Figure 11.1</b> The working time of 78 programmers. Typing code is one twentieth of it. More than half goes into understanding: code, documents, output. If you want to become faster, this is the place.</figcaption>
</figure>

**Evidence: medium.** Many hours, real projects, but only two companies in one country. And no machine can see what a person thinks: if somebody looked at code without moving the mouse, the program counted this as understanding.

### Nobody reads it all

How long does it take to read curl from the first to the last line? With five seconds for each line, 200,767 lines take 279 hours, or seven weeks. Then you have forgotten the beginning, and somebody has changed the end.

Code is not a book. It is more like a town. When you visit one, you do not walk through every street. You have a goal, you look at a map, you follow the signs, and you ask somebody. The next time, you know this one way well, and a bit of the streets to its left and right.

So the first step is the goal. "I want to understand curl" has no end. A good question has three properties:

- You notice when it is answered.
- You could be *wrong* about it.
- Somebody will do something different, depending on the answer.

Mina writes: *"The server refuses connections for 10 seconds, starting now. Does `curl --retry 3` have the file in the end?"* This is a yes or no, and it needs three smaller questions: Does curl try again in this case at all? How long does it wait each time? What does the script see if it gives up?

And she writes down what she expects: "Yes, I think so. It says retry." A guess before reading costs nothing, and it makes you awake for what does not fit (Section 9.1).

### Check yourself

1. Which of these are good questions? (a) How does curl work? (b) Where is the code for cookies? (c) Can a server fill our disk if we call curl without any limit?
2. Why should you write down your guess before you read?

<details><summary>Answers</summary>

1. (c) is good: yes or no, you can be wrong, and if the answer is yes, you will add an option to the script. (b) is a useful step, but not a goal: you have found the place, and then? (a) has no end.
2. After reading, everything looks obvious, and you do not notice what surprised you. A written guess that turns out wrong shows a hole in your picture. There are probably more things behind it.

</details>

## 11.2 A map in five minutes

### Get it

```sh
git clone --filter=blob:none --single-branch --branch curl-8_24_0 https://github.com/curl/curl
cd curl
```

`--branch` takes this one release, so that your line numbers are the same as ours. `--filter=blob:none` leaves out the old contents of the files (the blobs of Section 10.1). Git gets them later if a command needs them. The commits and their messages are all there, 40,732 of them. The folder needs about 75 MB.

### Look from above

Do not open a source file yet. First look at what a stranger can learn from outside:

1. **The names of the folders**, with sizes. `git ls-files src | wc -l` counts the files of a folder.
2. **The text for newcomers**: `README`, `CONTRIBUTE`, or a folder with documents.
3. **How it is built.** The build file names the parts and what is put together into which program.
4. **Where it starts.** For a C program: `git grep -n "int main(" -- src`.
5. **The tests.** Their names say what the program must be able to do.

<figure>
<img src="../figures/fig11-2.svg" width="680" alt="Lines of C: src 23,764, lib 177,003, include 6,016, tests 77,323. docs: more than 1,000 files of text.">
<figcaption><b>Figure 11.2</b> Curl from above, in lines of C. The program <code>curl</code> is a thin layer over a large library. The option <code>--retry</code> belongs to the command line, so we start in the small part and leave 88% of the code alone.</figcaption>
</figure>

One thing on this map is worth more than all others: the border between `src` and `lib`. The library `libcurl` moves the data. Thousands of other programs use it as well, from cars to games. The program `curl` in `src` reads options and calls the library. On which side does the question lie? `--retry` is an option of the command, and a hypothesis is enough: we look in `src` first.

A map may be wrong. You draw it with a pencil and correct it on the way.

### Check yourself

1. In a project that you do not know, there are the folders `api`, `core`, `docs`, `scripts`, `third_party`, `web`. Which would you leave alone for the question "why does the price on the page have three decimal places"?
2. Why are the tests on this list, although they are not part of the program?

<details><summary>Answers</summary>

1. `third_party` (code of others), `docs`, and `scripts` first. Begin in `web`, where the number is shown. If the page only prints what it gets, go on to `api` and `core`.
2. A test is a small, complete example that runs: this input, this output. It shows how a part is meant to be used, and what the writers thought is important. And unlike a document, it fails when it is no longer true.

</details>

## 11.3 Follow a word

### Which word?

The most useful tool for reading is a search for text. `grep` is older than most programmers, and inside a Git project `git grep` is faster and leaves out what does not belong to the project. The art is not the command. It is the **word**.

Searching for `retry` (large and small letters) finds 749 lines in 144 files. That is not an answer. Think like a writer of the program instead: somewhere, the text that the user types must be compared with something. So the word stands there *in quotes*:

```text
$ git grep -n '"retry"' -- src lib
src/tool_getparam.c:297:  {"retry",                      ARG_UNUM, ' ', C_RETRY},

```

One line. It is a row in a table: the name of the option, what kind of value follows, and a constant. The constant is the next word. Then the variable, and so on:

```text
$ git grep -n 'C_RETRY\b' -- src
src/tool_getparam.c:297:  {"retry",                      ARG_UNUM, ' ', C_RETRY},
src/tool_getparam.c:2388:  case C_RETRY: /* --retry */
src/tool_getparam.h:242:  C_RETRY,

$ git grep -n 'req_retry' -- src
src/tool_cfgable.h:185:  long req_retry;           /* number of retries */
src/tool_getparam.c:2389:    config->req_retry = val;
src/tool_operate.c:1553:    per->retry_remaining = config->req_retry;

$ git grep -n 'retry_remaining' -- src
src/tool_operate.c:431:        per->retry_remaining,
src/tool_operate.c:432:        (per->retry_remaining > 1 ? "ies" : "y"));
src/tool_operate.c:528:    per->retry_remaining--;
src/tool_operate.c:821:    if(per->retry_remaining &&
src/tool_operate.c:1553:    per->retry_remaining = config->req_retry;
src/tool_operate.c:2465:    per->retry_remaining = 0;
src/tool_operate.h:42:  long retry_remaining;

```

<figure>
<img src="../figures/fig11-3.svg" width="680" alt="Searches and number of lines found: retry 749, &quot;retry&quot; 1, C_RETRY 3, req_retry 3, retry_remaining 7, retrycheck 4.">
<figcaption><b>Figure 11.3</b> Each search gives the word for the next one. The first word matches 749 lines. The word in quotes matches one, and from there on each step has at most seven lines, few enough to read all.</figcaption>
</figure>

After five searches we stand in front of a function with the name `retrycheck`. Good words are rare and come from outside:

- a message that the user sees, such as "Problem %s. Retrying in". Leave out the parts that are filled in, such as numbers and names;
- the name of an option, a key in a settings file, or the address of a page;
- a constant or an error number;
- a name that you have just found.

Bad words are those that every programmer uses: `data`, `check`, `handle`, `get`.

### The path of a value

What we did has a direction. The value 3 travels through the program, and we travel with it.

<figure>
<img src="../figures/fig11-4.svg" width="680" alt="The value 3 goes from the command line to the table of options in tool_getparam.c, line 297, to config.req_retry, line 2389, to per.retry_remaining in tool_operate.c, line 1553. Then the loop: post_per_transfer calls retrycheck, line 437, which calls retry_sleep, line 372; the program waits and transfers again, or ends.">
<figcaption><b>Figure 11.4</b> The way of the number after <code>--retry</code>, with the lines of version 8.24.0. Two structs carry it. The lower row is the loop: transfer, look at the result, perhaps wait, and once more.</figcaption>
</figure>

There are four directions in which one can go from a place in the code, and each answers another question:

| direction | question | for example |
|---|---|---|
| to the definition | what is this? | `retry_remaining` is a `long` in a struct |
| to those who use it | who depends on it? | `retrycheck` is called from one place only |
| forward with the data | what becomes of the value? | from `req_retry` to `retry_remaining` |
| back from the effect | who could have caused this? | from the message on the screen to the `if` above it |

If you start from an error, go back. If you start from an input, go forward.

### When the trail ends

Sometimes a search finds the function, but nobody who calls it. The library can also get files with *gopher*, a very old way to serve documents. Here is the function for it:

```text
$ git grep -n 'gopher_do\b'
lib/gopher.c:121:static CURLcode gopher_do(struct Curl_easy *data, bool *done)
lib/gopher.c:203:  gopher_do,                            /* do_it */
lib/gopher.c:225:  gopher_do,                            /* do_it */

$ git grep -n 'do_it(data' -- lib
lib/multi.c:1821:    result = conn->scheme->run->do_it(data, done);

```

It is defined and stands in two tables, and that is all. In C, this means a **function pointer**: the program puts the address of the function into a struct and calls it later under another name. The comment tells which: `do_it`. A search for `do_it(` leads to the one line that calls all of them. Chapter 18 explains why one builds programs like this. For the reader, the trick is to search for the *field* and not for the function.

Three more reasons for a cold trail: the name is put together from pieces by a macro (`C_ ## name`), the code is made by a script during the build, or a part is switched off by `#ifdef`. If the preprocessor makes it difficult, let it tell you the result: `cc -E` with all the options that the build uses for this file. `make V=1` often shows them.

### How well do people search?

Ten experienced programmers got an unfamiliar program of about 500 lines and five tasks. Researchers watched every step [2]. On average, 88% of the searches led to nothing that was useful later. In one task, a drawing was only half shown, so eight of nine people searched for "paint" and landed in a function that had nothing to do with the fault. And about a third of the time went into moving around: scrolling, opening, finding again what they had already seen.

**Evidence: weak.** Ten people, one small program, tools of 2005. But that a first word is often wrong is what everybody sees who reads code, and it has a useful consequence. If you have found nothing after two or three minutes, do not read more closely. Change the word.

### Check yourself

1. A program says `cannot open settings.toml (error 13)`. For which text do you search?
2. You want to know whether you may delete the function `round_up`. A search finds only its definition. May you?

<details><summary>Answers</summary>

1. For `cannot open`. The name of the file and the number are probably filled in with `%s` and `%d`, so the whole line is not in the code. If there are too many hits, add `error %d` or search for the name of the file alone.
2. Not yet. It can be called through a pointer or a macro, it can stand in a header that other programs use, or in a build for another system. Delete it in a branch, compile everything, and run the tests. For a library, that does not tell you about its users (Chapter 20).

</details>

## 11.4 Read the place

### First the skeleton

`retrycheck` has 179 lines. Do not read them from top to bottom like a story. First look only at its shape: what goes in, where are the exits, what are the large blocks? For this function it is short:

<figure>
<img src="../figures/fig11-5.svg" width="680" alt="Lines 437 to 615. Part 1, 79 lines: a reason to try again? Part 2, 14 lines: how long to wait, one try less. Part 3, 86 lines: throw away what was already written. The first two are read, the third is skipped.">
<figcaption><b>Figure 11.5</b> The skeleton of <code>retrycheck</code>, lines 437 to 615. Part 1 looks for a reason to try again. Part 2 asks how long to wait. Part 3 throws away what was already written to the file.</figcaption>
</figure>

Only the first two are about our question. The third is the longest and probably the most difficult, and we skip it on purpose. To know what one does *not* need to read is half of the skill.

### Then the condition

Part 1 is a chain of `if` and `else if`. Mina writes it as a table, in her own words. That is slower than reading and much safer, since a table has no place for "and so on". Two kinds of numbers occur here. HTTP and FTP are two languages in which programs talk to a server. In both, each *answer of the server* begins with a number: 200 means that all is well, 404 that there is no such page, and numbers from 500 on that the server itself has a problem. The *exit code* is another number. With it, curl tells the shell at the end whether it was content.

| what happened | does curl try again? |
|---|---|
| the time was over, or the name of the server could not be found | yes |
| the server refused the connection | only with `--retry-connrefused` or `--retry-all-errors` |
| HTTP answers 408, 429, 500, 502, 503, 504, 522, 524 | yes |
| FTP answers 400 to 499 | yes |
| any other error | only with `--retry-all-errors` |

A server program that is just restarting does not answer "503, please wait". It is not there. So the operating system of the machine *refuses* the connection. That is the second row: without another option, curl does not even try a second time. Mina's guess was wrong.

This holds if the *program* restarts. If the whole machine restarts, nobody is there to refuse. Curl hears nothing, waits, and tries again after the timeout, which is the first row. The letter does not say which of the two it is. Ten seconds sound like a program, but Mina writes this down as an assumption.

<figure>
<img src="../figures/fig11-6.svg" width="680" alt="The program is off, the machine is on: curl knocks, the machine refuses at once, exit code 7, no second try. The machine is off: curl knocks, nobody answers, after a long time the timeout, and then curl tries again.">
<figcaption><b>Figure 11.6</b> Two kinds of "not there". A machine without the program answers with "no" at once. A machine that is off does not answer at all, and curl can only wait. The first is an error without a second try, the second is a timeout with one.</figcaption>
</figure>

Now compare with the manual. The page about `--retry` lists the timeout and the numbers of HTTP and FTP. That a name could not be found is in the code, but not on the page. This is not unusual, and nobody has lied. The code decides what happens. The manual says what the authors promise. When they differ, you have found something: a fault in one of them, or a detail on which you should not rely.

### Then the numbers

Part 2 calls `retry_sleep`. The first wait is 1 second (`RETRY_SLEEP_DEFAULT 1000L` in `tool_main.h`), and each further one is twice as long, up to 10 minutes. To wait longer each time is called **exponential backoff**. A server that is in trouble gets air to breathe. (If the server itself says how long to wait, in a line `Retry-After` of its answer, curl takes that time instead.)

So the longest silence that curl survives is the sum of the waits:

| `--retry` | waits in seconds | last try after |
|---:|---|---:|
| 3 | 1 + 2 + 4 | 7 s |
| 4 | 1 + 2 + 4 + 8 | 15 s |
| 5 | 1 + 2 + 4 + 8 + 16 | 31 s |

For *n* retries, it is 2ⁿ − 1 seconds, as long as no wait reaches the 10 minutes. The first try is not a retry, so `--retry 3` means up to four tries. Three retries are not enough for a server that sleeps for ten seconds, even with the right option. Four are. "About ten" may also be 16, so five are better.

### Check yourself

1. Why does Mina write a table and not simply read the conditions twice?
2. The server is behind another computer that answers "503" as long as it is asleep. What changes in the answer?

<details><summary>Answers</summary>

1. While reading, you believe that you have understood. While writing, you must decide for each case, and you notice the case that you skipped. Someone else can check a table against the code, but not a feeling.
2. Then curl does try again, without any further option. The sum is still 7 seconds with `--retry 3`, so it still fails at a silence of 10, unless the answer brings a longer `Retry-After`. (And a new danger: after the last try, curl writes the *error page* into `days.txt` and reports success. The option `--fail` prevents this.)

</details>

## 11.5 Ask the program, and ask the past

### An experiment

What we have is a hypothesis from reading. It is easy to misread 200 lines. The program itself knows better, and we can ask it. A small script starts a server that opens its door only after 10 seconds, and calls curl at once:

```sh
# Usage: asleep.sh SECONDS CURL-OPTIONS   Calls curl on a server that only starts after SECONDS.
wait=$1; shift; cd "$(mktemp -d)" || exit 1
mkdir web; echo closed > web/days.txt; port=$((20000 + $$ % 20000)); begin=$(date +%s)
(sleep "$wait"; exec python3 -m http.server $port --bind 127.0.0.1 --directory web) > /dev/null 2>&1 & server=$!
curl --silent -o days.txt "$@" "http://127.0.0.1:$port/days.txt"; code=$?
echo "curl $*: exit code $code after $(($(date +%s) - begin)) s, days.txt: $(cat days.txt 2> /dev/null || echo missing)"
{ pkill -P $server; kill $server; wait; } 2> /dev/null; exit 0

```

Mina predicts, and writes it down: without the option, an error after 0 seconds. With the option and 3 retries, an error after 7. With 4 retries, the file after 15. An error means that the exit code is 7, "could not connect".

```text
curl --retry 3: exit code 0 after 0 s, days.txt: missing
curl --retry 3 --retry-connrefused: exit code 7 after 7 s, days.txt: missing
curl --retry 4 --retry-connrefused: exit code 0 after 15 s, days.txt: closed

```

All times are right. The files are right, too: only the last one has it. But look at the first exit code. It is **0**. Curl did not get the file, says so on the screen, and tells the script that all is well. Ana's script would go on without a list, every night, and nobody would notice.

<figure>
<img src="../figures/fig11-7.svg" width="680" alt="The server opens after 10 seconds. With --retry 3, one try at 0 seconds, exit code 0, no file. With --retry-connrefused, tries at 0, 1, 3, and 7 seconds, exit code 7. With --retry 4, also at 15 seconds: exit code 0 and the file.">
<figcaption><b>Figure 11.7</b> The three experiments. Each dot is one try. The server opens after 10 seconds. The first command gives up at once, and with this version of curl it even reports success.</figcaption>
</figure>

### Read the right version

In the code of 8.24.0, there is no way to such a 0. The function gives back the result that it got. So one of our beliefs is wrong. The cheapest one to check: is this the program whose code we have read?

```text
$ curl --version | head -1
curl 8.14.1 (x86_64-apple-darwin26.0) ...
```

It is not. The Mac on which we wrote this chapter came with a curl that is one and a half years older. That happens all the time: the newest code on the web, an older program on the computer, and a third version on the server. Before you believe your reading, compare the versions. Your own computer may well show the correct 7 here.

### Ask the history

Something was different in 8.14.1. Who changed it, and why? The messages of the commits can be searched like the code (Section 10.4):

```text
$ git log --format='%h %cs %s' -i --grep=retry --since=2025-05-01 --until=2025-10-01 -- src/tool_operate.c
ce354d0f4 2025-09-18 tool_operate: Improve wording in retry message
ca034e839 2025-09-18 tool: fix exponential retry delay
da27db068 2025-08-08 tool_operate: cleanups
4d025fd91 2025-07-31 curl: make --retry-delay and --retry-max-time accept decimal seconds
b42776b4f 2025-06-09 tool_operate: fix return code when --retry is used but not triggered
dd22442e3 2025-05-19 tool_operate: make retrycheck() a separate function
99f5c5c79 2025-05-19 tool_operate: when retrying, only truncate regular files

```

The third line from below is our case. Its message has two sentences: the return code was wrong "when --retry is used but not triggered", and a new test, number 752, checks it. A user had reported it. And directly below it stands where it came from: "make retrycheck() a separate function". Three weeks earlier, somebody had moved these lines out of a larger function, only to make the code easier to read. At the end of the new function stood `return CURLE_OK`. The larger function had kept its error in a variable, and the new one forgot it.

<figure>
<img src="../figures/fig11-8.svg" width="680" alt="May 2025, 8.14.0: moved into a function, wrong exit code. July 2025, 8.15.0: repaired. September 2025, 8.16.0: cleanup, wrong waiting times. November 2025, 8.17.0: repaired.">
<figcaption><b>Figure 11.8</b> Seven months of one small feature, in 2025. Twice, a cleanup changed what the program did, and twice, a user noticed it before a test. The repairs came one or two releases later.</figcaption>
</figure>

It is no shame for curl, which has more than 2,000 test files and is one of the most carefully kept programs in the world. It shows how easily it happens. Chapter 12 is about how to move code without this accident.

The history answers questions that the code cannot answer:

| question | command |
|---|---|
| Why is this line here? | `git blame -L 470,480 FILE`, then `git show HASH` |
| Who knows about this file? | `git shortlog -sn --since=2025-01-01 -- FILE` |
| When did this feature come? | `git log --oneline --grep=WORD -- FOLDER` |
| When did this text appear or disappear? | `git log -S'TEXT' -- FILE` (this and `git blame` must first get old files, if your clone is as small as ours) |
| Which release has this commit? | `git tag --contains HASH` |

### Mina's answer

> No. If their program restarts and refuses connections, we lose the new list every night. With curl 8.14.0 and 8.14.1, which are on our computer, the script would not even notice. `--retry-connrefused` alone is not enough: with these two versions, `--retry` turns *every* error that is not retried into a success. So I let the shell do the retries.
>
> *Read* in curl 8.24.0, `src/tool_operate.c`, lines 372 to 525. *Tried* with 8.14.1: a server that sleeps for 10 seconds, one that breaks off in the middle of the file, and one that answers 404. *Not tried:* a machine that does not answer at all, and a server that accepts the connection and then says nothing. For the second, we need `--max-time`.

```sh
# Usage: getlist.sh URL   Replaces days.txt only when the whole new list is here. Tries for about 31 seconds.
for wait in 1 2 4 8 16 0; do
    if curl --fail --silent --show-error --connect-timeout 5 -o days.new "$1"; then mv days.new days.txt; exit; fi       # with the exit code of mv
    sleep $wait
done
echo "no new list, days.txt is from an earlier night" >&2; exit 1

```

It survives a silence of 31 seconds. The new list goes into a file of its own and replaces the old one only after a real success, so on a bad night, yesterday's list stays. The case with the broken file is the dangerous one. Mina's first idea was `curl --fail --retry 5 --retry-connrefused -o days.new URL && test -s days.new && mv days.new days.txt`. A server that broke off after 11 of 100 bytes showed what it was worth: curl 8.14.1 reported 0, the file was not empty, and one tenth of a list replaced a good one.

<figure>
<img src="../figures/fig11-9.svg" width="680" alt="11 of 100 bytes arrive. First idea: curl 8.14.1 with retry reports 0, the file is not empty, days.txt is replaced, 11 bytes left. Script: curl without retry reports 18, no move, the old list stays.">
<figcaption><b>Figure 11.9</b> The server breaks off after 11 of 100 bytes. The first idea trusts two signs, and both are wrong with this version of curl. The script calls curl without <code>--retry</code>, gets the true exit code, and leaves the old list alone.</figcaption>
</figure>

### Check yourself

1. Mina's times were all as predicted. Why was it still important to look at the exit codes?
2. In the history of a file, you find: "remove check for negative length, can never happen". What do you do before you believe it?

<details><summary>Answers</summary>

1. The prediction had three parts: the time, the file, and the code. Two right parts say nothing about the third. And it was the one that the script uses.
2. Look at who calls the function *today*. When the message was written, it may have been true for all callers. Then somebody added a new one. Look also for an answer in the later history: was it put back?

</details>

## 11.6 Keep what you have found

### Notes that can be checked

In the study with the ten programmers, much time went into finding the same places again. Their memory was the row of open files in the editor, and it was overwritten all the time [2]. A few lines of text are better. For each thing that you believe, write four parts:

```text
claim    a refused connection is tried again only with --retry-connrefused or --retry-all-errors
where    src/tool_operate.c:452 and 512, curl 8.24.0
how      read; tried with 8.14.1 (asleep.sh)
open     the same in parallel mode (-Z)?
```

The third part is the important one. *Read*, *tried*, *told by somebody*, and *guessed* are very different, and after two days you no longer know which one it was. The place needs the version, because line numbers move.

Give something back as well. If the manual has a gap, tell the project or send a repair (Chapter 34). If the code is your team's own, put the answer where the next person will search: a clearer name, a comment on *why*, a test.

### From grep to an index

The tools have a long history, and all of them answer the four questions of Section 11.3. `grep` came in 1973 and only knows text. `ctags`, from the end of the 1970s, writes a list of where each name is defined, so that the editor can jump there. `cscope`, from Bell Labs in the early 1980s, also knows who calls a function. In 2016, Microsoft published the **Language Server Protocol**: a program that understands one language answers questions such as "go to definition" and "find all uses", and any editor can ask it [3]. For C, `clangd` is such a server, begun in 2017. It uses the real compiler, so it is not confused by two variables with the same name. But it only sees code that is really compiled on this machine, and it cannot search in messages, settings, or documents.

<figure>
<img src="../figures/fig11-10.svg" width="680" alt="Text search finds definitions, uses, and callers only among many other hits, and finds manuals, scripts, and code for other systems. ctags finds definitions, also for other systems. cscope finds definitions, uses, and callers, also for other systems. A language server finds them exactly, but only in code that is compiled here.">
<figcaption><b>Figure 11.10</b> What each kind of tool can find. No row is full. The old search for text is the only one that also finds what is not C, such as a manual or a script. The youngest tool is the most exact one, and the only one that does not see code for other systems.</figcaption>
</figure>

At Google, 27 programmers let researchers record their searches for two weeks [4]. They searched 12 times on an average working day (half of them 6 times or less), usually in short sessions of one or two searches. In 61% of the cases, they said that they already knew the code well or a little. So searching is not only for newcomers.

**Evidence: weak.** One company, which studied itself, and few people.

### What a machine may do here

You can also ask a language model: "What does curl do with `--retry` when the connection is refused?" With access to the files, an agent does what we did, search by search, and often in a minute. For a map, for a first word to search for, or for the meaning of a strange line, this is a great help.

Two studies show what you pay. In the first, 32 people solved tasks in code that was new to them, with an explaining model in the editor or with a web search [5]. With the model, they completed a bit more of each task. They were not faster, and they did not understand the code better. In the second, 15 graduate students added features to an unfamiliar program, once with and once without GitHub Copilot, and then answered questions about it [6].

<figure>
<img src="../figures/fig11-11.svg" width="680" alt="Time: 21 minutes without Copilot, 11 with it. Right answers about the code: 7.9 of 15 without, 7.3 with it.">
<figcaption><b>Figure 11.11</b> With Copilot, the same people needed half the time. On the questions about the code, they did as badly as without it. To finish the work and to understand the code are two different results.</figcaption>
</figure>

**Evidence: weak.** Few people, most of them students, short tasks, and models that are older than yours. In the second study, everybody worked first without and then with Copilot, in the same program. By then they knew it better, so a part of the saved time may be practice. The same practice should have helped them with the questions, and it did not.

Often you do not need to understand, and then half the time is a good offer. When you will have to decide something, use the machine like a colleague who knows the town but sometimes makes up a street:

- Ask for *places*, not for explanations: "file and line for each statement". Then open them. A wrong place is noticed in seconds, a wrong explanation is not.
- Tell it the version. Its memory is full of older ones.
- Ask it for an experiment that would show the answer to be wrong, and run it.
- Write the note yourself.

### Limits

Reading answers what the code does. It does not always answer what it *should* do: for this, you need people, documents, and Chapter 4. It is weak where the behavior comes from many parts at once, from time, or from the data of a large system. There, watch the running program (Chapters 9 and 28). And some code is so tangled that every step opens three new questions. Then it can be cheaper to nail down its behavior with tests from outside and to change it step by step. This is the next chapter.

## Summary

- Programmers spend more than half of their time on understanding. Nobody reads everything. Start with a question that has an answer and write down your guess.
- Draw a rough map first: folders with sizes, documents, build, `main`, tests. Decide which part you leave alone.
- Follow words. Good ones are rare and come from outside: messages, options, error numbers. If a word does not help for some minutes, change it.
- Read the shape of a function before its lines. Write conditions as a table.
- What you have read is a hypothesis. Predict, run, and compare *everything* that you predicted.
- Check that the code and the program have the same version.
- The history tells why. Write down what you know, where it stands, and how you know it.

## Lab 11. Ten questions to a stranger

You answer ten questions about curl 8.24.0 that you cannot answer by guessing. It takes about 90 minutes. Download [lab-11.zip](https://leorium.com/software-engineering/downloads/lab-11.zip), get curl with `sh get.sh` (about 75 MB, once), and run `sh run.sh`. 1 of 21 checks passes before you start.

For each question, write into `answers.txt`: the answer, the place in the code as `file:line`, and how you found it. The script checks the answer *and* the place. The manual alone is not enough, since we want to know what the code does. For the last question, look into the history.

<details><summary>Hints</summary>

- If you do not know where to start: which word would the user see or type?
- Question 2: the sum in Section 11.4 has a condition.
- Question 3: the trail ends at a table. Section 11.3 shows how it goes on.
- Questions 5 and 7 lie in `lib`, not in `src`. What are the words for "how long a cookie lives" and "time to connect"?
- Question 8: the table of options has a second column.
- Question 10: `git log --grep`.

</details>

## Quiz 11

1. Turn this into a good question: "I should look at how our shop handles payments."
2. In a new project you find 1,200 hits for `user`. Name three ways to get fewer and better ones.
3. The message on the screen is `Found 3 problems in 2 files`. A search for it finds nothing. Why, and what do you search for?
4. You have found a function that is never called by name. Give two explanations, and how you would check each.
5. Calculate: how long a silence of the server does `curl --retry 7 --retry-connrefused` survive? And from which number of retries on is 2ⁿ − 1 wrong?
6. The manual says that an option takes at most 100 names. The code allows 128. What do you write into your own program, and what do you do besides?
7. A colleague says: "I have read the function, it cannot return 0." The program returns 0. Name three beliefs that you would check, the cheapest first.
8. Look at Figure 11.8. Both faults came from a cleanup. Why did the tests not find the first one, and what was done so that it does not come back?
9. Read these notes: "timeouts are handled in net.c, I think, seems to be 30". What is missing?
10. **For an agent.** You ask a coding agent whether it is safe to call `curl` without `--fail` in a script. It writes half a page of good text and says "yes". Write the message that you send back.
11. **What do you think?** A new colleague is told to spend the first two weeks only reading the code. What do you say to that?

<details><summary>Answers</summary>

1. For example: "If a customer presses 'pay' twice, do we charge the card twice?" It is a yes or no, one can be wrong, and the answer leads to an action.

2. Search for a text that a user sees; put the word into its form in the code (`"user"`, `struct user`, `user_create(`); limit the search to one folder or one kind of file (`git grep -n user_id -- 'src/*.c'`). Also: word borders with `-w`.

3. The numbers are filled in, for example `"Found %d problems in %d files"`. Search for `problems in`. If that finds nothing either, the text may come from a file with translations.

4. It is called through a pointer: search for its name *without* a parenthesis, find the struct, and then search for the field. It is really unused: remove it in a branch, compile for all systems, and run the tests. Also possible: a macro builds the name (`cc -E`), or it belongs to the interface of a library, and others call it.

5. 2⁷ − 1 = 127 seconds. The waits are 1, 2, 4, …, 512. The eleventh would be 1,024 and is cut to 600. So the formula is right up to 10 retries (1,023 s) and wrong from 11 on.

6. At most 100. This is the promise. The 128 can change tomorrow without notice. Besides: write to the authors, since one of the two is probably a mistake.

7. (1) Is it the same version, and was it really compiled again? (2) Is this the function that is called, or is there a second one, or an `#ifdef`? (3) Does the 0 come from here, or does somebody further up throw the result away? A breakpoint at the `return` settles (2) and (3).

8. No test used `--retry` together with an error that is *not* tried again and looked at the exit code. The repair brought test 752, which does exactly this: an answer "404" with `--fail --retry 1`, and the expected exit code 22.

9. The question, the place with line and version, the unit (30 seconds? milliseconds?), and how it is known. "I think" and "seems" are honest, but they do not say what would settle it.

10. For example: "Give me the file and line in curl 8.24.0 that decides which exit code is used after an HTTP answer of 500 without `--fail`. Then write a script that starts a small server which answers 500, calls curl with and without `--fail`, and prints both exit codes. Show me the output." (Without `--fail`, the code is 0, and the error page is in the file. So "yes" is wrong for most scripts.)

11. Reading without a question is slow, and most of it is forgotten. Better: small real tasks from the first day, each of which leads into another part, with somebody who can be asked. Some time for a map is well spent, and good notes of a newcomer are valuable: only somebody who does not know the code sees what is missing in the documents.

If you missed question 1 or 11, reread Section 11.1. For 2, 3, and 4, reread 11.3; for 5 and 6, 11.4; for 7 and 8, 11.5; for 9 and 10, 11.6.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| program comprehension | 程式理解 | exponential backoff | 指數退避 |
| to search the code | 搜尋程式碼 | exit code | 結束代碼 |
| definition | 定義 | language server | 語言伺服器 |
| function pointer | 函式指標 | index | 索引 |
| option (command line) | 命令列選項 | release | 發行版本 |

## References

1. Xin Xia and others, ["Measuring Program Comprehension: A Large-Scale Field Study with Professionals"](https://xin-xia.github.io/publication/TSE17.pdf), *IEEE Transactions on Software Engineering* 44(10), 2018.
2. Amy J. Ko and others, ["An Exploratory Study of How Developers Seek, Relate, and Collect Relevant Information during Software Maintenance Tasks"](https://faculty.washington.edu/ajko/papers/Ko2006SeekRelateCollect.pdf), *IEEE Transactions on Software Engineering* 32(12), 2006.
3. Microsoft, ["Language Server Protocol"](https://microsoft.github.io/language-server-protocol/overviews/lsp/overview/), 2016 to 2026.
4. Caitlin Sadowski, Kathryn T. Stolee, and Sebastian Elbaum, ["How Developers Search for Code: A Case Study"](https://research.google.com/pubs/archive/43835.pdf), *ESEC/FSE*, 2015.
5. Daye Nam and others, ["Using an LLM to Help With Code Understanding"](https://arxiv.org/pdf/2307.08177), *ICSE*, 2024.
6. Yunhan Qiao and others, ["Faster but Not Wiser: GitHub Copilot Decouples Programming Performance from Code Comprehension in Brownfield Tasks"](https://arxiv.org/pdf/2511.02922), 2025.
7. The curl project, [source code of version 8.24.0](https://github.com/curl/curl/tree/curl-8_24_0), December 9, 2026. The commits of this chapter are `dd22442e3`, `b42776b4f`, `da27db068`, and `ca034e839`. Copyright Daniel Stenberg and many contributors, license in the file `COPYING`.
