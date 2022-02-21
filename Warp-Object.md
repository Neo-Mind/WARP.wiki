# Warp

**Warp** object is a representative of the tool and serves to provide access to values & functions outside the scope of [Exe] and [System](System-Object) objects.

## Table of Contents

- [Properties](#properties)
- [Encryption functions]
	- [Encrypt](#encrypt)
	- [Execute](#execute)
	- [Define](#define)
	- [EncryptFile](#encryptfile)
- [File loaders](#file-loaders)
	- [LoadYaml](#loadyaml)
	- [LoadQJS](#loadqjs)
	- [LoadEJS](#loadejs)
	- [LoadExe](#loadexe)
- [Display functions](#display-functions)
	- [Show](#show)
	- [ShowInDir](#showindir)
- [Patch state functions]
	- [GetPatchState](#getpatchstate)
	- [SetPatchState](#setpatchstate)
- [Messaging functions]
	- [InformUser](#informuser)
	- [WarnUser](#warnuser)
- [Message Control functions](#message-control-functions)
	- [BlockMsgs](#blockmsgs)
	- [AllowMsgs](#allowmsgs)

<br>

## Properties

| Property name          | Description                                                  |
| :--------------------- | :----------------------------------------------------------- |
| **`Warp.Path`**        | Current running directory                            |
| **`Warp.Version`**     | Current version of the tool                          |
| **`Warp.TestMode`**    | Boolean to indicate whether running from [Test Bench] or not |
| **`Warp.SrcExe`**      | Path to the source exe. **`DO NOT MODIFY THIS IN SCRIPTS`**  |
| **`Warp.TgtExe`**      | Path to the target exe. **`DO NOT MODIFY THIS IN SCRIPTS`**  |
| **`Warp.SelCount`**    | No of selected patches.                              |
| **`Warp.TestDir`**      | Only in [Test Bench]. Current Test Directory from which the exe files have been listed. |
| **`Warp.ExtnSelCount`** | Only in [Test Bench]. No of selected extensions.     |
| **`Warp.ExeSelCount`**  | Only in [Test Bench]. No of selected test exe files. |

<br>

## Encryption functions

These functions allow you to use encrypted QJS code in your patches & extensions.

### <u>Encrypt</u>

Encrypts the specified QJS code statements using the password & return the hex string result.
>**Please note that the code will not be validated with the engine at this point, so ensure you are using proper QJS code**

*Syntax:*
```javascript
Warp.Encrypt(code, pass)
```

| Argument    | Description |
| ----------- | ----------- |
| **`code`**  | The QJS statements (provided as a string) to be encrypted. |
| **`pass`**  | The password to use for encryption. |

<br>

>***Returns:** The encryption result as a hex string.

<br>

### <u>Execute</u>

Executes a block of encrypted code (provided as a hex string) and returns the result

*Syntax:*
```javascript
Warp.Execute(hexstring, pass)
```

| Argument        | Description |
| --------------- | ----------- |
| **`hexstring`** | The encrypted code which needs to be executed in the QJS engine.<br> This can be either 1 string or an array of hex strings which will get auto-concatenated. |
| **`pass`**      | The password which was used for encryption |

<br>

>***Returns:** The result of the execution (could very well be undefined as well).*

<br>

### <u>Define</u>

Executes a block of encrypted code (provided as a hex string) and assigns the result to the specified global variable.

The variable name itself can serve as the password. This would be useful for encrypting entire functions.

*Syntax:*
```javascript
Warp.Define(varName, hexstring, [pass])
```

| Argument        | Description |
| --------------- | ----------- |
| **`varName`**   | The global variable name to assign the result to. |
| **`hexstring`** | The encrypted code which needs to be executed in the QJS engine.<br> This can be either 1 string or an array of hex strings which will get auto-concatenated. |
| **`pass`**      | Optional password which was used for encryption.<br> If not provided, **`varName`** is assumed to be the password. |

<br>

>***Returns:** `true` if successfully assigned a value else `false`. If the result of the execution is `undefined`, it will not be assigned.*

<br>

### <u>EncryptFile</u>

Encrypts the specified QJS file into a **`.ejs`** file using the specified password.
>**Please note that the code will not be validated with the engine at this point, so ensure you are using proper QJS code**

 **WARP** loads **`EJS`** files the same way as it loads **`QJS`** files (except that it is encrypted), so you can just drop them in any of the folders where you would place **`QJS`** files.

*Syntax:*
```javascript
Warp.EncryptFile(qjsFile, pass, [dstFile])
```

| Argument       | Description |
| -------------- | ----------- |
| **`qjsFile`**  | The source QJS file to be encrypted. Please use either **`.qjs`** or **`.qsrc`** suffix for clarity. |
| **`pass`**     | The password to use for encryption. |
| **`dstFile`**  | Optional file path for the encrypted EJS output. If not provided, **`qjsFile`** itself is used with the suffix changed from **`.qjs/.qsrc`** to **`.ejs`** |

<br>

>***Returns:** `true` if successfully encrypted else `false`.*

<br>

## File loaders

### <u>LoadYaml</u>
Loads the specified **YAML** file, converts the **Node hierarchy** into equivalent **JS hierarchy** and returns the result.

*Syntax:*
```javascript
Warp.LoadYaml(path)
```

| Argument   | Description |
| --------   | ----------- |
| **`path`** | The file to be loaded. Any relative paths will be relative to the **WARP** folder. |

>***Returns:**  
>the root object/array if successful else `false`.  
>If any error occurs during the loading process, a message pops up.*

<br>

### <u>LoadQJS</u>

Loads the specified **QJS** file and returns its result.

*Syntax:*
```javascript
Warp.LoadQJS(path)
```

| Argument   | Description |
| --------   | ----------- |
| **`path`** | The file to be loaded. Any relative paths will be relative to the **WARP** folder. |

<br>

>***Returns:** the result of the last evaluated expression from the file.*

<br>

### <u>LoadEJS</u>

Loads the specified [encrypted](#encryptfile) **EJS** file and returns its result.

*Syntax:*
```javascript
Warp.LoadEJS(path)
```

| Argument   | Description |
| --------   | ----------- |
| **`path`** | The file to be loaded. Any relative paths will be relative to the **WARP** folder. |

<br>

>***Returns:** the result of the last evaluated expression from the file.*

<br>

### <u>LoadExe</u>

Loads the specified 'exe' file into the [Exe Object]. Only available in [Test Bench] since it is only required there.
>**DO NOT USE THIS WITHIN A PATCH FUNCTION**

*Syntax:*
```javascript
Warp.LoadExe(path)
```

| Argument   | Description |
| --------   | ----------- |
| **`path`** | The file to be loaded. Any relative paths will be relative to the **WARP** folder. |

<br>

>***Returns:**  
>`true` if successful else `false`.  
>If any error occurs during the loading process, a message pops up.*

<br>

## Display functions

### <u>Show</u>

Displays the specified file/directory using the default application assigned in the OS.

Only available for the GUIs i.e. [Main GUI] & [Test Bench]. You can run it from [Console] but it won't do anything.

*Syntax:*
```javascript
Warp.Show(path)
```

| Argument   | Description |
| --------   | ----------- |
| **`path`** | The file/directory to be opened/displayed. Any relative paths will be relative to the **WARP** folder. |

<br>

### <u>ShowInDir</u>

Displays the specified file/directory inside it's parent directory using the file browser.

```javascript
Warp.ShowInDir(path)
```

| Argument   | Description |
| --------   | ----------- |
| **`path`** | The file/directory to be displayed. Any relative paths will be relative to the **WARP** folder. |

<br>

## Patch state functions

These functions pertain to the `selected` state of patches.

### <u>GetPatchState</u>
Retrieves the `selected` state of the specified patch.

*Syntax:*
```javascript
Warp.GetPatchState(name)
```

| Argument   | Description |
| --------   | ----------- |
| **`name`** | The name of the patch which we want to know about (a.k.a the function name).<br> **Remember this is not the title which gets displayed** |

<br>

>***Returns:** `true` if selected else `false`.*

<br>

### <u>SetPatchState</u>

Sets the `selected` state of the specified patch. Mostly used for deselecting conflicting patches.
Does nothing if the new state boolean matches the existing value of `selected`.

*Syntax:*
```javascript
Warp.SetPatchState(name, state)
```

| Argument    | Description |
| ----------- | ----------- |
| **`name`**  | The name of the patch which we want to modify (a.k.a the function name).<br> **Remember this is not the title which gets displayed** |
{ **`state`** | The new boolean `selected` state |

<br>

>***Returns:** `true` if successfully set the state else `false`.*

<br>

## Messaging functions

These functions are used for displaying message boxes explicitly from patches & extensions.

### <u>InformUser</u>
Used for informing user about something generic.

*Syntax:*
```javascript
Warp.InformUser(title, msg)
```

| Argument    | Description |
| ----------- | ----------- |
| **`title`** | The title to use for the Message Box. |
| **`msg`**   | The message to be displayed. |

<br>

### <u>WarnUser</u>
Used for warning user about some action.

*Syntax:*
```javascript
Warp.WarnUser(title, msg)
```

| Argument    | Description |
| ----------- | ----------- |
| **`title`** | The title to use for the Message Box. |
| **`msg`**   | The message to be displayed. |

<br>

## Message Control functions
Controls the visibility of messages coming from scripts inside [Script Window](Script-Window) and Log file.

### <u>BlockMsgs</u>
Blocks any messages from going to **Script Window or Log file** using a password to lock access. This includes reports about changes staged.

As a fail-safe, once the patch function completes, all messages are automatically re-allowed.

*Syntax:*
```javascript
Warp.BlockMsgs(pass, [inform])
```

| Argument    | Description |
| ----------- | ----------- |
| **`pass`**  | The password to use for locking access to messages. |
| **`inform`** | Optional boolean to indicate whether the user should be informed that the block has happened. Default is *`false`*. |

<br>

>***Returns:** `true` if successfully blocked else `false`.*

<br>

### <u>AllowMsgs</u>
Undoes a blockage made by **BlockMsgs** function. The password need to match with the one used while calling **BlockMsgs**.

*Syntax:*
```javascript
Warp.AllowMsgs(pass, [inform])
```

| Argument    | Description |
| ----------- | ----------- |
| **`pass`**  | The password which was used for locking access to messages. |
| **`inform`** | Optional boolean to indicate whether the user should be informed that the block has been removed. Default is *`false`*. |

<br>

>***Returns:** `true` if successfully unblocked else `false`.*

<br>

[**Return to top**](#table-of-contents)

<br>

## Further reading

- [Exe object](Exe-Object)
- [System object](System-Object)
- [Inbuilt API](Inbuilt-API)
- [Scripted API](Scripted-API)
- [Writing scripts](Writing-Scripts)

[Exe]: Exe-Object
[Exe Object]: Exe-Object
[Main GUI]: Main-GUI
[Test Bench]: Test-Bench
[Console]: Console
