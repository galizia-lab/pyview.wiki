# List of Flags
| | | | |
| --- | --- | --- | --- |
|[view_CalcMethod](Signal-calculation-Flags#view_calcmethod)||||


# view_CalcMethod
### What does it do?
This flags indicates the procedure VIEW uses to apply corrections (bleach/shift/movement corrections) to raw data and to calculate signals (E.g.: delta F/F or FURA ratio).

**Default:** 3900

### What values can it take?
Integer values.

* 0: `sig1 = raw1 / 1000`
* 3: `sig1 = deltaF/F`, with background subtraction
* 4: `sig1 = raw1/raw2`
* 3xyy: family of methods to calculate deltaF/F, which includes a filter correcting for lateral light scattering (spatial extent of yy µm), and a bleach and/or noise correction option (x). Use 36yy to enable bleach correction and 39yy to disable bleach correction.
* 4xyy: family of methods to calculate ratio signals, which includes a filter correcting for lateral light scattering (spatial extent of yy µm), and a bleach and/or noise correction option (x). Use 46yy to enable bleach correction and 49yy to disable bleach correction.
* 5xyy: family of methods to calculate corrected raw data, which includes a filter correcting for lateral light scattering (spatial extent of yy µm), and a bleach and/or noise correction option (x). Use 56yy to enable bleach correction and 59yy to disable bleach correction.

Integer indicating the method used for calculating a biologically relevant signal from raw movie data. See calcsigmaster3000 for detailed settings. Examples are:

| Setting      | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |Comments|
|---           |---|---|---|---|---|---|---|---|---|---|---     |
| alPerimeter  | + | + | + | + | - | - | - | - | C | - |with 8 bleaching is in coordinates only (variable: CoorPerimeter)|
| excludeStim  | - | + | - | + | - | + | - | + | - | - |exclude stimulus is obsolete - controled by LE_BleachStartFrame group|
| AddNoise     | - | - | + | + | - | - | + | + | - | - | |
| No Bleach    | - | - | - | - | - | - | - | - | - | + | |
| Air Bleach   | - | - | - | - | - | - | - | - | + | - | correct with bleach parameters taken from air trial|

Notes:
1. family 3xyy (deltaF/f) and 4xyy (ratio) uses x for bleach correction settings, and yy for scattered light correction
2. set to 3 for no calculation (original data) 

### Are values expected to be in specific units?
No.

### Special Notes
None

# LE_PrestimEndBackground
### What does it do?
This flags indicates the number of frames between the end of "background" frames and stimulus onset. This flag along with LE_StartBackground and onset of first stimulus defines the range of frames to consider as background and used many purposes including the calculation of background flourescence (as in F of deltaF/F).

### What values can it take?
Integer values.

### Are values expected to be in specific units?
Number of frames

### Special Notes
Related flag: LE_StartBackground

# LE_StartBackground
### What does it do?
This flag indicates the number of frames to exclude from the beginning of a measurement when calculating background. This flag along with LE_PrestimEndBackground and onset of first stimulus defines the range of frames to consider as background. These "background" frames are used for many purposes including the calculation of background fluorescence (as in F of deltaF/F).

### What values can it take?
Integer values.

### Are values expected to be in specific units?
Number of frames

### Special Notes
Related flag: LE_StartBackground
### What does it do?
This flags indicates the number of frames between the end of "background" frames and stimulus onset. This flag along with LE_StartBackground and onset of first stimulus defines the range of frames to consider as background. These "background" frames are used for many purposes including the calculation of background fluorescence (as in F of deltaF/F).

### What values can it take?
Integer values.

### Are values expected to be in specific units?
Number of frames

### Special Notes
Related flag: LE_PrestimEndBackground