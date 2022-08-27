Nodes can be controlled easily from the web interface, but some may want to use an app.

There are many free apps available that support MQTT and can be used.

Each LED is assigned a unique NodeID for mesh functionality. This identifier is labelled on each device.

To connect to your LED, you need to configure the following in your app:
1. Connect to `RPi4`
2. Publish to topic `led` + `uniqueID` ie: `led25`
3. Send an RGB value in the format `value,value,value` ie: `0,55,0` for a green light


