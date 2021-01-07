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

  Loads the specified **YAML** file **`path`**, converts the **Node hierarchy** into equivalent **JS hierarchy** and returns it.
  
  If any error occurs during the loading process, a message pops up and it returns `false` instead.
 
- **Warp.LoadQJS(path)**

  Loads the specified **QJS** file **`path`** and returns the result of the last evaluated expression.

- **Warp.Show(path)**

  Only Available in [Main GUI](Main-GUI) & [Test Bench]. Displays the specified file/directory using the default application assigned in the OS.

- **Warp.LoadExe(path)**

  Only available in [Test Bench]. Loads the specified file **`path`** into the [Exe Object](Exe-Object).
  
  If any error occurs during the loading process, a message pops up and it returns `false` instead.
  
  Alternatively, you can also use **Exe.Load(path)** as well. **Be careful not to use this within a Patch**.

[Test Bench]: Test-Bench