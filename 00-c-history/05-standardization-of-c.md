# The Evolution and Standardization of C

C has changed over time to support new programming needs while keeping its original strengths. Before standardization, different compilers implemented C differently, so programs could behave differently across platforms. Standardization established common rules for portable, predictable C programs.

## Learning objectives

By the end of this lesson, you should be able to:

- Explain why C needed standardization.
- Identify the major versions of the C standard.
- Describe important improvements introduced by later standards.
- Explain why this course uses C17.

## 1. Why C Needed a Standard

Before C was standardized, compilers implemented the language in slightly different ways. This caused problems:

- Programs could behave differently between compilers.
- Some features existed only in particular implementations.
- Moving programs between platforms was difficult.

ANSI established a committee to standardize C so compiler developers could follow a common language specification.

## 2. Major C Standards

| Standard | Year | Main contribution |
|---|---:|---|
| C89 | 1989 | First ANSI C standard |
| C90 | 1990 | International ISO adoption |
| C99 | 1999 | Added `long long`, variable-length arrays, designated initializers |
| C11 | 2011 | Added atomics, thread support, improved Unicode support |
| C17 | 2018 | Clarifications and corrections to C11 |
| C23 | 2024 | Modern language improvements and additional features |

C89 and C90 describe essentially the same original standard, published through ANSI and ISO respectively.

## 3. What Changed in Later Standards

- **C89/C90:** Established a common foundation for consistent C implementations.
- **C99:** Expanded the language with features such as `long long`, variable-length arrays, designated initializers, and declarations inside `for` loops.
- **C11:** Added support for more advanced programming, including atomic operations, threads, and improved Unicode support.
- **C17:** Mainly corrected defects and clarified C11; it introduced no major new language features.
- **C23:** Modernized C with further language, syntax, and library improvements.

## 4. Why This Course Uses C17

This course uses C17 for its first four modules. C17 provides a stable foundation for learning portable C, has broad compiler support, and avoids relying on compiler-specific extensions. This helps learners build and test programs consistently across Linux, macOS, and Windows.

You may encounter C23 in future projects, but understanding C17 first provides a solid foundation.

## Key takeaways

- C needed standardization to improve consistency and portability.
- ANSI published the first C standard in 1989; ISO adopted it in 1990.
- C99 and C11 introduced significant language improvements.
- C17 focused mainly on corrections and clarifications.
- C23 is the latest published C standard.
- This course uses C17 for its first four modules.

## Knowledge Check

1. Why did C need a formal standard?
2. Name two features introduced in C99.
3. Which C standard does this course use, and why?

## Practical Activity

Create a short timeline of the C standards listed in this lesson. Include each publication year and one important contribution from each revision.

## Further Reading

- ISO/IEC WG14: C Language Standards
- GCC: C Language Standards
- cppreference: C Language History

## Next Lesson

In the final history lesson, we will explore how C is used today, including its role in operating systems, embedded systems, compilers, and application development.
