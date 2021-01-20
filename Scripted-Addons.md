# Scripted Addons

A handful of functions (shown below) have been added to Primitive **`prototype`** s to assist in various ways while writing scripts.  
The type to which each function belongs is shown within **`< >`**

## Table of Contents

- [Testers](#testers)
- [Converters](#converters)
- [Transformers](#transformers)
- [Calculators](#calculators)
- [Utilities](#utilties)

## Testers

- **\<array\>.isEmpty()**  
  *Checks whether the array is empty.*  
  <br>

- **\<array\>.isRegPtr()**  
  *Checks if the array is of the form `[Reg]` , where **Reg** is a [Register] object.*  
  <br>

- **\<array\>.isDispPtr()**  
  *Checks if the array is of the form `[displacement]` . The displacement can be number or hex string.*  
  <br>

- **\<string\>.isEmpty()**  
  *Checks whether the string is empty.*  
  <br>

- **\<string\>.isHex()**  
  *Checks if the string only has valid characters for hex (including the wild card characters).*

## Converters

- **\<number\>.toBits([count])**  
  *Converts the integer to a bit string and returns the result.*

  | Argument    | Description |
  | --------    | ----------- |
  | **`count`** | No of bits required in the string. The default and maximum value is 32. |

  ***Returns:** the generated bit string*  
  <br>

- **\<number\>.toHex(bytecount, [bigEndian])**<br>
  **\<number\>.toHex([bigEndian])**  
  *Converts the integer to a hex string and returns the result.*

  | Argument        | Description |
  | --------        | ----------- |
  | **`bytecount`** | No of bytes required in the string. The default and maximum value is 4. |
  | **`bigEndian`** | Boolean indicating whether the result should be in Big Endian Form (bytes don't get reversed and spaces are removed).<br>The default is Little Endian Form. |

  ***Returns:** the generated hex string*  
  <br>

- **\<number\>.toIEEE([bigEndian])**  
  *Converts the floating point number to IEEE format hex string and return the result.*

  | Argument        | Description |
  | --------        | ----------- |
  | **`bigEndian`** | Boolean indicating whether the result should be in Big Endian Form (bytes don't get reversed and spaces are removed).<br>The default is Little Endian Form. |

  ***Returns:** the generated hex string.*  
  <br>

- **\<string\>.toInt(bytecount, [signed])**<br>
  **\<string\>.toInt([signed])**  
  *Converts the little endian hex string to an integer and return the result.*

  | Argument     | Description |
  | --------     | ----------- |
  | **`bytecount`** | No of bytes present in the hex string. If omitted or negative then 4 bytes are expected. |
  | **`signed`** | Boolean indicating whether the number should be signed (the default) or unsigned. |

  ***Returns:** the generated integer.*  
  <br>

- **\<string\>.toHex()**  
  *Converts the ascii string to equivalent hex string and returns the result.*  
  <br>

- **\<string\>.le2be()**  
  *Converts the little endian hex string to its Big Endian form and returns the result.*

## Transformers

- **\<string\>.remove(str)**  
  *Removes the substring provided and returns the result.*  
  <br>

- **\<string\>.replaceAt(index, str, [len])**  
  *Replace specific number of characters with another string.*
  
  | Argument     | Description |
  | --------     | ----------- |
  | **`index`**  | The position in the string where we need to do the replacement. |
  | **`str`**    | The replacement string. |
  | **`len`**    | The number of characters to replace. The default is -1.<br> If it is negative, then the length of **`str`** is used instead. |
  
  ***Returns:** the modified string.*  
  <br>

- **\<string\>.insertAt(index, str)**  
  *Inserts another string at a specific position.*
  
  | Argument     | Description |
  | --------     | ----------- |
  | **`index`**  | The position in the string where we need to do the insertion. |
  | **`str`**    | The string to be inserted. |
  
  ***Returns:** the modified string.*  
  <br>

- **\<string\>.appendAsHex(data, [bytecount], [bigEndian])**  
  *Appends data as a hex string.*
  
  | Argument        | Description |
  | --------        | ----------- |
  | **`data`**      | The data to be appended, which can be either a number, a hex string, or an object which returns a hex string using its `toString` function. |
  | **`bytecount`** | No of bytes to consider for conversion in case **`data`** is a number. |
  | **`bigEndian`** | Boolean to indicate a number **`data`** should be converted to Big Endian or not. |
  
  ***Returns:** the modified string.*

## Calculators

- **\<string\>.byteCount()**  
  *Calculates the hex string's byte count and return it. If not a valid hex string then -1 is returned.*

- **\<array\>.byteCount()**  
  *Calculates the total byte count of all the hex strings inside the array. If no valid hex string is found inside then -1 is returned.*

## Utilities

- **\<array\>.last()**  
  *Retrieves the last value of the array.*

- **\<array\>.take_if(typename, defVal)**  
  *Pulls out the first value of the array when the type matches.* 
  
  | Argument        | Description |
  | --------        | ----------- |
  | **`typename`**  | The type name which we need to match up against `typeof(first_element)`. |
  | **`defVal`**    | The default value to return in case of failure. |
  
  ***Returns:** either the first element or `defVal` (if match didnt occur or the array was empty).*  
  <br>

[Return to Main Page](Scripted-API)

[Instr]: Instr
[Register]: Register
[Script Window]: Script-Window
[Results Tab]: Test-Bench#results
[AddrType]: Inbuilt-API#addrtype
[PHYSICAL]: Inbuilt-API#addrtype
[VIRTUAL]: Inbuilt-API#addrtype