# Lecture 3: Computer Basis and Data Represetation in Computer Systems

> Introduction to Computer Science · VGU · Final Exam Study Notes  
> Source: **Week0304.pdf**, Pham Trung-Kien, PhD (157 PDF pages).  
> Computer Basics, Data Representation in Computer Systems, Boolean Algebra and Digital Logic.

The title follows the requested filename. The source uses the terms **Computer Basics** and **Data Representation**. Page numbers below refer to PDF pages, not the printed slide numbers.

## Contents

| Part | Topic | PDF pages |
|---|---|---:|
| 1 | Computer Basics | 2–57 |
| 2 | Data Representation in Computer Systems | 58–101 |
| 3 | Boolean Algebra and Digital Logic | 102–156 |

---

# Part 1. Computer Basics

## 1.1. Computer Organization and Architecture (pp. 4–6)

| Computer Organization | Computer Architecture |
|---|---|
| Physical implementation of a computer | Logical features visible to a programmer |
| Circuit design, control signals, memory types | Instruction sets, instruction formats, data types, addressing modes |
| How does a computer work? | How is the computer designed logically? |

Studying these topics helps us design better programs, compilers, operating systems and device drivers; optimize program behavior; benchmark performance; and understand time, space and cost trade-offs.

**Principle of Equivalence of Hardware and Software:** A task performed by software can also be implemented in hardware, and hardware operations can be implemented in software, assuming speed is not a concern. The boundary between organization and architecture is not always clear.

## 1.2. Basic Computer Components (p. 7)

| Component | Function |
|---|---|
| Processor (CPU) | Interprets and executes program instructions |
| Memory | Stores data and programs |
| Input/Output (I/O) system | Transfers data between the computer and external devices |

## 1.3. Units of Measurement (pp. 8–13)

### Capacity and speed

| Prefix | Decimal power | Binary power (lecture convention) | IEC binary prefix |
|---|---:|---:|---|
| Kilo (K) | $10^3$ | $2^{10}$ | Ki |
| Mega (M) | $10^6$ | $2^{20}$ | Mi |
| Giga (G) | $10^9$ | $2^{30}$ | Gi |
| Tera (T) | $10^{12}$ | $2^{40}$ | Ti |
| Peta (P) | $10^{15}$ | $2^{50}$ | Pi |
| Exa (E) | $10^{18}$ | $2^{60}$ | Ei |
| Zetta (Z) | $10^{21}$ | $2^{70}$ | Zi |
| Yotta (Y) | $10^{24}$ | $2^{80}$ | Yi |

The lecture uses KB, MB and GB for binary memory capacities. The IEC column is added to distinguish binary units from decimal units.

| Unit | Binary capacity |
|---|---:|
| 1 KiB (lecture: 1 KB) | 1,024 bytes |
| 1 MiB (lecture: 1 MB) | 1,048,576 bytes |
| 1 GiB (lecture: 1 GB) | 1,073,741,824 bytes |
| 1 TiB (lecture: 1 TB) | 1,099,511,627,776 bytes |

**Source note:** Page 10 gives the numerical value of $2^{40}$ for $2^{30}$. The correct values are shown above.

**Hertz (Hz):** Clock cycles per second.

- 1 MHz = 1,000,000 Hz.
- 1 GHz = 1,000,000,000 Hz.
- CPU clock frequency is usually measured in MHz or GHz.
- RAM and disk capacity are measured in bytes and larger units.

### Time and distance

| Prefix | Symbol | Factor |
|---|---|---:|
| Milli | m | $10^{-3}$ |
| Micro | μ | $10^{-6}$ |
| Nano | n | $10^{-9}$ |
| Pico | p | $10^{-12}$ |
| Femto | f | $10^{-15}$ |
| Atto | a | $10^{-18}$ |
| Zepto | z | $10^{-21}$ |
| Yocto | y | $10^{-24}$ |

A millisecond is $10^{-3}$ seconds; a nanosecond is $10^{-9}$ seconds; a micron (micrometer) is $10^{-6}$ meters.

Lecture examples: HDD access time 10–20 ms; main memory access time 50–70 ns; chip circuit dimensions measured in micrometers. These are illustrative historical specifications.

### Clock frequency and cycle time

$$
T=\frac{1}{f}
$$

If frequency is in MHz, cycle time in ns is $1000/f_{MHz}$. If frequency is in GHz, cycle time in ns is $1/f_{GHz}$.

**Example (p. 13):** 133 MHz bus:

$$
T=\frac{1}{133\times10^6}\approx7.52\text{ ns}
$$

## 1.4. Understanding Computer Specifications (pp. 14–23)

| Term | Meaning |
|---|---|
| Microprocessor | Executes program instructions; the brain of the system |
| RAM | Random Access Memory; directly access contents using their location |
| SDRAM | Synchronous Dynamic RAM |
| Cache | Temporary memory faster to access than RAM |
| L1 / L2 cache | L1 is normally smaller and faster than L2 |
| HDD | Hard disk drive; stores data and programs |
| RPM | Revolutions per minute; rotational speed of a disk |
| ATA | Advanced Technology Attachment; disk interface |
| DVD | Optical storage; about 4.7 GB in lecture example |
| DVD ±RW | Rewritable DVD; 16× describes drive speed |
| Ports | Connections for transferring data to and from external devices |
| Serial port | Sends data sequentially along one or two data lines |
| Parallel port | Sends several bits simultaneously on multiple data lines |
| USB | Universal Serial Bus; self-configuring serial interface supporting plug and play |
| PCI | Peripheral Component Interconnect; dedicated I/O expansion bus |
| Video card | Memory and processing support for the display |
| Sound card | Audio input/output support |
| Refresh rate | Number of times the display updates per second (Hz) |
| Dot pitch | Distance between display dots; relates to image clarity |

**Lecture advertisement example:** Intel Pentium Dual Core at 3.06 GHz, 4 GB DDR SDRAM at 1333 MHz, 128 KB L1 cache, 2 MB L2 cache, 500 GB serial ATA disk at 7200 RPM, four USB ports, serial and parallel ports, PCI/PCIe expansion, 16× DVD±RW, 1 GB PCIe video card, PCIe sound card and 10/100/1000 Ethernet. Monitor example: 0.24 mm dot pitch and 75 Hz refresh rate; 1280 × 1024 resolution.

Larger RAM can support larger programs and reduce slow storage access. Faster disk rotation can improve data delivery, but other factors also matter. Standards help components behave as expected and work together.

**Terminology note:** Page 21 calls PCI “peripheral component interface”; its standard expansion is Peripheral Component Interconnect.

## 1.5. Standards Organizations (pp. 24–27)

| Organization | Full Name / Function |
|---|---|
| IEEE | Institute of Electrical and Electronics Engineers; standards for hardware, data representation and signaling |
| ITU | International Telecommunication Union; interoperability in telecommunications, data communications and telephony |
| ANSI | American National Standards Institute; US standards |
| BSI | British Standards Institution; UK standards |
| ISO | International Organization for Standardization; international hardware, software and manufacturing standards |

The lecture notes that ISO is derived from the Greek word *isos* (equal), rather than being an ordinary acronym.

## 1.6. Historical Development (pp. 28–38)

The lecture groups the evolution of computers by their dominant technology. Dates are approximate.

| Generation | Period in lecture | Technology | Examples |
|---|---|---|---|
| 0 | 1642–1945 | Mechanical calculating machines | Calculating Clock, Pascaline, Difference Engine, punched cards |
| 1 | 1945–1953 | Vacuum tubes | ABC, ENIAC, IBM 650 |
| 2 | 1954–1965 | Transistors | IBM 7094, IBM 1401, DEC PDP-1, UNIVAC 1100, CDC 1604 |
| 3 | 1965–1980 | Integrated circuits (IC) | IBM 360, DEC PDP-8/PDP-11, Cray-1 |
| 4 | 1980 onward (open-ended in slides) | Very Large Scale Integration (VLSI) | Intel 4004, 8080, 8086, 8088 |

### Important machines and people

| Machine / person | Contribution |
|---|---|
| Wilhelm Schickard | Calculating Clock |
| Blaise Pascal | Pascaline |
| Charles Babbage | Difference Engine; designed the Analytical Engine, which he did not complete |
| Herman Hollerith | Punched-card tabulating machines; punched cards were used for input into the 1970s |
| Atanasoff–Berry Computer (ABC) | Solved systems of linear equations; John Atanasoff and Clifford Berry, Iowa State University; lecture dates 1937–1938 |
| ENIAC | Electronic Numerical Integrator and Computer; early general-purpose electronic computer; John Mauchly and J. Presper Eckert, University of Pennsylvania, 1946 |
| IBM 650 | Early mass-produced computer; 1955 in lecture, phased out in 1969 |
| Intel 4004 | Early 4-bit microprocessor; later Intel models contributed to personal computing |

First-generation manufacturers also included UNIVAC, Engineering Research Associates (ERA) and Computer Research Corporation (CRC). UNIVAC and ERA were bought by Remington Rand (an ancestor of Unisys); CRC was bought by Underwood.

Second-generation systems had few architectural similarities. IBM dominated the third generation; the other major manufacturers were called **BUNCH**: Burroughs, Unisys, NCR, Control Data and Honeywell (as listed in the lecture).

VLSI is described in the lecture as more than 10,000 components per chip, enabling microprocessors.

### Moore's Law and Rock's Law

| Law | Lecture description |
|---|---|
| Moore's Law (1965), Gordon Moore | Transistor density doubles approximately every year in the original lecture wording; later version: every 18 months |
| Rock's Law, Arthur Rock | Cost of capital equipment for semiconductor production doubles every four years |

The lecture contrasts a stated historical chip-plant cost of $12,000 in 1968 with over $4 billion in 2010. These are source illustrations, not independently verified economic data. The central idea is that rising manufacturing costs and physical limits constrain technology growth; exponential trends cannot continue forever.

## 1.7. Computer Level Hierarchy (pp. 39–45)

Complex systems use **abstraction** and **divide and conquer**. Each virtual machine layer hides details of the lower layer and calls on it to perform tasks. Digital circuits ultimately carry out the work.

| Level | Name | Function / Example |
|---:|---|---|
| 6 | User | Run applications and interact with user interfaces |
| 5 | High-Level Language | Write programs in C, Pascal, Lisp, Java |
| 4 | Assembly Language | Process symbolic machine instructions from a compiler or programmer |
| 3 | System Software | Control processes and protect resources; assembly instructions may pass through without change |
| 2 | Machine / ISA | Machine-specific instruction set; machine code needs no compiler, assembler or interpreter |
| 1 | Control | Decode instructions, control execution and move data |
| 0 | Digital Logic | Gates, wires, circuits and chips implement the logic |

**ISA:** Instruction Set Architecture.

At the control level, a **microprogrammed control unit** uses low-level microinstructions implemented by hardware. A **hardwired control unit** uses dedicated circuits to directly implement instruction control.

## 1.8. Von Neumann Architecture (pp. 46–53)

ENIAC was originally programmed by changing plugs and wires. Each new type of problem could require a different hardware configuration and days of work.

Mauchly and Eckert conceived of storing instructions in memory. The stored-program idea is associated with John von Neumann.

**Stored-program computer:** Stores program instructions and data in main memory.

Main characteristics:

- CPU, main memory and input/output system.
- Sequential instruction processing.
- A shared data path between CPU and main memory.

~~~mermaid
flowchart LR
    subgraph CPU["Central Processing Unit"]
        PC["Program Counter and Registers"]
        CU["Control Unit"]
        ALU["Arithmetic Logic Unit"]
        PC <--> CU
        PC <--> ALU
        CU <--> ALU
    end
    CU <--> M["Main Memory: instructions + data"]
    ALU <--> IO["Input / Output"]
~~~

| Component | Function |
|---|---|
| Control Unit (CU) | Fetches and decodes instructions; controls data movement and execution |
| Arithmetic Logic Unit (ALU) | Performs arithmetic and logical operations |
| Registers | Small, fast storage inside the CPU for data and results |
| Program Counter (PC) | Holds the location of the next instruction |
| Main memory | Stores instructions and data |
| I/O | Communicates with external devices |

### Fetch–Decode–Execute Cycle

1. **Fetch:** CU uses the program counter to fetch the next instruction from memory.
2. **Decode:** CU interprets the instruction for execution.
3. **Operand fetch:** Required data is retrieved from memory into CPU registers if needed.
4. **Execute:** ALU performs the operation; results go to registers or memory.

**Von Neumann bottleneck:** Instructions and data share the CPU–memory communication path, which can limit throughput.

## 1.9. Non-Von Neumann Models (pp. 54–56)

Improvements to conventional stored-program computers include specialized buses, floating-point units and cache memory. Major increases in throughput can also use more processors.

| Concept | Meaning |
|---|---|
| Multiprocessor | System with multiple processors |
| Multicore | Multiple CPU cores on a single chip (e.g. dual-core, quad-core) |
| Multitasking | Running or sharing time among multiple tasks |
| Multithreading | Dividing applications into smaller execution units called threads, which may run across processors |

The lecture gives historical examples: dual-processor systems in the late 1960s; 32-processor supercomputers in the 1970s; 1,000-processor systems in the 1980s; IBM Blue Gene announced in 1999 with a million-processor design goal.

Example: browsing the web while burning a CD.

---

# Part 2. Data Representation in Computer Systems

## 2.1. Basic Data Units (pp. 61–62)

| Unit | Meaning |
|---|---|
| Bit | Smallest information unit; 0 or 1, low or high, off or on |
| Nibble | 4 bits |
| Byte | 8 bits = 2 nibbles |
| Word | Contiguous group of bits/bytes; common word sizes are 16, 32 and 64 bits |

A byte has a **high-order nibble** and **low-order nibble**. In a byte-addressable system, each byte has an address. In a word-addressable system, each word is the smallest addressable unit.

**MSB:** Most Significant Bit (leftmost bit).  
**LSB:** Least Significant Bit (rightmost bit).

## 2.2. Positional Numbering Systems (pp. 63–65)

A **radix (base)** is the number of different digits in a numbering system. Each digit is multiplied by a power of the base according to its position.

$$
(d_m\ldots d_0.d_{-1}\ldots d_{-k})_r=\sum_{i=-k}^{m}d_i r^i
$$

| System | Base | Digits |
|---|---:|---|
| Binary | 2 | 0, 1 |
| Octal | 8 | 0–7 |
| Decimal | 10 | 0–9 |
| Hexadecimal | 16 | 0–9, A–F |

**Examples from lecture:**

$$
947_{10}=9(10^2)+4(10^1)+7(10^0)
$$

$$
5836.47_{10}=5(10^3)+8(10^2)+3(10)+6+4(10^{-1})+7(10^{-2})
$$

$$
11001_2=16+8+1=25_{10}
$$

Any integer can be represented exactly in any integer base greater than one.

## 2.3. Converting Between Bases (pp. 66–71)

### Base r → Decimal

Multiply each digit by its positional weight and add the results.

Example: $21001_3=2(81)+1(27)+1=190_{10}$.

### Decimal integer → Base r

Repeatedly divide by the target base. Record remainders until the quotient becomes zero. Read the remainders **bottom to top**.

| Division by 3 | Quotient | Remainder |
|---|---:|---:|
| 190 ÷ 3 | 63 | 1 |
| 63 ÷ 3 | 21 | 0 |
| 21 ÷ 3 | 7 | 0 |
| 7 ÷ 3 | 2 | 1 |
| 2 ÷ 3 | 0 | 2 |

$$190_{10}=21001_3=10111110_2$$

### Decimal fraction → Base r

Multiply the fractional part by the target base repeatedly. Record each integer part, then continue with the remaining fraction. Read digits **top to bottom**. Stop when the remaining fraction is zero or enough digits have been obtained.

| Multiplication | Integer digit | Remaining fraction |
|---|---:|---:|
| 0.8125 × 2 = 1.625 | 1 | 0.625 |
| 0.625 × 2 = 1.25 | 1 | 0.25 |
| 0.25 × 2 = 0.5 | 0 | 0.5 |
| 0.5 × 2 = 1.0 | 1 | 0 |

$$0.8125_{10}=0.1101_2$$

### Decimal, Binary, Hexadecimal and Octal Table

| Decimal | Binary (4 bits) | Hex | Octal |
|---:|---|---|---|
| 0 | 0000 | 0 | 0 |
| 1 | 0001 | 1 | 1 |
| 2 | 0010 | 2 | 2 |
| 3 | 0011 | 3 | 3 |
| 4 | 0100 | 4 | 4 |
| 5 | 0101 | 5 | 5 |
| 6 | 0110 | 6 | 6 |
| 7 | 0111 | 7 | 7 |
| 8 | 1000 | 8 | 10 |
| 9 | 1001 | 9 | 11 |
| 10 | 1010 | A | 12 |
| 11 | 1011 | B | 13 |
| 12 | 1100 | C | 14 |
| 13 | 1101 | D | 15 |
| 14 | 1110 | E | 16 |
| 15 | 1111 | F | 17 |

### Binary ↔ Hexadecimal / Octal

- Hexadecimal: group binary digits into **4-bit groups** from the radix point.
- Octal: group binary digits into **3-bit groups**.
- For whole numbers, add leading zeros if needed.
- Reverse conversion: replace each hex digit by four bits or each octal digit by three bits.

Lecture example:

~~~text
Binary:       11010100011011
Hex groups:   0011 0101 0001 1011 → 351B
Octal groups: 011 010 100 011 011 → 32433
~~~

$$11010100011011_2=13595_{10}=351B_{16}=32433_8$$

Hexadecimal makes long binary strings easier to read. Octal was useful for computers with six-bit words.

**Truncation:** Stopping fractional conversion at a finite number of digits can lose precision if the fraction does not terminate. This is a short clarification of the objective in Part 2.

## 2.4. Signed Integer Representation (pp. 72–85)

### Unsigned vs. signed

An unsigned integer uses all bits for the numerical value. Signed representations use the high-order bit to distinguish non-negative and negative values (0 and 1 respectively, except the negative-zero encoding in some formats).

For a fixed width of n bits:

| Representation | How to represent a negative number | Range | Zero encodings |
|---|---|---|---:|
| Unsigned | Not supported | $0$ to $2^n-1$ | 1 |
| Signed magnitude | Set sign bit to 1; keep absolute magnitude | $-(2^{n-1}-1)$ to $2^{n-1}-1$ | 2 |
| One's complement | Invert every bit of the positive number | $-(2^{n-1}-1)$ to $2^{n-1}-1$ | 2 |
| Two's complement | Invert every bit and add 1 | $-2^{n-1}$ to $2^{n-1}-1$ | 1 |

The range formulas are supplementary consequences of the lecture's fixed-width representations.

### Example: 8-bit representations

| Value | Signed magnitude | One's complement | Two's complement |
|---|---|---|---|
| +3 | 00000011 | 00000011 | 00000011 |
| -3 | 10000011 | 11111100 | 11111101 |
| +0 | 00000000 | 00000000 | 00000000 |
| -0 | 10000000 | 11111111 | Same as zero |

For 8 bits, unsigned range is 0 to 255; signed magnitude and one's complement range is -127 to 127; two's complement range is -128 to 127.

### Binary addition

| A | B | Result |
|---:|---:|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 10 (sum 0, carry 1) |

### Signed magnitude arithmetic

Operate on magnitudes and handle the signs separately. The representation is easy for humans but requires more complex hardware and has two zeros.

Example: 75 + 46.

~~~text
Sign  Magnitude
 0    1001011
 0  + 0101110
      -------
 0    1111001   = 121
~~~

### One's complement arithmetic

Negative number = bitwise complement of the positive number. Subtraction can be replaced by addition of the complement. If addition produces a carry beyond the high-order bit, add that carry back to the low-order bit (**end-around carry**).

Example: 48 + (-19), using 8 bits:

~~~text
  00110000  (+48)
+ 11101100  (-19)
-----------
1 00011100
+        1
-----------
  00011101  (+29)
~~~

One's complement is simpler than signed magnitude but still has two zero encodings.

### Two's complement arithmetic

The radix complement of nonzero N with d digits in base r is:

$$r^d-N$$

For a negative integer with n bits, invert all bits of its positive magnitude and add 1.

Example: +3 = 00000011 → invert = 11111100 → add 1 = 11111101 (-3).

To add two numbers, simply add their bit patterns and **discard any carry out of the high-order bit**.

~~~text
  00110000  (+48)
+ 11101101  (-19)
-----------
1 00011101  discard carry → +29
~~~

To subtract B from A, add the two's complement of B: A + (-B), using a fixed width.

**Source note:** PDF page 82 labels its example one's complement, but the procedure and bit pattern shown are two's complement.

### Overflow

**Overflow** occurs when the mathematical result cannot fit within the available bits.

For signed two's complement addition:

$$\text{Overflow}=C_{in,sign}\oplus C_{out,sign}$$

- Carry into sign bit ≠ carry out of sign bit → overflow.
- Equal carries → no signed overflow.
- Equivalently, adding two operands with the same sign gives overflow if the result has the opposite sign.
- A carry out alone is not proof of signed overflow.

**Example 1: 107 + 46 (8-bit signed)**

~~~text
  01101011
+ 00101110
-----------
  10011001  interpreted as -103
~~~

True result = 153, outside -128 to 127. Overflow occurred.

**Example 2: 23 + (-9)**

~~~text
  00010111
+ 11110111
-----------
1 00001110  discard carry → 14
~~~

Carry into and out of the sign bit are both 1, so no overflow.

## 2.5. Floating-Point Representation (pp. 86–94)

Integer representations cannot directly represent fractions. **Floating-point** uses a form of scientific notation to represent real-number approximations.

**Floating-point emulation:** Software uses integer operations to simulate floating-point arithmetic. Most modern processors also have specialized floating-point hardware.

Scientific notation has three parts: **sign, significand (often called mantissa in the lecture), exponent**.

$$
N=(-1)^s M r^e
$$

Examples: $0.125=1.25\times10^{-1}$ and $5,000,000=5.0\times10^6$. The lecture also uses $0.5\times0.25=0.125$.

Floating-point fields:

~~~text
| Sign | Exponent | Significand / Fraction |
~~~

### Simplified 14-bit Model (pp. 91–92)

| Sign | Exponent | Significand |
|---:|---:|---:|
| 1 bit | 5 bits | 8 bits |

Lecture example:

$$32_{10}=1.0_2\times2^5=0.1_2\times2^6$$

~~~text
Sign | Exponent | Significand
  0  |  00110   | 10000000
~~~

This is the hypothetical lecture format; it is not IEEE 754.

### IEEE 754 Floating-Point Standard

| Format | Total bits | Sign | Exponent | Fraction | Exponent bias |
|---|---:|---:|---:|---:|---:|
| Single precision | 32 | 1 | 8 | 23 | 127 |
| Double precision | 64 | 1 | 11 | 52 | 1023 |

For normalized, finite, nonzero values, IEEE 754 uses an implied leading 1:

$$
(-1)^s(1.f)_2\times2^{E-\text{bias}}
$$

The leading 1 is not stored in the fraction field.

Example from p. 94:

$$4.5_{10}=100.1_2=1.001_2\times2^2$$

Supplementary encoding example using the lecture's single-precision format:

~~~text
Sign:      0
Exponent:  2 + 127 = 129 = 10000001
Fraction:  00100000000000000000000
Full:      0 | 10000001 | 00100000000000000000000
~~~

The normal-number formula excludes special exponent encodings such as zero, subnormal values, infinity and NaN; the source does not teach these encodings in detail. Real-number precision is finite.

## 2.6. Character Codes (pp. 95–100)

A **character encoding** maps human-readable characters to bit patterns for computer input, storage and output.

| Code | Meaning | Main features |
|---|---|---|
| BCD | Binary-Coded Decimal | Encodes each decimal digit in 4 bits; used by early IBM mainframes |
| EBCDIC | Extended Binary-Coded Decimal Interchange Code | 8-bit code introduced in 1964; upper/lowercase, punctuation, control characters; IBM mainframes |
| ASCII | American Standard Code for Information Interchange | 7-bit code (128 possible patterns); based on Telex/telecommunications codes |
| Unicode | Universal character coding system | Supports characters from many languages; used in Java and operating systems |

BCD and EBCDIC have roots in punched-card codes. ASCII replaced older six-bit codes and became widely used outside IBM mainframes.

### BCD (8421)

| Decimal digit | BCD | Decimal digit | BCD |
|---:|---|---:|---|
| 0 | 0000 | 5 | 0101 |
| 1 | 0001 | 6 | 0110 |
| 2 | 0010 | 7 | 0111 |
| 3 | 0011 | 8 | 1000 |
| 4 | 0100 | 9 | 1001 |

Each BCD digit uses weights 8, 4, 2, 1. Codes 1010–1111 are not ordinary BCD digits.

Example (supplementary): 59 in BCD is 0101 1001, while ordinary binary 59 is 00111011.

### Unicode allocation shown in lecture (historical model)

| Group | Hex range shown |
|---|---|
| Alphabets (Latin, Greek, Cyrillic, etc.) | 0000–1FFF |
| Symbols (dingbats, mathematical, etc.) | 2000–2FFF |
| CJK (Chinese, Japanese, Korean symbols/punctuation) | 3000–3FFF |
| Han (unified Chinese, Japanese, Korean) | 4000–DFFF |
| Han Expansion | E000–EFFF |
| User Defined | F000–FFFE |

The lowest-numbered Unicode characters include ASCII. **Source note:** Pages 99–100 describe an old 16-bit allocation model. Modern Unicode is not limited to 16 bits; the table above is preserved as the historical illustration, not a current allocation table.

**Scope:** Part 2's objectives also mention error-detecting and error-correcting codes, but the supplied PDF skips their dedicated teaching slides. Part 3 briefly mentions parity checking in its conclusion.

---

# Part 3. Boolean Algebra and Digital Logic

## 3.1. Introduction (pp. 103–105)

George Boole represented logical thought mathematically. John Atanasoff and Claude Shannon recognized the relationship between Boolean logic and electronic computing.

**Boolean algebra:** Mathematics of variables with two possible values: true/false, 1/0, on/off or high/low.

A **Boolean function** uses Boolean variables and operators to produce a binary output.

A **truth table** lists the output for every possible input combination. For n binary inputs there are $2^n$ combinations.

## 3.2. Boolean Operators and Precedence (pp. 106–110)

| Operator | Notation | Meaning |
|---|---|---|
| AND (Boolean product) | $xy$ or $x\cdot y$ | 1 only when both inputs are 1 |
| OR (Boolean sum) | $x+y$ | 1 when at least one input is 1 |
| NOT (complement) | $\bar x$ or $x'$ | Inverts the input |

**Precedence:** Parentheses first, then NOT → AND → OR.

| x | y | AND | OR |
|---:|---:|---:|---:|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 1 |

| x | NOT x |
|---:|---:|
| 0 | 1 |
| 1 | 0 |

### Lecture truth-table example

$$F(x,y,z)=x\bar z+y$$

| x | y | z | NOT z | x AND NOT z | F |
|---:|---:|---:|---:|---:|---:|
| 0 | 0 | 0 | 1 | 0 | 0 |
| 0 | 0 | 1 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 | 0 | 1 |
| 0 | 1 | 1 | 0 | 0 | 1 |
| 1 | 0 | 0 | 1 | 1 | 1 |
| 1 | 0 | 1 | 0 | 0 | 0 |
| 1 | 1 | 0 | 1 | 1 | 1 |
| 1 | 1 | 1 | 0 | 0 | 1 |

Intermediate columns help evaluate the expression in precedence order.

## 3.3. Boolean Laws (pp. 111–116)

| Law | AND form | OR form |
|---|---|---|
| Identity | $x1=x$ | $x+0=x$ |
| Null (Domination) | $x0=0$ | $x+1=1$ |
| Idempotent | $xx=x$ | $x+x=x$ |
| Inverse (Complement) | $x\bar x=0$ | $x+\bar x=1$ |
| Commutative | $xy=yx$ | $x+y=y+x$ |
| Associative | $(xy)z=x(yz)$ | $(x+y)+z=x+(y+z)$ |
| Distributive | $x(y+z)=xy+xz$ | $x+yz=(x+y)(x+z)$ |
| Absorption | $x(x+y)=x$ | $x+xy=x$ |
| De Morgan | $\overline{xy}=\bar x+\bar y$ | $\overline{x+y}=\bar x\bar y$ |
| Double Complement | $\overline{\bar x}=x$ | Same |

**Simplification example (p. 114):**

$$
F=(X+Y)(X+\bar Y)\overline{(X\bar Z)}
$$

$$
=X(\bar X+Z)=X\bar X+XZ=XZ
$$

Simplifying expressions reduces the number and complexity of gates needed.

### De Morgan's Law

To complement an expression, exchange AND and OR and complement each operand, respecting grouping.

$$
\overline{xyz}=\bar x+\bar y+\bar z
$$

$$
\overline{x+y+z}=\bar x\bar y\bar z
$$

Example using the expression inside the worked box on p. 116:

$$
F=XY+\bar XZ+Y\bar Z
$$

$$
\bar F=(\bar X+\bar Y)(X+\bar Z)(\bar Y+Z)
$$

**Source note:** The expression above the worked box on p. 116 differs from the expression in the box. This example follows the worked box consistently.

Building a complemented function and then inverting the result can sometimes be cheaper than direct implementation.

## 3.4. Canonical Forms (pp. 117–120)

**Logically equivalent expressions** have the same truth table.

| Form | Meaning | Example from lecture |
|---|---|---|
| SOP (Sum of Products) | OR of AND terms | $xy+xz+yz$ |
| POS (Product of Sums) | AND of OR terms | $(x+y)(x+z)(y+z)$ |

In a strictly canonical form, every term includes every variable. The examples above show the general SOP/POS structure.

### Canonical SOP from truth table

For each row with F = 1, create an AND term. Write a variable normally for input 1 and complemented for input 0. OR the terms together.

For the lecture's $F=x\bar z+y$, true rows are 010, 011, 100, 110, 111:

$$
F=\bar xy\bar z+\bar xyz+x\bar y\bar z+xy\bar z+xyz
$$

This is the canonical SOP, not necessarily the simplest form.

Supplementary corresponding POS rule: use rows where F = 0; write an OR term with normal variables for 0 and complemented variables for 1, then AND the terms together.

## 3.5. Logic Gates (pp. 121–127)

A **logic gate** is a small electronic circuit implementing a Boolean operation. Gates are built from transistors; integrated circuits contain collections of gates. Gates may have multiple inputs, and some circuits provide both normal and complemented outputs.

| x | y | AND | OR | XOR | NAND | NOR |
|---:|---:|---:|---:|---:|---:|---:|
| 0 | 0 | 0 | 0 | 0 | 1 | 1 |
| 0 | 1 | 0 | 1 | 1 | 1 | 0 |
| 1 | 0 | 0 | 1 | 1 | 1 | 0 |
| 1 | 1 | 1 | 1 | 0 | 0 | 0 |

| Gate | Formula | Meaning |
|---|---|---|
| AND | $xy$ | Both inputs true |
| OR | $x+y$ | At least one true |
| NOT | $\bar x$ | Invert |
| XOR | $x\oplus y=\bar xy+x\bar y$ | Inputs differ |
| NAND | $\overline{xy}$ | NOT AND |
| NOR | $\overline{x+y}$ | NOT OR |

**Universal gates:** NAND and NOR. Any Boolean function can be built using only NAND gates or only NOR gates. XOR is useful for parity checking and adders.

Lecture circuit (p. 127):

$$F(X,Y,Z)=X+\bar Y Z$$

~~~mermaid
flowchart LR
    Y[Y] --> N[NOT]
    N --> A[AND]
    Z[Z] --> A
    A --> O[OR]
    X[X] --> O
    O --> F[F]
~~~

## 3.6. Combinational Circuits (pp. 128–139)

A **combinational circuit** produces an output based only on the current inputs (after a small propagation delay). It does not need to store its previous state.

### Half Adder

A **half adder** adds two input bits X and Y.

$$S=X\oplus Y,\qquad C=XY$$

| X | Y | Sum S | Carry C |
|---:|---:|---:|---:|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 |

~~~mermaid
flowchart LR
    X[X] --> A[XOR]
    Y[Y] --> A
    X --> B[AND]
    Y --> B
    A --> S[Sum]
    B --> C[Carry]
~~~

### Full Adder

A **full adder** adds X, Y and a carry-in bit.

$$S=X\oplus Y\oplus C_{in}$$

$$C_{out}=XY+C_{in}(X\oplus Y)$$

| X | Y | Carry in | Sum | Carry out |
|---:|---:|---:|---:|---:|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 | 0 |
| 0 | 1 | 0 | 1 | 0 |
| 0 | 1 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 1 | 0 | 1 |
| 1 | 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 1 | 1 |

A full adder can be made using two half adders and one OR gate.

~~~mermaid
flowchart LR
    X[X] --> H1[Half Adder 1]
    Y[Y] --> H1
    H1 -->|Partial sum| H2[Half Adder 2]
    CI[Carry in] --> H2
    H1 -->|Carry 1| O[OR]
    H2 -->|Carry 2| O
    H2 --> S[Sum]
    O --> CO[Carry out]
~~~

### Ripple-Carry Adder

Connect full adders in series; the carry from one stage becomes the carry-in of the next stage.

~~~text
Carry in → FA0 → FA1 → FA2 → FA3 → Carry out
            S0    S1    S2    S3
~~~

Carries ripple through the stages, creating a delay. More efficient adders are used in many systems.

### Decoder

A **decoder** enables an output line according to a binary input. With n input bits, a full decoder can select $2^n$ output lines or memory locations.

2-to-4 decoder (active-high outputs):

| x | y | D0 | D1 | D2 | D3 |
|---:|---:|---:|---:|---:|---:|
| 0 | 0 | 1 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 | 0 | 0 |
| 1 | 0 | 0 | 0 | 1 | 0 |
| 1 | 1 | 0 | 0 | 0 | 1 |

$$D_0=\bar x\bar y,\quad D_1=\bar xy,\quad D_2=x\bar y,\quad D_3=xy$$

The lecture diagram on p. 136 lists outputs in reverse order (xy first). When x=0, y=1, the enabled line is $\bar xy$.

### Multiplexer (MUX)

A **multiplexer** selects one of several input signals and sends it to a single output.

For n inputs, the number of selection bits required is $\lceil\log_2 n\rceil$ (exactly $\log_2 n$ when n is a power of 2).

4-to-1 MUX has four data inputs and two select lines:

| S1 | S0 | Selected input |
|---:|---:|---|
| 0 | 0 | I0 |
| 0 | 1 | I1 |
| 1 | 0 | I2 |
| 1 | 1 | I3 |

$$
Y=\bar S_1\bar S_0 I_0+\bar S_1S_0I_1+S_1\bar S_0I_2+S_1S_0I_3
$$

Example (p. 138): S0=1 and S1=0 → I1 is transferred to the output.

### Shifter

A **shifter** moves bits left or right. The lecture's circuit shifts a 4-bit nibble by one position, filling the empty position with zero.

| Select S (p. 139 circuit) | Operation | Input 1011 → Output |
|---:|---|---|
| 0 | Left shift | 0110 |
| 1 | Right shift | 0101 |

S=0 enables the inverted-select gates and connects I2 to O3, I1 to O2, I0 to O1 and zero to O0.

## 3.7. Sequential Circuits (pp. 140–154)

A **sequential circuit** produces outputs based on current inputs and its previous state. It can remember information.

| Combinational | Sequential |
|---|---|
| Output depends on current inputs | Output depends on inputs and stored state |
| No memory required | Uses memory / feedback |
| Examples: adders, decoders, MUX, shifters | Examples: flip-flops, registers, counters |

### Clock and Triggering

A **clock** produces periodic electrical pulses to control state changes in synchronous sequential circuits.

~~~text
       rising edge       falling edge
             ↑                 ↓
LOW _________|‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾|________ LOW
                  HIGH
~~~

| Trigger | Meaning |
|---|---|
| Rising-edge triggered | State updates at LOW → HIGH |
| Falling-edge triggered | State updates at HIGH → LOW |
| Level-triggered | Circuit responds while the clock is at the active HIGH or LOW level |

**Feedback:** An output is connected back to an input, allowing the circuit to keep its state.

### SR Flip-Flop

**SR = Set/Reset.** The basic circuit shown uses cross-coupled NOR gates. It stores one bit.

Q(t) is the current output; Q(t+1) is the output after the next clock event in the clocked model.

| S | R | Q(t+1) | Operation |
|---:|---:|---|---|
| 0 | 0 | Q(t) | Hold (no change) |
| 0 | 1 | 0 | Reset |
| 1 | 0 | 1 | Set |
| 1 | 1 | Undefined | Invalid / unstable |

Expanded truth table:

| S | R | Q(t) | Q(t+1) |
|---:|---:|---:|---|
| 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 |
| 0 | 1 | 0 | 0 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 0 | 1 |
| 1 | 0 | 1 | 1 |
| 1 | 1 | 0 | Undefined |
| 1 | 1 | 1 | Undefined |

### JK Flip-Flop

The JK flip-flop modifies the SR circuit so that both inputs equal to 1 produce a defined toggle operation. The lecture attributes its name to Jack Kilby.

| J | K | Q(t+1) | Operation |
|---:|---:|---|---|
| 0 | 0 | Q(t) | Hold |
| 0 | 1 | 0 | Reset |
| 1 | 0 | 1 | Set |
| 1 | 1 | NOT Q(t) | Toggle |

### D Flip-Flop

The **D (data) flip-flop** stores the value of D at the relevant clock event. It can be made from an SR circuit using S=D and R=NOT D.

$$Q(t+1)=D$$

| D | Q(t+1) |
|---:|---:|
| 0 | 0 |
| 1 | 1 |

A constant D produces the same output on successive clock events. D flip-flops are fundamental building blocks of memory and registers.

### Registers and Memory

A **register** stores a group of bits using flip-flops.

The 4-bit register on p. 152 contains four D flip-flops sharing a clock.

~~~text
D3 → [D FF] → Q3
D2 → [D FF] → Q2
D1 → [D FF] → Q1
D0 → [D FF] → Q0
       ↑
  Shared clock
~~~

The memory circuit on p. 153 illustrates four words (Word 0–3) of three bits each, with input lines, output lines, word-select signals, clock and write enable. Address selection chooses a word; write enable permits storing new data.

### Binary Counter

A **binary counter** is a sequential circuit that changes its stored binary value with clock pulses. The lecture's diagram on p. 154 uses four JK flip-flops, a shared clock and count enable.

A standard four-bit enabled up-counter has the sequence:

~~~text
0000 → 0001 → 0010 → 0011 → 0100 → ... → 1111 → 0000
~~~

The lowest-order bit toggles each enabled pulse. Higher bits toggle when the lower bits create a carry (all lower bits are 1 before the next pulse for an up-counter).

**Source note:** The text on p. 154 describes a lower-bit transition from 0 to 1. The standard up-count sequence and the shown synchronous carry logic instead use the lower-bit carry condition above. This clarification is separated from the slide wording.

---

# Final Review

## Essential Formulas

| Topic | Formula |
|---|---|
| Clock period | $T=1/f$ |
| Positional number value | $\sum_i d_i r^i$ |
| Unsigned n-bit range | $0$ to $2^n-1$ |
| Signed magnitude / one's complement range | $-(2^{n-1}-1)$ to $2^{n-1}-1$ |
| Two's complement range | $-2^{n-1}$ to $2^{n-1}-1$ |
| Radix complement | $r^d-N$ (nonzero N) |
| Signed overflow | Carry in XOR carry out of sign bit |
| Normal IEEE 754 value | $(-1)^s(1.f)_2 2^{E-\text{bias}}$ |
| Truth-table rows | $2^n$ |
| Half adder sum / carry | $S=X\oplus Y,\ C=XY$ |
| Full adder sum | $X\oplus Y\oplus C_{in}$ |
| Full adder carry | $XY+C_{in}(X\oplus Y)$ |
| Decoder outputs | $2^n$ |
| MUX selection bits | $\lceil\log_2 n\rceil$ |
| D flip-flop | $Q(t+1)=D$ |

## Essential Technical Values

| Item | Value |
|---|---|
| Nibble | 4 bits |
| Byte | 8 bits |
| Common word sizes | 16, 32, 64 bits |
| Hex digit | 4 binary bits |
| Octal digit | 3 binary bits |
| 8-bit two's complement range | -128 to 127 |
| IEEE single precision | 1 + 8 + 23 = 32 bits; bias 127 |
| IEEE double precision | 1 + 11 + 52 = 64 bits; bias 1023 |
| BCD | 4 bits per decimal digit |
| ASCII | 7 bits |
| EBCDIC | 8 bits |
| Computer hierarchy | 7 levels (0–6) |
| Universal gates | NAND, NOR |
| 2-to-4 decoder | 2 input bits, 4 output lines |
| 4-to-1 multiplexer | 4 inputs, 2 select bits, 1 output |
| Flip-flop | Stores 1 bit |

## Quick Exam Checklist

- Explain organization vs architecture, hardware/software equivalence, basic components and the seven-level hierarchy.
- Convert capacity and clock units; explain historical generations and major standards organizations.
- Explain the von Neumann model, bottleneck and fetch–decode–execute cycle.
- Convert integers and fractions between decimal, binary, octal and hexadecimal.
- Encode signed integers in all three representations; add numbers and detect overflow.
- Identify floating-point fields, exponent bias and the implied leading 1.
- Distinguish BCD, EBCDIC, ASCII and Unicode.
- Construct truth tables, apply Boolean identities and De Morgan's laws, and form canonical SOP.
- Identify all logic gates; explain half/full adders, ripple carry, decoders, MUX and shifters.
- Distinguish combinational and sequential circuits; use SR, JK and D characteristic tables; explain registers and counters.

---

**Source and scope:** The notes follow all three substantive parts of the 157-page lecture. Repeated diagrams, cover/transition pages and decorative content are condensed. Formula tables, a few short calculations and modern terminology clarifications are included where useful and identified as supplementary where necessary. Source inconsistencies are flagged rather than silently reproduced. The dedicated error-correcting code lesson is not present in the supplied PDF.
