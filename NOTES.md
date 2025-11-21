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

## Cppcheck

### Main

#### version 2.7

**1. Null Pointer Dereference** (Error/Warning)

```txt
main.c:138:24: warning: Either the condition 'fp==NULL' is redundant or there is possible null pointer dereference: fp. [nullPointerRedundantCheck]
                fclose(fp);
                       ^
main.c:136:16: note: Assuming that condition 'fp==NULL' is not redundant
        if (fp == NULL) {
               ^
main.c:138:24: note: Null pointer dereference
                fclose(fp);
                       ^
main.c:138:24: error: Null pointer dereference [nullPointer]
                fclose(fp);
                       ^
```

**2. Unused Variable** (Style)

```txt
main.c:76:13: style: Unused variable: j [unusedVariable]
        int j;
            ^
```

#### version 2.16.2

**1. Const-Correctness** (Style)

```txt
main.c:114:20: style: Variable 'json' can be declared as pointer to const [constVariablePointer]
        json_char* json;
                   ^
```