# ModRM

**ModRM** class is the representation of a Mod R/M byte. 
Objects of this class is usually retrieved as part of an [Instr](Instr) object. 

<br>

## Table of Contents

- [Constructor](#constructor)
- [Properties](#properties)
- [Functions](#functions)
	- [update](#update)
	- [getReg](#getreg)
	- [toString](#toString)

<br>

## Constructor

For construction, we need the individual parts that form the Mod R/M byte, which then become properties.
Alternatively the constructor can be called with the Mod R/M byte (number or hex string) itself to extract the parts.

*Syntax:*
```javascript
new ModRM(mode, regop, regmem)
new ModRM(byte)
```

Once the object is created, the following properties & functions become available.

<br>

## Properties

| Property name | Description |
| ------------- | ----------- |
| **`Mode`**    | Mode number. Values are one of the following: <br> 0 => Ptr with no displacement.<br> 1 => Ptr with byte displacement.<br> 2 => Ptr with dword/word displacement.<br> 3 => Both arguments are [Register]. |
| **`RegO`**    | Either a [Register], it's [Index] or an operation number (between 0 and 7). |
| **`RegM`**    | Either a [Register], it's [Index] or a memory operand indicator. |
| **`Data`**    | The complete Mod R/M byte as a number or hex string depending on how the object was constructed. |

<br>

## Functions
  
### <u>update</u>

Allows for modification of the object's members and update the **`Data`** member.
Use `null` for keeping any member intact.

*Syntax:*
```javascript
<obj>.update(mode, regop, regmem)
```

| Argument     | Description |
| :-------     | :---------- |
| **`mode`**   | The new **`Mode`** value. If `null`, the existing **`Mode`** is kept intact. |
| **`regop`**  | The new **`RegO`** register/value. If `null`, the existing **`RegO`** is kept intact. |
| **`regmem`** | The new **`RegM`** register/value. If `null`, the existing **`RegM`** is kept intact. |

<br>

### <u>getReg</u>

Retrieves the `RegMem` and `RegOp` members as [Register] objects. Works best when the **ModRM** object is part of an extracted [Instr](Instr).

*Syntax:*
```javascript
<obj>.getReg(section, [bitsize])
```

| Argument     | Description |
| :-------     | :---------- |
| **`section`** | Should be either `M` for `RegMem` or `O` for `RegOp` |
| **`bitsize`** | Optional bit size of the register. Default is `32` |

<br>

>***Returns:** Either the estimated/extracted register or `null` in case something went wrong*

<br>

### <u>toString</u>

Override of `toString` function for obtaining all the details of the object as a string. Useful for debugging.

*Syntax;*
```javascript
<obj>.toString()
```

This function is automatically invoked when the object is used in a string context. For e.g. with the [Debug](Scripted-Loggers#Debug) function.

<br>

[**Return to top**](#table-of-contents)

<br>


## Further reading

- [SIBase](SIBase)
- [Inbuilt API](Inbuilt-API)
- [Scripted API](Scripted-API)
- [Writing scripts](Writing-Scripts)

[Register]: Register
[Index]: Register#properties