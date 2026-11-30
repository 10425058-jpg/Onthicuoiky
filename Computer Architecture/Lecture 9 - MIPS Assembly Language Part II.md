# Lecture 9: MIPS Assembly Language – Part II

> Computer Architecture — Final Exam Review  
> Source: Lec10_MIPS_2 (1).pdf (35 slides)

## 1. MIPS Memory Instructions (Slides 2–8)

MIPS is a **load-store register architecture**: arithmetic operates on registers; load/store instructions transfer data between registers and memory.

| Property | Value |
|---|---|
| General-purpose registers | 32 registers, each 32 bits (4 bytes) |
| Word size | 32 bits = 4 bytes |
| Address size | 32 bits |
| Addressing | Byte-addressable; consecutive aligned words differ by 4 bytes |
| Theoretical address space | 2³² byte addresses = 2³⁰ aligned words |
| Word starting addresses | 0, 4, …, 4294967292 |

Registers provide fast storage; memory holds data structures (e.g., arrays) and spilled register values. The actual available memory can be smaller than the theoretical address space.

### 1.1 Load and store

![Load/store directions and effective addresses](assets/lecture-9/load-store.svg)

**Effective address = value in base register + byte offset.**

| Instruction | Syntax | Operation |
|---|---|---|
| Load word | `lw $t0, offset($s0)` | Memory word → $t0 |
| Store word | `sw $t0, offset($s0)` | $t0 → memory word |
| Load byte | `lb $t1, offset($s3)` | Load one byte |
| Store byte | `sb $t2, offset($s3)` | Store one byte |

Examples from slides 5–7, with $s0 = 8000:

- `lw $t0, 4($s0)`: load the word at address 8004 (bytes 8004–8007).
- `sw $t0, 12($s0)`: store the register value at address 8012 (bytes 8012–8015).
- `lb $t1, 12($s3)`: load the byte at $s3 + 12.
- `sb $t2, 13($s3)`: store the low byte of $t2 at $s3 + 13.

Clarification: in the MIPS32 model, the ordinary load/store offset is a signed 16-bit immediate. lb sign-extends the byte to 32 bits; sb stores only the lowest 8 bits.

### 1.2 Alignment and other memory instructions (Slide 8)

For lw/sw, the **effective address** must be a multiple of 4, i.e., (base + offset) mod 4 = 0.

| Instruction | Purpose |
|---|---|
| ulw, usw | Pseudo-instructions for unaligned word load/store |
| lh, sh | Load/store halfword (2 bytes) |
| lwl, lwr | Load word left/right |
| swl, swr | Store word left/right |

The lecture introduces these additional instructions by name only. Their detailed encodings and behavior are outside this lecture.

## 2. Arrays, Addresses and Values (Slides 4, 9–12)

### 2.1 Constant array index

For a word array A, each element occupies 4 bytes.

![Array indices and byte offsets](assets/lecture-9/array-offset.svg)

**Address of A[i] = base address + 4 × i.**

Example (slide 4): A[7] = h + A[10]; h → $s2, base of A → $s3.

```asm
lw  $t0, 40($s3)   # A[10]
add $t0, $s2, $t0  # h + A[10]
sw  $t0, 28($s3)   # A[7]
```

Example (slide 9): A[3] = h + A[1]; same mapping.

```asm
lw  $t0, 4($s3)
add $t0, $s2, $t0
sw  $t0, 12($s3)
```

Arithmetic operands must be register values, not memory locations.

### 2.2 Address vs. value (Slide 10)

Registers have no implicit data type. A 32-bit bit pattern is interpreted according to the instruction using it.

| Instruction | Meaning of source register |
|---|---|
| `add $t2, $t1, $t0` | $t1 and $t0 hold data values for addition |
| `lw $t2, 0($t0)` | $t0 holds a memory address |

An address points to a memory location; a value is the data stored in that location.

### 2.3 Variable array index and swap (Slide 12)

When k is a variable in a register, calculate 4 × k using a logical left shift by 2, then add the base.

```c
void swap(int v[], int k) {
    int temp;
    temp = v[k];
    v[k] = v[k+1];
    v[k+1] = temp;
}
```

Mapping in slide: k → $5, base of v → $4, temp → $15.

```asm
swap:
    sll $2, $5, 2     # 4*k
    add $2, $4, $2    # address of v[k]
    lw  $15, 0($2)    # temp = v[k]
    lw  $16, 4($2)    # v[k+1]
    sw  $16, 0($2)    # v[k] = old v[k+1]
    sw  $15, 4($2)    # v[k+1] = temp
    jr  $31           # return
```

![Swapping two neighboring values](assets/lecture-9/swap.svg)

The code is the lecture's simplified example. A complete ABI-compliant procedure would need to preserve the saved register $16 ($s0); procedure conventions are outside this lecture. The C snippet adds an explicit void return type and the missing semicolon.

## 3. Making Decisions: Branches and Jumps (Slides 13–16)

Instructions normally execute in program order. Control-flow instructions change the next instruction, enabling decisions and iterations.

A **label** marks a position in assembly code, usually a branch/jump target. It is not itself a machine instruction.

| Instruction | Condition | Equivalent C-style action |
|---|---|---|
| `beq $t0, $t1, L` | $t0 == $t1 | if (a == b) goto L; |
| `bne $t0, $t1, L` | $t0 != $t1 | if (a != b) goto L; |
| `j L` | Always | goto L; |

- Conditional branch: taken only when the condition is true; otherwise execution falls through.
- Unconditional jump: always transfers control to the label.
- The lecture compares `j L1` to `beq $s0, $s0, L1` (both always transfer control if the target is reachable by the instruction). Their encodings and target ranges differ.

**Execution model for all examples:** follow the lecture's simplified control-flow model, with no branch/jump delay slots. Real classic MIPS implementations or simulators configured with delayed branching require additional care.

## 4. Translating If and If-Else (Slides 17–19)

Mapping: f → $s0, g → $s1, h → $s2, i → $s3, j → $s4.

### 4.1 If statement

```c
if (i == j)
    f = g + h;
```

Direct version (slide 17):

```asm
    beq $s3, $s4, L1
    j   Exit
L1: add $s0, $s1, $s2
Exit:
```

Shorter version: **invert the condition to skip the body**.

```asm
    bne $s3, $s4, Exit
    add $s0, $s1, $s2
Exit:
```

If i != j, skip the assignment. Otherwise, execute it.

### 4.2 If-else statement

```c
if (i == j)
    f = g + h;
else
    f = g - h;
```

```asm
    bne $s3, $s4, Else
    add $s0, $s1, $s2
    j   Exit
Else:
    sub $s0, $s1, $s2
Exit:
```

![If-else control flow](assets/lecture-9/if-else.svg)

The jump after the true block prevents execution of the else block.

### 4.3 Completed exercise (Slide 19)

Given f → $s0, i → $s1, j → $s2:

```asm
    beq $s1, $s2, Exit
    add $s0, $zero, $zero
Exit:
```

Answer:

```c
if (i != j)
    f = 0;
```

If i == j, the previous value of f remains unchanged.

## 5. Loops (Slides 20–21)

Any loop can be built using conditional branches and jumps. A while loop tests the condition before the body.

```c
while (j == k)
    i = i + 1;
```

Equivalent goto-style code: check j != k and go to Exit if true; otherwise increment i and jump back to Loop.

Mapping: i → $s3, j → $s4, k → $s5.

Completed slide 21:

```asm
Loop:
    bne  $s4, $s5, Exit
    addi $s3, $s3, 1
    j    Loop
Exit:
```

![While loop flowchart](assets/lecture-9/while-loop.svg)

If j != k initially, the body never executes. If j == k and neither j nor k changes, the loop does not normally terminate (ignoring arithmetic overflow and other exceptions).

## 6. Inequalities and Pseudo-Instructions (Slides 22–23)

The lecture uses slt (set on less than) and slti (set on less than immediate).

| Instruction | Result |
|---|---|
| `slt $t0, $s1, $s2` | $t0 = 1 if $s1 < $s2; otherwise 0 |
| `slti $t0, $s1, 10` | $t0 = 1 if $s1 < 10; otherwise 0 |

These are signed comparisons. slti uses a signed 16-bit immediate.

There is no basic two-register blt machine instruction in this model. The pseudo-instruction `blt $s1, $s2, L` can be implemented as:

```asm
slt $t0, $s1, $s2
bne $t0, $zero, L
```

![Less-than comparison followed by a branch](assets/lecture-9/slt-branch.svg)

Useful derived patterns (using a temporary register):

| Pseudo-branch | Comparison | Branch |
|---|---|---|
| blt a,b,L | slt tmp,a,b | bne tmp,$zero,L |
| bge a,b,L | slt tmp,a,b | beq tmp,$zero,L |
| bgt a,b,L | slt tmp,b,a | bne tmp,$zero,L |
| ble a,b,L | slt tmp,b,a | beq tmp,$zero,L |

An assembler normally chooses a suitable temporary (often $at) for expansion. Count real instructions rather than pseudo-instruction lines when analyzing performance.

## 7. Arrays and Loops (Slides 24–27)

General process:
1. Initialize result, loop counter and array pointer.
2. Check the loop condition as required.
3. Calculate the element address, load data, and perform the task.
4. Update the counter/pointer and repeat or exit.

### 7.1 Count zeros in a 40-element word array

Base address → $t0; result → $t8.

```c
result = 0;
i = 0;
while (i < 40) {
    if (A[i] == 0)
        result++;
    i++;
}
```

Source note: slide 25 omits i++ in the C fragment. It is included here to match the stated task and assembly solutions on slides 26–27.

### 7.2 Version 1.0 — Index method (Slide 26)

```asm
    addi $t8, $zero, 0   # result
    addi $t1, $zero, 0   # i
    addi $t2, $zero, 40  # limit
loop:
    bge  $t1, $t2, end   # exit if i >= 40
    sll  $t3, $t1, 2     # 4*i
    add  $t4, $t0, $t3   # &A[i]
    lw   $t5, 0($t4)     # A[i]
    bne  $t5, $zero, skip
    addi $t8, $t8, 1     # result++
skip:
    addi $t1, $t1, 1     # i++
    j    loop
end:
```

Slide 26's comment on lw incorrectly names $t3 as the destination; the code correctly loads into $t5.

### 7.3 Version 2.0 — Pointer method (Slide 27)

Instead of recalculating the address each time, keep the address of the current element in a register.

```asm
    addi $t8, $zero, 0   # result
    addi $t1, $t0, 0     # current address
    addi $t2, $t0, 160   # one-past-end address
loop:
    bge  $t1, $t2, end   # compare addresses
    lw   $t3, 0($t1)
    bne  $t3, $zero, skip
    addi $t8, $t8, 1
skip:
    addi $t1, $t1, 4     # next word
    j    loop
end:
```

![Index vs pointer loop](assets/lecture-9/array-loop.svg)

| Method | Current element | Update | End |
|---|---|---|---|
| Index | base + 4*i | i += 1 | i = 40 |
| Pointer | current address p | p += 4 | p = base + 160 |

Pointer version avoids the shift and address addition in each iteration. A[39] is the last element (offset 156); &A[40] is the one-past-end address, not a valid element to load.

Derived comparison under the lecture's no-delay-slot model, expanding bge to two instructions: if Z is the number of zeros, version 1 executes 3 + 40×8 + Z + 2 = 325 + Z real instructions, while version 2 executes 3 + 40×6 + Z + 2 = 245 + Z. Both perform 40 loads; version 2 saves 80 instructions. Assumes all operations complete normally.

The source uses signed bge and addi/add for addresses. For general unsigned addresses, use appropriate unsigned comparison/nontrapping address arithmetic, or a suitable equality end test with a valid array range. The example assumes a range where the shown arithmetic and comparisons work.

## 8. Completed Exercise 3: Simple Loops (Slide 28)

```asm
    addi $t1, $zero, 10
    add  $t1, $t1, $t1
    addi $t2, $zero, 10
Loop1:
    addi $t2, $t2, 10
    addi $t1, $t1, -1
    beq  $t1, $zero, Loop1
```

| Point | $t1 | $t2 |
|---|---:|---:|
| After initialization | 20 | 10 |
| After first body | 19 | 20 |

Since 19 != 0, beq is not taken. The body executes once, not twenty times.

- Instructions executed: 3 + 3 = **6 (a)**.
- Final $t2: **20 (b)**.

Common trap: do not silently replace beq with bne.

## 9. Course Scope (Slide 29)

Covered: register arithmetic, load/store, branches and jumps, arrays and large constants.

Not covered in detail: procedure support, linkers/loaders/memory layout, stacks/frames/recursion, interrupts/exceptions, and system calls.

## 10. Appendix: Small and Large Constants (Slides 31–33)

Small constants occur frequently (the slide cites a study reporting 50% of operands; no study details are supplied).

Examples: A = A + 5, B = B + 1, C = C − 18.

Possible designs:
- Store constants in memory and load them.
- Provide hard-wired registers.
- Embed constants into instructions (immediate operands).

MIPS provides immediate operations, e.g. `addi $29, $29, 4`. addi uses a signed 16-bit immediate (−32768 to 32767).

### 10.1 Load a 32-bit constant

Recall: 1010 OR 1001 = 1011; 1010 AND 1001 = 1000.

For the 32-bit pattern 0xAAAAF0F0, split it into the upper and lower 16 bits.

```asm
lui $t0, 0xAAAA        # $t0 = 0xAAAA0000
ori $t0, $t0, 0xF0F0   # $t0 = 0xAAAAF0F0
```

![Constructing a 32-bit constant](assets/lecture-9/large-constant.svg)

- lui (load upper immediate): sets bits 31–16; clears bits 15–0.
- ori (OR immediate): zero-extends its 16-bit constant and sets the required lower bits without changing the upper half.

Derived general rule for a 32-bit pattern K:
- upper = (K >> 16) & 0xFFFF (logical shift).
- lower = K & 0xFFFF.
- K = (upper × 2¹⁶) OR lower.

## 11. Completed Appendix Exercises (Slides 34–35)

### 11.1 Exercise 2: For-loop (Slide 34)

```c
for (i = 0; i < 10; i++)
    a = a + 5;
```

Mapping: i → $s0; a → $s2.

```asm
    addi $s0, $zero, 0
Loop:
    slti $t0, $s0, 10
    beq  $t0, $zero, Exit
    addi $s2, $s2, 5
    addi $s0, $s0, 1
    j    Loop
Exit:
```

10 iterations; final i = 10 and a = initial a + 50, assuming no overflow.

### 11.2 Exercise 4: Simple Loops II (Slide 35)

```asm
    add  $t0, $zero, $zero
    add  $t1, $t0, $t0
    addi $t2, $t1, 4
Loop1:
    add  $t1, $t1, $t0
    addi $t0, $t0, 1
    bne  $t2, $t0, Loop1
```

Initialization: $t0=0, $t1=0, $t2=4.

| Iteration | $t0 after increment | $t1 after addition | Branch taken? |
|---:|---:|---:|---|
| 1 | 1 | 0 | Yes |
| 2 | 2 | 1 | Yes |
| 3 | 3 | 3 | Yes |
| 4 | 4 | 6 | No |

1. Instruction count = 3 + 4×3 = **15 (c)**.
2. Final $t1 = **6 (c)**.
3. Average CPI = total clock cycles / executed instructions.

| Instruction class | Executed count | CPI | Cycles |
|---|---:|---:|---:|
| add | 6 | 1 | 6 |
| addi | 5 | 1 | 5 |
| bne | 4 | 4 | 16 |
| Total | 15 | — | 27 |

Average CPI = 27 / 15 = **1.8 (b)**. Count the final branch even when it is not taken.

---

## Final Exam Quick Review

| Topic | Key rule |
|---|---|
| Load / store | lw reads a word; sw writes a word |
| Byte transfer | lb / sb |
| Effective address | Base + byte offset |
| Word alignment | (Base + offset) mod 4 = 0 |
| Word array | &A[i] = base + 4*i |
| Variable index | sll by 2 to multiply by 4 |
| beq | Branch if equal |
| bne | Branch if not equal |
| j | Unconditional jump |
| slt / slti | Store comparison result 0 or 1 |
| blt / bge | Pseudo-instructions expanded into comparison + branch |
| If-else | Invert condition to skip true block; jump over else |
| While loop | Check condition before body |
| Pointer loop | Increment address by 4 for a word array |
| lui / ori | Build a 32-bit constant from two 16-bit halves |
| Dynamic instruction count | Count executed real instructions, including repeated branches |
| Average CPI | Σ(instruction count × CPI) / total executed instructions |

**Common mistakes**
- Using array indices as byte offsets.
- Confusing a register holding an address with the data stored at that address.
- Incrementing a word pointer by 1 rather than 4.
- Using unaligned effective addresses with lw/sw.
- Reversing load and store directions.
- Forgetting the jump over the else block or the loop update.
- Confusing beq with bne or comparing the wrong registers.
- Treating a pseudo-instruction as exactly one machine instruction.
- Using &A[40] as a valid element of a 40-element array.
- Using addi alone for an arbitrary 32-bit constant.
- Forgetting to count the last, not-taken branch in performance exercises.

> Source note: all lecture topics and appendix exercises are covered. SVG diagrams are redrawn study aids. Corrections to the C loop and register comment, procedure caveat, comparison/offset clarifications, no-delay-slot assumption and derived instruction-count calculations are explicitly marked to distinguish them from the source.
