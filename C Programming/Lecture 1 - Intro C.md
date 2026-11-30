# Lecture 1: Intro C

> Final exam revision notes — C Programming  
> Based on Boni García, *Systems Architecture: 1. Introduction to C*, UC3M, 2025/2026 (slides 1–46).

## 1. Introduction to C

### 1.1 History and main features (slides 4–7)

C was developed by Dennis Ritchie at Bell Laboratories (1969–1972), originally for Unix, developed with Ken Thompson. ANSI standardized C in 1989; ISO adopted it in 1990. C is widely used and influenced many modern languages.

| Feature | Meaning |
|---|---|
| General-purpose | Used for many kinds of programs |
| High-level | Provides abstractions, but also allows direct memory access; sometimes called medium-level |
| Compiled | Source code is translated before execution |
| Imperative | Programs specify commands to execute |
| Procedural | Programs use functions to perform tasks |
| Statically typed | Types are known and checked at compile time |
| Weakly typed (lecture classification) | Allows many implicit conversions between types |

### 1.2 General-purpose vs. domain-specific (slide 8)

| GPL (General-Purpose Language) | DSL (Domain-Specific Language) |
|---|---|
| Used for many types of applications | Designed for a specific domain |
| Turing complete | May or may not be Turing complete |
| C, Java, Python | MATLAB (numeric computing), SQL (database queries), VHDL (hardware description) |

**Turing complete:** theoretically able to perform any computable task, given enough time and memory.

### 1.3 Application vs. system programming (slide 9)

| Application programming | System programming |
|---|---|
| Software used by end users | Software that provides a platform for other software |
| Desktop apps, CLI tools, mobile apps | Operating systems, device drivers, server-side components |
| Usually accesses low-level resources through system services/calls | Often works with hardware and low-level resources |
| C, Java, Python, JavaScript | C, C++, Go, Rust |

C supports both.

### 1.4 Programming language levels (slide 10)

| Level | Main features |
|---|---|
| High-level (C, Java) | Human-friendly abstractions; easier to write, debug and maintain; more portable |
| Low-level (assembly) | CPU-specific mnemonics; close control of resources; harder to maintain and less portable |
| Machine code | Binary instructions executed by the CPU, such as loading data or arithmetic |

### 1.5 Compiled vs. interpreted (slides 11–14)

- **Compile time:** when a program is translated before execution.
- **Runtime:** when a program is running.

| Strategy | Process | Examples |
|---|---|---|
| AOT (Ahead-of-Time) compilation | Source → machine code before running | C, C++, Rust, Go; lecture also lists Erlang and Haskell |
| Pure interpretation | Source is processed during execution, without a separate prior build | Less common in pure form because of performance |
| JIT (Just-in-Time) | Compilation and optimization during runtime | Some Python, JavaScript and Ruby implementations |
| Mixed strategy | Source → bytecode → virtual machine execution / JIT | Java (JVM) |

The execution strategy depends on the language implementation; not every implementation of these languages uses JIT or native AOT.

### 1.6 Programming paradigms (slide 15)

A **paradigm** is a way to organize and express a program.

| Main paradigm | Subtype | Meaning |
|---|---|---|
| Imperative | Procedural | Commands organized into functions/procedures |
| Imperative | Object-oriented | Objects combine state and behavior |
| Declarative | Functional | Computation through applying and combining functions |
| Declarative | Logic | Computation through rules and facts |

Imperative describes **how** to do a task; declarative describes **what** result is wanted. C is mainly imperative and procedural.

### 1.7 Type system (slide 16)

A **type** is a set of possible values. A **type system** defines rules for using and checking those values.

| Classification | Meaning | Lecture examples |
|---|---|---|
| Static | Type checking before runtime | C, C++, Java, Rust, C# |
| Dynamic | Type checking during runtime | Python, Ruby, JavaScript, PHP |
| Strong | More restrictive implicit conversions | Rust, Java, Python |
| Weak | More permissive implicit conversions | C, C++, JavaScript, PHP |

Strong/weak typing is an informal classification, not a single universal rule. C is static and is described as weakly typed in the lecture.

## 2. Hello World in C (slides 18–20)

```c
#include <stdio.h>

int main(void) {
    printf("Hello world\n");
    return 0;
}
```

Output: `Hello world`

| Part | Purpose |
|---|---|
| `#include <stdio.h>` | Includes the standard input/output header, which declares printf |
| `int main(void)` | Program entry function; returns an integer and takes no arguments |
| `{ }` | Defines a block of code |
| `;` | Ends declarations and simple statements |
| `printf()` | Prints formatted text to standard output (stdout) |
| `\n` | Newline |
| `return 0;` | Ends main and reports success to the operating system |

The exit code is the value returned to the OS: 0 means success; nonzero usually indicates an error (e.g. 1).

### Compile and run with GCC (GNU Compiler Collection)

```bash
gcc hello.c
./a.out

gcc hello.c -o hello
./hello
```

On a Unix-like shell, the default executable name is a.out; -o sets a custom output name.

## 3. The Build Process (slides 22–24)

```text
hello.c  →  hello.i  →  hello.s  →  hello.o  →  hello
       Preprocess  Compile    Assemble    Link
```

| Stage | Input → Output | Task |
|---|---|---|
| 1. Preprocessing | .c → .i | Removes comments, expands #define macros and #include files |
| 2. Compilation | .i → .s | Translates expanded C into assembly instructions |
| 3. Assembly | .s → .o | Converts assembly into machine/object code |
| 4. Linkage | .o → executable | Combines object files and required library code; resolves references |

An object file is not normally a runnable program: it may have unresolved external references and lacks the complete executable setup needed by the OS.

### GCC commands

| Command | Purpose |
|---|---|
| `gcc hello.c -o hello` | Build executable |
| `gcc hello.c -o hello -save-temps` | Build and keep intermediate files |
| `gcc hello.c -E -o hello.i` | Preprocess only |
| `gcc hello.c -S -o hello.s` | Generate assembly |
| `gcc hello.c -c -o hello.o` | Generate object file without linking |
| `gcc hello.c -o hello -Wall` | Enable many common warnings |

## 4. Data Types (slides 26–35)

A data type defines the possible values of a variable.

### 4.1 Four groups of types

| Group | Description |
|---|---|
| Basic | Integer, character and floating-point types |
| Enumerated | Named integer constants (enum) |
| Void | No value; void return type or generic pointer (void *) |
| Derived | Arrays, unions, structures and pointers |

### 4.2 Basic types

Typical sizes and ranges from the lecture (assuming 8-bit bytes and common representations; actual sizes depend on the platform).

| Type | Meaning | Bytes | Typical range | Format specifier |
|---|---|---:|---|---|
| `char` | Character / small integer | 1 | −128 to 127 if signed | %c |
| `unsigned char` | Unsigned small integer | 1 | 0 to 255 | %c (character) |
| `short` | Signed short integer | 2 | −32,768 to 32,767 | %hd or %hi |
| `unsigned short` | Unsigned short integer | 2 | 0 to 65,535 | %hu |
| `int` | Signed integer | 4 | −2,147,483,648 to 2,147,483,647 | %d or %i |
| `unsigned int` | Unsigned integer | 4 | 0 to 4,294,967,295 | %u |
| `long` | Signed long integer | 4 or 8 | approx. ±9.2 × 10¹⁸ (8 bytes) | %ld or %li |
| `unsigned long` | Unsigned long integer | 4 or 8 | 0 to approx. 1.84 × 10¹⁹ (8 bytes) | %lu |
| `float` | Single-precision floating point | 4 | approx. 1.18 × 10⁻³⁸ to 3.4 × 10³⁸ | %f |
| `double` | Double-precision floating point | 8 | approx. 2.2 × 10⁻³⁰⁸ to 1.8 × 10³⁰⁸ | %f or %g |

Notes for accurate C usage:
- Plain char may be signed or unsigned depending on implementation.
- Floating-point ranges above show approximate positive normal values; zero, negative values and subnormal values are also possible.
- Slides 27 and 30 show different long sizes (8 and 4 bytes): both are possible.
- For an N-bit integer with common two's-complement representation, signed range = −2^(N−1) to 2^(N−1)−1; unsigned range = 0 to 2^N−1.

### 4.3 ASCII and formatted output (slides 28–29)

ASCII represents characters using integer codes from 0 to 127. Examples: 'A' = 65, 'a' = 97, '0' = 48 on ASCII systems. A char can also store values outside ASCII depending on its range.

printf replaces format specifiers with the corresponding arguments in order.

```c
char character = 'c';
int integer = 255;
float float_num = 1.2f;
double double_num = 3.1e33;

printf("%c\n", character);          // c
printf("%d\n", integer);            // 255
printf("%f\n", float_num);          // 1.200000
printf("%g\n", double_num);         // 3.1e+33
printf("%X\n", (unsigned)integer); // FF
```

- %c: character; %d/%i: signed decimal; %u: unsigned decimal; %X: uppercase hexadecimal.
- %f: fixed-point output; %g: compact floating-point output.
- Clarification: printf uses %f for both float (promoted to double) and double; %lf is also accepted by modern printf. In scanf, %f and %lf have different meanings.

### 4.4 sizeof (slide 30)

The sizeof operator returns the storage size of a type or expression in bytes.

```c
int x = 10;
printf("%zu\n", sizeof(int));  // typically 4
printf("%zu\n", sizeof(x));    // typically 4
```

Use %zu for sizeof results (size_t), rather than the %ld used in the slide example.

### 4.5 Enumerated types (enum) (slide 31)

An enum creates names for integer constants, improving readability. By default, values start at 0 and increase by 1. Explicit values are also allowed.

```c
enum days {
    MONDAY, TUESDAY, WEDNESDAY, THURSDAY,
    FRIDAY, SATURDAY, SUNDAY
};
enum days today = SATURDAY;
enum days tomorrow = SUNDAY;

printf("%d\n", today);     // 5
printf("%d\n", tomorrow);  // 6
if (today == SATURDAY || today == SUNDAY) {
    printf("It's the weekend!\n");
}
```

### 4.6 Type definitions (typedef) (slide 32)

typedef creates an alias for an existing type, not a separate new type.

```c
typedef unsigned char byte;
byte character = 'd';
printf("%c\n", character); // d
```

### 4.7 Type conversions (slides 33–35)

**Explicit conversion (type casting):** the programmer requests a conversion.

Syntax: `(type) expression`

```c
int sum = 17, count = 5;
double mean = (double)sum / count; // 3.4
```

Without the cast, sum / count performs integer division and produces 3, even if stored in a double.

**Implicit conversion (coercion):** C converts a value automatically. Promotion is a particular kind of implicit conversion.

```c
int i = 1;
char c = 'A';
int sum = i + c; // 66 on ASCII systems

int n = 65;
char letter = n; // 'A' on ASCII systems
```

In the first example char is promoted for arithmetic; in the second int is converted to char on assignment. Converting to a smaller type can lose information.

## 5. Variables (slides 37–40)

A variable is a named storage location for a value.

| Operation | Meaning | Example |
|---|---|---|
| Declaration | Specifies type and name | `int a;` |
| Assignment | Sets a value using = | `a = 10;` |
| Initialization | Gives an initial value during declaration | `int b = 10;` |

### 5.1 Scope

Scope is the part of a program where a name is visible.

- **Global (file scope):** declared outside a function; visible from its declaration within the file, subject to shadowing.
- **Local (block scope):** declared inside a function or block; usable only within its scope.

```c
int a = 1; // global
int b;     // global, initially zero

int main(void) {
    int c, d = 2; // local
    char e;
    e = 'z';
    b = 7;
    c = 5;
    printf("a=%d b=%d c=%d d=%d e=%c\n", a, b, c, d, e);
    return 0;
}
```

Output: a=1 b=7 c=5 d=2 e=z. Initialize local variables before reading them.

**Scope error (slide 39):**

```c
int a = 1;
if (a > 0) {
    int b = 2;
    printf("%d %d\n", a, b); // valid
}
printf("%d %d\n", a, b); // compile error: b is out of scope
```

### 5.2 Shadowing (slide 40)

An inner declaration with the same name hides an outer declaration while the inner scope is active.

```c
int b = 0;

int main(void) {
    int a = 1;
    if (a > 0) {
        int b = 2;
        printf("a=%d and b=%d\n", a, b);
    }
    printf("a=%d and b=%d\n", a, b);
    return 0;
}
```

Output:
```text
a=1 and b=2
a=1 and b=0
```

The local b does not change the global b.

## 6. Constants (slide 42)

Constants represent fixed values. Three methods covered in the lecture:

| Method | Example | Meaning |
|---|---|---|
| Macro | `#define MAX 64` | Preprocessor replaces MAX with 64 |
| const | `const int num = 15;` | Typed object that cannot be modified through its const-qualified name |
| enum | `enum parity { ODD = 1, EVEN = 2 };` | Named integer constants |

```c
#define MAX 64

int main(void) {
    const int num = 15;
    enum parity { ODD = 1, EVEN = 2 };
    printf("MAX=%d\n", MAX);           // MAX=64
    printf("num=%d\n", num);           // num=15
    printf("EVEN=%d ODD=%d\n", EVEN, ODD); // EVEN=2 ODD=1
    return 0;
}
```

## 7. Code Style (slide 44)

- Use meaningful names for variables, constants and functions.
- Use snake_case (file_name), not camelCase (fileName), following the course convention.
- Use consistent indentation (3 or 4 spaces, or one tab) and brace placement.
- Write macro names in UPPERCASE.
- Use comments: // single line; /* multi-line */.
- Follow DRY (Don't Repeat Yourself): avoid repeated code.
- Group related functions in separate modules.
- Use an automatic code formatter.

| Editor | Windows | Linux | macOS |
|---|---|---|---|
| Eclipse | Ctrl+Shift+F | Ctrl+Shift+F | Command+Shift+F |
| VS Code | Shift+Alt+F | Ctrl+Shift+I | Shift+Option+F |

## Practical Usage Guide — When to Use / When Not to Use

> Supplementary practical guidance (not a verbatim part of the original slides). Use this section together with the definitions, syntax, examples and common mistakes above.

### Choosing data types and declarations

| Concept | When to use | When not to use / better choice | Practical application |
|---|---|---|---|
| char | One character | Use a string for multiple characters | Menu choice, grade letter |
| unsigned char | Raw byte data or small nonnegative integers | Use int for normal arithmetic; do not assume 8 bits on every system | Reading binary bytes |
| short / unsigned short | Compact integer storage when the range is enough | Use int if saving space is not important | Large arrays of small measurements |
| int | Whole numbers within its range | Use a wider type if values can exceed the range | Scores, counters, menu options |
| unsigned int | Bit masks or deliberately unsigned arithmetic | Avoid for values that may be negative; beware of wraparound | Device flags |
| long / unsigned long | Integers needing the supported wider range | Check actual limits; use fixed-width types when an exact width matters | Large counters |
| float | Fractional data with moderate precision and limited memory | Use double if more precision is needed | Large arrays of sensor readings |
| double | General fractional calculations | Do not expect exact decimal currency arithmetic | Averages, scientific calculations |
| enum | A small set of named integer options | Use a number for unrestricted values; enum alone does not validate input | Day of week, game state |
| typedef | A short, meaningful name for a type | Do not use aliases that hide important type information | Person, byte, Node |
| void | A function has no returned value | Use a return type when a result or status is needed | display_menu() |
| void * | Generic object-memory interface | Use a typed pointer to access a specific value | malloc() result |
| Array / struct / union / pointer | Sequence / grouped fields / alternative fields / indirect access, respectively | Choose according to the data shape; do not treat them as interchangeable | Scores / student / tagged value / dynamic buffer |
| Local variable | Data belongs to one function or block | Do not use a global for short-lived local data | Loop index, temporary total |
| Global variable | State must be shared across functions | Prefer parameters or module-private state when possible | Shared application configuration |
| Initialization | A variable needs a known starting value | Never read an uninitialized automatic local variable | int total = 0; |
| Assignment | Update an existing object | Do not assign to a const object or array object | score = score + 1; |
| Shadowing | An inner name intentionally has a different meaning | Avoid accidental shadowing of important variables | Separate block-local temporary |
| const | A typed value should not be changed through its name | Not always an integer constant expression in C | const double tax_rate = 0.1; |
| #define | Preprocessor constant or conditional build setting | Prefer a typed constant for ordinary read-only values when suitable | #define MAX 80 |
| enum constants | Named integral choices or integer compile-time constants | Not for floating-point constants | enum { RED, GREEN }; |
| sizeof | Find storage size in bytes | Not the length of a string or heap allocation | Allocate arrays correctly |
| Explicit cast | A deliberate conversion is needed | Do not use casts merely to silence warnings | (double)sum / count |
| Implicit conversion | Compatible types combine naturally | Check narrowing, sign changes and lost fractions | Adding int to double |
| ASCII / format specifiers | Represent and print values correctly | Do not assume ASCII codes on every system or mismatch the format and type | Print a character with %c |

### Choosing build tools and programming approaches

| Concept | When to use | When not to use / alternative | Practical application |
|---|---|---|---|
| C / procedural programming | Efficient systems or structured programs with explicit memory control | A domain-specific language may be simpler for a specialized task | Embedded firmware, command-line tools |
| General-purpose vs. DSL | Broad software vs. a focused domain | Do not force a general-purpose solution if a suitable DSL solves the task more directly | C application vs. SQL query |
| High-level vs. assembly | High-level for maintainability; assembly for special CPU-level needs | Avoid assembly for ordinary portable logic | Hardware-specific routine |
| AOT / interpretation / JIT | Prebuilt executable / flexible execution / runtime compilation, depending on implementation | These are execution strategies, not switches every language supports | GCC C program vs. a script or VM |
| gcc -o | Name the executable | Use -c when only an object file is needed | Build hello |
| gcc -E | Inspect macro expansion and included headers | Not for running the program | Diagnose a preprocessor issue |
| gcc -S | Inspect generated assembly | Not needed for a normal build | Study CPU instructions |
| gcc -c | Compile a source module without linking | Link the object files before running | Build person.o |
| -save-temps | Keep intermediate build files for study | Avoid unnecessary generated files for routine builds | Examine .i and .s |
| -Wall | Detect many common mistakes during compilation | Warnings do not prove a program is correct | Catch suspicious source code |
| Code style / DRY / modules | Keep code readable and reusable | Avoid cryptic names and unnecessary duplication | Shared calculation function |

**Quick choice:** use int for a normal counter, double for an average, enum for fixed choices, and const for a typed read-only value. Match each type to its range, precision and purpose.

## 8. Final Exam Takeaways (slide 46)

| Topic | Must remember |
|---|---|
| C classification | General-purpose, high-level with low-level access, compiled, imperative, procedural, static and weak (lecture terminology) |
| Entry point | main; printf for output; return 0 for success |
| Build | Preprocessing → Compilation → Assembly → Linkage |
| GCC | -E, -S, -c, -o, -save-temps, -Wall |
| Data types | Basic, enumerated, void, derived; sizes, ranges, specifiers, sizeof |
| Type definitions | enum = named integer constants; typedef = type alias |
| Conversion | Explicit cast vs. implicit conversion; integer division |
| Variables | Declaration, assignment, initialization; local vs. global scope |
| Shadowing | Inner name hides outer name |
| Constants | #define, const, enum |
| Style | snake_case, consistent formatting, DRY, modules |

**Quick exam checks:** What does (double)17 / 5 return? 3.4. What does 17 / 5 return? 3. Can a block-local variable be accessed after the block ends? No. Is an object file normally executable? No.

Code fragments that use printf assume #include <stdio.h> and, unless shown as complete programs, the appropriate surrounding function.

**Source:** Boni García, Universidad Carlos III de Madrid, *Systems Architecture — Introduction to C* (2025/2026), SA_01-intro-c_v1.pdf, 46 slides. Summarized and reorganized for revision; portability and format-specifier clarifications are marked in the notes. Original teaching material credits its author (CC BY-NC-SA as displayed on slide 1). [Lecture code examples](https://github.com/bonigarcia/c-programming).
