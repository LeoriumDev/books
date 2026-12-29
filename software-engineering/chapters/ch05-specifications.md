# Chapter 5. Specifications

Version 0.3 books a room every week. Ana is happy, and the chess club gets its Tuesdays. In April, a second group asks for the same evenings, and the program says that they are free. Ana looks for the bookings of the chess club. One is there. All others are gone.

Nobody canceled them. No message ever appeared. In this chapter we find out what happened, and the reason is not a wrong line. It is a sentence that nobody had said. Two functions of the program expected different things of each other, and each of them was right in its own way.

By the end of the chapter you should be able to:

- say what a function expects from its caller and what it promises, and write both down;
- find promises that are too weak, and demands that are too strong;
- state what is always true of your data, and use it to find damage early;
- decide where a program must check its input, and where it may rely on it;
- change a function without breaking those who use it, and know when that is impossible.

You need Chapters 3 and 4. Requirements describe what people need from a program. **Specifications** do the same for its parts.

## 5.1 The sentence that nobody said

### Eleven minus ten

This is what Ana typed, with version 0.3:

```text
$ ./slot repeat green 2027-03-23 18 20 "chess club" 2027-06-01
booked: 11 days, numbers 1 to 11
$ ./slot list 2027-03-30
$ ./slot book green 2027-03-30 19 21 yoga
booked: number 2

```

The program says "11 days". (We begin with an empty file here. In Ana's real one, one evening in April was taken.) A week later, the room is empty in the list, and the yoga course can book it. The difference to Chapter 4 is small: there, the name was `chess`. Here it is `chess club`, with a space.

Look at the two functions that write and read the file. `save` writes the name with `%s` at the end of the line. `load` reads a line with `%s`, too. But `scanf` with `%s` stops at a space:

<figure>
<img src="../figures/fig5-1.svg" width="680" alt="The file has two lines: 1 2027-03-23 1080 1200 green chess club, and 2 2027-03-30 1080 1200 green chess club. load takes the first six parts as booking 1. The seventh part, club, should be the number of booking 2. It is not a number, so load stops. All lines behind it are lost.">
<figcaption><b>Figure 5.1</b> The first two lines of the file, and how <code>load</code> reads them. It takes six parts for a booking. The word <code>club</code> is left over, and the next booking cannot begin with it. So <code>load</code> believes that this is the end of the file.</figcaption>
</figure>

Which function is wrong? `load` expects names without spaces, and works for them. `save` writes any name that it gets, and does that. `repeat` hands over what Ana typed. If you ask three programmers, you get three answers, and all have good reasons. The question has no answer, because no one ever wrote down who has to make sure that a name has no space.

### What a type does not say

In C, each function has a **declaration**, such as

```c
static bool is_free(const char *room, const char *day, int from, int to);
```

The compiler checks every call against it, and that already prevents many mistakes. Nobody can pass three arguments. But the declaration does not say that `from` is counted in minutes, that it must be before `to`, or whether 11:00 to 12:00 is free if another booking ends at 11:00. All this is needed to call the function correctly. We looked it up in the body. In a program of 200 lines, that works. In one of 200,000, nobody can read the body of everything that they call, and the next version may have another body.

### Check yourself

1. Look at `int max(const int *a, int n);`. Name three things that a caller has to know and that the declaration does not say.
2. An empty name, `""`, was also possible in version 0.3. What does the file look like then, and what happens to the next booking?

<details><summary>Answers</summary>

1. For example: does it return the largest value or its position? What happens for `n = 0`? Must the array be sorted? May `a` be `NULL`?
2. The line ends after the room. With `book`, it is the last line of the file. At the next start, the sixth part is missing, so the booking is dropped without a word. `repeat` writes several such lines, and that is worse: `%s` skips the end of the line and reads the first part of the *next* line, its number, as the name. The rest of that line is then read as a booking of its own: from `2027-03-30 1080 1200 green`, the program takes the number 2027 and the day `-03-30`. No error appears, and the next `save` writes this nonsense to the disk.

</details>

## 5.2 A contract for a function

### Who owes what

The idea of a **contract** makes the missing sentence visible. It has two halves:

- The **precondition**: what the *caller* must make sure of before the call. The function may rely on it.
- The **postcondition**: what the *function* promises to have done when it returns, *if* the precondition was true.

In a comment, we write them as "Expects" and "Promises":

```c
/* Expects: from < to, both real times.
   Promises: true if no booking of this room on this day shares a minute with from..to, and false if one does.
   Changes nothing. */
```

Each half is a duty for one side and a benefit for the other:

<figure>
<img src="../figures/fig5-2.svg" width="680" alt="The contract of is_free in four boxes. The caller has the duty to give real times with from before to, and the benefit of a right answer. The function has the duty to give the right answer and to change nothing, and the benefit that it need not think about nonsense such as from after to.">
<figcaption><b>Figure 5.2</b> The contract of <code>is_free</code>. If something goes wrong, the contract says whose mistake it was. A broken precondition is a mistake in the caller. A broken postcondition is one in the function.</figcaption>
</figure>

What happens if the caller breaks the precondition? *Anything.* The function has promised nothing for this case. The standard of C has a term for it, **undefined behavior**: the program may crash, print nonsense, or seem to work until the next version of the compiler. The C library is full of such contracts. `strlen` expects a string that ends with a zero. If it does not, `strlen` reads on into the memory behind it, and that is the caller's mistake.

The contract settles our case. Either `save` *expects* a name without spaces, and then `repeat` has to check what Ana typed. Or `save` *promises* that `load` will read any name back, and then `save` and `load` have to agree on another form, for example with quotes. Both are possible. Version 0.3.1 takes the first way:

```c
/* A word: 1 to 31 letters or signs without a space, so that a line of the file can be read back. */
static bool is_word(const char *text) { size_t n = strlen(text); return n >= 1 && n <= 31 && strcspn(text, " \t\r\n\v\f") == n; }

/* Minutes after midnight, in half hours, up to 24:00. */
static bool is_time(int t) { return 0 <= t && t <= 24 * 60 && t % 30 == 0; }
```

And whoever types a space gets an answer, not an accident: "a room and a name are one word of 1 to 31 letters". One can type `chess-club`. In Chapter 20, the file gets a better form, and the space comes back.

### Promises that are too weak

A postcondition is easy to write and hard to write well. Take a function that sorts an array. What does it promise? A first try: "Afterward, each element is not larger than the next one."

A function that fills the array with zeros keeps this promise. So does one that keeps the smallest element and copies it over all others. The promise is **too weak**. What is missing: "and the array has the same elements as before, each as often as before."

You find such holes by a small game. *Try to write the laziest or most hostile function that still keeps the promise.* If it is useless, the promise is too weak. In Chapter 4, the wrong programs were tests for a table of examples. Here they are tests for a sentence.

The hole is nearly always the same: we say what changes, and forget to say what must *not* change. For `book` one would write "the new booking is in the list". A function that throws away all others first also does that. "All other bookings are as before, and nothing else is in the list" belongs to it.

### Demands that are too strong

The opposite is possible as well. "Promises: the bookings are sorted by number." Does anybody need this? If not, the promise only forbids other good ways of doing it. And preconditions can ask too much. "Expects: the room is free" sounds reasonable for `book`. But whether the room is free is exactly what the caller wants to know. A caller could only find out by doing the work of `book` first.

<figure>
<img src="../figures/fig5-3.svg" width="680" alt="Three nested borders around sorting programs. The widest, in order, also contains fill with zeros. The middle one, the same elements in order, contains quicksort and merge sort. The narrowest, equal elements keep their place, contains only merge sort and leaves quicksort out.">
<figcaption><b>Figure 5.3</b> A specification is a border around programs. Too weak, and useless programs are inside. Too strong, and good ones are outside. For sorting, "the same elements, in order" lies between them, and leaves the method open.</figcaption>
</figure>

One more freedom is left in "the same elements, in order". If two bookings begin at the same time, which comes first? The standard says about `qsort` that the order of equal elements is **unspecified**: every order is allowed, and nobody may rely on one. That is honest. A gap that is named is a decision. A gap that is not named is a trap.

### Check yourself

1. A function `find(id)` "returns the booking with this number". What is missing?
2. Write the promise of a function that removes all bookings of one day. Which useless function would a careless promise allow?

<details><summary>Answers</summary>

1. What it returns if there is no such booking, for example `NULL`. Also: does the pointer stay valid when a booking is removed later? If the numbers were not unique, one would have to say which booking it returns. But that they are unique is always true here, which is the subject of the next section.
2. "Afterward, no booking of this day is in the list. All bookings of other days are there, unchanged, and no others." Without the second sentence, a function that empties the whole list would do. Without "no others", it could invent some.

</details>

## 5.3 What is always true

### Invariants of data

Some sentences belong to no single function. "No two bookings of one room overlap" must be true before `book`, after `book`, after `cancel`, and in the file on the disk. Such a sentence is an **invariant**: it is true whenever nobody is just working on the data. If all functions expect it and promise it, one place is enough to write it down.

Here is the whole invariant of `slot`, as a function that one can call:

```c
/* What is true of the bookings whenever no function is changing them:
   each one is a real day, a time between 0:00 and 24:00 in half hours, and words for room and name;
   the numbers grow; and no two bookings of one room overlap. */
static bool valid(void) {
    for (int i = 0; i < count; i++) {
        const struct booking *b = &all[i];
        if (!is_day(b->day) || !is_time(b->from) || !is_time(b->to) || b->from >= b->to || !is_word(b->room) || !is_word(b->name)) return false;
        if (i > 0 && b->id <= all[i - 1].id) return false;
        for (int j = 0; j < i; j++)
            if (strcmp(all[j].room, b->room) == 0 && strcmp(all[j].day, b->day) == 0 && overlap(all[j].from, all[j].to, b->from, b->to)) return false;
    }
    return true;
}
```

*Whenever nobody is working on it* is important. In the middle of a function, the invariant may be broken for a moment:

<figure>
<img src="../figures/fig5-4.svg" width="680" alt="cancel of booking 2 in a list of four. Before: 1 2 3 4, count 4, valid. After moving: 1 3 4 4, count 4, not valid, 4 is there twice. After lowering the count: 1 3 4, count 3, valid.">
<figcaption><b>Figure 5.4</b> <code>cancel</code> moves the bookings behind the canceled one by one place, then lowers the count. Between these two steps, the last booking is there twice. If the function stopped now, the damage would stay.</figcaption>
</figure>

So each function that changes the data has the same duty: *you may break it, but you must repair it before you return*, also on the way out through an error. With several programs at the same time, "before anybody else can look" is added, and that is what the locks of Chapter 3 are for.

An invariant is also the best help for reading unfamiliar code. Whoever knows what is always true needs to understand only one function at a time.

### Invariants of loops

The same idea works inside a loop. Here is a search in a sorted array. Where is the first element that is not smaller than `x`?

```c
int low = 0, high = n;
while (low < high) {
    int middle = low + (high - low) / 2;
    if (a[middle] < x) low = middle + 1;
    else high = middle;
}
```

Is this right? You could try examples. Or you say what is true at the beginning of each round: *everything before `low` is smaller than `x`, and everything from `high` on is not smaller.*

<figure>
<img src="../figures/fig5-5.svg" width="680" alt="The search for 600 in 480, 510, 540, 600, 660, 720, 840, 1080. Rounds: low 0, high 8; low 0, high 4; low 3, high 4; low 3, high 3. The answer is place 3.">
<figcaption><b>Figure 5.5</b> The search for 600 in eight beginnings of bookings. After each round, the region that we know nothing about is smaller. When it is empty, <code>low</code> is the answer.</figcaption>
</figure>

Now three small questions replace one large one. Is the sentence true *at the beginning*? Yes, since there is nothing before 0 and nothing from `n` on. Does each round *keep* it? If `a[middle] < x`, everything up to `middle` is smaller, because the array is sorted, and `low` may move behind it. In the other case, everything from `middle` on is not smaller. Does the loop *end*? Each round makes `high - low` smaller. And at the end, `low == high`, so the sentence says exactly what we wanted.

Such an argument is a proof. You used the precondition "sorted" in it, and you can see at which place. Chapter 24 lets a machine check such proofs.

There is a warning in this example. Many programmers write `(low + high) / 2` for the middle. It looks the same, and it was in the library of Java for about nine years, until 2006. For arrays with more than about a billion elements, `low + high` can be larger than the largest `int`. The author of that code wrote about it himself, and noted that the same line stands in a well-known textbook, in a chapter that *proves* the search correct [1]. The proof had an unsaid precondition: numbers that never overflow.

### Check yourself

1. Name an invariant of the hash table in `night4.c` of Chapter 3.
2. In the loop above, somebody writes `low = middle` instead of `low = middle + 1`. Which of the three questions finds the mistake?

<details><summary>Answers</summary>

1. For example: each group is in exactly the one short list whose number belongs to its name. Or: every group in a short list is also in the long list. If the first is broken, `find` does not find a group that exists, and it is added twice.
2. The third. The sentence stays true, but with `high = low + 1` the middle is `low`, and nothing changes any more. The loop never ends.

</details>

## 5.4 Checking the contract

### Assertions

A comment can be wrong, and nobody notices. A check in the program notices at once. In C, `assert(condition)` stops the program if the condition is false, and prints the file, the line, and the condition:

```c
/* Expects: from < to, both real times.
   Promises: true if no booking of this room on this day shares a minute with from..to, and false if one does.
   Changes nothing. */
static bool is_free(const char *room, const char *day, int from, int to) {
    assert(is_time(from) && is_time(to) && from < to);
    for (int i = 0; i < count; i++)
        if (strcmp(all[i].room, room) == 0 && strcmp(all[i].day, day) == 0 && overlap(all[i].from, all[i].to, from, to)) return false;
    return true;
}
```

Stopping sounds rude. But think of the alternative. In Chapter 3, a program went on after its data was damaged, and crashed somewhere else, or printed a wrong number. An assertion moves the stop to the place of the cause. And `save` now begins with `assert(valid())`: rather no new file than a damaged one.

### The border and the inside

Should every function check everything? Then the same check stands in twenty places, and what does the twentieth do if it fails? The contract gives a rule. Ask *who could be at fault*:

<figure>
<img src="../figures/fig5-6.svg" width="680" alt="Input from people, from files, and from other machines meets the border, good_input. Wrong input goes back with a message. Behind the border are book, repeat, is_free, and save, which assert their contracts.">
<figcaption><b>Figure 5.6</b> What comes from outside can always be wrong, and that is nobody's programming mistake: check it at the border, and answer with a message. Behind the border, a wrong value can only come from a mistake in the program: assert.</figcaption>
</figure>

- **At the border**, input comes from people, files, or other machines. A wrong input is *normal*. The program must check it, say what is wrong, and go on. Never use `assert` here. Ana's typing error must not end the program with a line number.
- **Inside**, all callers are our own code. A broken precondition is a *mistake in the program*, and no message to Ana can repair it. Assert, stop, and let a programmer see it.

There is one more reason for the difference. Many projects compile the finished version with `-DNDEBUG`, which removes all assertions. A check at the border that disappears in the finished version is a hole. For the same reason, an assertion must never *do* something: `assert(remove_first(list))` removes nothing in the finished version.

Is the file `bookings.txt` inside or outside? Our program writes it itself, but somebody can open it in an editor, or an old version could have written it. It is outside. And there is such a file. In March, Ana saved the bookings of the chess club in a file of their own. They are still all there, and all but the first stand behind the word `club`. If `load` stopped there and the next `save` wrote what it knows, they would be gone again. So version 0.3.1 checks what it reads, with the same invariant:

```c
/* The file comes from outside: an older version or a person may have written it. Rather do nothing than lose bookings. */
static void load(void) {
    FILE *f = fopen(DATA, "r");
    if (!f && errno == ENOENT) return;  /* no file yet: no bookings */
    if (!f) { perror(DATA); exit(1); }
    struct booking b; int parts;
    while ((parts = fscanf(f, "%d %10s %d %d %31s %31s", &b.id, b.day, &b.from, &b.to, b.room, b.name)) == 6 && count < MAX)
        all[count++] = b;
    fclose(f);
    if (parts != EOF || !valid())   /* also if there are more than MAX */ { printf("%s cannot be read. Nothing is changed.\n", DATA); exit(1); }
}
```

Tomas tries the new version with this file, in a folder of its own. The program refuses to start: the file cannot be read, and nothing is changed. That is not pleasant, but the bookings are still there. He writes `chess-club` in each line, and the program reads them all. He gives Ana the repaired lines for her file. She goes on with 0.3 for now. Only in May does she get a version with this check, and that will be a morning of its own (Chapter 9).

### What does it cost?

`valid` compares each booking with all earlier ones. With 1,000 bookings, that is half a million comparisons, too little to notice. With 9,000, it is 40 million, and one check took 0.3 seconds on our machine.

<figure>
<img src="../figures/fig5-7.svg" width="680" alt="Comparisons in one call of valid: 1,000 bookings 0.5 million, 3,000 bookings 4.5 million, 9,000 bookings 40.5 million.">
<figcaption><b>Figure 5.7</b> The number of comparisons in one call of <code>valid</code>. Nine times as many bookings need 81 times as many comparisons.</figcaption>
</figure>
 This is fine for a program at a desk, and too much for a server. Usual ways out: check only what has changed, check everything only in tests, or check a random sample of the calls.

### Do assertions help?

They cost work, so one would like to know. A study of 69 projects in C and C++ on GitHub counted which functions had assertions and which had been repaired because of a fault [2]. Functions with at least one had fewer faults. The effect was real but tiny. The number of people who had worked on a function explained about a hundred times as much. More assertions in the same function brought hardly anything more. A later study of the tests in two industrial systems in Java found only weak support for the result [3].

**Evidence: weak.** These studies observe. Nobody was told by chance to write assertions. Perhaps careful people write more of them, and fewer faults. And they count faults that were found, while the main benefit is that a fault is found *earlier and at the right place*, which they do not measure.

So we do not say "write many assertions". We say: write those that you would otherwise put into a comment, at the border of each part, and for the invariant.

### Check yourself

1. Border or inside? (a) A web page sends a room number. (b) A function gets a day that `is_day` has checked before. (c) `malloc` returns `NULL`.
2. Why is `assert(file != NULL)` after `fopen` a mistake?

<details><summary>Answers</summary>

1. (a) Border: anybody can send anything. (b) Inside: assert, if at all. (c) Border, in the sense that the system outside can refuse without any mistake in the program. It needs an answer, even if the answer is only to stop with a message.
2. A missing file is normal in the world outside. The user needs a message with the name of the file. And with `-DNDEBUG`, the check is gone, and the program uses `NULL`.

</details>

## 5.5 Is the code what the contract says?

### Trying everything

Our central function is one line long:

```c
static bool overlap(int from1, int to1, int from2, int to2) { return from1 < to2 && from2 < to1; }
```

Is it right? The contract says "they share a minute". That can be written as a function, too, slowly and so simply that one can see it is true:

```c
/* The specification: some half hour belongs to both. */
static bool share(int from1, int to1, int from2, int to2) {
    for (int t = 0; t < END; t++)
        if (from1 <= t && t < to1 && from2 <= t && t < to2) return true;
    return false;
}
```

A specification that runs may be as slow as it likes. It has another job: it says *what*, not *how*. Now we compare the two. And we need not choose examples. A day has 48 half hours, so there are 1,176 different times from–to, and 1,382,976 pairs. We try all of them, in less than a second:

```text
same beginning                      1382976 pairs,  884352 wrong, the first: 0-2 and 1-2
one end inside the other            1382976 pairs,  211876 wrong, the first: 1-2 and 0-3
with <= instead of <                1382976 pairs,   36848 wrong, the first: 0-1 and 1-2
overlap()                           1382976 pairs,       0 wrong
overlap(), empty times allowed      1500625 pairs,   36848 wrong, the first: 0-2 and 1-1

```

The first line compares only the beginnings, so it misses most of the overlaps. The second forgets the case that one booking contains the other. The third refuses two bookings that only touch. Our line has no wrong pair, so within our times it is not "well tested". It is *right*.

<figure>
<img src="../figures/fig5-8.svg" width="680" alt="A triangle of squares: the beginning of the second booking from 7:00 to 12:30 across, its end from 7:30 to 13:00 upward. All bookings that begin before 11:00 and end after 9:00 are filled. Those that end at 9:00 or begin at 11:00 are marked: they only touch.">
<figcaption><b>Figure 5.8</b> One booking is fixed, from 9:00 to 11:00. Each square is a possible second one between 7:00 and 13:00. Filled squares overlap. With <code>&lt;=</code>, the marked squares would be refused as well, although they only touch.</figcaption>
</figure>

The last line of the output is a surprise. If empty times such as 9:00 to 9:00 are allowed, `overlap` is wrong in 36,848 cases. An empty time shares no minute with anything, but the formula says that it overlaps when it lies inside another. So the precondition `from < to` is not politeness. Without it, the function is wrong. *Comparing with a specification also finds the preconditions that you did not know you had.*

You can rarely try everything. But often you can try everything *small*: all lists of up to four bookings, on a day with six half hours. Many mistakes show up in a small case already. How to continue with large ones by chance is the subject of Chapter 8, and how to search a whole design is that of Chapter 23.

### Check yourself

1. How many pairs would there be if times were in minutes instead of half hours? Can one still try all?
2. The slow function `share` could itself be wrong. What did we win?

<details><summary>Answers</summary>

1. 1,440 × 1,441 / 2 = 1,037,520 times, and about 10¹² pairs. With a slow specification that is weeks. But the formula only compares numbers, and it does not matter whether they mean minutes or half hours. So the small case is convincing here, though that is an argument and no longer a test.
2. Two different ways to say the same thing. A mistake stays hidden only if both contain the same one. `share` follows the sentence of the contract almost word by word, so you can check it by reading. For the formula, you need to think.

</details>

## 5.6 When a contract changes

### Safe and unsafe changes

Programs live, so contracts change. Which changes break the callers? The answer is short, and it is the same for a function, a library, and a web service:

<figure>
<img src="../figures/fig5-9.svg" width="680" alt="Four changes of a contract. Ask for less: safe. Promise more: safe. Ask for more: can break callers. Promise less: can break callers. With an example of slot for each.">
<figcaption><b>Figure 5.9</b> You may ask for less and promise more. Every caller that was right before is still right. Asking for more or promising less can break somebody whom you do not know.</figcaption>
</figure>

If `list` accepts the word `today` as a day tomorrow, no caller notices: it asks for less than before. If it stops promising that the numbers grow, a program that sorts by number to see the newest booking is broken, and its author never touched it. Barbara Liskov made this rule famous in the 1980s and 1990s for objects that replace each other.

There is a trap in "ask for less". Suppose `book` accepts quarter hours. That is less for those who book. But the time is *stored*, and `list` hands it out again. Whoever reads the list, and relies on half hours, gets 9:15 for the first time. For them, the program now promises less. So ask of each value: does it come back out somewhere?

And version 0.3.1? It asks for *more* than 0.3: no spaces. That is an unsafe change. It was the right one, because the old promise had never been kept. But it needs a message to everybody, and the check of the old file that you have seen.

### The sound that broke

In autumn 2010, users of the Linux system Fedora heard strange noises in videos on the web. Nothing was new in the video player. New was `memcpy` in the C library, a faster version. The contract of `memcpy` says, and had said for decades: the source and the target must not overlap. For overlapping memory, there is `memmove`. The video player had overlapped them all the time.

Why had it worked? The old version copied from the front to the back. When data moves *down* by a few bytes, this happens to be right. The new version copied some blocks from back to front:

<figure>
<img src="../figures/fig5-10.svg" width="680" alt="Memory with two free places and the letters A to F. Moved down by two, from the front: ABCDEF, right. From the back: EFEFEF, wrong, because E and F were written over C and D before these were read.">
<figcaption><b>Figure 5.10</b> Six letters move down by two places, over their own beginning. From the front, each letter is read before it is overwritten. From the back, some are overwritten first. <code>memcpy</code> has never promised one or the other.</figcaption>
</figure>

By the contract, the case is clear. The library kept its promise, the player broke the precondition. But in the discussion of the report [4], Linus Torvalds, who leads the Linux kernel, asked what anybody gains from the new version if it breaks things. The user has a computer that made good sounds yesterday, and bad ones today.

A programmer at Google, Hyrum Wright, put the experience of many such changes into one sentence, now called **Hyrum's law** [5]: with enough users, it does not matter what you promise. Everything that can be observed about your system will be relied on by somebody. The contract tells who is right. It does not prevent the call at night.

So real teams do two things. They write the contract, and they make it hard to rely on more. Some libraries change on purpose what they did not promise, for example the order in which a hash table returns its elements, a different one in each run. Whoever relies on it notices in the first test and not after ten years.

### Two units

Contracts matter most between people who do not see each other's code. On September 23, 1999, the space probe Mars Climate Orbiter was lost at its arrival. A program on the ground had written how strongly the small engines had pushed, in pounds of force times seconds. The program that read the file took the numbers as newtons times seconds. The effect of the engines was underestimated by a factor of 4.45 [6].

<figure>
<img src="../figures/fig5-11.svg" width="680" alt="The program on the ground writes a push of 1.00 pound-force second, which is 4.45 newton-seconds, as the number 1.00. The program for the path reads 1.00 as newton-seconds: 4.45 times too small.">
<figcaption><b>Figure 5.11</b> The number in the file is the same for both programs. The unit was in the document, but not in the file, and nobody checked one against the other.</figcaption>
</figure>

There *was* a specification. It named the unit, newtons, and the program did not follow it. The investigation board called this the root cause, and listed eight more causes around it: people had noticed months before that something did not fit, and the question got lost between two teams. A contract that nobody checks is a hope.

**Evidence: medium.** Both cases are documented in detail, one by a commission, one by those involved in public. They show that the danger is real, on a video page and on a space probe. How often software fails for such reasons, two cases cannot tell.

What helps is to move the contract to a place where a machine sees it. The name says the unit: `push_newton_seconds`. A **type** does it even better. In C, wrap the number in a struct for each unit, and the compiler refuses to mix them:

```c
struct minutes { int value; };          /* after midnight */
struct day_number { int value; };
bool is_free(int room, struct day_number day, struct minutes from, struct minutes to);
```

### Check yourself

1. Safe or unsafe? (a) `cancel` now returns false for an unknown number, before it crashed, and the contract excluded this case. (b) `list` prints one more column. (c) `gap` needs a room number up to 3 instead of any number.
2. In which case is it right to break a promise on purpose?

<details><summary>Answers</summary>

1. (a) Safe by the contract: it expects less. (b) It depends on what was promised. If a script cuts the output into columns, it breaks, promised or not. (c) Unsafe: it asks for more.
2. When keeping it does more harm: a security hole, or data that is being lost, as with the spaces. Then say it loudly, give a new version number, tell people what to do, and if possible find the callers and help them.

</details>

## 5.7 From proofs to today

### A short history

<figure>
<img src="../figures/fig5-12.svg" width="680" alt="A line of years. 1969: Hoare, a logic for programs. 1992: Meyer, Design by Contract. 2012: contracts in Ada. 2020: taken out of C++20. October 2026: the vote on C++26 fails.">
<figcaption><b>Figure 5.12</b> The idea moved from proofs on paper into programming languages, slowly and with disputes.</figcaption>
</figure>

The idea is almost as old as computers. In 1969, Tony Hoare described a small logic for programs. Today, its sentences are written as {P} C {Q}: if P is true and the piece of program C runs to its end, then Q is true. P is the precondition and Q the postcondition. In Hoare's logic, one *proves* that a program keeps its contract.

Bertrand Meyer turned this around in the 1980s. In his language Eiffel, and in an article from 1992 [7], contracts are for everyday work. The programmer writes them into the code, the machine can check them while the program runs, and other people read them as documentation. He called it **Design by Contract**, and argued against "checking everything everywhere", which many had taught: two checks for the same thing are more code and more mistakes, and in the end nobody knows who is responsible.

And today? Most languages have some form of assertion. Ada has had contracts since 2012. For C++, they were planned for the version of 2020 and taken out again. They came back in the draft for 2026, as `pre` and `post`. In October 2026, the vote of the countries on this draft failed: 13 for it, 9 against, 12 abstentions, and the contracts were the main reason [8]. Critics find the design immature and fear new complexity, others see years of careful work. In November, the committee discussed them for most of a week and kept them, with 111 votes against 9 [9]. When we wrote this, the second vote of the countries was still to come.

The everyday form in most teams is simpler: a comment above the function, types that exclude nonsense, assertions, and tests. For web services, a file describes each request and its answer in a form that tools can check.

### How much to write

Not each function needs a contract in words. For `print_booking`, the name is enough. Write one if at least one of these is true:

- people outside your team call it;
- a wrong call does not fail at once but does damage;
- there are special cases (empty, full, equal, not found) that a caller could get wrong;
- you had to look into the body to use it.

Write what callers need, and only that. A comment that repeats the body ("goes through the list and compares") will be wrong after the next change, and helps nobody.

### What a machine may do here

A coding agent can write the first draft of a contract from a function, and it is good at the laziest function that still keeps your promise. Ask for that, it is a fast test of your sentence. It can also turn a contract into the slow specification and the loop over all small cases.

Two dangers. A model that reads the body writes down *what the code does*, with its mistakes: "returns true if the beginnings are equal". That is a description, not a specification. The sentence must come from what the callers need. And if the same model writes the code, the contract, and the test in one go, all three can share the same misunderstanding. So give it the contract that *you* have checked, and let it write the rest. A precise contract is also the best task for an agent, as Chapter 15 will show.

### Limits

A contract covers what you can say. "Fast enough", "easy to read", and "does not surprise anybody" do not fit into it well. For large systems, a complete specification is as long as the program and has its own mistakes. And our contracts speak only of the moments before and after a call. For programs that wait for each other and lose messages, one needs sentences about time, which is where Chapter 23 begins.

## Summary

- Many faults lie *between* functions: each expects something that nobody said.
- A contract has a precondition, the duty of the caller, and a postcondition, the promise of the function. It also says whose mistake it was.
- Test a promise with the laziest function that keeps it. Do not forget what must stay unchanged.
- An invariant is true whenever nobody is working on the data. Each function may break it for a moment and must repair it.
- Check what comes from outside and answer with a message. Assert what only a mistake of the program can break.
- A simple, slow specification can be compared with the fast code, sometimes for all inputs.
- You may ask for less and promise more. Whatever can be observed, somebody will rely on.

## Lab 5. Sentences with teeth

You write contracts as C functions, and 33 programs try them: 7 are right, 26 are wrong. It takes about 90 minutes. Download [lab-05.zip](https://leorium.com/software-engineering/downloads/lab-05.zip) and run `sh run.sh`. 14 of 62 checks pass before you start, because a contract that allows everything never complains.

`README.md` in the archive describes in words what `add`, `cancel`, and `gap` do. You only change `contract.c`.

1. **`valid`** (20 minutes): the invariant of a book of bookings.
2. **`add_expects`** (10 minutes): what the caller must make sure of, and nothing more.
3. **`add_promises`** (25 minutes): it gets the book before and after the call, and the answer.
4. **`cancel_promises`** (15 minutes) and **`gap_promises`** (20 minutes).

For each wrong program that slips through, the test shows a situation: the book before, the call, and the book after. Do not write a rule against this one case. Ask which sentence is missing.

<details><summary>Hints</summary>

- Write small helpers first: do two times overlap, is a room free, find a booking by its number, is each booking of one book also in the other?
- The right programs put the new booking in different places and choose different numbers. If your contract says no to one of them, you promise too much.
- "All the others are still there" and "there is nothing new" are two sentences. Together with the count, one of them is enough.
- For `gap`, a promise can have two halves: the time is free, and no earlier one is. What does -1 mean, exactly?

</details>

## Quiz 5

Work on paper. Plan 60 minutes.

1. Write the contract (expects and promises) of a function `int days_between(const char *a, const char *b)` for days like `2027-04-06`. Decide at least two special cases.
2. "Promises: returns a number that is in the array." Which useless functions keep this promise for `max`? Improve it in one sentence.
3. A programmer adds `assert(strlen(name) < 32)` after reading a name from the web page. Name two problems.
4. For each change, say whether it can break a caller: (a) `qsort` keeps the order of equal elements from now on; (b) a function that accepted `NULL` as an empty list does not any more; (c) a function returns -2 for a new kind of error, where the contract said "a negative number".
5. **Prove.** This loop adds the numbers of an array: `int i = 0; long s = 0; while (i < n) { s += a[i]; i++; }`. Give the invariant and the three steps. Which unsaid precondition is there?
6. **Find the flaw.** "Expects: the array is sorted. Our function checks that first and returns an error if it is not." The function is a search that needs about 20 comparisons in a million elements.
7. **Calculate.** Checking an invariant takes 2 ms. A server answers 400 requests in a second on one processor, and each needs 1.5 ms without the check. Can it check in every request? In which share of the requests at most, if the processor may be 80% busy?
8. **Compare.** A name with a space can be forbidden, or the file can get a new form. Give a price and an advantage of each, for Ana, and for the programmers.
9. **Design.** A function `transfer(from, to, amount)` moves money between two accounts. Write the precondition, the postcondition, and an invariant of the whole bank that finds many mistakes at once. What does the postcondition have to say about `from == to`?
10. **Judge.** "Since the video player broke the contract, the makers of the C library were right to change nothing." Give the best argument for each side, and say what you would do as the maker of the library.
11. **Find the cause.** A program runs in tests and loses the last element of each list in the finished version. In the code is the line `assert(append(list, x) == 0);`. Explain.
12. **Try everything.** You want to compare a new `is_free` with a slow specification for all books with up to 3 bookings, on a day with 6 half hours and 2 rooms. About how many books are there? Is it possible?

<details><summary>Answers</summary>

1. For example. Expects: both are real days in this form. Promises: the number of days from `a` to `b`, 0 if they are equal, negative if `b` is before `a`. Changes nothing. Other decisions are possible, such as expecting that `a` is not after `b`. What matters is that both cases are decided: equal days, and the wrong order.

2. One that returns the first element, or any other. Better: "Expects `n >= 1`. Returns a number that is in the array, and no element of the array is larger." Both halves are needed: without the first, "a million" would be a good answer.

3. The name comes from outside, so a name that is too long is normal and needs a message. The program would stop, and anybody could stop it by typing a long name. And with `-DNDEBUG`, the check is gone, and the long name overwrites memory, as in Chapter 3.

4. (a) No, it promises more. (b) Yes, it asks for more. Callers with empty lists now crash. (c) By the contract, no. In practice, a caller may have compared with -1. The contract says who has to repair it.

5. Invariant: `s` is the sum of the first `i` elements, and `0 <= i <= n`. Beginning: `i = 0`, and the sum of no elements is 0. Each round adds `a[i]` and then raises `i`, so the sentence is true again. End: `i` grows in each round, so it reaches `n`, and `s` is the sum of all. Unsaid: `n >= 0`, the array has at least `n` elements, and every sum on the way fits into a `long`, not only the last one.

6. The check has to look at all million elements, so the fast search becomes 50,000 times slower. This precondition is the caller's duty because only the caller knows it cheaply. One can check it in tests, or look at the few elements that the search touches anyway. (And if it is a precondition, returning an error is a promise for a case that is excluded. Decide on one.)

7. Without the check: 400 × 1.5 ms = 600 ms in each second, so 60% busy. There are 20% left, 200 ms, for checks of 2 ms: 100 checks for 400 requests, so at most every fourth request. With a check in each, 1,400 ms of work would be needed in each second, which is impossible.

8. Forbidding: done in an hour, the form of the file stays, and all other programs that read it go on. Price: Ana has to type `chess-club` and explain it to others, and files with old names must be repaired by hand before the program starts again. New form: people write what they like. Price: `load` and `save` must change together, old files must be converted, and a mistake in this damages all bookings. A good order is what version 0.3.1 did: stop the damage first, then plan the better form.

9. Expects: both accounts exist, `amount > 0`, and enough money in `from`, or the function answers this question itself. Promises: `from` has `amount` less, `to` has `amount` more, all other accounts are unchanged. Or, if it refuses, everything is unchanged. Invariant: the sum of all accounts changes only by payments from outside, so a transfer leaves it as it was. With `from == to`, "less" and "more" contradict each other. Either exclude it, or promise that the balance is unchanged.

10. For the library: the contract was clear for decades. If broken programs decide what is allowed, no version can ever become faster, and correct programs pay for it. For the user: millions had a working computer, a small change broke it, and they cannot repair the player. For example: ship the fast version under a new version of the name, so that old programs keep the old behavior, and give testers a mode that reports overlapping calls loudly. This is roughly what happened: new programs get the new version, and tools such as Valgrind report the overlap.

11. The finished version is compiled with `-DNDEBUG`, so the whole line disappears, with the call of `append`. Write `int failed = append(list, x); assert(!failed);`, and if failing is normal, handle it instead of asserting.

12. There are 6 × 7 / 2 = 21 times and 2 rooms, so 42 possible bookings. Books with up to 3 bookings, in any order: 1 + 42 + 42² + 42³ = about 76,000, and far fewer without those that overlap. For each, all 42 questions: 3 million comparisons. That takes a second.

If you missed question 1, 2, or 9, reread Section 5.2. For 5, reread 5.3; for 3, 7, and 11, 5.4; for 12, 5.5; and for 4, 8, and 10, 5.6.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| specification | 規格 | assertion | 斷言 |
| contract | 契約 | border check, validation | 輸入驗證 |
| precondition | 前置條件 | proof | 證明 |
| postcondition | 後置條件 | overflow | 溢位 |
| invariant | 不變量 | Hyrum's law | 海勒姆定律 |
| loop invariant | 迴圈不變量 | Design by Contract | 契約式設計 |
| declaration | 宣告 | unspecified | 未指明的 |

## References

1. Joshua Bloch, ["Extra, Extra – Read All About It: Nearly All Binary Searches and Mergesorts are Broken"](https://research.google/blog/extra-extra-read-all-about-it-nearly-all-binary-searches-and-mergesorts-are-broken/), June 2, 2006.
2. Casey Casalnuovo, Prem Devanbu, Abilio Oliveira, Vladimir Filkov, and Baishakhi Ray, ["Assert Use in GitHub Projects"](https://www.cs.ucdavis.edu/~filkov/papers/assert-main.pdf), *ICSE*, 2015.
3. Steve Counsell and others, ["Assert Use and Defectiveness in Industrial Code"](https://arxiv.org/pdf/2104.01514), 2017.
4. Red Hat Bugzilla, [Bug 638477, "Strange sound on mp3 flash website"](https://bugzilla.redhat.com/show_bug.cgi?id=638477), opened in September 2010. Comments 29 to 46.
5. Hyrum Wright, [Hyrum's Law](https://www.hyrumslaw.com/), read on December 24, 2026.
6. Mars Climate Orbiter Mishap Investigation Board, [*Phase I Report*](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf), NASA, November 10, 1999, pp. 16–18.
7. Bertrand Meyer, ["Applying 'Design by Contract'"](https://se.inf.ethz.ch/~meyer/publications/computer/contract.pdf), *IEEE Computer* 25(10), 1992, pp. 40–51.
8. ["C++26 stumbles at finish line over Contracts dispute"](https://www.theregister.com/devops/2026/11/13/c26-stumbles-at-finish-line-over-contracts-dispute/5309526), *The Register*, November 13, 2026.
9. Herb Sutter, ["C++26 is done (again)"](https://herbsutter.com/2026/11/21/c26-is-done-again-trip-report-november-2026-iso-c-standards-meeting-buzios-brazil/), November 21, 2026.
