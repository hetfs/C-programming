# C Fundamentals

Programming begins with problem-solving. Before writing code, you need to understand how programs work, how solutions are planned, and how programming languages communicate instructions to computers.

This module introduces programming from first principles and gradually moves into writing, compiling, and understanding C programs. No previous programming experience is required.

## Learning Objectives

By the end of this module, you should be able to:

- Explain programming and how computer programs work.
- Apply computational thinking to break problems into manageable steps.
- Describe programming language levels and where C fits.
- Represent solutions using pseudocode and flowcharts.
- Explain how compilers and other language processors work.
- Describe C's characteristics and common applications.
- Set up and verify a C development environment.
- Write, compile, and run basic C17 programs.
- Identify the essential parts of a C program.

## Prerequisites

No previous programming experience is required. You should be comfortable using a computer, managing files and folders, installing software, and using a terminal.

## Learning Path

Complete the lessons in order.

| Lesson | Topic | What you will learn |
|---|---|---|
| 01 | [Introduction to Programming](./01-introduction.md) | Programming, programs, and the basic development process |
| 02 | [Problem-Solving and Computational Thinking](./02-problem-solving.md) | Breaking problems into parts; inputs, processes, and constraints |
| 03 | [Levels of Programming Languages](./03-language-levels.md) | Machine, assembly, and high-level languages; where C fits |
| 04 | [Algorithms, Pseudocode, and Flowcharts](./04-algorithms.md) | Representing solutions visually and in plain language |
| 05 | [How Programming Languages Are Processed](./05-language-processing.md) | Assemblers, compilers, interpreters, and the C build process |
| 06 | [Understanding C](./06-understanding-c.md) | C's characteristics, applications, standards, and library |
| 07 | [Understanding the C Development Environment](./07-development-environment.md) | Editors, terminals, shells, compilers, build tools, testing |
| 08 | [Setting Up the C Development Environment](./08-environment-setup.md) | Installing and verifying tools on your operating system |
| 09 | [Your First C Program](./09-first-program.md) | Writing, compiling, running, and modifying a program |
| 10 | [Understanding a C Program](./10-program-structure.md) | Headers, `main`, statements, blocks, and comments |

## Development Environment

| Platform | Compiler |
|---|---|
| Linux | Clang with C development headers |
| macOS | Apple Clang via Xcode Command Line Tools |
| Windows | llvm-mingw |

Shared build and testing tools:

- **CMake 3.21+** — configures the build.
- **Ninja** — executes the build.
- **CTest** — runs project tests.

The course uses **C17** as its language baseline. You may use your preferred editor, terminal emulator, shell, font, and theme. HETFS configuration repositories are optional, not required.

## How to Study This Module

1. Read the lessons in sequence.
2. Understand each concept before moving on.
3. Complete the knowledge checks and exercises.
4. Write and run the example programs yourself.
5. Experiment with small changes and observe the results.

Focus on understanding the reasoning behind each step rather than memorizing code.

## Assessment Project: Unit Converter

You will progressively build a Unit Converter that converts values between supported units, applying new C concepts as you learn them.

The project covers:

- User input and program output
- Variables, data types, and arithmetic
- Conditionals and loops
- Functions and program organization
- Input validation and error handling
- Exit status and basic testing

The completed project should produce correct results, handle invalid input appropriately, and follow the course's C17 and portability requirements.

## Completion

To complete this module, you should be able to explain basic programming concepts, plan a simple solution, write and compile a C program, and describe its essential structure. Complete the Unit Converter project and meet the applicable [assessment criteria](../README.md#assessment-and-completion).

Once you are comfortable with these foundations, continue to the next stage: **variables and data types**.
