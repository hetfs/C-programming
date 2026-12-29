# Opaque types

Hide a structure's representation and control access through functions.

## Learning objectives

By the end of this lesson, you should be able to:

- Declare an incomplete type and define it privately.
- Provide access through public functions.
- Manage an opaque object's lifetime.
- Choose between public and opaque structures.

## Prerequisites

- [Structures](01-structures.md)
- [Modular design](06-modular-design.md)
- [Ownership](../module-02/07-memory-management.md)

## Incomplete types

Declaring a structure tag without members creates an **incomplete type**:

```c
struct counter;
```

Code that sees only this declaration can declare and pass
`struct counter *` pointers. It cannot access structure members, use
`sizeof` on the structure, or create an object of that structure type.

An **opaque type** keeps the structure definition in one source file.
Other files see only the incomplete type and interact with it through
public functions.

## A counter module

Consider this project layout:

```text
counter/
├── counter.h
├── counter.c
├── main.c
└── test_counter.c
```

Each file has a specific responsibility:

| File | Responsibility |
| --- | --- |
| `counter.h` | Declares the public interface. |
| `counter.c` | Defines the private structure and its operations. |
| `main.c` | Demonstrates how to use the counter. |
| `test_counter.c` | Tests the public interface. |

### Public interface

Create `counter.h`:

```c
#ifndef COUNTER_H
#define COUNTER_H

#include <stdbool.h>

typedef struct counter counter;

// Creates a counter with an initial value.
// The caller owns the returned object and must destroy it.
// Returns NULL if allocation fails.
counter *counter_create(int initial_value);

// Releases the counter. Accepts NULL.
void counter_destroy(counter *instance);

// Increments the counter unless it is NULL or already INT_MAX.
bool counter_increment(counter *instance);

// Stores the counter value in value.
// Returns false if either pointer is NULL.
bool counter_get_value(const counter *instance, int *value);

#endif
```

The declaration:

```c
typedef struct counter counter;
```

introduces the `counter` type without revealing its members.

Callers can declare pointers to `counter`, but they cannot access its
private representation.

### Private implementation

Create `counter.c`:

```c
#include "counter.h"

#include <limits.h>
#include <stdlib.h>

struct counter {
    int value;
};

counter *counter_create(int initial_value)
{
    counter *instance = malloc(sizeof *instance);

    if (instance == NULL) {
        return NULL;
    }

    instance->value = initial_value;

    return instance;
}

void counter_destroy(counter *instance)
{
    free(instance);
}

bool counter_increment(counter *instance)
{
    if (instance == NULL || instance->value == INT_MAX) {
        return false;
    }

    instance->value++;

    return true;
}

bool counter_get_value(const counter *instance, int *value)
{
    if (instance == NULL || value == NULL) {
        return false;
    }

    *value = instance->value;

    return true;
}
```

The complete structure definition exists only in `counter.c`.

The implementation provides four operations:

- `counter_create` allocates and initializes a counter.
- `counter_destroy` releases the allocated object.
- `counter_increment` increases its value.
- `counter_get_value` retrieves its value through an output parameter.

The increment function checks `INT_MAX` before modifying the value.
This prevents signed integer overflow.

The getter uses an output parameter to separate the operation's
success status from the retrieved value.

### Using the counter

Create `main.c`:

```c
#include <stdio.h>
#include <stdlib.h>

#include "counter.h"

int main(void)
{
    counter *instance = counter_create(10);

    if (instance == NULL) {
        fputs("Could not create counter\n", stderr);
        return EXIT_FAILURE;
    }

    int value = 0;
    int status = EXIT_FAILURE;

    if (counter_increment(instance) &&
        counter_get_value(instance, &value)) {
        printf("Counter: %d\n", value);
        status = EXIT_SUCCESS;
    }

    counter_destroy(instance);

    return status;
}
```

Expected output:

```text
Counter: 11
```

The application does not know how the counter stores its value.

For example, this statement in `main.c` would not compile:

```c
instance->value = 100;
```

The compiler cannot access `value` because the structure definition
is private to `counter.c`.

### Testing the public interface

Create `test_counter.c`:

```c
#include <limits.h>
#include <stdbool.h>
#include <stddef.h>
#include <stdio.h>
#include <stdlib.h>

#include "counter.h"

static int failures = 0;

static void check(bool condition, const char *description)
{
    if (condition) {
        printf("[PASS] %s\n", description);
    } else {
        fprintf(stderr, "[FAIL] %s\n", description);
        failures++;
    }
}

static void test_null_handling(void)
{
    int value = 7;

    check(!counter_increment(NULL),
          "Increment rejects a NULL counter");

    check(!counter_get_value(NULL, &value),
          "Getter rejects a NULL counter");

    check(value == 7,
          "Getter leaves output unchanged on failure");

    check(!counter_get_value(NULL, NULL),
          "Getter rejects NULL arguments");

    counter_destroy(NULL);

    check(true, "Destroy accepts NULL");
}

static void test_normal_operation(void)
{
    counter *instance = counter_create(10);

    check(instance != NULL,
          "Counter creation succeeds");

    if (instance == NULL) {
        return;
    }

    int value = 0;

    check(counter_get_value(instance, &value),
          "Getter retrieves the initial value");

    check(value == 10,
          "Initial value is correct");

    check(counter_increment(instance),
          "Counter increments successfully");

    check(counter_get_value(instance, &value),
          "Getter retrieves the updated value");

    check(value == 11,
          "Updated value is correct");

    counter_destroy(instance);
}

static void test_integer_boundary(void)
{
    counter *instance = counter_create(INT_MAX);

    check(instance != NULL,
          "Counter creation succeeds at INT_MAX");

    if (instance == NULL) {
        return;
    }

    int value = 0;

    check(!counter_increment(instance),
          "Counter rejects increment at INT_MAX");

    check(counter_get_value(instance, &value),
          "Getter retrieves the boundary value");

    check(value == INT_MAX,
          "Boundary value remains unchanged");

    counter_destroy(instance);
}

int main(void)
{
    test_null_handling();
    test_normal_operation();
    test_integer_boundary();

    if (failures != 0) {
        fprintf(stderr, "\n%d test(s) failed\n", failures);
        return EXIT_FAILURE;
    }

    puts("\nAll tests passed");

    return EXIT_SUCCESS;
}
```

The test program checks the public interface without accessing the
private structure.

It covers:

- Handling of `NULL` pointers.
- Preservation of the output parameter when retrieval fails.
- Creation and initialization.
- Successful increment and retrieval.
- Rejection of an increment at `INT_MAX`.
- Safe destruction of a `NULL` pointer.

The test harness does not depend on `assert()`. Its checks remain
active even when `NDEBUG` is defined.

## Build and test

The examples use C17 and Clang as the course's primary compiler.

Run these commands from the `counter/` directory.

### Compile the application

```bash
clang -std=c17 -Wall -Wextra -Wpedantic \
    main.c counter.c -o counter
```

### Compile the test program

```bash
clang -std=c17 -Wall -Wextra -Wpedantic \
    test_counter.c counter.c -o test_counter
```

### Run both programs

```bash
./counter
./test_counter
```

The application should display:

```text
Counter: 11
```

The test program should display individual passing checks followed
by:

```text
All tests passed
```

### Run with sanitizers

When the compiler and platform support AddressSanitizer and
UndefinedBehaviorSanitizer, build the programs with:

```bash
clang -std=c17 -Wall -Wextra -Wpedantic -g -O1 \
    -fsanitize=address,undefined \
    -fno-omit-frame-pointer \
    main.c counter.c -o counter
```

Build the test program:

```bash
clang -std=c17 -Wall -Wextra -Wpedantic -g -O1 \
    -fsanitize=address,undefined \
    -fno-omit-frame-pointer \
    test_counter.c counter.c -o test_counter
```

Run the programs:

```bash
./counter
./test_counter
```

Sanitizers help detect certain memory errors and undefined behavior
during execution. They do not prove that every possible execution
path is correct.

### Windows PowerShell

On Windows, add `.exe` to the output names:

```powershell
clang -std=c17 -Wall -Wextra -Wpedantic `
    main.c counter.c -o counter.exe

clang -std=c17 -Wall -Wextra -Wpedantic `
    test_counter.c counter.c -o test_counter.exe
```

Run the programs:

```powershell
.\counter.exe
.\test_counter.exe
```

## Ownership

The function `counter_create` allocates memory and returns its address.
The caller becomes responsible for releasing that allocation.

Follow these ownership rules:

1. Check whether `counter_create` returned `NULL`.
2. Call `counter_destroy` when the counter is no longer needed.
3. Destroy each allocated counter exactly once.
4. Stop using every pointer to the object after it is destroyed.

A pointer copy does not create another counter:

```c
counter *first = counter_create(10);
counter *second = first;
```

Both pointers refer to the same object. Destroying the object through
`first` also makes `second` unusable.

Setting `first` to `NULL` does not update `second`.

The counter functions can detect `NULL` pointers, but they cannot
detect dangling pointers or determine whether an arbitrary non-null
pointer refers to a valid object.

## Public or opaque structures?

A public structure exposes its members to every source file that
includes its header.

An opaque structure hides its members and requires callers to use
functions to interact with the object.

| Consideration | Public structure | Opaque structure |
| --- | --- | --- |
| Member access | Direct | Through functions |
| Representation | Exposed | Hidden |
| Encapsulation | Limited | Stronger |
| Implementation changes | May affect callers | Usually isolated |
| Allocation | Can use automatic storage | Often uses dynamic allocation |
| API complexity | Usually simpler | Requires an interface |

Opaque types are useful when a module must protect internal
invariants, control object lifetime, or allow implementation details
to change without exposing them to callers.

Changing a private structure does not normally require editing
caller source code. However, callers must still be recompiled and
relinked when the implementation changes.

Use a public structure when direct member access is appropriate and
the representation is intentionally part of the interface.

## Common mistakes

- Defining the complete structure in the public header.
- Accessing private members from another source file.
- Forgetting to check allocation failure.
- Forgetting to destroy an allocated object.
- Destroying the same object more than once.
- Using a pointer after its object has been destroyed.
- Assuming a `NULL` check can detect every invalid pointer.
- Assuming copying a pointer creates an independent object.

## Exercises

1. Add `counter_reset` to set the counter to a new value.
2. Add `counter_decrement` and reject decrements at `INT_MIN`.
3. Add a private member that records the number of successful
   increments. Provide a public function to retrieve that count.
4. Add tests for the new functions, including their boundary cases.
5. Try to access `value` from `main.c` and explain the compiler error.
6. Explain why setting one pointer to `NULL` does not make its aliases
   safe to use.

## Knowledge check

1. What is an incomplete type?
2. Why can callers declare a pointer to `counter` but not a
   `counter` object?
3. Where is the complete structure definition stored?
4. Who owns the object returned by `counter_create`?
5. Why should an opaque object be destroyed exactly once?
6. What is the difference between a public and an opaque structure?
7. What can a function check when it receives a pointer?

## Further reading

- [C type declarations](https://en.cppreference.com/w/c/language/type)
- [C structure declarations](https://en.cppreference.com/w/c/language/struct)
- [C memory management](https://en.cppreference.com/w/c/memory)
- [Coding style](../best-practices/coding-style.md)
- [Secure coding](../best-practices/secure-coding.md)

## Next lesson

In the next lesson, you will explore **[Libraries and CMake targets](08-libraries.md)**. You will learn to build reusable libraries, organize CMake targets, and declare the dependencies that their users need.
