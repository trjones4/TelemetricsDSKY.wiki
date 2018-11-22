# Failure to Boot

When the power to the DSKY is interrupted due to a low battery or outright power loss, some files in the PI are not closed properly. The next time the Pi boots up, it sees the files were not closed, so it assumes they are open. The Pi will not be able to open a file if it is already listed as open, so what it does is give you a command prompt and a little information. Basically it is saying "I cant proceed with starting up because the file system is not like it is expected to be on a fresh boot, the control files are already in use, by somebody other than me, the Pi. Then it says to either enter a command to reboot, or enter a command to close all the open files and boot in the default configuration.

![Error screen when Pi fails to boot](https://github.com/trjones4/TelemetricsDSKY/blob/master/wiki/pi_boot_failure_screen.jpeg)

The command to type is "systemctl default" and press enter.

The Pi will close all open files, and then reboot. This will fix the problem 99% of the time. If it does not fix the problem, you have to replace the microsd card. They cost $12 plus shipping or shipping and your old micro sd card.

To change the micro sd card you have to remove the top cover, remove the display module bezel, remove the display module, remove the sd card cover tape, then using tweezers remove the card, reinsert the new card and then reassemble.

The other command to issue is just a "systemctl reboot". this usually does not fix the open file problem, it is how you reboot a Pi from a command line. Its a handy command since we dont have a reset button on the DSKY.

# Reverting VirtualAGC to a Working Version

If an update to the VirtualAGC code base breaks functionality, you will need to revert the changes to the source code on your DSKY and re-compile the software.

* log into you DSKY either locally (via a connected keyboard) or via SSH
* open a terminal and change into the /home/pi/virtualagc directory
* First, check the current git version of the working directory

```bash
pi@AGC:~/virtualagc $ git log -1
commit c6c292eed49f31f2f1c1d0ba295ae170fefd5a66
Author: Ron Burkey <rburkey2005@earthlink.net>
Date:   Fri Oct 12 10:53:14 2018 -0500
 
    Changed the yaYUL switches for building Validation-hardware-simulation,
    to correspond to what's needed for conversion of the binary to Verilog.
pi@AGC:~/virtualagc $
```
Lookup the desired version on GitHub, copy the long hash to the clipboard. Last known "good" version for DSKY is https://github.com/virtualagc/virtualagc/commit/4abd659b9bc2fb062a6cb1da3798071d8d75d962 (used since SW version DSKY 2.0).

```bash
pi@AGC:~/virtualagc $ git reset --hard 4abd659b9bc2fb062a6cb1da3798071d8d75d962
HEAD is now at 4abd659b Added the --gunmetal option to piDSKY2.py.
pi@AGC:~/virtualagc $
```


