# Console

Sometimes, you just want to quickly apply patches and don't care for launching a GUI. In this case you can utilize the Console version of WARP.<br>
Console is a bare bones version of the [Main GUI](Main-GUI) with just enough contents for adding patches & generating output exes.

For Windows, the tool is available as **WARP_console.exe** under the **'win32'** folder.<br>

Since there is no GUI, the tool needs a [Session File](Session-File) as mandatory input for specifying the desired patches & corresponding inputs.<br>
Even the Source & Target exes can also be picked up from this file if desired.

<img src = "../raw/base/Images/Wiki/Console.png">

- **using**<br>
  Mandatory session file to retrieve the patches to be selected & corresponding inputs from.
  
- **from**<br>
  Optionally specify the source path. If none provided it is also retrieved from the session file.
  
- **to**<br>
  Optionally specify the target path. If none provided it is also retrieved from the session file or uses the default source suffixed with **_patched** if session also doesnt have a target.
  
- **language**<br>
  Optionally specify the language to use while displaying messages in the terminal. English is used if the **'\<name\>.yml'** is not present in **'Languages'** folder.
