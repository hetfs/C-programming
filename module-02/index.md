# Memory, Strings, Files, and Debugging

Manage memory and file errors safely in portable C17.

**Status:** Planned

## Prerequisites

Complete Module 01, including its Unit Converter assessment.

You should understand C fundamentals, functions, header and source files, command-line arguments, input validation, and automated testing.

## Learning Outcomes

By the end of this module, you should be able to:

- Use pointers, arrays, and strings within their bounds.
- Explain storage duration and object lifetime.
- Allocate, own, and release dynamic memory.
- Detect memory errors using sanitizers.
- Debug C programs with LLDB.
- Read and process files while handling errors safely.

## Lessons

| # | Lesson |
|---|---|
| 01 | [Pointers and Addresses](01-pointers.md) |
| 02 | [Arrays and Bounds](02-arrays.md) |
| 03 | [Pointers and Arrays](03-pointers-and-arrays.md) |
| 04 | [C Strings](04-strings.md) |
| 05 | [Object Lifetime](05-object-lifetime.md) |
| 06 | [Dynamic Memory](06-dynamic-memory.md) |
| 07 | [Memory Management and Ownership](07-memory-management.md) |
| 08 | [Debugging](08-debugging.md) |
| 09 | [Memory Debugging and Sanitizers](09-memory-debugging.md) |
| 10 | [File Handling](10-file-handling.md) |
| 11 | [File Processing and Errors](11-file-processing.md) |
| 12 | [File Processor Project](12-file-processor.md) |

## Development Tools

This module builds on the Clang, CMake, Ninja, and CTest toolchain introduced in Module 01.

- **LLDB:** Used for interactive debugging. Lesson 08 covers installation, verification, breakpoints, stepping through code, and inspecting program state. Linux installation instructions include the `lldb` package.
- **AddressSanitizer:** Introduced in Lesson 01 to detect many memory access errors.
- **UndefinedBehaviorSanitizer:** Introduced in Lesson 01 to detect selected forms of undefined behavior.

Sanitizer compiler and runtime requirements differ across toolchains. Consult the [Sanitizer Support and Usage guide](../best-practices/sanitizers.md) for platform support, compiler commands, CMake integration, and troubleshooting.

## Assessment

Build the [File Processor project](12-file-processor.md). It must satisfy the [course assessment criteria](../README.md#assessment-and-completion).

## Standards

- Use ISO C17 and the standard library as the primary baseline.
- Introduce C23 features only in short, clearly identified notes where relevant.
- Follow the [C coding style](../best-practices/coding-style.md).
- Apply the [secure coding and defensive programming guide](../best-practices/secure-coding.md).
- Follow the [build-system guidelines](../best-practices/build-system.md).
