ArUco is a minimal library for Augmented Reality applications based on OpenCV, developed at University of Córdoba (SPAIN)[(more info here)](https://www.uco.es/investiga/grupos/ava/node/26) that has become quite popular for Augmented Reality applications (like drawing an image where a binary marker is detected) but also for robotics POSE estimation due to the ability of ArUco to estimate the 3D position and orientation of detected markers in real world in camera coordinates.

The code requires a camera calibration to run properly (but you can skip this step just to test!). For this task you should print a calibration board [(like this one)](https://docs.google.com/viewer?url=https://raw.githubusercontent.com/javierre/ARcontent/master/aruco/camera-calibration-checker-board_9x7.pdf) and run the script `python camera_calibration.py`, that will process the images that you _should_ have previously recorded. To record these images, you can run `python savetofile.py` and press the space bar each time you want to save an image, and ESC to end. While recording images you must move the chessboard (or the camera) to cover all frame positions, so:
* the checkerboard is detected at the left and right edges of the field of view (X calibration)
* the checkerboard is detected at the top and bottom edges of the field of view (Y calibration)
* the checkerboard is detected at various angles to the camera ("Skew")
* the checkerboard fills the entire field of view (Size calibration)
* checkerboard tilted to the left, right, top and bottom (X,Y, and Size calibration) 

More information about calibration in:<br>
* [OpenCV](https://docs.opencv.org/2.4/doc/tutorials/calib3d/camera_calibration/camera_calibration.html)<br>
* [ROS](http://wiki.ros.org/camera_calibration/Tutorials/StereoCalibration)

<br>
Original images
<p align="center"><img align="center" src="https://raw.githubusercontent.com/javierre/ARcontent/master/aruco/calib_images/calibration.jpg" alt="Calibration c270" width="100%" ></p>

<br>
<br>
Detected corners
<p align="center"><img align="center" src="https://raw.githubusercontent.com/javierre/ARcontent/master/aruco/calib_images/calibration2.jpg" alt="Calibration c270" width="100%" ></p>


When you have done the calibration you can finally test the ArUco Tracker: <br>
`python aruco_tracker_esa.py` 

and test to point with your camera to some ArUco markers. By default the chosen dictionary is **DICT_6X6_250**, you can generate markers online with this tool: **[http://chev.me/arucogen/](http://chev.me/arucogen/)**, remember to specify in the code the size of your markers! (By default 0.10 meters). 


<p align="center"><img align="center" src="https://raw.githubusercontent.com/javierre/ARcontent/master/aruco/images/arucoboard.png" alt="Calibration c270" width="100%" ></p>


You can edit the file items.xml to set the image to display when the chosen marker is detected:

```
...

<marker name="4" markerid="4" file="scale-solar-system-for-23x35-poster-labeled.jpg"  scale="3">marker</marker>
<marker name="0" markerid="0" file="BGR" color="(255, 0, 0)"  scale="">marker</marker>
      
...
```

Some other parameters can be set in this file in xml.


<p align="center"><img align="center" src="https://raw.githubusercontent.com/javierre/ARcontent/master/aruco/images/marker_axes.png" alt="Marker Axes" width="100%" ></p>


<p align="center"><img align="center" src="https://raw.githubusercontent.com/javierre/ARcontent/master/aruco/images/markerAR.png" alt="Marker AR" width="100%" ></p>



Several markers can be detected at the same time (being quite interesting for pose estimation and error correction):

<p align="center"><img align="center" src="https://raw.githubusercontent.com/javierre/ARcontent/master/aruco/images/boardsnoaxes.png" alt="Markers" width="100%" ></p>



<p align="center"><img align="center" src="https://raw.githubusercontent.com/javierre/ARcontent/master/aruco/images/boardsaxes.png" alt="Markers" width="100%" ></p>


To obtain the real 3D Pose of the marker, you must set **printmarker3dPOSE** to True (it is already by default):

```
if printmarker3dPOSE:
     print("Marker "+str(ids[i][0])+" tvec: "+str(tvec[i])+" rvec: "+str(rvec[i]))
```

This POSE is given in camera coordinates:

<p align="center"><img align="center" src="https://raw.githubusercontent.com/javierre/ARcontent/master/aruco/images/cameraframe.png" alt="Camera frame" width="100%" ></p>



[See code and files here](../tree/master/aruco)


These scripts are written in Python3. You need to specify the markers size, by default is: `markerssize = 0.10 # meters by default`.


