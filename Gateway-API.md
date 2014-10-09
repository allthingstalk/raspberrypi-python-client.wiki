This module represents the cloud platform. 

It provides function that enable you to create devices, assets and send values to the IOT platform. Values coming in from the IOT platform to your device can be processed through the callback function.

This module should be used in scripts that work with an xbee in order to provide internet connection to other xbee enabled devices.

## globals
1. CientId: the account id. This identifies you as the owner of the device.
3. ClientKey: the key that accompanies your account. It is used as a security token for http calls.
4. on_message: the callback function that will be called whenever data is sent from the IOT platform to one of the assets on your device.