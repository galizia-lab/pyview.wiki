1. Create a development environment and install PyView for development as described [here](Installation-and-updating#step-2-creating-a-python-environment)
2. [Download and register test data](Download-and-register-test-data)
4. Open a terminal or Windows Powershell (might be open from before)
5. Activate test environment: `conda activate view_dev_py310`
6. Change directory to the root of the source code directory: `cd pyview`
7. Run individual tests or all tests as below:
   
   1. **All tests**: `nosetests -v`
   2. **Individual test**: `nosetests -v tests/<test_file>.py`