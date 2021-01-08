# Exe

Continuation from [Page 1](Exe-Object)

## Table of Contents
- [Functions Contd.](#functions-contd)
	- [Content setters](#content-setters)
	- [Content insertion](#content-insertion)
	- [Content query](#content-query)

## Functions Contd.

### Content setters

All the functions listed below stage changes to be applied when generating the **Target** exe. All of them require an active **Patch**.  
Therefore you cannot use these inside **Extensions**.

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

### Content insertion

These functions are meant to add **data** to the **`DIFF`** section.  
**To do so, first we need to allocate the required space using [Exe.FindSpace](#content-query) function. Please ensure you do not do any insertions into random addresses in the `DIFF` section.**  
The functions behave similar to the [Content setters](#content-setters) mentioned above but with an additional feature that they reserve the range of addresses being changed (as long as it is inside **`DIFF`** section).  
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
  
### Content query

- **Exe.FindHex(pattern, [from], [to])**  
  *Searches the **Exe** for a hex pattern in forward direction.*
  
  | Argument      | Description |
  | --------      | ----------- |
  | **`pattern`** | The hex pattern to look for. It can contain wildcard characters such as `?`, `[`, `.` and `]`.<br> See [Writing Scripts](Script-Writing) for more details. |
  | **`from`**    | The address where the search should start. The default is -1.<br> If it is negative, then the search starts from the beginning of the **`CODE`** section. |
  | **`to`**      | The address where the search should end. The default is -1.<br> If it is negative, then the search proceeds till the end of the **`CODE`** section. |
  
  ***Returns:** the matched address or -1 in case of failure.*  
  <br>

- **Exe.FindLastHex(pattern, [from], [to])**
  *Searches the **Exe** for a hex pattern in reverse direction i.e. the last match is picked up.*
  
  | Argument      | Description |
  | --------      | ----------- |
  | **`pattern`** | The hex pattern to look for. It can contain wildcard characters such as `?`, `[`, `.` and `]`.<br> See [Writing Scripts](Script-Writing) for more details. |
  | **`from`**    | The address where the search should start. The default is -1.<br> If it is negative, then the search starts from the end of the **`CODE`** section. |
  | **`to`**      | The address where the search should end. The default is -1.<br> If it is negative, then the search proceeds till the beginning of the **`CODE`** section. |
  
  ***Returns:** the matched address or -1 in case of failure.*  
  <br>

- **Exe.FindHexN(pattern, [from], [to])<br>Exe.FindHexN(pattern, count, [from], [to])**  
  *Searches the **Exe** for multiple matches of a hex pattern in forward direction.*
  
  | Argument      | Description |
  | --------      | ----------- |
  | **`pattern`** | The hex pattern to look for. It can contain wildcard characters such as `?`, `[`, `.` and `]`.<br> See [Writing Scripts](Script-Writing) for more details. |
  | **`from`**    | The address where the search should start. The default is -1.<br> If it is negative, then the search starts from the beginning of the **`CODE`** section. |
  | **`to`**      | The address where the search should end. The default is -1.<br> If it is negative, then the search proceeds till the end of the **`CODE`** section. |
  | **`count`**   | The no of matches to pick up. If omitted, all the matching addresses are retrieved. |
  
  ***Returns:** the list of matching addresses or an empty list in case of failure.*  
  <br>
  
- **Exe.FindLastHexN(pattern, [from], [to])<br>Exe.FindLastHexN(pattern, count, [from], [to])**
  *Searches the **Exe** for multiple matches of a hex pattern in reverse direction i.e. the last match is picked up first and the list will be in descending order as a result.*
  
  | Argument      | Description |
  | --------      | ----------- |
  | **`pattern`** | The hex pattern to look for. It can contain wildcard characters such as `?`, `[`, `.` and `]`.<br> See [Writing Scripts](Script-Writing) for more details. |
  | **`from`**    | The address where the search should start. The default is -1.<br> If it is negative, then the search starts from the end of the **`CODE`** section. |
  | **`to`**      | The address where the search should end. The default is -1.<br> If it is negative, then the search proceeds till the beginning of the **`CODE`** section. |
  | **`count`**   | The no of matches to pick up. If omitted, all the matching addresses are retrieved. |
  
  ***Returns:** the list of matching addresses or an empty list in case of failure.*  
  <br>

- **Exe.FindText(text, [from], [to])<br>
Exe.FindText(text, atype, [from], [to])<br>
Exe.FindText(text, atype, prefixNull, [from], [to])<br>
Exe.FindText(text, prefixNull, [from], [to])<br>
Exe.FindText(text, prefixNull, suffixNull, [from], [to])<br>
Exe.FindText(text, atype, prefixNull, suffixNull, [from], [to])<br>
Exe.FindText(text, enc, [from], [to])<br>
Exe.FindText(text, enc, atype, [from], [to])<br>
Exe.FindText(text, enc, atype, prefixNull, [from], [to])<br>
Exe.FindText(text, enc, prefixNull, [from], [to])<br>
Exe.FindText(text, enc, prefixNull, suffixNull, [from], [to])<br>
Exe.FindText(text, enc, atype, prefixNull, suffixNull, [from], [to])**  
  *Searches the **Exe** for a text string in forward direction.*
  
  | Argument         | Description |
  | --------         | ----------- |
  | **`text`**       | The text string to look for. |
  | **`enc`**        | Optional [Encoding] of the text string. If omitted, the text will be considered to be **`ASCII`** encoded. |
  | **`atype`**      | Optional [AddrType] of the returned address. If omitted, the **`VIRTUAL`** address is returned. |
  | **`prefixNull`** | Boolean indicating whether we should only match when a NULL byte is present before the text string. |
  | **`suffixNull`** | Boolean indicating whether we should only match when a NULL byte is present after the text string. |
  | **`from`**       | The address where the search should start. The default is -1.<br> If it is negative, then the search occurs within both **`DATA`** & **`DATA2`** sections. |
  | **`to`**         | The address where the search should end. The default is -1.<br> If it is negative, then the search proceeds till the end of the file. |
  
  ***Returns:** the matched address or -1 in case of failure.*  
  <br>
  
- **Exe.FindLastText(text, [from], [to])<br>
Exe.FindLastText(text, atype, [from], [to])<br>
Exe.FindLastText(text, atype, prefixNull, [from], [to])<br>
Exe.FindLastText(text, prefixNull, [from], [to])<br>
Exe.FindLastText(text, prefixNull, suffixNull, [from], [to])<br>
Exe.FindLastText(text, atype, prefixNull, suffixNull, [from], [to])<br>
Exe.FindLastText(text, enc, [from], [to])<br>
Exe.FindLastText(text, enc, atype, [from], [to])<br>
Exe.FindLastText(text, enc, atype, prefixNull, [from], [to])<br>
Exe.FindLastText(text, enc, prefixNull, [from], [to])<br>
Exe.FindLastText(text, enc, prefixNull, suffixNull, [from], [to])<br>
Exe.FindLastText(text, enc, atype, prefixNull, suffixNull, [from], [to])**  
  *Searches the **Exe** for a text string in reverse direction i.e. the last match is picked up.*
  
  | Argument         | Description |
  | --------         | ----------- |
  | **`text`**       | The text string to look for. |
  | **`enc`**        | Optional [Encoding] of the text string. If omitted, the text will be considered to be **`ASCII`** encoded. |
  | **`atype`**      | Optional [AddrType] of the returned address. If omitted, the **`VIRTUAL`** address is returned. |
  | **`prefixNull`** | Boolean indicating whether we should only match when a NULL byte is present before the text string. |
  | **`suffixNull`** | Boolean indicating whether we should only match when a NULL byte is present after the text string. |
  | **`from`**       | The address where the search should start. The default is -1.<br> If it is negative, then the search occurs within both **`DATA2`** & **`DATA`** sections. **`DATA2`** is searched first. |
  | **`to`**         | The address where the search should end. The default is -1.<br> If it is negative, then the search proceeds till the beginning of the file. |
  
  ***Returns:** the matched address or -1 in case of failure.*  
  <br>

- **Exe.FindTextN(text, [from], [to])<br>
Exe.FindTextN(text, atype, [from], [to])<br>
Exe.FindTextN(text, atype, prefixNull, [from], [to])<br>
Exe.FindTextN(text, prefixNull, [from], [to])<br>
Exe.FindTextN(text, prefixNull, suffixNull, [from], [to])<br>
Exe.FindTextN(text, atype, prefixNull, suffixNull, [from], [to])<br>
Exe.FindTextN(text, enc, [from], [to])<br>
Exe.FindTextN(text, enc, atype, [from], [to])<br>
Exe.FindTextN(text, enc, atype, prefixNull, [from], [to])<br>
Exe.FindTextN(text, enc, prefixNull, [from], [to])<br>
Exe.FindTextN(text, enc, prefixNull, suffixNull, [from], [to])<br>
Exe.FindTextN(text, enc, atype, prefixNull, suffixNull, [from], [to])<br>
Exe.FindTextN(count, text, [from], [to])<br>
Exe.FindTextN(count, text, atype, [from], [to])<br>
Exe.FindTextN(count, text, atype, prefixNull, [from], [to])<br>
Exe.FindTextN(count, text, prefixNull, [from], [to])<br>
Exe.FindTextN(count, text, prefixNull, suffixNull, [from], [to])<br>
Exe.FindTextN(count, text, atype, prefixNull, suffixNull, [from], [to])<br>
Exe.FindTextN(count, text, enc, [from], [to])<br>
Exe.FindTextN(count, text, enc, atype, [from], [to])<br>
Exe.FindTextN(count, text, enc, atype, prefixNull, [from], [to])<br>
Exe.FindTextN(count, text, enc, prefixNull, [from], [to])<br>
Exe.FindTextN(count, text, enc, prefixNull, suffixNull, [from], [to])<br>
Exe.FindTextN(count, text, enc, atype, prefixNull, suffixNull, [from], [to])**  
  *Searches the **Exe** for multiple matches of a text string in forward direction.*

  | Argument         | Description |
  | --------         | ----------- |
  | **`text`**       | The text string to look for. |
  | **`enc`**        | Optional [Encoding] of the text string. If omitted, the text will be considered to be **`ASCII`** encoded. |
  | **`atype`**      | Optional [AddrType] of the returned address. If omitted, the **`VIRTUAL`** address is returned. |
  | **`prefixNull`** | Boolean indicating whether we should only match when a NULL byte is present before the text string. |
  | **`suffixNull`** | Boolean indicating whether we should only match when a NULL byte is present after the text string. |
  | **`from`**       | The address where the search should start. The default is -1.<br> If it is negative, then the search occurs within both **`DATA`** & **`DATA2`** sections. |
  | **`to`**         | The address where the search should end. The default is -1.<br> If it is negative, then the search proceeds till the end of the file. |
  | **`count`**   | The no of matches to pick up. If omitted, all the matching addresses are retrieved. |
  
  ***Returns:** the list of matching addresses or an empty list in case of failure.*  
  <br>

- **Exe.FindLastTextN(text, [from], [to])<br>
Exe.FindLastTextN(text, atype, [from], [to])<br>
Exe.FindLastTextN(text, atype, prefixNull, [from], [to])<br>
Exe.FindLastTextN(text, prefixNull, [from], [to])<br>
Exe.FindLastTextN(text, prefixNull, suffixNull, [from], [to])<br>
Exe.FindLastTextN(text, atype, prefixNull, suffixNull, [from], [to])<br>
Exe.FindLastTextN(text, enc, [from], [to])<br>
Exe.FindLastTextN(text, enc, atype, [from], [to])<br>
Exe.FindLastTextN(text, enc, atype, prefixNull, [from], [to])<br>
Exe.FindLastTextN(text, enc, prefixNull, [from], [to])<br>
Exe.FindLastTextN(text, enc, prefixNull, suffixNull, [from], [to])<br>
Exe.FindLastTextN(text, enc, atype, prefixNull, suffixNull, [from], [to])<br>
Exe.FindLastTextN(count, text, [from], [to])<br>
Exe.FindLastTextN(count, text, atype, [from], [to])<br>
Exe.FindLastTextN(count, text, atype, prefixNull, [from], [to])<br>
Exe.FindLastTextN(count, text, prefixNull, [from], [to])<br>
Exe.FindLastTextN(count, text, prefixNull, suffixNull, [from], [to])<br>
Exe.FindLastTextN(count, text, atype, prefixNull, suffixNull, [from], [to])<br>
Exe.FindLastTextN(count, text, enc, [from], [to])<br>
Exe.FindLastTextN(count, text, enc, atype, [from], [to])<br>
Exe.FindLastTextN(count, text, enc, atype, prefixNull, [from], [to])<br>
Exe.FindLastTextN(count, text, enc, prefixNull, [from], [to])<br>
Exe.FindLastTextN(count, text, enc, prefixNull, suffixNull, [from], [to])<br>
Exe.FindLastTextN(count, text, enc, atype, prefixNull, suffixNull, [from], [to])**  
  *Searches the **Exe** for multiple matches of a text string in reverse direction i.e. the last match is picked up first and the list will be in descending order as a result.*
  
  | Argument         | Description |
  | --------         | ----------- |
  | **`text`**       | The text string to look for. |
  | **`enc`**        | Optional [Encoding] of the text string. If omitted, the text will be considered to be **`ASCII`** encoded. |
  | **`atype`**      | Optional [AddrType] of the returned address. If omitted, the **`VIRTUAL`** address is returned. |
  | **`prefixNull`** | Boolean indicating whether we should only match when a NULL byte is present before the text string. |
  | **`suffixNull`** | Boolean indicating whether we should only match when a NULL byte is present after the text string. |
  | **`from`**       | The address where the search should start. The default is -1.<br> If it is negative, then the search occurs within both **`DATA2`** & **`DATA`** sections. **`DATA2`** is searched first. |
  | **`to`**         | The address where the search should end. The default is -1.<br> If it is negative, then the search proceeds till the beginning of the file. |
  | **`count`**   | The no of matches to pick up. If omitted, all the matching addresses are retrieved. |
  
  ***Returns:** the list of matching addresses or an empty list in case of failure.*  
  <br>

- **Exe.FindFunc(name)<br>Exe.FindFunc(name, dllName)<br>Exe.FindFunc(ordinal, dllName)<br>Exe.FindFunc(name, ordinal, dllName)**  
  *Finds the **`VIRTUAL`** address of an imported function*

  | Argument      | Description |
  | --------      | ----------- |
  | **`name`**    | The function's name. |
  | **`ordinal`** | The ordinal number of the function. |
  | **`dllName`** | The name of the DLL it got imported from. If provided, then the search gets restricted to that DLL alone. |
  
  ***Returns:** the function's address or -1 in case of failure.*  
  <br>

- **Exe.FindSpace(size, [snap])**  
  *Allocate specific number of bytes in the **`DIFF`** section.*
  
  | Argument   | Description |
  | --------   | ----------- |
  | **`size`** | The no of bytes to allocate |
  | **`snap`** | If provided, the starting address will be a multiple of this value. The default is 1.<br> One use case is if you want to keep function code aligned to 0x10. |
  
  ***Returns:** the starting [PHYSICAL] address of the allocation or -1 in case of failure.*  
  <br>
  
- **Exe.FindSpace(varName)**  
  *Allocate space in the **`DIFF`** section to hold a user input. Used in conjunction with **`Exe.AddFromVar`** function.*

  | Argument      | Description |
  | --------      | ----------- |
  | **`varName`** | Variable name of the previously saved user input. No of bytes allocated = size of the internal byte array used to save the value. |
  
  ***Returns:** the starting [PHYSICAL] address of the allocation or -1 in case of failure.*

[SectionType]: Inbuilt-API#sectiontype
[AddrType]: Inbuilt-API#addrtype
[DataType]: Inbuilt-API#datatype
[DirType]: Inbuilt-API#dirtype
[Encoding]: Inbuilt-API#encoding
[PHYSICAL]: Inbuilt-API#addrtype
[VIRTUAL]: Inbuilt-API#addrtype