
# Algorithms, Pseudocode, and Flowcharts

Before writing a program, you need a clear plan. Programmers use algorithms, pseudocode, and flowcharts to describe solutions before translating them into code. These methods help organize ideas, communicate solutions, and identify mistakes early.

## Learning objectives

By the end of this lesson, you should be able to:

- Explain what an algorithm is.
- Describe the purpose of pseudocode.
- Identify common flowchart symbols.
- Write simple pseudocode and represent an algorithm with a basic flowchart.

## 1. What Is an Algorithm?

An algorithm is a finite sequence of clear, well-defined steps used to solve a problem or complete a task.

Preparing tea is an everyday example. The steps might include filling a kettle, heating the water, placing a tea bag in a cup, pouring the hot water, allowing the tea to brew, removing the tea bag, and serving. The order matters because changing the steps can change the result.

A good algorithm should have the following characteristics:

- **Clarity:** each step is precise and easy to understand.
- **Order:** steps follow a logical sequence.
- **Finiteness:** the algorithm eventually terminates.
- **Correctness:** following the steps produces the expected result for the problem.
- **Effectiveness:** each step is practical and can be carried out.
- **Defined inputs and outputs:** any required information and expected results are identified.

In programming, an algorithm describes how to solve a problem independently of any particular programming language.

## 2. What Is Pseudocode?

Pseudocode describes an algorithm using readable instructions that resemble programming logic. It is not a programming language, has no universally fixed syntax, and does not need a compiler.

Example — adding two numbers:

```text
START

    GET first_number
    GET second_number

    total = first_number + second_number

    DISPLAY total

END
```

Pseudocode lets you focus on the solution rather than programming syntax. You can change the instructions without worrying about the rules of a specific programming language.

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

These keywords are conventions, not reserved words. Different programmers and educational materials may use different terms. Consistency and readability matter more than following a particular set of keywords.

## 3. What Is a Flowchart?

A flowchart is a visual representation of an algorithm. It uses standard shapes and arrows to show the steps of a solution and the order in which they are performed.

Flowcharts are especially useful when a solution contains decisions or repeated operations because they make the program's logic easier to follow.

| Symbol | Name | Purpose |
|---|---|---|
| Oval | Terminator | Shows the start or end of a process |
| Rectangle | Process | Represents an operation or action |
| Parallelogram | Input/Output | Represents receiving or displaying information |
| Diamond | Decision | Represents a condition with possible outcomes, such as Yes or No |
| Arrow | Flow line | Shows the direction of the process |

Each symbol has a specific purpose. Connecting them with arrows makes the sequence of operations clear.

## 4. Example: Area of a Rectangle

Consider a problem that requires calculating the area of a rectangle.

Formula: `Area = Length × Width`

**Requirements:**

- Inputs: length and width.
- Process: multiply length by width.
- Output: display the calculated area.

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
           |
           v
     / GET length /
           |
           v
      / GET width /
           |
           v
[ area = length * width ]
           |
           v
    / DISPLAY area /
           |
           v
        ( END )
```

Both represent the same solution. Pseudocode describes the steps using written instructions, while a flowchart represents them using symbols and arrows.

## 5. Comparing the Methods

| Method | Representation | Main purpose |
|---|---|---|
| Algorithm | Ordered steps | Describes how to solve a problem |
| Pseudocode | Structured plain language | Makes solution logic easier to read and develop |
| Flowchart | Diagram | Shows the sequence of operations and decisions visually |

You do not need to use all three methods for every task. Choose the method that makes the solution easiest to understand and communicate.

## Key takeaways

- An algorithm is a finite sequence of well-defined steps for solving a problem.
- A good algorithm should be clear, ordered, correct, and effective.
- Pseudocode describes an algorithm using readable instructions.
- A flowchart represents an algorithm visually using standard symbols and arrows.
- Flowchart symbols communicate actions, inputs, outputs, and decisions.
- These methods help you plan and understand solutions before writing code.

## Knowledge Check

1. What is an algorithm, and what makes it effective?
2. How is pseudocode different from a programming language?
3. What does a diamond represent in a flowchart?
4. Why might a programmer use a flowchart before writing code?

## Practical Exercises

Complete these exercises without writing C code.

**Exercise 1: Calculate the perimeter**

Write an algorithm for calculating the perimeter of a rectangle using the formula:

```text
Perimeter = 2 × (Length + Width)
```

Identify the inputs, processing steps, and expected output.

**Exercise 2: Write pseudocode**

Write pseudocode for a program that receives three prices, calculates their total, and displays the result.

**Exercise 3: Draw a flowchart**

Create a flowchart for a program that receives a number, checks whether it is greater than zero, displays an appropriate message, and ends.

## Further Reading

- [Flowgorithm](http://www.flowgorithm.org/) — Explore flowcharts and algorithm development.
- [CS Unplugged](https://csunplugged.org/en/) — Practise computational thinking without writing code.

## Next Lesson

In the next lesson, you will explore **[How Programming Languages Are Processed](05-language-processing.md)**. You will learn how assemblers, compilers, and interpreters transform program instructions into forms computers can execute.
