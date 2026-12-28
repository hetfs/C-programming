# C Fundamentals

Programming begins with problem-solving. Before writing code, you need to understand how programs work, how solutions are planned, and how programming languages communicate instructions to computers.

This module introduces programming from first principles and moves gradually into writing, compiling, testing, and understanding C programs. No previous programming experience is required.

## Learning Objectives

By the end of this module, you should be able to:

- Apply computational thinking to break problems into steps.
- Describe programming language levels and where C fits.
- Explain how compilers and other language processors work.
- Describe C's characteristics, standards, and common applications.
- Set up and verify a C development environment.
- Write, compile, and run basic C17 programs using variables, data types, operators, conditionals, loops, and functions.
- Organize programs using header and source files.
- Handle command-line arguments, validate input, and report errors.
- Test programs using normal, boundary, and invalid inputs.

## Prerequisites

No previous programming experience is required. You should be comfortable using a computer, managing files and folders, and navigating a terminal.

## Learning Path

Complete the lessons in order. Each builds on concepts introduced earlier.

| Lesson | Topic | What you will learn |
|---|---|---|
| 01 | [Introduction to Programming](./01-introduction.md) | Programming, programs, and the development process |
| 02 | [Problem-Solving and Computational Thinking](./02-problem-solving.md) | Breaking problems into parts; inputs, processes, constraints |
| 03 | [Levels of Programming Languages](./03-language-levels.md) | Machine, assembly, and high-level languages; where C fits |
| 04 | [Algorithms, Pseudocode, and Flowcharts](./04-algorithms.md) | Planning and representing solutions |
| 05 | [How Programming Languages Are Processed](./05-language-processing.md) | Assemblers, compilers, interpreters, and the C build process |
| 06 | [Understanding C](./06-understanding-c.md) | C's characteristics, standards, and standard library |
| 07 | [Understanding the C Development Environment](./07-development-environment.md) | Editors, terminals, shells, compilers, build tools, testing tools |
| 08 | [Setting Up the C Development Environment](./08-environment-setup.md) | Installing and verifying tools |
| 09 | [Your First C Program](./09-first-program.md) | Writing, compiling, running, and modifying a program |
| 10 | [Understanding a C Program](./10-program-structure.md) | Headers, `main`, statements, blocks, and comments |
| 11 | Variables, Data Types, and Operators | Storing values and performing calculations |
| 12 | Conditionals and Loops | Making decisions and repeating operations |
| 13 | Functions, Scope, and Recursion | Organizing reusable code and understanding scope |
| 14 | Header and Source Files | Separating declarations and implementations |
| 15 | Arguments, Input Validation, and Exit Status | Handling command-line input and reporting outcomes |
| 16 | Testing | Checking behavior with normal, boundary, and invalid inputs |

## Development Environment

| Platform | Compiler |
|---|---|
| Linux | Clang with C development headers |
| macOS | Apple Clang via Xcode Command Line Tools |
| Windows | llvm-mingw |

The course uses **C17** as its language baseline for portable, standards-compliant programming. You may use your preferred editor, terminal emulator, shell, font, and theme. HETFS configuration repositories are optional.

## How to Study This Module

1. Read the lessons in sequence.
2. Understand each concept before moving on.
3. Complete the knowledge checks and exercises.
4. Write, compile, and run the example programs yourself.
5. Experiment and review errors and warnings.

Focus on the reasoning behind each step rather than memorizing code.

## Assessment Project: Unit Converter

You will progressively build a Unit Converter that converts values between supported units, applying new concepts as they are introduced.

The project covers:

- User input and program output
- Variables, data types, and arithmetic
- Conditionals and loops
- Functions and program organization
- Header and source files
- Command-line arguments and input validation
- Error handling and exit status
- Basic program testing

The completed project should produce correct results, handle invalid input appropriately, check boundary conditions, report errors clearly, follow C17 and portability requirements, and include tests that verify expected behavior.

The project grows alongside your understanding; you will not implement every feature at the start.

## Completion

To complete this module, you should be able to plan and implement a simple C program, explain its structure, organize its code into functions and files, validate input, and test its behavior.

Complete the Unit Converter project and meet the applicable [assessment criteria](../README.md#assessment-and-completion).

After this module, you will be ready to work with memory, strings, files, and debugging.
