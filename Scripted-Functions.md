# Scripted Functions

Following functions have been provided in addition to the classes.

## Table of Contents

- [Testers](#testers)
- [Filler Functions](#filler-functions)
- [Converters](#converters)
- [Calculators](#calculators)
- [Extractors](#extractors)
- [Utilities](#utilties)
- [Debug Functions](#debug-functions)
- [Syntax Identifiers](#syntax-identifiers)

## Testers

All the following functions do type checks on the value provided as an argument and returns `true` or `false` accordingly.

- **IsNum(v)**  
  *Checks whether the value is a number.*
  <br>

- **IsStr(v)**  
  *Checks whether the value is a string.*
  <br>

- **IsBool(v)**
  *Check whether the value specified is a boolean.*
  <br>

- **IsArr(v)**  
  *Checks whether the value is an Array or atleast derived from it.*
  <br>

- **IsNumOrStr(v)**  
  *Check whether the value is a number or a string.*  
  <br>

- **IsWord(v, [signed])**  
  *Check whether the value is a 2 byte number or 2 byte hex string.*

  | Argument     | Description |
  | --------     | ----------- |
  | **`v`**      | The value being tested. |
  | **`signed`** | Boolean indicating whether the number is signed (the default) or unsigned. |

  <br>

- **IsByte(v, [signed])**  
  *Check whether the value specified is a 1 byte number or 1 byte hex string.*

  | Argument     | Description |
  | --------     | ----------- |
  | **`v`**      | The value being tested. |
  | **`signed`** | Boolean indicating whether the number is signed (the default) or unsigned. |

## Filler Functions

- **Filler(index, [bytecount])**  
  *Creates a filler hex string using **`?`** character.*

  | Argument        | Description |
  | --------        | ----------- |
  | **`index`**     | The index of the filler required. This value gets suffixed to the sequence of `'?'` characters. |
  | **`bytecount`** | No of bytes required in the filler. The default, as well as the maximum value, is 4. |

  ***Returns:** the generated filler string.*  
  <br>

- **SwapFiller(str, index, data, [count], [bytecount])**  
  *Replaces occurrences of a filler hex string with specified data in a source hex string and returns the result.**

  | Argument    | Description |
  | --------    | ----------- |
  | **`str`**   | The source string to be modified. |
  | **`index`** | The index of the filler to be replaced. |
  | **`data`**  | Either a single replacement value or an array of replacement values. Values can be number or hex string.<br>If **`data`** is an array then each value gets substituted at the `nth` match<br> i.e. `1st` value replaces the `1st` occurrence of the filler and so forth. |
  | **`count`** | No of occurrences to replace. If it is omitted or negative, all occurrences are replaced.<br> If **`data`** is an array then the replacement stops once we have pulled out all the elements. |
  | **`bytecount`** | No of bytes required in the filler. The default, as well as the maximum value, is 4. |

  ***Returns:** the resulting hex string.*  
  <br>

- **SwapFillers(str, map, [count], [bytecount])**  
  *Performs **`SwapFiller`** using multiple (filler, data) pairs in a source hex string and returns the result.<br> The pairs are provided in a map.*

  | Argument    | Description |
  | --------    | ----------- |
  | **`str`**   | The source string to be modified. |
  | **`map`**   | A Mapping of Key (**Filler `index`**) to Value (**Replacement `data`**). The same rules apply for the **`data`** as mentioned for **`SwapFiller`**. |
  | **`count`** | No of occurrences to replace. If it is omitted or negative, all occurrences are replaced.<br> If **`data`** is an array then the replacement stops once we have pulled out all the elements. |
  | **`bytecount`** | No of bytes required in the filler. The default, as well as maximum value, is 4. |

  ***Returns:** the resulting hex string.*  
  <br>
- **SetFillTarget(str, index, target, start, [count], [bytecount])**  
  *Replaces occurrences of a filler hex string with delta value required for a CALL or JMP to the target address and returns the result.  
  For e.g. you can specify `CALL(Filler(1))` in your code and then use this function to specify the address later.*

  | Argument    | Description |
  | --------    | ----------- |
  | **`str`**   | The source string to be modified. |
  | **`index`** | The index of the filler to be replaced. |
  | **`target`**| The target [VIRTUAL] address to aim for. |
  | **`start`** | The [VIRTUAL] address of the first byte in the string. |
  | **`count`** | No of occurrences to replace. If it is omitted or negative, all occurrences are replaced. |
  | **`bytecount`** | No of bytes required in the filler. It also influences how the delta value is calculated.<br> The default, as well as the maximum value, is 4. |

  ***Returns:** the resulting hex string.*  
  <br>
- **SetFillTargets(str, map, start, [count], [bytecount])**  
  *Performs **`SetFillTarget`** using multiple (filler, target) pairs in a source hex string and returns the result.<br> The pairs are provided in a map.*

  | Argument    | Description |
  | --------    | ----------- |
  | **`str`**   | The source string to be modified. |
  | **`map`**   | A Mapping of Key (**Filler `index`**) to Value (**`target` [VIRTUAL] Address**). |
  | **`start`** | The [VIRTUAL] address of the first byte in the string. |
  | **`count`** | No of occurrences to replace. If it is omitted or negative, all occurrences are replaced. |
  | **`bytecount`** | No of bytes required in the filler. It also influences how the delta value is calculated.<br> The default, as well as the maximum value, is 4. |

  ***Returns:** the resulting hex string.*  
  <br>

## Converters

- **Wrap(v)**  
  *Wraps a value in an array unless it's already one and returns the result.*

## Calculators

- **BitWidth(v)**  
  *Calculates the bit width of a value which can be a number, hex string, or a [Register] object.*  
  <br>

- **Distance(target, source)**  
  *Calculates the distance from the source address to the target address. If either of them isn't a number then **`target`** itself gets returned.

### Extractors

- **CaseAddr(num, movzxAddr, retnType, jmpDpAddr)**  
  *Extracts the switch jump address for the specified switch case.*

  | Argument        | Description |
  | --------        | ----------- |
  | **`num`**       | Either the case number if **`movzxAddr`** is provided or the index in the table otherwise. |
  | **`movzxAddr`** | Address of the MOVZX statement. Can be omitted by specifying a negative value, if **jmpDpAddr`** is provided. |
  | **`jmpDpAddr`** | Address of the JMP DWORD PTR statement. Can be omitted, if **movzxAddr** is provided.<br> In this scenario, **`jmpDpAddr`** is assumed to be the address of the instruction after **`movzxAddr`**. |
  | **`retnType`**  | [AddrType] of the returned address. If omitted, the [PHYSICAL] address is returned. |

  ***Returns:** The calculated address or -1 in case of failure.*

### Utilities

- **ParseData(data, scaled)**  
  *Used by [ModRM](ModRM) & [SIBase](SIBase) classes to parse the data provided into their 3 parts. Not much of use elsewhere.*  
  <br>

- **FindInstr(testFn, from, [to])**  
  *Search for a particular instruction using a testing function within an address range.*

  | Argument     | Description |
  | --------     | ----------- |
  | **`testFn`** | The function to use for testing. should accept an [Instr] object as an argument and return true if it matches the expectation. |
  | **`from`**   | The starting address from where the search should start. |
  | **`to`**     | The ending address for the search. If omitted or negative, search proceeds till the end of **`CODE`** section. |

  ***Returns:** The [Instr] object that satisfied the test or `false` if none satisfied. Invalid arguments can also result in false.*  
  <br>

- **Cancel(arg, [defVal])**  
  *Throws a cancellation warning message.*

  | Argument  | Description |
  | --------  | ----------- |
  | **`arg`** | Either a text message or some entity/variable name whose value got reverted |
  | **`defVal`** | The default value of the entity/variable. If specified then a `<name> reverted to <value>` warning message is thrown. |

## Debug Functions

**`console.*`** functions always send texts to the **Output** view (inside [Script Window] or [Results Tab] of TestBench) as well as the terminal/console where the tool was invoked.  
The functions listed below help with sending specific types of values or sending texts in specific formats using the **`console.*`** functions and/or to an external log file.  
Whenever we mention **Output** view below, it also means the same is sent to the invoking terminal.

- **Log.start([filename])**  
  *Starts logging of messages sent by `$*` functions to external file.*

  | Argument       | Description |
  | --------       | ----------- |
  | **`filename`** | The name of the logging file. If it is omitted, then `Comment_Log_<timestamp>.txt` is used by default. |

- **Log.stop()**  
  *Stops logging of messages to the file.*    
  <br>

- **Log.show()**  
  *Opens the file being used for logging messages. Does nothing if no file is open.*  
  <br>

- **Log.cc([state])**  
  *Enable/Disable sending of messages to the **Output** view from `$*` functions.*

  | Argument    | Description |
  | --------    | ----------- |
  | **`state`** | The new state. Enables if `true`, Disables if `false`. |

  <br>

- **$$(txt)** 
  *Logs text messages to external file and/or **Output** view.*

  | Argument  | Description |
  | --------  | ----------- |
  | **`txt`** | The text message to be sent. Usually comments in Patch & Extension functions. |

  <br>

- **$$$(txt)**
  *Logs text messages to external file and always to **Output** view.*

  | Argument  | Description |
  | --------  | ----------- |
  | **`txt`** | The text message to be sent. Usually comments in Patch & Extension functions. |

  <br>

- **$_(txt, [chr])<br>$_(tee, txt, [chr])<br>$_(tee, txt, bold, [chr])**  
  *Logs text message to external file and/or **Output** view with an underline. Intended for headers.*

  | Argument   | Description |
  | --------   | ----------- |
  | **`tee`**  | Boolean override to indicate whether the text will be sent to **Output** view or not.<br> If omitted, Depends on **`Log.Tee`** value instead. |
  | **`txt`**  | The text message to be sent. Usually, header texts in Patch & Extension functions. |
  | **`bold`** | Boolean to indicate whether the text & the line should be displayed with bold font in **Output** view.<br> The text is displayed in the regular font by default. |
  | **`chr`**  | The character to use for drawing the line. The default is `+`. |

  <br>  

- **$__(msg, [chr])<br>$__(txt, bold, [chr])**  
  *Logs text message to external file and always to **Output** view with an underline. Intended for headers.*

  | Argument   | Description |
  | --------   | ----------- |
  | **`txt`**  | The text message to be sent. Usually, header texts in Patch and Extension functions. |
  | **`bold`** | Boolean to indicate whether the text should be displayed with bold font in **Output** view.<br> The text is displayed in the regular font by default. |
  | **`chr`**  | The character to use for drawing the line. The default is `+`. |

  <br>

- **\_$_(txt, [chr])<br>\_$_(tee, txt, [chr])<br>\_$_(tee, txt, bold, [chr])**  
  *Logs text message to external file and/or **Output** view in between 2 lines. Intended for headers.*

  | Argument   | Description |
  | --------   | ----------- |
  | **`tee`**  | Boolean override to indicate whether the text will be sent to **Output** view or not.<br> If omitted, Depends on **`Log.Tee`** value instead. |
  | **`txt`**  | The text message to be sent. Usually, header texts in Patch and Extension functions. |
  | **`bold`** | Boolean to indicate whether the text & the lines should be displayed with bold font in **Output** view.<br> The text is displayed in the regular font by default. |
  | **`chr`**  | The character to use for drawing the line. The default is `+`. |

  <br>  

- **Debug(...)**  
  *Alias of `console.log`.*  
  <br>  

- **Info(...)**  
  *Alias of `console.info`.*  
  <br>  

- **NewLine()**  
  *Adds a new line to **Output** view.*  
  <br>  

- **Dump(obj)<br>Dump(name, obj)**  
  *Dump the properties of an object as key and value pairs to **Output** view.*

  | Argument   | Description |
  | --------   | ----------- |
  | **`obj`**  | The object whose info is required. |
  | **`name`** | An optional name to display instead of the object's **prototype** name. |

  <br>  

- **ShowArr(arr)<br>
ShowArr(name, arr)<br>
ShowArr(indent, arr)<br>
ShowArr(useInfo, arr)<br>
ShowArr(indent, name, arr)<br>
ShowArr(useInfo, name, arr)<br>
ShowArr(useInfo, indent, arr)<br>
ShowArr(useInfo, indent, name, arr)<br>**  
  *Display the elements in the array hierarchically in **Output** view.*

  | Argument      | Description |
  | --------      | ----------- |
  | **`useInfo`** | Boolean indicating whether to use **console.info** (`true`) or **console.log** (`false`). The latter is the default. |
  | **`indent`**  | No of tabs to prefix to the messages. The default is 0. |
  | **`name`**    | An optional name to display instead of `'Array``. |
  | **`arr`**     | The array to be displayed. |

  <br>

- **ShowVar({variable})**  
  *Display the name and value of a variable in **Output** view. **The variable need to be sent wrapped inside `{ }`***

  | Argument       | Description |
  | --------       | ----------- |
  | **`variable`** | The variable whose name & value need to be displayed.<br> **Ensure it is within `{ }` while calling the function, otherwise it will not work.** |

  <br>

- **ShowAddr(address, [type])<br>ShowAddr(prompt, addr, [type])**  
  *Display the [PHYSICAL] & [VIRTUAL] counterparts of an address in **Output** view. Both will be in hexadecimal form.*

  | Argument     | Description |
  | --------     | ----------- |
  | **`prompt`** | An optional prompt to display instead of `'Addr'`. |
  | **`addr`**   | The address to be displayed. |
  | **`type`**   | [AddrType] of the address. If omitted, then **`addr`** is considered to be a **`PHYSICAL`** address. |

  <br>

- **ShowAddrs(address, [type])<br>ShowAddrs(prompt, addr, [type])**  
  *Display the [PHYSICAL] & [VIRTUAL] counterparts of an array of addresses in the **Output** view. All will be in hexadecimal form.*

  | Argument     | Description |
  | --------     | ----------- |
  | **`prompt`** | An optional prompt to display instead of `'Addr'`. |
  | **`addrs`**  | The list of addresses to be displayed. |
  | **`type`**   | [AddrType] of the addresses. If omitted, then all of them are considered to be **`PHYSICAL`** addresses. |

  <br>

- **ResetC()**  
  *Resets the internal counter. Used with **`ShowC`** to identify various stages in code execution.*  
  <br>

- **ShowC()**  
  *Increments & displays the current count along with Version & Build Date.*

### Syntax Identifiers 

All the following functions identify items to the **Script Editor** (inside [Script Window] or [Results Tab] of TestBench)

- **Identify(v)**  
  *Identifies the string provided.*  
  <br>

- **IdentifyClass(type)**  
  *Identifies the class, its properties & its methods.*  
  <br>

- **IdentifyObj(name)**  
  *Identifies an object (specified by its name) along with its properties & its methods.*  
  <br>

- **IdentifyMany(...)**
  *Runs **`IdentifyObj`** for all object names provided as arguments.*  
  <br>

- **Assign(name, code)**
  *Evaluates the **`code`** and assigns the result to the variable **`name`**. Also identifies the variable to the **Script Editor**.*  
  <br>

- **AssignStr(name, value)**
  *Assigns the provided string **`value`** to the variable **`name`** and identifies the variable to the **Script Editor**.*  
  <br>

[Return to Main Page](Scripted-API)

[Instr]: Instr
[Register]: Register
[Script Window]: Script-Window
[Results Tab]: Test-Bench#results
[AddrType]: Inbuilt-API#addrtype
[PHYSICAL]: Inbuilt-API#addrtype
[VIRTUAL]: Inbuilt-API#addrtype