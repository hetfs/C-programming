# C Coding Style

Consistent conventions for C programs throughout the course. Good style makes programs easier to read, review, debug, and maintain. The C language does not prescribe most of these conventions; they are a project standard.

## 1. General Principles

Write code that is **readable**, **consistent**, **simple**, **maintainable**, and **portable**.

## 2. Naming

| Element | Convention | Example |
|---|---|---|
| Variables | `snake_case` | `temperature_value` |
| Functions | `snake_case` | `convert_temperature` |
| Structure tags | `snake_case` | `struct student_record` |
| Enumerators | `UPPER_SNAKE_CASE` | `STATUS_SUCCESS` |
| Macros | `UPPER_SNAKE_CASE` | `MAX_BUFFER_SIZE` |
| Files | lowercase with hyphens | `temperature-converter.c` |

Use descriptive names. Short names such as `i` are fine for small, familiar scopes like loop counters.

## 3. Indentation and Formatting

- Use four spaces, not tabs.
- Keep lines within 80 characters.
- Put spaces around binary operators and after commas.

```c
int result = first_value + second_value;
printf("%d %d\n", first_value, second_value);
```

Always use braces for control structures, including single-statement bodies:

```c
if (temperature > 30) {
    printf("High temperature.\n");
} else {
    printf("Temperature is within the expected range.\n");
}
```

Use the repository's `.clang-format` configuration:

```bash
clang-format -i main.c
clang-format --dry-run --Werror main.c
```

ClangFormat automates layout. It does not enforce naming conventions or good design.

## 4. Comments

Explain intent and non-obvious decisions, not what the code already says.

```c
/* Prevent division when the divisor is zero. */
if (divisor == 0) {
    return 0;
}
```

Keep comments accurate when code changes.

## 5. Variables and Constants

Declare variables with meaningful names and initialize them when an appropriate value is available.

```c
int student_count = 0;
double average_score = 0.0;
```

Use `const` when an object should not be modified through that identifier.

```c
const double conversion_factor = 1.8;
```

Use macros for preprocessing tasks such as include guards and compile-time definitions. Do not treat macros and `const` variables as interchangeable.

## 6. Functions

Functions should have clear responsibilities and meaningful names. Prefer small functions that perform a well-defined task.

```c
double convert_celsius_to_fahrenheit(double celsius)
{
    return (celsius * 1.8) + 32.0;
}
```

Use parameters and return values to make data flow clear.

## 7. General Recommendations

- Avoid unnecessary global variables.
- Check return values when failure is possible.
- Release resources when no longer needed.
- Prefer standard library functionality over unnecessary custom code.
- Avoid deeply nested control structures when simpler logic works.
- Do not optimize prematurely; prioritize correctness and clarity.

## 8. Before Submitting

1. Format source files with ClangFormat.
2. Review the formatting changes.
3. Check naming and readability.
4. Remove unnecessary comments and unused code.
5. Compile with the required warning settings.
6. Verify the program behaves as expected.

Formatting is one part of code quality; it does not replace testing, debugging, or review.

## Further Reading

- [ClangFormat Documentation](https://clang.llvm.org/docs/ClangFormat.html)
- [SEI CERT C Coding Standard](https://wiki.sei.cmu.edu/confluence/display/c)
- [ISO C Standards](https://www.iso.org/standard/82075.html)
