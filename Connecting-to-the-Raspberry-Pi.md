# Connecting to the Raspberry Pi
1. The Raspberry Pi will require some configuration to connect to your wifi, or you can plug it in via a LAN cable.
2. For configuration, a keyboard and mouse are required.
3. Once booted up and plugged into a monitor or TV, the RPi setup wizard will appear, where you can set up your WiFi connection.
4. The default username is `pi` and the default password is `raspberrypi` which should be changed by running the command `passwd`
5. Once complete, you should be able to connect to your Raspberry Pi by directing your browser to http://RPi4:1880/ui
6. If that doesn't work, your router might not support hostnames. You can get the IP address of the RPi by running `ifconfig` from the command line:
 
![IpAddress](https://user-images.githubusercontent.com/2610460/186565512-7b64d693-6d2c-436c-b27a-18ea89091427.jpg)

7. Once the IP address has been identified, you can connect via http://your-IP-here:1880/ui
8. The RPi Node-Red interface will display the current temperature and humidity on a chart:

![NodeRedScreen](https://user-images.githubusercontent.com/2610460/187071518-2b5f6207-a0d5-4d19-b75f-84f8251d6926.jpg)

9. The RGB LED can be adjusted, both color and brightness by clicking on a color palette and moving a slider for brightness

![colorPallette](https://user-images.githubusercontent.com/2610460/186566487-856d1504-bb1c-401a-9613-204de499fc32.jpg)