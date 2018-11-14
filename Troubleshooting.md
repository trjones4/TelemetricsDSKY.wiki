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


