# Pointers and arrays

Access array elements through pointers and pass arrays to functions.

## Learning objectives

By the end of this lesson, you should be able to:

- Explain how an array converts to a pointer.
- Use pointer arithmetic within array bounds.
- Pass an array and its length to a function.
- Use `const` to protect array elements.

## Prerequisites

- [Functions, scope and recursion](../module-01/13-functions.md)
- [Pointers and addresses](01-pointers.md)
- [Arrays and bounds](02-arrays.md)

## Array-to-pointer conversion

In most expressions, an array is converted to a pointer to its first element.

```c
#include <stdio.h>

int main(void)
{
    int numbers[] = {10, 20, 30, 40, 50};
    int *pointer = numbers; // Same as &numbers[0]

    printf("%d\n", *pointer); // 10

    return 0;
}
```

An array is not a pointer. The conversion does not occur when an array is the operand of `sizeof` or the address-of operator (`&`), or when a string literal initializes a character array.

## Pointer arithmetic

Adding an integer to a pointer moves it by elements, not bytes. The expression `numbers[i]` is equivalent to `*(numbers + i)`.

| Expression | Meaning |
|---|---|
| `*pointer` | First element |
| `pointer + 1` | Address of the second element |
| `*(pointer + 2)` | Value of the third element |

Prefer indexing when working with elements by position. It is usually easier to read.

## Bounds

For an array of five elements, you may form pointers from `numbers` through `numbers + 5`. The final pointer is **one past the end**. You may compare it, but you must not dereference it.

```c
#include <stdio.h>

int main(void)
{
    int numbers[] = {10, 20, 30, 40, 50};
    int *end = numbers + 5;

    for (int *p = numbers; p != end; p++) {
        printf("%d\n", *p);
    }

    return 0;
}
```

Pointer arithmetic must stay within the array or reach one position past its final element. Forming a pointer outside this range or dereferencing the one-past-the-end pointer causes undefined behavior.

## Pass arrays to functions

An array argument is converted to a pointer to its first element. The function does not receive a copy of the array or its length. Pass the length separately.

```c
#include <stddef.h>
#include <stdio.h>

static void print_values(const int values[], size_t count)
{
    for (size_t i = 0; i < count; i++) {
        printf("%d\n", values[i]);
    }
}

int main(void)
{
    int scores[] = {75, 82, 90};
    size_t count = sizeof scores / sizeof scores[0];

    print_values(scores, count);

    return 0;
}
```

Output:

```text
75
82
90
```

In a function parameter list, `const int values[]` is adjusted to `const int *values`. The function receives a pointer, so it needs the element count to know how many elements it can safely access.

## const array parameters

Use `const` when a function only needs to read array elements.

```c
static void print_values(const int values[], size_t count);
```

The `const` qualifier prevents the function from modifying elements through `values`. An assignment such as `values[0] = 100;` violates a C language constraint and requires a compiler diagnostic.

Without `const`, a function can modify the caller's array through its pointer parameter.

## sizeof in a function

```c
#include <stdio.h>

static void inspect(int values[])
{
    printf("Parameter: %zu\n", sizeof values);
}

int main(void)
{
    int numbers[] = {10, 20, 30, 40, 50};

    printf("Array: %zu\n", sizeof numbers);
    inspect(numbers);

    return 0;
}
```

`sizeof numbers` gives the size of the entire array in bytes. Inside `inspect`, `values` is a pointer parameter, so `sizeof values` gives the size of the pointer.

The pointer size depends on the implementation. Some compilers warn about using `sizeof` on an array parameter because it does not give the original array's size.

Pass the element count separately when a function needs to process an array.

## Exercises

1. Print five integers using pointer arithmetic.
2. Write a function that returns the sum of an array of integers whose total fits in `int`.
3. Write a function that finds the largest value in a non-empty array.
4. Try to modify an element through a `const` parameter and explain the compiler diagnostic.
5. Write a function that reverses an array in place, including when its length is zero.

## Knowledge check

1. When does an array convert to a pointer?
2. How are `numbers[i]` and `*(numbers + i)` related?
3. What is a one-past-the-end pointer used for?
4. Why must a function receive an array's length separately?
5. What does `sizeof` give for an array parameter?

## Further reading

- [Array declarations](https://en.cppreference.com/w/c/language/array)
- [Pointer arithmetic](https://en.cppreference.com/w/c/language/operator_arithmetic)
- [Array subscripting](https://en.cppreference.com/w/c/language/operator_member_access)

## Next lesson

In the next lesson, you will explore **C Strings**. You will learn how C represents strings using character arrays, how null terminators work, and how to read and manipulate strings safely.
