# Exe

**Exe** object always points to the currently loaded application.

It provides a bunch of properties and a generous set of functions for accessing its internals and for setting up changes for a patch.

## Table of Contents

- [Properties](#properties)
- [Functions](#functions)
	- [User Input](#user-input)
	- [Patch related](#patch-related)
	- [Section retrieval](#section-retrieval)
	- [Data Directory retrieval](#data-directory-retrieval)
	- [Address Conversion](#address-conversion)
	- [Content retrieval](#content-retrieval)
	- [Content setters](#content-setters)
	- [Content insertion](#content-insertion)
	- [Content query](#content-query)

## Properties

| Name              | Description                                                              |
| :---------------- | :----------------------------------------------------------------------- |
| **Exe.PEoffset**  | The **PHYSICAL** address of the PE header                                |
| **Exe.ImageBase** | Base Address where the exe is loaded in memory                           |
| **Exe.BuildDate** | The application's build date in the form `yyyymmdd`                      |
| **Exe.Version**   | The linker version used for building this app in the form `major.minor`  |
| **Exe.Unpacked**  | Self explanatory                                                         |
| **Exe.FileSize**  | Self explanatory                                                         |
| **Exe.FilePath**  | Self explanatory                                                         |
| **Exe.TestMode**  | Set to true when you are loading the app in the [Test Bench](Test-Bench) |

## Functions

### User Input

- **Exe.GetUserInput(varName, dtype, title, prompt, defValue, constraints)**  
  *This function allows you to collect inputs from user, which you can then use in your Patches & Extensions**

  | Argument       | Description |
  | --------       | ----------- |
  | **`varName`**  | Variable Name. Every input value needs a way to refer it later, For this purpose, we make use of a 'variable name'. |
  | **`dtype`**    | [DataType] of the user input expected. The Dialog shown will differ based on this. |
  | **`title`**    | Title text to use in the Dialog that pops up to get the user's input. |
  | **`prompt`**   | Prompt to shown in the Dialog for describing what the input is for. |
  | **`defValue`** | Default value for the input. This value is displayed in the Dialog that pops up and also serves as an initial value.<br> You can opt to save or ignore default value by means of the **`saveDefault`** constraint explained below. |
  | **`constraints`** | This is an optional hash map specifying the constraints which vary based on the type of input. |
  
  ***`constraints`** would be specified in the form:*
  ```javascript
  {
      name1: <value1>,
      name2: <value2>
  }
  ```
  *Currently the following **constraint** names are recognized:*
  
  | Name | Applicable [DataType]s | Description |
  | ---- | --------- | ----------- |
  | `saveDefault` | All of them | Indicates whether the tool should save default values or not (when the user chooses them).<br> If not specified then only **`D_InFile` & `D_OutFile`** types will save default values.<br> In either case, if the default value is not being saved, the function will return `false` instead. |
  | `acceptText`<br> `rejectText` | All of them | Button Texts for the Acceptor (**`OK`**) & Rejector (**`Cancel`**) Buttons.<br>  These are more useful for **`D_Bool`** type. |
  | `min`<br> `max` | **`D_Int8`<br> `D_Int16`<br> `D_Int32`<br> `D_Uint8`<br> `D_Uint16`<br> `D_Uint16`<br> `D_FontSize`** | Lower & Upper limit overrides for numeric [DataType]s. |
  | `minLen`<br> `maxLen` | **`D_Text`<br> `D_Hex`<br> `D_FontName`<br> `D_InFile`<br> `D_OutFile`** | Length limits for string [DataType]s.<br> For **`D_Hex`** this corresponds to number of bytes.<br> Without **`maxLen`** the strings would be limited to length of `32k` (`16k` for **`D_Hex`**).<br> If a **`minLen`** is specified then the result is padded with space (`0` for **`D_Hex`**) to meet the criterion. |
  | `align` | **`D_Text`<br> `D_Hex`<br> `D_FontName`<br> `D_InFile`<br> `D_OutFile`** | Alignment for string [DataType]s.<br> It specifies whether to keep the value aligned to **right** or **left** while padding to meet **`minLen`** constraint. Default alignment is **right**. |
  | `reversed` | **`D_Hex`** | Indicates whether the final value needs the byte order reversed (for little endian).<br> By default, no reversal is done. |
  | `encoding` | **`D_Text`<br> `D_FontName`<br> `D_InFile`<br> `D_OutFile`** | Specifies the [Encoding](Inbuilt-API#encoding) of the string.<br> By default the string is considered to be **`ASCII`** encoded. |
  | `choices`  | **`D_List`** | Specifies the list of strings from which the user needs to choose one.<br> **This is a mandatory constraint for **`D_List`**.<br> While you can keep it empty, it will not look good and it kind of defeats the purpose of the list. |
  | `defaultAlpha` | **`D_Color`** | Indicates that the Alpha component of the Default value need to be preserved, i.e. Even if the user selects a different alpha component it will be ignored. |
  | `ignoreAlpha`  | **`D_Color`** | Indicates that the tool should ignore the alpha component while displaying the values in the **ColorDialog**.<br> Makes more sense when used in tandem with **`defaultAlpha`** constraint. |
  | `order`        | **`D_Color`** | Specifies the order in which the component bytes need to be saved.<br> Need to be a combination of **`R`, `G`, `B` & `A`**. For e.g. `"ARGB"` which is also the default **`order`**. |
  | `dataSize` | **`D_Bool`** | Specifies the number of bytes to be used for saving the boolean result internally. |

### Patch related

- **Exe.IsSelected(name)**  
  *Checks whether a patch is currently selected.*
  
  | Argument   | Description |
  | --------   | ----------- |
  | **`name`** | The name of the Patch. |

  ***Returns:** `true` if selected else `false`  
  <br>

- **Exe.SetActivePatch(name)**  
  *Set a patch as active. All **Set\*** and **Add\*** functions setup changes into the active patch.*
  
  | Argument   | Description |
  | --------   | ----------- |
  | **`name`** | The name of the Patch. |

  <br>

- **Exe.ClearPatch(name)**  
  *Clear any setup done for a Patch i.e. all staged changes and reservations are removed.*
  
  | Argument   | Description |
  | --------   | ----------- |
  | **`name`** | The name of the Patch. |

### Section retrieval

- **Exe.GetSectBegin(stype, [atype])**  
  *Retrieve the starting address of a section.*
  
  | Argument    | Description |
  | --------    | ----------- |
  | **`stype`** | [SectionType] specifying the section. |
  | **`atype`** | Optional [AddrType] of the returned address.<br> If omitted the **`PHYSICAL`** address is returned. |

  ***Returns:** the requested address or -1 in case of failure.  
  <br>

- **Exe.GetSectEnd(stype, [atype])**  
  *Retrieve the ending address of a section.*
  
  | Argument    | Description |
  | --------    | ----------- |
  | **`stype`** | [SectionType] specifying the section. |
  | **`atype`** | Optional [AddrType] of the returned address.<br> If omitted the **`PHYSICAL`** address is returned. |

  ***Returns:** the requested address or -1 in case of failure.  
  <br>

- **Exe.GetSectSize(stype, [atype])**  
  *Retrieve the size of the section. Equivalent to **`Exe.GetSectEnd` - `Exe.GetSectBegin`**.*
  
  | Argument    | Description |
  | --------    | ----------- |
  | **`stype`** | [SectionType] specifying the section. |
  | **`atype`** | Optional [AddrType] denoting the size required. <br> If omitted the **`PHYSICAL`** size is returned. |
  
  ***Returns:** the requested size or 0 in case of failure.

### Data Directory retrieval

- **Exe.GetDirAddr(dtype, [atype])**  
  *Retrieve the starting address of an Image Data Directory*
  
  | Argument    | Description |
  | --------    | ----------- |
  | **`dtype`** | [DirType] specifying the Data Directory. |
  | **`atype`** | Optional [AddrType] of the returned address.<br> If omitted the **`VIRTUAL`** address is returned. |

  ***Returns:** the requested address or -1 in case of failure.  
  <br>
  
- **Exe.GetDirSize(dtype)**  
  *Retrieve the size of an Image Data Directory. There is no `PHYSICAL` & `VIRTUAL` distinction for this one.*
  
  | Argument    | Description |
  | --------    | ----------- |
  | **`dtype`** | [DirType] specifying the Data Directory. |
  
  ***Returns:** the requested size or 0 in case of failure.

### Address Conversion

- **Exe.Phy2Vir(addr, [stype])**  
  *Converts a [PHYSICAL] address to [VIRTUAL].*

  | Argument    | Description |
  | --------    | ----------- |
  | **`addr`**  | The **`PHYSICAL`** address to be converted. |
  | **`stype`** | Optional [SectionType] to restrict conversion to a specific section<br> i.e. **`addr`** is only converted if it is in the section specified. |
 
  ***Returns:** the **`VIRTUAL`** address or -1 in case of failure.  
  <br>

- **Exe.Phy2Rva(addr, [stype])**  
  *Converts a [PHYSICAL] address to Relative [VIRTUAL] address. Basically **`Exe.ImageBase`** isn't added.**

  | Argument    | Description |
  | --------    | ----------- |
  | **`addr`**  | The **`PHYSICAL`** address to be converted. |
  | **`stype`** | Optional [SectionType] to restrict conversion to a specific section<br> i.e. **`addr`** is only converted if it is in the section specified. |

  ***Returns:** the relative **`VIRTUAL`** address or -1 in case of failure.  
  <br>

- **Exe.Vir2Phy(addr, [stype])**  
  *Converts a [VIRTUAL] address to [PHYSICAL].*
  
  | Argument    | Description |
  | --------    | ----------- |
  | **`addr`**  | The **`VIRTUAL`** address to be converted. |
  | **`stype`** | Optional [SectionType] to restrict conversion to a specific section<br> i.e. **`addr`** is only converted if it is in the section specified. |
 
  ***Returns:** the **`PHYSICAL`** address or -1 in case of failure.  
  <br>
  
- **Exe.Rva2Phy(addr, [stype])**
  *Converts a relative [VIRTUAL] address to [PHYSICAL]. *
  
  | Argument    | Description |
  | --------    | ----------- |
  | **`addr`**  | The relative **`VIRTUAL`** address to be converted. |
  | **`stype`** | Optional [SectionType] to restrict conversion to a specific section<br> i.e. **`addr`** is only converted if it is in the section specified. |
 
  ***Returns:** the **`PHYSICAL`** address or -1 in case of failure.

### Content Retrieval

- **Exe.GetInt8(from)<br>Exe.GetInt16(from)<br>Exe.GetInt32(from)**  
  *Extracts `8` / `16` / `32` bits (`1` / `2` / `4` bytes) of data as a signed integer.*
  
  | Argument   | Description |
  | --------   | ----------- |
  | **`from`** | The address in the **Exe** from where we need to extract the integer. |
  
  ***Returns:** the extracted integer or 0 in case of failure.  
  <br>

- **Exe.GetUint8(from)<br>Exe.GetUint16(from)<br>Exe.GetUint32(from)**
  *Extracts `8` / `16` / `32` bits (`1` / `2` / `4` bytes) of data as an unsigned integer.*
  
  | Argument   | Description |
  | --------   | ----------- |
  | **`from`** | The address in the **Exe** from where we need to extract the integer. |
  
  ***Returns:** the extracted integer or 0 in case of failure.  
  <br>

- **Exe.GetHex(from, size)**  
  *Extracts a specific number of bytes as a hex string.*
  
  | Argument   | Description |
  | --------   | ----------- |
  | **`from`** | The address in the **Exe** from where we need to extract the bytes.<br> If it comes at the end of the file then an empty string is returned. |
  | **`size`** | No of bytes to be read. |
  
  ***Returns:** the extracted hex string or empty string in case of failure.  
  <br>

- **Exe.GetText(from, enc)<br>Exe.GetText(from, size)<br>Exe.GetText(from, enc, size)**  
  *Extracts a specific number of bytes as a text string*

  | Argument   | Description |
  | --------   | ----------- |
  | **`from`** | The address in the **Exe** from where we need to extract the bytes.<br> If it comes at the end of the file or is at a NULL byte, then an empty string is returned. |
  | **`size`** | No of bytes to be read. The default is -1.<br> If it is negative then the tool looks for **NULL termination** to determine the size. |
  | **`enc`**  | Optional [Encoding] of the text string. If omitted, the text will be **`ASCII`** encoded. |
  
  ***Returns:** the extracted text string or empty string in case of failure.  
  <br>

- **Exe.GetTgtAddr(source, atype)<br>Exe.GetTgtAddr(source, travel)<br>Exe.GetTgtAddr(source, atype, travel)**  
  *Extract specific number of bytes (following either a CALL or JMP) as a distance value and calculate the target address.*
  
  | Argument     | Description |
  | --------     | ----------- |
  | **`source`** | The source address from where we need to retrieve the distance value. |
  | **`travel`** | No of bytes to read. Should be either 1, 2 or 4. Default is 4. |
  | **`atype`**  | Optional [AddrType] of the returned address.<br> If omitted the **`VIRTUAL`** address is returned. |
  
  ***Returns:** the calculated target address or -1 in case of failure.  
  <br>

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
  <br>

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