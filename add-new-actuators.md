# add new actuators
So, how do you extend your sketch so that it can use extra actuators?  Let's do the exercise and add an actuator that sends/receives integer values.

## define the actuator id

First thing to do is add an id for your actuator.  The template script already has 2 assets predefined, so your new actuator will have the id '3'. To do this, put the following line somewhere at the top of your script:
```python
actuator2Id = "3"
```
By convention, a number is used, but as the value is a string, it's allowed to use any free-form text. It's best though, not to use any spaces, tabs or newlines.  

## set up the pin
For the grove shield, no matter if it's an actuator or sensor, we will also have to set up the pin correctly. You can do this like so:

```python
actuator2Pin = 4
grovepi.pinMode(actuator2Pin ,"OUTPUT")
```

## add the actuator to the IOT platform

## extend the callback function