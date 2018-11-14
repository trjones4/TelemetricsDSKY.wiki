# Introduction
Follow this guide to create a new complete SD card image for the DSKY's Raspberry Pi computer. This will include building a customized version of the Raspbian Operating System, installing DSKY specific hardware drivers, and compiling the VirtualAGC software that runs the Apollo guidance software. The new software release image file can then be "burned" onto a suitable sized (16GB and up) SD card and installed in a new DSKY (or used to perform a complete system upgrade on an existing DSKY).

# Things You'll Need
* PC running a Debian-based distribution of GNU/Linux. This procedure was developed and tested using Ubuntu versions 16.04 and 18.04, others will certainly work, but YMMV
* SD Card reader - many laptops have a built-in reader for SD cards, or a USB adapter can be purchased, don't forget the microSD adapter!
* Fast internet connection - the build process for Raspbian will download multi-GB of files
* A medium to high level of comfort using the command line interface in Linux, most of this procedure assumes you can user a Bash shell with limited assistance! 

# Build the Base Raspbian OS Image
The current stable version of Raspbian is named "Stretch" - this procedure will customize the build by eliminating many unneeded programs from the OS (like an office productivity suite) and copying extra files needed to configure the DSKY. The OS build process is almost completely automated and forked from the official Raspbian git repository.

## Clone the pi-gen-dsky Repository
We are using a customized fork of the "pi-gen" repo to build the base OS for the DSKY. 

```bash
troy@todd:~/dsky$ git clone https://github.com/trjones4/pi-gen-dsky.git
Cloning into 'pi-gen-dsky'...
remote: Counting objects: 1268, done.
remote: Total 1268 (delta 0), reused 0 (delta 0), pack-reused 1268
Receiving objects: 100% (1268/1268), 751.65 KiB | 0 bytes/s, done.
Resolving deltas: 100% (591/591), done.
Checking connectivity... done.
troy@todd:~/dsky$
```
***
**EXPORT_IMAGE WARNING!**  There can be only ONE instance of an EXPORT_IMAGE file in the stage4 directory - remove any EXPORT_IMAGE or EXPORT_NOOBS files found in stage{1,2,3,5}
***


## Connect to your WiFi on First Boot
By default, the OS is configured to connect to the SSID "MISSION CONTROL" with the password "Apollo1969". These settings can be changed any time when the Pi is running, but if you'd like a new network config to work the first time the Pi boots, you can edit the "wpa_supplicant.conf" file before building the OS image.

```bash
troy@todd:~/dsky/pi-gen-dsky$ vim stage2/02-net-tweaks/files/wpa_supplicant.conf
 
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
country=US
 
network={
        ssid="NETWORKNAME"
        psk="PASSWORD"
        key_mgmt=WPA-PSK
}
```
## Build the Base OS Image

```bash
troy@todd:~/dsky/pi-gen-dsk$ sudo ./build.sh
[sudo] password for troy:
[18:41:49] Begin /home/troy/dsky/pi-gen-dsky
[18:41:49] Begin /home/troy/dsky/pi-gen-dsky/stage0
[18:41:49] Begin /home/troy/dsky/pi-gen-dsky/stage0/prerun.sh
I: Running command: debootstrap --arch armhf --foreign --components=main,contrib,non-free --keyring /home/troy/dsky/pi-gen/stage0/files/raspberrypi.gpg stretch /home/troy/dsky/pi-gen/work/2018-05-17-RaspbianDSKY/stage0/rootfs http://raspbian.raspberrypi.org/raspbian/
I: Retrieving InRelease
.
 
# wait a long time ... 2 hours (or more) for a complete new build
 
.
# this line indicates your image has been written!
  adding: 2018-08-11-RaspbianDSKY-4GB.img (deflated 62%)
[18:47:12] End /home/troy/dsky/pi-gen-dsky/export-image/04-finalise/01-run.sh
[18:47:12] End /home/troy/dsky/pi-gen-dsky/export-image/04-finalise
[18:47:12] End /home/troy/dsky/pi-gen-dsky/export-image
[18:47:12] End /home/troy/dsky/pi-gen-dsky

```
# Write Base OS Image to SD Card
Once the pi-gen build process completes, it outputs a binary disk image file that must be copied to an SD card for booting the Pi. Several packages must be configured while running on the Pi and some visual tweaks must be made before the final master software release image can be created.

***
**WARNING!**  We are about to overwrite everything on the target SD card, no data will survive!
***

## Mount - and then Unmount - Target SD Card
Insert the SD card into the PC reader - in Ubuntu this will trigger and auto-mounting of the filesystems on that SD card. Before writing the image file, however, we need to unmount the filesystem.

First, find the directory that has been used as the mount point for the SD card

```bash
troy@todd:~/dsky/pi-gen-dsky$ lsblk
NAME MAJ:MIN RM SIZE RO TYPE MOUNTPOINT
loop1 7:1 0 792M 0 loop
loop0 7:0 0 512B 0 loop
sda 8:0 0 477G 0 disk
├─sda4 8:4 0 1K 0 part
├─sda2 8:2 0 11.8G 0 part
├─sda5 8:5 0 7.9G 0 part [SWAP]
├─sda3 8:3 0 115.2G 0 part
├─sda1 8:1 0 39.2M 0 part
└─sda6 8:6 0 238.5G 0 part /
mmcblk0 179:0 0 29.9G 0 disk
├─mmcblk0p2 179:2 0 29.9G 0 part /media/troy/rootfs
└─mmcblk0p1 179:1 0 43.1M 0 part /media/troy/boot
```

For an SD card that has been used for a Pi before, you'll see two directories, "rootfs" and "boot". Now we need to unmount those directories.

```bash
troy@todd:~/dsky/pi-gen-dsky$ umount /media/troy/rootfs
troy@todd:~/dsky/pi-gen-dsky$ umount /media/troy/boot
 
# verify umounted using lsblk again - no mount directories listed for mmcblk0
 
troy@todd:~/dsky/pi-gen-dsky$ lsblk
NAME MAJ:MIN RM SIZE RO TYPE MOUNTPOINT
loop1 7:1 0 792M 0 loop
loop0 7:0 0 512B 0 loop
sda 8:0 0 477G 0 disk
├─sda4 8:4 0 1K 0 part
├─sda2 8:2 0 11.8G 0 part
├─sda5 8:5 0 7.9G 0 part [SWAP]
├─sda3 8:3 0 115.2G 0 part
├─sda1 8:1 0 39.2M 0 part
└─sda6 8:6 0 238.5G 0 part /
mmcblk0 179:0 0 29.9G 0 disk
├─mmcblk0p2 179:2 0 29.9G 0 part
└─mmcblk0p1 179:1 0 43.1M 0 part
troy@todd:~/dsky/pi-gen$
```



# Configure Pixel Desktop Environment

## Auto-hide Cursor 
Edit the autostart config file for LXDE to run the "unclutter" daemon with a 3 second delay (could be higher or lower, but I thanink small numbers will be irritating since the cursor constantly vanishes!

```bash
pi@AGC:~/.config/lxsession/LXDE-pi $ vim autostart 

@lxpanel --profile LXDE-pi
@pcmanfm --desktop --profile LXDE-pi
@xscreensaver -no-splash
@point-rpi
@unclutter -idle 3

(write and quit)
```



# Create Release Image File

