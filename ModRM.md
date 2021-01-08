# ModRM

**ModRM** class is a representation for the Mod R/M byte. Instead of creating directly, objects of this class is usually retrieved as part of an [Instr](Instr) object.  
Once created all the objects have the following properties & functions.

## Table of Contents

- [Constructor](#constructor)
- [Properties](#properties)
- [Functions](#functions)

## Constructor

If you wish to create a new object, you can use the following function:
- **ModRM.FromParts(mode, regop, regm)**

## Properties

| Property name | Description |
| ------------- | ----------- |
| **`Mode`**    | Mode number, valid values are:<br> 0 => Ptr with no displacement.<br> 1 => Ptr with byte displacement.<br> 2 => Ptr with dword/word displacement.<br> 3 => [Register] only. |
| **`RgOp`**    | Either [Register], its **`Index`** or operational code. |
| **`RegM`**    | Either [Register], its **`Index`** or memory operand indicator |

## Functions

- **\<obj\>.needSIB()**  
  *Checks whether current ModRM needs a SIB byte after it.*  
  <br>
  
- **\<obj\>.toString()**  
  *Override for toString for displaying all the details of the object. Useful for debugging.*  

[Register]: Register
