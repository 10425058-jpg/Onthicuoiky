# Lecture 4: Karnaugh Maps

> Computer Architecture — Final Exam Review  
> Source: Lec5_Karnaugh Maps.pdf (53 slides)

## 1. Function Simplification (Slides 4–5)

Simplifying Boolean functions can reduce the number of gates, hardware cost and power use, and sometimes improve speed.

| Technique | Characteristics |
|---|---|
| Algebraic simplification | Uses Boolean laws; requires algebraic skills; no fixed procedure |
| Karnaugh maps (K-maps) | Visual, systematic and easy to use; practical for up to 5–6 variables |
| Quine–McCluskey | Suitable for automation and many variables; computationally intensive; not covered in this lecture |

The goals are to minimize the number of **terms** and **literals**. These goals may conflict. A literal is a variable or its complement.

## 2. Algebraic Simplification (Slides 6–8)

Useful rules from Lecture 2:

| Rule | Formula |
|---|---|
| Complement | X + X' = 1; X · X' = 0 |
| Identity | X + 0 = X; X · 1 = X |
| Idempotency | X + X = X; X · X = X |
| Absorption | X + X · Y = X |
| Variant | X + X' · Y = X + Y |
| Unifying | X · Y + X · Y' = X |
| Dual unifying | (X + Y) · (X + Y') = X |

### Example 1 (Slide 6)

Simplify (x + y) · (x + y') · (x' + z).

- (x + y) · (x + y') = x, by distribution, complement and idempotency.
- x · (x' + z) = x · x' + x · z = x · z.

**Answer: x · z.** The literal count falls from 6 to 2.

### Example 2 (Slide 7)

F = x' · y · (z + y' · x) + y' · z

= x' · y · z + 0 + y' · z  
= z · (x' · y + y')  
= z · (x' + y').

- Simplified SOP: **x' · z + y' · z**.
- Simplified POS: **z · (x' + y')**.

### Example 3 (Slide 8)

F = a · b · c + a · b · d + a' · b · c' + c · d + b · d'

= a · b · c + a' · b · c' + c · d + b · (a · d + d')  
= a · b · c + a' · b · c' + c · d + b · (a + d')  
= a · b + a' · b · c' + c · d + b · d'  
= a · b + b · c' + c · d + b · d'.

Since b · c' + b · d' = b · (c · d)', absorption gives:

**Minimal SOP: F = b + c · d.**

## 3. Half Adder (Slides 9–10)

A half adder adds two single bits X and Y. It has two outputs: carry C and sum S. It has no carry input.

| X | Y | C | S |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 0 |

- Carry: C = Σm(3) = X · Y.
- Sum: S = Σm(1,2) = X' · Y + X · Y' = X ⊕ Y.
- Implementation: one AND gate for C and one XOR gate for S.
- The binary result is CS (carry is the higher bit).

## 4. Introduction to Karnaugh Maps (Slides 11–12)

A K-map is a visual method based on a special form of Venn diagram. It is mainly used to find minimal SOP expressions.

A Venn diagram for a and b contains four regions, one for each minterm.

| Selected regions | Simplified function |
|---|---|
| a · b, a · b' | a |
| a' · b, a · b | b |
| a · b | a · b |
| a · b, a · b', a' · b | a + b |
| No regions | 0 |
| All four regions | 1 |

Adjacent minterms can be combined because X + X' = 1.

Example: a · b + a · b' = a · (b + b') = a.

## 5. K-map Layouts (Slides 13–19)

![K-map layouts use Gray code](assets/lecture-4/kmap-layouts.svg)


Each cell represents one minterm. For n variables, there are 2ⁿ cells. Each cell has n adjacent neighbours.

**Adjacent cells differ in exactly one variable.** Use Gray code, not normal binary order: **00, 01, 11, 10**.

### 5.1 Two Variables (a, b)

| a / b | 0 | 1 |
|---|---|---|
| 0 | m0 = a' · b' | m1 = a' · b |
| 1 | m2 = a · b' | m3 = a · b |

Write 1 in cells belonging to the function and 0 in all other cells.

Half-adder maps (slide 14):

| a / b | C: b=0 | C: b=1 | S: b=0 | S: b=1 |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 1 |
| 1 | 0 | 1 | 1 | 0 |

C = a · b; S = a · b' + a' · b. The two 1s of S are diagonal, so they cannot be grouped.

### 5.2 Three Variables (a, b, c)

| a / bc | 00 | 01 | 11 | 10 |
|---|---|---|---|---|
| 0 | m0 | m1 | m3 | m2 |
| 1 | m4 | m5 | m7 | m6 |

- 8 cells; each cell has 3 neighbours.
- Left and right edges wrap around.
- Example: m0 is adjacent to m1, m2 and m4.

**Slide 17 review:**
- First map: F = Σm(0,2,5) = a' · c' + a · b' · c.
- A(x,y,z) = x · y + y · z' + x' · y' · z = Σm(1,2,6,7).

| x / yz | 00 | 01 | 11 | 10 |
|---|---|---|---|---|
| 0 | 0 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 | 1 |

### 5.3 Four Variables (w, x, y, z)

| wx / yz | 00 | 01 | 11 | 10 |
|---|---|---|---|---|
| 00 | m0 | m1 | m3 | m2 |
| 01 | m4 | m5 | m7 | m6 |
| 11 | m12 | m13 | m15 | m14 |
| 10 | m8 | m9 | m11 | m10 |

- 16 cells; each cell has 4 neighbours.
- Both horizontal and vertical edges wrap around.
- m0 is adjacent to m1, m2, m4 and m8.
- The four corner cells form a valid group.

Some lecture examples use AB as columns and CD as rows. This is equally valid: read the labels before assigning minterm indices.

## 6. How to Use K-maps (Slides 20–26)

### 6.1 Grouping Rules

![Valid and invalid K-map groups](assets/lecture-4/grouping.svg)


For SOP, group cells containing 1.

- Group size must be a power of two: 1, 2, 4, 8, 16, ...
- Groups must be rectangular (including wrap-around rectangles).
- Make groups as large as possible.
- Use as few groups as possible while covering every required 1.
- Overlapping groups are allowed.
- A group must not include a 0.
- Diagonal cells, irregular/L-shaped groups and groups of 3 or 6 are invalid (slide 26).
- A single isolated 1 is a valid group.

### 6.2 Number of Literals

In an n-variable map, grouping 2ᵏ cells eliminates k variables and leaves n − k literals.

| Group size | Variables eliminated | Literals left in a 4-variable map |
|---:|---:|---:|
| 1 | 0 | 4 |
| 2 | 1 | 3 |
| 4 | 2 | 2 |
| 8 | 3 | 1 |
| 16 | 4 | 0 (constant 1) |

### 6.3 Reading a Group (SOP)

- Variable always 1 → write the normal variable.
- Variable always 0 → write its complement.
- Variable changes → eliminate it.
- AND the remaining literals to form a product term.
- OR all selected product terms to form the function.

### 6.4 Worked Example (Slides 22–24)

![Worked SOP: group m4,m5 and m10,m11,m14,m15](assets/lecture-4/sop-grouping.svg)


F(w,x,y,z) = Σm(4,5,10,11,14,15).

| wx / yz | 00 | 01 | 11 | 10 |
|---|---|---|---|---|
| 00 | 0 | 0 | 0 | 0 |
| 01 | 1 | 1 | 0 | 0 |
| 11 | 0 | 0 | 1 | 1 |
| 10 | 0 | 0 | 1 | 1 |

| Group | Minterms | Fixed variables | Product term |
|---|---|---|---|
| A | 4,5 | w=0, x=1, y=0 | w' · x · y' |
| B | 10,11,14,15 | w=1, y=1 | w · y |

**F = w' · x · y' + w · y.**

## 7. Converting to Minterms Form (Slides 27–28)

When a function is not given as a sum of minterms:

1. Apply Boolean laws to convert it to SOP.
2. Expand missing variables using X + X' = 1, or directly mark matching cells in the K-map.
3. Remove duplicate minterms.

Example: A · B with variables A,B,C  
= A · B · (C + C') = A · B · C + A · B · C' = Σm(6,7).

### Lecture Example (Slide 28)

F(A,B,C,D) = A · (C + D)' · (B' + D') + C · (B + C' + A' · D)

= A · B' · C' · D' + A · C' · D' + B · C + A' · C · D.

| Product term | Matching minterms |
|---|---|
| A · B' · C' · D' | 8 |
| A · C' · D' | 8,12 |
| B · C | 6,7,14,15 |
| A' · C · D | 3,7 |

**F = Σm(3,6,7,8,12,14,15).**

Map using the slide's orientation:

| CD / AB | 00 | 01 | 11 | 10 |
|---|---|---|---|---|
| 00 | 0 | 0 | 1 | 1 |
| 01 | 0 | 0 | 0 | 0 |
| 11 | 1 | 1 | 1 | 0 |
| 10 | 0 | 1 | 1 | 0 |

## 8. Implicants, Prime Implicants and Essential Prime Implicants (Slides 29–32)

![Prime implicants and essential prime implicants](assets/lecture-4/pi-epi.svg)


| Concept | Definition |
|---|---|
| Implicant | A product term that covers only minterms of the function |
| Prime implicant (PI) | A valid group that cannot be enlarged into another valid group |
| Essential prime implicant (EPI) | A PI containing at least one required minterm not covered by any other PI |

A PI is maximal, not necessarily the largest group in the entire map. Every EPI is a PI, but not every PI is essential.

### Completed Review (Slide 32)

**Map 1:** F(a,b,c) = Σm(0,1,2,5).

| PI | Covered minterms | Essential? |
|---|---|---|
| a' · b' | 0,1 | No |
| a' · c' | 0,2 | Yes (m2) |
| b' · c | 1,5 | Yes (m5) |

Minimal SOP: **a' · c' + b' · c**.

**Map 2:** F(A,B,C,D) = Σm(0,2,3,4,7,8,9,10,11,13,14).

| PI | Covered minterms | Essential? |
|---|---|---|
| A' · C' · D' | 0,4 | Yes (m4) |
| A' · C · D | 3,7 | Yes (m7) |
| A · B' | 8,9,10,11 | No |
| A · C' · D | 9,13 | Yes (m13) |
| A · C · D' | 10,14 | Yes (m14) |
| B' · C | 2,3,10,11 | No |
| B' · D' | 0,2,8,10 | No |

The four EPIs leave m2, m8 and m11 uncovered. Choose two additional PIs, e.g. A · B' and B' · D'.

One minimal SOP:
A' · C' · D' + A' · C · D + A · C' · D + A · C · D' + A · B' + B' · D'.

## 9. Finding a Minimal SOP Expression (Slides 33–37)

Algorithm:
1. Circle all prime implicants.
2. Select all essential prime implicants.
3. Select a minimum subset of remaining PIs to cover all uncovered 1s.
4. Write the OR of the selected product terms.

### Example #1 (Slides 34–36)

F(A,B,C,D) = Σm(2,3,4,5,7,8,10,13,15).

| CD / AB | 00 | 01 | 11 | 10 |
|---|---|---|---|---|
| 00 | 0 | 1 | 0 | 1 |
| 01 | 0 | 1 | 1 | 0 |
| 11 | 1 | 1 | 1 | 0 |
| 10 | 1 | 0 | 0 | 1 |

| PI | Minterms | Essential? |
|---|---|---|
| A' · B' · C | 2,3 | No |
| A' · B · C' | 4,5 | Yes (m4) |
| A' · C · D | 3,7 | No |
| A · B' · D' | 8,10 | Yes (m8) |
| B' · C · D' | 2,10 | No |
| B · D | 5,7,13,15 | Yes (m13, m15) |

After selecting the three EPIs, only m2 and m3 remain. One PI covers both.

**Minimal SOP: F = A' · B · C' + A · B' · D' + B · D + A' · B' · C.**

### Quick Review 5-4 (Slide 37)

G = Σm(3,4,5,7,9,13,14,15).

| Selected group | Product term |
|---|---|
| 4,5 | A' · B · C' |
| 3,7 | A' · C · D |
| 9,13 | A · C' · D |
| 14,15 | A · B · C |

All four are EPIs. B · D (5,7,13,15) is also a PI but is redundant.

**G = A' · B · C' + A' · C · D + A · C' · D + A · B · C.**

## 10. Finding a Minimal POS Expression (Slides 38–39)

![POS: group zeros, not ones](assets/lecture-4/pos-zero.svg)


For POS, group **0s** (maxterms) instead of 1s.

Method 1 — direct:
- Group 0s using the same adjacency and power-of-two rules.
- Fixed variable 0 → normal variable.
- Fixed variable 1 → complemented variable.
- Changing variable → eliminate it.
- OR literals inside each sum term; AND the sum terms.

Method 2 — complement:
1. Construct F' by swapping 0 and 1.
2. Find minimal SOP of F'.
3. Apply De Morgan's theorem: F = (F')'.

### Lecture Example

F = Σm(0,1,2,3,5,7,8,9,10,11).

Zeros: 4,6,12,13,14,15.

| Group of zeros | Product term in F' | Sum term in F |
|---|---|---|
| 4,6,12,14 | B · D' | B' + D |
| 12,13,14,15 | A · B | A' + B' |

F' = B · D' + A · B.

**Minimal POS: F = (B' + D) · (A' + B').**

## 11. Don't-care Conditions (Slide 40)

A don't-care condition is an input combination for which the output is unspecified or invalid. It is written X or d and may be treated as either 0 or 1.

- For SOP, use an X as 1 if it makes a useful larger group.
- For POS, use an X as 0 if it makes a useful larger group.
- All required 1s (SOP) or 0s (POS) must be covered.
- Don't-cares do not need to be covered.
- Do not create an extra group solely to cover Xs.
- When complementing a map, swap 0 and 1 but keep X unchanged.

### BCD Odd Parity Generator

BCD represents decimal digits 0–9 using four bits A,B,C,D. The six unused input patterns (10–15) are don't-cares.

| Output P | Decimal input indices |
|---|---|
| 1 | 0,3,5,6,9 |
| 0 | 1,2,4,7,8 |
| X | 10,11,12,13,14,15 |

P = Σm(0,3,5,6,9) + Σd(10,11,12,13,14,15).

P is chosen so that the four BCD bits plus P contain an odd number of 1s.

## 12. More Worked Examples (Slides 41–46)

### Example #2: SOP (Slides 41–42)

F = A · B · C + B' · C · D' + A · D + B' · C' · D'

= Σm(0,2,8,9,10,11,13,14,15).

| CD / AB | 00 | 01 | 11 | 10 |
|---|---|---|---|---|
| 00 | 1 | 0 | 0 | 1 |
| 01 | 0 | 0 | 1 | 1 |
| 11 | 0 | 0 | 1 | 1 |
| 10 | 1 | 0 | 1 | 1 |

| PI | Minterms | Essential? |
|---|---|---|
| A · B' | 8,9,10,11 | No |
| A · C | 10,11,14,15 | Yes (m14) |
| A · D | 9,11,13,15 | Yes (m13) |
| B' · D' | 0,2,8,10 | Yes (m0, m2) |

**Minimal SOP: F = A · C + A · D + B' · D'.**

### Example #3: SOP with Don't-cares (Slides 43–44)

![Don’t-care cells can enlarge groups](assets/lecture-4/dont-care.svg)


F = Σm(2,8,10,15) + Σd(0,1,3,7).

| CD / AB | 00 | 01 | 11 | 10 |
|---|---|---|---|---|
| 00 | X | 0 | 0 | 1 |
| 01 | X | 0 | 0 | 0 |
| 11 | X | X | 1 | 0 |
| 10 | 1 | 0 | 0 | 1 |

| Selected group | Product term |
|---|---|
| 0(X),2,8,10 | B' · D' |
| 7(X),15 | B · C · D |

**Minimal SOP: F = B' · D' + B · C · D.**

No extra A' · B' term is needed for the remaining Xs at m1 and m3.

### Example #2: POS (Slide 45)

F' = Σm(1,3,4,5,6,7,12).

Select groups:
- 4,5,6,7 → A' · B.
- 1,3,5,7 → A' · D.
- 4,12 → B · C' · D'.

F' = A' · B + A' · D + B · C' · D'.

**Minimal POS: F = (A + B') · (A + D') · (B' + C + D).**

### Example #3: POS with Don't-cares (Slide 46)

F' = Σm(4,5,6,9,11,12,13,14) + Σd(0,1,3,7).

Select groups:
- 1(X),3(X),9,11 → B' · D.
- 4,6,12,14 → B · D'.
- 4,5,12,13 → B · C'.

F' = B' · D + B · D' + B · C'.

**Minimal POS: F = (B + D') · (B' + D) · (B' + C).**

For a function with don't-cares, different minimal implementations may assign different values to unspecified inputs. They must agree on all specified inputs.

## 13. Appendix: Alternative and Larger K-maps (Slides 48–53)

### Alternative Layouts (Slides 48–49)

A K-map may use different orientations and labels. Swapping axes or reversing Gray-code order is valid if adjacent cells still differ by exactly one variable.

Examples of valid 2-variable minterm layouts:

| Layout | First row | Second row |
|---|---|---|
| Standard | m0, m1 | m2, m3 |
| Swapped axes | m0, m2 | m1, m3 |
| Alternative orientation | m3, m1 | m2, m0 |

### Five Variables (Slides 50–51)

For variables v,w,x,y,z:
- 2⁵ = 32 cells, each with 5 neighbours.
- Use two 4-variable maps: v=0 (v') and v=1 (v).
- The maps have the same internal Gray-code layout.
- First map contains m0–m15; second contains m16–m31.
- Corresponding cells in both maps are adjacent, as if the maps were stacked.
- Combining corresponding groups eliminates v.

### Six Variables (Slides 52–53)

- 2⁶ = 64 cells; each has 6 neighbours.
- Organize the map as four 4-variable maps, mirrored along two axes as shown on slide 53.
- For a,b,c,d,e,f, the four submaps correspond to ab = 00,01,10,11.
- Across submaps, combine corresponding cells/groups whose fixed a,b values differ by one bit.
- More than six variables is impractical for manual pattern recognition.

### Completed Challenge (Slide 53)

F(a,b,c,d,e,f) = Σm(6,8,14,18,23,25,27,29,41,45,57,61).

| Selected group | Product term |
|---|---|
| 6,14 | a' · b' · d · e · f' |
| 8 | a' · b' · c · d' · e' · f' |
| 18 | a' · b · c' · d' · e · f' |
| 23 | a' · b · c' · d · e · f |
| 25,27 | a' · b · c · d' · f |
| 41,45,57,61 | a · c · e' · f |
| 25,29,57,61 | b · c · e' · f |

All seven groups are essential. The minimal SOP is the sum (OR) of these seven product terms.

---

## Final Exam Quick Review

| Topic | Key rule |
|---|---|
| K-map size | 2ⁿ cells for n variables |
| Neighbours | n per cell; differ in one bit |
| Gray code | 00,01,11,10 |
| Valid groups | Rectangular; 1,2,4,8,... cells |
| Wrap-around | Opposite edges are adjacent |
| Overlap | Allowed |
| Group of 2ᵏ cells | Eliminates k variables |
| SOP | Group 1s; fixed 0 → complemented literal; fixed 1 → normal literal |
| POS | Group 0s; fixed 0 → normal literal; fixed 1 → complemented literal |
| PI | Cannot be enlarged |
| EPI | Covers a required minterm no other PI covers |
| Minimal cover | Select all EPIs, then minimum necessary remaining PIs |
| Don't-care | Use only when useful; covering X is optional |
| Complement map | Swap 0/1, retain X |
| Half adder | C = X · Y; S = X ⊕ Y |
| 5-variable map | Two 4-variable maps |
| 6-variable map | Four 4-variable maps |

**Common mistakes**
- Using binary order 00,01,10,11 instead of Gray code.
- Grouping diagonally or using non-power-of-two groups.
- Forgetting wrap-around, corner groups or overlap.
- Selecting groups that can be enlarged, or keeping redundant PIs.
- Forgetting to cover a required cell.
- Confusing PI with EPI.
- Using SOP literal rules for POS.
- Treating every don't-care as a required 1 or 0.
- Reading the minterm index without checking the axis order.
- Assuming minimal expressions must always be unique.

> Source note: all main topics and the appendix are covered. Blank exercises, group tables and minimal expressions are completed from the lecture's rules. Quine–McCluskey is only introduced, as in the source; its algorithm is outside this lecture.
