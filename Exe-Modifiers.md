# Exe Modifiers

All the functions in this page are those used by Patches for staging changes to be applied for generating the **Target** exe. All of them require an active **Patch**.  
Therefore you cannot use these inside **Extensions**.

## Table of Contents

- [Content overwrite](#content-overwrite)
- [Content insertion](#content-insertion)

## Content overwrite

All the functions listed below stage changes for overwriting some existing data.

- **Exe.SetInt8(addr, value)<br>Exe.SetInt16(addr, value)<br>Exe.SetInt32(addr, value)**  
  *Adds an entry to overwrite `8` / `16` / `32` bits (`1` / `2` / `4` bytes) of data with a signed integer.*
  
  | Argument    | Description |
  | --------    | ----------- |
  | **`addr`**  | The address where the data needs to be changed. |
  | **`value`** | The replacement integer value. |
  
  ***Returns:** `true` if successful else `false`.*  
  <br>

- **Exe.SetUint8(addr, value)<br>Exe.SetUint16(addr, value)<br>Exe.SetUint32(addr, value)**  
  *Adds an entry to overwrite `8` / `16` / `32` bits (`1` / `2` / `4` bytes) of data with an unsigned integer.*
  
  | Argument    | Description |
  | --------    | ----------- |
  | **`addr`**  | The address where the data needs to be changed. |
  | **`value`** | The replacement integer value. |
  
  ***Returns:** `true` if successful else `false`.*  
  <br>
  
- **Exe.SetHex(addr, hexstring)**
  *Adds an entry to overwrite data with a hex string.*

  | Argument        | Description |
  | --------        | ----------- |
  | **`addr`**      | The address where the data needs to be changed. |
  | **`hexstring`** | The replacement data expressed as a hex string. |
  
  ***Returns:** the number of bytes affected or 0 in case of failure.*  
  <br>

- **Exe.SetText(addr, text, [enc])**  
  *Adds an entry to overwrite data with a text string.*
  
  | Argument   | Description |
  | --------   | ----------- |
  | **`addr`** | The address where the data needs to be changed. |
  | **`text`** | The replacement data expressed as a text string. |
  | **`enc`**  | Optional [Encoding] of the text string. If omitted, the text will be considered to be **`ASCII`** encoded. |
  
  ***Returns:** the number of bytes affected or 0 in case of failure.*  
  <br>

- **Exe.SetFromVar(addr, varName)**  
  *Adds an entry to overwrite data with a user input.*
  
  | Argument      | Description |
  | --------      | ----------- |
  | **`addr`**    | The address where the data needs to be changed. |
  | **`varName`** | Variable name of the previously saved user input.<br> The value is already saved as a byte array internally and the no of bytes to alter = the size of that array. |

  ***Returns:** the number of bytes affected or 0 in case of failure.*  
  <br>

- **Exe.SetNOPs(addr, [count])**  
  *Adds an entry to overwrite data with `NOP` instructions.*
  
  | Argument    | Description |
  | --------    | ----------- |
  | **`addr`**  | The address where the data needs to be changed. |
  | **`count`** | The no of NOPs to be added. If omitted only 1 `NOP` is added.<br> Similarly if **`count`** > 6, then a `JMP` instruction is added to skip over the `NOP` s internally to avoid CPU cycle wastage. |

  ***Returns:** `true` if successful else `false`.*  
  <br>

- **Exe.SetJMP(addr)**
  *Adds an entry to change a conditional jump to `JMP`.*
  
  | Argument    | Description |
  | --------    | ----------- |
  | **`addr`**  | The address of the conditional jump. |
  
  ***Returns:** `true` if successful else `false`.*  
  <br>

- **Exe.SetJMP(source, target)<br>Exe.SetJMP(source, target, tgtType)<br>Exe.SetJMP(source, target, extraNOPs)<br>Exe.SetJMP(source, target, tgtType, extraNOPs)**  
  *Adds an entry to overwrite data with a `JMP` instruction at specified address. Short & Long Jumps are taken care of automatically.*
  
  | Argument        | Description |
  | --------        | ----------- |
  | **`source`**    | The address where the `JMP` needs to be put. |
  | **`target`**    | The destination address for the `JMP`. |
  | **`tgtType`**   | Optional [AddrType] of the **`target`**.<br> If omitted, then the **`target`**is expected to be a **`VIRTUAL`** address. |
  | **`extraNOPs`** | No of extra `NOP` instructions to add after the `JMP`. If omitted none are added.<br> Used for alignment purposes. |
  
  ***Returns:** `true` if successful else `false`.*  
  <br>

- **Exe.SetCALL(source, target)<br>Exe.SetCALL(source, target, tgtType)<br>Exe.SetCALL(source, target, extraNOPs)<br>Exe.SetCALL(source, target, tgtType, extraNOPs)**  
  *Adds an entry to overwrite data with a `CALL` instruction at specified address.*
  
  | Argument        | Description |
  | --------        | ----------- |
  | **`source`**    | The address where the `CALL` needs to be put. |
  | **`target`**    | The destination address for the `CALL`. |
  | **`tgtType`**   | Optional [AddrType] of the **`target`**.<br> If omitted, then the **`target`**is expected to be a **`VIRTUAL`** address. |
  | **`extraNOPs`** | No of extra `NOP` instructions to add after the `CALL`. If omitted none are added.<br> Used for alignment purposes. |
  
  ***Returns:** `true` if successful else `false`.*  
  <br>

- **Exe.SetTgtAddr(source, target, [tgtType])**  
  *Adds an entry to overwrite data with a distance value targeting another address (like after `JMP`).*

  | Argument        | Description |
  | --------        | ----------- |
  | **`source`**    | The address where the distance value needs to be put. |
  | **`target`**    | The destination address. |
  | **`tgtType`**   | Optional [AddrType] of the **`target`**.<br> If omitted, then the **`target`**is expected to be a **`VIRTUAL`** address. |

  ***Returns:** `true` if successful else `false`.*    
  <br>

- **Exe.SetDirAddr(dtype, addr, [atype])**  
  *Adds an entry to change the starting address of an Image Data Directory.*
  
  | Argument    | Description |
  | --------    | ----------- |
  | **`dtype`** | [DirType] of the Data Directory. |
  | **`addr`**  | The new starting address. |
  | **`atype`** | Optional [AddrType] of the **`target`**.<br> If omitted, then **`addr`**is expected to be a **`VIRTUAL`** address. |
  
  ***Returns:** `true` if successful else `false`.*    
  <br>

- **Exe.SetDirSize(dtype, size)**  
  *Adds an entry to change the size of an Image Data Directory.*
  
  | Argument    | Description |
  | --------    | ----------- |
  | **`dtype`** | [DirType] of the Data Directory. |
  | **`size`**  | The new size. |
  
  ***Returns:** `true` if successful else `false`.*

## Content insertion

These functions are meant to add **data** to the **`DIFF`** section.  
**To do so, first we need to allocate the required space using [Exe.FindSpace](Exe-Object-Page2#content-query) function. Please ensure you do not do any insertions into random addresses in the `DIFF` section.**  
The functions behave similar to the [Content overwrite](#content-overwrite) mentioned above but with an additional feature that they reserve the range of addresses being changed (as long as it is inside **`DIFF`** section).  
These reserved addresses will be kept intact in any future calls to **Exe.FindSpace**. The range of addresses reserved will depend on both the allocated size & the size of data being added.  
Another interesting fact is that since these functions work with **`DIFF`** section, they can & will make the patched exe grow in size.  

- **Exe.AddHex(addr, hexstring)**  
  *Adds an entry to insert a hex string.*
  
  | Argument        | Description |
  | --------        | ----------- |
  | **`addr`**      | The address where the data needs to be inserted.<br> If **`addr`** is not in the **`DIFF`** section, then this works identical to **`Exe.SetHex`**. |
  | **`hexstring`** | The data to be inserted expressed as a hex string. |
  
  ***Returns:** the range/size of addresses reserved.*  
  <br>

- **Exe.AddText(addr, text, [enc])**  
  *Adds an entry to insert a text string.*
   
  | Argument   | Description |
  | --------   | ----------- |
  | **`addr`** | The address where the data needs to be inserted.<br> If **`addr`** is not in the **`DIFF`** section, then this works identical to **`Exe.SetText`**. |
  | **`text`** | The data to be inserted expressed as a text string. |
  | **`enc`**  | Optional [Encoding] of the text string. If omitted, the text will be considered to be **`ASCII`** encoded. |
  
  ***Returns:** the range/size of addresses reserved.*  
  <br>

- **Exe.AddFromVar(addr, varName)**  
  *Adds an entry to insert a user input.*
  
  | Argument      | Description |
  | --------      | ----------- |
  | **`addr`**    | The address where the data needs to be inserted.<br> If **`addr`** is not in the **`DIFF`** section, then this works identical to **`Exe.SetFromVar`**. |
  | **`varName`** | Variable name of the previously saved user input. |
  
  ***Returns:** the range/size of addresses reserved.*

[Return to Main Page](Exe-Object)

[SectionType]: Inbuilt-API#sectiontype
[AddrType]: Inbuilt-API#addrtype
[DataType]: Inbuilt-API#datatype
[DirType]: Inbuilt-API#dirtype
[Encoding]: Inbuilt-API#encoding
[PHYSICAL]: Inbuilt-API#addrtype
[VIRTUAL]: Inbuilt-API#addrtype