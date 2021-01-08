# Instr

**Instr** class is a representation of a CPU instruction. 

## Table of Contents

- [Constructor](#constructor)
- [Properties](#properties)
- [Functions](#functions)

## Constructor

There are 2 ways of constructing objects.

- **Instr.FromAddr(addr)**    
  *Creates object using bytes extracted at address.*  
  <br>

- **Instr.FromParts(data, code, oper)**  
  *Creates object using **OpData** object, OpCode & operation mode. Internal use mostly.*

## Properties

| Property name | Description |
| ------------- | ----------- |
| **`Addr`**    | The [Exe](Exe-Object) address from where this instruction was extracted.<br> Set to -1 if created **`FromParts`**. |
| **`Prefixes`** | List of prefix bytes. |
| **`Codes`**   | List of opcode bytes. |
| **`MRM`**     | The extracted/calculated [ModRM] object. |
| **`SIB`**     | The extracted/calculated [SIBase](SIBase) object. |
| **`Disp`**    | The displacement value used for any memory pointers. It can be `undefined`. |
| **`BC_Disp`** | The byte count of the displacement. The default is 0 for no displacement. |
| **`Immd`**    | The immediate value used. It can be `undefined`. |
| **`BC_Immd`** | The byte count of the immediate value. The default is 0 for no immediates. |
| **`SegNum`**  | Segment number for FAR type instructions. |
| **`NestLvl`** | Nesting level used for ENTER instruction. |
| **`Size`**    | The total size of the instruction in bytes. |
| **`NextAddr`** | The address for the next instruction. |

## Functions

- **\<inst\>.addPrefix(p)**  
  *Adds the prefix to the instruction. Can be [IPrefix] or the hex code itself.*  
  <br>
  
- **\<inst\>.addOpCode(o)**  
  *Adds the opcode byte(s) to the instruction.*  
  <br>
  
- **\<inst\>.needModRM()**  
  *Checks if the instruction requires a [ModRM] object.*  
  <br>
  
- **\<inst\>.isReversed()**  
  *Checks if the instruction has to reverse its argument order.*  
  <br>
  
- **\<inst\>.hasAddrOvrd()**  
  *Checks if the instruction has an address override prefix ([AD16](IPrefix#available-objects)).*  
  <br>
  
- **\<inst\>.hasOperOvrd()**  
  *Checks if the instruction has an operand override prefix ([OPCH](IPrefix#available-objects)).*  
  <br>
  
- **\<inst\>.calcImmSize()**  
  *Calculates the size of immediate value expected. **`BC_Immd`** property is set to the calculated value.*  
  <br>
  
- **\<inst\>.toString**<br>
  *Override for toString to construct and return the hex equivalent of the instruction.*

[IPrefix]: IPrefix
[ModRM]: ModRM