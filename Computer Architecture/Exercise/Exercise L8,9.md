# Exercise L8,9 — MIPS Assembly Language

> Computer Architecture — Final Exam Practice
> 
> Sources: [Lecture 8: MIPS Part I](../Lecture%208%20-%20MIPS%20Assembly%20Language%20Part%20I.md) and [Lecture 9: MIPS Part II](../Lecture%209%20-%20MIPS%20Assembly%20Language%20Part%20II.md), based on the 46-slide and 35-slide lecture PDFs.

| Level | Questions | Focus |
|---|---:|---|
| Easy | 15 | Numerical calculations and short instruction traces |
| Medium | 15 | C–MIPS translation with numerical inputs, calculation and tracing |
| Hard | 20 | Multi-step numerical traces, arrays, control flow, debugging and CPI |
| Total | 50 | Lectures 8–9 |

## Instructions

- Use the lecture's simplified 32-bit MIPS execution model (no branch delay slots). Assume valid memory addresses, initialized inputs as stated, and no arithmetic overflow unless a bitwise shift explicitly discards bits.
- Arrays contain 4-byte words unless otherwise stated. Treat all given comparison operands as signed integers where slt/slti is used.
- Use the register mappings given in each question. A label is not a machine instruction. Count all executed real instructions, including the final not-taken branch; expand pseudo-instructions when counting.
- All exercises are newly written practice based on the lecture topics, not copies of an official exam. Some questions combine multiple methods. Alternative equivalent code is acceptable.
- All 50 questions are written-response computational exercises. Show calculations, register changes, memory addresses, or code with numerical results as requested. No definition-only or multiple-choice questions. Try all questions before opening the answer key.

## Part A — Easy (15 questions)

### E01 — L8 · Addition trace

Initially `$s1 = 24` and `$s2 = -9`. Execute `add $t0, $s1, $s2`. Calculate the final decimal values in `$t0`, `$s1` and `$s2`.

---

### E02 — L8 · Arithmetic sequence

Trace the following code and show the value written by each instruction.

```asm
addi $t0, $zero, 12
addi $t1, $zero, 5
sub  $t2, $t0, $t1
```

---

### E03 — L8 · Logical right shift

Initially `$t1 = 0x00000058`. Execute `srl $t0, $t1, 3`. Calculate `$t0` in hexadecimal and decimal.

---

### E04 — L8 · Address space calculation

A byte-addressable memory has 10-bit addresses. Calculate (a) its number of byte locations, (b) its highest byte address and (c) the number of complete 4-byte words.

---

### E05 — L8 · AND immediate

Initially `$s0 = 0x000000B7`. Execute `andi $t0, $s0, 0x000F`. Calculate the final value in `$t0` in hexadecimal and decimal.

---

### E06 — L8 · Addition

If `$s1 = 13` and `$s2 = 7`, find `$s0` after `add $s0, $s1, $s2`. Identify the destination.

---

### E07 — L8 · Subtraction

If `$s1 = 8` and `$s2 = 15`, find `$t0` after `sub $t0, $s1, $s2`.

---

### E08 — L8 · Immediate arithmetic

Translate `a = a + 9;` into one MIPS instruction, with a → `$s0`. Given initial a = −4, calculate the final value.

---

### E09 — L8 · Register copy and arithmetic

Initially `$s1 = -18` and `$s0 = 7`. Copy `$s1` to `$s0` using `add` and `$zero`, then add 6 to `$s0` using `addi`. Calculate `$s0` after each instruction.

---

### E10 — L8 · Shift

If `$t1 = 6`, find `$t0` after `sll $t0, $t1, 2`.

---

### E11 — L8 · Logic

Using the four low bits, find `1010 AND 1100`, `1010 OR 1100`, and `1010 XOR 1100`.

---

### E12 — L9 · Load

Given `$s0 = 1000`, what address does `lw $t0, 12($s0)` read? How many bytes are loaded?

---

### E13 — L9 · Store word

Initially `$s3 = 2000`, `$t2 = 37`, and the word at address 2008 contains 11. Execute `sw $t2, 8($s3)`. Calculate the effective address, the four byte addresses written and the new word value.

---

### E14 — L9 · Alignment

Which of these byte addresses are valid starting addresses for aligned words: 100, 102, 104, 107, 112?

---

### E15 — L9 · Branch trace

Trace the code. Find the final values of `$t0` and `$t2` and the number of executed instructions.

```asm
    addi $t0, $zero, 5
    addi $t2, $zero, 10
    beq  $t0, $t0, L
    addi $t2, $t2, 7
L:  addi $t2, $t2, 3
```

## Part B — Medium (15 questions)

### M01 — L8 · Complex expression

Translate `z = (a + b) - c;` using a,b,c,z → `$s0,$s1,$s2,$s3`. Use a temporary register.

For a=8, b=5, c=6, calculate each written register and the final z.

---

### M02 — L8 · Complex expression

Translate `f = (a - b) + (c - d);` using f,a,b,c,d → `$s0,$s1,$s2,$s3,$s4`.

For a=12, b=5, c=8, d=3, calculate both temporary results and final f.

---

### M03 — L8 · Signed immediate calculation

Initially `$s0 = 40000`. For each constant −32769, −32768, 32767 and 32768, determine whether `addi $t0, $s0, constant` is valid as one real instruction. For each valid instruction calculate `$t0`.

---

### M04 — L8 · Shift trace

Initially `$t0 = 0x00000035`. Execute `sll $t1, $t0, 3`, then `srl $t2, $t1, 2`. Give both results in hex and decimal.

---

### M05 — L8 · Mask

Given `$t1 = 0xABCD1234`, write one instruction to keep only the lowest 8 bits in `$t0`. Give the result.

---

### M06 — L8 · Set bits

Given `$t1 = 0x12345670`, write one instruction to force the lowest four bits to 1 without changing other bits. Give the result in `$t0`.

---

### M07 — L8 · NOT

Given `$t1 = 0x00FF00FF`, use one `nor` instruction to invert all 32 bits into `$t0`. Give the result.

---

### M08 — L8 · Address space

A byte-addressable memory uses 12-bit addresses. How many byte addresses and aligned 4-byte words exist? What is the last aligned word address?

---

### M09 — L9 · Fixed array index

Translate `A[5] = h - A[2];` with h → `$s2`, base A → `$s3`, word elements.

Given A=[4,8,12,16,20,24], h=30 and base A=1000, calculate both effective addresses and the final array.

---

### M10 — L9 · Variable array index

Translate `x = A[i];` with x → `$s0`, i → `$s1`, base A → `$s2`. A is a word array.

Given base A=2000, i=3 and A=[8,11,14,17,20], calculate the byte offset, effective address and x.

---

### M11 — L9 · If

Translate `if (i != j) f = g + h;` with f,g,h,i,j → `$s0,$s1,$s2,$s3,$s4`. Use the inverted condition to skip the body.

Given f=100, g=14 and h=9, calculate final f and executed instruction count separately for (i,j)=(2,3) and (2,2).

---

### M12 — L9 · If-else

Translate `if (a == b) x = 10; else x = 20;` with a,b,x → `$s0,$s1,$s2`.

Trace the result and dynamic instruction count for (a,b)=(4,4) and (4,7).

---

### M13 — L9 · Inequality

Implement `if (a < b) goto L;` using exactly two real instructions. a,b → `$s0,$s1`. Do not use `blt`.

Calculate the temporary register value and whether the branch is taken for (a,b)=(−2,5) and (a,b)=(7,3).

---

### M14 — L9 · Large constant

Load `0x1234ABCD` into `$t0` using `lui` and `ori`. Give the register value after each instruction.

---

### M15 — L9 · Loop trace

Trace this code. Give the number of iterations, final `$t0`, final `$t1`, and executed instruction count.

```asm
    addi $t0, $zero, 3
    addi $t1, $zero, 0
L:  addi $t1, $t1, 2
    addi $t0, $t0, -1
    bne  $t0, $zero, L
```

## Part C — Hard (20 questions)

### H01 — L8 · Expression decomposition

Translate `z = (a + b) - (c - d) + e;` with a,b,c,d,e,z → `$s0,$s1,$s2,$s3,$s4,$s5`. Use only add/sub and at most two temporary registers. Count real instructions.

For a=10, b=4, c=9, d=2 and e=3, trace each arithmetic result.

---

### H02 — L8 · Bitwise trace

Trace every result in hexadecimal.

```asm
# initial $s0 = 0x89ABCDEF
andi $t0, $s0, 0x0FFF
sll  $t1, $t0, 4
ori  $t2, $t1, 0x000A
xor  $t3, $t2, $t0
nor  $t4, $t3, $zero
```

---

### H03 — L8 · Logical shifts

Initially `$s0 = 0xF0000003`. Execute `sll $t0, $s0, 4`, `srl $t1, $s0, 4`, and `srl $t2, $t0, 4`. Give all results. Why does `$t2` not equal `$s0`?

---

### H04 — L8–9 · Mask and shift

Extract bits 15–8 of `$s0 = 0x1234ABCD` into `$t0` and make all other bits zero. Use `srl` and `andi`. Then toggle the lowest four bits of that result with `xori`. Give both results.

---

### H05 — L8–9 · Large constants and NOT

Load `0xA5C37E19` into `$t0` using two real instructions. Invert all 32 bits into `$t1` using `nor`, then show an alternative using XOR. Give the final hex value.

---

### H06 — L9 · Effective addresses

A word array A starts at byte address 4096 and has 16 elements. `$s0` holds its base. (a) Find the addresses of A[3], A[15], and one-past-end. (b) Is `lw $t0, 14($s0)` aligned? (c) Write instructions to load A[i] for i in `$s1`, then store it in A[i+1]. Assume 0 ≤ i < 15.

For part (c), use i=4 and A[4]=−11. Calculate both effective addresses and the new value of A[5].

---

### H07 — L9 · Arrays and arithmetic

Translate `A[i] = A[j] + A[i+1];` with base A,i,j → `$s0,$s1,$s2`. Use word addressing and keep the base and index registers unchanged.

For base A=1000, A=[4,9,2,6,3], i=1 and j=3, calculate each effective address and the final array.

---

### H08 — L9 · Swap trace

A starts at 8000 and contains [12, 7, 9, 4, 6]. `$s0` = base, `$s1` = 2. Write code to swap A[i] and A[i+1] without changing the base or index. List the addresses used and the final array.

---

### H09 — L9 · Nested decision

Translate the following using real instructions only. a,b,c,x → `$s0,$s1,$s2,$s3`.

```c
if (a < b) {
    if (b == c) x = a + c;
    else x = b - c;
} else {
    x = 0;
}
```

Trace x and the number of executed instructions for (a,b,c)=(2,4,4), (2,5,3) and (7,3,1).

---

### H10 — L9 · Compound condition

Translate `if (a < b && c != d) x = x + 5;` with a,b,c,d,x → `$s0,$s1,$s2,$s3,$s4`. Use short-circuit control flow, no pseudo-branches.

With initial x=10, trace the final x and instruction count for (a,b,c,d)=(1,3,4,5), (1,3,4,4) and (3,1,4,5).

---

### H11 — L9 · Reverse translation

Convert the following to C-like code. Find the final sum and dynamic instruction count.

```asm
    addi $s0, $zero, 0
    addi $s1, $zero, 0
L:  slti $t0, $s0, 6
    beq  $t0, $zero, End
    add  $s1, $s1, $s0
    addi $s0, $s0, 2
    j L
End:
```

---

### H12 — L9 · Count zeros

Translate a loop that counts zeros in an 8-element word array. Base A → `$s0`; result → `$s1`. Use an index, `slti`, and real instructions only. Then trace the result for [0, 4, 0, 0, 7, 1, 0, 2].

---

### H13 — L9 · Pointer loop

Rewrite H12 using a pointer that advances by 4 bytes and an equality test against the one-past-end address. Use only real instructions. Preserve `$s0`. Give the number of loads and final result for the same array.

---

### H14 — L9 · Conditional array update

Translate the following using a pointer loop and real instructions. Base A → `$s0`, h → `$s1`. Preserve both.

```c
for (i = 0; i < 6; i++) {
    if (A[i] < h) A[i] = A[i] + 1;
}
```
For A=[1,7,3,5,2,6] and h=5, give the final array.

---

### H15 — L9 · Sum selected elements

Write a real-instruction MIPS loop for the sum of positive elements in a five-element word array. Base A → `$s0`; sum → `$s1`. Use a pointer and `slt`. Trace the result for [−3,5,0,9,−2].

---

### H16 — L9 · Find maximum

Find the maximum of a nonempty 6-element signed word array. Base → `$s0`, maximum → `$s1`. Initialize the maximum from A[0], then scan the remaining five words. Use real instructions only. For [−8,−3,−10,−2,−6,−5], give the result.

---

### H17 — L9 · Debugging

The intended loop sums four word elements. Find and fix the three errors (wrong branch condition, wrong shift, wrong counter update).

```asm
    addi $t0, $zero, 0   # i
    addi $t1, $zero, 0   # sum
L:  slti $t2, $t0, 4
    bne  $t2, $zero, End
    sll  $t3, $t0, 1
    add  $t3, $s0, $t3  # base in $s0
    lw   $t4, 0($t3)
    add  $t1, $t1, $t4
    addi $t0, $t0, 4
    j L
End:
```

After correcting the code, trace the sum after every load/add for A=[4,7,−2,3] at base address 3000. Give all four load addresses and the final sum.

---

### H18 — L9 · Instruction count and CPI

Trace the code. Give the final `$t0`, `$t1`, dynamic instruction count, total cycles and average CPI. Assume add/addi CPI=1, bne CPI=4.

```asm
    addi $t0, $zero, 0
    addi $t1, $zero, 0
    addi $t2, $zero, 5
L:  add  $t1, $t1, $t0
    addi $t0, $t0, 1
    bne  $t0, $t2, L
```

---

### H19 — L9 · Pseudo-instruction and performance

Analyze the following loop, expanding `bge` into two real instructions using `slt` and `beq`. Assume addi/slt CPI=1, beq/j CPI=3. Find final `$s0,$s1`, dynamic real instruction count, cycles and average CPI.

```asm
    addi $s0, $zero, 0
    addi $s1, $zero, 0
    addi $s2, $zero, 4
L:  bge  $s0, $s2, End
    addi $s1, $s1, 3
    addi $s0, $s0, 1
    j L
End:
```

---

### H20 — L9 · Compare instruction counts and CPI

Two programs count zeros in an eight-element word array. Base address is in $s0; result is in $s1. Assume there are Z zeros.

**Program A: index method**

```asm
    addi $s1, $zero, 0
    addi $t0, $zero, 0
L:  slti $t1, $t0, 8
    beq  $t1, $zero, End
    sll  $t2, $t0, 2
    add  $t2, $s0, $t2
    lw   $t3, 0($t2)
    bne  $t3, $zero, Skip
    addi $s1, $s1, 1
Skip:
    addi $t0, $t0, 1
    j L
End:
```

**Program B: pointer method**

```asm
    addi $s1, $zero, 0
    add  $t0, $s0, $zero
    addi $t1, $s0, 32
L:  beq  $t0, $t1, End
    lw   $t2, 0($t0)
    bne  $t2, $zero, Skip
    addi $s1, $s1, 1
Skip:
    addi $t0, $t0, 4
    j L
End:
```

(a) Derive each dynamic instruction count in terms of Z. (b) Calculate both counts for Z=4 and the percentage reduction in instruction count. (c) For Z=4, if all instructions have CPI=1 except lw (CPI=3) and beq/bne/j (CPI=2), calculate each program's total cycles and average CPI.

---

## Answer Key and Solutions

<details>
<summary>Open Easy answers (E01–E15)</summary>

### E01

$t0 = 24 + (−9) = 15. The source registers remain $s1=24 and $s2=−9.

### E02

$t0=12; $t1=5; $t2=12−5=7.

### E03

0x58 = 88. 88 ÷ 8 = 11. `$t0 = 0x0000000B`.

### E04

(a) 2^10=1024 bytes. (b) 1024−1=1023. (c) 1024/4=256 words.

### E05

0xB7 AND 0x0F = 0x07. `$t0=0x00000007` = 7.

### E06

20; destination is `$s0`.

### E07

−7.

### E08

`addi $s0, $s0, 9`; −4 + 9 = 5.

### E09

```asm
add  $s0, $s1, $zero
addi $s0, $s0, 6
```
After copy: −18. After addition: −12.

### E10

24 (6 × 4).

### E11

1000, 1110, 0110.

### E12

1012; 4 bytes.

### E13

2000+8=2008; addresses 2008–2011; the word changes from 11 to 37.

### E14

100, 104, 112 (multiples of 4).

### E15

The branch is taken, so the +7 instruction is skipped. `$t0=5`, `$t2=13`; 4 instructions executed.

</details>

<details>
<summary>Open Medium answers (M01–M15)</summary>

### M01

```asm
add $t0, $s0, $s1
sub $s3, $t0, $s2
```

Trace: $t0=8+5=13; $s3=13−6=7.

### M02

```asm
sub $t0, $s1, $s2
sub $t1, $s3, $s4
add $s0, $t0, $t1
```

$t0=7; $t1=5; $s0=12.

### M03

Signed 16-bit range: −32768 to 32767. −32769 and 32768 are invalid as single addi immediates. For −32768: 40000−32768=7232. For 32767: 40000+32767=72767.

### M04

$t1 = 0x000001A8 = 424; $t2 = 0x0000006A = 106.

### M05

`andi $t0, $t1, 0x00FF`; result 0x00000034.

### M06

`ori $t0, $t1, 0x000F`; 0x1234567F.

### M07

`nor $t0, $t1, $zero`; 0xFF00FF00.

### M08

4096 byte addresses; 1024 words; last word starts at 4092.

### M09

```asm
lw  $t0, 8($s3)
sub $t0, $s2, $t0
sw  $t0, 20($s3)
```

Load address=1008; store address=1020; result=30−12=18; A=[4,8,12,16,20,18].

### M10

```asm
sll $t0, $s1, 2
add $t0, $s2, $t0
lw  $s0, 0($t0)
```

Offset=12; address=2012; x=17.

### M11

```asm
    beq $s3, $s4, Exit
    add $s0, $s1, $s2
Exit:
```

(2,3): f=23; 2 instructions. (2,2): f=100; 1 instruction.

### M12

```asm
    bne  $s0, $s1, Else
    addi $s2, $zero, 10
    j Exit
Else:
    addi $s2, $zero, 20
Exit:
```

(4,4): x=10, 3 instructions (bne, addi, j). (4,7): x=20, 2 instructions (bne, addi).

### M13

```asm
slt $t0, $s0, $s1
bne $t0, $zero, L
```

(−2,5): $t0=1, taken. (7,3): $t0=0, not taken.

### M14

```asm
lui $t0, 0x1234       # 0x12340000
ori $t0, $t0, 0xABCD # 0x1234ABCD
```

### M15

3 iterations; `$t0 = 0`, `$t1 = 6`; 2 + 3×3 = 11 instructions.

</details>

<details>
<summary>Open Hard solutions (H01–H20)</summary>

### H01

```asm
add $t0, $s0, $s1
sub $t1, $s2, $s3
sub $t0, $t0, $t1
add $s5, $t0, $s4
```
4 instructions.

First $t0=14; $t1=7; updated $t0=7; z=10.

### H02

$t0=0x00000DEF; $t1=0x0000DEF0; $t2=0x0000DEFA; $t3=0x0000D315; $t4=0xFFFF2CEA.

### H03

$t0=0x00000030; $t1=0x0F000000; $t2=0x00000003. Left shift discards the highest four bits; shifting back cannot recover them.

### H04

```asm
srl  $t0, $s0, 8
andi $t0, $t0, 0xFF
xori $t1, $t0, 0x0F
```
Extracted = 0x000000AB; toggled = 0x000000A4.

### H05

```asm
lui  $t0, 0xA5C3
ori  $t0, $t0, 0x7E19
nor  $t1, $t0, $zero
# Alternative to nor:
addi $t2, $zero, -1
xor  $t1, $t0, $t2
```
0x5A3C81E6.

### H06

(a) 4108, 4156, 4160. (b) No: 4110 is not divisible by 4.
```asm
sll $t0, $s1, 2
add $t0, $s0, $t0
lw  $t1, 0($t0)
sw  $t1, 4($t0)
```

Offset=16; load address=4112; store address=4116; A[5]=−11.

### H07

```asm
sll $t0, $s1, 2
add $t0, $s0, $t0
sll $t1, $s2, 2
add $t1, $s0, $t1
lw  $t2, 0($t1)
lw  $t3, 4($t0)
add $t2, $t2, $t3
sw  $t2, 0($t0)
```

&A[i]=1004, &A[j]=1012, &A[i+1]=1008. The loaded values are 6 and 2; the sum is 8. Final A=[4,8,2,6,3].

### H08

```asm
sll $t0, $s1, 2
add $t0, $s0, $t0
lw  $t1, 0($t0)
lw  $t2, 4($t0)
sw  $t2, 0($t0)
sw  $t1, 4($t0)
```
8008 and 8012; [12, 7, 4, 9, 6].

### H09

```asm
    slt $t0, $s0, $s1
    beq $t0, $zero, OuterElse
    bne $s1, $s2, InnerElse
    add $s3, $s0, $s2
    j Exit
InnerElse:
    sub $s3, $s1, $s2
    j Exit
OuterElse:
    add $s3, $zero, $zero
Exit:
```

(2,4,4): x=6, 5 instructions. (2,5,3): x=2, 5 instructions. (7,3,1): x=0, 3 instructions.

### H10

```asm
    slt  $t0, $s0, $s1
    beq  $t0, $zero, Exit
    beq  $s2, $s3, Exit
    addi $s4, $s4, 5
Exit:
```
If either condition is false, skip the assignment.

(1,3,4,5): x=15, 4 instructions. (1,3,4,4): x=10, 3 instructions. (3,1,4,5): x=10, 2 instructions.

### H11

```c
int i = 0, sum = 0;
while (i < 6) {
    sum += i;
    i += 2;
}
```
Sum=6 (0+2+4); final i=6; 2+3×5+2=19 instructions.

### H12

```asm
    addi $s1, $zero, 0
    addi $t0, $zero, 0
L:  slti $t1, $t0, 8
    beq  $t1, $zero, End
    sll  $t2, $t0, 2
    add  $t2, $s0, $t2
    lw   $t3, 0($t2)
    bne  $t3, $zero, Skip
    addi $s1, $s1, 1
Skip:
    addi $t0, $t0, 1
    j L
End:
```
Result=4.

### H13

```asm
    addi $s1, $zero, 0
    add  $t0, $s0, $zero
    addi $t1, $s0, 32
L:  beq  $t0, $t1, End
    lw   $t2, 0($t0)
    bne  $t2, $zero, Skip
    addi $s1, $s1, 1
Skip:
    addi $t0, $t0, 4
    j L
End:
```
8 loads; result=4.

### H14

```asm
    add  $t0, $s0, $zero
    addi $t1, $s0, 24
L:  beq  $t0, $t1, End
    lw   $t2, 0($t0)
    slt  $t3, $t2, $s1
    beq  $t3, $zero, Skip
    addi $t2, $t2, 1
    sw   $t2, 0($t0)
Skip:
    addi $t0, $t0, 4
    j L
End:
```
[2,7,4,5,3,6].

### H15

```asm
    addi $s1, $zero, 0
    add  $t0, $s0, $zero
    addi $t1, $s0, 20
L:  beq  $t0, $t1, End
    lw   $t2, 0($t0)
    slt  $t3, $zero, $t2
    beq  $t3, $zero, Skip
    add  $s1, $s1, $t2
Skip:
    addi $t0, $t0, 4
    j L
End:
```
Sum=14.

### H16

```asm
    lw   $s1, 0($s0)
    addi $t0, $s0, 4
    addi $t1, $s0, 24
L:  beq  $t0, $t1, End
    lw   $t2, 0($t0)
    slt  $t3, $s1, $t2
    beq  $t3, $zero, Skip
    add  $s1, $t2, $zero
Skip:
    addi $t0, $t0, 4
    j L
End:
```
Maximum=−2. Starting with zero would be wrong for this array.

### H17

Replace with `beq $t2, $zero, End`, `sll $t3, $t0, 2`, and `addi $t0, $t0, 1`. Exit when i≥4; scale the index by 4; increment the index by 1.

Addresses: 3000,3004,3008,3012. Running sums: 4,11,9,12. Final $t1=12.

### H18

5 iterations; $t0=5, $t1=10. Counts: add=5, addi=8, bne=5; total=18. Cycles=5+8+20=33. Average CPI=33/18≈1.83.

### H19

Expansion: `slt $t0, $s0, $s2`; `beq $t0, $zero, End`. Four bodies and five tests. Final $s0=4, $s1=12. addi=11, slt=5, beq=5, j=4; total=25. Cycles=11+5+15+12=43. CPI=43/25=1.72.

### H20

Index: 2 + 8×8 + Z + 2 = 68+Z. Pointer: 3 + 8×5 + Z + 1 = 44+Z. For Z=4, counts=72 and 48. Reduction=(72−48)/72 × 100%=33.33%.

Both programs have 8 lw instructions (each adds 2 extra cycles) and 25 control-flow instructions (9 beq, 8 bne, 8 j; each adds 1 extra cycle). Program A cycles=72+16+25=113; average CPI=113/72≈1.57. Program B cycles=48+16+25=89; average CPI=89/48≈1.85. With the same clock period, B is faster despite its higher average CPI.

</details>
