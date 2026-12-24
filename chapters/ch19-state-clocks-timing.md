# Chapter 19. State, clocks, and timing

The circuits of Chapter 18 forget everything. Change an input, and the old result is gone. But a processor must remember: its registers, the address of the next instruction, the step it is working on. This chapter adds memory to circuits. With memory comes a new question. *When* does a circuit look at its inputs? A clock gives the answer, and the length of its cycle decides how fast a processor runs.

By the end of this chapter, you can:

- explain how a circuit stores a bit, and how a flip-flop differs from a latch;
- calculate the shortest clock period of a circuit, and check its hold times;
- design a state machine, from a sentence to gates;
- say what pipelining, retiming, and clock skew do to the speed of a clock;
- bring a signal from outside into a circuit, and estimate how often this fails;
- connect two blocks with a *valid* and a *ready* signal, without losing a value and without a deadlock.

You need Chapter 18. The Verilog lines in this chapter are explained as they appear. Chapter 20 teaches the language.

## 19.1 Circuits that remember

### The way back

A circuit remembers if its output leads back to one of its inputs. Take a multiplexer. Its output *Q* goes back to its input 0, and the data *D* arrives at input 1. The clock selects.

<figure>
<img src="../figures/fig19-1.svg" width="600" alt="Left: a latch made of a multiplexer whose output leads back to its input 0. The data is input 1, and the clock selects. Right: a flip-flop made of two such latches in a row. The first is open while the clock is 0, the second while it is 1.">
<figcaption><b>Figure 19.1</b> A latch and a flip-flop. The latch keeps its value because its output leads back to its input.</figcaption>
</figure>

While the clock is 1, *Q* follows *D*. While it is 0, the multiplexer chooses its own output. So *Q* holds itself, for as long as there is power. This circuit is a **D latch**.

One warning, if you build it from the gates of Section 18.3. When the clock falls, the AND gate for *D* closes at once, but the AND gate for *Q* opens one inverter later. For a moment both are 0, and a stored 1 can get lost. Here a glitch does harm, because the circuit looks at its own output. The cure is one more gate, *D* AND *Q*, into the same OR. It keeps the output at 1 during the change. Factories sell finished latches in which this is solved.

### Why a latch is not enough

Suppose a register should count up. Its output goes through an adder, + 1, and back to its own input. With latches, this fails. While the clock is 1, the latch is open. The new value runs through it, through the adder, and arrives as input again, still in the same cycle. The register counts on and on until the clock closes the latch, and nobody knows how far it got.

We need a register that looks at its input only at one moment. Two latches in a row do this. The first is open while the clock is 0, the second while it is 1. They are never open together, so no value can run through both. What the first latch holds when the clock *rises* appears at the output. This is a **flip-flop**, and the moment is called the **rising edge**.

<figure>
<img src="../figures/fig19-2.svg" width="600" alt="Waveforms over 40 nanoseconds. The clock rises at 5, 15, 25, and 35. The input changes seven times. The output of the latch follows the input while the clock is 1. The output of the flip-flop changes only at 5 and 15.">
<figcaption><b>Figure 19.2</b> The same input for a latch and a flip-flop, from a simulation with Icarus Verilog. The hatched part is unknown, because nothing has been stored yet.</figcaption>
</figure>

Between 5 and 10 ns, the latch copies each change of the input. The flip-flop takes the 1 it sees at 5 ns and keeps it until the next rising edge, at 15 ns. The short pulse at 8 ns never reaches its output.

### Registers

A **register** of 32 bits is 32 flip-flops with one clock. Most registers need two more inputs. **Reset** puts a known value in, because after power-on each flip-flop holds a random bit. **Enable** says whether the register should take a new value in this cycle. In Verilog:

```verilog
module register32(input clk, reset, enable, input [31:0] d, output reg [31:0] q);
  always @(posedge clk)
    if (reset) q <= 0;
    else if (enable) q <= d;
endmodule
```

Read `always @(posedge clk)` as "at each rising edge". The sign `<=` means that all registers of the circuit take their new values together, calculated from the old ones.

This reset works only at an edge. Many chips use one that works at once, even without a clock, an *asynchronous* reset. Its end is the dangerous moment. If it ends close to an edge, some flip-flops start one cycle earlier than others. So its end must be brought to the clock first, in the way of Section 19.5.

This is the picture for the rest of the book. A circuit is a set of registers with combinational logic between them. At each edge, all registers move together to their next values. Between the edges, the logic calculates. Nobody cares about the glitches of Section 18.7 as long as every signal is quiet before the next edge.

### Check yourself

1. In Figure 19.2, *D* rises at 17 ns and falls at 23 ns. Why does the flip-flop not show this?
2. A register has an enable input. Someone proposes to build it with an AND gate in front of the clock: clock AND enable. What could go wrong if *enable* changes while the clock is 1?

<details><summary>Answers</summary>

1. There is no rising edge between 17 and 23 ns. The edges are at 15 and 25 ns, and *D* is 0 at both.
2. The AND gate then makes an additional edge or a very short pulse. Some flip-flops take a value, and others do not. Section 19.4 shows how it is done safely.

</details>

## 19.2 The length of a cycle

### Setup, hold, and clock to output

A flip-flop is made of gates, and gates take time. Its data sheet lists three numbers:

- The **setup time**: how long *before* the edge the input must be stable. The value must have settled in the first latch.
- The **hold time**: how long *after* the edge the input must stay stable. The first latch needs a moment to close.
- **Clock to output**: how long after the edge the new value appears.

We use one example for the whole chapter: setup 50 ps, hold 30 ps, and clock to output at most 60 ps and at least 40 ps. These are round numbers for the example, not those of a product.

### The setup condition

A value starts at one flip-flop, passes some logic, and must arrive at the next flip-flop in time for the next edge.

<figure>
<img src="../figures/fig19-3.svg" width="600" alt="Top: two flip-flops with logic between them, on one clock. Below, a time axis: clock to output 60 picoseconds, logic up to 330, setup 50, together one period of 440. The earliest new value arrives after 40 picoseconds, and the input must be stable for 30 after the edge.">
<figcaption><b>Figure 19.3</b> One cycle, to scale. The period must cover all three parts. The hold condition is about the first moments after the same edge.</figcaption>
</figure>

$$
T \ge t_{\text{clock to output}} + t_{\text{logic}} + t_{\text{setup}}
$$

The logic time is that of the longest way between any two flip-flops, the **critical path**. In the figure, *T* is at least 60 + 330 + 50 = 440 ps. That is a clock of 2.27 GHz.

Now use the adders of Section 18.4, with 15 ps for each level. The ripple adder has 65 levels, 975 ps. The prefix adder has 12, so 180 ps.

**Table 19.1** A 32-bit adder between two registers.

| adder | logic | period | clock |
|---|---|---|---|
| ripple | 975 ps | 1,085 ps | 0.92 GHz |
| prefix | 180 ps | 290 ps | 3.45 GHz |

The adder became 5.4 times as fast, but the clock only 3.7 times. The flip-flops take 110 ps in every cycle, whatever we do between them. This is Amdahl's law (Section 1.6) again.

### The hold condition

The second condition is easy to forget. At an edge, F1 takes a new value, and F2 takes the old value of F1. If the new value runs to F2 too fast, it destroys the old one before F2 has taken it. So the *earliest* change must come after the hold time:

$$
t_{\text{earliest clock to output}} + t_{\text{shortest logic}} \ge t_{\text{hold}}
$$

With a direct wire from F1 to F2, we have 40 + 0 ≥ 30. There are 10 ps to spare. This rest is called the **slack**. Setup has a slack too: the period minus the time that is needed.

Look at the hold condition once more. The period *T* does not appear in it. A chip that breaks the setup condition still works with a slower clock, and it may be sold as a slower model. A chip that breaks the hold condition fails at *every* clock speed. The repair is more delay in the short path, or less difference between the clocks of the two flip-flops (Section 19.4). Both must happen before the chip is made. So after the layout, tools add thousands of *buffers*, gates that only pass their input on, just to slow down short paths.

### Check yourself

1. A path has 20 levels of 15 ps. Which period is needed, with the flip-flops of this chapter?
2. A shift register consists of flip-flops connected directly. Which of the two conditions is in danger?

<details><summary>Answers</summary>

1. 60 + 300 + 50 = 410 ps.
2. Hold. There is no logic that would delay the new value.

</details>

## 19.3 State machines

### From a sentence to a table

A **finite state machine** has a register with its state, logic that calculates the next state from the state and the inputs, and logic for the outputs. Many C programs that read text character by character are state machines too: a variable says what they have seen so far.

Here is a task: a stream of bits arrives, one per cycle. Report each time the last four bits were 1011. The machine cannot store the whole stream. What must it remember? Only how much of the pattern it has seen: the longest end of the stream that is a beginning of 1011. That gives five states.

<figure>
<img src="../figures/fig19-4.svg" width="600" alt="Five states in a row: nothing, 1, 10, 101, 1011. Arrows for a correct next bit lead to the right. A 1 in state 1 stays there. Wrong bits lead back: from 10 with 0 to nothing, from 101 with 0 to 10, from 1011 with 1 to 1 and with 0 to 10.">
<figcaption><b>Figure 19.4</b> The states of the detector for 1011. Black arrows extend the match. The state 1011 sets the output.</figcaption>
</figure>

The arrows back need care. In the state 101, a 0 arrives. The stream ends in 1010. We do not start again from nothing, because its last two bits, 10, are a beginning of the pattern. For the same reason, after 1011 a 0 leads to 10. So the machine also finds patterns that overlap, such as the two in 1011011.

**Table 19.2** The same machine as a table. The states are numbered from 0.

| state | seen | next, in = 0 | next, in = 1 | found |
|---|---|---|---|---|
| 0 | nothing | 0 | 1 | 0 |
| 1 | 1 | 2 | 1 | 0 |
| 2 | 10 | 0 | 3 | 0 |
| 3 | 101 | 2 | 4 | 0 |
| 4 | 1011 | 2 | 1 | 1 |

### From a table to gates

Now choose bits for the states, the **encoding**. The number in binary needs three flip-flops, $s_2 s_1 s_0$. Each next bit is a function of $s_2$, $s_1$, $s_0$, and the input *a*. The states 5, 6, and 7 never occur, so they are don't cares (Section 18.2). Maps give:

- next $s_2 = s_1 s_0 a$
- next $s_1 = s_0 \bar a + s_1 \bar s_0 a + s_2 \bar a$
- next $s_0 = \bar s_1 a + \bar s_0 a$
- found $= s_2$

Built directly, that takes 14 gates with two inputs, and three flip-flops.

Another encoding gives each state its own flip-flop. Exactly one of them is 1. This is called **one-hot**. Now each next bit is just the OR of the arrows that lead to a state:

- next $h_0 = \bar a (h_0 + h_2)$
- next $h_1 = a (h_0 + h_1 + h_4)$
- next $h_2 = \bar a (h_1 + h_3 + h_4)$
- next $h_3 = a h_2$, and next $h_4 = a h_3$

Built directly, that takes 11 gates and five flip-flops. Do not read too much into 14 and 11. If gates are shared cleverly, the binary machine needs only 9, and the one-hot machine 10. The real gain of one-hot is that each next bit has short, simple logic, since no state must be decoded. For large machines, that is often faster. In an FPGA, where every small table comes with a flip-flop anyway, tools often choose it.

### States that cannot happen

Three flip-flops have eight patterns, and we use five. What if the machine lands in pattern 6 anyway, through a disturbance or a missing reset? With the equations above, 6 leads to 2 or 3. The machine comes back to its normal states, by luck. The one-hot machine is worse off. If all five bits are 0, every next bit is 0 as well. It stays there forever.

So always ask three questions about a state machine. Does reset lead to the start state from every pattern? Where does each unused pattern lead? And can the machine get stuck? In a car or a satellite, a rule usually says that unused patterns must lead to a safe state. Tools can check this. A machine with *n* flip-flops has $2^n$ patterns, and a program can follow all arrows from the start state and mark what it reaches. This is a breadth-first search, and it is the simplest form of **model checking**. The trouble is the size: 100 flip-flops have more patterns than one could ever visit. Real tools therefore work with formulas for whole *sets* of states, or use the SAT solvers of Section 18.6 to look a limited number of cycles ahead.

### Moore and Mealy

In our machine, the output depends only on the state. That is a **Moore machine**. In a **Mealy machine**, the output may also depend on the inputs of the same cycle. The detector then needs only four states: in state 101, if the input is 1, report it at once. It answers one cycle earlier. Figure 19.5 shows the difference.

<figure>
<img src="../figures/fig19-5.svg" width="680" alt="Two block diagrams. In both, the input and the state go to the logic for the next state, a register stores it, and the state goes to the logic for the output. In the Mealy machine, a colored wire also leads from the input directly to the output logic, without a register.">
<figcaption><b>Figure 19.5</b> The two kinds of state machines. The boxes without color are combinational logic. In the Mealy machine, the input reaches the output in the same cycle.</figcaption>
</figure>

The price is the timing. The output now arrives late in the cycle, because it waits for the input. If this input comes through the logic of another machine, both delays add up. If the other machine in turn waits for our output, the circuit has a loop without a register: a **combinational loop**. It may swing forever or stop at a wrong value. Large designs therefore often demand that the outputs of each block come directly from registers.

### Check yourself

1. The stream is 1 0 1 1 0 1 1. Follow the states of Table 19.2. When is *found* equal to 1?
2. A machine has 40 states. How many flip-flops do the two encodings need?

<details><summary>Answers</summary>

1. The states are 1, 2, 3, 4, 2, 3, 4. *Found* is 1 after the fourth and after the seventh bit.
2. Binary: 6, since $2^5 = 32 < 40 \le 64$. One-hot: 40.

</details>

## 19.4 Faster clocks

### More registers

Cut the critical path with a register in the middle, and each half has less to do. This is **pipelining**. If the logic of *L* picoseconds can be cut into *n* equal parts, then

$$
T = 110\ \text{ps} + \frac{L}{n}
$$

**Table 19.3** The ripple adder with 975 ps, cut into equal parts.

| parts | period | clock | time for one addition |
|---|---|---|---|
| 1 | 1,085 ps | 0.92 GHz | 1,085 ps |
| 2 | 598 ps | 1.67 GHz | 1,195 ps |
| 4 | 354 ps | 2.83 GHz | 1,415 ps |
| 8 | 232 ps | 4.31 GHz | 1,855 ps |
| 16 | 171 ps | 5.85 GHz | 2,735 ps |

A new addition can start in every cycle, so the throughput grows. But each single addition takes *longer* (Figure 19.6). And the gain shrinks: from 8 to 16 parts, the clock becomes only 1.36 times as fast, while the flip-flops double. Each of them costs area, and power in every cycle. Chapter 22 builds a processor this way. There, a second price appears: the next instruction may need a result that is not finished yet.

<figure>
<img src="../figures/fig19-6.svg" width="680" alt="The time of one addition for 1, 2, 4, 8, and 16 parts, to scale. Every part has a piece of the 975 picoseconds of logic and 110 picoseconds for the flip-flop. The totals are 1085, 1195, 1415, 1855, and 2735 picoseconds, while the period falls from 1085 to 171.">
<figcaption><b>Figure 19.6</b> One addition through the adder of Table 19.3, to scale. The logic stays the same, but each part adds the time of a flip-flop.</figcaption>
</figure>

### Moving registers

Often a circuit has enough registers, but in the wrong places. One path takes 600 ps and the next 200. Move the register across some gates, and both take 400. The circuit does the same as before, seen from outside. This is **retiming**.

Charles Leiserson and James Saxe showed in 1991 that one can find the *best* places by an algorithm. They draw the circuit as a graph with the delays at the nodes and the number of registers at the edges. Around each loop, the number of registers must stay the same. In their small example, the period falls from 24 to 13 units. The total number of registers grows from 4 to 5, because a register that moves across a gate with two outputs becomes two. So retiming can cost area. For a graph with *V* nodes and *E* edges, the time is $O(VE \log V)$. The rule about loops also shows a limit. If a loop has a delay of 800 ps and only one register, no moving of registers can make the period shorter than that. You can only make the logic in the loop faster, or change what the circuit does. Remember this for Chapter 22: the loops of a processor decide its clock.

Tools do retiming today, but designers sometimes forbid it. After it, a register no longer holds the value that its name promises, which makes errors harder to find.

### Skew

The clock must reach every flip-flop. On a real chip, it does not arrive everywhere at the same moment. The difference is the **skew**. Let the clock arrive at F2 later than at F1 by the time *s*. Then the path has more time, and the setup condition becomes $T \ge 440 - s$. But the hold condition becomes worse: the old value must stay stable longer.

$$
40\ \text{ps} + t_{\text{shortest logic}} \ge 30\ \text{ps} + s
$$

With a direct wire, 10 ps of skew are the limit. Figure 19.7 shows what happens with 30. Designers do use skew on purpose, to lend time to a slow path from its faster neighbor. But random skew only hurts, because it must be subtracted on both sides. So the clock gets the best network on the chip, a tree or a grid of strong buffers.

<figure>
<img src="../figures/fig19-7.svg" width="680" alt="The input of F2 after an edge at F1, with a direct wire. The old value ends after 40 picoseconds. Without skew, F2 needs it from 0 to 30: 10 picoseconds to spare. With a skew of 30, the edge arrives at F2 after 30 picoseconds, and F2 needs the old value until 60. But the new value comes at 40, so the hold condition is broken.">
<figcaption><b>Figure 19.7</b> The input of F2 behind a direct wire, to scale. With a skew of 30 ps, the new value arrives while F2 still needs the old one.</figcaption>
</figure>

This network changes in *every* cycle, and it is large. In the Alpha 21264, a fast processor of 1998, the global clock network was estimated at 32% of the chip's power. The answer is **clock gating**: switch the clock off for registers that do not change. Now recall the question of Section 19.1. A plain AND gate can cut a clock pulse in two. So the *enable* signal first goes through a latch that is open only while the clock is 0. It can then change only while the AND gate blocks anyway (Figure 19.8). Tools insert such cells automatically wherever they find a register with enable.

<figure>
<img src="../figures/fig19-8.svg" width="680" alt="Waveforms of clock and enable. Enable rises and falls while the clock is 1. Clock AND enable then has a very short pulse at the start and a cut pulse at the end. If enable first goes through a latch that is open while the clock is 0, the latch changes only while the clock is 0, and the gated clock has two complete pulses.">
<figcaption><b>Figure 19.8</b> Clock gating with a plain AND gate, and with a latch before it. The enable signal changes at bad moments, while the clock is 1.</figcaption>
</figure>

### Who checks all this?

A chip has millions of paths. **Static timing analysis** checks them without any test input. For each gate, it calculates the latest and the earliest arrival from those of its inputs, one pass from register to register. You write a small version in the lab. The result is a list of slacks, the worst first. Designers fix the top of the list, run it again, and so on for months.

Such an analysis is safe, but sometimes too careful. It includes paths that no input can ever use. The designer may declare such a **false path**, and one wrong declaration hides a real error.

Moreover, transistors are not all alike. They are slower when hot or at a low voltage, and differ from chip to chip. So the analysis is repeated for many **corners**: slow transistors, low voltage, high temperature for setup, and fast ones for hold. After production, each chip is measured. The faster ones are sold at a higher clock and a higher price, a practice called **binning**. Setting a higher clock than the label allows, *overclocking*, uses up the safety distance. It works until a hot day and a rare path come together.

### Check yourself

1. In Table 19.3, why does the time for one addition grow?
2. A path breaks the hold condition by 5 ps. A colleague proposes to lower the clock from 3 to 2 GHz. What do you answer?

<details><summary>Answers</summary>

1. Each additional register adds clock to output and setup, 110 ps, and the logic stays the same.
2. It does not help. The hold condition does not contain the period. The short path needs more delay, or the skew must become smaller.

</details>

## 19.5 Signals from outside

### A flip-flop that cannot decide

Somebody presses a button. The signal does not know our clock, and sooner or later it changes exactly at an edge. The setup or the hold condition is broken. What does the flip-flop do?

Usually it takes the old or the new value, and either is fine. But if the change comes at the worst moment, the voltage inside the latch is almost exactly in the middle between 0 and 1. Think of a ball on top of a hill. It will roll down on one side, but nobody can say when. This state is called **metastable**.

The voltage moves away from the middle exponentially. In our example, the distance from the middle grows by a factor *e* in each 20 ps.

<figure>
<img src="../figures/fig19-9.svg" width="600" alt="Voltage over time for flip-flops that start close to the middle. Starting 0.1 volts away, the output is decided after 32 picoseconds, 0.01 volts after 78, 0.001 volts after 124, and 0.0001 volts after 170.">
<figcaption><b>Figure 19.9</b> The closer to the middle a flip-flop starts, the longer it takes to decide. Each factor of 10 costs 46 ps more.</figcaption>
</figure>

There is no upper limit for this time, only a probability. In a simulation of this chapter's simple model with 20 million random changes and a clock period of 1,000 ps, one change in 33 hit the critical window of 30 ps. After 40 ps, one in 246 was still undecided, and after 100 ps, one in about 5,000. Each 20 ps divide the number by *e*, about 2.7.

### The mean time between failures

If you wait for a time *t* before you use the value, then the **mean time between failures** is

$$
\text{MTBF} = \frac{e^{t/\tau}}{W \cdot f_{\text{clock}} \cdot f_{\text{data}}}
$$

*W* is the critical window, and τ says how fast the flip-flop decides. Both belong to the technology. Real values must be measured, and they become much worse at a low voltage. $f_{\text{data}}$ is how often the input changes. For *W* = 30 ps, τ = 20 ps, a clock of 1 GHz, and ten million changes per second:

**Table 19.4** Waiting makes the difference.

| waiting time | mean time between failures |
|---|---|
| 200 ps | 0.07 seconds |
| 500 ps | 2.8 days |
| 1,000 ps | 550 million years |

The numbers sound absurd, but the exponent is real. That is why the usual solution is so simple. The **two-flip-flop synchronizer** sends the signal through two flip-flops in a row, with nothing between them (Figure 19.10). The first one may become metastable. It then has almost a whole cycle to decide: the period minus the setup time of the second one. At 1 GHz, that is 1,000 - 50 = 950 ps, and the MTBF is 45 million years. The missing 50 ps cost a factor of $e^{2.5}$, about 12. (Some engineers also subtract the clock to output time, to be careful.)

<figure>
<img src="../figures/fig19-10.svg" width="680" alt="Above: a flip-flop on clock A sends its value across the border to two flip-flops on clock B in a row, with nothing between them. Below: the input changes exactly at an edge of clock B. The first flip-flop is undecided for a while and has 950 picoseconds to decide, the period of 1000 minus the setup time of 50. The second one takes the clean value at the next edge.">
<figcaption><b>Figure 19.10</b> The two-flip-flop synchronizer at 1 GHz. In the hatched part, the first flip-flop is undecided. It may take up to 950 ps, and the second one still gets a clean value.</figcaption>
</figure>

Do not be too impressed by 45 million years. If a chip has 1,000 such signals and you sell ten million chips, you have $10^{10}$ of them. Then one fails somewhere about every 1.6 days. And with a clock of 2 GHz, only 500 - 50 = 450 ps are left: the MTBF falls to 2.7 hours. So fast or safe designs use three flip-flops.

### Four classic mistakes

- **Synchronizing the same signal twice.** Two synchronizers for one button may decide differently for one cycle. One part of the circuit then sees the button pressed, and the other does not. Synchronize in one place, and distribute the result.
- **A pulse that is too short.** If a signal is 1 for less than one cycle of the receiving clock, it can fall between two edges. Hold it until the other side answers.
- **Logic in front of the synchronizer.** The output of gates can glitch while its inputs change (Section 18.7). The other clock may catch such a glitch as if it were a real change. So a signal must come directly from a flip-flop when it crosses.
- **Synchronizing a number bit by bit.** This is the most common one, and it deserves a closer look.

### Values across clocks

If values are rare, there is a simple way. The sender puts the value into a register and keeps it there. Then it changes a single signal, *request*, which goes through a synchronizer. When the receiver sees the change, the value has been stable for a long time, and it can take all bits at once. It answers with a second signal, *acknowledge*, through a synchronizer in the other direction. Only then may the sender change the value. This is safe but slow: each value takes several cycles of both clocks.

For many values, the two sides need a queue between them, and both must know how far the other one is. So a counter has to cross.

The counter goes from 3 to 4, in binary from 011 to 100. All three bits change. If the other clock looks in this moment, some bits may be new and some old, and it can see *any* number from 0 to 7. Two flip-flops per bit do not help. Each bit is then a clean 0 or 1, but together they are nonsense.

In a **Gray code**, neighboring numbers differ in exactly one bit:

**Table 19.5** Three bits, binary and Gray.

| number | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|---|
| binary | 000 | 001 | 010 | 011 | 100 | 101 | 110 | 111 |
| Gray | 000 | 001 | 011 | 010 | 110 | 111 | 101 | 100 |

In C, the conversion is one line:

```c
static unsigned to_gray(unsigned x) { return x ^ x >> 1; }
```

From 3 to 4, only one bit changes, as Figure 19.11 shows. If the other side looks at that moment, it sees 3 or 4, and both are true enough. We simulated a 4-bit counter whose wires are up to 99 ps unequal, read at random moments. In binary, 2.2% of the readings were numbers that the counter never had at that time. With the Gray code, there was none in ten million.

<figure>
<img src="../figures/fig19-11.svg" width="680" alt="Three wires that arrive after 10, 40, and 80 picoseconds. In binary, 011 becomes 100: a reader sees 3, then 010 which is 2, then 000 which is 0, and then 4. In Gray code, 010 becomes 110: only one wire changes, and a reader sees 3 and then 4.">
<figcaption><b>Figure 19.11</b> The step from 3 to 4, if the three wires need 10, 40, and 80 ps. In binary, the other clock can catch two numbers that were never there.</figcaption>
</figure>

This is the heart of the **asynchronous FIFO** (first in, first out), the usual bridge for data between two clocks. The writer puts values into a small memory and counts its position. The reader takes them out and counts its own. Only the two counters cross the border, in Gray code, each from a register and through a synchronizer. They arrive late, by two or three cycles. That is safe. The writer sees an old position of the reader, so it may believe that the FIFO is full although a place has just become free. It waits a little too long, but it never overwrites anything. The reader has the mirror case: it may believe that the FIFO is empty although a value has just arrived.

The pointers have one bit more than the address, so that full and empty look different (Section 19.6 explains this trick). The FIFO is empty if both Gray pointers are equal. It is full if they differ in exactly the two highest bits. For four places, 0 is 000 and 4 is 110, as in Figure 19.12. The number of places must be a power of two, or the step from the last number back to 0 changes more than one bit. The design is described in a paper by Clifford Cummings from 2002, which many engineers have used as a pattern.

<figure>
<img src="../figures/fig19-12.svg" width="680" alt="On the left the writer on clock A, on the right the reader on clock B, between them a memory with four places. Place 0 has just been read, and places 1 to 3 hold values. The write pointer 4, Gray 110, goes through two flip-flops to the reader, which still sees 3. The read pointer 1, Gray 001, goes through two flip-flops to the writer, which still sees 0 and believes that the FIFO is full.">
<figcaption><b>Figure 19.12</b> An asynchronous FIFO with four places. Four values were written and one was read, but each side sees an old pointer of the other. Both errors are on the safe side.</figcaption>
</figure>

There is one trap in it. The Gray code protects only if the bits do not arrive more than one step apart. If the wires differ by more than one period of the clock that does the counting, two steps can mix again. So the timing analysis, which usually ignores paths between different clocks, must be told to check this one.

### Check yourself

1. Why does a third flip-flop help so much?
2. Why does a synchronizer not guarantee that a button press is seen in the same cycle by two different chips?

<details><summary>Answers</summary>

1. It adds almost one more period of waiting time, and the MTBF grows exponentially with it. In our example, each additional nanosecond multiplies it by $e^{50}$, about $5 \times 10^{21}$.
2. It guarantees a clean 0 or 1, not which one. If the change comes close to an edge, one chip may see it one cycle later than the other.

</details>

## 19.6 Agreement between blocks

### Valid and ready

Large circuits consist of blocks that work at different speeds. A cache answers after 4 cycles or after 200. So the blocks must agree on when a value is passed. The usual way needs two signals:

- The sender sets **valid** when it offers a value.
- The receiver sets **ready** when it is able to take one.

The value is passed at each rising edge at which *both* are 1. That is all. Figure 19.13 shows six cycles. Arm's bus AXI, which connects the parts of most phone chips, works this way, and so do the ready-valid interfaces that many hardware libraries offer.

<figure>
<img src="../figures/fig19-13.svg" width="680" alt="Six cycles. In cycle 1, ready is 1 but nothing is offered. In cycle 2, A is offered, but ready is 0, so A stays. In cycle 3, both are 1 and A is passed at the edge at its end. B is passed after cycle 4. In cycle 5, nothing is offered. C is passed after cycle 6.">
<figcaption><b>Figure 19.13</b> Three values, A, B, and C. A colored line is an edge at which <code>valid</code> and <code>ready</code> are both 1. In cycle 2, the receiver is not ready, so the sender keeps A on the wires.</figcaption>
</figure>

Two rules make it safe. First, once *valid* is 1, it stays 1, with the same value, until the value is passed. Second, the sender must not wait for *ready* before it sets *valid*. The receiver may wait for *valid*. Why this difference? If both were allowed to wait for the other, both would wait forever. This is a **deadlock**, the same as with two people at a door who both say "after you".

### A buffer between them

Between two blocks, one often puts a **FIFO**, first in, first out: a few places in a ring, a pointer to the oldest value, and one to the next free place. If the pointers are equal, is it empty or full? Both look the same. The usual trick is one more bit. For four places, let the pointers count from 0 to 7. If they are equal, the FIFO is empty. If they differ by exactly 4, it is full.

How many places are needed? Let the sender and the receiver each be able to act in a cycle with some probability, and let the FIFO decide about *ready* and *valid* only with its state.

**Table 19.6** Values per cycle through a FIFO, from a simulation with four million cycles.

| places | both always able | each 80% | each 50% |
|---|---|---|---|
| 1 | 0.50 | 0.44 | 0.30 |
| 2 | 1.00 | 0.70 | 0.40 |
| 4 | 1.00 | 0.76 | 0.44 |
| 8 | 1.00 | 0.78 | 0.47 |
| 16 | 1.00 | 0.79 | 0.48 |

Look at the first line. With one place, only every second cycle passes a value, even if both sides are always able. When the place is full, *ready* is 0, although the value is just leaving. One could calculate *ready* from the receiver's *ready* in the same cycle. Then one place is enough, but the signal runs backward through a whole chain of blocks without a register. In a long chain, this becomes the critical path. The clean solution is two places, called a **skid buffer**. It costs a second register, and both directions are cut by registers.

The other lines show that a FIFO smooths *variations*. It cannot make anything faster on average. If the receiver takes 50% and the sender offers 80%, every FIFO is full after a while, no matter how large. Then *ready* becomes 0, and the sender must wait. This is called **backpressure**, and it is wanted. A design without it loses data. Chapter 41 returns to this with threads, and Chapter 47 with whole machines.

### Bugs that remain

How well does all this work in practice? A survey has asked chip teams about it for more than twenty years. In 2024, only 14% of the projects had a first chip that could be sold as it was. That was the lowest number so far. The survey is made for a company that sells tools for checking designs, and teams answer about themselves. But the direction fits what others report. Making a new version costs months and often millions. In the 2022 edition, the average project had about as many engineers who check designs as engineers who write them. For processors, there can be five times as many. And the subjects of this chapter, clocks, resets, and agreements between blocks, have tools of their own.

### Check yourself

1. In one cycle, *valid* is 1 and *ready* is 0. In the next cycle, the sender has a more important value and puts it on the wires instead. What is wrong?
2. A FIFO with 8 places uses pointers with 4 bits. The write pointer is 3, and the read pointer is 13. How many values are inside?

<details><summary>Answers</summary>

1. It breaks the first rule. The receiver may already have started to use the first value, for example to decide about *ready*.
2. (3 - 13) mod 16 = 6.

</details>

## Summary

- A circuit remembers if its output leads back to its input. A latch is open for half of the cycle. A flip-flop takes its input only at the edge.
- The period must cover clock to output, the critical path, and setup. The hold condition does not contain the period, so a slower clock never repairs it.
- A state machine consists of a register and two pieces of logic. Ask where unused patterns lead.
- Pipelining raises the throughput and makes each single operation slower. Retiming moves registers. A loop limits both.
- Signals from another clock go through at least two flip-flops, in one place. Numbers cross in Gray code or in an asynchronous FIFO.
- With *valid* and *ready*, a value is passed when both are 1. The sender never waits for *ready*.

This chapter leaves out the SR latch, two NOR gates that store a bit without a clock, circuits with latches and two clocks, which can lend time from one stage to the next, circuits without any clock, and methods that find the smallest number of states.

## Lab 19. A detector, a timing analyzer, and a FIFO

The files are in [lab-19.zip](https://leorium.com/arch/downloads/lab-19.zip). It uses the gates of Lab 18. Read `lab.h`, write in `lab.c`, and run the tests with `sh run.sh`. The starter passes 1 of 17 checks, because it always goes to state 0.

1. **Predictions.** Answer the five questions in `predict.h`.
2. **The detector.** Build the next-state logic of a Moore machine that finds 1101, from gates. You have three flip-flops, 24 gates, and 6 levels. It must also recover if it starts in any of the eight patterns. Draw the states first.
3. **The timing analyzer.** Calculate the shortest period and the smallest hold slack of a circuit that is given as a list of parts.
4. **Gray code.** Write the way back, from Gray to binary.
5. **The FIFO.** Four places, with *valid* and *ready*. The function `fifo_clock` returns the state after the next edge, calculated only from the state before.

<details><summary>Hints</summary>

- Part 2: draw the forward arrows for 1, 1, 0, 1 first. Then find the arrows back. What is the longest beginning of 1101 at the end of 111?
- Part 3: a flip-flop starts a path at its skew plus clock to output. It ends a path at its own skew, one period later.
- Part 4: bit *k* of the result is the XOR of all bits of *g* from *k* upward. Shifts by 16, 8, 4, 2, and 1 do it in five steps.
- Part 5: decide about both sides first, with the old state. Then change.

</details>

## Quiz 19

Allow 70 minutes, on paper, without a computer. Use the flip-flop of this chapter: setup 50 ps, hold 30 ps, clock to output 40 to 60 ps. Questions 9 to 12 are of the kind that a graduate course asks.

1. What does a D latch do while its clock is 1, and what while it is 0? What does a flip-flop do?

2. Between two registers there are three paths with 100, 240, and 190 ps. What is the highest clock rate?

3. The clock arrives at the second register 30 ps later than at the first. (a) How does the shortest period of question 2 change? (b) What does the shortest path need?

4. Draw the states of a Moore machine whose output is 1 if the number of 1s so far is a multiple of 3. How many flip-flops do you need?

5. A machine with six states is encoded one-hot. Name one advantage and one danger.

6. A logic block of 800 ps is cut into four equal parts by registers. Calculate the clock rate and the time for one operation, before and after.

7. A synchronizer has an MTBF of 10 years. How does it change if (a) the input changes twice as often, (b) the waiting time grows by 60 ps? τ is 20 ps.

8. A block sets *valid* only after it sees *ready*. Its partner sets *ready* only after it sees *valid*. What happens, and who breaks the rule?

9. A loop in a processor contains one register, a multiplexer of 45 ps, an ALU of 435 ps, and a wire of 60 ps. (a) What is the shortest period? (b) A colleague adds a register in the middle of the ALU. The clock could now run at 390 ps. What happens to a program in which each instruction needs the result of the one before? (c) Which kind of program gains, and how much at most?

10. A company makes one processor with a critical path that varies from chip to chip. 20% reach 4.0 GHz, 50% reach 3.6, 25% reach 3.0, and the rest is slower. (a) They sell at 4.0, 3.6, and 3.0 GHz for 500, 300, and 200 dollars. What is the average income per chip made? (b) Most buyers want the cheap model. What will the company do, and what does this mean for someone who buys a cheap chip and overclocks it? (c) In the lab, 1% of the chips fail at every clock rate, with wrong values in shift registers. What do you suspect, and what does it cost to repair?

11. A sensor with its own clock delivers 12-bit values to a chip with a clock of 1 GHz. A student sends all 12 bits through two flip-flops each. (a) Explain the error. (b) Would a Gray code for the sensor values help? (c) Give two correct solutions, and compare how many values per second they can pass. (d) Simulations never showed the error. Why?

12. A chain of 20 blocks passes values with *valid* and *ready*. Each block has one register for the value. *ready* is calculated in the same cycle from the *ready* of the next block, with 2 levels of 15 ps in each block. (a) How long is the path of *ready*? Which clock rate does that allow? (b) What happens to the throughput if *ready* depends only on the block's own register? (c) How do you get 2.5 GHz *and* one value per cycle? What does it cost in flip-flops for 64-bit values?

<details><summary>Answers</summary>

1. While the clock is 1, the output follows the input. While it is 0, the output keeps its value. A flip-flop takes the input at the rising edge and keeps it until the next one.

2. 60 + 240 + 50 = 350 ps, so 2.86 GHz.

3. (a) It falls to 320 ps, 3.125 GHz. (b) 40 + *x* ≥ 30 + 30, so the shortest path needs at least 20 ps of logic.

4. Three states in a ring: remainder 0, 1, 2. A 1 leads to the next state, a 0 stays. The output is 1 in state 0, which is also the start. Two flip-flops, or three with one-hot.

5. The logic for the next state is small and fast. But 58 of the 64 patterns are illegal, and the machine may never leave them, for example all zeros.

6. Before: 910 ps, 1.10 GHz, 910 ps per operation. After: 200 + 110 = 310 ps, 3.23 GHz, and 4 × 310 = 1,240 ps per operation.

7. (a) 5 years. (b) A factor of $e^3 \approx 20$: about 200 years.

8. Both wait forever. The sender breaks the rule: it must not wait for *ready*.

9. (a) 60 + 45 + 435 + 60 + 50 = 650 ps, 1.54 GHz. (b) Each instruction now needs two cycles for the way around the loop, 780 ps in place of 650. The program takes 20% longer, although the clock rate has risen by 67%. (c) A program whose instructions do not depend on each other, at most 650 / 390 = 1.67 times as fast.

10. (a) 0.2 × 500 + 0.5 × 300 + 0.25 × 200 = 300 dollars. (b) It will sell faster chips under the label of the cheap model. So a cheap chip may run much faster than its label says, or not at all, and nobody knows before trying. The company has not tested it at that speed. (c) A hold error. Shift registers have the shortest paths, and the clock rate does not matter. The chips are lost. The design needs more delay in these paths, which means new masks (the patterns with which the factory prints the layers of a chip) and months of time.

11. (a) Each bit settles by itself. If the value changes near an edge, some bits are new and others old. The result is a value that the sensor never sent. (b) No. A Gray code helps only if the value moves by one step at a time. A sensor may jump. (c) One solution: hold the value, synchronize a single signal "new value", and answer with a second signal. That takes several cycles of both clocks for each value. The other: an asynchronous FIFO, which passes up to one value per cycle of the slower clock. (d) An ordinary simulation gives all bits the same delay and knows no metastability. The error is also rare. It needs a special tool that looks for signals between clocks, or a simulation that adds random delays.

12. (a) 20 × 2 × 15 = 600 ps, plus 110: 710 ps, 1.41 GHz. (b) Each block can take a value only when it is empty. The throughput falls to one value in two cycles. (c) With a buffer of two places in each block, *ready* comes from the block's own state. 2.5 GHz means 400 ps, and 290 ps are left for logic. The cost is a second register of 64 bits per block, 20 × 64 = 1,280 flip-flops, and a few for the state. A cheaper way: use only two such buffers, so that the chain has pieces of 7, 7, and 6 blocks. *ready* then takes at most 7 × 30 = 210 ps, which leaves some time for the wires.

If you missed question 1, reread 19.1; for 2 and 3, 19.2; for 4 and 5, 19.3; for 6, 9, and 10, 19.4; for 7 and 11, 19.5; and for 8 and 12, 19.6.

</details>

## Key terms

| English | 中文 | English | 中文 |
|---|---|---|---|
| latch | 閂鎖器 | flip-flop | 正反器 |
| rising edge | 上升緣 | register | 暫存器 |
| setup time | 設置時間 | hold time | 保持時間 |
| critical path | 關鍵路徑 | slack | 時序餘裕 |
| finite state machine | 有限狀態機 | one-hot encoding | 獨熱編碼 |
| pipelining | 管線化 | retiming | 重定時 |
| clock skew | 時脈偏移 | clock gating | 時脈閘控 |
| metastability | 亞穩態 | synchronizer | 同步器 |
| Gray code | 格雷碼 | backpressure | 反壓 |

## References

1. Neil H. E. Weste and David Money Harris, *CMOS VLSI Design: A Circuits and Systems Perspective*, 4th ed., Addison-Wesley, 2011. Section 10.6, "Synchronizers", pp. 411–419. The usual formula for the MTBF.
2. Arm, *AMBA AXI Protocol Specification*, document IHI 0022. The section "Dependencies between channel handshake signals": the rules for *valid* and *ready*.
3. Charles E. Leiserson and James B. Saxe, "Retiming Synchronous Circuitry", *Algorithmica* 6, 1991, pp. 5–35. [doi:10.1007/bf01759032](https://doi.org/10.1007/bf01759032). Its model has no setup time, skew, or wires. Worth reading in full.
4. Clifford E. Cummings, "Simulation and Synthesis Techniques for Asynchronous FIFO Design", *SNUG San Jose 2002*. Written for engineers, with the complete Verilog. Worth reading in full.
5. Michael K. Gowan, Larry L. Biro, and Daniel B. Jackson, "Power Considerations in the Design of the Alpha 21264 Microprocessor", *DAC 1998*, pp. 726–731. [doi:10.1145/277044.277226](https://doi.org/10.1145/277044.277226). The share of the clock is an estimate by the designers.
6. Siemens EDA, [*2024 Wilson Research Group IC/ASIC Functional Verification Trend Report*](https://resources.sw.siemens.com/de-CH/white-paper-2024-wilson-research-group-ic-asic-functional-verification-trend-report/), white paper, 2024. The survey.
