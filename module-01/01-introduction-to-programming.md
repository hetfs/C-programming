# Introduction to Programming

Programming is the process of creating instructions that tell a computer how to perform tasks. It combines logical thinking, creativity, and problem-solving: programmers break problems into smaller steps and turn those steps into instructions a computer can execute.

Before writing C code, you need to understand what programming is, how programming languages work, and how programmers approach problems.

## Learning objectives

By the end of this lesson, you should be able to:

- Explain what programming is and what a program does.
- Describe how programming languages communicate instructions.
- Distinguish low-level and high-level languages.
- Explain basic programming paradigms.
- Break simple problems into steps and write basic pseudocode.

## 1. What Is Programming?

Programming is the process of writing instructions that tell a computer how to perform a task. You interact with programs every day: calculators, web browsers, banking apps, text editors, and games.

Programming is more than writing code. It involves understanding a problem, planning a solution, implementing it, and checking whether it works. Good programs aim for:

- **Correctness:** produces the expected results.
- **Readability:** other people can understand the code.
- **Efficiency:** uses resources appropriately.
- **Maintainability:** can be updated without unnecessary difficulty.

## 2. What Is a Programming Language?

A programming language provides rules and instructions for expressing solutions to problems. Different languages suit different purposes.

| Language | Common applications |
|---|---|
| C | Operating systems, embedded systems, system software |
| Python | Automation, data analysis, application development |
| Java | Enterprise applications, backend systems |
| JavaScript | Web development |
| SQL | Database queries |

Each language has its own **syntax** (how instructions must be written) and **semantics** (what those instructions mean). Programs must be translated or interpreted according to the language and execution environment.

## 3. Categories of Programming Languages

**Low-level languages** work close to hardware:

- **Machine language:** binary instructions a processor executes directly.
- **Assembly language:** human-readable instructions representing processor operations.

They give close hardware control but require knowledge of the processor architecture.

**High-level languages** provide abstractions that make programming easier for humans, such as C, Python, Java, and JavaScript. They let programmers express instructions without writing every operation as a processor instruction.

C is sometimes called a **middle-level language** because it combines high-level structures with low-level memory and hardware control. This is an informal classification.

## 4. Programming Paradigms

A programming paradigm is an approach to organizing and writing programs.

| Paradigm | Description | Examples |
|---|---|---|
| Procedural | Organizes instructions into procedures and functions. | C, Pascal |
| Object-oriented | Organizes software around objects with data and behavior. | C++, Java |
| Functional | Emphasizes computation through functions. | Haskell, Lisp |
| Logic | Expresses problems using facts and logical rules. | Prolog |

C primarily supports **procedural programming** and **structured programming**, which organizes program flow using decisions, loops, and functions.

## 5. How Computers Process Programs

A simple program commonly follows three stages:

```text
Input → Processing → Output
```

Example: add two numbers.

```text
Input: 10, 5
Processing: 10 + 5
Output: 15
```

More advanced programs can also store information, make decisions, repeat operations, and communicate with other systems.

## 6. Breaking Problems into Steps

Before writing a program, understand the problem and divide it into smaller steps. This is called **problem decomposition**.

For example, to calculate the average of three numbers:

1. Receive the first number.
2. Receive the second number.
3. Receive the third number.
4. Add the three numbers.
5. Divide the total by three.
6. Display the average.

Breaking complex problems into smaller tasks makes them easier to understand, implement, and test.

## 7. What Is an Algorithm?

An algorithm is a sequence of clear, ordered steps used to solve a problem. Everyday activities also follow algorithms, such as preparing tea. The order matters because changing the steps can change the result.

Programming algorithms describe how a problem should be solved before the instructions are written in a programming language.

## 8. Writing Pseudocode

Pseudocode describes an algorithm using simple, readable instructions. It is not a programming language, so it does not need a compiler.

Example — adding two numbers:

```text
START

    GET first number
    GET second number

    total = first number + second number

    DISPLAY total

END
```

Pseudocode helps you focus on solving the problem rather than on language syntax. Later, you will translate these steps into C.

## 9. From Problem to Program

A typical programming workflow:

```text
Understand the Problem
        ↓
Plan the Solution
        ↓
Write the Algorithm
        ↓
Write the Code
        ↓
Run and Test
        ↓
Improve the Program
```

Following this process helps you avoid unnecessary coding and makes problems easier to solve.

## Key takeaways

- Programming turns problem-solving ideas into computer instructions.
- Programming languages provide rules for expressing those instructions.
- Low-level languages work close to hardware; high-level languages provide abstractions.
- C primarily supports procedural and structured programming.
- Algorithms describe the steps required to solve problems.
- Pseudocode helps plan solutions before writing code.
- Good programming considers correctness, readability, efficiency, and maintainability.

## Knowledge Check

1. What is the difference between a program and an algorithm?
2. How do low-level and high-level languages differ?
3. Why is pseudocode useful when solving problems?

## Practical Exercises

Complete these without writing C code.

**Exercise 1: Describe a daily activity**  
Choose a simple activity, such as preparing breakfast. Write five to eight steps explaining how to complete it.

**Exercise 2: Write pseudocode**  
Write pseudocode for a program that calculates the area of a rectangle:

```text
Area = Length × Width
```

Your pseudocode should receive the length and width, calculate the area, and display the result.

## Further Reading

- [CS Unplugged](https://csunplugged.org/en/) Explore computational thinking through practical activities without a computer.
- [Code.org Unplugged](https://code.org/curriculum/unplugged) A collection of unplugged lessons for teaching computer science fundamentals.
- [CS50: Introduction to Computer Science](https://cs50.harvard.edu/x/) Learn fundamental computer science and programming concepts.

## Next Lesson

In the next lesson, you will prepare your development environment and learn how to get started with C. You will understand the role of a compiler, become familiar with the development tools, and prepare to write your first C program.
