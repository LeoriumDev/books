# Chapter 18. Gates and combinational circuits

Up to now, `add` was a given. The processor "adds", in one cycle, and we did not ask how. This chapter opens that box. An adder consists of a few hundred small circuits called gates, and each gate of a few transistors. A transistor is a switch.

We start with the switch and end with an arithmetic logic unit that computes eight of the operations of RV32I. On the way, you will meet the two questions behind every circuit: how many gates does it need, and how long does it take? The two often pull in opposite directions. In the lab you build the whole unit from gates, and a small model counts both.

By the end of the chapter you should be able to:

- explain how transistors form an inverter and a NAND gate;
- turn a truth table into a formula, simplify it, and apply De Morgan's laws;
- build multiplexers, shifters, and adders from gates;
- compute the number of gates and the delay of a circuit;
- explain why a fast adder needs more gates;
- describe how an ALU chooses its result;
- say what a synthesis tool does with a circuit, and how one proves that two circuits are equal.

You need Chapters 2 and 8.

## 18.1 From switches to gates

A chip represents a bit by a voltage: a high one, near the supply voltage, is 1, and a low one, near 0 volts, is 0. Values in between are not allowed when a result is read. That gives safety. Suppose a chip works at 0.8 volts. A gate may promise to deliver at most 0.1 volts for a 0, and to accept everything up to 0.25 volts as a 0. Then a disturbance of 0.15 volts on the wire does no harm. This distance is called the **noise margin**. And each gate makes the signal clean again: a 0 that arrives with 0.2 volts leaves the next gate with at most 0.1. So a signal can pass through thousands of gates without getting worse. An analog signal, such as music on a tape, loses quality with every copy. Figure 18.1 follows a 0 through three gates.

<figure>
<img src="../figures/fig18-1.svg" width="680" alt="The voltage of a 0 on its way through three gates. A gate delivers at most 0.1 volts. On the wire, a disturbance lifts it to 0.2 volts. The next gate accepts this as a 0, since it is below 0.25, and again delivers at most 0.1. A second disturbance of 0.15 volts lifts it to 0.25, which is just accepted.">
<figcaption><b>Figure 18.1</b> Each gate accepts a 0 with up to 0.25 volts and delivers a clean one. So the disturbances do not add up.</figcaption>
</figure>

A **transistor** is a switch with three terminals. The voltage at one of them, the **gate** terminal, decides whether the other two are connected. There are two kinds:

- an **nMOS** transistor conducts when its input is 1;
- a **pMOS** transistor conducts when its input is 0.

Almost all chips combine both. This is called **CMOS**, for "complementary". The pMOS transistors can connect the output to the supply (1), and the nMOS transistors can connect it to ground (0).

<figure>
<img src="../figures/fig18-2.svg" width="600" alt="Left: an inverter. A pMOS transistor connects the supply to the output, and an nMOS transistor connects the output to ground. Both have the input a. Right: a NAND gate. Two pMOS transistors in parallel lead from the supply to the output, and two nMOS transistors in series lead from the output to ground. The inputs are a and b.">
<figcaption><b>Figure 18.2</b> An inverter with two transistors and a NAND gate with four. The small circle marks a pMOS transistor.</figcaption>
</figure>

In the **inverter**, exactly one of the two switches is closed. Input 1 closes the lower one, and the output is 0. Input 0 closes the upper one, and the output is 1.

In the **NAND** gate, the two lower transistors are in series. Both must conduct to pull the output down to 0. The two upper ones are in parallel, so one is enough to pull it up to 1. The output is 0 only if both inputs are 1: "not AND".

In both circuits, there is never a path from the supply directly to ground while the inputs are stable. So a CMOS gate uses power mainly when its output changes. Chapter 25 builds on this.

Why does pMOS pull up and nMOS pull down, and not the other way around? An nMOS transistor conducts only while its input is clearly higher than its output. If it had to pull the output up, it would switch itself off before reaching the supply voltage. With pMOS it is the reverse. So each kind is used where it does its work completely.

**Table 18.1** The common gates. The last column is the usual number of transistors in CMOS. For XOR, it depends on the design.

| gate | output is 1 if | C | transistors |
|---|---|---|---|
| NOT (inverter) | the input is 0 | `!a` | 2 |
| NAND | not both inputs are 1 | `!(a & b)` | 4 |
| NOR | both inputs are 0 | <code>!(a &#124; b)</code> | 4 |
| AND | both inputs are 1 | `a & b` | 6 |
| OR | at least one input is 1 | <code>a &#124; b</code> | 6 |
| XOR | the inputs are different | `a ^ b` | 8 to 12 |

A simple CMOS gate always inverts: a 1 at an input can only close the switches to ground. That is why AND needs two transistors more than NAND. It is a NAND with an inverter behind it.

NAND and NOR have the same number of transistors, but chips prefer NAND. pMOS transistors conduct worse than nMOS ones of the same size. In a NOR, they are in series, so the slow kind stands twice in one path.

Designers do not draw transistors for each gate. The factory delivers a **standard cell library**: some hundred finished gates with known size, delay, and power, many of them in several strengths. A program puts them together. The processors in this book are made this way, too.

### Check yourself

1. In the NAND gate, the inputs are 1 and 0. Which of the four transistors conduct?
2. How would you build a NOR gate? Where are the transistors in series, and where in parallel?

<details><summary>Answers</summary>

1. The lower one with input 1 and the upper one with input 0. The lower path is interrupted by the other transistor, so the output is 1.
2. The other way around. The two lower ones are in parallel, since one input with 1 must be enough for the output 0. The two upper ones are in series.

</details>

## 18.2 Truth tables and Boolean algebra

A circuit is **combinational** if its outputs depend only on the present inputs. It has no memory. You can describe it completely with a **truth table**, one row for each combination of inputs. With *n* inputs there are $2^n$ rows.

As an example, take three sensors. The output should be 1 if at least two of them report 1, the majority.

**Table 18.2** The majority of three inputs.

| a | b | c | output |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 0 |
| 0 | 1 | 0 | 0 |
| 0 | 1 | 1 | 1 |
| 1 | 0 | 0 | 0 |
| 1 | 0 | 1 | 1 |
| 1 | 1 | 0 | 1 |
| 1 | 1 | 1 | 1 |

### From the table to a circuit

There is a method that always works. For each row with the output 1, write an AND of all inputs, with NOT where the row has a 0. Join these terms with OR. We write *ab* for a AND b, *a + b* for a OR b, and $\bar a$ for NOT a:

$$\bar a b c + a \bar b c + a b \bar c + a b c$$

This is a **sum of products**. Its existence proves something important: AND, OR, and NOT are enough for every combinational circuit. NAND alone is enough, too, because all three can be built from it. NOT *a* is NAND(*a*, *a*). *a* AND *b* is a NAND followed by such a NOT. And *a* OR *b* is NAND(NOT *a*, NOT *b*), as De Morgan's laws below will show.

The method gives a correct circuit, but not a small one. Rules like those of ordinary algebra make it smaller.

**Table 18.3** Useful laws of Boolean algebra.

| law | example |
|---|---|
| constants | $a \cdot 1 = a$, $a + 0 = a$, $a \cdot 0 = 0$, $a + 1 = 1$ |
| repetition | $a \cdot a = a$, $a + a = a$ |
| complement | $a \cdot \bar a = 0$, $a + \bar a = 1$ |
| factoring | $ab + ac = a(b + c)$ |
| De Morgan | $\overline{ab} = \bar a + \bar b$, $`\overline{a + b} = \bar a \, \bar b`$ |

For the majority, we may write the term *abc* three times, because repetition changes nothing. Then each of the other terms joins with one copy: $\bar a b c + abc = (\bar a + a)bc = bc$. The result is

$$ab + ac + bc = ab + c(a + b).$$

That is two ANDs and two ORs in place of eight ANDs, three ORs, and three inverters.

De Morgan's laws deserve special attention. You use them in C as well: `!(a && b)` is the same as `!a || !b`. In circuits, they explain why *ab + cd* can be built from three NAND gates: the inversions at the end of the first two and at the inputs of the third cancel.

### Karnaugh maps

For three or four inputs, there is a drawing that shows which terms can be joined. Write the truth table as a rectangle, so that neighbors differ in only *one* input. The order is therefore 00, 01, 11, 10. For the majority:

| | bc = 00 | 01 | 11 | 10 |
|---|---|---|---|---|
| a = 0 | 0 | 0 | **1** | 0 |
| a = 1 | 0 | **1** | **1** | **1** |

Two neighboring 1s can be joined, and the input that differs between them disappears. The column 11 gives *bc*. The lower row gives *ac* (columns 01 and 11) and *ab* (columns 11 and 10). A group is a rectangle of 1, 2, 4, 8, or 16 cells. Groups may overlap. The left edge is a neighbor of the right one, and the top edge of the bottom one. All 1s must be covered, with as few and as large groups as possible.

Often some inputs never occur. A digit from 0 to 9 has four bits, and the patterns 10 to 15 are impossible. Then the output for them is a **don't care**. You may choose it as 0 or 1, whichever gives larger groups. For example, let the output be 1 if the digit *abcd* is 5 or more. X marks a don't care.

| | cd = 00 | 01 | 11 | 10 |
|---|---|---|---|---|
| ab = 00 | 0 | 0 | 0 | 0 |
| ab = 01 | 0 | **1** | **1** | **1** |
| ab = 11 | X | X | X | X |
| ab = 10 | **1** | **1** | X | X |

With every X taken as 1, the two lower rows form one group of eight, *a*. Two groups of four give *bd* and *bc*. The result is *a + bd + bc*. With every X taken as 0, it is $\bar a b d + \bar a b c + a \bar b \bar c$, nine inputs in place of five. The price: if a pattern from 10 to 15 ever does occur, the output is 1, whether you like it or not. Figure 18.3 shows the three groups.

<figure>
<img src="../figures/fig18-3.svg" width="680" alt="A map with the rows ab = 00, 01, 11, 10 and the columns cd = 00, 01, 11, 10. The 1s are the digits 5 to 9, the X are 10 to 15. Three groups: the two lower rows, which is a; the four middle cells of the columns 01 and 11 in the rows 01 and 11, which is bd; the four cells of the columns 11 and 10 in the same rows, which is bc.">
<figcaption><b>Figure 18.3</b> Three groups cover all 1s. The X cells make each group as large as possible, and the cells of 4 and below stay outside.</figcaption>
</figure>

In processors this is common: for an instruction that writes no register, it does not matter what the result multiplexer chooses.

Programs do this work today, for thousands of inputs. Finding the *smallest* circuit is too hard even for them, so they return a good one. You should be able to do small cases on paper, and to judge what the program returns.

### Check yourself

1. Simplify $ab + a\bar b$.
2. How many rows does the truth table of a 32-bit adder with two inputs have? What does this tell you about the method?

<details><summary>Answers</summary>

1. $a(b + \bar b) = a$.
2. $2^{64}$. The method is hopeless for wide circuits. They must be composed of small ones.

</details>

## 18.3 Multiplexers and shifters

A **multiplexer** chooses one of several inputs. The simplest has two inputs *a* and *b* and a select signal *s*. The output is *a* if *s* is 0, and *b* if *s* is 1:

$$\bar s a + s b$$

It is the `if` of hardware, with one difference. A program executes only one branch. A circuit computes *both* values all the time, and the multiplexer passes one on. The other one is thrown away, but it has cost gates and power. Designers who must save energy sometimes put AND gates in front of a large unit, which hold its inputs at 0 while nobody needs it. Then nothing inside changes.

Wider choices are made with a tree. Four inputs need three small multiplexers: two for the first select bit, and one for the second. In general, $n$ inputs need $n - 1$ of them, in $\log_2 n$ rows. To choose between two 32-bit words, use 32 multiplexers with the same select signal.

The opposite part is the **decoder**. It has *n* inputs and $2^n$ outputs, and exactly the output with the number at the input is 1. Memories use it to select one row.

A multiplexer can also *store* a function. Connect the $2^n$ data inputs to fixed bits, and use the *n* inputs of the function as select signals. The output is then the truth table, looked up. An **FPGA** is a chip full of such tables, usually with six inputs, whose bits and connections can be loaded again and again. So a circuit can be tried out on real hardware on the same day. The price is high. Ian Kuon and Jonathan Rose measured it in 2007 for chips of that time. For pure logic, an FPGA needed about 35 times the area of a chip made of standard cells, was 3 to 5 times slower, and used about 14 times the power for switching. Built-in multipliers and memories make the gap smaller.

### Shifters

A shift by a constant costs nothing. It is only a matter of connecting wires to other places. A shift by a variable distance is more interesting. Write the distance in binary. For 32 bits it has five digits, with the values 1, 2, 4, 8, and 16. Now use five rows of multiplexers. Row *k* either shifts by $2^k$ or passes the word on, depending on digit *k*.

For example, the distance 13 is binary `01101`. The rows for 1, 4, and 8 shift, and the others do not: 1 + 4 + 8 = 13. This **barrel shifter** needs 5 × 32 = 160 multiplexers and handles every distance in the same time. Figure 18.4 shows a word on its way down.

<figure>
<img src="../figures/fig18-4.svg" width="680" alt="The word 0xc5000000 in the barrel shifter with distance 13, binary 01101. The row for 1 shifts, the row for 2 passes the word on, the rows for 4 and 8 shift, the row for 16 passes it on. The four 1 bits have moved 13 places to the right: 0x00062800.">
<figcaption><b>Figure 18.4</b> A shift to the right by 13. Each row either moves the whole word by its own distance or passes it on.</figcaption>
</figure>

### Check yourself

1. How many 2-to-1 multiplexers does a 16-to-1 multiplexer need, and in how many rows?
2. What must the shifter for `sra` do differently from the one for `srl`?

<details><summary>Answers</summary>

1. 15, in 4 rows.
2. At the top, `srl` fills with 0, and `sra` with the sign bit. Only the inputs at the edge change.

</details>

## 18.4 Adders

### One column

Add two numbers on paper, in binary. In each column you add three bits: one from each number, and the carry from the right. The result has two bits: the sum bit for this column, and the carry for the next one. A circuit for one column is a **full adder**.

The sum bit is 1 if an odd number of the three inputs is 1. The carry is 1 if at least two are 1, the majority from Table 18.2:

```math
\text{sum} = a \oplus b \oplus c \qquad\qquad \text{carry} = ab + (a \oplus b)\,c
```

The symbol ⊕ means XOR. The carry uses *a* ⊕ *b* here in place of *a + b*. Both are right, because they differ only if *a* and *b* are both 1, and then *ab* already gives the carry. The circuit needs *a* ⊕ *b* anyway, so the whole full adder has five gates.

### Ripple carry

Put 32 full adders in a row, and connect each carry to the next column. That is a **ripple-carry adder**. It is small, with 160 gates, but slow. In the worst case, a carry travels from the lowest column to the highest, as in `0xffffffff` + 1.

How slow? Let each gate take one unit of time, one **level**. The **delay** of a circuit is the number of levels on its longest path, the **critical path**. In the first column, the carry is ready after 3 levels. Each further column adds 2. After 32 columns, that is 3 + 31 × 2 = 65 levels. The clock of a processor must wait for the worst case, even if most additions finish earlier. Figure 18.5 shows where these numbers come from.

<figure>
<img src="../figures/fig18-5.svg" width="680" alt="A full adder with five gates. a and b go to an XOR and an AND. The result of the XOR goes with the carry c to a second XOR, which gives the sum, and to a second AND. An OR of the two ANDs gives the carry out. From c to the carry out are two gates. Below, 32 columns in a row: the carry leaves column 0 after 3 levels, column 1 after 5, column 2 after 7, and column 31 after 65.">
<figcaption><b>Figure 18.5</b> Above: a full adder, with the way of the carry in color. It passes only two of the five gates. Below: 32 of them in a row.</figcaption>
</figure>

### Faster carries

Each column can say something about the carry before any carry arrives:

- it **generates** a carry if both bits are 1: $g = ab$;
- it **propagates** a carry if exactly one bit is 1: $p = a \oplus b$. Then a carry comes out if one comes in.

These two bits can also be computed for a *group* of columns. Take two neighboring groups, H (high) and L (low). Together they generate a carry if H generates one, or if L generates one and H propagates it. They propagate if both propagate:

$$G = G_H + P_H G_L \qquad\qquad P = P_H P_L$$

This step doubles the size of the groups: from 1 column to 2, 4, 8, 16, and 32. Five steps are enough for 32 bits. (With a carry input there are 33 positions, and only the carry output needs a sixth step.) All carries are ready at about the same time. An adder of this kind is called a **prefix adder**, or more generally **carry-lookahead** adder.

<figure>
<img src="../figures/fig18-6.svg" width="600" alt="Top: eight columns of a ripple adder in a row. The carry passes from column 0 through seven columns to column 7. Bottom: a tree for the same carry. Seven columns are joined to groups of two, then of four and three, then to one group of seven.">
<figcaption><b>Figure 18.6</b> The carry into the last column of an 8-bit adder. In the ripple adder, it passes seven columns one after another. In the prefix adder, three steps join groups of 1, 2, and 4 columns.</figcaption>
</figure>

**Table 18.4** Gates and levels of both adders, with a carry input and a carry output. All counts of gates and levels in this chapter are for gates with two inputs that each take one level.

| bits | ripple: gates | levels | prefix: gates | levels |
|---|---|---|---|---|
| 8 | 40 | 17 | 87 | 8 |
| 16 | 80 | 33 | 210 | 10 |
| 32 | 160 | 65 | 501 | 12 |
| 64 | 320 | 129 | 1176 | 14 |
| 128 | 640 | 257 | 2715 | 16 |

When the width doubles, the delay of the ripple adder doubles too. The prefix adder needs only two levels more. The price of this design is three times as many gates at 32 bits. This is the typical trade between **area** and speed. 

There are many adders in between. The one in our table, after Kogge and Stone, computes every group that anybody could need. Another one, after Sklansky (1960), also takes five steps but shares the groups. In our model it needs only 307 gates in place of 501, with the same levels. Why would anybody pay for Kogge and Stone? In the last step of Sklansky's adder, one gate must feed 16 columns, and such a gate is slow (Section 18.7). In the adder of Kogge and Stone, each group feeds only a few gates. It pays with more gates and more long wires.

So there are three quantities to trade: steps, load, and wires. In 1982, Richard Brent and H. T. Kung saved on the last two and paid with steps, almost twice as many. Their paper made a point that still holds: on a chip, area and a regular layout say more about the cost than the number of gates. The search has not ended. In 2022, engineers of NVIDIA let a learning program choose the groups. At the best point, its adders for 64 bits were 30% smaller than the known ones at the same delay, measured with an open library of cells. Against the adders of a commercial tool, the company reports up to 25%. It also says that its Hopper chip contains almost 13,000 circuits of this kind.

There is also a very simple idea, the **carry-select adder**. Calculate the upper half twice, once for each possible carry, while the lower half is still working. When the carry arrives, a multiplexer picks the right one. For 32 bits, this takes three ripple adders of 16 bits, 240 gates, and 17 multiplexers of 4 gates for the upper sums and the carry: 308 gates in place of 160. The delay falls from 65 levels to 33 + 2 = 35. So it costs almost twice the gates and saves almost half the time. Figure 18.7 puts four adders side by side.

<figure>
<img src="../figures/fig18-7.svg" width="680" alt="Gates and levels of four adders for 32 bits. ripple: 160 gates, 65 levels. carry-select: 308 gates, 35 levels. Sklansky: 307 gates, 12 levels. Kogge and Stone: 501 gates, 12 levels. The adder with the fewest gates is by far the slowest.">
<figcaption><b>Figure 18.7</b> Four adders for 32 bits. The best place is at the lower left, small and fast. The model does not count load and wires.</figcaption>
</figure>

### Subtraction

By Section 2.3, *a* - *b* is *a* + (NOT *b*) + 1. So a subtractor is an adder with two changes. An XOR gate in front of each bit of *b* inverts it if the signal *subtract* is 1. The same signal goes into the carry input of the lowest column, and that is the + 1.

### Check yourself

1. For 4-bit numbers *a* = 1011 and *b* = 0110, give *g* and *p* of each column, from the highest to the lowest.
2. Why does an adder that also subtracts need a carry input at the lowest column?

<details><summary>Answers</summary>

1. *g* = 0010 and *p* = 1101.
2. It adds the 1 that completes the two's complement of *b*.

</details>

## 18.5 An arithmetic logic unit

The **ALU** (arithmetic logic unit) is the part of a processor that computes. It has two inputs of 32 bits and a few bits that choose the operation. The plan is simple: compute everything at once, and choose the result with multiplexers.

<figure>
<img src="../figures/fig18-8.svg" width="600" alt="The ALU. Input b passes a row of XOR gates that invert it for a subtraction, and goes to the adder with input a. From the sum, a small circuit computes less. AND, OR, XOR and a right shifter use a and b directly. A multiplexer controlled by op chooses the result. A NOR of all bits gives zero.">
<figcaption><b>Figure 18.8</b> An ALU with eight operations. All parts work all the time, and the multiplexer chooses. The box "less" also receives the highest bits of *a* and *b*, the carry out of the adder, and one bit of *op*. These wires are not drawn.</figcaption>
</figure>

One adder serves four operations: `add`, `sub`, and the two comparisons. A second adder would only cost area.

### Comparisons

`sltu` asks whether *a* < *b* for unsigned numbers. Subtract, and look at the carry out of the highest column. If *a* ≥ *b*, the subtraction needs no borrow, and the carry is 1. So the answer is NOT carry.

`slt` compares signed numbers. The obvious idea is to take the sign of *a* - *b*. If the difference is negative, *a* is smaller. But the subtraction can overflow (Section 2.6). For 4-bit numbers, take *a* = -7 and *b* = 4. The difference -11 does not fit, and the bits say +5. The sign is wrong exactly when an overflow occurs. So the answer is

$$\text{less} = \text{sign} \oplus \text{overflow}.$$

An overflow in *a* - *b* is only possible if *a* and *b* have different signs. It has occurred if the sign of the result then differs from the sign of *a*. Figure 18.9 shows the example on a wheel.

<figure>
<img src="../figures/fig18-9.svg" width="680" alt="The 16 patterns of 4 bits as a wheel, from 0 clockwise to 7, and then from -8 to -1. The subtraction -7 minus 4 goes four steps back: over -8, 7, and 6 to 5. Between -8 and 7 it crosses the border, and that is the overflow. The sign of 5 is 0, the overflow is 1, and 0 XOR 1 is 1: less.">
<figcaption><b>Figure 18.9</b> The subtraction -7 - 4 with 4 bits. A step over the border between -8 and 7 turns the sign around.</figcaption>
</figure>

### The zero output

Many ALUs report whether the result is 0. `beq` uses this: subtract, and branch if the difference is 0. The signal is the NOR of all 32 bits. As a tree of 2-input gates, it needs 5 levels of OR and an inverter.

### The critical path

Which operation decides the delay? The bitwise operations need one level. The shifter needs five rows of multiplexers. The longest path goes through the XOR gates, the adder, the logic for the comparison, the multiplexers, and the tree for zero. In the solution of the lab it has 29 levels. If you want a faster ALU, you must shorten this path. Making the shifter faster would change nothing.

### Check yourself

1. The ALU computes `and`. What does the adder do meanwhile?
2. For 4-bit numbers, compute the sign and the overflow of 5 - (-6), and the result of `slt`.

<details><summary>Answers</summary>

1. It adds or subtracts the same inputs. The multiplexer ignores its result.
2. 11 does not fit. The bits are 1011 = -5, so the sign is 1. The signs of 5 and -6 are different, and the sign of the result differs from that of 5: overflow 1. 1 ⊕ 1 = 0, and 5 is indeed not less than -6.

</details>

## 18.6 Synthesis and proof

### From a plus sign to gates

In practice, nobody writes the 399 gates of an adder. A **synthesis** tool reads a description and chooses the gates. Chapter 20 introduces the language Verilog, in which an adder looks like this:

```verilog
module plus #(parameter N=32)(input [N-1:0] a, b, output [N-1:0] s); assign s = a + b; endmodule
```

We gave three descriptions to the open-source tool Yosys: this one, one with 32 full adders in a row, and one with the groups of Section 18.4.

**Table 18.5** Yosys, 32 bits, only AND, OR, and XOR with two inputs, no carry output. The tool was told to keep the structure of each description.

| description | gates | levels |
|---|---|---|
| ripple | 154 | 62 |
| `a + b` | 220 | 18 |
| all groups, after Kogge and Stone | 399 | 11 |

For the plus sign, Yosys starts with an adder in the way of Brent and Kung, a good compromise. With its usual settings, it looks for few gates, and the picture changes: `a + b` becomes 164 gates with 62 levels, and our third adder 207 gates with 53 levels. The tool threw away the speed, and rightly so: we had not told it how fast the circuit must be. Such a tool always needs a goal. In industry it gets a cell library with real delays and the length of a clock cycle. Then it looks for the smallest circuit that is fast enough.

### Proof instead of tests

How do we know that the three adders calculate the same? Testing all inputs is impossible, since there are $2^{64}$ pairs. At a billion per second, that takes 585 years. Random tests are not safe either. We removed a single input of a single gate from the third adder. Only one of 130,000 random additions shows the error.

But we can ask a different question: *is there* an input for which the outputs differ? Join each pair of outputs with an XOR, and all 32 results with OR. Now we look for an input that makes this one output 1. A program for this kind of question is called a **SAT solver**, because it looks for values that satisfy a formula. It does not try all inputs. It chooses a value, follows the consequences through the gates, and remembers each contradiction it finds, so that it never runs into the same one again. Figure 18.10 shows this circuit.

<figure>
<img src="../figures/fig18-10.svg" width="680" alt="The inputs a and b go to two circuits, the ripple adder and the fast adder. The two sums of 32 bits go to 32 XOR gates, one for each pair of bits. An OR joins their results to one output. The question for the solver: can this output be 1? No: the circuits are equal. Yes: here is an example.">
<figcaption><b>Figure 18.10</b> Two adders become one question. This circuit is never built. Only the solver sees it.</figcaption>
</figure>

For the right adders, Yosys proves in less than a second that no such input exists. For the broken one, it finds an example as quickly. This is called **equivalence checking**, and no large chip is built without it. After every step of the design, the result is compared with the version before.

It has limits. The proof says only that two circuits are equal. If both have the same mistake, they are equally wrong. And for some circuits, above all multipliers, the solver finds no short way, and the time grows beyond all bounds. After its division error of 1994 (Section 11.3), Intel began to prove its arithmetic circuits with methods made for this purpose.

### Check yourself

1. Which three facts must you give a synthesis tool so that its answer is useful?
2. An engineer changes the ALU by hand and proves that it is equal to the version before. What do they still not know?

<details><summary>Answers</summary>

1. What the circuit should do, which gates exist with their size and delay, and how fast it must be.
2. Whether the version before was right. They also do not know whether the new one is fast enough, because the proof is only about values.

</details>

## 18.7 Cost and delay in real circuits

Counting gates and levels is a model. Real circuits differ in some respects:

- **Gates are not equally fast.** An XOR is slower than a NAND, and a gate with many inputs is slower than one with two.
- **Load matters.** An output that feeds many inputs, a high **fan-out**, takes longer to change. Each input is a small store of charge that must be filled. The signal *subtract* in the ALU of our lab feeds 39 of them: 32 XOR gates in front of *b*, and 7 gates inside the fast adder.
- **Wires take time.** In modern chips, a long wire can take longer than several gates. The adder of Kogge and Stone has the fewest levels, but its last step needs wires across 16 columns.

### A small rule for large loads

One gate must drive 64 inputs. Should it do so alone? Take the simple model that a gate with a load of *h* inputs like its own needs the time 1 + *h*. The 1 is its own delay. Alone, that gives 65. Now put larger gates in between, each four times as strong as the one before. A gate with four times the strength has four times the input load. So each stage sees a load of 4: three stages, since 4 × 4 × 4 = 64, and 3 × (1 + 4) = 15. (If the stages are inverters, three of them invert the signal. Then one takes the inverted signal from the start, or adds a stage.)

With two times the strength in each step, it is 6 × 3 = 18, and with eight times, 2 × 9 = 18. The best factor is between 3 and 4, and that hardly depends on the size of the load. This is why designers give delays in units of **FO4**, the delay of an inverter that drives four others like it. An adder that takes 10 FO4 in one factory's process takes about 10 in the next. In 1991, Ivan Sutherland and Bob Sproull extended this idea to all gates, under the name *logical effort*. It allows a good estimate on paper before any simulation. It says nothing about wires, though.

### Glitches

One more effect does not appear in a truth table. When inputs change, signals arrive at different times. For a short moment, the output of an adder shows wrong values, called **glitches**. They cost energy, because each change of a wire does. Otherwise they do no harm if nobody looks at the output before it is stable. How to make sure of that is the subject of the next chapter. Figure 18.11 shows them for an adder of 4 bits.

<figure>
<img src="../figures/fig18-11.svg" width="680" alt="The four sum bits of a small ripple adder. At time 0, the inputs change from 0 + 0 to 15 + 1. The output shows 14 from level 2 on, 12 from level 3 on, 8 from level 5 on, 0 from level 7 on. The right result, 0 without the carry out, stands there at the beginning and at the end. Everything between is a glitch.">
<figcaption><b>Figure 18.11</b> A ripple adder of 4 bits calculates 15 + 1, with one level for each gate. The sum bits are 0 before and after, but three of them are 1 for a while. The carry out is not drawn.</figcaption>
</figure>

### Check yourself

1. Two circuits compute the same function. One has 100 gates and 20 levels, the other 300 gates and 8 levels. When would you choose the first?
2. Why can the output of an adder change several times, although the inputs changed only once?

<details><summary>Answers</summary>

1. If 20 levels are fast enough, for example because another path of the processor is longer anyway. Smaller means cheaper and less power.
2. The sum bits react immediately to the new inputs, and again when the carries from the lower columns arrive.

</details>

## Summary

- A CMOS gate connects its output either to the supply or to ground. NAND and NOR need four transistors.
- Every truth table can be built with AND, OR, and NOT, and also with NAND alone. Boolean algebra makes the circuit smaller.
- A multiplexer chooses, but all its inputs are computed. Five rows of multiplexers form a shifter for 32 bits.
- The delay is the longest path. In a ripple adder it grows with the width, in a prefix adder with its logarithm. Speed costs gates.
- Subtraction is addition with inverted *b* and a carry input of 1.
- An ALU computes all operations and chooses one. `slt` is the sign of the difference, corrected by the overflow.
- A synthesis tool looks for the smallest circuit that is fast enough. A SAT solver proves that two circuits are equal, for all inputs.
- Large loads are driven in stages, each about four times as strong as the one before.

This chapter leaves out gates that pass signals through transistors directly, circuits with a clock inside each gate, and the theory of minimization. It also leaves out the product of sums, a form that turns the sum of products around with De Morgan's laws, and the ALU built as 32 equal slices, which Patterson and Hennessy show in Appendix A. Multipliers and adders for many numbers follow in Chapter 21.

## Lab 18: A 32-bit ALU from gates

**Goal.** Build an ALU using nothing but gates with two inputs. **Time:** about 150 minutes, or two evenings. **Files:** [lab-18.zip](https://leorium.com/arch/downloads/lab-18.zip). Unpack it, and open a terminal in its folder.

```bash
sh run.sh
```

The file `gates.h` contains the model. A `Wire` has a value and a level. Each function such as `AND(a, b)` returns a new wire, counts one gate, and computes the level. You connect gates by calling functions. Loops are allowed, because they only repeat a pattern. An `if` that depends on the value of a wire is not: a circuit has no `if`. At the start, no check passes.

**Part 1. Predictions (10 minutes).** Fill in `predict.h`.

**Part 2. Small circuits (30 minutes).** Write `mux`, `full_adder`, and `ripple_adder`. The tests count the gates.

**Part 3. The fast adder (45 minutes).** Write `fast_adder` with at most 14 levels. *Hint:* treat the carry input as one more column below the lowest, which generates a carry if it is 1 and never propagates one. Then the carry into column *i* is the *G* of all columns below it.

**Part 4. The shifter (20 minutes).** Write `shift_right`.

**Part 5. The ALU (45 minutes).** Write `alu`. The table of the operations is in `lab.h`. *Hint:* for `op[2]` = 1, the output of the adder is not used, so its *subtract* signal may have any value there. That saves gates.

**Questions to answer afterward.** (a) Replace the fast adder in your ALU with the ripple adder. How do gates and levels change? (b) Which part of your ALU has the most gates? (c) Your ALU has no `sll`. How could you add it without a second shifter?

<details><summary>Solution and answers (open after trying)</summary>

```c
#define P1 3
#define P2 160
#define P3 65
#define P4 6
#define P5 64

```

```c
Wire mux(Wire select, Wire a, Wire b) {
    return OR(AND(NOT(select), a), AND(select, b));
}

Sum full_adder(Wire a, Wire b, Wire carry_in) {
    Wire p = XOR(a, b);
    return (Sum){ XOR(p, carry_in), OR(AND(a, b), AND(p, carry_in)) };
}

Sum32 ripple_adder(Word a, Word b, Wire carry_in) {
    Sum32 s;
    Wire c = carry_in;
    for (int i = 0; i < 32; i++) {
        Sum t = full_adder(a.bit[i], b.bit[i], c);
        s.sum.bit[i] = t.sum;
        c = t.carry;
    }
    s.carry = c;
    return s;
}

Sum32 fast_adder(Word a, Word b, Wire carry_in) {
    Wire p[32], G[33], P[33];                    /* position 0 is the carry in, position i + 1 is bit i */
    G[0] = carry_in; P[0] = ZERO;
    for (int i = 0; i < 32; i++) {
        p[i] = P[i + 1] = XOR(a.bit[i], b.bit[i]);
        G[i + 1] = AND(a.bit[i], b.bit[i]);
    }
    for (int d = 1; d < 33; d *= 2)              /* from the top down, so that each row uses the row before */
        for (int i = 32; i >= d; i--) {
            G[i] = OR(G[i], AND(P[i], G[i - d]));
            P[i] = AND(P[i], P[i - d]);
        }
    Sum32 s;
    for (int i = 0; i < 32; i++) s.sum.bit[i] = XOR(p[i], G[i]);
    s.carry = G[32];
    return s;
}
```

```c
Word shift_right(Word a, const Wire amount[5]) {
    for (int k = 0; k < 5; k++) {
        Word t;
        for (int i = 0; i < 32; i++)
            t.bit[i] = mux(amount[k], a.bit[i], i + (1 << k) < 32 ? a.bit[i + (1 << k)] : ZERO);
        a = t;
    }
    return a;
}

Alu alu(Word a, Word b, const Wire op[3]) {
    Wire subtract = OR(op[0], op[1]);            /* sub, slt, sltu; the result for op[2] = 1 is not used */
    Word x;
    for (int i = 0; i < 32; i++) x.bit[i] = XOR(b.bit[i], subtract);
    Sum32 s = fast_adder(a, x, subtract);

    Wire sign = s.sum.bit[31];
    Wire overflow = AND(XOR(a.bit[31], b.bit[31]), XOR(a.bit[31], sign));
    Wire less = mux(op[0], XOR(sign, overflow), NOT(s.carry));

    Word shifted = shift_right(a, b.bit);        /* uses only bits 0 to 4 of b */
    Alu r;
    Wire level[32];
    for (int i = 0; i < 32; i++) {
        Wire arithmetic = mux(op[1], s.sum.bit[i], i == 0 ? less : ZERO);
        Wire and_or = mux(op[0], AND(a.bit[i], b.bit[i]), OR(a.bit[i], b.bit[i]));
        Wire xor_srl = mux(op[0], XOR(a.bit[i], b.bit[i]), shifted.bit[i]);
        r.result.bit[i] = mux(op[2], arithmetic, mux(op[1], and_or, xor_srl));
        level[i] = r.result.bit[i];
    }
    for (int n = 32; n > 1; n /= 2)              /* a tree of ORs: 5 levels */
        for (int i = 0; i < n / 2; i++) level[i] = OR(level[2 * i], level[2 * i + 1]);
    r.zero = NOT(level[0]);
    return r;
}
```

(a) In our solution, from 1951 gates and 29 levels to 1610 gates and 81 levels. (b) The shifter, with 160 multiplexers of 4 gates each, 640 gates. The multiplexers that choose the result are of the same order. (c) Reverse the order of the bits before and after the right shift. That takes no gates, only two more rows of multiplexers to choose between the normal and the reversed order.

</details>

## Quiz 18

Allow 65 minutes, on paper, without a computer. Questions 9 to 12 are of the kind that a graduate course asks.

1. Write the truth table of a NOR gate. Then show how to build a NOT and an OR from NOR gates only.

2. Simplify with the laws of Table 18.3: (a) $a + ab$, (b) $\overline{\bar a + b}$, (c) $abc + ab\bar c + a\bar b c$.

3. Write a formula for a circuit with the inputs *a*, *b*, *c* that outputs 1 if exactly one input is 1.

4. A barrel shifter for 32 bits gets the distance 22. Which rows shift?

5. A ripple adder has 5 gates per column. In a chip, a gate takes 10 picoseconds. How long does an addition of 64 bits take, by the rule of Section 18.4? Which clock rate would that allow if nothing else had to be done in the cycle?

6. For the two groups H: *G* = 0, *P* = 1 and L: *G* = 1, *P* = 0, compute *G* and *P* of both together. What does the result mean in words?

7. An ALU computes `slt` by taking only the sign of *a* - *b*. Give two 32-bit numbers for which it is wrong, and what it returns.

8. A student writes in the lab: `Wire mux(Wire s, Wire a, Wire b) { return s.value ? b : a; }`. The test of the values passes. Why is this not a circuit, and what does the model show?

9. A carry-select adder for 64 bits consists of blocks of 16 bits. Each block is a ripple adder, and each block except the lowest exists twice. A multiplexer for a carry takes 2 levels. (a) Calculate the levels up to the last sum bit and the number of gates, with 5 gates per full adder and 4 per multiplexer. (b) Compare with a pure ripple adder. (c) The carries of the first blocks are ready long before they are needed. How would you change the block sizes?

10. A chip has three candidates for its 32-bit adder: 154 gates with 62 levels, 220 with 18, and 399 with 11. A level takes 15 picoseconds. In each cycle, 200 picoseconds are used by other things. (a) Which adder do you choose for a clock of 0.8 GHz, 2 GHz, and 2.6 GHz? (b) The processor has 16 such adders and 5 million gates in total. How much does the choice matter for the area? What else could decide it?

11. A team tests a new 64-bit adder with a billion random additions and finds no error. (a) Which errors can still be in it? Use the example of Section 18.6. (b) Which additions would you add by hand? (c) When would you still need tests, although a proof of equivalence exists?

12. An output must drive 256 inputs. Use the model of Section 18.7. (a) Calculate the delay with 1, 2, 4, and 8 stages of equal strength ratio. (b) Someone uses 8 stages "because small steps are gentle". What does that cost apart from time? (c) The path is not critical. What do you do?

<details><summary>Answers</summary>

1. The output is 1 only for 0, 0. NOT a = NOR(a, a). a OR b = NOR(NOR(a, b), NOR(a, b)).

2. (a) $a(1 + b) = a$. (b) $a \bar b$. (c) $ab(c + \bar c) + a \bar b c = a(b + \bar b c) = a(b + c)$, because for *b* = 0 only *c* counts, and for *b* = 1 the result is *a* in both cases.

3. $a \bar b \bar c + \bar a b \bar c + \bar a \bar b c$.

4. 22 = 16 + 4 + 2, so the rows for 2, 4, and 16.

5. 3 + 63 × 2 = 129 levels, so 1290 picoseconds. That allows about 775 MHz.

6. *G* = 0 + 1 × 1 = 1, *P* = 1 × 0 = 0. The low group generates a carry, and the high group passes it on. So together they produce a carry in any case.

7. For example, *a* = -2,147,483,648 and *b* = 1. The difference overflows to 2,147,483,647, the sign is 0, and the ALU says "not less". The right answer is 1. Every pair whose difference does not fit is wrong.

8. The function decides with the value of the wire, which a program can do, but a circuit needs gates for it. The model shows 0 gates, and the level of the output does not include the select signal. The delay is therefore too small.

9. (a) The lowest block: 3 + 15 × 2 = 33 levels up to its carry. Meanwhile, the other blocks have finished both versions. Then the carry passes the multiplexers of the second and third block, 2 levels each, and the multiplexers of the last sums, 2 more: 39 levels. Gates: 7 blocks × 16 × 5 = 560, and 3 blocks × 17 multiplexers × 4 = 204, together 764. (b) A ripple adder has 129 levels and 320 gates. So this is 3.3 times as fast with 2.4 times as many gates. (c) The lower blocks should be smaller and the upper ones larger, so that each block is ready just when its carry arrives. A multiplexer takes 2 levels, and so does one more column. So from the third block on, each block can be one column longer than the one before: 9, 9, 10, 11, 12, 13. The first carry is ready after 3 + 8 × 2 = 19 levels. Four multiplexers for the carries and one for the last sums follow: 19 + 5 × 2 = 29 levels in place of 39.

10. (a) 0.8 GHz: a cycle of 1,250 ps leaves 1,050, and 62 levels need 930. The smallest one is enough. 2 GHz: 500 - 200 = 300 ps, and 18 levels need 270. 2.6 GHz: 385 - 200 = 185 ps, and 11 levels need 165. (b) 16 × 399 = 6,384 gates against 2,464, a difference of 0.08% of the chip. Area does not matter here. Power might, since an adder works in almost every cycle, and the wiring of the fastest one can be a problem in a crowded place. It is also useful to have some time left, because the real delays are known only after the layout.

11. (a) Every error that shows up more rarely than about once in a billion random pairs. The missing input in our 32-bit adder shows in one of 130,000. With 64 bits, some gates of the last step matter only if 32 given columns pass a carry on, and one arrives there. That has a probability of about $2^{-33}$. A billion random pairs then miss the error in about nine of ten cases. (b) Pairs with long carries: *a* and NOT *a* with a carry generated at each possible place, all ones plus 1, and numbers with single 1 bits. (c) To check the description itself, against which the proof was made, and to check everything the proof does not cover: timing, the connection with the rest, and the finished chip, in which a wire can be broken.

12. (a) One stage: 257. Two stages with 16 each: 2 × 17 = 34. Four with 4 each: 4 × 5 = 20. Eight with 2 each: 8 × 3 = 24. (b) Area and energy. The gates have the sizes 1, 2, 4, up to 128, together 255, against 1 + 4 + 16 + 64 = 85 with four stages. (c) Use fewer and smaller stages, for example two, which need 17 in total. It is slower, but nobody waits for it.

If you missed question 1, 2, or 3, reread Sections 18.1 and 18.2. For 4 and 8, reread 18.3; for 5, 6, and 9, 18.4; for 7, 18.5; for 10 and 11, 18.6; and for 12, 18.7.

</details>

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| transistor | 電晶體 | full adder | 全加器 |
| logic gate | 邏輯閘 | ripple-carry adder | 漣波進位加法器 |
| inverter | 反相器 | carry-lookahead | 進位前瞻 |
| combinational circuit | 組合電路 | generate, propagate | 產生、傳遞 |
| truth table | 真值表 | critical path | 關鍵路徑 |
| sum of products | 積之和 | fan-out | 扇出 |
| multiplexer, decoder | 多工器、解碼器 | glitch | 突波 |
| barrel shifter | 桶式移位器 | arithmetic logic unit (ALU) | 算術邏輯單元 |
| Karnaugh map | 卡諾圖 | don't care | 隨意項 |
| synthesis | 合成 | equivalence checking | 等價性檢查 |
| standard cell | 標準元件 | noise margin | 雜訊邊限 |

## References

1. David A. Patterson and John L. Hennessy, *Computer Organization and Design: The Hardware/Software Interface*, RISC-V Edition, 2nd ed., Morgan Kaufmann, 2021. Appendix A, "The Basics of Logic Design": Section A.5, "Constructing a Basic Arithmetic Logic Unit", pp. A-26–A-36; Section A.6, "Faster Addition: Carry Lookahead", pp. A-37–A-46. Builds an ALU bit by bit, also as 32 equal slices, and explains carry lookahead.
2. Sarah L. Harris and David Harris, *Digital Design and Computer Architecture*, RISC-V Edition, Morgan Kaufmann, 2022. Chapter 1, "From Zero to One", pp. 1–52; Chapter 2, "Combinational Logic Design", pp. 53–106; Chapter 5, "Digital Building Blocks", pp. 237–298. Transistors, Boolean algebra, and prefix adders.
3. Ivan Sutherland, Robert F. Sproull, and David Harris, *Logical Effort: Designing Fast CMOS Circuits*, Morgan Kaufmann, 1999. Chapter 1. The book on Section 18.7.
4. Peter M. Kogge and Harold S. Stone, "A Parallel Algorithm for the Efficient Solution of a General Class of Recurrence Equations", *IEEE Transactions on Computers* C-22(8), 1973, pp. 786–793. [doi:10.1109/tc.1973.5009159](https://doi.org/10.1109/tc.1973.5009159). The adder of Table 18.4 connects its groups in this way.
5. Richard P. Brent and H. T. Kung, "A Regular Layout for Parallel Adders", *IEEE Transactions on Computers* C-31(3), 1982, pp. 260–264. [doi:10.1109/tc.1982.1675982](https://doi.org/10.1109/tc.1982.1675982). Worth reading in full: it has five pages.
6. Ian Kuon and Jonathan Rose, "Measuring the Gap Between FPGAs and ASICs", *IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems* 26(2), 2007, pp. 203–215. [doi:10.1109/tcad.2006.884574](https://doi.org/10.1109/tcad.2006.884574). The comparison of FPGAs, for chips with 90 nm.
7. Rajarshi Roy and others, "PrefixRL: Optimization of Parallel Prefix Circuits using Deep Reinforcement Learning", *DAC 2021*, pp. 853–858. [doi:10.1109/dac18074.2021.9586094](https://doi.org/10.1109/dac18074.2021.9586094). The work of NVIDIA. Worth reading in full.
8. Rajarshi Roy, Jonathan Raiman, and Saad Godil, ["Designing Arithmetic Circuits with Deep Reinforcement Learning"](https://developer.nvidia.com/blog/designing-arithmetic-circuits-with-deep-reinforcement-learning/), NVIDIA blog, July 8, 2022. The source of the number of circuits in the Hopper chip, which is the company's own. The search needed over 32,000 hours of computing on graphics processors for 64 bits, so it pays off only for a circuit that is used thousands of times.
