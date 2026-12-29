# Chapter 7. Regular expression engines

On July 20, 2016, the website Stack Overflow was down for 34 minutes. The cause was one post with about 20,000 spaces in a row, and one short regular expression that was meant to remove spaces from the end of a line [1]. On July 2, 2019, large parts of the web were not reachable for 27 minutes, because the company Cloudflare had put a new regular expression into its firewall [2]. No computer was broken, and nobody had attacked anything. In both cases, a program that runs a regular expression took much more time than anyone expected.

The theory of the last chapters says that this never has to happen. An automaton reads each letter once. So why does it happen? Because many engines do not use automata. This chapter takes both kinds of engine apart, and you build both of them.

By the end of the chapter you should be able to:

- turn a pattern into a small program, and run it in two different ways;
- recognize patterns that make a backtracking engine very slow, and build an input that proves it;
- explain why the other engine needs only linear time;
- say which features of practical patterns go beyond regular languages, and what they cost;
- describe machines that produce output, and prove a limit for them.

You need Chapter 5, and Theorem 6.3.

## 7.1 A pattern is a program

In Chapter 5, we turned an expression into an automaton with empty moves. Now we write the same automaton as a program for a tiny machine. It has five instructions. (This view of an engine follows an article by Russ Cox [5].)

**Table 7.1** The instructions. The machine has a place *i* in the program and a position *k* in the word.

| instruction | meaning |
|---|---|
| char *c* | if the next character is *c*, go one further in the word and in the program; otherwise fail |
| any | the same for every character |
| jump *x* | go on at instruction *x* |
| split *x*, *y* | go on at *x* **or** at *y* |
| match | succeed if the whole word has been read; otherwise fail |

<figure>
<img src="../figures/fig07-1.svg" width="680" alt="The pattern a star, a, b as a program with six instructions. 0: split to 1 or 3. 1: char a. 2: jump to 0. 3: char a. 4: char b. 5: match. Next to it, the same as an automaton: instruction 0 leads with empty moves to 1 and 3; 1 leads with a back to 0; 3 leads with a to 4; 4 with b to 5.">
<figcaption><b>Figure 7.1</b> The pattern <i>a</i>*<i>ab</i> as a program and as an automaton. Instruction 2 only leads back to 0, so the automaton needs no state for it.</figcaption>
</figure>

Only split leaves a choice. A program **matches** a word if there is *some* way through the choices that leads from instruction 0 at the beginning of the word to match at its end. This is the "at least one walk" of Definition 5.2.

The translation is short. "Or" becomes a split at the front and a jump at the end of the first part. A star becomes a split at the front and a jump back. "Followed by" costs nothing: write one part behind the other. So a pattern with *r* characters and operators gives a program with at most 2*r* + 1 instructions. The file `regex.c` of the lab does this, and it needs only one page.

*Searching.* Most tools do not ask "does the whole text match?", but "does it occur *somewhere*?" That is no new problem. To search for *R* in a text, match the text with `.*(`*R*`).*`. The parentheses are important: `.*a|b.*` means "either `.*a`, or `b.*`".

### Check yourself

1. Write the program for *a* | *b*.
2. Why is there no instruction for "followed by"?

<details><summary>Answers</summary>

1. 0: split 1, 3. 1: char *a*. 2: jump 4. 3: char *b*. 4: match.
2. After char, the machine goes on with the next instruction anyway.

</details>

## 7.2 Trying one way after the other

A real computer cannot do two things at a split. The first idea is to try one way, and if it fails, to come back and try the other. This is called **backtracking**.

```c
static int try_from(const Prog *p, int i, const char *w, long limit, long *steps) {
    for (;;) {
        if (++*steps > limit) return -1;
        const Inst *q = &p->in[i];
        switch (q->op) {
        case CHAR:  if (*w != (char)q->x) return 0;
                    w++; i++; break;
        case ANY:   if (!*w) return 0;
                    w++; i++; break;
        case JUMP:  i = q->x; break;
        case MATCH: return !*w;
        case SPLIT: {
            int r = try_from(p, q->x, w, limit, steps);
            if (r != 0) return r;               /* found, or the limit is reached */
            i = q->y;                           /* go back to this place, and try the other way */
        }
        }
    }
}
int backtrack(const Prog *p, const char *w, long limit, long *steps) {
    *steps = 0;
    return try_from(p, 0, w, limit, steps);
}
```

It is short, and it can do more than a finite automaton, as we will see. For these reasons, it is the method of many engines, among them those of Perl and Python and the library PCRE. For many patterns, it is also fast. (In the study [3] below, only about 1% of the patterns were worse than linear.)

But look at (*a* | *a*)\**b*, on a word that consists only of letters *a*. For each letter, the pattern offers two ways to read it. None of them leads to success, because there is no *b* at the end. The engine does not know this. It tries them all.

<figure>
<img src="../figures/fig07-2.svg" width="680" alt="A binary tree of depth three. At each letter a, the engine can take the left or the right a of the pattern. The tree has 8 leaves, and at each of them the letter b is missing. The engine visits all of them.">
<figcaption><b>Figure 7.2</b> The ways in which (<i>a</i> | <i>a</i>)*<i>b</i> can read all of <i>aaa</i>. At the end of each way, the <i>b</i> is missing. (At each inner point, the engine also tries to leave the star at once. This fails, too, and is not drawn.)</figcaption>
</figure>

<div class="thm" id="thm-7-1" data-status="proved" data-uses="3.1">

**Theorem 7.1 (backtracking can take exponential time).** With the pattern (*a* | *a*)\**b* and the word $`a^n`$, the backtracking engine makes at least $`2^n`$ steps before it says no.

</div>
<div class="proof">

*Idea.* Different choices are different ways, and an engine that says no has tried every way.

1. The engine returns "no" from a split only after it has tried both ways, *x* and *y*, and both have failed.
2. At the split of the star, one way enters the loop. In the loop, there is the split for "or", and both of its ways begin with char *a*. If a letter is left, both succeed in reading it, and both come back to the split of the star.
3. So for *k* ≥ 0, let T(*k*) be the number of steps from the split of the star, when *k* letters are left. T(0) ≥ 1. For *k* ≥ 1, the engine returns to this split with *k* − 1 letters twice, one time after the other. So T(*k*) ≥ 2 × T(*k* − 1).
4. By induction, T(*k*) ≥ $`2^k`$. For *k* = *n*, this is the claim. The answer is no, because the word contains no *b*.

</div>

This is what the engine of the lab really does, step by step counted:

```text
pattern (a|a)*b, input n letters a
   n   backtracking    all at once
   5            408             40
  10          13304             75
  15         425976            110
  20       13631480            145
  25      436207608            180

pattern a*a*b, input n letters a
   n   backtracking    all at once
   10           285             75
  100         20805            705
 1000       2008005           7005
10000     200080005          70005

```

The exact number is 13 × $`2^n`$ − 8. With 40 letters, it would be more than 14 trillion steps. The right column belongs to the engine of the next section.

Is this only a problem of our small engine? No. The following times are from the engine that comes with Python. (They are from one computer in December 2026.) The pattern (*a*+)+*b* uses the plus sign for "one or more times". There are $`2^{n-1}`$ ways to cut *n* letters into groups.

```text
Python 3.14.2  pattern (a+)+b, input n letters a
n = 16     0.003 s
n = 18     0.013 s
n = 20     0.047 s
n = 22     0.195 s
n = 24     0.686 s
n = 26     2.627 s

```

Two letters more, and the time is four times as long. At 60 letters, you would wait for more than a thousand years.

### The slower kind of slow

The lower half of the step table shows a second kind. The pattern *a*\**a*\**b* does not grow exponentially, but like *n*². For each cut of the word into two parts, the engine tries again. This looks harmless, and it is what stopped Stack Overflow. The pattern had two parts, one for the beginning and one for the end of a line. The second was, a bit simplified, `\s+$`, "spaces, and then the end of the line". The post contained about 20,000 spaces in a row, and then something else. The engine starts at the first space, reads 20,000 spaces, does not find the end of the line, and gives up. Then it starts at the *second* space, and so on. So it reads 20,000 + 19,999 + ... + 1 = 200,010,000 characters. (The report [1] prints a slightly smaller number for this sum.) This happened on every view of the home page.

How do you recognize dangerous patterns? Ask: *can the same piece of text be read in two ways?* There are three typical forms: two alternatives within a loop that can read the same text, as in (*a* | *a*)\*; a loop in a loop, as in (*a*+)+; and two loops with nothing between them that would keep them apart, as in *a*\**a*\*. Then look for something behind them that can fail.

**Table 7.2** Danger in backtracking engines.

| pattern | ways to read *n* equal letters | why |
|---|---|---|
| `(a\|b)*c` | 1 | each letter fits only one way |
| `a*a*b` | *n* + 1 | where does the second star begin? |
| `(a+)+b` | $`2^{n-1}`$ | a loop in a loop, both read *a* |
| `(a\|aa)*b` | grows by a factor of about 1.6 per letter | one long step or two short ones? |

If an attacker can choose the text, or even the pattern, such a pattern is a security hole. The attack is called **ReDoS**, for "regular expression denial of service". A study in 2018 looked at the regular expressions in more than 400,000 packages for JavaScript and Python. It found thousands of patterns with more than linear time, in over 10,000 packages [3].

### Check yourself

1. How many ways are there to read *aaaa* with (*a* | *aa*)\*?
2. The engine finds a match quickly for (*a* | *a*)\**b* and the word *aaaaaaaab*. Why?

<details><summary>Answers</summary>

1. Five: 1+1+1+1, 2+1+1, 1+2+1, 1+1+2, and 2+2.
2. It always takes the first way, and this leads to the *b*. For this pattern, all ways are tried only when the match *fails*. So a test with good inputs does not show the danger.

</details>

## 7.3 All ways at the same time

Now the idea of Chapter 5. Do not follow one way to its end. Follow all of them, letter by letter, and keep a list of the instructions at which one could be. The important detail is one line: *if an instruction is already in the list, do not add it again*. Two ways that meet at the same instruction, at the same position, have the same future. One of them is enough.

<figure>
<img src="../figures/fig07-3.svg" width="680" alt="The lists for the word aab. Before the first letter: 0, 1, 3. After a: 0, 1, 2, 3, 4. After aa: the same. After aab: only 5, match. So the answer is yes.">
<figcaption><b>Figure 7.3</b> The lists for <i>a</i>*<i>ab</i> and the word <i>aab</i>. A filled circle means: one could be at this instruction. Only the char instructions with the right letter lead on.</figcaption>
</figure>

```c
typedef struct { int n, at[MAXP]; char in[MAXP]; } List;      /* a set of instructions, in the order of coming */

static void add(const Prog *p, List *l, int i, long *steps) {
    if (l->in[i]) return;                       /* never twice for the same position */
    l->in[i] = 1;
    ++*steps;
    if (p->in[i].op == JUMP) add(p, l, p->in[i].x, steps);
    else if (p->in[i].op == SPLIT) { add(p, l, p->in[i].x, steps); add(p, l, p->in[i].y, steps); }
    else l->at[l->n++] = i;                     /* CHAR, ANY, MATCH wait for the next character */
}
static void advance(const Prog *p, const List *l, char c, List *next, long *steps) {
    memset(next, 0, sizeof *next);
    for (int k = 0; k < l->n; k++) {
        const Inst *q = &p->in[l->at[k]];
        if (q->op == ANY || (q->op == CHAR && c == (char)q->x)) add(p, next, l->at[k] + 1, steps);
    }
}
static int matches(const Prog *p, const List *l) {
    for (int k = 0; k < l->n; k++) if (p->in[l->at[k]].op == MATCH) return 1;
    return 0;
}
int threads(const Prog *p, const char *w, long *steps) {
    List now = { 0 }, next;
    *steps = 0;
    add(p, &now, 0, steps);
    for (; *w; w++) { advance(p, &now, *w, &next, steps); now = next; }
    return matches(p, &now);
}
```

<div class="thm" id="thm-7-2" data-status="proved" data-uses="3.1">

**Theorem 7.2 (matching in linear time).** For a program with *m* instructions and a word with *n* characters, the engine `threads` gives the right answer, and it puts at most *m* × (*n* + 1) instructions into its lists. So for a fixed pattern, its time is *O*(*n*).

</div>
<div class="proof">

*Idea.* There are only *m* instructions, and for each position none is taken twice.

1. *Claim:* after *k* characters, the list contains exactly the instructions that some way through the program can reach after reading exactly the first *k* characters. We use induction on *k*.
2. The function `add` puts an instruction into the list, and then everything that one can reach from there by jump and split without reading. If an instruction is in the list already, it does nothing. Is something lost in this way? Look at the moment when the first call of `add` has returned. Each instruction in the list had its own call, and this call also called `add` for all its targets, if it is a jump or a split. So the targets are in the list, too. By induction along a way that does not read, everything on this way is in the list. For *k* = 0, `add` begins at instruction 0. So the claim holds. (In the code, `in` marks all instructions of the list. The array `at` contains only those that wait for a character, and match.)
3. *Step.* A way that has read *k* + 1 characters did three things: it reached a char or any instruction *i* after *k* characters, it read character number *k* + 1 there, and it went on from *i* + 1 without reading. By the hypothesis, *i* is in the old list. `advance` looks at each instruction of the old list. If it can read the character, it calls `add` for *i* + 1. So the new list contains exactly the right instructions.
4. At the end, *k* = *n*. The answer is yes exactly if match is in the last list. That is the definition of a match.
5. For each of the *n* + 1 positions, each of the *m* instructions is added at most once. The other work is proportional to this, plus a fixed amount per position to empty the list.

</div>

Compare this with Theorem 7.1. The two engines run the *same program*. One of them forgets what it has already tried, and the other does not. On $`a^{25}`$, this is the difference between 436,207,608 steps and 180.

<figure>
<img src="../figures/fig07-4.svg" width="680" alt="Steps for the pattern (a|a)*b and n letters a, on a logarithmic scale. Backtracking needs 13 times 2 to the n minus 8 steps: 13,304 for n = 10 and 436 million for n = 25. The other engine needs 7n + 5 steps: 75 for n = 10 and 180 for n = 25.">
<figcaption><b>Figure 7.4</b> The two engines on (<i>a</i> | <i>a</i>)*<i>b</i>. Each line on the left side is a thousand times more than the one below.</figcaption>
</figure>

There is a second way to repair backtracking: let it remember its failures.

<div class="thm" id="thm-7-3" data-status="proved" data-uses="3.1">

**Theorem 7.3 (backtracking with a memory).** Let the backtracking engine keep a table with one bit for each pair of an instruction *i* and a position *k*. When it comes to a pair for the first time, it marks it. When it comes to a marked pair, it fails at once. Then it still gives the right answer, and it comes to pairs at most 2*m*(*n* + 1) + 1 times.

</div>
<div class="proof">

*Idea.* What happens after a pair depends only on the pair.

1. *Time.* Each pair is marked at most once, and there are *m* × (*n* + 1) pairs. From a marked pair, at most two others are tried. So there are at most 2*m*(*n* + 1) + 1 visits.
2. *A yes is right.* The engine says yes only if it has found a way.
3. *A no is right.* Suppose the engine says no. Then every marked pair has been given up. We look at a marked pair (*i*, *k*), and at each pair to which one can go from there in one step. The engine tried it when it handled (*i*, *k*). So it is marked, too.
4. The first pair (0, 0) is marked. So by induction, every pair on every way from the beginning is marked. If some way led to a match, the pair (match, *n*) would be marked. But when the engine came to this pair, it would have said yes. So there is no way.

</div>

This needs *m* × *n* bits, while `threads` needs only two lists. But for short texts it is quick. The source code of RE2 contains such an engine, in the file `bitstate.cc`.

### Check yourself

1. In Theorem 7.2, what would go wrong if `add` did not check whether an instruction is already in the list?
2. The program for a pattern has 30 instructions, and the text has a million characters. Give a bound for both parts of memory: the lists of `threads`, and the table of Theorem 7.3.

<details><summary>Answers</summary>

1. The list could contain the same instruction many times, and for (*a* | *a*)\**b*, its length would double with each letter. We would have the exponential time again, and now also exponential memory. And with a star over something empty, `add` would never end.
2. Two lists with at most 30 entries. The table has 30 × 1,000,001 bits, about 3.75 million bytes.

</details>

## 7.4 A deterministic automaton, made on demand

`threads` does up to *m* steps for each character. A DFA does one. But the DFA may have $`2^m`$ states, and most of them will never be used for a given text. So build only what the text needs.

- Start with one state, the list at the start.
- If the arrow for the current character is not known yet, calculate the next list with `advance`. If it is new, make a state of it. Draw the arrow.
- If the arrow is known, follow it. This costs one look into a table.

This is called a **lazy DFA**. If the DFA is small, its states are soon built, and after that the engine runs at the full speed of a DFA. For (*a* | *b*)\**abb* and 2,000 random letters, our engine builds 5 states, and finds the arrow in the table more than 1,980 times.

<figure>
<img src="../figures/fig07-5.svg" width="680" alt="The automaton for (a|b)*abb after the word babaabbabb. It has five states and seven of its ten arrows. The letters 6, 9, and 10 used arrows that were there already.">
<figcaption><b>Figure 7.5</b> The automaton for (<i>a</i> | <i>b</i>)*<i>abb</i>, built while the word <i>babaabbabb</i> is read. Each arrow shows the step in which it was made. The letters 6, 9, and 10 need no new work. Three arrows are still missing, because this word has not needed them.</figcaption>
</figure>

What if there are too many states? Then the engine empties its table when it is full, and goes on. It loses nothing but time. The answer stays right, because every state is just a list, and the list can be calculated again. In the worst case, nearly every character needs a new state. Then we have the time of `threads`, plus the cost of the table. So the worst case stays linear in the length of the text.

**Table 7.3** Four ways to run a pattern with *m* instructions on *n* characters. (The times leave out constant factors.)

| method | time | memory | weak point |
|---|---|---|---|
| backtracking | up to exponential in *n* | grows with *n*: one open call for each split on the way | bad patterns, long texts |
| all at once (`threads`) | *m* × *n* | 2*m* | always a bit slow |
| complete DFA | $`2^m`$ × *m* × (size of the alphabet) to build, then *n* \| up to $`2^m`$ states | size |
| lazy DFA | *m* × *n* at worst, often close to *n* | as much as you allow | more complicated |

Real engines choose. A comment in the source code of RE2 calls its main loop "s = s->next[c]", as we saw in Chapter 4. If RE2 needs more than a yes or no, for example which part of the text belongs to which parentheses, it runs one of its other engines after the DFA. And good engines first look for a fixed piece of text in the pattern, with instructions that compare many bytes at once. The automaton then starts only near such a place.

### Which match?

So far, we have asked for yes or no. In practice, you want to know *where* the match ends. The pattern *a* | *ab* on the text *ab* could match one letter or two. Perl, Python, and many others take the *first* way that succeeds, in the order of the pattern: here only *a*. The standard POSIX for tools such as `grep` demands the *longest* match: *ab*. So the same pattern can give two different answers in two tools. The engine `threads` can do both. For the first rule, it must keep the lists in the order of preference, and that is why our `add` tries *x* before *y*.

## 7.5 Patterns that are not regular

Many engines offer **backreferences**. `\1` means: here must stand *the same text* that the first group in parentheses has matched. For example, `(a|b)*` in a group, written `((a|b)*)\1`, matches the words that consist of some word written twice.

<div class="thm" id="thm-7-4" data-status="proved" data-uses="6.3">

**Theorem 7.4.** No finite automaton recognizes the language of the pattern `((a|b)*)\1`. So patterns with backreferences can describe languages that are not regular.

</div>
<div class="proof">

1. The outer group can match any word *w* over {*a*, *b*}, and then `\1` matches the same word *w* once more. So the language is the set of all *ww*.
2. By Theorem 6.3(d), this language is not regular.

</div>

So no engine that is based on finite automata alone can offer backreferences. RE2 and the engines of Go and Rust leave them out for this reason. Backtracking engines can offer them easily: they compare the two pieces of text. But nobody knows an engine with backreferences that is always fast. Chapter 21 gives the reason: with backreferences, one can write down problems for which no fast method is known at all.

Other additions look dangerous, but they are not. `(?=`*R*`)` means "here must follow something that matches *R*", and `(?!`*R*`)` means "here must not". They read nothing themselves. With them, the languages stay regular. One reason is that regular languages are closed under intersection and complement, but we do not give the full proof. It costs states, and so automaton engines usually do not offer it: the engine of .NET without backtracking, for example, refuses such patterns [8].

**Table 7.4** What practical patterns contain.

| feature | example | regular? |
|---|---|---|
| character classes | `[a-z]`, `.` | yes, an "or" of letters |
| counted repetition | `a{3,5}` | yes, but it needs a copy for each repetition |
| look ahead | `(?=...)`, `(?!...)` | yes |
| backreference | `(...)\1` | no |
| recursion in Perl and PCRE | `(?R)` | no, it can match nested parentheses |

### Check yourself

1. The pattern `(x{1000}){1000}` has only 15 characters. What happens if an engine makes a copy for each repetition?
2. An online form checks email addresses with a pattern of 100 characters. Which engine do you choose, and which other protection is cheap?

<details><summary>Answers</summary>

1. The program would have a million instructions. That is a danger of its own. Engines therefore limit the numbers or the size of the program.
2. One with linear time. A cheap additional protection is a limit for the length of the input. 254 characters are harmless for quadratic time, though not for exponential time.

</details>

## 7.6 Machines with output

A finite automaton says yes or no. Many real machines with finite memory do something else: they turn a stream of input into a stream of output. A **Mealy machine** gives one output symbol for each input symbol.

<div class="thm" id="thm-7-5" data-status="definition" data-uses="4.1">

**Definition 7.5 (machines with output).** A **Mealy machine** has a finite, non-empty set of states, a start state, an input alphabet, and an output alphabet. For each state and each input symbol, it has a next state *and* an output symbol. A **Moore machine** is the same, but its output symbol belongs to the *state*: it gives the symbol of the start state first, and then, after each input symbol, the symbol of the new state.

</div>

So for an input with *n* symbols, a Mealy machine gives *n* symbols, and a Moore machine gives *n* + 1.

<figure>
<img src="../figures/fig07-6.svg" width="680" alt="A machine that adds. State 0: no carry, state 1: carry. In state 0, the pairs 00, 01, 10 give 0, 1, 1 and stay. The pair 11 gives 0 and goes to state 1. In state 1, the pairs 01, 10, 11 give 0, 0, 1 and stay. The pair 00 gives 1 and goes to state 0. Right, the run for 6 plus 5.">
<figcaption><b>Figure 7.6</b> A Mealy machine that adds two binary numbers. In each step it reads one digit of each number. "11/0" means: input 1 and 1, output 0. The state is the carry. The output comes last digit first, so read it backward.</figcaption>
</figure>

This is the addition that you learned at school, in binary. Two states are enough for numbers of *any* length, because the carry is never more than 1.

<div class="thm" id="thm-7-6" data-status="proved" data-uses="7.5 3.1">

**Theorem 7.6 (Mealy and Moore).** For every Mealy machine with *s* states and *t* output symbols, there is a Moore machine with at most *s* × *t* + 1 states that gives the same output after its first symbol. For every Moore machine there is a Mealy machine with the same number of states that gives the same output without the first symbol.

</div>
<div class="proof">

*Idea.* The Moore machine remembers the last output in its state.

1. *From Mealy to Moore.* Take all pairs (*q*, *y*) of a state and an output symbol as states, and give (*q*, *y*) the output *y*. Add a start state $`s_0`$ with any output. If the Mealy machine goes from *q* to *r* with input *x* and output *z*, let (*q*, *y*) go to (*r*, *z*) with *x*, for every *y*. Let $`s_0`$ behave like the old start state.
2. By induction, after each input symbol, the first part of the pair is the state of the Mealy machine, and the second part is its last output. So after its first symbol, the Moore machine gives the same symbols.
3. *From Moore to Mealy.* Keep the states. If the Moore machine goes from *q* to *r* with *x*, give this step the output of *r*. Then each step gives the symbol that the Moore machine gives after it.

</div>

In hardware, the difference matters. The output of a Moore machine depends only on its memory cells, so it is stable for a whole clock tick.

What can such machines *not* do? The method is the same as in Chapter 6. Find out what must be remembered.

<div class="thm" id="thm-7-7" data-status="proved" data-uses="7.5">

**Theorem 7.7 (no multiplication).** No Mealy machine multiplies all pairs of binary numbers in the following way: in step *k*, it reads digit number *k* of both numbers and gives digit number *k* of the product, counted from the end. (The numbers have so many zeros in front that the product has room.)

</div>
<div class="proof">

*Idea.* In the middle of the input, it must remember the whole upper half of the result.

1. Suppose there is such a machine, with *s* states. Choose *n* with $`2^n - 1`$ > *s*.
2. Let *x* be one of the $`2^n - 1`$ numbers from 1 to $`2^n - 1`$, and let *y* = $`2^n - 1`$. Write both with 2*n* digits: *n* digits, and then *n* zeros in front. The machine reads the zeros last.
3. The product is $`x(2^n - 1) = (x-1)2^n + (2^n - x)`$, with 0 < $`2^n - x`$ < $`2^n`$. So its upper *n* digits are the number *x* − 1. The machine must give them in its last *n* steps.
4. In these steps, it reads only zeros. So the output depends only on the state after the first *n* steps.
5. There are $`2^n - 1`$ different numbers *x*, and so $`2^n - 1`$ different outputs. So there are at least $`2^n - 1`$ different states. This is more than *s*, a contradiction.

</div>

The theorem needs *two* numbers of any length. If one of them is fixed, a Mealy machine can multiply. For example, three states are enough for "times 3" (question 10).

### Check yourself

1. Which output does the machine of Figure 7.6 give for 7 + 1, with four digits?
2. A traffic light has the states green, yellow, and red, and it changes when a clock ticks. Mealy or Moore?

<details><summary>Answers</summary>

1. The pairs are 11, 10, 10, 00, and the output is 0, 0, 0, 1. Read backward, this is 1000, eight.
2. Moore. The light belongs to the state.

</details>

## From idea to use

**Two traditions.** Ken Thompson published the method of following all ways at once in 1968 [4]. But Perl's engine, and those of languages that took over its patterns, such as Python, use backtracking. They can offer backreferences and other comforts. Cox's article of 2007 [5] was a complaint about this: the slow engines were in use everywhere, and the fast method had been known for decades.

**The return of the automaton.** RE2 at Google and the standard library of the language Go were built on automata. Go's documentation promises that matching runs in time linear in the size of the input [6]. After its outage, Cloudflare announced that it would change to RE2 or to the engine of Rust, which gives the same kind of promise [2]. In 2021, the JavaScript engine V8 got an experimental second engine without backtracking [7], and version 7 of .NET, in 2022, has the option `NonBacktracking` [8].

**Search in network traffic and source code.** These are tasks with many patterns and huge texts. Chapter 5 mentioned Hyperscan. The tool `ripgrep`, which searches the files of a project, is built on the Rust engine.

**Machines with output.** George Mealy described his kind of machine in 1955 [9], and Edward Moore his kind in 1956 [10]. Languages for hardware design, such as Verilog, are used every day to write such machines: for buses, memory controllers, and the control units of processors. The first phase of a compiler, too, is a machine with output: it reads characters and gives words and signs. You will use one in Chapter 11.

## Summary

- A pattern can be compiled into a small program with char, any, jump, split, and match.
- Backtracking tries one way after the other. For patterns such as (*a* | *a*)\**b*, it needs exponential time when there is no match.
- Following all ways at once needs at most *m* × (*n* + 1) steps. The trick is to never treat the same instruction twice at the same position.
- A lazy DFA builds only the states that the text needs.
- Backreferences are not regular. Look ahead and counted repetition are regular, but they can cost many states.
- Mealy and Moore machines turn a stream of symbols into another one. They can add two numbers of any length, but they cannot multiply them.

This chapter leaves out how engines find the place of each group in linear time, how they handle the many characters of Unicode, and the fast search for fixed pieces of text. It also leaves out two-way automata and general transducers, which may give no output or several symbols in a step.

## Lab 7: Two engines and an attack

**Goal.** Write a backtracking engine and a linear one, build a lazy DFA, and find words that stop the first engine. **Time:** about 3 hours. **Files:** [lab-07.zip](https://leorium.com/toc/downloads/lab-07.zip). Unpack it, and open a terminal in its folder.

```bash
sh run.sh
```

The file `regex.c` is given. It turns a pattern into a program. It refuses a star over a part that can be empty, such as (*a*\*)\*. Question (a) asks why.

**Part 1. Predictions (10 minutes).** Fill in `predict.h`.

**Part 2. Backtracking (40 minutes).** Write `backtrack`. Count each executed instruction, and stop at the limit.

**Part 3. All at once (50 minutes).** Write `threads`. The test checks that you never make more than *m* × (*n* + 1) steps.

**Part 4. A lazy DFA (60 minutes).** Write `lazy`. The cache holds only 32 states. The test uses a pattern that needs 256.

**Part 5. Attack (20 minutes).** For four patterns, find words with at most 40 characters that cost your first engine more than a million steps.

**Questions to answer afterward.** (a) What would `backtrack` do with the program for (*a*\*)\* and the word *b*? What would `threads` do? (b) The test prints how many states `lazy` builds for "the 8th letter from the end is an *a*". Why so many, although the DFA has only 256 states? (c) The last pattern, `(.*)=(.*)=(.*)=(.*)=(.*)=(.*)!`, contains no loop in a loop. How fast does the number of ways grow with the length of the word?

<details><summary>Solution and answers (open after trying)</summary>

The engines `backtrack` and `threads` are printed in Sections 7.2 and 7.3.

```c
int lazy(const Prog *p, const char *w, long *built, long *looked) {
    static List set[MAXD];                      /* the states in the cache */
    static int arrow[MAXD][256];                /* -1: not known yet */
    long unused = 0;
    int n = 0, q = 0;
    List now = { 0 }, next;
    *built = *looked = 0;
    add(p, &now, 0, &unused);
    set[n++] = now; ++*built; memset(arrow[0], -1, sizeof arrow[0]);
    for (; *w; w++) {
        unsigned char c = (unsigned char)*w;
        if (arrow[q][c] >= 0) { q = arrow[q][c]; ++*looked; continue; }
        advance(p, &set[q], *w, &next, &unused);
        int t = 0;
        while (t < n && memcmp(set[t].in, next.in, sizeof next.in) != 0) t++;
        if (t == MAXD) { t = n = 0; q = -1; }   /* full: forget everything, also the arrow that we wanted to draw */
        if (t == n) { set[n++] = next; ++*built; memset(arrow[t], -1, sizeof arrow[t]); }
        if (q >= 0) arrow[q][c] = t;
        q = t;
    }
    return matches(p, &set[q]);
}
```

```c
const char *const attack[4] = {
    "aaaaaaaaaaaaaaaaaaaa", "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
    "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxx", "========================================"
};
```

The predictions are 1024, 11, 10010, and 8.

(a) The outer star would enter the inner star, which reads nothing and comes back to the outer star, at the same position. Without the limit, `backtrack` would go around forever, and its recursion would fill the memory. `threads` finds the instruction already in its list and stops. Real backtracking engines need an extra check for loops that read nothing. (b) The cache has room for only 32 of the 256 states. For random letters, nearly every step leads to a state that is not in the cache at that moment. It is built again and again. (c) Like a polynomial. For a word of *n* equal signs, the engine chooses which five of them are the ones in the pattern. That is about *n*⁵/120 possibilities. For *n* = 40 there are 658,008. Polynomial, and still too much.

</details>

## Quiz 7

Allow 80 minutes, on paper. The pattern in question 9 is a version of a well-known trick to find prime numbers with a regular expression, which is usually credited to a Perl programmer with the name Abigail.

1. Write the program for (*ab* | *a*)\**b*. Run `threads` by hand on *aab*. Give the list after each letter, but only the char and match instructions.

2. For each pattern, say how the time of the backtracking engine grows with *n* in the worst case, and give a bad word: (a) (*a* | *b*)\**c*, (b) (*a* | *b* | *ab*)\**c*, (c) *a*\**ba*\**c*, (d) *a*\**a*\**a*\**c*.

3. A colleague tests (*a*+)+*b* with the words *ab*, *aaaaaaaaab*, and *aaaab*, and finds no problem. What do you say?

4. Rewrite (*a*+)+*b* as a pattern for the same language that is harmless for backtracking, if the whole word must match. What happens if you *search* for it in a text?

5. Two tools search with the pattern *in* | *int* | *integer* in the text *integers*. One takes the first way, one the longest. What do they find?

6. Give a table of a Moore machine for the output of Figure 7.6. How many states does it need?

7. In how many ways can *k* stars, *a*\**a*\*...*a*\*, read $`a^n`$? Conclude that for each fixed *k*, backtracking on *a*\**a*\*...*a*\**b* needs only polynomial time, but that no single polynomial works for all patterns.

8. A counted repetition (*a* | *b*)\**a*(*a* | *b*){*k*} is written with about 15 characters. How large, as a function of *k*, are (a) the program with a copy for each repetition, and (b) the smallest DFA? How does this look as a function of the *length* of the pattern?

9. Which language over {*a*} does the pattern `(aaa*)\1\1*` match? Prove that it is not regular.

10. Which of these can a Mealy machine do for binary numbers of any length, with the last digit first? As in Theorem 7.7, the input may have extra zeros in front, so that there is room for the whole answer. Prove your answers. (a) Multiply by 3. (b) Divide by 2, and round down. (c) Give 1 in each step if the number read so far is divisible by 3, and 0 otherwise.

11. Let *T* be a Mealy machine, and let *T*(*w*) be its output for the word *w*. Prove: if *L* is regular, then the language of all *w* with *T*(*w*) ∈ *L* is regular, and so is the language of all *T*(*w*) with *w* ∈ *L*.

12. *When is backtracking harmless?* Let a program that `compile` has made have the following property: for each word, there is *at most one* way from instruction 0 to match. Prove that backtracking then makes at most *m* × (*n* + 1) steps, also for words that do not match. Which patterns in question 2 have this property? *Hint:* suppose the engine comes twice to the same instruction at the same position.

<details><summary>Answers</summary>

1. 0: split 1, 7. 1: split 2, 5. 2: char *a*. 3: char *b*. 4: jump 6. 5: char *a*. 6: jump 0. 7: char *b*. 8: match. At the start: 2, 5, 7. After *a*: 3 and, through 6 and 0, again 2, 5, 7. After *aa*: the same. After *aab*: from 3, through 4, 6, and 0: 2, 5, 7; and from 7: 8. The list contains match, so the answer is yes.

2. (a) Linear. Each letter fits only one way, and *c* fails at once. Every word without *c* is a worst one. (b) Exponential. Each *ab* can be read in two ways, so $`(ab)^n`$ has $`2^n`$ ways. (c) Linear for a word such as $`a^nba^n`$: the *b* fixes the place, and the stars do not touch each other. (d) Like *n*³ for $`a^n`$: there are (*n* + 1)(*n* + 2)/2 ways to cut the word into three parts, and the engine repeats up to *n* steps for many of them.

3. All these words match. For this pattern, the danger appears only when the match fails. Test with *aaaaaaaaaaaaaaaaaaaaaaaaaaaa*, without a *b*. (In general, a match can be slow, too, if a way with many choices fails first: (*a*+)+*b* | *a*\* matches this word, but late.)

4. *a*+*b*, or *aa*\**b*. If you search for it in a text of *n* letters *a*, the engine starts at each letter and reads to the end. This is quadratic, as in the case of Stack Overflow.

5. The first finds *in*, the second *integer*.

6. The state must contain the carry and the last output. The four pairs (0, 0), (0, 1), (1, 0), and (1, 1) all occur: for example after 00, 01, 11, and 11 followed by 11. The start state can be (0, 0). So four states are enough. Name them by carry and output:

    | state | gives | 00 | 01 or 10 | 11 |
    |---|---|---|---|---|
    | 0, 0 (start) | 0 | 0, 0 | 0, 1 | 1, 0 |
    | 0, 1 | 1 | 0, 0 | 0, 1 | 1, 0 |
    | 1, 0 | 0 | 0, 1 | 1, 0 | 1, 1 |
    | 1, 1 | 1 | 0, 1 | 1, 0 | 1, 1 |

    They are also necessary: the outputs separate pairs with different second parts. And if the carries are different, the next input 00 gives different outputs.

7. Each way is a list of *k* numbers ≥ 0 with the sum *n*. Write *n* letters and *k* − 1 separators in a row. There are $`\binom{n+k-1}{k-1}`$ ways to choose the places of the separators. For a fixed *k*, this is a polynomial in *n* of degree *k* − 1. The engine also reads parts of the word, so for each of the *k* stars it can come to each position in at most as many ways as there are such lists with a smaller sum. This is again a polynomial. But the degree grows with *k*. For *k* = *n*, there are at least $`2^{n-1}`$ ways.

8. (a) Each copy of (*a* | *b*) costs 4 instructions, so about 4*k*, linear in *k*. (b) At least $`2^{k+1}`$ states, by Theorem 5.4 with *n* = *k* + 1. The number *k* is written with about $`\log_{10} k`$ digits. So with a pattern of length ℓ, one can write *k* up to about $`10^\ell`$. The program is exponential in the length of the pattern, and the DFA is doubly exponential.

9. The group matches *d* ≥ 2 letters. Then the same *d* letters follow at least once more. So the language consists of all $`a^n`$ with *n* = *d* × *e* for *d*, *e* ≥ 2: *n* is a composite number. Suppose it is regular. By question 12 of Chapter 4, there are *N* and *p* ≥ 1 such that for *n* ≥ *N*, $`a^n`$ is in the language if and only if $`a^{n+p}`$ is. Take a prime number *q* ≥ *N*. Then $`a^q`$ is not in the language. So none of $`a^{q+p}, a^{q+2p}, \ldots`$ is in it. But *q* + *qp* = *q*(1 + *p*) is composite, a contradiction.

10. (a) Yes. The state is the carry *c* ∈ {0, 1, 2}. For the digit *a*, calculate 3*a* + *c*. The output is its last binary digit, and the next carry is the rest, at most (3 + 2)/2, rounded down to 2. (b) No. The first digit of the output is the *second* digit of the input. The machine must give it before it has read it. Two inputs with the same first digit and different second digits need different first outputs. (c) Yes, by question 10 of Chapter 4: a DFA for this language exists. Give 1 in a step if its new state is accepting.

11. Let *M* be a DFA for *L*. *First language.* Take pairs of a state of *T* and a state of *M*. For the input *x*, let *T* make its step with the output *y*, and let *M* make a step with *y*. After *w*, the second part is the state of *M* after *T*(*w*). Accept if it is accepting. *Second language.* Take pairs again, now of a state of *T* and a state of *M* that reads *w*. If *T* goes from *q* to *r* with input *x* and output *y*, draw an arrow with *y* from (*q*, *p*) to (*r*, δ(*p*, *x*)). A walk that reads *v* exists exactly if *v* = *T*(*w*) for a word *w*, and its end tells us the state of *M* after *w*. Accept if this second part is accepting. This is an NFA, because two inputs can give the same output.

12. Suppose that the engine comes twice to instruction *i* at position *k*. It never tries the same way twice, so there are two different ways from the beginning to this pair. From each instruction of a compiled program, one can reach match, if the right characters follow. Let *z* be such characters. Then the word that consists of the first *k* characters and *z* has two ways to match: the two beginnings, and the same end. This is a contradiction. So the engine comes to each of the *m* × (*n* + 1) pairs at most once. The patterns (a) and (c) have the property, because each letter shows which way was taken. (b) and (d) do not have it. (Such patterns are called *unambiguous*. We will meet this word again for grammars, in Chapter 9.)

If you missed question 1, reread Section 7.1; for 2, 3, 4, 7, and 12, 7.2; for 5 and 8, 7.4 and 7.5; for 9, 7.5; and for 6, 10, and 11, 7.6.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| engine | 引擎 | backreference | 反向參照 |
| backtracking | 回溯 | look ahead | 先行斷言 |
| denial of service | 阻斷服務 | output | 輸出 |
| lazy | 惰性的 | carry | 進位 |
| cache | 快取 | transducer | 轉換器 |

## References

1. Stack Exchange, ["Outage Postmortem - July 20, 2016"](https://stackstatus.tumblr.com/post/147710624694/outage-postmortem-july-20-2016).
2. John Graham-Cumming, ["Details of the Cloudflare outage on July 2, 2019"](https://blog.cloudflare.com/details-of-the-cloudflare-outage-on-july-2-2019/), July 12, 2019.
3. James C. Davis, Christy A. Coghlan, Francisco Servant, and Dongyoon Lee, "The Impact of Regular Expression Denial of Service (ReDoS) in Practice", *ESEC/FSE 2018*, pp. 246–256. [doi:10.1145/3236024.3236027](https://doi.org/10.1145/3236024.3236027).
4. Ken Thompson, "Regular Expression Search Algorithm", *Communications of the ACM* 11(6), 1968, pp. 419–422. [doi:10.1145/363347.363387](https://doi.org/10.1145/363347.363387).
5. Russ Cox, ["Regular Expression Matching Can Be Simple And Fast"](https://swtch.com/~rsc/regexp/regexp1.html), 2007, and ["Regular Expression Matching: the Virtual Machine Approach"](https://swtch.com/~rsc/regexp/regexp2.html), 2009.
6. The Go authors, [Package `regexp`](https://pkg.go.dev/regexp). Opened in December 2026.
7. Martin Bidlingmaier, ["An additional non-backtracking RegExp engine"](https://v8.dev/blog/non-backtracking-regexp), V8 blog, January 11, 2021.
8. Stephen Toub, ["Regular Expression Improvements in .NET 7"](https://devblogs.microsoft.com/dotnet/regular-expression-improvements-in-dotnet-7/), 2022.
9. George H. Mealy, "A Method for Synthesizing Sequential Circuits", *Bell System Technical Journal* 34(5), 1955, pp. 1045–1079. [doi:10.1002/j.1538-7305.1955.tb03788.x](https://doi.org/10.1002/j.1538-7305.1955.tb03788.x).
10. Edward F. Moore, "Gedanken-Experiments on Sequential Machines", in *Automata Studies*, Princeton University Press, 1956, pp. 129–154. [doi:10.1515/9781400882618-006](https://doi.org/10.1515/9781400882618-006).
