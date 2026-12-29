# File handling

Open, read, write and close files with the C standard library.

## Learning objectives

By the end of this lesson, you should be able to:

- Open files with a suitable mode.
- Read and write text.
- Detect file errors and close streams.
- Distinguish text and binary streams.

## Prerequisites

- [Pointers and addresses](01-pointers.md)
- [Arrays and bounds](02-arrays.md)
- [C strings](04-strings.md)

Work in an empty practice folder, as these examples overwrite files.

## Open a file

C represents an open file as a stream, accessed through a `FILE *`. The functions and type are declared in `<stdio.h>`.

```c
#include <stdio.h>
#include <stdlib.h>

int main(void)
{
    FILE *file = fopen("notes.txt", "r");

    if (file == NULL) {
        perror("notes.txt");
        return EXIT_FAILURE;
    }

    if (fclose(file) == EOF) {
        perror("notes.txt");
        return EXIT_FAILURE;
    }

    return EXIT_SUCCESS;
}
```

`fopen` returns `NULL` when it cannot open a file, so always check the result before using the stream.

The following table shows common file modes:

| Mode   | Access          | Missing file | Existing content |
| ------ | --------------- | ------------ | ---------------- |
| `"r"`  | Read            | Fails        | Kept             |
| `"w"`  | Write           | Created      | Erased           |
| `"wx"` | Write           | Created      | Opening fails    |
| `"a"`  | Write at end    | Created      | Kept             |
| `"r+"` | Read and write  | Fails        | Kept             |
| `"w+"` | Read and write  | Created      | Erased           |
| `"a+"` | Read and append | Created      | Kept             |

The `x` mode modifier, available since C11, requests exclusive creation. When used with `"w"` or `"w+"`, opening fails if the file already exists. This helps prevent accidental overwrites.

The `+` modes allow both reading and writing. However, switching between these operations requires care:

- After writing, call `fflush` or a file-positioning function such as `fseek` before reading.
- After reading, call a file-positioning function before writing, unless the read operation reached the end of the file.

## Write to a file

Use `fprintf` to write formatted output to a stream.

```c
#include <stdio.h>
#include <stdlib.h>

int main(void)
{
    FILE *file = fopen("notes.txt", "w");

    if (file == NULL) {
        perror("notes.txt");
        return EXIT_FAILURE;
    }

    int status = EXIT_SUCCESS;

    if (fprintf(file, "Name: Ada\nScore: %d\n", 95) < 0) {
        perror("notes.txt");
        status = EXIT_FAILURE;
    }

    if (fclose(file) == EOF) {
        perror("notes.txt");
        status = EXIT_FAILURE;
    }

    return status;
}
```

`fprintf` works like `printf`, but writes to a specified stream.

`fputs(text, file)` writes a string without automatically adding a newline. It returns `EOF` if an output error occurs.

To add content without replacing the existing file, open it with `"a"`.

## Read lines

Use `fgets` to read text from a file one line at a time.

```c
#include <stdio.h>
#include <stdlib.h>

int main(void)
{
    FILE *file = fopen("notes.txt", "r");

    if (file == NULL) {
        perror("notes.txt");
        return EXIT_FAILURE;
    }

    char line[100];
    int status = EXIT_SUCCESS;

    while (fgets(line, sizeof line, file) != NULL) {
        if (fputs(line, stdout) == EOF) {
            status = EXIT_FAILURE;
            break;
        }
    }

    if (ferror(file)) {
        perror("notes.txt");
        status = EXIT_FAILURE;
    }

    if (fclose(file) == EOF) {
        perror("notes.txt");
        status = EXIT_FAILURE;
    }

    return status;
}
```

`fgets` reads at most one less than the buffer capacity and adds a null terminator when it successfully reads characters.

It returns `NULL` when it reaches the end of the file or encounters a read error. Use `ferror` to distinguish a read error from normal end-of-file.

A line longer than the buffer may arrive in multiple pieces. See [C strings](04-strings.md#read-a-line) for more information about reading lines.

## Read characters

Use `fgetc` to read one character at a time.

```c
int character;

while ((character = fgetc(file)) != EOF) {
    putchar(character);
}
```

`fgetc` returns the next character as an `unsigned char` converted to `int`, or `EOF` when it reaches the end of the file or encounters a read error.

Store the result in an `int`, not a `char`, so that `EOF` remains distinguishable from every possible character value.

Check `ferror(file)` after the loop to determine whether a read error occurred.

`fscanf` can also read formatted input, but handling malformed input requires care. For more reliable input processing, consider reading lines first and then converting their contents.

## Close a file

Use `fclose` to close an open stream. It flushes buffered output and releases the resources associated with the stream.

Follow these rules:

- Close each successfully opened stream once.
- Never pass `NULL` to `fclose`.
- Check the return value because buffered output can fail during closing.
- Do not use the stream afterwards, even if `fclose` reports an error.

`fclose` returns `0` on success and `EOF` if an error occurs. Regardless of the result, the stream is no longer available for further operations.

## Text and binary streams

C supports two types of file streams: text and binary.

Text streams may translate data between the program's representation and the external file representation. For example, some systems translate newline characters when reading or writing text files.

Binary streams do not perform the text-mode translations that some implementations apply. They are intended for byte-oriented data, although some aspects of the external file representation remain implementation-defined.

To open a binary file, include `b` in the mode:

- `"rb"` opens a file for binary reading.
- `"wb"` opens a file for binary writing.
- `"ab"` opens a file for binary appending.

Use `fread` and `fwrite` to transfer blocks of bytes between memory and a binary stream.

Remember that file contents are not automatically null-terminated strings. Do not treat arbitrary binary data as a C string.

## File paths

A relative path such as `"data/records.txt"` starts from the program's current working directory.

The current working directory may differ from the directory containing the executable or source file. Keep this distinction in mind when opening files from your programs.

## Exercises

1. Write three lines to `notes.txt` and read them back.
2. Append a fourth line without erasing the existing content.
3. Read the file with `fgetc` and count its newline characters.
4. Attempt to open a missing file for reading and observe the error.
5. Open a file with `"wx"` twice. Explain why the second attempt fails.

## Knowledge check

1. What does `fopen` return when it cannot open a file?
2. How do `"w"`, `"wx"` and `"a"` differ?
3. Why does `fgetc` return an `int` instead of a `char`?
4. Why should you check the result of `fclose` after writing?
5. How do text and binary streams differ?

## Further reading

- [`fopen`](https://en.cppreference.com/w/c/io/fopen)
- [`fclose`](https://en.cppreference.com/w/c/io/fclose)
- [`fgets`](https://en.cppreference.com/w/c/io/fgets)
- [`fread`](https://en.cppreference.com/w/c/io/fread)

## Next lesson

In the next lesson, you will explore **[File processing and errors](11-file-processing.md)**. You will learn how to process file contents, validate records and handle input and output failures.
