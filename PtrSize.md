# PtrSize

**PtrSize** class is a representation of the data size for Memory Pointers. All the common data sizes have been created as objects using this class.  
So you do not usually create new instances of this class.

## Table of Contents

- [Available Objects](#available-objects)
- [Properties](#properties)
- [Functions](#functions)

## Available Objects

Normally **OpData** automatically determines the required bitsize even without explicitly specifying one of these.
However, in some cases we need to override the size determined.

| Name           | Bit size |
| :------------- | -------: |
| **BYTE_PTR**   |        8 |
| **WORD_PTR**   |       16 |
| **DWORD_PTR**  |       32 |
| **QWORD_PTR**  |       64 |
| **TBYTE_PTR**  |       80 |
| **DQWORD_PTR** |      128 |

## Properties
All the objects listed above contain the following properties.

| Property name | Description |
| ------------- | ----------- |
| **`Value`**   | The underlying value aka the data size in bits |

## Functions
All the objects have these functions as well.

- **\<obj\>.toString()**  
  *Override for toString for returning the underlying **Value**. Useful for debugging.*  
  <br>
