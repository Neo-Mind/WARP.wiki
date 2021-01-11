# Control Names

## Table of Contents
- [Overview](#overview)
- [Sections](#sections)
	- [Header](#header)
	- [Footer](#footer)
	- [Sort , Filter & Find](#sort--filter--find)
	- [Inputs](#inputs)
	- [Quick Actions](#quick-actions)
	- [Lists](#lists)
	- [Menu Items](#menu-items)
	- [Tabs & Pages](#tabs--pages)
	- [Script & Output](#script--output)
	- [Dialogs](#dialogs)

- [Snapshots]
	- [Main GUI]
	- [Patches Page]
	- [Extensions Page]
	- [Testers Page]
	- [Results Page]
	- [Script Window]
	- [Action Drawer]
	- [ColorDialog]
	- [FontDialog]
	- [FontSizeDialog]
	- [AssortedDialog]

## Overview

All the controls listed below have been denoted in the [Snapshots]. You can refer to [Control Types](Control-Types) for the list of types available.

## Sections 

### Header

| No. | Name           | Type       | Reference     | Description |
| :-- | :------------- | :--------- | :-----------  | :---------- |
| 1a  | `actDrawer`    | ImageButton & ActionDrawer | [Main GUI]<br> [Test Bench] | Shared name for the button launching the left drawer & the drawer itself |
| 1b  | `loadDate`     | TextLabel  | [Main GUI]    | Displays `"Loaded Date"` or its equivalent from `texts` in Language file. Color cannot be customized seperately. |
| 1c  | `selCount`     | TextLabel  | [Main GUI]<br> [Test Bench] | Displays `"Selected Patches"` or its equivalent from `texts` in Language file. Color cannot be customized seperately. |
| 1d  | `extnDrawer`   | ImageButton & ActionDrawer | [Main GUI]   | Shared name for the button launching the right drawer & the drawer itself |
| 1e  | `extnSelCount` | TextLabel  | [Test Bench]  | Displays `"Selected Extensions"` or its equivalent from `texts` in Language file. Color cannot be customized seperately. |
| 1f  | `exeSelCount`  | TextLabel  | [Test Bench]  | Displays `"Selected Exes"` or its equivalent from `texts` in Language file. Color cannot be customized seperately. |

### Footer

| No. | Name           | Type         | Reference                   | Description |
| :-- | :------------- | :----------- | :-------------------------- | :---------- |
| 2a  | `stylePrompt`  | TextLabel    | [Main GUI]<br> [Test Bench] | Displays `"Style :"` or its equivalent from `texts` in Language file |
| 2b  | `styleOptions` | ChoiceButton | [Main GUI]<br> [Test Bench] | Style selector |
| 2c  | `discordBtn`   | ImageButton  | [Main GUI]<br> [Test Bench] | Invite for WARP's Discord server|
| 2d  | `githubBtn`    | ImageButton  | [Main GUI]<br> [Test Bench] | Launches WARP's GitHub page |
| 2e  | `infoBtn`      | ImageButton  | [Main GUI]<br> [Test Bench] | Pops up the **About Dialog** |
| 2f  | `langPrompt`   | TextLabel    | [Main GUI]<br> [Test Bench] | Displays `"Language :"` or its equivalent from `texts` in Language file |
| 2g  | `langOptions`  | ChoiceButton | [Main GUI]<br> [Test Bench] | Language selector |

### Sort , Filter & Find

| No. | Name           | Type         | Reference      | Description |
| :-- | :------------- | :----------- | :------------- | :---------- |
| 3a  | `search`       | Image        | [Main GUI]<br> [Patches Page]<br> [Extensions Page]<br> [Testers Page] | The magnifier image used for **`filterEntry`** |
| 3b  | `filterEntry`  | StringField  | [Main GUI]<br> [Patches Page]<br> [Extensions Page]<br> [Testers Page] | Input fields used for Filtering for **Patch, Extension and Exe Lists** |
| 3c  | `sortLabel`    | TextLabel    | [Main GUI]<br> [Patches Page]<br> [Extensions Page]<br> [Testers Page] | Displays `"Sort"` or its translation if available |
| 3d  | `sort`         | ImageToggler | [Main GUI]<br> [Patches Page]<br> [Extensions Page]<br> [Testers Page] | Toggler for setting the sort order i.e (A->Z) or Z->A) |
| 3e  | `byLabel`      | TextLabel    | [Main GUI]<br> [Patches Page]<br> [Extensions Page]<br> [Testers Page] | Displays `"By"` or its translation if available |
| 3f  | `sortCategory` | ChoiceButton | [Main GUI]<br> [Patches Page]<br> [Extensions Page]<br> [Testers Page] | Category selectors for sorting **Patch, Extension and Exe Lists** |
| 3g  | `finderPrompt` | TextLabel    | [Results Page] | Displays `"Find"`  or its equivalent from `texts` in language file |
| 3h  | `finder`       | StringField  | [Results Page] | Input field for finding patterns in **Output** view | 
| 3i  | `prevBtn`      | ImageButton  | [Results Page] | Move cursor to previous match. Also works with `Up arrow` key |
| 3j  | `nextBtn`      | ImageButton  | [Results Page] | Move cursor to next match. Also works with `Down arrow` key |

### Inputs

| No. | Name           | Type         | Reference       | Description |
| :-- | :------------- | :----------- | :-------------- | :---------- |
| 4a  | `srcEntry`     | StringField  | [Main GUI]      | **Source** exe input field |
| 4b  | `tgtEntry`     | StringField  | [Main GUI]      | **Target** exe input field |
| 4c  | `clearBtn`     | ImageButton  | All StringField | Cleans up an associated string field |
| 4d  | `browseBtn`    | ImageButton  | [Main GUI]<br> [Testers Page] | Browse files/folders for **`srcEntry`, `tgtEntry`, `dirEntry` and `strInput`** |
| 4e  | `dirEntry`     | StringField  | [Testers Page]  | **Test Dir** input field |

### Quick Actions

| No. | Name                 | Type        | Reference         | Description |
| :-- | :------------------- | :---------- | :---------------- | :---------- |
| 5   | `actionFrame`        | TitledFrame | [Main GUI]<br> [Patches Page]<br> [Extensions Page]<br> [Testers Page]<br> [Results Page]<br> [Script Window] | Wraps around the **Quick Actions** |
| 5a  | `loadSrcExe`         | TextButton  | [Main GUI]        | Loads the **Source** exe and filling the **Patch List** with valid patches |
| 5b  | `selectRcmd`         | <ul><li>TextButton</li><li>ActionItem</li></ul> | [Main GUI]<br> [Test Bench] | Button/Menu item which selects all 'recommended' patches in the **Patch List** |
| 5c  | `selectPrev`         | <ul><li>TextButton</li><li>ActionItem</li></ul> | [Main GUI]<br> [Test Bench] | Button/Menu item which selects all previously used patches in the **Patch List** |
| 5d  | `applyPatches`       | TextButton  | [Main GUI]        | Applies all selected patches to generate the **Target** exe |
| 5e  | `loadChangedScripts` | TextButton  | [Main GUI]<br> [Patches Page]<br> [Extensions Page]<br> [Testers Page]<br> [Results Page] | Loads all modified (since last time it was loaded) scripts |
| 5f  | `runTest`            | TextButton  | [Patches Page]<br> [Extensions Page]<br> [Testers Page]<br> [Results Page] | Used for running tests on tester exes using selected patches and/or extensions |
| 5g  | `getPatches`         | TextButton  | [Patches Page]    | Used for filling up **Patch List** with all defined patches |
| 5h  | `clearSelPatches`    | TextButton  | [Patches Page]    | Used for deselecting all patches in **Patch List** |
| 5i  | `selVisiblePatches`  | TextButton  | [Patches Page]    | Used for selecting all visible patches (after filtering) in **Patch List** |
| 5j  | `getExtns`           | TextButton  | [Extensions Page] | Used for filling up **Extension List** with all defined extensions |
| 5k  | `clearSelExtns`      | TextButton  | [Extensions Page] | Used for deselecting all extensions in **Extension List** |
| 5l  | `selVisibleExtns`    | TextButton  | [Extensions Page] | Used for selecting all visible extensions (after filtering) in **Extension List** |
| 5m  | `getExes`            | TextButton  | [Testers Page]    | Used for filling up **Exe List** with all exe file names from the **Test Dir** |
| 5n  | `clearSelExes`       | TextButton  | [Testers Page]    | Used for deselecting all exes in **Exe List** |
| 5p  | `selVisibleExes`     | TextButton  | [Testers Page]    | Used for selecting all visible exes (after filtering) in **Exe List** |
| 5q  | `clearOutput`        | TextButton  | [Results Page]<br> [Script Window] | Cleans up the **Output** view | 
| 5r  | `evalScript`         | TextButton  | [Results Page]<br> [Script Window] | Evaluates the code written in **Script Editor** |
| 5s  | `clearEditor`        | TextButton  | [Results Page]<br> [Script Window] | Cleans up the **Script Editor** |

### Lists

| No. | Name            | Type          | Reference         | Description |
| :-- | :-------------- | :------------ |:--------------    | :---------- |
| 3a  | `patchFrame`    | TitledFrame   | [Patches Page]    | Wraps the **Patch List** |
| 3b  | `extnFrame`     | TitledFrame   | [Extensions Page] | Wraps the **Extension List** |
| 3c  | `exeFrame`      | TitledFrame   | [Testers Page]    | Wraps the **Exe List** |
| 3d  | `fontFrame`     | TitledFrame   | [AssortedDialog]  | Wraps the **Font List** in [AssortedDialog] for [D_FontName](Inbuilt-API#datatype) |
| 3e  | `fontScroll`    | Scroller      | [FontDialog]      | Vertical scrollbar used for **Font List** |
| 3f  | `optionFrame`   | TitledFrame   | [AssortedDialog]  | Wraps the **Options** in [AssortedDialog] for [D_List](Inbuilt-API#datatype) |
| 3g  | `optionScroll`  | Scroller      | [AssortedDialog]  | Vertical scrollbar used for **Options** |
| 3h  | `patchDelegate` | PatchDelegate | [Main GUI]<br> [Patches Page] | Used for displaying details of a Patch in **Patch List** |
| 3i  | `extnDelegate`  | ExtnDelegate  | [Extensions Page] | Used for displaying details of an Extension in **Extension List** |
| 3j  | `exeDelegate`   | ExeDelegate   | [Testers Page]    | Used for displaying exe names in **Exe List** |

### Menu Items

All the following are part of the [Action Drawer].

| No. | Name               | Type       | Description |
| :-- | :----------------- | :--------- | :---------- |
| 7a  | `loadPatchScripts` | ActionItem | Loads all scripts from `'Scripts/Patches'` |
| 7b  | `loadExtnScripts`  | ActionItem | Loads all scripts from `'Scripts/Extensions'` |
| 7c  | `loadSuppScripts`  | ActionItem | Loads all scripts from `'Scripts/Support'` |
| 7d  | `loadAllScripts`   | ActionItem | Loads all scripts from `'Scripts/Support'`, `'Scripts/Patches'` and `'Scripts/Extensions'` |
| 7e  | `showScriptWin`    | ActionItem | Pops up the [Script Window] |
| 7f  | `refreshLanguages` | ActionItem | Refreshes the choices in `langOptions` button from `'Languages'` folder |
| 7g  | `refreshStyles`    | ActionItem | Refreshes the choices in `styleOptions` button from `'Styles'` folder |
| 7h  | `loadExtns`        | ActionItem | Loads valid extensions from `'Extensions.yml'` file into `extnDrawer` |
| 7i  | `loadSession`      | ActionItem | Loads a session **YAML** file |
| 7j  | `saveSession`      | ActionItem | Saves all patch selections & inputs to session **YAML** file |

### Tabs & Pages

All the following are part of the [Test Bench].

| No. | Name         | Type     | Description |
| :-- | :----------- | :------- | :---------- |
| 8   | `tabs`       | TabSet   | Holds the tabs mentioned below |
| 8a  | `patchTab`   | Tab      | Displays `"Patches"` or its equivalent from `tabs` in language file |   
| 8b  | `extnTab`    | Tab      | Displays `"Extensions"` or its equivalent from `tabs` in language file |
| 8c  | `exeTab`     | Tab      | Displays `"Testers"` or its equivalent from `tabs` in language file |
| 8d  | `resultTab`  | Tab      | Displays `"Results"` or its equivalent from `tabs` in language file |
| 8e  | `patchPage`  | BasePage | Wraps the `patchFrame`, associated **Sort + Filter** controls & **Quick Actions**|
| 8f  | `extnPage`   | BasePage | Wraps the `extnFrame`, associated **Sort + Filter** controls & **Quick Actions** |
| 8g  | `exePage`    | BasePage | Wraps the `exeFrame`, associated **Sort + Filter** controls & **Quick Actions** |
| 8h  | `resultPage` | BasePage | Wraps the `splitArea` inside |

### Script & Output

All the following are part of the [Results Page] & [Script Window].

| No. | Name             | Type       | Description |
| :-- | :-------------   | :--------- | :---------- |
| 9   | `splitArea`      | SplitArea  | Area covering the below controls |
| 9a  | `outputView`     | ScrollArea & TextEditor | Combination of controls used for creating the **Output** view|
| 9b  | `scriptEditor`   | ScrollArea & TextEditor | Combination of controls used for creating the **Script Editor**|
| 9d  | `fontSizePrompt` | TextLabel  | Displays `"Font Size :"` or its equivalent from `texts` in Language file |
| 9e  | `sizeField`      | IntField   | Font size input field in **Script Editor**, [FontDialog] and [FontSizeDialog] |

### Dialogs

| No. | Name             | Type          | Description |
| :-- | :--------------- | :------------ | :---------- |
| 10a | `assortDlg`      | BaseDialog    | [AssortedDialog] used for getting user input for most of the [DataType]s |
| 10b | `colorDlg`       | BaseDialog    | [ColorDialog] used for selecting colors |
| 10c | `fontDlg`        | BaseDialog    | [FontDialog] used for selecting font name/family |
| 10d | `fontSizeDlg`    | BaseDialog    | [FontSizeDialog] used for selecting a font size |
| 10e | `successBox`     | MessageDialog | Used for displaying success messages |
| 10f | `warnBox`        | MessageDialog | Used for displaying warning messages |
| 10g | `errBox`         | MessageDialog | Used for displaying error messages |
| 10h | `queryBox`       | MessageDialog | Used for displaying yes or no question |
| 10i | `aboutBox`       | AboutDialog   | Used for displaying info about the tool |
| 11a | `uiPrompt`       | TextLabel     | Displays various Prompts (or their translation if available) set with **`Exe.GetUserInput`** function |
| 11b | `defValuePrompt` | TextLabel     | Displays `"Default Value"` / `"Default Color"` (or their translation if available) and the actual value set with **`Exe.GetUserInput`** function |
| 11c | `selColorPrompt` | TextLabel     | Displays `"Selected Color"` or its translation if available in [ColorDialog] |
| 11d | `alphaPrompt`    | TextLabel     | Displays prompt for `alphaField` in [ColorDialog] |
| 11e | `alphaField`     | IntField      | Alpha input field in [ColorDialog] |
| 11f | `redPrompt`      | TextLabel     | Displays prompt for `redField` in [ColorDialog] |
| 11g | `redField`       | IntField      | Red input field in [ColorDialog] |
| 11h | `greenPrompt`    | TextLabel     | Displays prompt for `greenField` in [ColorDialog] |
| 11i | `greenField`     | IntField      | Green input field in [ColorDialog] |
| 11j | `bluePrompt`     | TextLabel     | Displays prompt for `blueField` in [ColorDialog] |
| 11k | `blueField`      | IntField      | Blue input field in [ColorDialog] |
| 11l | `huePrompt`      | TextLabel     | Displays prompt for `hueField` in [ColorDialog] |
| 11m | `hueField`       | IntField      | Hue input field in [ColorDialog] |
| 11n | `satPrompt`      | TextLabel     | Displays prompt for `satField` in [ColorDialog] |
| 11p | `satField`       | IntField      | Saturation input field in [ColorDialog] |
| 11q | `valPrompt`      | TextLabel     | Displays prompt for `valField` in [ColorDialog] |
| 11r | `valField`       | IntField      | Value input field in [ColorDialog] |
| 12a | `demoFrame`      | TitledFrame   | Wraps the Font sample & associated controls in [FontDialog] and [FontSizeDialog] |
| 12b | `demoText`       | StringField   | Input field holding sample texts in [FontDialog] and [FontSizeDialog] |
| 12c | `boldBtn`        | ImageToggler  | Sets up sample text to use bold font or not in [FontDialog] and [FontSizeDialog] |
| 12d | `italicBtn`      | ImageToggler  | Sets up sample text to use italic font or not in [FontDialog] and [FontSizeDialog] |
| 12e | `fontNamePrompt` | TextLabel     | Displays `"Font Name"` or its equivalent from `texts` in Language file |
| 12f | `fontSelector`   | ChoiceButton  | Font family selector in [FontSizeDialog] |
| 14a | `limitPrompt`    | TextLabel     | Displays `"Limited to"` or its translation if available in [AssortedDialog] along with the limits itself |
| 14b | `numInput`       | IntField      | User input field for integer [DataType]s in [AssortedDialog] |
| 14c | `strInput`       | StringField   | User input field for string [DataType]s in [AssortedDialog] |
| 15a | `acceptor`       | TextButton    | Acceptor (OK) button used in all dialogs |
| 15b | `rejector`       | TextButton    | Rejector (Cancel) button used in most of the dialogs |

### Common ones

| Name           | Type        | Description |
| :------------- | :---------- | :---------- |
| `contextMenu`  | ContextMenu | The Right Click Menu |
| `hscroll`      | Scroller    | Horizontal scrollbar used in **TextEditor** (doesnt come visible often) |
| `vscroll`      | Scroller    | Vertical scrollbar used in **TextEditor** |

## Snapshots

### Main GUI
<img src = "../raw/base/Images/Wiki/Controls_Main_GUI.png">

### Patches Page
<img src = "../raw/base/Images/Wiki/Controls_Patches_Page.png">

### Extensions Page
<img src = "../raw/base/Images/Wiki/Controls_Extensions_Page.png">

### Testers Page
<img src = "../raw/base/Images/Wiki/Controls_Testers_Page.png">

### Results Page
<img src = "../raw/base/Images/Wiki/Controls_Results_Page.png">

### Script Window
<img src = "../raw/base/Images/Wiki/Controls_Script_Window.png">

### Action Drawer
<img src = "../raw/base/Images/Wiki/Controls_Actn_Drawer.png">

### ColorDialog
<img src = "../raw/base/Images/Wiki/Controls_ColorDialog.png">

### FontDialog
<img src = "../raw/base/Images/Wiki/Controls_FontDialog.png">

### FontSizeDialog
<img src = "../raw/base/Images/Wiki/Controls_FontSizeDialog.png">

### AssortedDialog

For Integer [DataType]:
<img src = "../raw/base/Images/Wiki/Controls_AssortedDialog_Int.png">

For String [DataType]:
<img src = "../raw/base/Images/Wiki/Controls_AssortedDialog_Text.png">

For selection from [D_List](Inbuilt-API#datatype):
<img src = "../raw/base/Images/Wiki/Controls_AssortedDialog_List.png">


[Snapshots]: #snapshots
[DataType]: Inbuilt-API#datatype
[Main GUI]: #main-gui
[Test Bench]: #patches-page
[Patches Page]: #patches-page
[Extensions Page]: #extensions-page
[Testers Page]: #testers-page
[Results Page]: #results-page
[Script Window]: #script-window
[Action Drawer]: #action-drawer
[ColorDialog]: #colordialog
[FontDialog]: #fontdialog
[FontSizeDialog]: #fontsizedialog
[AssortedDialog]: #assorteddialog