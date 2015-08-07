Tutorial about mapping an environment using a stereo camera. The RTAB-Map standalone application cannot use directly a stereo camera as input. However, it can process saved stereo images in a database or from a directory. It is what we will do here for this demonstration. 

 * [Parameters](#parameters)  
 * [Process a directory of stereo images](#process-a-directory-of-stereo-images)  
  * [Process a directory of stereo images in ROS](#process-a-directory-of-stereo-images-in-ros)
 * [Process a database of stereo images](#process-a-database-of-stereo-images)
 * [Process a side-by-side stereo video (with calibration example)](#process-a-side-by-side-stereo-video-with-calibration-example)
  * [Calibration (only need to do this once by camera setup)](#calibration-only-need-to-do-this-once-by-camera-setup)
  * [Mapping](#mapping)

***

_To actually use a stereo camera with RTAB-Map, refer to [stereo configuration](http://wiki.ros.org/rtabmap_ros/Tutorials/SetupOnYourRobot#Stereo_B_.28recommended.29) of the [rtabmap_ros](http://wiki.ros.org/rtabmap_ros) ROS package._ The database below was generated using this launch file [test_stereo_data_recorder.launch](https://github.com/introlab/rtabmap_ros/blob/master/launch/tests/test_stereo_data_recorder.launch) and a **calibrated** bumblebee camera: `roslaunch rtabmap_ros test_stereo_data_recorder.launch`

***

![stereo](https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/Tutorials/Stereo_indoor/stereo.png)

<a href="http://www.youtube.com/watch?v=6Zxkcsj7CVQ" target="_blank"><img src="https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/video_screenshots/StereoMapping.jpg"
 alt="video" title="video"/></a>

## Parameters
* Here are the main parameters changed from the defaults:

    | Parameter (GUI) | Parameter (code) | Value |
   | --- | --- | --- |
   | Odometry inlier distance | Odom/InlierDistance | 0.1 m |
   | Odometry minimum inliers | Odom/MinInliers | 10 |
   | Odometry max depth | Odom/MaxDepth | 10 m |
   | Source detection rate | | 20 Hz |
  To generate a 2D map from the stereo camera in the "Graph view", you should enable "Occupancy from 3D cloud projection on the ground" under Preferences->"3D Rendering" panel.

## Process a directory of stereo images
 **New in RTAB-Map 0.10.0**
 * Download and unzip this archive [stereo_20Hz.zip](https://docs.google.com/uc?id=0B46akLGdg-uaMzMxaEFtU05ReWM&export=download) (132 MB) containing 1034 stereo images at 20 Hz. 
 * Load the configuration file `stereo.ini` in RTAB-Map (Menu Preferences->GUI Settings->"Load settings..." button).
 * Copy the calibration files `stereo_20Hz_left.yaml` and `stereo_20Hz_right.yaml` to RTAB-Map's calibration directory (default is `~/Documents/RTAB-Map/camera_info`). 
 * Open "Preferences" menu and click "Source" tab. Scroll down to "CameraStereoImages" section and change the "Path containing stereo images" from `/Users/mathieu/stereo20hz/left;/Users/mathieu/stereo20hz/right` to where you unzipped the archive (**note the two folders split with ';'**).
 * Press start! When the mapping is finished, you should have something like the screenshot above.

#### Process a directory of stereo images in ROS
 * Clone this forked [bag_tools](https://github.com/matlabbe/srv_tools) package in your catkin workspace (this is a fork of the [original package](https://github.com/srv/srv_tools) with only this file [stereo_sequence_publisher.py](https://github.com/matlabbe/srv_tools/blob/indigo/bag_tools/scripts/bag_tools/stereo_sequence_publisher.py) added)

 ```bash
$ cd ~/catkin_ws
$ git clone https://github.com/matlabbe/srv_tools.git src/srv_tool
$ catkin_make
```

 * Then call the launch file contained in the ZIP file above:

 ```bash
$ cd stereo_20Hz
$ roslaunch stereo_20Hz.launch
```

## Process a database of stereo images
 * Load this configuration file [stereo.ini](https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/Tutorials/Stereo_indoor/stereo.ini) in RTAB-Map (Menu Preferences->GUI Settings->"Load settings..." button).
 * Download this database [stereo_20Hz.db](https://docs.google.com/uc?id=0B46akLGdg-uaTGczdXIta0hrblU&export=download) (204 MB) containing 1034 stereo images at 20 Hz. 
 * Select this database as source: "Menu Detection -> Select source -> Database..."
 * Press start! When the mapping is finished, you should have something like the screenshot above.

## Process a side-by-side stereo video (with calibration example)
 **New in RTAB-Map 0.10.1**
 * Load this configuration file [stereo.ini](https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/Tutorials/Stereo_indoor/stereo.ini) in RTAB-Map (Menu Preferences->GUI Settings->"Load settings..." button).
 * Download these videos [stereo20Hz_chessboard33mm.avi](https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/Tutorials/Stereo_indoor/stereo20Hz_chessboard33mm.avi) (5 MB) and [stereo20Hz_test.avi](https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/Tutorials/Stereo_indoor/stereo20Hz_test.avi) (8 MB). The first one will be used for calibration. I think you should have installed OpenCV with h264 codec support (e.g., OpenCV is built with FFMPEG+x264) to read these videos.

#### Calibration (only need to do this once by camera setup) ####
 * Open "Preferences" menu and click "Source" tab. Select "Stereo" source type, set a name for the calibration name field (e.g. the camera name like "bumblebee"), select under Stereo group box the "Video Side-by-Side" driver, select `stereo20Hz_chessboard33mm.avi` video file and left unchecked "Rectify image" checkbox:
 ![stereo](https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/Tutorials/Stereo_indoor/video1.jpeg)
 * Click "Calibrate", you should see the Calibration dialog opening and already processing the calibration video:
 ![stereo](https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/Tutorials/Stereo_indoor/video2.jpeg)
 * If you use your own calibration video, move the chessboard as in this demonstration video (x axis, y axis, size and skew).
 * Wait until the button "Calibrate" is enabled (don't forget to set the chessboard size, here is 0.033 m), then click on it to start the calibration (**it may take a couple of minutes!**):
 ![stereo](https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/Tutorials/Stereo_indoor/video3.jpeg)
 ![stereo](https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/Tutorials/Stereo_indoor/video4.jpeg)
 * When the calibration is done, click on "Export calibration (*.yaml)". Don't change the saving folder, which is the one used to look for calibration files:
 ![stereo](https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/Tutorials/Stereo_indoor/video5.jpeg)
 * Close the Calibration dialog. 

#### Mapping ####
 * Back to Preferences dialog under Source tab, select `stereo20Hz_test.avi` video file and check the "Rectify image" checkbox:
 ![stereo](https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/Tutorials/Stereo_indoor/video6.jpeg)
 * Close the Preferences dialog.
 * Press start! When the mapping is finished, you should have something like this:
 ![stereo](https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/Tutorials/Stereo_indoor/video7.jpeg)