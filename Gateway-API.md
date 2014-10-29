Note: this library is not yet ready for release!!

This module represents the cloud platform. 

It provides function that enable you to create devices, assets and send values to the IOT platform. Values coming in from the IOT platform to your device can be processed through the callback function.

This module should be used in scripts that work with an xbee in order to provide internet connection to other xbee enabled devices.

## globals
1. CientId: the account id. This identifies you as the owner of the device.
3. ClientKey: the key that accompanies your account. It is used as a security token for http calls.
4. on_message: the callback function that will be called whenever data is sent from the IOT platform to one of the assets on your device.

## functions
`def connect(httpServer="beta.smartliving.io"):`

connect with the http server. This should be the firs call you do before creating any assets.

_parameters:_

1. httpServer: (string) optional, the name of the http server to connect to.

`def addDevice(deviceId, name, description):`

Creates a new device in the IOT platform. The deviceId should be the mac address of the xbee device that connected to the gateway. This function will fail if the device already exists. Use 'DeviceExists' to check if the device needs to be created or not.

_parameters:_

1. deviceId: (string) the id of the device that should be created. This should be a unique value within the IOT platform. Currently, only xbee mac addresses should be used for this value.
2. name: (string) the name that the device should have. This is a free form string.
3. description: (string) a possible description of the device.

returns _True_ if the operation was successful, otherwise it returns _False_.

`def subscribeDevice(deviceId):`

Makes certain that the gateway will receive values from the IOT platform for assets on a device. Call this function if the device already existed on the IOT platform. This function is also called from 'addDevice', so when you create a new device, you don't need to call this function. You can use 'deviceExists' to check if you need to call 'addDevice' or not when a new xbee connects to the gateway.

_parameters:_

1. deviceId: (string) the id of the device that should be created. This should be a unique value within the IOT platform. Currently, only xbee mac addresses should be used for this value.

`def deviceExists(deviceId):`

Checks if the device already exists in the IOT platform. If it doesn't exist, you can create it with the function 'addDevice'.

_parameters:_

1. deviceId: (string) the id of the device that should be created. This should be a unique value within the IOT platform. Currently, only xbee mac addresses should be used for this value.

returns _True_ if the device already exists, otherwise _False_.

`def addAsset(id, deviceId, name, description, isActuator, assetType):`

create or update the specified asset. Call this function after calling 'Connect' for each asset that you want to use.

_parameters:_

1. id: (string) the local id of the asset. For instance '1', or '2'. Each asset should have a unique id within your script.
2. deviceId: (string) the id of the device that should be created. This should be a unique value within the IOT platform. Currently, only xbee mac addresses should be used for this value.
3. name: (string) the name that the asset should have. This is a free form string.
4. description: (string) a possible description of the asset.
5. isActuator: (bool) _True_ if it is possible to send values from the IOT platform to the asset. Use _False_ if it can only measure values and send them to the cloud. Note: actuators can also send values from the device to the IOT platform.
6. type: (string) The value type that the asset works with. Possible values can be: 'int', 'double', 'bool', 'dateTime', 'timeStamp', 'string'

`def subscribe(mqttServer = "broker.smartliving.io", port = 1883):`

Sets up everything for the pub-sub client: create the connection, provide the credentials and register for any possible incoming data.

_parameters:_

1. mqttServer : (string) Optional, the name of the server to connect to.
2. port: (int) Optional, the port number of the server to connect to.

`def send(value, deviceId, assetId):`

send a data value to the cloud server for the asset with the specified id as provided by the IOT platform.

_parameters:_

1. value: (string) the value to send in the form of a string. So a boolean is sent as 'true' or 'false', an integer can be sent as '1' and a fload as '1.1'.
2. deviceId: (string) the id of the device that should be created. This should be a unique value within the IOT platform. Currently, only xbee mac addresses should be used for this value.
3. assetId: (string) the id of the asset to send the value to. This is the local id that you used while creating/updating the asset through the function 'AddAsset' Ex: '1'.