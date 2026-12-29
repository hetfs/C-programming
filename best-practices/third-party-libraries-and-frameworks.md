# Third-Party Libraries and Frameworks in C

Third-party libraries and frameworks extend the capabilities of C applications beyond the functionality provided by the C standard library.

They provide reusable solutions for specialized requirements such as networking, cryptography, database management, multimedia processing, event handling, and automated testing.

Using external dependencies can reduce development effort and improve reliability. However, every dependency introduces additional considerations, including maintenance, security, licensing, portability, compatibility, and deployment.

This guide explains how libraries and frameworks work, introduces examples from the C ecosystem, and establishes practices for evaluating, integrating, and maintaining third-party dependencies in C projects.

## Objectives

By the end of this guide, you should be able to:

- Explain the differences between libraries and frameworks.
- Distinguish the C standard library from third-party dependencies.
- Identify libraries and frameworks used in C development.
- Understand static and dynamic linking.
- Evaluate dependencies before introducing them into a project.
- Integrate external libraries into CMake projects.
- Manage dependency versions and updates.
- Apply security, licensing, and portability considerations.
- Test and maintain applications that depend on external software.

## Libraries

### Definition

A library is a collection of reusable functionality that an application can call to perform specific tasks.

Libraries expose interfaces that applications use to access their functionality. In C, these interfaces are commonly declared in header files, while their implementations are provided through source files or compiled library files.

A library does not normally impose the overall architecture of an application.

### Characteristics

- **Reusable functionality:** Provides implementations of common or specialized operations.
- **Focused responsibilities:** Usually addresses a particular problem, such as networking, cryptography, or database access.
- **Application control:** The application generally controls execution flow and calls library functions when needed.
- **Defined interfaces:** Exposes functions, types, macros, and other declarations.
- **Independent integration:** Can often be introduced without restructuring the entire application.

### Examples

A C application might use:

- A networking library to communicate with remote services.
- A cryptographic library to perform encryption and verification.
- A database library to store and retrieve application data.
- A multimedia library to process audio, video, or graphics.
- A testing library to verify individual functions and components.

## Frameworks

### Definition

A framework provides a reusable structure and a collection of components for developing applications within a particular domain.

Unlike a conventional library, a framework may manage parts of an application's execution flow. It can invoke application-provided functions through callbacks, handlers, event loops, or extension points.

This design is commonly called **inversion of control**.

### Characteristics

- **Application structure:** Provides conventions or an architecture for organizing an application.
- **Reusable components:** Includes functionality for common tasks within its domain.
- **Inversion of control:** The framework may invoke application code at defined points.
- **Extension points:** Allows developers to customize behavior through callbacks, interfaces, or configuration.
- **Domain focus:** Usually targets a particular application category or development problem.

### Examples

Frameworks and framework-like projects in the C ecosystem support areas such as:

- Web applications and HTTP services.
- Embedded application development.
- Event-driven network services.
- Application testing.

Not every project described as a framework provides the same level of application structure. Evaluate its actual architecture and responsibilities before adopting it.

## Libraries vs. Frameworks

| Feature | Library | Framework |
| --- | --- | --- |
| Primary purpose | Provides reusable functionality. | Provides a reusable application structure or execution model. |
| Control flow | The application generally calls the library. | The framework may invoke application code. |
| Architecture | Does not usually impose an application architecture. | May establish conventions and architectural boundaries. |
| Integration | Usually integrated around specific functionality. | Often integrated around the application's workflow. |
| Flexibility | Can often be adopted independently. | May require following its conventions. |
| Example | SQLite, libcurl, OpenSSL. | Kore. |

The distinction is not always absolute. Some projects combine library and framework characteristics.

For example, a networking library may provide an event loop and callbacks without imposing a complete application architecture. Its classification depends on how it is designed and used.

## The C Standard Library

The C standard library provides functionality defined by the ISO C standard.

It is accessed through standard headers and implemented by the platform's C toolchain.

### Common Standard Headers

| Header | Purpose |
| --- | --- |
| `<stdio.h>` | Input and output operations. |
| `<stdlib.h>` | Memory allocation, conversions, and process utilities. |
| `<string.h>` | String and memory operations. |
| `<math.h>` | Mathematical functions. |
| `<time.h>` | Date and time operations. |
| `<stdint.h>` | Integer types with specified widths and related definitions. |
| `<stdbool.h>` | Boolean type and constants. |
| `<errno.h>` | Error reporting through `errno` and associated macros. |

The standard library should be the first choice when it provides the functionality required by an application.

However, the C standard library does not define every operating-system facility. Networking sockets, process management, and many other system capabilities may require platform APIs or additional libraries. Thread support is available in C11 and later through `<threads.h>`, although implementation support varies.

For language and library specifications, consult the [ISO C standards](https://www.iso.org/standards.html).

### Standard Library Implementations

Different platforms provide their own implementations of the C standard library.

Examples include:

- [glibc](https://www.gnu.org/software/libc/): The GNU C Library, commonly used on Linux systems.
- [musl](https://musl.libc.org/): A lightweight C standard library implementation for Linux.
- [Microsoft Universal C Runtime](https://learn.microsoft.com/en-us/cpp/c-runtime-library/): The C runtime used by modern Microsoft C development environments.
- [Apple Developer Documentation](https://developer.apple.com/documentation/): Documentation for Apple's platform APIs, system libraries, and runtime components.

These implementations provide standard C functionality and may also expose platform-specific extensions.

An extension provided by a particular implementation is not automatically part of ISO C. Applications that depend on such extensions may require additional portability work.

## Third-Party Libraries for C

Third-party libraries provide functionality beyond what the C standard library defines.

The following projects illustrate common areas of C application development. They are examples for learning and evaluation, not automatic recommendations for every project.

### Networking and Communication

#### [libcurl](https://curl.se/libcurl/)

- Provides client-side networking functionality.
- Supports protocols including HTTP, HTTPS, and FTP.
- Useful for applications that communicate with remote services.
- Documentation: [libcurl documentation](https://curl.se/libcurl/c/).

#### [libevent](https://libevent.org/)

- Provides event notification and event-loop functionality.
- Supports event-driven network applications.
- Useful for applications that handle multiple connections.
- Documentation: [Libevent documentation](https://libevent.org/doc/).

#### [libuv](https://libuv.org/)

- Provides asynchronous I/O and event-loop functionality.
- Supports networking, file operations, and other asynchronous tasks.
- Useful for cross-platform event-driven applications.
- Source repository: [libuv on GitHub](https://github.com/libuv/libuv).

### Cryptography and Security

#### [OpenSSL](https://www.openssl.org/)

- Provides cryptographic algorithms and security protocols.
- Supports TLS and other cryptographic operations.
- Commonly used in applications requiring secure communication.
- Documentation: [OpenSSL documentation](https://docs.openssl.org/).

#### [Microsoft SymCrypt](https://github.com/microsoft/SymCrypt)

- Provides cryptographic functionality.
- Designed for performance-sensitive and security-sensitive applications.
- Used in Microsoft's security infrastructure.
- Source repository: [SymCrypt on GitHub](https://github.com/microsoft/SymCrypt).

Cryptographic libraries require particular care. Use supported releases, follow documented APIs, and avoid implementing cryptographic algorithms yourself when a suitable, maintained implementation exists.

### Databases and Storage

#### [SQLite](https://sqlite.org/)

- Provides an embedded relational database engine.
- Stores application data in database files.
- Does not require a separate database server.
- Documentation: [SQLite documentation](https://sqlite.org/docs.html).

#### [LMDB](https://www.symas.com/lmdb)

- Provides an embedded key-value database.
- Uses memory-mapped files for data access.
- Suitable for applications requiring efficient local storage.
- Source repository: [LMDB on GitHub](https://github.com/LMDB/lmdb).

### Multimedia and Graphics

#### [SDL](https://www.libsdl.org/)

- Provides cross-platform access to graphics, audio, input devices, and other multimedia functionality.
- Commonly used in games and interactive applications.
- Documentation: [SDL documentation](https://wiki.libsdl.org/).

#### [FFmpeg](https://ffmpeg.org/)

- Provides multimedia processing libraries and tools.
- Supports audio and video decoding, encoding, conversion, and processing.
- Used in media applications and streaming systems.
- Documentation: [FFmpeg documentation](https://ffmpeg.org/documentation.html).

### Testing

#### [Check](https://libcheck.github.io/check/)

- Provides a unit testing framework for C.
- Supports test cases, test suites, and test execution.
- Useful for testing individual components.
- Documentation: [Check documentation](https://libcheck.github.io/check/doc/check_html/index.html).

#### [cmocka](https://cmocka.org/)

- Provides a testing framework for C.
- Supports unit testing and mocking dependencies.
- Useful for testing isolated components.
- Documentation: [cmocka documentation](https://api.cmocka.org/).

## C Framework Examples

C has a smaller ecosystem of general-purpose application frameworks than some higher-level languages. Specialized frameworks nevertheless exist for particular application domains.

### [Kore](https://kore.io/)

- Provides a framework for developing web applications and APIs in C.
- Supports asynchronous application development.
- Useful for server-side applications.
- Documentation: [Kore documentation](https://docs.kore.io/).

### [Mongoose](https://mongoose.ws/)

- Provides embedded networking and HTTP server functionality.
- Supports HTTP, WebSocket, and related networking features.
- Useful for embedded devices and applications requiring an embedded web server.
- Documentation: [Mongoose documentation](https://mongoose.ws/documentation/).

Mongoose is often described as an embedded networking library or framework. Its classification depends on how it is integrated into an application.

## Static and Dynamic Libraries

C applications can use compiled libraries through different linking approaches.

### Static Libraries

A static library contains compiled object code that the linker incorporates into an executable during the linking process.

Common file extensions include:

| Platform or Toolchain | Common Extension |
| --- | --- |
| Linux | `.a` |
| macOS | `.a` |
| Windows with llvm-mingw | `.a` |
| Windows with Microsoft toolchains | `.lib` |

#### Advantages

- Library code can be incorporated into the executable.
- Deployment may be simpler because fewer shared runtime dependencies are required.
- The application can use a specific library version without requiring that version to be installed separately at runtime.

#### Considerations

- Executable size may increase.
- Updating the library generally requires rebuilding the application.
- Static linking does not automatically eliminate all runtime dependencies.
- License obligations still apply to statically linked code.

### Dynamic Libraries

A dynamic library is loaded separately from the application, commonly by the operating system's loader.

Common file extensions include:

| Platform | Common Extension |
| --- | --- |
| Linux | `.so` |
| macOS | `.dylib` |
| Windows | `.dll` |

#### Advantages

- Multiple applications can share a library implementation.
- Library updates may not require rebuilding every application when binary compatibility is preserved.
- Executables can be smaller.

#### Considerations

- Required libraries must be available at runtime.
- Version and ABI compatibility must be managed.
- Deployment and library search paths require attention.
- The application may fail to start if a required library cannot be located.

The appropriate linking approach depends on deployment requirements, licensing, platform support, and the project's dependency strategy.

## Integrating Libraries into C Projects

Integrating a library generally involves these steps:

1. Identify the dependency and verify its source.
2. Select a supported version.
3. Obtain the library and its development files.
4. Make its public headers available to the compiler.
5. Link the required library when building the application.
6. Ensure required dynamic libraries can be located at runtime.
7. Test the integration on the project's supported platforms.

### Example: Linking libcurl

A compiler command may look like this:

```bash
clang main.c -o application -lcurl
```

This example assumes the compiler can locate the required libcurl headers and library.

The application source must include the appropriate header:

```c
#include <curl/curl.h>
```

The actual installation and linking requirements vary by platform and library distribution. Some installations require additional linker flags or transitive dependencies.

For installation and build instructions, consult the official [libcurl installation documentation](https://curl.se/docs/install.html).

### Using pkg-config

Some libraries provide metadata that can be queried through [pkg-config](https://www.freedesktop.org/wiki/Software/pkg-config/).

For example:

```bash
pkg-config --cflags --libs libcurl
```

This command prints compiler and linker options for the installed libcurl package when its metadata is available.

A project can use this information to avoid manually guessing include directories and linker flags.

Availability and integration details depend on the target platform and the installed development environment.

### Using CMake

[CMake](https://cmake.org/) provides a consistent way to configure library dependencies across supported platforms.

For a dependency supported by CMake's `FindCURL` module, a project might use:

```cmake
cmake_minimum_required(VERSION 3.21)

project(NetworkApplication LANGUAGES C)

set(CMAKE_C_STANDARD 17)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_C_EXTENSIONS OFF)

find_package(CURL REQUIRED)

add_executable(application
    main.c
)

target_link_libraries(application
    PRIVATE CURL::libcurl
)
```

The imported target provides usage information required by the dependency, including applicable include directories and linking requirements.

Prefer imported targets over manually specifying library paths and linker flags when the dependency provides a supported CMake target.

Not every library provides a CMake package configuration. Some dependencies require another discovery method, a project-defined imported target, or a package manager.

For additional information, consult:

- [CMake documentation](https://cmake.org/cmake/help/latest/)
- [CMake FindCURL documentation](https://cmake.org/cmake/help/latest/module/FindCURL.html)
- [CMake target_link_libraries documentation](https://cmake.org/cmake/help/latest/command/target_link_libraries.html)
- [Course Build System Guide](build-system.md)

### Dependency Integration Principles

When integrating a dependency through CMake:

- Prefer target-based configuration.
- Use `PRIVATE`, `PUBLIC`, and `INTERFACE` according to actual usage requirements.
- Avoid global include directories and linker settings when target-specific configuration is appropriate.
- Keep platform-specific configuration isolated.
- Document required dependency versions.
- Avoid hardcoding machine-specific installation paths.
- Verify that the dependency is available for each supported toolchain.

## Dependency Management

A dependency must be obtained, identified, configured, and maintained.

Common approaches include system package managers, project-managed dependencies, and vendored dependencies.

### System Package Managers

System package managers install libraries and development files through the operating system's package repositories.

Examples include:

- [APT](https://wiki.debian.org/Apt) on Debian-based Linux distributions.
- [DNF](https://docs.fedoraproject.org/en-US/quick-docs/dnf/) on Fedora-based distributions.
- [Homebrew](https://brew.sh/) on macOS.
- [vcpkg](https://vcpkg.io/) for cross-platform C and C++ dependency management.

The installed package version and available build options depend on the package repository and platform.

### Project-Managed Dependencies

Some projects manage dependencies within their own source tree or build configuration.

CMake provides mechanisms such as [FetchContent](https://cmake.org/cmake/help/latest/module/FetchContent.html) for obtaining external project content during configuration.

This approach can simplify reproducible builds, but it also introduces responsibilities:

- Pin the dependency to a known version or immutable revision.
- Verify the source repository.
- Review the dependency's license.
- Consider the security implications of downloading code during configuration.
- Avoid silently tracking an unpinned development branch.
- Document how dependencies are obtained.

Downloading a dependency during configuration does not automatically make the build reproducible or secure.

### Vendored Dependencies

A vendored dependency is copied into the application's source repository.

This can provide greater control over the exact source version, but it also means the application team is responsible for tracking updates and security fixes.

When vendoring software:

- Preserve the original license and required notices.
- Record the upstream project and version.
- Document local modifications.
- Establish an update process.
- Avoid maintaining unnecessary local changes.

Choose the dependency-management method that matches the project's deployment and maintenance requirements.

## Evaluating Third-Party Dependencies

Before adding a library or framework, evaluate whether it is appropriate for the project.

### 1. Project Requirements

Choose dependencies based on actual requirements.

Ask:

- What problem does the dependency solve?
- Does the C standard library already provide the required functionality?
- Is a platform API sufficient?
- Is a dedicated library more appropriate than a complete framework?
- Does the project genuinely need the dependency?

Avoid introducing a large framework when a smaller library or standard C functionality is sufficient.

### 2. Maintenance and Development Activity

Review:

- Whether the project is actively maintained.
- The date and frequency of recent releases.
- Whether known issues are addressed.
- Whether security advisories are published.
- Whether the project has a clear maintenance policy.
- Whether maintainers provide a supported upgrade path.

An inactive project is not automatically unsafe, but its maintenance status and future support should be understood.

### 3. Licensing

Understand the dependency's license before using it.

Check:

- Whether commercial use is permitted.
- Whether modification and redistribution are permitted.
- Whether source-code disclosure obligations apply.
- Whether attribution or copyright notices are required.
- Whether static or dynamic linking affects compliance obligations.
- Whether the license is compatible with the project's distribution model.

Common open-source licenses include:

- [MIT License](https://opensource.org/license/mit): A permissive license with relatively few restrictions.
- [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0): A permissive license that also includes express patent provisions.
- [GNU General Public License](https://www.gnu.org/licenses/gpl-3.0.html): A copyleft license with conditions for distributing covered works.
- [GNU Lesser General Public License](https://www.gnu.org/licenses/lgpl-3.0.html): A copyleft license commonly used for libraries, with specific conditions for linking and distribution.

These descriptions are introductory, not legal advice. Review the actual license and applicable obligations before distributing software.

### 4. Portability

Evaluate whether the dependency supports the project's target platforms and toolchains.

Consider:

- Operating system support.
- Compiler compatibility.
- Supported processor architectures.
- Availability of prebuilt binaries or source packages.
- Platform-specific APIs.
- Differences in build and installation procedures.

A library that works on one development machine may not work across every supported environment.

### 5. Security

Review the dependency's security history and development practices.

Consider:

- Known vulnerabilities.
- Security advisories and update frequency.
- The project's vulnerability reporting process.
- Whether security fixes are released promptly.
- Whether the dependency handles untrusted input.
- Whether the project publishes signed releases or verifiable source archives.

Use maintained releases and establish a process for monitoring security updates.

### 6. Performance and Resource Usage

Evaluate whether the dependency meets the application's performance requirements.

Consider:

- Memory consumption.
- CPU usage.
- Startup and initialization overhead.
- Threading and concurrency behavior.
- File and network resource usage.
- Performance under realistic workloads.

Benchmark important operations instead of relying only on published performance claims.

### 7. Documentation and Community Support

A suitable dependency should provide enough information for developers to integrate, debug, and maintain it.

Review:

- API documentation.
- Installation and build instructions.
- Usage examples.
- Release notes.
- Issue tracking.
- Community activity.
- Support for migration between versions.

Clear documentation reduces integration effort and makes long-term maintenance easier.

## Security and Software Supply Chain

Third-party dependencies are part of an application's software supply chain.

A vulnerability or compromised release in one dependency can affect every application that includes it.

Adopt practices that make dependencies easier to verify and maintain.

### Verify Dependency Sources

- Obtain dependencies from official project repositories or trusted package registries.
- Avoid downloading libraries from unknown websites.
- Verify release checksums or signatures when provided.
- Review source changes before accepting unfamiliar updates.
- Use immutable release versions or commit revisions.

### Track Dependency Versions

Record the dependencies used by the project and their versions.

This helps developers:

- Reproduce builds.
- Identify outdated components.
- Investigate compatibility problems.
- Apply security updates.
- Understand changes between releases.

### Monitor Vulnerabilities

Monitor security advisories for important dependencies.

Useful resources include:

- [OSV - Open Source Vulnerabilities](https://osv.dev/): A vulnerability database for open-source software.
- [GitHub Security Advisories](https://github.com/advisories): Security advisories affecting software projects.
- [National Vulnerability Database](https://nvd.nist.gov/): A database of publicly disclosed software vulnerabilities.

### Generate a Software Bill of Materials

A Software Bill of Materials (SBOM) records the components and dependencies included in a software product.

An SBOM can help teams understand their dependency inventory and identify affected components when vulnerabilities are disclosed.

Common SBOM formats include:

- [CycloneDX](https://cyclonedx.org/).
- [SPDX](https://spdx.dev/).

For additional guidance, consult the [OWASP Software Component Verification Standard](https://owasp.org/www-project-software-component-verification-standard/).

## Best Practices

Follow these practices when introducing and maintaining third-party dependencies in C projects.

### Keep Dependencies Minimal

- Use the C standard library when it provides the required functionality.
- Prefer focused libraries over unnecessarily large frameworks.
- Avoid adding dependencies for trivial operations.
- Remove unused dependencies.
- Consider the maintenance cost of every dependency.

### Manage Resource Ownership

C does not provide automatic resource management. Developers must understand how dependencies allocate, expose, and release resources.

For each API, determine:

- Which function allocates the resource.
- Which function releases it.
- Whether the resource is owned by the application or the library.
- Whether returned pointers remain valid after a function returns.
- Whether the resource can be shared between threads.
- How errors affect resource ownership.

Follow the dependency's documented ownership and cleanup rules.

### Handle Errors Correctly

Do not assume that external library operations always succeed.

- Check function return values.
- Inspect documented error codes.
- Handle allocation and initialization failures.
- Release resources when operations fail.
- Avoid continuing with invalid or partially initialized objects.
- Provide useful error information for debugging.

### Keep Dependencies Updated

- Monitor stable releases.
- Review release notes before upgrading.
- Apply security updates promptly.
- Test compatibility after updates.
- Avoid unreviewed version changes.
- Document any dependency version constraints.

### Isolate Platform-Specific Code

When a dependency behaves differently across operating systems, isolate those differences behind a project-defined interface.

This reduces platform-specific logic throughout the application and makes portability easier to maintain.

### Document Dependencies

Record:

- Dependency name and version.
- Official project URL.
- License.
- Installation requirements.
- Build configuration.
- Runtime requirements.
- Any local modifications.
- Known platform limitations.

Good documentation makes the project easier to build, review, and maintain.

## Testing and Verification

Applications that depend on external libraries require testing beyond checking whether the application compiles.

Verify that the dependency works correctly within the application and across the supported environments.

### Unit Testing

Test individual functions and components that use the dependency.

Verify:

- Expected results.
- Error handling.
- Boundary conditions.
- Invalid input.
- Resource cleanup.
- Failure scenarios.

Testing frameworks such as [Check](https://libcheck.github.io/check/) and [cmocka](https://cmocka.org/) can help organize C unit tests.

### Integration Testing

Integration tests verify that the application and its dependencies work together.

For example, an application using SQLite should test:

- Database initialization.
- Data insertion and retrieval.
- Transaction handling.
- Invalid queries.
- Database errors.
- Resource cleanup.

Test actual dependency behavior rather than relying exclusively on mocked implementations.

### Cross-Platform Testing

Build and test the application using each supported platform and toolchain.

For example:

| Platform | Example Toolchain |
| --- | --- |
| Linux | GCC or Clang |
| macOS | Apple Clang |
| Windows | MSVC or llvm-mingw |

Verify that dependency discovery, compilation, linking, and runtime loading work correctly in each environment.

### Build and Test Automation

Use CMake and CTest to integrate tests into the project's build process.

For example:

```cmake
include(CTest)

if(BUILD_TESTING)
    add_executable(application_tests
        tests/test_main.c
    )

    target_link_libraries(application_tests
        PRIVATE
            application_library
    )

    add_test(
        NAME application_tests
        COMMAND application_tests
    )
endif()
```

This example assumes the project defines an `application_library` target that contains the functionality being tested.

Run the configured test suite with:

```bash
ctest --test-dir build --output-on-failure
```

For more information, consult the [CTest documentation](https://cmake.org/cmake/help/latest/manual/ctest.1.html).

### Debugging and Runtime Analysis

Use development tools to identify memory errors, undefined behavior, and resource-management problems.

Examples include:

- [GDB](https://www.sourceware.org/gdb/): A debugger for inspecting program execution.
- [LLDB](https://lldb.llvm.org/): The LLVM debugger.
- [AddressSanitizer](https://clang.llvm.org/docs/AddressSanitizer.html): Detects memory errors such as out-of-bounds access and use-after-free.
- [UndefinedBehaviorSanitizer](https://clang.llvm.org/docs/UndefinedBehaviorSanitizer.html): Detects several categories of undefined behavior.
- [Valgrind](https://valgrind.org/): Provides dynamic analysis tools, including memory error detection.

These tools complement unit and integration tests. They do not replace them.

For additional guidance, consult the course guides:

- [Testing Guide](testing.md)
- [Sanitizers Guide](sanitizers.md)
- [Secure Coding Guide](secure-coding.md)

## Cross-Platform Considerations

C applications often target Linux, macOS, and Windows. Third-party dependencies can introduce platform-specific requirements that affect portability.

### Linux

- Check whether the dependency is available through the distribution's package manager.
- Verify the required development headers and linker libraries.
- Consider differences between distributions and C library implementations.
- Check shared library dependencies and runtime search paths.

### macOS

- Verify compatibility with the supported macOS versions.
- Check whether the dependency is available through system facilities or a package manager.
- Consider architecture differences, including Apple Silicon and Intel.
- Verify framework and dynamic library requirements.

### Windows

- Confirm compatibility with the selected compiler and toolchain.
- Distinguish between MSVC and MinGW-compatible library formats.
- Verify required runtime libraries and DLL availability.
- Check architecture compatibility, including x64 and ARM64.
- Avoid assuming that a library built for one Windows toolchain can be linked directly with another.

### General Portability Practices

- Use documented APIs rather than undocumented implementation details.
- Keep platform-specific code isolated.
- Prefer dependencies with clearly documented platform support.
- Test builds on all supported target platforms.
- Avoid hardcoded system paths.
- Document platform-specific installation and runtime requirements.

For additional information, consult the [Course Portability Guide](portability.md).

## Summary

Third-party libraries and frameworks extend C applications with reusable functionality for networking, cryptography, databases, multimedia, testing, and other specialized requirements.

A library generally provides functionality that an application calls, while a framework may also establish an application structure and manage parts of its execution flow.

Before introducing a dependency, evaluate its purpose, maintenance status, license, portability, security, performance, and documentation.

Use CMake and suitable dependency-management tools to integrate external software consistently. Track dependency versions, verify sources, manage resource ownership, and test integrations across supported platforms.

The goal is not to use as many libraries as possible. It is to select and maintain the smallest set of reliable dependencies that satisfies the application's requirements.

## Further Reading

The following official documentation provides additional information about the tools and practices discussed in this guide.

### C and Standard Libraries

- [ISO C Standards](https://www.iso.org/standards.html)
- [GNU C Library](https://www.gnu.org/software/libc/)
- [musl libc](https://musl.libc.org/)
- [Microsoft C Runtime Library](https://learn.microsoft.com/en-us/cpp/c-runtime-library/)

### Build Systems and Dependency Management

- [CMake Documentation](https://cmake.org/cmake/help/latest/)
- [CMake FindCURL](https://cmake.org/cmake/help/latest/module/FindCURL.html)
- [CMake FetchContent](https://cmake.org/cmake/help/latest/module/FetchContent.html)
- [pkg-config](https://www.freedesktop.org/wiki/Software/pkg-config/)
- [vcpkg](https://vcpkg.io/)

### Security and Licensing

- [Open Source Initiative - Licenses](https://opensource.org/licenses)
- [Open Source Vulnerabilities](https://osv.dev/)
- [GitHub Security Advisories](https://github.com/advisories)
- [National Vulnerability Database](https://nvd.nist.gov/)
- [CycloneDX](https://cyclonedx.org/)
- [SPDX](https://spdx.dev/)

### Course Guides

- [Build System Guide](build-system.md)
- [C Language Standards](c-language-standards.md)
- [Secure Coding Guide](secure-coding.md)
- [Testing Guide](testing.md)
- [Sanitizers Guide](sanitizers.md)
- [Portability Guide](portability.md)

## Next Steps

Apply these principles when selecting and integrating dependencies into practical C projects. Start with the project's requirements, choose dependencies deliberately, and verify their behavior through automated tests and cross-platform builds.
