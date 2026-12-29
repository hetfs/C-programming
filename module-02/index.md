# Module 02

*Memory, strings, files and debugging*

Manage memory and file errors safely in portable C17.

**Status:** In progress

## Prerequisites

Complete [Module 01](../module-01/index.md), including its unit converter assessment.

## Lessons

| #  | Lesson | Main concepts |
| -- | ------ | ------------- |
| 01 | [Pointers and addresses](01-pointers.md) | Dereferencing, null pointers, output parameters, `const` |
| 02 | [Arrays and bounds](02-arrays.md) | Indexing, iteration, bounds checks |
| 03 | [Pointers and arrays](03-pointers-and-arrays.md) | Conversion, pointer arithmetic, array parameters |
| 04 | [C strings](04-strings.md) | Null terminator, comparing, copying, line input |
| 05 | [Object lifetime](05-object-lifetime.md) | Storage duration, dangling pointers |
| 06 | [Dynamic memory](06-dynamic-memory.md) | `malloc`, `calloc`, `realloc`, `free` |
| 07 | [Memory management and ownership](07-memory-management.md) | Ownership, cleanup, memory errors |
| 08 | [Debugging](08-debugging.md) | LLDB breakpoints, stepping, inspection |
| 09 | [Memory debugging and sanitizers](09-memory-debugging.md) | Reading sanitizer reports |
| 10 | [File handling](10-file-handling.md) | Streams, text and binary files |
| 11 | [File processing and errors](11-file-processing.md) | Record validation, block I/O |
| 12 | [File Processor project](12-file-processor.md) | Module assessment |

## Assessment

Build the [File Processor](12-file-processor.md), which validates student records and reports summary statistics. The module is complete when the project meets its requirements and the [course assessment criteria](../README.md#assessment-and-completion). Completing the lessons alone does not establish competency.

## Tools

Clang, CMake, Ninja, CTest, LLDB and sanitizers. See the [build system guide](../best-practices/build-system.md) and [sanitizer guide](../best-practices/sanitizers.md). Sanitizer support varies by platform.

## Standards

- Use ISO C17 without compiler extensions. Label any C23 material and its compiler requirements.
- Follow the [coding style](../best-practices/coding-style.md) and [secure coding guide](../best-practices/secure-coding.md).
- Check results of allocations and file operations, and document ownership.
