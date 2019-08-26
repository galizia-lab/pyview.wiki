# Installation
1. [Clone](https://docs.gitlab.com/ee/gitlab-basics/command-line-commands.html#start-working-on-your-project) or [Download](https://docs.gitlab.com/ee/user/project/repository/#download-source-code) and unzip the repository to a folder
2. Create a new **Python 3.7** environment for analysis using conda ([guide](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html)), pipenv ([guide](https://pipenv.readthedocs.io/en/latest/basics/#example-pipenv-workflow)), venv or any other python environment manager. (**Please specify that a Python 3.7 environment is required when typing in the create command**)
3. Activate the environment, for example using `conda activate <environment name>` or `pipenv shell`
4. [Optional] Checkout the particular version of view that you want to install (see [below](#choosing-particular-version))
4. Install the package "view" using `pip install <path to the folder containing the repository>` <br> **NOTE:** you might be prompted, multiple times, for your password associated with your ssh key for git.uni-konstanz.de
5. Installation is complete!

# Choosing particular version
* If you are downloading the code directly from Gitlab, then choose the appropriate tag and download the corresponding zip file.

**OR**

* If you have cloned the code with git, use the command "git checkout \<tag name\>" to checkout the particular version of the code before installing.

# Updating to latest version
1. [Download](https://docs.gitlab.com/ee/user/project/repository/#download-source-code) the latest version of the code and unzip the repository to a folder **OR** [update your previously cloned repository](https://docs.gitlab.com/ee/gitlab-basics/start-using-git.html#download-the-latest-changes-in-the-project)
2. Activate the environment, for example using `conda activate <environment name>` or `pipenv shell`
3. ReInstall the package "view" using `pip install <path to the folder containing the repository>`<br> **NOTE:** you might be prompted, multiple times, for your password associated with your ssh key for git.uni-konstanz.de
4. VIEW has been updated to the latest version!
