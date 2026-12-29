# Memory management and ownership

Make it clear who releases each allocation, on success and on failure.

## Learning Objectives

By the end of this lesson, you should be able to:

- Identify which part of a program owns an allocation.
- Distinguish owning, borrowing, and transferring memory.
- Release allocated memory on every exit path.
- Recognize memory leaks, double frees, and use-after-free errors.

## Prerequisites

- [Object Lifetime](05-object-lifetime.md)
- [Dynamic Memory](06-dynamic-memory.md)

## Ownership

The **owner** of an allocation is responsible for releasing it with `free`. C does not track ownership, so your program must establish and follow clear ownership rules.

| Relationship | Meaning | Who may free it? |
| ------------ | ------- | ---------------- |
| Owner | Holds responsibility for an allocation | The owner, once |
| Borrower | Uses an allocation temporarily without owning it | Not the borrower |
| Transfer | Ownership moves to another part of the program | The new owner |

### Return an Owned Allocation

A function can allocate memory and return it to its caller. The caller becomes responsible for releasing the allocation.

```c
#include <stdlib.h>
#include <string.h>

// Returns a copy that the caller owns and must free, or NULL.
// source must point to a valid null-terminated string.
char *copy_string(const char *source)
{
    if (source == NULL) {
        return NULL;
    }

    size_t size = strlen(source) + 1;
    char *copy = malloc(size);

    if (copy != NULL) {
        memcpy(copy, source, size);
    }

    return copy;
}
```

The `source` parameter is borrowed. The function reads from it but does not release it.

The returned pointer represents a new allocation. Ownership transfers to the caller, which must eventually call `free` on it.

A pointer's type does not indicate whether it owns memory. Document ownership responsibilities when designing functions and APIs.

A borrowed pointer must not be used after the owner's allocation has been released. The borrower must also avoid releasing memory it does not own.

## Clean Up on Every Path

A function may allocate several resources before completing its work. If an allocation fails, previously allocated resources must still be released.

A shared cleanup section helps avoid duplicated cleanup code. Initialize owning pointers to `NULL`, because calling `free(NULL)` is safe.

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

char *copy_string(const char *source)
{
    if (source == NULL) {
        return NULL;
    }

    size_t size = strlen(source) + 1;
    char *copy = malloc(size);

    if (copy != NULL) {
        memcpy(copy, source, size);
    }

    return copy;
}

int main(void)
{
    int status = EXIT_FAILURE;
    char *first = NULL;
    char *second = NULL;

    first = copy_string("Ada");
    if (first == NULL) {
        goto cleanup;
    }

    second = copy_string("Grace");
    if (second == NULL) {
        goto cleanup;
    }

    printf("%s and %s\n", first, second);
    status = EXIT_SUCCESS;

cleanup:
    free(second);
    free(first);

    return status;
}
```

The program follows one cleanup path:

1. Both pointers start as `NULL`.
2. Each successful allocation becomes owned by `main`.
3. An allocation failure transfers control to `cleanup`.
4. The cleanup section releases both allocations.
5. `free(NULL)` safely handles a pointer whose allocation did not succeed.

The example uses `goto` only to jump forward to a shared cleanup section. This is a common C technique for handling multiple resources and failure paths.

## Common Errors

| Error | Cause | Prevention |
| ----- | ----- | ---------- |
| Memory leak | An allocation is no longer reachable or is never released | Release every owned allocation |
| Double free | The same allocation is released more than once | Maintain one clear owner |
| Use after free | Accessing an allocation after it has been released | Stop using all pointers to the allocation |
| Stale pointer | Using an old pointer after a successful `realloc` | Use the returned pointer and update related references |
| Invalid free | Releasing a local object or an address inside an allocation | Pass only `NULL` or the current allocation base address to `free` |

## Detect a Use-After-Free Error

The following program is deliberately incorrect. It creates two pointers to the same allocation, releases the allocation through one pointer, and then accesses it through the other.

Save it as `main.c`:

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

    int *alias = number;

    free(number);

    printf("%d\n", *alias); // Use after free

    return EXIT_SUCCESS;
}
```

The variable `alias` does not own a separate allocation. It contains another pointer to the same allocated object.

Calling `free(number)` releases that allocation. The object no longer exists, so accessing it through `alias` causes undefined behavior.

### Compile and Run with GCC

On a Linux system with GCC and its AddressSanitizer runtime available, use:

```bash
gcc -std=c17 -Wall -Wextra -Wpedantic -g -O1 \
    -fsanitize=address -fno-omit-frame-pointer \
    main.c -o program

./program
```

GCC may diagnose the use-after-free during compilation, depending on its version and warning analysis. AddressSanitizer checks the instrumented program at runtime and should report a `heap-use-after-free` error when the invalid access executes.

These are different forms of detection:

- **Compiler warning:** Identifies a possible defect through compile-time analysis.
- **AddressSanitizer:** Detects the invalid memory access while the program runs.

Your GCC test demonstrated both forms of detection in your environment.

For the course's broader sanitizer commands and platform limitations, see the [Sanitizer Support and Usage guide](../best-practices/sanitizers.md).

Do not use this program as normal application code. It exists only to demonstrate an invalid memory access.

### Correct the Program

The allocation should remain valid for as long as the program needs to access it.

For example, release the allocation only after its final use:

```c
printf("%d\n", *number);

free(number);
number = NULL;
```

Setting `number` to `NULL` prevents that particular pointer from retaining the old address. It does not update `alias` or make other aliases safe to use.

The safest approach is to stop using every pointer to an allocation before releasing it.

## Common Mistakes

- Assuming C automatically releases memory when a pointer goes out of scope.
- Releasing memory owned by another part of the program.
- Returning a borrowed pointer whose allocation may no longer exist.
- Forgetting to release an allocation when a later operation fails.
- Calling `free` more than once for the same allocation.
- Accessing an allocation after calling `free`.
- Assuming setting one pointer to `NULL` updates its aliases.
- Using pointers from an old allocation after a successful `realloc`.
- Losing ownership information when passing pointers between functions.

## Exercises

1. Fix the use-after-free program and explain why your correction is safe.
2. Write `make_range(size_t count)` that returns an allocated array of integers. Document who owns the returned allocation and who must release it.
3. Add a third string to the cleanup example and ensure every allocation is released on every exit path.
4. Modify the cleanup example so that the third allocation fails. Explain how the first two allocations are released.
5. Write a function that borrows a string and prints it without releasing the caller's allocation.
6. Explain why a pointer copy does not create a separate allocation or transfer ownership.

## Knowledge Check

1. What does it mean for a part of a program to own an allocation?
2. How does borrowing differ from transferring ownership?
3. Why should owning pointers be initialized to `NULL` before using a shared cleanup section?
4. Why can a pointer copy cause a use-after-free error?
5. What is the difference between a compiler warning and an AddressSanitizer report?
6. Why does setting one pointer to `NULL` not make its aliases safe to use?
7. Who should release memory returned by an allocating function?

## Further Reading

- [`free`](https://en.cppreference.com/w/c/memory/free)
- [SEI CERT C: Secure Coding](https://wiki.sei.cmu.edu/confluence/display/c)
- [AddressSanitizer](https://clang.llvm.org/docs/AddressSanitizer.html)

## Next Lesson

In the next lesson, you will explore **[Debugging](08-debugging.md)**. You will learn how to investigate program behavior, use breakpoints, step through execution, and inspect variables to locate defects.
