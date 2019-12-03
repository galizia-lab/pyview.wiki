# List of Flags
| | | | |
| --- | --- | --- | --- |
|[CTV_scalebar](Report-generation-flags#ctv_scalebar) | [CTV_firstframe](Report-generation-flags#ctv_firstframe)| [CTV_lastframe](Report-generation-flags#ctv_lastframe)| [CTV_Method](Report-generation-flags#ctv_method)| 
|[FilterSpaceFlag](Report-generation-flags#filterspaceflag)|[FilterSpaceSize](Report-generation-flags#filterspacesize) | [FilterTimeFlag](Report-generation-flags#filtertimeflag)|[FilterTimeSize](Report-generation-flags#filtertimesize)|
 |[scalemin](Report-generation-flags#scalemin) | [scalemax](Report-generation-flags#scalemax)|[RM_Radius](Report-generation-flags#rm_radius) |


# CTV_scalebar

### What does it do?
Specifies whether a scalebar is drawn next to an overview/movie frame

**Default value:** False

### What values can it take?

A boolean value (True/False).


### Are values expected to be in specific units?
No

### Special Notes
None

# CTV_firstframe

### What does it do?
Specifies a frame number, which is used as a parameter in CTV calculation.

**Default value:** 22

### What values can it take?

A positive integer value, i.e., a value in {1, 2, 3, ..}


### Are values expected to be in specific units?
No

### Special Notes
None

# CTV_lastframe

### What does it do?
Specifies a frame number, which is used as a parameter in CTV calculation.

**Default value:** 36

### What values can it take?

A positive integer value, i.e., a value in {1, 2, 3, ..}


### Are values expected to be in specific units?
No

### Special Notes
None

# CTV_Method

### What does it do?
Specifies the method for curve-to-value conversion. See [here](Using-ctvs) for more info.

**Default value:** 22

### What values can it take?

A positive integer value, i.e., a value in {1, 2, 3, ..}


### Are values expected to be in specific units?
No

### Special Notes
None

# FilterSpaceFlag

### What does it do?
Toggles on/off the spatial filter applied to sig1 before generating overview frames or movies

**Default value:** False

### What values can it take?

A boolean value (True/False).


### Are values expected to be in specific units?
No

### Special Notes
None

# FilterSpaceSize

### What does it do?
Specifies the standard deviation of the spatial gaussian filter applied to sig1 before creating overviews/movies. Only used if 'FilterSpaceFlag' is True

**Default value:** 3

### What values can it take?

A positive integer value


### Are values expected to be in specific units?
No

### Special Notes
None

# FilterTimeFlag

### What does it do?
Toggles on/off the temporal filter applied to sig1 before generating overview frames or movies

**Default value:** False

### What values can it take?

A boolean value (True/False).


### Are values expected to be in specific units?
No

### Special Notes
None

# FilterTimeSize

### What does it do?
Specifies the standard deviation of the temporal gaussian filter applied to sig1 before creating movies. Only used if 'FilterTimeFlag' is True

**Default value:** 3

### What values can it take?

A positive integer value


### Are values expected to be in specific units?
No

### Special Notes
None

# scalemin

### What does it do?
Specifies the lower limit for the data range used when generating overviews or exporting movies

**Default value:** 0

### What values can it take?

Any number


### Are values expected to be in specific units?
No

### Special Notes
Related flags: [scalemax](Report-generation-flags#scalemax), [mv_individualScale](Movie-flags#mv_individualscale), [SO_indivdualScale](Overview-flags#so_individualscale)


# scalemax

### What does it do?
Specifies the upper limit for the data range used when generating overviews or exporting movies

**Default value:** 1

### What values can it take?

Any number


### Are values expected to be in specific units?
No

### Special Notes
Related flags: [scalemin](Report-generation-flags#scalemin), [mv_individualScale](Movie-flags#mv_individualscale), [SO_indivdualScale](Overview-flags#so_individualscale)

# RM_Radius

### What does it do?
Specifies the size of glomeruli read from .coor file, used when marking ROIs on overviews and exporting glodatamixes

**Default value:** 5

### What values can it take?

Integer values greater than 0


### Are values expected to be in specific units?
Number of pixels

### Special Notes
Related flags: [SO_showROIs](Overview-flags#so_showrois)