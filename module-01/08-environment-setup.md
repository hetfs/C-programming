
# Setting Up the C Development Environment

Install Clang and confirm that it can build and run a C program. Follow only the section for your operating system.

## Learning Objectives

By the end of this lesson, you should be able to:

- Install the Clang toolchain.
- Compile and run a C program.
- Verify your compiler installation.
- Resolve basic setup problems.

## What You Need

- Clang
- C development headers and libraries
- A linker and supporting build tools
- A terminal

CMake and Ninja are introduced later, when automated builds and testing begin.

## Linux

Install Clang and the required C development components using your distribution's package manager.

**Ubuntu and Debian:**

```bash
sudo apt update
sudo apt install clang binutils libc6-dev
```

**Arch Linux:**

```bash
sudo pacman -Syu clang compiler-rt binutils glibc
```

**Fedora:**

```bash
sudo dnf install clang binutils glibc-devel
```

These packages provide the compiler, linker tools, and C development components needed for the exercises.

On Arch Linux, `compiler-rt` provides compiler runtime components that will also be useful for later sanitizer exercises. Other distributions may use different package names.

## macOS

Apple Clang comes with the Xcode Command Line Tools. The full Xcode application is not required.

Open a terminal and run:

```bash
xcode-select --install
```

Follow the installation prompts. If the tools are already installed, continue to verification.

## Windows

The course uses **llvm-mingw**, which provides Clang and the required Windows development components. Visual Studio is not needed.

1. Install PowerShell 7 if needed:

   ```powershell
   winget install Microsoft.PowerShell
   ```

2. Open the [llvm-mingw releases](https://github.com/mstorsjo/llvm-mingw/releases) page.
3. Download the `ucrt` ZIP archive for your processor architecture:
   - `x86_64` for Intel and AMD 64-bit processors.
   - `aarch64` for Windows on ARM.
4. Extract the archive so the compiler is available at:

   ```text
   C:\Tools\llvm-mingw\bin\clang.exe
   ```

5. Add the following directory to your user `Path` environment variable:

   ```text
   C:\Tools\llvm-mingw\bin
   ```

6. Open a new PowerShell 7 terminal so it loads the updated environment variables.

The `Path` entry allows PowerShell to locate `clang.exe` without requiring you to type its full path.

## Verify the Installation

Open a terminal and run:

```bash
clang --version
```

The command should display the installed Clang version and target information.

On Windows, the target should identify the Windows GNU environment. Common target formats include:

- `x86_64-w64-windows-gnu`
- `aarch64-w64-windows-gnu`

In PowerShell 7, check which Clang executable is being used:

```powershell
Get-Command clang -All
```

To display the path of the selected executable:

```powershell
(Get-Command clang).Source
```

The path should point to:

```text
C:\Tools\llvm-mingw\bin\clang.exe
```

If it points to another installation, check the order of entries in your user `Path`.

## Compile and Run a Test Program

Create an empty practice folder outside the course repository. Inside it, create a file named `check.c` with the following content:

```c
#include <stdio.h>

int main(void)
{
    puts("C development environment is ready!");
    return 0;
}
```

Open a terminal in that folder.

**Linux and macOS:**

Compile the program:

```bash
clang -std=c17 -Wall -Wextra -Wpedantic check.c -o check
```

Run the executable:

```bash
./check
```

**Windows (PowerShell 7):**

Compile the program:

```powershell
clang -std=c17 -Wall -Wextra -Wpedantic check.c -o check.exe
```

Run the executable:

```powershell
.\check.exe
```

Expected output:

```text
C development environment is ready!
```

If the message appears, your toolchain has successfully compiled, linked, and run the program.

### Understanding the Compiler Options

| Option | Purpose |
|---|---|
| `-std=c17` | Use the C17 language standard |
| `-Wall` | Enable a broad set of common warnings |
| `-Wextra` | Enable additional warnings |
| `-Wpedantic` | Warn about extensions that do not conform to the selected C standard |
| `-o` | Specify the output executable's name |

These options help identify potential problems while you develop your programs. Warnings are not necessarily errors, but you should understand and address them before continuing.

## Troubleshooting

| Problem | Action |
|---|---|
| `clang` not found | Check the installation and `Path`, then reopen the terminal |
| `stdio.h` not found | Check that the C development headers are installed |
| Linker errors | Verify that the linker and required development libraries are installed |
| Wrong Clang on Windows | Run `Get-Command clang -All` and check `Path` order |
| Wrong Windows target | Check that you downloaded the correct llvm-mingw archive for your architecture |
| Program does not run | Confirm compilation succeeded and that you are running the correct executable |

## Knowledge Check

1. Why does a C development environment need headers and libraries?
2. What is the purpose of a linker in the C toolchain?
3. How can you check which Clang installation your terminal is using?
4. What does the `-std=c17` option do?
5. What does successfully compiling and running `check.c` confirm?

## Further Reading

- [Clang Documentation](https://clang.llvm.org/docs/)
- [llvm-mingw](https://github.com/mstorsjo/llvm-mingw)
- [Apple Command Line Tools](https://developer.apple.com/documentation/xcode/installing-the-command-line-tools)

## Next Lesson

In the next lesson, you will explore **[Your First C Program](09-first-program.md)**. You will create a C source file, compile it with Clang, run the executable, and modify the program to see how changes to source code affect its output.
