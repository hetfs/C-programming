# Unions

Let alternative members share storage, and track which one is in use.

## Learning objectives

By the end of this lesson, you should be able to:

- Define, initialize and access unions.
- Compare unions with structures.
- Track the stored member with an enumeration.
- Avoid reading the wrong member.

## Prerequisites

- [Structures](01-structures.md)
- [Enumerations and typedef](03-enums-and-typedef.md)

## Shared storage

```c
union number {
    int integer;
    double decimal;
};

union number first = {42};                 // First member
union number second = {.decimal = 15.75};  // Named member

first.decimal = 2.5; // Replaces the stored integer
```

All members start at the same address. A union is large enough for its largest member and suitably aligned for all of them, so it may include padding. Use `sizeof` rather than assuming a size.

| | Structure | Union |
| --- | --- | --- |
| Storage | Separate for each member | Shared |
| Holds | All members together | One member's value at a time |
| Use for | Related data | Alternative forms of one value |

## Reading another member

C17 lets you read a member other than the one last stored. The stored bytes are reinterpreted as the new type, which is not a numeric conversion. The result depends on the implementation and may be unusable, so avoid it unless you are deliberately studying representation.

To convert a number, read the member that was stored and cast its value:

```c
union number whole = {.integer = 42};
double converted = (double)whole.integer;
```

## Tagged unions

A union does not record which member is in use. Store an enumeration beside it, called a **tag**, and change both together.

```c
#include <stddef.h>
#include <stdio.h>

typedef enum value_type {
    VALUE_INTEGER,
    VALUE_DECIMAL,
    VALUE_TEXT
} value_type;

typedef struct value {
    value_type type;
    union {
        int integer;
        double decimal;
        const char *text; // Borrowed
    } data;
} value;

static void set_decimal(value *item, double number)
{
    if (item == NULL) {
        return;
    }
    item->type = VALUE_DECIMAL;
    item->data.decimal = number;
}

static void print_value(const value *item)
{
    if (item == NULL) {
        return;
    }

    switch (item->type) {
    case VALUE_INTEGER:
        printf("Integer: %d\n", item->data.integer);
        return;
    case VALUE_DECIMAL:
        printf("Decimal: %.2f\n", item->data.decimal);
        return;
    case VALUE_TEXT:
        printf("Text: %s\n",
               item->data.text != NULL ? item->data.text : "(none)");
        return;
    }
    puts("Invalid value type");
}

int main(void)
{
    value values[] = {
        {.type = VALUE_INTEGER, .data.integer = 42},
        {.type = VALUE_DECIMAL, .data.decimal = 19.95},
        {.type = VALUE_TEXT, .data.text = "Hello, C!"},
    };
    size_t count = sizeof values / sizeof values[0];

    for (size_t i = 0; i < count; i++) {
        print_value(&values[i]);
    }

    set_decimal(&values[0], 2.5);
    print_value(&values[0]);
    return 0;
}
```

Output:

```text
Integer: 42
Decimal: 19.95
Text: Hello, C!
Decimal: 2.50
```

The `switch` has no `default`, so the compiler can warn about a missing case. The line after it handles an invalid tag.

Assigning the whole structure copies the tag and the union together. A `text` pointer is copied as an address, so the string must outlive every copy.

## Common mistakes

- Expecting members to keep separate values.
- Changing the union without updating the tag.
- Treating a different member as a type conversion.

## Exercises

1. Compare `sizeof` for a structure and a union with the same members.
2. Add a `char` alternative to `value`, with its tag.
3. Write `set_integer` and `set_text`.
4. Add an enumerator without a `case` and read the compiler warning.

## Knowledge check

1. How does union storage differ from structure storage?
2. What determines a union's minimum size?
3. Why keep a tag?
4. Is reading a different member a conversion?

## Further reading

- [Union declaration](https://en.cppreference.com/w/c/language/union)
- [Initialization of structures and unions](https://en.cppreference.com/w/c/language/struct_initialization)
- [Coding style](../best-practices/coding-style.md)
- [Secure coding](../best-practices/secure-coding.md)

## Next lesson

In the next lesson, you will explore **[Preprocessor and macros](05-preprocessor.md)**. You will learn how preprocessing directives work, how to write macros safely and how to use conditional compilation.
