# Writing Patches

## Table of Contents

- [Introduction](#introduction)
- [Defining patches](#defining-patches)
- [Patch functions](#patch-functions)
	- [Arguments](#arguments)
	- [Return value](#return-value)
	- [Usual steps](#usual-steps)


<br>

## Introduction

A patch is a mechanism by which the **WARP** tool specifies changes to be done in an [Exe].
When defined and found valid they get added to the [Patch list].

<img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Main/PatchList.gif"><br>

Every patch works by means of an associated function in the underlying **QJS** engine.

When a user selects a **patch** in the [Main GUI](Main-GUI) , this function gets called and sets up the modifications to be done.

The modifications are only done when the patches get ***'applied'***.

<br>

## Defining patches

Patches are defined by means of it's **`name`** along with **`title`, `author`, `desc`, `needs` & `recommend`** keys.

Every patch needs to be a part of a group and each such **group** also has **`name`, `title`, `mutex` & `color`** keys.

For both patches & their groups, the **`name`** is the only mandatory information required.

The tool reads the patch & group definitions from a specific YAML file called **'Patches.yml'**. It has the following format:

```yaml
GroupName1:
  title : <Brief title for the group which gets displayed along with the patch title. All Caps are suggested.>
  mutex : true/false #Indicates whether patches in this group are mutually exclusive or not
  color : <Color to use for the title expressed as a keyword or #hexcode or [r,g,b,a]>

  patches:
    - PatchName11:
        title : <Brief title for the patch>
        recommend : yes/no #Whether to mark it as recommended or not
        author : <Name of the author(s)>
        desc : <Proper description of the patch. Can be as long as you need.>
        needs: 
          - PatchName21
          - PatchName31

    - PatchName12:
        title: <Brief title>
        recommend : yes/no
        author : <Author name(s)>
        desc : <Proper description of the patch>
        allowSkip: true

  #       etc.

GroupName2:
  title : <Brief title>
  mutex : true/false
  color : <Valid color>
  allowSkip: true

  patches:
    - PatchName21:
        title: <Brief title>
        recommend : yes/no
        author : <Author name(s)>
        desc : <Proper description of the patch>

#etc.

include:
  - <yaml path1>
  - <yaml path2>
```

Couple of points to consider:

1. The name of the patch also serves as the name of the [Patch function](#patch-functions) that needs to be called.

2. The **`title`, `author`, `desc` & `recommend`** keys are used while displaying the patch in the [Patch list]. 

3. The **`recommend`** key also serves to identify the patch as a ***'recommended'*** one or not which subsequently ties into the **Select Recommended** action.

4. The **`allowSkip`** key can be used to allow skipping a patch, if it's function is not defined. This means that no warning would be given for these patches.

   You can also specify the key on patch groups to allow skipping the entire group.

5. The **`needs`** key can be used to define a dependency chain.

   It should be either an existing patch **`name`** or a list of such names which needs to be enabled first before the current patch.

   Conversely if the dependent patch gets de-selected the current one will deselect as well.
   
6. The group name and patch name have no inter-dependency, however neither one can be empty.

7. Personally, I use the group name to either   
   - name the **QJS** file containing the **Patch functions** OR
   - name a common function used in implementation of the constituent patches if any.
 
8. The **`title` & `color`** of a group are utilized while displaying it's constituent patches in the [Patch list].

9. The **`mutex`** part is used internally to deselect other patches in the same group when one gets selected.

10. As mentioned earlier, aside from the **`name`** all other members of a patch as well as a group are optional.

   If not specified, they pick up the following default values:

	| Group Member | Default value     |
	| :----------- | :---------------- |
	| **`title`**    | group name itself |
	| **`mutex`**    | `true`            |
	| **`color`**    | transparent       |
	| **`allowSkip`** | `false` |


	| Patch Member  | Default value     |
	| :-----------  | :------------     |
	| **`title`**     | patch name itself |
	| **`author`**    | `Unknown`         |
	| **`recommend`** | no                |
	| **`desc`**      | will be empty     |
	| **`needs`**     | will be empty     |
	| **`allowSkip`** | `false` |

11. Now, you can also add hyperlinks in the description of patches and extensions if you want using the `<a> </a>` tag just like in html.

12. Similarly if you wish to copy the details of a patch, simply **`right click`** instead of **`left click`** on the selector to copy to clipboard.

    You will get a notification saying that the details has been copied.

    The same also works for Extension details and Exe names in [Test Bench](Test-Bench)

14. You can make use of the **`include`** key to import additional Patch definitions from other files.
  
    This process is recursive and helps to keep a proper hierarchy without making 1 single bloated file. Nevertheless, the root is still `Patches.yml`.

<br>

## Patch functions

As stated before, every patch has an associated **QJS** function and it shares the **`name`** with the patch.

For a patch to become available in the [Patch list], this function should have already been defined.

For this reason, the tool auto-loads scripts first if not done atleast once. 
The function can be implemented as either a regular function or an arrow function. **Always ensure that it returns true to indicate success**.

The general syntax is shown below (both the arguments are optional):

```javascript
PatchName = function(name, title)
{
	<bunch of code>
	return true;
};
```
And here is the arrow function form

```javascript
PatchName = (name, title) =>
{
	<bunch of code>
	return true;
};
```

In addition the Patch function can also have some member functions and variables for specific purposes as listed below:

<br>

### <u>Member Functions :</u>

- **`validate`**

  This function (if defined), will check whether this patch can be used with the loaded [Exe] and return `true/false` accordingly.

  The patch is added to the [Patch list] only if this function returns `true` or if the function is not defined.

  General Syntax:

  ```javascript
  PatchName.validate = function(name, title)
  {
    <prep code>
    return <validation expression>
  };
  ```

- **`init`**

  Once a patch has been validated and enabled, this function (if defined) will get executed.
  
  While mostly redundant with **`validate`** function, this function's purpose is to enable initialization of client specific values required by the patch, whenever a client gets loaded.

  General Syntax:

  ```javascript
  PatchName.init = function(name)
  {
    <init code>
  };
  ```

- **`onSelected`**

  Once the 'selection' status is set to `true` for a patch, this function (if defined) gets called.

  One use case would be for some post-processing work like logging the status.
  
  General Syntax:

  ```javascript
  PatchName.onSelected = function(name, title)
  {
	  <bunch of code>
  };
  ```

- **`cleanup` & `onDeselected`**

  When the user tries to deselect a patch, the following events occur in sequence:
  
  - The tool will clear the changes staged by it.

  - **`cleanup`** function (if defined), gets called to perform any additional cleanup aside what was already done.

  - Selection status is set to `false`.
  
  - **`onDeselected`** function (if defined), gets called .
  
  A typical use case for **`cleanup`** is to transfer some shared data between related patches if the other one is still selected.
  
  On the other hand, **`onDeselected`** can be used for some post-processing work similar to **`onSelected`**.
  
  General syntax for both:

  ```javascript
  PatchName.cleanup = function(name, title)
  {
	  <bunch of code>
  };
  
  PatchName.onDeselected = function(name, title)
  {
	  <bunch of code>
  };

- **`onApplied`**

  This function if defined, gets invoked when a patch gets applied to the [Exe]. 

  It can be used to perform any additional steps like copying necessary supporting files.

  General syntax:

  ```javascript
  PatchName.onApplied = function(name)
  {
	  <bunch of code>
  };
  ```

<br>

As shown above, the tool supplies the **Patch Name** as an argument (and also the **Patch Title** in some cases) to the member functions as well.

However, they are optional and it is upto you whether you want to accept it or ignore it.

For e.g.
```javascript
JustAPatch = () =>
{
	Exe.SetHex(0x2424, MOV(EAX, ECX));
	return true;
};
```

is completely valid and you can use similar format for member functions as well.

<br>

### <u>Member variables</u>

- **`initvars`**

  This property if set should be an array of variable names and corresponding values that they need to be initialized to whenever a client gets loaded.

  For e.g.
  ```javascript
  MyPatch.initvars = ["V1", 100, "V2", ECX];
  ```

  This will set `MyPatch.V1` to `100` and `MyPatch.V2` to `ECX` **Register** when the client loads.
  
  If the patch function is not an arrow function, You can use `this.V1` and `this.V2` inside the function to refer to these values.

- **`clearvars`**

  Similarly, this property if set should be an array of variable names that need to be wiped whenever a client gets loaded.

  For e.g.
  ```javascript
  MyPatch.clearvrs = ["LCache"];
  ```

  This will delete `MyPatch.LCache` when the client loads.

Both of these activities are performed before the **`init`** function

> **`clearvars` takes precedence over `initvars`.**

> **This means that if you use the same variable name in both arrays, then it gets wiped rather than set to the value. So avoid mixing them.**


### <u>Return value</u>

There are 3 scenarios in which a Patch function stops further execution and return control back to the tool.

1. **Error occured:**

   The **QJS** engine will automatically detect known errors like syntax issues, unknown variable access etc.

   In addition to this, it is also possible to report an error from the script by means of the `throw` keyword and an `Error` object.
   
   ```javascript
   throw Error("Something failed");
   ```
   
   This message will get displayed in an **Error MessageBox**.

2. **Cancellation needed:**

   Often times the patch function needs to stop further progress either because the user cancelled while entering an input or it was pointless to continue any further.

   To indicate this scenario to the tool, the function simply needs to `return` or `throw` either a **`false`** OR a non-boolean value.
   
   - no message (using `false`)

   ```javascript
   return false;
   ```
   
   - with message

   ```javascript
   throw "Not going forward";
   ```
   
   If a non-boolean value is 'returned/thrown' , it will get displayed in a **Warning MessageBox**.

   For convenience, there is a [Cancel](Scripted-API#cancel) function available.
   
   >**Please note: a QJS function always returns something.**  
   > *If you do not have an explicit `return` or `throw` statement, 
    then the returned value is `undefined` and 
     it will be treated as a cancellation.*

3. **Normal exit:**

   To perform a normal exit from the function, it needs to **`return true`**.

<br>

### <u>Usual steps</u>

Every patch function is different and therefore difficult to generalize the steps.

However, these are some of the usual steps involved in a patch function:

- ***Gathering information***

	- Find the reference location (usually a `PUSH`) of a string using combination of the [Exe.Find](Exe-Object#content-query-functions) functions.
	
	- Find the address(es) where a known code pattern occurs using [Exe.FindHex](Exe-Object#findhex) & [Exe.FindHexN](Exe-Object#findhexn) functions.
	
	- Use the reference address to discover a second pattern in it's vicinity.
	
	- Extract some data from the addresses found with one of the [Exe.Get](Exe-Object#content-extractors) functions.
	
	- Retrieve inputs from user with the [Exe.GetUserInput](Exe-Object#getuserinput) function.
	
	- Sometimes, the inputs are YAML files which need to be loaded using [Warp.LoadYaml](Warp-Object#loadyaml) function to get an array or hashmap.
	
	- Use [TextFile](TextFile) & [BinFile](BinFile) classes for loading custom input files.

- ***Processing the information***

	- Prepare code and/or new strings to replace or insert utilizing the information obtained so far.

	  [Filler](Scripted-API#filler) function will be used for making placeholders for unknown values.
	  
	- If you are trying to insert something, then allocate space for it with [Exe.FindSpace](Exe-Object#findspace) function.
	
	- Substitute placeholders if any with [SwapFillers](Scripted-API#swapfillers) and/or [SetFillTargets](Scripted-API#setfilltargets) functions.

- ***Staging changes***

	- Perform replacements using one of the [Exe.Set](Exe-Object#content-setters) functions.
	
	- Peform insertions using one of the [Exe.Add](Exe-Object#content-insertion-functions) functions.
	
- ***Finally the mandatory step => return `true`***

<br>

[**Return to top**](#table-of-contents)

<br>

## Further reading

- [Inbuilt API](Inbuilt-API)
- [Scripted API](Scripted-API)
- [Writing scripts](Writing-Scripts)

[Exe]: Exe-Object
[Patch list]: Main-GUI#patch-list