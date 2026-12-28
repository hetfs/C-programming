# Lesson 1: Understanding the C Development Environment

Before writing your first C program, you need an environment for creating source files, compiling, running, and testing them. This course uses a consistent toolchain across Linux, macOS, and Windows.

## Learning objectives

By the end of this lesson, you should be able to:

- Explain what a development environment is.
- Identify the main tools used in C development.
- Distinguish between an editor, terminal emulator, shell, and compiler.
- Explain the roles of CMake, Ninja, and CTest.
- Understand how the tools work together.

## What is a development environment?

A development environment is the set of tools and configuration used to write, build, run, test, and debug software. Each tool has its own responsibility.

## Code editor

A code editor writes and modifies source files. Use any plain-text programming editor, such as Neovim or Visual Studio Code.

Neovim supports syntax highlighting, code navigation, search and replace, plugins, custom key mappings, and language servers.

[HETFS nvim-config](https://github.com/hetfs/nvim-config) is an optional Neovim configuration.

## Terminal emulator and shell

A **terminal emulator** is the application that displays a text session and accepts input. A **shell** is the program that interprets and runs your commands.

| Operating system | Terminal emulators |
|---|---|
| Linux | GNOME Terminal, Konsole, WezTerm |
| macOS | Terminal, WezTerm |
| Windows | Windows Terminal, WezTerm |

Common shells include Bash, Zsh, Fish, PowerShell, and Nushell. This course uses PowerShell 7 for Windows examples.

HETFS also maintains [wezterm-config](https://github.com/hetfs/wezterm-config) for WezTerm and [shell-config](https://github.com/hetfs/shell-config) for shells.

All HETFS configurations are optional. You can keep your own editor, terminal, shell, font, and theme.

## Compiler and linker

A **compiler** translates C source code into lower-level code, ultimately object files. A **linker** combines object files and libraries into a program.

This course uses the Clang compiler family.

| Operating system | Clang distribution |
|---|---|
| Linux | Distribution's Clang |
| macOS | Apple Clang |
| Windows | Clang from llvm-mingw |

## CMake and Ninja

Compiling files by hand becomes inconvenient as projects grow.

**CMake** reads project files and generates build instructions. It manages source files and targets, compiler options, dependencies, and test registration.

**Ninja** runs those instructions, calling the compiler and linker.

## Testing with CTest

A program that compiles is not necessarily correct. For example, test a unit converter with normal values, boundary values, and invalid input.

**CTest** runs the tests a project registers. It does not write tests or guarantee correctness.

## How the tools work together

```text
Editor  ->  C source files
                 |
               CMake    generates build files
                 |
               Ninja    calls Clang and the linker
                 |
              Programs
                 |
               CTest    runs registered tests
```

You run these tools by typing commands in a shell, inside a terminal emulator.

## Knowledge Check

1. What is a development environment?
2. How does an editor differ from a compiler?
3. How does a terminal emulator differ from a shell?
4. What is the relationship between CMake and Ninja?
5. Why can a program compile successfully and still be wrong?
6. Are HETFS configurations required for this course?

## Exercises

1. Identify your operating system, editor, terminal emulator, and shell.
2. Explain the roles of Clang, CMake, Ninja, and CTest in your own words.
3. Optional: read the HETFS configuration READMEs and state what each project configures.

## Further Reading

- [Neovim](https://neovim.io/doc/)
- [WezTerm](https://wezterm.org/)
- [Clang](https://clang.llvm.org/docs/)
- [CMake](https://cmake.org/documentation/)
- [Ninja](https://ninja-build.org/)
- [CTest](https://cmake.org/cmake/help/latest/manual/ctest.1.html)

## Next Lesson

Set up the C development environment on Linux, macOS, or Windows and verify it before writing your first program.
