# Origins of C

C is one of the most influential programming languages in computing. It was developed to make systems software easier to write while retaining close control over computer hardware.

Understanding its origins helps explain why C is still widely used today.

## Learning objectives

By the end of this lesson, you should be able to:

- Explain why the C programming language was developed.
- Identify the people and projects involved in its creation.
- Describe the relationship between BCPL, B, and C.
- Explain the connection between C and Unix.

## 1. The Need for a Better Systems Language

During the early development of computer systems, much software was written in assembly language.

Although assembly provided direct hardware control, it had limitations:

- Programs were difficult to maintain.
- Code was closely tied to specific processors.
- Large projects required significant development effort.

Developers needed a language that offered more readable code without losing the ability to work close to the hardware.

This need contributed to the development of C.

## 2. From BCPL to B

C did not appear without predecessors. Its development was influenced by two earlier languages.

BCPL, designed by Martin Richards in 1967, was created for writing system software and compilers.

Later, Ken Thompson developed B at Bell Labs around 1969. B drew inspiration from BCPL and was used in early Unix development.

However, B had limitations for the increasingly complex systems being developed at Bell Labs. A more capable language was needed.

## 3. The Creation of C

![Dennis Ritchie, computer scientist at Bell Labs](image-placeholder)

C was developed by Dennis Ritchie at Bell Labs around 1972.

It evolved from B and introduced important improvements, including:

- Data types.
- More expressive operators.
- Structured control flow.
- Pointers for working with memory.
- Better support for writing system software.

These features gave programmers more control while making programs easier to organize.

C provided a practical balance between low-level hardware access and higher-level programming structures.

## 4. C and the Unix Operating System

![Early Bell Labs computer terminal used for Unix development](image-placeholder)

One of C's most important early uses was the development of the Unix operating system.

Unix was initially written largely in assembly language. Around 1973, much of its kernel was rewritten in C.

This was significant because it demonstrated that an operating system could be written largely in a higher-level language rather than being tied entirely to assembly.

It also made Unix easier to adapt to different computer architectures, although some hardware-specific code remained necessary.

The relationship between C and Unix helped both technologies gain widespread adoption.

## 5. Why C Became Important

C became influential because it offered a useful combination of capabilities:

- **Performance:** Programs can execute efficiently.
- **Portability:** Source code can be adapted to different platforms.
- **Memory control:** Pointers and direct memory operations provide low-level access.
- **Flexibility:** C supports applications ranging from small utilities to operating systems.
- **Structured programming:** Functions and control structures help organize code.

C became a foundation for many areas of software development, particularly operating systems, compilers, embedded systems, and other performance-sensitive applications.

## Key takeaways

- C was developed by Dennis Ritchie at Bell Labs around 1972.
- BCPL influenced B, and B influenced C.
- C introduced stronger data types and other improvements over B.
- Unix was largely rewritten in C around 1973.
- C combined efficient execution with structured programming and low-level control.

## Knowledge check

1. Who developed the C programming language?
2. Where was C developed?
3. Which two languages influenced the development of C?
4. Why was Unix rewritten largely in C?
5. Name three characteristics that contributed to C's popularity.

## Practical activity

Create a simple timeline showing the relationship between:

- BCPL
- B
- C
- Unix

For each item, write one sentence explaining its contribution to the development of C.

## Further reading

- "Bell Labs: The Development of the C Language" (https://www.bell-labs.com/usr/dmr/www/chist.html)
- "Dennis Ritchie: The Development of the C Language" (https://www.bell-labs.com/usr/dmr/www/chist.html)
- "The Unix Heritage Society" (https://www.tuhs.org/)

## Next lesson

In the next lesson, we will explore how BCPL, B, and C differ and how each language contributed to the development of modern systems programming.
