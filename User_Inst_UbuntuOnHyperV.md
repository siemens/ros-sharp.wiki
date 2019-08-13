# Creating an Ubuntu Virtual Machine in HyperV (Windows 10)

Last updated using Ubuntu 18.04.2 (amd64)

## 0. Pre-requisites

To check if your machine supports Hyper-V, fire up the Command Prompt (`cmd.exe`) and enter `systeminfo.exe`

At the end of the output, you will see an entry named `Hyper-V Requirements`.

If all you see are `No`, you need to enable hardware virtualization in BIOS. Otherwise, proceed

## 1. Enable Hyper-V

Open `Windows Features` (you can search for it in search box), check Hyper-V.

Click `OK` and wait for reboot

## 2. Get Ubuntu Image

You can find and download your favorite ubuntu release [here](http://releases.ubuntu.com/)

## 3. Create Virtual Machine

Open `Hyper-V Manager` (you can search for it in search box).

In `Action` menu, select `New -> Virtual Machine...`

![hyperv1](img/User_Inst_HyperV1.PNG)

Then, follow the wizard to create a virtual machine:

![hyperv2](img/User_Inst_HyperV2.PNG)

Very discriptive name

![hyperv3](img/User_Inst_HyperV3.PNG)

Use generation 1

![hyperv4](img/User_Inst_HyperV4.PNG)

2GB should be sufficient. Customize based on need and available system resources

![hyperv5](img/User_Inst_HyperV5.PNG)

We will [configure network connection later](#5-but-i-cant-apt-get)

![hyperv6](img/User_Inst_HyperV6.PNG)

16GB should be sufficient for a guest OS. Customize based on need and available system resources

![hyperv7](img/User_Inst_HyperV7.PNG)

We will use the Ubuntu image you downloaded earlier to install OS

![hyperv8](img/User_Inst_HyperV8.PNG)

Looks right

![hyperv9](img/User_Inst_HyperV9.PNG)

Voilà!

![hyperv10](img/User_Inst_HyperV10.PNG)


## 4. First Boot

Double click on your newly created virtual machine.

Click `start` in the new window to fire it up, and you shall be welcomed by Ubuntu:

![hyperv11](img/User_Inst_HyperV11.PNG)

Select install and follow the guide

![ubuntu1](img/User_Inst_Ubuntu_HyperV1.PNG)

Whatever keyboard you use...

![ubuntu2](img/User_Inst_Ubuntu_HyperV2.PNG)

Basic or *FULL DELUXE VERSION* ?

![ubuntu3](img/User_Inst_Ubuntu_HyperV3.PNG)

And yes we are going to erase disk for re-formatting. We are in a new virtual realm so there is nothing to wipe really.

![ubuntu4](img/User_Inst_Ubuntu_HyperV4.PNG)

Continue

![ubuntu5](img/User_Inst_Ubuntu_HyperV5.PNG)

Where am I?

![ubuntu6](img/User_Inst_Ubuntu_HyperV6.PNG)

Who am I?

![ubuntu7](img/User_Inst_Ubuntu_HyperV7.PNG)

Almost there, just restart

![ubuntu8](img/User_Inst_Ubuntu_HyperV8.PNG)

**NOTE: If virtual machine is stuck on prompt to remove disk and reboot, just `Turn Off...` the virtual machine in Hyper-V manager and start it again**

*YAY!* **✧◝(⁰▿⁰)◜✧**

![ubuntu9](img/User_Inst_Ubuntu_HyperV9.PNG)

## 5. But I can't `apt-get`

Remember that we didn't configure network connection right? We will do that now

First, shut down the virtual machine and go to `Hyper-V Manager` and in `Action` menu select `Virtual Switch Manager...`

Create a new **Internal** virtual switch. This allows us to connect to the virtual machine from hosting machine, using stuff like `ssh`

![switch1](img/User_Inst_HyperV_Switch1.PNG)

![switch2](img/User_Inst_HyperV_Switch2.PNG)

***But, but, I want connect to the Internet!***

To connect our virtual machine to the internet, open `Network and Sharing Center` in `Control Panel`

Select an active internet connection and click `Properties`:

In the `Sharing` tab, `Allow other network users to connect through this computer's network connection` and select `vEthernet (Internal)` in `Home networking connection`

![switch3](img/User_Inst_HyperV_Switch3.PNG)

In `Hyper-V Manager`, select your virtual machine and in `Action` menu, select `Settings...`

In `Network Adaptor`, select the internal network switch you created earlier.

![switch4](img/User_Inst_HyperV_Switch4.PNG)

This should get you online. Enjoy!

----
© Siemens AG, 2019
Author: Sifan Ye (sifan.ye@siemens.com)
