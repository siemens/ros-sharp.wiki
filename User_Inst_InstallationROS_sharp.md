# 1.4 Installing ROS# for Unity

## 1. Installing ROS#

ROS# can be used with Unity by installing the package __or__ with any compatible .NET project by integrating the libraries (RosBridgeClient, MessageGeneration, Urdf) (please see [platform support](https://github.com/siemens/ros-sharp/tree/master?tab=readme-ov-file#platform-support) and [external dependencies](https://github.com/siemens/ros-sharp/tree/master?tab=readme-ov-file#external-dependencies)). For both Unity and .NET integration, ROS# can be installed with three options.

> You don't need to install ROS# for both Unity and Visual Studio. This page is for Unity installation/configuration. Please head to [Installing and Configuring ROS# for .NET](User_Inst_InstallationROS_sharp_DotNET.md) if you want to work with Visual Studio. 

#### 1. Unity Package Manager (Recommended) ####

1. Open Unity Package Manager.
2. Click the "Add package from git URL" option at the top left corner.
3. Paste the following URL: https://github.com/siemens/ros-sharp.git?path=/com.siemens.ros-sharp
    <img src="img\User_Inst_InstallationROS_sharp_From_GitCombined.png" alt="ROS# Package Install from Git" style="padding-top: 10px; padding-bottom: 5px; width: 100%; height: 100%;">

        > This method allows you to access the latest updates more quickly.

#### 2. Unity Asset Store ####

1. Add the package to your assets from the [Unity Asset Store](https://assetstore.unity.com/packages/tools/physics/ros-107085).
2. Open Unity Package Manager, find ROS#, and download.

#### 3. Manual Installation from Releases (Offline) ####

1. Download the desired release from the [releases](link-to-releases) section.
2. Open Unity Package Manager.
3. Click the "Add package from disk" option at the top left corner.
4. Select `com.siemens.ros-sharp/package.json` from the downloaded release (only for ROS# versions > 2.0.0).
    <img src="img\User_Inst_InstallationROS_sharp_From_Disk.png" alt="ROS# Package Install from Disk" style="padding-top: 20px; padding-bottom: 20px; width: 50%; height: 50%;">

#### 4. After Installing ROS#

- Now [RosBridgeClient](https://github.com/siemens/ros-sharp/tree/master/RosBridgeClient), [UrdfImporter](https://github.com/siemens/ros-sharp/tree/master/Libraries/Urdf), and [Message Generator](https://github.com/siemens/ros-sharp/tree/master/Libraries/MessageGenerator) are included in your Unity project. Once the plugins have been loaded, the following new menu items will show up:
    * `ROSBridgeClient` > `Generate Messages` \ `Transfer URDF to ROS` \ `Transfer URDF from ROS` 
     <img src="img/User_Inst_Unity3DOnWindows_RosBridgeClient.png" alt="ROSbridge in Unity"     style="padding-top: 20px; padding-bottom: 20px; width: 60%; height: 60%;">


    * `GameObject` > `3D Object` > `URDF Model (import)` \ `URDF Model (new)`
      <img src="img/User_Inst_Unity3DOnWindows_AddURDFModel.png" alt="URDF# in Unity" style="padding-top:   20px; padding-bottom: 20px; width: 60%; height: 60%;">

- In addition, you can now access sample tutorials directly from the `Package Manager`. With the new Unity package system, samples do not come pre-installed, but you can choose which one to download and import with a single button. Once clicked, it will be automatically imported into your `assets` folder.
<img src="img/User_Inst_InstallationROS_sharp_samples.png" alt="ROSbridge in Unity" style="padding-top: 20px; padding-bottom: 20px; width: 60%; height: 60%;">

**Next tutorial: [Unity Simulation Scene Setup](User_Inst_UnitySimulationExample)**

###  Further Info ###
* [External Dependencies](https://github.com/siemens/ros-sharp/wiki/Dev_ExternalDependencies)
----
© Siemens AG, 2017-2024