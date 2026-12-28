# Problem-Solving and Computational Thinking

Before writing a program, it is important to understand the problem you want to solve. Computational thinking is an approach to solving problems by breaking them into manageable parts, identifying patterns, focusing on relevant information, and developing logical solutions.

These techniques help programmers understand problems and plan solutions before writing code. You can practise computational thinking without using a computer or writing code.

## Learning objectives

By the end of this lesson, you should be able to:

- Explain computational thinking.
- Break a problem into smaller tasks.
- Recognise patterns and focus on relevant information.
- Identify inputs, processes, outputs, and constraints.
- Explain why planning matters before coding.

## 1. Understanding a Problem

The first step in problem-solving is understanding what needs to be achieved. Before deciding how to solve a problem, identify the information available, the expected result, and any conditions that must be satisfied.

Example: calculate a student's average score across three subjects.

| Element | Description |
|---|---|
| Inputs | Three subject scores |
| Process | Add the scores and divide the total by three |
| Output | The average score |

Before developing a solution, ask:

- What information is needed?
- What operations must be performed?
- What result should be produced?
- Are there any conditions or restrictions?

Understanding these details helps prevent incorrect assumptions and unnecessary work.

## 2. Decomposition

Decomposition means breaking a complex problem into smaller, manageable tasks. Each task can then be understood and solved independently before combining the results.

For the average-score problem:

1. Receive the three scores.
2. Calculate the total.
3. Calculate the average.
4. Display the result.

Each task is easier to understand, implement, and test than the complete problem.

Decomposition also makes it easier to identify where a problem occurs when something does not work as expected.

## 3. Pattern Recognition

Pattern recognition means identifying similarities between problems or tasks. Recognising these similarities helps programmers apply existing solutions to new problems.

Consider calculating averages:

- Calculate the average of three scores.
- Calculate the average of five scores.
- Calculate the average of ten scores.

Although the number of scores changes, the general approach remains the same: calculate the total and divide it by the number of values.

Recognising this pattern helps programmers develop reusable solutions instead of starting from scratch each time.

## 4. Abstraction

Abstraction means focusing on the information needed to solve a problem while ignoring details that are not relevant to the solution.

Consider a program that calculates the area of a rectangle. The important information includes:

- Length
- Width
- The formula for calculating the area

Details such as the rectangle's colour, location, or material are unnecessary for this calculation.

Abstraction helps programmers avoid unnecessary complexity and concentrate on the essential parts of a problem.

## 5. Constraints

Constraints are conditions or restrictions that affect how a problem can be solved. Identifying them early helps programmers develop solutions that behave correctly under the required conditions.

For a rectangle-area program, length and width must not be negative.

Consider these questions:

- What values are allowed?
- What happens when input is missing or invalid?
- Are there limits on the input values?
- What should happen when a constraint is not satisfied?

For example, a program that calculates an average may need to reject invalid scores or handle a situation where no scores are provided.

Thinking about constraints before implementation helps produce more reliable programs.

## 6. Putting It Together

The following table summarises the main computational thinking techniques and the role of constraints in problem-solving.

| Concept | Purpose |
|---|---|
| Decomposition | Break a problem into smaller tasks |
| Pattern recognition | Identify similarities between problems |
| Abstraction | Focus on relevant information |
| Constraints | Recognise rules and restrictions that affect a solution |

Example: consider a Celsius-to-Fahrenheit converter.

Before writing code, identify:

- **Input:** Temperature in Celsius.
- **Process:** Apply the conversion formula: `(Celsius × 9 / 5) + 32`.
- **Output:** Temperature in Fahrenheit.
- **Constraints:** Determine which input values are acceptable for the intended application.

By identifying these elements first, you can understand the problem and plan a solution before choosing a programming language.

## Key takeaways

- Understand a problem before attempting to solve it.
- Decomposition makes complex problems easier to manage.
- Pattern recognition helps identify similarities and reusable solutions.
- Abstraction keeps attention on relevant information.
- Constraints define conditions and restrictions that a solution must satisfy.
- Computational thinking helps programmers plan and organise solutions before writing code.

## Knowledge Check

1. What does decomposition mean?
2. How does abstraction help keep a solution focused?
3. Why should programmers identify constraints before implementing a solution?

## Practical Exercises

Complete these without writing code.

**Exercise 1: Plan a shopping task**  
Imagine buying five items from a shop. Break the task into smaller steps and identify the information and restrictions you need to consider.

**Exercise 2: Analyse a simple problem**  
A program should calculate the area of a rectangle. Identify the required inputs, the calculation, the expected output, and two constraints.

## Further Reading

- [CS Unplugged](https://csunplugged.org/en/) Explore computational thinking through practical activities.
- [BBC Bitesize: Computational Thinking](https://www.bbc.co.uk/bitesize/topics/z7tp34j) Learn about computational thinking concepts.

## Next Lesson

In the next lesson, you will explore **[Levels of Programming Languages](03-language-levels.md)**. You will learn how programming languages differ in their relationship with computer hardware and why C provides both high-level programming features and low-level control.
