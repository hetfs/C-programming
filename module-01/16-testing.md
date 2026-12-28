# Testing

Verify that a program behaves as expected and find defects early.

## Learning Objectives

By the end of this lesson, you should be able to:

- Explain why compiling successfully does not prove correctness.
- Select normal, boundary, invalid, and error-condition test cases.
- Write unit tests for C functions.
- Distinguish unit, integration, and system testing.
- Install CMake and Ninja and automate tests with CTest.
- Investigate test failures and understand the limitations of test coverage.

## Prerequisites

- [Header and Source Files](14-header-source-files.md)
- [Arguments, Input Validation, and Exit Status](15-arguments-validation.md)

## Why Test?

The compiler checks whether source code follows the language rules and can be translated by the compiler. It does not prove that the resulting program produces correct results.

Testing checks how a program behaves when it runs.

A test provides an input, defines the expected behavior, and compares that expectation with the observed result.

- A test passes when the observed behavior meets the expectation.
- A test fails when the observed behavior does not meet the expectation.

Testing helps identify defects before they become harder to investigate or affect users.

### Types of Tests

Different testing levels examine different parts of a program.

| Test Type | What It Checks | Unit Converter Example |
|---|---|---|
| Unit | A small, isolated part of a program, usually a function | Test `celsius_to_fahrenheit` with known values. |
| Integration | Multiple components working together | Run the converter and verify its command-line output. |
| System | The complete application in its intended environment | Build and run the converter on each supported platform. |

A small project can use unit and integration tests without requiring a large testing framework.

## Choose Test Cases

Do not test only ordinary inputs. Include cases that exercise expected behavior, important boundaries, and failure conditions.

| Category | Input | Expected Behavior |
|---|---|---|
| Normal | `c-to-f 25` | Display `77.00`. |
| Normal | `f-to-c 77` | Display `25.00`. |
| Boundary | `c-to-f -273.15` | Accept the value. |
| Boundary | `f-to-c -459.67` | Accept the value. |
| Below Boundary | `c-to-f -300` | Reject the value. |
| Invalid | `c-to-f abc` | Reject non-numeric input. |
| Invalid | `c-to-f 25abc` | Reject trailing characters. |
| Error Condition | `k-to-c 25` | Reject the unsupported conversion. |
| Error Condition | No arguments | Display usage information and return a failure status. |

A boundary test checks behavior at or near an important limit.

For example, `-273.15` degrees Celsius represents absolute zero. The converter should accept that value and reject temperatures below it.

Testing different categories helps reveal defects that ordinary inputs might not expose.

## Write a Unit Test

A unit test checks a small part of a program independently of the complete application.

You can test the conversion functions without launching the converter.

In the `unit-converter` folder created in Lesson 14, create a `tests` directory and add `test_convert.c`:

```text
unit-converter/
├── main.c
├── convert.c
├── convert.h
└── tests/
    └── test_convert.c
```

Add the following test program:

```c
#include <stdio.h>
#include <stdlib.h>

#include "convert.h"

static int check_conversion(const char *name, double actual, double expected)
{
    const double tolerance = 0.000001;
    double difference = actual - expected;

    if (difference < 0.0) {
        difference = -difference;
    }

    /* This condition also causes NaN results to fail. */
    if (!(difference <= tolerance)) {
        fprintf(stderr, "FAIL: %s (expected %.6f, received %.6f)\n",
                name, expected, actual);
        return 0;
    }

    printf("PASS: %s\n", name);
    return 1;
}

int main(void)
{
    int failures = 0;

    failures += !check_conversion("0 C to F",
                                  celsius_to_fahrenheit(0.0), 32.0);

    failures += !check_conversion("25 C to F",
                                  celsius_to_fahrenheit(25.0), 77.0);

    failures += !check_conversion("-40 C to F",
                                  celsius_to_fahrenheit(-40.0), -40.0);

    failures += !check_conversion("32 F to C",
                                  fahrenheit_to_celsius(32.0), 0.0);

    failures += !check_conversion("77 F to C",
                                  fahrenheit_to_celsius(77.0), 25.0);

    failures += !check_conversion("-40 F to C",
                                  fahrenheit_to_celsius(-40.0), -40.0);

    if (failures > 0) {
        fprintf(stderr, "%d test(s) failed.\n", failures);
        return EXIT_FAILURE;
    }

    puts("All conversion tests passed.");
    return EXIT_SUCCESS;
}
```

The test program calls each conversion function with known inputs and compares the actual results with expected values.

### Understanding the Comparison

Floating-point calculations can produce small representation and rounding differences. Therefore, these tests use a **tolerance** rather than requiring exact equality.

The tolerance defines the maximum acceptable difference between the actual and expected values.

The comparison:

```c
if (!(difference <= tolerance))
```

also rejects NaN results. A comparison involving NaN is false, so negating the condition makes the test fail.

The `check_conversion` function returns:

- `1` when the test passes.
- `0` when the test fails.

The `main` function counts failed tests and returns:

- `EXIT_SUCCESS` when all tests pass.
- `EXIT_FAILURE` when one or more tests fail.

The test program is deliberately simple. It provides enough functionality for this project without introducing an external testing framework.

### Compile and Run the Unit Test Manually

Before automating the tests, compile and run the test program directly.

**Linux and macOS:**

```bash
clang -std=c17 -Wall -Wextra -Wpedantic -I. tests/test_convert.c convert.c -o test_convert
./test_convert
```

**Windows (PowerShell 7):**

```powershell
clang -std=c17 -Wall -Wextra -Wpedantic -I. tests/test_convert.c convert.c -o test_convert.exe
.\test_convert.exe
```

The `-I.` option tells the compiler to search the current directory for project headers such as `convert.h`.

You should see output similar to:

```text
PASS: 0 C to F
PASS: 25 C to F
PASS: -40 C to F
PASS: 32 F to C
PASS: 77 F to C
PASS: -40 F to C
All conversion tests passed.
```

This manual command helps you understand how a test works. As a project grows, however, running and maintaining individual compiler commands becomes inconvenient.

CMake and CTest help automate the build and testing process.

## Install CMake and Ninja

The automated testing exercises use three tools:

- **CMake:** Configures a project and generates build files for a selected build system.
- **Ninja:** Executes the build instructions generated by CMake.
- **CTest:** Runs the tests registered in the CMake project. CTest is included with CMake and does not require a separate installation.

### CMake Version Requirement

The course requires **CMake 3.21 or newer**. This is the minimum supported version, not the recommended installation version.

Install a current stable CMake release for your operating system. Avoid release candidates and development builds.

Use the official [CMake downloads page](https://cmake.org/download/) to check available releases and obtain the appropriate installer.

### Linux

Install Ninja using your distribution's package manager.

**Ubuntu and Debian:**

```bash
sudo apt update
sudo apt install ninja-build
```

**Arch Linux:**

```bash
sudo pacman -Syu ninja
```

**Fedora:**

```bash
sudo dnf install ninja-build
```

For CMake, first check whether your distribution provides a version that meets the course requirement.

If the available version is older than 3.21, or you want a newer stable release, use the official [CMake downloads page](https://cmake.org/download/).

Choose the Linux binary distribution that matches your system architecture and follow its installation instructions.

### macOS

Homebrew can install CMake and Ninja.

If Homebrew is not installed, follow the instructions at [brew.sh](https://brew.sh/).

Update Homebrew and install both tools:

```bash
brew update
brew install cmake ninja
```

Check the installed CMake version. If Homebrew does not provide a version that meets the course requirement, use the official [CMake downloads page](https://cmake.org/download/).

### Windows (PowerShell 7)

Use WinGet to install CMake and Ninja.

Install CMake:

```powershell
winget install --id Kitware.CMake --exact
```

Install Ninja:

```powershell
winget install --id Ninja-build.Ninja --exact
```

Open a new PowerShell 7 terminal after installation so it loads the updated environment variables.

Check the installed CMake version. If WinGet provides a version older than 3.21, use the official [CMake downloads page](https://cmake.org/download/).

### Verify the Installation

Open a new terminal and run:

```bash
cmake --version
ninja --version
ctest --version
```

Each command should display its installed version.

Confirm that:

- CMake is a stable release and version 3.21 or newer.
- Ninja displays its installed version.
- CTest is available and displays its version.

If a command is not recognized, check that its installation directory is included in your `PATH`, then reopen the terminal.

You are now ready to configure, build, and test the Unit Converter project.

## Automate Tests with CMake and CTest

The tools have separate responsibilities:

| Tool | Responsibility |
|---|---|
| CMake | Configures the project and generates build files. |
| Ninja | Executes the generated build instructions. |
| CTest | Runs registered tests and reports their results. |

CTest does not automatically discover every possible test. Tests must be registered in the CMake configuration.

### Create CMakeLists.txt

In the `unit-converter` folder, create a file named `CMakeLists.txt`:

```cmake
cmake_minimum_required(VERSION 3.21)

project(UnitConverter LANGUAGES C)

set(CMAKE_C_STANDARD 17)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_C_EXTENSIONS OFF)

add_executable(converter
    main.c
    convert.c
)

if(CMAKE_C_COMPILER_ID MATCHES "Clang|GNU")
    target_compile_options(converter
        PRIVATE
            -Wall
            -Wextra
            -Wpedantic
    )
endif()

include(CTest)

if(BUILD_TESTING)
    add_executable(test_convert
        tests/test_convert.c
        convert.c
    )

    target_include_directories(test_convert
        PRIVATE "${CMAKE_CURRENT_SOURCE_DIR}"
    )

    if(CMAKE_C_COMPILER_ID MATCHES "Clang|GNU")
        target_compile_options(test_convert
            PRIVATE
                -Wall
                -Wextra
                -Wpedantic
        )
    endif()

    add_test(
        NAME conversion_functions
        COMMAND test_convert
    )

    add_test(
        NAME celsius_to_fahrenheit
        COMMAND converter c-to-f 25.0
    )

    set_tests_properties(
        celsius_to_fahrenheit
        PROPERTIES PASS_REGULAR_EXPRESSION "Result: 77\\.00"
    )

    add_test(
        NAME fahrenheit_to_celsius
        COMMAND converter f-to-c 77.0
    )

    set_tests_properties(
        fahrenheit_to_celsius
        PROPERTIES PASS_REGULAR_EXPRESSION "Result: 25\\.00"
    )

    add_test(
        NAME rejects_invalid_number
        COMMAND converter c-to-f abc
    )

    add_test(
        NAME rejects_below_absolute_zero
        COMMAND converter c-to-f -300
    )

    add_test(
        NAME rejects_unsupported_conversion
        COMMAND converter k-to-c 25
    )

    add_test(
        NAME rejects_missing_arguments
        COMMAND converter
    )

    set_tests_properties(
        rejects_invalid_number
        rejects_below_absolute_zero
        rejects_unsupported_conversion
        rejects_missing_arguments
        PROPERTIES WILL_FAIL TRUE
    )
endif()
```

This configuration defines two executable targets:

- `converter` builds the application from `main.c` and `convert.c`.
- `test_convert` builds the unit test program with the conversion functions.

### Understand the Configuration

The C standard settings request C17 and disable compiler extensions:

```cmake
set(CMAKE_C_STANDARD 17)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_C_EXTENSIONS OFF)
```

The `add_executable` commands define the application and test targets.

The `target_include_directories` command makes the project root available when the test source includes `convert.h`.

The compiler warning options are attached to individual targets with `target_compile_options`. The compiler ID check prevents Clang and GCC-specific warning flags from being passed to unsupported compilers.

The `include(CTest)` command makes CTest available and provides the `BUILD_TESTING` option. When testing is enabled, the configuration registers tests with `add_test`.

### Understand the Registered Tests

The configuration registers seven tests:

| Test | Type | What It Verifies |
|---|---|---|
| `conversion_functions` | Unit | The conversion functions return expected results. |
| `celsius_to_fahrenheit` | Integration | The application converts Celsius to Fahrenheit. |
| `fahrenheit_to_celsius` | Integration | The application converts Fahrenheit to Celsius. |
| `rejects_invalid_number` | Integration | The application rejects non-numeric input. |
| `rejects_below_absolute_zero` | Integration | The application rejects temperatures below absolute zero. |
| `rejects_unsupported_conversion` | Integration | The application rejects an unsupported conversion. |
| `rejects_missing_arguments` | Integration | The application rejects missing command-line arguments. |

The successful command-line tests use `PASS_REGULAR_EXPRESSION` to check for expected output.

For example:

```cmake
set_tests_properties(
    celsius_to_fahrenheit
    PROPERTIES PASS_REGULAR_EXPRESSION "Result: 77\\.00"
)
```

This tells CTest that the test passes when the program output contains the specified text.

The invalid-input tests use:

```cmake
PROPERTIES WILL_FAIL TRUE
```

This tells CTest to treat a nonzero exit status as the expected result.

**Important:** These failure tests verify the exit status. They do not independently verify the exact error message. A program could return a failure status for the wrong reason and still satisfy this particular check.

More detailed tests can verify error output and other expected behavior.

### Configure and Build

Run these commands from the `unit-converter` folder.

**Linux and macOS:**

```bash
cmake -S . -B build -G Ninja \
  -DCMAKE_C_COMPILER=clang \
  -DCMAKE_BUILD_TYPE=Debug

cmake --build build
```

**Windows (PowerShell 7):**

The course uses llvm-mingw. Its compiler target must match the Windows architecture selected during Lesson 08.

For an x86-64 Windows installation:

```powershell
cmake -S . -B build -G Ninja `
  -DCMAKE_C_COMPILER=C:/Tools/llvm-mingw/bin/x86_64-w64-mingw32-clang.exe `
  -DCMAKE_BUILD_TYPE=Debug

cmake --build build
```

For Windows on ARM, select the corresponding `aarch64-w64-mingw32-clang.exe` compiler instead.

The compiler path assumes the llvm-mingw installation location established in Lesson 08. Adjust it if you installed llvm-mingw elsewhere.

The commands use these options:

| Option | Purpose |
|---|---|
| `-S .` | Identifies the current directory as the source directory. |
| `-B build` | Uses `build` as the build directory. |
| `-G Ninja` | Selects Ninja as the build system. |
| `-DCMAKE_C_COMPILER=...` | Selects the C compiler. |
| `-DCMAKE_BUILD_TYPE=Debug` | Selects the Debug build configuration for Ninja. |
| `cmake --build build` | Builds the configured project. |

If Ninja is not installed, omit `-G Ninja` and let CMake select an available generator.

CMake stores configuration details in the build directory. If you need to change the compiler or generator after the first configuration, use a fresh build directory rather than trying to reuse the existing configuration.

### Run the Tests

After the build succeeds, run:

**Linux, macOS, and Windows (PowerShell 7):**

```bash
ctest --test-dir build --output-on-failure
```

The `--test-dir` option identifies the build directory containing the registered tests. The `--output-on-failure` option displays test output when a test fails.

You should see a summary similar to:

```text
100% tests passed, 0 tests failed out of 7
```

The exact output and execution time depend on your environment.

### Run Selected Tests

You do not always need to run the entire test suite. CTest provides options for selecting tests and inspecting their output.

Run tests whose names match a pattern with `-R`:

```bash
ctest --test-dir build -R conversion
```

Add `-V` for more detailed output:

```bash
ctest --test-dir build -V
```

A successful test run means the registered checks passed. It does not prove that every possible input or behavior is correct.

## Understand Test Coverage

**Test coverage** describes which parts of a program are exercised by a test suite.

Common forms include:

- **Function coverage:** Whether functions were called.
- **Statement coverage:** Whether executable statements ran.
- **Branch coverage:** Whether decision outcomes, such as both sides of an `if` statement, were exercised.

Coverage can help reveal untested code, but high coverage does not guarantee correctness.

For example, a test suite might call every function but never check whether those functions return the correct values. That suite can have high function coverage and still miss serious defects.

Focus on meaningful test cases rather than trying to achieve a coverage percentage without considering what the tests verify.

## Review Compiler Diagnostics

Testing should include reviewing compiler warnings.

Continue compiling with warnings enabled:

```bash
clang -std=c17 -Wall -Wextra -Wpedantic main.c convert.c -o converter
```

Warnings can identify suspicious code and potential defects. Investigate them instead of ignoring or suppressing them without a clear reason.

Some compilers also support **sanitizers**, which can detect certain runtime problems, such as memory errors and some forms of undefined behavior. You will explore these tools in later modules when you study memory and debugging.

## Common Mistakes

- Testing only normal inputs and ignoring boundary or invalid values.
- Running code without checking its result.
- Comparing floating-point results using exact equality when a tolerance is more appropriate.
- Writing tests that depend on one another or on a particular execution order.
- Registering a test without checking its expected behavior.
- Assuming that CTest automatically discovers tests that have not been registered.
- Treating high test coverage as proof that a program is correct.
- Installing an outdated CMake version without checking its version.
- Changing the compiler or generator in an existing CMake build directory instead of configuring a fresh one.
- Assuming that selecting a compiler executable automatically selects the correct Windows target and runtime.

## Exercises

1. Add a unit test for converting `100.0` Celsius to Fahrenheit.
2. Add a unit test for converting `212.0` Fahrenheit to Celsius.
3. Register an integration test that verifies the converter rejects `25abc`.
4. Register an integration test for the Fahrenheit absolute-zero boundary using `f-to-c -459.67`.
5. Run one test by name with CTest's `-R` option.
6. Deliberately change one expected value in `test_convert.c`, rebuild, and run CTest. Observe how a failing test is reported. Restore the correct value afterward.
7. Register a test that rejects too many command-line arguments.

## Knowledge Check

1. Why can a program compile and still behave incorrectly?
2. How do unit and integration testing differ?
3. Why should tests include normal, boundary, and invalid inputs?
4. Why is a tolerance useful when testing floating-point calculations?
5. What is the purpose of CMake?
6. How do CMake, Ninja, and CTest differ?
7. What does `add_test` do in a CMake project?
8. What does `WILL_FAIL TRUE` mean for a registered CTest?
9. Does high test coverage guarantee that a program is correct? Explain.
10. Why should you check the installed CMake version before configuring a project?
11. Why should compiler warning options be attached to individual CMake targets?
12. Why must the Windows compiler target match the intended architecture and runtime?

## Further Reading

- [CMake downloads](https://cmake.org/download/)
- [CMake: Testing and CTest](https://cmake.org/cmake/help/latest/guide/tutorial/Testing%20and%20CTest.html)
- [CTest documentation](https://cmake.org/cmake/help/latest/manual/ctest.1.html)
- [CMake: add_test](https://cmake.org/cmake/help/latest/command/add_test.html)
- [CMake: target_compile_options](https://cmake.org/cmake/help/latest/command/target_compile_options.html)
- [Ninja build system](https://ninja-build.org/)
- [Clang Users Manual](https://clang.llvm.org/docs/UsersManual.html)

## Module Completion

You have completed the C Fundamentals learning materials. You should now be able to plan a solution, write and organize a C program, compile it, validate its input, and test its behavior.

The Unit Converter is the practical assessment project for this module. Complete the project and review the [module assessment criteria](../README.md#assessment-and-completion) before considering the assessment complete.
