# Placing your Devices

Sensors can be placed quite a long distance away from the Raspberry Pi. 

The sensor nodes with the large antenna have quite a good range, and nodes with smaller radios can be placed in close proximity to them. They will still connect, due to the mesh networking capabilities of the radio system. 

Even though they may be too far away to communicate directly with the controller (RPi), they will 'attach' to the longer range node, and communicate through it.

The picture below shows the Arduino shield with PIR sensor, LED and radio connnected:
<img src="https://user-images.githubusercontent.com/2610460/193000970-6a1c6d0b-0ba3-4c17-8c8b-8a6cf52310ca.jpeg" width="700" height="500">

The Raspberry Pi shield is installed per the below picture:

<img src="https://user-images.githubusercontent.com/2610460/193015892-f3e18e78-cd16-4df6-8738-843fadcec4c3.jpeg" width="700" height="500">
    
**1. Connecting the radios:**

  The radio port on the Arduino shield is labelled. Plug the radio in with the antenna away from the board.
  
  On the Raspberry Pi, plug the radio in with the antenna toward the inside of the case.

**2. Connecting the devices:**
  
**DHT22 Temp/Humidity sensor:**

![DHT22-PinOut](https://user-images.githubusercontent.com/2610460/186993979-1662ce12-35d3-4ad4-bd32-f3511e1f56d4.png)

The Temperature/Humidity sensor port on the shield is labelled. Plug the sensor in facing outward.

**RGB LED ring light:**

![LEDBack](https://user-images.githubusercontent.com/2610460/187070205-6c5e489b-4028-4718-8604-2b89d5e2a326.jpg)

The LED port on the shield is labelled, plug the LED in facing outward. Connecting wires are pre-soldered onto the LED ring.

a: Connect the **VCC** pin to **5v**

b: Connect the **DIN** pin on the LED to **OUT** on the shield

C: Connect the **GND** pin to **GND**

**Motion Sensor**

![image](https://user-images.githubusercontent.com/2610460/190857773-ea7b1b7f-2a08-4aad-bdc9-7fdd4c7fce28.png)

The motion sensor port is labelled on the shield, plug the sensor in facing outward.

