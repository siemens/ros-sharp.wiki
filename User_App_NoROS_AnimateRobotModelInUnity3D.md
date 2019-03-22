# 3.3 Animate a Robot Model in [Unity](https://unity3d.com/)
**Note:** This tutorial assumes that you have completed tutorials:
* [1.1 Unity on Windows](User_Inst_Unity3DOnWindows)
* [3.1 Import URDF on Windows](User_App_NoROS_ImportURDFOnWindows)

You can move a joint of a URDF model with the following two scripts:
* [JoyAxisInputPasser](https://github.com/siemens/ros-sharp/blob/master/Unity3D/Assets/RosSharp/Scripts/RosBridgeClient/MessageHandling/JoyAxisInputPasser.cs): This script passes the value of a Unity Input Axis to a `JoyAxisWriter` class.
* [JoyAxisJointTransformWriter](https://github.com/siemens/ros-sharp/blob/master/Unity3D/Assets/RosSharp/Scripts/RosBridgeClient/MessageHandling/JoyAxisJointTransformWriter.cs): This class applies the value it receives via `Write(float value)` to move the Transform according to the degrees of freedom of the attached Joint.

Both scripts are located at the following path in your Unity Asset Folder: `RosSharp/Scripts/RosBridgeClient/MessageHandling`

In your Unity Scene containing the URDF model, now do the following:
* Drag & drop the script [JoyAxisJointTransformWriter](https://github.com/siemens/ros-sharp/blob/master/Unity3D/Assets/RosSharp/Scripts/RosBridgeClient/MessageHandling/JoyAxisJointTransformWriter.cs) to a GameObject containing a joint that you want to control and set a positive maximum velocity value.

* Drag & drop the script [JoyAxisInputPasser](https://github.com/siemens/ros-sharp/blob/master/Unity3D/Assets/RosSharp/Scripts/RosBridgeClient/MessageHandling/JoyAxisInputPasser.cs) to the same GameObject and specify the name of the Input Axis, with which you want to control the joint. You can use pre-defined axis names as `Horizontal` or `Vertical` or define your own Input Axes.

* Use `Edit` > `Project Settings` > `Input` to view and modify your Input Axes. See [Unity - Manual: Input](https://docs.unity3d.com/Manual/class-InputManager.html) for help.

![Input Manager](img/User_App_NoROS_AnimateRobotModelInUnity3D_InputManager.PNG)

![Moving Shadow Hand](img/User_App_NoROS_AnimateRobotModelInUnity3D_MovingShadowHand.png)

* As an alternative to [JoyAxisJointTransformWriter](https://github.com/siemens/ros-sharp/blob/master/Unity3D/Assets/RosSharp/Scripts/RosBridgeClient/MessageHandling/JoyAxisJointTransformWriter.cs) you can use [JoyAxisJointMotorWriter](https://github.com/siemens/ros-sharp/blob/master/Unity3D/Assets/RosSharp/Scripts/RosBridgeClient/MessageHandling/JoyAxisJointMotorWriter.cs) to control the joint motor speed instead of  moving the transform.

----
© Siemens AG, 2017-2019
Author: Martin Bischoff
(martin.bischoff@siemens.com)
