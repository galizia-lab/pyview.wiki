This page contains information about installing and updating VIEW. There are two ways of installing/ updating VIEW.

1. As a normal user (quick and easy) 
  - [Installing](#installing-view-as-a-normal-user) 
  - [Updating](#updating-view)
2. As a developer (more involved) 
  - [Installing](#installing-as-a-developer) 
  - [Updating](#updating-to-latest-version-as-a-developer)
 

# Installing VIEW as a normal user

## In Short
1. [Install Anaconda](install-anaconda)
3. [Create an environment](Creating-a-python-environment)
4. [Install VIEW](#installing-view)
5. You're done!

## Installing VIEW
1. Open terminal or Anaconda Powershell.
2. Activate the environment created [above](#creating-a-python-environment-and-installing-caiman), using `conda activate view_py310`
3. [Recommended] Take note of the latest tag of VIEW from [here](https://github.com/galizia-lab/pyview/tags). 
4. Install view by typing the following (replace `<tag name>` with the latest tag, e.g.: 0.8.9)

`pip install git+https://git@github.com/galizia-lab/pyview.git@<tag name>`

  [advanced] You could also install the latest developmental version of VIEW which might have minor issues:

`pip install git+https://git@github.com/galizia-lab/pyview.git@master`

**You have successfully installed VIEW!**

## Updating VIEW
1. Open terminal or Anaconda Powershell.
2. Activate the environment created [above](#creating-a-python-environment), using `conda activate view_py310`
3. Take note of the latest tag of VIEW from [here](https://github.com/galizia-lab/pyview/tags). Install view by typing the following (replace `<tag name>` with the latest tag, e.g.: 0.8.9)
`pip install git+https://git@github.com/galizia-lab/pyview.git@<tag name>`
[advanced] current development version: `pip install git+https://git@github.com/galizia-lab/pyview.git@master`  
```
NOTE:
---
For VIEW version 0.8.11 and above, each version of VIEW is tied to particular versions of Tillvisionio and ILTIS. This means that if newer versions are installed, they will be downgraded to the version specified by VIEW. Take care!
```  
**You have updated successfully VIEW to a new version!**

# Installing as a developer

## In Short
1. [Install Anaconda](install-anaconda)
2. [Download the source code](#step-1-download-and-organize-source-code)
3. [Create an environment](#step-2-creating-a-python-environment)
4. [Install VIEW](#step-3-installing-view)
5. [(optional) Install ILTIS and tillvisionio](#step-4-install-iltis-and-tillvisionio-in-developer-mode)
6. You're done!

## Step 1: Download and organize source code
1. Create a folder for organizing the source code of VIEW and projects on which it depends.
2. Open a terminal/Powershell and navigate into the newly created folder and clone the source code of the following repositories:

* VIEW: `git clone git@github.com/galizia-lab/pyview.git`
* Tillvision: `git clone git@github.com:galizia-lab/tillvisionio.git`
* ILTIS: `git clone git@github.com:galizia-lab/ILTIS.git`

Each command will create a new folder called "view" or "iltis" or "tillvisionio". These folders contains the source code of different repositories.

## Step 2: Creating a python environment
Follow instructions [here](Creating-a-python-environment), but instead using the conda file "conda_py310_dev_***.yml"

### Step 3: Installing view
1. Open a terminal/Powershell.
2. Activate the environment `view` created [above](#step-2-creating-a-python-environment), for example using `conda activate <environment name>`
3. Navigate into the folder containing the source code of view (for example: `cd <drag the folder 'pyview' here from file explorer>`). This folder was created in Step 1 [above](#step-1-download-and-organize-source-code). Check that this folder contains the file `pyproject.toml` by typing "ls" and then pressing enter.
4. Check the available tags either by checking "Repository"->"Tags" (on the left panel) or using the command `git tag` in Powershell.
5. Checkout a version you want to install using the command `git checkout <tag-name>`. Using the latest tag is recommended. You have successfully switched to the latest tag if you see the output `Note: switching to ..... Head is now at ......`(**If no tags exist,** checkout the master using `git checkout master`.)
6. Install view in developer mode: `pip install -e "./[dev]"` (Note the "." at the end)<br> (**NOTES:** (1) you might be prompted, multiple times, for your password associated with your ssh key for gitlab.inf.uni-konstanz.de (2) If you get an error at this stage saying **"failed to verify SSL certificate"**, try to do `pip install setuptools-scm` first and then `pip install -e "./[dev]"`)<br>
7. You have successfully installed view in developer mode!

### Step 4: Install ILTIS and tillvisionio in developer mode
Repeat the same procedure as you did above for install VIEW, except, by navigating into the folder "iltis"  or "tillvisio". Note that the commands to use here are `pip install -e "./"` as there are no specific development dependencies specified for "iltis" and "tillvisionio", in contrast to "view". It is important to install these two in developer mode (i.e., using `pip install -e .`), as installing view will automatically download and install versions of ILTIS and tillvisionio specified in its `pyproject.toml`. 


# Updating to latest version as a developer
VIEW is being developed together with ILTIS and tillvisionio. Please update ILTIS and tillvisionio whenever you update VIEW, so as to avoid issues due to compatibility.

### Updating VIEW as a developer
1. Activate the environment created [above](#step-2-creating-a-python-environment), for example using `conda activate <environment name>` or `pipenv shell`
2. Navigate into the folder containing the source code. `cd <drag the folder 'pyview' here from file explorer>`. This folder was created [above](#step-1-download-and-organize-source-code). Check that this folder contains the file `pyproject.toml`.
3. Sync metadata details (essentially metadata of changes) from the remote repository: `git fetch`
4. Checkout the branch from which you want to update ("master" or "dev"), e.g.: `git checkout master`. This is required for the next step.
5. [Optional, skip if not installing a tag] Check the available tags either here on GitHub (https://github.com/galizia-lab/pyview/tags)
6. Update your local repository with changes from remote:
`git pull --tags`. If the output of this command is "Already up to date", no updates are available and you can skip the remaining steps.
7. [Optional, skip if not installing a tag] Checkout a version you want to install using the command `git checkout <tag-name>`. Using the latest tag is recommended. You have successfully switched to the latest tag if you see the output `Note: switching to ..... Head is now at ......`(**If no tags exist,** checkout as branch directly, for example using `git checkout master`.)
8. Update the installation of VIEW in your environment
`pip install -e "./[dev]"`
<br> **NOTE:** you might be prompted, multiple times, for your password associated with your ssh key for github

## Updating ILTIS
Repeat the same steps as for [updating View](#updating-view-as-a-developer) above but by navigating into the folder "tillvisionio" and using the command "pip install -e ./"

### Updating tillvisionio as as developer
Repeat the same steps as for [updating View](#updating-view-as-a-developer) above but by navigating into the folder "tillvisionio" and using the command "pip install -e ./"