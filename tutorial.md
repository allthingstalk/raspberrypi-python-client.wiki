# Tutoral
This page contains a complete dissection of the included template script to inform you on all the steps required to hook up your own python script to the IOT platform. It explains all the functionality available in the libraries together with some sample code.

## Setting up the connection
Lets start with setting up the connection with the IOT platform. Here are the relevant bits of code:

```python
import ATT_IOT as IOT             #provide cloud support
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
sensorId = "1"    

actuatorName = "Diode"
actuatorId = "2"

IOT.conIOT.connect()
IOT.addAsset(sensorId, sensorName, "Push button", False, "bool")
IOT.addAsset(actuatorId, actuatorName, "Light Emitting Diode", True, "bool")
IOT.subscribe()  
```
In the top section of this snippet, the asset id's and their names are first declared. These are globals so that they can be used in other parts of the script besides creating the assets (sensors and actuators). Make certain that you select id's for your assets that are unique within your script. Usually, you start at '1' and increment for each asset.   
To make the assets available in the IOT platform, you call 'IOT.AddAsset'. This will either create the asset or update it. So every time you call this function, any previous asset information in the IOT platform will be overwritten.   
Parameters for AddAsset are: 

1. the local id of the asset. This value should be unique within your script for each asset. The id of the device will be prepended to this value in order to make the id unique in the platform.
2. the name of the asset. This is a string.
3. a description for the asset, also a string.
4. True: the asset is an actuator (it can both send and receive values to/from the IOT platform). False: the asset is a sensor (it can only send values to the IOT platform).
5. the type of the value that the asset produces/accepts. This can be: int, float, bool, string, DateTime (for allowed formats, see [here](http://msdn.microsoft.com/en-us/library/system.datetime.parse%28v=vs.110%29.aspx#StringToParse)), TimeSpan (for allowed formats, see [here](http://msdn.microsoft.com/en-us/library/se73z7b9%28v=vs.110%29.aspx))

Be careful: if you manually change the name, description or type information on the website, calling this function will overwrite these manual changes. So it's best to change this information from within your script if you decide to dynamically manage the assets.

I've re-included the 'connect' and 'subscribe' function calls in this snippet because all your assets should be created between these 2 statements. Once 'subscribe' has been called, you can no longer add any assets.