# BinFile

**BinFile** class is used for accessing & modifying an existing binary file or creating a new one in the file system from QJS scripts.

## Table of Contents

- [Constructor](#constructor)
- [Properties](#properties)
- [Functions](#functions)
	- [Open](#open)
	- [Close](#close)
	- [AtEnd](#atend)
	- [Seek](#seek)
	- [ReadText](#readtext)
	- [ReadHex](#readhex)
	- [ReadInt*](#readint)
	- [ReadUint*](#readuint)
	- [WriteText](#writetext)
	- [WriteHex](#writehex)
	- [WriteInt*](#writeint)
	- [WriteUint*](#writeuint)

<br>

## Constructor

A **BinFile** instance can be constructed using 1 of 2 syntaxes as shown below.

*Syntax:*
```javascript
new BinFile()
new BinFile(path, [mode])
```

| Argument   | Description |
| --------   | ----------- |
| **`path`** | The file to be opened.<br> Any relative paths will be relative to the **WARP** folder. |
| **`mode`** | Optional mode in which the file should be opened.<br> Valid values are:<br>    `r` = read only<br>    `w` = write only<br>    `rw` = read/write<br>    `a` = append<br><br> `r` is the default mode. |

Once the object is created, the following properties & functions become available.

<br>

## Properties

| Property name     | Description                                             |
| :---------------- | :------------------------------------------------------ |
| **`<obj>.Path`**  | The opened file's path                                  |
| **`<obj>.Size`**  | Size of currently open file                             |
| **`<obj>.Pos`**   | Current file position offset                            |
| **`<obj>.Valid`** | Boolean indicating there is a valid file currently open |

<br>

## Functions

### <u>Open</u>

Used for opening a file with an existing **BinFile** instance .

If the instance already has a file opened, it will be closed automatically.

*Syntax:*
```javascript
<obj>.Open(path, mode)
```

| Argument   | Description |
| --------   | ----------- |
| **`path`** | The file to be opened.<br> Any relative paths will be relative to the **WARP** folder. |
| **`mode`** | Optional mode in which the file should be opened.<br> Valid values are:<br>    `r` = read only<br>    `w` = write only<br>    `rw` = read/write<br>    `a` = append<br><br> `r` is the default mode. |

<br>

>***Returns:** `true` if successfully opened else `false`*

<br>

### <u>Close</u>
Closes the currently open file (if any)

*Syntax:*
```javascript
<obj>.Close()
```

<br>

### <u>AtEnd</u>

Checks whether the internal position has reached the End Of File.

*Syntax:*
```javascript
<obj>.AtEnd()
```

<br>

>***Returns:** `true` if it is at EOF else `false`*

<br>

### <u>Seek</u>

Changes the internal position to specified value (only if it is valid one).

*Syntax:*
```javascript
<obj>.Seek(pos)
```

| Argument   | Description |
| --------   | ----------- |
| **`pos`**  | The new position requested.<br> Only works if the value is within the file limits. |

<br>

>***Returns:** `true` if position set successfully else `false`*

<br>

### <u>ReadText</u>

Reads a specific number of bytes from the file as a text string of specified [Encoding].
All the arguments are optional.

*Syntax:*
```javascript
<obj>.ReadText([size], [from], [enc])
```

| Argument   | Description |
| --------   | ----------- |
| **`size`** | Optional no. of bytes to be read.<br> If omitted or negative, all the remaining bytes are utilized to construct the text. |
| **`from`** | Optional address from where the bytes need to be read.<br> If omitted or negative, then the bytes are read from [\<obj\>.Pos], which is then incremented. |
| **`enc`**  | Optional [Encoding] of the text.<br> If omitted, **`ASCII`** text gets returned. |

<br>

>***Returns:** the retrieved text string if successful otherwise an empty string.*  

<br>

### <u>ReadHex</u>

Reads a specific number of bytes from the file as a hex string. All arguments are optional.

*Syntax:*
```javascript
<obj>.ReadHex([size], [from])
```

| Argument   | Description |
| --------   | ----------- |
| **`size`** | Optional no. of bytes to be read.<br> If omitted or negative, all the remaining bytes are utilized to construct the hex string. |
| **`from`** | Optional address from where the bytes need to be read.<br> If omitted or negative, then the bytes are read from [\<obj\>.Pos], which is then incremented. |

<br>

>***Returns:** the retrieved hex string if successful otherwise an empty string.*  

<br>

### <u>ReadInt*</u>

Reads `8` / `16` / `32` bits (`1` / `2` / `4` bytes) from the file as a signed integer.

*Syntax:*
```javascript
<obj>.ReadInt8([from])
<obj>.ReadInt16([from])
<obj>.ReadInt32([from])
```

| Argument   | Description |
| --------   | ----------- |
| **`from`** | Optional address from where the bytes need to be read.<br> If omitted or negative, then the bytes are read from [\<obj\>.Pos], which is then incremented. |

<br>

>***Returns:** the retrieved integer if successful otherwise 0*  

<br>

### <u>ReadUint*</u>

Reads `8` / `16` / `32` bits (`1` / `2` / `4` bytes) from the file as an unsigned integer.

*Syntax:*
```javascript
<obj>.ReadUint8([from])
<obj>.ReadUint16([from])
<obj>.ReadUint32([from])
```

| Argument   | Description |
| --------   | ----------- |
| **`from`** | Optional address from where the bytes need to be read.<br> If omitted or negative, then the bytes are read from [\<obj\>.Pos], which is then incremented. |

<br>

>***Returns:** the retrieved integer if successful otherwise 0.*

<br>

### <u>WriteText</u>

Write a text string of specified [Encoding] to the file.

*Syntax:*
```javascript
<obj>.WriteText(str, [to], [enc])
```

| Argument   | Description |
| --------   | ----------- |
| **`str`**  | The text string to be written. |
| **`to`**   | Optional address at which the string should be written.<br> If omitted or negative, then the data is written at [\<obj\>.Pos], which is then incremented. |
| **`enc`**  | Optional [Encoding] of the text.<br> If omitted, the text is treated as **`ASCII`**. |

<br>

>***Returns:** `true` if successful else `false`.*  

<br>

### <u>WriteHex</u>

Write a hex string to the file.

*Syntax:*
```javascript
<obj>.WriteHex(str, [to])
```

| Argument   | Description |
| --------   | ----------- |
| **`str`**  | The hex string to be written. |
| **`to`**   | Optional address at which the string should be written.<br> If omitted or negative, then the data is written at [\<obj\>.Pos], which is then incremented. |

<br>

>***Returns:** `true` if successful else `false`.*  

<br>

### <u>WriteInt*</u>

Write a signed `8` / `16` / `32` bit (`1` / `2` / `4` byte) integer to the file.

*Syntax:*
```javascript
<obj>.WriteInt8(value, [to])
<obj>.WriteInt16(value, [to])
<obj>.WriteInt32(value, [to])**  
```

| Argument     | Description |
| --------     | ----------- |
| **`value`**  | The integer value to be written. |
| **`to`**   | Optional address at which the string should be written.<br> If omitted or negative, then the data is written at [\<obj\>.Pos], which is then incremented. |

<br>

>***Returns:** `true` if successful else `false`.*  

<br>

### <u>WriteUint*</u>

Write an unsigned `8` / `16` / `32` bit (`1` / `2` / `4` byte) integer to the file.

*Syntax:*
```javascript
<obj>.WriteUint8(value, [to])
<obj>.WriteUint16(value, [to])
<obj>.WriteUint32(value, [to])
```

| Argument     | Description |
| --------     | ----------- |
| **`value`**  | The integer value to be written. |
| **`to`**   | Optional address at which the string should be written.<br> If omitted or negative, then the data is written at [\<obj\>.Pos], which is then incremented. |

<br>

>***Returns:** `true` if successful else `false`.*

<br>

[**Return to top**](#table-of-contents)

<br>

## Further reading
- [TextFile](TextFile)
- [Inbuilt API](Inbuilt-API)
- [Writing scripts](Script-Writing)
- [Usage Guide](Usage-Guide)

[\<obj\>.Pos]: #properties
[Encoding]: Inbuilt-API#encoding