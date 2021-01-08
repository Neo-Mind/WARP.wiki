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
	- [Content setters](Exe-Object-Page2#content-setters)
	- [Content insertion](Exe-Object-Page2#content-insertion)
	- [Content query](Exe-Object-Page2#content-query)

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

Continues in [Page 2](Exe-Object-Page2)

[SectionType]: Inbuilt-API#sectiontype
[AddrType]: Inbuilt-API#addrtype
[DataType]: Inbuilt-API#datatype
[DirType]: Inbuilt-API#dirtype
[Encoding]: Inbuilt-API#encoding
[PHYSICAL]: Inbuilt-API#addrtype
[VIRTUAL]: Inbuilt-API#addrtype