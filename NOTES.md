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

### Fuzzgout

#### version 2.7

**1. Format String Type Mismatches** (38 Warnings)

Multiple instances of `%d` format specifier used with `unsigned int` arguments. Should use `%u` instead.

Example locations: Lines 401, 427, 444, 573, 589, 594, 609, 627, 646, 662, 677, 803, 823, 848, 866, 903, 919, 945, 1031, 1041

**2. Null Pointer Dereference** (Error) - Intentional Vulnerability

```txt
fuzzgoat.c:298:30: error: Null pointer dereference: null_pointer [nullPointer]
              printf ("%d", *null_pointer);
                             ^
fuzzgoat.c:297:36: note: Assignment 'null_pointer=NULL', assigned value is 0
              char *null_pointer = NULL;
                                   ^
```

**3. Function Argument Naming Inconsistency** (Style - Inconclusive)

```txt
fuzzgoat.c:345:36: style: inconclusive: Function 'json_parse_ex' argument 4 names different: declaration 'error' definition 'error_buf'. [funcArgNamesDifferent]
```

**4. Calculation Precedence** (Style)

```txt
fuzzgoat.c:950:52: style: Clarify calculation precedence for '&' and '?'. [clarifyCalculation]
                      (flags & flag_num_e_negative ? - num_e : num_e));
                                                   ^
```

**5. Unused Functions** (2 Style Warnings)

```txt
fuzzgoat.c:1070:0: style: The function 'json_parse' is never used. [unusedFunction]
fuzzgoat.c:1076:0: style: The function 'json_value_free' is never used. [unusedFunction]
```

#### version 2.16.2

All findings from version 2.7, plus:

**6. Const Callback Parameter** (Style)

```txt
fuzzgoat.c:78:60: style: Parameter 'user_data' can be declared as pointer to const. However it seems that 'default_alloc' is a callback function [constParameterCallback]
static void * default_alloc (size_t size, int zero, void * user_data)
                                                           ^
```

**7. Const Variable Pointer** (Style)

```txt
fuzzgoat.c:297:21: style: Variable 'null_pointer' can be declared as pointer to const [constVariablePointer]
              char *null_pointer = NULL;
                    ^
```

**8. Const Function Parameter** (Style)

```txt
fuzzgoat.c:342:45: style: Parameter 'settings' can be declared as pointer to const [constParameterPointer]
json_value * json_parse_ex (json_settings * settings,
                                            ^
```
