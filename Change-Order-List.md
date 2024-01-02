# PCB Design Change from ver1.1 to 1.2 
* Modify the board type conversion method. (Easily convert from Differential Output to Standard version(Unbal))
* Changed D4 connection point. (Ease for I2C header debugging)
* Add an AGND fill plane on the bottom layer.
* No functional change from ver1.1

# PCB Design Change from ver1.00 to 1.1 
* Modify the land of FL1 as ACM9070.
* Add an optional feature for the "YORK" USB Audio/I2C Interface module.  
The YORK module will work as a USB-I2S Audio interface and USBi. It's a physically compatible-sized board with Amanero Combo384.  
![I2C_SelectJumper](https://github.com/freeDSP/freeDSP-OCTAVIA/assets/49838040/01b2932f-918a-4f0c-af50-3efe71b8b6df)  
You can change the I2C routing from RPi to YORK by change connection of JP4 and JP5.
![I2C_selectSchematic](https://github.com/freeDSP/freeDSP-OCTAVIA/assets/49838040/5e7ca850-f62d-49a9-8813-c44fb3c82dbf)  


# Parts Value Change from ver1.00 to 1.01  
* Fixed value and JLPCB part# of R57, and R59.
* No Gerber/Drill/Placement Data Changes.  

# PCB design Change from ver0.33j to 1.00
Version 1.00 Board PCBA Image 
![FreeDSP_OCTAVIA_1v00_JLPCB-Confirming](https://github.com/freeDSP/freeDSP-OCTAVIA/assets/49838040/fe6abf45-750b-4073-8c01-df4a0da402a9)
* Change the RCA-pin jack from model MJ-518A to RCJ-2223. (Upside down of L/R)
* Fixed the muting logic control PCB trace at the USB position.
* Add Connection Jumper R61 between the AGND and DGND. 


# PCB design Change from ver0.2 to 0.33j
Version 0.33j Board PCBA Image 
<img width="993" alt="OCTAVIA_0v33_Board_lPCBA-Layout" src="https://github.com/freeDSP/freeDSP-OCTAVIA/assets/49838040/a96028d0-340d-4e5b-92af-7a56536a1030">
* Change the Board Layers from 2 to 4.
* Change the voltage regulator IC for Analog +5V and +3.3V rails(U3/U7 changed from AZ1117 to LM317)  
  **_Heaksink is not required anymore even if using the 9V Power Supply._**
* Apply new Differential/Balanced Output Driver Circuit.
* Add an Ele-Cap Near the positive power rail decoupling C13.
* Changed the muting logic control design at the USB position.
* Carefully re-designed PCB Analog part traces to increase the Audio performance.

# PCB design Change from ver0.2 to 0.3
Version 0.3 Board Image  
![Version 0.3 Board TOp View](https://raw.githubusercontent.com/freeDSP/freeDSP-OCTAVIA/main/SOURCES/Documents/Figures/FreeDSP_OCTAVIA_0v3_TopVIewPatterns.png)  
Additional two internal layers are used for power distribution and individual signal return grounds.
 Separate channel pair layout and slit regional solid fill design will improve channel separation and decrease distortion performances.  

# PCB design Change from ver0.1 to 0.2
Version 0.2 Board Image  
![Version 0.2 Board TOp View](https://github.com/freeDSP/freeDSP-OCTAVIA/blob/main/SOURCES/Documents/Figures/FreeDSP_OCTAVIA_0v2_PCB-TOPVIEW.jpg?raw=true)

### Recommended Wall Power Adapter  
* Recommended Supply Voltage was changed from DC12V to 7.5V (DC6.5V can be up to 9V, Lower is better to reduce the heat radiation) The consuming current of supply capacity requires 2A or More. (At least 1A or more is required even if without using Raspberry-pi)
Here is an excellent choice.  

![](https://raw.githubusercontent.com/freeDSP/freeDSP-OCTAVIA/25d7f4938b86c9b216145cdb893859bd2877fd9a/SOURCES/Documents/Figures/%E3%82%B5%E3%82%AF%E3%83%AB%E8%A3%BD7v5%E3%82%A2%E3%82%BF%E3%82%99%E3%83%95%E3%82%9A%E3%82%BF2.jpg)

### Parts Vale Changed
* R100, R101, R102, R103 (330R -> 1k) _To dim the LED brightness_
* R7, R33 (1k -> 3.3k) _To expand the range of working power supply voltage
* R76 (4.7k -> 330R) _To decrease the gain_
* SW1, SW7 (PTS645V) _Changed to have a fixing tabs_  

### Circuit Changed
* J13 pin1 net ("+5V" -> "+3.3V") Always on and decreases the position LED brightness
* PCM5012A XSMT control circuit design has changed
* SW1, SW7 (PTS645V) for PCM5012A XSMT control circuit design had changed
* J13 pin1 net ("+5V" -> "+3.3V") _Always on and decreases the position LED brightness_
* Pinout of J8 changed (0V,VCC,SCL,SDA) _To fit the small OLED Display_  
 Intend to use the following kinds of devices. 

 
   Candidate OLED modules...  
![a](https://github.com/freeDSP/freeDSP-OCTAVIA/blob/main/SOURCES/Documents/Figures/OLED_0inchi95.jpg?raw=true#)
![aa](https://github.com/freeDSP/freeDSP-OCTAVIA/blob/main/SOURCES/Documents/Figures/OLED_0inch91.jpg?raw=true)

### Add Parts
* J7 (4pin 2.54mm Header) _Extention header for Power indicator RAGB LED_  
 Anode Common RGB LED will fit for external Power status indicator.  
 ![RGB LED](https://github.com/freeDSP/freeDSP-OCTAVIA/blob/main/SOURCES/Documents/Figures/AnodeCommonRGB-LED.png?raw=true)  
 Pin order is RED - Anode - GREEN - BLUE (Bottom to up) 

* J9 (3pin 2.54mm Header) _Extention header for MP6/MP7 indicator LED_
* D22, D23 (1N4148W) _used for XSMT control citcuit_
* Q32 (AO3401A) _used for XSMT control citcuit_
* R50 (10k) _used for XSMT control citcuit_

### Board Design Changed
* U3, U7 (Thermal Relief Added)
* D3 (Moved between SW2 and SW3)
* C13 moved away from the heat source

