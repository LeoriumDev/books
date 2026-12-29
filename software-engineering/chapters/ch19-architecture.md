# Chapter 19. Architecture

July 2, 2027, the second day on which the groups book by phone. A volunteer has built a page in one evening. When somebody presses "Book", the page starts our program `slot`, as Ana does at her desk, and shows what it prints. Now Lou stands before the blue room with a phone that says "booked: number 212". In the list, number 212 belongs to Sam.

`slot` has no new fault. All its tests pass. The page has none either. What is wrong is the way in which the parts were put together: a program that was made for one person at a desk is now started by thirty people at once.

This chapter is about decisions of that kind. Which programs are there, who owns the data, who may call whom, and what happens at the same time? Such decisions are few, they are made early, and they are hard to take back. At the end, `slot` has a sister called `slotd`, a server.

By the end you should be able to:

- explain how two programs that are both right can lose a booking together;
- describe what a server does with bytes, with several clients, and with one that says nothing;
- split a program into a core that decides and a shell that acts, and say what it brings;
- write down which module may know which, and let a script guard it;
- say what it costs to cut a program into several, with numbers, and judge reports about it;
- build a page that people can use who do not see it, or have no mouse.

You need modules (Chapter 6), scenarios and decision records (Chapter 17), and the network only from the outside: that a browser on one computer can talk to a program on another.

## 19.1 Two right programs, one wrong result

### The race

To add a booking, `slot` does three things. It reads the file, it adds a line in its own memory, and it writes everything into a new file, which replaces the old one. What happens if two of them run at the same time?

<figure>
<img src="../figures/fig19-1.svg" width="680" alt="Time goes to the right. Lou's slot reads 211 bookings, adds number 212 for Lou, and writes 212 bookings. Sam's slot reads 211 bookings a little later, before Lou's is written, adds number 212 for Sam, and writes last. The file ends with 212 for Sam.">
<figcaption><b>Figure 19.1</b> Both programs read the same 211 bookings. Both give the number 212. The second one writes a file in which Lou's booking has never existed.</figcaption>
</figure>

You have met this in Section 7.6, where we left it alone, because only Ana used the program. Now three people press at the same moment, each for another room, forty times:

```text
$ sh race.sh ./slot-0.9.1
pressed: 120, confirmed: 74, an error instead: 46, lost although confirmed: 35

```

Of 74 confirmed bookings, 35 are not there. In four runs, it was between 33 and 39, so nearly half. (With people it is rarer, because they do not press in the same hundredth of a second.) Since version 0.9.1, `slot` waits for the drive, and so there is more time in which another one can come between.

46 times, somebody got an error. This is a second race beside the one in the figure. Both programs write to the same new file, `bookings.new`. The second one empties it while the first one is still busy. Then the first one gives it the final name and says "booked", with the bookings of the other one in it. The second one does not find its new file any more, and reports an error, although its booking is usually there. It can be worse. If the names have different lengths, the two write over each other, and in some rounds nobody could read the file any more.

Chapter 17 has the scenario: what is confirmed must never disappear. We made each single run of `slot` safe against a power cut, and lost bookings on a side that nobody had looked at.

### What architecture is

There are many definitions of software **architecture**. Ours is short: *the decisions about the parts of a system and their connections that are hard to change later.* That a function has 40 lines is not architecture. You can change it this afternoon. That every request starts a program of its own, and that the file belongs to nobody, is architecture. The page, the program, and the habits of thirty groups are built on it.

"Hard to change" depends on what you have prepared. If only one module knows the file format, then the format is no longer architecture. So a good part of the work in this chapter is to make decisions smaller.

People have come to the same place from very different sides. Until about the year 2000, architecture often meant thick documents that somebody wrote before the first line of code. Agile teams did the opposite and hoped that it would grow by itself. Today, many teams do something in between: few decisions, written down in one page each (Section 17.6), and the rest open for as long as possible.

### The big picture

Before we decide, we draw. Section 18.6 showed the **C4 model**: first the system and its surroundings, then the programs inside.

<figure>
<img src="../figures/fig19-2.svg" width="680" alt="Groups with phones ask slotd over HTTP to show days and to book. Ana uses slot at her desk to look at bookings. slotd reads and writes the file bookings.txt, slot reads it. slotd and slot and the file are inside the system.">
<figcaption><b>Figure 19.2</b> The whole system from outside, and the programs in it, after our decision. Each arrow says what is asked. Only one arrow changes the bookings.</figcaption>
</figure>

### Four ways out

Many people want to change the same data. There are only a few basic answers, and you will find them again in every system:

| way | idea | price here |
|---|---|---|
| lock | who changes the file locks it, the others wait | each request starts a program, the page must understand its output |
| database | another program or library, made for this, keeps order | a new part to learn, build, and update |
| one owner | only one program ever changes the data | it must always run |
| repair | let it happen, find it, and call the people | two groups before one door |

The first one is a real answer. About twenty lines more in `slot`, and the race would be gone. The second one is what most teams do today. **SQLite** is a library that keeps a whole database in one file. Its authors say plainly what it is for: any number of readers, but only one writer at any moment, and the others "queue up" [1]. For a few thousand bookings a year this is far more than enough. A larger database, such as PostgreSQL, is a server of its own.

We take the third one, because we need a server for the pages anyway. This is the decision, in the form of Chapter 17:

```text
# 2. One program owns the bookings

Status: accepted on July 5, 2027 (Mina, Noor, Tomas)

## Context

Since July 1, a page starts the program slot for each request. If two of them run at the
same moment, a confirmed booking can disappear: 35 of 74 in an experiment. This breaks the
first promise of the center. Up to 48 people may press at once (decision 1).

## Decision

One program, slotd, runs all the time. It alone changes the bookings, one after the other,
and answers the browsers itself. A lock keeps a second program out.
Not chosen: a lock around each start of slot. It is right, and 20 lines long, but the pages
would still have to read what slot prints for people. Not chosen: a database in one file,
such as SQLite. It would also be right. We would change the file format, the build, and the
server at the same time, and can still do it later behind the module file.

## Consequences

- good: two people can no longer overwrite each other, and the rules do not know about it.
- bad: if slotd stops, nobody can book. It is one more thing that can stop.
- bad: while slotd runs, slot on Ana's desk can only show bookings, not change them.
- look again if one computer is not enough, or a second program must change bookings.

```

Look at the last part. The new design has a disadvantage: there is one more thing that can stop, and without it nobody can book. Chapter 27 pays this bill.

### Check yourself

1. In Figure 19.1, Lou's booking disappears. Could the *file* also be damaged, so that it cannot be read any more? Remember how `slot` writes since Chapter 7.
2. Somebody proposes: "Before it writes, `slot` reads the file once more and checks that nothing has changed." Does this repair the race?
3. Which of these are architecture for `slotd`: (a) the color of the button, (b) that booking numbers appear in mails to the groups, (c) that bookings are kept as text, one in each line?

<details><summary>Answers</summary>

1. Yes. With one program, the trick with the new name is safe: a reader sees the whole old or the whole new file. But here two programs write to the same `bookings.new`. If one of them gives it the final name while the other one is still writing, then the other one writes into `bookings.txt` itself. We tried it with three groups whose names have different lengths. In 21 of 300 rounds, `slot` could not read the file afterwards: "line 5: this is not a booking". (On another day, it took about 1,400 rounds until it happened once. Such a fault can hide for a long time.) A trick is safe only under its conditions, and nobody had written down "one program at a time".
2. No. It makes the dangerous time shorter, from reading to writing down to checking to writing. Between check and write, the other one can still write. The check and the change must be *one* step for all others. A lock or a single owner gives you this.
3. (a) No. (b) Yes: as soon as groups have these numbers in their mails, you cannot change them easily. (c) It depends. If only the module `file` knows it, you can change it in a day. If three scripts read the file, it is architecture, whether you wanted it or not.

</details>

## 19.2 What a server does

### A request is bytes

A **server** is a program that runs all the time and waits for questions. A **client** asks. Here the client is a browser. When Lou presses the button, the browser opens a **connection** to the server, sends text, and gets text back. The rules for this text are called **HTTP**:

```text
POST /book HTTP/1.1
Host: rooms.example.org
Content-Length: 53

room=blue&day=2027-07-09&from=19:00&to=20:30&name=Lou
```

The first line says what is wanted. `GET` means "show me", and `POST` means "change something". Behind it stands the **path**, here `/book`. Then follow lines with details, an empty line, and what Lou has typed into the form. (We made it a little simpler: a real browser sends the colon as `%3A`, and then there are 57 bytes.) `Content-Length` is the number of bytes after the empty line. The rules demand that a `GET` changes nothing that matters [2]. This is no question of style. A browser may repeat a `GET`, or load a page in advance. If a link such as `/cancel?number=7` canceled a booking, a program that follows links would empty the calendar.

You may expect that the server calls `read` and gets this text. It does not always. The network delivers a stream of bytes, and cuts it where it likes:

<figure>
<img src="../figures/fig19-3.svg" width="680" alt="The request in one piece, and the same request in three pieces. After the first piece, the empty line is missing. After the second, 32 of 53 bytes are missing. After the third it is complete.">
<figcaption><b>Figure 19.3</b> The same request can arrive in one piece, or in three. After each piece, the server must ask: is this complete? The answer is in the text itself: the empty line, and the length.</figcaption>
</figure>

This is one of the most frequent mistakes in network programs, and a nasty one. On your own computer, the text nearly always comes in one piece, and all tests pass. So we have one function that gets everything that has arrived so far, and says "more", "good", or the number of an error:

```c
/* The first n bytes of a request have arrived. Is it complete?
   Promises: HTTP_MORE if bytes are missing. HTTP_GOOD, and r is filled. Or the number of the error for the browser, like 400. */
int http_read(const char *bytes, size_t n, struct request *r);
```

It never touches the network. So a test can cut the request at every position, which would be very hard to do with a real connection.

### Thirty clients and one that says nothing

The simplest server handles one client after the other: accept, read, answer, close. It has an ugly weakness. Somebody opens a connection and sends nothing, perhaps because their phone has just lost the network. The server waits in `read`, and thirty others wait behind it.

There are two usual ways out. Either each client gets a **thread**, an activity of its own inside the program. Then thirty threads want to change the bookings at the same time, and we have our race again, now in memory. Or one loop asks the system: "which of these 30 connections has something for me?" The function for it is called `poll`:

<figure>
<img src="../figures/fig19-4.svg" width="680" alt="A table of four clients. Lou: 98 bytes so far, not complete. Client 2: nothing for 9 seconds. Mei: complete, is answered now. Sam: complete, is answered next. One loop looks at all of them.">
<figcaption><b>Figure 19.4</b> One loop for all. The server keeps for each client what has arrived so far. Only complete requests are answered, one after the other. The silent client costs one of 60 places in a table, and after ten seconds it is dropped.</figcaption>
</figure>

```c
int main(int argc, char **argv) {
    int port = argc == 2 ? atoi(argv[1]) : 0, listener;
    if (port < 1 || port > 65535) { fprintf(stderr, "slotd PORT\n"); return 1; }
    if (!file_lock()) { fprintf(stderr, "another program is changing the bookings\n"); return 1; }
    if (!file_open()) { fprintf(stderr, "%s\nNothing is changed.\n", file_problem()); return 1; }
    if ((listener = listen_at(port)) < 0) { perror("slotd"); return 1; }
    signal(SIGPIPE, SIG_IGN);           /* a browser that goes away must not end the server */
    for (int i = 0; i < CLIENTS; i++) client[i].fd = -1;
    fprintf(stderr, "slotd: http://127.0.0.1:%d/\n", port);
    for (;;) {
        struct pollfd p[CLIENTS + 1] = {{.fd = listener, .events = POLLIN}};
        for (int i = 0; i < CLIENTS; i++) p[i + 1] = (struct pollfd){.fd = client[i].fd, .events = POLLIN};    /* poll skips a fd of -1 */
        poll(p, CLIENTS + 1, 1000);
        for (int i = 0; i < CLIENTS; i++) {
            if (client[i].fd >= 0 && p[i + 1].revents) hear(&client[i]);
            else if (client[i].fd >= 0 && time(NULL) - client[i].since > PATIENCE) leave(&client[i]);
        }
        if (p[0].revents) new_client(listener);
    }
}
```

We take the loop. Requests are now handled one after the other, and the race cannot happen. Nobody has to think of it any more: not in `book`, not in the next command. That is what a good architecture does. It makes a whole class of mistakes impossible, and does not ask everybody to be careful.

The price is in Chapter 17: each booking waits 21 ms for the drive, and the others wait, too. With 48 at once, the last one waits a second. For `slotd` this is enough, and we have written down when it no longer is.

One more door must be closed. Ana still has `slot` on her desk, and it changes the same file. So both take a lock before they change anything:

```c
bool file_lock(void) {
    int fd = open(LOCK, O_RDWR | O_CREAT, 0644);        /* stays open: the system gives the lock back when the program ends */
    return fd >= 0 && flock(fd, LOCK_EX | LOCK_NB) == 0;
}
```

If `slotd` is running, `slot cancel 7` now says "another program is changing the bookings". `slot list` only reads, and still works. Notice how little is left of the first way in our table: a lock that is taken once, when the server starts, instead of a lock for each request.

### Check yourself

1. What would happen if the server took each piece of Figure 19.3 as a whole request?
2. `Content-Length` says 53, but the client sends 10 bytes and keeps the connection open. What does `slotd` do?
3. With threads, one could put a lock around the store. What is still better about the loop, and what is worse?

<details><summary>Answers</summary>

1. The first piece has no empty line, so it would be refused as nonsense, or, worse, be read as a booking with missing fields. It would happen only sometimes, and mostly on slow phones.
2. `http_read` says "more". The connection stays in the table, and after ten seconds it is closed. All others are answered in the meantime.
3. Better: nobody can forget the lock, and nobody can hold two locks in a different order and wait forever (Section 3.4). Worse: only one processor core works, and a single slow answer holds up everybody. If a page needed two seconds of computing, the loop would be the wrong choice.

</details>

## 19.3 A core that decides, a shell that acts

### Where should the rules live?

We could have written `slotd` as one file. A request comes in, then follow the `sscanf`, the checks, the search for a free room, the `fprintf`, and the `write` to the network. Many programs look like this, and they work. But how do you test the rule "no bookings for yesterday"? You start the server, wait until it is ready, connect, send bytes, read bytes, and set the clock of the computer.

So we split it differently. One part *decides*, the other one *acts*:

<figure>
<img src="../figures/fig19-5.svg" width="680" alt="The shell, slotd.c, has browser, clock, and drive. It gives the core a request, the day of today, and the core gives back an answer and whether something changed.">
<figcaption><b>Figure 19.5</b> The core gets everything that it needs as input, also the day. It gives back what should be answered, and whether something must be kept. The shell has the clock, the connections, and the drive, and decides nothing.</figcaption>
</figure>

The **core** has no connections, no files, and no clock. Its most important function has everything it needs in its parameters:

```c
struct answer {
    int status;                         /* 200 if it worked, else 400 and more */
    bool changed;                       /* the store has changed: keep it before you send this answer */
    char page[60000];
};

/* Expects: a request that http_read has filled, and the day of today, like 2027-07-05. Promises: a is filled. */
void web_answer(const struct request *r, const char *today, struct answer *a);
```

`today` is a parameter. This looks unimportant and is the best line of the chapter. A function that asks the clock can only be tested today. A function that *gets* the day can be tested on December 31. You know this trick from Section 7.6. Here it becomes a rule for the whole program.

The **shell** is all that remains. It is short, and it has nearly no `if`:

```c
/* A request is complete, or it is wrong. Decide, keep, and only then answer. */
static void serve(int fd, int status, const struct request *r) {
    static struct answer a; static char out[sizeof a.page + 500]; char day[11];
    today(day);
    if (status != HTTP_GOOD) web_say(&a, status, "This request cannot be understood");
    else web_answer(r, day, &a);
    if (a.changed && !file_save()) {
        perror("cannot keep the bookings");
        web_say(&a, 500, "Something went wrong. Please look at the day before you try again");
        if (!file_open()) { fprintf(stderr, "%s\n", file_problem()); exit(1); }        /* memory and drive must say the same */
    }
    size_t n = http_write(out, sizeof out, a.status, a.page), sent = 0;
    while (sent < n) { ssize_t k = write(fd, out + sent, n - sent); if (k <= 0) break; sent += (size_t)k; }
    fprintf(stderr, "%d %s %s\n", a.status, r->method, r->path);
}
```

Read the order. First decide, then keep, and only then answer. If keeping fails, two things are wrong at once: the user must not hear "booked", and the memory of the server now has a booking that the drive does not have. So the shell reads the file again. Between any two requests, memory and drive must say the same. That is an invariant, as in Chapter 5, only for the whole program.

### Old idea, many names

In 2005, Alistair Cockburn described the pattern **ports and adapters**, also called hexagonal architecture. The program should work in the same way whether a user, another program, or a test drives it, and without its database [3]. In 2012, Gary Bernhardt gave a talk with a shorter name for a stricter form: *functional core, imperative shell* [4]. The core only calculates, with values in and values out. Our core is not quite as strict, because the store remembers the bookings between two questions. But it touches nothing outside its own memory, and that is what matters for tests.

What does it bring? The proof is in the tests:

<figure>
<img src="../figures/fig19-6.svg" width="680" alt="73 checks of the core: 0.24 seconds. 8 checks of the whole server: 3.7 seconds.">
<figcaption><b>Figure 19.6</b> 73 checks of the core need no server and are done in a quarter of a second. 8 checks of the whole server need almost four seconds, most of it waiting, and find other faults.</figcaption>
</figure>

```c
static void test_book(void) {
    store_clear();
    CHECK(post("room=blue&day=2027-07-06&from=19%3A00&to=20:30&name=Lou") == 200 && a.changed && strstr(a.page, "number 1"));
    CHECK(post("room=blue&day=2027-07-06&from=20:00&to=21:00&name=Sam") == 409 && !a.changed && strstr(a.page, "Free: 20:30 to 21:30"));
    CHECK(post("room=blue&day=2027-07-04&from=19:00&to=20:30&name=Lou") == 400 && !a.changed);     /* yesterday */
    CHECK(ask("GET /?day=2027-07-06 HTTP/1.1\r\n\r\n") == 200 && !a.changed && strstr(a.page, "19:00 to 20:30<td>Lou"));
}
```

We still need the eight checks for the whole. They start the real server, connect a client that says nothing, let twenty people press at once for two free hours, and end the server the hard way with `kill -9`. No test of the core can find a mistake there. The rule from Chapter 7 returns: many small tests for the decisions, a few large ones for the connections.

**Evidence: opinion.** We know of no controlled study that compares programs with and without such a core. The reasons are good, and you can check them yourself with a stopwatch.

### When it does not fit

Some programs hardly decide anything. A script that copies files from one place to another *is* a shell. If you give it a core, you get two files where one was enough. Others cannot have all input at the beginning. "Look up the group, and if it owes money, look up the last three bills" asks, decides, and asks again. Then the core gives back the next question instead of an answer, or it gets a function for asking. Both work, and both make the path harder to follow (Section 18.1).

### Check yourself

1. A function `is_open(void)` looks at the clock and says whether the center is open. Change its declaration so that it belongs to the core.
2. In `serve`, somebody moves the `write` before `file_save`, so that people wait 21 ms less. What can go wrong, and which test from Chapter 17 or here would find it?
3. Should the lines for the log (`fprintf(stderr, …)`) be in the core?

<details><summary>Answers</summary>

1. For example `bool is_open(const char *day, int minute)`. The shell asks the clock and passes both.
2. If the drive is full or the power fails, the user has read "Booked", and the booking is lost. Our tests of the server would *not* find it: with `kill -9`, the data is nearly always written before. You need a test in which `file_save` fails. Chapter 27 builds one.
3. No, printing is an action. The core may give back what should be written. The shell writes it.

</details>

## 19.4 Who may know whom

### Arrows have a direction

The two programs, `slot` and `slotd`, have eight modules together. When one includes the header of another, it knows it, and a change there can reach it. We draw an arrow from the one who knows to the one who is known:

<figure>
<img src="../figures/fig19-7.svg" width="680" alt="The modules and their arrows. when knows nobody. store knows when. gap knows store, when. http knows nobody. web knows gap, http, store, when. file knows store. slot knows file, gap, store, when. slotd knows file, http, web.">
<figcaption><b>Figure 19.7</b> All allowed arrows between the modules. They point only downward. The modules inside the frame are the core. No arrow leads out of it.</figcaption>
</figure>

Two properties make this picture good. There is no circle. If `store` also knew `web`, then nobody could understand, test, or replace one of them alone. And no arrow leads from the core to the shell. The rules for bookings do not know that there are browsers. When something else than a browser comes one day, they stay as they are.

In a drawing, this is easy. In the code, one line is enough to destroy it. Somebody needs the day of today deep in `store.c`, writes `time(NULL)`, and is done in a minute. Nobody decided that. After three years of such minutes, the drawing on the wall shows a program that does not exist.

### A script as guard

So the arrows are in a file, next to the code:

```text
# Who may include whom. ./arrows.sh compares this with the files. What is not here is forbidden.
when:
store: when
gap: store when
http:
web: gap http store when
file: store
slot: file gap store when
slotd: file http web
# These decide and do nothing else: no files, no sockets, no clock, no printing.
core: when store gap http web

```

And `make test` runs a script that compares each `#include` with it. It also looks into the compiled core with `nm`, which prints the names of all functions that it wants from outside (Section 6.2). If `fopen` or `time` is among them, the build fails:

```text
$ sh arrows.sh
store.c includes web.h: this arrow is forbidden
store.c uses time: the core must not do this

```

This is the same idea as with formatters and tests: what a machine can check, no review has to discuss. The script has 22 lines. It is not perfect. It does not see a call through a function pointer or a function that somebody has declared by hand, and its list of forbidden functions can never be complete. It would also not notice if somebody changed `arrows.txt` as well. But then the change stands in the review as a line of its own, "store: when web", and somebody will ask.

Large companies try the same. Shopify's main program is one of the largest in the language Ruby. In 2019 the company described why they did not cut it into many small programs. They kept one, and gave it borders inside: each component should have a public interface and own its data. A tool called Wedge followed all calls during the tests and listed those that crossed a border without permission. It was a plan, and not a finished state: at that time they had not reached it for the whole program, and the tool gave advice and stopped nobody [5]. This form has the name **modular monolith**. A **monolith** is a system that is built and started as one piece. The word sounds like an insult, and is not one.

### Check yourself

1. In Figure 19.7, which modules must you look at if the declaration of `first_gap` in `gap.h` changes?
2. The core must send mails to the groups in the future. How can it do that without an arrow to the network?
3. Somebody gets the message "store.c includes web.h: this arrow is forbidden", adds `web` to the line of `store` in `arrows.txt`, and all is green. What have they done, and who should notice?

<details><summary>Answers</summary>

1. `gap` itself, `web`, and `slot`. Their arrows lead to `gap`.
2. As with `changed`: it gives back that a mail is to be sent, to whom, and with which text. The shell sends it. Or the shell signs up as a listener (Section 18.1).
3. They have built a circle: `web` knows `store`, and `store` knows `web`. The reviewer should notice, since the file is part of the change. A better script finds circles by itself. You write it in the lab.

</details>

## 19.5 One program or many

### What a question costs

Each arrow in Figure 19.7 is a function call inside one program. We could also make a program of its own from each module and let them talk over the network. This is a **distributed system**, and it was the great fashion of the 2010s. Before we judge it, we measure. The same tiny question, "is this number even?", in four ways, on one laptop:

```text
a function in the same program               0.9 ns
another program, connection open         26000.0 ns
another program, new connection          66000.0 ns
a program that must be started         4133000.0 ns

```

<figure>
<img src="../figures/fig19-8.svg" width="680" alt="Cost of a question on a scale by powers of ten. A function 0.9 nanoseconds, an open connection 26 microseconds, a new connection 66 microseconds, starting a program 4.1 milliseconds.">
<figcaption><b>Figure 19.8</b> The shortest of 300 times for each way. Each step of the scale is ten times as long as the one before. Between two computers it takes longer still.</figcaption>
</figure>

A call inside the program costs about a nanosecond. The same question to another program on the same computer costs 26,000 times as much, even with an open connection. (On another day, when many other programs were running, the same computer needed about 50 microseconds for both kinds of connection, and 1.3 milliseconds for starting a program. So trust the large steps here, and not the difference between the two connections.) That need not be bad. 26 microseconds are little for one question. But if a page asks 1,000 small questions, it is 26 ms instead of a microsecond. So a border between programs must have few large questions, while a border between modules may have many small ones. If you cut a program along the borders of its modules without thinking about this, it gets slow.

The first line of this chapter's story is in the table, too. The page started a program for each request. That is how the web began: the interface for it, **CGI**, has been in use since 1993 [6]. It costs milliseconds, and for thirty people it would have been fast enough. It failed because of the data, not because of the speed.

### More pieces can break

Speed is only half of the bill. A function call always comes back, or the whole program is dead. A question over the network can also get lost, come too late, or be answered while the answer gets lost. Each question needs a time limit and an idea of what to do when nobody answers.

And the pieces add up. Assume that each of five programs works 99.9% of the time, independently of the others, and that a booking needs all five:

<figure>
<img src="../figures/fig19-9.svg" width="680" alt="One program with 99.9 percent. Below, five programs in a row with 99.9 percent each, together 99.5 percent, 3.6 hours in a month.">
<figcaption><b>Figure 19.9</b> One program at 99.9% fails for 43 minutes in a month. If a booking needs five such programs, it fails for 3.6 hours.</figcaption>
</figure>

0.999⁵ = 0.995. Out of 720 hours, 3.6 are lost instead of 0.72. This is a worst case. A clever design lets some parts fail without the whole: if the mail program is down, one can still book. But somebody has to build that.

### Microservices, and the way back

So why does anybody do it? In March 2014, James Lewis and Martin Fowler described a style that they had seen at several companies: **microservices**. One application consists of many small services. Each runs as a program of its own, is built around one part of the business, and can be released without the others [7]. The last point is the real reason. If 2,000 programmers work on one program, each release waits for somebody. With services, a team changes its part on Tuesday and asks nobody.

The style spread quickly, also to teams with ten people. Then came reports from those who had turned back:

- **Segment** sends customer data to more than 140 different destinations. At first, one queue served all of them. When one destination was slow, everything behind it had to wait, so each got a service of its own. In 2018 the company described how a small team spent its time keeping them alive, and moved all of them into one program. The tests, which had taken up to an hour, then ran in milliseconds. (This came mostly from recording the answers of the destinations, and not from the move itself.) They also name the price: if one destination crashes the program, all of them stand still [8].
- **Prime Video** had a tool that looks for faults in running streams. It was made of many small parts in the cloud, and reached its limit at 5% of the expected load. In 2023 the team reported that it had moved all parts into one program and cut the cost of running it by 90% [9].

What do these reports prove? Less than it seems. **Evidence: weak.** Each company tells its own story, after a success, and nobody had a second team that did it in the other way. And Prime Video changed one tool, not the whole company. What they do show is that cutting has a price that can be larger than the gain, and that one can go back.

Fowler himself wrote in 2015: almost all successful cases that he had heard of had begun as a monolith that became too big, and almost all systems that began with services ended in serious trouble [10]. That is also only experience. But it fits our numbers. At the beginning, you do not know yet where the good borders are. Moving a border between modules takes an afternoon. Moving one between running programs, with data on both sides, takes the whole next chapter.

### The shape of the team

In 1968, Melvin Conway observed: organizations that design systems are bound to produce designs that copy their own communication structure [11]. One of his examples: five people were given the task of writing a compiler for COBOL, and three others one for ALGOL. The first compiler worked in five phases, the second one in three. The sentence is known as **Conway's law**.

<figure>
<img src="../figures/fig19-10.svg" width="680" alt="On the left, two groups of people. Inside each group, everybody talks to everybody. One line connects the groups. On the right, two groups of modules with the same connections.">
<figcaption><b>Figure 19.10</b> Who talks to whom on the left, who calls whom on the right. Where people rarely talk, a narrow and well described interface appears. Where they sit together, everything knows everything.</figcaption>
</figure>

There is a test of it. Alan MacCormack, Carliss Baldwin, and John Rusnak compared five pairs of products. In each pair, both do the same, for example two word processors. One was written by a company at one place, the other one by volunteers all over the world. In all five pairs, the product of the loosely connected people was much more modular. In their pairs, a change in one part could reach between two and six times fewer other parts [12]. **Evidence: medium.** Five pairs are few, and companies and volunteers differ in more than the way they talk.

You can use the law in both directions. If you want a border in the program, let different people own the two sides. And if two teams must meet every day, there is probably a border in the wrong place.

### When to cut

For most programs, begin with one, with good borders inside. Cut out a piece if you can name one of these reasons, with a number:

- different people must release it at different times, and really wait for each other today;
- it needs something else than the rest: a hundred times the computing power, another language, special hardware;
- it must fail alone, or it handles something so dangerous that it should have few rights (Chapter 29).

For the community center, none of these is true. `slotd` stays one program.

### Check yourself

1. A page shows 60 bookings and asks a service for the full name of each group, one question each, on a new connection. How long does that take with the numbers above? How would you change the interface?
2. Five services at 99.9% each. How good must each one be, so that all five together reach 99.9%?
3. A team of six wants microservices "because we want to scale". Which two questions do you ask?

<details><summary>Answers</summary>

1. 60 × 66 µs = 4 ms on one computer, and more over a real network. Ask once: "names for these 60 groups".
2. x⁵ = 0.999, so x = 0.9998. Each may fail for about 9 minutes in a month instead of 43.
3. For example: which part needs how much more power, measured how? A monolith can also run on several computers. And: who waits for whom at a release today? With six people, probably nobody.

</details>

## 19.6 A page for everybody

### Who uses it

Our requirement says "thirty groups book by phone". Among them are people who do not see well, who have a shaking hand, or who stand in the sun with a cheap phone. Some hear the page: a **screen reader** is a program that reads it aloud. Some only use the keyboard.

That it works for them is called **accessibility**. In many countries, it is the law for public places and for many companies. It belongs in this chapter for a practical reason: it depends on the structure of the page, and structure is cheap at the beginning and expensive later. Three things cover a large part.

**Structure.** A screen reader does not see that a gray word stands next to a field. The HTML must say it:

```html
<label>Group (one word) <input name="name" required></label>
```

Now the word and the field belong together. The reader says "Group, one word, edit text, required". On a phone, one can also tap on the word. In the same way, use a real `<button>` and real headings `<h1>` and `<h2>`. A colored `<div>` that reacts to clicks looks like a button, but the keyboard cannot reach it, and nobody hears that it is one.

**Contrast.** Light gray on white looks elegant on the designer's screen. The standard **WCAG** of the W3C has a number for it. The brightness of both colors, from 0 to 1, goes into this formula, with the brighter one above:

$$\text{contrast} = \frac{L_1 + 0.05}{L_2 + 0.05}$$

White has *L* = 1. The gray `#777777` has 0.1845, so the contrast is 1.05 / 0.2345 = 4.48. Normal text needs at least 4.5 [13]:

<figure>
<img src="../figures/fig19-11.svg" width="680" alt="Three grays on white: 222222 has a contrast of 15.9, 777777 has 4.48, 999999 has 2.85. The limit is 4.5.">
<figcaption><b>Figure 19.11</b> Three grays on white. The middle one misses the limit by a hair, the right one by far. Our pages use the left one. Hold the picture into the sun.</figcaption>
</figure>

**Keyboard.** Put the mouse away and book a room with the tabulator key, the space bar, and Enter. Can you reach everything? Do you see where you are? Is the order sensible? This test takes one minute.

### How the web does it

The group WebAIM checks the first pages of one million websites by program each year. In 2026, 95.9% of them had at least one fault against the standard that a program can find. 83.9% had text with too little contrast, and on 51% a field had no label [14]. **Evidence: strong.** This holds for the faults that a machine can see. A program cannot say whether a page is understandable, so the true numbers are higher.

These are two of the three most common faults. (The third is a picture without a text that describes it.) They cost nothing to avoid if you think of them on the first day. Our page has 79 lines of C behind it, and passes all three tests above. It is not beautiful. But it works with a screen reader, without a mouse, and without JavaScript, on a phone that is ten years old.

### Check yourself

1. A form marks wrong fields with a red border only. Who does not notice, and what do you add?
2. The gray `#999999` has the brightness 0.319. Calculate the contrast on white. Is it enough?

<details><summary>Answers</summary>

1. People who see no red, or hear the page. Add words next to the field: "The time must look like 19:00".
2. 1.05 / 0.369 = 2.85. No, by far.

</details>

### What a machine may do here

An agent writes a server like `slotd` in minutes, and it will probably work at the first try. The large decisions are in it, but nobody has made them. Is there one thread for each client? Where does the clock come in? Who owns the file? You get what is most common in the programs that it has learned from, for example a framework, a database, and three services for thirty groups.

So decide these things yourself, before the first line, and give them to the agent as rules: decision records, `arrows.txt`, and the script. A script that says "store.c uses time: the core must not do this" is a better guard for an agent than a paragraph of good advice, since the agent reads the message, and repairs it.

Agents are useful for the comparison. "Write down three designs for this scenario, with the price of each" takes a minute, and you may see one that you have missed. But the numbers in it are guesses until you measure. And ask it for the reasons *against* its favorite. Do not let it choose: it does not have to live with the result.

### Limits

`slotd` can now be used by everybody who reaches it, and that is not safe yet. Nobody logs in, and whoever types "Lou" is Lou. So it listens only on the address 127.0.0.1, which means: only for programs on the same computer. In Chapter 30, it gets a login. Until then, only the center's own network can reach it, through another program in front of it.

It also handles HTTP only as far as our forms need it. For a real service, one puts a well-known web server in front, which knows all the strange cases and also encrypts the connection. And our core has a weakness that you should know: the store keeps its bookings in variables of the module. There can be only one store in the program. For `slotd`, that is enough. In the lab, you do it better. And the table for the clients has 60 places. Whoever opens 60 silent connections locks everybody else out for ten seconds, and can do it again. The web server in front must prevent this, too.

## Summary

- Architecture is the set of decisions about parts and connections that are hard to change. Good ones make whole classes of mistakes impossible.
- Two right programs can lose data together. Data needs an owner, or a lock around reading, changing, and writing.
- A request arrives in pieces. Ask after each piece whether it is complete, and never wait for one client alone.
- Put decisions into a core without clock, files, and network, and actions into a thin shell. Then most tests are quick and simple.
- Write down the allowed arrows, and let a script check them.
- A call to another program costs more than ten thousand times as much as one inside, and it can get lost. Begin with one program with good borders. Cut only for a reason with a number.
- Labels, contrast, and the keyboard belong in the first version of a page.

## Lab 19. One knot, three parts

The server of a tool shed works, but its rules, connections, and clock are in one knot. You take it apart. It takes about 120 minutes. Download [lab-19.zip](https://leorium.com/software-engineering/downloads/lab-19.zip) and run `sh run.sh`. 0 of 14 checks pass before you start.

1. **`core.c`** (40 minutes): the rules, with the day as a parameter. Each word of the answers stays as in `old.c`.
2. **`wire.c`** (35 minutes): from bytes to lines, in whatever pieces they arrive. The old server gets this wrong.
3. **`arrows.sh` and `arrows.txt`** (45 minutes): a guard for the arrows that also finds circles.

<details><summary>Hints</summary>

- Before you change anything, play with the old server for two minutes and write down all its different answers.
- In `old.c`, the *order* of the questions is a rule. Who has the tent and is late, and asks for the tent: what do they hear?
- For the wire, draw three cases on paper: no end yet, one end, two ends. Then a line that never ends.
- For circles: `tsort` gets pairs such as `web store` and complains if there is no order.

</details>

## Quiz 19

1. Three programs run at the same time. Each reads the number 10 from a file, adds 1, and writes it back. Which numbers can stand there at the end?
2. Which of these decisions are hard to change after a year? (a) the names of local variables, (b) that groups are identified by their name, (c) the paths of the pages, such as `/book`, (d) the order of the functions in `web.c`.
3. Why must a `GET` change nothing? Give an example of somebody who sends it without wanting anything.
4. A request has `Content-Length: 20`. So far, the head with its empty line and 12 bytes have arrived. What does `http_read` answer? And if 25 bytes have arrived?
5. Core or shell? (a) which text the mail for a moved booking has, (b) sending it, (c) deciding that a mail is sent 24 hours before the booking, (d) asking what time it is.
6. `file_save` fails. Why does `serve` read the file again, and does not simply cancel the booking in memory?
7. Module `a` includes `b` and `c`, `b` includes `c`, `c` includes `d`. Draw it. `d` now needs a function of `b`. Name two ways to do that without a circle.
8. A booking needs `web`, `store`, and `mail`, three services, each at 99.5%. How good is the whole? How good is it if a mail may also be sent an hour later?
9. A page asks 200 small questions. What do they cost as function calls, and what with an open connection to another program on the same computer, with the numbers of this chapter?
10. "Prime Video saved 90% with a monolith, so we should merge our 12 services." What would you want to know first?
11. **For an agent.** You want to have a new page that shows the free hours of a week. Write the rules about architecture that you give to the agent, in at most four sentences, and name the check that guards each.
12. The text of a page has the brightness 0.05 on a background of 0.30. Calculate the contrast. Is it enough for normal text?

<details><summary>Answers</summary>

1. 11, 12, or 13. 13 if they run one after the other, 11 if all three read before the first one writes.

2. (b): the names are in all old bookings, and two groups may have the same one. (c): people have bookmarks and links. (a) and (d) are easy.

3. Because others send it, too: a browser that loads pages in advance, a search engine that follows all links, or a browser that repeats it after a lost connection.

4. `HTTP_MORE`. With 25 bytes, the request is complete after 20. What is left would be the next one. `slotd` answers one request for each connection and ignores the rest.

5. (a) and (c) core. (b) and (d) shell.

6. After a failure it is not known what stands on the drive: perhaps the old file, perhaps the new one (Section 17.4). Only the file can say it. Memory must follow the drive.

7. Move the function into a new module `e` that both `b` and `d` include. Or `d` gets the function as a parameter from whoever calls it. Or notice that the function belongs into `d` anyway.

8. 0.995³ = 0.985, so about 11 hours in a month are bad. If the mail can wait: 0.995² = 0.990, about 7 hours.

9. 200 × 0.9 ns = 0.18 µs. 200 × 26 µs = 5.2 ms. In most cases nobody notices 5 ms, but over a real network it can become 100 ms and more.

10. What they pay for today: is it the traffic between the services, as there? Who releases which service, and how often? What is their load? Prime Video changed one tool with a very special problem, the transport of single pictures between parts.

11. For example: "The new page is decided in `web.c` and gets the day as a parameter" (`arrows.sh` finds the clock). "Do not add arrows to `arrows.txt`" (the review sees each change of this file). "It is a `GET` and changes nothing" (a test: `changed` is false, and the store is the same as before). "Every field has a label" (a test that counts `<label` and `<input`, except the hidden ones).

12. 0.35 / 0.10 = 3.5. No, 4.5 is needed.

If you missed question 1, 2, or 6, reread Sections 19.1 and 19.3. For questions 3 and 4, reread Section 19.2, for question 5, Section 19.3, for question 7, Section 19.4, for questions 8, 9, and 10, Section 19.5, and for question 12, Section 19.6. Question 11 belongs to Section 19.4.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| architecture | 軟體架構 | core and shell | 核心與外殼 |
| server | 伺服器 | ports and adapters | 埠與轉接器架構 |
| client | 用戶端 | monolith | 單體式架構 |
| race | 競爭條件 | microservices | 微服務 |
| lock | 鎖 | Conway's law | 康威定律 |
| connection | 連線 | accessibility | 無障礙設計 |

## References

1. SQLite, ["Appropriate Uses For SQLite"](https://www.sqlite.org/whentouse.html), read in December 2026.
2. R. Fielding, M. Nottingham, and J. Reschke (editors), ["RFC 9110: HTTP Semantics"](https://www.rfc-editor.org/rfc/rfc9110), IETF, June 2022, Section 9.2.1.
3. A. Cockburn, ["Hexagonal Architecture"](https://alistair.cockburn.us/hexagonal-architecture/), 2005.
4. G. Bernhardt, ["Boundaries"](https://www.destroyallsoftware.com/talks/boundaries), talk at SCNA, 2012.
5. K. Westeinde, ["Deconstructing the Monolith"](https://shopify.engineering/deconstructing-monolith-designing-software-maximizes-developer-productivity), Shopify Engineering, 2019.
6. D. Robinson and K. Coar, ["RFC 3875: The Common Gateway Interface (CGI) Version 1.1"](https://www.rfc-editor.org/rfc/rfc3875), IETF, October 2004.
7. J. Lewis and M. Fowler, ["Microservices"](https://martinfowler.com/articles/microservices.html), March 25, 2014.
8. A. Noonan, ["Goodbye Microservices: From 100s of problem children to 1 superstar"](https://www.twilio.com/en-us/blog/developers/best-practices/goodbye-microservices), Segment, 2018.
9. M. Kolny, ["Scaling up the Prime Video audio/video monitoring service and reducing costs by 90%"](https://web.archive.org/web/2023/https://www.primevideotech.com/video-streaming/scaling-up-the-prime-video-audio-video-monitoring-service-and-reducing-costs-by-90), Prime Video Tech, March 22, 2023 (archived copy).
10. M. Fowler, ["Monolith First"](https://martinfowler.com/bliki/MonolithFirst.html), June 3, 2015.
11. M. Conway, ["How Do Committees Invent?"](https://www.melconway.com/Home/Committees_Paper.html), Datamation, April 1968.
12. A. MacCormack, C. Baldwin, and J. Rusnak, ["Exploring the Duality between Product and Organizational Architectures: A Test of the Mirroring Hypothesis"](https://www.hbs.edu/ris/Publication%20Files/08-039_1861e507-1dc1-4602-85b8-90d71559d85b.pdf), Research Policy 41, 2012.
13. W3C, ["Web Content Accessibility Guidelines (WCAG) 2.2"](https://www.w3.org/TR/WCAG22/), success criterion 1.4.3.
14. WebAIM, ["The WebAIM Million"](https://webaim.org/projects/million/), report of 2026.
