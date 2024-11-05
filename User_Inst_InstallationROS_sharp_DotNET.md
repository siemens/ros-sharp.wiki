# 1.5 Installing and Configuring ROS# for .NET

## 1. Installing ROS#

In addition to Unity, ROS# can be used solely with any compatible .NET project by integrating the libraries (RosBridgeClient, MessageGeneration, Urdf) (please see [platform support](https://github.com/siemens/ros-sharp/tree/master?tab=readme-ov-file#platform-support) and [external dependencies](https://github.com/siemens/ros-sharp/tree/master?tab=readme-ov-file#external-dependencies)). ROS# can be installed with three options for .NET integration. 

> You don't need to install ROS# for both Unity and Visual Studio. This page is for Visual Studio installation/configuration. Please head to [Installing and Configuring ROS# for Unity](User_Inst_InstallationROS_sharp) if you want to work with Unity Engine. 


1. #### NuGet Gallery Installation (Recommended) ####

    1. Head to the [NuGet](https://www.nuget.org/packages?q=Siemens.RosSharp&frameworks=net&includeComputedFrameworks=true&frameworkFilterMode=all&prerel=true&sortby=relevance) page.
    2. Install the required packages individually from NuGet.

2. #### Cloning the Repository ####

    1. Clone this repository to your local machine.
    2. Integrate the necessary libraries into your .NET project.

3. #### Manual Installation from Releases (Offline) ####

    1. Download the desired version from the [releases](https://github.com/siemens/ros-sharp/tree/master?tab=readme-ov-file#releases) section.
        > Depending on the version, procedure and dependencies might change.
    2. Integrate (copy-paste) the libraries into your .NET project as needed.

> __Note:__ Depending on your Visual Studio configuration, necessary dependencies might not be loaded properly. Please follow their specific versions from [External Dependencies](https://github.com/siemens/ros-sharp/wiki/Dev_ExternalDependencies).

## 2. Setting Up ROS# and Getting Started 

0. Assuming you have followed the [ROS on Ubuntu](User_Inst_ROSOnUbuntu) tutorial and you know how to learn your local IP. Also, make sure [external dependencies](https://github.com/siemens/ros-sharp/tree/master?tab=readme-ov-file#external-dependencies) are satisfied and you're working on a [supported platform](https://github.com/siemens/ros-sharp/tree/master?tab=readme-ov-file#external-dependencies).
1. Refer to the [RosSocketConsoleExample](https://github.com/siemens/ros-sharp/blob/8330f5b433da22fff028dd1f355233b2f3e008e7/Libraries/RosBridgeClientTest/RosSocketConsoleExample.cs) to see how a RosSocket can be initialized within a C# script.


**Next tutorials**
- **Highly advised: [2. Unity Application Examples with ROS Communication](User_App_ROS_ApplicationExamplesWithROSConnection)**
- **Or see directly: [4. .NET Implementation Examples](User_App_DotNet_Imp_Example)**

###  Further Info 
* [External Dependencies](Dev_ExternalDependencies)
* [Platform Support](https://github.com/siemens/ros-sharp/tree/master?tab=readme-ov-file#platform-support)
----
© Siemens AG, 2017-2024