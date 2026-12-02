# Exercise L10 — MIPS Instruction Formats and Encoding

> Computer Architecture — Final Exam Practice  
> Source: [Lecture 10: MIPS Part III — Instruction Formats and Encoding](../Lecture%2010%20-%20MIPS%20Part%20III%20-%20Instruction%20Formats%20and%20Encoding.md), based on Lec10_MIPS_3.pdf (40 slides).

| Difficulty | Assembly → Machine code | Machine code → Assembly | Total |
|---|---:|---:|---:|
| Easy | 4 | 1 | 5 |
| Medium | 8 | 2 | 10 |
| Hard | 8 | 2 | 10 |
| **Total** | **20 (80%)** | **5 (20%)** | **25** |

## Instructions

- All questions are written-response encoding or decoding exercises, not theory or multiple-choice questions. These are original practice questions based on Lecture 10.
- Use the R/I/J field layouts and the opcode/funct table in Lecture 10 (including the appendix). Register numbers are used throughout, just as in the slides.
- Every instruction is 32 bits. Show fixed-width binary fields with leading zeros, then eight hexadecimal digits. For signed negative immediates, use 16-bit two's complement.
- PC and targets are byte addresses. Branch offset = (target − (PC+4))/4. Jump field = target address bits 27–2; upper address bits come from PC+4. These use the precise rules from Lecture 10; the PC+4 region detail follows the appendix. Assume no branch delay slots.
- For readability, branch/jump operands written as hexadecimal byte addresses represent the target labels' absolute addresses, not the encoded immediate. In decoding, equivalent labels may be used if their addresses are given.
- Click **Show answer** below an exercise only after trying it. Each answer is hidden by default.

## Easy — 5 exercises

### E01 — R-format addition (Encoding)

Encode the following MIPS instruction. Give its format, decimal fields, 32-bit binary and 8-digit hexadecimal word.

```asm
add $12, $8, $11
```

<details>
<summary>Show answer — E01</summary>

**add $12, $8, $11** — R-format

Field order: `opcode | rs | rt | rd | shamt | funct`

Decimal fields: `0 | 8 | 11 | 12 | 0 | 32`

Binary: `000000 01000 01011 01100 00000 100000`

Hex: `0x010B6020`

</details>

---

### E02 — R-format subtraction (Encoding)

Encode the following MIPS instruction. Give its format, decimal fields, 32-bit binary and 8-digit hexadecimal word.

```asm
sub $16, $17, $18
```

<details>
<summary>Show answer — E02</summary>

**sub $16, $17, $18** — R-format

Field order: `opcode | rs | rt | rd | shamt | funct`

Decimal fields: `0 | 17 | 18 | 16 | 0 | 34`

Binary: `000000 10001 10010 10000 00000 100010`

Hex: `0x02328022`

</details>

---

### E03 — I-format positive immediate (Encoding)

Encode the following MIPS instruction. Give its format, decimal fields, 32-bit binary and 8-digit hexadecimal word.

```asm
addi $9, $10, 27
```

<details>
<summary>Show answer — E03</summary>

**addi $9, $10, 27** — I-format

Field order: `opcode | rs | rt | immediate`

Decimal fields: `8 | 10 | 9 | 27`

Binary: `001000 01010 01001 0000000000011011`

Hex: `0x2149001B`

</details>

---

### E04 — I-format load word (Encoding)

Encode the following MIPS instruction. Give its format, decimal fields, 32-bit binary and 8-digit hexadecimal word.

```asm
lw $11, 20($16)
```

<details>
<summary>Show answer — E04</summary>

**lw $11, 20($16)** — I-format

Field order: `opcode | rs | rt | immediate`

Decimal fields: `35 | 16 | 11 | 20`

Binary: `100011 10000 01011 0000000000010100`

Hex: `0x8E0B0014`

</details>

---

### E05 — R-format decoding (Decoding)

Decode the following hexadecimal machine instruction into MIPS assembly. Give the format and decimal field values.

```text
0x01285024
```

<details>
<summary>Show answer — E05</summary>

**and $10, $9, $8** — R-format

Field order: `opcode | rs | rt | rd | shamt | funct`

Decimal fields: `0 | 9 | 8 | 10 | 0 | 36`

Binary: `000000 01001 01000 01010 00000 100100`

Hex: `0x01285024`

</details>

## Medium — 10 exercises

### M01 — Fixed shift field (Encoding)

Encode the following MIPS instruction. Give its format, decimal fields, 32-bit binary and 8-digit hexadecimal word.

```asm
sll $13, $10, 7
```

<details>
<summary>Show answer — M01</summary>

**sll $13, $10, 7** — R-format

Field order: `opcode | rs | rt | rd | shamt | funct`

Decimal fields: `0 | 0 | 10 | 13 | 7 | 0`

Binary: `000000 00000 01010 01101 00111 000000`

Hex: `0x000A69C0`

</details>

---

### M02 — Signed negative immediate (Encoding)

Encode the following MIPS instruction. Give its format, decimal fields, 32-bit binary and 8-digit hexadecimal word.

```asm
addi $19, $20, -123
```

<details>
<summary>Show answer — M02</summary>

**addi $19, $20, -123** — I-format

16-bit two's complement: 65536 + (-123) = 65413 = 0xFF85.

Field order: `opcode | rs | rt | immediate`

Decimal fields: `8 | 20 | 19 | -123`

Binary: `001000 10100 10011 1111111110000101`

Hex: `0x2293FF85`

</details>

---

### M03 — Negative memory displacement (Encoding)

Encode the following MIPS instruction. Give its format, decimal fields, 32-bit binary and 8-digit hexadecimal word.

```asm
sw $12, -16($17)
```

<details>
<summary>Show answer — M03</summary>

**sw $12, -16($17)** — I-format

16-bit two's complement: 65536 + (-16) = 65520 = 0xFFF0.

Field order: `opcode | rs | rt | immediate`

Decimal fields: `43 | 17 | 12 | -16`

Binary: `101011 10001 01100 1111111111110000`

Hex: `0xAE2CFFF0`

</details>

---

### M04 — Logical immediate pattern (Encoding)

Encode the following MIPS instruction. Give its format, decimal fields, 32-bit binary and 8-digit hexadecimal word.

```asm
ori $8, $9, 0xBEEF
```

<details>
<summary>Show answer — M04</summary>

**ori $8, $9, 0xBEEF** — I-format

Field order: `opcode | rs | rt | immediate`

Decimal fields: `13 | 9 | 8 | 48879`

Binary: `001101 01001 01000 1011111011101111`

Hex: `0x3528BEEF`

</details>

---

### M05 — Signed less-than comparison (Encoding)

Encode the following MIPS instruction. Give its format, decimal fields, 32-bit binary and 8-digit hexadecimal word.

```asm
slti $14, $15, -45
```

<details>
<summary>Show answer — M05</summary>

**slti $14, $15, -45** — I-format

16-bit two's complement: 65536 + (-45) = 65491 = 0xFFD3.

Field order: `opcode | rs | rt | immediate`

Decimal fields: `10 | 15 | 14 | -45`

Binary: `001010 01111 01110 1111111111010011`

Hex: `0x29EEFFD3`

</details>

---

### M06 — Forward PC-relative branch (Encoding)

Encode the following MIPS instruction. Give its format, decimal fields, 32-bit binary and 8-digit hexadecimal word. The instruction address is `0x00400020`. The last operand is the target byte address, not the encoded field.

```asm
beq $8, $9, 0x00400048
```

<details>
<summary>Show answer — M06</summary>

**beq $8, $9, 0x00400048** — I-format

Branch immediate = (0x00400048 − (0x00400020 + 4)) / 4 = 9.

Field order: `opcode | rs | rt | immediate`

Decimal fields: `4 | 8 | 9 | 9`

Binary: `000100 01000 01001 0000000000001001`

Hex: `0x11090009`

</details>

---

### M07 — Backward PC-relative branch (Encoding)

Encode the following MIPS instruction. Give its format, decimal fields, 32-bit binary and 8-digit hexadecimal word. The instruction address is `0x00400110`. The last operand is the target byte address, not the encoded field.

```asm
bne $16, $0, 0x004000F0
```

<details>
<summary>Show answer — M07</summary>

**bne $16, $0, 0x004000F0** — I-format

Branch immediate = (0x004000F0 − (0x00400110 + 4)) / 4 = -9.

16-bit two's complement: 65536 + (-9) = 65527 = 0xFFF7.

Field order: `opcode | rs | rt | immediate`

Decimal fields: `5 | 16 | 0 | -9`

Binary: `000101 10000 00000 1111111111110111`

Hex: `0x1600FFF7`

</details>

---

### M08 — J-format target field (Encoding)

Encode the following MIPS instruction. Give its format, decimal fields, 32-bit binary and 8-digit hexadecimal word. The instruction address is `0x00401000`. The last operand is the target byte address, not the encoded field.

```asm
j 0x00402134
```

<details>
<summary>Show answer — M08</summary>

**j 0x00402134** — J-format

Target field = (0x00402134 >> 2) & 0x03FFFFFF = 0x0010084D (1050701); upper 4 bits of PC+4 = 0.

Field order: `opcode | target`

Decimal fields: `2 | 1050701`

Binary: `000010 00000100000000100001001101`

Hex: `0x0810084D`

</details>

---

### M09 — Decode a signed immediate (Decoding)

Decode the following 32-bit binary machine instruction into MIPS assembly. Give the format and decimal field values.

```text
00100001011010101111111100000110
```

<details>
<summary>Show answer — M09</summary>

**addi $10, $11, -250** — I-format

16-bit two's complement: 65536 + (-250) = 65286 = 0xFF06.

Field order: `opcode | rs | rt | immediate`

Decimal fields: `8 | 11 | 10 | -250`

Binary: `001000 01011 01010 1111111100000110`

Hex: `0x216AFF06`

</details>

---

### M10 — Decode a fixed shift (Decoding)

Decode the following hexadecimal machine instruction into MIPS assembly. Give the format and decimal field values.

```text
0x00128B42
```

<details>
<summary>Show answer — M10</summary>

**srl $17, $18, 13** — R-format

Field order: `opcode | rs | rt | rd | shamt | funct`

Decimal fields: `0 | 0 | 18 | 17 | 13 | 2`

Binary: `000000 00000 10010 10001 01101 000010`

Hex: `0x00128B42`

</details>

## Hard — 10 exercises

### H01 — Mixed R/I-format expression (Encoding)

Encode every instruction into machine code. Compute all branch/jump fields from the given byte addresses. Give the format, decimal fields, 32-bit binary and hexadecimal word for each instruction. The left column is the instruction byte address.

```text
0x00400000    add $8, $16, $17
0x00400004    addi $8, $8, -300
0x00400008    sub $9, $8, $18
0x0040000C    sw $9, 24($19)
```

<details>
<summary>Show answer — H01</summary>

**Instruction 1 at 0x00400000**

**add $8, $16, $17** — R-format

Field order: `opcode | rs | rt | rd | shamt | funct`

Decimal fields: `0 | 16 | 17 | 8 | 0 | 32`

Binary: `000000 10000 10001 01000 00000 100000`

Hex: `0x02114020`

---

**Instruction 2 at 0x00400004**

**addi $8, $8, -300** — I-format

16-bit two's complement: 65536 + (-300) = 65236 = 0xFED4.

Field order: `opcode | rs | rt | immediate`

Decimal fields: `8 | 8 | 8 | -300`

Binary: `001000 01000 01000 1111111011010100`

Hex: `0x2108FED4`

---

**Instruction 3 at 0x00400008**

**sub $9, $8, $18** — R-format

Field order: `opcode | rs | rt | rd | shamt | funct`

Decimal fields: `0 | 8 | 18 | 9 | 0 | 34`

Binary: `000000 01000 10010 01001 00000 100010`

Hex: `0x01124822`

---

**Instruction 4 at 0x0040000C**

**sw $9, 24($19)** — I-format

Field order: `opcode | rs | rt | immediate`

Decimal fields: `43 | 19 | 9 | 24`

Binary: `101011 10011 01001 0000000000011000`

Hex: `0xAE690018`

</details>

---

### H02 — Load and construct a 32-bit constant (Encoding)

Encode every instruction into machine code. Compute all branch/jump fields from the given byte addresses. Give the format, decimal fields, 32-bit binary and hexadecimal word for each instruction. The left column is the instruction byte address.

```text
0x00400040    lui $8, 0xFACE
0x00400044    ori $8, $8, 0x90AB
0x00400048    lw $9, -12($16)
0x0040004C    xor $10, $8, $9
```

<details>
<summary>Show answer — H02</summary>

**Instruction 1 at 0x00400040**

**lui $8, 0xFACE** — I-format

Field order: `opcode | rs | rt | immediate`

Decimal fields: `15 | 0 | 8 | 64206`

Binary: `001111 00000 01000 1111101011001110`

Hex: `0x3C08FACE`

---

**Instruction 2 at 0x00400044**

**ori $8, $8, 0x90AB** — I-format

Field order: `opcode | rs | rt | immediate`

Decimal fields: `13 | 8 | 8 | 37035`

Binary: `001101 01000 01000 1001000010101011`

Hex: `0x350890AB`

---

**Instruction 3 at 0x00400048**

**lw $9, -12($16)** — I-format

16-bit two's complement: 65536 + (-12) = 65524 = 0xFFF4.

Field order: `opcode | rs | rt | immediate`

Decimal fields: `35 | 16 | 9 | -12`

Binary: `100011 10000 01001 1111111111110100`

Hex: `0x8E09FFF4`

---

**Instruction 4 at 0x0040004C**

**xor $10, $8, $9** — R-format

Field order: `opcode | rs | rt | rd | shamt | funct`

Decimal fields: `0 | 8 | 9 | 10 | 0 | 38`

Binary: `000000 01000 01001 01010 00000 100110`

Hex: `0x01095026`

</details>

---

### H03 — Encode a loop with two branch directions (Encoding)

Encode every instruction into machine code. Compute all branch/jump fields from the given byte addresses. Give the format, decimal fields, 32-bit binary and hexadecimal word for each instruction. The left column is the instruction byte address.

```text
0x00400100    beq $9, $0, 0x00400110
0x00400104    add $8, $8, $10
0x00400108    addi $9, $9, -1
0x0040010C    beq $0, $0, 0x00400100
```

<details>
<summary>Show answer — H03</summary>

**Instruction 1 at 0x00400100**

**beq $9, $0, 0x00400110** — I-format

Branch immediate = (0x00400110 − (0x00400100 + 4)) / 4 = 3.

Field order: `opcode | rs | rt | immediate`

Decimal fields: `4 | 9 | 0 | 3`

Binary: `000100 01001 00000 0000000000000011`

Hex: `0x11200003`

---

**Instruction 2 at 0x00400104**

**add $8, $8, $10** — R-format

Field order: `opcode | rs | rt | rd | shamt | funct`

Decimal fields: `0 | 8 | 10 | 8 | 0 | 32`

Binary: `000000 01000 01010 01000 00000 100000`

Hex: `0x010A4020`

---

**Instruction 3 at 0x00400108**

**addi $9, $9, -1** — I-format

16-bit two's complement: 65536 + (-1) = 65535 = 0xFFFF.

Field order: `opcode | rs | rt | immediate`

Decimal fields: `8 | 9 | 9 | -1`

Binary: `001000 01001 01001 1111111111111111`

Hex: `0x2129FFFF`

---

**Instruction 4 at 0x0040010C**

**beq $0, $0, 0x00400100** — I-format

Branch immediate = (0x00400100 − (0x0040010C + 4)) / 4 = -4.

16-bit two's complement: 65536 + (-4) = 65532 = 0xFFFC.

Field order: `opcode | rs | rt | immediate`

Decimal fields: `4 | 0 | 0 | -4`

Binary: `000100 00000 00000 1111111111111100`

Hex: `0x1000FFFC`

</details>

---

### H04 — Encode an if-else block with a jump (Encoding)

Encode every instruction into machine code. Compute all branch/jump fields from the given byte addresses. Give the format, decimal fields, 32-bit binary and hexadecimal word for each instruction. The left column is the instruction byte address.

```text
0x00400200    bne $16, $17, 0x0040020C
0x00400204    add $18, $19, $20
0x00400208    j 0x00400210
0x0040020C    sub $18, $19, $20
```

<details>
<summary>Show answer — H04</summary>

**Instruction 1 at 0x00400200**

**bne $16, $17, 0x0040020C** — I-format

Branch immediate = (0x0040020C − (0x00400200 + 4)) / 4 = 2.

Field order: `opcode | rs | rt | immediate`

Decimal fields: `5 | 16 | 17 | 2`

Binary: `000101 10000 10001 0000000000000010`

Hex: `0x16110002`

---

**Instruction 2 at 0x00400204**

**add $18, $19, $20** — R-format

Field order: `opcode | rs | rt | rd | shamt | funct`

Decimal fields: `0 | 19 | 20 | 18 | 0 | 32`

Binary: `000000 10011 10100 10010 00000 100000`

Hex: `0x02749020`

---

**Instruction 3 at 0x00400208**

**j 0x00400210** — J-format

Target field = (0x00400210 >> 2) & 0x03FFFFFF = 0x00100084 (1048708); upper 4 bits of PC+4 = 0.

Field order: `opcode | target`

Decimal fields: `2 | 1048708`

Binary: `000010 00000100000000000010000100`

Hex: `0x08100084`

---

**Instruction 4 at 0x0040020C**

**sub $18, $19, $20** — R-format

Field order: `opcode | rs | rt | rd | shamt | funct`

Decimal fields: `0 | 19 | 20 | 18 | 0 | 34`

Binary: `000000 10011 10100 10010 00000 100010`

Hex: `0x02749022`

</details>

---

### H05 — Compare, branch, and shift (Encoding)

Encode every instruction into machine code. Compute all branch/jump fields from the given byte addresses. Give the format, decimal fields, 32-bit binary and hexadecimal word for each instruction. The left column is the instruction byte address.

```text
0x00400300    slt $8, $16, $17
0x00400304    beq $8, $0, 0x00400314
0x00400308    sll $9, $18, 5
0x0040030C    andi $9, $9, 0xFFF0
0x00400310    sw $9, 8($19)
```

<details>
<summary>Show answer — H05</summary>

**Instruction 1 at 0x00400300**

**slt $8, $16, $17** — R-format

Field order: `opcode | rs | rt | rd | shamt | funct`

Decimal fields: `0 | 16 | 17 | 8 | 0 | 42`

Binary: `000000 10000 10001 01000 00000 101010`

Hex: `0x0211402A`

---

**Instruction 2 at 0x00400304**

**beq $8, $0, 0x00400314** — I-format

Branch immediate = (0x00400314 − (0x00400304 + 4)) / 4 = 3.

Field order: `opcode | rs | rt | immediate`

Decimal fields: `4 | 8 | 0 | 3`

Binary: `000100 01000 00000 0000000000000011`

Hex: `0x11000003`

---

**Instruction 3 at 0x00400308**

**sll $9, $18, 5** — R-format

Field order: `opcode | rs | rt | rd | shamt | funct`

Decimal fields: `0 | 0 | 18 | 9 | 5 | 0`

Binary: `000000 00000 10010 01001 00101 000000`

Hex: `0x00124940`

---

**Instruction 4 at 0x0040030C**

**andi $9, $9, 0xFFF0** — I-format

Field order: `opcode | rs | rt | immediate`

Decimal fields: `12 | 9 | 9 | 65520`

Binary: `001100 01001 01001 1111111111110000`

Hex: `0x3129FFF0`

---

**Instruction 5 at 0x00400310**

**sw $9, 8($19)** — I-format

Field order: `opcode | rs | rt | immediate`

Decimal fields: `43 | 19 | 9 | 8`

Binary: `101011 10011 01001 0000000000001000`

Hex: `0xAE690008`

</details>

---

### H06 — Branch near the signed displacement limits (Encoding)

Encode every instruction into machine code. Compute all branch/jump fields from the given byte addresses. Give the format, decimal fields, 32-bit binary and hexadecimal word for each instruction. The left column is the instruction byte address.

```text
0x10020000    beq $8, $0, 0x10040000
0x10020004    bne $9, $0, 0x10000008
```

<details>
<summary>Show answer — H06</summary>

**Instruction 1 at 0x10020000**

**beq $8, $0, 0x10040000** — I-format

Branch immediate = (0x10040000 − (0x10020000 + 4)) / 4 = 32767.

Field order: `opcode | rs | rt | immediate`

Decimal fields: `4 | 8 | 0 | 32767`

Binary: `000100 01000 00000 0111111111111111`

Hex: `0x11007FFF`

---

**Instruction 2 at 0x10020004**

**bne $9, $0, 0x10000008** — I-format

Branch immediate = (0x10000008 − (0x10020004 + 4)) / 4 = -32768.

16-bit two's complement: 65536 + (-32768) = 32768 = 0x8000.

Field order: `opcode | rs | rt | immediate`

Decimal fields: `5 | 9 | 0 | -32768`

Binary: `000101 01001 00000 1000000000000000`

Hex: `0x15208000`

</details>

---

### H07 — Jump at a 256 MiB boundary (Encoding)

Encode the following MIPS instruction. Give its format, decimal fields, 32-bit binary and 8-digit hexadecimal word. The instruction address is `0x0FFFFFFC`. The last operand is the target byte address, not the encoded field.

```asm
j 0x10000120
```

<details>
<summary>Show answer — H07</summary>

**j 0x10000120** — J-format

Target field = (0x10000120 >> 2) & 0x03FFFFFF = 0x00000048 (72); upper 4 bits of PC+4 = 1.

Field order: `opcode | target`

Decimal fields: `2 | 72`

Binary: `000010 00000000000000000001001000`

Hex: `0x08000048`

</details>

---

### H08 — Encode a far conditional branch (Encoding)

The instruction `beq $16, $17, L1` is at byte address `0x00400000`. L1 is at `0x00480000`.

Replace this out-of-range branch with the equivalent two-instruction sequence from slide 40: an inverted conditional branch followed by `j`. The skip label is immediately after the jump. Encode both instructions, showing decimal fields, binary and hex. Use the lecture's simplified model without delay slots.

<details>
<summary>Show answer — H08</summary>

Original displacement = (0x00480000 − 0x00400004)/4 = 131071 words, which exceeds +32767. The target is in the same PC+4 region, so a direct jump can reach it.

```asm
# 0x00400000
bne $16, $17, Skip
# 0x00400004
j L1
Skip: # 0x00400008
```

**bne $16, $17, 0x00400008** — I-format

Branch immediate = (0x00400008 − (0x00400000 + 4)) / 4 = 1.

Field order: `opcode | rs | rt | immediate`

Decimal fields: `5 | 16 | 17 | 1`

Binary: `000101 10000 10001 0000000000000001`

Hex: `0x16110001`

---

**j 0x00480000** — J-format

Target field = (0x00480000 >> 2) & 0x03FFFFFF = 0x00120000 (1179648); upper 4 bits of PC+4 = 0.

Field order: `opcode | target`

Decimal fields: `2 | 1179648`

Binary: `000010 00000100100000000000000000`

Hex: `0x08120000`

</details>

---

### H09 — Decode a mixed-format loop (Decoding)

Decode every machine word into MIPS assembly. Recover absolute branch/jump target byte addresses. Give the format, decimal fields, 32-bit binary and hexadecimal word for each instruction. The left column is the instruction byte address.

```text
0x00401000    0x8E080000
0x00401004    0x11000003
0x00401008    0x02288820
0x0040100C    0x22100004
0x00401010    0x08100400
```

<details>
<summary>Show answer — H09</summary>

**Instruction 1 at 0x00401000**

**lw $8, 0($16)** — I-format

Field order: `opcode | rs | rt | immediate`

Decimal fields: `35 | 16 | 8 | 0`

Binary: `100011 10000 01000 0000000000000000`

Hex: `0x8E080000`

---

**Instruction 2 at 0x00401004**

**beq $8, $0, 0x00401014** — I-format

Signed offset = 3; target address = (0x00401004 + 4) + 4 × (3) = 0x00401014.

Field order: `opcode | rs | rt | immediate`

Decimal fields: `4 | 8 | 0 | 3`

Binary: `000100 01000 00000 0000000000000011`

Hex: `0x11000003`

---

**Instruction 3 at 0x00401008**

**add $17, $17, $8** — R-format

Field order: `opcode | rs | rt | rd | shamt | funct`

Decimal fields: `0 | 17 | 8 | 17 | 0 | 32`

Binary: `000000 10001 01000 10001 00000 100000`

Hex: `0x02288820`

---

**Instruction 4 at 0x0040100C**

**addi $16, $16, 4** — I-format

Field order: `opcode | rs | rt | immediate`

Decimal fields: `8 | 16 | 16 | 4`

Binary: `001000 10000 10000 0000000000000100`

Hex: `0x22100004`

---

**Instruction 5 at 0x00401010**

**j 0x00401000** — J-format

Target address = ((PC+4) & 0xF0000000) OR (0x00100400 << 2) = 0x00401000.

Field order: `opcode | target`

Decimal fields: `2 | 1049600`

Binary: `000010 00000100000000010000000000`

Hex: `0x08100400`

</details>

---

### H10 — Decode backward branch and nonzero jump region (Decoding)

Decode every machine word into MIPS assembly. Recover absolute branch/jump target byte addresses. Give the format, decimal fields, 32-bit binary and hexadecimal word for each instruction. The left column is the instruction byte address.

```text
0x81234000    0x214AFFFC
0x81234004    0x1540FFFE
0x81234008    0x000C5A42
0x8123400C    0x0AAF37BC
```

<details>
<summary>Show answer — H10</summary>

**Instruction 1 at 0x81234000**

**addi $10, $10, -4** — I-format

16-bit two's complement: 65536 + (-4) = 65532 = 0xFFFC.

Field order: `opcode | rs | rt | immediate`

Decimal fields: `8 | 10 | 10 | -4`

Binary: `001000 01010 01010 1111111111111100`

Hex: `0x214AFFFC`

---

**Instruction 2 at 0x81234004**

**bne $10, $0, 0x81234000** — I-format

Signed offset = -2; target address = (0x81234004 + 4) + 4 × (-2) = 0x81234000.

16-bit two's complement: 65536 + (-2) = 65534 = 0xFFFE.

Field order: `opcode | rs | rt | immediate`

Decimal fields: `5 | 10 | 0 | -2`

Binary: `000101 01010 00000 1111111111111110`

Hex: `0x1540FFFE`

---

**Instruction 3 at 0x81234008**

**srl $11, $12, 9** — R-format

Field order: `opcode | rs | rt | rd | shamt | funct`

Decimal fields: `0 | 0 | 12 | 11 | 9 | 2`

Binary: `000000 00000 01100 01011 01001 000010`

Hex: `0x000C5A42`

---

**Instruction 4 at 0x8123400C**

**j 0x8ABCDEF0** — J-format

Target address = ((PC+4) & 0xF0000000) OR (0x02AF37BC << 2) = 0x8ABCDEF0.

Field order: `opcode | target`

Decimal fields: `2 | 45037500`

Binary: `000010 10101011110011011110111100`

Hex: `0x0AAF37BC`

</details>
