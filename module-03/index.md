# Structures and modular design

Model related data, organize code into reusable components and design maintainable multi-file C programs.

**Status:** In progress

## Prerequisites

Complete [Module 02](../module-02/index.md), including the [File Processor project](../module-02/12-file-processor.md).

## Lessons

| #  | Lesson | Main concepts |
| -- | ------ | ------------- |
| 01 | [Structures](01-structures.md) | Members, initialization, assignment, functions |
| 02 | [Structure arrays and nested structures](02-structure-arrays.md) | Record collections, nesting, allocation |
| 03 | [Enumerations and typedef](03-enums-and-typedef.md) | Named constants, validation, type aliases |
| 04 | [Unions](04-unions.md) | Shared storage, tagged unions |
| 05 | [Preprocessor and macros](05-preprocessor.md) | Macros, conditional compilation |
| 06 | [Modular design](06-modular-design.md) | Interfaces, private details, dependencies |
| 07 | [Opaque types](07-opaque-types.md) | Incomplete types, encapsulation, ownership |
| 08 | [Libraries and CMake targets](08-libraries.md) | Static libraries, visibility, CTest |
| 09 | [Record Manager project](09-record-manager.md) | Module assessment |

## Assessment

Build the [Record Manager](09-record-manager.md). The module is complete when the project meets its requirements and the [course assessment criteria](../README.md#assessment-and-completion). Completing the lessons alone does not establish competency.

## Tools

Clang, CMake, Ninja, CTest, LLDB and sanitizers. See the [build system guide](../best-practices/build-system.md) and [sanitizer guide](../best-practices/sanitizers.md).

## Standards

- Use ISO C17 without compiler extensions. Label any C23 material and its compiler requirements.
- Follow the [coding style](../best-practices/coding-style.md) and [secure coding guide](../best-practices/secure-coding.md).
- Document ownership and lifetime across module boundaries.
