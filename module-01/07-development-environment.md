# Understanding the C Development Environment

Before writing your first C program, you need an environment for creating source files, compiling, running, and testing programs. A development environment is a set of tools that work together, each with a specific responsibility.

## Learning Objectives

By the end of this lesson, you should be able to:

- Identify the main tools used in C development.
- Distinguish an editor, terminal emulator, shell, compiler, and linker.
- Explain the purpose of build systems, debuggers, and testing tools.
- Describe how the tools work together.

## 1. Code Editor

A code editor creates and modifies source files. Use any suitable plain-text editor, such as Neovim (configurable, terminal-based) or Visual Studio Code (graphical, with C extensions).

Neovim provides syntax highlighting, code navigation, search, and plugin extensibility. HETFS maintains an optional [Neovim configuration](https://github.com/hetfs/nvim-config).

## 2. Terminal Emulator and Shell

A **terminal emulator** provides a text-based interface to your operating system. A **shell** interprets commands and runs other programs. The terminal displays the session; the shell processes what you type.

| Operating system | Terminal emulators |
|---|---|
| Linux | GNOME Terminal, Konsole, WezTerm |
| macOS | Terminal, WezTerm |
| Windows | Windows Terminal, WezTerm |

Common shells: Bash, Zsh, Fish, PowerShell, Nushell.

This course uses **PowerShell 7** for Windows examples and standard Unix-like shell commands for Linux and macOS. HETFS maintains optional configurations for [WezTerm](https://github.com/hetfs/wezterm-config) and [shells](https://github.com/hetfs/shell-config). You may use your preferred terminal, shell, font, and theme.

## 3. Compiler and Linker

A **compiler** translates source code into a lower-level representation. A **linker** combines object files and required libraries into a final executable.

This course uses the **Clang** compiler family:

| Operating system | Compiler |
|---|---|
| Linux | Clang from the distribution |
| macOS | Apple Clang via Xcode Command Line Tools |
| Windows | Clang from llvm-mingw |

## 4. Build Systems

As projects grow, manually entering every compiler command becomes inconvenient. A build system automates:

- Identifying source files and dependencies
- Managing compiler and linker options
- Determining which files need rebuilding
- Organizing build targets

Examples include CMake, Ninja, and Make. A build system does not replace the compiler; it organizes the commands needed to build a project.

## 5. Debuggers

A debugger helps investigate how a program behaves during execution. It can:

- Pause program execution
- Examine variable values
- Follow function execution
- Identify where unexpected behavior occurs

Debuggers are especially useful when a program compiles but produces incorrect results.

## 6. Testing Tools

Testing checks whether a program behaves as expected. A testing tool automates test execution and compares actual results with expected results.

A Unit Converter should be tested with normal values, boundary values, invalid input, and missing arguments. Testing tools help organize these checks but do not guarantee correctness; the quality of the tests still matters.

## 7. How the Tools Work Together

             Development Environment

       +----------------------------+
       |         Code Editor        |
       |    Create and modify files |
       +-------------+--------------+
                     |
                     v
                Source Files
                     |
                     v
       +----------------------------+
       |       Terminal + Shell     |
       +-------------+--------------+
                     |
                     v
             Compiler and Linker
                     |
                     v
                 Executable
                     |
                     v
              Run and Test
                     |
                     v
               Debug and Improve

For larger projects, build systems automate compiler and linker commands, and testing tools automate test execution.

## Key Takeaways

- A development environment contains tools for creating, building, running, testing, and debugging software.
- An editor writes source files; a compiler translates them; a linker builds the executable.
- A terminal emulator provides the interface; a shell interprets commands.
- Build systems automate project compilation.
- Debuggers investigate execution; testing tools verify behavior.
- HETFS configuration repositories are optional.

## Knowledge Check

1. How does a terminal emulator differ from a shell?
2. What responsibilities do a compiler and linker have?
3. Why should a program be tested even when it compiles successfully?
4. Are HETFS configuration repositories required for this course?

## Practical Exercises

**Exercise 1: Identify your tools**  
Identify your operating system, code editor, terminal emulator, and shell.

**Exercise 2: Explain tool responsibilities**  
In your own words, describe the purpose of an editor, shell, compiler, linker, build system, debugger, and testing tool.

## Further Reading

- [Neovim Documentation](https://neovim.io/doc/)
- [WezTerm Documentation](https://wezterm.org/)
- [Clang Documentation](https://clang.llvm.org/docs/)
- [CMake Documentation](https://cmake.org/documentation/)
- [GNU Make Manual](https://www.gnu.org/software/make/manual/)

## Next Lesson

In the next lesson, you will **set up the C development environment** on Linux, macOS, or Windows. You will install the required compiler tools and verify that your environment can compile and run a C17 program.
