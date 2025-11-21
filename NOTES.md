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
