
# Understanding the C Development Environment

Before writing your first C program, you need an environment for creating source files, compiling, running, and testing programs. A development environment is a collection of tools that work together, each with a specific responsibility.

You do not need every available development tool to write C programs. You can begin with a code editor, a terminal, and a compiler, then introduce additional tools as your projects become more complex.

## Learning Objectives

By the end of this lesson, you should be able to:

- Identify the main tools used in C development.
- Distinguish a code editor, terminal emulator, shell, compiler, and linker.
- Explain the purpose of build systems, debuggers, and testing tools.
- Describe how the tools work together.

## 1. Code Editor

A code editor creates and modifies source files. You can use any suitable plain-text editor, such as Neovim (configurable and terminal-based) or Visual Studio Code (graphical, with C extensions).

A code editor helps you work with source code through features such as:

- Syntax highlighting
- Code navigation
- Search and replace
- Automatic indentation
- Plugin or extension support

Neovim provides these capabilities through its built-in features and optional plugins. HETFS maintains an optional [Neovim configuration](https://github.com/hetfs/nvim-config).

You do not need a specific editor to follow this course. Choose one that supports editing plain-text files comfortably.

## 2. Terminal Emulator and Shell

A **terminal emulator** provides a text-based interface to your operating system. A **shell** interprets commands and runs programs.

The terminal provides the interface where you interact with the shell. The shell processes commands such as compiling a C source file, running an executable, and inspecting files.

Examples of terminal emulators include:

| Operating system | Terminal emulators |
|---|---|
| Linux | GNOME Terminal, Konsole, WezTerm |
| macOS | Terminal, WezTerm |
| Windows | Windows Terminal, WezTerm |

Common shells include Bash, Zsh, Fish, PowerShell, and Nushell.

This course uses **PowerShell 7** for Windows examples and standard Unix-like shell commands for Linux and macOS.

HETFS maintains optional configurations for [WezTerm](https://github.com/hetfs/wezterm-config) and [shells](https://github.com/hetfs/shell-config). You may use your preferred terminal, shell, font, and theme.

## 3. Compiler and Linker

A **compiler** translates source code into a lower-level representation, such as assembly language or an intermediate representation. An **assembler** converts assembly instructions into machine code, typically producing object files. A **linker** combines object files and required libraries to produce an executable or another linked output.

These tools work together as part of a compiler toolchain. When you run a compiler command, the compiler driver can coordinate several stages of the build process.

This course uses the **Clang** compiler family:

| Operating system | Compiler |
|---|---|
| Linux | Clang from the distribution |
| macOS | Apple Clang via Xcode Command Line Tools |
| Windows | Clang from llvm-mingw |

You will install and verify the appropriate compiler toolchain in the next lesson.

## 4. Build Systems

As projects grow, manually entering every compiler command becomes inconvenient. A **build system** automates the process of building a project.

A build system can help with:

- Identifying source files and dependencies
- Managing compiler and linker options
- Determining which files need rebuilding
- Organising build targets
- Running configured build steps

Examples of build tools include CMake, Ninja, and Make.

A build system does not replace the compiler or linker. Instead, it organises and automates the commands needed to build a project.

You will encounter build systems later in this course when projects become more complex.

## 5. Debuggers

A **debugger** helps investigate how a program behaves during execution. It allows programmers to examine program state and follow execution to understand unexpected behaviour.

A debugger can help you:

- Pause program execution using breakpoints.
- Examine variable values.
- Follow function calls and the call stack.
- Execute a program one instruction or source line at a time.
- Investigate where unexpected behaviour occurs.

Debuggers are especially useful when a program compiles successfully but produces incorrect results or behaves unexpectedly.

## 6. Testing Tools

Testing checks whether a program behaves as expected. Testing tools help organise and automate the execution of tests.

A test can provide input to a program, observe its behaviour, and compare actual results with expected results. A test runner can execute multiple tests and report their outcomes.

For example, a Unit Converter should be tested with:

- Normal values
- Boundary values
- Invalid input
- Missing arguments

Testing tools make these checks easier to repeat, but they do not guarantee correctness. The quality and coverage of the tests still matter.

You will explore automated testing and its associated tools later in this course.

## 7. How the Tools Work Together

The following diagram illustrates a simplified C development workflow:

```text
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
       |     Run development tools  |
       +-------------+--------------+
                     |
                     v
       +----------------------------+
       |      Compiler Toolchain    |
       | Compiler, Assembler, Linker|
       +-------------+--------------+
                     |
                     v
                 Executable
                     |
                     v
              Run and Test
                     |
                     v
              Debug and Improve
```

Each tool has a different responsibility:

1. The **code editor** creates and modifies C source files.
2. The **terminal and shell** provide a way to run commands and development tools.
3. The **compiler toolchain** translates source code and produces an executable.
4. The **build system** automates build commands when a project requires it.
5. The **testing tools** help check whether the program behaves as expected.
6. The **debugger** helps investigate problems during execution.

These activities form an iterative workflow. You write code, build the program, run it, test its behaviour, investigate problems, and make improvements.

## Key Takeaways

- A development environment contains tools for creating, building, running, testing, and debugging software.
- A code editor creates and modifies source files.
- A terminal emulator provides the interface, while a shell interprets commands.
- A compiler translates source code, an assembler produces object code, and a linker combines program components.
- Build systems automate project compilation and other build steps.
- Debuggers investigate program execution, while testing tools help verify program behaviour.
- HETFS configuration repositories are optional. You can use your preferred development tools.

## Knowledge Check

1. What is the difference between a code editor and an integrated development environment (IDE)?
2. How does a terminal emulator differ from a shell?
3. What responsibilities do a compiler, assembler, and linker have?
4. Why do larger projects benefit from build systems?
5. How does a debugger help investigate program behaviour?
6. Why should a program be tested even when it compiles successfully?
7. Are HETFS configuration repositories required for this course?

## Practical Exercises

**Exercise 1: Identify your tools**

Identify the following tools on your computer:

- Operating system
- Code editor
- Terminal emulator
- Shell

**Exercise 2: Explain tool responsibilities**

In your own words, describe the purpose of each tool:

- Code editor
- Terminal emulator
- Shell
- Compiler
- Assembler
- Linker
- Build system
- Debugger
- Testing tool

**Exercise 3: Describe a development workflow**

Imagine you are creating a small C program. Describe how you would use a code editor, terminal, compiler, and executable to create and run it.

## Further Reading

- [Neovim Documentation](https://neovim.io/doc/)
- [WezTerm Documentation](https://wezterm.org/)
- [Clang Documentation](https://clang.llvm.org/docs/)
- [CMake Documentation](https://cmake.org/documentation/)
- [GNU Make Manual](https://www.gnu.org/software/make/manual/)

## Next Lesson

In the next lesson, you will explore **[Setting Up the C Development Environment](08-environment-setup.md)**. You will install the required compiler tools on Linux, macOS, or Windows and verify that your environment can compile and run a C17 program.
