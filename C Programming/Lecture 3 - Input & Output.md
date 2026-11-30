# Lecture 3: Input & Output

> Final exam revision notes — C Programming  
> Based on Boni García, *Systems Architecture: 3. Input/Output in C*, UC3M, 2025/2026 (36 slides).

## 1. Introduction (slides 3–4)

**Input (I):** data transferred from a source into a program.  
**Output (O):** data transferred from a program to a target.

Sources and targets can be files or devices (keyboard, screen, printer). In the Unix-like model used in the lecture, devices are treated like files.

### 1.1 Standard streams

| Stream | Name | Default device | Purpose |
|---|---|---|---|
| Standard input | `stdin` | Keyboard | Read user input |
| Standard output | `stdout` | Screen | Display normal output |
| Standard error | `stderr` | Screen | Display error messages |

```text
Keyboard ── stdin ──> C program ── stdout ──> Screen
                         │
                         └─────── stderr ──> Screen
```

The standard I/O functions are declared in the header `<stdio.h>`. The three names are C stream handles (FILE pointers); on POSIX their corresponding numeric file descriptors are 0, 1 and 2, respectively.

## 2. Basic I/O Functions (slides 6–12)

### 2.1 Standard output: printf()

Writes formatted text to stdout.

```c
int printf(const char *format, ...);
```

- Variadic function: one required format string and optional arguments.
- Format specifiers begin with %. Arguments replace the specifiers in order.
- Returns the number of characters printed on success; a negative value on output error.

```c
char text[] = "Hello world";
printf("%s\n", text);          // Hello world
printf("Age: %d\n", 20);       // Age: 20
```

### 2.2 Standard input: scanf()

Reads formatted input from stdin.

```c
int scanf(const char *format, ...);
```

The extra arguments must be pointers to the objects where input will be stored.

```c
int i;
char str[40];
scanf("%d", &i);       // address of integer
scanf("%39s", str);    // array converts to pointer to first character
```

C passes arguments by value, including pointers. Passing an address allows scanf to modify the caller's object (called "passed by reference" in the lecture).

| Specifier | printf output | scanf destination |
|---|---|---|
| %d | Signed decimal integer | int * |
| %i | Signed decimal integer | int * (detects numeric base) |
| %u | Unsigned integer | unsigned int * |
| %c | Character | char * |
| %s | String | char array / char * |
| %f | Floating-point value | float * |
| %lf | Floating-point value | double * |

**Reading a word vs. a line:**

```c
char str[40];
if (scanf("%39s", str) == 1)
    printf("You entered: %s\n", str);
```

Input: hello world → Output: You entered: hello

%s stops at whitespace; it does not read a complete line with spaces. The width 39 leaves room for the null terminator in a 40-byte buffer. Use fgets or getline for lines.

**Multiple inputs:**

```c
char str[40];
int i;
if (scanf("%39s %d", str, &i) == 2)
    printf("You entered: %s %d\n", str, i);
```

Input: hello 100 → Output: You entered: hello 100

### 2.3 Return value and EOF

| Result | Meaning |
|---|---|
| Positive integer | Number of input items successfully assigned |
| 0 | Matching failure before any assignment (e.g. letters instead of integer) |
| EOF | Input failure before the first conversion is completed |

EOF means End Of File. It is a negative integer macro in stdio.h, not a C keyword. On a Unix-like terminal, Ctrl+D on an empty input line can signal end of input.

```c
int i;
int res = scanf("%d", &i);
if (res == EOF)
    puts("You sent EOF or input failed");
else if (res == 1)
    printf("You entered: %d\n", i);
else
    puts("Invalid integer");
```

Always check the return value before using the variable.

## 3. Other I/O Functions (slides 14–25)

### 3.1 Characters: getchar() and putchar() (slide 14)

| Prototype | Purpose | Return |
|---|---|---|
| int getchar(void); | Read one character from stdin | Character as int, or EOF |
| int putchar(int c); | Write one character to stdout | Written character as int, or EOF on failure |

```c
int ch = getchar();
if (ch != EOF) {
    printf("You entered: ");
    putchar(ch);
}
```

Input: hello → Output: You entered: h

Only one character is read. Keep the result in int, not char, so EOF can be detected.

### 3.2 Lines: gets() and puts() (slide 15)

| Prototype | Purpose |
|---|---|
| char *gets(char *str); | Historical function: reads a line from stdin, discards newline |
| int puts(const char *str); | Writes a string followed by a newline to stdout |

**Never use gets:** it cannot limit how much data enters the buffer, causing buffer overflow. It was removed from the C standard in C11. Use fgets instead.

puts("Hello world"); prints Hello world followed by a newline.

### 3.3 Lines: fgets() (slide 16)

```c
char *fgets(char *str, int n, FILE *stream);
```

- Reads text from the specified stream into str.
- Stops after n − 1 characters, a newline, or EOF, whichever occurs first.
- Keeps the newline if it was read, then adds '\0'.
- Returns str on success; NULL on error or EOF before reading any characters.

```c
#define MAX 80
char str[MAX];

printf("Enter a string: ");
if (fgets(str, MAX, stdin) != NULL)
    printf("You entered: %s", str);
```

Input: Hello world! → reads the whole line if it fits. A long line may require multiple reads. Using puts after fgets can produce an extra newline because both may add/print one.

### 3.4 Lines: getline() (slides 17–18)

Reads an entire line, allocating or resizing a buffer when needed.

```c
ssize_t getline(char **lineptr, size_t *n, FILE *stream);
```

| Parameter | Meaning |
|---|---|
| lineptr | Address of a char pointer (double pointer) so the function can update it |
| n | Address of the buffer capacity |
| stream | Source stream, e.g. stdin |

Returns the number of bytes read, including the newline if present but excluding '\0', or -1 on failure/EOF.

```c
#define _POSIX_C_SOURCE 200809L
#include <stdio.h>
#include <stdlib.h>
#include <sys/types.h>

int main(void) {
    char *line = NULL;
    size_t len = 0;
    ssize_t read = getline(&line, &len, stdin);

    if (read >= 0)
        printf("Read %zd characters (%zu bytes of capacity): %s",
               read, len, line);
    free(line);
    return 0;
}
```

Input: hello + Enter → 6 bytes read (5 letters + newline). Buffer capacity may be larger than the text length.

getline is a POSIX function, not ISO C; it may not be available on Windows toolchains. Use a NULL pointer initially or a dynamically allocated buffer that can be resized. Do not pass a stack array as the initial buffer (unlike the unsafe example on slide 17). Dynamic memory is covered in Unit 6.

### 3.5 Lines: scanf() with scanset (slide 19)

```c
char buffer[80];
if (scanf("%79[^\n]", buffer) == 1)
    printf("You entered: %s\n", buffer);
```

Input: hi there → Output: You entered: hi there

- %[^\n] matches characters other than newline, including spaces.
- This is a scanf scanset, a pattern syntax similar in idea to a regular expression (regex), not a full regex engine.
- Width 79 prevents overflow of buffer[80].
- Newline remains unread; an empty line produces a matching failure.
- fgets is usually simpler for complete lines.

### 3.6 Writing strings: sprintf() (slide 20)

```c
int sprintf(char *str, const char *format, ...);
```

Like printf, but formatted output goes into a string instead of stdout. Returns the number of characters written, excluding '\0', on success.

```c
int n = 20;
char str[80];
sprintf(str, "You are %d years old", n);
puts(str);
```

Output: You are 20 years old

sprintf has no buffer size limit. Prefer snprintf to prevent overflow:

```c
snprintf(str, sizeof(str), "You are %d years old", n);
```

snprintf writes at most the specified capacity including the terminator (when capacity is nonzero); its return value is the length that would have been written, excluding '\0', or negative on error.

### 3.7 Input buffer and character loop (slides 21–23)

A terminal may store several characters in the input buffer when the user presses Enter.

```text
User types: hello + Enter
Buffer: [h][e][l][l][o][\n]
scanf("%c", &ch) reads h.
Remaining: [e][l][l][o][\n]
```

Repeated scanf("%c", &ch) or getchar() reads the remaining characters immediately, including newline. This explains the repeated prompts in the lecture example.

The lecture uses an infinite loop (for (;;) ), break to exit, and tolower from <ctype.h> to recognize q or Q.

**Solution:** read a line, remove the trailing newline, then inspect its first character.

```c
#include <stdio.h>
#include <ctype.h>
#include <string.h>

int main(void) {
    char input[80];

    for (;;) {
        printf("Insert character (q to exit): ");
        if (fgets(input, sizeof(input), stdin) == NULL)
            break;

        input[strcspn(input, "\n")] = '\0';
        printf("You entered: %s (%zu characters)\n",
               input, strlen(input));

        if (strlen(input) == 1 &&
            tolower((unsigned char)input[0]) == 'q') {
            puts("Goodbye!");
            break;
        }
    }
    return 0;
}
```

The check strlen(input) == 1 means only the exact input q or Q exits. The newline-removal method above is safe even when no newline was read (unlike blindly deleting the last character). If the input exceeds the buffer, remaining characters still need to be handled.

### 3.8 Numeric menu and invalid input (slides 24–25)

Problem: scanf("%i", &i) fails when input is hello. It leaves the invalid characters in the buffer. Repeating scanf without removing them can cause an infinite loop; i must not be used after a failed conversion.

The lecture solution reads a line using fgets, then converts it with atoi from <stdlib.h>.

```c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    char buffer[80];

    for (;;) {
        printf("Enter an option from 1 to 7 (8 for exit): ");
        if (fgets(buffer, sizeof(buffer), stdin) == NULL)
            break;

        int i = atoi(buffer);
        if (i > 0 && i < 8)
            printf("You entered %d\n", i);
        else if (i == 8) {
            puts("Goodbye!");
            break;
        } else
            puts("Wrong option");
    }
    return 0;
}
```

- atoi converts a string to int; a string with no valid initial number returns 0.
- It cannot reliably distinguish invalid input from a valid zero, accepts numeric prefixes such as "2abc", and does not safely report overflow.
- For strict numeric validation, prefer strtol with range and end-pointer checks (additional practical note).

## 4. File Access (slides 27–34)

### 4.1 File access procedure (slide 27)

1. Declare a FILE pointer: FILE *fd;
2. Open the file with fopen.
3. Read or write data.
4. Close with fclose.

```c
FILE *fopen(const char *filename, const char *mode);
int fclose(FILE *stream);
```

FILE represents a stream and its internal state. Its representation is implementation-dependent. fopen returns a FILE pointer on success or NULL on failure. fclose returns 0 on success or EOF on failure.

```c
FILE *fd = fopen("file.txt", "r");
if (fd == NULL) {
    fputs("Error opening file\n", stderr);
    return EXIT_FAILURE;
}
// Read from file...
fclose(fd);
```

EXIT_FAILURE and EXIT_SUCCESS are defined in <stdlib.h>. They indicate failure and success respectively (commonly 1 and 0; EXIT_FAILURE is not guaranteed to equal 1). exit(code) terminates the program immediately with the given status.

### 4.2 Access modes (slide 28)

| Mode | Read | Write | Existing file | Missing file |
|---|---|---|---|---|
| r | Yes | No | Preserved | Fails (NULL) |
| w | No | Yes | Truncated | Created |
| a | No | Append | Preserved | Created |
| r+ | Yes | Yes | Preserved | Fails (NULL) |
| w+ | Yes | Yes | Truncated | Created |
| a+ | Yes | Append | Preserved | Created |

Binary equivalents: rb, wb, ab, rb+, wb+, ab+.

- w and w+ erase existing content when opened successfully.
- a and a+ always append writes to the end.
- + means both reading and writing.
- b means binary mode.

### 4.3 File I/O functions (slide 29)

All are declared in stdio.h.

| Operation | Prototype | Purpose |
|---|---|---|
| Read character | int fgetc(FILE *fd); | Reads one character; EOF on end/error |
| Read line | char *fgets(char *buf, int n, FILE *fd); | Reads up to n−1 characters |
| Read formatted | int fscanf(FILE *fd, const char *format, ...); | Like scanf, from a stream |
| Write character | int fputc(int ch, FILE *fd); | Writes one character |
| Write string | int fputs(const char *str, FILE *fd); | Writes a string without automatically adding newline |
| Write formatted | int fprintf(FILE *fd, const char *format, ...); | Like printf, to a stream |

Standard streams can be used with these functions too:

```c
fgetc(stdin);              // like getchar()
fputc('A', stdout);         // like putchar('A')
fprintf(stdout, "%d", 10);  // like printf("%d", 10)
fputs("Error\n", stderr);   // error message
```

### 4.4 Write a text file (slide 30)

```c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    FILE *fd = fopen("file.txt", "w");
    if (fd == NULL) {
        fputs("Error opening file\n", stderr);
        exit(EXIT_FAILURE);
    }

    fputs("I am writing into the file\n", fd);

    int i;
    printf("Enter integer: ");
    if (scanf("%d", &i) == 1)
        fprintf(fd, "You entered: %d\n", i);

    fclose(fd);
    return EXIT_SUCCESS;
}
```

If input is 100, file.txt contains:

```text
I am writing into the file
You entered: 100
```

### 4.5 Read a text file line by line (slide 31)

```c
#include <stdio.h>
#include <stdlib.h>
#define MAX 255

int main(void) {
    FILE *fd = fopen("file.txt", "r");
    if (fd == NULL) {
        fputs("Error opening file\n", stderr);
        exit(EXIT_FAILURE);
    }

    char buffer[MAX];
    while (fgets(buffer, MAX, fd) != NULL)
        printf("%s", buffer);

    int status = ferror(fd) ? EXIT_FAILURE : EXIT_SUCCESS;
    fclose(fd);
    return status;
}
```

Check the result of the read operation before printing the buffer. ferror can distinguish a read error from normal EOF.

### 4.6 Read formatted text file (slide 32)

data.txt:

```text
Alice is 24 years old
Bob is 31 years old
Charles is 12 years old
```

After opening the file in r mode:

```c
char name[80];
int age;

while (fscanf(fd, "%79s is %d years old", name, &age) == 2) {
    printf("Name: %s -- Age: %d\n", name, age);
}
fclose(fd);
```

Output:

```text
Name: Alice -- Age: 24
Name: Bob -- Age: 31
Name: Charles -- Age: 12
```

The format contains literal text and conversion specifiers. The lecture uses != EOF; checking == 2 is better because a matching failure can return 0 or 1. Note that the assignment count does not guarantee trailing literal text matched; this example assumes the given file format.

### 4.7 End of file: feof() (slides 33–34)

```c
int feof(FILE *stream);
```

Returns nonzero if the end-of-file indicator is set, otherwise 0. It does not predict whether the next read will succeed; it becomes true when a read encounters EOF.

**Incorrect pattern (slide 34):**

```c
while (!feof(fd)) {
    fgets(buffer, sizeof(buffer), fd);
    printf("%s", buffer);
}
```

The last read can fail, leaving the previous buffer contents unchanged. This may print the final line twice, as shown on slide 34. A read error can also cause this loop to fail to terminate.

**Correct pattern:**

```c
while (fgets(buffer, sizeof(buffer), fd) != NULL)
    printf("%s", buffer);
```

Other valid patterns:

```c
int ch;
while ((ch = fgetc(fd)) != EOF)
    putchar(ch);
```

The key rule: check whether the read succeeded, then process the data.

## Practical Usage Guide — When to Use / When Not to Use

> Supplementary practical guidance (not a verbatim part of the original slides). Use this section together with the definitions, syntax, examples and common mistakes above.

### Choosing input and output functions

| Function / concept | When to use | When not to use / better choice | Practical application |
|---|---|---|---|
| stdin / stdout / stderr | Input / normal output / diagnostic output | Do not mix errors into ordinary output when they need separate handling | CLI tool with redirected output |
| printf | Print formatted values to stdout | Use fprintf for another stream; snprintf for a buffer | Display a score |
| scanf | Read simple formatted tokens with known types | Prefer line input for spaces, invalid input recovery or strict validation | Read two integers |
| %d / %i | Decimal integer / automatically detected input base | Do not use %i if leading zeros must always mean decimal | Menu number |
| %s | Read one whitespace-separated word with a width limit | Use fgets for a full name with spaces | Username |
| %c | Read exactly one character, including whitespace | Add leading space in format if whitespace should be skipped | Single-character choice |
| %f / %lf | scanf into float / double respectively | Never mismatch the pointer type; printf has different rules | Read a decimal value |
| getchar | Read one character or process a stream character by character | fgets for complete lines | Character counter |
| putchar | Write a single character | puts or printf for a whole message | Print a separator |
| gets | Historical recognition only | Never use it; removed from C11 | Identify an unsafe legacy program |
| puts | Print a plain string plus newline | printf or fputs if no automatic newline is wanted | Display a menu message |
| fgets | Bounded input including spaces | getline if a complete line of unknown length is needed and supported | Read a name or command |
| getline | Read a full line into a dynamically sized buffer on supported systems | fgets for fixed buffers or strict ISO C portability | Read long text lines |
| scanf scanset | Read characters matching a simple character set with a width limit | fgets for empty lines or easier newline handling | Read text up to newline |
| sprintf | Format into a buffer only when capacity is proven | Prefer snprintf when the output length may vary | Legacy fixed-format message |
| snprintf | Format into a buffer with a size limit | Check the return for truncation; use printf for direct output | Build a status message |
| atoi | Simple conversion when valid input and range are guaranteed | strtol for untrusted input, error and range checks | Convert a known numeric string |
| tolower / strlen / strcspn | Normalize a character / measure a string / find newline | Do not assume arbitrary bytes are valid char arguments to ctype; do not remove the final byte blindly | Process q/Q or strip a newline |
| EOF / scanf return | Detect successful conversions or end/error | Do not treat 0 as EOF or use unassigned results | Avoid infinite invalid-input loops |
| Input buffer | Account for unread characters after token input | Do not assume each scanf reads a complete line | Mix menu choices and line input carefully |

### Choosing file operations

| Function / mode | When to use | When not to use / better choice | Practical application |
|---|---|---|---|
| fopen / fclose | Open a stream and release it when done | Never use a failed fopen result or a closed stream | Open a report |
| r / r+ | Read existing file / update existing file | Not for creating a missing file | View or edit saved records |
| w / w+ | Create or replace a file / also read it | Avoid if existing content must survive | Generate a fresh report |
| a / a+ | Append new content / also read existing content | Not for editing arbitrary earlier bytes | Activity log |
| Binary modes (b) | Preserve raw bytes | Text mode for normal text when platform translation is desired | Save numeric records |
| fgetc / fputc | Process one character at a time | fgets or fputs for groups of characters | Copy a small text stream |
| fgets / fputs | Read bounded text / write a plain string | fscanf/fprintf for formatted records; fputs adds no newline | Copy lines of a text file |
| fscanf / fprintf | Read or write known formatted text | Prefer line parsing for irregular input | Student name and age |
| feof / ferror | Diagnose end-of-file vs. read failure after a read attempt | Do not use while (!feof(fd)) as the main read loop | End a file-import operation |
| exit / EXIT_FAILURE / EXIT_SUCCESS | Report program termination status | Return from a helper rather than terminating the entire program if the caller can recover | Report an unrecoverable open error |

**Quick choice:** use scanf for simple tokens, fgets for normal user-entered lines, getline for unknown-length lines on supported systems, and snprintf for bounded formatted strings.

## 5. Takeaways — Final Exam Revision (slide 36)

| Topic | Must remember |
|---|---|
| Standard streams | stdin = input; stdout = normal output; stderr = errors |
| printf / scanf | Formatted output / input; variadic arguments |
| scanf pointers | & for scalar variables; array name for string buffers |
| scanf result | Number of assignments, 0 for matching failure, EOF for initial input failure |
| getchar / putchar | Single-character I/O; int return type for EOF |
| gets / puts | gets unsafe and removed; puts adds newline |
| fgets | Bounded line input; keeps newline if read; returns NULL on failure/EOF |
| getline | Entire line; dynamic buffer; double pointer; free memory; POSIX |
| scanf scanset | %[^\n] reads up to newline; always limit width |
| sprintf / snprintf | Formatted output to memory; prefer bounded snprintf |
| Input buffer | Unread characters remain; invalid numeric input can cause repeated failure |
| atoi | Converts text to int; limited error detection |
| fopen / fclose | Open and close streams; check fopen for NULL |
| File modes | r, w, a, r+, w+, a+ and binary equivalents |
| File functions | fgetc, fgets, fscanf, fputc, fputs, fprintf |
| feof | EOF flag is set after a read encounters end of file; check read result instead |

### Quick exam checks

- Why is scanf("%d", &i) used? To store input at the address of i.
- What happens when scanf("%s", str) reads "hello world"? It reads hello only.
- What is the maximum text length for fgets(buf, 80, stdin) in one call? 79 bytes, plus the null terminator.
- Does puts add a newline? Yes. Does fputs add one? No.
- Which modes truncate the file? w and w+ (and their binary equivalents).
- Why can while (!feof(fd)) duplicate the last line? EOF may not be set until the next read fails.
- Which function writes formatted output into a string safely with a size limit? snprintf.

**Source:** Boni García, Universidad Carlos III de Madrid, *Systems Architecture — Input/Output in C*, 2025/2026, SA_03-io_v1.pdf, slides 1–36. Condensed and reorganized for revision. Technical clarifications to the slide examples (EOF, buffer bounds, getline, scanf checks and safe newline removal) are explicitly included. Original slides display CC BY-NC-SA. [Lecture code examples](https://github.com/bonigarcia/c-programming).

Code fragments assume the appropriate standard headers and surrounding function unless shown as full programs.
