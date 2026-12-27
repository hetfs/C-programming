# Algorithms, Pseudocode, and Flowcharts

Before writing a program, you need a clear plan. Programmers use algorithms, pseudocode, and flowcharts to describe solutions before translating them into code. These methods help organize thoughts, communicate solutions, and catch mistakes early.

## Learning objectives

By the end of this lesson, you should be able to:

- Explain what an algorithm is.
- Describe the purpose of pseudocode.
- Identify common flowchart symbols.
- Write simple pseudocode and a basic flowchart.

## 1. What Is an Algorithm?

An algorithm is a clear sequence of steps used to solve a problem or complete a task. Preparing tea is an everyday example: fill the kettle, heat the water, place a tea bag in a cup, pour, brew, remove the bag, serve. The order matters because changing the steps can change the result.

A good algorithm should have:

- **Clarity:** each step is easy to understand.
- **Order:** steps follow a logical sequence.
- **Finiteness:** it eventually finishes.
- **Defined inputs and outputs:** required information and expected results are clear.
- **Effectiveness:** each step is practical to perform.

In programming, an algorithm describes how to solve a problem without depending on a particular language.

## 2. What Is Pseudocode?

Pseudocode describes an algorithm using readable instructions that resemble programming logic. It is not a programming language, follows no exact syntax, and does not need a compiler.

Example — adding two numbers:

```text
START

    GET first_number
    GET second_number

    total = first_number + second_number

    DISPLAY total

END
```

Pseudocode lets you focus on the solution instead of programming syntax.

**Common conventions:**

| Keyword | Purpose |
|---|---|
| START / END | Marks the beginning and end |
| GET | Receives information |
| SET | Assigns a value |
| CALCULATE | Performs an operation |
| DISPLAY | Shows a result |
| IF / ELSE | Represents a decision |
| WHILE | Represents repetition |

Consistency and readability matter more than a fixed set of keywords.

## 3. What Is a Flowchart?

A flowchart is a visual representation of an algorithm. It uses shapes and arrows to show steps and their order. Flowcharts are especially useful when a solution contains decisions or repeated operations.

| Symbol | Name | Purpose |
|---|---|---|
| Oval | Terminator | Shows the start or end |
| Rectangle | Process | Represents an operation or action |
| Parallelogram | Input/Output | Represents receiving or displaying information |
| Diamond | Decision | Represents a condition with possible outcomes |
| Arrow | Flow line | Shows the direction of the process |

## 4. Example: Area of a Rectangle

Formula: `Area = Length × Width`

**Requirements:**
- Inputs: length and width
- Process: multiply length by width
- Output: display the area

**Pseudocode:**

```text
START

    GET length
    GET width

    area = length * width

    DISPLAY area

END
```

**Flowchart:**

```text
   ( START )
       ↓
  / GET length /
       ↓
  / GET width /
       ↓
[ area = length * width ]
       ↓
  / DISPLAY area /
       ↓
    ( END )
```

Both represent the same solution: pseudocode uses written instructions, while a flowchart uses symbols and arrows.

## 5. Comparing the Methods

| Method | Representation | Main purpose |
|---|---|---|
| Algorithm | Ordered steps | Describes how to solve a problem |
| Pseudocode | Structured plain language | Makes solution logic easier to read and develop |
| Flowchart | Diagram | Shows sequence and decisions visually |

You do not need to use all three for every task. Choose the method that makes the solution easiest to understand.

## Key takeaways

- An algorithm is an ordered sequence of steps for solving a problem.
- Pseudocode describes an algorithm using readable instructions.
- A flowchart represents an algorithm visually.
- Flowchart symbols communicate actions, inputs, outputs, and decisions.
- These methods help you plan solutions before writing code.

## Knowledge Check

1. How is pseudocode different from a programming language?
2. What does a diamond represent in a flowchart?
3. Why might a programmer use a flowchart before writing code?

## Practical Exercises

Complete these without writing C code.

**Exercise 1: Calculate the perimeter**  
Write an algorithm for the perimeter of a rectangle:

```text
Perimeter = 2 × (Length + Width)
```

Identify the inputs, processing steps, and expected output.

**Exercise 2: Write pseudocode**  
Write pseudocode for a program that receives three prices, calculates the total, and displays the result.

**Exercise 3: Draw a flowchart**  
Create a flowchart for a program that receives a number, checks whether it is greater than zero, displays an appropriate message, and ends.

## Further Reading

- [Flowgorithm](http://www.flowgorithm.org/) — Explore flowcharts and algorithm development.
- [CS Unplugged](https://csunplugged.org/en/) — Practise computational thinking without writing code.

## Next Lesson

In the next lesson, you will explore **How Programming Languages Are Processed**. You will learn how assemblers, compilers, and interpreters transform program instructions into forms computers can execute.
