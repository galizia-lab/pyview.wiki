Based on typical VIEW workflows, the following folder structure is recommended. This would be the structure for a project and leads to easier reproducibility and archiving:

```
project directory (name is flexible, referred in VIEW as: MotherOfAllFolders)
│   
|    analysis1.yml
|    analysis2.yml
|    .............
|
└─── data (name is flexible, referred in VIEW as: STG_Datapath)
│    |   Animal 1 data file/folder
│    |   Animal 2 data file/folder
|    |  ........................
│   
└─── progs (name is flexible)
|    |   script 1
|    |   script 2
|    |   .......................
|
└─── lists (name is flexible, referred in VIEW as: STG_OdorInfoPath)
|    │   
|    │   Animal 1 list file
|    |   Animal 2 list file
|    |  ........................
|
└─── coor (name is flexible, referred in VIEW as: STG_OdormaskPath)
|    |   Animal 1 coor file
|    |   Animal 2 coor file
|    |   .......................
|
└─── output (name is flexible, referred in VIEW as: STG_OdorReportPath)
     |   File 1
     |   File 2
     |   .......................
 
```