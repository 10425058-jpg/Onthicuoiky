# Lecture 6: Dynamic Memory

> Final exam revision notes — C Programming  
> Based on Boni García, *Systems Architecture: 6. Dynamic memory in C*, UC3M, 2025/2026 (slides 1–52).

## 1. Introduction (slide 3)

A **process** is a program in execution. Its data is managed through variables and stored in memory (RAM).

**Memory management** consists of:
- Allocation: reserving memory.
- Deallocation: releasing memory when no longer needed.

| Automatic memory management | Explicit dynamic memory management |
|---|---|
| Java, Python | C |
| Memory is managed by the runtime, including garbage collection | Programmer explicitly allocates and releases dynamic memory |
| Garbage collector releases unused objects | malloc, calloc, realloc, free |

Dynamic memory allows structures such as linked lists and trees to grow or shrink during runtime.

## 2. Memory Layout in C (slides 5–9)

### 2.1 Memory segments

The diagram on slide 5 illustrates a typical process memory layout.

```text
Low addresses
+-------------------+
| Text / Code       | Machine instructions
| Read-only data    | Constants, string literals
| Initialized data  | Initialized globals/statics
| BSS               | Zero-initialized globals/statics
| Heap              | Dynamic memory
|        ↓          |
|                   |
|        ↑          |
| Stack             | Local variables and arguments
+-------------------+
High addresses
```

| Segment | Purpose | Example |
|---|---|---|
| Text (code) | Executable machine code | Function instructions |
| rodata | Read-only data | String literal "Hello world" |
| data | Initialized global and static variables | int global1 = 10; |
| BSS | Global and static variables without explicit initialization | int global2; |
| Stack | Local variables and function arguments | int x = 5; inside a function |
| Heap | Dynamically allocated memory | malloc(sizeof(int)) |

BSS means *Block Started by Symbol*. Uninitialized global/static arithmetic objects have initial value zero.

### 2.2 Example (slide 6)

```c
#include <stdio.h>

int global1 = 10; // data
int global2;      // BSS

int main(void) {
    const int number = 5;
    static int min;       // BSS
    static int max = 20;  // data

    char *msg1 = "Hello world"; // literal, typically rodata
    char msg2[] = "Hello world"; // writable local array

    msg2[0] = 'h';
    printf("%s\n", msg2);
    return 0;
}
```

Output: hello world

Attempting to modify msg1[0] has undefined behavior and may cause a segmentation fault.

**Technical clarification:** the diagram describes common implementations, not required C memory segments. A local const int is not guaranteed to be stored in rodata. A local pointer to a literal and the literal itself are separate objects. Explicitly zero-initialized globals/statics may also be placed in BSS.

### 2.3 Stack

- Stores local variables and function arguments in the lecture's model.
- Uses LIFO (Last In, First Out).
- Push adds the newest item; pop removes the newest item.
- Automatic local objects normally disappear when their block/function ends.
- Stack space is limited; excessive use may cause stack overflow.
- On Linux, check the stack limit with `ulimit -s`.

### 2.4 Heap

- A pool of memory used for dynamic allocation.
- Separate allocations need not be adjacent; each successful allocation provides a contiguous block.
- Accessed through pointers.
- Programmer uses malloc, calloc, realloc and free.
- Allocated memory remains available after the allocating function returns, until released.
- Data can be accessed by any function that has a valid pointer to it.
- Forgetting to release memory causes memory leaks.

### 2.5 Stack vs. Heap (slide 9)

| Property | Stack | Heap |
|---|---|---|
| Structure | LIFO | Free store |
| Allocation | Automatic | Explicit |
| Deallocation | Automatic | Explicit using free |
| Access | Local variables within scope | Through valid pointers |
| Size limit | OS-dependent, usually smaller | Usually larger, limited by available resources |
| Resize | Existing array size is fixed | Allocated block can be resized with realloc |
| Speed | Allocation generally faster | Allocation generally slower |
| Common problem | Stack overflow | Memory leak |

**Technical clarification:** heap lifetime is not the same as global scope. Heap size is not unlimited; allocation can fail. Stack allocation can also have runtime-determined sizes on implementations supporting variable-length arrays. The speed comparison is a general allocation-cost comparison, not a guarantee about reading individual bytes.

## 3. Dynamic Memory Functions (slides 11–34)

Dynamic memory functions malloc, calloc, realloc and free are declared in `<stdlib.h>`. strdup is declared in `<string.h>` where supported.

### 3.1 Overview

| Function prototype | Purpose | Initialization / result |
|---|---|---|
| void *malloc(size_t size); | Allocate size bytes | Uninitialized contents; pointer or NULL |
| void *calloc(size_t nitems, size_t size); | Allocate space for nitems elements of size bytes each | All bytes zero; pointer or NULL |
| void *realloc(void *ptr, size_t size); | Resize previously allocated memory | Preserves existing bytes up to smaller size; pointer or NULL on failure for nonzero size |
| void free(void *ptr); | Release allocated memory | No return value |
| char *strdup(const char *s); | Allocate and duplicate a string | Copy including null terminator; pointer or NULL |

### 3.2 malloc() — memory allocation (slides 12–15)

Allocates a contiguous block of size bytes and returns a generic pointer (void *) to its beginning, or NULL if allocation fails.

```c
int *ptr = (int *)malloc(sizeof(int));
```

The slide uses a cast to convert void * into int *. In C the cast is optional.

Allocate a dynamic array of five integers:

```c
#define SIZE 5
int *ptr = malloc(SIZE * sizeof(int));

if (ptr == NULL) {
    fputs("Dynamic memory cannot be allocated\n", stderr);
    exit(1);
}
```

If sizeof(int) is 4 bytes, the allocation is 20 bytes. Contents are not initialized: assign values before reading them.

The pointer is a local variable; the allocated block is on the heap. The slide 14–15 examples deliberately omit free to demonstrate the memory leak problem.

### 3.3 free() — deallocation (slides 16–18)

```c
void free(void *ptr);
```

Release memory previously allocated by malloc, calloc or realloc once it is no longer needed.

**Dynamic array example:**

```c
#include <stdio.h>
#include <stdlib.h>
#define SIZE 5

int main(void) {
    int *ptr = malloc(SIZE * sizeof(int));
    if (ptr == NULL)
        return EXIT_FAILURE;

    for (int i = 0; i < SIZE; i++)
        *(ptr + i) = i; // same as ptr[i] = i

    for (int i = 0; i < SIZE; i++)
        printf("The address %p contains %d\n",
               (void *)(ptr + i), *(ptr + i));

    free(ptr);
    return 0;
}
```

Contents printed: 0, 1, 2, 3, 4. Addresses are consecutive element addresses (typically 4 bytes apart for int).

```text
Stack: ptr ────────> Heap: [0][1][2][3][4]
free(ptr): releases the allocated block.
```

**Dynamic structure example (slide 18):**

```c
struct cell {
    int a;
    int b;
};

struct cell *ptr = malloc(sizeof(struct cell));
if (ptr == NULL)
    return EXIT_FAILURE;

ptr->a = 10;
ptr->b = 20;
printf("%p contains %d and then %d\n",
       (void *)ptr, ptr->a, ptr->b);
free(ptr);
```

Output values: 10 and 20.

**Safety clarification:** free(NULL) is safe. Do not free stack objects, interior pointers, or a block twice. Do not access memory after freeing it. Setting a pointer to NULL after free can help avoid accidental reuse, but does not update other aliases.

### 3.4 calloc() — zero-initialized allocation (slides 19–21)

```c
void *calloc(size_t nitems, size_t size);
```

Allocates space for nitems elements, each size bytes, and initializes all allocated bytes to zero.

```c
#define SIZE 5
int *ptr = calloc(SIZE, sizeof(int));
if (ptr == NULL)
    return EXIT_FAILURE;

// Initial integer values: 0 0 0 0 0
for (int i = 0; i < SIZE; i++)
    ptr[i] = i;

// Final values: 0 1 2 3 4
free(ptr);
```

| malloc | calloc |
|---|---|
| One argument: total bytes | Two arguments: number of elements and bytes per element |
| Does not initialize memory | Initializes allocated bytes to zero |
| malloc(5 * sizeof(int)) | calloc(5, sizeof(int)) |
| Often less initialization work | May require additional initialization work |

**Technical clarification:** both allocate a single contiguous block. calloc is not necessarily slower than malloc, and zero bits do not guarantee a null pointer representation or floating-point zero on every C implementation.

### 3.5 realloc() — resizing memory (slides 22–27)

```c
void *realloc(void *ptr, size_t size);
```

Changes the size of an existing allocated block. The block may grow or shrink.

When relocation is required, realloc allocates a new block, preserves existing contents up to the smaller of the old/new sizes, releases the old block and returns the new address (as illustrated on slides 25–26). It may also resize in place. New bytes when growing are uninitialized.

**Example: grow an array from 5 to 10 integers.**

```c
#include <stdio.h>
#include <stdlib.h>
#define SIZE_1 5
#define SIZE_2 10

void fill_array(int *array, int init, int end) {
    for (int i = init; i < end; i++)
        array[i] = i;
}

void display_array(int *array, int init, int end) {
    for (int i = init; i < end; i++)
        printf("array[%d]=%d\n", i, array[i]);
    printf("\n");
}

int main(void) {
    int *ptr = calloc(SIZE_1, sizeof(int));
    if (ptr == NULL)
        return EXIT_FAILURE;

    printf("Before: %p\n", (void *)ptr);
    fill_array(ptr, 0, SIZE_1);
    display_array(ptr, 0, SIZE_1);

    int *tmp = realloc(ptr, SIZE_2 * sizeof(int));
    if (tmp == NULL) {
        free(ptr);
        return EXIT_FAILURE;
    }
    ptr = tmp;

    printf("After: %p\n", (void *)ptr);
    fill_array(ptr, SIZE_1, SIZE_2);
    display_array(ptr, 0, SIZE_2);

    free(ptr);
    return 0;
}
```

```text
1. calloc:      [0][0][0][0][0]
2. fill:        [0][1][2][3][4]
3. realloc:     [0][1][2][3][4][?][?][?][?][?]
4. fill new:    [0][1][2][3][4][5][6][7][8][9]
5. free:        memory released
```

The old and new addresses may differ.

**Safety clarification:** the lecture assigns realloc directly to ptr. Prefer a temporary pointer as above, because a failed realloc with nonzero size leaves the original allocation intact. Overwriting ptr with NULL could lose its address and cause a leak. After a successful realloc, use only the returned pointer and refresh any aliases. Avoid zero-size allocation/reallocation edge cases.

### 3.6 Out-of-scope allocation (slides 28–32)

Goal: allocate memory in one function and use it in another.

**Incorrect solution — passing a pointer by value:**

```c
void allocate(int *ptr) {
    ptr = malloc(sizeof(int));
}

// Inside main:
int *ptr = NULL;
allocate(ptr);
// ptr is still NULL; do NOT dereference it.
```

The function changes only its local pointer copy. Its allocation may be leaked. The caller's pointer is not updated. Slide 29 also leaves the caller's pointer uninitialized, making the original example unsafe.

**Correct solution 1 — double pointer:**

```c
void allocate(int **ptr) {
    *ptr = malloc(sizeof(int));
}

// Inside main:
int *ptr = NULL;
allocate(&ptr);
if (ptr == NULL)
    return EXIT_FAILURE;

*ptr = 42;
printf("*ptr=%d\n", *ptr);
free(ptr);
```

```text
allocate: int **ptr ──> main: int *ptr ──> Heap: [42]
```

The double pointer gives the function access to the caller's pointer variable (slide 31).

**Correct solution 2 — return the allocated pointer:**

```c
int *allocate(void) {
    return malloc(sizeof(int));
}

// Inside main:
int *ptr = allocate();
if (ptr == NULL)
    return EXIT_FAILURE;

*ptr = 42;
printf("*ptr=%d\n", *ptr);
free(ptr);
```

Both correct examples print *ptr=42. Heap memory survives the return of allocate; the caller must release it.

### 3.7 strdup() — string duplicate (slides 33–34)

```c
char *strdup(const char *s);
```

Allocates memory for a copy of a string, including the terminating '\0'. Returns a pointer to the copy or NULL if allocation fails.

```c
char original[] = "Hello world";
char *copy = strdup(original);

if (copy == NULL) {
    fputs("Memory allocation failed\n", stderr);
    exit(1);
}

printf("Original: %s\n", original);
printf("Copy: %s\n", copy);
free(copy);
```

Output:

```text
Original: Hello world
Copy: Hello world
```

The original local array and the allocated copy are separate objects (slide 34). "Hello world" needs 12 bytes including '\0'. Free the copy, not the local array.

**Portability clarification:** strdup is available in POSIX and standardized in C23; it is not part of older ISO C editions. A suitable toolchain/feature declaration may be needed.

## 4. Linked Lists (slides 36–50)

A linked list is a sequence of nodes connected using pointers. Nodes do not need to be stored next to one another.

### 4.1 Types of linked lists (slide 36)

| Singly linked list | Doubly linked list |
|---|---|
| Each node has data and next | Each node has prev, data and next |
| Traversal follows next | Traversal can move forward and backward |
| Last node's next is NULL | First node's prev and last node's next are NULL |

```text
Singly:
head -> [data|next] -> [data|next] -> NULL

Doubly:
NULL <- [prev|data|next] <-> [prev|data|next] -> NULL
        ^
        head
```

### 4.2 Node structure and empty list (slide 37)

```c
typedef struct Node {
    int data;
    struct Node *next;
} Node;
```

- data stores the integer value.
- next stores the address of the following node.
- head points to the first node.

```c
Node *head = NULL;
```

NULL means the list is empty.

### 4.3 Create a node (slides 38–39)

```c
Node *create_node(int data) {
    Node *node = malloc(sizeof(Node));
    if (node == NULL)
        return NULL;

    node->data = data;
    node->next = NULL;
    return node;
}
```

`Node *node_6 = create_node(6);` creates a node on the heap. Check that node_6 is not NULL before using it. The allocation remains valid after create_node returns.

### 4.4 Insert at the beginning: push() (slides 40–45)

```c
void push(Node **head_ref, Node *new_node) {
    new_node->next = *head_ref;
    *head_ref = new_node;
}
```

The function assumes a valid head_ref and a successfully allocated new node that is not already in the list.

Steps:
1. Connect the new node to the previous first node.
2. Update the original head to point to the new node.

```text
Initial:  head -> NULL
Push 6:   head -> [6] -> NULL
Push 7:   head -> [7] -> [6] -> NULL
```

```c
Node *head = NULL;
Node *node_6 = create_node(6);
if (node_6 != NULL)
    push(&head, node_6);

Node *node_7 = create_node(7);
if (node_7 != NULL)
    push(&head, node_7);
```

A double pointer (Node **) is needed to change the caller's head. The diagrams on slides 41–45 show this connection and the new head after each insertion.

### 4.5 Traverse and print: print_list() (slide 43)

```c
void print_list(Node *head) {
    while (head != NULL) {
        printf(" %d", head->data);
        head = head->next;
    }
    printf("\n");
}
```

The function advances its local copy of head. It does not change the caller's head.

After pushing 6 and then 7, the output is 7 6.

### 4.6 Delete a node by value: delete_node() (slides 46–48)

Three cases:
- The matching node is the first node: update head.
- The matching node occurs later: reconnect the previous node to the following node.
- The value is not found: do nothing.

```c
void delete_node(Node **head_ref, int key) {
    Node *tmp = *head_ref;
    Node *prev = NULL;

    if (tmp != NULL && tmp->data == key) {
        *head_ref = tmp->next;
        free(tmp);
        return;
    }

    while (tmp != NULL && tmp->data != key) {
        prev = tmp;
        tmp = tmp->next;
    }

    if (tmp == NULL)
        return;

    prev->next = tmp->next;
    free(tmp);
}
```

tmp points to the current node. prev points to the previous node.

```text
Before: head -> [1] -> [7] -> [6] -> NULL
Delete 7:
  prev = node 1
  tmp  = node 7
  prev->next = tmp->next
  free(tmp)
After:  head -> [1] -> [6] -> NULL
```

This removes the first matching node. Reconnect the list before releasing memory. The example follows the intended deletion logic of slides 46–48; the intermediate diagram's next fields are schematic.

### 4.7 Insert at the end: append() (slide 49)

```c
void append(Node **head_ref, Node *new_node) {
    if (*head_ref == NULL) {
        *head_ref = new_node;
        return;
    }

    Node *last = *head_ref;
    while (last->next != NULL)
        last = last->next;

    last->next = new_node;
}
```

Assumes new_node is valid, detached, and has next == NULL (as produced by create_node).

```text
Before: head -> [7] -> [6] -> NULL
Append 9:
After:  head -> [7] -> [6] -> [9] -> NULL
```

When the list is empty, the new node becomes head.

### 4.8 Insert after a node: insert_after() (slide 49)

```c
void insert_after(Node *prev_node, Node *new_node) {
    if (prev_node == NULL) {
        printf("The previous node cannot be NULL\n");
        return;
    }

    new_node->next = prev_node->next;
    prev_node->next = new_node;
}
```

Assumes new_node is a valid detached node. If insertion is rejected, the caller still owns the new node and must release or reuse it.

```text
Before: head -> [7] -> [6] -> NULL
Insert 8 after 7:
After:  head -> [7] -> [8] -> [6] -> NULL
```

Order matters: save the old next link before changing prev_node->next.

### 4.9 Clear the list: clear_list() (slide 50)

Release every allocated node before the program ends.

```c
void clear_list(Node **head_ref) {
    Node *current = *head_ref;
    Node *next;

    while (current != NULL) {
        next = current->next;
        free(current);
        current = next;
    }

    *head_ref = NULL;
}
```

Save next before freeing current, because reading current->next after free is invalid. At the end, head == NULL and all nodes have been released.

### 4.10 Operation summary

| Function | Purpose | Parameter needed |
|---|---|---|
| create_node | Allocate and initialize node | int data |
| push | Insert at beginning | Node **head_ref, Node *new_node |
| print_list | Traverse and display | Node *head |
| delete_node | Delete first node matching a value | Node **head_ref, int key |
| append | Insert at end | Node **head_ref, Node *new_node |
| insert_after | Insert after a given node | Node *prev_node, Node *new_node |
| clear_list | Free all nodes and reset head | Node **head_ref |

Additional exam aid (derived from the algorithms): push and insert_after given a valid previous node take O(1); append without a tail pointer, traversal, deletion by value and clearing take O(n) time in the worst case.

## Practical Usage Guide — When to Use / When Not to Use

> Supplementary practical guidance (not a verbatim part of the original slides). Use this section together with the definitions, syntax, examples and common mistakes above.

### Choosing storage and allocation methods

| Concept | When to use | When not to use / better choice | Practical application |
|---|---|---|---|
| Text segment | Understand where program instructions typically reside | Not writable application data storage | Explain a process memory map |
| Rodata | Understand typical storage of string literals/read-only data | Do not modify a literal; exact placement is implementation-dependent | Fixed error messages |
| Initialized data / BSS | Understand static-duration objects with explicit / default initialization | Do not use globals only to avoid passing parameters | Global settings, static counter |
| Stack / automatic local | Small temporary objects whose lifetime is limited to a block | Use dynamic allocation for large or changing data that must survive the block | Local counter, small temporary array |
| Heap / allocated storage | Runtime-sized objects or data with a longer controlled lifetime | Prefer local storage if it is enough; heap ownership must be managed | Dynamic records |
| malloc | Allocate bytes when you will initialize them yourself | calloc for zeroed bytes; avoid if automatic storage suffices | Array of n scores |
| calloc | Allocate an array with all bytes initially zero | malloc if you will immediately initialize all bytes; zero bits are not a universal null pointer or floating-zero representation | Integer counters |
| realloc | Resize an existing allocated block | Do not pass stack storage; use a temporary pointer to handle failure | Grow a dynamic array |
| free | Release a valid allocation once it is no longer needed | Never free local storage, an interior pointer or an already freed block | Release an array or node |
| strdup | Allocate an independent copy of a string | Use a literal or local array if no owned copy is needed; check support | Store a person's name |
| Double-pointer allocation | A function must change the caller's pointer | A returned pointer is often simpler for a single allocation | allocate(&ptr) |
| Return allocated pointer | Return one newly allocated object to the caller | Never return the address of an ordinary local object | create_node() |
| Pointer checks / ownership | Before dereferencing allocated storage, and when transferring responsibility | Do not assume non-NULL pointers are always valid; keep track of aliases | Clean up on failure |
| Allocation size | Use element count and sizeof(element), checking overflow when sizes come from input | Do not allocate sizeof(pointer) for the entire pointed-to object | n * sizeof *ptr |

**Quick choice:** small temporary data → local object; runtime-sized data → malloc/calloc; changing capacity → realloc; release owned memory → free. malloc and calloc both provide contiguous blocks; calloc zeros the bytes. Do not assume one is always faster.

### Choosing linked-list operations

| Concept / operation | When to use | When not to use / better choice | Practical application |
|---|---|---|---|
| Array / dynamic array | Frequent indexed access, compact storage and traversal | Linked list if insertions at known nodes dominate and random indexing is not needed | Scores by index |
| Singly linked list | Dynamic sequence with forward traversal and efficient insertion at a known position | Array for frequent random access | Stack of tasks |
| Doubly linked list | Traverse both ways or remove a known node using its previous link | Singly linked list if backward links are unnecessary | Previous/next navigation |
| Node / head = NULL | Represent data and links; initialize an empty list | Do not dereference an empty head | Start a task list |
| create_node | Allocate and initialize a new independent node | Do not link a failed allocation | New task |
| push | Insert at the beginning in O(1) | append if insertion order must be preserved | Stack / most recent item first |
| append | Insert at the end | push if order does not matter; a maintained tail can avoid repeated traversal | Queue-like insertion |
| insert_after | Insert after a known existing node in O(1) | Validate the predecessor; locating it can take O(n) | Insert a task after a selected one |
| print_list / traversal | Visit nodes in order until NULL | Not for direct access by index; avoid cycles unless intentionally supported | Display all tasks |
| delete_node | Find and remove the first matching value | Handle missing keys and duplicates deliberately; never use freed nodes | Remove completed task |
| clear_list | Release every node when the list is no longer needed | Save next before freeing current; do not leave head pointing to freed storage | Reset or exit |
| Node **head_ref | Change the original head inside a list function | Node * is enough for read-only traversal or changing an existing node's fields | push(&head, node) |

**Selection example:** use a dynamic array for an indexed grade book and a linked list for a growing sequence of jobs where insertion/removal is mainly at the head or a known node. A linked list is not automatically faster than an array.

## 5. Takeaways — Final Exam Revision (slide 52)

| Topic | Must remember |
|---|---|
| Memory management | Allocation and deallocation |
| Memory layout | Four broad groups: code, data (rodata/data/BSS), stack, heap |
| Stack | LIFO; automatic local storage |
| Heap | Dynamic storage; accessed via pointers |
| malloc | Allocate bytes without initialization |
| calloc | Allocate elements and zero all bytes |
| realloc | Resize allocated memory; may move block |
| free | Release memory when no longer needed |
| Out-of-scope allocation | Use double pointer or return allocated pointer |
| strdup | Allocate a separate string copy; free it |
| Linked list | Nodes connected using pointers |
| head | First node; NULL means empty list |
| Insertion | Beginning, end or after a given node |
| Deletion | Update links, then free matching node |
| Clear list | Save next, free current, finally reset head |

### Quick exam checks

1. Where is dynamically allocated memory stored? Heap.
2. What does LIFO mean? Last In, First Out.
3. What is the difference between malloc and calloc? calloc zero-initializes bytes; malloc does not.
4. What does malloc return on failure? NULL.
5. If sizeof(int) is 4, how much memory does malloc(5 * sizeof(int)) request? 20 bytes.
6. Can realloc change the address? Yes.
7. Does realloc initialize newly added bytes? No.
8. Why does allocate(int *ptr) fail to update the caller's pointer? It receives a copy.
9. What are the two correct ways to allocate for a caller? Pass a double pointer or return the allocated pointer.
10. What does pushing 6, then 7 produce? 7 -> 6 -> NULL.
11. Why does push need Node **head_ref? To change the original head pointer.
12. Why save next before free(current)? To avoid accessing released memory.
13. What is head after clear_list? NULL.
14. What happens if allocated memory is never released while no longer needed? Memory leak.

**Source coverage note:** the main contents on slides 2, 35 and 51 contain five sections. Slide 10 additionally lists "Memory management problems" and "Valgrind", but the supplied 52-page PDF has no separate teaching sections for these topics. Memory leaks and stack overflow are covered where the source discusses them; no external Valgrind tutorial has been added.

**Source:** Boni García, Universidad Carlos III de Madrid, *Systems Architecture — Dynamic memory in C*, 2025/2026, SA_06-dynamic-memory_v1.pdf, slides 1–52. Summarized with labeled technical clarifications and basic examples. Original slides display CC BY-NC-SA. [Lecture code examples](https://github.com/bonigarcia/c-programming).

Code fragments assume the appropriate headers and surrounding function unless shown as complete programs. Allocation checks and safe realloc handling have been added to the source examples where needed.
