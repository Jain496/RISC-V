# Day 4: Building a RISC-V Core in TL-Verilog (MYTH Workshop)

My lab work and code from the **RISC-V based MYTH workshop** (*Microprocessor for You in Thirty Hours*), Day 4 and Day 5 material, written in **TL-Verilog** and simulated in the **Makerchip** IDE.

> Workshop credit: labs by **Steve Hoover (Redwood EDA)** with **VLSI System Design**.
> Starting-point code: <https://github.com/stevehoover/RISC-V_MYTH_Workshop>

---

## Contents

1. [Goal](#goal)
2. [Tools](#tools)
3. [Lab progress](#lab-progress)
4. [Implementation plan](#implementation-plan)
5. [Lab-by-lab code](#lab-by-lab-code)
6. [Current full code](#current-full-code)
7. [Next steps](#next-steps)

---

## Goal

Build a RISC-V (RV32I subset) CPU step by step, first as a simple single-cycle core and then as a pipelined core. The test program adds the numbers 1 to 9. The final result is expected in register `x10`:

```
x10 == 1+2+3+4+5+6+7+8+9 = 45
```

The test program (assembled with `m4_asm`):

```
m4_asm(ADD,  r10, r0,  r0)             // a0 = 0
m4_asm(ADD,  r14, r10, r0)             // a4 (sum) = 0
m4_asm(ADDI, r12, r10, 1010)           // a2 = 10 (loop count)
m4_asm(ADD,  r13, r10, r0)             // a3 (counter) = 0
// Loop:
m4_asm(ADD,  r14, r13, r14)            // sum += counter
m4_asm(ADDI, r13, r13, 1)              // counter++
m4_asm(BLT,  r13, r12, 1111111111000)  // if counter < 10, branch back to the loop
m4_asm(ADD,  r10, r14, r0)             // a0 = sum
```

## Tools

| Tool | Used for |
|---|---|
| Makerchip (myth.makerchip.com) | Writing, compiling and simulating TL-Verilog |
| TL-Verilog / SandPiper | Hardware description language and compiler |

## Lab progress

| Lab | Status |
|---|---|
| Next PC | Done, waveform checked |
| Fetch (parts 1 and 2) | Done, waveform checked (`$instr` = `0000_0533` at first instruction) |
| Instruction types decode | Done, waveform checked |
| Instruction immediate decode | Done, waveform checked |
| Instruction field decode (with `when` conditions) | Done |
| Instruction decode (`$is_beq` ... `$is_add`) | Done, waveform checked |
| Register file read (parts 1 and 2) | Done, waveform checked |
| ALU (ADD, ADDI) | Done, waveform checked |
| Register file write | Done, waveform checked |
| Branches: `$taken_br`, `$br_tgt_pc` and PC mux | Done, loop runs in the waveform |
| Testbench (`*passed`) | Next |
| Pipelining, control and read-after-write hazards | Next (Day 5) |

## Implementation plan

Block diagram of the example core: PC with +1 / branch-target mux, instruction memory read, decoder, register file read, ALU, data memory read/write, register file write.

Implementation order used in the workshop:

1. Program counter
2. Instruction memory read (fetch)
3. Decode
4. Register file read
5. ALU
6. Register file write
7. Branches (branch target back into the PC)

Everything lives in one pipeline, `|cpu`, with the logic placed in stages `@0` and `@1` for the single-cycle version.

## Lab-by-lab code

All code below goes inside `|cpu` in the Makerchip template. The macros (`m4+imem`, `m4+rf`, `m4+cpu_viz`) are at the bottom of the file.

### 1. Next PC (`@0`)

Reset `$pc` to 0 if the previous instruction was a reset, otherwise add 4 (one 32-bit instruction).

```
|cpu
   @0
      $reset = *reset;
      $pc[31:0] = >>1$reset ? 32'b0 : >>1$pc + 32'd4;
```

Check: after reset, `$pc` goes 0, 4, 8, C, ...

### 2. Fetch

Uncomment `m4+imem(@1)` and `m4+cpu_viz(@4)` at the bottom, then drive the imem inputs:

```
@0
   $imem_rd_en = !$reset;
   $imem_rd_addr[M4_IMEM_INDEX_CNT-1:0] = $pc[M4_IMEM_INDEX_CNT+1:2];
@1
   $instr[31:0] = $imem_rd_data[31:0];
```

`$pc` is a byte address and instructions are 4 bytes, so the instruction index is `$pc[M4_IMEM_INDEX_CNT+1:2]`.

Check: the first instruction after reset is `ADD r10, r0, r0` = `0x00000533`.

![Next PC and Fetch: code, diagram and waveform](screenshots/39.1.png)

### 3. Instruction types decode

`$instr[6:2]` decides the type (I, R, S, B, J, U). `x` is a don't-care bit.

```
$is_i_instr = $instr[6:2] ==? 5'b0000x ||
              $instr[6:2] ==? 5'b001x0 ||
              $instr[6:2] ==? 5'b11001;
$is_u_instr = $instr[6:2] ==? 5'b0x101;
$is_s_instr = $instr[6:2] ==? 5'b0100x;
$is_r_instr = $instr[6:2] ==? 5'b01011 ||
              $instr[6:2] ==? 5'b011x0 ||
              $instr[6:2] ==? 5'b10100;
$is_b_instr = $instr[6:2] ==? 5'b11000;
$is_j_instr = $instr[6:2] ==? 5'b11011;
```

Check: for this program, ADD gives R, ADDI gives I, BLT gives B. Exactly one type signal should be 1 for each instruction.

![Instruction types: code and diagram](screenshots/40.2.png)

![Instruction types: waveform](screenshots/40.1.png)

### 4. Immediate decode

The immediate is built differently for each instruction type, with the sign bit `$instr[31]` extended to 32 bits.

```
$imm[31:0] = $is_i_instr ? { {21{$instr[31]}}, $instr[30:20] } :
             $is_s_instr ? { {21{$instr[31]}}, $instr[30:25], $instr[11:7] } :
             $is_b_instr ? { {20{$instr[31]}}, $instr[7], $instr[30:25], $instr[11:8], 1'b0 } :
             $is_u_instr ? { $instr[31:12], 12'b0 } :
             $is_j_instr ? { {12{$instr[31]}}, $instr[19:12], $instr[20], $instr[30:21], 1'b0 } :
                           32'b0;
```

Why S is split in three pieces: a store has no `rd`, so the 12-bit immediate is cut around `rs1`/`rs2`, which stay in the same bit positions as the other formats. The low part `imm[4:0]` sits where `rd` would be (`$instr[11:7]`).

Expected for this program: ADDI gives 10 and 1, BLT gives `0xFFFFFFF8` (-8).

![Immediate decode: code and diagram](screenshots/41.1.png)

### 5. Instruction field decode (with `when` conditions)

Fields such as `rs2` only mean something for some instruction types, so each is extracted only when valid.

```
$funct7_valid = $is_r_instr;
$rs2_valid    = $is_r_instr || $is_s_instr || $is_b_instr;
$rs1_valid    = $is_r_instr || $is_i_instr || $is_s_instr || $is_b_instr;
$funct3_valid = $is_r_instr || $is_i_instr || $is_s_instr || $is_b_instr;
$rd_valid     = $is_r_instr || $is_i_instr || $is_u_instr || $is_j_instr;

?$funct7_valid
   $funct7[6:0] = $instr[31:25];
?$rs2_valid
   $rs2[4:0] = $instr[24:20];
?$rs1_valid
   $rs1[4:0] = $instr[19:15];
?$funct3_valid
   $funct3[2:0] = $instr[14:12];
?$rd_valid
   $rd[4:0] = $instr[11:7];
$opcode[6:0] = $instr[6:0];
```

![Instruction field decode: code and diagram](screenshots/42.1.png)

### 6. Instruction decode

```
$dec_bits[10:0] = {$funct7[5], $funct3, $opcode};
$is_beq  = $dec_bits ==? 11'bx_000_1100011;
$is_bne  = $dec_bits ==? 11'bx_001_1100011;
$is_blt  = $dec_bits ==? 11'bx_100_1100011;
$is_bge  = $dec_bits ==? 11'bx_101_1100011;
$is_bltu = $dec_bits ==? 11'bx_110_1100011;
$is_bgeu = $dec_bits ==? 11'bx_111_1100011;
$is_addi = $dec_bits ==? 11'bx_000_0010011;
$is_add  = $dec_bits ==? 11'b0_000_0110011;

`BOGUS_USE($is_beq $is_bne $is_blt $is_bge $is_bltu $is_bgeu $is_addi $is_add)
```

`BOGUS_USE` takes space-separated names (no commas) and only silences unused-signal warnings.

![Instruction decode: code and diagram](screenshots/43.1.png)

### 7. Register file read

Uncomment `m4+rf(@1, @1)`, then:

```
$rf_rd_en1 = $rs1_valid;
$rf_rd_index1[4:0] = $rs1;
$rf_rd_en2 = $rs2_valid;
$rf_rd_index2[4:0] = $rs2;

$src1_value[31:0] = $rf_rd_data1;
$src2_value[31:0] = $rf_rd_data2;
```

On reset every register holds its own index (`x5 = 32'd5`), so a correct read is easy to spot before anything has been written.

### 8. ALU

```
$result[31:0] = $is_addi ? $src1_value + $imm :
                $is_add  ? $src1_value + $src2_value :
                           32'bx;
```

Only ADD and ADDI for now. The other instructions are added later.

### 9. Register file write

```
$rf_wr_en = $rd_valid && $rd != 5'b0;   // x0 is always zero, ignore writes to it
$rf_wr_index[4:0] = $rd;
$rf_wr_data[31:0] = $result;
```

### 10. Branches: branch condition

```
$taken_br = $is_beq  ? ($src1_value == $src2_value) :
            $is_bne  ? ($src1_value != $src2_value) :
            $is_blt  ? (($src1_value < $src2_value) ^ ($src1_value[31] != $src2_value[31])) :
            $is_bge  ? (($src1_value >= $src2_value) ^ ($src1_value[31] != $src2_value[31])) :
            $is_bltu ? ($src1_value < $src2_value) :
            $is_bgeu ? ($src1_value >= $src2_value) :
                       1'b0;
```

BLT and BGE compare unsigned in Verilog, so the result is flipped (XOR) when the two sign bits differ. BLTU and BGEU are genuinely unsigned and need no correction.

### 11. Branches: branch target and PC mux

```
// in @1
$br_tgt_pc[31:0] = $pc + $imm;

// in @0
$pc[31:0] = >>1$reset ? 32'b0 :
            >>1$taken_br ? >>1$br_tgt_pc :
                           >>1$pc + 32'd4;
```

When the previous instruction took a branch, the PC loads the previous branch target. Otherwise it adds 4.

### Results

With branches working, the program loops: `$pc` repeats `0x10`, `0x14`, `0x18`, `$src1_value` counts up through 1 to 9, `$taken_br` pulses at each BLT while the counter is below 10, and after the last pass the PC continues to `0x1c`.

![Waveform: decode signals, `$br_tgt_pc`, `$is_blt`](screenshots/52.3.png)

![Waveform: instruction types](screenshots/52.4.png)

![Waveform: `$pc`, `$result`, register file signals, `$src1_value`, `$taken_br`](screenshots/52.5.png)

![Viz: instruction memory and register file](screenshots/52.2.png)

![Diagram of the complete core](screenshots/52.6.png)

![Complete code in Makerchip](screenshots/52.1.png)

## Current full code

```
\m4_TLV_version 1d: tl-x.org
\SV
   // This code can be found in: https://github.com/stevehoover/RISC-V_MYTH_Workshop

   m4_include_lib(['https://raw.githubusercontent.com/BalaDhinesh/RISC-V_MYTH_Workshop/master/tlv_lib/risc-v_shell_lib.tlv'])

\SV
   m4_makerchip_module   // (Expanded in Nav-TLV pane.)
\TLV

   // Sum 1 to 9 program
   m4_asm(ADD, r10, r0, r0)
   m4_asm(ADD, r14, r10, r0)
   m4_asm(ADDI, r12, r10, 1010)
   m4_asm(ADD, r13, r10, r0)
   // Loop:
   m4_asm(ADD, r14, r13, r14)
   m4_asm(ADDI, r13, r13, 1)
   m4_asm(BLT, r13, r12, 1111111111000)
   m4_asm(ADD, r10, r14, r0)

   m4_define_hier(['M4_IMEM'], M4_NUM_INSTRS)

   |cpu
      @0
         $reset = *reset;

         // Next PC (with branch redirect)
         $pc[31:0] = >>1$reset ? 32'b0 :
                     >>1$taken_br ? >>1$br_tgt_pc :
                                    >>1$pc + 32'd4;

         // Fetch
         $imem_rd_en = !$reset;
         $imem_rd_addr[M4_IMEM_INDEX_CNT-1:0] = $pc[M4_IMEM_INDEX_CNT+1:2];

      @1
         $instr[31:0] = $imem_rd_data[31:0];

         // Instruction types
         $is_i_instr = $instr[6:2] ==? 5'b0000x ||
                       $instr[6:2] ==? 5'b001x0 ||
                       $instr[6:2] ==? 5'b11001;
         $is_u_instr = $instr[6:2] ==? 5'b0x101;
         $is_s_instr = $instr[6:2] ==? 5'b0100x;
         $is_r_instr = $instr[6:2] ==? 5'b01011 ||
                       $instr[6:2] ==? 5'b011x0 ||
                       $instr[6:2] ==? 5'b10100;
         $is_b_instr = $instr[6:2] ==? 5'b11000;
         $is_j_instr = $instr[6:2] ==? 5'b11011;

         // Immediate
         $imm[31:0] = $is_i_instr ? { {21{$instr[31]}}, $instr[30:20] } :
                      $is_s_instr ? { {21{$instr[31]}}, $instr[30:25], $instr[11:7] } :
                      $is_b_instr ? { {20{$instr[31]}}, $instr[7], $instr[30:25], $instr[11:8], 1'b0 } :
                      $is_u_instr ? { $instr[31:12], 12'b0 } :
                      $is_j_instr ? { {12{$instr[31]}}, $instr[19:12], $instr[20], $instr[30:21], 1'b0 } :
                                    32'b0;

         // Fields
         $funct7_valid = $is_r_instr;
         $rs2_valid    = $is_r_instr || $is_s_instr || $is_b_instr;
         $rs1_valid    = $is_r_instr || $is_i_instr || $is_s_instr || $is_b_instr;
         $funct3_valid = $is_r_instr || $is_i_instr || $is_s_instr || $is_b_instr;
         $rd_valid     = $is_r_instr || $is_i_instr || $is_u_instr || $is_j_instr;

         ?$funct7_valid
            $funct7[6:0] = $instr[31:25];
         ?$rs2_valid
            $rs2[4:0] = $instr[24:20];
         ?$rs1_valid
            $rs1[4:0] = $instr[19:15];
         ?$funct3_valid
            $funct3[2:0] = $instr[14:12];
         ?$rd_valid
            $rd[4:0] = $instr[11:7];
         $opcode[6:0] = $instr[6:0];

         // Instruction decode
         $dec_bits[10:0] = {$funct7[5], $funct3, $opcode};
         $is_beq  = $dec_bits ==? 11'bx_000_1100011;
         $is_bne  = $dec_bits ==? 11'bx_001_1100011;
         $is_blt  = $dec_bits ==? 11'bx_100_1100011;
         $is_bge  = $dec_bits ==? 11'bx_101_1100011;
         $is_bltu = $dec_bits ==? 11'bx_110_1100011;
         $is_bgeu = $dec_bits ==? 11'bx_111_1100011;
         $is_addi = $dec_bits ==? 11'bx_000_0010011;
         $is_add  = $dec_bits ==? 11'b0_000_0110011;

         `BOGUS_USE($is_beq $is_bne $is_blt $is_bge $is_bltu $is_bgeu $is_addi $is_add)

         // Register file read
         $rf_rd_en1 = $rs1_valid;
         $rf_rd_index1[4:0] = $rs1;
         $rf_rd_en2 = $rs2_valid;
         $rf_rd_index2[4:0] = $rs2;
         $src1_value[31:0] = $rf_rd_data1;
         $src2_value[31:0] = $rf_rd_data2;

         // ALU
         $result[31:0] = $is_addi ? $src1_value + $imm :
                         $is_add  ? $src1_value + $src2_value :
                                    32'bx;

         // Register file write
         $rf_wr_en = $rd_valid && $rd != 5'b0;
         $rf_wr_index[4:0] = $rd;
         $rf_wr_data[31:0] = $result;

         // Branch condition
         $taken_br = $is_beq  ? ($src1_value == $src2_value) :
                     $is_bne  ? ($src1_value != $src2_value) :
                     $is_blt  ? (($src1_value < $src2_value) ^ ($src1_value[31] != $src2_value[31])) :
                     $is_bge  ? (($src1_value >= $src2_value) ^ ($src1_value[31] != $src2_value[31])) :
                     $is_bltu ? ($src1_value < $src2_value) :
                     $is_bgeu ? ($src1_value >= $src2_value) :
                                1'b0;
         $br_tgt_pc[31:0] = $pc + $imm;

   // Assert these to end simulation (before Makerchip cycle limit).
   *passed = *cyc_cnt > 40;
   *failed = 1'b0;

   // Macro instantiations: instruction memory, register file, data memory, visualization
   |cpu
      m4+imem(@1)
      m4+rf(@1, @1)
      //m4+dmem(@4)

   m4+cpu_viz(@4)
\SV
   endmodule
```

## Next steps

**Testbench.** Replace the template's `*passed` line with a check on `x10`:

```
*passed = |cpu/xreg[10]>>5$value == (1+2+3+4+5+6+7+8+9);
```

Check the log for the passed message.

**Day 5.** Pipelining the core: control and read-after-write hazards.

## References

- Workshop repository: <https://github.com/stevehoover/RISC-V_MYTH_Workshop>
- Makerchip IDE: <https://makerchip.com>
- RISC-V base ISA manual (instruction formats, Figure 2.3)
