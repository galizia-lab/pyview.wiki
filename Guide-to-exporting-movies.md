This page provides a step by step procedure for exporting movies for a list of animals. To see how different flags affect the movies created, please consult [this](Movie-gallery) page

### Step 1:
Copy/download [this](https://git.uni-konstanz.de/galizia/idl_python_translate/blob/master/VIEWtemplates/export_movies_template.py) template to your "Progs" folder (see [here](Recommended-folder-structure) for more info) and rename it to remove the "template" part of it's filename. Note that the template file is available as part of the source code you have downloaded while [installing/updating](Installation-and-updating).

### Step 2:
Open the file in a text editor and edit it as indicated:
![movie](uploads/0b639d4c62f9bc6bc76410e629ffa1ad/movie.png)

### Step 3:
Open a terminal/Powershell.

### Step 4:
Activate the environment created [during installation](Installation-and-updating#pre-installation), for example using `conda activate <environment name>` or `pipenv shell`

### Step 5:
Run the script. You can drag and drop the script from your file exporer to the terminal/powershell to get its full path.
```
python <full path of the script>
```