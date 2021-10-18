## Previous Page

[Setting up Git](https://github.com/NicolasSchuck/EmbeddedLinux_De1-SOC/wiki/Setting-up-Git)

# Introduction

Now we are going to Setup our development envirionment, which we are going to need to implement our embedded Linux system.

**DISCLAIMER: ** I did run into problems using SoC EDS Development Suite 20.1 and Quartus Prime Lite Edition 20.1. I would recomend using version 18.1 for both tools. The installation process is basically the same so I kept the 20.1 Screenshots.

# Setting up

1. Download [QuartusPrimeLite](https://fpgasoftware.intel.com/?edition=lite&platform=linux) with your VM
2. Download [SoC EDS Development Suite](https://fpgasoftware.intel.com/soceds/20.1/?edition=standard&download_manager=direct&platform=linux) with your VM

# Install Quartus

***

_First install the libcanberra-gtk-module_

`sudo apt install libcanberra-gtk-module libcanberra-gtk3-module`

_Extract Quartus-lite via right click menu_

[[images/Ubuntu/settingUpQuartus/quartus1.png]]

_Execute the quartus setup within the quartus_lite folder_

`sh setup.sh`

_The Setup should start_

[[images/Ubuntu/settingUpQuartus/quartus4.png]]

_Accept the license agreement_

[[images/Ubuntu/settingUpQuartus/quartus5.png]]

_Select your installation directory_

[[images/Ubuntu/settingUpQuartus/quartus6.png]]

_Select your needed componens of Quartus_

[[images/Ubuntu/settingUpQuartus/quartus7.png]]

_Click Next to start the installation_

[[images/Ubuntu/settingUpQuartus/quartus8.png]]

_Let the setup create a desktop icon and start Quartus_

[[images/Ubuntu/settingUpQuartus/quartus9.png]]

_Right click desktop icon -> choose "allow launching"_

***

# Install SoC EDS Development Suite

_Close Quartus and double click the SoCEDSSetup.run file_
_Click through the installation as in the Quartus setup_

***

Now we are ready to start our first project.

## Quartus 18

### Ubuntu 18

Download the package and install it. -> needed to run quartus.

link: security.ubuntu.com/ubuntu/pool/main/libp/libpng/libpng12-0_1.2.54-1ubuntu1.1_amd64.deb

```
sudo dpkg -i libpng12-0_1.2.54-1ubuntu1.1_amd64.deb
```

### Ubuntu 20

```
sudo add-apt-repository ppa:linuxuprising/libpng12
sudo apt update
sudo apt install libpng12-0
```

## Next Page

[Embedded Linux on DE1-SoC](https://github.com/NicolasSchuck/EmbeddedLinux_De1-SOC/wiki/Embedded-Linux-on-DE1-SoC)