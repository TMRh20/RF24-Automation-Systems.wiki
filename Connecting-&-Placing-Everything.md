# Placing your Devices

Sensors can be placed quite a long distance away from the Raspberry Pi. The sensor nodes with the large antenna have quite a good range, and nodes with smaller radios can be placed in close proximity to them. They will still connect, due to the mesh networking capabilities of the radio system. Even though they may be too far away to communicate directly with the controller (RPi), they will 'attach' to the longer range node, and communicate through it.

**1. Connecting the radios:**

  Scroll down at https://nrf24.github.io/RF24/ to see the pin connection diagram for connecting the radios.

  The larger radios should be plugged into the power modules, and the pins connected per the labels. The VCC pin should connect to a 5v source.

**2. Connecting the devices:**
  
**DHT22 Temp/Humidity sensor:**

![DHT22-PinOut](https://user-images.githubusercontent.com/2610460/186993979-1662ce12-35d3-4ad4-bd32-f3511e1f56d4.png)

a: Connect the **VCC** pin to **5v** or **3.3v**

b: Connect the **DATA** pin to **pin 6**

c: Connect the **GND** pin to **GND**

**RGB LED ring light:**

![LEDBack](https://user-images.githubusercontent.com/2610460/187070205-6c5e489b-4028-4718-8604-2b89d5e2a326.jpg)

a: Connect the **VCC** pin to **5v**

b: Connect the **DIN** pin to **pin 5**

C: Connect the **GND** pin to **GND**




