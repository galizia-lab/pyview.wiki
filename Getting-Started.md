# Installation and Updating
## Quick guide
(assuming you have anaconda installed)
- create a conda environment using [conda_py310_linux.yml](https://github.com/galizia-lab/pyview/blob/master/conda_py310_linux.yml) or [conda_py310_mac_win.yml](https://github.com/galizia-lab/pyview/blob/master/conda_py310_mac_win.yml)
- Take note tag of the latest release of PyView from [here](https://github.com/galizia-lab/pyview/releases).
- Install PyView using `pip install git+https://git@github.com/galizia-lab/pyview.git@<tag name>`

## Detailed guide
Please consult [this page](Installation-and-updating) on our wiki for detailed guides on installation and updating as normal users and as developers.

# Starting PyView-gui
1. Open a terminal/Powershell and activate the environment created for VIEW). For example `conda activate view_py310`
2. Try launching PyView with the command "view".

# Tutorial
A quick hands-on tour of the GUI and batch processing capabilities of PyView is provided by [View_Tutoral.pdf](https://github.com/galizia-lab/pyview/blob/master/synthetic_data/VIEW_Tutorial.pdf), using a synthetic dataset. Before you begin, make sure to
copy the folder "synthetic_data" into a place of your system where you keep data. (If you installed as a developer, the folder is in the program tree. If you installed as a simple user, you should download the folder from the github location).
Open the file VIEW_Tutorial.pdf. This will guide you through a hands-on quick tour using a synthetic data set, showing you how to use VIEW, ILTIS and off-line analysis. 

# Example workflows with PyView-gui
(click on links to find guides for corresponding steps)
1. [Load data](Loading-data-in-PyView-GUI) of one or more measurements :arrow_forward: [Select data](GUI-guides#selecting-data) :arrow_forward: [Generate Overview](GUI-guides#generating-an-overview)
2. [Load data](Loading-data-in-PyView-GUI) of one or more measurements :arrow_forward: [Select data](GUI-guides#selecting-data) :arrow_forward: [Generate Movie](GUI-guides#generating-a-movie)
3. [Load data](Loading-data-in-PyView-GUI) of one or more measurements :arrow_forward: [Transfer data to ILTIS](GUI-guides#transferring-data-to-iltis) :arrow_forward: Browse data
4. [Load data](Loading-data-in-PyView-GUI) of one or more measurements :arrow_forward: [Transfer data to ILTIS](GUI-guides#transferring-data-to-iltis) :arrow_forward: [Save Coor/Area files](GUI-guides#save-coorarea-files) for an animal or for a measurement

# Example workflows with PyView-scripting
**NOTE**: All these workflows require raw datasets to be organized in the recommended folder structure([guide](Data-organization-and-preparation#preparing-folder-structure-and-organizing-data)), measurement lists be created for each dataset ([guide](Creating-measurement-lists)) and a YML file created for the project ([guide](Data-organization-and-preparation#creating-yml-files))

1. **Tapestries:** Create and arrange summary images for one or more animals in a grid ([guide](Guide-to-creating-tapestries)) for visual comparison ([FAQs](FAQs-about-viewing-tapestries)).
2. **Exporting movies:**  Convert raw data into different formats (like AVI, MPG, TIFF, etc)  with specific conversion and annotation settings([guide](Guide-to-exporting-movies)).
4. **Saving traces:** Estimate traces of components that were manually or automatically demarcated using aggregation functions such as the mean ([guide](Guide-to-exporting-traces)).
3. **Exporting Processed data:** Export processed data (ratio/dff and spatial response patterns) into MAT files([guide](Guide-to-exporting-processed-data-to-MAT-file)), etc.

# Example datasets
We have published a collection of example datasets for PyView, which can be downloaded by following steps 1 and 2 from [here](Download-and-register-test-data). This contains datasets from many different experimental setups and contains data in many formats, as has been detailed in the file "pyview_test_data/Readme.md" (or better, view it [here](https://gin.g-node.org/doi/pyview_test_data) as a well-formatted markdown version). Each dataset also contains YML and list files needed to load associated raw data. Try the following GUI/scripting workflows with them! 


# User Manual
[Here](User-manual) is a collection of pages and resources about using PyView.



