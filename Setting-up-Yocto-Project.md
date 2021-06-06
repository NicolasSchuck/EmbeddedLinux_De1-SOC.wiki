## Previous Page

# Introduction

## Sources

### Information

[Yocto - Prepare Build Host](https://docs.yoctoproject.org/kernel-dev/common.html#preparing-the-build-host-to-work-on-the-kernel)

### Git

[1. poky](https://git.yoctoproject.org/git/poky)
[2. meta-intel-fpga](https://git.yoctoproject.org/git/meta-intel-fpga)

# Setting Up

## Init Environment

In poky folder (init BitBake build environment by sourcing the build script)

´source oe-init-build-env´


## Prepare local.conf file

append for target machine (ARMv7 -> ARM A9) and include kernel-modules:

´MACHINE = "qemuarm"
MACHINE_ESSENTIAL_EXTRA_RRECOMMENDS += "kernel-modules"´

## Create a Layer for Patches

You need to create a layer to hold patches created for the kernel image.

in build folder:

´bitbake-layers create-layer ../../meta-mylayer´

## Inform BitBake Env About your Layer

add the layer to BBLAYERS variable in bblayers.conf (poky/build):

´bitbake-layers add-layer ../../meta-mylayer´

## Build Extensible SKD

Use BitBake to build the extensible SDK

´bitbake core-image-minimal -c populate_sdk_ext´

after bitbake change folder 

´cd poky/build/tmp/deploy/sdk´

## Install SDK

´sh poky-glibc-x86_64-core-image-minimal-armv7vet2hf-neon-qemuarm-toolchain-ext-3.1.8.sh´

change path to ´~/Documents/YoctoProject´

## Set up new Terminal to work wit SDK

setting environment

´cd poky_sdk´

´source environment-setup-armv7vet2hf-neon-poky-linux-gnueabi´

## Build clean image

### Setup end init SDK

´devtool build-image´

## Linux Build


# Set Up Docker

## Information

[Docker Setup Ubuntu](https://docs.docker.com/engine/install/ubuntu/)

## Setting Up

### update package index

´sudo apt-get update´

### install packages

´sudo apt-get install \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg \
    lsb-release´

### Add GPG key

´curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg´

### Setup Stable Repo

´echo \
  "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null´

### Install Docker

Download:
1. containerd.io_1.4.6-1_amd64.deb
2. docker-ce_20.10.7~3-0~ubuntu-focal_amd64.deb
3. docker-ce-cli_20.10.7~3-0~ubuntu-focal_amd64.deb

and install:

´sudo dpkg -i docker-ce_20.10.7~3-0~ubuntu-focal_amd64.deb containerd.io_1.4.6-1_amd64.deb docker-ce-cli_20.10.7~3-0~ubuntu-focal_amd64.deb´

### Setup Docker Container

[Docker Container Setup](https://github.com/crops/docker-win-mac-docs/wiki)

´cd ~/Documents/YoctoProject´
´mkdir DockerContainer´
´cd DockerContainer´
´mkdir poky ExtensibleSDK Toaster´
´cd poky´
´sudo docker run --rm -it -v /home/myuser/sdkstuff:/workdir crops/extsdk-container --url http://someserver/extensible_sdk_installer.sh´





## Next Page