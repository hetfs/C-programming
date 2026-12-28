# Testing and Verification

Testing checks whether a program behaves as expected and catches defects before they grow. A program that compiles is not necessarily correct. Testing belongs in the development process, not only at the end.

## 1. Test Expected Behavior

Start by identifying what the program should do. For each feature, ask:

- What input does it accept?
- What output should it produce?
- What conditions should it handle?
- What should happen when an operation fails?

Write tests around observable behavior rather than implementation details.

## 2. Test Different Input Categories

A useful test suite goes beyond ordinary inputs.

| Category | Purpose | Example |
|---|---|---|
| Normal | Verify expected operation | Convert 25 °C |
| Boundary | Check values at limits | Convert the minimum supported temperature |
| Invalid | Verify error handling | Enter text where a number is expected |

Also consider empty input, missing files, unavailable resources, and unexpected values.

## 3. Unit Testing

Unit tests verify individual functions or small components in isolation.

```c
double result = convert_celsius_to_fahrenheit(0.0);

if (result != 32.0) {
    fprintf(stderr, "Temperature conversion test failed.\n");
    return 1;
}
```

For floating-point calculations, compare with an appropriate tolerance rather than exact equality.

## 4. Integration Testing

Integration tests verify that multiple components work together. For a file-processing application, tests might cover:

- File opening
- Data reading
- Data processing
- Result generation
- Error handling when a file cannot be accessed

## 5. Test Coverage

Coverage describes which parts of a program are exercised by tests:

- **Statement coverage:** which executable statements ran
- **Branch coverage:** which decision outcomes were exercised
- **Function coverage:** which functions were called

High coverage does not guarantee correctness. Tests must also verify that results are meaningful.

## 6. Automate Tests

Automated tests can be run repeatedly and consistently. The course uses CTest with CMake.

```bash
cmake -S . -B build
cmake --build build
ctest --test-dir build --output-on-failure
```

CTest runs the tests registered in the project's CMake configuration.

## 7. Verify Compiler Diagnostics

Compile with warnings enabled and investigate them:

```bash
clang -std=c17 -Wall -Wextra -Wpedantic -Wconversion -Wshadow -c main.c
```

Warnings are useful signals, but their absence does not prove correctness. Where supported, sanitizers help detect memory errors and undefined behavior during testing.

## 8. Test Failure Conditions

Do not test only successful execution. Verify how the program responds when:

- Input is invalid
- A file is unavailable
- Memory allocation fails
- Required arguments are missing
- An operation cannot be completed

A reliable program should fail in a controlled, understandable way.

## 9. Testing Checklist

Before submitting a project:

- Test normal, boundary, and invalid inputs
- Verify expected outputs and error handling
- Run automated tests
- Review compiler warnings and relevant sanitizer findings
- Confirm that tests can be repeated

## Further Reading

- [CMake and CTest Documentation](https://cmake.org/cmake/help/latest/manual/ctest.1.html)
- [Clang Users Manual](https://clang.llvm.org/docs/UsersManual.html)
- [Google Testing Blog](https://testing.googleblog.com/)
