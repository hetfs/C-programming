# Third-Party Libraries and Frameworks in C

C provides a standard library for common programming tasks, including input and output, memory management, string handling, and mathematical operations.

As applications become more complex, the standard library may not provide everything a project needs. Developers can integrate third-party libraries and frameworks to add capabilities such as networking, cryptography, multimedia processing, database access, and testing.

This document explains the differences between libraries and frameworks, explores examples from the C ecosystem, and introduces the engineering practices required to integrate external dependencies responsibly.

## Learning Objectives

By the end of this guide, you should be able to:

- Explain the differences between libraries and frameworks.
- Distinguish the C standard library from third-party libraries.
- Identify libraries and frameworks used in C development.
- Understand static and dynamic library linking.
- Evaluate dependencies before introducing them into a project.
- Integrate external libraries into CMake projects.
- Apply security, portability, and maintenance practices when using dependencies.

## Libraries

### Definition

A library is a collection of reusable functionality that applications can call to perform specific tasks.

Libraries provide functionality without necessarily imposing an application architecture. Developers decide when and how to use their functions.

### Characteristics

- **Reusable functionality:** Provides implementations of common or specialized operations.
- **Focused responsibilities:** Often concentrates on a particular problem, such as networking, cryptography, or database access.
- **Application control:** The application generally controls its execution flow and calls library functions when needed.
- **Integration:** Libraries expose interfaces that applications use through headers, APIs, and linking.

### Examples

A C application might use:

- A networking library to communicate with remote servers.
- A cryptographic library to perform encryption and verification.
- A database library to store and retrieve application data.
- A multimedia library to process audio, video, or graphics.

## Frameworks

### Definition

A framework provides a reusable structure and a set of components for developing applications within a particular domain.

Unlike a conventional library, a framework often manages parts of the application's execution flow and invokes application-provided functions through callbacks, handlers, or extension points.

This design is commonly described as **inversion of control**.

### Characteristics

- **Application structure:** Provides conventions or an architecture for organizing an application.
- **Reusable components:** Includes functionality for common tasks within its domain.
- **Inversion of control:** The framework may invoke application code at defined points.
- **Extension points:** Allows developers to customize behavior through callbacks, interfaces, or configuration.
- **Domain focus:** Usually targets a particular application category or development problem.

### Examples

C frameworks are commonly found in specialized areas such as:

- Web servers and HTTP applications.
- Embedded application development.
- Event-driven network services.
- Test automation.

Not every project marketed as a framework provides the same level of application structure. Evaluate its actual architecture and responsibilities before adopting it.

## Libraries vs. Frameworks

| Feature | Library | Framework |
|---|---|---|
| Primary purpose | Provides reusable functionality. | Provides a reusable application structure or execution model. |
| Control flow | The application generally calls the library. | The framework may invoke application code. |
| Architecture | Does not usually impose an application architecture. | May establish conventions and architectural boundaries. |
| Integration | Usually integrated around specific functionality. | Often integrated around the application's overall workflow. |
| Flexibility | Can often be adopted independently. | May require following its conventions. |
| Example | SQLite, libcurl, OpenSSL. | Kore. |

The distinction is not always absolute. Some software projects combine library and framework characteristics.

## The C Standard Library

The C standard library provides functionality defined by the ISO C standard.

It is available through standard headers and implemented by the platform's C toolchain.

Common headers include:

| Header | Purpose |
|---|---|
| `<stdio.h>` | Input and output operations. |
| `<stdlib.h>` | Memory allocation, conversions, and process utilities. |
| `<string.h>` | String and memory operations. |
| `<math.h>` | Mathematical functions. |
| `<time.h>` | Date and time operations. |
| `<stdint.h>` | Integer types with specified widths and related definitions. |
| `<stdbool.h>` | Boolean type and constants, supported since C99. |
| `<errno.h>` | Error reporting through `errno` and associated macros. |

The standard library should be the first choice when it provides the functionality required by the application.

For the language and library specifications, consult the [ISO C standards](https://www.iso.org/standards.html).

## Standard Library Implementations

Different platforms provide their own implementations of the C standard library.

Examples include:

- [glibc](https://www.gnu.org/software/libc/): The GNU C Library, commonly used on Linux systems.
- [musl](https://musl.libc.org/): A lightweight C standard library implementation for Linux.
- [Microsoft Universal C Runtime (UCRT)](https://learn.microsoft.com/en-us/cpp/c-runtime-library/): The C runtime used by modern Microsoft C development environments.
- [Apple Developer Documentation](https://developer.apple.com/documentation/): Documentation for Apple's platform APIs, system libraries, and runtime components.

These implementations provide standard C functionality and may also expose platform-specific APIs.

A library implementation may offer additional functionality, but those extensions are not automatically part of ISO C.

## Third-Party Libraries for C

Third-party libraries provide functionality beyond what the C standard library defines.

The following projects illustrate common areas of application development. Each entry links to the project's official website, documentation, or source repository.

### Networking and Communication

**[libcurl](https://curl.se/libcurl/)**

- Provides client-side networking functionality.
- Supports protocols such as HTTP, HTTPS, FTP, and others.
- Useful for applications that communicate with remote services.
- Official documentation: [libcurl documentation](https://curl.se/libcurl/c/).

**[libevent](https://libevent.org/)**

- Provides an event notification library.
- Supports event-driven network applications.
- Useful for applications that handle multiple connections.
- Official documentation: [Libevent documentation](https://libevent.org/doc/).

**[libuv](https://libuv.org/)**

- Provides asynchronous I/O and event-loop functionality.
- Supports networking, file operations, and other asynchronous tasks.
- Used by applications that require cross-platform event-driven execution.
- Source repository: [libuv on GitHub](https://github.com/libuv/libuv).

### Cryptography and Security

**[OpenSSL](https://www.openssl.org/)**

- Provides cryptographic algorithms and security protocols.
- Supports TLS and other cryptographic operations.
- Commonly used in applications that require secure communication.
- Official documentation: [OpenSSL documentation](https://docs.openssl.org/).

**[Microsoft SymCrypt](https://github.com/microsoft/SymCrypt)**

- Provides cryptographic functionality.
- Designed for performance and security-sensitive applications.
- Used in Microsoft's security infrastructure.
- Source repository: [SymCrypt on GitHub](https://github.com/microsoft/SymCrypt).

### Databases and Storage

**[SQLite](https://sqlite.org/)**

- Provides an embedded relational database engine.
- Stores application data in database files.
- Does not require a separate database server.
- Official documentation: [SQLite documentation](https://sqlite.org/docs.html).

**[LMDB](https://www.symas.com/lmdb)**

- Provides an embedded key-value database.
- Uses memory-mapped files for data access.
- Suitable for applications requiring efficient local storage.
- Source repository: [LMDB on GitHub](https://github.com/LMDB/lmdb).

### Multimedia and Graphics

**[SDL](https://www.libsdl.org/)**

- Provides cross-platform access to graphics, audio, input devices, and other multimedia functionality.
- Commonly used in games and interactive applications.
- Official documentation: [SDL documentation](https://wiki.libsdl.org/).

**[FFmpeg](https://ffmpeg.org/)**

- Provides multimedia processing libraries and tools.
- Supports audio and video decoding, encoding, conversion, and processing.
- Used in media applications and streaming systems.
- Official documentation: [FFmpeg documentation](https://ffmpeg.org/documentation.html).

### Testing

**[Check](https://libcheck.github.io/check/)**

- Provides a unit testing framework for C.
- Supports test cases, test suites, and test execution.
- Useful for testing individual components.
- Official documentation: [Check documentation](https://libcheck.github.io/check/doc/check_html/index.html).

**[cmocka](https://cmocka.org/)**

- Provides a testing framework for C.
- Supports unit testing and mocking dependencies.
- Useful for testing isolated components.
- Official documentation: [cmocka documentation](https://api.cmocka.org/).

## C Framework Examples

C has a smaller ecosystem of general-purpose application frameworks than some higher-level languages. However, specialized frameworks exist for particular application domains.

### [Kore](https://kore.io/)

- Provides a framework for developing web applications and APIs in C.
- Supports asynchronous application development.
- Useful for server-side applications.
- Official documentation: [Kore documentation](https://docs.kore.io/).

### [Mongoose](https://mongoose.ws/)

- Provides embedded networking and HTTP server functionality.
- Supports HTTP, WebSocket, and related networking features.
- Useful for embedded devices and applications requiring an embedded web server.
- Official documentation: [Mongoose documentation](https://mongoose.ws/documentation/).

Mongoose is often described as an embedded networking library or framework. Its classification depends on how it is integrated into an application.

## Static and Dynamic Libraries

C applications can use libraries through different linking approaches.

### Static Libraries

A static library contains compiled object code that the linker incorporates into an executable during the linking process.

Common file extensions include:

| Platform | Extension |
|---|---|
| Linux | `.a` |
| macOS | `.a` |
| Windows | `.lib` |

**Advantages:**

- Library code can be incorporated into the executable.
- Deployment may be simpler because fewer shared runtime dependencies are required.
- The application can use a specific library version without requiring that version to be installed separately at runtime.

**Considerations:**

- Executable size may increase.
- Updating the library generally requires rebuilding the application.
- Static linking does not automatically eliminate all runtime dependencies.

### Dynamic Libraries

A dynamic library is loaded separately from the application, commonly by the operating system's loader.

Common file extensions include:

| Platform | Extension |
|---|---|
| Linux | `.so` |
| macOS | `.dylib` |
| Windows | `.dll` |

**Advantages:**

- Multiple applications can share a library implementation.
- Library updates may not require rebuilding every application.
- Executables can be smaller.

**Considerations:**

- Required libraries must be available at runtime.
- Version compatibility must be managed.
- Deployment and library search paths require attention.

The appropriate linking approach depends on the project's deployment requirements, licensing, platform, and dependency strategy.

## Integrating Libraries into C Projects

A library integration generally involves four steps:

1. Obtain the library and verify its source and version.
2. Make its headers available to the compiler.
3. Link the required library when building the application.
4. Verify that the application can locate required dynamic libraries at runtime.

### Example: Linking a Library

A compiler command may look like this:

```bash
clang main.c -o application -lcurl
```

This example assumes that the compiler can locate the required libcurl headers and library.

The application source must also include the appropriate header:

```c
#include <curl/curl.h>
```

The actual installation and linking requirements vary by platform and library distribution.

For platform-specific installation and build instructions, consult the [official libcurl installation documentation](https://curl.se/docs/install.html).

### Using CMake

[CMake](https://cmake.org/) provides a consistent way to configure library dependencies across supported platforms.

For a dependency that provides a CMake package configuration, a project might use:

```cmake
find_package(CURL REQUIRED)

add_executable(application
    main.c
)

target_link_libraries(application
    PRIVATE CURL::libcurl
)
```

The imported target provides the required usage information, such as include directories and linking requirements.

Not every library provides a CMake package configuration. Some dependencies require another discovery method, an imported target defined by the project, or a dedicated package manager.

See [Build System](../best-practices/build-system.md) for the course's build-system guidance.

For more information, consult the official [CMake documentation](https://cmake.org/cmake/help/latest/) and [CMake FindCURL documentation](https://cmake.org/cmake/help/latest/module/FindCURL.html).

## Evaluating Third-Party Dependencies

Before adding a library or framework, evaluate whether it is appropriate for the project.

### 1. Project Requirements

Choose dependencies based on actual requirements.

Avoid introducing a large framework when a small library or standard C functionality is sufficient.

### 2. Maintenance and Development Activity

Review:

- Whether the project is actively maintained.
- The date of recent releases.
- Whether known issues are addressed.
- Whether security advisories are published.
- Whether the project has a clear maintenance policy.

An inactive project is not automatically unsafe, but its maintenance status should be understood.

### 3. Licensing

Understand the library's license before using it.

Check:

- Whether commercial use is permitted.
- Whether redistribution is permitted.
- Whether source-code disclosure obligations apply.
- Whether attribution or notice requirements exist.
- Whether the license is compatible with the application's distribution model.

Read the license supplied by the project and seek legal guidance when obligations are unclear.

### 4. Portability

Determine whether the dependency supports the operating systems, architectures, and compiler toolchains required by the project.

Check for:

- Platform-specific APIs.
- Compiler requirements.
- Architecture restrictions.
- External runtime dependencies.
- Different behavior across supported platforms.

### 5. Security

Review the dependency's security history and update practices.

Use trusted release sources, verify versions, and keep dependencies updated.

Avoid integrating unmaintained or untrusted code into security-sensitive applications.

### 6. Performance and Resource Usage

Evaluate the dependency's memory requirements, execution overhead, and resource-management model.

Do not assume that an external library will automatically make an application faster or more efficient.

### 7. Documentation and Support

Prefer dependencies with clear documentation, examples, API references, and a way to report defects.

Understand the library's error-handling conventions and resource ownership requirements before integrating it.

## Best Practices

1. **Prefer standard C when sufficient.** Use the standard library for functionality it already provides.
2. **Keep dependencies minimal.** Every additional dependency introduces maintenance, security, and compatibility considerations.
3. **Use documented APIs.** Avoid relying on undocumented behavior or internal implementation details.
4. **Manage ownership correctly.** Understand which component allocates, owns, and releases resources.
5. **Handle errors explicitly.** Check return values and follow the library's error-reporting conventions.
6. **Keep dependencies updated.** Apply relevant security and maintenance updates.
7. **Document dependencies.** Record required versions, licenses, installation steps, and configuration.
8. **Test integrations.** Verify normal behavior, boundary conditions, and failure scenarios.
9. **Use CMake targets where available.** Prefer imported targets and target-specific dependency declarations.
10. **Separate platform-specific code.** Keep operating-system-specific functionality behind clear interfaces where practical.

## Debugging and Verification

Third-party dependencies introduce additional behavior that must be investigated during development.

Useful practices include:

- Compile with debugging symbols using `-g`.
- Enable appropriate compiler warnings.
- Use a debugger such as [GDB](https://www.sourceware.org/gdb/) or [LLDB](https://lldb.llvm.org/).
- Use [AddressSanitizer](https://clang.llvm.org/docs/AddressSanitizer.html) to detect certain memory errors.
- Use [UndefinedBehaviorSanitizer](https://clang.llvm.org/docs/UndefinedBehaviorSanitizer.html) to detect supported forms of undefined behavior.
- Use [Valgrind](https://valgrind.org/docs/manual/manual.html) where supported to investigate memory-management problems.
- Test library integration through automated tests.
- Consult the library's documentation and error-reporting facilities when investigating failures.

## Summary

Libraries and frameworks extend the capabilities of C applications.

Libraries provide reusable functionality that applications call directly. Frameworks may provide a broader structure and control parts of an application's execution flow.

C developers should understand the standard library before introducing third-party dependencies. When external functionality is necessary, evaluate the dependency's purpose, maintenance, licensing, security, portability, and resource-management requirements.

The objective is not to use as many libraries as possible. It is to select and integrate dependencies that solve real problems without introducing unnecessary complexity.
