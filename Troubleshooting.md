### Do you see error messages such as "VirtualCamera.h file does not exist"?
* What does such an error mean?

Dev-Cpp is telling you it cannot find the user defined header files VirtualCamera.h, illuminatioModel.h and texture.h. Dev-Cpp is not searching at the right directory. The directory where Dev-Cpp will be looking for those files is set in the project options.

* How can you fix the error?

1. Press Alt+P to display Project Options Windows

![Click Directories tab](https://github.com/fistumtsegay/Simple-Texture-Mapping/blob/master/images/troubleshooting/1.PNG)

2. Click Directories tab

![Click directories tab](https://github.com/fistumtsegay/Simple-Texture-Mapping/blob/master/images/troubleshooting/2.PNG)

3. Click Include Directories tab

![Click include directories tab](https://github.com/fistumtsegay/Simple-Texture-Mapping/blob/master/images/troubleshooting/3.PNG)

4. If an invalid directory exists, select it and click Delete

![Select and click delete](https://github.com/fistumtsegay/Simple-Texture-Mapping/blob/master/images/troubleshooting/4.PNG)

5. Click Browse Directories button

![Click browse directories tab](https://github.com/fistumtsegay/Simple-Texture-Mapping/blob/master/images/troubleshooting/5.PNG)

6. Select the directory where your project is located from the Browse for folder windows and click OK

![Select Project directory](https://github.com/fistumtsegay/Simple-Texture-Mapping/blob/master/images/troubleshooting/6.PNG)

7. Click Add button

![Click Add button](https://github.com/fistumtsegay/Simple-Texture-Mapping/blob/master/images/troubleshooting/7.PNG)

8. Click Ok button

![Click Ok button](https://github.com/fistumtsegay/Simple-Texture-Mapping/blob/master/images/troubleshooting/8.PNG)
