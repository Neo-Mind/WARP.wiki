# IExe

**IExe** is the class used to create [Exe Object](Exe-Object) internally. Therefore any instances of **IExe** will have the same functions as **Exe**.

## Constructor

Its constructor takes the form.

- **new IExe([path])**

  Creates a new instance and loads the '.exe' file if any specified.

## Load/Unload

You can also load the '.exe' file later (or perhaps use the same object to load a different file), using the **`<obj>.Load(path)`** function.

You can also unload a file using the **`<obj>.Unload()`** function.
