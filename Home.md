# Simple Texture Mapping and Navigation with Virtual Camera
##Message to Students
 The program is written primarily to introduce you to texture mapping and navigation of a 3D scene using the OpenGL virtual camera. Before you attempt to read or use any of the code for your project, you MUST study and understand the theory of transformations, viewing pipeline, illumination model and texture mapping. You have to know this program is very trivial and far from complete and the coding style do not follow conventional software engineering practices. You are expected to submit a program according to the specifications in your guideline.
###Texture Mapping
The library I used for texture mapping is called SOIL(Simple OpenGL Image Library). You can read how to use functions of the library from the HTML file (soil.html located in the soil folder; which by the way you should download from the website http://www.lonesock.net/soil.html) and by going through the files in "Simple OpenGL Image Library\src". Once you have downloaded a zip from the website you have to configure Dev-Cpp using the following instructions (on Windows)
~~~~~~~~~~~~~~~~~~~~~~~
	1. Extract the zip folder to a folder of your choice
	2. Copy the contents of the folder "Simple OpenGL Image Library\src" found in the extracted folder to the folder "[Dev-Cpp installation directory]\Dev-Cpp\include"
	3. Copy the file "Simple OpenGL Image Library\lib\libSOIL.a" to "[Dev-Cpp installation directory]\Dev-Cpp\lib".
	4. Open Project->Project Options-> Parameters
	5. On the linker text area add "-lSOIL" at the start (without the double quotes)
~~~~~~~~~~~~~~~~~~~~~~~~
The code for texture mapping is separated in the header file (texture.h) and C++ implementation file (texture.cpp). The code for creating a texture, loading an image from the folder ".\images\" and specifying the nature of texture mapping is done by the abstract class Texture. The rest three classes(Door, Ground, and Wall) inherit from class Texture and implement how a primitive is drawn by specifying 2D texture coordinates and 3D geometric coordinates. [Content will be updated soon] 
###Virtual Camera Navigation
The program enables navigation of a 3D scene by pressing arrow keys in the x-z plane. The code for the virtual camera is separated in a header (VirtualCamera.h)  and C++ implementation (VirtualCamera.cpp) files. All you need to understand the code is basic trigonometry from your high school Math lessons. [I will include a short explanation of how the formula used in the program to move the virtual camera back and forth and rotate the camera clockwise and anti-clockwise are derived in this wiki page of this repository soon, however, you can use functionalities of the class by calling the right member functions]
###Other Features
Other features of the prgram include processing user keyboard input to
* To see wireframe rendering of the scene
* To open and close a door
* To speed up or down navigation with virtual camera

I hope this will give you a hint of how you shall start developing your programs. If you have any questions please do not hesitate to ask in the discussion forum I have created in Google Groups. You can join the group by sending requests to the Group <iframe id="forum_embed"
  src="javascript:void(0)"
  scrolling="no"
  frameborder="0"
  width="900"
  height="700">
</iframe>
<script type="text/javascript">
  document.getElementById('forum_embed').src =
     'https://groups.google.com/forum/embed/?place=forum/computergraphicsmicrolink'
     + '&showsearch=true&showpopout=true&showtabs=false'
     + '&parenturl=' + encodeURIComponent(window.location.href);
</script>
Best of Luck with your Projects,
Your instructor
