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