# Chapter 10. Pushdown automata and their limits

When a function in C calls another one, the computer must remember where to go on afterward. Usually, it puts the return address on the **stack**. When the function returns, the address is taken from the stack again. The last call is the first to return.

A finite automaton with such a stack is called a **pushdown automaton**. In this chapter, you will see that these machines can do exactly what context-free grammars can do. That gives us two views of the same languages, and each view makes different proofs easy. Then we look for the limits. The words $`a^nb^nc^n`$ are already too much. At the end, we use the theory to find errors in programs with recursive functions, although such programs have infinitely many states.

By the end of the chapter you should be able to:

- build a pushdown automaton for a language, and run it by hand;
- turn a grammar into a machine, and a machine into a grammar;
- prove with the pumping lemma that a language is not context-free;
- say which operations and questions work for context-free languages;
- decide whether a recursive program without data can reach a bad state.

You need Chapters 5, 6, and 9.

## 10.1 A stack

A stack is a pile of symbols. One can do only two things: put a symbol on top (in many books "push"), and take the top symbol away ("pop"). There is no limit for its height. But whoever wants to see a symbol deep in the pile must first take away everything above it.

<div class="thm" id="thm-10-1" data-status="definition" data-uses="5.1">

**Definition 10.1 (pushdown automaton, PDA).** A pushdown automaton has a finite, non-empty set of states with a start state and a set of accepting states, an input alphabet Σ, a finite stack alphabet Γ, and a finite set of **moves**. A move goes from a state *p* to a state *q* and is written *a*, *X* → *Y*. Here *a* is a symbol from Σ or ε, *X* is a symbol from Γ or ε, and *Y* is a word over Γ, which may be empty.

</div>

Read *a*, *X* → *Y* like this: "read *a*, take *X* from the stack, and put *Y* on it". The first symbol of *Y* is on top afterward. If *a* is ε, the move reads nothing. If *X* is ε, it takes nothing and does not look at the stack.

<figure>
<img src="../figures/fig10-1.svg" width="680" alt="A pushdown automaton with four states. From 1 to 2, it puts a dollar sign on the stack. In state 2, it reads zeros and puts A for each. With a one it takes an A and goes to state 3. In state 3, it reads ones and takes an A for each. With the dollar sign on top, it goes to the accepting state 4.">
<figcaption><b>Figure 10.1</b> A machine for the words 0<sup><i>n</i></sup>1<sup><i>n</i></sup> with <i>n</i> ≥ 1. The sign $ marks the bottom of the stack.</figcaption>
</figure>

<div class="thm" id="thm-10-2" data-status="definition" data-uses="10.1">

**Definition 10.2 (run, acceptance).** A **situation** of a PDA consists of its state, the rest of the input, and the stack. At the beginning, the state is the start state, the rest is the whole word, and the stack is empty. A move *a*, *X* → *Y* from *p* to *q* is possible if the state is *p*, the rest begins with *a*, and the top of the stack is *X* (if *a* and *X* are not ε). A **run** is a list of possible moves, one after the other, from the beginning. The PDA **accepts** a word if *some* run reads the whole word and ends in an accepting state. Its language is the set of the words that it accepts.

</div>

The stack need not be empty at the end. A machine that wants this can check it: it puts a special sign <span>$</span> on the stack at the very beginning, and at the end it looks for it.

<figure>
<img src="../figures/fig10-2.svg" width="680" alt="The stack during the run on 0011. It is empty, then it contains a dollar sign, then one A, two A, one A, only the dollar sign, and it is empty again.">
<figcaption><b>Figure 10.2</b> The run on 0011. The machine cannot count with its states. It counts with the height of the stack.</figcaption>
</figure>

As in Chapter 5, "some run" allows the machine to guess. The language of all palindromes over {*a*, *b*} is an example. The machine puts letters on the stack. At some moment it guesses that the middle is here. The middle may lie between two letters, or it may be one letter, which the machine then reads without using the stack. From then on, it compares each letter with the top of the stack. If the guess was wrong, this run fails, but another run may succeed.

For finite automata, guessing was only a comfort, because there is always a DFA. For PDAs, it is more than a comfort. A PDA is called **deterministic** if in every situation at most one move is possible. Deterministic PDAs cannot recognize all context-free languages. The palindromes of even length are an example [1], and Chapter 11 proves this for another language. Many parsers in compilers avoid guessing, because it costs time. That is why they use grammars of a special form.

### Check yourself

1. What does the machine of Figure 10.1 do with the word 0110?
2. Change the machine so that it also accepts the empty word.

<details><summary>Answers</summary>

1. After 01, it is in state 3, and only <span>$</span> is on the stack. It can go to state 4 without reading. There, no move is possible, and the rest 10 is not read. Or it stays in state 3. The next symbol is 1, but the top is not *A*. So no run reads the whole word: it is not accepted.
2. Make the start state accepting, too. The run without any move then reads the empty word completely.

</details>

## 10.2 From a grammar to a machine

Can a machine with a stack find out whether a grammar produces a word? Yes, and three states are enough. The stack contains the part of the row that is still to do. (The constructions in this section and the next one follow the usual ones, as in [11], Section 2.2.)

<div class="thm" id="thm-10-3" data-status="proved" data-uses="9.1 9.3 10.2 3.1">

**Theorem 10.3 (from grammars to machines).** For every context-free grammar there is a PDA with three states for the same language.

</div>
<div class="proof">

*Idea.* Guess a leftmost derivation. What is on the left of the first variable is compared with the input at once.

1. *The machine.* The states are 1, 2, and 3. State 1 is the start state, and 3 is accepting. The stack symbols are the variables, the characters, and a new sign <span>$</span>. The moves are: from 1 to 2 with ε, ε → *S*<span>$</span>, where *S* is the start variable. From 2 to 2 with ε, *A* → α for each rule *A* → α ("replace"). From 2 to 2 with *a*, *a* → ε for each character *a* ("compare"). From 2 to 3 with ε, <span>$</span> → ε.
2. *It accepts nothing wrong.* Look at a run in state 2. Let *x* be the part of the input that has been read, and let α<span>$</span> be the stack. *Claim:* *S* has a derivation of the row *x*α. At first, *x* = ε and α = *S*. A compare move takes a character from the front of α and adds it to the end of *x*, so the row *x*α is the same. A replace move changes the first symbol of α, a variable, by one of its rules. This is a step of a derivation. So the claim is true by induction.
3. A run that accepts goes to state 3 with <span>$</span>, so α is empty. It has read the whole word *w*, because in state 3 no move reads anything. By the claim, *S* has a derivation of *w*.
4. *It accepts everything.* Let *w* have a derivation. By Theorem 9.3, it has a leftmost derivation. Each of its rows, except the last one, has the form *xAβ* with a word *x*, the first variable *A*, and the rest β. *Claim:* for each such row, the machine has a run that has read *x* and has *Aβ*<span>$</span> on the stack.
5. For the first row *S*, this is the first move. Now let the claim be true for *xAβ*, and let the next step use the rule *A* → γ. The machine makes the replace move and has γβ<span>$</span> on the stack. If there is a variable in γβ, let *y* be the word in front of it. The next row begins with *xy*. Leftmost steps never change what stands before the first variable. So *w* begins with *xy*, and the next characters of the input are just *y*. The machine compares them. Then the claim is true for the next row.
6. In the last step, γβ has no variable. Then *w* = *x*γβ, the machine compares all the rest, finds <span>$</span>, and accepts.

</div>

**Table 10.1** The accepting run for (()) with the grammar *S* → (*S*)*S* | ε. (The top of the stack is on the left.)

```text
state   rest    stack        move
  1     (())    –            
  2     (())    S$           begin
  2     (())    (S)S$        replace S by (S)S
  2     ())     S)S$         compare (
  2     ())     (S)S)S$      replace S by (S)S
  2     ))      S)S)S$       compare (
  2     ))      )S)S$        replace S by ε
  2     )       S)S$         compare )
  2     )       )S$          replace S by ε
  2     –       S$           compare )
  2     –       $            replace S by ε
  3     –       –            end

```

The number of moves is easy to predict: one for each variable in the parse tree, one for each character, and two for the frame. This is 5 + 4 + 2 = 11.

The machine does the same as a person who reads the grammar from the start variable down to the characters. Parsers that work like this are called **top-down**. You will write one in Chapter 11. The only problem is the guess: which rule should replace *S*? In this example, one look at the next character is enough.

### Check yourself

1. The machine must guess only in the replace moves. Where in Table 10.1 could it have guessed wrong?
2. For the grammar *S* → *S* + *a* | *a*, the machine has a run that never ends. Which one?

<details><summary>Answers</summary>

1. Each time *S* is on top. With ε instead of (*S*)*S* at the beginning, it finds <span>$</span> and goes to state 3 without having read anything. With (*S*)*S* when the next character is ")", it cannot compare "(".
2. It always replaces *S* by *S* + *a*, so *S* is on top again, and the stack grows. For the definition, this does no harm: another run accepts. For a real program, it would be bad.

</details>

## 10.3 From a machine to a grammar

The other direction is more surprising. How can a grammar describe a machine with states? The trick is to ask the right question. Not "what does the machine do?", but:

> With which words can the machine go from state *p* to state *q*, if the stack is the same at the end as at the beginning, and it never touches what was there before?

For each pair of states, we make a variable [*p q*] that produces exactly these words.

<figure>
<img src="../figures/fig10-3.svg" width="680" alt="The height of the stack during a run from state p to state q. It rises, falls back to its first height at a state r, rises again, and falls back at q. The first part begins with a move that puts X, and ends with the move that takes the same X.">
<figcaption><b>Figure 10.3</b> The height of the stack in a run from <i>p</i> to <i>q</i>. At <i>r</i>, it is back at its first height. The first part begins with the move that puts <i>X</i> and ends with the move that takes the same <i>X</i>.</figcaption>
</figure>

<div class="thm" id="thm-10-4" data-status="proved" data-uses="9.1 9.3 10.2 3.3">

**Theorem 10.4 (from machines to grammars).** The language of every PDA is context-free. So, together with Theorem 10.3, a language is context-free if and only if some PDA recognizes it.

</div>
<div class="proof">

*Idea.* Cut the run where the stack comes back to its first height.

1. *A simple form.* We first change the machine without changing its language, so that (a) it has only one accepting state *f*, and it can accept only with an empty stack; and (b) each move puts exactly one symbol or takes exactly one symbol. For (a): add a new start state, from which a move puts a new sign <span>$</span> on the stack. From each old accepting state, add a move ε, ε → ε to a new state *d*. In *d*, moves without reading take away all symbols except <span>$</span>. Then a move ε, <span>$</span> → ε leads to *f*. For (b): a move *a*, *X* → *Y* becomes a chain of moves through new states. First take *X*, if there is one. Then put the symbols of *Y*, the last one first, so that the first one is on top at the end. The first move of the chain reads *a*, the others read nothing. A move that does nothing with the stack becomes two moves: put a new symbol, and take it away.
2. *The grammar.* The variables are [*p q*] for all states *p* and *q*. The start variable is [*s f*], where *s* is the start state. The rules are:
    - [*p p*] → ε for each state *p*;
    - [*p q*] → [*p r*] [*r q*] for all states *p*, *q*, *r*;
    - [*p q*] → *a* [*s' t*] *b*, whenever there is a symbol *X*, a move *a*, ε → *X* from *p* to *s'*, and a move *b*, *X* → ε from *t* to *q*. (*a* and *b* may be ε.)
3. *Claim.* [*p q*] produces *w* if and only if the machine can go from *p* to *q* while it reads *w*, begins and ends with the same stack, and never takes a symbol that was there at the beginning. (What this stack is does not matter, because the machine never looks at it.)
4. *If the variable produces w, the machine can do it.* We use strong induction on the number of variables in the parse tree. For [*p p*] → ε, make no move. For the second kind of rule, *w* = *uv*. By the hypothesis, the machine can go from *p* to *r* with *u*, and then from *r* to *q* with *v*. For the third kind, *w* = *aub*. The machine puts *X* and goes to *s'*. By the hypothesis, it can go to *t* with *u* without touching *X* or anything below it. Then *X* is on top again, and the second move takes it.
5. *If the machine can do it, the variable produces w.* We use strong induction on the number of moves. With no move, *p* = *q* and *w* = ε. Otherwise, the first move puts a symbol *X*, because the machine may not take an old one. Because the stack is the same at the end, *X* is taken away at some time. Let *r* be the state just after this.
6. *Case 1: this is the last move.* Then *r* = *q*. Between the first and the last move, *X* was not touched. So this part is a run from *s'* to *t* of the kind in the claim, with fewer moves. By the hypothesis, [*s' t*] produces its word *u*. The rule of the third kind gives *w* = *aub*.
7. *Case 2: there are more moves after it.* When *X* has just been taken, the stack is as at the beginning. So the parts before and after this moment are runs of the kind in the claim, from *p* to *r* and from *r* to *q*. Both have fewer moves. By the hypothesis and the rule [*p q*] → [*p r*] [*r q*], the claim follows.
8. The machine begins with an empty stack in *s*. It accepts *w* if and only if it can go to *f* with an empty stack while reading *w*. By the claim, this is so if and only if [*s f*] produces *w*.

</div>

So far, we have two descriptions of the same languages. From now on, we choose the one that is more comfortable.

### Check yourself

1. In Figure 10.3, which rule does the grammar use first, and which one next for the left part?
2. A PDA in simple form has *n* states. How many variables has the grammar, and how many rules of the second kind?

<details><summary>Answers</summary>

1. First [*p q*] → [*p r*] [*r q*]. Then [*p r*] → *a* [*s' t*] *b*, where *a* and *b* are what the two colored moves read.
2. *n*² variables and *n*³ rules. This is a polynomial, but such a grammar is not made for human readers.

</details>

## 10.4 Pumping again

For finite automata, a long word had to visit some state twice. For grammars, a long word must have some variable twice on one path in its parse tree. Question 10 of Chapter 9 used this already.

<div class="thm" id="thm-10-5" data-status="proved" data-uses="9.3 9.9 3.10">

**Theorem 10.5 (pumping lemma for context-free languages).** Let *L* be a context-free language. Then there is a number *p* ≥ 1 such that every word *w* ∈ *L* with |*w*| ≥ *p* can be cut into five parts, *w* = *uvxyz*, with these properties: (a) *v* and *y* are not both empty; (b) |*vxy*| ≤ *p*; (c) for every *i* ≥ 0, the word $`uv^ixy^iz`$ is in *L*.

</div>
<div class="proof">

*Idea.* A variable that contains itself can be repeated.

1. Take a grammar for *L* in normal form (Theorem 9.9). Let *n* be the number of its variables, and *p* = $`2^n`$.
2. In normal form, each variable in a tree has either two variables below it or one character. So if no path from the root of a tree to a leaf contains more than *k* ≥ 1 variables, the tree has at most $`2^{k-1}`$ leaves: with *k* = 1, it has one leaf, and each further variable on the paths at most doubles the number.
3. Let *w* ∈ *L* with |*w*| ≥ $`2^n`$. Take a parse tree of *w*, and a longest path from the root to a leaf. By step 2, it contains at least *n* + 1 variables. Look only at the *n* + 1 lowest variables on it. By the pigeonhole principle, two of them are the same variable *A*.
4. Let *vxy* be the word of the subtree of the upper *A*, where *x* is the word of the lower *A*. Let *u* and *z* be the parts of *w* before and after it. So *w* = *uvxyz*.
5. (a) The rule at the upper *A* has two variables on its right side. The lower *A* is below one of them, or is one of them. The other one produces at least one character, because only the start variable can produce ε, and it is on no right side. This character is in *v* or in *y*.
6. (b) The path is a longest one in the whole tree. So its lower part, from the upper *A* on, is a longest one in the subtree of the upper *A*. It contains at most *n* + 1 variables. By step 2, |*vxy*| ≤ $`2^n`$ = *p*.
7. (c) Below the upper *A* and below the lower *A*, any tree with the root *A* is allowed. If we put the lower subtree in the place of the upper one, we get a tree for *uxz*. This is *i* = 0. If we put a copy of the upper subtree in the place of the lower one, we get a tree for *uvvxyyz*. Repeat this for each larger *i*.

</div>

<figure>
<img src="../figures/fig10-4.svg" width="680" alt="Three trees. In the middle, the tree of w = uvxyz: on one path, the variable A appears twice. On the left, the upper A is replaced by the lower one: uxz. On the right, the lower A is replaced by a copy of the upper one: uvvxyyz.">
<figcaption><b>Figure 10.4</b> Pumping. The part of the tree between the two <i>A</i> can be left out or used several times. It always brings a <i>v</i> on the left <i>and</i> a <i>y</i> on the right. (One of them may be empty.)</figcaption>
</figure>

In Chapter 6, one part was pumped. Now there are two, and they grow together. This is just what $`0^n1^n`$ needs. But there are only *two*. Three parts such as $`a^n`$, $`b^n`$, and $`c^n`$ are too many.

The lemma helps in one direction only. If a language has no such cuts, it is not context-free. If it has them, we know nothing: some languages that are not context-free can be pumped, too.

<div class="thm" id="thm-10-6" data-status="proved" data-uses="10.5">

**Theorem 10.6 (two languages that are not context-free).** (a) The language of all $`a^nb^nc^n`$ with *n* ≥ 0 is not context-free. (b) The language of all words *ww* with *w* over {*a*, *b*} is not context-free.

</div>
<div class="proof">

*Idea.* The window *vxy* is too short to reach all places that must change together.

1. (a) Suppose that the language is context-free. Take *p* from Theorem 10.5 and the word $`a^pb^pc^p`$. Let *uvxyz* be any cut with the properties (a) to (c). Between the last *a* and the first *c* there are *p* letters *b*. So *vxy*, with at most *p* characters, cannot contain both an *a* and a *c*.
2. Take *i* = 0. The word *uxz* has fewer characters than $`a^pb^pc^p`$. But it still has *p* letters *a*, or it still has *p* letters *c*. A word in the language with *p* letters *a* (or *c*) has the length 3*p*. So *uxz* is not in the language, a contradiction.
3. (b) Suppose that it is context-free, and take *p*. Let *q* = *p* + 1, and take the word $`a^qb^qa^qb^q`$, which consists of four blocks. The window *vxy* has at most *p* < *q* characters. So it touches at most two blocks, and these are neighbors.
4. Take *i* = 0. At most *p* characters are removed, so each block keeps at least one. We get $`a^cb^da^eb^f`$ with *c*, *d*, *e*, *f* ≥ 1. At least one block has become shorter. Blocks 1 and 3 are not neighbors, and blocks 2 and 4 are not. So if a block has become shorter, its partner has not. So *c* ≠ *e* or *d* ≠ *f*.
5. Is this word perhaps still of the form *ww*? It begins with *a* and ends with *b*. So *w* does, too. So in *ww*, there is a place where *b* is followed by *a* in the middle. There is only one such place in $`a^cb^da^eb^f`$. So the cut between the two *w* is there, and *w* = $`a^cb^d`$ = $`a^eb^f`$. So *c* = *e* and *d* = *f*, a contradiction to step 4.

</div>

<figure>
<img src="../figures/fig10-5.svg" width="680" alt="The word aaaaabbbbbccccc with p = 5. A window of five characters can cover some a and some b, or some b and some c, but never an a and a c.">
<figcaption><b>Figure 10.5</b> Step 1 of the proof for <i>p</i> = 5. Wherever the window stands, one of the letters <i>a</i> and <i>c</i> is outside.</figcaption>
</figure>

Part (b) has a practical side. In C, a variable must be declared before it is used: `int abc; abc = 1;`. The same name must appear twice, and there is no limit for its length. The essence of this is *ww*. (Robert Floyd used an argument of this kind in 1962 to show that no context-free grammar describes exactly the correct programs of ALGOL 60 [12].) So one cannot expect that a context-free grammar describes all correct C programs, and the grammar in the C standard does not try. The compiler checks names in a separate phase, with a table.

### Check yourself

1. Where does the proof of (a) fail for the language of all $`a^nb^n`$?
2. Is the language of all $`a^nb^nc^m`$ with any *n* and *m* context-free?

<details><summary>Answers</summary>

1. The window can stand across the border and contain letters of both kinds. With *v* = *a* and *y* = *b*, pumping changes both numbers together.
2. Yes: *S* → *AC*, *A* → *aAb* | ε, *C* → *cC* | ε. Only two of the numbers belong together.

</details>

## 10.5 What works, and what does not

<div class="thm" id="thm-10-7" data-status="proved" data-uses="10.3 10.4 4.1">

**Theorem 10.7 (intersection with a regular language).** If *L* is context-free and *R* is regular, then *L* ∩ *R* is context-free.

</div>
<div class="proof">

*Idea.* Let both machines run at the same time. Only one of them needs the stack.

1. Let *M* be a PDA for *L*, and *D* a DFA for *R*, over the same alphabet. (If the alphabets differ, add the missing symbols to both. *D* sends new symbols to a trap state.)
2. We build a PDA whose states are pairs (*p*, *q*) of a state of *M* and a state of *D*. For each move *a*, *X* → *Y* of *M* from *p* to *p'* and each state *q* of *D*, there is a move *a*, *X* → *Y* from (*p*, *q*) to (*p'*, *q'*). If *a* = ε, then *q'* = *q*. Otherwise, *q'* is the state to which *D* goes from *q* with *a*. The start state is the pair of the start states. A pair is accepting if both parts are.
3. A run of the new machine is a run of *M*, and in the second part it stores the state of *D* after the characters that have been read. And because *D* has exactly one next state for each character, each run of *M* also gives a run of the new machine. So it accepts *w* if and only if *M* has an accepting run on *w* and *D* accepts *w*.

</div>

Why does this not work for two PDAs? Because the pair would need *two* stacks, and each could be at a different height. This is not only a problem of this construction:

<div class="thm" id="thm-10-8" data-status="proved" data-uses="9.12 10.6">

**Theorem 10.8 (two operations that fail).** The context-free languages are not closed under intersection, and they are not closed under complement.

</div>
<div class="proof">

*Idea.* Each of two languages compares only two numbers. Together, they compare all three.

1. *Intersection.* The languages *K* = {$`a^nb^nc^m`$ : *n*, *m* ≥ 0} and *L* = {$`a^mb^nc^n`$ : *n*, *m* ≥ 0} are context-free. Their intersection is the set of all $`a^nb^nc^n`$. It is not context-free by Theorem 10.6(a).
2. *Complement.* Suppose that the context-free languages were closed under complement. They are closed under union by Theorem 9.12. The intersection of *K* and *L* is the complement of the union of the two complements. So they would be closed under intersection, too. This contradicts step 1.

</div>

**Table 10.2** Closure properties so far.

| operation | regular | context-free |
|---|---|---|
| union, concatenation, star | yes | yes |
| reversal, homomorphism | yes | yes (question 11 of Chapter 9) |
| intersection with a regular language | yes | yes |
| intersection | yes | no |
| complement | yes | no |

Which questions can a program decide? In Chapter 9, we saw two: whether a word is in the language (Theorem 9.11), and whether the language is empty (Theorem 9.8). The pumping lemma gives a third.

<div class="thm" id="thm-10-9" data-status="proved" data-uses="9.9 9.11 10.5">

**Theorem 10.9 (finite or infinite).** A program can decide for each context-free grammar whether its language is finite. Let *p* be the number from the proof of Theorem 10.5. The language is infinite if and only if it contains a word *w* with *p* ≤ |*w*| < 2*p*.

</div>
<div class="proof">

*Idea.* A long word can be pumped up, and a very long one can be pumped down in small steps.

1. If there is such a word, it can be pumped by Theorem 10.5. The words $`uv^ixy^iz`$ are in the language, and they get longer and longer. So the language is infinite.
2. Suppose that the language is infinite. Then it contains words with at least 2*p* characters, or it contains a word with a length from *p* to 2*p* − 1, because there are only finitely many shorter words. In the second case, we are done.
3. In the first case, take a *shortest* word *w* of the language with at least 2*p* characters. By Theorem 10.5 with *i* = 0, *uxz* is also in the language. It is shorter than *w*, but by at most *p* characters, because |*vxy*| ≤ *p*. So it has at least *p* characters. Because *w* was a shortest one with at least 2*p*, the word *uxz* has fewer than 2*p*. This is the word that we wanted.
4. The program transforms the grammar into normal form, which gives *p*. Then it tests all words with these lengths by Theorem 9.11. (This is slow, but it is a decision. Question 9 has a fast method.)

</div>

Other questions sound just as simple: Do two grammars have the same language? Is a grammar ambiguous? Does it produce *every* word? For these, no program can exist. We prove it in Chapter 14.

### Check yourself

1. *L* is context-free. Is the set of all words in *L* with even length context-free?
2. Is the intersection of two context-free languages *never* context-free?

<details><summary>Answers</summary>

1. Yes. The words with even length are a regular language. Use Theorem 10.7.
2. No. For example, *L* ∩ *L* = *L*. "Not closed" means only that it fails for *some* pair.

</details>

## 10.6 Programs with functions

Let us forget the input now, and look at the stack as what it is in a computer: a list of return addresses. Take this small program. The sign "?" stands for some condition that we do not know.

<figure>
<img src="../figures/fig10-6.svg" width="680" alt="On the left, a program with a main part and a function g that calls itself. On the right, an automaton for its possible stacks: first 1 or 3, then any number of 7.">
<figcaption><b>Figure 10.6</b> A program with a recursive function, and an automaton for all stacks that are possible at any time. The stack is read from the bottom to the top. The number is the line to which a call returns.</figcaption>
</figure>

It is an error to call `lock()` if we hold the lock already, or `unlock()` if we do not. Can this happen here? The function *g* can call itself any number of times. So the program has infinitely many situations, and we cannot try them all.

But the program is a PDA. A state is a line together with the information whether the lock is held. A call puts the return line on the stack. A return takes it. The error is one more state. So the question is: can this state be reached?

If we forgot the stack, and let a return go to *any* line behind a call, we would get a false alarm. The first call of *g* could then "return" to line 3 with a free lock, and `unlock()` would be an error. The real program never does this, because the stack remembers the right line.

<div class="thm" id="thm-10-10" data-status="proved" data-uses="5.3 10.2 3.1">

**Theorem 10.10 (what a machine with a stack can reach).** Let a PDA have *n* states, and let each move put one symbol, or take one symbol, or leave the stack as it is. We ignore what it reads. (a) A program can decide in a time that is a polynomial in the size of the PDA whether a state can be reached from the start. (b) The set of all stacks that can occur, read from the bottom to the top, is a regular language.

</div>
<div class="proof">

*Idea.* As in Section 10.3, ask from where to where the machine can go without touching the old stack. There are only *n*² such pairs.

1. We collect pairs of states. [*x y*] shall mean: the machine can enter *x*, and from *x* it can go to *y* without touching the stack that was there when it entered *x*. We begin with [*s s*] for the start state *s*. Then we use the following rules until they give nothing new:
    - If [*x y*], and a move from *y* to *z* leaves the stack as it is, then [*x z*].
    - If [*x y*], and a move from *y* to *z* puts *X*, then [*z z*]. We draw an arrow with the label *X* from *x* to *z*.
    - If [*x y*], a move from *y* to *z* puts *X*, [*z t*], and a move from *t* to *r* takes *X*, then [*x r*].
2. *The rules tell the truth.* Each rule describes something that the machine can do, if its assumptions are true. So by induction, each collected pair is true. In the same way, an arrow *X* from *x* to *z* means: if the machine has just entered *x* with some stack, it can come to *z* with *X* put on this stack.
3. *Nothing is missing.* Claim: if a run ends in the state *q* with the stack $`X_1 \ldots X_k`$ (bottom first), then there are states $`x_0 = s, x_1, \ldots, x_k`$ such that there is an arrow $`X_i`$ from $`x_{i-1}`$ to $`x_i`$ for each *i*, and [$`x_k`$ *q*] has been collected. We use induction on the number of moves. Without a move, *k* = 0 and *q* = *s*, and we have [*s s*].
4. *Step.* Let the claim be true before the last move, from *q* to *r*. If the move leaves the stack as it is, the first rule gives [$`x_k`$ *r*]. If it puts *X*, the second rule gives an arrow *X* from $`x_k`$ to *r*, and [*r r*]. So take $`x_{k+1}`$ = *r*. If it takes $`X_k`$: the arrow $`X_k`$ from $`x_{k-1}`$ to $`x_k`$ was drawn because of some pair [$`x_{k-1}`$ *y*] and a move from *y* to $`x_k`$ that puts $`X_k`$. Together with [$`x_k`$ *q*] and the last move, the third rule gives [$`x_{k-1}`$ *r*]. So the claim is true with the states $`x_0, \ldots, x_{k-1}`$.
5. (a) A state *q* can be reached if and only if some pair [*x q*] is collected. There are at most *n*² pairs and at most *n*² arrows for each stack symbol. So the rules give something new only a polynomial number of times, and to look for a rule that gives something new takes polynomial time, too.
6. (b) Take the states *x* with [*x x*], the arrows, and the start state *s*, and let all states be accepting. This is an NFA. By the claim, it accepts each stack that occurs. And each stack that it accepts occurs, by step 2. By Theorem 5.3, the language is regular.

</div>

For the program in Figure 10.6, the result is: the error state cannot be reached, and the possible stacks are given by the regular expression (1 | 3)7\* or the empty stack. The lock is free with 1 at the bottom, and held with 3 at the bottom. Now suppose that a programmer sometimes leaves out line 1. Then the error state is found.

This is a remarkable result. The machine has infinitely many situations. And still, questions about them can be decided, in polynomial time. In Chapter 12, we will see that this depends on having only *one* stack.

### Check yourself

1. Which pairs [*x y*] does the function *g* contribute, if it is entered in line 5 with a free lock? (Write only the line numbers.)
2. Why is a real C program not exactly a PDA in this sense?

<details><summary>Answers</summary>

1. [5 5], [5 6], [5 7]. From 6, the call enters 5 again and puts 7. Because of [5 7], and because line 7 takes the 7 and goes to line 7, there is [5 7] once more, and nothing new.
2. It has variables and a heap. With exact numbers, the set of states is not small any more, and with memory of unlimited size it is not even finite. The tools below replace the data by a few yes-or-no facts. This is an approximation.

</details>

## From idea to use

**The stack.** Klaus Samelson and Friedrich Bauer described in a paper of 1960 how a compiler can translate formulas with a stack, which they called a "cellar" [2]. Anthony Oettinger used a pushdown store to analyze sentences, in a paper of 1961 [3]. The pumping lemma for context-free languages is from the paper by Bar-Hillel, Perles, and Shamir of 1961 that we met in Chapter 6 [4]. Today, a stack for calls is part of ordinary processors and languages. Most function calls use it.

**Human languages.** Chomsky's question of the 1950s was whether context-free grammars are enough for human languages. In 1985, Stuart Shieber gave the answer that is usually cited: no. His example is Swiss German. There, groups of nouns and verbs belong together crosswise, a bit like *ww* [5]. His proof uses the same tools as ours: an intersection with a regular language, a homomorphism, and pumping.

**Recursive programs.** J. Richard Büchi proved in 1964 a theorem about systems of rules that contains part (b) of Theorem 10.10 [6]. In 1995, Thomas Reps, Susan Horwitz, and Mooly Sagiv used pairs such as our [*x y*] to analyze programs with functions precisely [7]. In 1997, Ahmed Bouajjani, Javier Esparza, and Oded Maler used automata for sets of stacks to check properties of recursive programs [8].

**In industry.** At Microsoft, the project SLAM replaced C programs by programs with only yes-or-no variables, and checked these with methods of this kind. It led to the Static Driver Verifier, which looked for errors in Windows drivers, such as the wrong use of locks [9]. Tools have a lifetime, too: Microsoft no longer supports it, and it is not part of the driver kit for Windows 11, version 24H2. The company now recommends CodeQL [10], a tool that searches programs with queries. The idea of summaries for functions, the pairs [*x y*], lives on in many program analyzers.

**What is not used.** We know of no tool that builds the grammar of Theorem 10.4 for its users. Its value is the proof, and the question about pairs of states behind it.

## Summary

- A pushdown automaton is a nondeterministic finite automaton with a stack.
- Pushdown automata and context-free grammars describe the same languages. From a grammar to a machine: the stack holds what is still to do. From a machine to a grammar: one variable for each pair of states.
- In a long word of a context-free language, two parts can be pumped together. So $`a^nb^nc^n`$ and *ww* are not context-free.
- The context-free languages are closed under intersection with regular languages, but not under intersection and not under complement.
- A program can decide whether a grammar produces a word, whether its language is empty, and whether it is finite.
- For a machine with one stack, a program can decide which states can be reached. The possible stacks form a regular language.

This chapter leaves out Ogden's lemma, a stronger form of the pumping lemma, and languages between the context-free ones and all decidable ones, such as the context-sensitive languages. The deterministic PDAs come back in Chapter 11.

## Lab 10: Machines with a stack

**Goal.** Run pushdown automata, build one from a grammar, and write a program that checks other programs. **Time:** about 4 hours. **Files:** [lab-10.zip](https://leorium.com/toc/downloads/lab-10.zip). Unpack it, and open a terminal in its folder.

```bash
sh run.sh
```

**Part 1. Predictions (10 minutes).** Fill in `predict.h`.

**Part 2. One run (40 minutes).** Write `run` for machines that have at most one possible move in each situation.

**Part 3. From a grammar to a machine (30 minutes).** Write `from_grammar`, as in the proof of Theorem 10.3. Its test runs only when Part 4 works.

**Part 4. All runs (90 minutes).** Write `accepts`. The machine may have infinitely many runs, so do not try them one after the other. Use the rules of Theorem 10.10, but take *places* instead of states: a place is a state together with a position in the word. (A machine with *n* states has only *n* × (|*w*| + 1) places.) The given function `simple` makes sure that each move does only one thing with the stack.

**Part 5. A program that checks programs (30 minutes).** Write `reaches`. The test uses the program of Figure 10.6, and one with an error in it.

**Questions to answer afterward.** (a) In Part 4, what happens with a machine that can put symbols on the stack forever without reading? Why does your program stop? (b) Delete the comparison of the stack symbol in your solution of Part 5, so that every return can go back to every call. What does the test say about the good program, and what do we call such a result? (c) Your `reaches` says "no error". Which assumptions does this depend on?

<details><summary>Solution and answers (open after trying)</summary>

```c
int run(const Pda *p, const char *w) {
    int stack[2000], top = 0, q = 0;
    for (;;) {
        const Move *m = NULL;
        for (int i = 0; i < p->moves && !m; i++) {
            const Move *c = &p->m[i];
            if (c->from == q && (!c->read || c->read == *w) && (!c->pop || (top > 0 && stack[top - 1] == c->pop))) m = c;
        }
        if (!*w && p->accept[q]) return 1;
        if (!m) return 0;
        if (m->read) w++;
        if (m->pop) top--;
        for (int i = m->n - 1; i >= 0; i--) stack[top++] = m->push[i];
        q = m->to;
    }
}
```

```c
enum { BOTTOM = 1 };                                /* a stack symbol that is no character and no variable */
void from_grammar(const Grammar *g, Pda *out) {
    char used[128] = { 0 };
    *out = (Pda){ .states = 3, .accept = { [2] = 1 } };
    add_move(out, 0, 0, 0, 1, 2, (int[]){ V(0), BOTTOM });
    for (int i = 0; i < g->rules; i++) {            /* replace a variable */
        const Rule *r = &g->r[i];
        add_move(out, 1, 0, r->left, 1, r->n, r->right);
        for (int k = 0; k < r->n; k++) if (!IS_VAR(r->right[k])) used[r->right[k]] = 1;
    }
    for (int a = 1; a < 128; a++) if (used[a]) add_move(out, 1, a, a, 1, 0, NULL);      /* compare a character */
    add_move(out, 1, 0, BOTTOM, 2, 0, NULL);
}
```

```c
/* A place is a pair of a state and a position in the word. The table says whether the machine can come from place x to place y
   without touching the stack below. Only places x are used that the machine can really reach, just after a symbol was put on the stack. */
typedef struct { int x, y; } Pair;
typedef struct { int from, symbol, x; } Call;       /* at place from, the symbol was put on the stack, and place x was entered */
static char *known; static Pair *todo; static int places, n_todo;
static Call call[200000]; static int calls;

static void note(int x, int y) {
    char *k = &known[(size_t)x * (size_t)places + (size_t)y];
    if (!*k) { *k = 1; todo[n_todo++] = (Pair){ x, y }; }
}
/* goal < 0: is there a path that reads all of w and ends in an accepting state?  goal >= 0: is there a path to the state goal, with any word? */
static int explore(const Pda *p, const char *w, int goal) {
    int n = (int)strlen(w), found = 0;
    places = p->states * (n + 1); n_todo = calls = 0;
    known = calloc((size_t)places, (size_t)places);
    todo = malloc((size_t)places * (size_t)places * sizeof *todo);
    note(0, 0);
    while (n_todo && !found) {
        Pair t = todo[--n_todo];
        int q = t.y / (n + 1), at = t.y % (n + 1);
        if (goal < 0 ? at == n && p->accept[q] : q == goal) found = 1;
        for (int i = 0; i < p->moves; i++) {
            const Move *m = &p->m[i];
            if (m->from != q || (goal < 0 && m->read && m->read != w[at])) continue;
            int y = m->to * (n + 1) + at + (goal < 0 && m->read);
            if (m->pop) {                           /* go back to every place that has put this symbol before place t.x */
                for (int c = 0; c < calls; c++) if (call[c].x == t.x && call[c].symbol == m->pop) note(call[c].from, y);
            } else if (m->n == 0) note(t.x, y);
            else {                                  /* a new part begins at y. It may have been studied before */
                int c = 0;
                while (c < calls && !(call[c].from == t.x && call[c].symbol == m->push[0] && call[c].x == y)) c++;
                if (c < calls) continue;
                call[calls++] = (Call){ t.x, m->push[0], y };
                note(y, y);
                for (int z = 0; z < places; z++) if (known[(size_t)y * (size_t)places + (size_t)z])
                    for (int j = 0; j < p->moves; j++) {
                        const Move *b = &p->m[j];
                        int zq = z / (n + 1), za = z % (n + 1);
                        if (b->from == zq && b->pop == m->push[0] && (goal >= 0 || !b->read || b->read == w[za]))
                            note(t.x, b->to * (n + 1) + za + (goal < 0 && b->read));
                    }
            }
        }
    }
    free(known); free(todo);
    return found;
}
int accepts(const Pda *p, const char *w) { return explore(p, w, -1); }
int reaches(const Pda *p, int state) { return explore(p, "", state); }
```

The predictions are 8, 4, 15, and 21.

(a) It enters the same place again and again, each time with a higher stack. But the pair for this place has been collected before, so there is nothing new to do. There are only finitely many pairs. (b) It finds an error in the good program: *g* is called from line 0 with a free lock and "returns" to line 3. This is a *false alarm*. The analysis covers more than the program can do. (c) That the machine describes the program correctly: that nothing else uses the lock, that the condition "?" has no side effects, and that the translation and your program have no errors.

</details>

## Quiz 10

Allow 90 minutes, on paper. Questions 2, 3, and 5 to 11 are well-known exercises or results. Versions of them are in the textbooks [1] and [11].

1. Give all situations of the machine in Figure 10.1 for the word 001. Why is the word not accepted?

2. Describe a PDA for the words over {*a*, *b*} with as many *a* as *b*. Can you do it so that at most one move is possible in each situation?

3. Describe a PDA for the language of all $`a^ib^jc^k`$ with *i* = *j* or *j* = *k*.

4. Write down the accepting run of the machine of Theorem 10.3 for *S* → *aSb* | ε and the word *aabb*, as in Table 10.1.

5. Prove that the language of all $`a^n`$ where *n* is a square number is not context-free.

6. Which of these sets are context-free for every context-free language *L* and every regular language *R*? Give a proof or a counterexample. (a) *L* \ *R* (the words of *L* that are not in *R*). (b) *R* \ *L*.

7. Show that the complement of {$`a^nb^nc^n`$ : *n* ≥ 0} is context-free. What does this say about complements?

8. Show that the complement of the language {*ww*} over {*a*, *b*} is context-free. *Hint:* a word of even length is not of this form if and only if some letter in the first half is different from the letter at the same place in the second half. Think of the word as two pieces of odd length, with these letters in the middle.

9. Give a fast method to decide whether the language of a grammar is infinite. *Hint:* after some cleaning, look for a circle in a graph of variables.

10. Prove: every context-free language over an alphabet with only *one* symbol is regular.

11. For a language *L*, let Init(*L*) be the set of all beginnings of words in *L*. Prove: if *L* is context-free, then so is Init(*L*).

12. Take the PDA of a program as in Section 10.6. Prove that the stack can become arbitrarily high if and only if the automaton of Theorem 10.10(b) has a circle. What does this mean for a program without recursion?

<details><summary>Answers</summary>

1. (1, 001, empty), (2, 001, <span>$</span>), (2, 01, *A*<span>$</span>), (2, 1, *AA*<span>$</span>), (3, ε, *A*<span>$</span>). Now the word has been read, but state 3 is not accepting. A move to state 4 is not possible, because the top of the stack is *A*.

2. The stack stores the surplus: only letters *a* if there were more *a* so far, only letters *b* otherwise. Begin with <span>$</span> on the stack. For the letter *a*: if the top is *b*, take it; otherwise put *a*. For *b* the same with exchanged roles. In our notation: *a*, *b* → ε; *a*, *a* → *aa*; *a*, <span>$</span> → *a*<span>$</span>. These moves are never possible at the same time. The word is accepted if <span>$</span> is on top after the last letter. To make this visible in the state: use a state "equal" (accepting) and a state "not equal". To know when to go back to "equal", mark the lowest letter in the stack, for example as *a'* or *b'*. Then at most one move is possible in each situation.

3. At the beginning, guess which condition holds. For *i* = *j*: put a symbol for each *a*, take one for each *b*, check that the bottom is reached, and read any number of *c*. For *j* = *k*: read all *a* without the stack, then put a symbol for each *b* and take one for each *c*.

4. The stacks: *S*<span>$</span>, then replace: *aSb*<span>$</span>, compare *a*: *Sb*<span>$</span>, replace: *aSbb*<span>$</span>, compare *a*: *Sbb*<span>$</span>, replace by ε: *bb*<span>$</span>, compare *b*: *b*<span>$</span>, compare *b*: <span>$</span>, and take <span>$</span>. Together with the first move, these are 1 + 3 + 4 + 1 = 9 moves.

5. Suppose that it is, and take *p* and *w* = $`a^{p^2}`$. Let *k* = |*vy*|, so 1 ≤ *k* ≤ *p*. For *i* = 2, we get a word with *p*² + *k* letters. But *p*² < *p*² + *k* ≤ *p*² + *p* < (*p* + 1)². So this is not a square number, a contradiction.

6. (a) Always context-free. *L* \ *R* = *L* ∩ (complement of *R*), and the complement of a regular language is regular. Use Theorem 10.7. (b) Not always. Take *R* = Σ\*. Then *R* \ *L* is the complement of *L*. By Theorem 10.8, some complement is not context-free.

7. A word is in the complement if it does not have the form *a*\**b*\**c*\*, or if it has the form $`a^ib^jc^k`$ with *i* ≠ *j* or with *j* ≠ *k*. The first set is regular. The words $`a^ib^jc^k`$ with *i* ≠ *j* are the concatenation of {$`a^ib^j`$ : *i* ≠ *j*}, which is context-free by question 2 of Chapter 9, and *c*\*. The third set is similar. The union is context-free by Theorem 9.12. So here a language is context-free, and *its* complement, the set of all $`a^nb^nc^n`$, is not. This is a direct example for Theorem 10.8.

8. Words of odd length are a regular set. Now let the length be 2*n*, and suppose that the letters number *i* and *n* + *i* are different, for some *i* from 1 to *n*. Cut the word into a first piece of length 2*i* − 1, with letter number *i* in its middle, and the rest, of length 2*n* − 2*i* + 1. The middle of the rest is letter number (2*i* − 1) + (*n* − *i* + 1) = *n* + *i* of the word. So the word is a piece of odd length with *a* in the middle, followed by one with *b* in the middle, or the other way around. The grammar: *S* → *AB* | *BA*, *A* → *XAX* | *a*, *B* → *XBX* | *b*, *X* → *a* | *b*. Conversely, take two such pieces of lengths 2*i* − 1 and 2*j* − 1. Then *n* = *i* + *j* − 1, and the middle of the second piece is number 2*i* − 1 + *j* = *n* + *i*. So the letters *i* and *n* + *i* are different. Add the regular set of the words of odd length by a union.

9. Transform the grammar into normal form. Keep only the variables that can produce some word (Theorem 9.8), and that can be reached from the start variable. Draw an arrow from *A* to *B* if there is a rule with *A* on the left and *B* on the right side. The language is infinite if and only if there is a circle. If there is one, *A* can produce *vAy*. Here *v* and *y* are not both empty after all variables are replaced by words, because no variable on a right side produces ε. So one can pump. If there is no circle, no path in a tree contains a variable twice. So there are only finitely many trees. All steps take polynomial time.

10. Let *p* be the number of the pumping lemma, and *m* = *p*! = 1 × 2 × ... × *p*. Let $`a^n`$ ∈ *L* with *n* ≥ *p*. Then *k* = |*vy*| is between 1 and *p*, and $`a^{n+jk}`$ ∈ *L* for all *j* ≥ 0. Because *k* divides *m*, also $`a^{n+m}`$ ∈ *L*. So for each remainder *r* from 0 to *m* − 1: if there is a word in *L* with length *n* ≥ *p* and remainder *r* modulo *m*, take the shortest such $`n_r`$. Then *L* contains exactly the lengths $`n_r, n_r + m, n_r + 2m, \ldots`$ among the lengths ≥ *p* with this remainder. This is the regular set $`a^{n_r}(a^m)`$\*. So *L* is the union of at most *m* such sets and finitely many words with fewer than *p* letters. It is regular.

11. Take a PDA *M* for *L*. Make two copies of it. The first one works as *M*. From each of its states there is a move ε, ε → ε to the same state in the second copy. In the second copy, each move that would read a symbol *a* is replaced by the same move with ε. Accepting are the copies of the accepting states of *M* in the second copy. A run in the first copy reads *x*. Then the second copy guesses the rest *y*. It accepts exactly if *xy* ∈ *L* for some *y*.

12. *If there is a circle:* every state of the automaton can be reached from its start state, because an arrow is drawn only from a state *x* with some pair [*x y*], and each such *x*, except *s*, was entered by an arrow from such a state. So one can go to the circle and around it as often as one likes. This gives stacks of any height, and each of them occurs. *If there is no circle:* no path visits a state twice, so with *n* states, no stack is higher than *n* − 1. In a program without recursion, no function can be entered again before it returns. So the height is at most the number of functions, and the whole program has only finitely many situations. It is a finite automaton.

If you missed question 1, 2, or 3, reread Section 10.1; for 4, 10.2; for 11, Sections 10.1 and 10.3; for 5 and 10, 10.4; for 6 to 9, 10.5; and for 12, 10.6.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| stack | 堆疊 | top-down | 由上而下 |
| pushdown automaton | 下推自動機 | return address | 返回位址 |
| deterministic | 確定性的 | recursion | 遞迴 |
| situation (configuration) | 格局 | lock | 鎖 |
| pumping lemma | 泵引理 | false alarm | 誤報 |

## References

1. John E. Hopcroft, Rajeev Motwani, and Jeffrey D. Ullman, *Introduction to Automata Theory, Languages, and Computation*, 3rd edition, Pearson, 2006, Chapters 6 and 7.
2. Klaus Samelson and Friedrich L. Bauer, "Sequential Formula Translation", *Communications of the ACM* 3(2), 1960, pp. 76–83. [doi:10.1145/366959.366968](https://doi.org/10.1145/366959.366968).
3. Anthony G. Oettinger, "Automatic Syntactic Analysis and the Pushdown Store", in *Structure of Language and Its Mathematical Aspects*, Proceedings of Symposia in Applied Mathematics 12, 1961, pp. 104–129. [doi:10.1090/psapm/012/9975](https://doi.org/10.1090/psapm/012/9975).
4. Yehoshua Bar-Hillel, Micha Perles, and Eli Shamir, "On Formal Properties of Simple Phrase Structure Grammars", *Zeitschrift für Phonetik, Sprachwissenschaft und Kommunikationsforschung* 14, 1961. [doi:10.1524/stuf.1961.14.14.143](https://doi.org/10.1524/stuf.1961.14.14.143).
5. Stuart M. Shieber, "Evidence Against the Context-Freeness of Natural Language", *Linguistics and Philosophy* 8(3), 1985, pp. 333–343. [doi:10.1007/BF00630917](https://doi.org/10.1007/BF00630917).
6. J. Richard Büchi, "Regular Canonical Systems", *Archiv für mathematische Logik und Grundlagenforschung* 6, 1964, pp. 91–111. [doi:10.1007/BF01969548](https://doi.org/10.1007/BF01969548).
7. Thomas Reps, Susan Horwitz, and Mooly Sagiv, "Precise Interprocedural Dataflow Analysis via Graph Reachability", *POPL 1995*, pp. 49–61. [doi:10.1145/199448.199462](https://doi.org/10.1145/199448.199462).
8. Ahmed Bouajjani, Javier Esparza, and Oded Maler, "Reachability Analysis of Pushdown Automata: Application to Model-Checking", *CONCUR 1997*, pp. 135–150. [doi:10.1007/3-540-63141-0_10](https://doi.org/10.1007/3-540-63141-0_10).
9. Thomas Ball, Vladimir Levin, and Sriram K. Rajamani, "A Decade of Software Model Checking with SLAM", *Communications of the ACM* 54(7), 2011, pp. 68–76. [doi:10.1145/1965724.1965743](https://doi.org/10.1145/1965724.1965743).
10. Microsoft, ["Static Driver Verifier"](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/static-driver-verifier). Opened in December 2026.
11. Michael Sipser, *Introduction to the Theory of Computation*, 3rd edition, Cengage, 2013, Chapter 2.
12. Robert W. Floyd, "On the Nonexistence of a Phrase Structure Grammar for ALGOL 60", *Communications of the ACM* 5(9), 1962, pp. 483–484. [doi:10.1145/368834.368898](https://doi.org/10.1145/368834.368898).
