## Artifact Correction of Raw Data
| | | | |
| --- | --- | --- | --- |
|[LE_BleachCorrMethod](Artifact-Correction-Flags#le_bleachcorrmethod)|[LE_BleachCutBorder](Artifact-Correction-Flags#le_bleachcutborder)|[LE_BleachCutBorder](Artifact-Correction-Flags#le_bleachcutborder)|[LE_BleachExcludeArea](Artifact-Correction-Flags#le_bleachexcludearea)|
|[LE_StartBackground](Artifact-Correction-Flags#le_startbackground)|[LE_PrestimEndBackground](Artifact-Correction-Flags#le_prestimendbackground)|||

# LE_BleachCorrMethod
### What does it do?
This flag indicates the method for correcting bleaching artifacts. 

**Default value:** None

### What values can it take?
String values, Possible values:

 - None: bleaching artifacts are not corrected
 - log_uniform: fluorescence relative to background is assumed to follow the same exponential function for all pixels.
 - log_pixelwise: fluorescence relative to background is assumed to follow different exponential functions for different pixels

### Are values expected to be in specific units?
No

### Special Notes
TODO

# LE_BleachCutBorder
### What does it do?
This flag indicates the percentage of pixels to exclude along the border when not using AREA file.

**Default value:** 20

### What values can it take?
Integer values

### Are values expected to be in specific units?
Yes, number of pixels.

### Special Notes
TODO

# LE_BleachExcludeArea
### What does it do?
If True, function fitting for bleach correction will exclude pixels outside AREA mask, if an appropriate AREA file is found

**Default value:** True

### What values can it take?
Boolean values

### Are values expected to be in specific units?
No

### Special Notes
TODO

# LE_BleachExcludeStimulus
### What does it do?
If True, function fitting for bleach correction will exclude stimulus frames. Stimulus frames are defined to begin at the end of background and they end based on LE_LogExcludeSeconds.

**Default value:** True

### What values can it take?
Boolean values

### Are values expected to be in specific units?
No

### Special Notes
TODO

# LE_BleachStartFrame
### What does it do?
This flag indicates the number of frames to exclude from the beginning of a measurement when fitting functions for bleach correction

**Default value:** 2

### What values can it take?
Integer values

### Are values expected to be in specific units?
Yes, number of frames

### Special Notes
TODO

# LE_LogExcludeSeconds
### What does it do?
This flag indicates the number of seconds after the end of background to exclude when fitting functions for bleach correction

**Default value:** 0

### What values can it take?
Integer values

### Are values expected to be in specific units?
Yes, number of frames

### Special Notes
TODO

# LE_LogInitialFactor
### What does it do?
This flag indicates factor by which all frames upto the end of background are up-weighted when fitting functions for bleach correction

**Default value:** 1

### What values can it take?
Float

### Are values expected to be in specific units?
No

### Special Notes
TODO

# LE_StartBackground
### What does it do?
This flag indicates the number of frames to exclude from the beginning of a measurement when calculating background. This flag along with LE_PrestimEndBackground and onset of first stimulus defines the range of frames to consider as background. These "background" frames are used for many purposes including the calculation of background fluorescence (as in F of deltaF/F).

### What values can it take?
Integer values.

### Are values expected to be in specific units?
Number of frames

### Special Notes
Related flag: [LE_PrestimEndBackground](#le_prestimendbackground)

# LE_PrestimEndBackground
### What does it do?
This flags indicates the number of frames between the end of "background" frames and stimulus onset. This flag along with LE_PrestimEndBackground and onset of first stimulus defines the range of frames to consider as background. These "background" frames are used for many purposes including the calculation of background fluorescence (as in F of deltaF/F).

### What values can it take?
Integer values.

### Are values expected to be in specific units?
Number of frames

### Special Notes
Related flag: [LE_StartBackground](#le_startbackground)