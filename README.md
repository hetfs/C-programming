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
- Use appropriate development tools and engineering practices throughout the software development process.

## Prerequisites

Basic command-line and Git knowledge is recommended. No previous C programming experience is required.

Concepts are introduced from first principles, and each module builds on the knowledge and practical experience gained in previous modules.

## Development Environment

The course uses Clang-based toolchains across its supported platforms.

| Platform | Compiler |
|---|---|
| Linux | Clang with the required C development headers and libraries |
| macOS | Apple Clang via Xcode Command Line Tools |
| Windows | [llvm-mingw](https://github.com/mstorsjo/llvm-mingw) |

On Windows, ensure the llvm-mingw `bin` directory is included in your `PATH`. The selected compiler must target the intended Windows architecture and runtime.

You may use your preferred code editor, terminal emulator, shell, font, and theme. No particular editor or IDE is required.

### Build and Testing Tools

The course introduces these tools as projects become more complex:

| Tool | Responsibility |
|---|---|
| [CMake](https://cmake.org/) | Configures projects and generates build instructions. |
| [Ninja](https://ninja-build.org/) | Executes generated build instructions. |
| CTest | Runs registered tests and reports their results. It is distributed with CMake. |

The course requires **CMake 3.21 or newer** for its automated build and testing exercises. Use a current stable Ninja release.

You do not need to install every tool before beginning. Module 01 starts with direct Clang compiler commands and introduces CMake, Ninja, and CTest in Lesson 16.

For the complete build-system policy, see [CMake Usage Plan](best-practices/build-system.md).

### C Language Standards

The course uses **ISO C17** as its primary teaching baseline for Modules 01–04. Compiler extensions are disabled in these modules to encourage portable, standards-compliant programming.

C23 is introduced progressively throughout the curriculum. Relevant features are explained when learners have the background to understand them. Examples requiring C23 must identify the standard requirement and document relevant compiler support.

The guiding principle is:

**Learn C17 thoroughly. Understand modern C. Build with C23 where appropriate.**

See [C Language Standards](best-practices/c-language-standards.md) for the course's standards policy.

## Building and Testing Projects

This repository primarily contains course materials, examples, exercises, and project instructions. It is not a single application with a root-level build configuration.

Each practical project has its own build configuration. Learners create and organize project files as they progress through the lessons. A project's `CMakeLists.txt` belongs in that project's directory, not at the root of this course repository.

### Module 01 Build Workflow

The Unit Converter assessment project introduces the build process progressively.

You will:

1. Compile the initial program directly with Clang.
2. Organize the application into header and source files.
3. Handle command-line arguments and validate input.
4. Write unit and integration tests.
5. Create a project-level `CMakeLists.txt`.
6. Configure the project with CMake and Ninja.
7. Run registered tests with CTest.

After creating the Unit Converter project and its CMake configuration, run these commands from the project directory:

```bash
cmake -S . -B build -G Ninja \
  -DCMAKE_C_COMPILER=clang \
  -DCMAKE_BUILD_TYPE=Debug

cmake --build build

ctest --test-dir build --output-on-failure
```

The compiler must be available through `PATH` or explicitly configured. On Windows, select the appropriate llvm-mingw compiler and ensure its target configuration is correct. Specifying a compiler executable alone does not guarantee the intended target configuration.

CTest runs only the tests registered by the project. A successful build does not automatically mean that tests exist or that the application is correct.

Project-specific build and testing instructions are introduced alongside the relevant lessons.

## Curriculum

The course begins with an introductory unit and continues through six progressive core modules. Each module contains learning materials, practical examples, exercises, and an assessment project.

### Introductory Unit

| Unit | Topic | Learning Outcome | Status |
|---|---|---|---|
| 00 | [History of C](module-00/index.md) | Understand the evolution of programming, the origins of C, its standardization, and its influence on modern computing. | Available |

### Core Modules

| Module | Topic | Learning Outcome | Learning Materials | Assessment Project |
|---|---|---|---|---|
| 01 | [C Fundamentals](module-01/index.md) | Understand programming fundamentals and write validated, function-based C programs. | Available | In progress |
| 02 | Memory, Strings, Files, and Debugging | Manage memory, work with strings and files, and investigate program defects. | Planned | Planned |
| 03 | Structures and Modular Design | Design structured, maintainable, multi-file applications using appropriate C data types and interfaces. | Planned | Planned |
| 04 | Data Structures and Algorithms | Implement, evaluate, and justify data structure and algorithm choices. | Planned | Planned |
| 05 | Concurrency, IPC, and Networking | Work with concurrency, inter-process communication, networking, and operating-system interfaces. | Planned | Planned |
| 06 | Embedded Systems, Security, and Performance | Build, measure, secure, and optimize software for systems-level requirements. | Planned | Planned |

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

- Use ISO C17 without compiler extensions as the primary baseline for Modules 01–04.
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
- Document design decisions, implementation limitations, and project requirements.

Detailed guidance is maintained in the [Best Practices](best-practices/README.md) directory.

## Platform Support

Modules 01–04 target:

- Linux
- macOS
- Windows

Modules 05–06 may require additional platform-specific capabilities, libraries, or development tools.

Their supported platforms, dependencies, and limitations will be documented as their projects are developed. Platform support must be verified through actual builds and tests rather than assumed from a successful CMake configuration.

## Course Resources

The repository includes additional engineering references to support learners as they progress through the curriculum.

| Resource | Purpose |
|---|---|
| [C Language Standards](best-practices/c-language-standards.md) | Defines the course's C17 baseline and progressive C23 adoption policy. |
| [Build System](best-practices/build-system.md) | Explains how CMake, Ninja, and CTest are used throughout the course. |
| [Coding Style](best-practices/coding-style.md) | Defines code formatting, naming, and organization conventions. |
| [Portability](best-practices/portability.md) | Provides guidance for writing portable C programs. |
| [Secure Coding](best-practices/secure-coding.md) | Covers defensive programming and common security risks. |
| [Testing](best-practices/testing.md) | Describes test design and verification practices. |
| [Third-Party Libraries and Frameworks](docs/third-party-libraries-and-frameworks.md) | Introduces external C libraries, frameworks, and dependency considerations. |

These references complement the lessons. Learners should apply each practice as it becomes relevant to the concepts and projects being studied.

## Course Status

| Area | Status |
|---|---|
| Six-module curriculum | Established |
| Introductory history unit | Available |
| C17 language baseline | Established |
| C23 integration policy | Documented |
| Core development toolchain | Established |
| Module 01 learning materials | Available |
| Unit Converter assessment project | In progress |
| Automated build and testing guidance | Documented in Module 01 |
| Continuous integration verification | Planned |
| Static analysis integration | Planned |
| Modules 02–06 | Planned |

## To Complete

The Module 01 learning materials are available. The remaining work is to complete and verify the Unit Converter assessment project.

### Unit Converter Assessment

- [ ] Create the complete project directory and organize its source, header, and test files.
- [ ] Implement the required temperature conversion functionality.
- [ ] Complete command-line argument handling and input validation.
- [ ] Handle unsupported conversions, invalid numbers, and absolute-zero boundaries.
- [ ] Implement clear error messages and appropriate exit statuses.
- [ ] Add unit tests for the conversion functions.
- [ ] Add integration tests for normal, boundary, invalid, and failure cases.
- [ ] Complete the project-level `CMakeLists.txt` configuration.
- [ ] Build the application with CMake and Ninja.
- [ ] Run the registered tests with CTest and resolve failures.
- [ ] Verify compiler warnings and address relevant diagnostics.
- [ ] Build and test on Linux, macOS, and Windows.
- [ ] Document project setup, build commands, usage, and test instructions.
- [ ] Review the project against the [assessment criteria](#assessment-and-completion).

The assessment project should be marked **Available** only after its implementation, tests, documentation, and supported-platform verification are complete.

## Outstanding Decisions

The following decisions will be resolved as the corresponding course components are developed:

- **Assessment verification:** Define who reviews and approves completed learner assessments.
- **Platform support:** Establish supported operating systems and required capabilities for Modules 05–06.
- **Capstone scope:** Define final project requirements, deliverables, and assessment criteria.
- **Continuous integration:** Establish the verification workflow for supported platforms and project assessments.

## License

This project is licensed under the [GNU General Public License v3.0](LICENSE).
