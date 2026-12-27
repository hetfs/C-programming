# Before C language 

*How Programming Began*

Before C, programmers worked much closer to the hardware. Early machines were programmed with switches, plugs, and cables; later stored-program computers kept instructions in memory. Programming was low-level and machine-specific.

## Learning objectives

By the end of this lesson, you should be able to:

- Explain the difference between machine language and assembly language.
- Describe why higher-level languages and compilers were needed.
- Explain what a compiler does.

## 1. Machine Language

Machine language is the set of instructions a processor executes directly. It is written in binary: `0` and `1`.

Example:

```text
10110000 01100001
```

The meaning depends on the processor architecture. Machine language gives direct control over hardware, but it is hard for humans to read, write, and maintain.

## 2. Assembly Language

Assembly language makes machine instructions easier to work with by using short names called mnemonics.

Example:

```text
MOV AX, 5
ADD AX, 3
```

An **assembler** translates assembly language into machine code. Assembly is easier to read than binary, but it is still processor-specific.

## 3. Higher-Level Languages

As computers became more widely used, programmers needed languages that were easier to read and more productive. Higher-level languages are less tied to specific hardware.

Early examples:

- **FORTRAN** — for scientific and mathematical computing.
- **COBOL** — for business data processing.

These languages let programmers express problems without writing every operation as a processor instruction.

## What Is a Compiler?

A compiler translates source code into another form, often machine code.

```text
Source Code → Compiler → Machine Code → Computer
```

Compilers made it practical to write larger programs using languages designed for people rather than individual processor instructions.

## Why Programming Languages Evolved

Languages evolved to help developers:

- Write programs more efficiently.
- Understand and maintain code.
- Reuse code.
- Manage complex software.
- Support different hardware platforms.

Each generation improved productivity, but programming still requires understanding how computers work. These developments created the foundation for languages such as C.

## Key Takeaways

- Early programming was low-level and hardware-focused.
- Machine language consists of binary processor instructions.
- Assembly language uses readable mnemonics; an assembler converts it to machine code.
- Higher-level languages make programs easier to write and maintain.
- A compiler translates source code into another executable form.

## Knowledge Check

1. How does assembly language differ from machine language?
2. What does an assembler do?
3. What is the purpose of a compiler?

## Practical Activity

Describe a familiar task, such as making tea, as clear ordered steps for someone who has never done it. This practices breaking a problem into instructions.

## Next Lesson

Next, we will explore the origins of C and why it was developed.
