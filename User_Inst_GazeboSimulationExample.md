# 1.4.3 Gazebo Simulation Scene Setup
**Note:** This tutorial assumes that you have completed tutorials:
* [Unity on Windows](User_Inst_Unity3DOnWindows)
* [Ubuntu on Oracle VM](User_Inst_UbuntuOnOracleVM)
* [ROS on Ubuntu](User_Inst_ROSOnUbuntu)
* [Gazebo Setup on VM](User_Inst_Gazebo)

### Setting up ROS

<details>

<summary class="button primary"><u><b>ROS2 Humble - R2D2</b></u></summary>

<br>

* Place the folder [`gazebo_simulation_scene2`](https://github.com/siemens/ros-sharp/tree/master/ROS%20Packages/ROS2/unity_simulation_scene2) and [`file_server2`](https://github.com/siemens/ros-sharp/tree/master/ROS%20Packages/ROS2/file_server2) inside the `/src` folder of your ROS workspace and rebuild your workspace. 

* In your Unity Package Manager, select ROS# -> Samples and import the `Gazebo Simulation Scenes ROS2`. 

* You can follow this step in the preparation part of our [tutorial video on Youtube](https://www.youtube.com/watch?v=ZC9eY0alGDY).

</details>

<details>

<summary class="button primary"><u><b>ROS1 Noetic - TurtleBot2</b></u></summary>

<br>

* Place the folder `gazebo_simulation_scene` (from [here](https://github.com/siemens/ros-sharp/tree/master/ROS)) inside the `src` folder of your Catkin workspace and rebuild your workspace.
* In the directory `gazebo_simulation_scene/scripts` make  the file `joy_to_twist.py` executable by running
```
chmod +x joy_to_twist.py
```

</details>
<br>

**Next tutorial: [Unity application examples with ROS communication](User_App_ROS_ApplicationExamplesWithROSConnection) or [Installing and Configuring ROS# for .NET](User_Inst_InstallationROS_sharp_DotNET.md)**

----
© Siemens AG, 2017-2024
