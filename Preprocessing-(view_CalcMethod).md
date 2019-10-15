## Flag view_CalcMethod
The flag `view_CalcMethod` defines how signals are calculated from the raw data, i.e. how the variable 'sig1' is calculated from 'raw1'. Some are very simple formulas, some more complex. For example, '0' places raw1/1000 into sig1, i.e. scales down raw fluoroscence values. '3' is a plain deltaF/F, '4' a plain ratio. Here is a brief description of the most important value settings for this flag:
* '0': `sig1 = raw1 / 1000`
* '3': `sig1 = deltaF/F`, with background subtraction
* '4': `sig1 = raw1/raw2`
* '3xyy': family of methods to calculate deltaF/F, which includes a filter correcting for lateral light scattering (spatial extent of yy µm), and a bleach and/or noise correction option (x). 
* '4xyy': family of methods to calculate ratio signals, which includes a filter correcting for lateral light scattering (spatial extent of yy µm), and a bleach and/or noise correction option (x). 
* '5xyy': family of methods to calculate corrected raw data, which includes a filter correcting for lateral light scattering (spatial extent of yy µm), and a bleach and/or noise correction option (x). Check calcsigall3000.pro for details.

## Flags affecting calculation of signals
### LE_StartBackground
This flag specifies the frame number at the beginning of the interval used for calculating baseline Fluorescence.

### LE_PrestimEndBackground
This flag specifies the number of frames between the end of the interval for calculating baseline Fluorescence and the onset of the first stimulus application.

**NOTE:** For correct calculation of baseline Fluorescence, the onset of the first stimulus application has to be correctly set in the measurement list file ([guide](Specifying-stimulus-on-off-times)) in addition to setting these two flags correctly.