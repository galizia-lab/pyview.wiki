# List of Flags
| | | | |
| --- | --- | --- | --- |
|[MotherOfAllFolders](Paths-flags#Motherofallfolders)|[STG_Datapath](Paths-flags#stg_datapath)|[STG_OdorInfoPath](Paths-flags#stg_odorinfopath)|[STG_OdormaskPath](Paths-flags#stg_odormaskpath)|
|[STG_OdorReportPath](Paths-flags#stg_odorreportpath) |[STG_MoveCorrPath](Paths-flags#stg_movecorrpath) | | |


# MotherOfAllFolders
### What does it do?
This flags indicates the project directory for data analysis

### What values can it take?
String values containing the full path of the project directory

### Are values expected to be in specific units?
No.

### Special Notes
None

# STG_Datapath
### What does it do?
This flags indicates folder containing raw data

### What values can it take?
A string value containing either the full path of the directory or it's path relative to [MotherOfAllFolders](#Motherofallfolders)

### Are values expected to be in specific units?
No.

### Special Notes
None


# STG_OdorInfoPath
### What does it do?
This flags indicates the folder for measurement list files

### What values can it take?
A string value containing either the full path of the directory or it's path relative to [MotherOfAllFolders](#Motherofallfolders)

### Are values expected to be in specific units?
No.

### Special Notes
None

# STG_OdormaskPath
### What does it do?
This flags indicates the folder containing the rois and masks for the project.

### What values can it take?
A string value containing either the full path of the directory or it's path relative to [MotherOfAllFolders](#Motherofallfolders)

### Are values expected to be in specific units?
No.

### Special Notes
None

# STG_OdorReportPath
### What does it do?
This flags indicates the folder where VIEW writes its outputs (movies/tapestries/GloDataMix csvs)

### What values can it take?
A string value containing either the full path of the directory or it's path relative to [MotherOfAllFolders](#Motherofallfolders)

### Are values expected to be in specific units?
No.

### Special Notes
None

# STG_MoveCorrPath
### What does it do?
This flags indicates the folder where VIEW writes movement correction related files: results of movement correction experiments, movement-corrected-data.

### What values can it take?
A string value containing either the full path of the directory or it's path relative to [MotherOfAllFolders](#Motherofallfolders)

### Are values expected to be in specific units?
No.

### Special Notes
None