# Script Window

Script Window is an addon UI provided with [Main GUI](Main-GUI) for quick evaluations of **QJS** code.
<img src = "../raw/base/Images/Wiki/Script_Window.png">

To invoke it you can click on **`Show Script Window`** from Actions drawer or use the Shortcut **`Alt+W`**.

To hide the window you can press **`Alt+W`** again or press the **`Escape`** key or just click the close (**`X`**) button of the **Script Window**.

There are 2 sections (similar to the [Results Tab](Test-Bench#results) of TestBench) seperated by a splitter which can be dragged to resize the sections vertically.

## **Output**

When you click **Evaluate**, the result of the final piece of code gets reported here.

All the **console.\*** functions also use this section for displaying messages which proves helpful to see intermediate results during execution.

You can also use one of the [Debug Functions](Scripted-Functions#debug-functions) to display messages here.

## **Script Editor**

Name is self explanatory. It also provides Syntax highlighting for all comments, strings, numbers, known classes and known objects.

The highlighting can be extended to your own values, objects, classes & functions by making use of one of the [Syntax Identifiers](Scripted-Functions#syntax-identifiers)

**Nobody is perfect, so if you encounter some highlight issues please report them.**

You can also adjust the font size of the **Script Editor** with the provided Controls.