
# 01: Structures in C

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
```

This works for one student. However, managing several students would require many separate variables.

A structure groups these related values into one object.

## 2. Defining a structure

Use the `struct` keyword to define a structure type.

```c
struct student {
    char name[50];
    int age;
    double score;
};
```

This definition introduces a structure type with three members.

- `name` stores a character array.
- `age` stores an integer.
- `score` stores a floating-point value.

The identifier `student` is the structure tag. The members describe the data each structure object contains.

The semicolon after the closing brace is required.

**Important:** Defining a structure type does not create a structure variable. It describes the layout and members of objects that can be declared using that type.

## 3. Declaring structure variables

After defining a structure type, declare variables using the `struct` keyword and its tag.

```c
#include <stdio.h>

struct student {
    char name[50];
    int age;
    double score;
};

int main(void)
{
    struct student first_student;

    return 0;
}
```

The declaration:

```c
struct student first_student;
```

creates a structure object named `first_student`.

The object contains storage for all three members.

You can declare multiple variables of the same structure type:

```c
struct student first_student;
struct student second_student;
```

Each variable has its own members and stores its own values.

## 4. Initializing structure variables

You can initialize a structure when declaring it.

```c
struct student first_student = {
    "Ama",
    20,
    95.5
};
```

The values are assigned to members in the order they appear in the structure definition.

C also supports designated initializers. They identify members by name.

```c
struct student first_student = {
    .name = "Ama",
    .age = 20,
    .score = 95.5
};
```

Designated initializers make the relationship between values and members explicit.

You can omit members from an initializer. Members not explicitly initialized are initialized to zero values appropriate for their types.

For example:

```c
struct student first_student = {
    .name = "Ama"
};
```

Here, `age` and `score` are initialized to zero.

This behavior applies to objects initialized using an initializer list. It does not mean that an uninitialized automatic structure variable automatically contains zero values.

## 5. Accessing structure members

Use the **dot operator (`.`)** to access a member of a structure object.

```c
#include <stdio.h>

struct student {
    char name[50];
    int age;
    double score;
};

int main(void)
{
    struct student first_student = {
        .name = "Ama",
        .age = 20,
        .score = 95.5
    };

    printf("Name: %s\n", first_student.name);
    printf("Age: %d\n", first_student.age);
    printf("Score: %.2f\n", first_student.score);

    return 0;
}
```

Output:

```text
Name: Ama
Age: 20
Score: 95.50
```

The expression `first_student.name` accesses the `name` member.

Similarly:

- `first_student.age` accesses the age.
- `first_student.score` accesses the score.

You can also modify members after declaring a structure variable.

```c
first_student.age = 21;
first_student.score = 97.0;
```

The assignment changes the corresponding members of that structure object.

A structure member can be accessed and modified like an ordinary object of its declared type, subject to the normal rules of that type.

## 6. Structure assignment

Unlike arrays, structure objects of the same structure type can be assigned directly.

```c
struct student first_student = {
    .name = "Ama",
    .age = 20,
    .score = 95.5
};

struct student second_student;

second_student = first_student;
```

The assignment copies the value of each member from `first_student` to `second_student`.

After the assignment, both objects contain the same member values.

However, they remain separate structure objects. Changing a member in one does not change the corresponding member in the other.

```c
second_student.age = 22;
```

This does not change `first_student.age`.

**Note:** Structure assignment copies member values. If a structure contains pointers, the pointer values are copied, not the dynamically allocated objects they point to. This distinction becomes important when working with dynamic memory and ownership.

## 7. Structures and functions

Structures can be passed to functions and returned from functions.

### Passing a structure to a function

A structure passed by value is copied into the function parameter.

```c
#include <stdio.h>

struct student {
    char name[50];
    int age;
    double score;
};

void print_student(struct student student)
{
    printf("Name: %s\n", student.name);
    printf("Age: %d\n", student.age);
    printf("Score: %.2f\n", student.score);
}

int main(void)
{
    struct student first_student = {
        .name = "Ama",
        .age = 20,
        .score = 95.5
    };

    print_student(first_student);

    return 0;
}
```

The function receives a copy of the structure.

Changes to the parameter do not modify the original structure object.

### Passing a pointer to a structure

For larger structures, or when a function needs to modify the original object, you can pass a pointer.

```c
#include <stdio.h>

struct student {
    char name[50];
    int age;
    double score;
};

void update_score(struct student *student, double new_score)
{
    student->score = new_score;
}

int main(void)
{
    struct student first_student = {
        .name = "Ama",
        .age = 20,
        .score = 95.5
    };

    update_score(&first_student, 98.0);

    printf("Updated score: %.2f\n", first_student.score);

    return 0;
}
```

Output:

```text
Updated score: 98.00
```

The function receives the address of the original structure object.

It can therefore modify the original object's members through the pointer.

## 8. The structure pointer operator

When you have a pointer to a structure, use the **arrow operator (`->`)** to access its members.

```c
student->score
```

This is equivalent to:

```c
(*student).score
```

The parentheses are important because the member access operator has higher precedence than the dereference operator.

Compare the two forms:

| Expression | Meaning |
| ---------- | ------- |
| `first_student.score` | Access a member through a structure object |
| `student->score` | Access a member through a pointer to a structure |
| `(*student).score` | Dereference the pointer, then access the member |

Use `.` with structure objects and `->` with pointers to structures.

The pointer must refer to a valid structure object before you access its members.

## 9. Structures and arrays

Structures and arrays solve different problems.

An array stores multiple elements of the same type. A structure groups related members that may have different types.

Consider these declarations:

```c
int scores[3] = {95, 88, 92};
```

The array stores three integer values.

A structure can represent a student:

```c
struct student {
    char name[50];
    int age;
    double score;
};
```

The structure stores different kinds of information about one student.

You can also declare an array of structures:

```c
struct student students[3] = {
    {"Ama", 20, 95.5},
    {"Kojo", 21, 88.0},
    {"Abena", 19, 92.0}
};
```

Each array element is a separate structure object.

Access individual members using an array index and the dot operator:

```c
printf("%s\n", students[0].name);
printf("%.2f\n", students[1].score);
```

Output:

```text
Ama
88.00
```

Arrays of structures are useful when an application needs to manage multiple records of the same type.

## 10. Complete example: Student records

The following program uses an array of structures to store and display student records.

```c
#include <stdio.h>

struct student {
    char name[50];
    int age;
    double score;
};

void print_student(const struct student *student)
{
    printf("Name: %s\n", student->name);
    printf("Age: %d\n", student->age);
    printf("Score: %.2f\n", student->score);
}

int main(void)
{
    struct student students[3] = {
        {"Ama", 20, 95.5},
        {"Kojo", 21, 88.0},
        {"Abena", 19, 92.0}
    };

    for (size_t i = 0; i < 3; i++) {
        print_student(&students[i]);
        printf("\n");
    }

    return 0;
}
```

Output:

```text
Name: Ama
Age: 20
Score: 95.50

Name: Kojo
Age: 21
Score: 88.00

Name: Abena
Age: 19
Score: 92.00
```

The program demonstrates several concepts:

- `struct student` defines a type for student records.
- `students` is an array containing three structure objects.
- `students[i]` accesses one structure object.
- `&students[i]` passes the address of that object.
- `const struct student *student` prevents the function from modifying the structure through that pointer.
- `student->name` and the other arrow expressions access members through the pointer.

The function accepts a pointer instead of copying the complete structure. It also uses `const` because displaying a student does not require modifying the record.

The program uses `size_t` for the array index. The `<stddef.h>` header explicitly declares `size_t`; alternatively, `<stdio.h>` provides it through its standard declarations on conforming implementations. For code that wants to include the defining header directly, add:

```c
#include <stddef.h>
```

## 11. Common mistakes

| Mistake | Explanation |
| ------- | ----------- |
| Forgetting the semicolon after a structure definition | A structure definition requires a terminating semicolon. |
| Using a structure tag without `struct` | A tag does not automatically become a typedef name. |
| Using `->` with a structure object | Use `.` when accessing members through an object. |
| Using `.` with a structure pointer | Use `->`, or dereference the pointer first. |
| Accessing an uninitialized member | Initialize the structure before relying on its member values. |
| Dereferencing a null or invalid pointer | Ensure a structure pointer refers to a valid object before accessing members. |
| Assuming structure assignment performs a deep copy | Pointer members are copied as pointer values, not as dynamically allocated data. |
| Comparing structures with `==` | C does not provide built-in whole-structure equality comparison. Compare the required members individually. |

## 12. Practical exercises

Complete these exercises to reinforce your understanding.

1. Define a `struct book` with members for a title, author, and publication year.
2. Declare and initialize two book variables.
3. Display the members of each book.
4. Modify the publication year of one book.
5. Assign one book structure to another and explain what is copied.
6. Create an array containing five student structures.
7. Write a function that displays a student using a pointer to a constant structure.
8. Write a function that updates a student's score through a structure pointer.
9. Explain the difference between the dot and arrow operators.
10. Explain why copying a structure containing a pointer does not duplicate the pointed-to allocation.

## Knowledge check

1. What problem do structures solve?
2. Which keyword is used to define a structure type?
3. What is the difference between a structure tag and a structure variable?
4. Which operator accesses a member through a structure object?
5. Which operator accesses a member through a structure pointer?
6. Can two variables of the same structure type be assigned directly?
7. What happens when a structure containing a pointer is assigned to another structure?
8. Can C compare two complete structures using the equality operator?
9. What is the difference between passing a structure by value and passing a pointer to it?
10. How does an array of structures differ from a structure containing an array?

## Completion

Before moving on, make sure you can define a structure, initialize its members, access its data, and pass it to a function.

You should also understand the difference between structure assignment, array assignment, and copying pointer values.

Structures provide a foundation for representing records and designing larger C applications. They will become especially useful when you organize related data into reusable components.

## Next lesson

In the next lesson, you will explore **Structure Arrays and Nested Structures**. You will learn to represent collections of records, group structures inside other structures, and organize more complex data.
