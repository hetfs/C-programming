# Understanding C

C is a general-purpose programming language used to develop software ranging from small embedded applications to operating systems. It is known for performance, portability, and the ability to work close to hardware. This lesson introduces what C is, why it was developed, its main characteristics, and how the C17 standard fits in.

## Learning objectives

By the end of this lesson, you should be able to:

- Explain what C is and why it was developed.
- Identify its main characteristics.
- Recognise common applications of C.
- Explain what the C17 standard means.

## 1. What Is C?

C is a general-purpose, procedural programming language. It lets programmers write instructions using functions, variables, data types, operators, and control structures, while providing direct control over memory and system resources.

Unlike languages designed primarily for high-level application abstraction, C gives programmers significant control over how data is represented and managed.

## 2. Why Was C Developed?

C was developed by Dennis Ritchie at Bell Laboratories in the early 1970s. It evolved from earlier languages, particularly B, and was created to support the implementation of the UNIX operating system.

Its goal was to combine efficient execution with enough abstraction to make system software easier to develop and maintain. C became widely adopted because programs could be moved across computer architectures with relatively few changes.

## 3. Main Characteristics of C

- **Performance:** compiles to efficient machine code with suitable compiler and optimisation settings.
- **Portability:** programs can often move between operating systems and processor architectures with few changes, provided they use portable features and compatible libraries.
- **Memory control:** pointers and related operations allow explicit management of memory addresses.
- **Structured programming:** functions, decisions, and loops help organise programs into manageable sections.
- **Small language core:** a compact language definition, with a standard library providing common functionality.
- **Wide adoption:** supported by many compilers, development environments, tools, and libraries.

## 4. Where Is C Used?

| Application area | Examples |
|---|---|
| Operating systems | Kernels and system components |
| Embedded systems | Microcontrollers and device firmware |
| System software | Compilers, utilities, and system tools |
| Networking | Network utilities and protocol implementations |
| Databases | Database engines and storage components |
| Performance-critical software | Components requiring efficient resource usage |

C is not limited to these areas; its flexibility supports many different types of applications.

## 5. Understanding C Standards

C is maintained through international standardisation. New standards clarify behaviour, fix issues, and sometimes add features.

| Standard | Year | Description |
|---|---|---|
| C89/C90 | 1989/1990 | Early standardised versions of C |
| C99 | 1999 | Introduced several language improvements |
| C11 | 2011 | Added features including improved concurrency support |
| C17 | 2018 | Clarified and corrected aspects of C11 |
| C23 | 2024 | Introduced further modern language improvements |

### The course standard: C17

This course uses C17 as its primary learning baseline for Modules 01–04. That means:

- Examples follow the C17 language standard.
- Compiler-specific extensions are avoided.
- Programs use portable C features where possible.
- Newer standards, including C23, are introduced when appropriate.

Learning C17 first provides a stable foundation without requiring every learner's compiler to support the latest features.

## 6. C and the Standard Library

C provides a standard library containing functions for common programming tasks. For example, the standard input/output header provides `printf` for displaying formatted output.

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
- `printf` displays a message.
- `return 0` indicates successful program termination.

You will explore these elements in detail when writing your first C program.

## Key takeaways

- C is a general-purpose, procedural programming language.
- Dennis Ritchie developed C at Bell Laboratories in the early 1970s.
- C is valued for performance, portability, and memory control.
- It is widely used in operating systems, embedded systems, and system software.
- C17 is the primary learning standard for Modules 01–04.
- The C standard library provides commonly used functions and facilities.

## Knowledge Check

1. Identify three characteristics that make C useful.
2. Name four areas where C is commonly used.
3. What does it mean when this course uses C17 as its primary learning baseline?

## Practical Exercises

**Exercise 1: Explore C applications**  
Identify five software products or systems that use C. For each one, describe how C contributes to its development.

**Exercise 2: Compare programming languages**  
Choose C and another general-purpose programming language. Compare their common uses and identify one advantage of each.

## Further Reading

- [ISO C Standards](https://www.iso.org/standard/74528.html) — Explore the C language standard.
- [GNU C Reference Manual](https://www.gnu.org/software/gnu-c-manual/) — Learn about C language features and programming concepts.
- [Clang Documentation](https://clang.llvm.org/docs/) — Explore the compiler used as the course reference.

## Next Lesson

In the next lesson, you will explore **Understanding the C Development Environment**. You will learn about editors, terminals, compilers, build systems, and testing tools, and how they work together when developing C programs.
