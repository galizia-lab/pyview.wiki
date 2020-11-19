## Artifact Correction of Raw Data
| | | | |
| --- | --- | --- | --- |
|[LE_BleachCorrMethod](Artifact-Correction-Flags#le_bleachcorrmethod)|[LE_BleachCutBorder](Artifact-Correction-Flags#le_bleachcutborder)|[LE_BleachExcludeArea](Artifact-Correction-Flags#le_bleachexcludearea)|[LE_BleachExcludeStimulus](Artifact-Correction-Flags#le_bleachexcludestimulus)|
|[LE_BleachStartFrame](Artifact-Correction-Flags#le_bleachstartframe)|[LE_LogExcludeSeconds](Artifact-Correction-Flags#le_logexcludeseconds)|[LE_LogInitialFactor](Artifact-Correction-Flags#le_loginitialfactor)||
|[LE_ScatteredLightFactor](Artifact-Correction-Flags#le_scatteredlightfactor)|[LE_ScatteredLightRadius](Artifact-Correction-Flags#le_scatteredlightradius)|||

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
None

# LE_BleachCutBorder
### What does it do?
This flag indicates the percentage of pixels to exclude along the border when not using AREA file.

**Default value:** 20

### What values can it take?
Integer values

### Are values expected to be in specific units?
Yes, number of pixels.

### Special Notes
Noone

# LE_BleachExcludeArea
### What does it do?
If True, function fitting for bleach correction will exclude pixels outside AREA mask, if an appropriate AREA file is found

**Default value:** True

### What values can it take?
Boolean values

### Are values expected to be in specific units?
No

### Special Notes
None

# LE_BleachExcludeStimulus
### What does it do?
If True, function fitting for bleach correction will exclude stimulus frames. Stimulus frames are defined to begin at the end of background and they end based on [LE_LogExcludeSeconds](Artifact-Correction-Flags#le_logexcludeseconds).

**Default value:** True

### What values can it take?
Boolean values

### Are values expected to be in specific units?
No

### Special Notes
None

# LE_BleachStartFrame
### What does it do?
This flag indicates the number of frames to exclude from the beginning of a measurement when fitting functions for bleach correction

**Default value:** 2

### What values can it take?
Integer values

### Are values expected to be in specific units?
Yes, number of frames

### Special Notes
None

# LE_LogExcludeSeconds
### What does it do?
This flag indicates the number of seconds after the end of background to exclude when fitting functions for bleach correction

**Default value:** 0

### What values can it take?
Integer values

### Are values expected to be in specific units?
Yes, number of frames

### Special Notes
None

# LE_LogInitialFactor
### What does it do?
This flag indicates factor by which all frames up to the end of background are up-weighted when fitting functions for bleach correction

**Default value:** 1

### What values can it take?
Float

### Are values expected to be in specific units?
No

### Special Notes
None

# LE_ScatteredLightFactor
### What does it do?
This flag indicates the strength of scattered light correction to be applied. 

**Default value:** 0

### What values can it take?
Float
 - 0 turns off correction
 - 1 applied full strength correction

### Are values expected to be in specific units?
No

### Special Notes
None


# LE_ScatteredLightRadius
### What does it do?
This flag indicates the radius of the scattered light correction to be applied in micrometers

**Default value:** 50

### What values can it take?
Float

### Are values expected to be in specific units?
yes, in micrometers

### Special Notes
None