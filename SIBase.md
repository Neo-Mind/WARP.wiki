# SIBase

**SIBase** class is a representation for a SIB byte (\[S*I + B\]). Just like [ModRM](ModRM), objects of this class is usually retrieved as part of an [Instr](Instr) object.  
Once created all the objects have the following properties & functions.

## Table of Contents

- [Properties](#properties)
- [Functions](#functions)

## Properties

| Property name | Description |
| ------------- | ----------- |
| **`Scale`** | Can be one of `1` , `2` , `4` or `8` |
| **`Index`** | Index [Register] or its **`Index`** |
| **`Base`**  | Base [Register] or its **`Index`** |

## Functions
  
- **\<obj\>.toString()**  
  *Override for toString for displaying all the details of the object. Useful for debugging.*  

To create a new object, you can use the following function.  
**SIBase.FromParts(scale, index, base)**

[Register]: Register
