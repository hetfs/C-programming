# Secure Coding and Defensive Programming

Secure coding means handling data and resources safely to reduce defects and security vulnerabilities. Defensive programming anticipates invalid input, unexpected conditions, and failures. These practices matter even in small programs.

Apply each practice as the relevant language feature is introduced. Memory management guidance, for example, becomes especially important when studying pointers and dynamic allocation.

## 1. Validate Input

Never assume input is valid. Check its format, range, length, and whether it can be processed safely.

Checking the return value of `scanf` detects some input failures:

```c
int age;

if (scanf("%d", &age) != 1) {
    fprintf(stderr, "Invalid age.\n");
    return 1;
}
```

However, this check alone does not make all numeric input safe. Converting a number outside the range of the destination type can cause undefined behavior. For robust input handling, read a line with `fgets`, then convert and validate it with a function such as `strtol`.

## 2. Check Array and Buffer Bounds

Accessing an array outside its valid bounds causes undefined behavior and can create security vulnerabilities.

Use an index type and size type consistently:

```c
size_t index = 2;
size_t array_size = sizeof values / sizeof values[0];

if (index < array_size) {
    printf("%d\n", values[index]);
}
```

When an index comes from signed input, validate that it is non-negative before converting it to `size_t`. Never assume input will fit into a fixed-size buffer.

## 3. Manage Memory Safely

When using dynamic memory:

- Check whether allocation succeeds.
- Access only memory within the allocated object.
- Do not use memory after it has been released.
- Release allocated memory when it is no longer needed.
- Do not free the same allocation more than once.

```c
#include <stdio.h>
#include <stdlib.h>

int *values = malloc(10 * sizeof *values);

if (values == NULL) {
    fprintf(stderr, "Memory allocation failed.\n");
    return 1;
}

/* Use the allocated memory. */

free(values);
values = NULL;
```

Setting a pointer to `NULL` after `free` prevents that pointer from retaining the old address. It does not update other pointers that may refer to the same allocation.

Memory ownership and object lifetime become especially important when working with pointers and dynamic allocation.

## 4. Handle Errors Explicitly

Functions can fail. Check their return values and respond appropriately.

```c
#include <stdio.h>

FILE *file = fopen("data.txt", "r");

if (file == NULL) {
    perror("Unable to open file");
    return 1;
}

/* Read or process the file. */

fclose(file);
```

Check the result of operations such as reading, writing, and closing files when their success matters. Do not continue using resources that were not successfully acquired. Provide useful error messages without exposing sensitive information.

## 5. Avoid Undefined Behavior

Undefined behavior means the C standard places no requirements on what happens when a program performs an operation that has undefined behavior.

Common causes include:

- Accessing an array outside its bounds
- Dereferencing an invalid pointer
- Reading an uninitialized automatic variable
- Performing integer division by zero
- Accessing an object outside its lifetime
- Causing signed integer overflow

Write code that stays within the requirements of the C standard.

## 6. Use Safe Arithmetic

Signed integer overflow is undefined behavior in C. Check values before performing operations that could exceed the range of the destination type.

Also check operations such as multiplication when calculating allocation sizes. Valid individual inputs do not guarantee that their combined result can be represented.

## 7. Apply the Principle of Least Privilege

Request only the permissions and resources a program needs. Avoid unnecessary access to files, directories, processes, and system resources.

Use appropriate file permissions and validate file paths according to the application's requirements.

## 8. Security Review Checklist

Before considering a program complete, ask:

- Are external inputs validated?
- Are array and buffer accesses within bounds?
- Are pointers valid before use?
- Are memory allocations checked?
- Are resources released correctly?
- Are errors handled explicitly?
- Can arithmetic operations overflow?
- Does the program avoid undefined behavior?
- Does it request only necessary permissions?

## Further Reading

- [SEI CERT C Coding Standard](https://wiki.sei.cmu.edu/confluence/display/c)
- [CWE: Common Weakness Enumeration](https://cwe.mitre.org/)
- [OWASP Secure Coding Practices](https://owasp.org/www-project-secure-coding-practices-quick-reference-guide/)
