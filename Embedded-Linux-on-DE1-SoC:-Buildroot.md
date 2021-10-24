## Previous Page

[Building Linux Kernel on SD-Card](https://github.com/NicolasSchuck/EmbeddedLinux_De1-SOC/wiki/Embedded-Linux-on-DE1-SoC:-Building-Linux-Kernel-on-SD-Card)

# Introduction
Pull buildroot with git from this repository: "git://git.buildroot.net/buildroot" and Check out the "2018.11.x" Branch.

# Configuration

Install ncurses package:

```
sudo apt-get install libncurses5-dev libncursesw5-dev
```

Use this Command in the Buildroot directory:

***

```
make menuconfig
```

***

### Target Options

| Item  | Value |
| ------------- | ------------- |
| Target Architecture | ARM (little endian) |
| Target Binary Format | ELF |
| Target Architecture Variant | cortex-A9 |
| Enable Neon SIMD extension support | YES [*] |
| Enable VFP extension support | YES [*] |
| Target ABI | EABIhf |
| Floating point strategy | NEON |
| ARM instruction set | ARM |

### Build options

Default values

### Toolchain

| Item | Value |
| ------------- | ------------- |
| Toolchain type | Buildroot toolchain |
| custom toolchain vendor name | buildroot |
| C library | glibc |
| Kernel Headers | Same as kernel being build |
| Custom kernel headers series | 4.9.x |
| Binutils Version | binutils 2.31.1 |
| Additional binutils options | -NONE- |
| GCC compiler Version | gcc 6.x |
| Additional gcc options | -NONE- |
| Enable C++ support | YES [*] |
| Enable Fortran support | NO [] |
| Enable compiler link-time-optimization support | NO [] |
| Enable compiler OpenMP support | NO [] |
| Enable compiler graphite support | NO [] |
| Build cross gdb for the host | YES [*] |
| TUI support | NO [] |
| Python support | No [] |
| Simulator support | NO [] |
| GDB debugger Version | gdb 8.2.x |
| Copy gconv libraries | NO [] |
| Enable MMU support | YES [*] |
| Target Optimizations | -NONE- |
| Target linker options | -NONE- |
| Register toolchain within Eclipse Buildroot plug-in | NO [] |

### System Configuration

| Item  | Value | Subvalues |
| ------------- | ------------- | ------------- |
| Root FS skeleton | default target skeleton | |
| System hostname | de1-soc | |
| System banner | Embedded Linux SoC - DE1-SoC | |
| Password encoding | md5 | |
| Init system | BusyBox | |
| /dev management | Dynamic using devtmpfs only | |
| Path to the permission tables | system/device_table.txt | |
| support extended attributes in device tables | NO [] | |
| Use symlinks to /usr for /bin, /sbin and /lib | NO [] | |
| Enable root login with password | YES [*] | |
| Root password | YOUR_PASSWORD | |
| Run a getty (login prompt) after boot | YES [*] | |
| | TTY port | ttyS0 |
| | Baudrate | 115200 |
| | TERM environment variable | vt100
| | other options to pass to getty | -NONE- |
| remount root filesystem read-write during boot | YES [*] | |
| Network interface to configure through DHCP | eth0 | |
| Set the system´s default PATH | /bin:/sbin:/usr/sbin | |
| Purge unwanted locales | no [] | |
| Generate locale data | -NONE- | |
| Enable Native Language Support (NLS) | NO [] | |
| Install timezone info | NO [] | |
| Path to the users tables | ./full_users_table.txt | |
| Root filesystem overlay directories | -NONE- | |
| Custom scripts to run before creating filesystem images | -NONE- | |
| Custom scripts to run inside the fakeroot environment | -NONE- | |
| Custom scripts to run after creating filesystem images | -NONE- | |

### Kernel

| Item  | Value |
| ------------- | ------------- |
| Linux Kernel | YES [*] |
| Kernel version | Custom Git repository |
| URL of custom repo | https://github.com/altera-opensource/linux-socfpga.git |
| Custom repository version | ACDS18.0_REL_GSRD_PR |
| Kernel configuration | Using an in-tree defconfig file |
| Defconfig name | socfpga |
| Additional configuration fragment files | -NONE- |
| Custom boot logo file path | -NONE- |
| Kernel binary format | zImage |
| Kernel compression format | gzip compression |
| Build a Device Tree Blob (DTB) | YES [*] |
| In-tree device Tree Source file names | -NONE- |
| Out-of-tree Device Tree Source file paths | ./DE1_SoC.dts |
| Install kernel image to /boot in target | NO [] |
| Needs host OpenSSL | NO [] |
| Needs host libelf | NO [] |
| Linux Kernel Extensions | -NONE- |
| Linux Kernel Tools | -NONE- |

### Target Packages

| Item  | Value |
| ------------- | ------------- |
| BusyBox configuration file to use? | package/busybox/busybox.config |
| Additional BusyBox configuration fragment files | -NONE- |
| Show packages that are also provided by busybox | NO [] |
| Individual binaries | NO [] |
| Install the watchdog deamon startup script | NO [] |
| Audio and video applications | -NONE- |
| Compressors and decompressors | -NONE- |
| Debugging, profiling and benchmark | gdb, gdbserver |
| Development tools | -NONE- |
| Filesystem and flash utilities | -NONE- |
| Fonts, cursors, icons, sounds and themes | -NONE- |
| Games | -NONE- |
| Graphic libraries and applications (graphic/text) | -NONE- |
| Hardware handling | -openocd- |
| Interpreters language and scripting | Perl YES [*]|
| Libraries | -DEFAULT- |
| Mail | -NONE- |
| Miscellaneous | -NONE- |
| Networking applications | ifupdown scripts, openssh |
| Package managers | -NONE- |
| Real Time | -NONE- |
| Security | -NONE- |
| Shell and utilities | -NONE- | 
| System Tools | -NONE- |
| Text editors and viewers | -NONE- | 

### Filesystem Images

| Item  | Value |
| ------------- | ------------- |
| ext2/3/4 root filesystem | YES [*] |
| ext2/3/4 variant | ext3 |
| exact size | 204000 |
| Compression method | no compression |
| tar the root filesystem | YES [*] |

### Bootloaders

| Item  | Value |
| ------------- | ------------- |
| U-Boot | YES [*] |
| Build System | Legacy |
| U-Boot board name | socfpga_cyclone5 |
| U-Boot Version | Custom Git repository  |
| URL of custom repository | https://github.com/altera-opensource/u-boot-socfpga.git |
| Custom repository version | ACDS18.0_REL_GSRD_PR |
| Custom U-Boot patches | -NONE- |
| Install U-Boot SPL binary image | YES [*] |
| U-Boot SPL/TPL binary images name(s) | spl/u-boot-spl.bin |

### Host utilities

-NOTHING-

### Legacy config options

-DEFAULT-

### Build the Kernel

## Users Table

_Add a users table to your kernel for additional users with non root priviliges_

```
#full_users_table.txt
socfpga -1 fpga -1 =socfpga /home/socfpga /bin/sh - Socfpga user
```
## Generate a .dts File

```
cd ~/intelFPGA/18.1/embedded
./embedded_command_shell.sh 
cd ~/ProjectLocation/
sopc2dts --input DE1_SoC.sopcinfo --output DE1_SoC.dts --type dts --board soc_system_board_info.xml --board hps_common_board_info.xml --clocks
```

## Copy Files

_Copy "full_users_table.txt" and "DE1_SoC.dts" to your buildroot folder_

## make

```
cd ~/buildroot
make
```

_This can take up to four Hours on a Virtual Machine depending on your System_

## Next Page

[Testing your Embedded Linux](https://github.com/NicolasSchuck/EmbeddedLinux_De1-SOC/wiki/Embedded-Linux-on-DE1-SoC%3A-Testing-your-Embedded-Linux)