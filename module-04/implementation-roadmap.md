# Module 04 — Implementation Roadmap

This document defines the implementation sequence, engineering requirements, verification activities, and completion criteria for Module 04 — Data Structures and Algorithms. It translates the module's learning objectives, technical standards, API specification, and test architecture into an incremental plan.

Development follows a test-first approach where practical:

1. Define the expected behavior.
2. Establish the API contract and acceptance criteria.
3. Write tests for the expected behavior.
4. Implement the functionality.
5. Run verification checks.
6. Review and correct defects.
7. Document the completed component.

A successful compilation alone does not establish that a component is complete.

## 1. Implementation Goals

The implementation must produce:

- A reusable C17 data structures and algorithms library.
- Consistent public interfaces and error-handling conventions.
- Explicit memory ownership and lifecycle contracts.
- Independently testable components and automated tests.
- A practical demonstration application.
- Reproducible CMake build configurations.
- Documented algorithmic complexity.
- Memory-safety and compiler-diagnostic verification.
- Controlled allocation-failure testing.

## 2. Implementation Principles

### 2.1 Incremental Development
Implement one component or closely related group at a time. Do not introduce multiple unverified components in a single milestone. Each milestone must have a defined scope and measurable completion criteria.

### 2.2 Contract Before Implementation
Define the public API, preconditions, postconditions, error behavior, ownership rules, pointer-validity guarantees, and complexity expectations before implementing. If the contract changes, update its specification and tests first.

### 2.3 Verification Before Progression
Each milestone must pass its tests and acceptance criteria before dependent milestones begin. Verification must cover functional correctness, boundary conditions, invalid arguments, allocation failures, invariants, memory ownership, error handling, and regressions.

### 2.4 Consistent Engineering Standards
All core components must follow ISO C17, CMake conventions, the `dsa_` public prefix, shared status conventions, shared comparison conventions, documented ownership rules, consistent error handling, automated testing, and portable practices.

### 2.5 Correctness Before Optimization
Prioritize correctness, clarity, and maintainability. Performance work must be supported by complexity analysis or reproducible measurements.

### 2.6 Explicit Failure Guarantees
Every operation that can fail must define its effect on existing state. For example, failed dynamic array growth must leave the original array valid; failed merge-sort workspace allocation must leave the input unchanged. Failure behavior is part of the public API contract.

### 2.7 Keep Core Scope Controlled
The mandatory implementation stays aligned with the approved scope. Binary Search Trees are optional. Balanced trees, heaps, graph algorithms, and advanced sorting algorithms are outside the initial scope.

## 3. Technical Decisions and Boundaries

| Area | Decision |
|---|---|
| Language | ISO C17 |
| Build system | CMake |
| Public naming | `dsa_` prefix |
| Testing framework | Unity, pinned version |
| Test execution | CTest |
| Core data structures | Integer-based interfaces |
| Searching/sorting | Generic comparator-based interfaces |
| Hash table keys | Strings, copied by the table |
| Hash table values | Borrowed `void *` values |
| Hash collision resolution | Separate chaining |
| Stack storage | Dynamic-array-backed |
| Queue storage | Circular-buffer-backed |
| BST keys | Integers |
| BST duplicate policy | Reject duplicates |
| BST deletion | Outside initial scope |
| Allocation testing | Controlled test-only allocator |
| Memory verification | AddressSanitizer where supported |
| UB verification | UndefinedBehaviorSanitizer where supported |

### Integer-Based Data Structures
The initial dynamic array, singly linked list, stack, and queue store integers. They do not introduce generic element-size or copying semantics in the initial implementation.

### Generic Algorithms
Searching and sorting use comparator callbacks with a shared contract. Generic algorithms must validate arguments and handle element-size calculations safely.

### Hash Table Ownership
The table owns copies of inserted keys but not their values. Values are borrowed from the caller. `NULL` values are prohibited. Removing an entry releases its copied key but not its value. Destroying the table releases internal storage and copied keys but not borrowed values.

### Optional BST
Uses integer keys; supports insertion, lookup, and traversal. Duplicate keys are rejected with `DSA_STATUS_ALREADY_EXISTS`. Deletion and self-balancing are outside initial scope.

## 4. Dependency and Implementation Sequence

| Milestone | Component | Dependency | Classification |
|---|---|---|---|
| 01 | Project foundation and test infrastructure | None | Mandatory |
| 02 | Dynamic array | Milestone 01 | Mandatory |
| 03 | Singly linked list | Milestone 01 | Mandatory |
| 04 | Stack | Milestone 02 | Mandatory |
| 05 | Circular-buffer queue | Milestone 01 | Mandatory |
| 06 | Hash table | Milestone 01 | Mandatory |
| 07 | Searching algorithms | Milestone 01 | Mandatory |
| 08 | Sorting algorithms | Milestone 01 | Mandatory |
| 09 | Binary Search Tree | Milestone 01 | Optional extension |
| 10 | Integration, demonstration, benchmarking | Core 01–08 | Mandatory |

The hash table uses its own internal collision-chain representation and does not depend on the public linked-list implementation. The BST extension is also independent of the mandatory linked list.

### Dependency Rules
- Milestone 01 establishes the shared foundation.
- Milestones 02 and 03 proceed independently after 01.
- Milestone 04 requires the verified dynamic array.
- Milestones 05 and 06 require only the project foundation.
- Milestones 07 and 08 require shared comparator conventions.
- Milestone 09 is optional and does not block core completion.
- Milestone 10 requires all mandatory components to pass their acceptance criteria.

## 5. Milestone 01 — Project Foundation and Test Infrastructure

**Objective:** Establish the build system, project structure, shared conventions, allocation abstraction, and testing foundation.

**Entry Criteria:** Module architecture and scope defined; API specifications available; test architecture defined; C17 and CMake selected; public conventions ready for approval.

**Implementation Tasks:**

1. Establish the project directory structure.
2. Configure the minimum supported CMake version.
3. Enforce C17.
4. Define the main library target.
5. Establish shared public status definitions.
6. Establish the comparison-function interface.
7. Define the initial public include structure.
8. Configure compiler warning options.
9. Add optional sanitizer configuration.
10. Integrate Unity using a pinned version.
11. Integrate CTest.
12. Establish the test executable and test-support infrastructure.
13. Introduce the internal allocation abstraction.
14. Add the demonstration application target.
15. Add the optional benchmark target.
16. Configure platform-aware build options.
17. Document build and test commands.

**Shared Status Convention:** Establish the `dsa_status` type with initial values:

- `DSA_STATUS_OK`, `DSA_STATUS_INVALID_ARGUMENT`, `DSA_STATUS_OUT_OF_MEMORY`
- `DSA_STATUS_OUT_OF_RANGE`, `DSA_STATUS_EMPTY`, `DSA_STATUS_NOT_FOUND`
- `DSA_STATUS_ALREADY_EXISTS`, `DSA_STATUS_OVERFLOW`

**Comparison Convention:**

```c
typedef int (*dsa_compare_fn)(const void *left, const void *right);
```

Returns negative when left precedes right, zero when equivalent, positive when left follows right.

**Allocation Abstraction:** Internal interface: `dsa_allocate`, `dsa_allocate_zeroed`, `dsa_resize`, `dsa_release`. Production delegates to standard C allocation. Test builds substitute controlled behavior without changing the public API.

**Expected Foundation:**

```text
module-04/
├── CMakeLists.txt
├── README.md
├── docs/
│   ├── architecture.md
│   ├── api.md
│   └── testing.md
├── include/dsa/
│   ├── status.h
│   └── compare.h
├── src/
│   ├── status.c
│   └── internal/allocator.h
├── tests/
│   ├── CMakeLists.txt
│   ├── test_main.c
│   ├── test_status.c
│   └── test_support/
│       ├── allocation_control.h
│       └── allocation_control.c
├── examples/CMakeLists.txt
└── benchmarks/CMakeLists.txt
```

**Verification Tasks:** Configure and build the project; execute the initial CTest suite; verify C17 enforcement, warnings, sanitizer configuration where supported; confirm production allocation behavior; confirm controlled allocation failures work in test builds and cannot enter production; confirm reproducible Unity integration.

**Exit Criteria:** Project configures and builds; C17 enforced; status definitions tested; comparison convention documented; Unity and CTest work; allocation abstraction works in both configurations; production and test-support responsibilities separated.

**Documentation Deliverables:** README, architecture, build instructions, testing instructions, status and comparison documentation, allocation strategy, test infrastructure documentation.

## 6. Milestone 02 — Dynamic Array

**Objective:** Implement a reusable integer-based dynamic array with controlled capacity management and safe element operations.

**Entry Criteria:** Milestone 01 complete; shared conventions and allocation abstraction available; API contract approved.

**Implementation Tasks:** Opaque handle; internal representation; creation and destruction; append; insert at index; remove at index; get; replace; reserve capacity; clear; size/capacity queries; empty-state query; growth strategy; allocation-size overflow handling; pointer-invalidation behavior; preserve original array on allocation-dependent failure.

**Required Invariants:**
- Elements ≤ capacity.
- Allocated storage remains valid while the array exists.
- Capacity sufficient for stored elements.
- Positions consistent after insertion and removal.
- Size accurately reflects element count.
- Failed operations do not corrupt the array.

**Verification Tasks:** Empty creation/destruction; append to empty; multiple appends; insert at beginning/middle/end; remove at beginning/middle/end; access valid and invalid indices; replace; reserve; automatic growth; clear and reuse; allocation failure on creation and growth; capacity and allocation-size overflow; repeated create/destroy.

**Exit Criteria:** Public operations match contracts; capacity management correct; allocation failures handled safely; existing elements valid after failed growth; invariants preserved; tests and sanitizers pass; complexity documented.

**Documentation Deliverables:** API reference, internal representation and growth strategy, ownership and pointer-validity rules, complexity table, allocation-failure behavior, test coverage summary.

## 7. Milestone 03 — Singly Linked List

**Objective:** Implement a reusable integer-based singly linked list with safe node management and predictable lifecycle behavior.

**Entry Criteria:** Milestone 01 complete; shared conventions available; API contract approved.

**Implementation Tasks:** Opaque handle; node representation; creation and destruction; insert at front/back/index; remove at index; get; find; clear; size and empty queries; handle allocation and index failures; preserve invariants in every operation.

**Required Invariants:**
- Every reachable node is valid.
- Head pointer is valid.
- Tail pointer (if maintained) references the final node.
- Final node terminates the list.
- Stored size matches reachable node count.
- Removal leaves no dangling internal links.
- Failed node allocation does not modify the existing list.

**Verification Tasks:** Empty create/destroy; insert into empty list; front and back insertion; insertion at various positions; removal of first/middle/last nodes; single-element removal; find existing and missing values; empty-list operations; invalid indices; node allocation failure; clear and reuse; repeated create/destroy.

**Exit Criteria:** Public operations match contracts; node allocation/deallocation correct; invariants valid; failure scenarios do not corrupt the list; tests and memory checks pass.

**Documentation Deliverables:** API reference, node representation and lifecycle, invariant documentation, complexity table, allocation-failure behavior, test coverage summary.

## 8. Milestone 04 — Stack

**Objective:** Implement a stack using dynamic-array-backed integer storage.

**Entry Criteria:** Milestone 02 complete; dynamic array operations verified; stack API contract approved.

**Implementation Tasks:** Opaque handle; creation and destruction; push; pop; peek; clear; size and empty queries; empty-stack behavior; preserve state on failure.

**Required Invariants:**
- LIFO ordering.
- Size reflects stored element count.
- Top element is the most recently pushed.
- Pop removes only the top element.
- Peek does not modify the stack.
- Failed operations do not alter the stack unexpectedly.

**Verification Tasks:** Empty create/destroy; single push; multiple pushes; LIFO ordering; peek without removal; pop until empty; pop on empty; peek on empty; clear and reuse; underlying allocation failures; repeated create/destroy.

**Exit Criteria:** LIFO correct; operations follow error conventions; dynamic array integration reliable; invariants preserved; tests pass.

**Documentation Deliverables:** API reference, storage strategy, complexity, lifecycle and ownership, test coverage summary.

## 9. Milestone 05 — Circular-Buffer Queue

**Objective:** Implement a queue using a dynamically allocated circular buffer.

**Entry Criteria:** Milestone 01 complete; queue API contract approved; circular-buffer indexing strategy documented.

**Implementation Tasks:** Opaque handle; buffer, capacity, head, and size fields; creation and destruction; enqueue; dequeue; peek; clear; size and empty queries; circular index calculations; capacity growth where required; wraparound handling; allocation failure without losing queued elements.

**Required Invariants:**
- FIFO ordering.
- Head identifies the next element to remove.
- Size ≤ capacity.
- Occupied logical positions map to valid buffer positions.
- Wraparound preserves logical ordering.
- Resizing preserves FIFO order.
- Failed growth preserves the original queue state.

**Verification Tasks:** Empty create/destroy; single enqueue; multiple enqueues; FIFO ordering; dequeue until empty; dequeue on empty; peek; wraparound across buffer end; growth with wrap; clear and reuse; allocation failures; repeated create/destroy.

**Exit Criteria:** FIFO correct; wraparound and growth preserve ordering; error conventions followed; invariants preserved; tests pass.

**Documentation Deliverables:** API reference, circular-buffer design, complexity, lifecycle and ownership, test coverage summary.

## 10. Milestone 06 — Hash Table

**Objective:** Implement a hash table using string keys and separate chaining.

**Entry Criteria:** Milestone 01 complete; hash table API and ownership contract approved.

**Implementation Tasks:** Opaque handle; bucket array and chain-node representation; hash function; creation and destruction; insert (copies key); lookup; remove (frees copied key); clear; size and empty queries; load factor tracking; resize behavior; handle collisions, allocation failures, and duplicate keys.

**Required Invariants:**
- Each entry appears in its correct bucket.
- Each key is stored exactly once.
- Load factor is tracked and bounded by resizing policy.
- Chains remain valid at all times.
- Removing an entry frees its copied key but not its value.
- Table destruction frees internal storage and copied keys but not borrowed values.

**Verification Tasks:** Empty create/destroy; insert and lookup; duplicate insert returns `DSA_STATUS_ALREADY_EXISTS`; remove; lookup missing key; collision chains; resize preserves entries; load-factor threshold; clear; allocation failures during insert and resize; borrowed-value integrity; repeated create/destroy.

**Exit Criteria:** Operations match contracts; collision handling correct; ownership rules preserved; invariants valid; tests and sanitizers pass.

**Documentation Deliverables:** API reference, hashing and collision strategy, ownership rules, complexity (average and worst case), test coverage summary.

## 11. Milestone 07 — Searching Algorithms

**Objective:** Implement generic linear and binary search using the shared comparator interface.

**Entry Criteria:** Milestone 01 complete; comparator conventions approved; API contract approved.

**Implementation Tasks:** Linear search; iterative binary search; recursive binary search; argument validation; element-size-safe pointer arithmetic; documented preconditions for binary search (sorted input).

**Verification Tasks:** Find existing and missing elements; empty input; single-element input; first/last/middle positions; unsorted input behavior for binary search; duplicate values; comparator correctness; invalid arguments; boundary indices.

**Exit Criteria:** Both algorithms correct with documented preconditions; interfaces match the shared comparator; tests pass.

**Documentation Deliverables:** API reference, preconditions, complexity (best/worst/average), test coverage summary.

## 12. Milestone 08 — Sorting Algorithms

**Objective:** Implement generic insertion sort and merge sort using the shared comparator interface.

**Entry Criteria:** Milestone 01 complete; comparator conventions approved; API contract approved.

**Implementation Tasks:** Insertion sort; merge sort with allocated workspace; workspace allocation failure handling (input unchanged); stability preservation; argument validation; element-size-safe arithmetic.

**Verification Tasks:** Already-sorted, reverse-sorted, and randomly ordered input; empty and single-element input; duplicate values (stability); allocation failure for merge-sort workspace; comparator correctness; invalid arguments.

**Exit Criteria:** Both algorithms correct; stability verified; merge-sort failure leaves input unchanged; tests pass.

**Documentation Deliverables:** API reference, stability guarantees, complexity (time and space), test coverage summary.

## 13. Milestone 09 — Binary Search Tree (Optional)

**Objective:** Implement a node-based BST with integer keys supporting insertion, lookup, and traversal.

**Entry Criteria:** Milestone 01 complete; BST extension API contract approved.

**Implementation Tasks:** Node representation; insertion; lookup; duplicate-key rejection (`DSA_STATUS_ALREADY_EXISTS`); in-order, pre-order, and post-order traversal; destruction and cleanup; height query.

**Verification Tasks:** Insertion and lookup; duplicate rejection; traversals; empty tree; single-node tree; degenerate and balanced shapes; destruction frees all nodes.

**Exit Criteria:** Operations match contracts; traversal order correct; no leaks; tests pass.

**Documentation Deliverables:** API reference, traversal semantics, complexity, ownership, test coverage summary.

## 14. Milestone 10 — Integration, Demonstration, and Benchmarking

**Objective:** Integrate all mandatory components into a demonstration application and reproducible benchmark suite.

**Entry Criteria:** All mandatory milestones (01–08) pass their acceptance criteria.

**Implementation Tasks:** Demonstration application consuming public interfaces; benchmark target with reproducible methodology; integration tests; final documentation.

**Verification Tasks:** Demonstration exercises each required data structure and algorithm through public APIs; benchmarks are reproducible; integration tests pass; full CTest suite passes; sanitizers pass; documentation complete.

**Exit Criteria:** Demonstration and
