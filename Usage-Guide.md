# Usage Guide

This Guide helps you familiarize yourself with the 3 tools being provided in this package.

## Table of Contents

- [Initial Steps](#initial-steps)
- [Using Main GUI](#using-main-gui)
- [Using Console](#using-console)
- [Using Test Bench](#using-test-bench)

<br>

## Initial Steps

1. Clone the Repository
   ```text
   git clone https://github.com/Neo-Mind/WARP.git --branch <branch name> --single--branch
   ```
   For e.g. you can use the **'rock-win32'** branch for use in Windows Environment containing Scripts for RO client.

2. Go to the OS-specific directory inside the cloned repo. For e.g. it will be `win32` for Windows.

3. Launch the tool you want and you are ready.

<br>

## Using Main GUI

For Windows, it is available as **WARP.exe** inside the `win32` folder.

<img src = "https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/Main/Interface.png"><br>

A typical workflow with the Main GUI is as follows:

1. Load the **`Source`** app.

   You can either type in the full path OR use the browse button to select the exe and click **`Load Source`**
   
   Alternatively you can also drag & drop the exe on the tool for it to get loaded. If you drop the file in the **`Source`** box, only the path is set.

2. Select the Patches you want.

3. Some of the Patches ask for specific [inputs from you](Input-Dialog), so provide them as well.

4. Once you are ready click **`Apply Patches`** to create the **`Target`**.

<br>

In case you are interested in Extensions instead:

1. Open the Extensions drawer either by clicking ![extns](https://raw.githubusercontent.com/Neo-Mind/WARP/base/Images/extns_a.png) OR swiping left from the right edge.

2. Click **`Load Extensions`** if your extension is not present. The drawer would need to be opened again in this case.

3. Load the **`Source`** app if you need something from it, which is usually the case.

4. Click the Extension you want and it will run.

5. Similar to **Patches**, sometimes Extensions also expect specific [inputs from the user](Input-Dialog), so you need to provide those.

6. Once completed either a message pops up OR it can open a generated file instead.

Refer [Main GUI](Main-GUI) for further details about the interface.

<br>

## Using Console

Console is essentially a minimalist version of Main GUI and can solely be used for patching (as of now).<br>
You need a [Session File](Session-File) ready with you. 

For Windows, the tool is available as **WARP_console.exe** inside the `win32` folder. It is invoked as :
```text
<path to WARP repo>/win32/WARP_console.exe -using <session path> [-from <source path>] [-to <target path>] [-language <language name>]
```
<br>

Refer [Console](Console) for further details.

<br>

## Using Test Bench

For Windows, it is available as **WARP_bench.exe** inside the `win32` folder.

<img src="https://raw.githubusercontent.com/Neo-Mind/Wikages/base/WARP/TestBench/Interface.png">

A typical workflow with the Test Bench is as follows:

- In the **Patches** tab, Click **`Get Patches`** and select those which you wish to test.

- In the **Extensions** tab, Click **`Get Extensions`** and select those which you wish to test.

- In the **Testers** tab, Specify **`Test Dir`** containing the test applications.

- Click **`Get Exes`** and select the applications you wish to use for testing.

- Finally, click **``Run Test``** or press ***Ctrl+T*** to perform the tests.  
 If you need to interrupt the run press ***Ctrl+Q***.

- The UI will automatically switch to the **Results** tab and you can view the **Output** section to see the test results.

In case you wish to perform any script evaluations you can do so in the **`Script Editor`** section underneath **`Output`**.

It's results also get sent to the **`Output`** section.

Refer [Test Bench](Test-Bench) for further details.