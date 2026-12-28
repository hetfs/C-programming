
# Your First C Program

Write, compile, and run your first C program. You will also modify the source code and rebuild the program to understand how changes affect its output.

## Learning objectives

By the end of this lesson, you should be able to:

- Create a C source file.
- Compile it with Clang and run the executable.
- Understand the basic compiler options used in this course.
- Modify a program and compile it again.

## Prerequisites

Complete [Setting Up the C Development Environment](08-environment-setup.md).

## Write the program

Create a folder named `c-learning` outside the course repository. Inside it, create a file named `hello.c` with the following content:

```c
#include <stdio.h>

int main(void)
{
    printf("Hello, World!\n");
    return 0;
}
```

Save the file. It contains the C source code that the compiler will process.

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

### Understanding the compiler options

| Option | Purpose |
|---|---|
| `-std=c17` | Use the C17 language standard |
| `-Wall` | Enable a broad set of common warnings |
| `-Wextra` | Enable additional warnings |
| `-Wpedantic` | Warn about extensions that do not conform to the selected C standard |
| `-o` | Specify the output executable's name |

The compiler processes `hello.c` and produces an executable named `hello` on Linux and macOS or `hello.exe` on Windows.

A successful compilation normally produces no output in the terminal. If the compiler reports an error, correct the problem before continuing. If it reports a warning, read and understand it rather than ignoring it.

## Run

Compiling creates the executable but does not run it. You must execute the generated program separately.

**Linux and macOS:**

```bash
./hello
```

**Windows (PowerShell 7):**

```powershell
.\hello.exe
```

Expected output:

```text
Hello, World!
```

The program displays the message and terminates successfully.

## Modify and rebuild

Now modify the message in `hello.c`.

Replace:

```c
printf("Hello, World!\n");
```

With:

```c
printf("Welcome to C programming!\n");
```

Save the file.

Compile the program again using the same command you used earlier.

Run the executable again.

Expected output:

```text
Welcome to C programming!
```

Changing the source file does not automatically update the executable. You must compile the modified source code again before running the updated program.

This gives you a fundamental development cycle:

**Write → Save → Compile → Run → Check → Repeat**

You will use this cycle throughout the course.

## Common problems

| Problem | What to check |
|---|---|
| `clang` is not recognized | Check the compiler installation and `Path`, then reopen the terminal |
| Source file not found | Check the current terminal directory and filename |
| Compilation errors | Read the diagnostic, fix the first reported problem, and compile again |
| Compiler warnings | Understand the warning and correct the underlying issue where appropriate |
| Executable not found | Confirm compilation succeeded and the executable name matches |
| Output does not change | Save the source file and compile it again before running |

## Exercises

1. Modify the program to print two lines: an introduction of yourself, followed by `I am learning C!`.
2. Remove the semicolon after a `printf` call, compile the program, and read the compiler diagnostic. Restore the semicolon and compile again.
3. Change the output message several times. Compile and run the program after each change.

## Knowledge check

1. How does a source file differ from an executable?
2. What does the `-o` compiler option do?
3. Why must you recompile after changing the source code?
4. Why does a successful compilation not automatically run the program?
5. How do you run an executable in PowerShell 7?

## Further reading

- [Clang command-line reference](https://clang.llvm.org/docs/ClangCommandLineReference.html)
- [C reference](https://en.cppreference.com/w/c)

## Next Lesson

In the next lesson, you will explore **[Understanding a C Program](10-program-structure.md)**. You will learn what the different parts of a C program do, including preprocessor directives, the `main` function, statements, blocks, comments, and exit status.
