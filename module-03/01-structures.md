# Structures in C

A C program often needs to work with several values that describe the same thing.

For example, a student record may contain a name, an age, and a score. You could store these values in separate variables, but managing them individually becomes difficult as a program grows.

C provides **structures** to group related values into one object.

A structure allows you to define a type that contains multiple members. Each member can have a different data type.

## Learning objectives

By the end of this lesson, you should be able to:

- Explain what a structure is and why it is useful.
- Define a structure type using the `struct` keyword.
- Declare and initialize structure variables.
- Access and modify structure members.
- Copy structures and compare their behavior with arrays.
- Pass structures to functions.
- Use pointers to access structure members.
- Apply structures to represent related data.

## 1. What is a structure?

A structure is a user-defined type that groups related members under one name.

Consider a student record with these properties:

| Member | Data type | Purpose |
| ------ | --------- | ------- |
| `name` | `char` array | Stores the student's name |
| `age` | `int` | Stores the student's age |
| `score` | `double` | Stores the student's score |

Without a structure, you might declare separate variables:

```c
char student_name[50] = "Ama";
int student_age = 20;
double student_score = 95.5;
