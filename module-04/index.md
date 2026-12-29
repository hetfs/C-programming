# Data Structures and Algorithms

Organize data. Analyze algorithms. Build efficient solutions.

## 1. Module Overview

A data structure defines how information is organized, stored, and accessed. An algorithm defines the operations performed on that information. Choosing appropriate ones affects correctness, performance, memory consumption, scalability, and maintainability.

This module introduces fundamental data structures and algorithms in C. Learners progress from abstract data types and complexity analysis to implementing reusable structures, developing searching and sorting algorithms, and evaluating their performance.

The module emphasizes practical implementation, explicit memory management, algorithm analysis, systematic testing, and sound engineering decisions.

## 2. Module Goal

Develop the ability to independently design, implement, analyze, test, and maintain fundamental data structures and algorithms in C. Learners should be able to select appropriate approaches, explain their computational costs, manage memory safely, and integrate their implementations into maintainable software.

## 3. Prerequisites

Learners should have completed Modules 00–03 or possess equivalent knowledge, including:

- C fundamentals: variables, operators, expressions, and control flow.
- Functions, arrays, strings, and structures.
- Pointers, pointer arithmetic, and pointer-based operations.
- Dynamic memory allocation and deallocation.
- Header and source files and separate compilation.
- Error handling and defensive programming.
- Basic debugging and automated testing.
- CMake-based project configuration.

## 4. Starting Point

No previous experience with formal data structures or complexity analysis is required. The module introduces these concepts from first principles, beginning with data organization, abstract data types, and the relationship between algorithms and computational resources.

Learners build on their existing C knowledge to understand how data representation, memory organization, and algorithm selection influence software behavior.

## 5. Learning Outcomes

Upon completion, learners should be able to:

1. Explain the relationship between data structures, abstract data types, and algorithms.
2. Analyze time and space complexity using Big O notation.
3. Design and implement dynamic arrays and singly linked lists.
4. Implement stacks and queues using appropriate storage strategies.
5. Design and implement a hash table with a documented collision-resolution strategy.
6. Implement linear search, binary search, insertion sort, and merge sort.
7. Apply recursion and iteration appropriately.
8. Define, preserve, and validate data structure invariants.
9. Manage dynamically allocated memory and handle allocation failures safely.
10. Design reusable interfaces separating public behavior from internal implementation.
11. Test normal, boundary, invalid, and failure scenarios.
12. Compare data structures and algorithms using complexity analysis and practical measurements.

## 6. Technical Standards

| Area | Standard |
|---|---|
| Programming language | ISO C17 |
| Build system | CMake |
| Testing framework | Unity, pinned version |
| Test execution | CTest |
| Compiler diagnostics | GCC and Clang warning sets |
| Memory verification | AddressSanitizer where supported |
| UB verification | UndefinedBehaviorSanitizer where supported |
| Code organization | Modular C project structure |
| Public API naming | `dsa_` prefix |
| Documentation | Markdown and documented API contracts |

C17 is the primary language baseline. Compiler extensions must not become requirements for the core implementation.

The Unity version must be selected and pinned before implementation begins. Compiler, sanitizer, and platform support must be documented according to actual verification results. A platform is not supported merely because its compiler parses the source code.

## 7. Lesson Structure

### Lesson 01 — Introduction to Data Structures and Algorithms

Data structures and algorithms; Abstract Data Types; data organization and representation; operations and public interfaces; invariants; selecting structures for problems; separating abstract behavior from implementation.

**Objective:** Understand how data structures and algorithms work together, and how an abstract interface separates behavior from implementation.

### Lesson 02 — Algorithm Analysis and Complexity

Time and space complexity; Big O notation; common growth classes (constant through exponential); best, average, and worst-case analysis; input size and computational cost; theoretical versus practical performance.

**Objective:** Analyze computational costs and explain how input size affects execution time and memory.

### Lesson 03 — Arrays and Dynamic Arrays

Contiguous memory; indexing and traversal; fixed-capacity arrays; dynamic allocation; dynamic array design; capacity management and resizing; insertion, removal, and access; allocation failure and integer overflow handling; invariants.

**Objective:** Design and implement a reusable dynamic array of integers while preserving its invariants and managing memory safely.

### Lesson 04 — Linked Lists

Linked structures and nodes; pointer relationships; singly linked lists; dynamic node allocation and deallocation; insertion and removal; traversal and lookup; head and tail management; ownership and memory safety; invariants.

**Objective:** Implement a singly linked list of integers and understand how pointer-based organization differs from contiguous storage.

### Lesson 05 — Stacks and Queues

Stack and queue ADTs; LIFO and FIFO behavior; operations and contracts; dynamic-array-backed stack; circular-buffer-backed queue; underflow and capacity management; resizing and allocation failures.

**Objective:** Implement stacks and queues using appropriate storage strategies and understand their operational trade-offs.

### Lesson 06 — Hash Tables

Key-value storage; hash functions; table organization; collision resolution; separate chaining; insertion, lookup, and removal; load factor and resizing; hash distribution and performance; key and value ownership.

**Objective:** Implement a hash table with separate chaining while understanding collision handling, ownership, and lookup performance.

### Lesson 07 — Trees and Binary Search Trees

Tree terminology and hierarchy; binary trees; BST properties; recursive operations; insertion and lookup; in-order, pre-order, and post-order traversal; tree height and performance; duplicate-key handling.

**Objective:** Understand hierarchical data organization and how BSTs support ordered operations.

**Implementation scope:** BST implementation is an advanced extension, not a mandatory capstone component. It uses integer keys and rejects duplicates.

### Lesson 08 — Searching Algorithms

Searching and lookup; linear search; binary search; sorted-data requirements; iterative and recursive approaches; time and space complexity; selecting a strategy.

**Objective:** Implement linear and binary search, understand their preconditions, and compare their costs.

### Lesson 09 — Sorting Algorithms

Sorting fundamentals; comparator functions; insertion sort; merge sort; stability; time and space complexity; generic interfaces; trade-offs.

**Objective:** Implement insertion sort and merge sort, analyze their performance, and explain their trade-offs.

### Lesson 10 — Algorithm Selection and Performance Evaluation

Selecting structures for requirements; comparing approaches; complexity-based decisions; memory layout and cache locality; allocation overhead; benchmarking methodology; interpreting measurements; avoiding premature optimization.

**Objective:** Evaluate choices using theoretical analysis and reproducible measurements, then justify decisions based on requirements.

## 8. Core Data Structures

| Data structure | Storage strategy | Primary operations |
|---|---|---|
| Dynamic array | Contiguous, dynamically allocated memory | Append, insert, remove, access |
| Singly linked list | Dynamically allocated nodes | Insert, remove, traverse, find |
| Stack | Dynamic-array-backed storage | Push, pop, peek |
| Queue | Circular-buffer-backed storage | Enqueue, dequeue, peek |
| Hash table | Array of buckets with separate chaining | Insert, lookup, remove |

The dynamic array, linked list, stack, and queue initially store integers; their public interfaces and contracts must remain consistent with this scope.

The hash table uses string keys and `void *` values. Keys are copied into table-owned storage. Values are borrowed: the table does not allocate or release them, and callers must keep them valid while stored.

Each implementation must provide a clear public interface, preserve invariants, document memory ownership, and handle failures deliberately.

## 9. Core Algorithms

| Algorithm | Purpose | Important considerations |
|---|---|---|
| Linear search | Find an element by sequential inspection | Works with unsorted data |
| Binary search | Find an element by narrowing a sorted range | Requires sorted input |
| Insertion sort | Sort by incremental insertion | Stable; suitable for small or nearly sorted inputs |
| Merge sort | Sort by divide and conquer | Stable; requires additional workspace |

Searching and sorting use comparator-based interfaces so they can operate on different element types.

Learners must understand each algorithm's assumptions, correctness requirements, time complexity, and auxiliary space requirements. Binary search must only be applied when its input satisfies the documented ordering requirement. Sorting implementations must preserve their documented stability guarantees.

## 10. Advanced Extension: Binary Search Tree

After completing the core module, learners may implement a reusable BST covering:

- Node-based representation.
- Integer-key insertion and lookup.
- Duplicate-key rejection (`DSA_STATUS_ALREADY_EXISTS`).
- In-order, pre-order, and post-order traversal.
- Tree destruction and cleanup.
- Recursive implementation.
- Tree height analysis and performance implications of tree shape.

Balanced trees, advanced deletion strategies, and self-balancing algorithms are outside the initial extension scope.

## 11. Engineering Principles

### 11.1 Encapsulation
Separate public interfaces from internal representations. Use opaque handles so callers depend on documented operations rather than implementation details. Internal changes should not require callers to know private data structures.

### 11.2 Explicit Memory Ownership
Every public API must document which functions allocate and release memory, whether returned pointers are owned or borrowed, how long borrowed pointers remain valid, whether operations invalidate previous references, who releases associated resources, and what happens when allocation fails. Ownership rules must be consistent across related operations.

### 11.3 Memory Safety
Avoid memory leaks, double frees, use-after-free, dangling pointers, buffer overflows, invalid pointer arithmetic, uninitialized access, and integer overflow in allocation and capacity calculations. Validate allocation results before use, and ensure failed operations do not leave structures invalid or partially updated.

### 11.4 Error Handling
Communicate failures through documented status values or return conventions. Handle invalid arguments, allocation failures, empty structures, missing elements, duplicate keys, and out-of-range access deliberately. Never silently continue after failure. Document whether a failed operation leaves the structure unchanged.

### 11.5 Data Structure Invariants
Define the conditions that must remain true throughout an implementation's lifetime — for example, array size ≤ capacity, valid linked-list links, consistent queue indices, entries in their correct hash bucket, and BST ordering. Operations must preserve invariants even when allocation or another operation fails.

### 11.6 Complexity Analysis
Document time and space complexity for public operations. Distinguish worst-case, average-case, and amortized complexity where applicable. State the assumptions behind average-case analysis and do not present it as a guaranteed bound. For dynamic structures, distinguish individual operation cost from amortized cost.

### 11.7 Testability
Implementations must be testable independently of the demonstration application. Tests must cover normal, boundary, invalid, and failure scenarios. Allocation failures should be tested through controlled test-only allocation support; production builds must not depend on test-only controls.

### 11.8 Portability
Use standard C17 for core functionality. Avoid unnecessary platform-specific dependencies. Document compiler, operating system, sanitizer, and tooling limitations according to actual verification results.

## 12. Practical Exercises

| Lesson | Practical exercise |
|---|---|
| Introduction | Identify suitable data structures for common scenarios |
| Complexity | Analyze the time and space complexity of small C functions |
| Dynamic arrays | Implement a resizable collection of integers |
| Linked lists | Build a collection supporting insertion and removal |
| Stacks and queues | Implement delimiter validation and task processing |
| Hash tables | Build a record lookup system using string keys |
| Trees | Implement basic BST insertion, lookup, and traversal |
| Searching | Compare linear and binary search on suitable datasets |
| Sorting | Implement and compare insertion sort and merge sort |
| Performance evaluation | Benchmark alternative implementations and explain the results |

## 13. Capstone Project — Data Structures and Algorithms Library

### 13.1 Project Goal
Design and implement a reusable C library providing fundamental data structures and algorithms, supported by automated tests and a practical demonstration application. The project should demonstrate that learners can translate theoretical concepts into maintainable software with explicit contracts, reliable memory management, and measurable behavior.

### 13.2 Required Components
A dynamic array of integers, singly linked list of integers, dynamic-array-backed stack, circular-buffer-backed queue, hash table with string keys (copied keys, borrowed values, separate chaining), linear search, binary search, insertion sort, and merge sort. The Binary Search Tree remains optional.

### 13.3 Project Architecture
Organize the project into clearly separated responsibilities:

- Public headers and API declarations
- Private implementation files
- Shared status and comparison utilities
- Automated test suites
- Test-only allocation support
- Demonstration application
- Build configuration
- Technical documentation

The demonstration application must consume the library through its public interfaces and must not duplicate internal implementations or depend on private data structures.

### 13.4 Practical Application
Develop a demonstration application that exercises the library through realistic operations: managing records, searching and sorting data, processing tasks through a queue, performing stack operations, looking up records through the hash table, and handling invalid input and operation failures. The application should demonstrate appropriate data structure selection rather than using every structure without clear purpose.

### 13.5 Testing Requirements
Automated tests must cover successful operations, empty and single-element structures, boundary conditions, invalid arguments, missing elements, duplicate keys, dynamic resizing, allocation failures, memory cleanup, algorithm correctness, sorting stability, and integration between components. Tests must verify not only successful results but also the preservation of invariants after failed operations.

### 13.6 Documentation Requirements
Document project purpose and architecture, build and test instructions, public API contracts, parameters and return values, memory ownership and pointer validity, invariants, time and space complexity, algorithm assumptions and limitations, testing and verification instructions, and important design decisions.

Documentation must describe the actual implementation and verified behavior. Intended features and unverified platform support must not be presented as completed capabilities.

### 13.7 Advanced Extension
Implementing a BST is optional and does not replace any required core component. The extension should follow the same interface, ownership, testing, and documentation standards as the core library.

## 14. Assessment Framework

| Assessment area | Weight |
|---|---:|
| Data structure correctness | 20 |
| Algorithm correctness and analysis | 15 |
| Memory management and safety | 20 |
| Automated testing | 15 |
| Architecture and modularity | 10 |
| Practical application | 10 |
| Documentation and engineering justification | 10 |
| **Total** | **100** |

### 14.1 Assessment Bands

| Score | Performance level |
|---|---|
| 90–100 | Excellent |
| 80–89 | Very good |
| 70–79 | Competent |
| 60–69 | Developing |
| Below 60 | Not yet competent |

### 14.2 Mandatory Completion Gates
Regardless of score, the following must be satisfied:

- All required core components compile successfully.
- Automated tests build and execute.
- No known critical memory-safety defects remain in tested execution paths.
- The demonstration application builds and consumes the library.
- Public API and memory ownership documentation are available.
- Build and test instructions are reproducible.

A project that does not satisfy these requirements is not complete, regardless of its score.

## 15. Learning and Implementation Workflow

Each implementation exercise should follow a consistent engineering workflow:

1. **Understand the problem:** identify required behavior, constraints, and expected results.
2. **Study the concept:** understand the data structure or algorithm and its underlying principles.
3. **Define the contract:** specify inputs, outputs, errors, ownership, and invariants.
4. **Analyze complexity:** estimate time and space requirements.
5. **Design the interface:** define public operations and internal responsibilities.
6. **Implement:** develop the solution using the C17 baseline.
7. **Test:** verify normal, boundary, invalid, and failure scenarios.
8. **Inspect:** review compiler diagnostics and use debugging and memory-verification tools.
9. **Refine:** correct defects, preserve existing verified behavior, and rerun the relevant tests.
10. **Document:** record the implementation, complexity, ownership rules, and design decisions.

The workflow is iterative. When a later step reveals a contract or design issue, return to the relevant earlier step, update the specification and tests, and verify the change before continuing.

## 16. Module Completion

A learner completes the module by:

- Completing all ten lessons or their equivalent study.
- Implementing every required core component.
- Passing the associated automated tests and available sanitizer checks.
- Building a demonstration application that consumes the library.
- Documenting public contracts, ownership rules, and complexity.
- Satisfying the mandatory completion gates in section 14.2.
- Demonstrating the ability to explain and justify engineering decisions.

Completing the lessons alone does not establish competence. The capstone project and its assessment provide the evidence of practical ability.
