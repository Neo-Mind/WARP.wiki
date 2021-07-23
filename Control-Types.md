# Controls

## Table of contents
- [Introduction](#introduction)
- [Input fields](#input-fields)
	- [IntField](#intfield)
	- [FloatField](#floatfield)
	- [StringField](#stringfield)
	- [TextEditor](#texteditor)
- [Button types](#button-types)
	- [TextButton](#textbutton)
	- [ImageButton](#imagebutton)
	- [ImageToggler](#imagetoggler)
	- [ChoiceButton](#choicebutton)
- [Drawer](#drawer)
	- [ActionItem](#actionitem)
- [Display Types](#display-types)
	- [TitledFrame](#titledframe)
	- [TextLabel](#textlabel)
	- [Image](#image)
- [Dialogs](#dialogs)
	- [InputDialog]
	- [MessageBoxes](#messageboxes)
	- [SettingsDialog](#settingsdialog)
	- [AboutDialog](#aboutdialog)
- [TabSet](#tabset)
	- [TabHead](#tabhead)
	- [Page](#page)
- [ContextMenu](#contextmenu)
- [Delegates](#delegates)
	- [PatchDelegate](#patchdelegate)
	- [ExtnDelegate](#extndelegate)
	- [ExeDelegate](#exedelegate)
- [Misc types](#misc-types)
	- [Scroller](#scroller)
	- [ScrollArea](#scrollarea)
	- [SplitArea](#splitarea)
	- [Slider](#slider)

<br>

## Introduction

This page describes the various types of controls used in the [Main GUI] & [Test Bench] that are configurable in a [Style file](Style-File).

To modify the individual styles you would also need to know the [name of each control](Control-Names).

<br>

## Input Fields

As the name suggests, these are used for obtaining a input from the user **typed in via keyboard** OR **filled by an associated action**.

### <u>IntField</u>

This is used for accepting integer values. Currently only used by [Input Dialog]

<img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Controls/IntField.gif"><br>

It has the following color keys:

- `inactiveBG`
- `activeBG` (i.e. when focused)
- `inactiveBorder`
- `activeBorder`
- `inactiveText`
- `activeText`
- `selectedBG`
- `selectedText`
- `disabledIndicator` (Used for the `+` and `-` on either side)
- `activeIndicator` (Used for the `+` and `-` on either side)

### <u>FloatField</u>

This is used for accepting floating point values. Currently only used by [Input Dialog]

<img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Controls/FloatField.gif"><br>

It has the following color keys:

- `inactiveBG`
- `activeBG` (i.e. when focused)
- `inactiveBorder`
- `activeBorder`
- `inactiveText`
- `activeText`
- `selectedBG`
- `selectedText`
- `disabledIndicator` (Used for the `+` and `-` on either side)
- `activeIndicator` (Used for the `+` and `-` on either side)

### <u>StringField</u>

This is used for accepting single line texts. 

It appears either in a rounded box

<img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Controls/StringField1.gif"><br>

or with just a line underneath

<img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Controls/StringField2.gif"><br>

It has the following color keys:

- `background` (common BG for active & inactive states)
- `inactiveBorder`
- `activeBorder`
- `inactiveText`
- `activeText`
- `placeholder` (Color for the hint text)
- `selectedBG` (For character selection by mouse or keyboard)
- `selectedText` (For character selection by mouse or keyboard)
- `titleText` (Color for the optional title for the rounded box. Only certain cases have it like the [Source field in Main GUI](Main-GUI#inputoutput))
- `cursor` (Color for the text cursor)

### <u>TextEditor</u>

This is used for accepting multi line texts. 
At present only the **Output** and **Script Editor** sections in [Script Window] & [Results tab of Test Bench] make use of these.

<img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Controls/TextEditor.gif"><br>

It has the following color keys:

- `inactiveText`
- `activeText`
- `selectedText` (For character selection by mouse or keyboard)
- `selectedBG` (For character selection by mouse or keyboard)
- `cursor` (Color for the text cursor)

<br>

## Button Types

The buttons available are either simply clickable, switches between an ON/OFF state, or presents a dropdown list.

### <u>TextButton</u>

This is a simple push button containing a descriptive text and implementing a specific action upon clicking.

<img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Controls/TextButton.gif"><br>

It has the following color keys:

- `inactiveBG`
- `hoveredBG`
- `pressedBG`
- `inactiveBorder`
- `hoveredBorder`
- `pressedBorder`
- `inactiveText`
- `hoveredText`
- `pressedText`
- `tipBG` (Background for tooltip)
- `tipBorder` (Border for tooltip)
- `tipText` (Text color for tooltip)

### <u>ImageButton</u>

Functionally an ImageButton is identical to a [TextButton](#textbutton). The only difference is in how it looks and that it has no tooltip.

<img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Controls/ImageButton.gif"><br>

Since it relies on images alone, it has no color keys. 

Instead it has the following path keys for getting the image filenames:

- `inactive`
- `active` (Common for hovered and pressed states of the button)

### <u>ImageToggler</u>

This is a simple check button (i.e. it has 2 states which change when clicked).

<img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Controls/ImageToggler.gif"><br>

Since it relies on images alone, it has no color keys. Instead it has the following path keys for getting the image filenames:

- `on`
- `off`

### <u>ChoiceButton</u>

This button shows you a ***dropdown*** or ***pickup*** menu from which you can select the value desired.

Drop down form 

<img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Controls/DropDown.gif"><br>

Pick up form 

<img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Controls/PickUp.gif"><br>

It has the following color keys:

- `background`
- `border`
- `inactiveText`
- `activeText` (Hovered or pressed)
- `scrollBG` - (Background for scrollbar)
- `scrollHandle` - (Scrollbar handle color)|

<br>

## Drawer

Just like the drawer of a cupboard, this control is kept hidden on the sides of the Window and pulled out when necessary.

It houses a bunch of [ActionItems](#actionitem) inside.

There are 2 drawers in [Main GUI] (on left and right) and 1 drawer each in [Test Bench] as well as [Script Window] (both on left) respectively.

<img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Main/Actn_Drawer.gif"><br>

It has the following color keys:

- `background`
- `border`
- `overlay` (Used behind the drawer for dimming)

### <u>ActionItem</u>

A drawer is composed of these controls inside. Each of them have a specific associated action (hence the name).

It has the following color keys:

- `inactiveBG`
- `hoveredBG`
- `inactiveText`
- `hoveredText`
- `disabledText`
- `tipBG` (Background for tooltip)
- `tipBorder` (Border for tooltip)
- `tipText` (Text color for tooltip)

<br>

## Display types

These controls are simply used for displaying some form of information.

### <u>TitledFrame</u>

As the name suggests this is a frame (essentially a wrapper displayed as a rounded box) containing a title used to house a group of controls.

You will see almost all of the lists being wrapped inside a **TitledFrame**.

<img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Controls/TitledFrame.png"><br>

It has the following color keys:

- `background`
- `border`
- `text`
- `scrollBG` (Background for scrollbar when the frame wraps a list)
- `scrollHandle` (Scrollbar handle color)

### <u>TextLabel</u>

Just a label showing some information (usually used as a prompt).

<img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Controls/TextLabel.png"><br>

It has just 1 color key which is literally `color`.

### <u>Image</u>

The name is pretty much self-explanatory. 
For e.g. the search icon next to the [Filter & Sort](Find-Filter-Sort) controls in [Main GUI].

<img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Controls/Image.png"><br>

These don't have any color keys but they do usually have a `indicator` path for the **'image'** being displayed.

<br>

## Dialogs

Now on to the dialogs (the extra windows that pop up within the primary window)

### <u>[InputDialog](Input-Dialog)</u>
<br>

### <u>MessageBoxes</u>

Just like the name says these are simple pop-ups that either shows the user a certain `error/warning/success/general information` OR post a `Yes/No` query.

Naturally there are 4 types of MessageBoxes that show up in WARP.

- For Error

  <img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Controls/Error.png"><br>

- For Warning

  <img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Controls/Warning.png"><br>

- For Success & General Info

  <img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Controls/Success.png"><br>

  <img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Controls/Info.png"><br>

- For Query

  <img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Controls/Query.png"><br>

All of them have the following color keys:

- `background`
- `border`
- `overlay` (Used behind the dialog for dimming)
- `text`

and the path key `msgHeader` for the icon being displayed on top.

### <u>SettingsDialog</u>

A settings dialog is used to check/uncheck various options and additionally save the resolutions of the various UI.

All the settings dialogs have the name `settingsBox`. 

<img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Main/Settings.png"><br>

It has the following color keys:

- `background`
- `border`
- `overlay` (Used behind the dialog for dimming)
- `text`
- `headerText` (Seperate color for the 'Settings' header)

### <u>AboutDialog</u>

This dialog simply display some information about the tool itself.

<img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Main/About.png"><br>

It has the following color keys:

- `background`
- `border`
- `overlay` (Used behind the dialog for dimming)
- `text`
- `headerText` (Seperate color for the 'About' header)
- `titleText` (Seperate color for the 'WARP version' title)
- `linkText` (Seperate color for the links)

<br>

## TabSet

This is used only in the [Test Bench]. The 4 tabs are grouped into a **TabSet** named `tabs`.

<img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/TestBench/Tabs.gif"><br>

It has 2 color keys:

- `background`
- `line` (Color of the line placed under the active tabhead)

Each part of a TabSet has 2 parts i.e. the [TabHead](#tabhead) and the [Page](#page) attached to it.

### <u>TabHead</u>

The tab head is basically the top part of each tab that displays the name of the tab i.e. `Patches`, `Extensions`, `Testers` and `Results`

It has 2 color keys:

- `inactiveText`
- `activeText`

### <u>Page</u>
This is the body of each tab coming under the tab head. 

It has 2 color keys:

- `background`
- `border`

>**Remember to keep a distinguishing color from the global background otherwise it will be difficult to identify the page**

<br>

## ContextMenu

This is the pop-up menu which appears when you right click on one of the [Input fields](#input-fields).

It has all the text based actions like **Cut, Copy, Paste etc.**. 

<img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Controls/ContextMenu.gif"><br>

It has the following color keys:

- `background`
- `border`
- `overlay` (Used behind the menu for dimming)

There is only 1 context menu which gets used across the entire tool and it is named `contextMenu`.

<br>

## Delegates

These are the custom controls used in the [Patch List](Main-GUI#patch-list) as well as the 3 lists in [Test Bench]

### <u>PatchDelegate</u>

Uses all the details of a patch to display a 'selectable entity' in the patch list. Refer [Writing Patches](Writing-Patches) for more details.

<img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Controls/PatchDelegate.gif"><br>

It has the following color keys:

- `background`
- `selectedBG`
- `text`
- `selectedText`
- `groupText`(Default color for the patch group)

### <u>ExtnDelegate</u>

This is only available in the [Extensions](Test-Bench#extensions) tab.

It uses all the details of an extension to display a 'selectable entity' in the extension list. Refer [Writing Extensions](Writing-Extns) for more details.

<img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Controls/ExtnDelegate.gif"><br>

It has the following color keys:

- `background`
- `selectedBG`
- `text`
- `selectedText`

### <u>ExeDelegate</u>

This is only available in the [Testers](Test-Bench#testers) tab.
It displays an exe's filename as a 'selectable entity' in the exe list.

<img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Controls/ExeDelegate.gif"><br>

It has the following color keys:

- `background`
- `selectedBG`
- `text`
- `selectedText`

<br>

## Misc types

### <u>Scroller</u>

This is the automatic scrollbar that pops up when you try to scroll through a list (either by rolling the mouse wheel OR literally dragging the list up/down).

It is not restricted to a list however, as any control that can be scrolled can use this.

<img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Controls/Scroller.gif"><br>

It has the following color keys:

- `scrollBG`
- `scrollHandle`

The keys have the `scroll` prefix just to avoid conflict, since the name of a [Scroller](#scroller) is often shared with it's parent control.

### <u>ScrollArea</u>

A wrapper over other controls enabling the use of a [Scroller](#scroller).

At present only used for wrapping [TextEditor](#texteditor) controls.

<img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Controls/ScrollArea.gif"><br>

It has the following color keys:

- `background`
- `border`
- `titleText`

### <u>SplitArea</u>

This is used to split the available area between 2 or more controls vertically. It provides a handle in between the controls for adjusting their sizes.

Currently, it is only used in [Script Window] & [Results tab of Test Bench].

<img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Controls/ScrollArea.gif"><br>

It has the following color keys:

- `inactiveHandle`
- `hoveredHandle`
- `pressedHandle`

### <u>Slider</u>

A vertical slider to select value from 0 to the maximum. Currently only used in [Input dialog] for [D_Color](Inbuilt-API#datatype) types.

<img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Controls/Slider.gif"><br>

It has the following color keys:

- `handleBG`
- `handleBorder`

<br>

[**Return to top**](#table-of-contents)

<br>

## Further reading
- [Control Names](Control-Names)
- [Writing Style files](Style-File)

[Main GUI]: Main-GUI
[Test Bench]: Test-Bench
[Script Window]: Script-Window
[InputDialog]: Input-Dialog
[Results tab of Test Bench]: Test-Bench#results
