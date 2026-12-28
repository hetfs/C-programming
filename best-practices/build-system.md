
# CMake Usage Plan

This document defines how CMake will be introduced and used throughout the HETFS C Programming course.

The objective is to teach learners how to configure, build, test, and maintain portable C projects using a consistent build system across Linux, macOS, and Windows.

CMake will be introduced progressively as project complexity increases. Learners will first understand how C programs are compiled directly with Clang before using CMake to automate project configuration and build generation.

## Objectives

By the end of the course, learners should be able to:

- Understand the purpose of a build system.
- Explain the responsibilities of CMake, Ninja, and CTest.
- Configure a C project using `CMakeLists.txt`.
- Define executable and library targets.
- Manage source files, header directories, and dependencies.
- Configure language standards and compiler requirements.
- Enable compiler warnings and appropriate build options.
- Build and test projects consistently across supported platforms.
- Organize multi-target projects.
- Configure and run automated tests.
- Understand how to extend CMake configurations for larger projects.
- Recognize the difference between portable C functionality and platform-specific dependencies.

## Core Toolchain

The course uses the following tools:

| Tool | Responsibility |
| --- | --- |
| [CMake](https://cmake.org/) | Configures projects and generates native build instructions. |
| [Ninja](https://ninja-build.org/) | Executes generated build instructions. |
| CTest | Runs registered tests and reports their results. It is distributed with CMake. |
| Clang | Compiles C source files. |

### Version Requirements

| Tool | Requirement |
| --- | --- |
| CMake | 3.21 or newer |
| Ninja | A current stable release |
| CTest | Version distributed with the installed CMake release |
| Clang | A version that supports the language features and target platform used by the project |

CMake 3.21 is the minimum supported version for the course's initial automated build and testing exercises. Use a current stable release when possible.

Compiler requirements must be evaluated separately from CMake requirements. A newer CMake release does not guarantee that the installed compiler supports every C language feature.

## Build System Architecture

The course uses CMake as the project configuration layer and Ninja as the preferred build executor.

The general workflow is:

```text
C source files and headers
          |
          v
    CMakeLists.txt
          |
          v
        CMake
          |
          v
   Generated build files
          |
          v
        Ninja
          |
          v
     Compiler (Clang)
          |
          v
   Executables and libraries
          |
          v
         CTest
          |
          v
    Test results
```

Each component has a distinct responsibility:

- CMake describes the project and generates build instructions.
- Ninja executes the generated instructions.
- Clang compiles the source code.
- CTest runs tests registered by the project.

CMake does not replace the compiler, and CTest does not automatically discover every possible test. Tests must be registered in the project configuration.

## Adoption Strategy

CMake will be introduced in stages rather than required from the beginning of the course.

| Stage | Curriculum | CMake Usage |
| --- | --- | --- |
| 01 | Module 00: Introduction and History | No CMake requirement. Focus on the history and evolution of C. |
| 02 | Module 01: C Fundamentals | Introduce CMake in Lesson 16 using the Unit Converter project. |
| 03 | Module 02: Memory, Strings, Files, and Debugging | Expand build configuration for multiple source files, tests, and project components. |
| 04 | Module 03: Structures and Modular Design | Introduce reusable targets, static libraries, and clearer project organization. |
| 05 | Module 04: Data Structures and Algorithms | Apply CMake to larger projects with multiple components and test targets. |
| 06 | Module 05: Concurrency, IPC, and Networking | Manage platform-specific dependencies, optional components, and integration tests. |
| 07 | Module 06: Embedded Systems, Security, and Performance | Explore advanced configuration, cross-compilation, toolchain files, and specialized build requirements. |

The level of CMake complexity should match the concepts being taught in each module. Avoid introducing advanced build-system features before learners understand the underlying C concepts.

## Module 01: First Introduction to CMake

**Assessment project:** Unit Converter

CMake is introduced in Lesson 16 after learners understand:

- C source and header files.
- Functions and program organization.
- Command-line arguments.
- Input validation and error handling.
- Basic unit and integration testing.

### Initial Project Structure

The Unit Converter should use a simple project layout:

```text
unit-converter/
├── CMakeLists.txt
├── main.c
├── convert.c
├── convert.h
└── tests/
    └── test_convert.c
```

### Initial CMake Configuration

The first configuration should teach only the essential commands.

Learners will define:

- The minimum CMake version.
- The project name and language.
- The C language standard.
- The application executable.
- The test executable.
- Registered tests.

The initial configuration should use C17 and disable compiler extensions.

```cmake
cmake_minimum_required(VERSION 3.21)

project(UnitConverter LANGUAGES C)

set(CMAKE_C_STANDARD 17)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_C_EXTENSIONS OFF)

add_executable(converter
    main.c
    convert.c
)

include(CTest)

if(BUILD_TESTING)
    add_executable(test_convert
        tests/test_convert.c
        convert.c
    )

    target_include_directories(test_convert
        PRIVATE "${CMAKE_CURRENT_SOURCE_DIR}"
    )

    add_test(
        NAME conversion_functions
        COMMAND test_convert
    )
endif()
```

This configuration provides a foundation for understanding project configuration, executable targets, include directories, and test registration.

Compiler warning options and additional integration tests can be introduced alongside the corresponding exercises.

### Initial Build Workflow

Configure the project:

```bash
cmake -S . -B build -G Ninja \
  -DCMAKE_C_COMPILER=clang \
  -DCMAKE_BUILD_TYPE=Debug
```

Build the application:

```bash
cmake --build build
```

Run the tests:

```bash
ctest --test-dir build --output-on-failure
```

The commands should work from the project directory on all supported platforms when the appropriate compiler toolchain and build tools are installed and configured.

On Windows, ensure CMake selects the intended llvm-mingw compiler and target. A compiler executable name alone does not guarantee the correct target configuration.

## Module 02: Multiple Source Files and Project Components

**Assessment project:** File Processor

Learners will extend their CMake knowledge as projects introduce more source files and responsibilities.

Topics should include:

- Organizing source files into logical directories.
- Managing header search paths.
- Separating application and test targets.
- Reusing source code across targets.
- Introducing static libraries where appropriate.
- Understanding target dependencies.
- Managing compiler options at the target level.

Example project structure:

```text
file-processor/
├── CMakeLists.txt
├── src/
│   ├── main.c
│   ├── file_reader.c
│   └── file_writer.c
├── include/
│   ├── file_reader.h
│   └── file_writer.h
└── tests/
    ├── CMakeLists.txt
    └── test_file_processor.c
```

The project should demonstrate how CMake manages a growing application without requiring learners to manually maintain long compiler commands.

## Module 03: Libraries and Modular Design

**Assessment project:** Record Manager

Introduce reusable build targets and clearer separation between application code and reusable components.

Topics should include:

- `add_library()`
- `add_executable()`
- `target_link_libraries()`
- `target_include_directories()`
- `target_sources()`
- `PUBLIC`, `PRIVATE`, and `INTERFACE` usage requirements.
- Static libraries.
- Library dependencies.
- Target-based project organization.

Learners should understand that a CMake target represents a build component with its own sources, dependencies, and usage requirements.

Prefer target-based configuration over global build settings.

## Module 04: Data Structures and Algorithms

**Assessment project:** Search Index

Apply CMake to projects containing several reusable components.

Topics should include:

- Organizing multiple libraries.
- Separating implementation and test targets.
- Reusing shared components.
- Managing target dependencies.
- Adding multiple test executables.
- Organizing tests by component.
- Using CTest to run selected test groups.

The emphasis should be on maintainability and clear project boundaries rather than introducing unnecessary CMake complexity.

## Module 05: Concurrency, IPC, and Networking

**Assessment project:** Multithreaded Server

Introduce platform-aware build configuration when projects begin depending on operating-system facilities and external libraries.

Topics should include:

- Platform detection.
- Conditional configuration.
- Optional project components.
- Finding external packages.
- Linking system libraries.
- Managing platform-specific compiler and linker options.
- Integration testing.
- Configuring platform-dependent targets.

Examples should distinguish ISO C functionality from POSIX APIs, Windows APIs, and third-party libraries.

A portable CMake project does not make platform-specific application code portable automatically. The source code and its dependencies must also account for platform differences.

## Module 06: Embedded Systems, Security, and Performance

**Assessment project:** Capstone

Explore advanced CMake capabilities when they provide practical value.

Potential topics include:

- Toolchain files.
- Cross-compilation.
- Embedded target configuration.
- Build types and configuration-specific options.
- Compiler and linker flags.
- Sanitizer integration.
- Static analysis integration.
- Reproducible builds.
- Optional dependencies and feature configuration.
- Installation and packaging.
- Build optimization.

Cross-compilation examples should explain the target architecture, compiler, system environment, and relevant toolchain configuration.

Advanced topics should be introduced through practical project requirements rather than as an isolated list of CMake commands.

## Configuration Standards

All course projects using CMake should follow consistent configuration practices.

### Language Standard

Use C17 as the default teaching baseline for Modules 01–04.

```cmake
set(CMAKE_C_STANDARD 17)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_C_EXTENSIONS OFF)
```

C23 should be introduced progressively when relevant to the lesson.

Projects that use C23 must explicitly request the required standard and document compiler support.

For example:

```cmake
set(CMAKE_C_STANDARD 23)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_C_EXTENSIONS OFF)
```

CMake configuration does not guarantee that the selected compiler implements every feature of the requested language standard.

### Compiler Warnings

Enable appropriate compiler warnings for course projects.

Prefer target-specific settings:

```cmake
if(CMAKE_C_COMPILER_ID MATCHES "Clang|GNU")
    target_compile_options(converter
        PRIVATE
            -Wall
            -Wextra
            -Wpedantic
    )
endif()
```

Avoid assuming that every compiler accepts Clang or GCC command-line options. Use compiler-specific configuration when supporting additional toolchains.

Warnings should be reviewed and resolved where appropriate. Do not suppress diagnostics without a documented reason.

### Build Types

Use explicit build configurations when appropriate.

The initial course exercises should introduce:

- `Debug` for development and debugging.
- `Release` for optimized builds.

For single-configuration generators such as Ninja, select the build type during configuration:

```bash
cmake -S . -B build -G Ninja \
  -DCMAKE_BUILD_TYPE=Debug
```

For a release build, use:

```bash
cmake -S . -B build -G Ninja \
  -DCMAKE_BUILD_TYPE=Release
```

Multi-configuration generators may select the configuration during the build instead.

## Project Directory Conventions

Each practical project should own its CMake configuration.

The course repository contains learning materials and multiple independent projects. It should not require one root-level `CMakeLists.txt` to build every project.

Recommended project layout:

```text
project-name/
├── CMakeLists.txt
├── CMakePresets.json       # Introduce when project complexity justifies it
├── include/
├── src/
├── tests/
├── docs/
└── README.md
```

Not every project needs every directory or file. Use the structure that matches the project's actual requirements.

Keep generated build files outside source directories.

Use `build/` as the default local build directory and exclude generated files from version control.

## Testing Strategy

CTest should be introduced alongside CMake rather than treated as a separate build system.

Projects should progressively include:

| Test Category | Purpose |
| --- | --- |
| Unit tests | Verify individual functions and components. |
| Integration tests | Verify that multiple components work together. |
| Application tests | Verify command-line behavior and expected output. |
| Boundary tests | Verify behavior at important input limits. |
| Error tests | Verify invalid input and failure handling. |
| Platform tests | Verify behavior on declared supported platforms. |

Use descriptive test names and keep tests independent where possible.

A successful CTest run means registered tests passed. It does not prove that every possible behavior has been verified.

## Build and Configuration Commands

Teach a consistent set of commands throughout the course.

| Command | Purpose |
| --- | --- |
| `cmake -S . -B build` | Configure a project. |
| `cmake -S . -B build -G Ninja` | Configure using Ninja. |
| `cmake --build build` | Build the project. |
| `cmake --build build --clean-first` | Clean and rebuild the project. |
| `ctest --test-dir build` | Run registered tests. |
| `ctest --test-dir build --output-on-failure` | Display output for failed tests. |
| `ctest --test-dir build -R pattern` | Run tests matching a name pattern. |
| `ctest --test-dir build -V` | Display verbose test output. |

Use a fresh build directory when changing compilers, generators, or other configuration settings that are cached by CMake.

## Cross-Platform Requirements

CMake configurations should support the declared project platforms:

- Linux with Clang.
- macOS with Apple Clang.
- Windows with llvm-mingw.

Each project must document:

- Supported operating systems.
- Required compiler and version.
- Required CMake version.
- Required build generator.
- External dependencies.
- Platform-specific limitations.
- Build and test commands.

Do not assume that a project builds on every platform merely because its CMake configuration is valid.

Portability must be verified through actual builds and tests on the declared platforms.

## Continuous Integration

Continuous integration should be introduced after learners understand local configuration, building, and testing.

The planned verification workflow should:

1. Check out the project source.
2. Install or select the required compiler and build tools.
3. Configure the project.
4. Build all required targets.
5. Run registered tests.
6. Report build and test failures.

As the course develops, CI should verify projects on the supported operating systems where practical.

CI should use the same documented build and test commands taught in the lessons. Avoid maintaining a separate build process solely for automation.

## Engineering Rules

All CMake-based course projects should follow these rules:

- Keep CMake configuration inside the relevant project.
- Use C17 as the primary baseline in Modules 01–04.
- Introduce C23 features progressively and document their requirements.
- Use CMake 3.21 or newer.
- Prefer Ninja as the default generator.
- Use target-based configuration.
- Avoid unnecessary global compiler and linker settings.
- Enable appropriate compiler warnings.
- Keep generated build files outside source directories.
- Register automated tests with CTest.
- Use descriptive target and test names.
- Document external dependencies and platform requirements.
- Verify builds and tests on declared supported platforms.
- Avoid adding CMake abstractions that do not solve a real project requirement.

## Implementation Roadmap

| Stage | Deliverable | Completion Criteria |
| --- | --- | --- |
| 01 | Unit Converter CMake configuration | Application and unit tests build successfully. |
| 02 | Unit Converter CTest integration | Registered unit and integration tests pass. |
| 03 | File Processor build configuration | Multiple source files and test targets are organized correctly. |
| 04 | Record Manager build configuration | Reusable library targets and application dependencies work correctly. |
| 05 | Search Index build configuration | Multiple components and test groups build and run successfully. |
| 06 | Multithreaded Server build configuration | Platform-specific dependencies and integration tests are handled correctly. |
| 07 | Capstone build configuration | Advanced configuration and specialized build requirements are documented and verified. |
| 08 | CI integration | Automated builds and tests run on the declared supported platforms. |

A stage is complete when its project configuration is documented, builds successfully, and passes its required tests.

## Final Direction

CMake should grow with the course.

Learners should first understand how C source files become executable programs. They should then learn how CMake organizes that process, how Ninja executes builds, and how CTest verifies application behavior.

The course should prioritize practical understanding over memorizing CMake commands.

The guiding principle is:

> Understand the build process. Automate it with CMake. Verify it with tests. Keep it portable.
