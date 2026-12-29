# Module 04 — Milestone 01 Implementation Checklist

## 1. Implementation Objective

Implement the project foundation described in the Milestone 01 specification. The implementation must establish a reproducible C17 build, separate production and test configurations, integrate the selected testing framework, and provide initial automated verification infrastructure. No data structure implementation is included.

## 2. Repository Inspection Gate

Before creating or modifying files, inspect the existing repository:

- [ ] Root directory
- [ ] Existing CMake files
- [ ] Existing compiler configuration
- [ ] `.gitignore`
- [ ] Existing GitHub Actions workflows
- [ ] Existing documentation conventions
- [ ] Existing dependencies and test infrastructure
- [ ] Files that can be reused or must not be overwritten

**Gate:** Do not create duplicate build systems, documentation, or CI workflows.

## 3. Implementation Sequence

### Phase 01 — Project Configuration

**Files:** `CMakeLists.txt`, `CMakePresets.json`, `.gitignore`

- [ ] Declare the CMake project.
- [ ] Require C17 and disable C language extensions.
- [ ] Define build options and include reusable CMake modules.
- [ ] Define production source composition.
- [ ] Add the source directory and conditionally add the test directory.
- [ ] Include CTest.
- [ ] Define portable build presets.
- [ ] Ignore local build directories and `CMakeUserPresets.json`.

**Gate:** CMake must configure the project without compiling any data structures.

### Phase 02 — Public Status Interface

**Files:** `include/dsa/status.h`, `include/dsa/dsa.h`, `src/status.c`

- [ ] Define `dsa_status_t` and `dsa_status_string`.
- [ ] Implement every defined status string.
- [ ] Define behavior for unknown status values.
- [ ] Add public header guards and include only required standard headers.
- [ ] Establish the umbrella header.

**Gate:** The public status interface must compile independently and expose no private implementation details.

### Phase 03 — Internal Allocation Foundation

**Files:** `src/internal/allocator.h`, `src/internal/allocator.c`

- [ ] Define the private allocation interface.
- [ ] Implement allocation, zeroed allocation, resizing, and release using standard C functions.
- [ ] Define zero-size request behavior.
- [ ] Preserve the original allocation when resizing fails.
- [ ] Keep the interface outside public include directories.

**Gate:** Production allocation must work without test infrastructure.

### Phase 04 — Dependency Integration

**Files:** `cmake/Dependencies.cmake`

- [ ] Select an upstream Unity revision and verify it exists.
- [ ] Pin its immutable commit identifier.
- [ ] Inspect its CMake integration and confirm its actual target name.
- [ ] Fetch Unity only when tests are enabled.
- [ ] Keep Unity out of production targets.

**Gate:** A fresh test-enabled configuration must retrieve and configure the pinned dependency successfully.

### Phase 05 — Test Allocation Infrastructure

**Files:** `tests/test_support/allocation_control.h`, `tests/test_support/allocation_control.c`, `tests/test_support/test_allocator.c`

- [ ] Implement the test allocator interface.
- [ ] Track allocation attempts, successes, and active allocations.
- [ ] Implement deterministic failure injection and reset behavior.
- [ ] Implement cleanup verification.
- [ ] Keep control functions separate from the allocator interface.
- [ ] Ensure the production library cannot link to test-control functions.

**Gate:** Allocation failure must be reproducible and test allocations must be accounted for.

### Phase 06 — Production and Test Targets

**Files:** `src/CMakeLists.txt`, `tests/CMakeLists.txt`

- [ ] Define the production library target `dsa`.
- [ ] Define the test library target `dsa_test`.
- [ ] Share common production source files.
- [ ] Substitute the allocator implementation in the test library.
- [ ] Define public and private include directories.
- [ ] Configure C17 on project-owned targets.
- [ ] Configure Unity for the test executable.
- [ ] Define `dsa_tests` and register it with CTest.

**Gate:** Production and test targets must build independently with the correct allocator implementation.

### Phase 07 — Initial Tests

**Files:** `tests/test_main.c`, `tests/test_status.c`, `tests/test_allocation_control.c`

- [ ] Initialize Unity and register the status and allocation-control tests.
- [ ] Test every defined status string and unknown status handling.
- [ ] Test successful allocation, failure injection, counters, and cleanup tracking.

**Gate:** All initial tests must execute through CTest and return a failure status when an assertion fails.

### Phase 08 — Compiler Quality Configuration

**Files:** `cmake/CompilerWarnings.cmake`

- [ ] Detect supported compiler families.
- [ ] Configure GCC, Clang, and MSVC warning options.
- [ ] Apply warnings to project-owned targets.
- [ ] Avoid unsupported compiler flags and blanket warning suppression.

**Gate:** The project must compile with its documented warning baseline.

### Phase 09 — Sanitizer Configuration

**Files:** `cmake/Sanitizers.cmake`

- [ ] Detect compiler and platform support.
- [ ] Configure AddressSanitizer and UndefinedBehaviorSanitizer where supported.
- [ ] Apply compile instrumentation and required executable link options.
- [ ] Report unsupported configurations.
- [ ] Verify that ordinary builds do not require sanitizers.

**Gate:** Sanitizer configuration must be tested rather than assumed to work across platforms.

### Phase 10 — Documentation

**File:** `README.md`

- [ ] Document the project purpose, C17 and CMake requirements.
- [ ] Document dependency acquisition.
- [ ] Document development and production-only build commands.
- [ ] Document test execution and sanitizer configuration.
- [ ] Link to `CONTRIBUTING.md` if it exists.
- [ ] Avoid claims about unimplemented components.

**Gate:** A developer must be able to follow the documented commands from a clean checkout.

### Phase 11 — Continuous Integration

**File:** `.github/workflows/module-04-ci.yml`

- [ ] Configure the initial verified toolchain.
- [ ] Configure CMake, build the production library, build the test suite.
- [ ] Execute CTest and verify the production-only configuration.
- [ ] Add sanitizer verification where supported.
- [ ] Reuse existing repository documentation checks and avoid duplicating existing CI jobs.

**Gate:** CI must pass on the configured platform before additional platform jobs are treated as supported.

## 4. Final Verification Checklist

**Build**
- [ ] Standard development, Debug, Release, production-only, and test-enabled configurations succeed.

**Tests**
- [ ] CTest discovers the test executable.
- [ ] Status tests and allocation-control tests pass.
- [ ] Failed assertions produce a nonzero result.
- [ ] No tracked test allocations remain after cleanup.

**Separation**
- [ ] Production library excludes Unity and test allocator sources.
- [ ] Test library uses the controlled allocator.
- [ ] Public headers expose no private allocator interfaces.
- [ ] Production-only configuration does not fetch Unity.

**Quality**
- [ ] Compiler warnings are enabled.
- [ ] Sanitizer configuration is verified where supported.
- [ ] Documentation matches actual implementation.
- [ ] CI results are recorded and known issues are documented.

## 5. Completion Rule

Milestone 01 is complete only when every mandatory acceptance criterion is satisfied. An existing source file, a successful CMake configuration, or a green documentation check is not sufficient. The build, tests, and production-isolation checks must execute successfully.

## 6. Handoff to Milestone 02

After Milestone 01 passes review, implementation proceeds to **Milestone 02 — Dynamic Array**, which introduces:

- Public dynamic-array interface
- Private dynamic-array implementation
- Capacity management
- Append and insertion
- Removal and access
- Overflow handling
- Allocation failure guarantees
- Unit and invariant tests

No linked-list, stack, queue, or hash-table implementation should be introduced during Milestone 02.

**Implementation rule:** Complete, verify, and review one milestone before starting the next.
