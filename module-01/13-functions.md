# Functions, Scope, and Recursion

Organize logic into reusable functions and understand where variables can be used.

## Learning Objectives

By the end of this lesson, you should be able to:

- Declare, define, and call functions.
- Use parameters and return values.
- Explain how C passes arguments.
- Distinguish block scope from file scope.
- Explain the lifetime of local variables.
- Write a recursive function with a base case.

## Prerequisites

- [Variables, Data Types, and Operators](11-variables-operators.md)
- [Conditionals and Loops](12-conditionals-loops.md)

## Functions

A function is a named section of code that performs a specific task. Functions make programs easier to understand, reuse, maintain, and test.

There are three important concepts when working with functions:

- A **declaration** introduces a function's name, return type, and parameter types.
- A **definition** provides the function's implementation. It also serves as a declaration.
- A **call** executes the function.

Consider this example:

```c
#include <stdio.h>

int add(int first, int second); // Function declaration

int main(void)
{
    int result = add(10, 5); // Function call

    printf("Result: %d\n", result);
    return 0;
}

int add(int first, int second) // Function definition
{
    return first + second;
}
```

Output:

```text
Result: 15
```

The declaration tells the compiler how `add` should be called before its definition appears. The function call passes two arguments, and the function returns their sum.

## Parameters and Return Values

**Parameters** are variables declared in a function's definition. They receive the values supplied by the caller.

A **return value** is the result a function sends back to its caller using the `return` statement.

A function with a `void` return type does not return a value. When `void` appears inside the parentheses, it explicitly indicates that the function takes no parameters.

```c
#include <stdio.h>

void display_message(void)
{
    puts("Welcome to C programming!");
}

int main(void)
{
    display_message();
    return 0;
}
```

Output:

```text
Welcome to C programming!
```

A function that returns `void` can still perform actions, such as displaying a message.

## Passing Arguments

C uses **pass-by-value**. This means a function receives its own parameter values, initialized from the arguments supplied by the caller.

Changes to a parameter do not change the original variable in the calling function.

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

The function changes its local parameter, `number`, but the original variable, `value`, remains unchanged.

C also passes pointer arguments by value. A pointer contains an address, so a function can use a copied pointer value to access and modify the object at that address. Pointers are introduced in Module 02.

## Scope

**Scope** describes where a name can be accessed in the source code.

Two important forms of scope are:

- **Block scope:** A name declared inside a block is visible from its declaration to the end of that block, including within its nested blocks. Function parameters also have block scope.
- **File scope:** A name declared outside all functions has file scope. It is visible from its declaration to the end of the translation unit, subject to C's declaration and linkage rules.

Consider this example:

```c
#include <stdio.h>

const int maximum_attempts = 3; // File scope

int main(void)
{
    if (maximum_attempts > 0) {
        int remaining = maximum_attempts - 1; // Block scope
        printf("Remaining: %d\n", remaining);
    }

    // remaining cannot be accessed here.

    return 0;
}
```

The variable `maximum_attempts` is declared outside all functions, so it has file scope. The variable `remaining` is declared inside the `if` block, so it cannot be accessed after that block ends.

Prefer local variables and function parameters over unnecessary global variables. This keeps dependencies visible and makes functions easier to understand and test.

## Lifetime

**Lifetime** describes the period during program execution when an object exists.

Scope and lifetime are related, but they are not the same:

- Scope determines where a name can be used.
- Lifetime determines when the object exists in memory.

An ordinary local variable has automatic storage duration. Its lifetime begins when execution enters the block in which it is declared and ends when execution leaves that block.

A local variable declared with `static` has static storage duration. It exists throughout the execution of the program and retains its value between function calls.

```c
int next_id(void)
{
    static int id = 0;

    id++;
    return id;
}
```

Each call increments and returns the same stored variable.

For example:

- The first call returns `1`.
- The second call returns `2`.
- The third call returns `3`.

Unlike an ordinary local variable, the `static` variable is initialized only once and retains its value between calls.

## Recursion

**Recursion** occurs when a function calls itself to solve a problem.

A recursive function needs two important parts:

- A **base case** that stops further recursive calls.
- A **recursive case** that reduces the problem toward the base case.

Consider this countdown example:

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

The function calls itself with a smaller value until `number` reaches zero. At that point, the base case executes and stops the recursion.

Each recursive call requires additional function-call storage, commonly managed using the call stack. Very deep recursion can exhaust available stack space and cause the program to fail.

A loop is often more suitable for simple repetition, while recursion can make some problems easier to express.

## Unit Converter

Functions allow you to separate calculations from the main program. This makes calculations reusable and easier to test.

The following example moves the Celsius-to-Fahrenheit calculation into its own function:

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

Output:

```text
25.0 Celsius = 77.0 Fahrenheit
```

The function accepts a temperature as an argument and returns the converted value. `main` uses that result without needing to repeat the conversion formula.

## Common Mistakes

- Calling a function without declaring it first when its definition appears later.
- Passing arguments with incompatible types.
- Forgetting to return a value from a function that requires one.
- Expecting changes to a parameter to modify the caller's original variable.
- Accessing a variable outside its scope.
- Confusing scope with lifetime.
- Writing recursive functions without a reachable base case.

## Exercises

1. Write a function that returns the sum of two integers.
2. Write a function that reports whether an integer is even.
3. Write a function that converts Fahrenheit to Celsius.
4. Declare a variable inside an `if` block. Try to use it outside the block and explain the compiler error.
5. Write a recursive function that calculates the sum of integers from `1` to `n`. Accept only values of `n` from `1` to `1000`.

## Knowledge Check

1. How does a function declaration differ from a function definition?
2. What are parameters and return values?
3. How does C pass arguments to functions?
4. How do block scope and file scope differ?
5. How does scope differ from lifetime?
6. What does the `static` keyword do when used with a local variable?
7. Why does a recursive function need a base case?

## Further Reading

- [Function Declarations](https://en.cppreference.com/w/c/language/function_declaration)
- [Function Definitions](https://en.cppreference.com/w/c/language/function_definition)
- [Scope](https://en.cppreference.com/w/c/language/scope)
- [Storage Duration](https://en.cppreference.com/w/c/language/storage_duration)

## Next Lesson

In the next lesson, you will explore **[Header and Source Files](14-header-source-files.md)**. You will learn how to organize function declarations and definitions across separate header (`.h`) and source (`.c`) files, use include guards, and compile and link a program built from multiple source files.
