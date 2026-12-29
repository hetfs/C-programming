# Dynamic Memory

Allocate memory when its size is known only while the program runs.

## Learning Objectives

By the end of this lesson, you should be able to:

- Allocate memory with `malloc` and `calloc`.
- Check allocation failures and prevent size-calculation overflow.
- Resize an allocation safely with `realloc`.
- Release allocated memory with `free`.
- Detect a memory leak with LeakSanitizer.

## Prerequisites

- [Pointers and Arrays](03-pointers-and-arrays.md)
- [Object Lifetime](05-object-lifetime.md)

## Allocation Functions

The C standard library provides four functions for managing dynamically allocated memory. They are declared in `<stdlib.h>`.

| Function | Purpose | Initial Contents |
| -------- | ------- | ---------------- |
| `malloc(size)` | Allocate `size` bytes | Indeterminate |
| `calloc(count, size)` | Allocate space for an array | All bytes are zero |
| `realloc(pointer, size)` | Resize an existing allocation | Existing contents are preserved up to the smaller size; any additional bytes are indeterminate |
| `free(pointer)` | Release an allocation | Not applicable |

Allocation functions return `NULL` when an allocation cannot be satisfied.

Avoid requesting zero bytes. The behavior of zero-size allocation requests has special rules and can vary between implementations.

### malloc

`malloc` allocates a requested number of bytes. It does not initialize the allocated storage.

```c
int *values = malloc(5 * sizeof *values);
```

This requests enough storage for five integers. The allocated memory contains indeterminate values until you initialize it.

### calloc

`calloc` allocates space for an array and sets all allocated bytes to zero.

```c
int *values = calloc(5, sizeof *values);
```

This requests storage for five integers with all bytes initially set to zero.

For ordinary integer arrays, this gives the expected initial values of zero. However, zero-filled bytes are not guaranteed to represent the semantic zero value of every possible C type.

## Allocate and Release Memory

Always check whether an allocation succeeded before accessing the memory.

```c
#include <stdio.h>
#include <stdlib.h>

int main(void)
{
    size_t count = 5;
    int *values = calloc(count, sizeof *values);

    if (values == NULL) {
        fprintf(stderr, "Memory allocation failed.\n");
        return EXIT_FAILURE;
    }

    values[0] = 10;
    values[1] = 20;

    printf("First value: %d\n", values[0]);
    printf("Second value: %d\n", values[1]);

    free(values);
    values = NULL;

    return EXIT_SUCCESS;
}
```

The expression `sizeof *values` calculates the size of the pointed-to type. This keeps the allocation calculation consistent if the pointer's type changes.

C does not require a cast for the result of `malloc` or `calloc`.

The call to `free` releases the allocation. Setting `values` to `NULL` prevents this particular pointer from retaining the old address.

## Check Allocation Size

Allocation-size calculations can overflow before the allocation function receives the requested size.

For example:

```c
size_t bytes = count * sizeof(int);
```

If the multiplication exceeds the maximum value representable by `size_t`, the result wraps according to unsigned arithmetic. The program may then allocate less memory than it needs.

Use `SIZE_MAX`, declared in `<stdint.h>`, to check the multiplication before performing it.

```c
#include <stdint.h>
#include <stdlib.h>

int main(void)
{
    size_t count = 5;

    if (count == 0 || count > SIZE_MAX / sizeof(int)) {
        return EXIT_FAILURE;
    }

    int *values = malloc(count * sizeof *values);

    if (values == NULL) {
        return EXIT_FAILURE;
    }

    /* Use the allocated memory. */

    free(values);

    return EXIT_SUCCESS;
}
```

The check ensures that the multiplication fits in `size_t`. It also rejects a zero element count.

Apply the same check when calculating the size passed to `calloc` or `realloc`. Do not rely on an allocation function to protect every multiplication performed by your program.

## Rules for free

Follow these rules whenever you release allocated memory:

- Call `free` only with `NULL` or a pointer returned by an allocation function.
- Pass the allocation's current base address, not a pointer to one of its elements.
- Release each allocation at most once.
- Do not access the allocated object after releasing it.
- Call `free(NULL)` safely when a pointer does not refer to an allocation.

For example:

```c
int *values = malloc(5 * sizeof *values);

if (values != NULL) {
    free(values);
    values = NULL;
}
```

Setting one pointer to `NULL` does not update other pointers that contain the same address. Those other pointers must not be used to access the released memory.

## Resize an Allocation

Use `realloc` to change the size of an existing allocation.

```c
int *resized = realloc(values, new_size);
```

The function attempts to resize the allocation and returns a pointer to the resized storage.

There are two important outcomes:

- **Success:** The returned pointer refers to the resized allocation. The previous pointer and any other pointers into the old allocation must no longer be used.
- **Failure:** The function returns `NULL`, and the original allocation remains valid and unchanged.

Never assign the result directly to the only pointer holding the original allocation:

```c
values = realloc(values, new_size); // Risky
```

If `realloc` fails, the original allocation remains allocated, but its address is lost when the pointer is overwritten. This causes a memory leak.

Use a temporary pointer instead:

```c
int *resized = realloc(values, new_size);

if (resized == NULL) {
    free(values);
    return EXIT_FAILURE;
}

values = resized;
```

The original pointer remains available until the resize succeeds.

`realloc(NULL, size)` behaves like `malloc(size)`. Avoid passing zero as the requested size.

## Build a Growing Array

A dynamically allocated array can grow as more elements become available.

The following program starts with no allocation and doubles its capacity whenever the current storage is full.

```c
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>

int main(void)
{
    int *items = NULL;
    size_t count = 0;
    size_t capacity = 0;

    for (int i = 1; i <= 10; i++) {
        if (count == capacity) {
            size_t new_capacity = capacity == 0 ? 4 : capacity * 2;

            if (new_capacity > SIZE_MAX / sizeof *items) {
                free(items);
                return EXIT_FAILURE;
            }

            int *resized = realloc(
                items,
                new_capacity * sizeof *items
            );

            if (resized == NULL) {
                free(items);
                return EXIT_FAILURE;
            }

            items = resized;
            capacity = new_capacity;
        }

        items[count] = i * i;
        count++;
    }

    printf("Count: %zu, capacity: %zu\n", count, capacity);
    printf("Last: %d\n", items[count - 1]);

    free(items);

    return EXIT_SUCCESS;
}
```

Output:

```text
Count: 10, capacity: 16
Last: 100
```

The program uses two separate values:

- `count` tracks the number of elements currently stored.
- `capacity` tracks the number of elements the allocation can hold.

The initial capacity is four. When the array becomes full, the program doubles its capacity.

The size check prevents the multiplication by `sizeof *items` from exceeding `SIZE_MAX`. The temporary pointer ensures that a failed `realloc` does not lose the original allocation.

After a successful resize, the program updates `items` and `capacity`. Any previous pointers into the old allocation must not be used.

The final `free` releases the allocation after the program finishes using the array.

## Detect a Memory Leak

A **memory leak** occurs when allocated memory is no longer needed but is not released.

Consider this deliberately incorrect program:

```c
#include <stdio.h>
#include <stdlib.h>

int main(void)
{
    int *number = malloc(sizeof *number);

    if (number == NULL) {
        return EXIT_FAILURE;
    }

    *number = 42;

    printf("%d\n", *number);

    return EXIT_SUCCESS; // Missing free(number)
}
```

The program allocates memory and uses it successfully, but it never calls `free`.

On Linux, build it using the [sanitizer commands](../best-practices/sanitizers.md#compile-and-run) and run it.

AddressSanitizer with LeakSanitizer enabled should report the allocation that was not released.

See [platform support](../best-practices/sanitizers.md#platform-support) for compiler and runtime limitations.

The corrected program releases the allocation before returning:

```c
free(number);
number = NULL;
```

Operating systems usually reclaim a process's memory when it exits. However, relying on process termination does not replace correct resource management. Long-running programs can accumulate leaked allocations and eventually exhaust available memory.

## Common Mistakes

- Using allocated memory before checking whether allocation succeeded.
- Reading uninitialized memory returned by `malloc`.
- Multiplying allocation dimensions without checking for overflow.
- Losing the original pointer when `realloc` fails.
- Using an old pointer after a successful `realloc`.
- Accessing memory after calling `free`.
- Releasing the same allocation more than once.
- Forgetting to release memory when it is no longer needed.

## Exercises

1. Allocate an array of `double`, fill it with values, calculate its average, and release the allocation.
2. Fix the memory leak in the example.
3. Extend the growing-array program to store 100 elements and print the capacity each time it changes.
4. Explain what happens when `realloc` fails and its result is assigned directly to the original pointer.
5. Modify the growing-array program to handle allocation failure without losing the original allocation.
6. Explain why setting one pointer to `NULL` does not invalidate other pointers to the same allocation.

## Knowledge Check

1. How do `malloc` and `calloc` differ?
2. Why should you check an allocation-size calculation before multiplying?
3. Why should you assign the result of `realloc` to a temporary pointer?
4. What happens to the original allocation when `realloc` fails?
5. What does `free(NULL)` do?
6. What is a memory leak?
7. Why must you not use a pointer after its allocation has been released?

## Further Reading

- [`malloc`](https://en.cppreference.com/w/c/memory/malloc)
- [`calloc`](https://en.cppreference.com/w/c/memory/calloc)
- [`realloc`](https://en.cppreference.com/w/c/memory/realloc)
- [`free`](https://en.cppreference.com/w/c/memory/free)

## Next Lesson

In the next lesson, you will explore **[Memory Management and Ownership](07-memory-management.md)**. You will learn how to track allocated resources, establish ownership responsibilities, and organize cleanup so that memory is released safely and consistently.
