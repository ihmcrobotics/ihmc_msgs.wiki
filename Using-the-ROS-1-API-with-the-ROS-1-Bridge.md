This wiki page outlines how to configure and use the ROS 1 Bridge, enabling ROS 1 support for IHMC Open Robotics Software based projects.

### Prerequisites

The ROS 1 bridge is a ROS 2 package; in order to use the bridge, you must have a system that can support both ROS 1 and ROS 2.

We will not cover installing ROS 2 in this setup guide. You can find information about setting up a bridge compatible system here: https://github.com/ros2/ros1_bridge/

The only difference between the normal `ros1_bridge` setup and our setup is that, because the bridge builds in support for message types at compile time, you need a version of the package that has our messages compiled in to it. We suggest looking at the [Releases](https://github.com/ihmcrobotics/ihmc_msgs/releases) section of this repository, where you will find release tags that have the appropriate bridge tarball uploaded alongside.

### Installing the bridge

The bridge is provided as a standalone ROS 2 space. It is already built and should not be included in another ROS 2 workspace's `src`. Simply follow the instructions to install the normal bridge, then untar our bridge and overlay its setup on top of your system ROS 2 setup.



