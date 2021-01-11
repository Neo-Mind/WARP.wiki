# Style File

## Table of Contents

- [Overview](#overview)
- [Global Keys](#global-keys)
- [Sections](#sections)
	- [Font Settings](#font-settings)
	- [Paths](#paths)
	- [Colors](#colors)
- [Full Color Customization](#full-color-customization)

## Overview

A Style file is a **YAML** file containing a known set of keys specifying the fonts & colors being used to draw all the UI ([Main GUI](Main-GUI), [Script Window](Script-Window) & [Test Bench](Test-Bench) ).  
To enable skinning or themes to a certain extent, WARP uses these files. A template for this file has been provided in the **'Styles'** folder.

**The quickest way to start writing your own style file is to copy the template and edit that**.

All the keys & sections being mentioned below are optional. For any missing keys in the file, will cause the tool to pick up the corresponding value from the inbuilt database.  
Currently, a style file has 1 global key and 3 main sections.

## Global Keys

```yaml
radius: 8
```

**radius** - Border radius to be used for all controls.

## Sections

As stated before, there are 3 main Sections - Font Settings, Colors & Paths

### Font Settings

This section specifies the fonts to use across the entire UI along with sizes. It is a map specified using the key `font` as shown below.

```yaml
font:
    family: Nova Flat
    size: 9
    sizeBig: 12
    sizeSmall: 8
    editFamily: Cambria
    editSize: 10
```

The `editFamily` and `editSize` are used for specifying the font used in **Text Editor** controls like the **Script Editor** or **Output** view.  
The `sizeSmall` font is used in **Patch List** while `sizeBig` font is used for Message Box titles & Filter fields. Regular `size` fonts are used everywhere else.

### Paths

This section specifies the paths used by various controls across the entire UI. As of now only image paths are being setup this way. 
But it can be generalized in future. It is a map specified using the key `paths` as shown below.

```yaml
paths:
    browseBtn:
        inactive: "Images/browse_i.png"
        active: "Images/browse_a.png"

    clearBtn:
        inactive: "Images/clear_i.png"
        active: "Images/clear_a.png"

    prevBtn:
        inactive: "Images/prev_i.png"
        active: "Images/prev_a.png"

    nextBtn:
        inactive: "Images/next_i.png"
        active: "Images/next_a.png"

    discordBtn:
        inactive: "Images/discord_i.png"
        active: "Images/discord_a.png"

    githubBtn:
        inactive: "Images/github_i.png"
        active: "Images/github_a.png"

    infoBtn:
        inactive: "Images/info_i.png"
        active: "Images/info_a.png"

    actDrawer:
        inactive: "Images/actns_i.png"
        active: "Images/actns_a.png"

    extnDrawer:
        inactive: "Images/extns_i.png"
        active: "Images/extns_a.png"

    sort:
        on: "Images/ascend.png"
        off: "Images/descend.png"

    boldBtn:
        on: "Images/bold_on.png"
        off: "Images/bold_off.png"

    italicBtn:
        on: "Images/italic_on.png"
        off: "Images/italic_off.png"

    rcmdTag:
        inactive: "Images/rcmd_i.png"
        selected: "Images/rcmd_s.png"

    search:
        indicator: "Images/search.png"

    sizegrip:
        indicator: "Images/grip.png"

    msgHeader:
        successBox: "Images/success_header.png"
        queryBox: "Images/query_header.png"
        warnBox: "Images/warn_header.png"
        errBox: "Images/error_header.png"

```

### Colors

This section specifies the colors being used for various parts of each controls in the UI. For every control there is an implicit color scheme (partly based on Material theme).
However, it is also possible to individually customize the colors for every control by using it's name.

A Color can be specified in one of 3 forms:
- SVG color name for e.g. **lightsteelblue**
- hexadecimal triplet or quadruplet i.e. **'#RRGGBB'** or **'#AARRGGBB'**
- array of components i.e. **\[R, G, B, A\]**

All the colors are specified by means of a map using the key `colors` as shown below.

```yaml
colors:

    #=============================================#	
    # Used globally in various sections of the UI #
    #=============================================#	

    global: 
        background: '#FDFDFF'
        overlay: '#80101010'
        border: '#CED2E8'

        primary: '#3F51AD'
        secondary: '#673AB7'
        accent: '#9C27B0'
        highlight: white

    #==========================#
    # Used for Drop Down menus #
    #==========================#

    dropDown: 
        background: '#E0E8F2'
        border: '#C8CFDF'

    #===================================#
    # Used for tabs/pages in Test Bench #
    #===================================#

    page: 
        background: '#F4F8FB'
        border: '#C0D5E0'

    #===============================#
    # Used for Text Editor controls #
    #===============================#

    editor: 
        background: aliceblue

    #===================================================================#
    # Override for Quick Action Frames (looks better without the lines) #
    #===================================================================#

    actionFrame: 
        border: transparent

    #=============================================================#
    # Used for the items in Patch List, Extension List & Exe List #
    #=============================================================#

    delegate: 
        text: '#3850A8'
        groupText: lightseagreen
        selectedText: white
        background: '#E4EAF0'
        selectedBG: lightseagreen

    #=============================#
    # Used for Dialog Box Buttons #
    #=============================#

    dialog:
        acceptor: lightseagreen
        rejector: crimson

    #=============================#
    # Used for Message Box frames #
    #=============================#

    errBox:
        border: '#E81E60'

    warnBox:
        border: '#EF8028'

    successBox:
        border: '#389FDF'

    queryBox:
        border: '#20B295'

    aboutBox:
        border: steelblue

    #====================================================#
    # Used for pattern matches with Finder in Test Bench #
    #====================================================#

    matches:
        background: darkgray
        text: mintcream
        currentBG: lightseagreen
        currentText: white

    #===========================================#
    # Used for Test & Script Evaluation results #
    #===========================================#

    outputView:
        success: darkgreen
        info: '#007f7f'
        error: '#dc143c'
        warn: '#ff8c00'

        patInfo: blue
        extnInfo: blue
        exeInfo: darkmagenta
        patIgnored: magenta
        extnOutput: magenta

    #============================================#
    # Used by Syntax Assistant for Script Editor #
    #============================================#
    syntax:
        comment: gray
        docComment: darkcyan
        number: darkorange
        string: darkgreen
        escSequence: magenta
        regexp: darkmagenta
        operator: black
        keyword: blue
        globVal: mediumturquoise
        member: mediumvioletred
        invalid: red

```

### Full Color Customization

Typically all the settings mentioned for [Colors](#colors) should be enough for a style file.  
In case you want individual customizations, you can pick up the ones you want from [Control Names](Control-Names) and look in [Control Types](Control-Types) for the keys available.

One prime example is already shown above for **`actionFrame`** which overrides the border to make it disappear.
