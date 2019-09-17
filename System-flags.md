# batchmode
### What does it do?
This flags indicates a choice between interactive mode and batchmode. 

### What values can it take?
Boolean values. Valid values for True are: ("TRUE", "True", "true", "1") and valid values for False are: ("False", "FALSE", "false", "0").

### Are values expected to be in specific units?
No.

### Special Notes
None

# colortable
### What does it do?
This flags indicates the colormap VIEW will use to colorize images or movies.

### What values can it take?
It can take integer or string values.
 - **When integer**: indicates an IDL_style color table to use. Valid values are: 11-14. Values are 12-14 self-programmed rainbows.
 - **When string**: must be the name of a [matplotlib colormap](https://matplotlib.org/tutorials/colors/colormaps.html)

### Are values expected to be in specific units?
No.

### Special Notes
When integer, this additionally specifies foreground and background colors VIEW will use to add annotations to images and movies. They will only be used if [mv_bgColor](Movie-flags#mv_bgColor) and [mv_fgColor](Movie-flags#mv_fgColor) are not specified or are invalid.