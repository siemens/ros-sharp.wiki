# 1.3.3 TurtleBot Setup

Note: This tutorial assumes that you have completed tutorials:
* [Ubuntu on VM](User_Inst_UbuntuOnOracleVM)
* [ROS on Ubuntu](User_Inst_ROSOnUbuntu)


<details>
<summary class="button primary"><u><b>ROS2 Humble - TurtleBot4</b></u></summary>
<br>


> $\textcolor{red}{\textsf{Important:}}$ With ROS2, ROS# has moved its tutorials to R2D2 from TurtleBot for convenience. Thus, this section is optional and won't be used in any ROS# tutorial. Also, you don't need to install any robot for those tutorials as R2D2 is already included in the *file_server2* package (see [File Server Package](Dev_FileServer.md)).

This tutorial explains how to set up the example robot [TurtleBot4](https://turtlebot.github.io/turtlebot4-user-manual/setup/basic.html).

*  Install the required TurtleBot4 sources on the VM
```
sudo apt update && sudo apt install ros-humble-turtlebot4-*
```

</details>

<details>
<summary class="button primary"><u><b>ROS1 Noetic - TurtleBot2</b></u></summary>

<br>

This tutorial explains how to set up the example robot [TurtleBot2](http://www.turtlebot.com/turtlebot2/).

*  Install the required TurtleBot2 sources on the Ubuntu VM
```
sudo apt-get install ros-kinetic-turtlebot ros-kinetic-turtlebot-apps ros-kinetic-turtlebot-interactions ros-kinetic-turtlebot-simulator ros-kinetic-kobuki-ftdi ros-kinetic-ar-track-alvar-msgs ros-kinetic-turtlebot-gazebo
```
* Set the required environment variables:

```
export TURTLEBOT_BASE=roomba
export TURTLEBOT_STACKS=circles
export export TURTLEBOT_3D_SENSOR=kinect
```

</details>

<br>

**Next tutorial: [Installing and Configuring ROS# for Unity](User_Inst_InstallationROS_sharp.md) or [Installing and Configuring ROS# for .NET](User_Inst_InstallationROS_sharp_DotNET.md)**

----
© Siemens AG, 2017-2024
<!-- 
<style>
/* Button styles */
summary.button {
  display: inline-block;
  padding: 3px 8px;
  background-color: #238636;
  color: #fff;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  margin-bottom: 10px; /* Add margin to create space below the button */
}

/* Button hover effect */
summary.button:hover {
  background-color: #196c2e;
}

/* Remove default list styles */
details > div {
  margin-left: 20px;
}

details > div ol,
details > div ul {
  list-style-type: none;
  padding-left: 0;
}
</style> -->