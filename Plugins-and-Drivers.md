**Step 1.** After installing the correct linux distro, install the NIDAQ driver (located in the downloads folder) and boost version 1.45 (also located in downloads). More information on NIDAQ configuration is in the download, under NI-DAQmx 8.0.1 for Linux Configuration Guide.

**Step 2.**You will also need to install gtkmm-2.4 which is not available in the official CentOS repositories but is available on RPMforge. To install RPMforge see here: http://wiki.centos.org/AdditionalResources/Repositories/RPMForge

**3.** Then you can install gtkmm-2.4 using

     yum list *gtkmm24*



**4.** Following these installations, run the mwl_scope nidaqmx test program (in the downloads file), which should build and run fine on test machine.

**5.** Then install the GCC4.4:

     yum install gcc44 ::note that there is no dot

If your computer is like "what gcc?" when you ask "which gcc," then rename your /usr/bin/gcc44 folder as /gcc, and the g++44 folder as /g++. (You may also have to uninstall any other old versions of gcc that are floating around on your computer).

**6.** Configure NIDAQ: make sure you have one of the nidaqmxconfig.txt files (either one or two cards). You will need to edit this file to contain the product type, serial number, bus number, etc of your device. You can find some of this information using

     nilsdev --verbose

And the rest (bus number and dev number) using

     /sbin/lspci -v

You may need to change your device name to Dev1. Look at 

     /sbin/lspci -m

For your output, each device is described on a single line. "Some  of the arguments are positional: slot, class, vendor name, device name, subsystem vendor name and subsystem name (the last two are  empty if  the  device  has no subsystem); the remaining arguments are optional." (From http://manpages.ubuntu.com/manpages/hardy/man8/lspci.8.html). You want your device name listed here to match the line of code in your config file that looks like [DAQmxDevice NAME].

_// getting error -201042 that "device specifications does not match hardware in system. change the device specification to match a device present in your system or change device specification to be less specific. Property: Name. Line number 5." FYI can't figure out how to change the name. also if I put bus type PCI express it doesn't work even tho that's what is listed in nilsdev, but PCIe seems to work??

After editing, do the following to import the edited file:
     
     nidaqmxconfig --import <file name>
