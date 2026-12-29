# Structures

Group related values into one object.

## Learning objectives

By the end of this lesson, you should be able to:

- Define a structure type and initialize objects.
- Access and change members.
- Assign, return and pass structures.
- Use pointers to structures.

## Prerequisites

- [Functions, scope and recursion](../module-01/13-functions.md)
- [Pointers and addresses](../module-02/01-pointers.md)
- [Arrays and bounds](../module-02/02-arrays.md)
- [C strings](../module-02/04-strings.md)

## Define a structure

A structure type groups members, which may have different types.

```c
struct student {
    char name[50];
    int age;
    double score;
};
```

`student` is the structure's **tag**, and the type is written `struct student`. The definition creates no object. It needs the closing semicolon.

## Declare and initialize

```c
struct student first = {"Ama", 20, 95.5};              // In member order
struct student second = {.name = "Kojo", .score = 88}; // By name
struct student third = {0};                            // All zero
struct student fourth;                                 // Indeterminate
```

Designated initializers name the members, so prefer them. Members left out of an initializer are set to zero. A local structure with no initializer must be assigned before it is read.

## Access members

Use the dot operator:

```c
first.age = 21;
printf("%s: %.2f\n", first.name, first.score);
```

An array member cannot be assigned with `=`. Copy text into it instead:

```c
snprintf(first.name, sizeof first.name, "%s", "Abena");
```

Longer text is truncated. Check the return value of `snprintf` if that matters.

## Assignment and comparison

Unlike arrays, structures of the same type can be assigned. This copies every member, including array members:

```c
struct student copy = first;
copy.age = 30; // first.age is unchanged
```

Pointer members are copied as addresses, so both structures then refer to the same data. Decide which one owns it. See [ownership](../module-02/07-memory-management.md).

C has no `==` for structures. Compare the members you care about, using `strcmp` for names. `memcmp` is unreliable, because structures may contain padding bytes.

## Structures and functions

Passing or returning a structure copies it. A pointer avoids the copy and lets a function change the original.

```c
#include <stdio.h>

struct student {
    char name[50];
    int age;
    double score;
};

static struct student make_student(void)
{
    struct student result = {.name = "Ama", .age = 20, .score = 95.5};
    return result;
}

static void print_student(const struct student *record)
{
    printf("%s, %d, %.2f\n", record->name, record->age, record->score);
}

static void set_score(struct student *record, double score)
{
    record->score = score;
}

int main(void)
{
    struct student first = make_student();
    struct student second = first;

    snprintf(second.name, sizeof second.name, "%s", "Kojo");
    set_score(&second, 88.0);

    print_student(&first);
    print_student(&second);
    return 0;
}
```

Output:

```text
Ama, 20, 95.50
Kojo, 20, 88.00
```

Use `const` when a function only reads the structure.

## The arrow operator

`record->score` means `(*record).score`. The parentheses matter, because `.` binds more tightly than `*`. Use `.` with a structure and `->` with a pointer to one.

The pointer must refer to a live object. A `NULL` check catches only null pointers, not other invalid ones.

## Common mistakes

- Omitting the semicolon after the definition.
- Writing `student` instead of `struct student`.
- Assigning a string to an array member with `=`.
- Assuming assignment copies the data behind pointer members.

## Exercises

1. Define `struct book` with a title, author and year.
2. Initialize two books with designated initializers and print them.
3. Write a function that updates a book's year through a pointer.
4. Write `bool same_book(const struct book *a, const struct book *b)`.
5. Copy a book, change the copy and show that the original is unchanged.

## Knowledge check

1. What problem do structures solve?
2. How does a type definition differ from an object?
3. When do you use `.` and when `->`?
4. What does structure assignment copy?
5. Why not compare structures with `memcmp`?

## Further reading

- [Structure declaration](https://en.cppreference.com/w/c/language/struct)
- [Initialization of structures](https://en.cppreference.com/w/c/language/struct_initialization)
- [Coding style](../best-practices/coding-style.md)
- [Secure coding](../best-practices/secure-coding.md)

## Next lesson

In the next lesson, you will explore **[Structure arrays and nested structures](02-structure-arrays.md)**. You will learn to manage collections of records and place structures inside other structures.
