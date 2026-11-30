# Lecture 2: Boolean Algebra

> Computer Architecture — Final Exam Review  
> Source: Lec3_Boolean Algebra.pdf (29 slides)

## 1. Digital Circuits (Slides 4–6)

Digital circuits use two logic levels, unlike analog circuits, whose signals can change continuously.

| Logic level | Boolean value | Other names |
|---|---|---|
| High | 1 | True, asserted |
| Low | 0 | False, de-asserted |

Advantages of digital circuits:
- More reliable, simpler circuits and less affected by noise.
- Specified, determinable accuracy.
- Boolean Algebra provides a simple mathematical model (abstraction).
- Digital Logic Design makes circuits easier to design, analyze and simplify.

### Types of Logic Blocks

| Type | Memory | Output depends on | Examples |
|---|---|---|---|
| Combinational | No | Current inputs only | Gates, decoders, multiplexers, adders, multipliers |
| Sequential | Yes | Current inputs and current state | Counters, registers, memories |

## 2. Boolean Algebra and Operators (Slide 7)

![Basic Boolean operators](assets/lecture-2/operators.svg)


Boolean Algebra works with two values: True (1) and False (0).

| Operator | Name | Notation | Rule |
|---|---|---|---|
| AND | Conjunction | A · B, A ∧ B | 1 only when both inputs are 1 |
| OR | Disjunction | A + B, A ∨ B | 1 when at least one input is 1 |
| NOT | Negation | A', A̅ | Reverses the input |

### Truth Tables of Basic Logic Gates

| A | B | A · B (AND) | A + B (OR) |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 1 |

| A | A' (NOT) |
|---|---|
| 0 | 1 |
| 1 | 0 |

Note: Boolean addition is OR, not normal arithmetic: 1 + 1 = 1.

Use the explicit AND symbol **·**, as recommended on slide 28. Writing ab may mean a two-bit value rather than a Boolean product.

## 3. Laws of Boolean Algebra (Slide 8)

| Law | OR form | AND form |
|---|---|---|
| Identity | A + 0 = 0 + A = A | A · 1 = 1 · A = A |
| Inverse / Complement | A + A' = 1 | A · A' = 0 |
| Commutative | A + B = B + A | A · B = B · A |
| Associative | A + (B + C) = (A + B) + C | A · (B · C) = (A · B) · C |
| Distributive | A + (B · C) = (A + B) · (A + C) | A · (B + C) = A · B + A · C |

- Identity: 0 is the identity for OR; 1 is the identity for AND.
- Complement: a variable and its inverse always OR to 1 and AND to 0.
- Commutative: change the order of variables.
- Associative: change the grouping of the same operator.
- Distributive: expand or factor expressions. Unlike ordinary algebra, OR also distributes over AND.

## 4. Precedence of Operators (Slide 9)

Order from highest to lowest:

1. NOT (')
2. AND (·)
3. OR (+)

Parentheses override the normal order.

| Expression | Evaluation order |
|---|---|
| A · B + C | (A · B) + C |
| B + A' | B + (A') |
| P + Q' · R | P + ((Q') · R) |
| A · (B + C) | OR inside parentheses first, then AND |
| (P + Q)' · R | OR inside parentheses, NOT, then AND |

## 5. Truth Tables and Proof (Slides 10–11)

A **truth table** lists every possible input combination and its corresponding output(s).

- n Boolean inputs give 2ⁿ rows.
- Inputs are normally listed in binary order, from all zeros to all ones.
- Use intermediate columns to evaluate complex expressions.
- Two functions are equivalent if their output columns match in every row.

Example and completed proof from slides 10–11:

Prove x · (y + z) = x · y + x · z.

| x | y | z | y + z | LHS: x · (y + z) | x · y | x · z | RHS: x · y + x · z |
|---|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 1 | 0 | 0 | 0 | 0 |
| 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 1 | 0 | 1 | 1 | 1 | 0 | 1 | 1 |
| 1 | 1 | 0 | 1 | 1 | 1 | 0 | 1 |
| 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |

LHS (left-hand side) = RHS (right-hand side) in all rows. Therefore, the distributive law is valid.

## 6. Duality (Slide 12)

The **dual** of a valid Boolean equation is also valid.

To find the dual:
- Replace AND (·) with OR (+), and OR (+) with AND (·).
- Replace 0 with 1, and 1 with 0.
- Keep variables, complements and grouping unchanged.

| Original equation | Dual equation |
|---|---|
| a + (b · c) = (a + b) · (a + c) | a · (b + c) = a · b + a · c |
| (x + y + z)' = x' · y' · z' | (x · y · z)' = x' + y' + z' |
| x + 1 = 1 | x · 0 = 0 |

Duality gives two valid theorems from one proof. However, an expression is not necessarily equal to its dual. For example, (x + y + z)' is not generally equal to (x · y · z)'.

## 7. Basic Theorems (Slides 13–14)

| Theorem | OR form | AND form |
|---|---|---|
| Idempotency | X + X = X | X · X = X |
| Zero and One Elements | X + 1 = 1 | X · 0 = 0 |
| Involution (Double Negation) | (X')' = X | — |
| Absorption | X + X · Y = X | X · (X + Y) = X |
| Absorption (variant) | X + X' · Y = X + Y | X · (X' + Y) = X · Y |
| De Morgan's | (X + Y)' = X' · Y' | (X · Y)' = X' + Y' |
| Consensus | X · Y + X' · Z + Y · Z = X · Y + X' · Z | (X + Y) · (X' + Z) · (Y + Z) = (X + Y) · (X' + Z) |

### De Morgan's Theorem

![De Morgan’s theorem: equivalent gate forms](assets/lecture-2/de-morgan.svg)


To move a NOT through a group, complement each part and swap AND with OR.

- (A + B + … + Z)' = A' · B' · … · Z'
- (A · B · … · Z)' = A' + B' + … + Z'

Example: (X + Y · Z)' = X' · (Y' + Z').

### Consensus Theorem

The consensus term is redundant:
- In X · Y + X' · Z + Y · Z, remove Y · Z.
- In (X + Y) · (X' + Z) · (Y + Z), remove (Y + Z).

## 8. Proving a Theorem (Slide 15)

Two methods:
- Truth table: compare every possible output of both sides.
- Algebraic manipulation: use known Boolean laws and theorems.

Example: prove the absorption theorem X + X · Y = X.

| Step | Expression | Law |
|---|---|---|
| 1 | X + X · Y | Original |
| 2 | X · 1 + X · Y | Identity |
| 3 | X · (1 + Y) | Distributive |
| 4 | X · (Y + 1) | Commutative |
| 5 | X · 1 | One element |
| 6 | X | Identity |

By duality, X · (X + Y) = X is also proved.

## 9. Complement of Functions (Slide 16)

The complement of a function F, written F', changes each output:
- F = 0 → F' = 1.
- F = 1 → F' = 0.

Find a complement using a truth table or De Morgan's theorem.

Example: F1 = x · y · z'

F1' = (x · y · z')' = x' + y' + z.

| x | y | z | F1 | F1' |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 1 |
| 0 | 0 | 1 | 0 | 1 |
| 0 | 1 | 0 | 0 | 1 |
| 0 | 1 | 1 | 0 | 1 |
| 1 | 0 | 0 | 0 | 1 |
| 1 | 0 | 1 | 0 | 1 |
| 1 | 1 | 0 | 1 | 0 |
| 1 | 1 | 1 | 0 | 1 |

**Duality vs. complement:** duality swaps operators and constants while keeping literals unchanged. Complement reverses the output and can be calculated with De Morgan's theorem.

## 10. Standard Forms (Slides 18–20)

![Two-level forms: SOP and POS](assets/lecture-2/sop-pos.svg)


Standard forms make Boolean expressions easier to implement as digital circuits.

| Term | Definition | Examples |
|---|---|---|
| Literal | A variable or its complement | x, x', y, y' |
| Product term | One literal or several literals joined by AND | x, x · y · z', A' · B |
| Sum term | One literal or several literals joined by OR | x, x + y + z', A' + B |
| Sum-of-Products (SOP) | One product term or product terms joined by OR | x + y · z', A · B + A' · B' |
| Product-of-Sums (POS) | One sum term or sum terms joined by AND | x · (y + z'), (A + B) · (A' + B') |

Every Boolean expression can be expressed in SOP or POS.

- SOP: AND terms first, then OR.
- POS: OR terms first, then AND.
- A single literal is both SOP and POS.
- A single sum of literals or product of literals is also both SOP and POS because each individual literal can be a term.

### Completed Exercise (Slide 20)

Classify each expression in its current written form, without expanding or simplifying.

| Expression | SOP? | POS? |
|---|---|---|
| X' · Y + X · Y' + X · Y · Z | Yes | No |
| (X + Y') · (X' + Y) · (X' + Z') | No | Yes |
| X' + Y + Z | Yes | Yes |
| X · Y · Z' | Yes | Yes |
| W · X' · Y + V · (X · Z + W') | No | No |

The last expression can be converted to SOP by distribution:

W · X' · Y + V · X · Z + V · W'.

## 11. Minterms and Maxterms (Slides 21–22)

![Minterm and maxterm for input 101](assets/lecture-2/minterm-maxterm.svg)


### Definitions

- **Minterm (mᵢ):** a product (AND) term containing exactly one literal for every input variable. It equals 1 in exactly one truth-table row.
- **Maxterm (Mᵢ):** a sum (OR) term containing exactly one literal for every input variable. It equals 0 in exactly one truth-table row.
- With n variables, there are 2ⁿ minterms and 2ⁿ maxterms.
- Index i is the decimal value of the binary input row (using the stated variable order).

### How to Write Each Term

| Input bit | Minterm (AND) | Maxterm (OR) |
|---|---|---|
| 0 | Complemented variable | Normal variable |
| 1 | Normal variable | Complemented variable |

### Two-Variable Table

| Index | x | y | Minterm | Maxterm |
|---:|---|---|---|---|
| 0 | 0 | 0 | m₀ = x' · y' | M₀ = x + y |
| 1 | 0 | 1 | m₁ = x' · y | M₁ = x + y' |
| 2 | 1 | 0 | m₂ = x · y' | M₂ = x' + y |
| 3 | 1 | 1 | m₃ = x · y | M₃ = x' + y' |

### Three-Variable Reference Table (Derived from the same rule)

| Index | xyz | Minterm | Maxterm |
|---:|---|---|---|
| 0 | 000 | x' · y' · z' | x + y + z |
| 1 | 001 | x' · y' · z | x + y + z' |
| 2 | 010 | x' · y · z' | x + y' + z |
| 3 | 011 | x' · y · z | x + y' + z' |
| 4 | 100 | x · y' · z' | x' + y + z |
| 5 | 101 | x · y' · z | x' + y + z' |
| 6 | 110 | x · y · z' | x' + y' + z |
| 7 | 111 | x · y · z | x' + y' + z' |

### Complement Relationship

(mᵢ)' = Mᵢ, and (Mᵢ)' = mᵢ.

Example: m₂ = x · y' → (m₂)' = (x · y')' = x' + y = M₂.

## 12. Canonical Forms (Slides 23–26)

Canonical (normal) form is a unique representation of a Boolean function for a fixed variable set, apart from the order of terms.

| Canonical form | Other name | Select truth-table rows with |
|---|---|---|
| Sum-of-minterms, Σm(...) | Canonical SOP | F = 1 |
| Product-of-maxterms, ΠM(...) | Canonical POS | F = 0 |

Every term must contain all input variables exactly once.

Example: x · y + z is SOP but not canonical SOP for variables x, y, z, because its terms do not contain all three variables.

### Truth Table from Slides 24–25

| Index | x | y | z | F1 | F2 | F3 |
|---:|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 1 | 0 | 0 | 1 | 0 | 1 | 1 |
| 2 | 0 | 1 | 0 | 0 | 0 | 0 |
| 3 | 0 | 1 | 1 | 0 | 0 | 1 |
| 4 | 1 | 0 | 0 | 0 | 1 | 1 |
| 5 | 1 | 0 | 1 | 0 | 1 | 1 |
| 6 | 1 | 1 | 0 | 1 | 1 | 0 |
| 7 | 1 | 1 | 1 | 0 | 1 | 0 |

### 12.1 Sum-of-Minterms (Canonical SOP)

1. Select rows where F = 1.
2. Write the minterm for each selected row.
3. Join the minterms with OR.

Completed examples:

- F1 = m₆ = Σm(6) = x · y · z'.
- F2 = Σm(1,4,5,6,7).
- F2 = x' · y' · z + x · y' · z' + x · y' · z + x · y · z' + x · y · z.
- F3 = Σm(1,3,4,5).
- F3 = x' · y' · z + x' · y · z + x · y' · z' + x · y' · z.

### 12.2 Product-of-Maxterms (Canonical POS)

1. Select rows where F = 0.
2. Write the maxterm for each selected row.
3. Join the maxterms with AND.

Completed examples:

- F1 = ΠM(0,1,2,3,4,5,7).
- F2 = ΠM(0,2,3) = (x + y + z) · (x + y' + z) · (x + y' + z').
- F3 = ΠM(0,2,6,7) = (x + y + z) · (x + y' + z) · (x' + y' + z) · (x' + y' + z').

### 12.3 Conversion Between Canonical Forms

For n variables, all possible indices are 0 through 2ⁿ − 1.

To convert Σm to ΠM (or the reverse), use the indices missing from the original expression.

| Function | Canonical SOP | Canonical POS |
|---|---|---|
| F1 | Σm(6) | ΠM(0,1,2,3,4,5,7) |
| F2 | Σm(1,4,5,6,7) | ΠM(0,2,3) |
| F3 | Σm(1,3,4,5) | ΠM(0,2,6,7) |

Proof (slide 26):

F2' = m₀ + m₂ + m₃

F2 = (m₀ + m₂ + m₃)'  
   = (m₀)' · (m₂)' · (m₃)'  (De Morgan's)  
   = M₀ · M₂ · M₃  
   = ΠM(0,2,3).

### 12.4 Complement in Canonical Forms

For the same variable order:
- F2 = Σm(1,4,5,6,7) = ΠM(0,2,3).
- F2' = Σm(0,2,3) = ΠM(1,4,5,6,7).

Changing between canonical SOP and POS does not change the function. Taking the complement does change the function.

## 13. Boolean Functions — Appendix (Slides 28–29)

A Boolean function is a logic equation with Boolean inputs and a Boolean output.

Functions given in the lecture:
- F1(x,y,z) = x · y · z'.
- F2(x,y,z) = x + y' · z.
- F3(x,y,z) = x' · y' · z + x' · y · z + x · y'.
- F4(x,y,z) = x · y' + x' · z.

Completed truth table for slide 29:

| Index | x | y | z | F1 | F2 | F3 | F4 |
|---:|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 1 | 0 | 0 | 1 | 0 | 1 | 1 | 1 |
| 2 | 0 | 1 | 0 | 0 | 0 | 0 | 0 |
| 3 | 0 | 1 | 1 | 0 | 0 | 1 | 1 |
| 4 | 1 | 0 | 0 | 0 | 1 | 1 | 1 |
| 5 | 1 | 0 | 1 | 0 | 1 | 1 | 1 |
| 6 | 1 | 1 | 0 | 1 | 1 | 0 | 0 |
| 7 | 1 | 1 | 1 | 0 | 1 | 0 | 0 |

F3 and F4 have identical output columns, so they are equivalent.

Algebraic check:
F3 = x' · z · (y' + y) + x · y'  
= x' · z + x · y' = F4.

---

## Final Exam Quick Review

| Topic | Key rule |
|---|---|
| Logic values | 0 = False; 1 = True |
| Combinational | Output depends on inputs only |
| Sequential | Output depends on inputs and current state |
| Operator precedence | NOT → AND → OR |
| Truth table rows | 2ⁿ |
| Equivalence | Same output for every input |
| Duality | Swap AND/OR and 0/1 |
| Complement | Reverse every output |
| De Morgan's | Complement each part and swap AND/OR |
| Absorption | X + X · Y = X; X · (X + Y) = X |
| Consensus | Remove the redundant consensus term |
| SOP | OR of product terms |
| POS | AND of sum terms |
| Minterm | AND of all variables; equals 1 at one row |
| Maxterm | OR of all variables; equals 0 at one row |
| Σm | Select rows where F = 1 |
| ΠM | Select rows where F = 0 |
| Canonical conversion | Use missing indices |
| Minterm / Maxterm | (mᵢ)' = Mᵢ |

**Common mistakes**
- Treating Boolean OR as ordinary addition.
- Evaluating OR before AND without parentheses.
- Confusing duality with complement.
- Forgetting to swap operators when applying De Morgan's theorem.
- Confusing standard SOP/POS with canonical SOP/POS.
- Reversing the literal rules for minterms and maxterms.
- Choosing output 0 for Σm or output 1 for ΠM.
- Using a different variable order when converting indices.

> Source note: all main concepts and the appendix are covered. Blank exercise tables from the slides are completed using the lecture's rules; the three-variable reference table and quick review are derived study aids.
