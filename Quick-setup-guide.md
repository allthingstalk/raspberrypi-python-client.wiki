# Quick Start with Raspberry Pi, Grove Pi & SmartLiving
Connecting a Pi with a GrovePi shield to SmartLiving in 4 steps.


Follow these steps to quickly get you going:

1. Install the latest [RASPBIAN Wheezy]( http://www.raspberrypi.org/downloads/) version. Instruction on how to install the image on an SD card can be found here: http://www.raspberrypi.org/documentation/installation/installing-images/README.md
2. Log in on your RPI using the console via SSH
3. Install all prerequisites for the Smartliving environment and the GrovePi:
   1. in SSH, from the pi home directory, get the code:   
`git clone https://github.com/allthingstalk/raspberrypi-python-client`
   2. go to the directory raspberrypi-python-client:   
`cd raspberrypi-python-client`
   3. setup the GrovePi shield:  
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
      1. Go back to SSH and from the home directory go to the raspberrypi-python-client directory:  
`cd raspberrypi-python-client`
      2. edit the default demo file:  
`sudo nano Shield_Demo.py`
      3. Insert your DeviceId, ClientID and ClientKey
      4. Save the document: press Ctrl+X
   3. Connect a push button on D2 and a LED on D4
   4. Run the default demo file:  
`sudo python Shield_Demo.py`

If everything went ok, you should see some lines appearing in the shell and a change in the SmartLiving platform (on the details page of the asset) each time you press the button. You can turn the LED On/OFF using the widget associated with  the LED asset under your device in the Smartliving platform.

# troubleshooting
If nothing is happening, you can try the following things:

## Verify if you have the correct python version
In your SSH session, run the command `python` This will start a python shell that displays the version nr. It should be: `Python 2.7.3` or higher. To exit python, press Ctrl+x.  
If you get an error messages or it's a lower version number, then you should re-install python. You can do this with the following commands.
```shell
sudo apt-get -y install python-dev
sudo apt-get -y install python-pip
```
## Check if the Blinking-LED demo works
You can run the the 'blinking-LED' demo included with the Grove library to verify that shield is working as expected. It uses a LED connected to the same pin as the SmartLiving demo, so you can leave the hardware in the same place.  To start this demo:

1. go to the directory that contains the demo, so from the home directory, do:   
`cd raspberrypi-python-client/GrovePi/Software/Python`
2. run the demo:
`sudo python ./grovepi_blink.py`  (In some versions of the library, the demo is called 'grove_led.py')
3. Press Ctrl+C to stop the demo
