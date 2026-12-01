# General Algebra 1 — Propositional Logic and Boolean Algebra

> **Final exam revision · VGU Algebra · Basic English**
>
> Source: *General Algebra 1.pdf*, 46 PDF pages (original slides 186–231). This guide follows the slide order. Additional explanations, gate details and new practice questions are study supplements, not claims about unseen whiteboard material.

**Study format:** 28 modules · 28 worked examples · 56 practice exercises. Read the theory table, study the worked example, solve the two exercises, then open the answer key. T = true; F = false; ≡ = logical equivalence; ∴ = therefore.

## Contents

- [01 — Statements and Truth Values](#module-01-statements-and-truth-values)
- [02 — Connectives and Translation](#module-02-connectives-and-translation)
- [03 — Basic Truth Tables](#module-03-basic-truth-tables)
- [04 — Compound Truth Tables](#module-04-compound-truth-tables)
- [05 — Tautology and Contradiction](#module-05-tautology-and-contradiction)
- [06 — Logical Equivalence](#module-06-logical-equivalence)
- [07 — Logical Implication](#module-07-logical-implication)
- [08 — Order of Precedence](#module-08-order-of-precedence)
- [09 — Commutative Laws](#module-09-commutative-laws)
- [10 — Associative Laws](#module-10-associative-laws)
- [11 — Distributive Laws](#module-11-distributive-laws)
- [12 — Idempotent Laws](#module-12-idempotent-laws)
- [13 — Absorption Laws](#module-13-absorption-laws)
- [14 — Complementation Laws](#module-14-complementation-laws)
- [15 — Law of Involution (Double Complementation)](#module-15-law-of-involution-double-complementation)
- [16 — De Morgan's Laws](#module-16-de-morgans-laws)
- [17 — Identity Elements and Constants](#module-17-identity-elements-and-constants)
- [18 — Logic Gates](#module-18-logic-gates)
- [19 — Validity of Arguments](#module-19-validity-of-arguments)
- [20 — Rule of Inference: Addition](#module-20-rule-of-inference-addition)
- [21 — Rule of Inference: Simplification](#module-21-rule-of-inference-simplification)
- [22 — Rule of Inference: Modus Ponens](#module-22-rule-of-inference-modus-ponens)
- [23 — Rule of Inference: Modus Tollens](#module-23-rule-of-inference-modus-tollens)
- [24 — Rule of Inference: Hypothetical Syllogism](#module-24-rule-of-inference-hypothetical-syllogism)
- [25 — Rule of Inference: Disjunctive Syllogism](#module-25-rule-of-inference-disjunctive-syllogism)
- [26 — Multi-step Inference: Direct Conclusions](#module-26-multi-step-inference-direct-conclusions)
- [27 — Multi-step Inference: Conditional Conclusions](#module-27-multi-step-inference-conditional-conclusions)
- [28 — Fallacies](#module-28-fallacies)

---

## Module 01: Statements and Truth Values

*Source: pp. 2–5 (slides 187–190).*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Statement (proposition)** | A sentence that has a definite truth value: T (true) or F (false). |
| **Simple statement** | Contains no logical connective. |
| **Compound statement** | Contains one or more logical connectives. |
| **Not a statement** | Questions, commands, or open sentences whose truth is not fixed. |
| **Application** | Propositional algebra studies Boolean values; it is useful in circuits, program specifications and computer architecture. |

### 2. Worked Example

**Question:** Classify “7 is even,” “Close the door,” and “2 + 3 = 5 and 4 > 1.”

**Solution:** 7 is even: simple statement, F. Close the door: command, not a statement. The last sentence joins two true statements with AND, so it is compound and T.

### 3. Practice Exercises

**Exercise 1 — Basic:** Classify “9 is prime,” “What time is it?” and “10 > 3.”

**Exercise 2 — Intermediate:** Classify “5 is odd or 5 is even,” “Please sit down,” and “x + 2 = 7” (x is not specified).

<details>
<summary>Check answers (open after solving)</summary>

1. Simple F; not a statement; simple T.
2. Compound T; not a statement; open sentence, not a proposition until x is fixed.

</details>

---

## Module 02: Connectives and Translation

*Source: pp. 4–11 (189–196).*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Negation (NOT)** | ¬p: not p. |
| **Conjunction (AND)** | p ∧ q: both p and q. |
| **Disjunction (OR)** | p ∨ q: at least one is true; both may be true (inclusive OR). |
| **Conditional** | p ⇒ q: if p then q; q if p; p only if q; p is sufficient for q; q is necessary for p. |
| **Biconditional** | p ⇔ q: p if and only if q; both directions are required. |
| **Method** | Define each simple statement, then identify the connective and its direction. The symbols → and ⇒ are used for conditional in the slides. |

### 2. Worked Example

**Question:** Let p = “I submit the assignment” and q = “I receive credit.” Translate “I receive credit only if I submit the assignment.”

**Solution:** “Only if” introduces the necessary condition. Receiving credit is the hypothesis q, submitting is the necessary condition p. Therefore q ⇒ p, not p ⇒ q.

### 3. Practice Exercises

**Exercise 1 — Basic:** Let p = “It rains,” q = “It is cold.” Translate ¬p ∧ q and p ∨ q into English.

**Exercise 2 — Intermediate:** Let p = “I pass,” q = “I study.” Translate “Studying is sufficient for passing” and “I pass if and only if I study.”

<details>
<summary>Check answers (open after solving)</summary>

1. It does not rain and it is cold; it rains or it is cold (or both).
2. q ⇒ p; p ⇔ q.

</details>

---

## Module 03: Basic Truth Tables

*Source: pp. 12–16 (197–201).*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Truth table** | Lists the output for every assignment of T and F. |
| **NOT** | ¬T = F; ¬F = T. |
| **AND** | True only if both inputs are true. |
| **OR** | False only if both inputs are false. |
| **Conditional** | False only when p = T and q = F. |
| **Biconditional** | True only when both inputs have the same value. |
| **Method** | For two variables use rows TT, TF, FT, FF; calculate one connective at a time. |

**Reference truth table**

| p | q | ¬p | p ∧ q | p ∨ q | p ⇒ q | p ⇔ q |
|---|---|---|---|---|---|---|
| T | T | F | T | T | T | T |
| T | F | F | F | T | F | F |
| F | T | T | F | T | T | F |
| F | F | T | F | F | T | T |

### 2. Worked Example

**Question:** Construct the truth table of p ∧ ¬q.

**Solution:** First negate q, then AND it with p.

| p | q | ¬q | p ∧ ¬q |
|---|---|---|---|
| T | T | F | F |
| T | F | T | T |
| F | T | F | F |
| F | F | T | F |

Only p = T, q = F gives T.

### 3. Practice Exercises

**Exercise 1 — Basic:** Construct a truth table for ¬p ∨ q.

**Exercise 2 — Intermediate:** Construct a truth table for ¬(p ⇔ q).

<details>
<summary>Check answers (open after solving)</summary>

1. TT, TF, FT, FF outputs: T, F, T, T.
2. F, T, T, F.

</details>

---

## Module 04: Compound Truth Tables

*Source: pp. 17–21 (202–206).*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Number of rows** | n different variables give 2ⁿ assignments (e.g. 3 variables → 8 rows). |
| **Row order** | For p, q, r: TTT, TTF, TFT, TFF, FTT, FTF, FFT, FFF. |
| **Method** | Make columns for each subexpression. Evaluate inner expressions first; use their values to evaluate the outer connective. |
| **Check** | Include every assignment exactly once. Do not skip rows even if an expression seems obvious. |

### 2. Worked Example

**Question:** Construct the truth table of (p ⇒ q) ⇒ (q ∨ r).

**Solution:** Evaluate p ⇒ q and q ∨ r separately, then apply the outer conditional.

| p | q | r | p ⇒ q | q ∨ r | Result |
|---|---|---|---|---|---|
| T | T | T | T | T | T |
| T | T | F | T | T | T |
| T | F | T | F | T | T |
| T | F | F | F | F | T |
| F | T | T | T | T | T |
| F | T | F | T | T | T |
| F | F | T | T | T | T |
| F | F | F | T | F | F |

Only the last row is false.

### 3. Practice Exercises

**Exercise 1 — Basic:** Build a complete truth table for (p ∧ q) ∨ r.

**Exercise 2 — Intermediate:** Build a complete truth table for (p ∨ ¬q) ⇒ (r ∧ p).

<details>
<summary>Check answers (open after solving)</summary>

1. T, T, T, F, T, F, T, F.
2. T, F, T, F, T, T, F, F.

</details>

---

## Module 05: Tautology and Contradiction

*Source: p. 22 (207).*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Tautology** | Logically true: every output is T. |
| **Contradiction** | Logically false: every output is F. |
| **Contingent statement (extra term)** | Some rows T, some F; neither a tautology nor a contradiction. |
| **Method** | Complete the truth table and inspect its final column. |

### 2. Worked Example

**Question:** Classify p ∨ ¬p.

**Solution:** If p = T then ¬p = F and the OR is T. If p = F then ¬p = T and the OR is T. Both possible rows are T; therefore it is a tautology.

### 3. Practice Exercises

**Exercise 1 — Basic:** Classify q ∧ ¬q.

**Exercise 2 — Intermediate:** Classify (p ⇒ q) ∧ p.

<details>
<summary>Check answers (open after solving)</summary>

1. Contradiction.
2. Neither: it is true for p = q = T, false in the other rows.

</details>

---

## Module 06: Logical Equivalence

*Source: pp. 23–25 (208–210).*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Definition** | r and s are logically equivalent if their truth tables match in every row. |
| **Test** | r ⇔ s must be a tautology. |
| **Two-variable functions** | Four input rows, each with two possible output values: 2⁴ = 16 distinct output columns, but infinitely many formulas. |
| **Important equivalence** | p ⇒ q is equivalent to ¬p ∨ q. |
| **Notation** | Here ≡ means logical equivalence (the slides often write ⇔ between equivalent formulas). |

### 2. Worked Example

**Question:** Prove p ⇒ q ≡ ¬p ∨ q.

**Solution:** Compare the final columns.

| p | q | p ⇒ q | ¬p ∨ q |
|---|---|---|---|
| T | T | T | T |
| T | F | F | F |
| F | T | T | T |
| F | F | T | T |

They match in every row, so the formulas are equivalent.

### 3. Practice Exercises

**Exercise 1 — Basic:** Use truth tables to test p ∧ q ≡ q ∧ p.

**Exercise 2 — Intermediate:** Use truth tables to test p ⇒ q ≡ q ⇒ p.

<details>
<summary>Check answers (open after solving)</summary>

1. Yes: T, F, F, F for both.
2. No: p=T, q=F makes the first F and the second T.

</details>

---

## Module 07: Logical Implication

*Source: p. 26 (211).*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Definition** | r logically implies s if s is true whenever r is true. |
| **Tautology test** | r implies s exactly when r ⇒ s is a tautology. |
| **Counterexample** | One row r = T and s = F disproves implication. |
| **Application** | A theorem's hypotheses imply its conclusion; the conclusion is logically deducible from the hypotheses. |
| **Warning** | A conditional formula need not be a tautology; logical implication is a claim about all assignments. |

### 2. Worked Example

**Question:** Does p ∧ q logically imply p?

**Solution:** If p ∧ q is true, both p and q are true, so p is true. If p ∧ q is false, the conditional is automatically true. Thus (p ∧ q) ⇒ p is a tautology.

### 3. Practice Exercises

**Exercise 1 — Basic:** Does p logically imply p ∨ q? Justify.

**Exercise 2 — Intermediate:** Does p ∨ q logically imply p? Justify.

<details>
<summary>Check answers (open after solving)</summary>

1. Yes: when p is T the OR is T.
2. No: p=F, q=T is a counterexample.

</details>

---

## Module 08: Order of Precedence

*Source: pp. 27–31 (212–216).*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **1 (highest)** | ¬ negation |
| **2** | ∧ conjunction |
| **3** | ∨ disjunction |
| **4** | ⇒ conditional |
| **5 (lowest)** | ⇔ biconditional |
| **Parentheses** | Evaluate grouped expressions first. Use parentheses to remove ambiguity, especially with repeated conditionals. |
| **Reading rules** | ¬p ∧ q means (¬p) ∧ q; p ∧ q ∨ r means (p ∧ q) ∨ r; p ∨ q ⇒ r means (p ∨ q) ⇒ r; p ⇒ q ⇔ r means (p ⇒ q) ⇔ r. |

### 2. Worked Example

**Question:** Add parentheses to ¬p ∧ q ∨ r ⇒ s ⇔ t.

**Solution:** Negate p first; join with q using AND; join with r using OR; apply conditional to s; apply biconditional to t. Fully grouped: (((((¬p) ∧ q) ∨ r) ⇒ s) ⇔ t).

### 3. Practice Exercises

**Exercise 1 — Basic:** Add parentheses to p ∨ q ∧ ¬r.

**Exercise 2 — Intermediate:** Add parentheses to p ⇒ q ∨ r ⇔ ¬s.

<details>
<summary>Check answers (open after solving)</summary>

1. p ∨ (q ∧ (¬r)).
2. (p ⇒ (q ∨ r)) ⇔ (¬s).

</details>

---

## Module 09: Commutative Laws

*Source: p. 32 (217).*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **AND** | p ∧ q ≡ q ∧ p. |
| **OR** | p ∨ q ≡ q ∨ p. |
| **Use** | Change the order of operands to match another expression. |
| **Warning** | Do not swap the two sides of a conditional in general. |

### 2. Worked Example

**Question:** Rewrite (q ∨ p) ∧ r with p first in the OR.

**Solution:** Apply the commutative OR law inside the parentheses: (q ∨ p) ∧ r ≡ (p ∨ q) ∧ r.

### 3. Practice Exercises

**Exercise 1 — Basic:** Rewrite q ∧ p with p first.

**Exercise 2 — Intermediate:** Reorder r ∨ (q ∧ p) so the AND group comes first and p comes before q.

<details>
<summary>Check answers (open after solving)</summary>

1. p ∧ q.
2. (p ∧ q) ∨ r.

</details>

---

## Module 10: Associative Laws

*Source: p. 33 (218).*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **AND** | p ∧ (q ∧ r) ≡ (p ∧ q) ∧ r. |
| **OR** | p ∨ (q ∨ r) ≡ (p ∨ q) ∨ r. |
| **Use** | Change grouping when the same connective joins three or more operands. |
| **Warning** | Association changes grouping, not order; do not mix AND with OR. |

### 2. Worked Example

**Question:** Regroup p ∧ (q ∧ r) so p and q are grouped first.

**Solution:** Use associativity of AND: p ∧ (q ∧ r) ≡ (p ∧ q) ∧ r.

### 3. Practice Exercises

**Exercise 1 — Basic:** Regroup p ∨ (q ∨ r) to the left.

**Exercise 2 — Intermediate:** Regroup ((p ∧ q) ∧ r) ∧ s so p is outside and q is outside the r,s group.

<details>
<summary>Check answers (open after solving)</summary>

1. (p ∨ q) ∨ r.
2. p ∧ (q ∧ (r ∧ s)).

</details>

---

## Module 11: Distributive Laws

*Source: p. 34 (219).*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **AND over OR** | p ∧ (q ∨ r) ≡ (p ∧ q) ∨ (p ∧ r). |
| **OR over AND** | p ∨ (q ∧ r) ≡ (p ∨ q) ∧ (p ∨ r). |
| **Use** | Expand an expression or factor out the common operand in reverse. |
| **Warning** | Both distributive laws are valid in propositional algebra. |

### 2. Worked Example

**Question:** Expand p ∨ (q ∧ r).

**Solution:** OR distributes over AND. Copy p into both groups and connect the groups by AND: (p ∨ q) ∧ (p ∨ r).

### 3. Practice Exercises

**Exercise 1 — Basic:** Expand a ∧ (b ∨ c).

**Exercise 2 — Intermediate:** Factor (p ∨ q) ∧ (p ∨ r).

<details>
<summary>Check answers (open after solving)</summary>

1. (a ∧ b) ∨ (a ∧ c).
2. p ∨ (q ∧ r).

</details>

---

## Module 12: Idempotent Laws

*Source: p. 35 (220).*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **AND** | p ∧ p ≡ p. |
| **OR** | p ∨ p ≡ p. |
| **Use** | Remove repeated identical operands, including repeated compound formulas. |
| **Terminology** | The slide also labels these laws “Tautology”; the law as an equivalence is always true, but p itself need not be a tautology. |

### 2. Worked Example

**Question:** Simplify (p ∨ q) ∧ (p ∨ q).

**Solution:** Set A = p ∨ q. The expression is A ∧ A ≡ A by idempotence. Result: p ∨ q.

### 3. Practice Exercises

**Exercise 1 — Basic:** Simplify q ∨ q.

**Exercise 2 — Intermediate:** Simplify (p ∧ r) ∨ (p ∧ r).

<details>
<summary>Check answers (open after solving)</summary>

1. q.
2. p ∧ r.

</details>

---

## Module 13: Absorption Laws

*Source: p. 36 (221).*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **AND form** | p ∧ (p ∨ q) ≡ p. |
| **OR form** | p ∨ (p ∧ q) ≡ p. |
| **Use** | Remove a nested group that already contains the outer operand. |
| **Warning** | The outer operand must be repeated unchanged inside the group. |

### 2. Worked Example

**Question:** Simplify p ∨ (p ∧ q).

**Solution:** If p is T, the outer OR is T. If p is F, p ∧ q is F and the OR is F. Therefore the result is exactly p (absorption).

### 3. Practice Exercises

**Exercise 1 — Basic:** Simplify r ∧ (r ∨ s).

**Exercise 2 — Intermediate:** Simplify (p ∧ q) ∨ ((p ∧ q) ∧ r).

<details>
<summary>Check answers (open after solving)</summary>

1. r.
2. p ∧ q.

</details>

---

## Module 14: Complementation Laws

*Source: p. 37 (222).*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **AND** | p ∧ ¬p ≡ F (contradiction). |
| **OR** | p ∨ ¬p ≡ T (tautology). |
| **Use** | An expression and its exact negation cancel to a constant under AND or OR. |
| **Warning** | p and ¬q are not complements unless q equals p. |

### 2. Worked Example

**Question:** Simplify (p ∧ q) ∨ ¬(p ∧ q).

**Solution:** Let A = p ∧ q. The expression is A ∨ ¬A ≡ T, by complementation.

### 3. Practice Exercises

**Exercise 1 — Basic:** Simplify r ∧ ¬r.

**Exercise 2 — Intermediate:** Simplify (p ∨ q) ∧ ¬(p ∨ q).

<details>
<summary>Check answers (open after solving)</summary>

1. F.
2. F.

</details>

---

## Module 15: Law of Involution (Double Complementation)

*Source: p. 38 (223).*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Rule** | ¬¬p ≡ p. |
| **Use** | Remove two consecutive negations of the same expression. |
| **Reason** | NOT reverses T/F; applying it twice restores the original value. |
| **Warning** | Keep an unmatched negation when the number of negations is odd. |

### 2. Worked Example

**Question:** Simplify ¬¬(p ∨ q).

**Solution:** Let A = p ∨ q. Then ¬¬A ≡ A by double complementation. Result: p ∨ q.

### 3. Practice Exercises

**Exercise 1 — Basic:** Simplify ¬¬¬p.

**Exercise 2 — Intermediate:** Simplify ¬¬(¬¬p ∧ q).

<details>
<summary>Check answers (open after solving)</summary>

1. ¬p.
2. p ∧ q.

</details>

---

## Module 16: De Morgan's Laws

*Source: p. 39 (224).*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Negate OR** | ¬(p ∨ q) ≡ ¬p ∧ ¬q. |
| **Negate AND** | ¬(p ∧ q) ≡ ¬p ∨ ¬q. |
| **Use** | Move negation inside a group (or pull negations out in reverse). |
| **Method** | Negate every operand and swap AND ↔ OR. Repeat for nested groups. |
| **Warning** | Do not keep the old connective or negate only one operand. |

### 2. Worked Example

**Question:** Remove the outer negation in ¬(p ∧ (q ∨ r)).

**Solution:** Apply De Morgan to the outer AND: ¬p ∨ ¬(q ∨ r). Apply it again to the inner OR: ¬p ∨ (¬q ∧ ¬r).

### 3. Practice Exercises

**Exercise 1 — Basic:** Rewrite ¬(p ∨ q) with negations on the variables.

**Exercise 2 — Intermediate:** Rewrite ¬(p ∨ (q ∧ ¬r)) with negations only on variables.

<details>
<summary>Check answers (open after solving)</summary>

1. ¬p ∧ ¬q.
2. ¬p ∧ (¬q ∨ r).

</details>

---

## Module 17: Identity Elements and Constants

*Source: p. 40 (225).*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **OR with T** | p ∨ T ≡ T. |
| **OR with F** | p ∨ F ≡ p (F is the OR identity). |
| **AND with T** | p ∧ T ≡ p (T is the AND identity). |
| **AND with F** | p ∧ F ≡ F. |
| **Use** | Remove neutral constants or replace a group with its forced constant value. |
| **Warning** | T is the identity for AND, not OR; F is the identity for OR, not AND. |

### 2. Worked Example

**Question:** Simplify (p ∨ F) ∧ (q ∨ T).

**Solution:** p ∨ F ≡ p; q ∨ T ≡ T. Hence p ∧ T ≡ p.

### 3. Practice Exercises

**Exercise 1 — Basic:** Simplify (p ∧ T) ∨ F.

**Exercise 2 — Intermediate:** Simplify (p ∨ T) ∧ (q ∧ F).

<details>
<summary>Check answers (open after solving)</summary>

1. p.
2. F.

</details>

---

## Module 18: Logic Gates

*Source: p. 41 (226).*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Source scope** | The slide lists six gates; details were taught on the whiteboard and are not in the PDF. The definitions and table below are supplementary standard Boolean logic. |
| **NOT** | ¬p, one input; output is inverted. |
| **AND** | p ∧ q: both inputs 1. |
| **OR** | p ∨ q: at least one input 1. |
| **NAND** | ¬(p ∧ q): NOT of AND. |
| **NOR** | ¬(p ∨ q): NOT of OR. |
| **XOR** | (p ∧ ¬q) ∨ (¬p ∧ q): exactly one input 1. |
| **Digital values** | 1 = T, 0 = F. Evaluate a circuit from inputs to outputs. |

**Gate truth table** (NOT uses p only)

| p | q | NOT p | AND | OR | NAND | NOR | XOR |
|---|---|---|---|---|---|---|---|
| 0 | 0 | 1 | 0 | 0 | 1 | 1 | 0 |
| 0 | 1 | 1 | 0 | 1 | 1 | 0 | 1 |
| 1 | 0 | 0 | 0 | 1 | 1 | 0 | 1 |
| 1 | 1 | 0 | 1 | 1 | 0 | 0 | 0 |

### 2. Worked Example

**Question:** Find the output of an AND gate followed by NOT for inputs 1, 1.

**Solution:** The AND stage produces 1. NOT changes 1 to 0. The combined circuit is NAND.

~~~text
p = 1 ─┐
       AND ── 1 ── NOT ── 0
q = 1 ─┘
~~~

### 3. Practice Exercises

**Exercise 1 — Basic:** Find the OR, NOR and XOR outputs for p=1, q=0.

**Exercise 2 — Intermediate:** Find the final output of XOR(p,q) AND NOT(r) for p=1, q=1, r=0.

<details>
<summary>Check answers (open after solving)</summary>

1. OR=1, NOR=0, XOR=1.
2. XOR(1,1)=0; NOT(0)=1; 0 AND 1=0.

</details>

---

## Module 19: Validity of Arguments

*Source: p. 42 (227).*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Argument** | A sequence of premises (hypotheses) followed by a conclusion. |
| **Valid argument** | Whenever all premises are true, the conclusion is true. |
| **Tautology test** | (P₁ ∧ P₂ ∧ … ∧ Pₙ) ⇒ C is a tautology. |
| **Fallacy** | An invalid argument; a row with all premises T and conclusion F disproves validity. |
| **Warning** | Validity concerns logical form, not whether premises are true in real life. |

### 2. Worked Example

**Question:** Test the argument p, q; therefore p ∧ q.

**Solution:** If both premises are true, p ∧ q is true. For every other row at least one premise is false, so the implication is true. The argument is valid.

### 3. Practice Exercises

**Exercise 1 — Basic:** Test p ∧ q; therefore q.

**Exercise 2 — Intermediate:** Test p ∨ q; therefore q.

<details>
<summary>Check answers (open after solving)</summary>

1. Valid: a true conjunction requires q to be true.
2. Invalid: p=T, q=F.

</details>

---

## Module 20: Rule of Inference: Addition

*Source: p. 43 (228).*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Premise** | p |
| **Conclusion** | ∴ p ∨ q |
| **Tautology** | p ⇒ (p ∨ q). |
| **Use** | Introduce an OR statement when one side is known true. |
| **Warning** | The new side need not be true; cannot infer an AND this way. |

### 2. Worked Example

**Question:** Given “I passed Algebra,” derive an OR conclusion with “I passed Calculus.”

**Solution:** Let p = passed Algebra, q = passed Calculus. From p, infer p ∨ q by Addition. Thus I passed Algebra or Calculus (or both).

### 3. Practice Exercises

**Exercise 1 — Basic:** Given r, infer a disjunction using s.

**Exercise 2 — Intermediate:** Given ¬p, infer a disjunction using q.

<details>
<summary>Check answers (open after solving)</summary>

1. r ∨ s.
2. ¬p ∨ q.

</details>

---

## Module 21: Rule of Inference: Simplification

*Source: p. 43 (228).*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Premise** | p ∧ q |
| **Conclusion** | ∴ p (or q by symmetry) |
| **Tautology** | (p ∧ q) ⇒ p. |
| **Use** | Extract an individual true component from an AND statement. |
| **Warning** | Cannot extract one true side from OR without more information. |

### 2. Worked Example

**Question:** Given “The program compiles and runs,” derive “The program runs.”

**Solution:** Let p = compiles, q = runs. The premise is p ∧ q. Both are true; therefore q by Simplification.

### 3. Practice Exercises

**Exercise 1 — Basic:** From a ∧ b, derive a.

**Exercise 2 — Intermediate:** From ¬p ∧ q, derive ¬p.

<details>
<summary>Check answers (open after solving)</summary>

1. a, by Simplification.
2. ¬p, by Simplification.

</details>

---

## Module 22: Rule of Inference: Modus Ponens

*Source: p. 43 (228).*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Premises** | p; p ⇒ q |
| **Conclusion** | ∴ q |
| **Tautology** | [p ∧ (p ⇒ q)] ⇒ q. |
| **Use** | Apply a conditional when its hypothesis is known true. |
| **Warning** | Knowing q does not allow you to infer p. |

### 2. Worked Example

**Question:** If I study, I pass. I study. What follows?

**Solution:** Let p = study, q = pass. Premises: p ⇒ q and p. Apply Modus Ponens: q. Therefore I pass.

### 3. Practice Exercises

**Exercise 1 — Basic:** Given r ⇒ s and r, infer a conclusion.

**Exercise 2 — Intermediate:** Given (p ∧ q) ⇒ r and p ∧ q, infer a conclusion.

<details>
<summary>Check answers (open after solving)</summary>

1. s.
2. r.

</details>

---

## Module 23: Rule of Inference: Modus Tollens

*Source: p. 43 (228).*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Premises** | ¬q; p ⇒ q |
| **Conclusion** | ∴ ¬p |
| **Tautology** | [¬q ∧ (p ⇒ q)] ⇒ ¬p. |
| **Use** | Reject a hypothesis when its required consequence is false. |
| **Warning** | ¬p alone does not imply ¬q. |

### 2. Worked Example

**Question:** If the battery works, the device starts. The device does not start. What follows?

**Solution:** Let p = battery works, q = device starts. Given p ⇒ q and ¬q, use Modus Tollens to infer ¬p. Therefore the battery does not work (under the given conditional).

### 3. Practice Exercises

**Exercise 1 — Basic:** Given a ⇒ b and ¬b, infer a conclusion.

**Exercise 2 — Intermediate:** Given r ⇒ (p ∧ q) and ¬(p ∧ q), infer a conclusion.

<details>
<summary>Check answers (open after solving)</summary>

1. ¬a.
2. ¬r.

</details>

---

## Module 24: Rule of Inference: Hypothetical Syllogism

*Source: p. 43 (228).*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Premises** | p ⇒ q; q ⇒ r |
| **Conclusion** | ∴ p ⇒ r |
| **Tautology** | [(p ⇒ q) ∧ (q ⇒ r)] ⇒ (p ⇒ r). |
| **Use** | Connect conditional statements in a chain when the middle statement matches. |
| **Warning** | The rule produces a conditional, not r by itself. |

### 2. Worked Example

**Question:** If I study, I pass. If I pass, I graduate. What follows?

**Solution:** Let p = study, q = pass, r = graduate. Given p ⇒ q and q ⇒ r, use Hypothetical Syllogism to derive p ⇒ r. If I study, I graduate.

### 3. Practice Exercises

**Exercise 1 — Basic:** Given a ⇒ b and b ⇒ c, infer a conclusion.

**Exercise 2 — Intermediate:** Given p ⇒ q, q ⇒ r, r ⇒ s, infer a conditional from p to s.

<details>
<summary>Check answers (open after solving)</summary>

1. a ⇒ c.
2. p ⇒ r, then p ⇒ s.

</details>

---

## Module 25: Rule of Inference: Disjunctive Syllogism

*Source: p. 43 (228).*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Premises** | ¬p; p ∨ q |
| **Conclusion** | ∴ q |
| **Tautology** | [(p ∨ q) ∧ ¬p] ⇒ q. |
| **Symmetric form** | p ∨ q and ¬q imply p. |
| **Use** | Eliminate a false alternative from an inclusive OR. |
| **Warning** | A true alternative does not prove the other alternative false. |

### 2. Worked Example

**Question:** The file is on disk A or disk B. It is not on disk A. What follows?

**Solution:** Let p = on disk A, q = on disk B. Given p ∨ q and ¬p, infer q using Disjunctive Syllogism.

### 3. Practice Exercises

**Exercise 1 — Basic:** Given r ∨ s and ¬r, infer a conclusion.

**Exercise 2 — Intermediate:** Given (p ∧ q) ∨ r and ¬r, infer a conclusion.

<details>
<summary>Check answers (open after solving)</summary>

1. s.
2. p ∧ q.

</details>

---

## Module 26: Multi-step Inference: Direct Conclusions

*Source: p. 44 (229).*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Step 1** | Assign variables to each simple statement. |
| **Step 2** | Translate the premises and desired conclusion into symbols; 'only if' introduces the necessary condition. |
| **Step 3** | Use valid inference rules one at a time; cite the rule and premises used. |
| **Step 4** | Stop when the exact conclusion is reached. Do not assume unprovided facts. |

### 2. Worked Example

**Question:** Given: It is not sunny and is cold; we swim only if it is sunny; if we do not swim, we play soccer; if we play soccer, we go home by sunset. Prove that we go home by sunset.

**Solution:** Let s = sunny, c = cold, w = swim, f = play soccer, h = go home by sunset.

| Step | Statement | Reason |
|---|---|---|
| 1 | ¬s ∧ c | Premise |
| 2 | w ⇒ s | Premise |
| 3 | ¬w ⇒ f | Premise |
| 4 | f ⇒ h | Premise |
| 5 | ¬s | Simplification (1) |
| 6 | ¬w | Modus Tollens (2,5) |
| 7 | f | Modus Ponens (3,6) |
| 8 | h | Modus Ponens (4,7) |

The required conclusion h follows.

### 3. Practice Exercises

**Exercise 1 — Basic:** Given p ∧ q, p ⇒ r, r ⇒ s, prove s.

**Exercise 2 — Intermediate:** Given a ∨ b, ¬a, c ⇒ ¬b, ¬c ⇒ d, prove d.

<details>
<summary>Check answers (open after solving)</summary>

1. Simplify to p; MP gives r; MP gives s.
2. DS gives b = ¬¬b; MT on c ⇒ ¬b gives ¬c; MP gives d.

</details>

---

## Module 27: Multi-step Inference: Conditional Conclusions

*Source: p. 45 (230).*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Target** | To prove A ⇒ B, a direct proof can temporarily assume A and derive B from it and the premises. |
| **Method** | Use Modus Tollens and Modus Ponens inside the proof or chain known conditionals using Hypothetical Syllogism. |
| **Finish** | State the conditional A ⇒ B, not B alone. |
| **Supplementary method** | The temporary-assumption proof technique is made explicit here to explain the exercise on slide 230. |

### 2. Worked Example

**Question:** Given: If you email me, I finish the program; if you do not email, I go to bed early; if I go to bed early, I jog tomorrow. Prove: If I do not finish the program, I jog tomorrow.

**Solution:** Let e = email, f = finish program, b = bed early, j = jog. Premises: e ⇒ f, ¬e ⇒ b, b ⇒ j.

| Step | Statement | Reason |
|---|---|---|
| 1 | ¬f | Temporary assumption |
| 2 | ¬e | Modus Tollens using e ⇒ f |
| 3 | b | Modus Ponens using ¬e ⇒ b |
| 4 | j | Modus Ponens using b ⇒ j |
| 5 | ¬f ⇒ j | Conditional conclusion; release assumption |

Thus the desired conditional follows.

### 3. Practice Exercises

**Exercise 1 — Basic:** Given p ⇒ q and ¬p ⇒ r, prove ¬q ⇒ r.

**Exercise 2 — Intermediate:** Given a ⇒ b, ¬a ⇒ c, c ⇒ d, prove ¬b ⇒ d.

<details>
<summary>Check answers (open after solving)</summary>

1. Assume ¬q; MT gives ¬p; MP gives r; conclude ¬q ⇒ r.
2. Assume ¬b; MT gives ¬a; MP gives c then d; conclude ¬b ⇒ d.

</details>

---

## Module 28: Fallacies

*Source: p. 46 (231).*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Affirming the conclusion** | Invalid: p ⇒ q, q; ∴ p. Formula [(p ⇒ q) ∧ q] ⇒ p is not a tautology. |
| **Denying the hypothesis** | Invalid: p ⇒ q, ¬p; ∴ ¬q. Formula [(p ⇒ q) ∧ ¬p] ⇒ ¬q is not a tautology. |
| **Counterexample for both** | p=F, q=T makes the premises true and the conclusion false. |
| **Compare valid rules** | Modus Ponens uses p; Modus Tollens uses ¬q. |
| **Method** | Identify the form, then give a counterexample rather than trusting a plausible sentence. |

### 2. Worked Example

**Question:** If it rains, the ground is wet. The ground is wet. Therefore it rains. Is the argument valid?

**Solution:** Let p = rains, q = ground wet. The form is p ⇒ q, q; ∴ p. It affirms the conclusion. If p=F and q=T (e.g., a sprinkler made the ground wet), both premises are true but the conclusion is false. Invalid.

### 3. Practice Exercises

**Exercise 1 — Basic:** Given p ⇒ q and ¬p, someone concludes ¬q. Name the fallacy and give a counterexample.

**Exercise 2 — Intermediate:** Given p ⇒ q and ¬q, someone concludes ¬p. Is it a fallacy? Explain.

<details>
<summary>Check answers (open after solving)</summary>

1. Denying the hypothesis; p=F, q=T.
2. No. It is valid Modus Tollens; if p were true, q would have to be true.

</details>

---

