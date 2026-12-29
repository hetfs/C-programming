# Best Practices

This directory contains engineering guidelines for writing reliable,
readable, maintainable, secure, and portable C programs. These practices
apply throughout the course, from introductory exercises to larger
assessment projects.

The guides complement the C language standards and technical lessons.
They distinguish between requirements defined by the C standard,
recommended engineering practices, and conventions adopted by the course.

## Guides

Use the following guides as reference material throughout the course.

| # | Guide | Main concepts |
| --- | --- | --- |
| 01 | [C Language Standards](c-language-standards.md) | ISO C standards, C17 baseline, C23, compiler support, and language extensions |
| 02 | [Coding Style](coding-style.md) | Naming conventions, formatting, comments, documentation, and ClangFormat |
| 03 | [Secure Coding](secure-coding.md) | Input validation, bounds checking, memory safety, error handling, and undefined behavior |
| 04 | [Sanitizer Support and Usage](sanitizers.md) | AddressSanitizer, UndefinedBehaviorSanitizer, compiler support, and troubleshooting |
| 05 | [Testing](testing.md) | Test design, boundary cases, unit testing, integration testing, coverage, and CTest |
| 06 | [Portability](portability.md) | Standard compliance, compiler differences, platform assumptions, and portable code |
| 07 | [Build System](build-system.md) | CMake, Ninja, build targets, compiler options, cross-platform builds, and automated testing |
| 08 | [Third-Party Libraries and Frameworks](third-party-libraries-and-frameworks.md) | Library selection, linking, dependency management, licensing, security, and integration |

## Applying These Practices

These guides are reference material. You do not need to master every
topic before writing your first C program. Apply each practice as it
becomes relevant to the concepts and projects being studied.

A practical approach is to:

1. Learn the programming concept.
2. Understand the related engineering practice.
3. Apply the practice in examples and exercises.
4. Review the implementation.
5. Improve the solution as your knowledge develops.

Some practices become more important as programs grow. For example,
memory ownership and resource cleanup receive greater attention when
studying pointers, dynamic memory, and file handling. Build-system
practices become more relevant when projects introduce multiple source
files, libraries, and automated tests.

Use the guides together where their subjects overlap:

- **C Language Standards and Portability:** Language-standard compliance
  and compiler behavior influence how portable programs are written.
- **Secure Coding and Sanitizers:** Defensive programming and runtime
  analysis help identify memory errors and unsafe operations.
- **Testing and Build System:** Automated builds and test execution help
  verify program behavior consistently.
- **Build System and Third-Party Dependencies:** Dependency discovery,
  linking, and configuration are important when projects introduce
  external libraries.
- **Coding Style and Secure Coding:** Readable, consistent code makes
  implementation review and defect detection easier.

## Scope and Maintenance

These guidelines are maintained alongside the course and may evolve as
the curriculum develops.

When a guideline changes, related lessons, examples, exercises, and
assessment requirements should remain consistent with the updated
guidance.

The objective is to develop sound engineering habits while learning C:
write code that is clear, correct, secure, maintainable, and portable.
