# What Version do I Have?
Prior to version 2.2, there was not a good way to find which version of DSKY software you were running. But you should start by checking for the existence of a file in the /boot directory of your DSKY named "DSKY-VERSION.txt". If that file exists, you can open it and read the version information (duplicate of these release notes). 

If that file does NOT exist, you most likely are running version 1.0 software (which is based on Raspbian Jessie). There is nothing inherently wrong with version 1.0 software functionality for most users, but if you leave your DSKY connected to the internet it's worth considering an upgrade. Users can upgrade by re-imaging their SD card - but this process can be tricky so please post a comment here if you'd like more details!

# DSKY Software Version 2.21

[Download DSKY Software 2.21 Compressed Image File - 2GB](https://drive.google.com/open?id=1SbANFComOxJUvGeqfQhO68nJ-5e3BPrg)

11/13/2018
Troy B. Jones
troy.b.jones@gmail.com

## RaspbianDSKY OS Base Build
commit 203f28182cd77ef10cda05d5ff4efb63164f628f (HEAD -> master, origin/master, origin/HEAD)
Author: Troy B. Jones <tbjones@draper.com>
Date:   Sat Nov 3 15:27:18 2018 -0400

+ Cosmetic changes to desktop
   - Menu bar moved to bottom of the screen
   - Menu bar is now "system" color (grey), auto-hides, so you see a small bar at bottom
   - Non-critical buttons removed from menu bar
   - Mouse cursor auto-hides after 3 seconds of no movement
   - Font size changed to 8pt to improve window fit on small screen

+ Added packages manually (pi-gen scripts updated, will be tested in next build)
   - Debian package "unclutter" manually installed (performs mouse cursor hiding)

## Virtual AGC Build
commit 4abd659b9bc2fb062a6cb1da3798071d8d75d962 (HEAD)
Author: Ron Burkey <rburkey2005@earthlink.net>
Date:   Sat Mar 10 12:34:30 2018 -0600

+ Patched (pi-gen git only) version of piDSKY2.py to correct separator bars 
+ Patched (pi-gen git only) version of runPiDSKY2.sh to remove automatic software update menu



# DSKY Software Version 2.2

[Download DSKY Software 2.2 Compressed Image File - 2GB](https://drive.google.com/open?id=1LCc1Q_mRJdomV3uw4i3U6k0IBa2gAegQ)

11/3/2018
Troy B. Jones
troy.b.jones@gmail.com

## RaspbianDSKY OS Base Build
commit 203f28182cd77ef10cda05d5ff4efb63164f628f (HEAD -> master, origin/master, origin/HEAD)
Author: Troy B. Jones <tbjones@draper.com>
Date:   Sat Nov 3 15:27:18 2018 -0400

## Virtual AGC Build
commit 4abd659b9bc2fb062a6cb1da3798071d8d75d962 (HEAD)
Author: Ron Burkey <rburkey2005@earthlink.net>
Date:   Sat Mar 10 12:34:30 2018 -0600

+ Patched (non-git) version of piDSKY2.py to correct separator bars 

# DSKY Software Version 2.0 & 2.1 (Unreleased Test Builds)
These versions were not shipped with any DSKY units, but were used as test builds for the "pi-gen-dsky" project scripts that build the base Raspbian OS and install all the required files for DSKY operation.

# DSKY Software Version 1.0
Shipped with the first batch of DSKY units. This release was hand-configured by @rburkey2005 (Ron Burkey), the lead developer of the [ViritualAGC](https://github.com/virtualagc/virtualagc) project. In terms of DSKY functionality, there are only minor differences with the DSKY 2+ releases, but the base Raspbian OS is quite outdated and many security related packages have been fixed in the years since that release (OpenSSH for example).  

Users with this version should be aware that upgrading to DSKY Software 2+ is possible, but requires removing the internal SD card from the RaspberryPi and writing and entirely new image file to that card.

I don't have many details on this version, but what I know so far:

## Raspbian OS Base Build
Jessie

## VirtualAGC Build
Don't know the exact build, but believe it was a December 2017 version

