# 12: Conditionals and Loops

Control which instructions run and how often.

## Learning objectives

By the end of this lesson, you should be able to:

- Write conditions with relational and logical operators.
- Make decisions with `if`, `else if`, `else`, and `switch`.
- Write `for`, `while`, and `do...while` loops.
- Use `break` and `continue`.
- Prevent unintended infinite loops.

## Prerequisites

- [Variables, data types, and operators](11-variables-operators.md)

## Conditions

In C, zero is false and any nonzero value is true. Relational and logical operators produce an `int`: `0` or `1`.

| Operator | Meaning | Example |
|---|---|---|
| `==` | Equal to | `age == 18` |
| `!=` | Not equal to | `age != 18` |
| `<` | Less than | `age < 18` |
| `>` | Greater than | `age > 18` |
| `<=` | Less than or equal | `age <= 18` |
| `>=` | Greater than or equal | `age >= 18` |
| `&&` | Both are true | `age >= 18 && age <= 65` |
| `\|\|` | At least one is true | `age < 18 \|\| age > 65` |
| `!` | Reverses truth value | `!(age >= 18)` |

`=` assigns; `==` compares. `&&` and `||` short-circuit: the right side is evaluated only if needed.

## if and else

```c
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
```

Output: `Grade: B`

Conditions are checked top to bottom, and only the first true branch runs. Put narrower conditions before broader ones. `else if` and `else` are optional.

## switch

`switch` selects a case by comparing one integer value — including `char` or an enumeration — with constants.

```c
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
```

Output: `Subtraction`

`break` leaves the `switch`. Without it, execution falls through to the next case, so do that only on purpose. `default` runs when nothing matches. Use `if` for ranges, floating-point values, or strings.

## Loops

| Loop | Use when |
|---|---|
| `for` | Setup, condition, and update form a clear pattern |
| `while` | Repetition depends on a condition checked first |
| `do...while` | The body must run at least once |

Each of these prints 1 to 5, one number per line.

```c
for (int count = 1; count <= 5; count++) {
    printf("%d\n", count);
}
```

```c
int count = 1;

while (count <= 5) {
    printf("%d\n", count);
    count++;
}
```

```c
int count = 1;

do {
    printf("%d\n", count);
    count++;
} while (count <= 5);
```

In a `for` loop, initialization runs once, the condition is checked before each iteration, and the update runs after it. A `do...while` ends with a semicolon.

## break and continue

`break` exits the innermost loop or `switch`. `continue` skips to the next iteration.

```c
for (int count = 1; count <= 5; count++) {
    if (count == 2) {
        continue;
    }
    if (count == 4) {
        break;
    }
    printf("%d\n", count);
}
```

Output:

```text
1
3
```

In a `for` loop, `continue` still runs the update. In a `while` loop, make sure `continue` doesn't skip the update.

## Infinite loops

This loop never ends because `count` never changes:

```c
int count = 1;

while (count <= 5) {
    printf("%d\n", count);
}
```

Before writing a loop, identify its starting state, its condition, how the state changes, and when it stops.

## Temperature conversion menu

The choice is fixed for now; user input comes later.

```c
#include <stdio.h>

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
        return 1;
    }

    return 0;
}
```

Output:

```text
0.0 C = 32.0 F
20.0 C = 68.0 F
40.0 C = 104.0 F
60.0 C = 140.0 F
80.0 C = 176.0 F
100.0 C = 212.0 F
```

The loops count with an `int` to avoid accumulating floating-point rounding errors.

## Exercises

1. Report whether an integer is positive, negative, or zero.
2. Print 1 to 10 with a `for` loop, using `continue` to skip multiples of 3.
3. Print 5 down to 1 with a `do...while` loop.
4. Add a Celsius-to-Kelvin table as choice 3 in the menu.

## Knowledge Check

1. How do `=` and `==` differ?
2. When is `if` better than `switch`?
3. How do `while` and `do...while` differ?
4. What causes an infinite loop?

## Further Reading

- [Selection statements](https://en.cppreference.com/w/c/language/selection)
- [Iteration statements](https://en.cppreference.com/w/c/language/iteration)
- [Comparison operators](https://en.cppreference.com/w/c/language/operator_comparison)

## Next Lesson

[Functions, scope, and recursion](13-functions.md) 

Learn how to organize function declarations and definitions across header and source files.
