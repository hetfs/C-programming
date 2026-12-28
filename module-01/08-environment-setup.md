# Lesson 08: Setting Up the C Development Environment

Install and verify the course tools. Follow only the section for your operating system.

## Learning objectives

By the end of this lesson, you should be able to:

- Install Clang, CMake, and Ninja.
- Confirm that the tools work.
- Resolve basic setup problems.

## What you need

- Clang with C development headers and libraries
- CMake 3.21 or later (includes CTest)
- Ninja

## Linux

**Ubuntu and Debian:**

```bash
sudo apt update
sudo apt install clang libc6-dev cmake ninja-build
```

**Arch Linux:**

```bash
sudo pacman -Syu clang compiler-rt glibc cmake ninja
```

**Fedora:**

```bash
sudo dnf install clang glibc-devel cmake ninja-build
```

## macOS

Install Apple Clang (full Xcode is not needed):

```bash
xcode-select --install
```

Install [Homebrew](https://brew.sh/), then:

```bash
brew install cmake ninja
```

## Windows

Visual Studio is not needed.

1. Install the tools in a terminal:

   ```powershell
   winget install Microsoft.PowerShell
   winget install Kitware.CMake
   winget install Ninja-build.Ninja
   ```

2. From [llvm-mingw releases](https://github.com/mstorsjo/llvm-mingw/releases), download the `ucrt` ZIP for your PC: `x86_64` for most, `aarch64` for Arm.
3. Extract it so the compiler is in `C:\Tools\llvm-mingw\bin`.
4. Add that folder to your user `Path`.
5. Open a new PowerShell 7 terminal.

## Verify the tools

```bash
clang --version
cmake --version
ninja --version
ctest --version
```

On Windows, the Clang target should end in `w64-windows-gnu`.

## Compile a test program

In an empty folder outside the course repository, create `check.c`:

```c
#include <stdio.h>

int main(void)
{
    puts("C development environment is ready!");
    return 0;
}
```

**Linux and macOS:**

```bash
clang -std=c17 -Wall -Wextra -Wpedantic check.c -o check
./check
```

**Windows:**

```powershell
clang -std=c17 -Wall -Wextra -Wpedantic check.c -o check.exe
.\check.exe
```

Expected output:

```text
C development environment is ready!
```

## Check the course build

Follow the [build and test instructions](../../../README.md#build-and-test) from the repository root. This also checks CMake, Ninja, and CTest.

## Troubleshooting

| Problem | Action |
|---|---|
| Command not found | Check the installation and `Path`, then reopen the terminal |
| Wrong Clang on Windows | Run `Get-Command clang -All` and fix the `Path` order |
| `stdio.h` not found | Reinstall the development headers or toolchain |
| CMake keeps old compiler | Delete the `build` folder and configure again |

## Knowledge Check

1. What does a compiler do?
2. Why does the course use both CMake and Ninja?
3. Which toolchain is used on Windows?

## Further Reading

- [Clang](https://clang.llvm.org/docs/)
- [llvm-mingw](https://github.com/mstorsjo/llvm-mingw)
- [CMake](https://cmake.org/documentation/)
- [Ninja](https://ninja-build.org/manual.html)
- [Apple Command Line Tools](https://developer.apple.com/documentation/xcode/installing-the-command-line-tools)

## Next Lesson

Write, compile, and run your first C program.
