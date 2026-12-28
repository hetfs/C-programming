# Cross-platform C Programming

An HETFS technical education programme in portable C, progressing from programming fundamentals to systems programming through practical lessons, exercises, and competency-based project assessment.

## Learning Objectives

By completing this course, learners will be able to:

- Explain C fundamentals and manage memory responsibly.
- Design modular, readable, maintainable applications.
- Apply appropriate data structures and algorithms.
- Test, debug, and troubleshoot programs systematically.
- Work with operating-system interfaces.
- Apply secure and defensive coding practices.
- Build, test, and verify portable software.

## Prerequisites

Basic command-line and Git knowledge is recommended. No previous C experience is required. Concepts are introduced from first principles, and each module builds on the previous one.

## Development Environment

| Platform | Compiler |
|---|---|
| Linux | Clang with C development headers |
| macOS | Apple Clang via Xcode Command Line Tools |
| Windows | [llvm-mingw](https://github.com/mstorsjo/llvm-mingw) |

Shared build and testing tools:

- **CMake 3.21+** — configures the build.
- **Ninja** — executes build instructions.
- **CTest** — discovers and runs tests.

On Windows, ensure the llvm-mingw `bin` directory is on `PATH`.

The course uses **ISO C17** as its baseline for Modules 01–04. Compiler extensions are disabled for these modules.

## Build and Test

Run from the project root:

```bash
cmake -B build -G Ninja \
  -DCMAKE_C_COMPILER=clang \
  -DCMAKE_BUILD_TYPE=Debug

cmake --build build

ctest --test-dir build --output-on-failure
```

The compiler must be available through `PATH` or explicitly configured. On Windows, use the appropriate llvm-mingw compiler and ensure its target configuration is compatible.

CTest reports no tests until module tests are implemented and registered. Test coverage will be introduced progressively with the practical projects.

## Curriculum

The course has six progressive modules. Each includes concepts, annotated examples, exercises, and one assessment project.

| Module | Learning Outcome | Assessment Project | Status |
|---|---|---|---|
| 01. C Fundamentals | Write validated, function-based C programs. | Unit Converter | In progress |
| 02. Memory, Strings, Files, and Debugging | Manage memory and handle file operations and errors safely. | File Processor | Planned |
| 03. Structures and Modular Design | Design structured, maintainable, multi-file applications. | Record Manager | Planned |
| 04. Data Structures and Algorithms | Implement, evaluate, and justify data structure and algorithm choices. | Search Index | Planned |
| 05. Concurrency, IPC, and Networking | Work with concurrency and operating-system interfaces. | Multithreaded Server | Planned |
| 06. Embedded Systems, Security, and Performance | Build, measure, secure, and optimize software. | Capstone | Planned |

## Assessment and Completion

Each module includes a practical project applying the concepts introduced in its lessons.

A module is complete when its learning materials are documented and its assessment project satisfies the applicable criteria.

| Criterion | Evidence |
|---|---|
| Correctness | Requirements are implemented and expected results are produced. |
| Testing | Normal, boundary, and failure cases are covered by appropriate tests. |
| Memory Safety | No known unresolved memory-safety defects. Use sanitizers and other verification tools where supported. |
| Code Quality | Code is readable, maintainable, appropriately modular, and free from compiler warnings. |
| Portability | The project builds and passes tests on every declared supported platform. |
| Documentation | Build instructions, usage, design decisions, dependencies, and limitations are documented. |
| Understanding | The learner explains the design, demonstrates understanding, and discusses defects identified and resolved during development. |

The course is complete when all six modules, including the capstone, satisfy their assessment requirements.

## Engineering Standards

- Use ISO C17 without compiler extensions in Modules 01–04.
- Validate input and handle errors explicitly.
- Release dynamically allocated memory and other acquired resources appropriately.
- Keep builds reproducible and document external dependencies.
- Maintain documentation alongside source code.
- Write readable, modular, maintainable programs.
- Avoid compiler warnings and address relevant static-analysis findings.
- Isolate platform-specific functionality behind documented interfaces.
- Test normal operation, boundary conditions, and failure scenarios.
- Verify portability on the operating systems declared for each project.

## Platform Support

Modules 01–04 target Linux, macOS, and Windows.

Modules 05–06 may require additional platform-specific capabilities. Their supported platforms and dependencies will be documented as their projects are developed.

## Course Status

| Area | Status |
|---|---|
| Six-module curriculum | Established |
| C17 language baseline | Established |
| Core development toolchain | Established |
| Module 01 learning materials | In progress |
| Continuous integration verification | In progress |
| Module assessment tests | Planned |
| Static analysis integration | Planned |
| Modules 02–06 | Planned |

## Outstanding Decisions

- **Assessment verification:** Define who reviews and approves completed learner assessments.
- **Platform support:** Establish supported operating systems and required capabilities for Modules 05–06.
- **Capstone scope:** Define final project requirements, deliverables, and assessment criteria.

These decisions will be resolved as the corresponding course components are developed.

## License

This project is licensed under the [GNU General Public License v3.0](LICENSE).
