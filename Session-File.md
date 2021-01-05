# Session File

Sessions are comprised of patch selections & corresponding user inputs with optional Source & Target application paths. They are saved as YAML files with the following format.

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
        display: <its representative string which varies based on 'DataType'>
    
    varname2:
        data: <hex sequence>
        display: <rep string>
    
#   etc.
```

- All the main keys are optional apart from **patches**.
- Names specified in **patches** need to match up with the name (not the title) defined in **'Patches.yml'**. See [Patch & Extension Guide](Pat-Extn-Guide) for details.
