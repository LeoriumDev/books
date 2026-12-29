# Chapter 2. The shell and the system

On your first day in a team, nobody asks you to write a program. Somebody says: "Since last night, bookings fail. Can you have a look?" There is a server, a file with 200,000 lines, and a window that waits for you to type.

This chapter teaches what you need in that situation. It follows one problem from the first question to the repaired server, and explains each tool at the moment when it helps. It does not list every command. It shows how the parts fit together, so that you can look up the rest.

By the end of the chapter you should be able to:

- find your way through folders and files by typing;
- connect small programs to answer a question about a large file;
- explain "Permission denied" and "command not found", and repair the cause;
- stop a program, and read how it ended;
- write a short script that works on a Mac and on Linux, and stops when something goes wrong;
- log in to another machine, and know that it is the right one.

You need Chapter 1 and basic C. If you want to type along, unpack [lab-02.zip](https://leorium.com/software-engineering/downloads/lab-02.zip) and run `sh run.sh` once. It writes the file `server.log` that this chapter uses.

## 2.1 A window that waits

### The shell

Our community center was not the only one with a room problem. In this chapter, a city runs a booking service for 40 centers. The service is a program on a **server**, a computer that works for others and usually has no screen. The city and its service are invented, but every output on these pages is real.

You talk to such a machine through a **shell**: a program that reads a line, starts what you ask for, shows the result, and waits for the next line. The window around it is the **terminal**. The shell prints a **prompt** when it is ready, here `$`. You do not type the prompt.

```text
$ wc -l server.log
  200019 server.log
$ head -n 4 server.log
2027-04-14T00:00:00 center-15 GET /day 200 35ms
2027-04-14T00:00:00 center-24 GET /rooms 200 9ms
2027-04-14T00:00:00 center-03 POST /cancel 200 40ms
2027-04-14T00:00:01 center-21 GET /rooms 200 41ms

```

Most lines have the same form. First comes the *name of a program*, then *options*, which begin with `-` and change how it works, then *arguments*, which say what it works on. `head -n 4 server.log` starts the program `head`, asks for 4 lines, and names the file. `wc -l` counts lines. The log has 200,019 of them, so nobody will read it from top to bottom.

A **log** is a file into which a program writes what it does, one line for each event. In ours, a line has six parts: the time, the center, what the request wanted (two words), the answer as a number, and how long it took. `GET` requests only read. `POST` requests change something. The number 200 means that all went well, 404 "there is no such thing", and 500 "the server failed".

### Folders and paths

Files are in **folders**, also called directories, and folders are in other folders. The whole is a tree with one **root**, written `/`. (Section 2.3 has a user who is also called root. The two have nothing to do with each other.) A **path** says how to get to a file.

<figure>
<img src="../figures/fig2-1.svg" width="680" alt="A part of the tree of folders on the server. The root, written as a slash, contains home, srv, and usr. In srv is the folder bookings. It contains server.log, tidy.sh, and the folder data with one file per center. The path /srv/bookings/data/center-17.txt goes from the root down. From inside the folder bookings, the short path data/center-17.txt leads to the same file.">
<figcaption><b>Figure 2.1</b> The path <code>/srv/bookings/data/center-17.txt</code> starts at the root, so it means the same everywhere. The path <code>data/center-17.txt</code> starts where you are.</figcaption>
</figure>

The shell is always *in* one folder. A path that starts with `/` begins at the root. Any other path begins at your current folder. Three short names help: `.` is the current folder, `..` the one above it, and `~` your home folder. Five commands are enough to move and look:

| You type | It does |
|---|---|
| `pwd` | print the current folder |
| `cd data` | go into the folder `data`; `cd ..` goes up again |
| `ls -l` | list the files, with owner, size, and time |
| `less server.log` | show a file page by page; `/500` searches, `q` ends |
| `man wc` | show the manual of `wc`, also with `q` to end |

To handle files, `cp a b` copies, `mv a b` moves or renames, `mkdir d` makes a folder, and `rm a` deletes. There is no trash. A file that `rm` deleted is gone.

To change the text of a file, use any editor that you like. On a server, `nano plan.txt` opens a simple one inside the terminal. The last two lines of the screen show its keys: Ctrl-O saves, Ctrl-X ends.

Two keys save more time than any trick. **Tab** completes a name that you have begun. If nothing happens, press it again: the shell lists the names that fit, or no name does. **Ctrl-C** stops the program that is running.

### Check yourself

1. You are in `/srv/bookings/data`. Which file is `../server.log`?
2. What are the program, the options, and the arguments in `head -n 4 server.log`?

<details><summary>Answers</summary>

1. `/srv/bookings/server.log`: one folder up, and there the file.
2. The program is `head`. The option is `-n` with its value 4. The argument is `server.log`.

</details>

## 2.2 Small programs, connected

### Finding lines

Which requests failed? `grep` prints the lines of a file that contain a pattern, and `grep -c` only counts them:

```text
$ grep ' 500 ' server.log | head -n 3
2027-04-14T00:01:01 center-27 GET /rooms 500 31ms
2027-04-14T00:22:36 center-29 POST /book 500 30ms
2027-04-14T01:12:40 center-18 GET /rooms 500 32ms
$ grep -c ' 500 ' server.log
990

```

The sign `|` between two programs is a **pipe**. It connects the output of the left one to the input of the right one. Here it hands the lines to `head`, which shows the first three.

990 failures in one day. Are they spread over all centers? We need to pick out the second word of each failed line, and count. `awk` is a small language for exactly this. It reads line by line and cuts each into words: `$1` is the first, `$2` the second. A program in awk is a condition and an action in braces. This line asks the whole question (after a `|` at its end, it goes on in the next one):

```text
$ awk '$5 == 500 { print $2 }' server.log |
    sort | uniq -c | sort -rn | head -n 4
 924 center-17
   5 center-29
   5 center-22
   4 center-40

```

Center 17 has 924 failures. The next one has 5.

<figure>
<img src="../figures/fig2-2.svg" width="680" alt="Four programs connected by three pipes. awk reads 200,019 lines and writes the center of each failed request. sort brings equal names together. uniq -c counts neighbors that are equal. sort -rn puts the largest number first: 924 for center-17.">
<figcaption><b>Figure 2.2</b> The question as four small steps, with the first lines that each program writes. <code>uniq</code> only compares neighbors, so <code>sort</code> has to come first.</figcaption>
</figure>

Build such a line from left to right. Run the first program alone and look at its output, add the next, and look again. If something is wrong, you know in which step.

### How a pipe works

Every program starts with three open channels: **standard input** (number 0), **standard output** (1), and **standard error** (2) for messages about problems. In C, `scanf` reads from the first, `printf` writes to the second, and `fprintf(stderr, ...)` to the third. The program does not know what is at the other end. It may be the terminal, a file, or another program. The shell decides that before the program starts:

| You type | Meaning |
|---|---|
| <code>a &#124; b</code> | the output of `a` is the input of `b` |
| `a > file` | the output goes into a file; what was in it is lost |
| `a >> file` | the output is added to the end of a file |
| `a < file` | the input comes from a file |
| `a 2> file` | messages about problems go into a file |

Why a third channel? So that a message does not disappear into the next program or a file, where nobody sees it:

```text
$ ls nothing > out.txt
ls: nothing: No such file or directory
$ ls nothing > out.txt 2>&1
$ cat out.txt
ls: nothing: No such file or directory

```

In the first line, the message still reaches the screen, although the output goes to a file. The second line also sends channel 2 to wherever channel 1 goes, by `2>&1`.

<figure>
<img src="../figures/fig2-3.svg" width="680" alt="Where channel 1 and channel 2 of a program go. For ls nothing, both go to the screen. With &gt; out.txt, channel 1 goes to the file and channel 2 to the screen. With &gt; out.txt 2&gt;&amp;1, both go to the file.">
<figcaption><b>Figure 2.3</b> Three commands, two channels. The program <code>ls</code> does the same each time. Only the shell connects it differently.</figcaption>
</figure>

The programs of a pipe run *at the same time*. The system keeps a small buffer in memory between two of them. If it is full, the writer waits. If it is empty, the reader waits. So a pipe needs little memory, even for a file that is larger than the memory of the computer. (`sort` is an exception. It cannot print the first line before it has read the last.)

### Patterns

The pattern of `grep` can be more than a word. A **regular expression** describes a form. With `grep -E`:

| Pattern | Matches |
|---|---|
| `^` and `$` | the beginning and the end of the line |
| `.` | any one character |
| `[0-9]` | one digit; `[^0-9]` anything but a digit |
| `x+`, `x*`, `x{3}` | one or more, any number of, exactly three `x` |
| <code>(GET&#124;POST)</code> | one of the two |

So `^[0-9]+$` matches a line that consists only of digits, and `center-[0-9]{2} ` a center and the space after it. Put patterns between single quotes. Otherwise the shell changes some of the signs before `grep` sees them (Section 2.5).

Do not try to understand formats with nesting this way, such as JSON or HTML. For JSON, there is `jq`.

### Is the data clean?

We asked awk for the fifth word. Does every line have one?

```text
$ awk 'NF != 6' server.log | head -n 5
2027
202

2027-04-14T00:10:24 center-052027-04-14T00:10:24 center-23 GET /rooms 200 7ms

$ awk 'NF != 6' server.log | wc -l
     581

```

581 lines do not have six words. Some are cut off, probably because the program was stopped in the middle of a line. Some are empty. In one, two lines are glued together. Other lines end with an invisible sign, `\r`, which Windows writes at the end of a line. To a program, `35ms` and `35ms\r` are different words.

Data from real life is like this. Say what a good line looks like, keep the good ones, and *count what you throw away*. You will write `clean.sh` in the lab. It keeps 199,425 of 200,019 lines, and 989 failures instead of 990.

In our case, cleaning changes nothing: 924 failures of center 17 before, and 924 after. But we know that only now.

### What exactly fails, and since when?

```text
$ awk '$2 == "center-17" && $1 > "2027-04-14T02:14" { print $3, $5 }' clean.log |
    sort | uniq -c
3641 GET 200
   5 GET 404
   2 GET 500
 922 POST 500
$ awk '$2 == "center-17" && $5 == 500 { print $1; exit }' clean.log
2027-04-14T02:14:26

```

This is worth more than the 924. Since 2:14 at night, *every* one of the 922 attempts to write has failed for center 17. Reading works: of 3,648 requests, 2 failed. Before that time, there were 83 attempts to write, and none failed. (Seven got the answer 409, "the room is taken". That is the service doing its job.) All 39 other centers together have 65 failures in the whole day.

<figure>
<img src="../figures/fig2-4.svg" width="680" alt="The requests of center 17 before and after 2:14. Before, all 83 writes work. After, all 922 writes fail, and all but 2 of 3,648 reads work or give the normal answer that a room does not exist.">
<figcaption><b>Figure 2.4</b> The failures have a sharp border in time, and one between reading and writing. Such borders are the best hints that a log can give.</figcaption>
</figure>

We started with "bookings fail". We now have a question that can be answered: *what happened at 2:14 that keeps the service from writing the data of center 17, but not from reading it?*

### Check yourself

1. What goes wrong if you leave out the first `sort` in Figure 2.2?
2. You want the ten slowest requests. The time is the sixth word, like `35ms`. What do you try? (`sort -k 6 -n` sorts by the number at the beginning of the sixth word.)

<details><summary>Answers</summary>

1. `uniq -c` counts only equal lines that are neighbors. You would get many small counts for each center instead of one.
2. `sort -k 6 -rn clean.log | head -n 10`. The `r` puts the largest first.

</details>

## 2.3 Permission denied

### Who may do what

Linux and macOS are made for several users on one computer. Every file belongs to a **user**, its owner, and to a **group** of users. Every running program works in the name of a user too. When a program opens a file, the system compares the two.

The service runs as a user called `booking`. The data is in the folder `data`:

```text
$ ls -l data
total 12
-rw-r--r-- 1 booking booking 30 Apr 14 02:13 center-16.txt
-rw-r--r-- 1 root    root    30 Apr 14 02:14 center-17.txt
-rw-r--r-- 1 booking booking 30 Apr 14 02:13 center-18.txt

```

There it is. The file of center 17 belongs to `root` and was changed at 2:14. The others belong to `booking`. The letters at the beginning say what is allowed.

<figure>
<img src="../figures/fig2-5.svg" width="680" alt="How to read -rw-r--r-- 1 root root center-17.txt. The first sign says that it is a file, d would be a folder. Then three groups of three letters: the owner root may read and write, the group root may read, all others may read. The number for each group adds 4 for r, 2 for w, 1 for x: 6, 4, 4.">
<figcaption><b>Figure 2.5</b> Three sets of three letters: <code>r</code> for read, <code>w</code> for write, <code>x</code> for execute, which means to run it as a program. As a number, each set is a sum of 4, 2, and 1.</figcaption>
</figure>

The first set of three that fits decides. The owner uses the first set, everybody else in the group the second, and all others the last. `booking` is not `root`, so it is one of the others and may only read. This is exactly what the log showed:

```text
$ cat data/center-17.txt
1 2027-04-20 540 660 blue ana
$ echo "2 2027-04-21 540 600 red ben" >> data/center-17.txt
cannot create data/center-17.txt: Permission denied

```

For a *folder*, the letters mean something else, and this surprises many people. `r` lets you list the names, `x` lets you go through the folder to what is inside, and `w`, together with `x`, lets you add, rename, and *delete* files. So whether you may delete a file does not depend on the file. It depends on its folder.

### The user who may do everything

One user is not bound by these rules: the administrator, who is called **root**. On most systems you do not log in as root. If your account is allowed to, you put `sudo` in front of one command, and only this command runs as root.

At 2:14, a colleague had removed canceled bookings from the file of center 17, with `sudo` and this **script**, a file with lines for the shell:

```sh
#!/bin/sh
grep -v canceled "$1" > "$1.new"
mv "$1.new" "$1"
```

The first line says which program reads the script (Section 2.5). `"$1"` is its first argument, and `grep -v` prints the lines that do *not* match. The script looks harmless, and the data afterwards was right.

<figure>
<img src="../figures/fig2-6.svg" width="680" alt="What the script did when root ran it. Before: the name center-17.txt leads to a file that belongs to booking. Step 1: grep writes a new file, center-17.txt.new, which belongs to root because root made it. Step 2: mv gives the old name to the new file. The old file is gone, and the name now leads to a file of root.">
<figcaption><b>Figure 2.6</b> A new file belongs to the user who makes it. <code>mv</code> does not change that, so the old name now leads to a file of root.</figcaption>
</figure>

The repair is one line. `chown` (change owner) gives the file back. The lesson is a rule: *use `sudo` for the one command that needs it, and look afterwards at what it made.*

```text
$ sudo chown booking:booking data/center-17.txt
$ ls -l data/center-17.txt
-rw-r--r-- 1 booking booking 30 Apr 14 02:14 data/center-17.txt
(writing works again)

```

There is a tempting shortcut: `chmod 777`, which allows everything to everybody. It makes the message disappear, and it lets every program on the machine change the bookings. New files get their letters from the program that makes them, minus those in a setting called `umask`. With the usual value 022, the group and the others get no `w`, so a new text file has 644.

When you see "Permission denied", do not ask how to get rid of the message. Ask who should be allowed to do this.

### "Command not found"

A second message sends beginners in circles. You have made a program, it is in this folder, `ls` shows it, and still: `slot: command not found`.

When you type a name without `/`, the shell does not look in the current folder. It looks through a list of folders, in order, and takes the first program with this name. The list is in a variable called `PATH`, separated by colons, such as `/usr/local/bin:/usr/bin:/bin`. `command -v slot` prints which program would run.

Why not the current folder too? Suppose somebody puts a program called `ls` into a folder that you visit. Your next `ls` would run it, in your name. So you say `./slot`, which contains a `/` and needs no search.

`PATH` is an **environment variable**. Each program gets a list of them from the program that started it, as a copy. `NAME=value` sets a variable in the shell, and `export NAME` puts it on the list for programs that start later. Two things follow. A program cannot change the variables of the shell that started it. And a new window starts from the settings file of your shell, not from the variables of the old window. That is the usual reason why a program is found in one window and not in the other.

So this is the repair. Suppose your own programs are in the folder `bin` in your home folder. Put one line at the end of the settings file, which is `~/.zshrc` for `zsh`, the shell of a Mac, and `~/.bashrc` for `bash` on Ubuntu:

```sh
export PATH="$HOME/bin:$PATH"
```

`$HOME` is your home folder. The line puts your folder in front and keeps the old list behind it. If you forget `:$PATH`, the shell finds nearly nothing any more, not even `ls`. Open a new window, and check with `command -v`.

<figure>
<img src="../figures/fig2-7.svg" width="680" alt="The shell looks for slot in the folders of PATH, in order. Before: usr local bin, usr bin, and bin do not have it, so the answer is command not found. After the repair, the folder bin in the home folder comes first and has it. The search ends there.">
<figcaption><b>Figure 2.7</b> The shell takes the first program that it finds. This is also a trap: an old <code>slot</code> in a folder further left hides a new one further right.</figcaption>
</figure>

To get new programs, use the package manager of the system: `apt` on Ubuntu and Debian, Homebrew's `brew` on many Macs. It knows what a program needs, and it can remove it again. Be careful with instructions of the form `curl ... | sudo sh`. They run a text from the internet as root, before you have read it.

### Check yourself

1. A file shows `-rw-r-----  lin  staff`. Who may read it? What is its number for `chmod`?
2. You may not write to the file `plan.txt`, but you may write to its folder. Can you replace the file by another with the same name?

<details><summary>Answers</summary>

1. The user lin and the members of the group staff (and root). The number is 640.
2. Yes, normally. Deleting and renaming change the folder, not the file. This is just what `mv` did in Figure 2.6. (Some shared folders such as `/tmp` have an extra rule against it.)

</details>

## 2.4 Programs that run

### Processes

A program that is running is called a **process**. It has a number, the PID, a user, its own memory, and a current folder. `ps aux` lists all processes, and `ps aux | grep slot` those with `slot` in their line. (The `grep` finds itself too, since its own line contains the word.) `top` shows all of them and refreshes itself; `q` ends it.

How does the shell start one? On Linux and macOS, in two steps that look strange at first: `fork` makes a copy of the current process, and `exec` replaces the program in the copy. Between the two, the copy can still arrange things, and here the shell connects pipes and files. That is why no program needs to know about them. This is the core of a shell in C. (`waitpid` waits until the copy has ended and says how. The last lines turn this into one number, explained below.)

```c
int run(char **words) {
    pid_t child = fork();                       /* now there are two; the new one gets 0 */
    if (child == 0) {
        execvp(words[0], words);                /* the new process becomes the other program */
        _exit(errno == ENOENT ? 127 : 126);     /* only reached if that was not possible */
    }
    int how;
    waitpid(child, &how, 0);
    return WIFSIGNALED(how) ? 128 + WTERMSIG(how) : WEXITSTATUS(how);
}
```

<figure>
<img src="../figures/fig2-8.svg" width="680" alt="Time runs to the right. The shell calls fork, and a second process appears. The second process calls exec and becomes the program ls. The shell waits. When ls ends with exit code 0, the shell goes on and stores the code in the variable dollar question mark.">
<figcaption><b>Figure 2.8</b> The shell starts <code>ls</code> and waits for it. </figcaption>
</figure>

If a line ends with `&`, the shell does not wait, and the program runs in the **background**. If you forgot the `&`, press Ctrl-Z, which pauses the program, and type `bg` to let it go on there. `fg` brings it back to the front.

### How it ended

Each process leaves a number behind, the **exit code**: what `main` returns. 0 means success, and anything else says that something is different. Usually that is a problem, but not always: `grep` returns 1 if no line fits, and `diff` returns 1 if two files differ. The shell keeps the code of the last command in `$?`. The function above is in the program `mini` in the archive of the lab. It gives the same codes as a shell:

```text
$ ./mini true
exit code 0
$ ./mini sh -c 'exit 3'
exit code 3
$ ./mini ./note.txt
exit code 126
$ ./mini nosuchprogram
exit code 127
$ ./mini sh -c 'kill -9 $$'
exit code 137

```

| Code | Usual meaning |
|---|---|
| 0 | it worked |
| 1 to 125 | the program says that it failed; its manual explains the numbers |
| 126 | the file exists but may not be run |
| 127 | no such program |
| above 128 | ended by a signal (see below): the code minus 128 |

`a && b` runs `b` only if `a` ended with 0, and `a || b` only if it did not. Scripts, `make`, and the test systems of later chapters rest on this one number. A program that prints "error" and returns 0 lies to all of them.

### Signals

A **signal** is a short message from the system to a process. Ctrl-C sends the signal INT. `kill 4711` sends TERM to process 4711: "please end". The program may first finish what it is writing. `kill -9 4711` sends KILL. The process ends at once and cannot do anything about it, not even finish the line in the log. So try TERM first, wait a few seconds, and use KILL only if nothing happens. Now you know where cut lines come from.

### The port is taken, the disk is full

Two more problems of a first week.

**"Address already in use."** A service waits for requests at a **port**, a number between 1 and 65,535. Only one program at a time can wait at the same address and port. If yesterday's version is still running, today's cannot start. `lsof -nP -iTCP:8080 -sTCP:LISTEN` shows who has port 8080, and on Linux, `ss -ltnp` lists all ports with a waiting program. Both show only *your* programs fully. If another user started the program, you need `sudo`, and without it, `lsof` prints nothing at all. Do not read that as "the port is free".

**"No space left on device."** `df -h` shows how full each disk is, and `du -sh *` how large each thing in this folder is. Sometimes the two do not agree. In a small test, we let a program write 48 MB (counted in units of 1,048,576 bytes), and deleted the file while the program still had it open:

```text
df: 48 MB, du: 1 MB
after the program ends, df: 1 MB

```

`rm` removes the *name*. The data stays until the last program that uses the file has closed it. So deleting a huge log does not free the disk while the service still writes to it. Restarting the service does, or telling it to open a new log.

<figure>
<img src="../figures/fig2-9.svg" width="680" alt="Three moments. First: the name app.log leads to 48 MB of data, and a program has the file open. du counts 48, df counts 48. After rm: the name is gone, but the program still holds the data. du counts 0, df still 48. After the program has ended: the data is free, both count 0.">
<figcaption><b>Figure 2.9</b> <code>du</code> adds up the files that have a name. <code>df</code> asks how much of the disk is used. When they disagree, look for a deleted file that a program still has open. (The output above says 1 where the figure says 0, because both programs round up.)</figcaption>
</figure>

### Check yourself

1. A script ends with code 143. What happened?
2. Why should you not end a database with `kill -9` as the first try?

<details><summary>Answers</summary>

1. 143 − 128 = 15, the signal TERM. Somebody or something asked the process to end.
2. KILL gives it no chance to finish and to bring its files into order. Good databases survive this, but they need time for the repair at the next start, and other programs that write files may not survive it.

</details>

## 2.5 Scripts, and why they break elsewhere

The first line of a script, `#!/bin/sh`, says which program should read it. After `chmod +x report.sh` you can start it with `./report.sh`. If you have typed three commands for the second time, write a script: it is a note about how to do it that can also do it.

### Quotes

The shell changes a line before the program sees it. It replaces `$f` by the value of the variable, cuts the result into words at the spaces, and replaces `*.txt` by the names of all files that fit. The small program `words` prints what arrives. You find it in the archive of the lab. Compile it with `cc -o words words.c`, and type `sh` first to start the shell that runs your scripts. (The `zsh` of a Mac does not cut the value of a variable at spaces, so the first line works there and fails later in a script.)

```text
$ f="room plan.txt"; ./words rm $f
1: [rm]
2: [room]
3: [plan.txt]
$ f="room plan.txt"; ./words rm "$f"
1: [rm]
2: [room plan.txt]
$ touch a.txt b.txt; ./words rm *.txt
1: [rm]
2: [a.txt]
3: [b.txt]
$ ./words rm '*.txt'
1: [rm]
2: [*.txt]

```

<figure>
<img src="../figures/fig2-10.svg" width="680" alt="The shell changes a line before the program sees it. With f set to room plan.txt, the line rm $f becomes three words, rm, room, and plan.txt, so two wrong files are deleted. With quotes, rm &quot;$f&quot; becomes two words, rm and room plan.txt.">
<figcaption><b>Figure 2.10</b> One space in a file name, and <code>rm</code> gets other names. If files with these names exist, they are gone.</figcaption>
</figure>

The rules are short. Between double quotes, variables are replaced, but the result stays one word. Between single quotes, nothing changes at all. So write `"$f"`, always, and patterns for `grep` and `awk` between single quotes.

### Stop at the first problem

A shell goes on after a failure. Suppose a script goes to the folder `old` by `cd`, and then deletes everything there by `rm -rf *`. If the folder does not exist, `cd` fails, the script goes on, and `rm` deletes whatever is in the folder where you are. The script of 2:14 has the same weakness: with a wrong file name, `grep` fails, and `mv` puts an empty file in place. Begin a script with `set -eu`:

- `-e` ends the script when a command fails (with some exceptions: not in an `if`, and not in `a || b`);
- `-u` ends it when you use a variable that has no value, such as `$foldr` instead of `$folder`.

In 2015, users of the game platform Steam on Linux lost their files. Its updater had two lines like these. We print them with `echo`, so that they only show what they would delete:

``` { .sh .no-copy }
root="$(cd "${0%/*}" && echo "$PWD")"
echo rm -rf "$root/"*
```

The first should find the folder of the script itself. `$( )` runs a command and gives its output. If the script was started in an unusual way, `cd` failed, and the output was empty. Then the second line, without the `echo`, meant `rm -rf /*`: delete everything [4]. The variable was in quotes, and `-u` would not have helped either, because it *had* a value, an empty one. But `-e` would have stopped the script at the first line. As a second safety net, write `"${root:?}"`, which stops if the value is empty.

<figure>
<img src="../figures/fig2-11.svg" width="680" alt="The same script, started in two ways. As sh /opt/game/update.sh, the part before the last slash is /opt/game, cd works, root is /opt/game, and the last line deletes /opt/game/*. As sh update.sh, there is no slash, cd to update.sh fails, root is empty, and the last line deletes /*.">
<figcaption><b>Figure 2.11</b> The same script, started in two ways (the folder is our example). <code>${0%/*}</code> is the name of the script without its last slash and what follows. Without a slash, nothing is cut off, and the rest goes wrong step by step.</figcaption>
</figure>

`-e` has holes, too. After `set -eu`, both of these lines fail in the middle, and the script goes on:

```sh
echo "$(cd nowhere && pwd)/x"
grep -v canceled nofile | sort
```

In the first, only the exit code of `echo` counts. In the second, only that of `sort`, the last program of the pipe. In `bash`, `set -o pipefail` repairs the second. Do not count on it in `sh`: the `sh` of Ubuntu 24.04 does not know it. And `-e` sometimes stops too early. If "no line found" is a normal case, write `grep ... || true`.

### What studies say

A tool called ShellCheck reads scripts and warns about missing quotes and many other traps, without running them. It is free, and the solutions of this lab give no warning. How good is it? In 2026, Lazarek and others collected 116 documented faults in 61 scripts, the one from Steam among them. ShellCheck reported 42 of them, or 36%. Their own tool, which follows what a script does to the files, reported 115 [4].

**Evidence: weak.** The authors chose the faults and built the better tool. The faults come from web forums and public projects, from commands that simply fail to famous disasters, so nobody knows how well they stand for yours. And 18 of the 42 come from a single script. The result does say what no warning means: not much.

An earlier study of over a million public scripts found the most common trouble in the areas of this section, among them quotes, options of commands, permissions, and handling of failures [5]. **Evidence: weak.** This is our label for what we could read, which was only its summary.

**When should you stop using the shell?** Google's public guide for shell scripts sets a border: a script of more than 100 lines, or one with complicated decisions, should be written again in another language [6]. **Evidence: opinion.** The number 100 is a rule of one company, not a measurement. The reason behind it is good: the shell has no types, few tools for tests, and it goes on after mistakes.

### Mac and Linux

Both systems come from the same family, but many small programs were written twice. A script that somebody wrote on a Mac meets the other version on the server:

```text
$ sed -i 's/8080/8081/' c.txt
(no message, it worked)
$ sed -i '' 's/8081/8082/' c.txt
sed: can't read s/8081/8082/: No such file or directory

```

`sed 's/a/b/'` replaces a by b in each line, and `-i` changes the file itself. On a Mac, `-i` always wants the ending for a safety copy, and an empty word, `''`, means none. On Linux, the ending is optional and must be glued to `-i`. So neither of these forms works on both.

<figure>
<img src="../figures/fig2-12.svg" width="680" alt="How two versions of sed read the words -i, s/a/b/, and f. The version on a Mac takes s/a/b/ as the ending for the safety copy, and f as the command. The version on Linux takes s/a/b/ as the command and f as the file. With an extra empty word after -i, the Mac is right, and Linux takes the empty word as the command and s/a/b/ as a file.">
<figcaption><b>Figure 2.12</b> The same words, understood in two ways. The question marks show where a word lands in a place that was not meant for it. The message on the screen names that word, not the real problem.</figcaption>
</figure>

One form does work on both: glue an ending to `-i` and delete the copy afterwards, `sed -i.bak 's/a/b/' f && rm f.bak`. Every `sed -i` writes a new file behind the scenes, so look at Figure 2.6 again before you use it with `sudo`.

| Task | Mac | Linux (Ubuntu) | Works on both |
|---|---|---|---|
| change a file | `sed -i '' 's/a/b/' f` | `sed -i 's/a/b/' f` | `sed -i.bak 's/a/b/' f && rm f.bak` |
| a date from a text | `date -j -f ...` | `date -d ...` | a small C or Python program |
| `Plan.txt` and `plan.txt` | usually the same file | two files | use only small letters |
| `/bin/sh` | behaves like an old `bash` | is `dash`, which knows less | write only what `sh` promises, test on both |
| who has a port | `lsof` | `ss`, often also `lsof` | |
| the shell in a new window | `zsh` | `bash` | begin scripts with `#!/bin/sh` |

What is promised for all such systems stands in a standard called **POSIX** [3]. (`sed -i` is not in it at all.) It is on the web, and its page on a program is a better guide for scripts than the manual on your own computer.

### Check yourself

1. In a folder are the files `a.txt` and `b.txt`. What does `grep x *.txt` search, and what does `grep x '*.txt'` do?
2. Repair: `for f in $(ls); do rm $f.bak; done`.

<details><summary>Answers</summary>

1. The first gets the words `x`, `a.txt`, `b.txt` and searches both files. The second looks for one file with the name `*.txt` and finds none.
2. `for f in *; do rm -- "$f.bak"; done`. The shell makes the list itself, so spaces do no harm, and `--` protects against names that begin with `-`. Without `ls`, there is also one program less.

</details>

## 2.6 Another machine

### The same shell, far away

`ssh ana@server.example` logs in to another computer and starts a shell there. What you type runs *there*, although the window looks the same. `ssh server uptime` runs only one command. `scp file server:folder/` copies a file, and `rsync -av folder/ server:folder/` a whole folder, but only what has changed.

Before 1995, people used programs that sent everything, passwords included, as readable text through the network. Tatu Ylönen wrote SSH to replace them. In March 1996, thousands of sites in at least 50 countries used it [7]. Its two ideas are the same today.

<figure>
<img src="../figures/fig2-13.svg" width="680" alt="Your computer and the server. First question: is this the right machine? The server proves that it has the private key that belongs to the public key in your file known_hosts. Second question: is this the right person? You prove that you have the private key that belongs to the public key in the server's file authorized_keys. No secret key travels over the network.">
<figcaption><b>Figure 2.13</b> Two proofs before the first command. Each side has a pair of keys. The public one may be known to everybody. Only the owner of the private one can make the proof that fits it.</figcaption>
</figure>

**Is it the right machine?** At the first contact, `ssh` shows a **fingerprint**, a short form of the server's public key, and asks whether you trust it. Most people type `yes` without looking. The right answer is to compare it with the one that the administrator gave you by another way. Later, `ssh` compares by itself. If it warns that the key has changed, the server may have been installed again, or somebody stands in between. Find out which. If the new key is right, remove the old one with `ssh-keygen -R server.example`, and compare fingerprints as at the first contact. Do not switch the check off.

**Is it the right person?** A password can be guessed or read over your shoulder. With keys, you make a pair by `ssh-keygen -t ed25519`, and the public half goes into the file `authorized_keys` on the server. The private half never leaves your computer. Protect it with a passphrase, and never send it to anybody or put it into a project.

### The wrong window

On January 31, 2017, engineers at GitLab, a company that stores the projects of many others, fought with a database that was too slow. They had two servers with similar names: `db1`, which did the work, and `db2`, a copy that was behind. Late in the evening, one engineer wanted to empty the data folder on the copy, to start it fresh. The command ran on `db1`. The engineer noticed it after a second or two and stopped it. About 300 GB were gone [8].

Then came the second half of the story. The daily backup files did not exist. The program that made them had failed for some time, because it had the wrong version. Its warnings went out by e-mail, and the receiver rejected them. The daily copy of the disk was there, but almost 24 hours old. What helped was a copy that an engineer had made for a test, six hours before, by luck on this day. The code of the customers was not touched, since it was stored elsewhere. But what the database had learned in those six hours was lost. The company estimated the loss: at least 5,000 projects, about as many comments, and some 700 accounts of new users. It told the public what had happened, step by step.

<figure>
<img src="../figures/fig2-14.svg" width="680" alt="January 31, 2017, in UTC. At 17:20 an engineer makes a copy of the disk by hand. At about 23:30 the database on db1 is deleted. Everything written to the database in the 6 hours and 10 minutes between is lost. The other ways to get data back: the daily backup file was missing, the regular disk copy was almost 24 hours old, and db2 was behind and had been emptied.">
<figcaption><b>Figure 2.14</b> Three ways to get the data back existed on paper. The one that helped was a copy that an engineer had made at 17:20 for a different purpose (all times in UTC).</figcaption>
</figure>

The report lists what they changed. One point is small and typical for this chapter: the prompt of each server now shows more clearly on which machine you are. Before a command that deletes, type `hostname` and `pwd`, and read the answers.

### Six commands of Git

Nearly every team keeps its code in **Git**, a program that remembers all versions of a project. Chapter 10 explains how it works. For the first week, six commands are enough:

| You type | It does |
|---|---|
| `git clone ADDRESS` | get a copy of a project with its whole history |
| `git status` | what have I changed? Type it often. |
| `git add FILE` | choose a change for the next version |
| `git commit -m "Say why"` | save the chosen changes as a new version, on this computer only |
| `git pull` and `git push` | get the versions of the others, and send yours. In most teams, you send them to a copy of your own first, and somebody reads them (Chapter 13). |

<figure>
<img src="../figures/fig2-15.svg" width="680" alt="Where a change is. git add moves it from the files in your folder to the list for the next version. git commit saves it in the history on your computer. git push sends it to the history on the server, and git pull brings the versions of others to your computer and into your files. git diff compares your files with the list, git diff --staged compares the list with the last version.">
<figcaption><b>Figure 2.15</b> The four places where a change can be. Only the last arrow to the right shows your work to others. A change that is only in the first box exists once.</figcaption>
</figure>

Before each `commit`, read `git diff --staged`, which shows exactly what you are about to save. This one habit catches forgotten test lines and passwords. And if Git says something that you do not understand, stop and ask. Nearly everything that was committed can be brought back, but changes that were never committed can be lost.

### Check yourself

1. `ssh` warns: "REMOTE HOST IDENTIFICATION HAS CHANGED!" Give one harmless and one dangerous reason. What do you do?
2. Which of these may be public: `id_ed25519`, `id_ed25519.pub`, `known_hosts`?

<details><summary>Answers</summary>

1. Harmless: the server was installed again and has a new key. Dangerous: another machine answers in its place and wants your commands or password. Ask the administrator for the new fingerprint, by phone or in person, and compare.
2. Only `id_ed25519.pub` is made for others. `id_ed25519` is the private key. `known_hosts` has no secrets, but it shows which machines you use, so do not publish it either.

</details>

## 2.7 Fifty years of small programs

### Where this comes from

In a note from October 1964, Doug McIlroy wrote that programs should be connected like a garden hose: screw in another piece when you need one [1]. Pipes came into the system Unix in 1972. Dennis Ritchie tells that the idea, drawn on a blackboard, had first interested his group, and that nothing followed for some time. When pipes worked, many programs had to be changed. Until then, nobody had thought that `sort` might read from anything but a file [2].

The idea behind it is still a good one for your own programs: do one job, read text, write text, keep messages apart from results, and return an honest exit code. Then others can connect your program in ways that you never thought of.

It has a price, and you have paid it in this chapter. Text has no fixed form, so each program must take it apart again, and one invisible `\r` is enough to break it. A program with a graphical window shows what is possible. The shell shows nothing until you know what to type.

### What teams do today

The shell did not disappear when servers moved into the data centers of large providers. It moved. Today, scripts build programs, start tests, and prepare new machines. Other things changed. In 2012, Martin Fowler warned of the *snowflake server*, which was changed by hand so often that nobody could build a second one like it. His advice: describe the machine in files, and let a program make it. One year later, Kief Morris went a step further. A server is never changed after its start. If something is wrong, you change the description and replace the server [9]. Today there are many tools for this, and others that collect the logs of many machines in one place.

**Evidence: opinion.** Both texts argue from experience and give no numbers. The price is real: for one small server, the description is more work than the repair.

There is also a rule in it for a night like ours. If you repair a server by hand, because it has to work again *now*, write down what you did, and bring it into the description on the next day.

<figure>
<img src="../figures/fig2-16.svg" width="680" alt="Three servers after a year. Repaired by hand: server 1 has port 8080 and owner booking, server 2 has port 8081 and owner booking, server 3 has port 8080 and owner root. Made from one description that says port 8080 and owner booking: all three are equal.">
<figcaption><b>Figure 2.16</b> An invented example. After two repairs by hand, no two servers are the same, and nobody knows whether that is on purpose. With one description, a difference is a fault that a program can find.</figcaption>
</figure>

### What a machine may do here

Coding agents work through the same shell as you. They are good at the first draft of a pipe or an awk program, at explaining a line full of signs, and at rewriting a Mac script for Linux. You can check the result on a small file whose answer you know.

Three things stay with you. First, *what the numbers mean*: a machine counts 924 failures quickly, but whether a `404` counts as a failure is a question about the service. Second, commands that cannot be taken back: `rm`, `>` over a file that exists, and everything with `sudo`. Read them before they run, word by word. Third, keys and passwords. Do not paste them into a conversation, and give an agent an account that can reach only what the task needs. The rules of Section 2.3 protect you from a program's mistakes just as they do from a person's.

### For looking up

| Task | Command |
|---|---|
| where is a file? | `find . -name '*.log'` |
| which file contains a word? | `grep -rn word .` |
| what is new at the end of a log? | `tail -n 20 f`, and `tail -f f` to keep watching |
| compare two files | `diff -u old new` |
| replace, cut, and join words | `sed`, `cut`, `tr`, `paste` |
| read JSON | `jq '.rooms[0].name' f.json` |
| do something for each line | `while read -r line; do ...; done < f` |
| pack a folder | `tar -czf a.tgz folder`, and `tar -xzf a.tgz` |
| get a web page | `curl -L address` |
| how long does it take? | `time command` |
| find an old command again | Ctrl-R, then type a part of it |

A few names that you will hear: `vim` and `nano` are editors inside the terminal (to leave `vim`, type Esc, then `:q!`). `tmux` keeps your shell alive when the connection breaks. `systemd` starts and watches the services on most Linux servers.

## Summary

- A **shell** reads a line, changes it (variables, words, `*`), starts the program, and waits.
- Small programs connected by **pipes** answer questions about large files. Build the line step by step, and look at each step.
- Look for *borders*: since when, for whom, for which kind of request. Say what a clean line is, and count what you throw away.
- A file has an owner, a group, and nine letters. A program works in the name of a user. A new file belongs to the user who makes it, which matters with `sudo`.
- `PATH` is the list of folders in which the shell looks for programs. Environment variables are copied to new processes, never back.
- An **exit code** of 0 means success. 126, 127, and codes above 128 have fixed meanings.
- In scripts: quotes around every variable, `set -eu`, a check before each `rm`, and a test on the other system.
- SSH answers two questions: is it the right machine, and is it the right person? Know which machine you are on.

## Lab 2. Since last night, bookings fail

You solve the problem of this chapter yourself, and then repair a script that works on only one system. The lab takes about 90 minutes. Download [lab-02.zip](https://leorium.com/software-engineering/downloads/lab-02.zip). You need a C compiler and a shell. Part 6 needs an SSH server program, which a Mac has. Without one, the test skips this part.

`sh run.sh` writes `server.log` and runs the tests. 4 of 34 checks pass before you start, or 3 of 31 without Part 6.

1. **Clean the log** (15 minutes). `clean.sh` reads a log from standard input and writes only the whole lines, without `\r`. The test uses a second log too, so a list of bad line numbers will not help.
2. **Find the center** (15 minutes). `blame.sh` reads a clean log and prints one line: the center with the most answers 500, how many, and the time of its first one. In the second log, it is another center.
3. **Predict permissions** (10 minutes). Six questions in `predict.txt`. Think of the folder in the last one.
4. **How did it end?** (15 minutes). `how.sh` runs any command and says how it ended.
5. **Repair a script** (25 minutes). `report.sh` works on the Mac of its author. Make it work on both systems, with spaces in names, with a wrong folder, with a missing log, and on a full disk. If something goes wrong, the report of yesterday must stay. The folder `fake` has two small programs called `sed`, one that behaves like the version on Linux and one like the version on a Mac. The test puts one of them first in `PATH`. Can you explain why this works?
6. **Log in to a second machine** (10 minutes). `sh ssh/server.sh start` starts an SSH server on your own computer, which nobody else can reach. It does not touch your own keys. Get its public key with `ssh-keyscan -p 22827 -t ed25519 127.0.0.1`, compare the fingerprint (`ssh-keygen -lf FILE` prints it) with the one from the administrator in `ssh/fingerprint.txt`, and only then put the key into `ssh/known_hosts`. Complete `ssh/config`. At the end, `sh ssh/server.sh stop`.

<details><summary>Hints</summary>

- Part 1: `tr -d '\r'` first, then one `grep -E` with a pattern from `^` to `$`.
- Part 2: awk can keep numbers by name: `n[$2]++` counts, and a block `END { ... }` runs after the last line.
- Part 4: every command replaces `$?`. Save it at once: `code=$?`.
- Part 1: a few lines have six words and are cut off all the same.
- Part 5: write to a new file in the same folder, and rename it at the very end.
- Part 6: `man ssh_config` explains `Port` and `IdentityFile`.

</details>

## Quiz 2

Work on paper. Plan 60 minutes.

1. You are in `/home/lin/book`. Write the shortest path to `/home/lin/notes/a.txt` that begins with neither `/` nor `~`.
2. Write one line that prints how many different centers appear in `clean.log`.
3. What is in `out.txt`, and what is on the screen, after `ls a.txt nothing > out.txt`, if `a.txt` exists and `nothing` does not?
4. A folder has the letters `drwxr-x---  lin  staff`. What may a member of staff do in it? What may others do?
5. What are the exit codes of `true && false`, of `false || true`, and of `false | true` in `sh`?
6. Write a regular expression for a time from `00:00` to `23:59`, with nothing before or after it.
7. A program is found when you type its name in the terminal, but not when the system starts the same script at night. Explain why, and give two repairs.
8. **Find the faults.** At least four things can go wrong here: `#!/bin/sh`, then `cd $1`, then `tar -czf backup.tgz *`, then `scp backup.tgz server:`, then `rm -rf *`. Name them, and write a better version.
9. **Calculate.** `sort` on 200,019 lines takes 0.1 seconds, and the awk step that keeps 1 line in 200 takes 0.2 seconds. Somebody changes the order: first sort the whole log, then select. Which order is better, and by about how much? Under which condition does the order not matter?
10. **Judge.** "ShellCheck finds only 36% of the faults, so it is not worth it." Give two arguments against this conclusion and one for being careful. What number would you need for a decision?
11. **Design.** The service must read the bookings, a backup program must only read them, and a night script must rewrite them. Nobody else may see them. Choose users, a group, and permissions for the folder and the files. What happens to your design when the night script writes a new file and renames it?
12. **Decide.** After the night of Chapter 2, three proposals are on the table: (a) forbid `sudo` on the server, (b) a check in the service at the start that it can write all its files, (c) an alarm when more than 5% of the writes of one center fail within ten minutes. The log has 83 writes of center 17 in the first 2 hours and 14 minutes, and 922 in the rest of the day. Which would have helped, when, and at what price? Choose an order.

<details><summary>Answers</summary>

1. `../notes/a.txt`.

2. `awk '{ print $2 }' clean.log | sort -u | wc -l`. `sort -u` prints equal lines once. `sort | uniq` is as good.

3. `out.txt` contains `a.txt`. The message about `nothing` is on the screen, because it goes to standard error.

4. A member may list the names and use files inside, as far as the files allow it, but may not add, rename, or delete any. Others can do nothing with what is inside, not even with a file that everybody may read, because they cannot go through the folder.

5. 1, 0, and 0. A pipe has the code of its last program.

6. `^([01][0-9]|2[0-3]):[0-5][0-9]$`.

7. The system starts the script with other environment variables than your window, usually with a short `PATH`. The settings files of your shell are not read. Repairs: write the whole path of the program in the script, or set `PATH` at the top of the script. To find the difference, let the script write the output of `env` into a file.

8. `$1` without quotes breaks at spaces, and without an argument, `cd` goes to the home folder. If `cd` fails, everything happens in the wrong folder. If `tar` or `scp` fails, for example because the disk is full, `rm` still deletes the only copy. The backup itself is in the folder and is deleted too, which may be intended or not. `*` leaves out hidden files, whose names begin with a dot. Better: `set -eu`; check that there is one argument and that it is a folder; write the archive to another place with a date in its name; copy it; compare it, for example by `cksum` on both sides; and let a person or a second script delete, later.

9. Select first: 0.2 seconds, and the sort of about 1,000 lines costs almost nothing. The other order: about 0.1 for the sort plus 0.2 for the selection, so 1.5 times as long. With 100 times as many lines, sorting grows a little faster than the number of lines, and it needs memory or disk for everything. The order matters little if nearly all lines are kept.

10. Against the conclusion: it costs almost nothing, so 42 faults found for free are a gain; and the faults in the study were collected by hand, 18 of the 42 finds even come from one script, so the share for your own scripts may be quite different. For care: "no warning" is easily read as "correct", and then the tool makes people less careful. You need the number of real faults in *your* scripts that it finds, and how many of its warnings are useless, because each of them costs time.

11. For example: the service and the night script run as the user `booking`, and the backup as `backup`, which is a member of the group `booking`. The folder gets 750 and the files get 640, so the group can read, and others get nothing. If the night script runs as `booking`, new files belong to the right user. Two things need care: a new file gets its letters from the program that writes it and from `umask`, usually 644, so the script must set 640 before it renames. And it must not run as root. If it needs its own user, both must be able to write to the folder, and then each can delete the files of the other.

12. (a) prevents this case only, and it takes away the way to repair others. People will find a way around it. (b) would have helped only at the next start of the service, not during the night. It is cheap, a few lines. (c) would have helped within minutes: every write failed from the first one on. At about 1 write in 85 seconds, ten minutes hold about 7, so one single failure is already 14%, and the rule should also ask for at least 3 failures or so. Its price is the work to build it and false alarms at night. A good order is (c), because it finds all causes of failed writes, also those that nobody has thought of; then (b); and instead of (a), a script for the frequent task that keeps the owner.

If you missed question 1, reread Section 2.1. For 2, 3, 6, and 9, reread 2.2; for 4, 7, and 11, 2.3; for 5, 2.4; for 8 and 10, 2.5; and for 12, Figure 2.4 and Section 2.3.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| shell, terminal, prompt | 殼層、終端機、提示字元 | process | 行程 |
| option, argument | 選項、引數 | exit code | 結束代碼 |
| log | 日誌 | signal | 訊號 |
| path, folder (directory) | 路徑、資料夾(目錄) | port | 連接埠 |
| pipe | 管線 | script | 指令稿 |
| standard input, output, error | 標準輸入、輸出、錯誤 | public, private key | 公鑰、私鑰 |
| regular expression | 正規表示式 | fingerprint | 指紋 |
| permission, owner, group | 權限、擁有者、群組 | environment variable | 環境變數 |
| administrator (root) | 系統管理員 | background | 背景 |

## References

1. M. Douglas McIlroy, internal note, Bell Laboratories, October 11, 1964. One page of it is [reproduced by Dennis Ritchie](https://www.nokia.com/bell-labs/about/dennis-m-ritchie/mdmpipe.html).
2. Dennis M. Ritchie, ["The Evolution of the Unix Time-sharing System"](https://www.read.seas.harvard.edu/~kohler/class/aosref/ritchie84evolution.pdf), *AT&T Bell Laboratories Technical Journal* 63(6), 1984, pp. 1577–1593. The section "Pipes". Worth reading in full.
3. The Open Group, *POSIX.1-2024*, [Shell and Utilities](https://pubs.opengroup.org/onlinepubs/9799919799/). What a script may rely on.
4. Lukas Lazarek, Evangelos Lamprou, and others, ["Ahead-of-Time Analysis of Shell Program Effects"](https://atlas.cs.brown.edu/pdf/sash:sosp:2026.pdf), *SOSP 2026*. Our source for the fault in Steam's script and for the numbers on ShellCheck.
5. Zheyang Li, ["An Empirical Study on Bash Language Usage in Github"](http://hdl.handle.net/10012/17036), thesis, University of Waterloo, 2021. We read only the summary.
6. Google, [*Shell Style Guide*](https://google.github.io/styleguide/shellguide.html), section "When to use Shell", read on December 24, 2026.
7. Tatu Ylönen, ["SSH: Secure Login Connections over the Internet"](https://www.usenix.org/legacy/publications/library/proceedings/sec96/ylonen.html), *Sixth USENIX Security Symposium*, 1996, pp. 37–42.
8. GitLab, ["Postmortem of database outage of January 31"](https://about.gitlab.com/blog/postmortem-of-database-outage-of-january-31/), February 10, 2017. Worth reading in full.
9. Martin Fowler, ["Snowflake Server"](https://martinfowler.com/bliki/SnowflakeServer.html), July 10, 2012, and Kief Morris, ["Immutable Server"](https://martinfowler.com/bliki/ImmutableServer.html), June 13, 2013.
