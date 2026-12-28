
# Understanding C

C is a general-purpose programming language used to develop software ranging from small embedded applications to operating systems. It is known for performance, portability, and the ability to work close to hardware. This lesson introduces what C is, why it was developed, its main characteristics, and how the C17 standard fits in.

## Learning objectives

By the end of this lesson, you should be able to:

- Explain what C is and why it was developed.
- Identify its main characteristics.
- Recognise common applications of C.
- Explain what the C17 standard means.

## 1. What Is C?

C is a general-purpose, procedural programming language. It allows programmers to write instructions using functions, variables, data types, operators, and control structures while providing direct control over memory and system resources.

C provides a balance between high-level programming constructs and low-level operations. This allows programmers to organise software into manageable components while controlling how data is represented and accessed.

C is a compiled language in common use. Its source code is typically translated by a compiler into a form suitable for execution on a target system.

## 2. Why Was C Developed?

C was developed by Dennis Ritchie at Bell Laboratories in the early 1970s. It evolved from earlier languages, particularly B, and was created to support the implementation of the UNIX operating system.

Its goal was to combine efficient execution with enough abstraction to make system software easier to develop and maintain. C made it possible to implement much of an operating system in a high-level language rather than relying entirely on assembly language.

C became widely adopted because programs written using portable language features could be moved across computer architectures with relatively few changes.

## 3. Main Characteristics of C

- **Performance:** C programs can compile into efficient machine code, depending on the compiler, target architecture, and optimisation settings.
- **Portability:** programs can often move between operating systems and processor architectures with few changes when they use standard language features and portable libraries.
- **Memory control:** pointers and memory-related operations allow programmers to work directly with memory addresses and manage dynamically allocated memory.
- **Structured programming:** functions, decisions, and loops help organise programs into manageable sections.
- **Small language core:** C has a relatively compact language definition, while its standard library provides common programming facilities.
- **Wide adoption:** C is supported by many compilers, development environments, tools, and libraries.

These characteristics make C useful for software that needs efficient execution, control over system resources, or access to hardware-related functionality.

## 4. Where Is C Used?

| Application area | Examples |
|---|---|
| Operating systems | Kernels and system components |
| Embedded systems | Microcontrollers and device firmware |
| System software | Compilers, utilities, and system tools |
| Networking | Network utilities and protocol implementations |
| Databases | Database engines and storage components |
| Performance-critical software | Components requiring efficient resource usage |

C is not limited to these areas. Its flexibility and portability support many different types of applications.

## 5. Understanding C Standards

C is maintained through international standardisation. The standards define the language's syntax, semantics, and standard library. New revisions clarify behaviour, correct defects, and sometimes introduce new features.

| Standard | Year | Description |
|---|---|---|
| C89/C90 | 1989/1990 | First widely recognised ISO and ANSI standardised versions of C |
| C99 | 1999 | Introduced several language improvements, including variable-length arrays and designated initialisers |
| C11 | 2011 | Added features including improved support for concurrency and atomic operations |
| C17 | 2018 | Clarified and corrected aspects of C11 without introducing major new language features |
| C23 | 2024 | Introduced further language and library improvements |

### The course standard: C17

This course uses C17 as its primary learning baseline for Modules 01–04. That means:

- Examples follow the C17 language standard.
- Compiler-specific extensions are avoided unless explicitly explained.
- Programs use portable C features where possible.
- Newer standards, including C23, are introduced when appropriate.

Learning C17 first provides a stable foundation without requiring every learner's compiler to support the latest language features.

## 6. C and the Standard Library

The C language standard also defines a standard library containing functions, macros, types, and other facilities for common programming tasks.

For example, the standard input/output header provides `printf` for displaying formatted output.

```c
#include <stdio.h>

int main(void)
{
    printf("Hello, C!\n");
    return 0;
}
```

In this example:

- `#include <stdio.h>` makes the standard input/output declarations available.
- `printf` displays a formatted message.
- `return 0` indicates successful program termination.

The standard library provides functionality that programmers can use without implementing everything themselves. It is part of the C standard, although the actual library implementation is supplied by the compiler toolchain and platform.

You will explore these elements in detail when writing your first C program.

## Key takeaways

- C is a general-purpose, procedural programming language.
- Dennis Ritchie developed C at Bell Laboratories in the early 1970s.
- C is valued for performance, portability, and control over memory and system resources.
- It is widely used in operating systems, embedded systems, networking, and system software.
- C standards define the language and its standard library.
- C17 is the primary learning standard for Modules 01–04.
- The C standard library provides commonly used functions and programming facilities.

## Knowledge Check

1. What type of programming language is C?
2. Who developed C, and what operating system was it originally designed to help implement?
3. Identify three characteristics that make C useful.
4. Name four areas where C is commonly used.
5. What does it mean when this course uses C17 as its primary learning baseline?
6. What is the relationship between the C language and its standard library?

## Practical Exercises

**Exercise 1: Explore C applications**

Identify five software products or systems that use C. For each one, describe how C contributes to its development.

**Exercise 2: Compare programming languages**

Choose C and another general-purpose programming language. Compare their common uses and identify one advantage of each.

**Exercise 3: Explore C standards**

Research one feature introduced in C99, C11, or C23. Explain what the feature does and why it might be useful to a programmer.

## Further Reading

- [ISO C Standards](https://www.iso.org/standard/74528.html) — Explore the C language standard.
- [GNU C Reference Manual](https://www.gnu.org/software/gnu-c-manual/) — Learn about C language features and programming concepts.
- [Clang Documentation](https://clang.llvm.org/docs/) — Explore the compiler used as the course reference.

## Next Lesson

In the next lesson, you will explore **[Understanding the C Development Environment](07-development-environment.md)**. You will learn about editors, terminals, compilers, build systems, and testing tools, and how they work together when developing C programs.
