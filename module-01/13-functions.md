# 13: Functions, scope and recursion

Organize logic into reusable functions and understand where variables can be used.

## Learning objectives

By the end of this lesson, you should be able to:

- Declare, define and call functions.
- Use parameters and return values.
- Explain how C passes arguments.
- Distinguish block scope from file scope.
- Explain the lifetime of local variables.
- Write a recursive function with a base case.

## Prerequisites

- [Variables, data types and operators](11-variables-operators.md)
- [Conditionals and loops](12-conditionals-loops.md)

## Functions

A function is a named block of code that performs a task. Functions make programs easier to understand, reuse and test.

- A **declaration** gives the name, return type and parameter types.
- A **definition** provides the body. It also serves as a declaration.
- A **call** runs the function.

```c
#include <stdio.h>

int add(int first, int second); // Declaration

int main(void)
{
    int result = add(10, 5); // Call

    printf("Result: %d\n", result);
    return 0;
}

int add(int first, int second) // Definition
{
    return first + second;
}
```

Output: `Result: 15`

## Parameters and return values

Parameters receive information from the caller. `return` sends a result back.

A `void` return type means no value is returned. `void` in the parentheses means no parameters.

```c
void display_message(void)
{
    puts("Welcome to C programming!");
}
```

## Passing arguments

C passes arguments by value: the function receives copies.

```c
#include <stdio.h>

void change_value(int number)
{
    number = 100;
    printf("Inside: %d\n", number);
}

int main(void)
{
    int value = 25;

    change_value(value);
    printf("Outside: %d\n", value);
    return 0;
}
```

Output:

```text
Inside: 100
Outside: 25
```

Passing a pointer by value lets a function change the caller's object. Pointers come in module 02.

## Scope

Scope is the part of the source where a name can be used.

- **Block scope:** names declared inside braces, including function parameters, are visible only within that block and its nested blocks.
- **File scope:** names declared outside all functions are visible from the declaration to the end of the file.

```c
#include <stdio.h>

const int maximum_attempts = 3; // File scope

int main(void)
{
    if (maximum_attempts > 0) {
        int remaining = maximum_attempts - 1; // Block scope
        printf("Remaining: %d\n", remaining);
    }
    // remaining cannot be used here
    return 0;
}
```

Prefer local variables and parameters over global variables, so dependencies stay visible.

## Lifetime

Lifetime is how long an object exists while the program runs. An ordinary local variable exists until execution leaves its block. A `static` local variable keeps its value between calls:

```c
int next_id(void)
{
    static int id = 0;
    id++;
    return id;
}
```

The first call returns 1 and the second returns 2.

## Recursion

A recursive function calls itself. It needs a **base case** that stops the calls and a **recursive case** that moves toward it.

```c
#include <stdio.h>

void countdown(unsigned int number)
{
    if (number == 0) {
        puts("Finished!");
        return;
    }
    printf("%u\n", number);
    countdown(number - 1);
}

int main(void)
{
    countdown(3);
    return 0;
}
```

Output:

```text
3
2
1
Finished!
```

Each call uses stack space, so very deep recursion can crash the program. A loop is often better for simple repetition.

## Unit converter

A conversion function keeps the calculation separate from `main`, so it can be reused and tested.

```c
#include <stdio.h>

double celsius_to_fahrenheit(double celsius)
{
    return celsius * 9.0 / 5.0 + 32.0;
}

int main(void)
{
    double temperature = 25.0;
    double result = celsius_to_fahrenheit(temperature);

    printf("%.1f Celsius = %.1f Fahrenheit\n", temperature, result);
    return 0;
}
```

Output: `25.0 Celsius = 77.0 Fahrenheit`

## Common mistakes

- Calling a function before declaring it.
- Passing incompatible argument types.
- Missing a `return` in a function that must return a value.
- Expecting a parameter change to affect the caller's variable.
- Writing recursion with no reachable base case.

## Exercises

1. Write a function that returns the sum of two small integers.
2. Write a function that reports whether an integer is even.
3. Write a function that converts Fahrenheit to Celsius.
4. Declare a variable inside an `if` block. Try to use it outside, and explain the compiler error.
5. Write a recursive function that sums 1 to `n`. Accept only `n` from 1 to 1000.

## Knowledge check

1. How does a declaration differ from a definition?
2. What are parameters and return values?
3. How does C pass arguments?
4. How do block scope and file scope differ?
5. How does scope differ from lifetime?
6. Why does recursion need a base case?

## Further reading

- [Function declarations](https://en.cppreference.com/w/c/language/function_declaration)
- [Function definitions](https://en.cppreference.com/w/c/language/function_definition)
- [Scope](https://en.cppreference.com/w/c/language/scope)
- [Storage duration](https://en.cppreference.com/w/c/language/storage_duration)

## Next Lesson

[Header and Source Files](14-header-source-files.md)

Learn how to organize function declarations and definitions across separate header (`.h`) and source (`.c`) files.
