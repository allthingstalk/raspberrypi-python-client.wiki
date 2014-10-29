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
Finally, the 'subscribe' function is called to start listening for incoming commands from the IOT platform.  Your device receives commands/data from the cloud through mqtt.  

## Creating assets