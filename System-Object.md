# System

**System** object provides properties & functions for accessing the host filesystem and OS features to a certain extent.

## Table of Contents

- [Properties](#properties)
- [Functions](#functions)
	- [Modifications](#modifications)
	- [Name retrieval](#name-retrieval)
	- [Directory content retrieval](#directory-content-retrieval)
	- [Testers](#testers)
	- [Miscellaneous](#miscellaneous)

## Properties

| Name                 | Description                                                |
| :------------------- | :--------------------------------------------------------- |
| **System.LocalTime** | **Date** object pointing to current time in local timezone |
| **System.UtcTime**   | **Date** object pointing to current time in UTC            |

## Functions

### Modifications

- **System.Copy(source, target, [force])**  
  *Copies a file/directory to a target file/directory*
  
  | Argument     | Description |
  | --------     | ----------- |
  | **`source`** | The source path which we need to copy from. |
  | **`target`** | The destination path which we need to copy to. |
  | **`force`**  | Boolean argument to enforce the copy process .|
  
  *All the following combinations are valid for **`source` & `target`**.*
  
  | Source | Target | What happens |
  | ------ | ------ | ------------ |
  | `file` | `file` | If the **`target`** already exists then it will fail unless you are setting **`force`** as `true`. |
  | `file` | `dir`  | The **source** gets copied inside **`target`** directory. Same rules of **`force`** apply as above. |
  | `dir`  | `dir`  | All the contents of the **`source`** directory gets copied inside **`target`** hierarchically and the same **`force`** setting is used in full hierarchy. |
  
  ***Returns:** `true` if successfully copied else `false`.*  
  <br>

- **System.Delete(path, [force]**  
  *Deletes a file/directory*
  
  | Argument     | Description |
  | --------     | ----------- |
  | **`path`**   | The path to be deleted. |
  | **`force`**  | Boolean argument to enforce the deletion process.<br> For directories, this means everything inside it will get deleted before the directory itself is deleted. |
  
  *Trying to delete a non-empty dir without **`force`** will cause the function to fail*
  
  ***Returns:** `true` if successfully deleted else `false`.*  
  <br>

- **System.Move(source, target)**  
  *Moves a file/directory to another path, essentially renaming it in the process.*

  | Argument     | Description |
  | --------     | ----------- |
  | **`source`** | The source path which we need to move. |
  | **`target`** | The destination path. |

  *All the following combinations are valid for **`source` & `target`**.*

  | Source | Target | What happens |
  | ------ | ------ | ------------ |
  | `file` | `file` | If the **`target`** already exists then it returns `false`. |
  | `file` | `dir`  | The **`source`** gets moved inside **`target`** directory unless it already has a file with the same name. |
  | `dir`  | `dir`  | If the **`target`** already exists then the **`source`** gets moved inside the **`target`** directory.     |

  ***Returns:** `true` if successfully moved/renamed else `false`.*  
  <br>
  
- **System.MkDir(path)**  
  *Create the directory specified. Any missing parent directories are also created.*

  | Argument     | Description |
  | --------     | ----------- |
  | **`path`**   | The directory path to be created. |

  ***Returns:** `true` if successfully done or if it already exists else `false`.*

### Name retrieval
All the following functions take a file **`path`** as argument and retrieve some part of it.

- **System.FileName(path)**
  *Retrieve the file name part of a path.*  
  <br>

- **System.BaseName(path)**  
  *Retrieve the base name of a path (i.e. file name without suffix).*  
  <br>
  
- **System.Suffix(path)**  
  *Retrieve the suffix of a path.*    
  <br>

- **System.DirName(path)**  
  *Retrieve the parent directory name of a path.*  
  <br>

- **System.DirPath(path)**  
  *Retrieve the parent directory path of the given file path.*  
  <br>

- **System.FullPath(path)**  
  *Retrieve the absolute full path of the given path after resolving any symlinks or relative paths.*  

### Date retrieval
All the following functions retrieve a specific date information of a **`path`** which could be either a file or a directory.

- **System.CreatedDate(path)**  
  *Retrieve the creation date of a file/directory.*  
  <br>

- **System.ModifiedDate(path)**  
  *Retrieve the last modified date of a file/directory.*  
  <br>

- **System.AccessedDate(path)**  
  *Retrieve the last accessed date of a file/directory.*  
  <br>

- **System.TouchedDate(path)**  
  *Retrieve the last date when a file/directory was touched i.e. metadata was changed for e.g. when permissions change.*

### Directory Content retrieval

- **System.GetFiles(path, [filters])**  
  *Get the list of files in a directory*
  
  | Argument      | Description |
  | --------      | ----------- |
  | **`path`**    | The directory path to be searched. |
  | **`filters`** | Global patterns to restrict the list to matching names (similar to `ls` command). For e.g. `"*.yaml"`. |
  
  ***Returns: the matched list of files (all files if no filters provided) or empty list (if path is invalid or directory didn't have any matching files)*

- **System.GetDirs(path, [filters])**
  *Get the list of sub directories in a directory*
  
  | Argument      | Description |
  | --------      | ----------- |
  | **`path`**    | The directory path to be searched. |
  | **`filters`** | Global patterns to restrict the list to matching names (similar to `ls` command). For e.g. `"*in"`. |
  
  ***Returns: the matched list of subdirectories (all of them if no filters provided) or empty list (if path is invalid or directory didn't have any matching subdirectories)*

### Testers

All of the following functions test for a specific status of a file/directory **`path`** and return `true` or `false`.

- **System.Exists(path)**  
  *Check for existence of a path in the filesystem.*  
  <br>
  
- **System.IsFile(path)**  
  *Check whether the path is an existing file or a symbolic link to one.*  
  <br>

- **System.IsDir(path)**  
  *Check whether the path is an existing directory or a symbolic link to one.*  
  <br>

- **System.IsReadable(path)**  
  *Check whether the path can be read from. Can be file or directory.*  
  <br>

- **System.IsWritable(path)**  
  *Check whether the path can be modified. Can be file or directory.*  
  <br>

- **System.IsExecutable(path)**  
  *Check whether the path has execution permission. Can be file or directory.*  
  <br>

- **System.IsHidden(path)**  
  *Check whether the path is marked as hidden by the filesystem. Can be file or directory.*  
  <br>

### Miscellaneous

- **System.SizeOf(path)** 
  *Retrieve the size of a file in bytes.*

  | Argument      | Description |
  | --------      | ----------- |
  | **`path`**    | The file path (can be a symlink) whose size is needed. |
  
  ***Returns:** the file's size or 0 if inaccesible / empty / not a file.
