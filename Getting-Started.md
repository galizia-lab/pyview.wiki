# Installation and Updating
Please consult [this](Installation-and-updating) page.

# Starting VIEW-gui
1. Open a terminal/Powershell and activate the environment created for VIEW during [Pre-Installation](Installation-and-updating#pre-installation), for example using `conda activate <environment name>` or `pipenv shell`
2. Try launching VIEW with the command "view". If this fails, run the script "start_view_gui.py" in the source code of VIEW, created during steps 5 and 6 of [Pre-Installation](Installation-and-updating#pre-installation). `python <path to the script start_view_gui.py>`

# Example workflows with VIEW-gui
1. [Load data](Loading-data-in-View-gui) of one or more measurements :arrow_forward: [Select data](GUI-guides#selecting-data) :arrow_forward: [Generate Overview](GUI-guides#generating-an-overview)
2. [Load data](Loading-data-in-View-gui) of one or more measurements :arrow_forward: [Select data](GUI-guides#selecting-data) :arrow_forward: [Generate Movie](GUI-guides#generating-a-movie)
3. [Load data](Loading-data-in-View-gui) of one or more measurements :arrow_forward: [Transfer data to ILTIS](GUI-guides#transferring-data-to-iltis) :arrow_forward: Browse data
4. [Load data](Loading-data-in-View-gui) of one or more measurements :arrow_forward: [Transfer data to ILTIS](GUI-guides#transferring-data-to-iltis) :arrow_forward: [Save Coor/Area files](GUI-guides#save-coorarea-files) for an animal or for a measurement

# Example workflows with VIEW-off
**NOTE**: All these workflows require raw datasets to be organized in the recommended folder structure([guide](Data-organization-and-preparation#preparing-folder-structure-and-organizing-data)), measurement lists be created for each dataset ([guide](Creating-measurement-lists)) and a YML file created for the project ([guide](Data-organization-and-preparation#creating-yml-files))

1. **Analysis pipelines:** Apply multiple combinations of movement correction and component segmentation algorithms ([guide](Analysis-pipelines-HOWTO)) and compare their results using the reports generated ([guide](Analysis-pipelines-reports)). Once the pipeline to use has been decided, copy spatial footprints and temporal traces of components back into project directory ([guide](Analysis-pipelines-finalization)) and optionally name the components ([guide](Analysis-pipelines-component-renaming)).
2. **Exporting Processed data:** Export processed data (ratio/dff and spatial response patterns) into MAT files([guide](Guide-to-exporting-processed-data-to-MAT-file)), etc.
3. **Exporting movies:**  Convert raw data into different formats (like AVI, MPG, TIFF, etc)  with specific conversion and annotation settings([guide](Guide-to-exporting-movies)).
4. **Saving traces:** Estimate traces of components that were manually or automatically demarcated using aggregation functions such as the mean ([guide](Guide-to-exporting-traces)).
5. **Tapestries:** Create and arrange summary images for one or more animals in a grid ([guide](Guide-to-creating-tapestries)) for visual comparison ([FAQs](FAQs-about-viewing-tapestries)).

# User Manual
[Here](User-manual) is a collection of pages and resources about using VIEW.



