# Module 04 — Test Architecture and Verification Specification

## 1. Purpose

This document defines the testing and verification architecture for the Module 04 Data Structures and Algorithms Library. It translates the public API contract into a systematic verification strategy covering:

- Public API behavior and data structure invariants
- Algorithm correctness and memory ownership
- Allocation failures and boundary conditions
- Error handling and integration behavior
- Compiler diagnostics, runtime memory verification, and platform compatibility

The objective is to make correctness measurable and repeatable throughout implementation.

## 2. Testing Principles

1. Every public operation must have corresponding tests.
2. Tests must verify documented behavior, not implementation details.
3. Normal, boundary, invalid, and failure scenarios must be covered.
4. Tests must be independent and repeatable.
5. Each test must clean up the resources it creates.
6. Allocation failures must be tested where allocation is part of an operation.
7. Invariants must remain valid after successful and unsuccessful operations.
8. Tests must run independently of the demonstration application.
9. Production code must not depend on test-only infrastructure.
10. Verification claims must reflect tests that were actually executed.

## 3. Test Technology

| Area | Technology |
|---|---|
| Testing framework | Unity (version pinned before implementation) |
| Test execution | CTest |
| Build configuration | CMake |
| Compiler diagnostics | GCC and Clang |
| Memory verification | AddressSanitizer where supported |
| UB verification | UndefinedBehaviorSanitizer where supported |
| Allocation failure testing | Controlled test-only allocator |
| Coverage measurement | Platform-supported coverage tooling |

Unity is the selected unit-testing framework; its version and integration are established during the project foundation milestone. CTest discovers and executes test executables registered by CMake.

## 4. Test Project Organization

```text
tests/
├── CMakeLists.txt
├── test_main.c
├── test_status.c
├── test_dynamic_array.c
├── test_linked_list.c
├── test_stack.c
├── test_queue.c
├── test_hash_table.c
├── test_search.c
├── test_sort.c
├── test_helpers/
│   ├── test_helpers.h
│   └── test_helpers.c
├── test_support/
│   ├── allocation_control.h
│   └── allocation_control.c
└── extensions/
    ├── test_binary_search_tree.c
    └── CMakeLists.txt
```

### Test File Responsibilities

| File | Responsibility |
|---|---|
| `test_main.c` | Unity test registration and execution |
| `test_status.c` | Status-to-string behavior |
| `test_dynamic_array.c` | Dynamic array operations and invariants |
| `test_linked_list.c` | Linked-list operations and node integrity |
| `test_stack.c` | LIFO behavior and stack operations |
| `test_queue.c` | FIFO behavior and circular-buffer operations |
| `test_hash_table.c` | Key-value operations and collision handling |
| `test_search.c` | Searching correctness and preconditions |
| `test_sort.c` | Sorting correctness, stability, and failure behavior |
| `test_helpers/` | Shared test utilities |
| `test_support/` | Controlled allocation and failure injection |
| `extensions/` | Optional advanced-extension tests |

## 5. Test Structure and Naming

Tests follow **Arrange-Act-Assert**:

1. **Arrange:** prepare inputs and required objects.
2. **Act:** execute the operation under test.
3. **Assert:** verify the result and expected state.

Test names describe observable behavior, for example:

```c
void test_dynamic_array_append_increases_size(void);
void test_dynamic_array_remove_returns_removed_value(void);
void test_linked_list_remove_preserves_remaining_order(void);
void test_stack_pop_returns_last_pushed_value(void);
void test_queue_dequeue_returns_first_enqueued_value(void);
void test_hash_table_insert_replaces_existing_value(void);
void test_binary_search_rejects_invalid_arguments(void);
void test_merge_sort_preserves_input_when_allocation_fails(void);
```

Tests must not depend on execution order or on state left by other tests.

## 6. Shared Test Helpers

`test_helpers` may provide integer comparators, test data generators, array comparison helpers, state-verification helpers, cleanup assertions, test record structures, and reusable fixtures.

Helpers must stay focused on testing responsibilities and must not become alternative implementations of production functionality.

## 7. Dynamic Array Test Specification

### 7.1 Functional Tests

| Test case | Expected result |
|---|---|
| Create with zero capacity | Empty array created successfully |
| Create with initial capacity | Array created with requested capacity |
| Append an element | Element added |
| Append multiple elements | Insertion order preserved |
| Insert at beginning / middle / end | Elements placed correctly; others shifted |
| Remove first / middle / last element | Correct value returned |
| Get / Set valid index | Correct value returned or updated |
| Reserve larger capacity | Capacity increased |
| Reserve smaller capacity | Existing capacity retained |
| Clear array | Size becomes zero |
| Destroy array | Resources released, handle becomes null |

### 7.2 Boundary and Error Tests

- Null array handle and null output pointer
- Invalid insertion, removal, and access indices
- Operations on an empty array
- Append when capacity is exhausted
- Capacity growth overflow
- Allocation failure during creation and growth

### 7.3 Invariant Tests

After every operation:

- Size never exceeds capacity.
- Existing elements retain their order.
- Successful removal decreases size by one; successful insertion increases it by one.
- Failed growth preserves existing contents.
- Clear preserves allocated capacity.

## 8. Singly Linked List Test Specification

### 8.1 Functional Tests

| Test case | Expected result |
|---|---|
| Create list | Empty list created |
| Push front / back | New element becomes head / tail |
| Insert at beginning / middle / end | Node inserted in correct position |
| Remove head / middle / tail | Correct links and value handling |
| Get valid index | Correct value returned |
| Find existing value | First matching index returned |
| Find missing value | `DSA_STATUS_NOT_FOUND` |
| Clear / Destroy | All nodes released; resources freed |

### 8.2 Boundary and Error Tests

Null handles and output pointers; operations on an empty list; invalid indices; single-element removal; repeated values; node allocation failure; repeated clearing; destruction of an empty list.

### 8.3 Invariant Tests

- Empty list has null head and tail.
- Nonempty list has valid head and tail; tail's next pointer is null.
- Node count matches reported size.
- Traversal visits every node exactly once.
- Failed allocation does not modify links or size.

## 9. Stack Test Specification

### 9.1 Functional Tests

Create empty stack; push one and multiple elements; peek top element; pop returns latest element; repeated pops follow reverse insertion order; clear and reuse; destroy releases resources.

### 9.2 Boundary and Error Tests

Null handles and output pointers; pop/peek on empty stack; push beyond capacity; allocation failure during growth; repeated clearing; zero initial capacity.

### 9.3 Invariant Tests

- Stack size never exceeds capacity.
- Push increases size by one; successful pop decreases it by one.
- Pop follows LIFO ordering.
- Failed growth preserves existing elements.
- Clear resets size without invalidating the stack.

## 10. Queue Test Specification

### 10.1 Functional Tests

Create empty queue; enqueue one and multiple elements; peek front element; dequeue returns oldest element; repeated dequeues preserve FIFO order; enqueue after dequeue; clear and destroy.

### 10.2 Boundary and Error Tests

Null handles and output pointers; dequeue/peek on empty queue; zero initial capacity; capacity growth; allocation failure during growth; repeated wraparound; growth after wraparound; single-element dequeue; repeated clearing.

### 10.3 Invariant Tests

- Queue size never exceeds capacity.
- Front and rear positions remain valid for the representation.
- Dequeue preserves FIFO ordering.
- Wraparound does not overwrite active elements.
- Growth preserves logical order.
- Failed growth preserves the original queue contents.

## 11. Hash Table Test Specification

### 11.1 Functional Tests

| Test case | Expected result |
|---|---|
| Create table | Empty table created |
| Insert new key | Entry stored |
| Lookup existing key | Correct borrowed value returned |
| Lookup missing key | `DSA_STATUS_NOT_FOUND` |
| Insert duplicate key | Existing value replaced |
| Remove existing / missing key | Entry removed / `NOT_FOUND` |
| Insert multiple keys | All entries accessible |
| Clear / Destroy | Entries removed; internal resources released |
| Reserve capacity | Sufficient capacity established |

### 11.2 Collision Tests

Two keys produce the same bucket index; multiple entries share a chain; lookup succeeds for every colliding key; removing the first, middle, and final chain entries works; remaining entries stay accessible.

Tests verify collision behavior without depending on a particular private node representation.

### 11.3 Ownership Tests

- Keys are copied during insertion.
- Modifying the caller's original key buffer does not change the stored key.
- Removing, clearing, or destroying does not release stored values.
- Replacing a value does not release the previous value.
- Null keys and null values are rejected.

### 11.4 Boundary and Failure Tests

Null handles and keys; empty key; duplicate key replacement; allocation failure while copying a key, creating an entry, or resizing; load-factor threshold reached; large entry counts; collisions.

### 11.5 Invariant Tests

- Every entry is reachable through its correct bucket.
- Stored keys remain valid; entry count matches reported size.
- Removed entries are no longer accessible.
- Replacing a value does not increase size.
- Failed insertion or resizing preserves the original table.

## 12. Searching Algorithm Test Specification

### 12.1 Linear Search

Test first, middle, last element found; missing element; empty and single-element input; duplicate values; unsorted input; null pointers; invalid element size; null comparator; null output index; multiplication overflow.

**Expected behavior:** return the matching index; return `DSA_STATUS_NOT_FOUND` when no match exists; initialize the output index to `SIZE_MAX` before searching.

### 12.2 Binary Search

Test first, middle, last element found; missing element below, above, and between existing elements; empty and single-element input; duplicate values; invalid arguments; multiplication overflow.

Sorted input remains a documented precondition; implementations need not detect unsorted input. When duplicates exist, the initial implementation accepts any matching index.

## 13. Sorting Algorithm Test Specification

### 13.1 Insertion Sort

Test empty and single-element input; already sorted and reverse-sorted input; duplicate elements; negative integers; large input; custom structures; stable ordering; null comparator; invalid element size; null input with nonzero count; multiplication overflow.

### 13.2 Merge Sort

All insertion-sort cases, plus **workspace allocation failure**.

### 13.3 Sorting Invariants

After successful sorting: every original element remains present; elements are ordered according to the comparator; duplicates are preserved; stability is preserved; no memory outside the supplied range is modified. If workspace allocation fails, the input remains unchanged.

## 14. Binary Search Tree Extension Tests

The optional extension has its own suite: empty tree; first insertion; multiple insertions; duplicate rejection; root, existing, and missing lookups; in-order, pre-order, and post-order traversal; empty and single-node traversal; skewed tree; destruction of empty and populated trees; allocation failure during insertion.

Traversal tests verify the exact visit order. Node deletion is not part of the initial extension.

## 15. Controlled Allocation Failure Testing

### 15.1 Internal Allocation Interface

```c
void *dsa_allocate(size_t size);
void *dsa_allocate_zeroed(size_t count, size_t size);
void *dsa_resize(void *pointer, size_t size);
void dsa_release(void *pointer);
```

Production implementations delegate to standard C allocation; test builds substitute controlled behavior. This interface is private and must not become part of the public API.

### 15.2 Failure Injection Capabilities

Fail the next allocation; fail after a specified number of successes; count attempts and successes; track active allocations; reset failure configuration; detect unreleased test allocations.

### 15.3 Required Failure Scenarios

Dynamic array creation and growth; linked-list node allocation; stack and queue growth; hash-table key allocation, node allocation, and resizing; merge-sort workspace allocation; BST node allocation.

### 15.4 Production Isolation

Test-only allocation controls must never be included in production builds. The production library retains standard C allocation behavior, and the test allocator must not change public signatures or documented ownership.

## 16. Integration Testing

| Scenario | Components | Expected behavior |
|---|---|---|
| Record management | Dynamic array, searching, sorting | Records stored, located, and ordered |
| Task processing | Queue | Tasks processed in FIFO order |
| Expression validation | Stack | Delimiters validated using LIFO |
| Record lookup | Hash table | Records retrieved using string keys |
| Collection operations | Linked list | Elements inserted, found, and removed |
| Searchable collection | Dynamic array, sorting, searching | Sorted elements searched correctly |
| Application workflow | Multiple components | Demonstration uses public APIs |

Integration tests consume public interfaces, not private structures.

## 17. Test Build Configuration

```cmake
option(DSA_BUILD_TESTS "Build the test suite" ON)
option(DSA_BUILD_DEMO "Build the demonstration application" ON)
option(DSA_BUILD_BENCHMARKS "Build optional benchmarks" OFF)
option(DSA_ENABLE_SANITIZERS "Enable supported sanitizers" OFF)
```

These are proposed names; the final names must remain consistent across CMake configuration, documentation, and CI workflows.

```cmake
include(CTest)

if(DSA_BUILD_TESTS)
    enable_testing()
    add_subdirectory(tests)
endif()
```

The test executable links against the library and the selected Unity dependency.

## 18. Compiler Warning Requirements

Core code compiles with a strict warning baseline:

```text
-Wall -Wextra -Wpedantic
```

Additional warnings may be introduced after evaluating portability and usefulness. Warnings must be reviewed rather than suppressed indiscriminately. Compiler-specific options must be applied conditionally so unsupported options do not break other toolchains.

## 19. Sanitizer Verification

**AddressSanitizer** detects heap and stack buffer overflows, use-after-free, double-free, and invalid memory access.

**UndefinedBehaviorSanitizer** detects signed integer overflow, invalid shifts, misaligned access, and other supported forms of undefined behavior.

Instrumentation applies to library and test code, and required link options must reach the final test executable. Sanitizer support varies by compiler and platform; unsupported configurations must be reported explicitly rather than silently treated as successful.

## 20. Code Coverage

| Coverage measure | Target |
|---|---|
| Line coverage | At least 90% |
| Branch coverage | At least 85%, where supported |
| Public API functions | All required functions exercised |

These are engineering targets, not proof of correctness. Coverage must be interpreted alongside test quality, failure scenarios, and code review.

## 21. Benchmarking Strategy

Benchmarks are separate from correctness tests. The benchmark suite may compare:

- Dynamic array and linked-list access patterns
- Stack and queue operation costs
- Hash-table lookup under different load factors
- Linear search versus binary search
- Insertion sort versus merge sort
- Different input sizes and distributions

Every benchmark records dataset size, input characteristics, operation measured, compiler and version, build configuration, platform, and timing methodology.

Avoid fixed performance thresholds in automated tests unless the target platform and build configuration are controlled. Benchmarks inform engineering judgment; they do not replace correctness verification.

## 22. Verification Workflow

Each milestone follows this verification sequence:

1. Build the library and test executable.
2. Run the full CTest suite.
3. Run component tests for the milestone.
4. Run integration tests where applicable.
5. Run sanitizer builds where supported.
6. Run controlled allocation-failure tests.
7. Review compiler warnings.
8. Check coverage against targets.
9. Document verification results and limitations.

A milestone is not complete until its verification results are recorded and any known limitations are documented.

## 23. Platform Verification

Verification claims must match actual execution on each platform. A platform is considered verified for a component only when the relevant tests have been built and executed there.

Supported toolchains:

| Platform | Compiler | Sanitizers |
|---|---|---|
| Linux | Clang | AddressSanitizer, UndefinedBehaviorSanitizer where supported |
| macOS | Apple Clang | AddressSanitizer where supported |
| Windows | llvm-mingw | As supported by the toolchain |

Unsupported or unverified configurations must be stated explicitly in the test report.

## 24. Reporting and Traceability

Verification results should record:

- Commit or revision tested
- Compiler, version, and build configuration
- Platform and operating system
- Test suite results
- Sanitizer results
- Coverage summary
- Known defects or limitations

Each defect found during verification should be traceable to a test or a documented manual check. Each fixed defect should have a regression test where practical.

## 25. Compliance

The test architecture is considered satisfied when:

- Every public API function has tested coverage of its documented contract.
- Normal, boundary, invalid, and failure scenarios are exercised.
- Invariants are verified after both successful and failed operations.
- Allocation failures are tested through controlled test-only support.
- Sanitizer and compiler-diagnostic results are recorded.
- Integration scenarios confirm the components work together through public interfaces.
- Verification claims reflect tests that were actually executed on the stated platforms.
- Test-only infrastructure is absent from production builds.

Verification is not a one-time activity. As the library evolves, tests must be updated to preserve contract coverage and regression protection.
