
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

`#include <stdio.h>` is a preprocessor directive. It tells the preprocessor to make the contents of the standard input/output header available to the program. This header contains the declaration of `printf`.

A function declaration tells the compiler how a function is expected to be called, including its return type and parameters. The compiler uses this information to check function calls.

## The Main Function

In a hosted C program—one that runs in an environment provided by an operating system—execution begins at `main`.

| Part | Meaning |
|---|---|
| `int` | The function returns an integer |
| `main` | The function's name |
| `void` | It takes no parameters |

The braces `{ }` mark the beginning and end of the function body. The statements inside the braces make up the function's block.

## Statements and Blocks

A statement is an instruction that performs an action, such as calling `printf`.

Most simple statements end with a semicolon (`;`). Preprocessor directives, such as `#include`, do not.

Braces group declarations and statements into a **block**. Blocks are used in functions and control structures:

```c
{
    printf("Welcome!\n");
    printf("Learning C is practical.\n");
}
```

The block above groups two function-call statements. In a complete program, a block like this normally appears inside a function or another control structure.

## Return Statement and Exit Status

The `return` statement ends a function and provides a result to its caller.

In `main`, returning `0` indicates successful program termination. You can also use `EXIT_SUCCESS` and `EXIT_FAILURE`, defined in `<stdlib.h>`, to indicate successful or unsuccessful termination.

```c
#include <stdlib.h>

int main(void)
{
    return EXIT_FAILURE;
}
```

When `main` returns, its return value is made available to the program's execution environment as an exit status. Other programs and scripts can use this status to determine whether the program completed successfully.

After running a program, inspect its exit status immediately:

**Linux and macOS:**

```bash
echo $?
```

**Windows (PowerShell 7):**

```powershell
$LASTEXITCODE
```

A zero status indicates success. A nonzero status generally indicates failure.

## Comments

Comments explain parts of your source code. They are ignored during compilation and do not become executable statements.

C supports two comment styles:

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
2. Remove the closing brace of `main`, compile the program, and read the error message. Restore the brace afterward.
3. Include `<stdlib.h>`, change `return 0;` to `return EXIT_FAILURE;`, compile and run the program, then inspect its exit status.

## Knowledge Check

1. What does `#include <stdio.h>` make available to your program?
2. Where does execution begin in a hosted C program?
3. What does `return 0;` from `main` indicate?
4. How can another program determine whether your program succeeded?

## Further Reading

- [C Language Reference](https://en.cppreference.com/w/c)
- [C Input/Output Library](https://en.cppreference.com/w/c/io)

## Next Lesson

In the next lesson, you will explore **[Variables, Data Types, and Operators](11-variables-operators.md)**. You will learn how to declare and initialize variables, work with common data types, and use operators to perform calculations in C.
