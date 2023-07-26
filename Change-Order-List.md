# PCB design Change from ver0.1 to 0.2
Version 0.2 Board Image  
![Version 0.2 Board TOp View](https://github.com/freeDSP/freeDSP-OCTAVIA/blob/main/SOURCES/Documents/Figures/FreeDSP_OCTAVIA_0v2_PCB-TOPVIEW.jpg?raw=true)

### Recommended Wall Power Adapter  
* Supply Voltage DC12V -> DC6.5V up to 9V (To reduce the heat radiation) The current of supply capacity requires 2A or More.  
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

# PCB design Change from ver0.2 to 0.3
Version 0.3 Board Image  
![Version 0.3 Board TOp View](https://raw.githubusercontent.com/freeDSP/freeDSP-OCTAVIA/main/SOURCES/Documents/Figures/FreeDSP_OCTAVIA_0v3_TopVIewPatterns.png)  
Additional two internal layers are used for power distribution and individual signal return grounds.
 Separate channel pair layout and slit regional solid fill design will improve channel separation and decrease distortion performances.