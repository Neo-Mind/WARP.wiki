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

This is a map of titles & tooltips used by all the various [Menu Items](Control-Names#menu-items) and the TextButtons inside [Quick Actions](Control-Names#quick-actions).
It is specified using the key `actions` as shown below.

```yaml
actions:
    <actionName>:
        title: Title for the action
        tooltip: Tooltip text for the action describing what it does in detail.
```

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

This is a map of various texts used across the UI for varying purposes (not covered in the previous sections). Some of the keys are [Control Names](Control-Names).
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

Finally, any other type of text translations can be done in this section. For e.g. to change the `Scripts` separator name.
 
The translation is not just limited to **UI**, any **Patch or Extension translations** can also be done in this list.

It is simply a list of pairs of strings to `find` and `replace` with specified using the key `translations` as shown below.

```yaml
translations:

    - find: this
      replace: that

    - find: this too
      replace: that too

    # etc.
```

In case you find some part of the UI that is not getting translated even by this one, please report it .

[Test Bench]: Test-Bench