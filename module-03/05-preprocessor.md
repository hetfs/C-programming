# Preprocessor and macros

Understand how source code is transformed before compilation.

## Learning objectives

By the end of this lesson, you should be able to:

- Write object-like and function-like macros safely.
- Use conditional compilation.
- Use predefined macros.
- Inspect preprocessor output.

## Prerequisites

- [Header and source files](../module-01/14-header-source-files.md)
- [Enumerations and typedef](03-enums-and-typedef.md)
- [Unions](04-unions.md)

## The preprocessor

The preprocessor handles lines beginning with `#` and expands macros before the code is compiled. It does not run C statements.

| Directive | Purpose |
| --------- | ------- |
| `#include` | Insert a file |
| `#define`, `#undef` | Define or remove a macro |
| `#if`, `#ifdef`, `#ifndef` | Start a conditional section |
| `#elif`, `#else`, `#endif` | Continue or end it |
| `#error` | Stop with an error message |

To see the output:

```bash
clang -std=c17 -E main.c
```

## Object-like macros

```c
#define MAX_STUDENTS 100
#define COURSE_NAME "C Programming"
```

Each use of the name is replaced by the text. Do not end the definition with a semicolon. `#undef MAX_STUDENTS` removes a macro.

A macro has no type or scope of its own. For typed values, consider `enum` or `const`:

```c
enum { BUFFER_SIZE = 256 };         // Integer constant expression
const double conversion_factor = 1.8;
```

## Function-like macros

No space may separate the name and `(`. Parenthesize each parameter and the whole expression:

```c
#define SQUARE(value) ((value) * (value))
```

`SQUARE(2 + 3)` gives 25. Without the parentheses, it would expand to `2 + 3 * 2 + 3`, which is 11.

An argument can be evaluated more than once. `SQUARE(number++)` is undefined behavior. A function evaluates it once and checks its type, so prefer one:

```c
static inline int square(int value)
{
    return value * value;
}
```

Wrap a macro containing several statements in `do { ... } while (0)`, so it behaves as one statement:

```c
#define SWAP_INT(a, b)          \
    do {                        \
        int temporary = (a);    \
        (a) = (b);              \
        (b) = temporary;        \
    } while (0)
```

A backslash at the very end of a line continues the definition. Do not pass a variable named `temporary` to this macro.

## Variadic macros

`...` accepts extra arguments, available as `__VA_ARGS__`. In C17, pass at least one.

```c
#define LOG(format, ...) printf("[LOG] " format "\n", __VA_ARGS__)

LOG("Student: %s", "Ama"); // [LOG] Student: Ama
```

This needs `<stdio.h>`.

## Stringification and token pasting

`#` turns an argument into a string. `##` joins two tokens.

```c
#define STRINGIFY(value) #value
#define EXPAND_STRINGIFY(value) STRINGIFY(value)
#define MAKE_NAME(suffix) value_##suffix
#define LIMIT 100

STRINGIFY(LIMIT)        // "LIMIT"
EXPAND_STRINGIFY(LIMIT) // "100"
int MAKE_NAME(first);   // int value_first;
```

The extra macro level expands `LIMIT` before turning it into a string.

## Conditional compilation

```c
#ifndef DEBUG_LEVEL
#define DEBUG_LEVEL 0
#endif

#if DEBUG_LEVEL > 0
    puts("Debug mode");
#endif
```

Only the selected section is compiled. You can set the value without editing the file:

```bash
clang -std=c17 -DDEBUG_LEVEL=1 main.c -o program
```

## Platform checks

```c
#if defined(_WIN32)
    puts("Windows");
#elif defined(__APPLE__)
    puts("Apple");
#elif defined(__linux__)
    puts("Linux");
#else
    puts("Other");
#endif
```

These three macros come from compilers, not ISO C. Each branch still needs testing on its platform.

## Predefined macros

| Macro | Value |
| ----- | ----- |
| `__FILE__` | Current file name |
| `__LINE__` | Current line number |
| `__DATE__`, `__TIME__` | When the file was preprocessed |
| `__STDC_VERSION__` | C version; `201710L` for C17 |

```c
#include <stdio.h>

int main(void)
{
    printf("File: %s\n", __FILE__);
    printf("Line: %d\n", __LINE__);
    return 0;
}
```

Output when compiled as `info.c`:

```text
File: info.c
Line: 6
```

To require C17 or later:

```c
#if !defined(__STDC_VERSION__) || __STDC_VERSION__ < 201710L
#error C17 or later is required
#endif
```

## Header guards

A guard processes a header's contents once per translation unit. Give each header a distinct name. See [header and source files](../module-01/14-header-source-files.md).

## Exercises

1. Write an area macro for a rectangle, then replace it with a function.
2. Remove the parentheses from `SQUARE` and compare the preprocessed output.
3. Add debug messages controlled by `-DDEBUG_LEVEL=1`.
4. Print `__FILE__`, `__LINE__` and `__STDC_VERSION__`.

## Knowledge check

1. Why parenthesize macro parameters?
2. Why can a macro evaluate an argument twice?
3. What does `do { ... } while (0)` achieve?
4. How do `#` and `##` differ?
5. Are `_WIN32` and `__linux__` part of ISO C?

## Further reading

- [Preprocessor](https://en.cppreference.com/w/c/preprocessor)
- [Macro replacement](https://en.cppreference.com/w/c/preprocessor/replace)
- [Coding style](../best-practices/coding-style.md)
- [Secure coding](../best-practices/secure-coding.md)

## Next lesson

In the next lesson, you will explore **[Modular design](06-modular-design.md)**. You will learn to separate responsibilities, define module interfaces and organize multi-file programs.
