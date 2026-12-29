# Module 04 — Public API Contract

## 1. Purpose

This document defines the public API contract for the Module 04 Data Structures and Algorithms Library. It establishes:

- Public headers and naming conventions
- Public types and opaque handles
- Function signatures
- Return-value conventions
- Memory ownership and pointer validity
- Error handling and failure guarantees
- Data structure invariants
- Complexity documentation requirements

The implementation must follow this contract unless a reviewed specification change is approved.

## 2. API Design Principles

1. Use ISO C17.
2. Prefix public symbols with `dsa_`.
3. Hide implementation details behind opaque handles.
4. Use `dsa_status` for operations that can fail.
5. Return output values through explicit output parameters.
6. Document ownership and pointer validity.
7. Validate arguments before accessing memory.
8. Preserve invariants when operations fail.
9. Avoid unnecessary global state.
10. Keep public interfaces independent of internal representations.

## 3. Public Header Organization

```text
include/
└── dsa/
    ├── status.h
    ├── compare.h
    ├── dynamic_array.h
    ├── linked_list.h
    ├── stack.h
    ├── queue.h
    ├── hash_table.h
    ├── search.h
    └── sort.h
```

The optional Binary Search Tree extension adds `include/dsa/binary_search_tree.h`.

Each public header must be independently includable and protected by an include guard. Public headers must not expose private node structures, bucket representations, allocation strategies, or other implementation details.

## 4. Shared Status Contract

### 4.1 Status Enumeration

`status.h` defines the shared result type:

```c
#ifndef DSA_STATUS_H
#define DSA_STATUS_H

typedef enum {
    DSA_STATUS_OK = 0,
    DSA_STATUS_INVALID_ARGUMENT,
    DSA_STATUS_OUT_OF_MEMORY,
    DSA_STATUS_OUT_OF_RANGE,
    DSA_STATUS_EMPTY,
    DSA_STATUS_NOT_FOUND,
    DSA_STATUS_OVERFLOW,
    DSA_STATUS_ALREADY_EXISTS
} dsa_status;

const char *dsa_status_string(dsa_status status);

#endif
```

### 4.2 Status Semantics

| Status | Meaning |
|---|---|
| `DSA_STATUS_OK` | Operation completed successfully |
| `DSA_STATUS_INVALID_ARGUMENT` | An argument violates the documented contract |
| `DSA_STATUS_OUT_OF_MEMORY` | Required allocation failed |
| `DSA_STATUS_OUT_OF_RANGE` | An index is outside the permitted range |
| `DSA_STATUS_EMPTY` | An operation requiring an element was performed on an empty structure |
| `DSA_STATUS_NOT_FOUND` | The requested element or key does not exist |
| `DSA_STATUS_OVERFLOW` | A size or capacity calculation cannot be represented safely |
| `DSA_STATUS_ALREADY_EXISTS` | A duplicate key was inserted where duplicates are prohibited |

Functions returning `dsa_status` must document which statuses they can produce.

## 5. Shared Comparison Contract

`compare.h` defines the comparator type used by generic searching and sorting algorithms:

```c
#ifndef DSA_COMPARE_H
#define DSA_COMPARE_H

typedef int (*dsa_compare_fn)(
    const void *left,
    const void *right
);

#endif
```

### Comparator Requirements

A comparator must:

- Return a negative value when `left` precedes `right`.
- Return zero when the elements are equivalent for the comparison.
- Return a positive value when `left` follows `right`.
- Be consistent throughout the operation.
- Avoid modifying the compared elements.

The comparator must not return a value whose sign is relied upon beyond its negative, zero, or positive meaning.

## 6. Dynamic Array API

### 6.1 Public Header

```c
#ifndef DSA_DYNAMIC_ARRAY_H
#define DSA_DYNAMIC_ARRAY_H

#include <stdbool.h>
#include <stddef.h>

#include "status.h"

typedef struct dsa_dynamic_array dsa_dynamic_array;

dsa_status dsa_dynamic_array_create(
    dsa_dynamic_array **out_array,
    size_t initial_capacity
);

void dsa_dynamic_array_destroy(dsa_dynamic_array **array);

dsa_status dsa_dynamic_array_append(dsa_dynamic_array *array, int value);

dsa_status dsa_dynamic_array_insert(
    dsa_dynamic_array *array,
    size_t index,
    int value
);

dsa_status dsa_dynamic_array_remove(
    dsa_dynamic_array *array,
    size_t index,
    int *out_value
);

dsa_status dsa_dynamic_array_get(
    const dsa_dynamic_array *array,
    size_t index,
    int *out_value
);

dsa_status dsa_dynamic_array_set(
    dsa_dynamic_array *array,
    size_t index,
    int value
);

dsa_status dsa_dynamic_array_reserve(
    dsa_dynamic_array *array,
    size_t minimum_capacity
);

void dsa_dynamic_array_clear(dsa_dynamic_array *array);

size_t dsa_dynamic_array_size(const dsa_dynamic_array *array);

size_t dsa_dynamic_array_capacity(const dsa_dynamic_array *array);

bool dsa_dynamic_array_is_empty(const dsa_dynamic_array *array);

#endif
```

### 6.2 Contract

- Stores integers in contiguous dynamically allocated storage.
- Maintains `size <= capacity`.
- Automatically grows when an operation requires additional capacity.
- `insert` accepts indices from zero through the current size.
- `remove`, `get`, and `set` require an existing element index.
- `remove` returns the removed value through `out_value`.
- `reserve` increases capacity when necessary and never reduces it.
- `clear` removes all elements while retaining capacity.
- Destruction releases internal storage.
- A zero initial capacity is valid.

### 6.3 Complexity

| Operation | Expected complexity |
|---|---|
| Access | O(1) |
| Update | O(1) |
| Append | Amortized O(1) |
| Insert | O(n) |
| Remove | O(n) |
| Reserve | O(n) when reallocation occurs |
| Clear | O(1) for integer elements |
| Destroy | O(1) |

## 7. Singly Linked List API

### 7.1 Public Header

```c
#ifndef DSA_LINKED_LIST_H
#define DSA_LINKED_LIST_H

#include <stdbool.h>
#include <stddef.h>

#include "status.h"

typedef struct dsa_linked_list dsa_linked_list;

dsa_status dsa_linked_list_create(dsa_linked_list **out_list);

void dsa_linked_list_destroy(dsa_linked_list **list);

dsa_status dsa_linked_list_push_front(dsa_linked_list *list, int value);

dsa_status dsa_linked_list_push_back(dsa_linked_list *list, int value);

dsa_status dsa_linked_list_insert(
    dsa_linked_list *list,
    size_t index,
    int value
);

dsa_status dsa_linked_list_remove(
    dsa_linked_list *list,
    size_t index,
    int *out_value
);

dsa_status dsa_linked_list_get(
    const dsa_linked_list *list,
    size_t index,
    int *out_value
);

dsa_status dsa_linked_list_find(
    const dsa_linked_list *list,
    int value,
    size_t *out_index
);

void dsa_linked_list_clear(dsa_linked_list *list);

size_t dsa_linked_list_size(const dsa_linked_list *list);

bool dsa_linked_list_is_empty(const dsa_linked_list *list);

#endif
```

### 7.2 Contract

- Stores integers in dynamically allocated nodes.
- Maintains the correct head, tail, and size.
- An empty list has both head and tail set to null.
- `push_front` and `push_back` insert at the corresponding ends.
- `insert` accepts indices from zero through the current size.
- `remove` and `get` require an existing index.
- `remove` returns the removed value through `out_value`.
- `find` returns the first matching element's index; a missing element produces `DSA_STATUS_NOT_FOUND`.
- `clear` releases every node.
- Destruction releases the list and its nodes.

### 7.3 Complexity

| Operation | Complexity |
|---|---|
| Push front | O(1) |
| Push back | O(1) with a tail pointer |
| Insert | O(n) |
| Remove | O(n) |
| Get | O(n) |
| Find | O(n) |
| Clear | O(n) |
| Destroy | O(n) |

## 8. Stack API

### 8.1 Public Header

```c
#ifndef DSA_STACK_H
#define DSA_STACK_H

#include <stdbool.h>
#include <stddef.h>

#include "status.h"

typedef struct dsa_stack dsa_stack;

dsa_status dsa_stack_create(dsa_stack **out_stack, size_t initial_capacity);

void dsa_stack_destroy(dsa_stack **stack);

dsa_status dsa_stack_push(dsa_stack *stack, int value);

dsa_status dsa_stack_pop(dsa_stack *stack, int *out_value);

dsa_status dsa_stack_peek(const dsa_stack *stack, int *out_value);

void dsa_stack_clear(dsa_stack *stack);

size_t dsa_stack_size(const dsa_stack *stack);

bool dsa_stack_is_empty(const dsa_stack *stack);

#endif
```

### 8.2 Contract

- Stores integers using dynamic-array-backed storage.
- Follows Last-In, First-Out (LIFO) behavior.
- `push` adds an element to the top; `pop` removes and returns it; `peek` returns it without removing.
- `pop` and `peek` return `DSA_STATUS_EMPTY` when no element exists.
- `clear` removes all elements while retaining capacity.

### 8.3 Complexity

| Operation | Complexity |
|---|---|
| Push | Amortized O(1) |
| Pop | O(1) |
| Peek | O(1) |
| Clear | O(1) for integer elements |
| Destroy | O(1) |

## 9. Queue API

### 9.1 Public Header

```c
#ifndef DSA_QUEUE_H
#define DSA_QUEUE_H

#include <stdbool.h>
#include <stddef.h>

#include "status.h"

typedef struct dsa_queue dsa_queue;

dsa_status dsa_queue_create(dsa_queue **out_queue, size_t initial_capacity);

void dsa_queue_destroy(dsa_queue **queue);

dsa_status dsa_queue_enqueue(dsa_queue *queue, int value);

dsa_status dsa_queue_dequeue(dsa_queue *queue, int *out_value);

dsa_status dsa_queue_peek(const dsa_queue *queue, int *out_value);

void dsa_queue_clear(dsa_queue *queue);

size_t dsa_queue_size(const dsa_queue *queue);

bool dsa_queue_is_empty(const dsa_queue *queue);

#endif
```

### 9.2 Contract

- Stores integers using circular-buffer-backed storage.
- Follows First-In, First-Out (FIFO) behavior.
- `enqueue` adds to the rear; `dequeue` removes and returns the front element; `peek` returns the front element without removing it.
- `dequeue` and `peek` return `DSA_STATUS_EMPTY` when no element exists.
- Capacity grows when required.
- `clear` resets the queue while retaining capacity.

### 9.3 Complexity

| Operation | Complexity |
|---|---|
| Enqueue | Amortized O(1) |
| Dequeue | O(1) |
| Peek | O(1) |
| Clear | O(1) for integer elements |
| Destroy | O(1) |

## 10. Hash Table API

### 10.1 Public Header

```c
#ifndef DSA_HASH_TABLE_H
#define DSA_HASH_TABLE_H

#include <stdbool.h>
#include <stddef.h>

#include "status.h"

typedef struct dsa_hash_table dsa_hash_table;

dsa_status dsa_hash_table_create(
    dsa_hash_table **out_table,
    size_t initial_bucket_count
);

void dsa_hash_table_destroy(dsa_hash_table **table);

dsa_status dsa_hash_table_insert(
    dsa_hash_table *table,
    const char *key,
    void *value
);

dsa_status dsa_hash_table_get(
    const dsa_hash_table *table,
    const char *key,
    void **out_value
);

dsa_status dsa_hash_table_remove(
    dsa_hash_table *table,
    const char *key,
    void **out_value
);

dsa_status dsa_hash_table_reserve(
    dsa_hash_table *table,
    size_t expected_elements
);

void dsa_hash_table_clear(dsa_hash_table *table);

size_t dsa_hash_table_size(const dsa_hash_table *table);

size_t dsa_hash_table_bucket_count(const dsa_hash_table *table);

double dsa_hash_table_load_factor(const dsa_hash_table *table);

bool dsa_hash_table_is_empty(const dsa_hash_table *table);

#endif
```

### 10.2 Contract

- Uses string keys; copies keys into table-owned memory.
- Stores borrowed `void *` values; does not allocate, modify, or release them.
- Does not accept null keys or null values.
- Uses separate chaining for collision resolution.
- Automatically resizes when its documented load-factor threshold is exceeded.
- `reserve` accepts an expected number of elements and ensures sufficient capacity.
- `insert` replaces the borrowed value associated with an existing key without releasing the previous value.
- `get` returns the borrowed value through `out_value`.
- `remove` removes the key and returns its borrowed value through `out_value`.
- `clear` releases internal nodes and copied keys, but not stored values.
- Destruction releases internal allocations, but not stored values.

### 10.3 Ownership Example

```c
int record_id = 42;

dsa_hash_table_insert(table, "record-42", &record_id);
```

The hash table owns its copied `"record-42"` key; the caller owns `record_id`. The caller must ensure the referenced value remains valid while stored and must release any dynamically allocated value independently.

### 10.4 Complexity

| Operation | Average expected | Worst case |
|---|---|---|
| Insert | O(1) amortized | O(n) |
| Lookup | O(1) | O(n) |
| Remove | O(1) | O(n) |
| Reserve | O(n) | O(n) |
| Clear | O(n) | O(n) |
| Destroy | O(n) | O(n) |

Average-case performance depends on hash distribution and the resizing policy.

## 11. Searching API

### 11.1 Public Header

```c
#ifndef DSA_SEARCH_H
#define DSA_SEARCH_H

#include <stddef.h>

#include "compare.h"
#include "status.h"

dsa_status dsa_linear_search(
    const void *base,
    size_t count,
    size_t element_size,
    const void *key,
    dsa_compare_fn compare,
    size_t *out_index
);

dsa_status dsa_binary_search(
    const void *base,
    size_t count,
    size_t element_size,
    const void *key,
    dsa_compare_fn compare,
    size_t *out_index
);

#endif
```

### 11.2 Contract

- Supports generic element types through a comparator.
- Does not modify the input array.
- Requires a valid comparator and positive element size.
- Binary search requires elements sorted according to the supplied comparator.
- A successful search returns the matching index; a missing element returns `DSA_STATUS_NOT_FOUND`.
- The output index is initialized to `SIZE_MAX` before searching.
- Empty input returns `DSA_STATUS_NOT_FOUND`.
- Pointer arithmetic and size calculations must be validated for overflow.

### 11.3 Complexity

| Algorithm | Best | Average | Worst | Auxiliary space |
|---|---|---|---|---|
| Linear search | O(1) | O(n) | O(n) | O(1) |
| Binary search | O(1) | O(log n) | O(log n) | O(1) iterative |

## 12. Sorting API

### 12.1 Public Header

```c
#ifndef DSA_SORT_H
#define DSA_SORT_H

#include <stddef.h>

#include "compare.h"
#include "status.h"

dsa_status dsa_insertion_sort(
    void *base,
    size_t count,
    size_t element_size,
    dsa_compare_fn compare
);

dsa_status dsa_merge_sort(
    void *base,
    size_t count,
    size_t element_size,
    dsa_compare_fn compare
);

#endif
```

### 12.2 Contract

- Supports generic element types through a comparator.
- Sorts elements in place and preserves the relative order of equivalent elements.
- Requires a valid comparator and positive element size.
- Does not take ownership of the input elements.
- Validates multiplication and allocation-size calculations.
- Merge sort allocates its required workspace before modifying the input; if allocation fails, the input remains unchanged.
- Sorting zero or one element succeeds without requiring element access.

### 12.3 Complexity

| Algorithm | Best | Average | Worst | Auxiliary space |
|---|---|---|---|---|
| Insertion sort | O(n) | O(n²) | O(n²) | O(1) |
| Merge sort | O(n log n) | O(n log n) | O(n log n) | O(n) |

Both algorithms must be stable.

## 13. Optional Binary Search Tree API

### 13.1 Public Header

```c
#ifndef DSA_BINARY_SEARCH_TREE_H
#define DSA_BINARY_SEARCH_TREE_H

#include <stdbool.h>
#include <stddef.h>

#include "status.h"

typedef struct dsa_binary_search_tree dsa_binary_search_tree;

typedef void (*dsa_bst_visit_fn)(int value, void *context);

dsa_status dsa_binary_search_tree_create(
    dsa_binary_search_tree **out_tree
);

void dsa_binary_search_tree_destroy(dsa_binary_search_tree **tree);

dsa_status dsa_binary_search_tree_insert(
    dsa_binary_search_tree *tree,
    int value
);

dsa_status dsa_binary_search_tree_contains(
    const dsa_binary_search_tree *tree,
    int value,
    bool *out_contains
);

dsa_status dsa_binary_search_tree_in_order(
    const dsa_binary_search_tree *tree,
    dsa_bst_visit_fn visitor,
    void *context
);

dsa_status dsa_binary_search_tree_pre_order(
    const dsa_binary_search_tree *tree,
    dsa_bst_visit_fn visitor,
    void *context
);

dsa_status dsa_binary_search_tree_post_order(
    const dsa_binary_search_tree *tree,
    dsa_bst_visit_fn visitor,
    void *context
);

size_t dsa_binary_search_tree_size(const dsa_binary_search_tree *tree);

bool dsa_binary_search_tree_is_empty(const dsa_binary_search_tree *tree);

#endif
```

### 13.2 Contract

- Stores integer keys and maintains the Binary Search Tree ordering invariant.
- Rejects duplicate keys with `DSA_STATUS_ALREADY_EXISTS`.
- Traversal functions invoke the visitor for each stored value.
- The visitor does not take ownership of tree nodes and must not modify or destroy the tree during traversal.
- Destruction releases all nodes.
- Deletion is outside the initial extension scope.

### 13.3 Complexity

| Operation | Average | Worst |
|---|---|---|
| Insert | O(log n) | O(n) |
| Contains | O(log n) | O(n) |
| Traversal | O(n) | O(n) |
| Destroy | O(n) | O(n) |

The tree is not self-balancing; performance depends on tree shape and insertion order.

## 14. Lifecycle and Null-Handle Rules

Creation functions follow this pattern:

```c
dsa_status dsa_dynamic_array_create(
    dsa_dynamic_array **out_array,
    size_t initial_capacity
);
```

Lifecycle requirements:

1. A null output-handle pointer returns `DSA_STATUS_INVALID_ARGUMENT`.
2. A valid output-handle pointer is initialized to `NULL` before allocation.
3. A successful creation stores the new handle in the output parameter.
4. A failed creation leaves the output handle as `NULL`.
5. Destroy functions accept a pointer to the handle.
6. Destroy functions safely accept a null handle pointer.
7. Successful destruction sets the caller's handle to `NULL`.

A copied handle does not become null when another copy is destroyed. Using such a stale handle is a caller error.

## 15. Output Parameter Rules

Output parameters must be validated before use:

- A null output pointer returns `DSA_STATUS_INVALID_ARGUMENT`.
- Initialize outputs to a documented safe value before performing the operation.
- Do not expose partially written results after failure.

Recommended initialization:

| Output type | Initial value |
|---|---|
| Integer | `0` |
| Pointer | `NULL` |
| Boolean | `false` |
| Index | `SIZE_MAX` |

## 16. Null-Handle Query Behavior

Non-status query functions use consistent behavior for null handles:

| Function category | Null-handle result |
|---|---|
| Size | `0` |
| Capacity | `0` |
| Bucket count | `0` |
| Load factor | `0.0` |
| Is empty | `true` |

This convention applies only to documented query functions. Operations that modify or access an object return `DSA_STATUS_INVALID_ARGUMENT` when passed an invalid handle.

## 17. Failure Guarantees

Implementations must preserve data structure invariants when an operation fails. Where practical, operations should provide a strong failure guarantee: the original structure remains unchanged.

Examples:

- Failed node allocation must not modify list links or size.
- Failed array growth must not lose existing elements.
- Failed queue growth must preserve the existing queue order.
- Failed hash-table reallocation must preserve existing entries.
- Failed merge-sort workspace allocation must not modify the input.

Every operation must document its failure behavior.

## 18. Memory Ownership Summary

| Component | Library-owned memory | Caller-owned memory |
|---|---|---|
| Dynamic array | Internal storage | Integer input/output values |
| Linked list | Internal nodes | Integer input/output values |
| Stack | Internal storage | Integer input/output values |
| Queue | Internal storage | Integer input/output values |
| Hash table | Buckets, nodes, copied keys | Stored values |
| Searching | None | Input elements and search key |
| Sorting | Temporary merge workspace | Input elements |
| BST | Internal nodes | Integer input/output values |

The library must never release memory it does not own.

## 19. Complexity Documentation Requirements

Every public operation must have documented complexity, distinguishing:

- Worst-case complexity
- Average-case complexity
- Amortized complexity where applicable
- Auxiliary space requirements

Average-case claims must state their assumptions (for example, uniform hash distribution). Amortized complexity must be clearly separated from the cost of an individual operation. Complexity documentation must match the actual implementation and be updated when the implementation changes.

## 20. Testing Requirements

The contract must be verified by automated tests covering:

- Successful operations for every public function.
- Empty and single-element structures.
- Boundary indices and capacity limits.
- Invalid arguments, including null handles and null output parameters.
- Missing elements and duplicate keys.
- Allocation failures through test-only allocation controls.
- Preservation of invariants after failed operations.
- Lifecycle rules, including null-handle destruction and handle reset.
- Algorithm correctness, stability, and comparator behavior.
- Memory cleanup verified by sanitizers where supported.

Tests must exercise the public API only. Tests that reach into private representations do not verify the contract.

## 21. Contract Change Control

A change to this contract requires:

1. A documented rationale identifying the affected functions, types, or invariants.
2. An updated specification in this document.
3. Updated tests reflecting the new behavior.
4. A review confirming that dependent components remain consistent.
5. Verification that no mandatory core milestone is weakened.

Implementations must not silently deviate from this contract. Where the implementation and the contract disagree, the discrepancy must be resolved before the affected milestone is considered complete.

## 22. Compliance

A component is contract-compliant when:

- Its public header matches this specification.
- Every documented status, ownership rule, and invariant is implemented and tested.
- Complexity documentation matches the implementation.
- Failure guarantees are verified.
- The public API exposes no private implementation details.

Contract compliance is a prerequisite for milestone acceptance and for the mandatory completion gates in the Module 04 assessment framework.
