# Best Practices

This directory contains engineering guidelines for writing reliable, readable, maintainable, secure, and portable C programs. These guidelines apply throughout the course, from introductory exercises to larger assessment projects.

The guides complement the C language standards and the technical lessons. They distinguish between requirements defined by the C standard, recommended engineering practices, and conventions adopted by the course.

## Guides

### C Language Standards

File: [c-language-standards.md](./c-language-standards.md)

Explains the course's approach to C language standards and the gradual introduction of modern C features:

- ISO C standards and their evolution
- C17 as the primary teaching baseline for Modules 01–04
- Progressive introduction of C23
- Compiler support and language-standard options
- Distinguishing standard C from platform-specific extensions

### Coding Style

File: [coding-style.md](./coding-style.md)

Defines conventions for writing consistent, readable, and maintainable C code:

- Naming conventions
- Indentation and formatting
- Comments and documentation
- Functions and code organization
- Consistent use of ClangFormat

### Secure Coding

File: [secure-coding.md](./secure-coding.md)

Covers practices for preventing common programming errors and reducing security risks:

- Input validation
- Bounds checking
- Safe memory usage
- Error handling
- Defensive programming
- Avoiding undefined behavior

### Sanitizer Support and Usage

File: [sanitizers.md](./sanitizers.md)

Explains how to use runtime sanitizers and verify support across the course's development platforms:

- AddressSanitizer and UndefinedBehaviorSanitizer
- Compiler and runtime requirements
- Linux, macOS, and Windows support considerations
- Direct Clang commands
- CMake integration
- Sanitizer reports, limitations, and troubleshooting

### Testing

File: [testing.md](./testing.md)

Describes how to verify program behavior and identify defects:

- Test design
- Normal, boundary, and invalid inputs
- Unit and integration testing
- Test coverage
- Automated testing with CTest
- Verification and debugging

### Portability

File: [portability.md](./portability.md)

Provides guidance for writing C programs that build and behave consistently across supported platforms:

- C standard compliance
- Portable language features
- Platform-dependent behavior
- Compiler differences
- Cross-platform development
- Avoiding unnecessary dependencies

### Build System

File: [build-system.md](./build-system.md)

Defines how CMake, Ninja, and CTest are introduced and used throughout the course:

- CMake project configuration
- Build targets and dependencies
- Compiler options and language standards
- Ninja build execution
- Automated testing with CTest
- Cross-platform build configuration
- Build organization and continuous integration

## Applying These Practices

These guides are reference material. Learners do not need to master every topic before writing their first C program. Apply each practice as it becomes relevant to the concepts and projects being studied.

A practical approach is to:

1. Learn the programming concept.
2. Understand the related engineering practice.
3. Apply the practice in examples and exercises.
4. Review the implementation.
5. Improve the solution as your knowledge develops.

Some practices become more important as programs grow. For example, memory ownership and resource cleanup receive greater attention when studying pointers, dynamic memory, and file handling. Similarly, build-system practices become more relevant as projects introduce multiple source files, libraries, and automated tests.

Use the guides together where their subjects overlap. For example, portability and language-standard compliance influence compiler configuration, while secure coding, sanitizers, and testing work together to improve program reliability.

## Scope and Maintenance

These guidelines are maintained alongside the course and may evolve as the curriculum develops.

When a guideline changes, related lessons, examples, exercises, and assessment requirements should remain consistent with the updated guidance.

The objective is to develop sound engineering habits while learning C: write code that is clear, correct, secure, maintainable, and portable.
