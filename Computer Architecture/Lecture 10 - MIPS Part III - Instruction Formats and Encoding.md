# Lecture 10: MIPS Part III — Instruction Formats and Encoding

> Computer Architecture — Final Exam Review  
> Source: Lec10_MIPS_3.pdf (40 slides)

## 1. Overview and Encoding Basics (Slides 2–5)

Assembly instructions are translated into binary machine instructions. The goal is to understand instruction fields and prepare for processor datapath/control design.

- Each instruction in the lecture's classic 32-bit MIPS model has exactly 32 bits (4 bytes).
- Encoding is regular to simplify processor hardware.
- Instructions are grouped by operand types, with three main formats.

![R, I and J instruction layouts](assets/lecture-10/formats.svg)

| Format | Typical assembly syntax | Examples |
|---|---|---|
| R (Register) | op rd, rs, rt | add, sub, and, or, nor, slt; fixed shifts sll/srl are special cases |
| I (Immediate) | op rt, rs, immediate | addi, andi, ori, slti, lw, sw, beq, bne |
| J (Jump) | op target | j; appendix also lists jal |

**Source clarification:** slide 5/16 mentions subi; it is not a native instruction in this MIPS encoding table. Use addi with a negative immediate when it fits. Fixed shifts use R-format even though a shift amount is a constant.

## 2. Register Numbers (Slide 6)

Each general-purpose register needs 5 bits because 2⁵ = 32.

| Register name | Decimal number | Purpose |
|---|---:|---|
| $zero | 0 | Constant zero |
| $at | 1 | Assembler temporary |
| $v0–$v1 | 2–3 | Function results |
| $a0–$a3 | 4–7 | Arguments |
| $t0–$t7 | 8–15 | Temporaries |
| $s0–$s7 | 16–23 | Saved registers |
| $t8–$t9 | 24–25 | More temporaries |
| $k0–$k1 | 26–27 | OS/kernel reserved |
| $gp | 28 | Global pointer |
| $sp | 29 | Stack pointer |
| $fp | 30 | Frame pointer |
| $ra | 31 | Return address |

Examples: $t0 = $8 = 01000₂; $s0 = $16 = 10000₂; $ra = $31 = 11111₂.

## 3. R-Format (Slides 7–12)

**Field order:** opcode (6) | rs (5) | rt (5) | rd (5) | shamt (5) | funct (6) = 32 bits.

| Field | Bits | Meaning |
|---|---|---|
| opcode | 31–26 | 0 for the R-format instructions studied here |
| rs | 25–21 | First source register |
| rt | 20–16 | Second source register |
| rd | 15–11 | Destination register |
| shamt | 10–6 | Fixed shift amount (0–31); zero for the non-shift arithmetic/logical instructions |
| funct | 5–0 | Selects operation together with opcode |

5-bit unsigned fields: 0–31. 6-bit unsigned fields: 0–63.

### 3.1 Worked example: add (Slides 9–10)

`add $8, $9, $10`

![R-format add encoding](assets/lecture-10/r-example.svg)

| Representation | Result |
|---|---|
| Decimal fields | 0 · 9 · 10 · 8 · 0 · 32 |
| Binary fields | `000000 01001 01010 01000 00000 100000` |
| Hex | `0x012A4020` |

Remember: assembly order is destination, source 1, source 2; machine field order is rs, rt, rd.

### 3.2 Worked example: fixed shift (Slide 11)

`sll $8, $9, 4`

![R-format shift encoding](assets/lecture-10/shift-example.svg)

| Representation | Result |
|---|---|
| Decimal fields | 0 · 0 · 9 · 8 · 4 · 0 |
| Binary fields | `000000 00000 01001 01000 00100 000000` |
| Hex | `0x00094100` |

For sll/srl: rs=0, rt=source, rd=destination, shamt=shift amount.

### 3.3 Try It Yourself #1 (Slide 12)

Encode `add $10, $7, $5`.

<details>
<summary>Show answer</summary>

| Representation | Result |
|---|---|
| Decimal fields | 0 · 7 · 5 · 10 · 0 · 32 |
| Binary fields | `000000 00111 00101 01010 00000 100000` |
| Hex | `0x00E55020` |

</details>

## 4. I-Format (Slides 13–19)

A 5-bit shamt field is too small for general constants and memory offsets. I-format keeps opcode, rs and rt at the same positions as R-format, using the last 16 bits for an immediate.

| Field | Bits | Meaning |
|---|---|---|
| opcode | 31–26 | Operation (for common instructions studied here) |
| rs | 25–21 | Source register / base register / first comparison operand |
| rt | 20–16 | Destination, store source or second comparison operand |
| immediate | 15–0 | 16-bit constant, byte offset or branch word offset |

6 + 5 + 5 + 16 = 32 bits; 2¹⁶ = 65536 different patterns.

**Signed immediate:** −32768 to 32767. Negative number x is encoded as 65536 + x in 16-bit two's complement.

**Clarification of slide 16:** addi, slti, memory displacements and branch offsets use signed immediates. andi/ori/xori use zero-extended 16-bit patterns; lui places the pattern in the upper 16 bits and clears the lower half.

| Instruction | rs | rt | Immediate |
|---|---|---|---|
| addi rt, rs, C | source | destination | signed constant |
| lw rt, C(rs) | base | destination | signed byte offset |
| sw rt, C(rs) | base | source data | signed byte offset |
| beq/bne rs, rt, L | first compare | second compare | signed word offset |
| lui rt, C | 0 | destination | upper 16-bit pattern |

### 4.1 Worked example: negative immediate (Slides 17–18)

`addi $21, $22, -50`

![Negative immediate encoding](assets/lecture-10/i-example.svg)

| Representation | Result |
|---|---|
| Decimal fields | 8 · 22 · 21 · -50 |
| Binary fields | `001000 10110 10101 1111111111001110` |
| Hex | `0x22D5FFCE` |

−50 is 0xFFCE in 16 bits (65536−50=65486).

### 4.2 Try It Yourself #2 (Slide 19)

Encode `lw $9, 12($8)`. Opcode=35.

<details>
<summary>Show answer</summary>

| Representation | Result |
|---|---|
| Decimal fields | 35 · 8 · 9 · 12 |
| Binary fields | `100011 01000 01001 0000000000001100` |
| Hex | `0x8D09000C` |

</details>

## 5. Instruction Address and PC (Slide 20)

Instructions are stored in memory and have word-aligned byte addresses. Adjacent instructions differ by 4 bytes. The Program Counter (PC) holds the current instruction address in the lecture's notation.

## 6. Branches: PC-Relative Addressing (Slides 21–29)

beq and bne are I-format. rs and rt contain the registers to compare. A 16-bit immediate cannot hold a full 32-bit address, so it stores a relative displacement.

The lecture motivates this by noting that loops and if/else branches usually have nearby targets; unconditional jumps can cover a larger region. Slides 23–24 first discuss byte displacements and then improve the range using word alignment. Slide 25 gives the final rule.

**Final branch formula:**

- Not taken: next PC = PC + 4.
- Taken: next PC = (PC + 4) + sign-extended immediate × 4.
- Encoding a target: immediate = (target address − (PC + 4)) / 4.

The signed 16-bit offset is −32768 to +32767 words. Exact byte displacement range relative to PC+4 is −131072 to +131068 bytes. Both instruction and target must be word-aligned.

### 6.1 Worked example (Slides 26–28)

```asm
Loop: beq  $9, $0, End   # relative address 0
      add  $8, $8, $10   # relative address 4
      addi $9, $9, -1    # relative address 8
      j    Loop          # relative address 12
End:                     # relative address 16
```

Forward offset = (16−(0+4))/4 = 3.

| Representation | Result |
|---|---|
| Decimal fields | 4 · 9 · 0 · 3 |
| Binary fields | `000100 01001 00000 0000000000000011` |
| Hex | `0x11200003` |

### 6.2 Try It Yourself #3 (Slide 29)

Replace the last jump with `beq $0, $0, Loop` at relative address 12. What is its immediate?

![Forward and backward branches](assets/lecture-10/branch-offset.svg)

<details>
<summary>Show answer</summary>

immediate = (0−(12+4))/4 = −4. In 16-bit two's complement: 0xFFFC.

| Representation | Result |
|---|---|
| Decimal fields | 4 · 0 · 0 · -4 |
| Binary fields | `000100 00000 00000 1111111111111100` |
| Hex | `0x1000FFFC` |

</details>

## 7. J-Format: Pseudo-Direct Addressing (Slides 30–35)

A full 32-bit address cannot fit alongside a 6-bit opcode. J-format uses a 26-bit target field.

| Field | Bits | Width |
|---|---|---:|
| opcode | 31–26 | 6 |
| target | 25–0 | 26 |

Instructions are word-aligned; target address bits 1–0 are always 00 and are not stored. The target field contains address bits 27–2. The remaining upper 4 bits come from the PC region.

**Precise rule (appendix slide 39):** new PC = {(PC+4)[31:28], target[25:0], 00}. Braces mean concatenation.

- target field = (target byte address >> 2) & 0x03FFFFFF.
- new PC = ((PC+4) & 0xF0000000) OR (target field << 2).
- A direct jump can reach addresses in the same 256 MiB (2²⁸ bytes) region as PC+4.
- For a destination outside that region, the lecture suggests jr (jump register), with a full target address in a register.

**Source clarification:** slides 33–34 shorten the rule to PC[31:28], but slide 39 explicitly defines it as the address of the instruction following the jump. Use PC+4 for the exact encoding rule, especially at region boundaries. The slide's “256 MB” refers to 2²⁸ bytes, not bits.

Slide 34 example: upper bits 1010, target field all 1s, low bits 00 → 0xAFFFFFFC.

### 7.1 Worked example (Slide 35)

```asm
Loop: beq  $9, $0, End  # address 8
      add  $8, $8, $10  # address 12
      addi $9, $9, -1   # address 16
      j    Loop         # address 20
End:                    # address 24
```

Target byte address = 8; encoded target field = 8/4 = 2.

| Representation | Result |
|---|---|
| Decimal fields | 2 · 2 |
| Binary fields | `000010 00000000000000000000000010` |
| Hex | `0x08000002` |

![Reconstruct jump target](assets/lecture-10/jump-address.svg)

New PC = 0x00000008, since the upper 4 bits of PC+4=24 are 0000.

## 8. Instruction Encoding Reference (Slides 36–39)

The following tables collect the encodings from the main slides and the appendix reference sheet. Codes are decimal with binary equivalents; the opcode/function maps on slide 39 use the first and last three bits as row/column indices.

### 8.1 Common R-format function codes (opcode 0)

| Instruction | funct (decimal) | funct (binary) |
|---|---:|---|
| sll | 0 | `000000` |
| srl | 2 | `000010` |
| sra | 3 | `000011` |
| jr | 8 | `001000` |
| add | 32 | `100000` |
| addu | 33 | `100001` |
| sub | 34 | `100010` |
| subu | 35 | `100011` |
| and | 36 | `100100` |
| or | 37 | `100101` |
| xor | 38 | `100110` |
| nor | 39 | `100111` |
| slt | 42 | `101010` |
| sltu | 43 | `101011` |

Other R-type entries on appendix slide 39 (reference only): sllv=4, srlv=6, srav=7, jalr=9, syscall=12, break=13, mfhi=16, mthi=17, mflo=18, mtlo=19, mult=24, multu=25, div=26, divu=27. Unused register/shift fields are zero for the listed basic encodings.

### 8.2 I/J opcode reference

| Instruction | Format | Opcode decimal | Opcode binary |
|---|---|---:|---|
| j | J | 2 | `000010` |
| jal | J | 3 | `000011` |
| beq | I | 4 | `000100` |
| bne | I | 5 | `000101` |
| blez | I | 6 | `000110` |
| bgtz | I | 7 | `000111` |
| addi | I | 8 | `001000` |
| addiu | I | 9 | `001001` |
| slti | I | 10 | `001010` |
| sltiu | I | 11 | `001011` |
| andi | I | 12 | `001100` |
| ori | I | 13 | `001101` |
| xori | I | 14 | `001110` |
| lui | I | 15 | `001111` |
| lb | I | 32 | `100000` |
| lh | I | 33 | `100001` |
| lw | I | 35 | `100011` |
| lbu | I | 36 | `100100` |
| lhu | I | 37 | `100101` |
| sb | I | 40 | `101000` |
| sh | I | 41 | `101001` |
| sw | I | 43 | `101011` |
| lwc1 | I | 49 | `110001` |
| swc1 | I | 57 | `111001` |

Appendix exception: bgez and bltz share opcode 1 (000001); rt=1 for bgez, rt=0 for bltz. blez/bgtz use rt=0. Therefore the opcode alone is not always sufficient for every I-type instruction.

### 8.3 Coprocessor reference (Appendix slide 39)

The sheet also lists coprocessor instructions with opcode pattern 0100xx; floating-point coprocessor 1 uses 010001. These are reference material, not worked topics in the lecture.

Field layout: opcode (6) | format (5) | ft (5) | fs (5) | fd (5) | funct (6). The format field commonly identifies single (.s), double (.d) or fixed-point word (.w) data; mfc1/mtc1 use the field differently.

| Instruction | funct (binary) | format (binary) |
|---|---|---|
| add.s | 000000 | 10000 |
| sub.s | 000001 | 10000 |
| mul.s | 000010 | 10000 |
| div.s | 000011 | 10000 |
| mov.s | 000110 | 10000 |
| cvt.s.w | 100000 | 10100 |
| cvt.w.s | 100100 | 10000 |
| mfc1 | 000000 | 00000 |
| mtc1 | 000000 | 00100 |

### 8.4 Instruction meaning recap (Slide 37)

| Instruction | Meaning |
|---|---|
| add/sub | Register addition/subtraction |
| addi | Add signed immediate |
| lw/sw | Transfer word at base + byte offset |
| lb/sb | Transfer byte at base + byte offset |
| lui | Load immediate into upper half, clear lower half |
| beq/bne | Conditional PC-relative branch |
| slt/slti | Set destination to 1 if signed comparison true; else 0 |
| j | Pseudo-direct jump |
| jr | Jump to address in register (e.g. return) |
| jal | Jump and link (procedure call) |

The lecture summary uses a simplified no-delay-slot model and states jal saves PC+4 in $ra. Classic MIPS with branch delay slots saves PC+8 instead; this is a clarification, not an extra exercise requirement. The summary's numeric jump/branch operands denote encoded fields, not necessarily the exact source syntax accepted by an assembler.

## 9. Appendix Challenge: Far Branch (Slide 40)

Given `beq $s0, $s1, L1` where L1 is too far for a signed 16-bit branch displacement, build an equivalent sequence using a nearby conditional branch and an unconditional jump.

![Far conditional branch](assets/lecture-10/far-branch.svg)

<details>
<summary>Show answer</summary>

```asm
    bne $s0, $s1, Skip
    j L1
Skip:
```

If the registers differ, skip the jump. If equal, execute the jump. Assumes the lecture's no-delay-slot model and that L1 is reachable by j (same PC+4 region). If it is not, a register jump would be necessary.

</details>

## 10. Encoding and Decoding Method (Derived exam aid)

To encode:
1. Identify R, I or J format.
2. Look up opcode/function and register numbers.
3. Put each operand into the correct field.
4. Convert fields to fixed-width binary, using two's complement for signed negative immediates.
5. Concatenate to 32 bits, then group into eight 4-bit hexadecimal digits.

To decode: convert hex to 32 bits; read opcode; split fields by format; use funct for R-type; interpret immediates according to opcode; reconstruct assembly operand order. Branch/jump target recovery needs the instruction's byte address.

Derived decoding example: `0x8D09000C` → 100011 01000 01001 0000000000001100 → `lw $9, 12($8)`.

---

## Final Exam Quick Review

| Topic | Key rule |
|---|---|
| R-format | 6/5/5/5/5/6; opcode, rs, rt, rd, shamt, funct |
| I-format | 6/5/5/16; opcode, rs, rt, immediate |
| J-format | 6/26; opcode, target |
| Register width | 5-bit register number; 32-bit register contents |
| Fixed shift | rs=0, source in rt, shamt 0–31 |
| Signed immediate | −32768…32767 |
| Base addressing | effective address = base + signed byte offset |
| Branch addressing | target = PC+4+4×signed immediate |
| Jump addressing | concatenate upper 4 bits of PC+4, target26, 00 |
| Hex conversion | 32 bits = eight hex digits |

**Common mistakes:** using assembly operand order as field order; putting a shift source in rs instead of rt; confusing opcode and funct; using unsigned conversion for a negative addi immediate; calculating branch offset from PC instead of PC+4; forgetting division by 4 for target fields; treating a J-field as a full address; counting pseudo-instructions as single machine encodings.

> Coverage: all 40 slides, including the appendix and its instruction reference, are summarized. Open exercises are solved; technical caveats and derived exam aids are marked. SVGs are redrawn study diagrams, not copies of the slide artwork.
