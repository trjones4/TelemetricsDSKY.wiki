# Introduction
This quick start guide will get your new DSKY running the Apollo 11 lunar landing playback mission and along the way will provide helpful tips on using your DSKY. As the project user base grows, more guides will be published on advanced topics such as performing your own mission simulations and recording the data for later playback.

# Connections
The Computer in your DSKY that runs the NASA/MIT code is a Raspberry Pi that has a interpreter that reads the NASA core files and MIT instructions and writes the display information to the hardware emulator LCD, it takes the keyboard input from a USB keyboard (DSKY or other) and lights the status lamps. This is the only cost effective way of making multiple DSKYS.

To use your new DSKY, we recommend attaching a keyboard and mouse. While these are not required for normal display operations, they are helpful when first getting the system setup. Any wired keyboard and mouse should work well (if you have them lying around), but we've found this wireless keyboard/touchpad from Logitech works well and avoids ugly wires (smile) 

[Logitech K400 Plus Wireless Keyboard with Touchpad](https://www.amazon.com/Logitech-Wireless-Keyboard-Control-Touchpad/dp/B014EUQOGK/ref=sr_1_1?ie=UTF8&qid=1527523079&sr=8-1&keywords=logitech+k400r)

The Logitech units (and any of their models should work) use a proprietary USB dongle as a transceiver - which works really well. It is also possible to use Bluetooth keyboards and mice with your DSKY - however - these may have limited or no functionality if a failure prevents the operating system from loading the Bluetooth drivers. 

# Power On & Boot
When you apply power to the DSKY/AGC you turn on a Battery or plug in a power source, and it supplies power to the electronics. On the MINI DSKY, there is a USB cable end tucked into the battery compartment. You can look in there, find it, and either plug it into a battery or one of those USB Power Adapters that are everywhere it seems. If you plug in the power, you will see a screen test on the LCD and then the boot sequence is displayed. 

***
**SHUTDOWN WARNING!**  Please read the Shutdown instructions PRIOR to powering on the unit for the first time - failing to shutdown the computer properly may result in damage to the file system
***

On the full size DSKYs, the power switch is on the left side of the rear compartment. There is either a flush mount button or a hole the size of a paper clip diameter. Press the button and hold it in for 1 second or until the screen shows activity. Then stop pressing the button and remove the paper clip. (A ball point pen or toothpick will also work)

A color test pattern will display, then the computer starts loading files as it boots. Eventually, in about a minute, the Pi will be booted up and the background graphic will display. It looks like a DSKY screen but it is just a picture of the DSKY screen set as the desktop background.

You can tell because you have a mouse pointer on the screen. (Obviously the DSKY did not have a mouse pointer.) This is the Pi screen background and you can change it if you want in the screen settings of the Pi. Move the mouse pointer (or touch with the stylus) to the lower edge of the screen and you will see a series of small icons appear - this is the main menu bar.

![DSKY Desktop with menu bar activated](https://github.com/trjones4/TelemetricsDSKY/blob/master/wiki/bottom_menu_bar_active.png)

# Connecting to a WiFi Network
Connecting your DSKY to the Internet is not strictly required for operation, however, future software updates with new features will only be available via direct download from the Internet. Follow these steps to connect your DSKY to a WiFi network.

* From the desktop, move your mouse pointer to the lower left corner to reveal the menu bar (shown below)

![Desktop menu bar active](https://github.com/trjones4/TelemetricsDSKY/blob/master/wiki/bottom_menu_bar_active.png)

* Click the WiFi icon (looks like a fan)
* Your will see a list of all active WiFi access points detected by the DSKY

![Showing available WiFi access points](https://github.com/trjones4/TelemetricsDSKY/blob/master/wiki/show_available_wifi_access_points.jpg)

* Select the desired network (with your mouse or stylus)
* Enter the network password, hit Ok or Enter

![Enter wifi password dialog box](https://github.com/trjones4/TelemetricsDSKY/blob/master/wiki/enter_wifi_password.png)

* Once your DSKY connects to the WiFi network, check the IP address
* Hover the mouse cursor (don't click) for a few seconds, you will see a small window pop up over the icon

![Showing WiFi address details](https://github.com/trjones4/TelemetricsDSKY/blob/master/wiki/bottom_menu_bar_wifi_tooltip.png)

* Check that "wlan0" is associated with your selected network
* Check that "wlan0" is "Configured" and has an IP address (typically of the form 192.168.1.X)

# Running the AGC Simulator + DSKY Display Software
To begin using your DSKY for live or playback operations, you must run the VirtualAGC software that emulates the processor used on each Apollo mission and the DSKY screen display. The software is launched from an icon on the desktop of your DSKY - the icon is disguised as the "COMP ACTY" indicator in the upper left corner labeled "piDSKY2".

![DSKY Desktop with "COMP ACTY' icon for launching AGC simulator](https://github.com/trjones4/TelemetricsDSKY/blob/master/wiki/bottom_menu_bar_active.png)

Double-click (or tap with the stylus) on the "COMP ACTY" icon to launch the DSKY menu that allows you select the Apollo mission to simulate. The "Missions" menu will load with options for running the Virtual AGC simulator with your DSKY. The numbered "Missions" (0-9) will start an interactive Virtual AGC simulation running the software load specific for for either the Command Module (CM) or Lunar Module (LM) on each mission. Selecting one of these interactive mission simulations will require the user to enter the correct commands (nouns and verbs) available for that mission. 

![DSKY main menu for selecting missions ](https://github.com/trjones4/TelemetricsDSKY/blob/master/wiki/dsky_main_menu.png)

Alternatively, you may playback pre-recorded missions which will execute the commands as performed on each mission. On the main menu, you may select playback of the Apollo 11 LM moon landing by selecting "-". To access other playback missions, select "+" for "Other Scenarios", which will bring up the following menu, select either the Apollo 8 Launch, Apollo 11 Launch or Lunar Landing.

![DSKY menu other playback scenarios](https://github.com/trjones4/TelemetricsDSKY/blob/master/wiki/dsky_other_scenarios_menu.png)

# Shutdown & Power Off
The internal Raspberry Pi computer can be properly shutdown using to methods: 1) via the DSKY menu system or 2) using the Linux operating system menu. It is important to properly shutdown the internal computer to avoid corruption of data on the hard drive.

## DSKY Menu Shutdown
To shutdown your DSKY using the main menu, you must first enter the hidden "Maintenance Menu" by hitting the "RSET" key on your DSKY or "R" on your keyboard (lower case "r" is valid as well). This menu is password protected, you will be prompted to type the password: "19697RSET" or "19697R" or "19697r", and then hitting "ENTR" on the DSKY or "Enter" on your keyboard.

![entering the DSKY maintenance menu password](https://github.com/trjones4/TelemetricsDSKY/blob/master/wiki/maint_menu_enter_password.png)

If you enter the password incorrectly, you will see a brief "Permission Denied" message and be returned to the main menu. There is no penalty for incorrect password attempts - so try again :) 

The "Maintenance Menu", shown below, has many options that will be covered in other sections - for now we only care about the "Shutdown" option, #2. 

![DSKY Maintenance Menu](https://github.com/trjones4/TelemetricsDSKY/blob/master/wiki/maint_menu_top.png)

After entering "2", you will be presented with a confirmation question - type "1" to confirm shutdown and the DSKY will power off.

![confirm shutdown via maintenance menu](https://github.com/trjones4/TelemetricsDSKY/blob/master/wiki/maint_menu_confirm_shutdown.png)

