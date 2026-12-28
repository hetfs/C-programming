
# C Language Standards

The C programming language evolves through revisions of the ISO C standard. Each revision introduces changes, improvements, and new capabilities while maintaining the language's established foundations.

This guide defines how the course teaches and adopts C language standards. **C17 is the primary teaching baseline**, while **C23 is introduced progressively** throughout the curriculum.

The objective is to give learners a strong foundation in portable C programming while preparing them to understand and use modern C features.

## 1. Primary Language Standard

The course uses **ISO C17** as its primary teaching baseline for foundational lessons and portable examples.

C17 provides an established foundation for learning:

- Variables, data types, and operators.
- Control flow and functions.
- Pointers and memory management.
- Structures and other user-defined types.
- Strings and file operations.
- Data structures and algorithms.
- Modular programming and application development.

Foundational examples and exercises should use C17 unless a lesson explicitly identifies a different language requirement.

Compile C17 programs using:

```bash
clang -std=c17 -Wall -Wextra -Wpedantic main.c -o program
```

The `-std=c17` option selects the C17 language standard. The warning options help identify potential problems and encourage standards-conscious programming.

Use standard language modes rather than compiler-specific extensions where practical. This helps learners develop portable programming habits.

## 2. Progressive Introduction of C23

C23 should be integrated into the existing curriculum rather than taught as a separate language track or used to replace C17 as the primary teaching baseline.

Introduce C23 features when learners have enough knowledge to understand their purpose, behavior, and practical benefits.

This approach allows learners to:

- Develop a thorough understanding of established C fundamentals.
- Recognize how the language has evolved.
- Understand improvements introduced by newer standards.
- Compare established techniques with modern alternatives.
- Apply newer features when their development environments support them.

Clearly identify C23 examples so learners can distinguish them from C17-compatible examples.

## 3. C23 Placement Throughout the Curriculum

C23 coverage should expand progressively across the six core modules.

| Module | C23 Coverage |
| --- | --- |
| **Module 00: Introduction and History** | Explain the evolution of C standards, including C17 and C23, and their significance in the development of the language. |
| **Module 01: C Fundamentals** | Use C17 for foundational lessons and exercises. Briefly introduce C23 to explain that the language continues to evolve without requiring learners to use newer features. |
| **Module 02: Memory, Strings, Files, and Debugging** | Introduce relevant C23 language and library improvements when teaching their corresponding topics. |
| **Module 03: Structures and Modular Design** | Explore applicable C23 improvements to declarations, types, and programming constructs. |
| **Module 04: Data Structures and Algorithms** | Apply suitable modern C features where they improve code clarity, correctness, or maintainability. |
| **Module 05: Concurrency, IPC, and Networking** | Discuss relevant modern C capabilities while distinguishing standard C features from operating-system and POSIX facilities. |
| **Module 06: Embedded Systems, Security, and Performance** | Explore C23 in greater depth, including relevant implications for embedded development, safety, and performance. |

This table establishes the intended progression. It does not require C23 features to appear in every module. Introduce a feature only when it supports the learning objectives and can be explained accurately.

## 4. Standards and Compiler Selection

Examples must identify the language standard they require.

### C17 Examples

Use the C17 compiler option for foundational examples:

```bash
clang -std=c17 -Wall -Wextra -Wpedantic main.c -o program
```

### C23 Examples

Use the C23 compiler option when demonstrating features introduced by C23:

```bash
clang -std=c23 -Wall -Wextra -Wpedantic main.c -o program
```

Compiler support varies by implementation and version. Selecting `-std=c23` requests C23 language conformance, but it does not guarantee that every C23 feature is fully implemented.

Before introducing a C23 feature:

1. Identify the feature and the standard revision that introduced it.
2. Check the compiler versions available on supported platforms.
3. Verify that the feature works with the selected compiler versions.
4. Document relevant implementation limitations.
5. Provide a C17 alternative when appropriate.

Older compiler versions may use an earlier development option, such as `-std=c2x`. This option does not guarantee complete C23 support.

Compiler support must be verified for the specific feature being taught, not inferred from the availability of a standard-selection option.

## 5. Requirements for C23 Examples

Every example that requires C23 should follow these guidelines:

- **Standard identification:** Clearly state that the example requires C23.
- **Feature explanation:** Explain what the feature does and why it is useful.
- **Compiler requirements:** Identify the compiler support needed to build the example.
- **Portability:** Explain relevant implementation and platform limitations.
- **Alternative approach:** Provide a C17-compatible implementation when it helps learners understand the difference.
- **Testing:** Verify that examples compile and behave as documented.

Do not introduce a C23 feature simply because it is available. It should have a clear educational or practical purpose.

## 6. Relationship Between C Standards and Platform APIs

The ISO C standard and operating-system interfaces serve different purposes.

ISO C defines the C language and its standard library. It does not provide every capability required for systems programming.

For example:

- **POSIX** defines standardized interfaces for operating systems that implement the relevant POSIX specifications.
- **Windows APIs** provide operating-system functionality specific to Windows.
- **Third-party libraries** provide additional functionality beyond the ISO C standard library.

A feature provided by POSIX, Windows, or a third-party library must not be presented as an ISO C or C23 feature.

Lessons should identify these distinctions whenever they are relevant.

## 7. Standards Compliance and Portability

All course examples should distinguish between the following categories:

- **Standard C:** Features defined by the selected ISO C standard.
- **Compiler extensions:** Additional functionality provided by a compiler beyond the selected language standard.
- **Operating-system interfaces:** APIs provided by an operating system.
- **External libraries:** Functionality provided by third-party dependencies.

Prefer standard C facilities when they satisfy the requirements of an example.

When a feature depends on a particular compiler, platform, or external library, document that dependency.

See [C Portability](portability.md) for additional guidance on writing portable programs across supported platforms.

## 8. Course Engineering Rules

The following rules govern the use of C language standards throughout the course:

- Use C17 as the primary teaching baseline.
- Teach foundational concepts using portable, standards-compliant C.
- Introduce C23 progressively across the existing curriculum.
- Do not create a separate C23 learning track.
- Do not require C23 features in foundational exercises.
- Clearly label examples that require C23.
- Document compiler and implementation requirements.
- Provide C17 alternatives when appropriate.
- Distinguish ISO C features from compiler extensions and platform-specific APIs.
- Verify examples against their stated language standard.
- Update lessons and exercises when compiler support or standards guidance changes.

## 9. Standards Reference

The course recognizes these major revisions of the C standard:

| Standard | ISO Publication | Description |
| --- | --- | --- |
| C89/C90 | ISO/IEC 9899:1990 | Established the first widely adopted ISO standard for C. |
| C99 | ISO/IEC 9899:1999 | Introduced important language and library improvements, including variable-length arrays and designated initializers. |
| C11 | ISO/IEC 9899:2011 | Added language and library capabilities, including atomics and optional thread support. |
| C17 | ISO/IEC 9899:2018 | Primarily provided corrections and clarifications to C11. |
| C23 | ISO/IEC 9899:2024 | Introduced further language and library improvements. |

These revisions form part of the historical development of C. The course focuses primarily on C17 and progressively introduces relevant C23 improvements.

## 10. Guiding Principle

The course should not force learners to choose between understanding established C and learning modern C.

Instead, it should develop both capabilities progressively:

> Learn C17 thoroughly. Understand modern C. Build with C23 where appropriate.

This approach provides a strong foundation in portable C programming while preparing learners to understand and use the language's newer capabilities.
