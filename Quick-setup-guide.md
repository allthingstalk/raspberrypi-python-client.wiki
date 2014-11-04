# Quick Start with Raspberry Pi, Grove Pi & SmartLiving
Connecting a Pi with a GrovePi shield to SmartLiving in about 10 steps.

Follow these steps to get you quickly going:

1. Install the latest [RASPBIAN Wheezy]( http://www.raspberrypi.org/downloads/) version. Instruction on how to install the image on an SD card can be found here: http://www.raspberrypi.org/documentation/installation/installing-images/README.md
2. Log in on your RPI using the console via SSH
3. Install all prerequisites for the Smartliving environment and the GrovePi:
   1. in SSH, from the pi home directory, and get the code:   
`git clone https://github.com/allthingstalk/gif_python`
   2. go to the directory gif_python:   
`cd gif_python`
   3. finish installation of the GrovePi shield:  
`sudo bash setupGrovePi.sh`
   4. the RPI will now restart.


Files needed:
ATT_IOT.py
grovepi.py