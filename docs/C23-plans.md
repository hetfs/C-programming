
# Integrating C23 Throughout the Course

C23 should be introduced gradually throughout the course rather than taught as a separate language track or used to replace C17 as the primary teaching baseline.

The course will use C17 for foundational lessons and portable examples. As learners develop their understanding of C, relevant C23 features will be introduced when they have enough background to understand their purpose, benefits, and practical applications.

This approach keeps the course accessible to learners whose compilers do not yet provide complete C23 support while preparing them for modern C development.

## Recommended C23 Placement

C23 coverage should expand progressively across the curriculum, beginning with an introduction to the evolution of C standards and continuing with practical examples in later modules.

| Module | C23 Coverage |
| --- | --- |
| **Module 00: Introduction and History** | Explain the evolution of C standards, including C17 and C23, and highlight their significance in the development of the language. |
| **Module 01: C Fundamentals** | Use C17 for foundational lessons and portable examples. Introduce C23 briefly to explain that the language continues to evolve, without requiring C23 features in exercises. |
| **Module 02: Memory, Strings, Files, and Debugging** | Introduce relevant C23 language and library improvements when teaching their corresponding topics. |
| **Module 03: Structures and Modular Design** | Explore applicable C23 improvements to declarations, types, and programming constructs. |
| **Module 04: Data Structures and Algorithms** | Apply suitable modern C features where they improve code clarity, correctness, or maintainability. |
| **Module 05: Concurrency, IPC, and Networking** | Discuss relevant modern C capabilities while distinguishing standard C features from operating-system and POSIX facilities. |
| **Module 06: Embedded Systems, Security, and Performance** | Explore C23 in greater depth, including relevant implications for embedded development, safety, and performance. |

## How to Introduce C23 in Lessons

Use a consistent approach when incorporating newer language features:

- **Primary standard:** Use C17 as the baseline for foundational teaching and portable examples.
- **Modern C coverage:** Introduce C23 features when they are relevant to the current topic.
- **Clearly labelled examples:** Identify examples that require C23 so learners know which language standard they need.
- **Compiler support:** Explain the required compiler version and any relevant implementation limitations.
- **Portability:** Provide C17 alternatives when a C23 feature is not sufficiently supported across the target development environments.

### Compiler Standard Selection

For foundational C17 examples, learners can use:

```bash
clang -std=c17 -Wall -Wextra -Wpedantic main.c -o program
```

When exploring C23 features, they can use:

```bash
clang -std=c23 -Wall -Wextra -Wpedantic main.c -o program
```

Compiler support varies by implementation and version. Selecting `-std=c23` requests the C23 language standard, but it does not guarantee that every C23 feature is fully implemented. Learners should check their compiler's documentation and feature support before using newer language capabilities.

## Curriculum Recommendation

Do not create a separate C23 module or replace C17 as the foundational standard. Integrate C23 into the existing six-module curriculum, introducing its features at the appropriate points as learners develop the knowledge needed to understand and apply them.

The guiding principle is:

> Learn C17 thoroughly. Understand modern C. Build with C23 where appropriate.

This approach provides a stable foundation in portable C while ensuring learners understand how the language evolves and can apply modern C features when their development environments support them.
