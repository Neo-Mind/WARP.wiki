# Script Window

This is an additional UI provided along with [Main GUI](Main-GUI) for interactively executing **QJS** code.

<br>

## Table of Contents
- [Overview]
- [Output]
- [Editor]
- [Header]
	- [Action drawer]

<br>
	
## Overview

There are 2 ways to make this window appear.

- Click **`Show Script Window`** from [Actions drawer](Main-GUI#actions-drawer).

- Press **`Alt+W`**.

Similarly you can close/hide the window in 3 ways.

- Click the close (**`X`**) button on the title bar.

- Press **`Alt+W`** again

- Press the **`Escape`** key 

<img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/ScriptWin/Interface.png"><br>

Aside from the header on top, the window has been divided into 2 resizable sections with a splitter in between.

<br>

## Output

- The top section handles the output messages from the **Evaluate** button as well as any messages coming from **console.\*** functions.

- All the messages from [Logging](Scripted-API#logging), [Debugging](Scripted-API#debugging-functions) & [Counter](Scripted-API#counter-functions) functions also gets reported here.

- To quickly access a specific line, please make use of the [Find](Find-Filter-Sort) bar below the frame.

- It has just 1 **Quick Action** associated with it for clearing the messages inside.

<br>

## Editor

- The bottom section is where you enter your **QJS** code to be evaluated.

- The font size can be adjusted to see better. By default it uses the **editSize** value under **font** section in the current [Style](Style-File#font-settings)

- It features 2 **Quick Actions** :

	- **`Evaluate`**
	  Click to evaluate the code present in the editor. Alternatively you can press `Ctrl+R` as well.
		
	- **`Clear`**
	  Cleans up the editor.

<br>

## Header

This is basically a stripped down version of the [Main GUI's header](Main-GUI#header).

It only contains the left side drawer and corresponding button along with the Build date & version display.

<br>

### Action drawer

The **Action drawer** is housed on the left side of the window just like in [Main GUI](Main-GUI#actions-drawer). 
To open it you can either:

- Click the ![actns](https://raw.githubusercontent.com/Neo-Mind/WARP/base/Images/actns_a.png) button OR

- Swipe rightwards from the left edge.

<img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/ScriptWin/Actn_Drawer.gif">

The only actions available are pertaining to loading of the scripts.

- **`Load from 'Patches'`**

  Load all QJS files provided in the **'Scripts/Patches'** folder.

- **`Load from 'Extensions'`**

  Load all QJS files provided in the **'Scripts/Extensions'** folder.

- **`Load from 'Support'`**

  Load all QJS files provided in the **'Scripts/Support'** folder.

- **`Load All Scripts`**

  Load all QJS files provided in the aforementioned 3 folders.

<br>

[**Return to top**](#table-of-contents)

<br>

## Further reading

- [Main GUI](Main-GUI)
- [Test Bench](Test-Bench)
