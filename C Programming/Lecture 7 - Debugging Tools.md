# Lecture 7: Debugging Tools

> Final exam revision notes — C Programming  
> Based on Boni García, *Systems Architecture: 7. Debugging tools for C programs*, UC3M, 2025/2026 (slides 1–27).

## 1. Introduction (slides 3–4)

A **software bug** is a defect that can cause a program to crash or produce incorrect output. Bugs often come from human errors in source code or system design.

**Debugging** is the process of finding and fixing software defects.

Slide 3 illustrates the historical moth-in-a-relay story associated with Grace Hopper and the Harvard Mark II computer. The key idea is the origin of the famous physical-bug anecdote. The slide dates it to 1946 and links it to the term's origin; those historical claims are not needed for understanding debugging.

### 1.1 Logging

Logging means adding print statements or using logging libraries to report the program's state during execution. It helps programmers understand which code runs, what values variables have, and where problems occur.

```c
#include <stdio.h>

int divide(int a, int b) {
    printf("Entering divide function with a = %d, b = %d\n", a, b);

    if (b == 0) {
        fputs("Error: Division by zero encountered\n", stderr);
        return 0;
    }

    int result = a / b;
    printf("Division successful, result = %d\n", result);
    return result;
}

int main(void) {
    puts("* * * Program started * * *");
    int x = 10, y = 2;
    printf("Attempting to divide %d by %d\n", x, y);
    int result = divide(x, y);
    printf("Result of %d / %d = %d\n", x, y, result);
    puts("* * * Program ended * * *");
    return 0;
}
```

Output:

```text
* * * Program started * * *
Attempting to divide 10 by 2
Entering divide function with a = 10, b = 2
Division successful, result = 5
Result of 10 / 2 = 5
* * * Program ended * * *
```

The check b == 0 prevents integer division by zero. The example returns 0 on this error; that is the lecture's chosen behavior, not a general error-reporting convention.

Other debugging methods in this lecture are GDB and Valgrind.

## 2. GDB — GNU Debugger (slides 6–12)

GDB is a command-line debugger commonly used on Unix-like systems. It supports languages including C, C++ and Go. Richard Stallman first wrote GDB in 1986 as part of the GNU project.

### 2.1 Main features

- Execute a program step by step.
- Inspect and modify internal variables.
- Call functions independently of the normal execution flow.
- Stop execution at breakpoints and examine the function call history.

### 2.2 Compile and launch

```bash
gcc -g program.c -o program
gdb program
```

The GCC option **-g** adds debugging information (debug symbols) to the executable. This allows GDB to connect machine instructions to source code, variable names and line numbers.

After launching GDB, enter commands at the (gdb) prompt. The startup message includes version and licensing information, symbol-loading status, and help instructions.

### 2.3 GDB commands — complete lecture table (slides 9–10)

| Command | Purpose | Example |
|---|---|---|
| `run` | Start the program under GDB | run |
| `quit` | Exit GDB | quit |
| `where` | Print the backtrace (function call stack) | where |
| `up` | Select the caller's stack frame | up |
| `down` | Select the frame closer to the current execution point | down |
| `list` | Display source lines around a location or function | list main |
| `break <line>` | Set a breakpoint at a source line | break 5 |
| `info breakpoints` | List current breakpoints | info breakpoints |
| `del <number>` | Delete a breakpoint by its ID | del 1 |
| `enable <number>` | Enable a breakpoint | enable 1 |
| `disable <number>` | Disable a breakpoint without deleting it | disable 1 |
| `continue` | Resume execution until another stop or program termination | continue |
| `next` | Step to the next source line, normally stepping over function calls | next |
| `step` | Step to the next source line, entering called functions when possible | step |
| `print <c_expression>` | Evaluate and display a C expression | print i |
| `condition <number> <c_condition>` | Stop at a breakpoint only when the condition is true | condition 1 i == 5 |
| `condition <number>` | Remove a breakpoint's condition | condition 1 |

Additional prompt commands shown on slide 8: help and apropos word (search for related commands).

**Key distinctions:**

- A breakpoint pauses a program before execution continues at that location.
- A backtrace shows the active function call frames, not a complete history of every call made by the program.
- next steps over calls; step can enter them. This clarifies the simplified description of next on slide 10.
- continue resumes the program instead of executing only one source-level step.
- disable preserves a breakpoint; del removes it.

### 2.4 Example: debugging an array (slides 11–12)

The following intentionally buggy program reads outside an array:

```c
#include <stdio.h>

void printArray(int *arr, int size) {
    for (int i = 0; i <= size; i++) { // BUG
        printf("arr[%d] = %d\n", i, arr[i]);
    }
}

int main(void) {
    int numbers[] = {10, 20, 30, 40, 50};
    int size = sizeof(numbers) / sizeof(numbers[0]);

    printf("Array contents:\n");
    printArray(numbers, size);
    return 0;
}
```

Slide 11 shows an example of its output:

```text
Array contents:
arr[0] = 10
arr[1] = 20
arr[2] = 30
arr[3] = 40
arr[4] = 50
arr[5] = 32766
```

The final value is only an observed example, not a guaranteed result. Accessing arr[5] is undefined behavior.

| Property | Value |
|---|---|
| Array size | 5 |
| Valid indices | 0, 1, 2, 3, 4 |
| Incorrect loop condition | i <= size |
| Correct loop condition | i < size |

**Debugging workflow:**

```bash
gcc -g debug_gdb.c -o debug_gdb
gdb ./debug_gdb
```

Inside GDB (slide 12):

```text
(gdb) break 5
(gdb) run
(gdb) print i
(gdb) print size
(gdb) next
(gdb) continue
```

The breakpoint line refers to the original lecture source file; adjust it if your file has different line numbers. Repeat execution and inspect i and size. When i reaches 5, the program attempts an out-of-bounds read.

An optional conditional breakpoint, using the command from slide 10, is condition 1 i == size (when breakpoint 1 is at the loop body).

**Fix:**

```c
void printArray(int *arr, int size) {
    for (int i = 0; i < size; i++) {
        printf("arr[%d] = %d\n", i, arr[i]);
    }
}
```

Recompile and run. The program should print only the five valid elements.

## 3. Valgrind (slides 14–25)

Valgrind is a suite of tools for debugging and profiling programs on Linux. Profiling means analyzing program performance.

### 3.1 Valgrind tools

| Tool | Purpose |
|---|---|
| Memcheck | Detects memory errors; the default tool |
| Helgrind | Detects thread synchronization errors, such as race conditions |
| Callgrind | Profiles program execution costs and function calls |

The lecture focuses on Memcheck.

### 3.2 Memory problems detected by Memcheck (slide 15)

| Problem | Meaning |
|---|---|
| Memory leak | Allocated heap memory is not released when no longer needed |
| Illegal memory free | free is called with an invalid pointer |
| Illegal read/write | Accessing memory outside valid storage |
| Uninitialized variable | Using a value that has not been initialized |

Memory leaks reduce available memory and can be particularly serious for long-running daemons and servers.

### 3.3 Compile and run Memcheck (slides 16–17)

```bash
gcc -g -o my_program my_program.c

valgrind --tool=memcheck ./my_program
valgrind ./my_program
```

The two Valgrind commands select the same tool because Memcheck is the default.

| Option | Purpose |
|---|---|
| `--tool=memcheck` | Explicitly select Memcheck |
| `--leak-check=full` | Report detailed leak information |
| `--show-leak-kinds=all` | Display all categories of leaks/reachable allocations |
| `--track-origins=yes` | Track where uninitialized values originated |

```bash
valgrind --leak-check=full ./my_program
valgrind --leak-check=full --show-leak-kinds=all ./my_program
valgrind --track-origins=yes ./my_program
```

The slide examples also mention -v for more detail on detected and suppressed errors.

### 3.4 Reading a Valgrind report

The reports on slides 19, 21, 23 and 25 show several important fields:

| Field | Meaning |
|---|---|
| HEAP SUMMARY | Memory use at program exit, allocation/free counts and total allocated bytes |
| in use at exit | Number of bytes and blocks still allocated at termination |
| LEAK SUMMARY | Classification of unreleased memory |
| ERROR SUMMARY | Number of reported errors and contexts |
| Stack trace | Function names and source locations connected to an allocation or error |

The numbers, addresses and source line references in these reports are specific to the example runs.

### 3.5 Memory leaks (slides 18–19)

A memory leak occurs when allocated memory is no longer needed but is not freed.

**Buggy example:**

```c
#include <stdlib.h>
#include <stdio.h>

void leak(void) {
    void *ptr = malloc(100);
    // BUG: missing free(ptr)
}

int main(void) {
    puts("Let's leak 100 bytes");
    leak();
    puts("100 bytes leaked");
    return 0;
}
```

If malloc succeeds, ptr is a local variable that disappears when leak returns, but the heap allocation remains.

```bash
gcc -g -o valgrind_memory_leak valgrind_memory_leak.c
valgrind ./valgrind_memory_leak
valgrind --leak-check=full --show-leak-kinds=all ./valgrind_memory_leak
```

**Important report values from slide 19:**

```text
in use at exit: 100 bytes in 1 blocks
total heap usage: 2 allocs, 1 frees, 1,124 bytes allocated
definitely lost: 100 bytes in 1 blocks
ERROR SUMMARY: 1 errors from 1 contexts
```

The allocation trace identifies malloc, leak and main.

The lecture report includes the following leak categories. These short definitions are explanatory notes for interpreting that report:

| Category | Meaning |
|---|---|
| Definitely lost | No pointer to the block can be found |
| Indirectly lost | Reachable only through other lost blocks |
| Possibly lost | A pointer path exists but includes an interior pointer, so ownership is uncertain |
| Still reachable | A pointer to the block remains at exit; not necessarily a bug |
| Suppressed | Matching reports excluded by suppression rules |

In the lecture example, definitely lost is 100 bytes; all other listed categories are 0 bytes. Extra allocations may come from library operations, so total heap usage is not always equal to the explicit malloc calls in the source.

**Fix:**

```c
void leak(void) {
    void *ptr = malloc(100);
    free(ptr);
}
```

free(NULL) is safe. For code that uses the allocated memory, check malloc succeeded before dereferencing it.

### 3.6 Illegal memory frees (slides 20–21)

An illegal free occurs when an invalid address is passed to free, such as an already freed block, an interior pointer, or a pointer to non-allocated storage.

**Buggy example from the lecture (do not use in real programs):**

```c
#include <stdlib.h>

int main(void) {
    void *ptr = malloc(4);
    free(ptr);
    ptr++;       // BUG: arithmetic after free
    free(ptr);   // BUG: invalid free
    return 0;
}
```

A dangling pointer is a pointer referring to storage whose lifetime has ended. After free, the pointer must not be used to access the old allocation.

Technical clarification: arithmetic on void * is a GNU C extension, not standard ISO C. The example intentionally demonstrates invalid memory operations.

```bash
gcc -g -o valgrind_illegal_free valgrind_illegal_free.c
valgrind ./valgrind_illegal_free
```

**Key report messages (slide 21):**

```text
Invalid free() / delete / delete[] / realloc()
Address ... is 1 bytes inside a block of size 4 free'd
in use at exit: 0 bytes in 0 blocks
total heap usage: 1 allocs, 2 frees, 4 bytes allocated
All heap blocks were freed -- no leaks are possible
ERROR SUMMARY: 1 errors from 1 contexts
```

The report identifies the invalid free, the earlier free, and the original allocation.

**Fix:**

```c
void *ptr = malloc(4);
free(ptr);
ptr = NULL;
```

Free a valid allocated block only once, using its original base pointer. Setting one pointer to NULL does not repair other aliases to the freed block.

### 3.7 Illegal memory read/write (slides 22–23)

This happens when code accesses memory that is not valid for reading or writing. Common examples include out-of-bounds access and dereferencing NULL.

**Buggy example:**

```c
#include <stdlib.h>

int main(void) {
    int *ptr = 0; // Null pointer
    *ptr = 33;    // BUG: invalid write
    return 0;
}
```

```bash
gcc -g -o valgrind_illegal_write valgrind_illegal_write.c
valgrind ./valgrind_illegal_write
```

**Key report messages (slide 23):**

```text
Invalid write of size 4
Address 0x0 is not stack'd, malloc'd or (recently) free'd
Process terminating with default action of signal 11 (SIGSEGV)
Access not within mapped region at address 0x0
ERROR SUMMARY: 1 errors from 1 contexts
Segmentation fault (core dumped)
```

The write size is 4 bytes in the illustrated environment because int is 4 bytes there. A null pointer does not refer to a valid object. Dereferencing it is undefined behavior and can cause a segmentation fault.

The report also displays a generic stack-overflow diagnostic mentioning --main-stacksize; the actual bug in this example is the null-pointer write, not stack overflow.

**Fix (example using a valid object):**

```c
int number = 0;
int *ptr = &number;
*ptr = 33;
```

Now number is 33. If memory is allocated dynamically instead, check allocation success and release it when finished.

### 3.8 Uninitialized variables (slides 24–25)

A local variable that is declared but not initialized may contain an indeterminate value. Using that value can cause unpredictable behavior.

**Buggy example:**

```c
#include <stdio.h>

int main(void) {
    int number;
    if (number == 0) { // BUG: read before initialization
        printf("number is zero");
    }
    return 0;
}
```

```bash
gcc -g -o valgrind_unitialized valgrind_unitialized.c
valgrind ./valgrind_unitialized
valgrind --track-origins=yes ./valgrind_unitialized
```

The commands preserve the filename spelling used in the lecture.

**Key report messages (slide 25):**

```text
Conditional jump or move depends on uninitialised value(s)
Uninitialised value was created by a stack allocation
ERROR SUMMARY: 1 errors from 1 contexts
```

The report identifies where the uninitialized value is used and, with origin tracking, where it was created. The observed text "number is zero" is not a reliable result of the buggy program.

**Fix:**

```c
int number = 0;
if (number == 0) {
    printf("number is zero");
}
```

Initialize variables before reading them. Assign a value appropriate to the program's intended behavior.

## Practical Usage Guide — When to Use / When Not to Use

> Supplementary practical guidance (not a verbatim part of the original slides). Use this section together with the definitions, syntax, examples and common mistakes above.

### Choosing the right debugging tool

| Tool / method | When to use | When not to use / better choice | Practical application |
|---|---|---|---|
| Compiler warnings (-Wall) | Before running; detect common suspicious code | Cannot detect every runtime bug | Catch a format mismatch |
| Logging | Follow important events or values across normal execution | Avoid excessive output or sensitive data; GDB for detailed interactive inspection | Trace a calculation |
| GDB | Pause execution, inspect variables, step and find a crash location | Valgrind Memcheck for systematic detection of many runtime memory errors | Find an off-by-one loop |
| Memcheck | Suspect leaks, invalid memory access, invalid frees or uninitialized data | Not a proof of correctness; use other tests for business logic | Test linked-list cleanup |
| Helgrind | Suspect thread synchronization errors or races | Not the primary choice for ordinary single-threaded logic | Inspect shared thread state |
| Callgrind | Identify costly function calls and execution paths | Fix correctness bugs before focusing on performance | Find a costly algorithm |
| GCC -g | Need source names and line numbers in debugger reports | It does not itself detect or fix bugs | Build a debug executable |

### Choosing GDB commands

| Command | When to use | When not to use / alternative | Practical application |
|---|---|---|---|
| run | Start or restart execution under GDB | continue if already paused and you want to resume | Reproduce a bug |
| quit | Finish debugging | Do not quit if more inspection is required | End session |
| where | Inspect current call stack | Not a full historical execution trace | Locate caller of crashing function |
| up / down | Move among active stack frames | Do not confuse with advancing program execution | Inspect caller arguments |
| list | View relevant source lines | print for actual variable values | Locate loop body |
| break | Pause at a function or source location | Conditional breakpoint for a rare event inside a loop | break 5 |
| info breakpoints | Review breakpoint IDs and states | Not needed to execute a step | Find the ID to change |
| del | Permanently remove a breakpoint | disable if it may be needed again | del 1 |
| enable / disable | Activate / temporarily deactivate a breakpoint | del if permanently unwanted | Reuse a breakpoint |
| continue | Resume normal execution until next stop | next or step for detailed execution | Reach another breakpoint |
| next | Execute a source-level step over calls | step when inspecting the called function | Skip a known library call |
| step | Enter a called function when possible | next if its internal behavior is irrelevant | Enter printArray |
| print | Evaluate an expression in the selected context | Do not treat it as a command that advances execution | print i |
| condition ID expression | Stop only when a condition is true | Unconditional break if every stop matters | condition 1 i == size |
| condition ID | Remove an existing condition | disable/delete if the breakpoint itself should stop being active | condition 1 |
| help / apropos | Learn commands or search by keyword | Not a replacement for inspecting program state | help break |

### Choosing Memcheck options and fixes

| Finding / option | When to use | When not to use / better choice | Practical application |
|---|---|---|---|
| valgrind ./program | First memory-error scan of a test run | Exercise relevant input paths too; one run cannot cover all code | Run a linked-list test |
| --leak-check=full | Need allocation traces for leaks | Not required for a basic scan | Find missing free |
| --show-leak-kinds=all | Inspect every leak category with full leak checking | Still reachable does not automatically mean a leak bug | Review shutdown allocations |
| --track-origins=yes | Find where uninitialized values came from | May slow execution; not necessary for every run | Find an uninitialized local |
| Definitely / indirectly lost | Investigate missing ownership / lost reachable subobjects | Do not fix by ignoring the report | Lost list head and its nodes |
| Possibly lost / still reachable / suppressed | Inspect interior pointers, retained allocations or excluded reports | Do not assume all categories have identical meaning | Review a library allocation |
| Invalid free / dangling pointer | Check allocation ownership and lifetime | Never free twice or free an interior pointer | Correct node deletion |
| Invalid read/write / SIGSEGV | Check bounds, pointer validity and object lifetime | Do not assume every invalid access must crash | Fix arr[size] or NULL access |
| Conditional jump depends on uninitialized value | Initialize or assign data before reading it | Do not merely suppress the warning | Initialize a counter |
| Heap and error summaries | Review both leaked bytes and detected errors | No leaks does not mean no memory errors | Verify a corrected cleanup path |

**Quick choice:** wrong result → reproduce with logs or GDB; crash → GDB backtrace and memory checks; suspected memory issue → Memcheck; race → Helgrind; slow correct program → profiling.

## 4. Takeaways — Final Exam Revision (slide 27)

### 4.1 Logging vs. GDB vs. Valgrind

| Method | Main purpose | Typical use |
|---|---|---|
| Logging | Report program state | Print values and execution events |
| GDB | Interactive execution debugging | Breakpoints, variables, stepping, backtrace |
| Valgrind Memcheck | Detect runtime memory errors | Leaks, invalid frees/accesses, uninitialized values |
| Valgrind Helgrind | Detect synchronization errors | Race conditions |
| Valgrind Callgrind | Profile execution | Analyze performance costs |

### 4.2 Essential commands

```bash
gcc -g program.c -o program
gdb ./program
valgrind ./program
valgrind --leak-check=full --show-leak-kinds=all ./program
valgrind --track-origins=yes ./program
```

| Symptom / report | Likely problem | Fix |
|---|---|---|
| Extra array element | Off-by-one loop error | Use valid indices; i < size |
| Definitely lost | Memory leak | Release allocated memory |
| Invalid free() | Invalid or repeated free | Free only a valid base pointer once |
| Invalid read/write | Invalid memory access | Check pointers, bounds and lifetime |
| SIGSEGV | Invalid memory access in the illustrated example | Correct the memory access |
| Conditional jump depends on uninitialised value | Uninitialized data used in a condition | Initialize before use |

Practical clarification: "no leaks are possible" does not mean the program has no memory errors. Slide 21 shows an invalid free even though no heap blocks remain allocated at exit. Check both the heap and error summaries. An ERROR SUMMARY of 0 means Memcheck did not report errors in that run; it does not prove that all possible executions are correct.

### Quick exam checks

1. What is debugging? **Finding and fixing software defects.**
2. What does GCC -g do? **Adds debugging information.**
3. Which GDB command starts execution? **run.**
4. Which command prints a backtrace? **where.**
5. What is the difference between next and step? **next steps over calls; step can enter calls.**
6. Which command shows existing breakpoints? **info breakpoints.**
7. For an array of 5 elements, is index 5 valid? **No; valid indices are 0–4.**
8. Which Valgrind tool is used by default? **Memcheck.**
9. Which tool detects synchronization errors? **Helgrind.**
10. Which tool profiles execution costs? **Callgrind.**
11. Which option provides detailed memory leak information? **--leak-check=full.**
12. Which option tracks the origin of uninitialized values? **--track-origins=yes.**
13. What happens if 100 allocated bytes are lost without being freed? **A memory leak.**
14. What is a dangling pointer? **A pointer to storage whose lifetime has ended.**
15. What does *ptr = 33 do when ptr is NULL? **Undefined behavior; possible segmentation fault.**

**Source:** Boni García, Universidad Carlos III de Madrid, *Systems Architecture — Debugging tools for C programs*, 2025/2026, SA_07-debugging-tools_v1.pdf, slides 1–27. These notes follow the four main sections on slides 2 and 26. Slide 13 contains a stray Linked lists entry, but the lecture has no linked-list section; that topic belongs to Lecture 6. Technical clarifications, example fixes and exam questions are added for revision, not presented as verbatim slide content. Code examples and report excerpts are adapted from the lecture; outputs are illustrative, not newly executed tests. Original slides display CC BY-NC-SA.

**References listed in the lecture:** [GDB](https://www.sourceware.org/gdb/) · [Valgrind](https://valgrind.org/) · [Memcheck manual](https://www.valgrind.org/docs/manual/mc-manual.html).
