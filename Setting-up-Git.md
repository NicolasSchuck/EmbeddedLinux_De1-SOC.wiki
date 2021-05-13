## Previous Page
[Setting up Ubuntu](https://github.com/NicolasSchuck/EmbeddedLinux_De1-SOC/wiki/Setting-up-Ubuntu)

# Introduction

This page will guide you to setup Git on your Ubuntu VM. I am using "SmartGit" as a GUI application. Of course you are able to use any other GUI which fits you best and is available for Linux.

# Setting up

1. Download [SmartGit](https://www.syntevo.com/smartgit/download/) as tar.gz

# Install Git and SmartGit

***

_first install git by opening your terminal with "CTRL + ALT + T" and use:_

`sudo apt-get update`

`sudo apt-get install git`

_install libcurl4 for SmartGit_

`sudo apt-get install libcurl4`

_extract your smartgit.tar.gz by right clicking and "extract to" and start Terminal in "smartgit/bin/" by right click and "open in Terminal"_

[[images/Ubuntu/settingUpGit/smartgit.png]]

_execute smartgit.sh in terminal_

`sh smartgit.sh`

_the installation should start_

[[images/Ubuntu/settingUpGit/smartgit3.png]]

_select your license and agreement_


[[images/Ubuntu/settingUpGit/smartgit4.png]]

_setting up user for commits_

[[images/Ubuntu/settingUpGit/smartgit5.png]]

_select SSH client_

[[images/Ubuntu/settingUpGit/smartgit6.png]]

_select your preferred presentation style_

[[images/Ubuntu/settingUpGit/smartgit7.png]]

_choose your privacy setup_

[[images/Ubuntu/settingUpGit/smartgit8.png]]

_add a menu item for more comftable access_

`sh add-menuitem.sh`

***

Now your Git application is ready to go.

## Next Page

[Setting up Quartus](https://github.com/NicolasSchuck/EmbeddedLinux_De1-SOC/wiki/Setting-up-Quartus)