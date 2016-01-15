under construction...

# RGBD-SLAM Dataset 
Link: http://vision.in.tum.de/data/datasets/rgbd-dataset

#### Camera calibration
```
Image width		640 pixels
Image height	480 pixels
Focal length	525 pixels
Image center x	319.5 pixels
Image center y	239.5 pixels
Depth scale		5
```

#### Example
```ini
[Camera]
calibrationName=rgbdslam
type=0
rgbd\driver=6
RGBDImages\path_rgb=~/Downloads/rgbd_dataset_freiburg3_long_office_household/rgb_sync
RGBDImages\path_depth=~/Downloads/rgbd_dataset_freiburg3_long_office_household/depth_sync
RGBDImages\scale=5
Images\filenames_as_stamps=true
Images\gt_path=~/Downloads/rgbd_dataset_freiburg3_long_office_household/groundtruth.txt
Images\gt_format=1
```

# KITTI Dataset
Link: http://www.cvlibs.net/datasets/kitti/

#### Camera calibration
Extract [KITTI_calibrations.zip](https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/Tutorials/BenchmarkSLAM/KITTI_calibrations.zip) in `~/Documents/RTAB-Map/camera_info`.

#### Example
```bash
$ open ~/.rtabmap/rtabmap.ini
```

Camera parameters:
 ```ini
[Camera]
calibrationName=KITTI_07
type=1
stereo\driver=2
StereoImages\path_left=~/Downloads/KITTI/dataset/sequences/07/image_0
StereoImages\path_right=~/Downloads/KITTI/dataset/sequences/07/image_1
stereo\depthGenerated=false
Images\stamps=~/Downloads/KITTI/dataset/sequences/07/times.txt
Images\path_scans=~/Downloads/KITTI/dataset/sequences/07/velodyne
Images\scan_transform=-0.27 0 0.08 0 0 0
Images\scan_max_pts=130000
Images\gt_path=~/Downloads/KITTI/devkit/cpp/data/odometry/poses/07.txt
Images\gt_format=2
Images\scan_downsample_step=10
Images\scan_voxel_size=0.3
```

Core parameters:
```ini
[Core]
Rtabmap\CreateIntermediateNodes=true
Rtabmap\ImageBufferSize=0

Odom\Strategy=1
Odom\ImageBufferSize=0

GFTT\MinDistance=10
GFTT\QualityLevel=0.002

Icp\CorrespondenceRatio=0.1
Icp\Iterations=10
Icp\MaxCorrespondenceDistance=0.3
Icp\MaxTranslation=0
Icp\PointToPlane=true
Icp\VoxelSize=0
Icp\Epsilon=0.01

Reg\Strategy=0

Vis\EstimationType=1
Vis\PnPFlags=0
Vis\PnPReprojError=1
Vis\CorFlowWinSize=15
Vis\CorType=1
```
Note that `Reg\Strategy` can be set to 1 or 2 if the Velodyne path is set.

# The New College Vision and Laser Data Set
Link: http://www.robots.ox.ac.uk/NewCollegeData/index.php

```bash
$ rectify.exe Images/ Bumblebee-8090375-BiLUT-512x384.lut
$ uALogParser.exe NewCollege_3_11_2008__FinalLog.alog GPS --fields time,X,Y -o GPS
```

Camera parameters:
```
20 Hz
Image width	512 pixels
Image height	384 pixels
Focal length	389.956085 pixels
Image center x	254.903519 pixels
Image center y	201.899490 pixels
Camera baseline	0.120005 m
Camera internal time delay 0.05 s
Camera transform with optical rotation (xyz roll,pitch,yaw) [-0.062 0.205 0.837 -1.7977 0 -1.5708]
```

# Malaga dataset 2009 with 6D ground truth
Link: http://www.mrpt.org/malaga_dataset_2009

# The Málaga Stereo and Laser Urban Data Set
Link: http://www.mrpt.org/MalagaUrbanDataset

# Karlsruhe Dataset
Link: http://www.cvlibs.net/datasets/karlsruhe_sequences/

# Canadian Planetary Emulation Terrain 3D Mapping Dataset
Link: http://asrl.utias.utoronto.ca/datasets/3dmap/

# Devon Island Rover Navigation Dataset
Link: http://asrl.utias.utoronto.ca/datasets/devon-island-rover-navigation/

# Gravel Pit Lidar-Intensity Imagery Dataset
Link: http://asrl.utias.utoronto.ca/datasets/abl-sudbury/

# ICL-NUIM Dataset
Link: http://www.doc.ic.ac.uk/%7Eahanda/VaFRIC/iclnuim.html

# Tracking a Depth Camera: Parameter Exploration for Fast ICP
Link: http://projects.asl.ethz.ch/datasets/doku.php?id=kinect:iros2011kinect

# RGB-D Dataset 7-Scenes
Link: http://research.microsoft.com/en-us/projects/7-scenes/