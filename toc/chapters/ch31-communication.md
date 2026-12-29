# Chapter 31. Communication and query complexity

A bank has two data centers. Each one has a copy of the same file, with 10¹² bits. Are the copies still equal? One could send the whole file through the cable. Is there a cheaper way?

In this chapter, calculating costs nothing. We count only the bits that are *sent*. This sounds like a strange game. But it is one of the few places in this book where we can prove that something is expensive, without words like "if P ≠ NP". And the results are useful: they tell us how much memory a program needs if it reads its data only once.

At the end, we play the same game with *questions* instead of messages. This gives the famous bound for sorting.

By the end of the chapter you should be able to:

- describe a protocol, and say why a conversation belongs to a rectangle in a table;
- prove that a task needs many bits, with a fooling set or with the rank;
- compare two large files with a few random bits, and calculate the error;
- show that a program needs much memory to count different numbers exactly, and estimate their number with little memory;
- find a lower bound for the number of questions, with an adversary, a polynomial, or by counting.

You need Chapters 27 and 28. Chapter 6 helps for Section 31.5.

## 31.1 Two people, one question

Alice knows *x*, and Bob knows *y*. They want to know *f*(*x*, *y*). Before they get *x* and *y*, they may agree on any rules. Then they send bits, one after the other. How many do they need in the worst case?

Take numbers from 0 to 3, with two bits each, and the question "is *x* ≤ *y*?". Here is one way. First, each side sends the high bit. If the high bits are different, the answer is clear. If they are equal, Alice sends her low bit. If it is 0, the answer is yes. If it is 1, Bob says whether his low bit is 1.

<figure>
<img src="../figures/fig31-1.svg" width="680" alt="Left, a tree of messages for the question x at most y. Right, the table with four rows and four columns, cut into eight rectangles, one for each leaf that can be reached.">
<figcaption><b>Figure 31.1</b> A protocol for "<i>x</i> ≤ <i>y</i>?". Left: the conversation is a way from the top to a leaf. Right: the pairs (<i>x</i>, <i>y</i>) that lead to the same leaf. They always form a rectangle.</figcaption>
</figure>

This needs 4 bits in the worst case, and only 2 bits if the high bits are different. There is another way with 3 bits in all cases: Alice sends *x*, and Bob sends the answer.

<div class="thm" id="thm-31-1" data-status="definition" data-uses="">

**Definition 31.1 (protocol, cost).** Let *X*, *Y*, and *Z* be finite sets, and *f* a function that gives for each pair (*x*, *y*) with *x* ∈ *X* and *y* ∈ *Y* a value in *Z*. A **protocol** is a tree in which each inner node has two children, for the bits 0 and 1. Each inner node belongs to Alice or to Bob, and has a rule. The rule says which bit to send. It depends only on the node and on the input of the person to whom the node belongs. Each leaf has a value from *Z*.

For a pair (*x*, *y*), begin at the top and follow the bits. The protocol is **for** *f* if one always arrives at a leaf with the value *f*(*x*, *y*). Its **cost** is the largest number of bits on a way from the top to a leaf. The cost of *f* is the smallest cost of a protocol for *f*.

</div>

Both people see all bits that are sent. So both know the present node, and at the end both know the answer. Since time is free, the rule at a node can be *any* function, even one for which a program would need longer than the age of the universe. This makes lower bounds only stronger.

A function *f* is a table: one row for each *x*, one column for each *y*. We now look at the pairs that have the same conversation. A **rectangle** is a set *A* × *B*: all pairs with *x* ∈ *A* and *y* ∈ *B*. The rows in *A* do not have to be neighbors.

<div class="thm" id="thm-31-2" data-status="proved" data-uses="31.1">

**Theorem 31.2 (rectangles).** The pairs (*x*, *y*) that lead to a fixed leaf of a protocol form a rectangle (perhaps an empty one). So a protocol with cost *c* cuts the table of *f* into at most $`2^c`$ rectangles, and in each of them, *f* has only one value.

</div>
<div class="proof">

1. We show it for each node, not only for leaves, from the top down. All pairs *X* × *Y* pass the top node. This is a rectangle.
2. Suppose that the pairs that pass a node are *A* × *B*, and that the node belongs to Alice. Her bit depends only on *x*. Let $`A_0`$ be the set of all *x* ∈ *A* for which she sends 0, and $`A_1`$ the rest. Then the pairs $`A_0 \times B`$ go to one child, and $`A_1 \times B`$ to the other. Both are rectangles.
3. If the node belongs to Bob, he cuts *B* in the same way.
4. A tree in which each way has at most *c* bits has at most $`2^c`$ leaves. Each pair arrives at exactly one leaf, and the leaf has only one value.

</div>

So each bit is one cut with scissors: Alice cuts between rows, Bob between columns. This picture is behind the lower bounds of Sections 31.1 to 31.3.

How bad can it get? Never worse than sending one input:

<div class="thm" id="thm-31-3" data-status="proved" data-uses="31.1">

**Theorem 31.3 (the easy way).** Let the values of *f* be 0 and 1, and let *x* be a word with *n* bits. Then the cost of *f* is at most *n* + 1.

</div>
<div class="proof">

1. Alice sends *x*. Now Bob knows both inputs. He sends *f*(*x*, *y*).

</div>

### Check yourself

1. In Figure 31.1, which conversation do the pairs (01, 00) and (01, 01) have? Where do they separate?
2. Can the set {(00, 00), (01, 01)} be all the pairs of one leaf?
3. Alice and Bob have numbers with *n* bits each. They want to know whether *x* + *y* is even. What does it cost?

<details><summary>Answers</summary>

1. Both begin with 0, 0, 1: high bit of *x*, high bit of *y*, low bit of *x*. Then Bob sends 0 for the first pair (leaf 2) and 1 for the second (leaf 3).
2. No. If both are there, then also (00, 01) and (01, 00) are there, because the pairs of a leaf form a rectangle.
3. It costs 2 bits. Alice sends her last bit, and Bob sends the answer. One bit is not enough: with one bit, the table would be cut into at most two rectangles.

</details>

## 31.2 Fooling sets

We come back to the bank: are the two files equal? Everybody feels that one must send nearly the whole file. But how can one *prove* it? There are very many protocols.

Look at the table for equality. The ones are on the diagonal.

<figure>
<img src="../figures/fig31-2.svg" width="680" alt="The table of equality for three bits. The diagonal contains the ones. If 010, 010 and 101, 101 had the same conversation, then also 010, 101, where the answer is 0.">
<figcaption><b>Figure 31.2</b> Two cells of the diagonal cannot have the same conversation. The two framed corners would belong to the same rectangle, and there the answer is 0.</figcaption>
</figure>

<div class="thm" id="thm-31-4" data-status="definition" data-uses="31.1">

**Definition 31.4 (fooling set).** Let *v* be a value of *f*. A set *S* of pairs is a **fooling set for** *v* if

- *f*(*x*, *y*) = *v* for each pair (*x*, *y*) in *S*, and
- for any two different pairs (*x*, *y*) and (*x*′, *y*′) in *S*, at least one of *f*(*x*, *y*′) and *f*(*x*′, *y*) is not *v*.

</div>

<div class="thm" id="thm-31-5" data-status="proved" data-uses="31.2 31.4">

**Theorem 31.5 (fooling sets give a lower bound).** If *f* has a fooling set for 1 with *s* pairs and a fooling set for 0 with *t* pairs, then each protocol for *f* has at least *s* + *t* leaves. So its cost is at least log₂(*s* + *t*).

</div>
<div class="proof">

1. Suppose that two different pairs (*x*, *y*) and (*x*′, *y*′) of a fooling set for *v* lead to the same leaf. Its value is *v*. By Theorem 31.2, the pairs of this leaf form a rectangle. So (*x*, *y*′) and (*x*′, *y*) lead there, too, and both have the value *v*. This contradicts Definition 31.4.
2. So the *s* pairs lead to *s* different leaves with the value 1, and the *t* pairs to *t* different leaves with the value 0.
3. A tree with cost *c* has at most $`2^c`$ leaves. So $`2^c \ge s + t`$.

</div>

Now we can answer the question of the bank, and two more. For words *x* and *y* with *n* bits, we say that they have **no common 1** if there is no place *i* with $`x_i = y_i = 1`$. Think of two lists of free hours in a week: is there no hour in which both people are free?

<div class="thm" id="thm-31-6" data-status="proved" data-uses="31.3 31.4 31.5">

**Theorem 31.6 (three expensive questions).** Let *x* and *y* be words with *n* ≥ 1 bits. Each of these questions has the cost *n* + 1, exactly:

(a) Is *x* = *y*?

(b) Is *x* ≤ *y*, as binary numbers?

(c) Do *x* and *y* have no common 1?

</div>
<div class="proof">

1. The cost is at most *n* + 1, by Theorem 31.3. For the other direction, we give in each case a fooling set for 1 with $`2^n`$ pairs. Each question also has a pair with the answer 0. One pair alone is a fooling set. So there are at least $`2^n + 1`$ leaves, and the cost is more than *n*.
2. *(a)* Take all pairs (*x*, *x*). For *x* ≠ *x*′, the answer for (*x*, *x*′) is 0.
3. *(b)* Take all pairs (*x*, *x*) again. For *x* ≠ *x*′, one of the two is larger. If *x* > *x*′, the answer for (*x*, *x*′) is 0. Otherwise, the answer for (*x*′, *x*) is 0.
4. *(c)* For a word *x*, let $`\bar{x}`$ be the word in which each bit is changed. Take all pairs (*x*, $`\bar{x}`$). They have no common 1. Let *x* ≠ *x*′. Then there is a place *i* where one of them has a 1 and the other a 0. If $`x_i`$ = 1 and $`x'_i`$ = 0, then $`\bar{x'}`$ has a 1 at place *i*, so *x* and $`\bar{x'}`$ have a common 1. In the other case, *x*′ and $`\bar{x}`$ have one.

</div>

So the bank must send 10¹² bits, plus one, if it wants to be *sure* in every case. No clever checksum can change this. A checksum with 256 bits is the same for many different files. This is not a weakness of today's checksums. It is a theorem.

Look at what the theorem does *not* say. It is about the worst case, and about protocols without errors and without coins. In Section 31.4, we allow coins and a very small error, and the cost falls from 10¹² to less than 200 bits. (We need both. If a protocol with coins is *never* wrong, one can fix the coins in advance. Then it is a protocol without coins, and the theorem holds for it.)

### Check yourself

1. Find a fooling set for 0 with 7 pairs for the question "*x* ≤ *y*?" with three bits.
2. A student uses the pairs (*x*, *x*) for question (c). Why is this not a fooling set for 1?
3. A company says: "Our checksum has 256 bits. For files with 1000 bits, it is always different if the files are different." Show with one line that this is wrong.

<details><summary>Answers</summary>

1. The pairs (*k* + 1, *k*) for *k* = 0, ..., 6. For *k* < *m*, the pair (*k* + 1, *m*) has *k* + 1 ≤ *m*, so the answer is 1. With the one from Theorem 31.6, this gives 8 + 7 = 15 leaves.
2. The words *x* and *x* have a common 1 except for *x* = 00...0. So the value is 0, not 1.
3. There are $`2^{1000}`$ files and only $`2^{256}`$ checksums, so two different files have the same one. (Theorem 31.6 says more: even a conversation in both directions with 1000 bits is not enough.)

</details>

## 31.3 The rank of a table

Fooling sets are easy to understand, but sometimes they are too weak. Here is a question where they fail. Alice and Bob want to know whether the number of common ones is *odd*. In the language of Chapter 27: they want the product *x* · *y* over $`\mathbb{F}_2`$.

A second tool comes from linear algebra. Let *M* be the table of *f*, with entries 0 and 1. A protocol cuts it into rectangles. Take only the rectangles with the value 1. For each of them, make a table that has ones in the rectangle and zeros everywhere else. The sum of these tables is *M*.

<figure>
<img src="../figures/fig31-3.svg" width="680" alt="The table of x at most y for two bits is the sum of four tables. Each of them has ones in one rectangle, and its rank is one.">
<figcaption><b>Figure 31.3</b> The table of "<i>x</i> ≤ <i>y</i>" as a sum of rectangles. There are many ways to write it, but none with fewer than four.</figcaption>
</figure>

A table with ones exactly in *A* × *B* is a very simple table: the entry at (*x*, *y*) is a product $`u_x \cdot v_y`$, where *u* says "is *x* in *A*?" and *v* says "is *y* in *B*?". Fix a field, for example the rational numbers or $`\mathbb{F}_2`$. We call each table whose entries are $`u_x \cdot v_y`$, with numbers from the field, a **product table**. The **rank** of a table is the smallest number of product tables whose sum it is.

We need one fact about it. *If a table has r rows that are linearly independent, its rank is at least r.* For suppose it is the sum of *k* product tables, with the lists $`v^{1}, \dots, v^{k}`$ for the columns. Then each row is a sum of multiples of these *k* lists. If *r* > *k*, then *r* such rows are never independent: to find numbers $`c_1, \dots, c_r`$, not all 0, for which the multiples cancel, one has to solve *k* equations with *r* > *k* unknowns, all with the right side 0. Elimination (Theorem 27.10, and in the same way for the rational numbers) finds a solution that is not zero.

<div class="thm" id="thm-31-7" data-status="proved" data-uses="27.10 31.2">

**Theorem 31.7 (the rank gives a lower bound).** Let *M* be the table of *f* with the values 0 and 1, and let *M*′ be the table with 0 and 1 exchanged. Let *r* and *r*′ be their ranks, over any field. Then each protocol for *f* has at least *r* leaves with the value 1 and at least *r*′ with the value 0. So the cost is at least log₂(*r* + *r*′).

</div>
<div class="proof">

1. By Theorem 31.2, the leaves with the value 1 give rectangles that contain each 1 of the table exactly once, and no 0. So *M* is the sum of the tables of these rectangles.
2. Each of them is a product table (or zero). So there are at least *r*.
3. The same holds for *M*′ and the leaves with the value 0. The number of leaves is at most $`2^c`$.

</div>

<div class="thm" id="thm-31-8" data-status="proved" data-uses="27.11 31.3 31.4 31.7">

**Theorem 31.8 (the common ones, odd or even).** Let *n* ≥ 2, and let *f*(*x*, *y*) = *x* · *y* over $`\mathbb{F}_2`$, for words with *n* bits.

(a) The cost of *f* is *n* + 1.

(b) Each fooling set for 1 has at most *n*² pairs, and each fooling set for 0 at most (*n* + 1)² pairs. So fooling sets show only a bound of about 2 log₂ *n*.

</div>
<div class="proof">

1. *(a)* By Theorem 31.3, the cost is at most *n* + 1. For the other direction, we use the rational numbers. Let *H* be the table with the entries $`(-1)^{x \cdot y}`$, that is, 1 for an even number of common ones and −1 for an odd number.
2. Take two rows *x* ≠ *x*′ of *H*, multiply the entries in each column, and add up. The product in column *y* is $`(-1)^{(x + x') \cdot y}`$. Since *x* + *x*′ ≠ 0, exactly half of all *y* give 1, and the other half −1 (Theorem 27.11(a)). So the sum is 0. If we do this with a row and itself, the sum is $`2^n`$.
3. So the rows of *H* are linearly independent: if $`\sum_x c_x \cdot \text{row}_x = 0`$, multiply with row *x*′ and add up. We get $`c_{x'} \cdot 2^n = 0`$. So the rank of *H* is at least $`2^n`$.
4. Let *J* be the table with only ones. Its rank is 1. We have *H* = *J* − 2*M*, because 1 − 2 · 0 = 1 and 1 − 2 · 1 = −1. So *H* is a sum of rank(*M*) + 1 product tables. This means rank(*M*) ≥ $`2^n - 1`$.
5. In the same way, *H* = 2*M*′ − *J*, so rank(*M*′) ≥ $`2^n - 1`$.
6. By Theorem 31.7, there are at least $`2^{n+1} - 2`$ leaves. For *n* ≥ 2, this is more than $`2^n`$. So the cost is more than *n*.
7. *(b)* Now we use the field $`\mathbb{F}_2`$. There, *M* is a sum of only *n* product tables, because $`x \cdot y = x_1y_1 + \dots + x_ny_n`$.
8. Let $`(x^1, y^1), \dots, (x^s, y^s)`$ be a fooling set for 1. Let *N* be the table with *s* rows and *s* columns, and the entry $`x^i \cdot y^j`$ at (*i*, *j*). It is a part of *M* (perhaps with repeated rows or columns), so it is also a sum of *n* product tables.
9. Let *K* be the table with the entry $`N_{ij} \cdot N_{ji}`$ at (*i*, *j*). The fooling set says: this is 1 for *i* = *j*, and 0 for *i* ≠ *j*. So the rows of *K* are linearly independent, and its rank is at least *s*.
10. On the other hand, $`N_{ij}`$ is a sum of *n* products $`u_i v_j`$, and $`N_{ji}`$ is a sum of *n* products $`u'_j v'_i`$. Multiply out: $`N_{ij} N_{ji}`$ is a sum of *n*² terms $`(u_i v'_i)(v_j u'_j)`$. Each of them is a product table. So *s* ≤ *n*².
11. For the value 0, use *M*′ instead of *M*. Over $`\mathbb{F}_2`$, *M*′ = *M* + *J*, a sum of *n* + 1 product tables. The rest is the same.

</div>

For *n* = 1000, a fooling set shows at most that one needs 21 bits. The rank shows that one needs 1001. Here are the exact numbers for *n* = 3, from a program that tries all protocols and all fooling sets:

```text
8 rows, 8 columns  rank  log2 rank  fooling 0  fooling 1  exact cost
x = y                 8        3.0          3          8           4
x <= y                8        3.0          7          8           4
no common 1           8        3.0          3          8           4
inner product         7        2.8          7          7           4
x + y even            2        1.0          2          2           2

```

**Which method first?** Steps 8 to 10 work for *every* table: a fooling set for the value 1 with *s* pairs shows that the rank is at least √*s*. So the bound from the rank is never worse than about half of the bound from a fooling set, and here it is exponentially better. But a fooling set is often easier to see. So try a fooling set by hand, and the rank if this is not enough.

Is the rank perhaps always a good answer, if we use the rational numbers? László Lovász and Michael Saks asked this in 1988 [1]: is the cost of *f* always at most a constant times (log₂ *r*)$`^k`$, for a fixed number *k* and all tables with rank *r* ≥ 2? This is the **log-rank conjecture**. It is open. The best results that are generally accepted are far away: the cost is at most a constant times √*r* × log₂ *r* (Shachar Lovett, 2016 [2]), and even a constant times √*r* (Benny Sudakov and István Tomon, 2023 [3]). In late 2026, several smaller bounds were announced that were found with the help of AI models [18]. As of December 2026, they are not generally accepted, and none of them claims to prove the conjecture. For the field $`\mathbb{F}_2`$, the answer is no, and you have just seen why: the table of Theorem 31.8 has a rank of *n* there, and its cost is *n* + 1, not a power of log₂ *n*.

### Check yourself

1. What is the rank of the table for "is *x* + *y* even?", over the rational numbers? Give the product tables.
2. In step 4, why is it important that we use the rational numbers and not $`\mathbb{F}_2`$?
3. In the output above, the exact cost for "x <= y" is 4. Which bound shows this?

<details><summary>Answers</summary>

1. The rank is 2. One product table has ones where *x* and *y* are both even, the other where both are odd. It is not 1, because there are two independent rows.
2. In $`\mathbb{F}_2`$, −1 = 1 and 2 = 0. So *H* would be the table with only ones, with rank 1. The whole proof would say nothing.
3. Both. The fooling sets have 7 + 8 = 15 pairs, so there are at least 15 leaves, and log₂ 15 = 3.9. Theorem 31.7 with the rank 8 for the ones, and at least one leaf for the zeros, gives log₂ 9 = 3.2. The cost is a whole number, so it is at least 4 in both cases.

</details>

## 31.4 Coins

Now the bank accepts a very small error. Alice chooses a random number *r* and sends *r* together with a "fingerprint" of her file, a short number that depends on the file and on *r*. Bob calculates the fingerprint of his file with the same *r*, and compares.

We have seen a good fingerprint in Chapter 27: take the bits of the file as the coefficients of a polynomial, and calculate its value at the place *r* modulo a prime number.

<figure>
<img src="../figures/fig31-4.svg" width="680" alt="The values of the two polynomials for the words 10110 and 11001 at the 17 places modulo 17. They are equal at only a few places.">
<figcaption><b>Figure 31.4</b> Two words with five bits, and their fingerprints modulo 17. The words are different at four places. At 14 of the 17 places, the fingerprints are different, too.</figcaption>
</figure>

<div class="thm" id="thm-31-9" data-status="definition" data-uses="27.1 31.1">

**Definition 31.9 (protocols with coins).** In a protocol with **own coins**, Alice and Bob each toss coins before the first message. The other side does not see the results. The rule at a node depends on the node, the input, and the coins of the person to whom it belongs. In a protocol with **shared coins**, there is one random word that both can see from the beginning.

The **error** is the largest probability, over all pairs (*x*, *y*), that the answer at the leaf is wrong. The cost is the largest number of bits that are sent, over all pairs and all results of the coins.

</div>

Read the word "all pairs" again. The error must be small for *each* pair, also for a pair that somebody chose to make trouble. Only the coins are random.

<div class="thm" id="thm-31-10" data-status="proved" data-uses="27.9 27.15 31.9">

**Theorem 31.10 (equality with coins).** Let *p* > *n* be a prime number, and let *k* be the number of bits of *p*. There is a protocol with own coins for the question "is *x* = *y*?" for words with *n* bits. It costs 2*k* + 1 bits. If *x* = *y*, it is always right. If *x* ≠ *y*, it is wrong with a probability of at most (*n* − 1)/*p*.

In particular, there is a protocol with an error below 1/3 and at most 2 log₂ *n* + 9 bits.

</div>
<div class="proof">

1. Let $`f_x(r) = x_1 + x_2 r + \dots + x_n r^{n-1}`$ modulo *p*. Alice chooses *r* uniformly from 0 to *p* − 1. She sends *r* and $`f_x(r)`$, with *k* bits each. Bob says 1 if and only if $`f_y(r) = f_x(r)`$.
2. If *x* = *y*, the two values are equal.
3. If *x* ≠ *y*, then $`f_x`$ and $`f_y`$ are two different polynomials of degree at most *n* − 1, because their coefficients are 0 and 1, and these are different modulo *p*. By Theorem 27.9(c), they have the same value at no more than *n* − 1 places. So a random place is one of these with a probability of at most (*n* − 1)/*p*.
4. By Theorem 27.15(a), there is a prime with 3*n* < *p* ≤ 6*n*. Then the error is below 1/3. The number *k* is at most log₂(6*n*) + 1 < log₂ *n* + 3.6. So 2*k* + 1 < 2 log₂ *n* + 8.2.

</div>

For the bank, *n* = 10¹². Take the prime $`p = 2^{89} - 1`$. Then the protocol costs 179 bits. The error is below 10¹²/$`2^{89}`$ < 2 × 10⁻¹⁵. (For one comparison per day, one would wait more than 10¹² years on average for the first error, even if the files were different each time.) Without coins, it is 10¹² + 1 bits.

Compare the two worlds: without coins, the cost is *n* + 1. With own coins, it is at most about 2 log₂ *n*. (A constant is not possible with own coins: a general theorem says that they can save at most an exponential, so about log₂ *n* bits are necessary [16].) For time, we believe that coins do not help much (Chapter 28). For communication, they help enormously, and this is *proved*.

**Shared coins** make it even cheaper. Alice and Bob see the same random word *r* with *n* bits. Alice sends *r* · *x* over $`\mathbb{F}_2`$, and Bob compares it with *r* · *y*. If *x* ≠ *y*, the two bits are different with probability 1/2 (Theorem 27.11). With 20 random words, 20 bits and one more for the answer are enough for an error below one in a million, and this does not depend on *n* at all! But is this fair? The random words are very long, and nobody counted them. Ilan Newman showed that it does not matter much:

<div class="thm" id="thm-31-11" data-status="proved" data-uses="27.1 27.5 31.9">

**Theorem 31.11 (shared coins are nearly free; Newman, 1991 [4]).** Let *f* be a function with the values 0 and 1, for words with *n* ≥ 1 bits each. Suppose there is a protocol for *f* with shared coins, cost *c*, and error *ε*. Then for each *δ* > 0, there is a protocol with own coins, with an error of at most *ε* + *δ* and a cost of at most *c* + ⌈log₂ *t*⌉ bits, where *t* = ⌈0.7*n*/*δ*²⌉.

</div>
<div class="proof">

*Idea.* Instead of all random words, a short list of *t* words is good enough, and this list can be fixed forever.

1. Choose *t* random words $`r_1, \dots, r_t`$ independently, each one in the same way as the shared coins. Fix a pair (*x*, *y*). Let $`X_i`$ be 1 if the protocol is wrong for (*x*, *y*) with the coins $`r_i`$. The $`X_i`$ are independent, and each is 1 with a probability of at most *ε*.
2. By Hoeffding's bound (Theorem 27.5(a)), the average of the $`X_i`$ is at least *ε* + *δ* with a probability of at most $`e^{-2\delta^2 t}`$.
3. We have $`2\delta^2 t \ge 1.4n \gt n \ln 4`$, because ln 4 = 1.386... So this probability is smaller than $`4^{-n}`$.
4. There are $`4^n`$ pairs (*x*, *y*). So the probability that the list is bad for *some* pair is smaller than 1. So there is a list that is good for all pairs. Alice and Bob agree on one such list before they get their inputs. It is a part of the protocol, and not random.
5. In the new protocol, Alice chooses a number *i* from 1 to *t* with her own coins, sends it, and then both use $`r_i`$. (If *t* is not a power of 2, she can choose with real random numbers; Definition 27.1 allows each probability.) For each pair, the error is the average of the $`X_i`$, and this is less than *ε* + *δ*.

</div>

The proof is like Adleman's Theorem 30.6, if you know Chapter 30. A good list exists, but the proof does not find it.

Do coins always help so much? No. For the question "no common 1", they do not help:

<div class="thm" id="thm-31-12" data-status="cited" data-uses="31.9">

**Theorem 31.12 (no common 1, with coins; Kalyanasundaram and Schnitger [5], Razborov [6]).** There is a constant *d* > 0 such that for each *n* ≥ 1, each protocol with own or shared coins that decides with an error of at most 1/3 whether two words with *n* bits have no common 1 costs at least *d* × *n* bits.

</div>

Bala Kalyanasundaram and Georg Schnitger proved it in 1987 (the journal version is from 1992), and Alexander Razborov found a shorter proof. The proofs that we know need several pages, so we only cite it. But look at the difference to equality. If two files are different, a random fingerprint sees it, even if they are different at only one place. If two people have exactly one common free hour, it is a needle in a haystack. This theorem is the starting point for many other lower bounds, as we will see now.

### Check yourself

1. Two files have 8000 bits. Alice and Bob use a prime number near $`2^{31}`$. What is the cost and the error?
2. Why must Alice choose *r* after the files are fixed?
3. Somebody says: "With shared coins, equality costs 2 bits with the error 1/2. So for one fixed random word, we get a protocol without coins and with 2 bits. This contradicts Theorem 31.6." What is wrong?

<details><summary>Answers</summary>

1. *k* is 31 or 32, so at most 65 bits. The error is at most 7999/$`2^{31}`$, about 4 in a million.
2. If the enemy knows *r*, he can make two files whose difference is a polynomial with the root *r*. Then the protocol is always wrong for this pair. The theorem says: for each pair, most *r* are good. It does not say: there is one *r* that is good for all pairs.
3. For a fixed random word, the protocol is wrong for many pairs. Each *pair* has few bad words, but each *word* has many bad pairs.

</details>

## 31.5 Memory is a message to the future

Now we use all this for programs. A router sees a **stream**, a long list of numbers, one after the other. It cannot store them all. How much memory does it need to answer a question about the list?

Here is the idea. Cut the list into two parts. Alice has the first part, Bob the second one. Alice runs the program on her part, and then sends the *content of the memory* to Bob. He continues. So a program with little memory gives a protocol with a short message. And if we know that each protocol needs a long message, the program needs much memory.

<figure>
<img src="../figures/fig31-5.svg" width="680" alt="A program reads the numbers for x = 1010, and then the numbers for y = 1000. Between the two halves, everything it knows is in its memory.">
<figcaption><b>Figure 31.5</b> Counting different numbers. In the middle, all that the program knows about <i>x</i> is in its memory. Two words <i>x</i> with the same memory would get the same answer for each <i>y</i>. But the rows of the table are all different.</figcaption>
</figure>

<div class="thm" id="thm-31-13" data-status="proved" data-uses="">

**Theorem 31.13 (memory and rows).** Let a program without coins read a list once, from the beginning to the end, and then give an answer. Suppose that there are *s* lists $`A_1, \dots, A_s`$ such that for any two of them, $`A_i`$ and $`A_j`$, there is a list *B* for which the answers for "$`A_i`$ followed by *B*" and "$`A_j`$ followed by *B*" must be different. Then the memory of the program has at least *s* different contents. So it has at least log₂ *s* bits.

</div>
<div class="proof">

1. Suppose that the memory (including the place in the program) is the same after $`A_i`$ and after $`A_j`$. Then the program goes on in exactly the same way for each *B*, and gives the same answer. This is wrong for one *B*.
2. So the *s* contents are different. With *b* bits, there are $`2^b`$ contents. So *b* ≥ log₂ *s*.

</div>

If you know Chapter 6, you know this proof. The lists $`A_i`$ have different *futures*, and the contents of the memory are the states of an automaton. In Theorem 6.5, the number of futures was infinite, so no automaton was possible. Here it is finite, and its logarithm says how many bits we need. If we write the answers in a table, with a row for each $`A_i`$ and a column for each *B*, then *s* is the number of different rows.

<div class="thm" id="thm-31-14" data-status="proved" data-uses="31.12 31.13">

**Theorem 31.14 (exact counting needs much memory).** A program reads a list of numbers from {0, ..., *N* − 1} once, and gives the number of *different* numbers in it.

(a) If it uses no coins, it needs at least *N* bits of memory.

(b) If it uses coins, and is right with a probability of at least 2/3 for each list, it needs at least *d* × *N* − log₂(*N* + 1) − 2 bits, with the constant *d* of Theorem 31.12.

</div>
<div class="proof">

1. *(a)* For each subset *A* of {0, ..., *N* − 1}, take a list of its elements. These are $`2^N`$ lists. Let *A* and *A*′ be two different subsets. We need a list *B* for which the answers must be different.
2. If *A* and *A*′ have different sizes, take the empty list *B*. The answers are the two sizes.
3. If they have the same size, there is an element *i* of *A* that is not in *A*′. Take *B* = (*i*). After *A*, the number *i* is not new, and after *A*′, it is. So the answers are |*A*| and |*A*| + 1. By Theorem 31.13 with $`s = 2^N`$, the memory has at least *N* bits.
4. *(b)* We make a protocol for the question "no common 1?" for words with *N* bits. Alice makes the list of all *i* with $`x_i = 1`$, runs the program on it, and sends the content of the memory and the number |*x*| of her ones. Bob continues with the list of all *i* with $`y_i = 1`$. Coins that are needed later, he tosses himself.
5. The program gives a number *z*. If it is right, then *z* = |*x*| + |*y*| − (number of common ones). So there is no common 1 if and only if *z* = |*x*| + |*y*|. Bob sends the answer.
6. This costs the memory, at most log₂(*N* + 1) + 1 bits for |*x*|, and 1 bit for the answer. The error is at most 1/3. By Theorem 31.12, the sum is at least *d* × *N*.

</div>

So to count the different numbers below 10⁹ exactly, a program needs 10⁹ bits, about 125 megabytes. This is exactly the size of a simple table with one bit for each number. So nobody can beat the simple program! (Only a counter for the result comes in addition.) Now you know that you can stop looking.

And if a small error is allowed, but no coins? Noga Alon, Yossi Matias, and Mario Szegedy showed in 1996 that this does not help either: for some fixed factor, even an approximate answer without coins needs a constant times *N* bits [7]. But with coins *and* a small error together, everything changes.

<figure>
<img src="../figures/fig31-6.svg" width="680" alt="Hash values of forty numbers on a line from 0 to 1009. The eight smallest ones are colored. The eighth is at 166.">
<figcaption><b>Figure 31.6</b> Forty numbers, thrown on a line by a hash function. We remember only the eight smallest places. If they are close together, there must be many numbers. A number that comes twice falls on the same place, so it is not counted twice.</figcaption>
</figure>

<div class="thm" id="thm-31-15" data-status="proved" data-uses="27.2 27.3 27.4 27.11 27.15">

**Theorem 31.15 (the *k* smallest hash values).** Let *p* ≥ 100 be a prime number, 0 < *ε* ≤ 1/2, and *k* ≥ 24/*ε*² a whole number. A program reads a list of numbers from {0, ..., *p* − 1} once. At the beginning, it chooses *a* and *b* uniformly and independently from {0, ..., *p* − 1}. For each number *x*, it calculates *h*(*x*) = *ax* + *b* modulo *p*. It remembers only the *k* smallest *different* values. At the end:

- if there are fewer than *k* values, it says how many there are;
- otherwise, let *v* be the largest of the *k* values. It says *kp*/*v*.

Let *d* be the number of different numbers in the list. With a probability of more than 0.84, the error is at most *εd*. The memory has *k* + 2 numbers smaller than *p* (and a counter up to *k*).

</div>
<div class="proof">

*Idea.* We expect *dT*/*p* values below a place *T*. If *v* is much too small, there are too many values below some *T*. If *v* is much too large, there are too few. Chebyshev's inequality says that both are rare.

1. If *a* = 0, all values are equal. This happens with the probability 1/*p* ≤ 0.01. If *a* ≠ 0, different numbers have different values. If then *d* < *k*, the answer is exact. So let *d* ≥ *k* from now on.
2. For two different numbers *x* ≠ *x*′, the pair (*h*(*x*), *h*(*x*′)) is uniform over all *p*² pairs: for each pair of values, two equations determine *a* and *b* in exactly one way. So the values are pairwise independent, and each one is uniform.
3. Fix a set of *t* places, and let *X* be the number of the *d* numbers whose value is in this set. Then E(*X*) = *dt*/*p*. For pairwise independent variables, the variances add up (step 1 in the proof of Theorem 27.4). A variable that is 1 with probability *q* and otherwise 0 has the variance *q*(1 − *q*) ≤ *q*, which is its expected value. So Var(*X*) ≤ E(*X*).
4. *The answer is too large.* Suppose *a* ≠ 0 and *kp*/*v* > (1 + *ε*)*d*. Then *v* < *T* with *T* = *kp*/((1 + *ε*)*d*). So at least *k* of the *d* values are below *T*. Let *X* be the number of values in {0, 1, ...} below *T*. These are fewer than *T* + 1 places, so $`E(X) \lt \frac{d(T+1)}{p} = \frac{k}{1+\varepsilon} + \frac{d}{p} \le \frac{k}{1+\varepsilon} + 1`$.
5. So *X* is larger than its expected value by at least $`k - \frac{k}{1+\varepsilon} - 1 = \frac{k\varepsilon}{1+\varepsilon} - 1 \ge \frac{2}{3}k\varepsilon - 1`$. Since *kε* ≥ 24/*ε* ≥ 48, this is at least 0.64*kε*.
6. And Var(*X*) ≤ *k* + 1 ≤ 1.02*k*, because *k* ≥ 96. By Chebyshev's inequality (Theorem 27.3), the probability is at most $`\frac{1.02k}{(0.64k\varepsilon)^2} \lt \frac{2.5}{k\varepsilon^2} \le \frac{2.5}{24} \lt 0.105`$.
7. *The answer is too small.* Suppose *a* ≠ 0 and *kp*/*v* < (1 − *ε*)*d*. Then *v* > *T* with *T* = *kp*/((1 − *ε*)*d*). Since *v* < *p*, we have *T* < *p* − 1. Fewer than *k* values are at most *T*. Let *X* be the number of values in {0, ..., ⌊*T*⌋}. These are more than *T* places, so *μ* = E(*X*) > *dT*/*p* = *k*/(1 − *ε*).
8. So *X* is smaller than *μ* by more than *μ* − *k*. By Chebyshev, the probability is at most *μ*/(*μ* − *k*)². This gets smaller when *μ* > *k* grows. So it is at most its value for *μ* = *k*/(1 − *ε*), which is (1 − *ε*)/(*kε*²) ≤ 1/24 < 0.042.
9. The sum of the three probabilities is at most 0.01 + 0.105 + 0.042 = 0.157 < 0.16.

</div>

For an error of 20 percent, *k* = 600 is enough for the theorem. With *p* = $`2^{61} - 1`$, this is less than 5 kilobytes, for *any* number of different numbers up to $`2^{61}`$. To make the probability of a bad answer smaller, take several independent copies and the middle one of the answers. In practice, the method is better than the theorem. We tested it with *k* = 512, 200 times for each line:

```text
different numbers          kind  average error  largest error
             1000  0, 1, 2, ...          0.5 %         10.4 %
             1000        random          2.5 %         11.3 %
            10000  0, 1, 2, ...          0.5 %         18.0 %
            10000        random          3.7 %         12.7 %

```

Look at the first and the third line. Consecutive numbers are *not* random, and *ax* + *b* throws them at places with regular distances. Then the count is usually even better than for random numbers, but sometimes much worse than its average. The theorem holds for both. But a test with only one kind of input would have shown you only half of the truth.

There is one more property that is important in practice. Two routers can use the same *a* and *b*, and count alone. Later, one takes the *k* smallest values of both memories. This gives exactly the memory of one router that saw both lists. Nobody is counted twice.

### Check yourself

1. A program reads a list of numbers from 1 to *N*, once, and must say whether some number comes twice. It uses no coins. Show that it needs at least *N* bits.
2. In step 2 of the last proof, why are three different numbers *not* independent?
3. A program counts how many numbers are in the list (not: how many different ones). How much memory does it need for lists with at most *m* numbers?

<details><summary>Answers</summary>

1. For each subset *A* of {1, ..., *N*}, take the list of its elements. If *A* ≠ *A*′, some number *i* is in one of them but not in the other. Take *B* = (*i*). Then one answer is yes and the other no. There are $`2^N`$ subsets.
2. *a* and *b* are fixed by two values. So the third value is determined.
3. It must distinguish the *m* + 1 lengths 0, ..., *m*. A counter with ⌈log₂(*m* + 1)⌉ bits is enough, and by Theorem 31.13 with *B* = the empty list, also necessary.

</details>

## 31.6 Counting questions

Now there is only one person. She wants to know *f*(*x*), but *x* is hidden. She may ask "what is bit number *i*?", and each question costs 1. Think of bits that are on a slow disk, or of tests that take a day.

<div class="thm" id="thm-31-16" data-status="definition" data-uses="">

**Definition 31.16 (decision tree, certificate).** Let *f* be a function from {0, 1}$`^n`$ to {0, 1}. A **decision tree** for *f* is a tree in which each inner node asks for one bit of *x* and has two children, for the answers 0 and 1. Each leaf has a value, and for each *x*, the way of *x* ends at a leaf with the value *f*(*x*). *D*(*f*) is the smallest depth of a decision tree for *f*.

A **certificate** for *x* is a set of places such that each word *z* that agrees with *x* at these places has *f*(*z*) = *f*(*x*). Let $`C_1(f)`$ be the smallest number *c* such that each *x* with *f*(*x*) = 1 has a certificate with at most *c* places, and $`C_0(f)`$ the same for the value 0. (If there is no such *x*, it is 0.)

</div>

<figure>
<img src="../figures/fig31-7.svg" width="680" alt="A decision tree of depth 3 for a function of four bits: bit a chooses which of the pairs b and c, or d alone, is asked.">
<figcaption><b>Figure 31.7</b> A decision tree with depth 3 for "if <i>a</i> = 1, then <i>b</i> ∧ <i>c</i>, otherwise <i>d</i>". On the right: the smallest set of places that proves the value, if somebody shows you where to look.</figcaption>
</figure>

A certificate is the NP version of a decision tree: somebody who knows *x* tells you where to look. Finding the way yourself can be more expensive. But here, unlike for time, we can prove that the difference is not large:

<div class="thm" id="thm-31-17" data-status="proved" data-uses="31.16">

**Theorem 31.17 (asking and proving).** For each *f*, both $`C_0(f)`$ and $`C_1(f)`$ are at most *D*(*f*), and *D*(*f*) ≤ $`C_0(f) \times C_1(f)`$.

</div>
<div class="proof">

1. The questions on the way of *x* are a certificate for *x*, because each *z* with the same answers ends at the same leaf. This is the first part.
2. If *f* has only one value, *D*(*f*) = 0. Now let *f* have both values. Call a pair of a set of places and their values a **pattern**. A 1-pattern is a certificate with at most $`C_1`$ places for some word with the value 1, together with its bits at these places. 0-patterns are defined in the same way.
3. *A 1-pattern and a 0-pattern always have a common place with different bits.* Otherwise there would be a word that agrees with both, and *f* would be 1 and 0 for it.
4. The method: repeat the following round $`C_0`$ times. If there is a 1-pattern that agrees with all bits known so far, choose one, and ask for all of its places that are not known yet. This costs at most $`C_1`$ questions per round. If there is none, do nothing.
5. *Claim.* After the $`C_0`$ rounds, *f*(*x*) = 1 if and only if there is a 1-pattern that agrees with all known bits. So the method is right, and it asks at most $`C_0 \times C_1`$ questions.
6. If *f*(*x*) = 1, then *x* itself has a 1-pattern. It agrees with everything that is known.
7. If *f*(*x*) = 0, take a 0-pattern of *x*. Look at a round in which a 1-pattern was chosen. By step 3, the two patterns have a common place with different bits. This place was not known before the round: the 1-pattern agrees with the known bits, the 0-pattern agrees with *x*, and so they could not differ at a known place. After the round, it is known.
8. So in each such round, at least one more place of the 0-pattern becomes known. It has at most $`C_0`$ places. So if all $`C_0`$ rounds had a pattern, now the whole 0-pattern is known. By step 3, no 1-pattern can agree with it. And if in some round there was no 1-pattern, there is none later either, because more bits are known then.

</div>

In the language of Chapters 20 and 21: for questions, "NP ∩ coNP = P" is true and proved. For time, nobody knows.

For lower bounds, there is a beautiful trick with polynomials. Each function *f* from {0, 1}$`^n`$ to {0, 1} can be written as a polynomial in which each variable appears at most to the first power. For example, *x* or *y* is *x* + *y* − *xy*.

<div class="thm" id="thm-31-18" data-status="proved" data-uses="31.16">

**Theorem 31.18 (depth and degree).** (a) For each *f* there is exactly one polynomial with rational coefficients, in which no variable has a power larger than 1, that has the value *f*(*x*) for each *x* in {0, 1}$`^n`$. We call its degree the **degree** of *f*.

(b) The degree of *f* is at most *D*(*f*).

(c) So "is at least one bit 1?" and "is the number of ones odd?" both need all *n* questions.

</div>
<div class="proof">

1. *There is one, and its degree is at most the depth.* Take a decision tree with the depth *D*(*f*). For each leaf with the value 1, multiply one factor for each question on the way: $`x_i`$ if the answer was 1, and 1 − $`x_i`$ if it was 0. (We may assume that no way asks for the same bit twice.) This product is 1 if *x* arrives at this leaf, and 0 otherwise. The sum over all leaves with the value 1 is *f*(*x*). Each product has at most *D*(*f*) factors.
2. *There is only one.* Let *g* and *g*′ be two such polynomials, and suppose that *q* = *g* − *g*′ is not the zero polynomial. Take a term of *q* with as few variables as possible, and let *S* be the set of its variables. Let *x* be 1 for the variables in *S*, and 0 for all others. Every other term of *q* contains a variable outside of *S*, because it has at least as many variables and is not the same set. So all other terms are 0. Then *q*(*x*) is the coefficient of our term, which is not 0. But *q*(*x*) = *f*(*x*) − *f*(*x*) = 0. This is a contradiction.
3. *(c)* "At least one 1" is $`1 - (1 - x_1)(1 - x_2) \cdots (1 - x_n)`$. The product $`x_1 \cdots x_n`$ has the coefficient 1 or −1, so the degree is *n*.
4. The number of ones is odd: $`\frac{1}{2}(1 - (1 - 2x_1)(1 - 2x_2) \cdots (1 - 2x_n))`$, because each factor is 1 for $`x_i`$ = 0 and −1 for $`x_i`$ = 1. The product $`x_1 \cdots x_n`$ has the coefficient $`-\frac{1}{2}(-2)^n`$, which is not 0.

</div>

So hard facts about programs follow from the degree of a polynomial. Chapter 36 uses the same idea against circuits.

Now the most famous bound of this kind. The questions are not "what is bit *i*?", but "is number *i* smaller than number *j*?".

<div class="thm" id="thm-31-19" data-status="proved" data-uses="">

**Theorem 31.19 (sorting).** Each method that sorts *n* different numbers, and that learns about them only through comparisons of two numbers, needs at least log₂(*n*!) comparisons in the worst case. This is at least (*n*/2) × log₂(*n*/2).

</div>
<div class="proof">

1. The method is a tree. Each node is a comparison with two possible results. Each leaf says how to rearrange the numbers.
2. There are *n*! orders in which the numbers can stand at the beginning. Two different orders need two different rearrangements. So the tree has at least *n*! leaves.
3. A tree with depth *t* has at most $`2^t`$ leaves. So *t* ≥ log₂(*n*!).
4. In *n*! = 1 · 2 ⋯ *n*, at least *n*/2 factors are at least *n*/2. So *n*! ≥ $`(n/2)^{n/2}`$.

</div>

For five numbers, 5! = 120 > $`2^6`$. So 6 comparisons are not enough. (7 are.) *Merge sort* sorts both halves of a list and then joins them, always taking the smaller first element. It needs at most *n*⌈log₂ *n*⌉ comparisons. So up to a constant factor, it cannot be beaten by comparisons.

But look at the hypothesis. *Radix sort* looks at the *digits* of the numbers: it puts them into ten boxes by their last digit, then by the digit before it, and so on. It is not a method of this kind, and for short keys it is faster than *n* log *n*. So the theorem is not a wall around all programs. It tells you what you have to give up if you want to be faster.

Counting leaves gives a poor bound if there are only two answers, because then two leaves could be enough. In such a case, one can play the **adversary**: an enemy who does not fix the input at the beginning. She answers each question in the worst possible way, as long as some input fits all her answers.

<div class="thm" id="thm-31-20" data-status="proved" data-uses="">

**Theorem 31.20 (is a graph connected?).** Let *n* ≥ 2. Someone may ask questions of the form "is there an edge between *u* and *v*?" about an undirected graph with *n* vertices. To decide in the worst case whether the graph is connected, all *n*(*n* − 1)/2 questions are necessary.

</div>
<div class="proof">

1. *The adversary.* At each time, let *G* be the graph with all edges to which she has said "yes" and all pairs that have not been asked yet. When she is asked for a pair *e*, she says "no" if *G* without *e* is still connected. Otherwise, she says "yes".
2. *G is always connected.* It is at the beginning, with all pairs. "Yes" does not change *G*. "No" is said only if *G* stays connected.
3. *An edge with "yes" is never on a cycle of G.* When she said "yes" to *e*, *G* without *e* was not connected. If *e* were on a cycle, one could go around the other way, and *G* without *e* would be connected. Later, *G* only loses edges, so no new cycle appears.
4. Now suppose that somebody gives an answer while a pair *e* = {*u*, *v*} has not been asked yet. If the answer is "not connected", it is wrong for the graph *G*, which fits all answers.
5. If the answer is "connected", look at the graph with only the "yes" edges. It fits all answers, too. If it were connected, it would contain a way from *u* to *v*. Together with *e*, this way would be a cycle in *G* that contains an edge with "yes". This contradicts step 3. So it is not connected, and the answer is wrong for it.

</div>

<figure>
<img src="../figures/fig31-8.svg" width="680" alt="Six questions about a graph with four vertices. The adversary says no, no, yes, no, yes, yes. Only the last answer decides.">
<figcaption><b>Figure 31.8</b> The adversary at work. She says "yes" only if she must. For example, after "no" to A–B and A–C, the edge A–D is the last one at A. So the last question is as important as the first one.</figcaption>
</figure>

### Check yourself

1. *Majority* of three bits: find *D*, $`C_0`$, and $`C_1`$.
2. Why does Theorem 31.19 not say that one needs log₂(*n*!) questions to find the *largest* number?
3. A game: the adversary has a number from 1 to 1000, and you ask "is it at most *k*?". How many questions do you need?

<details><summary>Answers</summary>

1. *D* = 3: if the first two answers are different, the third bit decides, and an adversary can always arrange this. $`C_0 = C_1 = 2`$: two equal bits prove the majority. This fits to Theorem 31.17: 3 ≤ 4.
2. Then many orders have the same answer, so one leaf can be right for many of them. In fact, *n* − 1 comparisons are enough. (And necessary: each number except the largest one must lose at least once.)
3. You need 10. The tree has at least 1000 leaves, and $`2^9 \lt 1000 \le 2^{10}`$. Binary search does it.

</details>

## From idea to use

**The beginning.** Andrew Yao defined this game in 1979 [8]. In the same year, and at the same conference, Clark Thompson used the flow of information for the design of chips [9]. Cut a chip in the middle. If many bits must cross the cut, then the chip needs many wires, or much time. So for tasks like the Fourier transform, area × time² cannot be small.

**Comparing copies.** The tool `rsync` (Andrew Tridgell and Paul Mackerras, 1996) updates a file on another computer. The computers exchange short checksums of blocks, and send only the blocks that are different [10]. The database Apache Cassandra compares its copies with trees of hash values (*Merkle trees*). If two values at the top are equal, nothing else is sent. If not, the computers go down in the tree to the parts that are different [11]. This is part 3 of the lab. (Theorem 31.10 does not apply to such tools directly, because they do not use its polynomials. `rsync` mixes a new seed into its checksums for each run [19], which is the same idea. But that two different files nearly never have the same checksum is a *belief* here, and not a theorem.)

**Counting visitors.** The database Redis has a command that counts different elements with at most 12 kilobytes and a standard error of 0.81 percent, for up to $`2^{64}`$ elements. It uses the method *HyperLogLog* [12], published by Philippe Flajolet and others in 2007 [13]. It is related to our method: it does not store the smallest hash values, but only the largest number of zeros at the beginning of a hash value, in many groups. Google's BigQuery has the function `APPROX_COUNT_DISTINCT` for the same purpose [14]. Its documentation says that the result is an estimate, and not necessarily exact. Now you know why: if the data is read only once, an exact answer needs memory for all elements.

**Lower bounds as a service.** Communication is used to prove limits for streams, for data structures, for circuits (question 6 of the quiz), and for distributed algorithms. Alon, Matias, and Szegedy began the theory of streams with it [7]. The theorem about "no common 1" plays there the role that 3-SAT plays for NP: one translates it into other problems.

**Decision trees.** The bound for sorting tells the authors of libraries not to look for a comparison sort with *n* steps. (The degree of a polynomial is also the standard tool for questions to *quantum* computers. The survey of Harry Buhrman and Ronald de Wolf shows how [15].)

**What has no direct use.** Nobody runs the protocols for "*x* ≤ *y*" to save money. Messages in real networks have headers with hundreds of bits, and *latency*, the time that a message travels, is often more important than the number of bits. A protocol with 20 rounds of one bit is worse in practice than one round with 1000 bits.

## Summary

- A conversation belongs to a rectangle in the table of *f*. A protocol with cost *c* cuts the table into at most $`2^c`$ rectangles with one value each.
- Lower bounds: a fooling set, or the rank of the table. Equality, "*x* ≤ *y*", and "no common 1" all cost *n* + 1. The rank can be exponentially better than fooling sets.
- With coins, equality costs only about 2 log₂ *n* bits. "No common 1" stays expensive.
- The memory of a program that reads a list once is a message to its own future. Exact counting of different numbers below *N* needs *N* bits. An estimate with coins needs a few kilobytes.
- For questions: count the leaves (sorting), look at the degree of the polynomial, or play the adversary. *D* ≤ $`C_0 \times C_1`$.

*To read more.* The standard book is by Eyal Kushilevitz and Noam Nisan [16]. Chapter 13 of Arora and Barak covers communication, and their Chapter 12 decision trees. We leave out: the proof of Theorem 31.12, protocols with more than two people, the discrepancy method, information costs, and lower bounds for data structures.

## Lab 31: Few bits, few questions

**Goal.** Compare files with a few bits, calculate exact costs, count with little memory. **Time:** about 4 hours. You can stop after each part. **Files:** [lab-31.zip](https://leorium.com/toc/downloads/lab-31.zip). Unpack it, and open a terminal in its folder.

```bash
sh run.sh
```

**Part 1. Predictions (10 minutes).** Fill in `predict.h`.

**Part 2. One short message (30 minutes).** Write `alice` and `bob`. The file `lab.h` gives you the prime number $`2^{61} - 1`$. *Hint:* take a whole byte as a coefficient, and use Horner's method. How large is the error for 2,000,000 bytes?

**Part 3. The first difference (45 minutes).** Two files are different. Where? You may ask for fingerprints of parts of the other file. Write `print` and `first_difference`.

**Part 4. Exact costs (60 minutes).** Write `cost` and `fooling` for tables with at most 8 rows and columns. *Hint:* a set of rows is a number with 8 bits. A protocol cuts a rectangle into two. Remember the results.

**Part 5. Different numbers (50 minutes).** Write the sketch of Theorem 31.15 with 4096 bytes, with one change: if *a* is 0, choose again. So the sketch is *always* exact for few different numbers. The tests ask for more than the theorem promises: at most 20 percent error in 95 of 100 cases, with room for only about 500 values. The measurement in Section 31.5 shows that the method is better than its proof. Two sketches can be merged.

**Part 6. Questions (40 minutes).** Write `questions` and `certificate`.

**Questions to answer afterward.** (a) `first_difference` compares fingerprints up to 21 times. What is the probability that at least one of them is wrong? (b) Why may the sketch not store the numbers themselves, but only hash values, if the numbers were chosen by an enemy? (c) Use `cost` to find a table with 4 rows and 4 columns that costs only 2 bits but has 4 different rows. What does this say about a single message from Alice to Bob?

<details><summary>Solution and answers (open after trying)</summary>

```c
static num times(num a, num b) { return (num)((wide)a * b % PRIME); }
num print(const uint8_t *p, size_t count, num r) {
    num v = 0;
    while (count-- > 0) v = (times(v, r) + p[count]) % PRIME;       /* Horner: from the last byte to the first */
    return v;
}
static num point(void) { num r; do r = coins(61); while (r >= PRIME); return r; }
Message alice(const uint8_t *file, size_t n) { const num r = point(); return (Message){ r, print(file, n, r) }; }
int bob(const uint8_t *file, size_t n, Message m) { return print(file, n, m.a) == m.b; }
```

```c
size_t first_difference(const uint8_t *file, size_t n) {
    size_t from = 0, count = n; num r = point();        /* the first difference is in this part, or nowhere */
    if (remote(0, n, r) == print(file, n, r)) return n;
    while (count > 1) {
        const size_t half = count / 2; r = point();
        if (remote(from, half, r) == print(file + from, half, r)) { from += half; count -= half; }
        else count = half;
    }
    return from;
}
```

```c
static signed char known[256][256];                     /* the cost of a rectangle: a set of rows and a set of columns */
static int best(const Table *t, int R, int C) {
    if (known[R][C] >= 0) return known[R][C];
    int seen = 0;
    for (int i = 0; i < t->rows; i++) for (int j = 0; j < t->cols; j++) if (R >> i & 1 && C >> j & 1) seen |= 1 << t->at[i][j];
    if (seen != 3) return known[R][C] = 0;              /* only one value: both know the answer */
    int b = 99;
    for (int A = (R - 1) & R; A; A = (A - 1) & R) {     /* Alice speaks: 1 if her row is in A, otherwise 0 */
        const int x = best(t, A, C), y = best(t, R & ~A, C), z = 1 + (x > y ? x : y); if (z < b) b = z;
    }
    for (int A = (C - 1) & C; A; A = (A - 1) & C) {     /* Bob speaks */
        const int x = best(t, R, A), y = best(t, R, C & ~A), z = 1 + (x > y ? x : y); if (z < b) b = z;
    }
    return known[R][C] = (signed char)b;
}
int cost(const Table *t) { memset(known, -1, sizeof known); return best(t, (1 << t->rows) - 1, (1 << t->cols) - 1); }
```

```c
static int extend(const Table *t, int v, int row, int *col) {       /* col[i]: the column chosen for row i, or -1 */
    if (row == t->rows) return 0;
    col[row] = -1; int most = extend(t, v, row + 1, col);           /* no pair in this row */
    for (int c = 0; c < t->cols; c++) {
        if (t->at[row][c] != v) continue;
        int ok = 1; for (int i = 0; i < row && ok; i++) if (col[i] >= 0) ok = t->at[i][c] != v || t->at[row][col[i]] != v;
        if (!ok) continue;
        col[row] = c; const int x = 1 + extend(t, v, row + 1, col); if (x > most) most = x;
    }
    col[row] = -1; return most;
}
int fooling(const Table *t, int v) { int col[MAX_SIDE]; return extend(t, v, 0, col); }
```

```c
/* word[0], word[1]: a and b of the hash function ax + b. word[2]: how many values are stored.
   word[3 ...]: the smallest hash values so far, all different, in increasing order. */
enum { K = 509 };
static void insert(Sketch *s, num h) {
    num *v = s->word + 3; int n = (int)s->word[2], lo = 0, hi = n;
    while (lo < hi) { const int m = (lo + hi) / 2; if (v[m] < h) lo = m + 1; else hi = m; }
    if (lo == K || (lo < n && v[lo] == h)) return;      /* too large, or already there */
    if (n == K) n--;                                    /* the largest one leaves */
    memmove(v + lo + 1, v + lo, (size_t)(n - lo) * sizeof *v); v[lo] = h; s->word[2] = (num)n + 1;
}
void sketch_start(Sketch *s) { memset(s, 0, sizeof *s); do s->word[0] = point(); while (!s->word[0]); s->word[1] = point(); }
void sketch_add(Sketch *s, num x) { insert(s, (times(s->word[0], x) + s->word[1]) % PRIME); }
void sketch_merge(Sketch *s, const Sketch *t) { for (num i = 0; i < t->word[2]; i++) insert(s, t->word[3 + i]); }
double estimate(const Sketch *s) {
    if (s->word[2] < K) return (double)s->word[2];      /* every different number is still there */
    return K * (double)PRIME / (double)s->word[3 + K - 1];
}
```

```c
/* asked: the set of the bits that are known. value: their values. */
static signed char memo[59049];                         /* 3^10 partial inputs: digit 0, 1, or 2 (not known) */
static int depth(const uint8_t *f, int n, int code, int asked, int value) {
    if (memo[code] >= 0) return memo[code];
    int seen = 0; const int open = ((1 << n) - 1) & ~asked;
    for (int s = open; ; s = (s - 1) & open) { seen |= 1 << (f[value | s] != 0); if (!s) break; }
    if (seen != 3) return memo[code] = 0;
    int b = 99;
    for (int i = 0, p = 1; i < n; i++, p *= 3) if (open >> i & 1) {
        const int x = depth(f, n, code - 2 * p, asked | 1 << i, value), y = depth(f, n, code - p, asked | 1 << i, value | 1 << i);
        const int z = 1 + (x > y ? x : y); if (z < b) b = z;
    }
    return memo[code] = (signed char)b;
}
int questions(const uint8_t *f, int n) {
    int all = 1; for (int i = 0; i < n; i++) all *= 3;
    memset(memo, -1, sizeof memo); return depth(f, n, all - 1, 0, 0);
}
int certificate(const uint8_t *f, int n, int v) {
    int worst = 0;
    for (int x = 0; x < 1 << n; x++) {
        if ((f[x] != 0) != v) continue;
        int least = n;
        for (int show = 0; show < 1 << n; show++) {     /* show these bits of x: is every input with the same bits a v? */
            const int size = __builtin_popcount((unsigned)show), open = ((1 << n) - 1) & ~show; if (size >= least) continue;
            int ok = 1; for (int s = open; ok; s = (s - 1) & open) { ok = (f[(x & show) | s] != 0) == v; if (!s) break; }
            if (ok) least = size;
        }
        if (least > worst) worst = least;
    }
    return worst;
}
```

The predictions are 1001, 1, 0, 7, and 15. For the second one: with a prime number between 10⁹ and $`2^{30}`$, 30 + 30 + 1 = 61 bits give an error below one in a million. For the third one: *N* = 10⁶, so Theorem 31.14 asks for 10⁶ bits = 125,000 bytes.

(a) One comparison of *n* bytes is wrong with a probability of at most *n*/$`2^{61}`$. For *n* ≤ 10⁶, the sum over 21 comparisons is below 21 × 10⁶/(2.3 × 10¹⁸) < 10⁻¹¹. (b) If the smallest *numbers* are stored, an enemy sends 1, 2, 3, ..., 1000 and then only large numbers. The sketch would see nothing of them. The random *a* and *b* make each set of numbers look alike, as long as the enemy does not know them. (c) For example, let the entry at (*x*, *y*) be the high bit of *x* for *y* < 2, and the low bit of *x* for *y* ≥ 2. The rows are 0000, 0011, 1100, and 1111, all different. Bob says whether *y* ≥ 2, and Alice sends the right bit of *x*: 2 bits. But if only Alice sends a message, it must distinguish the four rows, so it needs 2 bits, and then Bob still has to send the answer. So it matters who speaks first. With larger tables, the difference is exponential: Bob sends a place *i* with log₂ *n* bits, and Alice sends $`x_i`$. Without Bob's message, she would have to send all *n* bits.

</details>

## Quiz 31

Allow two and a half hours, on paper. The facts in questions 6, 8, and 9 are standard in this field.

1. True or false? (a) If a table has a fooling set for 1 with 100 pairs, each protocol costs at least 7 bits. (b) If all fooling sets are small, there is a cheap protocol. (c) With coins, equality costs less than without coins. (d) If *D*(*f*) = 10, some certificate has at least 4 places.
2. Alice and Bob each have a number from 0 to 7. The question is: *x* + *y* ≥ 8? Find a fooling set for 1 with 7 pairs and one for 0 with 8 pairs. What is the cost?
3. A list contains the letters *a* and *b*, at most *m* letters in total. A program reads it once and says whether there are equally many of both. How many bits of memory are necessary? How many are enough?
4. Show: if *f* can be written as an *or* of *k* functions, each one with ones exactly in a rectangle, then somebody who knows both inputs can convince Alice and Bob of *f*(*x*, *y*) = 1 with ⌈log₂ *k*⌉ bits that both read. What is *k* for "*x* ≠ *y*"? Compare with Theorem 31.6.
5. *Transfer.* Theorem 19.4 says that a machine with one tape needs about *n*² steps for palindromes. Tell the idea of its proof in the language of Alice and Bob.
6. *Prove.* Let *f* be a function from {0, 1}$`^n`$ to {0, 1} with both values. In the game $`K_f`$, Alice gets a word *x* with *f*(*x*) = 1, and Bob a word *y* with *f*(*y*) = 0. They must agree on a place *i* with $`x_i \ne y_i`$. Show: if *f* has a formula tree of *and* and *or* gates with two inputs each, and with $`x_i`$ and ¬$`x_i`$ at the leaves, of depth at most *t*, then $`K_f`$ has a protocol with cost at most *t*. Then show the other direction.
7. *Find the flaw.* "A program with coins and with 100 bits of memory cannot count different numbers up to 20 percent. For by Theorem 31.14(b), a program with coins needs a constant times *N* bits."
8. Show with a polynomial: the function "(*a* ∧ *b*) ∨ (*c* ∧ *d*)" needs 4 questions. What are $`C_0`$ and $`C_1`$? Generalize it to *k* groups with *k* bits each, and compare with Theorem 31.17.
9. *Prove.* Even the *average* number of comparisons of a sorting method, over all *n*! orders, is at least log₂(*n*!). Use: in a binary tree with *L* leaves, the average depth of the leaves is at least log₂ *L*.
10. *Design.* Two data centers have 10⁹ records each, with 1000 bits per record, in the same order. About 50 records are different, at unknown places. Describe a protocol to find and copy them. Estimate the number of bits and rounds.
11. *Compare.* A company has 1000 servers. Each one sees a stream of user numbers, and one wants the number of different users of the whole day. Compare: (a) each server sends its set of users; (b) each server sends a sketch as in Theorem 31.15, with the same *a* and *b*; (c) each server sends its *number* of different users. Which ones give a good answer? What does (b) cost for *k* = 512 and values with 8 bytes?
12. *Improve.* Two numbers *x* and *y* with *n* bits. With coins, find out whether *x* ≤ *y* with far fewer than *n* bits. Give the cost up to a constant factor, for an error of at most 1/3.
13. *Find the mistake.* "The ones of the table '*x* = *y*' can be covered by $`2^n`$ rectangles without zeros. A protocol sends the number of the rectangle, which has *n* bits. So the cost of equality is at most *n*, and Theorem 31.6 is wrong."
14. *Find the mistake.* "In a protocol, the bits 0110 are sent for (*x*, *y*) and the bits 1011 for (*x*′, *y*′). Both have four bits, so both pairs are in the same rectangle, and (*x*, *y*′) is in it, too."
15. *Rectangles with coins.* Take a protocol with shared coins and error *ε*, and fix one word of coins. (a) Do the leaves still give rectangles? (b) What is not true any more? (c) Why does a fooling set say nothing here? Use the fingerprint protocol for equality as an example.

<details><summary>Answers (open after finishing the whole quiz)</summary>

1. (a) True: log₂ 100 = 6.6, and the cost is a whole number. (b) False: Theorem 31.8. (c) True for large *n*. (d) True: 10 ≤ $`C_0 \times C_1`$, so one of the two is at least √10 > 3.

2. For 1: the pairs (*x*, 8 − *x*) with *x* = 1, ..., 7. For *x* < *x*′, the pair (*x*, 8 − *x*′) has the sum 8 + *x* − *x*′ < 8. For 0: the pairs (*x*, 7 − *x*) with *x* = 0, ..., 7. For *x* < *x*′, the pair (*x*′, 7 − *x*) has a sum of at least 8. So there are at least 15 leaves, and the cost is at least 4. By Theorem 31.3, it is 4.

3. After *i* letters *a* with 0 ≤ *i* ≤ *m*/2, the futures are different: only $`b^i`$ makes the numbers equal. The same for the letter *b*. So there are at least 2⌊*m*/2⌋ + 1 different memories, about log₂ *m* bits. A counter for the difference, from −*m* to *m*, is enough: ⌈log₂(2*m* + 1)⌉ bits.

4. The person says the number of a rectangle that contains (*x*, *y*). Alice checks that *x* is in its rows, Bob that *y* is in its columns. For "*x* ≠ *y*", take the 2*n* rectangles "$`x_i`$ = 1 and $`y_i`$ = 0" and "$`x_i`$ = 0 and $`y_i`$ = 1". So about log₂ *n* + 1 bits are enough to *prove* that two files are different: "look at bit number *i*". To *find* out whether they are equal costs *n* + 1. This is the NP version of communication. (For "*x* = *y*", each rectangle has only one pair, so *k* = $`2^n`$.)

5. The words in Chapter 19 have the form $`x\,b^m\,x^R`$, where *x* has *m* letters: a word, a middle part of equal letters, and the first word backward. Cut the tape in the middle part $`b^m`$. The left side is Alice, the right side Bob. The machine is a protocol: each time the head crosses the cut, it carries its state, a message of log₂(*s* + 1) bits. To compare *x* with $`x^R`$ is equality, so a constant times *m* bits must cross. So there are about *m*/log₂(*s* + 1) crossings, at *each* of the *m* cuts. The sum of all crossings is at most the number of steps: about *m*². (One must be careful: a fooling set shows this for *one* word at each cut. The proof in Chapter 19 shows that most words need many crossings, so that one word works for many cuts.)

6. *From the formula to the protocol.* Both go down from the top of the formula, and keep this true: the part at the present gate gives 1 for *x* and 0 for *y*. At an *or* gate, some child gives 1 for *x*. Alice sends which one (1 bit). This child gives 0 for *y*, because the *or* is 0. At an *and* gate, Bob sends a child that gives 0 for *y*. At a leaf $`x_i`$ or ¬$`x_i`$, the values for *x* and *y* are different, so *i* is right. The cost is at most *t*. *From the protocol to the formula.* We show for each node of the protocol whose rectangle *A* × *B* is not empty: there is a formula that is 1 on *A* and 0 on *B*, and its depth is at most the depth of the tree below this node. At a leaf with the answer *i*, all *x* ∈ *A* and *y* ∈ *B* have $`x_i \ne y_i`$. So $`x_i`$ is constant on *A*, and has the other value on *B*. Take $`x_i`$ or ¬$`x_i`$. If Alice speaks, *A* = $`A_0 \cup A_1`$, and there are formulas $`F_0`$, $`F_1`$ that are 1 on $`A_0`$ and $`A_1`$, and 0 on *B*. Take $`F_0 \vee F_1`$. If Bob speaks, take $`F_0 \wedge F_1`$. (If one of the two children has an empty rectangle, there is nothing to connect: take the formula of the other child alone.) At the top, *A* contains all words with the value 1 and *B* all with 0. (Mauricio Karchmer and Avi Wigderson, 1990 [17].)

7. Theorem 31.14(b) is about *exact* answers that are right with probability 2/3. With 20 percent error allowed, the method of Theorem 31.15 needs only a few kilobytes, and other methods need even less. (100 bits are few, but this argument does not show that they are too few.)

8. 1 − (1 − *ab*)(1 − *cd*) = *ab* + *cd* − *abcd* has degree 4. So *D* = 4. A 1 is proved by one pair of ones, so $`C_1`$ = 2. A 0 is proved by one zero in each pair, so $`C_0`$ = 2. For *k* groups: the polynomial is $`1 - \prod(1 - \prod x_{ij})`$, with the term of all *k*² variables, so *D* = *k*². And $`C_0 = C_1 = k`$. So *D* = $`C_0 \times C_1`$: Theorem 31.17 cannot be improved in general.

9. The tree has at least *n*! leaves that are reached, one for each order. All orders are equally likely, so the average number of comparisons is the average depth of these leaves. *Proof of the fact, by induction over the tree:* for *L* = 1, it is clear. Let the two parts under the top have *A* and *B* leaves, with *A* + *B* = *L* (if a node has only one child that is reached, leave the node out; this makes the depth smaller). The average depth is at least $`1 + \frac{A}{L}\log_2 A + \frac{B}{L}\log_2 B`$. With *q* = *A*/*L*, this is $`1 + \log_2 L + q\log_2 q + (1 - q)\log_2(1 - q)`$. And $`-q\log_2 q - (1-q)\log_2(1-q) \le 1`$, with the largest value at *q* = 1/2: the derivative of the left side is log₂((1 − *q*)/*q*), which is positive below 1/2 and negative above. So quicksort cannot be better on average, either.

10. Build a binary tree over the records, with a fingerprint for each node (for example with 128 bits), and compare from the top down. Go only into nodes that are different. For 50 records, at most 50 nodes on each of the 30 levels are different, so at most 100 nodes per level are asked: 30 × 100 × 128 = 384,000 bits, plus Bob's replies, at most 100 bits per level, plus 50 × 1000 bits for the records, and 30 rounds. With 256 children per node, there are only 4 rounds, but 50 × 4 × 256 × 128 = 6.6 million bits. In practice, this is often better: one round between two continents takes 0.1 seconds or more. (The whole data has 10¹² bits.)

11. (a) is exact, but each server sends all of its users. (b) works: take the 512 smallest values of all. It costs 1000 × 512 × 8 bytes, about 4 megabytes in total, and it does not depend on the number of users. (c) does not work: users who were at several servers are counted several times. The sum only gives an upper bound, and the largest number a lower bound.

12. Find the first place (from the high bits) where *x* and *y* are different, with binary search as in part 3 of the lab. Then compare this one bit. There are ⌈log₂ *n*⌉ + 1 comparisons of fingerprints. Each one may be wrong with a probability of at most 1/(3(log₂ *n* + 2)). For this, it is enough to take a prime number of about 3*n* × (log₂ *n* + 2), so *O*(log *n*) bits for each fingerprint. Together *O*((log *n*)²) bits. (One can do better: with shared coins, each comparison costs only *O*(log log *n*) bits. Noam Nisan removed this factor, too.)

13. A cover is not a protocol. The number of the rectangle must be sent by somebody who *knows* it, and Alice does not know whether *y* is equal to *x*. A cover gives only the "proof" version of question 4: somebody who sees both inputs sends the number, and Alice and Bob check it. Also, a protocol must cut the *whole* table, with the zeros, into rectangles that do not overlap.

14. Only pairs with the same *leaf* are in one rectangle, which means the same bits, and not the same *number* of bits. At the first bit, the two conversations are already different.

15. (a) Yes. With fixed coins, it is a protocol without coins, so each leaf is a rectangle. (b) A rectangle may now contain cells with the wrong answer. Only on average over the coins, each cell is wrong with a probability of at most *ε*. (c) The proof for a fooling set needs that *all* cells of a rectangle have the right answer. For the fingerprints of equality, a rectangle with the answer "equal" contains all files with the same fingerprint, so it contains many wrong cells (*x*, *y*) with *x* ≠ *y*. For each pair of files, only few coins make this mistake. So lower bounds with coins, such as Theorem 31.12, need another idea. One way: choose a clever distribution of input pairs, and show that each rectangle for one of the answers either has a small probability or contains many wrong cells.

If you missed question 1, 2, 13, or 14, reread Sections 31.1 to 31.3; for 4 and 6, 31.2; for 12 and 15, 31.4; for 3, 5, 7, 10, and 11, 31.5; and for 8 and 9, 31.6.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| communication complexity | 通訊複雜度 | rank | 秩 |
| protocol | 協定 | shared coins | 公用隨機性 |
| rectangle | 矩形 | data stream | 資料串流 |
| fooling set | 愚弄集 | decision tree | 決策樹 |
| fingerprint | 指紋 | adversary argument | 對手論證 |

## References

1. L. Lovász and M. Saks, "Lattices, Möbius Functions and Communication Complexity", *FOCS* 1988, pp. 81–90. [doi:10.1109/SFCS.1988.21924](https://doi.org/10.1109/SFCS.1988.21924).
2. Shachar Lovett, "Communication Is Bounded by Root of Rank", *Journal of the ACM* 63(1), 2016, article 1. [doi:10.1145/2724704](https://doi.org/10.1145/2724704).
3. Benny Sudakov and István Tomon, "Matrix Discrepancy and the Log-Rank Conjecture", 2023. [arXiv:2311.18524](https://arxiv.org/abs/2311.18524).
4. Ilan Newman, "Private vs. Common Random Bits in Communication Complexity", *Information Processing Letters* 39(2), 1991, pp. 67–71. [doi:10.1016/0020-0190(91)90157-D](https://doi.org/10.1016/0020-0190%2891%2990157-D).
5. Bala Kalyanasundaram and Georg Schnitger, "The Probabilistic Communication Complexity of Set Intersection", *SIAM Journal on Discrete Mathematics* 5(4), 1992, pp. 545–557. [doi:10.1137/0405044](https://doi.org/10.1137/0405044).
6. A. A. Razborov, "On the Distributional Complexity of Disjointness", *Theoretical Computer Science* 106(2), 1992, pp. 385–390. [doi:10.1016/0304-3975(92)90260-M](https://doi.org/10.1016/0304-3975%2892%2990260-M).
7. Noga Alon, Yossi Matias, and Mario Szegedy, "The Space Complexity of Approximating the Frequency Moments", *Journal of Computer and System Sciences* 58(1), 1999, pp. 137–147. (First version 1996.) [doi:10.1006/jcss.1997.1545](https://doi.org/10.1006/jcss.1997.1545).
8. Andrew Chi-Chih Yao, "Some Complexity Questions Related to Distributive Computing", *STOC* 1979, pp. 209–213. [doi:10.1145/800135.804414](https://doi.org/10.1145/800135.804414).
9. C. D. Thompson, "Area-Time Complexity for VLSI", *STOC* 1979, pp. 81–88. [doi:10.1145/800135.804401](https://doi.org/10.1145/800135.804401).
10. Andrew Tridgell and Paul Mackerras, ["The rsync Algorithm"](https://rsync.samba.org/tech_report/), technical report, Australian National University, 1996.
11. Apache Cassandra documentation, ["Repair"](https://cassandra.apache.org/doc/latest/cassandra/managing/operating/repair.html), read in December 2026.
12. Redis documentation, ["HyperLogLog"](https://redis.io/docs/latest/develop/data-types/probabilistic/hyperloglogs/), read in December 2026.
13. Philippe Flajolet, Éric Fusy, Olivier Gandouet, and Frédéric Meunier, "HyperLogLog: The Analysis of a Near-Optimal Cardinality Estimation Algorithm", *Discrete Mathematics & Theoretical Computer Science Proceedings*, 2007. [doi:10.46298/dmtcs.3545](https://doi.org/10.46298/dmtcs.3545).
14. Google BigQuery documentation, ["Approximate aggregate functions"](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/approximate_aggregate_functions), read in December 2026.
15. Harry Buhrman and Ronald de Wolf, "Complexity Measures and Decision Tree Complexity: A Survey", *Theoretical Computer Science* 288(1), 2002, pp. 21–43. [doi:10.1016/S0304-3975(01)00144-X](https://doi.org/10.1016/S0304-3975%2801%2900144-X).
16. Eyal Kushilevitz and Noam Nisan, *Communication Complexity*, Cambridge University Press, 1996. [doi:10.1017/CBO9780511574948](https://doi.org/10.1017/CBO9780511574948).
17. Mauricio Karchmer and Avi Wigderson, "Monotone Circuits for Connectivity Require Super-Logarithmic Depth", *SIAM Journal on Discrete Mathematics* 3(2), 1990, pp. 255–265. [doi:10.1137/0403021](https://doi.org/10.1137/0403021).
18. Eric W. Weisstein, ["Log-Rank Conjecture"](https://mathworld.wolfram.com/Log-RankConjecture.html), *MathWorld*, read in December 2026. It lists the announcements of 2026.
19. [Manual of `rsync`](https://download.samba.org/pub/rsync/rsync.1), option `--checksum-seed`, read in December 2026.
