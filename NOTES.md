# Fuzzgoat Development Notes

## Overview
JSON parser fuzzing project.

## Known Issues

### Memory Management Bugs
These test cases expose memory handling problems:

| Test Case | Error | Type |
|-----------|-------|------|
| `input-files/emptyArray` | `free(): double free detected in tcache 2` | Double-free |
| `input-files/emptyString` | `free(): invalid pointer` | Invalid pointer |
| `input-files/oneByteString` | `Segmentation fault` | Heap corruption |
| `input-files/validObject` | `Segmentation fault` | Heap corruption |

## Compiles worning

**Version:** `Ubuntu clang version 19.1.7`

```console
main.c:78:11: warning: enumeration value 'json_null' not handled in switch [-Wswitch]
   78 |   switch (value->type) {
      |           ^~~~~~~~~~~
main.c:71:7: warning: unused variable 'j' [-Wunused-variable]
   71 |   int j;
      |       ^
fuzzgoat.c:89:57: warning: unused parameter 'user_data' [-Wunused-parameter]
   89 | static void *default_alloc(size_t size, int zero, void *user_data) {
      |                                                         ^
fuzzgoat.c:93:43: warning: unused parameter 'user_data' [-Wunused-parameter]
   93 | static void default_free(void *ptr, void *user_data) { free(ptr); }
      |                                           ^
```

**Analysis:** Compilation with Clang with all warnings enabled allowed finding the same errors as with GCC.

## Clang-tidy

**Version:** `Ubuntu LLVM version 14.0.0`

### main.c

Ran `clang-tidy main.c --checks=*` to perform comprehensive static analysis.

**Key Findings (Actionable):**

1. **Uninitialized Variables** - Fixed
   - Variables declared without initialization
   - Could lead to undefined behavior if used before assignment
   - Fixed by initializing all variables at declaration

2. **Narrowing Conversions** - Fixed
   - Loop variables typed as `int` but comparing with `unsigned int` (.length)
   - Could cause issues with large values
   - Fixed by changing loop counters to `unsigned int`

3. **Multiple Declarations Per Statement** - Fixed
   - Multiple variables declared in single statement reduces readability
   - Fixed by separating or inlining declarations

4. **Type Mismatch** - Fixed
   - `file_size` declared as `int` but assigned from `st_size` (type `__off_t`/`long`)
   - Changed to `long` and updated format specifier to `%ld`

5. **Missing Close-on-Exec Flag** - Fixed
   - `fopen()` mode "rt" updated to "rte" for O_CLOEXEC
   - Better resource management in case of spawned processes

**Findings (Ignored - Not Applicable):**

- **llvmlibc-restrict-system-libc-headers**: System includes not allowed
  - Only relevant for libc/embedded development

- **altera-unroll-loops**: Loop unrolling pragma suggestions
  - FPGA-specific optimizations, not relevant for CPU code

- **misc-no-recursion**: Recursive function calls detected
  - Intentional design for JSON tree traversal

- **cert-err33-c**: Unchecked return values (fprintf, fclose)
  - Acceptable for simple utility programs

- **concurrency-mt-unsafe**: Thread safety warnings
  - Program is single-threaded

- **readability-identifier-length**: Variable names too short
  - Conventional C style (e.g., `fp` for file pointer)

**Summary:**

Clang-tidy found several code quality issues related to initialization, type safety, and modern C practices. All actionable issues were fixed. The tool did NOT detect the critical bugs (NULL pointer dereference, buffer overflow) that were found by Cppcheck and AddressSanitizer, demonstrating that multiple analysis tools complement each other.

After fixes, only non-applicable warnings remain (3315 total warnings, 3293 from system headers).
