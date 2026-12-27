# Cross-platform C programming

A project-based path for learning portable C17 on Linux, macOS and Windows.

## Toolchain

| Tool                | Purpose         |
| ------------------- | --------------- |
| Clang               | C17 compiler    |
| CMake 3.21 or later | Build           |
| CTest               | Tests           |
| Ninja               | Build execution |

| Platform | Clang distribution                                                             |
| -------- | ------------------------------------------------------------------------------ |
| Linux    | Distribution packages, plus C development headers                              |
| macOS    | Apple Clang from Xcode Command Line Tools                                      |
| Windows  | [llvm-mingw](https://github.com/mstorsjo/llvm-mingw) (no Visual Studio needed) |

## Build and test

Available once the CMake files are added. Run from the project root:

    cmake -B build -G Ninja -DCMAKE_C_COMPILER=clang -DCMAKE_BUILD_TYPE=Debug
    cmake --build build
    ctest --test-dir build --output-on-failure

## Modules

| #  | Level        | Module                                        | Status      |
| -- | ------------ | --------------------------------------------- | ----------- |
| 01 | Beginner     | C fundamentals and program structure          | In progress |
| 02 | Beginner     | Arrays, pointers, strings, file I/O, debugging | Planned     |
| 03 | Intermediate | Preprocessor, structs, unions, modularity     | Planned     |
| 04 | Intermediate | Data structures, algorithms, optimization     | Planned     |
| 05 | Advanced     | Processes, threads, IPC, networking           | Planned     |
| 06 | Advanced     | Embedded, security, performance               | Planned     |

See the [course menu](courseMenu.md) for the curriculum.

## Projects

| Level        | Examples                                              |
| ------------ | ----------------------------------------------------- |
| Beginner     | Calculator, unit converter, number guessing game      |
| Intermediate | Database engine, encryption utility, file processor   |
| Advanced     | Multithreaded server, compiler, Linux kernel module   |

## Module contract

| File          | Responsibility                     |
| ------------- | ---------------------------------- |
| `README.md`   | Objectives, concepts and exercises |
| `main.c`      | Entry point and user interaction   |
| Other `.c`    | Application logic                  |
| `.h`          | Public interfaces                  |
| `test_*.c`    | Tests for application logic        |

## Requirements

- Modules 01–04 use ISO C17 without compiler extensions.
- Platform-specific code is isolated and documented.
- Inputs are validated, errors handled and resources released.
- Reusable logic has tests.
- Changes pass tests on all three platforms with no compiler warnings.
- External dependencies are documented and justified.

## Planned

- CMake build and CTest setup
- CI for Linux, macOS and Windows
- Static analysis and formatting

## Unresolved

- Portability of modules 05 and 06
  
