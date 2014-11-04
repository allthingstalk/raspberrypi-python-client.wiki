# Quick Start with Raspberry Pi, Grove Pi & SmartLiving
Connecting a Pi with a GrovePi shield to SmartLiving in about 10 steps.

![RPI and Grove shield](https://lh3.googleusercontent.com/S4iRlPu5HmHdaDM_R8nGdPnIHEGForqAxUKpVAo_GTttGRRcUeF7YEJ5VHl8EoC_5f191NHHhuHBGo8nE11cgI8-A5kKel1YcFspVyzuZzx9r3kBbQWAYY0yeU_FKI5OWA)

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
4. Run your first demo:
   1. Create a device on the SmartLiving platform
      1. Make certain that you have an account on the SmartLiving platform, go to the website and log in.
      2. Go to the 'Devices' page
      3. Press on the button 'Create device'
      4. Provide a name and description
      5. Find the DeviceId, ClientId and CLientKey on the details page of the newly created device. You'll need them in the next step.
   2. Modify the demo App
      1. Go back to SSH and from the home directory go to the gif_python directory:  
`cd gif_python`
      2. edit the default demo file:  
`sudo nano ATT_RPI_Shield_Demo.py`
      3. Insert your DeviceId, ClientID and ClientKey
      4. Save the document: press Ctrl+X
   3. Connect 
   4. Run the default demo file:  
`sudo python ATT_RPI_Shield_Demo.py`


