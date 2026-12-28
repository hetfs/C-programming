# Pointers and Addresses

Use pointers to read and change objects through their addresses.

## Learning Objectives

By the end of this lesson, you should be able to:

- Declare, initialize, and dereference pointers.
- Use null pointers safely.
- Change a caller's object through a pointer parameter.
- Use `const` with pointers.
- Detect an invalid access with sanitizers.

## Prerequisites

- [Functions, Scope, and Recursion](../module-01/13-functions.md)
- [Arguments, Input Validation, and Exit Status](../module-01/15-arguments-validation.md)

## Addresses and Pointers

An object occupies storage, and the address-of operator (`&`) gives its address. A pointer is an object that stores a pointer value, which can refer to another object or function. The indirection operator (`*`) **dereferences** a pointer, allowing you to access the object it points to.

```c
#include <stdio.h>

int main(void)
{
    int score = 75;
    int *score_pointer = &score;

    printf("Value: %d\n", score);
    printf("Address: %p\n", (void *)&score);
    printf("Through pointer: %d\n", *score_pointer);

    *score_pointer = 90;
    printf("New value: %d\n", score);

    return 0;
}
```

The output shows `75`, an address, `75`, and `90`. The address varies between systems and runs. Print object addresses with `%p` and a `(void *)` cast.

| Syntax | Meaning |
|---|---|
| `int *pointer;` | Declare a pointer to `int`. |
| `&score` | Get the address of `score`. |
| `*pointer` in an expression | Access the object pointed to by `pointer`. |

In `int *first, second;`, only `first` is a pointer. `second` is an ordinary `int`. Declaring one variable per line makes pointer declarations easier to read.

## Null and Invalid Pointers

`NULL`, defined in `<stddef.h>` and several other standard headers, represents a null pointer constant. A null pointer does not point to an object or function.

```c
#include <stddef.h>
#include <stdio.h>

int main(void)
{
    int *pointer = NULL;

    if (pointer != NULL) {
        printf("%d\n", *pointer);
    }

    return 0;
}
```

The condition prevents the program from dereferencing a null pointer.

Dereferencing a null, uninitialized, or dangling pointer is undefined behavior. A comparison with `NULL` cannot determine whether an arbitrary pointer is valid. Initialize pointers before using them, and ensure that the objects they refer to are still alive.

A pointer **dangles** when the object it refers to no longer exists. Never return the address of an ordinary local variable:

```c
int *broken(void)
{
    int value = 5;

    return &value; // Wrong: value no longer exists after the function returns.
}
```

The local variable `value` has automatic storage duration. Its lifetime ends when the function returns, so the returned pointer cannot be used to access it.

## Output Parameters

C passes arguments by value. Passing an address lets a function access and modify the caller's object through the pointer value it receives.

```c
#include <stdio.h>

static void swap(int *first, int *second)
{
    int temporary = *first;
    *first = *second;
    *second = temporary;
}

int main(void)
{
    int left = 1;
    int right = 2;

    swap(&left, &right);
    printf("%d %d\n", left, right);

    return 0;
}
```

Output:

```text
2 1
```

The function receives copies of the two pointer values. Those pointers refer to `left` and `right`, allowing `swap` to change the original objects.

A function can also return a success status and deliver its result through a pointer parameter:

```c
#include <stdbool.h>
#include <stddef.h>

bool divide(int dividend, int divisor, int *quotient)
{
    if (quotient == NULL || divisor == 0) {
        return false;
    }

    *quotient = dividend / divisor;
    return true;
}
```

This function requires `<stdbool.h>` for `bool` and `<stddef.h>` for `NULL`.

It checks for a null output pointer and division by zero. It assumes the division is representable: `INT_MIN / -1` is also undefined behavior for an implementation where `int` has the usual signed integer range.

You used the same output-parameter idea with `strtod(text, &end)`. The function stores the position where conversion stopped through the `end` pointer.

## const and Pointers

The `const` qualifier controls whether an object can be modified through a particular pointer.

| Declaration | Restriction |
|---|---|
| `const int *p` | Cannot modify the pointed-to object through `p`. |
| `int *const p` | Cannot change `p` to point somewhere else. |
| `const int *const p` | Cannot change the pointer or modify the pointed-to object through it. |

For example, use `const` for a parameter when a function only needs to read an integer:

```c
void print_value(const int *value);
```

The function can read the pointed-to integer but cannot modify it through `value`. Another pointer that refers to the same object may still be able to modify it.

## Find Errors with Sanitizers

Sanitizers can detect certain errors while a program runs. The following example deliberately dereferences a null pointer when no command-line argument is supplied.

Save it as `main.c`:

```c
#include <stdio.h>

int main(int argc, char *argv[])
{
    (void)argv;

    int value = 42;
    int *pointer = NULL;

    if (argc > 1) {
        pointer = &value;
    }

    printf("%d\n", *pointer);

    return 0;
}
```

Build the program using the [sanitizer commands](../best-practices/sanitizers.md#compile-and-run).

Run it without arguments. UBSan should report a load of a null pointer and stop the program with a failure status.

Run it with an argument:

**Linux and macOS:**

```bash
./program test
```

**Windows (PowerShell 7):**

```powershell
.\program.exe test
```

Expected output:

```text
42
```

The pointer now refers to the local variable `value`, which is still alive when it is dereferenced.

A clean sanitizer run does not prove that every execution path is safe. Sanitizers only detect supported errors on paths that actually execute. If sanitizers are unavailable on your system, review each pointer's initialization, validity, and lifetime carefully.

## Exercises

1. Change a `double` through a pointer and print it before and after the modification.
2. Write `set_to_zero(int *value)` that does nothing when `value` is `NULL`.
3. Write a function that returns the minimum and maximum of two integers through output parameters.
4. Try to assign through a `const int *` and explain the compiler error.
5. Fix the sanitizer example so that it never dereferences a null pointer.

## Knowledge Check

1. What do `&` and `*` do?
2. Why is an uninitialized pointer dangerous?
3. How can a function change a caller's variable?
4. How do `const int *p` and `int *const p` differ?
5. Why must you not return the address of an ordinary local variable?

## Further Reading

- [Pointer declarations](https://en.cppreference.com/w/c/language/pointer)
- [Member access and indirection operators](https://en.cppreference.com/w/c/language/operator_member_access)
- [`NULL`](https://en.cppreference.com/w/c/types/NULL)

## Next Lesson

In the next lesson, you will explore **[Arrays and Bounds](02-arrays.md)**. You will learn how arrays store elements in contiguous memory, how to access elements using indexes, and how to keep array accesses within valid bounds.
