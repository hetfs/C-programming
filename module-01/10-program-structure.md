# Understanding a C Program

Learn what each part of your first program does.

## Learning Objectives

By the end of this lesson, you should be able to:

- Identify the main parts of a C program.
- Explain `#include` and `main`.
- Recognize statements, blocks, and comments.
- Explain how a program reports its exit status.

## Prerequisites

Complete [Your First C Program](09-first-program.md).

## The Program

```c
#include <stdio.h>

int main(void)
{
    printf("Hello, World!\n");
    return 0;
}
```

## Include Directives

`#include <stdio.h>` is a preprocessor directive. It makes declarations from the standard input/output header available, including the declaration of `printf`.

The compiler needs a function's declaration to check how you call it.

## The Main Function

In a hosted C program — one running under an operating system — execution begins at `main`.

| Part | Meaning |
|---|---|
| `int` | The function returns an integer |
| `main` | The function's name |
| `void` | It takes no parameters |

The braces `{ }` mark the beginning and end of the function body.

## Statements and Blocks

A statement is an instruction, such as a call to `printf`. Simple statements end with a semicolon (`;`); preprocessor directives such as `#include` do not.

Braces group statements into a **block**, used in functions and control structures:

```c
{
    printf("Welcome!\n");
    printf("Learning C is practical.\n");
}
```

## Return Statement and Exit Status

`return` ends a function and provides its result. In `main`, returning `0` indicates successful termination. You can also use `EXIT_SUCCESS` and `EXIT_FAILURE`, defined in `<stdlib.h>`, for portable termination.

```c
#include <stdlib.h>

int main(void)
{
    return EXIT_FAILURE;
}
```

Scripts and other programs can read a program's exit status to determine whether it succeeded. After running the program, inspect the status immediately:

**Linux and macOS:**

```bash
echo $?
```

**Windows (PowerShell 7):**

```powershell
$LASTEXITCODE
```

A zero status indicates success; a nonzero status generally indicates failure.

## Comments

Comments explain parts of your source code. The compiler does not treat them as executable statements.

```c
// A single-line comment.

/*
 * A multi-line comment.
 * It can span several lines.
 */
```

Use comments to explain decisions and non-obvious behavior, not to repeat what the code already makes clear.

## Exercises

1. Add a multi-line comment describing the purpose of `hello.c`.
2. Remove the closing brace of `main`, compile, and read the error. Restore the brace afterward.
3. Include `<stdlib.h>`, change `return 0;` to `return EXIT_FAILURE;`, compile and run the program, then inspect its exit status.

## Knowledge Check

1. What does `#include <stdio.h>` do?
2. Where does execution begin in a hosted C program?
3. What does `return 0;` from `main` indicate?
4. How can another program determine whether your program succeeded?

## Further Reading

- [C Language Reference](https://en.cppreference.com/w/c)
- [C Input/Output Library](https://en.cppreference.com/w/c/io)

### Next Lesson

[Variables, Data Types, and Operators](11-variables.md)

Learn how to store values, work with data types, and perform calculations in C.
