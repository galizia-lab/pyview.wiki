This page provides a step by step procedure for exporting movies for a list of animals. To see how different flags affect the movies created, please consult [this](Movie-gallery) page

**NOTE**: This workflow has the following pre-requirements: organization of raw datasets in the recommended folder structure([guide](/galizia/idl_python_translate/-/wikis/Data-organization-and-preparation#preparing-folder-structure-and-organizing-data)), creation of measurement lists for each dataset ([guide](/galizia/idl_python_translate/-/wikis/Creating-measurement-lists)) and creation of a YML file for the project ([guide](/galizia/idl_python_translate/-/wikis/Data-organization-and-preparation#creating-yml-files))

### Step 1:
Copy/download [this](https://git.uni-konstanz.de/galizia/idl_python_translate/blob/master/VIEWtemplates/export_movies_template.py) template to your "Progs" folder (see [here](Recommended-folder-structure) for more info) and rename it to remove the "template" part of it's filename. Note that the template file is available as part of the source code you have downloaded while [installing/updating](Installation-and-updating).

### Step 2:
Open the file in a text editor and edit it as indicated:
![movie](uploads/85755eedef00f7eba104b64768de81f0/movie.png)

### Step 3:
Open a terminal/Powershell.

### Step 4:
Activate the environment created [during installation](Installation-and-updating#pre-installation), for example using `conda activate <environment name>` or `pipenv shell`

### Step 5:
Run the script. You can drag and drop the script from your file exporer to the terminal/powershell to get its full path.
```
python <full path of the script>
```