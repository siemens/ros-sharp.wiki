# 2.3 Transfer a URDF from Unity to ROS
Note: This tutorial assumes that you have completed tutorial:
[1 - Installation and Configuration](User_Inst_InstallationAndConfiguration).

### In Ubuntu VM:
* Using the following command, launch the `ros_sharp_communication` from `file_server` ROS package file which was previously downloaded in the [ROS on Ubuntu](User_Inst_ROSOnUbuntu) tutorial. This will launch `rosbridge_websocket` and `file_server`, with specific parameters so that ROS is ready to receive any information sent from Unity. For more info, see the [file server package](Dev_FileServer).

<details>
<summary class="button primary"><b><u>ROS2 Humble</u></b></summary>

```bash
# Inside the root of your workspace folder (not /src)
colcon build
source install/local_setup.bash
ros2 launch file_server2 ros_sharp_communication.launch.py

# If you are tranferring files larger than 100Mb:
ros2 launch file_server2 ros_sharp_communication.launch.py max_message_size:=<desired_size_in_bytes>
```

</details>

<details>
<summary class="button primary"><b><u>ROS1 Noetic</u></b></summary>

```bash
catkin_make
source devel/setup.bash
roslaunch file_server ros_sharp_communication.launch
```

</details>

### In Unity
* In Unity go to `RosBridgeClient` > `Transfer URDF to ROS...`<br />
* The URDF tools in the ROS# Unity package do not use an additional ROS# Connector instance, but use the connector already present in the scene. If there is none, the button next to `ROS Connector Status` will turn red and be pressable. If you click on it, you can create an empty game object with a ROS Connector component. Don't forget to adjust your ROS Connector settings! <br />
> **Important Note:** It is advised that you should increase the `Seconds Timeout` in your ROS Connector. Otherwise, it may disconnect without completing all the files. 
* In ROS2, parameters are handled as `<node_name>:<parameter_name>` and, in ROS1, just the parameter name is sufficient. You can select your ROS version from the ROS Connector and `Reset to Default` button will fill the input files according to your ROS version. You can also hover your mouse over them to get a syntax hint. <br/>
![TransferToRosWindow](https://raw.githubusercontent.com/wiki/siemens/ros-sharp/img/User_App_ROS_TransferURDFToROS_EditorWindow.PNG)<br />
* Select a URDF file to export. In order to transfer meshes and texture files properly, the URDF file must be in the same root folder as the assets.
* Create a package and enter its name. The URDF file and any resources it needs will be transferred to this package. For example:
```bash
# Inside the /src of your workspace folder 
ros2 pkg create --build-type ament_python --license Apache-2.0 urdf_export_test

# Inside the root of your workspace folder (not /src)
colcon build
source install/local_setup.bash
```
* Initiate the transfer by clicking the button `Publish Robot Description`.
* Once all the files have been transferred, you will find them in the ``install`` directory of your workspace folder. As for our example, it's ``<your_workspace_folder>/install/urdf_export_test/share/<robot_package_name>/``

### In Ubuntu VM

<img src="https://raw.githubusercontent.com/wiki/siemens/ros-sharp/img/User_App_ROS_TransferURDFToROS_RVIZ.PNG" alt="ROS# Package Install from Git" style="padding-top: 10px; padding-bottom: 5px; width: 95%; height: 95%;">

Using the `visualize_robot` launch file from the `File Server` package, you can view your robot in rviz, with robot/joint states synchronised with ROS.   

<details>
<summary class="button primary"><b><u>ROS2 Humble</u></b></summary>

<br>

* In your workspace folder, all URDF files will be in the package that you specified previously. As well, you can now access the ``joint/robot_state_publisher`` ROS2 parameters.

* To visualize the transferred robot;
```bash
# Inside the root of your workspace folder (not /src)
colcon build
source install/local_setup.bash
ros2 launch file_server2 visualize_robot.launch.py

# By default, opens r2d2.urdf from the package urdf_export_test. 
```

This will launch `robot_state_publisher`, `joint_state_publisher`, and RVIZ.

* You can continue to use this launch file for your own purposes outside of this tutorial by modifying the launch parameters.

```bash
# Change urdf file name:
ros2 launch file_server2 visualize_robot.launch.py urdf_file:=your_robot_name.urdf

# Change package name:
ros2 launch file_server2 visualize_robot.launch.py package_name:=your_package_name

# Change default RVIZ config file: (config is expected to be in the /rviz folder of your package)
ros2 launch file_server2 visualize_robot.launch.py rviz_config_file:=your_rviz_config_file.rviz
```

</details>

<details>
<summary class="button primary"><b><u>ROS1 Noetic</u></b></summary>

<br>

* In your catkin workspace, all URDF files will be in the package that you specified previously. As well, you can now access the rosparams `/robot_description` and `/robot_name`.
* To visualize the transferred robot, run the following command, replacing `<package name>` by the name of the ROS package that you specified in Unity above:
 ```bash
roslaunch file_server visualize_robot.launch model:=$(rospack find <package name>)/robot_description.urdf
```
 This will launch `robot_state_publisher`, `joint_state_publisher`, and RVIZ.
 

</details>



##### Next tutorial: [Unity Simulation Scene Example](User_App_ROS_GazeboSimulationExample)

----
© Siemens AG, 2017-2026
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
