# Lecture 8: Working with Files

> Final exam revision notes — C Programming  
> Based on Boni García, *Systems Architecture: 8. Working with files in C*, UC3M, 2025/2026 (slides 1–22).

## 1. Introduction (slide 3)

A **file** is a sequence of bytes stored on disk to keep related data persistently (the data remains available after a program ends).

C commonly works with two types of files:

| Feature | Text files | Binary files |
|---|---|---|
| Content | Characters encoded using a character set, e.g. ASCII or UTF-8 | Bytes interpreted according to a data format |
| Readability | Human-readable using a text editor | Usually needs a program to interpret the data |
| Line endings | LF (\n) on Unix-like systems; CRLF (\r\n) on Windows | No required line separator |
| Typical I/O | fgetc, fgets, fscanf, fputc, fputs, fprintf | fread, fwrite |
| Examples | .txt | .bin |

Both types physically contain bytes. The difference is how those bytes are interpreted and how the stream handles them.

## 2. Text Files (slides 5–9)

### 2.1 File access procedure

1. Declare a pointer of type FILE *.
2. Open the file using fopen.
3. Perform read/write operations.
4. Close the stream using fclose.

```c
#include <stdio.h>

FILE *fopen(const char *filename, const char *mode);
int fclose(FILE *fd);
```

fopen returns a FILE pointer on success or NULL on failure. fclose closes the stream and returns 0 on success or EOF on failure (additional practical detail).

```c
FILE *fd = fopen("file.txt", "r");
if (fd == NULL) {
    fprintf(stderr, "Error opening file\n");
    return 1;
}

// Read from file...

fclose(fd);
```

### 2.2 Text and binary access modes (slides 6 and 12)

| Text | Binary | Access | Existing file | Missing file |
|---|---|---|---|---|
| r | rb | Read | Preserved | Fails (NULL) |
| w | wb | Write | Truncated | Created |
| a | ab | Append | Preserved; write at end | Created |
| r+ | rb+ | Read and write | Preserved | Fails (NULL) |
| w+ | wb+ | Read and write | Truncated | Created |
| a+ | ab+ | Read and append | Preserved; write at end | Created |

- r = read; w = write; a = append; + = update (read and write); b = binary.
- Opening an existing file with w or w+ erases its previous content.
- Binary modes follow the same access rules as text modes.

Practical clarification: when switching between reading and writing on an update stream (+), follow the C rules for intervening positioning or flushing operations. In append mode, writes always go to the end.

### 2.3 Text file functions (slide 7)

| Prototype | Purpose |
|---|---|
| `int fgetc(FILE *fd);` | Read one character; returns EOF on end/error |
| `char *fgets(char *buf, int max, FILE *fd);` | Read up to max−1 characters, stopping at newline or EOF |
| `int fscanf(FILE *fd, const char *format, ...);` | Read formatted input from a file |
| `int fputc(int ch, FILE *fd);` | Write one character |
| `int fputs(const char *str, FILE *fd);` | Write a string |
| `int fprintf(FILE *fd, const char *format, ...);` | Write formatted text to a file |

Additional return-value reminders from Lecture 3:

- fgets returns the buffer on success, NULL on error or EOF before any characters are read. It keeps a newline if read and adds a null terminator.
- fscanf returns the number of successful assignments, or EOF for an initial input failure.
- fputs does not automatically append a newline.
- fprintf returns a character count on success or a negative value on error.

### 2.4 Example: writing a text file (slide 8)

```c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    FILE *fd = fopen("file.txt", "w");
    if (fd == NULL) {
        fprintf(stderr, "Error opening file\n");
        exit(EXIT_FAILURE);
    }

    fprintf(fd, "I am writing into the file\n");

    int i;
    printf("Enter integer: ");
    if (scanf("%d", &i) != 1) {
        fclose(fd);
        return EXIT_FAILURE;
    }

    fprintf(fd, "You entered: %d\n", i);
    fclose(fd);
    return EXIT_SUCCESS;
}
```

Example input: 100

Result in file.txt:

```text
I am writing into the file
You entered: 100
```

fprintf writes to the selected file stream, while printf writes to stdout. The scanf check is added to avoid using an invalid input value.

### 2.5 Example: reading a text file line by line (slide 9)

```c
#include <stdio.h>
#include <stdlib.h>
#define MAX 255

int main(void) {
    FILE *fd = fopen("file.txt", "r");
    if (fd == NULL) {
        fprintf(stderr, "Error opening file\n");
        exit(EXIT_FAILURE);
    }

    char buffer[MAX];
    while (fgets(buffer, MAX, fd) != NULL) {
        printf("%s", buffer);
    }

    fclose(fd);
    return EXIT_SUCCESS;
}
```

The loop processes the buffer only after a successful read. It can read long lines in several chunks. EXIT_SUCCESS and EXIT_FAILURE are defined in stdlib.h.

## 3. Binary Files (slides 11–20)

Binary files can store the byte representations of C values, including integers, floating-point values, arrays and structures.

The procedure is the same as for text files, except that binary access modes and fread/fwrite are used.

### 3.1 fwrite() and fread() (slide 13)

```c
size_t fwrite(const void *ptr, size_t size,
              size_t count, FILE *fd);

size_t fread(void *ptr, size_t size,
             size_t count, FILE *fd);
```

| Parameter | Meaning |
|---|---|
| ptr | Address of memory to write from or read into |
| size | Size of each element in bytes |
| count | Number of elements requested |
| fd | File stream |

| Function | Data direction | Return value |
|---|---|---|
| fwrite | Memory → file | Number of complete elements successfully written |
| fread | File → memory | Number of complete elements successfully read |

Requested byte count = size × count.

Both functions advance the file position by the bytes transferred (for normal binary stream operations). A return value smaller than count can indicate EOF or an I/O error.

**Important:** the return value is the number of elements, not the number of bytes (unless size is 1).

### 3.2 Binary example I: integer and float (slides 14–15)

**Writing file1.bin:**

```c
#include <stdio.h>

int main(void) {
    FILE *fd = fopen("file1.bin", "wb");
    if (!fd) {
        perror("An error occurred opening the file");
        return 1;
    }

    int i = 100;
    float f = 20.5f;

    if (fwrite(&i, sizeof(i), 1, fd) != 1 ||
        fwrite(&f, sizeof(f), 1, fd) != 1) {
        fclose(fd);
        return 1;
    }

    return fclose(fd) == 0 ? 0 : 1;
}
```

perror prints a message to stderr using the current error information in errno. errno is a standard error indicator (accessible through errno.h); not every function sets it.

Use the shell command to inspect the hexadecimal bytes:

```bash
hexdump -C file1.bin
```

Slide 14 shows the following result on its example machine:

```text
00000000  64 00 00 00 00 00 a4 41  |d......A|
00000008
```

| Bytes | Stored value |
|---|---|
| 64 00 00 00 | int 100 |
| 00 00 a4 41 | float 20.5 |

This example uses 4-byte int and float values, little-endian byte order and IEEE 754 binary32 for float. Total file size: 8 bytes in that environment.

**Reading file1.bin:**

```c
#include <stdio.h>

int main(void) {
    FILE *fd = fopen("file1.bin", "rb");
    if (!fd) {
        perror("An error occurred opening the file");
        return 1;
    }

    int i;
    float f;

    if (fread(&i, sizeof(i), 1, fd) != 1 ||
        fread(&f, sizeof(f), 1, fd) != 1) {
        fclose(fd);
        return 1;
    }

    puts("The content of the binary file is:");
    printf("%d\n", i);
    printf("%f\n", f);

    fclose(fd);
    return 0;
}
```

Output:

```text
The content of the binary file is:
100
20.500000
```

Read values using the same types, sizes and order as when writing them. The return-value checks above are practical additions to the original examples.

### 3.3 Binary example II: array of strings (slide 16)

The lecture uses 10 records of 255 bytes each.

**Writing file2.bin:**

```c
#define MAX_STR 255
#define SIZE 10

char content[SIZE][MAX_STR] = {0};

for (int i = 0; i < SIZE; i++) {
    sprintf(content[i], "This is line %d", i + 1);
}

// After opening fd in "wb" mode:
size_t written = fwrite(content, MAX_STR, SIZE, fd);
```

Each array row is one fixed-length record. Zero initialization is added so unused bytes are not written with indeterminate contents.

| Property | Value |
|---|---:|
| Record size | 255 bytes |
| Number of records | 10 |
| Total bytes | 2,550 |
| Expected fwrite return | 10 |

**Reading file2.bin:**

```c
// After opening fd in "rb" mode:
char record[MAX_STR];

puts("The content of the binary file is:");
while (fread(record, sizeof(record), 1, fd) == 1) {
    puts(record);
}
```

Output: This is line 1, This is line 2, ... This is line 10 (each on a separate line).

These snippets assume successful fopen and fclose when finished. They also assume that the records were generated by the writer and therefore contain a null terminator.

### 3.4 Binary example III: array of structures (slide 17)

```c
#define MAX_STR 255
#define SIZE 10

struct data {
    char str[MAX_STR];
    int integer;
};
```

**Writing file3.bin:**

```c
struct data *content = calloc(SIZE, sizeof(struct data));
if (content == NULL)
    return 1;

for (int i = 0; i < SIZE; i++) {
    sprintf(content[i].str, "This is line %d", i + 1);
    content[i].integer = i + i;
}

FILE *fd = fopen("file3.bin", "wb");
if (!fd) {
    perror("An error occurred opening the file");
    free(content);
    return 1;
}

size_t written = fwrite(content, sizeof(struct data), SIZE, fd);
int close_status = fclose(fd);
free(content);

if (written != SIZE || close_status != 0)
    return 1;
```

**Reading file3.bin:**

```c
FILE *fd = fopen("file3.bin", "rb");
if (!fd) {
    perror("An error occurred opening the file");
    return 1;
}

struct data record;
while (fread(&record, sizeof(record), 1, fd) == 1) {
    printf("String: %s -- Integer: %d\n",
           record.str, record.integer);
}

fclose(fd);
```

Expected output:

```text
String: This is line 1 -- Integer: 0
String: This is line 2 -- Integer: 2
String: This is line 3 -- Integer: 4
...
String: This is line 10 -- Integer: 18
```

The example uses calloc and free from stdlib.h (Lecture 6). Allocation and write checks and cleanup on fopen failure are added practical safeguards.

**Portability clarification:** use sizeof(struct data), not the sum of member sizes, because structures can contain padding. Raw binary values and structs may not be portable across different machines, compilers or formats. Saving a pointer value does not save the data it points to.

### 3.5 File position (slide 13 and 18)

The **file position** indicates where the stream currently reads or writes. For a binary stream, it is measured in bytes from the beginning.

The position advances automatically during fread/fwrite.

```c
int fseek(FILE *fd, long int offset, int origin);
long int ftell(FILE *fd);
void rewind(FILE *fd);
```

| Function | Purpose |
|---|---|
| fseek | Change the current position using an offset and reference point |
| ftell | Return the current position |
| rewind | Return to the beginning of the file |

**fseek origins:**

| Origin | Reference point | Example |
|---|---|---|
| SEEK_SET | Beginning of file | fseek(fd, 0, SEEK_SET); |
| SEEK_CUR | Current position | fseek(fd, 255, SEEK_CUR); |
| SEEK_END | End of file | fseek(fd, 0, SEEK_END); |

For a seekable binary file, the new position is the reference position + offset.

```text
Beginning        Current                 End
    |               |                     |
    0              510                   2550
 SEEK_SET        SEEK_CUR               SEEK_END
```

Examples for file2.bin:

| Operation | Position |
|---|---:|
| fseek(fd, 0, SEEK_SET) | 0 |
| fseek(fd, 255, SEEK_SET) | 255 |
| fseek(fd, 255, SEEK_CUR), starting at 255 | 510 |
| fseek(fd, -255, SEEK_END), if supported | 2295 |
| rewind(fd) | 0 |

Practical clarifications to slide 18:

- fseek returns 0 on success and nonzero on failure. ftell returns a long or -1L on failure; use %ld to print it.
- rewind also clears the stream error indicator and has no return value.
- For text streams, arbitrary byte offsets are not portable. ISO C permits a zero offset, or a previously obtained ftell position with SEEK_SET. The lecture emphasizes the SEEK_SET case.
- SEEK_END support is not guaranteed for every binary stream.

### 3.6 Example: fseek — read only odd-numbered records (slide 19)

The program reads one record, prints it, then skips the next record.

```c
#include <stdio.h>

#define MAX_STR 255

int main(void) {
    FILE *fd = fopen("file2.bin", "rb");
    if (!fd) {
        perror("An error occurred opening the file");
        return 1;
    }

    char record[MAX_STR];

    while (fread(record, sizeof(record), 1, fd) == 1) {
        puts(record);
        if (fseek(fd, (long)sizeof(record), SEEK_CUR) != 0) {
            fclose(fd);
            return 1;
        }
    }

    fclose(fd);
    return 0;
}
```

```text
This is line 1
This is line 3
This is line 5
This is line 7
This is line 9
```

| Step | Operation | Position after operation |
|---|---|---:|
| 1 | Read record 1 | 255 |
| 2 | Skip record 2 | 510 |
| 3 | Read record 3 | 765 |
| 4 | Skip record 4 | 1020 |
| ... | Repeat | ... |
| Last | Skip record 10 | 2550 |

Each fread consumes 255 bytes; fseek then moves another 255 bytes. The next read therefore starts 510 bytes after the previous record's start.

### 3.7 Example: ftell — display the position (slide 20)

```c
#include <stdio.h>
#define MAX_STR 255

int main(void) {
    FILE *fd = fopen("file2.bin", "rb");
    if (!fd) {
        perror("An error occurred opening the file");
        return 1;
    }

    char record[MAX_STR];
    long file_pos = ftell(fd);

    printf("[file position at the beginning is: %ld]\n", file_pos);

    while (fread(record, sizeof(record), 1, fd) == 1) {
        file_pos = ftell(fd);
        printf("%s [file position is: %ld]\n", record, file_pos);
    }

    printf("[file position at the end is: %ld]\n", file_pos);
    fclose(fd);
    return 0;
}
```

| Record | Position after reading (bytes) |
|---|---:|
| Beginning | 0 |
| 1 | 255 |
| 2 | 510 |
| 3 | 765 |
| 4 | 1020 |
| 5 | 1275 |
| 6 | 1530 |
| 7 | 1785 |
| 8 | 2040 |
| 9 | 2295 |
| 10 | 2550 |

**Fixed-length record formulas** (derived from slides 16, 19 and 20):

- Total file size = record count × record size (for a file containing only these records).
- Start position of record n (1-based) = (n − 1) × record size.
- Position after reading record n = n × record size.
- Example: record 5 starts at 1020 and ends at 1275.

The example stores the most recent position after a successful read. The slide uses int for ftell results; long is used here to match its prototype.

## Practical Usage Guide — When to Use / When Not to Use

> Supplementary practical guidance (not a verbatim part of the original slides). Use this section together with the definitions, syntax, examples and common mistakes above.

### Choosing a file format and access mode

| Concept / mode | When to use | When not to use / better choice | Practical application |
|---|---|---|---|
| Text file | Human-readable or editable data, portable text exchange | Binary format for raw bytes or fixed-size binary records | CSV, report, log |
| Binary file | Preserve raw bytes or follow a defined binary format | Text when human editing matters; do not assume raw structs are portable | Image bytes, numeric records |
| r / rb | Read an existing file | Cannot create or write | Load saved data |
| w / wb | Create a new file or deliberately replace contents | Avoid if old data must be preserved | Export a new report |
| a / ab | Add new data at the end | Cannot read or update an earlier record in this mode | Append a log entry |
| r+ / rb+ | Read and edit an existing file without initial truncation | Does not create missing files; follow update-stream rules | Modify a fixed-size record |
| w+ / wb+ | Create/replace a file and also read it | Avoid when previous contents are needed | Build a temporary data file |
| a+ / ab+ | Read existing content and append new data | Not for in-place writes to older positions | Read and extend a history |
| FILE * / fopen / fclose | Represent, open and close a stream | Never use a NULL or closed stream | Load or save a report |

### Choosing I/O and file position functions

| Function | When to use | When not to use / better choice | Practical application |
|---|---|---|---|
| fgetc / fputc | Read or write individual characters | fgets/fputs for larger text chunks | Count characters |
| fgets | Read bounded text, including spaces | fread for fixed-size raw binary records | Read a line from a report |
| fputs | Write a plain null-terminated string | fprintf for formatted values; add newline explicitly if needed | Write a label |
| fscanf | Read predictable formatted tokens | Prefer reading and parsing lines for complex input; verify assignment count | Import simple text records |
| fprintf | Write readable formatted data | fwrite for raw numeric or record bytes | Save a score report |
| fread | Read raw fixed-size elements or bytes | Do not use incomplete elements; text parsing may require other functions | Load a binary array |
| fwrite | Store raw bytes from memory | Do not serialize pointer addresses as their pointed-to data | Save an array of numeric values |
| sizeof | Calculate the actual element/record size | Do not assume a struct has no padding or all machines have identical layouts | fwrite(arr, sizeof arr[0], n, fd) |
| perror / errno | Report a failure from a function that sets errno | Do not read stale errno after a successful operation | Failed fopen |
| hexdump -C | Inspect raw bytes and offsets | Not the same as interpreting fields or decoding a file format | Verify binary representation |
| fseek | Skip or jump to a known position in a seekable stream | Not guaranteed for pipes or arbitrary text byte offsets | Skip every second binary record |
| SEEK_SET | Offset from start | Use SEEK_CUR for relative movement | Jump to record n |
| SEEK_CUR | Offset from current position | Use SEEK_SET for an absolute position | Skip one record |
| SEEK_END | Offset from end when supported | Do not assume every stream supports it | Locate last fixed-size record |
| ftell | Get current position; check for -1L | Text positions are not necessarily byte counts | Report record offset |
| rewind | Return to beginning and clear error indicators | Use checked fseek when failure must be detected | Read the file again |
| feof / ferror | Distinguish EOF and stream errors after reading | Do not process a buffer just because feof is false | Handle a short fread |
| Fixed-size record | Seek directly using (n - 1) × record size | Formula does not directly work for variable-length text lines | Read student record 5 |
| Raw struct storage | Controlled format on compatible systems, with no pointer-owned fields | Use explicit serialization for portable files and validate input | Local binary record exercise |

**Quick choice:** readable output → fprintf; bounded text input → fgets; raw records → fread/fwrite; jump to a fixed record → fseek; measure position → ftell. Always check operation results and close the stream.

## 4. Takeaways — Final Exam Revision (slide 22)

| Topic | Must remember |
|---|---|
| Files | Persistent sequences of bytes |
| Text files | Encoded characters; LF or CRLF line endings |
| Binary files | Bytes interpreted according to a data format |
| FILE * | Pointer representing an open stream |
| fopen / fclose | Open and close streams |
| File modes | r, w, a, r+, w+, a+ and their binary forms |
| Text I/O | fgetc, fgets, fscanf, fputc, fputs, fprintf |
| Binary I/O | fread, fwrite |
| fread / fwrite | Return complete element counts, not byte counts |
| perror | Displays a diagnostic based on errno |
| hexdump -C | Shows hexadecimal file contents |
| fseek | Moves the file position |
| ftell | Reports the file position |
| rewind | Resets the position to the beginning |
| SEEK_SET / SEEK_CUR / SEEK_END | Reference points for seeking |
| Fixed records | Offset = index × record size (zero-based index) |

### Quick exam checks

1. Which mode opens an existing binary file for reading? **rb.**
2. Which binary modes truncate existing content? **wb and wb+.**
3. Which mode reads and appends to a binary file? **ab+.**
4. What does fopen return on failure? **NULL.**
5. What is the expected return of fwrite(arr, 4, 10, fd) on complete success? **10 elements (40 bytes).**
6. How large is file1.bin in the lecture environment? **8 bytes.**
7. How large is file2.bin with 10 records of 255 bytes? **2,550 bytes.**
8. What is the difference between fprintf and fwrite? **Formatted text vs. raw element bytes.**
9. What does fseek(fd, 255, SEEK_CUR) do in the lecture binary-file example? **Move forward by 255 bytes.**
10. Where does SEEK_SET start? **At the beginning of the file.**
11. What is the position after reading record 3 in file2.bin? **765 bytes.**
12. What is the starting offset of record 5? **1,020 bytes.**
13. Which function returns to the beginning? **rewind.**
14. Why use sizeof(struct data) when saving structures? **To include the full object size, including possible padding.**
15. Why check fread's return value? **To avoid processing incomplete or unsuccessful reads.**

**Source:** Boni García, Universidad Carlos III de Madrid, *Systems Architecture — Working with files in C*, 2025/2026, SA_08-files_v1.pdf, slides 1–22. All four lecture sections are retained. The examples and expected outputs are adapted from the slides; they have not been executed here. Practical safeguards, portability details and derived formulas are identified separately from the original material. Original slides display CC BY-NC-SA.

Code fragments assume the relevant standard headers and surrounding function, and a valid opened stream where indicated. In production, also check write/close errors, distinguish EOF from errors using feof/ferror, and validate records before using them.
