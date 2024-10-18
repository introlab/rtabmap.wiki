Tutorial about mapping an environment using saved stereo images in a database, from a directory or a side-by-side video file. If you have a Bumblebee2 stereo camera, RTAB-Map can already use it (see Source menu). To use a stereo camera under **ROS**, see this [tutorial](http://wiki.ros.org/rtabmap_ros/Tutorials/StereoHandHeldMapping). ![Analytics](https://ga-beacon-279122.nn.r.appspot.com/UA-56986679-3/stereo-mapping?pixel)

* [Parameters](#parameters)  
* [Process a directory of stereo images](#process-a-directory-of-stereo-images)  
    * [Process a directory of stereo images in ROS](#process-a-directory-of-stereo-images-in-ros)
* [Process a database of stereo images](#process-a-database-of-stereo-images)
* [Process a side-by-side stereo video (with calibration example)](#process-a-side-by-side-stereo-video-with-calibration-example)
    * [Calibration (only need to do this once by camera setup)](#calibration-only-need-to-do-this-once-by-camera-setup)
    * [Mapping](#mapping)

***

_To use a any stereo camera with RTAB-Map under ROS, refer to [stereo configuration](http://wiki.ros.org/rtabmap_ros/Tutorials/SetupOnYourRobot#Stereo_B_.28recommended.29) of the [rtabmap_ros](http://wiki.ros.org/rtabmap_ros) ROS package._ The database below was generated using this launch file [test_stereo_data_recorder.launch](https://github.com/introlab/rtabmap_ros/blob/master/launch/tests/test_stereo_data_recorder.launch) and a **calibrated** Bumblebee2 camera: `roslaunch rtabmap_ros test_stereo_data_recorder.launch`

***

![stereo](https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/Tutorials/Stereo_indoor/stereo.png)

<a href="http://www.youtube.com/watch?v=6Zxkcsj7CVQ" target="_blank"><img src="https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/video_screenshots/StereoMapping.jpg"
 alt="video" title="video"/></a>

# Process a directory of stereo images
 **New in RTAB-Map 0.10.0**
 1. Download and unzip this archive [stereo_20Hz.zip](https://docs.google.com/uc?id=0B46akLGdg-uaMzMxaEFtU05ReWM&export=download) (132 MB) containing 1034 stereo images at 20 Hz. (**Updated 15/09/15**)
 2. In Preferences->Source: 
     * set input rate to 20 Hz, 
     * set source type to stereo,
     * set calibration file path to path of `stereo_20Hz_left.yaml` of the archive,
     * scroll down to Stereo section and select Images driver
     * fill left images path and right images path with those in the archive
 3. Close Preferences, click on New database, then press start! When the mapping is finished, you should have something like the screenshot above.

## Process a directory of stereo images in ROS
1. Clone the [bag_tools](https://github.com/srv/srv_tools) package in your catkin workspace (the file [stereo_sequence_publisher.py](https://github.com/srv/srv_tools/blob/kinetic/bag_tools/scripts/stereo_sequence_publisher.py) is required)

    ```bash
    $ cd ~/catkin_ws
    $ git clone https://github.com/srv/srv_tools src/srv_tools
    $ catkin_make
    ```
  
2. Then call the launch file [stereo_20Hz.launch](https://gist.github.com/matlabbe/5731ce3b2bc25ec5e0295a80c9f5f671) after unzipping [stereo_20Hz.zip](https://docs.google.com/uc?id=0B46akLGdg-uaMzMxaEFtU05ReWM&export=download) in Downloads (**Updated 17/09/27**, backward compatibility with Indigo):

    ```bash
    $ cd Downloads/stereo_20Hz
    $ roslaunch stereo_20Hz.launch
    ```
    * **Issue Ubuntu 16.04/Kinetic**, if you get "`ImportError: No module named cv`" error, install `python-opencv` and do "`export PYTHONPATH=/usr/lib/python2.7/dist-packages:$PYTHONPATH`". For latest Kinetic updates, we need to change the following in [stereo_sequence_publisher.py](https://github.com/srv/srv_tools/blob/kinetic/bag_tools/scripts/stereo_sequence_publisher.py):
        ```cpp
        //import cv
        import cv2
        ...
            #image_l = cv.LoadImage(image_file_l)
            #image_r = cv.LoadImage(image_file_r)
            image_l = cv2.imread(image_file_l)
            image_r = cv2.imread(image_file_r)
        ```

# Process a database of stereo images
 1. Download this database [stereo_20Hz.db](https://docs.google.com/uc?id=0B46akLGdg-uaTGczdXIta0hrblU&export=download) (204 MB) containing 1034 stereo images at 20 Hz. 
 2. Create a new database File -> "New database...".
 3. Select the downloaded database as source: "Menu Detection -> Select source -> More options...", select database as source type, then scroll down to set the database path (just under Database group). Check "Ignore odometry...", uncheck "Use database stamps as input rate." and set Input rate at the top to 20 Hz. If you are asking to set detection rate and buffer to 0, answer "No".
 4. Press start! When the mapping is finished, you should have something like the screenshot above.

# Process a side-by-side stereo video (with calibration example)
 **New in RTAB-Map 0.10.1**
 1. Download these videos [stereo20Hz_chessboard33mm.avi](https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/Tutorials/Stereo_indoor/stereo20Hz_chessboard33mm.avi) (5 MB) and [stereo20Hz_test.avi](https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/Tutorials/Stereo_indoor/stereo20Hz_test.avi) (8 MB). Add `.avi` if downloaded videos don't have an extension. The first one will be used for calibration. I think you should have installed OpenCV with h264 codec support (e.g., OpenCV is built with FFMPEG+x264) to read these videos.

## Calibration (only need to do this once by camera setup)
 * Open "Preferences" menu and click "Source" tab. Select "Stereo" source type, set a name for the calibration name field (e.g. the camera name like "bumblebee"), select under Stereo group box the "Video Side-by-Side" driver, select `stereo20Hz_chessboard33mm.avi` video file and left unchecked "Rectify image" checkbox:
 ![stereo](https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/Tutorials/Stereo_indoor/video1.jpeg)
 * Make sure the input rate is set to 20 Hz like the video. Click "Calibrate", you should see the Calibration dialog opening and already processing the calibration video:
 ![stereo](https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/Tutorials/Stereo_indoor/video2.jpeg)
 * If you use your own calibration video, move the chessboard as in this demonstration video (x axis, y axis, size and skew).
 * Wait until the button "Calibrate" is enabled (don't forget to set the chessboard size, here is 0.033 m), you can also click on "Unlock" checkbox if it didn't turn enabled by the end of the video.
 * Click on "Calibrate" to start the calibration (**it may take a couple of minutes!**):
 ![stereo](https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/Tutorials/Stereo_indoor/video3.jpeg)
 ![stereo](https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/Tutorials/Stereo_indoor/video4.jpeg)
 * When the calibration is done, click on "Export calibration (*.yaml)". Don't change the saving folder, which is the one used to look for calibration files:
 ![stereo](https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/Tutorials/Stereo_indoor/video5.jpeg)
 * Close the Calibration dialog. 

## Mapping
 * Back to Preferences dialog under Source tab, select `stereo20Hz_test.avi` video file and check the "Rectify image" checkbox:
 ![stereo](https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/Tutorials/Stereo_indoor/video6.jpeg)
 * Check also "Generate disparity image and convert it to depth" to get better disparity estimation for this kind of environment.
   * Other option is to change the local stereo matching approach under Preferences (Advanced)->Stereo, uncheck "Use optical flow" and increase Window height to 15:
     ![stereo_SSD](https://user-images.githubusercontent.com/2319645/179018185-b0bfae87-92d6-4087-ba37-3e682758a903.png)
 * Close the Preferences dialog.
 * Click on "New database", then press "Start"! When the mapping is finished, you should have something like this:
 ![stereo](https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/Tutorials/Stereo_indoor/video7.jpeg)