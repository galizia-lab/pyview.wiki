This page contains information about installing and updating VIEW. There are two ways of installing/ updating VIEW.

1. As a normal user (quick and easy) 
  - [Installing](#installing-view-as-a-normal-user) 
  - [Updating](#updating-view)
2. As a developer (more involved) 
  - [Installing](#installing-as-a-developer) 
  - [Updating](#updating-to-latest-version-as-a-developer)
 

# Installing VIEW as a normal user

## In Short
1. [Prepare your computer for installing VIEW](#pre-installation)
2. [Create an environment and install CaImAn](#creating-a-python-environment-and-installing-caiman)
3. [Optional] [Install plugins](#installing-plugins)
4. [Install VIEW](#installing-view)
5. You're done!

## Pre-Installation
### Step 1: Install Anaconda 
Use this [link](https://www.anaconda.com/products/individual). It might already be installed, check for the programs "Anaconda PowerShell" or "Anaconda Navigator". You might want to skip this if you are installing VIEW in developer mode and want to not use Anaconda
### Step 1: Ensure git is installed and working
Check if git is installed on your system by opening a terminal/Powershell and typing in `git --version`. Otherwise, install it from [here](https://git-scm.com/downloads) 
### Step 2: Ensure ssh is installed and working
Make sure ssh is installed by opening a terminal/Powershell and typing in `ssh --version`. Else install it. [Windows How-to](https://www.howtogeek.com/336775/how-to-enable-and-use-windows-10s-built-in-ssh-commands/), On Linux: install the package `openssh-client` using your package manager. Should be preinstalled on MAC (therefore, on MAC, 'ssh --version' is not helpful).
### Step 3: Create and add ssh-key pair
**WHY**: Our gitlab server only allows authentication with ssh keys. You create one pair of private-public keys and give the public key to the gitlab server. With this done, there will be secure communication with the gitlab server and your computer.

**HOW**: Create an ssh-key pair and add it to your account on this git server (gitlab.inf.uni-konstanz.de) ([How-to](https://gitlab.inf.uni-konstanz.de/help/ssh/README.md)). 
You can check if your computer is able to securely communicate with our gitlab server using 'ssh -v git@gitlab.inf.uni-konstanz.de'
### Step 4 (Only on Windows): Tell git to use the proper SSH

**WHY**: Git comes with its own installation of SSH, which it will prefer over the one installed by Windows. So we need to tell Git to use the correct installation of SSH.

**HOW**: In a Powershell type the command 

`git config --global core.sshCommand C:/Windows/System32/OpenSSH/ssh.exe`. 

In case you get an error, check the location of SSH installed by windows using the command `Get-service ssh` and use the correct executable in the command above.
### Step 5 (Only on Windows): Set SSH agent to start automatically.

**WHY**: User authentication of our Gitlab server, where the source code of our softwares are hosted, is only possible using SSH keys, which were created in Step 3. We now need an "agent" to run in the background who will remember your SSH key details and provide them to the server whenever asked.

**HOW**: Open a PowerShell **in administrator mode** and paste following command 

`Get-Service ssh-agent | Set-Service -StartupType Automatic -PassThru | Start-Service`

### Step 6: Give your SSH key details to the agent
Start the ssh agent by typing `ssh-agent`. Then type `ssh-add <path to your key without any extension>` for the SSH key created in Step 3. It is by default in the folder ".ssh" in your home folder. When prompted enter your passphrase.
### Step 7: Done!
You are ready to move on to the next step!

## Creating a Python environment and installing Caiman
### Step 1: Download the environment file for conda 
Download the file `conda_env.yml` from [here](https://gitlab.inf.uni-konstanz.de/ag-galizia/view/-/blob/master/conda_env.yml)

**NOTE**: If you have previously created an environment for VIEW without installing CaImAn, please delete the environment (`conda remove --name <environment_name> --all`).

### Step 2: Create the conda environment
0. [Windows only] If you have a Powershell open in administrator mode, please close it.
1. Open a terminal/Powershell and navigate into the the folder where the file `conda_env.yml` was downloaded 
```
Quick FAQ: How do I navigate into a folder?
---
type in `cd  `(note the SPACE after 'cd') and just drag and drop the folder into which you want to navigate, and press ENTER. An alternative is to type the full command which would look something like `cd C:\....`) and press ENTER.
``` 
2. Run `conda env create -f ./conda_env.yml` ([more info if you run into problems](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html#creating-an-environment-from-an-environment-yml-file))

```
Troubleshooting
---
If the above command gets stuck at "Resolving ....", it could be because you have default packages set in your `.condarc` file. In that case:
 1. Create a new environment with Python 3.7 without default pacakges:
`conda create --no-default-packages -n <environment_name> python=3.7`
 2. Then install each dependency from `conda_env.yml` **from the channel conda-forge**
`conda install -c conda-forge caiman pyqtgraph ...`
```
3. That's it!

### Step 3: Setup CaImAn manager
Setup CaImAn manager using this ([guide](https://caiman.readthedocs.io/en/master/Installation.html#setting-up-caimanmanager))

## Installing plugins
**NOTE:** These plugins are not required when using basic features of VIEW. They can be installed later as and when required.
### RNMF
Repeat the same procedure as above, instead cloning from [this](https://gitlab.inf.uni-konstanz.de/ag-galizia/FUImaging) repository and navigating into the cloned folder.

### SimpleElastix
Although this plugin is supported, installation of this plugin takes a lot of time and is often tricky. [Here](https://simpleelastix.readthedocs.io/GettingStarted.html) is a guide.


## Installing VIEW
1. Open an Anaconda Powershell.
2. Activate the environment created [above](#pre-installation), using `conda activate view`
3. [Recommended] Get the latest tag of VIEW from [here](https://gitlab.inf.uni-konstanz.de/ag-galizia/view/-/tags). Install view by typing the following (replace `<tag name>` with the latest tag, e.g.: 0.8.9)

`pip install -U git+ssh://git@gitlab.inf.uni-konstanz.de/ag-galizia/view.git@<tag name>`

  [Not recommended] You could also install the latest developmental version of VIEW which might have minor issues:

`pip install -U git+ssh://git@gitlab.inf.uni-konstanz.de/ag-galizia/view.git@master`

**NOTE**:In case you get an error like:

`Command errored out with exit status 128: git clone -q 'ssh://****@gitlab.inf.uni-konstanz.de:ag-galizia/view.git' /tmp/pip-req-build-wg4mtskt Check the logs for full command output.`

Your ssh-agent is not running or does not know your credentials. On Windows, repeat steps 4, 5 and 6 of [Pre-Installation](#pre-installation). On Linux and Mac, repeat step 6 of [Pre-Installation](#pre-installation). Now try the above commands again.

## Done
You have installed VIEW!

## Updating VIEW
1. Open an Anaconda Powershell.
2. Activate the environment created [above](#pre-installation), using `conda activate view`
3. Update VIEW:
 - latest released (tagged) version: `pip install -U git+ssh://git@gitlab.inf.uni-konstanz.de/ag-galizia/view.git@<tag name>` (check the list of available tags (here)[https://gitlab.inf.uni-konstanz.de/ag-galizia/view/-/tags])
  - [advanced] current development version: `pip install -U git+ssh://git@gitlab.inf.uni-konstanz.de/ag-galizia/view.git@master`  
```
NOTE:
---
For VIEW version 0.8.11 and above, each version of VIEW is tied to particular versions of Tillvisionio and ILTIS that are installed during the upgrade even if you have newer version already installed. 
```  
4. You have updated VIEW to a new version!

# Installing as a developer

## In Short
1. [Prepare your computer for installing VIEW](#pre-installation)
2. [Download the source code](#step-1-download-and-organize-source-code)
2. [Install core dependencies](#step-3-installing-core-dependencies)
3. [Optional] [Install plugins](#step-4-installing-plugins)
4. [Install VIEW](#step-5-installing-view)
5. You're done!

## Step 2: Download and organize source code
1. Create a folder for organizing the source code of VIEW and projects on which it depends.
2. Open a terminal/Powershell and navigate into the newly created folder and clone the source code of the following repositories:

* VIEW: `git clone git@gitlab.inf.uni-konstanz.de:ag-galizia/view.git`
* CaImAn: `git clone https://github.com/flatironinstitute/CaImAn`
* Tillvision: `git clone git@gitlab.inf.uni-konstanz.de:ag-galizia/tillvisionio.git`
* ILTIS: `git clone git@gitlab.inf.uni-konstanz.de:ag-galizia/iltis.git`
* RNMF: `git clone git@gitlab.inf.uni-konstanz.de:ag-galizia/FUImaging.git`

Each command will create a new folder called "view" or "iltis" or "tillvisionio". These folders contains the source code of different repositories.

## Step 3: Installing core dependencies
1. [Install CaImAn](#step-3a-installing-caiman)
1. [Install tilvisionio](#step-3b-installing-tillvisionio)
2. [Install ILTIS](#step-3c-installing-iltis)

### Step 3a: Installing CaImAn
#### With Conda
Create a new environment and install CaImAn as described [above](#creating-a-python-environment-and-installing-caiman). 

#### Without Conda
1. Open a terminal/Powershell.
2. Create a new **Python 3.7** environment called `view` and activate it.
3. Navigate to the folder containing the source code of CaImAn `cd <path/to/folder>`
4. Install dependencies of CaImAn `pip install -r CaImAn/requirements_gpu.txt`
5. Install CaImAn `pip install ./CaImAn/`
6. Set some environment variables for CaImAn ([guide](https://caiman.readthedocs.io/en/master/Installation.html#setting-up-environment-variables)). Make sure to set only for your python environment and not globally.
7. Setup caimanmanager ([guide](https://caiman.readthedocs.io/en/master/Installation.html#setting-up-caimanmanager))


### Step 3b: Installing tillvisionio
1. Open a terminal/Powershell.
2. Activate the environment `view` created [above](#installing-caiman), for example using `conda activate <environment name>`
3. Navigate into the folder containing the source code of tillvisionio. `cd <drag the folder 'tillvisionio' here from file explorer>`. This folder was created in Step 6 of "Pre-Installation" above. Check that this folder contains the file `setup.py`.
4. Check the available tags either by checking "Repository"->"Tags" (on the left panel) or using the command `git tag` in Powershell.
5. Checkout a version you want to install using the command `git checkout <tag-name>`. Using the latest tag is recommended. You have successfully switched to the latest tag if you see the output `Note: switching to ..... Head is now at ......`(**If no tags exist,** checkout the master using `git checkout master`.)
6. Install tillvisionio: `pip install .` (Note the "." at the end)<br> (**NOTES:** (1) you might be prompted, multiple times, for your password associated with your ssh key for gitlab.inf.uni-konstanz.de (2) If you get an error at this stage saying **"failed to verify SSL certificate"**, try to do `pip install setuptools-scm` first and then `pip install .`)<br>
7. Installation of tillvisionio done! You can install ILTIS next.

### Step 3c: Installing ILTIS
Repeat the procedure used to install tillvisionio, instead this time navigating into the folder containing the source code of ILTIS (iltis)

## Step 4: Installing plugins
Install plugins if required using the guide [above](#installing-plugins)

## Step 5: Installing VIEW
Repeat the procedure used to install tillvisionio, instead this time navigating into the folder containing the source code of VIEW (view)

## Step 6: Done!
You have installed VIEW as a developer!


# Updating to latest version as a developer
VIEW is being developed together with ILTIS and tillvisionio. Hence it is highly recommended to use VIEW with contemporary versions of ILTIS and tillvisionio. Hence it is recommended to update ILTIS and tillvisionio before updating VIEW.

### Updating ILTIS as a developer
1. Activate the environment created [above](#pre-installation), for example using `conda activate <environment name>` or `pipenv shell`
2. Navigate into the folder containing the source code. `cd <drag the folder 'iltis' here from file explorer>`. This folder was created in Step 6 of "Pre-Installation" above. Check that this folder contains the file `setup.py`.
3. Checkout your master branch. `git checkout master`. This is required for the next step.
4. Update your repository to changes from remote:
`git pull origin master --tags`. If the output of this command is "Already up to date", no updates are available and you can skip the remaining steps.
5. Check the available tags either by checking "Repository"->"Tags" (on the left panel) or using the command `git tag` in Powershell.
6. Checkout a version you want to install using the command `git checkout <tag-name>`. Using the latest tag is recommended. You have successfully switched to the latest tag if you see the output `Note: switching to ..... Head is now at ......`(**If no tags exist,** checkout the master using `git checkout master`.)
7. Update the installation of ILTIS in your environment
`pip install -U ./`
<br> **NOTE:** you might be prompted, multiple times, for your password associated with your ssh key for gitlab.inf.uni-konstanz.de
## Updating tillvisionio
Repeat the same steps as for [updating ILTIS](#updating-iltis) above but by navgating into the folder "tillvisionio".

### Updating VIEW as a developer
Repeat the same steps as for [updating ILTIS](#updating-iltis) above but by navgating into the folder "view".
