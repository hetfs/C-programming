# Module 04 

*Data Structures and Algorithms*

Organize data. Analyze algorithms. Build efficient solutions.

## 1. Module Overview

A data structure defines how information is organized, stored, and accessed. An algorithm defines the operations performed on that information. Choosing appropriate ones affects correctness, performance, memory use, scalability, and maintainability.

This module introduces fundamental data structures and algorithms in C, progressing from abstract data types and complexity analysis to implementing reusable structures, developing searching and sorting algorithms, and evaluating their performance. It emphasizes practical implementation, explicit memory management, algorithm analysis, testing, and sound engineering decisions.

## 2. Module Goal

Develop the ability to independently design, implement, analyze, test, and maintain fundamental data structures and algorithms in C — selecting appropriate choices, explaining their costs, managing their memory safely, and integrating them into maintainable software.

## 3. Prerequisites

Learners should have completed Modules 00–03 or possess equivalent knowledge, including:

- C fundamentals: variables, operators, expressions, control flow
- Functions, arrays, strings, and structures
- Pointers, pointer arithmetic, and pointer-based operations
- Dynamic memory allocation and deallocation
- Header and source files, separate compilation
- Error handling and defensive programming
- Basic debugging and automated testing
- CMake-based project configuration

## 4. Starting Point

No previous experience with formal data structures or complexity analysis is required. The module introduces these concepts from first principles, beginning with data organization, abstract data types, and the relationship between algorithms and computational resources.

## 5. Learning Outcomes

Upon completion, learners should be able to:

1. Explain the relationship between data structures, abstract data types, and algorithms.
2. Analyze time and space complexity using Big O notation.
3. Design and implement dynamic arrays and singly linked lists.
4. Implement stacks and queues using appropriate storage strategies.
5. Design and implement a hash table with a collision-resolution strategy.
6. Implement linear search, binary search, insertion sort, and merge sort.
7. Apply recursion and iteration appropriately.
8. Define and preserve data structure invariants.
9. Manage dynamically allocated memory and handle allocation failures safely.
10. Design reusable interfaces separating public behavior from internal implementation.
11. Test normal, boundary, invalid, and failure scenarios.
12. Compare data structures and algorithms using complexity analysis and practical measurements.

## 6. Technical Standards

| Area | Standard |
|---|---|
| Programming language | ISO C17 |
| Build system | CMake |
| Testing framework | Unity |
| Test execution | CTest |
| Compiler diagnostics | GCC and Clang warning sets |
| Memory verification | AddressSanitizer where supported |
| Undefined behavior verification | UndefinedBehaviorSanitizer where supported |
| Code organization | Modular C project structure |
| Public API naming | `dsa_` prefix |
| Documentation | Markdown and documented API contracts |

C17 is the primary language baseline. Compiler extensions must not become requirements. Toolchain support must be documented accurately: a platform is not supported merely because its compiler parses the source.

## 7. Lesson Structure

### Lesson 01 — Introduction to Data Structures and Algorithms

Data structures, algorithms, Abstract Data Types (ADTs), data organization and representation, operations and interfaces, data structure invariants, and selecting structures for problems.

**Objective:** Understand how data structures and algorithms work together, and how an abstract interface separates behavior from implementation.

### Lesson 02 — Algorithm Analysis and Complexity

Time and space complexity, Big O notation, growth classes (constant through exponential), best/average/worst-case analysis, and theoretical versus practical performance.

**Objective:** Analyze computational costs and explain how input size affects execution time and memory requirements.

### Lesson 03 — Arrays and Dynamic Arrays

Contiguous memory, indexing and traversal, fixed-capacity arrays, dynamic allocation, dynamic array design, capacity management and resizing, insertion and removal, allocation failure and overflow handling.

**Objective:** Design and implement a reusable dynamic array while preserving invariants and managing memory safely.

### Lesson 04 — Linked Lists

Linked structures, nodes and pointer relationships, singly linked lists, allocation and deallocation, insertion and removal, traversal and lookup, head and tail management, ownership and memory safety.

**Objective:** Implement a singly linked list and understand how pointer-based organization differs from contiguous storage.

### Lesson 05 — Stacks and Queues

ADTs for stacks and queues, LIFO and FIFO behavior, operations, array-backed stack, circular-buffer queue, underflow, overflow, and capacity management.

**Objective:** Implement stacks and queues and select appropriate storage strategies.

### Lesson 06 — Hash Tables

Key-value storage, hash functions, table organization, collisions, separate chaining, insertion/lookup/removal, load factor and resizing, hash distribution.

**Objective:** Implement a hash table with separate chaining while understanding collision handling, memory ownership, and lookup performance.

### Lesson 07 — Trees and Binary Search Trees

Tree terminology and structure, binary trees, BST properties, recursive operations, insertion and lookup, traversal, height and performance implications.

**Objective:** Understand hierarchical data organization and how BSTs support ordered operations.

**Implementation scope:** BST implementation is an advanced extension, not a mandatory capstone component.

### Lesson 08 — Searching Algorithms

Searching and lookup, linear search, binary search, sorted-data requirements, iterative and recursive approaches, complexity, choosing a strategy.

**Objective:** Implement linear and binary search, understand their preconditions, and compare their costs.

### Lesson 09 — Sorting Algorithms

Sorting fundamentals, comparison functions, insertion sort, merge sort, stability, time and space complexity, trade-offs, generic interfaces.

**Objective:** Implement insertion sort and merge sort, analyze performance, and explain trade-offs.

### Lesson 10 — Algorithm Selection and Performance Evaluation

Selecting structures for requirements, comparing approaches, complexity-based decisions, memory layout and cache locality, allocation overhead, benchmarking methodology, interpreting measurements, avoiding premature optimization.

**Objective:** Evaluate choices using theoretical analysis and reproducible measurements, then justify decisions based on requirements.

## 8. Core Data Structures

| Data structure | Storage strategy | Primary operations |
|---|---|---|
| Dynamic array | Contiguous, dynamically allocated memory | Append, insert, remove, access |
| Singly linked list | Dynamically allocated nodes | Insert, remove, traverse, find |
| Stack | Dynamic-array-backed storage | Push, pop, peek |
| Queue | Circular-buffer-backed storage | Enqueue, dequeue, peek |
| Hash table | Array of buckets with separate chaining | Insert, lookup, remove |

Each implementation must provide a clear public interface, preserve its invariants, and document its memory ownership rules.

## 9. Core Algorithms

| Algorithm | Purpose | Important considerations |
|---|---|---|
| Linear search | Find an element by sequential inspection | Works with unsorted data |
| Binary search | Find an element by narrowing a sorted range | Requires sorted input |
| Insertion sort | Sort by incremental insertion | Stable; suitable for small or nearly sorted inputs |
| Merge sort | Sort using divide and conquer | Stable; requires additional workspace |

Learners must understand each algorithm's assumptions, correctness requirements, time complexity, and space complexity.

## 10. Advanced Extension: Binary Search Tree

After completing the core module, learners may implement a reusable Binary Search Tree. The extension may include node-based representation, insertion and lookup, duplicate-key handling, in-order/pre-order/post-order traversal, destruction and cleanup, and height analysis.

Balanced trees, advanced deletion strategies, and self-balancing algorithms are outside the initial module scope.

## 11. Engineering Principles

### Encapsulation
Separate public interfaces from internal representations. Use opaque handles so callers depend on documented operations, not implementation details.

### Explicit Memory Ownership
Every public API must document which functions allocate and release memory, whether returned pointers are owned or borrowed, how long borrowed pointers remain valid, whether operations invalidate references, and what happens when allocation fails.

### Memory Safety
Avoid memory leaks, double frees, use-after-free, dangling pointers, buffer overflows, invalid pointer arithmetic, uninitialized access, and integer overflow in allocation calculations. Check allocations before using memory.

### Error Handling
Communicate failure through documented status values or return conventions. Handle invalid arguments, allocation failures, empty structures, missing elements, and out-of-range access deliberately. Never silently continue after failure.

### Data Structure Invariants
Define the conditions that must remain true throughout an implementation's lifetime, and preserve them, including when operations fail.

### Complexity Analysis
Document time and space complexity for public operations, distinguishing worst-case, average-case, and amortized complexity. Do not present average-case performance as a guaranteed bound.

### Testability
Implementations must be testable independently of the demonstration application, covering normal, boundary, invalid, and failure scenarios.

### Portability
Use standard C17 for core functionality. Avoid unnecessary platform-specific dependencies and document any toolchain limitations.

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

### Project Goal
Design and implement a reusable C library providing fundamental data structures and algorithms, supported by automated tests and a practical demonstration application.

### Required Components
A dynamic array, singly linked list, array-backed stack, circular-buffer queue, hash table with separate chaining, linear search, binary search, insertion sort, and merge sort.

### Project Architecture
Separate public headers and API declarations, private implementation files, shared status and comparison utilities, automated test suites, a demonstration application, build configuration, and technical documentation.

### Practical Application
Develop a demonstration application that consumes the library — managing records, searching, sorting, processing tasks through a queue, performing stack operations, and looking up records through a hash table — using the public interfaces rather than duplicating internal implementations.

### Testing Requirements
Automated tests covering successful operations, empty and single-element structures, boundary conditions, invalid arguments, missing elements, duplicate keys, dynamic resizing, allocation failures, memory cleanup, algorithm correctness, sorting stability, and integration between components.

### Documentation Requirements
Document project purpose, build instructions, public API contracts, parameters and return values, memory ownership, pointer validity, data structure invariants, time and space complexity, algorithm assumptions, testing instructions, and design decisions.

### Advanced Extension
Implementing a Binary Search Tree is optional and does not replace any required core component.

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

### Assessment Bands

| Score | Performance level |
|---|---|
| 90–100 | Excellent |
| 80–89 | Very good |
| 70–79 | Competent |
| 60–69 | Developing |
| Below 60 | Not yet competent |

### Mandatory Completion Gates
Regardless of score, the following must be satisfied:

- All required core components compile successfully.
- Automated tests build and execute.
- No known critical memory-safety defects remain in tested execution paths.
- The demonstration application builds and consumes the library.
- Public API and memory ownership documentation are available.
- Build and test instructions are reproducible.

A project that does not satisfy these requirements is not complete.

## 15. Learning and Implementation Workflow

Each implementation exercise should follow a consistent workflow:

1. **Understand the problem:** identify required behavior and constraints.
2. **Study the concept:** understand the data structure or algorithm.
3. **Define the contract:** specify inputs, outputs, errors, ownership, and invariants.
4. **Analyze complexity:** estimate time and space requirements.
5. **Design the interface:** define public operations and internal responsibilities.
6. **Implement:** write the solution using C17.
7. **Test:** verify normal, boundary, invalid, and failure scenarios.
8. **Inspect:** review compiler diagnostics and use debugging and memory-verification tools.
9. **Refine:** correct defects and rerun the relevant tests.
10. **Document:** explain the implementation, complexity, ownership, and design decisions.
