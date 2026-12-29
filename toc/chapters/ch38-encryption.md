# Chapter 38. Encryption and commitments

Ada sends a message to Ben over an open line. Eve hears everything. She may even have chosen some of the earlier messages herself. After all this, she must not learn *anything* about the new message, not even whether it says "yes" or "no".

For centuries, people invented secret writings, and other people broke them. The usual argument for a new method was: "I cannot see how to break it." In the 1980s, this changed. One says exactly what an attacker may do and what counts as a success. Then one *proves*: whoever succeeds can also do something that we believe to be impossible. This chapter does this three times: for encryption, for tags that protect against changes, and for a closed envelope made of bits.

By the end of the chapter you should be able to:

- explain what a perfect secret costs, and why the price is too high;
- play the game that defines secure encryption, and win it against bad schemes;
- build a function that looks random to every fast program, and prove it;
- commit yourself to a bit without showing it;
- say which parts of an encrypted web connection are proved, and which are assumed.

You need Chapters 27 and 37.

## 38.1 What a perfect secret costs

Assume that the method is known to everybody. Only a short word, the **key**, is secret. This is a good rule: a key is easy to change, and a method is not. (It is known as *Kerckhoffs's principle*, from an article of 1883.)

<div class="thm" id="thm-38-1" data-status="definition" data-uses="">

**Definition 38.1 (scheme, perfect secret).** An **encryption scheme** has a finite set of keys, a set of messages, and two programs. *Enc*(*k*, *m*) may toss coins and gives a word *c*, the **encryption**. *Dec*(*k*, *c*) gives a message. For each key *k*, each message *m*, and all coins, *Dec*(*k*, *Enc*(*k*, *m*)) = *m*.

The scheme is a **perfect secret** if for all messages *m*₀ and *m*₁ and for each word *c*, *Enc*(*k*, *m*₀) = *c* and *Enc*(*k*, *m*₁) = *c* have the same probability. The probability is over a uniform key *k* and the coins of *Enc*.

</div>

So the distribution of what Eve sees does not depend on the message at all. No computer helps her, however fast it is. Is this possible? Yes, and it is easy. Let the messages and the keys be all words with *n* bits, and let *Enc*(*k*, *m*) = *k* + *m*, where each position is added modulo 2. This is the **one-time pad**. For each message *m* and each *c*, there is exactly one key with *k* + *m* = *c*, namely *k* = *c* + *m*. So the probability is always $`2^{-n}`$.

But the pad has a price. It is in its name: *one time*.

<figure>
<img src="../figures/fig38-1.svg" width="680" alt="Two pictures, encrypted with the same random pad, look random. The sum of the two encrypted pictures shows both words.">
<figcaption><b>Figure 38.1</b> Two pictures of 27 × 17 points were added to the same random pad. Each result alone looks like noise, and it is a perfect secret. But whoever has both adds them. The pad appears twice and disappears, and the sum of the two messages is left.</figcaption>
</figure>

Can a cleverer method use a short key for many long messages, and still be perfect? Claude Shannon proved in 1949 that it cannot [1].

<div class="thm" id="thm-38-2" data-status="proved" data-uses="38.1">

**Theorem 38.2 (Shannon).** In each scheme that is a perfect secret, there are at least as many keys as messages.

</div>
<div class="proof">

1. Choose any message $`m_0`$ and any word *c* that is a possible encryption of $`m_0`$ for some key and some coins. So *Enc*(*k*, $`m_0`$) = *c* has a positive probability.
2. The scheme is a perfect secret. So for *each* message *m*, *Enc*(*k*, *m*) = *c* has the same positive probability. So there is a key $`k_m`$ that can turn *m* into *c*.
3. For this key, *Dec*($`k_m`$, *c*) = *m*. So the function that maps a key *k* to *Dec*(*k*, *c*) reaches every message. A function from the keys that reaches every message needs at least as many keys as messages.

</div>

A key for a film of 4 gigabytes would have 4 gigabytes, and you would need a new one for the next film. You also need a safe way to transport the key. If you have that, you could send the film itself.

The proof shows where to look for a way out. With a short key, Eve *could* decrypt *c* with every possible key and see which messages are possible. For 128 bits, this takes far too long. So, as in Chapter 37, we give up "impossible" and demand "impossible for a fast program".

### Check yourself

1. A key has 3 bits, and a message has 4 bits. Eve sees *c*. How many messages can she exclude, at least?
2. In a company, each of the 26 letters is replaced by another letter, always in the same way. There are 26! ≈ 4 × $`10^{26}`$ keys. Is this a perfect secret for messages with one letter? For messages with two letters?
3. Ada used a pad twice by mistake. Eve knows that the first message was "HELLO". What does she learn about the second one?

<details><summary>Answers</summary>

1. Each key gives at most one message for *c*. So at most 8 messages are possible, and at least 8 of the 16 are excluded.
2. For one letter: yes, each letter becomes each other letter with probability 1/26. (If a letter may also stay the same.) For two letters: no. "AA" always becomes two equal letters, and "AB" never does.
3. Everything, at these places: $`c_1 + c_2 + m_1 = m_2`$.

</details>

## 38.2 A game against the attacker

What should we demand from a scheme with a short key? "Eve cannot find the key" is too weak: perhaps she can read the message without the key. "Eve cannot read the message" is also too weak: perhaps she learns half of it. And perhaps she knows, or has even chosen, other messages with the same key. In reality, this happens often. A web page can make your browser send requests of its choice.

In 1982, Shafi Goldwasser and Silvio Micali had the idea that made the field a science [2]: *let the attacker choose two messages, encrypt one of them, and ask which one it was*.

<figure>
<img src="../figures/fig38-2.svg" width="680" alt="The game: the attacker asks for encryptions, then sends two messages, gets one of them encrypted, asks again, and guesses which one it was.">
<figcaption><b>Figure 38.2</b> The game. A coin wins with probability 1/2. A scheme is secure if nobody who is fast does noticeably better.</figcaption>
</figure>

A program **with questions** may, as a single step, write a question and get the answer of another machine. The attacker does not see how the answer is made.

<div class="thm" id="thm-38-3" data-status="definition" data-uses="37.1">

**Definition 38.3 (secure encryption).** Let the keys be all words with *n* bits, and let *Enc* and *Dec* need polynomial time. The **game** for an attacker *A* and a number *n* goes like this:

1. A key *k* is chosen uniformly from the words with *n* bits. *A* gets *n* signs 1.
2. *A* may ask for *Enc*(*k*, *m*) for messages *m* of its choice, with new coins for each question.
3. *A* writes two messages $`m_0`$ and $`m_1`$ of the same length. A coin *b* is tossed, and *A* gets *Enc*(*k*, $`m_b`$).
4. *A* may ask more questions as in step 2, and then writes 0 or 1. *A* **wins** if this is *b*.

The scheme is **secure** if for each attacker *A* with questions, there is a negligible *ε* such that *A* wins with a probability of at most 1/2 + *ε*(*n*).

</div>

(The usual name is **IND-CPA**: *indistinguishability under chosen-plaintext attack*.) Why must the two messages have the same length? No scheme with polynomial time can hide the length of all messages. A film cannot look like a "yes".

**Do not repeat yourself.** The definition has a consequence that surprises many programmers. *A scheme without coins and without a memory is never secure.* The attacker writes $`m_0 \ne m_1`$, gets *c*, and then simply asks for *Enc*(*k*, $`m_0`$). If the answer is *c*, the coin was 0. It does not need any mathematics. This is not a trick of the definition. If each block of a file is encrypted without coins, equal blocks become equal, and one can see the structure of the file. In your lab, you win this game and two others.

### Check yourself

1. Is the one-time pad secure in the sense of Definition 38.3 if the same pad is used for each message?
2. A scheme writes the last bit of each message openly, and hides everything else perfectly. Show how to win.
3. *Find the mistake.* "An attacker who only tosses a coin wins half of all games. So half of all secrets are found."

<details><summary>Answers</summary>

1. No. There are no coins, so the attack above works. (Even simpler: ask for the message 0...0. The answer is the pad.)
2. Choose $`m_0`$ = 0 and $`m_1`$ = 1 (or two longer messages with different last bits), and read the bit. Always right.
3. The attacker knows the two messages in advance. The game only asks which one it was. To say this by tossing a coin gives no information. A real message has many possible values, not two.

</details>

## 38.3 A function made of coins

The pad needs new random bits for each message. Imagine that Ada and Ben share an enormous secret table: for each *n*-bit number *r*, it contains *n* random bits *R*(*r*). Then Ada chooses a number *r* that was not used before, and sends *r* and *R*(*r*) + *m*. Each message has its own pad.

The table has $`n2^n`$ bits. So we need a function *F* with a short key that *looks like* such a table.

<div class="thm" id="thm-38-4" data-status="definition" data-uses="37.1">

**Definition 38.4 (pseudorandom function).** Let *F* be a function that a program without coins calculates in polynomial time. For a key *k* and an input *x* with *n* bits each, let *F*(*k*, *x*) have *n* bits. *F* is a **pseudorandom function** if for each attacker *A* with questions, the absolute value of the difference between the following two probabilities is negligible:

- *A* says 1 if each question *x* with *n* bits is answered with *F*(*k*, *x*), for a uniform key *k*;
- *A* says 1 if each question *x* with *n* bits is answered with *R*(*x*), where *R* is chosen uniformly from *all* functions from *n* bits to *n* bits.

In both cases, *A* also gets *n* signs 1.

</div>

How can one answer with a random *R*, when the table is so large? By making it *while* one is asked. For each new question, toss *n* coins, and remember the answer. If the question comes again, repeat the answer. This gives exactly the same probabilities, because the values of a uniform *R* at different places are independent and uniform.

Note the difference to a generator. A generator gives a polynomial number of bits, and the test sees all of them. A pseudorandom function gives $`n2^n`$ bits, and the attacker may look at any place, in any order.

In 1984, Oded Goldreich, Shafi Goldwasser, and Silvio Micali showed how to get such a function from a generator [3]. Let *G* be a pseudorandom generator from *n* to 2*n* bits. Write *G*(*s*) = $`G_0(s)G_1(s)`$ with two halves of *n* bits. Now build a tree. The key is at the root. Each block has two children: $`G_0`$ of it and $`G_1`$ of it. An input *x* is a way from the root to a leaf.

```math
F(k, x_1x_2\dots x_n) = G_{x_n}(\dots G_{x_2}(G_{x_1}(k))\dots)
```

<figure>
<img src="../figures/fig38-3.svg" width="680" alt="The tree for three bits. The key is at the root. The way to the value at 101 goes right, left, right.">
<figcaption><b>Figure 38.3</b> The tree for <i>n</i> = 3 (only its shape: here, the blocks have any size). To find the value at 101, use <i>G</i> three times: take the right half, the left half, the right half. For 128 bits, the tree has 2¹²⁸ leaves, but one value needs only 128 steps. The three light blocks will be useful later.</figcaption>
</figure>

<div class="thm" id="thm-38-5" data-status="proved" data-uses="37.6 37.8 38.4">

**Theorem 38.5 (Goldreich, Goldwasser, and Micali).** If *G* is a pseudorandom generator from *n* to 2*n* bits, then the function *F* of the tree is a pseudorandom function.

</div>
<div class="proof">

*Idea.* The tree is much too large to replace all its blocks. But an attacker visits only a polynomial number of them. So we replace blocks by coins level by level, and inside of a level one by one, in the order in which the attacker visits them.

1. Let *A* be an attacker with questions. Let *q*(*n*) ≥ 1 be a polynomial such that *A* asks at most *q*(*n*) questions, for all coins and all answers. Write *q* for *q*(*n*).
2. *The box.* For 1 ≤ *i* ≤ *n* and 0 ≤ *j* ≤ *q*, the box $`B_{i,j}`$ answers questions like this. For the question *x*, let *p* be the word of the first *i* − 1 bits of *x*. The box keeps a list of the words *p* that it has seen. If *p* is new, the box makes a pair of blocks for it. For the first *j* new words *p*, the pair consists of 2*n* coins. For all later ones, the pair is *G*(*s*), where *s* consists of *n* new coins. Then the box takes the left block of the pair for *p* if $`x_i`$ = 0, and the right one if $`x_i`$ = 1. From this block, it goes down with *G* as in the tree, for the bits $`x_{i+1}, \dots, x_n`$. The last block is the answer.
3. *One end.* In $`B_{1,0}`$, there is only one word *p*, the empty word. Its pair is *G*(*s*) for a uniform *s*. So $`B_{1,0}`$ answers with *F*(*s*, *x*).
4. *The other end.* In $`B_{n,q}`$, all pairs consist of coins, because there are never more than *q* new words. The answer is the block for the whole word *x*, and different words *x* have their own coins. So $`B_{n,q}`$ answers like a random function *R*.
5. *Between two levels.* In $`B_{i,q}`$, each word of *i* bits has its own uniform block, from which the box goes down with *G*. (It is chosen as a half of a pair, but the two halves of 2*n* coins are independent.) In $`B_{i+1,0}`$, it is the same: each word *p* with *i* bits has its own uniform *s*. So both boxes answer with the same probabilities.
6. *An attacker for G.* *D* gets a word *w* with 2*n* bits. Let *M* be the smallest power of 2 with *M* ≥ *nq*. *D* chooses a number from 1, ..., *M* uniformly, with log *M* coins. The first *nq* numbers stand for the pairs (*i*, *j*) with 1 ≤ *i* ≤ *n* and 1 ≤ *j* ≤ *q*. For all others, *D* says 0 at once. For a pair, it runs *A* and answers like $`B_{i,j}`$, with one exception: the pair of the *j*-th new word *p* is *w*. At the end, *D* says what *A* says.
7. If *w* = *G*(*s*) for a uniform *s*, these are the answers of $`B_{i,j-1}`$. If *w* is uniform, they are the answers of $`B_{i,j}`$. (If *A* asks for fewer than *j* new words, *w* is not used, and the two boxes do the same.)
8. Let $`h_{i,j}`$ be the probability that *A* says 1 with the box $`B_{i,j}`$. As in the proof of Theorem 37.8, all terms in the middle disappear, because $`h_{i,q} = h_{i+1,0}`$ by step 5:

    $$\text{P}(D(G(s)) = 1) - \text{P}(D(u) = 1) = \frac{1}{M}\sum_{i=1}^{n}\sum_{j=1}^{q}(h_{i,j-1} - h_{i,j}) = \frac{h_{1,0} - h_{n,q}}{M} .$$

9. *D* needs only polynomial time, because the lists have at most *q* entries. So the absolute value of the left side is negligible. Then |$`h_{1,0} - h_{n,q}`$| is negligible, too, because *M* < 2*nq* is at most a polynomial.

</div>

<figure>
<img src="../figures/fig38-4.svg" width="680" alt="Four mixed worlds for a tree with three levels. In world i, all blocks on level i are fresh coins, and the levels below are made by G.">
<figcaption><b>Figure 38.4</b> The levels of the proof for <i>n</i> = 3. The first tree is the function <i>F</i>. In the last tree, every leaf has its own coins. Two neighbors are connected by at most <i>q</i> small steps, one for each pair of colored neighbors that the attacker reaches.</figcaption>
</figure>

With the results of Chapter 37: if there is a one-way function, there is a pseudorandom generator (Theorem 37.10), with any polynomial length (Theorem 37.8), and so a pseudorandom function.

### Check yourself

1. How many times does the calculation of one value use *G* for *n* = 128? Give a simple upper bound for the number of blocks that an attacker with 1,000,000 questions visits. An attacker has the advantage 1/1000 against *F* with these questions. Which advantage does the proof give against *G*?
2. Why can one not simply say: "Replace all $`2^n`$ blocks of the last level by coins, one after the other"?
3. *G* writes the first half $`G_0(s)`$ = *s*. (Then *G* is not pseudorandom.) What is *F*(*k*, 00...0)?

<details><summary>Answers</summary>

1. 128 times. At most 128 × 1,000,000 blocks below the root, at most 1,000,000 on each level. *M* is $`2^{27}`$ = 134,217,728, the next power of 2 after 128,000,000. So the advantage against *G* is only about 7 × $`10^{-12}`$. This is the loss of the proof.
2. The loss would be a factor of $`2^n`$. A negligible function times $`2^n`$ need not be negligible. The proof counts only the blocks that are visited.
3. It is *k* itself. One question reveals the key.

</details>

## 38.4 Encryption with a proof

Now we can replace the enormous table.

<div class="thm" id="thm-38-6" data-status="proved" data-uses="27.2 38.3 38.4">

**Theorem 38.6.** Let *F* be a pseudorandom function. Messages and keys are words with *n* bits. Let *Enc*(*k*, *m*) = (*r*, *F*(*k*, *r*) + *m*), where *r* consists of *n* new coins, and let *Dec*(*k*, (*r*, *c*)) = *F*(*k*, *r*) + *c*. This scheme is secure.

</div>
<div class="proof">

*Idea.* First, replace *F* by a random function. Nobody notices this. Then each message has its own pad, except if a number *r* appears twice. This is very rare.

1. Decryption is correct: *F*(*k*, *r*) + *F*(*k*, *r*) + *m* = *m*.
2. Let *A* be an attacker for the game who asks at most *q*(*n*) questions. *A* wins with probability *w*(*n*). We compare three worlds. **World 1** is the real game.
3. **World 2** is the same game, but with a random function *R* instead of *F*(*k*, ·). Here, *A* wins with probability *w*′(*n*).
4. *From world 1 to world 2.* Let *B* be the following attacker for *F*. *B* plays the whole game with *A*: it chooses all numbers *r* and the coin *b* itself. Whenever a value of *F* is necessary, it asks its own question. At the end, it says 1 if *A* wins. With the answers of *F*, this is world 1, and with *R*, it is world 2. *F* is pseudorandom, so |*w*(*n*) − *w*′(*n*)| is negligible.
5. **World 3** is like world 2, but the pad for the message $`m_b`$ in step 3 of the game consists of *n* extra coins, which are used nowhere else. Then *A* gets a uniform word that is independent of *b* and of everything else. So *A* wins with probability exactly 1/2.
6. *From world 2 to world 3.* Let $`r^*`$ be the number that is used for $`m_b`$. If no other question of the game uses $`r^*`$, then the value *R*($`r^*`$) is used only once. It consists of *n* coins that are used nowhere else, as in world 3. So both worlds are the same as long as $`r^*`$ does not appear again.
7. In each question, the number *r* is equal to $`r^*`$ with probability $`2^{-n}`$, because *r* and $`r^*`$ are chosen independently. By the union bound, this happens in one of the questions with a probability of at most *q*(*n*) × $`2^{-n}`$. So *w*′(*n*) ≤ 1/2 + *q*(*n*) × $`2^{-n}`$.
8. Together, *w*(*n*) is at most 1/2 plus two negligible functions.

</div>

**Longer messages.** For a message of many blocks, use *F*(*k*, *r* + 1), *F*(*k*, *r* + 2), and so on as pads, with one random *r* for the whole message. (Here, *r* is read as a number, and the sum is modulo $`2^n`$.) This is the **counter mode**. The proof is nearly the same: now the blocks of numbers must not overlap (question 6 of the quiz). (And one message must have at most $`2^n`$ blocks.)

**How long is n in reality?** Step 7 depends on the size of *r*, not only on the key. In practice, an input of *F* has 128 bits: usually 96 bits for *r*, and 32 bits that count the blocks of the message. How many messages may use one key? The theorem speaks about *one* challenge, so *q* questions are dangerous with a chance of at most *q*/$`2^{96}`$. But a system wants to protect *all* its messages. So one looks at the chance that any two of them have the same *r*, and it is larger.

<figure>
<img src="../figures/fig38-5.svg" width="680" alt="The chance that two of q messages have the same random number r, for r with 16, 32, 64 and 96 bits.">
<figcaption><b>Figure 38.5</b> The chance that two of <i>q</i> messages have the same random <i>r</i>. It becomes large near the square root of the number of possible values. (This is the "birthday" effect.) For 32 bits, 77,000 messages are enough. For 96 bits, it is 39% after 2⁴⁸ messages. So one stops much earlier: after 2³² messages, the chance is only 2⁻³³.</figcaption>
</figure>

What happens if *r* appears twice? Then the same pad was used twice, and you have Figure 38.1 again. If you cannot have good coins, use a counter: *r* = 1, 2, 3, ... The proof needs only that no *input of F* repeats. So be careful with long messages: with the pads for *r* + 1, *r* + 2, ..., the messages number 1 and 2 would both use the pad for 3. With separate places for the number of the message and the number of the block, this cannot happen, as long as neither number is too large for its place. And you must remember the counter as long as you use the key, even after a crash.

### Hidden is not the same as protected

Ada's bank gets the encryption of "PAY 0100". Eve cannot read it. But she knows how such messages look and which amount to expect, and she can *change* it: she adds the word "0100" + "9100" to the right places of *c*. After decryption, there is "PAY 9100". She has changed a message that she cannot read.

So we need a second thing: a **tag**, a short word that only somebody with the key can make.

<div class="thm" id="thm-38-7" data-status="definition" data-uses="37.1">

**Definition 38.7 (secure tag).** Let *T*(*k*, *m*) be a function that a program calculates in polynomial time, for keys *k* with *n* bits. An attacker *A* with questions gets *n* signs 1, and may ask for *T*(*k*, *m*) for messages *m* of its choice, with a uniform secret key *k*. Then it writes a pair (*m*, *t*). *A* **wins** if *t* = *T*(*k*, *m*) and *A* has not asked for this *m*. *T* is a **secure tag** if each attacker wins only with a negligible probability.

</div>

(The usual name is **message authentication code**, or MAC.)

<div class="thm" id="thm-38-8" data-status="proved" data-uses="38.4 38.7">

**Theorem 38.8.** Each pseudorandom function *F* is a secure tag for messages with *n* bits: *T*(*k*, *m*) = *F*(*k*, *m*).

</div>
<div class="proof">

1. Let *A* be an attacker who wins with probability *w*(*n*). Let *B* be the following attacker for *F*: it runs *A* and passes its questions on. When *A* writes (*m*, *t*), *B* checks that *m* has *n* bits and that *A* did not ask for it. Then it asks for the value at *m* itself, and says 1 if it is *t*. In all other cases, it says 0.
2. With the answers of *F*, *B* says 1 with probability *w*(*n*).
3. With a random function *R*, the value at the new place *m* is uniform and independent of all answers that *A* has seen. So it is equal to *t* with a probability of at most $`2^{-n}`$.
4. The difference is negligible, so *w*(*n*) is at most $`2^{-n}`$ plus a negligible function.

</div>

If Ada encrypts, and then sends a tag *of the encryption*, made with a second, independent key, then Eve can neither read nor change a message. (The encryption has 2*n* bits. A tree with 2*n* levels gives a function for this length, by the same proof as Theorem 38.5. If messages have *different* lengths, the length must be put in front, or one needs another method.) Even an attacker who may ask for *decryptions* of other words learns nothing. (Mihir Bellare and Chanathip Namprempre, 2000 [4].) The order is important: tag what is really sent, and check the tag before you do anything else. Eve can still delete a message, or send an old one *again*. Then the bank pays twice. So real systems put a counter under the tag, too.

### Check yourself

1. In step 6 of Theorem 38.6, why is it no problem if two *other* questions use the same *r*?
2. Somebody uses *Enc*(*k*, *m*) = *F*(*k*, *m*). Is this secure in the sense of Definition 38.3? Can Ben decrypt?
3. For a message of two blocks, somebody uses the tag *F*(*k*, $`m_1`$) + *F*(*k*, $`m_2`$). Make a false message with a correct tag.

<details><summary>Answers</summary>

1. Then *A* learns the sum of two messages that it has chosen itself. This says nothing about *R*($`r^*`$).
2. No, it has no coins. And Ben cannot decrypt, because a pseudorandom function need not be one to one. (Block ciphers such as AES are permutations. They can be inverted with the key. But without coins, they are not secure in this sense either.)
3. Ask for the tag of (*a*, *b*) with *a* ≠ *b*. The message (*b*, *a*) has the same tag. Without any question: the message (*a*, *a*) has the tag 0.

</details>

## 38.5 An envelope made of bits

Ada and Ben are on the phone and want to toss a coin. Ada tosses, and Ben must say "heads" or "tails". But Ben does not see the coin, and Ada can lie. If they had an envelope: Ada writes her result on paper and gives Ben the closed envelope. Then Ben guesses, and Ada opens it. She cannot change the paper, and he cannot read it before.

This is a **commitment**. We need it in a digital form. The two promises have two different enemies.

<div class="thm" id="thm-38-9" data-status="definition" data-uses="37.1">

**Definition 38.9 (commitment to one bit).** A **sender** has a bit *b*, and both sides know *n*. In the first phase, the receiver sends a word *a* to the sender, and the sender answers with a word *c*. To open it, the sender sends *b* and its coins *s*, and the receiver checks with a program without coins whether (*b*, *s*) fits to *a* and *c*. If both follow the rules, the check says yes. We demand:

- **Hiding:** no receiver who is an attacker can tell *b* before the opening, whatever *a* it sends. That is, for each such receiver, the probabilities that it says 1 in the case *b* = 0 and in the case *b* = 1 have a negligible difference.
- **Binding:** no sender, even with unlimited time, can make a *c* that opens as 0 *and* as 1, except with a negligible probability over the coins of the receiver.

</div>

Here is a construction that needs only a pseudorandom generator. It is by Moni Naor, from 1989 [5]. Let *G* go from *n* to 3*n* bits.

- The receiver sends *a*: 3*n* coins.
- To commit to *b*, the sender chooses a seed *s* with *n* coins and sends *c* = *G*(*s*) if *b* = 0, and *c* = *G*(*s*) + *a* if *b* = 1.
- To open, the sender shows *b* and *s*. The receiver calculates *c* again.

<div class="thm" id="thm-38-10" data-status="proved" data-uses="27.2 37.6 38.9">

**Theorem 38.10 (Naor).** If *G* is a pseudorandom generator from *n* to 3*n* bits, this is a commitment that is hiding and binding.

</div>
<div class="proof">

1. *Binding.* Suppose that some *c* opens as 0 with the seed $`s_0`$ and as 1 with the seed $`s_1`$. Then *G*($`s_0`$) = *c* = *G*($`s_1`$) + *a*, so *a* = *G*($`s_0`$) + *G*($`s_1`$).
2. There are at most $`2^n \times 2^n = 2^{2n}`$ sums of this form, and *a* is chosen uniformly from $`2^{3n}`$ words. So with a probability of at least $`1 - 2^{-n}`$, *a* is not such a sum, and then no *c* opens in both ways. We did not use that the sender is slow.
3. *Hiding.* Let *D* be a receiver that chooses *a*, gets *c*, and says 0 or 1. Let *u* be a uniform word with 3*n* bits, chosen independently of *a*.
4. *Case b = 0.* The test "choose *a* like *D*, and give the word *w* to *D* as *c*" is an attacker for *G*. So *D* says 1 for *c* = *G*(*s*) and for *c* = *u* with nearly the same probability. The difference is a negligible *ε*(*n*).
5. *Case b = 1.* The test "choose *a* like *D*, and give *w* + *a* to *D* as *c*" is an attacker for *G*, too. So *D* says 1 for *c* = *G*(*s*) + *a* and for *c* = *u* + *a* with nearly the same probability. The difference is a negligible *ε*′(*n*).
6. For each fixed *a*, the word *u* + *a* is uniform, like *u*. So the probabilities for *c* = *u* in step 4 and *c* = *u* + *a* in step 5 are equal. Together, the cases *b* = 0 and *b* = 1 differ by at most *ε*(*n*) + *ε*′(*n*).

</div>

<figure>
<img src="../figures/fig38-6.svg" width="680" alt="Sixty-four words of 6 bits. Four of them open as 0, four as 1. For a good first message the two groups do not meet; for a bad one they do.">
<figcaption><b>Figure 38.6</b> A toy: seeds with 2 bits, words with 6 bits. Each field is one of the 64 words. A field with 0 is a value of <i>G</i>, and a field with 1 is a value plus <i>a</i>. Left: a good <i>a</i>. The two groups do not meet. Right: a bad <i>a</i>, a sum of two values of <i>G</i>. At most 16 of the 64 words are bad.</figcaption>
</figure>

**Tossing a coin by phone.** Ada commits to a random bit *b*. Ben says a random bit *b*′. Ada opens. The result is *b* + *b*′. If Ada is honest, Ben knows nothing about *b* when he chooses *b*′. If Ben is honest, Ada cannot change *b* after she has heard *b*′. So each honest player can be sure that the result is fair, up to a negligible error. (One thing remains: Ada sees the result first, and could refuse to open. Then Ben must count this as a loss for her.) Manuel Blum described this problem in 1981 [6]. With commitments, one can even commit to a whole proof and open only a few places of it.

### Check yourself

1. Why does the sender not simply send *c* = *H*(*b*) for a public function *H* that is one-way?
2. Can a commitment be hiding *and* binding against enemies with unlimited time?
3. What goes wrong if *G* goes only from *n* to 2*n* bits?

<details><summary>Answers</summary>

1. There are only two possible messages. The receiver calculates *H*(0) and *H*(1) and compares. A commitment needs coins, like an encryption.
2. No. If *c* is binding for all senders, it opens only as one bit. A receiver with unlimited time tries all seeds and finds which one. If it is perfectly hiding, both openings exist, and a sender with unlimited time finds them.
3. There are about $`2^{2n}/2`$ different pairs of seeds, and $`2^{2n}`$ words. So perhaps nearly half of all *a* are bad, and this is not negligible.

</details>

## 38.6 A key over an open line

One problem is left. How do Ada and Ben get the same key? Until 1976, the answer was: they must meet, or trust a messenger. Whitfield Diffie and Martin Hellman found another way [7]. Choose a large prime *p* and a number *g*, both public.

<figure>
<img src="../figures/fig38-7.svg" width="680" alt="Two people agree on a key over an open line. p = 101, g = 2, a = 17, b = 33: they send 75 and 35, and both calculate 73.">
<figcaption><b>Figure 38.7</b> The method of Diffie and Hellman with toy numbers. Ada keeps 17 and sends 75. Ben keeps 33 and sends 35. Both calculate the same number 73, because (<i>g<sup>a</sup></i>)<i><sup>b</sup></i> = (<i>g<sup>b</sup></i>)<i><sup>a</sup></i>. Eve knows 101, 2, 75, and 35.</figcaption>
</figure>

Calculating $`g^a`$ needs about log *a* squarings, as in the prime test of Chapter 28. To go back, from $`g^a`$ to *a*, is the **discrete logarithm**. In the lab, you do it for a prime with 31 bits in a moment. For primes with 2,048 bits that are chosen well, nobody knows how to do it on an ordinary computer.

What is *proved* here? Very little. If discrete logarithms are easy, the method is broken. The other direction is not known: perhaps there is a way from $`g^a`$ and $`g^b`$ to $`g^{ab}`$ without *a* or *b*. So one *assumes* directly what one needs: no attacker can tell $`g^{ab}`$ from a random power of *g*. For this, *g* must be chosen well: the number of its powers should be a large prime. In our toy, it is 100, and Eve notices something. If *a* or *b* is even, $`2^{ab}`$ is an even power of 2, and she can test this. So the key is an even power in 75% of all cases, and a random power only in 50%. With a good *g*, nobody knows such a test. But this assumption is stronger than "a one-way function exists". (And even then, the *bits* of $`g^{ab}`$ are not uniform. In practice, one puts the number into another function, which makes the keys for all later steps.)

Can we do it with less, only with a one-way function? Russell Impagliazzo and Steven Rudich showed in 1989 that the usual kind of proof cannot work: a method that uses the one-way function only as a black box is not enough [8]. This is the border between the worlds *Minicrypt* and *Cryptomania* in Figure 37.4.

From the same idea, one gets **public-key encryption**. Ben publishes $`B = g^b`$. To send a message *m*, Ada chooses *a* and sends $`g^a`$ and $`B^a \times m`$. Ben divides by $`(g^a)^b`$. Everybody can encrypt, and only Ben can decrypt. (Taher ElGamal, 1985. The best-known older method, RSA, was found in 1977 and uses factoring.)

**Who are you?** Diffie and Hellman's method does not say *with whom* you share the key. Eve can sit in the middle, agree on one key with Ada and on another one with Ben, and pass everything on. So the messages must be signed, and somebody must confirm who owns which signature. On the web, certificates do this. Why does one make a *new* key for each connection, if there is a signature anyway? Imagine that somebody steals the server's signature key next year. With it, one can imitate the server from then on. But the old numbers *a* and *b* were deleted, so the messages of today stay secret. This is called **forward secrecy**.

### Equations with small errors

Quantum computers change the picture. A large one could calculate discrete logarithms and factor numbers in polynomial time. Chapter 42 explains how. No machine today is nearly large enough. But Eve can store today's messages and wait. So one needs other hard problems, and the most successful one is a variation of something very easy.

Solving linear equations is easy (Theorem 27.10). Now add a small random error to each right side:

```math
73s_1 + 2s_2 + 71s_3 + 5s_4 \approx 41 \pmod{97}
```

You get many such lines with random numbers on the left. The error of each line is −1, 0, or 1. Find the secret $`s_1, \dots, s_4`$. For four unknowns, you can try all $`97^4`$ possibilities. But elimination fails: it adds multiples of lines, and so the errors are multiplied, too. After a few steps, they cover everything. This problem is **learning with errors**, LWE. It is from Oded Regev in 2005 [9].

One can encrypt with it. Ben's public key is a list of such lines, and his secret is *s*. To send a bit, Ada adds a random selection of the lines. If the bit is 1, she also adds 48, about half of 97, to the right side. Ben puts his *s* into the left side and subtracts. What is left is the sum of a few small errors, near 0, or near 48.

<figure>
<img src="../figures/fig38-8.svg" width="680" alt="The circle of the numbers modulo 97. Encryptions of 0 land near 0, encryptions of 1 near 48.">
<figcaption><b>Figure 38.8</b> Real numbers from our program: a public key with 14 lines, 4 unknowns, modulo 97. The numbers modulo 97 form a circle. The sum of at most 14 errors is at most 14, so Ben is always right. Eve sees the sums and the 14 lines, but not the errors. (These sizes are a toy: Eve could try all 2¹⁴ selections of lines. A real key has far too many, and several hundred unknowns.)</figcaption>
</figure>

Regev proved a remarkable theorem about this problem: whoever solves *random* cases of LWE can use this to solve certain problems about *lattices* in the *worst case* (with a quantum computer). A one-way function from worst-case hardness is exactly what Chapter 37 was missing. But the worst-case problem here is not NP-complete, as far as we know, so this does not give one-way functions from P ≠ NP.

### Check yourself

1. In Figure 38.7, Eve knows 75 = $`2^a`$ mod 101. How many values of *a* must she try at most? What does this say about the size of *p*?
2. In the LWE encryption, why must Ada choose a *random* selection of the lines, and not always all of them?
3. How large may the errors be in Figure 38.8, for 14 lines, so that Ben is always right?

<details><summary>Answers</summary>

1. At most 100, because $`2^{100} \equiv 1`$ (Theorem 27.13). For *p* with *n* bits, trying needs $`2^n`$ steps, and the best simple method $`2^{n/2}`$ (you write it in the lab). So *n* must be large. There are also better methods for such primes, so 2,048 bits or more are usual.
2. With all lines, there would be only two possible encryptions, one for each bit. Everybody could calculate them from the public key.
3. The sum must stay nearer to 0 than to 48 modulo 97, so its size should be below 24. With 14 lines, each error can have a size of at most 1, because 14 × 2 = 28 is too much.

</details>

## From idea to use

**From the idea to the standard.** Shannon's paper is from 1949, the method of Diffie and Hellman from 1976, the definition of Goldwasser and Micali from 1982, and the tree from 1984. The protocol that protects the web is **TLS 1.3**, first published in 2018. Its newest text is RFC 9846 from July 2026 [10]. All ideas of this chapter are in it. First, both sides agree on a key like in Figure 38.7, usually on an *elliptic curve*, where shorter numbers are enough. A signature shows who the server is. Then the messages are encrypted in the counter mode, together with a tag.

**The number that must not repeat.** TLS 1.3 does not choose the number *r* at random. Each message has a counter, and *r* is this counter plus a secret word that belongs to the key. So no *r* can appear twice. The older version left this to the programmers. In 2016, Hanno Böck and others scanned the Internet and found 184 servers that repeated the number [11]. With the tag that is usual there, one repetition is enough to make false messages. Figure 38.1 is not a story from the past.

**What is trusted, not proved.** Real systems do not use the tree of Theorem 38.5 for encryption: 128 uses of *G* for each block would be much too slow. They use **AES**, a standard since 2001, or ChaCha20 (Chapter 37). Nobody has proved that AES is a pseudorandom function, not even from factoring. The proof of Theorem 38.6 is used with AES in the place of *F*. (This is not literally the same. AES has a fixed block of 128 bits, so "for all large *n*" has no meaning, and one works with real numbers instead. And AES never gives the same value for two different blocks, which a random function sometimes does. One could notice this after about $`2^{64}`$ blocks.) So the security of your bank account has the form "if AES is good, then everything is good".

**Where the tree is used.** The tree has a second talent. Look at the light blocks in Figure 38.3. With these three blocks, one can calculate *all* values except the one at 101. So one can give away a "key with a hole". Or one can make a hole in one's own key: use the value at 101 once, keep the three light blocks, and *delete* the rest. An attacker who steals the computer tomorrow cannot find the value that was used today. The standard **MLS** for encrypted group chats (RFC 9420, 2023 [12]) contains such a "secret tree". Each member of the group is a leaf, the children of a block are calculated with the labels "left" and "right", and a schedule says which blocks must be deleted. (From each leaf, two chains go on, as in Figure 37.7.) The research name is *punctured* or *constrained* pseudorandom function [13].

**The move to lattices.** In August 2024, the American standards institute NIST published **ML-KEM**, a method to agree on a key [14]. It is based on LWE with an additional structure: the numbers are replaced by polynomials with 256 coefficients, which makes keys small and calculations fast. By its own report, the company Cloudflare saw it in 73% of the HTTPS connections of human visitors in 2026, up from about 60% at the beginning of the year [15]. These connections use it *together* with the older method. Eve must break both.

**A warning from November 2026.** On November 30, 2026, the company Anthropic announced four results that were found by an AI model. The company says that a computer has checked the proofs [16]. One of the papers claims a *quantum* algorithm for some lattice problems with this additional structure. Its time would grow only like $`n^{\text{constant} \times \log n}`$, much more slowly than expected, when the polynomials with *n* coefficients become longer. (ML-KEM always has *n* = 256. It becomes stronger with *more* polynomials.) What does this mean for ML-KEM? A new group of 21 cryptographers wrote on the same day that the attack is "galactic": for the standard sizes, even $`2^{1000}`$ steps would be far too few, so it is much worse than the attacks known before [17]. For ordinary computers and for LWE without the structure, the papers report no better attack. We know of no review by a journal yet. (The statement also mentions separate new attacks for ordinary computers, slightly faster than before. They use the claims of October 2026 about the exponential time hypothesis; see Chapter 20.) Their advice: continue the move to the new methods, choose the highest security level that is possible, combine methods with different foundations, and build systems in which one part can be replaced quickly. This is a good example of the difference between a *claim about growth* and a *practical attack*.

## Summary

- A perfect secret needs at least as many keys as messages. The one-time pad reaches this bound. A pad that is used twice shows the sum of the messages.
- A scheme is secure if no fast attacker can say which of two messages of its own choice was encrypted, even after seeing many other encryptions. Without coins or a memory, this is impossible.
- A pseudorandom function looks like a table of coins. The tree of Goldreich, Goldwasser, and Micali makes one from a pseudorandom generator. The proof replaces only the blocks that the attacker visits.
- (*r*, *F*(*k*, *r*) + *m*) is a secure encryption, as long as no input of *F* repeats. Encryption does not protect against changes. A tag does.
- A commitment hides a bit and binds the sender. Naor's method needs only a generator.
- To agree on a key over an open line, one needs stronger assumptions: discrete logarithms, factoring, or equations with small errors.

This is only a first view. The chapter leaves out signatures, hash functions, the exact definition of public-key encryption, elliptic curves, and the attacks with *decryption* questions. The book of Katz and Lindell [18] treats all of them, on the same basis of definitions and proofs. Arora and Barak treat a part of it in their Chapter 9.

## Lab 38: Attack, build, and open

**Goal.** Attack a pad that was used twice and three bad schemes. Then build the tree, an encryption, a commitment, and a shared key. **Time:** about 4 hours. You can stop after each part. **Files:** [lab-38.zip](https://leorium.com/toc/downloads/lab-38.zip). Unpack it, and open a terminal in its folder.

```bash
sh run.sh
```

**Part 1. Predictions (10 minutes).** Fill in `predict.h`.

**Part 2. One pad, two texts (20 minutes).** Write `other_text` and `change`. You never see the pad.

**Part 3. The tree (50 minutes).** Write `tree`, and then a key with a hole: `make_hole` and `tree_with_hole`. *Hint:* where does the way to *y* leave the way to *x*?

**Part 4. Encryption (20 minutes).** Write `seal` and `unseal` in the counter mode.

**Part 5. Win the game (50 minutes).** Write an attacker for each of the three bad schemes. Look for something that should be random and is not.

**Part 6. The envelope (30 minutes).** Write `commit` and `opens`. Then be a cheater in `two_ways`: if the *sender* may choose the first message, nothing is binding.

**Part 7. A shared key (50 minutes).** Write `power` and then `find_exponent`. Trying all two billion exponents is too slow. *Hint:* write *e* = 65536 × *i* + *j*. Then $`h \times (7^{-65536})^i = 7^j`$. (By Theorem 27.13, $`7^{-65536}`$ is the same as $`7^{P-1-65536}`$.) Make a table for all *j*, and go through all *i*.

**Questions to answer afterward.** (a) In Part 5(b), what is the chance that your attacker has not seen the pad of the challenge after 2,000 questions? (b) A messenger uses a new leaf of the tree for each message. Which blocks must it keep after the first message? (c) Your `find_exponent` needs at most about 2 × 65,536 steps for a prime with 31 bits. How many steps would it need for a prime with 256 bits?

<details><summary>Solution and answers (open after trying)</summary>

```c
void other_text(const unsigned char *c1, const unsigned char *c2, const char *text1, char *text2, int n) {
    for (int i = 0; i < n; i++) text2[i] = (char)(c1[i] ^ c2[i] ^ text1[i]);      /* the pad disappears */
}
void change(unsigned char *c, int at, const char *was, const char *now) {
    for (int i = 0; was[i]; i++) c[at + i] ^= (unsigned char)(was[i] ^ now[i]);
}
```

```c
static int bit(bits x, int i) { return (int)(x >> i & 1); }
bits tree(bits key, bits x, int n) {
    for (int i = n - 1; i >= 0; i--) {
        const Two t = G(key);
        key = bit(x, i) ? t.right : t.left;
    }
    return key;
}
void make_hole(bits key, bits x, int n, bits *side) {
    for (int i = n - 1; i >= 0; i--) {
        const Two t = G(key);
        key = bit(x, i) ? t.right : t.left;
        *side++ = bit(x, i) ? t.left : t.right;
    }
}
bits tree_with_hole(const bits *side, bits x, int n, bits y) {
    int i = n - 1;
    while (bit(x, i) == bit(y, i)) i--;                    /* the way to y leaves the way to x here */
    return i ? tree(side[n - 1 - i], y, i) : side[n - 1];
}
```

```c
void seal(Function *F, const bits *m, int n, bits *c) {
    c[0] = coins(64);
    for (int i = 1; i <= n; i++) c[i] = m[i - 1] ^ F(c[0] + (bits)i);
}
void unseal(Function *F, const bits *c, int n, bits *m) {
    for (int i = 1; i <= n; i++) m[i - 1] = c[i] ^ F(c[0] + (bits)i);
}
```

```c
int win_a(Ask *ask, Challenge *challenge) {                /* the same message gives the same result */
    const bits m0[2] = { 0, 0 }, m1[2] = { 1, 1 };
    bits c[3], d[3];
    ask(m0, c); challenge(m0, m1, d);
    return c[1] != d[1];
}
int win_b(Ask *ask, Challenge *challenge) {                /* collect the pads of all r */
    const bits m0[2] = { 0, 0 }, m1[2] = { 1, 1 };
    bits pad[256] = { 0 }, c[3]; int known[256] = { 0 };
    for (int i = 0; i < 2000; i++) { ask(m0, c); pad[c[0]] = c[1]; known[c[0]] = 1; }
    challenge(m0, m1, c);
    return known[c[0]] && c[1] != pad[c[0]];
}
int win_c(Ask *ask, Challenge *challenge) {                /* the pad disappears in c[1] ^ c[2] */
    const bits m0[2] = { 0, 0 }, m1[2] = { 0, 1 };
    bits c[3];
    (void)ask; challenge(m0, m1, c);
    return c[1] != c[2];
}
```

```c
bits commit(const bits first[3], int b, bits c[3]) {
    const bits s = coins(64);
    G3(s, c);
    for (int i = 0; i < 3; i++) if (b) c[i] ^= first[i];
    return s;
}
int opens(const bits first[3], const bits c[3], int b, bits s) {
    bits g[3]; int same = b == 0 || b == 1;
    G3(s, g);
    for (int i = 0; i < 3; i++) same = same && c[i] == (g[i] ^ (b ? first[i] : 0));
    return same;
}
void two_ways(bits s0, bits s1, bits first[3], bits c[3]) {
    bits g[3];
    G3(s0, c); G3(s1, g);
    for (int i = 0; i < 3; i++) first[i] = c[i] ^ g[i];
}
```

```c
bits power(bits base, bits e) {
    bits r = 1;
    for (; e; e >>= 1, base = base * base % P) if (e & 1) r = r * base % P;
    return r;
}
static int compare(const void *a, const void *b) { const bits x = *(const bits *)a, y = *(const bits *)b; return (x > y) - (x < y); }
bits find_exponent(bits h) {                               /* e = i * M + j: then h * (7^-M)^i = 7^j */
    enum { M = 1 << 16 };
    static bits small[M];
    bits x = 1;
    for (bits j = 0; j < M; j++, x = x * 7 % P) small[j] = x << 16 | j;             /* 7^j, together with j */
    qsort(small, M, sizeof *small, compare);
    const bits back = power(power(7, M), P - 2);
    for (bits i = 0; i < M; i++, h = h * back % P) {
        int low = 0, high = M;
        while (low < high) { const int mid = (low + high) / 2; if (small[mid] >> 16 < h) low = mid + 1; else high = mid; }
        if (low < M && small[low] >> 16 == h) return i * M + (small[low] & 0xFFFF);
    }
    return 0;
}
```

The predictions are 8 (one message for each key), 64 (one step for each bit of the input), 1 (about 300), and 0.

(a) (255/256)²⁰⁰⁰ ≈ 0.0004. (b) The *n* side blocks on the way to the first leaf, as in `make_hole`, and nothing else. After the next messages, many of them can be deleted, too. (c) About 2 × $`2^{128}`$, which is impossible. (For primes, there are better methods, so one needs more bits. For elliptic curves of 256 bits, no essentially better method is known on ordinary computers.)

</details>

## Quiz 38

Allow 2 hours, on paper. Questions 1, 3, 4, 6, 7, and 9 are standard exercises in this field. You find similar ones in [18].

1. A pad of *n* bits is chosen, but the pad 0...0 is never used, "because it would show the message". Is this still a perfect secret? Is the change a good idea?
2. True, false, or unknown? (a) If P = NP, no scheme that can encrypt all messages with *n* bits is secure in the sense of Definition 38.3. (b) If one-way functions exist, there are secure schemes in the sense of Definition 38.3. (c) If a scheme is secure, an attacker cannot learn the length of a message. (d) If factoring is easy, AES is broken.
3. Let *F* be a pseudorandom function. Which of the following are pseudorandom functions, too? (a) *F*(*k*, *x*) + *x*; (b) the function that is 0...0 for *x* = 0...0 and otherwise *F*(*k*, *x*); (c) *F*(*k*, *x*) + *F*(*k*, *x*′), where *x*′ is *x* with every bit flipped.
4. Show: a pseudorandom function gives a pseudorandom generator, by *G*(*k*) = *F*(*k*, 0...00) *F*(*k*, 0...01).
5. *Find the mistake.* "In the proof of Theorem 38.6, world 3 uses new coins for the pad. But Ben does not know these coins, so he cannot decrypt. So the proof is about a wrong scheme."
6. A message has *l* blocks and is encrypted in the counter mode with a random *r* of *n* bits. An attacker asks *q* questions with *l* blocks each. Give a bound for the probability that a pad of the challenge is also used in a question. Calculate it for *n* = 128, *q* = $`2^{32}`$, *l* = $`2^{32}`$.
7. Eve sees the encryption (*r*, *c*) of a message with the scheme of Theorem 38.6. She may ask for the decryption of *one* other word. How does she find the message? What prevents this in practice?
8. A chat program encrypts "typing..." and "yes" with a secure scheme, without padding. What does somebody who watches the network learn? Is this a contradiction to Definition 38.3?
9. Ada commits to a bit with *c* = (*f*(*x*), *b* + *h*(*x*)), where *f* is a one-way permutation with the hidden bit *h* (Definition 37.4). Show that this is binding against each sender, and hiding against attackers.
10. Ada and Ben toss a coin by phone, but Ben says his bit *b*′ first, and then Ada commits to *b* and opens at once. Who can cheat?
11. In 2036, somebody builds a large quantum computer. For each of the following, say whether data that is *sent in 2026* is in danger: (a) a connection with the method of Figure 38.7 only; (b) a connection with ML-KEM *and* the older method; (c) a file encrypted with AES with a key of 256 bits that never traveled over a network.
12. You read: "New algorithm solves a problem behind the encryption standard X in time $`n^{\log n}`$." Which four questions do you ask before you change anything?

<details><summary>Answers</summary>

1. No. *c* = *m* never happens. So for a fixed *c*, the message *m* = *c* has the probability 0, and all others have 1/($`2^n`$ − 1). Eve learns one message that it is *not*. The change is a bad idea: with the full set of pads, the word that is sent can look like a meaningful message, but Eve cannot know whether it is the right one.
2. (a) True. Keys and coins are certificates for "this is an encryption of $`m_0`$". In detail: the attacker asks for the encryptions of 2*n* random messages with *n* bits each. With P = NP, it finds a key and coins that fit to all answers. Think of the true key as fixed. Call another key bad if it decrypts the encryption of a random message wrongly with a probability of at least 1/2. A fixed bad key fits to all 2*n* answers with a probability of at most $`2^{-2n}`$, and there are $`2^n`$ keys. So the key that was found is practically never bad. Now the attacker chooses $`m_0`$ and $`m_1`$ at random and decrypts the challenge with this key. If the result is exactly one of the two, it says which one, and otherwise it tosses a coin. A wrong decryption is the *other* message with a probability of only $`2^{-n}`$. So the attacker wins with a probability of about 3/4 or more. (b) True: Theorem 37.10 gives a generator. Its first *n* + 1 output bits are a generator, too, and Theorems 37.8, 38.5, and 38.6 do the rest. (c) False. The definition does not hide the length. (d) Unknown. No connection is known. AES does not use factoring.
3. (a) Yes. An attacker can add *x* to each answer itself, and a random function plus *x* is a random function. (b) No. The attacker asks for the value at 0...0. A random function gives 0...0 there only with probability $`2^{-n}`$. (c) No. The values at *x* and at *x*′ are always equal.
4. Let *D* be a test for *G*. The attacker *A* asks for the two values and gives them to *D*. With *F*, this is *D*(*G*(*k*)). With a random function, the two values are uniform and independent, because the places are different, so this is *D*(*u*). (For *n* = 1, the two places are 0 and 1.)
5. The worlds 2 and 3 are only used to calculate the probability that *A* wins. In the game, nobody decrypts. The scheme that is used is the one of world 1, and the proof shows that *A* cannot behave very differently there.
6. The challenge uses *l* neighboring numbers, and each question *l* neighboring numbers. Two such intervals overlap if the starting numbers differ by less than *l*. For a question with a random *r*, these are at most 2*l* − 1 of $`2^n`$ possibilities. So the bound is *q*(2*l* − 1)/$`2^n`$. For the given numbers: less than $`2^{32} \times 2^{33}/2^{128} = 2^{-63}`$.
7. She asks for the decryption of (*r*, *c* + 0...01). The answer is the message with its last bit flipped. A tag of the whole encryption prevents this: she cannot make a tag for the changed word, and Ben refuses it.
8. The lengths are different, so one sees which one was sent (or at least "short or long"). It is not a contradiction: the definition compares only messages of the same length. A remedy is to fill all messages up to a few fixed lengths.
9. Binding: *f* is one to one, so *f*(*x*) fixes *x*, and then *h*(*x*) and *b*. Only one bit can be opened, always. Hiding: a receiver who can tell *b* = 0 from *b* = 1 can tell (*f*(*x*), *h*(*x*)) from (*f*(*x*), 1 − *h*(*x*)). By the proof of Theorem 37.7, this gives a program that guesses *h*(*x*) from *f*(*x*).
10. Ada. She knows *b*′ before she chooses *b*, so she chooses the result.
11. (a) Yes. An attacker who has stored the connection calculates the discrete logarithm and then the key. (b) Only if ML-KEM is broken, too. (c) No such attack is known. The best known quantum attack on a good cipher is a search that needs about $`2^{128}`$ steps instead of $`2^{256}`$. (See Chapter 42.)
12. For example: Does it work on ordinary computers or only on quantum computers? Which version of the problem does it solve, and is it the one in X? What does the formula give for the real sizes, with all constants? Who has checked it, and how?

If you missed question 1, reread Section 38.1; for 2 and 8, 38.2; for 3 and 4, 38.3; for 5, 6, and 7, 38.4; for 9 and 10, 38.5; and for 11 and 12, 38.6 and "From idea to use".

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| encryption | 加密 | key | 金鑰 |
| one-time pad | 一次性密碼本 | pseudorandom function | 偽隨機函數 |
| counter mode | 計數器模式 | message authentication code (tag) | 訊息鑑別碼 |
| commitment | 承諾 | hiding, binding | 隱藏性、綁定性 |
| public-key encryption | 公開金鑰加密 | learning with errors | 容錯學習 |

## References

1. Claude E. Shannon, "Communication Theory of Secrecy Systems", *Bell System Technical Journal* 28(4), 1949, pp. 656–715. [doi:10.1002/j.1538-7305.1949.tb00928.x](https://doi.org/10.1002/j.1538-7305.1949.tb00928.x).
2. Shafi Goldwasser and Silvio Micali, "Probabilistic Encryption", *Journal of Computer and System Sciences* 28(2), 1984, pp. 270–299. (First presented in 1982.) [doi:10.1016/0022-0000(84)90070-9](https://doi.org/10.1016/0022-0000%2884%2990070-9).
3. Oded Goldreich, Shafi Goldwasser, and Silvio Micali, "How to Construct Random Functions", *Journal of the ACM* 33(4), 1986, pp. 792–807. (First presented in 1984.) [doi:10.1145/6490.6503](https://doi.org/10.1145/6490.6503).
4. Mihir Bellare and Chanathip Namprempre, "Authenticated Encryption: Relations among Notions and Analysis of the Generic Composition Paradigm", *ASIACRYPT* 2000. [doi:10.1007/3-540-44448-3_41](https://doi.org/10.1007/3-540-44448-3_41).
5. Moni Naor, "Bit Commitment Using Pseudorandomness", *Journal of Cryptology* 4(2), 1991, pp. 151–158. (First presented in 1989.) [doi:10.1007/BF00196774](https://doi.org/10.1007/BF00196774).
6. Manuel Blum, "Coin Flipping by Telephone: A Protocol for Solving Impossible Problems", *ACM SIGACT News* 15(1), 1983, pp. 23–27. (First presented in 1981.) [doi:10.1145/1008908.1008911](https://doi.org/10.1145/1008908.1008911).
7. Whitfield Diffie and Martin E. Hellman, "New Directions in Cryptography", *IEEE Transactions on Information Theory* 22(6), 1976, pp. 644–654. [doi:10.1109/TIT.1976.1055638](https://doi.org/10.1109/TIT.1976.1055638).
8. Russell Impagliazzo and Steven Rudich, "Limits on the Provable Consequences of One-Way Permutations", *STOC* 1989, pp. 44–61. [doi:10.1145/73007.73012](https://doi.org/10.1145/73007.73012).
9. Oded Regev, "On Lattices, Learning with Errors, Random Linear Codes, and Cryptography", *Journal of the ACM* 56(6), 2009, article 34. (First presented in 2005.) [doi:10.1145/1568318.1568324](https://doi.org/10.1145/1568318.1568324).
10. Eric Rescorla, "The Transport Layer Security (TLS) Protocol Version 1.3", RFC 9846, July 2026. [rfc-editor.org](https://www.rfc-editor.org/rfc/rfc9846). For the number *r*, see Section 5.3.
11. Hanno Böck, Aaron Zauner, Sean Devlin, Juraj Somorovsky, and Philipp Jovanovic, "Nonce-Disrespecting Adversaries: Practical Forgery Attacks on GCM in TLS", *USENIX Workshop on Offensive Technologies* 2016. [usenix.org](https://www.usenix.org/conference/woot16/workshop-program/presentation/bock).
12. Richard Barnes, Benjamin Beurdouche, Raphael Robert, Jon Millican, Emad Omara, and Katriel Cohn-Gordon, "The Messaging Layer Security (MLS) Protocol", RFC 9420, July 2023, Section 9. [doi:10.17487/RFC9420](https://doi.org/10.17487/RFC9420).
13. Dan Boneh and Brent Waters, "Constrained Pseudorandom Functions and Their Applications", *ASIACRYPT* 2013, pp. 280–300. [doi:10.1007/978-3-642-42045-0_15](https://doi.org/10.1007/978-3-642-42045-0_15).
14. National Institute of Standards and Technology, *Module-Lattice-Based Key-Encapsulation Mechanism Standard*, FIPS 203, August 2024. [doi:10.6028/NIST.FIPS.203](https://doi.org/10.6028/NIST.FIPS.203).
15. Cloudflare, "Radar 2026 Year in Review", December 2026. [blog.cloudflare.com](https://blog.cloudflare.com/radar-2026-year-in-review/).
16. Anthropic, "Four papers on lattices: a Lean 4 formalization", November 30, 2026. [github.com/anthropics/formal-math](https://github.com/anthropics/formal-math/tree/main/lattices). We read the summary, not the proofs.
17. Cryptography Incident Review Group, "Initial Assessment of Anthropic's Findings on Lattice Cryptography", November 30, 2026. [cirg.org](https://cirg.org/statements/1/).
18. Jonathan Katz and Yehuda Lindell, *Introduction to Modern Cryptography*, 3rd edition, CRC Press, 2020.
