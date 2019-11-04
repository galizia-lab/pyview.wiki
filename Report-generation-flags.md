# List of Flags
[CTV_scalebar](Report-generation-flags#ctv-scalebar),[FilterSpaceFlag](Report-generation-flags#filterspaceflag), [FilterSpaceSize](Report-generation-flags#filterspacesize),[FilterTimeFlag](Report-generation-flags#filtertimeflag),[FilterTimeSize](Report-generation-flags#filtertimesize)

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