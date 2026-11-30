# Lecture 5: Combinational Circuits

> Computer Architecture — Final Exam Review  
> Source: Lec6_CombinationCircuits.pdf (37 slides)

## 1. Introduction (Slide 4)

| Circuit type | Memory | Output depends on |
|---|---|---|
| Combinational | No | Present inputs only |
| Sequential | Yes | Present inputs and current memory state |

A combinational circuit implements Boolean functions using logic gates or functional blocks.

## 2. Analysis Procedure (Slide 5)

Given a circuit:

1. Label its inputs and outputs.
2. Write Boolean functions at intermediate points and outputs.
3. Construct the truth table.
4. Identify the function of the circuit.

### Worked Example

Let P = A + B and Q = A' + B'.

- F1 = P · Q = (A + B) · (A' + B') = A ⊕ B.
- F2 = Q' = (A' + B')' = A · B.

| A | B | P | Q | F1 | F2 |
|---|---|---|---|---|---|
| 0 | 0 | 0 | 1 | 0 | 0 |
| 0 | 1 | 1 | 1 | 1 | 0 |
| 1 | 0 | 1 | 1 | 1 | 0 |
| 1 | 1 | 1 | 0 | 0 | 1 |

The circuit is a half adder: F1 is the sum and F2 is the carry.

## 3. Design Methods (Slide 6)

| Method | Description | Suitable for |
|---|---|---|
| Gate-level design | Build the circuit directly from logic gates | Small circuits |
| Block-level design | Combine existing functional blocks | More complex circuits |

Logic gates and functional blocks are available as integrated circuit (IC) chips.

Main design objectives:
- Reduce cost: fewer gates for small circuits, fewer IC packages for complex circuits.
- Increase speed.
- Keep the design simple by reusing functional blocks.

## 4. Gate-Level Design (Slides 7–13)

### 4.1 Design Procedure

1. State the problem.
2. Determine and label inputs and outputs.
3. Draw the truth table.
4. Obtain simplified Boolean functions using Boolean algebra or K-maps.
5. Draw the logic diagram.

### 4.2 Half Adder (HA)

![Half adder: sum and carry](assets/lecture-5/half-adder.svg)


A half adder adds two single bits X and Y. It has no carry-in. Its outputs are carry C and sum S.

| X | Y | C | S |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 0 |

**Carry:** C = X · Y.

**Sum:** S = X' · Y + X · Y' = X ⊕ Y.

Implementation: one AND gate and one XOR gate.

```text
X,Y ── XOR ── S (sum)
X,Y ── AND ── C (carry)
```

The two-bit result is CS, with C as the higher bit.

### 4.3 Full Adder (FA)

A half adder cannot accept a carry from a previous bit position. A full adder adds three bits: X, Y and Z (carry-in).

Outputs:
- S = sum bit.
- C = carry-out to the next position.

| X | Y | Z | C | S |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 0 | 1 |
| 0 | 1 | 0 | 0 | 1 |
| 0 | 1 | 1 | 1 | 0 |
| 1 | 0 | 0 | 0 | 1 |
| 1 | 0 | 1 | 1 | 0 |
| 1 | 1 | 0 | 1 | 0 |
| 1 | 1 | 1 | 1 | 1 |

C is 1 when at least two inputs are 1. S is 1 when an odd number of inputs are 1.

### 4.4 Full Adder Using K-maps (Slide 10)

Carry: C = Σm(3,5,6,7).

| X / YZ | 00 | 01 | 11 | 10 |
|---|---|---|---|---|
| 0 | 0 | 0 | 1 | 0 |
| 1 | 0 | 1 | 1 | 1 |

Groups: (6,7) → X · Y; (5,7) → X · Z; (3,7) → Y · Z.

**Minimal SOP: C = X · Y + X · Z + Y · Z.**

Sum: S = Σm(1,2,4,7).

| X / YZ | 00 | 01 | 11 | 10 |
|---|---|---|---|---|
| 0 | 0 | 1 | 0 | 1 |
| 1 | 1 | 0 | 1 | 0 |

No adjacent 1s can be grouped. The minimal SOP is:

**S = X' · Y' · Z + X' · Y · Z' + X · Y' · Z' + X · Y · Z.**

### 4.5 Alternative Full Adder Equations (Slide 11)

Carry:

C = X · Y + X · Z + Y · Z  
= X · Y + (X + Y) · Z  
= X · Y + ((X ⊕ Y) + X · Y) · Z  
= X · Y + (X ⊕ Y) · Z + X · Y · Z  
= **X · Y + (X ⊕ Y) · Z** (absorption).

Sum:

S = X' · (Y' · Z + Y · Z') + X · (Y' · Z' + Y · Z)  
= X' · (Y ⊕ Z) + X · (Y ⊕ Z)'  
= **X ⊕ (Y ⊕ Z) = (X ⊕ Y) ⊕ Z**.

XOR is associative.

### 4.6 Full Adder Using Two Half Adders (Slides 12–13)

![Full adder built from two half adders](assets/lecture-5/full-adder.svg)


| Block | Inputs | Sum output | Carry output |
|---|---|---|---|
| HA1 | X, Y | P = X ⊕ Y | G = X · Y |
| HA2 | P, Z | S = P ⊕ Z | H = P · Z |
| OR gate | G, H | C = G + H | — |

```text
X,Y ── HA1 ── P ── HA2 ── S
        │           ▲ │
        G           Z H
        │             │
        └──── OR ─────┘
               │
               C
```

A full adder uses two half adders and one OR gate (2 XOR, 2 AND and 1 OR).

## 5. Block-Level Design and Arithmetic Circuits (Slides 14–24)

### 5.1 Four-bit Parallel Adder (Slides 14–18)

![4-bit ripple-carry adder (bit 1 is LSB)](assets/lecture-5/ripple-adder.svg)


Inputs: two 4-bit numbers X4X3X2X1 and Y4Y3Y2Y1, plus initial carry C1.

Outputs: S4S3S2S1 and final carry C5.

- Nine inputs in total: 4 + 4 + 1.
- Five output bits are sufficient: 1111₂ + 1111₂ + 1₂ = 11111₂ (31).
- Direct gate-level design requires a truth table with 2⁹ = 512 rows, making simplification difficult.
- Instead, reuse four full adders, one per bit position.

For each position i (i=1 is the least significant bit):

- Cᵢ₊₁ = Xᵢ · Yᵢ + (Xᵢ ⊕ Yᵢ) · Cᵢ.
- Sᵢ = Xᵢ ⊕ Yᵢ ⊕ Cᵢ.
- As ordinary binary arithmetic, Xᵢ + Yᵢ + Cᵢ = 2 × Cᵢ₊₁ + Sᵢ.

The carry-out of each FA becomes the carry-in of the next FA.

```text
       X1,Y1      X2,Y2      X3,Y3      X4,Y4
         ↓          ↓          ↓          ↓
C1 ──→ [FA1]─C2─→ [FA2]─C3─→ [FA3]─C4─→ [FA4] ──→ C5
         ↓          ↓          ↓          ↓
         S1         S2         S3         S4
```

The circuit is called a **parallel adder** because all operand bits are presented simultaneously. It is also called a **ripple-carry adder** because the carry propagates from one stage to the next.

### 5.2 Worked Addition (Slide 16)

Add 1010₂ + 1111₂ with C1 = 0.

| Bit i (LSB first) | Xᵢ | Yᵢ | Cᵢ | Sᵢ | Cᵢ₊₁ |
|---|---|---|---|---|---|
| 1 | 0 | 1 | 0 | 1 | 0 |
| 2 | 1 | 1 | 0 | 0 | 1 |
| 3 | 0 | 1 | 1 | 0 | 1 |
| 4 | 1 | 1 | 1 | 1 | 1 |

Result: C5S4S3S2S1 = **11001₂** (25).

Another example (slide 15): 0101₂ + 1101₂ + 1 = 10011₂ (19).

### 5.3 Sixteen-bit Parallel Adder (Slides 19, 24)

A larger adder can be built by cascading smaller adders. Four 4-bit adders form a 16-bit adder.

| Block | Operand bit positions | Carry-in | Carry-out | Sum outputs |
|---|---|---|---|---|
| 1 | 1–4 | C1 | C5 | S1–S4 |
| 2 | 5–8 | C5 | C9 | S5–S8 |
| 3 | 9–12 | C9 | C13 | S9–S12 |
| 4 | 13–16 | C13 | C17 | S13–S16 |

```text
C1 → [4-bit adder] → C5 → [4-bit adder] → C9
   → [4-bit adder] → C13 → [4-bit adder] → C17
```

The complete unsigned output has 17 bits, including C17.

### 5.4 General Block-Level Method (Slide 20)

- Decompose a complex problem recursively into smaller subproblems.
- Use algorithms or equations to connect the smaller circuit blocks.
- Reuse known blocks until the problem is solved.

The lecture names a 16-bit parallel adder and an adder-cum-subtractor as examples. The supplied slides do not give the detailed adder-subtractor circuit.

### 5.5 Revision: Alternative Half Adder Implementations (Slide 21)

Carry is always C = x · y. The sum may be implemented using any equivalent expression:

| Form | Sum expression |
|---|---|
| SOP | x · y' + x' · y |
| POS | (x + y) · (x' + y') |
| Complement of equality | (C + x' · y')' |
| XOR | x ⊕ y |

The XOR implementation requires only one XOR for S and one AND for C. Slide 22 repeats the full-adder SOP and two-half-adder implementations from Section 4.

### 5.6 Serial vs. Parallel Addition (Slide 23)

| Method | Full adders required for n bits | Operation |
|---|---:|---|
| Serial | 1 | Reuses one FA to process bits in sequence |
| Parallel | n | Provides one FA per bit; operand bits arrive together |

Example from slide 23: augend A = 1011₂, addend B = 0011₂, initial carry = 0.

| Bit i | Aᵢ | Bᵢ | Cᵢ | Sᵢ | Cᵢ₊₁ |
|---|---|---|---|---|---|
| 1 | 1 | 1 | 0 | 0 | 1 |
| 2 | 1 | 1 | 1 | 1 | 1 |
| 3 | 0 | 0 | 1 | 1 | 0 |
| 4 | 1 | 0 | 0 | 1 | 0 |

Result = 1110₂ (14), final carry = 0.

## 6. Circuit Delays (Slides 25–29)

A gate needs time to produce a stable output after its inputs become stable.

### 6.1 Basic Delay Rule

If a gate has delay t and its inputs become stable at times t1, t2, ..., tn:

**Output stable time = max(t1, t2, ..., tn) + t.**

Apply this rule to every gate, in signal-flow order, to calculate the delay of a circuit. Under this model, the longest relevant path determines the overall delay.

### 6.2 Full Adder Delay (Slides 26, 28)

Assume every AND, OR and XOR gate has the same delay t. Operand inputs Xᵢ and Yᵢ are stable at time 0; carry input Cᵢ is stable at time mt.

| Signal | Expression | Stable time |
|---|---|---|
| Pᵢ | Xᵢ ⊕ Yᵢ | t |
| Gᵢ | Xᵢ · Yᵢ | t |
| Sᵢ | Pᵢ ⊕ Cᵢ | max(t, mt) + t |
| Hᵢ | Pᵢ · Cᵢ | max(t, mt) + t |
| Cᵢ₊₁ | Gᵢ + Hᵢ | max(t, mt) + 2t |

If all three inputs are stable at time 0 (m = 0):
- Sum delay = 2t.
- Carry-out delay = 3t.

### 6.3 Four-bit Ripple-Carry Delay (Slides 27–29)

![Ripple-carry delay with equal gate delay t](assets/lecture-5/delay.svg)


All operand bits and C1 are stable at time 0.

| FA stage i | Carry-in stable time | Sum stable time | Carry-out stable time |
|---|---|---|---|
| 1 | 0 | 2t | 3t |
| 2 | 3t | 4t | 5t |
| 3 | 5t | 6t | 7t |
| 4 | 7t | 8t | 9t |

Maximum delay = **9t** (the final carry C5).

### 6.4 General n-bit Ripple-Carry Adder (Completed Slide 29)

Under the same equal-gate-delay assumptions, with inputs stable at time 0 and n ≥ 1:

- Last sum: **T(Sₙ) = 2nt**.
- Final carry: **T(Cₙ₊₁) = (2n + 1)t**.
- Maximum delay including carry-out: **Tmax = (2n + 1)t**.

The first FA needs 3t to produce its carry. Each subsequent FA adds 2t to the carry delay.

Example: a 16-bit ripple-carry adder has a last-sum delay of 32t and a final carry delay of 33t.

The propagation delay grows linearly with the number of bits.

## 7. Faster Circuits (Slide 30)

| Approach | Advantage | Disadvantage |
|---|---|---|
| Faster technology | Reduces individual gate delays | Higher cost, power demand, lower integration; physical limits |
| Two-level SOP/POS design | Reduces logic depth | Complex for large circuits; gates may need many inputs |
| Look-ahead techniques | Reduces waiting for carries | Additional hardware and design costs |

## 8. Look-Ahead Carry Adder (Slides 31–35)

A ripple-carry adder must wait for carries to pass through earlier full adders. A look-ahead carry adder (CLA) expands the carry equations so that carries can be computed in parallel.

### 8.1 Carry Generate and Propagate

For bit i, define:

- **Pᵢ = Xᵢ ⊕ Yᵢ** (carry propagate).
- **Gᵢ = Xᵢ · Yᵢ** (carry generate).

Then:

- **Sᵢ = Pᵢ ⊕ Cᵢ**.
- **Cᵢ₊₁ = Gᵢ + Pᵢ · Cᵢ**.

| Xᵢ | Yᵢ | Pᵢ | Gᵢ | Carry-out |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 (kill carry) |
| 0 | 1 | 1 | 0 | Cᵢ (propagate carry) |
| 1 | 0 | 1 | 0 | Cᵢ (propagate carry) |
| 1 | 1 | 0 | 1 | 1 (generate carry) |

### 8.2 Nested Carry Equations (Ripple-Carry)

- Cᵢ₊₁ = Gᵢ + Pᵢ · Cᵢ
- Cᵢ₊₂ = Gᵢ₊₁ + Pᵢ₊₁ · Cᵢ₊₁
- Cᵢ₊₃ = Gᵢ₊₂ + Pᵢ₊₂ · Cᵢ₊₂
- Cᵢ₊₄ = Gᵢ₊₃ + Pᵢ₊₃ · Cᵢ₊₃

Each carry depends on the previous carry, causing multiple levels of logic and propagation delay.

### 8.3 Expanding (Flattening) the Equations

Example (slide 33):

Cᵢ₊₂ = Gᵢ₊₁ + Pᵢ₊₁ · Cᵢ₊₁  
= Gᵢ₊₁ + Pᵢ₊₁ · (Gᵢ + Pᵢ · Cᵢ)  
= **Gᵢ₊₁ + Pᵢ₊₁ · Gᵢ + Pᵢ₊₁ · Pᵢ · Cᵢ**.

For a 4-bit CLA, set i = 1. The four expanded carry equations are:

```text
C2 = G1 + P1·C1

C3 = G2 + P2·G1 + P2·P1·C1

C4 = G3 + P3·G2 + P3·P2·G1
     + P3·P2·P1·C1

C5 = G4 + P4·G3 + P4·P3·G2
     + P4·P3·P2·G1 + P4·P3·P2·P1·C1
```

Sum equations:

S1 = P1 ⊕ C1; S2 = P2 ⊕ C2; S3 = P3 ⊕ C3; S4 = P4 ⊕ C4.

All expanded carry equations are two-level SOP expressions in generate signals, propagate signals and the initial carry C1. Each higher carry equation contains more product terms.

### 8.4 Circuit Implementation (Slide 35)

![Carry look-ahead: calculate carries in parallel](assets/lecture-5/lookahead.svg)


```text
Xᵢ,Yᵢ → Generate Gᵢ (AND), Propagate Pᵢ (XOR)
                       ↓
                 AND–OR look-ahead logic ← C1
                       ↓
                   C2,C3,C4,C5
                       ↓
               XOR with corresponding Pᵢ
                       ↓
                   S1,S2,S3,S4
```

The AND–OR network calculates all carries directly without waiting for previous carry outputs.

### 8.5 Ripple-Carry vs. Look-Ahead

| Feature | Ripple-carry adder | Look-ahead carry adder |
|---|---|---|
| Carry calculation | Sequential propagation | Parallel expanded logic |
| Delay | Increases linearly with n | Reduced carry depth |
| Hardware | Simpler, reusable FAs | More gates and wider fan-in |
| Trade-off | Lower complexity | Higher speed at additional cost |

**Derived timing example (not an explicit slide result):** If all gates have delay t, inputs are stable at 0, and all required multi-input AND/OR gates are available, a 4-bit CLA has P/G ready at t, carries ready by 3t, and all sums ready by 4t. The comparable ripple-carry circuit has a maximum delay of 9t. Real gate delays can vary with fan-in and technology.

## 9. Appendix: Code Converters (Slide 37)

A **code converter** is a circuit that translates an input code into its equivalent output code.

```text
Input code → Code converter → Output code
```

Example named in the lecture: BCD to Excess-3 converter.

- Input: BCD code.
- Output: Excess-3 code.

The supplied appendix introduces the conversion only; it does not contain a truth table or a gate-level implementation.

---

## Final Exam Quick Review

| Topic | Key formula / rule |
|---|---|
| Combinational circuit | Output depends only on present inputs |
| Sequential circuit | Output depends on present inputs and state |
| Gate-level design | Problem → inputs/outputs → truth table → simplify → circuit |
| Half adder carry | C = X · Y |
| Half adder sum | S = X ⊕ Y |
| Full adder carry (SOP) | C = X · Y + X · Z + Y · Z |
| Full adder carry (alternative) | C = X · Y + (X ⊕ Y) · Z |
| Full adder sum | S = X ⊕ Y ⊕ Z |
| Full adder construction | Two half adders + OR |
| n-bit parallel adder | n full adders; 2n + 1 input bits with carry-in |
| Truth table size | 2ⁿ rows for n input variables |
| Gate stable time | max(input stable times) + gate delay |
| FA sum time | max(t, mt) + t |
| FA carry time | max(t, mt) + 2t |
| n-bit ripple last-sum delay | 2nt |
| n-bit ripple final-carry delay | (2n + 1)t |
| Propagate | Pᵢ = Xᵢ ⊕ Yᵢ |
| Generate | Gᵢ = Xᵢ · Yᵢ |
| Carry recurrence | Cᵢ₊₁ = Gᵢ + Pᵢ · Cᵢ |
| Sum recurrence | Sᵢ = Pᵢ ⊕ Cᵢ |
| CLA | Expand carry equations into two-level SOP |
| Code converter | Input code → equivalent output code |

**Common mistakes**
- Confusing combinational and sequential circuits.
- Using a half adder for a position that needs a carry-in.
- Confusing XOR with OR in sum and propagate equations.
- Reversing bit order: bit 1 is the LSB in this lecture.
- Assuming parallel operand inputs mean carries are generated simultaneously in a ripple-carry adder.
- Adding all gate delays rather than following the longest signal path.
- Forgetting the first FA's 3t carry delay and later stages' 2t increments.
- Confusing carry-out with signed overflow (see Lecture 1).
- Omitting product terms when expanding look-ahead equations.
- Applying ideal timing formulas when gate delays or fan-in assumptions are different.

> Source note: all eight main topics and the supplied appendix are covered. The blank K-map answers and general ripple-carry delay formulas have been completed from the lecture. The CLA timing comparison is explicitly marked as a derived example. The adder-subtractor and detailed code-converter design are not supplied in the PDF.
