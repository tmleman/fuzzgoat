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

### fuzzgoat.c

Ran `clang-tidy fuzzgoat.c --checks=*` to perform comprehensive static analysis.

**Key Findings (Actionable):**

1. **Null Pointer Dereference** - Intentional Vulnerability
   - Line 296: Dereferencing intentionally NULL pointer in string handling
   - **Detected by clang-tidy!** This is one of the intentional bugs for fuzzing
   - Status: Keep as-is (documented vulnerability)

2. **Uninitialized Variables** - Fixed
   - Variables `value` and `values_size` in `new_value()` function
   - Variables `cur_value` in `json_value_free_ex()` function
   - Fixed by initializing at declaration

3. **Function Complexity** - Acknowledged
   - `json_parse_ex()` has cognitive complexity of 637 (threshold 25)
   - Large state machine for JSON parsing - inherent complexity
   - Refactoring would require major redesign

4. **Struct Padding/Alignment** - Noted
   - `json_state` struct has excessive padding (88 bytes, optimal 24 bytes)
   - `json_object_entry` and `json_value` structs could be more efficient
   - FPGA optimization suggestions (altera-struct-pack-align)
   - Status: Acceptable for this use case, performance not critical

5. **Swappable Parameters** - Noted
   - `default_free(void *ptr, void *user_data)` - adjacent similar-type parameters
   - `new_value()` - multiple `json_value **` parameters could be swapped
   - Status: Acceptable - parameter names are clear

**Findings (Ignored - Not Applicable):**

- **llvmlibc-restrict-system-libc-headers**: System includes not allowed (4 warnings)
  - `ctype.h`, `math.h`, `stdio.h`, `string.h`
  - Only relevant for libc/embedded development

- **hicpp-signed-bitwise**: Signed integer with bitwise operators (14 warnings)
  - Flag constants using `1 << N` pattern
  - Common C idiom, safe for flag operations

- **cppcoreguidelines-avoid-magic-numbers**: Magic numbers (hex values)
  - Hex digit values (0x0A through 0x0F, 0xFF)
  - Self-documenting in context of hex parsing

- **google-readability-braces-around-statements**: Missing braces
  - Single-statement if/for without braces
  - Style preference, code is clear as-is

- **altera-unroll-loops**: Loop unrolling suggestions
  - FPGA-specific, not relevant

- **altera-id-dependent-backward-branch**: ID-dependent loops
  - FPGA-specific performance warnings

- **readability-identifier-length**: Short parameter names
  - Single-letter parameters like 'c' in `hex_value()`

**Summary:**

Clang-tidy found 4950 warnings total, but most are style preferences or platform-specific (FPGA) optimizations. The tool **successfully detected the intentional null pointer dereference vulnerability** at line 296, which is a documented bug for fuzzing purposes. 

Key differences from main.c analysis:
- Much higher complexity (637 vs ~10) due to parser state machine
- More struct optimization suggestions
- **Actually detected one of the intentional vulnerabilities**

After considering actionable items, the critical bugs (off-by-one array access, buffer overflow) were still not detected, showing clang-tidy's limitations with logic errors.

### fuzzgoat.h

Ran `clang-tidy fuzzgoat.h --checks=*` for header file analysis.

**Key Findings:**

1. **Reserved Identifiers** - Style Issue
   - Header guard `_JSON_H` uses reserved identifier (starts with underscore)
   - Struct names `_json_value`, `_json_object_entry` use reserved identifiers
   - Recommendation: Use non-reserved names, but common in C libraries

2. **Header Guard Style** - Noted
   - Should follow format: `HOME_TMLEMAN_WORK_REPOS_FUZZGOAT_FUZZGOAT_H`
   - Current `_JSON_H` is shorter and more readable
   - Status: Acceptable - common convention

3. **Struct Padding/Alignment** - Same as fuzzgoat.c
   - Same FPGA-specific optimization suggestions
   - Not actionable for this project

**Summary:**

2405 warnings generated, 2385 suppressed (system headers). Remaining warnings are mostly style preferences regarding identifier naming conventions. No critical issues found.

**Overall Clang-tidy Analysis:**

Clang-tidy proved most valuable for:
- Finding uninitialized variables
- Detecting type mismatches and narrowing conversions
- **Detecting one intentional vulnerability (null pointer dereference)**

However, it missed:
- Off-by-one array access (operator precedence bug)
- Buffer overflow (missing null terminator)
- Use-after-free vulnerabilities

This confirms that **multiple analysis tools are essential** - each tool has different strengths and blind spots.

## Address Sanitizer

**Version:** `Ubuntu clang version 19.1.7` with `-fsanitize=address`

Testing with AddressSanitizer (ASan) using Clang produced the same critical memory safety findings as when using GCC with ASan. This demonstrates that AddressSanitizer's effectiveness is independent of the compiler used.

**Key Findings:**

Both Clang-ASan and GCC-ASan detected:
- Heap buffer overflow (off-by-one error in `main.c`)
- Segmentation fault in `json_value_free_ex()` (off-by-one array access)
- Use-after-free and double-free vulnerabilities
- Invalid pointer dereferences

**Conclusion:**

AddressSanitizer provides consistent and reliable runtime memory error detection across different compiler toolchains. The choice between Clang and GCC for ASan is primarily a matter of preference or environment constraints - both are equally effective at catching memory safety bugs.

For this project, both compiler+ASan combinations caught bugs that static analysis tools (Cppcheck, clang-tidy) missed, reinforcing the importance of runtime analysis for memory corruption detection.