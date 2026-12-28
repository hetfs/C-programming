# Your First C Program

Write, compile, and run your first C program.

## Learning objectives

By the end of this lesson, you should be able to:

- Create a C source file.
- Compile it with Clang and run the executable.
- Modify the program and compile it again.

## Prerequisites

Complete [environment setup](08-environment-setup.md).

## Write the program

Create a folder named `c-learning` outside the course repository. Inside it, create `hello.c`:

```c
#include <stdio.h>

int main(void)
{
    printf("Hello, World!\n");
    return 0;
}
```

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
| `-o` | Name the output executable |

A successful compile normally prints nothing. Investigate any error or warning before continuing.

## Run

Compiling creates the executable but does not run it.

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

## Modify and rebuild

Change the line in `hello.c` to:

```c
printf("Welcome to C programming!\n");
```

Save, compile, and run again. You should see:

```text
Welcome to C programming!
```

Changing the source does not update the executable until you recompile. The cycle is: **write, save, compile, run, check, repeat**.

## Common problems

| Problem | What to check |
|---|---|
| `clang` is not recognized | Installation and `Path` |
| Source file not found | Terminal folder and filename |
| Compilation errors | Fix the first error, then compile again |
| Executable not found | Compilation succeeded and the name matches |
| Output does not change | You saved and recompiled |

## Exercises

1. Print two lines: your own introduction, then `I am learning C!`.
2. Remove the semicolon after a `printf` call, compile, and read the error. Restore it and compile again.

## Knowledge check

1. How does a source file differ from an executable?
2. What does the `-o` option do?
3. Why must you recompile after changing the source?
4. How do you run an executable in PowerShell 7?

## Further reading

- [Clang command-line reference](https://clang.llvm.org/docs/ClangCommandLineReference.html)
- [C reference](https://en.cppreference.com/w/c)

## Next lesson

[Understanding a C program](10-program-structure.md).
