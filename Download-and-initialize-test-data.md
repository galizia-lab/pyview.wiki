1. **Download data as ZIP (~3GB):** Download a ZIP file containing PyView test data from https://doi.org/10.12751/g-node.4c44i5 by clicking on the green button that says "Download Archive"
2. **Extract data from ZIP file:** Extract zip file into a drive/folder with sufficient free space.
3. **Open a terminal/Powershell**
5. **Activate the conda python environment that was created for testing:** `conda activate <name of test env>`
6. **Navigate into the root of the source code of pyview:** `cd ...`.
7. **Register the test data by running the script `setup_testing.py` in the folder `utility_scripts`:** `python utility_scripts/setup_testing.py`
8. **Run Unit tests**:
   1. All tests: `nosetests -v`
   2. Run specific test: `nosetests -v tests/<.....py>`


