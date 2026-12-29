# Chapter 23. Formal specification

Lou stands in the subway and books the blue room for Friday, 19:00 to 20:00. The bar on the phone stops. No page, no error. Lou waits, and presses the button again. Now the page comes:

```text
Sorry, taken. Free: 20:00 to 21:00

```

"Taken? Then I take 20:00." At the end of the month, Lou's group gets a bill for two hours.

Nobody else had booked the room. In the file of `slotd` stands Lou's own name. The first message *did* arrive, and `slotd` booked the room. Only the answer was lost in the tunnel. Then the second message came, and found the room taken, by Lou.

Every line of `slotd` does what it should. All tests are green, the fuzzer found nothing, and the analyzer is silent. The mistake is in the *design*: nobody had thought about what happens if a message arrives and its answer does not.

Tomas has an idea at once: "If the room is Lou's already, we simply say: booked." Is that right? He does not know. He would have to go through all orders in which messages can be lost, repeated, and late. In this chapter, a machine does that, *before* a line of code is written. We tell it precisely what can happen and what must always hold. This is a **formal specification**.

By the end you should be able to:

- describe a design as states and steps, without a word about code;
- write promises as formulas that a machine can check;
- read a counterexample, and repair the design;
- say how many states such a search visits, and why it can still be worth something for three groups and two wishes;
- judge when a specification pays, and what it does not prove.

You need contracts (Chapter 5), generated tests (Chapter 8), and `slotd` (Chapter 19). The lab needs Java and a file of about 2 MB.

## 23.1 Too many orders

### Why no test finds it

What can happen between one phone and the server? The message can get lost, or the answer. The phone can send again. An old message can wait somewhere in the network and arrive after newer ones. With two groups, all this happens at the same time.

Let us count a small part. Two groups each send three messages. In how many orders can the server receive them, if each group's messages stay in order? Choose which 3 of the 6 places belong to Lou: that is 20. If messages can also overtake each other, it is 6! = 720. If each can arrive once or twice, there are far more than a million. A test tries *one* order, the one that somebody has thought of.

<figure>
<img src="../figures/fig23-1.svg" width="680" alt="Lou's phone sends book. The server books the room for Lou. The answer booked is lost. The phone sends book again. The room is taken, by Lou. The answer is taken.">
<figcaption><b>Figure 23.1</b> What happened to Lou. Every arrow is normal. Only the picture as a whole is wrong, and no single part of the program sees the whole picture.</figcaption>
</figure>

### Leave out nearly everything

A search through all orders is impossible for the real `slotd`. It has HTTP, pages, files, and thousands of bookings. But Lou's problem has nothing to do with them. So we leave them out:

- one room and one evening, since other rooms do not get in the way;
- two groups;
- a message is only its meaning, such as "book, for Lou";
- a phone is only what it shows: "start", "waiting", "booked", "taken".

What remains is called a **model**. A model is wrong in most details, like the map of a subway: no streets, no distances. But the question "how do I get from A to B?" can be answered with it. The art is to leave out what does not matter, and *nothing* that does. If in our model no message could arrive twice or late, it would find nothing.

### Check yourself

1. Which of these belong in the model for Lou's problem? (a) the price of the room, (b) that a message can arrive twice, (c) the name of the group with its accents, (d) that the server can be switched off.
2. Three groups send two messages each, in order. How many orders are there at the server?

<details><summary>Answers</summary>

1. (b) for sure. (d) if we want to know what survives a power cut, so it is a decision. (a) and (c) not.
2. 6! / (2! · 2! · 2!) = 90.

</details>

## 23.2 States, steps, promises

### The language

The chapter consists of three ideas:

- A **state** is a value for each variable. For us: who has the room, which messages are under way, what each phone shows.
- A **step** goes from one state to the next one. The specification says which steps are possible. If several are, any of them can happen. We do not say which one, and that is the point.
- A **promise** (an **invariant**) is a sentence about one state that must hold in every state that can ever be reached.

We write them in **TLA+**, a language that Leslie Lamport made for this purpose in the 1990s [6]. It is mathematics with a few additional signs. These are the signs that we need most:

| TLA+ | meaning | like in C |
|---|---|---|
| `/\` and `\/` | and, or. Lists of them are written below each other | `&&`, `||` |
| `=` and `#` | equal, not equal. Nothing is ever assigned | `==`, `!=` |
| `Name == …` | from here on, `Name` stands for this formula | a function, or `#define` |
| `room'` | the value of `room` *after* this step | |
| `UNCHANGED room` | `room' = room` | |
| `{Lou, Sam}`, `\in`, `\cup` | a set, "is an element of", union | |
| `\A g \in Groups : …` | for all g in Groups | a loop with "and" |
| `\E g \in Groups : …` | there is a g in Groups | a loop with "or" |
| `[g \in Groups \|-> "start"]` | a table with an entry for each group | an array |
| `[phone EXCEPT ![g] = "waiting"]` | the same table, but with one new entry | |
| `[kind \|-> "book", who \|-> g]` | a record with two fields | a `struct` |
| `P => Q` | if P, then Q | `!P || Q` |
| `LET x == … IN …` | a name that is valid only in here | a local variable |
| `1..3` | the set {1, 2, 3} | |
| `<<net, phone>>` | several values in a row | |

### Lou's phone as a model

Here is the design of `slotd` as it is today. `Init` says how it begins. `Press`, `Serve`, and `Show` are steps. Each says two things: *when* it is possible (the lines without `'`), and *what* holds afterward (the lines with `'`).

```text
------------------------------- MODULE Phone1 -------------------------------
\* Booking from a phone, as slotd 1.3 does it. One room, one evening.
CONSTANTS Groups, Nobody
VARIABLES room,     \* who has the room: a group, or Nobody
          net,      \* all messages that were ever sent
          phone     \* what each group sees on its phone

Init == /\ room = Nobody
        /\ net = {}
        /\ phone = [g \in Groups |-> "start"]

Press(g) == /\ phone[g] = "start"
            /\ net' = net \cup {[kind |-> "book", who |-> g]}
            /\ phone' = [phone EXCEPT ![g] = "waiting"]
            /\ UNCHANGED room

Serve == \E m \in net :
            /\ m.kind = "book"
            /\ IF room = Nobody
               THEN /\ room' = m.who
                    /\ net' = net \cup {[kind |-> "booked", who |-> m.who]}
               ELSE /\ net' = net \cup {[kind |-> "taken", who |-> m.who]}
                    /\ UNCHANGED room
            /\ UNCHANGED phone

Show == \E m \in net :
           /\ m.kind \in {"booked", "taken"}
           /\ phone[m.who] = "waiting"
           /\ phone' = [phone EXCEPT ![m.who] = m.kind]
           /\ UNCHANGED <<room, net>>

Next == (\E g \in Groups : Press(g)) \/ Serve \/ Show

Spec == Init /\ [][Next]_<<room, net, phone>>

\* What we promise, in every state that can ever be reached.
Booked == \A g \in Groups : phone[g] = "booked" => room = g
Taken  == \A g \in Groups : phone[g] = "taken" => room # g
=============================================================================

```

`Next` collects all steps. The line with `Spec` is the same in nearly every specification: it begins with `Init`, and each step is one of `Next`, or nothing changes.

<figure>
<img src="../figures/fig23-2.svg" width="680" alt="Before: room Nobody, net empty, phone of Lou start, phone of Sam start. After Press(Lou): room Nobody, net has the message book for Lou, phone of Lou waiting, phone of Sam start.">
<figcaption><b>Figure 23.2</b> The step <code>Press(Lou)</code>. It is possible only if the dark line on the left is true. It says for every variable what holds afterward, also for the one that stays the same.</figcaption>
</figure>

Three things are worth a second look.

**The network is a set that only grows.** This looks strange, but it is a clever trick. A message that was sent once stays there forever. `Next` *may* let it arrive, at any time, and again and again, and it need not. So "lost" is a message that never arrives. "Repeated" is one that arrives twice. "Late" is one that arrives after others. All three are in one line.

**The second press is not there.** It would send the same message again. A set does not contain anything twice, so nothing would change. The old message can arrive a second time anyway.

**`Next` does not choose.** It says: one of the phones can press, *or* one of the messages can be served, *or* one can be shown. The real world will choose. We want to be right whatever it chooses.

### The promises

Then come the two sentences that matter. `Booked`: if a phone shows "booked", this group has the room. `Taken`: if a phone shows "taken", this group does *not* have it. In Section 5.2 we asked for contracts that say what holds and not how it is done. This is the same for a whole system. No word about messages, only about what Lou may believe.

<figure>
<img src="../figures/fig23-3.svg" width="680" alt="Seven states for Lou alone. Start; pressed; served; then either Lou sees booked, or the message is served again and both answers are under way; from there Lou can see booked or taken. The last one breaks a promise.">
<figcaption><b>Figure 23.3</b> A small part of the states, for Lou alone. Each arrow is a possible step. The dark state breaks a promise. The machine starts on the left and visits everything.</figcaption>
</figure>

### Check yourself

1. Write a step `Break`: at any time, the server forgets who has the room.
2. Is `room = Lou` a state, a step, or neither? And `room' = Nobody`?
3. What is wrong with the promise `\A g \in Groups : room = g => phone[g] = "booked"`?

<details><summary>Answers</summary>

1. `Break == room' = Nobody /\ UNCHANGED <<net, phone>>`. If you forget the second part, TLA+ allows *any* new value for `net` and `phone`, and the tool complains.
2. A sentence about one state, true in some states and false in others. The second one is a sentence about a step, since it speaks about before and after.
3. It is not true and not wanted. The answer needs time. Between the booking and the answer, Lou has the room, and the phone still shows "waiting".

</details>

## 23.3 The machine tries everything

### What the tool does

The tool is called TLC, a **model checker**. Its method fits into one sentence: begin with the first state, take every possible step, and repeat this with each new state until there are no new ones. In each state, it checks the promises. You know the method as a breadth-first search in a graph. The graph is only not given, but is made on the way.

It needs a second small file. It says who the groups are, where the specification is, and which promises to check:

```text
CONSTANTS
  Groups = {Lou, Sam}
  Nobody = Nobody
SPECIFICATION Spec
CHECK_DEADLOCK FALSE
INVARIANTS Booked Taken

```

(A **deadlock** is a state from which no step is possible. TLC reports it as a mistake, unless you say that it is allowed. Here, everything can simply be over.)

With two groups, TLC needs less than a second of thinking. Then it says:

```text
Error: Invariant Taken is violated.
State 1: <Initial predicate>
/\ room = Nobody
/\ phone = (Lou :> "start" @@ Sam :> "start")
/\ net = {}

State 2: <Press>
/\ room = Nobody
/\ phone = (Lou :> "waiting" @@ Sam :> "start")
/\ net = {[kind |-> "book", who |-> Lou]}

State 3: <Serve>
/\ room = Lou
/\ phone = (Lou :> "waiting" @@ Sam :> "start")
/\ net = {[kind |-> "book", who |-> Lou], [kind |-> "booked", who |-> Lou]}

State 4: <Serve>
/\ room = Lou
/\ phone = (Lou :> "waiting" @@ Sam :> "start")
/\ net = { [kind |-> "book", who |-> Lou],
  [kind |-> "booked", who |-> Lou],
  [kind |-> "taken", who |-> Lou] }

State 5: <Show>
/\ room = Lou
/\ phone = (Lou :> "taken" @@ Sam :> "start")
/\ net = { [kind |-> "book", who |-> Lou],
  [kind |-> "booked", who |-> Lou],
  [kind |-> "taken", who |-> Lou] }

```

(Read `Lou :> "waiting" @@ Sam :> "start"` as a table: `phone[Lou]` is "waiting", `phone[Sam]` is "start".)

There is Lou's evening, in five states. Nobody has told the machine about tunnels. Because it searches in breadth, it has found the *shortest* way to a broken promise. Such a way is called a **counterexample**. It is worth more than any red light, because you can read it aloud: "Lou presses. The server books and answers. The same message arrives again. The server says 'taken'. Lou sees 'taken' first."

### How many states?

For the final design of this chapter, we counted all states that can be reached:

| | 1 wish | 2 wishes | 3 wishes |
|---|---:|---:|---:|
| 1 group | 7 | 13 | 19 |
| 2 groups | 60 | 369 | 1,690 |
| 3 groups | 484 | 8,884 | 101,250 |

<figure>
<img src="../figures/fig23-4.svg" width="680" alt="Number of states on a scale of powers of ten. One group: 7, 13, 19. Two groups: 60, 369, 1,690. Three groups: 484, 8,884, 101,250.">
<figcaption><b>Figure 23.4</b> Reachable states of our small model. Each line up is ten times more. One more group multiplies the number by 8 to 89, one more wish by 1.5 to 18.</figcaption>
</figure>

This is called **state explosion**, and it is the price of "everything". Real specifications have millions or billions of states, and run for hours on many machines. So one keeps the numbers small, and leaves out more.

But what is a check with three groups worth, if two hundred will use the program? Strictly speaking, it proves the design for up to three groups and three wishes, and nothing more. In practice, it is worth a lot. Many mistakes in such designs show themselves with very few participants, because they need only a few steps in an unlucky order. All mistakes in this chapter appear with two groups and two wishes, most of them even with Lou alone. This is called the **small scope hypothesis**.

There are numbers from real systems. Ding Yuan's group, which you know from Chapter 7, studied 198 failures of five distributed systems, such as databases and file systems. In 98% of them, three machines were enough to show the failure, and in 84%, two [1]. **Evidence: weak.** For our question, this helps only a little. These were running programs and not designs, and the failures had been reported and explained. A strange one that needs ten machines is perhaps never explained. So the hypothesis is an experience, not a law.

### Check yourself

1. Why does TLC search in breadth and not in depth?
2. For two groups, the table grows from 60 to 369 to 1,690. Estimate four wishes.
3. In Chapter 8, a generator made 500 random runs of the store. What can TLC say that such a test cannot, and the other way around?

<details><summary>Answers</summary>

1. The first broken promise that it meets is then on a shortest way. A deep search could give you an example with 200 steps for the same mistake.
2. The factors are 6.2 and 4.6, so they get smaller. With a factor of about 4, we get 6,800. TLC counts 7,214.
3. TLC says "in no order", but only for the model. The test says "not in these 500", but for the real program.

</details>

## 23.4 Five designs

### First repair

Tomas' idea: if the room belongs to this group already, answer "booked". One line in `Serve` changes: `IF room \in {Nobody, m.who}`. TLC finds nothing any more. The idea was right.

But the groups also want to cancel from the phone. So the model gets a second kind of message, `cancel`. The server makes the room free if it belongs to this group. There is a third promise: if a phone shows "canceled", this group does not have the room. For Lou does not want to pay for it. TLC answers with a way of eight states:

<figure>
<img src="../figures/fig23-5.svg" width="680" alt="The phone sends book; a copy waits somewhere in the network. The server books and answers booked. Lou cancels; the server makes the room free and answers canceled. Then the old copy arrives and the server books the room for Lou again.">
<figcaption><b>Figure 23.5</b> The ghost. The first press was repeated somewhere on the way, and the copy arrives after Lou has canceled. The server cannot know that it is old. Lou has a room, does not know it, and will pay.</figcaption>
</figure>

Would you have found this at the table? Perhaps. Now notice what is special about it: the repair for the first problem is correct, and it is *not enough* as soon as a new feature comes. A design is never right "in general", but only for a list of steps and a list of promises.

### Each wish gets a number

The server cannot distinguish an old message from a new wish, since they look the same. So they must look different. Each *wish* gets a number, chosen by the phone. As long as the phone waits for an answer, pressing again sends the *same* number. Only a new wish, after an answer, gets a new one. The server remembers for each number what became of it:

```text
Answer(m, what) == net' = net \cup {Message(what, m.who, m.wish)}

Book(m) == /\ m.kind = "book"
           /\ IF done[m.who][m.wish] = "new"
              THEN LET what == IF room = Nobody THEN "booked" ELSE "taken" IN
                   /\ room' = IF room = Nobody THEN m.who ELSE room
                   /\ done' = [done EXCEPT ![m.who][m.wish] = what]
                   /\ Answer(m, what)
              ELSE /\ Answer(m, done[m.who][m.wish])    \* a repeated message: only say it again
                   /\ UNCHANGED <<room, done>>
           /\ UNCHANGED <<phone, number>>
```

If the number is new, the server decides, and remembers the decision. If not, it only says again what it said before. Such a request is called **idempotent**: doing it twice has the same effect as doing it once.

The phone uses the number, too. It shows only answers to its *last* wish. Without this condition, TLC finds an example with nine states: Lou books, cancels, and books again. The old "booked" from the first wish arrives once more, and Lou is happy about a room that nobody has reserved.

With two groups and two wishes, TLC visits 369 states, and all three promises hold.

### And if the power fails?

Where does the server remember the numbers? In memory, it would be simple and fast. We add one step to the model: at any time, everything that is only in memory is gone.

```text
Crash == /\ done' = [g \in Groups |-> [n \in 1..Most |-> "new"]]
         /\ UNCHANGED <<room, net, phone, number>>
```

Again there is a counterexample, with six states: Lou books, the power fails, the message comes again, and the server says "taken". We are back at the beginning. So the numbers belong on the drive, and in the *same step* as the booking. If you save the room first and the number a moment later, the power can fail in between.

| design | first broken promise | states in the example |
|---|---|---:|
| 1. as `slotd` is today | Taken | 5 |
| 2. "booked", if it is yours already; and cancel | Canceled | 8 |
| 3. a number for each wish, but the phone shows any answer | Booked | 9 |
| 4. numbers, but only in memory | Taken | 6 |
| 5. numbers on the drive, together with the booking | none | |

<figure>
<img src="../figures/fig23-6.svg" width="680" alt="Design 1: as it is, broken after 5 states. Design 2: already yours means booked, broken after 8. Design 3: numbers, any answer is shown, broken after 9. Design 4: numbers in memory, broken after 6. Design 5: numbers on the drive in the same step, holds.">
<figcaption><b>Figure 23.6</b> Five designs in one afternoon. Each counterexample led to the next one. In code, each of them would have been a week of work and a night of searching.</figcaption>
</figure>

That took Tomas one afternoon, and nobody had to throw code away. He puts the file `spec/Booking.tla` into the repository, and builds the design in Chapter 27. You will see this pattern again: the big services for payments have a field for such a number in their interface, often with the name "idempotency key".

### Check yourself

1. In design 5, the server remembers every number forever. Propose a rule when it may forget, and say which promise is in danger.
2. The phone chooses the number. What happens if two groups choose the same one? Why does this do no harm in our model?

<details><summary>Answers</summary>

1. For example: one day after the evening of the booking. A copy of the message that arrives even later would be a new wish, but for a day that is over, and that is refused. Two promises are in danger. If Lou still has the room and the copy arrives, the server says "taken", which breaks `Taken`. If Lou has canceled, the copy books again, which breaks `Canceled`.
2. `done` is a table for each group *and* number, so equal numbers of different groups do not meet. In the real program, the server must be sure who the group is (Chapter 30). Otherwise, one can choose long random numbers.

</details>

## 23.5 Is the specification itself right?

### A model that does nothing

A model checker without complaints feels good. But look at this specification: its first state is `room = Nobody`, and there is no step. (With deadlocks allowed, TLC is happy with it.) All promises hold in it, for ever. A model that does too little is the most dangerous mistake here, because it looks like success.

So we also ask for things that must be *wrong*:

```text
NeverBooked == \A g \in Groups : phone[g] # "booked"
```

"No phone ever shows 'booked'." If TLC says "no error", our model cannot book, and everything else is worthless. TLC must find a counterexample here. It is the same idea as in mutation testing (Chapter 8): a check that cannot fail says nothing. The other direction is useful as well. Break the design on purpose, and see whether a promise notices it. With the designs 1 to 4, we have done exactly this.

### "Never" and "some time"

Promises such as `Booked` say that something bad *never* happens. They are called **safety** properties. A server that is switched off keeps them all. It never says anything wrong.

So we also want that something good happens *some time*. This is called **liveness**:

```text
Answered == \A g \in Groups : phone[g] \in {"booking", "canceling"}
                              ~> phone[g] \in {"booked", "taken", "canceled"}
```

The sign `~>` means "leads to": whenever the left side holds, the right side holds then or later. To break it, one needs an endless story in which Lou waits for ever. And of course there is one, if the network loses *every* message. So we must add what we expect from the world: what can arrive at any time does arrive some time. This is called **fairness**. With it, the promise holds. It is a good example of what specifications are for. The sentence "the program always answers" is false. The sentence "it always answers if no message is held back forever" is true, and now somebody has said it.

Such an assumption must be read as carefully as a promise. In our model, each message arrives some time, so nothing is lost forever. A server that never *repeats* an answer would pass, too. In the real tunnel, it would leave Lou waiting.

<figure>
<img src="../figures/fig23-7.svg" width="680" alt="Safety: a story with six states whose last one is bad. Liveness: a story in which Lou waits in every state, without an end.">
<figcaption><b>Figure 23.7</b> Two kinds of promises. A safety property is broken by a story with an end, and you can point at the moment. A liveness property is broken only by a story without an end.</figcaption>
</figure>

### Check yourself

1. Safety or liveness? (a) No two bookings overlap. (b) After a power cut, the server comes back. (c) A deleted name appears nowhere any more, at the latest after 30 days.
2. TLC reports no error, and the number of states is 1. What do you think?

<details><summary>Answers</summary>

1. (a) Safety. (b) Liveness. (c) Safety, because of the "at the latest": after day 30, you can point at the moment when it was broken. Practical promises often have such a limit.
2. After the first state, no step was possible. Probably a condition in `Next` is never true.

</details>

## 23.6 From the model to the world

### Who uses this?

The ideas are old. In 1977, Amir Pnueli proposed to describe programs that never end with a logic about time. In the early 1980s, the first model checkers were built, and in the 1990s, makers of processors used them, after expensive faults. For software, it long counted as too difficult.

In 2014, engineers at Amazon Web Services wrote about their experience with TLA+ since 2011 [2]. They had used it on ten large systems. The design of the replication in the database DynamoDB had already passed long reviews and many tests, and the model checker still found three faults. One of them needed 35 steps. "Extremely rare" is no comfort if there are millions of requests per second. Two further things in the report are interesting. The engineers needed two to three weeks to learn the language. And they dared to make bold *improvements*, since the tool said at once whether the new design still kept its promises.

**Evidence: medium.** These are the engineers' own reports, with concrete faults. There is no comparison with teams that spent the same weeks on something else. For systems in which many parts work at the same time, other large companies tell the same story. For ordinary programs, there is hardly any evidence.

That such orders of steps matter was seen again in October 2025. A large region of AWS was disturbed for more than 14 hours. At the beginning stood a rare order of steps [3]. Several workers wrote the addresses of DynamoDB. One worker was unusually slow and wrote an *old* plan, after a faster one had written the new plan. Its check "is my plan newer?" was made once, at the beginning. Then the faster one cleaned up old plans, and with them the address itself. An old message that arrives late, and nobody notices that it is old: you know this from Lou's phone.

<figure>
<img src="../figures/fig23-8.svg" width="680" alt="Slow worker: checks that its plan is newer, waits long, writes the old plan. Fast worker: writes the new plan, then deletes plans that are too old. The deleted plan is the one that is in use. The address is empty.">
<figcaption><b>Figure 23.8</b> The same pattern in a much larger system (strongly simplified). The check at the beginning was true. When its result was used, it was not true any more.</figcaption>
</figure>

### The gap between model and code

TLC has checked the *design*. Whether `slotd` follows it is another question. A mistake in a single line of C can break everything. There are several bridges over this gap, from cheap to expensive:

- **Reading.** Each step of the model is one function in the code, with the same name. In a review, they lie side by side.
- **Tests from the model.** The ways through the model become tests. At MongoDB, a group generated 4,913 tests in this way for a function that merges changes. They reached all 86 branches of the code [4].
- **Comparing traces.** The program writes down its steps, and a tool checks whether the model allows them. The same group tried this for a larger part and gave up after ten weeks. The model had left out too much to be compared with the code, for example the locks, and TLC lacked something they needed [4].
- **Proof.** One proves that the code follows the model. Chapter 24 does this for small functions.

### When does it pay?

Not for most programs. A page that shows a list needs no TLA+. It pays if three things come together: several participants act at the same time, or things can fail in the middle. A mistake is expensive or hard to repair later. And the core can be said on one or two pages. Then an afternoon is cheap.

And even without a tool, half of the use remains: whoever writes down the states, the steps, and the promises finds questions. "May one cancel before the answer has come?" Nobody had asked this. In the lab, you answer it.

### What a machine may do here

Language models know TLA+. What they do with it was measured in a test with real systems in 2025 [5]. For a small lock with few states, models and code agreed in 80 to 100% of the steps. For a real protocol for replication, only one of four language models got as far as the comparison. Its model agreed with 8 to 15% of the steps in the code. **Evidence: medium.** The grade is for this sharp drop, with the models of 2025. Nobody should expect the same numbers from a model of today.

So the division of work is: let the agent write the first draft and the boring parts, and let TLC judge. The promises you write yourself. They say what *you* want, and nobody can derive them from the code. And watch the direction. An agent that shall "make the model checker happy" can also leave out a step, for example the lost message. So look at the number of states before and after, and at whether `NeverBooked` is still broken.

### Limits

A model checker finds nothing that you have left out. The engineers at Amazon name an example that they cannot catch in this way: a server becomes slow for a moment, the clients lose patience and ask again, and the additional requests make it slower still [2]. No promise about bookings is broken there. You will meet this storm in Chapter 27.

Our model has one room. It does not know that a name can be wrong, that a drive can lie, or that somebody evil sends messages in the name of others. "All promises hold" means: these promises, in this model, for these numbers. And the promises can be the wrong ones. If Lou really wants the room "Friday evening, no matter when", then our whole model answers the wrong question. That was Chapter 4.

## Summary

- Some mistakes are in no line of the code. They are in the design, and need a certain order of steps.
- A specification consists of states, steps, and promises. It leaves out everything that does not matter for the question.
- A model checker visits every state that can be reached, and shows the shortest way to a broken promise.
- The number of states explodes. But small numbers of participants already show many mistakes.
- A repeated request needs a number. The server remembers its decision, on the drive and in the same step.
- Check the model, too: something must be able to happen, and broken designs must be noticed.
- Safety: never something bad. Liveness: some time something good, if the world is fair.
- The model is not the program. Between them, there is a gap, which needs its own bridge.

## Lab 23. A second press, a second room

In the lab, a group wants *any* free room, and the server chooses. With a second press, the simple server gives a second room. It takes about 120 minutes. You need Java and the TLA+ tools (`README.md` tells you how to get them). Download [lab-23.zip](https://leorium.com/software-engineering/downloads/lab-23.zip) and run `sh run.sh`. 1 of 8 checks passes before you start.

1. **Read** (20 minutes): `Base.tla` and `Phones.tla`. Which steps can happen? What does a power cut do?
2. **Promise** (30 minutes): write four promises in `Promises.tla`. Each one must hold for a right server and find a wrong one.
3. **Repair** (60 minutes): `Server.tla` breaks all of them. Repair it, counterexample by counterexample. A group can also give up *before* it has an answer.
4. **Break** (10 minutes): take one part of your repair out again, for example the drive. Which promise notices it first? How long is the example?

<details><summary>Hints</summary>

- Read a counterexample from the end: which promise is broken, and which step has done it?
- What must the server remember if a group gives up a wish that the server has never heard of?
- `[memory EXCEPT !.who[r] = g, !.done[g][n] = r]` changes two places at once.
- The answer to a repeated message must come from what is remembered, not from what is free now.
- If a promise must survive a power cut, then what it needs is on the drive before the answer goes out.

</details>

## Quiz 23

1. Why could a careful review of each function of `slotd` not find Lou's problem?
2. Write as a formula: "at most one phone shows 'booked'". Is it a consequence of the promise `Booked`?
3. **Calculate.** Two groups send four messages each, which stay in order for each group. How many orders are there? A test takes 0.1 seconds. How long do all take? And with three groups?
4. In the model, the network is a set that only grows. How does it show (a) a lost message, (b) a message that arrives twice, (c) a message that arrives in the wrong order?
5. **Find the flaw.** "TLC has checked 369 states without an error. So we can delete the tests for booking."
6. Tomas forgets `UNCHANGED room` in a step. What does this mean in TLA+, compared with a forgotten assignment in C?
7. Design 4 keeps the numbers in memory. Tell the counterexample in your own words, as a story about Lou.
8. Safety or liveness? (a) Every message is shown at most once. (b) Each request is answered. (c) If the drive is full, no booking is confirmed.
9. A colleague's specification has 40 variables and has been running for three days. What do you propose?
10. **For an agent.** You let it repair a design until TLC is silent. Name two checks that show whether it has cheated.
11. In which of these would you write a specification, and why? (a) a page with opening hours, (b) moving bookings from one server to another one while both run, (c) a function that sorts bookings, (d) paying by card with a network that can fail.

<details><summary>Answers</summary>

1. Each function does what it should. The mistake is only visible if one looks at several steps together: a message that arrived, a lost answer, and a repetition. This order stands nowhere in the code.

2. `\A g, h \in Groups : phone[g] = "booked" /\ phone[h] = "booked" => g = h`. Yes: if both show "booked", then `room = g` and `room = h`, so g = h.

3. 8! / (4! · 4!) = 70, so 7 seconds. With three groups: 12! / (4!)³ = 34,650, so almost an hour. And this is without lost and repeated messages.

4. (a) `Next` never chooses it, and that is always allowed. (b) `Next` chooses it twice, since it stays in the set. (c) `Next` chooses the messages in any order.

5. The states are those of the model. Whether the code follows it, whether the times are read correctly, whether the file is written: nothing of this has been checked.

6. The new value of `room` can then be *anything*. In C, it would stay as it is. A step must say about each variable what happens to it.

7. For example: Lou books, and the server writes the booking to the drive. The answer gets lost. The power fails, and afterward the server knows the bookings, but not the numbers. Lou's phone sends again. For the server, it is a new wish. The room is taken, so Lou reads "taken", although it is Lou's own room.

8. (a) Safety. (b) Liveness. (c) Safety.

9. Leave out more: what does not matter for the question? Fewer participants, fewer different values, two small models instead of a large one. A model with 40 variables is probably a copy of the program.

10. The number of states has not fallen sharply, and the sentences "never booked", "never canceled" are still broken. Also: the promises and the steps of the world (lost messages, power cut) are unchanged.

11. (b) and (d): several participants, failures in the middle, and expensive mistakes. (a) has nothing to check. (c) has no order of steps from outside. A contract and generated tests are enough for it, or a proof (Chapter 24).

If you missed question 1 or 3, reread Section 23.1. For questions 2, 4, and 6, reread Section 23.2, for question 7, Section 23.4, for questions 8 and 10, Section 23.5, and for questions 5, 9, and 11, Sections 23.3 and 23.6.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| formal specification | 形式規格 | counterexample | 反例 |
| model checker | 模型檢查器 | idempotent | 冪等的 |
| state, step | 狀態、步驟 | safety, liveness | 安全性、活性 |
| invariant | 不變式 | fairness | 公平性 |
| state explosion | 狀態爆炸 | small scope hypothesis | 小範圍假設 |

## References

1. Ding Yuan and others, ["Simple Testing Can Prevent Most Critical Failures"](https://www.usenix.org/system/files/conference/osdi14/osdi14-paper-yuan.pdf), *OSDI*, 2014. Finding 3 and Table 5.
2. C. Newcombe, T. Rath, F. Zhang, B. Munteanu, M. Brooker, and M. Deardeuff, ["Use of Formal Methods at Amazon Web Services"](https://lamport.azurewebsites.net/tla/formal-methods-amazon.pdf), September 29, 2014.
3. Amazon Web Services, ["Summary of the Amazon DynamoDB Service Disruption in the Northern Virginia (US-EAST-1) Region"](https://aws.amazon.com/message/101925/), October 2025.
4. A. J. J. Davis, M. Hirschhorn, and J. Schvimer, ["eXtreme Modelling in Practice"](https://arxiv.org/abs/2006.00915), PVLDB 13(9), 2020.
5. ["SysMoBench: Evaluating AI on Formally Modeling Complex Real-World Systems"](https://arxiv.org/abs/2509.23130), ICLR 2026.
6. L. Lamport, ["The TLA+ Home Page"](https://lamport.azurewebsites.net/tla/tla.html), with a free book and a video course.
