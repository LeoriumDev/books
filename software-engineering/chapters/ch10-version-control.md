# Chapter 10. Version control

On Monday, Tomas and Mina both work on `slot`, each on a computer of their own. Tomas gives a function a better order of parameters. Mina adds a small feature that Ana has asked for: if a room is taken, `slot` suggests the next free time. Each of them runs all tests, and all pass. In the evening they put the two changes together. There is no conflict. The compiler has no complaint. And then:

```text
$ ./slot book blue 2027-04-20 0 24 Lou
sorry, blue is taken
free: 24:00 to 48:00
```

Neither of them has made a mistake in their own version. How two right versions become a wrong one, how to notice it, and how to find the change that broke something among a thousand: that is this chapter.

By the end of it you should be able to:

- say what Git stores, and predict which objects a change adds;
- explain a merge from the base and the two sides, and solve a conflict;
- find merges that are wrong without a conflict;
- write a history that helps the next person, and undo nearly everything;
- find a bad change among 1,000 by 10 experiments.

You need the command line from Chapter 2 and the debugging method from Chapter 9.

## 10.1 What Git stores

### Three kinds of things

The simplest version control is a copy of the folder for each day: `slot-monday`, `slot-final`, `slot-final2`. It answers "what did it look like?", as long as you are alone. It does not say who changed what, and why, and two people cannot work with it at the same time.

In Chapter 2, you used **Git** with a project that already existed. Here is the beginning of a new one. (Before your first commit, tell Git once who you are: `git config --global user.name "Ana"`, and the same for `user.email`.)

```text
$ git init -q -b main notes
$ cd notes
$ echo "call the museum" > todo.txt
$ git status --short
?? todo.txt
$ git add todo.txt
$ git status --short
A  todo.txt
$ git commit -m "docs: start a list"
[main (root-commit) ccc046e] docs: start a list
 1 file changed, 1 insertion(+)
 create mode 100644 todo.txt
$ git log --oneline
ccc046e docs: start a list
$ git switch -c museum
Switched to a new branch 'museum'

```

`git init` makes the folder `.git`, and everything that Git knows lies in it. `??` means: I see this file and do not know it. After `git add`, there is an `A` for "added", and `git commit` saves it as a version. `git log` shows the versions, and `git switch -c` begins a new line of work.

Git keeps copies as well, only better. Every state that you save is a **commit**. Let us open one of our own project and look inside:

```text
$ git cat-file -p v0.5.1
tree 5ca129ef888853e7951b9ae24282ddddcbebea14
parent 3d55eb440c6c7297ebe89e2b600c634abfe889a5
author Mina <mina@example.org> 1810022100 +0000
committer Mina <mina@example.org> 1810022100 +0000

fix: say which line of the file is wrong, and why

```

A commit is a short text. It names a `tree`, which is the whole content of the folder at this time. It names its `parent`, the commit before it. Then come the people, the time in seconds since 1970, and a message. The tree is a list:

```text
$ git cat-file -p v0.5.1:
100644 blob fd0a25218feecd7fb22a96d8a2b9f2f7fa6092a9	Makefile
100644 blob 4d15f4fd9789e70ebc10c796401b29630feb9f66	gap.c
100644 blob eacf1fd2304af291d878bf2185e718a4725bae1b	gap.h
100644 blob 4fa388aa85d55b27bf55c106b6816fee5df701cc	slot.c
100644 blob 37dbcb97fb0afcf165e2e44870d4843900f50d51	store.c
100644 blob 29c15f572c06c7b3e1fc2c7fdf29d7a275ea9aa4	store.h
040000 tree 4daaea51eb45fa00cb8d050217bd19c9005438a5	tests
100644 blob 92f71193826473b580f70a9834b042b1d3175597	when.c
100644 blob c1fe284d85dbc9d5c61a4458c4ddf4c168637dd2	when.h

```

Each line has a name and the content that belongs to it. A folder is again a tree. The content of a file is called a **blob**, and it is nothing but the bytes of the file.

### The name is the content

The long numbers are not given out by a server. They are calculated from the content by a **hash function**, here SHA-1. It turns any number of bytes into 160 bits, written as 40 letters. The same bytes always give the same number, and nobody can predict which other bytes would. You can check it yourself:

```text
$ printf "hello\n" | git hash-object --stdin
ce013625030ba8dba906f756967f9e9ca394464a
$ printf "blob 6\0hello\n" | shasum
ce013625030ba8dba906f756967f9e9ca394464a  -

```

Git puts the type and the length in front of the content, and that is the whole secret.

Much follows from this one idea:

- The same content is stored only once. A file that did not change has the same hash in the next commit, so nothing new is needed.
- Nobody can change an old commit quietly. Another content is another hash. And as each commit contains the hash of its parent, all later ones would change, too.
- Two computers can compare their histories by comparing hashes. No server is needed that hands out numbers.

<figure>
<img src="../figures/fig10-1.svg" width="680" alt="Commit 0.5 names its tree, commit 0.5.1 names another tree and has 0.5 as its parent. Both trees name the same blobs for gap.c, gap.h, when.c, when.h, and the Makefile. New: blobs for slot.c, store.c, store.h, a tree for tests with two new blobs.">
<figcaption><b>Figure 10.1</b> Two neighboring commits of <code>slot</code>. Version 0.5.1 changed five files. It needed five new blobs, two new trees, and one commit. Everything else is shared.</figcaption>
</figure>

After nine versions with up to 19 files, the project consists of only 61 objects. Git also packs them. Similar versions of a file are then stored as differences. But this is only a way to save space. To *think* about Git, think of whole pictures and not of differences.

### Three places

Between your editor and the history, there is one more place, the **index** (or staging area). `git add` puts files there, and `git commit` makes a commit from what is in the index. So you can change three things and still save them as three commits.

<figure>
<img src="../figures/fig10-2.svg" width="680" alt="Working folder, index, commits. git add goes from the folder to the index, git commit from the index to the commits. git restore --staged and git restore go back. git diff compares folder and index, git diff --staged index and last commit.">
<figcaption><b>Figure 10.2</b> Three places, and the commands that move content between them. What is in a commit is hard to lose. What is only in the working folder is not known to Git at all.</figcaption>
</figure>

### Check yourself

1. You rename `when.c` to `time.c` and commit. How many new objects are there?
2. Two people commit the same files with the same message. Do the commits have the same hash?

<details><summary>Answers</summary>

1. Two: a new tree with the other name, and a commit. The blob is the same, since the name of a file is not part of it.
2. The trees have the same hash. The commits have different ones, because person or time differ. If parent, people, times, and message are all equal, even the commits are the same. That is how this book gives every reader the same history.

</details>

## 10.2 Branches

### A name that moves

A **branch** is less than most people think:

```text
$ git branch order
$ cat .git/refs/heads/order
f8c810f73c1d0a88d72c12c3856dcb231ecb2c1c
$ git rev-parse order
f8c810f73c1d0a88d72c12c3856dcb231ecb2c1c

```

It is a name with one hash, here in a file of its own. (Git may also keep many of them together in one file, so ask with `git rev-parse` and not with `cat`.) That is why a new branch costs nothing. When you commit, the name of the current branch moves to the new commit. The special name `HEAD` says which branch is the current one.

So "the branch contains my commits" is not quite right. The commits point to their parents, and the branch points to the last one. From there, you can walk back to the beginning. If you delete the branch, the commits are still there, but no name leads to them. After some weeks, Git throws such objects away.

### Other computers

A copy of the repository on another computer is called a **remote**. The one from which you cloned has the name `origin`. Both sides have the full history, and they exchange commits only when you say so. `git fetch` gets the new commits of the server. `git pull` gets them and merges them into your branch. `git push` sends yours, and asks the server to move its branch to your newest commit.

<figure>
<img src="../figures/fig10-3.svg" width="680" alt="On the server, main ends at commit C. On Mina's computer, main ends at D and origin/main at C. On Tomas' computer, main and origin/main end at C. git push goes up to the server, git pull comes down.">
<figcaption><b>Figure 10.3</b> Three copies. Mina has committed D and not pushed it yet, so only her computer has it. <code>origin/main</code> is her last knowledge of the server. Tomas gets D when she has pushed and he pulls.</figcaption>
</figure>

If the server has commits that you do not have, it refuses your push. Get them first, and merge. A *forced* push (`git push --force`) skips this question: the branch on the server now ends at your commit, and the commits of the others are no longer in it. There is hardly ever a reason to do this to a branch that others use.

### Putting two together

Tomas has worked on the branch `order`, and Mina on `suggest`. Both began at version 0.5.1. This common commit is called the **merge base**.

<figure>
<img src="../figures/fig10-4.svg" width="680" alt="Commits 0.5 and 0.5.1. From 0.5.1, the branch order has one commit by Tomas, the branch suggest one by Mina. The merge commit has both as parents; main points to it.">
<figcaption><b>Figure 10.4</b> Two branches and their merge. The merge commit has two parents. Nothing is copied: the names <code>order</code>, <code>suggest</code>, and <code>main</code> only point to commits.</figcaption>
</figure>

Why does Git need the base? Assume that you see only the two ends. In Tomas' version, there is a line that Mina's does not have. Has he added it, or has she deleted it? Only the base can tell. So Git compares three versions of each part, and the rule is short:

| base | ours | theirs | result |
|---|---|---|---|
| a | a | b | b: only they have changed it |
| a | b | a | b: only we have changed it |
| a | b | b | b: both have made the same change |
| a | b | c | **conflict**: a person must decide |

This is a **three-way merge**. In the lab, you write one.

### A conflict

Tomas also has a branch in which the message becomes "sorry, green is taken at this time". Mina has changed the same line, since it is now in a function of its own. This time, Git gives up:

```text
$ git -c merge.conflictStyle=diff3 merge suggest
Auto-merging slot.c
CONFLICT (content): Merge conflict in slot.c
Automatic merge failed; fix conflicts and then commit the result.
41:<<<<<<< HEAD
42-    if (id == STORE_TAKEN) { printf("sorry, %s is taken at this time\n", b.room); return 1; }
43-||||||| f8c810f
44-    if (id == STORE_TAKEN) { printf("sorry, %s is taken\n", b.room); return 1; }
45-=======
46-    if (id == STORE_TAKEN) { suggest(&b); return 1; }
47->>>>>>> suggest
48-    if (keep() != 0) return 1;
49-    printf("booked: number %d\n", id);
50-    return 0;

```

Between the marks stand our version, the base, and theirs. (By default, Git does not show the base. Switch it on with `git config --global merge.conflictStyle zdiff3`, or `diff3` before Git 2.35. It is the most useful line in this chapter.) Now ask for each side: what did it *want*? Tomas wanted another text. Mina wanted a suggestion. Both can be had: call `suggest`, and change the text in there. The right answer is often neither of the two blocks.

To finish, edit the file until it is right and all marks are gone. Run the tests. Then `git add slot.c` says that this conflict is solved, and `git commit` completes the merge. If you are lost, `git merge --abort` takes you back to the time before it.

**Evidence: medium.** In 143 open Java projects, 19% of the merges had conflicts, and the code in them was twice as likely to need a repair later [1]. This does not show that merging makes faults. It may be that people meet where the code is difficult. Of 320 such conflicts that people had looked at one by one, 64% had been solved by taking one side as it was [2].

### Check yourself

1. Base: `a b c`. Ours: `a c`. Theirs: `a b c d`. Each letter is a line. What is the result, and why?
2. Why does a merge commit need two parents, when its tree already has the whole result?

<details><summary>Answers</summary>

1. `a c d`. We have deleted `b`, they have not touched it, so it goes. They have added `d`, and it stays. Without the base, `b` could just as well be something that they have added. (Git itself is a little more careful. If changed lines are direct neighbors, it reports a conflict.)
2. So that the next merge finds the right base. Without the second parent, Git would not know that Mina's commits are already in, and would try to merge them again.

</details>

## 10.3 Merged, and wrong

### What happened on Monday

Now the story from the beginning. The function `first_gap(room, day, from, length)` finds a free time. On the command line, users type the length first: `slot free ROOM DAY LENGTH FROM`. Tomas found that confusing and changed the function to `first_gap(room, day, length, from)`. He changed all calls, and his tests passed.

At the same time, Mina wrote a *new* call, in the old order:

```c
/* The room is taken. Is there a later time on this day that is as long? */
static void suggest(const struct booking *b) {
    int length = b->to - b->from, gap = first_gap(b->room, b->day, b->from, length);
    printf("sorry, %s is taken\n", b->room);
    if (gap >= 0) printf("free: %d:%02d to %d:%02d\n", gap / 60, gap % 60, (gap + length) / 60, (gap + length) % 60);
}
```

Tomas could not change this call, as he did not know about it. Mina could not know the new order. They changed different places, so there is no conflict in the text. Both parameters are numbers, so the compiler accepts them. `slot` now looks for a gap of 0 minutes, from minute 1,440 on. That is the end of the day, and nothing is always free.

<figure>
<img src="../figures/fig10-5.svg" width="680" alt="The function now takes length, then from. Mina's new call gives from = 0, then length = 1440. So length becomes 0 and from becomes 1440, and the answer is 24:00.">
<figcaption><b>Figure 10.5</b> A semantic conflict. Both branches are right alone. The result is wrong, and no tool that compares only lines can see it.</figcaption>
</figure>

This is called a **semantic conflict**: the texts fit together, and the meanings do not. Git merges lines. It does not know what they mean.

What finds it? The tests, but only if they run on the *merged* version:

```text
$ make test
...
slot book blue 2027-04-20 10 12 Lou: expected 1 "sorry, blue is taken
free: 11:00 to 13:00", got 1 "sorry, blue is taken"
slot book blue 2027-04-20 0 24 Lou: expected 1 "sorry, blue is taken", got 1 "sorry, blue is taken
free: 24:00 to 48:00"
slot: 24 checks, 2 failed

```

Mina's own tests catch it here, but not all of them. One books from 9 to 11 and then asks for 10 to 12. There, the wrong call gives the right answer, 11:00 to 13:00, by luck: it looks for 10 hours from 2:00 on, and the first free time of this length also begins at 11:00. With only this one test, the fault would have gone to Ana.

Three rules follow. Test the result of a merge, not only the two sides. Merge often, so that the two sides are not far apart. And choose interfaces that break loudly. If length and time were different types (Section 5.6), the compiler would have refused the call. If you must change the meaning of a function, change its *name*. Then an old call does not compile.

Large teams automate the first rule. A **merge queue** puts changes in line, merges each with those before it, runs the tests on the result, and lets it through only if they pass. Chapter 26 comes back to it.

### Check yourself

1. Tomas renames `store_word` to `is_word`. Mina adds a new call of `store_word`. Is this a semantic conflict, and who notices it?
2. Two branches each add a booking with the number 7 to a file of test data, in different places. What happens?

<details><summary>Answers</summary>

1. Yes: there is no conflict in the text, and the program is broken. But the compiler notices it at once. That is the good case.
2. Git merges both. The file now has two bookings with number 7. A test that reads the file finds it, or `slot` refuses it (Chapter 9), if anything looks at this file at all.

</details>

## 10.4 A history for people

### One thought, one commit

In a year, someone will stand in front of a strange line and ask why it is there. `git blame` names the commit that last changed each line:

```text
$ git blame -s -L /^bool store_open/,+4 store.c
6984f09 51) bool store_open(void) {
72fbb47 52)     count = 0;
6984f09 53)     FILE *f = fopen(DATA, "r");
f8c810f 54)     if (!f && errno == ENOENT) return true;     /* no file yet: no bookings */

```

From there, `git show f8c810f` leads to the whole change and its message. This only helps if the commit is about *one* thing, and if the message says what the code cannot say. The code shows *what* has changed. The message should say *why*. Mina wrote only one line that day. This would have been better:

```text
fix: say which line of the file is wrong, and why

Ana's file was refused with "cannot be read". It took us 25 minutes
with a debugger to find two overlapping bookings from February.
The program knew both numbers and did not tell.
```

The first line is short, since many tools show only this one. The word in front (`fix`, `feat`, `refactor`, `test`, `docs`) is a habit of many projects called Conventional Commits. The Linux kernel asks for the same content in other words: describe the problem, then the effect that users see, then what you do about it, in the form of an order, "make x do y" [3].

A good commit also *works*: it compiles, and the tests pass. Section 10.5 shows what you lose otherwise. And keep things apart that have different reasons. A change of 400 lines in which 396 are only moved hides the four that matter.

What never belongs in there: files that are built from others (put them into `.gitignore`), large binary files, and secrets. A password that was committed once is in every copy of the history. Deleting it in the next commit does not remove it. Treat it as stolen, and replace it.

### Rewriting

The commands that "change" old commits (`amend`, `rebase`) do not change them. They make new commits and move the name of the branch.

`git rebase main` takes the commits of your branch and makes them again on top of `main`. The history becomes a straight line and is easier to read.

<figure>
<img src="../figures/fig10-6.svg" width="680" alt="Before: from commit A, main goes on to B and C, and your branch has X and Y. After git rebase main, the branch is A, B, C, X', Y'. X' and Y' are new commits with new hashes. X and Y remain without a name.">
<figcaption><b>Figure 10.6</b> A rebase. X′ makes the same change as X, but it has another parent, so it is another commit with another hash. X and Y are still there for a while. You find them with <code>git reflog</code>.</figcaption>
</figure>

The price: these are new commits with new hashes. If a colleague has the old ones, there are now two versions of the same work, and the next merge has both. So the rule is: rewrite what only you have. Leave alone what others have seen.

And a straight line is a small lie. The new commits were never tested in this form. If you rebase, run the tests again, for each commit if you can (`git rebase --exec "make test" main`).

### Undoing

Most fear of Git goes away once you know that a commit is hard to lose.

| what happened | command | what it does |
|---|---|---|
| I want to throw away my changes in one file | `git restore FILE` | the working folder gets the version from the index. *Your changes are gone for good* |
| I have added the wrong file | `git restore --staged FILE` | takes it out of the index only |
| the last message is wrong, nobody has the commit yet | `git commit --amend` | makes a new commit in place of the last one |
| a change was bad, and others have it already | `git revert HASH` | a *new* commit that does the opposite |
| I have deleted a branch or reset too far | `git reflog`, then `git branch rescue HASH` | the list of all commits where `HEAD` has been |

### Check yourself

1. "Fixed stuff, see ticket 481." What is missing?
2. You have pushed a commit with a key for a web service, and removed it one minute later by `git commit --amend` and a forced push. Is all well?

<details><summary>Answers</summary>

1. The thing and the reason. A reader in five years may no longer have access to the ticket system. Write one sentence of the problem and one of the decision into the message, and add the number as a link.
2. No. Programs look through public repositories all the time, and one minute is enough. The old commit may still be found on the server by its hash. Replace the key first, then clean up.

</details>

## 10.5 Which change was it?

### Halving a history

In Chapter 9, version 0.5 refused Ana's file (0.5.1 does so, too, with a better message), and it took some thinking to find out since when. Assume that you know only one more thing: the very first version reads it. For a chain of steps, we asked in the middle. A history is such a chain, and Git does the asking:

```text
$ git bisect start v0.5.1 v0.1
Bisecting: 3 revisions left to test after this (roughly 2 steps)
[d6cda3a16ab3855225bb4031ca1c4ee4f5feea0a] fix: refuse names that the file cannot hold
$ git bisect run sh refused.sh
running 'sh' 'refused.sh'
Bisecting: 1 revision left to test after this (roughly 1 step)
[91f3ce6ec3c70f79a4767dc7d45402d218b6e7c2] fix: refuse every overlap, also by half an hour
running 'sh' 'refused.sh'
Bisecting: 0 revisions left to test after this (roughly 0 steps)
[00dca8c80a720761588282a3946be9da81bfc7de] feat: book a room every week
running 'sh' 'refused.sh'
d6cda3a16ab3855225bb4031ca1c4ee4f5feea0a is the first 'bad' commit
commit d6cda3a16ab3855225bb4031ca1c4ee4f5feea0a
Author: Tomas <tomas@example.org>
Date:   Fri Apr 2 10:30:00 2027 +0000

    fix: refuse names that the file cannot hold

 slot.c | 87 +++++++++++++++++++++++++++++++++++++++++++++++-------------------
 1 file changed, 62 insertions(+), 25 deletions(-)
bisect found first 'bad' commit

```

`git bisect start` gets a bad commit and a good one, in this order. `git bisect run` gets a script that tells them apart. It takes the commit in the middle, runs the script, throws away one half, and goes on. Three runs were enough. The answer is the version in which `slot` learned to check its file, as we found by thinking in Section 9.4. At the end, `git bisect reset` brings you back to your branch.

<figure>
<img src="../figures/fig10-7.svg" width="680" alt="Runs needed: 8 commits 3, 100 commits 7, 1,000 commits 10, 10,000 commits 14, 100,000 commits 17, a million 20.">
<figcaption><b>Figure 10.7</b> The number of runs grows very slowly: each new run doubles the length of the history that you can search. Trying all from the newest one needs 500 runs on average for 1,000 commits.</figcaption>
</figure>

This is the script. It is nearly the one from Chapter 9. The variable `DATA` has the full path of Ana's file (`export DATA=$HOME/bookings.txt`):

```sh
#!/bin/sh
# Is this version of slot good? 0: it reads the file. 1: it refuses it. 125: this version cannot be compiled, ask about another one.
cc -std=gnu17 -w -o /tmp/slot-$$ $(ls slot.c gap.c store.c when.c 2> /dev/null) || exit 125
# If the experiment itself fails, stop the search (128 and above) and do not call the version good.
dir=$(mktemp -d) && cp "$DATA" "$dir/bookings.txt" || exit 128
answer=$(cd "$dir" && /tmp/slot-$$ list 2027-05-11); rm -r "$dir" /tmp/slot-$$
case $answer in *"Nothing is changed"*) exit 1 ;; *) exit 0 ;; esac

```

The exit code 0 means good, 1 means bad, and 125 has a special meaning: this commit cannot be tested, try a neighbor. Here is the reason why each commit should compile. If every third one does not, the search still ends, but it may only say "one of these four".

Three traps:

- **Good and bad must change only once.** If the failure came, went, and came again, you will find *one* of the borders.
- **The script must ask one thing.** If it says "bad" because another test fails, you find another commit.
- **A failure by chance** sends the search into the wrong half, and everything after that is worthless. Let the script repeat a test that is not reliable.

There are other questions to a history. `git log -S "STORE_TAKEN"` finds the commits in which the number of these words changed, so the birth and the death of a name. `git log -L :first_gap:gap.c` shows the life of one function.

### Check yourself

1. 5,000 commits lie between the good and the bad one, and each test takes 4 minutes. How long does it take?
2. The bad commit is a merge with 80 commits on one side. What does this tell you?

<details><summary>Answers</summary>

1. log₂ 5,000 ≈ 12.3, so 13 runs, less than an hour, without you.
2. Both sides are good, and the merge is bad. Either it had a conflict in the text and somebody solved it wrongly, or it is a semantic conflict, as in Section 10.3. Look first at how the merge commit differs from each of its parents (`git diff HASH^1 HASH` and `git diff HASH^2 HASH`; `git show` leaves out what comes unchanged from one side), then at what the two sides have in common, and not at the 80 commits one by one.

</details>

## 10.6 Working in a team

### Short or long?

How long should a branch live? In 2010, Vincent Driessen described a model with two permanent branches, one for finished versions and one for development. From them grow others that live for a while: for features, for preparing a version, and for urgent repairs [4]. Under the name git-flow, it spread into thousands of teams. Ten years later, he added a note himself. For a web application that is delivered all the time, he now recommends something simpler. His model fits software of which several versions live in the world at the same time.

The other way is **trunk-based development**. Everybody merges into one branch, the trunk, at least once a day. Work that is not finished is there, but switched off (Chapter 26).

<figure>
<img src="../figures/fig10-8.svg" width="680" alt="Above: two branches live for weeks and meet once, with a large merge at the end. Below: the same work in small pieces, merged every day.">
<figcaption><b>Figure 10.8</b> The same work with long and with short branches. What is not yet merged is a risk that nobody has tested. Long branches collect it, short ones pay it back every day.</figcaption>
</figure>

**Evidence: weak.** In the yearly surveys of the group DORA, teams with good results more often have three or fewer active branches, and merge at least once a day [5]. These are answers to questions, and the same teams also do much else that helps. The reason behind it is easy to follow, though. Two changes that meet after one day are small.

Google goes to the end of this road. Nearly all its programs are in *one* repository with one trunk. In 2015, these were about two billion lines, and people and programs made about 40,000 changes on each working day [6]. Whoever changes a function also changes all its callers, in one commit. It needs tools of its own, since Git was not made for this size. Most open projects do the opposite: one repository for each project, and a version number between them (Chapter 25).

### From locked files to Git

<figure>
<img src="../figures/fig10-9.svg" width="680" alt="Timeline: 1972 SCCS, lock a file; 1982 RCS; 1990 CVS, a server merges; 2000 Subversion, whole commits; 2005 Git and Mercurial, everyone has all; 2008 GitHub; 2017 a collision for SHA-1.">
<figcaption><b>Figure 10.9</b> Fifty years. First, files were locked, so that nobody could meet. Then a server merged. Since 2005, every computer has the whole history.</figcaption>
</figure>

In 1972, Marc Rochkind at Bell Labs wrote SCCS, which kept the changes of single files. Whoever wanted to change a file had to lock it. CVS let people work at the same time, and merged. Subversion, from 2000, made a commit of many files one step. In all of these, the history lived in one place.

The Linux kernel had another problem. Hundreds of people sent changes by email to one person. From 2002 on, the project used a commercial system, BitKeeper. In 2005, its free use ended after a dispute, and Linus Torvalds wrote Git within a few weeks [7]. The goals are visible in what you have seen: fast, thousands of branches at the same time, no central server, and safe against changes of old content.

The last one has become weaker. In 2017, a group showed two different PDF files with the same SHA-1 [8]. Git recognizes files that were made by this attack. For new repositories, it can use SHA-256, and its developers plan to make this the default in version 3.0 [9]. `git init --object-format=sha256` does it today, but not every tool can read the result.

### What a machine may do here

Agents work with Git all the time, and it is the best protection that you have against their mistakes. Commit before you let one begin, and note the hash. Better still, give it a folder of its own: `git worktree add ../try -b try` makes a second one with its own branch. Afterward, `git add -A` and `git diff --staged HASH` show what it did, with new files, and also what it has committed itself. `git reset --hard HASH` then takes this back. It takes back *everything* since then, also what you have changed yourself. Files that `.gitignore` names appear in neither of the two. `git status --ignored` lists them.

Several agents at the same time need several working folders. `git worktree add ../slot-gap gap` makes a second folder for the branch `gap`, with the same history. But two agents that both pass their tests are Tomas and Mina on that Monday, only faster and without a talk at lunch. So merge them one after the other, and run all tests after each.

Agents write good descriptions of *what* a commit does. The reason they can only guess, unless you have told them. And some commands do not belong into their hands without a question: a forced push, `git reset --hard` with unsaved work, `git clean`, and everything that removes branches on the server. Forbid them in the settings of the tool, not only in a sentence of the prompt.

### Limits

Version control keeps text well. Pictures, large models, and office documents can be stored, but not merged. It also does not say whether a version is good, and it is no backup if there is only one copy. And it records what people committed. Why a way was *not* taken stands nowhere, unless somebody writes it down (Section 17.6).

## Summary

- A commit names a tree, its parents, the people, the time, and the reason. The name of each object is the hash of its content.
- A branch is a name that points to a commit. Commits are hard to lose, unsaved files are easy to lose.
- A merge compares both sides with their common base. A conflict means that both have changed the same place, or lines next to each other.
- A merge without a conflict can still be wrong. Test the merged version.
- One thought per commit, each one works, and the message says why. Do not rewrite what others have.
- Bisection finds a bad commit among 1,000 in 10 runs.

## Lab 10. Inside Git

You build Git's objects with your own C program, write your own bisection, and a merge. The real Git judges the first two parts. It takes about 120 minutes. Download [lab-10.zip](https://leorium.com/software-engineering/downloads/lab-10.zip) and run `sh run.sh`. 2 of 18 checks pass before you start.

1. **`mygit.c`** (60 minutes). Blobs, trees, commits. The hashes must be those of the real Git. A function for SHA-1 is there.
2. **`halve.sh`** (35 minutes). Find the first bad commit of 300 in at most 9 runs. Then survive commits that cannot be tested, and name all that may be the first bad one.
3. **`merge3.c`** (25 minutes). A three-way merge, line by line, with conflicts.

<details><summary>Hints</summary>

- A tree contains the hashes as 20 bytes, and not as 40 letters. A commit contains letters.
- The order in a tree: a folder `docs` counts as `docs/`. Where does this put it, compared with `docs.txt`?
- Part 2: `git rev-list GOOD..BAD` lists the commits after GOOD, the newest first. BAD is already known to be bad, so it needs no test.
- Part 3: write the table of Section 10.2 as `if` and `else`.

</details>

## Quiz 10

Work on paper. Plan 60 minutes.

1. A project has 100 files in 10 folders, all folders directly in the main one. You change one line in one file and commit. How many new objects are there, and of which kind?
2. Why can nobody change the message of an old commit without anyone noticing? Follow the hashes.
3. **Do it by hand.** Base: lines `1 2 3 4 5`. Ours: `1 X 3 4 5`. Theirs: `1 2 3 Y 5`. Then the same with theirs `1 Z 3 4 5`. Give both results.
4. **Calculate.** Between a good and a bad commit lie 700 candidates. How many runs does a bisection need at most? Now each commit fails to compile with a chance of 1 in 10. About how many runs, and what may the answer look like?
5. **Find the flaw.** "Both branches are green, and Git reports no conflict. So the merge is safe."
6. **Find the flaw.** "I removed the password in the next commit, so the repository is clean."
7. Tomas changes `int length` from minutes to hours in a function. Name two ways to do this so that a merge with old calls does not go unnoticed.
8. A colleague has done `git reset --hard HEAD~3` and is close to tears. What do you ask, and what do you type?
9. **Compare.** Merge or rebase, for a branch (a) of your own with five commits, not published, (b) shared by four people? Give the reasons.
10. **Judge.** "In the survey, teams with short branches deliver better. So we forbid branches that are older than one day." What is right, and what does not follow?
11. **Design.** Your test needs 40 minutes and gives a wrong "bad" in 1 of 20 cases. 1,000 commits. Plan the search.
12. **Refute or defend.** "The history must show what really happened. So nobody may ever rewrite commits."

<details><summary>Answers</summary>

1. Four: a blob for the file, a tree for its folder, a tree for the main folder, and the commit. All other blobs and trees are shared.

2. The message is part of the content of the commit, so its hash changes. The next commit contains this hash as its parent, so its own hash changes, and so on up to the newest. Everyone who has the old hash of the newest commit sees the difference.

3. First: `1 X 3 Y 5`. Each side has changed another line. Second: a conflict in line 2, X against Z. The lines 1, 3, 4, and 5 are clear.

4. 2⁹ = 512 < 700 ≤ 1,024 = 2¹⁰, so 10. One in ten cannot be tested, so about one more run. If broken commits stand directly before the first bad one, the answer is a small group: "one of these".

5. Git compares lines, not meanings. One side may have changed the meaning of something that the other side newly uses. Run the tests on the merged version. Even they find it only if a test covers the new use.

6. The old commit still contains it, in every copy. Change the password. Then you can also remove it from the history, which rewrites all later commits.

7. Give the function a new name (`first_gap_hours`), so that old calls do not compile. Or give the length a type of its own, for example a struct with one member, so that a plain number is refused. A new order of the parameters alone would not help.

8. Ask: "Was everything committed? Has anything else run since then?" If it was committed: `git reflog`, find the hash before the reset, `git branch rescue HASH`. Changes that were never committed and never added are gone. What was added with `git add` can still be found as a blob with `git fsck --lost-found`.

9. (a) Rebase is fine: nobody has the old commits, the line is easy to read, and you can still clean up. Run the tests again. (b) Merge: after a rebase, all four would have to repair their copies, and old commits come back.

10. Right: what is merged early meets early, and large merges are risky. It does not follow that the short branches are the *cause*. Such teams also have good tests and small tasks. A rule without them only leads to unfinished work in the trunk. Begin with what makes short branches possible.

11. A bisection needs 10 runs. A wrong "bad" sends it into the older half, and the chance that at least one of up to 10 answers is wrong is large. So repeat a "bad" result: only two in a row count (1/400 for a wrong one, if the two runs have nothing to do with each other). A "good" can be trusted here. That is at most 20 runs of 40 minutes, about 13 hours, so one night. Better first: use Chapter 9 to make the test shorter. At the end, test the found commit and its parent several times.

12. Defend in part. Published history is a promise, since others build on it. But an unpublished branch with "try again" and "now really" helps nobody. To order it before others see it is like the clean copy of a letter. The important thing is that every commit that remains was tested in this form.

If you missed question 1 or 2, reread Section 10.1. For 3 and 9, reread 10.2 and 10.4; for 5 and 7, 10.3; for 6, 8, and 12, 10.4; for 4 and 11, 10.5; for 10, 10.6.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| commit | 提交 | merge base | 合併基準 |
| hash function | 雜湊函式 | three-way merge | 三方合併 |
| tree, blob | 樹物件、資料物件 | conflict | 衝突 |
| index, staging area | 暫存區 | semantic conflict | 語意衝突 |
| branch | 分支 | bisection | 二分搜尋 |
| rebase | 重定基底 | trunk-based development | 主幹開發 |

## References

1. Caius Brindescu, Iftekhar Ahmed, Carlos Jensen, and Anita Sarma, ["An Empirical Investigation into Merge Conflicts and Their Effect on Software Quality"](https://doi.org/10.1007/s10664-019-09735-4), *Empirical Software Engineering* 25, 2020.
2. Bowen Shen, Muhammad Ali Gulzar, Fei He, and Na Meng, ["A Characterization Study of Merge Conflicts in Java Projects"](https://people.cs.vt.edu/~gulzar/assets/pdf/tosem22_merge.pdf), *ACM TOSEM*, 2022.
3. The Linux kernel documentation, ["Submitting Patches"](https://docs.kernel.org/process/submitting-patches.html), read in December 2026.
4. Vincent Driessen, ["A Successful Git Branching Model"](https://nvie.com/posts/a-successful-git-branching-model/), 2010, with a note from 2020.
5. DORA, ["Trunk-Based Development"](https://dora.dev/capabilities/trunk-based-development/), read in December 2026.
6. Rachel Potvin and Josh Levenberg, ["Why Google Stores Billions of Lines of Code in a Single Repository"](https://research.google/pubs/why-google-stores-billions-of-lines-of-code-in-a-single-repository/), *Communications of the ACM* 59(7), 2016.
7. Scott Chacon and Ben Straub, *Pro Git*, 2nd edition, 2014, ["A Short History of Git"](https://git-scm.com/book/en/v2/Getting-Started-A-Short-History-of-Git).
8. Marc Stevens, Elie Bursztein, Pierre Karpman, Ange Albertini, and Yarik Markov, ["The First Collision for Full SHA-1"](https://eprint.iacr.org/2017/190), *CRYPTO*, 2017.
9. The Git project, ["BreakingChanges"](https://git-scm.com/docs/BreakingChanges), read in December 2026.
