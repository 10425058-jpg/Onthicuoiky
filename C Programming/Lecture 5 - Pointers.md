# Lecture 5: Pointers

> Final exam revision notes — C Programming  
> Based on Boni García, *Systems Architecture: 5. Pointers in C*, UC3M, 2025/2026 (slides 1–44).

## 1. Introduction (slide 3)

C is a general-purpose, high-level language, but it also supports low-level memory management through **pointers**. For this reason, it is sometimes called a middle-level language.

Pointers provide direct access to data through memory addresses. They are powerful but must be used carefully. Incorrect memory access can cause a **segmentation fault**.

## 2. What Are Pointers? (slides 5–9)

A pointer is a variable that stores a memory address.

### 2.1 Pointer operators

| Operator | Meaning | Example |
|---|---|---|
| `&` | Address-of (reference) operator: gets the address of an object | `&age` |
| `*` | Declares a pointer in a declaration | `int *p;` |
| `*` | Dereference operator: accesses the object pointed to | `*p` |

### 2.2 Declaration

Syntax: `type *pointer_name;`

```c
int *ip;      // Pointer to int
double *dp;   // Pointer to double
float *fp;    // Pointer to float
char *cp;     // Pointer to char
```

The pointed-to type determines how the value is accessed and how pointer arithmetic works.

### 2.3 Pointer, address and value

```c
#include <stdio.h>

int main(void) {
    int age = 20;
    int *p_age = &age;

    printf("%d\n", age);             // 20
    printf("%p\n", (void *)p_age);   // Address of age
    printf("%d\n", *p_age);          // 20

    age = 40;
    printf("%d\n", *p_age);          // 40
    return 0;
}
```

The memory diagram on slide 7 shows that age and p_age occupy different storage locations. The content of p_age is the address of age, not the integer 20.

```text
p_age                       age
+------------------+        +----+
| address of age   | -----> | 20 |
+------------------+        +----+
```

| Expression | Meaning | Value in the initial example |
|---|---|---|
| age | Integer value | 20 |
| &age | Address of age | An address |
| p_age | Address stored in the pointer | Same as &age |
| *p_age | Value stored at that address | 20 |
| &p_age | Address of the pointer variable itself | A different address |

When age changes to 40, *p_age also reads 40 because both expressions access the same object. Writing `*p_age = 50;` would change age to 50.

**Practical clarification:** use %p with a void * argument for object addresses. Actual addresses vary. Do not dereference an uninitialized or invalid pointer; such access has undefined behavior and may cause a segmentation fault.

## 3. Passing Arguments by Value and by Reference (slides 11–18)

| Pass by value | Pass by reference (lecture terminology) |
|---|---|
| A function receives a copy of the value | A function receives an address through a pointer |
| Changes to the copied parameter do not affect the caller's variable | Changes through the pointer affect the caller's object |
| Example: swap(a, b) | Example: swap(&a, &b) |

Technical clarification: C always passes arguments by value, including pointer values. Passing pointers allows a function to access and modify objects belonging to the caller.

### 3.1 Swap by value (slides 12–14)

```c
void swap_value(int first, int second) {
    int tmp = first;
    first = second;
    second = tmp;
}

int main(void) {
    int a = 100, b = 200;
    swap_value(a, b);
    // a = 100, b = 200
    return 0;
}
```

The function swaps only its local copies. When it finishes, those parameters are no longer available.

```text
main:        a = 100    b = 200
swap:    first = 200  second = 100
after call:  a = 100    b = 200
```

### 3.2 Swap using pointers (slides 15–17)

```c
void swap(int *p_first, int *p_second) {
    int tmp = *p_first;
    *p_first = *p_second;
    *p_second = tmp;
}

int main(void) {
    int a = 100, b = 200;
    swap(&a, &b);
    // a = 200, b = 100
    return 0;
}
```

| Step | a | b | tmp |
|---|---:|---:|---:|
| Before swap | 100 | 200 | — |
| tmp = *p_first | 100 | 200 | 100 |
| *p_first = *p_second | 200 | 200 | 100 |
| *p_second = tmp | 200 | 100 | 100 |

The pointer parameters refer to the original variables, as shown by the stack diagrams on slides 15–17. Such parameters are also called **output arguments** when a function uses them to modify the caller's values.

### 3.3 scanf() and output arguments (slide 18)

```c
int scanf(const char *format, ...);
```

The variadic arguments are pointers to the destinations of the input values.

```c
int i;
char str[40];

scanf("%d", &i);
scanf("%39s", str);
```

- &i passes the address of the integer.
- str normally converts to a pointer to its first element, so no & is needed here.
- The width 39 (added safety clarification) prevents writing beyond the 40-character array. Check scanf's return value before using input.

## 4. Pointers and Arrays (slides 20–24)

An array stores elements of the same type in contiguous memory locations.

In most expressions, the array name converts to a pointer to its first element.

```c
int array[] = {25, 50, 75, 100};
int *p = array; // equivalent to &array[0]
```

```text
Index       0       1       2       3
         +------+------+------+------+
array    |  25  |  50  |  75  | 100  |
         +------+------+------+------+
            ^
            p
```

**Clarification of slide 20:** the lecture describes arrays as constant pointers. An array is actually a distinct type of object, not a pointer variable. It often converts to a pointer, but not in every context (e.g., sizeof or unary &).

### 4.1 Passing arrays to functions (slide 21)

```c
#include <stdio.h>
#define SIZE 4

void double_array(int array[], int size) {
    for (int i = 0; i < size; i++)
        array[i] *= 2;
}

int main(void) {
    int array[SIZE] = {25, 50, 75, 100};

    double_array(array, SIZE);
    printf("%d\n", array[0]); // 50
    return 0;
}
```

After the call, the array contains {50, 100, 150, 200}. The function can modify original elements through the pointer.

In a function parameter declaration, int array[] and int *array are equivalent. Pass the size separately because the parameter does not carry the array length.

### 4.2 Pointer arithmetic (slide 22)

Adding or subtracting an integer from a pointer moves it by that number of elements, not that number of bytes.

```c
int array[] = {25, 50, 75, 100};

int *a = array;
int *b = array + 1;
int *c = array + 2;
int *d = array + 3;

printf("%d %d %d %d\n", *a, *b, *c, *d);
// 25 50 75 100
```

| Pointer | Byte offset from first element | Value pointed to |
|---|---|---:|
| array | 0 | 25 |
| array + 1 | 1 × sizeof(int) | 50 |
| array + 2 | 2 × sizeof(int) | 75 |
| array + 3 | 3 × sizeof(int) | 100 |

**Key equivalence:** `array[i] == *(array + i)`.

If sizeof(int) is 4 and the base address is 1000 (illustrative), the elements are at 1000, 1004, 1008 and 1012.

Additional safety clarification: keep pointer arithmetic within the same array (or its one-past-the-end position). Never dereference a one-past-the-end pointer.

### 4.3 Array size vs. pointer size (slide 23)

```c
int array[8];
int *pointer = array;

printf("%zu\n", sizeof(array));   // typically 32
printf("%zu\n", sizeof(pointer)); // typically 8 on 64-bit systems
```

| Expression | Meaning | Typical result |
|---|---|---:|
| sizeof(array) | Total storage of all 8 int elements | 32 bytes |
| sizeof(pointer) | Storage of the pointer itself | 8 bytes |
| sizeof(array) / sizeof(array[0]) | Number of elements in actual array | 8 |

The pointer alone does not tell us the size of the pointed-to array. Exact sizes are implementation-dependent. sizeof returns size_t, printed using %zu (technical clarification to the slide example).

### 4.4 Copying arrays: memcpy() (slide 24)

Direct assignment between array objects is forbidden.

```c
int array_1[4] = {25, 50, 75, 100};
int array_2[4];

// array_2 = array_1; // Compilation error
memcpy(array_2, array_1, sizeof(array_1));
```

Include <string.h> for memcpy.

```c
void *memcpy(void *dest, const void *source, size_t size);
```

Copies size bytes from source to destination. Both arrays now contain {25, 50, 75, 100}, but they are separate objects. The destination must have enough space, and the memory ranges must not overlap.

Assigning one pointer to another instead only copies an address; it does not copy array elements.

## 5. Pointers and Strings (slides 26–27)

A C string is a sequence of characters terminated by the null character '\0'. Characters are stored contiguously in memory.

```c
char greetings[] = "Hello";
```

```text
Index    0    1    2    3    4    5
       [ H ][ e ][ l ][ l ][ o ][\0]
```

`str[i]` and `*(str + i)` are equivalent.

### 5.1 Three ways to store a string

The diagram on slide 27 compares the stack, read-only data segment (rodata) and heap.

| Declaration (inside main) | Typical location of characters | Can modify characters? | Need free()? |
|---|---|---|---|
| char greetings[] = "Hello"; | Stack (local array) | Yes | No |
| char *greetings = "Hello"; | Read-only data (string literal) | No | No |
| char *greetings = strdup("Hello"); | Heap (allocated copy) | Yes, if allocation succeeds | Yes |

**Local character array**

```c
char greetings[] = "Hello";
greetings[0] = 'Y';
printf("%s\n", greetings); // Yello
```

**Pointer to string literal**

```c
const char *greetings = "Hello";
printf("%s\n", greetings); // Hello
```

The slides use char *, but const char * is recommended to make the no-modification rule explicit. Modifying a string literal has undefined behavior. The pointer itself can be reassigned.

**Dynamic copy using strdup()**

```c
char *greetings = strdup("Hello");

if (greetings != NULL) {
    printf("%s\n", greetings);
    free(greetings);
}
```

Include <string.h> and <stdlib.h>. strdup allocates a copy of the string including '\0'; free releases that allocation. It is provided by POSIX and standardized in C23, but may not be available in older ISO C toolchains without extensions. Dynamic memory is studied in the next unit.

Memory-location labels in the table follow the typical implementation illustrated by the lecture; the C standard does not require these specific memory segments.

## 6. Pointers and Structs (slide 29)

Use the arrow operator `->` to access a structure member through a pointer.

```c
#include <stdio.h>
#define MAX_STR 80

typedef struct Person {
    char name[MAX_STR];
    int age;
} Person;

int main(void) {
    Person person = {"Alice", 25};
    Person *pointer = &person;

    printf("Name: %s -- Age: %d\n",
           (*pointer).name, (*pointer).age);
    printf("Name: %s -- Age: %d\n",
           pointer->name, pointer->age);
    return 0;
}
```

Both statements print: Name: Alice -- Age: 25.

| Syntax | Used with |
|---|---|
| person.age | Structure object |
| (*pointer).age | Dereferenced structure pointer |
| pointer->age | Structure pointer (more readable) |

**Key equivalence:** `pointer->member` means `(*pointer).member`.

## 7. Function Pointers (slide 31)

A function pointer stores the address of a function. It allows the function to be selected at runtime (dynamic function calls).

Syntax: `return_type (*pointer_name)(parameter_types);`

```c
#include <stdio.h>

int add(int a, int b) {
    return a + b;
}

int main(void) {
    int (*func_ptr)(int, int);

    func_ptr = add;
    int result = func_ptr(5, 3);

    printf("Result: %d\n", result);
    return 0;
}
```

Output: Result: 8.

| Part | Meaning |
|---|---|
| int | Return type |
| (*func_ptr) | Function pointer name |
| (int, int) | Parameter types |
| func_ptr = add | Assign a compatible function's address |
| func_ptr(5, 3) | Call the pointed-to function |

Parentheses around *func_ptr are important: int *func_ptr(int, int) would instead declare a function returning int *.

## 8. NULL Pointer (slides 33–35)

NULL represents a pointer that does not point to any valid object or function. It is useful for:

- Initializing a pointer before a valid address is available.
- Checking whether a pointer is null before dereferencing it.

The lecture illustrates NULL as an all-zero 64-bit address: 0x0000000000000000. This is a common representation, not a guarantee of the C standard. Null pointers evaluate as false in conditions.

```c
#include <stdio.h>

int main(void) {
    int *pointer = NULL;

    if (pointer == NULL)
        printf("Pointer is NULL\n");

    return 0;
}
```

Equivalent conditions: `pointer == NULL`, `pointer == 0`, `!pointer`.

```c
int *null_pointer = NULL;
const char *my_string = "Hello";

printf("%p\n", (void *)null_pointer);
printf("%p\n", (void *)my_string);
```

Example output from slide 35: (nil) and 0x55c366f79008. The display format and actual address depend on the implementation.

**Never dereference NULL.** A non-null check alone is not proof that a pointer is valid (additional safety note).

## 9. Double Pointers (slides 37–38)

A double pointer is a pointer to another pointer, also called multiple indirection. Use ** in a declaration.

```c
int age = 20;
int *pointer = &age;
int **double_pointer = &pointer;

printf("%d\n", age);              // 20
printf("%d\n", *pointer);         // 20
printf("%d\n", **double_pointer); // 20
```

```text
double_pointer ----> pointer ----> age
                     &age          20
```

| Expression | Type | Meaning |
|---|---|---|
| age | int | Integer value |
| pointer | int * | Address of age |
| double_pointer | int ** | Address of pointer |
| *double_pointer | int * | Same pointer value as pointer |
| **double_pointer | int | Same object as age |

### 9.1 Uses of double pointers

- Representing arrays of pointers, such as arrays of strings.
- Building some dynamically allocated two-dimensional arrays.
- Modifying a caller's pointer variable through its address, for example during memory allocation (next unit).

**Array of strings (slide 38):**

```c
const char *words[2];
words[0] = "hello";
words[1] = "world";

printf("words[0]=%s\n", words[0]);
printf("words[1]=%s\n", words[1]);
```

Output:

```text
words[0]=hello
words[1]=world
```

The slide uses char *words[2]; the const qualifier here protects the string literals.

Technical clarification: an array of pointers can decay to a pointer-to-pointer. A regular contiguous 2D array such as int matrix[2][3] is not an int **.

## 10. Program Arguments (slides 40–42)

Command-line arguments are values supplied after the command name.

```bash
command arg1 arg2
```

A C program can receive them through main:

```c
int main(int argc, char *argv[]) {
    // ...
}
```

Equivalent declaration: `int main(int argc, char **argv)`.

| Parameter | Meaning |
|---|---|
| argc | Argument count, normally including the program name |
| argv | Argument vector: array of pointers to strings |
| argv[0] | Program name/invocation string when available |
| argv[1] ... argv[argc-1] | Additional arguments |
| argv[argc] | Null pointer (additional standard C detail) |

### 10.1 Example

```c
#include <stdio.h>

int main(int argc, char *argv[]) {
    if (argc > 0)
        printf("This program was called with \"%s\"\n", argv[0]);

    if (argc > 1) {
        for (int i = 1; i < argc; i++)
            printf("argv[%d] = %s\n", i, argv[i]);
    } else {
        puts("The command had no other arguments");
    }

    return 0;
}
```

Compile and run:

```bash
gcc args.c -o my-program
./my-program
./my-program 1 hello 2 world
```

First execution: argc = 1.

```text
This program was called with "./my-program"
The command had no other arguments
```

Second execution: argc = 5.

```text
This program was called with "./my-program"
argv[1] = 1
argv[2] = hello
argv[3] = 2
argv[4] = world
```

Even numeric-looking arguments such as "1" and "2" are strings. Convert them explicitly if numerical computation is required. Check argc before accessing a particular argument.

## Practical Usage Guide — When to Use / When Not to Use

> Supplementary practical guidance (not a verbatim part of the original slides). Use this section together with the definitions, syntax, examples and common mistakes above.

### Choosing pointers and related features

| Concept | When to use | When not to use / better choice | Practical application |
|---|---|---|---|
| Typed pointer | Access an existing object indirectly, share data, or manage allocated memory | A direct variable is simpler when indirection is unnecessary | Access an age through int * |
| & (address-of) | A function needs the address of an object | An array name already converts to its first-element pointer in common expressions | scanf("%d", &age) |
| * (dereference) | Read or change a valid pointed-to object | Never dereference NULL, uninitialized, dangling or out-of-bounds pointers | *p = 40 |
| Pass by value | Function needs a copy and should not directly change the caller's scalar | Pass a pointer for output or intentional modification | Calculate a square |
| Pass a pointer (reference-style) | Modify the caller's value or avoid copying a large object | Use const-qualified target access for read-only intent | Swap two integers |
| Output argument | Return additional information through a caller object | Prefer a simple return value for one ordinary result | Read a number with scanf |
| Array parameter | Process original array elements and avoid copying them | Pass length separately; do not use sizeof(parameter) to infer length | double_array(array, size) |
| Array object vs. pointer | Fixed collection vs. variable holding an address | Do not assign array objects or assume pointer contains length | Store scores vs. traverse scores |
| Pointer arithmetic | Move between elements of the same array | Do not move outside the array except one-past; do not dereference one-past | Iterate a buffer |
| sizeof | Measure an actual array or pointer object | Cannot tell the size of an allocation from its pointer alone | sizeof(array) / sizeof(array[0]) |
| Pointer assignment | Make two pointers refer to the same target | Use memcpy for a separate non-overlapping array copy | Share a buffer |
| memcpy | Copy bytes into independent valid storage | Not for overlapping regions or a deep copy of pointer-owned data | Duplicate scores |
| char array | Writable local string with known size | Literal pointer for fixed messages | Edit a name |
| const char * to literal | Reference a fixed string without writing to it | Use a writable array or allocated copy if text must change | Error message |
| strdup | Make an owned string copy that can outlive the original scope | Avoid allocation for fixed literals; check availability and free the copy | Store a copied username |
| . / -> | Access a struct object / a struct through a pointer | Do not use -> on an ordinary struct or . directly on a pointer | person.age vs. p->age |
| Function pointer | Select a compatible function at runtime | Direct call when the operation is already fixed | Menu action, callback |
| NULL | Mark absence of a target or allocation failure | Non-NULL does not prove pointer validity | Empty linked-list head |
| Double pointer | Modify the caller's pointer itself or access an array of pointers | Single pointer is enough to modify an existing pointed-to int | allocate(&p), change list head |
| Array of string pointers | Store several independent string references | Use a 2D char array for fixed-size writable rows; it is not char ** | Command names |
| argc / argv | Receive command-line options | Use interactive input when values must be entered after startup; check argc first | ./program input.txt |

**Quick choice:** if a function changes an int, pass int *. If it changes an int * itself, pass int ** or return a new pointer. If no change is needed, prefer a value or an appropriately const-qualified pointer.

## 11. Takeaways — Final Exam Revision (slide 44)

| Topic | Must remember |
|---|---|
| Pointer | Variable storing a memory address |
| & | Address-of operator |
| * | Pointer declaration or dereference |
| Pass by value | Copies values; changes to copies do not affect caller |
| Pass by reference | Lecture term for passing addresses to modify caller objects |
| Arrays | Contiguous elements; array name usually converts to pointer |
| Pointer arithmetic | p + i advances i elements; p[i] equals *(p + i) |
| sizeof | Array storage size differs from pointer storage size |
| memcpy | Copies bytes between separate arrays |
| Strings | char sequence ending with '\0'; array, literal or allocated copy |
| Struct pointers | p->member equals (*p).member |
| Function pointers | Store a function address and call through it |
| NULL | Represents no valid target; do not dereference |
| Double pointers | Pointer to pointer; two levels of indirection |
| argc / argv | Command-line argument count and argument vector |

### Quick exam checks

1. If int age = 20; int *p = &age; age = 40;, what is *p? **40**.
2. If *p = 60;, what is age? **60**.
3. Can swap(int a, int b) change the caller's integers? **No**.
4. What does double_array print for the first element 25? **50**.
5. What is *(array + 2) for {25, 50, 75, 100}? **75**.
6. If int is 4 bytes, what is sizeof(int[8])? **32 bytes**.
7. Does assigning a pointer copy all the elements? **No, only its address**.
8. How many bytes does char greetings[] = "Hello"; occupy? **6**.
9. Can a string literal be modified? **No**.
10. What does func_ptr(5, 3) return when it points to add? **8**.
11. If int **pp points to p and p points to age, what is **pp? **The value of age**.
12. What are argc and argv[2] for ./my-program 1 hello 2 world? **5 and "hello"**.

**Source:** Boni García, Universidad Carlos III de Madrid, *Systems Architecture — Pointers in C*, 2025/2026, SA_05-pointers_v1.pdf, slides 1–44. Condensed notes retain all eleven lecture sections and examples. Technical clarifications about C argument passing, array decay, pointer representation, string literals, memory safety and portability are explicitly identified. Original slides display CC BY-NC-SA. [Lecture code examples](https://github.com/bonigarcia/c-programming).

Code fragments assume the appropriate headers and surrounding function unless shown as full programs.
