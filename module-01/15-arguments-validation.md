# Arguments, Input Validation, and Exit Status

Receive command-line arguments, validate them, and report the outcome.

## Learning objectives

By the end of this lesson, you should be able to:

- Access arguments with `argc` and `argv`.
- Convert text to numbers and reject invalid input.
- Report errors to `stderr` and return standard exit statuses.

## Prerequisites

- [Variables, data types, and operators](11-variables-operators.md)
- [Functions, scope, and recursion](13-functions.md)
- [Header and source files](14-header-source-files.md)

## Command-line arguments

Arguments are values passed to a program when it starts:

```bash
./converter c-to-f 25.0
```

The `main` function can receive these arguments through two parameters:

```c
int main(int argc, char *argv[])
```

- `argc` is the number of command-line arguments, including the program name.
- `argv` is an array of pointers to the argument strings.
- `argv[argc]` is a null pointer that marks the end of the argument list.

For the example command:

| Expression | Value |
|---|---|
| `argc` | `3` |
| `argv[0]` | `"./converter"` |
| `argv[1]` | `"c-to-f"` |
| `argv[2]` | `"25.0"` |

Check `argc` before accessing the arguments:

```c
if (argc != 3) {
    fprintf(stderr, "Usage: converter <c-to-f|f-to-c> <temperature>\n");
    return EXIT_FAILURE;
}
```

The program expects exactly three arguments, including its name. If the number is incorrect, it displays a usage message and returns a failure status.

Send error messages to `stderr` so they remain separate from normal program output, which is usually sent to `stdout`.

## Convert and validate numbers

Command-line arguments arrive as strings. Before performing calculations, the program must convert the temperature argument into a numeric value.

The `strtod` function, declared in `<stdlib.h>`, converts a string to a `double`. It also provides an end pointer that identifies where the conversion stopped.

```c
char *end = NULL;
errno = 0;

double temperature = strtod(argv[2], &end);
```

The `end` pointer helps determine whether the entire argument represents a valid number.

| Check | What it detects |
|---|---|
| `end == argv[2]` | No number was converted, such as `abc`. |
| `*end != '\0'` | Extra characters remain, such as `25abc`. |
| `errno == ERANGE` | The converted value is outside the representable range. |
| `!isfinite(temperature)` | The result is infinity or NaN. |

The example uses `errno`, declared in `<errno.h>`, and `isfinite`, declared in `<math.h>`.

Set `errno` to `0` before calling `strtod` so that an earlier error does not affect the range check.

The function accepts leading whitespace, but the `*end != '\0'` check rejects trailing characters, including trailing whitespace. This example deliberately requires the argument to contain only a number.

Avoid `atoi` and `atof` for input validation. They do not provide reliable ways to detect invalid or out-of-range input.

## Exit status

An exit status tells the operating system whether a program completed successfully.

C provides two standard macros in `<stdlib.h>`:

- `EXIT_SUCCESS` indicates successful program termination.
- `EXIT_FAILURE` indicates unsuccessful program termination.

Use them when returning from `main`:

```c
return EXIT_SUCCESS;
```

```c
return EXIT_FAILURE;
```

A successful operation should return `EXIT_SUCCESS`. Invalid input or an unsuccessful operation should return `EXIT_FAILURE`.

## Unit converter

In the `unit-converter` folder from Lesson 14, replace `main.c` with the following program:

```c
#include <errno.h>
#include <math.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#include "convert.h"

int main(int argc, char *argv[])
{
    if (argc != 3) {
        fprintf(stderr, "Usage: converter <c-to-f|f-to-c> <temperature>\n");
        return EXIT_FAILURE;
    }

    char *end = NULL;
    errno = 0;

    double temperature = strtod(argv[2], &end);

    if (end == argv[2] || *end != '\0' || errno == ERANGE ||
        !isfinite(temperature)) {
        fprintf(stderr, "Error: invalid temperature.\n");
        return EXIT_FAILURE;
    }

    double result;
    double minimum;

    if (strcmp(argv[1], "c-to-f") == 0) {
        minimum = -273.15;
        result = celsius_to_fahrenheit(temperature);
    } else if (strcmp(argv[1], "f-to-c") == 0) {
        minimum = -459.67;
        result = fahrenheit_to_celsius(temperature);
    } else {
        fprintf(stderr, "Error: unsupported conversion.\n");
        return EXIT_FAILURE;
    }

    if (temperature < minimum) {
        fprintf(stderr, "Error: temperature is below absolute zero.\n");
        return EXIT_FAILURE;
    }

    if (!isfinite(result)) {
        fprintf(stderr, "Error: result is out of range.\n");
        return EXIT_FAILURE;
    }

    printf("Result: %.2f\n", result);
    return EXIT_SUCCESS;
}
```

The program uses several standard library functions:

- `strtod` converts the temperature argument into a `double`.
- `strcmp`, from `<string.h>`, compares the conversion option with the expected strings. It returns `0` when the strings match.
- `isfinite`, from `<math.h>`, checks whether a floating-point value is finite.
- `fprintf`, from `<stdio.h>`, writes error messages to `stderr`.

The program also checks that the temperature does not fall below absolute zero:

- Celsius: `-273.15`
- Fahrenheit: `-459.67`

Finally, it checks that the conversion result is finite before displaying it.

## Build and run

Compile both source files because the program uses the conversion functions defined in `convert.c`.

**Linux and macOS:**

```bash
clang -std=c17 -Wall -Wextra -Wpedantic main.c convert.c -o converter
./converter c-to-f 25.0
echo $?
```

**Windows (PowerShell 7):**

```powershell
clang -std=c17 -Wall -Wextra -Wpedantic main.c convert.c -o converter.exe
.\converter.exe c-to-f 25.0
$LASTEXITCODE
```

Expected output:

```text
Result: 77.00
0
```

The `0` indicates successful execution.

If the program encounters an error, it displays an error message and returns `EXIT_FAILURE`. The exact numeric value of that status is implementation-defined, so check for success or failure rather than relying on a particular nonzero value.

## Common mistakes

- Reading `argv` elements before checking `argc`.
- Assuming command-line arguments are already numeric.
- Ignoring conversion errors or extra characters.
- Using `atoi` or `atof` when input validation is required.
- Forgetting to reset `errno` before calling `strtod`.
- Returning success after an operation fails.
- Forgetting to include the source file containing the required function definitions when compiling.

## Exercises

1. Run the converter with `abc`, `25abc`, and `-300`. Record each error message and exit status.
2. Try a very large value, such as `1e309`, and observe how your implementation handles a value outside the range of its `double` type. The exact range depends on the implementation.
3. Run the converter with an unsupported conversion option, such as `k-to-c`.
4. Change the program to accept several temperatures in one run.

## Knowledge Check

1. What do `argc` and `argv` hold?
2. Why should you check `argc` before accessing an argument?
3. What does the `end` pointer tell you after calling `strtod`?
4. Why should you reset `errno` before calling `strtod`?
5. What is the difference between `stdout` and `stderr`?
6. What do `EXIT_SUCCESS` and `EXIT_FAILURE` represent?

## Further Reading

- [The main function](https://en.cppreference.com/w/c/language/main_function)
- [`strtod`](https://en.cppreference.com/w/c/string/byte/strtof)
- [`errno`](https://en.cppreference.com/w/c/error/errno)

## Next Lesson

In the next lesson, you will explore **[Testing](16-testing.md)**. You will learn how to verify program behavior using normal, boundary, and invalid inputs, and how to automate tests to catch errors before they reach users.
