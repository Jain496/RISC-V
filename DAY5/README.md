# Day 5: Pipelined RISC-V (RV32I) Core in TL-Verilog

This folder documents my Day 5 work in the RISC-V MYTH Workshop (Microprocessor for You in Thirty Hours). I started from the single stage RISC-V core I finished on Day 4 and turned it into a pipelined core that issues about one instruction per cycle. Everything is written in TL-Verilog and simulated in Makerchip.

By the end of the day the core has:

1. A 3 cycle `$valid` pipeline as a safe first step
2. Logic split into pipeline stages `@0` to `@5`
3. Register file bypass
4. Branch squashing
5. Complete RV32I decode and ALU
6. Load redirect, load data write back and a data memory
7. JAL and JALR jumps

## Contents

1. Starting point and test program
2. Lab 1: 3 cycle valid
3. Lab 2: 3 cycle RISC-V
4. Lab 3: Partition into pipeline stages
5. Lab 4: Register file bypass
6. Lab 5: Branches at one instruction per cycle
7. Lab 6: Complete instruction decode
8. Lab 7: Complete ALU
9. Lab 8: Redirect loads
10. Lab 9: Load data
11. Lab 10: Data memory
12. Lab 11: Load and store in the program
13. Lab 12: Jumps
14. Final code
15. Results and screenshots
16. What I learned

## 1. Starting point and test program

My Day 4 core already had the PC, instruction fetch, instruction type decode, immediate decode, field extraction, register file read and write, ADD and ADDI in the ALU, branches and a testbench. All of that logic sat in a single stage. For Day 5 I reused it and moved most of it into different stages.

Before changing anything I saved the working Day 4 version as a separate backup.

The test program sums 1 to 9 in a loop, and later stores the result to memory and loads it back:

```
m4_asm(ADD,  r10, r0,  r0)             // r10 = 0
m4_asm(ADD,  r14, r10, r0)             // sum = 0
m4_asm(ADDI, r12, r10, 1010)           // limit = 10 (immediates are binary)
m4_asm(ADD,  r13, r10, r0)             // counter = 0
// loop:
m4_asm(ADD,  r14, r13, r14)            // sum += counter
m4_asm(ADDI, r13, r13, 1)              // counter++
m4_asm(BLT,  r13, r12, 1111111111000)  // branch back while counter < limit
m4_asm(ADD,  r10, r14, r0)             // r10 = final sum
m4_asm(SW,   r0,  r10, 100)            // added in Lab 11: store sum at byte address 4
m4_asm(LW,   r15, r0,  100)            // added in Lab 11: load it back into r15
```

The sum is 1+2+...+9 = 45 = `0x2d`. Registers reset to their own index (x5 is 5, x15 is 15), which made register reads easy to check.

The pass condition started on `xreg[10]` and moved to `xreg[15]` in Lab 11:

```
*passed = |cpu/xreg[15]>>5$value == (1+2+3+4+5+6+7+8+9);
*failed = 1'b0;
```

## 2. Lab 1: 3 cycle valid

**Goal:** make the pipeline correct before making it fast. If a new instruction starts only every 3 cycles, each instruction finishes before the next one needs its result, so no hazard can happen.

**What I added in `@0`:**

```
$start = >>1$reset && !$reset;        // first cycle after reset ends
$valid = $reset ? 1'b0 :
         $start ? 1'b1 :
                  >>3$valid;          // repeat every 3 cycles
```

In the waveform, `$start` pulses for one cycle right after reset ends, and `$valid` pulses with `$start` and then every 3 cycles.

## 3. Lab 2: 3 cycle RISC-V

**Goal:** make bubbles (`$valid` equal to 0) harmless.

**What I changed:**

1. Gated the register file write with `$valid`.
2. Added `$valid_taken_br = $valid && $taken_br` for the PC redirect, so an invalid branch cannot redirect.
3. Made `$inc_pc` its own signal so it can be read from 3 cycles back.

```
$inc_pc[31:0] = $pc + 32'd4;
$pc[31:0] = >>1$reset ? 32'd0 :
            >>3$valid_taken_br ? >>3$br_tgt_pc :
                                 >>3$inc_pc;

$rf_wr_en = $rd_valid && ($rd != 5'b0) && $valid;
$valid_taken_br = $valid && $taken_br;
```

**Why `>>3`:** in this slow mode the next valid instruction follows the previous valid instruction, which was 3 cycles ago.

## 4. Lab 3: Partition into pipeline stages

**Goal:** give each function its own stage.

```
@0   $reset, $valid, PC mux, $inc_pc, instruction memory address
@1   $instr, type decode, $imm, field extraction, $dec_bits and $is_* flags
@2   register file read (rf_rd_en and rf_rd_index), $src1_value, $src2_value
@3   ALU $result, $taken_br, $br_tgt_pc, $valid_taken_br, register file write
```

The register file macro reads in `@2` and writes in `@3`:

```
|cpu
   m4+imem(@1)
   m4+rf(@2, @3)
```

**Rule I learned:** a signal can be used in the same stage or a later one, never an earlier one. TL-Verilog aligns values between stages automatically, so I removed the old `>>1` dependencies inside the pipeline.

## 5. Lab 4: Register file bypass

**Goal:** prepare for one instruction per cycle.

**Problem:** the next instruction can read a register in `@2` in the same cycle that the previous instruction is still producing its value in `@3`. The register file has not been updated yet, so the read would return an old value.

**Fix:** if the previous instruction was writing the register file, and its destination matches the register being read, take its write data directly.

```
$src1_value[31:0] = (>>1$rf_wr_en && (>>1$rf_wr_index == $rf_rd_index1)) ? >>1$rf_wr_data :
                                                                           $rf_rd_data1;
$src2_value[31:0] = (>>1$rf_wr_en && (>>1$rf_wr_index == $rf_rd_index2)) ? >>1$rf_wr_data :
                                                                           $rf_rd_data2;
```

I forward `$rf_wr_data` and not `$result`. They are equal for normal instructions, but `$rf_wr_data` also carries load data (Lab 9), so it stays correct after a load.

## 6. Lab 5: Branches at one instruction per cycle

**Goal:** remove the 3 cycle spacing.

**Changes:**

1. Removed `$start` and the repeating `$valid` from `@0`.
2. The PC now increments every cycle, so the default PC source became `>>1$inc_pc`.
3. Moved `$valid` to `@3`. An instruction is valid only if neither of the previous two instructions was a valid taken branch.
4. The branch redirect stays at `>>3`.

```
// @0
$pc[31:0] = >>1$reset ? 32'd0 :
            >>3$valid_taken_br ? >>3$br_tgt_pc :
                                 >>1$inc_pc;

// @3
$valid = !$reset && !(>>1$valid_taken_br || >>2$valid_taken_br);
```

**Why 2 cycles:** a branch is resolved in `@3`, but by then two more instructions from the wrong path are already in the pipeline. Marking them invalid stops them from writing the register file or redirecting the PC. This costs 2 cycles on every taken branch.

## 7. Lab 6: Complete instruction decode

**Goal:** identify every RV32I instruction (except FENCE, ECALL and EBREAK).

Each instruction is identified from an 11 bit value of `{instr[30], funct3, opcode}`, matched with `==?` so that `x` bits are don't cares:

```
$dec_bits[10:0] = {$instr[30], $funct3, $opcode};
$is_beq  = $dec_bits ==? 11'bx_000_1100011;
$is_add  = $dec_bits ==? 11'b0_000_0110011;
$is_sub  = $dec_bits ==? 11'b1_000_0110011;
$is_srai = $dec_bits ==? 11'b1_101_0010011;
```

I decoded these groups:

1. Upper immediate and jumps: LUI, AUIPC, JAL, JALR
2. Branches: BEQ, BNE, BLT, BGE, BLTU, BGEU
3. Stores: SB, SH, SW
4. Immediate arithmetic: ADDI, SLTI, SLTIU, XORI, ORI, ANDI, SLLI, SRLI, SRAI
5. Register arithmetic: ADD, SUB, SLL, SLT, SLTU, XOR, SRL, SRA, OR, AND
6. All loads treated the same, decoded from the opcode only: `$is_load = $opcode == 7'b0000011;`

**Why bit 30 and not `$funct7[5]`:** `$funct7` only exists for R type instructions. SRAI is an I type that still needs bit 30 to be told apart from SRLI.

Until the new instructions were used, I silenced the unused signal warnings with `` `BOGUS_USE(...) `` (signal names separated by spaces, no commas).

## 8. Lab 7: Complete ALU

**Goal:** give every instruction a `$result`.

SLT, SLTI, SRA and SRAI need intermediate signals:

```
$sltu_rslt[31:0]  = {31'b0, $src1_value < $src2_value};
$sltiu_rslt[31:0] = {31'b0, $src1_value < $imm};

$sext_src1[63:0]  = { {32{$src1_value[31]}}, $src1_value };
$sra_rslt[63:0]   = $sext_src1 >> $src2_value[4:0];
$srai_rslt[63:0]  = $sext_src1 >> $imm[4:0];
```

1. SLT and SLTI reuse the unsigned compares. If the two sign bits match, the unsigned answer is right. If they differ, the answer is just bit 31 of source 1.
2. SRA and SRAI shift a 64 bit sign extended copy and keep the low 32 bits, so the top bits fill with the sign.
3. JAL and JALR write `PC + 4` into `rd` (the return address).
4. LUI is `{imm[31:12], 12'b0}` and AUIPC is `PC + imm`.

The `$result` mux lists every instruction in a ternary chain and ends with `32'bx` as the default.

## 9. Lab 8: Redirect loads

**Goal:** handle the load hazard.

**Problem:** load data is not ready until `@5`, so the two instructions behind a load cannot be allowed to run. A load is treated like a branch.

```
// @3
$valid_load = $valid && $is_load;
$valid = !$reset && !(>>1$valid_taken_br || >>2$valid_taken_br ||
                      >>1$valid_load     || >>2$valid_load);

// @0, added to the PC mux after the branch case
>>3$valid_load ? >>3$inc_pc :
```

The PC is sent back to the instruction right after the load, so the squashed instructions are fetched again. The branch case stays first in the mux, so a taken branch wins over a load redirect.

## 10. Lab 9: Load data

**Goal:** write the loaded value into the register file.

1. Loads and stores compute their address exactly like ADDI (`rs1 + imm`), so I added `$is_load` and `$is_s_instr` to the `$result` mux.
2. A load's data shows up two instructions later, using the write slot freed by the squashed instructions.

```
$rf_wr_en         = ($rd_valid && ($rd != 5'b0) && $valid) || >>2$valid_load;
$rf_wr_index[4:0] = >>2$valid_load ? >>2$rd      : $rd;
$rf_wr_data[31:0] = >>2$valid_load ? >>2$ld_data : $result;
```

3. As a temporary step, `$ld_data` was tied to zero in a new `@5` stage, and `m4+cpu_viz` moved to `@5`.

## 11. Lab 10: Data memory

**Goal:** connect a real data memory.

The memory has 16 words of 32 bits, so it uses address bits `[5:2]`. I enabled `m4+dmem(@4)` and replaced the temporary zero with the memory output:

```
// @4
$dmem_wr_en         = $is_s_instr && $valid;
$dmem_addr[3:0]     = $result[5:2];
$dmem_wr_data[31:0] = $src2_value;
$dmem_rd_en         = $is_load;

// @5
$ld_data[31:0] = $dmem_rd_data;
```

```
|cpu
   m4+imem(@1)
   m4+rf(@2, @3)
   m4+dmem(@4)

m4+cpu_viz(@5)
```

## 12. Lab 11: Load and store in the program

**Goal:** test the memory path end to end.

I added a store and a load to the end of the program, and moved the pass condition to register 15:

```
m4_asm(SW, r0,  r10, 100)    // store the sum at byte address 4
m4_asm(LW, r15, r0,  100)    // load it back into x15
```

The store directly follows `ADD r10, r14, r0`, so it also exercises the register file bypass.

## 13. Lab 12: Jumps

**Goal:** add JAL and JALR.

1. JAL jumps to `PC + imm`, the same calculation as a branch target, so it reuses `$br_tgt_pc`.
2. JALR jumps to `rs1 + imm`, so it needs its own target.
3. Both write `PC + 4` into `rd`, and both squash the two instructions behind them, like a taken branch.

```
// @3
$is_jump           = $is_jal || $is_jalr;
$valid_jump        = $valid && $is_jump;
$jalr_tgt_pc[31:0] = $src1_value + $imm;

$valid = !$reset && !(>>1$valid_taken_br || >>2$valid_taken_br ||
                      >>1$valid_load     || >>2$valid_load     ||
                      >>1$valid_jump     || >>2$valid_jump);

// @0
$pc[31:0] = >>1$reset ? 32'd0 :
            >>3$valid_taken_br                ? >>3$br_tgt_pc :
            >>3$valid_load                    ? >>3$inc_pc :
            (>>3$valid_jump && >>3$is_jal)    ? >>3$br_tgt_pc :
            (>>3$valid_jump && >>3$is_jalr)   ? >>3$jalr_tgt_pc :
                                                >>1$inc_pc;
```

## 14. Final code

This is the complete `top.tlv` I ran in Makerchip for Day 5.

```
\m4_TLV_version 1d: tl-x.org
\SV
   m4_include_lib(['https://raw.githubusercontent.com/BalaDhinesh/RISC-V_MYTH_Workshop/master/tlv_lib/risc-v_shell_lib.tlv'])

\SV
   m4_makerchip_module   // (Expanded in Nav-TLV pane.)
\TLV

   // /====================\
   // | Sum 1 to 9 Program |
   // \====================/
   //
   // Program for MYTH Workshop to test RV32I
   // Add 1,2,3,...,9 (in that order).
   //
   // Regs:
   //  r10 (a0): In: 0, Out: final sum
   //  r12 (a2): 10
   //  r13 (a3): 1..10
   //  r14 (a4): Sum
   //
   // External to function:
   m4_asm(ADD, r10, r0, r0)             // Initialize r10 (a0) to 0.
   // Function:
   m4_asm(ADD, r14, r10, r0)            // Initialize sum register a4 with 0x0
   m4_asm(ADDI, r12, r10, 1010)         // Store count of 10 in register a2.
   m4_asm(ADD, r13, r10, r0)            // Initialize intermediate sum register a3 with 0
   // Loop:
   m4_asm(ADD, r14, r13, r14)           // Incremental addition
   m4_asm(ADDI, r13, r13, 1)            // Increment intermediate register by 1
   m4_asm(BLT, r13, r12, 1111111111000) // If a3 is less than a2, branch to label named <loop>
   m4_asm(ADD, r10, r14, r0)            // Store final result to register a0 so that it can be read by main program
   m4_asm(SW, r0, r10, 100)             // Store the sum at byte address 4
   m4_asm(LW, r15, r0, 100)             // Load it back into r15

   // Optional:
   // m4_asm(JAL, r7, 00000000000000000000) // Done. Jump to itself (infinite loop).
   m4_define_hier(['M4_IMEM'], M4_NUM_INSTRS)

   |cpu

      @0
         $reset = *reset;

         // Next PC
         $pc[31:0] = >>1$reset ? 32'd0 :
                     >>3$valid_taken_br ? >>3$br_tgt_pc :
                     >>3$valid_load     ? >>3$inc_pc :
                     (>>3$valid_jump && >>3$is_jal)  ? >>3$br_tgt_pc :
                     (>>3$valid_jump && >>3$is_jalr) ? >>3$jalr_tgt_pc :
                                                       >>1$inc_pc;
         $inc_pc[31:0] = $pc + 32'd4;

         // Instruction memory read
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

         // Instruction fields
         $funct7_valid = $is_r_instr;
         ?$funct7_valid
            $funct7[6:0] = $instr[31:25];
         $rs2_valid = $is_r_instr || $is_s_instr || $is_b_instr;
         ?$rs2_valid
            $rs2[4:0] = $instr[24:20];
         $rs1_valid = $is_r_instr || $is_i_instr || $is_s_instr || $is_b_instr;
         ?$rs1_valid
            $rs1[4:0] = $instr[19:15];
         $funct3_valid = $is_r_instr || $is_i_instr || $is_s_instr || $is_b_instr;
         ?$funct3_valid
            $funct3[2:0] = $instr[14:12];
         $rd_valid = $is_r_instr || $is_i_instr || $is_u_instr || $is_j_instr;
         ?$rd_valid
            $rd[4:0] = $instr[11:7];
         $opcode[6:0] = $instr[6:0];

         // Instruction decode
         $dec_bits[10:0] = {$instr[30], $funct3, $opcode};

         // Upper immediate and jumps
         $is_lui   = $dec_bits ==? 11'bx_xxx_0110111;
         $is_auipc = $dec_bits ==? 11'bx_xxx_0010111;
         $is_jal   = $dec_bits ==? 11'bx_xxx_1101111;
         $is_jalr  = $dec_bits ==? 11'bx_000_1100111;

         // Branches
         $is_beq   = $dec_bits ==? 11'bx_000_1100011;
         $is_bne   = $dec_bits ==? 11'bx_001_1100011;
         $is_blt   = $dec_bits ==? 11'bx_100_1100011;
         $is_bge   = $dec_bits ==? 11'bx_101_1100011;
         $is_bltu  = $dec_bits ==? 11'bx_110_1100011;
         $is_bgeu  = $dec_bits ==? 11'bx_111_1100011;

         // Loads (all treated the same, opcode only)
         $is_load  = $opcode == 7'b0000011;

         // Stores
         $is_sb    = $dec_bits ==? 11'bx_000_0100011;
         $is_sh    = $dec_bits ==? 11'bx_001_0100011;
         $is_sw    = $dec_bits ==? 11'bx_010_0100011;

         // Immediate arithmetic
         $is_addi  = $dec_bits ==? 11'bx_000_0010011;
         $is_slti  = $dec_bits ==? 11'bx_010_0010011;
         $is_sltiu = $dec_bits ==? 11'bx_011_0010011;
         $is_xori  = $dec_bits ==? 11'bx_100_0010011;
         $is_ori   = $dec_bits ==? 11'bx_110_0010011;
         $is_andi  = $dec_bits ==? 11'bx_111_0010011;
         $is_slli  = $dec_bits ==? 11'b0_001_0010011;
         $is_srli  = $dec_bits ==? 11'b0_101_0010011;
         $is_srai  = $dec_bits ==? 11'b1_101_0010011;

         // Register arithmetic
         $is_add   = $dec_bits ==? 11'b0_000_0110011;
         $is_sub   = $dec_bits ==? 11'b1_000_0110011;
         $is_sll   = $dec_bits ==? 11'b0_001_0110011;
         $is_slt   = $dec_bits ==? 11'b0_010_0110011;
         $is_sltu  = $dec_bits ==? 11'b0_011_0110011;
         $is_xor   = $dec_bits ==? 11'b0_100_0110011;
         $is_srl   = $dec_bits ==? 11'b0_101_0110011;
         $is_sra   = $dec_bits ==? 11'b1_101_0110011;
         $is_or    = $dec_bits ==? 11'b0_110_0110011;
         $is_and   = $dec_bits ==? 11'b0_111_0110011;

         // Quiet the warnings for instructions not used yet (no commas)
         `BOGUS_USE($is_lui $is_auipc $is_jal $is_jalr $is_load $is_sb $is_sh $is_sw $is_slti $is_sltiu $is_xori $is_ori $is_andi $is_slli $is_srli $is_srai $is_sub $is_sll $is_slt $is_sltu $is_xor $is_srl $is_sra $is_or $is_and)

      @2
         // Register file read
         $rf_rd_en1 = $rs1_valid;
         $rf_rd_index1[4:0] = $rs1;
         $rf_rd_en2 = $rs2_valid;
         $rf_rd_index2[4:0] = $rs2;

         // Register file bypass
         $src1_value[31:0] = (>>1$rf_wr_en && (>>1$rf_wr_index == $rf_rd_index1)) ? >>1$rf_wr_data :
                                                                                    $rf_rd_data1;
         $src2_value[31:0] = (>>1$rf_wr_en && (>>1$rf_wr_index == $rf_rd_index2)) ? >>1$rf_wr_data :
                                                                                    $rf_rd_data2;

      @3
         // Valid only if none of the previous two instructions was a taken branch, load or jump
         $valid = !$reset && !(>>1$valid_taken_br || >>2$valid_taken_br ||
                               >>1$valid_load     || >>2$valid_load     ||
                               >>1$valid_jump     || >>2$valid_jump);

         // Intermediate results
         $sltu_rslt[31:0]  = {31'b0, $src1_value < $src2_value};
         $sltiu_rslt[31:0] = {31'b0, $src1_value < $imm};

         $sext_src1[63:0]  = { {32{$src1_value[31]}}, $src1_value };
         $sra_rslt[63:0]   = $sext_src1 >> $src2_value[4:0];
         $srai_rslt[63:0]  = $sext_src1 >> $imm[4:0];

         // ALU
         $result[31:0] =
              $is_andi    ? $src1_value & $imm :
              $is_ori     ? $src1_value | $imm :
              $is_xori    ? $src1_value ^ $imm :
              $is_addi    ? $src1_value + $imm :
              $is_slli    ? $src1_value << $imm[5:0] :
              $is_srli    ? $src1_value >> $imm[5:0] :
              $is_and     ? $src1_value & $src2_value :
              $is_or      ? $src1_value | $src2_value :
              $is_xor     ? $src1_value ^ $src2_value :
              $is_add     ? $src1_value + $src2_value :
              $is_sub     ? $src1_value - $src2_value :
              $is_sll     ? $src1_value << $src2_value[4:0] :
              $is_srl     ? $src1_value >> $src2_value[4:0] :
              $is_sltu    ? $sltu_rslt :
              $is_sltiu   ? $sltiu_rslt :
              $is_lui     ? {$imm[31:12], 12'b0} :
              $is_auipc   ? $pc + $imm :
              $is_jal     ? $pc + 32'd4 :
              $is_jalr    ? $pc + 32'd4 :
              $is_srai    ? $srai_rslt[31:0] :
              $is_slt     ? (($src1_value[31] == $src2_value[31]) ? $sltu_rslt :
                                                                    {31'b0, $src1_value[31]}) :
              $is_slti    ? (($src1_value[31] == $imm[31]) ? $sltiu_rslt :
                                                             {31'b0, $src1_value[31]}) :
              $is_sra     ? $sra_rslt[31:0] :
              $is_load    ? $src1_value + $imm :
              $is_s_instr ? $src1_value + $imm :
                            32'bx;

         // Branch condition
         $taken_br = $is_beq  ? ($src1_value == $src2_value) :
                     $is_bne  ? ($src1_value != $src2_value) :
                     $is_blt  ? (($src1_value < $src2_value) ^ ($src1_value[31] != $src2_value[31])) :
                     $is_bge  ? (($src1_value >= $src2_value) ^ ($src1_value[31] != $src2_value[31])) :
                     $is_bltu ? ($src1_value < $src2_value) :
                     $is_bgeu ? ($src1_value >= $src2_value) :
                                1'b0;
         $valid_taken_br = $valid && $taken_br;
         $valid_load = $valid && $is_load;
         $is_jump = $is_jal || $is_jalr;
         $valid_jump = $valid && $is_jump;
         $jalr_tgt_pc[31:0] = $src1_value + $imm;
         $br_tgt_pc[31:0] = $pc + $imm;

         // Register file write (load data is written 2 instructions after the load)
         $rf_wr_en = ($rd_valid && ($rd != 5'b0) && $valid) || >>2$valid_load;
         $rf_wr_index[4:0] = >>2$valid_load ? >>2$rd : $rd;
         $rf_wr_data[31:0] = >>2$valid_load ? >>2$ld_data : $result;

      @4
         // Data memory
         $dmem_wr_en = $is_s_instr && $valid;
         $dmem_addr[3:0] = $result[5:2];
         $dmem_wr_data[31:0] = $src2_value;
         $dmem_rd_en = $is_load;

      @5
         $ld_data[31:0] = $dmem_rd_data;

   *passed = |cpu/xreg[15]>>5$value == (1+2+3+4+5+6+7+8+9);
   *failed = 1'b0;

   // Macro instantiations for:
   //  o instruction memory
   //  o register file
   //  o data memory
   //  o CPU visualization
   |cpu
      m4+imem(@1)    // Args: (read stage)
      m4+rf(@2, @3)  // Args: (read stage, write stage)
      m4+dmem(@4)    // Args: (read/write stage)

   m4+cpu_viz(@5)    // Argument should be at least equal to the last stage of CPU logic
\SV
   endmodule
```

## 15. Results and screenshots

The simulation ends with `Simulation PASSED!!!`.

1. `x14` builds the running sum 1, 3, 6, 10, 15, 21, 28, 36, 45 (`0x01` to `0x2d`).
2. `x10` ends at `0x2d`.
3. After the `LW`, `x15` changes from `0x0f` to `0x2d`.
4. After each taken `BLT`, `$valid` drops for two cycles and then the PC returns to the loop start.

Fetch and decode signals in the waveform (`$pc`, `$inc_pc`, `$instr`, `$imm`, `$dec_bits`, the `$is_*` flags and the data memory signals):

![Fetch and decode waveform](screenshots/66.1.png)

ALU, register file and `$valid` signals in the waveform (`$result`, `$src1_value`, `$src2_value`, `$rf_wr_*`, `$sltu_rslt`, `$sra_rslt`, `$taken_br`, `$valid`, `$valid_jump`, `$jalr_tgt_pc`):

![ALU and register file waveform](screenshots/66.2.png)

Final register values (x10, x14 and x15 all reaching `0x2d`):

![Register values](screenshots/66.3.png)

## 16. What I learned

1. How a waterfall diagram shows instructions overlapping in time
2. How to place logic in pipeline stages and line up signals with `>>N`
3. How hazards appear once logic is pipelined, and how bypass and squashing solve them
4. How to read Makerchip logs and waveforms to debug a CPU
5. Core RV32I: instruction formats, immediates, ALU, branches, jumps, loads and stores

**Tools:** Makerchip IDE, TL-Verilog, M4 macros from the workshop library, Verilator (used by Makerchip for simulation)
