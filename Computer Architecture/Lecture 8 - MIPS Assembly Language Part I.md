# Lecture 8: MIPS Assembly Language – Part I

> Computer Architecture — Final Exam Review  
> Source: Lec10_MIPS_1 (1).pdf (46 slides)

## 1. Introduction and ISA (Slides 2–7)

Part II roadmap: performance → assembly language → processor datapath → processor control → pipelining → cache. This lecture focuses on execution walkthrough, basic arithmetic, immediate operands and logical operations.

![Software, ISA and execution](assets/lecture-8/isa-execution.svg)

- **Compiler:** translates high-level code into assembly in the lecture's simplified model.
- **Assembler:** translates assembly into machine instructions.
- **Machine code:** binary instructions; difficult for humans to read.
- **Assembly language:** human-readable symbolic version of machine code.
- **Instruction Set Architecture (ISA):** abstraction/interface between hardware and low-level software. It defines what programmers need to know to make machine code work and separates functions from their hardware implementation.
- Different processors implementing the same ISA can run the same compatible software despite differences in cost and performance. Slide 6 uses IA-32 implementations from Intel (80386, Pentium 4, Core), AMD and Transmeta as examples.
- When counting instructions for performance, count **real machine instructions**, not pseudo-instruction lines.

### Instruction execution cycle

1. Fetch the next instruction from memory.
2. Decode it.
3. Get operands, execute the operation and store the result.
4. Continue with the next instruction.

The short `add A, B` and 16-bit binary pattern on slides 3 and 7 are illustrative, not actual MIPS instruction syntax or a verified MIPS encoding.

## 2. Execution Walkthrough (Slides 8–21)

### 2.1 The C-like program

```c
// res is initially 0
for (i = 1; i < 10; i++) {
    res = res + i;
}
```

The walkthrough simplifies the machine to a **processor** (computation) and **memory** (code and data storage), connected by a **bus**. I/O is omitted. ALU = Arithmetic Logic Unit.

### 2.2 Stored-memory and load-store model

![Load-store model](assets/lecture-8/load-store.svg)

- Code and data reside in memory and are transferred into the processor during execution.
- Memory access is relatively slow. Registers provide fast temporary storage inside the processor.
- **Load:** copy data from memory into a register.
- **Store:** copy data from a register back into memory.
- Register-to-register arithmetic avoids repeated data-memory access; instructions still need to be fetched.
- An arithmetic operation may use a constant directly (immediate operand).

### 2.3 Control flow and loop execution

Instructions execute sequentially by default. Control-flow instructions change the next instruction based on a condition, supporting loops (repetition) and if-else (selection).

Simplified assembly-like code from the walkthrough (not real MIPS syntax):

```text
r0 ← load i
r1 ← load res
loop:
    r1 ← r1 + r0
    r0 ← r0 + 1
    if r0 < 10, repeat loop
i   ← store r0
res ← store r1
```

![Loop execution flow](assets/lecture-8/loop.svg)

| Step | r0 (i) | r1 (res) | Explanation |
|---|---:|---:|---|
| Initial load | 1 | 0 | Load both variables |
| First addition | 1 | 1 | 0 + 1 |
| First increment | 2 | 1 | 2 < 10, repeat |
| Second addition | 2 | 3 | 1 + 2 |
| Second increment | 3 | 3 | 3 < 10, repeat |
| Last iteration ends | 10 | 45 | 10 < 10 is false |
| Store | 10 | 45 | Memory i = 10, res = 45 |

Result: 1 + 2 + … + 9 = 45. Before the store operations, the memory copies remain unchanged in this simplified example.

**Note:** r0 and r1 here are abstract register labels; actual MIPS register $0 is constant zero.

### 2.4 Major instruction types

| Type | Function |
|---|---|
| Memory | Transfer values between registers and memory |
| Calculation | Arithmetic and logical operations |
| Control flow | Change sequential execution |

Memory and control-flow instruction syntax is previewed in this lecture but not taught in detail yet.

## 3. Memory Organization (Slides 23–26)

Main memory can be viewed as a large one-dimensional array. Each location has an address (array index).

| Concept | Rule |
|---|---|
| Address space | k address bits → 2ᵏ distinct addresses, numbered 0 through 2ᵏ − 1 |
| Byte-addressable | Each address identifies one byte (8 bits) |
| Word-addressable | Each address identifies one word |
| Word | Usually 2ⁿ bytes; common transfer unit, often matching register/integer/instruction size |

For byte-addressable memory, k address bits identify 2ᵏ bytes. For word-addressable memory, they identify 2ᵏ words.

### Word alignment

A word is aligned when its starting byte address is a multiple of the number of bytes in a word.

![Word alignment example](assets/lecture-8/alignment.svg)

For a 4-byte word:

- Aligned starting addresses: 0, 4, 8, 12, ...
- Misaligned starting addresses: 1, 2, 3, 5, ...
- Quick check (answer to slide 26): **address mod 4 = 0**, or the lowest two address bits are both 0.
- General rule for a 2ⁿ-byte word: the lowest n bits must be 0.

In the 32-bit MIPS model used here, one word = 32 bits = 4 bytes.

## 4. Registers (Slides 27–28)

Registers are fast, limited storage inside the processor. The compiler maps variables to registers. A typical architecture has 16–32 registers, according to the lecture.

Registers themselves have no data type; instructions determine how the stored bit pattern is interpreted.

MIPS has 32 general-purpose registers, referred to by number ($0–$31) or symbolic name.

| Register | Number | Usage |
|---|---|---|
| $zero | 0 | Constant zero |
| $at | 1 | Reserved assembler temporary |
| $v0–$v1 | 2–3 | Function results, expression evaluation |
| $a0–$a3 | 4–7 | Function arguments |
| $t0–$t7 | 8–15 | Temporary values |
| $s0–$s7 | 16–23 | Program variables / saved registers |
| $t8–$t9 | 24–25 | More temporary values |
| $k0–$k1 | 26–27 | Reserved for OS kernel / exception handling |
| $gp | 28 | Global pointer |
| $sp | 29 | Stack pointer |
| $fp | 30 | Frame pointer |
| $ra | 31 | Return address |

## 5. Basic MIPS Syntax and Arithmetic (Slides 29–35)

- Each instruction performs a simple operation.
- In the lecture's coding style, each line contains at most one instruction.
- A comment starts with `#` and continues to the end of the line.
- Most arithmetic/logical instructions have two source operands and one destination.

![Instruction operand positions](assets/lecture-8/syntax.svg)

General syntax: `operation destination, source1, source2`.

### Addition and subtraction

Assume a → $s0, b → $s1, c → $s2.

| C statement | MIPS code |
|---|---|
| a = b + c; | `add $s0, $s1, $s2` |
| a = b - c; | `sub $s0, $s1, $s2` |

The compiler's assignment of variables to registers is called **variable mapping**. Assume the operand values are already in registers.

Source order is important for subtraction: `sub $s0, $s1, $s2` means $s0 = $s1 − $s2.

### Complex expressions

Basic add/sub instructions accept two sources. Break complex statements into several instructions, storing intermediate values in temporary registers.

Example 1: a = b + c − d; (a,b,c,d → $s0,$s1,$s2,$s3)

```asm
add $t0, $s1, $s2   # tmp = b + c
sub $s0, $t0, $s3   # a = tmp - d
```

Example 2: f = (g + h) − (i + j); (f,g,h,i,j → $s0,$s1,$s2,$s3,$s4)

```asm
add $t0, $s1, $s2   # g + h
add $t1, $s3, $s4   # i + j
sub $s0, $t0, $t1   # final result
```

Slide 34 does not list j's mapping in its table, but the provided solution uses $s4 for j.

### Completed exercises (Slide 35)

1. z = a + b + c + d; (a,b,c,d,z → $s0,$s1,$s2,$s3,$s4)

```asm
add $t0, $s0, $s1
add $t0, $t0, $s2
add $s4, $t0, $s3
```

2. z = (a − b) + c; (a,b,c,z → $s0,$s1,$s2,$s3)

```asm
sub $t0, $s0, $s1
add $s3, $t0, $s2
```

## 6. Immediate Operands and Register Zero (Slides 36–37)

An **immediate** is a numerical constant included in the instruction instead of a source register.

`addi destination, source, constant`

The immediate for addi is a signed 16-bit two's-complement value:

**−2¹⁵ ≤ immediate ≤ 2¹⁵ − 1 (−32768 to 32767).**

| C statement | MIPS code |
|---|---|
| a = a + 4; | `addi $s0, $s0, 4` |
| a = a - 4; | `addi $s0, $s0, -4` |

There is no basic subi instruction in the lecture's checklist; use addi with a negative constant when it fits.

### Register zero and pseudo-instructions

$zero (or $0) always holds 0.

Example: f = g; with f → $s0 and g → $s1.

```asm
add $s0, $s1, $zero   # real instruction
move $s0, $s1         # equivalent pseudo-instruction
```

A pseudo-instruction is a convenient assembly notation translated by the assembler into one or more real machine instructions.

## 7. Logical Operations (Slides 38–45)

Arithmetic treats a register as a number. Logical operations treat it as 32 raw bits, allowing operations on individual bits or groups of bits.

| Operation | C | Java | MIPS |
|---|---|---|---|
| Shift left | << | << | sll |
| Shift right | >> | >>, >>> | srl (logical) |
| Bitwise AND | & | & | and, andi |
| Bitwise OR | &#124; | &#124; | or, ori |
| Bitwise NOT | ~ | ~ | nor with $zero |
| Bitwise XOR | ^ | ^ | xor, xori |

Note: srl fills with zeros. It is not necessarily equivalent to signed right shift (Java >>; C signed-negative behavior depends on language version/implementation).

### 7.1 Logical shifts (Slides 39–40)

![Logical left and right shifts](assets/lecture-8/shifts.svg)

- `sll $t2, $s0, n`: shift left n positions, insert zeros on the right, discard bits leaving the word.
- `srl $t2, $s0, n`: shift right n positions, insert zeros on the left, discard bits leaving the word.
- Shift amount n is a 5-bit unsigned field: **0–31**.

Slide 39 example:

```text
$s0 = 0000 1000 0000 0000 0000 0000 0000 1001
sll $t2, $s0, 4
$t2 = 1000 0000 0000 0000 0000 0000 1001 0000
```

Equivalent mathematical operations (answer to slide 40):

- Left shift by n: multiply by 2ⁿ if no significant bits are lost (otherwise the result is modulo 2³²).
- Logical right shift by n: unsigned integer division by 2ⁿ, rounded down.
- Example: a = a × 8; → `sll $s0, $s0, 3` (8 = 2³).

The lecture notes that compilers can use shifts for suitable multiplication/division by powers of two. This equivalence needs care for negative signed values and overflow.

### 7.2 Bitwise AND and masking (Slides 41–42)

AND returns 1 only when both corresponding bits are 1.

```asm
and $t0, $t1, $t2   # $t0 = $t1 & $t2
```

| Input A | Input B | AND | OR | NOR | XOR |
|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 1 | 0 |
| 0 | 1 | 0 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 | 0 | 1 |
| 1 | 1 | 1 | 1 | 0 | 0 |

Slide 41 example: 0x00000D00 AND 0x00003C00 = 0x00000C00.

**AND mask:** 1 keeps the original bit, 0 clears it.

Completed exercise (slide 42): extract the lowest 12 bits of $t1.

```text
$t1  = 0000 1001 1100 0011 0101 1101 1001 1100
mask = 0000 0000 0000 0000 0000 1111 1111 1111
$t0  = 0000 0000 0000 0000 0000 1101 1001 1100
```

```asm
andi $t0, $t1, 0xFFF   # result = 0x00000D9C
```

General low-n-bit mask (derived rule): 2ⁿ − 1, for n between 1 and 32. Use andi only if the mask fits its 16-bit immediate.

### 7.3 Bitwise OR (Slide 43)

OR returns 1 if either corresponding bit is 1.

```asm
or  $t0, $t1, $t2
ori $t0, $t1, 0xFFF
```

**OR mask:** 1 forces a bit to 1, 0 keeps the original bit.

Slide 43 example: 0x09C35D9C OR 0x00000FFF = 0x09C35FFF.

![AND and OR masking example](assets/lecture-8/mask.svg)

### 7.4 Bitwise NOR and NOT (Slide 44)

NOR complements OR: A NOR B = ~(A OR B).

```asm
nor $t0, $t1, $t2
```

MIPS has no native NOT instruction in this checklist. Answer to the slide's question:

```asm
nor $t0, $t1, $zero   # $t0 = ~$t1
```

Because ~(A OR 0) = ~A.

### 7.5 Bitwise XOR (Slide 45)

XOR returns 1 when the corresponding bits are different.

```asm
xor $t0, $t1, $t2
```

XOR with 0 keeps a bit; XOR with 1 toggles it.

Can NOT be implemented with XOR? Yes: XOR with a register containing all 32 bits set to 1.

```asm
addi $t2, $zero, -1   # $t2 = 0xFFFFFFFF
xor  $t0, $t1, $t2    # $t0 = ~$t1
```

Do not use xori with 0xFFFF to invert a whole 32-bit word: it toggles only the lowest 16 bits because the immediate is zero-extended.

## 8. MIPS Basic Instructions Checklist (Slide 46)

| Operation | Register / shift instruction | Immediate version |
|---|---|---|
| Addition | `add $s0, $s1, $s2` | `addi $s0, $s1, C16` |
| Subtraction | `sub $s0, $s1, $s2` | addi with negative constant if representable |
| Shift left logical | `sll $s0, $s1, C5` | shift amount C5 |
| Shift right logical | `srl $s0, $s1, C5` | shift amount C5 |
| Bitwise AND | `and $s0, $s1, $s2` | `andi $s0, $s1, C16` |
| Bitwise OR | `or $s0, $s1, $s2` | `ori $s0, $s1, C16` |
| Bitwise NOR | `nor $s0, $s1, $s2` | — |
| Bitwise XOR | `xor $s0, $s1, $s2` | `xori $s0, $s1, C16` |

| Immediate field | Meaning |
|---|---|
| addi C16 | Signed 16-bit two's complement (−32768…32767); sign-extended |
| Logical C16 | 16-bit bit pattern (0x0000…0xFFFF); zero-extended |
| Shift C5 | 5-bit shift amount (0…31) |

Sign/zero-extension details clarify the immediate types shown on slide 46. Detailed instruction binary formats are outside the supplied lecture.

---

## Final Exam Quick Review

| Topic | Key rule |
|---|---|
| ISA | Hardware/software interface |
| Load-store | Load to registers, calculate, store to memory |
| Control flow | Changes next instruction; loops and selection |
| Address space | 2ᵏ addresses for k address bits |
| Alignment (4 bytes) | Address mod 4 = 0 |
| MIPS registers | 32 general-purpose registers |
| Arithmetic syntax | Destination first, then two sources |
| addi | −32768 to 32767 |
| $zero | Always 0 |
| move | Pseudo-instruction |
| sll / srl | Shift by 0–31, zero-fill |
| AND / andi | Mask: 1 keeps, 0 clears |
| OR / ori | Mask: 1 sets, 0 keeps |
| NOR + $zero | Bitwise NOT |
| XOR / xori | Mask: 1 toggles, 0 keeps |

**Common mistakes**
- Confusing abstract r0 in the walkthrough with actual MIPS $zero.
- Writing the destination last or reversing subtraction operands.
- Trying to put more than two source operands into add/sub.
- Using add with a literal instead of addi.
- Confusing byte addresses with word indices.
- Forgetting the signed immediate range or shift range.
- Using a logical right shift as signed division for negative numbers.
- Confusing bitwise AND/OR with high-level logical &&/||.
- Using xori 0xFFFF to invert all 32 bits.
- Counting pseudo-instructions as one real instruction without checking expansion.

> Source note: all topics in the 46 slides are covered, including the loop walkthrough, register table, open exercises and instruction checklist. Diagrams are redrawn from or based on the source. Answers to open questions and clarifying rules are identified as derived explanations. Detailed memory and branch syntax are deferred because the supplied lecture does not teach them.
