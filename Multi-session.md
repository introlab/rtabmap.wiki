**Update**: While this tutorial should still work, it is slightly outdated as maps created with recent RTAB-Map versions don't require an INI file to be merged (parameters are saved in database for convenience). Follow this [multi-session tutorial with RTAB-Map Tango](https://github.com/introlab/rtabmap/wiki/Multi-Session-Mapping-with-RTAB-Map-Tango) instead.

We will process consecutively five input databases that contain data taken from a robot during five mapping sessions. Databases at 1 Hz (smaller size) are provided with the respective RTAB-Map settings file. The databases were created from the ROS bags on [ROS](http://wiki.ros.org/rtabmap_ros#Multi-session_mapping) page by using [data_recorder](http://wiki.ros.org/rtabmap_ros#data_recorder) node. See this paper for details: "[Online Global Loop Closure Detection for Large-Scale Multi-Session Graph-Based SLAM](https://introlab.3it.usherbrooke.ca/mediawiki-introlab/images/e/eb/Labbe14-IROS.pdf)". ![Analytics](https://ga-beacon-279122.nn.r.appspot.com/UA-56986679-3/multi-session?pixel)

[[doc/Tutorials/MultiSession/3.png]]

<img src="https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/Tutorials/MultiSession/4.png" alt="AZIMUT3" width="400">

## Downloads
### 1 Hz
 **Updated 2015/09/21**: Synchronized laser scans and images with odometry.
 * [map1_1Hz.db.zip](https://drive.google.com/uc?id=0B46akLGdg-uaTkYtOHFibHcyOXc)
 * [map2_1Hz.db.zip](https://drive.google.com/uc?id=0B46akLGdg-uaMkFaN0Vuei1WNW8)
 * [map3_1Hz.db.zip](https://drive.google.com/uc?id=0B46akLGdg-uacnotLXBPZzFzVlU)
 * [map4_1Hz.db.zip](https://drive.google.com/uc?id=0B46akLGdg-uaZS0zZFBTR0MzX1U)
 * [map5_1Hz.db.zip](https://docs.google.com/uc?id=0B46akLGdg-uaclNTRU1HeGsxQlU)
 * [multi-session1Hz.ini](https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/Tutorials/MultiSession/multi-session1Hz.ini)

## Load settings

For these experiments, some parameters are modified from the default ones. To simplify, a settings file is provided with the map data above. Open RTAB-Map, then go in Window -> Preferences -> General settings (GUI). Click on "Load settings (*.ini)" and select the settings file downloaded (multi-session1Hz.ini).

## Set database source
While in the Preferences dialog, select "Source" on the left. Scroll down, check "Database source" and select the first database downloaded (map1_1Hz.db). Odometry was saved in databases so leave uncheck "Ignore odometry". Now scroll up to "Input rate" and set 1 Hz. Press "Ok" to close the dialog.

 [[doc/Tutorials/MultiSession/1.png]]

## Initialization 
 * Do File -> "New Database".
 * For visualization, it is recommended to show the "3D Map", "Loop closure detection" and "Graph view" panels. To open these panels, select "Window" -> "Show view".

## Start mapping 
 * Press start! (or Edit->Start)
 * When the mapping of the first map is done, the process should pause itself. Press stop and now process the second map. Select Detection->"Select source"->"Database...", and chose the second database (map2_1Hz.db). Redo this step after map 2 is finished, then for maps 3, 4 and 5. You should see something like this (note this video is not the actual first database):

  <a href="http://www.youtube.com/watch?v=c0qrEd5rR7M" target="_blank"><img src="https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/video_screenshots/demorobotmapping.jpeg"
 alt="video" title="video"/></a>

## Show the global map and global graph
During the online mapping, only the local map and local graph can be visualized. After processing the data or when you do "Pause", you can request that the core generates the global graph for you. To show the global map and the global graph, select Edit->"Download graph only", then in the dialog, select "Global map optimized" (you can try the other options to see what happens). 

 [[doc/Tutorials/MultiSession/2.png]]

From RTAB-Map 0.7.1, you can press key "2" in the cloud view to show maps segmented with different colors.

 [[doc/Tutorials/MultiSession/5.jpg]]

## Results
If you don't want to process all the data above and just see the results in RTAB-Map, two resulting output databases can be downloaded here (**note that these maps were done before 2015/09/21 update above**):
 * [5MappingSessions_OnlineConstraint700ms.db.zip](https://drive.google.com/uc?id=0B46akLGdg-uaYVpSZWpoSW1NTVE) (with online constraint to 700 ms, like in the example above)
 * [5MappingSessions_NoOnlineConstraint.db.zip](https://drive.google.com/uc?id=0B46akLGdg-uaRDVRZ2hHVEVIdlU) (without online constraint)
 * Sketchfab: https://skfb.ly/66FnV (no texture: https://skfb.ly/66zKA)

 * To load these databases, do File -> "Open database...".
 * Edit -> "Download all clouds (update cache)" and select "Global map optimized", this will download the global map with all point clouds data. You should see in "3D Map" view the map (you may need to scroll with the mouse to zoom out or turn the camera by clicking with the mouse in the view). If you want to see the occupancy grid map and the graph, open Window->"Show view" -> "Graph view". If it was not visible when downloading the map, you should re-download de graph (only the graph without the clouds) by clicking on Edit->"Download graph only". 

Here a video comparing the two resulting databases (with and without online constraint):

<a href="http://www.youtube.com/watch?v=XrnyhaxPCro" target="_blank"><img src="https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/video_screenshots/demomultisession.jpeg"
 alt="video" title="video"/></a>
 