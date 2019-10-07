# Note about YML files and flags
The first thing required for running VIEW is a YML flags file. YML files are meant to contain useful combinatinos of VIEW settings. They are formatted in [YAML](https://en.wikipedia.org/wiki/YAML) and contains one flag per line as follows:

```
batchmode: False
view_loadExp: 3
# e.g. 3 for single wavelength TILL, 4 for FURA TILL, 20 for confocal ZEISS
view_CalcMethod: 3900
......
......
```

**Important**: 
  * A space is necessarily required after the colon on every line.
  * The flag definitions in CSV format can be found [here](https://git.uni-konstanz.de/galizia/idl_python_translate/blob/master/idlview/flags_definition/flags_definition.csv).
  * You could add comments, starting with a #. However, in view, you can save all flag settings to the yml file, and that overwrites the .yml file with a version that does not contain the comments any more. 