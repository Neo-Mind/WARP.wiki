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
- GroupName1:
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

#       etc.

- GroupName2:
    title : <Brief title>
    mutex : true/false
    color : <Valid color>

    patches:
        - PatchName21:
            title: <Brief title>
            recommend : yes/no
            author : <Author name(s)>
            desc : <Proper description of the patch>

#etc.
```

Couple of points to consider:

1. The name of the patch also serves as the name of the [Patch function](#patch-functions) that needs to be called.

2. The **`title`, `author`, `desc` & `recommend`** keys are used while displaying the patch in the [Patch list]. 

3. The **`recommend`** key also serves to identify the patch as a ***'recommended'*** one or not which subsequently ties into the **Select Recommended** action.

4. The **`needs`** key can be used to define a dependency chain.

   It should be either an existing patch **`name`** or a list of such names which needs to be enabled first before the current patch.

   Conversely if the dependent patch gets de-selected the current one will deselect as well.
   
5. The group name and patch name have no inter-dependency, however neither one can be empty.

6. Personally, I use the group name to either   
   - name the **QJS** file containing the **Patch functions** OR
   - name a common function used in implementation of the constituent patches if any.
 
7. The **`title` & `color`** of a group are utilized while displaying it's constituent patches in the [Patch list].

8. The **`mutex`** part is used internally to deselect other patches in the same group when one gets selected.

9. As mentioned earlier, aside from the **`name`** all other members of a patch as well as a group are optional.

   If not specified, they pick up the following default values:
   
    | Group Member | Default value     |
	| :----------- | :---------------- |
	| **`title`**    | group name itself |
	| **`mutex`**    | true              |
	| **`color`**    | transparent       |

	| Patch Member  | Default value     |
	| :-----------  | :------------     |
	| **`title`**     | patch name itself |
	| **`author`**    | 'Unknown'         |
	| **`recommend`** | no                |
	| **`desc`**      | will be empty     |
	| **`needs`**     | will be empty     |

<br>

## Patch functions

As stated before, every patch has an associated **QJS** function and it shares the **`name`** with the patch.

For a patch to become available in the [Patch list], this function should have already been defined.

For this reason, the tool auto-loads scripts first if not done atleast once. 
The function can be implemented as either a regular function or an arrow function.

In addition it can also have some member functions as well for specific purposes.
A general syntax is shown below:

```javascript
PatchName = function(name)
{
	<bunch of code>
	return true;
};

/// All the members below are optional
PatchName.validate = function(name)
{
	<prep code>
	return <validation expression>
};

PatchName.cleanup = function(name)
{
	<bunch of code>
};

PatchName.onSelected = function(name)
{
	<bunch of code>
};

PatchName.onDeselected = function(name)
{
	<bunch of code>
};

PatchName.onApplied = function(name)
{
	<bunch of code>
};
```

The member functions are :

- **`validate`**

  This function if defined, will check whether this patch can be used with the loaded [Exe] and return `true/false` accordingly.

  The patch is added to the [Patch list] only if this function returns `true` or if the function is not defined.

- **`cleanup`**

  When the user tries to deselect a patch, the following events occur in sequence:
  
  - The tool will clear the changes staged by it.

  - This function if defined, gets called to perform any additional cleanup aside what was already done.

  - Selection status is updated.
  
  - **`onDeselected`** function gets called (if defined).
  
  A typical use case is to transfer some shared data between related patches if the other one is still selected.
  
- **`onSelected`**

  Once the 'selection' status is set to `true` for a patch, this function (if defined) gets called.

  One use case would be for some post-processing work like logging the status.
  
- **`onDeselected`**

  Once the 'selection' status is set to `false` for a patch, this function (if defined) gets called.

  It is more or less redundant with **`cleanup`** function aside from when it is invoked.

  It can be useful for post-processing just like **`onSelected`**.
  
- **`onApplied`**

  This function if defined, gets invoked when a patch gets applied to the [Exe]. 

  It can be used to perform any additional steps like copying necessary supporting files.

<br>

### <u>Arguments</u>

The tool supplies the **Patch Name** as an argument to all the patch function as well as it's member functions.

However, it is upto you whether you want to accept it or ignore it.

For e.g.
```javascript
JustAPatch = () =>
{
	Exe.SetHex(0x2424, MOV(EAX, ECX));
	return true;
};
```

This is a valid patch function and it is not expecting any arguments.

Future plan: (**Patch title** might be sent as the 2nd argument)

<br>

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
   
   - no message 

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