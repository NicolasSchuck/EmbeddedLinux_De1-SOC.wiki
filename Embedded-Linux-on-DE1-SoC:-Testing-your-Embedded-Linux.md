## Previous Page

[Testing your Embedded Linux](https://github.com/NicolasSchuck/EmbeddedLinux_De1-SOC/wiki/Embedded-Linux-on-DE1-SoC:-Building-Linux-Kernel-on-SD-Card)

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

[[images/EmbeddedLinux/newProject/sd_card.png]]

* Flash Image to SD-Card
* Set up your DE1-SoC hardware (Voltage Supply/Ethernet/USB-B (USB-BlasterII)/Mini-USB (SerialPort)/SD-Card (with Linux Image))
* Open a Terminal Program (for example PuTTY) with the following configuration

[[images/EmbeddedLinux/newProject/PuTTY.png]]

* Press the red button on your Board -> the Board should start up and your kernel runs (showing in terminal)
* After a while you will get to the login line (login as root or other user with the corresponding password)
* Get the IP-Address of the DE1-SoC via `ifconfig`
* Try to connect via ssh://IP_ADDRESS/

Now you should have a running Linux System. 

## Next Page

[Setting up Eclipse for Cross Development](https://github.com/NicolasSchuck/EmbeddedLinux_De1-SOC/wiki/Setting-up-Eclipse-for-Cross-Development)