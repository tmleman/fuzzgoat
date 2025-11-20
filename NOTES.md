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
