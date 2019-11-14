# List of flags
| | | | |
| --- | --- | --- | --- |
| [SO_bgColor](Overview-flags#so_bgcolor)| [SO_cutborder](Overview-flags#so_cutborder)| [SO_fgColor](Overview-flags#so_fgcolor)| [SO_fontName](Overview-flags#so_fontname)|
| | | | |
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
Indicates the name of the system font to use when adding colorbar to overviews. E.g.: 'DejeVuSans'. Use 'None' for default font

**Default value:** None

### What values can it take?

A string value. VIEW tries to find a font file with the specified name and either `.ttf` or `.otf` extension.

On Linux, you can open a terminal and issue the command `fc-list` to get a list of system font files.

On Windows, you can open `Fonts Settings` (Control Panel->Personalization->Fonts) and click on a font to see its font file name.

On Mac, you can find font file names using `Font Book` (not tested)

### Are values expected to be in specific units?
No

### Special Notes
None

