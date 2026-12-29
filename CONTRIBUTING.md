# Contributing

Thank you for contributing to the HETFS Cross-platform C Programming course. Contributions improve the accuracy, clarity, portability, and practical value of the course — by correcting errors, improving lessons, adding examples, and updating documentation.

Please read this guide before opening an issue or pull request.

## 1. Ways to Contribute

- Report technical errors, unclear explanations, broken links, or outdated information.
- Improve lessons and best-practice guides.
- Add examples, exercises, and assessment material.
- Improve build instructions, test coverage, and cross-platform compatibility.
- Review proposed changes and provide feedback.

For substantial changes, open an issue first to agree on scope and the intended learning outcome.

## 2. Before You Start

1. Read the [course README](README.md) for the curriculum and current status.
2. Review the relevant lesson, assessment, or [best-practice guide](best-practices/README.md).
3. Check existing issues and pull requests for related work.

Do not assume a planned module, assessment, or feature is already implemented. Keep contributions consistent with the repository's current state.

## 3. Contribution Scope

### Lessons and Learning Material

A lesson should:

- Have a clear learning objective and build on earlier concepts.
- Explain technical terms before relying on them.
- Use accurate, standards-compliant C examples.
- Explain important errors, limitations, and edge cases.
- Avoid introducing advanced concepts before learners have the necessary foundation.

Use **C17** as the baseline for foundational material. Introduce C23 features progressively and clearly identify any example that requires C23, a compiler extension, an OS API, or an external dependency.

Keep filenames and links consistent with the existing module structure.

### Code Examples

Code examples should:

- Compile with the language standard stated in the lesson.
- Prefer portable ISO C when platform-specific functionality is not required.
- Use descriptive names and consistent formatting.
- Check return values, validate input, and handle errors.
- Manage memory and resources correctly.
- Avoid undefined behavior and unnecessary compiler extensions.
- Include required headers and enough context to understand the example.

For C17 examples:

```bash
clang -std=c17 -Wall -Wextra -Wpedantic main.c -o program
```

For C23 examples, state the requirement and verify that the compiler supports the specific features used. Do not present POSIX interfaces, Windows APIs, compiler extensions, or third-party library functionality as part of ISO C.

### Documentation

Documentation should be technically accurate, clear, well-structured, consistent with existing terminology, and linked to authoritative references. Use official documentation for language standards, compilers, build tools, libraries, and platform APIs whenever possible.

### Best-Practice Guides

Changes to best-practice guides should:

- Follow the C17 baseline and progressive C23 policy.
- Prefer portable code and identify platform-specific behavior.
- Apply the repository's coding-style conventions.
- Include testing and failure-handling considerations.
- Document external dependencies.

## 4. C Coding Conventions

Follow the [C Coding Style](best-practices/coding-style.md) guide and the repository's `.clang-format` configuration. The main conventions are:

- Four spaces for indentation, lines within about 80 characters.
- `snake_case` for variables and functions; `UPPER_SNAKE_CASE` for macros and enumerators.
- Braces for all control structures, including single-statement bodies.
- Descriptive names and focused functions; avoid unnecessary global state.
- Comments that explain intent rather than restating the code.

Format changed C files with ClangFormat:

```bash
clang-format -i path/to/file.c
clang-format --dry-run --Werror path/to/file.c
```

Formatting does not replace code review or testing.

## 5. Build and Test

Test the changes you make. The required checks depend on the type and scope of the contribution.

### C Code

Compile changed examples with the standard they claim to support:

```bash
clang -std=c17 -Wall -Wextra -Wpedantic -c path/to/file.c
```

For complete programs, compile and run with representative inputs, checking normal, boundary, invalid, and failure cases where applicable.

### CMake Projects

For projects containing `CMakeLists.txt`:

```bash
cmake -S . -B build -G Ninja \
  -DCMAKE_C_COMPILER=clang \
  -DCMAKE_BUILD_TYPE=Debug
cmake --build build
ctest --test-dir build --output-on-failure
```

Run these from the relevant project directory using a compiler appropriate for your platform. CTest runs only registered tests.

### Documentation

For documentation-only changes:

- Check Markdown structure and code fences.
- Verify relative links and file paths.
- Check commands and examples for accuracy.

Do not report a test as passing unless you actually ran it. If a required platform or tool is unavailable, state that limitation in the pull request.

See the [Testing guide](best-practices/testing.md) and [Build System guide](best-practices/build-system.md) for more detail.

## 6. Cross-Platform Compatibility

Linux, macOS, and Windows are the intended target platforms for Modules 01–04. Do not claim support on a platform unless the relevant code has been built and tested there.

The intended toolchains are:

| Platform | Toolchain |
|---|---|
| Linux | Clang |
| macOS | Apple Clang |
| Windows | llvm-mingw |

When a contribution depends on a platform-specific API, compiler feature, or external library:

1. Identify the dependency and explain why it is required.
2. Document supported platforms and limitations.
3. Provide a portable alternative when appropriate.
4. Verify behavior on platforms for which support is claimed.

See the [Portability guide](best-practices/portability.md).

## 7. Third-Party Dependencies

Do not add a third-party dependency without a clear technical or educational reason. Before proposing one, consider:

- Whether the C standard library or existing functionality is enough.
- Whether the dependency is actively maintained.
- Its license and compatibility with this repository's license.
- Its security history and update process.
- Its supported platforms and toolchains.
- Its build and distribution requirements.

Document new dependencies and the reason for using them. Follow the [Third-Party Libraries and Frameworks guide](best-practices/third-party-libraries-and-frameworks.md).

## 8. Git Workflow

Use a focused branch for each contribution. Avoid combining unrelated changes in one pull request.

```bash
git switch main
git pull --ff-only
git switch -c docs/improve-file-handling

# Make changes, then inspect and test
git status --short
git diff --check
git diff

git add path/to/changed-file
git commit -m "Improve file handling lesson"
git push -u origin docs/improve-file-handling
```

Use clear commit messages and keep each commit focused. For lesson additions, follow the existing module-specific commit-message convention.

Do not commit build directories, executables, temporary files, editor artifacts, or generated output unless the project explicitly requires them.

## 9. Pull Requests

Open a pull request against the repository's `main` branch. A pull request should:

- Explain the problem or learning need.
- Summarize what changed and identify affected modules, lessons, or projects.
- Link related issues.
- List the checks you ran and their results.
- State any platform or toolchain limitations.

Before submitting, confirm that:

- [ ] The change addresses the stated problem.
- [ ] Existing content and links remain valid.
- [ ] Code examples use the stated C standard.
- [ ] Formatting follows repository conventions.
- [ ] Relevant builds and tests pass.
- [ ] Platform support claims are backed by verification.
- [ ] New dependencies and limitations are documented.
- [ ] No unrelated files or generated artifacts are included.
- [ ] The pull request description accurately reports the work performed.

A maintainer may request changes, clarification, or additional tests before a contribution is accepted.

## 10. Reporting Bugs and Suggesting Improvements

For a bug report, include:

- A concise title.
- The affected file, lesson, or project.
- Expected and actual behavior.
- Steps to reproduce the problem.
- Relevant compiler, operating-system, and tool versions.
- A minimal code example or error output where applicable.

For a course or documentation suggestion, explain the learning problem, proposed improvement, and how it fits the curriculum.

Do not include passwords, access tokens, private keys, or other secrets in issues, logs, screenshots, or pull requests. Report security-sensitive problems privately through GitHub's repository security reporting features when available.

## 11. Review and Acceptance

Contributions are reviewed for:

- Technical correctness.
- Educational value and appropriate learning progression.
- Standards compliance and portability.
- Readability and consistency.
- Test quality and verification evidence.
- Documentation accuracy.
- Dependency and licensing implications.

A pull request does not guarantee that the proposed change will be merged.

## 12. License

By submitting a contribution, you agree that it will be distributed under the repository's [GNU General Public License v3.0](LICENSE), consistent with the project's licensing terms.

You are responsible for ensuring that you have the right to contribute the material you submit. Do not submit material you do not have permission to license under the project's terms.

Thank you for helping make C programming education more accurate, practical, and accessible.
