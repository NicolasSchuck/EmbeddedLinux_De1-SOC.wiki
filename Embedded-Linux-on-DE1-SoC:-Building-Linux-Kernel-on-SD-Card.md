## Previous Page

[Configure HPS Core](https://github.com/NicolasSchuck/EmbeddedLinux_De1-SOC/wiki/Embedded-Linux-on-DE1-SoC%3A-Configure-HPS-Core)

# Introduction

Now we are going to setup our first Embedded Linux project. This page will be based on the previously mentioned [Document](http://oa.upm.es/45352/1/DE1-SoC_Embedded_Linux_Systems_1_9.pdf) [1] of Mariano Ruiz and Antonio Carpeño. The task is to update it and get it running on newer tool versions.

This is just a step by step manual to document my project. For more detailed information review [1].

***

## Adding Files to Project

* _add soc_system.qip to project "Project -> Add/remove Files in Project..."_
* _add soc_system.top.vhd to project "Project -> Add/remove Files in Project..."_
* _"apply" and quit with "OK"_
* _set soc_system_top.vhd as top level via right click_

[[images/EmbeddedLinux/instantiateSystem/instantiateSystem1.png]]

* _copy the component declaration generated in "./DE1_SoC/DE1_SoC.cmp" to your top level "./DE1_SoC_top.vhd" in the declarative zone of your achitecture_
* _remove “hps_p_h2f_reset_reset_n” for now_

## Verify Design

* _Execute "Analysis and Synthesis" (CTRL + K) to verify your design up to now (this may take some minutes)_
* _run hps_sdram_p0_pin_assignments.tcl "Tools -> Tcl Scrips..." under folder "submodules"_

[[images/EmbeddedLinux/instantiateSystem/instantiateSystem2.png]]

## Compile Design

* _compile the Design "Start Compilation" (CTRL + L) (get a coffe... this will take some time - 10 to 20 minutes depending on your system)_

## Convert .sof to .rbf via SoC EDS Command Shell

_open terminal in "intelFPGA/20.1/embedded"_

`./embedded_command_shell.sh`

`cd ~/pathOfYourOutputFolder`

`quartus_cpf -c -o bitstream_compression=on nameOfSof.sof nameOfRbf.rbf`

***

## Generate Preloader

* _Install needed Packages_

```
sudo apt-get install gawk wget git-core diffstat unzip texinfo \
gcc-multilib  build-essential chrpath socat cpio python python3 \
python3-pip python3-pexpect  xz-utils debianutils iputils-ping \
python3-git python3-jinja2 libegl1-mesa libsdl1.2-dev pylint3 xterm \
libncurses-dev gawk flex bison openssl libssl-dev
```

* _Execute "embedded_command_shell.sh"_

```
cd ~/intelFPGA/18.1/embedded
./embedded_command_shell.sh 
cd ~/ProjectLocation/
```

* _Run the BSP Editor_

```
bsp-editor
```

[[images/EmbeddedLinux/instantiateSystem/bsp_editor1.png]]

* _Click "File->New HPS BSP..."_

[[images/EmbeddedLinux/instantiateSystem/bsp_editor2.png]]

* _Select "hps_isw_handoff/DE1_SoC_hps_0" as Preloader settings directory, click "OK" then "Generate"_

* _Build the preloader image_

```
cd software/spl_bsp
make
```

* _Generate .rbf_

```
cd ./ProjectLocation/output_files
quartus_cpf -c -o bitstream_compression=on DE1-SoC.sof DE1_SoC.rbf
```

* _Generate device tree_

```
cd ./ProjectLocation/
sopc2dts --input DE1_SoC.sopcinfo --output DE1_SOC.dtb --type dtb --board soc_system_board_info.xml --board hps_common_board_info.xml --clocks
```

## Create U-Boot script

`nano boot.script`

```
#boot.script
fatload mmc 0:1 $fpgadata DE1_SoC.rbf;
fpga load 0 $fpgadata $filesize;
setenv fdtimage DE1_SoC.dtb;
run bridge_enable_handoff;
run mmcload;
run mmcboot;
```

## Generate u-boot.scr

```
./software/bootloader/u-boot-socfpga/tools/mkimage -A arm -O linux -T script -C none -a 0 -e 0 -n "My script" -d boot.script u-boot.scr
```

***

## Next Page

[Buildroot](https://github.com/NicolasSchuck/EmbeddedLinux_De1-SOC/wiki/Embedded-Linux-on-DE1-SoC%3A-Buildroot)


