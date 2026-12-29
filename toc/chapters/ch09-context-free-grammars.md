# Chapter 9. Context-free grammars

What is the value of 2 + 3 \* 4? You know the answer, 14. But a computer sees only five characters in a row. Before it can calculate, it must find out that 3 \* 4 belongs together. In other words, it must find the *structure* of the word.

A finite automaton cannot do this. It cannot even check whether parentheses are nested correctly (Theorem 6.3). This chapter introduces a stronger way to describe languages: grammars, in which a rule may use itself in the middle. The syntax of many programming languages and of JSON is described with such rules. And, as you will see, so are the folds of some molecules in your cells.

By the end of the chapter you should be able to:

- write a grammar for a language, and prove that it is correct;
- draw parse trees, and find out whether a grammar gives one word two meanings;
- repair such a grammar;
- transform a grammar into a simple normal form;
- decide, for every grammar and every word, whether the grammar produces the word, in a time that is a polynomial.

You need Chapters 3, 5, and 6.

## 9.1 Rules that work in the middle

In Section 5.5, a regular grammar had rules such as *A* → *aB*: one character, and then a variable at the end. Now we allow *any* row of characters and variables on the right side.

<div class="thm" id="thm-9-1" data-status="definition" data-uses="">

**Definition 9.1 (context-free grammar).** A **context-free grammar** has an alphabet Σ, a finite set of **variables** that are not in Σ, one of which is the **start variable**, and a finite set of **rules** *A* → α. Here *A* is a variable, and α is a finite row of variables and characters from Σ. It may be empty. We then write *A* → ε.

A **step** replaces one variable *A* in a row by α, where *A* → α is a rule. We write β ⇒ γ if one step leads from β to γ. A **derivation** is a list of rows in which each one follows from the row before it by a step. (If it is not clear which variable was replaced, we also write this down.) The language *L*(*G*) of a grammar *G* is the set of all words over Σ that have a derivation from the start variable. A language is **context-free** if it is the language of a context-free grammar.

</div>

"Context-free" means: *A* may be replaced wherever it stands. Its neighbors, the context, do not matter.

We write several rules for the same variable in one line, separated by a vertical bar. The bar means "or". In this book, the variable of the first rule is the start variable. Here is a grammar with two rules:

```math
S \to (S)S \mid \varepsilon
```

Its characters are the two parentheses. Read it like this: "A correct text is either empty, or it is an opening parenthesis, a correct text, a closing parenthesis, and another correct text." The grammar looks like a recursive function, and in Chapter 11 it will become one.

<figure>
<img src="../figures/fig09-1.svg" width="680" alt="On the left, the derivation of the word (())() in seven steps. On the right, the parse tree of the same word.">
<figcaption><b>Figure 9.1</b> The word (())() has a derivation with seven steps. In each step, the first variable from the left is replaced. The new part is colored. On the right, the same derivation as a tree.</figcaption>
</figure>

**Table 9.1** Four small grammars.

| language | grammar |
|---|---|
| $`0^n1^n`$ | *S* → 0*S*1 \| ε |
| palindromes over {*a*, *b*} | *S* → *aSa* \| *bSb* \| *a* \| *b* \| ε |
| $`a^ib^jc^k`$ with *j* = *i* + *k* | *S* → *AC*, *A* → *aAb* \| ε, *C* → *bCc* \| ε |
| numbers without unnecessary zeros | *N* → 0 \| *DR*, *R* → 0*R* \| *DR* \| ε, *D* → 1 \| 2 \| ... \| 9 |

The first and second line show the main trick: characters that belong together are produced *in the same step*. The third line shows how to combine parts. The word $`a^ib^{i+k}c^k`$ is $`a^ib^i`$ followed by $`b^kc^k`$, and each part has its own variable.

Now a grammar from practice. JSON is a format that programs use to exchange data, for example `{"name": "Ada", "born": [10, 12, 1815]}`. Its standard [1] describes it by rules. Without the details for spaces, strings, and numbers, they look like this:

```text
value   →  object | array | string | number | true | false | null
object  →  { }  |  { members }
members →  string : value  |  string : value , members
array   →  [ ]  |  [ values ]
values  →  value  |  value , values
```

Here, a whole word such as `value` is one variable. A value can contain an array, which contains values. This is why no finite automaton can check JSON, and why a short grammar can.

### Check yourself

1. Give a derivation of *aabbbc* in the third grammar of Table 9.1.
2. Change the first grammar so that it produces $`0^n1^n`$ only for *n* ≥ 1.
3. Which language has the grammar *S* → *aS*?

<details><summary>Answers</summary>

1. *S* ⇒ *AC* ⇒ *aAbC* ⇒ *aaAbbC* ⇒ *aabbC* ⇒ *aabbbCc* ⇒ *aabbbc*.
2. *S* → 0*S*1 | 01.
3. The empty set. Every row in a derivation contains the variable *S*, so no derivation ever ends with a word.

</details>

## 9.2 Parse trees

In Figure 9.1, we always replaced the first variable from the left. We could also begin with another one. The word (())() has 80 different derivations, but they differ only in the *order* of the steps. The tree shows what they have in common.

<div class="thm" id="thm-9-2" data-status="definition" data-uses="9.1">

**Definition 9.2 (parse tree, ambiguous).** A **parse tree** of a grammar is a finite tree with a variable at its root. Below each variable *A* stand, from left to right, the symbols of the right side of one rule for *A*, or a single ε if the rule is *A* → ε. The variables among them are continued in the same way. The characters and ε are the leaves. The tree is a tree *of* the word that one gets by reading the characters at the leaves from left to right.

A grammar is **ambiguous** if some word has two different parse trees whose root is the start variable.

A derivation is a **leftmost derivation** if each step replaces the first variable from the left.

</div>

<div class="thm" id="thm-9-3" data-status="proved" data-uses="9.1 9.2 3.3">

**Theorem 9.3 (trees and derivations).** Let *A* be a variable of a grammar, and *w* a word. (a) There is a derivation of *w* from *A* if and only if there is a parse tree of *w* with the root *A*. (b) The number of parse trees of *w* with the root *A* is equal to the number of leftmost derivations of *w* from *A*.

</div>
<div class="proof">

*Idea.* A tree fixes everything except the order, and "leftmost" fixes the order.

1. *From a derivation to a tree.* Begin with a single node *A*. When a step replaces a variable by α, hang the symbols of α below the node of this variable. During the whole time, the variables and characters at the ends of the tree, read from left to right, are the current row. At the end, we have a parse tree of *w*.
2. *From a tree to a leftmost derivation.* Walk through the rows from the root: always take the first variable from the left, and replace it by the symbols that stand below it in the tree. There are finitely many variables in the tree, and each one is replaced once. So this ends, with the word *w*. Steps 1 and 2 together prove (a).
3. *These two are inverse to each other on leftmost derivations.* In a leftmost step, two rows that follow each other show which rule was used, because the replaced variable is the first one. If we draw the tree of a leftmost derivation and then read off its derivation by step 2, we replace the same variables in the same order by the same rules. So we get back the derivation. If we read off the leftmost derivation of a tree and draw its tree by step 1, each node gets the same symbols below it as before. So we get back the tree.
4. So different trees belong to different leftmost derivations, and every leftmost derivation comes from a tree. This is (b).

</div>

So a grammar is ambiguous exactly if some word has two leftmost derivations from the start variable.

A program that finds a parse tree for a word, or says that there is none, is called a **parser**. To find it is called **parsing**.

### Check yourself

1. How many steps does a derivation have if its tree contains 7 variables?
2. Does the grammar *S* → *SS* | *a* give the word *aaa* one tree or more?

<details><summary>Answers</summary>

1. Seven. Each step replaces one variable of the tree.
2. Two. The root has two children *S*. Either the left one produces *aa*, or the right one.

</details>

## 9.3 Is my grammar right?

A grammar is a claim: "these rules produce exactly this language". So it needs a proof with two parts. The grammar must not produce anything wrong, and it must not forget anything. The best way to learn this is an example.

Let the **depth** of a row of parentheses be the number of opening ones minus the number of closing ones. A word of parentheses is **nested correctly** if the depth of each beginning is at least 0, and the depth of the whole word is 0.

<figure>
<img src="../figures/fig09-3.svg" width="680" alt="The depth of the word (()())(): 0, 1, 2, 1, 2, 1, 0, 1, 0. It comes back to 0 for the first time after six characters.">
<figcaption><b>Figure 9.2</b> The depth of (()())() after each character. The place where it comes back to 0 for the first time shows which closing parenthesis belongs to the first opening one.</figcaption>
</figure>

<div class="thm" id="thm-9-4" data-status="proved" data-uses="9.2 9.3 3.3">

**Theorem 9.4 (the grammar of parentheses).** The grammar *S* → (*S*)*S* | ε produces exactly the words of parentheses that are nested correctly. It is not ambiguous.

</div>
<div class="proof">

*Idea.* Cut the word at the first return to depth 0.

1. *Nothing wrong.* We use strong induction on the number of variables in the parse tree of *w*. If the first rule is *S* → ε, then *w* = ε is nested correctly. Otherwise, *w* = (*u*)*v*, and *u* and *v* have smaller trees. So they are nested correctly. We follow the depth. After "(", it is 1. In *u*, it is 1 plus the depth in *u*, so at least 1, and exactly 1 at the end. After ")", it is 0. Then it goes on like the depth in *v*: never below 0, and 0 at the end. So *w* is nested correctly.
2. *Nothing forgotten.* We use strong induction on the length of a correctly nested word *w*. If *w* = ε, use *S* → ε. Otherwise, *w* begins with "(", because the depth may not be −1. The depth is 1 after this character, and 0 at the end of *w*. Look at the first later place where it is 0. The character just before this place must be ")". So *w* = (*u*)*v*, where the place is between ")" and *v*.
3. Within *u*, the depth of *w* is never 0, so it is always at least 1, and at the end of *u* it is 1. The depth in *u* alone is one less. So it is always at least 0, and 0 at the end: *u* is nested correctly. The depth in *v* alone is the same as in *w*, because *v* begins at depth 0. So *v* is nested correctly, too. Both are shorter than *w*. By the hypothesis, *S* produces *u* and *v*, and so it produces (*S*)*S* and then (*u*)*v*.
4. *Not ambiguous.* We prove by strong induction on the length that each word *w* of the language has only one tree. For ε, only the rule *S* → ε is possible. If *w* is not empty, the first rule is *S* → (*S*)*S*, and *w* = (*u*)*v* with *u* and *v* from the language. By step 1, the depth in *w* is at least 1 until the end of *u*, and it is 0 after the next character. So this ")" is at the *first* return to 0. There is only one such place. So *u* and *v* are fixed, and by the hypothesis, each has only one tree.

</div>

Notice the pattern. "Nothing wrong" is an induction on the tree. "Nothing forgotten" is an induction on the length of the word, and it needs an idea: where must the word be cut?

### Check yourself

1. A friend proposes *S* → (*S*) | ε for the same language. Which of the two parts of the proof fails?
2. Another friend proposes *S* → *SS* | (*S*) | ε. The language is right. What is wrong?

<details><summary>Answers</summary>

1. The second one. The word ()() is forgotten.
2. The grammar is ambiguous. The word ()()() can be cut in two ways, as *aaa* in the last section. With ε, there are even infinitely many trees for ε itself: *S* ⇒ *SS*, and then both parts are empty, and so on.

</details>

## 9.4 Two trees, two meanings

Why should we care about ambiguity? Because a program uses the tree to find the meaning. Look at this grammar for calculations. To keep it small, the letter *a* stands for any number.

```math
E \to E + E \mid E * E \mid (E) \mid a
```

<figure>
<img src="../figures/fig09-2.svg" width="680" alt="Two parse trees for 2+3*4. In the left tree, the times sign is below the plus sign, and the value is 14. In the right tree, the plus sign is below, and the value is 20.">
<figcaption><b>Figure 9.3</b> Two trees for 2 + 3 * 4. A program that calculates from the leaves to the root gets two different results.</figcaption>
</figure>

One way out is to add rules in plain words: "\* before +, and from left to right". The parser generator Bison, for example, lets you write such rules. The other way is to put these rules into the grammar. We use three variables: an expression *E* is a sum of terms, a term *T* is a product of factors, and a factor *F* is a number or something in parentheses.

```math
E \to E + T \mid T \qquad T \to T * F \mid F \qquad F \to (E) \mid a
```

Now + can never stand below \* without parentheses. And because *E* stands on the left in *E* + *T*, the word *a* + *a* + *a* can only be read as (*a* + *a*) + *a*. (This is a standard example. It is also in the textbooks [2] and [15].)

<div class="thm" id="thm-9-5" data-status="proved" data-uses="9.2 3.3">

**Theorem 9.5 (the grammar of expressions).** The grammar with *E*, *T*, and *F* produces the same language as the grammar with only *E*, and it is not ambiguous.

</div>
<div class="proof">

*Idea.* The last plus sign outside parentheses must come from the root.

1. We say that a sign is *outside* if it does not stand between two parentheses that belong together. In all words that these grammars produce, the parentheses are nested correctly, because each rule brings both of them. A word from *F* is *a* or (*v*), so no sign is outside. The rules *T* → *T* \* *F* and *T* → *F* show: a word from *T* is a list of one or more words from *F*, joined by signs \*. So it has no outside +. In the same way, a word from *E* is a list of one or more words from *T*, joined by signs +. And every such list can be produced.
2. *Everything new is old.* Take a derivation in the new grammar, and replace each *T* and *F* by *E*. The steps *E* → *E* + *T*, *T* → *T* \* *F*, *F* → (*E*), and *F* → *a* become steps of the old grammar. The steps *E* → *T* and *T* → *F* change nothing any more, so leave them out.
3. *Everything old is new.* Let *w* be a word of the old grammar. We use strong induction on the size of its tree. If *w* = *a* or *w* = (*v*), then *F* produces it, because *E* produces *v* by the hypothesis. So *E* produces it as well. If *w* = *u* + *v*, then *u* and *v* are, by the hypothesis and step 1, lists of *T*-words joined by +. So is *w*. If *w* = *u* \* *v*, let *t* be the last *T*-word of *u*, and *s* the first one of *v*. Then *t* \* *s* is a list of *F*-words joined by \*, so it is a *T*-word. All others stay as they are. So *w* is a list of *T*-words joined by +.
4. *Not ambiguous.* We prove for each length: a word of this length has at most one tree with root *F*, at most one with root *T*, and at most one with root *E*. We use strong induction on the length, and for each length we do *F* first, then *T*, then *E*.
5. *F*: the first character decides the rule. If it is "(", the word is (*v*), and *v* is shorter.
6. *T*: if the word has an outside \*, the rule must be *T* → *T* \* *F*, because words from *F* have none. The part from *F* has no outside \*. So the \* of the rule is the *last* outside one. This fixes the cut, and both parts are shorter. If the word has no outside \*, the rule must be *T* → *F*, and *F* has been done for this length.
7. *E*: the same with + instead of \*, and *T* instead of *F*.

</div>

Can every ambiguous grammar be repaired? No.

<div class="thm" id="thm-9-6" data-status="cited" data-uses="9.2">

**Theorem 9.6 (some languages are always ambiguous).** There are context-free languages for which every grammar is ambiguous. (Rohit Parikh proved this in the 1960s [3].)

</div>

An example that is often given is the set of all $`a^ib^jc^k`$ with *i* = *j* or *j* = *k*. For *i* = *j*, take *S* → *AC*, *A* → *aAb* | ε, *C* → *cC* | ε. The other half is similar. But the words $`a^nb^nc^n`$ belong to both halves, and one can show that no grammar avoids counting some of them twice. The proof needs more tools than we have, and we leave it out. There is also no program that decides, for every grammar, whether it is ambiguous. We prove this in Chapter 15.

### Check yourself

1. Which value does the *second* grammar give to 8 − 4 − 2, if we write − instead of +? Which value would the rule *E* → *T* − *E* give?
2. Draw the tree of *a* \* (*a* + *a*) in the second grammar. How many variables does it contain?

<details><summary>Answers</summary>

1. (8 − 4) − 2 = 2, as in school. With *E* on the right side of the sign, it would be 8 − (4 − 2) = 6. So the place of the recursion decides from which side we calculate.
2. *E*, *T* at the root; then *T*, *F* for the first *a*, and *F* for the parentheses; within them *E*, *E*, *T*, *F* for the first *a* there, and *T*, *F* for the second. These are 11 variables: the root path *E*, *T*, then *T*, *F*, then *F*, then six more.

</details>

## 9.5 A normal form

For algorithms and for proofs, it is annoying that a rule can have any length. Fortunately, rules of two kinds are enough, with one exception for the empty word.

<div class="thm" id="thm-9-7" data-status="definition" data-uses="9.1">

**Definition 9.7 (Chomsky normal form).** A grammar with the start variable *S* is in **normal form** if each rule has one of these forms: *A* → *BC* with two variables *B* and *C* that are not *S*; *A* → *a* with one character *a*; or *S* → ε.

</div>

On the way there, we need to know which variables can produce the empty word. The following small procedure finds them. It *marks* variables. We will meet its idea again and again.

> Mark every variable *A* that has a rule whose right side contains only marked variables, or nothing at all. Repeat until nothing changes.

<div class="thm" id="thm-9-8" data-status="proved" data-uses="9.3 3.3">

**Theorem 9.8 (marking).** (a) The procedure marks exactly the variables that can produce ε. (b) If we allow marked variables *and characters* on the right side, it marks exactly the variables that can produce some word. So a program can decide whether the language of a grammar is empty.

</div>
<div class="proof">

1. We prove (b). For (a), leave out everything about characters.
2. *Every marked variable produces a word.* We use induction on the order of the marking. When *A* is marked, there is a rule *A* → α in which each variable has been marked before. So each of them produces a word. Put these words into α, and you get a word that *A* produces.
3. *Every variable that produces a word is marked.* Suppose that *A* produces a word. Take a parse tree with the root *A*. We use strong induction on the number of its variables. The variables directly below the root have smaller trees, so they are marked at the end. So the rule at the root has only marked variables and characters on its right side. The procedure does not stop before *A* is marked, too.
4. The procedure stops, because each round except the last marks a new variable. The language is empty exactly if the start variable is not marked.

</div>

<div class="thm" id="thm-9-9" data-status="proved" data-uses="9.3 9.7 9.8 3.3">

**Theorem 9.9 (normal form).** For every context-free grammar, there is a grammar in normal form that produces the same language. A program can construct it.

</div>
<div class="proof">

*Idea.* Five repairs. Each keeps the language, except that the fourth loses the empty word. At the end, we give it back. No repair destroys what the ones before it have done.

1. *A new start.* Add a new start variable *S'* with the single rule *S'* → *S*. Now the start variable is on no right side. The language is the same.
2. *Characters.* In each right side with at least two symbols, replace each character *a* by a new variable $`X_a`$, and add the rule $`X_a \to a`$. The new variable can only become *a*. So the language is the same.
3. *Long rules.* Replace *A* → $`B_1B_2 \ldots B_k`$ with *k* ≥ 3 by *A* → $`B_1N_1`$, $`N_1 \to B_2N_2`$, ..., $`N_{k-2} \to B_{k-1}B_k`$. The variables $`N_i`$ are new for each rule. Each of them has only one rule. So whoever uses the first of these rules must use all of them, and gets $`B_1B_2 \ldots B_k`$. Now each right side has at most two symbols, and if there are two, both are variables.
4. *Empty rules.* Find the variables that can produce ε by Theorem 9.8(a). For each rule *A* → *BC*: if *B* can produce ε, add *A* → *C*; if *C* can, add *A* → *B*. Then remove all rules *A* → ε. *Claim:* each variable *A* now produces exactly the same words as before, except ε.
    - *Nothing new:* a new rule *A* → *C* can be replaced by *A* → *BC* and a derivation of ε from *B*. And without rules *A* → ε, no row can become shorter, so ε is not produced.
    - *Nothing lost:* take a tree for a word *w* ≠ ε before the repair. Remove each largest subtree that produces only ε. The root is not removed, because *w* ≠ ε. A variable that is still there produces at least one character, so at least one of its children is still there. If it had two children and one was removed, the rule was *A* → *BC*, and one of them can produce ε. So the shorter rule exists. We get a tree for *w* in the new grammar.
5. *Rules with a single variable.* For each variable *A*, find all variables *B* that one can reach from *A* by rules of the form *C* → *D* alone, also *A* itself. For each rule *B* → α in which α is not a single variable, add *A* → α. Then remove all rules of the form *C* → *D*. *Nothing new:* the new rule stands for a chain of old ones. *Nothing lost:* in a tree, each chain of single variables from *A* to *B*, followed by a rule *B* → α, becomes one step with *A* → α. A chain cannot be the end of a tree, so each one is followed by such a rule.
6. If *S'* could produce ε before repair 4, add the rule *S'* → ε. Because *S'* is on no right side, this adds only the word ε. Now every rule has one of the three forms, and the language is the old one. Each repair is a finite procedure, so a program can do all of this.

</div>

<figure>
<img src="../figures/fig09-4.svg" width="680" alt="The word () has a tree with S and four children, two of them empty words. In normal form, the tree is binary: S with L and N1, and N1 with a closing parenthesis.">
<figcaption><b>Figure 9.4</b> The word () in the grammar <i>S</i> → (<i>S</i>)<i>S</i> | ε: at first, after the long rule is cut into pairs, and in normal form.</figcaption>
</figure>

**Table 9.2** The grammar *S* → (*S*)*S* | ε on its way. $`S_0`$ is the new start variable. Repairs 1 to 3 give the second column.

| variable | after repairs 1 to 3 | normal form |
|---|---|---|
| $`S_0`$ \| *S* \| *L* $`N_1`$ \| ε |
| *S* | *L* $`N_1`$ \| ε \| *L* $`N_1`$ |
| $`N_1`$ \| *S* $`N_2`$ \| *S* $`N_2`$ \| *R* *S* \| ) |
| $`N_2`$ | *R* *S* | *R* *S* \| ) |
| *L* | ( | ( |
| *R* | ) | ) |

The order of the repairs is important. Suppose that we remove empty rules *before* we cut long ones. A rule with *k* different variables that all can be empty would then need a version for each way to leave some out: $`2^k - 1`$ rules. After the cut, there are only two or three rules for each pair.

What is the normal form good for? For one thing, every derivation has a known length.

<div class="thm" id="thm-9-10" data-status="proved" data-uses="9.7">

**Theorem 9.10 (length of a derivation).** In a grammar in normal form, every derivation of a word with *n* ≥ 1 characters from the start variable has exactly 2*n* − 1 steps.

</div>
<div class="proof">

1. The rule *S* → ε is not used: it could be used only in the first step, because *S* is on no right side, and then the word would be empty.
2. The row has one symbol at the beginning, and *n* at the end. A step *A* → *BC* makes the row longer by one, and *A* → *a* does not change its length. So there are *n* − 1 steps of the first kind.
3. Each of the *n* characters comes from its own step *A* → *a*. So there are *n* steps of the second kind, and (*n* − 1) + *n* = 2*n* − 1 together.

</div>

So we have a first method to decide whether a grammar produces a word: try all lists of 2*n* − 1 steps. There are finitely many. But their number grows exponentially.

### Check yourself

1. Transform *S* → 0*S*1 | ε into normal form.
2. Which of the variables of *S* → *AB*, *A* → *aA* | *B*, *B* → *bB* | ε can produce ε?

<details><summary>Answers</summary>

1. *S'* → *S*, and cutting 0*S*1 gives *S* → *XN*, *N* → *SY*, *X* → 0, *Y* → 1. *S* can be empty, so there is also *N* → *Y*, and this becomes *N* → 1. The result: *S'* → *XN* | ε, *S* → *XN*, *N* → *SY* | 1, *X* → 0, *Y* → 1.
2. All. First *B* is marked, then *A*, then *S*.

</details>

## 9.6 A table for all pieces

How can we be faster? By not solving the same small problem twice. If the first rule is *A* → *BC*, then *A* produces a word exactly if the word can be cut into two parts, such that *B* produces the left one and *C* the right one. All parts are pieces of the word *w*. A word with *n* characters has only *n*(*n* + 1)/2 non-empty pieces, if we name a piece by its beginning and its length. So we make a table with one cell for each piece, and fill in all variables that produce it. We begin with the short pieces.

Here is the method in C, as in the lab. A rule `r` has a left side `r->left` and `r->n` symbols on its right side, `r->right[0]` and so on. The variables have the numbers 128, 129, ..., so `- 128` gives an index.

<figure>
<img src="../figures/fig09-5.svg" width="680" alt="The table for the word (())(). It has 21 cells. The cell for the whole word contains S.">
<figcaption><b>Figure 9.5</b> The table for (())() and the grammar of Table 9.2. The start variable <i>S</i>₀ is left out: it stands in the same cells as <i>S</i>. The colored cells show how the top cell gets its <i>S</i>.</figcaption>
</figure>

```c
/* yes[i][l][v]: the variable number v produces the piece of w that begins at i and has the length l */
int produces(const Grammar *g, const char *w) {
    int n = (int)strlen(w);
    static char yes[MAXN][MAXN][MAXV];
    memset(yes, 0, sizeof yes);
    for (int i = 0; i < g->rules; i++) {
        const Rule *r = &g->r[i];
        if (n == 0 && r->n == 0) return 1;
        if (r->n == 1)                              /* a rule A -> a */
            for (int k = 0; k < n; k++)
                if (w[k] == r->right[0]) yes[k][1][r->left - 128] = 1;
    }
    for (int l = 2; l <= n; l++)
        for (int i = 0; i + l <= n; i++)
            for (int cut = 1; cut < l; cut++)
                for (int k = 0; k < g->rules; k++) {
                    const Rule *r = &g->r[k];
                    if (r->n == 2                   /* a rule A -> BC */
                        && yes[i][cut][r->right[0] - 128]
                        && yes[i + cut][l - cut][r->right[1] - 128])
                        yes[i][l][r->left - 128] = 1;
                }
    return n > 0 && yes[0][n][0];
}
```

The method is called **CYK**, after John Cocke, Daniel Younger, and Tadao Kasami, who found it independently in the 1960s.

<div class="thm" id="thm-9-11" data-status="proved" data-uses="3.3 9.3 9.7 9.9">

**Theorem 9.11 (the table).** Let *G* be a grammar in normal form with *r* rules. For a word with *n* ≥ 1 characters, the cell of each piece finally contains exactly the variables that produce the piece. The function `produces` looks at rules at most *r* × (*n*³ − *n*)/6 + *r* × (*n* + 1) times. So for a fixed grammar, a program can decide in time *O*(*n*³) whether a word is in the language.

</div>
<div class="proof">

1. *Correct.* We use strong induction on the length *l* of the piece. For *l* = 1, only a rule *A* → *a* can produce the piece: with *A* → *BC*, both parts would have at least one character, because only the start variable can produce ε, and it is on no right side.
2. For *l* ≥ 2, the first rule must be *A* → *BC*, with *B* for the first *c* characters of the piece and *C* for the others. Again, both parts are not empty, so 1 ≤ *c* ≤ *l* − 1. The program tries all rules and all these *c*. By the hypothesis, the cells of the two shorter pieces are right. They are already complete, because the program goes from short to long pieces.
3. *Time.* For each length *l* ≥ 2, there are *n* − *l* + 1 pieces and *l* − 1 cuts. A piece and a cut together are three different places: the beginning, the cut, and the end, chosen from the *n* + 1 places before, between, and after the characters. So there are $`\binom{n+1}{3} = (n^3 - n)/6`$ of them. For each, the program looks at each rule once.
4. In the first loop, the program looks at each rule once and compares it with at most *n* characters. This is at most *r* × (*n* + 1). Together with step 3, we have the bound. For a fixed grammar, *r* is a constant, so the bound is *O*(*n*³). If the grammar is not in normal form, transform it once by Theorem 9.9. The empty word needs only a look at the rules for the start variable.

</div>

The same table can count. Put into each cell not only "yes" or "no", but the *number* of trees. For a rule *A* → *BC* and a cut, multiply the numbers of the two parts. Add up the products of all rules and all cuts. This is right because two trees are different if they differ in the first rule, in the cut, or in one of the parts.

The following program does this for our first, ambiguous kind of grammar, *E* → *E* + *E* | *a*. (It counts in the normal form. For this grammar, the numbers are the same, because it has no empty rules and no rules with a single variable. So only repairs 1 to 3 change it.)

```text
grammar E -> E+E | a, word a+a+...+a
 letters a   characters        parse trees   cells of the table   cuts to try
         1            1                  1                    1             0
         2            3                  1                    6             4
         3            5                  2                   15            20
         4            7                  5                   28            56
         5            9                 14                   45           120
         9           17               1430                  153           816
        13           25             208012                  325          2600
        17           33           35357670                  561          5984

```

A word with 17 letters *a* has more than 35 million trees. The table looks at all of them with 5,984 cuts.

<figure>
<img src="../figures/fig09-6.svg" width="680" alt="Logarithmic chart. The number of parse trees grows exponentially with the length of the word, from 1 to 35 million for 17 letters. The number of cuts that the table tries grows only to 5,984.">
<figcaption><b>Figure 9.6</b> The number of trees and the number of cuts, for words <i>a</i>+<i>a</i>+...+<i>a</i>. Each line on the left side is a thousand times more than the one below.</figcaption>
</figure>

This way of working, "solve all small problems once, and store the results", is called **dynamic programming**.

### Check yourself

1. In Figure 9.5, the cell "length 2, begins at 4" contains *S*. Which rule and which cut put it there?
2. How many cuts does the program try for a word with 1,000 characters?

<details><summary>Answers</summary>

1. *S* → *L* $`N_1`$, cut after one character: *L* gives "(", and $`N_1`$ gives ")".
2. (1000³ − 1000)/6 = 166,666,500. That is fine once, but not each time you press a key in your editor. Chapter 11 is about faster methods for grammars that are nice enough.

</details>

## 9.7 What grammars can build

<div class="thm" id="thm-9-12" data-status="proved" data-uses="9.1 5.10 5.11 6.3">

**Theorem 9.12 (closure, and regular languages).** (a) If *K* and *L* are context-free, then so are *K* ∪ *L*, *KL*, and *K*\*. (b) Every regular language is context-free. (c) Some context-free languages are not regular.

</div>
<div class="proof">

1. Take grammars for *K* and *L* with start variables $`S_1`$ and $`S_2`$. Rename the variables so that no variable belongs to both, and none is a character of *K* or *L*. Add a new start variable *S* and these rules. For the union: *S* → $`S_1`$ | $`S_2`$. For *KL*: *S* → $`S_1S_2`$. For *K*\*: *S* → $`S_1S`$ | ε.
2. For the union, the first step chooses one of the grammars. Because no variable belongs to both, the rest of the derivation stays in this one. For *KL*, the two halves of the row develop separately, one by the rules for *K*, the other by those for *L*. For the star, the rule is used some number *k* ≥ 0 of times, then *S* → ε, and each of the *k* variables $`S_1`$ gives a word from *K*.
3. For (b), each regular language has a regular grammar by Theorem 5.11, and the rules of a regular grammar are allowed in Definition 9.1.
4. For (c), take $`0^n1^n`$. It has a grammar in Table 9.1, and it is not regular by Theorem 6.3.

</div>

Intersection and complement are missing here, and not by accident. In Chapter 10, we will see that the context-free languages are *not* closed under them.

### Check yourself

1. Write a grammar for the words $`0^n1^n`$ or $`1^n0^n`$.
2. Why must the variables be renamed in step 1? Give an example where it goes wrong.

<details><summary>Answers</summary>

1. *S* → *A* | *B*, *A* → 0*A*1 | ε, *B* → 1*B*0 | ε.
2. Let *K* have the grammar *S* → *Ab*, *A* → *a*, and *L* the grammar *S* → *Ad*, *A* → *c*. If both use the same *A*, the union would also contain *cb* and *ad*.

</details>

## From idea to use

**Two births.** Noam Chomsky compared several kinds of rules in 1956, because he wanted to describe human languages [4]. The normal form is from his paper of 1959 [5]. In the same years, John Backus and others were looking for a precise way to describe the new programming language ALGOL. The report on ALGOL 60 used rules of this kind [6]. The notation is now called **BNF**, for "Backus-Naur form". Peter Naur was the editor of the report. In 1962, Seymour Ginsburg and Gordon Rice showed that both ideas are the same: the languages of ALGOL's notation are the context-free ones [7].

**Grammars in standards.** Many Internet standards contain their grammar in a form of BNF. The JSON standard is an example [1]. The documentation of Python shows its grammar. It is taken from the file from which the parser of CPython is generated [8]. Its notation looks like ours, but there "or" means "try the first one first". So by definition, it is never ambiguous.

**The table.** Younger published the method in 1967, with the bound *n*³ [9]. In 1970, Jay Earley described a method that needs no normal form, and is faster if the grammar is not ambiguous [10]. In 1975, Leslie Valiant proved that the question "does the grammar produce this word?" is not harder than multiplying matrices, except for a constant factor [11]. This is less than *n*³ in theory. In 2002, Lillian Lee showed a kind of converse: a much faster parser would also give a much faster way to multiply certain matrices [12]. As far as we know, compilers do not use these fast methods. For the grammars in Chapter 11, there are parsers with linear time.

**Molecules.** RNA is a chain of four building blocks, A, C, G, and U. The chain folds, because G likes to pair with C, and A with U. A pair is two characters that belong together, like two parentheses, so rules such as *S* → G *S* C describe it. The program Infernal uses grammars with probabilities, and tables such as ours, to search for RNA of a known shape in genomes [13].

<figure>
<img src="../figures/fig09-7.svg" width="680" alt="An RNA piece GGCAAAAGCC. Folded, G pairs with C, G with C, and C with G, and the four letters A form a loop. Next to it, the rules that produce it.">
<figcaption><b>Figure 9.7</b> A small piece of RNA and a grammar for its shape. (The example is made up. In a real grammar, each rule also has a probability.)</figcaption>
</figure>

**No direct use.** The Chomsky normal form is a tool for proofs and for tables. It hides the structure that a reader wants to see, so standards are not written in it.

## Summary

- A context-free grammar replaces variables by rows of characters and variables. Characters that belong together are produced in the same step.
- A parse tree shows the structure of a word. Trees and leftmost derivations correspond to each other one to one.
- A correctness proof has two parts: nothing wrong, and nothing forgotten.
- An ambiguous grammar gives some word two trees, and so perhaps two meanings. Sometimes one can repair it, as for expressions. For some languages, one cannot.
- Every grammar has an equivalent one in Chomsky normal form. Then a derivation of *n* characters has 2*n* − 1 steps.
- The CYK table decides in *O*(*n*³) whether a grammar produces a word. It can also count the trees.
- The context-free languages contain the regular ones, and they are closed under union, concatenation, and star.

This chapter leaves out the **Greibach normal form**, in which each right side is one character, followed only by variables [14]. We do not need it. It also leaves out the proof of Theorem 9.6, and Parikh's theorem that, if one only counts the letters of its words, a context-free language looks like a regular one.

## Lab 9: From a grammar to a parser

**Goal.** Turn any grammar into normal form, and write a program that decides for every grammar whether it produces a word. **Time:** about 3 hours. **Files:** [lab-09.zip](https://leorium.com/toc/downloads/lab-09.zip). Unpack it, and open a terminal in its folder.

```bash
sh run.sh
```

**Part 1. Predictions (10 minutes).** Fill in `predict.h`.

**Part 2. Marking (25 minutes).** Write `nullable` and `is_empty`.

**Part 3. The normal form (80 minutes).** Write `normal_form` in the order of the proof of Theorem 9.9. The test takes 200 grammars, most of them random, and compares the languages before and after, for short words. If something is wrong, it prints the grammar and the word. Use `print_grammar` to see your result.

**Part 4. The table (35 minutes).** Write `produces`. You have seen it in Section 9.6, so write it now without looking. One of the tests uses a word with exactly 1,000,000,007 trees.

**Part 5. Counting (20 minutes).** Write `trees`.

**Questions to answer afterward.** (a) The number of trees can be a multiple of 1,000,000,007. Why is it therefore wrong to write `produces` as "`trees` is not 0"? (b) Does your normal form of a grammar have as many trees for a word as the original grammar? Try *S* → *S* | *a*. (c) The test compares only words with at most 5 characters. Why is this not a proof? Is there a better test?

<details><summary>Solution and answers (open after trying)</summary>

```c
/* on[v] becomes 1 if V(v) produces a word that consists only of allowed characters: none at all, or any. */
static void grow(const Grammar *g, int *on, int any) {
    memset(on, 0, (size_t)g->vars * sizeof *on);
    for (int change = 1; change;) {
        change = 0;
        for (int i = 0; i < g->rules; i++) {
            const Rule *r = &g->r[i];
            int all = 1;
            for (int k = 0; k < r->n; k++) all = all && (IS_VAR(r->right[k]) ? on[r->right[k] - 128] : any);
            if (all && !on[r->left - 128]) on[r->left - 128] = change = 1;
        }
    }
}
void nullable(const Grammar *g, int *on) { grow(g, on, 0); }
int is_empty(const Grammar *g) { int on[MAXV]; grow(g, on, 1); return !on[0]; }
```

```c
void normal_form(const Grammar *g, Grammar *out) {
    static Grammar a, b;
    int zero[MAXV], letter[128] = { 0 };

    /* 1. A new start variable. Variable i becomes i + 1.
       2. In rules with two or more symbols, each character gets a variable of its own.
       3. Long rules are cut: A -> X Y Z becomes A -> X N, N -> Y Z. */
    a.vars = g->vars + 1; a.rules = 0;
    add_rule(&a, V(0), 1, (int[]){ V(1) });
    for (int i = 0; i < g->rules; i++) {
        Rule r = g->r[i];
        int left = r.left + 1;
        for (int k = 0; k < r.n; k++) {
            int s = r.right[k];
            if (IS_VAR(s)) r.right[k] = s + 1;
            else if (r.n > 1) {
                if (!letter[s]) { letter[s] = V(a.vars++); add_rule(&a, letter[s], 1, &s); }
                r.right[k] = letter[s];
            }
        }
        int k = 0;
        for (; r.n - k > 2; k++) {
            int rest = V(a.vars++);
            add_rule(&a, left, 2, (int[]){ r.right[k], rest });
            left = rest;
        }
        add_rule(&a, left, r.n - k, r.right + k);
    }

    /* 4. Remove rules A -> (empty). If B can be empty, A -> B C also allows A -> C. */
    nullable(&a, zero);
    b.vars = a.vars; b.rules = 0;
    for (int i = 0; i < a.rules; i++) {
        const Rule *r = &a.r[i];
        if (r->n) add_rule(&b, r->left, r->n, r->right);
        if (r->n == 2 && zero[r->right[0] - 128]) add_rule(&b, r->left, 1, &r->right[1]);
        if (r->n == 2 && zero[r->right[1] - 128]) add_rule(&b, r->left, 1, &r->right[0]);
    }

    /* 5. Remove rules A -> B. If A leads to B by such rules, A gets the other rules of B. */
    out->vars = b.vars; out->rules = 0;
    if (zero[0]) add_rule(out, V(0), 0, NULL);
    for (int v = 0; v < b.vars; v++) {
        int list[MAXV] = { v }, n = 1, seen[MAXV] = { 0 };
        seen[v] = 1;
        for (int j = 0; j < n; j++)
            for (int i = 0; i < b.rules; i++) {
                const Rule *r = &b.r[i];
                if (r->left != V(list[j])) continue;
                if (r->n == 1 && IS_VAR(r->right[0])) {
                    int t = r->right[0] - 128;
                    if (!seen[t]) { seen[t] = 1; list[n++] = t; }
                } else add_rule(out, V(v), r->n, r->right);
            }
    }
}
```

The function `produces` is printed in Section 9.6. This is `trees`:

```c
static long table[MAXN][MAXN][MAXV];    /* table[i][l][v]: number of trees with the root V(v) for the piece of length l that begins at i */
enum { M = 1000000007 };

long trees(const Grammar *g, const char *w) {
    int n = (int)strlen(w);
    long empty = 0;
    memset(table, 0, sizeof table);
    for (int i = 0; i < g->rules; i++) {
        const Rule *r = &g->r[i];
        if (r->n == 0) empty = 1;
        if (r->n == 1)
            for (int k = 0; k < n; k++) table[k][1][r->left - 128] += w[k] == r->right[0];
    }
    if (n == 0) return empty;
    for (int l = 2; l <= n; l++)                    /* short pieces first */
        for (int i = 0; i + l <= n; i++)
            for (int cut = 1; cut < l; cut++)       /* the left part has cut characters */
                for (int k = 0; k < g->rules; k++) {
                    const Rule *r = &g->r[k];
                    if (r->n != 2) continue;
                    long *t = &table[i][l][r->left - 128];
                    *t = (*t + table[i][cut][r->right[0] - 128] * table[i + cut][l - cut][r->right[1] - 128]) % M;
                }
    return table[0][n][0];
}
```

The predictions are 5, 5, 19, and 55.

(a) Then the program would store 0 for a word that is in the language. This is unlikely for a random word, but an opponent who chooses the word could look for such a case. (b) No. The word *a* has infinitely many trees in *S* → *S* | *a*, because the first rule can be used again and again. In normal form, it has one. (c) Two grammars could differ only for longer words. No better test can be complete: in Chapter 14, we prove that no program decides for all pairs of grammars whether they produce the same language.

</details>

## Quiz 9

Allow 90 minutes, on paper. Questions 2(c), 3, 4, and 10, and also Theorem 9.10, are versions of well-known exercises. One can find such exercises in the textbooks [2] and [15].

1. Draw the parse tree of ()() for *S* → (*S*)*S* | ε. How many derivations does the word have, if any variable may be replaced in each step?

2. Write a grammar for each language: (a) $`a^ib^j`$ with *i* ≤ *j* ≤ 2*i*; (b) $`a^ib^j`$ with *i* ≠ *j*; (c) words over {*a*, *b*} with odd length and an *a* in the middle.

3. Prove that *S* → *aSbS* | *bSaS* | ε produces exactly the words with as many *a* as *b*. Is the grammar ambiguous?

4. In C, "if (*c*) if (*d*) *x*; else *y*;" could belong together in two ways. Take the grammar *S* → *iS* | *iSeS* | *x*, where *i* stands for "if (...)" and *e* for "else". Show that it is ambiguous, and write a grammar for the same language that is not, in which each *e* belongs to the nearest free *i* before it.

5. Transform into normal form: *S* → *aSb* | *T*, *T* → *cT* | ε.

6. Fill in the table for the word *aabb* and the grammar *S* → *XN* | *XY*, *P* → *XN* | *XY*, *N* → *PY*, *X* → *a*, *Y* → *b*.

7. In mathematics, $`a^{b^c}`$ means $`a^{(b^c)}`$. Add an operator ^ to the grammar with *E*, *T*, and *F*. It should be stronger than \* and be read from the right. What is the tree of *a* \* *a* ^ *a* ^ *a*?

8. Let $`A_i \to A_{i+1} \mid a_i`$ for 1 ≤ *i* < *n*, and $`A_n \to a_n`$, with the start variable $`A_1`$ and *n* different characters. How many rules have the variables $`A_1, \ldots, A_n`$ together after repair 5 of Theorem 9.9? What do you learn about the size of the result? Is there a smaller normal form for this language?

9. Show with a grammar of *n* + 1 variables that a grammar can be exponentially shorter than its longest word, although its language is finite.

10. Let *G* be in normal form with *v* variables, and let every variable occur in some parse tree of a word with the start variable at its root. Prove: if *L*(*G*) is finite, then each word in it has at most $`2^{v-1}`$ characters. *Hint:* look at a path in a tree on which a variable appears twice.

11. Prove that the context-free languages are closed under reversal and under homomorphisms (Definition 6.9).

12. Let $`c_n`$ be the number of correctly nested words with *n* pairs of parentheses. Prove that $`c_0 = 1`$ and $`c_{n+1} = c_0c_n + c_1c_{n-1} + \ldots + c_nc_0`$, and calculate $`c_5`$. Where does your proof use that the grammar is not ambiguous?

<details><summary>Answers</summary>

1. The root *S* has the children (, *S*, ), *S*. The first *S* becomes ε. The second one has again (, *S*, ), *S*, and both of these become ε. There are 8 derivations. The first step is fixed. After it, there are two variables. The first *S* must have its one step, and the second one must be replaced first and then its two children, in one of two orders. The step of the first *S* can come at 4 places among these three steps. So there are 4 × 2 = 8.

2. (a) *S* → *aSb* | *aSbb* | ε. (b) *S* → *aSb* | *A* | *B*, *A* → *aA* | *a*, *B* → *bB* | *b*. (c) *S* → *XSX* | *a*, *X* → *a* | *b*.

3. *Nothing wrong:* each rule brings as many *a* as *b*. *Nothing forgotten:* let the depth be the number of *a* minus the number of *b*. Let *w* be a non-empty word with depth 0 at the end, which begins with *a* (the other case is the same with *a* and *b* exchanged). The depth begins with 0, then 1, and it changes by 1 in each step. Take the first return to 0. The character before it is *b*. So *w* = *aubv*, and the depth in *u* alone is 0 at its end, and in *v*, too. Both are shorter, so *S* produces them by induction. The grammar is ambiguous: *abab* is *a*·ε·*b*·*ab*, and also *a*·*ba*·*b*·ε.

4. The word *iixex* has two trees: *S* ⇒ *iS* with *S* giving *ixex*, and *S* ⇒ *iSeS* with the first *S* giving *ix*. The other grammar: *S* → *M* | *U*, *M* → *iMeM* | *x*, *U* → *iS* | *iMeU*. *M* means that every *i* has its *e*. Between an *i* and its *e* there may be only a word from *M*. Otherwise, a free *i* would stand nearer to the *e*. (A word from *U* contains an *i* without *e*. The first *i* decides: it has no *e*, or it has one, and then the free one is behind it.)

5. $`S_0`$ → *S*; *S* → *XN* | *T*; *N* → *SY*; *T* → *ZT* | ε; *X* → *a*, *Y* → *b*, *Z* → *c*. All of $`S_0`$, *S*, *T* can be empty. So add *N* → *Y* and *T* → *Z*. The result: $`S_0`$ → *XN* | *ZT* | *c* | ε, *S* → *XN* | *ZT* | *c*, *N* → *SY* | *b*, *T* → *ZT* | *c*, and *X*, *Y*, *Z* as before.

6. Length 1: *X*, *X*, *Y*, *Y*. Length 2: –, *S* and *P* (from *XY*), –. Length 3: –, *N* (from *PY*, for *abb*). Length 4: *S* and *P* (from *XN*, cut after the first character). So the word is in the language.

7. *T* → *T* \* *P* | *P*, *P* → *F* ^ *P* | *F*, and the rest as before. The recursion is on the right side, so *a* ^ *a* ^ *a* is *a* ^ (*a* ^ *a*). The root *E* leads to *T*, which becomes *T* \* *P*. The left *T* gives the first *a*. The *P* becomes *F* ^ *P*, and the second *P* again *F* ^ *P*.

8. $`A_i`$ gets the rules $`A_i \to a_j`$ for all *j* from *i* to *n*, which are *n* − *i* + 1 rules. Together there are *n*(*n* + 1)/2, instead of 2*n* − 1. So the result of our construction can be larger, by a factor that grows with the size of the grammar. This is a polynomial and does not hurt much. Here, there is a much smaller normal form: one variable with the rules *S* → $`a_1`$ | ... | $`a_n`$. Our construction also keeps variables that one can no longer reach.

9. $`A_0 \to A_1A_1`$, $`A_1 \to A_2A_2`$, ..., $`A_{n-1} \to A_nA_n`$, $`A_n \to a`$. The only word has $`2^n`$ characters. The grammar has *n* + 1 rules.

10. Suppose that some word in the language has more than $`2^{v-1}`$ characters. Its tree is binary, apart from the last steps *A* → *a*. A path with *k* variables on it from the root to a leaf passes *k* − 1 rules of the form *A* → *BC*. If each path had at most *v* variables, there would be at most $`2^{v-1}`$ leaves, because the number of variables at most doubles from one level to the next. So some path has more than *v* variables, and by the pigeonhole principle, some variable *A* appears on it twice. The upper *A* produces *xyz*, where *y* is the word of the lower *A*. Here *x* and *z* are not both empty, because between the two, there is at least one rule *A* → *BC*, and the other child produces at least one character. So one can replace the lower tree by a copy of the upper one, as often as one likes. Each time, the word gets longer. So the language is infinite. (The condition on the variables was not even needed.)

11. *Reversal:* write each right side backward. By induction on the size of the tree, *A* produces *w* in the old grammar if and only if it produces the reverse of *w* in the new one: a tree of the new grammar is a mirror image of an old one. *Homomorphism h:* rename the variables so that none is a character of the new alphabet. Then replace each character *a* in each rule by the word *h*(*a*). A tree of *w* becomes a tree of *h*(*w*), and each tree of the new grammar comes from one of the old grammar, because the rules correspond to each other. Two old rules may become the same new one. Then choose one of them.

12. $`c_0 = 1`$, for ε. A word with *n* + 1 pairs has the form (*u*)*v*, where *u* has *i* pairs and *v* has *n* − *i*, for some *i* from 0 to *n*. For a fixed *i*, there are $`c_i \times c_{n-i}`$ choices. The sum counts each word once, because *u* and *v* are fixed by the word. This is step 4 of Theorem 9.4. With an ambiguous grammar, some words would be counted twice. The numbers are 1, 1, 2, 5, 14, 42, so $`c_5`$ = 42. (They are called Catalan numbers.)

If you missed question 1, reread Section 9.2; for 2, 9.1; for 3 and 12, 9.3; for 4 and 7, 9.4; for 5, 8, 9, and 10, 9.5; for 6, 9.6; and for 11, 9.7.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| context-free grammar | 上下文無關文法 | normal form | 正規形式 |
| variable | 變數 | dynamic programming | 動態規劃 |
| derivation | 推導 | expression | 運算式 |
| parse tree | 剖析樹 | nested | 巢狀的 |
| ambiguous | 有歧義的 | parser | 剖析器 |

## References

1. Tim Bray (editor), ["The JavaScript Object Notation (JSON) Data Interchange Format"](https://www.rfc-editor.org/rfc/rfc8259), RFC 8259, 2017.
2. Michael Sipser, *Introduction to the Theory of Computation*, 3rd edition, Cengage, 2013, Chapter 2.
3. Rohit J. Parikh, "On Context-Free Languages", *Journal of the ACM* 13(4), 1966, pp. 570–581. [doi:10.1145/321356.321364](https://doi.org/10.1145/321356.321364).
4. Noam Chomsky, "Three Models for the Description of Language", *IRE Transactions on Information Theory* 2(3), 1956, pp. 113–124. [doi:10.1109/TIT.1956.1056813](https://doi.org/10.1109/TIT.1956.1056813).
5. Noam Chomsky, "On Certain Formal Properties of Grammars", *Information and Control* 2(2), 1959, pp. 137–167. [doi:10.1016/S0019-9958(59)90362-6](https://doi.org/10.1016/S0019-9958%2859%2990362-6).
6. John W. Backus and others, "Report on the Algorithmic Language ALGOL 60", *Communications of the ACM* 3(5), 1960, pp. 299–311. [doi:10.1145/367236.367262](https://doi.org/10.1145/367236.367262).
7. Seymour Ginsburg and H. Gordon Rice, "Two Families of Languages Related to ALGOL", *Journal of the ACM* 9(3), 1962, pp. 350–371. [doi:10.1145/321127.321132](https://doi.org/10.1145/321127.321132).
8. Python Software Foundation, ["Full Grammar specification"](https://docs.python.org/3/reference/grammar.html), and Guido van Rossum, Pablo Galindo, and Lysandros Nikolaou, ["PEP 617 – New PEG parser for CPython"](https://peps.python.org/pep-0617/), 2020.
9. Daniel H. Younger, "Recognition and Parsing of Context-Free Languages in Time *n*³", *Information and Control* 10(2), 1967, pp. 189–208. [doi:10.1016/S0019-9958(67)80007-X](https://doi.org/10.1016/S0019-9958%2867%2980007-X).
10. Jay Earley, "An Efficient Context-Free Parsing Algorithm", *Communications of the ACM* 13(2), 1970, pp. 94–102. [doi:10.1145/362007.362035](https://doi.org/10.1145/362007.362035).
11. Leslie G. Valiant, "General Context-Free Recognition in Less than Cubic Time", *Journal of Computer and System Sciences* 10(2), 1975, pp. 308–315. [doi:10.1016/S0022-0000(75)80046-8](https://doi.org/10.1016/S0022-0000%2875%2980046-8).
12. Lillian Lee, "Fast Context-Free Grammar Parsing Requires Fast Boolean Matrix Multiplication", *Journal of the ACM* 49(1), 2002, pp. 1–15. [doi:10.1145/505241.505242](https://doi.org/10.1145/505241.505242).
13. Eric P. Nawrocki and Sean R. Eddy, "Infernal 1.1: 100-fold Faster RNA Homology Searches", *Bioinformatics* 29(22), 2013, pp. 2933–2935. [doi:10.1093/bioinformatics/btt509](https://doi.org/10.1093/bioinformatics/btt509).
14. Sheila A. Greibach, "A New Normal-Form Theorem for Context-Free Phrase Structure Grammars", *Journal of the ACM* 12(1), 1965, pp. 42–52. [doi:10.1145/321250.321254](https://doi.org/10.1145/321250.321254).
15. Alfred V. Aho, Monica S. Lam, Ravi Sethi, and Jeffrey D. Ullman, *Compilers: Principles, Techniques, and Tools*, 2nd edition, Addison-Wesley, 2006, Chapter 4.
