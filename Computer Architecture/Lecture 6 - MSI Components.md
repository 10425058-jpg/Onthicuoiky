# Lecture 6: MSI Components

> Computer Architecture — Final Exam Review  
> Source: Lec7_MSI.pdf (49 slides)  
> MSI: Middle Scale Integration (lecture terminology; also commonly called Medium-Scale Integration).

## 1. Introduction (Slides 4–5)

![Four fundamental MSI components](assets/lecture-6/msi-overview.svg)


MSI components provide useful functional blocks for building larger digital circuits.

| Component | Inputs | Outputs | Main function |
|---|---|---|---|
| Decoder | n code bits | Up to 2ⁿ lines | Identify the entity represented by a code |
| Encoder | Up to 2ⁿ lines | n code bits | Encode the selected input line |
| Demultiplexer (DEMUX) | 1 data input, n select bits | Up to 2ⁿ data lines | Send data to a selected output |
| Multiplexer (MUX) | 2ⁿ data inputs, n select bits | 1 data line | Select one data input |

The datapath diagram on slide 4 shows why these blocks matter: a processor uses multiplexers to select the next PC, register destination, ALU operand and register write-back value.

## 2. Decoders (Slides 6–12)

A decoder converts an n-bit binary code into a selection of up to 2ⁿ output lines. In a full active-high decoder, exactly one output is 1 for each input code.

### 2.1 Two-to-Four (2×4) Decoder

![2 × 4 decoder: example input XY = 10](assets/lecture-6/decoder-selection.svg)


Example: a 2-bit code selects one of four light bulbs.

| X | Y | F0 | F1 | F2 | F3 |
|---|---|---|---|---|---|
| 0 | 0 | 1 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 | 0 | 0 |
| 1 | 0 | 0 | 0 | 1 | 0 |
| 1 | 1 | 0 | 0 | 0 | 1 |

- F0 = X' · Y'
- F1 = X' · Y
- F2 = X · Y'
- F3 = X · Y

Each output is a minterm. Implementation: two NOT gates and four 2-input AND gates.

### 2.2 Three-to-Eight (3×8) Decoder

| xyz | Active output | Boolean expression |
|---|---|---|
| 000 | F0 | x' · y' · z' |
| 001 | F1 | x' · y' · z |
| 010 | F2 | x' · y · z' |
| 011 | F3 | x' · y · z |
| 100 | F4 | x · y' · z' |
| 101 | F5 | x · y' · z |
| 110 | F6 | x · y · z' |
| 111 | F7 | x · y · z |

All other outputs are 0. The circuit on slide 9 uses three inverters and eight 3-input AND gates.

General rule: an n-to-2ⁿ decoder generates all 2ⁿ minterms of n variables.

### 2.3 Implementing Boolean Functions with Decoders

A decoder generates minterms; an OR gate combines the minterms required by a function.

For F = Σm(i,j,k), connect decoder outputs i,j,k to an OR gate.

Any combinational circuit with n inputs and m outputs can be implemented using one n-to-2ⁿ decoder and one OR function per output. This is especially useful when several outputs share minterms and each function uses relatively few minterms.

**Example: Full Adder**

| x | y | z | C | S |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 0 | 1 |
| 0 | 1 | 0 | 0 | 1 |
| 0 | 1 | 1 | 1 | 0 |
| 1 | 0 | 0 | 0 | 1 |
| 1 | 0 | 1 | 1 | 0 |
| 1 | 1 | 0 | 1 | 0 |
| 1 | 1 | 1 | 1 | 1 |

- S = Σm(1,2,4,7) = F1 + F2 + F4 + F7.
- C = Σm(3,5,6,7) = F3 + F5 + F6 + F7.

Use one 3×8 decoder and two OR gates. Output F7 is shared by both OR gates.

## 3. Encoders (Slides 13–16)

An encoder reverses the operation of a decoder. A normal encoder assumes exactly one input line is 1 (one-hot input). It produces the binary code of that line.

An encoder has up to 2ⁿ inputs and n outputs. It can be implemented with OR gates.

### 3.1 Four-to-Two Encoder

![4 : 2 encoder: one-hot input F3 = 1](assets/lecture-6/encoder-selection.svg)


| F0 | F1 | F2 | F3 | D1 | D0 |
|---|---|---|---|---|---|
| 1 | 0 | 0 | 0 | 0 | 0 |
| 0 | 1 | 0 | 0 | 0 | 1 |
| 0 | 0 | 1 | 0 | 1 | 0 |
| 0 | 0 | 0 | 1 | 1 | 1 |

All other 12 input combinations (no active input or multiple active inputs) are unspecified: outputs are don't-cares X in the lecture's truth table.

Simplified equations:
- D0 = F1 + F3.
- D1 = F2 + F3.

### 3.2 Octal-to-Binary (8-to-3) Encoder

| Active input (all others 0) | x y z |
|---|---|
| D0 | 000 |
| D1 | 001 |
| D2 | 010 |
| D3 | 011 |
| D4 | 100 |
| D5 | 101 |
| D6 | 110 |
| D7 | 111 |

- x = D4 + D5 + D6 + D7.
- y = D2 + D3 + D6 + D7.
- z = D1 + D3 + D5 + D7.

Implementation: three 4-input OR gates.

If more than one input can be active, a priority encoder is needed.

## 4. Demultiplexers (Slides 17–18)

A DEMUX routes a single data input D to one selected output. With n select bits, there can be 2ⁿ outputs.

### 4.1 One-to-Four DEMUX

| S1 | S0 | Y0 | Y1 | Y2 | Y3 |
|---|---|---|---|---|---|
| 0 | 0 | D | 0 | 0 | 0 |
| 0 | 1 | 0 | D | 0 | 0 |
| 1 | 0 | 0 | 0 | D | 0 |
| 1 | 1 | 0 | 0 | 0 | D |

- Y0 = D · S1' · S0'
- Y1 = D · S1' · S0
- Y2 = D · S1 · S0'
- Y3 = D · S1 · S0

If D = 0, every output is 0. If D = 1, exactly the selected output is 1.

### 4.2 DEMUX as a Decoder with Enable

A DEMUX is equivalent to an active-high decoder with active-high enable:

- Connect S1 and S0 to the decoder's code inputs.
- Connect data D to enable E.
- Decoder outputs become Y0–Y3, as given above (completed slide 18).

General equation: Yᵢ = D · mᵢ(S).

## 5. Multiplexers (Slides 19–25)

A MUX (data selector) selects one of 2ⁿ data inputs using n selection lines and sends it to one output.

### 5.1 Four-to-One MUX

| S1 | S0 | Y |
|---|---|---|
| 0 | 0 | I0 |
| 0 | 1 | I1 |
| 1 | 0 | I2 |
| 1 | 1 | I3 |

**Y = I0 · S1' · S0' + I1 · S1' · S0 + I2 · S1 · S0' + I3 · S1 · S0.**

General equation: Y = Σ (Iᵢ · mᵢ(S)), for i = 0 to 2ⁿ − 1.

Implementation (slide 22):
1. Decode S1,S0 using a 2×4 decoder.
2. AND each decoder output with its corresponding data input.
3. OR the four product terms.

An equivalent direct implementation uses two NOT gates, four 3-input AND gates and one 4-input OR gate.

For reference, a 2:1 MUX follows the same rule: Y = S' · I0 + S · I1.

### 5.2 Communication Application (Slide 23)

![MUX and DEMUX share one communication line](assets/lecture-6/mux-demux-link.svg)


```text
Multiple sources → MUX → Shared communication line → DEMUX → Multiple destinations
                   ↑                                   ↑
               Source select                     Destination select
```

Multiple devices can share one communication line. At a given time, one selected source and one selected destination use the line.

### 5.3 Implementing Boolean Functions with a MUX

A 2ⁿ:1 MUX can implement a Boolean function of n variables.

1. Express the function in sum-of-minterms form.
2. Connect all n variables to selection lines in the correct order.
3. Set data input Iᵢ = 1 if mᵢ belongs to the function, otherwise set it to 0.

Example from slides 24–25:

F(A,B,C) = A' · B' · C + A' · B · C + A · B' · C + A · B · C'  
= Σm(1,3,5,6).

Use an 8:1 MUX with S2=A, S1=B, S0=C.

| Data input | I0 | I1 | I2 | I3 | I4 | I5 | I6 | I7 |
|---|---|---|---|---|---|---|---|---|
| Value | 0 | 1 | 0 | 1 | 0 | 1 | 1 | 0 |

Because Y = m0 · I0 + ... + m7 · I7, the output becomes m1 + m3 + m5 + m6.

## 6. Introduction to Sequential Circuits (Slides 26–28)

Unlike combinational circuits, sequential circuits store a current state.

```text
Input + Current state → Combinational logic → Next value → Register → Current state
                           ↑                                  │
                           └────────── Feedback ───────────────┘
```

Next value = f(Input, Current state).

A register changes its stored output at the appropriate clock edge.

### 6.1 Rising-Edge D Flip-Flop

Inputs: Dₙ (data) and Clk (clock). Output: Qₙ₊₁ (next stored value).

| D | Clock | Qₙ₊₁ |
|---|---|---|
| X | 0 (no edge) | Qₙ |
| X | 1 (no edge) | Qₙ |
| 0 | ↑ (rising edge) | 0 |
| 1 | ↑ (rising edge) | 1 |

At a rising edge: **Qₙ₊₁ = Dₙ**.

Between rising edges, the previous value is held. X means the data value does not affect the stored output at that time.

### 6.2 Sequential Circuit Example (Slide 28)

![Two-state sequential circuit](assets/lecture-6/state-machine.svg)


The diagram uses two XOR gates and a D flip-flop. Output/state A is fed back into the second XOR.

Next-state equation (derived from the circuit):
**A(next) = A ⊕ x ⊕ y.**

| Present A | x | y | Next A |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 |
| 0 | 1 | 0 | 1 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 0 | 1 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 0 |
| 1 | 1 | 1 | 1 |

State diagram:
- For xy = 00 or 11: stay in the current state.
- For xy = 01 or 10: switch between states 0 and 1.
- The transition takes place at the rising clock edge.

## 7. Appendix: Applications in Computer Architecture (Slides 30–31)

### 7.1 Memory Address Decoding

![4K × 8 memory: upper bits select one chip](assets/lecture-6/memory-decoding.svg)


Slide 30 shows four 1K×8 memory chips selected using a 2×4 decoder.

- Each chip: 2¹⁰ = 1024 addresses, each holding 8 bits.
- Total: 4K×8 = 4096 bytes.
- Address lines 0–9 select a location within a chip.
- Address lines 10–11 select one of four chips using the decoder.
- CS = chip select; RW = read/write control.
- The chips share address, data and read/write lines; the decoder activates the selected chip.

| High address bits (11:10) | Chip | Decimal address range |
|---|---|---|
| 00 | 0 | 0–1023 |
| 01 | 1 | 1024–2047 |
| 10 | 2 | 2048–3071 |
| 11 | 3 | 3072–4095 |

### 7.2 Processor Datapath

![Processor datapath: key MUX selections](assets/lecture-6/datapath-select.svg)


The diagrams on slides 4 and 31 preview a processor datapath with PC, instruction memory, registers, sign extension, ALU, data memory and adders.

| MUX control | Selection |
|---|---|
| RegDst | Destination register field: instruction [20:16] or [15:11] |
| ALUSrc | Second ALU operand: register data or sign-extended immediate |
| MemtoReg | Register write-back value: ALU result or memory read data |
| PCSrc | Next PC: PC+4 or branch target |

The branch target uses PC+4 plus a shifted, sign-extended immediate. These are applications of data selection; the lecture previews the datapath rather than fully explaining processor control.

## 8. Appendix: Decoders with Enable and Larger Decoders (Slides 32–38)

### 8.1 Active-High Enable

A decoder with active-high enable E operates only when E=1.

| E | X | Y | F0 F1 F2 F3 |
|---|---|---|---|
| 1 | 0 | 0 | 1000 |
| 1 | 0 | 1 | 0100 |
| 1 | 1 | 0 | 0010 |
| 1 | 1 | 1 | 0001 |
| 0 | X | X | 0000 |

- F0 = E · X' · Y'
- F1 = E · X' · Y
- F2 = E · X · Y'
- F3 = E · X · Y

General: Fᵢ = E · mᵢ.

Active-low (zero-enable) devices are enabled by 0 rather than 1. Normal outputs are active-high; negated outputs are active-low (the selected output is 0). Enable polarity and output polarity are separate properties.

### 8.2 Construct a 3×8 Decoder

![Build a 3 × 8 decoder from two 2 × 4 decoders](assets/lecture-6/cascade-decoder.svg)


Use two 2×4 decoders with active-high enables and one inverter.

- Connect lower bits x,y to both decoders.
- Connect w' to enable of the first decoder (F0–F3).
- Connect w to enable of the second decoder (F4–F7).

If w=0, the first block operates. If w=1, the second block operates.

### 8.3 Construct a 4×16 Decoder

Use two 3×8 decoders with active-high enables and one inverter.

- Connect lower bits x,y,z to both decoders.
- First enable = w'; outputs F0–F7.
- Second enable = w; outputs F8–F15.

### 8.4 Add a Global Enable (Completed Exercise, Slide 32)

For either construction above, replace the two block-enable signals with:
- First enable = E · w'.
- Second enable = E · w.

If E=0, both blocks are disabled. If E=1, w selects the correct block.

### 8.5 Construct a 4×16 Decoder Using Five 2×4 Decoders

Completed exercise (slide 32), assuming active-high outputs and enables:

1. Use one 2×4 decoder for upper bits w,x, with its enable set to 1.
2. Connect its four outputs to the enables of four additional 2×4 decoders.
3. Connect lower bits y,z to all four second-stage decoders.

| Upper bits wx | Enabled block | Output range |
|---|---|---|
| 00 | 0 | F0–F3 |
| 01 | 1 | F4–F7 |
| 10 | 2 | F8–F11 |
| 11 | 3 | F12–F15 |

Five decoders are sufficient; no additional gates are needed. A global enable can be connected to the first decoder's enable instead of constant 1.

### 8.6 Implement Functions Using OR or NOR (Slide 37)

Given f(Q,X,P) = Σm(0,1,4,6,7) = ΠM(2,3,5):

- Decoder + OR: f = m0 + m1 + m4 + m6 + m7.
- Decoder + NOR: f = (m2 + m3 + m5)' = M2 · M3 · M5.

Both produce the same function. With active-high minterm outputs, the NOR method is useful when fewer zero rows need to be combined. Slide 38 repeats the full-adder decoder example from Section 2.

## 9. Appendix: Priority Encoders (Slides 39–40)

A priority encoder selects the highest-priority active input even when several inputs are 1. When all inputs are 0, the code is invalid.

Example: 4-to-2 priority encoder with D3 > D2 > D1 > D0. V is the valid-output indicator.

| D0 | D1 | D2 | D3 | x | y | V |
|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | X | X | 0 |
| 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| X | 1 | 0 | 0 | 0 | 1 | 1 |
| X | X | 1 | 0 | 1 | 0 | 1 |
| X | X | X | 1 | 1 | 1 | 1 |

In the input columns, X means either 0 or 1. A lower-priority input does not affect the result when a higher-priority input is active. The five compact rows represent 1+1+2+4+8=16 combinations.

### Simplified Expressions (Completed Slide 40)

- **x = D2 + D3**
- **y = D3 + D2' · D1**
- **V = D0 + D1 + D2 + D3**

Examples:
- D0=1 and D2=1, other inputs 0 → xy=10, V=1.
- D1=1 and D3=1 → xy=11, V=1.
- All inputs 0 → V=0; xy is unspecified (these equations happen to produce 00).

The valid signal distinguishes an inactive encoder from a valid D0 selection, whose code is also 00.

## 10. Appendix: Larger Multiplexers (Slides 41–44)

Larger MUXes can be constructed using smaller ones. The placement of selection lines is important.

### 10.1 8:1 MUX — Method 1

![8 : 1 MUX built from smaller MUXes](assets/lecture-6/cascade-mux.svg)


Use two 4:1 MUXes and one 2:1 MUX.

```text
I0–I3 → [4:1, S1 S0] ─┐
                      ├→ [2:1, S2] → Y
I4–I7 → [4:1, S1 S0] ─┘
```

S1,S0 choose one input within each group; S2 chooses which group reaches the output.

| S2 S1 S0 | Y |
|---|---|
| 000 | I0 |
| 001 | I1 |
| 010 | I2 |
| 011 | I3 |
| 100 | I4 |
| 101 | I5 |
| 110 | I6 |
| 111 | I7 |

Slide 42 examples: 000 → I0; 001 → I1; 110 → I6.

### 10.2 8:1 MUX — Method 2

Use four 2:1 MUXes followed by one 4:1 MUX.

- First stage: pairs (I0,I1), (I2,I3), (I4,I5), (I6,I7), all selected by S0.
- Second stage: the 4:1 MUX selects one pair's result using S2,S1.
- The truth table is identical to Method 1.

### 10.3 16:1 MUX

Use five 4:1 MUXes.

- Four first-stage MUXes receive I0–I3, I4–I7, I8–I11 and I12–I15.
- All first-stage MUXes use S1,S0.
- The final 4:1 MUX selects one of the four group outputs using S3,S2.

General principle: use lower-order select bits within groups and higher-order select bits to choose the group.

## 11. Appendix: Implementing Functions with Smaller MUXes (Slides 45–48)

A Boolean function of n variables can be implemented with a single 2⁽ⁿ⁻¹⁾:1 MUX, using n−1 variables as select bits and the remaining variable (or its complement) on data inputs.

For three variables, use a 4:1 MUX with A,B as selectors and reserve C for data inputs.

### Procedure

1. Write the function in sum-of-minterms form.
2. Reserve one variable for data inputs and use the other variables as selectors.
3. For each selector combination, compare F when the reserved variable is 0 and 1.

| F when C=0 | F when C=1 | MUX data input |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | C |
| 1 | 0 | C' |
| 1 | 1 | 1 |

### Example from Slides 46–48

![Implement Σm(0,1,3,6) using one 4 : 1 MUX](assets/lecture-6/smaller-mux.svg)


F(A,B,C) = Σm(0,1,3,6).

| AB | F(C=0) | F(C=1) | Data input |
|---|---|---|---|
| 00 | 1 | 1 | I0 = 1 |
| 01 | 0 | 1 | I1 = C |
| 10 | 0 | 0 | I2 = 0 |
| 11 | 1 | 0 | I3 = C' |

Connect A,B to S1,S0. Connect 1,C,0,C' to I0,I1,I2,I3, respectively.

Verification: F = A' · B' + A' · B · C + A · B · C', equivalent to the given canonical SOP.

### Example Mentioned on Slide 45

F(A,B,C) = Σm(1,3,5,6).

Using the same method gives:

| AB | F(C=0) | F(C=1) | Data input |
|---|---|---|---|
| 00 | 0 | 1 | I0 = C |
| 01 | 0 | 1 | I1 = C |
| 10 | 0 | 1 | I2 = C |
| 11 | 1 | 0 | I3 = C' |

Note: slide 45 mentions Σm(1,3,5,6), while slides 46–48 work through Σm(0,1,3,6). They are different functions, so their MUX inputs must not be mixed.

## 12. Appendix: Multiplexer IC Package (Slide 49)

Some IC packages contain multiple MUXes sharing selection and enable inputs.

The example shows four parallel 2:1 MUXes:
- Data groups A0–A3 and B0–B3.
- Output group Y0–Y3.
- Common selection S.
- Common active-low enable E'.

| E' (enable pin) | S | Output Y |
|---|---|---|
| 1 | X | All 0s |
| 0 | 0 | Select A |
| 0 | 1 | Select B |

For each bit i, the equation derived from the diagram is:

**Yᵢ = (E')' · (S' · Aᵢ + S · Bᵢ).**

All four bits are selected simultaneously. E'=0 enables the chip; E'=1 forces the outputs to zero.

---

## Final Exam Quick Review

| Topic | Key rule |
|---|---|
| Decoder | n code inputs → up to 2ⁿ outputs |
| Decoder output | Fᵢ = mᵢ |
| Decoder with active-high enable | Fᵢ = E · mᵢ |
| Encoder | Up to 2ⁿ one-hot inputs → n-bit code |
| Priority encoder | Highest-priority active input wins |
| Valid signal | V = OR of all encoder inputs |
| DEMUX | One data input → selected output; Yᵢ = D · mᵢ |
| MUX | Selected data input → one output |
| MUX equation | OR of data inputs ANDed with selector minterms |
| Implement function with decoder | OR required minterms or NOR excluded minterms |
| Implement n-variable function with MUX | 2ⁿ:1 with data constants 0/1 |
| Smaller MUX method | 2⁽ⁿ⁻¹⁾:1 with inputs 0, 1, variable or complement |
| Larger decoders | Use upper bits to enable smaller blocks |
| Larger MUXes | Select within groups, then select group |
| D flip-flop | Qₙ₊₁ = Dₙ at rising edge |
| Sequential circuit | Next state depends on input and current state |
| Memory decoding | Upper address bits select chip, lower bits select location |

**Common mistakes**
- Confusing encoder with decoder or MUX with DEMUX.
- Treating a normal encoder as a priority encoder.
- Forgetting that the encoder's all-zero input is invalid.
- Mixing active-low enable and active-low output conventions.
- Reversing MSB/LSB order when wiring selection lines.
- Forgetting to disable non-selected decoder blocks.
- Connecting maxterm indices to OR instead of NOR when using active-high decoder minterms.
- Confusing the two different functions in slides 45–48.
- Assuming a rising-edge flip-flop follows D continuously while the clock is high.

> Source note: all main topics, sequential-circuit preview and appendix are covered. Blank equations and exercises are completed from the source's diagrams and rules; derived equations and worked examples are included for exam review.
