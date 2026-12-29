# Enumerations and typedef

Name related constants and give types readable aliases.

## Learning objectives

By the end of this lesson, you should be able to:

- Define enumerations and assign values.
- Use enumerations with `switch`.
- Validate integers before converting them.
- Create type aliases with `typedef`.

## Prerequisites

- [Conditionals and loops](../module-01/12-conditionals-loops.md)
- [Structures](01-structures.md)
- [Structure arrays and nested structures](02-structure-arrays.md)

## Enumerations

An enumeration names a set of integer constants.

```c
enum priority {
    PRIORITY_LOW,    // 0
    PRIORITY_MEDIUM, // 1
    PRIORITY_HIGH    // 2
};

enum priority selected = PRIORITY_HIGH;
```

The first enumerator is 0 by default, and each following one is one more than the last. You can set values, and two names may share one:

```c
enum result {
    RESULT_SUCCESS = 1,
    RESULT_WARNING,     // 2
    RESULT_ERROR = 10,
    RESULT_UNKNOWN      // 11
};
```

In C17, each value must fit in an `int`. Enumerator names must not clash with other ordinary names, such as variables and functions, in the same scope.

An enumeration object can hold values that have no name, so check external input.

## typedef

`typedef` creates an alias, not a new type.

```c
typedef unsigned int item_count;

typedef struct point {
    double x;
    double y;
} point;

point position = {2.5, 4.0}; // Same type as struct point
```

Use an alias when it makes code clearer, not just to save a keyword.

## Task status

```c
#include <stdbool.h>
#include <stddef.h>
#include <stdio.h>

typedef enum task_status {
    TASK_PENDING,
    TASK_IN_PROGRESS,
    TASK_COMPLETED,
    TASK_CANCELLED
} task_status;

static const char *status_name(task_status status)
{
    switch (status) {
    case TASK_PENDING:
        return "Pending";
    case TASK_IN_PROGRESS:
        return "In progress";
    case TASK_COMPLETED:
        return "Completed";
    case TASK_CANCELLED:
        return "Cancelled";
    }
    return "Unknown";
}

static bool to_status(int value, task_status *status)
{
    if (status == NULL || value < TASK_PENDING || value > TASK_CANCELLED) {
        return false;
    }
    *status = (task_status)value;
    return true;
}

int main(void)
{
    task_status status = TASK_IN_PROGRESS;
    printf("Current: %s\n", status_name(status));

    if (to_status(2, &status)) {
        printf("Updated: %s\n", status_name(status));
    }
    if (!to_status(9, &status)) {
        puts("9 is not a status");
    }
    return 0;
}
```

Output:

```text
Current: In progress
Updated: Completed
9 is not a status
```

The `switch` has no `default`, so with `-Wall` the compiler can warn when you add an enumerator but forget its case. The final `return` handles unnamed values.

The range check works because these values are consecutive. Otherwise, test each valid value.

## Common mistakes

- Assuming values are always consecutive.
- Converting input without validating it.
- Forgetting `break` in a `switch` whose cases don't return.
- Treating a `typedef` alias as a distinct type.

## Exercises

1. Define `enum day` and print each day's name with a `switch`.
2. Add `TASK_BLOCKED` without a `case`, compile and read the warning.
3. Define `payment_status` with `typedef` and validate an integer for it.
4. Validate `enum result` values, which are not consecutive.
5. Create an alias for `struct book`.

## Knowledge check

1. What value does the first enumerator get by default?
2. Can two enumerators have the same value?
3. Why validate input before converting it to an enumeration?
4. Does `typedef` create a new type?

## Further reading

- [Enumerations](https://en.cppreference.com/w/c/language/enum)
- [`typedef`](https://en.cppreference.com/w/c/language/typedef)
- [Coding style](../best-practices/coding-style.md)
- [Secure coding](../best-practices/secure-coding.md)

## Next lesson

In the next lesson, you will explore **[Unions](04-unions.md)**. You will learn how members share storage and how to track which one is in use.
