# Advanced C reference for systems engineers

Deeper treatment of C for systems, embedded, runtime and performance-critical work. It complements the [course](../README.md) and does not replace it.

**Status:** Outline only. No chapters are written yet.

## Audience

Experienced C developers who can write and debug multi-file programs, manage dynamic memory and use a command line. Knowledge of computer architecture and operating systems helps.

## Chapters

Chapters can be read in any order.

| #  | Chapter | Covers | Status |
| -- | ------- | ------ | ------ |
| 01 | Language semantics | Translation phases, linkage, conversions, sequencing, constraints | Planned |
| 02 | Object and memory model | Representation, alignment, effective types, aliasing, pointer provenance | Planned |
| 03 | Kinds of behavior | Undefined, unspecified and implementation-defined behavior | Planned |
| 04 | Advanced types and pointers | Function pointers, flexible arrays, compound literals, `_Generic`, `restrict` | Planned |
| 05 | Numeric engineering | Integer conversions, overflow, floating point, serialization | Planned |
| 06 | Memory management | Ownership, arenas, pools, fragmentation, allocation failure | Planned |
| 07 | Concurrency | Threads, atomics, memory orders, data races, lock-free code | Planned |
| 08 | Compilers and optimization | Alias analysis, inlining, LTO, intrinsics, code generation | Planned |
| 09 | ABI and binary compatibility | Calling conventions, layout, symbol visibility, shared libraries, FFI | Planned |
| 10 | Preprocessor | Macro expansion, variadic macros, X-macros, macro hygiene | Planned |
| 11 | Operating-system interfaces | POSIX, Windows APIs, processes, files, memory mapping, sockets | Planned |
| 12 | Performance | Data layout, caches, profiling, benchmarking | Planned |
| 13 | Embedded and freestanding C | Startup, linker scripts, `volatile`, memory-mapped I/O, interrupts | Planned |
| 14 | Security | Memory and integer vulnerabilities, hardening, threat modeling | Planned |
| 15 | Verification | Static analysis, sanitizers, fuzzing, formal methods | Planned |
| 16 | Standards and implementations | C89 to C23, limits, extensions, conformance | Planned |

Pointer provenance is described in a separate technical specification, not in the C23 standard.

## Chapter requirements

Each chapter must:

- State the C standard, compiler and platform it applies to.
- Separate guaranteed behavior from implementation behavior.
- Label ISO C, POSIX, Windows, compiler-specific and third-party features.
- Explain constraints, undefined behavior and portability effects.
- Cite the standard or implementation documentation.
- Compile and test examples before calling them verified.

## Language standards

C17 is the baseline, with C23 where relevant. Examples state which they need.

```bash
clang -std=c17 -Wall -Wextra -Wpedantic example.c -o example
clang -std=c23 -Wall -Wextra -Wpedantic example.c -o example
```

`-std=c23` needs a recent compiler; older Clang releases use `-std=c2x`. Accepting the option does not mean every C23 feature is implemented.

Sanitizer availability varies by platform. See the [sanitizer guide](../best-practices/sanitizers.md).

## Further reading

- [ISO/IEC 9899:2024 (C23)](https://www.iso.org/standard/82075.html)
- [WG14 C committee](https://www.open-std.org/jtc1/sc22/wg14/)
- [Clang documentation](https://clang.llvm.org/docs/)
- [GCC documentation](https://gcc.gnu.org/onlinedocs/)
- [POSIX specification](https://pubs.opengroup.org/onlinepubs/9799919799/)
- [Windows API](https://learn.microsoft.com/en-us/windows/win32/api/)
- [cppreference: C](https://en.cppreference.com/w/c)
