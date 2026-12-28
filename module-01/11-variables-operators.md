# Variables, Data Types, and Operators

Declare variables, understand common C types, and perform calculations.

## Learning objectives

By the end of this lesson, you should be able to:

- Declare, initialize, and update variables.
- Identify common C data types and matching `printf` specifiers.
- Follow identifier naming rules.
- Use arithmetic and assignment operators.
- Use `const` for values that should not be modified.

## Prerequisites

- [Your first C program](09-first-program.md)
- [Understanding a C program](10-program-structure.md)

## Variables

A variable is a named object that stores a value.

```c
int age;         // Declaration
int year = 2026; // Declaration with initialization
age = 25;        // Assignment
age = 26;        // Update
```

Initialize a local variable before reading it. Until then its value is indeterminate, and reading it causes undefined behavior.

## Common data types

| Type | Stores | Example | `printf` |
|---|---|---|---|
| `char` | A character | `'A'` | `%c` |
| `int` | A whole number | `25` | `%d` |
| `float` | A floating-point number | `28.5f` | `%f` |
| `double` | A floating-point number, usually more precise | `28.5` | `%f` |
| `bool` | True or false | `true` | `%d` |

In C17, `bool` comes from `<stdbool.h>` and is a macro for the built-in `_Bool` type. The format specifier must match the argument; when passed to `printf`, `float` is promoted to `double` and `_Bool` to `int`.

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

`%f` shows six decimal places by default. Use a precision such as `%.2f` to change this.

## Naming rules

- Use letters, digits, and underscores.
- Do not start with a digit or use a C keyword.
- Names are case-sensitive: `age` and `Age` differ.
- Avoid leading underscores, as many such names are reserved.

Use descriptive `snake_case` names, such as `student_age`. See the [coding style](../best-practices/coding-style.md).

## Arithmetic operators

| Operator | Operation | Example |
|---|---|---|
| `+` | Addition | `10 + 5` |
| `-` | Subtraction | `10 - 5` |
| `*` | Multiplication | `10 * 5` |
| `/` | Division | `10 / 5` |
| `%` | Remainder | `10 % 3` |

Integer division discards the fraction: `7 / 2` is `3`. If either operand is floating-point, the result is too: `7.0 / 2` is `3.5`. `%` works only with integers.

For more information, see [Avoid Undefined Behavior](../best-practices/secure-coding.md#5-avoid-undefined-behavior).

## Assignment operators

`=` stores a value. Compound operators combine arithmetic with assignment:

| Operator | Meaning |
|---|---|
| `x += v` | `x = x + v` |
| `x -= v` | `x = x - v` |
| `x *= v` | `x = x * v` |
| `x /= v` | `x = x / v` |
| `x %= v` | `x = x % v` |

```c
int score = 10;
score += 5;
score -= 2; // score is 13
```

## Constants

A `const` object can be read but not assigned after initialization.

```c
const double pi = 3.14159;
pi = 3.14; // Error: pi is const
```

## Temperature conversion

Fahrenheit = Celsius × 9 / 5 + 32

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

## Exercises

1. Store the current year in `current_year` and print it.
2. Print the sum, difference, product, and quotient of two nonzero `double` values.
3. Print the results of `7 / 2` and `7.0 / 2.0` and explain the difference.

## Knowledge check

1. How does declaring differ from initializing?
2. How does integer division differ from floating-point division?
3. What is the purpose of `const`?

## Further reading

- [Arithmetic types](https://en.cppreference.com/w/c/language/arithmetic_types)
- [Arithmetic operators](https://en.cppreference.com/w/c/language/operator_arithmetic)
- [`printf`](https://en.cppreference.com/w/c/io/fprintf)

## Next lesson

[Conditionals and loops](12-conditionals-loops.md) 

you will learn how to control the flow of a program using conditions and loops.
