# 3.1 Import a URDF on Windows
**Note:** This tutorial assumes that you have completed tutorials:
* [Configuring Unity](User_Inst_Unity3DOnWindows)
* [R2D2 Setup](User_Inst_R2D2)

## Copy the Model Data into the Unity Asset Folder

#### General Approach
1. Copy the `.urdf` file into an arbitrary Asset subfolder, that is, `Assets/Urdf/<package_name>/<urdf_name>.urdf`.
2. Copy all resources (mesh and texture files) into the same subfolder, keeping the original folder structure of the ROS package. At the bottom left you can see the R2D2 URDF file. We can see that it is looking for the mesh file in `package://urdf_tutorial/meshes/1_finger.dae`. Obviously this is in the ROS installation folder, but we need to mimic that. Below, on the right, you can see the Unity folder structure. The mesh location is `Assets/Urdf/urdf_tutortial/urdf_tutortial/meshes/1_finger.dae`, as if we treated the `pacakge://` part of the original path as `Assets/Urdf/urdf_tutortial/`. Similarly, all robot resources should be placed like this. 

<div style="display: ; justify-content: space-between;">
  <img src="img/User_App_NoROS_ImportURDFOnWindows_FolderStructure_URDF.png" style="width: 48%;" />
  <img src="img/User_App_NoROS_ImportURDFOnWindows_FolderStructure_Unity.png" style="width: 48%;" />
</div>

3. In Unity, find the `.urdf` file in the Project window pane. Right click the file and select `Import Robot from URDF` in the context menu. (*Alternative method:* in Unity's menu bar, click `GameObject` > `3D Object` > `URDF Model (import)` and select the `.urdf` file.)

#### R2D2 Example
0. You can follow this [video](https://www.youtube.com/watch?v=7SQBfz28PPU)'s first part for this example.
1. Copy the `/opt/ros/humble/share/urdf_tutorial/urdf/07-physics.urdf` (from Ubuntu) to:
```sh
/Assets/Urdf/urdf_tutorial/07-physics.urdf
```
> If you are using WSL, you can directly access your Windows files and copy within terminal. Your files should be located in `/mnt/c/Users/<user_name>/<unity_project_name>/Assets`. See Ubuntu copy command: [cp](https://manpages.ubuntu.com/manpages/focal/man1/cp.1.html)
2. Copy the `.dae` mesh geometry files from `/opt/ros/humble/share/urdf_tutorial/meshes` to:
```sh
/Assets/Urdf/urdf_tutortial/urdf_tutortial/meshes
```
3. In Unity click `GameObject` > `3D Object` > `URDF Model` and select `07-physics.urdf`.

Here is an illustration of the resulting R2D2 GameObject which is directly imported into the scene.

![Imported R2D2 in Unity](https://raw.githubusercontent.com/wiki/siemens/ros-sharp/img/User_App_NoROS_ImportURDFOnWindows_R2D2.png)

##### Next tutorial: [3.2 Create, Modify and Export a URDF model](User_App_NoROS_ExportURDFOnWindows)

----
© Siemens AG, 2017-2026
