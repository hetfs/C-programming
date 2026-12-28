
# C Fundamentals

Programming begins with problem-solving. Before writing code, you need to understand how programs work, how solutions are planned, and how programming languages communicate instructions to computers.

This module introduces programming from first principles and gradually moves into writing, compiling, organizing, and testing C programs. You will develop a foundation in the C programming language while learning how to approach problems and build practical solutions.

No previous programming experience is required.

## Learning Objectives

By the end of this module, you should be able to:

- Apply computational thinking to break problems into manageable steps.
- Describe programming language levels and explain where C fits.
- Explain how compilers, assemblers, interpreters, and other language processors work.
- Describe C's characteristics, standards, and common applications.
- Set up and verify a C development environment.
- Write, compile, and run C17 programs.
- Use variables, data types, operators, conditionals, loops, and functions.
- Explain function declarations, definitions, scope, and recursion.
- Organize programs using header and source files.
- Handle command-line arguments, validate input, and report errors.
- Design and run tests using normal, boundary, invalid, and error-condition inputs.
- Automate builds and tests using CMake, Ninja, and CTest.

## Prerequisites

No previous programming experience is required.

You should be comfortable with:

- Using a computer and managing files and folders.
- Navigating directories.
- Opening and using a terminal.
- Running basic commands.

The lessons introduce programming concepts and development tools progressively.

## Learning Path

Complete the lessons in order. Each lesson builds on concepts introduced earlier and prepares you for the next stage.

| Lesson | Topic | What you will learn |
|---|---|---|
| 01 | [Introduction to Programming](./01-introduction.md) | Understand programming, programs, and the software development process. |
| 02 | [Problem-Solving and Computational Thinking](./02-problem-solving.md) | Break problems into manageable parts and identify inputs, processes, and constraints. |
| 03 | [Levels of Programming Languages](./03-language-levels.md) | Understand machine, assembly, and high-level languages, and where C fits. |
| 04 | [Algorithms, Pseudocode, and Flowcharts](./04-algorithms.md) | Plan solutions and represent algorithms using pseudocode and flowcharts. |
| 05 | [How Programming Languages Are Processed](./05-language-processing.md) | Understand assemblers, compilers, interpreters, and the C build process. |
| 06 | [Understanding C](./06-understanding-c.md) | Explore C's characteristics, standards, and standard library. |
| 07 | [Understanding the C Development Environment](./07-development-environment.md) | Identify editors, terminals, shells, compilers, build systems, debuggers, and testing tools. |
| 08 | [Setting Up the C Development Environment](./08-environment-setup.md) | Install and verify the required C development tools. |
| 09 | [Your First C Program](./09-first-program.md) | Write, compile, run, and modify a C program. |
| 10 | [Understanding a C Program](./10-program-structure.md) | Understand headers, `main`, statements, blocks, comments, and exit status. |
| 11 | [Variables, Data Types, and Operators](./11-variables-operators.md) | Store values, understand common data types, and perform calculations. |
| 12 | [Conditionals and Loops](./12-conditionals-loops.md) | Make decisions and repeat operations using control-flow statements. |
| 13 | [Functions, Scope, and Recursion](./13-functions.md) | Organize reusable code and understand function behavior, scope, and recursion. |
| 14 | [Header and Source Files](./14-header-source-files.md) | Separate declarations and implementations to organize multi-file programs. |
| 15 | [Arguments, Input Validation, and Exit Status](./15-arguments-validation.md) | Handle command-line arguments, validate input, and report program outcomes. |
| 16 | [Testing](./16-testing.md) | Design tests, verify program behavior, and automate testing with CTest. |

## Development Environment

The course uses Clang-based toolchains across its supported platforms.

| Platform | Compiler |
|---|---|
| Linux | Clang with C development headers |
| macOS | Apple Clang via Xcode Command Line Tools |
| Windows | Clang through llvm-mingw |

The shared build and testing tools are:

| Tool | Purpose |
|---|---|
| [CMake](https://cmake.org/) | Configure projects and generate build files. |
| [Ninja](https://ninja-build.org/) | Execute generated build instructions. |
| CTest | Register, run, and report automated tests. It is included with CMake. |

The course requires **CMake 3.21 or newer**. Use the latest stable release available for your platform.

You will begin by compiling programs directly with Clang. CMake, Ninja, and CTest are introduced in Lesson 16 when you automate the Unit Converter's build and tests.

The course uses **ISO C17** as its language baseline for Modules 01–04. Compiler extensions are disabled for these modules to encourage portable, standards-compliant programming.

You may use your preferred code editor, terminal emulator, shell, font, and theme. HETFS configuration repositories are optional and are not required to complete the course.

## How to Study This Module

Follow these steps to get the most out of the lessons:

1. Read the lessons in sequence.
2. Understand each concept before moving on.
3. Complete the knowledge checks and practical exercises.
4. Write, compile, and run the example programs yourself.
5. Experiment with different inputs and observe program behavior.
6. Review compiler warnings, errors, and test failures.
7. Apply what you learn to the Unit Converter project.

Focus on understanding the reasoning behind each step rather than memorizing code.

Programming becomes easier when you understand why a solution works and how to investigate it when it does not.

## Assessment Project: Unit Converter

Throughout this module, you will progressively build a **Unit Converter**. The project applies the concepts introduced in each lesson and gives you practical experience developing a C program.

The project introduces:

- Command-line input and program output.
- Variables, data types, and arithmetic operations.
- Conditional statements and loops.
- Functions and reusable program logic.
- Header and source files.
- Command-line arguments and input validation.
- Error handling and exit status.
- Unit and integration testing.
- Automated builds and tests with CMake, Ninja, and CTest.

The completed project should:

- Produce correct conversion results.
- Accept and validate supported command-line arguments.
- Reject invalid input and unsupported conversion options.
- Check relevant boundary conditions, including absolute zero.
- Report errors clearly and return appropriate exit statuses.
- Follow C17 and portability requirements.
- Use a maintainable multi-file structure.
- Include tests that verify expected behavior and important failure conditions.

The project grows alongside your understanding. You will not implement every feature at the beginning. Each lesson introduces concepts that you will apply to the project as you progress.

## Completion

To complete this module, you should be able to:

- Plan a solution before writing code.
- Write, compile, and run a C17 program.
- Explain the structure and behavior of your program.
- Use variables, operators, conditionals, loops, and functions.
- Organize code into header and source files.
- Validate command-line input and handle errors.
- Build and test your application.
- Explain the purpose of your tests and the results they verify.

Complete the Unit Converter project and meet the applicable [assessment criteria](../README.md#assessment-and-completion).

After completing this module, you will have a foundation in C programming and be ready to explore memory, strings, files, and debugging in the next module.
