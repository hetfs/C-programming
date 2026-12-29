# Advanced C

*systems programming and engineering reference*

Deeper material on language semantics, memory, concurrency, compilers, binary interfaces, systems programming, security and performance. It supplements the [course](../README.md) without changing its sequence or prerequisites.

**Status:** Outline only. No chapters are written yet.

## Audience and prerequisites

For experienced developers and advanced students in systems, embedded, operating-system, compiler, runtime, performance or security work.

The course welcomes beginners, and they may consult this reference as they progress. Chapters assume the related foundations: pointers, structures, dynamic memory, multi-file programs, debugging and basic computer architecture. Some also benefit from knowledge of assembly, concurrency or binary formats.

## Chapters

Read in any order.

| #  | Chapter | Covers | Status |
| -- | ------- | ------ | ------ |
| 01 | Language semantics | Translation phases, linkage, conversions, sequencing, conformance | Planned |
| 02 | Object and memory model | Representation, alignment, effective types, aliasing, pointer provenance | Planned |
| 03 | Kinds of behavior | Undefined, unspecified and implementation-defined behavior | Planned |
| 04 | Advanced types and pointers | Function pointers, flexible arrays, compound literals, `_Generic`, `restrict` | Planned |
| 05 | Numeric engineering | Conversions, overflow, floating point, serialization | Planned |
| 06 | Memory management | Ownership, arenas, pools, fragmentation, allocation failure | Planned |
| 07 | Concurrency | Threads, atomics, memory ordering, data races, lock-free code | Planned |
| 08 | Compilers and optimization | Alias analysis, inlining, LTO, intrinsics, code generation | Planned |
| 09 | ABI and binary compatibility | Calling conventions, layout, visibility, shared libraries, FFI | Planned |
| 10 | Preprocessor | Macro expansion, variadic macros, X-macros, macro safety | Planned |
| 11 | Operating-system interfaces | Processes, signals, files, memory mapping, IPC, sockets | Planned |
| 12 | Performance | Data locality, caches, profiling, benchmarking | Planned |
| 13 | Embedded and freestanding C | Startup, linker scripts, `volatile`, memory-mapped I/O, interrupts | Planned |
| 14 | Security | Memory and integer vulnerabilities, hardening, threat modeling | Planned |
| 15 | Verification | Static analysis, sanitizers, fuzzing, debugging, formal methods | Planned |
| 16 | Standards and implementations | C89 to C23, limits, extensions, conformance | Planned |

## Language standards

C17 is the course baseline. This reference also covers C23 and differences between standards. Each example states what it needs.

```bash
clang -std=c17 -Wall -Wextra -Wpedantic example.c -o example
clang -std=c23 -Wall -Wextra -Wpedantic example.c -o example
```

Older compilers may need `-std=c2x`. Accepting an option does not mean that every feature is implemented, so verify support per feature and compiler version.

## Label what each feature belongs to

| Category | Defined or provided by |
| -------- | ---------------------- |
| ISO C | The C standard |
| POSIX | The POSIX specifications |
| Windows API | Microsoft Windows |
| Compiler extension | A specific compiler |
| Architecture-specific | A processor or hardware |
| Third-party library | An external dependency |

Platform-specific examples state dependencies, supported environments and limitations.

## Chapter requirements

Each topic must:

- Name the standard or platform specification it relies on.
- Separate guaranteed, unspecified, implementation-defined and undefined behavior.
- Cover edge cases, failures, portability and security.
- Explain trade-offs, with examples where useful.
- Cite authoritative sources.
- Compile and test examples before calling them verified.

## Curriculum goal

The course and this reference aim to develop engineers who can design, implement, test, debug and maintain C software, manage resources responsibly, evaluate performance with evidence and explain their decisions.

These are intended outcomes, not demonstrated results. Course materials and assessments are still in development, and competency must be shown through assessed work.

## Further reading

- [ISO/IEC 9899:2024 (C23)](https://www.iso.org/standard/82075.html)
- [WG14 C committee](https://www.open-std.org/jtc1/sc22/wg14/)
- [Clang documentation](https://clang.llvm.org/docs/)
- [GCC documentation](https://gcc.gnu.org/onlinedocs/)
- [POSIX specification](https://pubs.opengroup.org/onlinepubs/9799919799/)
- [Windows API](https://learn.microsoft.com/en-us/windows/win32/api/)
- [cppreference: C](https://en.cppreference.com/w/c)
