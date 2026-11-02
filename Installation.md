[**Latest releases here!**](https://github.com/introlab/rtabmap/releases)

This page shows how to install RTAB-Map on different systems. For previous releases, visit [here](https://drive.google.com/folderview?id=0B46akLGdg-uaMkFjQzRDRU1DMXc&usp=sharing).

 * [ROS Version](#ros)  
 * [Standalone](#standalone)  
     * [Ubuntu](#ubuntu)
     * [Docker](#docker)
         * [RTAB-Map Desktop (Ubuntu 18.04, 20.04, 22.04 with Nvidia)](#rtab-map-desktop-ubuntu-1804-2004-2204)
         * [RTAB-Map Console tools](#rtab-map-console-tools)
         * [RTAB-Map ARCore](#rtab-map-arcore-apk)
         * [RTAB-Map Tango](#rtab-map-tango-apk)
         * [Build images](#build-images)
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
    * (Optional) [ONNX Runtime](https://onnxruntime.ai): learned features and matchers (SuperPoint, LightGlue...) on CPU or GPU, built with `cmake -DWITH_ONNXRUNTIME=ON`. See [Learned features with ONNX](https://github.com/introlab/rtabmap/wiki/Learned-Features-with-ONNX).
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
    * `focal`, `20.04`, `latest` (amd64, arm64, armv7)
    * `jammy`, `22.04` (amd64, arm64)
    * `noble`, `24.04` (amd64, arm64)
    * `android24`, `android26`, `android30` (amd64)
    * `tango` (`android23`), `tango-api19` (amd64)
    * `jfr2018` (amd64)
        * Image used to [reproduce results](https://github.com/introlab/rtabmap/tree/master/docker/jfr2018) of the following paper:
         > M. Labbé and F. Michaud, “RTAB-Map as an Open-Source Lidar and Visual SLAM Library for Large-Scale and Long-Term Online Operation,” in Journal of Field Robotics, vol. 36, no. 2, pp. 416–446, 2019. ([pdf](https://introlab.3it.usherbrooke.ca/mediawiki-introlab/images/7/7a/Labbe18JFR_preprint.pdf)) ([Wiley](https://doi.org/10.1002/rob.21831))

#### RTAB-Map Desktop (ubuntu 20.04, 22.04, 24.04)

```bash
$ docker pull introlab3it/rtabmap:noble
or
$ docker pull introlab3it/rtabmap:jammy
or
$ docker pull introlab3it/rtabmap:focal
```
* To be able to run rtabmap, we should install opengl support in the image. To do so, visit [this tutorial](http://wiki.ros.org/docker/Tutorials/Hardware%20Acceleration#nvidia-docker2) for details if you have a nvidia GPU (if you don't have a nvidia GPU, see if the open source approach explained in 16.04 below is working for you or see intel/AMD instructions on this [page](http://wiki.ros.org/action/fullsearch/docker/Tutorials/Hardware%20Acceleration)): 
  * Install `nvidia-docker2`:
    ```
    sudo apt install -y nvidia-docker2
    sudo systemctl daemon-reload
    sudo systemctl restart docker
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
      -e NVIDIA_VISIBLE_DEVICES=all \
      -e NVIDIA_DRIVER_CAPABILITIES=all \
      -e OMP_WAIT_POLICY=passive \
      --runtime=nvidia \
      --network host \
      -v ~/Documents/RTAB-Map:/root/Documents/RTAB-Map \
      introlab3it/rtabmap:focal \
      rtabmap
    ```

#### Build images
All docker files can be found under [docker](https://github.com/introlab/rtabmap/tree/master/docker) directory. You should launch `docker build` from the root of this repository. Example:
```bash
cd rtabmap
docker build -t rtabmap_focal -f docker/focal/Dockerfile .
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
* For API <= 26, 2 choices:
     1. Copy file on host computer then install it with `adb` from there:
        ```bash
        docker run --name=rtabmap-android introlab3it/rtabmap:android26
        docker cp rtabmap-android:/root/rtabmap-tango/build/arm64-v8a/app/android/bin/RTABMap-debug.apk .
        docker rm rtabmap-android # cleanup container
        adb install -r RTABMap-debug.apk
        ```
    2. Call `adb` from container:
        ```bash
        docker run --privileged --network=host -i -t --rm introlab3it/rtabmap:android26 adb install -r rtabmap-tango/build/arm64-v8a/app/android/bin/RTABMap-debug.apk
        ```
* For API >= 30, the apk should be signed with a debug key (the keystore password is `android`):

    ```bash
    docker run --privileged --network=host -i -t --rm introlab3it/rtabmap:android30
    # from inside the container:
    /opt/android-sdk/build-tools/30.0.3/apksigner sign --ks ~/.android/debug.keystore  rtabmap-tango/build/arm64-v8a/app/android/bin/RTABMap-debug.apk
    adb install -r rtabmap-tango/build/arm64-v8a/app/android/bin/RTABMap-debug.apk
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
        $ docker run --privileged --network=host -i -t --rm introlab3it/rtabmap:tango adb install -r rtabmap-tango/build/arm64-v8a/app/android/bin/RTABMap-debug.apk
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
    * Kinect for Xbox 360: Freenect binaries may not work out-of-the-box on RPI3B+ (see this [issue](http://official-rtab-map-forum.206.s1.nabble.com/SOLVED-New-Rasberry-Pi-3-B-tp5205p5275.html)), we should build it from source before building rtabmap:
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
    * **Do not expect high frame rate on Raspberry Pi**, you may have to move slowly the camera. For example on RPi3, we can have around **5-6 Hz odometry** frame rate [by tuning some parameters](http://official-rtab-map-forum.206.s1.nabble.com/RGB-D-SLAM-example-on-ROS-and-Raspberry-Pi-3-td1250.html). Without ROS, load the following settings [rpi3.ini](http://official-rtab-map-forum.206.s1.nabble.com/file/n5254/rpi3.ini) (see Preferences dialog) to get smoother mapping on RPI3. The Odometry panel can be closed if the GUI is lagging too much.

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
* Also available with [Homebrew](https://formulae.brew.sh/formula/rtabmap#default): 
    * `brew install rtabmap` (stable)
    * `brew install rtabmap --HEAD` (latest)
* [Tutorials](https://github.com/introlab/rtabmap/wiki/Tutorials)

### Source
_Updated March 2023_
#### Dependencies
For packages built from source, normally they should build from their latest version, otherwise you can see the git version I used for each of them at the time I tested it.
* [Homebrew](https://brew.sh/):
   ```bash
   brew install pcl opencv cmake octomap g2o pdal
   ```
* Optional but recommended: Build/install [gtsam](https://github.com/borglab/gtsam).
   ```bash
   git clone https://github.com/borglab/gtsam.git
   cd gtsam 
   git checkout 4.2.1
   mkdir build
   cd build
   cmake -DGTSAM_BUILD_WITH_MARCH_NATIVE=OFF -DGTSAM_WITH_TBB=OFF -DGTSAM_BUILD_EXAMPLES_ALWAYS=OFF -DGTSAM_BUILD_TESTS=OFF -DGTSAM_BUILD_UNSTABLE=OFF -DGTSAM_USE_SYSTEM_EIGEN=ON -DCMAKE_POLICY_VERSION_MINIMUM=3.5 .. 
   make -j$(sysctl -n hw.logicalcpu)
   sudo make install
   ```
   * Note that with latest homebrew's Eigen version (5.0.1), there are some compilation errors that can be fixed by this patch:
   <details>
   <summary> GTSAM patch for Eigen version 5.0.1 </summary> 
   
   ```diff
   diff --git a/cmake/HandleEigen.cmake b/cmake/HandleEigen.cmake
   index b3b4f66b6..651cd1009 100644
   --- a/cmake/HandleEigen.cmake
   +++ b/cmake/HandleEigen.cmake
   @@ -59,7 +59,12 @@ else()
    endif()
    
    # Detect Eigen version:
   -set(EIGEN_VER_H "${GTSAM_EIGEN_INCLUDE_FOR_BUILD}/Eigen/src/Core/util/Macros.h")
   +# Since Eigen 5.0.0 the version macros moved from Eigen/src/Core/util/Macros.h
   +# to a dedicated Eigen/Version header, so check the new location first.
   +set(EIGEN_VER_H "${GTSAM_EIGEN_INCLUDE_FOR_BUILD}/Eigen/Version")
   +if (NOT EXISTS ${EIGEN_VER_H})
   +    set(EIGEN_VER_H "${GTSAM_EIGEN_INCLUDE_FOR_BUILD}/Eigen/src/Core/util/Macros.h")
   +endif()
    if (EXISTS ${EIGEN_VER_H})
        file(READ "${EIGEN_VER_H}" STR_EIGEN_VERSION)
    
   diff --git a/gtsam/base/Matrix.h b/gtsam/base/Matrix.h
   index cfedf6d8c..9c9771407 100644
   --- a/gtsam/base/Matrix.h
   +++ b/gtsam/base/Matrix.h
   @@ -54,7 +54,7 @@ using Matrix7##N = Eigen::Matrix<double, 7, N>;  \
    using Matrix8##N = Eigen::Matrix<double, 8, N>;  \
    using Matrix9##N = Eigen::Matrix<double, 9, N>;  \
    static const Eigen::MatrixBase<Matrix##N>::IdentityReturnType I_##N##x##N = Matrix##N::Identity(); \
   -static const Eigen::MatrixBase<Matrix##N>::ConstantReturnType Z_##N##x##N = Matrix##N::Zero();
   +static const decltype(Matrix##N::Zero()) Z_##N##x##N = Matrix##N::Zero();
    
    GTSAM_MAKE_MATRIX_DEFS(1)
    GTSAM_MAKE_MATRIX_DEFS(2)
   diff --git a/gtsam/base/Vector.h b/gtsam/base/Vector.h
   index f7923ff88..5410393f6 100644
   --- a/gtsam/base/Vector.h
   +++ b/gtsam/base/Vector.h
   @@ -27,6 +27,7 @@
    
    #include <gtsam/global_includes.h>
    #include <Eigen/Core>
   +#include <cassert>
    #include <iosfwd>
    #include <list>
    
   @@ -42,14 +43,14 @@ typedef Eigen::Matrix<double, 1, 1> Vector1;
    typedef Eigen::Vector2d Vector2;
    typedef Eigen::Vector3d Vector3;
    
   -static const Eigen::MatrixBase<Vector2>::ConstantReturnType Z_2x1 = Vector2::Zero();
   -static const Eigen::MatrixBase<Vector3>::ConstantReturnType Z_3x1 = Vector3::Zero();
   +static const decltype(Vector2::Zero()) Z_2x1 = Vector2::Zero();
   +static const decltype(Vector3::Zero()) Z_3x1 = Vector3::Zero();
    
    // Create handy typedefs and constants for vectors with N>3
    // VectorN and Z_Nx1, for N=1..9
    #define GTSAM_MAKE_VECTOR_DEFS(N)                \
      using Vector##N = Eigen::Matrix<double, N, 1>; \
   -  static const Eigen::MatrixBase<Vector##N>::ConstantReturnType Z_##N##x1 = Vector##N::Zero();
   +  static const decltype(Vector##N::Zero()) Z_##N##x1 = Vector##N::Zero();
    
    GTSAM_MAKE_VECTOR_DEFS(4)
    GTSAM_MAKE_VECTOR_DEFS(5)
   diff --git a/gtsam/linear/iterative.h b/gtsam/linear/iterative.h
   index 22f65b8de..20a0c936e 100644
   --- a/gtsam/linear/iterative.h
   +++ b/gtsam/linear/iterative.h
   @@ -61,7 +61,7 @@ namespace gtsam {
    
        /** Apply operator A'*e */
        Vector operator^(const Vector& e) const {
   -      return A_ ^ e;
   +      return gtsam::operator^(A_, e);
        }
    
        /**
   @@ -71,7 +71,7 @@ namespace gtsam {
    
        /** gradient of objective function 0.5*|Ax-b_|^2 at x = A_'*(Ax-b_) */
        Vector gradient(const Vector& x) const {
   -      return A() ^ (A() * x - b());
   +      return gtsam::operator^(A(), Vector(A() * x - b()));
        }
    
        /** Apply operator A */
   ```
   </details>
* Optional but recommended if you use ICP: Build/install [libpointmatcher](https://github.com/ethz-asl/libpointmatcher).
   ```bash
   git clone https://github.com/ethz-asl/libnabo.git
   cd libnabo 
   git checkout 1.1.2
   mkdir build
   cd build
   cmake .. 
   make -j$(sysctl -n hw.logicalcpu)
   sudo make install
   ```
   <details>
   <summary>libnabo patch for latest eigen and gcc 14</summary>

   ```diff
   diff --git a/CMakeLists.txt b/CMakeLists.txt
   index a5f0c44..69340e4 100644
   --- a/CMakeLists.txt
   +++ b/CMakeLists.txt
   @@ -78,18 +78,18 @@ elseif ()
    	endif ()
    endif ()
    
   -# enable C++11 support.
   +# enable C++14 support (required by recent Eigen versions).
    if (CMAKE_VERSION VERSION_LESS "3.1")
    	if (MSVC)
    		message(FATAL_ERROR "CMake version 3.1 or later is required to compile ${PROJECT_NAME} with Microsoft Visual C++")
    	endif ()
    	if (CMAKE_CXX_COMPILER_ID STREQUAL "GNU")
   -		set (CMAKE_CXX_FLAGS "-std=c++0x ${CMAKE_CXX_FLAGS}")
   +		set (CMAKE_CXX_FLAGS "-std=c++14 ${CMAKE_CXX_FLAGS}")
    	else ()
   -		set (CMAKE_CXX_FLAGS "-std=c++11 ${CMAKE_CXX_FLAGS}")
   +		set (CMAKE_CXX_FLAGS "-std=c++14 ${CMAKE_CXX_FLAGS}")
    	endif ()
    else ()
   -	set (CMAKE_CXX_STANDARD 11)
   +	set (CMAKE_CXX_STANDARD 14)
    endif ()
    
    #======================== External Dependencies ===============================
   diff --git a/experimental/kdtree_cpu.cpp b/experimental/kdtree_cpu.cpp
   index 302b672..d63fcd3 100644
   --- a/experimental/kdtree_cpu.cpp
   +++ b/experimental/kdtree_cpu.cpp
   @@ -31,6 +31,7 @@ SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
    
    #include "nabo_experimental.h"
    #include "../nabo/index_heap.h"
   +#include <cassert>
    #include <iostream>
    #include <stdexcept>
    #include <limits>
   diff --git a/nabo/kdtree_cpu.cpp b/nabo/kdtree_cpu.cpp
   index cb1f8d1..52a444f 100644
   --- a/nabo/kdtree_cpu.cpp
   +++ b/nabo/kdtree_cpu.cpp
   @@ -37,6 +37,7 @@ SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
    #include <queue>
    #include <algorithm>
    #include <utility>
   +#include <cassert>
    #ifdef HAVE_OPENMP
    #include <omp.h>
    #endif
   diff --git a/nabo/kdtree_opencl.cpp b/nabo/kdtree_opencl.cpp
   index 5a9fee2..fb1345f 100644
   --- a/nabo/kdtree_opencl.cpp
   +++ b/nabo/kdtree_opencl.cpp
   @@ -33,6 +33,7 @@ SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
    
    #include "nabo_private.h"
    #include "index_heap.h"
   +#include <cassert>
    #include <iostream>
    #include <sstream>
    #include <fstream>
   diff --git a/tests/knnshow.cpp b/tests/knnshow.cpp
   index 6f4d3fc..c612378 100644
   --- a/tests/knnshow.cpp
   +++ b/tests/knnshow.cpp
   @@ -30,6 +30,7 @@ SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
    */
    
    #include "nabo/nabo.h"
   +#include <cassert>
    #include <iostream>
    #include <fstream>
    #include <stdexcept>
   diff --git a/tests/knnvalidate.cpp b/tests/knnvalidate.cpp
   index 2430249..2a7dcc4 100644
   --- a/tests/knnvalidate.cpp
   +++ b/tests/knnvalidate.cpp
   @@ -32,6 +32,7 @@ SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
    #include "nabo/nabo.h"
    #include "helpers.h"
    //#include "experimental/nabo_experimental.h"
   +#include <cassert>
    #include <iostream>
    #include <fstream>
    #include <stdexcept>
   ```
   </details>

   ```bash
   git clone https://github.com/ethz-asl/libpointmatcher.git
   cd libpointmatcher 
   git checkout 1.4.4
   mkdir build
   cd build
   cmake .. 
   make -j$(sysctl -n hw.logicalcpu)
   sudo make install
   ```
   <details>
   <summary>libpointmatcher patch for boost compilation errors</summary>

   ```diff
   diff --git a/CMakeLists.txt b/CMakeLists.txt
   index 9dabfd0..7b73418 100644
   --- a/CMakeLists.txt
   +++ b/CMakeLists.txt
   @@ -128,9 +128,9 @@ endif()
    #--------------------
    # DEPENDENCY:  boost
    #--------------------
   -find_package(Boost REQUIRED COMPONENTS thread system program_options date_time)
   +find_package(Boost REQUIRED COMPONENTS thread program_options date_time)
    if (Boost_MINOR_VERSION GREATER 47)
   -	find_package(Boost REQUIRED COMPONENTS thread system program_options date_time chrono)
   +	find_package(Boost REQUIRED COMPONENTS thread program_options date_time chrono)
    endif ()
    
    #--------------------
   diff --git a/libpointmatcherConfig.cmake.in b/libpointmatcherConfig.cmake.in
   index 6de2c85..7c887fd 100644
   --- a/libpointmatcherConfig.cmake.in
   +++ b/libpointmatcherConfig.cmake.in
   @@ -7,9 +7,9 @@
    include(CMakeFindDependencyMacro)
    find_dependency(libnabo REQUIRED)
    find_dependency(yaml-cpp REQUIRED)
   -find_package(Boost COMPONENTS thread system program_options date_time REQUIRED)
   +find_package(Boost COMPONENTS thread program_options date_time REQUIRED)
    if (Boost_MINOR_VERSION GREATER 47)
   -  find_package(Boost COMPONENTS thread system program_options date_time chrono REQUIRED)
   +  find_package(Boost COMPONENTS thread program_options date_time chrono REQUIRED)
    endif ()
    include(${CMAKE_CURRENT_LIST_DIR}/libpointmatcher-config.cmake)
    
   
   ```
   </details>

* Install SDK of the camera you want to use.

#### Build RTAB-Map
1. Download RTAB-Map source: get [latest release](https://github.com/introlab/rtabmap/releases/latest) or [current source](https://github.com/introlab/rtabmap)
    ```bash
    git clone https://github.com/introlab/rtabmap.git rtabmap
    cd rtabmap/build
    cmake ..
    make -j$(sysctl -n hw.logicalcpu)
    sudo make install
    ```
2. Execute the application (named "rtabmap" in `rtabmap/build/bin` directory).
3. See [Tutorials](https://github.com/introlab/rtabmap/wiki/Tutorials) for a simple example of usage.

#### Deployment
* Call `package` target:
    ```
    cmake -DBUILD_AS_BUNDLE=ON ..
    make package
 
    # Packaging will be finished but the resulting App 
    # cannot be started because of a signing issue (killed on start).
    # Find a valid xcode certificate in "keychain Access" app,
    # then use full common name. Example:
    cd _CPack_Packages/Darwin/DragNDrop/RTABMap-0.21.0-Darwin/ALL_IN_ONE
    codesign --deep --force -s "Apple Development: FIRSTNAME LASTNAME (XXXXXXXXXX)" RTABMap.app

    # Create image manually:
    cd ..
    hdiutil create -volname RTABMap-0.21.0 -srcfolder ALL_IN_ONE -ov -format UDZO RTABMap-0.21.0-Darwin.dmg
    ```

* Packaging issues:
    * If the RTABMap.app is built with pdal, there was a crash because it could not find `libpdal_util.15.dylib`:

    ```
    cd RTABMap.app/Contents/Frameworks
    otool -L libpdalcpp.15.2.0.dylib 
    libpdalcpp.15.2.0.dylib:
        ...
        @rpath/libpdal_util.15.dylib (compatibility version 15.0.0, current version 15.2.0, reexport)
        ...
    ```

    Change @rpath to @executable_path inside the package:

    ```
    install_name_tool -change @rpath/libpdal_util.15.dylib @executable_path/../Frameworks/libpdal_util.15.dylib libpdalcpp.15.2.0.dylib
    ```

    * If cpack cannot resolve an item with `@loader_path` prefix like `@loader_path/libcom_err.3.0.dylib`, the file may be local in one of the subdirectory dependencies under `/opt/homebrew`. Find the file and copy/symlink it inside `/opt/homebrew/lib` directory so that `fixup_bundle` can find it.

     * With Qt6, we can ignore errors like `ERROR: Cannot resolve rpath "@rpath/QtGui.framework/Versions/A/QtGui"` on qt deploy step.

<a name="ios"/>

## iOS <img src="https://raw.githubusercontent.com/wiki/introlab/rtabmap/doc/logos/ios.png" alt="iOS" height="20"/> 
### Download on App Store:
https://apps.apple.com/ca/app/rtab-map-3d-lidar-scanner/id1564774365

### To build from source:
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
* [Nightly releases here!](https://github.com/introlab/rtabmap/actions/workflows/cmake-windows.yml?query=branch%3Amaster) (version automatically built from latest commit on master, click on latest windows build and scroll down for the artifacts)
* Driver for Kinect XBOX 360 / Kinect for Windows:
    * A (Recommended for binaries): Install [Kinect for Windows SDK 1.6](http://www.microsoft.com/en-ca/download/confirmation.aspx?id=34808), then select "OpenNI2" driver in RTAB-Map.
    * B (Required if you compile from source): Install [OpenNI-Win64-1.5.4-Dev.msi](https://googledrive.com/host/0B46akLGdg-uad0kyZzk5bDRYblE/OpenNI-Win64-1.5.4-Dev.msi) and [Sensor-Win-OpenSource64-5.1.0.msi](https://googledrive.com/host/0B46akLGdg-uad0kyZzk5bDRYblE/Sensor-Win-OpenSource64-5.1.0.msi), then select "OpenNI-PCL" driver in RTAB-Map.
* Driver for XtionPRO Live: 
    * [OpenNI-Windows-x64-2.2.0.33.zip](https://structure.io/openni)
* [Driver RealSense R200](https://software.intel.com/en-us/intel-realsense-sdk/download)
* [Driver ZED](https://www.stereolabs.com/developers/)
* Driver for the Kinect v2 / Kinect XBOX One: 
    * Install [UsbDK](https://github.com/daynix/UsbDk/releases) version listed in the release you downloaded. See [libfreenect2](https://github.com/OpenKinect/libfreenect2#windows--visual-studio) page for more info.
    * [Kinect for Windows SDK 2.0](https://www.microsoft.com/en-ca/download/details.aspx?id=44561) + [Kinect for Windows Runtime 2.0](https://www.microsoft.com/en-ca/download/details.aspx?id=44559)
* **Installation errors:** 
    * [Update OpenCL](https://streamcomputing.eu/blog/2015-03-16/how-to-install-opencl-on-windows/) if you have "`The procedure entry point clReleaseDevice cound not be located in the dynamic link library OpenCL.dll`"
* Issues:
    * High CPU Usage (100% all cores/threads): Most of the cases, this is related to OpenMP, try setting environment variable `OMP_WAIT_POLICY` to passive.

* [Tutorials](https://github.com/introlab/rtabmap/wiki/Tutorials)

### Source
_Updated March 2023_
#### vcpkg

You can download and install rtabmap using the [vcpkg](https://github.com/Microsoft/vcpkg) dependency manager. Set environment variable `VCPKG_DEFAULT_TRIPLET=x64-windows` for convenience. **WARNING**: you should have at least 30-35 GB space left on your hard drive to avoid vcpkg compilation failures. Instructions below will assume you are using `x64-windows` triplet by default. From a "x64 visual studio command prompt":
 ```
 git clone https://github.com/Microsoft/vcpkg.git
 cd vcpkg
 bootstrap-vcpkg.bat
 vcpkg integrate install
 vcpkg install rtabmap[tools] --clean-after-build

 # If qtdeclarative step is failing, try reducing path length of 
 # the build tree and decrease parallel jobs (RAM issue):
 set VCPKG_MAX_CONCURRENCY=4
 vcpkg install rtabmap[tools] --clean-after-build --x-buildtrees-root=C:\b
 ```
The rtabmap port in vcpkg is kept up to date by Microsoft team members and community contributors. If the version is out of date, please [create an issue or pull request](https://github.com/Microsoft/vcpkg) on the vcpkg repository.

To build rtabmap with camera drivers or other dependencies not available in vcpkg, you may use vcpkg just for those dependencies:
 ```
 vcpkg install ceres g2o octomap zlib sqlite3 opencv[contrib,nonfree] pcl[qt,vtk] yaml-cpp boost-crc --clean-after-build
``` 
 * **g2o issue**: With latest vcpkg version, make sure to use this PR (https://github.com/microsoft/vcpkg/pull/45000) to avoid g2o's libraries linking issues.

Then build rtabmap manually (with a Visual Studio solution):
 ```
 git clone https://github.com/introlab/rtabmap.git
 cd rtabmap/build
 cmake -DCMAKE_TOOLCHAIN_FILE=C:/vcpkg/scripts/buildsystems/vcpkg.cmake ..
 cmake --build . --config Release
 ```

Execute the application (named "RTABMap.exe").

See [Tutorials](https://github.com/introlab/rtabmap/wiki/Tutorials) for a simple example of usage.

#### Optional dependencies

 * [GTSAM](https://github.com/borglab/gtsam): download 4.0.0-alpha2 version from https://github.com/borglab/gtsam/releases and this patch [gtsam-4.0.0-alpha2-MSVC.patch](https://gist.github.com/matlabbe/f66f65540df61edee87d2aa2777e3a73).

        vcpkg install boost-format boost-assign --clean-after-build
        git clone --branch 4.0.0-alpha2 https://github.com/borglab/gtsam.git
        cd gtsam
        git apply gtsam-4.0.0-alpha2-MSVC.patch
        mkdir build
        cd build
        cmake -DCMAKE_TOOLCHAIN_FILE=C:/vcpkg/scripts/buildsystems/vcpkg.cmake -DGTSAM_BUILD_EXAMPLES_ALWAYS=OFF -DGTSAM_BUILD_TESTS=OFF -DGTSAM_BUILD_STATIC_LIBRARY=ON -DGTSAM_BUILD_UNSTABLE=OFF -DGTSAM_INSTALL_CPPUNILITE=OFF -DGTSAM_USE_SYSTEM_EIGEN=ON ..
        cmake --build . --config Release --target install

 * [libpointmatcher](https://github.com/ethz-asl/libpointmatcher) (download this patch [pointmatcher_windows_dll.patch](https://gist.github.com/matlabbe/fabab6d0d0e0960dd94e8b633ad713cb))

        vcpkg install boost-assign boost-program-options boost-timer --clean-after-build
        git clone https://github.com/ethz-asl/libnabo.git
        git clone https://github.com/ethz-asl/libpointmatcher.git

        cd libnabo
        git checkout c925c47
        mkdir build
        cmake ..
        cmake --build . --config Release --target install
        
        cd libpointmatcher
        git checkout 7dc58e5
        git apply pointmatcher_windows_dll.patch
        mkdir build
        cmake -DCMAKE_TOOLCHAIN_FILE=C:/vcpkg/scripts/buildsystems/vcpkg.cmake ..
        cmake --build . --config Release --target install
        # Delete libpointmatcher config files in installed CMake directory, we will use only the ones in installed share\libpointmatcher\cmake folder.

 * [depthai](https://github.com/luxonis/depthai-core): make sure to use `-DBUILD_SHARED_LIBS=ON` on the first cmake so that all hunter's dependencies are built as shared libraries.

 * [realsense2](https://github.com/IntelRealSense/librealsense/releases): you can use the binaries, but for this [T265 issue](https://github.com/IntelRealSense/librealsense/issues/9030), you can add this [patch](https://gist.github.com/matlabbe/8d66bbf3c690aa689c73da1a8708306b) to vcpkg realsense2 port (`vcpkg install realsense2[core,tm2]`). 

 * [CCCoreLib](https://github.com/CloudCompare/CCCoreLib): make nanoflann interface PRIVATE instead of PUBLIC.

#### Deployment
 ```
 cmake -DBUILD_AS_BUNDLE=ON ..
 cmake --build . --config Release --target package
 ```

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
1. If built from source, from the build directory, you can do `make uninstall`.
2. Remove the RTAB-Map's source directory.
3. Remove RTAB-Map's working directory in "~/Documents/RTAB-Map".
4. Remove RTAB-Map's configuration file in "~/.rtabmap/rtabmap.ini".

<a name="umacosx"/>

## Mac OS X (standalone)
1. If built from source, from the build directory, you can do `make uninstall`.
2. Drag-and-drop the application in the trash.
3. Remove RTAB-Map's working directory in "~/Documents/RTAB-Map".
4. Remove RTAB-Map's configuration file in "~/.rtabmap/rtabmap.ini".

<a name="uwindows"/>

## Windows (standalone)
1. Use the uninstaller provided.
2. Remove RTAB-Map's working directory in "User's directory/Documents/RTAB-Map".
3. Remove RTAB-Map's configuration file in "User's directory/.rtabmap/rtabmap.ini".