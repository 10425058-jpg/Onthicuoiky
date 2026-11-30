# Lecture 2: Algorithms, Pseudocode and Flowcharts

> Introduction to Computer Science · VGU · Final Exam Study Notes  
> Source: **Week02 (1).pdf** (52 PDF pages).  
> Basic English · Clear definitions · Pseudocode · Flowcharts · Short examples.

## Contents

| Section | Topic | PDF pages |
|---|---|---:|
| 1 | Computer Science and Algorithms | 1–9 |
| 2 | Pseudocode, Variables and Primitive Operations | 10–17 |
| 3 | Flowcharts and Basic Symbols | 18–28 |
| 4 | Four Control Structures | 29–48 |
| 5 | Combining Structures and Summary | 49–51 |
| 6 | Homework: Greatest Common Divisor | 52 |

---

## 1. Computer Science and Algorithms

### 1.1. Central Questions of Computer Science

Computer science studies algorithms and answers seven central questions:

| Area | Question |
|---|---|
| Limitations | Which problems can algorithms solve? |
| Discovery | How can we discover algorithms more easily? |
| Representation and communication | How can we express and communicate algorithms better? |
| Analysis | How can we analyze and compare algorithms? |
| Information processing | How can algorithms manipulate information? |
| Intelligence | How can algorithms produce intelligent behavior? |
| Society | How does the use of algorithms affect society? |

The diagram on page 3 places **algorithms** at the center of computer science: their discovery, representation, communication, execution, analysis, application and limitations.

### 1.2. What Is Computer Science?

**Computer Science (CS)** is the study of algorithms, including:

| Area | Description |
|---|---|
| Formal properties | Correctness, limitations, efficiency and cost |
| Hardware realizations | Computer design and physical implementation |
| Linguistic realizations | Programming languages used to express algorithms |
| Applications | Network design, ocean modeling, bioinformatics, etc. |

### 1.3. Important Terminology

| Term | Definition |
|---|---|
| Algorithm | A set of steps defining how to perform a task |
| Program | A representation of an algorithm |
| Programming | The process of developing a program |
| Software | Programs and algorithms |
| Hardware | Physical computer equipment |

### 1.4. What Is an Algorithm?

An **algorithm** is a well-defined procedure that allows an agent to solve a problem. An agent can be a human, computer or robot.

Everyday examples: cooking a dish, making a sandwich, washing hair and making a pie.

An algorithm must have three properties:

1. **Well-ordered and unambiguous:** Steps have a clear order and meaning.
2. **Effectively computable:** Every operation can be carried out by the agent.
3. **Termination:** It finishes after a finite number of operations.

**Lecture example — Washing hair (page 6):**

~~~text
Wet hair
Lather
Rinse
Repeat
~~~

The instructions may be understandable to a human, but they are not precise enough for a robot. "Lather" needs a clear meaning, and "Repeat" does not specify when to stop.

**Improved example (supplementary):** Repeat the lather and rinse operations exactly twice, with each operation defined clearly.

### 1.5. Prime Number Problem

The lecture asks us to find and print the 100th prime number.

A **prime number** is an integer greater than 1 that has exactly two positive divisors: 1 and itself.

The slide gives the problem, not a worked algorithm. A short supplementary solution is:

~~~text
count ← 0
n ← 1

WHILE count < 100
    n ← n + 1
    IF n is prime
        count ← count + 1

PRINT n
~~~

Here, "n is prime" means that no integer from 2 to n−1 divides n exactly.

**Result:** The 100th prime number is 541.

### 1.6. Three Types of Operations

| Operation | Meaning | Lecture example |
|---|---|---|
| Basic (primitive) | Perform a simple action | Wet hair, rinse |
| Conditional | Perform an action when a condition is true | If batter is too dry, add water |
| Repetition (looping) | Repeat operations a fixed number of times or until a condition is met | Repeat steps 1 and 2 three times; repeat until batter is soft |

---

## 2. Pseudocode, Variables and Primitive Operations

### 2.1. Expressing Algorithms

| Method | Advantage | Limitation |
|---|---|---|
| Natural language | Easy for everyday communication | Ambiguous, context-dependent and may lack structure |
| Programming language | Precise instructions that can be implemented | Syntax and grammar may distract from problem-solving |
| Pseudocode | Readable, structured and language-independent | Must be translated into actual code for execution |

### 2.2. Pseudocode

**Pseudocode** uses simple English and programming-like structures to express an algorithm.

- Easy to read; no strict programming-language grammar or punctuation rules.
- Allows abstract thinking about the solution.
- Uses instructions with a clear structure.

| Operation | Example pseudocode |
|---|---|
| Input | READ x |
| Output | PRINT x |
| Assignment | x ← 3 |
| Arithmetic | y ← x * 10 |
| Conditional | IF condition THEN action |
| Repetition | WHILE condition DO action |

The notation ← means assignment: evaluate the expression on the right and store the result in the variable on the left.

### 2.3. Variables

An algorithm consists of **operations involving variables** (page 13).

A **variable** is a named memory location that can store a value. Think of it as a box from which a value can be stored or retrieved.

**Lecture example (page 14):**

| Operation | i | M |
|---|---:|---:|
| i ← 3 | 3 | — |
| M ← i * 3 + 12 | 3 | 21 |
| i ← i + 10 | 13 | 21 |

Assignment changes only the target variable. Updating i does not automatically recalculate M.

### 2.4. Primitive Operations

| Type | Meaning | Example |
|---|---|---|
| Input | Get a value from the user | READ x |
| Assignment and computation | Store a value or calculate a result | x ← 3; y ← x / 10; z ← x + 25 |
| Output | Display a value to the user | PRINT y, z |

Using ordinary real-number arithmetic in this example, y = 0.3 and z = 28.

### 2.5. Example: Sum and Average of Three Numbers

The problem is given on page 16; the following pseudocode is a supplementary solution.

~~~text
READ a, b, c
sum ← a + b + c
average ← sum / 3
PRINT sum, average
~~~

$$
\text{Sum}=a+b+c,\qquad \text{Average}=\frac{a+b+c}{3}
$$

Example: a = 3, b = 6, c = 9 → sum = 18, average = 6.

### 2.6. Example: Circumference of a Circle

The problem is given on page 17; the following pseudocode is a supplementary solution.

~~~text
READ radius
circumference ← 2 * π * radius
PRINT circumference
~~~

$$C=2\pi r$$

Example: radius = 5 → circumference = 10π ≈ 31.42.

---

## 3. Flowcharts and Basic Symbols

### 3.1. What Is a Flowchart?

A **flowchart** is a diagram that shows the flow of a program or algorithm. Arrows indicate the order in which operations are performed.

### 3.2. Flowchart Symbols

| Symbol shape | Name | Purpose | Pseudocode equivalent |
|---|---|---|---|
| Rounded rectangle | Terminal | Start or end of the algorithm | BEGIN / END (optional) |
| Parallelogram | Input/Output | Read data or display results | READ x; PRINT x |
| Rectangle | Process | Calculation or variable assignment | x ← y + 6 |
| Diamond | Decision | Test a condition or select a branch | IF / IF-ELSE / WHILE |
| Rectangle with double vertical sides | Predefined process | Call an existing function or procedure | average(x, y) |
| Arrow | Flow line | Show execution direction | Not applicable |
| Small circle | Connector | Connect different parts of a flowchart | Not applicable |

The complete symbol comparison is shown on page 51.

~~~mermaid
flowchart TD
    A([START]) --> B[/Read x and y/]
    B --> C[x = y + 6]
    C --> D{Condition?}
    D -->|Yes| E[[Predefined process]]
    D -->|No| F((A))
    E --> G([END])
    F --> G
~~~

### 3.3. Lecture Example: Gross Pay

The flowchart on pages 18–28 calculates the gross pay of an employee.

$$\text{Gross Pay}=\text{Hours}\times\text{Pay Rate}$$

~~~mermaid
flowchart TD
    A([START]) --> B[/Display: How many hours did you work?/]
    B --> C[/Read Hours/]
    C --> D[/Display: How much do you get paid per hour?/]
    D --> E[/Read Pay Rate/]
    E --> F[Gross Pay = Hours × Pay Rate]
    F --> G[/Display Gross Pay/]
    G --> H([END])
~~~

**Pseudocode:**

~~~text
PRINT "How many hours did you work?"
READ hours
PRINT "How much do you get paid per hour?"
READ pay_rate
gross_pay ← hours * pay_rate
PRINT gross_pay
~~~

**Trace table (pages 23–28):**

| Operation | Hours | Pay Rate | Gross Pay |
|---|---:|---:|---:|
| Before input | — | — | — |
| Read hours | 40 | — | — |
| Read pay rate | 40 | 20 | — |
| Calculate gross pay | 40 | 20 | 800 |
| Display gross pay | 40 | 20 | 800 |

Output: "Your gross pay is 800."

---

## 4. Four Control Structures

The lecture identifies four basic flowchart structures: **Sequence, Decision, Repetition and Case**.

### 4.1. Sequence Structure (page 30)

A **sequence** performs actions one after another in order. Each action is performed before the next one.

~~~mermaid
flowchart TD
    A([START]) --> B[/Read x/]
    B --> C[y = x × 2]
    C --> D[/Print y/]
    D --> E([END])
~~~

The gross-pay example is a sequence structure.

### 4.2. Decision Structure (pages 31–35)

A **decision** chooses an action based on a condition. The diamond symbol represents a Yes/No question.

#### Two-way decision: IF-ELSE

Lecture example: if x < y, calculate a = x × 2; otherwise, calculate a = x + y.

~~~mermaid
flowchart TD
    A{x < y?} -->|Yes| B[a = x × 2]
    A -->|No| C[a = x + y]
    B --> D([Continue])
    C --> D
~~~

**Pseudocode:**

~~~text
IF x < y
    a ← x * 2
ELSE
    a ← x + y
END IF
~~~

**C++ code from the lecture:**

~~~cpp
if (x < y)
    a = x * 2;
else
    a = x + y;
~~~

Example: x = 3, y = 5 → a = 6. If x = 5, y = 3 → a = 8.

#### One-way decision: IF

An action is performed only when the condition is true. Otherwise, the action is skipped.

~~~mermaid
flowchart TD
    A{x < y?} -->|Yes| B[a = x × 2]
    A -->|No| C([Continue])
    B --> C
~~~

~~~cpp
if (x < y)
    a = x * 2;
~~~

### 4.3. Repetition Structure (pages 36–45)

A **repetition structure**, also called a **loop**, repeats a block of operations while a condition is true.

After performing the operations, the condition is checked again. Repetition stops when the condition becomes false.

**Lecture example (page 40):**

~~~cpp
while (x < y)
    x++;
~~~

x++ increases x by 1. For integer x = 2 and y = 5, the loop stops when x reaches 5.

#### Infinite Loop

An **infinite loop** continues indefinitely because its stopping condition never occurs.

Incorrect example from page 41: displaying x while x < y without changing x.

~~~text
WHILE x < y
    PRINT x
~~~

If x < y is initially true, and neither x nor y changes, the loop never ends.

Corrected example from page 42:

~~~text
WHILE x < y
    PRINT x
    x ← x + 1
~~~

For integer x and y, the update makes progress toward termination.

#### Pre-test Repetition: WHILE

The condition is tested **before** the actions. If the condition is false initially, the body executes zero times.

~~~mermaid
flowchart TD
    A([Start loop]) --> B{x < y?}
    B -->|Yes| C[/Display x/]
    C --> D[x = x + 1]
    D --> B
    B -->|No| E([Exit loop])
~~~

~~~cpp
while (x < y) {
    cout << x << endl;
    x++;
}
~~~

#### Post-test Repetition: DO-WHILE

The condition is tested **after** the actions. The body always executes at least once.

~~~mermaid
flowchart TD
    A([Start loop]) --> B[/Display x/]
    B --> C[x = x + 1]
    C --> D{x < y?}
    D -->|Yes| B
    D -->|No| E([Exit loop])
~~~

**C++ code from page 45:**

~~~cpp
do {
    cout << x << endl;
    x++;
} while (x < y);
~~~

#### WHILE vs. DO-WHILE

| Feature | WHILE | DO-WHILE |
|---|---|---|
| Test type | Pre-test | Post-test |
| Condition checked | Before the body | After the body |
| Minimum executions | 0 | 1 |
| If initial condition is false | Body is skipped | Body runs once |
| C++ syntax | while (condition) { ... } | do { ... } while (condition); |

Example: x = 5, y = 3. WHILE displays nothing; DO-WHILE displays 5 once and then stops.

### 4.4. Case Structure (pages 46–48)

A **case structure** chooses one of several actions based on the value of a variable.

Lecture example: calculate an employee's bonus using years_employed.

| years_employed | bonus |
|---:|---:|
| 1 | 100 |
| 2 | 200 |
| 3 | 400 |
| Any other value | 800 |

~~~mermaid
flowchart TD
    A{years_employed} -->|1| B[bonus = 100]
    A -->|2| C[bonus = 200]
    A -->|3| D[bonus = 400]
    A -->|Other| E[bonus = 800]
    B --> F([Continue])
    C --> F
    D --> F
    E --> F
~~~

**Supplementary equivalent C++ syntax:**

~~~cpp
switch (years_employed) {
    case 1: bonus = 100; break;
    case 2: bonus = 200; break;
    case 3: bonus = 400; break;
    default: bonus = 800;
}
~~~

The break statement prevents execution from falling through to the next case. The default branch handles all other values.

---

## 5. Combining Structures and Summary

### 5.1. Decision and Sequence (page 49)

Complex algorithms combine basic structures. The lecture shows a condition controlling a sequence of two operations: display x, then add 1 to x. A return arrow creates a repetition structure.

~~~mermaid
flowchart TD
    A{x < y?} -->|Yes| B[/Display x/]
    B --> C[x = x + 1]
    C --> A
    A -->|No| D([Continue])
~~~

### 5.2. Combining Two Decisions (page 50)

The lecture checks whether x is strictly between min and max.

~~~mermaid
flowchart TD
    A{x > min?} -->|No| B[/x is outside the limits/]
    A -->|Yes| C{x < max?}
    C -->|No| D[/x is outside the limits/]
    C -->|Yes| E[/x is within limits/]
    B --> F([Continue])
    D --> F
    E --> F
~~~

**Pseudocode:**

~~~text
IF x > min
    IF x < max
        PRINT "x is within limits"
    ELSE
        PRINT "x is outside the limits"
ELSE
    PRINT "x is outside the limits"
~~~

The combined condition is:

$$\min < x < \max$$

The endpoints are excluded. For min = 2 and max = 8, x = 5 is within limits, while x = 2 or x = 8 is outside the limits.

### 5.3. Four Structures at a Glance

| Structure | Purpose | Common expression |
|---|---|---|
| Sequence | Execute ordered operations | Assignments and instructions |
| Decision | Choose between one or two paths | IF, IF-ELSE |
| Repetition | Repeat operations | WHILE, DO-WHILE |
| Case | Select one of several alternatives | CASE / SWITCH |

---

## 6. Homework: Greatest Common Divisor (GCD)

**Problem from page 52:** Given two positive integers, compute their greatest common divisor.

The lecture provides the question only. The solution below is an added study example.

The **GCD** is the largest positive integer that divides both numbers exactly.

**Euclidean Algorithm:** Repeatedly replace (a, b) with (b, a mod b), until b = 0. The final a is the GCD.

$$\gcd(a,b)=\gcd(b,a\bmod b),\qquad \gcd(a,0)=a$$

~~~text
READ a, b

WHILE b ≠ 0
    remainder ← a MOD b
    a ← b
    b ← remainder

PRINT a
~~~

~~~mermaid
flowchart TD
    A([START]) --> B[/Read positive integers a and b/]
    B --> C{b != 0?}
    C -->|Yes| D[remainder = a MOD b]
    D --> E[a = b]
    E --> F[b = remainder]
    F --> C
    C -->|No| G[/Print a/]
    G --> H([END])
~~~

**Example:** GCD(48, 18).

| a | b | a mod b |
|---:|---:|---:|
| 48 | 18 | 12 |
| 18 | 12 | 6 |
| 12 | 6 | 0 |
| 6 | 0 | — |

**Result:** GCD = 6. The loop terminates because each nonzero remainder is smaller than the previous positive divisor.

---

## Final Review

| Question | Answer |
|---|---|
| What are the three requirements of an algorithm? | Clear ordered steps, computable operations, termination |
| What is the difference between an algorithm and a program? | Procedure vs. representation of the procedure |
| Why use pseudocode? | Focus on solving the problem without strict language syntax |
| What are the three primitive operations? | Input, computation/assignment, output |
| What are the four flowchart structures? | Sequence, decision, repetition, case |
| Which shape represents a decision? | Diamond |
| Which shape represents input or output? | Parallelogram |
| Which shape represents a process? | Rectangle |
| Which shape represents start/end? | Rounded rectangle |
| What causes an infinite loop? | The stopping condition never occurs |
| Which loop can run zero times? | Pre-test WHILE |
| Which loop runs at least once? | Post-test DO-WHILE |
| How does a case structure choose an action? | According to the value of a variable |

**Exam focus:** Write clear pseudocode, identify flowchart symbols, trace variable values, distinguish control structures, convert between flowcharts and code, and make sure loops terminate.

**Source and scope:** All substantive topics from the 52-page lecture are covered. Repeated demonstrations are condensed into tables and diagrams. The title was selected to match the main content. Worked solutions for the prime-number, sum/average, circumference and GCD problems, plus the switch example and brief explanatory examples, are supplementary study aids because the original slides do not provide those solutions.
