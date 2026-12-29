# Memory debugging and sanitizers

Read sanitizer reports and trace them to the underlying defect.

**Status:** Commands not yet verified with Clang or on Windows.

## Learning objectives

By the end of this lesson, you should be able to:

- Choose a sanitizer for a particular defect.
- Read a sanitizer report and identify the relevant source code.
- Correct the cause of a memory error and confirm the fix.
- Explain what sanitizers can and cannot detect.

## Prerequisites

- [Dynamic memory](06-dynamic-memory.md)
- [Memory management and ownership](07-memory-management.md)
- [Debugging with LLDB](08-debugging.md)

## Choose a sanitizer

Different sanitizers detect different classes of errors.

| Tool | Detects, for example |
| --- | --- |
| AddressSanitizer (ASan) | Out-of-bounds memory access, use-after-free, double free, and invalid free |
| UndefinedBehaviorSanitizer (UBSan) | Signed integer overflow, invalid shifts, and selected null or misaligned pointer operations |
| LeakSanitizer (LSan) | Memory that remains allocated and unreachable when the program exits |
| Tests and LLDB | Incorrect results and defects that require investigation of program behavior |

ASan and UBSan can be enabled together. With both sanitizers enabled, either may report a defect first.

For platform support, compiler requirements, and the course's CMake configuration, see the [Sanitizer Support and Usage guide](../best-practices/sanitizers.md).

## Find a heap-buffer overflow

A heap-buffer overflow occurs when a program accesses memory outside the bounds of a dynamically allocated object.

The following program allocates space for three integers but writes to a fourth element.

Save it as `main.c`:

```c
#include <stdio.h>
#include <stdlib.h>

int main(void)
{
    int *values = malloc(3 * sizeof *values);

    if (values == NULL) {
        return EXIT_FAILURE;
    }

    values[0] = 10;
    values[1] = 20;
    values[2] = 30;
    values[3] = 40;

    printf("%d\n", values[3]);

    free(values);
    return EXIT_SUCCESS;
}
```

The valid indexes are `0`, `1`, and `2`. Accessing `values[3]` is outside the allocated object and causes undefined behavior.

### Build and run with AddressSanitizer

Build it with ASan only and no optimization to keep this example straightforward:

```bash
clang -std=c17 -Wall -Wextra -Wpedantic -g -O0 \
  -fsanitize=address -fno-omit-frame-pointer main.c -o program

./program
```

Windows sanitizer support is unverified. See [platform support](../best-practices/sanitizers.md#platform-support).

Run these commands in PowerShell 7:

```powershell
clang -std=c17 -Wall -Wextra -Wpedantic -g -O0 `
  -fsanitize=address -fno-omit-frame-pointer main.c -o program.exe

.\program.exe
```

These Clang commands are course examples and have not yet been verified. The heap-buffer-overflow report below illustrates the kind of diagnostic ASan can produce.

### Read the report

An ASan report for this program includes details similar to these:

```text
ERROR: AddressSanitizer: heap-buffer-overflow
WRITE of size 4
...
SUMMARY: AddressSanitizer: heap-buffer-overflow
```

The report may contain more information than this shortened example. Focus on these parts:

| Report detail | What it tells you |
| --- | --- |
| Error type | The class of memory error detected |
| `READ` or `WRITE` | Whether the invalid access attempted to read or write memory |
| First stack trace | Where the invalid access occurred |
| Allocation trace | Where the affected memory was allocated |

Use the source location and stack trace to find the invalid operation. Then check the allocation size and the valid range of indexes.

### Correct the program

The program needs space for four integers if it is intended to store all four values:

```c
int *values = malloc(4 * sizeof *values);
```

Alternatively, remove the access to `values[3]` if the program should store only three values.

Rebuild and run the corrected program with ASan. Then run the relevant tests to confirm that the defect is fixed.

## Investigate other memory errors

ASan can also detect use-after-free errors. A use-after-free occurs when a program accesses an object after its allocated storage has been released.

Review the [use-after-free program](07-memory-management.md) from the memory ownership lesson. Build and run it with AddressSanitizer, then identify the invalid access in the report.

UBSan detects selected forms of undefined behavior, including signed integer overflow. Use the [sanitizer setup example](../best-practices/sanitizers.md#check-your-setup) to see how UBSan reports this defect.

## Run the course tests

Sanitizers are most useful when they run against tests that exercise the relevant code paths.

The [sanitizer guide](../best-practices/sanitizers.md#cmake) explains how to enable the existing CMake sanitizer configuration. Build the project with sanitizers enabled, then run its tests with CTest:

```bash
ctest --test-dir build-sanitize --output-on-failure
```

For test design, boundary cases, and failure cases, see the [testing guide](../best-practices/testing.md).

## Limitations

- Sanitizers detect only supported classes of errors.
- A sanitizer can report an error only when the affected code path executes.
- Uninstrumented libraries can limit detection.
- Sanitizer builds use additional time and memory.
- Leak detection depends on platform and runtime support.
- A clean sanitizer run does not prove that a program is correct.

Use sanitizers alongside code review, well-designed tests, and debugging tools. They are evidence that can help locate defects, not a substitute for understanding the program.

## Exercises

1. Correct the heap-buffer-overflow program. Rebuild it with ASan and confirm that the report no longer appears.
2. Change the invalid write to an invalid read. Build and run the program again, then compare the report.
3. Run the [use-after-free program](07-memory-management.md) with ASan. Identify the invalid access and explain why the pointer is no longer valid.
4. Run the UBSan setup example from the sanitizer guide. Explain the report and why signed integer overflow is undefined behavior.
5. Add a test that exercises a boundary condition in one of your earlier programs. Run the test with the appropriate sanitizer enabled.

## Knowledge check

1. What kinds of errors can AddressSanitizer detect?
2. How does UndefinedBehaviorSanitizer differ from AddressSanitizer?
3. Which parts of an ASan report help you locate the invalid access?
4. Why should you run tests with sanitizer instrumentation?
5. Why does a clean sanitizer run not prove that a program is correct?
6. Why must a heap access remain within the bounds of its allocated object?

## Further reading

- [Sanitizer Support and Usage](../best-practices/sanitizers.md)
- [AddressSanitizer documentation](https://clang.llvm.org/docs/AddressSanitizer.html)
- [UndefinedBehaviorSanitizer documentation](https://clang.llvm.org/docs/UndefinedBehaviorSanitizer.html)
- [Testing guide](../best-practices/testing.md)

## Next lesson

In the next lesson, you will explore **[File handling](10-file-handling.md)**. You will learn how to open and close files, read and write data, and handle errors with the C standard library.
