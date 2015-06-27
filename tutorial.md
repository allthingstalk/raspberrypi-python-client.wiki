# Tutoral
This page contains a complete dissection of the included template script to inform you on all the steps required to hook up your own python script to the IOT platform. It explains all the functionality available in the libraries together with some sample code.

## what's not included
This tutorial doesn't include anything about how you should set up your pins. This can be different, depending on the technique that you selected: a grove shield or not.  For more information about this procedure, go to the how-to about [modifying the included template script](Modify-the-template-script).

## Setting up the connection
Lets start with setting up the connection with the IOT platform. Here are the relevant bits of code:

```python
import allthingstalk_arduino_standard_lib as IOT             #provide cloud support
...
IOT.connect()
#create the assets
IOT.subscribe()                   #starts the bi-directional communication
```
In the first statement, we add the IOT library to the script. The module is imported under the name 'IOT', so all of it's globals and functions can be reached by prepending 'IOT.'  
Next up, we create a connection to the http server part of the IOT platform. If you don't specify a parameter, the 'connect' function will use the default http server, but you can pass along a string here if you want to connect to another server (which will be very rare). We call this function so that the assets can be added in the next step. See [creating assets](#creating-assets) for more info.  
Finally, the 'subscribe' function is called to start listening for incoming commands from the IOT platform.  FYI: your device receives commands/data from the cloud through mqtt.  

## declaring the device
The IOT module is not able to automatically create new devices. You should manually create a new device on the makers website of the IOT platform and paste the generated id in the following code snippet.

```python
IOT.DeviceId = "YourDeviceIdHere"
```
## Creating assets
Next up: we need to create all the assets (actuators/sensors) that are used on our device and which should be available on the IOT platform. Here are the relevant bits of code:

```python
sensorName = "Button"            					
sensorPin = 2    

actuatorName = "Diode"
actuatorPin = 4

IOT.conIOT.connect()
IOT.addAsset(sensorPin, sensorName, "Push button", False, "boolean")
IOT.addAsset(actuatorPin, actuatorName, "Light Emitting Diode", True, "boolean")
IOT.subscribe()  
```
In the top section of this snippet, the asset pin numbers and their names are first declared. These are globals so that they can be used in other parts of the script besides creating the assets (sensors and actuators). The pin number is also used to uniquely identify each asset in the cloud platform (it's an id). In this example, we use the actual pin numbers as used on the device for an identifier, but this doesn't have to be the case. You can use other numbers as identifiers, as long as they are unique within your script. This can be useful, for instance to hook up multiple i2c sensors/actuators on the same pin.    
To make the assets available in the IOT platform, you call 'IOT.AddAsset'. This will either create the asset or update it. So every time you call this function, any previous asset information in the IOT platform will be overwritten.   
Parameters for AddAsset are: 

1. the pin number of the asset. This value should be unique within your script for each asset. The id of the device will be prepended to this value in order to make the id unique in the platform.
2. the name of the asset. This is a string.
3. a description for the asset, also a string.
4. True: the asset is an actuator (it can both send and receive values to/from the IOT platform). False: the asset is a sensor (it can only send values to the IOT platform).
5. the type of the value that the asset produces/accepts. This can be: integer, double, boolean, string, DateTime (in [ISO 8601 format](http://en.wikipedia.org/wiki/ISO_8601)), TimeSpan (for allowed formats, see [here](http://msdn.microsoft.com/en-us/library/se73z7b9%28v=vs.110%29.aspx))

Be careful: if you manually change the name, description or type information on the website, calling this function will overwrite these manual changes. So it's best to update this information from within your script if you decide to dynamically manage the assets.

I've re-included the 'connect' and 'subscribe' function calls in this snippet because all your assets should be created between these 2 statements. Once 'subscribe' has been called, you can no longer add any assets.

## Using assets
### Send data

```python
#main loop: run as long as the device is turned on
while True:
    if grovepi.digitalRead(sensorPin) == 1:
        if sensorPrev == False:
            print(sensorName + " activated")
            IOT.send("true", sensorPin)
            sensorPrev = True
    elif sensorPrev == True:
        print(sensorName + " deactivated")
        IOT.send("false", sensorPin)
        sensorPrev = False
    sleep(.3)
```
This is a very basic code example for the main body of the script. It will periodically (every 0.3 seconds) read a digital value from the input pin and send it to the IOT platform.  The main loop waits for at least 0.3 seconds before sending a new value so that we don't flood the system with too many values. 

'Device.Send' is the function responsible for sending the value to the IOT platform. It takes 2 parameters: the value that needs to be sent, as a string and the pin number of the asset for which we are sending a value.  This can be a sensor or an actuator. Why send the value as a string? Well, primarily because the platform always expects a string, no matter what the actual data type of the value is.

The variable 'sensorPrev' is used to make certain that we only send a value to the IOT platform whenever the pin has actually changed. If we don't use that extra variable, then we would send a new value every time that the loop executes. Although that is possible and sometimes even desirable (a continuous temperature reading for instance), in this case, we don't want that. Hence the extra filter.

### receive data

```python
#callback: handles values sent from the cloudapp to the device
def on_message(id, value):
    if id.endswith(str(actuatorPin)) == True:
        value = value.lower()                        	#make certain that the value is in lower case, for 'True' vs 'true'
        if value == "true":
            grovepi.digitalWrite(actuatorPin, 1)
            IOT.send("true", actuatorPin)                #provide feedback to the cloud that the operation was succesful
        elif value == "false":
            grovepi.digitalWrite(actuatorPin, 0)
            IOT.send("false", actuatorPin)               #provide feedback to the cloud that the operation was succesful
        else:
            print("unknown value: " + value)
    else:
        print("unknown actuator: " + id)
IOT.on_message = on_message
```
In order to receive data from the IOT platform, we use a callback function. This has to be attached to the module by assigning a function to the global variable 'IOT.on_message' as is done in the very last line of the code snippet above.

The callback function itself will check if the id of the topic ends with one of the actuator pin numbers that your device supports. If this is the case, the value is converted into something that can be understood by the pin and is then sent to it.  In the example above, the actuator is a boolean, so we need to send either 1 or 0 to the pin. But the IOT platform will always send over a string value. To convert this to 1 or 0, the 'if' statement is used to check the content of the received value.  As it's always possible to get 'True', 'TRUE' or 'true', we first convert to value to lower case, which is easier to compare against.

After the value is written to the pin, we also want to let the IOT platform know that the value was correctly processed. Which is done by calling 'IOT.send'. This step is strictly speaking not required, but it improves the functionality of your device by providing feedback. This way, you can check the current value of the actuator from anywhere.