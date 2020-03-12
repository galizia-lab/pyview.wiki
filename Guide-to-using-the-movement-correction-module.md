**Word to the wise**: In case some terms/jargons are not clear, please refer to the [glossary](Glossary)

# Preparation

## Step 1
[Load data](Loading-data-in-View-gui) of one or more measurements :arrow_forward: [Transfer data to ILTIS](GUI-guides#transferring-data-to-iltis) :arrow_forward: Check if movement artifacts exist within and between measurements. Additionally, try to gauge the kind of movement artifacts present, for example, translations, rotations, slow/fast movements, rigid/non-rigid movements

## Step 2
Create a folder for storing files related to movement correction. It is recommended that this folder is within the "MotherOfAllFolders" folder. Set the flag [STG_MoveCorrPath](Paths-flags#stg_movecorrpath) in your project YAML file to indicate this folder (absolute path or path of the folder relative to "MotherOfAllFolders"). 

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