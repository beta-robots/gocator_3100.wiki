### Overview
This repository holds code of a ROS-package for point cloud acquisition with a [Gocator3109A](http://lmi3d.com/products/gocator/snapshot-sensor) camera.

### Dependencies
The package has been tested with the following dependencies:
* Ubuntu 14.04
* CMake + gcc
* ROS Indigo
* Point Cloud Library (shipped with ROS)
* GoSDK library (propietary library from manufacturer LMI3D)

To install GoSDK dependency, the following steps are required: 

1. With a Serial Number of a device, register as a customer at the [LMI website](http://downloads.lmi3d.com/)

2. Download the SDK file: 14400-4.4.4.40_SOFTWARE_GO_SDK.zip

3. Uncompress

4. ``$ cd GO_SDK/Gocator `` 

5. ``$ make -f GoSdk-Gnu.mk ``

6. Modify line 58 of CMakeFile.txt to add your path (THis point will be improved, see issues)

### Download
`` $ git clone``

### Build
Once all the dependencies are installed, and the code has been download, the build procedure is the ROS-catkin standard:


