## Previous Page

[Setting up Quartus](https://github.com/NicolasSchuck/EmbeddedLinux_De1-SOC/wiki/Setting-up-Quartus)

# Indroduction

Now we are going to setup our first Embedded Linux project. This page will be based on the previously mentioned [Document](http://oa.upm.es/45352/1/DE1-SoC_Embedded_Linux_Systems_1_9.pdf) of Mariano Ruiz and Antonio Carpeño. The task is to update it and get it running on newer tool versions.

# Setting Up

1. Download [UPM-ES-cyclonevbsp](https://github.com/sahandKashani/SoC-FPGA-Design-Guide.git) [1]
2. Downlaod [u-boot](https://github.com/u-boot/u-boot.git) [2]

# Create a new Quartus Project

***

## New Project

_"File -> New Project Wizard..." The Project Wizard will start_

[[images/EmbeddedLinux/newProject/newProject1.png]]

_After clicking Next select a project name and working directory_

[[images/EmbeddedLinux/newProject/newProject2.png]]

_Create an empty project_

[[images/EmbeddedLinux/newProject/newProject3.png]]

_Add no files_

[[images/EmbeddedLinux/newProject/newProject4.png]]

_Select the Cyclone V 5CSEMA5F31C6 FPGA_

[[images/EmbeddedLinux/newProject/newProject5.png]]

_Choose VHDL for your ModelSim simulation tool_

[[images/EmbeddedLinux/newProject/newProject6.png]]

_You will get this final page then click finish_

[[images/EmbeddedLinux/newProject/newProject7.png]]

***

# Prepareing for HPS setup

***

## Adjust Quartus Settings and add neccessary files

_Copy "cyclonevbsp/soc_system_top.vhd" and "cyclonevbsp/pin_assignment_DE1_SoC.tcl" from [1] to your project folder_

[[images/EmbeddedLinux/prepareHPS/prepareHPS3.png]]

_Run Tcl script with "Tools -> Tcl Scripts..." select pin_assignment_DE1_SoC.tcl and click run (this may take some time)_

[[images/EmbeddedLinux/prepareHPS/prepareHPS2.png]]

_After the script has finished you will get a confirmation._

[[images/EmbeddedLinux/prepareHPS/prepareHPS4.png]]

_Launch now the Platform Designer "Tools -> Platform Designer"_

[[images/EmbeddedLinux/prepareHPS/prepareHPS5.png]]

_Create a new system "File -> New System" then save it "File -> Save" under soc_system.qsys_

[[images/EmbeddedLinux/prepareHPS/prepareHPS6.png]]

***

## Next Page