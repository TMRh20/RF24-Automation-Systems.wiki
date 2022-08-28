# Placing your Devices

The kits come with two high powered radio modules with a large antenna attached. These radios can communicate from about 500m-1000m, so your device(s) using these radios can be placed quite a distance away from the master node that also uses one of these radios. If additional nodes with shorter range radios are placed in close proximity to the device(s) with the larger radio attached, they will still be operational due to the mesh networking capabilities of the radio system. Even though they are too far away to communicate directly with the controller (RPi), they will 'attach' to the longer range node, and communicate through it.

**1. Connecting the radios:**

  Scroll down at https://nrf24.github.io/RF24/ to see the pin connection diagram for connecting the radios

**2. Connecting the devices:**
  
**DHT22 Temp/Humidity sensor:**

![DHT22-PinOut](https://user-images.githubusercontent.com/2610460/186993979-1662ce12-35d3-4ad4-bd32-f3511e1f56d4.png)

a: Connect the **VCC** pin to **5v**

b: Connect the **DATA** pin to **pin 6**

c: Connect the **GND** pin to **GND**

**RGB LED ring light:**

![LEDBack](https://user-images.githubusercontent.com/2610460/187070205-6c5e489b-4028-4718-8604-2b89d5e2a326.jpg)

a: Connect the **VCC** pin to **5v**

b: Connect the **DIN** pin to **pin 5**

C: Connect the **GND** pin to **GND**




