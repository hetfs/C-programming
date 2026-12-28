# Understanding a C Program

Learn what each part of your first program does.

## Learning objectives

By the end of this lesson, you should be able to:

- Identify the main parts of a C program.
- Explain `#include`, `main`, and `return 0`.
- Recognize statements, blocks, and comments.

## Prerequisites

Complete [your first C program](09-first-program.md).

## The program

```c
#include <stdio.h> // Declares input and output functions

int main(void) // Execution starts here
{ // Start of the function body
    printf("Hello, World!\n");
    return 0; // Report success
} // End of the function body
```

## Header files

`#include <stdio.h>` is a preprocessor directive. Before compilation proper, it inserts the contents of the standard input/output header, which declares functions such as `printf`, `scanf`, and `fopen`.

## The main function

`main` is where a hosted C program (one running under an operating system) starts.

| Part | Meaning |
|---|---|
| `int` | The function returns an integer |
| `main` | The function's name |
| `void` | It takes no parameters |

`return 0;` tells the operating system the program succeeded. If execution reaches the end of `main` without a `return`, the result is also 0. This course writes it explicitly.

## Statements and blocks

A statement is an instruction, such as a call to `printf`. Simple statements end with a semicolon (`;`). Directives such as `#include` do not.

Braces `{ }` group statements into a block:

```c
{
    printf("Welcome!\n");
    printf("Learning C is practical.\n");
}
```

## Comments

The compiler ignores comments.

```c
// A single-line comment

/*
 * A multi-line comment.
 */
```

Use comments to explain *why* when the code doesn't make it clear. The comments in the program above explain syntax for learning; avoid such obvious ones in real code.

## Exercises

1. Add a multi-line comment describing the program's purpose.
2. Remove the closing brace, compile, and explain the error. Then restore it.
3. Change `return 0;` to `return 3;` and run the program. Print its exit status with `echo $?` (Linux, macOS) or `$LASTEXITCODE` (PowerShell).

## Knowledge Check

1. Where does execution begin in a hosted C program?
2. What do braces group?
3. What does returning a nonzero value from `main` usually indicate?

## Further Reading

- [C reference](https://en.cppreference.com/w/c)
- [Input/output library](https://en.cppreference.com/w/c/io)

## Next Lesson

Variables and data types.
