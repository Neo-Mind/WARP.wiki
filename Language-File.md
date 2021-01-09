# Language File

## Table of Contents

- [Overview](#overview)
- [Global Keys](#global-keys)
- [Sections](#sections)
	- [Tab Names](#tab-names)
	- [Dialog Titles](#dialog-titles)
	- [Action Texts](#action-texts)
	- [MessageBox Texts](#messagebox-texts)
	- [Other Texts](#other-texts)
	- [Translations](#translations)

## Overview

A Language file is a **YAML** file containing a known set of keys which specifies the strings to use for various parts of the UI.
To enable multi-language support, WARP makes use of these files. A template for this file has been provided in the **'Languages'** folder.

**The quickest way to start writing your own language file is to copy the template and edit that**.

All the keys & sections being mentioned below are optional. For any missing keys in the file, will cause the tool to pick up the corresponding value from the inbuilt database.  
Currently, a language file has 1 global key and 6 main sections.

## Global Keys

```yaml
RTL: yes/no
```

**RTL** - Enables Mirroring of content for languages with **R**ight **T**o **L**eft orientation.

## Sections

As stated before, there are 6 main Sections - Tab Names, Dialog Titles, Action Texts, MessageBox Texts, Other Texts & Translations.

### Tab Names

This is intended for [Test Bench] only. It is a list of names to be used for the tabs in [Test Bench].  
It is specified using the key `tabs` as shown below.

```yaml
tabs:
    - Patches
    - Extensions
    - Testers
    - Results
```

You will have to mention all 4 of the tab names, even if you want to change only 1 of them.

## Dialog Titles

This is a map of titles to be used for various file/folder dialogs. It is specified using the key `dialogs` as shown below.

```yaml
dialogs:
    dir: Choose directory containing test exes
    src: Choose source exe file
    tgt: Choose target exe file
    loadS: Choose session file to load
    saveS: Choose session file to save as
```

All the keys are independent of each other.

## Action Texts

This is a map of titles & tooltips used by all the various **'actions'** in both [Main GUI] & [Test Bench]. An **action** can be either a **Button or a Menu item**.  
It is specified using the key `actions` as shown below.

```yaml
actions:
    <actionName>:
        title: Title for the action
        tooltip: Tooltip text for the action describing what it does in detail.
```

Currently the following **actions** are available.

| Action Name          | Type      | Used in          | Default Title | Brief Description |
| :----------          | :-------- | :------          | :------------ | :---------------- |
| `getPatches`         | Button    | [Patches Tab]    | Get<br>Patches | Fills the **`Patch List`**. |
| `selVisiblePatches`  | Button    | [Patches Tab]    | Select<br>Visible |Selects all visible patches in **`Patch List`**. |
| `clearSelPatches`    | Button    | [Patches Tab]    | Clear<br>Selected | Deselects all patches in **`Patch List`**. |
| `getExtns`           | Button    | [Extensions Tab] | Get<br>Extensions | Fills the **`Extension List`**. |
| `selVisibleExtns`    | Button    | [Extensions Tab] | Select<br>Visible | Selects all visible extensions in **`Extension List`**. |
| `clearSelExtns`      | Button    | [Extensions Tab] | Clear<br>Selected | Deselects all extensions in **`Extension List`**. |
| `getExes`            | Button    | [Testers Tab]    | Get Exes | Fills the **`Exe List`** with all .exe files found in the Test directory. |
| `selVisibleExes`     | Button    | [Testers Tab]    | Select<br>Visible | Selects all visible exe files listed in **`Exe List`**. |
| `clearSelExes`       | Button    | [Testers Tab]    | Clear<br>Selected | Deselects all exe files listed in **`Exe List`**. |
| `runTest`            | Button    | [Test Bench] (all tabs) | Run Test | Tests the selected patches & extensions on the list of exes selected and sends the output to [Results Tab]. |
| `clearResults`       | Button    | [Results Tab]    | Clear<br>Results | Clears the **`Output`** view in [Results Tab]. |
| `showScriptWin`      | Menu Item | [Main GUI] (action drawer) | Show Script Window | Displays the [Script Window]. Alternative to `Alt+W`. |
| `clearOutput`        | Button    | [Script Window]  | Clear | Clear the **`Output`** view in [Script Window]. |
| `loadSrcExe`         | Button    | [Main GUI]       | Load<br>Source | Loads the source exe file (& scripts if not already done). |
| `applyPatches`       | Button    | [Main GUI]       | Apply<br>Patches | Applies the selected patches on the loaded exe to create the **`Target`** exe file. |
| `selectPrev`         | <ol><li>Button</li><li>Menu Item</li></ol> | <ol><li>[Main GUI]</li><li>[Test Bench] (action drawer)</li></ol> | Select<br>Previous | Selects all patches which were applied last time. |
| `selectRcmd`         | <ol><li>Button</li><li>Menu Item</li></ol> | <ol><li>[Main GUI]</li><li>[Test Bench] (action drawer)</li></ol> | Select<br>Recommended | Selects all patches marked as **'recommended'**. |
| `loadChangedScripts` | Button    | [Main GUI]<br> [Test Bench] (all tabs) | Load<br>Scripts | Load/Reload all modified .qjs script files coming under **'Patches', 'Support' & 'Extensions' sub-folders inside 'Scripts'** directory. |
| `evalScript`         | Button    | [Script Window]<br> [Results Tab] (Script Editor section) | Evaluate | Evaluates the code in the **Script Editor** & dumps the result to the **Output** view. |
| `clearEditor`        | Button    | [Script Window]<br> [Results Tab] (Script Editor section) | Clear | Clears the **Script Editor**. |
| `loadPatchScripts`   | Menu Item | [Main GUI] (action drawer)<br> [Test Bench] (action drawer)  | Load from **'Patches'** | Load/Reload all .qjs script files inside **'Scripts/Patches'**. |
| `loadExtnScripts`    | Menu Item | [Main GUI] (action drawer)<br> [Test Bench] (action drawer)  | Load from **'Extensions'** | Load/Reload all .qjs script files inside **'Scripts/Extensions'**. |
| `loadSuppScripts`    | Menu Item | [Main GUI] (action drawer)<br> [Test Bench] (action drawer)  | Load from **'Support'** | Load/Reload all .qjs script files inside **'Scripts/Support'**. |
| `loadAllScripts`     | Menu Item | [Main GUI] (action drawer)<br> [Test Bench] (action drawer)  | Load **All** Scripts | Load/Reload all .qjs script files coming under **'Patches', 'Support' & 'Extensions' sub-folders inside 'Scripts'** directory. |
| `loadSession`        | Menu Item | [Main GUI] (action drawer)<br> [Test Bench] (action drawer)  | Load Session file | Load patch selections and inputs from specified session file. |
| `saveSession`        | Menu Item | [Main GUI] (action drawer)<br> [Test Bench] (action drawer)  | Save Session file | Save patch selections and inputs to specified session file. |
| `refreshLanguages`   | Menu Item | [Main GUI] (action drawer)<br> [Test Bench] (action drawer)  | Refresh Languages | Load list of languages provided via **YAML** files in **'Languages'** folder. |
| `refreshStyles`      | Menu Item | [Main GUI] (action drawer)<br> [Test Bench] (action drawer)  | Refresh Styles | Load list of styles provided via **YAML** files in **'Styles'** folder. |
| `loadExtns`          | Menu Item | [Main GUI] (both drawers) | Load Extensions | Fills the Extension drawer with all the defined extensions. |

As before all the keys are independent of each other. This also means you can just assign **title** without setting **tooltip** or vice-versa.

## MessageBox Texts

This is a map of various texts used in Message Boxes including the titles. It is specified using the key `messages` as shown below.

```yaml
messages:

    #====================#
    # Regular Box titles #
    #====================#

    success: Tool Info
    query: Tool Query
    warn: Tool Warning
    error: Tool Error

    #============================#
    # Script specific Box titles #
    #============================#

    errS: Script Error

    #===========================#
    # Patch specific Box titles #
    #===========================#

    warnP: "Patch Warning : <b>'%0'</b>"
    errP: "Patch Error : <b>'%0'</b>"

    #===============================#
    # Extension specific Box titles #
    #===============================#

    infoE: "Extension Info : <b>'%0'</b>"
    warnE: "Extension Warning : <b>'%0'</b>"
    errE: "Extension Error : <b>'%0'</b>"

    #===============#
    # Button titles #
    #===============#

    btnOK: OK
    btnCANC: Cancel
    btnYES: Yes
    btnNO: No
    btnLOAD: Load
    btnSAVE: Save
    btnSEL: Select Current

    #===============#
    # Error prompts #
    #===============#

    noAccess: "<b>'%0'</b> is inaccessible"
    noWrite: "Unable to open <b>'%0'</b> for writing"

    wrongSig: "<b>'%0'</b> signature is invalid"
    wrongPE: "PE header not found in <b>'%0'</b>"
    need32: "Only 32 bit exes can be used as <b>'%0'</b>"

    yamlErr: "YAML parse error (%0) : <b>%1</b>"
    evalErr: "Error at line %0 of %1 : <b>%2</b>"
    grpErr: "<b>'groups'</b> should be present as an array/sequence"
    extErr: "Extensions should provided as an array/sequence"

    loadFail: "<b>'%0'</b> loading failed"
    callFail: "<b>Patch Function</b> could not be called"
    applyFail: "<b>Patches</b> could not be applied"
    tgtFail: "<b>Target Exe</b> could not be written"
    funcFail: "<b>%0 Function</b> missing or uncallable"

    #=================#
    # Warning prompts #
    #=================#

    empty: "<b>'%0'</b> is empty"
    noneLoaded: "No Exe has been loaded"
    skipWarn: "Certain <b>%0</b> have been skipped due to various reasons (Missing functions, improper syntax etc.)"
    retnFalse: "Function returned <b>false</b>"
    noExes: "No Exes selected for Testing"
    noPatExts: "No Patches or Extensions selected for Testing"
    setNoSave: "Setting <b>'%0'</b> could not be saved"

    #=================#
    # Success prompts #
    #=================#

    ready: "<b>'%0'</b> loaded successfully"
    tgtReady: "Patches have been written to <b>Target Exe</b>"
    patSuccess: "Patch is successful"
    extnSuccess: "Extension is successful"

    #==============#
    # Info prompts #
    #==============#

    patInfo: "Testing Patch : <b>%0</b>"
    exeInfo: "Working on <b>'%0'</b>\n"
    extnInfo: "Testing Extension : <b>%0</b>"
    extnOutput: "<b>Result => %0</b>"
    patIgnored: "Patch is ignored for this build date"

    #===============#
    # Query prompts #
    #===============#
    srcQuery: "Update Target Exe path?"
```

As before, all the keys are optional. The `%0` are placeholders which get replaced with values later.  
Make sure to keep those in your own Language files as well.

## Other Texts

This is a map of various texts used across the UI for varying purposes (not covered in the previous sections).  
It is specified using the key `texts` as shown below.

```yaml
texts:
    #================#
    # Header Prompts #
    #================#

    loadDate: Loaded Date
    selCount: Selected Patches
    extnSelCount: Selected Extensions
    exeSelCount: Selected Exes

    #===========================================#
    # StringField titles (appears on the frame) #
    #===========================================#

    srcEntry: Source
    tgtEntry: Target
    dirEntry: Test Dir

    #===============================#
    # StringField placeholder texts #
    #===============================#

    exePath: Exe Path
    path: Path
    filter: Filter Expression
    find: Regular Expression

    #==============#
    # Frame titles #
    #==============#

    actionFrame: Quick Actions
    patchFrame: Patch List
    extnFrame: Extension List
    exeFrame: Exe List
    fontFrame: Font Names
    demoFrame: Demo
    optionFrame: Options

    #====================#
    # Text Editor titles #
    #====================#

    scriptEditor: Script Editor
    outputView: Output

    #======================#
    # Context Menu prompts #
    #======================#

    cutPrompt: Cut
    copyPrompt: Copy
    pastePrompt: Paste
    delPrompt: Delete
    clrPrompt: Clear
    undoPrompt: Undo
    redoPrompt: Redo
    deselPrompt: Deselect
    selAllPrompt: Select All

    #===============#
    # Other prompts #
    #===============#

    fontSizePrompt: "Font Size :"
    fontNamePrompt: "Font Name :"
    langPrompt: "Language :"
    stylePrompt: "Style :"
```

## Translations

Finally, any other type of text translations can be done in this section. It is simply a list of pairs of strings to `find` and `replace` with.
Any Patch or Extension translations can also be done in this list. It is specified using the key `translations` as shown below.

```yaml
translations:

    - find: this
      replace: that

    - find: this too
      replace: that too

    # etc.
```

In case you find some part of the UI that is not getting translated even by this one, please report it .

[Main GUI]: Main-GUI
[Script Window]: Script-Window
[Test Bench]: Test-Bench
[Patches Tab]: Test-Bench#patches
[Extensions Tab]: Test-Bench#extensions
[Testers Tab]: Test-Bench#testers
[Results Tab]: Test-Bench#results