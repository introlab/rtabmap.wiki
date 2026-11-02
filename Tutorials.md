Tutorials of RTAB-Map. Installation instructions can be found [here](https://github.com/introlab/rtabmap/wiki/Installation).

### Hand-held Kinect RGB-D Mapping
* This tutorial shows how to use RTAB-Map out-of-the-box to map an environment using a hand-held Kinect.
  
    <a href="https://github.com/introlab/rtabmap/wiki/Kinect-mapping"><img src="https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/Tutorials/KinectMapping/5.png" alt="RGB-D Kinect mapping" width="400">

### Hand-held Stereo Mapping
* This tutorial shows how to use RTAB-Map to map an environment using a hand-held Stereo camera.
  
    <a href="https://github.com/introlab/rtabmap/wiki/Stereo-mapping"><img src="https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/Tutorials/Stereo_indoor/stereo.png" alt="Stereo mapping" width="400">

### Export Raster Layers to MeshLab (Bundler-format)
* This tutorial shows how to export a low resolution mesh from RTAB-Map to [MeshLab](http://meshlab.sourceforge.net/) with corresponding camera textures. In [MeshLab](http://meshlab.sourceforge.net/), we can then create a texture for the mesh from the exported cameras.

    <a href="https://github.com/introlab/rtabmap/wiki/Export-Raster-Layers-to-MeshLab-(Bundler-format)"><img src="https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/Tutorials/Texture/texture_tutorial.jpeg" alt="Texture tutorial" width="400">

### Robust Graph Optimization
* This example shows how to activate robust graph optimization.

    <a href="https://github.com/introlab/rtabmap/wiki/Robust-Graph-Optimization"><img src="https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/Tutorials/RobustGraphOptimization/example.png" alt="Robust graph optimization" width="400">

### Depth Calibration
* This example shows how calibrate the depth images to reduce distorsion at longer range.

    <a href="https://github.com/introlab/rtabmap/wiki/Depth-Calibration"><img src="https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/Tutorials/CLAMS/distortion_model.png" alt="Distorsion model" height="600">

### Change RTAB-Map's parameters
* This example shows how to change most used RTAB-Map's parameters.
    <a href="https://github.com/introlab/rtabmap/wiki/Change-parameters"><img src="https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/Tutorials/ChangeParameters/panel_1.png" alt="Parameters" width="400">

### Multi-session mapping
* This tutorial shows a demonstration with real robot data for multi-session mapping. It is the data used in the paper "[Online Global Loop Closure Detection for Large-Scale Multi-Session Graph-Based SLAM](https://introlab.3it.usherbrooke.ca/mediawiki-introlab/images/e/eb/Labbe14-IROS.pdf)".

    <a href="https://github.com/introlab/rtabmap/wiki/Multi-session"><img src="https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/Tutorials/MultiSession/3.png" alt="Multi-session mapping" width="400">

### Multi-session mapping with RTAB-Map Tango
* This tutorial shows how to merge multiple scans taken with [RTAB-Map Tango](https://play.google.com/store/apps/details?id=com.introlab.rtabmap&hl=en).
    <a href="https://github.com/introlab/rtabmap/wiki/Multi-Session-Mapping-with-RTAB-Map-Tango"><img src="https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/Tutorials/MultiSessionTango/mesh.jpg" alt="Multi-session mapping Tango" width="400">

### Appearance-based loop closure detection
* This simple example shows how to process your own data set (images-only) with RTAB-Map.

    <a href="https://github.com/introlab/rtabmap/wiki/Loop-closure-detection"><img src="https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/Tutorials/ProcessADataSet/main_loop_detected.png" alt="Appearanced-based mapping" width="400">

### Benchmark loop closure detection
* This tutorial shows how to use rtabmap-console tool to process all data sets in the paper "[Appearance-Based Loop Closure Detection for Online Large-Scale and Long-Term Operation](https://introlab.3it.usherbrooke.ca/mediawiki-introlab/images/b/bc/TRO2013.pdf)", then using MATLAB and ground truth files to show Precision/Recall curves.

    <a href="https://github.com/introlab/rtabmap/wiki/Benchmark"><img src="https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/Tutorials/Benchmark/Precision_Recall_TRO.png" alt="Benchmark" width="400">

### Plot statistics
* This tutorial will show the power of GUI for online monitoring of the core process. 

    <a href="https://github.com/introlab/rtabmap/wiki/Plot-statistics"><img src="https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/Tutorials/PlotStatistics/figure1_attributes.png" alt="Statistics" width="400">

### ICP
* This tutorial discusses about ICP.
  
    <a href="https://github.com/introlab/rtabmap/wiki/ICP"><img src="https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/icp_error/icp.jpg" alt="ICP" width="400">


### Learned features with ONNX
* This tutorial shows how to use learned features (SuperPoint, ALIKED, DISK...), and matchers (LightGlue, SuperGlue) exported to ONNX, on CPU or GPU (CUDA, TensorRT, OpenVINO): [Learned features with ONNX](https://github.com/introlab/rtabmap/wiki/Learned-Features-with-ONNX).


### IROS 2014 Kinect Challenge
* This is more a example case than a tutorial but it shows how RTAB-Map was configured to be part of the winner's solution of the contest.

    <a href="https://github.com/introlab/rtabmap/wiki/IROS-2014-Kinect-Challenge"><img src="https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/IROS-Kinect-Challenge/combined.png" alt="IROS Kinect Challenge" width="400">

### C++ usage (library)

How to use RTAB-Map library in your C++ project.

* [C++ usage example for RGB-D Mapping](https://github.com/introlab/rtabmap/wiki/Cplusplus-RGBD-Mapping)
* [C++ usage example for appearance-based loop closure detection only](https://github.com/introlab/rtabmap/wiki/Cplusplus-Loop-Closure-Detection)