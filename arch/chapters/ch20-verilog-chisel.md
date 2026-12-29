# Chapter 20. Hardware description languages: Verilog and Chisel

Nobody draws a processor gate by gate. Engineers write text, and tools turn it into gates (Section 18.6). The text looks like a program, with variables, `if`, and `+`. This similarity is a trap. A program is a list of steps. A hardware description is a list of parts that all work at the same time. This chapter teaches the language that most chips are written in, and a newer one that *generates* hardware. Half of the chapter is about a different question: how do you find out that your circuit is wrong?

By the end of this chapter, you can:

- read and write circuits in Verilog, with and without registers;
- predict what `=` and `<=` do, in a simulator and in the finished circuit;
- name the mistakes that compile without a warning, and protect yourself against them;
- write a testbench that checks itself, and judge how much it can find;
- explain what a solver can prove about a circuit, and where it stops;
- describe how a whole processor is tested;
- read a hardware generator in Chisel, and say what it gives and costs.

You need Chapters 18 and 19. For the lab, you need the free simulator Icarus Verilog (`brew install icarus-verilog` on a Mac).

## 20.1 Circuits as text

### Modules and wires

A Verilog **module** is a box with named inputs and outputs. Inside, `assign` connects a wire to the output of some logic:

```verilog
module majority(input a, b, c, output y);
  assign y = a & b | a & c | b & c;
endmodule
```

This does not say "calculate *y* now". It says that *y* is always connected to these gates. If *a* changes, *y* changes, at any time. So the order of several `assign` lines does not matter, just as the order in which you list the parts of a machine does not matter.

A wire can have many bits. `input [7:0] in` is a bundle of eight, with bit 7 at the top. Some operators beyond those of C:

- `{a, b}` puts bits side by side. `{x, 1'b0}` is *x* with a 0 behind it, which is 2*x*.
- `s[9:2]` takes bits 9 to 2.
- `8'd200` is a constant with 8 bits and the decimal value 200. `4'b1011` is written in binary.

### Logic with cases

For choices, one can write the logic as a block:

```verilog
always @*
  case (op)
    0: y = a + b;
    1: y = a - b;
    default: y = a & b;
  endcase
```

`always @*` means "whenever an input changes". Again, this is not a program that runs in the chip. The tool builds the adder, the subtractor, and the AND, and a multiplexer that selects. It is the ALU of Section 18.5.

A small historical trap: a signal that is written inside an `always` block must be declared as `reg`. This does *not* make it a register. Whether it becomes one depends only on the clock, as the next section shows. Newer code uses the word `logic` for both.

### Boxes in boxes

A module can contain others:

```verilog
majority m1(.a(x), .b(y), .c(z), .y(result));
```

This is not a call. It places one more copy of the circuit on the chip. Write the line ten times, and you pay ten times the area. `.a(x)` connects the input `a` of the box to our wire `x`. Always write these names. Without them, the order decides, and two exchanged inputs of the same width go unnoticed.

**Table 20.1** What the tool builds.

| text | circuit |
|---|---|
| `assign y = s ? a : b;` | a multiplexer |
| `assign y = a + b;` | an adder |
| `assign y = {a[6:0], 1'b0};` | only wires |
| `assign y = a << n;` | a barrel shifter |
| `always @(posedge clk) q <= d;` | flip-flops |
| a loop with a fixed number of rounds | the body, copied that many times |
| `assign y = a / b;` | a very large and slow divider |

### Parameters and loops

A module can have **parameters**, values that are fixed when a copy is placed. And `generate` places parts in a loop. Together they make one text for many circuits. This module delays its input by *N* cycles:

```verilog
module delay #(parameter N = 4, WIDTH = 8) (
  input clk, input [WIDTH-1:0] in, output [WIDTH-1:0] out
);
  wire [WIDTH-1:0] step [0:N];
  assign step[0] = in;
  assign out = step[N];
  genvar i;
  generate
    for (i = 0; i < N; i = i + 1) begin : stage
      reg [WIDTH-1:0] q;
      always @(posedge clk) q <= step[i];
      assign step[i+1] = q;
    end
  endgenerate
endmodule
```

`delay #(.N(4), .WIDTH(8)) d(...)` places four registers of 8 bits, 32 flip-flops. The loop runs while the tool reads the text. On the chip, there is no loop and no *i*, only four registers in a row. `genvar` marks such a variable. `begin` and `end` do the work of `{` and `}` in C. `wire [7:0] step [0:4]` is an array of five wires with 8 bits each, `step[0]` to `step[4]`. The loop body needs a name, here `stage`, so that tools can name the copies: `stage[0].q`, `stage[1].q`, and so on. Figure 20.1 shows the result.

<figure>
<img src="../figures/fig20-1.svg" width="680" alt="Four registers of 8 bits in a row. The input in is the wire step[0]. The register of round i is stage[i].q. It takes step[i] and drives step[i+1]. The output out is step[4]. All four registers have the same clock.">
<figcaption><b>Figure 20.1</b> What the loop leaves on the chip for <i>N</i> = 4. Each round adds one register and one wire.</figcaption>
</figure>

Not everything in the language can be built. `#5` waits for 5 units of time, `$display` prints, and `initial` acts at the start of a simulation. These exist for tests. The part that tools can turn into gates is called the **synthesizable** subset.

### Check yourself

1. Which gates does `assign y = {x[3:0], x[7:4]};` need, if *x* has 8 bits?
2. A colleague places the same module three times "because it is used by three others". When is this right, and when is one copy enough?

<details><summary>Answers</summary>

1. None. It exchanges the two halves, which is only a matter of wires.
2. Three copies are right if all three users need it in the same cycle. If they never need it at the same time, one copy with multiplexers in front may be enough.

</details>

## 20.2 Registers in Verilog

### Two kinds of assignment

`always @(posedge clk)` describes what happens at the rising edge. Inside such a block, use `<=`. All right sides are calculated from the old values. Then all left sides change together, like real flip-flops (Section 19.1). Two registers can exchange their values without a helper:

```verilog
always @(posedge clk) begin
  x <= y;
  y <= x;
end
```

With `=`, the assignment takes effect at once, as in C. Then `x = y; y = x;` leaves the value of *y* in both. The tools obey. For `a = d; b = a;` Yosys builds *one* flip-flop, and for `a <= d; b <= a;` it builds two in a row. Figure 20.2 shows both circuits.

<figure>
<img src="../figures/fig20-2.svg" width="680" alt="Left, with the assignments a &lt;= d and b &lt;= a: two registers in a row. For d = 5, 7, 9, a holds 5, 7, 9 and b holds 0, 5, 7. Right, with a = d and b = a: one register whose output has both names. a and b both hold 5, 7, 9.">
<figcaption><b>Figure 20.2</b> Two circuits from almost the same text. On the left, <i>b</i> is one edge behind <i>a</i>. Both registers start with 0.</figcaption>
</figure>

The usual rule is simple. Use `<=` in blocks with a clock and `=` in blocks without one. Never write the same signal in two blocks.

### An example for the whole chapter

A sensor delivers a value now and then, and each value is noisy. We want to smooth it: each output is a quarter of the new value, half of the one before, and a quarter of the one before that, rounded. Values count only in cycles with `in_valid` = 1 (Section 19.6).

```verilog
module filter(
  input            clk, reset,
  input            in_valid,
  input      [7:0] in,
  output reg       out_valid,
  output reg [7:0] out
);
  reg  [7:0] x1, x2;                                  // the two values before
  wire [9:0] sum = in + {x1, 1'b0} + x2 + 10'd2;      // {x1, 1'b0} is x1 * 2

  always @(posedge clk)
    if (reset) begin
      x1 <= 0; x2 <= 0; out_valid <= 0;
    end else begin
      out_valid <= in_valid;
      if (in_valid) begin
        out <= sum[9:2]; x1 <= in; x2 <= x1;
      end
    end
endmodule
```

<figure>
<img src="../figures/fig20-3.svg" width="600" alt="The filter. The input goes to the register x1 and to an adder. x1 goes to x2, and twice its value to the adder. x2 goes to the adder, together with the constant 2. The upper eight bits of the sum go to the register out.">
<figcaption><b>Figure 20.3</b> The filter as a circuit. Boxes with a small triangle are registers. The reset and the valid signals are left out.</figcaption>
</figure>

Such a sum of old inputs with fixed weights is called an **FIR filter** (finite impulse response). Phones, radios, and cameras contain thousands of them. Three details are worth a look:

- The largest sum is 255 + 510 + 255 + 2 = 1,022. So the wire has 10 bits.
- The + 2 before the division by 4 rounds to the nearest number, as in Section 5.4. Without it, all results would be too small on average.
- The division by 4 needs no gates at all.

### A state machine

The detector of Section 19.3 looks like this in SystemVerilog, the newer version of the language:

```verilog
module detect(input logic clk, reset, in, output logic found);
  typedef enum logic [2:0] { NOTHING, S1, S10, S101, S1011 } state_t;
  state_t state, next;

  always_comb
    case (state)
      NOTHING: if (in) next = S1; else next = NOTHING;
      S1:      if (in) next = S1; else next = S10;
      S10:     if (in) next = S101; else next = NOTHING;
      S101:    if (in) next = S1011; else next = S10;
      S1011:   if (in) next = S1; else next = S10;
      default: next = NOTHING;
    endcase

  always_ff @(posedge clk)
    if (reset) state <= NOTHING;
    else       state <= next;

  assign found = state == S1011;
endmodule
```

Three words are new. `typedef enum logic [2:0]` makes a type with 3 bits whose values have names, like an `enum` in C. `always_comb` is `always @*` for logic without memory, and `always_ff` is `always` for flip-flops. Section 20.4 shows why they are better.

The pattern is always the same: one block for the next state, one for the register, one for the outputs. The states have names. The tool may replace the numbers behind them, for example with a one-hot code.

### Check yourself

1. The registers *a*, *b*, *c* hold 1, 2, 3. A block with a clock contains `a <= b; b <= c; c <= a;`. What do they hold after one edge?
2. In the filter, *out* is not reset. Is this a mistake?

<details><summary>Answers</summary>

1. 2, 3, 1. All right sides are the old values.
2. No. *out* has a meaning only while *out_valid* is 1, and *out_valid* is reset. Leaving out a reset saves wires. But everyone who reads *out* must respect *out_valid*.

</details>

## 20.3 The simulator

### One moment, three steps

A simulator imitates parallel hardware with an ordinary program. It must do things one after another that happen at once in reality. The language defines how:

<figure>
<img src="../figures/fig20-4.svg" width="600" alt="One moment of simulated time, in three steps. First all blocks that wait for the edge run in any order: they calculate the right sides, and = takes effect at once. Then all &lt;= take effect together. Then assign and always with star run again, until nothing changes. Only then does the time move on.">
<figcaption><b>Figure 20.4</b> What a simulator does at one rising edge. The simulated time stands still until everything is quiet. If a change makes a new edge, the steps start again.</figcaption>
</figure>

Now the difference between `=` and `<=` becomes clear. `<=` calculates in step 1 and writes in step 2. So the order of the blocks does not matter. `=` writes in step 1, while other blocks are still running.

This protection has a limit. A change in step 2 or 3 can itself be an edge, for example if a register makes a second clock. Then the blocks that wait for that clock run now, in a new round at the same moment, and they see the *new* values. We tried it: a register *q* on the second clock took the new *d*, although every assignment was `<=`. So the rule holds between blocks with the *same* clock. This is one more reason to use an enable (Section 19.1) and no clock of your own.

### A race

```verilog
always @(posedge clk) n = n + 1;
always @(posedge clk) m = n;
```

Both blocks wait for the same edge. Does *m* get the old *n* or the new one? The language does not say. In our test, *m* was equal to *n*. Then we exchanged the two lines, which must not matter for hardware, and *m* was one behind. Two different simulators agreed on this, but a third or a newer version may decide otherwise. Figure 20.5 follows the values through one edge.

<figure>
<img src="../figures/fig20-5.svg" width="680" alt="The race. Before the edge, n is 4 and m is 3. If the simulator runs n = n + 1 first, n becomes 5 and then m becomes 5. If it runs m = n first, m becomes 4 and then n becomes 5. The chip with two flip-flops always gives n = 5, m = 4.">
<figcaption><b>Figure 20.5</b> One edge, two orders, two results. The chip knows no order.</figcaption>
</figure>

This is a **race**. Its result is an accident of the tool. And the real chip does what the flip-flops do, which is the old value. So the simulation shows one circuit, and the factory builds another. With `n <= n + 1; m <= n;` the race is gone. In 2000, Clifford Cummings collected eight rules of this kind in a paper that many companies turned into their coding rules. The rule of Section 20.2 is the core of it.

### The value x

A simulated bit has more than two values. **x** means unknown: a register before its first reset, or a wire driven by two gates in different directions. It spreads through the logic as far as it matters. `x & 0` is 0, `x | 1` is 1, and `x & 1` is x. A fourth value, **z**, means that nobody drives the wire. You see it when you forget to connect an input.

This finds forgotten resets. But it has a hole. If the condition of an `if` is x, the simulator takes the *else* branch. We tried it with a register that was never set:

```verilog
if (sel) y = 1; else y = 0;     // sel is x: y becomes 0
```

The unknown value has disappeared, and the output looks healthy. In the chip, *sel* is a random 0 or 1. Designers call this **x-optimism**. The operator `?:` is better here. It returns x if its two values differ.

### Speed

We ran the filter with random-looking inputs on our Mac.

**Table 20.2** Simulated clock cycles per second for the small filter. The speeds are for one very small circuit on one computer.

| simulator | method | cycles per second |
|---|---|---|
| Icarus Verilog | interprets events one by one | 0.6 million |
| Verilator | translates the circuit to C++ and compiles it | 25 million |

Verilator gains a factor of 40. It is not free. In its usual mode, it ignores the delays inside a design and calculates with 0 and 1 only, so it never shows an x. Is 25 million a lot? A chip with 3 GHz does more in one hundredth of a second than this simulation in a second. And the filter has only 25 flip-flops. A whole processor is much slower to simulate. In the paper that introduced Chisel (Section 20.7), a small research system was started on a processor with five stages. This took 88 million cycles, and a commercial simulator needed 5,390 seconds for it, about 16,000 cycles per second. At that speed, a single second of a chip with 1 GHz takes 17 hours. So companies load the design into FPGAs, or into special machines that cost millions, to run real software before the chip exists.

### Check yourself

1. Block 1 contains `a <= b;`, and block 2 contains `b <= a;`, both with the same clock. Is there a race?
2. A simulation without any reset shows correct outputs. Why should you not trust it?

<details><summary>Answers</summary>

1. No. Both read the old values in step 1, and both write in step 2.
2. An `if` with an unknown condition takes the else branch without complaint. The start state in the simulation may be an accident that the chip does not repeat.

</details>

## 20.4 Mistakes that compile

### Six small circuits

We wrote six wrong circuits of a few lines each, and gave them to three tools with all warnings switched on.

**Table 20.3** What the tools say (Icarus Verilog, Verilator 5.054, Yosys 0.70).

| mistake | Icarus | Verilator | Yosys |
|---|---|---|---|
| a wire with a typing error in its name | error | error | warning |
| two `assign` for one wire | nothing | warning | warning |
| `=` in a block with a clock | nothing | warning | nothing |
| a case is missing | nothing | nothing | warning: latch |
| a carry is lost | nothing | nothing | nothing |
| signed and unsigned are mixed | nothing | nothing | nothing |

All circuits of this chapter were run with Icarus Verilog, Verilator 5.054, Yosys 0.70, and Chisel 3.6.1 on December 23, 2026. Other versions may warn about more or less than Table 20.3 shows. Verilator in particular knows warnings for latches, but did not print one for our example.

The last three deserve a closer look.

**The missing case.** A block without a clock says what *y* is for op 0, 1, and 2. What is it for op 3? The language answers: *y* keeps its old value. To keep a value, a circuit needs memory. So the tool builds a latch (Section 19.1), which nobody wanted. The simulation looks normal, but the timing analysis fails in strange places. The cure is a default value for each output at the beginning of the block.

**The lost carry.** Look at `assign y = (a + b) >> 1;` with 8 bits for *a*, *b*, and *y*. In C, the sum would be an `int`. In Verilog, the *longest* operand, including the left side, sets the width: 8 bits. So the ninth bit is cut off before the shift. The average of 200 and 100 becomes 22. Write the sum into a wire with 9 bits first. A constant without a width, such as `0`, has 32 bits. So `(a + b + 0) >> 1` gives 150, which looks like magic to the next reader. Figure 20.6 shows both ways bit by bit.

<figure>
<img src="../figures/fig20-6.svg" width="680" alt="The average of 200 and 100 in binary. The sum 300 is 1 0010 1100 and has nine bits. With 8 bits, the highest one is cut off, 44 is left, and the shift gives 22. With 9 bits, 300 is kept, and the shift gives 150.">
<figcaption><b>Figure 20.6</b> The average of 200 and 100. On the left, the ninth bit is gone before the shift. On the right, it is kept.</figcaption>
</figure>

**Mixed signs.** If one operand of `<` is unsigned, the comparison is unsigned, as in C (Section 2.7). Take a signed wire *a* with the value -1 and an unsigned wire *b* with the value 1. Then `a < b` is false. `a < $signed(b)` treats both as signed.

### Saying what you mean

SystemVerilog lets you state your intention, and the tool can then check it:

- `always_comb` promises that a block needs no memory. Yosys then turned its warning about the latch into an *error*.
- `always_ff` promises flip-flops. A signal that is written in such a block may not be written in a second one.
- `logic` replaces `reg` and `wire`. It may have only one `assign`.
- `enum` gives names to states. Icarus and Verilator refuse an ordinary number there. Yosys accepts it.
- `struct` puts signals that belong together under one name, as in C.

How much this helps depends on the tool. For our missing case, Icarus and Verilator said nothing even with `always_comb`. So use the new words *and* more than one tool. It is a small change with a large effect, and it is the lesson of Table 20.3: a tool cannot know that something is wrong if you have not told it what you want. The same idea appears in C with `const` and `static_assert`.

Even so, no single tool finds everything. Teams run a **linter**, a program that looks only for suspicious text, on every change, and do not allow new warnings.

### Check yourself

1. Why does the missing case not appear as an error in a simulation?
2. *a* and *b* have 8 bits. How many bits must the left side have in `assign s = a + b;`, and in `assign p = a * b;`, to lose nothing?

<details><summary>Answers</summary>

1. The simulator does what the language says: *y* keeps its value. If the test does not use op 3, or expects nothing special there, the outputs look right.
2. 9 and 16.

</details>

## 20.5 The search for errors

### A testbench that checks itself

A **testbench** is a module without inputs that surrounds the design. It is never built, so it may use everything the language offers. Beginners look at waveforms. (To see them, write `$dumpfile("test.vcd"); $dumpvars;` at the start of the `initial` block, and open the file with a viewer such as GTKWave or Surfer.) This works for the first hour. After that, the test must decide by itself.

<figure>
<img src="../figures/fig20-7.svg" width="600" alt="A testbench. Random inputs go to the design and to a model. Both outputs are compared in every cycle. The result is PASS or FAIL.">
<figcaption><b>Figure 20.7</b> The usual form of a test. The model does the same job in the simplest possible way.</figcaption>
</figure>

Here is a complete one. The design `half` puts `in / 2` into a register:

```verilog
module test;
  reg clk = 0, reset = 1;
  reg [7:0] in = 0;
  wire [7:0] out;
  integer i, want, errors = 0;
  half dut(.clk(clk), .reset(reset), .in(in), .out(out));
  always #5 clk = ~clk;            // one cycle is 10 units

  initial begin
    @(negedge clk);                // one rising edge has passed
    reset = 0;
    for (i = 0; i < 1000; i = i + 1) begin
      in = $random;                // the lowest 8 of 32 random bits
      want = in / 2;               // the model
      @(negedge clk);
      if (out !== want[7:0]) errors = errors + 1;
    end
    if (errors == 0) $display("PASS");
    else $display("FAIL: %0d errors", errors);
    $finish;
  end
endmodule
```

The block `initial` runs once, line by line, like a C program. `#5` waits for 5 units of time, and `@(negedge clk);` waits for the next falling edge. An `integer` is a signed number with 32 bits. `$random` gives 32 random bits, also signed. So `$random % 50 == 0` is true about once in 50 times, but `$random % 50 < 1` is true for all negative values as well. `$finish` ends the simulation.

The filter needs more: a reset at any moment, pauses, and a memory of old inputs. So the lines for one cycle become a **task**, which is like a C function that may wait for the clock. It does three things: give the inputs for one cycle, let a **reference model** calculate what must come out, and compare.

```verilog
task step(input r, input v, input [7:0] x);         // one cycle, then compare with the model
  begin
    reset = r; in_valid = v; in = x;
    @(posedge clk);
    if (r) begin x1 = 0; x2 = 0; want_valid = 0; end
    else begin
      want_valid = v;
      if (v) begin want = (x + 2 * x1 + x2 + 2) / 4; x2 = x1; x1 = x; end
    end
    @(negedge clk);
    if (out_valid !== want_valid[0] || (want_valid && out !== want[7:0])) errors = errors + 1;
  end
endtask
```

The model uses ordinary integers with 32 bits and a real division. It does not know how the design works, and this is important. If you copy the formula of the design with its bit widths, you copy its mistakes. The inputs change at the falling edge, far away from the rising one, so there is no race. `!==` compares exactly, including x.

### How good is a test?

Hardly anybody asks this question, and there is a simple way to answer it. Break the design on purpose, and see whether the test notices. Each broken version is called a **mutant**. We made eight, with one small change each: a sum with 9 bits, no rounding, weights in the wrong order, a reset that forgets the old values, and so on. The last one is mean. It works until 300 values have arrived since the last reset, and then it returns wrong results.

**Table 20.4** How many of eight mutants does each test find?

| test | found |
|---|---|
| three values chosen by hand: 4, 8, 12 | 3 |
| 20 random cycles | 7 |
| 50,000 random cycles, a reset in 1 of 50 | 7, sometimes 8 |
| 50,000 random cycles, a reset in 1 of 1,000 | 8 |

Random inputs are cheap and find most errors quickly, because they try combinations that nobody thinks of. But look at the third line. In our run, 50,000 cycles did not find the last mutant. The test resets the filter so often that 300 values in a row are rare. We repeated it with 100 other random sequences, and 26 of them found the error. That is luck, not a test. More of the same helps only slowly (question 10 of the quiz calculates how slowly). A different *mixture* finds it every time. Engineers therefore shape their random inputs, and count which situations have occurred: was the buffer ever full? Did a reset come while it was full? This is called **functional coverage**. Figure 20.8 shows why the mixture matters.

<figure>
<img src="../figures/fig20-8.svg" width="680" alt="The number of values since the last reset over 3,000 cycles of random tests. With a reset in 1 of 50 cycles, the line falls to 0 again and again and never gets above 138. With a reset in 1 of 1,000 cycles, it climbs up to 777 and crosses the border of 300, above which the last mutant shows its error.">
<figcaption><b>Figure 20.8</b> Two random tests, calculated for 3,000 cycles with the probabilities of the testbench. The test with many resets rarely comes near 300 values.</figcaption>
</figure>

The simple measure, whether each line has been executed, is not enough. In the last mutant, the wrong line runs for *every* value. So all lines have been executed after a few cycles, long before the 300th value, and nobody has seen anything wrong.

### Rules inside the design

A testbench sees only the outside of a design. An error deep inside may need a thousand cycles to reach an output. So one also writes rules *into* the design, **assertions**. In C, `assert` checks a condition at one moment. In SystemVerilog, a rule can speak about several cycles. This is the first rule of Section 19.6, that an offered value must stay until it is taken:

```verilog
assert property (@(posedge clk) disable iff (reset)
  valid && !ready |=> valid && $stable(data));
```

Read it like this. At each rising edge, except during reset: *if* `valid` is 1 and `ready` is 0, *then in the next cycle* (`|=>`) `valid` is still 1, and `data` is unchanged. We gave this rule a sender that gives up after a few cycles of waiting. The simulation in Verilator, with the option `--assert`, stopped at the first violation and named the line. (Icarus does not know this kind of rule. There, a register that remembers the last cycle and an ordinary `if` do the same.) Without the rule, one would have seen a missing value, somewhere, much later.

The same rules serve the solvers of the next section. There, one also needs the opposite, an **assumption**: a rule that the inputs are known to follow. Assumptions are dangerous. If you assume too much, the solver proves something about a world that does not exist.

### Proof with a solver

Section 18.6 proved that two adders are equal. With registers, the question is harder, because the outputs depend on the whole past. There are two answers.

**Bounded model checking** unrolls the circuit: one copy of the logic for each cycle, the registers of one copy feeding the next. Then a SAT solver looks for inputs over, say, 40 cycles that lead to a wrong output. We compared the mutants with the right filter in this way. Seven were caught within four cycles, each in a fraction of a second. For the last one, the solver answered: no error within 40 cycles. That is true, and useless. We let it search deeper. After 100 seconds, it had reached cycle 254, with 1.9 million variables. Figure 20.9 shows the idea and its limit.

<figure>
<img src="../figures/fig20-9.svg" width="680" alt="Above, the unrolled circuit: one copy of the logic for each cycle, from 1 to 40. Each copy has its own inputs, and its registers feed the next copy. The solver looks for inputs that make one of the outputs wrong. Below, a line to scale: the check of 40 cycles, the search up to cycle 254 after 100 seconds, and the error of the last mutant, which needs 300 values.">
<figcaption><b>Figure 20.9</b> Above: the circuit, unrolled over 40 cycles, becomes one large question without a clock. Below: the error lies behind the end of the search.</figcaption>
</figure>

**Induction** proves something for all times. Suppose the outputs were right in the last *k* cycles. Must they be right in the next one? If the solver can show this, and also that the first *k* cycles are right, then the circuit is right forever. We wrote a second version of the filter that adds its values in another order. The solver proved in less than a second that both agree for all inputs and all times. For the last mutant, the induction failed. It did not find the error, but it refused to say "proven".

This refusal has a price. An induction can also fail for a *right* circuit. The solver starts from any state, even from one that can never occur. Then a human must add facts, such as "the counter is never above 300". Such a fact is called an **invariant**. Finding invariants is the real work in formal verification.

So the methods complete each other. Random tests reach deep states but miss rare values. Bounded checks find every rare value but only near the start. Induction covers everything, if you can explain to it why your design is right.

### Check yourself

1. A test finds all mutants. Does this prove that the design is right?
2. Why does the model in our testbench use a division, although the design does not?

<details><summary>Answers</summary>

1. No. It shows that the test notices errors of these kinds. The design may have an error of a kind that you did not think of, or the model may misunderstand the task in the same way.
2. It follows the words of the task as directly as possible. If the design's trick with bits 9 to 2 were wrong, the division would show it.

</details>

## 20.6 The test of a processor

### Two processors side by side

What is the reference model of a whole processor? Something you know already: an instruction set simulator, such as Spike, or your own from Chapter 10. It executes one instruction after the other and knows nothing of clocks. The design may need 1 cycle or 200 for an instruction. So one does not compare in every cycle, but at every *finished* instruction: its address, the register it wrote, the value, and the memory address. This is called **co-simulation**. The first difference stops the test, and it points at the instruction where things went wrong, not at a crash a million cycles later. Figure 20.10 shows an example with the lost carry of Section 20.4.

<figure>
<img src="../figures/fig20-10.svg" width="680" alt="Four finished instructions, compared one by one. lw a0,0(s0): the design writes a0 = 200, the model 200. li a1,100: the design writes a1 = 100, the model 100. add a2,a0,a1: the design writes a2 = 44, the model 300. Here the test stops. The next instruction is not compared anymore. The load took 200 cycles in the design, the others 1. This does not matter for the comparison.">
<figcaption><b>Figure 20.10</b> Co-simulation of four instructions, with a design that keeps only 8 bits of a sum. The number of cycles does not matter, only the order of the finished instructions.</figcaption>
</figure>

The inputs are programs. Three sources complete each other:

- **Small tests by hand**, one for each instruction. The official RISC-V tests are of this kind. They show that the design is roughly right. They rarely combine two events.
- **Random programs.** A generator writes legal but absurd instruction sequences, with many loads that miss the cache, branches that go wrong, and interrupts in between.
- **Real programs**, up to an operating system. They reach states that no generator thinks of, but slowly.

### How well does it work?

In 2021, Jaewon Hur and others from Seoul National University published *DifuzzRTL*. Their program changes test inputs at random, keeps those that bring new states into the registers that control the design, and compares each run with a simulator. They tried it on three open processors that many people had tested and used, among them Rocket and BOOM from Berkeley. It found 16 new errors, and six of them received public numbers for security problems. One of those six was in Spike, the *reference* itself. 

Three lessons are in this. Processors that boot Linux every day still have errors. The model is only a second opinion, and a difference tells you that one of the two is wrong, not which. And guiding the random inputs by what is new, as fuzzers do for C programs (Section 4.8), can beat pure chance. The authors measured this for two of the errors: 20 hours in place of 118, and 32 hours in place of more than 300. Two errors are a small sample. And the method compares only the results of instructions, so it cannot see a processor that is right but too slow.

The solvers of Section 20.5 are used on processors too. The open framework *riscv-formal* describes each instruction as a formula. A processor reports each finished instruction on a set of extra wires, and a solver looks for any program that breaks a formula within a limited number of cycles. This covers all operand values, which no simulation can do. It does not reach the error that needs a full cache.

### When to stop

There is no moment at which a design is proven free of errors. Teams plot the number of new errors per week. They tape out, which means they send the design to the factory, when the curve is almost flat, the list of situations to cover is complete, and the open errors are known and harmless. How often does it work? In a survey by Siemens and the Wilson Research Group in 2024, only 14% of the chip projects succeeded with the first version, without a second one. That was the lowest value in more than twenty years. Siemens sells tools for verification, so it has an interest in this number.

So teams plan for the rest: switches that turn off risky parts, and microcode or firmware that can be changed later. That is why processors have a list of known errors, the *errata*, on the website of their maker. Reading one is a good cure for blind trust in hardware.

### Check yourself

1. Why does one compare finished instructions and not the registers in every cycle?
2. A co-simulation reports a difference after a read of the cycle counter. Is one of the two wrong?

<details><summary>Answers</summary>

1. The simulator has no cycles, and the design may take any number of them. Only the sequence of finished instructions is the same for both.
2. No. The number of cycles is not part of the definition of the instruction set. Such values must be copied from the design into the model, or left out of the comparison. The same holds for the moment at which an interrupt arrives.

</details>

## 20.7 Programs that write hardware

### The limits of Verilog

Our filter has three weights. The next customer wants eight. Parameters and `generate` loops help. But calculating the width of the sum from the weights, or choosing the shape of an adder by the target, soon becomes painful. For decades, engineers have written scripts that print Verilog. The tool of this section makes that idea clean.

### Chisel

**Chisel** is a library for the language Scala, made at Berkeley in 2012. A Chisel program is not translated to hardware. It is an ordinary program that *runs*, and while it runs, it puts together a circuit. At the end, it prints Verilog. We used Chisel 3.6.1. Newer versions print Verilog through a new compiler, CIRCT, so the text looks different, but the ideas are the same. Here is a filter for any list of weights:

```scala
class Fir(weights: Seq[Int]) extends Module {
  val bits = (weights.sum * 255).toBinaryString.length    // enough for the largest sum
  val io = IO(new Bundle {
    val in  = Input(UInt(8.W))
    val out = Output(UInt(bits.W))
  })
  val values   = Seq.iterate(io.in, weights.length)(x => RegNext(x, 0.U))
  val products = values.zip(weights).map { case (x, w) => x * w.U }
  io.out := products.reduce(_ +& _)
}
```

Read it in two layers. `Int` and `Seq[Int]` are values of Scala. They exist while the program runs, and are gone afterward. `UInt` is a bundle of wires in the circuit.

- `IO(new Bundle { ... })` lists the connections of the module. A `Bundle` is like a `struct`. `UInt(8.W)` is an unsigned number with a width of 8 bits, and `0.U` is the constant 0 in the circuit.
- `:=` connects the right side to the left side, like `assign`. It is not `=`, which only gives a Scala name to something.
- `bits` is calculated by Scala, from the weights. For 1, 2, 1, it is 10.
- `RegNext(x, 0.U)` places a register behind *x*, with the reset value 0. `Seq.iterate` does this again and again, so `values` is the list of the input and its older values.
- `zip` pairs each value with its weight, and `map` builds one multiplier for each pair.
- `reduce(_ +& _)` connects all products with adders. `+&` keeps the carry, while `+` would cut it off.

A register that does not take a new value in every cycle has two parts: `val r = RegInit(0.U(8.W))` makes it, with its reset value, and `when (io.enable) { r := io.in }` writes it. The clock and the reset are not written anywhere, because Chisel connects them by itself.

With `new Fir(Seq(1, 2, 1))`, the program prints Verilog like this (shortened):

```verilog
reg [7:0] values_1;
reg [7:0] values_2;
wire [8:0] products_0 = io_in * 1'h1;
wire [9:0] products_1 = values_1 * 2'h2;
...
assign io_out = _io_out_T_1[9:0];
```

Is this as good as code by hand? We wrote the same filter in Verilog and gave both to Yosys: 91 gates and flip-flops with 18 levels, both times. The multiplications by 1 and 2 had disappeared. And the solver proved that the two circuits are equal. With eight weights, only the list changes, and the output gets its 15 bits by itself.

### Two kinds of if

The two layers are also the main source of confusion. A Scala `if` decides *while the circuit is built*. A Chisel `when` builds a multiplexer that decides *in the circuit*:

```scala
if (weights.length > 4) { ... }     // builds one thing or the other
when (io.enable) { ... }            // builds both, and a choice
```

A Scala loop is no loop in the hardware either. It builds a row of parts. Figure 20.11 puts the two kinds side by side.

<figure>
<img src="../figures/fig20-11.svg" width="680" alt="Left, a Scala if: with three weights, the question whether the length is above 4 is answered while the circuit is built. Only part B is in the chip, part A never exists. Right, a Chisel when: the chip contains a multiplexer. In each cycle, io.enable chooses between the new value io.in and the old value of the register r.">
<figcaption><b>Figure 20.11</b> Left: Scala's <code>if</code> leaves only its result. Right: Chisel's <code>when</code> leaves a multiplexer.</figcaption>
</figure>

### What the language checks

We gave Chisel three mistakes of Section 20.4. The missing case was refused: "Reference io is not fully initialized". The comparison of a signed with an unsigned number did not even compile. But the lost carry passed, because `+` on two 8-bit values has 8 bits here too. You must know `+&`.

### Reasons for and against

In the paper that introduced Chisel, the authors translated a small processor from Verilog. 3,020 lines became 1,046. For a floating-point unit, the area was the same within 2%. These are their own numbers, for their own design, and writing something a second time is always easier. Still, the direction agrees with our example.

The strongest argument is reuse. The Rocket Chip generator, also from Berkeley, builds a whole system from a page of settings: how many cores, how large the caches, which extensions. The company SiFive and the Chinese open processor XiangShan build on Chisel as well.

Yet most chips are still written in SystemVerilog, for good reasons:

- All commercial tools, and most engineers, speak it.
- When a timing report names `_io_out_T_1`, somebody must find the line that made it.
- Late in a project, a tiny change in the source should change only a few gates. A generator may rearrange everything.
- One must know two languages: Scala, and the Verilog that comes out.

Other approaches go further. In **high-level synthesis**, a tool turns C code into hardware and decides itself what happens in which cycle. This works well for filters and image processing, and less well for a processor, where exactly these decisions are the design.

### Check yourself

1. In Chisel, `for (i <- 0 until 4) { r(i) := io.in }` stands in a module. In how many cycles are the four registers written?
2. Why can Scala's `if` not test the value of an input such as `io.in`?

<details><summary>Answers</summary>

1. In one. The loop runs while the circuit is built and makes four connections. All four registers take the input at the same edge.
2. When the `if` runs, there is no chip and no input yet. `io.in` is a bundle of wires, not a number.

</details>

## Summary

- A hardware description lists parts that work at the same time. Placing a module costs area.
- Use `<=` in blocks with a clock and `=` in blocks without. Then the simulation does not depend on the order of the blocks that share a clock.
- Lost carries, mixed signs, and forgotten cases pass many tools in silence. State your intention, for example with `always_comb`.
- A test compares the design with a simple model in every cycle. Mutants show how good the test is.
- Random tests go deep but miss rare cases. Bounded checks find rare cases near the start. Induction proves, if you know the invariants.
- A processor is compared with an instruction set simulator, at each finished instruction. A difference shows that one of the two is wrong.
- Chisel programs run and build a circuit. Scala's `if` decides during building, and `when` decides in the circuit.

This chapter leaves out UVM, the large library that companies use for testbenches in SystemVerilog, interfaces, packages, `unique case`, tests written in Chisel itself, the source of the Rocket Chip generator, simulation of the finished gates with their delays, the older language VHDL, and drawing tools such as Logisim.

## Lab 20. A filter's enemies

The files are in [lab-20.zip](https://leorium.com/arch/downloads/lab-20.zip). Write in `predict.vh`, `parts.v`, `peak.v`, and `tb.v`, and run the tests with `sh run.sh`. The starter passes 2 of 21 checks, because it calls every design right.

1. **Predictions.** Answer the five questions in `predict.vh`.
2. **Small circuits.** An average that keeps its carry, a signed comparison, and a choice without a latch. The tests try all inputs.
3. **The peak.** A module returns the largest of the last *N* values, for any *N*. Values count only with `in_valid` = 1. You need a `generate` loop.
4. **The testbench.** In `designs/` are ten versions of the filter, `a.v` to `j.v`, as lists of gates. Two are right, and eight have an error. Write a testbench that finds out which. It sees only the inputs and outputs. The gates will not help you much, and this is on purpose.

<details><summary>Hints</summary>

- Part 2: what is the width of `a + b` if the left side has 9 bits? And `$signed(a)` treats *a* as a signed number.
- Part 3: let `top[k]` be the largest of the input and the *k* newest old values. Then `top[k]` needs only `top[k-1]` and one more value. What is `top[0]`?
- Part 4: if one design with an error still passes, think about what your random inputs *never* do. Look at Table 20.4 again.

</details>

## Quiz 20

Allow 70 minutes, on paper, without a computer. Questions 9 to 12 are of the kind that a graduate course asks.

1. What does the tool build for each line? (a) `assign y = {4{s}} & a;` with 4-bit *a* (`{4{s}}` is *s* four times) (b) `assign y = a == b;` (c) `always @(posedge clk) if (e) q <= d;`

2. *p*, *q*, and *r* are 1, 2, and 3. What do they hold after one edge? (a) `p <= q; q <= r; r <= p + q;` (b) the same with `=`

3. Find the two mistakes, and repair them: `always @(posedge clk) begin if (go) count = count + 1; done = count == 10; end` The author wants *done* to be 1 in the same cycle in which *count* is 10.

4. *a* and *b* have 8 bits. What is `(a + b) >> 1` for 255 and 255, if the result is assigned to 8 bits? Repair it.

5. A block `always @*` contains only `if (s) y = a;`. What does the tool build, and what are two ways to avoid it?

6. Why should the reference model of a test be written by a different person than the design?

7. What is the difference between a Scala `Int` and a Chisel `UInt`?

8. In a simulation, an output is x for the first three cycles and then correct. Is this an error?

9. Three blocks with the same clock contain `a = a + 1;`, `b = a;`, and `c = b;`. At first, all are 0. (a) List all possible values of (*a*, *b*, *c*) after the first edge. (b) What does a chip do that a synthesis tool builds from blocks with one flip-flop per variable? (c) The team's simulator always gives the result that the author wants. Why must the code still be changed?

10. An error appears only after 300 values without a reset. A random test gives a value with a probability of 3/4 in each cycle, and a reset with 1/50. (a) About how many cycles does a run of 300 values take, and how likely is it to survive that long without a reset? (b) The test runs for 50,000 cycles. How many such runs do you expect? (c) Repeat both for a reset with 1/1,000. (d) Your manager proposes to run the first test 100 times longer on 100 computers. What do you answer?

11. A generator makes FIR filters with *n* weights of *w* bits for inputs of 8 bits. (a) How many bits can the sum need at most? Calculate it for *n* = 64, *w* = 8. (b) `reduce` connects the products in a chain. How many adders are on the longest path for *n* = 64, and how many with a tree? (c) A customer needs one result per cycle at 2 GHz. Name two changes to the generator, and say what they cost. (d) Why is this easier in Chisel than in finished Verilog?

12. You check a FIFO with 8 places (Section 19.6) by induction. The property is: *count* is never above 8. The base case is proven. The induction step fails with a state in which *count* is 8, the pointers are equal in all bits, and *ready* is 1. *ready* is calculated from the pointers. (a) Is the design wrong? (b) Which invariant do you add? (c) A bounded check over 30 cycles finds no error. Which kinds of errors could it still have missed, and which not? (d) When would you trust the proof less than a test?

<details><summary>Answers</summary>

1. (a) Four AND gates: *a* if *s* is 1, otherwise 0. (b) An equality test: XOR for each bit, and then an OR with an inverter. (c) A register with enable.

2. (a) 2, 3, 3: the last one is 1 + 2 with the old values. (b) *p* = 2, *q* = 3, *r* = 2 + 3 = 5.

3. First, *count* has no reset. In the simulation, it stays x forever, and in the chip it starts anywhere. Second, `=` stands in a block with a clock, so another block that reads *count* has a race. Take care with the repair. If you only change both `=` to `<=`, *done* comes one cycle late, because it is calculated from the old *count*. Better: `if (reset) count <= 0; else if (go) count <= count + 1;` in the block, and `assign done = count == 10;` outside.

4. 255 + 255 = 510, and 510 - 256 = 254. Shifted, that is 127 in place of 255. Repair: `wire [8:0] s = a + b; assign y = s[8:1];`

5. A latch, because *y* keeps its value while *s* is 0. Either set a default value at the beginning of the block, or add an `else`. With `always_comb`, the tool reports it.

6. If one person misunderstands the task, both the design and the model are wrong in the same way, and the test passes.

7. An `Int` is a number inside the Scala program that builds the circuit. A `UInt` is a bundle of wires in the circuit.

8. Not necessarily. Before the first edge with reset = 1, every register is unknown, also *valid*. After that edge, *valid* must be 0. A data output may stay x until the first value arrives. It is an error if *valid* is still x after the reset, or if another block uses the output while *valid* is not 1.

9. (a) There are six orders. *a* becomes 1 in all of them. If *b* runs after *a*, it becomes 1, otherwise 0. *c* becomes 1 only in the order *a*, *b*, *c*. So (1, 0, 0), (1, 1, 0), and (1, 1, 1). (b) Each flip-flop takes the old value of its input: (1, 0, 0). (c) The order is an accident. A new version of the simulator, or another file order, may change it. And if the wanted result is (1, 1, 1), the chip will behave differently from every simulation the team has seen.

10. (a) 400 cycles. $(49/50)^{400} \approx 0.0003$. (b) About 1,000 resets, so 1,000 starts, and 1,000 × 0.0003 = 0.3. The chance to see it at all is about 27%. (c) $(999/1000)^{400} \approx 0.67$. With 50 starts, that is about 34 runs. (d) It would find this error. But changing one number does the same 100 times cheaper. And the next error may need 3,000 values, where even 10,000 times more cycles do not help: $(49/50)^{4000}$ is about $10^{-35}$. Change the mixture, for example a different reset rate in each run.

11. (a) $n \cdot 255 \cdot (2^w - 1)$. For 64 weights of 8 bits: 64 × 255 × 255 = 4,161,600, which needs 22 bits. (b) 63 in a chain, and 6 in a tree, because $2^6 = 64$. (c) A tree in place of the chain: no more adders, but longer wires. Registers between the levels of the tree and after the multipliers: more flip-flops and power, and the result comes several cycles later. (d) The generator can do both for any *n*, with a setting for the number of registers. In finished Verilog, someone must change dozens of lines by hand, and then again for the next customer.

12. (a) Not necessarily. The solver starts from any state. If *count* and the pointers always fit together in reality, this state never occurs. (b) *count* is always equal to the difference of the pointers, modulo 16. Prove it together with the property. (c) It covers everything that can happen in 30 cycles from reset, including a full FIFO and all combinations of inputs. It misses what needs more cycles, for example an error when a longer counter wraps. (d) If the property is wrong or incomplete. "Never above 8" says nothing about lost or exchanged values. A test with a model compares the values themselves.

If you missed question 1 or 4, reread 20.1 and 20.4; for 2, 3, and 5, 20.2 and 20.4; for 8 and 9, 20.3; for 6, 10, and 12, 20.5 and 20.6; and for 7 and 11, 20.7.

</details>

## Key terms

| English | 中文 | English | 中文 |
|---|---|---|---|
| hardware description language | 硬體描述語言 | module | 模組 |
| blocking assignment (`=`) | 阻塞賦值 | nonblocking assignment (`<=`) | 非阻塞賦值 |
| race | 競爭情況 | testbench | 測試平台 |
| reference model | 參考模型 | mutant | 變異體 |
| assertion | 斷言 | co-simulation | 協同模擬 |
| coverage | 覆蓋率 | bounded model checking | 有界模型檢查 |
| induction | 歸納法 | invariant | 不變量 |
| generator | 產生器 | high-level synthesis | 高階合成 |

## References

1. IEEE, *IEEE Standard for SystemVerilog: Unified Hardware Design, Specification, and Verification Language*, IEEE Std 1800-2023. The rules of the language.
2. Clifford E. Cummings, "Nonblocking Assignments in Verilog Synthesis, Coding Styles That Kill!", *SNUG San Jose 2000*. Explains the steps of Figure 20.4 with many examples. Worth reading in full.
3. Jonathan Bachrach and others, "Chisel: Constructing Hardware in a Scala Embedded Language", *DAC 2012*, pp. 1216–1225. [doi:10.1145/2228360.2228584](https://doi.org/10.1145/2228360.2228584). Presents the language. Its authors call their results preliminary. The Verilog that Chisel produced there also ran 1.65 times slower in a simulator than code by hand. Worth reading in full.
4. Jaewon Hur, Suhwan Song, Dongup Kwon, Eunjin Baek, Jangwoo Kim, and Byoungyoung Lee, "DifuzzRTL: Differential Fuzz Testing to Find CPU Bugs", *IEEE Symposium on Security and Privacy 2021*, pp. 1286–1303. [doi:10.1109/sp40001.2021.00103](https://doi.org/10.1109/sp40001.2021.00103). Describes 16 errors with their causes. It compares only the results of instructions, so it cannot see errors of speed. Worth reading in full.
