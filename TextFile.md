# TextFile

**TextFile** class is used for accessing & modifying an existing text file or creating a new one in the file system from QJS scripts.

## Table of Contents

- [Constructor](#constructor)
- [Properties](#properties)
- [Functions](#functions)
	- [Open & Close](#open-close)
	- [Position related](#position-related)
	- [Readers](#readers)
	- [Writers](#writers)
	- [Codec settings](#codec-settings)

## Constructor

Its constructor takes 3 forms.

- **new TextFile([enc])**

  Creates the object with specified [Encoding]. **`enc`** defaults to **`UTF-8`**.

- **new TextFile(path, [mode])**

  Creates the object and opens the specified **`path`** with the specified **`mode`**. [Encoding] will be **`UTF-8`**.

  **`mode`** can be one of 
	- `r` = read only
	- `w` = write only
	- `rw` = read/write
	- `a` = append

- **new TextFile(path, enc, [mode])**

  Combination of the above 2 forms.

Once the object is created, the following properties & functions become available.

## Properties

| Name      | Description                                             |
| :-------- | :------------------------------------------------------ |
| **Path**  | The opened file's path                                  |
| **Size**  | Size of currently open file                             |
| **Pos**   | Current file position offset                            |
| **Valid** | Boolean indicating there is a valid file currently open |

## Functions

### Open & Close

- **\<obj\>.Open(path, enc, mode)**

  Opens the file **`path`** in the specified **`mode`** and [Encoding]. If any file is already open using this object, it is automatically closed first.

  Returns `true` if successfully opened.

- **\<obj\>.Open(path, mode)**

  Same as above, but [Encoding] will be always **`UTF-8`**.

- **\<obj\>.Close()**

  Closes currently open file if any.

### Position related

- **\<obj\>.AtEnd()**

  Check whether End of File has reached.

- **\<obj\>.Seek(pos)**

  Seeks to specified position i.e. Change the file position offset to **`pos`**.

  Returns `true` if successful.

### Readers

- **\<obj\>.Read([size], [from])**

  Reads a text string of **`size`** characters **`from`** the specified position, both of which are optional and defaults to -1.

  If **`size`** is negative, all remaining data is retrieved.

  If **`from`** is negative, then data is retrieved from current position and then the position gets incremented.

- **\<obj\>.ReadLine([from])**

  Reads a line of text **`from`** the specified position, which is optional and defaults to -1.

  If **`from`** is negative, then line is retrieved from current position and then the position gets incremented.

### Writers

- **\<obj\>.Write(text, [to])**

  Writes a text string **`to`** the specified position, which is optional and defaults to -1.

  If **`to`** is negative, then data is written at current position and then the position gets incremented.

  Returns `true` if successfully written else `false`.

- **\<obj\>.WriteLine(text, [to])**

  Same as above but adds a new line character after the **`text`**.

  Returns `true` if successfully written else `false`.

### Codec settings

- **\<obj\>.SetEncoding(enc)**

  All files are treated as **`UTF-8`** by default. If you need to change that then use this function to set the [Encoding].

[Encoding]: Inbuilt-API#encoding