# Secure Coding and Defensive Programming

Secure coding means handling data and resources safely to reduce defects and vulnerabilities. Defensive programming anticipates invalid input, unexpected conditions, and failures. These practices matter even in small programs.

## 1. Validate Input

Never assume input is valid. Check that it has the expected format, falls within acceptable limits, does not exceed available storage, and can be processed safely.

```c
int age;

if (scanf("%d", &age) != 1) {
    fprintf(stderr, "Invalid age.\n");
    return 1;
}
```

`scanf` does not safely handle out-of-range numbers. For robust input handling, read a line with `fgets` and validate it before converting.

## 2. Check Array and Buffer Bounds

Accessing memory outside an object's valid bounds causes undefined behavior and can create security vulnerabilities.

```c
if (index >= 0 && index < array_size) {
    printf("%d\n", values[index]);
}
```

Always verify indexes before accessing arrays, and never assume input will fit into a fixed-size buffer.

## 3. Manage Memory Safely

- Check whether allocation succeeds.
- Access only valid allocated memory.
- Do not use memory after it is released.
- Release memory when it is no longer needed.
- Never free the same allocation twice.

```c
int *values = malloc(10 * sizeof *values);

if (values == NULL) {
    fprintf(stderr, "Memory allocation failed.\n");
    return 1;
}

/* Use the allocated memory. */

free(values);
values = NULL;
```

Memory ownership and lifetime become especially important with pointers and dynamic allocation.

## 4. Handle Errors Explicitly

Functions can fail. Check their return values and respond appropriately.

```c
FILE *file = fopen("data.txt", "r");

if (file == NULL) {
    perror("Unable to open file");
    return 1;
}
```

Do not continue operating on resources that were not successfully acquired. Provide useful error messages without exposing sensitive information.

## 5. Avoid Undefined Behavior

Undefined behavior means the C standard places no requirements on what happens. Common causes include:

- Accessing an array outside its bounds
- Dereferencing an invalid pointer
- Reading an uninitialized variable
- Integer division by zero
- Accessing an object outside its lifetime

## 6. Use Safe Arithmetic

Signed integer overflow is undefined behavior in C. Check values before performing operations that could overflow or produce invalid results. Do not assume a calculation is safe just because its inputs are valid individually.

## 7. Apply the Principle of Least Privilege

Request only the permissions and resources the program needs. Avoid unnecessary access to files, directories, processes, and system resources. Use appropriate file permissions and validate file paths according to the application's requirements.

## 8. Security Review Checklist

Before considering a program complete, ask:

- Are all external inputs validated?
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
