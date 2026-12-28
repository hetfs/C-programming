# 15: Arguments, Input Validation, and Exit Status

Receive command-line arguments, validate them, and report the outcome.

## Learning objectives

By the end of this lesson, you should be able to:

- Access arguments with `argc` and `argv`.
- Convert text to numbers and reject invalid input.
- Report errors to `stderr` and return standard exit statuses.

## Prerequisites

- [Variables, data types, and operators](11-variables-operators.md)
- [Functions, scope, and recursion](13-functions-scope-recursion.md)
- [Header and source files](14-header-source-files.md)

## Command-line arguments

Arguments are values passed to a program when it starts:

```bash
./converter c-to-f 25.0
```

```c
int main(int argc, char *argv[])
```

`argc` is the number of arguments, including the program name. `argv` holds them as strings, followed by a null pointer.

| Expression | Value |
|---|---|
| `argc` | `3` |
| `argv[0]` | `"./converter"` |
| `argv[1]` | `"c-to-f"` |
| `argv[2]` | `"25.0"` |

Check `argc` before reading an argument:

```c
if (argc != 3) {
    fprintf(stderr, "Usage: converter <c-to-f|f-to-c> <temperature>\n");
    return EXIT_FAILURE;
}
```

Send errors to `stderr` so they stay separate from normal output.

## Convert and validate numbers

Arguments are text. `strtod`, from `<stdlib.h>`, converts text to a `double` and records where it stopped in `end`:

```c
char *end = NULL;
errno = 0;
double temperature = strtod(argv[2], &end);
```

| Check | Rejects |
|---|---|
| `end == argv[2]` | No number, such as `abc` |
| `*end != '\0'` | Extra text, as in `25abc` |
| `errno == ERANGE` | A range error |
| `!isfinite(temperature)` | Infinity and NaN |

Set `errno` to 0 first so an earlier error doesn't affect the check. Avoid `atoi` and `atof`, which can't report errors reliably.

## Exit status

`EXIT_SUCCESS` and `EXIT_FAILURE`, from `<stdlib.h>`, report whether the program did what was asked.

## Unit converter

In the `unit-converter` folder from lesson 14, replace `main.c` with:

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

`strcmp`, from `<string.h>`, returns 0 when two strings match.

## Build and run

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

## Common mistakes

- Reading `argv` elements before checking `argc`.
- Ignoring conversion errors or extra characters.
- Returning success after a failure.

## Exercises

1. Run the converter with `abc`, `25abc`, `-300`, and `1e308`. Record each message and exit status.
2. Change the program to accept several temperatures in one run.

## Knowledge Check

1. What do `argc` and `argv` hold?
2. What does `end` tell you after `strtod`?
3. Why write errors to `stderr`?

## Further Reading

- [The main function](https://en.cppreference.com/w/c/language/main_function)
- [`strtod`](https://en.cppreference.com/w/c/string/byte/strtof)
- [`errno`](https://en.cppreference.com/w/c/error/errno)

## Next Lesson

[Testing](16-testing.md)

Learn how to verify program behavior using normal, boundary, and invalid inputs.
