This page provides a step-by-step guide to generating tapestries. To see how different flags affect the overviews created, please consult [this](/galizia/idl_python_translate/wikis/Overview-gallery) page

**NOTE**: This workflow has the following pre-requirements: organization of raw datasets in the recommended folder structure([guide](/galizia/idl_python_translate/-/wikis/Data-organization-and-preparation#preparing-folder-structure-and-organizing-data)), creation of measurement lists for each dataset ([guide](/galizia/idl_python_translate/-/wikis/Creating-measurement-lists)) and creation of a YML file for the project ([guide](/galizia/idl_python_translate/-/wikis/Data-organization-and-preparation#creating-yml-files))

### Step 1
Load the measurements of your animal of interest into VIEW and then into ILTIS. Look at your responses in detail and choose a CTV to use and values for its parameters if any (see [here](Using-ctvs) for a guide).

### Step 2
Create a tapestry configuration file ([guide](Tapestry-Configuration-file)). Give the tapestry configuration file a unique name with the extension ".yml".

### Step 3
Copy/download [this](https://git.uni-konstanz.de/galizia/idl_python_translate/blob/master/VIEWtemplates/create_tapestry_template.py) template to your "Progs" folder (see [here](/galizia/idl_python_translate/wikis/Recommended-folder-structure) for more info) and rename it to remove the "template" part of it's filename. Note that the template file is available as part of the source code you have downloaded while [installing/updating](/galizia/idl_python_translate/wikis/Installation-and-updating).

### Step 4
Open the file in a text editor and edit it as indicated:
![tapestry](uploads/81546119e8bead4576bbadf65ef04961/tapestry.png)

### Step 5
Open a terminal/Powershell.

### Step 6
Activate the environment created [during installation](/galizia/idl_python_translate/wikis/Installation-and-updating#pre-installation), for example using `conda activate <environment name>` or `pipenv shell`

### Step 7
Run the script. You can drag and drop the script from your file exporer to the terminal/powershell to get its full path.

```
python <full path of the script>
```
