## download the template
The first thing to do is get all the code from the github library. You can download it from [here](https://github.com/allthingstalk/gif_python/archive/master.zip). Copy the contents of the zip into your python development directory.  
For this how-to, we are going to use the template script called 'ATT_RPI_Shield_Demo.py', so make a copy of the file and rename it to your new project. This version of the template works with the [grove shield](http://www.dexterindustries.com/GrovePi/) for easily connecting sensors and actuators. There's also a version of the template that works directly with the RPI's pins. That template is called 'ATT_RPI_NoShield_Demo.py'.   
Now lets open the script: double click on it, which should open your favorite python development environment.

## Specify your credentials
The first thing to do is fill in your client id & key.  Find the following lines in the sketch:

```python
IOT.ClientId = "YourClientIdHere"
IOT.ClientKey = "YourClientKeyHere"
```

## Your device id

## define your sensor and actuator

## Done
And that's it! you are ready to run your script. Have fun...