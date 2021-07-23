# TextFile

**TextFile** class is used for accessing & modifying an existing text file OR creating a new one in the file system from **QJS** scripts.

## Table of Contents

- [Constructor](#constructor)
- [Properties](#properties)
- [Functions](#functions)
	- [Open](#open)
	- [OpenAs](#openas)
	- [Close](#close)
	- [AtEnd](#atend)
	- [Seek](#seek)
	- [Read](#read)
	- [ReadLine](#readline)
	- [Write](#write)
	- [WriteLine](#writeline)
	- [SetEncoding](#setencoding)

<br>
	
## Constructor

A **TextFile** instance can be constructed using 1 of 3 syntaxes as shown below.

*Syntax:*
```javascript
new TextFile([enc])
new TextFile(path, [mode])
new TextFile(path, enc, [mode])
```

| Argument   | Description |
| --------   | ----------- |
| **`path`** | The file to be opened.<br> Any relative paths will be relative to the **WARP** folder. |
| **`enc`**  | The [Encoding] to use for the file.<br> If not provided **`UTF-8`** is used. |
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

Used for opening a file with an existing **TextFile** instance .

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

### <u>OpenAs</u>

Same as [Open](#open) but with the option to specify the [Encoding].

*Syntax:*
```javascript
<obj>.OpenAs(path, enc, mode)
```
| Argument   | Description |
| --------   | ----------- |
| **`path`** | The file to be opened.<br> Any relative paths will be relative to the **WARP** folder. |
| **`enc`**  | The [Encoding] to use for the file. If not provided **`UTF-8`** is used. |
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

### <u>Read</u>

Reads a specific number of characters from the file.

*Syntax:*
```javascript
<obj>.Read([size], [from])
```

| Argument   | Description |
| --------   | ----------- |
| **`size`** | No of characters to be read.<br> If omitted or negative, all the remaining characters are read until **NULL termination** |
| **`from`** | Address from where the characters need to be read.<br> If omitted or negative, then the characters are read from [\<obj\>.Pos](#properties), which is then incremented. |

<br>

>***Returns:** the retrieved text string if successful otherwise an empty string.*

<br>

### <u>ReadLine</u>

Reads a line of text from the file.

*Syntax:*
```javascript
<obj>.ReadLine([from])
```

| Argument   | Description |
| --------   | ----------- |
| **`from`** | Address from where the characters need to be read.<br> If omitted or negative, then the characters are read from [\<obj\>.Pos], which is then incremented. |

<br>

>***Returns:** the retrieved text string if successful otherwise an empty string.*

<br>

### <u>Write</u>

Writes a text string to the file.

*Syntax:*
```javascript
<obj>.Write(text, [to])
```

| Argument    | Description |
| --------    | ----------- |
| **`text`**  | The text string to be written. |
| **`to`**    | The address at which the string should be written.<br> If omitted or negative, then the data is written at [\<obj\>.Pos], which is then incremented. |

<br>

>***Returns:** `true` if successful else `false`.*  

<br>

### <u>WriteLine</u>

Writes a text string as a new line to the file (i.e. a new line character is added at the end).

*Syntax:*
```javascript
<obj>.WriteLine(text, [to])
```

| Argument    | Description |
| --------    | ----------- |
| **`text`**  | The text string to be written. |
| **`to`**    | The address at which the string should be written.<br> If omitted or negative, then the data is written at [\<obj\>.Pos], which is then incremented. |

>***Returns:** `true` if successful else `false`.*  

<br>

### <u>SetEncoding</u>

Unless explicitly changed, all files are treated as **`UTF-8`** encoded by default.

If you need to switch the [Encoding] before or after opening a file, then you can use this function.

*Syntax:*
```javascript
<obj>.SetEncoding(enc)
```

| Argument    | Description |
| --------    | ----------- |
| **`enc`**   | The new [Encoding] to use |

<br>

[**Return to top**](#table-of-contents)

<br>

## Further reading

- [BinFile](BinFile)
- [Inbuilt API](Inbuilt-API)
- [Scripted API](Scripted-API)
- [Writing scripts](Script-Writing)

[\<obj\>.Pos]: #properties
[Encoding]: Inbuilt-API#encoding