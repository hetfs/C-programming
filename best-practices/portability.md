# C Portability

Portability means writing programs that build and run across different systems with minimal changes. C is available on many compilers and operating systems, but differences in compilers, system interfaces, data types, and resources can affect behavior. This guide sets out practices for portable C.

## 1. Follow the C Standard

The course uses **ISO C17** as its language baseline for Modules 01–04. Prefer standard C features and standard library facilities unless a lesson explicitly introduces a platform-specific feature.

Compile in C17 mode:

```bash
clang -std=c17 -Wall -Wextra -Wpedantic -c main.c
```

Avoid compiler extensions when they are not necessary.

## 2. Understand Compiler Differences

Compilers may differ in diagnostics, optional features, optimization strategies, and extensions. A program should not depend on behavior specific to one compiler unless that dependency is intentional and documented.

The course uses the **Clang** compiler family as its reference.

## 3. Avoid Platform Assumptions

Do not assume every system has identical file paths, directory structures, available system commands, character encodings, integer sizes, or file-system behavior.

Use standard C facilities where they provide the required functionality. When platform-specific behavior is necessary, isolate it behind clearly defined interfaces.

## 4. Use Types Carefully

C does not guarantee that every integer type has the same size on every platform. Avoid assumptions not guaranteed by the standard, and use types suited to the operation:

- `size_t` for object sizes and array indexing
- `ptrdiff_t` for pointer differences
- Fixed-width types from `<stdint.h>` when exact widths are required and available

## 5. Handle Text and Files Carefully

For portable file handling:

- Use standard C file operations where possible.
- Check file-operation results.
- Avoid assumptions about newline representation.
- Handle input sizes safely.
- Specify binary mode when binary behavior is required.

Text-mode operations may translate platform-specific line endings.

## 6. Separate Standard C from Platform-Specific Code

Standard C does not provide every operating-system capability. Process management, networking, and some concurrency features may need platform-specific APIs or additional standards.

Keep such dependencies separate from portable application logic. Document platform requirements and provide alternative implementations where cross-platform support is needed.

## 7. Build Across Supported Platforms

The course supports:

- Linux with Clang
- macOS with Apple Clang
- Windows with llvm-mingw

Use CMake and Ninja for a consistent build workflow. Test on supported platforms rather than assuming that compilation on one system guarantees portability.

## 8. Portability Checklist

- Uses the intended C standard
- Avoids unnecessary compiler extensions
- Does not rely on implementation-specific behavior
- Handles type sizes and numeric ranges correctly
- Handles file operations safely
- Isolates platform-specific dependencies
- Has been built and tested on supported systems

## Further Reading

- [ISO C Standards](https://www.iso.org/standard/74528.html)
- [Clang Documentation](https://clang.llvm.org/docs/)
- [CMake Documentation](https://cmake.org/documentation/)
