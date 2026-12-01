# General Algebra 3 — Number Theory and Cryptography

> **VGU Algebra · Final exam revision · Basic English**
>
> Source: *General Algebra 3.pdf*, 63 PDF pages (slides 303–365). Source references below use PDF page numbers. New practice questions, proof details and corrections are labelled where appropriate. Hash functions are self-study in the original lecture; their short supplementary module is clearly separated. Classical ciphers and small RSA examples are mathematical teaching examples, not recommended security designs.

**Format:** 37 modules · 37 worked examples · 74 practice exercises. Read the theory table, study the worked example, solve the two exercises, then open the hidden answer key.

**Notation:** a ∣ b means a divides b; ℤₙ is the set of residues 0,…,n−1; φ is Euler's totient; ^ indicates a power. For modulus use positive n, usually n≥2.

## Contents

- [01 — Divisibility of Integers](#module-01-divisibility-of-integers)
- [02 — Division Algorithm: Quotient and Remainder](#module-02-division-algorithm-quotient-and-remainder)
- [03 — Modular Arithmetic and Congruence](#module-03-modular-arithmetic-and-congruence)
- [04 — Prime and Composite Numbers](#module-04-prime-and-composite-numbers)
- [05 — Prime Factorization and Algebraic Factor Tests](#module-05-prime-factorization-and-algebraic-factor-tests)
- [06 — Greatest Common Divisor by Prime Factors](#module-06-greatest-common-divisor-by-prime-factors)
- [07 — Least Common Multiple and GCD–LCM Identity](#module-07-least-common-multiple-and-gcdlcm-identity)
- [08 — Relatively Prime and Pairwise Relatively Prime](#module-08-relatively-prime-and-pairwise-relatively-prime)
- [09 — Euler's Totient Function](#module-09-eulers-totient-function)
- [10 — Euclid's Algorithm](#module-10-euclids-algorithm)
- [11 — Bézout's Theorem and Back Substitution](#module-11-bzouts-theorem-and-back-substitution)
- [12 — Extended Euclidean Algorithm](#module-12-extended-euclidean-algorithm)
- [13 — Arithmetic on Z_n](#module-13-arithmetic-on-z_n)
- [14 — Groups and Binary Operations](#module-14-groups-and-binary-operations)
- [15 — Additive Group Modulo n](#module-15-additive-group-modulo-n)
- [16 — Multiplication Tables and Multiplicative Groups](#module-16-multiplication-tables-and-multiplicative-groups)
- [17 — Multiplicative Inverse Using Bézout](#module-17-multiplicative-inverse-using-bzout)
- [18 — Solving Linear Congruences](#module-18-solving-linear-congruences)
- [19 — Euler's Theorem](#module-19-eulers-theorem)
- [20 — Cryptography Basics and Key Types](#module-20-cryptography-basics-and-key-types)
- [21 — Kerckhoffs's Principle](#module-21-kerckhoffss-principle)
- [22 — Substitution Cipher](#module-22-substitution-cipher)
- [23 — Caesar Cipher: Encryption and Decryption](#module-23-caesar-cipher-encryption-and-decryption)
- [24 — Turing's Cipher Version 1: Integer Multiplication](#module-24-turings-cipher-version-1-integer-multiplication)
- [25 — Turing's Cipher Version 2: Modular Multiplication](#module-25-turings-cipher-version-2-modular-multiplication)
- [26 — Known-Plaintext Weakness of Modular Multiplication](#module-26-known-plaintext-weakness-of-modular-multiplication)
- [27 — Modular Exponentiation and Prime-field Bijection](#module-27-modular-exponentiation-and-prime-field-bijection)
- [28 — Fermat's Little Theorem](#module-28-fermats-little-theorem)
- [29 — Fast Exponentiation: Right-to-Left Binary Method](#module-29-fast-exponentiation-right-to-left-binary-method)
- [30 — Fast Exponentiation: Left-to-Right Square and Multiply](#module-30-fast-exponentiation-left-to-right-square-and-multiply)
- [31 — RSA: Key Generation](#module-31-rsa-key-generation)
- [32 — RSA: Encryption and Decryption](#module-32-rsa-encryption-and-decryption)
- [33 — RSA Correctness via Euler's Theorem](#module-33-rsa-correctness-via-eulers-theorem)
- [34 — RSA Security and the Factoring Problem](#module-34-rsa-security-and-the-factoring-problem)
- [35 — ISBN-10: Validating a Check Digit](#module-35-isbn-10-validating-a-check-digit)
- [36 — ISBN-10: Finding the Missing Check Digit](#module-36-isbn-10-finding-the-missing-check-digit)
- [37 — Hash Functions: Self-study Scope](#module-37-hash-functions-self-study-scope)

---

## Module 01: Divisibility of Integers

*Source: PDF pp. 3.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Definition** | For integers a≠0 and b, a divides b (a ∣ b) iff b=ak for an integer k. |
| **Vocabulary** | a is a divisor or factor of b; b is a multiple of a. |
| **Sum rule** | a ∣ b and a ∣ c imply a ∣ (b+c). |
| **Product rule** | a ∣ b implies a ∣ bc for every integer c. |
| **Transitivity** | a ∣ b and b ∣ c imply a ∣ c. |
| **Use** | Show a number is an integer multiple; do not confuse division with divisibility. |

### 2. Worked Example

**Question:** Prove that 7 divides 35+49.

**Solution:** 35=7·5 and 49=7·7. Hence 35+49=7(5+7)=7·12. By the sum rule, 7 divides 84.

### 3. Practice Exercises

**Exercise 1 — Basic:** Does 6 divide −42? Justify.

**Exercise 2 — Intermediate:** If 4 divides a and 4 divides b, prove 4 divides 3a+2b.

<details>
<summary>Check answers (open after solving)</summary>

1. Yes, −42=6(−7).
2. Write a=4k,b=4l; 3a+2b=4(3k+2l).

</details>

---

## Module 02: Division Algorithm: Quotient and Remainder

*Source: PDF pp. 4–5.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Euclid's division theorem** | For integer m and positive integer n, unique integers q,r satisfy m=nq+r and 0≤r<n. |
| **Names** | m dividend, n divisor, q quotient, r remainder. |
| **Notation** | r=m mod n; q=m ÷ n (integer quotient), equivalently floor(m/n). |
| **Negative dividend** | Choose q so the remainder stays nonnegative, not simply the quotient truncated toward zero. |
| **Source correction** | The positive-divisor condition n>0 is required for the slide's inequality. |

### 2. Worked Example

**Question:** Find the quotient and remainder of −23 divided by 7.

**Solution:** −23=7(−4)+5. Since 0≤5<7, q=−4 and r=5. Thus −23 mod 7=5.

### 3. Practice Exercises

**Exercise 1 — Basic:** Find q,r for −125 divided by 11.

**Exercise 2 — Intermediate:** Find q,r for (−23)(23) divided by 7.

<details>
<summary>Check answers (open after solving)</summary>

1. q=−12,r=7.
2. −529=7(−76)+3, so q=−76,r=3.

</details>

---

## Module 03: Modular Arithmetic and Congruence

*Source: PDF pp. 5, 24.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Congruence (notation)** | a≡b mod n iff n divides a−b, equivalently a and b have the same remainder. |
| **Addition** | (a+b) mod n = ((a mod n)+(b mod n)) mod n. |
| **Multiplication** | (ab) mod n = ((a mod n)(b mod n)) mod n. |
| **Powers** | a^r mod n = (a mod n)^r mod n, r≥0. |
| **Method** | Reduce intermediate values to 0,…,n−1 before computing further. |
| **Source correction** | Slide 307 omits the final mod n on the right of the multiplication rule; it is necessary. |

### 2. Worked Example

**Question:** Compute 2^2016 mod 7 using small powers.

**Solution:** 2³=8≡1 mod 7. Since 2016=3·672, 2^2016≡(2³)^672≡1 mod 7.

### 3. Practice Exercises

**Exercise 1 — Basic:** Compute (−23·23) mod 7 by reducing each factor.

**Exercise 2 — Intermediate:** Compute 3^25 mod 7 using the cycle of powers.

<details>
<summary>Check answers (open after solving)</summary>

1. 5·2 mod 7=3.
2. 3⁶≡1; 25=6·4+1, so 3.

</details>

---

## Module 04: Prime and Composite Numbers

*Source: PDF pp. 6–7.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Prime** | Integer p>1 whose only positive divisors are 1 and p. |
| **Composite** | Integer >1 that is not prime; 0 and 1 are neither. |
| **Trial division (supplement)** | To prove primality, test prime divisors up to √p; a composite number has a prime factor in this range. |
| **Euclid's lemma** | If prime p divides ab, p divides a or b. If p divides a^r for positive r, p divides a. |
| **Infinitude** | There are infinitely many primes. |

### 2. Worked Example

**Question:** Is 119 prime?

**Solution:** Test small prime divisors. 119=7·17, where both factors exceed 1. Therefore 119 is composite.

### 3. Practice Exercises

**Exercise 1 — Basic:** Classify 97 using trial division.

**Exercise 2 — Intermediate:** Classify 121 and explain why 11 dividing 121 is sufficient.

<details>
<summary>Check answers (open after solving)</summary>

1. Prime: not divisible by 2,3,5,7 (√97<10).
2. Composite: 121=11².

</details>

---

## Module 05: Prime Factorization and Algebraic Factor Tests

*Source: PDF pp. 6–7.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Fundamental Theorem of Arithmetic** | Every integer >1 is a unique product of powers of distinct primes, apart from order. |
| **Difference of powers (supplement)** | x^k−1=(x−1)(1+x+…+x^(k−1)). |
| **Odd sum of powers (supplement)** | x^k+1 is divisible by x+1 if k is odd. |
| **Sophie Germain identity (supplement)** | n⁴+4=(n²−2n+2)(n²+2n+2); composite for integer n≥2. |
| **Mersenne condition** | If 2^n−1 is prime for n≥2, then n is prime; the converse need not hold. |
| **Variable expressions** | n!−1 can be prime or composite depending on n; no single classification for all n. |

### 2. Worked Example

**Question:** Prove that if 2^n−1 is prime, then n is prime.

**Solution:** Suppose n=ab with a,b>1. Then 2^n−1=(2^a−1)(1+2^a+…+2^(a(b−1))). Both factors exceed 1, a contradiction. Hence n is prime.

### 3. Practice Exercises

**Exercise 1 — Basic:** Factor 360 into prime powers; classify 4⁴+4.

**Exercise 2 — Intermediate:** Show 2^2000+1 is composite.

<details>
<summary>Check answers (open after solving)</summary>

1. 360=2³·3²·5; 4⁴+4=(16−8+2)(16+8+2)=10·26.
2. 2000=16·125; let x=2^16. x^125+1 is divisible by x+1 with a nontrivial quotient.

</details>

---

## Module 06: Greatest Common Divisor by Prime Factors

*Source: PDF pp. 8–9.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Definition** | gcd(a,b) is the largest positive common divisor, for integers not both zero. |
| **Formula** | Write positive a,b with the same prime base list, using exponent 0 for missing primes. Take the minimum exponent of each prime. |
| **Zero case** | gcd(a,0)=\|a\| if a≠0. |
| **Signs** | Use absolute values. |
| **Use** | Fast when prime factorizations are already known. |

### 2. Worked Example

**Question:** Find gcd(1000,625).

**Solution:** 1000=2³·5³ and 625=5⁴. Minimum exponents: 2⁰·5³=125.

### 3. Practice Exercises

**Exercise 1 — Basic:** Find gcd(72,120) by factorization.

**Exercise 2 — Intermediate:** Find gcd(3^7·5³·7³,3^9·5²·11²).

<details>
<summary>Check answers (open after solving)</summary>

1. 24.
2. 3^7·5².

</details>

---

## Module 07: Least Common Multiple and GCD–LCM Identity

*Source: PDF pp. 8–10.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Definition** | For positive a,b, lcm(a,b) is their least positive common multiple. |
| **Prime-factor formula** | Use the maximum exponent of every prime. |
| **Product identity** | ab=gcd(a,b)·lcm(a,b) for positive a,b. |
| **Method** | Find gcd first, then lcm=ab/gcd(a,b) if factorization is inconvenient. |
| **Zero case (clarification)** | The slide defines LCM only for positive inputs. Under the usual extended convention lcm(a,0)=0. |

### 2. Worked Example

**Question:** Find lcm(1000,625).

**Solution:** Using 1000=2³·5³ and 625=5⁴, take maximum exponents: 2³·5⁴=5000. Check 1000·625/125=5000.

### 3. Practice Exercises

**Exercise 1 — Basic:** Find lcm(18,24).

**Exercise 2 — Intermediate:** Given gcd(84,126)=42, find lcm(84,126) using the identity.

<details>
<summary>Check answers (open after solving)</summary>

1. 72.
2. 252.

</details>

---

## Module 08: Relatively Prime and Pairwise Relatively Prime

*Source: PDF pp. 10.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Relatively prime** | a,b are coprime iff gcd(a,b)=1. |
| **Pairwise relatively prime** | Every distinct pair in the set must be coprime. |
| **Method** | Check each pair or look for shared prime factors. |
| **Warning** | A set may have overall gcd 1 without being pairwise coprime. |
| **Power difference identity (supplement)** | gcd(2^a−1,2^b−1)=2^gcd(a,b)−1 for positive a,b; repeated Euclidean reduction on exponents proves this. |

### 2. Worked Example

**Question:** Are 14,23,35,61 pairwise relatively prime?

**Solution:** 14 and 35 share prime factor 7; gcd(14,35)=7. One failing pair is enough, so the set is not pairwise relatively prime.

### 3. Practice Exercises

**Exercise 1 — Basic:** Are 7,8,9,11 pairwise relatively prime?

**Exercise 2 — Intermediate:** Are 2^35−1 and 2^2015−1 coprime?

<details>
<summary>Check answers (open after solving)</summary>

1. Yes.
2. No: gcd(35,2015)=5; their gcd is 2⁵−1=31.

</details>

---

## Module 09: Euler's Totient Function

*Source: PDF pp. 11, 34.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Definition** | φ(n) counts integers 1≤k≤n with gcd(k,n)=1. |
| **Prime** | φ(p)=p−1. |
| **Prime power** | φ(p^k)=p^k−p^(k−1): remove the multiples of p. |
| **Two distinct primes** | φ(pq)=(p−1)(q−1); if p=q use the prime-power formula. |
| **General formula** | For distinct primes pᵢ with exponents aᵢ≥1: φ(n)=∏pᵢ^(aᵢ−1)(pᵢ−1)=n∏(1−1/pᵢ). |
| **Edge case** | φ(1)=1. These formulas solve the exercises on slide 313. |
| **Use** | Counts invertible residues and is needed in Euler's theorem and RSA. |

### 2. Worked Example

**Question:** Find φ(60).

**Solution:** 60=2²·3·5. Hence φ(60)=60(1−1/2)(1−1/3)(1−1/5)=16.

### 3. Practice Exercises

**Exercise 1 — Basic:** Find φ(4),φ(10),φ(13).

**Exercise 2 — Intermediate:** Find φ(72) by prime powers.

<details>
<summary>Check answers (open after solving)</summary>

1. 2,4,12.
2. 72=2³·3²; φ(72)=(8−4)(9−3)=24.

</details>

---

## Module 10: Euclid's Algorithm

*Source: PDF pp. 12–16, 23.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Theorem** | If a>b>0 and r=a mod b, gcd(a,b)=gcd(b,r). |
| **Why (supplement)** | From a=bq+r, a common divisor of a,b divides r, and a common divisor of b,r divides a. |
| **Iteration** | r₀=a,r₁=b; divide rᵢ₋₂ by rᵢ₋₁ to obtain rᵢ. |
| **Termination** | Nonnegative remainders strictly decrease until 0; the last nonzero remainder is the gcd. |
| **Base case** | gcd(a,0)=\|a\| for a≠0. |
| **Use** | Find gcd without factoring either integer. |

### 2. Worked Example

**Question:** Compute gcd(287,91).

**Solution:** 287=91·3+14; 91=14·6+7; 14=7·2+0. Thus gcd(287,91)=gcd(91,14)=gcd(14,7)=7.

```text
x = a; y = b
while y != 0:
    r = x mod y
    x = y
    y = r
return x
```

### 3. Practice Exercises

**Exercise 1 — Basic:** Use Euclid's algorithm to find gcd(210,126).

**Exercise 2 — Intermediate:** Use Euclid's algorithm to find gcd(1000,5040).

<details>
<summary>Check answers (open after solving)</summary>

1. 210=126+84;126=84+42;84=2·42; gcd=42.
2. 5040=5·1000+40;1000=25·40; gcd=40.

</details>

---

## Module 11: Bézout's Theorem and Back Substitution

*Source: PDF pp. 17–18, 23.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Theorem** | For positive a,b, integers x,y exist with gcd(a,b)=ax+by. |
| **Coefficients** | x,y may be negative and are not generally unique. |
| **Method** | Run Euclid's algorithm; express the last nonzero remainder from the preceding division; substitute earlier remainder formulas backwards. |
| **Use** | Find a linear combination; if gcd=1, obtain modular inverses. |

### 2. Worked Example

**Question:** Express gcd(287,91) as a linear combination.

**Solution:** 7=91−6·14; 14=287−3·91. Substitute: 7=91−6(287−3·91)=−6·287+19·91.

### 3. Practice Exercises

**Exercise 1 — Basic:** Express gcd(21,44) as a linear combination.

**Exercise 2 — Intermediate:** Express gcd(36,48) as a linear combination.

<details>
<summary>Check answers (open after solving)</summary>

1. 44=2·21+2;21=10·2+1; 1=21−10(44−2·21)=21·21−10·44.
2. 12=48−36.

</details>

---

## Module 12: Extended Euclidean Algorithm

*Source: PDF pp. 19–23.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Invariant** | Each remainder rᵢ=sᵢr₀+tᵢr₁. |
| **Initial values** | s₀=1,t₀=0; s₁=0,t₁=1. |
| **Recurrence** | If rᵢ₋₂=qᵢ₋₁rᵢ₋₁+rᵢ, then sᵢ=sᵢ₋₂−qᵢ₋₁sᵢ₋₁ and tᵢ=tᵢ₋₂−qᵢ₋₁tᵢ₋₁. |
| **Output** | Use coefficients of the last nonzero remainder. |
| **Source correction** | The coefficients belong to ℤ, not only ℕ as printed on slide 321. In slide 322 the expansion uses tᵢ₋₂r₁. |
| **Use** | A systematic table or computer algorithm for Bézout coefficients. |

### 2. Worked Example

**Question:** Find the Bézout coefficients of 973 and 301.

**Solution:** Start with r₀=973,r₁=301; use the recurrence at each division.

| Quotient producing row | r | s | t |
|---|---:|---:|---:|
| — | 973 | 1 | 0 |
| — | 301 | 0 | 1 |
| 3 | 70 | 1 | −3 |
| 4 | 21 | −4 | 13 |
| 3 | 7 | 13 | −42 |
| 3 | 0 | −43 | 139 |

Therefore 7=13·973−42·301.

### 3. Practice Exercises

**Exercise 1 — Basic:** Use an extended Euclidean table for (55,34).

**Exercise 2 — Intermediate:** Use an extended Euclidean table for (213,117).

<details>
<summary>Check answers (open after solving)</summary>

1. gcd=1; 1=13·55−21·34.
2. gcd=3; 3=11·213−20·117.

</details>

---

## Module 13: Arithmetic on Z_n

*Source: PDF pp. 24.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Residue set** | ℤₙ={0,1,…,n−1} for positive n. |
| **Addition** | a +ₙ b=(a+b) mod n. |
| **Multiplication** | a ·ₙ b=ab mod n. |
| **Closure** | After reduction, every result is again an element of ℤₙ. |
| **Warning** | A congruence has many integer representatives but one canonical residue in ℤₙ. |

### 2. Worked Example

**Question:** Find 10 +₁₂ 5 and 10 ·₁₂ 5.

**Solution:** 15 mod 12=3; 50 mod 12=2. Thus the answers are 3 and 2.

### 3. Practice Exercises

**Exercise 1 — Basic:** Find 3 ·₁₂ 2, 3 ·₁₂ 6 and 3 ·₁₂ 10.

**Exercise 2 — Intermediate:** In ℤ₉, compute (7+₉8)·₉5.

<details>
<summary>Check answers (open after solving)</summary>

1. 6,6,6.
2. 7+₉8=6; 6·5 mod 9=3.

</details>

---

## Module 14: Groups and Binary Operations

*Source: PDF pp. 25–27.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Binary operation** | A map *:G×G→G on a nonempty set. |
| **Closure** | a*b∈G for all a,b∈G. |
| **Associativity** | (a*b)*c=a*(b*c). |
| **Identity** | There is e∈G with e*a=a*e=a for all a. |
| **Inverse** | For each a there is a⁻¹∈G with a*a⁻¹=a⁻¹*a=e. |
| **Group order** | \|G\|, the number of elements (possibly infinite). |
| **Examples** | (ℤ,+); invertible n×n matrices with multiplication and identity I; nonzero rational numbers under multiplication (inverse of p/q is q/p). |
| **Warning** | Commutativity is not required. Ordinary subtraction is not associative. For closure use the actual operation *, not always +. |

### 2. Worked Example

**Question:** Show that (ℤ,+) is a group.

**Solution:** The sum of integers is an integer; addition is associative; 0 is the identity; each a has inverse −a since a+(−a)=0. All four conditions hold.

### 3. Practice Exercises

**Exercise 1 — Basic:** Is (ℕ,+), with 0 included, a group?

**Exercise 2 — Intermediate:** Show that nonzero rationals under multiplication form a group.

<details>
<summary>Check answers (open after solving)</summary>

1. No: positive numbers have no additive inverse in ℕ.
2. Closed, associative; identity 1; inverse of nonzero p/q is q/p.

</details>

---

## Module 15: Additive Group Modulo n

*Source: PDF pp. 26.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Group** | (ℤₙ,+ₙ) is a group. |
| **Identity** | 0. |
| **Additive inverse** | −a mod n; equals n−a for a≠0, and 0 for a=0. |
| **Order** | n. |
| **Method** | Find b such that (a+b) mod n=0; do not confuse additive and multiplicative inverses. |

### 2. Worked Example

**Question:** Find the additive inverse of 5 in ℤ₇.

**Solution:** 5+2=7≡0 mod 7, so the additive inverse is 2. Also 5+₇6=11 mod 7=4.

### 3. Practice Exercises

**Exercise 1 — Basic:** Find the additive inverses of 0 and 3 in ℤ₈.

**Exercise 2 — Intermediate:** Solve 7 +₁₂ x=2.

<details>
<summary>Check answers (open after solving)</summary>

1. 0 and 5.
2. x=(2−7) mod 12=7.

</details>

---

## Module 16: Multiplication Tables and Multiplicative Groups

*Source: PDF pp. 27–30, 34.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Multiplicative inverse** | b is inverse of a if ab≡1 mod n. |
| **Non-group** | For n≥2, (ℤₙ,·ₙ) is not a group because 0 has no inverse. |
| **Units** | ℤₙ× consists of all invertible residues. |
| **Test** | a∈ℤₙ× iff gcd(a,n)=1. |
| **Order** | \|ℤₙ×\|=φ(n); units form a multiplicative group. |
| **Table method** | Fill each entry with row·column mod n. Inverse of a is the column where its row has 1. |
| **Examples** | ℤ₆×={1,5}; ℤ₈×={1,3,5,7}; ℤ₁₂×={1,5,7,11}. Slide 332's full 0–6 table represents ℤ₇; remove 0 for its unit group. |

### 2. Worked Example

**Question:** Use the multiplication table modulo 6 to identify its units and inverses.

**Solution:** | ·₆ | 0 | 1 | 2 | 3 | 4 | 5 |
|---|---:|---:|---:|---:|---:|---:|
| 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 1 | 0 | 1 | 2 | 3 | 4 | 5 |
| 2 | 0 | 2 | 4 | 0 | 2 | 4 |
| 3 | 0 | 3 | 0 | 3 | 0 | 3 |
| 4 | 0 | 4 | 2 | 0 | 4 | 2 |
| 5 | 0 | 5 | 4 | 3 | 2 | 1 |

Only rows 1 and 5 contain 1. Hence ℤ₆×={1,5}, with 1⁻¹=1 and 5⁻¹=5.

### 3. Practice Exercises

**Exercise 1 — Basic:** List the units of ℤ₁₀.

**Exercise 2 — Intermediate:** Construct the multiplication table of ℤ₁₂× and find each inverse.

<details>
<summary>Check answers (open after solving)</summary>

1. {1,3,7,9}.
2. Rows in order 1,5,7,11: [1,5,7,11]; [5,1,11,7]; [7,11,1,5]; [11,7,5,1]. Each unit is its own inverse.

</details>

---

## Module 17: Multiplicative Inverse Using Bézout

*Source: PDF pp. 23, 31–33, 50.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Existence and uniqueness** | For n≥2, a has a unique inverse in ℤₙ iff gcd(a,n)=1. |
| **Method** | Run extended Euclid to obtain ax+ny=1. Reduce x modulo n to obtain a⁻¹. |
| **Reason** | ax=1−ny≡1 mod n. |
| **No inverse** | If gcd(a,n)>1, no multiplicative inverse exists. |
| **Programming method** | Compute extended_gcd(a,n); return coefficient of a mod n if gcd=1, otherwise report no inverse. |

### 2. Worked Example

**Question:** Find 16⁻¹ modulo 103.

**Solution:** 103=6·16+7; 16=2·7+2; 7=3·2+1. Back-substitute: 1=7−3(16−2·7)=7·7−3·16=7·103−45·16. Thus 16⁻¹=−45 mod 103=58. Check 16·58=928=9·103+1.

### 3. Practice Exercises

**Exercise 1 — Basic:** Find 5⁻¹ in ℤ₁₁.

**Exercise 2 — Intermediate:** Find 22⁻¹ in ℤ₃₁; explain whether 2 has an inverse in ℤ₁₀.

<details>
<summary>Check answers (open after solving)</summary>

1. 9.
2. 24, since 22·24=528=17·31+1; 2 has no inverse because gcd(2,10)=2.

</details>

---

## Module 18: Solving Linear Congruences

*Source: PDF pp. 31–32, 50.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Invertible coefficient** | If gcd(a,n)=1, ax≡b mod n has the unique residue solution x≡a⁻¹b mod n. |
| **Noninvertible coefficient (supplement)** | Let g=gcd(a,n). There are no solutions if g does not divide b; otherwise there are g distinct solutions modulo n. |
| **General method (supplement)** | When g divides b, divide a,b,n by g, solve in ℤ_(n/g), then add multiples of n/g. |
| **Modular division** | a/b mod n means a·b⁻¹ mod n when b is invertible; a mod n alone means remainder. |

### 2. Worked Example

**Question:** Solve 3x≡3 mod 6 and explain why 3x≡2 mod 6 has no solution.

**Solution:** gcd(3,6)=3. For b=3 divide through by 3: x≡1 mod 2, giving x∈{1,3,5} in ℤ₆. For b=2, 3 does not divide 2, so no solution.

### 3. Practice Exercises

**Exercise 1 — Basic:** Solve 3x≡5 mod 7.

**Exercise 2 — Intermediate:** Does a·133−m·277=1 (m≥2) guarantee an inverse of a modulo m? Find it.

<details>
<summary>Check answers (open after solving)</summary>

1. 3⁻¹=5; x=25 mod 7=4.
2. Yes. Reduce mod m: 133a≡1, so inverse is 133 mod m.

</details>

---

## Module 19: Euler's Theorem

*Source: PDF pp. 34–35.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Unit group** | (ℤₙ×,·ₙ) is a group of order φ(n). |
| **Theorem** | If gcd(a,n)=1 then a^φ(n)≡1 mod n. |
| **Use** | For a large exponent k, reduce k modulo φ(n) when the base is coprime to n. |
| **Proof idea (supplement)** | Multiplying all units by a permutes them; compare products, then cancel their invertible product. |
| **Warning** | Do not apply to a base sharing a prime factor with n. |

### 2. Worked Example

**Question:** Compute 7^101 mod 12.

**Solution:** gcd(7,12)=1 and φ(12)=4. Since 101=4·25+1, 7^101≡(7⁴)^25·7≡7 mod 12.

### 3. Practice Exercises

**Exercise 1 — Basic:** Compute 3^100 mod 10 using Euler's theorem.

**Exercise 2 — Intermediate:** Compute 5^47 mod 18 using Euler's theorem.

<details>
<summary>Check answers (open after solving)</summary>

1. φ(10)=4; 1.
2. φ(18)=6; 47 mod 6=5; 5⁵ mod 18=11.

</details>

---

## Module 20: Cryptography Basics and Key Types

*Source: PDF pp. 36–37, 54.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Alice, Bob, adversary** | Alice sends; Bob receives; an adversary tries to obtain protected information. |
| **Plaintext and ciphertext** | Original readable message x; encrypted message y. |
| **Encryption and decryption** | Encryption transforms plaintext into ciphertext; decryption recovers the original using the appropriate key. |
| **Symmetric/private-key cryptography** | Sender and receiver agree on a shared secret key in advance. |
| **Asymmetric/public-key cryptography** | Public key is available to everyone for encryption; the corresponding private key is secret and used to decrypt. |
| **Other terms** | Encoding/decoding, cracking, codebook (mapping of codes). Encoding is not necessarily secure encryption. |
| **Source correction** | Slide 339 says the secret key encrypts an encrypted message; in the described public-key encryption system it decrypts ciphertext. |

### 2. Worked Example

**Question:** Classify a system where Alice and Bob both know one secret shift value.

**Solution:** Both use the same pre-agreed secret value to encrypt/decrypt, so this is symmetric cryptography. Alice's original message is plaintext, and the shifted result is ciphertext.

### 3. Practice Exercises

**Exercise 1 — Basic:** Identify the plaintext, ciphertext and receiver if Alice sends Bob an encrypted message.

**Exercise 2 — Intermediate:** Classify a system where anyone can encrypt for Bob but only Bob has the decryption key.

<details>
<summary>Check answers (open after solving)</summary>

1. Original message; encrypted result; Bob.
2. Asymmetric/public-key encryption.

</details>

---

## Module 21: Kerckhoffs's Principle

*Source: PDF pp. 38.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Principle** | A cryptosystem should remain secure even when the adversary knows its design, except the secret key. |
| **Encryption** | Easy to compute with the required key. |
| **Decryption** | Must recover a unique plaintext and be easy with the private/secret key. |
| **Security objective** | Recovering protected information without the key should be computationally difficult. |
| **Warning** | Hiding the algorithm alone is not a sufficient security design. |

### 2. Worked Example

**Question:** A designer publishes the algorithm but keeps the key secret. Does this violate Kerckhoffs's principle?

**Solution:** No. The principle specifically allows public knowledge of the algorithm. Security should depend on the secret key, not on keeping the method hidden. Publication alone does not prove the design is secure.

### 3. Practice Exercises

**Exercise 1 — Basic:** Does keeping an algorithm secret guarantee security?

**Exercise 2 — Intermediate:** Why is unique decryption necessary for reliable message recovery?

<details>
<summary>Check answers (open after solving)</summary>

1. No.
2. If several plaintexts produce the same ciphertext under the key, the receiver cannot uniquely recover the original.

</details>

---

## Module 22: Substitution Cipher

*Source: PDF pp. 39.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Encryption** | A fixed permutation of the alphabet replaces each plaintext letter with one ciphertext letter. |
| **Decryption** | Apply the inverse permutation. |
| **Key space** | 26! permutations for the English alphabet. |
| **Weakness** | A fixed letter mapping preserves repeated-letter patterns and permutes letter frequencies; frequency analysis can exploit this. |
| **Scope** | Historical classroom cipher, not suitable for modern confidential data. |

### 2. Worked Example

**Question:** Use a substitution that swaps A↔M and B↔N, leaving other letters unchanged. Encrypt ABBA and decrypt the result.

**Solution:** A→M, B→N, B→N, A→M gives MNNM. Applying the inverse (the same swaps) returns ABBA.

### 3. Practice Exercises

**Exercise 1 — Basic:** Under the same mapping, encrypt BAM.

**Exercise 2 — Intermediate:** Explain why a mapping with A→X and B→X cannot be a permutation.

<details>
<summary>Check answers (open after solving)</summary>

1. NMX.
2. Two distinct plaintext letters map to one ciphertext letter, so no unique inverse exists.

</details>

---

## Module 23: Caesar Cipher: Encryption and Decryption

*Source: PDF pp. 40–42.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Alphabet mapping** | A=0,B=1,…,Z=25; shift wraps at Z. |
| **Encryption** | E_k(x)=(x+k) mod 26. |
| **Decryption** | D_k(y)=(y−k) mod 26. |
| **General modulus** | For a numeric alphabet of size n use mod n instead of mod 26. |
| **Weakness** | 26 keys including the zero shift; exhaustive key search or frequency analysis works for this historical cipher. |
| **Source correction** | For shift +3, AT encrypts to DW (not LQ); RQH LI EB ODQG DQG WZR LI EB VHD decodes to ONE IF BY LAND AND TWO IF BY SEA. The printed humorous phrase is not the decoded text. |

### 2. Worked Example

**Question:** Encrypt MEET YOU AT THE PARK with shift +3.

**Solution:** Apply E₃ to each letter, keeping spaces. MEET→PHHW, YOU→BRX, AT→DW, THE→WKH, PARK→SDUN. Result: PHHW BRX DW WKH SDUN. Subtract 3 from each letter to decrypt.

### 3. Practice Exercises

**Exercise 1 — Basic:** Encrypt XYZ with key 3.

**Exercise 2 — Intermediate:** Decrypt KHOOR ZRUOG with key 3.

<details>
<summary>Check answers (open after solving)</summary>

1. ABC.
2. HELLO WORLD.

</details>

---

## Module 24: Turing's Cipher Version 1: Integer Multiplication

*Source: PDF pp. 43–44.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Setup** | Slide's historical toy model: shared secret prime e; plaintext encoded as a prime number x. |
| **Encryption** | y=xe in ℤ. |
| **Decryption** | x=y/e, ordinary exact division. |
| **Weakness** | For two ciphertexts y₁=ex₁,y₂=ex₂, gcd(y₁,y₂)=e·gcd(x₁,x₂). For distinct prime plaintexts, gcd(x₁,x₂)=1, so gcd reveals e. |
| **Clarification** | The slide's equality e=gcd(y₁,y₂) requires coprime plaintexts. |
| **Scope** | Only a textbook illustration of why this construction fails, not a secure scheme. |

### 2. Worked Example

**Question:** In the toy model take e=11 and prime messages x₁=5,x₂=7. Compute and compare the ciphertexts.

**Solution:** y₁=55, y₂=77. Bob decrypts 55/11=5. Their gcd is 11 because the distinct plaintext primes 5 and 7 are coprime. This explains the weakness.

### 3. Practice Exercises

**Exercise 1 — Basic:** With e=13, encrypt x=17, then recover x by exact division.

**Exercise 2 — Intermediate:** If y₁=35,y₂=55 arise from distinct prime messages under this toy cipher, find the shared factor.

<details>
<summary>Check answers (open after solving)</summary>

1. 221; 221/13=17.
2. gcd(35,55)=5.

</details>

---

## Module 25: Turing's Cipher Version 2: Modular Multiplication

*Source: PDF pp. 45–48, 50.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Setup** | Modulus n≥2 and secret multiplicative key e; n may be public. |
| **Valid key** | gcd(e,n)=1 is necessary and sufficient for a unique inverse. |
| **Encryption** | y=xe mod n. |
| **Decryption** | x=ye⁻¹ mod n. |
| **Invalid example** | n=12,e=4: 4·5≡8; messages 2,5,8,11 all encrypt to 8, so decryption is not unique. |
| **Source correction** | Slide 350's example 9·13 mod 15 equals 12, not 10. |
| **Scope** | Historical toy cipher, not modern secure encryption. |

### 2. Worked Example

**Question:** For n=15,e=7, encrypt x=8 and decrypt y=9.

**Solution:** gcd(7,15)=1, so valid. Encrypt 8·7 mod 15=11. Since 7·13≡1 mod 15, e⁻¹=13. Decrypt 9·13=117≡12 mod 15.

### 3. Practice Exercises

**Exercise 1 — Basic:** For n=7,e=5, encrypt x=6 and decrypt y=4.

**Exercise 2 — Intermediate:** For n=103,e=16, decrypt y=21 (use e⁻¹=58).

<details>
<summary>Check answers (open after solving)</summary>

1. Ciphertext 2; inverse 3; plaintext 5.
2. 21·58=1218; 1218 mod 103=85.

</details>

---

## Module 26: Known-Plaintext Weakness of Modular Multiplication

*Source: PDF pp. 49.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Known pair** | In the classroom model y≡xe mod n, both x and y are known. |
| **Key equation** | If gcd(x,n)=1, multiply by x⁻¹: e≡x⁻¹y mod n. |
| **Condition** | The formula needs an invertible plaintext residue x. Without that condition a single pair may not uniquely determine e. |
| **Leakage (clarification)** | For invertible e, gcd(xe mod n,n)=gcd(x,n), so nonunit plaintexts reveal shared factors. |
| **Scope** | This algebraic weakness explains why the toy cipher is insecure. |

### 2. Worked Example

**Question:** In a classroom cipher modulo 15, suppose x=8 produces y=11. Find e.

**Solution:** 8⁻¹=2 because 8·2≡1 mod 15. Hence e=2·11 mod 15=7. Check 8·7 mod 15=11.

### 3. Practice Exercises

**Exercise 1 — Basic:** For n=7,x=6,y=2, find the key.

**Exercise 2 — Intermediate:** For n=12,x=4,y=4, explain why the inverse formula cannot be used.

<details>
<summary>Check answers (open after solving)</summary>

1. 6⁻¹=6, so e=12 mod 7=5.
2. gcd(4,12)=4, so x is not invertible. For instance both valid keys 1 and 7 map 4 to 4.

</details>

---

## Module 27: Modular Exponentiation and Prime-field Bijection

*Source: PDF pp. 51.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Definition** | a^j mod n is repeated modular multiplication of j copies of a; a⁰ mod n=1 mod n. |
| **Method** | Reduce after each multiplication; modular multiplication avoids very large intermediate values. |
| **Bijection theorem** | For prime p and nonzero a∈ℤₚ, the function i↦ia mod p is a bijection ℤₚ→ℤₚ. |
| **Reason (supplement)** | Every nonzero a is coprime to p, so multiplication by a has inverse multiplication by a⁻¹. |
| **Use** | Foundation of Fermat's theorem and RSA exponentiation. |

### 2. Worked Example

**Question:** Compute 4⁴ mod 7 and show multiplication by 4 permutes ℤ₇.

**Solution:** 4² mod 7=2; 4⁴ mod 7=2² mod 7=4. Multiplying inputs 0,1,2,3,4,5,6 by 4 modulo 7 gives 0,4,1,5,2,6,3. All residues occur once.

### 3. Practice Exercises

**Exercise 1 — Basic:** Compute 3⁵ mod 7 by repeated reduction.

**Exercise 2 — Intermediate:** Is multiplication by 2 a bijection on ℤ₆? Explain.

<details>
<summary>Check answers (open after solving)</summary>

1. 5.
2. No. 0 and 3 both map to 0; gcd(2,6)≠1.

</details>

---

## Module 28: Fermat's Little Theorem

*Source: PDF pp. 52.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Theorem** | If p is prime and p does not divide a, then a^(p−1)≡1 mod p. |
| **Exponent reduction** | Write k=(p−1)q+r with 0≤r<p−1; then a^k≡a^r mod p. |
| **Relation to Euler** | φ(p)=p−1, so Fermat's theorem is a prime-modulus case of Euler's theorem. |
| **Warning** | The modulus must be prime and the base must not be divisible by p. |
| **Composite modulus exercise** | For the slide's 7·11·13=1001 example, φ(1001)=720 and Euler's theorem or separate prime residues can be used (supplement). |

### 2. Worked Example

**Question:** Find 7^121 mod 13.

**Solution:** 13 is prime and gcd(7,13)=1. 7¹²≡1 mod 13. Since 121=12·10+1, 7^121≡7 mod 13.

### 3. Practice Exercises

**Exercise 1 — Basic:** Find 2^340 mod 11 and 3^71 mod 13.

**Exercise 2 — Intermediate:** Find 5^2003 mod 7, mod 11 and mod 13.

<details>
<summary>Check answers (open after solving)</summary>

1. 1; 9 (3³≡1 mod 13 and 71 mod 3=2).
2. 3, 4, 8.

</details>

---

## Module 29: Fast Exponentiation: Right-to-Left Binary Method

*Source: PDF pp. 53.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Input** | Base b, nonnegative exponent n, positive modulus m. |
| **Binary exponent** | n=(aₖ…a₀)₂. |
| **Initialize** | x=1 mod m; power=b mod m. |
| **Iteration** | Scan least significant bit first. If bit is 1, set x=x·power mod m; then square power modulo m. |
| **Invariant** | power is b^(2^i) mod m at the start of bit i. |
| **Complexity (supplement)** | O(log n) modular operations for n>0, not O(n); actual bit complexity depends on operand sizes. |

### 2. Worked Example

**Question:** Compute 3^13 mod 7 with right-to-left binary exponentiation.

**Solution:** 13=(1101)₂, so scan bits 1,0,1,1.

| i | bit | power before | x after |
|---:|---:|---:|---:|
| 0 | 1 | 3 | 3 |
| 1 | 0 | 2 | 3 |
| 2 | 1 | 4 | 5 |
| 3 | 1 | 2 | 3 |

Result 3.

```text
x = 1 mod m
power = b mod m
for bit in exponent_bits_from_right:
    if bit == 1: x = (x * power) mod m
    power = (power * power) mod m
return x
```

### 3. Practice Exercises

**Exercise 1 — Basic:** Compute 5^9 mod 11 by this method.

**Exercise 2 — Intermediate:** Compute 7^23 mod 19 by this method.

<details>
<summary>Check answers (open after solving)</summary>

1. 9.
2. 11.

</details>

---

## Module 30: Fast Exponentiation: Left-to-Right Square and Multiply

*Source: PDF pp. 60–61.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Initialize** | Accumulator b=1 (or 1 mod n). |
| **Scan** | Read exponent bits from most significant to least significant. |
| **Each bit** | Square b; if the current bit is 1, multiply b by base x. Reduce mod n at each step for modular powers. |
| **Invariant** | If the processed prefix equals k, accumulator equals x^k (mod n when used). |
| **Difference from right-to-left** | This method squares the accumulator; the other squares the current base power. |

### 2. Worked Example

**Question:** Show how to compute x^26 using the binary method.

**Solution:** 26=(11010)₂. Starting at 1:

| Bit | After squaring | After optional multiplication |
|---|---|---|
| 1 | 1 | x |
| 1 | x² | x³ |
| 0 | x⁶ | x⁶ |
| 1 | x^12 | x^13 |
| 0 | x^26 | x^26 |

This matches the prefix-doubling rule in the lecture.

### 3. Practice Exercises

**Exercise 1 — Basic:** Show exponent prefixes for x^19.

**Exercise 2 — Intermediate:** Use left-to-right square and multiply to find 5^13 mod 17.

<details>
<summary>Check answers (open after solving)</summary>

1. 19=(10011)₂; exponents 1,2,4,9,19.
2. 5, 6, 2, 3 after bits 1,1,0,1; result 3.

</details>

---

## Module 31: RSA: Key Generation

*Source: PDF pp. 54–55, 57.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Name** | RSA: Rivest, Shamir and Adleman; a public-key cryptosystem. |
| **Choose primes** | Pick distinct primes p,q; n=pq. |
| **Totient** | φ(n)=(p−1)(q−1). |
| **Public exponent** | Choose e with gcd(e,φ(n))=1; the slide allows 1≤e≤φ(n), but e=1 is insecure. Use 1<e<φ(n) for normal nontrivial examples. |
| **Private exponent** | d=e⁻¹ mod φ(n), found with extended Euclid. |
| **Keys** | Public (n,e); private exponent d (with n available). |
| **Scope** | Small primes here are for learning only, not operational cryptography. |

### 2. Worked Example

**Question:** Generate classroom RSA keys for p=7,q=11,e=7.

**Solution:** n=77; φ(n)=6·10=60; gcd(7,60)=1. Euclid: 60=8·7+4; 7=4+3; 4=3+1. Hence 1=2·60−17·7, so d=−17 mod 60=43. Public (77,7), private d=43.

### 3. Practice Exercises

**Exercise 1 — Basic:** For p=3,q=11,e=3, compute n,φ(n),d.

**Exercise 2 — Intermediate:** For p=5,q=13, test e=6 and e=7; find d for the valid key.

<details>
<summary>Check answers (open after solving)</summary>

1. n=33,φ=20,d=7.
2. φ=48; 6 invalid, 7 valid; d=7 since 49≡1 mod 48.

</details>

---

## Module 32: RSA: Encryption and Decryption

*Source: PDF pp. 56–57.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Message space** | Use canonical integer message 0≤x<n. |
| **Encryption** | y=x^e mod n using the public key. |
| **Decryption** | x=y^d mod n using the private exponent. |
| **Method** | Use modular exponentiation (square and multiply) to calculate both powers. |
| **Efficiency** | Both use the same general algorithm; the number of modular operations depends on the exponent's bit length and bits. Actual costs need not be identical. |
| **Scope** | Textbook RSA illustrates the arithmetic; real RSA requires suitable padding and established libraries (supplement). |

### 2. Worked Example

**Question:** With n=77,e=7,d=43, encrypt x=5 and verify decryption.

**Solution:** 5²≡25; 5⁴≡9 mod 77. Then 5⁷≡9·25·5≡47. To decrypt, 47²≡53, 47⁴≡37, 47⁸≡60, 47^16≡58, 47^32≡53 (mod 77). Since 43=32+8+2+1, multiply residues 53·60·53·47 mod 77=5. Original recovered.

### 3. Practice Exercises

**Exercise 1 — Basic:** With n=33,e=3,d=7, encrypt x=4.

**Exercise 2 — Intermediate:** With n=33,e=3,d=7, decrypt y=31.

<details>
<summary>Check answers (open after solving)</summary>

1. 4³ mod 33=31.
2. 31⁷ mod 33=4.

</details>

---

## Module 33: RSA Correctness via Euler's Theorem

*Source: PDF pp. 59.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Key equation** | ed≡1 mod φ(n), so ed=1+kφ(n). |
| **Coprime messages** | If gcd(x,n)=1, then x^(ed)=x·(x^φ(n))^k≡x mod n by Euler. |
| **All residues (supplement)** | For distinct primes p,q, check modulo p and q separately. If p divides x, both sides are 0 mod p; otherwise use Fermat since p−1 divides φ(n). Repeat for q. |
| **Combine** | Since p and q are coprime and both divide x^(ed)−x, pq=n divides the difference. |
| **Conclusion** | D(E(x))=x for every canonical residue, including nonunits. |

### 2. Worked Example

**Question:** Verify correctness for p=3,q=11,e=3,d=7 and x=3 (not coprime to 33).

**Solution:** ed=21=1+20. Modulo 3, 3^21≡3≡0. Modulo 11, 3^10≡1, so 3^21≡3. As 3 and 11 are coprime, 3^21≡3 mod 33. Thus RSA recovers x even though Euler's theorem cannot be directly applied modulo 33.

### 3. Practice Exercises

**Exercise 1 — Basic:** Prove correctness for a coprime x in one equation.

**Exercise 2 — Intermediate:** Explain why reducing x^(ed) separately modulo p and q proves correctness for all residues.

<details>
<summary>Check answers (open after solving)</summary>

1. x^(ed)≡x·(x^φ(n))^k≡x.
2. Each prime divides the difference, so their product divides it. Fermat handles nonzero prime residues; zero residues are immediate.

</details>

---

## Module 34: RSA Security and the Factoring Problem

*Source: PDF pp. 58.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Public information** | n=pq and e are public. |
| **Factoring link** | Knowing p,q gives φ(n), allowing calculation of d. |
| **Reverse link for semiprime n** | Knowing φ(n) gives p+q=n−φ(n)+1; p and q are roots of t²−(p+q)t+n=0. |
| **Source correction** | Slide 360 calls integer factorization NP-hard. This is not an established complexity result. Factoring large suitable integers is believed hard for classical computers; do not state it is proven NP-hard. |
| **Security caveat** | Factoring difficulty alone is not a proof of textbook RSA security or equivalence of every RSA attack to factoring. Real systems need secure implementations and padding (supplement). |

### 2. Worked Example

**Question:** For small classroom values n=77, φ(n)=60, recover the prime factors algebraically.

**Solution:** p+q=77−60+1=18. Solve t²−18t+77=0=(t−7)(t−11). Thus p=7,q=11. This demonstrates the relation between knowing the totient and knowing the factorization.

### 3. Practice Exercises

**Exercise 1 — Basic:** For n=35 with φ(n)=24, find p,q.

**Exercise 2 — Intermediate:** Does the lecture's claim of NP-hard factorization follow from the fact that large numbers are hard to factor?

<details>
<summary>Check answers (open after solving)</summary>

1. p+q=12; roots of t²−12t+35 are 5 and 7.
2. No. Computational difficulty in practice is not a proof of NP-hardness.

</details>

---

## Module 35: ISBN-10: Validating a Check Digit

*Source: PDF pp. 62–63.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **ISBN** | International Standard Book Number; the lecture mentions ISBN-10 and ISBN-13, and gives the ISBN-10 rule. |
| **ISBN-10 structure** | 10 symbols; first nine digits identify group/language, publisher and title; final symbol is check digit, with X=10. |
| **Validity rule** | Σ(i·xᵢ), i=1,…,10, must be 0 modulo 11. |
| **Method** | Ignore hyphens; convert final X to 10; multiply each digit by its position, sum and reduce mod 11. |
| **Scope** | Check digits detect errors; they are not cryptographic encryption. ISBN-13 uses a different rule not covered in this PDF. |

### 2. Worked Example

**Question:** Validate 0-84-930149-X.

**Solution:** Digits 0,8,4,9,3,0,1,4,9,10. Weighted sum =0+16+12+36+15+0+7+32+81+100=299. 299 mod 11=2, so this ISBN-10 is invalid.

### 3. Practice Exercises

**Exercise 1 — Basic:** Validate 0-07-289905-0.

**Exercise 2 — Intermediate:** Validate 0-306-40615-2.

<details>
<summary>Check answers (open after solving)</summary>

1. Weighted sum 231, divisible by 11: valid.
2. Weighted sum 165, divisible by 11: valid.

</details>

---

## Module 36: ISBN-10: Finding the Missing Check Digit

*Source: PDF pp. 62–63.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Given** | First nine digits x₁,…,x₉. |
| **Sum** | S=Σ(i·xᵢ), i=1,…,9. |
| **Equation** | S+10x₁₀≡0 mod 11. |
| **Shortcut** | Since 10≡−1 mod 11, x₁₀=S mod 11; write X if result is 10. |
| **Check** | Reinsert the digit and verify the complete weighted sum is divisible by 11. |

### 2. Worked Example

**Question:** Find the check digit of 0-07-119881.

**Solution:** Digits 0,0,7,1,1,9,8,8,1. S=0+0+21+4+5+54+56+64+9=213. 213 mod 11=4, so the check digit is 4. Check 213+40=253=23·11.

### 3. Practice Exercises

**Exercise 1 — Basic:** Find the missing check digit in 0-306-40615-?.

**Exercise 2 — Intermediate:** Find the missing check digit for first nine digits 123456789.

<details>
<summary>Check answers (open after solving)</summary>

1. 2.
2. S=285; 285 mod 11=10, so X.

</details>

---

## Module 37: Hash Functions: Self-study Scope

*Source: PDF pp. 1–2.*

### 1. Theory & Knowledge

| Concept / rule | Definition, formula, or use |
|---|---|
| **Lecture scope** | Page 1 lists hash functions as self-study; the PDF contains no hash-function definition, formula or worked problem. |
| **Supplementary definition** | A hash function maps inputs to output values in a fixed range. Cryptographic hashes typically output a fixed-length bit string. |
| **Collision** | Two different inputs with the same output. |
| **Illustrative toy hash** | h(x)=x mod m is a simple noncryptographic hash of integers; it is not secure for cryptographic use. |
| **References in slide** | Rosen, Chapter 4; Bogart et al., Chapter 2. These are listed references, not additional files consulted for this guide. |

### 2. Worked Example

**Question:** For the supplementary toy hash h(x)=x mod 7, find h(10) and h(17).

**Solution:** 10 mod 7=3 and 17 mod 7=3. Because 10≠17 but outputs match, this is a collision. This example illustrates a concept not taught in the provided slides.

### 3. Practice Exercises

**Exercise 1 — Basic:** For h(x)=x mod 5, compute h(12).

**Exercise 2 — Intermediate:** Give two distinct nonnegative inputs with h(x)=4 for h(x)=x mod 7.

<details>
<summary>Check answers (open after solving)</summary>

1. 2.
2. 4 and 11, for example.

</details>

---

