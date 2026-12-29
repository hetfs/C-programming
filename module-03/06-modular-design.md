# Modular design

Divide a program into components with clear responsibilities and interfaces.

## Learning objectives

By the end of this lesson, you should be able to:

- Separate a module's interface from its implementation.
- Keep private details inside a source file.
- Recognize cohesion, coupling, and circular dependencies.
- Build and test a modular program.

## Prerequisites

- [Header and source files](../module-01/14-header-source-files.md)
- [Testing](../module-01/16-testing.md)
- [Preprocessor and macros](05-preprocessor.md)

## Modules

A module is a part of a program with a specific responsibility. In C,
a module is commonly organized into a header file and a source file.

- The **header** defines the interface: declarations that other parts
  of the program need, together with their usage requirements.
- The **source file** contains the implementation: function definitions
  and private helper functions.

A well-designed module has high **cohesion**, meaning its contents
belong together, and low **coupling**, meaning it depends as little
as practical on the internal details of other modules.

## A calculator module

Consider a calculator that supports addition and division.

The project has four files:

```text
calculator/
├── calculator.h        interface
├── calculator.c        implementation
├── main.c              application
└── test_calculator.c   tests
```

### Define the interface

Create `calculator.h`:

```c
#ifndef CALCULATOR_H
#define CALCULATOR_H

#include <stdbool.h>

/*
 * Return true on success.
 * Return false on failure and leave *result unchanged.
 *
 * The caller must provide a valid pointer to a writable int.
 */
bool calc_add(int first, int second, int *result);
bool calc_divide(int dividend, int divisor, int *result);

#endif
```

The header declares the functions without exposing their
implementations.

The functions return a `bool` to report success or failure. The
calculated value is written through the `result` pointer.

This separates the operation's status from its result. A calculated
value of `0` is therefore different from an operation that fails.

### Implement the module

Create `calculator.c`:

```c
#include "calculator.h"

#include <limits.h>
#include <stddef.h>

/* Private helper: available only within this source file. */
static bool add_overflows(int first, int second)
{
    return (second > 0 && first > INT_MAX - second) ||
           (second < 0 && first < INT_MIN - second);
}

bool calc_add(int first, int second, int *result)
{
    if (result == NULL || add_overflows(first, second)) {
        return false;
    }

    *result = first + second;
    return true;
}

bool calc_divide(int dividend, int divisor, int *result)
{
    if (result == NULL || divisor == 0 ||
        (dividend == INT_MIN && divisor == -1)) {
        return false;
    }

    *result = dividend / divisor;
    return true;
}
```

The implementation includes its own header. This allows the compiler
to check that the function definitions match their declarations.

The `add_overflows` function checks whether addition would exceed
the range of `int` before performing the operation.

The division function checks two invalid cases:

- Division by zero.
- Dividing `INT_MIN` by `-1`, because the mathematical result cannot
  be represented by an `int`.

Both public functions check the output pointer before writing to it.
If an operation fails, the output value remains unchanged.

### Understand private functions

The `static` keyword gives `add_overflows` internal linkage.

This means the function can be used within `calculator.c`, but other
translation units cannot refer to it through the linker.

Private helper functions keep implementation details out of the
public interface.

### Use the module

Create `main.c`:

```c
#include <stdio.h>
#include <stdlib.h>

#include "calculator.h"

int main(void)
{
    int sum;
    int quotient;

    if (!calc_add(20, 5, &sum) ||
        !calc_divide(20, 5, &quotient)) {
        fputs("Calculation failed\n", stderr);
        return EXIT_FAILURE;
    }

    printf("Sum: %d\n", sum);
    printf("Quotient: %d\n", quotient);

    return EXIT_SUCCESS;
}
```

The application includes `calculator.h` and calls the public
functions. It does not need to know how the calculations are
implemented.

The address operator (`&`) passes the address of each result
variable to the function.

## Write tests for the module

Create `test_calculator.c`:

```c
#include <limits.h>
#include <stddef.h>
#include <stdio.h>
#include <stdlib.h>

#include "calculator.h"

static int check_result(const char *name, bool passed)
{
    if (!passed) {
        fprintf(stderr, "FAIL: %s\n", name);
        return 1;
    }

    printf("PASS: %s\n", name);
    return 0;
}

int main(void)
{
    int failures = 0;
    int result = 7;

    failures += check_result(
        "addition",
        calc_add(20, 5, &result) && result == 25
    );

    failures += check_result(
        "division",
        calc_divide(20, 5, &result) && result == 4
    );

    failures += check_result(
        "negative division",
        calc_divide(-20, 5, &result) && result == -4
    );

    failures += check_result(
        "INT_MAX boundary",
        calc_add(INT_MAX, 0, &result) && result == INT_MAX
    );

    failures += check_result(
        "INT_MIN boundary",
        calc_add(INT_MIN, 0, &result) && result == INT_MIN
    );

    result = 7;

    failures += check_result(
        "positive addition overflow",
        !calc_add(INT_MAX, 1, &result) && result == 7
    );

    failures += check_result(
        "negative addition overflow",
        !calc_add(INT_MIN, -1, &result) && result == 7
    );

    failures += check_result(
        "division by zero",
        !calc_divide(1, 0, &result) && result == 7
    );

    failures += check_result(
        "unrepresentable division",
        !calc_divide(INT_MIN, -1, &result) && result == 7
    );

    failures += check_result(
        "null addition output",
        !calc_add(1, 2, NULL)
    );

    failures += check_result(
        "null division output",
        !calc_divide(10, 2, NULL)
    );

    if (failures != 0) {
        fprintf(stderr, "%d test(s) failed.\n", failures);
        return EXIT_FAILURE;
    }

    puts("All tests passed.");
    return EXIT_SUCCESS;
}
```

The `check_result` function reports whether an individual test passes
or fails. It returns a failure count that the test program adds to
`failures`.

The tests cover:

- Ordinary addition and division.
- Negative division.
- The `INT_MAX` and `INT_MIN` boundaries.
- Positive and negative addition overflow.
- Division by zero.
- An unrepresentable division result.
- Null output pointers.
- Preservation of the output value when an operation fails.

The test program uses explicit checks instead of `assert()`. This
means the checks are not disabled when `NDEBUG` is defined.

## Build and test

You must compile the source files together because the application
and test program both depend on the calculator implementation.

### Linux and macOS

Build the application:

```bash
clang -std=c17 -Wall -Wextra -Wpedantic \
    main.c calculator.c -o calculator
```

Build the test program:

```bash
clang -std=c17 -Wall -Wextra -Wpedantic \
    test_calculator.c calculator.c -o test_calculator
```

Run both programs:

```bash
./calculator
./test_calculator
```

### Windows (PowerShell 7)

Build the application:

```powershell
clang -std=c17 -Wall -Wextra -Wpedantic `
    main.c calculator.c -o calculator.exe
```

Build the test program:

```powershell
clang -std=c17 -Wall -Wextra -Wpedantic `
    test_calculator.c calculator.c -o test_calculator.exe
```

Run both programs:

```powershell
.\calculator.exe
.\test_calculator.exe
```

### Expected output

The application displays:

```text
Sum: 25
Quotient: 4
```

The test program displays:

```text
PASS: addition
PASS: division
PASS: negative division
PASS: INT_MAX boundary
PASS: INT_MIN boundary
PASS: positive addition overflow
PASS: negative addition overflow
PASS: division by zero
PASS: unrepresentable division
PASS: null addition output
PASS: null division output
All tests passed.
```

The exact output should match the test names and results above.

### Run with sanitizers

Clang supports sanitizers that can detect certain runtime problems,
including memory errors and undefined behavior.

On systems where the Clang sanitizer runtimes are available, build
the test program with:

```bash
clang -std=c17 -Wall -Wextra -Wpedantic \
    -fsanitize=address,undefined \
    -fno-omit-frame-pointer \
    test_calculator.c calculator.c -o test_calculator
```

Run it:

```bash
./test_calculator
```

A successful run should complete all tests without sanitizer
diagnostics.

Sanitizers complement tests. They do not prove that a program is
free from every defect.

### Understand the compiler commands

| Option | Purpose |
|---|---|
| `-std=c17` | Selects the C17 language standard. |
| `-Wall` | Enables a broad set of common warnings. |
| `-Wextra` | Enables additional warnings. |
| `-Wpedantic` | Warns about non-standard language extensions. |
| `-fsanitize=address,undefined` | Enables AddressSanitizer and UndefinedBehaviorSanitizer. |
| `-fno-omit-frame-pointer` | Preserves frame pointers for better diagnostic stack traces. |
| `-o` | Specifies the output executable name. |

Headers are included by source files. They are not compiled as
independent program files.

## Dependencies

A module often depends on other modules to perform its work.

Make dependencies visible through:

- `#include` directives.
- Function parameters.
- Return values.
- Clearly defined interfaces.

Avoid shared global variables as a way to communicate between
modules. They hide dependencies and make behavior harder to test.

### Circular dependencies

A circular dependency occurs when two modules depend on each other.

For example:

```text
module_a.h
    |
    v
module_b.h
    |
    v
module_a.h
```

Circular dependencies can make interfaces difficult to understand
and maintain.

You can often break a cycle by:

- Moving shared declarations into a third header.
- Introducing a higher-level module that coordinates both modules.
- Passing required data through function parameters instead of
  including unrelated implementation details.

Design interfaces so that dependencies flow in a clear direction.

## Common mistakes

- Mixing unrelated responsibilities in one module.
- Putting every function definition in a header.
- Defining ordinary external functions in headers included by
  multiple source files.
- Including a `.c` file instead of compiling it separately.
- Exposing private helper functions unnecessarily.
- Using shared global variables to hide dependencies.
- Creating circular dependencies between modules.
- Creating many tiny modules without a clear design benefit.
- Returning a special numeric value to represent failure when that
  value could also be a valid result.

## Exercises

1. Add `calc_subtract` with overflow checks and tests.
2. Add `calc_multiply` with overflow checks and tests.
3. Move score and age validation into a separate `validation` module.
4. Draw your program's include dependencies and identify any cycles.
5. Add a test that verifies the output value remains unchanged when
   each new operation fails.

## Knowledge check

1. What belongs in a header file?
2. What belongs in a source file?
3. What does `static` do to a file-scope function?
4. How do cohesion and coupling differ?
5. What is a circular dependency?
6. Why should a module expose an interface instead of its
   implementation details?
7. Why should a function return success separately from its result?
8. Why should tests include boundary and failure conditions?

## Further reading

- [Storage duration and linkage](https://en.cppreference.com/w/c/language/storage_duration)
- [C language overview](https://en.cppreference.com/w/c)
- [Coding style](../best-practices/coding-style.md)
- [Secure coding](../best-practices/secure-coding.md)

## Next lesson

In the next lesson, you will explore **[Opaque types](07-opaque-types.md)**.
You will learn to hide a structure's representation, expose controlled
operations, and manage access to data through a module's interface.
