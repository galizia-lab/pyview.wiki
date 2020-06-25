Here is a step by step guide to renaming components are running pipelines and finalizing one of them.

# Pre-requirements

1. Organize your raw datasets in the recommended folder structure([guide](/galizia/idl_python_translate/-/wikis/Data-organization-and-preparation#preparing-folder-structure-and-organizing-data))
2. Create a YML file for the project ([guide](/galizia/idl_python_translate/-/wikis/Data-organization-and-preparation#creating-yml-files))
3. Create measurement lists for each animal ([guide](/galizia/idl_python_translate/-/wikis/Creating-measurement-lists)) 
4. Run one or more pipelines ([guide](Analysis-pipelines-HOWTO))
5. Finalize a pipeline ([guide](Analysis-pipelines-finalization))

# Step 1: Get and fill templated script
A templated script to rename finalized components of an animal is available in the path "VIEWtemplates/rename_finalized_components_template.py" of the repository. Download/copy this file into the "Progs" folder of your project (see [here](Recommended-folder-structure) for more info) and rename it to remove "_template". Note that the file will be downloaded as part of VIEW source code.

![renaming_components](uploads/8385da1dca87fe2ecb4b835c578c7e3d/renaming_components.png)

# Step 2: Run the script

1. Open a terminal/Powershell. 
2. Activate the environment created [during installation](Installation-and-updating#pre-installation), for example using `conda activate <environment name>` or `pipenv shell`
3. Run the script. You can drag and drop the script from your file explorer to the terminal/powershell to get its full path. `python <path to rename_finalized_components.py>`

**NOTE**: Running this script will:
 - modify the labels stored in the tif file <animal_name.tif> in "Coor" folder
 - modify the labels stored in the traces csv file <animal_name.csv> in the folder "Processed Data/ComponentTimeTraces"
 - create a new report with the name <animal_name>_finalized_renamed.html in the folder "Pipeline Reports" in the "Output" folder. This report can be used at a later point of time to browse the components.
