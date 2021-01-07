# Inbuilt API

## Table of Contents
- [Type Values](#type-values)
	- [SectionType](#sectiontype)
	- [AddrType](#addrtype)
	- [DataType](#datatype)
	- [DirType](#dirtype)
	- [Encoding](#encoding)
- [Directories](#directories)
- [Global Objects](#global-objects)
	- [Exe](Exe-Object)
	- [Warp](Warp-Object)
	- [System](System-Object)
- [Classes](#classes)
	- [TextFile](TextFile)
	- [BinFile](BinFile)
	- [IExe](IExe)

### Type Values

These values serve to indicate a particular type based on the context. They are used in many functions across the objects & classes mentioned below. Internally these become Enumerations in a wrapper.

#### SectionType

Valid values are

| Value      | Notes                                                                   |
| :--------- | :---------------------------------------------------------------------- |
| **CODE**   | Usually .text                                                           |
| **DATA**   | Usually .rdata or .data                                                 |
| **DATA2**  | Sometimes .data is present in addition to .rdata, hence DATA2 is needed |
| **IMPORT** | usually .rsrc                                                           |
| **RSRC**   | Resource section. usually .rsrc                                         |
| **DIFF**   | The .xdiff section                                                      |
| **MIXED**  | Only valid for unpacked clients. Essentially a merger of CODE & DATA    |

#### AddrType
 
In WARP we deal with 2 types of addresses - physical & virtual. Correspondingly we have 2 type values to represent them i.e.

- **PHYSICAL**
- **VIRTUAL**

In addition to these, you might occasionally need to deal with a Relative Virtual Address.

However, you can just convert it to a Virtual Address since it is essentially (**VIRTUAL** address - **Exe.ImageBase**).

So we do not have a separate type for it.

#### DataType

These are the types used by **Exe.GetUserInput** function, to determine what kind of input is required from the user and accordingly show the appropriate UI.

Valid values are

| Value          | Description                                                          |
| :------------- | :------------------------------------------------------------------- |
| **D_Int8**     | Signed Integer  8 bit. Ranges from -128 to 127                       |
| **D_Int16**    | Signed Integer 16 bit. Ranges from -32768 to 32767                   |
| **D_Int32**    | Signed Integer 32 bit. Ranges from -2147483648 to 2147483647         |
| **D_Uint8**    | Unsigned Integer 8 bit. Ranges from 0 to 255                         |
| **D_Uint16**   | Unsigned Integer 16 bit. Ranges from 0 to 65535                      |
| **D_Uint32**   | Unsigned Integer 32 bit. Ranges from 0 to 2147483647                 |
| **D_Bool**     | Boolean (can occupy 8, 16 or 32 bit based on context)                |
| **D_Text**     | Text String                                                          |
| **D_List**     | List of Text Strings                                                 |
| **D_Hex**      | Hex String (spaced out between bytes)                                |
| **D_FontName** | Font name (to be picked from font dialog)                            |
| **D_FontSize** | Font size (to be picked from font size dialog). Ranges from 0 to 127 |
| **D_InFile**   | Name of file which serves as input <br>(to be picked from text field or open file dialog) |
| **D_OutFile**  | Name of file which serves as output <br>(to be picked from text field or save file dialog) |
| **D_Color**    | Color (RGB hex format from color picker dialog)                      |

#### DirType

These represent the type of Directories available in an application.

Valid values are

| Value         | Description                       |
| :------------ | :-------------------------------- |
| **D_Export**  | Export Directory                  |
| **D_Import**  | Import Directory                  |
| **D_Res**     | Resource Directory                |
| **D_Except**  | Exception Directory               |
| **D_Secure**  | Security Directory                |
| **D_Reloc**   | Base Relocation Table             |
| **D_Debug**   | Debug Directory                   |
| **D_Arch**    | Architecture Specific Data        |
| **D_GlobPtr** | RVA of Global Pointer             |
| **D_TLS**     | TLS Directory                     |
| **D_LoadCfg** | Load Configuration Directory      |
| **D_BoundI**  | Bound Import Directory in headers |
| **D_IAT**     | Import Address Table              |
| **D_DelayI**  | Delay Load Import Descriptors     |
| **D_ComDesc** | COM Runtime descriptor            |

#### Encoding

Whenever you deal with text inside the Exe, by default it is considered to be Ascii encoding. To override this, we need to make use of these Encoding values.

- **ASCII**
- **UTF8**
- **UTF16**

### Directories

The following directory paths are available from the tool.

- **TEMPDIR** - Temp directory of the host system.
- **ROOTDIR** - The root directory of the host system. In Windows, this will refer to a drive.
- **HOMEDIR** - User's home directory.
- **OUTDIR**  - Output folder which varies based on whether Test Bench or the Main GUI/Console is launched.


### Global Objects

Currently, there are 3 Global Objects being provided inbuilt from the tool.

- [Exe](Exe-Object)
- [Warp](Warp-Object)
- [System](System-Object)

Refer to the respective links for details.

### Classes 

Similar to C++ or any OO based language, Classes refer to types and to use their methods & properties we need to create instances of them.

Currently, there are 3 Classes being provided inbuilt from the tool. 2 of these are related to File access.

- [TextFile](TextFile)
- [BinFile](BinFile)
- [IExe](IExe)

Refer to the respective links for details.
