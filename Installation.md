This page shows how to install RTAB-Map on different systems.

 * [ROS Version](#ros)  
 * [Standalone](#standalone)  
  * [Ubuntu](#ubuntu)
  * [Mac OS X](#macosx)
  * [Windows](#windows)
  * [Sensor Issues](#issues)
 * [Uninstall](#uninstall)
  * [Ubuntu (or built from source)](#uubuntu)
  * [Mac OS X (standalone)](#umacosx)
  * [Windows (standalone)](#uwindows)

***

<a href="https://code.google.com/p/rtabmap/wiki/Installation#ROS_version"><img src="https://rtabmap.googlecode.com/svn/trunk/doc/logos/ros.png" alt="ROS" width="100"/></a>  <a href="https://code.google.com/p/rtabmap/wiki/Installation#Ubuntu"><img src="https://rtabmap.googlecode.com/svn/trunk/doc/logos/ubuntu.png" alt="Ubuntu" width ="100"/></a>  <a href="https://code.google.com/p/rtabmap/wiki/Installation#Mac_OS_X"><img src="https://rtabmap.googlecode.com/svn/trunk/doc/logos/apple.jpg" alt="Mac OS X" width ="100"/></a>  <a href="https://code.google.com/p/rtabmap/wiki/Installation#Windows"><img src="https://rtabmap.googlecode.com/svn/trunk/doc/logos/windows.png" alt="Windows" width ="100"/></a> 

<a name="ros"/>
## ROS version <img src="https://rtabmap.googlecode.com/svn/trunk/doc/logos/ros.png" alt="ROS" height="20"/>
This section shows how to install RTAB-Map ros-pkg on **ROS Hydro** (Catkin build). Note that RTAB-Map 0.6 works only with the PCL 1.7, which is the default version installed with ROS Hydro (**Fuerte and Groovy are not supported**).

**Note for ROS Indigo**: You have to build OpenCV from source to have access to **nonfree module** required by RTAB-Map. See issue 8 for more details.

The next instructions assume that you have setup your ROS workspace using this [http://wiki.ros.org/catkin/Tutorials/create_a_workspace tutorial]. The workspace path is `~/catkin_ws` and your `~/.bashrc` contains:
 
 ```
source /opt/ros/hydro/setup.bash
source ~/catkin_ws/devel/setup.bash
```

First, you need to install the RTAB-Map standalone libraries in your Catkin workspace.
 
 ```
$ svn checkout http://rtabmap.googlecode.com/svn/trunk/rtabmap rtabmaplib
$ cd rtabmaplib/build
$ cmake -DCMAKE_INSTALL_PREFIX=~/catkin_ws/devel ..  [<---double dots included]
$ make -j4
$ make install
```

Now install the RTAB-Map ros-pkg in your src folder of your Catkin workspace.
 
 ```
$ cd ~/catkin_ws
$ svn checkout http://rtabmap.googlecode.com/svn/trunk/ros-pkg src/rtabmap
$ catkin_make
```

See [ROS#RGBD-SLAM:_basic ROS page] for an example of RTAB-Map ros-pkg usage.

<a name="standalone"/>
## Standalone version

<a name="ubuntu"/>
### Ubuntu <img src="https://rtabmap.googlecode.com/svn/trunk/doc/logos/ubuntu.png" alt="Ubuntu" height="20"/>

#### If ROS Hydro is already installed
If ROS Hydro is installed, dependencies should already be satisfied.

 1. System dependencies
  
  ```
  $ sudo apt-get install libsqlite3-dev libpcl-1.7-all libfreenect-dev ros-hydro-opencv2
```
 2. Download RTAB-Map source:  [https://code.google.com/p/rtabmap/source/checkout SVN]
  
  ```
  $ svn checkout http://rtabmap.googlecode.com/svn/trunk/rtabmap rtabmap
  $ cd rtabmap/build
  $ cmake ..
  $ make -j4
  $ make install
```
 3. Execute the application (named "rtabmap").
 4. See [Tutorials] for a simple example of usage.

#### If ROS Hydro is not installed

 1. System dependencies
  
  ```
  $ sudo apt-get install cmake libsqlite3-dev libqt4-dev libpcl-1.7-all libfreenect-dev 
```
  * To install `libpcl-1.7-all`, you may need to add ROS repositories by doing steps 1.2, 1.3 and 1.4 of this [http://wiki.ros.org/hydro/Installation/Ubuntu page] (on step 1.3, use _trusty_ instead of _raring_ if you are on Ubuntu 14.04):
   * Ubuntu 14.04 LTS Trusty

    ```
  $ sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu trusty main" > /etc/apt/sources.list.d/ros-latest.list'
  $ wget http://packages.ros.org/ros.key -O - | sudo apt-key add -
  $ sudo apt-get update
```
   * Ubuntu 12.04 LTS Precise

    ```
  $ sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu precise main" > /etc/apt/sources.list.d/ros-latest.list'
  $ wget http://packages.ros.org/ros.key -O - | sudo apt-key add -
  $ sudo apt-get update
```
  * You will also have to build OpenCV from [http://opencv.org/downloads.html source] to have access to *nonfree module* required by RTAB-Map:
   ```
  $ cd opencv
  $ mkdir build
  $ cd build
  $ cmake -DCMAKE_BUILD_TYPE=Release ..
  $ make -j4
  $ sudo make install
```
 2. Download RTAB-Map source:  [https://code.google.com/p/rtabmap/source/checkout SVN]

  ```
  $ svn checkout http://rtabmap.googlecode.com/svn/trunk/rtabmap rtabmap
  $ cd rtabmap/build
  $ cmake ..
  $ make -j4
  $ make install
```
 3. Execute the application (named "rtabmap").
 4. See [Tutorials] for a simple example of usage.

<a name="macosx"/>
### Mac OS X <img src="https://rtabmap.googlecode.com/svn/trunk/doc/logos/apple.jpg" alt="Mac OS X" height="20"/> 
#### Binaries
 * [http://bit.ly/1mAjtyL RTABMap-0.6.5-Darwin.dmg] (56 MB)
 * Sensor setup:
  * Kinect Xbox 360: Install OpenNI packages: [https://googledrive.com/host/0B46akLGdg-uad0kyZzk5bDRYblE/OpenNI-MacOSX-v1.5.4.0.pkg OpenNI-MacOSX-v1.5.4.0.pkg] and [https://googledrive.com/host/0B46akLGdg-uad0kyZzk5bDRYblE/Sensor-MacOSX-v5.1.0.41.pkg Sensor-MacOSX-v5.1.0.41.pkg] .
  * XtionPRO Live: Install OpenNI2 [https://googledrive.com/host/0B46akLGdg-uad0kyZzk5bDRYblE/OpenNI-MacOSX-x64-2.2.tar-3.bz2 OpenNI-MacOSX-x64-2.2.0.33] or download this file [https://googledrive.com/host/0B46akLGdg-uad0kyZzk5bDRYblE/557-primesense-usb.rules 557-primesense-usb.rules] and execute ```$ sudo copy 557-primesense-usb.rules /etc/udev/rules.d/557-primesense-usb.rules```
 * [Tutorials]
#### Source
 1. Install [http://www.cmake.org/cmake/resources/software.html CMake]
 2. Install [http://qt.nokia.com/downloads/downloads#qt-lib Qt4 libraries]
 3. Install [http://opencv.org OpenCV2.4+]
 4. Install [http://www.pointclouds.org/downloads/macosx.html PCL 1.7 dependencies] for Mac OS X:
  * boost, 
  * Eigen, 
  * FLANN, 
  * VTK with Qt support, 
  * QHull, 
  * OpenNI
 5. Download PCL 1.7 [https://github.com/PointCloudLibrary/pcl/releases/tag/pcl-1.7.1 source]:

  ```
  $ cd pcl-1.7.X-src
  $ mkdir build
  $ cd build
  $ cmake -DCMAKE_BUILD_TYPE=Release ..
  $ make -j4
  $ sudo make install
```
 6. Download RTAB-Map source:  [https://code.google.com/p/rtabmap/source/checkout SVN]:

  ```
  $ svn checkout http://rtabmap.googlecode.com/svn/trunk/rtabmap rtabmap
  $ cd rtabmap/build
  $ cmake ..
  $ make
  $ make install
```
 7. Execute the application (named "rtabmap").
 8. See [Tutorials] for a simple example of usage.

#### Issues
 * If you see a misalignment between the depth and the RGB or the point cloud is mirrored when using source from OpenNI-PCL, see this page [https://github.com/PointCloudLibrary/pcl/wiki/MacOS] on PCL project. 

  <img src="http://rtabmap.googlecode.com/svn/trunk/doc/install/macIssue.png" alt="" width="800">

 * On my machine, the SamplesConfig.xml is located here /etc/openni/SamplesConfig.xml, it should look like this (note GlobalMirror=False, RegistrationType and Registration are set) after modifications:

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

<a name="windows"/>
### Windows <img src="https://rtabmap.googlecode.com/svn/trunk/doc/logos/windows.png" alt="Windows" height="20"/> 
#### Win64 Binaries
 * ZIP
  * [http://bit.ly/1mM3pRs RTABMap-0.7.0-win64.zip]
 * Installer
  * [http://bit.ly/1qSgELI RTABMap-0.7.0-win64.exe] (24 MB)
 * Dependencies
  * Driver for Kinect XBox 360: [https://googledrive.com/host/0B46akLGdg-uad0kyZzk5bDRYblE/OpenNI-Win64-1.5.4-Dev.msi OpenNI-Win64-1.5.4-Dev.msi], [https://googledrive.com/host/0B46akLGdg-uad0kyZzk5bDRYblE/Sensor-Win-OpenSource64-5.1.0.msi Sensor-Win-OpenSource64-5.1.0.msi]
  * Driver for XtionPRO Live: [https://googledrive.com/host/0B46akLGdg-uad0kyZzk5bDRYblE/OpenNI-Windows-x64-2.2.0.33.zip OpenNI-Windows-x64-2.2.0.33.zip]
 * [Tutorials]

#### Source
Example for NMake (Visual Studio 2010)
 1. To compile, you should open a *Visual Studio command prompt*. This command prompt set all variables and paths to build over Visual Studio, and required for CMake to find windows dependencies like *psapi* library.
  * x64: "Start -> All Programs -> Microsoft Visual Studio 2010 -> Visual Studio Tools -> Visual Studio Command Prompt Win64 (2010)"
 2. Install [http://www.cmake.org/cmake/resources/software.html CMake 2.8+], cmake or cmake-gui should be executed from a Visual Studio command prompt.
 3. Install [http://opencv.org OpenCV 2.4+]
 4. Install [http://tortoisesvn.net/downloads.html TortoiseSVN] for a SVN interface
 5. Install [http://www.zlib.net/ zlib]
  * On x64, you can download only this: [https://docs.google.com/uc?authuser=0&id=0B46akLGdg-uaYm9MTTI4MUtUcmc&export=download zlib-1.2.8-vc2010-x64] (extract to "c:\Program Files\zlib" and add the bin directory to the PATH)
  * Note if you build zlib from source: 

   ```
$ cd zlib-1.2.8
$ mkdir build
$ cd build
$ cmake -G"NMake Makefiles" -DCMAKE_BUILD_TYPE=Release ..
$ nmake
$ nmake install
```
 6. Install all VS 2010 [http://pointclouds.org/downloads/windows.html binary dependencies] for PCL under MSVC 2010 column:
  * boost, 
  * Eigen, 
  * FLANN, 
  * VTK with Qt support, 
  * Qt,
  * QHull, 
  * OpenNI
 7. Download PCL 1.7.2 [https://github.com/PointCloudLibrary/pcl/releases/tag/pcl-1.7.2 source]:

  ```
  $ cd pcl-1.7.2-src
  $ mkdir build
  $ cd build
  $ cmake -G"NMake Makefiles" -DCMAKE_BUILD_TYPE=Release ..
  $ nmake
  $ nmake install
```
  You would need to add the installed "bin" directory to the Path (see environnement variable).
 8. Get RTAB-Map source and build :
  * Download RTAB-Map source:  [https://code.google.com/p/rtabmap/source/checkout SVN]:

   ```
  $ cd rtabmap/build
  $ cmake -G"NMake Makefiles" -DCMAKE_BUILD_TYPE=Release ..
  $ nmake
```
 9. Execute the application (named "rtabmap").
 10. See [Tutorials] for a simple example of usage.

<a name="issues"/>
### Sensor Issues
 * Low performance of ASUS Xtion with OpenNI2 on USB3
  * If the Xtion is not detected on USB3: try [https://my.artec3d.com/kb/upgrading_asus_firmware updating the firmware] of the Xtion.
  * If the Xtion is connected on an USB3 and there is a very low acquisition performance, try [https://my.artec3d.com/kb/ps1080 this] by editing the `PS1080.ini` file located in OpenNI2 installation folder (if RTAB-Map is installed with binaries, the file is in `bin/OpenNI2/Drivers/PS1080.ini`). Uncomment lines:

   ```
USB interface=2 (line 28)
Input format=1 (line 50)
Input format=5 (line 117)
```

<a name="uninstall"/>
## Uninstall

<a name="uubuntu"/>
### Ubuntu (or built from source)
 # Remove the RTAB-Map's source directory.
 # Remove RTAB-Map's working directory in "~/Documents/RTAB-Map".
 # Remove RTAB-Map's configuration file in "~/.rtabmap/rtabmap.ini".

<a name="umacosx"/>
### Mac OS X (standalone)
 # Drag-and-drop the application in the trash.
 # Remove RTAB-Map's working directory in "~/Documents/RTAB-Map".
 # Remove RTAB-Map's configuration file in "~/.rtabmap/rtabmap.ini".

<a name="uwindows"/>
### Windows (standalone)
 # Use the uninstaller provided.
 # Remove RTAB-Map's working directory in "User's directory/Documents/RTAB-Map".
 # Remove RTAB-Map's configuration file in "User's directory/.rtabmap/rtabmap.ini".