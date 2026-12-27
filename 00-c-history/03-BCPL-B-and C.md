# BCPL, B, and C: How C Evolved

C developed through several stages of programming language design. BCPL and B are two important predecessors that help explain why C was created and what made it different.

## Learning objectives

By the end of this lesson, you should be able to:

- Identify the creators of BCPL, B, and C.
- Explain how the three languages are related.
- Describe the main differences between them.
- Explain what C improved over its predecessors.

## 1. BCPL: An Early Foundation

BCPL stands for **Basic Combined Programming Language**. It was designed by **Martin Richards** in 1967 for systems programming and compiler development.

BCPL was simple and general-purpose, with a small set of features rather than many built-in data types. It influenced the design of B.

## 2. B: A Simpler Systems Language

B was developed by **Ken Thompson** at Bell Labs around 1969. It was influenced by BCPL and used in early Unix development.

B was compact, but its limited data type support made it less suitable as systems software became more demanding. This helped create the need for a more capable language.

## 3. C: Building on B

C was developed by **Dennis Ritchie** at Bell Labs around 1972. It extended B with features that made systems programming more practical:

- Data types such as `char`, `int`, and `float`
- More expressive operators and expressions
- Pointers for working with memory addresses
- Better support for structured programming
- More flexible ways to organize programs

These features made C suitable for operating systems, compilers, and other systems software.

## 4. Comparing the Three Languages

| Language | Creator | Approximate date | Main contribution |
|---|---|---|---|
| BCPL | Martin Richards | 1967 | Foundation for later systems languages |
| B | Ken Thompson | 1969 | Simplified systems programming |
| C | Dennis Ritchie | 1972 | Added data types and stronger systems programming capabilities |

The relationship can be summarized as:

```text
BCPL
  |
  v
  B
  |
  v
  C
```

This is a simplified representation of their historical influence, not a complete description of every design decision.

## 5. Why These Differences Matter

C retained the ability to work close to computer hardware while introducing features that made programs more expressive.

For example, C lets a programmer declare different types of data:

```c
int age = 25;
char grade = 'A';
float temperature = 28.5f;
```

These declarations tell the compiler what kind of values the program will work with.

## Key takeaways

- BCPL influenced B, and B influenced C.
- BCPL was designed by Martin Richards.
- B was developed by Ken Thompson.
- C was developed by Dennis Ritchie.
- C introduced stronger data type support and other improvements that made it useful for systems programming.

## Knowledge Check

1. Who developed B, and who developed C?
2. What was one important improvement C introduced over B?
3. How are BCPL, B, and C historically related?

## Practical Activity

Draw a simple diagram showing the relationship between BCPL, B, and C. Under each language, write its creator, approximate development year, and one important contribution.

## Further Reading

- "The Development of the C Language — Dennis Ritchie" (https://www.bell-labs.com/usr/dmr/www/chist.html)
- "BCPL: The Language and Its Compiler" (https://www.cl.cam.ac.uk/~mr10/)

## Next Lesson

In the next lesson, we will explore how C became closely connected to Unix and helped make operating systems more portable.
