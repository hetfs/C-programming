# Conditionals and Loops

Control which instructions run and how often.

## Learning Objectives

By the end of this lesson, you should be able to:

- Write conditions with relational and logical operators.
- Make decisions with `if`, `else if`, `else`, and `switch`.
- Write `for`, `while`, and `do...while` loops.
- Use `break` and `continue`.
- Prevent unintended infinite loops.

## Prerequisites

- [Variables, Data Types, and Operators](11-variables-operators.md)

## Conditions

Conditions allow a program to make decisions based on whether an expression is true or false.

In C, zero is false and any nonzero value is true when used as a condition. Relational and logical operators produce an `int` result: `0` for false or `1` for true.

| Operator | Meaning | Example |
|---|---|---|
| `==` | Equal to | `age == 18` |
| `!=` | Not equal to | `age != 18` |
| `<` | Less than | `age < 18` |
| `>` | Greater than | `age > 18` |
| `<=` | Less than or equal to | `age <= 18` |
| `>=` | Greater than or equal to | `age >= 18` |
| `&&` | Logical AND: both conditions must be true | `age >= 18 && age <= 65` |
| `\|\|` | Logical OR: at least one condition must be true | `age < 18 \|\| age > 65` |
| `!` | Logical NOT: reverses the truth value | `!(age >= 18)` |

Do not confuse assignment (`=`) with equality comparison (`==`). Assignment stores a value, while comparison checks whether two values are equal.

The logical operators `&&` and `||` use **short-circuit evaluation**:

- With `&&`, the right operand is evaluated only if the left operand is true.
- With `||`, the right operand is evaluated only if the left operand is false.

This behavior is useful when the second condition should only be checked after the first condition succeeds.

## if and else

The `if` statement executes a block when its condition is true. You can use `else if` to check additional conditions and `else` to handle cases where none of the conditions are true.

```c
#include <stdio.h>

int main(void)
{
    int score = 75;

    if (score >= 80) {
        printf("Grade: A\n");
    } else if (score >= 70) {
        printf("Grade: B\n");
    } else if (score >= 60) {
        printf("Grade: C\n");
    } else {
        printf("Grade: F\n");
    }

    return 0;
}
```

Output:

```text
Grade: B
```

Conditions are checked from top to bottom, and only the first matching branch executes. Arrange conditions carefully so that more specific conditions are checked before broader ones.

The `else if` and `else` branches are optional. An `if` statement can stand on its own.

## switch

The `switch` statement selects a branch by comparing an integer value against a set of constant values.

Its controlling expression must have an integer type, including `char` and enumeration types. It cannot directly use floating-point values or strings.

```c
#include <stdio.h>

int main(void)
{
    int choice = 2;

    switch (choice) {
    case 1:
        printf("Addition\n");
        break;
    case 2:
        printf("Subtraction\n");
        break;
    default:
        printf("Invalid choice\n");
        break;
    }

    return 0;
}
```

Output:

```text
Subtraction
```

Each `case` identifies a possible value. The `default` branch executes when no case matches.

The `break` statement exits the `switch`. Without it, execution continues into the next case. This behavior is called **fallthrough** and should only be used intentionally.

Use `if` statements when you need to check ranges, floating-point values, or strings.

## Loops

Loops repeat a block of code while a condition remains true or until a stopping condition is reached.

C provides three main loop statements:

| Loop | Use when |
|---|---|
| `for` | Initialization, condition, and update form a clear pattern. |
| `while` | Repetition depends on a condition checked before each iteration. |
| `do...while` | The loop body must execute at least once. |

Each of the following examples prints numbers from 1 to 5, one number per line.

**for loop**

```c
for (int count = 1; count <= 5; count++) {
    printf("%d\n", count);
}
```

**while loop**

```c
int count = 1;

while (count <= 5) {
    printf("%d\n", count);
    count++;
}
```

**do...while loop**

```c
int count = 1;

do {
    printf("%d\n", count);
    count++;
} while (count <= 5);
```

In a `for` loop:

1. The initialization expression runs once before the loop begins.
2. The condition is checked before each iteration.
3. The loop body executes when the condition is true.
4. The update expression runs after the body completes.
5. The process repeats until the condition becomes false.

A `while` loop checks its condition before executing the body. A `do...while` loop checks its condition after executing the body, so its body always runs at least once.

Notice that a `do...while` statement ends with a semicolon.

## break and continue

The `break` and `continue` statements change the normal flow of a loop.

- `break` immediately exits the innermost loop or `switch` statement.
- `continue` skips the remaining statements in the current loop iteration and proceeds to the next iteration.

```c
#include <stdio.h>

int main(void)
{
    for (int count = 1; count <= 5; count++) {
        if (count == 2) {
            continue;
        }

        if (count == 4) {
            break;
        }

        printf("%d\n", count);
    }

    return 0;
}
```

Output:

```text
1
3
```

When `count` is `2`, `continue` skips the `printf` statement. When `count` is `4`, `break` exits the loop.

In a `for` loop, `continue` proceeds to the update expression before checking the condition again. In a `while` loop, it returns directly to the condition check. Make sure a `continue` statement does not skip an update that the loop needs to make progress.

## Infinite Loops

An infinite loop continues running because its stopping condition never becomes false.

Consider this example:

```c
int count = 1;

while (count <= 5) {
    printf("%d\n", count);
}
```

This loop never ends because `count` is never updated. Its value remains `1`, so the condition `count <= 5` stays true.

A corrected version updates the variable during each iteration:

```c
int count = 1;

while (count <= 5) {
    printf("%d\n", count);
    count++;
}
```

Before writing a loop, identify:

1. Its starting state.
2. Its stopping condition.
3. How its state changes during each iteration.
4. What causes it to stop.

These checks help prevent unintended infinite loops.

## Temperature Conversion Menu

You can combine conditions, loops, and arithmetic operations to build a simple conversion menu.

For now, the choice is stored in a variable. You will learn how to accept user input in a later lesson.

```c
#include <stdio.h>
#include <stdlib.h>

int main(void)
{
    int choice = 1;

    switch (choice) {
    case 1:
        for (int step = 0; step <= 5; step++) {
            double celsius = step * 20.0;
            double fahrenheit = celsius * 9.0 / 5.0 + 32.0;

            printf("%.1f C = %.1f F\n", celsius, fahrenheit);
        }
        break;

    case 2:
        for (int step = 0; step <= 5; step++) {
            double fahrenheit = 32.0 + step * 36.0;
            double celsius = (fahrenheit - 32.0) * 5.0 / 9.0;

            printf("%.1f F = %.1f C\n", fahrenheit, celsius);
        }
        break;

    default:
        printf("Invalid conversion choice.\n");
        return EXIT_FAILURE;
    }

    return EXIT_SUCCESS;
}
```

Output when `choice` is `1`:

```text
0.0 C = 32.0 F
20.0 C = 68.0 F
40.0 C = 104.0 F
60.0 C = 140.0 F
80.0 C = 176.0 F
100.0 C = 212.0 F
```

The `switch` selects the conversion direction, while the `for` loops generate the temperature values.

The loops use an integer counter to calculate each temperature. This avoids accumulating floating-point rounding errors by repeatedly adding a fractional value.

## Exercises

1. Write a program that reports whether an integer is positive, negative, or zero.
2. Print numbers from 1 to 10 with a `for` loop. Use `continue` to skip multiples of 3.
3. Print numbers from 5 down to 1 with a `do...while` loop.
4. Add a Celsius-to-Kelvin conversion as choice 3 in the temperature conversion menu.

## Knowledge Check

1. How do `=` and `==` differ?
2. What is short-circuit evaluation?
3. When is an `if` statement more appropriate than `switch`?
4. How do `while` and `do...while` differ?
5. What is the difference between `break` and `continue`?
6. What causes an infinite loop, and how can you prevent one?

## Further Reading

- [Selection Statements](https://en.cppreference.com/w/c/language/selection)
- [Iteration Statements](https://en.cppreference.com/w/c/language/iteration)
- [Comparison Operators](https://en.cppreference.com/w/c/language/operator_comparison)

## Next Lesson

In the next lesson, you will explore **[Functions, Scope, and Recursion](13-functions.md)**. You will learn how to organize reusable code into functions, pass arguments, return values, understand variable scope and lifetime, and use recursion to solve problems.
