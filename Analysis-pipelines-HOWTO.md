This page provides the description and purpose of the analysis pipelines framework, followed by a step-by-step guide to using it.

[[_TOC_]]

# Purpose
Each analysis pipeline consists of a movement correction method with a specific set of parameters followed by a component segmentation method with a specific set of parameters. The analysis pipelines framework allows the user to do the following: 
1. create multiple pipelines
2. run the data of an animal through all of them to generate spatial footprint and temporal traces of the identified components
3. create HTML reports to visualize and compare them side-by-side.
4. once the pipeline to use has been decided, copy segmentation results back into project folder and delete all temporary files
5. optionally assign names to components.

# Description
Each pipeline consists of three serially applied pipes:
1. **Shift Correction Pipe**: Corrects for inter-measurement movement artifacts of an animal using the plugin and parameters specified in the definition of the pipe.
2. **Motion Correction Pipe**: Corrects for intra-measurement movement artifacts using the plugin and its parameters specified in the definition of the pipe.
3. **Component Segmentation Pipe**: Concatenates movement-corrected data from all measurements of an animal and estimates spatial footprint and temporal traces of components using the plugin and its parameters specified in the definition of the pipe.

Each movement correction pipe --- shift and motion --- consists of an affine correction step followed by a non-affine correction step. Both steps need to defined to completely define a movement correction pipe.

# Pre-requirements

1. Organize your raw datasets in the recommended folder structure([guide](/galizia/idl_python_translate/-/wikis/Data-organization-and-preparation#preparing-folder-structure-and-organizing-data))
2. Create a YML file for the project ([guide](/galizia/idl_python_translate/-/wikis/Data-organization-and-preparation#creating-yml-files))
3. Create measurement lists for each animal ([guide](/galizia/idl_python_translate/-/wikis/Creating-measurement-lists)) 

# Step 1: **Defining pipes and pipelines**

## Step 1.1: **Get example pipeline settings**
Download this [zip](uploads/b2e4e061e222ee228e85f46e88be932c/pipelines_settings.zip) file and extract the folder in it into the "Progs" folder of your project (see [here](/ag-galizia/view/-/wikis/Recommended-folder-structure) for more info).

## Step 1.2: **Have a look at processing_pipelines.yml**
Open the file "processing_pipelines.yml" to see the pipelines available. Following is an example with brief descriptions in comments. Individual pipes will be introduced in next steps.
```
# relative or absolute location of the YML file defining movement correction pipes
movement_correction_pipes: ../movement_correction_pipes.yml

# relative or absolute location of the YML file defining compoenent segmentation pipes
component_segmentation_pipes: ../component_segmentation_pipes.yml

# pipeline definitions using the names of pipes defined in the YML files above

pipeline1: # arbitrary but unique name
  shift_correction: none_none
  motion_correction: none_none
  component_segmentation: cnmf_defaults

pipeline2: # arbitrary but unique name
  shift_correction: normcorre_none_basic
  motion_correction: none_none
  component_segmentation: cnmf_defaults

pipeline3: # arbitrary but unique name
  shift_correction: none_none
  motion_correction: normcorre_none_basic
  component_segmentation: cnmf_defaults

pipeline4: # arbitrary but unique name
  shift_correction: normcorre_none_basic
  motion_correction: normcorre_none_basic
  component_segmentation: cnmf_defaults

pipeline5: # arbitrary but unique name
  shift_correction: normcorre_none_basic
  motion_correction: normcorre_normcorre_basic
  component_segmentation: cnmf_defaults
```

## Step 1.3: **Have a look at movement correction pipes**
Open the file "movement_correction_pipes.yml" to see the movement correction pipes available. Each block introduces one movement correction pipe, which consists of a plugin for the affine step and a plugin for the non-affine step; and optionally includes parameters for them.

```
none_none: # this pipe results in no movement correction
  affine_plugin: none
  non-affine_plugin: none

normcorre_none_basic: # this pipe results only in affine correction using NoRMCorre
  affine_plugin: normcorre
  affine_params:
    nonneg_movie: False  # otherwise, normcorre will by default try to make movies non negative.
  non-affine_plugin: none

normcorre_normcorre_basic: # this pipe leads to affine correction followed by non-affine correction, both using NoRMCorre
  affine_plugin: normcorre
  affine_params:
    nonneg_movie: False  # otherwise, normcorre will by default try to make movies non negative.
  non-affine_plugin: normcorre
  non-affine_params:
    nonneg_movie: False  # otherwise, normcorre will by default try to make movies non negative.

#normcorre_none_myparams1:
#  affine_plugin: normcorre
#  affine_params:
#    nonneg_movie: False  # otherwise, normcorre will by default try to make movies non negative
#    # add further parameters here
#    # for parameter definition see https://gitlab.inf.uni-konstanz.de/ag-galizia/view/-/wikis/NoRMCorre
#  non-affine_plugin: normcorre
#  non-affine_params:
#    nonneg_movie: False  # otherwise, normcorre will by default try to make movies non negative.
#    # add further parameters here
#    # for parameter definition see https://gitlab.inf.uni-konstanz.de/ag-galizia/view/-/wikis/NoRMCorre


elastix_none_basic:
  affine_plugin: elastix
  non-affine_plugin: none

```
## Step 1.4: **Have a look at component segmentation pipes** 
Open the file "component_segmentation_pipes.yml" to see the movement correction pipes available.
Each section defines a component segmentation pipe and consists of a plugin to use and optionally it's parameters.
```
cnmf_defaults: # arbitrary but unique name
  plugin: cnmf

cnmf_myParams1: # arbitrary but unique name
  plugin: cnmf
  plugin_params:
    rf: 40
    K: 4
    method_init: corr_pnr
    gSig: 10
    stride: 20

#cnmf_myParams2: # arbitrary but unique name
#  plugin: cnmf
#  plugin_params:
#    rf: 40
#    K: 4
#    method_init: corr_pnr
#    gSig: 10
#    # add further parameters here
#    # https://gitlab.inf.uni-konstanz.de/ag-galizia/view/-/wikis/CNMF
```


## Step 1.5: **[optional]Custom pipes and pipelines**

[As and when required] Define new pipelines in "processing_pipelines.yml" by combining existing pipes. You could also define new pipes in "movement_correction_pipes.yml" and "component_segmentation_pipes.yml" using the following table:

| Name (click for more info and parameters)  | Kind of Pipe | plugin name | Brief description | Notes |
| ---                         |  ------      |    ------   |  ------           |---------:|
| Null  |  Movement Correction  | none| results in no movement correction| no need to specify parameters   |
| [NoRMCorre](NoRMCorre)   |  Movement Correction  | normcorre| uses rigid and piecewise rigid registration methods by splitting frames into overlapping patches| relatively fast since it is implemented directly in python for movies with multicore and GPU acceleration |
| [Elastix](Elastix)   |  Movement Correction  | elastix| provides a wider selection of affine and non-affine methods, as well as the similarity metric used for registration| much slower than NoRMCorre, since the underlying C program is called separately for each frame registration|
| [CNMF](CNMF)   |  Component Segmentation  | cnmf| uses Constrained Non-negative Matrix Factorization to identify putative components and refines them by rejecting some based on multiple criteria|  |
| [RNMF](RNMF)   |  Component Segmentation  | rnmf| uses regularized Non-negative Matrix Factorization to identify putative components|  |

**NOTE**: Please read through resources listed under "Must read before using plugin" for each plugin before using it.

# Step 2: Loading and calculation flags
Make sure the flag [view_loadExp](Loading-data-flags#view_loadExp) is set correctly, as it specifies the raw data format. If [stimuli have been specified in measurement list files](Specifying-stimulus-on-off-times), make sure the flags [LE_StartBackground](Signal-calculation-Flags#le_startbackground) and [LE_PrestimEndBackground](Signal-calculation-Flags#le_prestimendbackground) are set correctly, as they specify the window used to calculate summary background images during [shift correction](Glossary#shift-correction).

# Step 3: Get and fill templated script
A templated script to run multiple analysis pipelines for multiple animals in available in the path "VIEWtemplates/run_move_corr_experiments_template.py" of the repository. Download/copy this file into the "Progs" folder of your project (see [here](Recommended-folder-structure) for more info) and rename it to remove "_template". Note that the file will be downloaded as part of VIEW source code.
![run_pipelines_template](uploads/fa1184a1a896679c8de9bd7320970633/run_pipelines_template.png)

# Step 4: [Optional] Specify temporary archive directory
Running pipelines create temporary files and folders for movement corrected data and spatial footprints and temporal traces of neurons. All these files are stored temporarily in a folder on the file system. This is controlled by the flag [STG_TempArchivePath](Paths-flags#stg_temparchivepath). When this flag is not specified, an internal folder in the user's home folder is chosen. You might wish to specify some other path (external hard drive, network drive, etc) if there is a possibility of the computer running the pipelines running out of space.

# Step 5: Run the script

1. Open a terminal/Powershell. 
2. Activate the environment created [during installation](Installation-and-updating#pre-installation), for example using `conda activate <environment name>` or `pipenv shell`
3. Run the script. You can drag and drop the script from your file explorer to the terminal/powershell to get its full path. `python <full path to run_pipelines.py>`

**NOTE:** Running the script will create intermediate files in the folder specified in the flag [STG_TempArchivePath](Paths-flags#stg_temparchivepath). These files include movement-corrected raw data as well as the spatial footprints and temporal traces of all pipelines that have been run.

```
python <full path of the script>
```

# Step 6: View reports
Running the script generates three reports in HTML format which can be used to compare the pipelines and choose the one best suited ([guide](Analysis-pipelines-reports))

# Step 7: [Optional] Repeat with different pipelines
In case you want to run other existing pipelines or even some new pipelines for a few animals:
1. Define new pipes and pipelines if required
2. Modify the templated script to specify the pipelines needed to be run.
3. Run the script.

# Step 8: Finalize a pipeline
Once you have found a satisfactory pipeline for your animals, you can finalize the pipeline ((guide)[Analysis-pipelines-finalization]). This will:
- copy the spatial footprints and temporal traces of the pipeline selected into your project 
- copy movement corrected files into your project
- add rows to the measurement list of this animal, which point to movement corrected files.
- delete all other files generated intermediately. 

The folder into which these data get written is controlled by the flag [STG_ProcessedDataPath](Paths-flags#stg_processeddatapath)

# Step 9: [Optional] Assign names to components
Here is a [guide](Analysis-pipelines-component-renaming) to do this. It can help when components from many animals are to be analyzed together.