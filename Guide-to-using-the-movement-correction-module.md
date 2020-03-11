# Preparation

## Step 1
[Load data](/galizia/idl_python_translate/-/wikis/Loading-data-in-View-gui) of one or more measurements :arrow_forward: [Transfer data to ILTIS](/galizia/idl_python_translate/-/wikis/GUI-guides#transferring-data-to-iltis) :arrow_forward: Check if movement artifacts exist within and between measurements. Also try to gauge the kind of movement artifacts present, for example, translations, rotations, slow/fast movements, rigid/non-rigid movements

## Step 2
Create a folder for storing files related to movement correction. It is recommended that this folder is within the "MotherOfAllFolders" folder. Set the flag [STG_MoveCorrPath](Paths-flags#stg_movecorrpath) in your project YAML file to indicate this folder (absolute path or path of the folder relative to "MotherOfAllFolders"). 