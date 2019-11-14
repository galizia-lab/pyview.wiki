# List of flags
| | | | |
| --- | --- | --- | --- |
| [SO_bgColor](Overview-flags#so_bgcolor)| [SO_cutborder](Overview-flags#so_cutborder)| [SO_fgColor](Overview-flags#so_fgcolor)| [SO_fontName](Overview-flags#so_fontname)|
| [SO_indiScale](Overview-flags#so_indiscale)| [SO_indiScale3factor](Overview-flags#so_indiscale3factor)| [SO_individualScale](Overview-flags#so_individualscale)| [SO_lowerThreshPositiveResps](Overview-flags#so_lowerthreshpositiveresps)|
| | | | |
| | | | |
| | | | |
| | | | |


# SO_bgColor

### What does it do?
Indicates the color of border of overviews and tapestries. 

**Default value:** w (white)

### What values can it take?

A string value. See [here](https://matplotlib.org/3.1.0/tutorials/colors/colors.html) for valid values for colors.


### Are values expected to be in specific units?
No

### Special Notes
None

# SO_cutborder

### What does it do?
specifies the number of pixels to exclude on all sides of of the overview frame. 

**Default value:** 0

### What values can it take?

A positive integer value.


### Are values expected to be in specific units?
No

### Special Notes
None

# SO_fgColor

### What does it do?
Indicates the color of annotations to be added onto to overviews and tapestries. 

**Default value:** k (black)

### What values can it take?

A string value. See [here](https://matplotlib.org/3.1.0/tutorials/colors/colors.html) for valid values for colors.


### Are values expected to be in specific units?
No

### Special Notes
None

# SO_fontName

### What does it do?
Indicates the name of the system font to use when adding colorbar to overviews. E.g.: 'DejeVuSans'. Use 'None' for a default internal font

**Default value:** None

### What values can it take?

A string value. VIEW tries to find a font file with the specified name and either `.ttf` or `.otf` extension.

- On Linux, you can open a terminal and issue the command `fc-list` to get a list of system font files. 
- On Windows, you can open `Fonts Settings` (Control Panel->Personalization->Fonts) and click on a font to see its font file name.
- On Mac, you can find font file names using `Font Book` (not tested)

### Are values expected to be in specific units?
No

### Special Notes
None

# SO_indiScale

### What does it do?
deprecated since v0.4, use SO_individualScale instead.

**Default value:** 

### What values can it take?

deprecated since v0.4, use SO_individualScale instead.


### Are values expected to be in specific units?
No

### Special Notes
None

# SO_indiScale3factor

### What does it do?
Defines the central area to use when SO_individualScale=3. If it is set to 0.2, the central area is the part of the frame that remains after excluding 20% of frame width on left and right; and 20% of frame height on the top and bottom.

**Default value:** 0.2

### What values can it take?

A number between 0 and 0.5


### Are values expected to be in specific units?
No

### Special Notes
Related flags: [SO_individualScale](Overview-flags#so_individualscale)

# SO_individualScale

### What does it do?
Specifies the method for choosing the upper and lower limit of values of the overview frame. In other words, specifies the data values that are to correspond to the bottom-most and top-most color of the colormap. 

**Default value:** 0

### What values can it take?

An integer value. Valid values are:

- 0 or 1: lower end is set to the value of the flag 'scalemin' and the upper end to the value of the flag 'scalemax'
- 2: lower end is set to the minimum value of the entire overview frame, where 'minimum' is interpreted based on the the flag 'SO_percentileScale'. Similarly, the upper end is set to the maximum value of the entire movie.
- 3: Similar to when 2, but the minimum and maximum values are calculated using a central region of the overview frame defined by the flag 'SO_indiScale3factor'
- 4: lower end is set to the flag 'scalemin', upper end is set as when 2.
- 5: lower end is set to the minimum of the region defined by the mask contained in the associated '.Area' or '.area.tif' file in the folder 'Coor'. Similarly the upper end is set to the maximum of the region.
- 6: lower end is set to the value of the flag 'scalemin', the upper end is set as in when 5


### Are values expected to be in specific units?
No

### Special Notes
Related flags: [SO_indiScale3factor](Overview-flags#so_indiscale3factor), [SO_percentageScale](Overview-flags#so_percentagescale), [SO_percentageValue](Overview-flags#so_percentagevalue)

# SO_lowerThreshPositiveResps

### What does it do?
Indicates a lower threshold, which is applied to the data indicated in [SO_thresholdOn](Overview-flags#so_thresholdon). Pixels with values higher than this threshold will be colorized. Ignored if [SO_thresholdOn](Overview-flags#so_thresholdon) is 'none'

**Default value:** a0

### What values can it take?

A string value. Absolute and relative thresholds can be specified for this flag. 
- For absolute thresholds use the format 'axxxx'. E.g.: 'a956.56', in which case all pixels with value higher than 956.56 will be colorized.
- For relative threholds use the format 'ryyyy'. E.g.: 'r34.56', in which case all pixels with values in the range 34.56%-100% of the data range will be colorized.


### Are values expected to be in specific units?
No

### Special Notes
Related flags: [SO_thresholdOn](Overview-flags#so_thresholdon)