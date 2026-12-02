# Day 3: Digital Logic with TL-Verilog in Makerchip IDE

Lab work and notes from Day 3 of the *RISC-V Based MYTH (Microprocessor for You in Thirty Hours) Workshop*, run by Steve Hoover (Redwood EDA) with VLSI System Design.

- Workshop repo: https://github.com/stevehoover/RISC-V_MYTH_Workshop
- IDE: [makerchip.com](https://makerchip.com)

| Day | Topic |
|-----|-------|
| **Day 3** | **Digital logic with TL-Verilog in Makerchip IDE (this folder)** |
| Day 4 | Coding a RISC-V CPU subset |
| Day 5 | Pipelining and completing the CPU |

**Day 3 topics:** logic gates, the Makerchip platform, combinational logic, sequential logic, pipelined logic, and state.

## Contents

- [Theory](#theory)
  - [Logic gates and Boolean operators](#logic-gates-and-boolean-operators)
  - [Combinational vs sequential logic](#combinational-vs-sequential-logic)
  - [Pipelines](#pipelines)
  - [Hierarchy](#hierarchy)
- [Labs](#labs)

---

# Theory

## Logic gates and Boolean operators

| Gate | Verilog | Output is 1 when |
|------|---------|------------------|
| NOT | `~A` or `!A` | input is 0 |
| AND | `A & B` or `A && B` | both inputs are 1 |
| OR | `A \| B` or `A \|\| B` | at least one input is 1 |
| XOR | `A ^ B` | inputs differ |
| NAND | `!(A & B)` | not both inputs are 1 |
| NOR | `!(A \| B)` | both inputs are 0 |
| XNOR | `!(A ^ B)` | inputs are equal |

**Multiplexer (MUX):** selects one of several inputs.

```verilog
assign f = s ? X1 : X2;      // s = 1 selects X1, s = 0 selects X2
```

Chaining the ternary operator gives a mux with a decoded select, highest priority first:

```verilog
assign f = sel[0] ? a :
           sel[1] ? b :
           sel[2] ? c :
                    d;      // default
```

**Adder:** a full adder (two XORs, two ANDs, one OR) adds one bit plus carry. Chaining full adders gives a multi-bit adder.

## Combinational vs sequential logic

- **Combinational:** output depends only on the current inputs (gates, muxes, adders).
- **Sequential:** output depends on stored state. It is sequenced by a clock signal.
  - A **D flip-flop** transfers the next state to the current state on a rising clock edge.
  - A **reset** signal puts the circuit into a known state.
  - The whole circuit can be viewed as a big state machine: combinational logic feeding state, which feeds back into the logic.

**TL-Verilog notes**
- `$name` is a pipesignal, `>>1$name` is its value one cycle ago.
- Identifier style sets the type: `$lower_case` = pipe signal, `$CamelCase` = state signal, `$UPPER_CASE` = keyword signal.
- The first token must start with two alpha characters, and numbers end tokens (`$base64_value` is good, `$bad_name_5` is bad).
- The simulator zero-extends or truncates mismatched widths without warning and uses 2-state simulation (no X values).

**Values in Verilog:** `'0` all zeros, `'X` all don't-care, `16'd5` 16-bit decimal 5, `16'hF0` 16-bit hex, `5'b00XX1` 5-bit value with don't-care bits.

## Pipelines

**What is a pipeline?** A technique used in processors and digital circuit design. Instead of completing every operation in one stage, the work is divided into multiple stages.

**Organization:** a classic 3-stage pipeline is Fetch, Decode, Execute. While one instruction is being executed, the next is being decoded and the one after that is being fetched.

**Why use a pipeline?** Suppose you want the answer for 100 different triangles.
- Without a pipeline, the circuit completes every operation for one input before starting the next.
- With a pipeline, it accepts a new transaction every clock cycle, even though each individual result takes several stages to complete. This is called **throughput**.
- Shorter stages also allow a **higher clock frequency**.

**Example: Pythagorean theorem in hardware**

`c = sqrt(a² + b²)` is distributed over three cycles:

```tlv
|calc
   @1
      $aa_sq[7:0] = $aa[3:0] ** 2;
      $bb_sq[7:0] = $bb[3:0] ** 2;
   @2
      $cc_sq[8:0] = $aa_sq + $bb_sq;
   @3
      $cc[4:0] = sqrt($cc_sq);
```

- `|calc` is the named pipeline, `@N` is the pipeline stage, `$` marks a signal.
- Flip-flops and staged signals are implied from context (timing-abstract), so there is no manual register code.

**TL-Verilog vs SystemVerilog:** the SystemVerilog version needs separate declarations per stage (`a_sq_C1`, `a_sq_C2`, ...), explicit `always_ff` registers and `assign` statements. The TL-Verilog version is about 3.5x shorter.

**Retiming is easy and safe:** staging is a physical attribute, so moving a calculation to another `@N` does not change behavior. In SystemVerilog the same change means renaming signals and adding registers, which is very bug-prone.

**Validity (`?$valid`):** a signal marking whether a transaction is real.
- `$valid = 1`: perform the calculation. `$valid = 0`: no valid calculation.
- Benefits: easier debug, cleaner design, better error checking, automated clock gating.

```tlv
|calc
   @1
      $valid = ...;
   ?$valid
      @1
         $aa_sq[31:0] = $aa * $aa;
      ...
```

**Clock gating:** clock signals go to every flip-flop and toggle twice per cycle, which consumes power. Clock gating avoids toggling clocks that are not needed, and TL-Verilog can produce fine-grained gating (or enables) from validity.

## Hierarchy

Hierarchy lets one piece of logic be replicated and indexed, instead of copying code by hand. In TL-Verilog it is written with `/name[SIZE-1:0]` scopes, which replicate the logic inside, like a SystemVerilog generate expression.

```tlv
|default
   /yy[Y_SIZE-1:0]
      /xx[X_SIZE-1:0]
         @1
            // Sum left + me + right.
            $row_cnt[1:0] = ...;
            // Sum three $row_cnt's: above + mine + below.
            $cnt[3:0] = ...;

            // Init state.
            $init_alive[0:0] = ...;

            $alive = $reset ? $init_alive :
                     >>1$alive ? ($cnt >= 3 && $cnt <= 4) :
                                 ($cnt == 3);
```

This is Conway's Game of Life: every cell `/yy[*]/xx[*]` runs the same logic, and each one reads its neighbours' `$alive`.

**Lexical re-entrance:** a scope can be re-entered later in the code to add more logic to it.

```tlv
|default
   @1
      /yy[*]                     // == [Y_SIZE-1:0]
         $row[X_SIZE-1:0] = /xx[*]$alive;      // row vector
         /xx[*]
            $alive_to_right = /xx[(#xx + 1) % X_SIZE]$alive;
```

**Arrays:** a low-level 1-read, 1-write array built from hierarchy:

```tlv
|pipe
   @1
      // Write
      /entry[63:0]
         $wr = |pipe$wr_en && (#entry == |pipe$wr_index);
         $value[31:0] =
            |pipe$reset ? 32'b0 :
            $wr         ? |pipe$wr_data :
                          $RETAIN;      // same as >>1$value
   @2
      // Read
      ?$rd_en
         $rd_data[31:0] = /entry[$rd_index]$value;
```

Each `/entry` holds a value, a write decodes the index with `==`, and a read selects with `/entry[$rd_index]`.

---

# Labs

| # | Lab | Screenshot |
|---|-----|------------|
| 1 | [Makerchip Platform](#1-makerchip-platform) | |
| 2 | [Combinational Logic: Inverter and AND gate](#2-combinational-logic) | `21.3`, `21.2` |
| 3 | [Vectors](#3-vectors) | `21.4` |
| 4 | [Mux](#4-mux) | `21.5` |
| 5 | [Combinational Calculator](#5-combinational-calculator) | `21.6` |
| 6 | [Fibonacci and Free-running Counter](#6-fibonacci-and-free-running-counter) | `22.1`, `22.2` |
| 7 | [Sequential Calculator](#7-sequential-calculator) | `23.1` |
| 8 | [Counter and Calculator in Pipeline](#8-counter-and-calculator-in-pipeline) | `27.1` |
| 9 | [2-Cycle Calculator](#9-2-cycle-calculator) | `27.2` |
| 10 | [Total Distance (Pythagorean pipeline)](#10-total-distance-pythagorean-pipeline) | `30.1` |
| 11 | [2-Cycle Calculator with Validity](#11-2-cycle-calculator-with-validity) | `31.1` |
| 12 | [Calculator with Single-Value Memory](#12-calculator-with-single-value-memory) | `32.1` |

## 1. Makerchip Platform

Got familiar with the IDE using the *Validity* tutorial:

- Loaded the Pythagorean example
- Split panes and moved tabs
- Zoomed and panned the Diagram with the mouse wheel and drag
- Zoomed the Waveform with **Zoom In**
- Clicked `$bb_sq` to highlight it across editor, diagram and waveform

---

## 2. Combinational Logic

### A) Inverter

```tlv
   $out = ! $in1;
```

![Inverter](screenshots/21.3.png)

No need to declare `$out` and `$in1` (unlike Verilog). `$in1` is not assigned, so Makerchip supplies random stimulus.

### B) 2-input gate (AND)

```tlv
   $out = $in1 && $in2;
```

![AND gate](screenshots/21.2.png)

---

## 3. Vectors

`$out[4:0]` creates a 5-bit vector; arithmetic treats vectors as binary numbers.

```tlv
   $out[4:0] = $in1[3:0] + $in2[3:0];
```

![Vectors](screenshots/21.4.png)

---

## 4. Mux

Multiplexer widened to operate on 8-bit vectors. Bit ranges must be explicit on `$in1` and `$in2` because they are never assigned.

```tlv
   $out[7:0] = $sel ? $in1[7:0] : $in2[7:0];
```

![Mux](screenshots/21.5.png)

---

## 5. Combinational Calculator

A calculator performing `+`, `-`, `*`, `/`, selected by an encoded 2-bit `$op`. Inputs are kept small with `$rand1[3:0]` and `$rand2[3:0]`.

```tlv
   $val1[31:0] = $rand1[3:0];
   $val2[31:0] = $rand2[3:0];

   $sum[31:0]  = $val1 + $val2;
   $diff[31:0] = $val1 - $val2;
   $prod[31:0] = $val1 * $val2;
   $quot[31:0] = $val2 != 0 ? $val1 / $val2 : 0;

   $out[31:0] = $op[1:0] == 0 ? $sum  :
                $op[1:0] == 1 ? $diff :
                $op[1:0] == 2 ? $prod : $quot;
```

![Combinational calculator](screenshots/21.6.png)

---

## 6. Fibonacci and Free-running Counter

**Fibonacci (reference example):**

```tlv
   $num[31:0] = $reset ? 1 : (>>1$num + >>2$num);
```

![Fibonacci](screenshots/22.1.png)

**Free-running counter:**

```tlv
   $num[31:0] = $reset ? 0 : (>>1$num + 1);
```

![Counter](screenshots/22.2.png)

---

## 7. Sequential Calculator

Each cycle's `$val1` is the previous cycle's result, like a real calculator, with `$out` reset to zero.

```tlv
   $val1[31:0] = $reset ? 32'b0 : >>1$out;

   $sum[31:0]  = $val1 + $val2;
   $diff[31:0] = $val1 - $val2;
   $prod[31:0] = $val1 * $val2;
   $quot[31:0] = ($val2 != 0) ? ($val1 / $val2) : 32'b0;

   $out[31:0] = $reset ? 32'b0 :
                $op[1:0] == 0 ? $sum  :
                $op[1:0] == 1 ? $diff :
                $op[1:0] == 2 ? $prod : $quot;
```

![Sequential calculator](screenshots/23.1.png)

---

## 8. Counter and Calculator in Pipeline

Calculator and counter placed in stage `@1` of a `|calc` pipeline.

```tlv
|calc
   @1
      $sum[31:0]  = $val1 + $val2;
      $diff[31:0] = $val1 - $val2;
      $prod[31:0] = $val1 * $val2;
      $quot[31:0] = ($val2 != 0) ? ($val1 / $val2) : 32'b0;

      $out[31:0] = $reset ? 32'b0 :
                   $op[1:0] == 0 ? $sum  :
                   $op[1:0] == 1 ? $diff :
                   $op[1:0] == 2 ? $prod :
                   $quot;

      $cnt[31:0] = $reset ? 32'b0 : (>>1$cnt + 1);
```

![Counter and calculator in pipeline](screenshots/27.1.png)

---

## 9. 2-Cycle Calculator

For high frequency, the calculation happens every other cycle. A single-bit `$valid` toggles each cycle, and the output mux is retimed to `@2` (no functional change).

```tlv
|calc
   @1
      $sum[31:0]  = $val1 + $val2;
      $diff[31:0] = $val1 - $val2;
      $prod[31:0] = $val1 * $val2;
      $quot[31:0] = ($val2 != 0) ? ($val1 / $val2) : 32'b0;

      $valid = $reset ? 1'b0 : (>>1$valid + 1'b1);

   @2
      $out[31:0] = $valid ?
                      ($op[1:0] == 0 ? $sum  :
                       $op[1:0] == 1 ? $diff :
                       $op[1:0] == 2 ? $prod :
                       $quot) : 32'b0;
```

![2-cycle calculator](screenshots/27.2.png)

---

## 10. Total Distance (Pythagorean Pipeline)

Pythagorean pipeline extended to accumulate total distance over several "hops" in stage `@4`.

```tlv
|calc
   ?$valid
      @1
         $aa_sq[7:0] = $aa[3:0] ** 2;
         $bb_sq[7:0] = $bb[3:0] ** 2;
      @2
         $cc_sq[8:0] = $aa_sq + $bb_sq;
      @3
         $cc[4:0] = sqrt($cc_sq);

   @4
      $tot_dist[63:0] =
         *reset ? '0 :
         $valid ? >>1$tot_dist + $cc : >>1$tot_dist;
```

![Total distance](screenshots/30.1.png)

---

## 11. 2-Cycle Calculator with Validity

`$valid_or_reset` is the *when* condition for the calculation, instead of zeroing `$out`.

```tlv
|calc
   @1
      $valid = $reset ? 1'b0 : !(>>1$valid);
      $valid_or_reset = $valid || $reset;

   ?$valid_or_reset
      @1
         $sum[31:0]  = $val1 + $val2;
         $diff[31:0] = $val1 - $val2;
         $prod[31:0] = $val1 * $val2;
         $quot[31:0] = ($val2 != 0) ? ($val1 / $val2) : 32'b0;

      @2
         $out[31:0] = $op[1:0] == 0 ? $sum  :
                      $op[1:0] == 1 ? $diff :
                      $op[1:0] == 2 ? $prod :
                      $quot;
```

![2-cycle calculator with validity](screenshots/31.1.png)

---

## 12. Calculator with Single-Value Memory

Added `mem` (op 5) and `recall` (op 4) with a single 32-bit memory register.

```tlv
|calc
   @1
      $val1[31:0] = >>2$out;
      $val2[31:0] = $rand2[3:0];
      $op[2:0]    = $rand3[2:0];

      $valid = $reset ? 1'b0 : >>1$valid + 1'b1;

      $add[31:0] = $val1 + $val2;
      $sub[31:0] = $val1 - $val2;
      $mul[31:0] = $val1 * $val2;
      $div[31:0] = ($val2 != 0) ? ($val1 / $val2) : 32'd0;

      $out[31:0] =
         $reset ? 32'b0 :
         ($op == 3'd0) ? $add :
         ($op == 3'd1) ? $sub :
         ($op == 3'd2) ? $mul :
         ($op == 3'd3) ? $div :
         ($op == 3'd4) ? >>2$mem :
                         >>2$out;

      $mem[31:0] =
         $reset ? 32'b0 :
         ($op == 3'd5) ? >>2$out :
                         >>2$mem;
```

![Calculator with memory](screenshots/32.1.png)

---

## Credits

- Workshop and slides: Steve Hoover, Redwood EDA, and VLSI System Design
- Workshop content: https://github.com/stevehoover/RISC-V_MYTH_Workshop
- Slide content is © Redwood EDA / VLSI System Design. This folder contains only my own lab work and notes.
