# Installation
Please consult [this](Installation-and-updating) page.

# Preparing folder structure and organizing data
[Here](Recommended-folder-structure) is the recommended folder structure for using VIEW. Essentially you need 4 folders for organizing data, scripts, metadata and results of the project. In addition you need a folder to organize useful combinations of VIEW settings which also serves as the project directory. Once you have created/identified folders for the above, copy your data into the folder for data.

# Creating YML files
[Here](YML-files-and-how-to-use-them) is some info about YML files. Create such a file with at least one flag. We recommend reading about the following flags and starting every new YML file with them: [view_loadExp](Loading-data-flags#view_loadExp), [view_CalcMethod](Signal-calculation-Flags#view_calcmethod), [MotherOfAllFolders](Paths-flags#Motherofallfolders), [STG_Datapath](Paths-flags#stg_datapath). [STG_OdorInfoPath](Paths-flags#stg_odorinfopath), [STG_OdormaskPath](Paths-flags#stg_odormaskpath), [STG_OdorReportPath](Paths-flags#stg_odorreportpath)

# Creating measurement list files
Please consult [this](Creating-measurement-lists) page.

# Start VIEW-gui
1. Open a terminal/Powershell and activate the environment created for VIEW during [Pre-Installation](Installation-and-updating#pre-installation), for example using `conda activate <environment name>` or `pipenv shell`
2. Try launching VIEW with the command "view". If this fails, run the script "start_view_gui.py" in the source code of VIEW, created during steps 5 and 6 of [Pre-Installation](Installation-and-updating#pre-installation). `python <path to the script start_view_gui.py>`

