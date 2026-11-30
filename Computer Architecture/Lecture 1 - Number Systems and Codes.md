# Lecture 1: Number Systems and Codes

> Computer Architecture — Final Exam Review  
> Source: Lec2_Number Systems and Codes.pdf (53 slides)

## 1. Information Representation (Slides 4–6)

![Bit, nibble and byte](assets/lecture-1/bit-byte.svg)


Computers use numbers to represent and process information precisely.

| Unit | Meaning |
|---|---|
| Bit (binary digit) | 0 or 1; false/true; off/on |
| Nibble | 4 bits |
| Byte | 8 bits |
| Word | One or more bytes, depending on the architecture |

- N bits represent up to **2ᴺ different values**.
- To represent M different values, the minimum number of bits is **⌈log₂ M⌉** (round up).

Examples: 4 bits → 16 values; 32 values → 5 bits; 64 values → 6 bits; 1024 values → 10 bits.

## 2. Number Systems (Slides 7–10)

A **weighted-positional number system** uses the position of each digit to determine its value. The base (radix) R is the number of allowed digit symbols.

| System | Base | Digits | Position weights |
|---|---:|---|---|
| Binary | 2 | 0, 1 | Powers of 2 |
| Octal | 8 | 0–7 | Powers of 8 |
| Decimal | 10 | 0–9 | Powers of 10 |
| Hexadecimal | 16 | 0–9, A–F | Powers of 16 |

Hexadecimal: A = 10, B = 11, C = 12, D = 13, E = 14, F = 15.

### Positional value

![Binary positional weights](assets/lecture-1/place-value.svg)


$$
(a_n\ldots a_0.f_1\ldots f_m)_R
=\sum_{i=0}^{n}a_iR^i+\sum_{j=1}^{m}f_jR^{-j}
$$

- Integer weights: R⁰, R¹, R², ... (from right to left).
- Fraction weights: R⁻¹, R⁻², ... (from left to right).
- Example: (593.68)₁₀ = 5 × 10² + 9 × 10¹ + 3 × 10⁰ + 6 × 10⁻¹ + 8 × 10⁻².
- In C, the prefix `0x` means hexadecimal: `0x32` = (32)₁₆ = (50)₁₀.
- MSB = most significant bit (leftmost); LSB = least significant bit (rightmost).

## 3. Base Conversion (Slides 11–20)

### 3.1 Base R → Decimal

Multiply each digit by its position weight and add the results.

| Input | Calculation | Decimal |
|---|---|---:|
| (1101.101)₂ | 8 + 4 + 1 + 1/2 + 1/8 | 13.625 |
| (572.6)₈ | 5×64 + 7×8 + 2 + 6/8 | 378.75 |
| (2A.8)₁₆ | 2×16 + 10 + 8/16 | 42.5 |
| (341.24)₅ | 3×25 + 4×5 + 1 + 2/5 + 4/25 | 96.56 |

### 3.2 Decimal → Binary: Sum-of-Weights Method

Find powers of 2 whose sum equals the number. Put 1 at those positions and 0 elsewhere.

- 58 = 32 + 16 + 8 + 2 → (111010)₂.
- 0.625 = 1/2 + 1/8 → (0.101)₂.

### 3.3 Decimal → Base R: Whole Numbers

Repeatedly divide by R until the quotient is 0. Read remainders **from bottom to top**. The first remainder is the LSB and the last is the MSB in binary.

| Division by 2 | Quotient | Remainder |
|---|---:|---:|
| 43 ÷ 2 | 21 | 1 |
| 21 ÷ 2 | 10 | 1 |
| 10 ÷ 2 | 5 | 0 |
| 5 ÷ 2 | 2 | 1 |
| 2 ÷ 2 | 1 | 0 |
| 1 ÷ 2 | 0 | 1 |

Result: (43)₁₀ = (101011)₂.

Dividend = number being divided; divisor = number used to divide; quotient = integer result; remainder = amount left.

### 3.4 Decimal → Base R: Fractions

Repeatedly multiply the fractional part by R. Record the integer part (carry) at each step. Read carries **from top to bottom**. Stop when the remaining fraction is 0 or the required precision is reached.

| Multiplication by 2 | Carry |
|---|---:|
| 0.3125 × 2 = 0.625 | 0 |
| 0.625 × 2 = 1.25 | 1 |
| 0.25 × 2 = 0.50 | 0 |
| 0.50 × 2 = 1.00 | 1 |

Result: (0.3125)₁₀ = (0.0101)₂.

For a mixed number, convert the integer and fractional parts separately.

### 3.5 Conversion Between Bases

![Binary to hexadecimal: groups of four](assets/lecture-1/base-groups.svg)


General method: source base → decimal → target base.

Shortcuts:

| Target/source base | Binary group size |
|---|---:|
| Base 4 | 2 bits |
| Octal | 3 bits |
| Hexadecimal | 4 bits |

Group integer bits from right to left and fractional bits from left to right, starting at the binary point. Add zeros at the outside ends if needed. Reverse the process to convert back to binary.

- Binary → octal: (010 111 011 001.101 110)₂ = (2731.56)₈.
- Binary → hex: (0101 1101 1001.1011 1000)₂ = (5D9.B8)₁₆.
- Octal ↔ hexadecimal: convert through binary or decimal.

| Hex | Binary | Hex | Binary |
|---|---|---|---|
| 0 | 0000 | 8 | 1000 |
| 1 | 0001 | 9 | 1001 |
| 2 | 0010 | A | 1010 |
| 3 | 0011 | B | 1011 |
| 4 | 0100 | C | 1100 |
| 5 | 0101 | D | 1101 |
| 6 | 0110 | E | 1110 |
| 7 | 0111 | F | 1111 |

### 3.6 Applications

![Memory: byte addresses and words](assets/lecture-1/memory-address.svg)


Number systems are used in logic function simplification (e.g., Quine–McCluskey) and memory addressing. Binary-based memory sizes often use powers of 2.

Example (slide 20): 2¹⁰ = 1024 bytes, 4 bytes per word.

- Byte addresses: 0–1023; 10 bits per address.
- Number of words = 1024 ÷ 4 = **256**.
- Each word contains 4 consecutive bytes.

## 4. Negative Numbers (Slides 21–38)

![8-bit representation of −5](assets/lecture-1/signed-bits.svg)


**Unsigned numbers** represent non-negative values only. **Signed numbers** represent positive numbers, negative numbers and zero.

The MSB is the sign bit in the three signed representations: 0 = non-negative, 1 = negative (including negative zero where supported).

### 4.1 Sign-and-Magnitude

- First bit = sign; remaining bits = magnitude (absolute value).
- To negate, invert only the sign bit.
- Example (8 bits): +33 = 00100001; −33 = 10100001.
- Two zeros: 00000000 (+0), 10000000 (−0).

### 4.2 One's Complement (1s Complement)

- To negate, invert every bit (0 ↔ 1).
- For positive magnitude x, the unsigned bit-pattern value of its negative code is 2ⁿ − x − 1.
- Example (8 bits): +12 = 00001100 → −12 = 11110011.
- Two zeros: 00000000 (+0), 11111111 (−0).

### 4.3 Two's Complement (2s Complement)

- To negate, invert every bit and add 1 (keep only n bits).
- For positive magnitude x, the unsigned bit-pattern value of its negative code is 2ⁿ − x.
- Example (8 bits): +12 = 00001100 → invert 11110011 → add 1 → −12 = 11110100.
- To decode a negative pattern, invert and add 1 to find its unsigned magnitude, then apply the minus sign.
- Alternative: unsigned pattern value − 2ⁿ when MSB = 1.
- Only one zero: 00000000.
- The smallest two's-complement value cannot be negated within the same bit width.

### 4.4 Value Ranges (n bits)

| Representation | Minimum | Maximum | 8-bit range |
|---|---|---|---|
| Unsigned | 0 | 2ⁿ − 1 | 0 to 255 |
| Sign-and-Magnitude | −(2ⁿ⁻¹ − 1) | 2ⁿ⁻¹ − 1 | −127 to 127 |
| One's Complement | −(2ⁿ⁻¹ − 1) | 2ⁿ⁻¹ − 1 | −127 to 127 |
| Two's Complement | −2ⁿ⁻¹ | 2ⁿ⁻¹ − 1 | −128 to 127 |

### 4.5 Comparison (4-bit system)

All three signed representations use 0000–0111 for +0 through +7.

| Decimal | Sign-and-Magnitude | One's Complement | Two's Complement |
|---:|---|---|---|
| −0 | 1000 | 1111 | — |
| −1 | 1001 | 1110 | 1111 |
| −2 | 1010 | 1101 | 1110 |
| −3 | 1011 | 1100 | 1101 |
| −4 | 1100 | 1011 | 1100 |
| −5 | 1101 | 1010 | 1011 |
| −6 | 1110 | 1001 | 1010 |
| −7 | 1111 | 1000 | 1001 |
| −8 | — | — | 1000 |

### 4.6 Complement on Fractions

Keep the binary point at the same position.

- One's complement: invert all bits. 0101.01 → 1010.10.
- Two's complement: invert all bits, then add 1 at the least significant bit position. 0101.01 → 1010.10 + 0.01 → 1010.11.

### 4.7 Binary Arithmetic

Basic addition: 0+0=0; 0+1=1; 1+0=1; 1+1=10 (carry 1); 1+1+1=11.

| Operation | One's Complement | Two's Complement |
|---|---|---|
| Addition A + B | Add bits; add any carry out of MSB back to LSB (end-around carry) | Add bits; discard carry out of MSB |
| Subtraction A − B | A + one's complement of B; apply end-around carry | A + two's complement of B; discard final carry |
| Overflow | Check signs and representable range | Check signs or carry into/out of MSB |

Examples (4 bits):

| Method | Operation | Result | Overflow? |
|---|---|---|---|
| 1s | +3 + 4: 0011 + 0100 | 0111 = +7 | No |
| 1s | +5 − 5: 0101 + 1010 | 1111 = −0 | No |
| 1s | −2 − 5: 1101 + 1010 | 10111 → 0111 + 1 = 1000 = −7 | No |
| 1s | −3 − 7: 1100 + 1000 | 10100 → 0101 = +5 | Yes |
| 2s | −2 − 6: 1110 + 1010 | 11000 → 1000 = −8 | No |
| 2s | +6 − 3: 0110 + 1101 | 10011 → 0011 = +3 | No |
| 2s | +4 − 7: 0100 + 1001 | 1101 = −3 | No |

### 4.8 Overflow

Overflow occurs when the true result is outside the range of the fixed-width signed representation.

For signed addition:
- Positive + positive → negative: overflow.
- Negative + negative → positive: overflow.
- Opposite signs: no overflow in addition.
- For two's complement, overflow also occurs when carry into the MSB differs from carry out of the MSB.
- For two's-complement subtraction A − B: overflow if A and B have different sign bits and the result has a different sign bit from A.
- Carry out alone does **not** mean signed overflow.

4-bit two's complement range: −8 to +7.

- 5 + 6 = 11: 0101 + 0110 = 1011 (−5) → overflow.
- −7 − 3 = −10: 1001 + 1101 = 10110 → 0110 (+6) → overflow.
- −3 − 6 = −9: 1101 + 1010 = 10111 → 0111 (+7) → overflow.

## 5. Fixed-Point and Floating-Point Numbers (Slides 39–44)

### 5.1 Fixed-Point

The binary point is at a fixed, assumed position. Fixed-point numbers have a limited range.

- With 8-bit two's complement and no fraction bits: range −128 to +127.
- With 8 total bits and 2 fraction bits: 011010.11 = 26.75; 111110.11 = −1.25.
- Each additional fraction bit gives finer precision but reduces the integer range for the same total bit width.

### 5.2 Floating-Point

![Floating-point example from the lecture](assets/lecture-1/float-format.svg)


Floating-point numbers can represent very large or very small values.

Three parts: **sign | mantissa | exponent**.

$$
\text{Value}=(-1)^s\times M\times 2^E
$$

- Sign s: 0 = positive; 1 = negative.
- Mantissa M: significant digits of the number.
- Exponent E: moves the binary point; may use complement or excess (biased) format.
- Normalization in this lecture: nonzero mantissa has form 0.1...₂.
- More mantissa bits → better precision.
- More exponent bits → larger range.

Examples of normalization:

- 0.01101 × 2⁴ = 0.1101 × 2³.
- 101011.0110 × 2⁻⁴ = 0.1010110110 × 2².
- −6.5 = −110.1₂ = −0.1101₂ × 2³.
- 0.1875 = 0.0011₂ = 0.11₂ × 2⁻².

Example format from slides: 1 sign bit, 5 normalized mantissa bits, 4 exponent bits.

| Decimal | Sign | Mantissa | Exponent (1s) | Exponent (2s) |
|---|---|---|---|---|
| −6.5 | 1 | 11010 | 0011 | 0011 |
| 0.1875 | 0 | 11000 | 1101 | 1110 |

Note: This is the lecture's example format, not an IEEE 754 layout.

## 6. Decimal Codes (Slides 45–47)

A decimal code represents each decimal digit separately using a 4-bit code. It is useful for storing or transmitting decimal data when little arithmetic is needed. Code length is the number of digits/bits in a codeword.

### Binary-Coded Decimal (BCD / 8421)

| Decimal digit | BCD | Decimal digit | BCD |
|---:|---|---:|---|
| 0 | 0000 | 5 | 0101 |
| 1 | 0001 | 6 | 0110 |
| 2 | 0010 | 7 | 0111 |
| 3 | 0011 | 8 | 1000 |
| 4 | 0100 | 9 | 1001 |

- Valid codes: 0000–1001. Invalid codes: 1010–1111.
- Easy conversion, but arithmetic is more complex.
- Suitable for keypad inputs and similar interfaces.
- BCD is **not** the same as ordinary binary.

Examples:

- (234)₁₀ = (0010 0011 0100)BCD, but (11101010)₂.
- (7093)₁₀ = (0111 0000 1001 0011)BCD.
- (1000 0110)BCD = (86)₁₀.
- (1001 0100 0111 0010)BCD = (9472)₁₀.

**Source scope:** Excess-3, 2421 and 84-2-1 are listed on slide 3, but no explanation or code tables for them are included in the lecture. They are not expanded here.

## 7. Alphanumeric Codes (Slides 48–50)

Computers use character codes for letters, digits, special symbols and non-printable control characters (e.g., NUL, BEL, CR).

- **ASCII:** American Standard Code for Information Interchange.
- Standard ASCII uses 7 bits → 128 possible codes; an extra parity bit may be added for error detection.
- Unicode is another character coding standard, mentioned in the lecture.

| Character | 7-bit ASCII | Decimal |
|---|---|---:|
| Space | 0100000 | 32 |
| '0' | 0110000 | 48 |
| '9' | 0111001 | 57 |
| 'A' | 1000001 | 65 |
| 'B' | 1000010 | 66 |
| 'Z' | 1011010 | 90 |
| 'a' | 1100001 | 97 |
| 'z' | 1111010 | 122 |

ASCII table (slide 50): combine the 3 MSBs from the column and the 4 LSBs from the row. Example: A = 100 + 0001 = 1000001 (concatenation).

The character '0' has an ASCII code different from the numeric binary value 0.

## 8. Error Detection (Slides 51–53)

Transmission errors can change bits. Error detection allows a receiver to request retransmission.

### 8.1 Parity Bit

![Even parity: an extra bit detects a single bit error](assets/lecture-1/parity.svg)


An extra bit is added to control the total number of 1s.

| Number of 1s in data | Even parity bit | Odd parity bit |
|---|---|---|
| Even | 0 | 1 |
| Odd | 1 | 0 |

Example: A = 1000001 (two 1s).

- Even parity: 1000001 0.
- Odd parity: 1000001 1.

The receiver checks whether the total number of 1s has the expected parity.

- Detects any odd number of bit errors, including single-bit errors.
- Does not detect an even number of bit errors.
- A single parity bit cannot locate or correct the wrong bit.

Example (odd parity): 10011 → 10001 (one bit changed, detected); 10011 → 10101 (two bits changed, not detected).

### 8.2 Block Parity (Two-Dimensional Parity)

Parity bits can be added to every row and column of a data block.

Example (odd parity, based on slide 53):

| Data | Row parity |
|---|---:|
| 0110 | 1 |
| 0001 | 0 |
| 1011 | 0 |
| 1111 | 1 |
| 1001 | 1 |
| 0101 | 0 |
| **Column parity: 1001** | — |

Checking both rows and columns improves error detection; one changed data bit produces a mismatch in its row and column.

---

## Final Exam Quick Review

| Topic | Key rule |
|---|---|
| Number of values | 2ⁿ for n bits |
| Required bits | ⌈log₂ M⌉ |
| Base R → decimal | Sum of digit × position weight |
| Decimal integer → base R | Repeated division; read remainders backward |
| Decimal fraction → base R | Repeated multiplication; read carries forward |
| Binary ↔ octal / hex | Groups of 3 / 4 bits |
| Sign-and-Magnitude negation | Flip sign bit |
| One's Complement negation | Flip all bits |
| Two's Complement negation | Flip all bits + 1 at LSB |
| One's Complement addition | End-around carry |
| Two's Complement addition | Discard final carry |
| Signed overflow | True result outside the representable range |
| Floating-point | Sign, mantissa, exponent |
| BCD | 4 bits per decimal digit |
| ASCII | 7-bit character code |
| Parity | Detects odd numbers of bit errors |

**Common mistakes:** Confusing BCD with binary; reading remainders in the wrong order; grouping fractional bits from the wrong end; forgetting bit width or end-around carry; confusing carry out with signed overflow; using the wrong normalization convention.
