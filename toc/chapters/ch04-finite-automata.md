# Chapter 4. Deterministic finite automata

The function `mod3` from Chapter 3 reads a binary number of any length, and it remembers only whether the remainder so far is 0, 1, or 2. A vending machine remembers how much money you have put in. A door lock remembers how many correct digits it has seen. The program that checks whether a file is valid text remembers how many bytes of the current character are still missing.

All of these are the same kind of machine. It reads its input once, one symbol after the other, and it has a fixed, finite number of states. It is the simplest model of a computer in this book, and it works inside many programs that you use every day. In this part of the book we find out exactly what it can do and what it cannot do.

By the end of the chapter you should be able to:

- read and draw a state diagram, and run an automaton by hand and by program;
- design an automaton by asking *what must be remembered*;
- prove that an automaton recognizes a language;
- build automata for "not", "and", and "or" from automata that you already have;
- say precisely which C programs are finite automata in disguise;
- check UTF-8 with a table, and explain why a careless check is a security hole.

You need Chapter 3, above all invariants and induction on strings.

## 4.1 A machine with states

In this part of the book, we often say **word** in place of *string*. Both mean the same. The empty word is the string without symbols.

This is the program `mod3` as a picture. It is now a machine that answers a question: is the binary number divisible by 3?

<figure>
<img src="../figures/fig04-1.svg" width="680" alt="State diagram with states 0, 1, 2. State 0 is the start and accepting. From 0: 0 stays, 1 goes to 1. From 1: 0 goes to 2, 1 goes to 0. From 2: 0 goes to 1, 1 stays.">
<figcaption><b>Figure 4.1</b> A finite automaton for the binary numbers that are divisible by 3. The state is the remainder of the digits read so far.</figcaption>
</figure>

The circles are the **states**. The arrow from nowhere marks the **start state**. The labeled arrows are the **transitions**: in state 1, if the next symbol is 0, go to state 2. A double circle is an **accepting state**. After the last symbol, the machine says yes if it is in an accepting state, and no otherwise.

Follow the word 1011 with your finger. You start in 0 and go to 1, 2, 2, and 2. State 2 is not accepting, so the answer is no. Indeed, 1011 is the number eleven, and eleven is not divisible by 3.

The picture is good for people. A program uses a table.

**Table 4.1** The transitions of Figure 4.1.

| state | 0 | 1 |
|---|---|---|
| 0 (start, accepting) | 0 | 1 |
| 1 | 2 | 0 |
| 2 | 1 | 2 |

```c
static const int next[3][2] = { { 0, 1 }, { 2, 0 }, { 1, 2 } };
static const int accept[3] = { 1, 0, 0 };

int divisible_by_3(const char *w) {
    int q = 0;
    for (int i = 0; w[i]; i++) q = next[q][w[i] - '0'];
    return accept[q];
}
```

```text
110   state 0 -1-> 1 -1-> 0 -0-> 0   yes
1011  state 0 -1-> 1 -0-> 2 -1-> 2 -1-> 2   no
1100  state 0 -1-> 1 -1-> 0 -0-> 0 -0-> 0   yes
empty state 0   yes

```

The loop does not know what the automaton is about. For another language, you change the two tables, and the start state if necessary, but not the loop. And the time is easy to predict: one look into the table for each symbol, whatever the table says.

### The definition

To prove something about *all* such machines, we need to say exactly what they are.

<div class="thm" id="thm-4-1" data-status="definition" data-uses="">

**Definition 4.1 (deterministic finite automaton, DFA).** A DFA consists of five parts:

- a finite, non-empty set *Q* of **states**;
- an alphabet Σ (a finite, non-empty set of symbols);
- a **transition function** δ that gives, for each state *q* and each symbol *a*, exactly one state δ(*q*, *a*);
- a **start state** $`q_0`$ in *Q*;
- a set *F* ⊆ *Q* of **accepting states**.

</div>

δ is the Greek letter delta, and Σ is a capital sigma. *Deterministic* means that there is never a choice and never a gap: for each state and each symbol, there is exactly one next state. The next chapter gives up this condition.

*F* may be empty. Then the machine never says yes. *F* may also contain all states. And the start state may be accepting. Then the empty string is accepted.

Next, we say where the machine is after a whole word. We define it step by step, like the value of a binary string in Chapter 3.

<div class="thm" id="thm-4-2" data-status="definition" data-uses="4.1">

**Definition 4.2 (acceptance, regular language).** Let *M* be a DFA. For a state *q* and a word *w*, the state δ\*(*q*, *w*) is defined by

- δ\*(*q*, empty word) = *q*, and
- δ\*(*q*, *wa*) = δ(δ\*(*q*, *w*), *a*) for a word *w* and a symbol *a*.

*M* **accepts** *w* if δ\*($`q_0`$, *w*) is in *F*. The language of all words over Σ that *M* accepts is called *L*(*M*). We say that *M* **recognizes** *L*(*M*). A language over Σ is **regular** if some DFA with the alphabet Σ recognizes it.

</div>

In C, δ is the table, and δ\* is the loop. The sequence of states on the way is called the **run** of *M* on *w*. The alphabet belongs to the machine. If a word contains a symbol that the machine does not know, the machine cannot read it.

A machine recognizes exactly one language: all the words that it accepts, and no others. A machine that accepts *every* word also accepts all numbers divisible by 3, but it does not recognize this language, because it accepts too much.

The following fact is used all the time: you may stop anywhere in a word, write down the state, and go on later.

<div class="thm" id="thm-4-3" data-status="proved" data-uses="4.2 3.1">

**Lemma 4.3 (reading in two parts).** For every state *q* and all words *x* and *y*, δ\*(*q*, *xy*) = δ\*(δ\*(*q*, *x*), *y*).

</div>
<div class="proof">

*Idea.* Induction on the length of *y*. The last symbol is read last in both cases.

1. *Base.* If *y* is empty, then *xy* = *x*, and both sides are δ\*(*q*, *x*).
2. *Step.* Let *y* = *wa* with a symbol *a*, and suppose the claim holds for *w*.
3. By definition, δ\*(*q*, *xwa*) = δ(δ\*(*q*, *xw*), *a*).
4. By the hypothesis, this is δ(δ\*(δ\*(*q*, *x*), *w*), *a*).
5. By definition again, now from the state δ\*(*q*, *x*), this is δ\*(δ\*(*q*, *x*), *wa*). This is the right side.

</div>

So the state is *everything* that the machine knows about the past. If two words *x* and *x'* lead to the same state, the machine can never tell them apart again, whatever comes afterward. Keep this sentence in mind. In Chapter 6 it shows what finite automata cannot do.

### Check yourself

1. Run the automaton of Figure 4.1 on 10010. What is the number, and is the answer right?
2. How many tables are there for a DFA with 3 states and the alphabet {0, 1}?
3. Which language does the automaton of Figure 4.1 recognize if state 1 is the accepting state in place of 0?

<details><summary>Answers</summary>

1. The states are 0, 1, 2, 1, 0, 0. It accepts. The number is 18.
2. The table has 6 entries with 3 possibilities each: $`3^6`$ = 729. (With the choice of the start state and of the accepting states, there are 729 × 3 × 8 = 17,496 automata.)
3. The binary numbers with the remainder 1.

</details>

## 4.2 Designing an automaton

How do you find an automaton for a given language? By Lemma 4.3, two beginnings of a word may share a state only if the same endings are good for both. So ask: **which facts about the past can still change the answer?** Remember these facts, and forget everything else. Each possible combination of facts is a state. (Michael Sipser's textbook gives similar advice: play the machine yourself, and ask what you must remember [9].)

*Example.* The words over {0, 1} that contain 101. If you have seen 101 somewhere, remember just that. Otherwise remember how much of 101 you have at the moment: nothing, or 1, or 10.

<figure>
<img src="../figures/fig04-2.svg" width="680" alt="State diagram for words that contain 101. State a: nothing useful yet. State b: the last symbol is 1. State c: the last two symbols are 10. State d: 101 was seen, accepting.">
<figcaption><b>Figure 4.2</b> An automaton for the words that contain 101. Below each state is what it remembers.</figcaption>
</figure>

The arrows that go forward are easy. The others need care. In state *b* you have a 1, and another 1 arrives. You do not go back to *a*, because the new 1 may be the beginning of 101. In state *c* you have 10, and a 0 arrives. Now you have nothing, because a word that ends with 00 ends neither with 1 nor with 10.

### Proving that it is right

For each state, write down which words lead to it. If this list of claims is right, the automaton is right. This is the method of invariants from Chapter 3, and we state it once for all automata.

<div class="thm" id="thm-4-4" data-status="proved" data-uses="4.2 3.1">

**Theorem 4.4 (states with a meaning).** Let *M* be a DFA over Σ, and let *L* be a language over Σ. Suppose that for each state *q* there is a predicate $`P_q`$ on words, such that

- **(start)** $`P_{q_0}`$ is true for the empty word;
- **(step)** for every state *q*, every symbol *a*, and every word *w*: if $`P_q(w)`$ is true, then $`P_r(wa)`$ is true for the state *r* = δ(*q*, *a*);
- **(end)** for every state *q* and every word *w* with $`P_q(w)`$: *w* is in *L* if and only if *q* is accepting.

Then *M* recognizes *L*.

</div>
<div class="proof">

*Idea.* By induction, the predicate of the current state is always true. At the end, it gives the answer.

1. We show for every word *w*: if *q* = δ\*($`q_0`$, *w*), then $`P_q(w)`$ is true. We use induction on the length of *w*.
2. *Base.* For the empty word, the state is $`q_0`$, and $`P_{q_0}`$ is true for it by (start).
3. *Step.* Let the claim hold for *w*, and let *a* be a symbol. Let *q* be the state after *w*. By the hypothesis, $`P_q(w)`$ is true. The state after *wa* is *r* = δ(*q*, *a*). By (step), $`P_r(wa)`$ is true.
4. Now let *w* be any word, and let *q* be the state after *w*. By step 1, $`P_q(w)`$ is true. By (end), *w* is in *L* if and only if *q* is accepting, that is, if and only if *M* accepts *w*.

</div>

**Table 4.2** The meaning of the states of Figure 4.2.

| state | $`P_q(w)`$ |
|---|---|
| *a* | *w* does not contain 101, and *w* is empty, or is 0, or ends with 00 |
| *b* | *w* does not contain 101, and *w* ends with 1 |
| *c* | *w* does not contain 101, and *w* ends with 10 |
| *d* | *w* contains 101 |

<div class="thm" id="thm-4-5" data-status="proved" data-uses="4.4">

**Lemma 4.5.** The automaton of Figure 4.2 recognizes the language of all words over {0, 1} that contain 101.

</div>
<div class="proof">

*Idea.* Check the three conditions of Theorem 4.4 for Table 4.2.

1. *(start)* The empty word does not contain 101, and it is empty. So $`P_a`$ is true for it.
2. *(end)* The words with $`P_d`$ contain 101, and *d* is accepting. The words with $`P_a`$, $`P_b`$, or $`P_c`$ do not contain 101, and these states are not accepting.
3. *(step)*, state *d*. If *w* contains 101, so do *w*0 and *w*1. Both arrows stay in *d*.
4. *(step)*, the states *a*, *b*, and *c*. Here *w* does not contain 101. So *wa* contains 101 only if the last three symbols are 101, that is, if *w* ends with 10 and the new symbol is 1.
5. State *a*. *w* does not end with 10, so *w*0 and *w*1 do not contain 101. *w*1 ends with 1, and we go to *b*. *w*0 is 0, or 00, or ends with 000. In each case, *w*0 is 0 or ends with 00, and we stay in *a*.
6. State *b*. *w* ends with 1, so *w*0 and *w*1 do not contain 101. *w*0 ends with 10, and we go to *c*. *w*1 ends with 1, and we stay in *b*.
7. State *c*. *w* ends with 10. *w*1 contains 101, and we go to *d*. *w*0 does not contain it and ends with 00, and we go to *a*.
8. All conditions hold, and Theorem 4.4 gives the claim.

</div>

Such a proof is dull, and that is its strength. A few small cases replace infinitely many words. If one of the cases fails, then either the automaton has a bug, or the meaning that you wrote down is wrong or too weak. Look for a word that leads to the state but does not fit its meaning. It tells you which.

### Two more tricks

*A state for hopeless cases.* If the word must begin with 1, and it begins with 0, nothing can save it. Go to a state that is not accepting and that you never leave. It is called a **dead state**.

*Several things at once.* If you must remember whether the number of 0s is even *and* what the last symbol was, use pairs as states. This is so useful that the next section makes a theorem of it.

### Check yourself

1. Design an automaton for the words over {0, 1} that end with 01. What must be remembered?
2. What does an automaton remember for "the length is divisible by 4"? How many states?
3. In Figure 4.2, somebody lets the arrow with 1 in state *b* go to *a*. Give a word for which the answer becomes wrong.

<details><summary>Answers</summary>

1. Whether the word ends with 01, or else ends with 0, or neither. Three states: *n* (neither, start), *z* (ends with 0), *y* (ends with 01, accepting). Transitions: *n* –0→ *z*, *n* –1→ *n*, *z* –0→ *z*, *z* –1→ *y*, *y* –0→ *z*, *y* –1→ *n*.
2. The remainder when the length is divided by 4 (one says: the length **modulo** 4). Four states.
3. For example 1101. The states would be *a*, *b*, *a*, *a*, *b*, but the word contains 101.

</details>

## 4.3 Building automata from automata

A program for "not", "and", and "or" would be a good library: build two simple automata, and let the computer combine them. This section shows that it always works.

<div class="thm" id="thm-4-6" data-status="proved" data-uses="4.2">

**Theorem 4.6 (complement).** If a language *L* over Σ is regular, then so is its complement, the language of all words over Σ that are not in *L*.

</div>
<div class="proof">

*Idea.* Exchange yes and no.

1. Let *M* be a DFA that recognizes *L*. Let *M'* be the same DFA, but with the accepting states *Q* ∖ *F* in place of *F*.
2. For every word *w*, both machines are in the same state *q* after reading *w*, because they have the same start state and the same transitions.
3. *M'* accepts *w* if and only if *q* is not in *F*, that is, if and only if *M* does not accept *w*.
4. So *M'* recognizes the complement of *L*.

</div>

This looks too simple to be worth a theorem. But step 2 uses that the machine is always in *exactly one* state, so it needs a deterministic machine. In the next chapter, the same exchange can give a wrong result.

For "and", we need both automata at the same time. Reading the word twice is not possible. So run them side by side.

<figure>
<img src="../figures/fig04-3.svg" width="680" alt="Two automata with two states each, one at the top and one at the left. Their product is a square of four states. The first part of a pair moves as in the automaton at the top, the second as in the one at the left.">
<figcaption><b>Figure 4.3</b> The product of two automata. <i>A</i> remembers whether the number of 0s is even (<i>E</i>) or odd (<i>O</i>), and <i>B</i> whether the last symbol was a 1 (<i>s</i>) or not (<i>n</i>). State <i>Es</i> means: <i>A</i> is in <i>E</i>, and <i>B</i> is in <i>s</i>. Only <i>Es</i> is accepting here, so the product recognizes the words with an even number of 0s that end with 1.</figcaption>
</figure>

<div class="thm" id="thm-4-7" data-status="proved" data-uses="4.2 3.1">

**Theorem 4.7 (product construction).** Let *A* and *B* be languages over Σ that are recognized by DFAs with the alphabet Σ and with *m* and *n* states. Then *A* ∩ *B*, *A* ∪ *B*, and *A* ∖ *B* are regular, and each is recognized by a DFA with *m* × *n* states.

</div>
<div class="proof">

*Idea.* The state of the new machine is a pair: the state of the first machine and the state of the second.

1. Let $`M_A`$ have the states $`Q_A`$, the transition function $`\delta_A`$, the start state $`s_A`$, and the accepting states $`F_A`$, and let $`M_B`$ have the states $`Q_B`$, the transition function $`\delta_B`$, the start state $`s_B`$, and the accepting states $`F_B`$.
2. The new machine has all pairs (*p*, *q*) with *p* ∈ $`Q_A`$ and *q* ∈ $`Q_B`$ as states. These are *m* × *n*. The start state is ($`s_A`$, $`s_B`$). On the symbol *a*, it goes from (*p*, *q*) to ($`\delta_A`$(*p*, *a*), $`\delta_B`$(*q*, *a*)).
3. *Claim:* after reading *w*, the new machine is in the state (*p*, *q*), where *p* is the state of $`M_A`$ after *w*, and *q* is the state of $`M_B`$ after *w*. We use induction on the length of *w*.
4. For the empty word, the state is ($`s_A`$, $`s_B`$). If the claim holds for *w*, then on the next symbol *a* each part of the pair moves exactly as its machine does. So the claim holds for *wa*.
5. Now choose the accepting pairs. For *A* ∩ *B*: all (*p*, *q*) with *p* ∈ $`F_A`$ and *q* ∈ $`F_B`$. For *A* ∪ *B*: *p* ∈ $`F_A`$ or *q* ∈ $`F_B`$. For *A* ∖ *B*: *p* ∈ $`F_A`$ and *q* ∉ $`F_B`$.
6. By the claim, *p* ∈ $`F_A`$ says that *w* ∈ *A*, and *q* ∈ $`F_B`$ says that *w* ∈ *B*. So the new machine accepts *w* exactly if *w* is in *A* ∩ *B*, in *A* ∪ *B*, or in *A* ∖ *B*.

</div>

We say that the class of regular languages is **closed** under complement, intersection, union, and difference: if you apply these operations to regular languages, you never leave the class.

The theorem gives *m* × *n* states. Often, some pairs are never reached from the start. For example, let *A* be "divisible by 3" and *B* "divisible by 9". If the remainder modulo 9 is 4, the remainder modulo 3 must be 1. Of the 27 pairs, only 9 are reached. A program begins with the start pair and adds only the pairs that it meets. You will write it in the lab.

### Finite languages

<figure>
<img src="../figures/fig04-4.svg" width="680" alt="A tree for the words 0, 01, 110. The states are the empty word, 0, 1, 01, 11, 110. The three words are accepting. All other arrows go to a state called dead, which is not drawn.">
<figcaption><b>Figure 4.4</b> An automaton for the language {0, 01, 110}. Each state is a beginning of one of the words.</figcaption>
</figure>

<div class="thm" id="thm-4-8" data-status="proved" data-uses="4.4">

**Lemma 4.8 (finite languages).** Every finite language is regular.

</div>
<div class="proof">

*Idea.* Remember the whole word, as long as it can still become one of the finitely many words.

1. Let *L* be finite. If *L* is empty, take a DFA with one state that is not accepting. From now on, let *L* have at least one word.
2. A **prefix** of a word *v* is a word *x* such that *v* = *xy* for some word *y*. (So the empty word and *v* itself are prefixes of *v*.) Let *P* be the set of all prefixes of all words in *L*. It is finite, because a word of length *n* has *n* + 1 prefixes.
3. The states are the elements of *P*, and one more state, dead. The start state is the empty word. On the symbol *a*, go from *x* to *xa* if *xa* ∈ *P*, and to dead otherwise. Dead is never left. The accepting states are the words of *L*.
4. We use Theorem 4.4. For *x* ∈ *P*, let $`P_x(w)`$ be "*w* = *x*". For dead, let it be "*w* is not in *P*".
5. *(start)* holds, because the empty word is in *P* and leads to its own state.
6. *(step)* From *w* = *x* we go to *xa* if it is in *P*, which is right, and to dead if it is not in *P*, which is right, too. If *w* is not in *P*, then *wa* is not in *P* either, because every prefix of a word in *P* is in *P*.
7. *(end)* In state *x* the word is *x*, and it is accepted exactly if *x* ∈ *L*. In dead, the word is not in *P*, so it is not in *L*, and dead is not accepting.

</div>

A dictionary with 100,000 words is one automaton. To look up a word takes as many steps as the word has letters, however large the dictionary is.

### Check yourself

1. In Figure 4.3, which states must be accepting for "an even number of 0s *or* the last symbol is 1"?
2. *A* and *B* are regular. Is the language of all words that are in exactly one of them regular?
3. Someone proposes for *A* ∪ *B*: "Run $`M_A`$. If it says no at the end, run $`M_B`$." Why is this not a DFA?

<details><summary>Answers</summary>

1. *En*, *Es*, and *Os*.
2. Yes. Use the product, and accept a pair if exactly one of its parts is accepting. Or write the language as (*A* ∖ *B*) ∪ (*B* ∖ *A*), and use Theorem 4.7 three times.
3. At the end of the word, it has been read. $`M_B`$ would have to read it a second time.

</details>

## 4.4 Which programs are finite automata?

In Chapter 1 we met programs with finite memory. Now we can say exactly what they can do, if they read their input only once.

A **one-pass program** gets its input symbol by symbol, by calling a function such as `getchar`. It cannot go back. After the last symbol, each further call returns the special value `EOF`, "end of file". The program may stop and answer at any time, even before the end of the input.

Its **memory state** is everything on which its future depends, besides the input that is still to come. This includes the values of all its variables, everything that it has stored with `malloc`, the place in the program, and the function calls that have not returned yet. We say that a one-pass program has **finite memory** if there is a number *N* such that, for all inputs together, at most *N* different memory states occur at the moments when it asks for the next symbol.

<div class="thm" id="thm-4-9" data-status="proved" data-uses="4.2 3.1">

**Theorem 4.9 (finite memory means regular).** A language over an alphabet Σ is regular if and only if it is decided by a one-pass program with finite memory.

</div>
<div class="proof">

*Idea.* The memory states *are* the states of the automaton.

1. *First direction.* Let a DFA recognize the language. Write its table into the program, and let the loop be `while ((c = getchar()) != EOF) q = next[q][c];`. At the end, answer `accept[q]`. This program decides the language. When it asks for a symbol, it is always at the same place, and only *q* and the last symbol *c* can vary. (Give *c* some fixed value at the beginning.) So there are at most |*Q*| × (|Σ| + 1) memory states.
2. *Second direction.* Let *P* be a one-pass program with finite memory that decides *L*. For every input, *P* stops with the right answer.
3. We build a DFA. Its states are the memory states that occur in runs of *P* at the moments when it asks for the next symbol, *before* it has seen `EOF`. There are finitely many. We add two more states, YES and NO.
4. *Transitions.* Let *m* be such a memory state. Some input *u* brings *P* to *m*, after it has read exactly the symbols of *u*. Now give it the symbol *a*. What *P* does next depends only on *m* and *a*. There are three cases: it asks for another symbol, in a memory state *m'*; or it stops with yes; or it stops with no. Let δ(*m*, *a*) be *m'*, YES, or NO. *P* cannot run forever without asking again, because it stops on every input that begins with *ua*. YES and NO are never left.
5. *Start state.* It is the memory state at the first request. If *P* stops before it asks for anything, the start state is YES or NO.
6. *Accepting states.* YES is accepting, and NO is not. A memory state *m* is accepting if *P*, continued from *m* with `EOF` at each further request, stops with yes. (It does stop, because it decides *L*.)
7. *The DFA is right.* By induction on the length of *w*, after the word *w* the DFA is in the memory state in which *P* asks for the next symbol after *w*, or, if *P* has stopped before that, in YES or NO, according to its answer. This holds for the empty word by step 5, and step 4 carries it from *w* to *wa*.
8. So by step 6, the DFA accepts *w* if and only if *P* says yes on the input *w*, that is, if and only if *w* ∈ *L*.

</div>

Note what the theorem does not require. The program may have loops, functions, and a hundred variables. If the number of memory states has a limit that does not depend on the input, its language is regular.

But do not forget the function calls. A function that calls itself can remember much with very few variables, because each call that has not returned yet is remembered, too. Quiz question 13 shows such a program.

And note what it excludes. A program that *counts* the symbols of an input of any length does not have finite memory, because the counter takes more and more values. A real `long` has only 64 bits, of course. So a real program with a few variables of type `long` has finite memory. But one such variable alone can have $`2^{64}`$ values, and an automaton with so many states says nothing useful about the program. It is often better to imagine a counter without a limit, and later chapters do that.

### Check yourself

1. Is there a one-pass program with finite memory that decides whether the first and the last symbol of a word are the same? (Let the answer for the empty word be yes.)
2. A program reads its input into an array and then checks whether it is a palindrome. Does it have finite memory?

<details><summary>Answers</summary>

1. Yes. It remembers the first symbol and the latest symbol. For {0, 1}, five states are enough: the start, and four pairs.
2. No. For longer inputs, the array has more and more possible contents. This program is not a finite automaton. That does not yet prove that no *other* program with finite memory can do it. Chapter 6 gives such a proof.

</details>

## 4.5 A real automaton: UTF-8

Text on the web is stored in a form called UTF-8. In December 2026, a survey found it on 99.1% of the websites whose encoding it knew [10]. A **code point** is the number of a character, for example 65 for A and 20,013 for 中. UTF-8 writes each code point as one to four bytes. We write bytes with two hexadecimal digits, from 00 to FF.

| character | code point | bytes |
|---|---|---|
| A | 41 (hexadecimal) | 41 |
| é | E9 | C3 A9 |
| 中 | 4E2D | E4 B8 AD |
| 😀 | 1F600 | F0 9F 98 80 |

The first byte says how many bytes follow. The bytes that follow are always between 80 and BF. But not every sequence of this shape is allowed. Each code point must be written in its *shortest* form. The numbers D800 to DFFF are not allowed, because another encoding, UTF-16, needs them for itself. And there are no code points above 10FFFF.

**Table 4.3** Valid UTF-8: the first byte, and what must follow it. A **tail** is any byte from 80 to BF.

| first byte | then | code points | why there is a restriction |
|---|---|---|---|
| 00–7F | nothing | 0–7F | |
| C2–DF | tail | 80–7FF | C0 and C1 would encode numbers below 80 |
| E0 | A0–BF, tail | 800–FFF | 80–9F would encode numbers below 800 |
| E1–EC, EE–EF | tail, tail | 1000–CFFF, E000–FFFF | |
| ED | 80–9F, tail | D000–D7FF | D800–DFFF are reserved for UTF-16 |
| F0 | 90–BF, tail, tail | 10000–3FFFF | 80–8F would encode numbers below 10000 |
| F1–F3 | tail, tail, tail | 40000–FFFFF | |
| F4 | 80–8F, tail, tail | 100000–10FFFF | larger numbers are not code points |

All other bytes are not allowed as a first byte. What must a program remember while it checks a text? Only what may come next. That gives eight states and a dead state.

<figure>
<img src="../figures/fig04-5.svg" width="680" alt="The automaton for UTF-8. From the start state, bytes 00 to 7F return to it. The other first bytes lead to states that wait for one, two, or three more bytes. E0, ED, F0, and F4 have states of their own, because their second byte is restricted.">
<figcaption><b>Figure 4.5</b> The automaton for UTF-8. T1, T2, and T3 wait for one, two, and three tails. Every arrow that is not drawn goes to a dead state. A text is valid if the automaton is in the start state at the end.</figcaption>
</figure>

Why so strict? Consider the bytes C0 AE. If a program follows only the general shape and puts the bits together, it gets the number 2E, which is a period. So this program reads two different byte strings as the same text. Here is what can happen. A server must not give out files from outside its folder. So it refuses names that contain `../`, "one folder up". But it searches in the *bytes*, and only later another part of the server decodes them, carelessly:

```text
bytes:              2E C0 AE 2F 78
search for "../":   not found
after decoding:     ../x
search for "../":   found

```

This is not an invented example. The standard for UTF-8 describes exactly this trick, and it reports that a widespread virus used it against web servers in 2001 [1]. With the automaton, the text would have been refused at the byte C0.

### Check yourself

1. Which of these byte strings are valid: (a) 41 C3 A9, (b) C3 41, (c) E4 B8, (d) ED A0 80?
2. A file arrives in blocks of 64 kilobytes, and a character may be cut at the end of a block. How much must the program keep from one block to the next?

<details><summary>Answers</summary>

1. Only (a). In (b), after C3 a tail must follow, and 41 is not one. In (c), one byte is missing at the end. In (d), after ED the next byte may be at most 9F.
2. Only the state. By Lemma 4.3, reading in two parts gives the same result.

</details>

## From idea to use

**Nerve cells and pure mathematics.** In 1943, Warren McCulloch and Walter Pitts described networks of idealized nerve cells that are either on or off [2]. Stephen Kleene asked which inputs such networks can recognize, and published in 1956 what we now call regular languages and regular expressions [3]. In 1959, Michael Rabin and Dana Scott gave finite automata the form that textbooks still use, with the product construction, and with the nondeterministic machines of our next chapter [4].

**Search in texts.** In 1975, Alfred Aho and Margaret Corasick built one automaton for many keywords at once, related to our Figure 4.4 [5]. It searches a text for all keywords in a single pass. Their paper reports that a program for searching a library became 5 to 10 times faster. The intrusion detection system Suricata, which watches network traffic for many patterns at once, offers this automaton as one of its search methods [11].

**Regular expression engines.** The library RE2 of Google searches with DFAs, among other methods. A comment in its source code describes the main loop in one line: for each byte *c*, execute "s = s->next[c]" [6]. This is the loop of Section 4.1. Chapter 7 opens such an engine.

**Text encodings.** Björn Höhrmann published a small decoder for UTF-8 that is driven by a table with nine states, numbered 0 to 8. The table in the lab has nine states, too [7].

**Hardware and protocols.** Digital circuits have memory cells and a clock. At each tick, the new contents depend on the old contents and on the input. So every such circuit without a further memory is a finite automaton, usually with an output in each step. (Such machines come at the end of Chapter 7.) Network protocols are described in the same way. The standard for TCP, on which much of the web runs, contains a state diagram of a connection, with states such as LISTEN and ESTABLISHED [8].

**The limit.** A product of ten automata with ten states each can have ten billion states. This is called **state explosion**. It is the main practical problem when one checks systems with many parts by automata.

## Summary

- A DFA has finitely many states and reads its input once. For each state and symbol there is exactly one next state. It accepts if it ends in an accepting state.
- A language is regular if some DFA recognizes it, that is, accepts exactly its words.
- To design a DFA, ask what must be remembered. To prove it correct, give each state a meaning, and check start, step, and end.
- The complement needs only an exchange of the accepting states. For "and", "or", and "but not", run two machines side by side, with pairs as states.
- All finite languages are regular.
- One-pass programs with finite memory decide exactly the regular languages.
- A UTF-8 checker is an automaton with nine states. Its strictness is a matter of security.

This chapter leaves out how to find the *smallest* automaton for a language, how to compare two automata, and how to show that a language is *not* regular. All three come in Chapter 6. Machines that go back and forth on their input are also left out. With finite memory, they recognize no more than the regular languages [4], and we do not prove that.

## Lab 4: An automata library

**Goal.** Write a small library for DFAs, design four automata, combine them by program, and check real files. **Time:** about 2.5 hours. **Files:** [lab-04.zip](https://leorium.com/toc/downloads/lab-04.zip). Unpack it, and open a terminal in its folder.

```bash
sh run.sh
```

**Part 1. Predictions (10 minutes).** Fill in `predict.h`.

**Part 2. Run (15 minutes).** Write `run`, which is δ\*, and `accepts`.

**Part 3. Design (45 minutes).** Draw each automaton on paper first, with the meaning of each state. Then fill in its table with a loop or by hand. The test tries all words up to length 15, and prints the first one with a wrong answer.

**Part 4. Combine (45 minutes).** Write `complement` and `product`. The product must contain only pairs that some word reaches. *Hint:* keep a list of the pairs that you have met, beginning with the start pair. Go through the list, and add each new pair at its end.

**Part 5. UTF-8 (30 minutes).** Fill in the table of Figure 4.5 for all 256 bytes. The test tries *all* texts of up to three bytes, more than 16 million. Then check a file of your own:

```bash
build/utf8 lab.c
```

**Questions to answer afterward.** (a) Why do we need the condition "at most 8 states" for `third_from_end`? Is there an automaton with 7? (b) Build the product of `even_and_no_11` with its own complement, with "and". What does it recognize? What can you conclude if your program finds no reachable accepting state in a product? (c) `utf8` accepts all valid texts. Could a one-pass program with finite memory also check that a text contains equally many opening and closing parentheses?

<details><summary>Solution and answers (open after trying)</summary>

```c
int run(const Dfa *m, int q, const unsigned char *w, size_t n) {
    for (size_t i = 0; i < n; i++) q = m->next[q][w[i]];
    return q;
}
int accepts(const Dfa *m, const unsigned char *w, size_t n) {
    return m->accept[run(m, m->start, w, n)];
}
```

```c
/* State 2p + e for p, e in {0, 1}: p is the parity of the 0s, and e says whether the last symbol was a 1. State 4: 11 was seen. */
void even_and_no_11(Dfa *m) {
    begin(m, 5, 2);
    for (int p = 0; p < 2; p++)
        for (int e = 0; e < 2; e++) {
            m->next[2 * p + e][0] = (unsigned char)(2 * !p);
            m->next[2 * p + e][1] = (unsigned char)(e ? 4 : 2 * p + 1);
            m->accept[2 * p + e] = !p;
        }
    m->next[4][0] = m->next[4][1] = 4;
}

/* The state is the number made of the last three symbols. Before the beginning we imagine 0s. */
void third_from_end(Dfa *m) {
    begin(m, 8, 2);
    for (int q = 0; q < 8; q++)
        for (int a = 0; a < 2; a++) {
            m->next[q][a] = (unsigned char)((2 * q + a) % 8);
            m->accept[q] = q >= 4;
        }
}

/* The state is the remainder. */
void divisible_by_5(Dfa *m) {
    begin(m, 5, 2);
    for (int q = 0; q < 5; q++)
        for (int a = 0; a < 2; a++) m->next[q][a] = (unsigned char)((2 * q + a) % 5);
    m->accept[0] = 1;
}
```

```c
void complement(Dfa *m) {
    for (int q = 0; q < m->states; q++) m->accept[q] = !m->accept[q];
}

int product(const Dfa *a, const Dfa *b, Op *op, Dfa *out) {
    static int number[MAXQ][MAXQ];      /* the state for the pair (p, q), or -1 */
    int p[MAXQ], q[MAXQ], n = 1;        /* state i stands for the pair (p[i], q[i]) */
    memset(number, -1, sizeof number);
    begin(out, 0, a->symbols);
    p[0] = a->start; q[0] = b->start; number[p[0]][q[0]] = 0;
    for (int i = 0; i < n; i++) {       /* n grows while we find new pairs */
        out->accept[i] = op(a->accept[p[i]], b->accept[q[i]]) != 0;
        for (int s = 0; s < a->symbols; s++) {
            int x = a->next[p[i]][s], y = b->next[q[i]][s];
            if (number[x][y] < 0) {
                if (n == MAXQ) return 0;
                p[n] = x; q[n] = y; number[x][y] = n++;
            }
            out->next[i][s] = (unsigned char)number[x][y];
        }
    }
    out->states = n;
    return 1;
}
```

```c
static void edge(Dfa *m, int from, int first, int last, int to) {
    for (int b = first; b <= last; b++) m->next[from][b] = (unsigned char)to;
}

void utf8(Dfa *m) {
    /* T1, T2, T3: one, two, three more bytes 80 to BF. The others allow less for the next byte. */
    enum { START, T1, T2, T3, E0, ED, F0, F4, DEAD };
    begin(m, 9, 256);
    memset(m->next, DEAD, sizeof m->next);
    edge(m, START, 0x00, 0x7F, START);
    edge(m, START, 0xC2, 0xDF, T1);
    edge(m, START, 0xE1, 0xEF, T2);
    edge(m, START, 0xE0, 0xE0, E0);
    edge(m, START, 0xED, 0xED, ED);
    edge(m, START, 0xF1, 0xF3, T3);
    edge(m, START, 0xF0, 0xF0, F0);
    edge(m, START, 0xF4, 0xF4, F4);
    edge(m, T1, 0x80, 0xBF, START);
    edge(m, T2, 0x80, 0xBF, T1);
    edge(m, T3, 0x80, 0xBF, T2);
    edge(m, E0, 0xA0, 0xBF, T1);        /* smaller: would fit into two bytes */
    edge(m, ED, 0x80, 0x9F, T1);        /* larger: reserved for UTF-16 */
    edge(m, F0, 0x90, 0xBF, T2);        /* smaller: would fit into three bytes */
    edge(m, F4, 0x80, 0x8F, T2);        /* larger: beyond the last code point */
    m->accept[START] = 1;
}
```

The predictions are 4, 5, 12, 1000, and 3. (The words of length 3 with a value divisible by 3 are 000, 011, and 110.)

(a) The limit makes you find a good design. There is no automaton with 7 states. This is question 7 of the quiz. (b) It recognizes the empty language, because no word is in a language and in its complement. If no accepting state of a product with "and" can be reached, the two languages have no word in common. This is a way to *prove* something about two automata by program. (c) It seems that one must count, and the number has no limit. That is no proof yet. Chapter 6 proves that it is impossible.

</details>

## Quiz 4

Allow 85 minutes, on paper. Questions 7, 8, and 12 are versions of standard exercises, which you find in many textbooks, for example in [9].

1. Run the automaton of Figure 4.2 on 1100101. Write down all states.

2. Design a DFA over {0, 1} for the words in which every 1 is followed directly by a 0. Say what each state means. Is the empty word in the language?

3. A DFA over {*a*, *b*} has the states 0 and 1. State 0 is the start and is accepting. The symbol *a* changes the state, and *b* does not. Which language does it recognize?

4. How many states does the product construction give for "the number of 0s is divisible by 4, and the number of 1s is divisible by 6"? Are all of them reached?

5. Let *M* be a DFA in which *every* state is accepting. Which language does it recognize? Is the converse true: if a DFA recognizes this language, is every state accepting?

6. Use Theorem 4.4 to prove that the automaton of Figure 4.1 recognizes the binary numbers that are divisible by 3. Give the predicates.

7. Prove: every DFA for the words over {0, 1} whose third symbol from the end is a 1 has at least 8 states. *Hint:* look at the 8 words of length 3. Suppose that two of them lead to the same state.

8. Let *L* be a regular language over {0, 1}. Prove that the language of all *w* with 1*w* ∈ *L* is regular.

9. Let *L* be regular. Prove that the language of all words *w* for which *every* prefix of *w*, including the empty word and *w* itself, is in *L* is regular.

10. Binary numbers arrive with the *last* digit first: the word 011 means 0 × 1 + 1 × 2 + 1 × 4 = 6. (a) Design a DFA with six states for "divisible by 3" that remembers the remainder and the weight of the next digit modulo 3. (b) Show that three states are enough.

11. Let *A* and *B* be regular languages over Σ. For a word *w*, let odd(*w*) be the word made of its 1st, 3rd, 5th, ... symbol, and even(*w*) the word made of its 2nd, 4th, 6th, ... symbol. For example, odd(*abcde*) = *ace* and even(*abcde*) = *bd*. Prove that the language of all *w* with odd(*w*) ∈ *A* and even(*w*) ∉ *B* is regular.

12. Let *L* be a regular language over the alphabet {1} with only one symbol. (a) Prove that there are numbers *N* ≥ 0 and *p* ≥ 1 such that for every *n* ≥ *N*: $`1^n`$ ∈ *L* if and only if $`1^{n+p}`$ ∈ *L*. ($`1^n`$ is the word of *n* ones.) (b) Conclude that the language of all $`1^n`$ for which *n* is a square is not regular.

13. The following one-pass program decides whether a word over { (, ) } is correctly nested, like ( ( ) ) ( ). It has one variable, `c`. In all runs together, only four pairs of a value of `c` and a place in the program occur at the moments when it calls `getchar`. Does it follow by Theorem 4.9 that this language is regular? Find the flaw.

    ```c
    int c;                                     /* the last symbol */
    void no(void) { puts("no"); exit(0); }
    void nested(void) {
        while (c == '(') {
            c = getchar();
            nested();
            if (c != ')') no();
            c = getchar();
        }
    }
    int main(void) {
        c = getchar();
        nested();
        puts(c == EOF ? "yes" : "no");
    }
    ```

<details><summary>Answers</summary>

1. *a*, *b*, *b*, *c*, *a*, *b*, *c*, *d*. It accepts: the last three symbols are 101.

2. Three states. *ok*: every 1 so far is followed by a 0 (start, accepting). *wait*: the last symbol is a 1, and all earlier 1s are followed by a 0. *dead*: some 1 is followed by a 1. Transitions: *ok* –0→ *ok*, *ok* –1→ *wait*, *wait* –0→ *ok*, *wait* –1→ *dead*. The empty word is in the language, vacuously: it has no 1.

3. The words with an even number of *a*s.

4. 4 × 6 = 24. All are reached: the word $`0^i1^j`$ with *i* < 4 and *j* < 6 leads to the pair (*i*, *j*).

5. All words over its alphabet. The converse is false: there may be states that are not accepting and that no word reaches.

6. For *q* = 0, 1, 2, let $`P_q(w)`$ be "value(*w*) has the remainder *q* when divided by 3". (start) The empty word has the value 0. (step) If value(*w*) = 3*k* + *q*, then value(*wa*) = 2(3*k* + *q*) + *a* = 6*k* + (2*q* + *a*), which has the same remainder as 2*q* + *a*. Table 4.1 contains exactly these remainders: for *q* = 0, they are 0 and 1; for *q* = 1, 2 and 0 (from 3); for *q* = 2, 1 (from 4) and 2 (from 5). (end) *w* is divisible by 3 if and only if the remainder is 0, and 0 is the only accepting state.

7. Suppose two different words *x* and *y* of length 3 lead to the same state *q*. They differ at some place *i*, with *i* = 1, 2, or 3 from the left. Append *i* − 1 zeros to both. By Lemma 4.3, $`x0^{i-1}`$ and $`y0^{i-1}`$ lead to the same state, too. So both are accepted, or neither is. But the third symbol from the end of $`x0^{i-1}`$ is the symbol of *x* at the place *i*: behind it are the 3 − *i* other symbols of *x* and *i* − 1 zeros, together two. The same holds for *y*. So exactly one of the two words is in the language, a contradiction. So the 8 words lead to 8 different states.

8. Take a DFA for *L*, and change only the start state, to δ($`q_0`$, 1). By Lemma 4.3, δ\*($`q_0`$, 1*w*) = δ\*(δ($`q_0`$, 1), *w*). So the new machine accepts *w* if and only if the old one accepts 1*w*.

9. Take a DFA for *L*, and add a dead state that is not accepting and is never left. Change every arrow that leaves a state that is not accepting, so that it goes to the dead state. As long as all states visited are accepting, the new machine moves as the old one. If a prefix of *w* is not in *L*, consider the shortest one. After it, both machines are in the same state, which is not accepting. If this prefix is *w* itself, the new machine does not accept. If more symbols follow, it goes to the dead state and does not accept. If all prefixes are in *L*, the new machine ends in the same accepting state as the old one.

10. (a) The states are the pairs (*r*, *p*), where *r* ∈ {0, 1, 2} is the remainder of the value so far, and *p* ∈ {1, 2} is the weight of the next digit modulo 3. The start is (0, 1). On the digit *a*, go to ((*r* + *a* × *p*) mod 3, 2*p* mod 3). So *p* changes between 1 and 2 (2 × 2 = 4 has the remainder 1). Accept if *r* = 0. (b) The automaton of Figure 4.1 works! Let *w* be a word of length *n*. The digit at the place *i* from the left, counted from 0, has the weight $`2^i`$ here and the weight $`2^{n-1-i}`$ in the usual reading. Modulo 3, 2 is the same as −1. So the weights are $`(-1)^i`$ and $`(-1)^{n-1-i}`$. They differ for all places by the same factor, $`(-1)^{n-1}`$, which is 1 or −1. So one value is divisible by 3 if and only if the other one is.

11. Let $`M_A`$ and $`M_B`$ be DFAs for *A* and *B*. The new machine has the states (*p*, *q*, *t*), where *p* is a state of $`M_A`$, *q* a state of $`M_B`$, and *t* ∈ {0, 1} says whose turn it is. The start is ($`s_A`$, $`s_B`$, 0). On a symbol *c*: from (*p*, *q*, 0) go to ($`\delta_A`$(*p*, *c*), *q*, 1), and from (*p*, *q*, 1) go to (*p*, $`\delta_B`$(*q*, *c*), 0). By induction, after a word *w*, *p* is the state of $`M_A`$ after odd(*w*), *q* is the state of $`M_B`$ after even(*w*), and *t* is 0 exactly if the length of *w* is even. Accept if *p* ∈ $`F_A`$ and *q* ∉ $`F_B`$, for both values of *t*.

12. (a) Let a DFA for *L* have *k* states, and let $`s_n`$ be its state after $`1^n`$. Among $`s_0, \ldots, s_k`$ there are *k* + 1 entries but only *k* states. So by the pigeonhole principle $`s_i = s_j`$ for some *i* < *j* ≤ *k*. Let *N* = *i* and *p* = *j* − *i*. By induction, $`s_n = s_{n+p}`$ for every *n* ≥ *N*: it holds for *n* = *N*, and if $`s_n = s_{n+p}`$, then $`s_{n+1} = \delta(s_n, 1) = \delta(s_{n+p}, 1) = s_{n+1+p}`$. The same state gives the same answer. (b) Suppose the language is regular, and take *N* and *p* from part (a). Choose *n* with *n* ≥ *N* and *n* ≥ *p*, and *n* ≥ 1. Then *n*² ≥ *N*, and *n*² is a square, so *n*² + *p* must also be a square. But *n*² < *n*² + *p* < *n*² + 2*n* + 1 = (*n* + 1)², and between two consecutive squares there is no square. This is a contradiction.

13. It does not follow. The memory state also contains the calls that have not returned yet. After *n* opening parentheses, there are *n* + 1 unfinished calls of `nested`. So the number of memory states has no limit, and the program does not have finite memory. Theorem 4.9 says nothing about this program. (Chapter 6 shows that the language is really not regular.)

If you missed question 1 or 3, reread Section 4.1; for 2, 5, and 6, 4.2; for 4, 9, and 11, 4.3; for 7, 8, 10, and 12, Lemma 4.3 and the sentence that follows it; and for 13, 4.4.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| finite automaton | 有限自動機 | dead state | 死狀態 |
| deterministic | 確定性 | complement | 補集 |
| state | 狀態 | product construction | 乘積構造 |
| start state | 起始狀態 | closed under | 對……封閉 |
| accepting state | 接受狀態 | prefix | 前綴 |
| transition function | 轉移函數 | one-pass program | 單趟程式 |
| recognize | 辨識 | code point | 碼位 |
| regular language | 正規語言 | state explosion | 狀態爆炸 |

## References

1. François Yergeau, ["UTF-8, a transformation format of ISO 10646"](https://www.rfc-editor.org/rfc/rfc3629), RFC 3629, 2003. Section 4 has the syntax, and Section 10 the attack.
2. Warren S. McCulloch and Walter Pitts, "A Logical Calculus of the Ideas Immanent in Nervous Activity", *Bulletin of Mathematical Biophysics* 5(4), 1943, pp. 115–133. [doi:10.1007/BF02478259](https://doi.org/10.1007/BF02478259).
3. Stephen C. Kleene, "Representation of Events in Nerve Nets and Finite Automata", in *Automata Studies*, Princeton University Press, 1956, pp. 3–42. [doi:10.1515/9781400882618-002](https://doi.org/10.1515/9781400882618-002).
4. Michael O. Rabin and Dana Scott, "Finite Automata and Their Decision Problems", *IBM Journal of Research and Development* 3(2), 1959, pp. 114–125. [doi:10.1147/rd.32.0114](https://doi.org/10.1147/rd.32.0114).
5. Alfred V. Aho and Margaret J. Corasick, "Efficient String Matching: An Aid to Bibliographic Search", *Communications of the ACM* 18(6), 1975, pp. 333–340. [doi:10.1145/360825.360855](https://doi.org/10.1145/360825.360855).
6. The RE2 authors, [`re2/dfa.cc`](https://github.com/google/re2/blob/main/re2/dfa.cc). Opened in December 2026.
7. Björn Höhrmann, ["Flexible and Economical UTF-8 Decoder"](https://bjoern.hoehrmann.de/utf-8/decoder/dfa/).
8. Wesley Eddy (editor), ["Transmission Control Protocol (TCP)"](https://www.rfc-editor.org/rfc/rfc9293), RFC 9293, 2022, Section 3.3.2.
9. Michael Sipser, *Introduction to the Theory of Computation*, 3rd edition, Cengage, 2013, Chapter 1.
10. W3Techs, ["Usage statistics of UTF-8 for websites"](https://w3techs.com/technologies/details/en-utf8). Opened in December 2026.
11. Open Information Security Foundation, ["Suricata.yaml"](https://docs.suricata.io/en/latest/configuration/suricata-yaml.html), Suricata User Guide, about the setting `mpm-algo`. Opened in December 2026.
