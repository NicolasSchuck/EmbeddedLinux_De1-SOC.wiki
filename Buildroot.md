## Previous Page

# Introduction
Download [Buildroot](https://buildroot.org/download.html) and configure your Linux Kernel.

# Configuration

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
| Kernel Headers | Linux 5.10.x kernel headers |
| Install glibc utilities | YES [*] |
| Binutils Version | binutils 2.36.1 |
| Additional binutils options | -NONE- |
| GCC compiler Version | gcc 10.x |
| Additional gcc options | -NONE- |
| Enable C++ support | YES [*] |
| Enable Fortran support | NO [] |
| Enable D language support | NO [] |
| Enable compiler link-time-optimization support | NO [] |
| Enable compiler OpenMP support | NO [] |
| Enable compiler graphite support | NO [] |
| Build cross gdb for the host | YES [*] |
| TUI support | NO [] |
| Python support | None |
| Simulator support | NO [] |
| GDB debugger Version | gdb 10.x |
| Copy gconv libraries | NO [] |
| Extra toolchain libraries to be copied to target | -NONE- |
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
| Password encoding | sha-256 | |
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
| | TERM environment variable | vt 100
| | other options to pass to getty | -NONE- |
| remount root filesystem read-write during boot | YES [*] | |
| Network interface to configure through DHCP | eth0 | |
| Set the system´s default PATH | /bin:/sbin:/usr/sbin | |
| Purge unwanted locales | YES [*] | |
| Locales to keep | C en_US | |
| Generate locale data | -NONE- | |
| Enable Native Language Support (NLS) | NO [] | |
| Install timezone info | NO [] | |
| Path to the users tables | /home/<user>/ut/test | |
| Root filesystem overlay directories | -NONE- | |
| Custom scripts to run before creating filesystem images | -NONE- | |
| Custom scripts to run inside the fakeroot environment | -NONE- | |
| Custom scripts to run after creating filesystem images | -NONE- | |

