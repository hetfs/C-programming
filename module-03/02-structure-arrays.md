# Structure arrays and nested structures

Manage collections of records and place structures inside structures.

## Learning objectives

By the end of this lesson, you should be able to:

- Declare and process arrays of structures.
- Pass them to functions with their length.
- Nest structures and access inner members.
- Allocate and release an array of structures.

## Prerequisites

- [Structures](01-structures.md)
- [Pointers and arrays](../module-02/03-pointers-and-arrays.md)
- [Dynamic memory](../module-02/06-dynamic-memory.md)

## Arrays of structures

Each element is a separate structure.

```c
struct student {
    char name[50];
    double score;
};

struct student students[] = {
    {.name = "Ama", .score = 95.5},
    {.name = "Kojo", .score = 88.0},
};
size_t count = sizeof students / sizeof students[0];
```

Index first, then select the member, as in `students[1].score`. A function receives only a pointer to the first element, so pass `count` with it.

## Nested structures

A member can itself be a structure. Define the inner type first.

```c
struct date {
    int year;
    int month;
    int day;
};

struct student {
    char name[50];
    double score;
    struct date enrolled;
};
```

Chain the operators: `student.enrolled.year`, or `record->enrolled.year` through a pointer. Assigning the outer structure also copies the inner one.

## Process records

```c
#include <stddef.h>
#include <stdio.h>

struct date {
    int year;
    int month;
    int day;
};

struct student {
    char name[50];
    double score;
    struct date enrolled;
};

static void print_student(const struct student *record)
{
    printf("%s: %.1f, enrolled %04d-%02d-%02d\n", record->name,
           record->score, record->enrolled.year, record->enrolled.month,
           record->enrolled.day);
}

// Returns the first highest scorer, or NULL if count is zero.
static const struct student *top_student(const struct student records[],
                                         size_t count)
{
    const struct student *best = NULL;

    for (size_t i = 0; i < count; i++) {
        if (best == NULL || records[i].score > best->score) {
            best = &records[i];
        }
    }
    return best;
}

int main(void)
{
    struct student students[] = {
        {.name = "Ama", .score = 95.5, .enrolled = {2026, 9, 1}},
        {.name = "Kojo", .score = 88.0, .enrolled = {2026, 9, 2}},
        {.name = "Abena",
         .score = 92.0,
         .enrolled = {.year = 2026, .month = 9, .day = 3}},
    };
    size_t count = sizeof students / sizeof students[0];

    for (size_t i = 0; i < count; i++) {
        print_student(&students[i]);
    }

    const struct student *best = top_student(students, count);
    if (best != NULL) {
        printf("Top: %s\n", best->name);
    }
    return 0;
}
```

Output:

```text
Ama: 95.5, enrolled 2026-09-01
Kojo: 88.0, enrolled 2026-09-02
Abena: 92.0, enrolled 2026-09-03
Top: Ama
```

`top_student` returns a pointer into the caller's array. It is valid only while that array exists.

## Allocate an array

When the count is known only at run time:

```c
if (count == 0 || count > SIZE_MAX / sizeof(struct student)) {
    return EXIT_FAILURE;
}

struct student *records = malloc(count * sizeof *records);
if (records == NULL) {
    return EXIT_FAILURE;
}

for (size_t i = 0; i < count; i++) {
    records[i] = (struct student){0};
}

// Use the records
free(records);
```

This needs `<stdint.h>` and `<stdlib.h>`. `(struct student){0}` sets every member to zero. Free the whole array once, never a single element.

To grow the array, follow the [`realloc` pattern](../module-02/06-dynamic-memory.md#grow-an-array). After a successful resize, discard old element pointers.

## Exercises

1. Store five books in an array and print them.
2. Find the oldest book, handling an empty array.
3. Add a nested `struct author` to `struct book`.
4. Raise every score by a given amount without exceeding 100.
5. Allocate `count` students, fill them and free the array.

## Knowledge check

1. What does `students[2].name` access?
2. Why pass the count with the array?
3. How do you reach a nested member through a pointer?
4. When does a pointer to an element become invalid?

## Further reading

- [Structure declaration](https://en.cppreference.com/w/c/language/struct)
- [Initialization of structures](https://en.cppreference.com/w/c/language/struct_initialization)
- [Coding style](../best-practices/coding-style.md)
- [Secure coding](../best-practices/secure-coding.md)

## Next lesson

In the next lesson, you will explore **[Enumerations and typedef](03-enums-and-typedef.md)**. You will learn to name related constants and create type aliases that make code easier to read.
