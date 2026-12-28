# Sanitizer support and usage

Sanitizers detect certain errors while a program runs. They help identify defects that ordinary tests may not expose.

| Sanitizer | Detects, for example |
| --------- | -------------------- |
| AddressSanitizer (ASan) | Out-of-bounds access, use-after-free, double free, invalid free |
| UndefinedBehaviorSanitizer (UBSan) | Signed integer overflow, invalid shifts, null or misaligned pointer use |

## Platform support

Support depends on the compiler, target architecture, operating system, and installed sanitizer runtime.

| Platform | Toolchain | Status |
| -------- | --------- | ------ |
| Linux | Clang | Reference platform for ASan, UBSan, and leak detection |
| macOS | Apple Clang | ASan and UBSan; do not rely on leak detection |
| Windows | llvm-mingw | Unverified until sanitizer-enabled CI passes; no leak detection |

On supported Linux configurations, ASan includes leak detection through LeakSanitizer. Leak detection is enabled by default.

## Compile and run

Use Clang to compile and link the program with sanitizer instrumentation.

### Linux and macOS

```bash
clang -std=c17 -Wall -Wextra -Wpedantic -g -O1 \
  -fsanitize=address,undefined -fno-sanitize-recover=all \
  -fno-omit-frame-pointer main.c -o program

./program
```

### Windows

Run these commands in PowerShell 7:

```powershell
clang -std=c17 -Wall -Wextra -Wpedantic -g -O1 `
  -fsanitize=address,undefined -fno-sanitize-recover=all `
  -fno-omit-frame-pointer main.c -o program.exe

.\program.exe
```

The Windows command assumes that the selected llvm-mingw compiler supports the requested sanitizers and that its runtime dependencies are available. Windows support remains unverified until sanitizer-enabled CI passes.

### Compiler options

| Option | Purpose |
| ------ | ------- |
| `-g` | Include debugging information |
| `-O1` | Apply light optimization |
| `-fsanitize=address,undefined` | Enable ASan and UBSan |
| `-fno-sanitize-recover=all` | Stop execution after a UBSan error |
| `-fno-omit-frame-pointer` | Improve stack traces |

UBSan normally recovers from many detected errors and continues execution. Without `-fno-sanitize-recover=all`, a program can report undefined behavior and still exit successfully. This can cause a test to pass despite a sanitizer finding.

When compiling and linking separately:

- Pass `-fsanitize=address,undefined` to both compilation and linking commands so the required runtime is linked.
- Pass `-fno-sanitize-recover=all` when compiling the instrumented source files.
- Instrument every source file in your program where sanitizer coverage is required.

## Check your setup

Use this small program to check whether UBSan detects signed integer overflow and returns a failure status.

```c
#include <limits.h>
#include <stdio.h>

int main(void)
{
    int value = INT_MAX;

    value += 1;

    printf("%d\n", value);
    return 0;
}
```

Save the program as `main.c` and compile it using the command for your platform above.

The program deliberately performs signed integer overflow. UBSan should report the error and terminate the program with a failure status because `-fno-sanitize-recover=all` is enabled.

Do not use this example as normal application code. It exists only to verify sanitizer behavior.

## CMake

Use the course's existing `ENABLE_SANITIZERS` option. It is enabled by default outside Windows. Do not add a second sanitizer option or duplicate the existing configuration.

Run the commands from the project directory containing the relevant `CMakeLists.txt`. Replace the source directory and compiler with the paths and toolchain used by your project.

### Linux and macOS

```bash
cmake -S <project-source-dir> -B build-sanitize -G Ninja \
  -DCMAKE_C_COMPILER=clang \
  -DCMAKE_BUILD_TYPE=Debug \
  -DENABLE_SANITIZERS=ON

cmake --build build-sanitize
ctest --test-dir build-sanitize --output-on-failure
```

### Windows

Run the following command in PowerShell 7. It assumes the appropriate llvm-mingw compiler is available through `PATH`.

```powershell
cmake -S <project-source-dir> -B build-sanitize -G Ninja -DCMAKE_C_COMPILER=x86_64-w64-mingw32-clang -DCMAKE_BUILD_TYPE=Debug -DENABLE_SANITIZERS=ON
cmake --build build-sanitize
ctest --test-dir build-sanitize --output-on-failure
```

For an ARM64 target, select the corresponding `aarch64-w64-mingw32-clang` compiler instead.

**Important:**

- Set `CMAKE_C_COMPILER` when configuring a new build directory. CMake caches the compiler selection, so use a fresh build directory when changing compilers.
- The existing `ENABLE_SANITIZERS` configuration must apply sanitizer instrumentation and `-fno-sanitize-recover=all` to compilation, and the sanitizer flags to linking.
- CTest reports the test results. A test must execute the instrumented code to expose a runtime error.
- The Windows command is a configuration example, not a verified guarantee of llvm-mingw sanitizer support.

## Limitations

- Sanitizers detect only supported error types.
- Runtime checks cover only code paths that execute.
- Uninstrumented libraries can hide errors or limit detection.
- Instrumented programs use additional time and memory.
- Leak detection depends on platform and runtime support.
- A clean sanitizer run does not prove that a program is correct.

## Troubleshooting

| Problem | Action |
| ------- | ------ |
| Unsupported `-fsanitize` option | Check the compiler version and target architecture |
| Runtime missing at link time | Install the sanitizer runtime that matches your compiler |
| Windows program fails to start because a DLL is missing | Add the llvm-mingw target's `bin` directory, such as `x86_64-w64-mingw32\bin`, to `PATH` |
| UBSan reports an error but tests pass | Add `-fno-sanitize-recover=all` to the compilation options |
| No sanitizer report appears | Add a test that executes the code suspected of containing the defect |
| CMake continues using the previous compiler | Configure a fresh build directory |

## References

- [AddressSanitizer](https://clang.llvm.org/docs/AddressSanitizer.html)
- [LeakSanitizer](https://clang.llvm.org/docs/LeakSanitizer.html)
- [UndefinedBehaviorSanitizer](https://clang.llvm.org/docs/UndefinedBehaviorSanitizer.html)
- [Clang compiler options](https://clang.llvm.org/docs/UsersManual.html)
- [llvm-mingw](https://github.com/mstorsjo/llvm-mingw)
