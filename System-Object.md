# System

**System** object provides properties & functions for accessing the host filesystem and OS features to a certain extent.

## Table of Contents

- [Properties](#properties)
- [Modifiers](#modifiers)
	- [Copy](#copy)
	- [Delete](#delete)
	- [Trash](#trash)
	- [Move](#move)
	- [MkDir](#mkdir)
- [Name retrieval functions](#name-retrieval-functions)
	- [FileName](#filename)
	- [BaseName](#basename)
	- [Suffix](#suffix)
	- [DirName](#dirname)
	- [DirPath](#dirpath)
	- [FullPath](#fullpath)
- [Date retrieval functions](#date-retrieval-functions)
	- [CreatedDate](#createddate)
	- [ModifiedDate](#modifieddate)
	- [AccessedDate](#accesseddate)
	- [TouchedDate](#toucheddate)
- [Directory listing functions](#directory-listing-functions)
	- [GetFiles](#getfiles)
	- [GetDirs](#getdirs)
- [Testers](#testers)
	- [Exists](#exists)
	- [IsFile](#isfile)
	- [IsDir](#isdir)
	- [IsReadable](#isreadable)
	- [IsWritable](#iswritable)
	- [IsHidden](#ishidden)
- [Miscellaneous](#miscellaneous)
	- [SizeOf](#sizeof)

<br>

## Properties

| Property name        | Description                                                |
| :------------------- | :--------------------------------------------------------- |
| **System.LocalTime** | **Date** object pointing to current time in local timezone |
| **System.UtcTime**   | **Date** object pointing to current time in UTC            |

<br>

## Modifiers

The following functions modify the existence of a file/directory in 1 way or another.

### <u>Copy</u>

Copies a file/directory to a target file/directory.

*Syntax:*
```javascript
System.Copy(source, target, [force])
```

| Argument     | Description |
| --------     | ----------- |
| **`source`** | The source path which we need to copy from. |
| **`target`** | The destination path which we need to copy to. |
| **`force`**  | Optional boolean argument to enforce the copy process. |

*All the following combinations are valid for **`source` & `target`**.*

| Source | Target | What happens |
| ------ | ------ | ------------ |
| `file` | `file` | If the **`target`** already exists then it will fail unless you are setting **`force`** as `true`. |
| `file` | `dir`  | The **source** gets copied inside **`target`** directory. Same rules of **`force`** apply as above. |
| `dir`  | `dir`  | All the contents of the **`source`** directory gets copied inside **`target`** hierarchically and the same **`force`** setting is used in full hierarchy. |
 
<br>

>***Returns:** `true` if successfully copied else `false`.*  

<br>

### <u>Delete</u>

Deletes a file/directory. Trying to delete a non-empty dir without **`force`** will cause the function to fail.

*Syntax:*
```javascript
System.Delete(path, [force])
```

| Argument    | Description |
| --------    | ----------- |
| **`path`**  | The path to be deleted. |
| **`force`** | Boolean argument to enforce the deletion process.<br> For directories, this means everything inside it will get deleted before the directory itself is deleted. |

<br>

>***Returns:** `true` if successfully deleted else `false`.*  

<br>

### <u>Trash</u>

Moves a file/directory to the recycle bin.

*Syntax:*
```javascript
System.Trash(path)
```

| Argument    | Description |
| --------    | ----------- |
| **`path`**  | The path to be trashed. |

<br>

>***Returns:** `true` if successfully trashed else `false`.*  

<br>

### <u>Move</u>

Moves a file/directory to another path, essentially renaming it in the process.

*Syntax:*
```javascript
System.Move(source, target)
```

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

<br>

>***Returns:** `true` if successfully moved/renamed else `false`.*  

<br>

### <u>MkDir</u>

Create the directory specified. Any missing parent directories are also created.

*Syntax:*
```javascript
System.MkDir(path)
```

| Argument     | Description |
| --------     | ----------- |
| **`path`**   | The directory path to be created. |

<br>

>***Returns:** `true` if successfully done or if it already exists else `false`.*

<br>

## Name retrieval functions

All the following functions take a file **`path`** as argument and retrieve some part of it.

### <u>FileName</u>

Retrieve the file name part of a path.

*Syntax:*
```javascript
System.FileName(path)
```
<br>

### <u>BaseName</u>

Retrieve the base name of a path (i.e. file name without suffix).

*Syntax:*
```javascript
System.BaseName(path)
```
<br>

### <u>Suffix</u>

Retrieve the suffix of a path.

*Syntax:*
```javascript
System.Suffix(path)
```
<br>

### <u>DirName</u>

Retrieve the parent directory name of a path.

*Syntax:*
```javascript
System.DirName(path)
```

<br>

### <u>DirPath</u>

Retrieve the parent directory path of the given file path.

*Syntax:*
```javascript
System.DirPath(path)
```

<br>

### <u>FullPath</u>

Retrieve the absolute full path of the given path after resolving any symlinks or relative paths.

*Syntax:*
```javascript
System.FullPath(path)
```

<br>

## Date retrieval functions

All the following functions retrieve a specific date information of a **`path`** which could be either a file or a directory.

### <u>CreatedDate</u>

Retrieve the creation date of a file/directory.

*Syntax:*
```javascript
System.CreatedDate(path)
```

<br>

### <u>ModifiedDate</u>

Retrieve the last modified date of a file/directory.

*Syntax:*
```javascript
System.ModifiedDate(path)
```

<br>

### <u>AccessedDate</u>

Retrieve the last accessed date of a file/directory.


*Syntax:*
```javascript
System.AccessedDate(path)
```

<br>

### <u>TouchedDate</u>

Retrieve the last date when a file/directory was touched i.e. metadata was changed for e.g. when permissions change.

*Syntax:*
```javascript
System.TouchedDate(path)
```

<br>

## Directory listing functions

### <u>GetFiles</u>

Get the list of files in a directory.

*Syntax:*
```javascript
System.GetFiles(path, [filters])
```

| Argument      | Description |
| --------      | ----------- |
| **`path`**    | The directory path to be searched. |
| **`filters`** | Optional Global patterns to restrict the list to matching names (similar to `ls` command). For e.g. `"*.yaml"`. |
  
<br>

>***Returns:***
>- _the matched list of files (all files if no filters provided) OR_
>- _empty list (if path is invalid or directory didn't have any matching files)_

<br>

### <u>GetDirs</u>

Get the list of sub directories in a directory.

*Syntax:*
```javascript
System.GetDirs(path, [filters])
```
  
| Argument      | Description |
| --------      | ----------- |
| **`path`**    | The directory path to be searched. |
| **`filters`** | Optional Global patterns to restrict the list to matching names (similar to `ls` command). For e.g. `"*in"`. |

<br>
  

>***Returns:***
>- _the matched list of sub-directories (all of them if no filters provided) OR_
>- _empty list (if path is invalid or directory didn't have any matching subdirs)_

<br>

## Testers

All of the following functions test for a specific status of a file/directory **`path`**.

### <u>Exists</u>

Check for existence of a path in the filesystem.

*Syntax:*
```javascript
System.Exists(path)
```
>***Returns:** `true` or `false` .*

<br>

### <u>IsFile</u>

Check whether the path is an existing file or a symbolic link to one.

*Syntax:*
```javascript
System.IsFile(path)
```
>***Returns:** `true` or `false` .*

<br>

### <u>IsDir</u>

Check whether the path is an existing directory or a symbolic link to one.

*Syntax:*
```javascript
System.IsDir(path)
```
>***Returns:** `true` or `false` .*

<br>

### <u>IsReadable</u>

Check whether the path can be read from. Can be file or directory.

*Syntax:*
```javascript
System.IsReadable(path)
```
>***Returns:** `true` or `false` .*

<br>

### <u>IsWritable</u>

Check whether the path can be modified. Can be file or directory.

*Syntax:*
```javascript
System.IsWritable(path)
```
>***Returns:** `true` or `false` .*

<br>

### <u>IsExecutable</u>

Check whether the path has execution permission. Can be file or directory.

*Syntax:*
```javascript
System.IsExecutable(path)
```
>***Returns:** `true` or `false` .*

<br>

### <u>IsHidden</u>

Check whether the path is marked as hidden by the filesystem. Can be file or directory.

*Syntax:*
```javascript
System.IsHidden(path)
```
>***Returns:** `true` or `false` .*

<br>

## Miscellaneous

### <u>SizeOf</u>

Retrieve the size of a file in bytes.

*Syntax:*
```javascript
System.SizeOf(path)
```

| Argument      | Description |
| --------      | ----------- |
| **`path`**    | The file path (can be a symlink) whose size is needed. |

<br>

>***Returns:** the file's size or `0` if inaccesible / empty / not a file.*

<br>

[**Return to top**](#table-of-contents)

<br>

## Further reading

- [Warp object](Warp-Object)
- [Exe object](Exe-Object)
- [Inbuilt API](Inbuilt-API)
- [Scripted API](Scripted-API)
- [Writing scripts](Writing-Scripts)
