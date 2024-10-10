# 3.3 Animate a Robot Model in Unity
**Note:** This tutorial assumes that you have completed tutorials:
* [Configuring Unity](User_Inst_Unity3DOnWindows)
* [Import URDF on Windows](User_App_NoROS_ImportURDFOnWindows)

You can move a joint of a URDF model with the following two scripts:
* [JoyAxisInputPasser](https://github.com/siemens/ros-sharp/blob/a0c8d47bf92a3aa1a8bb2605f7ef9d39d2ac30ea/com.siemens.ros-sharp/Runtime/RosBridgeClient/MessageHandling/JoyAxisInputPasser.cs#L21): This script passes the value of a Unity Input Axis to a `JoyAxisWriter` class.
* [JoyAxisJointTransformWriter](https://github.com/siemens/ros-sharp/blob/a0c8d47bf92a3aa1a8bb2605f7ef9d39d2ac30ea/com.siemens.ros-sharp/Runtime/RosBridgeClient/MessageHandling/JoyAxisJointTransformWriter.cs#L23): This class applies the value it receives via `Write(float value)` to move the Transform according to the degrees of freedom of the attached Joint.

Both scripts are located at the following path in your Unity Package: `com.siemens.ros-sharp/Runtime/RosBridgeClient/MessageHandling`

In your Unity Scene containing the URDF model, now do the following:

0. You can follow this [video](https://www.youtube.com/watch?v=7SQBfz28PPU)'s second part for this example.
1. Add the script [JoyAxisJointTransformWriter](https://github.com/siemens/ros-sharp/blob/master/com.siemens.ros-sharp/Runtime/RosBridgeClient/MessageHandling/JoyAxisJointTransformWriter.cs) to a GameObject containing a joint that you want to control and set a positive maximum velocity value.

2. Add the script [JoyAxisInputPasser](https://github.com/siemens/ros-sharp/blob/master/com.siemens.ros-sharp/Runtime/RosBridgeClient/MessageHandling/JoyAxisInputPasser.cs) to the same GameObject and specify the name of the Input Axis, with which you want to control the joint. You can use pre-defined axis names as `Horizontal` or `Vertical` or define your own Input Axes.

3. Use `Edit` > `Project Settings` > `Input` to view and modify your Input Axes. See [Unity - Manual: Input](https://docs.unity3d.com/Manual/class-InputManager.html) for help.

![Input Manager](img/User_App_NoROS_AnimateRobotModelInUnity3D_InputManager.PNG)

* As an alternative to [JoyAxisJointTransformWriter](https://github.com/siemens/ros-sharp/blob/master/com.siemens.ros-sharp/Runtime/RosBridgeClient/MessageHandling/JoyAxisJointTransformWriter.cs) you can use [JoyAxisJointMotorWriter](https://github.com/siemens/ros-sharp/blob/master/com.siemens.ros-sharp/Runtime/RosBridgeClient/MessageHandling/JoyAxisJointMotorWriter.cs) to control the joint motor speed instead of  moving the transform.

----
© Siemens AG, 2017-2024
