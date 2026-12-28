# Arrays and Bounds

Store multiple values of one type and access them safely.

## Learning Objectives

By the end of this lesson, you should be able to:

- Declare, initialize, and update arrays.
- Determine an array's number of elements.
- Process arrays with loops.
- Prevent out-of-bounds access.
- Use sanitizers to detect invalid indexes.

## Prerequisites

- [Variables, Data Types, and Operators](../module-01/11-variables-operators.md)
- [Conditionals and Loops](../module-01/12-conditionals-loops.md)
- [Pointers and Addresses](01-pointers.md)

## Declare and Initialize

An **array** is a sequence of elements of the same type, stored in contiguous memory locations. Its number of elements is fixed for its lifetime.

```c
int scores[5] = {75, 82, 90, 68, 88};
int primes[] = {2, 3, 5, 7}; // Four elements
int values[5] = {10, 20};    // 10 20 0 0 0
int totals[5] = {0};         // All elements are zero
int readings[5];             // Indeterminate values
```

The compiler determines the size of `primes` from its initializer.

When an initializer provides fewer values than the declared array size, the remaining elements are initialized to zero.

Initializing an array with more values than its declared size violates a C language constraint and requires a diagnostic from the compiler.

An uninitialized array with automatic storage duration contains elements with indeterminate values. Assign values before reading them.

## Access Elements

Array indexes start at `0`. An array of five elements therefore has valid indexes from `0` to `4`.

```c
printf("%d\n", scores[0]); // 75
scores[2] = 95;            // Replaces 90
```

You can use an index to read or update an individual element.

Unlike ordinary variables, arrays cannot be assigned with `=` after declaration. To copy an array, copy its elements individually:

```c
for (size_t i = 0; i < 5; i++) {
    totals[i] = scores[i];
}
```

This example assumes `totals` and `scores` are arrays containing at least five elements.

## Count the Elements

Use the `sizeof` operator to determine an array's size in bytes and calculate its number of elements.

```c
size_t count = sizeof scores / sizeof scores[0];
```

`sizeof` returns a value of type `size_t`, representing a size in bytes. Use `%zu` when printing a `size_t` value.

Dividing the array's total size by the size of one element gives the number of elements.

This calculation works only where `scores` is still an array. When an array is passed to a function through an array parameter, the parameter is adjusted to a pointer. The next lesson explains this relationship.

## Process with Loops

Loops let you process every element without writing a separate statement for each one.

```c
#include <stddef.h>
#include <stdio.h>

int main(void)
{
    int scores[] = {75, 82, 90, 68, 88};
    size_t count = sizeof scores / sizeof scores[0];
    int total = 0;

    for (size_t i = 0; i < count; i++) {
        printf("Score %zu: %d\n", i, scores[i]);
        total += scores[i];
    }

    double average = (double)total / (double)count;

    printf("Total: %d\n", total);
    printf("Average: %.2f\n", average);

    return 0;
}
```

Output:

```text
Score 0: 75
Score 1: 82
Score 2: 90
Score 3: 68
Score 4: 88
Total: 403
Average: 80.60
```

The loop starts at index `0` and continues while `i < count`.

The casts convert both operands to `double`, preventing integer division from discarding the fractional part of the average.

This example assumes the sum fits in an `int` and the array contains at least one element. If the sum exceeds the range of `int`, signed integer overflow causes undefined behavior.

## Stay Within Bounds

For an array containing `count` elements, valid indexes range from `0` to `count - 1`.

C does not automatically check array indexes. Accessing an element outside the array's bounds causes undefined behavior. The program might produce incorrect results, corrupt data, or terminate unexpectedly. It might even appear to work.

Use `i < count`, not `i <= count`, when processing every element.

Check indexes before accessing an array:

```c
if (index < count) {
    printf("%d\n", values[index]);
} else {
    puts("Index out of range.");
}
```

This check assumes `index` has an unsigned type such as `size_t`.

A `size_t` value cannot be negative. If an index comes from a signed value, reject negative values before converting it to `size_t`.

## Detect an Invalid Index

The following program deliberately accesses an element outside an array's bounds.

Save it as `main.c`:

```c
#include <stddef.h>
#include <stdio.h>

int main(int argc, char *argv[])
{
    (void)argv;

    int values[3] = {10, 20, 30};
    size_t index = (size_t)argc + 2; // 3 with no arguments

    printf("%d\n", values[index]);

    return 0;
}
```

Build it using the [sanitizer commands](../best-practices/sanitizers.md#compile-and-run).

Run it without arguments. UBSan should report that index `3` is out of bounds and stop the program with a failure status.

AddressSanitizer can detect many other out-of-bounds memory accesses, including those made through pointers.

A clean sanitizer run does not prove that every array access is valid. Sanitizers detect supported errors only when the affected code executes.

See [platform support](../best-practices/sanitizers.md#platform-support) for compiler and runtime limitations, including Windows support.

## Exercises

1. Declare an array of five integers and print every element using a `for` loop.
2. Calculate the total and average of six temperatures.
3. Find the largest value in a non-empty integer array.
4. Print an array in reverse order without accessing an invalid index.
5. Fix the sanitizer example by checking the index before accessing the array.

## Knowledge Check

1. What is an array?
2. Which indexes are valid for an array of eight elements?
3. How does the number of elements differ from the size in bytes?
4. Why should a loop use `i < count` instead of `i <= count`?
5. What can happen when a program accesses an element outside an array's bounds?

## Further Reading

- [Array Declarations](https://en.cppreference.com/w/c/language/array)
- [Array Subscript Operator](https://en.cppreference.com/w/c/language/operator_member_access)
- [`sizeof` Operator](https://en.cppreference.com/w/c/language/sizeof)

## Next Lesson

In the next lesson, you will explore **[Pointers and Arrays](03-pointers-and-arrays.md)**. You will learn how arrays relate to pointers, how to access array elements through pointer expressions, and how to pass arrays to functions safely.
