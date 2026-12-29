# Chapter 37. One-way functions and pseudorandomness

Until now, hardness was bad news. A problem that needs too much time is a problem that you cannot solve. In this last part of the book, we change sides. If something is hard for you, it is also hard for somebody who wants to read your messages. Can we *build* something from hardness?

Here is the first task. A secret needs random bits, and real coins are slow. So every computer uses a program that starts from a few random bits and makes millions of bits that look random. But a program without coins cannot make randomness. From 10 bits, it can make at most 1,024 different results, however long they are. An attacker with unlimited time can always see a difference: a truly random word with 100 bits is practically never one of these 1,024.

So the only hope is an attacker with *limited* time. What must be true about the world so that this hope is justified? The answer is surprisingly clean: it is enough that one function exists that is easy to calculate and hard to undo. This chapter proves the main steps. On the way, you will break three generators, and you will see why "each single bit looks fine" is not a proof.

By the end of the chapter you should be able to:

- predict the next outputs of generators that were not made for secrets;
- say exactly what an attacker may do, and what "negligible" means;
- explain why P ≠ NP does not seem to be enough for one-way functions;
- find a secret word with a program that guesses only slightly better than a coin;
- prove with hybrids that a generator may be used again and again.

You need Chapters 20, 27, and 28.

## 37.1 Three generators that fail

What does "looks random" mean? A first idea: the numbers are spread evenly, and the usual statistical tests find nothing. Many generators pass such tests. Let us attack three of them.

**Generator 1: multiply and add.** Choose a prime *p* and two numbers *a* and *c*. Each output is *a* times the output before, plus *c*, modulo *p*. This is a **linear congruential generator**. Take *p* = 101. You see the outputs 5, 67, 3, 43. You do not know *a* and *c*. What comes next?

<figure>
<img src="../figures/fig37-1.svg" width="680" alt="Pairs of outputs in a row of x -&gt; 12 x + 7 modulo 101. They lie on 12 parallel lines.">
<figcaption><b>Figure 37.1</b> Left: all pairs (output, next output) of the generator with <i>a</i> = 12, <i>c</i> = 7, <i>p</i> = 101. The points are not spread by chance: they lie on a few parallel lines. Right: from four outputs, one calculates everything. In the differences, the unknown <i>c</i> has disappeared.</figcaption>
</figure>

The differences of neighbors are 62, −64, and 40. Because *c* disappears in a difference, each difference is *a* times the one before. So *a* = −64 × 62⁻¹ = 12 modulo 101, and then *c* = 67 − 12 × 5 = 7. The next output is 12 × 43 + 7 = 523 ≡ 18. The attack needs a few multiplications and one inverse, for a prime of any size. (Only if two neighbors are equal, this fails. Then all outputs are equal, and the next one is clear, too.)

**Generator 2: only sums of bits.** Faster generators use shifts and exclusive or, like this one with 64 bits of state:

```c
x ^= x << 13; x ^= x >> 7; x ^= x << 17;
```

Look at one output bit. Each new state bit is a sum, modulo 2, of old state bits. So all outputs are *linear* functions of the 64 unknown bits of the first state. An attacker who sees enough output bits writes one linear equation for each, and solves them by elimination (Theorem 27.10). In the lab, 128 bits of output are enough to predict all later bits without a mistake.

The generator behind Python's `random` module is much larger, but it is linear, too. It is the *Mersenne Twister* of Makoto Matsumoto and Takuji Nishimura from 1998 [1], with a state of 19,937 bits. We tried it: our program looked at 624 outputs of `random.getrandbits(32)` and then predicted the next 1,000 outputs. All were right:

```text
outputs seen: 624 with 32 bits each
next 1000 outputs predicted correctly: 1000

```

This is not a mistake in Python. Its documentation says that the module "should not be used for security purposes" [2]. For simulations and games, the generator is very good.

**Generator 3: a good method with a poor beginning.** The start value of a generator is called the **seed**. Suppose that the generator itself is perfect, but that its seed is the time in seconds. An attacker who knows that a key was made this year tries all seconds of the year. There are about 32 million. This takes a moment.

<figure>
<img src="../figures/fig37-2.svg" width="680" alt="Number of possible seeds: 2^15 process number, 2^25 seconds of a year, 2^32, 2^48, 2^64, 2^128, 2^256.">
<figcaption><b>Figure 37.2</b> A secret cannot be better than its seed. The bars show the number of bits. Each additional bit doubles the time to try all seeds. For the colored sizes, trying is hopeless.</figcaption>
</figure>

This happened in the real world. In 2006, a change in the Debian version of the library OpenSSL removed nearly everything that went into the seed. Only the number of the running process was left, a number between 1 and 32,767. For almost two years, computers with this system made keys for remote logins, and for each kind of computer, type, and size, there were only 32,767 possible keys. If you looked at one of them alone, you could not see anything wrong. The mistake was found in May 2008 [3].

What do we learn? A list of tests is not enough. Each of the three generators passes many tests and fails against somebody who knows how it works. So we must demand more: *no* fast program may see the difference.

### Check yourself

1. The generator with *p* = 101 gives 10, 20, 50. Find *a* and *c*, and the next output.
2. Generator 2 has 64 bits of state. An attacker sees only the lowest bit of each output. Can the attack still work?
3. *Find the mistake.* "Our key has 256 bits. So an attacker needs $`2^{256}`$ attempts."

<details><summary>Answers</summary>

1. The differences are 10 and 30, so *a* = 3. Then *c* = 20 − 30 = −10 ≡ 91. The next output is 3 × 50 − 10 = 140 ≡ 39.
2. Yes. The lowest bit is a linear function of the state, too. The attacker needs at least 64 outputs, one equation for each. (In the lab, you use 128 bits, because there you do not even know the rule.)
3. It is the number of possible *seeds* that counts. If the program made the key from 32 random bits, there are at most $`2^{32}`$ different keys, and an attacker tries them in seconds.

</details>

## 37.2 Attackers and one-way functions

Now we make the hope exact. First: who is the attacker? We allow every program that is fast in the sense of this book, and it may toss coins. Second: when is the attacker successful? A program that guesses a key of *n* bits is right with probability $`2^{-n}`$. We cannot exclude this, and we need not. So we need a word for "so rare that it does not matter".

<div class="thm" id="thm-37-1" data-status="definition" data-uses="19.7 27.1">

**Definition 37.1 (attacker, negligible).** An **attacker** is a program with coins that needs at most polynomial time in the length of its input, for all results of its coins.

A function *ε* from the whole numbers *n* ≥ 1 to the real numbers ≥ 0 is **negligible** if for each polynomial *p* with positive values, *ε*(*n*) < 1/*p*(*n*) for all sufficiently large *n*.

</div>

An attacker is *one* program for all lengths. (Many books allow more: a family of circuits, one for each length, as in Chapter 30. The proofs of this chapter work for them, too.)

For example, $`2^{-n}`$ and $`2^{-\sqrt n}`$ are negligible, and $`1/n^{100}`$ is not. If *ε* is negligible and *q* is a polynomial with values ≥ 0, then *q*(*n*) × *ε*(*n*) is negligible, too: to get it below 1/*p*(*n*), use the definition with the polynomial *p* × (*q* + 1). The sum of two negligible functions is negligible. So an attacker cannot turn a negligible chance into a useful one by trying polynomially often. This is the reason for the definition.

If a chance *ε*(*n*) is *not* negligible, then there is a polynomial *p* with *ε*(*n*) ≥ 1/*p*(*n*) for *infinitely many* *n*. Read this twice. It does not say "for all large *n*". Many proofs in this chapter go through these infinitely many lengths.

<div class="thm" id="thm-37-2" data-status="definition" data-uses="19.7 37.1">

**Definition 37.2 (one-way function).** A function *f* from binary words to binary words is **one-way** if

- *easy forward:* a program without coins calculates *f*(*x*) in polynomial time;
- *hard backward:* for each attacker *A*, the following probability, over *x* and the coins of *A*, is negligible as a function of *n*. Choose *x* uniformly from all words with *n* bits. Give *y* = *f*(*x*) and the number *n*, written as *n* signs 1, to *A*. *A* writes some word *x*′ with *n* bits and *f*(*x*′) = *y*.

If also, for each *n*, *f* maps the words with *n* bits one to one onto the words with *n* bits, *f* is a **one-way permutation**.

</div>

Three details are important. *A* need not find *x* itself, only *some* word with the same result. The word *x* is chosen *at random*: a one-way function is hard for typical inputs, not only for some rare ones. And *A* gets *n* in a long form, because a function that cuts its input down to a few bits must not be "one-way" only because *A* has no time to write *x*′.

<figure>
<img src="../figures/fig37-3.svg" width="680" alt="Multiplying two 448-bit primes: a few microseconds. Factoring the product: about 30 GPU years. Records: 829 bits 2020, 862 and 896 bits 2026.">
<figcaption><b>Figure 37.3</b> The best-known candidate: multiply two large primes of the same size. Below: the largest products of this kind that were factored in public, before 2026 and now. The time to multiply hardly changes along this line.</figcaption>
</figure>

**Is multiplication one-way?** Nobody has proved it. On September 19, 2026, Stephen Weis factored the number RSA-896, which has 896 bits. It was made for a contest that began in 1991 and ended in 2007, as a product of two unknown primes with 448 bits each [4]. According to the report, this was the work of about 30 years on one graphics processor. In reality, up to 2,048 processors shared it, and it took 10 days. To check the result, our program multiplied the two published factors. This took a few microseconds. For products with 2,048 bits, which are usual in practice, no known method on ordinary computers comes near.

But this does not fit Definition 37.2 yet. There, the input is a uniform word, and two random numbers are usually not prime. (More than half of all products of two random numbers can be divided by 3.) To fit the definition, let *f* use its random bits to look for two primes first, as in Chapter 28, and then multiply them. (Without this step, the evidence speaks only about a small part of all inputs. Question 10 of the quiz is about such functions.)

Does P ≠ NP not already give us one-way functions? Nobody knows how. What we can prove is the other direction.

<div class="thm" id="thm-37-3" data-status="proved" data-uses="20.1 20.11 37.2">

**Theorem 37.3.** If a one-way function exists, then P ≠ NP.

</div>
<div class="proof">

*Idea.* An input *x* with *f*(*x*) = *y* is a certificate. If P = NP, one can find certificates.

1. Suppose that P = NP, and let *f* be a function that a program calculates in polynomial time. We show that *f* is not one-way.
2. Let *K* be the set of all pairs (*y*, $`1^n`$), written as words, for which there is an *x* with *n* bits and *f*(*x*) = *y*. This language is in NP: the certificate is *x*, and the check counts its *n* bits, calculates *f*(*x*), and compares.
3. By Theorem 20.11, if P = NP, a machine finds a certificate for each word in *K* in polynomial time.
4. For *y* = *f*(*x*), where *x* has *n* bits, the pair is in *K*. So the machine always finds an *x*′ with *n* bits and *f*(*x*′) = *y*. It is an attacker with the probability 1, and this is not negligible.

</div>

So a proof that one-way functions exist would also prove P ≠ NP. This is why there is none today. The other direction, "if P ≠ NP, then one-way functions exist", is open. NP-complete problems have hard instances, but perhaps these are rare, and nobody can produce them. For secrets, we need instances that are hard *and* that we can make together with their solution: choose *x*, calculate *f*(*x*). Russell Impagliazzo described in 1995 the five worlds that are possible as far as we know [5].

<figure>
<img src="../figures/fig37-8.svg" width="680" alt="Impagliazzo's five worlds, as nested possibilities.">
<figcaption><b>Figure 37.4</b> Impagliazzo's five worlds. In Pessiland, problems are hard on typical instances, and still there are no one-way functions. So hardness hurts, and does not help. In Cryptomania, two people who have never met can agree on a secret. The methods that protect the web today assume that we live there.</figcaption>
</figure>

Should you look for the best candidate? In one sense, it is already known. Leonid Levin described one fixed function *u* such that: *if* any one-way function exists, then *u* is one-way [6]. The idea is to read the input as a list of small programs with inputs, and to run each of them for a limited time. One of the first programs in the list calculates the one-way function. It is a beautiful result and useless in practice, because the program with the one-way function could have an enormous number in the list.

### Check yourself

1. Which of these functions are negligible? (a) $`2^{-n/1000}`$; (b) $`1/n^{\log n}`$; (c) 1/1000000; (d) the function that is $`2^{-n}`$ for even *n*, and 1/*n* for odd *n*.
2. Let *f*(*x*) be the word of *n* zeros, for each *x* with *n* bits. Everybody can guess the output, and nobody can find *x*. Is *f* one-way?
3. *f* is one-way. Let *g*(*x*) be *f*(*x*), but with the first half of *x* written after it. Is *g* always one-way? What does this say about "one-way" as a protection for *x*?

<details><summary>Answers</summary>

1. (a) Yes. (b) Yes: log *n* becomes larger than each constant exponent. (c) No, a constant is larger than 1/*n* for large *n*. (d) No: for infinitely many *n*, it is 1/*n*.
2. No. The attacker writes any word with *n* bits. It has the correct result. It is not necessary to find the original *x*.
3. No, not always. Let *f* use only the first half of its input: *f*(*x*₁*x*₂) = *h*(*x*₁) for a one-way function *h*. Then *f* is one-way, but *g* shows *x*₁. For other *f*, *g* can still be one-way: for example, if *f*(*x*₁*x*₂) = *h*(*x*₂). So a one-way function may show a large part of *x*. It only promises that *something* remains hidden.

</details>

## 37.3 A bit that nobody can guess

The last answer is a problem. A one-way function hides *x* as a whole. But which part of *x* can we use as a secret? Perhaps the first bit is visible, perhaps the second one. We want *one bit* about *x* that cannot be guessed noticeably better than by a coin.

<div class="thm" id="thm-37-4" data-status="definition" data-uses="37.1">

**Definition 37.4 (hidden bit).** Let *f* be a function and *b* a function that gives one bit, both calculated by programs in polynomial time. *b* is a **hidden bit** of *f* if for each attacker *A* there is a negligible *ε* such that for each *n*: if *x* is chosen uniformly from the words with *n* bits, then *A*, with the input *f*(*x*), writes *b*(*x*) with a probability of at most 1/2 + *ε*(*n*).

</div>

(The usual name is **hard-core bit** or *hard-core predicate*. We give *A* only *f*(*x*). In the theorems of this chapter, *f*(*x*) is as long as *x*, so *A* has enough time.)

A coin guesses each bit with probability 1/2. So the definition says: *f*(*x*) helps practically nothing. In 1989, Oded Goldreich and Leonid Levin found a hidden bit that works for *every* one-way function, after a small change of the function [7]. It is not a bit of *x*, but the sum of a random selection of its bits. This selection *r* is public.

The bit is *x* · *r*: the sum of all $`x_ir_i`$ modulo 2. To prove that it is hidden, we must show: *whoever guesses x · r a little better than a coin can invert f*. The program makes a short list of candidates, and the whole word *x* is among them. Before the theorem, let us see how this can be possible.

**A warm-up.** Fix *x*. Suppose that a program *guess*(*r*) is right for 90% of all *r*. To learn $`x_i`$, let $`e_i`$ be the word with a single 1 at position *i*. Then *x* · *r* + *x* · (*r* + $`e_i`$) = *x* · $`e_i`$ = $`x_i`$. Choose *r* uniformly and calculate *guess*(*r*) + *guess*(*r* + $`e_i`$). Each of the two places is uniform, so each answer is wrong with a probability of 10%, and both are right with a probability of at least 80%. Repeat this for many *r* and take the majority.

This works if *guess* is right for more than 75%. With 74%, the bound is 100% − 2 × 26% = 48%, and the majority may be wrong. This is not a weakness of our calculation. There are functions that are right for exactly 75% of all *r*, although two different words *x* fit equally well (question 4 of the quiz). For 75% or less, there can be several candidates for *x*, and the method must be able to find *all* of them.

**The trick.** The problem is that we ask twice. Suppose that somebody told us the true value of *x* · *r* for our random *r*. Then one question would be enough: *x* · *r* + *guess*(*r* + $`e_i`$). It would be right with a probability of 1/2 plus a little, and a majority over many *r* finds $`x_i`$. But nobody tells us these values. And we cannot guess hundreds of bits.

We can guess *twelve*. Choose 12 random words $`r_1, \dots, r_{12}`$, and guess the 12 bits $`x \cdot r_j`$. There are 4,096 possibilities, and we simply try all of them. For the correct one, we also know *x* · *r* for each *sum* of some of these words, because the bit of a sum is the sum of the bits. There are 4,095 such sums. By Theorem 27.11(d), they are pairwise independent, and by Theorem 27.4, this is enough for a majority vote.

<figure>
<img src="../figures/fig37-4.svg" width="680" alt="Three random words r1, r2, r3 give seven sums. If the three bits x.r1, x.r2, x.r3 are guessed right, all seven bits are known.">
<figcaption><b>Figure 37.5</b> The trick with three words instead of twelve. The secret is <i>x</i> = 1001. The three colored bits are guessed. The four bits below are their sums, so they come for free. Each row gives one vote for <i>x</i>₂. Here, <i>guess</i> is wrong in two rows, and the majority still says 0, which is correct.</figcaption>
</figure>

Now the exact statement. (The function *g* has inputs of even length. For an odd length, let *g* copy the last bit to the output. The bit *x* · *r* ignores it. In the proof, we speak only about even lengths. If an attacker is successful only for infinitely many odd lengths, one tosses the last bit oneself, and everything else is the same.)

<div class="thm" id="thm-37-5" data-status="proved" data-uses="27.2 27.4 27.11 37.1 37.2 37.4">

**Theorem 37.5 (Goldreich and Levin).** Let *f* be a one-way function for which *f*(*x*) has as many bits as *x*. For words *x* and *r* with *n* bits each, let *g*(*x*, *r*) = (*f*(*x*), *r*), and let *x* · *r* be the sum of all $`x_ir_i`$ modulo 2. Then *g* is one-way, and *x* · *r* is a hidden bit of *g*.

</div>
<div class="proof">

First, *g* is one-way: given *f*(*x*), choose *r* yourself and give (*f*(*x*), *r*) to an attacker for *g*. If it finds (*x*′, *r*) with *f*(*x*′) = *f*(*x*), it has inverted *f*. The rest is about the hidden bit.

*Idea.* An attacker *A* who guesses the bit becomes a program *guess* for many words *x*. From *guess*, we find *x* with the trick. This would invert *f*.

1. Suppose that *x* · *r* is not a hidden bit of *g*. Then there are an attacker *A* and a polynomial *p* such that for infinitely many *n*, *A*(*f*(*x*), *r*) = *x* · *r* has a probability of at least 1/2 + 2*η*, with *η* = 1/*p*(*n*). The probability is over *x*, *r*, and the coins of *A*. We may take a *p* with whole numbers as values and *p*(*n*) ≥ 4. Fix one of these *n*.
2. *Good words.* For a fixed *x*, let q(*x*) be the probability over *r* and the coins that *A* is right. Call *x* **good** if q(*x*) ≥ 1/2 + *η*. At least a part of *η* of all words is good: otherwise, the average of q(*x*) would be less than *η* × 1 + 1 × (1/2 + *η*) = 1/2 + 2*η*.
3. *The program B.* It gets *y* = *f*(*x*). Let *m* be the smallest number of the form $`2^k - 1`$ with *m* ≥ *n*/(2*η*²). *B* chooses *k* words $`r_1, \dots, r_k`$ with *n* bits uniformly. For each set *J* ⊆ {1, ..., *k*} that is not empty, let $`r_J`$ be the sum of the $`r_j`$ with *j* in *J*. There are *m* such sets.
4. For each *J* and each position *i*, *B* runs *A* with the input (*y*, $`r_J + e_i`$), each time with new coins. Let $`a_{J,i}`$ be the answer. (If *A* does not write one bit, let it be 0.)
5. *B* goes through all $`2^k`$ lists of bits $`(c_1, \dots, c_k)`$. For each one, let $`c_J`$ be the sum of the $`c_j`$ with *j* in *J*. It calculates a candidate *z*: the bit $`z_i`$ is the majority of the *m* bits $`c_J + a_{J,i}`$. (*m* is odd, so there is no draw.) If *f*(*z*) = *y*, *B* writes *z* and stops. If no candidate fits, *B* gives up.
6. *Time.* *m* < 2 × (*n*/(2*η*²)) + 1 = *n* × *p*(*n*)² + 1, so it is at most a polynomial. *B* runs *A* at most *mn* times and tries *m* + 1 candidates.
7. *One bit.* Let *x* be good. One of the lists is the correct one: $`c_j = x \cdot r_j`$ for all *j*. Then $`c_J = x \cdot r_J`$ for all *J*. Look at this list, and at one position *i*. The vote $`c_J + a_{J,i}`$ is equal to $`x_i`$ if and only if $`a_{J,i} = x \cdot (r_J + e_i)`$, that is, if *A* is right. Let $`X_J`$ be 1 in this case, and otherwise 0.
8. By Theorem 27.11(d), the words $`r_J`$ are uniform and pairwise independent. So the words $`r_J + e_i`$ are, too, and each run of *A* has its own coins. So the variables $`X_J`$ are pairwise independent, and each is 1 with the probability q(*x*) ≥ 1/2 + *η*.
9. If the majority is wrong, the average of the $`X_J`$ is less than 1/2, so it differs from q(*x*) by more than *η*. By Theorem 27.4, this has a probability of at most 1/(4*mη*²) ≤ 1/(2*n*).
10. *All bits.* By the union bound, some bit of *z* is wrong with a probability of at most *n* × 1/(2*n*) = 1/2. So for a good *x*, the correct list gives *z* = *x* with a probability of at least 1/2. Then *B* finds a word with *f*(*z*) = *y* (this one or another one before it).
11. The word *x* is good with a probability of at least *η*. So *B* inverts *f* with a probability of at least *η*/2 = 1/(2*p*(*n*)), for infinitely many *n*. This is not negligible, and *f* would not be one-way. (Another *n* does not matter: *B* knows *n* and the polynomial *p*, and always does the same.)

</div>

How good is this in practice? We took words with *n* = 32 bits and *k* = 12. The program *guess* was right for a fixed part of all *r*, and wrong for the rest. For each part, we hid 200 words:

```text
guess is right for   words found   calls of guess for each
     50.0%            0 of 200        131040
     51.0%            5 of 200        131040
     52.0%          168 of 200        131040
     53.0%          199 of 200        131040
     54.0%          200 of 200        131040
     55.0%          200 of 200        131040
     56.0%          200 of 200        131040
     57.0%          200 of 200        131040
     58.0%          200 of 200        131040
     59.0%          200 of 200        131040
     60.0%          200 of 200        131040
     61.0%          200 of 200        131040
     62.0%          200 of 200        131040

```

<figure>
<img src="../figures/fig37-5.svg" width="680" alt="Words found of 200: 50%: 0, 51%: 5, 52%: 168, 53%: 199, 54%: 200, 55%: 200, 56%: 200, 57%: 200, 58%: 200, 59%: 200, 60%: 200, 61%: 200, 62%: 200">
<figcaption><b>Figure 37.6</b> The same numbers. The proof promises success with a probability of at least one half if <i>guess</i> is right for 1/2 + <i>η</i> of all <i>r</i>, with 1/(4<i>mη</i>²) ≤ 1/(2<i>n</i>). For <i>m</i> = 4,095 and <i>n</i> = 32, this begins at about 56.25%. Here, 53% is already enough. The proof must also be right for the worst kind of mistakes, and ours are like coins.</figcaption>
</figure>

A program that is wrong in 47 of 100 cases was enough to find the whole secret. Turn this around: if *f* cannot be inverted, then *no* attacker guesses the bit with even 51%, for large *n*.

If you have read Chapter 35, you have seen this before. *guess* is a table near the linear function *x* · *r*, but with nearly half of all places wrong. The method finds a linear function that is a little nearer than chance, without reading the whole table. If there are several, each one is in the list of candidates with a probability of at least 1/2. In the lab, the votes for all 4,096 lists are calculated together, with the fast transform of that chapter.

### Check yourself

1. In step 8, why can we not be sure that the $`X_J`$ are independent all together? Where would the proof break if we used Hoeffding's bound (Theorem 27.5)?
2. *n* = 128, and *A* is right with probability q(*x*) = 0.51 for one fixed *x*. How large are *m* and *k*?
3. Why does *B* need *f*? What would happen if it could not check a candidate?

<details><summary>Answers</summary>

1. The third sum is the sum of the other two: from $`r_1`$ and $`r_2`$, one knows $`r_{\{1,2\}}`$. So the words are not independent, and three mistakes could be connected. For example, suppose that *A* is wrong exactly for the words that begin with 11. If it is wrong for $`r_1`$ and $`r_2`$, their sum begins with 00, so there it is right. Hoeffding's bound is only proved for independent variables, so step 9 would have no basis.
2. *η* = 0.01, so *m* ≥ 128/(2 × 0.0001) = 640,000. The next number of the form $`2^k - 1`$ is 1,048,575, with *k* = 20.
3. It has one candidate for each list, and only one list is known to be good. *f*(*z*) = *y* tells which one works. Without a check, *B* could only give a list of $`2^k`$ candidates, or choose one of them. The chosen one is *x* with a probability of at least $`2^{-k} \times 1/2`$ for a good *x*. (This would still be enough for the proof, because $`2^{-k}`$ is not negligible here.)

</details>

## 37.4 Bits that look random to every fast program

Now we can say what a good generator is. The definition is by Manuel Blum and Silvio Micali, and by Andrew Yao, in 1982 [8, 9].

<div class="thm" id="thm-37-6" data-status="definition" data-uses="37.1">

**Definition 37.6 (pseudorandom generator).** Let *G* be a function from binary words to binary words that a program without coins calculates in polynomial time. Let the length of *G*(*x*) be *ℓ*(*n*) > *n* for each *x* with *n* bits. *G* is a **pseudorandom generator** if for each attacker *D* that also gets *n*, written as *n* signs 1, the **advantage** of *D*

```math
\bigl|\,\text{P}(D(G(x)) = 1) - \text{P}(D(u) = 1)\,\bigr|
```

is negligible as a function of *n*. Here, *x* is uniform with *n* bits, *u* is uniform with *ℓ*(*n*) bits, and we do not write the *n* signs 1.

</div>

*D* is a **test**. It gets a word and says 1 or 0. It may do everything: count ones, look for repetitions, solve equations, try popular seeds. The definition does not contain a list of tests. It speaks about *all* fast tests, also about those that nobody has invented yet. Generators like the first two of Section 37.1 fail: "calculate *a* and *c* from the first four numbers, and compare the fifth one" is a fast test. (The third one is different. The definition demands a *uniform* seed, and there the seed was not uniform.)

Note what is *not* demanded. Without a time limit, there is always a test with an advantage of at least 1/2: "is there a seed with *n* bits for this word?" It says yes for each *G*(*x*). But at most half of all words with *ℓ*(*n*) ≥ *n* + 1 bits have a seed.

Can we make at least *one* additional bit? With a one-way permutation and a hidden bit, this is easy.

<div class="thm" id="thm-37-7" data-status="proved" data-uses="27.2 37.2 37.4 37.6">

**Theorem 37.7 (one more bit).** Let *f* be a one-way permutation with a hidden bit *b*. Then *G*(*x*) = *f*(*x*)*b*(*x*) is a pseudorandom generator from *n* to *n* + 1 bits.

</div>
<div class="proof">

*Idea.* *f*(*x*) alone is perfectly uniform, because *f* is a permutation. So the only thing that a test can notice is the last bit. And a test that sees whether the last bit fits can be used to guess it.

1. Let *D* be an attacker. Let $`q_1`$ be the probability that *D* says 1 for *f*(*x*)*b*(*x*), and let $`q_0`$ be this probability for *f*(*x*) with the *wrong* last bit 1 − *b*(*x*).
2. *f*(*x*) is uniform. So a uniform word *u* with *n* + 1 bits is the same as *f*(*x*) with a coin as the last bit. The coin is the right bit or the wrong one, each with probability 1/2. So P(*D*(*u*) = 1) = ($`q_1`$ + $`q_0`$)/2.
3. The advantage of *D* is therefore |$`q_1`$ − ($`q_1`$ + $`q_0`$)/2| = |$`q_1`$ − $`q_0`$|/2.
4. *A program that guesses.* *A* gets *y* = *f*(*x*). It tosses a coin *c* and runs *D*(*yc*). If *D* says 1, *A* writes *c*. Otherwise, it writes 1 − *c*.
5. If *c* is the right bit, *A* is right when *D* says 1, with probability $`q_1`$. If *c* is the wrong bit, *A* is right when *D* says 0, with probability 1 − $`q_0`$. Together, *A* is right with probability $`q_1`$/2 + (1 − $`q_0`$)/2 = 1/2 + ($`q_1`$ − $`q_0`$)/2.
6. Let *A*′ do the same, but write the opposite of *A*. It is right with probability 1/2 − ($`q_1`$ − $`q_0`$)/2.
7. *b* is a hidden bit. So there are negligible functions *ε* and *ε*′ with ($`q_1`$ − $`q_0`$)/2 ≤ *ε*(*n*) and −($`q_1`$ − $`q_0`$)/2 ≤ *ε*′(*n*). By step 3, the advantage of *D* is at most *ε*(*n*) + *ε*′(*n*), which is negligible.

</div>

With Theorem 37.5, each one-way permutation *f* gives such a generator: the seed is (*x*, *r*), and the output is *f*(*x*), *r*, and *x* · *r*. (For this, note that *g* is a permutation if *f* is one.)

### Check yourself

1. Is *G*(*x*) = *xx* (the word twice) a pseudorandom generator? Give a test and its advantage.
2. In Theorem 37.7, where does the proof use that *f* is a permutation? Give a one-way function for which *f*(*x*)*b*(*x*) fails at once.
3. *G* is a pseudorandom generator. Is *G*′(*x*) = "*G*(*x*) backward" one? Is *G*″(*x*) = "*G*(*x*), then the first bit of *x*" always one?

<details><summary>Answers</summary>

1. No. The test "is the first half equal to the second one?" always says 1 for *G*(*x*), and for a uniform word only with probability $`2^{-n}`$. The advantage is $`1 - 2^{-n}`$.
2. In step 2: *f*(*x*) must be uniform. For example, let *h* be a one-way function that keeps the length, let *a* be one bit, and *f*(*az*) = 0*h*(*z*). The bit *a* is a perfect hidden bit of *f*, because *f* ignores it. But *f*(*az*)*a* always begins with 0. The test "is the first bit 1?" has the advantage 1/2.
3. *G*′ is one: a test *D* for *G*′ gives a test for *G* that first turns the word around, with the same advantage. *G*″ need not be one. For example, let *G* use only the part of its seed after the first bit, and write this first bit at the beginning of its output. This *G* can be good. But for *G*″, the first and the last bit are always equal.

</details>

## 37.5 From one bit to a million

One additional bit is not much. But we can use the generator again. The step from *n* to *n* + 1 bits gives a new state with *n* bits and one bit for the output. Take the new state as the next seed.

<figure>
<img src="../figures/fig37-6.svg" width="680" alt="A chain of steps: each state gives the next state and one output bit.">
<figcaption><b>Figure 37.7</b> The chain. Each step is one use of the small generator <i>G</i>. The states stay secret, and the bits below are the output. Compare this with the generators of Section 37.1, which show their state.</figcaption>
</figure>

Is the long output still good? The first step starts from a uniform seed. But the second step starts from $`s_1`$, which was made together with the bit $`b_1`$ by a program. The promise about *G* speaks only about a new uniform seed that has nothing to do with the other bits. With a million steps, small errors could add up. We will see that their sum stays small. The proof is one of the most useful methods in this field: go from one end to the other in many small steps.

<div class="thm" id="thm-37-8" data-status="proved" data-uses="27.2 37.1 37.6">

**Theorem 37.8 (stretching).** Let *G* be a pseudorandom generator from *n* to *n* + 1 bits. Let *m* be a polynomial with whole numbers as values and *m*(*n*) > *n*. For a seed $`s_0`$ with *n* bits, let $`s_ib_i = G(s_{i-1})`$ for *i* = 1, ..., *m*(*n*), where $`s_i`$ has *n* bits and $`b_i`$ is the last bit. Then $`G_m(s_0) = b_1b_2\dots b_{m(n)}`$ is a pseudorandom generator.

</div>
<div class="proof">

*Idea.* Replace the output bits by real coins, one after the other. If a test sees a difference between the two ends, then it sees a difference between two neighbors. But neighbors differ only in one use of *G*.

1. *Hybrids.* Write *m* for *m*(*n*). For *i* = 0, ..., *m*, let the word $`H_i`$ be made as follows: the first *i* bits are coins. Then choose a uniform state *s* with *n* bits, and make the other *m* − *i* bits with the chain that starts at *s*.
2. $`H_0`$ is the output of $`G_m`$ for a uniform seed. $`H_m`$ is a uniform word with *m* bits.
3. Let *D* be an attacker, and let $`h_i`$ be the probability that *D* says 1 for $`H_i`$. We must show that |$`h_0 - h_m`$| is negligible.
4. *An attacker for G.* *D*′ gets a word *zb* with *n* + 1 bits, where *z* has *n* bits. Let *M* be the smallest power of 2 with *M* ≥ *m*. *D*′ chooses *i* uniformly from 1, ..., *M*, with log *M* coins. If *i* > *m*, it says 0 at once. Otherwise, it builds a word: first *i* − 1 coins, then *b*, then *m* − *i* bits of the chain that starts at *z*. It runs *D* on this word and gives the same answer.
5. *If zb* = *G*(*s*) *for a uniform s,* then *b* and the following bits are the chain that starts at *s*. So the word has *i* − 1 coins and then *m* − *i* + 1 bits of the chain. It is $`H_{i-1}`$.
6. *If zb is uniform,* then *b* is a coin, and *z* is a uniform state. So the word is $`H_i`$.
7. Each value of *i* has the probability 1/*M*. For *i* > *m*, both cases give 0. So

    $$\text{P}(D'(G(s)) = 1) - \text{P}(D'(u) = 1) = \frac1M\sum_{i=1}^m (h_{i-1} - h_i) = \frac{h_0 - h_m}{M} .$$

    In the sum, all terms except the first and the last one disappear.

8. *D*′ is an attacker, because *m* is a polynomial. So its advantage is a negligible function *ε*. By step 7, |$`h_0 - h_m`$| = *M* × *ε*(*n*) ≤ 2*m*(*n*) × *ε*(*n*), and a polynomial times a negligible function is negligible.

</div>

<figure>
<img src="../figures/fig37-7.svg" width="680" alt="Five hybrids for four bits: hybrid i has i uniform bits, and the rest comes from the generator. Chances 0.60, 0.58, 0.55, 0.51, 0.50.">
<figcaption><b>Figure 37.8</b> The hybrids for <i>m</i> = 4, with invented chances for a test. The two ends differ by 0.10. The four steps between them must add up to 0.10, so at least one of them is 0.025 or more. Choosing a random step gives 0.025 on average.</figcaption>
</figure>

Now look at the price. If *D* has the advantage 1/1000 against a million bits, *D*′ has only an advantage of about 1/1,000,000,000 against *G*. The theorem is about polynomials, where this does not matter. For a real system with a fixed length, it does. Who wants to rely on such a proof with real numbers must choose *G* so strong that even a tiny advantage is excluded. This is called the **loss** of the proof.

**An important detail.** The output must not contain the states. A generator that shows its states, like Generator 1, helps the attacker to continue the chain alone. But at the end, one may add the *last* state to the output, and the theorem is still true: $`H_m`$ gets a uniform state at its end, too.

### Check yourself

1. In step 4, *D*′ chooses *i* at random. Why does it not choose the *i* with the largest difference |$`h_{i-1} - h_i`$|?
2. A generator has the advantage at most $`2^{-80}`$ against all programs with a certain time. You make $`2^{30}`$ bits with the chain. Which bound do you get?
3. A program saves its state $`s_i`$ in a file. Later, an attacker finds the file. Which output bits are in danger: the ones up to number *i*, or the later ones?

<details><summary>Answers</summary>

1. *D*′ is a fixed program for all *n*, and nobody tells it where the largest difference is. It could try to measure it, but this is more work, and it is not necessary: the average is good enough.
2. At most $`2^{30} \times 2^{-80} = 2^{-50}`$. (The programs against which this holds have a little less time, because *D*′ also calculates the chain.)
3. All bits after *i* can be calculated. The bits up to *i* stay safe: by the theorem with the last state in the output, they look random even for somebody who knows $`s_i`$. (This holds for a new uniform seed at the start, and if nothing else was stolen.)

</details>

## 37.6 The circle closes

From a one-way permutation, we got generators of each polynomial length. Do we really need so much? The next theorem says that we cannot do it with less than a one-way function.

<div class="thm" id="thm-37-9" data-status="proved" data-uses="37.1 37.2 37.6">

**Theorem 37.9.** Each pseudorandom generator is a one-way function.

</div>
<div class="proof">

*Idea.* Whoever can invert *G* has a test: try to invert the word. For a uniform word, this fails at least half as often, because at most half of the words have a seed.

1. Let *G* go from *n* to *ℓ*(*n*) > *n* bits. Let *A* be an attacker who tries to invert *G*, with the probability of success *α*(*n*). We build a test *D*. It gets a word *w* and *n* signs 1, runs *A* on them, and says 1 if *A* writes some *x*′ with *n* bits and *G*(*x*′) = *w*. Otherwise, it says 0.
2. For *w* = *G*(*x*) with a uniform *x*, *D* says 1 with the probability *α*(*n*).
3. For a fixed word *w*, let *d*(*w*) be the probability over the coins that *D* says 1, and let *t*(*w*) be the number of seeds with *G*(*x*) = *w*. So *α*(*n*) is the sum of all *t*(*w*) × *d*(*w*), divided by $`2^n`$.
4. If *t*(*w*) = 0, *D* never says 1, so *d*(*w*) = 0. So for each *w*, *d*(*w*) ≤ *t*(*w*) × *d*(*w*).
5. For a uniform *w*, *D* says 1 with a probability of the sum of all *d*(*w*), divided by $`2^{\ell(n)}`$. By steps 3 and 4, this is at most *α*(*n*) × $`2^n/2^{\ell(n)}`$ ≤ *α*(*n*)/2.
6. So the advantage of *D* is at least *α*(*n*)/2. It is negligible. So *α*(*n*) is negligible, too.

</div>

The most famous theorem of this chapter closes the circle. It removes the word "permutation".

<div class="thm" id="thm-37-10" data-status="cited" data-uses="37.2 37.6">

**Theorem 37.10 (Håstad, Impagliazzo, Levin, and Luby).** If there is a one-way function, then there is a pseudorandom generator. (First results in 1989 and 1990; the full paper is from 1999 [10])

</div>

So the two questions "is there a function that is hard to undo?" and "can a program stretch randomness?" are the same question. The proof is long. The problem is that *f*(*x*) need not look uniform at all, and one has to squeeze the hidden randomness out of many copies. The first construction needs a seed that is so much longer than *n* that it is only of theoretical interest.

There is a third face. Yao showed that one kind of test is enough: *predict the next bit*. A generator is pseudorandom if and only if no attacker who sees the first bits of the output, up to a random position, guesses the next bit better than a coin, except for a negligible difference. (Question 9 of the quiz shows the main step.) So "unpredictable" and "looks random" mean the same. For the generators of Section 37.1, we attacked exactly at this point.

### Check yourself

1. Let *G* go from *n* to 2*n* bits. Give a shorter argument for step 5 that does not count seeds.
2. Combine the theorems: if some pseudorandom generator exists, is P ≠ NP?

<details><summary>Answers</summary>

1. *D* can only say 1 if *w* has a seed. There are at most $`2^n`$ such words among $`2^{2n}`$. So for a uniform *w*, *D* says 1 with a probability of at most $`2^{-n}`$. The advantage is at least *α*(*n*) − $`2^{-n}`$.
2. Yes. By Theorem 37.9, it is a one-way function, and by Theorem 37.3, P ≠ NP. So a proof that pseudorandom generators exist would also be a proof of P ≠ NP.

</details>

## From idea to use

**The idea.** In 1976, Whitfield Diffie and Martin Hellman wrote about one-way functions as the basis of a new cryptography [11]. In 1982, Blum and Micali gave a generator with a proof: if the *discrete logarithm* is hard, no fast program predicts the next bit [8]. Yao formulated the general theory [9]. In 1986, Lenore Blum, Manuel Blum, and Michael Shub described a very simple generator: square again and again modulo a product of two primes, and write the last bit [12].

**What runs in your computer.** Most programs get their random bits for secrets from the operating system. In Linux, it collects unpredictable events, such as the exact times of interrupts, and condenses them into a key with 256 bits. Then it makes as many output bits as one likes, with a function named *ChaCha*. In December 2026, the comment in its source code describes a step like this: it makes one block of 64 bytes from the key, immediately *overwrites the key with half of the block*, and gives the other half away [13]. For a long request, more blocks follow. This is Figure 37.7, with up to 256 bits per step instead of one. The reason is answer 3 of Section 37.5: somebody who steals the state later cannot calculate the earlier outputs. (Against the other direction, no chain helps: whoever knows the state knows the future. So the system mixes new unpredictable events into the key again and again. The dangerous moments are those without such events: the first seconds after the start, and two copies of the same virtual machine.)

**What is not used.** ChaCha is not built from a one-way permutation and a hidden bit, and nobody has proved that it is pseudorandom. Since 2008, many people have attacked it in public, and no practical attack on the full version is known. Theorem 37.8 is still useful here: *if* one step is good, the chain is good. This is the usual role of theory in practical cryptography. The smallest parts are trusted because of experience, and the way they are put together is proved. Generators such as Blum-Blum-Shub have a proof from a clean assumption, but one multiplication of large numbers for each bit is too slow. We know of no system that uses the construction of Theorem 37.10.

**Where practice fails.** The usual mistakes are a bad seed, as in the story of Debian, and the wrong tool. In JavaScript, `Math.random()` in the browser Chrome has used a relative of our Generator 2 since 2015: a linear state with 128 bits. In the source code of December 2026, the output is the sum of the two halves *as whole numbers*. The carries make it nonlinear, so our simple attack fails. But nobody designed it against attackers, and its authors say clearly that it is not for secrets [14]. For passwords and keys, use `getrandom` in C on Linux, `secrets` in Python, and `crypto.getRandomValues` in a browser.

**News from theory.** In 2020, Yanyi Liu and Rafael Pass found an unexpected connection [15]. Ask for the length of the shortest program that prints a given word within a limited time. One-way functions exist *if and only if* this one problem is hard in a certain average sense. So the existence of one-way functions is the same question as the hardness of one natural problem.

## Summary

- Statistical tests are not enough. Linear generators can be predicted from a few outputs, and a poor seed can be tried out.
- An attacker is a program with coins and polynomial time. A chance is negligible if it is below each 1/polynomial for large *n*.
- A one-way function is easy to calculate and hard to undo *for random inputs*. If one exists, P ≠ NP. The other direction is open.
- For each one-way function of a simple form, the sum *x* · *r* of a random selection of the bits is a hidden bit. Whoever guesses it a little better than a coin can invert the function.
- A pseudorandom generator gives more bits than it gets, and no fast test sees the difference. A one-way permutation with a hidden bit gives one more bit, and a chain gives any polynomial number.
- Hybrids: replace one part after the other. The advantage is divided by the number of steps.
- One-way functions exist if and only if pseudorandom generators exist.

The chapter follows the usual path of the field, and you find it with more details in the books of Goldreich [16] and of Katz and Lindell [17], and in Chapter 9 of Arora and Barak [18]. It leaves out the proof of Theorem 37.10, the step from weak to strong one-way functions (question 10), and generators that fool only *circuits of a fixed size*, which are used to remove coins from programs. Chapter 40 is about them.

## Lab 37: Break three generators, then find a hidden word

**Goal.** Predict three weak generators, write the method of Goldreich and Levin, and build the chain and the attacker of the hybrid argument. All targets are small programs in the test. **Time:** about 4 hours. You can stop after each part. **Files:** [lab-37.zip](https://leorium.com/toc/downloads/lab-37.zip). Unpack it, and open a terminal in its folder.

```bash
sh run.sh
```

**Part 1. Predictions (10 minutes).** Fill in `predict.h`.

**Part 2. Multiply and add (20 minutes).** Write `next_lcg`. You need the inverse of a number modulo the prime. *Hint:* $`a^{p-2}`$, by Theorem 27.13.

**Part 3. Linear bits (60 minutes).** Write `next_linear`. You do not know the rule. Each bit after the first *L* gives one equation for the unknown rule. Solve them by elimination. The last test is the lowest bit of the generator with the three shifts from Section 37.1. Why does it follow such a rule with *L* = 64? By Section 37.1, each output bit is $`u_i`$ · *x* for a fixed vector $`u_i`$ with 64 bits, where *x* is the state at the start. Among 65 such vectors, one is a sum of earlier ones (Theorem 27.10(c)). Then the same holds after each further step.

**Part 4. A poor seed (10 minutes).** Write `find_seed`.

**Part 5. The hidden word (90 minutes).** Write `find_secret`. The simplest way: for each position and each of the $`2^k`$ lists, count the votes. This is fast enough for *k* = 10 or 11. In one of the tests, the errors of *guess* follow a pattern, so that the method of the warm-up fails, although *guess* is right for two thirds of all words.

**Part 6. The chain (30 minutes).** Write `stretch` and `hybrid`.

After the tests, this command prints the table of Section 37.3 with your own `find_secret`:

```bash
build/play
```

**Questions to answer afterward.** (a) In Part 3, there may be several rules that fit all bits. Why do they all predict the same future? (b) In Part 5, why does the warm-up method survive the test with 61%, but not the one with 66.7%? (c) Your `find_seed` needs a moment. What should the program with the time as its seed do instead?

<details><summary>Solution and answers (open after trying)</summary>

```c
static bits power(bits a, bits e) { bits r = 1; for (; e; e >>= 1, a = a * a % LCG_P) if (e & 1) r = r * a % LCG_P; return r; }
bits next_lcg(const bits out[4]) {
    const bits p = LCG_P, d0 = (out[1] + p - out[0]) % p, d1 = (out[2] + p - out[1]) % p;
    const bits a = d1 * power(d0, p - 2) % p;                  /* c disappears in the differences: d1 = a * d0 */
    const bits c = (out[1] + p - a * out[0] % p) % p;
    return (a * out[3] + c) % p;
}
```

```c
void next_linear(const unsigned char *s, int n, int L, unsigned char *next, int more) {
    bits row[64], right = 0, c = 0; int at[64], rank = 0;      /* finished equations: row . c = bit of right, with the first unknown at[] */
    for (int i = L; i < n && rank < L; i++) {
        bits a = 0; int b = s[i];
        for (int j = 0; j < L; j++) a |= (bits)s[i - 1 - j] << j;
        for (int k = 0; k < rank; k++) if (a >> at[k] & 1) { a ^= row[k]; b ^= (int)(right >> k & 1); }
        if (!a) continue;
        const int first = __builtin_ctzll(a);
        for (int k = 0; k < rank; k++) if (row[k] >> first & 1) { row[k] ^= a; right ^= (bits)b << k; }
        row[rank] = a; at[rank] = first; right |= (bits)b << rank; rank++;
    }
    for (int k = 0; k < rank; k++) if (right >> k & 1) c |= 1ULL << at[k];         /* all free unknowns are 0 */
    bits last = 0;
    for (int j = 0; j < L; j++) last |= (bits)s[n - 1 - j] << j;
    for (int i = 0; i < more; i++) {
        next[i] = (unsigned char)dot(last, c);
        last = last << 1 | next[i];
        if (L < 64) last &= (1ULL << L) - 1;
    }
}
```

```c
bits find_secret(int n, int (*guess)(bits r), int (*is_secret)(bits z)) {
    enum { K = 12, SIZE = 1 << K };
    static int vote[32][SIZE];
    bits sum[SIZE] = { 0 };                                    /* sum[J]: the sum of the random words in the set J */
    for (int j = 0; j < K; j++) {
        const bits r = coins(n);
        for (int J = 0; J < 1 << j; J++) sum[J | 1 << j] = sum[J] ^ r;
    }
    for (int i = 0; i < n; i++) {
        int *v = vote[i]; v[0] = 0;
        for (int J = 1; J < SIZE; J++) v[J] = guess(sum[J] ^ 1ULL << i) ? -1 : 1;
        /* The votes for bit i, for all 2^K possible values of the K secret bits x . r_j together: the fast transform of Chapter 35. */
        for (int half = 1; half < SIZE; half *= 2)
            for (int J = 0; J < SIZE; J++) if (!(J & half)) {
                const int a = v[J], b = v[J + half];
                v[J] = a + b; v[J + half] = a - b;
            }
    }
    for (int e = 0; e < SIZE; e++) {                           /* e: the K bits, if we guess them so */
        bits z = 0;
        for (int i = 0; i < n; i++) if (vote[i][e] < 0) z |= 1ULL << i;
        if (is_secret(z)) return z;
    }
    return 0;
}
```

```c
bits stretch(Step *one_step, bits seed, unsigned char *out, int n) {
    for (int i = 0; i < n; i++) {
        int b;
        seed = one_step(seed, &b);
        out[i] = (unsigned char)b;
    }
    return seed;
}
int hybrid(Step *one_step, int (*d)(const unsigned char *word, int n), int n, int i, bits z, int b) {
    unsigned char word[64];
    for (int j = 0; j < i - 1; j++) word[j] = (unsigned char)coins(1);
    word[i - 1] = (unsigned char)b;
    stretch(one_step, z, word + i, n - i);
    return d(word, n);
}
```

The predictions are 1024, 0 (the third word is the sum of the first two), 50, and 0.

(a) Let *c* and *c*′ be two rules that fit the first 2*L* bits or more. Let the vector $`v_i`$ consist of the *L* bits that begin at bit *i*. (So neighbors overlap.) The rule *c* moves $`v_i`$ to $`v_{i+1}`$ by a linear function. Among the vectors $`v_0, \dots, v_L`$, there are *L* + 1 vectors with *L* bits, so some $`v_j`$ with *j* ≤ *L* is a sum of earlier ones (Theorem 27.10(c)). The equations say that both rules agree on $`v_0, \dots, v_{L-1}`$, so also on all sums of them. By the linear move, each later vector is also a sum of vectors among $`v_0, \dots, v_{j-1}`$. So both rules agree forever. (b) In the test with 61%, the mistakes are like independent coins. Then two answers are both right or both wrong with a probability of 0.61² + 0.39² ≈ 0.524, and the majority of many pairs is right. With 66.7%, the mistakes have a pattern: there are 12 secret positions, and *guess* is wrong if the number of ones at these positions can be divided by 3. Let *i* be one of them. The numbers of ones for *r* and *r* + $`e_i`$ differ by 1. So in two of three cases, exactly one of them can be divided by 3. Then exactly one of the two answers is wrong, and the vote is wrong. So the majority finds the opposite of $`x_i`$, no matter how many *r* you try. (c) Ask the operating system for 128 or 256 random bits.

</details>

## Quiz 37

Allow 2 hours, on paper. Questions 1, 2, 5, 6, 9, and 10 are standard exercises in this field. You find similar ones in [16] and [17].

1. *f* and *h* are one-way functions that keep the length. Is *f*(*h*(*x*)) always one-way? Prove it or describe a counterexample.
2. Let *f* be a one-way permutation. Show that *f*(*f*(*x*)) is a one-way permutation.
3. True, false, or unknown? (a) If P = NP, a fast program finds, for each output of a generator, a seed that gives this output. (b) If P ≠ NP, multiplication of two primes is one-way. (c) If factoring can be done in polynomial time, there are no one-way functions. (d) For a pseudorandom generator, the output passes each statistical test in the same way as real coins.
4. *x* and *x*′ are different words with *n* ≥ 2 bits. Describe a function *guess* that agrees with *x* · *r* for exactly 75% of all *r*, and with *x*′ · *r* also for exactly 75%. What does this mean for programs that want to find *x* from *guess* alone?
5. *G* is a pseudorandom generator. *F*(*x*) is *G*(*x*) with the first bit flipped. Show that *F* is one, too.
6. *G* is a pseudorandom generator from *n* to 2*n* bits. Is *F*(*x*₁*x*₂) = *G*(*x*₁) *G*(*x*₂) one, where *x*₁ and *x*₂ are the two halves of the seed? Use hybrids. How large is the loss?
7. *Find the mistake.* "Theorem 37.8 needs a million steps. If one step has the advantage *ε*, the first step makes the seed of the second step wrong by *ε*, the second one doubles this, and so on. So the advantage is $`2^{1000000}ε`$."
8. A company says: "Our generator passes all 188 tests of a well-known collection, so it is safe for keys." Write an answer with two reasons and one better question.
9. Show the main step of Yao's theorem, for one fixed length: if *D* has the advantage *δ* against a generator with *m* output bits, then there are a position *i* and a program that sees the first *i* − 1 bits and guesses bit *i* with a probability of at least 1/2 + *δ*/*m*.
10. A function *w* is easy to calculate, but every attacker fails with a probability of at least 1%, for all large *n*. Let *W* apply *w* to *t* independent inputs. Why is it *not* a proof to say "the attacker succeeds with a probability of at most $`0.99^t`$"?
11. You must choose a generator for (a) a simulation of traffic with $`10^{12}`$ random numbers, (b) session keys of a web server, (c) a computer game in which players could win money. Say for each one what matters and what you would take.
12. How many candidates can there be? Let *guess* be a table of bits and *η* > 0. Show that at most 1/(4*η*²) linear functions *x* · *r* agree with *guess* for at least 1/2 + *η* of all *r*. (*Hint:* the sum of the squares of the scores in the proof of Theorem 35.3 is 1. If you have not read it: use the pairwise independence of the values *x* · *r* for different *x*.)

<details><summary>Answers</summary>

1. Not always. Let *k* be a one-way function that keeps the length. Define for an input of two halves *h*(*x*₁*x*₂) = (0...0, *k*(*x*₂)). It is one-way, because whoever inverts *h* inverts *k*. Let *f*(*y*₁*y*₂) = (0...0, 0...0) if *y*₁ = 0...0, and otherwise (1...1, *k*(*y*₂)). *f* is one-way, because the special case is rare. But *f*(*h*(*x*)) is always the zero word, and any input inverts it.
2. It is a permutation and easy to calculate. If *A* finds *x* from *f*(*f*(*x*)), then invert *f* like this: given *y* = *f*(*x*), calculate *f*(*y*) and run *A* on it. *A* finds *x* with *f*(*f*(*x*)) = *f*(*y*). Because *f* is one to one, *f*(*x*) = *y*, and the found word is the right one. The input of *A* has the correct distribution.
3. (a) True, by the proof of Theorem 37.3. (It need not be the seed that was used: there can be several.) (b) Unknown. No such proof is known: P ≠ NP does not even give any one-way function. (c) Unknown. Other candidates have nothing to do with factoring. (d) False. It is true only for tests that need polynomial time, up to a negligible difference, and for large *n*. The slow test "is there a seed?" sees the difference. (For a fixed length, the definition says nothing.)
4. Let *guess*(*r*) = *x* · *r* if both are equal, *x* · *r* = *x*′ · *r*. This is so for half of all *r* (the vector *x* + *x*′ is not 0). For the other half, let *guess* agree with *x* for half of these *r*, and with *x*′ for the rest. (This half has an even number of words, because *n* ≥ 2.) Then each of the two agrees for 50% + 25%. Nothing in *guess* says which one is the secret. So a program can only give a list, or it needs a check such as *f*(*z*) = *y*.
5. Let *D* be a test for *F*. The test *D*′ flips the first bit and then runs *D*. For *G*(*x*), it does what *D* does for *F*(*x*). For a uniform *u*, the flipped word is uniform again. So the advantages are equal, and that of *D*′ is negligible.
6. Yes. Hybrids: $`H_0`$ = *G*(*x*₁)*G*(*x*₂), $`H_1`$ = *u*₁*G*(*x*₂), $`H_2`$ = *u*₁*u*₂. A test that sees a difference between $`H_0`$ and $`H_1`$ gives an attacker for *G*: put the given word in front, and make the second half with an own seed. For $`H_1`$ and $`H_2`$, make the first half with coins. A random choice of the two cases gives half of the advantage. So the loss is a factor of 2.
7. Errors do not double. Replace the output of the first step by real coins. All following steps and the test together are one larger test. So its probability to say 1 changes by at most *ε* (for tests with a little more time). Then replace the second step, and so on. Each replacement costs at most *ε*, and the costs are added: 1,000,000 × *ε*.
8. For example: "A fixed list of tests only finds what its authors thought of. The Mersenne Twister also passes most such tests, and it can be predicted completely after 624 outputs. And the tests say nothing about your seed. Better question: which standard construction do you use, and where do the first 256 random bits come from?"
9. Let $`H_i`$ be the word whose first *i* bits come from the generator and whose other bits are coins. $`H_m`$ is the output and $`H_0`$ is uniform. We may assume that $`h_m - h_0`$ = *δ* (otherwise take the opposite of *D*). Then for some *i*, $`h_i - h_{i-1}`$ ≥ *δ*/*m*. The program sees the first *i* − 1 bits. It tosses a coin *c* for bit *i* and coins for the rest, and runs *D*. If *D* says 1, it writes *c*, otherwise 1 − *c*. By the calculation in the proof of Theorem 37.7, it is right with probability 1/2 + ($`h_i - h_{i-1}`$). (For all lengths together, one program must work for each *n*. It chooses *i* at random, as in Theorem 37.8, and tosses a coin if *i* > *m*. And there are two such programs, with opposite answers. One of them is right for infinitely many *n*, as in Theorem 37.7.)
10. The attacker does not have to treat the *t* parts independently. It sees all *t* values together, and could choose a strategy in which the successes are connected. A statement of this kind is true if *t* is a suitable polynomial, but it needs a real proof: from an attacker for *W*, one must build an attacker for *w* (Yao; see [16, Chapter 2]).
11. (a) Speed, a long period, good statistical properties, and that one can repeat a run with the same seed. A linear generator such as the Mersenne Twister is fine. (b) Nobody may predict them, not even after seeing other keys. Take the generator of the operating system. (c) Players are attackers here, who see outputs. So take a cryptographic generator with a secret seed, although it "is only a game".
12. For a function *x*, let the score be the part of all *r* that agree minus the part that disagrees. For 1/2 + *η*, the score is 2*η*. The squares of all scores have the sum 1. So at most 1/(2*η*)² = 1/(4*η*²) functions have a score of at least 2*η*. For *η* = 1/4 (75%), there are at most 4. (Our program tried all tables with 4 input bits. The largest number was 3.)

If you missed question 8 or 11, reread Section 37.1; for 1, 2, 3, and 10, 37.2; for 4 and 12, 37.3; for 5 and 9, 37.4 and 37.6; and for 6 and 7, 37.5.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| one-way function | 單向函數 | negligible | 可忽略的 |
| attacker (adversary) | 攻擊者 | advantage | 優勢 |
| hidden bit (hard-core bit) | 核心位元 | pseudorandom generator | 偽隨機產生器 |
| seed | 種子 | hybrid argument | 混合論證 |
| linear congruential generator | 線性同餘產生器 | discrete logarithm | 離散對數 |

## References

1. Makoto Matsumoto and Takuji Nishimura, "Mersenne Twister: A 623-Dimensionally Equidistributed Uniform Pseudo-Random Number Generator", *ACM Transactions on Modeling and Computer Simulation* 8(1), 1998, pp. 3–30. [doi:10.1145/272991.272995](https://doi.org/10.1145/272991.272995).
2. Python Software Foundation, documentation of the module `random`. [docs.python.org](https://docs.python.org/3/library/random.html). Read in December 2026.
3. Russ Cox, "Lessons from the Debian/OpenSSL Fiasco", 2008. [research.swtch.com/openssl](https://research.swtch.com/openssl). The official notice is Debian Security Advisory 1571, May 2008.
4. "RSA numbers", *Wikipedia*. [en.wikipedia.org](https://en.wikipedia.org/wiki/RSA_numbers). Read in December 2026. We checked the two factors of RSA-896 with our own program. For RSA-250 (829 bits, February 2020), see the last page of: Fabrice Boudot, Pierrick Gaudry, Aurore Guillevic, Nadia Heninger, Emmanuel Thomé, and Paul Zimmermann, "Comparing the Difficulty of Factorization and Discrete Logarithm: A 240-Digit Experiment", *CRYPTO* 2020. [doi:10.1007/978-3-030-56880-1_3](https://doi.org/10.1007/978-3-030-56880-1_3).
5. Russell Impagliazzo, "A Personal View of Average-Case Complexity", *Structure in Complexity Theory* 1995, pp. 134–147. [doi:10.1109/SCT.1995.514853](https://doi.org/10.1109/SCT.1995.514853).
6. Leonid A. Levin, "One-Way Functions and Pseudorandom Generators", *Combinatorica* 7(4), 1987, pp. 357–363. [doi:10.1007/BF02579323](https://doi.org/10.1007/BF02579323).
7. Oded Goldreich and Leonid A. Levin, "A Hard-Core Predicate for All One-Way Functions", *STOC* 1989, pp. 25–32. [doi:10.1145/73007.73010](https://doi.org/10.1145/73007.73010).
8. Manuel Blum and Silvio Micali, "How to Generate Cryptographically Strong Sequences of Pseudorandom Bits", *SIAM Journal on Computing* 13(4), 1984, pp. 850–864. (First presented in 1982.) [doi:10.1137/0213053](https://doi.org/10.1137/0213053).
9. Andrew C. Yao, "Theory and Applications of Trapdoor Functions", *FOCS* 1982, pp. 80–91. [doi:10.1109/SFCS.1982.45](https://doi.org/10.1109/SFCS.1982.45).
10. Johan Håstad, Russell Impagliazzo, Leonid A. Levin, and Michael Luby, "A Pseudorandom Generator from Any One-Way Function", *SIAM Journal on Computing* 28(4), 1999, pp. 1364–1396. [doi:10.1137/S0097539793244708](https://doi.org/10.1137/S0097539793244708).
11. Whitfield Diffie and Martin E. Hellman, "New Directions in Cryptography", *IEEE Transactions on Information Theory* 22(6), 1976, pp. 644–654. [doi:10.1109/TIT.1976.1055638](https://doi.org/10.1109/TIT.1976.1055638).
12. Lenore Blum, Manuel Blum, and Michael Shub, "A Simple Unpredictable Pseudo-Random Number Generator", *SIAM Journal on Computing* 15(2), 1986, pp. 364–383. [doi:10.1137/0215025](https://doi.org/10.1137/0215025).
13. Linux, source file `drivers/char/random.c`, function `crng_fast_key_erasure`. [github.com/torvalds/linux](https://github.com/torvalds/linux/blob/master/drivers/char/random.c). Read in December 2026.
14. Yang Guo, "There's Math.random(), and then there's Math.random()", V8 blog, December 2015. [v8.dev/blog/math-random](https://v8.dev/blog/math-random). For the program of today: function `XorShift128` in the source file `src/base/utils/random-number-generator.h`, [github.com/v8/v8](https://github.com/v8/v8/blob/main/src/base/utils/random-number-generator.h). Read in December 2026.
15. Yanyi Liu and Rafael Pass, "On One-way Functions and Kolmogorov Complexity", *FOCS* 2020, pp. 1243–1254. [doi:10.1109/FOCS46700.2020.00118](https://doi.org/10.1109/FOCS46700.2020.00118).
16. Oded Goldreich, *Foundations of Cryptography, Volume 1: Basic Tools*, Cambridge University Press, 2001, Chapters 2 and 3.
17. Jonathan Katz and Yehuda Lindell, *Introduction to Modern Cryptography*, 3rd edition, CRC Press, 2020.
18. Sanjeev Arora and Boaz Barak, *Computational Complexity: A Modern Approach*, Cambridge University Press, 2009, Chapter 9.
