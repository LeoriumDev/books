# Chapter 11. Parsers in practice

A compiler reads a file with 10,000 lines. With the table of Chapter 9, this would take a number of steps like *n*³, and for *n* = 300,000 characters this is hopeless. Many real parsers read the file once, from left to right, and never go back. They work in linear time.

What is the price? The grammar must be nice enough, so that one look at the next character always tells the parser what to do. In this chapter, you will see two ways to use this. The first one builds the parse tree from the top down. It is so simple that you can write such a parser by hand in an hour. The second one builds the tree from the bottom up. It is stronger, and it rests on a surprising theorem: everything that its stack can contain is a *regular* language.

By the end of the chapter you should be able to:

- write a parser by hand, with one function for each variable;
- decide whether a grammar is nice enough for this;
- run a parser from the bottom up, and explain where its table comes from;
- explain what a conflict is, and how tools handle it;
- prove that some context-free languages cannot be recognized without guessing.

You need Chapters 5, 9, and 10. In this chapter, we always assume that a grammar has no useless variables: each one can produce some word, and each one can be reached from the start variable. (Remove the ones that produce no word first, by marking as in Theorem 9.8, and then the ones that cannot be reached. We leave out grammars that produce no word at all.) The sign ⊣ stands for the end of the input.

## 11.1 One function for each variable

Here is the grammar for sums and products from Section 9.4:

```math
E \to E + T \mid T \qquad T \to T * F \mid F \qquad F \to (E) \mid a
```

Read it as a description of lists. An *E* is one *T* or more, with plus signs between them. A *T* is one *F* or more, with signs \* between them. An *F* is a number or an *E* in parentheses. Now write one function for each variable. This is the calculator of the lab. It works with numbers instead of *a*, and it also knows the minus sign:

```c
/* One function for each variable. next is the next character. ok becomes 0 at the first mistake. */
static const char *next;
static int ok;
static long expression(void);

static long factor(void) {
    long v = 0;
    if (*next == '(') {
        next++;
        v = expression();
        if (*next == ')') next++; else ok = 0;
    } else if (*next >= '0' && *next <= '9')
        while (*next >= '0' && *next <= '9') v = 10 * v + (*next++ - '0');
    else ok = 0;
    return v;
}
static long term(void) {
    long v = factor();
    while (ok && *next == '*') { next++; v *= factor(); }
    return v;
}
static long expression(void) {
    long v = term();
    while (ok && (*next == '+' || *next == '-')) {
        if (*next++ == '+') v += term(); else v -= term();
    }
    return v;
}
int calc(const char *text, long *value) {
    next = text;
    ok = 1;
    *value = expression();
    return ok && *next == '\0';
}
```

This is a complete parser. Because the function `expression` calls `term`, `term` calls `factor`, and `factor` can call `expression` again, the method is called **recursive descent**. The parse tree is never stored. It is the tree of the function calls:

```text
expression sees '2'
  term sees '2'
    factor sees '2'
    factor returns 2
  term returns 2
  term sees '3'
    factor sees '3'
    factor returns 3
    factor sees '4'
    factor returns 4
  term returns 12
expression returns 14
14

```

Notice that `term` returns 12, *before* the addition is made. So 3 \* 4 is calculated first, as it should be. The grammar decided this, not a rule about "stronger" signs.

The calls form a stack. So this program works much like a pushdown automaton, the top-down machine of Theorem 10.3. (Section 11.2 gives the grammar that fits exactly.) But where are the guesses? There are none. In `factor`, the program looks at the next character. If it is "(", only *F* → (*E*) is possible. In `term`, the loop goes on exactly if the next character is \*. When is such a decision always possible?

### Check yourself

1. How does `calc` notice that something is wrong with the text 2+?
2. In `calc`, what would go wrong without the test for `'\0'` at the end?

<details><summary>Answers</summary>

1. After +, `term` calls `factor`. The next character is `'\0'`, which is neither "(" nor a digit. So `ok` becomes 0.
2. The text 2) would be accepted. The parser reads the 2 and stops at the parenthesis, because no loop wants it.

</details>

## 11.2 When one look is enough

<div class="thm" id="thm-11-1" data-status="definition" data-uses="9.1">

**Definition 11.1 (FIRST, FOLLOW).** Let α be a row of variables and characters of a grammar. FIRST(α) is the set of all characters with which a word that α produces can begin. For a variable *A*, FOLLOW(*A*) is the set of all characters that can stand directly behind *A* in a row that has a derivation from *S*⊣. (So ⊣ can be in this set.)

</div>

<div class="thm" id="thm-11-2" data-status="proved" data-uses="9.8 11.1 3.1">

**Theorem 11.2 (how to find the sets).** Start with empty sets, and put ⊣ into FOLLOW(*S*). Repeat the following for every rule *A* → $`X_1 \ldots X_k`$ and every *i*, until nothing changes.

(1) If $`X_1, \ldots, X_{i-1}`$ can all produce ε, add FIRST($`X_i`$) to FIRST(*A*). (If $`X_i`$ is a character *c*, then FIRST($`X_i`$) = {*c*}.) FIRST of a row of symbols is found in the same way.

(2) If $`X_i`$ is a variable, add FIRST($`X_{i+1} \ldots X_k`$) to FOLLOW($`X_i`$). If $`X_{i+1}, \ldots, X_k`$ can all produce ε, add FOLLOW(*A*), too.

At the end, the sets are the ones of Definition 11.1.

</div>
<div class="proof">

*Idea.* This is marking again. Every rule tells the truth, and by induction nothing is missing.

1. *Only right characters.* For (1): if a word from $`X_i`$ begins with *c*, then *A* can produce a word that begins with *c*, because the symbols before $`X_i`$ can become ε, and the ones after it can become some words. For (2): *A* can be reached, so some row γ*A*δ has a derivation from *S*⊣. The rule gives $`\gamma X_1 \ldots X_k \delta`$. A first character of a word from $`X_{i+1} \ldots X_k`$ can come to stand directly behind $`X_i`$. If all of these symbols become ε, whatever can stand behind *A* can stand behind $`X_i`$.
2. *FIRST is complete.* Let *A* produce a word that begins with *c*, and take a parse tree. We use induction on its number of variables. Let *A* → $`X_1 \ldots X_k`$ be the rule at the root, and let *c* come from $`X_i`$. Then the symbols before it produced ε. If $`X_i`$ is a variable, *c* is in FIRST($`X_i`$) at the end, by the hypothesis. So rule (1) has added it to FIRST(*A*).
3. *FOLLOW is complete.* Let *c* stand directly behind *B* in a row with a derivation from *S*⊣. We use induction on the number of steps. Without a step, *B* = *S* and *c* = ⊣. Otherwise, look at the step that brought this *B* into the row, by a rule *A* → α*B*β. Behind *B* came β, and behind it whatever stood behind *A*. If *c* comes from β, it is in FIRST(β), and rule (2) has added it. Otherwise, β has produced ε, and *c* comes from what stood behind *A*. If the symbol there was the character *c* itself, then *c* stood behind *A* in an earlier row. If there were variables, let them take their steps first, which changes nothing for *A*. So *c* can stand directly behind *A* in a row with a shorter derivation, one without the step that replaced *A*. By the hypothesis, *c* is in FOLLOW(*A*), and rule (2) has added it.

</div>

Which characters speak for a rule *A* → α? First, those in FIRST(α). But α may also become empty. Then the next character is one that follows *A*.

<div class="thm" id="thm-11-3" data-status="definition" data-uses="11.1">

**Definition 11.3 (LL(1)).** For a rule *A* → α, let SELECT(*A* → α) be FIRST(α) and, if α can produce ε, also FOLLOW(*A*). A grammar is **LL(1)** if for each variable *A*, the sets SELECT of any two different rules for *A* have no common character.

</div>

The first L means that the input is read from left to right. The second L stands for the leftmost derivation, and the 1 for one character of looking ahead.

Our grammar for expressions is *not* LL(1): *E* → *E* + *T* and *E* → *T* both can begin with *a* and with "(". Every rule such as *E* → *E* + *T*, where the variable itself comes first on the right side, makes this problem. This is called **left recursion**. (Question 6 proves it.) A function `E` that began by calling `E` would never return. We can rewrite the grammar with variables for "the rest of the list":

```math
E \to T\,R \qquad R \to +\,T\,R \mid \varepsilon \qquad T \to F\,Q \qquad Q \to *\,F\,Q \mid \varepsilon \qquad F \to (E) \mid a
```

**Table 11.1** The sets for this grammar. No two rules for the same variable share a character.

| rule | SELECT | why |
|---|---|---|
| *E* → *TR* | ( *a* | first characters of *T* |
| *R* → +*TR* | + | |
| *R* → ε | ) ⊣ | what can follow an *E* |
| *T* → *FQ* | ( *a* | first characters of *F* |
| *Q* → \**FQ* | \* | |
| *Q* → ε | + ) ⊣ | what can follow a *T* |
| *F* → (*E*) | ( | |
| *F* → *a* | *a* | |

<figure>
<img src="../figures/fig11-6.svg" width="680" alt="Thirteen stacks of the top-down machine for a+a, from left to right. The first one contains E and the end sign, the last one only the end sign.">
<figcaption><b>Figure 11.1</b> The stack for <i>a</i>+<i>a</i>, with the top at the upper end. Above each stack is the next character. Together with the top symbol, it decides the next move.</figcaption>
</figure>

Now the loops in the program are explained. The loop in `term` goes on when it sees \*, the SELECT of *Q* → \**FQ*. But the new grammar has a price: in its trees, *a* + *a* + *a* looks like *a* + (*a* + *a*). The program gets the right order back, because the loop calculates while it reads.

<div class="thm" id="thm-11-4" data-status="proved" data-uses="9.2 9.3">

**Theorem 11.4 (trees are small).** For every grammar that is not ambiguous, there is a constant *c* such that each parse tree of a word with *n* characters, with the start variable at its root, contains at most *c* × (*n* + 1) variables.

</div>
<div class="proof">

*Idea.* If a variable came back without new characters, one could leave out the part between, and the word would have two trees.

1. *No return without characters.* Suppose that on a path of a tree, a variable *A* stands above another *A*, and both produce the *same* word. Replace the upper subtree by the lower one. This is a different, smaller tree of the same word. So the grammar would be ambiguous. This is not possible.
2. *Parts that produce ε.* In such a subtree, all variables produce the same word, ε. By step 1, no path contains a variable twice. So with *v* variables in the grammar, the height is limited, and so is the number of nodes, by some constant *K* that depends only on the grammar.
3. *Variables that produce at least one character.* Call a node *full* if its word is not empty. Characters are full, too. Go down from a full variable as long as there is exactly one full child, and this is a variable. On this chain, all variables produce the same word, so by step 1 it contains at most *v* variables. The chain ends at a variable that has at least two full children, or whose only full child is a character. There are at most *n* − 1 variables of the first kind, because each of them splits the *n* characters into more groups, and at most *n* of the second kind. So there are at most 2*n* chains, and at most 2*nv* full variables.
4. If *b* is the largest number of symbols on a right side, each full variable has at most *b* children that produce ε, with at most *K* variables each. So the tree has at most 2*nv*(1 + *bK*) variables if *n* ≥ 1, and at most *K* if *n* = 0. Take *c* = 2*v*(1 + *bK*) + *K*.

</div>

<div class="thm" id="thm-11-5" data-status="proved" data-uses="9.3 10.3 11.3 11.4">

**Theorem 11.5 (parsing from the top down).** Let a grammar be LL(1). Let the machine of Theorem 10.3 look at the next character *c* each time a variable *A* is on top of the stack, and use the rule for *A* whose SELECT contains *c*. If there is none, it says no. Then it accepts exactly the words of the language. The grammar is not ambiguous, and for a word with *n* characters in the language, the machine makes *O*(*n*) moves.

</div>
<div class="proof">

*Idea.* Whatever rule is used in an accepting run, its SELECT contains the next character. And there is only one such rule.

1. The new machine makes only moves of the old one. So it accepts nothing wrong.
2. *Claim:* if an accepting run of the old machine uses *A* → α when *c* is the next character (or ⊣), then *c* ∈ SELECT(*A* → α). At this moment, let *x* be what has been read, *A*β<span>$</span> the stack, and *y* the rest of the input. By the proof of Theorem 10.3, *S* has a derivation of *xA*β. And because the run accepts, αβ produces *y*.
3. If the part of *y* that comes from α is not empty, it begins with *c*, so *c* ∈ FIRST(α). If it is empty, α produces ε, and β produces *y*. So *y*⊣ begins with *c*, and *c* can stand directly behind *A*. So *c* ∈ FOLLOW(*A*). In both cases, *c* ∈ SELECT(*A* → α).
4. For each *A* and *c*, there is at most one such rule. So the old machine has at most one accepting run for each word, and the new machine finds it. So it accepts every word of the language.
5. *Not ambiguous.* By the proof of Theorem 10.3, each leftmost derivation of a word gives an accepting run with the same rules in the same order. There is only one accepting run. So there is only one leftmost derivation, and by Theorem 9.3, only one tree.
6. *Time.* The run has one replace move for each variable in the tree, one compare move for each character, and two more moves. By Theorem 11.4, this is *O*(*n*).

</div>

### Check yourself

1. Calculate FIRST and FOLLOW for *S* → (*S*)*S* | ε. Is the grammar LL(1)?
2. Is *S* → *aS* | *a* LL(1)? If not, rewrite it.

<details><summary>Answers</summary>

1. FIRST(*S*) = {(}, and FOLLOW(*S*) = {), ⊣}. SELECT is {(} for the first rule and {), ⊣} for the second. So it is LL(1).
2. No, both rules begin with *a*. Take out the common beginning: *S* → *aR*, *R* → *S* | ε. Then SELECT(*R* → *S*) = {*a*} and SELECT(*R* → ε) = {⊣}.

</details>

## 11.3 From the bottom up

A top-down parser must choose a rule when it has seen only the *first* character of the part. That is early. Why not wait until the whole part has been read?

A **bottom-up** parser keeps a stack of symbols, and it has two kinds of actions. **Shift**: read the next character and put it on the stack. **Reduce**: if the right side of a rule *A* → β is on top of the stack, replace β by *A*. It accepts when only *S* is on the stack and the input is finished.

**Table 11.2** A bottom-up parser reads *a* + *a* \* *a*, with our first grammar. (Here the top of the stack is on the right.)

```text
stack    rest     action
         a+a*a    shift a
a        +a*a     reduce a to F
F        +a*a     reduce F to T
T        +a*a     reduce T to E
E        +a*a     shift +
E+       a*a      shift a
E+a      *a       reduce a to F
E+F      *a       reduce F to T
E+T      *a       shift *
E+T*     a        shift a
E+T*a             reduce a to F
E+T*F             reduce T*F to T
E+T               reduce E+T to E
E                 accept

```

Read the rows from the bottom to the top, and always write the stack and the rest together. You get *E*, *E*+*T*, *E*+*T*\**F*, *E*+*T*\**a*, *E*+*F*\**a*, and so on. This is a derivation, but in each step, the *last* variable is replaced. So it is called a **rightmost derivation**. A bottom-up parser finds a rightmost derivation backward.

<figure>
<img src="../figures/fig11-1.svg" width="680" alt="The same parse tree for a+a*a twice. On the left, the numbers show the order in which a top-down parser makes the variables: the root is number 1. On the right, the order of a bottom-up parser: the root is number 8, the last one.">
<figcaption><b>Figure 11.2</b> The same tree for <i>a</i>+<i>a</i>*<i>a</i>. The numbers show in which order the variables are found. From the top down, a parser must choose the rule for the root first. From the bottom up, it does this last, when it has seen everything.</figcaption>
</figure>

The left recursion is no problem any more. But there is a new question. In the row with the stack *E*+*T* and the rest \**a*, the parser could reduce *E*+*T* to *E*. This would be wrong. How does it know? At the end of the input, with the same stack *E*+*T*, reducing is right. So the next character helps. But is it enough, and does the parser have to look through its whole stack in each step?

### Check yourself

1. Give the rows for the word (*a*), as in Table 11.2.
2. How high is the stack for *a*+*a*+...+*a* with *E* → *E*+*a* | *a*, and how high with *E* → *a*+*E* | *a*?

<details><summary>Answers</summary>

1. The stacks are: empty, (, (*a*, (*F*, (*T*, (*E*, (*E*), *F*, *T*, *E*. The actions: shift, shift, reduce three times, shift, reduce three times, accept.
2. With the first, at most 3, because *E*+*a* is reduced at once. With the second, all letters must be shifted before the first reduction. For *n* letters, the height is 2*n* − 1. So for bottom-up parsers, left recursion is even better.

</details>

## 11.4 An automaton for the stack

The parser needs to know, for its stack α and the next character *c*: which rules could be in progress here? We write such a rule with a dot. The dot separates what is already on the stack from what is still to come.

<div class="thm" id="thm-11-6" data-status="definition" data-uses="9.1 11.1">

**Definition 11.6 (item, valid).** Add a new start variable *S'* with the rule *S'* → *S* to the grammar. An **item** [*A* → β • γ, *c*] consists of a rule *A* → βγ, a place in its right side, and a character *c* (or ⊣). The item is **valid** for a row α of symbols if there is a rightmost derivation from *S'*⊣ of a row δ*Acw*, in which *cw* contains no variables, such that α = δβ.

</div>

In words: the stack α ends with β, the first part of the right side. The parser may be in the middle of this rule. And when the rule is complete, the character *c* may come next.

There are only finitely many items. And now comes the theorem on which all these parsers rest.

<div class="thm" id="thm-11-7" data-status="proved" data-uses="5.2 11.1 11.6 3.1">

**Theorem 11.7 (valid items are found by a finite automaton).** Take an NFA whose states are the items, with the start state [*S'* → • *S*, ⊣] and these arrows:

(1) from [*A* → β • *X*γ, *c*] to [*A* → β*X* • γ, *c*] with the symbol *X*;

(2) from [*A* → β • *B*γ, *c*] to [*B* → • η, *d*] with ε, for each rule *B* → η and each *d* ∈ FIRST(γ*c*).

Then an item is valid for α if and only if some walk that reads α leads from the start state to this item.

</div>
<div class="proof">

*Idea.* An arrow (2) says: "here a new part begins", just like a step of the derivation.

1. *A walk leads only to valid items.* We use induction on the number of arrows. The start item is valid for ε: take the derivation without a step, *A* = *S'*, *c* = ⊣. For an arrow (1), use the same derivation, and α becomes α*X*.
2. For an arrow (2), let [*A* → β • *B*γ, *c*] be valid for α = δβ. So there is a rightmost derivation of δ*Acw*, and one more step gives δβ*B*γ*cw*. Because *d* ∈ FIRST(γ*c*), γ produces a word *x* such that *xc* begins with *d*. Replace the variables in γ, always the last one first, until *x* is there. All of this is a rightmost derivation. The row is δβ*Bxcw* = δβ*Bdw'* for some *w'*. So [*B* → • η, *d*] is valid for δβ = α.
3. *Each valid item is reached.* Let [*A* → β • γ, *c*] be valid for α = δβ. If a walk that reads δ leads to [*A* → • βγ, *c*], then arrows (1) for the symbols of β lead on to our item. So it is enough to show this for the dot at the beginning. We use strong induction on the number of steps in the derivation of δ*Acw*.
4. Without a step, *A* = *S'*, δ = ε, and *c* = ⊣. This is the start state. Otherwise, look at the step that brought this *A* into the row. It replaced a variable *B* in a row $`\delta_1Bc_1w_1`$ by a rule *B* → $`\beta_1A\gamma_1`$. After it, the row was $`\delta_1\beta_1A\gamma_1c_1w_1`$. Because always the last variable is replaced, the next steps changed only $`\gamma_1`$ into a word *x*, and the part before *A* stayed as it was. So δ = $`\delta_1\beta_1`$, and *cw* = $`xc_1w_1`$. So *c* ∈ FIRST($`\gamma_1c_1`$).
5. The derivation of $`\delta_1Bc_1w_1`$ is shorter. By the hypothesis, a walk that reads $`\delta_1`$ leads to [*B* → • $`\beta_1A\gamma_1`$, $`c_1`$]. Then arrows (1) read $`\beta_1`$, and an arrow (2) leads to [*A* → • βγ, *c*]. Together, the walk has read δ.

</div>

If we make all states accepting, this NFA accepts exactly the rows that can be on the stack of a parser that has made no mistake. So this set is always regular, although the language itself need not be. The subset construction turns the NFA into a DFA.

<figure>
<img src="../figures/fig11-2.svg" width="680" alt="An automaton with five states for the grammar E to E+a or a. Each state is a box with items. State 0 goes with E to state 1 and with a to state 2. State 1 goes with plus to state 3, and state 3 goes with a to state 4.">
<figcaption><b>Figure 11.3</b> The DFA for <i>E</i> → <i>E</i>+<i>a</i> | <i>a</i>. To keep it small, the next characters are left out. In the colored states, some rule is complete.</figcaption>
</figure>

The parser does not have to run this DFA again for each step. It stores the *state* for each symbol on the stack, next to it or instead of it. After a reduction by *A* → β, it removes |β| states and goes on from the state that is now on top, with the symbol *A*.

<div class="thm" id="thm-11-8" data-status="definition" data-uses="11.7">

**Definition 11.8 (LR(1)).** A state of the DFA has a **conflict** if it contains two different items [*A* → β •, *c*] and [*B* → η •, *c*] with the same *c*, or an item [*A* → β •, *c*] and an item with the dot directly before the character *c*. A grammar is **LR(1)** if no state that can be reached has a conflict.

The **LR(1) parser** looks at the state for its stack and at the next character *c*. If the state contains [*A* → β •, *c*], it reduces by *A* → β. (If the rule is *S'* → *S*, it accepts.) If the state contains an item with the dot directly before *c*, it shifts *c*. Otherwise, it says no.

</div>

The L again means "from left to right", and the R means "rightmost derivation".

<div class="thm" id="thm-11-9" data-status="proved" data-uses="9.3 11.4 11.7 11.8">

**Theorem 11.9 (the LR(1) parser is right).** For an LR(1) grammar, the LR(1) parser accepts exactly the words of its language. The grammar is not ambiguous. For a word with *n* characters in the language, the parser makes *O*(*n*) actions.

</div>
<div class="proof">

*Idea.* Follow a rightmost derivation backward. At each moment, the right action is allowed, and there is no conflict, so it is the only one.

1. *Nothing wrong.* If the parser reduces by *A* → β, a valid item says that the stack ends with β. So a reduction is a derivation step backward: the row "stack and rest" before it can be derived from the row after it. A shift does not change this row. The parser accepts only with the item [*S'* → *S* •, ⊣]. It is valid only for the stack *S*, and the next character is then ⊣. So the last row is *S*, and *S* has a derivation of the word.
2. *Nothing forgotten.* Let *w* be a word of the language. Take any rightmost derivation from *S'*⊣ to *w*⊣. We show that the parser goes through its rows backward. *Claim:* when "stack and rest" is a row of the derivation, and the step that produced this row was δ*Acw'* ⇒ δβ*cw'*, then the stack α is a beginning of δβ.
3. At first, the stack is empty, so the claim is true. Now let the claim be true for some row. *Case 1: α is shorter than δβ.* The next symbol of δβ after α belongs to the rest, so it is a character *e*. The item [*A* → β •, *c*] is valid for δβ. By Theorem 11.7, some walk reads δβ and ends in it. After it has read α, and possibly some arrows with ε, it uses an arrow (1) with *e*. So the state for α contains an item with the dot directly before *e*. There is no conflict, so the parser shifts *e*. The claim is still true.
4. *Case 2: α = δβ.* The state contains [*A* → β •, *c*], and *c* is the next character. There is no conflict, so the parser reduces by *A* → β. The stack is δ*A*, and "stack and rest" is the row before. This row was produced by an earlier step, which replaced some variable by β'. Behind β', there are only characters. So the last variable in the row, *A*, is within the part up to the end of β'. So δ*A* is a beginning of this part, and the claim is true again. (If the row before is *S'*⊣, the rule was *S'* → *S*, and the parser accepts.)
5. So the parser accepts *w*. Its actions are fixed by *w*, and they give back the rules of the derivation. So there is only one rightmost derivation. As in Theorem 9.3, rightmost derivations and trees correspond to each other. So the grammar is not ambiguous.
6. There is one shift for each character, and one reduction for each variable of the tree. By Theorem 11.4, these are *O*(*n*) actions.

</div>

**Table 11.3** The size of the tables for some grammars, counted by a program (without the empty set of items). The column in the middle belongs to the DFA whose items have no next character.

| grammar | states without the next character | LR(1) states | LL(1)? | LR(1)? |
|---|---|---|---|---|
| *E* → *E*+*a* \| *a* | 5 | 5 | no | yes |
| *S* → (*S*)*S* \| ε | 6 | 10 | yes | yes |
| *E*, *T*, *F* with + and \* | 12 | 22 | no | yes |
| *S* → *aSa* \| *bSb* \| *c* | 9 | 23 | yes | yes |
| *S* → *aSa* \| *bSb* \| ε | 8 | 20 | no | no |
| *E* → *E*+*E* \| *a* | 5 | 5 | no | no |

The numbers for LR(1) are larger. For a complete programming language, this was a problem when computers were small. In 1969, Frank DeRemer proposed in his doctoral thesis to take the smaller DFA and to calculate the next characters afterward [16]. This method is called **LALR(1)**, and it has as many states as the column in the middle shows. It is a bit weaker than LR(1): it has conflicts for some grammars that are LR(1) (question 11).

### Check yourself

1. In Figure 11.3, which state belongs to the stack *E*+? What will the parser do there if the next character is +?
2. Why is an LR(1) parser a deterministic pushdown automaton?

<details><summary>Answers</summary>

1. State 3. The only item wants an *a*. So the parser says no. It finds the mistake as soon as possible.
2. It has a stack of states, and in each situation at most one action. It reads the next character early and keeps it in its state. A reduction takes several symbols, but at most a fixed number. So one can do it with a fixed number of extra states.

</details>

## 11.5 When there is a conflict

Take the ambiguous grammar *E* → *E*+*E* | *a*. By Theorem 11.9, it cannot be LR(1). Where does the parser notice this?

<figure>
<img src="../figures/fig11-3.svg" width="680" alt="A conflict for the grammar E to E+E or a. The stack contains E+E, and the next character is plus. The parser can reduce, which means that the left plus is calculated first, or shift, which means that the right plus is calculated first.">
<figcaption><b>Figure 11.4</b> The conflict in a state of <i>E</i> → <i>E</i>+<i>E</i> | <i>a</i>. Both actions lead to a parse tree, but to different ones.</figcaption>
</figure>

The choice in this conflict has a meaning: reduce, and + is calculated from the left. Shift, and it is calculated from the right. So one can also use the conflict. Parser generators such as Bison let you write a list of signs, from weak to strong, each with "from the left" or "from the right". The tool then compares the sign in the rule with the next sign and chooses. The grammar stays short and ambiguous, and the table has no conflict any more. The famous **dangling else** is treated in the same way: for "if (*c*) if (*d*) *x*; else *y*;", the parser must choose at `else` whether to shift it or to reduce the inner `if` first. By default, Bison shifts [1]. This connects the `else` to the nearest `if`, and that is the rule of C.

But be careful. If you did not expect a conflict, it is a warning: your grammar may give some word two trees, or it is not simple enough for this method. Perhaps another grammar for the same language has no conflict. A tool that silently chooses one hides this from you.

<figure>
<img src="../figures/fig11-5.svg" width="680" alt="Nested regions of grammars. Innermost LL(1), then LR(1), then not ambiguous, then all context-free grammars, with an example in each region.">
<figcaption><b>Figure 11.5</b> A map of grammars, with an example in each region that does not belong to the next smaller one. (That every LL(1) grammar is LR(1) is a known theorem [2]. We do not prove it here.)</figcaption>
</figure>

### Check yourself

1. In Figure 11.4, which action must a parser take if it is a minus sign instead of +, and 8 − 4 − 2 should be 2?
2. The palindromes of even length have a grammar that is not ambiguous. Why is it not LR(1)?

<details><summary>Answers</summary>

1. Reduce. Then 8 − 4 is calculated first.
2. After *aa*, with *a* as the next character, the middle could be here, so that the parser must reduce ε to *S*. Or it could come later, so that it must shift. The word *aaaa* needs the first, and *aaaaaa* the second. One character does not tell which.

</details>

## 11.6 The limits of machines that do not guess

Is it perhaps only a question of finding a better grammar? For the palindromes of even length, it is not, but we only cite this (Section 10.1). Some context-free languages have no deterministic machine at all. To prove this for one of them, we use a trick: we show that deterministic machines have a property which context-free languages in general do not have.

<div class="thm" id="thm-11-10" data-status="definition" data-uses="10.1 10.2">

**Definition 11.10 (deterministic context-free language).** In this section, a deterministic machine is a PDA that reads the word *w*⊣, with the end sign. The sign <span>$</span> is at the bottom of the stack from the beginning, and it always stays there. Each move looks at the state *q* and the top symbol *X*, and it replaces *X* by a word over the stack alphabet. For each pair (*q*, *X*), there is either one move that reads nothing, or at most one move for each character of Σ and for ⊣, but not both. There are two states *yes* and *no* without moves.

The machine **accepts** *w* if its run reads all of *w*⊣ and comes to *yes*. A language is **deterministic context-free** if such a machine accepts exactly its words.

</div>

A run can end in a wrong way: the machine can get stuck, stop too early, or go on forever without reading. All of these mean "no". But if we just exchange *yes* and *no*, a machine that gets stuck still does not accept. So first we have to repair the machine.

<div class="thm" id="thm-11-11" data-status="proved" data-uses="11.10">

**Theorem 11.11 (complement).** If *L* is deterministic context-free, then so is its complement.

</div>
<div class="proof">

*Idea.* Change the machine so that it always reads everything and always stops in *yes* or *no*. Then exchange the two.

1. *Pairs that never end.* Call a pair (*q*, *X*) *hopeless* if the machine, started in *q* with only *X* on the stack, goes on forever without reading and without ever emptying the stack.
2. *Claim:* if a run goes on forever without reading from some moment on, then it comes to a hopeless pair. Look at the heights of the stack from this moment on. Take the smallest one, and a moment when it is reached. Let *q* be the state and *X* the top symbol then. From then on, the stack never gets lower, so nothing below *X* is ever seen. So the machine behaves exactly as if *X* were alone on the stack. So (*q*, *X*) is hopeless.
3. *Repair 1.* For each hopeless pair (*q*, *X*), replace its move by one that reads nothing, leaves the stack as it is, and goes to *no*. The runs that were changed did not accept before, and they do not accept now. After this, each run ends: it gets stuck, or it comes to *yes* or *no*. For a run that goes on forever would, from some moment on, read nothing, because the input is finite. It would contain no changed move, so it would be a run of the old machine, and by step 2 it would come to a hopeless pair. But the moves of hopeless pairs have been changed, a contradiction.
4. *Repair 2.* Take two copies of the machine, "before ⊣" and "after ⊣". The moves that read ⊣ lead from the first copy to the second one.
    - *First copy.* Each move into *yes* or *no* goes to a new state *rest* instead. For each pair (*q*, *X*) without a move that reads nothing, add the missing moves: one for each missing character of Σ, which reads it and goes to *rest*, and, if the move for ⊣ is missing, one that reads ⊣ and goes to *no*. All of them leave the stack as it is. The state *rest* reads all characters of Σ, and with ⊣ it goes to *no*.
    - *Second copy.* Here everything has been read. So remove all moves that read something, because they can never be used. Then, for each pair without a move, add one that reads nothing and goes to *no*.
    - If the start state is *yes* or *no*, the new machine begins in *rest*.
5. Now each run reads all of *w*⊣ and stops in *yes* or *no*. It stops in *yes* if and only if the old machine accepted: the old one came to *yes* after it had read ⊣. The runs that go through *rest*, or that use an added move, did not accept before, and they end in *no*.
6. The machine is still deterministic: for each pair, there is one move that reads nothing, or one move for each character. Now exchange *yes* and *no*. The new machine accepts exactly the words that the old one does not accept.

</div>

<figure>
<img src="../figures/fig11-4.svg" width="680" alt="Four heights of a stack over time, all without reading. First: the top symbol X is taken after some moves. Second: the machine stops and waits for a character. Third: the stack goes around at the same heights forever. Fourth: it grows forever.">
<figcaption><b>Figure 11.6</b> What can happen after a moment with <i>X</i> on top, if nothing is read. In the two colored cases, the pair of the state and <i>X</i> is hopeless.</figcaption>
</figure>

Now the trick. Let *K* be the set of all words over {*a*, *b*, *c*} that do *not* have the form $`a^nb^nc^n`$. By question 7 of Chapter 10, *K* is context-free. If it were deterministic, then its complement would be deterministic, too. But each deterministic context-free language is context-free: a PDA as in Definition 10.1 first puts <span>$</span> on the stack, and it *guesses* where the end is. A move that reads ⊣ becomes a move that reads nothing and leads to a second copy without reading moves, and only *yes* in this copy is accepting. So the complement would be context-free. But it is the set of all $`a^nb^nc^n`$. By Theorem 10.6, it is not context-free. So *K* is context-free, but no deterministic machine recognizes it. A machine for *K* must guess: "I will prove that there are not as many *a* as *b*", or "not as many *b* as *c*".

For finite automata, guessing could always be removed. For machines with a stack, it cannot. For Turing machines, it can, as we will see in Chapter 12. Is this always possible with only a polynomial price in time? This is the question P = NP, and Chapter 20 is about it.

How far do the methods of this chapter reach? Exactly as far as machines that do not guess.

<div class="thm" id="thm-11-12" data-status="cited" data-uses="11.8 11.10">

**Theorem 11.12 (Knuth).** A language that is not empty is deterministic context-free if and only if it is the language of an LR(1) grammar. (Donald Knuth proved this in 1965 [3]. The end sign ⊣ belongs to the machine, as in Definition 11.10.)

</div>

### Check yourself

1. Why is it not enough to exchange *yes* and *no* in the proof?
2. Are the palindromes with a middle sign, such as *abcba* with *c* only in the middle, deterministic context-free?

<details><summary>Answers</summary>

1. A machine that gets stuck or goes on forever accepts neither before nor after the exchange. So these words would be missing in the complement.
2. Yes. The *c* tells the machine where the middle is. The grammar *S* → *aSa* | *bSb* | *c* is LL(1), see Table 11.3.

</details>

## From idea to use

**The theory.** Knuth's paper of 1965 introduced LR(*k*) grammars [3]. In 1968, Philip Lewis and Richard Stearns studied the LL(*k*) grammars [4]. DeRemer's smaller tables [5] made LR parsing practical.

**Parser generators.** Stephen Johnson wrote Yacc at Bell Laboratories in the 1970s [6]. It reads a grammar with pieces of C code and writes an LALR(1) parser. Its successor Bison still builds LALR(1) tables by default [1]. The database system PostgreSQL uses Bison for its SQL grammar [7].

**Back to writing by hand.** Some important compilers have moved in the other direction. GCC replaced its generated C++ parser by one with recursive descent, written by hand, in version 3.4 in 2004 [8]. Clang uses recursive descent, too. Its authors say that this makes the code easy to understand, and that it helps with the special rules of C and C++ and with good messages about mistakes [9]. The compiler for Go changed from a parser generated by Yacc to one written by hand in version 1.6, in 2016 [10]. For expressions, such parsers often use a loop with a table of strengths. Vaughan Pratt described such a method in 1973 [11].

**Another reading of "or".** In 2004, Bryan Ford proposed grammars in which *A* → α / β means "try α first, and β only if α fails" [12]. Such grammars are never ambiguous, by definition. With a table for results, they need linear time, as Ford shows. Python 3.9 changed from an LL(1) parser to one of this kind in 2020. The reasons are written down in PEP 617: some rules of Python were not really LL(1), and the old grammar needed tricks to hide this [13].

**Theory for deterministic machines.** Can a program decide whether two deterministic pushdown automata accept the same language? Seymour Ginsburg and Sheila Greibach studied these languages in 1966 [17], and the question stayed open for about 30 years. Géraud Sénizergues proved in 1997 that the answer is yes. The full version of his proof appeared in 2001 and has 166 pages [14].

**What is not used.** The full LR(1) tables are rarely used. Bison offers them as an option, but its default is LALR(1) [1]. The LR(*k*) method with *k* > 1 is mainly theory, because the tables grow quickly with *k*.

## Summary

- Recursive descent has one function for each variable. It works if the next character always decides which rule to use. Such grammars are called LL(1).
- FIRST and FOLLOW are found by marking.
- A bottom-up parser shifts characters and reduces right sides. It finds a rightmost derivation backward.
- The possible stacks of such a parser form a regular language. Its DFA is the table of the LR(1) parser.
- A conflict means that two actions are possible. Every ambiguous grammar has one. Rules for the strength of signs can solve it.
- LL(1) and LR(1) grammars are not ambiguous, and their parsers need linear time.
- The deterministic context-free languages are closed under complement. So some context-free languages cannot be recognized without guessing.

This chapter leaves out how the LALR tables are calculated, how a parser goes on after a mistake to find more mistakes, and how it builds a tree for later phases. A book on compilers covers these topics, for example [15].

## Lab 11: Two parsers

**Goal.** Write a parser by hand, and then a program that writes parsers. **Time:** about 5 hours. You can stop after Part 3 and still have a complete exercise. **Files:** [lab-11.zip](https://leorium.com/toc/downloads/lab-11.zip). Unpack it, and open a terminal in its folder.

```bash
sh run.sh
```

**Part 1. Predictions (10 minutes).** Fill in `predict.h`.

**Part 2. A calculator (45 minutes).** Write `calc` with recursive descent. The test compares it with 3,000 random expressions and 21 wrong texts. (Section 11.1 contains a solution. So write it without looking, or add something new, such as division.)

**Part 3. FIRST and FOLLOW (60 minutes).** Write `find_sets` and `is_ll1`.

**Part 4. The LR(1) table (2 hours).** Write `build`. A state is a set of items. First write a function that adds all items that one can reach by the arrows (2) of Theorem 11.7. Then begin with the state of [*S'* → • *S*, ⊣], and for each state and each symbol, move the dot. If the result is a set that you have already, use its number. The test has 19 grammars. For the 11 that are LR(1), it knows the correct number of states.

**Part 5. The parser (30 minutes).** Write `parse`. It is short: all the knowledge is in the table.

**Questions to answer afterward.** (a) Replace the loops in `term` and `expression` by recursion, as in the grammar with *R* and *Q*. What is the value of 8-4-2 now, if you calculate while the functions return? (b) The grammar *L* → *LxC* | ε, *C* → *aC* | ε is LR(1), but not LL(1). Which two rules disagree? (c) Your program `parse` finds a mistake after reading as few characters as possible. Why is this useful for a programmer who uses a compiler?

<details><summary>Solution and answers (open after trying)</summary>

The calculator is printed in Section 11.1.

```c
static int changed;
static void set(char *x) { if (!*x) *x = changed = 1; }

/* Add the first characters of the n symbols to the set to. Return 1 if all of them can be empty. */
static int first_of(const Sets *s, int n, const int *x, char *to) {
    for (int k = 0; k < n; k++) {
        if (!IS_VAR(x[k])) { set(&to[x[k]]); return 0; }
        const int v = x[k] - 128;
        for (int c = 0; c < 128; c++) if (s->first[v][c]) set(&to[c]);
        if (!s->null[v]) return 0;
    }
    return 1;
}
void find_sets(const Grammar *g, Sets *s) {
    memset(s, 0, sizeof *s);
    s->follow[0][0] = 1;                            /* the end comes after the start variable */
    do {
        changed = 0;
        for (int i = 0; i < g->rules; i++) {
            const Rule *r = &g->r[i];
            const int a = r->left - 128;
            if (first_of(s, r->n, r->right, s->first[a])) set(&s->null[a]);
            for (int k = 0; k < r->n; k++) {
                if (!IS_VAR(r->right[k])) continue;
                char *f = s->follow[r->right[k] - 128];
                if (first_of(s, r->n - k - 1, r->right + k + 1, f))
                    for (int c = 0; c < 128; c++) if (s->follow[a][c]) set(&f[c]);
            }
        }
    } while (changed);
}
int is_ll1(const Grammar *g) {
    static Sets s;
    static char used[MAXV][128];
    find_sets(g, &s);
    memset(used, 0, sizeof used);
    for (int i = 0; i < g->rules; i++) {
        const int a = g->r[i].left - 128;
        char select[128] = { 0 };
        if (first_of(&s, g->r[i].n, g->r[i].right, select))
            for (int c = 0; c < 128; c++) select[c] |= s.follow[a][c];
        for (int c = 0; c < 128; c++) {
            if (select[c] && used[a][c]) return 0;
            used[a][c] |= select[c];
        }
    }
    return 1;
}
```

```c
/* has[r][d][c] = 1: the item "rule r, with the dot before symbol d, and then the character c" is in the set.
   Rule number g->rules is the extra rule: start -> V(0). */
typedef struct { char has[MAXR + 1][MAXK + 1][128]; } Items;

static void close_items(const Grammar *g, const Sets *s, Items *q) {
    do {
        changed = 0;
        for (int r = 0; r <= g->rules; r++)
            for (int d = 0; d < g->r[r].n; d++) {
                const int b = g->r[r].right[d];
                if (!IS_VAR(b)) continue;
                for (int c = 0; c < 128; c++) {
                    if (!q->has[r][d][c]) continue;
                    char after[128] = { 0 };        /* what can come after the variable b here? */
                    if (first_of(s, g->r[r].n - d - 1, &g->r[r].right[d + 1], after)) after[c] = 1;
                    changed = 0;
                    for (int t = 0; t < g->rules; t++)
                        if (g->r[t].left == b)
                            for (int e = 0; e < 128; e++) if (after[e]) set(&q->has[t][0][e]);
                    if (changed) goto again;        /* the set has grown: look at all items again */
                }
            }
        again:;
    } while (changed);
}
int build(const Grammar *grammar, Table *t) {
    static Items state[MAXS], n;
    static Grammar g;
    static Sets s;
    g = *grammar;
    g.r[g.rules] = (Rule){ .left = 0, .n = 1, .right = { V(0) } };
    find_sets(&g, &s);
    memset(t, 0, sizeof *t);
    memset(&state[0], 0, sizeof state[0]);
    state[0].has[g.rules][0][0] = 1;
    close_items(&g, &s, &state[0]);
    t->states = 1;
    for (int q = 0; q < t->states; q++) {
        for (int x = 1; x < 128 + g.vars; x++) {    /* move the dot over x */
            int any = 0;
            memset(&n, 0, sizeof n);
            for (int r = 0; r <= g.rules; r++)
                for (int d = 0; d < g.r[r].n; d++)
                    if (g.r[r].right[d] == x)
                        for (int c = 0; c < 128; c++) if (state[q].has[r][d][c]) n.has[r][d + 1][c] = 1, any = 1;
            if (!any) continue;
            close_items(&g, &s, &n);
            int k = 0;
            while (k < t->states && memcmp(&state[k], &n, sizeof n) != 0) k++;
            if (k == t->states) { if (k == MAXS) return 0; state[t->states++] = n; }
            t->act[q][x] = (short)(SHIFT + k);
        }
        for (int r = 0; r <= g.rules; r++)          /* the dot is at the end */
            for (int c = 0; c < 128; c++)
                if (state[q].has[r][g.r[r].n][c]) {
                    if (t->act[q][c]) return 0;     /* a conflict */
                    t->act[q][c] = (short)(r == g.rules ? ACCEPT : REDUCE + r);
                }
    }
    return 1;
}
```

```c
int parse(const Grammar *g, const Table *t, const char *w) {
    int stack[5000], top = 0, reductions = 0;       /* the stack contains states */
    stack[0] = 0;
    for (;;) {
        const int a = *w > 0 || *w == 0 ? t->act[stack[top]][(int)*w] : 0;
        if (a == ACCEPT) return reductions;
        if (a == 0 || top == 4999) return -1;
        if (a >= REDUCE) {
            const Rule *r = &g->r[a - REDUCE];
            top -= r->n;
            const int to = t->act[stack[top]][r->left] - SHIFT;
            stack[++top] = to;
            reductions++;
        } else { stack[++top] = a - SHIFT; w++; }
    }
}
```

The predictions are 7, 3, 7, and 0.

(a) It is 8 − (4 − 2) = 6. To repair it, give the value so far to the function as a parameter. (b) *L* → *LxC* and *L* → ε. If the next character is *x*, both are possible: *x* is a first character of *LxC*, because *L* can be empty, and *x* can follow *L*. (c) The message can point to the exact place. If the parser went on for a while, the place of the message would be far from the mistake.

</details>

## Quiz 11

Allow 90 minutes, on paper. Questions 3, 5, and 11 use standard examples, which are also in the textbook [15].

1. Calculate FIRST, FOLLOW, and SELECT for *S* → *AB*, *A* → *aA* | ε, *B* → *bB* | *c*. Is the grammar LL(1)?

2. Which of these grammars are LL(1)? Rewrite the others so that they are, for the same language. (a) *S* → *aSb* | ε. (b) *S* → *Sa* | *b*. (c) *S* → *abS* | *ac*.

3. Write down all rows of the bottom-up parser for *a*+*a*+*a* with *E* → *E*+*a* | *a*, as in Table 11.2. Which states of Figure 11.3 are on the stack after *E*+*a*?

4. Write a function in C with recursive descent that checks whether a text has the form of the first grammar in Section 9.1, *S* → (*S*)*S* | ε. Which call can be replaced by a loop?

5. For *S* → *iS* | *iSeS* | *x*, find a stack and a next character with a conflict. What does each action mean?

6. A grammar has **left recursion** if some variable *A* has a derivation with at least one step to a row that begins with *A*. Prove that an LL(1) grammar without useless variables has no left recursion. (First assume that no variable can produce ε. Then prove it without this assumption.)

7. Prove that the deterministic context-free languages are closed under intersection with regular languages, but not under intersection with each other, and not under union.

8. For each grammar in Table 11.3 that is not LR(1), say whether its *language* is deterministic context-free.

9. Prove that *S* → *aSa* | *bSb* | ε is not ambiguous, but not LR(1).

10. Give a regular expression for all rows that can be on the stack of a parser for *S* → (*S*)*S* | ε that has made no mistake. *Hint:* draw the DFA without next characters.

11. The grammar *S* → *aAd* | *bBd* | *aBe* | *bAe*, *A* → *c*, *B* → *c* is LR(1). Show that it has a conflict if one puts together all states that differ only in the next characters, as LALR(1) does.

12. Give a method that finds all hopeless pairs of a deterministic machine in polynomial time. *Hint:* collect the pairs that are *not* hopeless.

<details><summary>Answers</summary>

1. FIRST(*B*) = {*b*, *c*}, FIRST(*A*) = {*a*}, FIRST(*S*) = {*a*, *b*, *c*}. FOLLOW(*S*) = {⊣}, FOLLOW(*A*) = {*b*, *c*}, FOLLOW(*B*) = {⊣}. SELECT: *S* → *AB*: *a*, *b*, *c*. *A* → *aA*: *a*. *A* → ε: *b*, *c*. *B* → *bB*: *b*. *B* → *c*: *c*. It is LL(1).

2. (a) Yes: the sets are {*a*} and {*b*, ⊣}. (b) No: both rules can begin with *b*. The language is *ba*\*. Take *S* → *bR*, *R* → *aR* | ε. (c) No: both begin with *a*. Take *S* → *aR*, *R* → *bS* | *c*.

3. Stack and rest: empty, *a*+*a*+*a*: shift. *a*, +*a*+*a*: reduce to *E*. *E*, +*a*+*a*: shift. *E*+, *a*+*a*: shift. *E*+*a*, +*a*: reduce. *E*, +*a*: shift. *E*+, *a*: shift. *E*+*a*, empty: reduce. *E*: accept. On the stack are the states 0, 1, 3, 4.

4. The caller is `int check(const char *t) { next = t; ok = 1; s(); return ok && *next == '\0'; }`. Without its last test, the text ")" would be accepted. The function is `void s(void) { while (*next == '(') { next++; s(); if (*next == ')') next++; else { ok = 0; return; } } }`. The second *S* in (*S*)*S* is the last thing that the function does. So this call can become a loop. The first one cannot, because after it, a parenthesis must be checked.

5. The stack is *iiS* and the next character is *e*. Shift: the *e* belongs to the second *i*. Reduce *iS* to *S*: then the stack is *iS*, and the *e* belongs to the first *i*.

6. Suppose that there is left recursion: *A* = $`A_0`$ leads by a rule to a row that begins with $`A_1`$ after symbols that produce ε, and so on, until $`A_k`$ = *A*. We call the rules used the *circle rules*. (If no variable can produce ε, there are no symbols before $`A_1`$, but the proof is the same.) Take a parse tree with the root *A*. If the rule at its root is the circle rule for $`A_0`$, go to its child $`A_1`$, and so on around the circle. Because the tree is finite, we come to some $`A_i`$ where another rule *R* is used. Let *y* be the word that $`A_i`$ produces with *R*. If *y* begins with a character *c*, then *c* ∈ SELECT(*R*). But the circle rule of $`A_i`$ leads once around the circle to a row that begins with $`A_i`$ (after symbols that become ε). From there, one can produce *y*. So *c* is also in FIRST of the circle rule. If *y* = ε, then SELECT(*R*) contains FOLLOW($`A_i`$). The circle rule leads to $`A_i\beta`$ (after symbols that become ε). If β can produce a word that begins with *c*, then *c* ∈ FOLLOW($`A_i`$), and because $`A_i`$ can produce ε, *c* is in FIRST of the circle rule. If β produces only ε, the circle rule can produce ε, so its SELECT contains FOLLOW($`A_i`$), too. This set is not empty, because $`A_i`$ can be reached, and at least ⊣ or a character comes after it. In each case, two rules share a character. So the grammar is not LL(1).

7. *With a regular language:* take pairs of states, as in Theorem 10.7. The DFA makes a step for each character, so there is still at most one move. At ⊣, the DFA stands still. A pair of *yes* and a state *q* becomes *yes* if *q* is accepting, and *no* otherwise. *Intersection:* {$`a^nb^nc^m`$} and {$`a^mb^nc^n`$} are deterministic: a machine puts symbols for one block and takes them for the next one. Their intersection is not even context-free. *Union:* if they were closed under union, then by Theorem 11.11 also under intersection, because an intersection is the complement of the union of the complements.

8. *S* → *aSa* | *bSb* | ε: the palindromes of even length. They are not deterministic context-free, but we have not proved this. *E* → *E*+*E* | *a*: yes. The language is even regular, *a*(+*a*)\*, and it has the LR(1) grammar *E* → *E*+*a* | *a*.

9. *Not ambiguous:* the first character of a word decides the rule, or the word is empty. Then the rest, without the first and the last character, has only one tree by induction. *Not LR(1):* see the answer in Section 11.5. More precisely: the item [*S* → •, *a*] is valid for *aa*, because of the derivation *S'*⊣ ⇒ *S*⊣ ⇒ *aSa*⊣ ⇒ *aaSaa*⊣. Here δ = *aa*, and the next character is *a*. The item [*S* → • *aSa*, *a*] is valid for *aa* as well, by the same derivation. In the second one, the dot is before *a*. This is a conflict.

10. ( "(" | "(*S*)" )\* ( ε | *S* | "(*S*" ), where the quotation marks show characters and variables on the stack. The stack is a list of open parentheses, each perhaps after some finished pairs "(*S*)", and at the end, the part that is in progress. (Because of the rule *S* → (*S*)*S*, a finished first pair stays on the stack until the *S* behind it is complete.)

11. After *ac*, the state contains [*A* → *c* •, *d*] and [*B* → *c* •, *e*]. After *bc*, it contains [*A* → *c* •, *e*] and [*B* → *c* •, *d*]. Neither has a conflict. If we put them together, *A* → *c* • and *B* → *c* • both have *d* and *e*. So with the next character *d*, both reductions are possible.

12. Collect facts of two kinds: "from *q*, the symbol *X* is taken, and the machine is then in *r*", and "(*q*, *X*) stops", which means that it comes to a situation without a move that reads nothing. The rules: if (*q*, *X*) has no move that reads nothing, it stops. If it has the move to *r* that replaces *X* by $`Y_1 \ldots Y_k`$, follow the facts: start with $`r_0`$ = *r*. If $`Y_1`$ is taken from $`r_0`$ and leads to $`r_1`$, go on with $`Y_2`$ from $`r_1`$, and so on. If all *k* symbols are taken, *X* is taken, with the last state $`r_k`$. If at some point ($`r_{i-1}`$, $`Y_i`$) stops, then (*q*, *X*) stops. Repeat until nothing is new. There are at most |*Q*| × |Γ| pairs, and each has at most one fact, so this takes polynomial time. A pair without a fact is hopeless: each run that ends or takes *X* has finitely many moves, and by induction on their number, the fact is found.

If you missed question 1 or 2, reread Section 11.2; for 3 and 5, 11.3 and 11.5; for 4, 11.1; for 6, 11.2; for 7, 8, and 12, 11.6; and for 9, 10, and 11, 11.4.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| recursive descent | 遞迴下降 | conflict | 衝突 |
| look ahead (next character) | 前瞻 | bottom-up | 由下而上 |
| shift | 移入 | rightmost derivation | 最右推導 |
| reduce | 歸約 | parser generator | 剖析器產生器 |
| left recursion | 左遞迴 | item | 項目 |

## References

1. Free Software Foundation, *Bison Manual*, sections ["Shift/Reduce Conflicts"](https://www.gnu.org/software/bison/manual/html_node/Shift_002fReduce.html) and ["LR Table Construction"](https://www.gnu.org/software/bison/manual/html_node/LR-Table-Construction.html). Opened in December 2026.
2. Daniel J. Rosenkrantz and Richard E. Stearns, "Properties of Deterministic Top-Down Grammars", *Information and Control* 17(3), 1970, pp. 226–256. [doi:10.1016/S0019-9958(70)90446-8](https://doi.org/10.1016/S0019-9958%2870%2990446-8).
3. Donald E. Knuth, "On the Translation of Languages from Left to Right", *Information and Control* 8(6), 1965, pp. 607–639. [doi:10.1016/S0019-9958(65)90426-2](https://doi.org/10.1016/S0019-9958%2865%2990426-2).
4. Philip M. Lewis II and Richard E. Stearns, "Syntax-Directed Transduction", *Journal of the ACM* 15(3), 1968, pp. 465–488. [doi:10.1145/321466.321477](https://doi.org/10.1145/321466.321477).
5. Franklin L. DeRemer, "Simple LR(k) Grammars", *Communications of the ACM* 14(7), 1971, pp. 453–460. [doi:10.1145/362619.362625](https://doi.org/10.1145/362619.362625).
6. Stephen C. Johnson, "Yacc: Yet Another Compiler-Compiler", Computing Science Technical Report 32, Bell Laboratories, 1975.
7. PostgreSQL Global Development Group, *PostgreSQL Documentation*, ["The Parser Stage"](https://www.postgresql.org/docs/current/parser-stage.html). Opened in December 2026.
8. Free Software Foundation, ["GCC 3.4 Release Series: Changes, New Features, and Fixes"](https://gcc.gnu.org/gcc-3.4/changes.html), 2004.
9. LLVM Project, ["Clang: Features and Goals"](https://clang.llvm.org/features.html). Opened in December 2026.
10. The Go authors, ["Go 1.6 Release Notes"](https://go.dev/doc/go1.6), 2016.
11. Vaughan R. Pratt, "Top Down Operator Precedence", *POPL 1973*, pp. 41–51. [doi:10.1145/512927.512931](https://doi.org/10.1145/512927.512931).
12. Bryan Ford, "Parsing Expression Grammars: A Recognition-Based Syntactic Foundation", *POPL 2004*, pp. 111–122. [doi:10.1145/964001.964011](https://doi.org/10.1145/964001.964011).
13. Guido van Rossum, Pablo Galindo, and Lysandros Nikolaou, ["PEP 617 – New PEG parser for CPython"](https://peps.python.org/pep-0617/), 2020.
14. Géraud Sénizergues, "L(A) = L(B)? Decidability Results from Complete Formal Systems", *Theoretical Computer Science* 251(1–2), 2001, pp. 1–166. [doi:10.1016/S0304-3975(00)00285-1](https://doi.org/10.1016/S0304-3975%2800%2900285-1).
15. Alfred V. Aho, Monica S. Lam, Ravi Sethi, and Jeffrey D. Ullman, *Compilers: Principles, Techniques, and Tools*, 2nd edition, Addison-Wesley, 2006, Chapter 4.
16. Franklin L. DeRemer, *Practical Translators for LR(k) Languages*, doctoral thesis, Massachusetts Institute of Technology, 1969.
17. Seymour Ginsburg and Sheila Greibach, "Deterministic Context Free Languages", *Information and Control* 9(6), 1966, pp. 620–648. [doi:10.1016/S0019-9958(66)80019-0](https://doi.org/10.1016/S0019-9958%2866%2980019-0).
