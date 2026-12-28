# Setting Up the C Development Environment

Install Clang and confirm it can build and run a C program. Follow only the section for your operating system.

## Learning Objectives

By the end of this lesson, you should be able to:

- Install the Clang toolchain.
- Compile and run a C program.
- Verify your compiler installation.
- Resolve basic setup problems.

## What You Need

- Clang
- C development headers and libraries
- A terminal

CMake and Ninja are introduced later, when automated builds and testing begin.

## Linux

Install Clang and the required C development components using your distribution's package manager.

**Ubuntu and Debian:**

```bash
sudo apt update
sudo apt install clang libc6-dev
```

**Arch Linux:**

```bash
sudo pacman -Syu clang compiler-rt glibc
```

**Fedora:**

```bash
sudo dnf install clang glibc-devel
```

On Arch Linux, `compiler-rt` provides runtime components needed for sanitizer exercises later. Other distributions may use different package names.

## macOS

Apple Clang comes with the Xcode Command Line Tools. The full Xcode application is not required.

```bash
xcode-select --install
```

Follow the prompts. If the tools are already installed, continue to verification.

## Windows

The course uses **llvm-mingw**, which provides Clang and the required Windows development components. Visual Studio is not needed.

1. Install PowerShell 7 if needed:

   ```powershell
   winget install Microsoft.PowerShell
   ```

2. From [llvm-mingw releases](https://github.com/mstorsjo/llvm-mingw/releases), download the `ucrt` ZIP for your architecture (`x86_64` for Intel/AMD, `aarch64` for Windows on ARM).
3. Extract it so the compiler is at `C:\Tools\llvm-mingw\bin\clang.exe`.
4. Add `C:\Tools\llvm-mingw\bin` to your user `Path`.
5. Open a new PowerShell 7 terminal.

## Verify the Installation

```bash
clang --version
```

The command should show the Clang version and target information. On Windows, the target should end in `w64-windows-gnu`.

Then check which compiler PowerShell resolves:

```powershell
(Get-Command clang).Source
```

The path should point to `C:\Tools\llvm-mingw\bin\clang.exe`. If not, check your user `Path`.

## Compile and Run a Test Program

Create an empty practice folder outside the course repository, and inside it create `check.c`:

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

```bash
clang -std=c17 -Wall -Wextra -Wpedantic check.c -o check
./check
```

**Windows (PowerShell 7):**

```powershell
clang -std=c17 -Wall -Wextra -Wpedantic check.c -o check.exe
.\check.exe
```

Expected output:

```text
C development environment is ready!
```

If the message appears, your compiler has successfully compiled, linked, and run the program.

| Option | Purpose |
|---|---|
| `-std=c17` | Use the C17 language standard |
| `-Wall` | Enable common warnings |
| `-Wextra` | Enable additional warnings |
| `-Wpedantic` | Report non-conforming code |
| `-o` | Name the output executable |

## Troubleshooting

| Problem | Action |
|---|---|
| `clang` not found | Check the installation and `Path`, then reopen the terminal |
| `stdio.h` not found | Check that C development headers are installed |
| Linker errors | Verify development libraries and toolchain components are installed |
| Wrong Clang on Windows | Run `Get-Command clang -All` and check `Path` order |
| Program does not run | Confirm compilation succeeded and you are running the correct executable |

## Knowledge Check

1. Why does a C development environment need headers and libraries?
2. How can you check which Clang installation your terminal is using?
3. What does successfully compiling and running `check.c` confirm?

## Further Reading

- [Clang Documentation](https://clang.llvm.org/docs/)
- [llvm-mingw](https://github.com/mstorsjo/llvm-mingw)
- [Apple Command Line Tools](https://developer.apple.com/documentation/xcode/installing-the-command-line-tools)

## Next Lesson

[Write Your First C Program](./09-first-program.md).
