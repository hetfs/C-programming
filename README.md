# Cross-platform C Programming

An HETFS technical education programme in portable C, progressing from programming fundamentals to systems programming through practical lessons, exercises, and competency-based project assessment.

The course develops practical C programming skills through six progressive modules, supported by an introductory unit on the history and evolution of C.

## Learning Objectives

By completing this course, learners will be able to:

- Explain C fundamentals and manage memory responsibly.
- Design modular, readable, and maintainable applications.
- Apply appropriate data structures and algorithms.
- Test, debug, and troubleshoot programs systematically.
- Work with operating-system interfaces.
- Apply secure and defensive coding practices.
- Build, test, and verify portable software.
- Understand the evolution of C and apply modern language features appropriately.

## Prerequisites

Basic command-line and Git knowledge is recommended. No previous C programming experience is required.

Concepts are introduced from first principles, and each module builds on the knowledge and practical experience gained in previous modules.

## Development Environment

The course uses Clang-based toolchains across its supported platforms.

| Platform | Compiler |
|---|---|
| Linux | Clang with C development headers |
| macOS | Apple Clang via Xcode Command Line Tools |
| Windows | [llvm-mingw](https://github.com/mstorsjo/llvm-mingw) |

On Windows, ensure the llvm-mingw `bin` directory is included in your `PATH`.

### Build and Testing Tools

The course introduces these tools as projects become more complex:

| Tool | Responsibility |
|---|---|
| [CMake](https://cmake.org/) | Configures projects and generates build files. |
| [Ninja](https://ninja-build.org/) | Executes generated build instructions. |
| CTest | Runs registered tests and reports their results. It is included with CMake. |

The course requires **CMake 3.21 or newer** for the automated build and testing exercises.

You do not need to install every tool before beginning. Module 01 starts with direct Clang compiler commands and introduces CMake, Ninja, and CTest when they become relevant.

### C Language Standards

The course uses **ISO C17** as its primary teaching baseline for Modules 01–04. Compiler extensions are disabled in these modules to encourage portable, standards-compliant programming.

C23 is introduced progressively throughout the curriculum. Relevant features are explained when learners have the background to understand them. Examples that require C23 will be identified, and compiler support requirements will be documented.

The guiding principle is:

**Learn C17 thoroughly. Understand modern C. Build with C23 where appropriate.**

See [C23 integration plans](docs/C23-plans.md) for the planned approach.

## Building and Testing Projects

This repository primarily contains course materials, examples, exercises, and project instructions. It is not a single application with one root-level build configuration.

Each practical project provides its own source files and build instructions.

For example, in Module 01, you will:

1. Begin by compiling the Unit Converter directly with Clang.
2. Organize the application into header and source files.
3. Write unit and integration tests.
4. Create a project-level `CMakeLists.txt`.
5. Configure the project with CMake and Ninja.
6. Run registered tests with CTest.

After creating the Unit Converter project and its CMake configuration, run these commands from the project directory:

```bash
cmake -S . -B build -G Ninja \
  -DCMAKE_C_COMPILER=clang \
  -DCMAKE_BUILD_TYPE=Debug

cmake --build build

ctest --test-dir build --output-on-failure
```

The compiler must be available through `PATH` or explicitly configured. On Windows, use the appropriate llvm-mingw compiler and ensure its target configuration is compatible.

CTest runs tests registered by the project. A successful build does not automatically mean that tests exist or that the application is correct.

Build and testing instructions will be provided alongside each practical project.

## Curriculum

The course begins with an introductory unit and continues through six progressive modules. Each module contains learning materials, practical examples, exercises, and an assessment project.

### Introductory Unit

| Unit | Topic | Learning Outcome | Status |
|---|---|---|---|
| 00 | [History of C](module-00/index.md) | Understand the evolution of programming, the origins of C, its standardization, and its influence on modern computing. | Available |

### Core Modules

| Module | Topic | Learning Outcome | Assessment Project | Status |
|---|---|---|---|---|
| 01 | [C Fundamentals](module-01/index.md) | Understand programming fundamentals and write validated, function-based C programs. | Unit Converter | In progress |
| 02 | Memory, Strings, Files, and Debugging | Manage memory, work with strings and files, and investigate program defects. | File Processor | Planned |
| 03 | Structures and Modular Design | Design structured, maintainable, multi-file applications using appropriate C data types and interfaces. | Record Manager | Planned |
| 04 | Data Structures and Algorithms | Implement, evaluate, and justify data structure and algorithm choices. | Search Index | Planned |
| 05 | Concurrency, IPC, and Networking | Work with concurrency, inter-process communication, networking, and operating-system interfaces. | Multithreaded Server | Planned |
| 06 | Embedded Systems, Security, and Performance | Build, measure, secure, and optimize software for systems-level requirements. | Capstone | Planned |

The introductory unit provides historical context before the core modules. It is not counted as one of the six core modules.

## Assessment and Completion

Each core module includes a practical project that applies the concepts introduced in its lessons.

A module is complete when its learning materials are documented and its assessment project satisfies the applicable criteria.

| Criterion | Evidence |
|---|---|
| Correctness | Requirements are implemented and expected results are produced. |
| Testing | Normal, boundary, invalid, and failure cases are covered by appropriate tests. |
| Memory Safety | No known unresolved memory-safety defects. Sanitizers and other verification tools are used where supported and applicable. |
| Code Quality | Code is readable, maintainable, appropriately modular, and free from unresolved compiler warnings. |
| Portability | The project builds and passes tests on every declared supported platform. |
| Documentation | Build instructions, usage, design decisions, dependencies, and limitations are documented. |
| Understanding | The learner explains the design, demonstrates understanding, and discusses defects identified and resolved during development. |

The course is complete when all six core modules, including the capstone, satisfy their assessment requirements.

## Engineering Standards

The course follows these engineering principles:

- Use ISO C17 without compiler extensions in Modules 01–04.
- Introduce C23 features progressively where they provide educational or practical value.
- Validate input and handle errors explicitly.
- Release dynamically allocated memory and other acquired resources appropriately.
- Keep builds reproducible and document external dependencies.
- Maintain documentation alongside source code.
- Write readable, modular, and maintainable programs.
- Enable compiler warnings and address relevant diagnostics.
- Apply static analysis and runtime verification where appropriate.
- Isolate platform-specific functionality behind documented interfaces.
- Test normal operation, boundary conditions, and failure scenarios.
- Verify portability on the operating systems declared for each project.
- Distinguish standard C functionality from compiler extensions and operating-system-specific interfaces.

## Platform Support

Modules 01–04 target:

- Linux
- macOS
- Windows

Modules 05–06 may require additional platform-specific capabilities, libraries, or development tools.

Their supported platforms, dependencies, and limitations will be documented as their projects are developed.

## Course Status

| Area | Status |
|---|---|
| Six-module curriculum | Established |
| Introductory history unit | Available |
| C17 language baseline | Established |
| C23 integration plan | Documented |
| Core development toolchain | Established |
| Module 01 learning materials | In progress |
| Unit Converter assessment project | In progress |
| Automated build and testing guidance | Documented in Module 01 |
| Continuous integration verification | In progress |
| Static analysis integration | Planned |
| Modules 02–06 | Planned |

## Outstanding Decisions

The following decisions will be resolved as the corresponding course components are developed:

- **Assessment verification:** Define who reviews and approves completed learner assessments.
- **Platform support:** Establish supported operating systems and required capabilities for Modules 05–06.
- **Capstone scope:** Define final project requirements, deliverables, and assessment criteria.
- **Continuous integration:** Establish the verification workflow for supported platforms and project assessments.

## License

This project is licensed under the [GNU General Public License v3.0](LICENSE).
