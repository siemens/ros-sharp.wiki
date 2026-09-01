# 1.2 Ubuntu on Virtual Machine

If you already have Ubuntu (virtual or not) [compatible](http://docs.ros.org/) with your ROS distribution, feel free to skip this tutorial. There are many ways to install Ubuntu VM on a Windows PC, here are some: 

### 1. Windows Subsystem for Linux: WSL (Recommended) ###
- Finally with the UI support, WSL is the most powerful, easy to install, and convenient option in this list. We cannot recommend more. Please follow [Microsoft's official instructions](https://learn.microsoft.com/en-us/windows/wsl/install). Don't forget to install Ubuntu 22 for ROS2 Humble, and Ubuntu 20 for ROS Noetic. 
  <img src="img\User_Inst_UbuntuOnVM_WSL.png" alt="Unity Scripting Configuration" style="padding-top: 20px; padding-bottom: 0px; width: 80%; height: 80%;">

### 2. [Docker](https://www.docker.com/) ###
- You can use ROS on a Ubuntu Docker container with additional benefits, but there is a small learning curve. We recommend WSL if you have time constraints. On Windows, Docker also uses the WSL or Hyper-V backend for Linux containers. Each backend has its own advantages and disadvantages, but we recommend the WSL backend. First, follow the official [Docker Installation Guide](https://docs.docker.com/desktop/install/windows-install/) for Windows.
- After installing Docker, please follow this highly practical ROS & Docker [video series](https://www.youtube.com/watch?v=SAMPOK_lazw&list=PLunhqkrRNRhaqt0UfFxxC_oj7jscss2qe&index=2) by [@joshnewans](https://github.com/joshnewans). 
- In a nutshell, with Docker, you can _pull_ and run a pre-installed ROS (humble) container as follows:
  ```bash
  docker image pull ros:humble
  docker run -it ros:humble
  ```

> You can also use VS Code's new _Dev Container_ feature. Basically, it allows you to open a ROS Docker container with a single click without leaving your VS Code window. However, if you are new to ROS and/or Linux, I don't recommend it. 

### 3. [Oracle VM VirtualBox](https://www.virtualbox.org/) ###

For Windows 10 users, Ubuntu VM can also be set up in Hyper-V. Please see 3. header.

1. Follow [this tutorial](https://brb.nci.nih.gov/seqtools/installUbuntu.html) to download Oracle VM VirtualBox and create a new VM.
2. Setting up the Network: In Oracle VirtualBox, make sure the Ubuntu VM is powered off. Then open the settings for the Ubuntu VM. In the Network tab, add two new network adapters:
   1. Host-only Adapter<br />
    ![Host-only Adapter](img/User_Inst_UbuntuOnOracleVM_HostOnlyAdapter.PNG)<br />
   
   2. Network Bridge<br />
    ![Bridged Adapter](img/User_Inst_UbuntuOnOracleVM_BridgedAdapter.PNG)<br />


    - In both set the Promiscuous mode to `allow VMs` and set the `Cable Connected` tag. 
    - In Ubuntu type `$ ifconfig` to check the network configuration and to verify your Ethernet connection to the Windows OS.
    - The IP address (`enp0s8`) of the Ubuntu system will be used by [`rosbridge_suite`](http://wiki.ros.org/rosbridge_suite?distro=kinetic) and [RosBridgeClient](https://github.com/siemens/ros-sharp/tree/master/RosBridgeClient) as mentioned later in [tutorial 2.1](User_App_ROS_TransferURDFFromROS) tutorial.

    - These settings are needed so that the [RosBridgeClient](https://github.com/siemens/ros-sharp/tree/master/RosBridgeClient) running in Windows, and the [ROSBridge Server](http://wiki.ros.org/rosbridge_server?distro=kinetic) running on Ubuntu can communicate.

### 4. Hyper-V

Hyper-V offers native integration with Windows and efficient resource management for multiple OSs, but it's limited to Windows environments. VirtualBox provides cross-platform virtualization with flexibility, but it may have performance overhead compared to Hyper-V and lacks some advanced features for enterprise use cases.

0. Pre-requisites

   - To check if your machine supports Hyper-V, fire up the Command Prompt (`cmd.exe`) and enter `systeminfo.exe`

   - At the end of the output, you will see an entry named `Hyper-V Requirements`.
   - If all you see are `No`, you need to enable hardware virtualization in BIOS. Otherwise, proceed

1. Enable Hyper-V

   - Open `Windows Features` (you can search for it in search box), check Hyper-V.

   - Click `OK` and wait for reboot.

2. Get Ubuntu image

   - You can find and download your compatible Ubuntu release from [here](http://releases.ubuntu.com/).

3. Create Virtual Machine by following this (or any) YouTube [tutorial](https://www.youtube.com/watch?v=XqwQ71gdllM).



##### Next tutorial: [ROS on Ubuntu](User_Inst_ROSOnUbuntu)
----
© Siemens AG, 2017-2026
