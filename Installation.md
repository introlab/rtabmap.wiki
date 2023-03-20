[**Latest releases here!**](https://github.com/introlab/rtabmap/releases)

This page shows how to install RTAB-Map on different systems. For previous releases, visit [here](https://drive.google.com/folderview?id=0B46akLGdg-uaMkFjQzRDRU1DMXc&usp=sharing).

 * [ROS Version](#ros)  
 * [Standalone](#standalone)  
     * [Ubuntu](#ubuntu)
     * [Docker](#docker)
         * [RTAB-Map Desktop (Ubuntu 18.04, 20.04 with Nvidia)](#rtab-map-desktop-ubuntu-1804-2004)
         * [RTAB-Map Desktop (Ubuntu 16.04)](#rtab-map-desktop-ubuntu-1604)
         * [RTAB-Map Console tools](#rtab-map-console-tools)
         * [RTAB-Map ARCore](#rtab-map-arcore-apk)
         * [RTAB-Map Tango](#rtab-map-tango-apk)
     * [Raspberry Pi](#raspberrypi)
     * [Mac OS X](#macosx)
     * [iOS](#ios)
     * [Windows](#windows)
         * [vcpkg](#vcpkg) 
     * [Sensor Issues](#issues)
 * [Uninstall](#uninstall)
     * [Ubuntu (or built from source)](#uubuntu)
     * [Mac OS X (standalone)](#umacosx)
     * [Windows (standalone)](#uwindows)

<a href="https://github.com/introlab/rtabmap/wiki/Installation#ros"><img src="https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/logos/ros.png" alt="ROS" width="100"/></a>  <a href="https://github.com/introlab/rtabmap/wiki/Installation#ubuntu"><img src="https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/logos/ubuntu.png" alt="Ubuntu" width ="80"/></a> <a href="https://github.com/introlab/rtabmap/wiki/Installation#macosx"><img src="https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/logos/apple.png" alt="Mac OS X" width ="80"/></a>  <a href="https://github.com/introlab/rtabmap/wiki/Installation#ios"><img src="https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/logos/ios.png" alt="iOS" width ="80"/></a>  <a href="https://github.com/introlab/rtabmap/wiki/Installation#windows"><img src="https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/logos/windows.png" alt="Windows" width ="80"/></a> <a href="https://play.google.com/store/apps/details?id=com.introlab.rtabmap"><img src="https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/logos/tango.png" alt="Google Tango" width ="80"/></a> <a href="https://github.com/introlab/rtabmap/wiki/Installation#raspberrypi"><img src="https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/logos/raspberrypi.png" alt="Raspberry Pi" width ="60"/></a>  <a href="https://github.com/introlab/rtabmap/wiki/Installation#macosx"> <a href="https://github.com/introlab/rtabmap/wiki/Installation#docker"><img src="https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/logos/docker.png" alt="Docker" width ="80"/></a>

***

<a name="ros"/>

# ROS version <img src="https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/logos/ros.png" alt="ROS" height="20"/>
Visit [rtabmap_ros](https://github.com/introlab/rtabmap_ros#rtabmap_ros-) for installation instructions.

<a name="standalone"/>

# Standalone version

<a name="ubuntu"/>

## Ubuntu <img src="https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/logos/ubuntu.png" alt="Ubuntu" height="20"/>

### If ROS is already installed
 * If ROS is installed, dependencies should already be satisfied. You can follow instructions on [rtabmap_ros](https://github.com/introlab/rtabmap_ros#installation).
    1. For the standalone, execute the application (`$ rtabmap`).
    2. See [Tutorials](https://github.com/introlab/rtabmap/wiki/Tutorials) for a simple example of usage.

### If ROS is not installed

1. System dependencies
    1. Ubuntu 16.04
        ```bash
        $ sudo apt-get update
        $ sudo apt-get install libsqlite3-dev libpcl-dev libopencv-dev git cmake libproj-dev libqt5svg5-dev
        ```

    2. Ubuntu 14.04
        ```bash
        $ sudo apt-get install libsqlite3-dev libpcl-1.7-all libopencv-dev
        ```

        * To install `libpcl-1.7-all`, you may need to add ROS repositories by doing steps 1.2, 1.3 and 1.4 of this [page](http://wiki.ros.org/hydro/Installation/Ubuntu) (on step 1.3, use _trusty_ instead of _raring_ if you are on Ubuntu 14.04):
        ```bash
        $ sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu trusty main" > /etc/apt/sources.list.d/ros-latest.list'
        $ wget http://packages.ros.org/ros.key -O - | sudo apt-key add -
        $ sudo apt-get update
        ```

        * Alternatively ( without ROS Repository ).  If pcl-1.7-all errors with not found simply add the PCL repository for access to the binaries:
        ```bash
        $ sudo add-apt-repository ppa:v-launchpad-jochen-sprickerhof-de/pcl
        $ sudo apt-get update
        ```

    3. Ubuntu 12.04
       ```bash
       $ sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu precise main" > /etc/apt/sources.list.d/ros-latest.list'
       $ wget http://packages.ros.org/ros.key -O - | sudo apt-key add -
       $ sudo apt-get update
       ```

2. Other dependencies: 

    * (Optional) OpenCV with SIFT/SURF: If you want SURF/SIFT features enabled in RTAB-Map, you will also have to build OpenCV from [source](http://opencv.org/downloads.html) to have access to **nonfree module** (build with [opencv_contrib](https://github.com/opencv/opencv_contrib) for OpenCV3 and OpenCV4):
        ```bash
        $ cd opencv
        $ mkdir build
        $ cd build
        $ cmake -DCMAKE_BUILD_TYPE=Release ..
        $ make -j4
        $ sudo make install
        ```
    * (Recommended) [g2o](https://github.com/RainerKuemmerle/g2o):
        ```bash
        $ git clone https://github.com/RainerKuemmerle/g2o.git 
        $ cd g2o
        $ mkdir build
        $ cd build
        $ cmake -DBUILD_WITH_MARCH_NATIVE=OFF -DG2O_BUILD_APPS=OFF -DG2O_BUILD_EXAMPLES=OFF -DG2O_USE_OPENGL=OFF ..
        $ make -j4
        $ sudo make install
        ```
    * (Recommended) [GTSAM](https://gtsam.org/get_started/):
        * Install via PPA to avoid building from source. If you install from source (version>=4), make sure to build with `cmake -DGTSAM_BUILD_WITH_MARCH_NATIVE=OFF -DGTSAM_USE_SYSTEM_EIGEN=ON`.
    * (Optional) [cvsba](https://github.com/willdzeng/cvsba): Follow installation instructions from [here](https://github.com/willdzeng/cvsba). Their installation is not standard CMake, you need these extra steps so RTAB-Map can find it:
        ```bash
        $ mkdir /usr/local/lib/cmake/cvsba 
        $ mv /usr/local/lib/cmake/Findcvsba.cmake /usr/local/lib/cmake/cvsba/cvsbaConfig.cmake
        ```

3. Download RTAB-Map source:  get [latest release](https://github.com/introlab/rtabmap/releases/latest) or [current source](https://github.com/introlab/rtabmap)

    ```
    $ git clone https://github.com/introlab/rtabmap.git rtabmap
    $ cd rtabmap/build
    $ cmake ..
    $ make -j4
    $ sudo make install
    ```
4. Execute the application (named "rtabmap").
    * If you receive `error while loading shared libraries: librtabmap_core.so.0.10` remember to run `ldconfig`!
5. See [Tutorials](https://github.com/introlab/rtabmap/wiki/Tutorials) for a simple example of usage.

### Update code

If you want the latest changes after the git clone is done, you can update the code like this:

```bash
$ cd rtabmap
$ git pull origin master
$ cd build
$ cmake ..
$ make -j4
$ sudo make install
```

<a name="docker"/>

## Docker <img src="https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/logos/docker.png" alt="Docker" height="20"/>
* Docker repository: [intolab3it/rtabmap](https://hub.docker.com/r/introlab3it/rtabmap/)
* Docker files: https://github.com/introlab/rtabmap/tree/master/docker
* Images available from `introlab3it/rtabmap`:
    * `xenial`, `16.04` (amd64)
    * `bionic`, `18.04` (amd64, arm64)
    * `focal`, `20.04`, `latest` (amd64, arm64)
    * `android24`, `android26` (amd64)
    * `tango` (`android23`), `tango-api19` (amd64)
    * `jfr2018` (amd64)
        * Image used to [reproduce results](https://github.com/introlab/rtabmap/tree/master/docker/jfr2018) of the following paper:
         > M. Labbé and F. Michaud, “RTAB-Map as an Open-Source Lidar and Visual SLAM Library for Large-Scale and Long-Term Online Operation,” in Journal of Field Robotics, vol. 36, no. 2, pp. 416–446, 2019. ([pdf](https://introlab.3it.usherbrooke.ca/mediawiki-introlab/images/7/7a/Labbe18JFR_preprint.pdf)) ([Wiley](https://doi.org/10.1002/rob.21831))

#### RTAB-Map Desktop (ubuntu 18.04, 20.04)

```bash
$ docker pull introlab3it/rtabmap:focal
or
$ docker pull introlab3it/rtabmap:bionic
```
* To be able to run rtabmap, we should install opengl support in the image. To do so, visit [this tutorial](http://wiki.ros.org/docker/Tutorials/Hardware%20Acceleration#nvidia-docker2) for details if you have a nvidia GPU (if you don't have a nvidia GPU, see if the open source approach explained in 16.04 below is working for you or see intel/AMD instructions on this [page](http://wiki.ros.org/action/fullsearch/docker/Tutorials/Hardware%20Acceleration)): 
  * Install `nvidia-docker2`:
    ```
    sudo apt install -y nvidia-docker2
    sudo systemctl daemon-reload
    sudo systemctl restart docker
    ```
  * Dockerfile:
    ```docker
    FROM introlab3it/rtabmap:focal
    # or 
    # FROM introlab3it/rtabmap:bionic

    # nvidia-container-runtime
    ENV NVIDIA_VISIBLE_DEVICES \
        ${NVIDIA_VISIBLE_DEVICES:-all}
    ENV NVIDIA_DRIVER_CAPABILITIES \
        ${NVIDIA_DRIVER_CAPABILITIES:+$NVIDIA_DRIVER_CAPABILITIES,}graphics

    # Will be used to read/store databases on host
    RUN mkdir -p /root/Documents/RTAB-Map

    # On Nvidia Jetpack, uncomment the following (https://github.com/introlab/rtabmap/issues/776):
    # ENV LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/lib/aarch64-linux-gnu/tegra
    ```
* Build image:
    ```bash
    $ docker build -t rtabmap3d .
    ```
* Run image:
   ```bash
    # those following 3 lines would need to be done only one time
    export XAUTH=/tmp/.docker.xauth
    touch $XAUTH
    xauth nlist $DISPLAY | sed -e 's/^..../ffff/' | xauth -f $XAUTH nmerge -

    docker run -it --rm \
      --privileged \
      --env="DISPLAY=$DISPLAY" \
      --env="QT_X11_NO_MITSHM=1" \
      --volume="/tmp/.X11-unix:/tmp/.X11-unix:rw" \
      --env="XAUTHORITY=$XAUTH" \
      --volume="$XAUTH:$XAUTH" \
      --runtime=nvidia \
      --network host \
      -v ~/Documents/RTAB-Map:/root/Documents/RTAB-Map \
      rtabmap3d \
      rtabmap
    ```

#### RTAB-Map Desktop (ubuntu 16.04)

```bash
$ docker pull introlab3it/rtabmap:latest
```
* To be able to run rtabmap, we should install opengl support in the image. To do so, visit [this tutorial](http://gernotklingler.com/blog/howto-get-hardware-accelerated-opengl-support-docker/) for details. Replace `FROM ubuntu` by `FROM introlab3it/rtabmap`. 
1. Create a `Dockerfile` (example on Ubuntu host machine, choose GPU driver used on host machine):
    * NVIDIA driver:
        1. Download on [nvidia website](http://www.nvidia.com/object/unix.html) the same driver (e.g., NVIDIA-Linux-x86_64-375.39.run) than the one installed on the host computer
        2. Rename it to NVIDIA-DRIVER.run
        ```docker
        FROM introlab3it/rtabmap
        RUN apt-get update
        RUN apt-get install -y mesa-utils

        # install nvidia driver
        RUN apt-get install -y binutils kmod
        ADD NVIDIA-DRIVER.run /tmp/NVIDIA-DRIVER.run
        RUN sh /tmp/NVIDIA-DRIVER.run -a -N --ui=none --no-kernel-module
        RUN rm /tmp/NVIDIA-DRIVER.run
        ```
        3. To fix error `error while loading shared libraries: libvdpau.so.1: cannot open shared object file: No such file or directory` when starting rtabmap below, add the following to above Dockerfile and rebuild the image:
        ```docker
        RUN ln -s /usr/lib/vdpau/libvdpau_nvidia.so.1 /usr/lib/libvdpau.so.1
        ```
    * Open Source driver:
        ```docker
        FROM introlab3it/rtabmap

        RUN apt-get update
        RUN apt-get install -y mesa-utils
        RUN apt-get install -y xserver-xorg-video-all
        ```
2. Build image:
    ```bash
    $ docker build -t rtabmap3d .
    ```
3. Allow connections to X server
   ```bash
    $ xhost +
    ```
4. Run rtabmap!
   ```bash
    $ docker run --privileged -e "DISPLAY=unix$DISPLAY" -v="/tmp/.X11-unix:/tmp/.X11-unix:rw"  -i -t --rm rtabmap3d rtabmap
    ```
#### RTAB-Map console tools
 * For examples how to use RTAB-Map console tools with docker, see https://github.com/introlab/rtabmap/wiki/Multi-Session-Mapping-with-RTAB-Map-Tango#example-with-docker

#### RTAB-Map ARCore (APK)
```bash
$ docker pull introlab3it/rtabmap:android26
```
To install the APK, we should uninstall the version of RTAB-Map ARCore from the phone (installed by Play Store), drag and drop app to uninstall, or do:
```
adb uninstall com.introlab.rtabmap
```
* Install APK, 2 choices:
     1. Copy file on host computer then install it with `adb` from there:
        ```bash
        docker run --name=rtabmap-android introlab3it/rtabmap:android26
        docker cp rtabmap-android:/root/rtabmap-tango/build/arm64-v8a/app/android/bin/RTABMap-debug.apk .
        docker rm rtabmap-android # cleanup container
        adb install -r RTABMap-debug.apk
        ```
    2. Call `adb` from container:
        ```bash
        docker run --privileged -i -t --rm -v /dev/bus/usb:/dev/bus/usb introlab3it/rtabmap:android26 adb install -r rtabmap-tango/build/arm64-v8a/app/android/bin/RTABMap-debug.apk
        ```

#### RTAB-Map Tango (APK)
```bash
$ docker pull introlab3it/rtabmap:tango
```
To install the APK, we should uninstall the version of RTAB-Map tango from the phone (installed by Play Store), drag and drop app to uninstall, or do:
```
$ adb uninstall com.introlab.rtabmap
```
* Install APK, 2 choices (Asus Zenfone AR, Lenovo Phab2Pro):
     1. Copy file on host computer then install it with `adb` from there:
        ```bash
        $ docker run --name=rtabmap-tango introlab3it/rtabmap:tango
        $ docker cp rtabmap-tango:/root/rtabmap-tango/build/arm64-v8a/app/android/bin/RTABMap-debug.apk .
        $ docker rm rtabmap-tango # cleanup container
        $ adb install -r RTABMap-debug.apk
        ```
    2. Call `adb` from container:
        ```bash
        $ docker run --privileged -i -t --rm -v /dev/bus/usb:/dev/bus/usb introlab3it/rtabmap:tango adb install -r rtabmap-tango/build/arm64-v8a/app/android/bin/RTABMap-debug.apk
        ```
Note that `arm64-v8a` APK contains both `armeabi-v7a` and `arm64-v8a` binaries. 

  * For Google Project Tango tablet, use `introlab3it/rtabmap:tango-api19` image and replace `arm64-v8a` by `armeabi-v7a`:
  
    ```bash
    $ docker run --name=rtabmap-tango introlab3it/rtabmap:tango-api19
    $ docker cp rtabmap-tango:/root/rtabmap-tango/build/armeabi-v7a/app/android/bin/RTABMap-debug.apk .
    $ docker rm rtabmap-tango # cleanup container
    $ adb install -r RTABMap-debug.apk
    ```

<a name="raspberrypi"/>

## Raspberry Pi <img src="https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/logos/raspberrypi.png" alt="Raspberry Pi" height="20"/>

_**This walkthrough should be updated for Raspberry Pi 4. (the link to OpenCV source does not work and should be updated)**_

The installation steps are similar to [Ubuntu](https://github.com/introlab/rtabmap/wiki/Installation#ubuntu):


1. System dependencies
  
    ```bash
    $ sudo apt-get install libpcl-dev libopencv-dev cmake libfreenect-dev libopenni2-dev libsqlite3-dev libvtk6-qt-dev
    ```
    * Kinect for Xbox 360: Freenect binaries may not work out-of-the-box on RPI3B+ (see this [issue](http://official-rtab-map-forum.67519.x6.nabble.com/SOLVED-New-Rasberry-Pi-3-B-tp5205p5275.html)), we should build it from source before building rtabmap:
        ```bash
        $ sudo apt-get remove libfreenect*
        $ git clone https://github.com/OpenKinect/libfreenect.git
        $ cd libfreenect
        $ mkdir build
        $ cd build
        $ cmake ..
        $ make
        $ sudo make install
        ```     
 
    * If you want SURF/SIFT features enabled in RTAB-Map, you will also have to build OpenCV from [source](http://opencv.org/downloads.html) to have access to **nonfree module**:
    ```bash
    $ cd opencv
    $ mkdir build
    $ cd build
    $ cmake -DCMAKE_BUILD_TYPE=Release ..
    $ make 
    $ sudo make install
    ```
2. Download RTAB-Map source:  get [latest release](https://github.com/introlab/rtabmap/releases/latest) or [current source](https://github.com/introlab/rtabmap)

    ```bash
    $ git clone https://github.com/introlab/rtabmap.git rtabmap
    $ cd rtabmap/build
    $ cmake ..
    $ make 
    $ sudo make install
    $ sudo ldconfig
    $ rtabmap
    ```
    * Note that RPi default swap size (100 MB) may be too small for compilation. You can [increase the size](https://www.raspberrypi.org/forums/viewtopic.php?f=26&t=46472) by setting `CONF_SWAPFILE=1000` of this file `/etc/dphys-swapfile`. 

3. See [Tutorials](https://github.com/introlab/rtabmap/wiki/Tutorials) for a simple example of usage.
    * **Do not expect high frame rate on Raspberry Pi**, you may have to move slowly the camera. For example on RPi3, we can have around **5-6 Hz odometry** frame rate [by tuning some parameters](http://official-rtab-map-forum.67519.x6.nabble.com/RGB-D-SLAM-example-on-ROS-and-Raspberry-Pi-3-td1250.html). Without ROS, load the following settings [rpi3.ini](http://official-rtab-map-forum.67519.x6.nabble.com/file/n5254/rpi3.ini) (see Preferences dialog) to get smoother mapping on RPI3. The Odometry panel can be closed if the GUI is lagging too much.

<a name="macosx"/>

## Mac OS X <img src="https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/logos/apple.png" alt="Mac OS X" height="20"/> 
### Binaries
* [Latest releases here!](https://github.com/introlab/rtabmap/releases)
    * Kinect Xbox 360:
        * Install libusb: [libusb-1.0.18.pkg](https://drive.google.com/uc?export=download&id=0B46akLGdg-uaMVp5Z05BZlVMeHc) or `sudo port install libusb +universal`
        * Install [OpenNI](https://github.com/OpenNI/OpenNI): [OpenNI-Bin-Dev-MacOSX-v1.5.7.10.zip](https://drive.google.com/uc?export=download&id=0B46akLGdg-uaU1dLOFJ0Q280Qmc) `sudo ./install.sh`
        * Install [Kinect Sensor](https://github.com/avin2/SensorKinect): [Sensor-Bin-MacOSX-v5.1.2.1.zip](https://drive.google.com/uc?export=download&id=0B46akLGdg-uaajM0X1pQYzFVRzg).`sudo ./install.sh`
    * XtionPRO Live: 
        * Install OpenNI2 [OpenNI-MacOSX-x64-2.2.0.33](https://googledrive.com/host/0B46akLGdg-uad0kyZzk5bDRYblE/OpenNI-MacOSX-x64-2.2.tar-3.bz2) or download this file [557-primesense-usb.rules](https://googledrive.com/host/0B46akLGdg-uad0kyZzk5bDRYblE/557-primesense-usb.rules) and execute:
        ```bash
        $ sudo copy 557-primesense-usb.rules /etc/udev/rules.d/557-primesense-usb.rules
        ```

* [Tutorials](https://github.com/introlab/rtabmap/wiki/Tutorials)

### Source
#### Dependencies
To be compatible with Apple Silicon, we now use Homebrew. For packages built from source, normally they should build from their latest version, otherwise you can see the git version I used for each of them at the time I tested it.
* [Homebrew](https://brew.sh/):
   * For Mac Intel:
   ```bash
   brew install pcl opencv cmake
   # For issue cmake not finding Qt5 correctly (adjust qt version to yours!):
   brew link --force qt5
   ln -s $HOMEBREW_CELLAR/qt@5/5.15.2_1/mkspecs $HOMEBREW_PREFIX/mkspecs
   ln -s $HOMEBREW_CELLAR/qt@5/5.15.2_1/plugins $HOMEBREW_PREFIX/plugins
   ```
   * For Mac Apple Silicon (M1), because of this [issue](https://github.com/introlab/rtabmap/issues/785#issuecomment-969343268), we should rebuild PCL with VTK@8:
    ```bash
    brew remove pcl opencv
    brew install qt@5 opencv@3 cmake vtk@8.2 boost cminpack eigen flann glew libomp libpcap libusb qhull
    brew link vtk@8.2 opencv@3
    # For issue cmake not finding Qt5 correctly (adjust qt version to yours!):
    brew link --force qt5
    ln -s $HOMEBREW_CELLAR/qt@5/5.15.2_1/mkspecs $HOMEBREW_PREFIX/mkspecs
    ln -s $HOMEBREW_CELLAR/qt@5/5.15.2_1/plugins $HOMEBREW_PREFIX/plugins

    git clone https://github.com/PointCloudLibrary/pcl
    cd pcl
    git checkout af3a2ea43447c9e0d2b3757fedb8f5a09d3ea93e
    mkdir build
    cd build
    cmake ..
    make
    sudo make install
    ```
* Optional but recommended: Build/install [g2o](https://github.com/RainerKuemmerle/g2o).
   ```bash
   $ git clone https://github.com/RainerKuemmerle/g2o.git
   $ cd g2o 
   $ git checkout 51418354ad0c4f038644b5e9523f063a790f7d18
   $ mkdir build
   $ cd build
   $ cmake -DG2O_BUILD_APPS=OFF -DG2O_BUILD_EXAMPLES=OFF -DG2O_USE_OPENGL=OFF .. 
   $ make -j$(sysctl -n hw.logicalcpu)
   $ make install
   ```
* Optional but recommended: Build/install [gtsam](https://github.com/borglab/gtsam).
   ```bash
   $ git clone https://github.com/borglab/gtsam.git
   $ cd gtsam 
   $ git checkout ab92779b25b04b376fbbd1846bbbd21904c50e7a
   $ mkdir build
   $ cd build
   $ cmake -DGTSAM_BUILD_WITH_MARCH_NATIVE=OFF -DGTSAM_WITH_TBB=OFF .. 
   $ make -j$(sysctl -n hw.logicalcpu)
   $ make install
   ```
* Optional but recommended if you use ICP: Build/install [libpointmatcher](https://github.com/ethz-asl/libpointmatcher).
   ```bash
   $ git clone https://github.com/ethz-asl/libnabo.git
   $ cd libnabo 
   $ git checkout 3cab7eed92bd5d4aed997347b8c8a2692a83a532
   $ mkdir build
   $ cd build
   $ cmake .. 
   $ make -j$(sysctl -n hw.logicalcpu)
   $ make install

   $ git clone https://github.com/ethz-asl/libpointmatcher.git
   $ cd libpointmatcher 
   $ git checkout 76f99fce0fe69e6384102a0343fdf8d262626e1f
   $ mkdir build
   $ cd build
   $ cmake .. 
   $ make -j$(sysctl -n hw.logicalcpu)
   $ make install
   ```

* Install SDK of the camera you want to use.

#### Build RTAB-Map
1. Download RTAB-Map source: get [latest release](https://github.com/introlab/rtabmap/releases/latest) or [current source](https://github.com/introlab/rtabmap)
    ```bash
    $ git clone https://github.com/introlab/rtabmap.git rtabmap
    $ cd rtabmap/build
    $ cmake ..
    $ make -j4
    $ make install
    ```
2. Execute the application (named "rtabmap" in `rtabmap/build/bin` directory).
3. See [Tutorials](https://github.com/introlab/rtabmap/wiki/Tutorials) for a simple example of usage.

<a name="ios"/>

## iOS <img src="https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/logos/ios.png" alt="iOS" height="20"/> 
For iOS build, no need to build MacOS version above. Begin by building all dependencies for iOS (`curl`, `cmake`, `git` and XCode should be manually installed):
```
$ git clone https://github.com/introlab/rtabmap.git rtabmap
$ cd rtabmap/app/ios/RTABMapApp
$ ./install_deps.sh
```
Note that the installation script has been tested on **Apple Silicon only**. Then open XCode project located in [rtabmap/app/ios](https://github.com/introlab/rtabmap/tree/master/app/ios). Connect your iPhone/iPad with LiDAR, select it in XCode then press "Play" button. It should build, install and launch the App on your device. 

<a name="windows"/>

## Windows <img src="https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/logos/windows.png" alt="Windows" height="20"/> 

### Win64 Binaries
* [Latest official releases here!](https://github.com/introlab/rtabmap/releases) (with most camera drivers and CUDA option)
* [Latest buildfarm releases here!](https://ci.appveyor.com/project/matlabbe/rtabmap/branch/master/artifacts) (version automatically built from latest commit on master, it doesn't have all camera drivers and CUDA version is not available)
* Driver for Kinect XBOX 360 / Kinect for Windows:
    * A (Recommended for binaries): Install [Kinect for Windows SDK 1.6](http://www.microsoft.com/en-ca/download/confirmation.aspx?id=34808), then select "OpenNI2" driver in RTAB-Map.
    * B (Required if you compile from source): Install [OpenNI-Win64-1.5.4-Dev.msi](https://googledrive.com/host/0B46akLGdg-uad0kyZzk5bDRYblE/OpenNI-Win64-1.5.4-Dev.msi) and [Sensor-Win-OpenSource64-5.1.0.msi](https://googledrive.com/host/0B46akLGdg-uad0kyZzk5bDRYblE/Sensor-Win-OpenSource64-5.1.0.msi), then select "OpenNI-PCL" driver in RTAB-Map.
* Driver for XtionPRO Live: 
    * [OpenNI-Windows-x64-2.2.0.33.zip](https://structure.io/openni)
* [Driver RealSense R200](https://software.intel.com/en-us/intel-realsense-sdk/download)
* [Driver ZED](https://www.stereolabs.com/developers/)
* Driver for the Kinect v2 / Kinect XBOX One: 
    * [UsbDK v1.00-12](https://github.com/daynix/UsbDk/releases/tag/v1.00-12) is used. See [libfreenect2](https://github.com/OpenKinect/libfreenect2#windows--visual-studio) page for more info.
    * [Kinect for Windows SDK 2.0](https://www.microsoft.com/en-ca/download/details.aspx?id=44561) + [Kinect for Windows Runtime 2.0](https://www.microsoft.com/en-ca/download/details.aspx?id=44559)
* **Installation errors:** 
    * [Update OpenCL](https://streamcomputing.eu/blog/2015-03-16/how-to-install-opencl-on-windows/) if you have "`The procedure entry point clReleaseDevice cound not be located in the dynamic link library OpenCL.dll`"
    * [Install visual studio 2015 redistributable](https://www.microsoft.com/en-US/download/details.aspx?id=48145) if you have "`Missing vcomp140.dll`".
    * [Install visual studio 2013 redistributable](https://www.microsoft.com/en-US/download/details.aspx?id=40784) if you have "`Missing MSVCP120.dll`".
    * [Install visual studio 2012 redistributable](https://www.microsoft.com/en-US/Download/details.aspx?id=30679) if you have "`Missing MSVCR110.dll`".
    * [Install visual studio 2010 redistributable](https://www.microsoft.com/en-us/download/details.aspx?id=26999) if you have "`Missing MSVCR100.dll`".
* Issues:
    * High CPU Usage (100% all cores/threads): Most of the cases, this is related to OpenMP, try setting environment variable OMP_WAIT_POLICY to passive.

* [Tutorials](https://github.com/introlab/rtabmap/wiki/Tutorials)

### Source

#### vcpkg

You can download and install rtabmap using the [vcpkg](https://github.com/Microsoft/vcpkg) dependency manager (use this pull request: https://github.com/microsoft/vcpkg/pull/30254 till it is merged). Set environment variable `VCPKG_DEFAULT_TRIPLET=x64-windows` for convenience. Instructions below will assume you are using `x64-windows` triplet by default. From a "x64 visual studio command prompt" (Administrator mode):
 ```
 git clone https://github.com/Microsoft/vcpkg.git
 cd vcpkg
 bootstrap-vcpkg.bat
 vcpkg integrate install
 vcpkg install rtabmap --clean-after-build
 ```
The rtabmap port in vcpkg is kept up to date by Microsoft team members and community contributors. If the version is out of date, please [create an issue or pull request](https://github.com/Microsoft/vcpkg) on the vcpkg repository.

To build rtabmap with camera drivers or other dependencies not available in vcpkg, you may use vcpkg just for those dependencies:
 ```
 vcpkg install ceres g2o octomap zlib sqlite3 opencv[contrib,nonfree] pcl[qt,vtk] yaml-cpp --clean-after- build
``` 
Then build rtabmap manually (with a Visual Studio solution):
 ```
 git clone https://github.com/introlab/rtabmap.git
 cd rtabmap/build
 cmake -DCMAKE_TOOLCHAIN_FILE=C:/vcpkg/scripts/buildsystems/vcpkg.cmake ..
 cmake --build . --config Release
 ```

To build package:
 ```
 cmake -DBUILD_AS_BUNDLE=ON ..
 cmake --build . --config Release --target package
 ```

Execute the application (named "RTABMap.exe").

See [Tutorials](https://github.com/introlab/rtabmap/wiki/Tutorials) for a simple example of usage.

#### Optional dependencies

 * [GTSAM](https://github.com/borglab/gtsam): download 4.0.0-alpha2 version from https://github.com/borglab/gtsam/releases and this patch [gtsam-4.0.0-alpha2-MSVC.patch](https://gist.github.com/matlabbe/f66f65540df61edee87d2aa2777e3a73).

        $ git clone --branch 4.0.0-alpha2 https://github.com/borglab/gtsam.git
        $ cd gtsam
        $ git apply gtsam-4.0.0-alpha2-MSVC.patch
        $ mkdir build
        $ cd build
        $ cmake -DCMAKE_TOOLCHAIN_FILE=C:/vcpkg/scripts/buildsystems/vcpkg.cmake -DGTSAM_BUILD_EXAMPLES_ALWAYS=OFF -DGTSAM_BUILD_TESTS=OFF -DGTSAM_BUILD_STATIC_LIBRARY=ON -DGTSAM_BUILD_UNSTABLE=OFF -DGTSAM_INSTALL_CPPUNILITE=OFF -DGTSAM_USE_SYSTEM_EIGEN=ON ..
        $ cmake --build . --config Release --target install

 * [libpointmatcher](https://github.com/ethz-asl/libpointmatcher) (download this patch [pointmatcher_windows_dll.patch](https://gist.github.com/matlabbe/fabab6d0d0e0960dd94e8b633ad713cb))

        $ vcpkg install boost-assign boost-program-options boost-timer --clean-after-build
        $ git clone https://github.com/ethz-asl/libnabo.git
        $ git clone https://github.com/ethz-asl/libpointmatcher.git

        $ cd libnabo
        $ git checkout c925c47
        $ mkdir build
        $ cmake ..
        $ cmake --build . --config Release --target install
        
        $ cd libpointmatcher
        $ git checkout 7dc58e5
        $ git apply pointmatcher_windows_dll.patch
        $ mkdir build
        $ cmake -DCMAKE_TOOLCHAIN_FILE=C:/vcpkg/scripts/buildsystems/vcpkg.cmake ..
        $ cmake --build . --config Release --target install
        # Delete libpointmatcher config files in installed CMake directory, we will use only the ones in installed share\libpointmatcher\cmake folder.

 * [depthai](https://github.com/luxonis/depthai-core): make sure to use `-DBUILD_SHARED_LIBS=ON` on the first cmake so that all hunter's dependencies are built as shared libraries.

 * [realsense2](https://github.com/IntelRealSense/librealsense/releases): you can use the binaries, but for this [T265 issue](https://github.com/IntelRealSense/librealsense/issues/9030), you can add this [patch](https://gist.github.com/matlabbe/8d66bbf3c690aa689c73da1a8708306b) to vcpkg realsense2 port (`vcpkg install realsense2[core,tm2]`). 

 * [CCCoreLib](https://github.com/CloudCompare/CCCoreLib): make nanoflann interface PRIVATE instead of PUBLIC.

 * [OpenNI2](https://structure.io/openni): install binaries

 * Orbbec openni2 driver: copy dll from latest rtabmap release in `OpenNI2/Drivers`.

 * [Kinect for Azure](https://learn.microsoft.com/en-us/azure/kinect-dk/sensor-sdk-download): install binaries

 * [libfreenect2](https://github.com/OpenKinect/libfreenect2): install libusb and libjepg-turbo with vcpkg (`vcpkg install libusb libjpeg-turbo`), install [latest usbDK](https://github.com/daynix/UsbDk/releases), then build freenect2. You may have to replace the `\` by `/` in the paths inside the installed `freenect2Config.cmake`.

 * [ZED](https://www.stereolabs.com/developers/release/): install binaries

 * [pytorch](https://pytorch.org/get-started/locally/): install python binaries, then on rtabmap cmake, use `Torch_DIR` set to installed libtorch inside python (e.g., `-DTorch_DIR=C:\Users\USERNAME\AppData\Local\Packages\PythonSoftwareFoundation.Python.3.11_qbz5n2kfra8p0\LocalCache\local-packages\Python311\site-packages\torch\share\cmake\Torch`)

<a name="issues"/>

# Issues

## Depth not registered to RGB
* If you see a misalignment between the depth and the RGB or the point cloud is mirrored when using source from OpenNI-PCL, see this [page](https://github.com/PointCloudLibrary/pcl/wiki/MacOS) on PCL project. 

  <img src="https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/install/macIssue.png" alt="" width="800">

* On my machine, the SamplesConfig.xml is located here `/etc/openni/SamplesConfig.xml`, it should look like this (note GlobalMirror=False, RegistrationType and Registration are set) after modifications:

    ```
    <OpenNI>
	<Licenses>
	</Licenses>
	<Log writeToConsole="false" writeToFile="false">
		<LogLevel value="3"/>
		<Masks>
			<Mask name="ALL" on="true"/>
		</Masks>
		<Dumps>
		</Dumps>
	</Log>
	<ProductionNodes>
		<GlobalMirror on="false"/> <!-- Disable mirror -->
		<Node type="Depth" name="MyDepth">
			<Configuration>
				<!-- Kinect works only with RegistrationType 2. Asus works only with RegistrationType 1. -->
                		<Property type="int" name="RegistrationType" value="2"/>
                		<Property type="int" name="Registration" value="1"/>
			</Configuration>
		</Node>
		<Node type="Image" stopOnError="false" />
	</ProductionNodes>
    </OpenNI>
    ```

### Image is mirrored
* From version 0.8.5, you can check option "Mirroring" under the Source panel in the Preferences dialog.

### Low performance of ASUS Xtion with OpenNI2 on USB3
* If the Xtion is not detected on USB3: try [updating the firmware](https://my.artec3d.com/kb/upgrading_asus_firmware) of the Xtion.
* If the Xtion is connected on an USB3 and there is a very low acquisition performance, try [this](https://my.artec3d.com/kb/ps1080) by editing the `PS1080.ini` file located in OpenNI2 installation folder (if RTAB-Map is installed with binaries, the file is in `bin/OpenNI2/Drivers/PS1080.ini`). Uncomment lines:

    ```
    USB interface=2 (line 28)
    Input format=1 (line 50)
    Input format=5 (line 117)
    ```
    On Windows, you can also just uncomment `Input format=1`.

<a name="uninstall"/>

# Uninstall

<a name="uubuntu"/>

## Ubuntu (or built from source)
1. Remove the RTAB-Map's source directory.
2. Remove RTAB-Map's working directory in "~/Documents/RTAB-Map".
3. Remove RTAB-Map's configuration file in "~/.rtabmap/rtabmap.ini".

<a name="umacosx"/>

## Mac OS X (standalone)
1. Drag-and-drop the application in the trash.
2. Remove RTAB-Map's working directory in "~/Documents/RTAB-Map".
3. Remove RTAB-Map's configuration file in "~/.rtabmap/rtabmap.ini".

<a name="uwindows"/>

## Windows (standalone)
1. Use the uninstaller provided.
2. Remove RTAB-Map's working directory in "User's directory/Documents/RTAB-Map".
3. Remove RTAB-Map's configuration file in "User's directory/.rtabmap/rtabmap.ini".