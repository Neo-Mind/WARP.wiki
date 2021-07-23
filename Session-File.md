# Session File

Sessions are comprised of patch selections & corresponding user inputs with optional Source & Target application paths.

## General syntax

Sessions are saved as **YAML** files having the following syntax.

```yaml
from: <path to the source file>
to: <path to the target file>

patches:
    - firstName
    - secondName
#     etc.

inputs:
    varname1:
        data: <hex sequence>
        display: <its representative value which varies based on 'DataType'>

    varname2:
        data: <hex sequence>
        display: <rep value>

#   etc.
```

<br>

## Brief descriptions

- All the main keys are optional apart from **patches**.

- Names specified in **patches** need to match up with the name (not the title) defined in **'Patches.yml'**. 

See [Patch Guide](Writing-Patches) for details.

## Further reading

- [Usage Guide](Usage-Guide)