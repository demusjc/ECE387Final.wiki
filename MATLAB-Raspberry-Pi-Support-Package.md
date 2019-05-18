While many utilize the Raspberry Pi via Python packages and interaction with its installed Linux OS, MATLAB offers an alternative approach with its own support package. The Raspberry Pi is traditionally interfaced remotely with the RPi unit connected to an external PC with a USB cable. The option exists to download a standalone program onto an RPi through the use of the Matlab coder. Supported Simulink packages are compiled into a C language with all necessary header files before being deployed to the Raspberry Pi.

To install the Raspberry Pi OS that is compatible with MATLAB, multiple approaches are availabe (including installation of the OS directly onto an SD Card). However, this implementation makes use of the NOOBS package installing the full standard Raspbian OS kernel onto a formatted SD Card. With support files uploaded via the NOOBS package to the SD card, the RPi then installs the traditional OS. With Raspbian installed, the Matlab Support Package works to upload the required libraries (including wiringPi 

![RPi](https://github.com/demusjc/ECE387Final/blob/master/rpi.jpg)

