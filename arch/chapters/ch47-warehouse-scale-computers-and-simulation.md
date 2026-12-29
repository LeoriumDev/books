# Chapter 47. Warehouse-scale computers and simulation

You type a word into a search page. Before you have read the first result, many computers have worked for you. Some of them have been too slow, and one may have been broken. You notice nothing of it.

The first half of this last chapter treats a building with 50,000 servers as *one* computer. It has a memory hierarchy, a network, a scheduler, and a power budget, like a chip. The second half asks how one judges a computer that does not exist yet. You know every part of the answer already. New is the question whether the answer can be trusted. In the lab, you write the scheduler of MapReduce, and you judge a processor after looking at 2% of a program.

By the end of this chapter, you can:

- explain why the slowest of a hundred machines decides, and name five remedies with their prices
- run a MapReduce job by hand, and say what happens if machines die in the middle
- calculate what power, building, and servers cost for one request
- choose the right kind of simulator for a question
- estimate a whole program from a small sample, with an honest interval
- find the error in a simulation study

You need Chapters 16, 27, 33, 34, and 45. Chapter 36 helps with the simulator.

## 47.1 The building as a computer

### Many small requests

A **warehouse-scale computer** (WSC) is a building full of servers that together run a few very large services. It differs from an ordinary data center, where hundreds of customers each have their own machines and programs. It also differs from a supercomputer, whose typical program is one large calculation on many processors that often wait for each other.

Its work is easy to split. Two searches by two people have nothing to do with each other. This is **request-level parallelism**, the easiest kind in this book. The difficulties lie elsewhere: in the network, the slowest machine, failures, and the electricity bill.

### The hierarchy continues

About 40 servers stand in a **rack**, with a switch at its top. Many racks are connected by further switches.

<figure>
<img src="../figures/fig47-1.svg" width="640" alt="Two layers of switches. Four upper switches, each connected to the switch of each of five racks. Below each rack switch are 40 servers.">
<figcaption><b>Figure 47.1</b> Racks and two layers of switches. Each rack is connected to each upper switch, so there are four ways between two racks. If an upper switch fails, three quarters of the capacity remain.</figcaption>
</figure>

*Example:* 40 servers have 25 Gbit/s each, so they can send 1,000 Gbit/s. The rack switch has four cables of 100 Gbit/s upward. If all servers want to leave the rack at the same time, each gets 10 Gbit/s rather than 25. The rack is **oversubscribed** by 1,000 / 400 = 2.5. One saves switches, as long as not everybody talks at once.

The network of Figure 47.1 is a **fat tree** (or Clos network): instead of one gigantic switch, one takes many ordinary ones and offers many ways. A hash of the addresses and ports chooses the way for each connection. (Two large transfers can have bad luck and share one way, while another is empty.)

So the memory hierarchy does not end at main memory. In the example of a building from 2013, by Luiz Barroso and others, one byte from the memory of the own server takes 0.1 µs, from another server in the rack 300 µs, and from another rack 500 µs. The bandwidth falls from 20,000 to 100 to 10 MB/s. Today's networks are faster, but the order has remained. **Place a program near its data**, as with a cache. Only the distance is larger.

### No shared memory

Between servers, there is normally no coherence protocol (Chapter 42). With RDMA (Section 34.5), a network card can write into the memory of another machine, but no hardware keeps copies equal. The programs send **messages**: "send these bytes to machine 7", "wait for bytes from machine 3".

This is more work for the programmer: they must divide the data and plan each exchange. In return, they *see* each exchange. In shared memory, a load that costs 100 times as much looks like any other. And a machine that fails takes only its own memory along.

### Check yourself

1. A rack with 32 servers of 100 Gbit/s has 8 cables of 200 Gbit/s upward. Oversubscription?
2. Why does nobody build one coherent shared memory for 50,000 servers? Name two reasons.

<details><summary>Answers</summary>

1. 3,200 / 1,600 = 2.
2. Each write to shared data would need messages over the whole building (Section 45.5), which takes microseconds. And one failed machine would take a part of everybody's memory with it.

</details>

## 47.2 The slowest machine

### A page asks a hundred

Section 16.6 showed the calculation: if each machine is slow for 1% of its requests, and a page asks 100 of them, 63% of the pages are slow. Jeffrey Dean and Luiz Barroso also gave numbers from a real service of Google (2013). For a single machine, p99 was 10 ms. For all machines of a request together, it was 140 ms. Half of this time was spent on the last 5% of the machines.

So one must do both: make each machine more even, and live with those that are slow anyway. In the other direction, the calculation is merciless. If 99% of the pages are to be fast with 100 machines, each machine must be fast for 99.99% of its requests.

### Which server gets the request?

A thousand requests per second arrive for a hundred equal servers. Who gets the next one? We simulated four rules with 100 servers and 20 million requests (2 million for the last rule). The work per request is random (exponentially distributed), 1 on average, and each server has a queue:

**Table 47.1** 99% of the requests are finished within … (1 = the average work of a request)

| rule | servers 50% busy | 80% | 95% |
|---|---|---|---|
| any server, by chance | 9 | 23 | 90 |
| each in turn | 6 | 12 | 47 |
| ask two by chance, take the shorter queue | 6 | 8 | 11 |
| ask all, take the shortest queue | 5 | 5 | 5 |

The surprise is the third row. *Two* questions instead of one, and at 95%, the slow requests are more than eight times as fast. This is **the power of two choices**. With one choice, long queues get as many new requests as short ones. With two, a long queue grows only if chance picks *two* long ones (Figure 47.2).

<figure>
<img src="../figures/fig47-2.svg" width="680" alt="Ten servers with queues of 1, 6, 0, 2, 1, 7, 3, 1, 0, and 2 requests. With one random choice, a new request goes to one of the two long queues with a probability of 20 percent. With two random choices, it takes the shorter one, and goes to a long queue only if both choices are long: 4 percent.">
<figcaption><b>Figure 47.2</b> Ten servers, two of them with a long queue. One choice hits a long queue with 2/10. Two choices must both hit one: 2/10 · 2/10. The dashed arrow is the choice that was not taken.</figcaption>
</figure>

The last row looks even better. But in a real building, many machines distribute the requests at the same time. Their knowledge is some milliseconds old, and all of them see the same empty server. They all send to it at once. Two random choices do not have this problem.

### Do not wait for the last one

The second remedy is also known from Section 16.6: after a short wait, ask a second machine (a **hedged request**). We simulated requests that take 6 ms, but 1 of 100 has bad luck and needs more than 100 ms. A page asks 100 machines. We simulated 400,000 pages:

**Table 47.2** Pages that ask 100 machines, simulated

| second request | median | p98 | additional requests |
|---|---|---|---|
| never | 144 ms | 497 ms | 0 |
| after 20 ms | 26 ms | 34 ms | 1.1% |
| after 11 ms (p95) | 18 ms | 26 ms | 5.0% |

Figure 47.3 shows why a few more requests help so much.

<figure>
<img src="../figures/fig47-3.svg" width="680" alt="Five of the 100 machines of a page, over 60 milliseconds. Four answer after 5 to 10 milliseconds. One needs more than 100 milliseconds. After 11 milliseconds, the same question goes to another machine, which answers after 17 milliseconds. The page is then complete.">
<figcaption><b>Figure 47.3</b> Five of the 100 machines of one page. The page is complete when the last answer is there. The second request after 11 ms saves it from waiting more than 100 ms.</figcaption>
</figure>

We show p98 and not p99 on purpose. In 100 requests with two copies each, both copies of one are slow with a probability of about 100 · 0.01 · 0.01 = 1%. So p99 lies exactly at an edge: p99.1 is 117 ms again. In our first, shorter simulation, p99 was 40 or 110 ms, depending on the random numbers. *Before you believe a percentile, look at its neighbors.*

Google reported the same from a test with its database BigTable: 1,000 values from 100 servers, a second request after 10 ms. The p99.9 fell from 1,800 to 74 ms, with 2% more requests.

Where is the catch? First, it only works if the second machine is slow *independently* of the first. If the slowness lies in the request itself (a huge document), it is slow everywhere. Second, slowness often comes from *too much load*. Then every machine is slow, everybody sends second requests, and the load grows further. A system can fall over in this way and not get up again. So one limits second requests, for example to 5% of all. Third, the work must be harmless when done twice.

Three more remedies:

- **Small pieces.** Give each server 20 small parts of the data and not one large one. A slow server can hand over single parts, and after a failure, 20 others share the work.
- **Try it on one first.** A request that crashes a server must not go to 1,000 of them. So it goes to one or two first, and only then to all.
- **Good enough.** A search that has asked 99% of the servers after 100 ms answers without the rest. For a bank account, this is no option.

### Check yourself

1. A page asks 20 machines. 95% of the pages are to be fast. How often must each machine be?
2. A service sends second requests after p95. On a bad day, *all* requests are ten times slower than usual. How many second requests are there now? What do you change?

<details><summary>Answers</summary>

1. 0.95^(1/20) = 99.74%.
2. Nearly each request is slower than the old p95, so there are almost twice as many. Limit their share, and calculate p95 continuously from the last minutes.

</details>

## 47.3 Work that survives

### MapReduce by hand

How does one count all words in a million documents on 2,000 machines, although some of them will fail? In 2004, Jeffrey Dean and Sanjay Ghemawat described Google's answer, **MapReduce**. The programmer writes only two functions:

- **map** gets one document and outputs pairs: (word, 1).
- **reduce** gets one word with all its numbers and outputs the sum.

Three documents, three map tasks, two reduce tasks. The words a to m go to the first reduce task, n to z to the second (in reality, a hash decides):

| map task | document | for reduce 0 | for reduce 1 |
|---|---|---|---|
| 0 | the cat sat | (cat, 1) | (the, 1) (sat, 1) |
| 1 | the dog sat | (dog, 1) | (the, 1) (sat, 1) |
| 2 | a cat ran | (a, 1) (cat, 1) | (ran, 1) |

Each reduce task fetches its column from all map tasks (this is called the **shuffle**), sorts it, and adds: reduce 0 gives a 1, cat 2, dog 1. Reduce 1 gives ran 1, sat 2, the 2. Figure 47.4 shows the way of all pairs.

<figure>
<img src="../figures/fig47-4.svg" width="680" alt="Three map tasks read the three documents. Each writes its pairs into two parts on its own disk: words from a to m for reduce task 0, words from n to z for reduce task 1. Each reduce task fetches its part from all three. Reduce 0 gives a 1, cat 2, dog 1. Reduce 1 gives ran 1, sat 2, the 2.">
<figcaption><b>Figure 47.4</b> The three documents on their way through MapReduce. The crossing arrows are the shuffle. Below: where the outputs lie, which decides what must be done again after a failure.</figcaption>
</figure>

Everything else is done by a **master**. It hands out tasks to the other machines, the **workers**, if possible to one that already has the document on its disk. The hard part is failure:

- **A machine dies.** What it was working on is given to another one. Its *finished* map tasks must be done again, too, since their output was on its own disk. Finished reduce tasks are safe: their output is in the common file system, on several machines.
- **A machine is slow.** At the end, everybody waits for a few. So the master gives the last tasks to a *second* machine, too, and takes whichever is first.
- **Two copies finish.** Exactly one output may count. For a map task, the master ignores the second report. A reduce task writes into a file of its own, and a single step at the end (renaming) makes it valid.

All this is only allowed because map and reduce have no side effects *and* give the same output for the same input, however often one calculates it. This is again the idempotence of Section 34.4.

In their test, 1,700 machines sorted 1 TB in 891 seconds. Without second copies, it took 1,283 seconds, 44% more, because of five late tasks. When 200 of 1,746 workers were killed in the middle, it took 933 seconds, only 5% more. (A limit: they killed only the programs. The machines came back at once.)

MapReduce itself is old. Newer systems keep data in memory between the steps and allow longer chains of steps. But the ideas have remained: divide, move the work to the data, make it repeatable, and repeat it.

### Failures as a daily event

A list from Google for a new group of 2,400 servers, in its first year: about 5,000 crashes of single servers (mostly a restart of five minutes), thousands of other events such as broken or slow disks, bad memory, and wrong settings, and four planned rebuilds. Suppose a service needs *all* of these servers. Hennessy and Patterson add up the times: 1,192 hours per year, an availability of 86%. That is one day per week without service. So *software* must provide the reliability. It keeps copies, notices failures, and moves the work, while one buys hardware that is cheap rather than perfect.

The most unpleasant case is newer. In 2021, Peter Hochschild and others at Google reported on **cores that calculate wrongly**, without any message: a few per several thousand machines. Usually only one core of a chip was affected, only with some instructions, and sometimes only after years. One of them encrypted wrongly with AES and decrypted with the same error, so that the text was readable only on this one core. No ECC sees this, since the bits are stored correctly. What helps are checks at the end (Section 34.5), tests that run all the time on all machines, and for the most important work, calculating twice on different cores.

### Check yourself

1. All map tasks are finished, and 3 of 8 reduce tasks. Machine 5 dies. It had finished 4 map tasks and 1 reduce task, and was working on another reduce task. What must be done again?
2. A map function counts in a database how many documents it has seen. What goes wrong?

<details><summary>Answers</summary>

1. The 4 map tasks (the other reduce tasks may still need their outputs) and the reduce task that was under way. The finished reduce task is safe.
2. Side effects happen twice if a task is repeated or has a second copy. The number becomes too large.

</details>

## 47.4 Power and money

### The building's own share

Not all electricity reaches the servers. Cooling, transformers, and batteries also need some. The **PUE** (*power usage effectiveness*) divides the power of the whole building by the power of the computers:

$$\text{PUE} = \frac{\text{building}}{\text{computers}}$$

1.0 would be perfect. In 2025, the average of a worldwide survey of data centers was 1.54. Google reported 1.09 for its own buildings.

*Example:* the computers need 10 MW. With 1.54, the building takes 15.4 MW, with 1.09 only 10.9. That is a difference of 4.5 MW, or \$2.8 million per year at \$0.07 per kWh.

But the PUE hides something. Fans *inside* the servers count as "computers". If one removes them and cools the building more, less electricity is used, and the PUE gets *worse*. And it says nothing about whether the servers do anything useful.

### Servers that do little

In 2007, Luiz Barroso and Urs Hölzle showed how busy 5,000 servers of Google were over six months: most of the time between 10% and 50%. Rarely idle, rarely full. This is on purpose. Section 16.6 showed what happens to the latency at 95%, and one needs reserves for the evening and for failures. Yet an efficient server of that time needed half of its full power when it did almost nothing.

*Example:* a server needs 100 W when idle and 200 W when full, with a straight line between.

| busy | power | work per joule, compared with a full server |
|---|---|---|
| 100% | 200 W | 100% |
| 50% | 150 W | 67% |
| 30% | 130 W | 46% |
| 10% | 110 W | 18% |

Figure 47.5 shows this server next to an ideal one.

<figure>
<img src="../figures/fig47-5.svg" width="680" alt="Power of the example server against how busy it is. The real line rises from 100 watts at 0 percent to 200 watts at 100 percent. The proportional line rises from 0 to 200 watts. At 30 percent, the server needs 130 watts instead of 60. Most servers are busy between 10 and 50 percent, where the gap is large.">
<figcaption><b>Figure 47.5</b> The example server and one whose power is proportional to its work. The two lines meet only at 100%.</figcaption>
</figure>

So servers are worst exactly where they spend their time. The authors demanded **energy proportionality**: 10% of the work should need 10% of the power. A benchmark followed (SPECpower): it measures the work per watt at eleven loads from 100% down to 0%, and not only at full load. Processors can lower voltage and frequency (Chapter 25) and sleep. For memory, disks, and network, this is harder. The other way is to fill the servers better: combine a service that must answer quickly with work that has time until tomorrow. Then the slow work may not disturb the fast one, for example by emptying its cache.

### What does a request cost?

The money has two parts. **CAPEX** is paid once: building, power supply, servers. **OPEX** is paid all the time: electricity, people. To add them, one turns the first part into a monthly payment, like a loan. For a price *P*, an interest rate *r* per month, and *n* months:

$$\text{payment} = \frac{P \cdot r}{1 - (1 + r)^{-n}}$$

James Hamilton calculated an example in 2010, with 46,000 servers and 8 MW:

**Table 47.3** Monthly cost of a building (Hamilton 2010, rounded)

| | life | per month | share |
|---|---|---|---|
| servers | 3 years | \$2,000,000 | 53% |
| power supply and cooling | 10 years | \$765,000 | 20% |
| electricity | | \$475,000 | 13% |
| network | 4 years | \$290,000 | 8% |
| rest of the building, people | | \$255,000 | 7% |

This is \$0.11 per server and hour. The numbers are old, but three lessons hold:

- **The servers are the largest part.** A server that is idle costs almost as much as one that works. So a cloud sells unused hours cheaply, with the condition that it may take the machine back at any time.
- **A watt costs twice.** Once as electricity, and again as a part of the building that must be able to deliver it: together about \$2 per year in this example. That is how much a saved watt is worth, if the building is still being planned or the free power is used for more servers.
- **Double the use, and the cost per request falls by almost half.** Few improvements of a processor achieve that.

Large companies also gain by buying more cheaply, by the location next to cheap electricity, and by selling the same machine to customers who are busy at different hours.

### What do these machines calculate?

In 2015, Svilen Kanev and others looked at more than 20,000 machines of Google for up to three years. There is no "hot program" that one could speed up: the 50 busiest programs together took only 60% of the time. But below them, all use the same things. 22 to 27% of all cycles went into work that belongs to no program: packing and unpacking messages, copying memory, compressing, allocating memory, hashing. The authors called it the **datacenter tax**, and it is a good candidate for special hardware (Chapter 46). And the processors often waited for *instructions*: the programs are so large that they do not fit into the instruction cache. A typical benchmark shows neither of the two. (A limit: one company, and x86 processors of that time.)

### Check yourself

1. PUE 1.2, the building takes 24 MW. How much reaches the computers? How much is lost?
2. Which is better for a building that is 30% busy: processors that are 10% faster at the same power, or software that raises the use to 45%?

<details><summary>Answers</summary>

1. 20 MW, and 4 MW.
2. The software: 1.5 times the work from the same building. Faster processors help only if there is more work than before, or if one can then buy fewer of them: at most 10%.

</details>

## 47.5 Computers that do not exist

### Four kinds of simulators

A new processor takes years. Before that, one must decide whether a larger cache is worth its area. For this, there are simulators, and each of them leaves something out:

**Table 47.4** Kinds of simulators

| kind | calculates | leaves out | in this book |
|---|---|---|---|
| functional | what the program does | time | the simulator of Chapter 22; Spike, QEMU |
| one part only | hits, misses, or guesses | how the rest reacts | Chapters 27, 29, 35 |
| cycle-level | when each instruction moves, in a model | wires, gates, what the author forgot | the lab; ChampSim; gem5 |
| the circuit itself | each register in each cycle | delays inside the cycle | Chapters 22 to 26; Verilator |

More detail usually costs speed. In the paper of 2005 below, simulation without time was about 50 times as fast as with it. If a simulator also runs an operating system with devices, it is called **full-system**. This matters if the program often calls the kernel or waits for a disk.

A second question is where the instructions come from. An **execution-driven** simulator executes the program itself. A **trace-driven** one reads a recorded list. ChampSim and our lab do this, gem5 executes.

*A trace is a recording.* It cannot react. If several threads wait for a lock, a faster machine would change *who comes first*, and the recording would be wrong. The path after a wrong guess is also missing in it: nobody executed it. So use a trace for caches, predictors, and one core, and not for locks.

**gem5** is the best-known open simulator for research. One describes a machine in Python, from ready parts (cores, caches, memories), and starts a program or a whole Linux on it. **ChampSim** is much smaller: it reads traces, and a new prefetcher or replacement rule is one file. Competitions of researchers use it. For a first study, take the smallest simulator that can answer the question.

### Days for one minute

Detailed simulation is slow. In 2005, Thomas Wenisch and others needed 5.5 *days* on average for one program of the SPEC benchmark on one machine model. For 20 programs and 50 machine models, that is 15 years on one computer.

So one looks only at a part. But which one? We built a small cycle-level simulator with two caches, a branch predictor, and a window of 128 instructions (the simulator and the programs of the lab), and ran three programs completely. Then we tried to get the same answers from 2% of the instructions:

**Table 47.5** Cycles per instruction from 2% of the program. In (): how much faster a second-level cache of twice the size makes it.

| simulated | sort | database | mixture |
|---|---|---|---|
| everything (the truth) | 1.91 (1.00) | 3.81 (**1.56**) | 1.62 (**1.13**) |
| the first 2% | 0.25 (1.00) | 5.23 (1.00) | 0.25 (1.00) |
| 2% from the middle | 2.65 (1.00) | 5.17 (1.00) | 2.33 (1.00) |
| 500 short windows, everything empty | 5.05 (1.00) | 14.51 (1.00) | 4.87 (1.00) |
| 500 short windows, old contents | 2.58 (1.00) | 6.05 (1.02) | 2.39 (1.00) |
| 500 short windows, caches warm | 1.90 (1.00) | 3.92 (1.52) | 1.60 (1.13) |

Look at the column "database". The larger cache makes the program 1.56 times as fast. Four of five methods say: (almost) *no effect*. ("Old contents" means: the caches still hold what the window before has left there.) A team would have thrown away its best idea.

Why?

<figure>
<img src="../figures/fig47-6.svg" width="640" alt="Cycles per instruction in 60 pieces of a program. The first nine pieces have 0.25, then the values jump between 0.25 and 6.1. The average is 1.62.">
<figcaption><b>Figure 47.6</b> The program "mixture", cut into 60 pieces. The dashed line is the average. The first pieces only fill an array.</figcaption>
</figure>

- **A program has phases.** At the start, it often only fills its arrays. No single place is typical.
- **Caches have a long memory.** If one jumps into the middle with empty caches, one measures the filling. Two caches of 512 KB and 1 MB behave the same until the smaller one is full. That takes more than 8,000 misses, and our pieces of 2% contain at most 6,300. So a larger cache cannot show what it can do.

### An honest sample

The last row follows an idea of Roland Wunderlich and others from 2003 (**SMARTS**). They simulated short windows at equal distances in detail. We cut the program into 500 pieces and take a window at a random place in each. Between the windows, one does not jump. The program runs on in a fast mode that only updates the *caches and the predictor*, without counting cycles (**functional warming**). The state of the pipeline forgets quickly. For this, it is enough to begin the detailed simulation a little before the measurement. (With our small window of 128 instructions, this changed the mean by about 1% or less. Caches that were not updated cost 35 to 59%, and empty ones much more.) Figure 47.7 compares this with the other ways of Table 47.5.

<figure>
<img src="../figures/fig47-7.svg" width="680" alt="Five ways to choose 2 percent of the program database, whose true value is 3.81 cycles per instruction. The first 2 percent: 5.23. 2 percent from the middle: 5.17. Short windows with empty caches: 14.51. Short windows with old contents: 6.05. Short windows with a fast mode between them that keeps the caches warm: 3.92.">
<figcaption><b>Figure 47.7</b> Five ways to look at 2% of the program "database". Filled: simulated in detail. Gray: the fast mode that only updates caches and predictor. Empty: skipped. Eight of the 500 windows are drawn, much too wide.</figcaption>
</figure>

And the sample tells how sure it is. The 500 windows give 500 values with a mean *m*. How much do they differ? Take the distance of each value from *m*, square it, take the average of the squares, and then the root. This is the **standard deviation** *s*, the typical distance from the mean.

*Example:* the values 1, 2, 2, 3 have the mean 2. The squared distances are 1, 0, 0, 1, with the average 0.5. So *s* = 0.71. (If the mean itself comes from the *n* values, one divides by *n* - 1 rather than *n*. With 500 values, this makes no difference.)

The mean of many values is much more certain than a single one, since high and low ones cancel. With *n* independent values, its typical error is only $s / \sqrt{n}$. And the distribution of such errors is known (the bell curve): 95% of them are smaller than 1.96 times the typical one. So

$$m \pm 1.96 \cdot \frac{s}{\sqrt{n}}$$

contains the truth in about 95% of all cases. (We tested this with 60 samples for each of our three programs. All of them contained the truth: random places in equal pieces are a little better than the formula assumes.) This is a **confidence interval**. *Half the interval costs four times the windows.* The length of the program does not appear in the formula at all.

But the interval only covers *chance*. If all windows begin with empty caches, they are wrong in the same direction, and the interval is narrow around a wrong value. No number of windows repairs that. Always ask separately: **how large is the chance error, and what is wrong in all samples?**

The authors reached an average error of 0.64% for the SPEC programs. Sampling brought the 5.5 days down to 7 hours. Almost all of this is warming, since the whole program must run through it. Later work therefore stores the warm state on disk: 91 seconds.

There is another school: look for phases. **SimPoint** (Timothy Sherwood and others, 2002) counts how often each block of the program runs, piece by piece, and groups similar pieces. Then one simulates only one piece per group, with a weight. The error was 3% on average (17% with a single long piece), against 210% for starting at the beginning. One needs only a few long pieces, and they fit any simulator. In return, the original method gives no interval.

### Compare in pairs

A small question is harder than a large one. In "database", a window of 256 instead of 128 instructions gives only 1.6%. Our interval for the cycles per instruction is ±10%. Is the question hopeless?

No. Take the *same* windows for both machines. Where the program is difficult, it is difficult for both. So look at the *ratio* and not at two separate results. In our test, the interval for the ratio is only ±0.6%: enough to see 1.6% (Figure 47.8). This is called a **paired comparison**. To get from ±10% to ±0.6% with more windows alone, one would need about 300 times as many. (A systematic error of about 0.3% remains, though. Our windows have 347 instructions, hardly more than the 256 that the larger machine holds at once. More but shorter windows make it worse.)

<figure>
<img src="../figures/fig47-8.svg" width="680" alt="Cycles per instruction of two machines, in percent of the first. Measured separately, each has an interval of plus or minus 10 percent, and the two overlap almost completely, at 100 and 98.4. Measured in pairs, the second one lies at 98.4 percent with an interval of plus or minus 0.6 percent, which does not reach 100.">
<figcaption><b>Figure 47.8</b> The same number of windows, evaluated in two ways. The intervals are drawn around the true values. Above, they overlap almost completely. Below, the difference is visible.</figcaption>
</figure>

### Is the model right?

So far, "truth" was the complete run of the *simulator*. Whether a real machine behaves like this is another question. Our little one knows no limit for the number of misses at the same time, no traffic on the memory bus, and no wrong path. So:

- **Validate** where it is possible: build the model of an *existing* machine, run small programs on both, and look at each difference. A right total can be the sum of two errors that cancel each other.
- **Trust directions more than numbers**, and large differences more than small ones. If the model is 10% wrong, "2% faster" is a statement about the model.
- **Turn the doubtful parameters.** If the result changes its sign when the memory takes 150 cycles instead of 200, say so.

### Check yourself

1. 400 windows give a mean of 1.5 and a standard deviation of 0.6. Interval? How many windows for ±1%?
2. For a branch predictor with 4,096 counters, somebody warms 1,000 instructions before each window. Enough?

<details><summary>Answers</summary>

1. 1.96 · 0.6 / 20 = 0.059, so 1.5 ± 0.06 (4%). For ±0.015: (1.96 · 0.6 / 0.015)² = 6,150 windows.
2. No. About one in five instructions is a branch: 200 branches for 4,096 counters. Most of them still have their initial value.

</details>

## 47.6 A study of your own

You can now do what a paper on computer architecture does. It has six steps:

1. **One question, with a yes or no.** Not "study prefetchers", but "does prefetcher X help programs that follow pointers, for the same storage?"
2. **A baseline that somebody else has published.** First reproduce its number. If that fails, you have found the most important error early.
3. **A fair rival.** Compare with the best known method, tuned with the same care as yours. Many "improvements" are victories over a weak opponent.
4. **One change at a time,** with the same amount of storage and power.
5. **All programs, not the pretty ones.** Show each one, also where it gets worse. Say how they were chosen, *before* you had results.
6. **What would prove you wrong?** Look for it yourself. Then write down what the model leaves out.

Good questions come from this book: take a table that surprised you, and change one thing in it. The lab's simulator is enough to begin. ChampSim is the next step, and then gem5. A second way leads to hardware: extend a processor of your own until it boots Linux. For this, it needs multiplication and division, traps, atomic instructions, the privilege levels, address translation, a timer, and a serial port (Chapters 11, 12, 15, 32, 33, and 41).

You began this book with C and nothing else. Now you can follow a request from a line of C, through the compiler, the instructions, the pipeline, the caches, and the network, to a building full of machines, and say at each step what it costs. Computers will change. The questions stay: *Where does the time go? What waits for what? What does it cost? How do you know?*

## Summary

- A warehouse-scale computer lives from many independent requests. Its network is oversubscribed, so nearness counts.
- With many machines, the rare slow one becomes the normal case. Two random choices, second requests with a limit, and small pieces help.
- MapReduce repeats lost and slow tasks. This works because tasks have no side effects and only one output counts.
- Servers are busy for 10% to 50% of the time and need much power even then. Better use is worth more than most improvements of the hardware.
- Each simulator leaves something out. Choose the simplest one that contains the answer.
- A sample needs random places, warm caches, and an interval. The interval covers chance only, not a systematic error. Compare in pairs.

This chapter leaves out how several machines agree although some fail (consensus), the scheduler that divides a building among thousands of programs, virtual machines, containers, and prices in the cloud, the buildings of a single company in detail (Hennessy and Patterson describe Google's in their Section 6.7), the training of large neural networks over many machines, and a guided tour of gem5: its commands change with each version, so use its own tutorial.

## Lab 47. A master and a judge

The files are in [lab-47.zip](https://leorium.com/arch/downloads/lab-47.zip). Start with `fleet.h` and `machine.h`. `sh run.sh` runs 13 tests in a few seconds. (One passes from the start: a design compared with itself.)

1. **Predictions.** Answer the five questions in `predict.h` on paper.
2. **A building in numbers.** Write the slowest machine, monthly payments, and the cost of a million requests in `numbers.c`.
3. **The master of MapReduce.** Write `begin`, `next`, `done`, and `lost` in `master.c`. The test lets workers be slow, hang, and die, in 3,000 random jobs.
4. **Look at 2%.** Write `cpi` and `speedup` in `sample.c`. The starter takes the first 2%. See how wrong it is, then do it better. Your intervals are tested, too: 20 times with other random numbers.
5. **Without points: a study.** Choose one question for the simulator in `machine.c`. For example: what is worth more for the same number of bytes, a larger first or second level? Does a wider core help without a larger window? Write one page with the six steps of Section 47.6, with intervals, and with one result that spoke against you.

<details><summary>Hints</summary>

- Master: note for each task whether it is finished, whose output counts, and who is working on it at the moment. A copy that reports late, or dies, must be removed there.
- What happens if the machine with the valid output dies while the second copy is still running? No new code is needed if your notes are right.
- Sample: `warm` everything between the windows. The first part of each window may be simulated without counting it, but try whether it matters here. More windows are also shorter ones: each should be clearly longer than the 256 instructions of the larger design.
- `speedup`: the same places for both machines. With the ratio *q* of the two sums, look at the values *a* - *q* · *b*. Their standard deviation, divided by the mean of *b* and by the root of the number of windows, gives the interval.

</details>

## Quiz 47

Allow 75 minutes, on paper, without a computer. Questions 9 to 12 are of the kind that a graduate course asks.

1. 48 servers per rack with 50 Gbit/s each, and 6 cables of 200 Gbit/s upward. What is the oversubscription? How much does each server get in the worst case?
2. Each machine is slow for 0.1% of its requests. A page asks 500 of them. Which share of the pages is slow?
3. Run MapReduce by hand for "largest temperature per city": (Tainan, 31) (Taipei, 28) | (Tainan, 33) (Hualien, 27) | (Taipei, 30) (Tainan, 29). What does map output, what does reduce do? Why may one take the maximum already on the map machine? Is this also true for the *average*?
4. The computers of a building need 6 MW, the PUE is 1.3. Energy per year? Cost at \$0.10 per kWh? What does a PUE of 1.1 save?
5. A server needs 80 W idle and 240 W full. How much work per joule does it do at 25%, compared with 100%?
6. A server costs \$7,200 and lasts 60 months. No interest. It uses 200 W on average, PUE 1.25, \$0.08 per kWh, 730 hours per month. Cost per month? Share of electricity?
7. Which kind of simulator for: (a) Does my new instruction give right results? (b) Which replacement rule has fewer misses? (c) Does a larger window help? (d) Does a new device driver work with Linux? (e) Does the circuit meet its rules?
8. 100 windows, mean 2.0, standard deviation 0.8. Interval? How many windows for ±2%?
9. **Second requests under load.** A service runs at 80% load. Second requests are sent after the time that 90% need, and the first one is not canceled. (a) What is the load now, roughly? (b) With random choice, latency is proportional to 1 / (1 - load). What does that mean for all requests? (c) From which cause of slowness do second requests help, and from which not? Two examples each. (d) Improve the method in two ways.
10. **Two buildings.** Building A: PUE 1.1, servers 20% busy. Building B: PUE 1.5, servers 40% busy. The servers are equal: 100 W idle, 300 W full. (a) Electricity per unit of work, compared? (b) Servers are 55% of the cost at A and electricity 15%. What does B save in servers for the same work? (c) The operator of A advertises with its PUE. Write two sentences in reply.
11. **A paper to review.** "We simulate the first 100 million instructions of 8 of the 23 programs of the benchmark. Our prefetcher makes them 4% faster on average (2% to 9%) than a machine without a prefetcher." Name five objections, the most serious one first, and one experiment for each.
12. **A master that dies.** In MapReduce, the master is a single machine. (a) How likely is its failure compared with that of any of 2,000 workers, in a job of one hour, if each machine fails once a year? (b) The authors simply abort the job in this case. Is that reasonable? (c) Now the job takes two weeks. What do you change? Use the journal of Section 34.4. (d) After its restart, what must the master ask the workers?

<details><summary>Answers</summary>

1. 2,400 / 1,200 = 2. 25 Gbit/s.
2. 1 - 0.999^500 = 39%.
3. Map outputs (city, temperature), reduce takes the largest: Hualien 27, Tainan 33, Taipei 30. The maximum of maxima is the maximum, so fewer data travel. The average of averages is wrong if the numbers of values differ. Send (sum, count) instead.
4. 6 · 1.3 · 8,760 = 68,328 MWh, \$6.83 million. With 1.1: 57,816 MWh, saves \$1.05 million.
5. Power 80 + 0.25 · 160 = 120 W. 0.25 · 240 / 120 = 50%.
6. 120 + 0.2 · 1.25 · 730 · 0.08 = 120 + 14.60 = \$134.60. 11%.
7. (a) functional; (b) the cache alone, fed by a trace; (c) cycle-level; (d) full-system, functional is enough; (e) the circuit itself, and proofs (Chapter 26).
8. 1.96 · 0.8 / 10 = 0.157: 2.0 ± 0.16. For ±0.04: (1.96 · 0.8 / 0.04)² = 1,537.
9. (a) 10% more requests: 88%. (b) 1 / 0.2 = 5 becomes 1 / 0.12 = 8.3: all requests take 1.7 times as long. The remedy may be worse than the illness. (c) They help against independent causes: a pause for cleaning up memory, a busy neighbor, a slow disk. They do not help if the request itself is heavy or the whole service is overloaded. (d) Cancel the other copy as soon as one starts; send later (p95 to p99); limit the share; choose the second machine by its queue.
10. (a) A: 140 W · 1.1 / 0.2 = 770. B: 180 · 1.5 / 0.4 = 675. B needs 12% less per unit of work, despite its worse PUE. (b) Half of the servers: 27.5% of A's cost, and also a part of the building. (c) For example: "The PUE measures the building, not the work. Per search, your building needs more electricity and twice as many servers as one with a PUE of 1.5 that is better used."
11. (1) The first 100 million instructions are mostly the start: use samples over the whole program with warm caches. (2) The rival is a machine *without* a prefetcher: compare with the best known one of the same size. (3) 8 of 23 programs, no reason given: show all. (4) No intervals: 4% may be chance or an error of the model; compare in pairs. (5) No cost: storage, energy, additional memory traffic. Measure with limited bandwidth, and with several cores.
12. (a) Master: 1 / 8,760 = 0.011%. Any of 2,000 workers: 20%. (b) Yes: once in 8,760 such jobs one starts again. (c) 336 hours: 3.8% per job. Write each change of state (task finished, by whom) into a journal on several machines before it is used, and let a second machine take over. (d) Which of them are still alive, which outputs they still have, and what they are working on. Tasks without an answer are given out again. This does no harm, because tasks are repeatable.

</details>

If you missed question 1, go back to Section 47.1; 2 or 9: 47.2; 3 or 12: 47.3; 4, 5, 6, or 10: 47.4; 7 or 8: 47.5; 11: 47.6.

## Key terms

| Term | 中文 | Meaning |
|---|---|---|
| warehouse-scale computer | 倉儲級電腦 | a building of servers that run a few large services |
| request-level parallelism | 請求級平行 | independent requests at the same time |
| oversubscription | 超額訂閱 | servers can send more than the switch can pass on |
| fat tree | 胖樹 | a network of small switches with many equal ways |
| hedged request | 對沖請求 | a second request if the first one takes too long |
| shuffle | 資料重組 | each reduce task fetches its part from all map tasks |
| PUE | 能源使用效率 | power of the building / power of the computers |
| energy proportionality | 能源比例性 | power falls together with the work |
| CAPEX, OPEX | 資本支出、營運支出 | paid once, and paid all the time |
| trace-driven simulation | 追蹤驅動模擬 | simulation of a recorded list of instructions or events |
| full-system simulation | 全系統模擬 | simulation with devices and an operating system |
| confidence interval | 信賴區間 | a range that contains the truth in, for example, 95% of all cases |
| functional warming | 功能性暖機 | keeping caches and predictors up to date without counting cycles |
| validation | 驗證（模型） | comparing a model with a real machine |

## References

1. John L. Hennessy and David A. Patterson, *Computer Architecture: A Quantitative Approach*, 6th ed., Morgan Kaufmann, 2019. Chapter 6, "Warehouse-Scale Computers to Exploit Request-Level and Data-Level Parallelism", pp. 466–519. The latencies of 2013, the list of failures (Figure 6.1, p. 469), and Hamilton's example of the costs. Section 6.7, "Putting It All Together: A Google Warehouse-Scale Computer", pp. 503–514, describes Google's buildings.
2. Jeffrey Dean and Luiz André Barroso, "The Tail at Scale", *Communications of the ACM* 56(2), 2013, pp. 74–80. [doi:10.1145/2408776.2408794](https://doi.org/10.1145/2408776.2408794). Worth reading in full.
3. Jeffrey Dean and Sanjay Ghemawat, ["MapReduce: Simplified Data Processing on Large Clusters"](https://research.google/pubs/pub62/), *OSDI 2004*, pp. 137–150. Worth reading in full.
4. Peter H. Hochschild and others, "Cores that don't count", *HotOS 2021*, pp. 9–16. [doi:10.1145/3458336.3465297](https://doi.org/10.1145/3458336.3465297). Worth reading in full.
5. Luiz André Barroso and Urs Hölzle, "The Case for Energy-Proportional Computing", *IEEE Computer* 40(12), 2007, pp. 33–37. [doi:10.1109/mc.2007.443](https://doi.org/10.1109/mc.2007.443).
6. Svilen Kanev and others, "Profiling a warehouse-scale computer", *ISCA 2015*, pp. 158–169. [doi:10.1145/2749469.2750392](https://doi.org/10.1145/2749469.2750392).
7. Roland E. Wunderlich, Thomas F. Wenisch, Babak Falsafi, and James C. Hoe, "SMARTS: Accelerating Microarchitecture Simulation via Rigorous Statistical Sampling", *ISCA 2003*, pp. 84–95. [doi:10.1109/isca.2003.1206991](https://doi.org/10.1109/isca.2003.1206991). We read only its abstract.
8. Thomas F. Wenisch, Roland E. Wunderlich, Babak Falsafi, and James C. Hoe, "TurboSMARTS: Accurate Microarchitecture Simulation Sampling in Minutes", *SIGMETRICS 2005*, pp. 408–409. [doi:10.1145/1064212.1064278](https://doi.org/10.1145/1064212.1064278).
9. Timothy Sherwood, Erez Perelman, Greg Hamerly, and Brad Calder, "Automatically Characterizing Large Scale Program Behavior", *ASPLOS 2002*, pp. 45–57. [doi:10.1145/605397.605403](https://doi.org/10.1145/605397.605403).
10. Uptime Institute, ["Uptime Institute Global Data Center Survey 2025"](https://intelligence.uptimeinstitute.com/resource/uptime-institute-global-data-center-survey-2025), 2025. For the PUE.
11. Google, [the page on the efficiency of its data centers](https://datacenters.google/efficiency). For the PUE.
