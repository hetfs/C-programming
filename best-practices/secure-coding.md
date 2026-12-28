# Secure Coding and Defensive Programming

Secure coding means handling data and resources safely to reduce defects and security vulnerabilities. Defensive programming anticipates invalid input, unexpected conditions, and failures. These practices matter even in small programs.

Apply each practice as the relevant language feature is introduced. Memory management, for example, becomes especially important when studying pointers and dynamic allocation.

## 1. Validate Input

Never assume input is valid. Check its format, range, length, and whether it can be processed safely.

Checking the return value of `scanf` detects some input failures, but it does not make every conversion safe. For example, converting a numeric value outside the range of the destination type with `%d` can cause undefined behavior.

For robust integer input, read a line with `fgets` and convert it with `strtol`:

```c
#include <ctype.h>
#include <errno.h>
#include <limits.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int main(void)
{
    char input[100];
    char *end;
    long parsed;

    printf("Enter an age: ");

    if (fgets(input, sizeof input, stdin) == NULL) {
        fprintf(stderr, "Unable to read input.\n");
        return EXIT_FAILURE;
    }

    if (strchr(input, '\n') == NULL && !feof(stdin)) {
        int ch;

        while ((ch = getchar()) != '\n' && ch != EOF) {
        }

        fprintf(stderr, "Input is too long.\n");
        return EXIT_FAILURE;
    }

    errno = 0;
    parsed = strtol(input, &end, 10);

    if (end == input || errno == ERANGE ||
        parsed < INT_MIN || parsed > INT_MAX) {
        fprintf(stderr, "Invalid age.\n");
        return EXIT_FAILURE;
    }

    while (isspace((unsigned char)*end)) {
        end++;
    }

    if (*end != '\0') {
        fprintf(stderr, "Unexpected characters in input.\n");
        return EXIT_FAILURE;
    }

    if (parsed < 0 || parsed > 150) {
        fprintf(stderr, "Age is outside the accepted range.\n");
        return EXIT_FAILURE;
    }

    printf("Age: %ld\n", parsed);
    return EXIT_SUCCESS;
}
```

This example checks:

- Whether input was read successfully.
- Whether the input fits the buffer.
- Whether at least one digit was converted.
- Whether conversion caused a range error.
- Whether the result fits in an `int`.
- Whether unexpected characters remain.
- Whether the value satisfies the application's requirements.

Reject invalid input rather than silently accepting or modifying it.

## 2. Check Array and Buffer Bounds

Accessing an array outside its bounds causes undefined behavior and can create security vulnerabilities. Use an index type and size type consistently:

```c
#include <stddef.h>
#include <stdio.h>

int main(void)
{
    int values[] = {10, 20, 30, 40, 50};

    size_t index = 2;
    size_t array_size = sizeof values / sizeof values[0];

    if (index < array_size) {
        printf("%d\n", values[index]);
    }

    return 0;
}
```

When an index comes from signed input, validate that it is non-negative before converting it to `size_t`.

For character buffers, ensure there is enough space for the data and the terminating null character. Never assume input fits a fixed-size buffer.

## 3. Manage Memory Safely

When using dynamic memory:

- Check whether allocation succeeds.
- Access only memory within the allocated object.
- Do not use memory after it is released.
- Release memory when it is no longer needed.
- Never free the same allocation twice.
- Track which part of the program owns each allocation.
- Ensure allocation-size calculations cannot overflow.

```c
#include <stdio.h>
#include <stdlib.h>

int main(void)
{
    int *values = malloc(10 * sizeof *values);

    if (values == NULL) {
        fprintf(stderr, "Memory allocation failed.\n");
        return EXIT_FAILURE;
    }

    /* Use the allocated memory. */

    free(values);
    values = NULL;

    return EXIT_SUCCESS;
}
```

Setting a pointer to `NULL` after `free` prevents that pointer from retaining the old address. It does not update other pointers to the same allocation.

## 4. Handle Errors Explicitly

Functions can fail. Check their return values and respond appropriately.

```c
#include <stdio.h>
#include <stdlib.h>

int main(void)
{
    FILE *file = fopen("data.txt", "r");

    if (file == NULL) {
        perror("Unable to open file");
        return EXIT_FAILURE;
    }

    /* Read or process the file. */

    if (fclose(file) == EOF) {
        perror("Unable to close file");
        return EXIT_FAILURE;
    }

    return EXIT_SUCCESS;
}
```

Check the results of reading, writing, and closing files when their success matters. Do not continue using resources that were not successfully acquired. Provide useful error messages without exposing sensitive information.

## 5. Avoid Undefined Behavior

Undefined behavior means the C standard places no requirements on what happens. The compiler is not required to detect or report it. Its effects can vary with compiler, optimization settings, and environment.

Common causes include:

- Accessing an array outside its bounds
- Dereferencing a null or invalid pointer
- Reading an uninitialized automatic variable
- Integer division or remainder by zero
- Accessing an object outside its lifetime
- Signed integer overflow
- Modifying a string literal

### Division and Remainder by Zero

Check the divisor before dividing or taking a remainder:

```c
#include <stdio.h>

int main(void)
{
    int dividend = 10;
    int divisor = 2;

    if (divisor != 0) {
        int result = dividend / divisor;
        int remainder = dividend % divisor;

        printf("Result: %d\n", result);
        printf("Remainder: %d\n", remainder);
    }

    return 0;
}
```

### Signed Integer Overflow

A signed integer has a limited representable range. A result outside that range causes undefined behavior.

Check the value before incrementing:

```c
#include <limits.h>
#include <stdio.h>

int main(void)
{
    int value = INT_MAX;

    if (value < INT_MAX) {
        value++;
    } else {
        printf("The value cannot be increased safely.\n");
    }

    return 0;
}
```

Check arithmetic boundaries before performing operations that could overflow. Never rely on undefined behavior producing a particular result.

## 6. Use Safe Arithmetic

Validate values before operations that could overflow.

For adding two non-negative integers:

```c
#include <limits.h>
#include <stdbool.h>

bool can_add_nonnegative(int a, int b)
{
    return a >= 0 && b >= 0 && a <= INT_MAX - b;
}
```

The function first checks that both operands are non-negative. It then checks whether their sum fits in an `int`.

Other operand combinations require checks for both upper and lower limits.

Check multiplication when calculating allocation sizes:

```c
#include <stdint.h>
#include <stdlib.h>

int main(void)
{
    size_t count = 10;

    if (count > SIZE_MAX / sizeof(int)) {
        return EXIT_FAILURE;
    }

    int *values = malloc(count * sizeof *values);

    if (values == NULL) {
        return EXIT_FAILURE;
    }

    /* Use the allocated memory. */

    free(values);
    return EXIT_SUCCESS;
}
```

Valid individual inputs do not guarantee that the combined result can be represented.

## 7. Protect Format Strings

Never use untrusted input as a format string. Format strings control how functions such as `printf` interpret their arguments.

Unsafe:

```c
printf(user_input);
```

Safer:

```c
printf("%s", user_input);
```

Use a constant format string and pass external data as an argument. This prevents input containing format specifiers from being interpreted as instructions to the formatting function.

## 8. Apply the Principle of Least Privilege

Request only the permissions and resources a program needs. Avoid unnecessary access to files, directories, processes, and system resources.

Use appropriate file permissions and validate file paths. Do not run programs with elevated privileges unless they genuinely require them.

## 9. Use Compiler Warnings and Testing

Compile with:

```bash
clang -std=c17 -Wall -Wextra -Wpedantic program.c -o program
```

Understand and resolve warnings rather than ignoring them. As the course progresses, use additional tools where appropriate:

- **AddressSanitizer (ASan)** detects many memory access errors.
- **UndefinedBehaviorSanitizer (UBSan)** detects several forms of undefined behavior.
- **Automated tests** check normal, boundary, and failure cases.

Sanitizers help identify defects during instrumented program execution. Their support depends on the compiler, target platform, and installed runtime.

See [Sanitizer Support and Usage](sanitizers.md) for platform guidance, compiler commands, CMake integration, and troubleshooting.

Testing does not prove that a program is free from defects, but it helps identify problems before they reach users.

## 10. Security Review Checklist

Before considering a program complete, ask:

- Are external inputs validated?
- Are array and buffer accesses within bounds?
- Are pointers valid before use?
- Are memory allocations checked?
- Are resources released correctly?
- Are function return values checked?
- Are arithmetic operations protected against overflow?
- Are format strings constant and trusted?
- Does the program avoid undefined behavior?
- Are compiler warnings understood and resolved?
- Has the program been tested with normal, boundary, and invalid inputs?
- Does it request only necessary permissions?

## Further Reading

- [SEI CERT C Coding Standard](https://wiki.sei.cmu.edu/confluence/display/c)
- [CWE: Common Weakness Enumeration](https://cwe.mitre.org/)
- [OWASP Secure Coding Practices](https://owasp.org/www-project-secure-coding-practices-quick-reference-guide/)
- [Clang AddressSanitizer](https://clang.llvm.org/docs/AddressSanitizer.html)
- [Clang UndefinedBehaviorSanitizer](https://clang.llvm.org/docs/UndefinedBehaviorSanitizer.html)
