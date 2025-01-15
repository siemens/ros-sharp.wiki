# 2.5 Gazebo Simulation Scene Example
**Note:** This tutorial assumes that you have completed tutorials:
* [1 Installation and Configuration](User_Inst_InstallationAndConfiguration)
* [2.1 Import a URDF from ROS](User_App_ROS_TransferURDFFromROS)

<details>
<summary class="button primary"><u><b>ROS2 Humble - R2D2</b></u></summary>

## Overview

This tutorial aims to demonstrate the simulation of the R2D2 robot in Gazebo, with control and visualization capabilities provided by Unity. The tutorial is modular, consisting of three parts:

- **Part 1:** Streaming the R2D2 camera feed simulated in Gazebo to Unity.
- **Part 2:** Controlling the motion of R2D2 by publishing Joy data from Unity and subscribing to joint states and odometry.
- **Part 3:** Exploring alternative control methods in Unity using UI elements such as a touch screen joystick and slider.

The following diagram provides an overview of the communication flow between Unity and ROS/Gazebo.

![General Picture](https://raw.githubusercontent.com/wiki/siemens/ros-sharp/img/User_App_ROS_GazeboSimulationExample_Blockdiagram_ROS2.png)<br />


### Communication Overview
- **Messages to be sent by Unity using ROS#:**
	* /joy (introduced in Part 2)
	* /model/r2d2/joint/head_swivel/cmd_force (introduced in Part 3)

- **Topics to be subscribed by Unity using ROS#:**

	* /camera/compressed (introduced in Part 1)
	* /model/r2d2/odometry (introduced in Part 2)
	* /model/r2d2/joint_state (introduced in Part 2)

## Preparation
#### 1. Setting up the Workspace
* See [Gazebo Simulation Example Setup](User_Inst_GazeboSimulationExample)
#### 2. Setting up the Unity Scene
* Use Gazebo Simulation Scene for ROS2 importable sample from Unity Package Manager to start.
* Open the respective scene for each part and follow part-by-part to our [tutorial video on YouTube](https://www.youtube.com/watch?v=ZC9eY0alGDY).

* Although covered in the videos, please note that meshes and textures of the robot are not included in this Unity project. Instead please import them yourself as described in [Transfer URDF From ROS](User_App_ROS_TransferURDFFromROS).

## Execution

#### Part 1: Streaming R2D2 Camera Feed to Unity

```bash
ros2 launch gazebo_simulation_scene2 gazebo_simulation_scene_camera.launch.py
```

* You should only be able to see the camera stream in the Unity. Movement is not introduced yet. 

#### Part 2: Controlling R2D2 Motion and Subscribing to Joint States and Odometry
```bash
ros2 launch gazebo_simulation_scene2 gazebo_simulation_scene_diff_drive.launch.py
```

* You should be able to control R2D2 with your keyboard (or a game controller). `JoyAxisReader` scripts will provide the `JoyPublisher` with the axes to read. The published Joy data will be converted to diff_drive (with `joy_to_twist2.py`) for Gazebo to move the R2D2.

#### Alternative Control Methods Using Unity UI Elements
```bash
ros2 launch gazebo_simulation_scene2 gazebo_simulation_scene_complete_with_UI.launch.py
```

* Using the `IAxisReader` C# interface, a custom axis reader is written in this part. This allows users to create and use their own input methods instead of using the default Unity input manager. You should be able to control R2D2 using the on-screen joystick. Further in this part, utilizing the `gz-sim-apply-joint-force-system` Gazebo plugin in the [URDF file](User_Inst_R2D2), you can publish a simple Float64 message using the `PubHeadTorque` script and the slider to apply torque directly to the head joint. 

![playbutton](https://raw.githubusercontent.com/wiki/siemens/ros-sharp/img/User_App_ROS_GazeboSimulationExample_Execution_ROS2.png)


</details>




<details>
<summary class="button primary"><u><b>ROS1 Noetic - TurtleBot2</b></u></summary>

## Overview
This application of [ROS#](https://github.com/siemens/ros-sharp) illustrates the communication between [Unity](https://unity3d.com/) and [ROS](http://www.ros.org/) in which the real time simulation takes place in [Gazebo](http://gazebosim.org/) on the [ROS](http://www.ros.org/) side. The following figure illustrates the general schema of the application.

![General Picture](https://raw.githubusercontent.com/wiki/siemens/ros-sharp/img/User_App_ROS_GazeboSimulationExample_Blockdiagram.PNG)<br />


For simplicity, an existing [Gazebo](http://gazebosim.org/) simulation is used to simulate the [TurtleBot2](http://www.turtlebot.com/turtlebot2/) on the [ROS](http://www.ros.org/) side. The control signals are sent from [Unity](https://unity3d.com/) to [ROS](http://www.ros.org/). Furthermore, the outcomes of [ROS](http://www.ros.org/) are captured by [Unity](https://unity3d.com/) for illustrative purposes.  

* Messages to be sent by [Unity](https://unity3d.com/) using [ROS#](https://github.com/siemens/ros-sharp):
	* `/sensor_msgs/joy`

* Topics to be subscribed by [Unity](https://unity3d.com/) using [ROS#](https://github.com/siemens/ros-sharp):
	* `/odom`
	* `/joint_states`
	* `/camera/rgb/image_raw/compressed`

A joystick connected to [Unity](https://unity3d.com/) controls the [TurtleBot2](http://www.turtlebot.com/turtlebot2/). Messages of the type `/sensor_msgs/joy` are sent to the `rosbridge_websocket` to be captured by [ROS](http://www.ros.org/). The existing [Gazebo](http://gazebosim.org/) simulation for [TurtleBot2](http://www.turtlebot.com/turtlebot2/) requires messages of the type `/geometry_msgs/twist` on the [ROS](http://www.ros.org/) side. Therefore, the captured `/sensor_msgs/joy` messages are converted into `/geometry_msgs/twist` messages. This is accomplished by the [ROS](http://www.ros.org/) node `joy_to_twist`.

The [Gazebo](http://gazebosim.org/) simulation publishes the topics `/odom`, `/joint_states` and `/camera/rgb/image_raw/compressed`, which are captured by [Unity](https://unity3d.com/) using `rosbridge_websocket`. Finally, the captured messages are linked to the URDF model in [Unity](https://unity3d.com/).

## Preparation
### Setting up the [Unity](https://unity3d.com/) scene
* Compose the Unity scene `GazeboSimulationScene` by following [this video](https://youtu.be/KUZt7lkc0kM).
* You can use ``GazeboSimulationScene`` example for reference. Please note that meshes and textures of the robot are not included in this Unity project. Instead please import them yourself as described in [Transfer URDF From ROS](User_App_ROS_TransferURDFFromROS).

## Execution
* Make sure that you have completed tutorials [Install Gazebo](User_Inst_Gazebo), [Install TurtleBot2](User_Inst_TurtleBot2), and [Gazebo Simulation Example Setup](User_Inst_GazeboSimulationExample)
* Run the following command in your terminal:
```
$ roslaunch gazebo_simulation_scene gazebo_simulation_scene.launch
```
This will launch `rosbridge_websocket`, `file_server`, `joy_to_twist`, `rqt_graph` and a [Gazebo](http://gazebosim.org/) simulation of the [TurtleBot2](http://www.turtlebot.com/turtlebot2/) in the default `turtlebot_world`

As soon as all ROS nodes are launched, the robot in both simulations is ready to move.
* If desired, connect a game controller to Unity, in order to control the robot. Otherwise, use the arrow keys.
* When the `Play` button in pressed, the [ROS](http://www.ros.org/) terminal will show that a client has connected and subscribes to some topics:
```
[INFO] [1520503573.897354, 57.560000]: Client connected.  1 clients total.
[INFO] [1520503574.689767, 58.330000]: [Client 0] Subscribed to /camera/rgb/image_raw/compressed
[INFO] [1520503574.697262, 58.340000]: [Client 0] Subscribed to /joint_states
[INFO] [1520503574.736412, 58.380000]: [Client 0] Subscribed to /odom
```
* After clicking the refresh button in the `rqt_graph`, a network similar to the following figure appears:

	![rqt_graph](https://raw.githubusercontent.com/wiki/siemens/ros-sharp/img/User_App_ROS_GazeboSimulationExample_RQTGraph.PNG)

	Here you see that the topic`/sensor_msgs/joy` is published by [Unity](https://unity3d.com/), and the topics `/odom`, `/joint_states` and `/camera/rgb/image_raw/compressed` are subscribed by [Unity](https://unity3d.com/) using `rosbridge_websocket`.

* Pressing the controller buttons or the arrow keys will move the robot in [Gazebo](http://gazebosim.org/) and in [Unity](https://unity3d.com/). Furthermore, the camera image of the [TurtleBot2](http://www.turtlebot.com/turtlebot2/) in [Gazebo](http://gazebosim.org/) is projected onto a plane in [Unity](https://unity3d.com/) for illustrative purposes.
![playbutton](https://raw.githubusercontent.com/wiki/siemens/ros-sharp/img/User_App_ROS_GazeboSimulationExample_Execution.PNG)

The whole process of preparation and execution can be seen in [the video](https://youtu.be/KUZt7lkc0kM) mentioned above.

</details>


**Next tutorial: [Application examples without ROS communication](User_App_NoROS_ApplicationExamplesWithoutROSConnection) or [Fibonacci Action Client](User_App_Fibonacci_Action_Client)**

##### Next tutorial: [2.4 Unity Simulation Example](User_App_ROS_UnitySimulationExample)

----
© Siemens AG, 2017-2025
