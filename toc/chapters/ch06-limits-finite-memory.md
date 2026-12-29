# Chapter 6. What finite memory cannot do

You have a program that must check whether every opening parenthesis has its closing one. Can it be done with a finite automaton? You try with 10 states, then with 100. Each time you find a word that is nested too deeply. But perhaps you were just not clever enough. How can one be sure that *no* automaton works, not even one with a billion states?

In Chapter 1, we proved that no program at all can solve certain problems. Now we do the same for a weaker kind of machine, and the method is simpler. It will come back in many forms: find out what the machine must remember, and show that it is too much.

The same idea has a pleasant other side. If you know exactly what must be remembered, you also know the *smallest* possible automaton, and a program can find it. With it, a program can compare any two automata, and find the shortest word on which they differ.

By the end of the chapter you should be able to:

- prove that a language is not regular, in two different ways;
- find a mistake in a wrong proof of this kind;
- find the smallest automaton for a regular language, by hand and by program;
- decide by program whether two automata recognize the same language;
- use closure properties to get new regular languages, and new languages that are not regular.

You need Chapters 4 and 5, and the pigeonhole principle from Chapter 3.

## 6.1 Words with different futures

Suppose a machine has read the beginning *x* of a word. What does it need to know about *x*? Only this: which endings are now good, and which are bad.

<div class="thm" id="thm-6-1" data-status="definition" data-uses="">

**Definition 6.1 (future, separate).** Let *L* be a language over Σ, and let *x* be a word over Σ. The **future** of *x* is the set of all words *z* with *xz* ∈ *L*. We write it $`x^{-1}L`$. Two words *x* and *y* have different futures if there is a word *z* such that exactly one of *xz* and *yz* is in *L*. We say that *z* **separates** *x* and *y*.

</div>

The notation $`x^{-1}L`$ should remind you of a division: remove *x* from the front. The word *z* may be empty. So a word in *L* and a word that is not in *L* always have different futures.

*Example.* Let *L* be the language of all words over {*a*, *b*} that end with *ab*. The word *a* has the future "*b*, and all words that end with *ab*". The word *aa* has exactly the same future. For the question whether the whole word is in *L*, it makes no difference with which of the two one has begun.

<figure>
<img src="../figures/fig06-1.svg" width="680" alt="Two tables. Rows are beginnings, columns are endings. Left, for the words that end with ab, only three kinds of rows appear. Right, for equally many zeros and ones in this order, the filled cells form a diagonal and all rows are different.">
<figcaption><b>Figure 6.1</b> Futures as rows of a table. A cell is filled if the beginning on the left, followed by the ending at the top, is in the language. Left, finitely many kinds of rows. Right, infinitely many.</figcaption>
</figure>

<div class="thm" id="thm-6-2" data-status="proved" data-uses="4.2 4.3 6.1 3.10">

**Theorem 6.2 (different futures need different states).** Let *L* be a language, and let *S* be a set of words of which any two have different futures. (a) Every DFA for *L* has at least as many states as *S* has words. (b) If *S* is infinite, then *L* is not regular.

</div>
<div class="proof">

*Idea.* Two words in the same state are treated the same from then on.

1. Let *M* be a DFA for *L*. Suppose two different words *x* and *y* of *S* lead to the same state.
2. Some *z* separates *x* and *y*. By Lemma 4.3, *xz* and *yz* lead to the same state, too. So *M* accepts both or neither.
3. But exactly one of them is in *L*. This contradicts that *M* recognizes *L*. So different words of *S* lead to different states, and (a) follows.
4. If *S* is infinite, *M* would need infinitely many states, or more precisely: for every *k*, *S* contains *k* + 1 words, so *M* does not have *k* states. This holds for every DFA, so there is none for *L*.

</div>

In Figure 6.1, any two different rows need different states. To use the theorem, you do not have to know the futures completely. For each pair, one separating word is enough.

<div class="thm" id="thm-6-3" data-status="proved" data-uses="6.2">

**Theorem 6.3 (four languages that are not regular).** The following languages are not regular:

- (a) all words $`0^n1^n`$ with *n* ≥ 0, that is, *n* zeros followed by *n* ones;
- (b) all correctly nested words over { (, ) };
- (c) all palindromes over {*a*, *b*}, the words that read the same backward;
- (d) all words *ww* with *w* ∈ {*a*, *b*}\*, that is, some word written twice.

</div>
<div class="proof">

*Idea.* For each language, give infinitely many beginnings, and for each two of them an ending that is right for only one.

1. (a) Take the words $`0^i`$ for *i* = 0, 1, 2, ... For *i* ≠ *j*, the ending $`1^i`$ separates them: $`0^i1^i`$ is in the language, and $`0^j1^i`$ is not.
2. (b) Take the words of *i* opening parentheses. For *i* ≠ *j*, the ending of *i* closing parentheses separates them: after *j* opening ones, the numbers are not equal.
3. (c) Take the words $`a^ib`$. For *i* ≠ *j*, the ending $`a^i`$ separates them: $`a^iba^i`$ is a palindrome. $`a^jba^i`$ contains only one *b*, and it is not in the middle. So it is not a palindrome.
4. (d) Take the words $`a^ib`$ again. For *i* ≠ *j*, the ending $`a^ib`$ separates them. $`a^iba^ib`$ is in the language. Suppose $`a^jba^ib`$ = *ww*. It contains two *b*s, so each half *w* contains one. The whole word ends with *b*, so *w* ends with *b*. Then the first *b* stands at the end of the first half. So the halves are $`a^jb`$ and $`a^ib`$, and *i* = *j*, a contradiction.
5. In each case, Theorem 6.2(b) shows that the language is not regular.

</div>

Compare this with your ten attempts at the beginning. The proof does not look at any automaton. It looks only at the *language*, and it counts how many different things have to be remembered.

Part (b) says something about daily work. HTML has elements that may stand inside each other, without a limit on the depth. They behave like parentheses. So no regular expression in the sense of Chapter 5 can check whether all of them are closed correctly. Programs that read HTML, JSON, or C need more than finite memory. They get it in Part III of this book.

### Check yourself

1. *L* is the language of all words that end with *ab*. Which of these have the same future: *b*, *ba*, *ab*, *bbab*, and the empty word?
2. For $`0^n1^n`$: which word separates 001 and 0001? And what is the future of 10?
3. Use Theorem 6.2 to show that every DFA for the words over {*a*, *b*} with exactly 5 letters has at least 7 states.

<details><summary>Answers</summary>

1. *b* and the empty word have the same future. So do *ab* and *bbab*. *ba* has a third one.
2. The word 1 separates them: 0011 is in the language, and 00011 is not. The future of 10 is the empty set.
3. Take *S* = {$`a^0, a^1, \ldots, a^6`$}. For *i* < *j* ≤ 6, the ending $`a^{5-i}`$ separates $`a^i`$ and $`a^j`$ if *i* ≤ 5: then $`a^5`$ is in the language, and the longer word is not. And *i* ≤ 5 always holds, because *i* < *j*.

</details>

## 6.2 The pumping lemma

There is a second method, which many textbooks teach. It works without futures. It also shows something interesting about regular languages: every long word in them contains a loop.

<figure>
<img src="../figures/fig06-2.svg" width="680" alt="A walk through an automaton. The part x leads from the start to a state q. The part y leads from q back to q. The part z leads from q to an accepting state.">
<figcaption><b>Figure 6.2</b> An automaton with <i>p</i> states reads a word with at least <i>p</i> symbols. Then some state appears twice.</figcaption>
</figure>

<div class="thm" id="thm-6-4" data-status="proved" data-uses="4.2 4.3 3.10">

**Theorem 6.4 (pumping lemma for regular languages).** Let *L* be a regular language. Then there is a number *p* ≥ 1 such that every word *w* ∈ *L* with |*w*| ≥ *p* can be written as *w* = *xyz* with

- |*xy*| ≤ *p*,
- |*y*| ≥ 1, and
- $`xy^iz`$ ∈ *L* for every *i* ≥ 0.

</div>
<div class="proof">

*Idea.* While the automaton reads the first *p* symbols, it must visit some state twice.

1. Let *M* be a DFA for *L*, and let *p* be the number of its states. Let *w* ∈ *L* have at least *p* symbols.
2. While *M* reads the first *p* symbols, it is in *p* + 1 states, one after the other, counted with the start state. There are only *p* different states. By the pigeonhole principle, two of these are the same state *q*.
3. Let *x* be the part of *w* that is read before the first of the two visits, *y* the part between them, and *z* the rest. Then |*xy*| ≤ *p*, because both visits are within the first *p* symbols. And |*y*| ≥ 1, because they are different moments.
4. So *x* leads from the start to *q*, and *y* leads from *q* to *q*. By Lemma 4.3, $`xy^i`$ leads to *q* for every *i* ≥ 0. And *z* leads from *q* to an accepting state, because *M* accepts *xyz*. So *M* accepts $`xy^iz`$.

</div>

To prove that a language is *not* regular, we suppose that it is, and find a contradiction. The lemma has many quantifiers. The best way to get them right is to see them as a game, as in Chapter 2. (Dexter Kozen's textbook teaches the lemma in this way, too [7].)

**Table 6.1** The pumping game. You want to prove that *L* is not regular.

| turn | who | does what |
|---|---|---|
| 1 | the opponent | chooses *p* |
| 2 | you | choose a word *w* ∈ *L* with \|*w*\| ≥ *p* |
| 3 | the opponent | cuts it into *xyz* with \|*xy*\| ≤ *p* and \|*y*\| ≥ 1 |
| 4 | you | choose *i*, and win if $`xy^iz`$ ∉ *L* |

You must win against *every* *p* and *every* cut. You may choose only *w* and *i*.

*Example.* The language of all words $`0^i1^j`$ with *i* ≤ 2*j* is not regular. Suppose that it is, and let *p* be the number of the lemma. Choose *w* = $`0^{2p}1^p`$. It is in the language and is long enough. Now let *w* = *xyz* be any cut that the lemma allows. Because |*xy*| ≤ *p*, the part *y* consists only of zeros, let us say *k* of them, with *k* ≥ 1. Choose *i* = 2: the word *xyyz* is $`0^{2p+k}1^p`$. It has more than twice as many zeros as ones. So it is not in the language, and this contradicts the lemma.

The usual trick is visible here. The rule |*xy*| ≤ *p* keeps the opponent in the first *p* symbols. So put something simple there.

**A warning.** The lemma says: *if* regular, *then* it can be pumped. It does not say the converse. There are languages that can be pumped and are still not regular. Quiz question 7 shows one. Theorem 6.2 has no such gap, as we will see in the next section.

### Check yourself

1. Somebody plays the game for $`0^n1^n`$ and chooses *w* = 000111. What is wrong?
2. Which *p* works for the language {0, 01, 110}, and why is there no contradiction?
3. Play the game for the palindromes. Which *w* do you choose?

<details><summary>Answers</summary>

1. *w* must depend on *p*. If the opponent chose *p* = 100, this word is too short. Choose $`0^p1^p`$.
2. For example, *p* = 4. There is no word with 4 or more symbols in the language. So the statement about all such words is vacuously true.
3. $`a^pba^p`$. Then *y* consists only of letters *a* from the first block. With *i* = 2, the first block is longer than the second, and the word is not a palindrome.

</details>

## 6.3 The smallest automaton

Theorem 6.2 says that a DFA needs at least as many states as there are different futures. Is this number also *enough*? Yes. The futures themselves are the states of an automaton.

<div class="thm" id="thm-6-5" data-status="proved" data-uses="4.2 6.1 6.2">

**Theorem 6.5 (Myhill-Nerode).** Let *L* be a language over Σ, and look at the futures of *all* words over Σ, not only of those in *L*. *L* is regular if and only if there are only finitely many different futures. In this case, the smallest DFA for *L* with the alphabet Σ has exactly as many states as there are different futures.

</div>
<div class="proof">

*Idea.* Remember the future, and nothing else.

1. Choose one word for each different future. If there are infinitely many, *L* is not regular by Theorem 6.2(b). If there are *k*, every DFA for *L* has at least *k* states by Theorem 6.2(a). It remains to build a DFA with *k* states.
2. Its states are the *k* different sets $`x^{-1}L`$. The start state is $`\varepsilon^{-1}L`$, which is *L* itself. A state is accepting if it contains the empty word.
3. On the symbol *a*, go from $`x^{-1}L`$ to $`(xa)^{-1}L`$. This must not depend on which word *x* we took for the state. It does not: *z* is in $`(xa)^{-1}L`$ exactly if *xaz* ∈ *L*, that is, if *az* is in $`x^{-1}L`$. So the next state depends only on the set $`x^{-1}L`$ and on *a*.
4. By induction on the length of *w*, after reading *w* the DFA is in the state $`w^{-1}L`$. For the empty word this is step 2, and step 3 carries it from *w* to *wa*.
5. So it accepts *w* if and only if the empty word is in $`w^{-1}L`$, that is, if and only if *w* ∈ *L*.

</div>

So the left table in Figure 6.1 *is* an automaton: three kinds of rows, three states.

There cannot even be a second automaton of this size.

<div class="thm" id="thm-6-6" data-status="proved" data-uses="4.3 6.5">

**Theorem 6.6 (there is only one).** Any two smallest DFAs for the same regular language and with the same alphabet are equal, except for the names of their states.

</div>
<div class="proof">

*Idea.* Give each state the name of its future.

1. Let *M* be a smallest DFA for *L*. By Theorem 6.5 it has *k* states, where *k* is the number of different futures.
2. Every state of *M* is reached by some word. Otherwise we could remove all states that no word reaches, because no arrow leads to them from the others, and *M* would not be a smallest one.
3. If two words *x* and *y* lead to the same state, they have the same future, by Lemma 4.3. So we can give each state *q* a name: the future of the words that lead to it.
4. Every future appears as a name, because every word leads to some state. There are *k* states and *k* futures. So no name appears twice.
5. With these names, the start state is *L*. The arrow with *a* leads from $`x^{-1}L`$ to $`(xa)^{-1}L`$. A state is accepting exactly if its words are in *L*, that is, if its name contains the empty word. So *M* is the automaton of Theorem 6.5, and this holds for every smallest DFA.

</div>

### Finding it

If you have a DFA for *L*, you do not need to look at infinite sets. Two states *p* and *q* have **different futures** if there is a word *z* that leads from exactly one of them to an accepting state. Again we say that *z* separates them. States with the same future can be merged into one. To find them, start with a rough division, and make it finer.

- Remove all states that no word reaches.
- Put the accepting states into one block, and all others into another one.
- In each round, two states of a block stay together if, for each symbol, their next states were in the same block at the beginning of the round. Otherwise, separate them.
- Stop when a round changes nothing. Merge each block into one state.

<figure>
<img src="../figures/fig06-3.svg" width="680" alt="Above, the five-state automaton for the words that end with aba. States 1 and 3 have the same future. In the middle, the blocks at first and after two rounds. Below, the smallest automaton with four states.">
<figcaption><b>Figure 6.3</b> The automaton that the subset construction gives for the words that end with <i>aba</i>. In round 1, state 4 is separated, because <i>a</i> leads it to 5. In round 2, state 2 is separated, because <i>b</i> leads it to 4. Round 3 changes nothing: states 1 and 3 stay together forever.</figcaption>
</figure>

<div class="thm" id="thm-6-7" data-status="proved" data-uses="3.1 6.2 6.5">

**Theorem 6.7 (minimization).** Let *M* be a DFA with *n* states. (a) The procedure ends after at most *n* rounds, and its result is the smallest DFA for the language of *M*. (b) If *n* ≥ 2 and two states of *M* have different futures, then a word with at most *n* − 2 symbols separates them.

</div>
<div class="proof">

*Idea.* After *r* rounds, the blocks know everything about endings of length up to *r*.

1. *Claim:* after *r* rounds, two states are in different blocks if and only if a word with at most *r* symbols separates them. We use induction on *r*.
2. *Base.* For *r* = 0, the only such word is the empty word. It separates two states exactly if one is accepting and the other is not. These are the first two blocks.
3. *Step.* A word *az* with at most *r* + 1 symbols separates *p* and *q* exactly if *z*, with at most *r* symbols, separates δ(*p*, *a*) and δ(*q*, *a*). By the hypothesis, such a *z* exists exactly if these two states are in different blocks after *r* rounds. So in round *r* + 1, exactly those states are separated that have to be. States that were in different blocks before remain so.
4. If a round changes nothing, all later rounds would do the same as this one, and nothing would ever change. So by the claim, two states in the same block are separated by no word at all.
5. A round that changes something increases the number of blocks by at least 1. There are never more than *n* blocks. If there is only one block at the beginning, no two states are separated, and the first round changes nothing. Otherwise, we begin with 2 blocks, so at most *n* − 2 rounds change something. With the last round, which changes nothing, these are at most *n* rounds. (For *n* = 1, there is one round.)
6. This shows (b): if two states are separated at all, they are in different blocks after at most *n* − 2 rounds. By the claim, a word with at most *n* − 2 symbols separates them. (Here we did not use that all states can be reached.)
7. For (a), merge each block. The arrows are well defined, because in the last round, states of one block have next states in one block. The start state is the block of the old start state. After each word, the new automaton is in the block of the state of *M*. A block contains only accepting states or only others. So the language is the same.
8. In the new automaton, each state is reached by some word. Any two states have different futures: two different blocks contain states *p* and *q* that some *z* separates, and step 7 works in the same way from *p* and *q* as from the start state, so *z* separates the blocks, too. Choose one word for each state. Any two of these words have different futures. By Theorem 6.2(a), no DFA for the language has fewer states.

</div>

The simple procedure needs at most *n* rounds, and each round looks at all *n* states. For large automata, John Hopcroft found in 1971 a method that needs only *O*(*n* log *n*) steps for a fixed alphabet [1].

### Check yourself

1. *L* is the language of all words over {*a*, *b*} without *aa*. List all futures. How many states does the smallest DFA have?
2. An automaton has 8 states, and after round 1 of the procedure there are still 2 blocks. What do you know?
3. Why does the procedure not work directly for nondeterministic automata?

<details><summary>Answers</summary>

1. Three: the future of ε (all words without *aa*), the future of *a* (those that in addition do not begin with *a*), and the future of *aa* (nothing). So 3 states.
2. The round changed nothing, so the procedure ends. The smallest DFA has 2 states. (We assume that the states that no word reaches were removed before.)
3. "Their next states" are sets there, and the futures of two states can overlap in complicated ways. For NFAs, there can even be several different smallest ones.

</details>

## 6.4 Questions that a program can answer

In Chapter 1, we saw that no program can decide for all C programs whether they ever stop, or whether two programs do the same. For DFAs, such questions can be decided, and quickly. This is the reward for the small memory.

<div class="thm" id="thm-6-8" data-status="proved" data-uses="3.9 6.4 6.7">

**Theorem 6.8 (questions about automata).** Let *M* be a DFA with *n* states and *N* a DFA with *m* states, over the same alphabet.

- (a) *M* accepts some word if and only if it accepts one with at most *n* − 1 symbols.
- (b) *M* accepts infinitely many words if and only if it accepts one whose length is between *n* and 2*n* − 1.
- (c) *L*(*M*) ≠ *L*(*N*) if and only if there is a word with at most *n* + *m* − 2 symbols that exactly one of them accepts.

So a program can decide whether *L*(*M*) is empty, whether it is infinite, and whether *L*(*M*) = *L*(*N*).

</div>
<div class="proof">

*Idea.* In each case, if there is an example, there is a short one. So it is enough to try finitely many words.

1. (a) If *M* accepts a word, there is a walk from the start state to an accepting state. By Lemma 3.9 there is a path, and it has at most *n* − 1 arrows.
2. (b) If *M* accepts a word *w* with |*w*| ≥ *n*, the proof of the pumping lemma with *p* = *n* gives infinitely many accepted words $`xy^iz`$.
3. Conversely, let *L*(*M*) be infinite. There are only finitely many words with fewer than *n* symbols. So *M* accepts a word with at least *n* symbols. Let *w* be a shortest one of these.
4. Suppose |*w*| ≥ 2*n*. Cut *w* = *xyz* as in the pumping lemma. Then *xz* is accepted, too. It is shorter than *w*, but because of |*y*| ≤ *n*, it still has at least *n* symbols. This contradicts the choice of *w*. So |*w*| ≤ 2*n* − 1.
5. (c) Put both automata side by side, as one automaton with *n* + *m* states. *L*(*M*) ≠ *L*(*N*) means that the two old start states have different futures. By Theorem 6.7(b), a word with at most *n* + *m* − 2 symbols separates them. Conversely, a word that exactly one of them accepts is in exactly one of the two languages.

</div>

To try *all* these words would be terribly slow, of course. For (a), search the graph from the start state, level by level. For (c), search the graph of the *pairs*, as in the product construction. The first pair in which exactly one state is accepting gives a shortest difference.

<figure>
<img src="../figures/fig06-4.svg" width="680" alt="A search through pairs of states for the automata divisible by 3 and divisible by 9. It begins with the pair 0, 0. After 1 comes the pair 1, 1. After 10 and 11 come 2, 2 and 0, 3. In the pair 0, 3 only the first automaton accepts, so 11 is a shortest difference.">
<figcaption><b>Figure 6.4</b> The search for a shortest word that exactly one of the automata "divisible by 3" and "divisible by 9" accepts. It is the word 11, the binary number three.</figcaption>
</figure>

This is more than a yes or no. If two automata are different, you get a **counterexample**, the shortest one that exists. If they are equal, the finished search is a proof: all reachable pairs have been checked. So a student's automaton can be graded completely by program, for all infinitely many words. The test of Lab 4 tried only the words up to length 15. By Theorem 6.8(c), that was a proof, too, if both automata have at most 8 states!

For regular expressions, the same questions can be decided: turn them into automata. But the subset construction may cost $`2^n`$ states on the way. Chapter 25 shows that this is not just clumsy. The question whether two *expressions* have the same language is much harder than for DFAs.

### Check yourself

1. Two DFAs have 5 and 7 states, and they agree on all words with up to 10 symbols. What follows?
2. How can you decide whether *L*(*M*) is contained in *L*(*N*)?

<details><summary>Answers</summary>

1. They recognize the same language, because 5 + 7 − 2 = 10.
2. *L*(*M*) ⊆ *L*(*N*) means that *L*(*M*) ∖ *L*(*N*) is empty. Build the product for this difference, and use (a). Or search the pairs for one in which *M* accepts and *N* does not.

</details>

## 6.5 New languages from old ones

We already know that the regular languages are closed under complement, "and", "or", concatenation, and star. Here are three more operations. They are useful for a second reason: they turn one language that is not regular into many.

<div class="thm" id="thm-6-9" data-status="definition" data-uses="">

**Definition 6.9 (homomorphism, quotient).** Let Σ and Γ be alphabets. A **homomorphism** is a function *h* that gives a word *h*(*a*) over Γ for each symbol *a* of Σ. For a whole word, replace every symbol: *h*($`a_1 \ldots a_k`$) = *h*($`a_1`$)...*h*($`a_k`$).

- For a language *L* over Σ, *h*(*L*) is the set of all words *h*(*w*) with *w* ∈ *L*.
- For a language *L* over Γ, $`h^{-1}(L)`$ is the set of all words *w* over Σ with *h*(*w*) ∈ *L*.
- For languages *L* and *K* over Σ, the **quotient** *L*/*K* is the set of all words *x* such that *xy* ∈ *L* for at least one *y* ∈ *K*.

</div>

For example, let *h*(*a*) = 01 and *h*(*b*) = ε. Then *h*(*aba*) = 0101. And if *K* is {`.c`, `.h`} and *L* is a set of file names, *L*/*K* contains these names without the endings, for those that have such an ending.

<div class="thm" id="thm-6-10" data-status="proved" data-uses="4.2 4.3 5.9 6.9">

**Theorem 6.10 (more closure properties).** Let *h* be a homomorphism from Σ to Γ. (a) If *L* over Σ is regular, then *h*(*L*) is regular. (b) If *L* over Γ is regular, then $`h^{-1}(L)`$ is regular. (c) If *L* over Σ is regular, then *L*/*K* is regular for *every* language *K* over Σ, regular or not.

</div>
<div class="proof">

*Idea.* For each operation, change a DFA for *L* a little.

1. (a) Take a DFA for *L*. Replace every arrow from *p* to *q* with the symbol *a* by a chain of arrows from *p* to *q* that reads *h*(*a*), with new states inside. If *h*(*a*) is empty, draw one empty move. The new states have no other arrows. So a walk from the start state to an accepting state consists of complete chains, and it reads *h*(*w*) for a word *w* that the DFA accepts; and every such *h*(*w*) is read. This is an NFA for *h*(*L*).
2. (b) Take a DFA for *L* with the transition function δ. The new DFA has the same states, the same start state, and the same accepting states. On the symbol *a* of Σ, it goes from *q* to δ\*(*q*, *h*(*a*)). By induction and Lemma 4.3, after *w* it is in the state in which the old DFA is after *h*(*w*). So it accepts *w* if and only if *h*(*w*) ∈ *L*.
3. (c) Take a DFA for *L*. Keep everything except the accepting states. A state *q* is now accepting if at least one word *y* ∈ *K* leads from *q* to an old accepting state. After reading *x*, the DFA is in some state *q*. It accepts if and only if some *y* ∈ *K* leads on to an old accepting state, that is, if and only if *xy* ∈ *L* for some *y* ∈ *K*.

</div>

Part (c) is strange if you look closely. It holds for every *K*, even for an undecidable one. The new set of accepting states *exists*, because it is one of only finitely many possible sets. But the proof does not say how to find it. We will meet such proofs again.

Now the second use. To show that *L* is *not* regular, suppose that it is. Apply operations that keep languages regular, until you get a language from Theorem 6.3.

*Example.* Let *L* be all words over {0, 1} with equally many zeros and ones. If *L* were regular, then the intersection of *L* with 0\*1\* would be regular, too. But this is $`0^n1^n`$. So *L* is not regular.

<figure>
<img src="../figures/fig06-5.svg" width="680" alt="Nested regions. Innermost the finite languages, for example 0, 01, 110. Then the regular languages, for example words that end with aba, divisible by 3, valid UTF-8. Outside, languages that are not regular: 0 to the n 1 to the n, nested parentheses, palindromes, squares, halting programs.">
<figcaption><b>Figure 6.5</b> The map so far. In Part III, we will enter the area outside of the regular languages.</figcaption>
</figure>

### Check yourself

1. Is the language $`a^nb^{2n}`$ (*n* ≥ 0) regular? Use a homomorphism.
2. *L* is a regular language. Is the language of all prefixes of words in *L* regular?
3. *h*(*L*) is regular. Must *L* be regular?

<details><summary>Answers</summary>

1. No. Let *h*(0) = *a* and *h*(1) = *bb*. Then $`h^{-1}`$ of this language is $`0^n1^n`$. By part (b), it would be regular.
2. Yes. It is *L*/*K* with *K* = Σ\*.
3. No. Let *h* send every symbol to ε. Then *h*(*L*) is {ε} for every non-empty *L*.

</details>

## From idea to use

**The idea.** In 1956, Edward Moore asked what one can learn about a machine from outside, by pressing its buttons and watching its answers [2]. He was interested in words that tell two states apart, the separating words of this chapter. The theorem of Section 6.3 is named after John Myhill and Anil Nerode. Nerode published his version in 1958 [3]. The idea of the pumping lemma for regular languages is already in the paper of Michael Rabin and Dana Scott of 1959 [8]. In 1961, Yehoshua Bar-Hillel, Micha Perles, and Eli Shamir published a version for a larger class of languages, which we will meet in Chapter 9 [4].

**Learning a machine from outside.** In 1987, Dana Angluin turned Moore's question into an efficient method [5]. A learner may ask "is this word in the language?" It fills a table like that of Figure 6.1, with beginnings as rows and endings as columns. She adds words until the table is complete in the following sense: one more symbol always leads from a row to a row that is already there, and from equal rows to equal rows. Then the different rows are the states of a guess. Then the learner asks: "is this automaton right?" If not, it gets a counterexample and extends the table.

This is used to find errors in security software. Joeri de Ruiter and Erik Poll let such a learner send messages to programs for TLS, the protocol behind `https`, and looked at the automata that came out. An automaton that is larger than the protocol requires, or has unexpected arrows, is suspicious. In 2015, they reported new security flaws in three of the implementations that they analyzed: GnuTLS, the Java Secure Socket Extension, and OpenSSL [6]. From outside, by sending messages, no one can answer "is this automaton right?" with certainty. So this question is replaced by many tests. So the method finds errors, but it does not prove that there are none.

**The limits in practice.** The pumping lemma is a tool for proofs. We know of no program that uses it directly. But its message is practical. If a pattern must count without a limit, or match nested pairs, do not look for a better regular expression. Use a parser (Chapter 11).

## Summary

- The future of a word *x* is the set of endings that lead to a word of the language. Words with different futures need different states.
- Infinitely many different futures: not regular. Finitely many: regular, and their number is the size of the smallest DFA. This smallest DFA is unique.
- The pumping lemma says that long words of a regular language contain a part that can be repeated. It can only show that a language is *not* regular.
- To minimize a DFA, remove the states that no word reaches, start with accepting and other states, and separate states until nothing changes.
- Emptiness, infiniteness, and equality of DFAs can be decided. If two DFAs with *n* and *m* states differ, they differ on a word with at most *n* + *m* − 2 symbols.
- Regular languages are also closed under homomorphisms, their inverses, and quotients.

This chapter leaves out Hopcroft's fast method in detail and the smallest *nondeterministic* automata, which are much harder to find. It also leaves out stronger pumping lemmas that hold *if and only if* a language is regular. The futures do this job better.

## Lab 6: Compare and shrink

**Goal.** Find shortest words and shortest differences, minimize automata, and watch the number of futures grow. **Time:** about 3 hours. **Files:** [lab-06.zip](https://leorium.com/toc/downloads/lab-06.zip). Unpack it, and open a terminal in its folder.

```bash
sh run.sh
```

**Part 1. Predictions (15 minutes).** Fill in `predict.h`.

**Part 2. A shortest word (30 minutes).** Write `shortest`. Search the states level by level, and remember for each new state from where you came.

**Part 3. A shortest difference (45 minutes).** Write `difference`, the same search with pairs of states. Then `shortest` becomes a special case. Which second automaton do you need?

**Part 4. The smallest automaton (60 minutes).** Write `minimize`. The states of the result must be numbered in a fixed order. By Theorem 6.6, any two automata for the same language must then give *exactly* the same table.

**Part 5. Count futures (30 minutes).** Write `futures`, which counts different rows in a table like Figure 6.1, for all words up to length *n*. Look at the five lines that the test prints. Which of the five languages are regular?

**Questions to answer afterward.** (a) The number of rows for "divisible by 3" stops at 3. Does this experiment prove that the language is regular? (b) How could you use `minimize` in place of `difference` to decide whether two automata recognize the same language? What do you lose? (c) The smallest automaton for "divisible by 240" has 19 states, and that for 255 has 255. Find a rule from more examples. (Quiz question 13 asks for the proof.)

<details><summary>Solution and answers (open after trying)</summary>

```c
int difference(const Dfa *a, const Dfa *b, char *w) {
    enum { N = MAXQ * MAXQ };
    static int list[N], from[N];                /* the pairs in the order of meeting them, and where we came from */
    static char symbol[N], met[N];
    int n = 1, i;
    memset(met, 0, sizeof met);
    list[0] = a->start * MAXQ + b->start; met[list[0]] = 1;
    for (i = 0; i < n; i++) {
        int p = list[i] / MAXQ, q = list[i] % MAXQ;
        if (!a->accept[p] != !b->accept[q]) break;            /* the first difference is a shortest one */
        for (int s = 0; s < 2; s++) {
            int t = a->next[p][s] * MAXQ + b->next[q][s];
            if (!met[t]) { met[t] = 1; from[n] = i; symbol[n] = (char)('0' + s); list[n++] = t; }
        }
    }
    if (i == n) return -1;
    int length = 0;
    for (int k = i; k > 0; k = from[k]) length++;
    w[length] = 0;
    for (int k = i, t = length; k > 0; k = from[k]) w[--t] = symbol[k];
    return length;
}
```

```c
int shortest(const Dfa *m, char *w) {
    static const Dfa nothing = { .states = 1 };               /* the empty language */
    return difference(m, &nothing, w);
}
```

```c
void minimize(const Dfa *m, Dfa *out) {
    int block[MAXQ], next[MAXQ], blocks = 0, before;
    for (int q = 0; q < m->states; q++) block[q] = m->accept[q] != 0;
    do {                                        /* one round: p and q stay together if they and their next states were together */
        before = blocks; blocks = 0;
        for (int q = 0; q < m->states; q++) {
            int p = 0;
            while (p < q && !(block[p] == block[q] && block[m->next[p][0]] == block[m->next[q][0]]
                                                   && block[m->next[p][1]] == block[m->next[q][1]])) p++;
            next[q] = p < q ? next[p] : blocks++;
        }
        memcpy(block, next, sizeof block);
    } while (blocks != before);

    int number[MAXQ], one[MAXQ], n = 1;         /* number the blocks that can be reached. one[i] is a state in block number i. */
    memset(number, -1, sizeof number);
    memset(out, 0, sizeof *out);
    one[0] = m->start; number[block[m->start]] = 0;
    for (int i = 0; i < n; i++) {
        out->accept[i] = m->accept[one[i]] != 0;
        for (int s = 0; s < 2; s++) {
            int q = m->next[one[i]][s];
            if (number[block[q]] < 0) { one[n] = q; number[block[q]] = n++; }
            out->next[i][s] = number[block[q]];
        }
    }
    out->states = n;
}
```

```c
/* Word number k: write k + 1 in binary and remove the first 1. So 0, 1, 2, 3, ... are "", "0", "1", "00", ... */
static void word(int k, char *w) {
    int length = 0;
    for (int v = k + 1; v > 1; v /= 2) length++;
    for (int i = 0; i < length; i++) w[i] = (char)('0' + ((k + 1) >> (length - 1 - i) & 1));
    w[length] = 0;
}
int futures(Language in, int n) {
    static char row[256][256];                  /* row[x][z] says whether xz is in the language */
    int words = (2 << n) - 1, different = 0;
    for (int x = 0; x < words; x++) {
        char w[32];
        word(x, w);
        size_t length = strlen(w);
        for (int z = 0; z < words; z++) { word(z, w + length); row[x][z] = (char)in(w); }
        int y = 0;
        while (y < x && memcmp(row[x], row[y], (size_t)words) != 0) y++;
        different += y == x;                    /* no earlier row is the same */
    }
    return different;
}
```

The predictions are 2, 4, 6, 1, and 5. For "divisible by 6", one needs the remainder modulo 3 and, if it is 0, whether the last digit was a 0.

(Part 5: "divisible by 3", "third symbol from the end", and "nothing" are regular. The two others are not, by Theorem 6.3.)

(a) No. It shows only that words up to length 7 have three different futures up to length 7. Later words could bring new ones. Here, we know from Chapter 4 that 3 states are enough. For "zeros, then equally many ones", the growing numbers *are* a proof that no automaton with fewer than 15 states exists, but not that there is none at all. (b) Minimize both, and compare the tables. You lose the counterexample. (c) For $`2^k \times m`$ with an odd number *m*, the smallest automaton has *k* + *m* states: 240 = 16 × 15 gives 4 + 15 = 19.

</details>

## Quiz 6

Allow 90 minutes, on paper. Questions 6, 7, 9, and 12 are versions of problems in Michael Sipser's textbook [9], and 10 and 11 are well known, too.

1. *L* is the language of all words over {*a*, *b*} with an even number of letters. Describe all futures. What is the smallest DFA?

2. *L* is the language of all words that end with *abb*. For each pair, give a shortest word that separates it, or say that there is none: (a) *a* and *ab*, (b) *b* and the empty word, (c) *ab* and *abb*, (d) *ba* and *aa*.

3. A DFA has the start state 1 and the accepting states 3 and 6. Its arrows (*a* first, then *b*) are: 1: 2, 4; 2: 3, 1; 3: 6, 3; 4: 5, 4; 5: 6, 1; 6: 3, 6. Minimize it. Which language is it?

4. True or false? Give a reason. (a) Every subset of a regular language is regular. (b) If *L* is not regular, then its complement is not regular. (c) If *L* and *L* ∪ *M* are regular, then *M* is regular. (d) If *L* and *M* are not regular, then *L* ∪ *M* is not regular.

5. Find the error. "The language of 0\*1\* is not regular. Suppose it is. Take *w* = $`0^p1^p`$. Let *y* be the 01 in the middle. Then $`xy^2z`$ contains 0101, so it is not in the language. This contradicts the pumping lemma."

6. Prove that the language of all words $`0^i1^j`$ with *i* ≠ *j* is not regular. With the pumping lemma, this is tricky. Find two short proofs, one with futures and one with closure properties.

7. Let *P* be the language over {*a*, *b*, *c*} that contains all words $`c^ma^nb^n`$ with *m* ≥ 1 and *n* ≥ 0, and all words $`a^ib^j`$ with *i*, *j* ≥ 0. Show that *P* satisfies the statement of the pumping lemma with *p* = 1. Show that *P* is not regular.

8. Consider the palindromes over {*a*, *b*}. Prove that *any* two different words have different futures. So a machine can forget nothing at all.

9. Let *L* be regular. Prove that the language of all "first halves" is regular: all words *x* for which there is a word *y* with |*y*| = |*x*| and *xy* ∈ *L*.

10. Prove that every infinite regular language contains an infinite language that is not regular.

11. Let *L* be *any* language over the alphabet {1}, even an undecidable one. Prove that *L*\* is regular.

12. Let *M* be a DFA with *n* states over {*a*, *b*}. (a) Give an algorithm that decides whether *L*(*M*) contains a palindrome. *Hint:* read the word from both ends. (b) Bound the length of a shortest one.

13. Let *N* = $`2^k \times m`$ with *k* ≥ 0 and an odd number *m* ≥ 1. Prove that the smallest DFA for the binary numbers that are divisible by *N* has exactly *k* + *m* states. You may use that for an odd number *m*, *m* divides $`r \times 2^\ell`$ only if it divides *r*.

<details><summary>Answers</summary>

1. A word of even length has the future "all words of even length", and a word of odd length has the future "all words of odd length". These are two futures, so the smallest DFA has two states. It changes the state with each letter, and the start state is accepting.

2. (a) *b*: *abb* is in *L*, and *ab* is not. (b) None. After *b* and after ε, exactly the words that end with *abb* are good. (c) The empty word. (d) None. Both end with *a*.

3. At first {1, 2, 4, 5} and {3, 6}. In round 1, *a* leads 2 and 5 into the block {3, 6}, but 1 and 4 not. So {1, 4}, {2, 5}, {3, 6}. Round 2 changes nothing: *a* leads {1, 4} to {2, 5}, and *b* leads to {4}; {2, 5} go to {3, 6} and to {1}; {3, 6} stay in their block. The result has three states. It is the language of all words that contain *aa*.

4. (a) False. $`0^n1^n`$ is a subset of 0\*1\*. (b) True. If the complement were regular, then so would be its complement, *L*. (c) False. Let *L* be the language of all words and *M* one that is not regular. (d) False. Take a language that is not regular and its complement. The union is the language of all words.

5. You may not choose *y*. The opponent cuts the word, and because of |*xy*| ≤ *p*, *y* consists only of zeros. Then all words $`xy^iz`$ are in the language. (And they must be, because the language is regular.)

6. *With futures.* For *i* ≠ *j*, the ending $`1^i`$ separates $`0^i`$ and $`0^j`$: $`0^i1^i`$ is not in the language, and $`0^j1^i`$ is. So there are infinitely many futures. *With closure properties.* Suppose this language *D* is regular. Then its complement is regular, and so is the intersection of the complement with 0\*1\*. This intersection contains exactly the words $`0^i1^j`$ with *i* = *j*. It is not regular by Theorem 6.3, a contradiction.

7. Let *w* ∈ *P* with |*w*| ≥ 1. Let *x* be empty and *y* the first letter. If *w* = $`c^ma^nb^n`$ with *m* ≥ 1, then *y* = *c*, and $`xy^iz`$ = $`c^{m-1+i}a^nb^n`$. If *m* − 1 + *i* ≥ 1, this is in *P* by the first rule. If it is 0, the word is $`a^nb^n`$, which is in *P* by the second rule. If *w* = $`a^ib^j`$, then repeating or removing its first letter gives again a word of this form. So the lemma holds with *p* = 1. *P* is not regular: the intersection with *ca*\**b*\* contains exactly the words $`ca^nb^n`$. For *i* ≠ *j*, the words $`ca^i`$ and $`ca^j`$ are separated by $`b^i`$ in this intersection. So it is not regular, and *P* is not regular either.

8. Let *x* ≠ *y*. First, let |*x*| = |*y*|. Let *z* be *x* backward. Then *xz* is a palindrome. If *yz* were one, *y* would be *z* backward, which is *x*. So *z* separates them. Now let |*x*| < |*y*|. Let *d* be a letter, and let *z* be *dd* followed by *x* backward. Then *xz* is a palindrome for both choices of *d*. Suppose *yz* is one, too. Its last |*x*| letters are *x* backward, so *y* begins with *x*. Let *y* = *xv* with a non-empty *v*. Remove *x* in front and *x* backward at the end: *vdd* must be a palindrome. So *v* begins with *d*. Choose *d* different from the first letter of *v* (or freely, if *y* does not begin with *x*). Then *yz* is not a palindrome, and *z* separates *x* and *y*.

9. Take a DFA for *L* with the states *Q*. For *k* ≥ 0, let $`S_k`$ be the set of all states from which some word of length exactly *k* leads to an accepting state. So $`S_0`$ = *F*, and $`S_{k+1}`$ is the set of all *q* for which some symbol leads into $`S_k`$. So $`S_{k+1}`$ depends only on $`S_k`$. The new DFA has the pairs (*q*, *S*) with *q* ∈ *Q* and *S* ⊆ *Q* as states. It starts with ($`q_0`$, *F*). On a symbol *a*, it goes from (*q*, *S*) to (δ(*q*, *a*), *S'*), where *S'* is the set that follows *S*. After *x*, it is in (δ\*($`q_0`$, *x*), $`S_{|x|}`$). A pair (*q*, *S*) is accepting if *q* ∈ *S*. This says: from the state after *x*, some *y* of length |*x*| leads to an accepting state.

10. Let *L* be infinite and regular. It contains a word that is at least as long as the number *p* of the pumping lemma. So it contains all $`xy^iz`$ for some *x*, *y*, *z* with |*y*| ≥ 1. Let *K* be the set of all $`xy^{i^2}z`$ with *i* ≥ 0. It is infinite and contained in *L*. Suppose *K* is regular. Let *h* be the homomorphism that sends each symbol to 1. Then *h*(*K*) is regular. It contains exactly the words $`1^{c+d \cdot i^2}`$ with *c* = |*xz*| and *d* = |*y*|. By quiz question 12 of Chapter 4, there are numbers *N* and *q* ≥ 1 such that for all *n* ≥ *N*, $`1^n`$ is in *h*(*K*) if and only if $`1^{n+q}`$ is. Then for some length *n* ≥ *N* in *h*(*K*), also *n* + *q*, *n* + 2*q*, and so on belong to it, so there are infinitely many gaps of length at most *q*. But the gaps between neighbors are *d*(2*i* + 1), which grow beyond *q*. This is a contradiction.

11. If *L* contains no word except perhaps ε, then *L*\* = {ε}, which is regular. Otherwise, let $`1^n`$ with *n* ≥ 1 be in *L*. If $`1^s`$ is in *L*\*, so is $`1^{s+n}`$. For each remainder *r* with 0 ≤ *r* < *n*, look at the words $`1^s`$ in *L*\* for which *s* has the remainder *r* modulo *n*. If there are any, let $`s_r`$ be the smallest such *s*. Then the words of *L*\* with this remainder are exactly $`1^{s_r}, 1^{s_r+n}, 1^{s_r+2n}, \ldots`$, the language of the expression $`1^{s_r}(1^n)^*`$. So *L*\* is the union of at most *n* regular languages. (We know that the numbers $`s_r`$ exist, even if we cannot calculate them.)

12. (a) Look at pairs (*p*, *q*) of states: *p* is the state after a beginning *x*, and *q* is a state from which *x* backward leads to an accepting state. Start with all pairs ($`q_0`$, *f*) with *f* ∈ *F*, for the empty *x*. From (*p*, *q*), and for each letter *a*, go to every pair (δ(*p*, *a*), *q'*) with δ(*q'*, *a*) = *q*. Then *M* accepts the palindrome "*x*, then *x* backward" if and only if some pair (*p*, *p*) is reached with this *x*. It accepts one with a letter *c* in the middle if and only if a pair (*p*, δ(*p*, *c*)) is reached. The graph has $`n^2`$ pairs, so the search ends. (b) A shortest path visits no pair twice, so it has at most $`n^2 - 1`$ steps. So a shortest palindrome in *L*(*M*) has at most $`2(n^2 - 1) + 1 = 2n^2 - 1`$ letters.

13. Let *r* be the value of the word *x*. An ending *z* of length ℓ with the value *v* gives the number $`r2^\ell + v`$, with 0 ≤ *v* < $`2^\ell`$. The ending is good if *N* divides this number. *Case ℓ ≤ k.* If *N* divides $`r2^\ell + v`$, then $`2^\ell`$ divides *v*, so *v* = 0. So only the ending $`0^\ell`$ can be good, and it is good exactly if $`2^{k-\ell}m`$ divides *r*. *Case ℓ ≥ k.* $`r2^\ell`$ modulo *N* depends only on *r* modulo *m*, because $`2^k`$ divides $`2^\ell`$. So for these ℓ, words with the same remainder modulo *m* have the same good endings. If *r* and *s* have different remainders modulo *m*, take ℓ with $`2^\ell`$ ≥ *N*. Then some *v* < *N* is good for *r*. It is not good for *s*: otherwise *N*, and so *m*, would divide $`(r-s)2^\ell`$, and *m* would divide *r* − *s*. Together: each remainder modulo *m* other than 0 gives exactly one future, because in the first case, no ending is good. These are *m* − 1. For *r* divisible by *m*, the future is determined by the smallest ℓ ∈ {0, ..., *k*} for which $`2^{k-\ell}m`$ divides *r*. (For ℓ = *k* it always does.) All *k* + 1 values occur, for example for *r* = $`2^{k-\ell}m`$, and they give different futures, because $`0^\ell`$ is good and shorter words of zeros are not. In total, there are *m* − 1 + *k* + 1 = *k* + *m* futures. By Theorem 6.5, this is the size of the smallest DFA.

If you missed question 1, 2, or 8, reread Section 6.1; for 5 and 7, 6.2; for 3 and 13, 6.3; for 12, 6.4; for 4 and 6, 6.5; for 9, the proof of Theorem 6.10(c); and for 10 and 11, question 12 of Chapter 4.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| future (of a word) | 右商（後續語言） | block | 區塊 |
| separate | 區分 | counterexample | 反例 |
| pumping lemma | 泵引理 | homomorphism | 同態 |
| minimal automaton | 最小自動機 | quotient | 商 |
| minimization | 最小化 | nested | 巢狀的 |

## References

1. John Hopcroft, "An *n* log *n* Algorithm for Minimizing States in a Finite Automaton", in *Theory of Machines and Computations*, Academic Press, 1971, pp. 189–196. [doi:10.1016/B978-0-12-417750-5.50022-1](https://doi.org/10.1016/B978-0-12-417750-5.50022-1).
2. Edward F. Moore, "Gedanken-Experiments on Sequential Machines", in *Automata Studies*, Princeton University Press, 1956, pp. 129–154. [doi:10.1515/9781400882618-006](https://doi.org/10.1515/9781400882618-006).
3. Anil Nerode, "Linear Automaton Transformations", *Proceedings of the American Mathematical Society* 9(4), 1958, pp. 541–544. [doi:10.1090/S0002-9939-1958-0135681-9](https://doi.org/10.1090/S0002-9939-1958-0135681-9).
4. Yehoshua Bar-Hillel, Micha A. Perles, and Eli Shamir, "On Formal Properties of Simple Phrase Structure Grammars", *Zeitschrift für Phonetik, Sprachwissenschaft und Kommunikationsforschung* 14, 1961, pp. 143–172. [doi:10.1524/stuf.1961.14.14.143](https://doi.org/10.1524/stuf.1961.14.14.143).
5. Dana Angluin, "Learning Regular Sets from Queries and Counterexamples", *Information and Computation* 75(2), 1987, pp. 87–106. [doi:10.1016/0890-5401(87)90052-6](https://doi.org/10.1016/0890-5401(87)90052-6).
6. Joeri de Ruiter and Erik Poll, ["Protocol State Fuzzing of TLS Implementations"](https://www.usenix.org/conference/usenixsecurity15/technical-sessions/presentation/de-ruiter), *USENIX Security 2015*.
7. Dexter C. Kozen, *Automata and Computability*, Springer, 1997. [doi:10.1007/978-1-4612-1844-9](https://doi.org/10.1007/978-1-4612-1844-9).
8. Michael O. Rabin and Dana Scott, "Finite Automata and Their Decision Problems", *IBM Journal of Research and Development* 3(2), 1959, pp. 114–125. [doi:10.1147/rd.32.0114](https://doi.org/10.1147/rd.32.0114).
9. Michael Sipser, *Introduction to the Theory of Computation*, 3rd edition, Cengage, 2013, Chapters 1 and 4.
