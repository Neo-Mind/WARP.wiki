# Settings File
Tool Settings are saved under the name **``Settings.yml``** which has the following format. 

```yaml
Language: <custom language name or Default (ENG)>
Style: <custom style name or Default>
LastApplied:
  SrcExe: <Source path used for the last session. Only set if you run 'Apply Patches'. Same as 'from' in 'LastSession.yml'>
  TgtExe: <Target path used for the last session. Only set if you run 'Apply Patches'. Same as 'to' in 'LastSession.yml'>
LastTestDir: <Only used by 'Tester GUI'. Last directory used for loading test applications>
```

- This file is auto-generated the first time you run any of the 3 tools.
- All the keys are optional.
- The **SrcExe** & **TgtExe** values are used for filling the **'Source'** and **'Target'** fields automatically upon launch.
- Similarly **LastTestDir** automatically fills the **'Test Dir'** field in [Tester GUI].
- **Language** and **Style** fields are used for setting up the initial language & style for both [Main GUI] & [Tester GUI].
- [Console](Console) also uses the Language unless overridden with **-language** argument.
