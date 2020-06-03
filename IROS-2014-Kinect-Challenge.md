Some mapping results from the winners of the IROS 2014 Kinect Navigation Contest
![Analytics](https://ga-beacon-279122.nn.r.appspot.com/UA-56986679-3/iros-kinect-challenge?pixel)
## Introduction

One week before the [IROS 2014](http://www.iros2014.org) conference, I received an email from the [SV-ROS](http://www.meetup.com/SV-ROS-users/) **Maxed-Out** team telling me that they are using my code [RTAB-Map](http://introlab.github.io/rtabmap) (which is Open Source) for the [Kinect Robot Navigation Contest](http://www.iros2014.org/program/kinect-robot-navigation-contest) held during the conference. I am always glad to know when someone is using what I have done, so I said I will answer as fast as possible to any questions/problems they have before the contest. During the conference, since I was already in Chicago to present a [paper](https://introlab.3it.usherbrooke.ca/mediawiki-introlab/images/e/eb/Labbe14-IROS.pdf), I met them in person and I helped them with the parametrization of the algorithm... and good surprise, **they won the contest!** See their [official press release here](http://www.meetup.com/SV-ROS-users/pages/Winning_the_IROS2014_Microsoft_Connect_Challenge/). 

This contest featured robots (equipped only with a Kinect) navigating autonomously across multiple waypoints in a typical office environment. Before the autonomous navigation phase, the first part of the contest was to map the environment so that the robot can plan trajectories in it. The robot is driven through the environment to incrementally create a 2D map (like a top view map of an office), using only its sensors. Sensors are not perfect, so the map can be misaligned over time. These errors can be minimized when the robot detects when it comes back to a previously visited area, a process called loop closure detection. This mapping approach is known as Simultaneous Localization And Mapping (SLAM). SLAM is used when the robot doesn’t have a map already built of the environment and when it doesn’t have access to external global localization sensors (like a GPS) to localize itself. The mapping solution chosen by the SV-ROS team was my SLAM approach called RTAB-Map (Real-Time Appearance-Based Mapping). I will discuss here more technically about the RTAB-Map part of the solution.


## The robot
The robot was an Adept MobileRobots Pioneer 3 DX equipped with a Kinect sensor. The up-facing camera was only used by the scoring computer (detecting patterns on the ceiling to localize the robot). The RTAB-Map ROS setup was based on the "[Kinect + Odometry + Fake 2D laser from Kinect](http://wiki.ros.org/rtabmap_ros/Tutorials/SetupOnYourRobot#Kinect_.2B-_Odometry_.2B-_Fake_2D_laser_from_Kinect)" configuration. The "2D laser" was simulated using the Kinect and the [depthimage_to_laserscan](http://wiki.ros.org/depthimage_to_laserscan#depthimage_to_laserscan) ros-pkg. In this configuration, the robot is constrained to a plane (x,y and yaw).

[[doc/IROS-Kinect-Challenge/robot.png]] Source: [IROS 2014](http://www.iros2014.org/program/kinect-robot-navigation-contest)

## Contest environment
The challenge was held in the exhibit room in the Palmer House Hotel. Since RTAB-Map's loop closure detection is based on visual appearance of the environment, the repetitive texture on the carpet made it very challenging. When there were only discriminative visual features on the floor (like a long hall), loop closures could be found with images from different locations, thus causing big errors in the map. To avoid this problem, just 2 minutes before the official mapping run, we have set a parameter to ignore 30% of the bottom image for features extraction. We didn't have the chance to test it before the official mapping run, only we could do is to cross our fingers that no wrong loop closures would be found!

| Contest environment | Filtering visual features of the floor |
| --- | --- |
| <img src="https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/IROS-Kinect-Challenge/palmerhouse.jpg" alt="Palmer House" width="290"> | <img src="https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/IROS-Kinect-Challenge/features.png" alt="features" width="290"> |

## Results
After the mapping, no wrong loop closures were found. However, the robot missed a loop closure on the bottom of the map (because the camera was not facing the same direction), causing a wall at the end of the hall. This is a case when exploring an unknown environment, it would be better to do occasionally a 360 to see more images at different angles to find more loop closures when revisiting an area "backward". However, using [rtabmap-databaseViewer](https://github.com/introlab/rtabmap/wiki/Tools#database-viewer) tool, a loop closure between locations before and after exploring the hall could be detected (by reprocessing data included in the database). The result is an aligned bottom corner. There's still a misalignment on the middle-top, but the map was good enough in the time we had to do the navigation part of the contest. Section [Updated Results](https://github.com/introlab/rtabmap/wiki/IROS-2014-Kinect-Challenge#updated-results) shows results with these remaining errors corrected. The loop closures are shown in red.

| After first mapping | Used for navigation | Updated results (after the challenge) |
| --- | --- | --- |
| <img src="https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/IROS-Kinect-Challenge/raw.png" alt="raw" width="180"/> | <img src="https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/IROS-Kinect-Challenge/raw_corrected.png" alt="raw_corrected" width="180"/> | <img src="https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/IROS-Kinect-Challenge/updated.png" alt="updated" width="180"/>  |

During the autonomous navigation phase, RTAB-Map was set in localization mode with the pre-built map. By detecting "loop closures" with the previous map, the robot is relocalized so it can efficiently plan its trajectories through the environment.

## Updated Results

[[[doc/video_screenshots/iros2014.jpeg]]](http://www.youtube.com/watch?v=_qiLAWp7AqQ)

In this section, I will show a parametrization of RTAB-Map that I did after the challenge to automatically find more loop closures. The video above can be reproduced using the data here:
 * RTAB-Map database: [IROS14-kinect-challenge.db](https://drive.google.com/open?id=0B46akLGdg-uaeFFWUUZWX2hsaVE&authuser=0) 
 * RTAB-Map parameters: [IROS14-kinect-challenge.ini](https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/IROS-Kinect-Challenge/IROS14-kinect-challenge.ini)

You can open RTAB-Map (standalone, not the ros-pkg) using the configuration file above, then set "Source from database" and select the database above. Set Source rate to 2 Hz and press start, this should reproduce the video above. Here the principal parameters modified from the defaults:
 ```
// -Filter 30% bottom of the image
// -Maximum depth of the features is 4 meters
Kp/RoiRatios=0 0 0 0.3
Kp/MaxDepth=4

// -Loop closure constraint, computed visually
LccBow/Force2D=true
LccBow/InlierDistance=0.05
LccBow/MaxDepth=4
LccBow/MinInliers=3

// -Refining visual loop closure constraint using 
//   2D icp on laser scans
LccIcp/Type=2
LccIcp2/CorrespondenceRatio=0.5
LccIcp2/VoxelSize=0

// -Disabled local loop closure detection based on time.
// -Optimize graph from the graph beginning, to 
//   have same referential when relocalizing to this 
//   map in localization mode.
RGBD/LocalLoopDetectionTime=false
RGBD/OptimizeFromGraphEnd=false

// -Extract more SURF features
SURF/HessianThreshold=60

// Run this for a description of the parameters:
$ rosrun rtabmap rtabmap --params
```

The following pictures show a comparison of the results with and without loop closures:

|  | Odometry-only | With loop closures |
| --- | --- | --- |
| 2D Map | <img src="https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/IROS-Kinect-Challenge/top_map_raw.png" alt="top_map_raw" width="200"/> | <img src="https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/IROS-Kinect-Challenge/top_map.png" alt="top_map" width="200"/> |
| 3D Cloud | <img src="https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/IROS-Kinect-Challenge/top_cloud_raw.png" alt="top_cloud_raw" width="200"/>  | <img src="https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/IROS-Kinect-Challenge/top_cloud.png" alt="top_cloud" width="200"/>  |
| 2D Map + 3D Cloud | <img src="https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/IROS-Kinect-Challenge/top_combined_raw.png" alt="top_combined_raw" width="200"/> | <img src="https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/IROS-Kinect-Challenge/top_combined.png" alt="top_combined" width="200"/> |

| 3D Cloud (download here: [cloud.ply](https://drive.google.com/open?id=0B46akLGdg-uaSHR4VmF4NXVKRE0&authuser=0)) | 3D Cloud + 2D Map (saved with [map_server](http://wiki.ros.org/map_server): [map.pgm](https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/IROS-Kinect-Challenge/map.pgm) and [map.yaml](https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/IROS-Kinect-Challenge/map.yaml) ) |
| --- | --- |
| <img src="https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/IROS-Kinect-Challenge/cloud.png" alt="cloud" width="290"/> | <img src="https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/IROS-Kinect-Challenge/combined.png" alt="combined" width="290"/> |

## Conclusion
SV-ROS team has created a great solution for autonomous navigation and they won the IROS 2014 Kinect Navigation Contest. I'm glad that my algorithm RTAB-Map is part of it. It was really nice to meet all the guys of this team, they were very motivated, enthusiast and all their efforts were rewarded. This post has described technically the mapping approach used by the team and has shown some promising results using visual features for loop closure detection on a robot equipped only with a Kinect. 