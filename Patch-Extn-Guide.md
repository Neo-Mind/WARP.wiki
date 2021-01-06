# Patches & Extensions

This guide is intended for people who are interested in knowing more about Patches & Extensions including how to define new ones. Regular users can skip this one.

## Table of Contents

- [About Exe Object](#about-exe-object)
- [Intro to Patches](#intro-to-patches)
- [Defining Patches](#defining-patches)
- [Patch Function]
- [Intro to Extensions](#intro-to-extensions)
- [Defining Extensions](#defining-extensions)
- [Extension Function](#extension-function)

## About Exe Object

The tools extend Standard JS (ECMA-262) with additional APIs (Classes, Objects & Functions) to facilitate accessing exe files, environment, or interactions with tools themselves.

Among these additions, the most important one is the [Exe Object]. It provides the access to the currently loaded application with a heap of functions.

Some common ones used are :

- **Exe.FindHex, Exe.GetHex, Exe.SetHex, Exe.AddHex**
- **Exe.FindText, Exe.GetText, Exe.SetText, Exe.AddText**
- **Exe.SetJMP, Exe.SetCALL, Exe.FindSpace, Exe.GetUserInput**

Refer [Exe Object] for the complete list. This object has a sort of symbiotic relationship with Patches when it comes to making changes in the exe.

## Intro to Patches

As explained in the [Home](Home) page, Patches are a means of specifying changes to be done in an app.

When you define patches, you need to provide its **name** along with some additional info i.e. **title, author, description, recommendation status** (all of which are optional).
Also every **Patch** need to be part of a **group** and each **group** also has a **name** along with additional info i.e. **title, mutex, color**.

For a Patch to work it needs a corresponding function defined using **QJS** with the same **name** as the patch. You can see [more about it later](#patch-function).
When a Patch is selected, the tool invokes this function with the patch **name** as the argument.

## Defining Patches

Patches are defined in the YAML file named **'Patches.yml'** which has the following format.

```yaml
groups:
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
            
            - PatchName12:
                title: <Brief title>
                recommend : yes/no
                author : <Author name(s)>
                desc : <Proper description of the patch>
            
#           etc.
    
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
    
#   etc.
```

The **groups** array would be already there in **'Patches.yml'**. You simply need to add the extra patches & groups you want to the list.

A Group's name has no influence on the patches it holds. However, it cannot be empty either. The group name can be useful in naming script files containing the [Patch Function] implementation.

Another use case is when a common function is used for implementing multiple patches in a group, in which case that function can have the group's name.

The **title & color** of a group are utilized while displaying its constituent patches as shown below.

<img src = "../raw/base/Images/Wiki/PatchList.png">

The **mutex** part is used internally to deselect other patches in the same group when it is true. As mentioned earlier all the keys in a group, as well as a patch, are optional.

| Group Member | Default value     |
| :----------- | :---------------- |
| **title**    | group name itself |
| **mutex**    | true              |
| **color**    | transparent       |

<br>

| Patch Member  | Default value     |
| :-----------  | :------------     |
| **title**     | patch name itself |
| **author**    | 'Unknown'         |
| **recommend** | no                |
| **desc**      | will be empty     |

## Patch Function

As stated before Patch Name also serves as the **QJS** function name to be called while selecting the patch.
A patch will only be visible to the user if its corresponding function has already been defined in **QJS**.

For this reason, the tool auto-loads scripts first if not done atleast once. The function can be implemented as either a regular function or an arrow function.
A common syntax for the function is shown below.

```javascript
PatchName = function(name)
{
    <bunch of code>
	return true;
};

/// All the members below are optional.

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
```

As shown, a Patch Function has optional sub-functions for various purposes as described below:

- **validate**<br>
  Function to test whether this patch can be used with the loaded [Exe].<br> If it is defined & does not return true then the patch is not shown.
  
- **cleanup**<br>
  Function for performing additional cleanup when a patch is deselected, aside from what the tool already does. One use case is to shift some data to other related patches.
  
- **onSelected**<br>
  Gets invoked after a Patch is selected. Can be useful for some post-processing like creating logs.

- **onDeselected**<br>
  Gets invoked after a Patch is deselected. Redundant with **cleanup**, but it can be useful for some post-processing like creating logs.

All the functions get the Patch **name** as an argument. However, you can opt to not specify any arguments in the function definitions if you do not need the name.

A Patch is selected only when the Patch function **return**s or **throw**s ``true``. If ``false`` is obtained instead then the patch is deselected without any messages.

For the Patch function to report an error you need to **throw** an **Error** object like below. In all other cases, anything received from the function is reported as a Warning.

```javascript
throw Error("the message");
```

If anything else is **return**ed or **throw**n or the Function ends without **return**ing anything, then a Warning is reported.

### Usual steps in Patch Functions

- Find a reference address using either a known pattern or string using **Exe.Find\*** functions.
- Use the reference to find the actual code you want to modify which exists within a certain range of addresses from it.
- Extract some data extracted from the original area or reference addresses.
- Retrieve user's inputs with **Exe.GetUserInput** function.
- Now that every input ready, you use them to prep the code or string to replace with.
- If you are trying to insert a new code, then first allocate space with **Exe.FindSpace** function and then use one of the **Exe.Add\*** functions.
- If you are modifying an existing location, use one of the **Exe.Set\*** functions.
- **``Finally return true (This is mandatory)``**

Almost every patch function would have some combination of these steps. However, it is not mandatory (except for the last one).
For more details refer [Writing Scripts].

## Intro to Extensions

As explained in the [Home](Home) page, Extensions by definition extends the tool by adding features via **QJS** functions.
Similar to Patch selection, when you click an Extension, it's corresponding QJS function gets invoked.

When you define Extensions are specified patches, you need to provide its **name** along with some additional info i.e. **title, author, tooltip, icon** (all of which are optional).
These details are utilized while displaying the extension.

In the [Main GUI](Main-GUI) the extensions get added to the right-side drawer.

<img src = "../raw/base/Images/Wiki/Extns.png">

In the [Test Bench](Test-Bench) they are added to the list in **Extensions** tab.

<img src = "../raw/base/Images/Wiki/ExtnList.png">

A general use case for extensions is for querying and extracting data from [Exe](Exe-Object) in a specific format.

To this effect, the [TextFile] and [BinFile] classes are often used in Extensions.

## Defining Extensions

Extensions are defined in the YAML file named **'Extensions.yml'** file which has the following format
```yaml
- ExtName1:
    title : <Brief title to be displayed in the drawer>
    author : <Name of the author(s)>
    tooltip : <Proper description of the extension. While it can be longer than the title. Keep it of reasonable length.>
    icon : <Path to image serving as the icon. Relative paths will be wrt the repo folder.>

- ExtName2:
    title : <Brief title>
    author : <Author name(s)>
    tooltip : <Proper description of the extension.>
    icon : <Path to image serving as the icon.>

# etc.
```

All the keys are optional.

| Extension Member | Default value         |
| :--------------- | :-------------------- |
| **title**        | extension name itself |
| **author**       | 'Unknown'             |
| **tooltip**      | will be empty         |
| **icon**         | will be empty         |

## Extension Function

Extension Functions are just like any other QJS function. Unlike patch functions, no arguments are provided for extensions (primarily because you do not need them 99% of the time).

If the function **return**s or **throw**s ``true`` then nothing is displayed. If ``false`` is received instead, a Warning is shown.

In all other scenarios, the received value is displayed as an info message.

### Usual Steps in Extension Functions

- Find a reference address using either a known pattern or string using **Exe.Find\*** functions.
- Use the reference to find some additional code.
- Extract the needed data from the addresses found using one of the **Exe.Get\*** functions.
- Use Warp.LoadYaml to load a YAML file.
- Or Use [TextFile] or [BinFile] classes to load other kinds of input files.
- Process all the data retrieved into the format we want.
- Use [TextFile] or [BinFile] classes to create output file with the formatted data.
- **Finally return some message (if you don't want any popup just return true)**

Extension functions typically have some combinations of the above steps, but it is not mandatory to follow any of these.

Make sure to return something from the function, otherwise, it will report a success message saying 'undefined'. For more details refer [Writing Scripts].

[Patch Function]: #patch-function
[Exe Object]: Exe-Object
[TextFile]: TextFile
[BinFile]: BinFile
[Writing Scripts]: Script-Writing