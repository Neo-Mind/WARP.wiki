# Control Names

- [Introduction](#introduction)
- [Common Controls](#common-controls)
	- [Header](#header)
	- [Footer](#footer)
	- [Find, Filter & Sort](#find-filter-sort)
	- [Miscellaneous](#miscellaneous)
- [Main GUI]
- [Test Bench]
	- [Patches tab](#patches-tab)
	- [Extensions tab](#extensions-tab)
	- [Testers tab](#testers-tab)
	- [Results tab](#results-tab)
- [Script Window]
- [Drawers](#drawers)
	- [Action drawer](#action-drawer)
	- [Extension drawer](#extensions-drawer)
- [Dialogs](#dialogs)
	- [Settings dialogs](#settings-dialogs)
	- [About dialogs](#about-dialogs)
	- [Message boxes](#message-boxes)
	- [Input dialog](#input-dialog)

## Introduction

The names of some of the controls have been discussed in multiple pages (especially [Control Types](Control-Types)).
This page provides the complete list of controls that can be styled.

>**Please note: You will often see some controls sharing the same name as others. This simply means that they will all get the same customizations from the active [Style](Style-File).**

<br>

## Common Controls

### <u>Header</u>

<img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Illust/Header.png"><br>


| No. | Name           | Type       | Description |
| :-- | :------------- | :--------- | :---------- |
| 1a  | `actnDrawer`   | [ImageButton] | Button launching the left drawer (same name is used for the drawer itself). |
| 1b  | `extnDrawer`   | [ImageButton] | Button launching the right drawer in [Main GUI] (same name is used for the drawer itself). |

### <u>Footer</u>

The footer is not present in [Script Window].

<img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Illust/Footer.png"><br>

| No. | Name           | Type       | Description |
| :-- | :------------- | :--------- | :---------- |
| 1c  | `stylePrompt`  | [TextLabel] | Displays `"Style :"` or its equivalent from [`texts` in Language file]. |
| 1d  | `styleOptions` | [ChoiceButton] | Style selector |
| 1e  | `langPrompt`   | [TextLabel] | Displays `"Language :"` or its equivalent from [`texts` in Language file]. |
| 1f  | `langOptions`  | [ChoiceButton] | Language selector |
| 1g  | `donateBtn`    | [ImageButton] | Launches my Ko-fi page :) |
| 1h  | `discordBtn`   | [ImageButton] | Opens invite for WARP's discord server. |
| 1j  | `githubBtn`    | [ImageButton] | Launches WARP's GitHub page. |
| 1k  | `settingsBtn`  | [ImageButton] | Opens the [Settings Dialog](#settings-dialogs) for the tool. |
| 1m  | `infoBtn`      | [ImageButton] | Opens the **About Dialog** with details about the tool. |

### <u>Find, Filter & Sort</u>

The filter & sort controls come together in the same row and are used for controlling an associated list. 

<img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Illust/Filter_Sort.png">

The find controls are associated with the **Output** window and help with moving the cursor to specific texts quickly.

<img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Illust/Finder.png">

As you can see, both have similar set of controls.

| No. | Name           | Type       | Description |
| :-- | :------------- | :--------- | :---------- |
| 2a  | `search`       | [Image]    | Only has 1 path key - `indicator` to specify the image to use. |
| 2b  | `rexBtn`       | [ImageToggler] | For toggling between **Regular expression** and **Glob style matching**. |
| 2c  | `csBtn`        | [ImageToggler] | For setting case sensitivity of the expression provided. |
| 2d/2k  | `filterEntry`  | [StringField]  | This is where you enter the pattern to look for. |
| 2e  | `sortLabel`    | [TextLabel]    | Displays `"Sort"` or its translation if available. |
| 2f  | `sort`         | [ImageToggler] | For setting the sort order i.e (A->Z) or Z->A). |
| 2g  | `byLabel`      | [TextLabel]    | Displays `"By"` or its translation if available. |
| 2h  | `sortCategory` | [ChoiceButton] | Category selectors for sorting **Patch, Extension and Exe Lists**. |
| 2j  | `finderPrompt` | [TextLabel]    | Displays `"Find"` or its equivalent from [`texts` in Language file]. |
| 2m  | `prevBtn`      | [ImageButton]  | Move cursor to previous match. Also works with `Up arrow` key. |
| 2n  | `nextBtn`      | [ImageButton]  | Move cursor to next match. Also works with `Down arrow` key. |

### <u>Miscellaneous</u>

| No. | Name           | Type       | Description |
| :-- | :------------- | :--------- | :---------- |
| 11  | `actionFrame`  | [TitledFrame] | The frame used for all **Quick Actions** across all UI. |
|     | `contextMenu`  | [ContextMenu] | The Right Click Menu |
|     | `hscroll`      | [Scroller]    | Horizontal scrollbar used in a [TextEditor] (it does not become visible often) |
|     | `vscroll`      | [Scroller]    | Vertical scrollbar used in a [TextEditor] |
|     | `clearBtn`     | [ImageButton] | The small button that pops up in a [StringField] enabling instant clean up. |

<br>

## Main GUI
Now let's have a look at the remaining controls in the **Main GUI**.

<img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Illust/Main.png"><br>

| No. | Name           | Type         | Description |
| :-- | :------------- | :----------- | :---------- |
| 3a  | `srcEntry`     | [StringField]  | **Source** exe input field. |
| 3c  | `tgtEntry`     | [StringField]  | **Target** exe input field. |
| 3b/3d  | `browseBtn`  | [ImageButton]  | Browse files for `srcEntry` and `tgtEntry`. |
| 3e  | `patchFrame`   | [TitledFrame] | Wraps the **Patch List**. |
| 3f  | `loadSrcExe`   | [TextButton]  | Loads the **Source** exe and fills the **Patch List** with valid patches. |
| 3g  | `selectRcmd`   | [TextButton]  | Selects all 'recommended' patches in the **Patch List**. |
| 3h  | `selectPrev`   | [TextButton]  | Selects all previously used patches in the **Patch List**. |
| 3j  | `applyPatches` | [TextButton]  | Applies all selected patches to generate the **Target** exe. |
| 3k  | `loadChangedScripts` | [TextButton] | Loads all modified scripts (since the last time it was loaded). |

<br>

## Test Bench

The following controls are common across all the tabs.

| No. | Name           | Type         | Description |
| :-- | :------------- | :----------- | :---------- |
| 4a  | `tabs`         | [TabBar]     | It houses the 4 tab heads. [The titles for each tab is picked up from the Language](Language-File#tab-names). |
| 4b  | `runTest`      | [TextButton] | Initiates tests on tester exes using selected patches and/or extensions. |
| 4c  | `loadChangedScripts` | [TextButton] | Loads all modified scripts (since the last time it was loaded). |

### <u>Patches tab</u>

<img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Illust/Patches.png"><br>

| No. | Name                | Type          | Description |
| :-- | :-------------      | :-----------  | :---------- |
| 5a  | `patchFrame`        | [TitledFrame] | Wraps the **Patch List**. |
| 5b  | `getPatches`        | [TextButton]  | Fills up the **Patch List** with all defined patches. |
| 5c  | `clearSelPatches`   | [TextButton]  | Deselects all patches in the **Patch List**. |
| 5d  | `selVisiblePatches` | [TextButton]  | Selects all visible patches (after filtering) in the **Patch List**. |
| 5e  | `selectRcmd`        | [TextButton]  | Selects all ***recommended*** patches in the **Patch List**. |

### <u>Extensions tab</u>

<img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Illust/Extensions.png"><br>

| No. | Name              | Type          | Description |
| :-- | :-------------    | :-----------  | :---------- |
| 6a  | `extnFrame`       | [TitledFrame] | Wraps the **Extension List**. |
| 6b  | `getExtns`        | [TextButton]  | Fills up the **Extension List** with all user-defined extensions. |
| 6c  | `clearSelExtns`   | [TextButton]  | Deselects all extensions in the **Extension List**. |
| 6d  | `selVisibleExtns` | [TextButton]  | Selects all visible extensions (after filtering) in the **Extension List**. |

### <u>Testers tab</u>

<img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Illust/Testers.png"><br>

| No. | Name             | Type          | Description |
| :-- | :-------------   | :-----------  | :---------- |
| 7a  | `dirEntry`       | [StringField] | **Test Dir** input field. |
| 7b  | `browseBtn`      | [ImageButton] | Browse folders for `dirEntry`. |
| 7c  | `extnFrame`      | [TitledFrame] | Wraps the **Exe List**. |
| 7d  | `getExes`        | [TextButton]  | Fills up the **Exe List** with the `.exe` filenames from the **Test Dir**. |
| 7e  | `clearSelExes`   | [TextButton]  | Deselects all exes in the **Exe List**. |
| 7f  | `selVisibleExes` | [TextButton]  | Selects all visible exes (after filtering) in the **Exe List**. |

### <u>Results tab</u>

<img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Illust/Results.png"><br>

| No. | Name             | Type          | Description |
| :-- | :-------------   | :-----------  | :---------- |
| 8a  | `outputView`     | [ScrollArea] + [TextEditor] | Combination of controls used for creating the **Output** view. |
| 8b  | `clearOutput`    | [TextButton]  | Cleans up the **Output** view. |
| 8c  | `splitArea`      | [SplitArea]   | Splits up the window between the 2 sections vertically with the option of resizing them interactively. |
| 8d  | `scriptEditor`   | [ScrollArea] + [TextEditor] | Combination of controls used for creating the **Script Editor**. |
| 8e  | `evalScript`     | [TextButton]  | Executes the contents of the **Script Editor** in the underlying **QJS** engine and display the result in the **Output** view. |
| 8f  | `clearEditor`    | [TextButton]  | Cleans up the **Script Editor**. |
| 8g  | `fontSizePrompt` | [TextLabel]   | Displays `Font Size :` or its equivalent from [`texts` in Language file]. |
| 8h  | `sizeField`      | [IntegerField]    | Sets the font size to use in the **Script Editor**. |

<br>

## Script Window
The script window is more or less identical to the [Results tab](#results-tab) in appearance.

<img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Illust/ScriptWin.png"><br>

<br>

## Drawers

All the windows have the [Action drawer] on the left side, but only [Main GUI] has the [Extension drawer] on the right side.

### <u>Action drawer</u>

It is named `actnDrawer`. Based on the tool in which it was invoked the number of [Action items] available in the drawer varies. 

In [Main GUI]

<img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Illust/ActnDrawer.png"><br>

In [Script Window]

<img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Illust/ActnDrawerSW.png"><br>

In [Test Bench]

<img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Illust/ActnDrawerT.png"><br>

The following list of [Action items] gets added to the Action drawer.

| No. | Name             | Description |
| :-- | :-------------   | :---------- |
| 9a  | `loadPatchScripts` | Loads all scripts from `'Scripts/Patches'`. |
| 9b  | `loadExtnScripts`  | Loads all scripts from `'Scripts/Extensions'`. |
| 9c  | `loadSuppScripts`  | Loads all scripts from `'Scripts/Support'`. |
| 9d  | `loadAllScripts`   | Loads all scripts from `'Scripts/Support'`, `'Scripts/Patches'` and `'Scripts/Extensions'`. |
| 9e  | `showScriptWin`    | Pops up the [Script Window]. |
| 9f  | `refreshLanguages` | Refreshes the choices in `langOptions` button from `'Languages'` folder. |
| 9g  | `refreshStyles`    | Refreshes the choices in `styleOptions` button from `'Styles'` folder. |
| 9h  | `loadExtns`        | Loads valid extensions from `'Extensions.yml'` file into `extnDrawer` (into the **'From Scripts'** section). |
| 9j  | `loadSession`      | Loads a session **YAML** file. |
| 9k  | `saveSession`      | Saves all patch selections & inputs to session **YAML** file. |
| 9m  | `selectPrev`       | Selects all previously used patches in the **Patch List**. |
| 9n  | `selectRcmd`       | Selects all 'recommended' patches in the **Patch List**. |

### <u>Extension drawer</u>

It is named `extnDrawer` and only available in [Main GUI]. 

There are 3 [Action items] available for the **`Inbuilt`** extensions and anything [new that get defined](Writing-Extns) will come under the **`From Scripts`** section.

<img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Illust/ExtnDrawer.png"><br>

| No. | Name             | Description |
| :-- | :-------------   | :---------- |
| 10a | `loadExtns`      | Loads valid extensions from `'Extensions.yml'` file into the **'From Scripts'** section. |
| 10b | `pro2Session`    | Extension for converting NEMO profile to a [Session file]. |
| 10c | `genSecFile`     | Extension for generating the `.secure.txt` for any specified file. |

<br>

## Dialogs

All the dialogs have atleast 1 out of the 2 buttons listed below.

| No. | Name        | Type         | Description |
| :-- | :--------   | :----------- | :---------- |
| 15a | `acceptor`  | [TextButton] | Usually appears as **OK** or **Yes** button. |
| 15b | `rejector`  | [TextButton] | Usually appears as **Cancel** or **No** button. |

### <u>Settings dialogs</u>

It is named `settingsBox` and depending on the tool the options & buttons inside are completely different.

For [Main GUI]:

<img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Illust/Settings.png"><br>

| No. | Name             | Type         | Description |
| :-- | :-------------   | :----------- | :---------- |
| 12a | `showVersion`    | [TextSwitch] | Controls the visibility of the [Exe](Exe-Object)'s version display. |
| 12b | `enableEpi`      | [TextSwitch] | Enables/Disables the generation & loading of EPI files. |
| 12c | `genTgtSecure`   | [TextSwitch] | Enables/Disables the generation of `.secure.txt` files for **Target** exes. |
| 12d | `genTgtSession`  | [TextSwitch] | Enables/Disables the generation of **Session files** along with the **Target** exe. It will have the inputs and patches used. |
| 12f | `keepInputs`     | [TextSwitch] | Controls whether the inputs from a [Session file] should be kept as-is OR ask user for confirmation/alteration per input. |
| 12g | `saveResolutions` | [TextButton] | Saves the current resolutions of [Main GUI] & [Script Window] as default. |


For [Test Bench]:

<img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Illust/SettingsT.png"><br>

| No. | Name             | Type         | Description |
| :-- | :-------------   | :----------- | :---------- |
| 12h | `keepTestInputs` | [TextSwitch] | Controls whether the previously saved inputs should be used for all succeeding tests. |
| 12j | `stopAtError`    | [TextSwitch] | Controls whether a test should stop at the first error. |
| 12k | `saveResolution` | [TextButton] | Saves the current resolution of [Test Bench] as default. |

### <u>About dialogs</u>

It is named `aboutBox` and contents look different based on the tool.

For [Main GUI]:

<img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Illust/About.png"><br>

For [Test Bench]:

<img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Illust/AboutT.png">

### <u>Message boxes</u>

As explained in ['Control Types' page](Control-Types#messageboxes), there are 4 message boxes and their names are:

- `successBox` (Also used for general information)

  <img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Illust/Success.png"><br>

  <img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Illust/Info.png"><br>

- `warnBox`

  <img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Illust/Warning.png"><br>

- `errBox`

  <img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Illust/Error.png"><br>

- `queryBox`

  <img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Illust/Query.png"><br>

### <u>Input dialog</u>

As explained in it's [page](Input-Dialog), the dialog gets various controls added inside dynamically based on the [DataType](Inbuilt-API#datatype) requested.

The name of the dialog is always `inputDialog`.

- Boolean

  <img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Illust/D_Bool.png"><br>

- Integer

  <img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Illust/D_Int.png"><br>

- Float

  <img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Illust/D_Float.png"><br>

- Text

  <img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Illust/D_Text.png"><br>

- Hex

  <img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Illust/D_Hex.png"><br>

- Folder

  <img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Illust/D_Folder.png"><br>

- File

  <img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Illust/D_InFile.png"><br>

- Int vector

  <img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Illust/D_VecI.png"><br>

- Float vector

  <img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Illust/D_VecF.png"><br>

- Font size

  <img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Illust/D_FontSize.png"><br>

- Font name

  <img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Illust/D_FontName.png"><br>

- Choice (pick 1)

  <img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Illust/D_Choice.png"><br>

- Choice (pick multiple)

  <img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Illust/D_MultiChoice.png"><br>

- Color

  <img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Illust/D_Color.png"><br>


The list of controls:

| No. | Name             | Type         | Description |
| :-- | :-------------   | :----------- | :---------- |
| 14a | `uiPrompt`       | [TextLabel]  | Displays the **prompt** provided to [Exe.GetUserInput]. |
| 14b | `limitPrompt`    | [TextLabel]  | Displays the limits associated with the input (it could be value itself or bytes/characters). |
| 14c | `defValuePrompt` | [TextLabel]  | Displays the **default value** provided to [Exe.GetUserInput]. It also has link to set the default value. |
| 14d | `intInput`       | [IntegerField] | The input field used for Integer types. |
| 14e | `floatInput`     | [FloatField]   | The input field used for Floating point types. |
| 14f/14g | `strInput`   | [StringField]  | The input field used for various string types (including [D_Hex](Inbuilt-API#datatype) for now). |
| 14h | `browseBtn`      | [ImageButton]  | Button for browsing the filesystem. |
| 14j | `viewBtn`        | [ImageButton]  | Button for viewing the currently specified file. |
| 14k | `idxPrompt`      | [TextLabel]    | Displays the **index names** for each of the elements in [D_Vec*](Inbuilt-API#datatype). |
| 14m | `sizeField`      | [IntegerField] | The input field for the font size. |
| 14n | `fontFrame`      | [TitledFrame]  | Wrapper over the list of font names to select from. |
| 14p | `selValuePrompt` | [TextLabel]    | Displays the currently **selected Value** |
| 14q | `choiceFrame`    | [TitledFrame]  | Wrapper over the list of choices for [D_Choice & D_MultiChoice](Inbuilt-API#datatype). |
| 14r | `hueSlider`      | [Slider]       | Used for selecting the hue component for [D_Color]. |
| 14s | `alphaSlider`    | [Slider]       | Used for selecting the alpha component for [D_Color]. |

<br>

The list of controls that form the demonstration section for [D_FontName & D_FontSize](Inbuilt-API#datatype)

| No. | Name             | Type         | Description |
| :-- | :-------------   | :----------- | :---------- |
| 16a | `demoFrame`      | [TitledFrame] | Outer **Demo** frame |
| 16b | `demoText`       | [StringField] | The field containing the sample text. |
| 16c | `boldBtn`        | [ImageToggler] | Controls the *boldness* of the sample text. |
| 16d | `italicBtn`      | [ImageToggler] | Controls the *italicization* of the sample text. |
| 16e | `fontNamePrompt` | [TextLabel]    | The **Font Name** prompt. |
| 16f | `fontSelector`   | [ChoiceButton] | Select the font from those available in the system to demonstrate the size with. |
| 16g | `fontSizePrompt` | [TextLabel]    | The **Font Size** prompt. |
| 16h | `sizeField`      | [IntegerField] | Specifies the size to demonstrate the font with. |  

<br>

The list of controls used for [D_Color] to manually enter component values.

| No. | Name          | Type         | Description |
| :-- | :----------   | :----------- | :---------- |
| 17a | `alphaPrompt` | [TextLabel]    | The **Alpha** prompt. |
| 17b | `alphaField`  | [IntegerField] | Field for entering the alpha component. Ranges from 0 to 255. |
| 17c | `redPrompt`   | [TextLabel]    | The **Red** prompt. |
| 17d | `redField`    | [IntegerField] | Field for entering the red component. Ranges from 0 to 255. |
| 17e | `greenPrompt` | [TextLabel]    | The **Green** prompt. |
| 17f | `greenField`  | [IntegerField] | Field for entering the green component. Ranges from 0 to 255. |
| 17g | `bluePrompt`  | [TextLabel]    | The **Red** prompt. |
| 17h | `blueField`   | [IntegerField] | Field for entering the red component. Ranges from 0 to 255. |
| 17j | `huePrompt`   | [TextLabel]    | The **Hue** prompt. |
| 17k | `hueField`    | [IntegerField] | Field for entering the hue component. Ranges from 0 to 360. |
| 17m | `satPrompt`   | [TextLabel]    | The **Saturation** prompt. |
| 17n | `satField`    | [IntegerField] | Field for entering the saturation component. Ranges from 0 to 255. |
| 17p | `valPrompt`   | [TextLabel]    | The **Value** prompt. |
| 17q | `valField`    | [IntegerField] | Field for entering the value component. Ranges from 0 to 255. |

<br>

[**Return to top**](#table-of-contents)

<br>

## Further reading
- [Control types](Control-Types)
- [Writing Style files](Style-File)
- [Main GUI details](Main-GUI)
- [Test Bench details](Test-Bench)
- [Script Window details](Script-Window)

[Action items]: Control-Types#actionitem
[TextLabel]: Control-Types#textlabel
[TextButton]: Control-Types#textbutton
[TextSwitch]: Control-Types#textswitch
[Image]: Control-Types#image
[ImageButton]: Control-Types#imagebutton
[ImageToggler]: Control-Types#imagetoggler
[ChoiceButton]: Control-Types#choicebutton
[StringField]: Control-Types#stringfield
[IntegerField]: Control-Types#integerfield
[FloatField]: Control-Types#floatfield
[TitledFrame]: Control-Types#titledframe
[ContextMenu]: Control-Types#contextmenu
[TabBar]: Control-Types#tabbar
[ScrollArea]: Control-Types#scrollarea
[TextEditor]: Control-Types#texteditor
[Scroller]: Control-Types#scroller
[SplitArea]: Control-Types#splitarea
[Slider]: Control-Types#slider

[D_Color]: Inbuilt-API#datatype
[Session file]: Session-File
[Exe.GetUserInput]: Exe-Object#getuserinput
[`texts` in Language file]: Language-File#other-texts

[Main GUI]: #main-gui
[Script Window]: #script-window
[Test Bench]: #test-bench
[Action drawer]: #action-drawer
[Extension drawer]: #extensions-drawer