# Debugging with LLDB

Find a defect by watching the program run, not by guessing.

**Status:** LLDB commands not yet verified.

## Learning objectives

By the end of this lesson, you should be able to:

- Build a program with debugging information.
- Set breakpoints and step through code.
- Inspect variables and the call stack.
- Locate the cause of a wrong result and a crash.

## Prerequisites

- [Environment setup](../module-01/08-environment-setup.md)
- [Memory management and ownership](07-memory-management.md)

## Install LLDB

| Platform | Installation |
| -------- | ------------ |
| Ubuntu, Debian | `sudo apt install lldb` |
| Arch Linux | `sudo pacman -Syu lldb` |
| Fedora | `sudo dnf install lldb` |
| macOS | `xcode-select --install` (Command Line Tools) |
| Windows | Comes with the course's llvm-mingw toolchain |

Verify it:

```bash
lldb --version
```

## Method

1. Reproduce the problem with a small input.
2. State what you expect.
3. Find the first point where the program differs.
4. Fix the cause, then run the same input and your tests again.

## Build for debugging

`-g` adds debugging information. `-O0` turns off optimization, so execution follows the source closely.

Linux and macOS:

```bash
clang -std=c17 -Wall -Wextra -Wpedantic -g -O0 main.c -o program
lldb ./program
```

Windows (PowerShell 7):

```powershell
clang -std=c17 -Wall -Wextra -Wpedantic -g -O0 main.c -o program.exe
lldb .\program.exe
```

To pass arguments:

```bash
lldb -- ./program first second
```

```powershell
lldb -- .\program.exe first second
```

## Commands

| Command | Action |
| ------- | ------ |
| `breakpoint set --name sum` | Pause on entering `sum` |
| `breakpoint set --file main.c --line 9` | Pause at a line |
| `run` | Start the program |
| `next` | Run a line, stepping over calls |
| `step` | Run a line, stepping into calls |
| `finish` | Run until the current function returns |
| `continue` | Run to the next breakpoint |
| `frame variable` | Show local variables |
| `print values[0]` | Evaluate an expression |
| `bt` | Show the call stack |
| `frame select 1` | Move to the caller's frame |
| `quit` | Exit LLDB |

## Find a wrong result

This program should print `60`, but prints `50`. Save it as `main.c`:

```c
#include <stddef.h>
#include <stdio.h>

static int sum(const int values[], size_t count)
{
    int total = 0;

    for (size_t i = 1; i < count; i++) {
        total += values[i];
    }
    return total;
}

int main(void)
{
    int values[] = {10, 20, 30};

    printf("Total: %d\n", sum(values, 3));
    return 0;
}
```

Build it, start LLDB and enter:

```text
breakpoint set --name sum
run
next
```

Repeat `next` until you reach the line that adds to `total`, then enter:

```text
frame variable i total
print values[i]
```

Which element is never added? Fix the loop, rebuild and check that the output is `60`.

## Find a crash

This program is deliberately wrong. Save it as `crash.c`:

```c
#include <stddef.h>
#include <stdio.h>

static void print_value(const int *value)
{
    printf("%d\n", *value);
}

int main(void)
{
    print_value(NULL);
    return 0;
}
```

Linux and macOS:

```bash
clang -std=c17 -Wall -Wextra -Wpedantic -g -O0 crash.c -o crash
lldb ./crash
```

Windows (PowerShell 7):

```powershell
clang -std=c17 -Wall -Wextra -Wpedantic -g -O0 crash.c -o crash.exe
lldb .\crash.exe
```

Enter `run`. LLDB should stop at the invalid access. Then:

1. Enter `bt` to see the chain of calls.
2. Enter `frame variable` and check `value`.
3. Enter `frame select 1` to view the caller that passed `NULL`.

Dereferencing a null pointer is undefined behavior. A crash is common but not guaranteed, and the line where a program stops is not always where the mistake is.

## Conditional breakpoints

A condition pauses the program only when it is true, which helps with long loops. In the original `main.c`, line 9 is the addition:

```text
breakpoint set --file main.c --line 9 --condition 'i == 2'
```

## Exercises

1. Fix both programs.
2. Break inside the loop and use `continue` to watch `total` change.
3. Use `step` and `finish` to enter and leave `sum`.
4. Stop the loop when `i == 2` and inspect `total`.

## Knowledge check

1. Why build with `-g` and `-O0`?
2. How do `next` and `step` differ?
3. What does `bt` show?
4. What is a conditional breakpoint?
5. Why might the cause of a crash be elsewhere?

## Further reading

- [LLDB tutorial](https://lldb.llvm.org/use/tutorial.html)
- [GDB to LLDB command map](https://lldb.llvm.org/use/map.html)

## Next lesson

In the next lesson, you will explore **[Memory debugging and sanitizers](09-memory-debugging.md)**. You will learn how to detect memory errors with AddressSanitizer and UndefinedBehaviorSanitizer, and investigate defects that ordinary execution may not reveal.
