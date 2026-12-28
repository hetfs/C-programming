C23 should be introduced gradually throughout the course, rather than taught as a separate language track or replacing C17 as the primary baseline.

The course can use C17 for its foundational lessons and portable examples, then introduce C23 features when learners have enough background to understand their purpose and benefits.

This keeps the course accessible to learners whose compilers do not yet fully support C23, while still preparing them for modern C development.

### Recommended C23 placement in the course

I recommend introducing C23 in stages, beginning with a brief introduction in Module 01 and expanding its practical use in later modules.

| Module                                                 | C23 coverage                                                                                                                             |
| ------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Module 00: Introduction and History                    | Explain the evolution of C standards, including C17 and C23.                                                                             |
| Module 01: C Fundamentals                              | Use C17 for all foundational teaching. Briefly introduce C23 and explain that newer features exist, without requiring them in exercises. |
| Module 02: Memory, Strings, Files, and Debugging       | Introduce relevant C23 improvements when teaching their corresponding topics, such as library and language updates.                      |
| Module 03: Structures and Modular Design               | Explore applicable C23 improvements to declarations, types, and programming constructs.                                                  |
| Module 04: Data Structures and Algorithms              | Apply suitable modern C features where they improve clarity or correctness.                                                              |
| Module 05: Concurrency, IPC, and Networking            | Discuss relevant modern C capabilities and distinguish standard C features from operating-system and POSIX facilities.                   |
| Module 06: Embedded Systems, Security, and Performance | Explore C23 more deeply, including its implications for embedded development, safety, and performance.                                   |

### How to handle C23 in lessons

Use a consistent approach:

* Primary standard: C17.

* Modern C coverage: Introduce C23 features when relevant to the current topic.

* Examples: Clearly label examples that require C23.

* Compiler support: Explain the compiler and standard requirements for newer features.

* Portability: Keep C17 alternatives available when a C23 feature is not widely supported.

For example, when teaching compilation, learners can use:

```bash
clang -std=c17 -Wall -Wextra -Wpedantic main.c -o program
```

Later, when exploring C23:

```bash
clang -std=c23 -Wall -Wextra -Wpedantic main.c -o program
```

Compiler support varies by implementation and version, so `-std=c23` alone does not guarantee that every C23 feature is available.

### My recommendation

Do not create a separate C23 module. Integrate C23 into the existing six-module curriculum, introducing features at the point where learners can understand and use them.

The guiding principle should be:

Learn C17 thoroughly. Understand modern C. Build with C23 where appropriate.

This preserves a stable foundation while ensuring learners do not finish the course with an outdated understanding of the C language.
