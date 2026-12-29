# Chapter 36. The limits of flat circuits

Take 64 bits. Is the number of ones odd? This is the *parity* of the word. A finite automaton with two states finds it (Chapter 4). A child can do it.

Now a chip shall do it, with large "and" and "or" gates, and the signal may pass only through, say, five gates one after the other. How many gates do we need? For 64 bits, some thousands are enough, for parity and for addition. But now let the words get longer, while the signal still passes only through five gates. For addition, a polynomial number of gates is always enough. For parity, we will prove that no polynomial number is enough, no matter how clever the chip is.

This is one of the great successes of complexity theory: a real proof that something simple is impossible for a whole kind of circuit. So why do we not go on in this way, from these weak circuits to all circuits, and prove P ≠ NP? The last part of the chapter gives an answer. It is one of the strangest theorems in this book: *if* there is good cryptography, then this kind of proof cannot work for all circuits.

By the end of the chapter you should be able to:

- build flat circuits for parity and for addition, and calculate their size;
- replace a flat circuit by a polynomial with a small degree that is nearly always right;
- prove that no such polynomial exists for parity;
- translate this result to multiplication and majority;
- say what a natural proof is, and why it cannot show that SAT needs large circuits, if strong pseudorandom functions exist.

You need Chapters 27 and 30, and one definition from Section 28.3: the degree of a polynomial in several variables is the largest number of factors that are variables in one of its terms. For example, $`x_1x_2 + x_3`$ has degree 2. Chapter 26 helps for Section 36.5.

## 36.1 Few levels, wide gates

In Chapter 30, a gate had two inputs. Then a circuit whose output depends on *n* bits needs a depth of at least log₂ *n*. If we want to ask what is possible with *constant* depth, we must allow wide gates.

<div class="thm" id="thm-36-1" data-status="definition" data-uses="30.4">

**Definition 36.1 (flat circuit, AC$`^0`$).** In a **circuit with wide gates**, each gate is an "and" or an "or" with any number of inputs. The inputs of a gate are inputs of the circuit, outputs of earlier gates, or the negations of such signals. A negation costs nothing. (An "and" without inputs gives 1, and an "or" without inputs gives 0.) The **size** is the number of gates, and the **depth** is the largest number of gates on a way from an input to an output.

A language *L* over {0, 1} is in **AC$`^0`$** if there are a number *d*, a polynomial *p*, and circuits $`C_1, C_2, \dots`$ with wide gates such that $`C_n`$ decides *L* for words with *n* letters, and has at most the depth *d* and at most *p*(*n*) gates.

</div>

The important point is that *d* is the same for all *n*. We call such circuits **flat**. As in Chapter 30, each length has its own circuit, and nobody asks how to find it.

What can we do with depth 2? Each function has a circuit that is an "or" of "and" gates: one "and" for each input with the value 1. For parity, this is large:

<figure>
<img src="../figures/fig36-1.svg" width="680" alt="Four and gates and one or gate for the parity of three bits. For the input 0, 1, 0 exactly one and gate gives 1.">
<figcaption><b>Figure 36.1</b> Parity of three bits with depth 2, for the input 010. Exactly one "and" gate recognizes it.</figcaption>
</figure>

<div class="thm" id="thm-36-2" data-status="proved" data-uses="36.1">

**Theorem 36.2 (depth 2).** An "or" of "and" gates that calculates the parity of *n* ≥ 1 bits, where the "and" gates have only inputs and negated inputs as signals, needs at least $`2^{n-1}`$ "and" gates. This number is also enough.

</div>
<div class="proof">

1. Take an "and" gate that gives 1 for some input *x*. Then the whole circuit gives 1 for *x*, so *x* has an odd number of ones.
2. Suppose that neither $`x_i`$ nor ¬$`x_i`$ is an input of this gate. Change bit *i* of *x*. The gate still gives 1, so the circuit gives 1. But now the number of ones is even. This is a contradiction.
3. So the gate has $`x_i`$ or ¬$`x_i`$ as an input for each *i*. So it gives 1 for only *one* input of the circuit.
4. There are $`2^{n-1}`$ inputs with an odd number of ones. Each one needs its own gate. And these gates are enough.

</div>

So for 64 bits, we need more than 9 × 10¹⁸ gates. But with two more levels, there is a much better way. Cut the bits into blocks, calculate the parity of each block, and then the parity of the results.

<figure>
<img src="../figures/fig36-2.svg" width="680" alt="Sixteen bits in four blocks of four. Each block is an or of eight ands. A fifth block combines the results.">
<figcaption><b>Figure 36.2</b> Two rounds with blocks of four. The exponential price is paid only for the size of a block.</figcaption>
</figure>

<div class="thm" id="thm-36-3" data-status="proved" data-uses="36.1 36.2">

**Theorem 36.3 (parity with 2*k* levels).** Let *m* ≥ 2, *k* ≥ 1, and *n* = $`m^k`$. The parity of *n* bits has a circuit with wide gates, with depth 2*k* and fewer than *n* × ($`2^{m-1}`$ + 1) gates.

</div>
<div class="proof">

1. In each round, cut the present signals into blocks of *m*, and replace each block by its parity. By Theorem 36.2, one block needs $`2^{m-1}`$ "and" gates and one "or" gate, with depth 2. After *k* rounds, one signal is left. It is the parity of all bits.
2. There are $`m^{k-1} + m^{k-2} + \dots + 1`$ blocks. This is $`(m^k - 1)/(m - 1) \le n - 1`$.

</div>

For 64 bits, a program gives these numbers:

```text
block size m   depth                 gates
          64       2 9,223,372,036,854,775,809
           8       4                 1,161
           4       6                   189
           2      12                   189

```

With *m* = 2, the size is less than 3*n*, but the depth is 2 log₂ *n*, so it grows. With a fixed number of rounds *k*, the block size is $`m = n^{1/k}`$, and then the size is about $`2^{n^{1/k}}`$. This is much smaller than $`2^n`$, but still larger than each polynomial. Is there a cleverer way, with a fixed depth *and* a polynomial number of gates?

For addition, there is one. In Chapter 30, we added with depth about 2 log₂ *n*. With wide gates, five levels are enough for numbers of any length:

<div class="thm" id="thm-36-4" data-status="proved" data-uses="36.1 36.2">

**Theorem 36.4 (addition is flat).** For each *n* ≥ 1, there is a circuit with wide gates, with depth 5 and at most *n*² + 8*n* gates, that adds two numbers with *n* bits.

</div>
<div class="proof">

1. Let $`a_i`$ and $`b_i`$ be the bits, with *i* = 0 for the lowest place. A carry goes into place *i* + 1 if and only if for some *j* ≤ *i*: both bits at place *j* are 1 (here the carry is born), and at each of the places *j* + 1, ..., *i*, at least one bit is 1 (it is passed on).
2. *Level 1:* $`p_i = a_i \vee b_i`$ for each *i*. These are *n* gates.
3. *Level 2:* for each pair *j* ≤ *i*, the "and" of $`a_j`$, $`b_j`$, $`p_{j+1}`$, ..., $`p_i`$. These are *n*(*n* + 1)/2 gates.
4. *Level 3:* the carry $`c_{i+1}`$ is the "or" of these gates for *j* = 0, ..., *i*. These are *n* gates.
5. *Levels 4 and 5:* the sum bit number *i* is the parity of the three signals $`a_i`$, $`b_i`$, and $`c_i`$ (for *i* = 0, of two signals). By Theorem 36.2, this needs at most 4 + 1 gates. The highest bit of the sum is $`c_n`$.
6. Together: at most *n* + *n*(*n* + 1)/2 + *n* + 5*n* ≤ *n*² + 8*n* gates.

</div>

So adding is flat, although a carry can travel through all places. The rest of the chapter shows that parity is not.

### Check yourself

1. How many gates does the parity of 27 bits need with blocks of 3? What is the depth?
2. Show that "is *a* < *b*?" for numbers with *n* bits is in AC$`^0`$.
3. Why does Theorem 36.2 not say anything about depth 3?

<details><summary>Answers</summary>

1. There are 9 + 3 + 1 = 13 blocks with 4 + 1 gates each: 65 gates, depth 6.
2. *a* < *b* if there is a place *i* with $`a_i`$ = 0, $`b_i`$ = 1, and all higher places are equal. "$`a_j = b_j`$" is an "or" of two "and" gates. Then one "and" for each *i*, and one "or": depth 4, about 3*n* + *n* + 1 gates.
3. The proof looks at one "and" gate that knows only inputs. With three levels, an "and" gate can have other gates as inputs. Then it can depend on all bits and still give 1 for many inputs.

</details>

## 36.2 From a flat circuit to a polynomial

How can one prove something about *all* flat circuits? The idea of Alexander Razborov and Roman Smolensky (1987, [1], [2]) is to translate the circuit into something for which we have good tools: a polynomial with a small degree.

We calculate in the field $`\mathbb{F}_3`$, with the numbers 0, 1, 2, where 1 + 2 = 0. "Not *v*" is easy: 1 − *v*. It has degree 1. But an "and" of *m* signals is the product $`v_1 v_2 \cdots v_m`$, with the degree *m*. This is far too large.

Here comes the trick: allow *errors*, and use coins. Suppose that you want to know whether there is a 1 among many signals. Choose a random set of the signals and add them up, modulo 3. If all signals are 0, the sum is 0. If there is a 1, the sum is often not 0. Repeat this a few times.

<figure>
<img src="../figures/fig36-3.svg" width="680" alt="Eight signals with three ones. Three random sets give the sums 0, 2, and 1 modulo 3. One sum that is not zero proves that there is a one.">
<figcaption><b>Figure 36.3</b> An "or" with eight inputs, replaced by three random sums. In the first round, three ones give the sum 0 modulo 3, and we see nothing. In the next two rounds, we see that there is a one.</figcaption>
</figure>

<div class="thm" id="thm-36-5" data-status="proved" data-uses="27.1 27.8">

**Theorem 36.5 (random sums).** Let $`v_1, \dots, v_m`$ be signals with the values 0 and 1, and *l* ≥ 1. Choose sets $`S_1, \dots, S_l`$ of numbers from 1 to *m*: for each set and each number, toss a fair coin to decide whether the number is in the set. Let

```math
Q(v) = 1 - \prod_{j=1}^{l} \Bigl(1 - \bigl(\textstyle\sum_{i \in S_j} v_i\bigr)^2\Bigr) \quad \text{in } \mathbb{F}_3.
```

For all choices of the sets, *Q* is a polynomial of degree at most 2*l*, and its value is 0 or 1. For each fixed *v*, the value is different from $`v_1 \vee \dots \vee v_m`$ with a probability of at most $`2^{-l}`$.

</div>
<div class="proof">

1. In $`\mathbb{F}_3`$, we have 0² = 0, 1² = 1, and 2² = 1. So each square is 0 or 1. Then each factor is 1 or 0, and so are the product and *Q*. Each factor has degree at most 2.
2. If all $`v_i`$ are 0, all sums are 0, and *Q* = 0. This is right with certainty.
3. Now let $`v_i`$ = 1 for some *i*. Look at one round. Fix the coins for all other numbers. Let *s* be the sum without *i*. If *i* is in the set, the sum is *s* + 1, otherwise *s*. At most one of these two is 0 in $`\mathbb{F}_3`$. So the sum is 0 with a probability of at most 1/2.
4. *Q* is 0 only if all *l* sums are 0. The rounds are independent, so the probability is at most $`2^{-l}`$.

</div>

The degree does not depend on *m*. That is the whole point: a gate with a million inputs becomes a polynomial of degree 2*l*, with a small error.

Now we do this for each gate of the circuit.

<figure>
<img src="../figures/fig36-4.svg" width="680" alt="All inputs as a bar. Each gate makes a mistake on a small part of the inputs. On all other inputs, the polynomial and the circuit agree.">
<figcaption><b>Figure 36.4</b> Why the errors do not grow too much. Each gate has its own small set of bad inputs. Outside of all these sets, everything is right.</figcaption>
</figure>

<div class="thm" id="thm-36-6" data-status="proved" data-uses="27.2 36.1 36.5">

**Theorem 36.6 (flat circuits are nearly polynomials).** Let *C* be a circuit with wide gates, with *n* inputs, one output, *s* gates, and depth at most *d*. For each *l* ≥ 1, there is a polynomial *q* in *n* variables over $`\mathbb{F}_3`$, with degree at most $`(2l)^d`$, that has the same value as *C* for at least $`(1 - s/2^l) \cdot 2^n`$ of the $`2^n`$ inputs.

</div>
<div class="proof">

1. Choose for each gate its own random sets, as in Theorem 36.5. Go through the gates from the inputs to the output, and give each signal a polynomial. An input is the polynomial $`x_i`$. If a signal has the polynomial *v*, its negation has 1 − *v*. An "or" gate gets the polynomial *Q* of its input signals. An "and" gate gets 1 − *Q* of the *negated* input signals, because "all are 1" means "no negation is 1".
2. *Degree.* An input and its negation have degree 1. A gate without inputs is a constant, so its degree is at most 0. If all inputs of a gate have a degree of at most *D*, the gate has a degree of at most 2*lD*. (The zero polynomial has a degree of "at most *D*" for each *D* ≥ 0, see Section 27.4.) So after *d* levels, the degree is at most $`(2l)^d`$.
3. *Errors.* Fix an input *x*. Let $`v_1, \dots, v_m`$ be the *true* values that arrive at a gate *g* in the circuit for this *x*. Call *g* bad for *x* if its own polynomial from step 1 gives a wrong value for these true values. By Theorem 36.5, this happens with a probability of at most $`2^{-l}`$.
4. If no gate is bad for *x*, all polynomials have the right values at *x*: the first gate gets true values and gives the right one, so the second gate gets true values, and so on.
5. So the probability that the output is wrong for *x* is at most $`s/2^l`$ (the probabilities of the *s* gates are added up).
6. This holds for each *x*. So the *expected* number of wrong inputs is at most $`2^n \cdot s/2^l`$ (Theorem 27.2). So for at least one choice of all the sets, at most so many inputs are wrong. Fix this choice. Now there are no coins any more, and *q* is the polynomial of the output.

</div>

Here is an experiment with the parity of 9 bits, with blocks of 3 (20 gates, depth 4). For each *l*, we made 40 random choices and tried all 512 inputs:

```text
rounds   wrong inputs   bound   best choice
     1         50.0 %    100 %       50.0 %
     2         49.6 %    100 %       45.3 %
     3         44.9 %    100 %       31.2 %
     4         31.1 %    100 %       12.5 %
     5         19.0 %     62 %        0.0 %
     6         12.5 %     31 %        0.0 %
     7          5.2 %     16 %        0.0 %
     8          2.5 %      8 %        0.0 %

```

The true errors are clearly smaller than the bound $`s/2^l`$. But the bound is all that we need.

### Check yourself

1. Why do we not use one random set for *all* gates?
2. A circuit has 1000 gates and depth 3. We want the polynomial to be right for at least 90 percent of the inputs. Which *l* is enough, and what is the degree?
3. In step 3, why do we speak about the *true* values, and not about the values of the polynomials?

<details><summary>Answers</summary>

1. We could. In steps 3 and 5, we only need that each single gate is bad with a small probability. Adding up probabilities does not need independence. (Gates with different numbers of inputs would use different parts of the coins.) But different sets are simpler to describe.
2. 1000/$`2^l`$ ≤ 0.1 means $`2^l`$ ≥ 10,000, so *l* = 14. The degree is at most 28³ = 21,952. So this says something only if the number of variables is larger.
3. The true values are fixed when *x* is fixed. They do not depend on the coins, so Theorem 36.5 applies. The values of the polynomials depend on the coins of earlier gates.

</details>

## 36.3 Parity has no such polynomial

Now we show the opposite for parity: a polynomial with a small degree is wrong for many inputs. This part is a small miracle.

Change the names of the bits: write *y* = 1 for the bit 0, and *y* = −1 for the bit 1. Then the *product* of all signs is 1 if the number of ones is even, and −1 if it is odd. So parity is the product $`y_1 y_2 \cdots y_n`$, the term with the largest possible degree.

If parity had the degree *D* on some set of inputs, then *every* function would have a rather small degree there. For a long product is the product of *all* signs times the few that are missing:

<figure>
<img src="../figures/fig36-5.svg" width="680" alt="Left: the eight inputs of three bits with the product of the signs. Right: a product of four of five signs is the parity times the missing sign.">
<figcaption><b>Figure 36.5</b> Left: parity is a product of signs. Right: a term with many signs can be exchanged for a term with few signs, if one knows parity. This works because each sign times itself is 1.</figcaption>
</figure>

But there are too many functions for so few polynomials.

<div class="thm" id="thm-36-7" data-status="proved" data-uses="27.8">

**Theorem 36.7 (Smolensky's counting argument).** Let *q* be a polynomial in *n* variables over $`\mathbb{F}_3`$ with degree at most *D*. Let *G* be the set of all *x* ∈ {0, 1}$`^n`$ for which *q*(*x*) is the parity of *x*. Then

```math
|G| \le \sum_{0 \le i \le (n + D)/2} \binom{n}{i}.
```

</div>
<div class="proof">

1. *New variables.* Let $`y_i = 1 + x_i`$ in $`\mathbb{F}_3`$. For $`x_i`$ = 0, this is 1. For $`x_i`$ = 1, it is 2 = −1. So $`y_i^2`$ = 1 for all inputs. The product $`y_1 y_2 \cdots y_n`$ is 1 if *x* has an even number of ones, and 2 otherwise. So it is 1 + parity(*x*).
2. Put $`x_i = y_i - 1`$ into the polynomial 1 + *q*. We get a polynomial *r* in the variables $`y_i`$ with degree at most *D*. On *G*, it has the same value as $`y_1 y_2 \cdots y_n`$.
3. *Each function h from G to $`\mathbb{F}_3`$ is a polynomial in the $`y_i`$ in which no variable has a power above 1.* For a place *a* ∈ *G*, multiply for each *i* the factor $`x_i`$ if $`a_i`$ = 1, and $`1 - x_i`$ if $`a_i`$ = 0. This product is 1 at *a* and 0 at all other places. Take the sum of these products, each one multiplied by *h*(*a*), and then write $`y_i - 1`$ for $`x_i`$. Each product contains each variable in only one factor.
4. *Long terms become short.* Take a term $`\prod_{i \in T} y_i`$ with more than (*n* + *D*)/2 variables. Because $`y_i^2 = 1`$, it has the same value as $`(y_1 \cdots y_n) \cdot \prod_{i \notin T} y_i`$. On *G*, this is $`r(y) \cdot \prod_{i \notin T} y_i`$. Its degree is at most *D* + (*n* − |*T*|) < *D* + *n* − (*n* + *D*)/2 = (*n* + *D*)/2.
5. Multiply out, and replace each $`y_i^2`$ by 1. This does not make the degree larger. So on *G*, each function *h* is equal to a polynomial whose terms have at most (*n* + *D*)/2 different variables, each with the power 1.
6. *Count.* Let *N* be the number of such terms, that is, the sum in the theorem. There are $`3^N`$ such polynomials, because each coefficient is 0, 1, or 2. There are $`3^{|G|}`$ functions from *G* to $`\mathbb{F}_3`$. Different functions need different polynomials. So |*G*| ≤ *N*.

</div>

<figure>
<img src="../figures/fig36-6.svg" width="680" alt="The binomial numbers for n = 100. The terms with at most 52 of 100 variables are 69 percent of all.">
<figcaption><b>Figure 36.6</b> The number of terms for <i>n</i> = 100, sorted by their length. With <i>D</i> = 0, we would count a little more than one half (54 percent). A small <i>D</i> adds only a few columns.</figcaption>
</figure>

For very small *n*, a program can try all polynomials and compare with the bound:

```text
n   degree   best polynomial   bound   all places
3        1                 6       7            8
3        2                 7       7            8
4        1                10      11           16
4        2                14      15           16

```

Now we put the two halves together.

<div class="thm" id="thm-36-8" data-status="proved" data-uses="3.1 3.13 36.6 36.7">

**Theorem 36.8 (parity is not flat).** Let *n* ≥ 100 and *d* ≥ 1. Each circuit with wide gates and depth at most *d* that calculates the parity of *n* bits has more than

```math
\frac{1}{14} \cdot 2^{B/2} \quad \text{gates, with } B = \Bigl(\frac{\sqrt{n}}{2}\Bigr)^{1/d}.
```

So for a fixed depth, the size grows faster than each polynomial, and the parity language is not in AC$`^0`$. (First proved by Miklós Ajtai [3] and by Merrick Furst, James Saxe, and Michael Sipser [4], with other methods.)

</div>
<div class="proof">

1. *The largest binomial number is at most $`2^n/\sqrt{n}`$.* First, $`\binom{2m}{m} \le 4^m/\sqrt{3m+1}`$ for all *m* ≥ 0, by induction. For *m* = 0, both sides are 1. From *m* to *m* + 1, the left side is multiplied by $`\frac{2(2m+1)}{m+1} = 4 \cdot \frac{2m+1}{2m+2}`$. So we need $`\bigl(\frac{2m+1}{2m+2}\bigr)^2 \le \frac{3m+1}{3m+4}`$. Multiply out: (2*m* + 1)²(3*m* + 4) = 12*m*³ + 28*m*² + 19*m* + 4, and (2*m* + 2)²(3*m* + 1) = 12*m*³ + 28*m*² + 20*m* + 4. The first is not larger.
2. For *n* = 2*m* ≥ 2, the largest number is $`\binom{2m}{m} \le 2^n/\sqrt{3m+1} \le 2^n/\sqrt{n}`$. For *n* = 2*m* − 1, it is $`\binom{2m-1}{m} = \frac{1}{2}\binom{2m}{m} \le 2^n/\sqrt{3m+1} \le 2^n/\sqrt{n}`$.
3. *A small degree is wrong for 15 percent.* Let *D* ≤ √*n*/2. Look at the sum in Theorem 36.7. The terms with *i* < *n*/2 give at most half of $`2^n`$, because each one has a partner *n* − *i* of the same size. The terms with *n*/2 ≤ *i* ≤ (*n* + *D*)/2 are at most *D*/2 + 1 terms. So $`|G|/2^n \le \frac{1}{2} + \frac{D/2 + 1}{\sqrt{n}} \le \frac{1}{2} + \frac{1}{4} + \frac{1}{\sqrt{n}} \le 0.85`$, because *n* ≥ 100.
4. Now take a circuit for parity with *s* gates and depth at most *d*. If *B* < 2, the number in the theorem is smaller than 2/14, and the circuit has at least one gate. So let *B* ≥ 2.
5. Let *l* = ⌊*B*/2⌋ ≥ 1. By Theorem 36.6, there is a polynomial with degree at most $`(2l)^d \le B^d = \sqrt{n}/2`$ that has the same value as the circuit, which is the parity, for at least $`(1 - s/2^l) \cdot 2^n`$ inputs.
6. By step 3, $`1 - s/2^l \le 0.85`$. So $`s \ge 0.15 \cdot 2^l \gt 0.15 \cdot 2^{B/2 - 1} = 0.075 \cdot 2^{B/2} \gt \frac{1}{14} 2^{B/2}`$.
7. *Faster than each polynomial.* For a fixed *d*, *B*/2 is a constant times $`n^{1/(2d)}`$. Let $`z = n^{1/(2d)}`$. A polynomial in *n* is a polynomial in *z*. By Theorem 3.13, the exponential function becomes larger. (That theorem speaks of whole numbers. Round *z* down: this changes the exponential function only by a constant factor, and the polynomial of *z* + 1 is still a polynomial.)

</div>

Look at what the proof gives for free: such a circuit is not only wrong *somewhere*. Let *n* ≥ 100 and *B* ≥ 2, and take *l* as in step 5. A circuit with depth *d* and at most $`2^l/100`$ gates is right for at most 85 + 1 percent of all inputs, so it is wrong for at least 14 percent. It cannot even guess parity well.

And look at the numbers honestly. For *n* = 10⁶ and *d* = 3, *B* is 7.9, and the theorem says "more than 1.1 gates". It becomes strong only for astronomical *n*. The theorem is about *growth*. The truth is much closer to the construction of Theorem 36.3. Johan Håstad found the right exponent with a different method:

<div class="thm" id="thm-36-9" data-status="cited" data-uses="36.1">

**Theorem 36.9 (Håstad, 1986 [5]).** For each *d* ≥ 2, there is a constant *c* > 0 such that for all large *n*, each circuit with wide gates and depth *d* for the parity of *n* bits has at least $`2^{c \cdot n^{1/(d-1)}}`$ gates.

</div>

This cannot be improved, except for the constant: with a slightly more careful construction than in Theorem 36.3, depth *d* is enough for about $`2^{n^{1/(d-1)}}`$ gates (question 7 of the quiz).

### Check yourself

1. Where does the proof of Theorem 36.7 use that the field has the numbers 1 and −1 with 1 ≠ −1?
2. Why must the proof fail for the function "is there a 1?"? Which step?
3. A student wants a polynomial of degree 1 that is right for the parity of 4 bits as often as possible. Look at the program output. How often can it be right?

<details><summary>Answers</summary>

1. In step 1. In $`\mathbb{F}_2`$, −1 = 1, and there are no signs. Over $`\mathbb{F}_2`$, parity is $`x_1 + \dots + x_n`$, a polynomial of degree 1! So the theorem is false there.
2. "Is there a 1?" is not a product of signs. The constant polynomial 1 is right for all inputs but one. So step 4, "long terms become short", has nothing to start with.
3. For at most 10 of 16 inputs. The bound gives 11.

</details>

## 36.4 What else is not flat?

One hard problem gives more, with translations. If multiplication were flat, we could use it to calculate parity.

<figure>
<img src="../figures/fig36-7.svg" width="680" alt="Bits 1, 0, 1, 1 in blocks of three binary digits, multiplied by a number with a one in each block. The middle block of the product is 011, the number of ones.">
<figcaption><b>Figure 36.7</b> One multiplication counts bits. Each bit of <i>x</i> gets its own block of digits. The school method adds up shifted copies, and in the middle, all copies meet.</figcaption>
</figure>

<div class="thm" id="thm-36-10" data-status="proved" data-uses="36.1 36.8">

**Theorem 36.10 (multiplication and majority).** There are no circuits with wide gates, constant depth, and polynomial size

(a) for the product of two numbers with *n* bits;

(b) for the *majority* of *n* bits: "are more than half of them 1?"

</div>
<div class="proof">

1. *Constants are free.* If we fix some inputs of a circuit to 0 or 1, we can simplify it: an "and" with an input 0 becomes the constant 0, and an input 1 of an "and" can be removed; the same for "or". Neither the size nor the depth grows.
2. *(a)* Let *k* be a number with $`2^k \gt n`$, for example the number of binary digits of *n*. Let *a* be the number with the bit $`x_i`$ at the place *ik*, for *i* = 0, ..., *n* − 1, and zeros at all other places. Let *b* be the fixed number with ones at the places *ik*. Then *a* × *b* is the sum of all $`x_i \cdot 2^{(i+j)k}`$. So if we write the product in blocks of *k* digits, block number *t* contains the number of all pairs *i* + *j* = *t* with $`x_i`$ = 1. This is at most *n* < $`2^k`$, so no carry leaves a block.
3. Block number *n* − 1 contains the number of *all* ones: for each *i*, there is exactly one *j* = *n* − 1 − *i*. Its lowest digit is the parity. So a circuit for the product of numbers with *nk* bits gives one for the parity of *n* bits, with the same depth and size. Since *nk* ≤ *n*², a polynomial in *nk* is at most a polynomial in *n*. This contradicts Theorem 36.8.
4. *(b)* For 1 ≤ *j* ≤ *n*, add *n* + 1 − *j* ones and *j* zeros to the *n* bits. Now there are 2*n* + 1 bits. More than half of them are 1 if and only if at least *n* + 1 are 1. This means: at least *j* of the old bits are 1. Let $`t_j`$ be this signal, and let $`t_{n+1}`$ = 0.
5. The parity is 1 if and only if for some odd *j*, exactly *j* bits are 1, that is, $`t_j \wedge \neg t_{j+1}`$. So from *n* circuits for the majority of 2*n* + 1 bits, we get parity with two more levels and at most *n* + 1 more gates. This contradicts Theorem 36.8.

</div>

So addition is flat, and multiplication is not. This is a *proved* difference between two operations that you learned at school. (With gates of two inputs, multiplication has depth *O*(log *n*), see Section "From idea to use". So each bit of the product is in NC$`^1`$. How do the two classes compare? A wide gate with polynomially many inputs can be replaced by a tree of small gates with depth *O*(log *n*). So each language in AC$`^0`$ has circuits with polynomial size and depth *O*(log *n*), and parity shows that the other direction is false. But note one difference in the definitions: Definition 30.9 also asks for a program that writes the circuits, and Definition 36.1 does not. So we have AC$`^0`$ ⊆ NC$`^1`$ only if we ask for the same in both, or in neither.)

**Stronger gates.** Let us give the circuits more power: a new kind of gate that counts modulo 3.

<div class="thm" id="thm-36-11" data-status="proved" data-uses="36.5 36.6 36.7 36.8">

**Theorem 36.11 (counting modulo 3 does not help).** Allow also gates with any number of inputs that give 1 if the number of ones among their inputs is *not* divisible by 3, and 0 otherwise. Then Theorem 36.8 is still true, with the same bound.

</div>
<div class="proof">

1. Give such a gate the polynomial $`(v_1 + \dots + v_m)^2`$ in $`\mathbb{F}_3`$. It is 0 if the sum is divisible by 3, and otherwise 1. So this gate is never bad. The degree is multiplied by 2 ≤ 2*l*.
2. So Theorem 36.6 holds for these circuits, with the same numbers. The rest of the proof speaks only about polynomials.

</div>

This is remarkable. Counting modulo 3 looks very similar to counting modulo 2, and still the one does not help for the other. Smolensky showed it for all pairs of different primes [2]. (Razborov had treated gates for parity, over $`\mathbb{F}_2`$, and shown that then *majority* is hard [1].)

What about gates that count modulo 6? They can count modulo 2 *and* modulo 3. Now there is no field that fits, because 2 × 3 = 0 modulo 6, and the proof breaks down. Until today (December 2026), as far as we know, nobody has an accepted proof that such flat circuits of polynomial size cannot solve *every* problem in NP. This is a small-looking step, and it has been open since 1987. The best result goes a different way:

<div class="thm" id="thm-36-12" data-status="cited" data-uses="19.7 36.1">

**Theorem 36.12 (Williams 2011 [6], Murray and Williams 2018 [7]).** Let *m* ≥ 2. Allow also gates that give 1 if the number of ones is not divisible by *m*. Not every language that a machine with guesses decides in time $`2^{(\log n)^k}`$, for some constant *k*, has such circuits with constant depth and polynomial size.

</div>

The method of Ryan Williams is surprising. He first finds a *faster program*, which decides whether such a circuit has any input with the value 1, slightly faster than by trying all inputs. Then he shows: if all these hard languages had small circuits of this kind, this program would make a simulation possible that is too fast: a time hierarchy theorem for machines with guesses forbids it. So a good algorithm gives a proof that something is hard.

### Check yourself

1. Is "is the number of ones divisible by 4?" in AC$`^0`$?
2. Is "are there at least 5 ones?" in AC$`^0`$?
3. Your processor counts the ones in a word with a multiplication (Figure 36.7). Does Theorem 36.10 say that this multiplication takes long?

<details><summary>Answers</summary>

1. No. Add one, two, or three fixed ones to the word to find out whether the number of ones is 0, 1, 2, or 3 modulo 4. It is odd if it is 1 or 3. So this would give a flat circuit for parity.
2. Yes. Take an "or" over all choices of 5 places, with an "and" for each. These are fewer than *n*⁵ gates. For a *fixed* number, this is a polynomial. For "at least *n*/2", it is not.
3. No. For a fixed word length, everything is constant. The theorem says how the size must grow if the depth stays the same and the words get longer. Real multipliers get deeper.

</details>

## 36.5 Why this does not prove P ≠ NP

The proof for parity has a clear plan. Find a property that functions with small circuits do not have ("no polynomial of small degree is nearly always right"). Show that your function has it. For all circuits with polynomial size, instead of flat ones, we need a stronger property. Then we show that SAT has it, and P ≠ NP is proved.

In 1994, Alexander Razborov and Steven Rudich asked what all known proofs of this kind have in common [8]. They found two things. First, the property is *easy to test*, if one has the whole table of the function. Second, it is *common*: many functions have it, not only the one that we want to talk about. For parity, one can see the second point by counting as in step 6 of Theorem 36.7: there are few polynomials with a small degree, so nearly all functions are far away from all of them.

And the first point? To try all polynomials would take too long. But there is a property with a quick test, also from [8, Section 3.2.1]. Let *n* be odd, and write the bits and the values of *f* as 1 and −1, as in Theorem 36.7. Take all products of fewer than *n*/2 variables. There are $`2^{n-1}`$ of them. Take each of them a second time, multiplied by *f*. So we have $`2^n`$ tables with $`2^n`$ numbers each. The property is: *the rank of these tables, as rows over* $`\mathbb{F}_3`$, *is at least* $`\frac34 \cdot 2^n`$. Elimination calculates the rank in polynomial time in $`2^n`$. Now look at its three sides:

- A function that agrees with a polynomial *g* of small degree *D* at nearly all places does *not* have the property. At the places where *f* = *g*, all rows are combinations of terms with fewer than *n*/2 + *D* variables. If *D* is small against √*n*, these are not much more than half of all terms. The few other places can add only a little.
- Parity has it, with the full rank $`2^n`$: parity times a short term is a long term (Figure 36.5), so we get all terms.
- It is common: at least half of all functions have it. You prove this in quiz question 17.

<div class="thm" id="thm-36-13" data-status="definition" data-uses="19.7 30.1">

**Definition 36.13 (natural property).** For each *n*, let $`Q_n`$ be a set of functions from {0, 1}$`^n`$ to {0, 1}. Together, they are a **natural property against polynomial circuits** if there is a constant *c* such that

- *easy to test:* a program gets the table of a function *f* with $`2^n`$ bits, and decides in time $`2^{cn}`$ whether *f* is in $`Q_n`$;
- *common:* for all large *n*, at least the part $`2^{-cn}`$ of all $`2^{2^n}`$ functions is in $`Q_n`$;
- *useful:* for each polynomial *p* and all large *n*, no function in $`Q_n`$ has a circuit with at most *p*(*n*) gates.

</div>

The time $`2^{cn}`$ is polynomial in the length of the table. And "common" is a weak condition: one in $`2^{cn}`$ functions is enough.

Now comes the connection to cryptography. A **pseudorandom function** is a function *F*(*k*, *x*) that is easy to calculate, but if the key *k* is random and secret, then *F*(*k*, ·) looks like a completely random function to everybody who asks for its values. (Chapter 38 treats them in detail. The encryption method AES is believed to behave nearly in this way, for its fixed size.) Such a function has small circuits. And it looks like a random function. This is exactly what a natural property would destroy:

<figure>
<img src="../figures/fig36-8.svg" width="680" alt="All functions of n bits as a large box. The functions with small circuits are a tiny region. A natural property covers a visible part of the box and avoids the tiny region. Pseudorandom functions lie inside the tiny region but look like random points.">
<figcaption><b>Figure 36.8</b> A natural property covers many random functions, but no function with small circuits. So it separates true random functions from pseudorandom ones.</figcaption>
</figure>

<div class="thm" id="thm-36-14" data-status="proved" data-uses="27.1 30.5 36.13">

**Theorem 36.14 (natural proofs; Razborov and Rudich).** Suppose there is a function *F* that gives for each key *k* with *m* bits and each word *x* with *m* bits one bit *F*(*k*, *x*), such that

- a program calculates *F* in polynomial time, and
- there is a number *δ* > 0 such that the following is true for each program with coins that may ask for values and that runs for at most $`2^{m^\delta}`$ steps. For all large *m*, it says 1 with nearly the same probability in two cases, with a difference of less than $`2^{-m^\delta}`$: its questions are answered by *F*(*k*, ·) for a random key *k*; or they are answered by a function that was chosen uniformly from *all* functions from *m* bits to one bit.

Then there is no natural property against polynomial circuits.

</div>
<div class="proof">

1. Suppose that there is one, with the constant *c*. For a number *m*, let *n* = ⌊$`m^{\delta/2}`$⌋. We may make *δ* smaller, so let it be a fraction and at most 1. Then *n* is easy to calculate, and *n* ≤ *m*.
2. *The program.* Ask for the values at all words $`x0^{m-n}`$ with *x* ∈ {0, 1}$`^n`$. These are $`2^n`$ questions. They give the table of a function *f* with *n* bits. Say 1 if and only if *f* is in $`Q_n`$.
3. *Time.* The questions and the test need at most $`2^{c'n}`$ steps for some constant *c*′ and all large *m* (writing a question needs about *m* steps, and *m* < $`(n+1)^{2/\delta}`$ is a polynomial in *n*). Since *n* ≤ $`m^{\delta/2}`$, this is at most $`2^{m^\delta}`$ for all large *m*.
4. *Random function.* If the answers come from a uniform random function, all values are independent fair coins, so *f* is uniform among all functions of *n* bits. The property is common, so the program says 1 with a probability of at least $`2^{-cn}`$.
5. *Pseudorandom function.* If the answers come from *F*(*k*, ·), then *f*(*x*) = *F*(*k*, $`x0^{m-n}`$). By Theorem 30.5(a), the program for *F* becomes a circuit for each length, with polynomial size in *m*, because *k* and *x* together have only 2*m* bits. Fix the bits of *k* and the zeros as constants. So *f* has a circuit with at most *p*(*m*) gates, for a polynomial *p* that does not depend on *k*. Since *m* < $`(n+1)^{2/\delta}`$, this is at most a polynomial in *n*. The property is useful, so for all large *n*, *f* is not in $`Q_n`$. The program never says 1.
6. So the difference of the probabilities is at least $`2^{-cn} \ge 2^{-c \cdot m^{\delta/2}}`$. For all large *m*, this is more than $`2^{-m^\delta}`$. This contradicts the second hypothesis.

</div>

The length of the key matters. We took *m* bits, and any fixed polynomial in *m* would do. Without a limit, the hypothesis would be true for a silly reason, and the proof would break (quiz question 16).

Read this again slowly. The harder we believe that cryptography is, the *less* we can hope for a simple proof that circuits are weak. A proof that shows "this function is hard" by a common and testable property would also be a method to tell each such function *F* from true randomness.

What does the theorem *not* say?

- It does not say that P ≠ NP cannot be proved. It says that a natural property is not the way (if *F* exists).
- It has a hypothesis. We believe that such functions *F* exist, but nobody has proved it. In particular, the hypothesis implies P ≠ NP.
- It does not contradict the proof for parity. This property is useful only against *flat* circuits. And flat circuits are too weak to calculate a good pseudorandom function of this kind: by [13], a program can learn too much about them from their values.

Now we have seen two barriers. A proof of P ≠ NP must avoid the first one, and also the second one if the function *F* exists. There is a third one from 2009:

| barrier | what cannot work | an example that gets around it |
|---|---|---|
| relativization (Theorem 26.10, 1975) | proofs that stay right if all machines get the same help | IP = PSPACE (Chapter 33) |
| natural proofs (Theorem 36.14, 1994) | properties that are common and easy to test | diagonal arguments: they speak about *one* special function |
| algebrization (Aaronson and Wigderson, 2009 [9]) | proofs that stay right if the help is also given in the form of polynomials | Theorem 36.12 |

The method of Williams avoids the first and the third one, because it uses details of the circuits. It also uses a diagonal argument, so it does not look natural. But for the circuits in his theorem, it is not even clear whether the second barrier exists: nobody knows whether such circuits can calculate a pseudorandom function. At the moment, however, it reaches only classes that are much larger than NP.

### Check yourself

1. "The function *f* needs large circuits." Is this property, for example "more than $`2^{n/2}`$ gates", common? Is it useful? What is the problem?
2. Suppose somebody proves tomorrow that no pseudorandom functions exist. Is this good news for people who want to prove P ≠ NP?
3. Why does the proof use only the first *n* bits of the input, and not all *m*?

<details><summary>Answers</summary>

1. It is common, by Shannon's Theorem 30.3, and useful. But is it easy to test? One would have to find out whether a table has a small circuit. By the theorem, if *F* exists, this test needs more than polynomial time in the length of the table.
2. Theorem 36.14 would no longer stand in the way. But then one-way functions do not exist, either (Chapters 37 and 38), so there is no cryptography with keys as we know it. And if P = NP, there is nothing to prove.
3. The table must be small enough to be written down in the allowed time $`2^{m^\delta}`$. The table for all *m* bits has $`2^m`$ entries, which is too many if *δ* < 1.

</details>

## From idea to use

**Where the question came from.** Furst, Saxe, and Sipser did not want to build chips. They asked whether the polynomial hierarchy is different from PSPACE, at least in some world with help (Chapter 26). In such a world, a machine on level *k* of the hierarchy is like a flat circuit of about *k* levels: ∃ is an "or" and ∀ is an "and" over exponentially many choices, and the inputs are the answers of the helper. PSPACE can calculate the parity of all answers. So a strong bound for parity gives a world in which PH ≠ PSPACE. Andrew Yao proved a bound that was strong enough in 1985 [10], and Håstad made it nearly perfect a year later.

**Adding and multiplying in chips.** Real gates have few inputs, so nobody builds the adder of Theorem 36.4 directly. But designers use the same formula for groups of about four bits (*carry lookahead*). For multiplication, Christopher Wallace described in 1964 a tree that adds up all shifted copies with a depth of about log *n* [11]. Theorem 36.10 says that a depth that grows is necessary, if the size shall stay reasonable, even with gates of any width.

**Counting ones with one multiplication.** The trick of Figure 36.7 is in the Linux kernel. Its function for counting ones first counts within each byte, and then, on machines with a fast multiplier, it calculates `(w * 0x0101010101010101ul) >> 56` [12]. The top byte of the product is the sum of all eight bytes.

**Learning.** Nathan Linial, Yishay Mansour, and Noam Nisan showed that flat circuits are close to polynomials of small degree in a second sense, and that one can therefore learn an unknown flat circuit from random examples (all inputs equally likely, and a few mistakes allowed), in time $`n^{(\log n)^{O(1)}}`$ [13]. This was the beginning of a whole field of learning theory. We do not know a product that uses this algorithm.

**Neural networks.** The networks behind today's language models have a fixed number of layers, no matter how long the text is. So it is natural to compare them with flat circuits. If each *attention* step may look at only one place (*hard attention*), such a network can recognize only languages in AC$`^0`$. So it cannot recognize parity, or whether brackets are balanced, for all lengths (Yiding Hao, Dana Angluin, and Robert Frank, 2022 [14]). If attention may take averages, the network can count, and is as strong as some flat circuits with majority gates, but not stronger (for the model of William Merrill, Ashish Sabharwal, and Noah Smith, 2022 [15]). These are statements about idealized models. But they fit a practical observation: writing down intermediate steps helps. One reason may be that it gives more depth.

**What has no direct use.** The bound for parity itself: nobody wants to build flat parity circuits. And the theorem about natural proofs is used only by people who try to prove lower bounds. It has saved them much time.

## Summary

- With wide gates, addition needs only five levels. Parity with a constant number of levels needs more gates than each polynomial.
- The proof has two halves. A flat circuit is nearly a polynomial of small degree over $`\mathbb{F}_3`$ (random sums). Parity is far from each such polynomial (each long term would become short, and then there would be more functions than polynomials).
- Translations give the same for multiplication and majority. Gates that count modulo 3 do not help. For gates that count modulo 6, little is known.
- A natural property is easy to test, common, and useful against small circuits. If strong pseudorandom functions exist, there is none.

*To read more.* Arora and Barak treat this in their Chapters 14 and 23, with the same method for parity, and also with Håstad's switching lemma, which we only cite. We leave out: the switching lemma, bounds for monotone circuits (without negations), and the details of Williams' method.

## Lab 36: Flat circuits

**Goal.** Build flat circuits, turn them into polynomials, and use one problem to solve another. **Time:** about 4 hours. You can stop after each part. **Files:** [lab-36.zip](https://leorium.com/toc/downloads/lab-36.zip). Unpack it, and open a terminal in its folder.

```bash
sh run.sh
```

**Part 1. Predictions (10 minutes).** Fill in `predict.h`.

**Part 2. Parity (40 minutes).** Write `block` and `flat_parity`. The file `given.c` has functions that build a circuit.

**Part 3. Addition (45 minutes).** Write `flat_adder`: 5 levels, for up to 64 bits.

**Part 4. A polynomial for a circuit (45 minutes).** Write `polynomial`, which calculates the value of the polynomial of Theorem 36.6 at one place, and `degree`.

**Part 5. Does a polynomial fit? (60 minutes).** Write `fits`. *Hint:* the unknowns are the coefficients. Each place gives one linear equation modulo 3.

**Part 6. Translations (30 minutes).** Get the parity from a multiplication, and from a majority.

**Questions to answer afterward.** (a) The test program checks `fits` with parity at one place more than the bound of Theorem 36.7. Why must the answer be 0 for *each* choice of the places? (b) How many gates does your adder have for *n* = 64? How many has the one of Theorem 30.8? What do you pay for the small depth? (c) In part 4, the result is always 0 or 1, even if some gates are wrong. Why?

<details><summary>Solution and answers (open after trying)</summary>

```c
int block(Circuit *c, int m, const int *in) {
    int *term = malloc(sizeof *term << (m - 1)), lits[12], terms = 0; if (!term) exit(1);
    for (int s = 0; s < 1 << m; s++) {                  /* one AND for each choice with an odd number of ones */
        if (__builtin_popcount((unsigned)s) % 2 == 0) continue;
        for (int i = 0; i < m; i++) lits[i] = s >> i & 1 ? in[i] : -in[i];
        term[terms++] = add_gate(c, AND, m, lits);
    }
    const int r = add_gate(c, OR, terms, term); free(term); return r;
}
Circuit *flat_parity(int n, int m) {
    Circuit *c = circuit(n); int *now = malloc((size_t)n * sizeof *now); if (!now) exit(1);
    for (int i = 0; i < n; i++) now[i] = i + 1;
    while (n > 1) {                                     /* one round: blocks of m signals become one signal each */
        int next = 0;
        for (int i = 0; i < n; i += m) { const int k = n - i < m ? n - i : m; now[next++] = k == 1 ? now[i] : block(c, k, now + i); }
        n = next;
    }
    output(c, now[0]); free(now); return c;
}
```

```c
Circuit *flat_adder(int n) {
    Circuit *c = circuit(2 * n); int p[64], term[64], in[66], carry = 0;
    for (int i = 0; i < n; i++) p[i] = add_gate(c, OR, 2, (int[]){ i + 1, n + i + 1 });     /* level 1 */
    for (int i = 0; i < n; i++) {
        const int a = i + 1, b = n + i + 1;
        if (i == 0) output(c, add_gate(c, OR, 2, (int[]){ add_gate(c, AND, 2, (int[]){ a, -b }), add_gate(c, AND, 2, (int[]){ -a, b }) }));
        else output(c, block(c, 3, (int[]){ a, b, carry }));                                /* levels 4 and 5 */
        for (int j = 0; j <= i; j++) {                  /* a carry is born at place j, and the places j+1 ... i pass it on */
            int k = 0; in[k++] = j + 1; in[k++] = n + j + 1; for (int t = j + 1; t <= i; t++) in[k++] = p[t];
            term[j] = add_gate(c, AND, k, in);          /* level 2 */
        }
        carry = add_gate(c, OR, i + 1, term);           /* level 3: the carry into place i + 1 */
    }
    output(c, carry); return c;
}
```

```c
static int signal_value(const int *v, int s) { return s > 0 ? v[s] : 1 - v[-s]; }     /* all values are 0 or 1, because a square modulo 3 is 0 or 1 */
int polynomial(const Circuit *c, const uint8_t *x, int l) {
    int *v = malloc((size_t)(c->n + c->gates + 1) * sizeof *v); if (!v) exit(1);
    for (int i = 0; i < c->n; i++) v[i + 1] = x[i];
    for (int g = 0; g < c->gates; g++) {
        const Gate *G = &c->gate[g]; int sum = 0, none = 1;             /* none = product of the 1 - sum^2 */
        if (G->kind == MOD3) for (int i = 0; i < G->count; i++) sum += signal_value(v, G->in[i]);
        for (int j = 0; j < (G->kind == MOD3 ? 1 : l); j++) {
            if (G->kind != MOD3) { sum = 0; for (int i = 0; i < G->count; i++) if (in_set(g, j, i)) sum += signal_value(v, G->kind == OR ? G->in[i] : -G->in[i]); }
            none = none * (4 - (sum % 3) * (sum % 3) % 3) % 3;
        }
        v[c->n + 1 + g] = G->kind == AND ? none : (4 - none) % 3;
    }
    const int r = signal_value(v, c->out[0]); free(v); return r;
}
long degree(const Circuit *c, int l) {
    long *d = malloc((size_t)(c->n + c->gates + 1) * sizeof *d); if (!d) exit(1);
    for (int i = 1; i <= c->n; i++) d[i] = 1;
    for (int g = 0; g < c->gates; g++) {
        long most = 0; for (int i = 0; i < c->gate[g].count; i++) { const long e = d[abs(c->gate[g].in[i])]; if (e > most) most = e; }
        d[c->n + 1 + g] = most * (c->gate[g].kind == MOD3 ? 2 : 2 * l);
    }
    const long r = d[abs(c->out[0])]; free(d); return r;
}
```

```c
int fits(int n, int D, const uint8_t *good, const uint8_t *f) {
    /* one equation for each good place x. The unknowns are the coefficients of the terms with at most D variables. */
    static int8_t row[256][257]; int rows = 0, unknowns = 0, term[256];
    for (int t = 0; t < 1 << n; t++) if (__builtin_popcount((unsigned)t) <= D) term[unknowns++] = t;
    for (int x = 0; x < 1 << n; x++) if (good[x]) {
        for (int k = 0; k < unknowns; k++) row[rows][k] = (term[k] & x) == term[k];         /* the term is 1 at x */
        row[rows++][unknowns] = (int8_t)f[x];
    }
    int done = 0;
    for (int k = 0; k < unknowns && done < rows; k++) {
        int r = done; while (r < rows && !row[r][k]) r++;
        if (r == rows) continue;
        for (int j = k; j <= unknowns; j++) { const int8_t h = row[r][j]; row[r][j] = row[done][j]; row[done][j] = h; }
        for (int i = done + 1; i < rows; i++) if (row[i][k]) {
            const int q = row[i][k] * row[done][k] % 3;                 /* 1/1 = 1 and 1/2 = 2 modulo 3 */
            for (int j = k; j <= unknowns; j++) row[i][j] = (int8_t)((row[i][j] + (3 - q) * row[done][j]) % 3);
        }
        done++;
    }
    for (int i = done; i < rows; i++) if (row[i][unknowns]) return 0;   /* 0 = 1 or 0 = 2 */
    return 1;
}
```

```c
int parity_by_product(uint8_t x, uint64_t (*multiply)(uint64_t a, uint64_t b)) {
    uint64_t a = 0, b = 0;
    for (int i = 0; i < 8; i++) { a |= (uint64_t)(x >> i & 1) << 4 * i; b |= (uint64_t)1 << 4 * i; }
    return (int)(multiply(a, b) >> 28 & 1);             /* the digit number 7 with 4 bits is the number of ones, at most 8 */
}
int parity_by_majority(int n, const uint8_t *x, int (*majority)(int m, const uint8_t *y)) {
    uint8_t y[201]; int before = 1, odd = 0;            /* before: are there at least k - 1 ones? */
    memcpy(y, x, (size_t)n);
    for (int k = 1; k <= n; k++) {                      /* n+1-k ones and k zeros more: majority if there are at least k ones */
        for (int i = 0; i <= n; i++) y[n + i] = i < n + 1 - k;
        const int now = majority(2 * n + 1, y);
        if (before && !now) odd = (k - 1) % 2;          /* exactly k - 1 ones */
        before = now;
    }
    return before ? n % 2 : odd;
}
```

The predictions are 512, 189, 50, 6, and 0. For the last one: parity is in P, so the theorem says nothing about P and NP.

(a) If some polynomial of degree *D* were right at all these places, the set *G* of the theorem would be larger than the bound. The theorem speaks about each polynomial and its whole set *G*. (b) 64 + 64 · 65/2 + 64 + 3 + 63 · 5 = 2526 gates, and some of them have up to 65 inputs. Theorem 30.8 has at most 3 · 64 · 7 = 1344 gates with two inputs, and depth at most 14. (If one counts wires instead of gates, the flat adder is much more expensive: about *n*³/6.) (c) Squares in $`\mathbb{F}_3`$ are 0 or 1. So all factors, and all results, are 0 or 1. An error is a wrong bit, not a strange number.

</details>

## Quiz 36

Allow three hours, on paper, best in two parts. The facts in questions 5, 7, and 10 are standard in this field, and the one in question 17 is from [8].

1. True or false? (a) Each finite language is in AC$`^0`$. (b) Each regular language is in AC$`^0`$. (c) If a language is in AC$`^0`$, it is in P. (d) Parity has circuits with wide gates, polynomial size, and depth about 2 log₂ *n*.
2. Give a circuit with wide gates for "the word contains 11 somewhere". What are its depth and its size?
3. Four signals are 1, 1, 1, 0. A random set is chosen as in Theorem 36.5. With which probability is the sum 0 modulo 3?
4. Show: "exactly one bit is 1" is in AC$`^0`$. Then show for *k* = ⌊log₂ log₂ *n*⌋: "the number of ones is at most *k*" is in AC$`^0`$. *Hint for the second part:* how many sets of *k* places are there? If this is too many, look for a better idea: map the places to a small range so that the ones do not collide.
5. *Prove* that an "and" of *n* variables, as a polynomial over $`\mathbb{F}_3`$ that is right for *all* 0/1 inputs and in which no variable has a power above 1, has degree *n*. Why does this not contradict Theorem 36.5?
6. *Find the flaw.* "By Theorem 36.6, parity with *n* bits has a polynomial of small degree that is nearly always right: by Theorem 36.3, there is a circuit with depth 2*k* and few gates. By Theorem 36.7, there is no such polynomial. So mathematics has a contradiction."
7. *Improve.* Show that the parity of *n* = $`m^k`$ bits has a circuit with wide gates, depth *k* + 1, and at most 2*n*($`2^{m-1}`$ + 1) gates. *Hint:* a block can also be an "and" of "or" gates. Choose the kind for each round so that two neighboring levels have the same gates.
8. *Transfer.* Show that these are not in AC$`^0`$: (a) "the number of ones is a multiple of 6"; (b) words of correct brackets, with ( = 1 and ) = 0.
9. What part of Theorem 36.8 breaks down if we allow gates that count modulo 5? Which field would you use? And for gates modulo 4?
10. *Prove.* Nearly all functions of *n* bits are far from all polynomials of small degree: let *D* be a number for which the number of terms with at most *D* variables is at most $`2^n/100`$. Show that for large *n*, less than one percent of all functions agree with some polynomial of degree at most *D* over $`\mathbb{F}_3`$ on at least 90 percent of the inputs. (You may use: the number of subsets of a set with *N* elements that have at most *N*/10 elements is at most $`2^{0.47N}`$.)
11. *Compare.* Somebody announces a proof that SAT is not in P/poly. The proof defines a "roughness" of a function, shows that small circuits have small roughness, and that SAT has a large one. For even *n*, the roughness of *f* is the rank over $`\mathbb{F}_2`$ of the table with $`2^{n/2}`$ rows and columns whose entry in row *x* and column *y* is *f*(*xy*). What do you ask first?
12. *Judge.* "Our language model cannot do parity of long words. This is proved. So one should not use it for arithmetic." Name three gaps in this argument.
13. *A small run of Theorem 36.7.* Let *n* = 3 and *q* = −($`y_1 + y_2 + y_3`$), modulo 3, for $`y_i`$ = 1 or −1. (a) For which of the eight places is *q* = $`y_1y_2y_3`$? (b) Write $`y_1y_2`$ on these places with terms that contain at most two variables and use *q*. Then do it for $`y_1y_2y_3`$. (c) Which bound does the theorem give for *D* = 1?
14. *Why these numbers?* What goes wrong in the proof of Theorem 36.8 if we take (a) *l* with $`2^l = s`$; (b) an *l* so large that the degree is *n*/4?
15. *Find the mistake.* "In Theorem 36.5, the result is wrong with probability at most $`1/2^l`$. So for *every* choice of the sets, the polynomial is wrong for at most the part $`1/2^l`$ of all inputs."
16. *Drop a hypothesis.* In Theorem 36.14, allow keys of any length. Find a function *F* that fulfills both points without any cryptography. Where does the proof break?
17. *Prove.* At least half of all functions have the rank property of Section 36.5 (*n* odd). *Hint:* let *Y* be parity and *f* any function with values 1 and −1. Show that *f* or *Y* · *f* has the property. Each function on all places is in exactly one way a sum *a* + *Yb*, where *a* and *b* use only the short terms.

<details><summary>Answers (open after finishing the whole quiz)</summary>

1. (a) True: for each length, take one "and" for each word. For all large lengths, the circuit is constant. (b) False: parity is regular. (c) False, because each length has its own circuit, and nobody has to find it: an undecidable language that depends only on the length of the word is in AC$`^0`$. (d) True: Theorem 36.3 with *m* = 2.

2. An "or" of the *n* − 1 gates $`x_i \wedge x_{i+1}`$. Depth 2, *n* gates.

3. The sum is 0 modulo 3 if none or all three of the ones are chosen: 1/8 + 1/8 = 1/4.

4. *Exactly one:* "at least one" is an "or". "At most one" is the "and" over all pairs *i* < *j* of ¬$`x_i`$ ∨ ¬$`x_j`$. Depth 3 with the last "and" gate, about *n*²/2 gates. (Better: give the big "or" and all the small ones to the same "and". Then the depth is 2.) *At most k:* the sets with *k* + 1 places are about $`n^{k+1}/(k+1)!`$ many, more than each polynomial. A better way: for a prime number *q* and a residue *a*, let $`h_{q,a}`$ be the "or" of all $`x_i`$ with *i* ≡ *a* modulo *q*. If there are at least *k* + 1 ones, take *k* + 1 of them. The product of their differences is at most $`n^{(k+1)^2/2}`$, so it has at most (*k* + 1)² log₂ *n*/2 different prime divisors. So among the first (*k* + 1)² log₂ *n* primes, there is a *q* for which the ones have different residues. This *q* is smaller than (log₂ *n*)² for large *n*. So: there are at least *k* + 1 ones if and only if for some *q*, at least *k* + 1 residues *a* have $`h_{q,a}`$ = 1. For one *q*, this is a function of fewer than (log₂ *n*)² bits, and asks for *k* + 1 of them: there are at most $`(\log_2 n)^{2(k+1)} \le 2^{2(k+1)^2}`$ sets, because log₂ *n* < $`2^{k+1}`$. This is smaller than *n* for large *n*. So the size is polynomial, with depth 3: an "or" for each $`h_{q,a}`$, an "and" for each set, and one "or" over all sets and all *q*. For "at most *k*", exchange "and" and "or" and negate the inputs. (In fact, one can count up to each fixed power of log *n*.)

5. The product $`x_1 \cdots x_n`$ is such a polynomial. There is only one: the argument in step 2 of Theorem 31.18 works over each field. (Or count: there are $`3^{2^n}`$ such polynomials and as many functions, and by step 3 of Theorem 36.7, each function has one.) Theorem 36.5 allows errors: for each input a few random choices are wrong.

6. For a fixed *k*, the circuit of Theorem 36.3 has about $`2^{n^{1/k}}`$ gates. To make $`s/2^l`$ small, *l* must be larger than $`n^{1/k}`$, so the degree $`(2l)^{2k}`$ is more than *n*². This is not small. Theorem 36.7 is only strong if *D* is at most about √*n*.

7. Each block has two forms: an "or" of $`2^{m-1}`$ "and" gates for parity, and an "and" of $`2^{m-1}`$ "or" gates (take the first form for the *negated* parity and negate it). Use in round 1 the form "or of and", in round 2 "and of or" and so on. In round 2, the "or" gates have as inputs the results of round 1 or their negations. For the results, the top gate of round 1 is an "or", so it can be merged into the "or" gate of round 2: just use all its inputs directly. For the negations, we need a second version of the block that calculates the *negated* parity as an "or of and". So for each block, we build both versions. This doubles the number of gates: 2*n*($`2^{m-1}`$ + 1). Each round now adds only one level: *k* + 1 in total.

8. (a) With this test and up to 5 added ones, we find the number of ones modulo 6, and so its parity, as in the answer to question 1 of Section 36.4. (b) A word *x* with *n* bits has exactly *n*/2 ones (*n* even) if and only if $`1^n x 0^n`$ is a word of correct brackets: the first part has *n* open brackets, so in the middle the number never falls below 0, and in the last part it never does if the total is 0. In the same way, for each *j*, "exactly *j* ones" is asked with $`1^n x\, 0^{2j}`$: the total is *n* + *j* − (*n* − *j*) − 2*j* = 0. So parity is the "or" over all odd *j* ≤ *n* of such questions.

9. Over $`\mathbb{F}_3`$, Theorem 36.6 breaks down: nobody gives us a polynomial of small degree over $`\mathbb{F}_3`$ for a gate that counts modulo 5. So change the field. Use $`\mathbb{F}_5`$, and $`v^4`$ instead of $`v^2`$: each number ≠ 0 has the 4th power 1. The degree grows by the factor 4*l* instead of 2*l*. In Theorem 36.7, we only need 1 ≠ −1, which is true in $`\mathbb{F}_5`$. So parity is still hard, only the constants change. For gates modulo 4: they can calculate parity directly (answer 1 of Section 36.4), so the theorem is false.

10. Let *N* = $`2^n`$. There are at most $`3^{N/100}`$ polynomials that we have to look at (each function given by a polynomial is given by one without higher powers, because *x*² = *x* for 0 and 1). For each of them, the functions that agree with it on at least 90 percent of the inputs are at most $`2^{0.47N}`$: choose the set of at most *N*/10 inputs where they differ, and there the value is "the other bit" (if the polynomial has the value 2 at some place, no function with values 0 and 1 agrees there; then there are even fewer). Together at most $`2^{0.016N + 0.47N} \lt 2^{0.49N}`$ of the $`2^N`$ functions. This is far less than one percent. So the property "far from all polynomials of small degree" is *common*.

11. The rank can be calculated in polynomial time in the size of the table, so a property such as "the rank is at least half of $`2^{n/2}`$" is easy to test. Is it common? For a random *f*, all entries are independent coins, and such tables have nearly full rank with high probability. So it is common, too. If it were also *useful* against all polynomial circuits, it would be a natural property (for even *n*, which is enough for the proof of Theorem 36.14). Then no function *F* as in the hypothesis of this theorem could exist. That would be a great surprise. But here, a much simpler test is enough. Ask for the roughness of the *equality* function: are the first *n*/2 bits equal to the last *n*/2? It has a circuit with *n* − 1 gates. Its table has ones on the diagonal and zeros everywhere else, so it has the full rank $`2^{n/2}`$. So "small circuits have small roughness" is false, without any hypothesis. Always try the simplest functions first.

12. (1) The theorem is about an idealized model (hard attention), and real networks calculate averages. (2) It is about *all* lengths with a fixed network. For words up to some length, a large enough network can do it. (3) If the model writes intermediate steps, it has more depth, and the theorem does not apply. (Also: parity is not arithmetic. Addition is in AC$`^0`$. And a model can call a calculator.)

13. (a) If one or two of the $`y_i`$ are −1: six places. For (1, 1, 1) and (−1, −1, −1), *q* is 0. (b) $`y_1y_2 = y_3 \cdot y_1y_2y_3 = -y_3(y_1 + y_2 + y_3) = -y_1y_3 - y_2y_3 - 1`$, because $`y_3^2 = 1`$. And $`y_1y_2y_3 = -y_1 - y_2 - y_3`$. The longest term became short. (c) 1 + 3 + 3 = 7 places. So six is possible, and eight is not.

14. (a) Then $`1 - s/2^l = 0`$. The polynomial may be wrong everywhere, and step 6 says nothing. (b) In step 3, we would count all terms with up to (*n* + *n*/4)/2 = 5*n*/8 variables. For large *n*, these are nearly all terms, and the bound is nearly 1. So *l* must be large enough for few mistakes, and small enough for a degree of at most a small constant times √*n*.

15. The probability belongs to the *choice* of the sets, for one fixed input. The average over all choices and all inputs is at most $`1/2^l`$, so *some* choice is good for nearly all inputs. But not each one: if all chosen sets are empty, the polynomial is always 0, and it is wrong for every input except the one without a one.

16. Let the key be a complete table: *k* has $`2^m`$ bits, and *F*(*k*, *x*) is bit number *x* of *k*. The program is fast, because its input is so long. For a random key, *F*(*k*, ·) *is* a uniform random function, so there is no difference at all. The proof breaks in step 5: the circuit for *F* has a size that is polynomial in the length of *k*, which is $`2^m`$, so *f* does not get a small circuit.

17. Let *N* = $`2^n`$, and let *L* be all combinations of short terms. It has dimension *N*/2. For each *u* in *L*, write *fu* = *a* + *Yb* with *a* and *b* in *L*. Let α be the dimension of all *a* that appear, and β the dimension of all *b*. If *a* = *b* = 0, then *fu* = 0, so *u* = 0, because *f* is never 0. So α + β ≥ *N*/2, and one of them is at least *N*/4. The rows for *f* span *L* and all *fu*, which has dimension *N*/2 + β. For *Yf*, the products are *Yfu* = *Ya* + *b* (since *Y*² = 1), so the dimension is *N*/2 + α. So *f* or *Yf* has at least 3*N*/4. The functions come in pairs *f* and *Yf*, and in each pair, at least one has the property.

If you missed question 2 or 7, reread Section 36.1; for 3, 5, 6, and 15, 36.2; for 10, 13, and 14, 36.3; for 1, 4, 8, and 9, 36.4; and for 11, 12, 16, and 17, 36.5 and "From idea to use".

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| constant depth | 常數深度 | natural proof | 自然證明 |
| parity | 奇偶性 | barrier | 障礙 |
| majority | 多數函數 | pseudorandom function | 偽隨機函數 |
| lower bound | 下界 | degree (of a polynomial) | 次數 |

## References

1. A. A. Razborov, "Lower Bounds on the Size of Bounded Depth Circuits over a Complete Basis with Logical Addition", *Mathematical Notes of the Academy of Sciences of the USSR* 41(4), 1987, pp. 333–338. [doi:10.1007/BF01137685](https://doi.org/10.1007/BF01137685).
2. Roman Smolensky, "Algebraic Methods in the Theory of Lower Bounds for Boolean Circuit Complexity", *STOC* 1987, pp. 77–82. [doi:10.1145/28395.28404](https://doi.org/10.1145/28395.28404).
3. M. Ajtai, "$`\Sigma^1_1`$-Formulae on Finite Structures", *Annals of Pure and Applied Logic* 24(1), 1983, pp. 1–48. [doi:10.1016/0168-0072(83)90038-6](https://doi.org/10.1016/0168-0072%2883%2990038-6).
4. Merrick Furst, James B. Saxe, and Michael Sipser, "Parity, Circuits, and the Polynomial-Time Hierarchy", *Mathematical Systems Theory* 17, 1984, pp. 13–27. [doi:10.1007/BF01744431](https://doi.org/10.1007/BF01744431).
5. Johan Håstad, "Almost Optimal Lower Bounds for Small Depth Circuits", *STOC* 1986, pp. 6–20. [doi:10.1145/12130.12132](https://doi.org/10.1145/12130.12132).
6. Ryan Williams, "Nonuniform ACC Circuit Lower Bounds", *Journal of the ACM* 61(1), 2014, article 2. (First version 2011.) [doi:10.1145/2559903](https://doi.org/10.1145/2559903).
7. Cody Murray and Ryan Williams, "Circuit Lower Bounds for Nondeterministic Quasi-Polytime: An Easy Witness Lemma for NP and NQP", *STOC* 2018, pp. 890–901. [doi:10.1145/3188745.3188910](https://doi.org/10.1145/3188745.3188910).
8. Alexander A. Razborov and Steven Rudich, "Natural Proofs", *Journal of Computer and System Sciences* 55(1), 1997, pp. 24–35. (First version 1994.) [doi:10.1006/jcss.1997.1494](https://doi.org/10.1006/jcss.1997.1494).
9. Scott Aaronson and Avi Wigderson, "Algebrization: A New Barrier in Complexity Theory", *ACM Transactions on Computation Theory* 1(1), 2009, article 2. [doi:10.1145/1490270.1490272](https://doi.org/10.1145/1490270.1490272).
10. Andrew Chi-Chih Yao, "Separating the Polynomial-Time Hierarchy by Oracles", *FOCS* 1985, pp. 1–10. [doi:10.1109/SFCS.1985.49](https://doi.org/10.1109/SFCS.1985.49).
11. C. S. Wallace, "A Suggestion for a Fast Multiplier", *IEEE Transactions on Electronic Computers* EC-13(1), 1964, pp. 14–17. [doi:10.1109/PGEC.1964.263830](https://doi.org/10.1109/PGEC.1964.263830).
12. Linux kernel, [`lib/hweight.c`](https://github.com/torvalds/linux/blob/master/lib/hweight.c), read in December 2026.
13. Nathan Linial, Yishay Mansour, and Noam Nisan, "Constant Depth Circuits, Fourier Transform, and Learnability", *Journal of the ACM* 40(3), 1993, pp. 607–620. [doi:10.1145/174130.174138](https://doi.org/10.1145/174130.174138).
14. Yiding Hao, Dana Angluin, and Robert Frank, "Formal Language Recognition by Hard Attention Transformers: Perspectives from Circuit Complexity", *Transactions of the ACL* 10, 2022, pp. 800–810. [doi:10.1162/tacl_a_00490](https://doi.org/10.1162/tacl_a_00490).
15. William Merrill, Ashish Sabharwal, and Noah A. Smith, "Saturated Transformers Are Constant-Depth Threshold Circuits", *Transactions of the ACL* 10, 2022, pp. 843–856. [doi:10.1162/tacl_a_00493](https://doi.org/10.1162/tacl_a_00493).
