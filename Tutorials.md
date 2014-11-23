Tutorials of RTAB-Map. Installation instructions can be found [here](https://github.com/introlab/rtabmap/wiki/Installation).

## Robot RGB-D mapping (ROS)
If you want to use RTAB-Map with ROS, the easiest way is to use the ros-pkg provided, refer to [ROS#Demos ROS Demos]. Otherwise, you could use the RTAB-Map library in C++, giving the required inputs (see this [RGBDExample example] of usage).

### Robot configurations
 * This page shows how to integrate RTAB-Map on your robot.
  
  <a href="https://code.google.com/p/rtabmap/wiki/SetupOnYourRobot"><img src="https://raw.githubusercontent.com/introlab/rtabmap/doc/rgbd/setupA.png" alt="SetupOnYourRobot" width="400">

## Standalone RTAB-Map application

### Hand-held Kinect RGB-D Mapping
 * This tutorial shows how to use RTAB-Map out-of-the-box to map an environment using a hand-held Kinect.
  
  <a href="https://github.com/introlab/rtabmap/wiki/Kinect-mapping"><img src="https://raw.githubusercontent.com/introlab/rtabmap/doc/Tutorials/KinectMapping/5.png" alt="RGB-D Kinect mapping" width="400">

### Change RTAB-Map's parameters
 * This example shows how to change most used RTAB-Map's parameters.
  <a href="https://github.com/introlab/rtabmap/wiki/Change-parameters"><img src="https://raw.githubusercontent.com/introlab/rtabmap/doc/Tutorials/ChangeParameters/panel_1.png" alt="Parameters" width="400">

### Multi-session mapping
 * This tutorial shows a demonstration with real robot data for multi-session mapping. It is the data used in the paper "[Online Global Loop Closure Detection for Large-Scale Multi-Session Graph-Based SLAM](https://introlab.3it.usherbrooke.ca/mediawiki-introlab/images/e/eb/Labbe14-IROS.pdf)".

  <a href="https://github.com/introlab/rtabmap/wiki/Multi-session"><img src="https://raw.githubusercontent.com/introlab/rtabmap/doc/Tutorials/MultiSession/3.png" alt="Multi-session mapping" width="400">

### Appearance-based loop closure detection
 * This simple example shows how to process your own data set (images-only) with RTAB-Map.

  <a href="https://github.com/introlab/rtabmap/wiki/Loop-closure-detection"><img src="https://raw.githubusercontent.com/introlab/rtabmap/doc/Tutorials/ProcessADataSet/main_loop_detected.png" alt="Appearanced-based mapping" width="400">

### Benchmark loop closure detection
 * This tutorial shows how to use rtabmap-console tool to process all data sets in the paper "[Appearance-Based Loop Closure Detection for Online Large-Scale and Long-Term Operation](https://introlab.3it.usherbrooke.ca/mediawiki-introlab/images/b/bc/TRO2013.pdf)", then using MATLAB and ground truth files to show Precision/Recall curves.

  <a href="https://github.com/introlab/rtabmap/wiki/Benchmark"><img src="https://raw.githubusercontent.com/introlab/rtabmap/doc/Tutorials/Benchmark/Precision_Recall_TRO.png" alt="Benchmark" width="400">

### Plot statistics
 * This tutorial will show the power of GUI for online monitoring of the core process. 

  <a href="https://github.com/introlab/rtabmap/wiki/Plot-statistics"><img src="https://raw.githubusercontent.com/introlab/rtabmap/doc/Tutorials/PlotStatistics/figure1_attributes.png" alt="Statistics" width="400">

## C++ usage (library)

How to use RTAB-Map library in your C++ project.

 * [C++ usage example for RGB-D Mapping](https://github.com/introlab/rtabmap/wiki/CplusplusRGBD)
 * [C++ usage example for appearance-based loop closure detection only](https://github.com/introlab/rtabmap/wiki/CplusplusLoopClosure)