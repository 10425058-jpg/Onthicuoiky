# Exercise L8,9 — C and MIPS Translation

> Computer Architecture — Final Exam Practice  
> Sources: [Lecture 8: MIPS Part I](../Lecture%208%20-%20MIPS%20Assembly%20Language%20Part%20I.md) and [Lecture 9: MIPS Part II](../Lecture%209%20-%20MIPS%20Assembly%20Language%20Part%20II.md).

| Difficulty | C → MIPS | MIPS → C | Total |
|---|---:|---:|---:|
| Easy | 12 | 3 | 15 |
| Medium | 12 | 3 | 15 |
| Hard | 16 | 4 | 20 |
| **Total** | **40 (80%)** | **10 (20%)** | **50** |

## Instructions

- Only two exercise types: translate C code into MIPS assembly, or translate MIPS assembly into equivalent C code. Write the complete translated fragment; there are no separate theory, register-trace, numerical calculation, instruction-count or multiple-choice questions.
- Use the lecture's simplified 32-bit MIPS model without branch delay slots. All array elements are 4-byte words; addresses are byte addresses. Assume valid indices, valid aligned memory addresses, initialized inputs and no arithmetic overflow.
- C variables are signed 32-bit integers unless marked unsigned; unsigned values are 32 bits. Pointer variables refer to word elements (C int pointers). Assume A and B do not overlap when copying between them.
- Follow the given register mapping. Preserve mapped input variables and array bases unless the C fragment changes them. Local variables without a mapping may use temporary registers.
- Use the real MIPS instructions taught in Lectures 8–9 (add, sub, addi, sll, srl, and/andi, or/ori, xor/xori, nor, lui, lw/sw, slt/slti, beq/bne, j). Labels are allowed. Do not use pseudo-instructions in your solution.
- Reverse translations should preserve the effects on mapped variables and memory, not temporary register values. Equivalent C expressions and structured loops are accepted.
- These are original exercises combining the methods in the lecture PDFs, not official exam questions. Hard exercises combine arrays, loops, decisions and bitwise operations; no new instruction types are required.
- Try each exercise first, then click **Show answer** immediately below that question. Click again to hide it. The answers are sample translations; other equivalent solutions are accepted.

## Easy — 15 exercises

### Type A — C to MIPS (12)

#### E01 — Addition (C → MIPS)

**Register mapping:** a=$s0, b=$s1, c=$s2.

Translate the following C code into MIPS assembly.

```c
a = b + c;
```

<details>
<summary>Show answer — E01</summary>

```asm
add $s0, $s1, $s2
```

</details>

---

#### E02 — Subtraction (C → MIPS)

**Register mapping:** a=$s0, b=$s1, c=$s2.

Translate the following C code into MIPS assembly.

```c
a = c - b;
```

<details>
<summary>Show answer — E02</summary>

```asm
sub $s0, $s2, $s1
```

</details>

---

#### E03 — Immediate addition (C → MIPS)

**Register mapping:** a=$s0, b=$s1.

Translate the following C code into MIPS assembly.

```c
a = b + 17;
```

<details>
<summary>Show answer — E03</summary>

```asm
addi $s0, $s1, 17
```

</details>

---

#### E04 — Immediate subtraction (C → MIPS)

**Register mapping:** a=$s0.

Translate the following C code into MIPS assembly.

```c
a = a - 12;
```

<details>
<summary>Show answer — E04</summary>

```asm
addi $s0, $s0, -12
```

</details>

---

#### E05 — Assignment (C → MIPS)

**Register mapping:** a=$s0, b=$s1.

Translate the following C code into MIPS assembly.

```c
a = b;
```

<details>
<summary>Show answer — E05</summary>

```asm
add $s0, $s1, $zero
```

</details>

---

#### E06 — Initialize (C → MIPS)

**Register mapping:** x=$s0.

Translate the following C code into MIPS assembly.

```c
x = 25;
```

<details>
<summary>Show answer — E06</summary>

```asm
addi $s0, $zero, 25
```

</details>

---

#### E07 — Multiply by power of two (C → MIPS)

**Register mapping:** x=$s0, y=$s1 (unsigned).

Translate the following C code into MIPS assembly.

```c
x = y * 8u;
```

<details>
<summary>Show answer — E07</summary>

```asm
sll $s0, $s1, 3
```

</details>

---

#### E08 — Unsigned division (C → MIPS)

**Register mapping:** x=$s0, y=$s1 (unsigned).

Translate the following C code into MIPS assembly.

```c
x = y / 4u;
```

<details>
<summary>Show answer — E08</summary>

```asm
srl $s0, $s1, 2
```

</details>

---

#### E09 — Bitwise AND (C → MIPS)

**Register mapping:** a=$s0, b=$s1 (unsigned).

Translate the following C code into MIPS assembly.

```c
a = b & 0xFFu;
```

<details>
<summary>Show answer — E09</summary>

```asm
andi $s0, $s1, 0xFF
```

</details>

---

#### E10 — Bitwise OR (C → MIPS)

**Register mapping:** a=$s0, b=$s1 (unsigned).

Translate the following C code into MIPS assembly.

```c
a = b | 0x30u;
```

<details>
<summary>Show answer — E10</summary>

```asm
ori $s0, $s1, 0x30
```

</details>

---

#### E11 — Load array element (C → MIPS)

**Register mapping:** x=$s0, base A=$s1.

Translate the following C code into MIPS assembly.

```c
x = A[3];
```

<details>
<summary>Show answer — E11</summary>

```asm
lw $s0, 12($s1)
```

</details>

---

#### E12 — Store array element (C → MIPS)

**Register mapping:** x=$s0, base A=$s1.

Translate the following C code into MIPS assembly.

```c
A[5] = x;
```

<details>
<summary>Show answer — E12</summary>

```asm
sw $s0, 20($s1)
```

</details>

---


### Type B — MIPS to C (3)

#### E13 — Arithmetic (MIPS → C)

**Register mapping:** a=$s0, b=$s1, c=$s2.

Translate the following MIPS assembly into equivalent C code.

```asm
sub $s0, $s1, $s2
```

<details>
<summary>Show answer — E13</summary>

```c
a = b - c;
```

</details>

---

#### E14 — Logical shift (MIPS → C)

**Register mapping:** a=$s0, b=$s1 (unsigned).

Translate the following MIPS assembly into equivalent C code.

```asm
sll $s0, $s1, 5
```

<details>
<summary>Show answer — E14</summary>

```c
a = b << 5;
```

</details>

---

#### E15 — Array store (MIPS → C)

**Register mapping:** x=$s0, base A=$s1.

Translate the following MIPS assembly into equivalent C code.

```asm
sw $s0, 16($s1)
```

<details>
<summary>Show answer — E15</summary>

```c
A[4] = x;
```

</details>

## Medium — 15 exercises

### Type A — C to MIPS (12)

#### M01 — Complex expression (C → MIPS)

**Register mapping:** f=$s0, a=$s1, b=$s2, c=$s3, d=$s4.

Translate the following C code into MIPS assembly.

```c
f = (a + b) - (c + d);
```

<details>
<summary>Show answer — M01</summary>

```asm
add $t0, $s1, $s2
add $t1, $s3, $s4
sub $s0, $t0, $t1
```

</details>

---

#### M02 — Arithmetic and immediate (C → MIPS)

**Register mapping:** x=$s0, a=$s1, b=$s2.

Translate the following C code into MIPS assembly.

```c
x = a - b + 21;
```

<details>
<summary>Show answer — M02</summary>

```asm
sub $t0, $s1, $s2
addi $s0, $t0, 21
```

</details>

---

#### M03 — Mask and shift (C → MIPS)

**Register mapping:** x=$s0, y=$s1 (unsigned).

Translate the following C code into MIPS assembly.

```c
x = (y >> 8) & 0xFFu;
```

<details>
<summary>Show answer — M03</summary>

```asm
srl $t0, $s1, 8
andi $s0, $t0, 0xFF
```

</details>

---

#### M04 — Bitwise complement and XOR (C → MIPS)

**Register mapping:** x=$s0, a=$s1, b=$s2 (unsigned).

Translate the following C code into MIPS assembly.

```c
x = ~(a ^ b);
```

<details>
<summary>Show answer — M04</summary>

```asm
xor $t0, $s1, $s2
nor $s0, $t0, $zero
```

</details>

---

#### M05 — Large constant (C → MIPS)

**Register mapping:** x=$s0 (unsigned).

Translate the following C code into MIPS assembly.

```c
x = 0xABCD1234u;
```

<details>
<summary>Show answer — M05</summary>

```asm
lui $s0, 0xABCD
ori $s0, $s0, 0x1234
```

</details>

---

#### M06 — Fixed array indices (C → MIPS)

**Register mapping:** base A=$s0, h=$s1.

Translate the following C code into MIPS assembly.

```c
A[6] = A[2] + h;
```

<details>
<summary>Show answer — M06</summary>

```asm
lw $t0, 8($s0)
add $t0, $t0, $s1
sw $t0, 24($s0)
```

</details>

---

#### M07 — Variable array index (C → MIPS)

**Register mapping:** base A=$s0, i=$s1, x=$s2.

Translate the following C code into MIPS assembly.

```c
x = A[i];
```

<details>
<summary>Show answer — M07</summary>

```asm
sll $t0, $s1, 2
add $t0, $s0, $t0
lw $s2, 0($t0)
```

</details>

---

#### M08 — If statement (C → MIPS)

**Register mapping:** a=$s0, b=$s1, x=$s2.

Translate the following C code into MIPS assembly.

```c
if (a != b)
    x = x + 4;
```

<details>
<summary>Show answer — M08</summary>

```asm
    beq $s0, $s1, End
    addi $s2, $s2, 4
End:
```

</details>

---

#### M09 — If-else (C → MIPS)

**Register mapping:** a=$s0, b=$s1, x=$s2.

Translate the following C code into MIPS assembly.

```c
if (a == b)
    x = a + b;
else
    x = a - b;
```

<details>
<summary>Show answer — M09</summary>

```asm
    bne $s0, $s1, Else
    add $s2, $s0, $s1
    j End
Else:
    sub $s2, $s0, $s1
End:
```

</details>

---

#### M10 — Signed comparison (C → MIPS)

**Register mapping:** a=$s0, b=$s1, x=$s2.

Translate the following C code into MIPS assembly.

```c
if (a < b)
    x = 1;
else
    x = 0;
```

<details>
<summary>Show answer — M10</summary>

```asm
slt $s2, $s0, $s1
```

</details>

---

#### M11 — While loop (C → MIPS)

**Register mapping:** i=$s0, x=$s1.

Translate the following C code into MIPS assembly.

```c
while (i < 10) {
    x = x + 3;
    i++;
}
```

<details>
<summary>Show answer — M11</summary>

```asm
Loop:
    slti $t0, $s0, 10
    beq $t0, $zero, End
    addi $s1, $s1, 3
    addi $s0, $s0, 1
    j Loop
End:
```

</details>

---

#### M12 — For loop (C → MIPS)

**Register mapping:** i=$s0, sum=$s1.

Translate the following C code into MIPS assembly.

```c
sum = 0;
for (i = 0; i < 8; i++) {
    sum = sum + i;
}
```

<details>
<summary>Show answer — M12</summary>

```asm
    addi $s1, $zero, 0
    addi $s0, $zero, 0
Loop:
    slti $t0, $s0, 8
    beq $t0, $zero, End
    add $s1, $s1, $s0
    addi $s0, $s0, 1
    j Loop
End:
```

</details>

---


### Type B — MIPS to C (3)

#### M13 — Arithmetic expression (MIPS → C)

**Register mapping:** a=$s0, b=$s1, c=$s2, d=$s3, f=$s4.

Translate the following MIPS assembly into equivalent C code.

```asm
add $t0, $s0, $s1
sub $t1, $s2, $s3
add $s4, $t0, $t1
```

<details>
<summary>Show answer — M13</summary>

```c
f = (a + b) + (c - d);
```

</details>

---

#### M14 — Array expression (MIPS → C)

**Register mapping:** base A=$s0, x=$s1.

Translate the following MIPS assembly into equivalent C code.

```asm
lw $t0, 4($s0)
sub $t0, $t0, $s1
sw $t0, 12($s0)
```

<details>
<summary>Show answer — M14</summary>

```c
A[3] = A[1] - x;
```

</details>

---

#### M15 — If-else (MIPS → C)

**Register mapping:** a=$s0, b=$s1, x=$s2.

Translate the following MIPS assembly into equivalent C code.

```asm
    slt $t0, $s0, $s1
    beq $t0, $zero, Else
    addi $s2, $zero, 5
    j End
Else:
    addi $s2, $zero, 9
End:
```

<details>
<summary>Show answer — M15</summary>

```c
if (a < b)
    x = 5;
else
    x = 9;
```

</details>

## Hard — 20 exercises

### Type A — C to MIPS (16)

#### H01 — Two variable indices (C → MIPS)

**Register mapping:** base A=$s0, i=$s1, j=$s2, h=$s3.

Translate the following C code into MIPS assembly.

```c
A[i] = A[j] - h + A[i+1];
```

<details>
<summary>Show answer — H01</summary>

```asm
sll $t0, $s1, 2
add $t0, $s0, $t0
sll $t1, $s2, 2
add $t1, $s0, $t1
lw $t2, 0($t1)
sub $t2, $t2, $s3
lw $t3, 4($t0)
add $t2, $t2, $t3
sw $t2, 0($t0)
```

</details>

---

#### H02 — Swap nonadjacent elements (C → MIPS)

**Register mapping:** base A=$s0, i=$s1, j=$s2; temp is local.

Translate the following C code into MIPS assembly.

```c
temp = A[i];
A[i] = A[j];
A[j] = temp;
```

<details>
<summary>Show answer — H02</summary>

```asm
sll $t0, $s1, 2
add $t0, $s0, $t0
sll $t1, $s2, 2
add $t1, $s0, $t1
lw $t2, 0($t0)
lw $t3, 0($t1)
sw $t3, 0($t0)
sw $t2, 0($t1)
```

</details>

---

#### H03 — Bit field replacement (C → MIPS)

**Register mapping:** x=$s0, y=$s1 (unsigned).

Translate the following C code into MIPS assembly.

```c
x = (x & 0xFFFF00FFu) | ((y & 0xFFu) << 8);
```

<details>
<summary>Show answer — H03</summary>

```asm
lui $t0, 0xFFFF
ori $t0, $t0, 0x00FF
and $s0, $s0, $t0
andi $t1, $s1, 0xFF
sll $t1, $t1, 8
or $s0, $s0, $t1
```

</details>

---

#### H04 — Nested if-else (C → MIPS)

**Register mapping:** a=$s0, b=$s1, c=$s2, x=$s3.

Translate the following C code into MIPS assembly.

```c
if (a < b) {
    if (b == c) x = a + c;
    else x = b - c;
} else {
    x = 0;
}
```

<details>
<summary>Show answer — H04</summary>

```asm
    slt $t0, $s0, $s1
    beq $t0, $zero, OuterElse
    bne $s1, $s2, InnerElse
    add $s3, $s0, $s2
    j End
InnerElse:
    sub $s3, $s1, $s2
    j End
OuterElse:
    add $s3, $zero, $zero
End:
```

</details>

---

#### H05 — Compound AND condition (C → MIPS)

**Register mapping:** a=$s0, b=$s1, c=$s2, d=$s3, x=$s4.

Translate the following C code into MIPS assembly.

```c
if (a < b && c != d) {
    x = x + 5;
} else {
    x = x - 2;
}
```

<details>
<summary>Show answer — H05</summary>

```asm
    slt $t0, $s0, $s1
    beq $t0, $zero, Else
    beq $s2, $s3, Else
    addi $s4, $s4, 5
    j End
Else:
    addi $s4, $s4, -2
End:
```

</details>

---

#### H06 — Compound OR condition (C → MIPS)

**Register mapping:** a=$s0, b=$s1, c=$s2, d=$s3, x=$s4.

Translate the following C code into MIPS assembly.

```c
if (a >= b || c == d)
    x = a - d;
else
    x = b + c;
```

<details>
<summary>Show answer — H06</summary>

```asm
    slt $t0, $s0, $s1
    beq $t0, $zero, True
    beq $s2, $s3, True
    add $s4, $s1, $s2
    j End
True:
    sub $s4, $s0, $s3
End:
```

</details>

---

#### H07 — Count zero elements (index method) (C → MIPS)

**Register mapping:** base A=$s0, count=$s1, i=$s2.

Translate the following C code into MIPS assembly.

```c
count = 0;
for (i = 0; i < 12; i++) {
    if (A[i] == 0) count++;
}
```

<details>
<summary>Show answer — H07</summary>

```asm
    addi $s1, $zero, 0
    addi $s2, $zero, 0
Loop:
    slti $t0, $s2, 12
    beq $t0, $zero, End
    sll $t1, $s2, 2
    add $t1, $s0, $t1
    lw $t2, 0($t1)
    bne $t2, $zero, Skip
    addi $s1, $s1, 1
Skip:
    addi $s2, $s2, 1
    j Loop
End:
```

</details>

---

#### H08 — Sum positive elements (pointer method) (C → MIPS)

**Register mapping:** base A=$s0, sum=$s1; local pointers p,end may use temporaries.

Translate the following C code into MIPS assembly.

```c
sum = 0;
for (p = A, end = A + 10; p != end; p++) {
    if (*p > 0) sum += *p;
}
```

<details>
<summary>Show answer — H08</summary>

```asm
    addi $s1, $zero, 0
    add $t0, $s0, $zero
    addi $t1, $s0, 40
Loop:
    beq $t0, $t1, End
    lw $t2, 0($t0)
    slt $t3, $zero, $t2
    beq $t3, $zero, Skip
    add $s1, $s1, $t2
Skip:
    addi $t0, $t0, 4
    j Loop
End:
```

</details>

---

#### H09 — Conditional array update (C → MIPS)

**Register mapping:** base A=$s0, h=$s1, i=$s2.

Translate the following C code into MIPS assembly.

```c
for (i = 0; i < 6; i++) {
    if (A[i] < h) A[i] += 1;
    else A[i] -= 1;
}
```

<details>
<summary>Show answer — H09</summary>

```asm
    addi $s2, $zero, 0
Loop:
    slti $t0, $s2, 6
    beq $t0, $zero, End
    sll $t1, $s2, 2
    add $t1, $s0, $t1
    lw $t2, 0($t1)
    slt $t3, $t2, $s1
    beq $t3, $zero, Else
    addi $t2, $t2, 1
    j Save
Else:
    addi $t2, $t2, -1
Save:
    sw $t2, 0($t1)
    addi $s2, $s2, 1
    j Loop
End:
```

</details>

---

#### H10 — Maximum in nonempty array (C → MIPS)

**Register mapping:** base A=$s0, max=$s1, i=$s2.

Translate the following C code into MIPS assembly.

```c
max = A[0];
for (i = 1; i < 8; i++) {
    if (A[i] > max) max = A[i];
}
```

<details>
<summary>Show answer — H10</summary>

```asm
    lw $s1, 0($s0)
    addi $s2, $zero, 1
Loop:
    slti $t0, $s2, 8
    beq $t0, $zero, End
    sll $t1, $s2, 2
    add $t1, $s0, $t1
    lw $t2, 0($t1)
    slt $t3, $s1, $t2
    beq $t3, $zero, Skip
    add $s1, $t2, $zero
Skip:
    addi $s2, $s2, 1
    j Loop
End:
```

</details>

---

#### H11 — Copy between arrays (pointers) (C → MIPS)

**Register mapping:** base A=$s0, base B=$s1; p,q,end are local pointers.

Translate the following C code into MIPS assembly.

```c
for (p = A, q = B, end = A + 8; p != end; p++, q++) {
    *q = *p + 7;
}
```

<details>
<summary>Show answer — H11</summary>

```asm
    add $t0, $s0, $zero
    add $t1, $s1, $zero
    addi $t2, $s0, 32
Loop:
    beq $t0, $t2, End
    lw $t3, 0($t0)
    addi $t3, $t3, 7
    sw $t3, 0($t1)
    addi $t0, $t0, 4
    addi $t1, $t1, 4
    j Loop
End:
```

</details>

---

#### H12 — Search for first match (C → MIPS)

**Register mapping:** base A=$s0, key=$s1, pos=$s2, i=$s3.

Translate the following C code into MIPS assembly.

```c
pos = -1;
for (i = 0; i < 10; i++) {
    if (A[i] == key) {
        pos = i;
        break;
    }
}
```

<details>
<summary>Show answer — H12</summary>

```asm
    addi $s2, $zero, -1
    addi $s3, $zero, 0
Loop:
    slti $t0, $s3, 10
    beq $t0, $zero, End
    sll $t1, $s3, 2
    add $t1, $s0, $t1
    lw $t2, 0($t1)
    bne $t2, $s1, Next
    add $s2, $s3, $zero
    j End
Next:
    addi $s3, $s3, 1
    j Loop
End:
```

</details>

---

#### H13 — Count even values (C → MIPS)

**Register mapping:** base A=$s0, count=$s1, i=$s2; A is unsigned.

Translate the following C code into MIPS assembly.

```c
count = 0;
for (i = 0; i < 16; i++) {
    if ((A[i] & 1u) == 0u) count++;
}
```

<details>
<summary>Show answer — H13</summary>

```asm
    addi $s1, $zero, 0
    addi $s2, $zero, 0
Loop:
    slti $t0, $s2, 16
    beq $t0, $zero, End
    sll $t1, $s2, 2
    add $t1, $s0, $t1
    lw $t2, 0($t1)
    andi $t2, $t2, 1
    bne $t2, $zero, Skip
    addi $s1, $s1, 1
Skip:
    addi $s2, $s2, 1
    j Loop
End:
```

</details>

---

#### H14 — Nested loops (C → MIPS)

**Register mapping:** i=$s0, j=$s1, sum=$s2.

Translate the following C code into MIPS assembly.

```c
sum = 0;
for (i = 0; i < 4; i++) {
    for (j = 0; j < 3; j++) {
        sum += i + j;
    }
}
```

<details>
<summary>Show answer — H14</summary>

```asm
    addi $s2, $zero, 0
    addi $s0, $zero, 0
Outer:
    slti $t0, $s0, 4
    beq $t0, $zero, End
    addi $s1, $zero, 0
Inner:
    slti $t0, $s1, 3
    beq $t0, $zero, NextOuter
    add $t1, $s0, $s1
    add $s2, $s2, $t1
    addi $s1, $s1, 1
    j Inner
NextOuter:
    addi $s0, $s0, 1
    j Outer
End:
```

</details>

---

#### H15 — Reverse an array in place (C → MIPS)

**Register mapping:** base A=$s0, i=$s1, j=$s2; temp is local.

Translate the following C code into MIPS assembly.

```c
i = 0;
j = 7;
while (i < j) {
    temp = A[i];
    A[i] = A[j];
    A[j] = temp;
    i++;
    j--;
}
```

<details>
<summary>Show answer — H15</summary>

```asm
    addi $s1, $zero, 0
    addi $s2, $zero, 7
Loop:
    slt $t0, $s1, $s2
    beq $t0, $zero, End
    sll $t1, $s1, 2
    add $t1, $s0, $t1
    sll $t2, $s2, 2
    add $t2, $s0, $t2
    lw $t3, 0($t1)
    lw $t4, 0($t2)
    sw $t4, 0($t1)
    sw $t3, 0($t2)
    addi $s1, $s1, 1
    addi $s2, $s2, -1
    j Loop
End:
```

</details>

---

#### H16 — Count values in a range (C → MIPS)

**Register mapping:** base A=$s0, low=$s1, high=$s2, count=$s3, i=$s4.

Translate the following C code into MIPS assembly.

```c
count = 0;
for (i = 0; i < 20; i++) {
    if (A[i] >= low && A[i] < high)
        count++;
}
```

<details>
<summary>Show answer — H16</summary>

```asm
    addi $s3, $zero, 0
    addi $s4, $zero, 0
Loop:
    slti $t0, $s4, 20
    beq $t0, $zero, End
    sll $t1, $s4, 2
    add $t1, $s0, $t1
    lw $t2, 0($t1)
    slt $t3, $t2, $s1
    bne $t3, $zero, Skip
    slt $t3, $t2, $s2
    beq $t3, $zero, Skip
    addi $s3, $s3, 1
Skip:
    addi $s4, $s4, 1
    j Loop
End:
```

</details>

---


### Type B — MIPS to C (4)

#### H17 — Loop with conditional accumulation (MIPS → C)

**Register mapping:** i=$s0, sum=$s1; i initially reset by code.

Translate the following MIPS assembly into equivalent C code.

```asm
    addi $s0, $zero, 0
    addi $s1, $zero, 0
Loop:
    slti $t0, $s0, 12
    beq $t0, $zero, End
    andi $t1, $s0, 1
    bne $t1, $zero, Skip
    add $s1, $s1, $s0
Skip:
    addi $s0, $s0, 1
    j Loop
End:
```

<details>
<summary>Show answer — H17</summary>

```c
sum = 0;
for (i = 0; i < 12; i++) {
    if ((i & 1) == 0) sum += i;
}
```

</details>

---

#### H18 — Array update with pointer (MIPS → C)

**Register mapping:** base A=$s0, h=$s1; $t0,$t1 are local pointers.

Translate the following MIPS assembly into equivalent C code.

```asm
    add $t0, $s0, $zero
    addi $t1, $s0, 24
Loop:
    beq $t0, $t1, End
    lw $t2, 0($t0)
    slt $t3, $s1, $t2
    beq $t3, $zero, Skip
    sw $s1, 0($t0)
Skip:
    addi $t0, $t0, 4
    j Loop
End:
```

<details>
<summary>Show answer — H18</summary>

```c
for (int *p = A; p != A + 6; p++) {
    if (*p > h) *p = h;
}
```

</details>

---

#### H19 — Nested loops and condition (MIPS → C)

**Register mapping:** i=$s0, j=$s1, count=$s2.

Translate the following MIPS assembly into equivalent C code.

```asm
    addi $s2, $zero, 0
    addi $s0, $zero, 0
Outer:
    slti $t0, $s0, 5
    beq $t0, $zero, End
    addi $s1, $zero, 0
Inner:
    slti $t0, $s1, 4
    beq $t0, $zero, NextOuter
    slt $t1, $s0, $s1
    beq $t1, $zero, Skip
    addi $s2, $s2, 1
Skip:
    addi $s1, $s1, 1
    j Inner
NextOuter:
    addi $s0, $s0, 1
    j Outer
End:
```

<details>
<summary>Show answer — H19</summary>

```c
count = 0;
for (i = 0; i < 5; i++) {
    for (j = 0; j < 4; j++) {
        if (i < j) count++;
    }
}
```

</details>

---

#### H20 — Array search with early exit (MIPS → C)

**Register mapping:** base A=$s0, key=$s1, pos=$s2, i=$s3.

Translate the following MIPS assembly into equivalent C code.

```asm
    addi $s2, $zero, -1
    addi $s3, $zero, 0
Loop:
    slti $t0, $s3, 16
    beq $t0, $zero, End
    sll $t1, $s3, 2
    add $t1, $s0, $t1
    lw $t2, 0($t1)
    slt $t3, $s1, $t2
    beq $t3, $zero, Next
    add $s2, $s3, $zero
    j End
Next:
    addi $s3, $s3, 1
    j Loop
End:
```

<details>
<summary>Show answer — H20</summary>

```c
pos = -1;
for (i = 0; i < 16; i++) {
    if (A[i] > key) {
        pos = i;
        break;
    }
}
```

</details>

---
