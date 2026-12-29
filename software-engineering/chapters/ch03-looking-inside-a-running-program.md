# Chapter 3. Looking inside a running program

In Chapter 2 you repaired a server without looking into a single program. The logs, the files, and the exit codes were enough. Often they are not. A program ends with two words, "Segmentation fault". Another one uses more memory every hour. A third one has been running since yesterday, and nobody knows what it does.

You could read the source again and again. This chapter shows a faster way: ask the running program. Where is it now? What is in its memory? What is it waiting for? Every system has tools that answer these questions, and behind them are four simple ideas.

By the end of the chapter you should be able to:

- explain what a pointer points into, and why a bad one sometimes crashes and sometimes does not;
- walk through a crashed program with a debugger, from the place of the crash back to its cause;
- choose the right checking tool for a memory fault, and know what it cannot see;
- find out what a silent program is waiting for;
- say where the time of a slow program goes, before you change it;
- say what a container is, and what it shares with the machine around it.

You need Chapters 1 and 2. If you want to work along, unpack [lab-03.zip](https://leorium.com/software-engineering/downloads/lab-03.zip). Its folder `text` has all the programs, and `text/README.md` the lines to type.

## 3.1 A program in memory

### The ticket

The city from Chapter 2 has a small program, `night`, that reads the log of the day and prints one line for each center: how many requests, and how long the slowest one took. It has worked for a year. Last week, center 17 got a new name, `center-17-sports-hall`. Now this happens:

```text
$ ./night < clean.log | head -n 3
40 groups, at most 5185 requests in one
center-25                  5079     42 ms
center-10                  4900     42 ms
$ ./night < new.log
Segmentation fault

```

(This is from Linux, as most outputs of this chapter. A Mac stops the program with other words, and earlier. Section 3.3 explains why, and `text/README.md` says how to see the same as here.)

**Segmentation fault** means: the program tried to use an address that does not belong to it, and the system stopped it. It says nothing about *where* or *why*. To find out, we need a picture of what the program has in memory.

### Four regions of your own

When a program starts, the system gives it a list of addresses that it may use. They are not addresses of the memory chips. The processor translates each one, in blocks called **pages**, often of 4,096 or 16,384 bytes. So each program has its own private numbers, and cannot even name the memory of another one. The tables for this translation are written by the **kernel**, the part of the system that controls the machine and that all programs share. If an address is not in the table, the processor calls the kernel, and the kernel ends the program.

The memory that your own code uses lies in four regions, and you can ask a program for them while it runs:

<figure>
<img src="../figures/fig3-1.svg" width="680" alt="The addresses of night, from low to high. Code, with main. Global data, with first. A large empty space. The heap, with the piece from malloc that text points to. A very large empty space. The stack, with the array line of main.">
<figcaption><b>Figure 3.1</b> The real addresses of <code>night</code> in one run on Linux. Between the heap and the stack lie also the libraries, such as the one with <code>strcmp</code>, which are left out here. Almost all of the rest belongs to nobody. An address from there stops the program at once.</figcaption>
</figure>

- **Code**: the instructions of the program. It can be read and executed, but not changed.
- **Global data**: variables that exist once, such as `first`, the beginning of the list.
- The **heap**: everything from `malloc`. A piece lives until you give it back with `free`.
- The **stack**: one block for each function that is running now, with its local variables. The block of a function is called a **frame**. It appears when the function is called and is gone when it returns.

A pointer is a number, nothing more. If you look at its value, you often know what it is. `0xaaaafa16e2b0` lies in the heap of Figure 3.1. `0x0` is `NULL`. A small number such as `0x18` is usually a field of a struct behind a `NULL` pointer. And we will soon meet a number that is really a word.

### When a mistake is punished

The machine checks only whether a page belongs to the program, and whether it may be written. It knows nothing about your arrays and structs. So a write that is one byte too long does *not* crash if the next byte also belongs to you. It changes something else.

This is why C faults are hard. The program does not stop at the wrong instruction. It stops later, somewhere else, when it uses the damaged value, or never. The language standard calls such a program's behavior **undefined**: after the wrong write, anything is allowed to happen, including a correct result until the week of the demonstration.

### Check yourself

1. In the run of Figure 3.1, a pointer has the value `0xffffe31cb370`. Which region is it in? What can go wrong if a function returns this pointer to its caller?
2. Why does `char a[10]; a[10] = 0;` often have no visible effect?

<details><summary>Answers</summary>

1. In the stack. It points to a local variable. After the function has returned, its frame is gone, and the next function call uses the same place for something else.
2. The byte behind the array belongs to the program, for example as an unused gap or as part of another variable. The machine sees nothing wrong. Whether you notice depends on what was there.

</details>

## 3.2 Asking after a crash

### The debugger

A **debugger** is a program that starts another one, or attaches to it, and can stop it, read its memory, and let it continue. On Linux it is usually `gdb`, on a Mac `lldb`. For readable answers, compile with `-g`. This adds a table to the program that says which address belongs to which line and variable. It does not make the program slower.

```text
$ gdb night
(gdb) run < new.log
Program received signal SIGSEGV, Segmentation fault.
__GI_strcmp () at ../sysdeps/aarch64/strcmp.S:136
(gdb) backtrace
#0  __GI_strcmp () at ../sysdeps/aarch64/strcmp.S:136
#1  0x0000aaaadb3b0b44 in find (name=0xaaaae98c8cd4 "center-14") at night.c:15
#2  0x0000aaaadb3b0d34 in main (argc=1, argv=0xffffc2793bd8) at night.c:42
(gdb) frame 1
#1  0x0000aaaadb3b0b44 in find (name=0xaaaae98c8cd4 "center-14") at night.c:15
15	        if (strcmp(g->name, name) == 0) return g;
(gdb) print g
$1 = (struct group *) 0x6c6c61682d
(gdb) print *first
$2 = {name = "center-17-", next = 0x6c6c61682d, requests = 1, slowest = 6}

```

Read this slowly. It has everything we need.

`backtrace` prints the frames on the stack, the newest first. The program was in `strcmp`, called by `find`, called by `main`. `strcmp` belongs to the system, and faults there are rare. So we go to the first frame that is ours, number 1, and look at what it handed over. `g` is `0x6c6c61682d`. That is neither in the heap nor `NULL`. It lies in the empty space.

Where did `g` come from? From `g->next` of the element before, in this case the first one. `print *first` shows it, and its name is strange, too: `center-17-`, without an end.

### A pointer that spells a word

Let us look at the bytes themselves. `x/24cb first` means: show 24 bytes from this address on, as characters.

```text
0xaaaad8998c90:	99 'c'	101 'e'	110 'n'	116 't'	101 'e'	114 'r'	45 '-'	49 '1'
0xaaaad8998c98:	55 '7'	45 '-'	115 's'	112 'p'	111 'o'	114 'r'	116 't'	115 's'
0xaaaad8998ca0:	45 '-'	104 'h'	97 'a'	108 'l'	108 'l'	0 '\000'	0 '\000'	0 '\000'

```

<figure>
<img src="../figures/fig3-2.svg" width="680" alt="The 24 first bytes of the struct. Bytes 0 to 9 are the field name and hold c e n t e r - 1 7 -. Bytes 10 to 15 are a gap and hold s p o r t s. Bytes 16 to 23 are the field next and hold - h a l l and three zeros.">
<figcaption><b>Figure 3.2</b> The first 24 bytes of the struct. The name should end after 10 bytes. It runs through the gap and into the pointer. Read as a number, the lowest byte first, the five letters <code>-hall</code> are <code>0x6c6c61682d</code>.</figcaption>
</figure>

The new name has 21 letters, and with the zero at the end it needs 22 bytes. The struct has room for 10. `strcpy` does not know that and copies all of them. Six bytes fall into a gap that the compiler left so that the pointer begins at a multiple of 8. They harm nobody. The rest overwrites `next`.

Remember this trick. If a pointer lies in no region, and its bytes are letters or signs that make sense (`0x20` to `0x7e`, and `0x0a` for the end of a line), it is probably text. Somebody wrote a string over it. (Do not be fooled by `0x5555...`. That is "UUUU", but on many Linux machines the code of a program under `gdb` really lies there.)

A shorter name shows how much luck is involved. `center-100` has 10 letters and needs 11 bytes. The eleventh falls into the gap, and the program works. With 16 letters, one zero byte lands in the pointer and changes it to an address nearby. With 21, we get our crash. *The fault was there all the time.* The crash needed a long name.

### From the crash to the cause

The crash happened in `find`, line 15. The cause is in `add`, line 24:

<figure>
<img src="../figures/fig3-3.svg" width="680" alt="Three moments. Line 25 of the log: add, line 24 of the program, writes over next. Nothing happens. Then the first row is counted. Line 26 of the log: find, line 15, follows next. Crash.">
<figcaption><b>Figure 3.3</b> The program went on after the wrong write. It read the next line of the log before it used the damaged pointer. In a large program, this gap can be hours and a million lines.</figcaption>
</figure>

We found the cause by thinking backward: who changes this value? The debugger can also answer this directly. A **breakpoint** stops the program at a line, if you like only under a condition. A **watchpoint** stops it whenever a value changes:

```text
$ gdb night
(gdb) break night.c:24 if name[9] == '-'
Breakpoint 1 at 0xbcc: file night.c, line 24.
(gdb) run < new.log
Breakpoint 1, add (name=0xaaaaf6668c54 "center-17-sports-hall") at night.c:24
24	    strcpy(g->name, name);
(gdb) watch g->next
Watchpoint 2: g->next
(gdb) continue
Watchpoint 2: g->next
Old value = (struct group *) 0xaaaaf6668b90
New value = (struct group *) 0x6c6c61682d
add (name=0xaaaaf6668c54 "center-17-sports-hall") at night.c:25
25	    return g;

```

The value before, the value after, and the place: the search is over. Be careful with the line. The debugger shows the line that comes *next*, 25. Line 24 has just run. (Usually `gdb` watches with the help of the processor and stops even earlier, inside `strcpy`. Then `backtrace` shows that line 24 called it.) If a wrong value appears "from nowhere", a watchpoint on it is often the shortest way.

Now to the repair. A tempting one is in `find`: if the pointer looks bad, stop the loop. The crash is gone, and all centers behind number 17 are missing from the report. You have repaired the messenger. The real repair gives the name enough space, and copies no more than fits:

```c
char name[64];
snprintf(g->name, sizeof g->name, "%s", name);
```

`snprintf` cuts a name that is too long, which is also a decision. For a report it is fine. For a password, it would not be.

### The commands you need

Six commands do most of the work. On a Mac, `lldb` understands most of the same words. (We ran `gdb`, and took the second column from the project's own table [1].)

| Question | gdb | lldb |
|---|---|---|
| start it | `run < new.log` | `process launch -i new.log` |
| how did it get here? | `backtrace` | `bt` |
| go to frame 1 | `frame 1` | `frame select 1` |
| what is in it? | `print *g` | `p *g` |
| stop at a line | `break night.c:24` | `breakpoint set --file night.c --line 24` |
| who changes it? | `watch g->next` | `watchpoint set variable g->next` |

After a stop, `next` runs one line, `step` goes into a function, and `continue` runs to the next stop. If the program runs already, `gdb -p` with its process number attaches to it. You may need the rights of the administrator, because a debugger can read everything, also passwords.

### Debugger or printf?

Many good programmers mostly add `printf` lines. Is that wrong? A group of researchers asked 176 developers, and also watched how 458 developers used the debugger in their editors, with a tool that each had installed [2]. Fewer than a third of them started the debugger at all during the study, and conditional breakpoints or watchpoints were rare. Of the active time in the editor, about 14% went into debugging.

<figure>
<img src="../figures/fig3-4.svg" width="680" alt="Active time in the editor: reading code 49 percent, typing 23, debugging 14, running tests half a percent.">
<figcaption><b>Figure 3.4</b> Where the active time in the editor went. Half of all debugging sessions were over in 40 seconds. Reading takes far more time than typing, which will matter in Chapter 11.</figcaption>
</figure>

**Evidence: medium.** The use was measured, not only asked. But the people had chosen to take part, and the study could not see a debugger outside the editor. It shows what developers *do*, not what is better.

The two answer different questions. `printf` shows many values over time, and works everywhere. You need to know what to print, and compile again. The debugger shows everything at one moment, also what you did not think of. For a crash, begin with the debugger: the backtrace costs one minute. For "which of 10,000 rounds goes wrong", print.

### Check yourself

1. In a backtrace, frame 0 is `free`, frame 1 is `list_remove` from a library that you did not write, frame 2 is `close_door` in your code. Where do you begin to look? Is the fault there?
2. A pointer has the value `0x0000000a30303532`. What do you suspect?

<details><summary>Answers</summary>

1. In `close_door`, the first frame that is yours: which pointer did it give to `free`? The cause can be much earlier, for example a second `free` of the same piece, or a write that damaged the notes that `malloc` keeps between the pieces.
2. The bytes from the lowest on are `32 35 30 30 0a`: "2500" and the end of a line. Somebody wrote a line of text over the pointer, or read a file into a place that is too small.

</details>

## 3.3 Making hidden faults loud

### A checker beside every byte

With luck, a crash follows soon after the fault. Without luck, a wrong byte sits in memory and changes a number once a month. Look at this function. It is wrong, and it nearly always works:

```c
static char *copy(const char *text) {
    char *c = malloc(strlen(text));
    if (!c) exit(1);
    return strcpy(c, text);
}
```

It needs one more byte, for the zero at the end. `malloc(5)` really gives a few bytes more, since it works with fixed sizes, so nothing happens. With 24 letters, on some systems, the zero destroys the notes of `malloc`.

A **sanitizer** makes such a fault visible at once. The compiler adds a check before each access to memory. The most used one is AddressSanitizer, built at Google and described in 2012 [3]:

```text
$ cc -g -fsanitize=address -o five five.c
$ ./five
==121==ERROR: AddressSanitizer: heap-buffer-overflow on address 0x502000000015 at pc 0xffffac64b354 bp 0xffffeba3ca90 sp 0xffffeba3c270
WRITE of size 6 at 0x502000000015 thread T0
#1 0xaaaadfc80b94 in copy /tmp/five.c:10
0x502000000015 is located 0 bytes after 5-byte region [0x502000000010,0x502000000015)
allocated by thread T0 here:
#1 0xaaaadfc80b6c in copy /tmp/five.c:8
  0x502000000000: fa fa[05]fa fa fa fa fa fa fa fa fa fa fa fa fa

```

It names the line of the wrong write *and* the line where the piece was allocated. How does it know?

<figure>
<img src="../figures/fig3-5.svg" width="680" alt="Memory in groups of 8 bytes, and one byte of notes for each group. The two groups before the piece have the note fa, forbidden. The piece has 5 usable bytes and 3 forbidden ones, note 05. The groups behind it have fa again. The write of green fills five bytes; the sixth, the zero, is forbidden.">
<figcaption><b>Figure 3.5</b> For each 8 bytes of memory there is one byte of notes. <code>05</code> means: only the first five may be used. <code>fa</code> marks a forbidden zone around the piece. The write of a sixth byte asks the notes first, and is caught.</figcaption>
</figure>

The compiler adds this question to your own code. For functions of the library that work on memory, such as `strcpy` and `malloc`, the tool brings its own versions, which ask for all bytes at once. Here it was its `strcpy` that saw the mistake.

After `free`, the notes of a piece are changed to "freed", and the piece is not given out again for a while. So the use of freed memory is caught as well.

The price is that every access has to look up a note. The authors measured programs that took 73% longer on average, and used more than three times the memory. That is too much for most servers in daily use, and cheap for tests. In return, the tool found over 300 unknown faults in the web browser Chromium.

An older way needs no new compilation. Valgrind, described in 2007 [4], runs the finished program step by step and checks each one. You need it when you do not have the source. But it takes 10 times as long and more, and it works on Linux, not on current Macs.

### What it does not see

We expected AddressSanitizer to catch our program `night` at line 24. It did not. It reported only the crash in `find`, which we knew already. Look at Figure 3.5 again and at Figure 3.2, and you can say why: the wrong write stayed *inside one piece* from `malloc`. All 32 bytes of the struct are allowed. No forbidden zone lies between two of its fields.

Another check finds it. With `-D_FORTIFY_SOURCE=2` and optimization, the compiler replaces `strcpy` by a version that knows the size of the field:

```text
$ cc -g -O1 -D_FORTIFY_SOURCE=2 -o night night.c
$ ./night < new.log
*** buffer overflow detected ***: terminated

```

On a Mac this check is on by default. There, the first version of `night` stops at the right place with exit code 133, which is 128 plus signal 5.

So each tool sees a part. AddressSanitizer sees the borders of pieces. `-D_FORTIFY_SOURCE` sees some functions of the library, if the compiler knows the size. `-fsanitize=undefined` sees overflow of `int`, bad shifts, and an index outside of an array whose size is known. And all of them see only what *happens in this run*. No test with a long name, no report.

How much does this matter? The Chromium project reports that about 70% of its serious security faults were faults of memory [5].

**Evidence: medium.** The 73% and the 300 faults are the authors' own numbers for their own tool. The 70% come from one company about one program, counted over 912 faults since 2015. It says nothing about programs in other languages, or about small ones.

Our rule for the rest of the book: *the tests of a C program always run with the sanitizers.* It costs one more line in the script.

### Memory that never comes back

After the repair of the name, `night` works. But the city wants to run it for a whole month at once, and somebody notices how much memory it takes:

<figure>
<img src="../figures/fig3-6.svg" width="680" alt="Largest memory of night2 and night3 for three lengths of the log. night2: 4.5, 7.6, 13.8 megabytes. night3: 1.3 megabytes each time.">
<figcaption><b>Figure 3.6</b> The memory of <code>night2</code> grows with every line of the log, although only 40 centers have to be remembered. After the repair, the size of the log does not matter.</figcaption>
</figure>

This is a **leak**: memory that the program got, does not need any more, and never gives back. When the program ends, the system takes everything back. So a leak hurts only in programs that run for long or read much. A server with a leak of 64 bytes for each request, at 100 requests in a second, loses half a gigabyte a day.

On Linux, AddressSanitizer looks for lost pieces when the program ends. On a Mac, `leaks --atExit -- ./night2 < new.log` does the same without a new compilation:

```text
$ cc -g -fsanitize=address -o night2 night2.c
$ ./night2 < new.log > /dev/null
Direct leak of 10117350 byte(s) in 199437 object(s) allocated from:
    #1 0xaaaae5ac1298 in copy /tmp/night2.c:29
    #2 0xaaaae5ac1420 in main /tmp/night2.c:38

```

The log has 199,438 lines, and 199,437 pieces are lost: all but the last one. Its address was still in some old place in memory, so the tool did not count it. The report names the place where the memory came from. It cannot name the place where the `free` is missing, because that place does not exist. You have to decide who is responsible. In this program, `main` asks `copy` for a piece, so `main` has to give it back. It must do so on *both* ways to the end of the loop, also when it leaves a bad line with `continue`. Such a rule belongs into the description of `copy`: "the caller must give the piece back". Chapter 5 calls this a contract.

### Check yourself

1. A program writes into a piece of memory after `free`. Which of the three checks finds it?
2. The memory of a server grows for two hours and then stays at 300 MB. Is that a leak?

<details><summary>Answers</summary>

1. AddressSanitizer, since the notes say "freed". `-D_FORTIFY_SOURCE` looks only at sizes, and `-fsanitize=undefined` does not check it. If the piece has been given out again in the meantime, even AddressSanitizer sees nothing. That is why it waits before it does so.
2. Probably not. A leak has no end. Perhaps the server keeps answers for later (a cache) and stops at a limit. Look at what happens on the next day.

</details>

## 3.4 The program that does nothing

### Computing or waiting

The next ticket: "The program has been running since yesterday evening and prints nothing." There are two very different reasons. It *computes*, perhaps in a loop that never ends. Or it *waits*, for a file, for an answer, for another program. The command `time` separates them, after the program has ended, and `ps` or `top` while it runs:

<figure>
<img src="../figures/fig3-7.svg" width="680" alt="The time on the clock of three programs. The first: all of it user, it computes. The second: user and sys nearly 0, it waits. The third, dd with one byte at a time: 27 percent user, 73 percent sys, the kernel works for it.">
<figcaption><b>Figure 3.7</b> <code>real</code> is the time on the clock. <code>user</code> and <code>sys</code> are the times in which the processor worked, in the program itself and in the kernel for it. If they are far below <code>real</code>, the program waited, or the machine was so busy that it did not get its turn.</figcaption>
</figure>

A computing program needs a look at its functions (Section 3.5). A waiting one needs another question: waiting *for what*?

### Asking the kernel

A program cannot open a file, send a message, or wait on its own. It has to ask the kernel. Such a request is a **system call**. There are a few hundred of them, and you know some by now: `open`, `read`, `write`, `fork`, and `exec`. So if you can see the system calls, you see almost everything that a program does with the world outside. (Not everything: a program can share a piece of memory with a file or with another program, and then read and write it without any call.)

On Linux, `strace` shows them. A small program says "cannot start" and nothing else. Which file is it missing?

```text
$ ./start
cannot start
$ strace -e trace=openat ./start
...
openat(AT_FDCWD, "/etc/night/centers.txt", O_RDONLY) = -1 ENOENT (No such file or directory)

```

Each line has the name of the call, its arguments, and after `=` the answer. An answer of -1 is a failure, and the word after it is the reason. ENOENT means that the file does not exist, EACCES that it is forbidden. The program knew the reason and did not tell us. (When you write the message yourself, print the name of the file and the reason. `perror` does it.)

`strace` stops the program at every call, which can make it many times slower, so be careful with it on a busy server. On a Mac there is no `strace`. Its relatives need the administrator and, for many programs, a system protection switched off, which you should not do for this. Use `sample` and `lsof` instead, as in the next section.

### Two programs, two locks

The program that hangs is `lock`. It needs two files alone for itself, so that nobody else changes them at the same time. The system offers a **lock** for that: whoever asks second has to wait until the first gives it back. Each night, one job locks the bookings and then the report. Since last week, a second job does the same in the other order.

```text
160 has bookings.txt
162 has report.txt
$ sudo strace -p 160
flock(4, LOCK_EX
$ ls -l /proc/160/fd
3 -> /tmp/bookings.txt
4 -> /tmp/report.txt

```

We attach to the first process. It is inside one system call, `flock`, and the call does not return. The first argument is 4. That is a **file descriptor**, the small number under which a process knows an open file. In the folder `/proc`, Linux shows what the numbers mean: 3 is the bookings, which it has, and 4 is the report, which it wants. On a Mac, `sample` with the process number shows the same call at the end of its tree, and `lsof -p` shows the files.

<figure>
<img src="../figures/fig3-8.svg" width="680" alt="Process 160 has bookings.txt and waits for report.txt. Process 162 has report.txt and waits for bookings.txt. The arrows form a circle.">
<figcaption><b>Figure 3.8</b> Each process holds what the other one wants. Neither can give up its lock before it has the other. This circle never ends by itself.</figcaption>
</figure>

This is a **deadlock**. Stopping one of the processes helps for tonight. The repair is a rule: *everybody takes the locks in the same order.* If all take the bookings first, the second process waits at the beginning, with empty hands, and the first one can finish. With a rule for the order, a circle is impossible: somebody holds the last lock of all, and does not wait for any other.

The rule must be written where every programmer finds it, since no compiler checks it. Another way is to wait only for a limited time, give everything back, and start again. That needs no agreement, but costs repeated work.

### The end that nobody closes

A second common wait looks similar, and you will meet it in the lab. A program starts another one and sends it data through a pipe. The reader reads until the *end of the file*. For a pipe, this end comes when nobody has it open for writing any more. And `fork` copies all open files. So if the reader itself still holds a copy of the writing end, it waits for its own end, for ever. The sign is a process that hangs in `read`, on a pipe.

<figure>
<img src="../figures/fig3-9.svg" width="680" alt="After fork, parent and child both have the reading end and the writing end of the pipe. The parent keeps only the writing end, the child only the reading end. If the child keeps its writing end, it waits for itself.">
<figcaption><b>Figure 3.9</b> After <code>fork</code>, both processes have both ends of the pipe. Each must close the ends that it does not use. One forgotten end for writing, and the reader never sees the end.</figcaption>
</figure>

### Check yourself

1. `time` says: real 12.0 s, user 0.2 s, sys 11.1 s. What do you look at next?
2. Three programs use three locks A, B, and C. The first takes A then B, the second B then C, the third C then A. Can they deadlock? What do you change?

<details><summary>Answers</summary>

1. It neither waits nor computes itself: the kernel works for it. It probably makes a huge number of system calls, for example one `write` for each byte. `strace -c` counts them.
2. Yes, all three, if each has its first lock. The third has to take A first and then C. Then the order A, B, C holds for all.

</details>

## 3.5 Where the time goes

### Stop it ten times

The last ticket: `./night2` takes less than a tenth of a second. `./night2 seconds < new.log`, which counts the requests in each second instead of each center, took about 30 seconds on our machine, for the same log. Why?

Do not guess, and do not start to improve lines that look slow. Measure. The simplest way needs only the debugger. Stop the program at some moment and look at the backtrace. Let it go on, and stop it again. We did this ten times:

```text
strcmp find main
find main
strcmp find main
strcmp find main
strcmp find main
strcmp find main
find main
strcmp find main
strcmp find main
strcmp find main

```

Every time, it was in `find`, usually in the `strcmp` that `find` calls. A function that takes 90% of the time is found by 9 of 10 random stops, on average. This is called **sampling**, and it is what a **profiler** does, only a thousand times a second and without your hand.

How sure can ten stops make us? If `find` took only 74% of the time, all ten stops would hit it with a chance of $`0.74^{10} = 5\%`$. So the true share is probably higher than that. To decide what to improve, this is enough. To say whether it is 97% or 99%, it is not.

<figure>
<img src="../figures/fig3-10.svg" width="680" alt="A flame graph of 678 samples. At the bottom main with 678. On it find with 672. On find, strcmp with 263. The other 6 samples are in reading and cutting lines.">
<figcaption><b>Figure 3.10</b> One second of <code>night2 seconds</code>, seen by <code>sample</code> on a Mac: 678 stops, 672 of them in <code>find</code>. The rest, reading and cutting the lines, hardly matters. Read such pictures by width, not by height.</figcaption>
</figure>

On a Mac, `sample night2 1` watches a running program for one second and prints a tree like this. On Linux, `perf record -g ./night2 seconds < new.log` and then `perf report` do it with the help of the processor [6]. (`perf` needs rights that the machine for our examples does not give, so we show no output.) Pictures of this kind, with one bar for each function and its callers below it, are called **flame graphs**.

### From the place to the reason

The profiler says where, not why. For the why, look at `find` and count. It walks through the list until it finds the name. With 40 centers that is at most 40 steps. But a log of one day has 86,339 different seconds. For each *new* second, `find` walks through the whole list, only to say "not there". Together that is about $86{,}339^2 / 2$, or 3.7 billion steps.

<figure>
<img src="../figures/fig3-11.svg" width="680" alt="Steps in the list. 25,000 lines: 0.06 billion. 50,000 lines: 0.23. 100,000 lines: 0.94. 199,437 lines: 3.73 billion.">
<figcaption><b>Figure 3.11</b> The steps in the list, counted. Twice as many lines cost four times as many steps. No faster computer helps against such a curve for long.</figcaption>
</figure>

If the time grows with the square of the input, the program was fast in every test and is slow in real life. Tests are small. This is why you should try a program once with an input that is ten times larger than today's.

The repair is not a faster `strcmp`. It is a better way to search. `night4` calculates a number from the name, and looks only into one of 131,072 short lists. Such a **hash table** looks at only about one name for each search here. It stays that fast as long as there are not many more names than lists. For ten million names, one would need more lists, and good hash tables grow by themselves. The same log now takes less than a tenth of a second.

### How much can it bring?

Before you improve something, calculate what is possible. If a part takes the share $p$ of the time and you make it $s$ times faster, the whole becomes

$$\frac{1}{(1-p) + p/s}$$

times faster. This is Amdahl's law, from 1967. With $p = 0.99$ and a huge $s$, we can win a factor of 100. With $p = 0.20$, even an infinitely fast version brings only $1/0.8 = 1.25$. That can be worth it, but know it before you spend a week.

Large companies sample all the time. Google described in 2010 how it takes samples of programs on thousands of its machines, day and night, for less than a few percent of their time [7]. The question is the same as in our ten stops, asked of a whole company: where does the time go? Chapter 31 goes deeper, with careful measurements and with their traps.

### Check yourself

1. You stop a program 10 times. 6 stops are in `read`, called by `load`. Which question do you ask first?
2. A function takes 30% of the time. A colleague offers a version that is 3 times faster. How much faster will the program be?

<details><summary>Answers</summary>

1. Whether the program was waiting there or working. In `read`, it probably waited for the disk or for another machine. A faster function does not help then. Fewer or larger reads might.
2. $1/(0.7 + 0.1) = 1.25$ times.

</details>

## 3.6 A machine in a box

### Works on my machine

You have now seen three differences between a Mac and Linux: the debugger, `strace`, and a compiler that finds a fault on one system and not on the other. The city's servers run Linux. How do you try a program there without a second computer?

One way is a **virtual machine**: a program that imitates a whole computer, on which you install another system with its own kernel. It takes gigabytes, and up to a minute to start.

A **container** is lighter, and often misunderstood. It is *not* a small computer. It is an ordinary process, or a few of them, to which the kernel shows a different picture of the world: other files, its own process numbers, its own network. Look at it from inside:

```text
$ docker run --rm ubuntu:24.04 ps -ef
UID          PID    PPID  C STIME TTY          TIME CMD
root           1       0 20 09:58 ?        00:00:00 ps -ef
$ docker run --rm ubuntu:24.04 head -n 1 /etc/os-release
PRETTY_NAME="Ubuntu 24.04.5 LTS"
$ docker run --rm ubuntu:24.04 uname -sr
Linux 7.0.12-linuxkit

```

The first process there has the number 1, and it is our own command. No system was started. The file `/etc/os-release` says Ubuntu, because the files are from Ubuntu. But the kernel, shown by `uname`, belongs to the machine around it.

<figure>
<img src="../figures/fig3-12.svg" width="680" alt="Three columns. Containers on Linux: the machine, one kernel, two containers with their own files. Virtual machines: the machine, a program that imitates machines, two virtual machines each with a kernel and files. Containers on a Mac: the Mac, one virtual machine with a Linux kernel, two containers in it.">
<figcaption><b>Figure 3.12</b> Containers share one kernel and bring their own files. Virtual machines each bring a kernel. On a Mac, containers need Linux, so a program such as Docker Desktop hides one virtual machine below them.</figcaption>
</figure>

The files come from an **image**, a packed folder tree with everything that a program needs: libraries, tools, settings. If the image is the same everywhere, so is the result, mostly. "Mostly" because the kernel, the type of processor, and the clock still come from outside.

The ideas are old. In 1979, Unix got the call `chroot`, which shows a process another root folder. In 2000, FreeBSD added its "jails", with own processes and an own network [8]. Linux got the parts for it one after the other in the 2000s. Docker made them easy to use in 2013, mainly through the images and a place to share them. In 2015, Docker and others founded a group that wrote down the formats, so that images work with the tools of many makers [9]. Today, most cloud services take a container image as the form in which you give them a program.

### Using one

```{ .sh .no-copy }
docker run --rm -it -v "$PWD":/work -w /work ubuntu:24.04 bash
```

This starts `bash` with the files of Ubuntu 24.04. `-v "$PWD":/work` shows your current folder inside as `/work`, `-w` begins there, `-it` connects your keyboard, and `--rm` removes the container at the end. Everything that you write outside of `/work` is gone afterward. That is a feature: each start is clean.

This image has no compiler and no debugger. `text/Dockerfile` in the lab is a recipe for one that has them: `docker build -t tools .` builds it, and then you use `tools` instead of `ubuntu:24.04`.

Four warnings. The first start downloads the image. Ubuntu's is about 29 MB and takes 106 MB on the disk, but with a compiler and the tools of this chapter it is quickly 500 MB, and images of a gigabyte are common. Look at the size before you load one. Second, an image comes from strangers and runs on your machine. Use official ones. Third, a container is a weaker wall than a virtual machine, since all share one kernel. Do not run a program that you distrust in one and feel safe. Fourth, a name such as `ubuntu:24.04` can point to a newer image next month. Where you need exactly the same one, use its long number, the *digest*.

Inside, a debugger must be allowed to look into other processes. For a program that you start with `gdb` yourself, Docker's usual setting is enough. To attach to a running one with `-p`, add `--cap-add=SYS_PTRACE` to `docker run`.

### Check yourself

1. In a container, you delete `/etc/passwd` by mistake. What happens on your machine?
2. A program works in a container on an Intel server and gives a slightly different number in the same image on a Mac with an M chip. How is that possible?

<details><summary>Answers</summary>

1. Nothing. The container has its own copy of the files, and with `--rm` it is thrown away. It would be different for files under a folder that you connected with `-v`.
2. The image has one version for each type of processor, compiled differently. For example, C leaves open whether `char` can be negative, and the two make different choices. The way the compiler rounds in calculations with `double` can also differ.

</details>

## 3.7 From the symptom to the tool

### One map

You have seen about ten tools. More important than their names is the order of the questions:

<figure>
<img src="../figures/fig3-13.svg" width="680" alt="A map from the symptom to the tool. It crashes: where, and which value is bad? gdb, lldb. Results are sometimes wrong: who writes where it should not? sanitizers. Memory grows: which pieces are never freed? sanitizer, leaks. It hangs and computes nothing: which call does not return? strace, sample, lsof. It is slow and computes: which function holds the samples? perf, sample. It works only on one machine: what is different? a container.">
<figcaption><b>Figure 3.13</b> First decide which kind of trouble it is. Then ask one question that a tool can answer. The names below are for Linux, then for a Mac.</figcaption>
</figure>

### What a machine may do here

A language model reads a backtrace or a report from a sanitizer well, and often names the cause at once. Give it the complete text and the source, not your summary. It also knows the options of `gdb` and `perf` that nobody remembers. A coding agent can run the program under the sanitizer, read the report, and try a repair, in a loop.

Watch the *kind* of repair. An agent that is asked to "stop the crash" may add a check for a bad pointer, and the crash stops. So ask for the cause first, and accept a repair only if it explains all you saw: here, why the name was cut, why the pointer spelled a word, and why it began last week. And do not attach a debugger to a server with real customers for an agent. It shows everything in memory, also what must not leave the house.

### Limits

Our programs had one thread, and the faults came back in each run. Faults that depend on timing disappear when you look, because a debugger or `strace` changes the timing. Other tools exist for them. On a server you often cannot stop anything, so a program must write down in advance what you will want to know. That is Chapter 28. And finding the *place* of a fault is not the same as finding its cause step by step when nothing crashes. That is Chapter 9.

## Summary

- A pointer is a number. The kernel only checks whether a page belongs to the program. A wrong write inside your own memory does not crash, but damages something.
- Begin at the first frame of the backtrace that is yours, and go back from the bad value to the line that wrote it. A watchpoint finds it directly.
- Sanitizers make hidden faults loud, but each sees only a part, and only in the run that you test.
- A program that hangs computes or waits. If it waits, ask for the system call and the file. Deadlocks disappear with one order for all locks.
- Measure before you improve. A few random stops find the place. Counting steps finds the reason. Amdahl's law says what you can win.
- A container is a process with its own view of files and processes. It shares the kernel.

## Lab 3. Four tickets

Four small programs of the city's door system, four tickets. It takes about 90 minutes. Download [lab-03.zip](https://leorium.com/software-engineering/downloads/lab-03.zip) and run `sh run.sh`. 5 of 22 checks pass before you start. The script needs up to a minute as long as programs hang.

1. **`doors.c` crashes** if there is an empty line in its list. An empty line only separates two floors and does not count as a door. (15 minutes)
2. **`watch.c` uses more memory every day.** A million events must not need more than twenty thousand. (20 minutes)
3. **`join.c` is slow** with long lists. For 300,000 names it may take at most 2 seconds of computing. (20 minutes)
4. **`rank.c` never ends.** It sends its lines to the program `sort`. (25 minutes)
5. **`answers.txt`**: six outputs to read. (10 minutes)

For each ticket, first find the place with a tool, and write one sentence with the cause before you change anything. The tests try hard to notice if you repair only the symptom.

<details><summary>Hints</summary>

- Ticket 1: the crash is in a function of the system. Go down the backtrace to the first line of yours. What is `n` at this moment, and how many doors are in the list?
- Ticket 2: count the calls of `malloc` for one door, and the calls of `free`. After `free(d)`, may you still read `d->next`?
- Ticket 3: `strcat` has to find the end of the text first. How long is that way after 100,000 names? The program knows the end already.
- Ticket 4: use Figure 3.9. Write down who has which end after `fork`, for both pipes. There are two writers too many.
- To look at a program that hangs: start it with `./build/rank < rank.c &`, then `sample rank 1` on a Mac, or `gdb -p` or `strace -p` with its number on Linux.

</details>

## Quiz 3

Work on paper. Plan 60 minutes.

1. A program crashes with the address `0x10`. The source has `struct room { char name[16]; struct room *next; };` and a line `r = r->next;`. What probably happened?
2. A program runs correctly 1,000 times with a write behind the end of an array. Explain how this is possible, and why it is no proof that the program is right.
3. The backtrace says: 0 `strlen`, 1 `print_name`, 2 `print_all`, 3 `main`. In frame 1, `name` is `0x7265626d754e`. What do you do next?
4. For each fault, say whether AddressSanitizer reports it, and why: (a) reading one element behind an array from `malloc`; (b) writing from one field of a struct into the next; (c) returning a pointer to freed memory without using it; (d) an endless loop.
5. **Calculate.** A server leaks 200 bytes for each request and gets 50 requests in a second. It has 2 GB that it may use, and needs 400 MB of them itself. After how many hours does it fail? The team suggests restarting it every night. Is that a solution?
6. **Find the flaw.** "Our program is safe. We ran all tests with AddressSanitizer and there was no report."
7. A process has been waiting for an hour. `strace` shows only `read(5, `. Which two commands or files tell you more, and what are you looking for?
8. **Design.** Two programs each lock an account of the sender, then the account of the receiver, and move money. Show how they can deadlock, and give a rule that prevents it for any number of accounts.
9. **Calculate.** Ten random stops: 5 in `sort_all`, 3 in `read_file`, 2 elsewhere. You can make `sort_all` 10 times faster in a week, or `read_file` 3 times faster in a day. Compare. Why should you take more samples first?
10. **Compare.** Your team wants to test on Linux, and everybody has a Mac. Choose between a container, a virtual machine, and one shared Linux server. Give one advantage and the price of each.
11. **Judge.** A colleague turns off optimization, and the crash disappears. "It was a fault of the compiler." What is more probable, and how do you check it?
12. **Find the cause.** A report is right for small files. For files above 4 GB, it stops after a few seconds and prints totals that are too small. It does not crash, and there is no leak. Name two possible causes and a tool that separates them.

<details><summary>Answers</summary>

1. `r` is `NULL`. `next` lies 16 bytes behind the beginning of the struct, and 16 is `0x10`. So the program read `next` of a room that does not exist. The question is why `r` could be `NULL` there, for example at the end of the list or after a failed search.

2. The byte behind the array belongs to the program, perhaps as an unused gap. The kernel allows the write, and nobody reads the damaged place. Another compiler, another option, or another variable beside the array can change that. The runs show only that there was no visible effect *in this arrangement*.

3. The value spells a word: from the lowest byte on, `4e 75 6d 62 65 72` is "Number". So a string was written over the pointer. Find out where the pointer is stored (a struct, an array) and what lies in front of it. Then set a watchpoint on it, or run with AddressSanitizer, which finds the write if it crossed the border of a piece.

4. (a) Yes, the byte lies in the forbidden zone. (b) No, both fields are in the same allowed piece. `-D_FORTIFY_SOURCE` may find it if the write is by `strcpy` or similar. (c) No. Only the *use* is checked. (d) No, it checks memory, not time.

5. 200 × 50 = 10,000 bytes in a second, 36 MB in an hour. 1,600 MB / 36 MB = about 44 hours. A restart every night keeps it alive, with a margin of almost two. It is a reasonable bridge, if somebody writes the ticket for the leak. It fails if the traffic doubles, and a restart itself interrupts the service.

6. The sanitizer checks only what happens in these runs, so inputs that the tests lack are not covered. And it does not see everything: not overflow between the fields of a struct, not wrong results, and not whether the design is safe. A better sentence: "The tests cover these inputs, and in them there was no fault that AddressSanitizer can see."

7. `ls -l /proc/PID/fd` on Linux or `lsof -p PID` tells what number 5 is: a file, a pipe, or a connection. If it is a pipe, `lsof` can show who has the other end open. You are looking for somebody who should write and does not, or for a forgotten copy of the writing end. The backtrace says which part of the program wanted to read.

8. Ana sends to Lou, and Lou sends to Ana at the same moment. The first program locks Ana, the second Lou, and each then waits for the other. Rule: always lock the account with the smaller number first, whoever sends. Then a circle is impossible, since in every chain of waiting the numbers grow.

9. `sort_all`: $p = 0.5$, $1/(0.5 + 0.05) = 1.82$ times faster, for a week. `read_file`: $p = 0.3$, $1/(0.7 + 0.1) = 1.25$, for a day. For each day of work the second one is better, so do it first and then measure again. After it, `sort_all` has the share 0.5/0.8 = 63%. With ten stops, 5 of 10 can easily mean anything between about 20% and 80%. A profiler gives a thousand samples for free.

10. For example. Container: starts in a second, and everybody has the same files. Price: on a Mac there is a virtual machine below it, and the kernel is not that of the server. Virtual machine: also the kernel is the right one, and things such as drivers can be tested. Price: gigabytes, slower, more care. Shared server: closest to reality. Price: people disturb each other, and without the network nobody can test.

11. More probable is a fault in the program: undefined behavior, for example a write behind an array or a variable without a first value. Other options arrange the variables differently, and the damage lands elsewhere. Check with `-fsanitize=address,undefined` and all warnings. Faults of the compiler exist, but suspect one only when you have a small program without undefined behavior that shows it.

12. A size or a position is kept in 32 bits. $2^{32}$ bytes are 4 GB, so the number starts again at 0, and the program believes that it is done. Or a read fails, and the program treats the failure like the end of the file. `strace` separates them: does the last `read` return 0, -1 with a reason, or does the program stop asking although there is more? `-fsanitize=undefined` does not help here: it reports overflow of *signed* numbers, which would already happen at 2 GB. For unsigned ones, starting again at 0 is the defined behavior.

If you missed question 1, 2, or 3, reread Sections 3.1 and 3.2. For 4, 5, and 6, reread 3.3; for 7 and 8, 3.4; for 9, 3.5; and for 10, 3.6.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| segmentation fault | 記憶體區段錯誤 | system call | 系統呼叫 |
| page | 分頁 | file descriptor | 檔案描述子 |
| kernel | 核心 | lock | 鎖 |
| stack, frame | 堆疊、堆疊框 | deadlock | 死結 |
| heap | 堆積 | profiler, sampling | 效能分析器、取樣 |
| undefined behavior | 未定義行為 | flame graph | 火焰圖 |
| debugger | 除錯器 | hash table | 雜湊表 |
| breakpoint, watchpoint | 中斷點、監看點 | container, image | 容器、映像檔 |
| sanitizer | 檢測工具 (sanitizer) | virtual machine | 虛擬機器 |
| memory leak | 記憶體洩漏 | | |

## References

1. LLVM project, ["GDB to LLDB command map"](https://lldb.llvm.org/use/map.html), read on December 24, 2026.
2. Moritz Beller, Niels Spruit, Diomidis Spinellis, and Andy Zaidman, ["On the Dichotomy of Debugging Behavior Among Programmers"](https://www.spinellis.gr/pubs/conf/2018-ICSE-debugging-analysis/html/BSSZ18.pdf), *ICSE*, 2018.
3. Konstantin Serebryany, Derek Bruening, Alexander Potapenko, and Dmitry Vyukov, ["AddressSanitizer: A Fast Address Sanity Checker"](https://www.usenix.org/system/files/conference/atc12/atc12-final39.pdf), *USENIX ATC*, 2012.
4. Nicholas Nethercote and Julian Seward, ["Valgrind: A Framework for Heavyweight Dynamic Binary Instrumentation"](https://valgrind.org/docs/valgrind2007.pdf), *PLDI*, 2007.
5. The Chromium Projects, ["Memory safety"](https://www.chromium.org/Home/chromium-security/memory-safety/), read on December 24, 2026.
6. [Tutorial of `perf`](https://perfwiki.github.io/main/tutorial/), read on December 24, 2026.
7. Gang Ren and others, ["Google-Wide Profiling: A Continuous Profiling Infrastructure for Data Centers"](https://research.google.com/pubs/archive/36575.pdf), *IEEE Micro* 30(4), 2010, pp. 65–79.
8. Linux Foundation, ["A Brief Look at the Roots of Linux Containers"](https://www.linuxfoundation.org/blog/blog/a-brief-look-at-the-roots-of-linux-containers), read on December 24, 2026.
9. Open Container Initiative, ["About the Open Container Initiative"](https://opencontainers.org/about/overview/), read on December 24, 2026. It was launched on June 22, 2015.
