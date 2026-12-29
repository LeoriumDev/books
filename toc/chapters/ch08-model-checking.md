# Chapter 8. Infinite words and model checking

Two programs share one printer. Each of them asks for it, uses it, and gives it back. A few lines of code should make sure that they never print at the same time, and that nobody waits forever.

You test the code for an hour, and everything works. But two programs can mix their steps in very many ways, and you have seen only a few. The dangerous mixture comes perhaps once in a year. And "nobody waits forever" cannot be seen in *any* test, because every test ends.

This chapter treats such programs with automata. The system has finitely many states, so all its runs together form a graph. The runs do not end, so we need automata that read words without an end. With them, a program can search the graph for an endless bad run, and it either shows you one, or proves that there is none. This is called **model checking**.

By the end of the chapter you should be able to:

- find the flaw in a small lock, and say which kind of flaw it is;
- write an automaton for infinite words, and say why some of them must guess;
- find out in linear time whether a finite graph has an endless walk that is bad;
- write a wish such as "whoever waits gets in" as a formula, and turn it into an automaton;
- prove that these automata are closed under complement;
- say what model checking proves, and what it does not.

You need Chapters 4 to 6, and graphs from Chapter 3.

## 8.1 One door, two processes

We call the two programs **processes** 0 and 1, and the printer is a room. A process is at one of four places in its code:

- **work**: it does something else, as long as it likes, perhaps forever;
- **try** and **wait**: it wants to go in, and executes the code of the lock;
- **in**: it is inside. It stays only for a while, and leaves.

Here are five locks. They are written for process `i`, and `o` is the other one. All variables are 0 at the start. A `while` loop with an empty body looks at the variables again and again.

| | lock | on leaving |
|---|---|---|
| 1: look, then set | `while (flag[o]) { }`  `flag[i] = 1;` | `flag[i] = 0;` |
| 2: set, then look | `flag[i] = 1;`  `while (flag[o]) { }` | `flag[i] = 0;` |
| 3: take turns | `while (turn != i) { }` | `turn = o;` |
| 4: be polite | `flag[i] = 1;`  if `flag[o]` is 1: `flag[i] = 0;` and begin again | `flag[i] = 0;` |
| 5: Peterson | `flag[i] = 1;`  `turn = o;`  `while (flag[o] && turn == o) { }` | `flag[i] = 0;` |

The processes make their steps one after the other, in any order. Nobody can say how fast they are. One step is one line of the lock: it looks at the variables, or writes. (Lock 4 looks and takes back its flag in one step, and lock 5 looks at both variables in one step. If one divides these steps, there are more states, but all the answers below stay the same. That real processors and compilers keep the order of the steps is an assumption, too. We come back to it in Section 8.4.)

Think about each lock for a minute before you go on. Four of them are wrong.

**Lock 1 lets both in.**

<figure>
<img src="../figures/fig08-1.svg" width="680" alt="Six steps of lock 1. Both processes look before either of them has set its flag. After step 6, both are inside.">
<figcaption><b>Figure 8.1</b> Lock 1. Six steps are enough, and no shorter run does it. A test finds this only if the second process looks in the short time between the look and the write of the first one.</figcaption>
</figure>

**Lock 2 gets stuck.** Now we look at *all* runs, not at one. A **state** of the system says where each process is, and which values the variables have. For lock 2, the places tell us the flags, so there are at most 4 × 4 states.

<figure>
<img src="../figures/fig08-2.svg" width="680" alt="All 15 states of lock 2 with their arrows. The state in which both have set their flags has no arrow to another state.">
<figcaption><b>Figure 8.2</b> All 15 states of lock 2 that can be reached. Rows: the place of process 0. Columns: the place of process 1. The state "both inside" is not among them. But if both set their flags before either of them looks, each waits for the other forever.</figcaption>
</figure>

A picture of this kind is a proof. It contains *every* state that can be reached, and "both inside" is not there. So lock 2 never lets both in. This is something that no number of tests could show.

A state from which nobody gets in any more is called a **deadlock**.

**Locks 3 and 4 let somebody wait forever.** In lock 3, process 0 goes in and out, and then it is the turn of process 1. If process 1 never wants to go in again, process 0 waits forever. In lock 4, nobody is ever stuck. But process 0 can have bad luck again and again:

<figure>
<img src="../figures/fig08-7.svg" width="680" alt="An endless wait in lock 4. Process 0 sets its flag, process 1 sets its flag, process 0 takes its flag back, and process 1 goes inside. Then all begins again.">
<figcaption><b>Figure 8.3</b> Lock 4. The gray column is the first column again. First, process 0 wants to go in. After this, the run consists of these six steps, repeated forever.</figcaption>
</figure>

**Lock 5** was published by Gary Peterson in 1981 [1]. We will see that it has none of these flaws.

There are two kinds of wishes here. "Never both inside" is a **safety** property: something bad never happens. If it is broken, there is a moment at which one sees it. "Whoever waits gets in at some time" is a **liveness** property: something good happens at some time. If it is broken, one never sees it in a finite time, because the good thing could still come. For the second kind, we must speak about whole infinite runs.

| lock | states | both inside | deadlock | endless wait |
|---|---|---|---|---|
| 1 | 16 | after 6 steps | no | yes |
| 2 | 15 | never | yes | yes |
| 3 | 24 | never | no | yes |
| 4 | 15 | never | no | yes |
| 5 | 20 | never | no | **no** |

(Counted by a program. A state consists of the two places and, for locks 3 and 5, `turn`. "Endless wait" means: process 0 waits forever, although both processes make steps again and again.)

### Check yourself

1. Lock 1 also allows an endless wait. Describe the run.
2. A friend repairs lock 2: "If both flags are set, process 0 goes first." Write this as code. Which flaw remains?
3. Is "a process that is inside leaves after at most 100 steps" a safety property or a liveness property?

<details><summary>Answers</summary>

1. Process 0 looks only when process 1 is inside. Process 1 goes in and out again and again, and each time it happens like this.
2. Process 0 uses lock 2 as it is. Process 1 gives way: `flag[1] = 1; while (flag[0]) { flag[1] = 0; while (flag[0]) { } flag[1] = 1; }`. Now they are never both inside, and there is no deadlock. But process 0 can go in and out again and again, and process 1 waits forever.
3. Safety. If it is broken, one sees it at step 101. A limit makes a liveness property a safety property. This is why "within 5 seconds" is easier to test than "at some time".

</details>

## 8.2 Automata for words without an end

A run of the lock is an infinite list of states. We write down for each state what is important in it. So a run becomes an infinite word.

<div class="thm" id="thm-8-1" data-status="definition" data-uses="4.1">

**Definition 8.1 (infinite word).** An **infinite word** over an alphabet Σ is an infinite list $`w_0w_1w_2\ldots`$ of symbols of Σ. For a word *u* and a non-empty word *v*, we write $`uv^\omega`$ for the infinite word *uvvv*... We call such a word a **lasso**.

</div>

The sign ω (omega) means "forever". For example, $`a(ba)^\omega`$ = *abababa*... Not every infinite word is a lasso: *abaabaaabaaaab*... with longer and longer groups is not.

An NFA accepts if it is in an accepting state *at the end*. Now there is no end. In 1960, Julius Richard Büchi proposed a simple replacement [2]: the automaton must come to an accepting state *again and again*.

<div class="thm" id="thm-8-2" data-status="definition" data-uses="5.1 8.1">

**Definition 8.2 (Büchi automaton).** A **Büchi automaton** consists of a finite set *Q* of states, an alphabet Σ, a set of start states, a set *F* of accepting states, and arrows, each from a state to a state and with a label from Σ. (There are no arrows with ε.)

A **run** on an infinite word $`w_0w_1w_2\ldots`$ is an infinite list $`q_0q_1q_2\ldots`$ of states such that $`q_0`$ is a start state, and for each *i* there is an arrow with the label $`w_i`$ from $`q_i`$ to $`q_{i+1}`$. The run is **accepting** if $`q_i`$ ∈ *F* for infinitely many *i*. The automaton accepts a word if there is an accepting run on it. It is **deterministic** if it has one start state, and for each state and each symbol exactly one arrow.

</div>

<figure>
<img src="../figures/fig08-3.svg" width="680" alt="Two automata. The first accepts the words with infinitely many a. The second guesses the moment after the last a.">
<figcaption><b>Figure 8.4</b> Two automata over {<i>a</i>, <i>b</i>}, each with a part of an accepting run. The left one is deterministic. The right one guesses at some moment: "there will be no more <i>a</i>." If the guess is wrong, the run dies at the next <i>a</i>. If the run lives forever, the guess was right.</figcaption>
</figure>

For finite words, Theorem 5.3 made every NFA deterministic. Here, this is impossible, and the right automaton of the figure is already an example.

<div class="thm" id="thm-8-3" data-status="proved" data-uses="8.2">

**Theorem 8.3 (guessing is needed).** No deterministic Büchi automaton accepts exactly the infinite words over {*a*, *b*} with only finitely many letters *a*.

</div>
<div class="proof">

*Idea.* The automaton must accept soon after each *a*, because this could be the last one. We use this against it.

1. Suppose that *D* is such an automaton. It must accept $`b^\omega`$. So its run visits an accepting state after some number $`k_1`$ ≥ 1 of letters *b*.
2. It must also accept $`b^{k_1}ab^\omega`$. *D* is deterministic, so the run begins as before. After $`b^{k_1}ab^{k_2}`$, for some $`k_2`$ ≥ 1, it is in an accepting state again.
3. It must accept $`b^{k_1}ab^{k_2}ab^\omega`$, and so on. In this way, we get numbers $`k_1, k_2, k_3, \ldots`$ such that *D* is in an accepting state after each of the words $`b^{k_1}`$, $`b^{k_1}ab^{k_2}`$, $`b^{k_1}ab^{k_2}ab^{k_3}`$, ...
4. All of these are beginnings of one infinite word $`b^{k_1}ab^{k_2}ab^{k_3}a\ldots`$ The run of *D* on it visits accepting states infinitely often. So *D* accepts it. But it contains infinitely many letters *a*. This is a contradiction.

</div>

So do not try to use the subset construction here. A set of states tells us that *some* run is in an accepting state now, but it can be a different run each time.

The left automaton of Figure 8.4 shows one more surprise. It is deterministic, and its complement is the language of Theorem 8.3. So exchanging accepting and other states does not work, not even for deterministic automata.

**Two wishes at once.** Suppose we want to say "infinitely often *a*, and infinitely often *b*". One acceptance set is not enough, at least not directly. The next theorem allows several, and we will need it three times.

<div class="thm" id="thm-8-4" data-status="proved" data-uses="8.2">

**Theorem 8.4 (several sets).** Let *A* be a Büchi automaton with *n* states, but with *k* ≥ 1 sets $`F_0, \ldots, F_{k-1}`$ in place of *F*. A run is accepting if it visits *each* of the sets infinitely often. Then there is an ordinary Büchi automaton with *kn* states that accepts the same words.

</div>
<div class="proof">

*Idea.* A pointer says for which set we wait. When it comes, we wait for the next one. (For *k* = 1, there is nothing to do: take *A* itself. So let *k* ≥ 2.)

1. The new states are the pairs (*q*, *i*) with a state *q* of *A* and 0 ≤ *i* < *k*. For each arrow from *q* to *p*, there is an arrow with the same label from (*q*, *i*) to (*p*, *j*). Here *j* = *i* if *q* is not in $`F_i`$. If *q* ∈ $`F_i`$, then *j* is *i* + 1, or 0 if *i* = *k* − 1.
2. The start states are the pairs (*q*, 0) with a start state *q*. The accepting states are the pairs (*q*, 0) with *q* ∈ $`F_0`$.
3. Each run of *A* gives exactly one run of the new automaton: the pointers follow from the states.
4. If a run of *A* visits each set infinitely often, then the pointer never stays at one place forever. So it goes around infinitely often, and each time it leaves 0 at an accepting state (*q*, 0).
5. If the new run visits accepting states infinitely often, then the pointer leaves 0 infinitely often. Between two such moments, it goes once around. So it leaves every *i* infinitely often, and each time the state of *A* is in $`F_i`$.

</div>

<div class="thm" id="thm-8-5" data-status="proved" data-uses="4.7 8.4">

**Theorem 8.5 (union and intersection).** Let *A* and *B* be Büchi automata with *n* and *m* states over the same alphabet. There is one with *n* + *m* states that accepts the words that *A* or *B* accepts, and one with 2*nm* states for the words that both accept.

</div>
<div class="proof">

1. *Union.* Put both automata next to each other, with all start states and all accepting states. A run stays in one of the two parts.
2. *Intersection.* Take pairs (*p*, *q*) of states, as in the product construction of Theorem 4.7: there is an arrow from (*p*, *q*) to (*p*′, *q*′) if *A* has one from *p* to *p*′ and *B* has one from *q* to *q*′, all with the same label. The start states are the pairs of start states. A run of this automaton is a run of *A* and a run of *B* on the same word.
3. Use two sets: $`F_0`$ contains the pairs with an accepting *p*, and $`F_1`$ the pairs with an accepting *q*. Now use Theorem 8.4.

</div>

Why did we not simply take the pairs in which *both* states are accepting? For finite words, this was right. Here it is wrong:

<figure>
<img src="../figures/fig08-4.svg" width="680" alt="Two automata with two states each on the word aaaa. Each one accepts. But they are never in their accepting states at the same time. A pointer that waits for one after the other works.">
<figcaption><b>Figure 8.5</b> Two automata with two states that change their state with each letter. Both accept <i>aaaa</i>... Only the pointer notices it.</figcaption>
</figure>

### Check yourself

1. Give a Büchi automaton for: "after every *a*, there is a *b* at some later time", over {*a*, *b*, *c*}. Is yours deterministic?
2. Which words does the right automaton of Figure 8.4 accept if one makes state 0 the accepting one?
3. Read the *left* automaton of Figure 8.4 as an NFA for finite words. Which language is it?

<details><summary>Answers</summary>

1. State 0: nothing is open. State 1: an *a* waits for its *b*. *a* leads to 1, *b* leads to 0, and *c* changes nothing. 0 is accepting. A run that is in state 1 forever from some time on has an *a* without a later *b*. It is deterministic.
2. All infinite words: the run can stay in state 0 forever.
3. The words that end with *a*. An infinite word is accepted if infinitely many of its beginnings are in this language. This is true for all *deterministic* Büchi automata.

</details>

## 8.3 Is there an accepting run?

Now to the main question for a program. Given a Büchi automaton: does it accept *any* word? For a finite automaton, one searches for a way from the start to an accepting state. Here, one also needs a way back.

<div class="thm" id="thm-8-6" data-status="proved" data-uses="8.2">

**Theorem 8.6 (emptiness).** A Büchi automaton with *n* states accepts some word if and only if some accepting state *f* can be reached from a start state, and also from itself by a walk with at least one arrow. In this case, it accepts a lasso $`uv^\omega`$ with |*u*| ≤ *n* − 1 and 1 ≤ |*v*| ≤ *n*.

</div>
<div class="proof">

1. Take an accepting run. It visits *F* infinitely often, and *F* is finite. So one state *f* ∈ *F* appears infinitely often. The part of the run up to the first *f* is a walk from a start state to *f*, and the part between two visits is a walk from *f* to *f*.
2. For the other direction, take a *shortest* walk from a start state to *f*, and call its labels *u*. No state appears twice in it, so it has at most *n* − 1 arrows. Take a shortest walk with at least one arrow from *f* to *f*, and call its labels *v*. No state except *f* appears twice in it, so it has at most *n* arrows. The run that goes along *u* and then around *v* forever visits *f* infinitely often.

</div>

<figure>
<img src="../figures/fig08-5.svg" width="680" alt="The shape of a lasso: a walk u from the start to a vertex, and a cycle v through an accepting state.">
<figcaption><b>Figure 8.6</b> Every bad run that a model checker reports has this form. It is infinite, but it can be printed. (Here <i>u</i> ends where the cycle begins. One can also cut it at <i>f</i>, as in the theorem.)</figcaption>
</figure>

This theorem has a remarkable consequence. If a finite system can do something bad forever, it can do so in a *periodic* way. So the bad run can be shown to a person.

**A search in linear time.** For each accepting state *f*, one could search for a way back to *f*. With *n* states and *m* arrows, this takes about *n* × *m* steps. A real system has millions of states. We need something better. A clever pair of depth-first searches, first published in 1990, does it with two bits for each state [3].

*Depth-first search* goes forward from a vertex as long as it finds new vertices, and then goes back one step. We say that a vertex is **finished** when all its arrows have been handled.

```c
void outer(int v) {
    seen_outer[v] = 1;
    for (each arrow from v to w) if (!seen_outer[w]) outer(w);
    if (good[v]) inner(v, v);                  /* v is finished */
}
void inner(int x, int f) {                     /* look for a way back to f */
    seen_inner[x] = 1;
    for (each arrow from x to y) {
        if (y == f) report a cycle through f, and stop everything;
        if (!seen_inner[y]) inner(y, f);
    }
}
```

The inner searches *share* their marks. A vertex that one of them has seen is never visited by another. This makes the method fast. But is it right? If the marks of one search hide a cycle from the next one, we miss it. It depends on the order.

<figure>
<img src="../figures/fig08-6.svg" width="680" alt="Three vertices. s is accepting, m is not, and t is accepting. There is a cycle m, t. If the inner search from s starts too early, it marks m and t, and the later search from t finds nothing.">
<figcaption><b>Figure 8.7</b> The same graph with two orders. The marks of the search from <i>s</i> may hide a cycle. The marks of a search from a vertex that is finished <i>earlier</i> never do.</figcaption>
</figure>

<div class="thm" id="thm-8-7" data-status="proved" data-uses="8.6">

**Theorem 8.7 (nested search; Courcoubetis, Vardi, Wolper, and Yannakakis).** Call `outer(start)` for a finite graph in which some vertices are good. It reports a cycle if and only if some good vertex can be reached from the start and lies on a cycle. Until it ends, it handles each arrow at most twice.

</div>
<div class="proof">

*Idea.* Suppose that marks hide a cycle. Then there would have been another cycle, earlier, that was also missed.

1. If a cycle through *f* is reported, there is one, and *f* was reached from the start. For steps 2 to 7, we want to show the other direction.
2. Suppose that there are reachable good vertices on cycles, but nothing is reported. Then `outer` finishes all reachable vertices. Let *f* be the good vertex on a cycle that is finished *first* among all of these.
3. Take a cycle through *f*. When `inner(f, f)` begins, some vertex *t* ≠ *f* of this cycle must already have the inner mark. Otherwise, the search would mark the vertices of the cycle one after another, come to the last one, see its arrow to *f*, and report.
4. *t* got its mark in the search from a good vertex *g*, which was finished before *f*. So there is a walk from *g* to *t*, and along the cycle from *t* to *f*.
5. Look at the moment when *g* is finished. Then *f* is not finished. Let *y* be the first vertex on the walk from *g* to *f* that is not finished at this moment. The vertex before *y* is finished, so its arrow to *y* was handled, and *y* was entered. So `outer(y)` has begun and has not ended.
6. At this moment, the calls of `outer` that have begun and not ended form a chain, in which each vertex has an arrow to the next. The last one is *g*. *y* is in this chain. So there is a walk from *y* to *g*.
7. Together, there is a walk from *g* to *y* and back to *g*. The shortest walk with at least one arrow from *g* to *g* is a cycle. So *g* is a good vertex on a cycle, and it is finished before *f*. This contradicts step 2.
8. *Each arrow at most twice.* `outer` is called only for vertices without the outer mark. `inner` calls itself only for vertices without the inner mark. So no vertex is entered twice in the same way, except perhaps by the first call `inner(v, v)`, which does not look at the mark. Suppose that *v* already has the inner mark at this moment. It got it from a good vertex *g* that was finished earlier, so there is a walk from *g* to *v*. As in steps 5 to 7, *g* lies on a cycle. But then some good vertex on a cycle was finished before *v*. Steps 3 to 7 show that the search from the *first* one of these reports a cycle. So the program had stopped before it came to *v*.

</div>

There is another good method: divide the graph into its *strongly connected components*, the largest groups of vertices that can all reach each other. Then look for a component with an arrow inside and a good vertex. Robert Tarjan's method does this in linear time, too. The nested search needs less memory for each state, and it has the bad run ready on its stack when it reports.

### Check yourself

1. The automaton has 1,000 states. Which is the longest lasso that you must consider to find out whether it accepts anything?
2. In step 5, why is *y* not equal to *g*?
3. Run `outer(s)` for the graph with the arrows *s* → *a*, *a* → *b*, *b* → *a*, *s* → *c*, *c* → *b*, where only *c* is good. Which vertices get the inner mark? What is reported?

<details><summary>Answers</summary>

1. |*u*| ≤ 999 and |*v*| ≤ 1,000.
2. *g* is finished at this moment. `inner(g, g)` is called right after its last arrow was handled.
3. *a* and *b* are finished without an inner search, because they are not good. Then *c* is finished, and `inner(c, c)` marks *c*, *b*, and *a*. Nothing is reported. There is a cycle, but no good vertex on it.

</details>

## 8.4 Checking a system

Now we put the pieces together.

<div class="thm" id="thm-8-8" data-status="definition" data-uses="8.2">

**Definition 8.8 (system).** A **system** has a finite set of states, a start state, and arrows between states. Each state has at least one arrow. Each state *s* has a **letter** ℓ(*s*) from an alphabet Σ, which says what is true in this state. A run of the system is an infinite walk $`s_0s_1s_2\ldots`$ from the start state. Its word is $`\ell(s_0)\ell(s_1)\ell(s_2)\ldots`$

</div>

If a program can stop, give its last state an arrow to itself. For the locks, the letter says: does process 0 wait, is process 0 inside, is process 1 inside, and which of them made the last step? So there are 16 letters.

Now we write an automaton for the **bad** runs, not for the good ones. For "both inside at some time", two states are enough. For the endless wait, one must be careful. This run of Peterson's lock is an endless wait, too:

> process 0: `flag[0] = 1;` and then process 1 works for itself forever, and process 0 never gets the processor.

It is not the fault of the lock. So we ask only for **fair** runs, in which each process makes steps again and again. A bad run is one in which, from some time on, process 0 waits forever, *and* both processes make steps infinitely often. This is a guess ("from now on"), and then a pointer as in Theorem 8.4. But here, who made the step is written in the letter, not in the state. So the pointer moves when it *reads* the right letter. The automaton has 4 states: before the guess, waiting for a step of process 0, waiting for a step of process 1, and both seen. You will build it in the lab.

<div class="thm" id="thm-8-9" data-status="proved" data-uses="8.6 8.7 8.8">

**Theorem 8.9 (model checking).** Let a system have *S* states and *T* arrows, and let *A* be a Büchi automaton with *n* states over its letters. The **product** is the graph with the vertices (*s*, *q*), in which an arrow leads from (*s*, *q*) to (*s*′, *q*′) if the system has an arrow from *s* to *s*′ and *A* has an arrow with the label ℓ(*s*) from *q* to *q*′.

The system has a run whose word *A* accepts if and only if, in the product, some (*s*, *f*) with *f* ∈ *F* lies on a cycle and can be reached from some (start, *q*) with a start state *q* of *A*. A program finds out in time proportional to (*S* + *T*) × *n*², if its tables give the next states directly. If there is such a run, the program gives one in the form of a lasso.

</div>
<div class="proof">

1. An infinite walk $`(s_0, q_0)(s_1, q_1)\ldots`$ in the product from a start pair is exactly a run of the system together with a run of *A* on its word: by the definition of the arrows, *A* reads $`\ell(s_i)`$ on the way from $`q_i`$ to $`q_{i+1}`$.
2. So there is a run of the system whose word *A* accepts if and only if there is an infinite walk in the product that visits vertices (*s*, *f*) with *f* ∈ *F* infinitely often. The proof of Theorem 8.6 did not use the labels. So this is the case if and only if such a vertex can be reached and lies on a cycle.
3. The product has *Sn* vertices and at most *Tn*² arrows. Add one new vertex with arrows to the start pairs, and use Theorem 8.7. When a cycle is reported, the chain of open calls of `outer` is the part *u*, and the chain of open calls of `inner` is the part *v*.

</div>

*If no bad run is found, there is none.* This is a proof for all infinitely many runs, by a finite search. For Peterson's lock, the search goes through at most 40 × 4 pairs (20 states, and who made the last step), and finds nothing. For locks 1 to 4, it gives an endless wait. You have seen the one of lock 4 in Figure 8.3.

**What is proved, and what is not.** The theorem speaks about the *system*, a model that somebody has written. Three gaps remain.

- *The model may be wrong.* On a real processor, the write `flag[0] = 1` may become visible to the other processor only after the next read. Then Peterson's lock fails. In C, the variables must be `_Atomic` and used with the ordinary operators, which forbids this. (The weaker forms, such as `memory_order_relaxed`, do not.) The model checker does not know it, unless the model says it.
- *The wish may be wrong or missing.* Nobody warns you about a property that you did not check.
- *The system may be too small.* A proof for two processes is no proof for three.

**The explosion.** The method is linear in the size of the graph. But the graph is huge. Peterson also gave a version of his lock for *n* processes, with *n* − 1 waiting rooms, in each of which one process is kept back. We counted its states:

<figure>
<img src="../figures/fig08-8.svg" width="680" alt="Reachable states of Peterson's lock for 2, 3, 4, and 5 processes: 20, 288, 4752, 88560.">
<figcaption><b>Figure 8.8</b> The code stays the same, and the graph explodes. With <i>n</i> processes that have <i>k</i> places each, there can be up to <i>k<sup>n</sup></i> combinations.</figcaption>
</figure>

This **state explosion** is the central problem of the field. Section "From idea to use" names the main weapons against it. Two of them are easy to say. First, do not build the graph before the search: calculate the next states only when you come to them, and stop at the first bad run. Second, store only one of many states that differ only in the order of independent steps.

### Check yourself

1. Why is it useful to describe the *bad* runs? What would one have to do with an automaton for the good runs?
2. Remove the fairness from the automaton for the endless wait. Which of the five locks now have a bad run?
3. A system has 10 variables of type `int` with 32 bits. How many states can it have? What does a model checker do about it?

<details><summary>Answers</summary>

1. We search for *one* run with a property, and this is what a search in a graph can do. With an automaton *A* for the good runs, we would have to ask whether *all* runs are accepted. For this, we would need an automaton for the complement of *A*. Section 8.6 shows that it exists, but it can be very large.
2. All five. In lock 5, process 0 sets its flag, and then only process 1 makes steps, at **work**.
3. $`2^{320}`$. It cannot go through them. Often only few of them can be reached. Otherwise one makes the model smaller, for example by keeping only whether a number is 0 or not, and then one must check that the bad runs of the small model are real.

</details>

## 8.5 A language for wishes

Automata are a good form for programs, but not for people. In 1977, Amir Pnueli proposed to write wishes about endless programs in a **temporal logic** [4]. The formulas look like those of Chapter 2, with some new words about time.

<div class="thm" id="thm-8-10" data-status="definition" data-uses="8.1">

**Definition 8.10 (temporal formula).** Let *P* be a finite set of **names**. Each letter is a subset of *P*: the names that are true at this moment. The formulas are the names, and with formulas *f* and *g* also `not` *f*, *f* `and` *g*, `next` *f*, and *f* `until` *g*.

Let *w* = $`w_0w_1w_2\ldots`$ be an infinite word of such letters. We define when a formula is true **at position** *i* of *w*:

- a name *p*: if *p* ∈ $`w_i`$;
- `not` *f*: if *f* is not true at *i*; and *f* `and` *g*: if both are true at *i*;
- `next` *f*: if *f* is true at *i* + 1;
- *f* `until` *g*: if there is a *j* ≥ *i* such that *g* is true at *j*, and *f* is true at all positions from *i* to *j* − 1.

The formula is true for *w* if it is true at position 0.

</div>

Note that *f* `until` *g* contains a promise: *g* must really come. Two short forms are used all the time:

- `eventually` *f* means *true* `until` *f*: at some time, now or later, *f* is true. (For *true*, take any formula that always holds.)
- `always` *f* means `not eventually not` *f*: from now on, *f* is true at all times.

So "never both inside" is `always not (in0 and in1)`. "Whoever waits gets in" is `always (wait0 implies eventually in0)`, where *f* `implies` *g* is short for `not` (*f* `and not` *g*). (And *f* `or` *g* is short for `not` (`not` *f* `and not` *g*).) And "process 0 makes steps again and again" is `always eventually step0`: at each time, there is still a later step. The words `eventually always` *f* mean something else: from some time on, *f* stays true.

Now we need a machine that turns a formula into an automaton.

<div class="thm" id="thm-8-11" data-status="proved" data-uses="8.4 8.10">

**Theorem 8.11 (from formulas to automata; Vardi and Wolper).** Let *f* be a formula with *k* different subformulas (*f* itself is one of them), and let *u* of them have the form *g* `until` *h*. There is a Büchi automaton with at most max(1, *u*) × $`2^k`$ states that accepts exactly the infinite words for which *f* is true.

</div>
<div class="proof">

*Idea.* At each position, the automaton guesses which subformulas are true. Each guess can be checked against the letter and against the next guess. Only the promise in `until` needs the accepting sets.

1. A **guess** is a set *s* of subformulas of *f* with the following properties. For each subformula of the form `not` *g*: it is in *s* if and only if *g* is not in *s*. For each subformula of the form *g* `and` *h*: it is in *s* if and only if *g* and *h* are in *s*. There are at most $`2^k`$ guesses. They are the states.
2. There is an arrow with the letter *a* from *s* to *s*′ if:

    - for each name *p* in *f*: *p* ∈ *s* if and only if *p* ∈ *a*;
    - for each subformula `next` *g*: it is in *s* if and only if *g* ∈ *s*′;
    - for each subformula *g* `until` *h*: it is in *s* if and only if *h* ∈ *s*, or both *g* ∈ *s* and (*g* `until` *h*) ∈ *s*′.

3. The start states are the guesses that contain *f*. For each subformula *g* `until` *h*, there is one accepting set. It contains the guesses *s* with (*g* `until` *h*) ∉ *s* or *h* ∈ *s*. (If there is no such subformula, all states are accepting.) By Theorem 8.4, we get an ordinary automaton with the promised number of states.
4. *If f is true for w, then w is accepted.* Let $`s_i`$ be the set of all subformulas that are *really* true at position *i*. These are guesses, $`s_0`$ contains *f*, and the conditions for the arrows hold. (For `until`: *g* `until` *h* is true at *i* if and only if *h* is true now, or *g* is true now and *g* `until` *h* is true at *i* + 1.) Suppose the set for *g* `until` *h* were visited only finitely often. Then from some position on, *g* `until` *h* would always be true and *h* never. This is impossible by the definition.
5. *If w is accepted, then f is true for w.* Let $`s_0s_1s_2\ldots`$ be an accepting run. We show for every subformula *g* and every *i*: *g* ∈ $`s_i`$ if and only if *g* is true at position *i*. We use induction on the length of *g*. For names, `not`, `and`, and `next`, it follows from the conditions in steps 1 and 2.
6. *The case g* `until` *h, one direction.* Let it be true at *i*. Then *h* is true at some *j* ≥ *i*, and *g* at *i*, ..., *j* − 1. By induction, *h* ∈ $`s_j`$, so (*g* `until` *h*) ∈ $`s_j`$ by the condition in step 2. Because *g* ∈ $`s_{j-1}`$, it is also in $`s_{j-1}`$, and so on, back to $`s_i`$.
7. *The other direction.* Let (*g* `until` *h*) ∈ $`s_i`$. By the condition, either *h* ∈ $`s_i`$, or *g* ∈ $`s_i`$ and (*g* `until` *h*) ∈ $`s_{i+1}`$. Continue in this way. If at some *j* the first case appears, then *h* is true at *j* and *g* at all positions from *i* to *j* − 1, by induction. So *g* `until` *h* is true at *i*. If the first case never appears, then from *i* on, *g* `until` *h* is in all guesses and *h* in none. Then the run visits the accepting set of this subformula only finitely often, a contradiction.
8. $`s_0`$ contains *f*. So *f* is true at position 0.

</div>

<figure>
<img src="../figures/fig08-9.svg" width="680" alt="A word and the true guesses for the formula p until q. At the end, p is true forever but q never comes, so the formula is false there.">
<figcaption><b>Figure 8.9</b> Why step 7 needs the accepting sets. The wrong guess in the last row passes every local check. It says at each position: "<i>q</i> will come, but later." For the word {<i>p</i>}{<i>p</i>}{<i>p</i>}..., an automaton without the accepting sets could begin with this guess. Then it would accept a word for which the formula is false.</figcaption>
</figure>

**How one uses it.** To check a system against a formula *f*, build the automaton for `not` *f*. Then use Theorem 8.9. So we never need a complement of an automaton: the complement of a *formula* is one word longer.

**The price.** The time is proportional to the size of the system, but exponential in the length of the formula. Formulas are short, so in practice the system is the problem. In 1985, Prasad Sistla and Edmund Clarke showed that an exponential growth in the formula is hard to avoid: the problem is as hard as every problem that can be solved with polynomial memory [5]. (This class is the topic of Chapter 25.)

**What formulas cannot say.** The other direction of Theorem 8.11 is false. "*p* is true at every even position" (0, 2, 4, ...) needs an automaton with two states, but no temporal formula says it. Pierre Wolper proved this in 1981 [15]. (We do not prove it here.) So automata are the stronger language, and some tools have added signs for such wishes.

**Two kinds of fairness.** Say `ready` when a process could make a step, and `step` when it makes one.

- *Weak fairness:* `eventually always ready implies always eventually step`. Who could go on *without a break* from some time on will go on.
- *Strong fairness:* `always eventually ready implies always eventually step`. It is enough to be ready *again and again*, with breaks.

An ordinary scheduler gives weak fairness. In lock 4, process 0 is always able to make its next step, so weak fairness does not help it. A message that can be lost needs strong fairness: if it is sent again and again, then it arrives again and again.

**Safety, exactly.** A property is a **safety property** if every infinite word that breaks it has a finite beginning after which nothing can repair it: every infinite word with this beginning breaks the property. So `always not (in0 and in1)` is one. But *p* `until` *q* is none. {*p*}{*p*}{*p*}... breaks it, and after each finite beginning, *q* could still come. This is why a safety property needs only an ordinary search, or a test while the program runs.

**Table 8.1** The words in this book, and in other books and tools.

| here | elsewhere |
|---|---|
| never both inside; the room | *mutual exclusion*; the *critical section* |
| waiting forever although others go on | *starvation* |
| temporal logic of Definition 8.10 | *LTL* (linear temporal logic) |
| `next` *f*, `eventually` *f*, `always` *f*, *f* `until` *g* | X *f*, F *f*, G *f*, *f* U *g*; also $`\bigcirc f`$, $`\Diamond f`$, $`\Box f`$ |
| automaton with several accepting sets (Theorem 8.4) | *generalized Büchi automaton* |
| model checking with states one by one, or with sets as formulas | *explicit-state*, or *symbolic* model checking |
| all that needs polynomial memory (Chapter 25) | PSPACE |

### Check yourself

1. Say in simple words, and give a lasso for which it is false: (a) `always (ask implies next answer)`, (b) `eventually always quiet`, (c) `(not open) until key`.
2. What is the difference between `always eventually p` and `eventually always p`? Which one is stronger?
3. How many guesses are there for *p* `until` *q*, and how many of them can have an arrow to somewhere?
4. Is it a safety property? (a) "*q* is false at the first five positions"; (b) `always (ask implies next answer)`; (c) `always (ask implies eventually answer)`.

<details><summary>Answers</summary>

1. (a) After every question, the answer comes at the next moment. False for {ask}{}{}... (b) From some time on, it is quiet forever. False for ({quiet}{})$`^\omega`$. (c) The key comes at some time, and before that, nothing is open. False for {}$`^\omega`$, because the key never comes, and for {open}{key}...
2. The first says that *p* is true infinitely often, the second that it is false only finitely often. The second one is stronger.
3. Three subformulas, so 8 guesses. With *q* ∈ *s*, the formula must be in *s*, and without *p* and *q*, it must not be in *s*. This leaves: *q* with or without *p* (2 guesses, with the formula), *p* without *q* (2 guesses), and neither (1 guess). So 5.
4. (a) Yes: the beginning up to the first *q* cannot be repaired. (b) Yes: the two positions `ask` and then no `answer`. (c) No. In {ask}{}{}{}..., the answer could still come after each finite beginning.

</details>

## 8.6 What these automata can say

Regular languages had three descriptions: automata, expressions, and futures. For infinite words, there is also a second description. With it, we can prove Theorem 8.13.

For a language *V* of non-empty words, let $`V^\omega`$ be the set of all infinite words $`v_1v_2v_3\ldots`$ with all $`v_i`$ ∈ *V*. For a language *U*, let $`UV^\omega`$ be the set of all $`uv_1v_2v_3\ldots`$ with *u* ∈ *U*. The $`v_i`$ can all be different.

<div class="thm" id="thm-8-12" data-status="proved" data-uses="4.7 5.2 5.3 8.2 8.5 8.6">

**Theorem 8.12 (Büchi).** A set of infinite words is accepted by a Büchi automaton if and only if it is a finite union of sets $`UV^\omega`$, where *U* and *V* are regular languages, and *V* does not contain ε.

</div>
<div class="proof">

1. *From an automaton to a union.* For a start state *q* and an accepting state *f*, let $`U_{qf}`$ be the language of all words that lead from *q* to *f*, and let $`V_f`$ be the language of all non-empty words that lead from *f* to *f*. Both are regular: they are recognized by the same graph as an NFA with other start and accepting states. (For $`V_f`$, take away ε, by Theorem 4.7.)
2. By the proof of Theorem 8.6, an accepting run comes to some *f* infinitely often. So its word is in $`U_{qf}V_f^\omega`$. The other way around, each word in $`U_{qf}V_f^\omega`$ has a run that visits *f* infinitely often. So the accepted words are the union of these sets over all *q* and *f*.
3. *From a union to an automaton.* By Theorem 8.5, one set $`UV^\omega`$ is enough. (For a union of no sets, take an automaton without accepting states.) Take DFAs for *U* and *V*, with different states. Add a new state *p*. It is the only accepting state, and it means "a word of *V* begins here".
4. Add the following arrows. Whenever the DFA of *U* has an arrow into an accepting state, add an arrow with the same label from the same state to *p*. Do the same for the DFA of *V*. For each symbol *a*, *p* has the same arrows as the start state of the DFA of *V*, including the new ones into *p*.
5. The start states are the start state of the DFA of *U*, and also *p*, if ε ∈ *U*.
6. A walk with at least one arrow from *p* to *p* that does not visit *p* in between reads exactly a word of *V*. And a walk from the start state of *U* to its first visit of *p* reads exactly a non-empty word of *U*. So a word has a run that visits *p* infinitely often if and only if it is in $`UV^\omega`$.

</div>

Now to the complement. Theorem 8.3 closed the usual way: we cannot make the automaton deterministic. Büchi found another one. He looked at finite words only by what they do to the automaton.

<div class="thm" id="thm-8-13" data-status="proved" data-uses="8.6 8.12">

**Theorem 8.13 (complement; Büchi).** For every Büchi automaton *A*, there is a Büchi automaton that accepts exactly the infinite words that *A* does not accept. A program can calculate it from *A*.

</div>
<div class="proof">

*Idea.* Divide the non-empty finite words into finitely many classes, such that *A* cannot see the difference between words of the same class. Every infinite word can be cut into pieces such that all pieces except the first are of one class. So *A* accepts either all words of this form or none.

1. *Classes.* For a non-empty word *x* and two states *p* and *q* of *A*, write down one of three marks: 0 if no walk from *p* to *q* reads *x*; 2 if some walk from *p* to *q* reads *x* and visits an accepting state *after its first arrow or later*; and 1 otherwise. All these marks together are the **profile** of *x*. With *n* states, there are at most $`3^{n^2}`$ profiles. Words with the same profile form a **class**.
2. *Classes are regular.* The profile of *xa* can be calculated from the profile of *x* and the symbol *a*: for *p* and *q*, look at all states *r* in the middle, and take the best combination. So a DFA whose states are the profiles, and one start state, recognizes the class. In the same way, the profile of *xy* depends only on the profiles of *x* and *y*.
3. *One infinite word.* Let *w* be an infinite word. For *i* < *j*, let the **color** of the pair (*i*, *j*) be the profile of the piece $`w_iw_{i+1}\ldots w_{j-1}`$. There are finitely many colors.
4. *There is an infinite set of positions such that all pairs from it have the same color.* (This is *Ramsey's theorem*.) Choose $`x_1`$ = 1. Infinitely many positions are larger, and there are finitely many colors. So there is a color $`c_1`$ such that infinitely many positions *j* > $`x_1`$ have the color $`c_1`$ with $`x_1`$. Keep only these. Let $`x_2`$ be the smallest of them. Again, some color $`c_2`$ appears with $`x_2`$ and infinitely many of the positions that we have kept. Keep only these, and so on.
5. So we get $`x_1 \lt x_2 \lt x_3 \lt \ldots`$, and the color of $`(x_i, x_j)`$ is $`c_i`$ for all *j* > *i*. Some color *c* appears infinitely often among the $`c_i`$. Take only the $`x_i`$ with $`c_i`$ = *c*. All pairs from this set have the color *c*.
6. Cut *w* at these positions. The first piece is not empty. Let *U* be its class. All other pieces are in the class *V* with the profile *c*. So *w* ∈ $`UV^\omega`$. This shows that every infinite word is in one of the finitely many sets $`UV^\omega`$ with classes *U* and *V*.
7. *All or none.* Let *w* = $`uv_1v_2\ldots`$ and *w*′ = $`u'v_1'v_2'\ldots`$ be in the same set $`UV^\omega`$, and let *A* accept *w*. Take an accepting run, and let $`q_0`$ be its first state, $`q_1`$ the one after *u*, $`q_2`$ the one after $`uv_1`$, and so on. *u*′ has the same profile as *u*, so there is a walk from $`q_0`$ to $`q_1`$ that reads *u*′. In the same way, there are walks from $`q_i`$ to $`q_{i+1}`$ that read $`v_i'`$, and if the run on $`v_i`$ visits an accepting state after its first arrow, we can choose a walk on $`v_i'`$ that does so, too. This happens for infinitely many *i*. So *A* accepts *w*′.
8. So the words that *A* does not accept are the union of those sets $`UV^\omega`$ that contain no accepted word. (There may be no such set, if *A* accepts everything.) By Theorem 8.12, a Büchi automaton accepts this union.
9. *A program can do it.* It calculates all profiles, starting with the single symbols and adding one symbol at a time, and keeps one word for each. For each pair of classes with words *u* and *v*, it tests whether *A* accepts $`uv^\omega`$, by the product with a small automaton for this one word and Theorem 8.6. Then it builds the automaton of Theorem 8.12.

</div>

<figure>
<img src="../figures/fig08-10.svg" width="680" alt="The word abaabbabaabab cut after every b that follows an a. Every block, and every union of neighboring blocks, belongs to the class of the words with an a that end with b.">
<figcaption><b>Figure 8.10</b> Step 6 for the right automaton of Figure 8.4. It has two states and could have up to 3<sup>4</sup> = 81 profiles, but only three appear. The word is cut such that all pieces are in the class <i>ab</i>. <i>A</i> does not accept (<i>ab</i>)<sup>ω</sup>, so it does not accept this word either.</figcaption>
</figure>

The number of classes is at most $`3^{n^2}`$, and it can really be $`2^{n^2}`$ or more: for example, if every set of arrows between the *n* states is a letter. This is far too much for practice. Shmuel Safra found a much better method in 1988, with about $`2^{cn\log n}`$ states for a constant *c* [6]. This is still a lot, but nobody can do much better: for some automata, every automaton for the complement needs about $`(0.76n)^n`$ states [16]. So the advice from Section 8.5 stays: describe the bad runs directly, or negate the formula.

Büchi did not think of programs. He used these automata to answer a question of logic: is there a method that decides the truth of all sentences about the natural numbers with "the next number" and "less than", if one may also say "for all sets of numbers"? There is one. Each formula becomes an automaton. "And", "or", and "there is a set" are easy with automata, and "not" needs Theorem 8.13.

### Check yourself

1. Write as a finite union of sets $`UV^\omega`$: (a) infinitely many *a*; (b) finitely many *a*; (c) all infinite words that begin with *ab*.
2. Where does the proof of Theorem 8.13 use that the profile has *three* marks and not two?
3. Give the profiles of *a* and of *b* for the right automaton of Figure 8.4.

<details><summary>Answers</summary>

1. With *U* and *V* as regular expressions: (a) *U* = ε and *V* = *b*\**a*. (b) *U* = (*a* | *b*)\* and *V* = *b*. (c) *U* = *ab* and *V* = *a* | *b*.
2. In step 7. We must know not only that a walk exists, but that one with an accepting state exists. Otherwise, the new run could avoid the accepting states.
3. For *a*: from 0 to 0 the mark 1, all others 0. For *b*: from 0 to 0 the mark 1, from 0 to 1 the mark 2, from 1 to 1 the mark 2, and from 1 to 0 the mark 0.

</details>

## From idea to use

**From logic to programs.** Büchi's automata of 1960 were a tool for logicians. In 1977, Pnueli brought temporal logic to programs [4]. At first, people wrote proofs by hand. In 1981 and 1982, two groups had the idea to let a program go through all states instead: Edmund Clarke and Allen Emerson [7], and Jean-Pierre Queille and Joseph Sifakis. Clarke, Emerson, and Sifakis received the Turing Award for 2007. From 1983 on, Pierre Wolper, Moshe Vardi, and Prasad Sistla brought the automata back, with the construction of Theorem 8.11 [8].

**SPIN.** Gerard Holzmann's program SPIN works exactly as this chapter does: it takes a system, turns a temporal formula into a Büchi automaton, builds the product during the search, and uses a nested depth-first search [9]. Around 2000, he and Margaret Smith used it at Bell Labs for the software of a new telephone switch, the PathStar. The model was taken from the C code by a program. The database had about 80 wishes, such as "whoever picks up the phone hears a dial tone, or hangs up again", and checking all of them took about 200 runs of the model checker [10].

**Fighting the explosion.** In 1990, a group around Clarke and Kenneth McMillan checked a system with more than $`10^{20}`$ states [11]. They did not store the states one by one. They stored *sets* of states as formulas, in a compressed form. Today, many tools for hardware ask a SAT solver whether there is a bad run with at most *k* steps (Chapter 22). Another weapon is to leave out states that differ only in the order of independent steps.

**Cloud systems.** Engineers at Amazon Web Services described in 2015 how they used the language TLA+ and its model checker for ten large systems [12]. One error needed a run with 35 steps to appear. TLA+ has temporal formulas with `always` and `eventually`. The article also contains an honest lesson about this chapter: for one system, the tool did not find an error in liveness, because nobody had asked for liveness.

**The Linux kernel.** Since version 6.17 of September 2025, the kernel can watch *itself* with temporal formulas [13]. One writes, for example, `always (RT imply not PAGEFAULT)`: a real-time task never causes a page fault. A program turns the formula into C code with a Büchi automaton, and the kernel follows it while it runs. The words are the ones that we used: `next`, `until`, `eventually`, `always`. Notice what this can do and what it cannot. It sees one finite part of one run. So it can report a broken safety property. It can never report that something will not happen "eventually".

**What is not used.** The complement of Theorem 8.13 is rarely calculated, for the reasons above. Peterson's lock itself is a classic example for teaching. Real locks use special instructions of the processor that look and write in *one* step. They repair lock 1.

## Summary

- A system with finitely many states is a graph. Its runs are infinite walks. Safety says that something bad never happens; liveness says that something good happens at some time.
- A Büchi automaton accepts an infinite word if a run visits accepting states infinitely often. Nondeterministic ones can do more than deterministic ones.
- For the intersection, a pointer waits for one automaton after the other.
- An automaton accepts some word if and only if an accepting state can be reached and lies on a cycle. A nested depth-first search finds such a cycle in linear time.
- Model checking is a search in the product of the system and an automaton for the bad runs. The result is a proof, or a lasso. The proof is about the model.
- Temporal formulas become automata by guessing which subformulas are true. The size can be exponential in the length of the formula.
- The languages of Büchi automata are the finite unions of $`UV^\omega`$, and they are closed under complement.

This chapter leaves out logics about *trees* of possible futures (CTL), automata with other rules for acceptance (Muller, Rabin, parity) that can be made deterministic, games, and systems with real time. The book of Christel Baier and Joost-Pieter Katoen treats most of them [14].

## Lab 8: Find the endless wait

**Goal.** Write a small model checker, and let it judge the five locks. **Time:** about 4 hours. You can stop after each part. **Files:** [lab-08.zip](https://leorium.com/toc/downloads/lab-08.zip). Unpack it, and open a terminal in its folder.

```bash
sh run.sh
```

The locks are in `locks.h`, and all rules are in `lab.h`.

**Part 1. Predictions (15 minutes).** Fill in `predict.h`.

**Part 2. One word (40 minutes).** Write `accepts`, which says whether an automaton accepts $`uv^\omega`$. *Hint:* for each state, calculate where one round of *v* can lead, with and without a visit to an accepting state.

**Part 3. Two automata (30 minutes).** Write `both`, the intersection of Theorem 8.5.

**Part 4. The nested search (75 minutes).** Write `lasso`. The graph has up to 400,000 vertices in a chain, and a recursive function would need too much stack. So keep your own stack: for each open vertex, remember which arrow is next.

**Part 5. The model checker (45 minutes).** Write `check`: build the product, and use `lasso`.

**Part 6. The wishes (30 minutes).** Write the two automata for the bad runs. At the end, the test prints a run for each flaw. Compare it with Section 8.1.

**Questions to answer afterward.** (a) The runs that your program prints are often longer than those in the text. Why? How would you get shorter ones? (b) Change lock 5: exchange the two lines `flag[i] = 1;` and `turn = o;`. What goes wrong? Try it: you need new places in `locks.h`, or think it through on paper. (c) How would you check "process 1 goes inside at most once while process 0 is at **wait**"?

<details><summary>Solution and answers (open after trying)</summary>

```c
int accepts(const Buchi *m, const int *u, int n, const int *v, int k) {
    Set now = m->start;
    for (int i = 0; i < n; i++) { Set t = 0; for (int q = 0; q < m->states; q++) if (now & BIT(q)) t |= m->next[q][u[i]]; now = t; }
    /* one round v: from[q] = all states that q can reach, good[q] = those that it can reach with a visit to an accepting state */
    Set from[MAXQ] = { 0 }, good[MAXQ] = { 0 };
    for (int q = 0; q < m->states; q++) {
        Set a = BIT(q), b = 0;
        for (int i = 0; i < k; i++) {
            Set s = 0, t = 0;
            for (int p = 0; p < m->states; p++) { if (a & BIT(p)) s |= m->next[p][v[i]]; if (b & BIT(p)) t |= m->next[p][v[i]]; }
            a = s; b = t | (s & m->accept);
        }
        from[q] = a; good[q] = b;
    }
    /* all rounds: close from and good under going on (Warshall's method) */
    for (int r = 0; r < m->states; r++) for (int q = 0; q < m->states; q++) {
        if (good[q] & BIT(r)) good[q] |= from[r];
        if (from[q] & BIT(r)) { good[q] |= good[r]; from[q] |= from[r]; }
    }
    for (int q = 0; q < m->states; q++) if (now & BIT(q)) for (int r = 0; r < m->states; r++)
        if ((q == r || from[q] & BIT(r)) && good[r] & BIT(r)) return 1;
    return 0;
}
```

```c
int both(const Buchi *a, const Buchi *b, Buchi *out) {
    const int n = a->states, m = b->states;
    memset(out, 0, sizeof *out);
    out->states = 2 * n * m;                               /* state (p, q, w) has the number 2 * (p * m + q) + w. w = 0: we wait for a, w = 1: for b */
    for (int p = 0; p < n; p++) for (int q = 0; q < m; q++) for (int w = 0; w < 2; w++) {
        const int s = 2 * (p * m + q) + w, seen = w ? !!(b->accept & BIT(q)) : !!(a->accept & BIT(p)), w2 = seen ? !w : w;
        if (!w && a->start & BIT(p) && b->start & BIT(q)) out->start |= BIT(s);
        if (!w && seen) out->accept |= BIT(s);
        for (int x = 0; x < LETTERS; x++) for (int p2 = 0; p2 < n; p2++) for (int q2 = 0; q2 < m; q2++)
            if (a->next[p][x] & BIT(p2) && b->next[q][x] & BIT(q2)) out->next[s][x] |= BIT(2 * (p2 * m + q2) + w2);
    }
    return 1;
}
```

```c
int lasso(const Graph *g, int *walk, int *back) {
    const size_t n = (size_t)g->n;
    int *edge = malloc((n + 1) * sizeof *edge), *stack = malloc((n + 1) * sizeof *stack), *path = malloc((n + 1) * sizeof *path);
    unsigned char *outer = calloc(n + 1, 1), *inner = calloc(n + 1, 1);
    int len = 0, h = 0;
    stack[h++] = g->start; outer[g->start] = 1; edge[g->start] = g->first[g->start];
    while (h && !len) {
        const int v = stack[h - 1];
        if (edge[v] < g->first[v + 1]) {                   /* the outer search goes on */
            const int w = g->to[edge[v]++];
            if (!outer[w]) { outer[w] = 1; edge[w] = g->first[w]; stack[h++] = w; }
            continue;
        }
        if (g->good[v]) {                                  /* v is finished: the inner search looks for a way back to v. edge[] of finished vertices is free. */
            int k = 0; path[k++] = v; inner[v] = 1; edge[v] = g->first[v];
            while (k && !len) {
                const int x = path[k - 1];
                if (edge[x] == g->first[x + 1]) { k--; continue; }
                const int w = g->to[edge[x]++];
                if (w == v) { memcpy(walk, stack, (size_t)h * sizeof *walk); memcpy(walk + h, path + 1, (size_t)(k - 1) * sizeof *walk); *back = h - 1; len = h + k - 1; }
                else if (!inner[w]) { inner[w] = 1; edge[w] = g->first[w]; path[k++] = w; }
            }
        }
        h--;
    }
    free(edge); free(stack); free(path); free(outer); free(inner);
    return len;
}
```

```c
int check(const Model *m, const Buchi *bad, int *walk, int *back) {
    const int k = bad->states, n = m->states * k + 1, start = n - 1;           /* vertex (s, q) has the number s * k + q. One more vertex for the start */
    int *first = malloc(((size_t)n + 1) * sizeof *first), *to = malloc((size_t)(n * MAXTO * k) * sizeof *to), e = 0;
    unsigned char *good = calloc((size_t)n, 1);
    for (int v = 0; v < start; v++) {
        const int s = v / k, q = v % k; int t[MAXTO]; const int c = m->next(s, t);
        first[v] = e; good[v] = !!(bad->accept & BIT(q));
        for (int i = 0; i < c; i++) for (int r = 0; r < k; r++) if (bad->next[q][m->letter(s)] & BIT(r)) to[e++] = t[i] * k + r;
    }
    first[start] = e;
    for (int r = 0; r < k; r++) if (bad->start & BIT(r)) to[e++] = m->start * k + r;
    first[n] = e;
    const Graph g = { n, start, first, to, good };
    int *w = malloc((size_t)(2 * n + 2) * sizeof *w), len = lasso(&g, w, back);
    for (int i = 1; i < len; i++) walk[i - 1] = w[i] / k;  /* leave out the extra vertex. No arrow leads back to it. */
    free(first); free(to); free(good); free(w);
    if (!len) return 0;
    --*back; return len - 1;
}
```

```c
void both_inside(Buchi *m) {
    *m = (Buchi){ .states = 2, .start = BIT(0), .accept = BIT(1) };
    for (int x = 0; x < LETTERS; x++) { m->next[0][x] = x & INSIDE && x & OTHER_INSIDE ? BIT(1) : BIT(0); m->next[1][x] = BIT(1); }
}
void endless_wait(Buchi *m) {
    /* 0: anything. 1: from now on, process 0 waits, and we want to see a step of process 0. 2: we want to see a step of process 1. 3: both seen */
    *m = (Buchi){ .states = 4, .start = BIT(0), .accept = BIT(3) };
    for (int x = 0; x < LETTERS; x++) {
        m->next[0][x] = BIT(0) | BIT(1);
        if (x & WAITS) { m->next[1][x] = x & MOVED ? BIT(2) : BIT(1); m->next[2][x] = x & MOVED ? BIT(2) : BIT(3); m->next[3][x] = m->next[1][x]; }
    }
}
```

The predictions are 6 (Figure 8.1), 0 (Figure 8.2), 1, and 1. For the third: when process 1 comes back and wants to go in again, it writes `turn = 0`, and then it must wait.

(a) A depth-first search takes the first way that it finds, not the shortest one. After a cycle is found, one can search again, level by level: first for a shortest way to an accepting vertex on a cycle, and then for a shortest way back. (b) Then both can be inside. Process 0 writes `turn = 1`. Process 1 writes `turn = 0`, sets its flag, sees `flag[0]` = 0, and goes in. Now process 0 sets its flag, sees `turn` = 0, and goes in, too. (c) Write an automaton for the bad runs: guess a moment at which process 0 is at **wait**, and from then on, count how often process 1 changes from outside to inside, up to 2, as long as process 0 still waits. The letter must say that process 0 is at **wait**, and not only that it is at **try** or **wait**.

</details>

## Quiz 8

Allow 100 minutes, on paper. The laws in question 3 and the facts in questions 7 to 9 are standard in this field.

1. Give a Büchi automaton over {*a*, *b*, *c*} for each language: (a) the words in which *a* and *b* both appear infinitely often; (b) the words in which *a* appears infinitely often or *b* never appears.

2. True or false? Give a reason. (a) If a Büchi automaton accepts exactly one word, this word is a lasso. (b) The languages of *deterministic* Büchi automata are closed under intersection. (c) They are closed under complement. (d) If *A* accepts all lassos, then it accepts all infinite words.

3. Which of these pairs of formulas always have the same truth value? Prove it or give a counterexample. (a) `always` (*p* `and` *q*) and (`always` *p*) `and` (`always` *q*). (b) `eventually` (*p* `and` *q*) and (`eventually` *p*) `and` (`eventually` *q*). (c) `always eventually` (*p* `or` *q*) and (`always eventually` *p*) `or` (`always eventually` *q*).

4. *Find the mistake.* "A model checker found no bad run of my lock with two processes. So the lock is right for any number of processes, because each pair of processes is a case of two."

5. *Find the mistake.* "To check that every run of the system is good, I build the product with an automaton *A* for the good runs. If there is a reachable accepting cycle, the system is right."

6. A system has a safety property, "no bad state is reached". Give a simpler method than the nested search, and compare the memory. When does one still need the nested search?

7. Let *D* be a deterministic Büchi automaton with *n* states. Construct a nondeterministic one with 2*n* states for the complement.

8. Prove: a set *L* of infinite words is accepted by a deterministic Büchi automaton if and only if there is a regular language *K* such that *L* is the set of all infinite words that have infinitely many beginnings in *K*. Conclude again that "finitely many *a*" has no deterministic automaton.

9. Prove: if two Büchi automata accept the same lassos, they accept the same words.

10. Let *G* be the set of all infinite words over {*a*, *b*} with infinitely many letters *b*, in which the groups of *a* between them are not bounded: for each *k*, there is a group with more than *k* letters *a*. Prove that no Büchi automaton accepts exactly *G*.

11. In the proof of Theorem 8.11, a word for which *f* is true has *exactly one* accepting run in the automaton with several sets. Prove it. What does this say about nondeterminism here?

12. Your team has a protocol with 5 kinds of messages and 3 machines. Messages can be lost. The wish is `always (request implies eventually answer)`. The model checker reports a bad run at once: all messages are lost, forever. What do you do? Write the formula that you should check.

13. *Find the flaw yourself.* A friend changes the nested search: first the whole outer search, and then the inner searches with shared marks, one for each good vertex, in the order in which `outer` *first saw* them. Give a graph with at most 4 vertices for which this misses a cycle.

<details><summary>Answers</summary>

1. (a) Two sets as in Theorem 8.4: states 0 ("wait for *a*") and 1 ("wait for *b*"), and a state 2 for "both seen", which behaves like 0. 0 goes to 1 on *a*, and otherwise stays. 1 goes to 2 on *b*, and otherwise stays. 2 goes to 1 on *a*, and otherwise to 0. Only 2 is accepting. (b) A union: the left automaton of Figure 8.4 with *c* treated like *b*, and one more start state with loops for *a* and *c*, which is accepting.

2. (a) True. By Theorem 8.6, an automaton that accepts anything accepts a lasso. (b) True. The construction of Theorem 8.5 gives exactly one arrow for each symbol, and one start state, if *A* and *B* do. (c) False, by Theorem 8.3 and the left automaton of Figure 8.4. (d) True. Otherwise, the automaton for the complement accepts something, so it accepts a lasso.

3. (a) The same. Both say that at each position, *p* and *q* are true. (b) Not the same: {*p*}{*q*}{}{}... makes only the second one true. (c) The same. If *p* or *q* is true infinitely often, then one of them is, because a finite union of finite sets is finite. For the other direction: if *p* is true infinitely often, then *p* `or` *q* is, too, at the same positions.

4. A pair in a system with three processes is not a system with two processes, because the third one also changes the variables. In a lock with one variable `turn`, it can destroy what the two rely on. For any number, one needs a proof, for example by induction on *n*, or a theorem that says that large systems of this kind behave like small ones.

5. The cycle shows that *some* run of the system is good. The others may be bad. One needs an automaton for the bad runs, and no cycle.

6. Search from the start, and test each new state. If one searches level by level, one gets a shortest bad run. One needs one mark for each state. For the nested search, one needs two, and the product with the automaton can be larger. One needs it for liveness: there, no single state is bad, only a cycle.

7. A word is not accepted if the only run of *D* visits accepting states only finitely often. So guess the moment after the last visit. Take two copies of *D*. In the first copy, everything is allowed, and each arrow also has a version that leads into the second copy. In the second copy, remove all states that are accepting in *D*. All that remain are the accepting states of the new automaton. A run that visits them infinitely often stays in the second copy forever.

8. Let *D* be deterministic, and let *K* be the regular language of the same automaton, read as a DFA. After each beginning *x* of *w*, the run is in the state δ\*($`q_0`$, *x*). So it visits accepting states infinitely often if and only if infinitely many beginnings are in *K*. For the other direction, take a DFA for *K* as a Büchi automaton. For "finitely many *a*", suppose that *K* exists. As in the proof of Theorem 8.3, one finds $`b^{k_1} \in K`$, then $`b^{k_1}ab^{k_2} \in K`$, and so on, and the limit has infinitely many *a*.

9. Suppose that *A* accepts a word that *B* does not accept. By Theorem 8.13, there is an automaton for the complement of *B*. By Theorem 8.5, there is one for the words that *A* accepts and *B* does not. It accepts something, so by Theorem 8.6, it accepts a lasso. This lasso is accepted by *A* and not by *B*.

10. *G* is not empty: *abaabaaab*... is in it. If an automaton accepted exactly *G*, it would accept a lasso $`uv^\omega`$ by Theorem 8.6. With infinitely many *b*, *v* contains a *b*. Then no group of *a* is longer than |*u*| + 2|*v*|. So the lasso is not in *G*, a contradiction.

11. Step 5 shows that in every accepting run, $`s_i`$ is the set of all subformulas that are true at position *i*. So the word fixes the run. The automaton guesses, but only one guess is right in the end. It is nondeterministic because the truth now depends on the future.

12. The run is not realistic, or at least not the fault of the protocol. Say what you assume about the network: if messages are sent again and again, some arrive. As a formula: (`always eventually sent` `implies` `always eventually received`) `implies` `always` (`request` `implies` `eventually answer`), with one such assumption for each kind of message that matters. Then the protocol must send its messages again after a loss, and the model checker will tell you whether it does. Also check that the assumption can be true together with your system: otherwise, the formula is true for no good reason.

13. The vertices *s*, *a*, and *t*, with the arrows *s* → *a*, *a* → *t*, and *t* → *a*. *s* and *a* are good. `outer` sees *s* first. `inner(s, s)` marks *s*, *a*, and *t*, and finds no way back to *s*. Then `inner(a, a)` looks at *t*, which is marked already. So nothing is reported, but *a* → *t* → *a* is a cycle with a good vertex. In the right order, *a* is finished before *s*, and its search comes first.

If you missed question 4 or 12, reread Section 8.4; for 1, 2, and 7, 8.2; for 5, 6, and 13, 8.3 and 8.4; for 3 and 11, 8.5; and for 8 to 10, 8.3 and 8.6.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| infinite word | 無窮字串 | model checking | 模型檢查 |
| Büchi automaton | Büchi 自動機 | safety, liveness | 安全性、活性 |
| deadlock | 死結 | fairness | 公平性 |
| temporal logic | 時序邏輯 | state explosion | 狀態爆炸 |

## References

1. Gary L. Peterson, "Myths about the Mutual Exclusion Problem", *Information Processing Letters* 12(3), 1981, pp. 115–116. [doi:10.1016/0020-0190(81)90106-X](https://doi.org/10.1016/0020-0190(81)90106-X).
2. J. Richard Büchi, "On a Decision Method in Restricted Second Order Arithmetic", *Logic, Methodology and Philosophy of Science: Proceedings of the 1960 International Congress*, Stanford University Press, 1962, pp. 1–11.
3. Costas Courcoubetis, Moshe Y. Vardi, Pierre Wolper, and Mihalis Yannakakis, "Memory-Efficient Algorithms for the Verification of Temporal Properties", *Formal Methods in System Design* 1(2–3), 1992, pp. 275–288. [doi:10.1007/BF00121128](https://doi.org/10.1007/BF00121128). First presented at the workshop *Computer-Aided Verification* in 1990.
4. Amir Pnueli, "The Temporal Logic of Programs", *FOCS* 1977, pp. 46–57. [doi:10.1109/SFCS.1977.32](https://doi.org/10.1109/SFCS.1977.32).
5. A. Prasad Sistla and Edmund M. Clarke, "The Complexity of Propositional Linear Temporal Logics", *Journal of the ACM* 32(3), 1985, pp. 733–749. [doi:10.1145/3828.3837](https://doi.org/10.1145/3828.3837).
6. Shmuel Safra, "On the Complexity of ω-Automata", *FOCS* 1988, pp. 319–327. [doi:10.1109/SFCS.1988.21948](https://doi.org/10.1109/SFCS.1988.21948).
7. Edmund M. Clarke and E. Allen Emerson, "Design and Synthesis of Synchronization Skeletons Using Branching Time Temporal Logic", *Logics of Programs* (1981), LNCS 131, pp. 52–71. [doi:10.1007/BFb0025774](https://doi.org/10.1007/BFb0025774). The other group: Jean-Pierre Queille and Joseph Sifakis, "Specification and Verification of Concurrent Systems in CESAR", LNCS 137, 1982, pp. 337–351. [doi:10.1007/3-540-11494-7_22](https://doi.org/10.1007/3-540-11494-7_22).
8. Moshe Y. Vardi and Pierre Wolper, "Reasoning about Infinite Computations", *Information and Computation* 115(1), 1994, pp. 1–37. [doi:10.1006/inco.1994.1092](https://doi.org/10.1006/inco.1994.1092). First version: Wolper, Vardi, and Sistla, "Reasoning about Infinite Computation Paths", *FOCS* 1983, pp. 185–194.
9. Gerard J. Holzmann, "The Model Checker SPIN", *IEEE Transactions on Software Engineering* 23(5), 1997, pp. 279–295. [doi:10.1109/32.588521](https://doi.org/10.1109/32.588521).
10. Gerard J. Holzmann and Margaret H. Smith, "Automating Software Feature Verification", *Bell Labs Technical Journal* 5(2), 2000, pp. 72–87. [doi:10.1002/bltj.2223](https://doi.org/10.1002/bltj.2223).
11. Jerry R. Burch, Edmund M. Clarke, Kenneth L. McMillan, David L. Dill, and L. James Hwang, "Symbolic Model Checking: 10²⁰ States and Beyond", *Information and Computation* 98(2), 1992, pp. 142–170. [doi:10.1016/0890-5401(92)90017-A](https://doi.org/10.1016/0890-5401(92)90017-A). First presented at *LICS* 1990.
12. Chris Newcombe, Tim Rath, Fan Zhang, Bogdan Munteanu, Marc Brooker, and Michael Deardeuff, "How Amazon Web Services Uses Formal Methods", *Communications of the ACM* 58(4), 2015, pp. 66–73. [doi:10.1145/2699417](https://doi.org/10.1145/2699417). A report by the company's own engineers.
13. The Linux kernel documentation, "Linear temporal logic" and "Runtime Verification Monitor Synthesis", read in December 2026. [docs.kernel.org/trace/rv](https://docs.kernel.org/trace/rv/linear_temporal_logic.html). The page exists since version 6.17.
14. Christel Baier and Joost-Pieter Katoen, *Principles of Model Checking*, MIT Press, 2008.
15. Pierre Wolper, "Temporal Logic Can Be More Expressive", *Information and Control* 56(1–2), 1983, pp. 72–99. [doi:10.1016/S0019-9958(83)80051-5](https://doi.org/10.1016/S0019-9958(83)80051-5). First presented at *FOCS* 1981.
16. Qiqi Yan, "Lower Bounds for Complementation of ω-Automata Via the Full Automata Technique", *Logical Methods in Computer Science* 4(1), 2008. [doi:10.2168/LMCS-4(1:5)2008](https://doi.org/10.2168/LMCS-4(1:5)2008).
