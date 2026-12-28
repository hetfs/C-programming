# C Coding Style

Conventions for all lesson examples, exercises, and projects. These are course rules, not requirements of the C standard.

## Principles

Correctness comes first. Write clear, portable, standard C without unnecessary complexity.

## Naming

| Identifier | Convention | Example |
|---|---|---|
| Variables, functions | `snake_case` | `total_students` |
| Structure tags | `snake_case` | `student_record` |
| Macros, enumeration constants | `UPPER_SNAKE_CASE` | `MAX_BUFFER_SIZE` |
| Source and header files | `snake_case` | `unit_converter.c` |
| Test files | `test_` prefix | `test_temperature.c` |

Use descriptive names. `i` and `j` are fine for simple loop counters.

## Formatting

- Indent with four spaces, not tabs.
- Put spaces around binary operators and after commas.
- Separate logical sections with blank lines.
- Use K&R braces: a function's opening brace goes on its own line; control statements keep theirs on the same line.
- Brace every control statement, even with one statement.

```c
int absolute_value(int value)
{
    if (value < 0) {
        return -value;
    }
    return value;
}
```

The example assumes `value` is not `INT_MIN`.

## Variables and Constants

- Declare variables near first use and initialize them before reading.
- Use `const` for objects that must not be modified.
- Use macros when a preprocessor constant is needed; they are not the same as `const` objects.
- Avoid global variables.

## Functions

- Give each function one clear responsibility.
- Pass input as parameters and return results.
- Split programs into source files as they grow.
- Avoid deep nesting, clever expressions, and unnecessary macros.
- Optimize only after the code is correct and measured.

## Comments

Explain intent and non-obvious decisions, not what the code already says. Use `//` for short comments and `/* ... */` for longer ones.

## Error Handling

Check every result that can report failure: input, files, and memory allocation. Release acquired resources.

```c
int age;

if (scanf("%d", &age) != 1) {
    fprintf(stderr, "Invalid input.\n");
    return 1;
}
```

`scanf` does not safely handle out-of-range numbers. Where range matters, read text and convert it with `strtol`.

## Automatic Formatting

Use [ClangFormat](https://clang.llvm.org/docs/ClangFormat.html) with the repository's `.clang-format` file (planned).

```bash
clang-format -i path/to/file.c
```

Formatting does not replace review.

## References

- [ClangFormat style options](https://clang.llvm.org/docs/ClangFormatStyleOptions.html)
- [SEI CERT C Coding Standard](https://wiki.sei.cmu.edu/confluence/display/c)
- [ISO/IEC 9899:2018 (C17)](https://www.iso.org/standard/74528.html)
- *The C Programming Language*, Kernighan and Ritchie
