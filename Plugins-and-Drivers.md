After installing the correct linux distro, install the NIDAQ driver (located in the downloads folder) and boost version 1.45 (also located in downloads). You will also need to install gtkmm-2.4 which is not available in the official CentOS repositories but is available on RPMforge. To install RPMforge see here: http://wiki.centos.org/AdditionalResources/Repositories/RPMForge

Then you can install gtkmm-2.4 using

     yum list *gtkmm24*



Following these installations, run the mwl_scope nidaqmx test program (in the downloads file), which should build and run fine on test machine.

Then install the newest GCC:

     wget http://people.centos.org/tru/devtools-2/devtools-2.repo -O /etc/yum.repos.d/devtools-2.repo
     yum install devtoolset-2-gcc devtoolset-2-binutils
     yum install devtoolset-2-gcc-c++ devtoolset-2-binutils