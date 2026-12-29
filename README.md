<div align="center">

![HETFS Cross-platform C Programming](assets/c-programming-banner.png)

</div>

<div align="center">

# Cross-platform C Programming

**An HETFS technical education programme**

</div>

Learn portable C programming from fundamentals to systems programming through practical projects and competency-based assessment.

Beginners are welcome. Engineering competence is the destination. See the [course goal](course-goal.md) for the intended competencies and learning outcomes.

## Prerequisites

No previous C programming experience is required. Basic command-line and Git knowledge is recommended. The curriculum introduces programming concepts from first principles and builds on them progressively.

## Curriculum

The curriculum begins with an introductory unit, followed by six core modules. Each core module combines lessons with a practical assessment project.

| Module | Topic | Lessons | Assessment project | Status |
| ------ | ----- | ------- | ------------------ | ------ |
| 00 | [History of C](module-00/index.md) | 6 | None | Available (introductory) |
| 01 | [C fundamentals](module-01/index.md) | 16 | Unit Converter | In progress |
| 02 | [Memory, strings, files and debugging](module-02/index.md) | 12 | File Processor | In progress |
| 03 | [Structures and modular design](module-03/index.md) | 9 | Record Manager | In progress |
| 04 | Data structures and algorithms | Planned | Planned | Planned |
| 05 | Concurrency, IPC and networking | Planned | Planned | Planned |
| 06 | Embedded systems, security and performance | Planned | Capstone | Planned |

Module 00 provides historical and conceptual context. It is introductory and is not counted among the six assessed core modules.

## Development Environment

The course targets the following C toolchains:

| Platform | Toolchain |
| -------- | --------- |
| Linux | Clang with the required C development headers and libraries |
| macOS | Apple Clang (Xcode Command Line Tools) |
| Windows | [llvm-mingw](https://github.com/mstorsjo/llvm-mingw), with its `bin` directory on `PATH` |

Projects progressively introduce CMake 3.21 or later, Ninja and CTest. These tools are not required for the first lessons. [Module 01, lesson 16](module-01/16-testing.md) introduces the build and testing workflow.

You can use any editor, terminal and shell that support your development environment.

## Build and Test

Projects that provide a `CMakeLists.txt` can use CMake to configure the build, Ninja to execute it and CTest to run registered tests.

Run the following commands from the project directory:

```bash
cmake -S . -B build -G Ninja -DCMAKE_C_COMPILER=clang -DCMAKE_BUILD_TYPE=Debug
cmake --build build
ctest --test-dir build --output-on-failure
```

Use a compiler appropriate for your platform. On Windows, confirm that `clang` resolves to the llvm-mingw toolchain. CTest runs only tests registered by the project; a successful CTest run does not establish that unregistered functionality has been tested.

See the [build system guide](best-practices/build-system.md) for project configuration and testing practices.

## C Language Standards

- ISO C17 without compiler extensions is the baseline for Modules 01–04.
- C23 features are introduced progressively. Lessons and examples identify features that require C23 or specific compiler support.
- Platform APIs and compiler extensions must be identified rather than presented as standard C.

See the [C language standards guide](best-practices/c-language-standards.md) for the course's standards policy.

## Assessment and Completion

Each core module includes a practical project. A module is complete when its learning materials are available and its assessment project meets the applicable criteria.

| Criterion | Evidence |
| --------- | -------- |
| Correctness | Requirements are met and expected results are produced. |
| Testing | Normal, boundary, invalid and failure cases are covered. |
| Memory safety | No known unresolved defects; appropriate verification tools are used where supported. |
| Code quality | Code is readable, modular and free of compiler warnings. |
| Portability | The project builds and passes tests on every platform for which support is claimed. |
| Documentation | Build instructions, usage, design, dependencies and limitations are documented. |
| Understanding | The learner can explain the design and the defects found and fixed. |

Completing lessons alone does not establish competency. Learners must demonstrate their understanding through working projects and explain the engineering decisions behind their implementations.

The course is complete when all six core modules, including the capstone, meet these criteria.

## Platform Support

Linux, macOS and Windows are the intended target platforms for Modules 01–04. This defines the course's platform scope; it does not mean that every module has already been verified on every platform.

Platform support is considered verified only after the relevant project builds and its tests pass on the declared platform. Support requirements for Modules 05–06 will be defined as those modules and their projects are developed.

## Resources

- [Course goal and engineering competencies](course-goal.md)
- [Best practices](best-practices/README.md)
- [C language standards](best-practices/c-language-standards.md)
- [Build system guide](best-practices/build-system.md)
- [Third-party libraries and frameworks](best-practices/third-party-libraries-and-frameworks.md)
- [Advanced C reference](advanced-c-reference/index.md): supplementary systems programming and engineering topics. This reference is currently an outline.

## Open Course Decisions

The following items remain to be defined or implemented:

- Assessment review and approval process.
- Platform support requirements for Modules 05–06.
- Capstone scope and requirements.
- Continuous integration for project builds and tests.

## License

[GNU General Public License v3.0](LICENSE)
