# Full Color Customization

## Table of Contents

- [Overview](#overview)
- [Control Types](#control-types)
- [Available Controls](#available-controls)
	- [Common Ones](#common-ones)
	- [In Main GUI](#in-main-gui)
	- [In Script Window](#in-script-window)
	- [In Test Bench](#in-test-bench)
	- [In Patches Page](#in-patches-page)
	- [In Extensions Page](#in-extensions-page)
	- [In Testers Page](#in-testers-page)
	- [In Results Page](#in-results-page)
	- [In Dialogs](#in-dialogs)
	
## Overview
One prime example of individual control override is shown in [Colors](Style-File#colors) section for `actionFrame` which overrides the border to make it disappear.  
You can do similar level of customization for almost all the controls used in the UI. 

Before we list the controls, lets have a look at all the Control Types and what all customizations are available for each.

## Control Types

| Control Type  | Color Keys Available to customize |
| :------------ | :-------------------------------- |
| ActionDrawer  | <ul><li>`background`</li><li>`border`</li><li>`overlay` - Used behind the drawer for dimming</li></ul> |
| ActionItem    | <ul><li>`inactiveBG`</li><li>`hoveredBG`</li><li>`inactiveText`</li><li>`hoveredText`</li><li>`disabledText`</li><li>`tipBG` - Background for tooltip</li><li>`tipBorder` - Border for tooltip</li><li>`tipText` - Text color for tooltip</li></ul> |
| ChoiceButton  | <ul><li>`background`</li><li>`border`</li><li>`inactiveText`</li><li>`activeText` - Hovered or pressed</li><li>`scrollBG` - Background for scrollbar</li><li>`scrollHandle` - Scrollbar handle color</li></ul> |
| ContextMenu   | <ul><li>`background`</li><li>`border`</li><li>`overlay` - Used behind the menu for dimming</li></ul> |
| SplitArea     | <ul><li>`inactiveHandle`</li><li>`hoveredHandle`</li><li>`pressedHandle`</li></ul> |
| ScrollArea    | <ul><li>`background`</li><li>`border`</li><li>`titleText`</li></ul> |
| Scroller      | <ul><li>`scrollBG`</li><li>`scrollHandle`</li></ul> |
| TextEditor    | <ul><li>`inactiveText`</li><li>`activeText`</li><li>`selectedText`</li><li>`selectedBG` - Background for the selected text</li></ul> |
| IntField      | <ul><li>`inactiveBG`</li><li>`activeBG` - focused</li><li>`inactiveBorder`</li><li>`activeBorder`</li><li>`inactiveText`</li><li>`activeText`</li><li>`selectedBG`</li><li>`selectedText`</li><li>`disabledIndicator` - Used for the `+` and `-` on either side</li><li>`activeIndicator` - Used for the `+` and `-` on either side</li></ul> |
| StringField   | <ul><li>`background`</li><li>`inactiveBorder`</li><li>`activeBorder`</li><li>`inactiveText`</li><li>`activeText`</li><li>`placeholder` - The hint text color</li><li>`selectedBG`</li><li>`selectedText`</li><li>`titleText`</li><li>`cursor` - Text Cursor color</li></ul> |
| TextButton    | <ul><li>`inactiveBG`</li><li>`hoveredBG`</li><li>`pressedBG`</li><li>`inactiveBorder`</li><li>`hoveredBorder`</li><li>`pressedBorder`</li><li>`inactiveText`</li><li>`hoveredText`</li><li>`pressedText`</li><li>`tipBG` - Background for tooltip</li><li>`tipBorder` - Border for tooltip</li><li>`tipText` - Text color for tooltip</li></ul> |
| TextLabel     | <ul><li>`color`</li></ul> |
| TitledFrame   | <ul><li>`background`</li><li>`border`</li><li>`text`</li><li>`scrollBG` - Background for scrollbar when the frame wraps a list</li><li>`scrollHandle` - Scrollbar handle color</li></ul> |
| PatchDelegate | <ul><li>`background`</li><li>`selectedBG`</li><li>`text`</li><li>`selectedText`</li><li>`groupText` - Default color for Patch Group</li></ul> |
| ExtnDelegate  | <ul><li>`background`</li><li>`selectedBG`</li><li>`text`</li><li>`selectedText`</li></ul> |
| ExeDelegate   | <ul><li>`background`</li><li>`selectedBG`</li><li>`text`</li><li>`selectedText`</li></ul> |
| BaseDialog    | <ul><li>`background`</li><li>`border`</li><li>`overlay` - Used behind the dialog for dimming</li><li>`headerText`</li></ul> |
| MessageDialog | <ul><li>`background`</li><li>`border`</li><li>`overlay` - Used behind the dialog for dimming</li><li>`text`</li></ul> |
| AboutDialog   | <ul><li>`background`</li><li>`border`</li><li>`overlay` - Used behind the dialog for dimming</li><li>`text`</li><li>`headerText` - Used for the 'About' part</li><li>`titleText` - Used for the WARP version part</li><li>`linkText` - Used for the links</li></ul> |
| TabSet        | <ul><li>`background`</li><li>`line`</li></ul> |
| Tab           | <ul><li>`inactiveText`</li><li>`activeText`</li></ul> |
| BasePage      | <ul><li>`background`</li><li>`border`</li></ul> |

## Available Controls

Following are the complete list of controls available as of now, divided based on where they appear.

### Common ones

| Control Names      | Control Type | Description |
| -------------      | ------------ | ----------- |
| `actDrawer`        | ActionDrawer | Left side drawer with all the known menu items |
| `loadPatchScripts` | ActionItem | Used for loading all scripts from "Scripts/Patches" |
| `loadExtnScripts`  | ActionItem | Used for loading all scripts from "Scripts/Extensions" |
| `loadSuppScripts`  | ActionItem | Used for loading all scripts from "Scripts/Support" |
| `loadAllScripts`   | ActionItem | Used for loading all scripts from "Scripts/Support", "Scripts/Patches" & "Scripts/Extensions" |
| `loadChangedScripts` | TextButton | Used for loading all modified (since last time it was loaded) scripts |
| `refreshLanguages` | ActionItem | Used for refreshing the choices in `langOptions` button from "Languages" folder |
| `refreshStyles`    | ActionItem | Used for refreshing the choices in `styleOptions` button from "Styles" folder |
| `patchSortBase`    | ChoiceButton | Category selectors for sorting **Patch List** |
| `styleOptions` | ChoiceButton | Style selector |
| `langOptions`  | ChoiceButton | Language selector |
| `contextMenu`  | ContextMenu  | The Right Click Menu |
| `splitArea`    | SplitArea    | The area with the splitter used in [Results Tab] and [Script Window] |
| `outputView`   | ScrollArea<br> TextEditor | Combination of controls used for creating the **Output** view in [Results Tab] and [Script Window]|
| `scriptEditor` | ScrollArea<br> TextEditor | Combination of controls used for creating the **Script Editor** in [Results Tab] and [Script Window]|
| `hscroll`      | Scroller | Horizontal scrollbar  used in **TextEditor** (doesnt come visible often) |
| `vscroll`      | Scroller | Vertical scrollbar used in **TextEditor** |
| `filterEntry`  | StringField | Input fields used for Filtering **Patch List**, **Extension List** and **Exe List** |
| `selectRcmd`         | TextButton<br>ActionItem | Button/Menu item used for selecting all 'recommended' patches in the **Patch List** |
| `selectPrev`         | TextButton<br>ActionItem | Button/Menu item used for selecting all previously used patches in the **Patch List** |
| `clearOutput`        | TextButton | Used for cleaning up the **Output** view |
| `evalScript`         | TextButton | Used for evaluating the code written in **Script Editor** |
| `clearEditor`        | TextButton | Used for cleaning up the **Script Editor** |
| `sortLabel`      | TextLabel | Displays "Sort" or its translation if available |
| `byLabel`        | TextLabel | Displays "By" or its translation if available |
| `stylePrompt`    | TextLabel | Displays "Style :" or its equivalent from `texts` in Language file |
| `langPrompt`     | TextLabel | Displays "Language :" or its equivalent from `texts` in Language file |
| `patchFrame`     | TitledFrame | Wraps around the **Patch List** |
| `actionFrame`    | TitledFrame | Wraps around the **Quick Actions** |
| `fontSizePrompt` | TextLabel | Displays "Font Size" or its equivalent from `texts` in Language file |
| `patchDelegate`  | PatchDelegate | Used for displaying details of a Patch in **Patch List** |

### In Main GUI

| Control Names  | Control Type | Description |
| -------------  | ------------ | ----------- |
| `extnDrawer`   | ActionDrawer | Right side drawer with all the extensions |
| `showScriptWin`| ActionItem | Used for showing the [Script Window] |
| `loadExtns`    | ActionItem | Used for loading valid extensions from "Extensions.yml" file into `extnDrawer` |
| `srcEntry`     | StringField | **Source** exe input field |
| `tgtEntry`     | StringField | **Target** exe input field |
| `loadSrcExe`         | TextButton | Used for loading **Source** exe and filling the **Patch List** with valid patches |
| `applyPatches`       | TextButton | Used for applying all selected patches to generate the **Target** exe |

### In Test Bench

| Control Names  | Control Type | Description |
| -------------  | ------------ | ----------- |
| `runTest`            | TextButton | Used for running tests on tester exes using selected patches and/or extensions |
| `tabs`       | TabSet | Holds the tabs mentioned below |
| `patchTab`   | Tab | Displays "Patches" or it equivalent from `tabs` in language file |   
| `extnTab`    | Tab | Displays "Extensions" or it equivalent from `tabs` in language file |
| `exeTab`     | Tab | Displays "Testers" or it equivalent from `tabs` in language file |
| `resultTab`  | Tab | Displays "Results" or it equivalent from `tabs` in language file |
| `patchPage`  | BasePage | Displays "Patches" or it equivalent from `tabs` in language file |   
| `extnPage`   | BasePage | Displays "Extensions" or it equivalent from `tabs` in language file |
| `exePage`    | BasePage | Displays "Testers" or it equivalent from `tabs` in language file |
| `resultPage` | BasePage | Displays "Results" or it equivalent from `tabs` in language file |

### In Patches Page

| Control Names  | Control Type | Description |
| -------------  | ------------ | ----------- |
| `getPatches`         | TextButton | Used for filling up **Patch List** with all defined patches |
| `clearSelPatches`    | TextButton | Used for deselecting all patches in **Patch List** |
| `selVisiblePatches`  | TextButton | Used for selecting all visible patches (after filtering) in **Patch List** |

### In Extensions Page

| Control Names  | Control Type | Description |
| -------------  | ------------ | ----------- |
| `extnSortBase` | ChoiceButton | Category selectors for sorting **Extension List** |
| `getExtns`           | TextButton | Used for filling up **Extension List** with all defined extensions |
| `selVisibleExtns`    | TextButton | Used for selecting all visible extensions (after filtering) in **Extension List** |
| `clearSelExtns`      | TextButton | Used for deselecting all extensions in **Extension List** |
| `extnFrame`      | TitledFrame | Wraps around the **Extension List** |
| `extnDelegate`   | ExtnDelegate  | Used for displaying details of an Extension in **Extension List** |

### In Testers Page

| Control Names  | Control Type | Description |
| -------------  | ------------ | ----------- |
| `exeSortBase`  | ChoiceButton | Category selectors for sorting **Exe List** |
| `dirEntry`     | StringField | **Test Dir** input field |
| `getExes`            | TextButton | Used for filling up **Exe List** with all exe file names from the **Test Dir** |
| `clearSelExes`       | TextButton | Used for deselecting all exes in **Exe List** |
| `selVisibleExes`     | TextButton | Used for selecting all visible exes (after filtering) in **Exe List** |
| `exeFrame`       | TitledFrame | Wraps around the **Exe List** |
| `exeDelegate`    | ExeDelegate   | Used for displaying exe names in **Exe List** |

### In Results Page

| Control Names  | Control Type | Description |
| -------------  | ------------ | ----------- |
| `finder`       | StringField | Input field for finding pattens in **Output** view of [Results Tab] |

### In Dialogs

| Control Names  | Control Type | Description |
| -------------  | ------------ | ----------- |
| `assortDlg`      | BaseDialog | The **AssortedDialog** used for getting user input for most of the [DataType]s |
| `colorDlg`       | BaseDialog | The **ColorDialog** used for selecting colors |
| `fontDlg`        | BaseDialog | The **FontDialog** used for selecting font name/family |
| `fontSizeDlg`    | BaseDialog | The **FontSizeDialog** used for selecting a font size |
| `successBox`     | MessageDialog | Used for displaying success messages |
| `warnBox`        | MessageDialog | Used for displaying warning messages |
| `errBox`         | MessageDialog | Used for displaying error messages |
| `queryBox`       | MessageDialog | Used for displaying yes or no question |
| `aboutBox`       | AboutDialog | Used for displaying info about the tool |
| `fontSelector` | ChoiceButton | Font family selector in **FontSizeDialog** |
| `optionScroll` | Scroller | Vertical scrollbar used for **Options** in **AssortedDialog** |
| `fontScroll`   | Scroller | Vertical scrollbar used for **Font List** in **FontDialog** |
| `sizeField`    | IntField | Font size input field in **Script Editor**, **FontDialog** and **FontSizeDialog** |
| `numInput`     | IntField | User input field for integer [DataType]s in **AssortedDialog** |
| `alphaField`   | IntField | Alpha input field in **ColorDialog** |
| `redField`     | IntField | Red input field in **ColorDialog** |
| `greenField`   | IntField | Green input field in **ColorDialog** |
| `blueField`    | IntField | Blue input field in **ColorDialog** |
| `hueField`     | IntField | Hue input field in **ColorDialog** |
| `satField`     | IntField | Saturation input field in **ColorDialog** |
| `valField`     | IntField | Value input field in **ColorDialog** |
| `strInput`     | StringField | User input field for string [DataType]s in **AssortedDialog** |
| `demoText`     | StringField | Input field holding sample texts in **FontDialog** and **FontSizeDialog** |
| `acceptor`           | TextButton | Acceptor (OK) button used in all dialogs |
| `rejector`           | TextButton | Rejector (Cancel) button used in most of the dialogs |
| `uiPrompt`       | TextLabel | Displays various Prompts (or their translation if available) set with **`Exe.GetUserInput`** function |
| `defValuePrompt` | TextLabel | Displays **"Default Value"/"Default Color"** (or their translation if available) and the actual value set with **`Exe.GetUserInput`** function |
| `limitPrompt`    | TextLabel | Displays *"Limited to"* or its translation if available in **AssortedDialog** |
| `limitRange`     | TextLabel | Displays the limits specified with **`Exe.GetUserInput`** function in **AssortedDialog** |
| `selColorPrompt` | TextLabel | Displays "Selected Color" or its translation if available in **ColorDialog**|
| `alphaPrompt`    | TextLabel | Displays prompt for `alphaField` in **ColorDialog** |
| `redPrompt`      | TextLabel | Displays prompt for `redField` in **ColorDialog** |
| `greenPrompt`    | TextLabel | Displays prompt for `greenField` in **ColorDialog** |
| `bluePrompt`     | TextLabel | Displays prompt for `blueField` in **ColorDialog** |
| `huePrompt`      | TextLabel | Displays prompt for `hueField` in **ColorDialog** |
| `satPrompt`      | TextLabel | Displays prompt for `satField` in **ColorDialog** |
| `valPrompt`      | TextLabel | Displays prompt for `valField` in **ColorDialog** |
| `fontNamePrompt` | TextLabel | Displays "Font Name" or its equivalent from `texts` in Language file |
| `optionFrame`    | TitledFrame | Wraps around the **Options** in **AssortedDialog** for **D_List** [DataType] |
| `fontFrame`      | TitledFrame | Wraps around the **Font List** in **AssortedDialog** for **D_FontName** [DataType] |
| `demoFrame`      | TitledFrame | Wraps around the Font sample & associated controls in **FontDialog** and **FontSizeDialog** |

[DataType]: Inbuilt#datatype
[Main GUI]: Main-GUI
[Script Window]: Script-Window
[Results Tab]: Test-Bench#results