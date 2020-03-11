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

1. Applying different kinds of movement correction to all measurement of one or more animal, comparing the results and deciding on the one to use ([guide](Guide-to-using-the-movement-correction-module))
1. Exporting movies for all measurements of one or more animals ([guide](Guide-to-exporting-movies))
2. Exporting traces based on saved ROIs for all measurements of one or more animals ([guide](Guide-to-exporting-traces))
3. Creating tapestries ([guide](Guide-to-creating-tapestries))

# User Manual
[Here](User-manual) is a collection of pages and resources about using VIEW.



