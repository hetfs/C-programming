# Module 04 — CMake Architecture and Build Target Specification

## 1. Purpose

This document defines the CMake architecture for the Module 04 Data Structures and Algorithms Library, establishing project configuration, C17 requirements, build options, target responsibilities, production/test separation, dependency integration, warning and sanitizer policies, build presets, and CTest integration. The goal is a maintainable build architecture that supports incremental implementation without repeated restructuring.

## 2. Build Architecture Principles

1. Production code must remain independent of test infrastructure.
2. Public headers must be separated from private implementation headers.
3. C17 must be enforced consistently.
4. Dependencies must be explicit and reproducible.
5. Tests must be optional at configuration time.
6. Third-party dependencies must not enter production targets unnecessarily.
7. Compiler options must be applied according to compiler capabilities.
8. Sanitizers must be opt-in and platform-aware.
9. CMake targets must express actual dependency relationships.
10. Build configuration must remain independent of developer-specific paths.

## 3. Required CMake Version

```cmake
cmake_minimum_required(VERSION 3.24)
```

CMake 3.24 is the baseline for the selected configuration and dependency-management approach. The project must not silently depend on commands from newer CMake versions without updating its minimum version.

## 4. Project Configuration

The root `CMakeLists.txt` owns project-level configuration: declaring the project, setting the C language standard, defining build options, including reusable modules, establishing shared target configuration, adding production sources, and adding optional test targets.

```cmake
project(
    dsa
    VERSION 0.1.0
    DESCRIPTION "A portable C17 data structures and algorithms library"
    LANGUAGES C
)
```

### C Language Standard

```cmake
set(CMAKE_C_STANDARD 17)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_C_EXTENSIONS OFF)
```

The project uses ISO C17 rather than compiler-specific extensions. Target-level C standard requirements should also be applied to project-owned targets.

## 5. Build Options

```cmake
option(DSA_BUILD_TESTS "Build the test suite" ON)
option(DSA_BUILD_DEMO "Build the demonstration application" OFF)
option(DSA_BUILD_BENCHMARKS "Build optional benchmarks" OFF)
option(DSA_ENABLE_SANITIZERS "Enable supported sanitizers" OFF)
```

`DSA_BUILD_DEMO` and `DSA_BUILD_BENCHMARKS` default to `OFF` because their implementations belong to later milestones. An enabled option must not create an empty or misleading target; until its implementation exists, CMake should report that the requested feature is not yet available.

## 6. Target Architecture

| Target | Type | Purpose |
|---|---|---|
| `dsa` | STATIC | Production library |
| `dsa_test` | STATIC | Test-instrumented library |
| `dsa_tests` | EXECUTABLE | Automated test runner |
| `Unity` | Dependency | Unit-testing framework |

Future targets: `dsa_demo` (EXECUTABLE, demonstration milestone) and `dsa_benchmarks` (EXECUTABLE, benchmarking milestone).

### 6.1 Production Library

Contains only production implementation files:

```cmake
add_library(dsa STATIC
    ${DSA_COMMON_SOURCES}
    src/internal/allocator.c
)
```

Public include directory: `include/`. Private include directory: `src/`. The library must not expose private allocator declarations or test-control headers.

### 6.2 Test Library

Compiles the same common production sources but substitutes the allocator implementation:

```cmake
add_library(dsa_test STATIC
    ${DSA_COMMON_SOURCES}
    tests/test_support/test_allocator.c
)
```

It must not compile `src/internal/allocator.c`. The test allocator must provide the same internal allocation function signatures as the production allocator.

### 6.3 Test Executable

```cmake
add_executable(dsa_tests
    tests/test_main.c
    tests/test_status.c
    tests/test_allocation_control.c
)
```

It links against `dsa_test` and Unity, and must not link against the production library as a second implementation.

## 7. Shared Source Configuration

Define common production sources once:

```cmake
set(DSA_COMMON_SOURCES
    src/status.c
)

add_library(dsa STATIC
    ${DSA_COMMON_SOURCES}
    src/internal/allocator.c
)

add_library(dsa_test STATIC
    ${DSA_COMMON_SOURCES}
    tests/test_support/test_allocator.c
)
```

This prevents source-list drift as components are added. Every new production source must be added to the common list unless it is intentionally specific to one build configuration.

## 8. Shared Target Configuration

Create `cmake/ProjectTargets.cmake` providing a reusable function for project-owned targets:

```cmake
function(dsa_configure_target target_name)
    target_compile_features(${target_name} PUBLIC c_std_17)

    set_target_properties(${target_name} PROPERTIES
        C_STANDARD 17
        C_STANDARD_REQUIRED ON
        C_EXTENSIONS OFF
    )

    dsa_apply_compiler_warnings(${target_name})
endfunction()
```

Ensure public language requirements are appropriate for each target. Apply sanitizer configuration separately because it is optional. Do not use global `CMAKE_C_FLAGS` to configure individual project targets.

## 9. Public and Private Include Directories

```cmake
target_include_directories(dsa
    PUBLIC
        $<BUILD_INTERFACE:${PROJECT_SOURCE_DIR}/include>
    PRIVATE
        ${PROJECT_SOURCE_DIR}/src
)

target_include_directories(dsa_test
    PUBLIC
        ${PROJECT_SOURCE_DIR}/include
    PRIVATE
        ${PROJECT_SOURCE_DIR}/src
        ${PROJECT_SOURCE_DIR}/tests/test_support
)
```

The test executable may require its own test-support include path. Private implementation headers must not become part of the public API. Installation and export interfaces are deferred until packaging requirements are defined.

## 10. Unity Dependency Integration

Unity is the selected unit-testing framework and must be pinned to an immutable upstream commit:

```cmake
include(FetchContent)

FetchContent_Declare(
    unity
    GIT_REPOSITORY https://github.com/ThrowTheSwitch/Unity.git
    GIT_TAG <PINNED_COMMIT>
    GIT_SHALLOW FALSE
)

FetchContent_MakeAvailable(unity)
```

`<PINNED_COMMIT>` must be replaced with a verified commit before the build configuration is accepted. Before implementation, inspect the selected revision to determine whether it provides a CMake project, its actual exported target name, its available build options, its required C standard, and its compatibility with the minimum CMake version. Do not assume a target named `Unity` exists without verification.

### 10.1 Dependency Isolation

Unity is fetched only when `DSA_BUILD_TESTS=ON`. Production-only configuration must not require network access to retrieve Unity. Third-party sources must remain outside the project's public include directories.

## 11. CTest Integration

```cmake
include(CTest)

if(DSA_BUILD_TESTS)
    enable_testing()
    add_subdirectory(tests)
endif()
```

The test directory registers the executable:

```cmake
add_test(NAME dsa_tests COMMAND dsa_tests)
```

Tests are discovered through:

```bash
ctest --test-dir build/default --output-on-failure
```

The test runner must return a nonzero process status when Unity reports failures.

## 12. Compiler Warning Policy

Create `cmake/CompilerWarnings.cmake` defining `dsa_apply_compiler_warnings(target_name)`.

| Compiler | Options |
|---|---|
| GCC | `-Wall -Wextra -Wpedantic` |
| Clang | `-Wall -Wextra -Wpedantic` |
| MSVC | `/W4` |

Compiler identification must use CMake's compiler information. Unsupported options must not be passed to unrelated compilers. Warning configuration applies to `dsa`, `dsa_test`, and `dsa_tests`. Third-party targets retain their own warning configuration unless there is a specific reason to override it.

## 13. Sanitizer Policy

Create `cmake/Sanitizers.cmake` defining `dsa_enable_sanitizers(target_name)`. The configuration must:

- Detect supported compiler families and platforms.
- Avoid unsupported compiler options.
- Instrument production sources included in test builds and test source files.
- Apply required runtime link options to the final executable.
- Fail clearly when explicitly requested sanitizers cannot be enabled.

The initial implementation focuses on AddressSanitizer and UndefinedBehaviorSanitizer where supported. Sanitizers are not enabled automatically in ordinary production builds. Do not claim sanitizer compatibility for a platform until the relevant configuration has been built and executed.

## 14. CMake Module Organization

```text
cmake/
├── CompilerWarnings.cmake
├── Dependencies.cmake
├── ProjectTargets.cmake
└── Sanitizers.cmake
```

| File | Responsibility |
|---|---|
| `CompilerWarnings.cmake` | Compiler-specific warning configuration |
| `Dependencies.cmake` | Third-party dependency integration |
| `ProjectTargets.cmake` | Shared project target configuration |
| `Sanitizers.cmake` | Optional sanitizer configuration |

Each module should expose a small number of clearly named functions or responsibilities. Avoid creating a separate module for every individual target.

## 15. Build Presets

The committed `CMakePresets.json` provides portable development configurations:

| Preset | Purpose |
|---|---|
| `default` | Standard development build |
| `debug` | Debug build |
| `release` | Release build |
| `sanitizers` | Debug build with supported sanitizers |
| `production` | Production library without tests and demo |

```json
{
  "version": 6,
  "cmakeMinimumRequired": {
    "major": 3,
    "minor": 24,
    "patch": 0
  },
  "configurePresets": [
    {
      "name": "default",
      "generator": "Ninja",
      "binaryDir": "${sourceDir}/build/default",
      "cacheVariables": {
        "DSA_BUILD_TESTS": "ON",
        "DSA_BUILD_DEMO": "OFF",
        "DSA_BUILD_BENCHMARKS": "OFF"
      }
    }
  ]
}
```

This is a structural example. The final preset design must account for generator availability and the intended cross-platform workflow. Do not require Ninja unless the repository explicitly adopts it as a project prerequisite.

### 15.1 Local Presets

`CMakeUserPresets.json` is for developer-specific configuration and must not be committed. It may contain local compiler paths, generators, and machine-specific build directories.

## 16. Production-Only Configuration

```bash
cmake -S . -B build/production \
    -DDSA_BUILD_TESTS=OFF \
    -DDSA_BUILD_DEMO=OFF \
    -DDSA_BUILD_BENCHMARKS=OFF
```

This configuration must configure without Unity, build the production library, exclude test-support sources, exclude test-control headers from public interfaces, and avoid unnecessary test dependencies. This is a required architectural verification, not an optional optimization.

## 17. Future Extension Rules

New components follow the established target architecture. For example, adding the dynamic array introduces its production source and public header without changing the overall target model:

```cmake
set(DSA_COMMON_SOURCES
    src/status.c
    src/dynamic_array.c
)
```

The production and test libraries inherit the implementation automatically. The test suite gains `tests/test_dynamic_array.c`. Demonstration and benchmark targets must remain independent of the production library's internal implementation.

## 18. Required Build Verification

| Configuration | Required result |
|---|---|
| Default | Configure, build, test |
| Debug | Configure, build, test |
| Release | Configure, build, test |
| Production-only | Configure and build |
| Sanitizers | Configure, build, test where supported |

A successful configure is not sufficient evidence that a target builds correctly. A successful build is not sufficient evidence that the tests pass. Each result must be recorded separately.

## 19. Architecture Acceptance Criteria

The CMake architecture is approved for implementation when:

- CMake minimum version is declared and C17 is enforced.
- Compiler extensions are disabled.
- Build options have defined responsibilities.
- Production and test libraries are separate, with common production sources defined once.
- Allocator implementations are mutually exclusive per target.
- Unity is pinned and isolated.
- CTest registration is specified.
- Compiler warnings are target-scoped.
- Sanitizer configuration is optional and platform-aware.
- Production-only builds do not require test dependencies.
- Presets do not hardcode local machine paths.
- Future components can be added without restructuring the build system.

**Build-system principle:** CMake should describe the architecture of the software, not become a second implementation of it.
