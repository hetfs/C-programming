# Cross-platform C programming

An HETFS technical education programme in portable C, progressing from fundamentals to systems programming through project-based assessment.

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

Basic command-line and Git use. No C experience required. Each module requires completion of the one before it.

## Environment

| Platform | Toolchain                                                        |
| -------- | ---------------------------------------------------------------- |
| Linux    | Clang and C development headers                                  |
| macOS    | Apple Clang (Xcode Command Line Tools)                           |
| Windows  | [llvm-mingw](https://github.com/mstorsjo/llvm-mingw)             |

All platforms use CMake 3.21 or later, CTest and Ninja. Build commands work once the CMake files are added:

    cmake -B build -G Ninja -DCMAKE_C_COMPILER=clang -DCMAKE_BUILD_TYPE=Debug
    cmake --build build
    ctest --test-dir build --output-on-failure

## Curriculum

| Module                                   | Learning outcome                          | Assessment project  | Status      |
| ---------------------------------------- | ----------------------------------------- | ------------------- | ----------- |
| 01 C fundamentals                        | Write validated, function-based programs  | Unit converter      | In progress |
| 02 Memory, strings, files, debugging     | Manage memory and file errors safely      | File processor      | Planned     |
| 03 Structures and modular design         | Design multi-file programs                | Record manager      | Planned     |
| 04 Data structures and algorithms        | Select and justify structures             | Search index        | Planned     |
| 05 Concurrency, IPC, networking          | Use operating-system interfaces           | Multithreaded server | Planned    |
| 06 Embedded, security, performance       | Measure and harden software               | Capstone            | Planned     |

See the [course menu](courseMenu.md) for learning materials.

## Learning activities

Each module includes concepts with examples, exercises and one assessment project.

## Assessment

A project is competent only when all of these are verified:

| Criterion     | Evidence                                              |
| ------------- | ----------------------------------------------------- |
| Correctness   | Requirements met and tests pass                       |
| Testing       | Normal, boundary and failure cases covered            |
| Memory safety | No sanitizer findings in supported configurations     |
| Quality       | Readable, modular, no compiler warnings               |
| Portability   | Passes on every platform the project declares         |
| Documentation | Build, usage, design decisions and limitations        |
| Understanding | Learner explains the design and a defect they fixed   |

## Engineering standards

- Write documentation alongside code.
- Use ISO C17 without extensions in modules 01–04.
- Validate inputs, handle errors and release resources.
- Keep builds reproducible and document dependencies.

## Platform policy

Modules 01–04 support Linux, macOS and Windows. Platform-specific code is isolated and labelled.

## Completion

A module is complete when its project meets every assessment criterion. The course is complete when all six modules, including the capstone, are complete.

## Course status

- **Established:** six-module structure and toolchain
- **In progress:** curriculum and module 01
- **Planned:** CMake, CTest, CI, static analysis, modules 02–06
