# Lecture 4: Modularity

> Final exam revision notes — C Programming  
> Based on Boni García, *Systems Architecture: 4. Modular programming in C*, UC3M, 2025/2026 (slides 1–30).

## 1. Introduction (slide 3)

**Modular programming** means dividing a program into smaller files called modules.

| Monolithic program | Modular program |
|---|---|
| All logic in one source file | Logic divided into several related files |
| Becomes difficult to test, debug and maintain as it grows | Easier to understand, test, debug and maintain |
| Code reuse is harder | Promotes readability, reusability, maintainability and flexibility |

## 2. The Preprocessor (slides 5–10)

The **C preprocessor** automatically transforms the source code before compilation. It processes directives beginning with `#`.

```text
hello.c → hello.i → hello.s → hello.o → hello
     Preprocess  Compile  Assemble   Link
```

The preprocessor operates at the first stage of the build process (slide 5).

### 2.1 Preprocessor directives

| Directive | Purpose | Example |
|---|---|---|
| `#include` | Includes a header file | `#include <stdio.h>` |
| `#define` | Defines a macro | `#define MAX_STR 80` |
| `#ifdef` | Includes code if a macro is defined | `#ifdef DEBUG` |
| `#ifndef` | Includes code if a macro is not defined | `#ifndef PERSON_H` |
| `#else` | Alternative block for conditional compilation | `#else` |
| `#endif` | Ends a conditional block | `#endif` |

### 2.2 Conditional compilation

```c
#ifdef MACRO
    /* Code block 1 */
#else
    /* Code block 2 */
#endif
```

If MACRO is defined, block 1 is included for compilation; otherwise, block 2 is included. This decision happens before compilation, not at runtime.

**Debug example (slides 8–9):**

```c
#include <stdio.h>

int main(void) {
    printf("Hello world\n");
#ifdef DEBUG
    fprintf(stderr, "This is a debug message\n");
#endif
    return 0;
}
```

GCC can define a macro from the command line using `-D`.

```bash
gcc -Dname [options] [source files] [-o output_file]
gcc -Dname=definition [options] [source files] [-o output_file]
```

| Command | Output |
|---|---|
| `gcc debug_1.c && ./a.out` | Hello world |
| `gcc debug_1.c -DDEBUG && ./a.out` | Hello world + debug message on stderr |

The shell operator `&&` runs the second command only if the first succeeds.

**Important:** `#ifdef DEBUG` checks whether DEBUG is defined, not its value. Even `-DDEBUG=0` defines DEBUG. This is a clarification of the conditional compilation rule.

### 2.3 Macros with arguments

Syntax: `#define MACRO(arguments) expression`

A function-like macro looks like a function call but is expanded by the preprocessor rather than called at runtime.

```c
#include <stdio.h>

#ifdef DEBUG
#define debug(msg) fprintf(stderr, msg)
#else
#define debug(msg)
#endif

int main(void) {
    printf("Hello world\n");
    debug("This is a debug message\n");
    return 0;
}
```

| Command | Behavior |
|---|---|
| `gcc debug_2.c && ./a.out` | debug(msg) expands to nothing; prints Hello world |
| `gcc debug_2.c -DDEBUG && ./a.out` | debug(msg) expands to fprintf; also prints debug message |

The example uses a fixed string literal. Practical clarification: if msg comes from user input, use a fixed format such as `fprintf(stderr, "%s", msg)` to avoid treating input as a format string.

## 3. Modularity (slides 12–20)

### 3.1 Header files and source files

A module normally separates its interface and implementation.

| File | Contains |
|---|---|
| Header (.h) | Function declarations/prototypes, shared structure/type definitions, macro definitions |
| Source (.c) | Function definitions (implementation) |
| main.c | Entry point and program logic using the modules |

```text
Monolithic: program.c

Modular:    main.c ──includes──> module1.h <──includes── module1.c
               └────includes──> module2.h <──includes── module2.c
```

The diagram on slide 12 illustrates the separation.

- `#include <stdio.h>`: standard library header.
- `#include "person.h"`: custom project header (as used in the lecture).
- Declaration tells the compiler a function's name, parameters and return type.
- Definition provides the actual function body.

### 3.2 Example 1: Person module (slides 13–15)

The original monolithic program defines MAX_STR, Person, sum_ages and main in program.c. To make it modular, move shared declarations to person.h, the function implementation to person.c, and keep main in main.c.

**person.h — interface**

```c
#ifndef PERSON_H
#define PERSON_H

#define MAX_STR 80

typedef struct Person {
    char name[MAX_STR];
    int age;
} Person;

int sum_ages(Person a, Person b);

#endif
```

**person.c — implementation**

```c
#include "person.h"

int sum_ages(Person a, Person b) {
    return a.age + b.age;
}
```

**main.c — application**

```c
#include <stdio.h>
#include "person.h"

int main(void) {
    Person alice = { "Alice", 25 };
    Person bob = { "Bob", 32 };

    printf("Alice and Bob have %d years together\n",
           sum_ages(alice, bob));
    return 0;
}
```

Output: Alice and Bob have 57 years together.

### 3.3 Header guards

Header guards prevent the same header contents from being processed multiple times within one translation unit.

```c
#ifndef PERSON_H
#define PERSON_H

/* Shared declarations and definitions of types/macros */

#endif
```

1. First inclusion: PERSON_H is not defined, so the contents are included and the macro is defined.
2. Later inclusion: PERSON_H is already defined, so the contents are skipped.

Use a unique guard name for each header.

### 3.4 Compiling modules (slide 16)

**Separate compilation and linkage:**

```bash
gcc main.c -c
gcc person.c -c
gcc main.o person.o -o main
./main
```

| Command | Result |
|---|---|
| gcc main.c -c | main.o |
| gcc person.c -c | person.o |
| gcc main.o person.o -o main | Executable main |

The `-c` option compiles and assembles without linking. The final command links object files into one executable.

```text
main.c   ──compile──> main.o   ─┐
                               ├──link──> main
person.c ──compile──> person.o ─┘
```

**Single-command build:**

```bash
gcc *.c -o main
```

This compiles and links all C source files matched in the current folder. The example assumes that those files belong to the same program.

### 3.5 Example 2: Person and Job modules (slides 17–18)

```text
main.c ──> person.h
   └─────> job.h ──> person.h
```

main.c includes person.h directly and indirectly through job.h. Without a guard, the Person structure can be defined twice, causing a compilation error: redefinition of struct Person.

**job.h — uses the previous person.h**

```c
#ifndef JOB_H
#define JOB_H

#include "person.h"

typedef struct Job {
    Person person;
    char role[MAX_STR];
} Job;

void display_job(Job job);

#endif
```

**job.c**

```c
#include <stdio.h>
#include "job.h"

void display_job(Job job) {
    printf("%s is a %s\n", job.person.name, job.role);
}
```

**main.c**

```c
#include "person.h"
#include "job.h"

int main(void) {
    Person alice = { "Alice", 25 };
    Person bob = { "Bob", 32 };

    Job developer = { alice, "developer" };
    Job tester = { bob, "tester" };

    display_job(developer);
    display_job(tester);
    return 0;
}
```

Output:

```text
Alice is a developer
Bob is a tester
```

Build: `gcc main.c person.c job.c -o main`.

### 3.6 Sharing global variables: extern (slide 19)

The keyword **extern** declares a variable whose definition exists elsewhere. Use it to access a shared global variable from another module.

The lecture extends the Job example with a global company array and a display_job_by_index function.

The following snippets complete the example using MAX_JOBS = 2 (an illustrative value; the slide does not specify its value).

**Add to job.h, inside the header guard:**

```c
#define MAX_JOBS 2
void display_job_by_index(int i);
```

**main.c — define storage once, outside main:**

```c
Job company[MAX_JOBS];
```

**Inside main, after creating developer and tester:**

```c
company[0] = developer;
company[1] = tester;
display_job_by_index(0);
display_job_by_index(1);
```

**job.c — declare and use the existing variable:**

```c
extern Job company[];

void display_job_by_index(int i) {
    display_job(company[i]);
}
```

| Definition | Declaration |
|---|---|
| Job company[MAX_JOBS]; | extern Job company[]; |
| Provides storage for the array | Refers to the array defined elsewhere |
| Place in one source file | May be placed in another source file or shared header |

Practical note: an extern declaration without an initializer does not allocate another array. The shared variable must have a definition available at linkage.

### 3.7 Common bad practices (slide 20)

| Bad practice | Problem | Correct approach |
|---|---|---|
| Defining ordinary global variables in .h | Multiple definitions when several source files include the header | Define in one .c; use extern declarations where needed |
| Defining ordinary external functions in .h | Multiple function definitions at linkage | Put function prototypes in .h and function bodies in .c |
| Omitting header guards | Repeated type definitions in a translation unit | Use #ifndef, #define and #endif |

Header guards do not fix ordinary global/function definitions repeated across separately compiled source files. The course rule is to keep these definitions in source files. Special techniques such as static inline are outside the lecture's scope.

## 4. Makefile (slides 22–25)

### 4.1 Definition

**make** is a tool that manages programs with multiple component files. It reads instructions from a **Makefile** (descriptor file).

A Makefile can define how to:

- Compile the program or rebuild its required components.
- Run the executable.
- Clean intermediate files (e.g. .o) and generated executables.

### 4.2 Syntax

```makefile
# Comment
VAR_NAME=value

target: dependency
	command_1
	command_2
```

| Term | Meaning |
|---|---|
| Target | File to build or named task, normally an executable or object file |
| Dependencies | Source files or other targets required by the target |
| Rules / recipe | Commands needed to build or execute the target |
| Variable | Reusable value, referenced with $(VAR_NAME) |

**Important:** recipe command lines must begin with a real TAB, not spaces, in a standard Makefile.

### 4.3 Example 1: separate compilation

```makefile
CFLAGS=-Wall

compile:
	gcc $(CFLAGS) main.c -c
	gcc $(CFLAGS) person.c -c
	gcc $(CFLAGS) main.o person.o -o main

clean:
	rm -f *.o
	rm -f main

run: compile
	./main
```

| Command | Action |
|---|---|
| make | Runs the default (first) target: compile |
| make compile | Creates main.o, person.o and main |
| make run | Builds via the compile dependency, then executes ./main |
| make clean | Removes object files and the main executable |

Expected program output: Alice and Bob have 57 years together.

- CFLAGS=-Wall enables many common compiler warnings.
- $(CFLAGS) expands the Makefile variable.
- rm -f removes files without prompting and ignores missing files.

### 4.4 Example 2: compile all modules in one command

```makefile
CFLAGS=-Wall

compile:
	gcc $(CFLAGS) *.c -o main

clean:
	rm -f main

run: compile
	./main
```

`make run` builds the program and prints:

```text
Alice is a developer
Bob is a tester
```

`make clean` removes main. The single GCC command does not leave separate .o files in this example.

Practical clarification: the lecture's compile target builds everything each time it runs. To enable incremental builds, define actual object-file targets and their source/header dependencies. Also, named action targets can be marked with `.PHONY: compile clean run` to avoid conflicts with files of the same names.

## 5. Static Variables (slides 27–28)

### 5.1 Local static variables: preserve values

A variable declared using static inside a function is initialized once and retains its value throughout the program's execution. An ordinary automatic local variable is created again each time the function is called.

```c
#include <stdio.h>

void my_function(void) {
    int regular_int = 0;
    static int static_int = 0;

    regular_int++;
    static_int++;

    printf("regular_int = %d, static_int = %d\n",
           regular_int, static_int);
}

int main(void) {
    for (int i = 0; i < 10; i++)
        my_function();
    return 0;
}
```

| Function call | regular_int | static_int |
|---:|---:|---:|
| 1 | 1 | 1 |
| 2 | 1 | 2 |
| 3 | 1 | 3 |
| ... | 1 | ... |
| 10 | 1 | 10 |

The regular variable is reset to 0 on every call before being incremented. The static variable keeps its previous value.

| Property | Ordinary local variable | Static local variable |
|---|---|---|
| Example | int x = 0; | static int x = 0; |
| Lifetime | During block execution | Entire program execution |
| Initialization in example | Every call | Once |
| Scope | Local block | Local block |
| Retains value between calls | No | Yes |

### 5.2 Encapsulation: static globals and static functions

**Encapsulation** means restricting access to internal module details.

- A file-scope static variable cannot be referenced by its name from another translation unit.
- A static function can only be called by its name within the translation unit where it is defined.
- Other files cannot use extern to directly access that static definition.

Lecture example (main.c):

```c
#include "person.h"
#include "job.h"

static Job company[MAX_JOBS];

int main(void) {
    /* Program logic */
    return 0;
}
```

Unlike the extern example, this company array is private to its source file. MAX_JOBS must be defined in the module's headers or source.

**Static function example (illustrative):**

```c
static void helper(void) {
    /* Private module logic */
}
```

| Keyword / usage | Main effect |
|---|---|
| extern declaration | Refers to a variable defined elsewhere |
| static local variable | Preserves value for the program lifetime while remaining local |
| static file-scope variable | Restricts linkage to its own translation unit |
| static function | Restricts linkage to its own translation unit |

**Important distinction:** scope means where a name is visible, lifetime means how long an object exists, and linkage determines whether declarations refer to the same entity across scopes or files. File-scope ordinary globals also have static storage duration; static at file scope mainly restricts linkage.

## Practical Usage Guide — When to Use / When Not to Use

> Supplementary practical guidance (not a verbatim part of the original slides). Use this section together with the definitions, syntax, examples and common mistakes above.

### Choosing modular programming techniques

| Concept | When to use | When not to use / better choice | Practical application |
|---|---|---|---|
| Monolithic source | Very small learning example with one responsibility | Split growing or reusable logic into modules | Hello World |
| Modular source | Program has separate responsibilities or reusable code | Avoid excessive tiny modules without a clear purpose | Person and Job modules |
| #include <...> | Include standard or configured system headers | Use project-header syntax for local headers | stdio.h |
| #include "..." | Include a project header | Do not include ordinary .c files to share implementations | person.h |
| #define constant | Need a preprocessor constant or a macro for a build | Prefer const for a typed read-only value where suitable | MAX_STR |
| #ifdef / #ifndef / #else / #endif | Include or exclude code at build time based on macro definition | Use if-else when the choice must happen at runtime | Debug-only messages, header guards |
| GCC -D | Set a macro from the build command | Not for changing a setting in an already compiled program | gcc -DDEBUG main.c |
| Function-like macro | Conditional code or simple preprocessor expansion | Prefer a function for type checking or arguments with side effects | debug(msg) |
| Header (.h) | Share declarations, types, macros and public API | Do not put ordinary external function or global definitions here | person.h |
| Source (.c) | Store implementation and single definitions | Do not duplicate the same external definition in multiple source files | person.c |
| Header guard | Prevent repeated header contents in a translation unit | It does not solve duplicate external definitions across modules | PERSON_H |
| extern | Refer to an object defined in another translation unit | Prefer function parameters or an API instead of unnecessary global state; cannot expose another file's static object | Shared company array |
| static local | Keep state across function calls | Ordinary local for a fresh value each call; avoid shared state if reentrancy is needed | Call counter |
| static global | Keep a variable private to one module | Use an external declaration only when sharing is intended | Internal cache |
| static function | Restrict a helper function to its translation unit | Use a public declaration if other modules must call it by name | Internal validation helper |
| gcc -c | Compile modules individually | Use a link command before executing | Generate person.o |
| Link object files | Combine implementations into one executable | Do not expect a declaration alone to provide the missing definition | gcc main.o person.o -o main |
| gcc *.c | Small project with all relevant sources in one directory | Explicit file lists or Makefile for larger projects or multiple executables | Build a small exercise |
| Makefile / make | Repeated builds and dependency management | A single command may be enough for a one-file exercise | Build/run/clean project |
| Target / dependency / recipe | Describe output/task, required inputs and commands | List actual header dependencies for reliable incremental builds | Rebuild person.o when person.h changes |
| CFLAGS / -Wall | Share compiler flags across commands | Do not repeat the same settings manually | Consistent warnings |
| make run / make clean | Run a built executable / remove generated files | Avoid cleaning source files or treating clean as a normal build step | Local testing and cleanup |

**Quick choice:** public interface in .h, implementation in .c, header guards in every shared header, static for private names, extern only for deliberately shared objects, Makefile for repeatable builds.

## 6. Takeaways — Final Exam Revision (slide 30)

| Topic | Must remember |
|---|---|
| Modularity | Divide a large program into smaller reusable modules |
| Preprocessor | Handles #include, #define, conditional compilation before compilation |
| Conditional compilation | #ifdef, #ifndef, #else, #endif |
| GCC -D | Defines a macro from the command line |
| Function-like macros | #define MACRO(arguments) expression |
| Header (.h) | Shared declarations, structures/types and macros |
| Source (.c) | Function implementations |
| Header guards | Prevent repeated inclusion within a translation unit |
| GCC -c | Produces .o without linkage |
| Linkage | Combines object files into an executable |
| extern | Shares a reference to a global variable defined elsewhere |
| Makefile | Automates compilation, execution and cleaning |
| Makefile syntax | target: dependencies, followed by TAB-indented commands |
| static local | Initialized once; keeps its value between calls |
| static global/function | Private linkage within the source file |

### Quick exam checks

- What is the output of sum_ages for Alice (25) and Bob (32)? 57.
- Does #ifdef DEBUG test the value of DEBUG? No, it tests whether DEBUG is defined.
- Why do we need header guards? To prevent repeated header contents and resulting redefinition errors.
- Does gcc -c create an executable? No, it creates an object file.
- Where should ordinary function definitions be placed? In .c files.
- How can two modules use the same global variable? Define it once and declare it with extern where needed.
- What does make run do in the lecture examples? Builds the program, then runs it.
- What are regular_int and static_int after the tenth call? 1 and 10.
- Can another file directly access a static global using extern? No.

**Source:** Boni García, Universidad Carlos III de Madrid, *Systems Architecture — Modular programming in C*, 2025/2026, SA_04-modularity_v1.pdf, slides 1–30. Condensed notes follow the six sections of the main table of contents. Slide 29's repeated contents list omits Makefile, but the Makefile section (slides 22–25) is fully covered here. Additional technical clarifications and illustrative completions are labeled. Original slides display CC BY-NC-SA. [Lecture code examples](https://github.com/bonigarcia/c-programming) · [GNU Make](https://www.gnu.org/software/make/).
