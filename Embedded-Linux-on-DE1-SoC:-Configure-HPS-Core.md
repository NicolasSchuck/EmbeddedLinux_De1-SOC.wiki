## Previous Page

[Embedded Linux on DE1 SoC](https://github.com/NicolasSchuck/EmbeddedLinux_De1-SOC/wiki/Embedded-Linux-on-DE1-SoC)

# Introduction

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

[[images/EmbeddedLinux/configureHPS/ConfigureHPS1.png]]

### Changes HPS 

**_FPGA Interfaces Tab:_**

* _FPGA-to-HPS interface width (unused)_
* _HPS-to-FPGA interface width (unused)_
* _Lightweight HPS-to-FPGA interface width (32 bit)_
* _uncheck Enable MPU standby and event signals_
* _remove portlist under FPGA-to-HPS SDRAM interface_
* _Enable FPGA-to-HPS Interrupts under Interrupts_

[[images/EmbeddedLinux/configureHPS/ConfigureHPS2.png]]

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

[[images/EmbeddedLinux/configureHPS/ConfigureHPS3.png]]

[[images/EmbeddedLinux/configureHPS/ConfigureHPS4.png]]

* _set GPIO09 button_
* _set GPIO35 button_
* _set GPIO40 button_
* _set GPIO48 button_
* _set GPIO53 button_
* _set GPIO54 button_
* _set GPIO61 button_

[[images/EmbeddedLinux/configureHPS/ConfigureHPS5.png]]

[[images/EmbeddedLinux/configureHPS/ConfigureHPS6.png]]

**_HPS Clocks Tab (Output Clocks):_**
* _uncheck use default MPU clock frequency_
* _set MPU clock to 800 MHz

**_SDRAM Tab (PHY Settings)_**

[[images/EmbeddedLinux/configureHPS/ConfigureHPS7.png]]


**_SDRAM Tab (Memory Parameters)_**

[[images/EmbeddedLinux/configureHPS/ConfigureHPS8.png]]

**_SDRAM Tab (Memory Timing)_**

[[images/EmbeddedLinux/configureHPS/ConfigureHPS9.png]]

**_SDRAM Tab (Board Settings)_**

[[images/EmbeddedLinux/configureHPS/ConfigureHPS10.png]]

[[images/EmbeddedLinux/configureHPS/ConfigureHPS11.png]]

### Adding Peripherals

**_Config hps_0:_**

* _Export hps_0.memory as hps_0_ddr_
* _Export hps_0.hps_io as hps_0_io
* _Export hps_0.h2f_reset as hps_0_h2f_reset_
* _connect clk_0.clk and hps_0.h2f_lw_axi_clock_

**_Config and Add sysid:_**

* _add sysid "Basic Functions -> Debug and Performance -> System ID Peripheral Intel FPGA IP"_
* _connect clk_0.clk and sysid.clk_
* _connect clk_0.clk_reset and sysid.reset_
* _connect hps_0.h2f_lw_axi_master and sysid.control_slave

**_Config and Add jtag_uart_0:_**

* _add jtag_uart_0 "Interface Protocols -> Serial -> JTAG UART Intel FPGA IP"_
* _connect clk_0.clk and jtag_uart_0.clk_
* _connect clk_0.clk_reset and jtag_uart_0.reset_
* _connect hps_0.h2f_lw_axi_master and jtag_uart_0.avalon_jtag_slave_
* _connect hps_0.f2h_irq0 and jtag_uart_0.irq_

_Assign memory map "System -> Assign Base Addresses"_

[[images/EmbeddedLinux/configureHPS/ConfigureHPS12.png]]

_Generate HDL-Code by Clicking Generate HDL Button_

[[images/EmbeddedLinux/configureHPS/ConfigureHPS13.png]]

_Click Generate -> after generation is finished, save .qsys file_

***

## Next Page

[Building Linux Kernel on SD-Card](https://github.com/NicolasSchuck/EmbeddedLinux_De1-SOC/wiki/Embedded-Linux-on-DE1-SoC:-Building-Linux-Kernel-on-SD-Card)