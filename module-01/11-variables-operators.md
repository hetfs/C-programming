
# Variables, Data Types, and Operators

Declare variables, understand common C types, and perform calculations.

## Learning Objectives

By the end of this lesson, you should be able to:

- Declare, initialize, and update variables.
- Identify common C data types and matching `printf` format specifiers.
- Follow identifier naming rules.
- Use arithmetic and assignment operators.
- Use `const` for values that should not be modified.

## Prerequisites

- [Your First C Program](09-first-program.md)
- [Understanding a C Program](10-program-structure.md)

## Variables

A variable is a named object that holds a value. Its type determines what kind of value it can store and how that value is interpreted.

```c
int age;         // Declaration
int year = 2026; // Declaration with initialization
age = 25;        // Assignment
age = 26;        // Update
```

A declaration introduces a variable and specifies its type. Initialization gives it an initial value when it is declared. Assignment gives it a value after declaration.

Initialize a local variable before reading it. An uninitialized local variable has an indeterminate value, and using that value can cause undefined behavior.

## Common Data Types

C provides several fundamental data types. The following table introduces some commonly used types:

| Type | Stores | Example | `printf` |
|---|---|---|---|
| `char` | A character value | `'A'` | `%c` |
| `int` | An integer | `25` | `%d` |
| `float` | A floating-point number | `28.5f` | `%f` |
| `double` | A floating-point number, typically with greater precision than `float` | `28.5` | `%f` |
| `bool` | A Boolean value: true or false | `true` | `%d` |

The exact ranges and storage sizes of arithmetic types depend on the C implementation. Do not assume that every system represents them identically.

In C17, `bool`, `true`, and `false` are provided by `<stdbool.h>`. They are macros associated with the built-in `_Bool` type.

The format specifier passed to `printf` must match the argument type after the default argument promotions:

- `%d` prints an `int`.
- `%c` prints a character. A `char` argument is promoted to `int` when passed to `printf`.
- `%f` prints a `double`. A `float` argument is promoted to `double` when passed to `printf`.
- `_Bool` is promoted to `int`, so `%d` can print its value as `0` or `1`.

```c
#include <stdbool.h>
#include <stdio.h>

int main(void)
{
    int age = 25;
    float temperature = 28.5f;
    char grade = 'A';
    double distance = 65.75;
    bool is_student = true;

    printf("Age: %d\n", age);
    printf("Temperature: %f\n", temperature);
    printf("Grade: %c\n", grade);
    printf("Distance: %f\n", distance);
    printf("Student: %d\n", is_student);

    return 0;
}
```

Output:

```text
Age: 25
Temperature: 28.500000
Grade: A
Distance: 65.750000
Student: 1
```

By default, `%f` displays six digits after the decimal point. You can specify the precision in the format string. For example, `%.2f` displays two digits after the decimal point.

## Naming Rules

Variable names are called **identifiers** in C. Follow these rules when naming them:

- Use letters, digits, and underscores.
- Do not start an identifier with a digit.
- Do not use a C keyword as an identifier.
- Remember that identifiers are case-sensitive: `age` and `Age` are different names.
- Avoid leading underscores because identifiers beginning with underscores are reserved in certain contexts.

Use descriptive `snake_case` names, such as `student_age`, `current_year`, and `total_score`.

See the [coding style](../best-practices/coding-style.md) for more naming conventions.

## Arithmetic Operators

Arithmetic operators perform mathematical calculations.

| Operator | Operation | Example |
|---|---|---|
| `+` | Addition | `10 + 5` |
| `-` | Subtraction | `10 - 5` |
| `*` | Multiplication | `10 * 5` |
| `/` | Division | `10 / 5` |
| `%` | Remainder | `10 % 3` |

The result of division depends on the operand types.

**Integer division** discards the fractional part:

```c
int result = 7 / 2; // result is 3
```

**Floating-point division** preserves the fractional part:

```c
double result = 7.0 / 2.0; // result is 3.5
```

The remainder operator (`%`) works with integer operands only:

```c
int remainder = 10 % 3; // remainder is 1
```

Division or remainder by zero is undefined behavior in C.

For more information, see [Avoid Undefined Behavior](../best-practices/secure-coding.md#5-avoid-undefined-behavior).

## Assignment Operators

The assignment operator (`=`) stores a value in a variable. Compound assignment operators combine an operation with assignment.

| Operator | Meaning |
|---|---|
| `x += v` | `x = x + v` |
| `x -= v` | `x = x - v` |
| `x *= v` | `x = x * v` |
| `x /= v` | `x = x / v` |
| `x %= v` | `x = x % v` |

For example:

```c
int score = 10;

score += 5;
score -= 2; // score is now 13
```

Compound assignment operators make it easier to update existing variable values.

## Constants

The `const` type qualifier indicates that an object cannot be modified through that identifier after initialization.

```c
const double pi = 3.14159;

pi = 3.14; // Error: assignment to a const object
```

Use `const` when a value should remain unchanged throughout the part of the program that uses it.

## Temperature Conversion

You can combine variables, constants, and arithmetic operators to perform calculations.

The formula for converting Celsius to Fahrenheit is:

**Fahrenheit = Celsius × 9 / 5 + 32**

```c
#include <stdio.h>

int main(void)
{
    const double celsius = 25.0;
    double fahrenheit = celsius * 9.0 / 5.0 + 32.0;

    printf("%.1f Celsius = %.1f Fahrenheit\n", celsius, fahrenheit);

    return 0;
}
```

Output:

```text
25.0 Celsius = 77.0 Fahrenheit
```

The `const` variable holds the original temperature, while `fahrenheit` stores the calculated result.

## Exercises

1. Store the current year in a variable named `current_year` and print it.
2. Declare two nonzero `double` variables. Print their sum, difference, product, and quotient.
3. Print the results of `7 / 2` and `7.0 / 2.0`. Explain why the results differ.
4. Declare a `const double` variable for a fixed conversion value and use it in a calculation.

## Knowledge Check

1. What is the difference between declaring, initializing, and assigning a variable?
2. Why should you initialize a local variable before reading it?
3. How does integer division differ from floating-point division?
4. Why does `printf` use `%f` for both `float` and `double` arguments?
5. What is the purpose of the `const` qualifier?

## Further Reading

- [Arithmetic Types](https://en.cppreference.com/w/c/language/arithmetic_types)
- [Arithmetic Operators](https://en.cppreference.com/w/c/language/operator_arithmetic)
- [`printf`](https://en.cppreference.com/w/c/io/fprintf)

## Next Lesson

In the next lesson, you will explore **[Conditionals and Loops](12-conditionals-loops.md)**. You will learn how to make decisions with conditions and control how often instructions execute using loops.
