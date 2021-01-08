# TextFile

**TextFile** class is used for accessing & modifying an existing text file or creating a new one in the file system from QJS scripts.

## Table of Contents

- [Constructor](#constructor)
- [Properties](#properties)
- [Functions](#functions)
	- [Open & Close](#open--close)
	- [Position related](#position-related)
	- [Readers](#readers)
	- [Writers](#writers)
	- [Codec settings](#codec-settings)

## Constructor

Its constructor takes 3 forms.

- **new TextFile([enc])**  
  *Creates the object with specified [Encoding].*

  | Argument   | Description |
  | --------   | ----------- |
  | **`enc`**  | [Encoding] to use for the file. The default is **`UTF-8`** |

  <br>

- **new TextFile(path, [mode])**  
  *Creates the object and opens a file with specified mode*

  | Argument   | Description |
  | --------   | ----------- |
  | **`path`** | The file to be opened. Any relative paths will be relative to the **WARP** folder. |
  | **`mode`** | The mode in which file should be opened. Valid values are:<br> `r` = read only<br> `w` = write only<br> `rw` = read/write<br> `a` = append |

  <br>

- **new TextFile(path, enc, [mode])**  
  *Combination of the above 2 forms.*  
  <br>

Once the object is created, the following properties & functions become available.

## Properties

| Property name | Description                                             |
| :------------ | :------------------------------------------------------ |
| **Path**      | The opened file's path                                  |
| **Size**      | Size of currently open file                             |
| **Pos**       | Current file position offset                            |
| **Valid**     | Boolean indicating there is a valid file currently open |

## Functions

### Open & Close

- **\<obj\>.Open(path, enc, mode)**  
  *Opens a file with specified [Encoding] & mode. If any file is already open using this object, it is automatically closed first.*

  | Argument   | Description |
  | --------   | ----------- |
  | **`path`** | The file to be opened. Any relative paths will be relative to the **WARP** folder. |
  | **`enc`**  | [Encoding] to use for the file. The default is **`UTF-8`** |  
  | **`mode`** | The mode in which file should be opened. Valid values are:<br> `r` = read only<br> `w` = write only<br> `rw` = read/write<br> `a` = append |

  ***Returns:** `true` if successfully opened.*  
  <br>

- **\<obj\>.Open(path, mode)**  
  *Same as above, but [Encoding] will be always **`UTF-8`**.*  
  <br>

- **\<obj\>.Close()**  
  *Closes currently open file if any.*

### Position related

- **\<obj\>.AtEnd()**  
  *Check whether End of File has reached.*

  ***Returns:** `true` if **\<obj\>.Pos** is at the end.*  
  <br>

- **\<obj\>.Seek(pos)**  
  *Change the file position to specified value.*

  | Argument   | Description |
  | --------   | ----------- |
  | **`pos`**  | The new position requested. Only works if the value is within the file limits. |

  ***Returns:** `true` if successful.*

### Readers

- **\<obj\>.Read([size], [from])**  
  *Reads a specific number of characters from the file*

  | Argument   | Description |
  | --------   | ----------- |
  | **`size`** | No of characters to be read. The default value is -1.<br> If **`size`** is negative all the remaining characters are read until **NULL termination** |
  | **`from`** | Address from where the characters need to be read. The default value is -1.<br> If the **`from`** address is negative, then the characters are read from **\<obj\>.Pos**, which is then incremented. |

  ***Returns:** the retrieved text string if successful otherwise an empty string.*  
  <br>

- **\<obj\>.ReadLine([from])**  
  *Reads a line of text from the file*

  | Argument   | Description |
  | --------   | ----------- |
  | **`from`** | Address from where the line needs to be read. The default value is -1.<br> If the **`from`** address is negative, then the line is read from **\<obj\>.Pos**, which is then incremented. |

  ***Returns:** the retrieved text string if successful otherwise an empty string.*  

### Writers

- **\<obj\>.Write(text, [to])**  
  *Writes a text string to the file*

  | Argument    | Description |
  | --------    | ----------- |
  | **`text`**  | The text string to be written. |
  | **`to`**    | The address at which the string should be written. The default value is -1.<br> If the **`to`** address is negative, then the data is written at **\<obj\>.Pos**, which is then incremented. |

  ***Returns:** `true` if successful else `false`.*  
  <br>

- **\<obj\>.WriteLine(text, [to])**  
  *Same as above but adds a new line character after the **`text`***

### Codec settings

- **\<obj\>.SetEncoding(enc)**  
  *Unless explicitly changed, all files are treated as **`UTF-8`** encoded by default.  
  If you need to switch the [Encoding] before or after opening a file, then you can use this function.*

  | Argument    | Description |
  | --------    | ----------- |
  | **`enc`**   | The new [Encoding] to use |

[Encoding]: Inbuilt-API#encoding