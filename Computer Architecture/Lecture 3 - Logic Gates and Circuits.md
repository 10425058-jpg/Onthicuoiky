# Lecture 3: Logic Gates and Circuits

> Computer Architecture — Final Exam Review  
> Source: Lec4_Logic Gate and Circuits.pdf (23 slides)

## 1. Logic Gates and Symbols (Slides 4–7)

![Seven common logic gates](assets/lecture-3/logic-symbols.svg)


A logic gate performs a Boolean operation on one or more binary inputs and produces a binary output (0 or 1).

| Gate | Boolean expression | Output is 1 when... | Symbol description |
|---|---|---|---|
| NOT (Inverter) | A' | A = 0 | Triangle with an output bubble |
| AND | A · B | Both inputs are 1 | Flat input side, rounded output side |
| OR | A + B | At least one input is 1 | Curved input side, pointed output side |
| NAND | (A · B)' | At least one input is 0 | AND with an output bubble |
| NOR | (A + B)' | Both inputs are 0 | OR with an output bubble |
| XOR (Exclusive OR) | A ⊕ B | Inputs are different | OR with an extra curved input line |
| XNOR (Exclusive NOR) | (A ⊕ B)' or A ⊙ B | Inputs are equal | XOR with an output bubble |

A small circle (bubble) represents inversion (NOT). An input bubble complements the input; an output bubble complements the output.

### Complete Truth Tables

| A | B | AND | OR | NAND | NOR | XOR | XNOR |
|---|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 1 | 1 | 0 | 1 |
| 0 | 1 | 0 | 1 | 1 | 0 | 1 | 0 |
| 1 | 0 | 0 | 1 | 1 | 0 | 1 | 0 |
| 1 | 1 | 1 | 1 | 0 | 0 | 0 | 1 |

| A | NOT (A') |
|---|---|
| 0 | 1 |
| 1 | 0 |

### Equivalent Gate Forms

Using De Morgan's theorem:

- NAND = negative-OR: (A · B)' = A' + B'. An OR gate with both inputs inverted is equivalent to NAND.
- NOR = negative-AND: (A + B)' = A' · B'. An AND gate with both inputs inverted is equivalent to NOR.

Useful expressions derived from the XOR/XNOR truth tables:

- A ⊕ B = A' · B + A · B'.
- A ⊙ B = A · B + A' · B'.
- XNOR = NOT XOR.

## 2. Drawing Logic Circuits (Slides 8–9)

**Fan-in** is the number of inputs of a gate. A gate may have more than two inputs (e.g., a 3-input AND gate).

To implement a Boolean expression:
1. Identify complemented literals; use NOT gates if they are not already available.
2. Build the inner operations and product/sum terms.
3. Connect their outputs to the final gate.

Every gate input must be connected in a working circuit.

### Example 1: F1 = x · y · z'

- Invert z to obtain z'.
- Connect x, y and z' to a 3-input AND gate.

```text
x ──────────┐
y ──────────┼─ AND ── F1
z ── NOT ───┘
```

### Example 2: F2 = x + y' · z

- NOT(y) → y'.
- AND(y', z) → P = y' · z.
- OR(x, P) → F2.

### Example 3: F3 = x · y' + x' · z

- NOT(x) → x'; NOT(y) → y'.
- AND(x, y') → P1.
- AND(x', z) → P2.
- OR(P1, P2) → F3.

If complemented literals such as x' and y' are already available, separate NOT gates are not required.

## 3. Analysing Logic Circuits (Slide 10)

To obtain a Boolean expression from a circuit, follow the signal path from inputs to output. Write the expression at each gate output, then substitute intermediate expressions.

### Completed slide 10 exercise

The circuit has NOT gates on A and B, followed by AND, OR with C, and a final NOT gate.

```text
A ── NOT ──┐
           AND ──┐
B ── NOT ──┘     OR ── NOT ── F4
C ───────────────┘
```

- First outputs: A', B'.
- AND output: P = A' · B'.
- OR output: Q = A' · B' + C.
- Final NOT output: **F4 = (A' · B' + C)'**.

Using De Morgan's theorem:

F4 = (A + B) · C'.

## 4. Universal Gates (Slides 11–13)

![Universal gates: implement NOT, AND and OR](assets/lecture-3/universal.svg)


A **complete set of logic** is a set of gates that can implement any Boolean function.

- AND, OR and NOT together form a complete set.
- NAND alone forms a complete set.
- NOR alone forms a complete set.
- Therefore, NAND and NOR are called universal gates.

Other gates are useful because of their specific functions (e.g., XOR for parity generation), economy, or self-sufficiency.

### 4.1 NAND-only Implementation

Proof: build NOT, AND and OR using NAND gates only.

| Desired gate | NAND-only connections | Boolean proof |
|---|---|---|
| NOT | NAND(x, x) | (x · x)' = x' |
| AND | T = NAND(x,y); NAND(T,T) | ((x · y)')' = x · y |
| OR | P = NAND(x,x); Q = NAND(y,y); NAND(P,Q) | (x' · y')' = x + y |

| Gate to implement | Number of 2-input NAND gates |
|---|---:|
| NOT | 1 |
| AND | 2 |
| OR | 3 |

### 4.2 NOR-only Implementation

Proof: build NOT, AND and OR using NOR gates only.

| Desired gate | NOR-only connections | Boolean proof |
|---|---|---|
| NOT | NOR(x,x) | (x + x)' = x' |
| AND | P = NOR(x,x); Q = NOR(y,y); NOR(P,Q) | (x' + y')' = x · y |
| OR | T = NOR(x,y); NOR(T,T) | ((x + y)')' = x + y |

| Gate to implement | Number of 2-input NOR gates |
|---|---:|
| NOT | 1 |
| AND | 3 |
| OR | 2 |

These proofs use idempotency (x · x = x, x + x = x), involution ((x')' = x), and De Morgan's theorem.

## 5. SOP and NAND Circuits (Slides 14–15)

![SOP: equivalent AND–OR and NAND–NAND circuits](assets/lecture-3/nand-sop.svg)


A **Sum-of-Products (SOP)** expression is an OR of product terms.

It can be implemented using:
- A two-level AND–OR circuit.
- A two-level NAND–NAND circuit.

Example from the lecture:

**F = A · B + C' · D + E**

### 5.1 AND–OR Implementation

- Input inversion: generate C'.
- Level 1: AND(A,B) and AND(C',D).
- Level 2: OR the two product terms and E.

```text
A,B ───── AND ──┐
C',D ──── AND ──┼─ OR ── F
E ──────────────┘
```

### 5.2 NAND–NAND Implementation

Apply double negation and De Morgan's theorem:

F = ((A · B)' · (C' · D)' · E')'.

Define:
- P = NAND(A,B) = (A · B)'.
- Q = NAND(C',D) = (C' · D)'.
- R = E' = NAND(E,E).
- F = NAND(P,Q,R).

Generate C' using NAND(C,C) if it is not already available.

```text
A,B ───── NAND ──┐
C',D ──── NAND ──┼─ NAND ── F
E ─────── NOT ───┘
```

The last NAND restores the original SOP output. A single-literal term such as E must also be inverted before the final NAND.

**General rule:** For F = P1 + P2 + ... + Pn, F = (P1' · P2' · ... · Pn')'.

## 6. POS and NOR Circuits (Slides 16–17)

![POS: equivalent OR–AND and NOR–NOR circuits](assets/lecture-3/nor-pos.svg)


A **Product-of-Sums (POS)** expression is an AND of sum terms.

It can be implemented using:
- A two-level OR–AND circuit.
- A two-level NOR–NOR circuit.

Example from the lecture:

**G = (A + B) · (C' + D) · E**

### 6.1 OR–AND Implementation

- Input inversion: generate C'.
- Level 1: OR(A,B) and OR(C',D).
- Level 2: AND the two sum terms and E.

```text
A,B ───── OR ──┐
C',D ──── OR ──┼─ AND ── G
E ─────────────┘
```

### 6.2 NOR–NOR Implementation

Apply double negation and De Morgan's theorem:

G = ((A + B)' + (C' + D)' + E')'.

Define:
- P = NOR(A,B) = (A + B)'.
- Q = NOR(C',D) = (C' + D)'.
- R = E' = NOR(E,E).
- G = NOR(P,Q,R).

Generate C' using NOR(C,C) if it is not already available.

```text
A,B ───── NOR ──┐
C',D ──── NOR ──┼─ NOR ── G
E ─────── NOT ──┘
```

A single-literal factor such as E must be inverted before the final NOR. Slide 17 shows this conversion by adding inversion bubbles and applying De Morgan's theorem.

**General rule:** For G = S1 · S2 · ... · Sn, G = (S1' + S2' + ... + Sn')'.

### 6.3 Comparison

| Expression | Standard two-level circuit | Universal-gate equivalent |
|---|---|---|
| SOP | AND → OR | NAND → NAND |
| POS | OR → AND | NOR → NOR |

The two-level description refers to the main product/sum stage and final combining stage. Input inverters may be needed in addition. These examples assume gates with the required fan-in are available.

## 7. Programmable Logic Array (PLA) (Slides 19–21)

![PLA: two programmable logic planes](assets/lecture-3/pla.svg)


A **Programmable Logic Array (PLA)** is a programmable integrated circuit that implements SOP expressions and supports multiple outputs.

It has two stages (planes):

| Stage | Function |
|---|---|
| AND plane | Generates product terms from input literals |
| OR plane | Combines selected product terms to produce each output |

```text
Inputs and complemented inputs
               ↓
      Programmable AND plane
               ↓
          Product terms
               ↓
       Programmable OR plane
               ↓
        One or more outputs
```

Connections in the planes can be programmed (described as being “burned” in the lecture). Product terms can be shared among multiple outputs.

### 7.1 PLA Example (Slide 20)

| A | B | C | D | E | F |
|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 | 0 | 0 |
| 0 | 1 | 0 | 1 | 0 | 0 |
| 0 | 1 | 1 | 1 | 1 | 0 |
| 1 | 0 | 0 | 1 | 0 | 0 |
| 1 | 0 | 1 | 1 | 1 | 0 |
| 1 | 1 | 0 | 1 | 1 | 0 |
| 1 | 1 | 1 | 1 | 0 | 1 |

Read each output column and select rows where the output is 1 (canonical SOP):

- D = Σm(1,2,3,4,5,6,7).
- E = Σm(3,5,6).
- F = Σm(7).

The AND plane generates seven shared minterms. The OR plane selects them as follows:

| Product term | Expression | D | E | F |
|---|---|---|---|---|
| m1 | A' · B' · C | ✓ | — | — |
| m2 | A' · B · C' | ✓ | — | — |
| m3 | A' · B · C | ✓ | ✓ | — |
| m4 | A · B' · C' | ✓ | — | — |
| m5 | A · B' · C | ✓ | ✓ | — |
| m6 | A · B · C' | ✓ | ✓ | — |
| m7 | A · B · C | ✓ | — | ✓ |

Therefore:

- D = m1 + m2 + m3 + m4 + m5 + m6 + m7 = A + B + C.
- E = A' · B · C + A · B' · C + A · B · C'.
- F = A · B · C.

The example circuit implements D with seven selected product terms, E with three, and F with one (which may be connected directly). m0 is not needed.

### 7.2 Reading a Simplified PLA Diagram (Slide 21)

- The upper AND plane shows normal and complemented input lines.
- Each product-term line selects input literals at marked junctions.
- The lower OR plane selects which product terms feed each output.
- A dot marks a connection; an unmarked crossing does not.
- A shared product term can connect to more than one output.

The table above translates the connections in the slide 21 diagram into Boolean expressions.

## 8. Read Only Memory (ROM) (Slide 22)

![ROM: fully decoded addresses](assets/lecture-3/rom.svg)


ROM is similar to a PLA:
- A set of inputs called **addresses**.
- A set of outputs.
- A programmable mapping between inputs and outputs.

ROM is **fully decoded**: every input combination has a decoded address, so any mapping within its input/output dimensions can be implemented.

| Feature | PLA | ROM |
|---|---|---|
| Input | Boolean variables | Addresses |
| Mapping | Programmable | Stored/programmed |
| Product terms | Selected terms; limited by available hardware | Fully decoded input combinations |
| Limitation | May lack enough product terms for a given mapping | Can implement any mapping within its dimensions |

## 9. Integrated Circuit (IC) Chip (Slide 23)

An integrated circuit contains electronic circuits, including logic gates, in a single chip.

Example: **74LS00 — Quad NAND gates**.

The slide shows a 14-pin package with four independent two-input NAND gates.

| Gate | Input pins | Output pin |
|---|---|---|
| 1 | 1, 2 | 3 |
| 2 | 4, 5 | 6 |
| 3 | 9, 10 | 8 |
| 4 | 12, 13 | 11 |

- Pin 14: Vcc = 5 V (power supply).
- Pin 7: GND (ground).
- Quad means four gates in one chip.

Each gate performs Y = (A · B)'.

---

## Final Exam Quick Review

| Topic | Key rule |
|---|---|
| NOT | Reverse input |
| AND | 1 when all inputs are 1 |
| OR | 1 when at least one input is 1 |
| NAND | NOT AND |
| NOR | NOT OR |
| XOR (two inputs) | 1 when inputs differ |
| XNOR (two inputs) | 1 when inputs match |
| Fan-in | Number of gate inputs |
| Output bubble | Complement gate output |
| Circuit drawing | Expression → gates |
| Circuit analysis | Gates → expression |
| Complete set | AND/OR/NOT, NAND alone, NOR alone |
| NAND inverter | NAND(x,x) = x' |
| NOR inverter | NOR(x,x) = x' |
| SOP | AND–OR or NAND–NAND |
| POS | OR–AND or NOR–NOR |
| PLA | Programmable AND plane → programmable OR plane |
| ROM | Fully decoded addresses and output mapping |
| 74LS00 | Four 2-input NAND gates; 14 pins |

**Common mistakes**
- Confusing XOR with OR or XNOR with NOR.
- Ignoring inversion bubbles.
- Leaving gate inputs unconnected.
- Forgetting input inversions when drawing circuits.
- Confusing NAND–NAND (SOP) with NOR–NOR (POS).
- Forgetting to invert single-literal terms in universal-gate conversions.
- Reading an unmarked wire crossing as a connection in a PLA diagram.
- Confusing the limited number of PLA product terms with the fully decoded ROM.

> Source note: all lecture topics and the appendix are covered. Blank truth tables and the circuit-analysis exercise are completed using the slide diagrams. The equivalent XOR/XNOR formulas, gate counts and PLA expressions are derived from the lecture's rules.
