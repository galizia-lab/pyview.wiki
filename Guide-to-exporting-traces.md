This page provides a step by step procedure for exporting ROI traces (here called "GloDataMixes") for a list of animals. 

### Pre-requirements

1. Organization of raw datasets in the recommended folder structure([guide](Data-organization-and-preparation#preparing-folder-structure-and-organizing-data))
2. Creation of measurement lists for each dataset ([guide](Creating-measurement-lists)) 
3. Creation of a YML file for the project ([guide](Data-organization-and-preparation#creating-yml-files))
4. Saving ROI files, either one per animal or one per measurement

### Step 1:
Load the measurements of your animal of interest into VIEW and then into ILTIS. Look at your responses in detail and create ROIs and save them using the menu "VIEW-Related". Note that you can save one set of ROIs for all measurements of an animal, or different ROIs for different measurements.

### Step 2:

A templated script for exporting traces is available at "VIEWTemplates/export_traces_template.py" of the repository. Copy/download this template to your "Progs" folder (see [here](Recommended-folder-structure) for more info) and rename it to remove the "template" part of it's filename. Note that the template file is available as part of the source code you have downloaded while [installing/updating](Installation-and-updating).

### Step 3:

Open the file in a text editor and edit it as indicated:
![traces](uploads/05f2bc79289283c33afbb5e4aaeb7d23/traces.png) 

### Step 3:

Open a terminal/Powershell.

### Step 4:

Activate the environment created [during installation](Installation-and-updating#pre-installation), for example using `conda activate <environment name>` or `pipenv shell`

### Step 5:

Run the script. You can drag and drop the script from your file exporer to the terminal/powershell to get its full path.

```
python <full path of the script>
```

### Step 6:
One or more CSV files will be created in your output folder according to [this](Output-structure) folder structure. Have a look!

Some useful info about CSV files:
1. All columns to the right of the column with header "PlaceHolder" are traces values, one frame per column
2. All columns to the left of the column with header "PlaceHolder" are metadata values. Please see [this file](https://github.com/galizia-lab/pyview/blob/master/view/flags_and_metadata_definitions/glodatamix_columns_doc.csv) for the description of metadata.