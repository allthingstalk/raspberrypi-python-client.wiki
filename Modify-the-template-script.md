## download the template
The first thing to do is get all the code from the github library. You can download it from [here](https://github.com/allthingstalk/gif_python/archive/master.zip). Copy the contents of the zip into your python development directory.  
For this how-to, we are going to use the template script called 'ATT_RPI_Shield_Demo.py', so make a copy of the file and rename it to your new project. This version of the template works with the [grove shield](http://www.dexterindustries.com/GrovePi/) which allows you to easily connect sensors and actuators. There's also a version of the template that works directly with the RPI's pins. That template is called 'ATT_RPI_NoShield_Demo.py'.   
Now lets open the script: double click on it, which should open your favorite python development environment.

## Specify your credentials
The first thing to do is fill in your client id & key.  Find the following lines in the script:

```python
IOT.ClientId = "YourClientIdHere"
IOT.ClientKey = "YourClientKeyHere"
```
Fill the empty strings with the values that you found on the 'makers' version of the IOT website. These values can be found in your account details. Alternatively, they are also depicted in the details page of every device.  

[insert picture here]

## Your device id
The next thing you need is a device id. The script won't automatically create a device in the platform, you'll need to do this manually. Just go to the devices tab on the makers version of the IOT site and press on the button labeled 'Create'. Provide a name and optional description for the device and again press 'Create'.   This will bring you on the details page of the newly created device.   
The device Id can be found in the upper right corner of the details page underneath the label 'Device Id'. Select this value, copy it and paste it in your script between the string quotes in the line depicted below. 

```python
IOT.DeviceId = "YourDeviceIdHere"
```

## define your sensor and actuator

In the final step of this how-to we will prepare your sensor and actuator. The template script uses 1 sensor and 1 actuator. More details on how to change this can be found in the [tutorial](tutorial) and the how-to for [adding new actuators](add-new-actuators).  
The template script uses an actuator connected to digital pin 4 and a sensor connected to analog pin 2. If you want to change this, replace the correct pin numbers in the following lines:

```python
sensorPin = 2
actuatorPin = 4
```

Be aware that if you change the actuator and/or sensor to an analog pin that you will also have to change the way that values are read and sent from/to the pins. This happens in the following lines of code:
```python
grovepi.digitalWrite(actuatorPin, 1)
... 
grovepi.digitalWrite(actuatorPin, 0)
...
if grovepi.analogRead(sensorPin) == 1:
```

## Done
And that's it! you are ready to run your script. Have fun...