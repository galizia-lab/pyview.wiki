This page presents a step-by-step guide for finalizing a data analysis pipeline after running multiple pipelines ([guide](Analysis-pipelines-HOWTO)).

[[_TOC_]]

# Pre-requirements

1. Organize your raw datasets in the recommended folder structure([guide](/galizia/idl_python_translate/-/wikis/Data-organization-and-preparation#preparing-folder-structure-and-organizing-data))
2. Create a YML file for the project ([guide](/galizia/idl_python_translate/-/wikis/Data-organization-and-preparation#creating-yml-files))
3. Create measurement lists for each animal ([guide](/galizia/idl_python_translate/-/wikis/Creating-measurement-lists)) 
4. Run one or more pipelines ([guide](Analysis-pipelines-HOWTO))

# Step 1: Get and fill templated script
A templated script to finalize pipelines for multiple animals in one shot is available in the path "VIEWtemplates/finalize_pipeline_template.py" of the repository. Download/copy this file into the "Progs" folder of your project (see [here](Recommended-folder-structure) for more info) and rename it to remove "_template". Note that the file will be downloaded as part of VIEW source code.
![finalize_pipline](uploads/8d9bdf770535e994c541fdece4f6cbea/finalize_pipline.png)

# Step 2: Run the script

1. Open a terminal/Powershell. 
2. Activate the environment created [during installation](Installation-and-updating#pre-installation), for example using `conda activate <environment name>` or `pipenv shell`
3. Run the script. You can drag and drop the script from your file explorer to the terminal/powershell to get its full path. `python <path to finalize_pipeline.py>`

**NOTE**: Running this script will:
- copy the spatial footprints and temporal traces of the pipeline selected into your project 
- copy movement corrected files into your project
- add rows to the measurement list of this animal, which point to movement corrected files.
- delete all other files generated intermediately. 
- create a new report with the name <animal_name>_finalized.html in the folder "Pipeline Reports" in the "Output" folder. This report can be used at a later point of time to browse the components.

The folder into which these data get written is controlled by the flag [STG_ProcessedDataPath](Paths-flags#stg_processeddatapath)