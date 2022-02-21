# Exe

The **`Exe`** object always points to the currently loaded application.

It provides a bunch of properties and a generous set of functions for accessing its internals and for setting up changes for a patch.

## Table of Contents

- [Properties](#properties)
- [User Input functions](#user-input-functions)
	- [GetUserInput]
	- [GetSavedInput](#getsavedinput)
	- [ClearSavedInput](#clearsavedinput)
- [Patch setup functions](#patch-setup-functions)
	- [SetActivePatch](#setactivepatch)
	- [ClearPatch](#clearpatch)
	- [ActivateGlobal](#activateglobal)
	- [ClearGlobal](#clearglobal)
- [Section retrieval functions](#section-retrieval-functions)
	- [GetSectBegin](#getsectbegin)
	- [GetSectEnd](#getsectend)
	- [GetSectSize](#getsectsize)
- [Data Directory retrieval functions](#data-directory-retrieval-functions)
	- [GetDirAddr](#getdiraddr)
	- [GetDirSize](#getdirsize)
- [Address Converters](#address-converters)
	- [Phy2Vir](#phy2vir)
	- [Phy2Rva](#phy2rva)
	- [Vir2Phy](#vir2phy)
	- [Rva2Phy](#rva2phy)
- [Content Extractors](#content-extractors)
	- [GetInt*](#getint)
	- [GetUint*](#getuint)
	- [GetFloat](#getfloat)
	- [GetBytes](#getbytes)
	- [GetHex](#gethex)
	- [GetText](#gettext)
	- [GetTgtAddr](#gettgtaddr)
- [Content query functions](#content-query-functions)
	- [FindHex](#findhex)
	- [FindHexN](#findhexn)
	- [FindLastHex](#findlasthex)
	- [FindLastHexN](#findlasthexn)
	- [FindText](#findtext)
	- [FindTextN](#findtextn)
	- [FindLastText](#findlasttext)
	- [FindLastTextN](#findlasttextn)
	- [FindFunc](#findfunc)
- [Allocation functions](#allocation-functions)
	- [Allocate](#allocate)
	- [FreeUp](#freeup)
- [Content setters](#content-setters)
	- [SetInt*](#setint)
	- [SetUint*](#setuint)
	- [SetFloat](#setfloat)
	- [SetBytes](#setbytes)
	- [SetHex](#sethex)
	- [SetText](#settext)
	- [SetFromVar](#setfromvar)
	- [SetNOPs](#setnops)
	- [SetJMP](#setjmp)
	- [SetCALL](#setcall)
	- [SetTgtAddr](#settgtaddr)
	- [SetDirAddr](#setdiraddr)
	- [SetDirSize](#setdirsize)
- [Direct insertion functions](#direct-insertion-functions)
	- [AddInt*](#addint)
	- [AddUint*](#adduint)
	- [AddFloat](#addfloat)
	- [AddBytes](#addbytes)
	- [AddHex](#addhex)
	- [AddText](#addtext)
	- [AddFromVar](#addfromvar)
- [Change related functions](#change-related-functions)
	- [UndoChanges](#undochanges)
	- [RevealChanges](#revealchanges)
	- [ConcealChanges](#concealchanges)
- [Tagging functions](#tagging-functions)
	- [BeginTag](#begintag)
	- [EndTag](#endtag)
	- [DelTag](#deltag)
	- [HasTag](#hastag)

<br>

## Properties

| Property name     | Description                                         |
| :---------------- | :-------------------------------------------------- |
| **`Exe.PEoffset`**  | The **PHYSICAL** address of the PE header           |
| **`Exe.ImageBase`** | Base Address where the exe is loaded in memory      |
| **`Exe.BuildDate`** | The application's build date in the form `yyyymmdd` |
| **`Exe.Version`**   | The major linker version used for building this app |
| **`Exe.MinorVer`**  | The minor linker version used for building this app |
| **`Exe.Unpacked`**  | Boolean value. Self explanatory                                    |
| **`Exe.FileSize`**  | Self explanatory                                    |
| **`Exe.FilePath`**  | Self explanatory                                    |

<br>

## User Input functions

### <u>GetUserInput</u>

Allows you to collect inputs from user (by means of an [Input Dialog] containing the relevant controls) in your Patches & Extensions.
The controls are added to the dialog based on the [DataType] specified.

You can either use the value returned from the function or retrieve it later with the [GetSavedInput](#getsavedinput) function .

*Syntax:*
```javascript
Exe.GetUserInput(varName, dtype, title, prompt, defValue, constraints)
```

| Argument       | Description |
| --------       | ----------- |
| **`varName`**  | Every input value needs a way to refer it later.<br> For this purpose, we make use of a ***'variable name'***. |
| **`dtype`**    | [DataType] of the user input expected.<br> The controls shown in the [Input dialog] will differ based on this. |
| **`title`**    | The title text to use for the [Input dialog] shown. |
| **`prompt`**   | The prompt text to use for the [Input dialog] shown.<br> Ideally you should briefly describe what the input is for. |
| **`defValue`** | Default value for the input.<br> This value is seperately displayed in the [Input dialog] shown and also serves as an initial value.<br><br> You can opt to save or ignore the default value by means of the **`saveDefault`** constraint explained below. |
| **`constraints`** | This is an optional hash map specifying the constraints which vary based on the type of input. |

<br>

The ***`constraints`** if specified, need to be in the form:*
```javascript
{
    name1: <value1>,
    name2: <value2>
}
```

<br>

*Currently the following **constraint** names are recognized:*

| Name | Applicable<br>[DataType]s | Default Value | Description |
| ---- | ------------------------- | ------------- | ----------- |
| `minWidth`<br> `minHeight` | All of them | Auto fit to contents | Override the minimum width & height of the dialog.<br> Useful when the prompt & input field(s) make the dialog too small. |
| `maxWidth`<br> `maxHeight` | All of them | Window size | Override the maximum width & height of the dialog.<br> Useful if you want to restrict the dialog to a certain size. |
| `acceptText`   | All of them | `Yes` for **`D_Bool`**<br> `OK` for the other [DataType]s | Label to use for the accept button. |
| `rejectText`   | All of them | `No` for **`D_Bool`** <br> `Cancel` for the other [DataType]s | Label to use for the reject button. |
| `saveDefault`  | All of them | `true` for **`D_InFile`, `D_OutFile` & `D_Folder`**<br> `false` for other [DataType]s | Indicates whether the tool should save default values or not when the user chooses them.<br> If the default value need not be saved then the function returns `false` when the user picks the default value. |
| `saveAsBytes`  | All of them | `false` for **`D_Vec*`, `D_MultiChoice` & `D_Bool`**<br> `true` for other [DataType]s | Indicates whether the tool should save the internal byte array representation as well. |
| `min` , `max`  | **`D_Int*`<br> `D_Uint*`<br> `D_FontSize`<br> `D_Float`**<br> **`D_VecI* `<br>`D_VecU*`<br> `D_VecF`** | `-128, 127` for **`D_Int8` & `D_VecI8`**<br> `-32768, 32767` for **`D_Int16` & `D_VecI16`**<br> `-2147483647, 2147483647` for **`D_Int32` & `D_VecI32`**<br> `0, 255` for **`D_Uint8` & `D_VecU8`**<br> `0, 65535` for **`D_Uint16` & `D_VecU16`**<br> `0, 2147483647` for **`D_Uint32` & `D_VecU32`**<br> `1, 255` for **`D_FontSize`**<br> `0.0, 100.0` for **`D_Float` & `D_VecF`** | Lower & Upper limits for numeric [DataType]s.<br> For vector types, the limit will apply for all individual members. |
| `stepSize`     | **`D_Int*`<br> `D_Uint*`<br> `D_Float`<br> `D_VecI* `<br>`D_VecU*`<br> `D_VecF`** | `0.1` for **`D_Float` & `D_VecF`**<br> `1` for the others | Increments to be used for numeric inputs i.e. value to be added/subtracted when the `+`/`-` is clicked respectively.<br> For vector types, the limit will apply for all individual members. |
| `precision` | **`D_Float`<br> `D_VecF`** | `1.0` | Precision value to use for floating point inputs i.e. no of decimal digits needed. |
| `minLen`<br> `maxLen` | **`D_Text`<br> `D_FontName`<br> `D_InFile`<br> `D_OutFile`<br> `D_Folder`** | `1 - 32768 characters` for the others | Length limits for string [DataType]s.<br> If the user enters a string less than minimum length then a blank space is added. |
| `align` | **`D_Text`<br> `D_FontName`<br> `D_InFile`<br> `D_OutFile`<br> `D_Folder`** | `right` | Alignment for the string (in case padding needs to be done).<br> Possible values are `right` or `left` . |
| `encoding` | **`D_Text`<br> `D_FontName`<br> `D_InFile`<br> `D_OutFile`<br> `D_Folder`** | **`ASCII`** | Specifies the [Encoding](Inbuilt-API#encoding) to use while saving the string internally. |
| `byteCount` | **`D_Hex`** | `1` | Length limit for Hex [DataType]. <br> If the user enters lesser characters, `0` is padded to the left. |
| `endian` | **`D_Hex`** | `big` | Specifies the endianness of the displayed value.<br> Can be either `big` or `little`. |
| `min0` , `max0`<br> `min1` , `max1`<br> `min2` , `max2`<br> `min3` , `max3` | **`D_VecI*`<br> `D_VecU*`<br> `D_VecF`** | Same as `min` & `max` specified above | Lower & Upper limits for each individual member of the vector<br> (upto 4 members are allowed, hence the 4 set of constraints). |
| `name0`<br> `name1`<br> `name2`<br> `name3`<br> | **`D_VecI* `<br>`D_VecU*`<br> `D_VecF`** | `Index0`<br> `Index1`<br> `Index2`<br> `Index3`<br> | Names to be used for indicating the purpose of each individual member of the vector<br> For e.g. coordinates can have `name0: "X", name1: "Y"` . |
| `stepSize0`<br> `stepSize1`<br> `stepSize2`<br> `stepSize3`<br> | **`D_VecI* `<br>`D_VecU*`<br> `D_VecF`** | Same as `stepSize` specified above | Increment to be used for individual members of the vector |
| `choices`      | **`D_Choice`<br> `D_MultiChoice`** | None | Mandatory argument for specifying the list of choices to select from.<br> There is no type restriction on the individual elements. |
| `format` | **`D_Color`** | `ARGB` | Specifies the order in which the Red, Green, Blue & Alpha components need to be kept.<br><br>Can be any combination of letters `A, R, G, B` and any component that is not specified will not be altered.<br><br> You can use the keys below to set the skipped components' value for displaying in dialog. |
| `R`, `G`, `B`, `A`  | **`D_Color`** | `255` | Specifies the fixed value to use for the component color not included in the `format`. |
| `dataSize`     | **`D_Bool`** | `1` | Specifies the number of bytes to be used for saving the boolean result internally. |

<br>

>***Returns:** the saved value or `false` if it got cancelled OR input value was not saved*

<br>

### <u>GetSavedInput</u>

Retrieve an existing user input value that was previously saved with [GetUserInput].

*Syntax:*
```javascript
Exe.GetSavedInput(varName)
```

| Argument       | Description |
| --------       | ----------- |
| **`varName`**  | Variable Name which was used for saving the user input earlier. |

<br>

>***Returns:** the saved value or empty value if `varName` was not found*

<br>

### <u>ClearSavedInput</u>

Clears an existing user input that was previously saved with [GetUserInput].

*Syntax:*
```javascript
Exe.ClearSavedInput(varName)
```

| Argument       | Description |
| --------       | ----------- |
| **`varName`**  | Variable Name which was used for saving the user input earlier.<br> More useful for [Test Bench] when the **`Keep test inputs`** option is `ON`. |
|

<br>

## Patch setup functions

### <u>SetActivePatch</u>

Sets a patch as the active one. All other **Set\*** and **Add\*** functions setup changes into the active patch. This is equivalent to setting **`Exe.ActivePatch`** to the patch name directly.

*Syntax:*
```javascript
Exe.SetActivePatch(name)
```

| Argument   | Description |
| --------   | ----------- |
| **`name`** | The name of the Patch. |

<br>

### <u>ClearPatch</u>

Clears any modifications/changes staged and address allocations (in **`DIFF`** section) for the specified patch.

*Syntax:*
```javascript
Exe.ClearPatch(name)
```

| Argument   | Description |
| --------   | ----------- |
| **`name`** | The name of the Patch. |

<br>

### <u>ActivateGlobal</u>

The Exe has an inbuilt **`Global`** patch that can be used for staging changes and address allocations common to multiple patches. This function sets up the **`Global`** patch as active one.

*Syntax:*
```javascript
Exe.ActivateGlobal()
```

<br>

### <u>ClearGlobal</u>
Clears all modifications/changes staged and address allocations made with **`Global`** patch.

*Syntax:*
```javascript
Exe.ClearGlobal()
```

<br>

## Section retrieval functions

### <u>GetSectBegin</u>

Retrieves the starting address of a section.

*Syntax:*
```javascript
Exe.GetSectBegin(stype, [atype])
```

| Argument    | Description |
| --------    | ----------- |
| **`stype`** | [SectionType] specifying the section. |
| **`atype`** | Optional [AddrType] of the returned address.<br> If omitted the **`PHYSICAL`** address is returned. |

<br>

>***Returns:** the requested address or -1 in case of failure.*

<br>

### <u>GetSectEnd</u>

Retrieve the ending address of a section.

*Syntax:*
```javascript
Exe.GetSectEnd(stype, [atype])
```

| Argument    | Description |
| --------    | ----------- |
| **`stype`** | [SectionType] specifying the section. |
| **`atype`** | Optional [AddrType] of the returned address.<br> If omitted the **`PHYSICAL`** address is returned. |

<br>

>***Returns:** the requested address or -1 in case of failure.*

<br>

### <u>GetSectSize</u>

Retrieve the size of the section. Equivalent to **`Exe.GetSectEnd` - `Exe.GetSectBegin`**.

*Syntax:*
```javascript
Exe.GetSectSize(stype, [atype])
```

| Argument    | Description |
| --------    | ----------- |
| **`stype`** | [SectionType] specifying the section. |
| **`atype`** | Optional [AddrType] denoting the size required. <br> If omitted the **`PHYSICAL`** size is returned. |

<br>

>***Returns:** the requested size or 0 in case of failure.*

<br>

## Data Directory retrieval functions

### <u>GetDirAddr</u>

Retrieve the starting address of an Image Data Directory. It is also possible to 'reflect' the change from patches

*Syntax:*
```javascript
Exe.GetDirAddr(dtype, [atype], [reflect])
Exe.GetDirAddr(dtype, [reflect])
```

| Argument      | Description |
| --------      | ----------- |
| **`dtype`**   | [DirType] specifying the Data Directory. |
| **`atype`**   | Optional [AddrType] of the returned address.<br> If omitted the **`VIRTUAL`** address is returned. |
| **`reflect`** | Optional boolean to indicate whether existing changes done by patches should be 'reflect'ed.<br> Default is `false`. |

<br>

>***Returns:** the requested address or -1 in case of failure.*

<br>

### <u>GetDirSize</u>

Retrieve the size of an Image Data Directory. There is no `PHYSICAL` & `VIRTUAL` distinction for this one. As before, reflection can be done.

*Syntax:*
```javascript
Exe.GetDirSize(dtype, [reflect])
```

| Argument    | Description |
| --------    | ----------- |
| **`dtype`** | [DirType] specifying the Data Directory. |
| **`reflect`** | Optional boolean to indicate whether existing changes done by patches should be 'reflect'ed.<br> Default is `false`. |

<br>

>***Returns:** the requested size or 0 in case of failure.*

<br>

## Address Converters

### <u>Phy2Vir</u>

Converts a [PHYSICAL] address to [VIRTUAL].

*Syntax:*
```javascript
Exe.Phy2Vir(addr, [stype])
```

| Argument    | Description |
| --------    | ----------- |
| **`addr`**  | The **`PHYSICAL`** address to be converted. |
| **`stype`** | Optional [SectionType] to restrict conversion to a specific section<br> i.e. **`addr`** is only converted if it is in the section specified. |

<br>

>***Returns:** the **`VIRTUAL`** address or -1 in case of failure.*

<br>

### <u>Phy2Rva</u>

Converts a [PHYSICAL] address to Relative [VIRTUAL] address. Basically same as above - **`ImageBase`**.

*Syntax:*
```javascript
`Exe.Phy2Rva(addr, [stype])
```

| Argument    | Description |
| --------    | ----------- |
| **`addr`**  | The **`PHYSICAL`** address to be converted. |
| **`stype`** | Optional [SectionType] to restrict conversion to a specific section<br> i.e. **`addr`** is only converted if it is in the section specified. |

<br>

>***Returns:** the relative **`VIRTUAL`** address or -1 in case of failure.*

<br>

### <u>Vir2Phy</u>

Converts a [VIRTUAL] address to [PHYSICAL].

*Syntax:*
```javascript
Exe.Vir2Phy(addr, [stype])
```

| Argument    | Description |
| --------    | ----------- |
| **`addr`**  | The **`VIRTUAL`** address to be converted. |
| **`stype`** | Optional [SectionType] to restrict conversion to a specific section<br> i.e. **`addr`** is only converted if it is in the section specified. |

<br>

>***Returns:** the **`PHYSICAL`** address or -1 in case of failure.*

<br>

### <u>Rva2Phy</u>

Converts a relative [VIRTUAL] address to [PHYSICAL].

*Syntax:*
```javascript
Exe.Rva2Phy(addr, [stype])
```

| Argument    | Description |
| --------    | ----------- |
| **`addr`**  | The relative **`VIRTUAL`** address to be converted. |
| **`stype`** | Optional [SectionType] to restrict conversion to a specific section<br> i.e. **`addr`** is only converted if it is in the section specified. |

<br>

>***Returns:** the **`PHYSICAL`** address or -1 in case of failure.*

<br>

## Content Extractors

All the functions in this category allow for reflection of changes staged by patches while retrieving the data.

### <u>GetInt*</u>

Extracts `8` / `16` / `32` bits (`1` / `2` / `4` bytes) of data as a signed integer from specified address.

*Syntax:*
```javascript
Exe.GetInt8(from, [reflect])
Exe.GetInt16(from, [reflect])
Exe.GetInt32(from, [reflect])
```

| Argument   | Description |
| --------   | ----------- |
| **`from`** | The address in the **Exe** from where we need to extract the integer. |
| **`reflect`** | Optional boolean to indicate whether existing changes done by patches should be 'reflect'ed.<br> Default is `false`. |

<br>

>***Returns:** the extracted integer or 0 in case of failure.*

<br>

### <u>GetUint*</u>

Extracts `8` / `16` / `32` bits (`1` / `2` / `4` bytes) of data as an unsigned integer from specified address.

*Syntax:*
```javascript
Exe.GetUint8(from, [reflect])
Exe.GetUint16(from, [reflect])
Exe.GetUint32(from, [reflect])
```

| Argument   | Description |
| --------   | ----------- |
| **`from`** | The address in the **Exe** from where we need to extract the integer. |
| **`reflect`** | Optional boolean to indicate whether existing changes done by patches should be 'reflect'ed.<br> Default is `false`. |

<br>

>***Returns:** the extracted integer or 0 in case of failure.*

<br>

### <u>GetFloat</u>

Extracts `32` bits (`4` bytes) of data as a floating point number from specified address.

*Syntax:*
```javascript
Exe.GetFloat(from, [reflect])
```

| Argument   | Description |
| --------   | ----------- |
| **`from`** | The address in the **Exe** from where we need to extract the number. |
| **`reflect`** | Optional boolean to indicate whether existing changes done by patches should be 'reflect'ed.<br> Default is `false`. |

<br>

>***Returns:** the extracted floating point number or 0 in case of failure.*

<br>

### <u>GetBytes</u>

Extracts the specified number of bytes as a list (with all members as 8 bit unsigned integers).

*Syntax:*
```javascript
Exe.GetBytes(from, size, [reflect])
```

| Argument   | Description |
| --------   | ----------- |
| **`from`** | The address in the **Exe** from where we need to extract the bytes.<br> If it comes at the end of the file or is at a NULL byte, then an empty string is returned. |
| **`size`** | No of bytes to be read. |
| **`reflect`** | Optional boolean to indicate whether existing changes done by patches should be 'reflect'ed.<br> Default is `false`. |

<br>

>***Returns:** the extracted list or an empty list in case of failure.*

<br>

### <u>GetHex</u>

Extracts the specified number of bytes as a hex string.

*Syntax:*
```javascript
Exe.GetHex(from, size, [reflect])
```

| Argument   | Description |
| --------   | ----------- |
| **`from`** | The address in the **Exe** from where we need to extract the bytes.<br> If it comes at the end of the file then an empty string is returned. |
| **`size`** | No of bytes to be read. |
| **`reflect`** | Optional boolean to indicate whether existing changes done by patches should be 'reflect'ed.<br> Default is `false`. |

<br>

>***Returns:** the extracted hex string or empty string in case of failure.*

<br>

### <u>GetText</u>

Extracts the specified number of bytes (or till `\0`) as a text string.

*Syntax:*
```javascript
Exe.GetText(from, size, [reflect])
Exe.GetText(from, enc, [reflect])
Exe.GetText(from, enc, size, [reflect])
```

| Argument   | Description |
| --------   | ----------- |
| **`from`** | The address in the **Exe** from where we need to extract the bytes.<br> If it comes at the end of the file or is at a NULL byte, then an empty string is returned. |
| **`size`** | No of bytes to be read. The default is -1.<br> If it is negative then the tool looks for **NULL termination** to determine the size. |
| **`enc`**  | Optional [Encoding] of the text string. If omitted, the text will be **`ASCII`** encoded. |
| **`reflect`** | Optional boolean to indicate whether existing changes done by patches should be 'reflect'ed.<br> Default is `false`. |

<br>

>***Returns:** the extracted text string or empty string in case of failure.*

<br>

### <u>GetTgtAddr</u>

Extracts the specified number of bytes as a distance value and calculate the target address.

The address specified is expected to be following a Direct Call or Jump opcode.

*Syntax:*
```javascript
Exe.GetTgtAddr(source, [reflect])
Exe.GetTgtAddr(source, atype, [reflect])
Exe.GetTgtAddr(source, travel, [reflect])
Exe.GetTgtAddr(source, atype, travel, [reflect])
```

| Argument     | Description |
| --------     | ----------- |
| **`source`** | The source address from where we need to retrieve the distance value. |
| **`travel`** | No of bytes to read. Should be either 1, 2 or 4. Default is 4. |
| **`atype`**  | Optional [AddrType] of the returned address.<br> If omitted the **`VIRTUAL`** address is returned. |
| **`reflect`** | Optional boolean to indicate whether existing changes done by patches should be 'reflect'ed.<br> Default is `false`. |

<br>

>***Returns:** the calculated target address or -1 in case of failure.*

<br>

## Content query functions

### <u>FindHex</u>

Searches the **Exe** for a hex pattern in forward direction.

*Syntax:*
```javascript
Exe.FindHex(pattern, [from], [to])
```

| Argument      | Description |
| --------      | ----------- |
| **`pattern`** | The hex pattern to look for. It can contain wildcard characters such as `?`, `[`, `.` and `]`.<br> See [Writing scripts](Script-Writing) for more details. |
| **`from`**    | The address where the search should start. The default is -1.<br> If it is negative, then the search starts from the beginning of the **`CODE`** section. |
| **`to`**      | The address where the search should end. The default is -1.<br> If it is negative, then the search proceeds till the end of the **`CODE`** section. |

<br>

>***Returns:** the matched address or -1 in case of failure.*

<br>

### <u>FindHexN</u>

Same as [FindHex](#findhex) but looks for multiple matches.

*Syntax:*
```javascript
Exe.FindHexN(pattern, [from], [to])
Exe.FindHexN(maxCount, pattern, [from], [to])
Exe.FindHexN(minCount, maxCount, pattern, [from], [to])
```

| Argument      | Description |
| --------      | ----------- |
| **`minCount`** | Optional minimum no. of matches to pick up.<br> If there isn't enough matches then an empty list is returned. |
| **`maxCount`** | Optional maximum no. of matches to pick up.<br> If omitted, all the matching addresses are retrieved (> `minCount` if specified). |
| **`pattern`** | The hex pattern to look for.<br> It can contain wildcard characters such as `?`, `[`, `.` and `]`.<br> See [Writing scripts](Script-Writing) for more details. |
| **`from`**    | Optional address where the search should start.<br> If omitted or negative, then the search starts from the beginning of the **`CODE`** section. |
| **`to`**      | Optional address where the search should end. <br> If omitted or negative, then the search proceeds till the end of the **`CODE`** section. |

<br>

>***Returns:** the list of matching addresses or an empty list in case of failure.*

<br>

### <u>FindLastHex</u>

Searches the **Exe** for a hex pattern in reverse direction i.e. greater to lesser addresses. Therefore the last match is picked up.

*Syntax:*
```javascript
Exe.FindLastHex(pattern, [from], [to])
```

| Argument      | Description |
| --------      | ----------- |
| **`pattern`** | The hex pattern to look for.<br> It can contain wildcard characters such as `?`, `[`, `.` and `]`.<br> See [Writing scripts](Script-Writing) for more details. |
| **`from`**    | Optional address where the search should start.<br> If omitted or negative, then the search starts from the end of the **`CODE`** section. |
| **`to`**      | Optional address where the search should end.<br> If omitted or negative, then the search proceeds till the beginning of the **`CODE`** section. |

<br>

>***Returns:** the matched address or -1 in case of failure.*

<br>

### <u>FindLastHexN</u>

Same as [FindLastHex](#findlasthex) but looks for multiple matches. The last match is picked up first and the list will be in descending order as a result.

*Syntax:*
```javascript
Exe.FindLastHexN(pattern, [from], [to])
Exe.FindLastHexN(maxCount, pattern, [from], [to])
Exe.FindLastHexN(minCount, maxCount, pattern, [from], [to])
```

| Argument      | Description |
| --------      | ----------- |
| **`minCount`** | Optional minimum no. of matches to pick up.<br> If there isn't enough matches then an empty list is returned. |
| **`maxCount`** | Optional maximum no. of matches to pick up.<br> If omitted, all the matching addresses are retrieved (> `minCount` if specified). |
| **`pattern`** | The hex pattern to look for. It can contain wildcard characters such as `?`, `[`, `.` and `]`.<br> See [Writing scripts](Script-Writing) for more details. |
| **`from`**    | Optional address where the search should start.<br> If omitted or negative, then the search starts from the end of the **`CODE`** section. |
| **`to`**      | Optional address where the search should end.<br> If omitted or negative, then the search proceeds till the beginning of the **`CODE`** section. |

<br>

>***Returns:** the list of matching addresses or an empty list in case of failure.*

<br>

### <u>FindText</u>

Searches the **Exe** for a text string in forward direction with options for **encoding & case sensitivity**.

*Syntax:*
```javascript
Exe.FindText(text, [from], [to])
Exe.FindText(text, atype, [from], [to])
Exe.FindText(text, atype, prefixNull, [from], [to])
Exe.FindText(text, prefixNull, [from], [to])
Exe.FindText(text, prefixNull, suffixNull, [from], [to])
Exe.FindText(text, atype, prefixNull, suffixNull, [from], [to])

Exe.FindText(text, cs, [from], [to])
Exe.FindText(text, cs, atype, [from], [to])
Exe.FindText(text, cs, atype, prefixNull, [from], [to])
Exe.FindText(text, cs, prefixNull, [from], [to])
Exe.FindText(text, cs, prefixNull, suffixNull, [from], [to])
Exe.FindText(text, cs, atype, prefixNull, suffixNull, [from], [to])

Exe.FindText(text, enc, [from], [to])
Exe.FindText(text, enc, atype, [from], [to])
Exe.FindText(text, enc, atype, prefixNull, [from], [to])
Exe.FindText(text, enc, prefixNull, [from], [to])
Exe.FindText(text, enc, prefixNull, suffixNull, [from], [to])
Exe.FindText(text, enc, atype, prefixNull, suffixNull, [from], [to])
```

| Argument         | Description |
| --------         | ----------- |
| **`text`**       | The text string to look for. |
| **`cs`**         | Optional case [Sensitivity] of the text string.<br> If omitted, match will be **`CASE_SENSITIVE`**.<br> Only works with the default encoding i.e. **`ASCII`**. |
| **`enc`**        | Optional [Encoding] of the text string.<br> If omitted, the text will be considered to be **`ASCII`** encoded. |
| **`atype`**      | Optional [AddrType] of the returned address.<br> If omitted, the **`VIRTUAL`** address is returned. |
| **`prefixNull`** | Optional Boolean indicating whether we should only match when a NULL byte is present before the text string.<br> If omitted, NULL is prefixed |
| **`suffixNull`** | Optional Boolean indicating whether we should only match when a NULL byte is present after the text string.<br> If omitted, NULL is suffixed |
| **`from`**       | Optional address where the search should start.<br> If omitted or negative, then the search occurs within both **`DATA`** & **`DATA2`** sections. |
| **`to`**         | Optional address where the search should end.<br> If omitted or negative, then the search proceeds till the end of the **`DATA/DATA2`** sections OR the end of the file if `from` address is provided|

<br>

>***Returns:** the matched address or -1 in case of failure.*

<br>

### <u>FindTextN</u>

Same as [FindText](#findtext) but looks for multiple matches.

*Syntax:*
```javascript
Exe.FindTextN(text, [from], [to])
Exe.FindTextN(text, atype, [from], [to])
Exe.FindTextN(text, atype, prefixNull, [from], [to])
Exe.FindTextN(text, prefixNull, [from], [to])
Exe.FindTextN(text, prefixNull, suffixNull, [from], [to])
Exe.FindTextN(text, atype, prefixNull, suffixNull, [from], [to])

Exe.FindTextN(text, cs, [from], [to])
Exe.FindTextN(text, cs, atype, [from], [to])
Exe.FindTextN(text, cs, atype, prefixNull, [from], [to])
Exe.FindTextN(text, cs, prefixNull, [from], [to])
Exe.FindTextN(text, cs, prefixNull, suffixNull, [from], [to])
Exe.FindTextN(text, cs, atype, prefixNull, suffixNull, [from], [to])

Exe.FindTextN(text, enc, [from], [to])
Exe.FindTextN(text, enc, atype, [from], [to])
Exe.FindTextN(text, enc, atype, prefixNull, [from], [to])
Exe.FindTextN(text, enc, prefixNull, [from], [to])
Exe.FindTextN(text, enc, prefixNull, suffixNull, [from], [to])
Exe.FindTextN(text, enc, atype, prefixNull, suffixNull, [from], [to])

Exe.FindTextN(count, text, [from], [to])
Exe.FindTextN(count, text, atype, [from], [to])
Exe.FindTextN(count, text, atype, prefixNull, [from], [to])
Exe.FindTextN(count, text, prefixNull, [from], [to])
Exe.FindTextN(count, text, prefixNull, suffixNull, [from], [to])
Exe.FindTextN(count, text, atype, prefixNull, suffixNull, [from], [to])

Exe.FindTextN(count, text, cs, [from], [to])
Exe.FindTextN(count, text, cs, atype, [from], [to])
Exe.FindTextN(count, text, cs, atype, prefixNull, [from], [to])
Exe.FindTextN(count, text, cs, prefixNull, [from], [to])
Exe.FindTextN(count, text, cs, prefixNull, suffixNull, [from], [to])
Exe.FindTextN(count, text, cs, atype, prefixNull, suffixNull, [from], [to])

Exe.FindTextN(count, text, enc, [from], [to])
Exe.FindTextN(count, text, enc, atype, [from], [to])
Exe.FindTextN(count, text, enc, atype, prefixNull, [from], [to])
Exe.FindTextN(count, text, enc, prefixNull, [from], [to])
Exe.FindTextN(count, text, enc, prefixNull, suffixNull, [from], [to])
Exe.FindTextN(count, text, enc, atype, prefixNull, suffixNull, [from], [to])
```

| Argument         | Description |
| --------         | ----------- |
| **`count`**      | Optional maximum no of matches to pick up.<br> If omitted, all the matching addresses are retrieved. |
| **`text`**       | The text string to look for. |
| **`cs`**         | Optional case [Sensitivity] of the text string.<br> If omitted, match will be **`CASE_SENSITIVE`**.<br> Only works with the default encoding i.e. **`ASCII`**. |
| **`enc`**        | Optional [Encoding] of the text string.<br> If omitted, the text will be considered to be **`ASCII`** encoded. |
| **`atype`**      | Optional [AddrType] of the returned address.<br> If omitted, the **`VIRTUAL`** address is returned. |
| **`prefixNull`** | Optional Boolean indicating whether we should only match when a NULL byte is present before the text string.<br> If omitted, NULL is prefixed |
| **`suffixNull`** | Optional Boolean indicating whether we should only match when a NULL byte is present after the text string.<br> If omitted, NULL is suffixed |
| **`from`**       | Optional address where the search should start.<br> If omitted or negative, then the search occurs within both **`DATA`** & **`DATA2`** sections. |
| **`to`**         | Optional address where the search should end.<br> If omitted or negative, then the search proceeds till the end of the **`DATA/DATA2`** sections OR the end of the file if `from` address is provided|

<br>

>***Returns:** the list of matching addresses or an empty list in case of failure.*

<br>

### <u>FindLastText</u>

Searches the **Exe** for a text string in reverse direction i.e. greater to lesser addresses. Therefore the last match is picked up.

*Syntax:*
```javascript
Exe.FindLastText(text, [from], [to])
Exe.FindLastText(text, atype, [from], [to])
Exe.FindLastText(text, atype, prefixNull, [from], [to])
Exe.FindLastText(text, prefixNull, [from], [to])
Exe.FindLastText(text, prefixNull, suffixNull, [from], [to])
Exe.FindLastText(text, atype, prefixNull, suffixNull, [from], [to])

Exe.FindLastText(text, cs, [from], [to])
Exe.FindLastText(text, cs, atype, [from], [to])
Exe.FindLastText(text, cs, atype, prefixNull, [from], [to])
Exe.FindLastText(text, cs, prefixNull, [from], [to])
Exe.FindLastText(text, cs, prefixNull, suffixNull, [from], [to])
Exe.FindLastText(text, cs, atype, prefixNull, suffixNull, [from], [to])

Exe.FindLastText(text, enc, [from], [to])
Exe.FindLastText(text, enc, atype, [from], [to])
Exe.FindLastText(text, enc, atype, prefixNull, [from], [to])
Exe.FindLastText(text, enc, prefixNull, [from], [to])
Exe.FindLastText(text, enc, prefixNull, suffixNull, [from], [to])
Exe.FindLastText(text, enc, atype, prefixNull, suffixNull, [from], [to])
```

| Argument         | Description |
| --------         | ----------- |
| **`text`**       | The text string to look for. |
| **`cs`**         | Optional case [Sensitivity] of the text string. If omitted, match will be **`CASE_SENSITIVE`**.<br> Only works with the default encoding i.e. **`ASCII`**. |
| **`enc`**        | Optional [Encoding] of the text string.<br> If omitted, the text will be considered to be **`ASCII`** encoded. |
| **`atype`**      | Optional [AddrType] of the returned address.<br> If omitted, the **`VIRTUAL`** address is returned. |
| **`prefixNull`** | Optional Boolean indicating whether we should only match when a NULL byte is present before the text string.<br> If omitted, NULL is prefixed |
| **`suffixNull`** | Optional Boolean indicating whether we should only match when a NULL byte is present after the text string.<br> If omitted, NULL is suffixed |
| **`from`**       | Optional address where the search should start.<br> If omitted or negative, then the search occurs within both **`DATA2`** & **`DATA`** sections. **`DATA2`** is searched first. |
| **`to`**         | Optional address where the search should end.<br> If omitted or negative, then the search proceeds till the beginning of the **`DATA2/DATA`** sections OR the beginning of the file if `from` address is provided. |

<br>

>***Returns:** the matched address or -1 in case of failure.*

<br>

### <u>FindLastTextN</u>

Same as [FindLastText](#findlasttext) but looks for multiple matches. The last match is picked up first and the list will be in descending order as a result.

*Syntax:*
```javascript
Exe.FindLastTextN(text, [from], [to])
Exe.FindLastTextN(text, atype, [from], [to])
Exe.FindLastTextN(text, atype, prefixNull, [from], [to])
Exe.FindLastTextN(text, prefixNull, [from], [to])
Exe.FindLastTextN(text, prefixNull, suffixNull, [from], [to])
Exe.FindLastTextN(text, atype, prefixNull, suffixNull, [from], [to])

Exe.FindLastTextN(text, cs, [from], [to])
Exe.FindLastTextN(text, cs, atype, [from], [to])
Exe.FindLastTextN(text, cs, atype, prefixNull, [from], [to])
Exe.FindLastTextN(text, cs, prefixNull, [from], [to])
Exe.FindLastTextN(text, cs, prefixNull, suffixNull, [from], [to])
Exe.FindLastTextN(text, cs, atype, prefixNull, suffixNull, [from], [to])

Exe.FindLastTextN(text, enc, [from], [to])
Exe.FindLastTextN(text, enc, atype, [from], [to])
Exe.FindLastTextN(text, enc, atype, prefixNull, [from], [to])
Exe.FindLastTextN(text, enc, prefixNull, [from], [to])
Exe.FindLastTextN(text, enc, prefixNull, suffixNull, [from], [to])
Exe.FindLastTextN(text, enc, atype, prefixNull, suffixNull, [from], [to])

Exe.FindLastTextN(count, text, [from], [to])
Exe.FindLastTextN(count, text, atype, [from], [to])
Exe.FindLastTextN(count, text, atype, prefixNull, [from], [to])
Exe.FindLastTextN(count, text, prefixNull, [from], [to])
Exe.FindLastTextN(count, text, prefixNull, suffixNull, [from], [to])
Exe.FindLastTextN(count, text, atype, prefixNull, suffixNull, [from], [to])

Exe.FindLastTextN(count, text, cs, [from], [to])
Exe.FindLastTextN(count, text, cs, atype, [from], [to])
Exe.FindLastTextN(count, text, cs, atype, prefixNull, [from], [to])
Exe.FindLastTextN(count, text, cs, prefixNull, [from], [to])
Exe.FindLastTextN(count, text, cs, prefixNull, suffixNull, [from], [to])
Exe.FindLastTextN(count, text, cs, atype, prefixNull, suffixNull, [from], [to])

Exe.FindLastTextN(count, text, enc, [from], [to])
Exe.FindLastTextN(count, text, enc, atype, [from], [to])
Exe.FindLastTextN(count, text, enc, atype, prefixNull, [from], [to])
Exe.FindLastTextN(count, text, enc, prefixNull, [from], [to])
Exe.FindLastTextN(count, text, enc, prefixNull, suffixNull, [from], [to])
Exe.FindLastTextN(count, text, enc, atype, prefixNull, suffixNull, [from], [to])
```

| Argument         | Description |
| --------         | ----------- |
| **`count`**      | Optional maximum no of matches to pick up.<br> If omitted, all the matching addresses are retrieved. |
| **`text`**       | The text string to look for. |
| **`cs`**         | Optional case [Sensitivity] of the text string. If omitted, match will be **`CASE_SENSITIVE`**.<br> Only works with the default encoding i.e. **`ASCII`**. |
| **`enc`**        | Optional [Encoding] of the text string.<br> If omitted, the text will be considered to be **`ASCII`** encoded. |
| **`atype`**      | Optional [AddrType] of the returned address.<br> If omitted, the **`VIRTUAL`** address is returned. |
| **`prefixNull`** | Optional Boolean indicating whether we should only match when a NULL byte is present before the text string.<br> If omitted, NULL is prefixed |
| **`suffixNull`** | Optional Boolean indicating whether we should only match when a NULL byte is present after the text string.<br> If omitted, NULL is suffixed |
| **`from`**       | Optional address where the search should start.<br> If omitted or negative, then the search occurs within both **`DATA2`** & **`DATA`** sections. **`DATA2`** is searched first. |
| **`to`**         | Optional address where the search should end.<br> If omitted or negative, then the search proceeds till the beginning of the **`DATA2/DATA`** sections OR the beginning of the file if `from` address is provided. |

<br>

>***Returns:** the list of matching addresses or an empty list in case of failure.*

<br>

### <u>FindFunc</u>

Searches the **Exe** for the **`VIRTUAL`** address of an imported function.

Any function that was found for a loaded client, gets cached, to avoid repetitive searching.

*Syntax:*
```javascript
Exe.FindFunc(name, [dllName])
Exe.FindFunc(ordinal, dllName)
Exe.FindFunc(name, ordinal, [dllName])
```

| Argument      | Description |
| --------      | ----------- |
| **`name`**    | Optional name of the function.<br> Either this or the `ordinal` need to be specified.|
| **`ordinal`** | Optional ordinal number of the function. |
| **`dllName`** | Optional name of the DLL it got imported from.<br> If provided, then the search gets restricted to that DLL alone. |

<br>

>***Returns:** The address of the function or -1 if not found.*

<br>

## Allocation Functions

To safely use the **`Set`** functions for staging changes in **`DIFF`** section, you need to allocate the required number of unused bytes first.

The **`DIFF`** section is intended to be a dynamically growing section and these functions end up enabling it's growth.

### <u>Allocate</u>

Searches the **Exe**'s **`DIFF`** section for the specified number of unused bytes, sets up the allocation and returns the list `[ PHYSICAL address, VIRTUAL address, Size allocated ]` when successful

The size required can be specified either directly or as a [User Input](#user-input-functions) (using it's variable name).
In case of failure, a `Space Allocation Failed` error is flagged/reported.

*Syntax:*
```javascript
Exe.Allocate(size, [snap])
Exe.Allocate(varName)
```

| Argument      | Description |
| ------------- | ----------- |
| **`size`**    | The no of bytes to allocate |
| **`snap`**    | Optional snapping value. If provided, the starting address will be a multiple of this value.<br> The default is 1. One use case is if you want to keep function code aligned to 0x10. |
| **`varName`** | Variable name of the previously saved user input.<br> No of bytes allocated = size of the internal byte array used to save the value. |

<br>

>***Returns:** [Phy Addr, Vir Addr, Size allocated] or empty list in case of failure.*

<br>

### <u>FreeUp</u>

Used for freeing up previously allocated spaces in **`DIFF`** section done with [Allocate](#allocate) function


*Syntax:*
```javascript
Exe.FreeUp(addr, size)
```

| Argument      | Description |
| ------------- | ----------- |
| **`addr`**    | The starting address from where we need to free up the space |
| **`size`**    | The no of bytes to de-allocate/free |

<br>

## Content setters

All the functions listed below stage changes for overwriting some existing data OR [pre-allocated](#allocation-functions) addresses in the **`DIFF`** section. They can only be run from [Patch Functions].

### <u>SetInt*</u>

Adds an entry to overwrite `8` / `16` / `32` bits (`1` / `2` / `4` bytes) of data with a signed integer.

*Syntax:*
```javascript
Exe.SetInt8(addr, value)
Exe.SetInt16(addr, value)
Exe.SetInt32(addr, value)
```

| Argument    | Description |
| --------    | ----------- |
| **`addr`**  | The address where the data needs to be changed. |
| **`value`** | The replacement integer value. |

<br>

>***Returns:** `true` if successful else `false`.*

<br>

### <u>SetUint*</u>

Adds an entry to overwrite `8` / `16` / `32` bits (`1` / `2` / `4` bytes) of data with an unsigned integer.

*Syntax:*
```javascript
Exe.SetUint8(addr, value)
Exe.SetUint16(addr, value)
Exe.SetUint32(addr, value)
```

| Argument    | Description |
| --------    | ----------- |
| **`addr`**  | The address where the data needs to be changed. |
| **`value`** | The replacement integer value. |

<br>

>***Returns:** `true` if successful else `false`.*

<br>

### <u>SetFloat</u>

Adds an entry to overwrite `32` bits (`4` bytes) of data with a floating point number.

*Syntax:*
```javascript
Exe.SetFloat(addr, value)
```

| Argument    | Description |
| --------    | ----------- |
| **`addr`**  | The address where the data needs to be changed. |
| **`value`** | The replacement floating point value. |

<br>

>***Returns:** `true` if successful else `false`.*

<br>

### <u>SetBytes</u>

Adds an entry to overwrite data with the provided list of bytes.

*Syntax:*
```javascript
Exe.SetBytes(addr, bytelist)
```

| Argument        | Description |
| --------        | ----------- |
| **`addr`**      | The address where the data needs to be changed. |
| **`bytelist`**  | The replacement data expressed as a list of bytes. |

<br>

>***Returns:** the number of bytes affected or 0 in case of failure.*

<br>

### <u>SetHex</u>

Adds an entry to overwrite data with a hex string.

*Syntax:*
```javascript
Exe.SetHex(addr, hexstring)
```

| Argument        | Description |
| --------        | ----------- |
| **`addr`**      | The address where the data needs to be changed. |
| **`hexstring`** | The replacement data expressed as a hex string. |

<br>

>***Returns:** the number of bytes affected or 0 in case of failure.*

<br>

### <u>SetText</u>

Adds an entry to overwrite data with a text string.

*Syntax:*
```javascript
Exe.SetText(addr, text, [enc])
```

| Argument   | Description |
| --------   | ----------- |
| **`addr`** | The address where the data needs to be changed. |
| **`text`** | The replacement data expressed as a text string. |
| **`enc`**  | Optional [Encoding] of the text string. If omitted, the text will be considered to be **`ASCII`** encoded. |

<br>

>***Returns:** the number of bytes affected or 0 in case of failure.*

<br>

### <u>SetFromVar</u>

Adds an entry to overwrite data with a previously saved user input value.

*Syntax:*
```javascript
Exe.SetFromVar(addr, varName)
```

| Argument      | Description |
| --------      | ----------- |
| **`addr`**    | The address where the data needs to be changed. |
| **`varName`** | Variable name of the user input.<br> Only works if the value was saved internally as a byte array.<br> No of bytes to alter = the size of the array. |

<br>

>***Returns:** the number of bytes affected or 0 in case of failure.*

<br>

### <u>SetNOPs</u>

Adds an entry to overwrite data with `NOP` instructions.

*Syntax:*
```javascript
Exe.SetNOPs(addr, [count])**
```

| Argument    | Description |
| --------    | ----------- |
| **`addr`**  | The address where the data needs to be changed. |
| **`count`** | The no of NOPs to be added. If omitted only 1 `NOP` is added.<br> Similarly if **`count`** > 6, then a `JMP` instruction is added to skip over the `NOP` s internally to avoid CPU cycle wastage. |

<br>

>***Returns:** `true` if successful else `false`.*

<br>

### <u>SetJMP</u>

Adds an entry to change the instruction at the specified address to a `JMP`. Short & Long jumps are taken care of automatically.

Works in 2 ways based on the arguments
- Enforcing an existing conditional jump OR
-  Create a new jump to specified target address.

```
Exe.SetJMP(from) => 1st form
Exe.SetJMP(from, to, [extraNOPs])
Exe.SetJMP(from, to, tgtType, [extraNOPs])
```

| Argument    | Description |
| --------    | ----------- |
| **`from`**  | The address where the `JMP` needs to be put.<br>For the 1st form, there should be a conditional jump at this location. |
| **`to`**    | The destination address for the `JMP`. |
| **`tgtType`**   | Optional [AddrType] of the **`to`** address.<br> If omitted, then the **`to`** address is expected to be **`VIRTUAL`**. |
| **`extraNOPs`** | Optional no. of extra `NOP` instructions to add after the `JMP`.<br> If omitted none are added. Used for alignment purposes. |

<br>

>***Returns:** `true` if successful else `false`.*

<br>

### <u>SetCALL</u>

Adds an entry to change the instruction at the specified address to a `CALL`.

*Syntax:*
```javascript
Exe.SetCALL(from, to, [extraNOPs])
Exe.SetCALL(from, to, tgtType, [extraNOPs])
```

| Argument    | Description |
| --------    | ----------- |
| **`from`**  | The address where the `CALL` needs to be put. |
| **`to`**    | The destination address for the `CALL`. |
| **`tgtType`**   | Optional [AddrType] of the **`to`** address.<br> If omitted, then the **`to`** address is expected to be **`VIRTUAL`**. |
| **`extraNOPs`** | Optional no. of extra `NOP` instructions to add after the `CALL`.<br> If omitted none are added. Used for alignment purposes. |

<br>

>***Returns:** `true` if successful else `false`.*

<br>

### <u>SetTgtAddr</u>

Adds an entry to overwrite data with a distance value targeting another address (like after `JMP`).

*Syntax:*
```javascript
Exe.SetTgtAddr(from, to, [tgtType])
```

| Argument    | Description |
| --------    | ----------- |
| **`from`**  | The address from where the distance value need to be calculated and placed as well. |
| **`to`**    | The destination address. |
| **`tgtType`**   | Optional [AddrType] of the **`to`** address.<br> If omitted, then the **`to`** address is expected to be **`VIRTUAL`**. |

<br>

>***Returns:** `true` if successful else `false`.*

<br>

### <u>SetDirAddr</u>

Adds an entry to change the starting address of an Image Data Directory.

*Syntax:*
```javascript
Exe.SetDirAddr(dtype, addr, [atype])
```

| Argument    | Description |
| --------    | ----------- |
| **`dtype`** | [DirType] of the Data Directory. |
| **`addr`**  | The new starting address. |
| **`atype`** | Optional [AddrType] of the **`target`**.<br> If omitted, then **`addr`** is expected to be **`VIRTUAL`**. |

<br>

>***Returns:** `true` if successful else `false`.*

<br>

### <u>SetDirSize</u>

Adds an entry to change the size of an Image Data Directory.

*Syntax:*
```javascript
Exe.SetDirSize(dtype, size)
```

| Argument    | Description |
| --------    | ----------- |
| **`dtype`** | [DirType] of the Data Directory. |
| **`size`**  | The new size. |

<br>

>***Returns:** `true` if successful else `false`.*

<br>

## Direct insertion functions

All the functions listed below stage changes for adding new data to the **`DIFF`** section without needing to pre-allocate the addresses seperately.

Essentially they are combinations of [Allocate](#allocate) function with the [Setters](#content-setters) listed above.

Just like the **'setters'**, these functions can only be run from [Patch Functions] as well.

<br>

### <u>AddInt*</u>

Adds an entry to insert a signed integer occupying `8` / `16` / `32` bits (`1` / `2` / `4` bytes) of space.

*Syntax:*
```javascript
Exe.AddInt8(value)
Exe.AddInt16(value)
Exe.AddInt32(value)
```

| Argument    | Description |
| --------    | ----------- |
| **`value`** | The new signed integer value to be inserted. |

<br>

>***Returns:** [PHYSICAL address, VIRTUAL address, Size allocated] or empty list in case of failure*

<br>

### <u>AddUint*</u>

Adds an entry to insert an unsigned integer occupying `8` / `16` / `32` bits (`1` / `2` / `4` bytes) of space.

*Syntax:*
```javascript
Exe.AddUint8(value)
Exe.AddUint16(value)
Exe.AddUint32(value)
```

| Argument    | Description |
| --------    | ----------- |
| **`value`** | The new unsigned integer value to be inserted. |

<br>

>***Returns:** [PHYSICAL address, VIRTUAL address, Size allocated] or empty list in case of failure*

<br>

### <u>AddFloat</u>

Adds an entry to insert a floating point number occupying `32` bits (`4` bytes) of space.

*Syntax:*
```javascript
Exe.AddFloat(value)
```

| Argument    | Description |
| --------    | ----------- |
| **`value`** | The new floating point value to be inserted. |

<br>

>***Returns:** [PHYSICAL address, VIRTUAL address, Size allocated] or empty list in case of failure*

<br>

### <u>AddBytes</u>

Adds an entry to insert a list of bytes.

*Syntax:*
```javascript
Exe.AddBytes(bytelist)
```

| Argument        | Description |
| --------        | ----------- |
| **`bytelist`**  | The data to be inserted expressed as a list of bytes. |

<br>

>***Returns:** [PHYSICAL address, VIRTUAL address, Size allocated] or empty list in case of failure*

<br>

### <u>AddHex</u>

Adds an entry to insert a hex string.

*Syntax:*
```javascript
Exe.AddHex(hexstring)
```

| Argument        | Description |
| --------        | ----------- |
| **`hexstring`** | The data to be inserted expressed as a hex string. |

<br>

>***Returns:** [PHYSICAL address, VIRTUAL address, Size allocated] or empty list in case of failure*

<br>

### <u>AddText</u>

Adds an entry to insert a text string.

*Syntax:*
```javascript
Exe.AddText(text, [enc])
```

| Argument   | Description |
| --------   | ----------- |
| **`text`** | The data to be inserted expressed as a text string. |
| **`enc`**  | Optional [Encoding] of the text string.<br> If omitted, the text will be considered to be **`ASCII`** encoded. |

<br>

>***Returns:** [PHYSICAL address, VIRTUAL address, Size allocated] or empty list in case of failure*

<br>

### <u>AddFromVar</u>

Adds an entry to insert a previously saved user input value.

*Syntax:*
```javascript
Exe.AddFromVar(addr, varName)
```

| Argument      | Description |
| --------      | ----------- |
| **`varName`** | Variable name of the user input.<br> Only works if the value was saved internally as a byte array |

<br>

>***Returns:** [PHYSICAL address, VIRTUAL address, Size allocated] or empty list in case of failure*

<br>

## Change related functions

###	<u>UndoChanges</u>
Both the [Setters](#content-setters) & [Inserters](#content-setters) can be used to stage changes. 

While deselecting a patch automatically removes it's associated modifications, sometimes you need to revert a particular set of changes explicitly. For this purpose you can use this function.

*Syntax:*
```javascript
Exe.UndoChanges(addr, size)
```

| Argument   | Description |
| --------   | ----------- |
| **`addr`** | Starting address from where we need to remove the changes |
| **`size`** | The no. of bytes that need to be reverted back to original state |

<br>

### <u>RevealChanges</u>
Enables reporting of changes that are going to be made while applying patches. 

**Exe** object makes use of a script function called **`PatchReporter`** to report the changes. Currently it adds the info to the [Script Window](Script-Window) and to the log file if Logging has started.


*Syntax:*
```javascript
Exe.RevealChanges()
```

<br>

### <u>ConcealChanges</u>
Direct opposite of the above. Useful for hiding changes from prying eyes. 

*Syntax:*
```javascript
Exe.ConcealChanges()
```

<br>

## Tagging functions
The **Exe** now supports 'tagging' a set of staged changes and allocations with a name irrespective of which patch has them. This enables checking for presence of these changes as well as clearing them easily if not needed.

### <u>BeginTag</u>
Used for enabling the **Exe** to save all changes and allocations that follow under this tag. When the patch is over, the recordng is automatically stopped.

Similarly if you use **BeginTag** again with the same name, previous staged changes (and optionally allocations) are removed.

*Syntax:*
```javascript
Exe.BeginTag(name, [freePrev])
```

| Argument    | Description |
| --------    | ----------- |
| **`name`**  | The name of the tag to enable. |
| **`freePrev`**  | Optional boolean to indicate whether any allocations previously made under this tag need to be freed too. |

<br>

### <u>EndTag</u>

Counterpart to **BeginTag** for stopping the save to tag procedure.

```javascript
Exe.EndTag()
```

<br>

### <u>DelTag</u>

Removes an existing tag and all changes & allocations attached to it.

```javascript
Exe.DelTag()
```

<br>

### <u>HasTag</u>

Checks for the presence of an existing tag previously defined with **Exe.BeginTag** function.

```javascript
Exe.HasTag()
```

<br>

>***Returns:** `true` if present else `false`.*

<br>

[**Return to top**](#table-of-contents)

<br>

## Further reading

- [Warp object](Warp-Object)
- [System object](System-Object)
- [Inbuilt API](Inbuilt-API)
- [Scripted API](Scripted-API)
- [Writing scripts](Writing-Scripts)

[SectionType]: Inbuilt-API#sectiontype
[AddrType]: Inbuilt-API#addrtype
[PHYSICAL]: Inbuilt-API#addrtype
[VIRTUAL]: Inbuilt-API#addrtype
[DataType]: Inbuilt-API#datatype
[DirType]: Inbuilt-API#dirtype
[Encoding]: Inbuilt-API#encoding
[Sensitivity]: Inbuilt-API#sensitivity

[GetUserInput]: #getuserinput
[Test Bench]: Test-Bench
[Patch Functions]: Writing-Patches#patch-functions
[Input dialog]: Input-Dialog