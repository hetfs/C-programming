# How Programming Languages Are Processed

Computers execute machine code, but programmers write in languages that are easier to read. Language processors bridge that gap. This lesson covers three important tools: assemblers, compilers, and interpreters.

## Learning objectives

By the end of this lesson, you should be able to:

- Explain why programming languages need to be processed.
- Describe what an assembler, compiler, and interpreter do.
- Distinguish compilers from interpreters.
- Identify the tool commonly used to build C programs.

## 1. Why Do Programming Languages Need Processing?

Processors do not understand source code directly. They execute instructions supported by their machine architecture, so a program needs a suitable execution process.

Consider this C statement:

```c
int total = 10 + 5;
```

A programmer can understand it, but the processor cannot execute it as C source code. A compiler processes it and prepares instructions for the target system.

## 2. What Is an Assembler?

An assembler translates assembly language instructions into machine code or object code.

Assembly uses readable instruction names called mnemonics:

```text
MOV AX, 5
ADD AX, 3
```

The assembler processes these according to the target processor's instruction set. Assemblers are useful for low-level work such as system programming and embedded development.

## 3. What Is a Compiler?

A compiler translates source code into another representation, often machine code or object code. C is commonly used with a compiler.

Example C source file, `main.c`:

```c
#include <stdio.h>

int main(void)
{
    printf("Hello, world!\n");
    return 0;
}
```

A C compiler processes this source and can produce an object file or an executable program.

Common C compiler families include:

- **Clang** — a compiler infrastructure with a C compiler.
- **GCC** — the GNU Compiler Collection.
- **MSVC** — Microsoft's C and C++ compiler.

In this course, you will use the Clang compiler family.

## 4. What Is an Interpreter?

An interpreter processes instructions and carries out their operations during execution. Some interpreters execute source instructions directly; others first translate source into an intermediate form such as bytecode.

For example, Python commonly compiles source code into bytecode and executes it on a virtual machine. Interpreters make experimentation convenient during development and learning.

## 5. Compiler vs. Interpreter

| Compiler | Interpreter |
|---|---|
| Translates source code into another representation | Processes instructions as the program runs |
| May produce object files or executables | Usually executes through an interpreter or runtime |
| Commonly used to build C programs | Commonly associated with Python and JavaScript |
| Compilation typically happens before execution | Processing typically happens during execution |

These are general descriptions. Modern implementations often combine compilation, interpretation, and runtime techniques.

## 6. How Is C Processed?

C programs are commonly built using a compiler toolchain. A typical build has four stages:

1. **Preprocessing** — handles directives such as `#include` and `#define`.
2. **Compilation** — translates processed C source into assembly or another intermediate representation.
3. **Assembly** — converts assembly instructions into object code.
4. **Linking** — combines object files and required libraries into the final executable.

For example, when a program uses `printf`, the build must resolve that function through the appropriate library during linking.

Actual compilers may combine or reorganise these stages. You will explore the C build process when you begin writing and building C programs.

## Key takeaways

- Processors execute machine instructions, not C or Python source code directly.
- An assembler translates assembly instructions into machine or object code.
- A compiler translates source code into another representation, often machine code or object code.
- An interpreter processes instructions during program execution.
- C programs are commonly built with a compiler toolchain involving preprocessing, compilation, assembly, and linking.

## Knowledge Check

1. What is the purpose of an assembler?
2. How does a compiler differ from an interpreter?
3. What are the four commonly taught stages of a C build process?

## Practical Exercises

**Exercise 1: Identify the tools**  
Match each tool to its main responsibility:

- Assembler
- Compiler
- Interpreter

Responsibilities:

- Processes instructions during program execution.
- Translates assembly language into machine or object code.
- Translates source code into another representation.

**Exercise 2: Explain the C build process**  
In your own words, describe what happens during preprocessing, compilation, assembly, and linking.

## Further Reading

- [Clang Documentation](https://clang.llvm.org/docs/) — Explore the Clang compiler and its documentation.
- [GNU Compiler Collection](https://gcc.gnu.org/) — Learn about GCC and its supported languages.
- [GNU Binutils](https://www.gnu.org/software/binutils/) — Explore tools such as assemblers and linkers.

## Next Lesson

In the next lesson, you will explore **Understanding C**. You will learn what C is, why it was created, its main characteristics, and where it is commonly used. This will prepare you to begin working with the language.
