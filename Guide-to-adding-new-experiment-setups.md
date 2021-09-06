# Step 1
Decide a value of view_loadExp to use. See [here](Loading-data-flags#view_loadexp) for existing values.

# Step 2
- Add this value and a short description to the documentation of the flag [here](Loading-data-flags#view_loadexp).
- Also add the same to the column "Selectable Options" for the flag "view_loadExp" in the file "view/flags_and_metadata_definitions/view_flags_definition.csv"

# Step 3
In the file "view/python_core/p1_class/\_\_init\_\_.py", create a new P1-class for your experimental setup. Depending on the format in which your data is stored, you have to subclass particular classes and override (reimplement) particular methods
- Single Wavelength data: 
   - Subclass "P1SingleWavelengthAbstract"
   - Override the methods "get_extensions" and "read_data", for example, as  in the classes P1SingleWavelengthTIF and P1SingleWavelengthTIF.
   - Optionally, override the method "get_p1_metadata_from_filenames", for example, as in the class P1SingleWavelengthLSM
- Dual Wavelength data in two separate files:
   - Subclass "P1DualWavelengthTIFTwoFiles"
   - Override the methods "get_extensions" and "read_data", for example, as  in the class P1DualWavelengthTill.
- Dual Wavelength data in a single file:
   - Subclass "P1DualWavelengthTIFSingleFile"
   - Override the methods "get_extensions" and "read_data"
- Notes:
   - Please pay attention to the documentation strings of the methods you are overriding. Methods having the same name might have slightly different return values. E.g.: The method "read_data" of "P1SingleWavelengthAbstract" and "P1DualWavelengthTIFTwoFiles" takes a single filename and returns a single numpy ndarray of format XYT containing raw data. In contrast, the method "read_data" of "P1DualWavelengthTIFSingleFile" takes a single filename and returns a tuple of two numpy ndarrays of format XYT, for 340nm and 380nm data.
   

# Step 4
Add the value of "view_loadExp" for your setup and the newly created P1-Class to the if-else ladder in the method "view/python_core/p1_class/\_\_init\_\_.py/get_empty_p1"

# Step 5
Congrats, you are done!