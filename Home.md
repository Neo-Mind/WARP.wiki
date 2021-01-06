# Welcome to WARP

The WARP project provides a means to access & modify a 32 bit Windows Application.

To make it as flexible as possible, the tools only provide a framework and requires the user to specify the actions they need by means of [Patches] or [Extensions] (For e.g. The **rock*** branches provide the **Patches & Extensions** for RO).

Both are implemented by means of functions written inside JS scripts (ECMA-262). In addition to the standard JS, the tools also provide additional APIs extending it. Also, there are various supporting functions and constants provided as well by means of JS itself. 

Due to all these additions, we refer to the language as **QJS** everywhere in this Wiki (a nod to how Qt refers to the underlying engine).

Almost all the inputs required for the tools are read from **YAML** files. There is also a **Warp.LoadYaml** function provided to load YAML files in scripts as well. Refer [Warp Object](Warp-Object) for further details on using **YAML** from Scripts.

## Overview

- [Tools](#tools)
- [Terminology](#terminology)
	- [Patches]
	- [Extensions]
	- [Sessions](#sessions)
- [Shortcuts](#shortcuts)

## Tools
There are 3 tools provided in the Package. Click each one for more details

- [Main GUI] - For an end-user, this is the primary tool you would be using most of the time. It provides the interface for selecting & applying patches or running a specific extension using a loaded app.
- [Console] - This is a stripped down version of the above intended for quickly patching an application. It works from the command line/terminal and requires an existing [Session File].
- [Test Bench] - This one is of interest to a person developing [Patches] and/or [Extensions]. It provides a means of testing your code across multiple applications in one go.

## Terminology

### Patches

In the context of WARP, a Patch refers to an entity which sets up changes to be performed on the loaded app when that patch is ***'applied'***.<br>
Since the changes would not be same for every app, this process is automated by means of an associated function implemented in QJS scripts.<br>
Patches are represented by means of its **title, author name, recommendation status & description**.<br>
Refer [Patch & Extension Guide] for further details.

### Extensions

Extensions are additional features to the tool implemented by means of QJS functions.<br>
Most often their purpose is to extract some part of the loaded app. They are not available in [Console] as of now.<br>
For [Main GUI] they get added to the right side drawer. For [Test Bench] they are added into a list to be tested.<br>
Refer [Patch & Extension Guide] for further details.

### Sessions

A Session refers to a set of patch selections & user inputs. They are saved as YAML files.<br>
Optionally it could also include Source & Target apps. Refer [Session File](Session-File) for further details.

## Shortcuts

| Sequence           | Purpose                         |
| :----------------- | :------------------------------ |
| **Alt+W**          | Hide & Show [Script Window]     |
| **Alt+C**          | Load all changed/modified scripts          |
| **Alt+S**          | Load all scripts from 'Support'            |
| **Alt+P**          | Load all scripts from 'Patches'            |
| **Alt+E**          | Load all scripts from 'Extensions'         |
| **Alt+A**          | Load all of the 3 above         |
| **Ctrl+R**         | Only for [Script Window] & [Test Bench]<br> Evaluate text written in Script Editor<br> Tester automatically switches tab to **'Results'** when invoked |
| **Ctrl+T**         | Only for [Test Bench]<br> Run test using selected patches/extensions & tester apps |
| **Ctrl+Tab**       | Only for [Test Bench]<br> Switch to the next tab on the right cyclically |
| **Ctrl+Shift+Tab** | Only for [Test Bench]<br> Switch to the next tab on the left cyclically |

## Further reading
- [Usage Guide](Usage-Guide)
- [Writing Scripts](Script-Writing)
- [Writing Language Files](Language-File)
- [Writing Style Files](Style-File)
- [Session File](Session-File)
- [Settings File](Settings-File)
- [API Reference](API-Reference)

[Patches]: #patches
[Extensions]: #extensions

[Main GUI]: Main-GUI
[Console]: Console
[Test Bench]: Test-Bench
[Script Window]: Script-Window
[Patch & Extension Guide]: Patch-Extn-Guide
[Session file]: Session-File