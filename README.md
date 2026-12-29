<div align="center">

# Cross-platform C Programming

**An HETFS technical education programme**

</div>

Learn portable C programming from fundamentals to systems programming through practical projects and competency-based assessment.

Beginners are welcome. Engineering competence is the destination. See the [course goal](course-goal.md) for intended competencies.

## Prerequisites

No C experience is required. Basic command-line and Git knowledge is recommended. Each module builds on the previous one.

## Curriculum

| Module | Topic | Lessons | Assessment project |
| ------ | ----- | ------- | ------------------ |
| 00 | [History of C](module-00/index.md) (introductory) | Available | None |
| 01 | [C fundamentals](module-01/index.md) | Available | Unit converter: in progress |
| 02 | [Memory, strings, files and debugging](module-02/index.md) | In progress | File processor: planned |
| 03 | Structures and modular design | Planned | Planned |
| 04 | Data structures and algorithms | Planned | Planned |
| 05 | Concurrency, IPC and networking | Planned | Planned |
| 06 | Embedded systems, security and performance | Planned | Capstone: planned |

## Development environment

| Platform | Toolchain |
| -------- | --------- |
| Linux | Clang with C development headers and libraries |
| macOS | Apple Clang (Xcode Command Line Tools) |
| Windows | [llvm-mingw](https://github.com/mstorsjo/llvm-mingw), with its `bin` folder on `PATH` |

Projects also use CMake 3.21 or later, Ninja and CTest. You don't need them at the start: [Module 01, lesson 16](module-01/16-testing.md) introduces them. Any editor, terminal and shell will do.

## Build and test

Each project has its own `CMakeLists.txt` in its project folder. After creating it, run from that folder:

```bash
cmake -S . -B build -G Ninja -DCMAKE_C_COMPILER=clang -DCMAKE_BUILD_TYPE=Debug
cmake --build build
ctest --test-dir build --output-on-failure
```

On Windows, confirm that `clang` is the llvm-mingw compiler. CTest runs only registered tests. See the [build system guide](best-practices/build-system.md).

## Standards

- C17 without compiler extensions is the baseline for Modules 01–04.
- C23 is introduced progressively, and examples that need it say so. See [C language standards](best-practices/c-language-standards.md).
- Projects follow the [best practices](best-practices/README.md).

## Assessment and completion

A module is complete when its materials are documented and its project meets every criterion:

| Criterion | Evidence |
| --------- | -------- |
| Correctness | Requirements met and expected results produced |
| Testing | Normal, boundary, invalid and failure cases covered |
| Memory safety | No known unresolved defects; verification tools used where supported |
| Code quality | Readable, modular and free of compiler warnings |
| Portability | Builds and passes tests on every declared platform |
| Documentation | Build, usage, design, dependencies and limitations |
| Understanding | Learner explains the design and the defects found and fixed |

The course is complete when all six core modules, including the capstone, meet these criteria. Completing lessons alone does not establish competency.

## Platform support

Modules 01–04 target Linux, macOS and Windows. Support counts as verified only after builds and tests pass. Platforms for Modules 05–06 will be defined with their projects.

## Resources

- [Best practices](best-practices/README.md)
- [Third-party libraries and frameworks](docs/third-party-libraries-and-frameworks.md)
- [Advanced C reference](advanced-c-reference/index.md): systems programming and engineering topics that supplement the core modules

## Unresolved

- Who reviews and approves learner assessments
- Platform support for Modules 05–06
- Capstone scope
- Continuous integration for projects

## License

[GNU General Public License v3.0](LICENSE)
