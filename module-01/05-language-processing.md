
# How Programming Languages Are Processed

Computers execute machine instructions, but programmers usually write source code in languages that are easier to read and understand. Language processors help transform or interpret these instructions so a computer can carry out the intended operations.

This lesson covers three important tools: assemblers, compilers, and interpreters.

## Learning objectives

By the end of this lesson, you should be able to:

- Explain why programming languages need to be processed.
- Describe what an assembler, compiler, and interpreter do.
- Distinguish compilers from interpreters.
- Identify the tool commonly used to build C programs.
- Describe the main stages involved in building a C program.

## 1. Why Do Programming Languages Need Processing?

Processors execute machine instructions supported by their architecture. They do not execute C source code or other high-level programming languages directly.

Programming languages provide ways for humans to express instructions more easily. These instructions must be translated into a suitable form or processed by an appropriate runtime before they can be executed.

Consider this C statement:

```c
int total = 10 + 5;
```

A programmer can understand what this statement does, but the processor cannot execute it as C source code. A C compiler translates the source into instructions suitable for the target system.

Different programming languages use different approaches to prepare instructions for execution.

## 2. What Is an Assembler?

An assembler translates assembly language instructions into machine code, typically producing an object file that can be linked into an executable program.

Assembly language uses readable instruction names called mnemonics.

Example:

```asm
MOV AX, 5
ADD AX, 3
```

In this example:

- `MOV` represents an instruction that moves a value.
- `ADD` represents an instruction that performs addition.
- `AX` represents a processor register in the architecture used by this example.

An assembler processes these instructions according to the target processor's instruction set.

Assemblers are useful in areas such as system programming, embedded development, and other low-level work where processor-specific instructions are required.

## 3. What Is a Compiler?

A compiler translates source code into another representation. Depending on the language and compiler, the output may be machine code, assembly language, an intermediate representation, or object code.

C is commonly developed using a compiler.

Example C source file, `main.c`:

```c
#include <stdio.h>

int main(void)
{
    printf("Hello, world!\n");
    return 0;
}
```

A C compiler processes this source code. It can produce an object file, which is then linked with the required libraries to create an executable program.

Common C compiler families include:

- **Clang** — an LLVM-based compiler infrastructure that includes a C compiler.
- **GCC** — the GNU Compiler Collection, which supports C and several other languages.
- **MSVC** — Microsoft's compiler toolchain, which supports C and C++.

In this course, you will use the Clang compiler family.

## 4. What Is an Interpreter?

An interpreter processes instructions and carries out their operations during program execution.

Some interpreters process source code directly. Others first translate source code into an intermediate representation, such as bytecode, and then execute that representation using a runtime or virtual machine.

For example, Python commonly compiles source code into bytecode and executes it using the Python virtual machine.

Interpreters are useful for experimentation, scripting, and interactive development. They also provide a convenient way to run programs without requiring users to manage a separate native executable for every program.

## 5. Compiler vs. Interpreter

| Compiler | Interpreter |
|---|---|
| Translates source code into another representation | Processes instructions as the program runs |
| May produce object files or executables | Executes instructions through an interpreter or runtime |
| Commonly used to build C programs | Commonly associated with Python and JavaScript |
| Compilation may happen before execution | Processing commonly continues during execution |

These are general descriptions, not strict rules. Modern language implementations often combine compilation, interpretation, and runtime techniques. For example, an implementation may compile some instructions while interpreting others.

The important distinction is how the implementation prepares and executes program instructions.

## 6. How Is C Processed?

C programs are commonly built using a compiler toolchain. A typical build process consists of four stages:

1. **Preprocessing** — handles preprocessor directives such as `#include` and `#define`. It prepares the source code for compilation.
2. **Compilation** — translates the preprocessed C source into assembly language or another intermediate representation.
3. **Assembly** — converts assembly instructions into machine code, typically producing an object file.
4. **Linking** — combines object files and required libraries, resolves references between program components, and produces an executable or another linked output.

For example, when a program uses `printf`, the linker must resolve the reference to the function using the appropriate C library.

Actual compiler toolchains may combine or reorganise these stages. Some can also generate intermediate representations before producing machine code.

You will explore the C build process in more detail when you begin writing and building C programs.

## Key takeaways

- Processors execute machine instructions, not C or Python source code directly.
- An assembler translates assembly instructions into machine code, typically producing object files.
- A compiler translates source code into another representation, which may include machine code, assembly, or object code.
- An interpreter processes instructions during program execution.
- Modern language implementations can combine compilation and interpretation.
- C programs are commonly built using a compiler toolchain involving preprocessing, compilation, assembly, and linking.

## Knowledge Check

1. Why do programming languages need to be processed before their instructions can be executed?
2. What is the purpose of an assembler?
3. How does a compiler differ from an interpreter?
4. What are the four commonly taught stages of a C build process?
5. What happens during linking?

## Practical Exercises

**Exercise 1: Identify the tools**

Match each tool to its main responsibility:

- Assembler
- Compiler
- Interpreter

Responsibilities:

- Processes instructions during program execution.
- Translates assembly language into machine code or object code.
- Translates source code into another representation.

**Exercise 2: Explain the C build process**

In your own words, describe what happens during:

1. Preprocessing.
2. Compilation.
3. Assembly.
4. Linking.

**Exercise 3: Compare execution approaches**

Explain one difference between a compiled C program and a typical Python program. Include the role of the compiler or interpreter in each case.

## Further Reading

- [Clang Documentation](https://clang.llvm.org/docs/) — Explore the Clang compiler and its documentation.
- [GNU Compiler Collection](https://gcc.gnu.org/) — Learn about GCC and its supported languages.
- [GNU Binutils](https://www.gnu.org/software/binutils/) — Explore tools such as assemblers and linkers.

## Next Lesson

In the next lesson, you will explore **[Understanding C](06-understanding-c.md)**. You will learn what C is, why it was created, its main characteristics, and where it is commonly used. This will prepare you to begin working with the language.
