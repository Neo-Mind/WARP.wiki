# Full Color Customization

## Table of Contents

- [Overview](#overview)
- [Control Types](#control-types)
- [Available Controls](#available-controls)

## Overview
One prime example of individual control override is shown in [Colors](Style-File#colors) section for `actionFrame` which overrides the border to make it disappear.  
You can do similar level of customization for almost all the controls used in the UI. 

Before we list the controls, lets have a look at all the Control Types and what all customizations are available for each.

## Control Types

| Control Type  | Color Keys Available to customize |
| ------------- | --------------------------------- |
| ActionDrawer  | `background`<br> `border`<br> `overlay` - Used behind the drawer for dimming |
| ActionItem    | `inactiveBG`<br> `hoveredBG`<br> `inactiveText`<br> `hoveredText`<br> `disabledText`<br> `tipBG` - Background for tooltip<br> `tipBorder` - Border for tooltip<br> `tipText` - Text color for tooltip |
| ChoiceButton  | `background`<br> `border`<br> `inactiveText`<br> `activeText` - Hovered or pressed<br> `scrollBG` - Background for scrollbar<br> `scrollHandle` - Scrollbar handle color |
| ContextMenu   | `background`<br> `border`<br> `overlay` - Used behind the menu for dimming |
| SplitArea     | `inactiveHandle`<br> `hoveredHandle`<br> `pressedHandle` |
| ScrollArea    | `background`<br> `border`<br> `titleText` |
| Scroller      | `scrollBG`<br> `scrollHandle` |
| TextEditor    | `inactiveText`<br> `activeText`<br> `selectedText`<br> `selectedBG` - Background for the selected text |
| IntField      | `inactiveBG`<br> `activeBG` - focused<br> `inactiveBorder`<br> `activeBorder`<br> `inactiveText`<br> `activeText`<br> `selectedBG`<br> `selectedText`<br> `disabledIndicator` - Used for the `+` and `-` on either side<br> `activeIndicator` - Used for the `+` and `-` on either side |
| StringField   | `background`<br> `inactiveBorder`<br> `activeBorder`<br> `inactiveText`<br> `activeText`<br> `placeholder` - The hint text color<br> `selectedBG`<br> `selectedText`<br> `titleText`<br> `cursor` - Text Cursor color |
| TextButton    | `inactiveBG`<br> `hoveredBG`<br> `pressedBG`<br> `inactiveBorder`<br> `hoveredBorder`<br> `pressedBorder`<br> `inactiveText`<br> `hoveredText`<br> `pressedText`<br> `tipBG` - Background for tooltip<br> `tipBorder` - Border for tooltip<br> `tipText` - Text color for tooltip |
| TextLabel     | `color` |
| TitledFrame   | `background`<br> `border`<br> `text`<br> `scrollBG` - Background for scrollbar when the frame wraps a list<br> `scrollHandle` - Scrollbar handle color |
| PatchDelegate | `background`<br> `selectedBG`<br> `text`<br> `selectedText`<br> `groupText` - Default color for Patch Group |
| ExtnDelegate  | `background`<br> `selectedBG`<br> `text`<br> `selectedText` |
| ExeDelegate   | `background`<br> `selectedBG`<br> `text`<br> `selectedText` |
| BaseDialog    | `background`<br> `border`<br> `overlay` - Used behind the dialog for dimming<br> `headerText` |
| MessageDialog | `background`<br> `border`<br> `overlay` - Used behind the dialog for dimming<br> `text` |
| AboutDialog   | `background`<br> `border`<br> `overlay` - Used behind the dialog for dimming<br> `text`<br> `headerText` - Used for the 'About' part<br> `titleText` - Used for the WARP version part<br> `linkText` - Used for the links |
| TabSet        | `background`<br> `line` |
| Tab           | `inactiveText`<br> `activeText` |
| BasePage      | `background`<br> `border` |

## Available Controls

Following are the complete list of controls available as of now.

| Control Names  | Control Type | Description |
| -------------  | ------------ | ----------- |
| `actDrawer`    | ActionDrawer | Left side drawer with all the known menu items |
| `extnDrawer`   | ActionDrawer | Right side drawer with all the extensions |
| `loadPatchScripts` | ActionItem | Used for loading all scripts from "Scripts/Patches" |
| `loadExtnScripts`  | ActionItem | Used for loading all scripts from "Scripts/Extensions" |
| `loadSuppScripts`  | ActionItem | Used for loading all scripts from "Scripts/Support" |
| `loadAllScripts`   | ActionItem | Used for loading all scripts from "Scripts/Support", "Scripts/Patches" & "Scripts/Extensions" |
| `showScriptWin`    | ActionItem | Used for showing the [Script Window] |
| `refreshLanguages` | ActionItem | Used for refreshing the choices in `langOptions` button from "Languages" folder |
| `refreshStyles`    | ActionItem | Used for refreshing the choices in `styleOptions` button from "Styles" folder |
| `loadExtns`        | ActionItem | Used for loading valid extensions from "Extensions.yml" file into `extnDrawer` |
| `patchSortBase`| ChoiceButton | Category selectors for sorting Patch List |
| `extnSortBase` | ChoiceButton | Category selectors for sorting Extension List |
| `exeSortBase`  | ChoiceButton | Category selectors for sorting Exe List |
| `styleOptions` | ChoiceButton | Style selector |
| `langOptions`  | ChoiceButton | Language selector |
| `fontSelector` | ChoiceButton | Font family selector in **FontSizeDialog** |
| `contextMenu`  | ContextMenu  | The Right Click Menu |
| `splitArea`    | SplitArea    | The area with the splitter used in [Results Tab] and [Script Window] |
| `outputView`   | ScrollArea<br> TextEditor | Combination of controls used for creating the **Output** view |
| `scriptEditor` | ScrollArea<br> TextEditor | Combination of controls used for creating the **Script Editor** |
| `hscroll`      | Scroller | Horizontal scrollbar  used in **TextEditor** (doesnt come visible often) |
| `vscroll`      | Scroller | Vertical scrollbar used in **TextEditor** |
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
| `srcEntry`     | StringField | **Source** exe input field |
| `tgtEntry`     | StringField | **Target** exe input field |
| `dirEntry`     | StringField | **Test Dir** input field |
| `filterEntry`  | StringField | Input fields used for Filtering **Patch List**, **Extension List** and **Exe List** |
| `finder`       | StringField | Input field for finding pattens in **Output** view of [Results Tab] |
| `strInput`     | StringField | User input field for string [DataType]s in **AssortedDialog** |
| `demoText`     | StringField | Input field holding sample texts in **FontDialog** and **FontSizeDialog** |
| `acceptor`           | TextButton | Acceptor (OK) button used in all dialogs |
| `rejector`           | TextButton | Rejector (Cancel) button used in most of the dialogs |
| `loadSrcExe`         | TextButton | Used for loading **Source** exe and filling the **Patch List** with valid patches |
| `selectRcmd`         | TextButton<br>ActionItem | Button/Menu item used for selecting all 'recommended' patches in the **Patch List** |
| `selectPrev`         | TextButton<br>ActionItem | Button/Menu item used for selecting all previously used patches in the **Patch List** |
| `applyPatches`       | TextButton | Used for applying all selected patches to generate the **Target** exe |
| `loadChangedScripts` | TextButton | Used for loading all modified (since last time it was loaded) scripts |
| `clearOutput`        | TextButton | Used for cleaning up the **Output** view |
| `evalScript`         | TextButton | Used for evaluating the code written in **Script Editor** |
| `clearEditor`        | TextButton | Used for cleaning up the **Script Editor** |
| `runTest`            | TextButton | Used for running tests on tester exes using selected patches and/or extensions |
| `getPatches`         | TextButton | Used for filling up **Patch List** with all defined patches |
| `clearSelPatches`    | TextButton | Used for deselecting all patches in **Patch List** |
| `selVisiblePatches`  | TextButton | Used for selecting all visible patches (after filtering) in **Patch List** |
| `getExtns`           | TextButton | Used for filling up **Extension List** with all defined extensions |
| `selVisibleExtns`    | TextButton | Used for selecting all visible extensions (after filtering) in **Extension List** |
| `clearSelExtns`      | TextButton | Used for deselecting all extensions in **Extension List** |
| `getExes`            | TextButton | Used for filling up **Exe List** with all exe file names from the **Test Dir** |
| `clearSelExes`       | TextButton | Used for deselecting all exes in **Exe List** |
| `selVisibleExes`     | TextButton | Used for selecting all visible exes (after filtering) in **Exe List** |
| `sortLabel`      | TextLabel | Displays "Sort" or its translation if available |
| `byLabel`        | TextLabel | Displays "By" or its translation if available |
| `stylePrompt`    | TextLabel | Displays "Style :" or its equivalent from `texts` in Language file |
| `langPrompt`     | TextLabel | Displays "Language :" or its equivalent from `texts` in Language file |
| `fontSizePrompt` | TextLabel | Displays "Font Size" or its equivalent from `texts` in Language file |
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
| `patchFrame`     | TitledFrame | Wraps around the **Patch List** |
| `extnFrame`      | TitledFrame | Wraps around the **Extension List** |
| `exeFrame`       | TitledFrame | Wraps around the **Exe List** |
| `actionFrame`    | TitledFrame | Wraps around the **Quick Actions** |
| `optionFrame`    | TitledFrame | Wraps around the **Options** in **AssortedDialog** for **D_List** [DataType] |
| `fontFrame`      | TitledFrame | Wraps around the **Font List** in **AssortedDialog** for **D_FontName** [DataType] |
| `demoFrame`      | TitledFrame | Wraps around the Font sample & associated controls in **FontDialog** and **FontSizeDialog** |
| `patchDelegate`  | PatchDelegate | Used for displaying details of a Patch in **Patch List** |
| `extnDelegate`   | ExtnDelegate  | Used for displaying details of an Extension in **Extension List** |
| `exeDelegate`    | ExeDelegate   | Used for displaying exe names in **Exe List** |
| `assortDlg`      | BaseDialog | The **AssortedDialog** used for getting user input for most of the [DataType]s |
| `colorDlg`       | BaseDialog | The **ColorDialog** used for selecting colors |
| `fontDlg`        | BaseDialog | The **FontDialog** used for selecting font name/family |
| `fontSizeDlg`    | BaseDialog | The **FontSizeDialog** used for selecting a font size |
| `successBox`     | MessageDialog | Used for displaying success messages |
| `warnBox`        | MessageDialog | Used for displaying warning messages |
| `errBox`         | MessageDialog | Used for displaying error messages |
| `queryBox`       | MessageDialog | Used for displaying yes or no question |
| `aboutBox`       | AboutDialog | Used for displaying info about the tool |
| `tabs`       | TabSet | Holds the tabs mentioned below |
| `patchTab`   | Tab | Displays "Patches" or it equivalent from `tabs` in language file |   
| `extnTab`    | Tab | Displays "Extensions" or it equivalent from `tabs` in language file |
| `exeTab`     | Tab | Displays "Testers" or it equivalent from `tabs` in language file |
| `resultTab`  | Tab | Displays "Results" or it equivalent from `tabs` in language file |
| `patchPage`  | BasePage | Displays "Patches" or it equivalent from `tabs` in language file |   
| `extnPage`   | BasePage | Displays "Extensions" or it equivalent from `tabs` in language file |
| `exePage`    | BasePage | Displays "Testers" or it equivalent from `tabs` in language file |
| `resultPage` | BasePage | Displays "Results" or it equivalent from `tabs` in language file |


[DataType]: Inbuilt#datatype
[Main GUI]: Main-GUI
[Script Window]: Script-Window
[Results Tab]: Test-Bench#results