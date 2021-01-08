# Register

**Register** class is a representation of all the various CPU registers. All the known CPU registers have already been created as objects using this class.  
So you do not usually create new instances of this class.

## Table of Contents

- [Available Registers](#available-registers)
- [Properties](#properties)
- [Functions](#functions)

## Available Registers

| Names                                          | Description          |
| :--------------------------------------------- | :------------------- |
| **AL, CL, DL, BL,<br> AH, CH, DH, BH**         | 8 bit reg            |
| **AX, CX, DX, BX,<br> SP, BP, SI, DI**         | 16 bit reg           |
| **EAX, ECX, EDX, EBX,<br> ESP, EBP, ESI, EDI** | 32 bit reg           |
| **ST0 - ST7**                                  | 80 bit reg           |
| **MM0 - MM7**                                  | 64 bit reg           |
| **XMM0 - XMM7**                                | 128 bit reg          |
| **R8, R16, R32, ST$, MM$, XMM$**               | Generic Placeholders |

The placeholders are utilized in hex code where you only know the register's bitwidth.  
For e.g. `R8` is a placeholder for all the 8 bit registers (the first row). so `MOV(R8, 1)` can mean Moving 1 to any of the 8 bit registers.

Also every placeholder has an additional **List** property containing all it's valid register objects.  
For e.g. `R8.List` contains all the 8 bit registers inside.

## Properties
All the objects listed above contain the following properties.

| Property name | Description |
| ------------- | ----------- |
| **`Name`**    | Name of the Register. For e.g. `EAX` has the name `"EAX"` |
| **`Index`**   | Index of the Register. |
| **`Width`**   | Bit Width of the Register |

## Functions
All the registers have these functions as well.

- **\<reg\>.equals(reg2)**  
  *Checks whether the current register is the same as the one specified.*  
  <br>

- **\<reg\>.isPlaceHolder()**  
  *Checks whether the current register is one of the placeholders.*  
  <br>

- **\<reg\>.isAcc()**
  *Checks whether the current register is a primary one i.e. **Index** == 0. For General purpose ones this means the Accumulator (hence the name).*  
  <br>

- **\<reg\>.toString()**  
  *Override for toString for displaying all the details of the register. Useful for debugging.*  
  <br>

Apart from these there is also an **ST** function available.

- **ST(index)**
  *Retrieves the ST register corresponding to its index. i.e. `ST0` for index `0`, `ST1` for index `1`, etc...*

[Return to Main Page](Scripted-API)