# Cross-platform C programming

An HETFS technical education programme in portable C, from fundamentals to systems programming, with competency-based, project-based assessment.

## Learning objectives

Learners will be able to:

- Explain C fundamentals and manage memory correctly.
- Design modular, maintainable applications.
- Apply data structures and algorithms.
- Test and debug systematically.
- Use operating-system interfaces.
- Apply secure and defensive coding.
- Build and verify portable software.

## Prerequisites

Basic command-line and Git knowledge is recommended. No C experience is required. Each module builds on the previous one.

## Development environment

| Platform | Compiler                                             |
| -------- | ---------------------------------------------------- |
| Linux    | Clang and C development headers                      |
| macOS    | Apple Clang (Xcode Command Line Tools)               |
| Windows  | [llvm-mingw](https://github.com/mstorsjo/llvm-mingw) |

All platforms use CMake 3.21 or later, Ninja and CTest. On Windows, put the llvm-mingw `bin` directory first on `PATH`.

## Build and test

Run from the project root:

    cmake -B build -G Ninja -DCMAKE_C_COMPILER=clang -DCMAKE_BUILD_TYPE=Debug
    cmake --build build
    ctest --test-dir build --output-on-failure

CTest reports no tests until module tests are added.

## Curriculum

| Module                                      | Learning outcome                         | Assessment project   | Status      |
| ------------------------------------------- | ---------------------------------------- | -------------------- | ----------- |
| 01 C fundamentals                           | Write validated, function-based programs | Unit converter       | In progress |
| 02 Memory, strings, files, debugging        | Manage memory and file errors safely     | File processor       | Planned     |
| 03 Structures and modular design            | Design multi-file programs               | Record manager       | Planned     |
| 04 Data structures and algorithms           | Select and justify data structures       | Search index         | Planned     |
| 05 Concurrency, IPC, networking             | Use operating-system interfaces          | Multithreaded server | Planned     |
| 06 Embedded systems, security, performance  | Measure, secure and optimize software    | Capstone             | Planned     |

Each module provides concepts, annotated examples, progressive exercises and one assessment project.

## Assessment and completion

A module is complete when its materials are documented and its project meets every criterion:

| Criterion     | Evidence                                                  |
| ------------- | --------------------------------------------------------- |
| Correctness   | Requirements met and tests pass                           |
| Testing       | Normal, boundary and failure cases covered                |
| Memory safety | No unresolved sanitizer findings                          |
| Code quality  | Readable, modular, no compiler warnings                   |
| Portability   | Passes on every declared platform                         |
| Documentation | Build, usage, design decisions and limitations            |
| Understanding | Learner explains the design and a defect found and fixed  |

The course is complete when all six modules, including the capstone, are complete.

## Engineering standards

- Use ISO C17 without compiler extensions in modules 01–04.
- Validate inputs, handle errors and release resources.
- Keep builds reproducible and document dependencies.
- Maintain documentation alongside code.
- Isolate platform-specific code behind documented interfaces.

## Platform support

Modules 01–04 target Linux, macOS and Windows. Platform support for modules 05–06 is defined per project.

## Course status

- **Established:** six-module structure, C17 and toolchain
- **In progress:** curriculum, module 01, CI verification
- **Planned:** module tests, static analysis, modules 02–06

## Unresolved

- Who verifies assessments
- Platform support for modules 05–06
- Capstone scope

## License

[GNU General Public License v3.0](LICENSE)
