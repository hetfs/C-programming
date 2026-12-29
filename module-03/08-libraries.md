# Libraries and CMake targets

Package reusable code as a library and declare what its users need.

**Status:** C source and static library verified with GCC and `ar`.
The CMake configuration has not yet been verified.

## Learning objectives

By the end of this lesson, you should be able to:

- Distinguish static and shared libraries.
- Build a static library with CMake.
- Link applications and tests to a library target.
- Choose `PRIVATE`, `PUBLIC` or `INTERFACE` appropriately.
- Understand how library dependencies affect final linking.

## Prerequisites

- [Testing](../module-01/16-testing.md)
- [Modular design](06-modular-design.md)
- [Opaque types](07-opaque-types.md)

## Libraries

A library is compiled code that other programs can reuse. A program
using a library needs its public headers and the compiled library.

C supports two common library types:

| | Static library | Shared library |
| --- | --- | --- |
| Code is | Included in the final executable during linking | Loaded by the program at runtime |
| Linux | `.a` | `.so` |
| macOS | `.a` | `.dylib` |
| Windows (llvm-mingw) | `.a` | `.dll` and `.dll.a` import library |
| After a library change | Relink dependent programs | Compatible changes may not require relinking |

A static library contains object files packaged into one archive. The
linker selects the required object code when producing an executable.

A shared library is loaded separately from the executable. The
operating system's dynamic loader must be able to locate the library
when the program runs.

This lesson focuses on static libraries.

## Project layout

We will turn the counter module from the previous lesson into a
reusable library.

Create this project structure:

```text
counter-library/
├── CMakeLists.txt
├── include/
│   └── counter.h
├── src/
│   └── counter.c
├── app/
│   └── main.c
└── tests/
    └── test_counter.c
```

Reuse the following files from
[Opaque types](07-opaque-types.md#a-counter-module):

- Copy `counter.h` into `include/`.
- Copy `counter.c` into `src/`.
- Copy `main.c` into `app/`.

The public interface and private implementation remain unchanged.
Only their locations have changed.

The new `test_counter.c` will test the library through its public
interface.

## Creating the test program

Create `tests/test_counter.c`:

```c
#include <limits.h>
#include <stdio.h>
#include <stdlib.h>

#include "counter.h"

/* Keep checks active in Release builds. */
#define CHECK(condition)                                        \
    do {                                                        \
        if (!(condition)) {                                     \
            fprintf(stderr, "Line %d: %s\n", __LINE__,          \
                    #condition);                                \
            exit(EXIT_FAILURE);                                 \
        }                                                       \
    } while (0)

int main(void)
{
    int value = 7;

    CHECK(!counter_increment(NULL));
    CHECK(!counter_get_value(NULL, &value));
    CHECK(value == 7);
    counter_destroy(NULL);

    counter *instance = counter_create(10);
    CHECK(instance != NULL);

    CHECK(!counter_get_value(instance, NULL));
    CHECK(counter_increment(instance));
    CHECK(counter_get_value(instance, &value));
    CHECK(value == 11);

    counter_destroy(instance);

    instance = counter_create(INT_MAX);
    CHECK(instance != NULL);

    CHECK(!counter_increment(instance));
    CHECK(counter_get_value(instance, &value));
    CHECK(value == INT_MAX);

    counter_destroy(instance);

    puts("All tests passed");

    return EXIT_SUCCESS;
}
```

The test program checks the public interface without accessing the
private structure.

It covers:

- Rejection of `NULL` counter pointers.
- Preservation of the output value when retrieval fails.
- Successful creation and initialization.
- Successful increment and value retrieval.
- Rejection of an increment at `INT_MAX`.
- Safe destruction of a `NULL` pointer.

The `CHECK` macro is used instead of `assert()`. Its checks remain
active even when `NDEBUG` is defined.

## Understanding static library creation

A compiler normally translates each C source file into an object
file. An archiver then packages object files into a static library.

For example, GCC and `ar` can build the counter library manually.

From the project root, compile the implementation:

```bash
gcc -std=c17 -Wall -Wextra -Wpedantic \
    -I include -c src/counter.c -o counter.o
```

Create the static library:

```bash
ar rcs libcounter.a counter.o
```

Compile the application and link it to the library:

```bash
gcc -std=c17 -Wall -Wextra -Wpedantic \
    -I include app/main.c -L . -lcounter -o counter_demo
```

Compile the test program:

```bash
gcc -std=c17 -Wall -Wextra -Wpedantic \
    -I include tests/test_counter.c -L . -lcounter \
    -o test_counter
```

The options have specific responsibilities:

| Option | Purpose |
| --- | --- |
| `-c` | Compiles source without linking an executable |
| `-I` | Adds a directory to the header search path |
| `-L` | Adds a directory to the library search path |
| `-lcounter` | Links against `libcounter.a` or a matching library |
| `ar rcs` | Creates or updates a static archive and its symbol index |

This manual process demonstrates what happens during a static
library build. CMake automates these steps and manages the
relationships between build targets.

## Configuring CMake

Create `CMakeLists.txt` in the project root:

```cmake
cmake_minimum_required(VERSION 3.21)

project(CounterLibrary LANGUAGES C)

set(CMAKE_C_STANDARD 17)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_C_EXTENSIONS OFF)

function(enable_warnings target)
    if(CMAKE_C_COMPILER_ID MATCHES "Clang|GNU")
        target_compile_options(
            ${target}
            PRIVATE -Wall -Wextra -Wpedantic
        )
    endif()
endfunction()

add_library(counter STATIC
    src/counter.c
)

target_include_directories(counter
    PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}/include"
)

enable_warnings(counter)

add_executable(counter_demo
    app/main.c
)

target_link_libraries(counter_demo
    PRIVATE counter
)

enable_warnings(counter_demo)

include(CTest)

if(BUILD_TESTING)
    add_executable(test_counter
        tests/test_counter.c
    )

    target_link_libraries(test_counter
        PRIVATE counter
    )

    enable_warnings(test_counter)

    add_test(
        NAME counter_api
        COMMAND test_counter
    )
endif()
```

### Understanding the configuration

**1. Define the project**

```cmake
cmake_minimum_required(VERSION 3.21)

project(CounterLibrary LANGUAGES C)
```

The minimum version establishes the CMake version required by the
project. The project declaration identifies C as its programming
language.

**2. Set the C language standard**

```cmake
set(CMAKE_C_STANDARD 17)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_C_EXTENSIONS OFF)
```

These settings request C17, require the compiler to support it and
disable compiler-specific language extensions.

**3. Define the static library**

```cmake
add_library(counter STATIC
    src/counter.c
)
```

`add_library()` creates a library target named `counter`.

The `STATIC` keyword requests a static library rather than a shared
library.

CMake compiles `counter.c` and packages the resulting object code
into the library.

**4. Declare public headers**

```cmake
target_include_directories(counter
    PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}/include"
)
```

This declares the directory containing the public header.

The `PUBLIC` keyword means the include directory is required when
building the library and when compiling targets that consume it.

**5. Configure compiler warnings**

```cmake
function(enable_warnings target)
    if(CMAKE_C_COMPILER_ID MATCHES "Clang|GNU")
        target_compile_options(
            ${target}
            PRIVATE -Wall -Wextra -Wpedantic
        )
    endif()
endfunction()
```

The function applies common warning options to Clang and GCC
targets. It does not apply these compiler-specific options to
unrecognized compiler families.

**6. Create the application**

```cmake
add_executable(counter_demo
    app/main.c
)

target_link_libraries(counter_demo
    PRIVATE counter
)
```

`add_executable()` creates an application target.

`target_link_libraries()` declares that the application depends on
the counter library.

CMake handles the build order and passes the required link
dependencies to the linker.

The application does not need to compile `counter.c` again.

**7. Register tests**

```cmake
include(CTest)

if(BUILD_TESTING)
    add_executable(test_counter
        tests/test_counter.c
    )

    target_link_libraries(test_counter
        PRIVATE counter
    )

    add_test(
        NAME counter_api
        COMMAND test_counter
    )
endif()
```

`include(CTest)` provides the testing configuration and defines
the `BUILD_TESTING` option.

When testing is enabled, CMake creates the test executable and
registers it with CTest.

CTest runs registered tests and reports their results. It does not
automatically discover every test program in a project.

## Understanding target visibility

CMake provides three visibility keywords for target properties:

| Keyword | Used by the target | Passed to its consumers |
| --- | --- | --- |
| `PRIVATE` | Yes | No |
| `PUBLIC` | Yes | Yes |
| `INTERFACE` | No | Yes |

These keywords control how usage requirements propagate between
targets.

### PRIVATE

Use `PRIVATE` when a requirement applies only to the target.

```cmake
target_compile_options(counter
    PRIVATE -Wall -Wextra -Wpedantic
)
```

The warning options apply when compiling `counter`. They are not
propagated to programs that link against it.

### PUBLIC

Use `PUBLIC` when both the target and its consumers need a
requirement.

```cmake
target_include_directories(counter
    PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}/include"
)
```

The counter implementation needs the include directory, and
programs using the counter need it to find `counter.h`.

### INTERFACE

Use `INTERFACE` when only consumers need a requirement.

```cmake
target_include_directories(counter
    INTERFACE "${CMAKE_CURRENT_SOURCE_DIR}/include"
)
```

This example would be appropriate if the target did not need the
directory itself but its consumers did.

### PRIVATE dependencies and static libraries

There is an important detail when linking static libraries.

Suppose a static library depends on another library:

```cmake
target_link_libraries(counter
    PRIVATE utility
)
```

The `PRIVATE` keyword prevents the dependency's ordinary usage
requirements, such as include directories and compile options, from
being propagated to consumers.

However, the final executable still needs the dependency when
linking. A static library does not contain the linked object code
from its dependencies.

CMake therefore preserves the private link dependency as a
link-only requirement for downstream linking.

This means `PRIVATE` does not remove a dependency from the final
link step. It controls the propagation of usage requirements.

## Building and testing

Run these commands from the project root.

### Configure the project

```bash
cmake -S . -B build -G Ninja \
    -DCMAKE_C_COMPILER=clang \
    -DCMAKE_BUILD_TYPE=Debug
```

This creates the build directory and generates Ninja build files.

### Build the targets

```bash
cmake --build build
```

CMake builds the library, application and test executable.

To build only the static library:

```bash
cmake --build build --target counter
```

### Run the application

On Linux and macOS:

```bash
./build/counter_demo
```

On Windows:

```powershell
.\build\counter_demo.exe
```

Expected output:

```text
Counter: 11
```

### Run the tests

```bash
ctest --test-dir build --output-on-failure
```

CTest runs the registered `counter_api` test and reports whether it
passed.

### Locate the static library

With the llvm-mingw toolchain, the static library is normally named:

```text
libcounter.a
```

On Linux and macOS, the static archive is also normally named
`libcounter.a`.

The exact output location depends on the generator and build
configuration. Look inside the generated `build/` directory.

## Common mistakes

- Compiling the same library source into every application.
- Including a `.c` file instead of linking its library target.
- Using `PRIVATE` for an include directory that consumers need.
- Assuming a static library contains the object code of its
  dependencies.
- Assuming `PRIVATE` removes a static-library dependency from the
  final link step.
- Forgetting to register tests with `add_test()`.
- Treating a successful build as proof that the tests passed.

## Exercises

1. Add a `counter_reset()` function to the public interface and
   implementation. Test its behavior.
2. Create a second application that links to `counter`.
3. Create a small utility library and make `counter` depend on it
   privately.
4. Build the project and locate the generated static library.
5. Change the library's include directory from `PUBLIC` to
   `PRIVATE`. Observe what happens when building its consumers.
6. Restore `PUBLIC` and explain why the application needs access to
   the public header.

## Knowledge check

1. What is the difference between a static and a shared library?
2. What does `add_library()` create?
3. Why is the counter include directory `PUBLIC`?
4. What is the purpose of `target_link_libraries()`?
5. What is the difference between `PRIVATE`, `PUBLIC` and
   `INTERFACE`?
6. Why does a private dependency of a static library still appear
   in the final link step?
7. What does CTest execute?

## Further reading

- [CMake: add_library()](https://cmake.org/cmake/help/latest/command/add_library.html)
- [CMake: target_link_libraries()](https://cmake.org/cmake/help/latest/command/target_link_libraries.html)
- [CMake: target_include_directories()](https://cmake.org/cmake/help/latest/command/target_include_directories.html)
- [CMake: CTest](https://cmake.org/cmake/help/latest/manual/ctest.1.html)
- [Build system guide](../best-practices/build-system.md)

## Next lesson

In the next lesson, you will explore the **[Record Manager
project](09-record-manager.md)**. You will apply structures, opaque
types, ownership and reusable libraries to build a complete
application.
