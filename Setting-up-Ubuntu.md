## Previous Page
[Setting up your Oracle VirtualBox](https://github.com/NicolasSchuck/EmbeddedLinux_De1-SOC/wiki/Setting-up-your-Oracle-VM-VirtualBox)

# Introduction

This Page will guide you through the Installation process of your Ubuntu VM.

# Setting up

1. Download [Ubuntu.iso](https://ubuntu.com/download/desktop)
2. Install Ubuntu

***

## Setting up Ubuntu

_Start your Virtual Machine_

[[images/VirtualBox_setup/VirtualBox_12.jpg]]

_Select Ubuntu.iso_

[[images/VirtualBox_setup/VirtualBox_20.png]]

_Select your Language and Install Ubuntu_

[[images/Ubuntu/ubuntu1.png]]

_Select your Keyboard Layout_

[[images/Ubuntu/ubuntu2.png]]

_Adjust your installation settings (also tick the box "Download updates while installing Ubuntu")_

[[images/Ubuntu/ubuntu3.png]]

_Erase disk and install Ubuntu_

[[images/Ubuntu/ubuntu4.png]]

_Continue_

[[images/Ubuntu/ubuntu5.png]]

_Set your Timezone_

[[images/Ubuntu/ubuntu6.png]]

_Set up your User Account_

[[images/Ubuntu/ubuntu7.png]]

_Restart after the installation is finished_

[[images/Ubuntu/ubuntu8.png]]

_Choose your introduction settings_

[[images/Ubuntu/ubuntu9.png]]

***

## Possible Network issues

If you have no internet access with your VM this is a possible workaround to fix this issue.

***

_Open your "Network and Sharing Center_

[[images/Ubuntu/network_issues/network2.png]]

_Click on Change Adapter Options_

[[images/Ubuntu/network_issues/network3.png]]

_Select your regular Network and VirtualBox Network and activate a Network Bridge via right click_

[[images/Ubuntu/network_issues/network4.png]]

_You should restart your PC now_

***

# Install VirtualBox Guest Additions

For working more comftable with your Ubuntu System you should install the Guest Additions. These provide for example a user defined display resolution and a direct data exchange via drag and drop or shared folders.

***

## Setting up Guest Additions

_First install the gcc make perl packages by opening the terminal with "CTRL + ALT + T" and use:_

`sudo apt-get update`

`sudo apt-get install build-essential gcc make perl dkms`

_Select on your running VM: Devices -> CD/DVD Devices and mount your VB_GuestAdditions.iso_

[[images/Ubuntu/guestadditions/guestadditions1.png]]

_The autorun window should pop up -> select run_

[[images/Ubuntu/guestadditions/guestadditions2.png]]

_Restart your system after the Process has finished_

***

# Comfort functions

***

## setting up drag and drop, shared folder and shared clipboard

_drag and drop: on running VM -> devices -> drag and drop -> bidirectional_

_shared clipboard: on running VM -> devices -> shared clipboard -> bidirectional_

_shared folder: on running VM -> devices -> shared folder -> shared folder..._

[[images/Ubuntu/sharedFolder/shared1.png]]

_choose path of the host system and select folder name for the VM_

_To get access with your user, you need to add your user to the vboxsf group, which has access to your shared folder_

`sudo usermod -aG vboxsf here_username`

**Restart your system to access your new functions.**

***

## Next Page

[Setting up Git](https://github.com/NicolasSchuck/EmbeddedLinux_De1-SOC/wiki/Setting-up-Git)