Tutorial about mapping an environment using a stereo camera. The RTAB-Map standalone application cannot use directly a stereo camera as input. However, it can process saved stereo images in a database or from a directory. It is what we will do here for this demonstration. 

_To actually use a stereo camera with RTAB-Map, refer to [stereo configuration](http://wiki.ros.org/rtabmap_ros/Tutorials/SetupOnYourRobot#Stereo_B_.28recommended.29) of the [rtabmap_ros](http://wiki.ros.org/rtabmap_ros) ROS package._ The database below was generated using this launch file [test_stereo_data_recorder.launch](https://github.com/introlab/rtabmap_ros/blob/master/launch/tests/test_stereo_data_recorder.launch) and a **calibrated** bumblebee camera: `roslaunch rtabmap_ros test_stereo_data_recorder.launch`

***

![stereo](https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/Tutorials/Stereo_indoor/stereo.png)

<a href="http://www.youtube.com/watch?v=6Zxkcsj7CVQ" target="_blank"><img src="https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/video_screenshots/StereoMapping.jpg"
 alt="video" title="video"/></a>

* Here are the main parameters changed from the defaults:

    | Parameter (GUI) | Parameter (code) | Value |
   | --- | --- | --- |
   | Odometry inlier distance | Odom/InlierDistance | 0.1 m |
   | Odometry minimum inliers | Odom/MinInliers | 10 |
   | Odometry max depth | Odom/MaxDepth | 10 m |
   | GFTT maximum corners | GFTT/MaxCorners | 500 |
   | Source detection rate | | 20 Hz |

## Process a directory of stereo images
 **New in RTAB-Map 0.10.0**
 * Download and unzip this archive [stereo20Hz.zip](https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/Tutorials/Stereo_indoor/stereo20Hz.zip) (138 MB) containing 1034 stereo images at 20 Hz. 
 * Load the configuration file `stereo.ini` in RTAB-Map (Menu Preferences->GUI Settings->"Load settings..." button).
 * Copy the calibration files `stereo_20Hz_left.yaml` and `stereo_20Hz_right.yaml` to RTAB-Map's calibration directory (default is `~/Documents/RTAB-Map/camera_info`). 
 * Open "Preferences" menu and click "Source" tab. Scroll down to "CameraStereoImages" section and change the "Path containing stereo images" from `/Users/mathieu/stereo20hz/left;/Users/mathieu/stereo20hz/right` to where you unzipped the archive.
 * Press start! When the mapping is finished, you should have something like the screenshot above.

## Process a database of stereo images
* Load this configuration file [stereo.ini](https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/Tutorials/Stereo_indoor/stereo.ini) in RTAB-Map (Menu Preferences->GUI Settings->"Load settings..." button).
 * Download this database [stereo_20Hz.db](https://docs.google.com/uc?id=0B46akLGdg-uaTGczdXIta0hrblU&export=download) (204 MB) containing 1034 stereo images at 20 Hz. 
 * Select this database as source: "Menu Detection -> Select source -> Database..."
 * Press start! When the mapping is finished, you should have something like the screenshot above.