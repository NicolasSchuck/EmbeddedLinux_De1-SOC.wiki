## Previous Page

[Buildroot](https://github.com/NicolasSchuck/EmbeddedLinux_De1-SOC/wiki/Embedded-Linux-on-DE1-SoC:-Buildroot)

### Create SD-Card Image

```
mkdir sdcard
```

Copy from "/Buildroot/output/images/" to "/sdcard":
* ./rootfs.tar
* ./u-boot.img
* ./zImage

Copy from "QuartusProject" to "/sdcard":
* ./software/spl_bsp/preloader-mkpimage.bin
* ./output_files/DE1_SoC.rbf
* ./DE1_SoC.dtb
* ./u-boot.scr

* extract root file system

```
mkdir rootfs
cd rootfs
sudo tar -xvf ../rootfs.tar
cd ..
```

* Create SD-Card image via python script

```
sudo python3 ./make_sdimage_p3.py \
-f \
-P preloader-mkpimage.bin,u-boot.img,num=3,format=raw,size=10M,type=A2 \
-P rootfs/*,num=2,format=ext3,size=1200M \
-P zImage,u-boot.scr,DE1_SoC.rbf,DE1_SoC.dtb,num=1,format=vfat,size=300M \
-s 1700M \
-n de1soc-sd-card.img
```

[[images/EmbeddedLinux/testing/sd_card.png]]

* Flash Image to SD-Card (for example with the Disks applicaiton on Ubuntu -> select Drive -> Restore Disk Image... -> Select Image)

[[images/EmbeddedLinux/testing/Disks.png]]

* Set up your DE1-SoC hardware (connect Voltage Supply / Ethernet / USB-B (USB-BlasterII) / Mini-USB (SerialPort) and insert SD-Card (with Linux Image))
* Open a Terminal Program (for example PuTTY) with the following configuration

[[images/EmbeddedLinux/testing/PuTTY.png]]

* Press the red button on your Board -> the Board should start up and your kernel runs (showing in terminal)
* After a while you will get to the login line (login as root or other user with the corresponding password)
* Get the IP-Address of the DE1-SoC via `ifconfig` command in Putty
* Try to connect via ssh://IP_ADDRESS/ (an easy way to do so is via Ubuntu shown in the picture below -> after clicking connecting enter the non root user login information)

[[images/EmbeddedLinux/testing/ssh.png]]

* Another way to do that is with the scp command

´´´
scp fileToCopy usrName@IP_ADDRESS:/home/usrName/
´´´

Now you should have a running Linux System. 

## Next Page

[Setting up Eclipse for Cross Development](https://github.com/NicolasSchuck/EmbeddedLinux_De1-SOC/wiki/Setting-up-Eclipse-for-Cross-Development)