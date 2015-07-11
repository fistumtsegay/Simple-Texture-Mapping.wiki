# **> Do you see error messages such as "VirtualCamera.h file does not exist"?**
*** What does such an error mean?**
Dev-Cpp is telling you it cannot find the user defined header files VirtualCamera.h, illuminatioModel.h and texture.h. Dev-Cpp is not searching at the right directory. The directory where Dev-Cpp will be looking for those files is set in the project options.
*** How can you fix the error?**
    1. Press Alt+P to display Project Options Windows
    2. Click Directories tab
    3. Click Include Directories tab
    4. If an invalid directory exists, select it and click Delete
    5. Click Browse Directoies button
    6. Select the directory where your project is located from the Browse for folder windows and clik OK
    7.  Click Add button
    8. Click Ok button