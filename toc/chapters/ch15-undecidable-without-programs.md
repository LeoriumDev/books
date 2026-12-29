# Chapter 15. Undecidable problems without programs

All undecidable questions so far were about machines, programs, or grammars. Perhaps you think: "This happens only when a program asks about programs. My problem is about tiles, or about equations, so it must have an algorithm."

This chapter shows that it is not so. There are undecidable problems about replacing letters in a word, about rows of small tiles, about colored squares on a floor, and about whole numbers. A child can understand each of them. None of them mentions a machine. But in each of them, a machine can hide.

The method is always the same. We take the run of a machine and write it down in another material: in letters, in tiles, in colors. Then a question about the material is a question about the run.

By the end of the chapter you should be able to:

- translate a Turing machine into rules for words, and explain why the translation is exact;
- say which grammars describe the same languages as Turing machines;
- turn a question about rules into a question about tiles, and this one into a question about an ambiguous grammar;
- explain how colored squares can calculate;
- recognize the undecidable problems behind some limits of everyday tools.

You need Chapters 9 and 12 to 14.

## 15.1 Rules for words

Here is a small game. You have the word *abab* and one rule: *ab* → *ba*. You may replace any *ab* in the word by *ba*. Can you reach *bbaa*? Yes: *abab*, *baab*, *baba*, *bbaa*. Can you reach *aabb*? No, because every step moves an *a* to the right.

<div class="thm" id="thm-15-1" data-status="definition" data-uses="">

**Definition 15.1 (system of rules).** A **system of rules** is a finite list of rules *l* → *r*, where *l* and *r* are words that are not empty. A **step** replaces one occurrence of *l* in a word by *r*, where *l* → *r* is one of the rules. The word *x* **can be turned into** *y* if there is a list of zero or more steps that leads from *x* to *y*.

</div>

Other names are *string rewriting system* and *semi-Thue system*, after Axel Thue, who studied such questions in 1914.

In the small game, it was easy to say what can be reached. How hard can this be, for other rules? As hard as the halting problem. For a step of a Turing machine is also a small, local replacement.

We write a situation of a machine as a word, as in Theorem 14.7: the symbols on the tape, and the state directly before the symbol under the head. This time, we put brackets around it. For example, [1*start*0] means: the tape contains 10, the head is on the 0, and the state is *start*.

<div class="thm" id="thm-15-2" data-status="proved" data-uses="12.1 12.2 12.4 13.2 13.4 15.1">

**Theorem 15.2 (machines and rules).** (a) For each Turing machine *M* with one tape, one can write a system of rules such that for each input *w*: *M* accepts *w* if and only if the word [*start* *w*] can be turned into the word [*yes*].

(b) The following question is undecidable: given a system of rules and two words *x* and *y*, can *x* be turned into *y*? It stays undecidable if the system and *y* are fixed, and only *x* is given.

</div>
<div class="proof">

*Idea.* One rule of the machine becomes a few rules for words. At the end, the state *yes* eats everything around it, so that only one last word is possible.

1. First add the missing rules of *M*, which go to *no*. The letters of our words are the symbols, the states, and the two brackets. These must all be different signs; if not, give some of them new names.
2. *Steps of the machine.* Take a rule *q*, *s* → *t*, *r*, *D* of *M*. For *D* = S, write *qs* → *tr*. For *D* = R, write *qs* → *rt*. For *D* = L, write *aqs* → *tar* for each symbol *a*, and also [*qs* → [*t*\_*r*, for the case that a new cell on the left is needed.
3. *New cells on the right.* For each state *q* except *yes* and *no*, write *q*] → *q*\_]. This adds a blank when the head has moved behind the written part.
4. *The end.* For each symbol *a*, write *yes a* → *yes* and *a yes* → *yes*.
5. *If M accepts w.* Each step of *M* is one step with the rules of point 2, sometimes after a new blank from point 3. So we come to a word that contains *yes*. Then *yes* eats all symbols, and [*yes*] is left.
6. *If [start w] can be turned into [yes].* In each step, exactly one state is in the word. As long as this is not *yes*, there is at most one possible step: if a symbol *s* stands behind the state *q*, only the rule of *M* for *q* and *s* fits, and for *D* = L, the sign before *q* decides which version. If a bracket stands behind the state, only point 3 fits. And with *no*, nothing fits. So the words show the run of *M*, one situation after the other. At some time, *yes* appears. So *M* accepts *w*.
7. *(b)* By Theorems 13.2 and 12.4, there is a machine with one tape that recognizes ACCEPT. Take its system of rules from (a), and *y* = [*yes*]. If one could decide whether [*start* *w*] can be turned into *y*, one could decide ACCEPT. This contradicts Theorem 13.4.

</div>

<figure>
<img src="../figures/fig15-1.svg" width="680" alt="The words from [S1] to [Y], one per line. The part that the next rule replaces is colored, and the rule stands on the right.">
<figcaption><b>Figure 15.1</b> The machine of Figure 12.2 adds 1 to the binary number 1, with rules for words. The state <i>start</i> is written S, <i>carry</i> is C, and <i>yes</i> is Y. On the right is the rule for the next step.</figcaption>
</figure>

There is something to learn from the proof. For a fixed machine, the system of rules is fixed, too. So there is *one* list of rules for which no program can say, for every word *x*, whether it leads to [*yes*].

### Check yourself

1. In step 6, why is it important that each case of *M* has only one rule?
2. Is the set of all triples (system, *x*, *y*) such that *x* can be turned into *y* recognizable?

<details><summary>Answers</summary>

1. Otherwise, the words could follow several different runs. For a machine that guesses, this would even be fine: [*yes*] can be reached if and only if *some* run accepts. But for a machine without guesses, we want to know what *the* run does.
2. Yes. Try all lists of steps, short ones first. The list of steps is the evidence.

</details>

## 15.2 Grammars without limits

A context-free grammar replaces one variable at a time, and it does not look at the neighbors. If we allow whole rows on the left side of a rule, we get a system of rules that produces a language.

<div class="thm" id="thm-15-3" data-status="definition" data-uses="9.1">

**Definition 15.3 (general grammar).** A **general grammar** is like a context-free grammar, but its rules have the form α → β, where α and β are finite rows of variables and characters, and α contains at least one variable. β may be empty. A step replaces one occurrence of α in a row by β. The language of the grammar is the set of all words over Σ that can be reached from the start variable.

</div>

Other names are *unrestricted grammar* and *type-0 grammar*.

What can such grammars describe? The words are produced, not read. Still, the answer is an old friend.

<div class="thm" id="thm-15-4" data-status="proved" data-uses="12.2 12.4 15.2 15.3">

**Theorem 15.4 (general grammars and machines).** A language is the language of a general grammar if and only if it is recognizable.

</div>
<div class="proof">

*Idea.* For one direction, try all derivations. For the other direction, let the run go *backward*: begin with [*yes*], and guess how the machine came there.

1. *From a grammar to a machine.* For the input *w*, a machine calculates all rows that can be reached from the start variable in 1 step, in 2 steps, in 3 steps, and so on. For each number of steps, there are only finitely many rows. If *w* is among them, the machine says yes.
2. *From a machine to a grammar.* Let a machine *M* with one tape recognize *L* ⊆ Σ\*. Take its system of rules from Theorem 15.2(a), and turn each rule around: from *l* → *r*, make *r* → *l*. All signs that are not in Σ are variables: the states, the brackets, the blank, and all other symbols of the tape. Each reversed rule contains a state on its left side, so it contains a variable.
3. Add a start variable *A* and three rules: *A* → [*yes*]; then [*start* → ε; and ] → ε.
4. *Every word of L is produced.* If *M* accepts *w*, then [*start* *w*] can be turned into [*yes*]. So the reversed rules lead from [*yes*] to [*start* *w*]. Then the last two rules remove the beginning and the right bracket. This leaves *w*.
5. *Nothing else is produced.* Look at a derivation of a word *w* ∈ Σ\*. It begins with *A* ⇒ [*yes*]. The right bracket is removed at some time. No later step needs it, so we may do this step last. Each reversed rule keeps exactly one state in the row, and in the end, there is no state. So the rule [*start* → ε was used. After it, no reversed rule fits any more, because there is no state. So the reversed rules came first. They led to a row [*start* *z*], and then only the two ends were removed. So *z* = *w*.
6. So the reversed rules lead from [*yes*] to [*start* *w*]. So [*start* *w*] can be turned into [*yes*], and by Theorem 15.2(a), *M* accepts *w*.

</div>

<figure>
<img src="../figures/fig15-2.svg" width="680" alt="A derivation of the word aa: from the start variable A to [Y], then seven reversed rules lead to [Saa], and then the two ends are removed.">
<figcaption><b>Figure 15.2</b> A general grammar produces the word <i>aa</i>. It runs a machine for "an even number of <i>a</i>" backward. (S is <i>start</i>, O is <i>odd</i>, Y is <i>yes</i>.) The last two steps remove the ends.</figcaption>
</figure>

Now the picture from Part II is complete. Noam Chomsky described these levels of grammars in 1959 [1]. They are called the **Chomsky hierarchy**.

**Table 15.1** Grammars and machines.

| rules | machine | where |
|---|---|---|
| *A* → *aB*, *A* → ε | finite automaton | Chapter 5 |
| *A* → any row | pushdown automaton | Chapter 10 |
| α → β, and β is never shorter than α | Turing machine that guesses and uses only the cells of its input | Chapter 25 |
| α → β | Turing machine | this section |

(In the third line, one special rule for the empty word is allowed.)

### Check yourself

1. In step 1 of the proof, the machine never says no. Could we change it so that it does, when all rows are longer than *w*?
2. In step 2, why must the states be variables, and not characters of Σ?

<details><summary>Answers</summary>

1. No. Rows may become shorter again, because β may be shorter than α. (If this is forbidden, the idea works: see question 8.)
2. A row that still contains a state is an unfinished piece of work. Because states are variables, such a row is not a word of the language.

</details>

## 15.3 Rows of tiles

Now a puzzle for a rainy day. A **tile** has a word at the top and a word at the bottom. You have a few kinds of tiles, and as many copies of each as you like. Can you put tiles in a row so that the top and the bottom give the *same* word?

<figure>
<img src="../figures/fig15-3.svg" width="680" alt="Above, three kinds of tiles: 000 over 10, 0 over 00, 110 over 1. Below, the row 3, 1, 2, 2, 2, in which both the top and the bottom give 110000000.">
<figcaption><b>Figure 15.3</b> Three kinds of tiles, and a shortest solution. It uses five tiles.</figcaption>
</figure>

Try these three kinds, written as top/bottom: *ba*/*b*, *a*/*bba*, *b*/*a*. They look harmless. But the shortest solution has 30 tiles. (The lab finds it.) So a short puzzle can need a long solution. And how long should you search before you give up?

<div class="thm" id="thm-15-5" data-status="proved" data-uses="14.1 14.2 15.1 15.2">

**Theorem 15.5 (Post's correspondence problem).** Given is a finite list of tiles, each with two words that are not empty. A **solution** is a row of one or more tiles from the list, in which each tile may be used many times, such that the words at the top, one after the other, give the same word as the words at the bottom. The following questions are undecidable:

(a) Is there a solution that begins with the first tile of the list?

(b) Is there any solution?

</div>
<div class="proof">

*Idea.* The common word of top and bottom is the whole way from *x* to *y*. The bottom is always one step ahead of the top. To catch up, the top must repeat what the bottom has said, and so it forces the bottom to go on.

1. *The tiles for (a).* Let a system of rules and two words *x* and *y* be given, not empty. (We only need words that are not empty: in Theorem 15.2, each has two brackets.) We use two new signs | and <span>$</span>. The *first tile* has | at the top and |*x*| at the bottom. The *last tile* has *y*|<span>$</span> at the top and <span>$</span> at the bottom. For each letter *a* that appears in *x*, *y*, or the rules, there is a *copy tile* with *a* at the top and at the bottom. The *bar tile* has | at the top and at the bottom. And for each rule *l* → *r*, there is a *rule tile* with *l* at the top and *r* at the bottom.
2. *From a way to a solution.* Let $`x = u_0, u_1, \ldots, u_k = y`$ be a way, where each word comes from the one before by one step. Begin with the first tile. For each step from $`u_i`$ to $`u_{i+1}`$, put down copy tiles for the letters that do not change, and the tile of the rule in the right place. This gives $`u_i`$ at the top and $`u_{i+1}`$ at the bottom. Then put down the bar tile. At the end, put down the last tile. Now both rows are |$`u_0`$|$`u_1`$|...|$`u_k`$|<span>$</span>.
3. *From a solution to a way.* Take a solution that begins with the first tile. Count the signs |. The first tile has one more at the bottom than at the top. The last tile has one more at the top. All other tiles have equally many. So the first tile and the last tile are used equally often, and the last tile is used at least once. The sign <span>$</span> is only in the last tile, at the end of both words. So the first <span>$</span> at the top and the first <span>$</span> at the bottom belong to the same tile. Cut the row behind this tile. The top and the bottom are still equal, and now the last tile is used exactly once, at the end.
4. The same count for the shorter row shows that the first tile is used exactly once, too.
5. Between them, there are only copy tiles, rule tiles, and bar tiles. Cut the row at the bar tiles into blocks. Let block *i* have the word $`t_i`$ at the top and $`b_i`$ at the bottom, for *i* = 1, ..., *m*. A block may be empty. A block consists of copy tiles and rule tiles, so $`t_i`$ can be turned into $`b_i`$: use the rules of its tiles one after the other.
6. Now compare the two rows between the signs |. The top is |$`t_1`$|$`t_2`$|...|$`t_m y`$|<span>$</span>, and the bottom is |*x*|$`b_1`$|...|$`b_m`$<span>$</span>. So $`t_1 = x`$, then $`t_2 = b_1`$, $`t_3 = b_2`$, and so on, and $`t_m y = b_{m-1}`$, and $`b_m`$ is empty. (If *m* = 1, this means $`t_1 y = x`$.)
7. No rule has an empty side. So the last block, with $`b_m`$ empty, has no tiles, and $`t_m`$ is empty, too. So $`x = t_1`$ can be turned into $`b_1 = t_2`$, this into $`b_2 = t_3`$, and so on, up to $`b_{m-1} = y`$. (If *m* = 1, then *x* = *y*.) So *x* can be turned into *y*.
8. So this is a reduction from the question of Theorem 15.2(b) to question (a). So (a) is undecidable.
9. *From (a) to (b).* We must force the first tile to be first. Let \* and ! be two new signs. For a word $`w = a_1 a_2 \ldots a_n`$, let ←*w* be the word with a star *before* each letter, $`\ast a_1 \ast a_2 \ldots \ast a_n`$, and let *w*→ be the word with a star *behind* each letter, $`a_1 \ast a_2 \ast \ldots a_n \ast`$. Replace each tile with *u* above *v* by a tile with ←*u* above *v*→. If *u* above *v* is the first tile of the list, make one *additional tile* from it: ←*u* above \**v*→, with one star more. And add an *end tile* with \*! above !.
10. If the old tiles have a solution that begins with the first tile, use the additional tile for its first place and the new versions for all others. Then the top is $`\ast c_1 \ast c_2 \ldots \ast c_n`$, and the bottom is $`\ast c_1 \ast c_2 \ldots \ast c_n \ast`$. The end tile completes both.
11. Now take any solution with the new tiles. Its first tile must have the same sign at the beginning of both words. Only the additional tile has this. (All tops begin with a star. The other bottoms begin with a letter or with !.) There is a sign ! in the row, because without the end tile, the top would end with a letter and the bottom with a star. Cut the row behind the first !, as in step 3. Then delete all stars and the end tile. This gives a row of old tiles, and it begins with the first tile. The top and the bottom are still equal, because we deleted the same signs in both.
12. So the new tiles have a solution if and only if the old ones have a solution that begins with the first tile. So (a) can be reduced to (b).

</div>

<figure>
<img src="../figures/fig15-4.svg" width="680" alt="Above, the row of 14 tiles. Below, the top word and the bottom word, cut at the signs |. Below each word of the top stands the next one.">
<figcaption><b>Figure 15.4</b> The tiles for the question "can <i>abab</i> be turned into <i>bbaa</i> with <i>ab</i> → <i>ba</i>?" The tile of the rule is colored. The bottom shows the next word while the top still shows the old one. One block may use several rule tiles at once. So there is a shorter solution with only 9 tiles, which goes from <i>abab</i> to <i>baba</i> to <i>bbaa</i>.</figcaption>
</figure>

<figure>
<img src="../figures/fig15-5.svg" width="680" alt="Above, the four new tiles. Below, the only way to begin and to end: the additional tile, the second tile, and the tile with the exclamation mark.">
<figcaption><b>Figure 15.5</b> The trick with the stars, for the tiles <i>ab</i>/<i>a</i> and <i>a</i>/<i>ba</i>. The stars at the top come one place earlier than those at the bottom. Only the additional tile can begin, and only the tile with ! can end.</figcaption>
</figure>

Emil Post published this theorem in 1946 [2]. The proof here is a common one from textbooks, for example [3] and [20].

The number of tiles matters. With two kinds of tiles, the problem is decidable [4]. With five kinds, it is undecidable [5]. For four kinds, Vesa Halava and Ville Salo published a preprint in December 2026 which says that it is undecidable, too. They also wrote the proof in the language of Lean, a program that checks proofs [22]. A preprint has not yet been reviewed by a journal. For three kinds, we know of no answer.

### Check yourself

1. In step 1, why do we need the copy tiles?
2. For the tiles in Figure 15.4, there is a very short solution if we may begin with any tile. Find one.

<details><summary>Answers</summary>

1. A step changes only a small part of the word. The rest must be the same at the top and, one block later, at the bottom. The copy tiles carry it over.
2. A single copy tile, for example *a* above *a*, or the bar tile alone. This is why step 9 is necessary: with the stars, a copy tile cannot begin.

</details>

## 15.4 Is my grammar ambiguous?

Tiles are a good starting point for reductions, because they are so simple. Here is a question from practice. A grammar is ambiguous if some word has two parse trees (Chapter 9). For a programming language, this can be a serious problem. Is there a program that finds it?

<div class="thm" id="thm-15-6" data-status="proved" data-uses="9.2 9.3 13.5 14.1 14.2 15.5">

**Theorem 15.6 (ambiguity).** It is undecidable whether a given context-free grammar is ambiguous. The set of all grammars that are *not* ambiguous is not even recognizable.

</div>
<div class="proof">

*Idea.* One variable produces the tops of a row of tiles, and another one produces the bottoms. Both also write down which tiles they used.

1. Let the tiles be $`u_1/v_1, \ldots, u_n/v_n`$. Take *n* new characters $`d_1, \ldots, d_n`$, the names of the tiles. The grammar has the rules *S* → *A* | *B*, and for each *k*:

    $`A \to u_k A d_k`$ | $`u_k d_k`$, and $`B \to v_k B d_k`$ | $`v_k d_k`$.

2. *A* produces exactly the words $`u_{k_1} u_{k_2} \cdots u_{k_m} d_{k_m} \cdots d_{k_2} d_{k_1}`$ with *m* ≥ 1. The names at the end come in the opposite order. *B* does the same with the bottoms.
3. In a word that *A* produces, the names at the end tell us which rules were used, and in which order. So each word has at most one tree with the root *A*. In the same way, it has at most one with the root *B*.
4. So a word has two trees with the root *S* if and only if both *A* and *B* produce it. Then the names are the same, so it is the same row of tiles. And the parts before the names are the same. So the tops and the bottoms of this row give the same word: a solution.
5. In the other direction, a solution gives a word that both *A* and *B* produce. So the grammar is ambiguous if and only if the tiles have a solution. This is a reduction from question (b) of Theorem 15.5.
6. *Not recognizable.* A machine can recognize the *ambiguous* grammars: go through all words, and for each word, go through its leftmost derivations with 1, 2, 3, ... steps, taking turns, until some word has two of them (Theorem 9.3). If the other grammars were recognizable, too, the question would be decidable, by Theorem 13.5.

</div>

<figure>
<img src="../figures/fig15-6.svg" width="680" alt="Two parse trees for the word 110000000 followed by the names 2 2 2 1 3. Left, each level adds a top of a tile and its name. Right, each level adds a bottom and the same name.">
<figcaption><b>Figure 15.6</b> The solution of Figure 15.3 gives a word with two parse trees. Left, the tops. Right, the bottoms. The names 1, 2, 3 of the tiles stand at the end, in the opposite order.</figcaption>
</figure>

So nobody can sell you a program that reads any grammar and always says correctly whether it is ambiguous. What do the tools do?

- They use a *stricter* test. A **conflict** means that the parser of Chapter 11 has two possible actions. A grammar without conflicts is not ambiguous. If there are conflicts, the grammar may be ambiguous or not. So this test gives false alarms, but it misses nothing.
- They search for an example, but not forever. For a conflict, the parser generator Bison can look for a word with two trees. The method is from Chinawat Isradisaikul and Andrew Myers [6]. In the source code of Bison, there is a time limit for this search: 5 seconds for one conflict [7]. If the time is over, it shows a weaker kind of example. After this chapter, you know why such a limit is necessary.

### Check yourself

1. Which word belongs to the solution "tile 1, tile 1" of the list with the single tile *a*/*a*? Draw its two trees.
2. Your colleague's grammar has 12 rules, and a program has checked all words with up to 20 characters. None has two trees. What do you know?

<details><summary>Answers</summary>

1. The word is $`aad_1d_1`$. The first tree uses *S* → *A*, *A* → $`aAd_1`$, *A* → $`ad_1`$. The second one is the same with *B*.
2. Only that there is no short example. There may be a longer one. And no computable function of the size of the grammar tells you how far you must search in every case. Otherwise, ambiguity would be decidable.

</details>

## 15.5 Colored squares

The next puzzle has no row, but a whole floor. A **Wang tile** is a square with a color on each of its four edges. A set has finitely many kinds of squares, and there are as many copies of each as you like. You may not turn them or flip them. You want to cover the whole plane, without an end in any direction, such that two neighbors always have the same color on their common edge. Hao Wang asked in 1961 whether a program can find out, for a given set, if this is possible [8].

How can squares calculate? Look at a covered floor from below to above. Read the colors on the horizontal lines, row by row. If the colors are symbols of a tape, then each row of squares can turn one situation into the next one. The colors on the vertical lines are messages: "the head comes over to you, in state *t*".

<div class="thm" id="thm-15-7" data-status="proved" data-uses="13.4 13.5 13.10 14.1 14.2">

**Theorem 15.7 (squares with a given one).** Given is a finite set of Wang tiles, and one of them is marked. It is undecidable whether the plane can be covered with squares of this set such that the marked one is used at least once. The set of all "yes" cases is not even recognizable.

</div>
<div class="proof">

*Idea.* The marked square is the head of a machine at the beginning. The rows above it must show the run of the machine. If the machine stops, no next row is possible.

1. We use the machine of *c*′ from Theorem 13.10. Its code can be calculated from a pair *c*#*w*, and it stops on the empty tape if and only if $`M_c`$ stops on *w*. Call it *M*, and add its missing rules, which go to *no*.
2. The colors are: the symbols; the pairs "*q s*" of a state and a symbol; the messages "*t* →" and "← *t*" for each state *t*; and the names *west*, *east*, *ground*, and –. Table 15.2 shows the squares. There is no square with *yes* or *no* on its lower edge.
3. *The first row.* Look at a place with the marked square. On its left, only the second square of the table fits, and on the left of that, only the same one again. In the same way, the third square covers the whole right side. So the upper edges of this row show the situation at the beginning: a blank tape, and the head in the state *start*.
4. *The next row.* Suppose that the upper edges of a row show a situation of *M*: exactly one edge has a pair "*q s*", and all others have symbols. If *q* is not *yes* or *no*, exactly one square fits above "*q s*", the one of the rule for *q* and *s*. If the rule moves the head to the right, it sends the message "*t* →" to its right neighbor. This must be the square "arrives from the left". Can there be other messages in this row, perhaps from far away? No. A message *t* → stands on the right side of only one kind of square, a rule square, and ← *t* stands on the left side of only one kind, again a rule square. A rule square needs a pair on its lower edge, and this row has only one pair. The squares for an arriving head have no message on their other side, so they do not pass one on. So all other squares get no message, and they must be copy squares. The upper edges now show the next situation. The other two directions are similar.
5. So by induction, row number *i* above the first one must show the situation after *i* steps.
6. If *M* stops, then some row shows *yes* or *no*, and no square fits above it. So the plane cannot be covered.
7. If *M* runs forever, all rows above the first one can be filled. And below the first row, we use only the fourth square. So the plane can be covered, and the marked square is used.
8. So the plane can be covered in this way if and only if $`M_c`$ does not stop on *w*. (Send words that are not pairs to a set with a single square, marked, with the same color on all edges. They are not in HALT, and this set covers the plane.) So the complement of HALT can be reduced to our question. The complement of HALT is not recognizable (Section 13.4). So by Theorem 14.2, the set of all "yes" cases is not recognizable, and the question is undecidable.

</div>

**Table 15.2** The squares for a machine. Here *s* is any symbol, and *t* is any state. The sign – is a color, too. It means "no message".

| square | left | below | right | above |
|---|---|---|---|---|
| marked: the head at the beginning | *west* | *ground* | *east* | *start* \_ |
| on its left | *west* | *ground* | *west* | \_ |
| on its right | *east* | *ground* | *east* | \_ |
| under the first row | – | *ground* | – | *ground* |
| copy | – | *s* | – | *s* |
| rule *q*, *s* → *t*, *r*, S | – | *q s* | – | *t r* |
| rule *q*, *s* → *t*, *r*, R | – | *q s* | *t* → | *r* |
| rule *q*, *s* → *t*, *r*, L | ← *t* | *q s* | – | *r* |
| the head arrives from the left | *t* → | *s* | – | *t s* |
| the head arrives from the right | – | *s* | ← *t* | *t s* |

<figure>
<img src="../figures/fig15-7.svg" width="680" alt="Five squares wide and four rows high. The lowest row shows the blank tape with the head in the state start. Each row above shows the situation after one more step. No square fits above yes 1.">
<figcaption><b>Figure 15.7</b> A machine as a floor. The rules are <i>start</i>, _ → <i>b</i>, 1, R; then <i>b</i>, _ → <i>c</i>, 1, L; then <i>c</i>, 1 → <i>yes</i>, 1, S. The marked square is colored. Time goes up. After three steps, the machine stops, and no square fits above "<i>yes</i> 1".</figcaption>
</figure>

What if no square is marked? Then a floor could use only the copy squares, for example, and there would be no calculation at all. It is much harder to force a calculation to begin. Wang's student Robert Berger did it in 1966.

<div class="thm" id="thm-15-8" data-status="cited" data-uses="">

**Theorem 15.8 (tiling the plane).** It is undecidable whether the plane can be covered with squares of a given finite set of Wang tiles. (Robert Berger proved this in 1966 [9]. Raphael Robinson gave a simpler proof in 1971 [10].)

</div>

This theorem has a surprising consequence, which Wang had seen before. If each set that covers the plane could also do it with a *repeating* pattern, then the question would be decidable (question 11). So there must be sets of squares that cover the plane, but never with a repeating pattern! The set in Berger's publication has more than 20,000 squares, and later sets are much smaller. Emmanuel Jeandel and Michaël Rao found one with only 11 squares, and showed with a computer that no set with 10 or fewer exists [11]. If other shapes than squares are allowed, a single shape is enough, if you may also turn it over. David Smith and others published such a shape in 2024 [12].

### Check yourself

1. In Figure 15.7, the squares know nothing about the machine as a whole. What does each square check?
2. Is it decidable whether a given set of squares can cover a floor with 100 × 100 squares?

<details><summary>Answers</summary>

1. Only that its four edges fit to its neighbors. This is the same reason why the rules for words work: a step of a Turing machine is local.
2. Yes. There are only finitely many ways to fill such a floor. Try them all. (This may take very long. See Chapter 21.)

</details>

## 15.6 Equations

The last problem is the oldest one. In 1900, David Hilbert gave a famous talk about open problems of mathematics. Number 10 on his list was a task: find a method that tells, for each equation between polynomials with whole numbers, whether it has a solution in whole numbers.

A **polynomial** is built from variables and whole numbers with +, −, and ×. Here are three equations:

- $`x^2 + y^2 = z^2`$ has many solutions, such as 3, 4, 5.
- $`x^2 = 2y^2 + 2y + 3`$ has none. (The right side is odd, so *x* must be odd, and then $`x^2`$ leaves the remainder 1 after division by 4. But 2*y*(*y* + 1) is a multiple of 4, so the right side leaves the remainder 3.)
- $`x^3 + y^3 + z^3 = 42`$ has a solution, but it was found only in 2019, by Andrew Booker and Andrew Sutherland, after a very long computation [13]:

```math
(-80538738812075974)^3 + 80435758145817515^3 + 12602123297335631^3 = 42
```

As for the tiles, a search finds a solution if there is one. The question is when to stop.

<div class="thm" id="thm-15-9" data-status="cited" data-uses="">

**Theorem 15.9 (Hilbert's tenth problem).** No Turing machine decides, for each equation between polynomials with whole numbers as coefficients, whether it has a solution in whole numbers. (Yuri Matiyasevich completed the proof in 1970. It builds on work of Martin Davis, Hilary Putnam, and Julia Robinson. A complete proof is in [14].)

</div>

The proof is again of the same kind. In one version, one writes a whole run of a machine as a few numbers, and "this is a correct run" as an equation. The difficult part is to do this with + and × only. We leave it out.

This one has a direct meaning for tools. A program that checks other programs must often answer questions such as "can *x* × *y* be equal to *z* + 1 at this line?" If the variables are whole numbers without a limit, there is no complete method, by Theorem 15.9. The guide of the solver Z3 says so to its users: for such formulas, no procedure is always correct and always stops [15]. If there is only + and no product of two variables, there is a complete method (Chapter 18).

<figure>
<img src="../figures/fig15-8.svg" width="680" alt="A map: ACCEPT leads to rules for words, then to tiles with a first one, then to tiles, then to ambiguous grammars. Rules also lead to general grammars. HALT leads to marked squares. Berger's theorem and equations are cited.">
<figcaption><b>Figure 15.8</b> The reductions of this chapter. An arrow from K to L means: a program for L would give a program for K. For the two problems with a dashed frame, we only cite the proof.</figcaption>
</figure>

### Check yourself

1. In C, `int` has only finitely many values. Does Theorem 15.9 say anything about the equation `x*x*x + y*y*y + z*z*z == 42` in a C program?
2. An equation has a solution if and only if the search finds one. Why is this no decision method?

<details><summary>Answers</summary>

1. No, for two reasons. The theorem is about a method for *all* equations, and not about a single one. And it needs numbers without a limit. With 32 bits for each variable, there are $`2^{96}`$ cases, so in principle one can try them all. But $`2^{96}`$ steps are too many. So "decidable" does not mean "practical".
2. If there is no solution, the search never ends. We never get the answer "no".

</details>

## From idea to use

**The idea.** Axel Thue asked in 1914 for a method for the question of Section 15.1 [23]. In his version, each rule may be used in both directions. Emil Post proved in 1947 that there is no such method [16]. Andrey Markov proved it independently in the same year. The theorem about ambiguous grammars was published in 1962, among others by David Cantor [17].

**Compilers.** Some programming languages have a system of rules inside the compiler. In C++, a *template* is a pattern from which the compiler makes new code, and one template may use another one. So the compiler works like a system of rules, and this may go on forever. The manual of GCC says that a limit for the depth "is needed to detect endless recursions". The standard value is 900 [18].

**Grammars.** The compiler builder's answer to Theorem 15.6 is in Section 15.4: use a class of grammars for which a simple test exists, or search with a time limit.

**Textures.** Wang tiles themselves have a use that has nothing to do with undecidability. In computer graphics, one wants to cover a large ground with grass or stones without a pattern that the eye notices. Michael Cohen and others fill a few squares with pictures that fit together at edges of the same color. Then they cover the ground, and choose at random among the squares that fit [19]. They choose the set so that there is always a next square that fits. So nobody has to search.

**What is not used.** We know of no product that solves rows of tiles or uses squares to calculate. Post's tiles are a tool for proofs. The use of this chapter is to warn you. If your new query language, build tool, or configuration format has rules that replace things, and replacements can use each other, then some of the questions that you would like to ask about it are perhaps undecidable.

## Summary

- A step of a Turing machine is a local replacement. So systems of rules for words can do what machines do, and "can *x* be turned into *y*?" is undecidable.
- General grammars describe exactly the recognizable languages.
- Post's correspondence problem asks for a row of tiles with the same word at the top and at the bottom. It is undecidable.
- It is undecidable whether a context-free grammar is ambiguous. Tools use stricter tests, or a search with a limit.
- Wang tiles can show the run of a machine, row by row. With a marked square, we proved that covering the plane is undecidable. Berger proved it without a marked square.
- It is undecidable whether an equation with polynomials has a solution in whole numbers.
- In all these problems, a search finds every "yes" (or, for the plane, every "no"). There is no way to be sure of the other answer in every case.

This chapter leaves out some famous undecidable problems from mathematics, such as the word problem for groups. It also leaves out the proofs of Theorems 15.8 and 15.9, which need many pages. For the first one, see [10], and for the second one, see [14].

## Lab 15: From a machine to an ambiguous grammar

**Goal.** Follow one run of a machine through all reductions: from rules to tiles, and from tiles to a grammar. **Time:** about 4 hours. You can stop after Part 4 and still have a complete exercise. **Files:** [lab-15.zip](https://leorium.com/toc/downloads/lab-15.zip). Unpack it, and open a terminal in its folder.

```bash
sh run.sh
```

The given function `machine_rules` turns a machine into rules, as in Theorem 15.2.

**Part 1. Predictions (10 minutes).** Fill in `predict.h`.

**Part 2. Follow the rules (45 minutes).** Write `derive`. It finds a shortest way from one word to another. The test lets it run two machines.

**Part 3. The tiles (30 minutes).** Write `dominoes`. It makes the tiles of Theorem 15.5(a).

**Part 4. A row of tiles (45 minutes).** Write `arrange`. It turns the way from Part 2 into a solution, as in step 2 of the proof. The test prints the common word, and you can read the whole run in it.

**Part 5. Search (75 minutes).** Write `search`. It finds a shortest solution for any list of tiles. *Hint:* you do not have to remember the whole row, only the part by which one side is longer.

**Part 6. Trees (30 minutes).** Write `trees`. It counts the parse trees of a word in the grammar of Theorem 15.6, without building them.

**Questions to answer afterward.** (a) In the tests, `derive` and `search` always stop. For which inputs would your functions run forever, if there were no limit for the memory? (b) `search` finds the way from *abab* to *bbaa* by itself, although it knows nothing about rules. Why does the test give it the number of the first tile? (c) A solution with 30 tiles is hard to find by hand. How hard is it to *check*?

<details><summary>Solution and answers (open after trying)</summary>

```c
int derive(const System *s, const char *x, const char *y, char path[MAXPATH][WORD]) {
    clear_set();
    insert(x, -1, -1);
    for (int i = 0; i < items; i++) {               /* the words come in the order of their distance from x */
        if (strcmp(item[i].w, y) == 0) {
            int steps = 0;
            for (int k = i; item[k].from >= 0; k = item[k].from) steps++;
            for (int k = i, at = steps; k >= 0; k = item[k].from) strcpy(path[at--], item[k].w);
            return steps;
        }
        char w[WORD];
        strcpy(w, item[i].w);
        for (int k = 0; k < s->n; k++)
            for (const char *p = w; (p = strstr(p, s->left[k])); p++) {
                const size_t before = (size_t)(p - w), l = strlen(s->left[k]), r = strlen(s->right[k]);
                char next[WORD];
                if (strlen(w) - l + r >= WORD) continue;
                memcpy(next, w, before);
                strcpy(next + before, s->right[k]);
                strcpy(next + before + r, p + l);
                insert(next, i, k);
            }
    }
    return -1;
}
```

```c
static void add(Tiles *t, const char *top, const char *bottom) {
    strcpy(t->top[t->n], top);
    strcpy(t->bottom[t->n++], bottom);
}
void dominoes(const System *s, const char *x, const char *y, const char *letters, Tiles *t) {
    char w[WORD];
    t->n = 0;
    strcpy(w, "|"); strcat(w, x); strcat(w, "|");
    add(t, "|", w);
    strcpy(w, y); strcat(w, "|$");
    add(t, w, "$");
    for (const char *c = letters; *c; c++) { const char one[2] = { *c, '\0' }; add(t, one, one); }
    add(t, "|", "|");
    for (int k = 0; k < s->n; k++) add(t, s->left[k], s->right[k]);
}
/* The tile that copies this character. The copy tiles begin at number 2, and the last of them is | above |. */
static int copy(const Tiles *t, char c) {
    int k = 2;
    while (t->top[k][0] != c || t->top[k][1] || t->bottom[k][0] != c || t->bottom[k][1]) k++;
    return k;
}
int arrange(const System *s, int steps, char path[MAXPATH][WORD], const Tiles *t, int *order) {
    int n = 0;
    order[n++] = 0;
    for (int i = 0; i < steps; i++) {               /* write path[i] at the top and path[i + 1] at the bottom */
        const char *u = path[i], *v = path[i + 1];
        int k = 0, at = 0;
        for (;; at++) {                             /* which rule was used, and where? */
            for (k = 0; k < s->n; k++) {
                const size_t l = strlen(s->left[k]), r = strlen(s->right[k]);
                if (strncmp(u, v, (size_t)at) == 0 && strncmp(u + at, s->left[k], l) == 0 && strncmp(v + at, s->right[k], r) == 0 && strcmp(u + at + l, v + at + r) == 0) break;
            }
            if (k < s->n) break;
        }
        for (int j = 0; j < at; j++) order[n++] = copy(t, u[j]);
        order[n++] = t->n - s->n + k;
        for (const char *c = u + at + strlen(s->left[k]); *c; c++) order[n++] = copy(t, *c);
        order[n++] = copy(t, '|');
    }
    order[n++] = 1;
    return n;
}
```

```c
/* What is left over after some tiles: the first character says which side is longer (t top, b bottom), and then comes the part that the other side does not have yet. */
int search(const Tiles *t, int first, int *order) {
    clear_set();
    insert("", -1, -1);                             /* the beginning: nothing is left over */
    for (int i = 0; i < items; i++) {
        char w[WORD];
        strcpy(w, item[i].w);
        for (int k = 0; k < t->n; k++) {
            char top[2 * WORD] = "", bottom[2 * WORD] = "", next[WORD];
            if (i == 0 && first >= 0 && k != first) continue;
            if (w[0]) strcpy(w[0] == 't' ? top : bottom, w + 1);
            strcat(top, t->top[k]);
            strcat(bottom, t->bottom[k]);
            const size_t a = strlen(top), b = strlen(bottom), m = a < b ? a : b;
            if (strncmp(top, bottom, m) != 0) continue;
            if (a == b) {                           /* found: go back to the beginning */
                int n = 1, at;
                for (int j = i; item[j].from >= 0; j = item[j].from) n++;
                order[at = n - 1] = k;
                for (int j = i; item[j].from >= 0; j = item[j].from) order[--at] = item[j].used;
                return n;
            }
            if ((a > b ? a : b) - m + 2 > WORD) continue;
            next[0] = a > b ? 't' : 'b';
            strcpy(next + 1, (a > b ? top : bottom) + m);
            insert(next, i, k);
        }
    }
    return -1;
}
```

```c
int trees(const Tiles *t, const unsigned char *word) {
    int n = 0, found = 0;
    while (word[n] && word[n] < 128) n++;           /* the text ends here, and the names of the tiles begin */
    const int all = (int)strlen((const char *)word);
    if (n == all) return 0;
    for (int side = 0; side < 2; side++) {
        int at = 0, ok = 1;
        for (int k = all - 1; k >= n && ok; k--) {  /* the last name belongs to the first tile */
            const int tile = word[k] - 128;
            if (tile < 0 || tile >= t->n) { ok = 0; break; }
            const char *w = side ? t->bottom[tile] : t->top[tile];
            const int l = (int)strlen(w);
            ok = at + l <= n && memcmp(word + at, w, (size_t)l) == 0;
            at += l;
        }
        found += ok && at == n;
    }
    return found;
}
```

The predictions are 3, 1, 0, and 1.

(a) `derive` runs forever if *y* cannot be reached and the words can become longer and longer, for example for the rule *a* → *aa*, *x* = *a*, and *y* = *b*. `search` runs forever if there is no solution and the part that is left over can become longer and longer, for example for the single tile *aa*/*a*. For some of these inputs, a cleverer program could see that there is no solution. But by the theorems, no program sees it in all cases. (b) Without this, it would find the solution with the single tile *a*/*a*. (c) Easy: write down both words, and compare them. This difference between finding and checking is the topic of Part V.

</details>

## Quiz 15

Allow 90 minutes, on paper. Questions 4, 5, 8, 10, and 11 are well-known results. Versions of them are in the textbooks [3], [20], and [21], or in the papers of this chapter.

1. The only rule is *ab* → *ba*. (a) Prove that every way from *aaabbb* to *bbbaaa* has exactly 9 steps. (b) For which words *x* and *y* over {*a*, *b*} can *x* be turned into *y*? Prove your answer.
2. For each list of tiles, find a solution or prove that there is none. (a) *b*/*ba*, *bab*/*b*, *a*/*b*. (b) *aa*/*a*, *ab*/*b*, *ba*/*a*, *bb*/*b*. (c) *bab*/*ba*, *aba*/*aaa*, *aab*/*aaa*.
3. *Find the mistake.* "For a given number *m*, one can decide whether a list of tiles has a solution with at most *m* tiles. So try *m* = 1, 2, 3, and so on. If there is a solution, we find it. If not, we notice that there is none. So Post's correspondence problem is decidable."
4. Prove that Post's correspondence problem is decidable if all words on the tiles use only one letter.
5. Prove that it is undecidable even if all words on the tiles use only the two letters *a* and *b*.
6. Prove that the set of all lists of tiles that have *no* solution is not recognizable.
7. *Find the mistake.* "Take the grammar of Theorem 15.6 for a list of tiles that has a solution. The grammar is ambiguous. So its language is one of those in Theorem 9.6, for which every grammar is ambiguous."
8. A system of rules is given in which no right side is shorter than its left side. Prove that one can decide whether *x* can be turned into *y*.
9. Prove that it is undecidable whether a given general grammar produces any word at all.
10. A finite set of Wang tiles cannot cover the plane. Prove that there is a number *n* such that it cannot even cover a square floor with *n* × *n* squares. What does this say about the set of all "no" cases of Theorem 15.8?
11. A **repeating block** of a set of Wang tiles is a rectangle, correctly filled with squares of the set, such that its left side has the same colors as its right side, and its lower side has the same colors as its upper side. (a) Prove that a set with a repeating block covers the plane. (b) Use Theorem 15.8 and question 10 to prove that some set covers the plane, but has no repeating block.
12. (a) Two equations $`p = 0`$ and $`q = 0`$ between polynomials are given. Write one equation that has a solution if and only if both have a common solution, and one that has a solution if and only if at least one of them has a solution. (b) *Find the mistake.* "By Theorem 15.9, nobody can find out whether $`x^2 + y^2 = 1000003`$ has a solution in whole numbers."

<details><summary>Answers</summary>

1. (a) Count the pairs of an *a* and a *b* in which the *a* comes first. A step exchanges two neighbors *a* and *b*, so exactly this one pair changes, and the number falls by 1. In *aaabbb*, it is 3 × 3 = 9, and in *bbbaaa*, it is 0. (b) If and only if *x* and *y* have the same length and the same number *n* of letters *a*, and for each *k* from 1 to *n*, the *k*-th *a* of *y* is not farther to the left than the *k*-th *a* of *x*. *Necessary:* each step moves one *a* by one place to the right, and no *a* overtakes another one. *Sufficient:* if *x* ≠ *y*, take the largest *k* for which the *k*-th *a* of *y* is farther to the right than that of *x*. All later letters *a* are already in the right place. So the place directly behind the *k*-th *a* of *x* is not taken by the next *a*, because that one stands behind the *k*-th *a* of *y*. So there is a *b*, and we can move the *k*-th *a* by one place. The condition still holds, and the sum of all distances falls by 1. So we arrive at *y* after finitely many steps.
2. (a) Number the tiles 1, 2, 3. The row 1, 3, 1, 2 is a solution. The top is *b*, *a*, *b*, *bab*, and the bottom is *ba*, *b*, *ba*, *b*. Both give *babbab*. (b) No solution: each top is longer than its bottom. So in each row, the top is longer than the bottom. (c) No solution. In the second tile, the words differ at the second letter, and in the third tile, they differ at the third letter. So the row must begin with the first tile. Then the top has one letter more, a *b*. The next bottom must begin with *b*, so it is the first tile again. But then the top goes on with *bbab* and the bottom with *ba*, and they differ at the second letter.
3. If there is no solution, we try every *m* and never stop. At no time do we notice that there is none. The method recognizes the lists with a solution, but it does not decide.
4. Now only the lengths are important. For each tile, let *d* be the length of the top minus the length of the bottom. If some tile has *d* = 0, it is a solution alone. If all *d* are positive, or all are negative, there is no solution. Otherwise, there is a tile with *d* = *p* > 0 and one with *d* = −*q* < 0. Take the first one *q* times and the second one *p* times. Then the difference is *qp* − *pq* = 0, and this is a solution.
5. We reduce the general problem to this one. Let the letters on the tiles be number 1, 2, ..., *n*. Replace letter number *i* by the word $`ab^i`$, that is, one *a* and then *i* letters *b*. From a word that is built in this way, one can read the old letters again: each one begins at an *a*, and the number of *b* tells which one it is. So two words are equal if and only if their translations are equal. So the new tiles have a solution if and only if the old ones do.
6. The set of lists *with* a solution is recognizable: try all rows, short ones first. If the set of lists without a solution were recognizable, too, the problem would be decidable, by Theorem 13.5. (Words that are not lists of tiles can be recognized easily, so they are no problem.) This contradicts Theorem 15.5.
7. A *grammar* is ambiguous, but perhaps the language has a better one. For example, for the single tile *a*/*a*, the language consists of all words $`a^nd_1^n`$ with *n* ≥ 1. The grammar *S* → $`aSd_1`$ | $`ad_1`$ produces it, and it is not ambiguous.
8. The words on a way from *x* to *y* never become shorter. So all of them have at most as many letters as *y*. Over the letters of *x*, *y*, and the rules, there are only finitely many such words. So one can calculate all words of this kind that can be reached from *x*: begin with *x*, and add new words as long as there are any. Then look whether *y* is among them.
9. We reduce HALT to this question. For a pair *c*#*w*, step 1 of Theorem 14.3 gives a machine $`M_d`$. It accepts every word over {1, 2} if $`M_c`$ stops on *w*, and no word otherwise. The proof of Theorem 15.4 tells us how to write a general grammar for the language of $`M_d`$, with Σ = {1, 2}, and a Turing machine can do this. The grammar produces a word if and only if *c*#*w* is in HALT. (Send words that are not pairs to a grammar without rules.)
10. Suppose that the set covers a floor of *n* × *n* squares for each *n*. Then it does so for each odd *n* = 2*m* + 1. Look at the square in the middle. There are finitely many kinds, so one kind $`k_0`$ is in the middle for infinitely many *m*. Among these infinitely many floors, look at the 3 × 3 squares in the middle. Again there are finitely many possibilities, so one of them, $`k_1`$, appears for infinitely many *m*. It has $`k_0`$ in the middle. Among these floors, look at the 5 × 5 squares in the middle, and so on. Each $`k_{i+1}`$ contains $`k_i`$ in its middle. All of them together cover the whole plane, and neighbors fit everywhere. This is a contradiction. So the "no" cases are recognizable: try *n* = 1, 2, 3, ..., and say "no" when no way to fill the floor is left. So the "yes" cases are not recognizable, by Theorems 15.8 and 13.5.
11. (a) Put copies of the block next to each other and above each other. The sides fit, because the colors are the same. (b) Suppose that each set that covers the plane has a repeating block. Then this method decides the question of Theorem 15.8: for *n* = 1, 2, 3, ..., check whether some rectangle with at most *n* rows and columns is a repeating block, and whether the floor with *n* × *n* squares cannot be filled. In the first case, say yes, by (a). In the second case, say no. If the set covers the plane, the first case comes at some time, by the assumption. If it does not, the second case comes, by question 10. So the method always stops, and this contradicts Theorem 15.8.
12. (a) $`p^2 + q^2 = 0`$, because a sum of squares of whole numbers is 0 only if both are 0. And $`p \times q = 0`$. (In the second one, if a solution makes *p* zero, the variables that appear only in *q* can have any value.) (b) The theorem says that no single method works for *all* equations. For this one, a search is enough: *x* and *y* cannot be larger than 1,001. It is even easier: a square leaves the remainder 0 or 1 after division by 4, so a sum of two squares leaves 0, 1, or 2. But 1,000,003 leaves 3. So there is no solution.

If you missed question 1 or 8, reread Section 15.1; for 9, 15.2; for 2 to 6, 15.3; for 7, 15.4; for 10 and 11, 15.5; and for 12, 15.6.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| system of rules, rewriting system | 改寫系統 | Wang tile | 王氏磚 |
| general (unrestricted) grammar | 無限制文法 | cover the plane, tiling | 鋪滿平面，鋪磚 |
| Chomsky hierarchy | 喬姆斯基階層 | polynomial | 多項式 |
| Post's correspondence problem | 波斯特對應問題 | Hilbert's tenth problem | 希爾伯特第十問題 |
| ambiguous | 有歧義的 | parser generator | 剖析器產生器 |

## References

1. Noam Chomsky, "On Certain Formal Properties of Grammars", *Information and Control* 2(2), 1959, pp. 137–167. [doi:10.1016/S0019-9958(59)90362-6](https://doi.org/10.1016/S0019-9958%2859%2990362-6).
2. Emil L. Post, "A Variant of a Recursively Unsolvable Problem", *Bulletin of the American Mathematical Society* 52(4), 1946, pp. 264–268. [doi:10.1090/S0002-9904-1946-08555-9](https://doi.org/10.1090/S0002-9904-1946-08555-9).
3. John E. Hopcroft, Rajeev Motwani, and Jeffrey D. Ullman, *Introduction to Automata Theory, Languages, and Computation*, 3rd edition, Pearson, 2006, Chapter 9.
4. Andrzej Ehrenfeucht, Juhani Karhumäki, and Grzegorz Rozenberg, "The (Generalized) Post Correspondence Problem with Lists Consisting of Two Words Is Decidable", *Theoretical Computer Science* 21(2), 1982, pp. 119–144. [doi:10.1016/0304-3975(89)90080-7](https://doi.org/10.1016/0304-3975%2889%2990080-7).
5. Turlough Neary, "Undecidability in Binary Tag Systems and the Post Correspondence Problem for Five Pairs of Words", *STACS* 2015, pp. 649–661. [doi:10.4230/LIPIcs.STACS.2015.649](https://doi.org/10.4230/LIPIcs.STACS.2015.649).
6. Chinawat Isradisaikul and Andrew C. Myers, "Finding Counterexamples from Parsing Conflicts", *PLDI* 2015, pp. 555–564. [doi:10.1145/2737924.2737961](https://doi.org/10.1145/2737924.2737961).
7. Free Software Foundation, [`src/counterexample.c`](https://gnu.googlesource.com/bison/+/refs/heads/maint/src/counterexample.c), source code of GNU Bison. Opened in December 2026.
8. Hao Wang, "Proving Theorems by Pattern Recognition II", *Bell System Technical Journal* 40(1), 1961, pp. 1–41. [doi:10.1002/j.1538-7305.1961.tb03975.x](https://doi.org/10.1002/j.1538-7305.1961.tb03975.x).
9. Robert Berger, *The Undecidability of the Domino Problem*, Memoirs of the American Mathematical Society 66, 1966. [doi:10.1090/memo/0066](https://doi.org/10.1090/memo/0066).
10. Raphael M. Robinson, "Undecidability and Nonperiodicity for Tilings of the Plane", *Inventiones Mathematicae* 12(3), 1971, pp. 177–209. [doi:10.1007/BF01418780](https://doi.org/10.1007/BF01418780).
11. Emmanuel Jeandel and Michaël Rao, "An Aperiodic Set of 11 Wang Tiles", *Advances in Combinatorics*, 2021. [doi:10.19086/aic.18614](https://doi.org/10.19086/aic.18614).
12. David Smith, Joseph Samuel Myers, Craig S. Kaplan, and Chaim Goodman-Strauss, "An Aperiodic Monotile", *Combinatorial Theory* 4(1), 2024. [doi:10.5070/C64163843](https://doi.org/10.5070/C64163843).
13. Andrew R. Booker and Andrew V. Sutherland, "On a Question of Mordell", *Proceedings of the National Academy of Sciences* 118(11), 2021. [doi:10.1073/pnas.2022377118](https://doi.org/10.1073/pnas.2022377118).
14. Martin Davis, "Hilbert's Tenth Problem Is Unsolvable", *The American Mathematical Monthly* 80(3), 1973, pp. 233–269. [doi:10.1080/00029890.1973.11993265](https://doi.org/10.1080/00029890.1973.11993265).
15. Microsoft, ["Arithmetic"](https://microsoft.github.io/z3guide/docs/theories/Arithmetic/), Online Z3 Guide. Opened in December 2026.
16. Emil L. Post, "Recursive Unsolvability of a Problem of Thue", *The Journal of Symbolic Logic* 12(1), 1947, pp. 1–11. [doi:10.2307/2267170](https://doi.org/10.2307/2267170).
17. David G. Cantor, "On the Ambiguity Problem of Backus Systems", *Journal of the ACM* 9(4), 1962, pp. 477–479. [doi:10.1145/321138.321145](https://doi.org/10.1145/321138.321145).
18. Free Software Foundation, ["Options Controlling C++ Dialect"](https://gcc.gnu.org/onlinedocs/gcc/C_002b_002b-Dialect-Options.html), GCC manual. Opened in December 2026.
19. Michael F. Cohen, Jonathan Shade, Stefan Hiller, and Oliver Deussen, "Wang Tiles for Image and Texture Generation", *ACM Transactions on Graphics* 22(3), 2003, pp. 287–294. [doi:10.1145/882262.882265](https://doi.org/10.1145/882262.882265).
20. Michael Sipser, *Introduction to the Theory of Computation*, 3rd edition, Cengage, 2013, Chapter 5.
21. Dexter C. Kozen, *Automata and Computability*, Springer, 1997, Lectures 35 to 38.
22. Vesa Halava and Ville Salo, "The Post Correspondence Problem with Four Pairs", preprint, December 2026. [arXiv:2612.09469](https://arxiv.org/abs/2612.09469).
23. James F. Power, "Thue's 1914 Paper: A Translation", 2013. [arXiv:1308.5858](https://arxiv.org/abs/1308.5858).
