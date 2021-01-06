# Main GUI

For Windows, it is available as **WARP.exe** under the **'win32'** folder.
<img src = "../raw/base/Images/Wiki/Main.png">

The interface contains the following parts:

## Header

- **Loaded Date**<br>
  Shows the build date for the currently loaded application. If nothing is loaded then ***None*** is displayed

- **Selected Patches**<br>
  Shows the count of currently selected patches.

## Input/Output

- **Source**<br>
  Enter the application which needs to be loaded & queried. You can use the folder button to browse and select an existing file.
  
- **Target**<br>
  Enter the file name to use for the revamped source. WARP tries to use the source name suffixed with **_patched** by default. You can use the same path as the source if you want, **but at your own risk**. You can use the folder button to browse and select a new file name.
	  
## Filter/Sort

- **Filter Expression**<br>
  You can put a Regular expression here for filtering the list of patches below to a smaller set. The expression is Case Insensitive.
  
- **Sort by**<br>
  You can sort the list of patches in ascending/descending order by the specified category.

## Patch List

Once the application is loaded, this list gets populated with all defined patches that are valid for the loaded app.<br>
Patches are defined in **'Patches.yml'** file . See [Patch & Extension Guide] for more details.

## Quick Actions

- **``Load Source``**<br>
  Loads the application specified as Source & populates the Patch List. Also loads the scripts if not done already.
  
- **``Select Recommended``**<br>
  Select Patches marked as **'Recommended'**.
  
- **``Select Previous``**<br>
  Select Patches used in a previous session (available in **'LastSession.yml'**).
  
- **``Apply Patches``**<br>
  Apply all selected patches on the loaded app and save the output to 'Target' path.
  
- **``Load Scripts``**<br>
  Load all changed/modified QJS scripts (since last time they were loaded) provided under **'Scripts'** folder hierarchy (except for **'Init'**).

## Footer

- **``Style``**<br>
  Set the style i.e. Colors & Fonts (specified via YAML file) for the tools. A Default style is provided in-built as well as the style file for Dark Mode.<br>
  See [Writing Style Files](Style-File) for more details. Any changes are common to both GUIs and gets saved in **'Settings.yml'**.
  
- **``Discord button``**<br>
  Opens the invite link for the WARP discord server.
  
- **``Github button``**<br>
  Opens the Github page for WARP.
  
- **``Info button``**<br>
  Opens an about dialog with some info about the tool.
  
- **``Language``**<br>
  Set the language (specified via YAML file) for the tools. English is provided in-built as a Default.<br>
  See [Language File](Language-File) for more details. Any changes are common to both GUIs and gets saved in **'Settings.yml'**.

## Drawers

In addition to the above, there are two side drawers provided which you can open either by swiping or using the buttons at the top.

On the left, you have the Actions ![actns](../raw/base/Images/actns_a.png) Drawer.

<img src = "../raw/base/Images/Wiki/Actn_Drawer.png">

- Scripts

	- **``Load from 'Patches'``**<br>
	  Load all QJS files provided in the **'Scripts/Patches'** folder.
	  
	- **``Load from 'Extensions'``**<br>
	  Load all QJS files provided in the **'Scripts/Extensions'** folder.
	  
	- **``Load from 'Support'``**<br>
	  Load all QJS files provided in the **'Scripts/Support'** folder.
	
	- **``Load All Scripts``**<br>
	  Load all QJS files provided in the aforementioned 3 folders.
	
	- **``Show Script Window``**<br>
	  Display the window which allows you to run QJS code interactively. See more at [Script Window].
	  
- Refresh

	- **``Refresh Languages``**<br>
	  Refresh the list of languages provided via YAML files in the **'Languages'** folder.
	  
	- **``Refresh Styles``**<br>
	  Refresh the list of styles provided via YAML files in the **'Styles'** folder.
	  
	- **``Load Extensions``**<br>
	  Load/reload the list of Extensions from **'Extensions.yml'** file. All of them will get added to the right-side drawer.

- Session

	- **``Load Session file``**<br>
	  Load a previously saved session YAML file. See [Session File] for more details.
	  
	- **``Save Session file``**<br>
	  Save the current session to a YAML file. See [Session File] for more details.

On the right, you have the Extensions ![extns](../raw/base/Images/extns_a.png) Drawer.

<img src = "../raw/base/Images/Wiki/Extn_Drawer.png">

- Extensions

	- **``Load Extensions``**<br>
	  Identical to the one in the Actions drawer.
	  
	- **``\<any extensions added\>``**<br>
	  See [Patch & Extension Guide] for more details.

The timestamp on the title reflects the latest update (i.e. last commit time). If you remove or mess up the .git folder the timestamp might not appear.

[Patch & Extension Guide]: Patch-Extn-Guide
[Session File]: Session-File
[Script Window]: Script-Window