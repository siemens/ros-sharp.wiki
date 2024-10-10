# 2.4 Unity Simulation Scene Example
Note: This tutorial assumes that you have completed tutorials:
* [Installation and Configuration](User_Inst_InstallationAndConfiguration)
* [Import a URDF from ROS](User_App_ROS_TransferURDFFromROS)

<details>
<summary class="button primary"><u><b>ROS2 Humble - R2D2</b></u></summary>
<br>

Follow along with our [tutorial video on YouTube](https://www.youtube.com/watch?v=VNZWPHR-ydQ) for the complete tutorial.

## Overview
This application of ROS# illustrates the communication between Unity and ROS in which the real time simulation takes place in Unity. The following figure illustrates the general schema of the application.

![General Picture](img/User_App_ROS_UnitySimulationExample_Blockdiagram_ROS2.png)<br />

The control signals are sent from [ROS](http://www.ros.org/) to [Unity](https://unity3d.com/). Consequently, the outcomes of [Unity](https://unity3d.com/) are captured by [ROS](http://www.ros.org/) to illustrate them using [rviz](http://wiki.ros.org/rviz) as an example.

* Messages to be subscribed by [Unity](https://unity3d.com/) using [ROS#](https://github.com/siemens/ros-sharp):
 * `/joy`

* Topics to be published by [Unity](https://unity3d.com/) using [ROS#](https://github.com/siemens/ros-sharp):
 * `/odom`
 * `/joint_states`
 * `/camera/compressed`

The movement of the mouse cursor in Ubuntu is used to control the R2D2 in [Unity](https://unity3d.com/). Therefore, the [ROS](http://www.ros.org/) node `mouse_to_joy2.py` maps the movement of the mouse cursor position in the respective window to messages of the type `sensor_msgs/joy`. These are sent to the `rosbridge_websocket` to be captured by [Unity](https://unity3d.com/).

In [Unity](https://unity3d.com/) the robot will move according to the captured movement of the mouse cursor and the topics `/odom`, `/joint_states` and `/camera/compressed` are published for further processing using [ROS#](https://github.com/siemens/ros-sharp).

## Preparation
### Setting up the Unity scene

* Use ``Unity Simulation Scene for ROS2`` importable sample from Unity Package Manager to start. Although covered in the [video](https://www.youtube.com/watch?v=VNZWPHR-ydQ), please note that meshes and textures of the robot are not included in this Unity project. Instead please import them yourself as described in [Transfer URDF From ROS](User_App_ROS_TransferURDFFromROS).


## Execution

* Run the following command in your terminal:
```bash
# ROS2 Humble
ros2 launch unity_simulation_scene2 unity_simulation_scene.launch.py
```
This will launch `rosbridge_websocket`, `file_server2` (see [File Server Package](Dev_FileServer.md)), `mouse_to_joy2`.

As soon as all [ROS](http://www.ros.org/) nodes are launched, the robot in [Unity](https://unity3d.com/) is ready to move.
* When the `Play` button is pressed and the mouse cursor in Ubuntu is moved the R2D2 will move in [Unity](https://unity3d.com/).

The topics `/odom`, `/joint_states` and `/camera/compressed` are published by [Unity](https://unity3d.com/) using [ROS#](https://github.com/siemens/ros-sharp) for further processing.
This and the whole process of preparation and execution is demonstrated in the video mentioned above.

</details>

<details>
<summary class="button primary"><u><b>ROS1 Noetic - TurtleBot2</b></u></summary>
<br>


## Overview
This application of ROS# illustrates the communication between Unity and ROS in which the real time simulation takes place in Unity. The following figure illustrates the general schema of the application.

![General Picture](img/User_App_ROS_UnitySimulationExample_Blockdiagram.png)<br />

The control signals are sent from [ROS](http://www.ros.org/) to [Unity](https://unity3d.com/). Consequently, the outcomes of [Unity](https://unity3d.com/) are captured by [ROS](http://www.ros.org/) to illustrate them using [rviz](http://wiki.ros.org/rviz) as an example.

* Messages to be subscribed by [Unity](https://unity3d.com/) using [ROS#](https://github.com/siemens/ros-sharp):
 * `/sensor_msgs/joy`

* Topics to be published by [Unity](https://unity3d.com/) using [ROS#](https://github.com/siemens/ros-sharp):
 * `/odom`
 * `/joint_states`
 * `/unity_image/compressed`

The movement of the mouse cursor in Ubuntu is used to control the TurtleBot in [Unity](https://unity3d.com/). Therefore, the [ROS](http://www.ros.org/) node `mouse_to_joy.py` maps the movement of the mouse cursor to messages of the type `sensor_msgs/joy`. These are sent to the `rosbridge_websocket` to be captured by [Unity](https://unity3d.com/).

In [Unity](https://unity3d.com/) the robot will move according to the captured movement of the mouse cursor in Ubuntu and the topics `/odom`, `/joint_states` and `/unity_image/compressed` are published for further processing using [ROS#](https://github.com/siemens/ros-sharp).

## Preparation
### Setting up the Unity scene

* Compose the Unity scene `UnitySimulationScene` by following [this video](https://youtu.be/sup2Tdxt1ko) for ROS1 Noetic.
* You can use ``Unity Simulation Scene`` example for reference. Please note that meshes and textures of the robot are not included in this Unity project. Instead please import them yourself as described in [Transfer URDF From ROS](User_App_ROS_TransferURDFFromROS).


## Execution

* Run the following command in your terminal:
```bash
# ROS1 Noetic
roslaunch unity_simulation_scene unity_simulation_scene.launch
```
This will launch `rosbridge_websocket`, `file_server` (see [File Server Package](Dev_FileServer.md)), `mouse_to_joy` and `rqt_graph`.

As soon as all [ROS](http://www.ros.org/) nodes are launched, the robot in [Unity](https://unity3d.com/) is ready to move.
* When the `Play` button is pressed and the mouse cursor in Ubuntu is moved the TurtleBot will move in [Unity](https://unity3d.com/).
* After clicking the refresh button in the `rqt_graph`, a network similar to the following figure appears: <br/>
![rqt_graph](img/User_App_ROS_UnitySimulationExample_RQTGraph.png)<br />
Above you can see that the topic`/joy` is published by the ROS node `mouse_to_joy` and sent to [Unity](https://unity3d.com/) using `rosbridge_websocket`. <br/>
![playbutton](img/User_App_ROS_UnitySimulationExample_Execution.PNG)

The topics `/odom`, `/joint_states` and `/unity_image/compressed` are published by [Unity](https://unity3d.com/) using [ROS#](https://github.com/siemens/ros-sharp) for further processing.
This and the whole process of preparation and execution is demonstrated in the [video](https://youtu.be/sup2Tdxt1ko) mentioned above.

</details>

##### Next tutorial: [Application examples without ROS communication](User_App_NoROS_ApplicationExamplesWithoutROSConnection)

----
© Siemens AG, 2017-2024