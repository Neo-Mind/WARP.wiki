# Test Bench

The Test Bench serves as a helpful tool for batch testing of patches & extensions across several tester apps.<br>
For Windows, it is available as **WARP_bench.exe** under the **'win32'** folder.<br>
Since there is a lot of information needed, the interface is logically divided into 4 tabs.
The first 3 are more or less similar and serve to select the inputs for running tests.

## **Patches**

This tab is mostly identical to [Main GUI](Main-GUI) apart from the additions in the **Quick Actions** list.<br>
  
<img src = "../raw/base/Images/Wiki/TestBench_Patches.png">

- **``Run Test``**<br>
  Runs the test using the selected Patches/Extensions and selected Tester apps. If no tester is selected the tab automatically switches to **'Testers'** tab.

- **``Get Patches``**<br>
  Populates the list of patches defined in **'Patches.yml'**.
  
- **``Clear Selected``**<br>
  Clears current selection of patches.
  
- **``Select Visible``**<br>
  Select all visible patches (after filtering).

- **``Select Recommended``**<br>
  Select Patches marked as **'Recommended'**.

- **``Load Scripts``**<br>
  Load all changed/modified QJS scripts (since last time they were loaded) provided under **'Scripts'** folder hierarchy (except for **'Init'**).

Along with these **Quick Actions**, you can also see Filtering & Sorting options to help select specific Patches easily.
These are present in **Extensions** & **Testers** tabs as well.<br>
The **Filter Expression** is treated as a case insensitive regular expression.
  
## **Extensions**

<img src = "../raw/base/Images/Wiki/TestBench_Extensions.png">

- **``Run Test``**<br>
  Same as the one in **Patches** tab.

- **``Get Extensions``**<br>
  Populates the list of extensions defined in **'Patches.yml'**.
  
- **``Clear Selected``**<br>
  Clears current selection of extensions.
  
- **``Select Visible``**<br>
  Select all visible extensions (after filtering).
  
- **``Load Scripts``**<br>
  Same as the one in **Patches** tab.
	
## **Testers**

<img src = "../raw/base/Images/Wiki/TestBench_Testers.png">

- **Test Dir**<br>
  Specify the folder to pick the tester apps from.

- **``Run Test``**<br>
  Same as the one in **Patches** tab.

- **``Get Exes``**<br>
  Populates the list with exe names from the **Test Dir**.

- **``Clear Selected``**<br>
  Clears current selection of apps.

- **``Select Visible``**<br>
  Select all visible app names (after filtering).

- **``Load Scripts``**<br>
  Same as the one in **Patches** tab.

## **Results**

This tab contains 2 vertically resizable sections divided by a splitter similar to [Script Window]. Each section contains **Quick Actions** relevant to that section.<br>
<img src = "../raw/base/Images/Wiki/TestBench_Results.png">

- **Output**<br>
	- All the test run results get reported here. 
	- Similarly the results of Script Editor's **Evaluate** as well as any **console.\*** function outputs also get reported here.
	- The results are reported with proper coloring to distinguish between regular messages, Infos, Errors & Warnings (all of the colors are configurable in the **Style**).
	- To quickly access a line you can make use of the **'Find'** bar below.
  
- **Script Editor**<br>
	- Identical to the Editor in [Script Window]. Useful to interactively **Evaluate** QJS code.
	- You may need to use **Warp.LoadExe** function to load the appropriate tester first. See [Warp Object](Warp-Object) for details.
	- You also have the option of changing the font size of the editor.

Apart from these, We have the following elements which are more or less similar to their counterparts in [Main GUI](Main-GUI).

## Header

- **Selected Patches**<br>
  Shows the count of currently selected patches for testing.

- **Selected Extensions**<br>
  Shows the count of currently selected extensions for testing.

- **Selected Exes**<br>
  Shows the count of currently selected tester exes.
	
## Footer

- **``Style``**<br>
  Set the style i.e. Colors & Fonts (specified via YAML file) for the tool. A Default style is provided in-built as well as the style file for Dark Mode.<br>
  See [Style File](Style-File) for more details. Any changes are common to both GUIs and gets saved in **'Settings.yml'**.
  
- **``Discord button``**<br>
  Opens the invite link for the WARP discord server.
  
- **``Github button``**<br>
  Opens the Github page for WARP.
  
- **``Info button``**<br>
  Opens an about dialog with some info about the tool.
  
- **``Language``**<br>
  Set the language (specified via YAML file) for the tool. English is provided in-built as a Default.<br>
  See [Language File](Language-File) for more details. Any changes are common to both GUIs and gets saved in **'Settings.yml'**.

## Actions Drawer (Left-side)

Can be opened by either clicking the ![actns](../raw/base/Images/actns_a.png) button or swiping right from the left edge.

<img src = "../raw/base/Images/Wiki/TestBench_Actn_Drawer.png">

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
		
- Session

	- **``Load Session file``**<br>
	  Load a previously saved session YAML file. See [Session File] for more details.
	
	- **``Save Session file``**<br>
	  Save the current session to a YAML file. See [Session File] for more details.

- Patches

	- **``Select Previous``**<br>
	  Select Patches used in a previous session (available in **'LastSession.yml'**).
	
	- **``Select Recommended``**<br>
	  Select Patches marked as **'Recommended'**.

The timestamp on the title reflects the latest update (i.e. last commit time). If you remove or mess up the .git folder the timestamp might not appear.

[Script Window]: Script-Window