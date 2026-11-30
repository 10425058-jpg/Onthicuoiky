# Lecture 2: Basics

> C Programming — Final exam revision  
> Source: Boni García, *Systems Architecture: 2. Basics of C programming*, UC3M, 2025/2026 (64 slides).

## 1. Introduction (slides 1–3)

This lecture continues the foundations of C: functions, operators, control flow, arrays, strings, structured data (structs and unions), and top-down design.

## 2. Functions (slides 5–10)

A function is a reusable block of code defined by its **name, parameters and return type**. Unlike Java methods, C functions are not inside classes.

```c
int sum(int a, int b) {
    return a + b;
}

void display(void) {
    printf("Hello\n");
}
```

- Return type: type of the result; void means no returned value.
- Parameters: input variables in the definition.
- Arguments: actual values passed when calling the function.
- Body: statements that perform the task.
- return: ends the function and optionally returns a value.

### Function declaration, definition and call

The compiler must see a declaration before the first call. A **prototype** specifies the function name, parameter types and return type. A common style is prototypes above main and definitions below it.

```c
#include <stdio.h>

int sum(int a, int b); // declaration / prototype

int main(void) {
    int i = 1, j = 2;
    printf("%d + %d = %d\n", i, j, sum(i, j));
    return 0;
}

int sum(int a, int b) { // definition
    return a + b;
}
```

Output: 1 + 2 = 3. Calling without a prior declaration causes a diagnostic (the lecture shows a GCC warning; modern C requires a declaration).

### Variadic functions (varargs)

A variadic function accepts a variable number of arguments. In the lecture's syntax, an ellipsis (...) follows the named parameter(s).

```c
int printf(const char *format, ...);
```

- format: required string describing the output.
- ...: optional values used by the format specifiers.
- Return: number of characters printed on success (negative on error).

```c
int number = 10;
char character = 'a';
printf("Using printf\n");
printf("Number is %d\n", number);
printf("Number is %d and character is %c\n", number, character);
```

Output:
```text
Using printf
Number is 10
Number is 10 and character is a
```

## 3. Operators (slides 12–24)

An operator is a symbol that performs a calculation or operation on one or more operands. C has six groups covered here.

### 3.1 Arithmetic operators

| Operator | Meaning | Example | Result |
|---|---|---|---|
| + | Addition | 1 + 1 | 2 |
| - | Subtraction | 2 - 2 | 0 |
| * | Multiplication | 3 * 4 | 12 |
| / | Division | 5.0 / 4.0 | 1.25 |
| % | Modulus (integer remainder) | 5 % 3 | 2 |
| ++ | Increment by 1 | ++a (a = 2) | 3 |
| -- | Decrement by 1 | --a (a = 3) | 2 |

Extra exam clarification: 5 / 4 = 1 (integer division); 5.0 / 4 = 1.25. Prefix ++a changes a before giving its value; postfix a++ gives the old value, then increments a. The same distinction applies to --. Do not divide by zero.

### 3.2 Logical operators

For logical tests, zero means false and any nonzero value means true. Logical operators produce 0 or 1.

| Operator | Meaning | Rule |
|---|---|---|
| && | Logical AND | True if both operands are true |
| &#124;&#124; | Logical OR | True if at least one is true |
| ! | Logical NOT | Reverses the truth value |

| A | B | A && B | A OR B | !A |
|---:|---:|---:|---:|---:|
| 0 | 0 | 0 | 0 | 1 |
| 0 | 1 | 0 | 1 | 1 |
| 1 | 0 | 0 | 1 | 0 |
| 1 | 1 | 1 | 1 | 0 |

Example: a = 0, b = 10 → a && b = 0; a || b = 1; !a = 1.

**Three ways to represent Boolean values (slides 16–18):**

```c
#include <stdbool.h>
bool t = true;
bool f = false;
```

```c
#define TRUE 1
#define FALSE 0
```

```c
typedef enum { false = 0, true } boolean;
boolean t = true;
boolean f = false;
```

These are alternative examples, not declarations to combine in one file. In each example, true prints as 1 and false as 0.

> C clarification: the slides emphasize integer truth tests. C99 introduced the built-in _Bool type and stdbool.h supplies bool, true and false in C99–C17; C23 makes these names keywords. Logical tests still follow the zero/nonzero rule.

### 3.3 Relational operators

Compare two values; result is 1 (true) or 0 (false).

| Operator | Meaning | Example (a = 0, b = 10) |
|---|---|---|
| == | Equal | a == b → 0 |
| != | Not equal | a != b → 1 |
| > | Greater than | a > b → 0 |
| < | Less than | a < b → 1 |
| >= | Greater than or equal | a >= b → 0 |
| <= | Less than or equal | a <= b → 1 |

Do not confuse = (assignment) with == (comparison).

### 3.4 Bitwise operators

Operate on individual bits of integers, not on whole-value truth conditions.

| Operator | Meaning | Rule |
|---|---|---|
| & | Bitwise AND | 1 if both bits are 1 |
| &#124; | Bitwise OR | 1 if either bit is 1 |
| ^ | Bitwise XOR | 1 if the bits are different |
| ~ | One's complement / NOT | Flips every bit; unary operator |
| << | Left shift | Moves bits left |
| >> | Right shift | Moves bits right |

**Slide 21 correction:** the directions of << and >> are swapped in the slide table, and ~ takes only one operand. The correct C syntax is shown above and agrees with the assignment operators on slide 23.

Example (8-bit illustration, slide 22):

```text
a = 201     11001001
b = 11      00001011
a & b       00001001 = 9
a | b       11001011 = 203
a ^ b       11000010 = 194
```

For unsigned integers with valid shift counts, left shift by n positions corresponds to multiplying by 2^n modulo the type's range; right shift corresponds to integer division by 2^n. Example: 5u << 1 = 10; 5u >> 1 = 2. Signed shifts require more care.

**Printing a byte in binary:**

```c
#include <stdio.h>
#include <limits.h>

void print_bin(unsigned char byte) {
    int i = CHAR_BIT; // bits per byte, usually 8
    while (i--) {
        putchar('0' + ((byte >> i) & 1));
    }
}
```

The shift moves the chosen bit to the last position; & 1 extracts it. putchar prints its character representation. Calling print_bin(201 & 11) prints 00001001 on an 8-bit-byte system.

### 3.5 Assignment operators

| Operator | Example | Equivalent for simple variable c |
|---|---|---|
| = | c = a + b | Assign a + b to c |
| += | c += a | c = c + a |
| -= | c -= a | c = c - a |
| *= | c *= a | c = c * a |
| /= | c /= a | c = c / a |
| %= | c %= a | c = c % a |
| <<= | c <<= 2 | c = c << 2 |
| >>= | c >>= 2 | c = c >> 2 |
| &= | c &= 2 | c = c & 2 |
| ^= | c ^= 2 | c = c ^ 2 |
| &#124;= | c &#124;= 2 | c = c &#124; 2 |

### 3.6 Miscellaneous operators

| Operator | Purpose | Example |
|---|---|---|
| sizeof | Returns storage size in bytes | sizeof(int) |
| & | Address-of (reference) | &x |
| * | Dereference a pointer; also used in pointer declarations | *p |
| ? : | Ternary conditional | condition ? value_if_true : value_if_false |

```c
int x = 10;
int *p = &x; // address of x
printf("%d\n", *p); // 10

int age = 18;
int canvote = (age >= 18) ? 1 : 0; // 1
(age >= 18) ? printf("You can vote.\n")
            : printf("You cannot vote.\n");
```

Only the selected branch of the ternary expression is evaluated.

## 4. Control Flow (slides 26–33)

Control flow is the order in which statements execute.

| Group | Statements | Purpose |
|---|---|---|
| Branching | if-else, switch | Choose an action |
| Looping | while, do-while, for | Repeat an action |

### 4.1 if-else

```c
if (condition) {
    // executed if true
} else {
    // executed if false (optional)
}
```

The condition uses zero/nonzero truth values. Example: if (age >= 18) selects the adult branch. Multiple conditions can be checked with else if.

### 4.2 switch

Tests an integer or enumerated expression against case constants. A matching case starts execution; break exits the switch. Without break, execution may continue into the next case (fall-through). default is optional and handles unmatched values.

```c
int month;
printf("Enter month number (1-12): ");
if (scanf("%d", &month) != 1) {
    return 1;
}

switch (month) {
    case 1: case 3: case 5: case 7:
    case 8: case 10: case 12:
        printf("31 days\n");
        break;
    case 4: case 6: case 9: case 11:
        printf("30 days\n");
        break;
    case 2:
        printf("28/29 days\n");
        break;
    default:
        printf("Invalid month\n");
}
```

scanf reads formatted user input; %d reads an integer and &month provides its address. Input 1 → 31 days. The input-success check is an added safety clarification.

### 4.3 while, do-while and for

| Loop | Condition checked | Minimum iterations |
|---|---|---:|
| while | Before the body | 0 |
| do-while | After the body | 1 |
| for | Before the body (after initialization) | 0 |

```c
while (condition) {
    // statements
}

do {
    // statements
} while (condition);

for (init_expr; cond_expr; update_expr) {
    // statements
}
```

for: initialization once → condition → body → update → condition again. The do-while syntax requires a semicolon after the condition.

```c
for (int i = 0; i < 5; i++) {
    printf("%d\n", i);
}
```

Output: 0, 1, 2, 3, 4 (each on a separate line).

### 4.4 break vs. continue

- break: exits the nearest loop (or switch).
- continue: skips the rest of the current loop iteration and moves to the next iteration.

```c
for (int i = 0; i < 10; i++) {
    if (i == 4) break;
    printf("%d ", i);
}
// 0 1 2 3

for (int i = 0; i < 10; i++) {
    if (i == 4) continue;
    printf("%d ", i);
}
// 0 1 2 3 5 6 7 8 9
```

## 5. Arrays (slides 35–40)

An array stores elements of the same type in contiguous memory locations. Its size is fixed for its lifetime. Use [] for declaration and indexing. Valid indices of an array with N elements: 0 to N-1.

```c
int array_1[5];
array_1[0] = 100;
array_1[1] = 200;

int array_2[] = {25, 50, 75, 100};
printf("%d\n", array_2[0]); // 25
printf("%d\n", array_2[3]); // 100
```

### Iteration and memory

```c
#define SIZE 4
int array[SIZE] = {25, 50, 75, 100};
for (int i = 0; i < SIZE; i++) {
    printf("array[%d]=%d\n", i, array[i]);
}
```

```text
Index:       0    1    2    3
Array:     [25] [50] [75] [100]
             ^
             address of first element
```

A pointer stores a memory address. Local arrays are commonly stored on the stack, which holds local data during execution (slide 37 diagram).

> Important clarification to slides 37–38: an array is not literally a pointer or a constant pointer. Its name converts to a pointer to the first element in most expressions. sizeof(array) measures the whole array when it is an actual array object; an array cannot be assigned to another array with =.

### Copy arrays with memcpy

```c
#include <string.h>

int a[] = {25, 50, 75, 100};
int b[4];
// b = a; // ERROR: array assignment is forbidden
memcpy(b, a, sizeof(a));
```

Prototype: void *memcpy(void *dest, const void *source, size_t size);

| Argument | Meaning |
|---|---|
| dest | Destination memory |
| source | Source memory |
| size | Number of bytes to copy |
| Return value | Pointer to destination |

Both arrays now contain 25, 50, 75, 100. The destination must be large enough, and source and destination must not overlap.

```c
void display_array(int array[], int size) {
    for (int i = 0; i < size; i++) {
        printf("array[%d]=%d\n", i, array[i]);
    }
}
```

Pass the length separately when using array parameters. For a real array object, element count = sizeof(array) / sizeof(array[0]). Do not access an out-of-bounds index or read uninitialized elements.

## 6. Strings (slides 42–54)

C has no dedicated built-in string type. A string is a sequence of characters stored with a null terminator '\0' (numeric value 0).

```c
char greetings[] = "Hello";
char same[] = {'H', 'e', 'l', 'l', 'o', '\0'};
printf("%s\n", greetings);
```

Memory (slide 43): [H] [e] [l] [l] [o] [\0]. The string has 5 characters but needs 6 bytes.

### 6.1 Character array vs. string literal pointer

| Declaration | Meaning |
|---|---|
| char s[] = "Hello"; | Modifiable array initialized with a copy of the literal |
| const char *s = "Hello"; | Pointer to a string literal; do not modify the literal |

The lecture shows char *greetings = "Hello" and a diagram of the literal in rodata (read-only data). Using const char * is safer: modifying a literal is undefined behavior, even if the pointer is not const. The pointer itself may be reassigned; the literal cannot be modified. Local arrays are typically on the stack.

### 6.2 Standard string library: <string.h>

| Function prototype | Purpose / result |
|---|---|
| int strcmp(const char *str1, const char *str2) | Compare content; 0 if equal, negative if first comes before second, positive if after |
| char *strcpy(char *dest, const char *source) | Copy a string including its null terminator |
| size_t strlen(const char *str) | Length excluding '\0' |
| char *strcat(char *dest, const char *source) | Append source to destination |
| char *strtok(char *str, const char *delim) | Split a modifiable string into tokens |
| void *memset(void *str, int character, size_t size) | Fill the first size bytes with a byte value |

strcpy and strcat return dest; strtok returns a token pointer or NULL when no token remains; memset returns its destination. strcmp, strlen, strcpy and strcat require valid null-terminated strings for their string inputs. Destination buffers must have enough capacity. Slide 45 reverses the argument descriptions for strcat; the prototype above is correct.

```c
char dest[20] = "Hello";
strcat(dest, " C");          // "Hello C"

char input[] = "red,blue";
char *token = strtok(input, ","); // red
token = strtok(NULL, ",");        // blue (modifies input)

char buffer[10];
memset(buffer, 0, sizeof(buffer)); // fill with zero bytes
```

### 6.3 String comparison

Characters can be compared directly with ==, for example 'a' == 'a' is true. Strings must be compared using strcmp, because == on string array names compares their addresses after conversion to pointers, not their content.

```c
char str1[] = "hello";
char str2[] = "hello";

if (strcmp(str1, str2) == 0) {
    printf("EQUAL\n");
}
```

### 6.4 String assignment

```c
char greetings[80];
// greetings = "Hello"; // ERROR: array assignment
strcpy(greetings, "Hello"); // correct
```

String arrays can be initialized at declaration; copying later requires copying their elements (e.g. strcpy).

### 6.5 String length

```c
char str[] = "hello";
size_t length = strlen(str);                 // 5
size_t capacity = sizeof(str) / sizeof(char); // 6
printf("%zu %zu\n", length, capacity);
```

strlen counts bytes before the first null terminator; sizeof measures the storage of an array (including the terminator and any unused capacity). sizeof on a pointer measures the pointer, not the string. %zu is the correct printf specifier for size_t, unlike %ld in the slide examples.

### 6.6 Convert enum to string and string to enum (slides 53–54)

C has no automatic conversion between an enum value and its name as text. The lecture uses an array of structs as a lookup table.

```c
#include <string.h>

typedef enum { ON, OFF } key;
typedef struct {
    key value;
    const char *str;
} key_converter;

key_converter key_conv_arr[] = {
    {ON, "on"},
    {OFF, "off"}
};

key str2key(const char *str) {
    for (size_t i = 0;
         i < sizeof(key_conv_arr) / sizeof(key_conv_arr[0]); i++) {
        if (strcmp(str, key_conv_arr[i].str) == 0) {
            return key_conv_arr[i].value;
        }
    }
    return OFF; // default in the lecture
}

const char *key2str(key k) {
    return key_conv_arr[k].str;
}
```

- key2str(ON) → "on" (enum value 0).
- str2key("off") → OFF (enum value 1).
- The example assumes valid consecutive enum values starting at 0 for direct indexing; invalid indices must be rejected in production. An unknown string returns OFF in the lecture's implementation.

## 7. Structured Data (slides 56–59)

### 7.1 Structures (struct)

A structure groups related variables, called members, into one object. Unlike arrays, members may have different types. Use struct, braces, and the dot operator to access members.

```c
struct my_struct {
    int num;
    char letter;
};

struct my_struct s1;
s1.num = 10;
s1.letter = 'A';
printf("%d %c\n", s1.num, s1.letter); // 10 A
```

Use typedef to give a structure type a shorter name and initialize members in declaration order:

```c
typedef struct {
    int num;
    char letter;
} my_structure;

my_structure s2 = {10, 'A'};
```

### 7.2 Unions (union)

A union groups members that share the same memory. It can hold one member value at a time, saving memory when only one member is needed (e.g. embedded systems).

```c
union job {
    float salary;
    int id;
};

union job my_job;
my_job.salary = 50000.0f;
my_job.id = 55;
printf("Worker id = %d\n", my_job.id); // 55
```

Writing id overwrites the shared storage, so salary no longer reliably represents 50000.0. The lecture shows 0.0 when printing salary afterward; this is not a guaranteed portable result.

### 7.3 struct vs. union memory

| Feature | struct | union |
|---|---|---|
| Storage | Separate space for each member | Shared memory |
| Values | All members at the same time | One member value at a time |
| Size | At least total member sizes, possibly padding | At least largest member size, possibly padding |
| Access | . operator | . operator |

```c
#define MAX_STR 80
struct data_1 {
    int integer;
    char str[MAX_STR];
};
union data_2 {
    int integer;
    char str[MAX_STR];
};
```

Lecture example: sizeof(struct data_1) = 84 bytes; sizeof(union data_2) = 80 bytes (assuming a 4-byte int and the shown platform's alignment). Actual sizes are platform dependent.

## 8. Top-Down Design (slides 61–62)

A design method used in structured programming: start with the high-level system, then divide it into smaller functions and refine each function step by step. It encourages modularity and makes implementation more manageable.

Lecture example: Library Management System.

```text
main (menu loop)
├── display_menu()
├── borrow_book()
├── return_book()
└── view_books()
```

```c
#include <stdio.h>

void display_menu(void);
void borrow_book(void);
void return_book(void);
void view_books(void);

int main(void) {
    int choice;
    do {
        display_menu();
        printf("Enter your choice: ");
        if (scanf("%d", &choice) != 1) return 1;
        switch (choice) {
            case 1: borrow_book(); break;
            case 2: return_book(); break;
            case 3: view_books(); break;
            case 4: printf("Exiting the library system.\n"); break;
            default: printf("Invalid choice. Please try again.\n");
        }
    } while (choice != 4);
    return 0;
}

void display_menu(void) {
    printf("Library Management System\n");
    printf("1. Borrow Book\n2. Return Book\n3. View Books\n4. Exit\n");
}
void borrow_book(void) { printf("Borrowing a book...\n"); }
void return_book(void) { printf("Returning a book...\n"); }
void view_books(void) { printf("Viewing all books...\n"); }
```

The main function defines the program flow; the other functions are initially placeholders. Their detailed implementations can be added later.

## Practical Usage Guide — When to Use / When Not to Use

> Supplementary practical guidance (not a verbatim part of the original slides). Use this section together with the definitions, syntax, examples and common mistakes above.

### Choosing functions and operators

| Concept | When to use | When not to use / better choice | Practical application |
|---|---|---|---|
| Function | A task is reusable or has a clear responsibility | Avoid duplicating the same logic in many places | calculate_total() |
| Return value | Return one result or status | Use output parameters if several caller objects must change | Return an average |
| void function | Perform an action with no return value | Return status if the caller must know whether it succeeded | Print a menu |
| Function prototype | Declare a function before its first call | A definition before the call can also provide its declaration | Shared header |
| Variadic function | Number of arguments varies and a protocol describes them | Prefer fixed parameters when the interface is known; variadic types are not automatically checked | printf-style formatting |
| +, -, *, / | Numeric calculations | Avoid integer division for fractional results; never divide by zero | Average, total, difference |
| % | Integer remainder | Not for floating-point operands or a zero divisor | Even/odd check, cyclic index |
| ++ / -- | Increase or decrease by one | Avoid multiple conflicting changes to the same variable in one expression | Loop counter |
| && / logical OR / ! | Combine or invert conditions | Do not use bitwise operators for short-circuit logical tests | Validate a range |
| ==, !=, <, >, <=, >= | Compare values | Do not confuse == with assignment =; compare strings with strcmp | Check a passing score |
| Bitwise AND / OR | Test or set individual bits | Use logical operators for true/false decisions | flags & mask; flags OR mask |
| Bitwise XOR / ~ | Toggle selected bits / invert bits | Prefer unsigned types for predictable bit masks | Toggle a setting |
| << / >> | Shift bits within a valid count | Avoid invalid shifts and signed overflow; not a universal substitute for arithmetic | Pack bit fields |
| = and compound assignments | Store or update a value | Not a comparison; do not modify read-only objects | total += price |
| sizeof | Find object/type storage in bytes | Not string length or dynamic array capacity | Copy array bytes |
| & / * | Get an address / access the pointed-to object | Never dereference an invalid pointer | scanf, output parameter |
| ?: | Choose between two short value expressions | Use if-else for complex multi-step logic | Choose a display label |

### Choosing control flow

| Statement | When to use | When not to use / better choice | Practical application |
|---|---|---|---|
| if / else if / else | Ranges, complex conditions, multiple tests | switch may be clearer for fixed integer choices | Grade classification |
| switch | Discrete integer, char or enum choices | Cannot directly match strings, floating-point values or ranges | Menu selection |
| for | Known count or natural initialization/test/update | while may be clearer when no counter is needed | Traverse an array |
| while | Repeat while a condition is true; may run zero times | do-while if the body must run at least once | Read until EOF |
| do-while | Run the body once before testing | while if the first execution may need to be skipped | Ask for a menu choice |
| break | Stop a loop or switch immediately | continue if only the current iteration should be skipped | Stop after finding a match |
| continue | Skip the rest of the current loop iteration | break if the entire loop should finish | Ignore invalid records |

### Choosing data structures and string tools

| Concept | When to use | When not to use / better choice | Practical application |
|---|---|---|---|
| Array | Several same-type values; indexed access | struct for different fields, dynamic memory for changing capacity | Student scores |
| memcpy | Copy a known number of bytes between non-overlapping valid regions | memmove for overlapping memory; not a string-length calculation | Duplicate an integer array |
| char array | A mutable string with enough capacity | String literal for fixed text; dynamic allocation for changing capacity | User input |
| String literal / const char * | Fixed text that should not be modified | Use a writable char array if characters must change | Menu labels |
| strcmp | Compare string contents | == compares pointer values, not text contents | Login name comparison |
| strcpy | Copy a null-terminated string to a sufficiently large destination | Do not use with an unknown or too-small destination | Copy a validated name |
| strlen | Count characters in bytes before the null terminator | Not total buffer capacity; requires a valid terminated string | Check input length |
| strcat | Append a string when enough destination space remains | Avoid if capacity cannot be guaranteed | Combine first and last name |
| strtok | Split a writable string using delimiters | Avoid string literals or when the original text must remain unchanged | Parse simple comma-separated fields |
| memset | Fill a memory region with a repeated byte | Not a general method for assigning arbitrary int values | Clear a char buffer |
| enum/string lookup | Map named options to readable text or back | Validate unknown strings and enum values instead of blindly indexing | Convert ON/OFF settings |
| struct | Several related fields must exist together | union if alternatives intentionally share storage | Student with name and age |
| union | Store one of several alternatives in shared space | struct if all values must exist at once; track the active member | Tagged message payload |
| Top-down design | Break a large task into smaller functions | Avoid unnecessary layers for a tiny program | Library menu: borrow, return, view |

**Quick choice:** for a fixed menu, use switch; for a range, use if-else; for an array, use for; for repeated input, use while or do-while according to whether the first run is mandatory.

## 9. Final Exam Takeaways (slide 64)

| Topic | Must remember |
|---|---|
| Functions | Return type, name, parameters, declaration before call; variadic ... |
| Operators | Arithmetic, logical, relational, bitwise, assignment, miscellaneous |
| Boolean logic | 0 = false; nonzero = true; &&, OR, ! |
| Branching | if-else, switch, case, break, default |
| Loops | while and for check first; do-while executes at least once |
| Loop control | break exits; continue skips the rest of the current iteration |
| Arrays | Same type, contiguous, zero-based indices, fixed size, memcpy |
| Strings | char array with '\0'; strcmp, strcpy, strlen, strcat, strtok, memset |
| Enum conversions | Manual lookup table and strcmp |
| struct | Different member types, separate memory, dot access |
| union | Members share memory; size based on largest member |
| Top-down design | Split high-level tasks into smaller functions |

**Quick exam traps**

| Question | Answer |
|---|---|
| 5 / 4 vs. 5.0 / 4 | 1 vs. 1.25 |
| 0 && 10 / 0 OR 10 / !0 | 0 / 1 / 1 |
| 201 & 11 | 9 |
| 5 << 1 and 5 >> 1 | 10 and 2 |
| Can an array of size 4 use index 4? | No |
| Can one array be assigned directly to another? | No; copy its elements |
| strcmp("hello", "hello") | 0 |
| strlen("Hello") / sizeof("Hello") | 5 / 6 |
| Can a string literal be modified? | No |
| Does a union store all member values separately? | No |

All fragments using printf assume <stdio.h>; string/memory functions assume <string.h>. Fragments belong in an appropriate function unless a complete program or type/function definition is shown.

**Source:** Boni García, Universidad Carlos III de Madrid, *Systems Architecture — 2. Basics of C programming* (2025/2026), SA_02-basics_v1.pdf, slides 1–64 (CC BY-NC-SA indicated on slide 1). Notes summarize the lecture; technical clarifications and corrections are identified above. [Original code examples](https://github.com/bonigarcia/c-programming).
