# Warp 

**Warp** object is a representative of the tool and serves to provide access to values & functions outside the scope of [Exe](Exe-Object) and [System](System-Object) objects.

## Table of Contents

- [Properties](#properties)
- [Functions](#functions)

## Properties

| Name                  | Description                                          |
| :-------------------- | :--------------------------------------------------- |
| **Warp.Path**         | Current running directory                            |
| **Warp.SrcExe**       | Path to the source exe                               |
| **Warp.TgtExe**       | Path to the target exe                               |
| **Warp.SelCount**     | No of selected patches.                              |
| **Warp.TestDir**      | Only in [Test Bench]. Current Test Directory from which the exe files have been listed |
| **Warp.ExtnSelCount** | Only in [Test Bench]. No of selected extensions.     |
| **Warp.ExeSelCount**  | Only in [Test Bench]. No of selected test exe files. |

## Functions

- **Warp.LoadYaml(path)**  
  *Loads the specified **YAML** file, converts the **Node hierarchy** into equivalent **JS hierarchy** and returns it.*
  
  | Argument   | Description |
  | --------   | ----------- |
  | **`path`** | The file to be loaded. Any relative paths will be relative to the **WARP** folder. |
  
  ***Returns:** `true` if successful else `false`. If any error occurs during the loading process, a message pops up.*  
  <br>

- **Warp.LoadQJS(path)**  
  *Loads the specified **QJS** file and returns its result.*
  
  | Argument   | Description |
  | --------   | ----------- |
  | **`path`** | The file to be loaded. Any relative paths will be relative to the **WARP** folder. |
  
  ***Returns:** the result of the last evaluated expression from the file.*  
  <br>
  
- **Warp.Show(path)** (Only available in [Main GUI](Main-GUI) & [Test Bench])  
  *Displays the specified file/directory using the default application assigned in the OS.*

  | Argument   | Description |
  | --------   | ----------- |
  | **`path`** | The file/directory to be opened/displayed. Any relative paths will be relative to the **WARP** folder. |

  <br>
  
- **Warp.LoadExe(path)** (Only available in [Test Bench]).  
  *Loads the specified 'exe' file into the [Exe Object](Exe-Object). Works as a safer alternative to **Exe.Load(path)**.*  
  ***`Never use this within a Patch`***.
  
  | Argument   | Description |
  | --------   | ----------- |
  | **`path`** | The file to be loaded. Any relative paths will be relative to the **WARP** folder. |
  
  ***Returns:** `true` if successful else `false`. If any error occurs during the loading process, a message pops up.*

[Test Bench]: Test-Bench