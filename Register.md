# Register

**Register** class is a representation of all the various CPU registers. Most of the known CPU registers have already been created as objects using this class.

So generally you use those, instead of creating new instances of this class.

## Table of Contents

- [Available registers](#available-registers)
	- [General 32 bit](#general-32-bit)
	- [General 16 bit](#general-16-bit)
	- [General 8 bit](#general-8-bit)
	- [FPU Stack](#fpu-stack)
	- [MMX](#mmx)
	- [SSE](#sse)
- [Properties](#properties)
- [Functions](#member-functions)
	- [is](#is)
	- [isPlaceHolder](#isPlaceHolder)
	- [isAcc](#isAcc)
	- [toString](#toString)
- [IsReg](#isreg)

<br>

## Available registers

The following instances are available as of now. Each category has 8 registers and a placeholder register.
The placeholders are utilized in hex code where you only know the register's bitwidth.
For e.g. `R16` can represent any of the 8 general purpose 16 bit registers.

### <u>General 32 bit</u>

These are the most commonly used registers in every code you see. 

The first 4 are called Data Registers, the middle 2 are Pointer registers and the last 2 are Index registers.

0. **`EAX`**
1. **`ECX`**
2. **`EDX`**
3. **`EBX`**
4. **`ESP`**
5. **`EBP`**
6. **`ESI`**
7. **`EDI`**

>*Placeholder: **`R32`***

<br>

### <u>General 16 bit</u>

These are the lower halves of the [General purpose 32 bit registers](#general-32-bit) listed above.

The last two are often used for index addressing (**Source Index & Destination Index** for string operations). 

0. **`AX`**
1. **`CX`**
2. **`DX`**
3. **`BX`**
4. **`SP`**
5. **`BP`**
6. **`SI`**
7. **`DI`**

>*Placeholder: **`R16`***

<br>

### <u>General 8 bit</u>
These are the upper and lower halves of the first 4 [General purpose 16 bit registers](#general-16-bit) listed above (i.e. lower parts of the Data registers).

0. **`AL`**
1. **`CL`**
2. **`DL`**
3. **`BL`**
4. **`AH`**
5. **`CH`**
6. **`DH`**
7. **`BH`**

>*Placeholder: **`R8`***

<br>

### <u>FPU Stack</u>

All the FPU stack registers have the ST prefix with their respective indices as suffix.

0. **`ST0`**
1. **`ST1`**
2. **`ST2`**
3. **`ST3`**
4. **`ST4`**
5. **`ST5`**
6. **`ST6`**
7. **`ST7`**

>*Placeholder: **`ST$`***

There is also an **ST** function available if you want to access them with their indices indirectly.
For e.g. `ST(idx)` where idx = 2 will give you `ST2`

<br>

### <u>MMX</u>

MMX is a supplemental instruction set introduced in 1996. Most of these are Single Instruction, Multiple Data.
To support these there are eight 64-bit registers available. 

0. **`MM0`**
1. **`MM1`**
2. **`MM2`**
3. **`MM3`**
4. **`MM4`**
5. **`MM5`**
6. **`MM6`**
7. **`MM7`**

>*Placeholder: **`MM$`***

Since these overlap with the [SSE registers](#sse) mentioned below, we cannot use both simultaneously.

<br>

### <u>SSE</u>

SSE stands for Streaming SIMD Extensions. Essentially the floating point equivalent of [MMX](#mmx) with 128 bit registers.

0. **`XMM0`**
1. **`XMM1`**
2. **`XMM2`**
3. **`XMM3`**
4. **`XMM4`**
5. **`XMM5`**
6. **`XMM6`**
7. **`XMM7`**

>*Placeholder: **`XMM$`***

<br>

## Properties

All the objects/instances listed above contain the following properties.

| Property name | Description |
| ------------- | ----------- |
| **`Name`**    | Name of the Register. For e.g. `EAX` has the name `"EAX"` |
| **`Index`**   | Index of the Register. |
| **`Width`**   | Bit Width of the Register |

<br>

## Functions

All the registers have these functions as well.

### <u>is</u>

Checks whether the current register is the same as the one specified.

*Syntax:*
```javascript
<reg>.is(reg2)
```

| Argument   | Description |
| --------   | ----------- |
| **`reg2`** | The register object to compare against. |

<br>

>***Returns:** `true` if reg2 is a `Register` and the Index & Width match else `false`*

<br>

### <u>isPlaceHolder</u>

Checks whether the current register is one of the placeholders.

*Syntax:*
```javascript
<reg>.isPlaceHolder()
```
>***Returns:** `true` or `false`*

<br>

### <u>isAcc</u>

Checks whether the current register is a primary one i.e. **Index** == 0.
For General purpose register set this means the Accumulator (hence the name).

*Syntax:*
```javascript
<reg>.isAcc()
```
>***Returns:** `true` or `false`*

<br>

### <u>toString</u>

Override of `toString` function for retrieving the details of the register as a string. Useful for debugging.

*Syntax:*
```javascript
<reg>.toString()
```

This function is automatically invoked when the object is used in a string context. For e.g. with the [Debug](Scripted-Loggers#Debug) function.

<br>

## IsReg

In order to test whether a value is a **Register** object, you can use this function.

*Syntax:*
```javascript
IsReg(value)
```
>***Returns:** `true` or `false`*

<br>

[**Return to top**](#table-of-contents)

<br>

## Further reading

- [Inbuilt API](Inbuilt-API)
- [Scripted API](Scripted-API)
- [Writing scripts](Writing-Scripts)