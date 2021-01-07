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

  Copies the **`source`** to the **`target`**. **`force`** argument enforces the copy process.
  
  Returns true if successfully copied. All the following combinations are valid for **`source` & `target`**.
	  
  | Source | Target | What happens |
  |---|---|---|
  | file | file | If the **`target`** already exists then it will return `false` unless you are setting **`force`** as `true` |
  | file | dir | The **source** gets copied inside **`target`** directory. Same rules of **`force`** apply as above. |
  | dir | dir | All the contents of the **`source`** directory gets copied inside **`target`** hierarchically and the same **`force`** setting is used in full hierarchy. |

- **System.Delete(path, [force]**

  Delete the specified **`path`**. It can be either a file or directory. 
  
  As before the **force** setting enforces the deletion. For directories, this means everything inside it will get deleted before the directory itself is deleted.
  
  Returns `true` if successfully deleted. Trying to delete a non-empty dir without **`force`** will make the function return false.

- **System.Move(source, target)**

  Moves the specified **`source`** to the **`target`** path, essentially renaming it in the process.
  
  Returns `true` if successfully moved/renamed. All the following combinations are valid for **`source` & `target`**.
	  
  | Source | Target | What happens |
  |---|---|---|
  | file | file | If the **`target`** already exists then it returns `false` |
  | file | dir | The **`source`** gets moved inside **`target`** directory unless it already has a file with the same name |
  | dir | dir | If the **`target`** already exists then the **`source`** gets moved inside the **`target`** directory |

- **System.MkDir(path)**

  Create the directory specified by the **`path`**. Any missing parent directories are also created.
  
  Returns `true` if successfully done or if it already exists.
	
### Name retrieval

- **System.FileName(path)**

  Retrieve the file name part of the specified file **`path`**.
  
- **System.BaseName(path)**

  Retrieve the base name of the specified file **`path`** (file name without suffix).

- **System.Suffix(path)**

  Retrieve the suffix of the specified file **`path`**.

- **System.DirName(path)**

  Retrieve the parent directory name of the specified file/directory **`path`**.

- **System.DirPath(path)**

  Retrieve the parent directory path for the specified file/directory **`path`**.

- **System.FullPath(path)**

  Retrieve the absolute full path of the specified file/directory **`path`** without any symlinks or relative paths.

### Date retrieval

- **System.CreatedDate(path)**

  Retrieve the creation date of the specified file/directory **`path`**.

- **System.ModifiedDate(path)**

  Retrieve the last modified date of the specified file/directory **`path`**.

- **System.AccessedDate(path)**

  Retrieve the last accessed date of the specified file/directory **`path`**.

- **System.TouchedDate(path)**

  Retrieve the last date when the specified file/directory **`path`** was touched (which also includes permission changes).
	  
### Directory Content retrieval

- **System.GetFiles(path, [filters])**

  Get the list of files in the specified directory **`path`**.
  
  The **`filters`** are optional global patterns to restrict the list to matching filenames (like in `ls` command). For e.g. "\*.yaml" .

- **System.GetDirs(path, [filters])**

  Get the list of sub directories in the specified directory **`path`**.
  
  The **`filters`** work the same way as above.
	
### Testers

All of the following functions return `true` or `false` to indicate success or failure.

- **System.Exists(path)**

  Check for existence of the specified **`path`** in the filesystem.
  
- **System.IsFile(path)**

  Check whether the specified **`path`** is an existing file or a symbolic link to one.

- **System.IsDir(const QString& path)**

  Check whether the specified **`path`** is an existing directory or a symbolic link to one.

- **System.IsReadable(const QString& path)**

  Check whether the specified **`path`** can be read from.

- **System.IsWritable(const QString& path)**

  Check whether the specified **`path`** can be modified.

- **System.IsExecutable(const QString& path)**

  Check whether the specified **`path`** has execution permission.

- **System.IsHidden(const QString& path)**

  Check whether the specified **`path`** is treated as hidden in the filesystem
	  
### Miscellaneous

- **System.SizeOf(path)**

  Retrieve the size of the specified **`path`** in bytes.
