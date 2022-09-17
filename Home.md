# RF24-Automation-Systems

See https://tmrautomation.myshopify.com/ for products

# Overview

The automation systems are based on open source hardware and software, enabling users to create their own devices from scratch, or purchase pre-configured devices from the online store. The system is based on Raspberry Pi, Arduino, Node-Red and the RF24 Radio Communication Stack by TMRh20. Depending on the radios used, individual nodes can be up to 500-1000m away from the controller (RPi) and the range extends even further when multiple nodes are used, due to the mesh capabilities of the system. 

# Getting Started with the Home Automation Kit:

[Connecting and Placing Everything](https://github.com/TMRh20/RF24-Automation-Systems/wiki/Connecting-&-Placing-Everything)

[Connecting to the Raspberry Pi](https://github.com/TMRh20/RF24-Automation-Systems/wiki/Connecting-to-the-Raspberry-Pi)

[Connecting via an MQTT app](https://github.com/TMRh20/RF24-Automation-Systems/wiki/Controlling-an-LED-via-an-MQTT-app)

# Expanding your network:

Each node is marked with a unique NodeID. When adding additional devices, you need to access the Node-Red admin interface ( http://RPi4:1880 ) and enable the device.

1. Double click the item to be enabled:

![image](https://user-images.githubusercontent.com/2610460/189884365-b0cad6f5-6042-4150-a212-760a9af8b01c.png)

2. Click the 'Disabled' button to enable it.

![image](https://user-images.githubusercontent.com/2610460/189884622-0275e156-8206-485f-ab4d-d13dfc040759.png)


To expand your network, simply let us know which NodeIDs are active on your network, and we can create additional nodes to suit your needs. It is easy to add your own devices as well. Just check out the RF24Ethernet library examples.

# Customizing your interface via Node-Red

Instead of browsing to http://RPi4:1880/ui point your browser at http://RPi4:1880 for the administration interface of Node-Red. From here, you can customize your interface and how it functions. One of the first things to do is give intuitive names to your devices. ie: Instead of LED25, you can rename your device "Hallway LED' etc. You can also customize the dashboard completely, adding gauges, adjusting the charts, and so on.

# Creating your own devices:

Use the Arduino Library Manager to install the [RF24Ethernet](https://nrf24.github.io/RF24Ethernet/) library and its requirements. You can create your own devices very easily using the Arduino platform. Examples are available to get you started.




