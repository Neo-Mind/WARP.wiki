# IExe

**IExe** is the class used to create the [Exe Object] internally. Therefore any instances of **IExe** will have the same functions & properties as **Exe**.

## Constructor

Its constructor takes the form.

- **new IExe([path])**  
  *Creates a new instance and loads the '.exe' file specified if any.*  
  <br>

Along with all the Properties & Functions mentioned for [Exe Object], there are 2 more which is of more use for IExe.

## Load/Unload

- **\<obj\>.Load(path)**
  *Loads the specified exe file. Any previously loaded files are unloaded automatically.*

  ***Returns**: `true` if successfully loaded else `false`  
  <br>

- **\<obj\>.Unload()**
  *Unloads file, if any present currently in the object.*  

[Exe Object](Exe-Object)