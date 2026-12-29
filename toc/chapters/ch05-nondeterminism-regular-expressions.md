# Chapter 5. Nondeterminism and regular expressions

An automaton must decide whether the third letter from the end of a word is an *a*. The problem is that it does not know where the end is. In Lab 4 you solved this with eight states, one for each possible group of the last three letters.

Now suppose that the automaton can *guess*. At some *a*, it says: "I bet that this one is the third from the end." Then it only has to check whether exactly two more letters come. Four states are enough. For the tenth letter from the end, guessing needs 11 states. Without guessing, 1024 are necessary.

No real machine can guess like this. But we will build a machine that follows all guesses at the same time, and this is what many real search programs do. The guess also gives us the shortest way from a pattern such as `(a|b)*abb` to a program that searches for it. And the question "how much does guessing help?" comes back later in the book. There, for programs with a limit on their running time, it is the most famous open question in computer science.

By the end of the chapter you should be able to:

- say when a nondeterministic automaton accepts a word, and run it by following sets of states;
- turn it into a deterministic automaton, and explain why that can cost $`2^n`$ states;
- write regular expressions, and use their algebraic laws;
- turn an expression into an automaton, and an automaton into an expression;
- recognize the same languages in the form of a regular grammar.

You need Chapter 4.

## 5.1 Machines that guess

<figure>
<img src="../figures/fig05-1.svg" width="680" alt="A nondeterministic automaton with states s, 1, 2, 3. In s, both letters stay in s, and an a may also lead to 1. From 1 to 2 and from 2 to 3 with any letter. State 3 is accepting and has no arrows.">
<figcaption><b>Figure 5.1</b> A nondeterministic automaton for the words over {<i>a</i>, <i>b</i>} whose third letter from the end is an <i>a</i>.</figcaption>
</figure>

This is not a DFA, for two reasons. In state *s*, there are *two* arrows with *a*: one stays, and one goes to state 1. This is the guess. And state 3 has *no* arrows. If a letter arrives there, this run of the machine is over, and it does not accept.

So for one word there can be several runs. When does the machine accept? We are generous: it accepts if *at least one* run ends in an accepting state. All other runs may fail.

We allow one more thing: arrows that read no letter at all. They are called **empty moves**, and we label them with ε (the Greek letter epsilon), which stands for the empty word.

<div class="thm" id="thm-5-1" data-status="definition" data-uses="4.1">

**Definition 5.1 (nondeterministic finite automaton, NFA).** An NFA consists of a finite, non-empty set *Q* of states, an alphabet Σ, a start state $`q_0`$ in *Q*, a set *F* ⊆ *Q* of accepting states, and a set of **arrows**. Each arrow goes from a state to a state, and it has a label. The label is a symbol of Σ, or ε. For the same state and the same label, there may be no arrow, one arrow, or several arrows.

</div>

In the figures, an arrow with the label "*a*, *b*" stands for two arrows, one for each letter.

<div class="thm" id="thm-5-2" data-status="definition" data-uses="5.1">

**Definition 5.2 (acceptance by an NFA).** A walk in an NFA is a list of arrows, in which each arrow begins where the one before it ends. (The empty list is a walk from any state to itself.) The labels along a walk, written one after the other, form a word. (Each ε contributes nothing.) We say that the walk **reads** this word. The NFA **accepts** a word *w* if there is a walk that reads *w* from the start state to an accepting state. *L*(*N*) is the language of all words that the NFA *N* accepts.

</div>

Here are the quantifiers once more. *Accept* means: there is a walk that reads *w* and ends well. *Not accept* means: every walk that reads *w* ends badly, or there is no such walk at all. The two answers are not symmetric. This has consequences. If you exchange accepting and other states in Figure 5.1, you do *not* get the complement. The new machine accepts every word, because it can always stay in *s*.

Every DFA is also an NFA: one without ε, and with exactly one arrow for each state and symbol. Then there is exactly one walk for each word, and both definitions of "accept" say the same.

### Following all runs

How could a real program run the machine of Figure 5.1? It could try the walks one after the other. But there may be very many. It is much better to follow all of them at the same time. After each letter, we ask only: *in which states could the machine be now?*

<figure>
<img src="../figures/fig05-2.svg" width="680" alt="All runs on the word babaab. After the letters, the possible states are: s; s; s, 1; s, 2; s, 1, 3; s, 1, 2; s, 2, 3. At the end, state 3 is among them, so the word is accepted.">
<figcaption><b>Figure 5.2</b> All runs on <i>babaab</i> at once. A filled circle is a state in which the machine could be. The thick line is the one run that accepts.</figcaption>
</figure>

There are only four states, so there are never more than four circles in a column, however many runs there are. If the program is written with care, one letter costs about as many steps as the machine has states and arrows, or fewer. In the lab, a set of states is one 64-bit number, one bit for each state.

### Check yourself

1. List the sets of possible states of Figure 5.1 for the word *aab*. Is it accepted?
2. Draw an NFA with three states for the words over {*a*, *b*} that end with *ab*.
3. A word has 100 letters *a*. How many walks of the automaton in Figure 5.1 read all of it?

<details><summary>Answers</summary>

1. {*s*}, {*s*, 1}, {*s*, 1, 2}, {*s*, 2, 3}. It is accepted.
2. *s* with a loop for *a* and *b*, an arrow with *a* from *s* to 1, and an arrow with *b* from 1 to 2. State 2 is accepting and has no arrows.
3. Four. One stays in *s*, and the others guess at the last, the second to last, or the third to last letter. If the machine guesses earlier, the walk ends too soon in state 3.

</details>

## 5.2 Removing the guess

A set of possible states changes with each letter in a fixed way. And there are only finitely many sets. So the sets themselves can be the states of a DFA!

For a set *S* of states of an NFA, let *E*(*S*) be the set of all states that one can reach from states of *S* with empty moves only (also with none, so *S* ⊆ *E*(*S*)). It is called the **closure** of *S*.

<div class="thm" id="thm-5-3" data-status="proved" data-uses="4.2 5.2 3.1">

**Theorem 5.3 (subset construction).** For every NFA *N* with *n* states there is a DFA with at most $`2^n`$ states that recognizes *L*(*N*).

</div>
<div class="proof">

*Idea.* The state of the DFA is the set of all states in which the NFA could be.

1. The states of the DFA are the subsets of *Q*. There are $`2^n`$ of them.
2. The start state is *E*({$`q_0`$}). On the symbol *a*, the DFA goes from the set *S* to the set *E*(*T*), where *T* is the set of all states to which an arrow with *a* leads from a state in *S*. A set is accepting if it contains at least one state of *F*.
3. *Claim:* after the word *w*, the DFA is in the set $`R_w`$ of all states that a walk from $`q_0`$ that reads *w* can reach. We use induction on the length of *w*.
4. *Base.* A walk that reads the empty word uses only empty moves. So $`R_w`$ = *E*({$`q_0`$}), the start state.
5. *Step.* Let the claim hold for *w*, and let *a* be a symbol. A walk that reads *wa* consists of three parts: a walk that reads *w*, to some state *p*; one arrow with *a*, from *p* to some state *q*; and then only empty moves. By the hypothesis, the possible states *p* are exactly those in the set *S* = $`R_w`$. So the possible states *q* are exactly those in *T*, and the possible last states are exactly those in *E*(*T*). This is the state of the DFA after *wa*.
6. By the claim, the DFA accepts *w* if and only if $`R_w`$ contains an accepting state, that is, if and only if some walk that reads *w* leads from $`q_0`$ to an accepting state. This is the definition of *w* ∈ *L*(*N*).

</div>

<figure>
<img src="../figures/fig05-3.svg" width="680" alt="Above, a nondeterministic automaton with states s, 1, 2 for the words whose second letter from the end is an a. Below, the deterministic one. Its states are the sets s; s, 1; s, 1, 2; and s, 2. The last two are accepting.">
<figcaption><b>Figure 5.3</b> The construction for "the second letter from the end is an <i>a</i>". Above the NFA, below the DFA. Of the 8 possible sets, only 4 can be reached.</figcaption>
</figure>

So nondeterministic automata recognize exactly the regular languages. Guessing does not make finite automata stronger. It can only make them *smaller*. By how much?

<div class="thm" id="thm-5-4" data-status="proved" data-uses="3.10 4.3 5.2">

**Theorem 5.4 (guessing can save an exponential number of states).** For *n* ≥ 1, let $`L_n`$ be the language of all words over {*a*, *b*} that have at least *n* letters and whose *n*-th letter from the end is an *a*. There is an NFA with *n* + 1 states for $`L_n`$, and every DFA for $`L_n`$ has at least $`2^n`$ states.

</div>
<div class="proof">

*Idea.* A DFA must remember the last *n* letters completely, because each of them can become the important one.

1. *The NFA.* It is Figure 5.1 with the states *s*, 1, ..., *n*. State *s* has a loop for both letters and an arrow with *a* to state 1. Both letters lead from *i* to *i* + 1, for 1 ≤ *i* < *n*. Only *n* is accepting. A walk from *s* to *n* stays in *s* for a while, goes to 1 with an *a*, and then reads exactly *n* − 1 more letters. So it reads a word whose *n*-th letter from the end is an *a*, and for every such word there is a walk like this.
2. *The DFA.* Take any DFA for $`L_n`$. Suppose it has fewer than $`2^n`$ states. There are $`2^n`$ words of length *n*. By the pigeonhole principle, two different ones, *x* and *y*, lead to the same state.
3. *x* and *y* differ at some place *i*, counted from the left, with 1 ≤ *i* ≤ *n*. One of them has an *a* there, say *x*, and *y* has a *b*.
4. Append *i* − 1 letters *b* to both. The letter at place *i* is now followed by (*n* − *i*) + (*i* − 1) = *n* − 1 letters. So it is the *n*-th letter from the end.
5. So $`xb^{i-1}`$ is in $`L_n`$, and $`yb^{i-1}`$ is not.
6. But by Lemma 4.3, both words lead to the same state of the DFA. So it accepts both or neither. This is a contradiction.

</div>

For *n* = 10, this is 11 against 1024. For *n* = 30, it is 31 against more than a billion. So in general, the number $`2^n`$ of Theorem 5.3 cannot be improved much. There are even NFAs with *n* states for which the smallest DFA has exactly $`2^n`$ [1]. For a single language, however, the construction can give far too many states. Chapter 6 shows how to remove them.

If a pattern is known only when the program runs, it is often better not to build the whole DFA. The program can follow the sets directly, or it can build only the sets that really occur in the text. Chapter 7 returns to this.

### Check yourself

1. In the subset construction, which state of the DFA is a dead state?
2. Why do we need the closure in step 2 of the proof of Theorem 5.3?
3. The NFA of a language has 5 states. Somebody finds a DFA with 40 states for it. What do you say?

<details><summary>Answers</summary>

1. The empty set. If no walk is left, no later letter can help. It is not accepting, and it is never left.
2. After reading *a*, the NFA can use empty moves before the next letter, or at the end of the word. Without the closure, these states would be missing.
3. By Theorem 5.3, there is one with at most 32 states.

</details>

## 5.3 Regular expressions

An automaton is good for a computer. To type it is terrible. A **regular expression** describes a language in one line. First, we need three operations on languages.

For languages *A* and *B*:

- *A* ∪ *B* is the union, as before.
- *AB* is the set of all words *xy* with *x* ∈ *A* and *y* ∈ *B*. This is called **concatenation**, "one after the other".
- *A*\* is the set of all words $`x_1x_2 \ldots x_k`$ with *k* ≥ 0 and all $`x_i`$ ∈ *A*. This is called the **star**, "any number of times". For *k* = 0, it gives the empty word. So the empty word is always in *A*\*.

For example, let *A* = {*a*, *ab*} and *B* = {*b*, *c*}. Then *AB* = {*ab*, *ac*, *abb*, *abc*}. The star of *A* contains the empty word, *a*, *ab*, *aa*, *aab*, *aba*, *abab*, and so on.

<div class="thm" id="thm-5-5" data-status="definition" data-uses="">

**Definition 5.5 (regular expression).** The regular expressions over an alphabet Σ, and their languages, are:

- ∅, with the empty language; ε, with the language that contains only the empty word; and *a*, for each symbol *a* of Σ, with the language {*a*};
- if *R* and *S* are regular expressions, then so are (*R* | *S*), with the language *L*(*R*) ∪ *L*(*S*); (*RS*), with the language *L*(*R*)*L*(*S*); and (*R*\*), with the language *L*(*R*)\*.

Nothing else is a regular expression.

</div>

We leave out parentheses where we can. The star binds most strongly, then concatenation, then |. So *a* | *bc*\* means *a* | (*b*(*c*\*)).

**Table 5.1** Some expressions over {*a*, *b*}.

| expression | language |
|---|---|
| (*a* \| *b*)\* | all words |
| (*a* \| *b*)\**abb* | the words that end with *abb* |
| *b*\*(*ab*\**ab*\*)\* | the words with an even number of *a*s |
| (*b* \| *ab*)\*(*a* \| ε) | the words without *aa* |
| *a*(*a* \| *b*)\* \| ε | the empty word, and all words that begin with *a* |
| ∅\* | only the empty word |

Look at the fourth line. After each *a* comes a *b*, except perhaps at the very end. To read an expression, ask for each star: "what is one round of this loop?"

Confusing at first, but important: ∅ and ε are different. ∅ has no word at all. ε has one word, and this word has no letters. If something is followed by ∅, nothing is left: *R*∅ = ∅. If it is followed by ε, nothing changes: *R*ε = *R*.

### Laws

We write *R* = *S* if two expressions have the same language. Then you can calculate with them, almost as with numbers. Here | plays the role of +, and concatenation that of ×. But be careful: *RS* and *SR* are usually different.

**Table 5.2** Some laws, for all expressions *R*, *S*, and *T*.

| law | |
|---|---|
| *R* \| *S* = *S* \| *R*, (*R* \| *S*) \| *T* = *R* \| (*S* \| *T*), *R* \| *R* = *R*, *R* \| ∅ = *R* | rules for "or" |
| (*RS*)*T* = *R*(*ST*), *R*ε = ε*R* = *R*, *R*∅ = ∅*R* = ∅ | rules for "followed by" |
| *R*(*S* \| *T*) = *RS* \| *RT*, (*S* \| *T*)*R* = *SR* \| *TR* | multiply out |
| *R*\* = ε \| *RR*\*, (*R*\*)\* = *R*\* | the star is a loop |
| *R*(*SR*)\* = (*RS*)\**R* | shift |
| (*R* \| *S*)\* = (*R*\**S*)\**R*\* | take apart a star over "or" |

The first four lines follow directly from the definitions. We prove the last two, because they are less obvious and more useful.

<div class="thm" id="thm-5-6" data-status="proved" data-uses="5.5">

**Lemma 5.6 (two laws for the star).** For all regular expressions *R* and *S*: (a) *R*(*SR*)\* = (*RS*)\**R*, and (b) (*R* | *S*)\* = (*R*\**S*)\**R*\*.

</div>
<div class="proof">

*Idea.* Show that each word of one side belongs to the other. Only the parentheses move.

1. (a) A word of the left side has the form $`r_0 (s_1 r_1)(s_2 r_2) \ldots (s_k r_k)`$ with *k* ≥ 0, all $`r_i`$ ∈ *L*(*R*), and all $`s_i`$ ∈ *L*(*S*).
2. Move the parentheses: $`(r_0 s_1)(r_1 s_2) \ldots (r_{k-1} s_k) r_k`$. This is a word of the right side. For *k* = 0, both forms are $`r_0`$.
3. The same step backward turns each word of the right side into one of the left side. So the languages are equal.
4. (b) A word of the left side is $`t_1 t_2 \ldots t_m`$ with *m* ≥ 0, where each $`t_i`$ is in *L*(*R*) or in *L*(*S*). For each $`t_i`$ choose one of these languages to which it belongs.
5. Cut the word after each part that was chosen from *L*(*S*). Each piece but the last is some parts from *L*(*R*), perhaps none, followed by one from *L*(*S*). So it is in the language of *R*\**S*. The rest after the last cut has only parts from *L*(*R*), so it is in the language of *R*\*. So the word is on the right side.
6. Conversely, a word of the right side is a sequence of words, each from *L*(*R*) or from *L*(*S*). So it is in the language of (*R* | *S*)\*.

</div>

In C, law (b) says that a loop with an `if` inside can be written as a loop in a loop.

### Check yourself

1. Is the word *aab* in the language of (*a* | *ab*)\*? Is *abba*?
2. Write an expression for the words over {*a*, *b*} that contain *aba* somewhere.
3. True for all *R* and *S*? (a) (*R* | *S*)\* = *R*\* | *S*\*. (b) (*R*\**S*\*)\* = (*R* | *S*)\*.

<details><summary>Answers</summary>

1. *aab* = *a* · *ab*: yes. *abba*: no, because the second *b* does not follow an *a*.
2. (*a* | *b*)\**aba*(*a* | *b*)\*.
3. (a) No: for *R* = *a* and *S* = *b*, the word *ab* is only in the left side. (b) Yes. Each side contains exactly the sequences of words from *L*(*R*) and *L*(*S*).

</details>

## 5.4 Kleene's theorem

Expressions and automata look very different. But they describe the same languages. We show this in two steps.

### From expressions to automata

<figure>
<img src="../figures/fig05-4.svg" width="680" alt="The construction for each kind of expression. A letter is one arrow. Or: two boxes side by side with empty moves in and out. Followed by: two boxes in a row. Star: a box with an empty move back and an empty move around it.">
<figcaption><b>Figure 5.4</b> The building blocks for a letter, "followed by", "or", and star. For ε, take an empty move in place of <i>a</i>, and for ∅, no arrow. Each box is an automaton that has been built before.</figcaption>
</figure>

<div class="thm" id="thm-5-7" data-status="proved" data-uses="5.2 5.5 3.3">

**Theorem 5.7 (from expressions to NFAs).** For every regular expression with *m* symbols and operators there is an NFA with 2*m* states that recognizes its language. (Here *symbols and operators* are all letters, ∅, ε, |, and \*, and each concatenation.)

</div>
<div class="proof">

*Idea.* Follow the structure of the expression. Each part gets one entrance and one exit.

1. We build, for each expression *R*, an NFA with two special states, *in* and *out*, such that the walks from *in* to *out* read exactly the words of *L*(*R*). Then we take *in* as the start state and *out* as the only accepting state. We use strong induction on *m*.
2. *One symbol, m = 1.* Take two states, *in* and *out*. For a letter *a*, draw one arrow with *a* from *in* to *out*. For ε, draw one arrow with ε. For ∅, draw no arrow. These are 2 states.
3. In the other cases, the parts *R* and *S* are smaller expressions, so we have their automata by the hypothesis. We make their states different, and we add two new states *in* and *out*. The number of states is right: 2 for the operator, and 2 for each symbol and operator in the parts.
4. *(R | S).* Add empty moves from *in* to the entrances of *R* and *S*, and from their exits to *out*. A walk from *in* to *out* must go through exactly one of the two parts, because no arrow connects them. So it reads a word of *L*(*R*) or one of *L*(*S*), and each such word is read by a walk.
5. *(RS).* Add empty moves from *in* to the entrance of *R*, from the exit of *R* to the entrance of *S*, and from the exit of *S* to *out*. The only way from the part *R* to the part *S* leads from the exit of *R* to the entrance of *S*, and there is no way back. So a walk from *in* to *out* reads a word of *L*(*R*) and then one of *L*(*S*), and each such word is read by a walk.
6. *(R\*).* Add empty moves from *in* to *out*, from *in* to the entrance of *R*, from the exit of *R* to its entrance, and from the exit of *R* to *out*. A walk from *in* to *out* either goes there directly and reads the empty word. Or it goes through *R* one or more times, from the entrance to the exit. Inside *R*, it can use the new arrow from the exit to the entrance, and we cut the walk at each use. Each piece leads from the entrance to the exit without this arrow. So it reads a word of *L*(*R*). Together, the walk reads a word of *L*(*R*)\*. Conversely, for $`x_1 \ldots x_k`$ with all $`x_i`$ ∈ *L*(*R*), go through *R* *k* times, or go directly if *k* = 0.

</div>

For (*a* | *b*)\**abb*, there are 5 letters, one |, one star, and 3 concatenations, so *m* = 10 and the NFA has 20 states. The subset construction, with only the sets that some word reaches, then finds a DFA with 5 states over {*a*, *b*}. (Chapter 6 shows how to find the smallest one, with 4.)

### From automata to expressions

The other direction is a surprise. An automaton can be a wild graph with many cycles, and an expression has only nested loops. To find it, we allow more and more states on the way.

<div class="thm" id="thm-5-8" data-status="proved" data-uses="3.1 4.2 5.2 5.5">

**Theorem 5.8 (from DFAs to expressions).** For every DFA there is a regular expression for the language that it recognizes.

</div>
<div class="proof">

*Idea.* Describe all walks from *i* to *j* that use only the first *k* states on the way. Let *k* grow.

1. Call the states 1, 2, ..., *n*. For 0 ≤ *k* ≤ *n*, let $`W^k_{ij}`$ be the set of all words that are read by a walk from *i* to *j* on which every state *between* the first and the last one is at most *k*. The numbers *i* and *j* themselves may be larger than *k*. We show by induction on *k* that there is an expression $`R^k_{ij}`$ for $`W^k_{ij}`$, for all *i* and *j*.
2. *Base, k = 0.* There is no state between. So the walk has no arrow, which is possible only if *i* = *j*, and it reads the empty word; or it has one arrow. So $`R^0_{ij}`$ is the "or" of all symbols *a* with δ(*i*, *a*) = *j*, together with ε if *i* = *j*. If there is nothing at all, it is ∅.
3. *Step.* Let *k* ≥ 1, and suppose we have the expressions for *k* − 1. Take a walk as in step 1. If *k* does not appear between its ends, then its word is in $`W^{k-1}_{ij}`$.
4. Otherwise, cut the walk at every visit of *k* between its ends. The first piece leads from *i* to *k*, the last one from *k* to *j*, and all the others from *k* to *k*. Between the ends of each piece, there are only states up to *k* − 1. So the word is in $`W^{k-1}_{ik} (W^{k-1}_{kk})^* W^{k-1}_{kj}`$.
5. Conversely, each word of this form is read by a walk from *i* to *j* with states up to *k* on the way. Just put the pieces together. And each word of $`W^{k-1}_{ij}`$ is in $`W^k_{ij}`$, because the new condition allows more.
6. So $`R^k_{ij} = R^{k-1}_{ij} \mid R^{k-1}_{ik} (R^{k-1}_{kk})^* R^{k-1}_{kj}`$ is an expression for $`W^k_{ij}`$.
7. For *k* = *n*, there is no restriction any more. Let *s* be the start state. The language of the DFA is the set of all words in $`W^n_{sj}`$ for an accepting state *j*. So the "or" of all $`R^n_{sj}`$ with *j* ∈ *F* is the expression that we want, or ∅ if *F* is empty.

</div>

<figure>
<img src="../figures/fig05-5.svg" width="680" alt="A walk from i to j that visits state k three times. It is cut at these visits: the first piece leads from i to k, then two pieces from k to k, then one from k to j. Inside the pieces, only states smaller than k appear.">
<figcaption><b>Figure 5.5</b> The cut in step 4. Between two visits of <i>k</i>, only smaller states appear.</figcaption>
</figure>

Step 6 contains four expressions of the level below. So the length can grow by a factor of about 4 with each state. The construction proves that an expression exists, and it does not give a nice one. For the automaton of Figure 4.1, "divisible by 3", it gives one with 200 symbols and operators. By hand, one can find the short expression (0 | 1(01\*0)\*1)\*.

<div class="thm" id="thm-5-9" data-status="proved" data-uses="5.3 5.7 5.8">

**Corollary 5.9 (Kleene's theorem).** For a language *L*, the following are equivalent: (a) some DFA recognizes *L*; (b) some NFA recognizes *L*; (c) some regular expression has the language *L*. In particular, if *A* and *B* are regular, then so are *AB* and *A*\*.

</div>
<div class="proof">

*Idea.* Go around in a circle.

1. From (a) to (c): Theorem 5.8. From (c) to (b): Theorem 5.7. From (b) to (a): Theorem 5.3. So each of the three implies the others.
2. If *A* and *B* are regular, they have expressions *R* and *S* by (c). Then *RS* and *R*\* are expressions for *AB* and *A*\*. So these languages are regular.

</div>

It is worth comparing the three. For the complement and for "and", DFAs are the right tool: exchange the accepting states, or build a product. With expressions, both are hard. For "followed by" and "any number of times", expressions and NFAs are the right tool. With DFAs, one does not see how to begin, because the machine does not know where the first word ends. A theorem that says "these are all the same" lets you choose the best tool for each job.

### Check yourself

1. How many states does the construction of Theorem 5.7 give for *a*\**b*?
2. In the proof of Theorem 5.7, step 6, why do we not simply make *in* accepting?
3. Is the language of all words over {*a*, *b*} that match (*a* | *b*)\**abb*, but contain no *aa*, regular?

<details><summary>Answers</summary>

1. The symbols and operators are *a*, \*, *b*, and one concatenation. So *m* = 4, and there are 8 states.
2. The construction promises exactly one entrance and one exit, because the next larger part connects only to these. The empty word must also lead from *in* to *out*.
3. Yes. Both conditions are regular languages, and regular languages are closed under intersection (Theorem 4.7).

</details>

## 5.5 Regular grammars

There is a fourth description, and it prepares Part III of the book. A **grammar** does not check words, it *produces* them. It has rules that say what a sign may be replaced with.

<div class="thm" id="thm-5-10" data-status="definition" data-uses="">

**Definition 5.10 (regular grammar).** A regular grammar has an alphabet Σ, a finite set of **variables** that are not in Σ, one of which is the **start variable**, and a finite set of **rules**. Each rule has the form *A* → *aB* or *A* → ε, where *A* and *B* are variables and *a* is a symbol. A **derivation** begins with the start variable. In each step, it replaces a variable by the right side of one of its rules. We write such a step with a double arrow, ⇒. The language of the grammar consists of all words over Σ that a derivation can reach.

</div>

For example, take the rules *S* → *aS*, *S* → *bS*, *S* → *aT*, *T* → *bU*, *U* → ε. One derivation is *S* ⇒ *bS* ⇒ *baT* ⇒ *babU* ⇒ *bab*. At every moment there is at most one variable, and it stands at the end. It plays the role of the state.

<div class="thm" id="thm-5-11" data-status="proved" data-uses="5.2 5.3 5.10">

**Theorem 5.11 (regular grammars).** A language is regular if and only if it is the language of a regular grammar.

</div>
<div class="proof">

*Idea.* Variables are states, and rules are arrows.

1. *From grammars to automata.* Take one state for each variable. The start variable is the start state. For each rule *A* → *aB*, draw an arrow with *a* from *A* to *B*. A state *A* is accepting if there is a rule *A* → ε.
2. A derivation of a word $`a_1 \ldots a_k`$ has the form *S* ⇒ $`a_1 A_1`$ ⇒ $`a_1 a_2 A_2`$ ⇒ ... ⇒ $`a_1 \ldots a_k A_k`$ ⇒ $`a_1 \ldots a_k`$. It uses the rules *S* → $`a_1 A_1`$, $`A_1`$ → $`a_2 A_2`$, and so on, and at the end $`A_k`$ → ε. (For *k* = 0, it is *S* ⇒ ε.)
3. This is exactly a walk from *S* to an accepting state $`A_k`$ that reads the word. And each such walk gives a derivation. So the NFA recognizes the language of the grammar, and by Theorem 5.3 the language is regular.
4. *From automata to grammars.* Let a DFA recognize the language. Take one new variable for each state, the variable of the start state as the start variable, a rule *A* → *aB* for each arrow, and a rule *A* → ε for each accepting state. With the construction of step 1, this grammar gives back the same automaton. So by step 3, it has the same language.

</div>

The rules allow only one symbol before the variable. If we also allow the variable to stand in the middle, as in *S* → *aSb*, we get more than the regular languages. That is the subject of Chapter 9.

<figure>
<img src="../figures/fig05-6.svg" width="680" alt="Four descriptions of regular languages: regular expression, nondeterministic automaton, deterministic automaton, regular grammar. Arrows show the constructions of this chapter and their cost.">
<figcaption><b>Figure 5.6</b> Four descriptions of the regular languages, and what it costs to go from one to another.</figcaption>
</figure>

### Check yourself

1. Which language does the example grammar with *S*, *T*, and *U* have?
2. Give a regular grammar for *a*\**b*\*.

<details><summary>Answers</summary>

1. The words over {*a*, *b*} that end with *ab*.
2. *S* → *aS*, *S* → *bT*, *S* → ε, *T* → *bT*, *T* → ε. The start variable is *S*.

</details>

## From idea to use

**The idea.** Stephen Kleene proved in the 1950s that nerve nets, a kind of finite automaton, recognize exactly the languages that he called regular events, and that he built with "or", "followed by", and a star [2]. Michael Rabin and Dana Scott introduced nondeterministic automata in 1959 and proved Theorem 5.3 for automata without empty moves [3]. In 1956, Noam Chomsky compared kinds of grammars as models for human language [4]. The weakest kind turned out to give the regular languages again [8]. In 1960, Robert McNaughton and Hisao Yamada gave constructions from expressions to automata and back that are suitable for programs [5]. Our proof of Theorem 5.8 uses their idea of allowing more and more states on the way.

**The program.** In 1968, Ken Thompson published a method to search texts for regular expressions [6]. His program turned the expression into code for a real machine, and this code followed all possible states at the same time, as in Figure 5.2. The construction with one entrance and one exit for each part is usually named after him. Strangely, his editor `ed` and the first `grep` did not use it. They tried one guess after the other, as Russ Cox describes in his history of these programs [9].

**Today.** Many programming languages, editors, and databases contain regular expressions. In compilers, they describe numbers, names, and operators, and generators such as `flex` turn these descriptions into tables.

Where speed matters, the two ways of this chapter compete. Following sets of states needs little memory, and it costs more time for each letter. A DFA needs one look into a table, but it may be huge. The library Hyperscan searches network traffic for thousands of patterns at the same time. According to the paper of its developers, it splits large patterns into plain strings and small automata. It runs these automata, some as DFAs and some as sets of states stored in bits, as in our lab. They measured that the intrusion detection program Snort became 8.7 times faster with it on real traffic [7].

**Practical patterns are not always regular.** The patterns in many languages have additions that no finite automaton can handle, such as "the same word again". And some engines do not use automata at all. They try one guess after the other. Both have a price, and Chapter 7 shows how high it can be.

## Summary

- An NFA may have several arrows for the same symbol, none at all, and arrows that read nothing. It accepts a word if at least one walk that reads the word ends in an accepting state.
- To run an NFA, follow the set of all possible states. These sets are the states of a DFA. So NFAs recognize exactly the regular languages.
- For some languages, an NFA has *n* + 1 states, and every DFA needs at least $`2^n`$.
- Regular expressions are built from letters, ε, and ∅ with "or", "followed by", and star. They have the same power as automata, and there are constructions in both directions.
- Regular grammars are automata in another notation.
- Use DFAs for "not" and "and", and use NFAs or expressions for "followed by" and "any number of times".

This chapter leaves out the question whether a system of laws such as Table 5.2 is enough to prove *all* true equations between expressions. (Arto Salomaa showed in 1966 that a few laws are enough, together with a rule for solving equations [10].) It also leaves out other ways from expressions to automata, for example without empty moves. All of them give the same languages, but with different numbers of states.

## Lab 5: From patterns to machines

**Goal.** Run nondeterministic automata, make them deterministic, and turn regular expressions into automata. At the end, you have a small and correct search tool. **Time:** about 2.5 hours. **Files:** [lab-05.zip](https://leorium.com/toc/downloads/lab-05.zip). Unpack it, and open a terminal in its folder.

```bash
sh run.sh
```

The alphabet is {*a*, *b*, *c*}. An automaton has at most 64 states, and a set of states is one number with 64 bits. State *q* is in the set *s* if `s & BIT(q)` is not 0. The union of two sets is `s | t`.

**Part 1. Predictions (10 minutes).** Fill in `predict.h`.

**Part 2. Follow all runs (40 minutes).** Write `closure`, `step`, and `nfa_accepts`. The test compares with a slow search for a walk, on 400 random automata.

**Part 3. Remove the guess (40 minutes).** Write `determinize`. Keep a list of all sets that you have met, as in the product construction of Lab 4. The test also prints how the languages $`L_n`$ of Theorem 5.4 grow.

**Part 4. Compile expressions (50 minutes).** The file `expr.c` is given. It reads an expression and builds a tree. Write `build`, which adds the states for one node of the tree. It calls itself for the parts. Then try your own patterns:

```bash
build/rx '(a|b)*abb' abb aabb ab
```

It reports 6 states for the deterministic automaton, one more than in Section 5.4. The reason is the letter *c* of our alphabet, which leads to the empty set.

**Questions to answer afterward.** (a) In `build` for `R*`, somebody forgets the empty move from *in* to *out*. Which words are missing for (*ab*)\*, and which for (*a*\**b*)\*? (b) Your `nfa_accepts` calculates a closure after each letter. How could you avoid most of this work? (c) Write an expression for "the 12th letter from the end is an *a*". Its automaton has too many states for our 64 bits. What could be improved?

<details><summary>Solution and answers (open after trying)</summary>

```c
Set closure(const Nfa *m, Set s) {
    for (Set old = 0; old != s;) {              /* until nothing new comes */
        old = s;
        for (int q = 0; q < m->states; q++)
            if (s & BIT(q)) s |= m->next[q][EMPTY];
    }
    return s;
}
Set step(const Nfa *m, Set s, int x) {
    Set t = 0;
    for (int q = 0; q < m->states; q++)
        if (s & BIT(q)) t |= m->next[q][x];
    return closure(m, t);
}
int nfa_accepts(const Nfa *m, const char *w) {
    Set s = closure(m, BIT(m->start));
    for (; *w; w++) s = step(m, s, *w - 'a');
    return (s & m->accept) != 0;
}
```

```c
int determinize(const Nfa *m, Dfa *out) {
    static Set set[MAXD];                       /* state i of the DFA is the set set[i] */
    int n = 1;
    set[0] = closure(m, BIT(m->start));
    out->start = 0;
    for (int i = 0; i < n; i++) {               /* n grows while we find new sets */
        out->accept[i] = (set[i] & m->accept) != 0;
        for (int x = 0; x < LETTERS; x++) {
            Set t = step(m, set[i], x);
            int j = 0;
            while (j < n && set[j] != t) j++;
            if (j == MAXD) return 0;
            if (j == n) set[n++] = t;
            out->next[i][x] = j;
        }
    }
    return out->states = n;
}
```

```c
static void empty(Nfa *m, int from, int to) { m->next[from][EMPTY] |= BIT(to); }

void build(const Expr *e, Nfa *m, int *in, int *out) {
    int i1, o1, i2, o2;
    *in = add(m); *out = add(m);
    switch (e->op) {
    case '0': break;                            /* no way from in to out */
    case '~': empty(m, *in, *out); break;
    case '|':
        build(e->l, m, &i1, &o1); build(e->r, m, &i2, &o2);
        empty(m, *in, i1); empty(m, o1, *out);
        empty(m, *in, i2); empty(m, o2, *out);
        break;
    case '.':
        build(e->l, m, &i1, &o1); build(e->r, m, &i2, &o2);
        empty(m, *in, i1); empty(m, o1, i2); empty(m, o2, *out);
        break;
    case '*':
        build(e->l, m, &i1, &o1);
        empty(m, *in, *out); empty(m, *in, i1);
        empty(m, o1, i1); empty(m, o1, *out);
        break;
    default: m->next[*in][e->op - 'a'] |= BIT(*out);
    }
}
```

The predictions are 11, 1024, 5, 8, and 1. The last one: 0*a* is the empty language, and its star contains only the empty word.

(a) For (*ab*)\*, only the empty word. For (*a*\**b*)\*, the inner star is broken, too. So all words are missing in which some *b* has no *a* directly before it, for example *b* and *abb*, and again the empty word. (b) Calculate the closure of each single state once, before the run, and store it. The closure of a set is the union of the closures of its elements. Or remove the empty moves completely: draw an arrow with *a* from *p* to *r* whenever a walk that reads *a* leads from *p* to *r*, and make the start state accepting if its closure contains an accepting state. (c) The expression is (*a*|*b*|*c*)\**a*(*a*|*b*|*c*)...(*a*|*b*|*c*) with eleven groups at the end. Each group (*a*|*b*|*c*) costs 10 states, for 3 letters and 2 operators, and three arrows between the same two states would do. So build an operator "one of these letters", as real engines do. They call it a *character class*.

</details>

## Quiz 5

Allow 80 minutes, on paper. Questions 8, 9, and 12, like Theorem 5.4, are standard material that you find in many textbooks, for example in [11].

1. Run the NFA of Figure 5.1 on *abaaba* by following sets. Is the word accepted?

2. An NFA has the states 1, 2, and 3. The start is 1, and 3 is accepting. The arrows are 1 –*a*→ 1, 1 –*a*→ 2, 2 –*b*→ 3, 3 –ε→ 1. Use the subset construction. Which language is it, as a regular expression?

3. Write regular expressions over {*a*, *b*}: (a) all words with at least two *a*s, (b) all words of even length, (c) all words in which every *a* is followed directly by at least two *b*s.

4. True or false for all expressions *R* and *S*? Prove or give a counterexample. (a) (*RS*)\* = *R*\**S*\*. (b) *R*\**R*\* = *R*\*. (c) If *R*\* = *S*\*, then *R* = *S*.

5. Someone wants the complement of an NFA's language and exchanges accepting and other states. For which simple property of an NFA is the result always right? Give the smallest example you can find where it is wrong.

6. Follow Theorem 5.8 for a DFA with one state. Which languages are possible, and which expressions come out?

7. The **reverse** of a language *L* is the set of all words of *L* read backward. Prove: if *L* is regular, so is its reverse. Use this and Theorem 5.4 to find a language with a DFA with *n* + 2 states for which every DFA of the reverse needs at least $`2^n`$ states.

8. Let *L* be a regular language over Σ. Let *D* be the set of all words that one gets by deleting exactly one symbol from a word in *L*. Prove that *D* is regular.

9. *Search with typing errors.* Let *L* be the language of an NFA with *n* states and without empty moves. Show that there is an NFA with 2*n* states for all words that have the same length as some word of *L* and differ from it in at most one place. How many states for at most *k* places?

10. For *n* ≥ 1, let $`T_n`$ be the language of all words *xx* with *x* ∈ {*a*, *b*}\* and |*x*| = *n*. Prove that every NFA for $`T_n`$ has at least $`2^n`$ states. So guessing does not always help. *Hint:* for each *x*, look at the state in the middle of an accepting walk.

11. Show that the language of all words of length 2*n* that are *not* in $`T_n`$ has an NFA with $`O(n^2)`$ states. Conclude that an NFA for the complement of a language can be exponentially larger than an NFA for the language itself.

12. An NFA has *n* states and accepts at least one word. Prove that it accepts a word with at most *n* − 1 letters. Is the following also true: if an NFA with *n* states does *not* accept all words over its alphabet, then it rejects a word with at most *n* − 1 letters?

<details><summary>Answers</summary>

1. {*s*}, {*s*, 1}, {*s*, 2}, {*s*, 1, 3}, {*s*, 1, 2}, {*s*, 2, 3}, {*s*, 1, 3}. The last set contains 3, so it is accepted. The third letter from the end is an *a*.

2. The start is {1}. With *a*: {1, 2}. With *b*: ∅. From {1, 2} with *a*: {1, 2}; with *b*: {1, 3} (3, and its closure adds 1). From {1, 3} with *a*: {1, 2}; with *b*: ∅. From ∅, always ∅. Only {1, 3} is accepting. The words are one or more blocks of the form *a*...*ab*: *aa*\**b*(*aa*\**b*)\*.

3. (a) *b*\**ab*\**a*(*a* | *b*)\*. (b) ((*a* | *b*)(*a* | *b*))\*. (c) (*b* | *abb*)\*.

4. (a) False. For *R* = *a* and *S* = *b*, *abab* is only on the left side. (b) True. A sequence of words from *L*(*R*), followed by another one, is again a sequence of words from *L*(*R*). And *R*\* is contained in *R*\**R*\*, because the second part may be empty. (c) False: *R* = *a* and *S* = *a* | *aa*.

5. It is right if for each word there is exactly one walk that reads it from the start state, for example in every DFA. A small example where it is wrong: one state, which is the start and is accepting, no arrows, and the alphabet {*a*}. The language is {ε}. After the exchange, the machine accepts nothing at all. But the complement contains *a*, *aa*, and so on.

6. All symbols lead from the state 1 back to 1. $`R^0_{11}`$ is ε | *a* | *b* | ... with all symbols of Σ, and $`R^1_{11} = R^0_{11} \mid R^0_{11}(R^0_{11})^*R^0_{11}`$, the language of all words. If the state is accepting, this is the result. If not, the result is ∅.

7. Take a DFA for *L*. Turn every arrow around. Make the old start state the only accepting state. Add a new start state, with empty moves to all old accepting states. A walk from the new start to the accepting state is an old accepting walk backward, so it reads the reverse of a word of *L*, and every reverse is read in this way. So this NFA recognizes the reverse, which is regular by Theorem 5.3. For the example, let *L* be the language of all words whose *n*-th letter from the *beginning* is an *a*. A DFA needs *n* + 2 states: count the letters 0, 1, ..., *n* − 1, then go to an accepting state or to a dead state, which are never left. The reverse is $`L_n`$ of Theorem 5.4.

8. Take a DFA for *L*, and make two copies of it, with the states (*q*, 0) and (*q*, 1). Inside each copy, keep all arrows. For each arrow *p* –*a*→ *q* of the DFA, add an empty move from (*p*, 0) to (*q*, 1): the symbol *a* was deleted here. The start is ($`q_0`$, 0), and the accepting states are (*q*, 1) with *q* ∈ *F*. An accepting walk uses exactly one of the empty moves. So it reads a word from which exactly one symbol of a word in *L* is missing, and each such word is read.

9. Take two copies of the NFA. (*q*, *e*) means: the original machine could be in *q*, and *e* errors have been made. Keep all arrows inside each copy. For each arrow *p* –*a*→ *q* and each symbol *b* ≠ *a*, add an arrow with *b* from (*p*, 0) to (*q*, 1). The start is ($`q_0`$, 0). Accepting are (*q*, 0) and (*q*, 1) for *q* ∈ *F*. For at most *k* errors, take *k* + 1 copies: (*k* + 1)*n* states.

10. For each word *x* of length *n*, choose an accepting walk that reads *xx*, and let $`q_x`$ be a state on it after exactly the first *n* letters. Suppose $`q_x = q_y`$ for two different words *x* and *y*. Then take the first part of the walk for *xx* to $`q_x`$ and the second part of the walk for *yy* from $`q_y`$. Together, they are an accepting walk that reads *xy*. But *xy* is not in $`T_n`$, because *x* ≠ *y* and both have the length *n*. This is a contradiction. So the $`2^n`$ states $`q_x`$ are all different.

11. A word $`w_1 \ldots w_{2n}`$ of length 2*n* is not in $`T_n`$ exactly if there is a place *i* ≤ *n* with $`w_i \ne w_{n+i}`$. The NFA guesses *i*. It counts letters up to 2*n*, and it must remember the letter $`w_i`$ for *n* steps. States: (*t*, not yet) for the number *t* of letters read, with 0 ≤ *t* ≤ *n*; (*t*, *c*, *d*) after the guess, where *c* is the remembered letter $`w_i`$ and *d* the number of letters read since the guess, $`w_i`$ included, with 1 ≤ *d* ≤ *n*; and (*t*, done). In a state with *d* = *n*, the next letter is $`w_{n+i}`$. If it is different from *c*, go to "done". Accept (2*n*, done). For given *d*, only the *n* values of *t* from *d* to *n* + *d* − 1 are needed. So there are at most 2*n*² states of the second kind, and a number proportional to *n* of the others. Together, these are *O*(*n*²) states. The complement of this language contains $`T_n`$ and all words with another length than 2*n*. An NFA for it with *m* states gives an NFA for $`T_n`$ with *m* × (2*n* + 1) states: use pairs to count the letters up to 2*n*. By question 10, *m* × (2*n* + 1) ≥ $`2^n`$. So *m* is exponential in *n*.

12. Take a walk from the start state to an accepting state. By Lemma 3.9, there is a path with at most *n* − 1 arrows, and it reads at most *n* − 1 letters. The second statement is false. The shortest rejected word can be much longer than *n*, because it must fail for *all* walks. The subset construction gives only the bound $`2^n - 1`$: a DFA with at most $`2^n`$ states rejects some word, so by the same argument with the complement, a word with at most $`2^n - 1`$ letters. An example over {*a*}: from the start, empty moves lead to one cycle of length 2, one of length 3, and one of length 5. Each cycle accepts all lengths that are *not* divisible by its length. This NFA has 1 + 2 + 3 + 5 = 11 states. The empty word is rejected, so make the start state accepting. Then the shortest rejected word has 30 letters. (No arrow leads back to the start state, so this change adds only the empty word.)

If you missed question 1 or 5, reread Section 5.1; for 2, 5.2; for 3 and 4, 5.3; for 6 and 8, 5.4; and for 7 and 9 to 12, the proofs of Theorems 5.3 and 5.4.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| nondeterministic | 非確定性 | concatenation | 串接 |
| empty move | 空轉移（ε 轉移） | star | 星號運算（Kleene 星號） |
| walk that reads a word | 讀出某字串的路徑 | regular grammar | 正規文法 |
| closure | 閉包 | variable, rule | 變數、規則 |
| subset construction | 子集構造法 | derivation | 推導 |
| regular expression | 正規表示式 | character class | 字元類別 |

## References

1. Albert R. Meyer and Michael J. Fischer, "Economy of Description by Automata, Grammars, and Formal Systems", *12th Annual Symposium on Switching and Automata Theory*, 1971, pp. 188–191. [doi:10.1109/SWAT.1971.11](https://doi.org/10.1109/SWAT.1971.11).
2. Stephen C. Kleene, "Representation of Events in Nerve Nets and Finite Automata", in *Automata Studies*, Princeton University Press, 1956, pp. 3–42. [doi:10.1515/9781400882618-002](https://doi.org/10.1515/9781400882618-002).
3. Michael O. Rabin and Dana Scott, "Finite Automata and Their Decision Problems", *IBM Journal of Research and Development* 3(2), 1959, pp. 114–125. [doi:10.1147/rd.32.0114](https://doi.org/10.1147/rd.32.0114).
4. Noam Chomsky, "Three Models for the Description of Language", *IRE Transactions on Information Theory* 2(3), 1956, pp. 113–124. [doi:10.1109/TIT.1956.1056813](https://doi.org/10.1109/TIT.1956.1056813).
5. Robert McNaughton and Hisao Yamada, "Regular Expressions and State Graphs for Automata", *IRE Transactions on Electronic Computers* EC-9(1), 1960, pp. 39–47. [doi:10.1109/TEC.1960.5221603](https://doi.org/10.1109/TEC.1960.5221603).
6. Ken Thompson, "Regular Expression Search Algorithm", *Communications of the ACM* 11(6), 1968, pp. 419–422. [doi:10.1145/363347.363387](https://doi.org/10.1145/363347.363387).
7. Xiang Wang and others, ["Hyperscan: A Fast Multi-pattern Regex Matcher for Modern CPUs"](https://www.usenix.org/conference/nsdi19/presentation/wang-xiang), *NSDI 2019*. A report by the developers.
8. Noam Chomsky and George A. Miller, "Finite State Languages", *Information and Control* 1(2), 1958, pp. 91–112. [doi:10.1016/S0019-9958(58)90082-2](https://doi.org/10.1016/S0019-9958(58)90082-2).
9. Russ Cox, ["Regular Expression Matching Can Be Simple And Fast"](https://swtch.com/~rsc/regexp/regexp1.html), 2007.
10. Arto Salomaa, "Two Complete Axiom Systems for the Algebra of Regular Events", *Journal of the ACM* 13(1), 1966, pp. 158–169. [doi:10.1145/321312.321326](https://doi.org/10.1145/321312.321326).
11. Michael Sipser, *Introduction to the Theory of Computation*, 3rd edition, Cengage, 2013, Chapter 1.
