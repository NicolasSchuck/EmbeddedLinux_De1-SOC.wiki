## Previous Page

[Setting up Quartus](https://github.com/NicolasSchuck/EmbeddedLinux_De1-SOC/wiki/Setting-up-Quartus)

# Indroduction

Now we are going to setup our first Embedded Linux project. This page will be based on the previously mentioned [Document](http://oa.upm.es/45352/1/DE1-SoC_Embedded_Linux_Systems_1_9.pdf) [1] of Mariano Ruiz and Antonio Carpeño. The task is to update it and get it running on newer tool versions.

This is just a step by step manual to document my project. For more detailed information review [1].

# Setting Up

1. Download [UPM-ES-cyclonevbsp](https://github.com/sahandKashani/SoC-FPGA-Design-Guide.git) [2]
2. Downlaod [u-boot](https://github.com/u-boot/u-boot.git) [3]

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

_Copy "cyclonevbsp/soc_system_top.vhd" and "cyclonevbsp/pin_assignment_DE1_SoC.tcl" from [2] to your project folder_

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

# Configure HPS Core

***

## Assemble the Components

_Within Platform Designer Select Arria V/Cyclone V Hard Processor System and click "Add"_

[[images/EmbeddedLinux/ConfigureHPS/ConfigureHPS1.png]]

### Changes HPS 

**_FPGA Interfaces Tab:_**

* _FPGA-to-HPS interface width (unused)_
* _HPS-to-FPGA interface width (unused)_
* _Lightweight HPS-to-FPGA interface width (32 bit)_
* _uncheck Enable MPU standby and event signals_
* _remove portlist under FPGA-to-HPS SDRAM interface_
* _Enable FPGA-to-HPS Interrupts under Interrupts_

**_Peripheral Pins Tab:_**

* _set SPIM1 pin to "HPS I/O Set 0" under SPI Controllers_
* _set SPIM1 mode to "Single Slave Select" under SPI Controllers_
* _set EMAC1 pin to "HPS I/O Set 0" under Ethernet Media Access Controller_
* _set EMAC1 mode to "RGMII" under Ethernet Media Access Controller_
* _set SDIO pin to "HPS I/O Set 0" under SD/MMC Controller_
* _set SDIO mode to "4-bit Data" under SD/MMC Controller_
* _set UART0 pin to "HPS I/O Set 0" under UART Controller_
* _set UART0 mode to "No Flow Control" under UART Controller_
* _set QSPI pin to "HPS I/O Set 0" under Quad SPI Flash Contoller_
* _set QSPI mode to "1 SS" under Quad SPI Flash Controller_
* _set USB1 pin to "HPS I/O Set 0" under USB Controllers_
* _set USB1 PHY interface mode to "SDR with PHY clock output mode" under USB Controllers_
* _set I2C0 pin to "HPS I/O Set 0" under I2C Controllers_
* _set I2C0 mode to "I2C" under I2C Controllers_
* _set I2C1 pin to "HPS I/O Set 0" under I2C Controllers_
* _set I2C1 mode to "I2C" under I2C Controllers_

* _set GPIO09 button_
* _set GPIO35 button_
* _set GPIO40 button_
* _set GPIO48 button_
* _set GPIO53 button_
* _set GPIO54 button_
* _set GPIO61 button_

**_HPS Clocks Tab (Output Clocks):_**
* _uncheck use default MPU clock frequency_
* _set MPU clock to 800 MHz

**_SDRAM Tab (PHY Settings)_**
* _SDRAM Protocol "DDR3"
* _Memory clock frequency 400 MHz under Clocks_
* _PLL reference clock frequency: 25.0 MHz under Clocks_
* _Supply Voltage 1.5 V DDR3 under Advanced PHY Settings_







[[images/EmbeddedLinux/ConfigureHPS/ConfigureHPS2.png]]



## Next Page