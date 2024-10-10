# 1.4.2 Unity Simulation Scene Setup
Note: This tutorial assumes that you have completed tutorials:
* [Unity on Windows](User_Inst_Unity3DOnWindows)
* [Ubuntu on VM](User_Inst_UbuntuOnOracleVM)
* [ROS on Ubuntu](User_Inst_ROSOnUbuntu)



<details>
<summary class="button primary"><u><b>ROS2 Humble - R2D2</b></u></summary>

<br>

* In the Ubuntu VM, install `tkinter` (which is required by `mouse_to_joy2.py`) via
```bash
sudo apt update && sudo apt install python3-tk
```
* Place the folder [`unity_simulation_scene2`](https://github.com/siemens/ros-sharp/tree/master/ROS%20Packages/ROS2/unity_simulation_scene2) and [`file_server2`](https://github.com/siemens/ros-sharp/tree/master/ROS%20Packages/ROS2/file_server2) inside the `/src` folder of your ROS workspace and rebuild your workspace. 

* In your Unity Package Manager, select ROS# -> Samples and import the `Unity Simulation Scenes ROS2`. 

* You can follow this step in the preparation part of our [tutorial video on YouTube](https://www.youtube.com/watch?v=VNZWPHR-ydQ).


```bash
# Inside the root of your workspace folder (not /src)
colcon build
source install/local_setup.bash
```
</details>

<details>
<summary class="button primary"><u><b>ROS1 Noetic - TurtleBot2</b></u></summary>
<br>

Note: This tutorial assumes that you have complated [TurtleBot Setup](User_Inst_TurtleBot.md) for ROS Noetic.


* In the Ubuntu VM, install `python-xlib` (which is required by `mouse_to_joy.py`) via
```bash
sudo apt update && sudo apt install python-xlib
```
* Place the folder `unity_simulation_scene` (from [here](https://github.com/siemens/ros-sharp/tree/master/ROS%20Packages/ROS1/unity_simulation_scene1)) inside the `src` folder of your ROS workspace and rebuild your workspace.

* In the directory `unity_simulation_scene/scripts` make the file `mouse_to_joy.py` executable by running
```bash
chmod +x mouse_to_joy.py
```
</details>

<br>

**Next tutorial: [Gazebo Simulation Scene Setup](User_Inst_GazeboSimulationExample)**

----
© Siemens AG, 2017-2024

<!-- <style>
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