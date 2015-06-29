# add new actuators
So, how do you extend your script so that it can use extra actuators?  Let's do the exercise and add an actuator that sends/receives integer values.

## define the actuator

First thing to do is add an id for your actuator.  By default, you use the pin number for this (see [setting up the pin](#set_up_th_pin). But you can use a different number in case you have multiple i2C devices hooked up on the same pin.  
In this section, we also define the name of the new actuator so that it can be used later on when we create the actuator in the IOT platform and so that we can use it in print statements for debugging.  
To do this, put the following lines somewhere at the top of your script:
```python
actuator2Pin = 1
actuator2Name = "your actuator name"
```  
## set up the pin
For the grove shield, no matter if it's an actuator or sensor, we will also have to set up the pin correctly. The pin number was already specified in the previous step, so that's already done. All that's left is define the pinMode. You can do this like so:

```python
grovepi.pinMode(actuator2Pin ,"OUTPUT")
```
This uses analog pin nr 1. Of course, you are free to choose whichever pin you want.

## add the actuator to the IOT platform

Adding the new actuator to the IOT platform is very easy, just add the following line to your script (after the call to 'IOT.connect'):
```python
IOT.addAsset(actuator2Pin, actuator2Name, "your device description", True, "integer")
```
The parameters to the call are this:

1. the id of the actuator as we have declared [above](#define-the-actuator-id). Usually, this is the pin number (most convenient). This value has to be an integer.
2. the name of the actuator. This can be any free form text.
3. a description for the actuator. This can again be any free form text.
4. the boolean value 'true', to indicate that the asset is an actuator.
5. the data type that the actuator expects/produces.  As we are creating an analog actuator, we use the value 'integer'. We could also have used a 'double'.

## extend the callback function

We also need to extend the callback function called 'on_message' so that we can control the actuator from within the IOT platform, for instance through a scenario.  This will be the most work.  
Here's the new bit of code that should be added/replaced in the callback function:
```python
def on_message(id, value):
    if id.endswith(str(actuatorPin)) == True:
        ...
    elif id.endswith(str(actuator2Pin)) == True:
        IOT.analogWrite(actuator2Pin, int(value))
        IOT.send(value, actuator2Pin)
    else:
        print("unknown actuator: " + id)
```
The part that handles the original actuator has been removed to keep it short. The important bit is at the end: the topic id is checked to see if it ends with the newly created actuator id, if so, call 'analogWrite' and pass it the pin nr of the actuator and the new value that the IOT platform has sent to the device. Note that the Actuator2Pin value is converted into a string before comparing it with the end of the id. That's because the full id as returned by the cloud-app is always a string while the pin number is an integer. Also, as analogWrite expects an integer value, we must first convert the new value to an int.   
Finally, the new value of the actuator is sent back to the IOT platform. The last step is strictly speaking not necessary, but it provides useful information back to the IOT platform: it allows you to check the current value of the actuator without actually having to be physically near your device.

## Done
And that's it: your are ready run your script and start to experiment.  Have fun...
