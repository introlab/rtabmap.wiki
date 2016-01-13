under construction...

# KITTI Dataset
Link: http://www.cvlibs.net/datasets/kitti/

# RGBD-SLAM Dataset 
Link: http://vision.in.tum.de/data/datasets/rgbd-dataset

# The New College Vision and Laser Data Set
Link: http://www.robots.ox.ac.uk/NewCollegeData/index.php

```bash
$ rectify.exe Images/ Bumblebee-8090375-BiLUT-512x384.lut
:: Getting listing of images from directory Images/...done!
:: Reading bilinear lookup table from file (Bumblebee-8090375-BiLUT-512x384.lut)...done!
:: Undistorting and rectifying 104960 images in Images/
    0%...10%...20%...30%...40%...50%...60%...70%...80%...90%...done!
```

```bash
$ uALogParser.exe NewCollege_3_11_2008__FinalLog.alog GPS --fields time,N,E,X,Y,Sats -o GPS


*** ALOG PARSER ***


Read 830000 lines

* All done *
        entries found : 11755
        lines read    : 830871
   Vector size is [11755]x[6]
   Col 1                is  GPS.time
   Col 2                is  GPS.N
   Col 3                is  GPS.E
   Col 4                is  GPS.X
   Col 5                is  GPS.Y
   Col 6                is  GPS.Sats
Writing text file "GPS.txt"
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