# 1.3 [ROS](http://www.ros.org/) on Ubuntu
**Note:** This tutorial assumes that you have completed [Ubuntu on VM](User_Inst_UbuntuOnOracleVM) tutorial.


### 1. Setting up ROS
1. Check [ROS Distributions Page](http://wiki.ros.org/Distributions) for ROS/Ubuntu compatibility. 
    * For Ubuntu 22, follow [this tutorial](https://docs.ros.org/en/humble/Installation.html) to install ROS2 Hubmle.     
    * For Ubuntu 20, follow [this tutorial](http://wiki.ros.org/noetic/Installation/Ubuntu) to install ROS Noetic
   
2. Follow [this tutorial](http://wiki.ros.org/ROS/Tutorials/InstallingandConfiguringROSEnvironment) to  configure the ROS1 and [this tutorial](https://docs.ros.org/en/humble/Tutorials/Beginner-CLI-Tools/Configuring-ROS2-Environment.html) for ROS2 environment. 


### 2. Setting Up ROS Websocket

ROS# uses websocket. So you need to install and launch a ROS 1 or ROS 2 websocket on your system. Here's how:

* __For ROS1__

```bash
# Install rosbridge_suite
sudo apt-get install ros-noetic-rosbridge-suite

# Launch ROS 1 websocket
roslaunch rosbridge_server rosbridge_websocket.launch
```
* __For ROS2__
```bash
# Install rosbridge_suite
sudo apt-get install ros-humble-rosbridge-server

# Launch ROS 2 websocket
ros2 launch rosbridge_server rosbridge_websocket_launch.xml
```

### 3. Learning your Local IP

You can find your local IP address using,
  *  ```hostname -I``` (Ubuntu)
  *  `ifconfifg` (Ubuntu, requries network tools)
  *  ``ipconfig`` (Windows)

>__Note:__ ROS#, Unity, and .NET projects: Ensure that ROS# and your ROS websocket server are running on the same local network.




##### Next tutorial: [Gazebo Setup on VM](User_Inst_Gazebo)

----
© Siemens AG, 2017-2026


