# List of Flags
| | | | |
| --- | --- | --- | --- |
| [view_labelColumns](Loading-data-flags#view_labelcolumns) | [view_loadExp](Loading-data-flags#view_loadExp)| |||


# view_labelColumns
### What does it do?
Specified columns of the measurement list that will be concatenated to the internal label of measurements in VIEW. For possible column names, see the entries of the column "LST Name" in the file `view/flags_and_metadata_definitions/metadata_definition.csv` of the repository

**Default value:** ('Measu',)

### What values can it take?
Comma separated string enclosed in curved brackets. E.g.: ('Odour','OConc')

### Are values expected to be in specific units?
No.

### Special Notes
The resulting label will be used as the default label when transferring data to ILTIS, for window titles for overviews created from the GUI and as movie and trace names when exported.

# view_loadExp
### What does it do?
This flags indicates the setup and recording procedure of the measurement

**Default value:** 3

### What values can it take?
Integer indicating the setup used for acquiring data. Valid values are: 
0 : old setup
1 : Visicam
2 : confocal
3 : TILL photonics single wavelength
4 : TILL photonics dual wavelength (FURA)
20 : ZEISS multiphoton data

### Are values expected to be in specific units?
No.

### Special Notes
None