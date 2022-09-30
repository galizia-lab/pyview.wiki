# Summary:

1. [Create test environment](Create-test-environment)
2. [Download and initialise test data](Download-and-initialize-test-data)
3. Download source code: git clone …….
4. Open a terminal or Windows Powershell
5. Activate test environment: conda activate <environment_name>
6. Change directory to the root of the source code directory: cd pyview
7. Run individual tests or all tests as below:
   
   1. **All tests**: `nosetests -v`
   2. **Individual test**: `nosetests -v tests/<test_file>.py`