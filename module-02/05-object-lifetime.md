# Object Lifetime

Understand how long objects exist, so you do not access them after their lifetime ends.

## Learning Objectives

By the end of this lesson, you should be able to:

- Distinguish scope from lifetime.
- Explain automatic, static, thread, and allocated storage duration.
- Return results without creating dangling pointers.
- Detect a use-after-scope error with sanitizers.

## Prerequisites

- [Functions, Scope, and Recursion](../module-01/13-functions.md)
- [Pointers and Addresses](01-pointers.md)
- [Arrays and Bounds](02-arrays.md)
- [C Strings](04-strings.md)

## Scope and Lifetime

**Scope** describes where a name can be used in source code. **Lifetime** describes how long an object exists during program execution.

These concepts are related, but they are not the same.

For example, a local `static` variable has block scope, so its name can only be used inside its block. However, the object has static storage duration, so it exists throughout the program's execution.

A pointer can provide access to an object outside the scope of the object's name, provided the object is still alive. A pointer cannot extend an object's lifetime.

## Storage Duration

C defines four storage durations. They determine how long objects exist.

| Storage duration | Declared or created by | Lifetime | Initial value |
| ---------------- | ---------------------- | -------- | ------------- |
| Automatic | Ordinary local variables and function parameters | Until the associated block or function execution ends | Indeterminate for uninitialized local variables; parameters receive argument values |
| Static | File-scope objects and objects declared with `static` | The entire program execution | Zero-initialized unless explicitly initialized |
| Thread | Objects declared with `_Thread_local` | The lifetime of the thread | Zero-initialized unless explicitly initialized |
| Allocated | Memory obtained through `malloc`, `calloc`, or `realloc` | Until the storage is released | `calloc` sets all bits to zero; `malloc` does not initialize the storage |

Function parameters have automatic storage duration. Their values are initialized from the arguments passed to the function.

C introduced thread storage duration in C11. The `_Thread_local` keyword gives each thread its own instance of an object.

The terms *automatic*, *static*, *thread*, and *allocated* describe storage duration. They do not guarantee a particular physical memory location or memory layout.

## Automatic and Static Local Variables

An ordinary local variable has automatic storage duration. Its lifetime ends when execution leaves its associated block.

A local variable declared with `static` has static storage duration. It retains its value between function calls.

```c
#include <stdio.h>

static void count_calls(void)
{
    int automatic_count = 0;
    static int static_count = 0;

    automatic_count++;
    static_count++;

    printf("%d %d\n", automatic_count, static_count);
}

int main(void)
{
    count_calls();
    count_calls();
    count_calls();

    return 0;
}
```

Output:

```text
1 1
1 2
1 3
```

The automatic variable is initialized each time the function is called. The static variable is initialized once before program execution and retains its value between calls.

Although `static_count` is declared inside `count_calls`, its lifetime is not limited to that function's execution.

## Dangling Pointers

A pointer is dangerous when the object it refers to no longer exists.

Consider this function:

```c
int *broken(void)
{
    int value = 5;

    return &value; // Wrong: value's lifetime ends when the function returns.
}
```

The variable `value` has automatic storage duration. Its lifetime ends when the function returns.

Returning its address does not extend its lifetime. The pointer cannot safely be used to access the expired object. Under C's lifetime rules, the value of a pointer to an object becomes indeterminate when that object's lifetime ends.

Dereferencing such a pointer causes undefined behavior.

## Return Results Safely

There are several ways to return results without returning a pointer to an expired local object.

### Use an output parameter

Let the caller provide an object where the function can store its result.

```c
#include <stddef.h>

void set_square(int value, int *result)
{
    if (result != NULL) {
        *result = value * value;
    }
}
```

The caller owns the result object and passes its address to the function.

This example assumes the multiplication produces a value representable by `int`.

### Return an allocated object

A function can allocate an object and return its address. The allocated object's lifetime continues until its storage is released.

```c
#include <stdio.h>
#include <stdlib.h>

int *make_number(int value)
{
    int *number = malloc(sizeof *number);

    if (number != NULL) {
        *number = value;
    }

    return number;
}

int main(void)
{
    int *number = make_number(42);

    if (number == NULL) {
        return EXIT_FAILURE;
    }

    printf("%d\n", *number);

    free(number);

    return EXIT_SUCCESS;
}
```

The function checks whether allocation succeeded before storing the value. The caller checks the returned pointer and releases the allocated storage with `free`.

The next lesson explains dynamic memory allocation in more detail.

### Return a pointer to a static object

A function can also return the address of a static object.

```c
int *shared_value(void)
{
    static int value = 0;

    return &value;
}
```

The object remains alive throughout program execution. However, every call returns a pointer to the same object. A later call can change the value observed through an earlier pointer.

String literals also have static storage duration. They remain alive throughout program execution, but modifying a string literal causes undefined behavior.

## Detect a Use-After-Scope Error

The following program is deliberately incorrect. It attempts to access an object after its lifetime has ended.

Save it as `main.c`:

```c
#include <stdio.h>

int main(void)
{
    int *pointer = NULL;

    {
        int value = 42;

        pointer = &value;
    }

    printf("%d\n", *pointer); // Undefined behavior
    return 0;
}
```

The variable `value` has automatic storage duration. Its lifetime ends when execution leaves the inner block.

The pointer cannot safely access `value` after that point. Dereferencing it causes undefined behavior.

Build the program using the [sanitizer commands](../best-practices/sanitizers.md#compile-and-run) and run it.

AddressSanitizer can report this error as `stack-use-after-scope`. Check [platform support](../best-practices/sanitizers.md#platform-support) if the expected report does not appear.

Do not use this program as normal application code. It exists only to demonstrate an invalid memory access.

A clean sanitizer run does not prove that every execution path is safe. Sanitizers detect supported errors only when the affected code executes.

## Common Mistakes

- Assuming scope and lifetime mean the same thing.
- Returning the address of an ordinary local variable.
- Dereferencing a pointer after the referenced object's lifetime ends.
- Assuming a local `static` variable is destroyed when its function returns.
- Forgetting to release allocated storage.
- Assuming a pointer extends the lifetime of the object it references.

## Exercises

1. Write a function that returns a new ID on each call using a `static` local variable.
2. Fix `broken` by using an output parameter.
3. Fix the sanitizer example by moving `value` into the outer block.
4. Write a function that returns an allocated `double`. Check the result and release the allocated storage in the caller.
5. Explain why a pointer to a local `static` variable remains valid after its function returns.

## Knowledge Check

1. How do scope and lifetime differ?
2. When does an automatic object's lifetime end?
3. What value does an uninitialized static `int` have?
4. What happens to a pointer when the object it refers to reaches the end of its lifetime?
5. Who is responsible for releasing an allocated object returned by a function?
6. Why is a dangling pointer dangerous even if the program appears to work?

## Further Reading

- [Storage Duration](https://en.cppreference.com/w/c/language/storage_duration)
- [Object Lifetime](https://en.cppreference.com/w/c/language/lifetime)
- [AddressSanitizer](https://clang.llvm.org/docs/AddressSanitizer.html)

## Next Lesson

In the next lesson, you will explore **[Dynamic Memory](06-dynamic-memory.md)**. You will learn how to allocate, resize, and release memory with the C standard library, and how to handle allocation failures safely.
