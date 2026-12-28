# Your First C Program

A compiler and linker turn C source code into a program your operating system can run. In this lesson you write, compile, and run one.

## Learning objectives

By the end of this lesson, you should be able to:

- Create and compile a C source file with Clang.
- Run the result and rebuild it after a change.

## Prerequisites

Complete [environment setup](08-environment-setup.md).

## Write the program

Create a folder named `c-learning` outside the course repository. In it, create `hello.c`:

```c
#include <stdio.h>

int main(void)
{
    printf("Hello, World!\n");
    return 0;
}
```

Save the file.

## Compile

Open a terminal in the `c-learning` folder.

**Linux and macOS:**

```bash
clang -std=c17 -Wall -Wextra -Wpedantic hello.c -o hello
```

**Windows (PowerShell 7):**

```powershell
clang -std=c17 -Wall -Wextra -Wpedantic hello.c -o hello.exe
```

| Option | Purpose |
|---|---|
| `-std=c17` | Use the C17 standard |
| `-Wall` | Enable common warnings |
| `-Wextra` | Enable additional warnings |
| `-Wpedantic` | Warn about non-standard extensions |
| `-o` | Name the output file |

No output from the compiler means no errors or warnings.

## Run

**Linux and macOS:**

```bash
./hello
```

**Windows:**

```powershell
.\hello.exe
```

Expected output:

```text
Hello, World!
```

## Change and rebuild

Change the message to `Welcome to C programming!\n`, save, then compile and run again.

Editing the source does not update the executable. The cycle is: **edit, save, compile, run, check**.

## Common problems

| Problem | What to check |
|---|---|
| `clang` is not recognized | Installation and `Path` |
| Source file not found | The terminal is in the `c-learning` folder |
| Compilation errors | Fix the first error first, then compile again |
| Executable not found | Compilation succeeded and the run command matches |
| Output does not change | You saved and recompiled |

## Exercises

1. Print two lines, one of them introducing this course.
2. Remove a semicolon, compile, and explain the error. Then fix it.

## Knowledge Check

1. What does the `-o` option do?
2. Why must you recompile after changing the source?
3. How do you run a program in PowerShell 7?

## Further Reading

- [Clang command-line reference](https://clang.llvm.org/docs/ClangCommandLineReference.html)
- [C reference](https://en.cppreference.com/w/c)

## Next Lesson

The structure of a C program.
