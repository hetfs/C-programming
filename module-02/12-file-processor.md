# File Processor project

The File Processor is the practical assessment for Module 02. You will build a command-line program that validates student records, manages their data and reports summary statistics.

The project brings together pointers, arrays, strings, dynamic memory, file processing, error handling, debugging and automated testing.

**Status:** Planned. The build configuration has not yet been verified.

## Learning objectives

By completing this project, you should be able to:

- Design a multi-file C application.
- Validate structured text and report errors.
- Manage dynamic memory with clear ownership.
- Test individual components and the complete program.
- Investigate defects with LLDB and sanitizers.
- Configure application and test targets with CMake and CTest.

## Prerequisites

Complete Module 02 lessons 01–11, especially:

- [Memory Management and Ownership](07-memory-management.md)
- [Debugging](08-debugging.md)
- [File Processing and Errors](11-file-processing.md)

You should also understand the C17 toolchain introduced in Module 01.

## 1. Expected behavior

Build a command-line application named `file-processor`.

The application accepts one input file:

```text
file-processor <input-file>
```

For this input:

```text
Ama,95
Kojo,88
Abena,92
```

the program prints:

```text
Records: 3
Total: 275
Average: 91.67
Lowest: 88
Highest: 95
Highest-scoring student: Ama (95)
```

If several students share the highest score, retain the first student encountered.

The program must reject invalid records rather than silently ignoring or modifying them.

## 2. Input format

Use the simple record format introduced in Lesson 11:

```text
name,score
```

Each line represents one student.

| Rule | Requirement |
| ---- | ----------- |
| Record | One `name,score` per line |
| Name | Must not be blank and cannot contain a comma |
| Name preservation | Keep the name exactly as entered |
| Score | Decimal digits only, from 0 to 100 |
| Line endings | LF or CRLF |
| Final line | May end at EOF without a newline |
| Length | At most 255 bytes, excluding the line ending |
| Invalid input | Blank lines, additional commas, embedded null bytes and empty files |

This is not a full CSV implementation. Quoted fields, escaped commas and multiline fields are not supported.

### Invalid record examples

| Input | Reason |
| ---- | ----- |
| `Ama95` | Missing comma |
| `,95` | Missing name |
| `   ,95` | Blank name |
| `Ama,` | Missing score |
| `Ama,abc` | Non-numeric score |
| `Ama,-5` | Negative score |
| `Ama,95.5` | Decimal score |
| `Ama,101` | Score exceeds the permitted range |
| `Ama,95,extra` | Additional comma |
| `Ama, 95` | Whitespace in the score |
| Empty line | Missing record |

## 3. Error handling

On any processing error, the program must:

1. Print an appropriate message to `stderr`.
2. Release resources it owns.
3. Avoid printing a successful summary.
4. Return `EXIT_FAILURE`.

| Condition | Error information |
| --------- | ----------------- |
| Wrong argument count | Usage information |
| Cannot open or close the file | File name and error |
| Read error | File name and read-error message |
| Invalid or overlong record | File name and line number |
| Empty file | File name and no-records message |
| Allocation failure | Allocation failure |
| Numeric overflow | Overflow cause |

Use `EXIT_SUCCESS` and `EXIT_FAILURE` from `<stdlib.h>` for the program's exit status.

Do not rely on `perror` for every error. Use it when an operation provides a meaningful `errno` value. For example, a failed `fopen` or `fclose` can be reported with the file name. For an invalid record or an empty file, report the condition directly.

## 4. Application design

Separate the application into components with clear responsibilities.

| File | Responsibility |
| ---- | -------------- |
| `main.c` | Command-line arguments, file stream and cleanup |
| `file_reader.c` | Read bounded lines and detect end-of-file and read errors |
| `record_parser.c` | Validate a record and extract its name and score |
| `processor.c` | Calculate statistics and manage the retained name |
| `report.c` | Print the completed report |

Declare public functions in their corresponding headers. Report failures through return values and avoid global variables.

You may group related results in a `struct`, as introduced in Lesson 11.

### Function responsibilities

Use function interfaces that make ownership and error handling clear.

| Function | Responsibility |
| -------- | -------------- |
| `read_line` | Read one bounded record and distinguish valid input, invalid input, EOF and read errors. |
| `parse_record` | Validate a record and return an allocated name and score. |
| `process_stream` | Process records and calculate summary statistics. |
| `print_report` | Display the completed summary. |
| `main` | Coordinate the application and manage the input stream. |

Document the parameters, return values and ownership rules of public functions.

## 5. Memory ownership

The main memory-management requirement is retaining student names after their input line is no longer available.

Copy names using `malloc` and `memcpy`. Do not use `strdup` as a C17 function because it is not part of the ISO C17 standard library.

| Resource | Owner |
| -------- | ----- |
| Input stream | `main` opens and closes it. |
| Line buffer | A local array in the processing component. |
| Parsed name | The parser allocates it. Ownership passes to the processor on success. |
| Highest-scoring student's name | The processor owns it while processing, then transfers it to `main`. |

Follow these ownership rules:

- The parser must not transfer ownership when parsing fails.
- The caller must release a parsed name if it cannot use it.
- The processor must release a previously retained name when a new highest score replaces it.
- If a score does not exceed the current highest score, release the newly parsed name.
- If processing fails, release every allocation the processor owns.
- When processing succeeds, transfer the retained name to the caller and make the ownership transfer explicit.
- The caller must release the transferred name after reporting.
- Every allocation must be checked before use.

When scores are equal, do not replace the retained name. This preserves the first student encountered.

Avoid returning pointers to local automatic objects. Do not use a pointer after releasing its allocation.

## 6. Project layout

Use the following directory structure:

```text
file-processor/
├── CMakeLists.txt
├── README.md
├── include/
│   ├── file_reader.h
│   ├── record_parser.h
│   ├── processor.h
│   └── report.h
├── src/
│   ├── main.c
│   ├── file_reader.c
│   ├── record_parser.c
│   ├── processor.c
│   └── report.c
└── tests/
    ├── test_record_parser.c
    ├── test_processor.c
    └── data/
        ├── valid.txt
        ├── empty.txt
        └── invalid.txt
```

The test data files should contain:

**`tests/data/valid.txt`**

```text
Ama,95
Kojo,88
Abena,92
```

**`tests/data/empty.txt`**

An empty, zero-byte file.

**`tests/data/invalid.txt`**

```text
Ama,95
Kojo,abc
```

The invalid file contains a valid record followed by an invalid record. The application must reject the entire input and must not print a successful summary.

## 7. Build configuration

Use CMake 3.21 or newer, Ninja and Clang.

The project must:

- Require C17 without compiler extensions.
- Build the application as an executable target.
- Build parser and processor tests as separate executable targets.
- Register unit and integration tests with CTest.
- Enable compiler warnings.
- Provide an `ENABLE_SANITIZERS` option.
- Apply sanitizer instrumentation to every relevant application and test target when enabled.

Create `CMakeLists.txt` in the project root:

```cmake
cmake_minimum_required(VERSION 3.21)

project(FileProcessor LANGUAGES C)

set(CMAKE_C_STANDARD 17)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_C_EXTENSIONS OFF)

option(ENABLE_SANITIZERS "Enable ASan and UBSan" OFF)

function(configure_target target)
    target_include_directories(${target}
        PRIVATE
            "${CMAKE_CURRENT_SOURCE_DIR}/include"
    )

    target_compile_options(${target}
        PRIVATE
            -Wall
            -Wextra
            -Wpedantic
            -Wconversion
            -Wshadow
    )

    if(ENABLE_SANITIZERS)
        target_compile_options(${target}
            PRIVATE
                -fsanitize=address,undefined
                -fno-sanitize-recover=all
        )

        target_link_options(${target}
            PRIVATE
                -fsanitize=address,undefined
        )
    endif()
endfunction()

add_executable(file-processor
    src/main.c
    src/file_reader.c
    src/record_parser.c
    src/processor.c
    src/report.c
)

configure_target(file-processor)

include(CTest)

if(BUILD_TESTING)
    add_executable(test_record_parser
        tests/test_record_parser.c
        src/record_parser.c
    )

    configure_target(test_record_parser)

    add_test(
        NAME record_parser
        COMMAND test_record_parser
    )

    add_executable(test_processor
        tests/test_processor.c
        src/file_reader.c
        src/record_parser.c
        src/processor.c
    )

    configure_target(test_processor)

    add_test(
        NAME processor
        COMMAND test_processor
    )

    set(data "${CMAKE_CURRENT_SOURCE_DIR}/tests/data")

    add_test(
        NAME valid_file
        COMMAND file-processor "${data}/valid.txt"
    )

    set_tests_properties(valid_file PROPERTIES
        PASS_REGULAR_EXPRESSION "Highest-scoring student: Ama"
    )

    add_test(
        NAME empty_file
        COMMAND file-processor "${data}/empty.txt"
    )

    add_test(
        NAME invalid_file
        COMMAND file-processor "${data}/invalid.txt"
    )

    add_test(
        NAME missing_file
        COMMAND file-processor "${data}/missing.txt"
    )

    add_test(
        NAME no_arguments
        COMMAND file-processor
    )

    add_test(
        NAME extra_arguments
        COMMAND file-processor "${data}/valid.txt" extra
    )

    set_tests_properties(
        empty_file
        invalid_file
        missing_file
        no_arguments
        extra_arguments
        PROPERTIES WILL_FAIL TRUE
    )
endif()
```

The `configure_target` function applies the same warning and sanitizer settings to the application and test executables.

The `ENABLE_SANITIZERS` option instruments the relevant source files during compilation and links the sanitizer runtimes into each target.

The parser test compiles the parser implementation. The processor test compiles the reader, parser and processor implementations. The integration tests run the application against the sample files.

The project does not introduce static libraries. The current source layout does not require them.

### Understanding the CTest integration tests

The integration tests cover:

- Valid input.
- Empty input.
- Invalid input.
- A missing input file.
- Missing command-line arguments.
- Additional command-line arguments.

`PASS_REGULAR_EXPRESSION` checks program output. `WILL_FAIL` checks that a test command returns a nonzero status.

These properties do not verify every error message and output requirement. In particular, a nonzero exit status alone does not prove that the program handled an error correctly. Check the output and exit status manually as well.

## 8. Build and test

Run these commands from the project directory.

### Configure and build

```bash
cmake -S . -B build -G Ninja \
    -DCMAKE_C_COMPILER=clang \
    -DCMAKE_BUILD_TYPE=Debug

cmake --build build
```

### Run automated tests

```bash
ctest --test-dir build --output-on-failure
```

### Run the application

On Linux and macOS:

```bash
./build/file-processor tests/data/valid.txt
```

On Windows PowerShell:

```powershell
.\build\file-processor.exe tests\data\valid.txt
```

The application should display the expected summary.

### Build with sanitizers

Use a separate build directory so that the normal and sanitizer configurations do not share generated build files.

```bash
cmake -S . -B build-sanitize -G Ninja \
    -DCMAKE_C_COMPILER=clang \
    -DCMAKE_BUILD_TYPE=Debug \
    -DENABLE_SANITIZERS=ON

cmake --build build-sanitize

ctest --test-dir build-sanitize --output-on-failure
```

The sanitizer configuration must apply ASan and UBSan during compilation and linking. The `-fno-sanitize-recover=all` option ensures that detected UBSan errors cause execution to fail instead of continuing normally.

Consult the [Sanitizer Support and Usage guide](../best-practices/sanitizers.md#platform-support) for platform-specific support and limitations.

A clean sanitizer run does not prove that the program is free from defects. It provides evidence only for supported errors on the code paths exercised by the tests.

## 9. Required tests

Testing must cover individual components and the complete application.

### Parser tests

Verify that scores `0` and `100` are accepted.

Reject:

- A missing comma.
- A blank name.
- A missing score.
- Alphabetic score text such as `abc`.
- A negative score such as `-5`.
- A decimal score such as `95.5`.
- A score above `100`.
- Score text containing whitespace, such as ` 95`.
- An additional comma.

### Processor tests

Verify:

| Test | Expected result |
| ---- | --------------- |
| One valid record | Correct summary |
| Multiple valid records | Correct statistics |
| Equal highest scores | First matching name retained |
| LF line endings | Successful processing |
| CRLF line endings | Successful processing |
| Final line without newline | Successful processing |
| Empty stream | Failure |
| Blank line | Failure |
| Embedded null byte | Failure |
| 256-byte record | Failure |
| Error after valid records | Failure without a successful summary |

Use `tmpfile()` to create temporary streams where appropriate. Check the results of file operations and close each temporary stream.

The overlong-record test belongs in the processor tests because the line reader enforces the record-length limit.

A read error can be difficult to reproduce reliably with a portable temporary stream. If you cannot trigger one, inspect the error-handling path and document that it was reviewed but not executed in a test.

### Application integration tests

Run the application against the test data files and verify:

- The valid input produces the expected summary.
- The empty file returns failure.
- The invalid file returns failure.
- The missing file returns failure.
- Missing arguments produce usage information.
- Additional arguments produce usage information.
- Error cases do not print a successful summary.

Check both standard output and standard error. Confirm the exit status for every failure case.

## 10. Debugging

Use LLDB to investigate at least one real or deliberately introduced defect.

Start the application with:

```bash
lldb -- ./build/file-processor tests/data/valid.txt
```

Use breakpoints and stepping to investigate:

- Incorrect record parsing.
- Incorrect summary calculations.
- Memory ownership transfers.
- Allocation failures and cleanup paths.
- Unexpected behavior after invalid input.

Use `frame variable`, `print` and `bt` to inspect program state and the call stack.

Record the defect's symptom, cause and fix in your project notes or README.

## 11. Project README

Create a `README.md` in the project directory.

Document:

- **Project description:** What the File Processor does.
- **Requirements:** C17 compiler, CMake 3.21 or newer, Ninja and supported platforms.
- **Build:** Configuration and build commands for each declared platform.
- **Usage:** Command-line syntax and an input example.
- **Input format:** Record format, validation rules and limitations.
- **Errors:** How invalid records and file errors are handled.
- **Design:** Responsibilities of the application components.
- **Memory ownership:** Allocation, ownership transfer and cleanup.
- **Testing:** How to build and run unit, processor and integration tests.
- **Sanitizers:** How to enable and run supported sanitizer checks.
- **Limitations:** Unsupported input formats and known constraints.

## 12. Milestones

Complete the project in small, verifiable stages.

| Milestone | Deliverable |
| --------- | ----------- |
| 1. Project and build setup | Directory structure, CMake configuration and executable target |
| 2. Line reader and parser | Bounded input reading, record validation and parser tests |
| 3. Processing and ownership | Statistics, dynamic name allocation and processor tests |
| 4. Report and command line | Report generation, argument validation and integration tests |
| 5. Verification and documentation | Debugging, sanitizer checks and project README |

Build and test after each milestone. Resolve failures before moving to the next stage.

## 13. Completion

The project must satisfy the [course assessment criteria](../README.md#assessment-and-completion).

You must also be able to explain:

- How records are read and validated.
- How the application calculates its statistics.
- Who owns each dynamic allocation.
- How ownership transfers between components.
- How errors are handled without producing a partial summary.
- How you used debugging and testing to find and correct a defect.

A working executable alone is not sufficient. The project must also demonstrate reliable input validation, memory ownership, error handling, testing and documentation.

## Next module

In the next module, you will explore **[Structures and modular design](../module-03/index.md)**. You will learn to group related data and design maintainable multi-file programs.
