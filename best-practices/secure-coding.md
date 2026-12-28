# Secure and Defensive C

Rules for handling data and resources safely in all course programs. See also the [coding style](coding-style.md).

## Validate Input

Treat all external input as untrusted: check its format, range, and length. Read a line, then convert and check it.

```c
#include <errno.h>
#include <limits.h>
#include <stdbool.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

bool read_int(FILE *stream, int *out)
{
    char line[64];
    if (fgets(line, sizeof line, stream) == NULL) {
        return false;
    }
    if (strchr(line, '\n') == NULL && !feof(stream)) {
        return false; // Line too long
    }

    char *end;
    errno = 0;
    long value = strtol(line, &end, 10);
    if (end == line || (*end != '\n' && *end != '\0')) {
        return false;
    }
    if (errno == ERANGE || value < INT_MIN || value > INT_MAX) {
        return false;
    }
    *out = (int)value;
    return true;
}
```

After a "too long" result, the rest of the line is still unread. Stop or discard it.

## Stay Within Bounds

- Check an index before using it: `index < count`, and also `index >= 0` for signed types.
- Pass each buffer's size along with its pointer.
- Never use `gets`. Avoid `strcpy` and `sprintf` when the length isn't proven; `snprintf` limits output, so check for truncation.
- Never pass input as a format string: use `printf("%s", text)`, not `printf(text)`.

## Manage Memory

- Check that `count * sizeof *items` cannot overflow, then check the allocation.
- Never use memory after freeing it, or free it twice.
- Decide which code owns and frees each allocation.

```c
if (count == 0 || count > SIZE_MAX / sizeof(int)) {
    return false;
}
int *values = malloc(count * sizeof *values);
if (values == NULL) {
    return false;
}
// Use values
free(values);
```

`SIZE_MAX` is in `<stdint.h>`.

## Handle Errors

Check every call that can fail, including `fclose` after writing. Don't use a resource you failed to acquire, and release what you did acquire. Error messages must not expose secrets.

## Avoid Undefined Behavior

Undefined behavior means the C standard sets no requirements on the result. Common causes: out-of-bounds access, invalid pointers, uninitialized variables, division by zero, and signed overflow.

Check arithmetic before performing it:

```c
bool checked_add(int a, int b, int *out)
{
    if ((b > 0 && a > INT_MAX - b) || (b < 0 && a < INT_MIN - b)) {
        return false;
    }
    *out = a + b;
    return true;
}
```

## Least Privilege

Request only the permissions and resources the program needs. Validate file paths that come from input.

## Verify

Run tests with sanitizers, enabled by default in Linux and macOS builds. Sanitizers find only problems on code paths that run, so also review the code.

## References

- [SEI CERT C Coding Standard](https://wiki.sei.cmu.edu/confluence/display/c)
- [Common Weakness Enumeration](https://cwe.mitre.org/)
- [OWASP Secure Coding Practices](https://owasp.org/www-project-secure-coding-practices-quick-reference-guide/)
