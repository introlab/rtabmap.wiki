Tutorial about mapping an environment using a hand-held Kinect.

 * [Scanning](#scanning)  
  * [Your first map!](#yourfirstmap)  
  * [Lost Odometry (RED screens!) ](#lostodometry)
  * [Restart/New mapping session](#restart)
  * [Open a previous mapping session](#open)
 * [Export scanned cloud](#export)
 * [Exporting TORO graph](#exporttoro)
 * [Increasing speed](#increasespeed)

***

[![video](https://raw.githubusercontent.com/introlab/rtabmap/doc/video_screenshots/desktop.jpeg)](http://www.youtube.com/watch?v=Nm2ggyAW4rw)

[![video](https://raw.githubusercontent.com/introlab/rtabmap/doc/video_screenshots/speedup.jpeg)](http://www.youtube.com/watch?v=Bh8WZsU4YC8)

<a name="scanning"/>
## Scanning

<a name="yourfirstmap"/>
### Your first map! 
 * Open RTAB-Map. At the first start, RTAB-Map tells you that it will put some data (database, screenshots...) in your documents folder.

  ```
$ rtabmap
```
  ![1.png](https://raw.githubusercontent.com/introlab/rtabmap/doc/Tutorials/KinectMapping/1.png)
  
  ![2.png](https://raw.githubusercontent.com/introlab/rtabmap/doc/Tutorials/KinectMapping/2.png)

 * (**RTAB-Map>=0.7.1**) When the GUI is opened, the actions are disabled like in the first screenshot below. You need to create a new database or open a previous session to continue to map in it. Here we will create a new database, so click on "File -> New database..." like in the second screenshot. The third screenshot shows the progress dialog telling that the database is initialized.
  
  ![101.png](https://raw.githubusercontent.com/introlab/rtabmap/doc/Tutorials/KinectMapping/101.png)
  
  ![102.png](https://raw.githubusercontent.com/introlab/rtabmap/doc/Tutorials/KinectMapping/102.png)
  
  ![103.png](https://raw.githubusercontent.com/introlab/rtabmap/doc/Tutorials/KinectMapping/103.png)

 * By default, the OpenNI driver is used for the Kinect sensor. If you have an ASUS Xtion, you may want to select OpenNI2 driver, as in the screenshot below. If RTAB-Map is built with Freenect, Freenect driver could be also used with the Kinect.
  
  ![104.png](https://raw.githubusercontent.com/introlab/rtabmap/doc/Tutorials/KinectMapping/104.png)
 * Start mapping using the "Start" button.
  
  ![105.png](https://raw.githubusercontent.com/introlab/rtabmap/doc/Tutorials/KinectMapping/3.png)
  
  ![4.png](https://raw.githubusercontent.com/introlab/rtabmap/doc/Tutorials/KinectMapping/4.png)

 * When a loop closure is found, the matching image is shown with a green background.
  
  ![5.png](https://raw.githubusercontent.com/introlab/rtabmap/doc/Tutorials/KinectMapping/5.png)

 * To see more clearly the loop closures found, you can open the "3D loop closure" panel: Window->Show view->3D Loop closure. By using numbers 1->5 on the keypad, you can change how point clouds are shown (random colors, axis oriented colors or RGB).
  
  ![6.png](https://raw.githubusercontent.com/introlab/rtabmap/doc/Tutorials/KinectMapping/6.png)
  
  ![7.png](https://raw.githubusercontent.com/introlab/rtabmap/doc/Tutorials/KinectMapping/7.png)

<a name="lostodometry"/>
### Lost Odometry (RED screens!) 
 * When the background turns RED, it means that odometry cannot be computed, i.e. the odometry is lost and the mapping cannot continue. These  events would cause RED screens:
  1. Featureless environments: white walls, uniform texture, dark areas, etc. Without enough features, odometry cannot be computed. Odometry quality would be over 100 for environments with enough visual features.
  2. "Empty space" environments: For sensors like the Kinect, good features are within around 0.4 to 4 meters of the sensor. By default, features farther than 4 meters are not used. For example, if you point the sensor over a clear area where there are no objects under 4 meters, there are good chances that the odometry will lose tracking.
  3. Too fast camera motion: If the camera is moved too fast, there will be less features to match between successive frames.
 * To recover from lost odometry, replace the camera where it failed to compute the odometry: the camera pose may be tracked again (the RED background disappears) and the mapping should continue. If you always lose odometry at the same place in your environment, try to add texture/objects to the scene to add more visual features to track. If you have a textured ground, you could tilt a little the camera to be able to track visual features from the ground.
  
  ![8.png](https://raw.githubusercontent.com/introlab/rtabmap/doc/Tutorials/KinectMapping/8.png)

 * To recover from lost odometry, you could also reset the odometry using "Detection -> Reset odometry" (on ROS: `$rosservice call /reset_odom`). Don't forget to replace the camera to a scene with a lot of texture before resetting, otherwise the odometry won't still be able to start at all (RED background will stay here). Resetting the odometry will make RTAB-Map to create a new map, so the map should disappear and a new one is shown:
   
  ![9.png](https://raw.githubusercontent.com/introlab/rtabmap/doc/Tutorials/KinectMapping/9.png)

 * When a loop closure is detected with the old map, it should re-appear:
  
  ![10.png](https://raw.githubusercontent.com/introlab/rtabmap/doc/Tutorials/KinectMapping/10.png)

 * Here a video example showing what happens on odometry reset and map merging.

  [![video](https://raw.githubusercontent.com/introlab/rtabmap/doc/video_screenshots/redscreens.jpeg)](http://www.youtube.com/watch?v=xbKVhZQFKgA)

<a name="restart"/>
### Restart/New mapping session
 * (**RTAB-Map>=0.7.1**) RTAB-Map has the ability to automatically merge mapping sessions together, like appending new scans to a previous map. When you press pause/resume, the mapping continues from the last pose in the same map. If you stop the mapping, then start again, a new map is created in the current database: when a loop closure will be found between the current mapping session and a previous one in the database, the maps will be merged together. When you want to start a new mapping session from a clean database, you should close the current one and create a new one, press "File->Close database" (note that a backup of the current database is automatically saved):
  
  ![105b.png](https://raw.githubusercontent.com/introlab/rtabmap/doc/Tutorials/KinectMapping/105b.png)
  
  ![105c.png](https://raw.githubusercontent.com/introlab/rtabmap/doc/Tutorials/KinectMapping/105c.png)

 * If you want to clear the current mapping session, press "Edit -> Delete memory".
  
  ![105a.png](https://raw.githubusercontent.com/introlab/rtabmap/doc/Tutorials/KinectMapping/105a.png)

<a name="open"/>
### Open a previous mapping session
 * (**RTAB-Map>=0.7.1**) If you want to continue mapping in a previously saved session or to export the point clouds of  a previous session, you can do: "File -> Open database...":
  
  ![120.png](https://raw.githubusercontent.com/introlab/rtabmap/doc/Tutorials/KinectMapping/120.png)
  
  ![121.png](https://raw.githubusercontent.com/introlab/rtabmap/doc/Tutorials/KinectMapping/121.png)
  
  ![122.png](https://raw.githubusercontent.com/introlab/rtabmap/doc/Tutorials/KinectMapping/122.png)

 * The database is initialized but nothing shown yet in the GUI. You should download the clouds from the database to the GUI to see them, press "Download all clouds (update cache)":
  
  ![123.png](https://raw.githubusercontent.com/introlab/rtabmap/doc/Tutorials/KinectMapping/123.png)

 * A small dialog should open with "Global map optimized" already selected, press OK and a progress dialog will open:
  
  ![124.png](https://raw.githubusercontent.com/introlab/rtabmap/doc/Tutorials/KinectMapping/124.png)

  ![125.png](https://raw.githubusercontent.com/introlab/rtabmap/doc/Tutorials/KinectMapping/125.png)

 * Now you should see the clouds of the previous session.
 
<a name="export"/>
## Export scanned cloud
 * You can export the point clouds in PCD or PLY formats: "File -> Export 3D clouds (`*`.ply `*`.pcd)".
  
  ![106.png](https://raw.githubusercontent.com/introlab/rtabmap/doc/Tutorials/KinectMapping/106.png)

 * The "Export 3D clouds..." dialog will open with some options to export the clouds. By default, the clouds are regenerated with more points and are assembled together:
  
  ![107.png](https://raw.githubusercontent.com/introlab/rtabmap/doc/Tutorials/KinectMapping/107.png)
  
  ![108.png](https://raw.githubusercontent.com/introlab/rtabmap/doc/Tutorials/KinectMapping/108.png)
  
  ![109.png](https://raw.githubusercontent.com/introlab/rtabmap/doc/Tutorials/KinectMapping/109.png)

 * When saved to PLY format, the cloud can be imported to any 3D applications, here imported in MeshLab:
  
  ![110.png](https://raw.githubusercontent.com/introlab/rtabmap/doc/Tutorials/KinectMapping/110.png)

 * When saved to PCD format, you can open the point clouds with **pcl_viewer**:
  ```
$ pcl_viewer cloud*
```

  ![13.png](https://raw.githubusercontent.com/introlab/rtabmap/doc/Tutorials/KinectMapping/13.png)
  
  ![14.png](https://raw.githubusercontent.com/introlab/rtabmap/doc/Tutorials/KinectMapping/14.png)

<a name="exporttoro"/>
## Exporting TORO graph
 * To know the constraints used in the graph, you can generate the TORO graph, this will save the poses of each node and the links (odometry and loop closure constraints) between them. You can select whether you want the graph optimized or not.
  
  ![15.png](https://raw.githubusercontent.com/introlab/rtabmap/doc/Tutorials/KinectMapping/15.png)
  ```
VERTEX3 1 -0.487161 0.497615 -0.457941 -0.140045 -0.190645 -0.440158
VERTEX3 2 -0.488029 0.496808 -0.456870 -0.139456 -0.190018 -0.439254
VERTEX3 3 -0.486170 0.499928 -0.457844 -0.140213 -0.190512 -0.441440
VERTEX3 4 -0.487552 0.496047 -0.457573 -0.137795 -0.190239 -0.439541
VERTEX3 5 -0.487681 0.495221 -0.457093 -0.138144 -0.189963 -0.438671
VERTEX3 6 -0.487354 0.495988 -0.458522 -0.138571 -0.190634 -0.439124
[...]
EDGE3 1 2 -0.001122 0.000234 0.002675 -0.001059 0.001952 -0.000275 1 0 0 0 0 0 1 0 0 0 0 1 0 0 0 1 0 0 1 0 1
EDGE3 2 3 -0.000257 -0.001027 0.000539 -0.000240 -0.000039 0.000980 1 0 0 0 0 0 1 0 0 0 0 1 0 0 0 1 0 0 1 0 1
EDGE3 3 4 -0.002841 -0.002771 0.001017 0.006640 -0.000192 0.000507 1 0 0 0 0 0 1 0 0 0 0 1 0 0 0 1 0 0 1 0 1
EDGE3 3 1 -0.000000 -0.000000 0.000000 0.000000 0.000000 0.000000 1 0 0 0 0 0 1 0 0 0 0 1 0 0 0 1 0 0 1 0 1
EDGE3 4 5 -0.000165 0.001504 -0.001403 0.000698 -0.000963 -0.000977 1 0 0 0 0 0 1 0 0 0 0 1 0 0 0 1 0 0 1 0 1
EDGE3 4 1 0.000000 0.000000 0.000000 -0.000000 0.000000 0.000000 1 0 0 0 0 0 1 0 0 0 0 1 0 0 0 1 0 0 1 0 1
EDGE3 4 2 0.000610 0.001493 0.001027 -0.001396 0.000515 -0.000822 1 0 0 0 0 0 1 0 0 0 0 1 0 0 0 1 0 0 1 0 1
EDGE3 5 6 0.000079 0.000609 -0.000993 0.000083 -0.000677 -0.000252 1 0 0 0 0 0 1 0 0 0 0 1 0 0 0 1 0 0 1 0 1
EDGE3 5 1 -0.002703 -0.000298 -0.001471 -0.002082 -0.001686 -0.000104 1 0 0 0 0 0 1 0 0 0 0 1 0 0 0 1 0 0 1 0 1
EDGE3 5 2 -0.000000 0.000000 0.000000 -0.000000 0.000000 -0.000000 1 0 0 0 0 0 1 0 0 0 0 1 0 0 0 1 0 0 1 0 1
EDGE3 5 3 -0.001887 0.000871 -0.008452 0.001067 -0.006083 -0.000940 1 0 0 0 0 0 1 0 0 0 0 1 0 0 0 1 0 0 1 0 1
EDGE3 6 7 -0.000337 -0.000881 -0.000683 0.000078 -0.000878 0.000886 1 0 0 0 0 0 1 0 0 0 0 1 0 0 0 1 0 0 1 0 1
EDGE3 6 1 -0.001197 0.005586 0.001946 -0.003419 0.001207 -0.004001 1 0 0 0 0 0 1 0 0 0 0 1 0 0 0 1 0 0 1 0 1
EDGE3 6 2 -0.001600 -0.002833 0.000011 -0.001111 0.000138 0.002364 1 0 0 0 0 0 1 0 0 0 0 1 0 0 0 1 0 0 1 0 1
EDGE3 6 3 -0.001129 0.009211 0.004070 -0.006041 0.002271 -0.004176 1 0 0 0 0 0 1 0 0 0 0 1 0 0 0 1 0 0 1 0 1
EDGE3 6 4 -0.000277 -0.001431 -0.001244 0.003501 -0.001753 -0.000819 1 0 0 0 0 0 1 0 0 0 0 1 0 0 0 1 0 0 1 0 1
[...]
```

<a name="increasespeed"/>
## Increasing speed
With RTAB-Map 0.7, you can use binary features to increase odometry speed. See the page [FastRGBDMapping](https://code.google.com/p/rtabmap/wiki/FastRGBDMapping) for more information.

[![video](https://raw.githubusercontent.com/introlab/rtabmap/doc/video_screenshots/speedup.jpeg)](http://www.youtube.com/watch?v=Bh8WZsU4YC8)