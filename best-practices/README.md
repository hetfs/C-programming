# Best Practices

This directory contains engineering guidelines for writing reliable, readable, maintainable, secure, and portable C programs. They apply throughout the course, from introductory exercises to larger assessment projects.

These guidelines complement the C language standard. They distinguish between language requirements, recommended programming practices, and project conventions.

## Guides

### Coding Style

File: [coding-style.md](./coding-style.md)

Guidelines for consistent, readable C code:

- Naming conventions
- Indentation and formatting
- Comments and documentation
- Functions and code organization
- Consistent use of ClangFormat

### Secure Coding

File: [secure-coding.md](./secure-coding.md)

Principles for preventing common errors and reducing security risks:

- Input validation
- Bounds checking
- Safe memory usage
- Error handling
- Defensive programming
- Avoiding undefined behavior

### Testing

File: [testing.md](./testing.md)

Guidelines for verifying program behavior and identifying defects:

- Test design
- Normal, boundary, and invalid inputs
- Unit and integration testing
- Test coverage
- Automated testing with CTest
- Verification and debugging

### Portability

File: [portability.md](./portability.md)

Guidelines for writing C programs that work consistently across supported platforms:

- C standard compliance
- Portable language features
- Platform-dependent behavior
- Compiler differences
- Cross-platform build practices
- Avoiding unnecessary dependencies

## Applying These Practices

These guides are reference material, not a requirement to master every topic before writing a first C program. Apply each practice as it becomes relevant:

1. Learn the concept.
2. Understand the associated engineering practice.
3. Apply it in examples and exercises.
4. Review the result.
5. Improve the implementation as your knowledge develops.

Some practices become more important as programs grow. For example, memory ownership and resource cleanup receive greater attention when studying pointers, dynamic memory, and file handling.

## Scope and Maintenance

These guidelines are maintained alongside the course and may evolve as the curriculum develops.

When a practice changes, examples, exercises, and assessment requirements should remain consistent with the updated guidance.

The objective is simple: develop good engineering habits while learning to program in C.
