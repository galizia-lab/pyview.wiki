A tapestry configuration file is a [YAML](https://en.wikipedia.org/wiki/YAML) file with a specific format. Here is an example:
```
row1:
  animal: animal1
  measus: [1, 3, 5, 7]
  flags:
    CTV_method: 22
    CTV_firstframe: 25
    CTV_lastframe: 30
    SO_individualScale: 2
  extra_formats: [tif]
row2:
  measus: [2, 4, 6, 8]
row3:
  measus: [5, 5, 5, 5]
```
Notes:
 - The name of each row, i.e., "row1", "row2" and "row3" in the above example, can be arbitrary text.
 - For the first row, an animal and a list of measus must be specified
 - For all other rows, one or more of "animal", "measus" and "flags" can be specified. If one of these is not specified, the values from the previous row is used.
 - Essentially, for each row, a different animal, a different set of measus and a different set of flags can be specified. Although, it is not necessary to specify all three. Atleast one is required.
- All overviews of a tapestry are saved as PNG files. The entry "extra_formats: [tif]" specifies that overviews must be additionally saved as uncompressed TIF files.
- **Important**: Specify the "extra_format" entry only when needed. Each tiff file can be a few hundreds of kB, but when generating many tapestries, it can add up and lead to a lot of waste of disk space. 