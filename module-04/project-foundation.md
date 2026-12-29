# Module 04 — Milestone 01: Project Foundation and Test Infrastructure

## 1. Purpose

This document defines the implementation requirements for Milestone 01 of the Module 04 Data Structures and Algorithms Library. The milestone establishes the technical foundation required for implementing, testing, and maintaining the library:

- Repository structure and CMake configuration
- C17 language requirements
- Production library, test library, and test executable targets
- Unity integration, CTest registration, compiler warnings
- Test-only allocation infrastructure and build options
- Initial verification and acceptance criteria

No data structure or algorithm implementation is included beyond the minimum foundation code required to verify the build and test architecture.

## 2. Milestone Goal

Establish a portable, reproducible C17 project that builds the production library, compiles its test configuration, and executes automated tests through CTest.

At completion, developers must be able to:

- Configure the project with CMake.
- Build the production library independently.
- Build and execute the test suite through CTest.
- Compile with the required warning baseline.
- Select Debug and Release configurations.
- Enable sanitizers where supported.
- Build without requiring the demonstration application.
- Verify that test-only infrastructure does not enter the production library.

## 3. Implementation Boundaries

**Included:** project initialization, directory and source organization, CMake configuration, C17 configuration, Unity integration, production and test library targets, initial test executable, CTest registration, compiler warning configuration, internal allocation interface, test allocation-control foundation, build documentation.

**Excluded:** dynamic array, linked list, stack, queue, hash table, searching, sorting, BST extension, demonstration application functionality, performance benchmarking. These belong to subsequent milestones.

## 4. Repository Structure

```text
C-programming/
├── CMakeLists.txt
├── CMakePresets.json
├── CMakeUserPresets.json
├── .gitignore
├── README.md
├── include/
│   └── dsa/
│       ├── status.h
│       └── dsa.h
├── src/
│   ├── CMakeLists.txt
│   ├── status.c
│   └── internal/
│       ├── allocator.h
│       └── allocator.c
├── tests/
│   ├── CMakeLists.txt
│   ├── test_main.c
│   ├── test_status.c
│   └── test_support/
│       ├── allocation_control.h
│       ├── allocation_control.c
│       └── test_allocator.c
├── cmake/
│   ├── CompilerWarnings.cmake
│   ├── Sanitizers.cmake
│   └── Dependencies.cmake
├── docs/
│   └── module-04/
│       ├── index.md
│       ├── public-api-contract.md
│       ├── test-architecture.md
│       └── implementation-roadmap.md
└── .github/
    └── workflows/
        └── module-04-ci.yml
```

This is the proposed foundation. Inspect existing repository conventions before adding or relocating files, and do not introduce duplicate documentation or configuration where an established equivalent exists.

### Directory Responsibilities

| Directory | Responsibility |
|---|---|
| `include/dsa/` | Public library headers |
| `src/` | Production implementation |
| `src/internal/` | Private implementation interfaces |
| `tests/` | Automated test suite |
| `tests/test_support/` | Test-only infrastructure |
| `cmake/` | Reusable CMake configuration |
| `docs/module-04/` | Module specifications |
| `.github/workflows/` | Automated repository verification |

Public headers must not expose internal allocator interfaces or test-only implementation details.

**Repository ownership:** the production library owns its implementation and public API; the test suite owns fixtures, allocation controls, and verification utilities; CMake owns target composition and dependency integration; documentation defines intended contracts and must remain consistent with the implementation.

## 5. C Language and Compiler Requirements

The project uses **ISO C17**. The top-level CMake configuration must:

- Require CMake 3.24 or later.
- Set the project language to C and require C17.
- Disable compiler-specific language extensions.
- Avoid relying on compiler-specific behavior in portable library code.

```cmake
cmake_minimum_required(VERSION 3.24)

project(
    dsa
    VERSION 0.1.0
    DESCRIPTION "A portable C17 data structures and algorithms library"
    LANGUAGES C
)

set(CMAKE_C_STANDARD 17)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_C_EXTENSIONS OFF)
```

The project must verify the effective compiler and language configuration during CMake configuration. Do not confuse the minimum CMake version with a requirement that every developer use the same compiler.

## 6. CMake Build Options

```cmake
option(DSA_BUILD_TESTS "Build the test suite" ON)
option(DSA_BUILD_DEMO "Build the demonstration application" ON)
option(DSA_BUILD_BENCHMARKS "Build optional benchmarks" OFF)
option(DSA_ENABLE_SANITIZERS "Enable supported sanitizers" OFF)
```

| Option | Default | Responsibility |
|---|---|---|
| `DSA_BUILD_TESTS` | ON | Enables the automated test suite |
| `DSA_BUILD_DEMO` | ON | Enables the demonstration application |
| `DSA_BUILD_BENCHMARKS` | OFF | Enables optional benchmarks |
| `DSA_ENABLE_SANITIZERS` | OFF | Enables supported runtime instrumentation |

Disabled features must not introduce unnecessary dependencies or targets. Production-only configuration must also be supported:

```bash
cmake -S . -B build/production \
  -DDSA_BUILD_TESTS=OFF \
  -DDSA_BUILD_DEMO=OFF \
  -DDSA_BUILD_BENCHMARKS=OFF
```

## 7. CMake Target Architecture

### 7.1 Production Library

Target: `dsa` (STATIC). Compiles production sources, exports public include directories, enforces C17, applies warnings, excludes test-only infrastructure, and exposes a stable target for applications.

```cmake
add_library(dsa STATIC
    src/status.c
    src/internal/allocator.c
)

target_include_directories(dsa
    PUBLIC
        $<BUILD_INTERFACE:${PROJECT_SOURCE_DIR}/include>
        $<INSTALL_INTERFACE:include>
    PRIVATE
        ${PROJECT_SOURCE_DIR}/src
)
```

Installation rules may be introduced in a later packaging milestone; the install interface establishes a consistent target configuration without requiring installation support now.

### 7.2 Test Library

Target: `dsa_test` (STATIC). A separate build of production sources using the controlled test allocator. It must not link against the production allocator implementation.

```cmake
add_library(dsa_test STATIC
    ${DSA_LIBRARY_SOURCES}
    tests/test_support/test_allocator.c
)
```

The final source list must ensure `src/internal/allocator.c` is not also compiled into `dsa_test`. This allows deterministic allocation-failure testing without changing public API signatures or production allocation behavior.

### 7.3 Test Executable

Target: `dsa_tests`. Compiles test sources, links against `dsa_test` and Unity, registers with CTest, and uses the same C17 and warning requirements as the production library.

The demonstration application must link against `dsa`, never `dsa_test`.

### 7.4 Target Dependency Model

```text
        Production Sources
     +----------+----------+
     |                     |
     v                     v
Production Allocator   Test Allocator
     |                     |
     v                     v
 dsa library          dsa_test library
                           |
                           v
                       dsa_tests
                           |
                           v
                         CTest
```

The production and test libraries share implementation sources but use different allocator implementations — an intentional separation of production and verification behavior.

## 8. Public API Foundation

### 8.1 include/dsa/status.h

Defines the public status enumeration and the status-to-string function:

```c
typedef enum {
    DSA_STATUS_OK = 0,
    DSA_STATUS_INVALID_ARGUMENT,
    DSA_STATUS_OUT_OF_MEMORY,
    DSA_STATUS_OUT_OF_RANGE,
    DSA_STATUS_EMPTY,
    DSA_STATUS_NOT_FOUND,
    DSA_STATUS_OVERFLOW,
    DSA_STATUS_ALREADY_EXISTS
} dsa_status_t;

const char *dsa_status_string(dsa_status_t status);
```

The function returns a stable, human-readable string for each defined status. Unknown values must produce a documented fallback string rather than causing undefined behavior.

### 8.2 include/dsa/dsa.h

A convenient public umbrella include. At this milestone it exposes only `status.h`. Future milestones add headers for their completed components. Private headers must never be included through the public umbrella header.

## 9. Internal Allocation Interface

### 9.1 src/internal/allocator.h

```c
#ifndef DSA_INTERNAL_ALLOCATOR_H
#define DSA_INTERNAL_ALLOCATOR_H

#include <stddef.h>

void *dsa_allocate(size_t size);
void *dsa_allocate_zeroed(size_t count, size_t size);
void *dsa_resize(void *pointer, size_t size);
void dsa_release(void *pointer);

#endif
```

The interface must remain private and must not be installed or exposed through public include directories.

### 9.2 Production Allocator

`src/internal/allocator.c` delegates to standard C allocation:

| Internal function | Standard C function |
|---|---|
| `dsa_allocate` | `malloc` |
| `dsa_allocate_zeroed` | `calloc` |
| `dsa_resize` | `realloc` |
| `dsa_release` | `free` |

The allocator must preserve the standard `realloc` failure guarantee: if resizing fails for a nonzero requested size, the original allocation remains valid.

Zero-size allocation behavior must be defined consistently. The recommended contract is to reject zero-size allocation and resizing requests by returning `NULL`, without freeing or modifying an existing allocation. Zero-count zeroed allocation follows the same policy.

Callers must validate multiplication overflow before calculating allocation sizes.

### 9.3 Test Allocator

`tests/test_support/test_allocator.c` provides the same internal function signatures and supports deterministic allocation failure, attempt and success counting, active-allocation tracking, failure-configuration reset, and tracked-allocation release.

The test allocator must preserve the production allocator's documented behavior for ordinary successful requests. Test-control functions belong in `allocation_control.h` and must not be included in production headers.

## 10. Unity Dependency Management

Unity is the selected unit-testing framework. A specific upstream Unity revision must be pinned before implementation proceeds beyond the foundation milestone.

Requirements:

- Use the official ThrowTheSwitch Unity project.
- Pin an immutable Git commit; avoid moving branches such as `master` or `main`.
- Record the selected revision in CMake configuration.
- Keep Unity separate from production library sources.
- Build Unity only when tests are enabled.
- Document how the dependency is obtained.

CMake `FetchContent` is the preferred initial integration mechanism:

```cmake
FetchContent_Declare(
    unity
    GIT_REPOSITORY https://github.com/ThrowTheSwitch/Unity.git
    GIT_TAG <PINNED_COMMIT>
    GIT_SHALLOW FALSE
)
```

`<PINNED_COMMIT>` is a configuration placeholder, not a valid final value. Replace it with a verified upstream commit before merging the foundation milestone. The project must not use an unpinned revision. The dependency is fetched only when `DSA_BUILD_TESTS` is enabled. If reproducible offline builds become a requirement, vendoring or a documented pre-populated dependency workflow can be considered separately.

## 11. Initial Test Suite

### 11.1 tests/test_main.c

Initializes Unity, executes registered test functions, reports results, and returns a nonzero process status on failure.

### 11.2 tests/test_status.c

Required tests:

| Test | Expected result |
|---|---|
| Known success status | Correct string |
| Invalid argument status | Correct string |
| Out-of-memory status | Correct string |
| Out-of-range status | Correct string |
| Empty status | Correct string |
| Not-found status | Correct string |
| Overflow status | Correct string |
| Already-exists status | Correct string |
| Unknown status value | Documented fallback string |

### 11.3 Allocation-Control Tests

Verify that the test allocator itself works:

- Successful allocation is tracked.
- Released allocation is no longer active.
- The next allocation can be forced to fail.
- Failure after a configured number of successes works.
- Allocation counters reset correctly.
- Active allocation count returns to zero after cleanup.

These verify the testing infrastructure; they do not replace component-specific allocation failure tests in later milestones.

## 12. CTest Integration

Top-level configuration:

```cmake
include(CTest)

if(DSA_BUILD_TESTS)
    enable_testing()
    add_subdirectory(tests)
endif()
```

Test directory:

```cmake
add_executable(dsa_tests
    test_main.c
    test_status.c
)

target_link_libraries(dsa_tests PRIVATE dsa_test Unity)

add_test(NAME dsa_tests COMMAND dsa_tests)
```

The actual Unity target name must match the target created by the selected pinned Unity revision; do not assume a target name without verifying it.

## 13. Compiler Warning Configuration

Create `cmake/CompilerWarnings.cmake` with the initial baseline:

| Compiler | Required options |
|---|---|
| GCC | `-Wall -Wextra -Wpedantic` |
| Clang | `-Wall -Wextra -Wpedantic` |
| MSVC | `/W4` |

Options must be selected conditionally using compiler identification; do not pass GCC or Clang options to MSVC. Warnings apply to project-owned targets, including production and test code. Third-party dependency warnings should not be treated as project-owned diagnostics unless explicitly configured. Do not use blanket warning suppression in this milestone.

## 14. Sanitizer Configuration

Create `cmake/Sanitizers.cmake` supporting AddressSanitizer and UndefinedBehaviorSanitizer where the compiler and platform support them. The project must:

- Detect compiler support.
- Apply instrumentation to production and test source files in sanitizer builds.
- Apply required link options to test executables.
- Avoid unsupported sanitizer combinations.
- Report unsupported configurations clearly.
- Keep ordinary builds free of sanitizer requirements.

Do not assume every compiler supports both sanitizers. The Windows llvm-mingw configuration must be evaluated independently; do not claim sanitizer support until an actual build and test run confirms it.

## 15. CMake Configuration Responsibilities

The top-level `CMakeLists.txt` should: declare the project; configure C17; define build options; include reusable modules; define production sources; create the production library; configure include directories; apply warnings; configure sanitizers when requested; include CTest; add the test directory when enabled. Add future demonstration and benchmark directories only when their options are enabled and implementations exist.

`src/CMakeLists.txt` owns production source organization. `tests/CMakeLists.txt` owns test dependency integration, test-library creation, test-executable creation, and test registration. Avoid placing all build logic in the top-level file.

## 16. Build Presets

`CMakePresets.json` should provide consistent configurations:

| Preset | Purpose |
|---|---|
| default | Standard development configuration |
| debug | Debug build |
| release | Release build |
| sanitizers | Debug build with supported sanitizers |
| production | Production library without tests or demo |

Presets must not hardcode a developer's local compiler path or machine-specific directory. Use generator-neutral configuration where practical. Multi-configuration generators must use configuration selection through build and test commands. `CMakeUserPresets.json` is for local overrides and must be ignored by Git.

## 17. Documentation Requirements

The foundation milestone must provide:

- A root README build section.
- The required CMake version and the C17 requirement.
- The compiler warning baseline.
- Dependency acquisition instructions.
- Build and test commands, including production-only builds.
- Sanitizer configuration instructions.
- A clear statement that platform support is verified only after successful testing.

The README must link to the contribution guide if one exists. Documentation must not claim that future data structures, algorithms, benchmarks, or platform configurations are implemented.

## 18. Initial Build Commands

```bash
# Development
cmake -S . -B build/default
cmake --build build/default
ctest --test-dir build/default --output-on-failure

# Debug
cmake -S . -B build/debug -DCMAKE_BUILD_TYPE=Debug

# Release
cmake -S . -B build/release -DCMAKE_BUILD_TYPE=Release

# Sanitizers
cmake -S . -B build/sanitizers \
  -DCMAKE_BUILD_TYPE=Debug \
  -DDSA_ENABLE_SANITIZERS=ON
cmake --build build/sanitizers
ctest --test-dir build/sanitizers --output-on-failure
```

The `CMAKE_BUILD_TYPE` examples apply to single-configuration generators. Multi-configuration generators require configuration selection through build and test commands.

## 19. Initial Verification Requirements

| Configuration | Expected verification |
|---|---|
| Standard development | Configure, build, test |
| Debug | Configure, build, test |
| Release | Configure, build, test |
| Production-only | Build without tests or demo |
| Sanitizers | Build and test where supported |

At least one supported local compiler must successfully complete the full foundation verification before the milestone is marked complete. Additional platform configurations should be added to CI as their toolchains become available.

### 19.1 Production Isolation Verification

- The production library does not link against Unity.
- The production library does not compile test allocator sources.
- Test-control headers are not exposed through public include directories.
- The demonstration target, when introduced, links against `dsa`.
- Production-only configuration does not fetch Unity.

### 19.2 Test Infrastructure Verification

- CTest discovers the test executable.
- All initial status tests execute.
- Allocation-control tests execute.
- Failed tests produce a nonzero process status.
- The test suite releases all tracked allocations.

## 20. Continuous Integration Foundation

Introduce a GitHub Actions workflow only after the local build configuration is established. Initial CI responsibilities:

- Configure CMake.
- Build the production library and the test suite.
- Run CTest.
- Verify the production-only configuration.
- Run sanitizer checks where supported.

Documentation checks should integrate through the repository's existing quality tooling rather than introducing duplicate Vale or Markdown lint configurations. Platform jobs should reflect the toolchains actually configured and tested. A successful Linux build does not establish Windows or macOS compatibility.

## 21. Implementation Sequence

1. Inspect existing repository structure and configuration.
2. Confirm no conflicting CMake project or dependency arrangement exists.
3. Establish the initial directory structure.
4. Configure C17 and project metadata.
5. Define the shared status interface and implement status-to-string behavior.
6. Create the production allocator interface and implementation.
7. Integrate a pinned Unity dependency.
8. Create the test allocator and allocation controls.
9. Create the production and test library targets.
10. Create the initial Unity test executable and register it with CTest.
11. Configure compiler warnings and optional sanitizers.
12. Add CMake presets and document local build and verification commands.
13. Execute the required verification matrix.
14. Record the milestone completion report.

Do not begin Dynamic Array implementation until this milestone passes its acceptance criteria.

## 22. Milestone Acceptance Criteria

**Project Structure**
- [ ] Project structure is established.
- [ ] Public and private headers are separated.
- [ ] Production and test responsibilities are separated.
- [ ] Existing repository conventions are preserved.

**Build System**
- [ ] CMake minimum version is configured.
- [ ] C17 is required and compiler extensions are disabled.
- [ ] Build options are defined.
- [ ] Production library, test library, and test executable build.
- [ ] Production-only configuration works.

**Dependencies and Testing**
- [ ] Unity revision is pinned to an immutable commit.
- [ ] Unity is excluded from production builds.
- [ ] CTest discovers the test executable.
- [ ] Initial status tests pass.
- [ ] Allocation-control tests pass.
- [ ] Test-only allocation support is isolated.

**Quality and Verification**
- [ ] Compiler warning configuration is active.
- [ ] Sanitizer configuration is implemented where supported.
- [ ] Debug and Release configurations build and test.
- [ ] Production-only build succeeds.
- [ ] Verification results are documented.
- [ ] No unsupported platform claims are made.

## 23. Milestone Completion Report

| Field | Result |
|---|---|
| Milestone | 01 — Project Foundation |
| Commit | Actual commit identifier |
| CMake version | Verified version |
| Compiler | Name and version |
| Platform | Operating system and architecture |
| C standard | C17 |
| Unity revision | Exact pinned commit |
| Production build | Passed or failed |
| Test build | Passed or failed |
| CTest | Passed or failed |
| Debug build | Passed or failed |
| Release build | Passed or failed |
| Production-only build | Passed or failed |
| Sanitizer verification | Passed, unsupported, or not run |
| Known issues | Outstanding issues |

Do not mark the milestone complete based on configuration files alone. The required builds and tests must actually execute successfully.

**Milestone principle:** establish the build and verification foundation before implementing the first data structure. Every subsequent component must inherit the same engineering standards.
