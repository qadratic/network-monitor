# The ESP8266 NodeMCU
Is a low-cost, open-source IoT development board and firmware platform built around Espressif’s ESP8266 Wi-Fi System-on-Chip (typically the ESP-12E module). It pairs a 32-bit Tensilica L106 processor running at 80 MHz (up to 160 MHz) with 4 MB of flash memory, built-in 2.4 GHz 802.11 b/g/n Wi-Fi, and an integrated TCP/IP stack. Designed for rapid prototyping, the board includes a micro-USB port with an onboard USB-to-serial converter (such as CP2102 or CH340), a 3.3V voltage regulator, multiple digital GPIO pins, a single 10-bit analog input, and support for UART, SPI, I2C, and PWM communication. Because it can be easily programmed using the Arduino IDE, PlatformIO, or Lua scripts, it is widely used in smart home automation, wireless sensor networks, and cloud-connected embedded projects.

## Disclamer:
**FOR RESEARCH PURPOSES ONLY**
This project should be used for learning about ESP8266 WiFi module, and the IEEE 802.11 WiFi standard. Run this device on the network you own.

What this device does: <br>
We capture the data frames sent from or AP and analyze the destination MACs to check which devices are currently connected and alert on any new devices.

**Intuition**: I started this project as a IoT hobbyist, trying to learn what can be achieved using the cheapest WiFi module available on the market. I had this NodeMCU laying around and decided to use that. I was always fascinated by the fact that apart from connecting to a WiFi hotspot (client mode) being one (AP mode), there is a third mode which can be used to just stay quiet and listen to the ongoing traffic over the air between different devices. Namely, this is called the 'Monitor' mode.

**Implementation**: The monitor mode on the ESP8266 is called the promiscuous mode. It is enabled with the function:
```cpp
wifi_promiscuous_enable(1);
```

Before enabling the promiscuous mode, we need to provide a callback function which is called by the system itself with the captured frame as its argument.

The key is the implementation of this callback function. To understand the implementation of this function we need to understand the structure of a captured frame. 

The captured frame contains a RX section which is specific to the device (ESP8266 in our case). This section is 12 Bytes and contains signal strength, data rate and other details related to the specific capture.

When we skip over these 12 Bytes, we get to the main IEEE802.11 frame in which we are interested in. 
This part contains the MAC header followed by a data stream, which is encrypted and not useful for our purpose.

However, the MAC header is an information packed section which contains the frame type, AP MAC, source and destination MAC and so on. We will use this to check which MACs are receiving data from our AP.

refer: https://www.geeksforgeeks.org/computer-networks/ieee-802-11-mac-frame/

Code implementation: https://github.com/qadratic/network-monitor

## Major learnings:
```cpp
struct __attribute__((packed))
```
Normally, compilers insert unused "padding" bytes between fields so each variable sits at a memory address divisible by its size (natural alignment), allowing the CPU to read data efficiently. Adding this attribute overrides that behavior and packs every member tightly together.
This behavior increases the size of the C struct, and since each of our struct is size dependent, it messes up the type-casting of the captured frames.

**Pull-up resistor** <br>
A pull-up resistor keeps a digital input pin at a known HIGH state (such as 3.3V or 5V) when a button is not pressed, preventing random "floating" readings. Pressing the button connects the pin to GND, pulling the reading LOW.

**Ring Buffer** <br>
A ring buffer (also called a circular buffer, circular queue, or cyclic buffer) is a fixed-size data structure that treats an array as if its end wraps back around to its beginning. It operates on a First-In, First-Out (FIFO) basis and lets producers and consumers read and write data without shifting elements or repeatedly allocating memory. (Wikipedia).
We use this buffer (queue in our case) to store captured frames for later processing. If we process the frames in the callback function itself it will run longer for each capture and may drop frames.
It is also necessary to create a **MAX_BUFFER_SIZE** to keep memory usage in check.

**Render concept** (inspired from react hooks) <br>
Every change in the state sets the reRender bool, and the loop() renders the screen if reRender is set and then unsets it. This one variable re-renders whole screen but can be divided to render smaller display sections (<divs>).

**Short-comings:** <br>
This device only captures MAC address, on newer devices its difficult to figure out the device model because of randomized MACs.

**Enhancements:** <br>
Target AP is currently hard coded, but it can be configured on runtime by first hosting a server and asking for it.

**In the circuit:** <br>
The circuit is assembled on a breadboard, a 0.96" OLED connected with a button for scrolling.<br>
A buzzer beeps for every new device identified on the network, along with a LED indicator with a 330Ω resistor.<br>
A battery and charging module is also added for portability<br>

![Screen](./docs/images/close-up-screen.jpeg)
![Breadboard](./docs/images/bread-board.jpeg)