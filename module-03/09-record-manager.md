# Record Manager project

Build a command-line application that manages student records and saves them to a file.

This project is the Module 03 assessment. It brings together structures, modular design, opaque types, ownership, reusable libraries, file handling and automated testing.

**Status:** Project specification. The complete implementation and CMake configuration have not yet been verified.

## Learning objectives

By completing this project, you should be able to:

- Design an opaque manager that owns a dynamic collection.
- Separate core logic, storage and user interaction into modules.
- Define explicit status codes for application operations.
- Keep data unchanged when an operation fails.
- Manage dynamically allocated memory safely.
- Implement create, read, update and delete operations.
- Read and write structured records.
- Implement transactional file loading.
- Build reusable static libraries with CMake.
- Register and execute tests with CTest.
- Use sanitizers and a debugger to investigate defects.

## Prerequisites

Complete [Lessons 01–08](index.md), especially:

- [Structures](01-structures.md)
- [Structure arrays and nested structures](02-structure-arrays.md)
- [Enumerations and typedef](03-enums-and-typedef.md)
- [Unions](04-unions.md)
- [Preprocessor and macros](05-preprocessor.md)
- [Modular design](06-modular-design.md)
- [Opaque types](07-opaque-types.md)
- [Libraries and CMake targets](08-libraries.md)

Follow the repository's [coding style](../best-practices/coding-style.md), [secure coding](../best-practices/secure-coding.md), [build system](../best-practices/build-system.md) and [sanitizer](../best-practices/sanitizers.md) guides.

## Project behavior

Build an interactive command-line application with these operations:

| Operation | Description |
| --- | --- |
| Add | Create a new student record. |
| List | Display all stored records. |
| Find | Retrieve a record by ID. |
| Update | Modify an existing record. |
| Delete | Remove a record by ID. |
| Count | Display the number of stored records. |
| Average | Calculate the average score. |
| Save | Write records to a file. |
| Load | Read records from a file. |
| Exit | Release resources and terminate the application. |

The application must:

- Display a useful message after each operation.
- Reject invalid input without corrupting existing records.
- Return to the menu after an unsuccessful operation.
- Request a file path for save and load operations.
- Handle end-of-file without entering an infinite loop.
- Release allocated resources before normal termination.

## Record rules

Each student record contains three fields:

| Field | Type | Rule |
| --- | --- | --- |
| ID | `unsigned int` | Unique and greater than zero |
| Name | Character array | 1–63 bytes |
| Score | `double` | Finite value between 0 and 100, inclusive |

Names must not contain:

- The pipe character (`|`), which separates fields in the file format.
- Carriage returns.
- Newline characters.

The name must also contain a null terminator within its allocated array.

The application must reject duplicate IDs, empty names, invalid scores and malformed records.

## Project architecture

Use the following directory structure:

```text
record-manager/
├── CMakeLists.txt
├── README.md
├── include/
│   ├── record.h
│   ├── record_manager.h
│   └── record_storage.h
├── src/
│   ├── record_manager.c
│   └── record_storage.c
├── app/
│   └── main.c
└── tests/
    ├── test_record_manager.c
    └── test_record_storage.c
```

Each component has a defined responsibility:

| Component | Responsibility |
| --- | --- |
| `record.h` | Defines the public record structure. |
| `record_manager.h` | Declares manager operations and status codes. |
| `record_manager.c` | Implements the opaque manager and collection ownership. |
| `record_storage.h` | Declares file storage operations and status codes. |
| `record_storage.c` | Implements record serialization and file handling. |
| `main.c` | Implements the command-line interface. |
| `test_record_manager.c` | Tests manager operations. |
| `test_record_storage.c` | Tests file storage and transactional loading. |
| `CMakeLists.txt` | Defines libraries, executable and test targets. |

The application must use public interfaces. It must not access the manager's private fields.

## 1. Define the record structure

Create `include/record.h`:

```c
#ifndef RECORD_H
#define RECORD_H

#define RECORD_NAME_MAX 63

typedef struct record {
    unsigned int id;
    char name[RECORD_NAME_MAX + 1];
    double score;
} record;

#endif
```

The `record` structure represents one student.

The name array reserves 63 bytes for the name and one additional byte for the terminating null character.

The record is a public value type. Functions can copy it into or out of the manager without exposing the manager's internal collection.

## 2. Define the manager interface

Create `include/record_manager.h`:

```c
#ifndef RECORD_MANAGER_H
#define RECORD_MANAGER_H

#include <stdbool.h>
#include <stddef.h>

#include "record.h"

typedef struct record_manager record_manager;

typedef enum record_status {
    RECORD_OK,
    RECORD_INVALID_ARGUMENT,
    RECORD_INVALID_RECORD,
    RECORD_DUPLICATE_ID,
    RECORD_NOT_FOUND,
    RECORD_NO_MEMORY,
    RECORD_CAPACITY_LIMIT
} record_status;

record_manager *record_manager_create(void);

void record_manager_destroy(record_manager *manager);

record_status record_manager_add(
    record_manager *manager,
    const record *item
);

record_status record_manager_update(
    record_manager *manager,
    const record *item
);

record_status record_manager_remove(
    record_manager *manager,
    unsigned int id
);

record_status record_manager_get(
    const record_manager *manager,
    unsigned int id,
    record *result
);

size_t record_manager_count(
    const record_manager *manager
);

bool record_manager_get_at(
    const record_manager *manager,
    size_t index,
    record *result
);

bool record_manager_average(
    const record_manager *manager,
    double *result
);

bool record_manager_swap(
    record_manager *first,
    record_manager *second
);

#endif
```

### Understanding the interface

The declaration:

```c
typedef struct record_manager record_manager;
```

introduces an opaque type.

The application can declare a pointer to the manager and call its public functions. It cannot access the manager's internal fields.

The `record_status` enumeration distinguishes operation outcomes.

| Status | Meaning |
| --- | --- |
| `RECORD_OK` | Operation completed successfully. |
| `RECORD_INVALID_ARGUMENT` | A required pointer or argument is invalid. |
| `RECORD_INVALID_RECORD` | The supplied record does not satisfy the validation rules. |
| `RECORD_DUPLICATE_ID` | A record with the same ID already exists. |
| `RECORD_NOT_FOUND` | The requested ID does not exist. |
| `RECORD_NO_MEMORY` | Memory allocation failed. |
| `RECORD_CAPACITY_LIMIT` | The collection cannot grow further. |

The status codes allow the application to report meaningful errors rather than treating every failure as the same result.

### Ownership rules

The manager owns its internal collection.

- `record_manager_create()` creates a manager and returns its pointer.
- The caller owns the returned manager.
- `record_manager_destroy()` releases the manager and its allocated resources.
- `record_manager_destroy()` accepts `NULL`.
- `record_manager_add()` copies a record into manager-owned storage.
- `record_manager_get()` copies a record into caller-provided storage.
- `record_manager_get_at()` copies a record at a specified index.
- The caller does not transfer ownership of a record when adding it.

The caller must not access or free the manager's internal collection.

## 3. Define manager behavior

Implement the interface in `src/record_manager.c`.

Keep the following fields private:

```c
struct record_manager {
    record *records;
    size_t count;
    size_t capacity;
};
```

| Field | Responsibility |
| --- | --- |
| `records` | Points to the dynamically allocated record array. |
| `count` | Stores the number of active records. |
| `capacity` | Stores the number of allocated record slots. |

### Record validation

Validate every record before adding or updating it.

Use a private helper:

```c
#include <math.h>
#include <stddef.h>
#include <string.h>

#include "record.h"

static bool record_is_valid(const record *item)
{
    if (item == NULL || item->id == 0 ||
        item->name[0] == '\0' ||
        memchr(item->name, '\0', sizeof item->name) == NULL) {
        return false;
    }

    if (strpbrk(item->name, "|\r\n") != NULL) {
        return false;
    }

    return isfinite(item->score) &&
           item->score >= 0.0 &&
           item->score <= 100.0;
}
```

The helper checks for a null terminator within the name array before calling `strpbrk()`.

It also rejects characters that cannot be represented safely by the storage format.

Do not call string functions on a name that has not first been checked for termination.

### Creation

`record_manager_create()` must:

- Allocate the manager.
- Initialize the record pointer, count and capacity.
- Return `NULL` if allocation fails.

An empty manager should have a count and capacity of zero.

### Destruction

`record_manager_destroy()` must:

- Accept `NULL`.
- Release the record array.
- Release the manager itself.

Do not attempt to free individual records because the manager stores record values directly in its array.

### Adding records

`record_manager_add()` must:

1. Reject invalid arguments.
2. Validate the record.
3. Check for a duplicate ID.
4. Check whether the collection needs to grow.
5. Check allocation-size calculations for overflow.
6. Grow the collection when necessary.
7. Copy the record into the collection.
8. Increment the record count only after the operation succeeds.

Return the appropriate status code.

Use `realloc()` carefully. Store its result in a temporary pointer. Do not overwrite the only pointer to an existing allocation before checking whether reallocation succeeded.

The collection must remain unchanged when validation or allocation fails.

### Updating records

`record_manager_update()` must:

- Reject invalid arguments.
- Validate the replacement record.
- Find the existing record by ID.
- Replace the record only after validation succeeds.
- Return `RECORD_NOT_FOUND` when the ID does not exist.

The update operation must not change the record ID.

### Removing records

`record_manager_remove()` must:

- Reject a `NULL` manager.
- Find the requested ID.
- Remove the record.
- Shift subsequent records to close the gap.
- Decrement the count.
- Return `RECORD_NOT_FOUND` when the ID does not exist.

Do not access records outside the active range.

### Retrieving records by ID

`record_manager_get()` must:

- Reject a `NULL` manager or output pointer.
- Find the requested ID.
- Copy the record into the output parameter.
- Return `RECORD_NOT_FOUND` when the ID does not exist.

The output parameter must remain unchanged when the operation fails.

### Retrieving records by index

`record_manager_get_at()` provides indexed access without exposing the internal array.

It must:

- Reject a `NULL` manager or output pointer.
- Reject an index greater than or equal to the record count.
- Copy the selected record into the output parameter.
- Return `false` when the operation fails.

This function supports listing records and writing them to storage.

The application and storage module must not access the manager's private array directly.

### Counting records

`record_manager_count()` returns the number of active records.

For a `NULL` manager, return zero.

### Calculating the average

`record_manager_average()` must:

- Reject a `NULL` manager or output pointer.
- Return `false` when the collection is empty.
- Calculate the average of all stored scores.
- Leave the output value unchanged when the operation fails.

Use a `double` result.

### Swapping manager contents

`record_manager_swap()` exchanges the contents of two managers.

It must:

- Reject `NULL` pointers.
- Exchange the internal record pointers.
- Exchange the counts.
- Exchange the capacities.
- Perform no memory allocation.
- Return `true` after a successful exchange.

This operation is important for transactional file loading.

Because the manager structure is private, only its implementation can perform the exchange.

## 4. Define the storage interface

Create `include/record_storage.h`:

```c
#ifndef RECORD_STORAGE_H
#define RECORD_STORAGE_H

#include "record_manager.h"

typedef enum record_storage_status {
    RECORD_STORAGE_OK,
    RECORD_STORAGE_INVALID_ARGUMENT,
    RECORD_STORAGE_IO_ERROR,
    RECORD_STORAGE_INVALID_DATA,
    RECORD_STORAGE_NO_MEMORY
} record_storage_status;

record_storage_status record_storage_save(
    const record_manager *manager,
    const char *path
);

record_storage_status record_storage_load(
    record_manager *manager,
    const char *path
);

#endif
```

The storage module handles persistence without exposing the manager's internal representation.

The storage status codes distinguish common failure conditions.

| Status | Meaning |
| --- | --- |
| `RECORD_STORAGE_OK` | Operation completed successfully. |
| `RECORD_STORAGE_INVALID_ARGUMENT` | The manager or file path is invalid. |
| `RECORD_STORAGE_IO_ERROR` | Opening, reading, writing or closing the file failed. |
| `RECORD_STORAGE_INVALID_DATA` | The file contains malformed or invalid records. |
| `RECORD_STORAGE_NO_MEMORY` | Memory allocation failed during loading. |

The storage module must not print terminal messages. It returns status codes so the application can decide how to report errors.

## 5. Define the file format

Store one record per line using this format:

```text
ID|NAME|SCORE
```

Example:

```text
1|Ama Mensah|85.5
2|Kojo Asante|91
3|Abena Owusu|78.5
```

The fields are separated by the pipe character.

Use `%.17g` when writing scores. This precision is sufficient to preserve a `double` value through a decimal text representation and conversion back.

### Saving records

Implement `record_storage_save()` in `src/record_storage.c`.

It must:

1. Reject a `NULL` manager or invalid path.
2. Open the destination file for writing.
3. Retrieve records using `record_manager_get_at()`.
4. Write each record using the defined format.
5. Check every write operation.
6. Check the stream error indicator.
7. Check the result of `fclose()`.
8. Return the appropriate storage status.

Always close an opened file, including when a write fails.

A save operation that writes directly to the destination file can leave an incomplete file if an error occurs. Document this limitation.

An optional improvement is to write to a temporary file and replace the destination only after a successful close. That replacement must account for platform-specific file replacement behavior.

### Loading records

Implement `record_storage_load()` in `src/record_storage.c`.

It must:

1. Reject invalid arguments.
2. Open the input file.
3. Read records using bounded input operations.
4. Validate every field.
5. Require digits only in the ID field.
6. Check ID conversion errors and the `UINT_MAX` limit.
7. Check score conversion errors and the complete input string.
8. Reject non-finite scores and out-of-range values.
9. Reject duplicate IDs.
10. Reject malformed or overlong lines.
11. Reject embedded null bytes.
12. Accept LF and CRLF line endings.
13. Accept a final line without a newline.
14. Check file read errors.
15. Check the result of closing the file.

An empty file represents an empty collection.

Do not use `fscanf()` as a substitute for complete input validation.

Use bounded line-reading logic and checked conversion functions such as `strtoul()` and `strtod()`.

Check `errno`, the end pointer and the permitted numeric range. A successful conversion alone does not prove that the entire field was valid.

### Bounded line reading

Choose a maximum line buffer that can contain the longest valid record plus its line ending and null terminator.

For example:

```c
#define RECORD_STORAGE_LINE_MAX 128
```

A line reader should:

- Read input one character at a time or use another method that provides the actual number of bytes read.
- Reject embedded null bytes.
- Reject lines that exceed the buffer limit.
- Distinguish end-of-file from a read error.
- Accept a final line that does not end with a newline.
- Remove a permitted line-ending sequence before parsing.

Do not rely only on `strlen()` to detect embedded null bytes. An embedded null byte can make a line appear shorter than the bytes actually read.

### Parsing records

For each line:

1. Locate the first pipe delimiter.
2. Locate the second pipe delimiter.
3. Reject missing delimiters or additional delimiters.
4. Validate the ID field as digits only.
5. Convert the ID using `strtoul()`.
6. Reject zero and values greater than `UINT_MAX`.
7. Copy the name into a correctly sized record buffer.
8. Reject empty or oversized names.
9. Convert the score using `strtod()`.
10. Reject incomplete conversions, range errors, NaN and infinity.
11. Run the complete record validation rules.
12. Add the record to the temporary manager.

The manager must reject duplicate IDs even if the storage parser has already checked them.

This keeps the manager's public contract valid for every caller.

## 6. Implement transactional loading

Loading must be all or nothing.

Do not add records directly to the destination manager while reading the file. A malformed line near the end would otherwise leave a partially updated collection.

Use a temporary manager:

1. Create a temporary manager.
2. Read the file into the temporary manager.
3. Validate every record.
4. Stop if any operation fails.
5. Check the file read result.
6. Close the file successfully.
7. Exchange the temporary and destination manager contents using `record_manager_swap()`.
8. Destroy the temporary manager.

If loading fails, destroy the temporary manager and leave the destination manager unchanged.

After a successful swap, the temporary manager owns the destination manager's previous contents. Destroying it releases those old records.

The swap operation performs no allocation, so the final replacement cannot fail due to memory exhaustion.

This design provides transactional behavior: either the complete file is loaded or the original collection remains intact.

## 7. Build the command-line application

Create `app/main.c`.

The application must display a menu similar to:

```text
================================
          RECORD MANAGER
================================

1. Add record
2. List records
3. Find record
4. Update record
5. Delete record
6. Display record count
7. Display average score
8. Save records
9. Load records
0. Exit

Select an option:
```

Implement every operation using the public interfaces.

### Add

Prompt for an ID, name and score.

Validate the input and call `record_manager_add()`.

Display a specific message for duplicate IDs, invalid records and allocation failures.

### List

Call `record_manager_count()` to obtain the number of records.

Use `record_manager_get_at()` to retrieve and display each record.

Do not access the internal collection.

### Find

Prompt for an ID and call `record_manager_get()`.

Display the record when it exists. Report when it cannot be found.

### Update

Prompt for the ID and replacement values.

Call `record_manager_get()` to confirm that the record exists, then call `record_manager_update()` with the replacement record.

Do not change the collection if the replacement is invalid.

### Delete

Prompt for an ID and call `record_manager_remove()`.

Report success or the appropriate failure.

### Count and average

Use the corresponding manager functions.

Report that the average is unavailable when the collection is empty.

### Save and load

Prompt for a file path.

Call the appropriate storage function and report its status.

Do not print file parsing or storage diagnostics from inside the library.

### Exit

Destroy the manager before terminating the application.

Handle end-of-file cleanly. Do not repeatedly display the menu when standard input has closed.

## 8. Configure CMake

Create `CMakeLists.txt` in the project root.

The project contains two static libraries:

- `record_core`: owns and manages the record collection.
- `record_storage`: handles file persistence and depends on `record_core`.

The application links to `record_storage`. The storage library exposes its dependency on `record_core` because its public header includes `record_manager.h`.

Use the following complete configuration:

```cmake
cmake_minimum_required(VERSION 3.21)

project(RecordManager LANGUAGES C)

set(CMAKE_C_STANDARD 17)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_C_EXTENSIONS OFF)

if(WIN32)
    set(ENABLE_SANITIZERS_DEFAULT OFF)
else()
    set(ENABLE_SANITIZERS_DEFAULT ON)
endif()

option(
    ENABLE_SANITIZERS
    "Enable AddressSanitizer and UndefinedBehaviorSanitizer"
    ${ENABLE_SANITIZERS_DEFAULT}
)

if(ENABLE_SANITIZERS AND
   NOT CMAKE_C_COMPILER_ID MATCHES "Clang|GNU")
    message(FATAL_ERROR
        "Sanitizers require a supported Clang or GCC compiler."
    )
endif()

function(enable_project_warnings target)
    if(CMAKE_C_COMPILER_ID MATCHES "Clang|GNU")
        target_compile_options(${target} PRIVATE
            -Wall
            -Wextra
            -Wpedantic
        )
    endif()
endfunction()

function(enable_project_sanitizers target)
    if(ENABLE_SANITIZERS)
        target_compile_options(${target} PRIVATE
            -fsanitize=address,undefined
            -fno-sanitize-recover=all
            -fno-omit-frame-pointer
        )
    endif()
endfunction()

function(enable_project_executable target)
    enable_project_warnings(${target})
    enable_project_sanitizers(${target})

    if(ENABLE_SANITIZERS)
        target_link_options(${target} PRIVATE
            -fsanitize=address,undefined
        )
    endif()
endfunction()

add_library(record_core STATIC
    src/record_manager.c
)

target_include_directories(record_core
    PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}/include"
)

enable_project_warnings(record_core)
enable_project_sanitizers(record_core)

add_library(record_storage STATIC
    src/record_storage.c
)

target_include_directories(record_storage
    PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}/include"
)

target_link_libraries(record_storage
    PUBLIC record_core
)

enable_project_warnings(record_storage)
enable_project_sanitizers(record_storage)

add_executable(record_manager
    app/main.c
)

target_link_libraries(record_manager
    PRIVATE record_storage
)

enable_project_executable(record_manager)

include(CTest)

if(BUILD_TESTING)
    add_executable(test_record_manager
        tests/test_record_manager.c
    )

    target_link_libraries(test_record_manager
        PRIVATE record_core
    )

    enable_project_executable(test_record_manager)

    add_test(
        NAME record_manager
        COMMAND test_record_manager
    )

    add_executable(test_record_storage
        tests/test_record_storage.c
    )

    target_link_libraries(test_record_storage
        PRIVATE record_storage
    )

    enable_project_executable(test_record_storage)

    add_test(
        NAME record_storage
        COMMAND test_record_storage
    )
endif()
```

### Understanding the targets

| Target | Type | Responsibility |
| --- | --- | --- |
| `record_core` | Static library | Record validation and collection management |
| `record_storage` | Static library | File serialization and persistence |
| `record_manager` | Executable | Interactive application |
| `test_record_manager` | Executable | Manager tests |
| `test_record_storage` | Executable | Storage tests |

### Understanding library dependencies

The storage library links to the core library:

```cmake
target_link_libraries(record_storage
    PUBLIC record_core
)
```

`PUBLIC` is appropriate because consumers of `record_storage` include its public header, which includes `record_manager.h`.

The application links to the storage library:

```cmake
target_link_libraries(record_manager
    PRIVATE record_storage
)
```

The application does not need to declare the core library separately. CMake propagates the public dependency through the storage target.

Both libraries are static. Their object code is linked into the final application.

### Understanding sanitizer configuration

The `ENABLE_SANITIZERS` option controls AddressSanitizer and UndefinedBehaviorSanitizer.

The configuration:

- Enables sanitizers by default outside Windows.
- Disables them by default on Windows because llvm-mingw sanitizer support is not verified.
- Instruments both static libraries during compilation.
- Adds sanitizer runtime options when linking executable targets.
- Uses target-specific options rather than global compiler flags.

The static libraries do not perform a final executable link. The sanitizer runtime must therefore be linked by each executable that uses instrumented objects.

The Windows option can be enabled manually, but the result must be treated as unverified until the selected toolchain and runtime pass the sanitizer tests.

## 9. Testing requirements

Create independent tests for the manager and storage libraries.

Use a `CHECK` macro rather than `assert()` so that tests remain active in Release builds.

The macro should report the failed expression and source line, then terminate with a failure status.

### Manager tests

Verify the following behavior:

| Test | Expected result |
| --- | --- |
| Create manager | Successful allocation |
| Destroy `NULL` | Safe |
| Add valid record | `RECORD_OK` |
| Add duplicate ID | `RECORD_DUPLICATE_ID` |
| Add ID zero | `RECORD_INVALID_RECORD` |
| Add empty name | `RECORD_INVALID_RECORD` |
| Add oversized name | `RECORD_INVALID_RECORD` |
| Add unterminated name | `RECORD_INVALID_RECORD` |
| Add name containing `|` | `RECORD_INVALID_RECORD` |
| Add name containing newline | `RECORD_INVALID_RECORD` |
| Add invalid score | `RECORD_INVALID_RECORD` |
| Add beyond capacity | Collection grows correctly |
| Retrieve existing ID | Correct record returned |
| Retrieve missing ID | `RECORD_NOT_FOUND` |
| Retrieve invalid arguments | `RECORD_INVALID_ARGUMENT` |
| Retrieve by index | Correct record returned |
| Retrieve invalid index | Failure without modifying output |
| Update existing record | `RECORD_OK` |
| Update missing record | `RECORD_NOT_FOUND` |
| Remove existing record | `RECORD_OK` |
| Remove missing record | `RECORD_NOT_FOUND` |
| Count records | Correct count |
| Calculate average | Correct average |
| Calculate empty average | Failure without modifying output |
| Swap two managers | Contents exchanged |
| Swap with `NULL` | Failure |

Test these score values:

| Score | Expected result |
| --- | --- |
| `0.0` | Accepted |
| `50.0` | Accepted |
| `100.0` | Accepted |
| `-0.1` | Rejected |
| `100.1` | Rejected |
| NaN | Rejected |
| Positive infinity | Rejected |
| Negative infinity | Rejected |

Test allocation failures if the project includes a reliable way to simulate them. Otherwise, inspect the failure paths and document that allocation failure was not reproduced.

### Storage tests

Verify:

- Saving an empty collection.
- Saving multiple valid records.
- Loading a valid file.
- Loading an empty file.
- Loading a missing file.
- Loading LF line endings.
- Loading CRLF line endings.
- Loading a final line without a newline.
- Loading malformed records.
- Loading an invalid ID.
- Loading an invalid score.
- Loading duplicate IDs.
- Loading an empty name.
- Loading a name containing a delimiter.
- Loading an overlong line.
- Loading a line with an embedded null byte.
- Rejecting incomplete numeric conversions.
- Preserving existing records when loading fails.
- Preserving records when the input file cannot be closed successfully, where the failure can be reproduced.

Test score round trips with values that require decimal precision.

Verify that the loaded value matches the original value.

Use temporary test files and clean them up after each test. Do not depend on files left behind by earlier test runs.

A failed save may leave an incomplete destination file because this version writes directly to the destination. Test and document this limitation.

### Application tests

Test the application manually or with an automated process that supplies standard input and captures output.

Verify:

- Every menu operation.
- Invalid menu selections.
- Invalid record values.
- Duplicate IDs.
- Missing IDs.
- Saving and loading.
- File errors.
- End-of-file handling.
- Normal exit and cleanup.

Check both output and process exit status where appropriate.

## 10. Build and test

Run these commands from the project directory.

### Configure a Debug build

```bash
cmake -S . -B build -G Ninja \
    -DCMAKE_C_COMPILER=clang \
    -DCMAKE_BUILD_TYPE=Debug
```

On supported non-Windows configurations, sanitizers are enabled by default.

### Build

```bash
cmake --build build
```

### Run automated tests

```bash
ctest --test-dir build --output-on-failure
```

### Run the application

On Linux and macOS:

```bash
./build/record_manager
```

On Windows PowerShell:

```powershell
.\build\record_manager.exe
```

### Configure a build without sanitizers

```bash
cmake -S . -B build-release -G Ninja \
    -DCMAKE_C_COMPILER=clang \
    -DCMAKE_BUILD_TYPE=Release \
    -DENABLE_SANITIZERS=OFF
```

Build and test it:

```bash
cmake --build build-release

ctest --test-dir build-release --output-on-failure
```

Use a new build directory when changing compilers, generators or cached configuration settings.

## 11. Debugging

Use LLDB to investigate at least one real or deliberately introduced defect.

Start the application:

```bash
lldb -- ./build/record_manager
```

Investigate problems such as:

- Incorrect record counts.
- Duplicate identifiers.
- Invalid collection capacity.
- Allocation failures.
- Incorrect ownership or cleanup.
- Malformed input files.
- Failed save or load operations.
- Unexpected behavior after invalid input.

Use breakpoints, stepping, `frame variable`, `print` and `bt` to inspect program state and the call stack.

Document:

1. The observed symptom.
2. The conditions that reproduce it.
3. The root cause.
4. The correction.
5. The test that prevents the defect from returning.

## 12. Project documentation

Create `README.md` in the project directory.

Document:

- **Description:** What the Record Manager does.
- **Requirements:** Compiler, CMake, Ninja and supported platforms.
- **Build:** Configuration and build instructions.
- **Usage:** Menu operations and examples.
- **Data model:** Record fields and validation rules.
- **Architecture:** Responsibilities of each module and library.
- **Ownership:** Who owns the manager and allocated resources.
- **Storage:** File format, parsing rules and persistence limitations.
- **Error handling:** How invalid input and failures are handled.
- **Testing:** How to build and run all tests.
- **Sanitizers:** Supported configurations and known limitations.
- **Debugging:** The defect investigated and its correction.
- **Limitations:** Known constraints and unsupported behavior.

## 13. Project milestones

Complete the project in small, verifiable stages.

| Milestone | Deliverable |
| --- | --- |
| 1. Project setup | Directory structure, public interfaces and CMake targets |
| 2. Record manager | Opaque manager, dynamic collection and CRUD operations |
| 3. Manager tests | Validation, boundary tests and manager tests |
| 4. File storage | Save and load operations with transactional loading |
| 5. Storage tests | Round-trip, malformed input and failure tests |
| 6. Command-line application | Menu, input validation and error handling |
| 7. Integration | Full build, CTest, sanitizer checks and debugging |
| 8. Documentation | Complete README and project usage instructions |

Build and test after each milestone.

Resolve failures before moving to the next stage. Do not add another feature until the current milestone builds and its required tests pass.

## 14. Completion criteria

The project is complete when:

- All required operations work correctly.
- The manager hides its internal representation.
- Ownership rules are documented and followed.
- Dynamic memory is managed safely.
- Invalid records are rejected.
- Manager operations return meaningful status codes.
- Storage operations distinguish invalid data from I/O failures.
- Failed loading does not corrupt existing records.
- Records can be listed and saved through the public interface.
- CMake builds the libraries, application and test targets.
- Registered tests pass.
- Compiler warnings have been reviewed and resolved.
- Sanitizers have been used where supported.
- The README documents the architecture, usage and limitations.

You must also be able to explain:

1. Why the manager is an opaque type.
2. How the manager grows its dynamic collection.
3. Who owns each allocated resource.
4. Why records are validated before insertion.
5. Why `record_manager_get_at()` is part of the public interface.
6. Why `record_manager_swap()` enables transactional loading.
7. How the storage module interacts with the manager.
8. Why a failed load must leave the original collection unchanged.
9. How CMake manages the static library dependencies.
10. How the tests verify normal, boundary and failure behavior.

A working executable alone is not sufficient. The project must demonstrate sound modular design, ownership, validation, persistence, testing and documentation.

The project must also meet the repository's [assessment and completion criteria](../README.md#assessment-and-completion).

## Next module

In the next module, you will explore **[Data Structures and Algorithms](../module-04/index.md)**. You will learn to organize data for efficient operations and analyze the performance of common algorithms.
