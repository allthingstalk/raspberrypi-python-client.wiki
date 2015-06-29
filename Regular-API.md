This module represents the cloud platform. 

It provides function that enable you to create assets and send values to the IOT platform. Values coming in from the IOT platform to your device can be processed through the callback function.

## globals
1. CientId: the account id. This identifies you as the owner of the device.
2. DeviceId: the id of the device that you have manually created on the IOT platform.
3. ClientKey: the key that accompanies your account. It is used as a security token for http calls.
4. on_message: the callback function that will be called whenever data is sent from the IOT platform to one of the assets on your device.  
This function should be in the following format:  
`def on_message(id, value):`  
_parameters:_

  1. id: (string) the id of the actuator that receives a new value. This is the global id, as used in the IOT platform. To get the local Id, check the last characters.
  2. value: (string): the value that was sent to the actuator.

## functions
```python
def connect(httpServer="beta.smartliving.io"):
```

connect with the http server. This should be the firs call you do before creating any assets.

_parameters:_

1. httpServer: (string) optional, the name of the http server to connect to.

```python
def addAsset(id, name, description, isActuator, assetType):
```

create or update the specified asset. Call this function after calling 'Connect' for each asset that you want to use.

_parameters:_

1. id: (int) the local id of the asset, usually the pin number, but it can be an arbitrary value. Each asset should have a unique id within your script.
2. name: (string) the name that the asset should have. This is a free form string.
3. description: (string) a possible description of the asset.
4. isActuator: (bool) _True_ if it is possible to send values from the IOT platform to the asset. Use _False_ if it can only measure values and send them to the cloud. Note: actuators can also send values from the device to the IOT platform.
5. type: (string) The value type that the asset works with. Possible values can be: 'integer', 'double', 'boolean', 'dateTime' (for allowed formats, see [here](http://msdn.microsoft.com/en-us/library/system.datetime.parse%28v=vs.110%29.aspx#StringToParse)), 'timeStamp' (for allowed formats, see [here](http://msdn.microsoft.com/en-us/library/se73z7b9%28v=vs.110%29.aspx)), 'string'  
Alternatively, you can define an entire profile definition instead of just the type name. This allows you to declared extra info such as unit, minimum and maximum. It also allows you to declare assets which store complex json objects or arrays. See [profiles](http://docs-dev.smartliving.io/about/profiles/) for more info.

```python
def subscribe(mqttServer = "broker.smartliving.io", port = 1883):
```

Sets up everything for the pub-sub client: create the connection, provide the credentials and register for any possible incoming data.

_parameters:_

1. mqttServer : (string) Optional, the name of the server to connect to.
2. port: (int) Optional, the port number of the server to connect to.

```python
def send(value, assetId):
```

send a data value to the cloud server for the asset with the specified id as provided by the IOT platform.

_parameters:_

1. value: (string, object or list) in case of simple values: the value to send in the form of a string. So a boolean is sent as 'true' or 'false', an integer can be sent as '1' and a fload as '1.1'.  
You can also send an object or a python list with this function to the cloud. Objects will be converted to json objects, lists become json arrays.  The fields/records in the json objects or arrays must be the same as defined in the profile.
2. assetId: (int) the id of the asset to send the value to, usually the pin number. This is the local id that you used while creating/updating the asset through the function 'AddAsset' Ex: 1.