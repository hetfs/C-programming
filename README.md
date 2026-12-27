Cross-platform C programming

An HETFS technical education programme in portable C, progressing from programming fundamentals to systems programming through practical projects and competency-based assessment.

Learning objectives

By completing this course, learners will be able to:

- Explain C fundamentals and manage memory correctly.
- Design modular, maintainable applications.
- Apply data structures and algorithms to practical problems.
- Test, debug, and troubleshoot systematically.
- Use operating-system interfaces where appropriate.
- Apply secure and defensive coding practices.
- Build, test, and verify portable software.

Prerequisites

Basic command-line and Git knowledge is recommended. No previous C programming experience is required.

The course follows a progressive learning path. Each module builds on the knowledge and competencies established in the preceding module.

Development environment

The course uses Clang as its primary compiler family, with platform-compatible toolchains.

Platform| Compiler toolchain
Linux| Clang and the required C development headers
macOS| Apple Clang through Xcode Command Line Tools
Windows| "llvm-mingw" (https://github.com/mstorsjo/llvm-mingw)

The shared build and testing tools are:

- CMake 3.21 or later for project configuration.
- Ninja as the build system.
- CTest for test discovery and execution.
- Clang for consistent compiler diagnostics and C17 support.

Build and test

The repository includes a root-level "CMakeLists.txt" and a cross-platform CI workflow.

Configure a Debug build on Linux or macOS:

cmake -S . -B build -G Ninja \
  -DCMAKE_C_COMPILER=clang \
  -DCMAKE_BUILD_TYPE=Debug

cmake --build build
ctest --test-dir build --output-on-failure

On Windows, use PowerShell 7 with the appropriate "llvm-mingw" compiler executable and Ninja available on "PATH". Set "CMAKE_C_COMPILER" to the installed target compiler when configuring the project.

For example:

cmake -S . -B build -G Ninja `
  -DCMAKE_C_COMPILER=clang `
  -DCMAKE_BUILD_TYPE=Debug

cmake --build build
ctest --test-dir build --output-on-failure

The compiler executable and target configuration must match the installed "llvm-mingw" toolchain.

Current implementation status: The build configuration and CI workflow are established. The module source files and test suites are still being developed, so CTest may report that no tests were found until test targets are added.

Curriculum

Module| Learning outcome| Assessment project| Status
01. C fundamentals| Write validated, function-based programs| Unit converter| In progress
02. Memory, strings, files, and debugging| Manage memory and file errors safely| File processor| Planned
03. Structures and modular design| Design maintainable multi-file programs| Record manager| Planned
04. Data structures and algorithms| Select and justify appropriate data structures| Search index| Planned
05. Concurrency, IPC, and networking| Use operating-system interfaces| Multithreaded server| Planned
06. Embedded systems, security, and performance| Measure, secure, and optimize software| Capstone project| Planned

Learning materials and module-specific requirements will be maintained alongside the curriculum as the course develops.

Learning activities

Each module includes:

- Concepts: Structured explanations of essential principles.
- Examples: Annotated C programs demonstrating practical techniques.
- Exercises: Progressive tasks for developing programming skills.
- Assessment project: An applied project that demonstrates the module's learning outcomes.

Assessment

A project is considered competent only when all applicable criteria have been verified.

Criterion| Evidence
Correctness| Requirements are met and tests pass.
Testing| Normal, boundary, and failure cases are covered.
Memory safety| No unresolved sanitizer findings in supported configurations.
Code quality| Readable, modular code with no compiler warnings.
Portability| Builds and passes tests on every platform declared as supported.
Documentation| Build instructions, usage, design decisions, and limitations are documented.
Understanding| The learner can explain the design and demonstrate how a defect was identified and fixed.

Assessment evaluates both the working software and the learner's understanding of the engineering decisions behind it.

Engineering standards

All course projects follow these engineering principles:

- Maintain documentation alongside implementation.
- Use ISO C17 without compiler extensions in modules 01–04.
- Validate inputs and handle errors explicitly.
- Manage memory and release acquired resources correctly.
- Keep source code modular and maintainable.
- Enable compiler warnings and address them before completion.
- Maintain reproducible builds and document dependencies.
- Test normal operation, boundary conditions, and failure paths.
- Isolate platform-specific implementations behind clearly documented interfaces.

Platform support

Modules 01–04 target Linux, macOS, and Windows.

Platform-specific functionality must be isolated, documented, and clearly identified. A module may use platform-specific APIs only when its learning objectives require them.

Modules 05–06 introduce operating-system interfaces and specialized development topics. Their platform support will be defined and documented according to the requirements of each project.

Completion requirements

A module is complete when:

1. Its learning materials and exercises are documented.
2. Its assessment project meets the stated requirements.
3. Its tests pass on all declared supported platforms.
4. Its engineering and assessment criteria are satisfied.
5. The learner demonstrates an understanding of the implementation.

The course is complete when all six modules, including the capstone project, have been successfully completed and assessed.

Course status

- Established: Six-module curriculum structure, C17 direction, CMake build configuration, and cross-platform CI foundation.
- In progress: Curriculum development and Module 01.
- Planned: Module-specific implementation, automated test suites, static analysis, and Modules 02–06.

License

This project is licensed under the terms of the "GNU General Public License v3.0" (LICENSE).

See the root-level "LICENSE" file for the complete license text.

---

HETFS — Code for a Brighter Future
