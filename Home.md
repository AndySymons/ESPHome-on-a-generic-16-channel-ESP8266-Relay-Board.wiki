# Introduction

I bought this unbranded 16-channel relay board with onboard ESP8266 speculatively, hoping that it would work with ESPHome. I am delighted to say that it does. You can program it to operate all 16 relays and provide up to two binary inputs.


![image](https://github.com/AndySymons/ESPHome-on-a-generic-16-channel-ESP8266-Relay-Board/assets/14819812/1e03e46d-773f-4d09-8c75-e16ff369ad23)
_Fig 1. 16-Channel Relay board with ESP8266 processor, as advertised_

# Buying the board

The board can be obtained in many places, such as [AliExpress](https://www.aliexpress.us/item/1005004552957027.html) and [eBay](https://www.ebay.co.uk/itm/394154252739) for around GBP 25 / EUR 30 / USD 33.
 
There are 5V and 12V versions. The 12V version uses 12V relays and has extra components to provide an on-board 5V supply. The 5V version leaves off those components and uses 5V relays. In both cases, the processor sub-board coverts 5V to 3V3. 

The relay board is available without a processor for connection to an external processor (Arduino, Raspberry Pi, etc.), but I am talking about the one with an ESP8266 processor included.  

The board is widely sold but undocumented, so to save you time repeating my reverse-engineering, here’s what to do and an example configuration file. You will need enough skill to solder a header. 

# The on-board processor

The processor is a small sub-board mounted onto the main board by a double header. It has a PCF8574 output multiplexer on the underside of the board to achieve the quota of 16 relays. The PCF8574 is connected to the ESP8266 by I2C interface. The chip and I2C are supported by ESPHome.

![Screenshot 2024-05-13 at 18 16 31](https://github.com/AndySymons/ESPHome-on-a-generic-16-channel-ESP8266-Relay-Board/assets/14819812/7c43b8c3-b66e-4ec4-ab10-6c4ccc06bfa8)
_Fig 2. Detail of processor mounted on board as sold_ 

![ESP8266 16-channel Relay board (1)](https://github.com/AndySymons/ESPHome-on-a-generic-16-channel-ESP8266-Relay-Board/assets/14819812/1a38b0de-4736-4a59-b176-7ce94ac4fe93)
_Fig 3. Underside, showing PCF8574 chip and 3V3 voltage regulator_ 


# Flashing Instructions

### 1. Disconnect the processor sub-board from the relay board. 

### 2. Solder a 6-way header to the right-hand side. 
This will be used to flash the ESPHome firmware to it and then to connect one or two binary sensor inputs if you wish. 

![ESP8266 16-channel Relay board (2)](https://github.com/AndySymons/ESPHome-on-a-generic-16-channel-ESP8266-Relay-Board/assets/14819812/357178de-1c84-4357-b7ee-1dedd7c3d4a6)
_Fig 4. Processor with header soldered on_

### 3. Connect an FTDI adapter to the header pins 
- “3V3” = Vcc (be sure to select 3V3, not 5V, on the FTDI card) 
- “G” = Ground
- “T” = TX (connect to RX)
- “R” = RX (connect to TX). 
Use a spare female-male jumper to connect the BOOT pin “0” (GPIO0)to ground to initiate boot mode. The end pins of the original double female header are GND.

![ESP8266 16-channel Relay board (3)](https://github.com/AndySymons/ESPHome-on-a-generic-16-channel-ESP8266-Relay-Board/assets/14819812/b19761ea-9fda-43b4-b79e-eca75f8807a6)
_Fig. 5 Processor connected to FTDI adapter for flashing_

### 4. Create an initial device config file 
Press "New Device" on the ESPHome dashboard and answer the questions in the usual way.
the device appears on the dashboard.

### 5. Add the custom configuration
Open the file by pressing EDIT in the device box on the ESPHome dashboard. To this initial config file, append the "custom" details from the demo config file in the code section of this repository, which illustrates by example how the PCF8574 chip and I2C are configured. It configures all sixteen relay switches via the PCF8574 chip over i2c, and it provides two input binary sensors: input 1 on GPIO3 (“R”) and input 2 on GPIO2 (“2”), which can be connected to the same header used for flashing. They both have pull-up selected, to be connected to ground to turn on.

### 6. Connect to your computer 
Plug the FTDI USB cable into your computer, thus powering up the FTDI board and the 
processor. 

### 7. Compile and flash 
I generally use ESPHome Web two-step method: (1) download the compiled bin file and (2) install it manually. 
You can use your favourite flashing tool if you prefer. 

### 8. Disconnect the processor from FTDI
Remove the jumper from “0” to ground, and plug the processor back into the relay board. Power that up with 12V or 5v according to the version you have. 

### 9. Auto-discover it with Home Assistant
and set it up as a device. It will appear with two binary sensors (the inputs) and sixteen switches (the relays). Test it! 

# Conversion to a 12-channel board 

I really wanted a 12-channel relay board and had confined space. However, it proved possible to shorten the 16-channel board by sawing off the four relays furthest from the processor. I left enough free board to drill mounting holes in the new corners, so I had to unsolder some overlapping relay pins. 

The removed relays are 1, 2, 15 and 16 according to the board labelling. They have to be renumbered in the config file so that switches 1-12 are now connected to relays 3 to 14, or i2c addresses 02 to 13 respectively. 

![Servant Call Annunciator (1)](https://github.com/AndySymons/ESPHome-on-a-generic-16-channel-ESP8266-Relay-Board/assets/14819812/df249f53-1124-41f4-80c1-a71377485d16)
_Fig 6. Board after cutting back to 12 relays and with an optocoupler added for the inputs_

I later changed the wire wrap for pluggable headers, so that I can still reconnect the FTDI if necessary. 

