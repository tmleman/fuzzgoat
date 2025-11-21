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

## Compiles worning:

**GCC** version: `gcc (Ubuntu 11.4.0-1ubuntu1~22.04.2) 11.4.0`

```console
main.c: In function ‘process_value’:
main.c:83:9: warning: enumeration value ‘json_null’ not handled in switch [-Wswitch]
   83 |         switch (value->type) {
      |         ^~~~~~
main.c:76:13: warning: unused variable ‘j’ [-Wunused-variable]
   76 |         int j;
      |             ^
fuzzgoat.c: In function ‘default_alloc’:
fuzzgoat.c:78:60: warning: unused parameter ‘user_data’ [-Wunused-parameter]
   78 | static void * default_alloc (size_t size, int zero, void * user_data)
      |                                                     ~~~~~~~^~~~~~~~~
fuzzgoat.c: In function ‘default_free’:
fuzzgoat.c:83:46: warning: unused parameter ‘user_data’ [-Wunused-parameter]
   83 | static void default_free (void * ptr, void * user_data)
      |                                       ~~~~~~~^~~~~~~~~
fuzzgoat.c: In function ‘json_parse_ex’:
fuzzgoat.c:841:25: warning: this statement may fall through [-Wimplicit-fallthrough=]
  841 |                      if (flags & flag_need_comma)
      |                         ^
fuzzgoat.c:847:19: note: here
  847 |                   default:
      |                   ^~~~~~~
```

**Analysis:** GCC warnings did not detect the memory vulnerabilities. Suggests memory bugs are logic-level issues, not compiler-detectable patterns.

## Address Sanitizer

Notes about results from testing the fuzzgoat build with AddressSanitizer enabled. Testing was performed using file `test.json`.

**Test Input:** `test.json` (186 bytes)

### 1. Heap Buffer Overflow (Off-by-One)

```console
==119475==ERROR: AddressSanitizer: heap-buffer-overflow on address 0x5100000000fa at pc 0x7ef874840c12 bp 0x7ffd2fadfd90 sp 0x7ffd2fadf538
READ of size 187 at 0x5100000000fa thread T0
    #0 0x7ef874840c11 in __interceptor_puts ../../../../src/libsanitizer/sanitizer_common/sanitizer_common_interceptors.inc:1286
    #1 0x64d9ba78be58 in main (/home/tmleman/work/repos/fuzzgoat/fuzzgoat_ASAN+0x3e58)
    #2 0x7ef874429d8f in __libc_start_call_main ../sysdeps/nptl/libc_start_call_main.h:58
    #3 0x7ef874429e3f in __libc_start_main_impl ../csu/libc-start.c:392
    #4 0x64d9ba78b4c4 in _start (/home/tmleman/work/repos/fuzzgoat/fuzzgoat_ASAN+0x34c4)

0x5100000000fa is located 0 bytes to the right of 186-byte region [0x510000000040,0x5100000000fa)
allocated by thread T0 here:
    #0 0x7ef8748b4887 in __interceptor_malloc ../../../../src/libsanitizer/asan/asan_malloc_linux.cpp:145
    #1 0x64d9ba78bc9e in main (/home/tmleman/work/repos/fuzzgoat/fuzzgoat_ASAN+0x3c9e)
    #2 0x7ef874429d8f in __libc_start_call_main ../sysdeps/nptl/libc_start_call_main.h:58

SUMMARY: AddressSanitizer: heap-buffer-overflow ../../../../src/libsanitizer/sanitizer_common/sanitizer_common_interceptors.inc:1286 in __interceptor_puts
Shadow bytes around the buggy address:
  0x0a207fff7fc0: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
  0x0a207fff7fd0: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
  0x0a207fff7fe0: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
  0x0a207fff7ff0: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
  0x0a207fff8000: fa fa fa fa fa fa fa fa 00 00 00 00 00 00 00 00
=>0x0a207fff8010: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00[02]
  0x0a207fff8020: fa fa fa fa fa fa fa fa fa fa fa fa fa fa fa fa
  0x0a207fff8030: fa fa fa fa fa fa fa fa fa fa fa fa fa fa fa fa
  0x0a207fff8040: fa fa fa fa fa fa fa fa fa fa fa fa fa fa fa fa
  0x0a207fff8050: fa fa fa fa fa fa fa fa fa fa fa fa fa fa fa fa
  0x0a207fff8060: fa fa fa fa fa fa fa fa fa fa fa fa fa fa fa fa
Shadow byte legend (one shadow byte represents 8 application bytes):
  Addressable:           00
  Partially addressable: 01 02 03 04 05 06 07 
  Heap left redzone:       fa
  Freed heap region:       fd
  Stack left redzone:      f1
  Stack mid redzone:       f2
  Stack right redzone:     f3
  Stack after return:      f5
  Stack use after scope:   f8
  Global redzone:          f9
  Global init order:       f6
  Poisoned by user:        f7
  Container overflow:      fc
  Array cookie:            ac
  Intra object redzone:    bb
  ASan internal:           fe
  Left alloca redzone:     ca
  Right alloca redzone:    cb
  Shadow gap:              cc
==119475==ABORTING
```

**Root Cause:** In `main.c`, line ~156, `printf("%s\n", file_contents)` expects a null-terminated string. The buffer was allocated with exactly `file_size` bytes without space for the null terminator, causing `printf()` to read 1 byte past the buffer boundary.

### 2. Segmentation Fault in Object Cleanup

**Test Input:** `input-files/validObject` containing `{"":0}`

```console
AddressSanitizer:DEADLYSIGNAL
=================================================================
==427464==ERROR: AddressSanitizer: SEGV on unknown address (pc 0x5e6f14488ae1 bp 0x7ffe8fcb9440 sp 0x7ffe8fcb9420 T0)
==427464==The signal is caused by a READ memory access.
==427464==Hint: this fault was caused by a dereference of a high value address (see register values below).  Dissassemble the provided pc to learn which register was used.
    #0 0x5e6f14488ae1 in json_value_free_ex (/home/tmleman/work/repos/fuzzgoat/fuzzgoat_ASAN+0x4ae1)
    #1 0x5e6f1448e24d in json_value_free (/home/tmleman/work/repos/fuzzgoat/fuzzgoat_ASAN+0xa24d)
    #2 0x5e6f14487f78 in main (/home/tmleman/work/repos/fuzzgoat/fuzzgoat_ASAN+0x3f78)
    #3 0x75e88f229d8f in __libc_start_call_main ../sysdeps/nptl/libc_start_call_main.h:58
    #4 0x75e88f229e3f in __libc_start_main_impl ../csu/libc-start.c:392
    #5 0x5e6f144874c4 in _start (/home/tmleman/work/repos/fuzzgoat/fuzzgoat_ASAN+0x34c4)

AddressSanitizer can not provide additional info.
SUMMARY: AddressSanitizer: SEGV (/home/tmleman/work/repos/fuzzgoat/fuzzgoat_ASAN+0x4ae1) in json_value_free_ex
==427464==ABORTING
```

**Root Cause:** Off-by-one array access in `json_value_free_ex()` due to incorrect operator precedence. Post-decrement (`length--`) uses the current value before decrementing, causing out-of-bounds access.

**Location:** `fuzzgoat.c:264`
```c
value = value->u.object.values [value->u.object.length--].value;
```

**Problem:** If `length = 1`, this accesses `values[1]` (out of bounds), then decrements to 0.
