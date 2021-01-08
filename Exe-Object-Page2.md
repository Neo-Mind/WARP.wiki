# Exe

Continuation from [Page 1](Exe-Object)

## Table of Contents
- [Functions Contd.](#functions-contd)
	- [Content retrieval](#content-retrieval)
	- [Content query](#content-query)
	- [Content setters](Exe-Object-Page3#content-setters)
	- [Content insertion](Exe-Object-Page3#content-insertion)

## Functions Contd.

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

Continues in [Page 3](Exe-Object-Page3)

[SectionType]: Inbuilt-API#sectiontype
[AddrType]: Inbuilt-API#addrtype
[DataType]: Inbuilt-API#datatype
[DirType]: Inbuilt-API#dirtype
[Encoding]: Inbuilt-API#encoding
[PHYSICAL]: Inbuilt-API#addrtype
[VIRTUAL]: Inbuilt-API#addrtype