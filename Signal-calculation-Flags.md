# view_CalcMethod
### What does it do?
This flags indicates the procedure VIEW uses to apply corrections (bleach/shift/movement corrections) to raw data and to calculate signals (E.g.: delta F/F or FURA ratio).

### What values can it take?
Integer indicating the method used for calculating a biologically relevant signal from raw movie data. See calcsigmaster3000 for detailed settings. Examples are:

| Setting      | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |Comments|
|---           |---|---|---|---|---|---|---|---|---|---|---     |
| alPerimeter  | + | + | + | - | - | - | - | - | C | - |with 8 bleaching is in coordinates only (variable: CoorPerimeter)|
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