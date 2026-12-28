# C Strings

Represent, compare, copy, and read text safely.

## Learning Objectives

By the end of this lesson, you should be able to:

- Declare strings and explain the null terminator.
- Find a string's length.
- Compare and copy strings.
- Read a line of input safely.

## Prerequisites

- [Pointers and Addresses](01-pointers.md)
- [Arrays and Bounds](02-arrays.md)
- [Pointers and Arrays](03-pointers-and-arrays.md)

## What Is a String?

A string is a sequence of characters terminated by a null character, `'\0'`, and stored in a character array. C does not have a separate built-in string type.

The null character `'\0'` is not the same as the null pointer `NULL`.

```c
char greeting[] = "Hello";               // Six elements, including '\0'
char name[10] = "Binahf";                // Remaining elements are zero
char language[] = {'C', '1', '7', '\0'}; // Terminator written explicitly
char code[3] = "C17";                    // No room for '\0': not a string
```

A string literal used to initialize a character array includes its terminating null character when there is room. If the array size exactly matches the number of characters in the literal, the terminator is not stored. The resulting array is not a valid C string.

## Arrays and String Literals

A character array initialized with a string literal contains a modifiable copy:

```c
char text[] = "C programming";

text[0] = 'c'; // Allowed
```

A pointer can refer directly to a string literal:

```c
const char *literal = "C programming";
```

Do not modify a string literal. Attempting to do so causes undefined behavior. Use `const char *` to prevent accidental modification through the pointer.

Display a string with `printf` or `puts`:

```c
printf("%s\n", text);
puts(text);
```

Both expect a valid null-terminated string. `puts` also writes a newline.

## Find the Length

The `strlen` function, declared in `<string.h>`, returns the number of bytes before the null terminator. It does not include the terminator.

In encodings such as UTF-8, one character can occupy multiple bytes. Therefore, `strlen` does not necessarily return the number of displayed characters.

```c
#include <stdio.h>
#include <string.h>

int main(void)
{
    char language[] = "C17";

    printf("Array size: %zu\n", sizeof language);
    printf("String length: %zu\n", strlen(language));

    return 0;
}
```

Output:

```text
Array size: 4
String length: 3
```

`sizeof` gives the size of the entire array in bytes while `language` is still an array. `strlen` counts the bytes before the terminator.

Calling `strlen` on an array that does not contain a valid terminating null character causes undefined behavior.

## Compare Strings

The `==` operator compares pointer values when used with pointers. It does not compare the contents of two strings.

Use `strcmp`, declared in `<string.h>`, to compare string contents:

```c
if (strcmp(first, second) == 0) {
    puts("The strings are equal.");
}
```

`strcmp` returns:

- `0` when the strings are equal.
- A negative value when the first string sorts before the second.
- A positive value when the first string sorts after the second.

Test the sign of the result, not a specific nonzero value. Comparison is case-sensitive, so `"C"` and `"c"` are different strings.

## Copy Strings

Use `strcpy` to copy a null-terminated string into a character array. The destination must have enough space for every byte, including the terminating null character.

```c
#include <stdio.h>
#include <string.h>

int main(void)
{
    const char *source = "C programming";
    char destination[20];

    if (strlen(source) < sizeof destination) {
        strcpy(destination, source);
        printf("%s\n", destination);
    } else {
        puts("Source is too long.");
    }

    return 0;
}
```

`strcpy` does not check the destination capacity. Copying into an array that is too small causes undefined behavior.

`strncpy` is not a drop-in safe replacement. If the source is as long as or longer than the specified limit, it does not guarantee a terminating null character.

## Read a Line Safely

Use `fgets`, declared in `<stdio.h>`, to read text into a character array. It takes the buffer capacity and reads at most one byte fewer than that capacity, leaving room for the terminating null character.

If a newline fits in the buffer, `fgets` keeps it. It may not read the complete line when the input is longer than the available space.

Never use `gets`. It was removed from the C standard in C11 because it cannot limit how much input it reads.

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int main(void)
{
    char name[50];

    printf("Enter your name: ");

    if (fgets(name, sizeof name, stdin) == NULL) {
        fprintf(stderr, "Unable to read input.\n");
        return EXIT_FAILURE;
    }

    char *newline = strchr(name, '\n');

    if (newline != NULL) {
        *newline = '\0';
    } else {
        int next = getchar();

        if (next == EOF && ferror(stdin)) {
            fprintf(stderr, "Unable to read input.\n");
            return EXIT_FAILURE;
        }

        if (next != '\n' && next != EOF) {
            while (next != '\n' && next != EOF) {
                next = getchar();
            }

            if (ferror(stdin)) {
                fprintf(stderr, "Unable to read input.\n");
                return EXIT_FAILURE;
            }

            fprintf(stderr, "Input is too long.\n");
            return EXIT_FAILURE;
        }
    }

    printf("Hello, %s!\n", name);

    return EXIT_SUCCESS;
}
```

`strchr` returns a pointer to the first occurrence of a character in a string, or `NULL` if it is not found. Here, it locates the newline so the program can replace it with `'\0'`.

If no newline is found, the program reads one more character:

- A newline means the line fitted exactly.
- End-of-file means the input ended without another character.
- Another character means the line is too long.

When the input is too long, the program discards the rest of the line and reports an error. It also checks for input errors rather than treating every end-of-file result as successful input.

## Common Mistakes

- Forgetting to reserve space for `'\0'`.
- Comparing string contents with `==`.
- Modifying a string literal.
- Calling `strlen` on an unterminated character array.
- Copying into a destination that is too small.
- Assuming `fgets` always reads a complete line.

## Exercises

1. Store your name in a character array and print it with its length.
2. Compare two strings and report which sorts first.
3. Count how often a chosen character appears in a string.
4. Write your own `string_length` function without using `strlen`.
5. Reduce the input buffer to 8 bytes and test inputs containing 6, 7, and 8 characters. Identify which inputs fit.

## Knowledge Check

1. What terminates a C string?
2. How do `strlen` and `sizeof` differ?
3. Why should you not compare string contents with `==`?
4. What must be true before calling `strcpy`?
5. How can you detect when `fgets` has not read a complete line?

## Further Reading

- [Null-Terminated Byte Strings](https://en.cppreference.com/w/c/string/byte)
- [`strlen`](https://en.cppreference.com/w/c/string/byte/strlen)
- [`strcmp`](https://en.cppreference.com/w/c/string/byte/strcmp)
- [`strcpy`](https://en.cppreference.com/w/c/string/byte/strcpy)
- [`fgets`](https://en.cppreference.com/w/c/io/fgets)

## Next Lesson

In the next lesson, you will explore **[Object Lifetime](05-object-lifetime.md)**. You will learn how storage duration determines how long objects exist, how object lifetime relates to pointers, and why accessing an object after its lifetime ends is unsafe.
