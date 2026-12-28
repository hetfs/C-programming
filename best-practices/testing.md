# Testing and Verification

Testing checks whether a program behaves as expected and helps identify defects before they grow. A program that compiles successfully is not necessarily correct. Testing belongs in the development process, not only at the end.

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

Unit tests verify individual functions or small components independently. For example, a temperature conversion function can be tested with a known input and expected result.

```c
double result = convert_celsius_to_fahrenheit(0.0);
double expected = 32.0;
double tolerance = 0.000001;
double difference = result - expected;

if (difference < 0.0) {
    difference = -difference;
}

if (difference > tolerance) {
    fprintf(stderr, "Temperature conversion test failed.\n");
    return 1;
}
```

For floating-point calculations, compare results using an appropriate tolerance rather than exact equality. Choose the tolerance based on the expected precision and scale of the calculation.

## 4. Integration Testing

Integration tests verify that multiple components work together. For a file-processing application, tests might cover:

- File opening
- Data reading
- Data processing
- Result generation
- Error handling when a file cannot be accessed

## 5. Test Coverage

Coverage describes which parts of a program are exercised by tests. Common forms include:

- **Statement coverage:** which executable statements ran
- **Branch coverage:** which decision outcomes were exercised
- **Function coverage:** which functions were called

High coverage does not guarantee correctness. Tests must also verify that results are meaningful and that important failure conditions are handled.

## 6. Automate Tests

Automated tests can be run repeatedly and consistently. The course uses CTest with CMake to organize and execute project tests.

```bash
cmake -S . -B build
cmake --build build
ctest --test-dir build --output-on-failure
```

CTest runs the tests registered in the project's CMake configuration. It does not automatically create tests or guarantee that every program behavior is covered.

## 7. Verify Compiler Diagnostics

Compile with warnings enabled and investigate them:

```bash
clang -std=c17 -Wall -Wextra -Wpedantic -Wconversion -Wshadow -c main.c
```

Warnings are useful signals, but their absence does not prove correctness. Understand each warning and correct the underlying issue rather than suppressing diagnostics without justification.

Where supported, sanitizers can help detect memory errors and certain forms of undefined behavior during testing.

## 8. Test Failure Conditions

Do not test only successful execution. Verify how the program responds when:

- Input is invalid
- A file is unavailable
- Memory allocation fails
- Required arguments are missing
- An operation cannot be completed

A reliable program should fail in a controlled and understandable way.

## 9. Testing Checklist

Before submitting a project:

- Test normal, boundary, and invalid inputs
- Verify expected outputs and error handling
- Run automated tests
- Review compiler warnings
- Investigate relevant sanitizer findings
- Confirm that tests can be repeated

## Further Reading

- [CMake and CTest Documentation](https://cmake.org/cmake/help/latest/manual/ctest.1.html)
- [Clang Users Manual](https://clang.llvm.org/docs/UsersManual.html)
- [Google Testing Blog](https://testing.googleblog.com/)
