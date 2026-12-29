# File processing and errors

File handling allows a program to store information beyond its execution. However, opening a file and reading its contents is only part of the task. Real programs must also validate input, detect errors, process records and handle unexpected data.

In this lesson, you will build on the file-handling concepts from the previous lesson. You will process structured text records, calculate summary statistics and introduce binary block I/O.

## Learning objectives

By the end of this lesson, you should be able to:

- Process structured records from a text file.
- Validate input before using it.
- Distinguish end-of-file from a file-reading error.
- Detect invalid records and report their location.
- Use `fread` and `fwrite` for binary block I/O.
- Separate file reading, parsing and data processing.
- Handle file and output errors.

## Prerequisites

Before starting this lesson, you should understand:

- C strings and character arrays.
- Memory management and object ownership.
- Opening, reading, writing and closing files.
- Basic error handling in C.

## 1. Understanding file processing

A file may contain several records rather than a single value. A program that processes these records must read each one, validate its contents and extract the information it needs.

Consider a file containing student names and scores:

```text
Ama,95
Kojo,88
Abena,92
```

Each line represents one record:

- The name identifies the student.
- The score represents the student's result.
- A comma separates the two fields.

The program will read each line, validate the record, calculate the total and determine the lowest and highest scores.

### Input format

This lesson uses a deliberately simple record format:

```text
name,score
```

The input rules are:

| Rule | Requirement |
|---|---|
| Record format | One `name,score` record per line |
| Name | Must not be blank |
| Name delimiter | A name cannot contain a comma |
| Score | Must contain decimal digits only |
| Score range | 0 to 100, inclusive |
| Line endings | LF and CRLF are accepted |
| Maximum record length | 255 bytes |
| Empty file | Treated as an error |
| Additional commas | Not permitted |

This is a simple comma-separated format, not a complete CSV implementation. It does not support quoted fields or commas inside names.

## 2. Designing the program

A maintainable program separates its responsibilities into smaller functions.

| Function | Responsibility |
|---|---|
| `read_line` | Reads one line and detects invalid input or read errors. |
| `parse_record` | Validates a record and extracts its score. |
| `summarize` | Processes records and calculates statistics. |
| `main` | Opens and closes the file, coordinates processing and reports results. |

`struct score_summary` groups the results in one object. Use `summary.count` to access a member, and `summary->count` through a pointer. Module 03 covers structures.

## 3. Processing records

The following program reads a file, validates every record and calculates summary statistics.

Create a file named `score_summary.c`:

```c
#include <ctype.h>
#include <errno.h>
#include <limits.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#define MAX_RECORD_LENGTH 255

enum line_status {
    LINE_READ,
    LINE_END,
    LINE_INVALID,
    LINE_ERROR
};

struct score_summary {
    size_t count;
    long total;
    int lowest;
    int highest;
};

static int append_character(
    char *buffer,
    size_t capacity,
    size_t *length,
    int character
)
{
    if (*length >= capacity - 1) {
        return 0;
    }

    buffer[*length] = (char)character;
    ++(*length);

    return 1;
}

static enum line_status read_line(
    FILE *stream,
    char *buffer,
    size_t capacity
)
{
    size_t length = 0;
    int invalid = 0;
    int have_line = 0;
    int pending_cr = 0;

    for (;;) {
        int character = fgetc(stream);

        if (character == EOF) {
            if (ferror(stream)) {
                return LINE_ERROR;
            }

            if (pending_cr) {
                have_line = 1;

                if (!append_character(
                        buffer,
                        capacity,
                        &length,
                        '\r'
                    )) {
                    invalid = 1;
                }
            }

            if (!have_line) {
                return LINE_END;
            }

            break;
        }

        if (character == '\n') {
            have_line = 1;
            pending_cr = 0;
            break;
        }

        if (pending_cr) {
            if (!append_character(
                    buffer,
                    capacity,
                    &length,
                    '\r'
                )) {
                invalid = 1;
            }

            pending_cr = 0;
        }

        if (character == '\r') {
            pending_cr = 1;
            have_line = 1;
            continue;
        }

        have_line = 1;

        if (character == '\0') {
            invalid = 1;
            continue;
        }

        if (!append_character(
                buffer,
                capacity,
                &length,
                character
            )) {
            invalid = 1;
        }
    }

    if (invalid) {
        return LINE_INVALID;
    }

    buffer[length] = '\0';

    return LINE_READ;
}

static int is_blank(const char *text)
{
    while (*text != '\0') {
        if (!isspace((unsigned char)*text)) {
            return 0;
        }

        ++text;
    }

    return 1;
}

static int parse_record(char *record, int *score)
{
    char *comma = strchr(record, ',');
    char *score_text;
    char *end;
    long value;

    if (comma == NULL) {
        return 0;
    }

    *comma = '\0';
    score_text = comma + 1;

    if (strchr(score_text, ',') != NULL) {
        return 0;
    }

    if (is_blank(record)) {
        return 0;
    }

    if (*score_text == '\0') {
        return 0;
    }

    for (const unsigned char *character =
             (const unsigned char *)score_text;
         *character != '\0';
         ++character) {
        if (!isdigit(*character)) {
            return 0;
        }
    }

    errno = 0;
    value = strtol(score_text, &end, 10);

    if (errno == ERANGE || *end != '\0') {
        return 0;
    }

    if (value < 0 || value > 100) {
        return 0;
    }

    *score = (int)value;

    return 1;
}

static int summarize(
    FILE *stream,
    struct score_summary *summary
)
{
    char record[MAX_RECORD_LENGTH + 1];
    struct score_summary result = {0};
    size_t line_number = 0;

    for (;;) {
        enum line_status status =
            read_line(stream, record, sizeof record);

        if (status == LINE_END) {
            break;
        }

        if (status == LINE_ERROR) {
            fprintf(stderr, "Error while reading the input file.\n");
            return 0;
        }

        if (line_number == SIZE_MAX) {
            fprintf(stderr, "Too many input records.\n");
            return 0;
        }

        ++line_number;

        if (status == LINE_INVALID) {
            fprintf(
                stderr,
                "Invalid or overlong record on line %zu.\n",
                line_number
            );

            return 0;
        }

        int score;

        if (!parse_record(record, &score)) {
            fprintf(
                stderr,
                "Invalid record on line %zu.\n",
                line_number
            );

            return 0;
        }

        if (result.count == SIZE_MAX) {
            fprintf(stderr, "Record count overflow.\n");
            return 0;
        }

        if (result.total > LONG_MAX - score) {
            fprintf(stderr, "Score total overflow.\n");
            return 0;
        }

        if (result.count == 0) {
            result.lowest = score;
            result.highest = score;
        } else {
            if (score < result.lowest) {
                result.lowest = score;
            }

            if (score > result.highest) {
                result.highest = score;
            }
        }

        ++result.count;
        result.total += score;
    }

    if (result.count == 0) {
        fprintf(stderr, "The input file contains no records.\n");
        return 0;
    }

    *summary = result;

    return 1;
}

int main(int argc, char *argv[])
{
    FILE *stream;
    struct score_summary summary;
    int processing_ok;
    int closing_ok;

    if (argc != 2) {
        fprintf(
            stderr,
            "Usage: %s <input-file>\n",
            argv[0]
        );

        return EXIT_FAILURE;
    }

    stream = fopen(argv[1], "r");

    if (stream == NULL) {
        perror("Could not open input file");
        return EXIT_FAILURE;
    }

    processing_ok = summarize(stream, &summary);

    closing_ok = fclose(stream) == 0;

    if (!closing_ok) {
        perror("Could not close input file");
    }

    if (!processing_ok || !closing_ok) {
        return EXIT_FAILURE;
    }

    printf("Records: %zu\n", summary.count);

    printf(
        "Average: %.2f\n",
        (double)summary.total / (double)summary.count
    );

    printf("Lowest: %d\n", summary.lowest);
    printf("Highest: %d\n", summary.highest);

    if (fflush(stdout) == EOF) {
        perror("Could not flush output");
        return EXIT_FAILURE;
    }

    return EXIT_SUCCESS;
}
```

### Understanding the implementation

The program uses separate functions so that each operation has a clear responsibility.

**Reading a line**

`read_line` reads characters with `fgetc`. It distinguishes between:

- A successfully read line.
- The end of the file.
- An invalid or overlong line.
- A file-reading error.

It accepts LF and CRLF line endings. It also accepts a final record without a newline character.

When a line is invalid or too long, the function continues reading until the end of that line. This prevents the remaining characters from being mistaken for another record.

**Validating a record**

`parse_record` checks the input before converting the score.

It verifies that:

- A comma separates the name and score.
- The name is not blank.
- The score contains only decimal digits.
- The score is within the permitted range.
- No additional comma is present.

The `strtol` function converts the score to a `long`. Checking `errno` and the conversion result helps detect conversion errors.

The call to `isspace` converts the character to `unsigned char` first. This avoids undefined behavior when character values are negative.

**Calculating statistics**

`summarize` processes records one at a time. It updates the record count, total, lowest score and highest score.

It also checks for integer overflow before updating the count and total.

The result is assigned to the output object only after the entire input file has been processed successfully. Invalid input does not produce a partial report.

**Managing the file**

`main` owns the file stream. It opens the file, calls the processing function and closes the stream.

The program checks the result of `fclose` because buffered output or other stream operations can fail during closing. It does not use the stream after calling `fclose`, regardless of whether closing succeeds.

The report is printed only when processing and closing both succeed.

## 4. Building the program

The examples use the C17 standard.

### Linux and macOS

Compile with GCC or Clang:

```bash
gcc -std=c17 -Wall -Wextra -Wpedantic -Wconversion -Wshadow \
    -Wstrict-prototypes -O2 score_summary.c -o score_summary
```

Alternatively:

```bash
clang -std=c17 -Wall -Wextra -Wpedantic -Wconversion -Wshadow \
      -Wstrict-prototypes -O2 score_summary.c -o score_summary
```

### Windows PowerShell

Compile with GCC:

```powershell
gcc -std=c17 -Wall -Wextra -Wpedantic -Wconversion -Wshadow -Wstrict-prototypes -O2 score_summary.c -o score_summary.exe
```

## 5. Example input

Create a file named `scores.txt`:

```text
Ama,95
Kojo,88
Abena,92
```

Expected output:

```text
Records: 3
Average: 91.67
Lowest: 88
Highest: 95
```

The average is the total divided by the number of records.

## 6. Testing invalid input

A program should not assume that every input file contains valid data. Test it with valid and invalid records.

| Test case | Example input | Expected behavior |
|---|---|---|
| Valid records | `Ama,95` | Accept the record. |
| Minimum score | `Ama,0` | Accept the record. |
| Maximum score | `Ama,100` | Accept the record. |
| Empty file | No content | Report that there are no records. |
| Blank line | An empty line | Reject the record. |
| Missing comma | `Ama95` | Reject the record. |
| Missing name | `,95` | Reject the record. |
| Blank name | `   ,95` | Reject the record. |
| Missing score | `Ama,` | Reject the record. |
| Non-numeric score | `Ama,abc` | Reject the record. |
| Negative score | `Ama,-5` | Reject the record. |
| Decimal score | `Ama,95.5` | Reject the record. |
| Score below range | `Ama,101` is not below range; use `Ama,-1` | Reject the record. |
| Score above range | `Ama,101` | Reject the record. |
| Additional comma | `Ama,95,extra` | Reject the record. |
| Score with whitespace | `Ama, 95` | Reject the record. |
| LF line endings | Records separated by LF | Accept valid records. |
| CRLF line endings | Records separated by CRLF | Accept valid records. |
| Overlong record | A record exceeding 255 bytes | Reject the record. |
| Embedded null byte | A record containing `\0` | Reject the record. |
| Missing input file | A path that does not exist | Report the file-opening error. |
| Final line without newline | A valid record ending at EOF | Accept the record. |
| Read error | An input stream that fails while reading | Report the read error. |

The test table helps identify failures before a program is used with real data.

## 7. Reading and writing binary data

Text files store information as characters. Binary files store data as bytes.

C provides two functions for binary block I/O:

- `fwrite` writes blocks of data to a file.
- `fread` reads blocks of data from a file.

Both functions are declared in `<stdio.h>`.

### Writing binary data

The following example writes a sequence of bytes to a binary file and reads it back.

Create a file named `bytes.c`:

```c
#include <stdio.h>
#include <stdlib.h>

int main(void)
{
    const unsigned char data[] = {
        'H', 'E', 'T', 'F', 'S'
    };

    unsigned char buffer[sizeof data];
    FILE *stream;

    stream = fopen("sample.bin", "wb");

    if (stream == NULL) {
        perror("Could not open output file");
        return EXIT_FAILURE;
    }

    if (fwrite(data, 1, sizeof data, stream) != sizeof data) {
        fprintf(stderr, "Could not write all bytes.\n");

        if (fclose(stream) == EOF) {
            perror("Could not close output file");
        }

        return EXIT_FAILURE;
    }

    if (fclose(stream) == EOF) {
        perror("Could not close output file");
        return EXIT_FAILURE;
    }

    stream = fopen("sample.bin", "rb");

    if (stream == NULL) {
        perror("Could not open input file");
        return EXIT_FAILURE;
    }

    size_t bytes_read = fread(buffer, 1, sizeof buffer, stream);

    if (bytes_read != sizeof buffer) {
        if (ferror(stream)) {
            perror("Could not read input file");
        } else {
            fprintf(stderr, "Unexpected end of file.\n");
        }

        if (fclose(stream) == EOF) {
            perror("Could not close input file");
        }

        return EXIT_FAILURE;
    }

    if (fclose(stream) == EOF) {
        perror("Could not close input file");
        return EXIT_FAILURE;
    }

    for (size_t i = 0; i < bytes_read; ++i) {
        if (printf("%02X ", (unsigned int)buffer[i]) < 0) {
            fprintf(stderr, "Could not write output.\n");
            return EXIT_FAILURE;
        }
    }

    if (putchar('\n') == EOF || fflush(stdout) == EOF) {
        perror("Could not write output");
        return EXIT_FAILURE;
    }

    return EXIT_SUCCESS;
}
```

Expected output:

```text
48 45 54 46 53
```

Each pair represents one byte in hexadecimal notation.

### Understanding `fread` and `fwrite`

The function signatures are:

```c
size_t fread(
    void *buffer,
    size_t size,
    size_t count,
    FILE *stream
);

size_t fwrite(
    const void *buffer,
    size_t size,
    size_t count,
    FILE *stream
);
```

Their arguments are:

| Argument | Description |
|---|---|
| `buffer` | Memory containing the data or receiving the data. |
| `size` | Size of each item in bytes. |
| `count` | Number of items to read or write. |
| `stream` | File stream used for the operation. |

Both functions return the number of complete items transferred.

In the example, the item size is `1`. Therefore, the returned item count is also the number of bytes transferred.

A short read does not always indicate an error. It may mean that the end of the file was reached. Use `ferror` to check for a read error and `feof` to check for end-of-file.

### Binary data and portability

Binary I/O transfers bytes without the text-mode translations that may occur when using text streams.

However, writing a C structure directly to a binary file does not automatically create a portable file format.

Structure padding, member representation, byte order and type sizes can vary between implementations.

For portable file formats, define the byte layout explicitly and encode or decode each field.

## 8. Exercises

1. Modify the score processor to calculate the number of students who passed. Use 50 as the passing score.
2. Add a validation rule that rejects names containing only whitespace.
3. Modify the program to display the name of the student with the highest score.
4. Add a test for a file containing a valid record followed by an invalid record. Explain why the program must not print a partial summary.
5. Extend the processor to write the summary to an output file. Check whether writing and closing the output stream succeed.
6. Explain the difference between reading a file one character at a time and reading it in blocks.
7. Explain why copying a file in blocks needs less memory than loading it all at once.

## 9. Knowledge check

1. Why should a program validate file records before processing them?
2. What is the difference between `feof` and `ferror`?
3. What does `fread` return?
4. Why should a program check the return value of `fclose`?
5. Why is `strtol` useful when converting numeric text?
6. What is the difference between text-mode and binary-mode file access?
7. Why is writing a C structure directly to a binary file not always portable?
8. Why should a program avoid reporting a successful summary when one record is invalid?

## Further reading

- [C input/output functions](https://en.cppreference.com/w/c/io)
- [C `fread`](https://en.cppreference.com/w/c/io/fread)
- [C `fwrite`](https://en.cppreference.com/w/c/io/fwrite)
- [C `strtol`](https://en.cppreference.com/w/c/string/byte/strtol)
- [C file status functions](https://en.cppreference.com/w/c/io/feof)

## Next lesson

In the next lesson, you will explore the **[File Processor project](12-file-processor.md)**. You will apply record validation, memory management, error handling and testing to build a complete program.
