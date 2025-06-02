# 1.1  Configuring Unity

- Please see [platform support](https://github.com/siemens/ros-sharp/tree/master?tab=readme-ov-file#platform-support) and [external dependencies](https://github.com/siemens/ros-sharp/tree/master?tab=readme-ov-file#external-dependencies) before. 

- __Starting with version 2.1.1 of ROS#__, the .NET solution supports multi-framework targeting, including `.NET Standard 2.1` and `.NET (Core) 8.0`. Thus, it should work with the `.NET Standard 2.1` and `.NET Framework` *API Compatibility Level* in Unity settings, including the `IL2CPP` *scripting backend*. However, `IL2CPP` *scripting backend* support has only been tested to a limited extent on Windows. Full support for other platforms is not guaranteed.

- __For older ROS# versions__: Change scripting backend to __Mono__ and api compatibility level to __.NET Framework__ (.NET 4.x Equivalent for older versions), since it is required by RosBridgeClient. To do this:
    1. In the Unity menu, go to `Edit` > `Project Settings` > `Player`.
    2. In the Inspector pane, look under `Other Settings` > `Configuration`.
    3. Set `Scripting Backend` to `Mono`.
    4. Set `Api Compatibility Level` to `.NET Framework`.
   <img src="img/User_Inst_Unity3DOnWindows_UnityScriptConfig.png" alt="Unity Scripting Configuration" style="padding-top: 20px; padding-bottom: 20px; width: 80%; height: 80%;">

-  __Unity 6__ support has not yet been thoroughly tested. However, some community members were able to use ROS# with Unity 6. 

- __For Unity versions below 2022.3__, a very old version of the Newtonsoft.JSON package comes preinstalled, and it conflicts with ROS# because we already include a newer version of it. So you have to remove it but Unity may not allow. In this case, find it in the ``Packages`` folder (it's in the same directory with the `Assets` folder) in your file explorer and remove it manually.  


##### Next tutorial: [1.2 Installing Ubuntu on Virtual Machine](User_Inst_UbuntuOnOracleVM)

----
© Siemens AG, 2017-2025