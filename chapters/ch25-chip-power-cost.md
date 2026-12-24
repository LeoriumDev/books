# Chapter 25. Chip implementation, power, and cost

The processor of Chapter 22 is a text file. In this chapter, it becomes a drawing of a chip. We use a real library of gates from a real factory, count the energy of every wire, and calculate what the chip would cost. Three limits appear that no Verilog file shows: wires are slow, switching makes heat, and large chips are rarely without a defect. These limits decide what processors look like today.

By the end of this chapter, you can:

- name the steps from Verilog to a finished chip, and what can go wrong in each;
- explain where the delay of a path comes from, and why placement matters;
- calculate the energy of a wire, a clock, and an operation, and find the largest consumer;
- decide whether a task should run slowly or fast;
- estimate the price of a die from its area, and say when several small dies are cheaper than one large die;
- judge whether an FPGA or a chip of your own is the better choice.

You need Chapters 1, 18, 19, 20, and 22.

## 25.1 Cells

### A catalog of gates

A factory for chips does not accept Verilog. It gives its customers a **standard cell library**: some hundred small finished drawings, one for each gate, with exact numbers for their area, delay, and energy. All cells have the same height, like books on a shelf, so that they can stand in rows. The description of a factory's process, with its rules and its cells, is a **process design kit**, or PDK.

Most PDKs are secret. In 2020, Google and the American factory SkyWater published one for a 130 nm process, called *sky130*. The process is old. The first chips of this kind appeared around 2001. But it is real, and small chips are still made with it. We use a short copy of its library: the high-density cells at the typical corner, 25 °C and 1.8 V.

**Table 25.1** Some cells of the library, at 1.8 V and 25 °C.

| cell | area | capacitance of one input | delay with 2 fF | with 16 fF |
|---|---|---|---|---|
| inverter | 3.8 µm² | 2.3 fF | 46 ps | 126 ps |
| NAND | 3.8 µm² | 2.3 fF | 51 ps | 138 ps |
| NAND, four times as strong | 11.3 µm² | 8.5 fF | 45 ps | 74 ps |
| XOR | 8.8 µm² | 4.3 fF | 117 ps | 309 ps |
| flip-flop (from clock to output) | 20.0 µm² | 1.6 fF | 296 ps | 388 ps |

A **capacitance** tells how much charge an input needs to change its value. Think of the size of a bucket. The unit is the femtofarad, fF. One output usually feeds several inputs and a wire, and it must fill all these buckets. The table shows why *load matters* (Section 18.7): with eight times the load, the same NAND takes almost three times as long. The stronger cell is better there. But it is three times as large, and its own inputs are larger buckets for the gate before it. Figure 25.1 shows the cells side by side.

<figure>
<img src="../figures/fig25-1.svg" width="680" alt="Five cells, drawn to scale. All are 2.72 micrometers high. The inverter and the NAND are 1.4 micrometers wide, the strong NAND 4.2, the XOR 3.2, the flip-flop 7.4. Below, the delays with a load of 2 and of 16 femtofarads: inverter 46 and 126 picoseconds, NAND 51 and 138, strong NAND 45 and 74, XOR 117 and 309, flip-flop 296 and 388.">
<figcaption><b>Figure 25.1</b> The five cells of Table 25.1, drawn to scale, and their delays. All have the same height, so a larger cell is a wider one. With the large load, the strong NAND is the fastest.</figcaption>
</figure>

### Synthesis again

In Section 18.6, Yosys turned Verilog into gates. Now it must choose cells from the library. It does this for the processor of Chapter 22, without its memories. The result has 7,757 cells and an area of 52,279 µm². That is a square of 0.23 mm.

| part | cells | area |
|---|---|---|
| register file | 8,145 | 49,653 µm² |
| ALU | 411 | 2,349 µm² |
| control | 18 | 75 µm² |

(The parts were built separately. Together, the tool saves a little.) The surprise of Chapter 22 is now measured in square micrometers. The part that calculates is a twentieth of the chip. The part that *remembers* is almost everything. This is why companies build a register file from special, denser cells and not from flip-flops.

The tool gets a goal for the delay, too. With a relaxed goal, the slowest path has 5.88 ns, and with a strict one, 4.66 ns, for 1.3% more area. Chips are designed like this: the **constraint** comes first, usually a clock period, and the tools look for the smallest circuit that meets it.

### Check yourself

1. A gate must drive eight inputs of 2.3 fF each. Use Table 25.1: how long does the small NAND take, approximately, and how long the strong one?
2. Why does the tool not simply use the strong cells everywhere?

<details><summary>Answers</summary>

1. 8 × 2.3 = 18.4 fF, a little more than in the last column. So about 150 ps for the small one, and a little more than 74 ps for the strong one, about 80.
2. They are three times as large, and their inputs load the gate before them almost four times as much. That gate becomes slower. Strong cells help only where the load is large.

</details>

## 25.2 Wires

### Placement

The list of cells and their connections is called a **netlist**. It does not say where the cells are. **Placement** decides this. We wrote a small placer for this chapter, about 40 long lines of C. It throws all cells into random places first. Then it tries 20 million small changes: move a cell, or swap two. A change that makes the wires shorter is accepted. One that makes them longer is accepted only sometimes, often in the beginning and rarely at the end. This helps to leave bad arrangements that no single step improves. The method is called **simulated annealing**, after the slow cooling of metal.

| | all wires together | average wire |
|---|---|---|
| random places | 1,889 mm | |
| after 20 million tries | 254 mm | 35 µm |

A quarter of a meter of wire, on a square of 0.28 mm. And this is a very small processor.

<figure>
<img src="../figures/fig25-2.svg" width="680" alt="The processor of Chapter 22 as a chip, 250 micrometers wide. 5,353 cells stand in rows. The flip-flops of the registers fill most of the area. The slowest path runs across the whole chip several times.">
<figcaption><b>Figure 25.2</b> The processor of Chapter 22 in 130 nm cells, placed by our program. (This is the version with clock gates from Section 25.4. The clock wires, the power supply, and the connections to the outside are left out.)</figcaption>
</figure>

### The delay of a wire

A wire has a capacitance, about 0.15 fF for each micrometer here. It also has a resistance. What does this mean for the time? Three effects add up:

1. The gate must fill the wire's bucket, too. In our processor, all wires together have 41 pF, as much as all inputs of all cells (40 pF).
2. The signal needs time along the wire itself. A wire of 1 mm needs 96 ps, a wire of 4 mm 1,464 ps. Four times the length gives about 16 times the delay, because both the resistance and the capacitance grow. The delay of a wire grows with the *square* of its length.
3. A signal that rises slowly makes the next gate slower.

All areas, delays, and energies here come from our own simple flow. It leaves out many things: the clock tree, glitches, the connections to the outside, the detours of real wires, and all improvements after the placement. For all wires, we took 0.15 fF and 1.2 Ω per micrometer, which is typical for the lower layers of this process. A professional tool would get other numbers, but the same order: registers dominate the area, and a clock that is never gated dominates the energy.

Now we time the processor again, with the length of each wire. The slowest path takes 6.85 ns, not 4.66. The wires make it 47% longer. (This is not yet the clock period. Our timing starts when the instruction has arrived, and it treats the data memory as if it answered at once. The two memories of Section 22.5 would be added.) Yosys chose its cells without knowing this. Professional tools therefore repeat: place, measure the wires, choose stronger cells or insert buffers, and place again.

What helps? First, a better layer. These numbers are for the thin lower layers of metal. The upper ones are thicker and wider, and a wire in the top layer of our process has only about a sixtieth of the resistance. But few wires fit there, and the power supply and the clock want them, too. So only the most important long wires go up.

The others need another remedy. Cut the wire of 4 mm into four pieces, with a strong buffer at the beginning of each. One large buffer and the whole wire need 519 + 1,464 = 1,983 ps. With four pieces, each needs 213 + 96 = 309 ps, together 1,236 ps. Such buffers are called **repeaters**. With them, the delay grows only in proportion to the length. A large chip contains a huge number of them, and they use power, too. Figure 25.3 compares the two ways.

<figure>
<img src="../figures/fig25-3.svg" width="680" alt="A wire of 4 millimeters. Driven by one large buffer, it needs 519 picoseconds for the buffer and 1,464 for the wire, together 1,983. Cut into four pieces with a buffer before each, it needs four times 213 plus 96, together 1,236 picoseconds.">
<figcaption><b>Figure 25.3</b> The same 4 mm of wire, whole and in four pieces. The wire time falls from 1,464 ps to 4 × 96 = 384 ps, and this pays for the additional buffers.</figcaption>
</figure>

With each generation, gates became faster, but wires became thinner, and so their resistance grew. This is the reason for many shapes that you will meet: caches in several levels (Chapter 27), many cores in place of one large one, and pipeline stages in which a signal does nothing but travel. The Pentium 4 of Section 23.6 had two of these.

### Timing for all chips, not for one

**Static timing analysis** (Section 19.4) finds the slowest path without simulating anything. It adds the delays along all paths and compares them with the clock period. The difference is the **slack**. If it is negative, the design is not ready.

But which delays? No two transistors are equal. A chip may come from a slow part of the wafer. It may be hot, and its voltage may drop when many gates switch at once. So the library exists in several versions, the **corners**: slow transistors with low voltage at a high temperature, fast ones with high voltage in the cold, and others. The setup condition must hold in the slowest corner. The hold condition must hold in the fastest. Our numbers are for the typical corner. The real chip would get a longer period, perhaps by half.

This margin is waste for most chips, because most are better than the worst. Manufacturers therefore measure each chip and sell the fast ones as a more expensive model. This is called **binning**.

### Check yourself

1. A wire of 2 mm has a delay of 372 ps. What do you expect for 3 mm? How would you make a path of 3 mm faster?
2. A path fails the hold condition in the fast corner. Does a slower clock help?

<details><summary>Answers</summary>

1. 372 × (3/2)² = 837 ps for the wire alone. But something must drive it. A single buffer in front of the whole wire has a large load and needs about 420 ps itself, together about 1,250 ps. With a repeater at each millimeter, it takes 3 × 309 = 927 ps, including the buffers.
2. No. The hold condition does not contain the period (Section 19.2). One must insert delay into the short path. If the chip is already made, nothing helps, except perhaps a lower voltage.

</details>

## 25.3 From a netlist to a product

### The remaining steps

- **Floorplan.** Before the placement, somebody decides the shape of the chip and the places of the large blocks, such as memories, and of the connections to the outside. Good floorplans follow the flow of data. People still do much of this work.
- **Clock tree.** One wire cannot feed 1,024 flip-flops. The clock goes through a tree of buffers, and the tool tries to make all branches equally long. What remains is the skew of Section 19.4.
- **Power grid.** Each cell needs a supply. Wide wires in the upper layers of metal bring it. If too many gates switch at the same place and time, the voltage drops there, and the gates become slow.
- **Routing.** Now the wires get their real places, in several layers of metal, 5 in our process and more than 15 in the newest. Neighboring layers run in crossed directions. If too many wires want to pass through one place, the placement must change.
- **Sign-off.** The last checks: timing in all corners, with the real wires. Does the drawing follow all the factory's rules (*design rule check*, DRC)? Does it contain the same circuit as the netlist (*layout versus schematic*, LVS)? Has synthesis kept the function (*equivalence check*, Section 18.6)?
- **Tapeout.** The drawing goes to the factory, which makes a set of **masks**, one or more for each layer. From now on, an error costs months. The wafers come back after two to four months.
- **Test.** Each die is tested on the wafer, and again in its package. The tests look for defects of *manufacturing*, not of design. For this purpose, the flip-flops are connected to long chains, so that a tester can write and read all of them. This is the **scan chain**.

These steps are done by large commercial programs, mostly from Cadence, Synopsys, and Siemens. Since the opening of sky130, there is also a complete path with free programs, named OpenROAD and OpenLane. Projects such as Tiny Tapeout collect hundreds of small designs from students and hobbyists on one chip and share the cost.

### A chip that is already finished

There is another way to get your circuit. An **FPGA** is a chip that somebody else has manufactured. It contains thousands of small tables, called **LUTs** (*lookup tables*), flip-flops, and a network of wires with switches between them. A LUT with 4 inputs is a memory of 16 bits. It can be any function of 4 inputs: just write its truth table into it. A file sets all tables and all switches. Loading it takes less than a second. Figure 25.4 shows one LUT with two different contents.

<figure>
<img src="../figures/fig25-4.svg" width="680" alt="A lookup table with four inputs is a memory of 16 bits. The inputs 1011 choose cell 11. If the memory holds the truth table of a four-input XOR, the output is 1. If it holds the table of a four-input AND, in which only the last cell is 1, the output is 0.">
<figcaption><b>Figure 25.4</b> A LUT with 4 inputs. The inputs are the address, and the bit at this place is the output.</figcaption>
</figure>

We translated the processor for two families of FPGAs. For the iCE40, it needs 2,126 LUTs and 1,024 flip-flops. For the ECP5, about 900 LUTs, if one also counts those that work as adders and memories, and only 32 flip-flops. Why so few? In this family, a LUT can also serve as a small memory, and the tool builds the register file from such memories. A design in Verilog is portable. A *good* one still knows its target.

The price of the flexibility was measured carefully once. Ian Kuon and Jonathan Rose compared both ways for the same designs in 90 nm processes, in 2007. With logic only, the FPGA needed about 35 times the area, was 3 to 4 times slower, and needed about 14 times the switching energy. Finished blocks inside an FPGA, for memories and multiplications, make the difference in area smaller. The numbers are old, but the reason is not: most of an FPGA is wires, switches, and the memory that controls them.

There is a middle way for the description, too. **High-level synthesis** makes hardware from a restricted form of C. The tool chooses which operation runs in which cycle. This saves time for filters and matrix calculations. But the programmer must still think about hardware, or the result is large and slow.

### Check yourself

1. How many different functions can a LUT with 4 inputs implement?
2. In which step would each of these errors be found? (a) The register file is too far from the ALU. (b) `slt` gives a wrong result after an overflow. (c) A speck of dust has cut a wire on one die.

<details><summary>Answers</summary>

1. $2^{16}$ = 65,536, one for each content of the 16 bits.
2. (a) In timing analysis after placement. (b) Hopefully long before, by verification of the Verilog (Section 22.4). None of the steps above looks for it, because the wrong function is translated perfectly. (c) In the test of the dies.

</details>

## 25.4 Energy

### Filling a bucket

Each time a wire changes from 0 to 1, the supply fills its capacitance *C* with charge. The supply delivers the energy *CV*². Half of it becomes heat in the transistors at once. The other half is stored, and becomes heat when the wire falls back to 0. So each change costs, on average,

```math
E = \frac{1}{2}\,C\,V^2
```

An example from our library: an output with a wire of 35 µm and two inputs has 5.3 + 4.6 ≈ 10 fF. One change at 1.8 V costs ½ × 10 fF × 3.24 V² = 16 fJ. That is nothing. But there are thousands of wires, and hundreds of millions of cycles per second. The *inside* of a cell uses energy as well when it switches. The library has tables for this.

Energy and power are easily confused. **Energy**, in joules, is what a task costs. It empties the battery, and it is on the bill. **Power**, in watts, is energy per second. It decides how hot the chip gets. Half the power for twice the time is the same energy.

To compare two designs, energy alone is not enough, because the slowest one may need the least. A common compromise is the **energy-delay product**, energy times time. The smaller, the better.

### Where it goes

We simulated the cells of the processor with random programs and counted each change of each wire. The average is 73 pJ per clock cycle.

<figure>
<img src="../figures/fig25-5.svg" width="680" alt="Energy per clock cycle in picojoules. Without clock gating 73: 47 for the clock and 26 for data. With clock gating 23: 4 for the clock and 19 for data.">
<figcaption><b>Figure 25.5</b> Energy per cycle of the processor without its memories, 130 nm, 1.8 V. The buffers and wires of the clock tree are not included, nor are glitches.</figcaption>
</figure>

Almost two thirds go into the clock! It is easy to see why. A data wire changes in some cycles. The clock changes twice in *every* cycle, and it goes to all 1,024 flip-flops. Yet in one cycle, at most one of the 31 registers gets a new value. The other 30 are told 100 million times per second to keep what they have.

### Clock gating

So we stop their clock. An enable signal (Section 19.1) usually chooses with a multiplexer between the old and the new value. Instead, a small cell passes the clock on or holds it back. It is called a **clock gate**. A simple AND gate would be dangerous: if the enable signal changes while the clock is 1, a short false pulse appears. The cell from the library contains a latch, which prevents this. Figure 25.6 compares the two.

<figure>
<img src="../figures/fig25-6.svg" width="680" alt="Five clock cycles. The enable signal rises and falls while the clock is 1. A plain AND gate gives a short false pulse when enable rises, and cuts another pulse short when it falls. The clock gate looks at enable only while the clock is 0. It passes exactly two whole pulses.">
<figcaption><b>Figure 25.6</b> The enable signal changes while the clock is 1. The AND gate passes this change on at once. The latch in the clock gate takes a new value only while the clock is 0.</figcaption>
</figure>

Yosys can do this change by itself. The result:

| | without | with clock gates |
|---|---|---|
| cells | 7,757 | 5,353 |
| area | 52,279 µm² | 42,231 µm² |
| slowest path, with wires | 6.85 ns | 7.09 ns |
| energy per cycle | 73.2 pJ | 23.2 pJ |

A third of the energy, and even a smaller chip, because 31 clock gates replace 992 multiplexers. Improvements of this size are rare in this book. There is a price, though. The clock now has gates in its tree, so the skew is harder to control. Each gate drives 32 flip-flops and delays their clock by almost 1 ns, which explains the longer path in the table. Real tools take stronger gates and delay the clock of the other registers, too. And the enable signal must be ready earlier than data, because it must arrive before the clock reaches the *gate*, and the flip-flops see the clock only later. All tools do it automatically today. Yet designers still write enable signals with care, because the tool can only stop a register if the Verilog says when it is not needed.

This also puts a price on Chapter 23. Each flip-flop with an ungated clock costs 46 fJ per cycle. The pipeline registers have about 360 of them, so they would add 16 pJ to the 23 pJ of every cycle. More stages mean more of this. You now see with real numbers why the best depth became so much smaller when power counted (Section 23.6).

The same idea works at every scale: *do not move what you do not need.* If the shifter is idle, keep its inputs still. If the values on a bus alternate a lot, send some of them inverted (Lab 25). And if a whole core has nothing to do, stop its entire clock. The RISC-V instruction `wfi`, *wait for interrupt*, asks for this.

### Check yourself

1. Our processor with clock gates needs 23.2 pJ per cycle. What is its power at 100 MHz?
2. An engineer says: "Our new version needs only 80% of the power." Which question do you ask?

<details><summary>Answers</summary>

1. 23.2 × 10⁻¹² J × 100 × 10⁶ per second = 2.3 mW.
2. "And how long does it take for the same task?" With 80% of the power and 130% of the time, the energy is 104%. The new version is worse for the battery, though its chip stays cooler.

</details>

## 25.5 Voltage, leakage, and heat

### Slower and cheaper

The energy of switching contains *V*². So the most powerful knob is the voltage. With a lower voltage, transistors carry less current, and the gates become slower. So voltage and clock rate must go down together. This is **dynamic voltage and frequency scaling**, or DVFS. Each allowed pair is an *operating point*.

At 80% of the voltage and 80% of the clock rate, the power of switching is 0.8³ = 51%. The task takes 1/0.8 = 125% of the time. The energy is 0.8² = 64%. So work that is not urgent should run slowly?

### The dripping faucet

Not without limits. A transistor that is switched off still lets a small current through. This **leakage** flows all the time, also in gates that do nothing. In our 130 nm chip, it is almost nothing: 19 nW, against milliwatts for switching. That is a gift of the old process. In newer ones, transistors are switched by lower voltages, and they do not close as tightly. There, a tenth to a third of the power is leakage in many designs, and more in a hot chip. (This is a rough range. It depends strongly on the process, the temperature, and the design.) Heat increases the leakage, and leakage makes heat.

Leakage costs energy per *second*, not per operation. If the task takes longer, it leaks longer. So there is a voltage at which the energy is smallest. Figure 25.7 shows it for a simple model, in which a fifth of the energy is leakage at 1 V. The model also needs a rule for the speed. A transistor conducts well only above a certain voltage, the **threshold voltage**, here 0.35 V. The closer the supply comes to it, the slower the gates become. The exponent 1.3 in the figure is a usual value for small transistors, and the sign ∝ means "is proportional to".

<figure>
<img src="../figures/fig25-7.svg" width="680" alt="Energy of a task against the supply voltage. The switching part falls with the square of the voltage. The leakage part grows at low voltage, because the task takes longer. The sum is smallest at 0.54 volts, with 38 percent of the speed.">
<figcaption><b>Figure 25.7</b> A model: switching ∝ <i>V</i>², delay ∝ <i>V</i> / (<i>V</i> - 0.35)<sup>1.3</sup>, leakage power ∝ <i>V</i>. At 1 V, the energy is 1, and 20% of it is leakage.</figcaption>
</figure>

The least energy is at 0.54 V: 52% of the energy, at 38% of the speed. Sensors that measure something once per minute run near this point. Below it, the energy goes *up* again.

### Race to sleep

A processor is not alone. While it calculates, the memory, the display, and the regulators work, too. Suppose the rest of the system needs as much power as the processor at 1 V, and can go to sleep when the task is finished. Then the model gives a different optimum: 0.90 V, 89% of the speed. If the rest needs only 30%, it is 0.72 V. So the right speed depends on what can be switched off afterward. The strategy *run fast, then sleep* is called **race to idle**, or race to sleep. Figure 25.8 compares two speeds for the first case.

<figure>
<img src="../figures/fig25-8.svg" width="680" alt="Power against time for the same task, with a rest of the system that needs the power 1. At 0.54 volts, the processor needs little, but the rest must stay awake 2.6 times as long, and the energy is 3.15 together. At 0.90 volts, the task is finished after 1.1 and everything sleeps. The energy is 1.97 together.">
<figcaption><b>Figure 25.8</b> The same task at two voltages, when the rest of the system needs as much power as the processor at 1 V. The slow run saves energy in the processor, but the rest stays awake for too long.</figcaption>
</figure>

An operating system decides this many times per second. Linux has a part that chooses the clock rate from the load: about 1.25 times what the current load would need. The rest is a reserve for sudden work. For a mixture of large and small cores, it also has a table of the energy at each operating point, and puts a task where it costs least.

And when there is nothing to do? The clock can be stopped within some nanoseconds, but the leakage remains. A block can also be disconnected from the supply, with a large transistor as a switch. This is **power gating**. Then its registers lose their values, and they must be saved before. So it pays only for a longer pause. If switching off and on costs 20 µJ and the block leaks 100 mW, the pause must be longer than

$$\frac{20\ \text{µJ}}{100\ \text{mW}} = 200\ \text{µs}.$$

Nobody knows how long a pause will be. So the operating system must guess, from the timers that are set and from the pauses before. A wrong guess costs energy or time.

### The dark part of a chip

Cooling is the last limit. A chip in a phone may produce a few watts, before the phone becomes too hot to hold. A server processor with a large cooler may produce some hundred. This limit for continuous work is called **TDP**, the *thermal design power*. For some seconds, a chip can exceed it, because heating up takes time. This is why a benchmark of ten seconds may tell you little about a render job of an hour.

Section 1.8 told how Dennard scaling ended. The consequence was worked out in 2011 by Hadi Esmaeilzadeh and four colleagues, in the paper "Dark Silicon and the End of Multicore Scaling". They combined three models: how transistors would develop until 8 nm, what performance the best cores achieve with a given power and area, and how programs profit from many cores. With a fixed area and a fixed power, they asked for the best possible chip of each generation. Their result: at 22 nm, 21% of the chip must stay dark, and at 8 nm more than half. After five generations, programs would run 7.9 times as fast on average, not 32 times.

Was it right? Two limits of the study should be known. It assumed ordinary cores, and programs that existed then. And it depended on forecasts. The 7.9 times come from the industry's own forecast, which the authors called optimistic. With a more careful one, they found only 3.7 times. But the direction was right, and you can see the answer on every modern chip. If not everything can be active at once, one builds many *different* parts and uses the right one: a circuit for video, one for neural networks, one for encryption, small cores and large ones. A dark circuit costs area, but no power. So the end of cheap power is the reason for the specialization that you met in Section 1.8.

### Check yourself

1. At 0.7 V, our model runs at 64% of the speed with 61% of the energy. What is the average power, compared with 1 V?
2. A phone receives a message and works for 2 ms. Then it waits 50 µs for the memory card, and works again. Should it use power gating in this pause, with the numbers above?

<details><summary>Answers</summary>

1. Energy divided by time: 0.61 / (1/0.64) = 0.61 × 0.64 = 39%.
2. No. The pause is shorter than 200 µs. Stopping the clock is enough.

</details>

## 25.6 Cost

### Dies on a wafer

Chips are made on round disks of silicon, the **wafers**, 30 cm in diameter. A finished wafer is cut into dies. How many fit? Divide the area of the wafer by the area *A* of a die. Then subtract those that are cut by the edge of the wafer with its diameter *d*. Their number is about the length of the edge, divided by the diagonal of a die:

$$N = \frac{\pi d^2}{4A} - \frac{\pi d}{\sqrt{2A}}$$

For *d* = 30 cm and *A* = 1 cm², this is 707 - 67 = 640.

### Yield

A speck of dust or an error in one of the many hundred steps can destroy a die. Let *D* be the average number of such defects per cm². If they fall at random, like raindrops on tiles, a die of the area *A* stays free of them with the probability

$$\text{yield} = e^{-A D}.$$

Where does this come from? Cut the die into a million tiny squares. Each is hit with the probability *AD* / 1,000,000. All must stay free: $(1 - AD/10^6)^{10^6}$, and this is $e^{-AD}$. The formula has a simple consequence: a die of 2 cm² has the *square* of the yield of a die of 1 cm². Figure 25.9 shows the raindrops on small and on large tiles.

<figure>
<img src="../figures/fig25-9.svg" width="680" alt="Two wafers with the same 71 defects. With dies of 1 square centimeter, 590 of 648 are good, 91 percent. With dies of 8 square centimeters, 31 of 68 are good, 46 percent.">
<figcaption><b>Figure 25.9</b> Defects thrown at random on a wafer of 30 cm, 0.1 per cm². This is one throw. On average, the formula gives 90% for dies of 1 cm² and 45% for dies of 8 cm².</figcaption>
</figure>

What are real numbers? They are secrets, but some become known. In 2020, the factory TSMC showed 0.10 to 0.11 defects per cm² for its new 5 nm process, and expected less later. Analysts estimate prices of about \$17,000 for a wafer of this kind, \$3,000 to \$5,000 for 28 nm, and \$18,000 to \$20,000 for 3 nm. The companies confirm none of these prices. We calculate with \$17,000 and *D* = 0.1.

**Table 25.2** Price of a die without defects.

| area | dies per wafer | yield | price |
|---|---|---|---|
| 0.5 cm² | 1,319 | 95% | \$14 |
| 1 cm² | 640 | 90% | \$29 |
| 2 cm² | 306 | 82% | \$68 |
| 4 cm² | 143 | 67% | \$177 |
| 8 cm² | 65 | 45% | \$584 |

From 1 to 8 cm², the area grows by a factor of 8, and the price by a factor of 20. No die can be larger than about 8.6 cm², because the machine that exposes the wafer has a window of 26 × 33 mm.

Real defects are not spread evenly. They come in groups, and so real yields of large dies are better than this formula says. Designers also fight back. A memory gets some spare rows that replace broken ones. A processor with eight cores and one defect is sold as one with six. For a chip with 80 equal parts, one plans from the start that a few may be broken. This is why the parts of the largest chips are so regular.

### Chiplets

If large dies are so expensive, why not cut the product into several small dies in one package? Section 1.8 mentioned these **chiplets**. Now we can calculate. We assume: 10% more area in each chiplet for the connections, \$2 for testing it before the assembly, \$10 for the package and \$4 more per die, and 99% success in mounting each die.

<figure>
<img src="../figures/fig25-10.svg" width="680" alt="Price of a product against the number of chiplets. With 8 square centimeters of circuits, it falls from 604 dollars for one die to 343 for six. With 2 square centimeters, one die is best, 83 dollars.">
<figcaption><b>Figure 25.10</b> Price of a working product against the number of dies, for three sizes. The large dots mark the best choice.</figcaption>
</figure>

For 8 cm² of circuits, six dies cost \$343, and one costs \$604. (That is the \$584 of Table 25.2 plus \$14 for the package, divided by 0.99.) For 2 cm², one die is best. Notice what really brings the gain. Cutting alone gives nothing: if four quarters go blindly into one package, all four must be good, and the probability is the same as before. The gain comes from the *test before assembly*. Then one defect costs a quarter and not the whole.

Three more reasons are not in the formula. The parts can come from different processes: memory interfaces hardly shrink any more, so they can stay in an older, cheaper one. The same chiplet can be used in many products, from a desktop to a server. And a product can be larger than the machine's window. The price is paid at the borders. A signal between two dies needs more time and several times the energy of one inside. So the cut must go where little data flows. A cut through the middle of a core would be useless.

One can also stack dies on top of each other, with vertical wires through the silicon. The memory of large accelerators for neural networks (*high-bandwidth memory*) is built like this. The wires are short and there are thousands of them. But the heat of the lower dies must pass through the upper ones.

### The first chip and the millionth

All this was the price of *one more* chip. The first one is much more expensive. A set of masks costs some hundred thousand dollars for 130 nm, and several million for 5 nm. Estimates differ by a factor of 2 to 3. Then there are the engineers, the programs, and blocks bought from others, often far more than the masks. These costs come once, no matter how many chips are sold. They are the **NRE**, *non-recurring engineering*.

Suppose an FPGA for a product costs \$65. A chip of its own would cost \$5 each, but \$3 million in NRE. The chip is cheaper from

$$\frac{3{,}000{,}000}{65 - 5} = 50{,}000\ \text{pieces}.$$

For 2,000 machines in hospitals, take the FPGA. For ten million phones, make the chip. This also explains who builds processors of their own. Large cloud companies do it, because they buy from themselves in large numbers and know exactly what their programs need.

### Check yourself

1. A process has a yield of 80% for dies of 1 cm². What yield do you expect for 3 cm²?
2. In the example with the FPGA, the expected number of sales is 60,000, but nobody is sure. What would you do?

<details><summary>Answers</summary>

1. 0.8³ = 51%.
2. The gain of the chip would be only 10,000 × 60 = \$600,000, against a risk of 3 million if the product fails, and the chip arrives a year later and cannot be corrected. Many would start with the FPGA, and make the chip when the sales are known.

</details>

## Summary

- Synthesis chooses cells from the library of a factory. The delay of a cell depends on its load.
- Wires have a capacitance and a resistance. In our processor, they make the slowest path 47% longer. The delay of a wire grows with the square of its length, and repeaters help.
- Each change of a wire costs ½*CV*². In a simple processor, the clock is the largest consumer. Clock gating reduced the energy to a third.
- A lower voltage saves energy, until the leakage wins. If the rest of the system can sleep, faster may be better.
- Power limits how much of a chip can be active at once. This leads to specialized parts.
- The price of a die grows faster than its area. Chiplets help because they are tested before the assembly.
- A chip of your own is worth it only for large numbers.

This chapter leaves out how transistors work inside, how lithography works, the details of thermal design and of packages, yield formulas for defects that come in groups, the operating points of a real laptop, and the long-term trends of bandwidth and latency.

## Lab 25. Watts and dollars

The files are in [lab-25.zip](https://leorium.com/arch/downloads/lab-25.zip). The file `chip.h` describes all functions.

1. **Predictions.** Fill in `predict.h`.
2. **A bus that changes less.** Count the changes of eight wires. Then add a ninth wire that says "inverted". You find the rule in `chip.h`. How much does it save for random bytes?
3. **The price of a chip.** Dies, yield, price, and the best number of chiplets.
4. **Speed or sleep.** Choose the best operating point for a task with a deadline, while the rest of the system also needs power.
5. **A smaller circuit.** The module in `unit.v` can add, subtract, and find the minimum and the maximum. It works, but it has an area of 1,340 µm². Get below 1,100, with at most 2,900 ps. Yosys proves whether your circuit still does the same as `ref.v`, for all inputs.

Run the tests with `sh run.sh`. At the start, 2 of 23 checks pass.

Then one task without a test. Take a number from this chapter that you do not believe. Change one assumption behind it, for example the voltage, the capacitance of a wire, or the defect density. Write down first what you expect, and then calculate the number again with the formulas of this chapter.

<details><summary>Hints</summary>

- `x ^ y` has a 1 wherever two bytes differ. `x &= x - 1` deletes the lowest 1 of a number. Try it with 12.
- The ninth wire also costs energy when it changes. The rule in `chip.h` ignores this when it decides, but the count includes it.
- In `product`, one failure of the assembly loses all dies and the package. So divide the whole price by the probability that all goes well.
- In Part 4, the time until the deadline is always the same. Write down the energy for the two phases.
- For Part 5, think of the ALU of Section 18.5. *a* < *b* is visible in the carry of *a* - *b*. How many adders do you need?

</details>

## Quiz 25

Allow 50 minutes, on paper, without a computer. A calculator is allowed. Questions 9 to 12 are of the kind that a graduate course asks.

1. What does a standard cell library contain, and who makes it?
2. Put these steps in the right order: routing, synthesis, tapeout, placement, test of the dies, sign-off.
3. A wire of 1 mm has a delay of 96 ps. Estimate the delay of a wire of 5 mm without repeaters.
4. Why does a clock use so much energy, although it does no calculation?
5. A chip runs at 1.0 V and 2 GHz and needs 10 W, all for switching. What does it need at 0.9 V and 1.8 GHz? How does the energy of a task change?
6. A process has 0.2 defects per cm². What is the yield of a die of 1.5 cm²? ($e^{-0.3}$ = 0.74)
7. Why does cutting a chip into four chiplets save nothing if the chiplets are not tested before the assembly?
8. Name two advantages of an FPGA over a chip of your own, and two disadvantages.
9. A processor needs 4 W for switching and 1 W for leakage at 1.0 V and 2 GHz. A task needs 2 × 10⁹ cycles. (a) Calculate the time and the energy. (b) The same at 0.8 V and 1.5 GHz. The leakage power is proportional to the voltage. (c) While the task runs, a display controller needs another 3 W, and it sleeps afterward. Which point is better now? (d) At which power of the rest are both equal?
10. A company sells a chip of 6 cm² with 60 equal calculating units, which fill 5 cm². The other 1 cm² is needed in any case. *D* = 0.1 per cm². (a) What is the yield if everything must work? (b) What is it if up to two of the 60 units may be broken? Assume that a unit is broken with the probability 0.0083. The probabilities for exactly 0, 1, and 2 broken units are 0.607, 0.305, and 0.075. (c) What does the customer lose, and what does the company gain?
11. You review the plan for a chip for a smart watch. It says: "Our design uses 30% less power than the old one. We measured this at full load, with the voltage of 0.8 V, in the typical corner, for ten seconds." Name four questions that you would ask, and say why.
12. An engineer proposes to stop the clock of a large multiplier whenever it is not used. The enable signal is known only 100 ps before the clock edge, and the multiplier is used in 60% of all cycles. Another one proposes power gating for the same multiplier. Discuss both. What information do you need, and what would you do?

<details><summary>Answers</summary>

1. Finished drawings of gates and flip-flops, with their area, capacitances, tables of delay and energy, and the function. The factory makes it, or a company that works with the factory.
2. Synthesis, placement, routing, sign-off, tapeout, test of the dies.
3. 96 × 25 = 2,400 ps.
4. It changes twice in every cycle, and it reaches every flip-flop, whether the value changes or not.
5. The power is 10 × 0.9² × 0.9 = 7.3 W. The energy of the task falls to 0.9² = 81%.
6. $e^{-0.2 \times 1.5}$ = 74%.
7. The product works only if all four are good. The probability of this is $(e^{-AD/4})^4 = e^{-AD}$, as before.
8. No NRE for masks, and the design can be changed after the sale. It is also available at once. But it is slower, needs more energy, and costs more per piece.
9. (a) 1 s, 5 J. (b) 2/1.5 = 1.33 s. Switching: 4 × 0.64 × 0.75 = 1.92 W. Leakage: 0.8 W. Together 2.72 W × 1.33 s = 3.63 J. (c) At 2 GHz: 8 W × 1 s = 8 J. At 1.5 GHz: 5.72 × 1.33 = 7.63 J. The slow point is still better. (d) 5 + *r* = 3.63 + 1.33 *r*, so *r* = 1.37 / 0.333 = 4.1 W.
10. (a) $e^{-0.6}$ = 55%. (b) The common part must work: $e^{-0.1}$ = 0.905. The units: 0.607 + 0.305 + 0.075 = 0.987. Together 89%. (c) The customer gets 58 units, 3% less performance. The company gets 1.6 times as many chips from each wafer. If all chips are sold with 58 units, all customers get the same product.
11. For example: How long does the task take? Less power is not less energy. What does it need when it is idle? A watch sleeps almost all the time, so leakage decides. What happens in a hot, leaky corner, on a wrist in summer? Was ten seconds long enough to get warm? Which program was measured, and does a watch run it? Is the rest of the system included, such as display and radio?
12. Clock gating: if the enable arrives too late for the clock gate, the slowest path becomes longer. One could calculate it one cycle earlier, from the decoded instruction, or use the last value that is known safely and accept some useless clocks. With 60% use, at most 40% of the clock energy can be saved. Keeping the inputs of the multiplier still could save more, because its logic is large and switches a lot. Power gating: the pauses are only a few cycles long, and the break-even time is usually far longer. So no, except when a program does not multiply for a long time. One needs: the energy of the clock and of the logic of the multiplier, its leakage, the lengths of the pauses in real programs, and the timing of the enable signal.

</details>

If you missed question 1 or 2, read Sections 25.1 and 25.3 again; for 3, Section 25.2; for 4 and 12, 25.4; for 5, 9, and 11, 25.5; and for 6, 7, 8, and 10, 25.6 and 25.3.

## Key terms

| term | 中文 | term | 中文 |
|---|---|---|---|
| standard cell | 標準單元 | process design kit (PDK) | 製程設計套件 |
| capacitance | 電容 | netlist | 網表 |
| placement and routing | 布局與繞線 | static timing analysis | 靜態時序分析 |
| slack | 時序裕量 | corner | 製程角 |
| repeater | 中繼器 | tapeout | 下線（投片） |
| mask | 光罩 | scan chain | 掃描鏈 |
| FPGA | 現場可程式化邏輯閘陣列 | lookup table (LUT) | 查找表 |
| clock gating | 時脈閘控 | power gating | 電源閘控 |
| leakage | 漏電流 | DVFS | 動態電壓頻率調整 |
| dark silicon | 暗矽 | thermal design power | 熱設計功耗 |
| wafer, die | 晶圓、晶粒 | yield | 良率 |
| chiplet | 小晶片 | non-recurring engineering | 一次性工程費用 |

## References

1. John L. Hennessy and David A. Patterson, *Computer Architecture: A Quantitative Approach*, 6th ed., Morgan Kaufmann, 2019. Section 1.6, "Trends in Cost", pp. 29–36. The formulas for dies per wafer and yield, which many textbooks have. Its yield formula also contains the number of critical steps.
2. Hadi Esmaeilzadeh, Emily Blem, Renee St. Amant, Karthikeyan Sankaralingam, and Doug Burger, "Dark Silicon and the End of Multicore Scaling", *ISCA 2011*, pp. 365–376. [doi:10.1145/2000064.2000108](https://doi.org/10.1145/2000064.2000108). Worth reading in full. It shows how to combine simple models into a forecast. Ask at each step what the authors assume.
3. Ian Kuon and Jonathan Rose, "Measuring the Gap Between FPGAs and ASICs", *IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems* 26(2), 2007, pp. 203–215. [doi:10.1109/tcad.2006.884574](https://doi.org/10.1109/tcad.2006.884574). Worth reading in full, as an example of a careful comparison. It is about 90 nm and one family of FPGAs.
4. Google and SkyWater Technology, [SkyWater Open Source PDK](https://github.com/google/skywater-pdk) (sky130), Apache license 2.0. The cell library.
5. Ian Cutress, ["'Better Yield on 5nm than 7nm': TSMC Update on Defect Rates for N5"](https://www.anandtech.com/show/16028), AnandTech, August 25, 2020. The defect density of the 5 nm process, from a TSMC event.
6. Saif M. Khan and Alexander Mann, ["AI Chips: What They Are and Why They Matter"](https://cset.georgetown.edu/publication/ai-chips-what-they-are-and-why-they-matter/), CSET, Georgetown University, April 2020. The \$17,000 for a wafer is their estimate. The other prices of wafers and masks are estimates of analysts from 2023 to 2025.
7. The Linux kernel documentation, ["Schedutil"](https://docs.kernel.org/scheduler/schedutil.html). The rule with the factor 1.25.
