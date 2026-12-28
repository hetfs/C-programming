# Header and Source Files

Organize a C program across multiple files.

## Learning objectives

By the end of this lesson, you should be able to:

- Explain the purpose of header (`.h`) and source (`.c`) files.
- Declare functions in headers and define them in source files.
- Protect headers with include guards.
- Compile and link a program with multiple source files.

## Prerequisites

- [Understanding a C program](10-program-structure.md)
- [Functions, Scope, and Recursion](13-functions.md)

## Why separate files?

Large single-file programs are hard to maintain. Headers hold the **declarations** other files need; source files hold the **definitions**.

Inside your `c-learning` folder, create this structure:

```text
unit-converter/
├── main.c      entry point, calls the functions
├── convert.c   function definitions
└── convert.h   function declarations
```

## The header: convert.h

```c
#ifndef CONVERT_H
#define CONVERT_H

double celsius_to_fahrenheit(double celsius);
double fahrenheit_to_celsius(double fahrenheit);

#endif
```

The `#ifndef`, `#define`, and `#endif` lines form an **include guard**. The guard prevents the header's contents from being processed more than once in the same **translation unit**.

A translation unit is the source file after preprocessing, including the contents of the headers it includes. Include guards help prevent repeated declarations within that translation unit.

Give each guard macro a distinct name to avoid conflicts with other headers.

## The source: convert.c

```c
#include "convert.h"

double celsius_to_fahrenheit(double celsius)
{
    return celsius * 9.0 / 5.0 + 32.0;
}

double fahrenheit_to_celsius(double fahrenheit)
{
    return (fahrenheit - 32.0) * 5.0 / 9.0;
}
```

Including its own header lets the compiler check that the function definitions match their declarations.

## The program: main.c

```c
#include <stdio.h>
#include "convert.h"

int main(void)
{
    double celsius = 25.0;
    double fahrenheit = celsius_to_fahrenheit(celsius);

    printf("%.1f Celsius = %.1f Fahrenheit\n", celsius, fahrenheit);
    return 0;
}
```

Use `< >` for standard headers and `" "` for your project's headers. These forms use different header search rules.

## Compile and link

From the `unit-converter` folder:

**Linux and macOS:**

```bash
clang -std=c17 -Wall -Wextra -Wpedantic main.c convert.c -o converter
./converter
```

**Windows (PowerShell 7):**

```powershell
clang -std=c17 -Wall -Wextra -Wpedantic main.c convert.c -o converter.exe
.\converter.exe
```

Expected output:

```text
25.0 Celsius = 77.0 Fahrenheit
```

Clang compiles each `.c` file and links the resulting object code into an executable. You do not compile the header separately.

## Common mistakes

- Defining functions in a header, which can cause duplicate definitions when several source files include it.
- Including a `.c` file instead of its header.
- Forgetting the include guard.
- Declaring a function but never defining it, which can cause a linker error.
- Leaving a source file out of the compile command.

## Exercises

1. In a new folder, declare addition and subtraction functions in `math_utils.h`.
2. Define them in `math_utils.c`, then call both from `main.c` and compile.
3. Compile only `main.c` and explain the linker error.
4. Add `enum { LIMIT = 10 };` inside the guard. Remove the guard lines, include the header twice, and observe the compiler error. Then restore the guard.

## Knowledge Check

1. How do header and source files differ?
2. What is a translation unit?
3. What problem do include guards prevent?
4. Why should a source file include its own header?

## Further Reading

- [Source file inclusion](https://en.cppreference.com/w/c/preprocessor/include)
- [Function declarations](https://en.cppreference.com/w/c/language/function_declaration)
- [Phases of translation](https://en.cppreference.com/w/c/language/translation_phases)

## Next Lesson

In the next lesson, you will explore **[Arguments, Input Validation, and Exit Status](15-arguments-validation.md)**. You will learn how to read command-line arguments, validate input, handle invalid values, and report program outcomes through exit statuses.
