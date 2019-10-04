**Q:** I want to manually edit measurement list files. Is that okay?

**A:** That's perfectly fine. There are two important things to note here:
  * Please note that there is way to modify entries of the measurement list during creation by injecting code into the function "custom_func" of the script for creating measurement lists. This method could avoid repetition of work and improved reproducibility
  * The values in columns specified in the variable "overwrite_old_values" of the list creation script will be retained from existing files. This is a mechanism to ensure that any hand-written entries in list files do not get overwritten when a list file is recreated. Please make sure that the name of the column you manually edited is included in this variable. 

**Q:** Why can't I load my 380nm FURA meaurement in VIEW-gui?

**A:** TODO