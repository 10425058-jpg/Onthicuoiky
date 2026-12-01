# General Algebra 2 — Set Theory and Relations

> **VGU Algebra · Final exam revision · Basic English**
>
> Source: *General Algebra 2.pdf*, 71 PDF pages (original slides 232–302). Page references below refer to PDF page numbers. Worked solutions, additional examples, diagrams and explicit proof details are study supplements. Source inconsistencies are identified rather than silently copied.

**Format:** 45 modules · 45 worked examples · 90 practice exercises. Read each theory table, study the worked example, solve the two exercises, then open the answer key.

**Notation:** [101;010] represents a matrix with rows 1 0 1 and 0 1 0. Superscript c means complement, ∖ means set difference, and ⊙ is Boolean matrix multiplication.

## Contents

- [01 — Sets, Membership and Equality](#module-01-sets-membership-and-equality)
- [02 — Subsets and Cardinality](#module-02-subsets-and-cardinality)
- [03 — Set-builder Notation and Infinite Sets](#module-03-set-builder-notation-and-infinite-sets)
- [04 — Complement](#module-04-complement)
- [05 — Union](#module-05-union)
- [06 — Intersection and Disjoint Sets](#module-06-intersection-and-disjoint-sets)
- [07 — Difference and Symmetric Difference](#module-07-difference-and-symmetric-difference)
- [08 — Cartesian Products](#module-08-cartesian-products)
- [09 — Computer Representation of Sets](#module-09-computer-representation-of-sets)
- [10 — Power Sets and Binary Counting](#module-10-power-sets-and-binary-counting)
- [11 — Binary Relations](#module-11-binary-relations)
- [12 — Reflexive Relations](#module-12-reflexive-relations)
- [13 — Symmetric Relations](#module-13-symmetric-relations)
- [14 — Antisymmetric Relations](#module-14-antisymmetric-relations)
- [15 — Transitive Relations](#module-15-transitive-relations)
- [16 — Equivalence Relations: Property Test](#module-16-equivalence-relations-property-test)
- [17 — Directed Graph Representation](#module-17-directed-graph-representation)
- [18 — Zero-one Matrix Operations](#module-18-zero-one-matrix-operations)
- [19 — Boolean Matrix Product](#module-19-boolean-matrix-product)
- [20 — Boolean Matrix Powers](#module-20-boolean-matrix-powers)
- [21 — Combining Relations: Set Operations and Inverse](#module-21-combining-relations-set-operations-and-inverse)
- [22 — Composition of Relations](#module-22-composition-of-relations)
- [23 — Relation Matrices](#module-23-relation-matrices)
- [24 — Relation Operations via Boolean Matrices](#module-24-relation-operations-via-boolean-matrices)
- [25 — Testing Relation Properties from Matrices](#module-25-testing-relation-properties-from-matrices)
- [26 — Counting Relations with Properties](#module-26-counting-relations-with-properties)
- [27 — Partitions of a Set](#module-27-partitions-of-a-set)
- [28 — Finding Equivalence Classes](#module-28-finding-equivalence-classes)
- [29 — Constructing an Equivalence Relation from a Partition](#module-29-constructing-an-equivalence-relation-from-a-partition)
- [30 — Counting Equivalence Relations](#module-30-counting-equivalence-relations)
- [31 — Reflexive Closure](#module-31-reflexive-closure)
- [32 — Symmetric Closure](#module-32-symmetric-closure)
- [33 — Antisymmetry and the Closure Caveat](#module-33-antisymmetry-and-the-closure-caveat)
- [34 — Transitive Closure and Connectivity](#module-34-transitive-closure-and-connectivity)
- [35 — Transitive Closure Using Boolean Powers](#module-35-transitive-closure-using-boolean-powers)
- [36 — Warshall's Algorithm](#module-36-warshalls-algorithm)
- [37 — Partial Orders and Posets](#module-37-partial-orders-and-posets)
- [38 — Comparable Elements and Total Orders](#module-38-comparable-elements-and-total-orders)
- [39 — Lexicographic Order on Cartesian Products](#module-39-lexicographic-order-on-cartesian-products)
- [40 — Hasse Diagrams and Covering Relations](#module-40-hasse-diagrams-and-covering-relations)
- [41 — n-ary Relations and Database Records](#module-41-n-ary-relations-and-database-records)
- [42 — Primary and Composite Keys](#module-42-primary-and-composite-keys)
- [43 — Selection Operator](#module-43-selection-operator)
- [44 — Projection Operator](#module-44-projection-operator)
- [45 — Join Operator](#module-45-join-operator)

---

## Module 01: Sets, Membership and Equality

*Source: PDF pp. 2–4.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Set** | A collection of objects (elements); write it using braces { }. |
| **Membership** | x ∈ A means x is an element; x ∉ A means it is not. |
| **Equality** | A = B exactly when they have the same elements. Order and repetition do not matter. |
| **Elements** | Objects may be different types, including other sets. |
| **Empty set** | ∅ = {}; has no elements. {∅} has one element. |

### 2. Worked Example

**Question:** Given A = {3,1,3,{2}}, B = {{2},1,3}, determine equality and membership of 2.

**Solution:** Remove repetitions and ignore order: A = B = {1,3,{2}}. The set {2} is an element, but the number 2 is not. Therefore {2} ∈ A and 2 ∉ A.

### 3. Practice Exercises

**Exercise 1 — Basic:** Are {a,b,a} and {b,a} equal?

**Exercise 2 — Intermediate:** For C = {∅,4,{5}}, decide whether ∅, 5 and {5} belong to C.

<details>
<summary>Check answers (open after solving)</summary>

1. Yes, both contain a and b.
2. ∅ ∈ C; 5 ∉ C; {5} ∈ C.

</details>

---

## Module 02: Subsets and Cardinality

*Source: PDF pp. 4–5.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Subset** | A ⊆ B iff every element of A belongs to B. |
| **Proper subset** | A ⊂ B (slide notation) iff A ⊆ B and A ≠ B. |
| **Equality test** | A = B iff A ⊆ B and B ⊆ A. |
| **Empty subset** | ∅ ⊆ A for every set A. |
| **Cardinality** | For finite A, \|A\| counts distinct elements. Do not confuse ∈ with ⊆. |

### 2. Worked Example

**Question:** Let A = {1,2}, B = {1,2,3}. Find the subset relationships and sizes.

**Solution:** Every element of A is in B, and 3 ∈ B but 3 ∉ A. Thus A ⊂ B, B ⊄ A, |A|=2 and |B|=3. Also ∅ ⊆ A.

### 3. Practice Exercises

**Exercise 1 — Basic:** For A={1,1,2}, B={2,1}, decide A⊆B, A⊂B and |A|.

**Exercise 2 — Intermediate:** For C={1,{2},3}, test {2}⊆C, {2}∈C and |C|.

<details>
<summary>Check answers (open after solving)</summary>

1. True; false; 2.
2. False; true; 3.

</details>

---

## Module 03: Set-builder Notation and Infinite Sets

*Source: PDF pp. 6.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Roster form** | List elements inside braces; use dots for a clear infinite pattern. |
| **Natural numbers** | The slides use ℕ = {0,1,2,…}. ℕ* denotes positive natural numbers. |
| **Set-builder form** | {x : x belongs to a domain and satisfies the stated conditions}. |
| **Use** | Express an infinite set or a set with a rule; include all and only elements that satisfy the rule. |

### 2. Worked Example

**Question:** Write the odd natural numbers using both forms.

**Solution:** Odd natural numbers are not divisible by 2. Set-builder form: {x ∈ ℕ : x is not divisible by 2}; roster form: {1,3,5,7,…}.

### 3. Practice Exercises

**Exercise 1 — Basic:** List {x ∈ ℕ : x < 6 and x is even}.

**Exercise 2 — Intermediate:** Write {3,6,9,12,…} in set-builder form.

<details>
<summary>Check answers (open after solving)</summary>

1. {0,2,4}.
2. {3k : k ∈ ℕ*}.

</details>

---

## Module 04: Complement

*Source: PDF pp. 7, 11.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Universal set** | U contains all objects under consideration; A ⊆ U. |
| **Complement** | Aᶜ = U ∖ A = {x ∈ U : x ∉ A}. |
| **Venn diagram** | Shade all of U outside circle A, including parts of other sets outside A. |
| **Checks (supplement)** | A ∪ Aᶜ = U; A ∩ Aᶜ = ∅; the answer depends on U. |

### 2. Worked Example

**Question:** Given U={1,2,3,4,5}, A={2,4}, compute Aᶜ.

**Solution:** Check every element of U. Remove 2 and 4, leaving Aᶜ={1,3,5}.

### 3. Practice Exercises

**Exercise 1 — Basic:** U={a,b,c,d}, A={b,c}. Find Aᶜ.

**Exercise 2 — Intermediate:** U={0,1,2,3,4,5,6}, A={x∈U : x is odd}. Find Aᶜ.

<details>
<summary>Check answers (open after solving)</summary>

1. {a,d}.
2. {0,2,4,6}.

</details>

---

## Module 05: Union

*Source: PDF pp. 8, 11.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Definition** | A ∪ B = {x : x ∈ A or x ∈ B}. |
| **Inclusive OR** | Include elements in either set or both, once only. |
| **Venn diagram** | Shade both circles, including their overlap. |
| **Use** | Combine collections of allowed or selected elements. |

### 2. Worked Example

**Question:** Find {1,2,3} ∪ {3,4,5}.

**Solution:** Combine the elements and remove duplicate 3: {1,2,3,4,5}.

### 3. Practice Exercises

**Exercise 1 — Basic:** Find {a,b} ∪ {b,c}.

**Exercise 2 — Intermediate:** Find {1,3,5} ∪ {2,3,4} ∪ {4,6}.

<details>
<summary>Check answers (open after solving)</summary>

1. {a,b,c}.
2. {1,2,3,4,5,6}.

</details>

---

## Module 06: Intersection and Disjoint Sets

*Source: PDF pp. 9–11.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Intersection** | A ∩ B = {x : x ∈ A and x ∈ B}. |
| **Disjoint** | A and B are disjoint iff A ∩ B = ∅. |
| **Venn diagram** | Shade only the overlap of the two circles. |
| **Use** | Find common elements satisfying both conditions. |

### 2. Worked Example

**Question:** Find {1,2,3} ∩ {3,4,5} and decide whether the sets are disjoint.

**Solution:** Only 3 occurs in both sets. A ∩ B={3} ≠ ∅, so they are not disjoint.

### 3. Practice Exercises

**Exercise 1 — Basic:** Find {2,4,6} ∩ {1,3,5} and check disjointness.

**Exercise 2 — Intermediate:** Find {1,2,3,4} ∩ {2,4,6} ∩ {4,5,6}.

<details>
<summary>Check answers (open after solving)</summary>

1. ∅; disjoint.
2. {4}.

</details>

---

## Module 07: Difference and Symmetric Difference

*Source: PDF pp. 10–11, 16.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Difference** | A − B = A ∖ B = {x : x ∈ A and x ∉ B}. |
| **Direction** | A ∖ B generally differs from B ∖ A. |
| **Symmetric difference (slide exercise)** | A ⊕ B = (A ∖ B) ∪ (B ∖ A): exactly one set contains x. |
| **Venn diagram** | A ∖ B shades A only; A ⊕ B shades both non-overlapping parts. |

**Venn region reference** (source PDF p. 11; textual equivalent)

| Region | A ∪ B | A ∩ B | A ∖ B | A ⊕ B | Aᶜ |
|---|---|---|---|---|---|
| A only | ✓ | — | ✓ | ✓ | — |
| Both | ✓ | ✓ | — | — | — |
| B only | ✓ | — | — | ✓ | ✓ |
| Outside both | — | — | — | — | ✓ |

### 2. Worked Example

**Question:** For A={1,2,3}, B={3,4,5}, find A∖B, B∖A and A⊕B.

**Solution:** Remove the shared 3 from each side: A∖B={1,2}, B∖A={4,5}. Combine these to get A⊕B={1,2,4,5}.

### 3. Practice Exercises

**Exercise 1 — Basic:** A={1,2}, B={2,3}. Find A∖B.

**Exercise 2 — Intermediate:** A={a,b,c}, B={b,c,d}. Find A⊕B.

<details>
<summary>Check answers (open after solving)</summary>

1. {1}.
2. {a,d}.

</details>

---

## Module 08: Cartesian Products

*Source: PDF pp. 12–14.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Definition** | A × B = {(a,b) : a ∈ A and b ∈ B}. |
| **Ordered pair** | First coordinate comes from A; second from B. Order matters. |
| **Cardinality** | For finite sets, \|A × B\|=\|A\|·\|B\| by the multiplication principle. |
| **Higher products** | ℝ × ℝ = ℝ² (plane); ℝ × ℝ × ℝ = ℝ³ (space). |
| **Edge case (clarification)** | Nonempty unequal A,B give A×B ≠ B×A; if either is empty both products are empty. |

### 2. Worked Example

**Question:** Find A×B for A={1,2,3}, B={a,b}.

**Solution:** For each first coordinate, choose both second coordinates: {(1,a),(1,b),(2,a),(2,b),(3,a),(3,b)}. Size = 3·2 = 6.

### 3. Practice Exercises

**Exercise 1 — Basic:** List {x,y}×{0,1}.

**Exercise 2 — Intermediate:** Find the cardinality of A×B×C if |A|=2, |B|=3, |C|=4.

<details>
<summary>Check answers (open after solving)</summary>

1. {(x,0),(x,1),(y,0),(y,1)}.
2. 24.

</details>

---

## Module 09: Computer Representation of Sets

*Source: PDF pp. 15–16.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Bit string** | Fix an order U=(u₁,…,uₙ); bit i is 1 iff uᵢ∈A. |
| **Operations** | Intersection: AND; union: OR; symmetric difference: XOR; complement: NOT. |
| **Algorithm** | For i=1,…,n apply the appropriate Boolean operator to the two bits. |
| **Complexity** | For n-bit input strings, scan once: Θ(n) time, Θ(n) output bits, O(1) extra space excluding output (supplementary solution to slide exercise). |

### 2. Worked Example

**Question:** U=(1,2,3,4,5,6,7,8), A={1,3,4,6}, B={1,3,4,5}. Compute intersection, union and XOR by bits.

**Solution:** A=10110100, B=10111000. AND=10110000 → {1,3,4}; OR=10111100 → {1,3,4,5,6}; XOR=00001100 → {5,6}.

### 3. Practice Exercises

**Exercise 1 — Basic:** U=(1,2,3,4), A={1,4}, B={2,4}. Encode and find AND.

**Exercise 2 — Intermediate:** For strings 110010 and 101100 find OR, XOR and the scan time complexity.

<details>
<summary>Check answers (open after solving)</summary>

1. 1001,0101; AND=0001 → {4}.
2. OR=111110; XOR=011110; Θ(n).

</details>

---

## Module 10: Power Sets and Binary Counting

*Source: PDF pp. 16, 57.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Power set** | P(A) or 2ᴬ is the set of all subsets of A. |
| **Size** | If \|A\|=n, then \|P(A)\|=2ⁿ. |
| **Proof** | Each element independently belongs or does not belong to a subset (one bit). Exactly 2ⁿ distinct bit strings correspond one-to-one with subsets. |
| **Edge case** | P(∅)={∅}; size 2⁰=1. |

### 2. Worked Example

**Question:** List P({a,b}) and prove its size using bit strings.

**Solution:** 00→∅, 01→{b}, 10→{a}, 11→{a,b}. Every subset occurs once, so |P(A)|=4=2².

### 3. Practice Exercises

**Exercise 1 — Basic:** List P({x}).

**Exercise 2 — Intermediate:** For a set of 5 elements, how many subsets are there? How many include one fixed element?

<details>
<summary>Check answers (open after solving)</summary>

1. {∅,{x}}.
2. 32 total; 16 include the fixed element because the other four bits are free.

</details>

---

## Module 11: Binary Relations

*Source: PDF pp. 17–20.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Relation from A to B** | Any subset R ⊆ A×B. |
| **Relation on A** | R ⊆ A²=A×A; write a R b when (a,b)∈R. |
| **Examples** | Real-number order ≤; student–grade relation; congruence modulo n on ℤ; divisibility a divides b. |
| **Congruence** | a≡b mod n means n divides a−b (n positive). |
| **Divisibility** | a divides b if b=ak for some integer k (use positive divisors where required). |
| **Counting (supplement)** | If \|A\|=m, \|B\|=n, any subset of mn pairs is a relation; 2^(mn) choices. |

### 2. Worked Example

**Question:** A={1,2,3}. List the relation R={(a,b)∈A² : a≤b}.

**Solution:** For a=1: (1,1),(1,2),(1,3); a=2: (2,2),(2,3); a=3: (3,3). These six pairs belong to R.

### 3. Practice Exercises

**Exercise 1 — Basic:** A={1,2,3,4}. List pairs with a divides b.

**Exercise 2 — Intermediate:** A={0,1,2,3}, define aRb iff a≡b mod 2. List the pairs.

<details>
<summary>Check answers (open after solving)</summary>

1. (1,1),(1,2),(1,3),(1,4),(2,2),(2,4),(3,3),(4,4).
2. (0,0),(0,2),(2,0),(2,2),(1,1),(1,3),(3,1),(3,3).

</details>

---

## Module 12: Reflexive Relations

*Source: PDF pp. 21, 25.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Definition** | R on A is reflexive iff (a,a)∈R for every a∈A. |
| **Check** | List the diagonal pairs; one missing pair disproves reflexivity. |
| **Example** | ≤ is reflexive since a≤a. |
| **Warning** | A few self-pairs are not enough; use the whole underlying set A. |

### 2. Worked Example

**Question:** A={1,2,3}, R={(1,1),(2,2),(1,3)}. Is R reflexive?

**Solution:** (1,1) and (2,2) are present, but (3,3) is absent. Hence R is not reflexive.

### 3. Practice Exercises

**Exercise 1 — Basic:** A={a,b}, R={(a,a),(b,b)}. Reflexive?

**Exercise 2 — Intermediate:** On ℝ, is xRy iff x+y=0 reflexive?

<details>
<summary>Check answers (open after solving)</summary>

1. Yes.
2. No: x=1 gives 1+1≠0.

</details>

---

## Module 13: Symmetric Relations

*Source: PDF pp. 21, 25.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Definition** | R is symmetric iff (a,b)∈R implies (b,a)∈R. |
| **Check** | For each pair, check its reverse. Self-pairs automatically satisfy symmetry. |
| **Example** | Having the same birthday is symmetric. |
| **Warning** | Missing both directions is allowed. |

### 2. Worked Example

**Question:** On A={1,2,3}, R={(1,2),(2,1),(3,3)}. Symmetric?

**Solution:** The reverse of (1,2) is (2,1), which is present; the reverse of (3,3) is itself. All pairs have their reverses, so yes.

### 3. Practice Exercises

**Exercise 1 — Basic:** Is {(1,2),(2,3)} symmetric on {1,2,3}?

**Exercise 2 — Intermediate:** On ℝ, is xRy iff x+y=0 symmetric?

<details>
<summary>Check answers (open after solving)</summary>

1. No; (2,1) is missing.
2. Yes, x+y=y+x.

</details>

---

## Module 14: Antisymmetric Relations

*Source: PDF pp. 22, 25.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Definition** | If (a,b) and (b,a) are both in R, then a=b. |
| **Equivalent test** | For distinct a,b, both directions cannot appear together. |
| **Examples** | ≤ and subset inclusion are antisymmetric. |
| **Warning** | Self-loops are allowed. Symmetric and antisymmetric are not opposites; an identity relation has both. |

### 2. Worked Example

**Question:** A={1,2,3}, R={(1,1),(1,2),(2,1),(3,3)}. Antisymmetric?

**Solution:** Both (1,2) and (2,1) occur with 1≠2, so antisymmetry fails.

### 3. Practice Exercises

**Exercise 1 — Basic:** Is {(1,1),(1,2),(2,2)} antisymmetric on {1,2}?

**Exercise 2 — Intermediate:** Is divisibility on ℤ∖{0} antisymmetric?

<details>
<summary>Check answers (open after solving)</summary>

1. Yes; no distinct reverse pair.
2. No: 1 divides −1 and −1 divides 1, but 1≠−1.

</details>

---

## Module 15: Transitive Relations

*Source: PDF pp. 22, 25–26.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Definition** | (a,b)∈R and (b,c)∈R imply (a,c)∈R. |
| **Check** | Find all two-step chains a→b→c; the direct pair a→c must exist. |
| **Relation powers** | R²=R∘R consists of all two-step pairs. Transitivity iff R²⊆R. |
| **Example** | Ancestor relation is transitive. |
| **Warning** | A chain returning to its start requires a self-loop. |

### 2. Worked Example

**Question:** A={1,2,3}, R={(1,2),(2,3)}. Is R transitive?

**Solution:** The chain 1→2→3 requires (1,3). It is missing. R²={(1,3)} is not a subset of R, so R is not transitive.

### 3. Practice Exercises

**Exercise 1 — Basic:** Check {(1,2),(2,3),(1,3)} for transitivity.

**Exercise 2 — Intermediate:** On negative real numbers, define aRb iff a>2b. Check transitivity.

<details>
<summary>Check answers (open after solving)</summary>

1. Yes; its only two-step chain has the required shortcut.
2. No: a=−3,b=−2,c=−1.5 give a>2b and b>2c, but a=2c, so a>2c is false.

</details>

---

## Module 16: Equivalence Relations: Property Test

*Source: PDF pp. 23–25, 27, 43.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Definition** | Reflexive + symmetric + transitive. Antisymmetry is not required. |
| **Method** | Prove all three properties for arbitrary elements; a single counterexample disproves one property. |
| **Examples** | Same age, birthday, species, birthplace, wattage, or congruence modulo m. |
| **Classes** | An equivalence relation groups related elements into disjoint equivalence classes. |

### 2. Worked Example

**Question:** Prove that having the same species is an equivalence relation on farm animals.

**Solution:** Reflexive: each animal has its own species. Symmetric: if x and y share a species, y and x share it. Transitive: if x shares a species with y, and y with z, then x shares it with z. Thus each species forms a class.

### 3. Practice Exercises

**Exercise 1 — Basic:** Prove same birthday is an equivalence relation.

**Exercise 2 — Intermediate:** On ℝ, test xRy iff x+y=0 for all four relation properties.

<details>
<summary>Check answers (open after solving)</summary>

1. All three follow from equality of birthdays.
2. Not reflexive (x=1); symmetric; not antisymmetric (1,−1 and reverse); not transitive (1→−1→1 but 1↛1).

</details>

---

## Module 17: Directed Graph Representation

*Source: PDF pp. 28–29.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Vertices and edges** | Each element of A is a vertex; (a,b)∈R gives a directed edge a→b. |
| **Reflexive** | Every vertex has a loop. |
| **Symmetric** | Every arrow has a reverse arrow. |
| **Antisymmetric** | No two different vertices have arrows both ways. |
| **Transitive** | Every two-step path has a direct arrow, including a required loop when the path returns. |
| **Method** | Include isolated vertices; distinguish arrow direction from an unordered edge. |

### 2. Worked Example

**Question:** Draw R={(1,3),(2,2),(1,4),(2,1),(3,1)} on A={1,2,3,4}, then test properties.

**Solution:** The arrows are shown below. Missing loop at 1 ⇒ not reflexive; 1→4 without 4→1 ⇒ not symmetric; 1↔3 ⇒ not antisymmetric; 1→3→1 without 1→1 ⇒ not transitive.

```mermaid
graph LR
  a((1)) --> c((3))
  c --> a
  a --> d((4))
  b((2)) --> b
  b --> a
```

### 3. Practice Exercises

**Exercise 1 — Basic:** Draw the digraph of {(1,1),(1,2),(2,2)} on {1,2}; test all four properties.

**Exercise 2 — Intermediate:** Convert a graph with vertices a,b,c and arrows a→b,b→a,b→c into pairs. Is it transitive?

<details>
<summary>Check answers (open after solving)</summary>

1. Loops at 1 and 2; arrow 1→2. Reflexive, not symmetric, antisymmetric, transitive.
2. {(a,b),(b,a),(b,c)}; not transitive (missing (a,a), for instance).

</details>

---

## Module 18: Zero-one Matrix Operations

*Source: PDF pp. 30–31.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Definition** | An m×n matrix whose entries are only 0 or 1. |
| **Applications** | Graphs, relations, networks, network flows and black-white pixels. |
| **Meet** | A ∧ B: entrywise AND. |
| **Join** | A ∨ B: entrywise OR. |
| **Symmetric difference** | A ⊕ B: entrywise XOR. |
| **Complement** | Aᶜ: replace every 0 with 1 and every 1 with 0. |
| **Condition** | Binary entrywise operations require equal dimensions. |

### 2. Worked Example

**Question:** Let A=[101;010], B=[010;110]. Find meet, join, XOR and complement.

**Solution:** Here [101;010] means rows 1 0 1 and 0 1 0. Apply the operators to matching entries: A∧B=[000;010]; A∨B=[111;110]; A⊕B=[111;100]; Aᶜ=[010;101].

### 3. Practice Exercises

**Exercise 1 — Basic:** For A=[10;11], B=[01;10], find A∧B.

**Exercise 2 — Intermediate:** For the same matrices find A∨B, A⊕B and Bᶜ.

<details>
<summary>Check answers (open after solving)</summary>

1. [00;10].
2. [11;11], [11;01], [10;01].

</details>

---

## Module 19: Boolean Matrix Product

*Source: PDF pp. 32–33.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Dimensions** | A is m×n, B is n×p; A⊙B is m×p. |
| **Formula** | cᵢⱼ = (aᵢ₁∧b₁ⱼ)∨…∨(aᵢₙ∧bₙⱼ). |
| **Method** | Take one row of A and one column of B. AND matching entries, then OR all results. |
| **Difference from ordinary multiplication** | Use OR instead of arithmetic addition; output never exceeds 1. |
| **Use** | Compute composition and reachability of relations. |

### 2. Worked Example

**Question:** Compute A⊙B for A=[010;110] and B=[11;01;10].

**Solution:** c11=(0∧1)∨(1∧0)∨(0∧1)=0; c12=(0∧1)∨(1∧1)∨(0∧0)=1; c21=1; c22=(1∧1)∨(1∧1)∨(0∧0)=1. Result [01;11].

### 3. Practice Exercises

**Exercise 1 — Basic:** Compute [1 1] ⊙ [1;1].

**Exercise 2 — Intermediate:** Compute [10;11] ⊙ [01;11].

<details>
<summary>Check answers (open after solving)</summary>

1. [1], not [2].
2. [01;11].

</details>

---

## Module 20: Boolean Matrix Powers

*Source: PDF pp. 34–35.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Definition** | A must be square. A^[r] is the Boolean product of r copies of A. |
| **Base case** | A^[0]=Iₙ, the identity matrix. |
| **Recursion** | A^[r+1]=A^[r]⊙A. |
| **Use** | The r-th power represents paths with exactly r edges when A is a relation matrix. |
| **Warning** | Do not use ordinary arithmetic products or elementwise powers. |

### 2. Worked Example

**Question:** Let A=[001;100;110]. Compute A^[2] and A^[3].

**Solution:** Boolean row-column products give A^[2]=[110;001;101]. Multiply this result by A: A^[3]=[101;110;111]. The slide continues with A^[4]=[111;101;111] and A^[5]=[111;111;111].

### 3. Practice Exercises

**Exercise 1 — Basic:** For A=[01;10], find A^[2] and A^[3].

**Exercise 2 — Intermediate:** For A=[01;11], find A^[2] and A^[3].

<details>
<summary>Check answers (open after solving)</summary>

1. I₂=[10;01]; A^[3]=A.
2. [11;11] for both.

</details>

---

## Module 21: Combining Relations: Set Operations and Inverse

*Source: PDF pp. 36.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Union and intersection** | R∪S and R∩S combine pair sets; R,S must have the same source and target sets. |
| **Exclusive relation** | R⊕S: pairs in exactly one relation. |
| **Difference** | R−S: pairs in R but not S. |
| **Complement** | Rᶜ=(A×B)∖R. |
| **Inverse** | R⁻¹={(b,a):(a,b)∈R}; goes from B to A, reversing each pair. |

### 2. Worked Example

**Question:** A={1,2}, R={(1,1),(1,2)}, S={(1,2),(2,1)}. Find all basic operations.

**Solution:** R∪S={(1,1),(1,2),(2,1)}; R∩S={(1,2)}; R⊕S={(1,1),(2,1)}; R−S={(1,1)}; Rᶜ={(2,1),(2,2)}; R⁻¹={(1,1),(2,1)}.

### 3. Practice Exercises

**Exercise 1 — Basic:** Find the inverse of {(a,1),(b,2)}.

**Exercise 2 — Intermediate:** On A={1,2}, R={(1,2)}, S={(2,1)}. Find R⊕S and Rᶜ.

<details>
<summary>Check answers (open after solving)</summary>

1. {(1,a),(2,b)}.
2. {(1,2),(2,1)}; {(1,1),(2,1),(2,2)}.

</details>

---

## Module 22: Composition of Relations

*Source: PDF pp. 36, 38.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Input** | R⊆A×B and S⊆B×C. |
| **Definition** | S∘R={(a,c): some b∈B satisfies (a,b)∈R and (b,c)∈S}. |
| **Order** | First follow R, then S. A→B→C. |
| **Method** | Match the second coordinate of an R pair with the first coordinate of an S pair; keep the outer coordinates. |
| **Relation power** | R²=R∘R on a single set. |

### 2. Worked Example

**Question:** R={(1,a),(2,a),(2,b)}, S={(a,x),(b,y)}. Find S∘R.

**Solution:** 1→a→x gives (1,x); 2→a→x gives (2,x); 2→b→y gives (2,y). Thus S∘R={(1,x),(2,x),(2,y)}.

### 3. Practice Exercises

**Exercise 1 — Basic:** R={(1,2),(2,3)} on {1,2,3}. Find R².

**Exercise 2 — Intermediate:** R={(a,1),(a,2),(b,2)}, S={(1,x),(2,x),(2,y)}. Find S∘R.

<details>
<summary>Check answers (open after solving)</summary>

1. {(1,3)}.
2. {(a,x),(a,y),(b,x),(b,y)}.

</details>

---

## Module 23: Relation Matrices

*Source: PDF pp. 37.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Definition** | For ordered sets A=(a₁,…,aₘ), B=(b₁,…,bₙ), M_R is m×n. |
| **Entry** | mᵢⱼ=1 iff (aᵢ,bⱼ)∈R; otherwise 0. |
| **Decode** | Read row label first, column label second; each 1 corresponds to a pair. |
| **Source correction** | Slide 268 lists (kiwi,sour), so the kiwi row is 100, not the printed 010. |

### 2. Worked Example

**Question:** Represent {(apple,sour),(orange,sweet),(apple,sweet),(kiwi,sour)} using rows (apple,orange,kiwi), columns (sour,sweet,bitter).

**Solution:** Mark 1 at the four listed positions.

| | sour | sweet | bitter |
|---|---|---|---|
| apple | 1 | 1 | 0 |
| orange | 0 | 1 | 0 |
| kiwi | 1 | 0 | 0 |

This follows the stated pairs rather than the slide's inconsistent last row.

### 3. Practice Exercises

**Exercise 1 — Basic:** On A=(1,2), find the matrix of {(1,2),(2,2)}.

**Exercise 2 — Intermediate:** Decode [101;010] with rows (a,b), columns (x,y,z).

<details>
<summary>Check answers (open after solving)</summary>

1. [01;01].
2. {(a,x),(a,z),(b,y)}.

</details>

---

## Module 24: Relation Operations via Boolean Matrices

*Source: PDF pp. 38.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Union, intersection, exclusive** | M_(R∪S)=M_R∨M_S; M_(R∩S)=M_R∧M_S; M_(R⊕S)=M_R⊕M_S. |
| **Complement and difference** | M_(Rᶜ)=(M_R)ᶜ; M_(R−S)=M_R∧(M_S)ᶜ (difference is a supplement). |
| **Inverse** | M_(R⁻¹)=(M_R)ᵀ; swap row and column domains. |
| **Composition** | M_(S∘R)=M_R⊙M_S, assuming matching order of middle domain. |
| **Powers** | M_(Rⁿ)=M_R^[n] for a relation on one set. |

### 2. Worked Example

**Question:** M_R=[01;00], M_S=[00;10] on A=(1,2). Compute M_(S∘R) and M_(R⁻¹).

**Solution:** M_R⊙M_S=[10;00], representing (1,1) via 1→2→1. Transpose M_R to get [00;10], representing (2,1).

### 3. Practice Exercises

**Exercise 1 — Basic:** Find the union and intersection matrices of [10;01] and [01;10].

**Exercise 2 — Intermediate:** M_R=[01;11]. Find its inverse matrix and the matrix of R².

<details>
<summary>Check answers (open after solving)</summary>

1. [11;11]; [00;00].
2. [01;11] (symmetric); [11;11].

</details>

---

## Module 25: Testing Relation Properties from Matrices

*Source: PDF pp. 39.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Reflexive** | Every diagonal entry is 1. |
| **Symmetric** | M=Mᵀ. |
| **Antisymmetric** | For i≠j, mᵢⱼ and mⱼᵢ cannot both be 1. |
| **Transitive** | M⊙M≤M entrywise; no 1 in M^[2] may appear where M has 0. |
| **Condition** | These tests are for square matrices of relations on one ordered set. |

### 2. Worked Example

**Question:** Test M=[110;110;001].

**Solution:** Diagonal entries are all 1: reflexive. M=Mᵀ: symmetric. m12=m21=1: not antisymmetric. Boolean square equals M: transitive. It is an equivalence relation.

### 3. Practice Exercises

**Exercise 1 — Basic:** Test [110;001;010].

**Exercise 2 — Intermediate:** Test [101;010;101].

<details>
<summary>Check answers (open after solving)</summary>

1. Not reflexive, not symmetric, not antisymmetric (2↔3), not transitive (1→2→3 but no 1→3).
2. Reflexive, symmetric, not antisymmetric (1↔3), transitive.

</details>

---

## Module 26: Counting Relations with Properties

*Source: PDF pp. 40.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **All relations** | A set with n elements has n² possible ordered pairs; 2^(n²) relations. |
| **Reflexive** | n diagonal bits fixed to 1; 2^(n²−n) choices. |
| **Symmetric** | n independent diagonal bits and n(n−1)/2 independent off-diagonal pair choices: 2^[n(n+1)/2]. |
| **Reflexive and symmetric** | Diagonal fixed; 2^[n(n−1)/2] choices. |
| **Basis** | These formulas solve the counting exercise on slide 271; each independent bit has two choices. |

### 2. Worked Example

**Question:** For n=3, count reflexive, symmetric and reflexive-symmetric relations.

**Solution:** There are 6 off-diagonal entries and 3 unordered off-diagonal pairs. Reflexive: 2⁶=64. Symmetric: 2^(3+3)=64. Both: 2³=8.

### 3. Practice Exercises

**Exercise 1 — Basic:** For n=2, count all relations and reflexive relations.

**Exercise 2 — Intermediate:** For n=4, count symmetric and reflexive-symmetric relations.

<details>
<summary>Check answers (open after solving)</summary>

1. 16; 4.
2. 1024; 64.

</details>

---

## Module 27: Partitions of a Set

*Source: PDF pp. 41–42.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Definition** | A partition consists of nonempty blocks A₁,…,Aₙ. |
| **Coverage** | A₁∪…∪Aₙ=A. |
| **Disjointness** | Aᵢ∩Aⱼ=∅ whenever i≠j. |
| **Interpretation** | Every element belongs to exactly one block. |
| **Source examples** | Rationals and irrationals partition ℝ. Positive/negative integers miss nonintegers and 0; nonpositive/nonnegative integers overlap at 0 and miss nonintegers; [n,n+1] overlap at endpoints; (n,n+1) miss integers. |

### 2. Worked Example

**Question:** Is {{1,3},{2},{4,5}} a partition of {1,2,3,4,5}?

**Solution:** All three blocks are nonempty, their union is the whole set and no pair overlaps. Hence yes.

```text
A = [ {1,3} | {2} | {4,5} ]
       block 1  block 2  block 3
```

### 3. Practice Exercises

**Exercise 1 — Basic:** Is {{1,2},{2,3}} a partition of {1,2,3}?

**Exercise 2 — Intermediate:** Do [n,n+1) for all n∈ℤ partition ℝ?

<details>
<summary>Check answers (open after solving)</summary>

1. No; overlap at 2.
2. Yes; each real number is in exactly one half-open interval.

</details>

---

## Module 28: Finding Equivalence Classes

*Source: PDF pp. 43–45.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Class of a** | [a]={x∈A : aRx}. |
| **Theorem** | For an equivalence relation, classes partition A; members of one class are mutually related, different classes do not overlap. |
| **Finite procedure** | Choose an unclassified element, gather all related elements, repeat until A is covered. |
| **Modulo m** | The classes are [0],…,[m−1], consisting of integers with the same remainder modulo m. |
| **Matrix view** | Each class produces an all-ones block when rows and columns are grouped by class. |

### 2. Worked Example

**Question:** Find classes of R={(1,1),(1,2),(2,1),(2,2),(3,3),(4,4)} on {1,2,3,4}.

**Solution:** 1 and 2 are mutually related, so [1]=[2]={1,2}. Only 3 is related to 3, and only 4 to 4. Distinct classes: {1,2}, {3}, {4}.

### 3. Practice Exercises

**Exercise 1 — Basic:** Find classes for [110;110;001] on (1,2,3).

**Exercise 2 — Intermediate:** Describe all congruence classes modulo 3 on ℤ.

<details>
<summary>Check answers (open after solving)</summary>

1. {1,2}, {3}.
2. {3k:k∈ℤ}, {3k+1:k∈ℤ}, {3k+2:k∈ℤ}.

</details>

---

## Module 29: Constructing an Equivalence Relation from a Partition

*Source: PDF pp. 44, 46.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Converse theorem** | Every partition P defines an equivalence relation R by aRb iff a,b belong to the same block. |
| **Formula** | R is the union of B×B over all blocks B∈P. |
| **Why** | Each element lies in a block (reflexive); same-block is symmetric; disjoint blocks force transitivity. |
| **Cardinality (supplement)** | For finite blocks, \|R\|=sum of squared block sizes. |

### 2. Worked Example

**Question:** Construct R from the partition {{1,3,5},{2},{4}} of {1,2,3,4,5}.

**Solution:** Take {1,3,5}² ∪ {(2,2),(4,4)}. Explicitly: (1,1),(1,3),(1,5),(3,1),(3,3),(3,5),(5,1),(5,3),(5,5),(2,2),(4,4). Total 9+1+1=11 pairs.

### 3. Practice Exercises

**Exercise 1 — Basic:** Construct R for {{a,b},{c}}.

**Exercise 2 — Intermediate:** Define the relation for the partition of ℤ into even and odd integers.

<details>
<summary>Check answers (open after solving)</summary>

1. {(a,a),(a,b),(b,a),(b,b),(c,c)}.
2. aRb iff a,b have the same parity, equivalently a≡b mod 2.

</details>

---

## Module 30: Counting Equivalence Relations

*Source: PDF pp. 46.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Principle** | Equivalence relations correspond one-to-one with partitions. |
| **Method** | Count partitions by block-size patterns; order of blocks does not matter. |
| **For n=4** | Patterns: 4; 3+1; 2+2; 2+1+1; 1+1+1+1. |
| **Supplement** | The number is the Bell number Bₙ; the PDF asks for n=4. |

### 2. Worked Example

**Question:** How many equivalence relations are on {1,2,3,4}?

**Solution:** One block: 1. Triple plus singleton: 4. Two pairs: 3. One pair plus two singletons: 6. Four singletons: 1. Total 1+4+3+6+1=15.

### 3. Practice Exercises

**Exercise 1 — Basic:** How many equivalence relations are on {a,b}?

**Exercise 2 — Intermediate:** How many equivalence relations are on a three-element set?

<details>
<summary>Check answers (open after solving)</summary>

1. 2.
2. 5 (1 triple, 3 pair+singleton partitions, 1 all-singletons).

</details>

---

## Module 31: Reflexive Closure

*Source: PDF pp. 47–48.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Closure** | Smallest reflexive relation that contains R. |
| **Formula** | R_ref=R∪I_A, where I_A={(a,a):a∈A}. |
| **Method** | Add only missing diagonal pairs. |
| **Matrix form (supplement)** | M_ref=M_R∨Iₙ. |

### 2. Worked Example

**Question:** A={1,2,3}, R={(1,2),(2,3),(3,3)}. Find reflexive closure.

**Solution:** Missing (1,1),(2,2). Add them to R; result {(1,1),(1,2),(2,2),(2,3),(3,3)}.

### 3. Practice Exercises

**Exercise 1 — Basic:** Find the reflexive closure of {(1,2)} on {1,2}.

**Exercise 2 — Intermediate:** Find the reflexive closure of ≠ on ℝ.

<details>
<summary>Check answers (open after solving)</summary>

1. {(1,1),(1,2),(2,2)}.
2. ℝ×ℝ, because adding all equal pairs completes the relation.

</details>

---

## Module 32: Symmetric Closure

*Source: PDF pp. 47–48.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Definition** | Smallest symmetric relation containing R. |
| **Formula** | R_sym=R∪R⁻¹. |
| **Method** | For every original pair, add its reverse if missing. |
| **Matrix form (supplement)** | M_sym=M_R∨M_Rᵀ. |

### 2. Worked Example

**Question:** Find the symmetric closure of {(1,2),(2,3),(3,3)}.

**Solution:** Reverse (1,2) and (2,3); the loop (3,3) is already its own reverse. Result {(1,2),(2,1),(2,3),(3,2),(3,3)}.

### 3. Practice Exercises

**Exercise 1 — Basic:** Find the symmetric closure of {(a,b)}.

**Exercise 2 — Intermediate:** Find the symmetric closure of > on ℝ.

<details>
<summary>Check answers (open after solving)</summary>

1. {(a,b),(b,a)}.
2. ≠, since > and its inverse < cover exactly unequal pairs.

</details>

---

## Module 33: Antisymmetry and the Closure Caveat

*Source: PDF pp. 47–48.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Slide issue** | The slides name an antisymmetric closure obtained by adding pairs, but such a closure does not exist for a non-antisymmetric R. |
| **Reason** | If distinct a,b already satisfy both (a,b) and (b,a), every superset still contains the violating pair. |
| **If already antisymmetric** | R itself is the smallest antisymmetric superset. |
| **Repair (supplement)** | Removing at least one direction of each violating pair can make a subrelation antisymmetric; it is not an additive closure and need not be unique. |

### 2. Worked Example

**Question:** R={(1,2),(1,3),(2,2),(2,1)} on {1,2,3}. Does an antisymmetric closure exist?

**Solution:** No. Both (1,2) and (2,1) occur, so adding pairs cannot help. Deleting either (1,2) or (2,1) gives an antisymmetric subrelation, but neither is a closure.

### 3. Practice Exercises

**Exercise 1 — Basic:** Does {(1,1),(1,2)} have an antisymmetric closure on {1,2}?

**Exercise 2 — Intermediate:** Can a non-antisymmetric relation become antisymmetric by adding diagonal pairs?

<details>
<summary>Check answers (open after solving)</summary>

1. Yes, it is already antisymmetric, so the closure is itself.
2. No; existing violations remain.

</details>

---

## Module 34: Transitive Closure and Connectivity

*Source: PDF pp. 49–50.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Definition** | Smallest transitive relation containing R; written R* in the slides. |
| **Formula** | R*=R∪R²∪R³∪… (positive powers only). |
| **Connectivity** | Rⁿ contains pairs connected by a directed walk of exactly n edges; union through Rⁿ gives positive length at most n. |
| **Method** | Add a pair for every reachable vertex via a nonempty directed walk. |
| **Warning** | Do not automatically add all loops: a loop appears only if a nonempty return walk exists. Some books use R⁺ for this closure. |

### 2. Worked Example

**Question:** R={(1,3),(1,4),(2,1),(3,2)} on {1,2,3,4}. Find R*.

**Solution:** 1→3→2→1 is a cycle; each of 1,2,3 reaches every member of that cycle and reaches 4 via 1. Vertex 4 has no outgoing edges. Therefore R*={1,2,3}×{1,2,3,4}.

```mermaid
graph LR
  a((1)) --> c((3)) --> b((2)) --> a
  a --> d((4))
```

### 3. Practice Exercises

**Exercise 1 — Basic:** Find R* for {(1,2),(2,3)} on {1,2,3}.

**Exercise 2 — Intermediate:** Find R* for {(a,b),(b,a)} on {a,b,c}.

<details>
<summary>Check answers (open after solving)</summary>

1. {(1,2),(2,3),(1,3)}.
2. {(a,a),(a,b),(b,a),(b,b)}; no pair involving c.

</details>

---

## Module 35: Transitive Closure Using Boolean Powers

*Source: PDF pp. 51–52.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Finite theorem** | On n vertices, R*=R∪R²∪…∪Rⁿ. |
| **Matrix form** | M_(R*)=M_R∨M_R^[2]∨…∨M_R^[n]. |
| **Reason (supplement)** | A shortest nonempty walk between different vertices has at most n−1 edges; a shortest return cycle has at most n. |
| **Method** | Compute each Boolean power recursively and OR the matrices entrywise. |

### 2. Worked Example

**Question:** For the four-vertex relation on slides 280–283, compute closure using matrices.

**Solution:** M=[0011;1000;0100;0000]. M^[2]=[0100;0011;1000;0000]. M^[3]=[1000;0100;0011;0000]. M^[4]=M. OR all four: [1111;1111;1111;0000].

### 3. Practice Exercises

**Exercise 1 — Basic:** For M=[01;10], compute the transitive closure.

**Exercise 2 — Intermediate:** For M=[010;001;000], compute M^[2], M^[3] and closure.

<details>
<summary>Check answers (open after solving)</summary>

1. M^[2]=I₂; closure=[11;11].
2. [001;000;000]; all-zero 3×3; closure=[011;001;000].

</details>

---

## Module 36: Warshall's Algorithm

*Source: PDF pp. 53–55.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Initialization** | M₀=M_R. |
| **Update** | M_k[i,j]=M_(k−1)[i,j] ∨ (M_(k−1)[i,k] ∧ M_(k−1)[k,j]). |
| **Equivalent form** | OR the previous matrix with the Boolean outer product of column k and row k. |
| **Termination** | After k=1,…,n, Mₙ is the transitive closure. |
| **Correctness idea (supplement)** | After step k, a 1 means a nonempty walk exists whose intermediate vertices may use only vertices 1,…,k. The walk either avoids k or passes through k. |
| **Complexity (supplement)** | Three nested loops: Θ(n³) time, Θ(n²) space for the matrix; O(1) extra space using in-place updates. |

### 2. Worked Example

**Question:** Use Warshall for M₀=[0011;1000;0100;0000].

**Solution:** k=1: 2 reaches 3 and 4 via 1 → M₁=[0011;1011;0100;0000]. k=2: 3 reaches 1,3,4 via 2 → M₂=[0011;1011;1111;0000]. k=3: rows 1 and 2 reach all via 3 → M₃=[1111;1111;1111;0000]. k=4 adds nothing → M₄=M₃.

```text
M = relation_matrix
for k = 1 to n:
  for i = 1 to n:
    for j = 1 to n:
      M[i,j] = M[i,j] OR (M[i,k] AND M[k,j])
return M
```

### 3. Practice Exercises

**Exercise 1 — Basic:** Apply Warshall to [01;10]. Show both stages.

**Exercise 2 — Intermediate:** Apply Warshall to [010;001;000]. Show stages.

<details>
<summary>Check answers (open after solving)</summary>

1. M₁=[01;11], M₂=[11;11].
2. M₁=M₀; M₂=[011;001;000]; M₃=M₂.

</details>

---

## Module 37: Partial Orders and Posets

*Source: PDF pp. 56–57.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Partial order** | Reflexive + antisymmetric + transitive. |
| **Poset** | (A,⪯) is a partially ordered set. |
| **Examples** | (ℝ,≤), (ℕ*, divisibility), (P(A),⊆). |
| **Applications** | Lexicographic name ordering, task dependencies (use their reflexive partial order), information flow and security policies. |
| **Warning** | Symmetry is not a required property; do not confuse equivalence relation with partial order. |

### 2. Worked Example

**Question:** Prove divisibility is a partial order on positive integers.

**Solution:** Reflexive: a divides a. Antisymmetric: if b=ak and a=bℓ for positive integers k,ℓ, then kℓ=1, hence a=b. Transitive: b=ak,c=bℓ ⇒ c=a(kℓ). Therefore (ℕ*, divides) is a poset.

### 3. Practice Exercises

**Exercise 1 — Basic:** Show that ≤ on ℝ is a partial order.

**Exercise 2 — Intermediate:** Is same age on a set with two different people of the same age a partial order?

<details>
<summary>Check answers (open after solving)</summary>

1. Reflexive a≤a; antisymmetric mutual ≤ gives equality; transitive via inequalities.
2. No; mutual same-age relation violates antisymmetry for distinct people.

</details>

---

## Module 38: Comparable Elements and Total Orders

*Source: PDF pp. 58.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Comparable** | a,b comparable iff a⪯b or b⪯a. |
| **Incomparable** | Neither relation holds. |
| **Total/linear order** | A poset in which every pair of elements is comparable. |
| **Examples** | ℝ with ≤ is total; positive integers with divisibility and power sets with inclusion are not total in general. |

### 2. Worked Example

**Question:** In P({a,b,c}) with ⊆, compare {a} with {a,c}, and {a} with {b,c}.

**Solution:** {a}⊆{a,c}, so comparable. Neither {a}⊆{b,c} nor the reverse, so incomparable. This poset is not total.

### 3. Practice Exercises

**Exercise 1 — Basic:** Under divisibility, compare 8 and 24.

**Exercise 2 — Intermediate:** Is {1,2,4,8} with divisibility totally ordered? What about {1,2,3,6}?

<details>
<summary>Check answers (open after solving)</summary>

1. Comparable, 8 divides 24.
2. First yes (a chain); second no, because 2 and 3 are incomparable.

</details>

---

## Module 39: Lexicographic Order on Cartesian Products

*Source: PDF pp. 59–61.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Strict part** | a≺b means a⪯b and a≠b. |
| **Definition (corrected)** | (a₁,b₁)⪯(a₂,b₂) iff a₁≺_A a₂, or a₁=a₂ and b₁⪯_B b₂. |
| **n coordinates** | Equal tuples are comparable; otherwise compare at the first differing coordinate using its strict order. If that coordinate is incomparable, the tuples are incomparable. |
| **Theorem** | The lexicographic product of posets is a poset; if every factor is totally ordered, the product is totally ordered. |
| **Strings** | Compare first differing letter; a proper prefix comes first (standard supplement). |
| **Source correction** | Slides 290 and 292 use non-strict order in the first-difference branch, which would ignore later coordinates when earlier ones are equal. Use the strict version above. |

### 2. Worked Example

**Question:** Compare (2,4), (3,1), and (2,7) in ℝ² with lexicographic order.

**Solution:** (2,4)≺(3,1) because 2<3; (2,4)≺(2,7) because first coordinates match and 4<7. Thus (2,4)≺(2,7)≺(3,1).

### 3. Practice Exercises

**Exercise 1 — Basic:** Compare (1,2,3,5) and (1,2,4,3).

**Exercise 2 — Intermediate:** Sort (2,1),(1,9),(2,0),(1,3) lexicographically.

<details>
<summary>Check answers (open after solving)</summary>

1. First is smaller; the third coordinate is the first difference.
2. (1,3),(1,9),(2,0),(2,1).

</details>

---

## Module 40: Hasse Diagrams and Covering Relations

*Source: PDF pp. 62–65.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Cover** | b covers a iff a≺b and no c satisfies a≺c≺b. |
| **Construction** | Start with the poset digraph; remove all self-loops; remove transitive edges when a strict intermediate element exists; place smaller elements below larger ones; omit arrowheads. |
| **Edge meaning** | An edge corresponds exactly to a covering pair. |
| **Read order** | a⪯b iff a=b or an upward path connects a to b. |
| **Source correction** | Slides 293 and 295 omit strict inequalities in the intermediate-element test; endpoints must not count as intermediate elements. Slides 294 and 296 refer to whiteboard drawings; the diagram below is reconstructed from the given poset. |

### 2. Worked Example

**Question:** Draw the Hasse diagram of {1,2,3,4,6,8,12} with divisibility.

**Solution:** Covering pairs (lower,upper): (1,2),(1,3),(2,4),(2,6),(3,6),(4,8),(4,12),(6,12). Do not draw 1→4 because 1 divides 2 divides 4, for example.

```mermaid
graph BT
  a[1] --- b[2]
  a --- c[3]
  b --- d[4]
  b --- e[6]
  c --- e
  d --- f[8]
  d --- g[12]
  e --- g
```

### 3. Practice Exercises

**Exercise 1 — Basic:** Draw the Hasse diagram of {1,2,4,8} with divisibility.

**Exercise 2 — Intermediate:** Find all covering pairs in P({a,b,c}) with inclusion.

<details>
<summary>Check answers (open after solving)</summary>

1. Chain: 1–2–4–8, bottom to top.
2. ∅ to each singleton; each singleton to the two two-element sets containing it; each two-element set to {a,b,c}. Total 12 edges.

</details>

---

## Module 41: n-ary Relations and Database Records

*Source: PDF pp. 66–67.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Definition** | An n-ary relation is a subset of A₁×…×Aₙ. |
| **Domain** | Aᵢ is the set of allowed values for field i (column). |
| **Record** | An ordered n-tuple in R (one row); consists of n fields. |
| **Example** | A student database may have four domains: Name, Code, Subject, Grade. |
| **Warning** | Arity counts columns, not records. Codes with leading zeros are labels, not numbers. |

### 2. Worked Example

**Question:** For R={(Lan,001,Math,8),(Minh,002,CS,7)}, identify arity, domains and records.

**Solution:** R is 4-ary. Domains are Name, Code, Subject, Grade. There are two records, each with four fields.

### 3. Practice Exercises

**Exercise 1 — Basic:** R={(a,1),(b,2),(c,3)}. Find arity and record count.

**Exercise 2 — Intermediate:** For R={(Lan,CS,8),(Lan,Math,9)}, identify the observed values of each of the three fields.

<details>
<summary>Check answers (open after solving)</summary>

1. Binary (2); 3 records.
2. Name={Lan}; Subject={CS,Math}; Grade={8,9}.

</details>

---

## Module 42: Primary and Composite Keys

*Source: PDF pp. 68.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Primary key (slide terminology)** | A domain whose value uniquely determines a record; in database design, one candidate key is chosen as primary. |
| **Composite key** | A set of domains whose combined values uniquely determine each record. |
| **Test** | Check whether distinct records can have equal key values. |
| **Caution (supplement)** | Uniqueness in the shown data does not guarantee future uniqueness; a candidate key must be minimal and constraints must enforce it. |

### 2. Worked Example

**Question:** Given records (Lan,001,CS,8), (Minh,002,CS,7), (An,003,Math,8), identify single and composite keys in the displayed data.

**Solution:** Name and Code are individually unique. Subject repeats (CS), and Grade repeats (8), so neither alone is a key. Together (Subject,Grade) gives (CS,8),(CS,7),(Math,8), which are distinct. It is a composite candidate for these records.

### 3. Practice Exercises

**Exercise 1 — Basic:** In {(A,01,CS),(B,02,CS)}, is Code unique? Is Subject unique?

**Exercise 2 — Intermediate:** In {(01,CS,8),(01,Math,9),(02,CS,7)}, test Code, Subject, and (Code,Subject) as keys.

<details>
<summary>Check answers (open after solving)</summary>

1. Code yes; Subject no.
2. Neither individual field is unique; (Code,Subject) is unique.

</details>

---

## Module 43: Selection Operator

*Source: PDF pp. 69.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Notation** | S_C(R) selects the records of R satisfying condition C (also written σ_C). |
| **Effect** | Filters rows; retains every column (same arity). |
| **Compound conditions** | Use logical AND, OR or NOT to combine tests. |
| **Method** | Check C on each record; keep only true rows. |

### 2. Worked Example

**Question:** Given the three records (Lan,001,CS,8), (Minh,002,CS,3.5), (An,003,Math,8), select Subject=CS AND Grade>5.

**Solution:** Lan satisfies both tests. Minh fails the grade test; An fails the subject test. Result {(Lan,001,CS,8)}, a 4-ary relation with one record.

### 3. Practice Exercises

**Exercise 1 — Basic:** Using the same relation, select Subject=CS.

**Exercise 2 — Intermediate:** Select Grade≥8 OR Subject=Math.

<details>
<summary>Check answers (open after solving)</summary>

1. Lan and Minh records; 2 rows, 4 columns.
2. Lan and An records; 2 rows, 4 columns.

</details>

---

## Module 44: Projection Operator

*Source: PDF pp. 70.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Notation** | P_(i₁,…,iₖ)(R) retains the listed domains in that order (also π). |
| **Effect** | Selects columns; arity becomes k. |
| **Set semantics** | If projected tuples become identical, keep only one (supplementary clarification). |
| **Method** | Copy the selected fields from each record, then remove duplicate tuples. |

### 2. Worked Example

**Question:** R={(Lan,001,CS,8),(Minh,002,CS,7),(An,003,Math,8)}. Compute P_(2,4).

**Solution:** Keep Code and Grade. Result {(001,8),(002,7),(003,8)}: 2 domains and 3 records.

### 3. Practice Exercises

**Exercise 1 — Basic:** Project the example relation onto Subject only.

**Exercise 2 — Intermediate:** Project {(a,CS,8),(b,CS,8),(c,Math,9)} onto (Subject,Grade).

<details>
<summary>Check answers (open after solving)</summary>

1. {(CS),(Math)}; 1 domain, 2 records.
2. {(CS,8),(Math,9)}; 2 domains, 2 records.

</details>

---

## Module 45: Join Operator

*Source: PDF pp. 71.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Join** | Combine rows of two relations that match on shared domains. |
| **Slide notation** | J₂ matches the two shared fields Code and Subject in the example; keep shared fields once. |
| **Effect** | Add the non-shared fields from the matching row. Unmatched rows are omitted in this inner join. |
| **Method** | Match all join fields, concatenate the remaining fields, remove duplicate tuples. |
| **Warning** | Matching Code alone is insufficient if Subject is also a join field. |

### 2. Worked Example

**Question:** Join R(Name,Code,Subject)={(Lan,001,CS),(Minh,002,Math),(An,003,CS)} with S(Code,Subject,Grade)={(001,CS,8),(002,CS,7),(003,CS,9)}.

**Solution:** Join on both Code and Subject. Lan matches 001/CS; An matches 003/CS. Minh's 002/Math has no match. Result {(Lan,001,CS,8),(An,003,CS,9)}; 4 domains, 2 records.

### 3. Practice Exercises

**Exercise 1 — Basic:** Join {(A,01,CS),(B,02,Math)} with {(01,CS,9),(02,Math,7)} on Code and Subject.

**Exercise 2 — Intermediate:** Join {(A,01,CS),(A,01,Math)} with {(01,CS,8),(01,Math,9),(01,Physics,7)} on Code and Subject.

<details>
<summary>Check answers (open after solving)</summary>

1. {(A,01,CS,9),(B,02,Math,7)}.
2. {(A,01,CS,8),(A,01,Math,9)}.

</details>

---

