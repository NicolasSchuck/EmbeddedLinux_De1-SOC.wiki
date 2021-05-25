## Previous Page

[Configure HPS Core](https://github.com/NicolasSchuck/EmbeddedLinux_De1-SOC/wiki/Embedded-Linux-on-DE1-SoC%3A-Configure-HPS-Core)

# Introduction

Now we are going to setup our first Embedded Linux project. This page will be based on the previously mentioned [Document](http://oa.upm.es/45352/1/DE1-SoC_Embedded_Linux_Systems_1_9.pdf) [1] of Mariano Ruiz and Antonio Carpeño. The task is to update it and get it running on newer tool versions.

This is just a step by step manual to document my project. For more detailed information review [1].

# Instantiating the System

In this part we have the first greater difference to [1]. The U-boot Build Flow has changed. Here you can read the [New Build Flow of U-Boot](https://rocketboards.org/foswiki/Documentation/BuildingBootloader)[4].

# Setting Up
The following is copied from [4].

***

## Set up toolchain for Cyclone V

Download gcc-arm-10.2-2020.11-x86_64-arm-none-linux-gnueabihf.tar.xz

```
wget https://developer.arm.com/-/media/Files/downloads/gnu-a/10.2-2020.11/binrel/gcc-arm-10.2-2020.11-x86_64-arm-none-linux-gnueabihf.tar.xz
```

extract downloaded file here (pwd):

```
tar xf gcc-arm-10.2-2020.11-x86_64-arm-none-linux-gnueabihf.tar.xz 
```

add to PATH:

```
export PATH=`pwd`/gcc-arm-10.2-2020.11-x86_64-arm-none-linux-gnueabihf/bin:$PATH
```

## Install Linux packages to build Linux Kernel
```
sudo apt-get install gawk wget git-core diffstat unzip texinfo \
gcc-multilib  build-essential chrpath socat cpio python python3 \
python3-pip python3-pexpect  xz-utils debianutils iputils-ping \
python3-git python3-jinja2 libegl1-mesa libsdl1.2-dev pylint3 xterm \
libncurses-dev gawk flex bison openssl libssl-dev
```

## Prepare folder for building the binaries

force remove linux-bin folder and generate new linux-bin folder:

```
rm -rf linux-bin && mkdir linux-bin
```

export linux-bin directory path as LINUX_BIN:

```
export set LINUX_BIN=`pwd`/linux-bin

```

generate folder a9 and a53 in linux-bin

```
mkdir -p $LINUX_BIN/a9
mkdir -p $LINUX_BIN/a53
```

## Building Linux kernel (example)

The following is an example from [4] please execute scripts buildLinuxKernel.sh for the project related build.

### Prepare top folder

force remove linux folder and generate new linux folder

```
rm -rf linux && mkdir linux
```

expotrt linux folder path as LINUX_TOP

```
export set LINUX_TOP=`pwd`/linux
```

### Setup the toolchain

go to linux directory

```
cd $LINUX_TOP
```

set architecture to arm and set CROSS_COMPILE to arm-none-linux-gnueabihf-

```
export ARCH=arm
export CROSS_COMPILE=arm-none-linux-gnueabihf-
```

### Clone the Linux git tree to retrieve the code (this will take some time)

```
cd $LINUX_TOP
git clone https://github.com/altera-opensource/linux-socfpga linux-socfpga.a9
cd linux-socfpga.a9
git checkout -b test-kernel -t origin/socfpga-5.4.94-lts
```

### Build DTS 

_(Note that most Cyclone V SoC DevKits have a 512MB QSPI flash device, while the Linux kernel DTS assumes a 1Gb (128MB) one. If you have the standard 512MB one, change the file linux-socfpga/arch/arm/boot/dts/socfpga_cyclone5_socdk.dts accordingly before building dtbs)_

**-> Shoulde be fine for the DE1-SoC!**

> GNU [sed](https://www.gnu.org/software/sed/) is a non-interactive command-line text editor (used to filter or modifiy text)

replace `120MB for jffs2 data` with `56MB for jffs2 data` and `<0x800000 0x7800000>; with <0x800000 0x3800000>;` in `arch/arm/boot/dts/socfpga_cyclone5_socdk.dts`

```
sed -i 's/120MB for jffs2 data/56MB for jffs2 data/g' arch/arm/boot/dts/socfpga_cyclone5_socdk.dts
sed -i 's/<0x800000 0x7800000>;/<0x800000 0x3800000>;/g' arch/arm/boot/dts/socfpga_cyclone5_socdk.dts
```

### Build Linux kernel (this will take some time)

```
make socfpga_defconfig
make -j 48 zImage Image dtbs modules
make -j 48 modules_install INSTALL_MOD_PATH=modules_install
rm -rf modules_install/lib/modules/*/build
rm -rf modules_install/lib/modules/*/source
```

### Link all the relevant files to $LINUX_BIN 

```
ln -s $LINUX_TOP/linux-socfpga.a9/arch/arm/boot/zImage $LINUX_BIN/a9/
ln -s $LINUX_TOP/linux-socfpga.a9/arch/arm/boot/Image $LINUX_BIN/a9/
ln -s $LINUX_TOP/linux-socfpga.a9/arch/arm/boot/dts/socfpga_cyclone5_socdk.dtb $LINUX_BIN/a9/
ln -s $LINUX_TOP/linux-socfpga.a9/arch/arm/boot/dts/socfpga_arria10_socdk_sdmmc.dtb $LINUX_BIN/a9/
ln -s $LINUX_TOP/linux-socfpga.a9/arch/arm/boot/dts/socfpga_arria10_socdk_qspi.dtb $LINUX_BIN/a9/
ln -s $LINUX_TOP/linux-socfpga.a9/arch/arm/boot/dts/socfpga_arria10_socdk_nand.dtb $LINUX_BIN/a9/
ln -s $LINUX_TOP/linux-socfpga.a9/modules_install/lib/modules $LINUX_BIN/a9/
```

## Build rootfs

```
cd $LINUX_TOP
mkdir rootfs && cd rootfs
export set ROOTFS_TOP=`pwd`
```



```
cd $ROOTFS_TOP
rm -rf cv && mkdir cv && cd cv
git clone -b gatesgarth git://git.yoctoproject.org/poky.git
git clone -b master git://git.yoctoproject.org/meta-intel-fpga.git
source poky/oe-init-build-env ./build
echo 'MACHINE = "cyclone5"' >> conf/local.conf
echo 'BBLAYERS += " ${TOPDIR}/../meta-intel-fpga "' >> conf/bblayers.conf
# echo 'CORE_IMAGE_EXTRA_INSTALL += "openssh gdbserver"' >> conf/local.conf
bitbake core-image-minimal
ln -s $ROOTFS_TOP/cv/build/tmp/deploy/images/cyclone5/core-image-minimal-cyclone5.tar.gz $LINUX_BIN/a9/
```

## Build U-boot

### Create top folder

```
mkdir cv_example.sdmmc
cd cv_example.sdmmc
export TOP_FOLDER=`pwd`
```

### Copy Hardware design and delete software folder

```
cd $TOP_FOLDER
mkdir cv_soc_devkit_ghrd
cd cv_soc_devkit_ghrd
tar xf ~/intelFPGA/20.1/embedded/examples/hardware/cv_soc_devkit_ghrd/tgz/*.tar.gz
rm -rf software
```

### Run BSP

```
cd $TOP_FOLDER/cv_soc_devkit_ghrd
mkdir -p software/bootloader
~/intelFPGA/20.1/embedded/embedded_command_shell.sh \
bsp-create-settings \
   --type spl \
   --bsp-dir software/bootloader \
   --preloader-settings-dir "hps_isw_handoff/soc_system_hps_0" \
   --settings software/bootloader/settings.bsp
```

### Retreive U-Boot source code

```
cd $TOP_FOLDER/cv_soc_devkit_ghrd/software/bootloader
git clone https://github.com/altera-opensource/u-boot-socfpga
cd u-boot-socfpga
git checkout -b test-bootloader -t origin/socfpga_v2020.10
```

### Run qts-Filter

```
cd $TOP_FOLDER/cv_soc_devkit_ghrd/software/bootloader/u-boot-socfpga
./arch/arm/mach-socfpga/qts-filter.sh cyclone5 ../../../ ../ ./board/altera/cyclone5-socdk/qts/
```

### Configure and Build U-boot

```
cd $TOP_FOLDER/cv_soc_devkit_ghrd/software/bootloader/u-boot-socfpga
export CROSS_COMPILE=arm-none-linux-gnueabihf-
make socfpga_cyclone5_defconfig
make -j 48
```

## Prepare SD Card

### create sd card top folder and ged sd card script

```
cd $TOP_FOLDER/
sudo rm -rf sd_card && mkdir sd_card && cd sd_card
wget https://releases.rocketboards.org/release/2020.05/gsrd/tools/make_sdimage_p3.py
chmod +x make_sdimage_p3.py
```

### prepare FAT partition

```
cd $TOP_FOLDER/sd_card
mkdir sdfs &&  cd sdfs
cp $LINUX_BIN/a9/zImage .
cp $LINUX_BIN/a9/socfpga_cyclone5_socdk.dtb .
mkdir extlinux
echo "LABEL Linux Default" > extlinux/extlinux.conf
echo "    KERNEL ../zImage" >> extlinux/extlinux.conf
echo "    FDT ../socfpga_cyclone5_socdk.dtb" >> extlinux/extlinux.conf
echo "    APPEND root=/dev/mmcblk0p2 rw rootwait earlyprintk console=ttyS0,115200n8" >> extlinux/extlinux.conf
```

### prepare rootfs partition

```
cd $TOP_FOLDER/sd_card
mkdir rootfs && cd rootfs
sudo tar xf $LINUX_BIN/a9/core-image-minimal-cyclone5.tar.gz
sudo rm -rf lib/modules/*
sudo cp -r $LINUX_BIN/a9/modules/* lib/modules
```

### copy over u-boot bootable bin file

```
cd $TOP_FOLDER/sd_card
cp ../cv_soc_devkit_ghrd/software/bootloader/u-boot-socfpga/u-boot-with-spl.sfp .
```

### prepare SD card image

```
cd $TOP_FOLDER/sd_card
sudo python3 ./make_sdimage_p3.py -f \
-P u-boot-with-spl.sfp,num=3,format=raw,size=10M,type=A2  \
-P sdfs/*,num=1,format=fat32,size=100M \
-P rootfs/*,num=2,format=ext3,size=300M \
-s 512M \
-n sdcard_cv.img
```

***

## Adding Files to Project

* _add soc_system.qip to project "Project -> Add/remove Files in Project..."_
* _add soc_system.top.vhd to project "Project -> Add/remove Files in Project..."_
* _"apply" and quit with "OK"_
* _set soc_system_top.vhd as top level via right click

[[images/EmbeddedLinux/instantiateSystem/instantiateSystem1.png]]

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

## Next Page




