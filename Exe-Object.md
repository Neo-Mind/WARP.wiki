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
	- [FindSpace](#findspace)
- [Content setters](#content-setters)
	- [SetInt*](#setint)
	- [SetUint*](#setuint)
	- [SetHex](#sethex)
	- [SetText](#settext)
	- [SetFromVar](#setfromvar)
	- [SetNOPs](#setnops)
	- [SetJMP](#setjmp)
	- [SetCALL](#setcall)
	- [SetTgtAddr](#settgtaddr)
	- [SetDirAddr](#setdiraddr)
	- [SetDirSize](#setdirsize)
- [Content insertion functions](#content-insertion-functions)
	- [AddHex](#addhex)
	- [AddText](#addtext)
	- [AddFromVar](#addfromvar)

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
| `minWidth`<br> `minHeight` | All of them | Auto fit to contents | Override the minimum width & height of the dialog<br> Useful when the prompt & input field(s) make the dialog too small. |
| `acceptText`   | All of them | `Yes` for **`D_Bool`**<br> `OK` for the other [DataType]s | Label to use for the accept button. |
| `rejectText`   | All of them | `No` for **`D_Bool`** <br> `Cancel` for the other [DataType]s | Label to use for the reject button. |
| `saveDefault`  | All of them | `true` for **`D_InFile`, `D_OutFile` & `D_Folder`**<br> `false` for other [DataType]s | Indicates whether the tool should save default values or not when the user chooses them.<br> If the default value need not be saved then the function returns `false` when the user picks the default value. |
| `saveAsBytes`  | All of them | `false` for **`D_Vec*`, `D_MultiChoice` & `D_Bool`**<br> `true` for other [DataType]s | Indicates whether the tool should save the internal byte array representation as well. |
| `min` , `max`  | **`D_Int*`<br> `D_Uint*`<br> `D_FontSize`<br> `D_Float`** | `-128, 127` for **`D_Int8`**<br> `-32768, 32767` for **`D_Int16`**<br> `-2147483647, 2147483647` for **`D_Int32`**<br> `0, 255` for **`D_Uint8`**<br> `0, 65535` for **`D_Uint16`**<br> `0, 2147483647` for **`D_Uint32`**<br> `1, 255` for **`D_FontSize`**<br> `0.0, 100.0` for **`D_Float`** | Lower & Upper limits for numeric [DataType]s. |
| `minLen`<br> `maxLen` | **`D_Text`<br> `D_Hex`<br> `D_FontName`<br> `D_InFile`<br> `D_OutFile`<br> `D_Folder`** | `1 - 16384 bytes` for **`D_Hex`**<br> `1 - 32768 characters` for the others | Length limits for string [DataType]s.<br> If the user enters a string less than minimum length then a padding is added <br>using `0` for **`D_Hex`** and `blankspace` for the others. |
| `align` | **`D_Text`<br> `D_Hex`<br> `D_FontName`<br> `D_InFile`<br> `D_OutFile`<br> `D_Folder`** | `right` | Alignment for the string (in case padding needs to be done).<br> Possible values are `right` or `left` . |
| `encoding` | **`D_Text`<br> `D_FontName`<br> `D_InFile`<br> `D_OutFile`<br> `D_Folder`** | **`ASCII`** | Specifies the [Encoding](Inbuilt-API#encoding) to use while saving the string internally. |
| `reversed` | **`D_Hex`** | `false` | Specifies whether the final value needs the byte order reversed (for little endian). |
| `min0` , `max0`<br> `min1` , `max1`<br> `min2` , `max2`<br> `min3` , `max3` | **`D_VecI*`<br> `D_VecU*`<br> `D_VecF`** | Same as `min` & `max` specified above | Lower & Upper limits for each individual member of the vector<br> (upto 4 members are allowed, hence the 4 set of constraints). |
| `name0`<br> `name1`<br> `name2`<br> `name3`<br> | **`D_VecI* `<br>`D_VecU*`<br> `D_VecF`** | `Index0`<br> `Index1`<br> `Index2`<br> `Index3`<br> | Names to be used for indicating the purpose of each individual member of the vector<br> For e.g. coordinates can have `name0: "X", name1: "Y"` . |
| `stepSize`     | **`D_Int*`<br> `D_Uint*`<br> `D_Float`<br> `D_VecI* `<br>`D_VecU*`<br> `D_VecF`** | `0.1` for **`D_Float` & `D_VecF`**<br> `1` for the others | Increments to be used for numeric inputs i.e. value to be added/subtracted when the `+`/`-` is clicked respectively. |
| `choices`      | **`D_Choice`<br> `D_MultiChoice`** | None | Mandatory argument for specifying the list of choices to select from.<br> There is no type restriction on the individual elements. |
| `defaultAlpha` | **`D_Color`** | `false` | Indicates that the `Alpha` component of the default value need to be preserved,<br> i.e. Even if the user selects a different alpha component it will be ignored. |
| `ignoreAlpha`  | **`D_Color`** | `false` | Indicates that the tool should ignore the alpha component while displaying the values in the [Input dialog].<br> Makes more sense when used in tandem with `defaultAlpha` constraint. |
| `order`        | **`D_Color`** | `ARGB` | Specifies the order in which the component bytes need to be saved.<br> Need to be a combination of **`R`, `G`, `B` & `A`**. |
| `dataSize`     | **`D_Bool`** | 1 | Specifies the number of bytes to be used for saving the boolean result internally. |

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

Sets a patch as the active one. All other **Set\*** and **Add\*** functions setup changes into the active patch.

*Syntax:*
```javascript
Exe.SetActivePatch(name)
```

| Argument   | Description |
| --------   | ----------- |
| **`name`** | The name of the Patch. |

<br>

### <u>ClearPatch</u>

Clears any modifications/changes staged and address reservations (in DIFF section) for the specified patch.

*Syntax:*
```javascript
Exe.ClearPatch(name)
```

| Argument   | Description |
| --------   | ----------- |
| **`name`** | The name of the Patch. |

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
Exe.FindHexN(count, pattern, [from], [to])
```

| Argument      | Description |
| --------      | ----------- |
| **`count`**   | Optional maximum no of matches to pick up.<br> If omitted, all the matching addresses are retrieved. |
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
Exe.FindLastHexN(count, pattern, [from], [to])
```

| Argument      | Description |
| --------      | ----------- |
| **`count`**   | Optional maximum no of matches to pick up.<br> If omitted, all the matching addresses are retrieved. |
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

### <u>FindSpace</u>

Searches the **Exe**'s `DIFF` section for the specified number of unused bytes, sets up the allocation and returns the [PHYSICAL, VIRTUAL] address pair of the starting location.

The size required can be specified either directly or as a [User Input](#user-input-functions) (using it's variable name).
In case of failure, a `Space Allocation Failed` error is flagged/reported.

*Syntax:*
```javascript
Exe.FindSpace(size, [snap])
Exe.FindSpace(varName)
```

| Argument      | Description |
| ------------- | ----------- |
| **`size`**    | The no of bytes to allocate |
| **`snap`**    | Optional snapping value. If provided, the starting address will be a multiple of this value.<br> The default is 1. One use case is if you want to keep function code aligned to 0x10. |
| **`varName`** | Variable name of the previously saved user input.<br> No of bytes allocated = size of the internal byte array used to save the value. |

<br>

>***Returns:** the address pair of the allocated space or empty list in case of failure.*

<br>

## Content setters

All the functions listed below stage changes for overwriting some existing data. They can only be run from [Patch Functions].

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

## Content insertion functions

All the functions listed below stage changes for adding new data to the **`DIFF`** section (similar to the [Setters](#content-setters) above).

**To do so, we need to first [allocate the required space](#findspace). Trying to insert data into random addresses in the `DIFF` section can have adverse effects, so please refrain from that.**

Just like the **'setters'**, these functions can only be run from [Patch Functions] as well.

All addresses affected by these functions will be marked as 'reserved' for the active patch. so that future calls to [Exe.FindSpace](#findspace) avoids them.

The **`DIFF`** section is intended to be a dynamically growing section and these functions end up enabling it's growth.

<br>

### <u>AddHex</u>

Adds an entry to insert a hex string.

*Syntax:*
```javascript
Exe.AddHex(addr, hexstring)
```

| Argument        | Description |
| --------        | ----------- |
| **`addr`**      | The address where the data needs to be inserted.<br> If **`addr`** is not in the **`DIFF`** section, then this works identical to [Exe.SetHex](#sethex) |
| **`hexstring`** | The data to be inserted expressed as a hex string. |

<br>

>***Returns:** the range/size of addresses reserved.*

<br>

### <u>AddText</u>

Adds an entry to insert a text string.

*Syntax:*
```javascript
Exe.AddText(addr, text, [enc])
```

| Argument   | Description |
| --------   | ----------- |
| **`addr`** | The address where the data needs to be inserted.<br> If **`addr`** is not in the **`DIFF`** section, then this works identical to [Exe.SetText](#settext) |
| **`text`** | The data to be inserted expressed as a text string. |
| **`enc`**  | Optional [Encoding] of the text string.<br> If omitted, the text will be considered to be **`ASCII`** encoded. |

<br>

>***Returns:** the range/size of addresses reserved.*

<br>

### <u>AddFromVar</u>

Adds an entry to insert a previously saved user input value.

*Syntax:*
```javascript
Exe.AddFromVar(addr, varName)
```

| Argument      | Description |
| --------      | ----------- |
| **`addr`**    | The address where the data needs to be inserted.<br> If **`addr`** is not in the **`DIFF`** section, then this works identical to **`Exe.SetFromVar`**. |
| **`varName`** | Variable name of the user input.<br> Only works if the value was saved internally as a byte array |

<br>

>***Returns:** the range/size of addresses reserved.*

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