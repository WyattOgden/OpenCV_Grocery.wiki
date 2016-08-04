Welcome to the OpenCV_Grocery wiki!

# Creating Visual Studios Environment

For installing Opencv with the xFeatures2d library and the rest of the contributions, the following Github repository's were downloaded.

For OpenCV:https://github.com/opencv/opencv  
For OpenCV-contrib(extra libraries):https://github.com/opencv/opencv_contrib

This tutorial is ideal for installing/building OpenCV libraries with VisualStudios 14:http://dogfeatherdesign.com/opencv-3-0-microsoft-visual-studio-2015-cmake-and-c/

## NOTE:
Before building with C-MAKE, you must add the necessary modules from your OpenCV-contrib folder to your Opencv-master folder in the includes directory. Then in C-MAKE, make sure that the extra modules you need are checked, in the case of this project we needed xFeatures2d for the SURF algorithm.

Also, when linking the libraries with your newly created project, the input for additional dependencies must be of the following form:
opencv_core310d.lib  
opencv_highgui310d.lib  
opencv_imgproc310d.lib  
opencv_imgcodecs310d.lib  
opencv_video310d.lib  
opencv_videoio310d.lib  
opencv_xfeatures2d310d.lib  
opencv_flann310d.lib  
opencv_objdetect310d.lib  
opencv_calib3d310d.lib  
opencv_features2d310d.lib  
opencv_ximgproc310d.lib  
Instead of the format in the tutorial, which is (opencv_blahblah300d.lib)
If you follow these steps correctly and make the necessary adjustments, installation should be smooth, and you are ready to begin creating OpenCV projects.

Go to properties by right clicking on your project name in the solution explorer, go under C/C++, to Preprocessor.  
Under Preprocessor Definitions add: _CRT_SECURE_NO_WARNINGS

# Including libraries in main from include directory
Following the tutorial, your directory for includes should have been set to a directory like "c:\opencv-master\mybuild\install\include. Meaning that all includes you make start within this directory.

For example, opencv2 is a file within include that holds multiple libraries. To include a library from this folder the include looks like: `#include <opencv2\opencv.hpp>`.
