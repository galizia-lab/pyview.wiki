**Word to the wise**: In case some terms/jargons are not clear, please refer to the [glossary](Glossary)

# Preparation

## Step 1: Check data for movement artifacts
[Load data](Loading-data-in-View-gui) of one or more measurements :arrow_forward: [Transfer data to ILTIS](GUI-guides#transferring-data-to-iltis) :arrow_forward: Check if movement artifacts exist within and between measurements. Additionally, try to gauge the kind of movement artifacts present, for example, translations, rotations, slow/fast movements, rigid/non-rigid movements

## Step 2: Create folder for movement correction related files
Create a folder for storing files related to movement correction. It is recommended that this folder is within the "MotherOfAllFolders" folder. Set the flag [STG_MoveCorrPath](Paths-flags#stg_movecorrpath) in your project YAML file to indicate this folder (absolute path or path of the folder relative to "MotherOfAllFolders"). This folder will be referred to as the "MoveCorr" folder in the rest of this guide.

## Step 3: Configure background flags
Shift correction tries to correct movements between measurements and does this using a background image created from each measurement. This background image is created in one of two ways:
1. If atleast one stimulus is specified for this animal in the measurement list, then [CTV303](Using-ctvs#ctv_method-303).
2. If no stimulus is specified in the measurement list file, [CTV301](Using-ctvs#ctv_method-301) is used

If stimuli are specified for the animals in question in the measurement list, then make sure that the flags [LE_StartBackground](Signal-calculation-Flags#le_startbackground) and [LE_PrestimEndBackground](Signal-calculation-Flags#le_prestimendbackground) are properly set.

# Creating the configuration file for movement correction experiments
For each animal that requires movement correction create a movement-correction configuration file with the name "<animal_tag>.yml" in the "MoveCorr" folder created in Step 2. Here is a template for the configuration and explanation follows after the template.

```
# this will contain the name of the experiment to use finally. To be added after running 
# movement-correction experiments and examining their results
to_use: none 

# Specification of Experiment 1
exp1: # arbitrary experiment name
    shift_corr: # section for specifying plugin and parameters for shift correction
        plugin: <plugin name> 
        plugin_params: 
            <param1>: <value1>
            <param2>: <value2>
            ..................
    move_corr: # section for specifying plugin and parameters for movement correction
        plugin: <plugin name> # possibly different from that for shift correction
        plugin_params: 
            <param3>: <value3> # possibly different from those for shift correction
            <param3>: <value4>
            ..................

# Specification of Experiment 2
exp2: # possibly different plugins and plugin params
........
........
........
.......

```

# Running movement correction experiments
Use [this](https://git.uni-konstanz.de/galizia/idl_python_translate/blob/master/VIEWtemplates/run_move_corr_experiments_template.py) script to run movement correction experiments. Two things need to be specified:
1. the project YAML file
2. list of animals that require movement correction.
Each animal in the list above must have a movement-correction-configuration-file in the "MoveCorr" folder.

# Examining the results of movement correction experiments
The script above creates one folder per animal in the "MoveCorr" folder and within each of these, a folder called "Reports" to store the results of movement correction experiments. The following is the recommended order of examining these results.

## Shift Correction Report
This is a tapestry-style HTML, is named "shift_corr_report.html" and is created in the "Reports" folder for each animal. If an animal has N measurements, and M experiments were specified for this animal in its movement-correction-configuration-file, then this report is a tabular arrangement of images/plots with (N+2) rows and (M+2) columns. Here is a guide to help you understand this report:
# Empty panels:
* The first two panels of the first column are empty by design.
* The first panel of the last column is empty by design.
# Images vs plots
* All columns except the last column contain images.
* Images have labels below them, containing several tags separated by underscores.
* The last tag can be "Original" in which case the image is derived from original measurement data. Else the tag indicates the experiement
# The Last column
* Non-empty panels in the last column contain plots. The quantity on the Y axis in the correlation/similarity of a frame with the mean image across all frames of the measurement in question. A dip in this plot indicates a movement artifact.
* The plot on the second row of the last column has "Measu" on the X axis. For this plot, correlation is calculated using background images of the measurements. Hence, this plot can be used to judge the strength of movement artifacts between measurements.
* The plot on all other rows of the last column has "Frame number" on the X axis. Hence, this plot can be used to judge the strength of movement artifacts within each measurement.
# The first row
* The first row contains the initial template used for shift correction. 
* This is presented here as it is automatically chosen and can strongly affect shift correction. * The initial template is chosen to be the background image of the measurement with highest average correlation, when calculated across frames within one measurement.
# The second row
* The second row contains the final template of the shift-correction process for each movement-correction experiment 
* This is presented here as it will be used as the initial template for movement-correction that follows shift-correction.
# The first column
* This column contains the background image calculated from the raw data of each measurement
* Comparing across rows gives a visual assessment of movement artifacts across measurements, which is also reflected in the plot in the second row, last column.
# The rest of the columns
* One column per experiment