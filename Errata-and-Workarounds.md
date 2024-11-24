# For All Version Boards  
**Remove C24 or Change to 100pF**  
To improve the DVDD stability. This modification is recommended for all versions of FreeDSP OCTAVIA.
![Removed C24](https://raw.githubusercontent.com/freeDSP/freeDSP-OCTAVIA/b5518008a602f30be5c252e764e67ffb7d01966c/SOURCES/Documents/Figures/C24Removed.jpg)  
After this modification, DVDD voltage ripple will reduce as below.  
![ComppareC24exist](https://github.com/user-attachments/assets/e6603512-e2f4-4020-89c7-3a559eb6651c)


# Board Version 0.33j
**Add Jumper between AGND and DGND**
- Connect the following points.  
![0v33j_mod_AGNN-DGND](https://github.com/freeDSP/freeDSP-OCTAVIA/assets/49838040/49f829d8-62fd-485d-9f80-e48dc1b363e0)  
_This modification increases the signal-to-noise ratio._  

**Remove Q14 then Jumper between Gate and Drain**
1. Remove Q14 , R49 
2. Solder the wire as follows.  
![0v33j_mod_Q14](https://github.com/freeDSP/freeDSP-OCTAVIA/assets/49838040/c9f820d0-889a-40e1-940e-3f8b2605dab1)

**Change the values**
- R76 change from 560Ω to 1.2kΩ  
- R74 change from 4.7kΩ to 100kΩ  
![0v33j_mod_R74_R76](https://github.com/freeDSP/freeDSP-OCTAVIA/assets/49838040/fad759f1-a3cb-4a8c-a6d1-40d880264d29)


**Add Capacitor on DSPRESET**
- Connect the 10uF on SW2(DSP RESET BUTTON)  
![0v33j_mod_SW7](https://github.com/freeDSP/freeDSP-OCTAVIA/assets/49838040/4b4e3ad2-7b01-4df0-8dbb-856762a14346)  
or mount the 10uF capacitor beside the D21 anode and the DGND plane.     
![0v33j_mod_D21](https://github.com/freeDSP/freeDSP-OCTAVIA/assets/49838040/1fa71107-fb47-41bd-b541-97790f5e3875)

  
  
#
# Board Version 0.1
* **Reverse the Diode D21**  
 Temporary workaround for power-on DSP reset action.  
![Reversed D21](https://raw.githubusercontent.com/freeDSP/freeDSP-OCTAVIA/9d792c8e79713e4cc1553891a0463bd549f55f18/SOURCES/Documents/Figures/Reversed_D21.jpg)

* **Remove the Diode D13**  
 Misunderstand Amanero Combo384's MUTE polarity. (It was active-low)  
![Removed D13](https://raw.githubusercontent.com/freeDSP/freeDSP-OCTAVIA/9d792c8e79713e4cc1553891a0463bd549f55f18/SOURCES/Documents/Figures/Removed_D13.jpg)

* **C13 keep away from U3**  
 To prevent the U3's heat ephemeral.  
![Offset Mounted C13](https://raw.githubusercontent.com/freeDSP/freeDSP-OCTAVIA/9d792c8e79713e4cc1553891a0463bd549f55f18/SOURCES/Documents/Figures/Offset_C13.jpg)  
 Nice to add a heatsink on U3/U7.  
![Heatsink Added](https://github.com/freeDSP/freeDSP-OCTAVIA/blob/main/SOURCES/Documents/Figures/HeatsinkAdded_U3U7.jpg?raw=true)

* **R7, R33 Change the Value to 3.3k ohms**  
 Expand the working supply voltage range from 6.5V to 12V. If you use the power supply voltage less than 9V, you don't need to add a heatsink on the U3/U7.  
![Changed R7, R33](https://github.com/freeDSP/freeDSP-OCTAVIA/blob/main/SOURCES/Documents/Figures/Changed_R7_R33.jpg?raw=true)  

* **R76 Change the value to 330R**  
To reduce the gain of the coaxial S/PDIF receiver amplifier.  
![Change R76 to 330R](https://github.com/freeDSP/freeDSP-OCTAVIA/blob/main/SOURCES/Documents/Figures/ChangeR76.jpg?raw=true)

* **Source Selector Position Indicator LED**  
The J13-pin1 Anode side net was connected to the raspberry-pi's power rail +5V, So the LED does not turn on during the Raspberry-pi is not active. If the LED is turned on, It's too bright to see from the front. The workaround is attached picture (Use the ADC J3 header's pin6 +3.3V instead of the current design)  
![Using 3.3V rail instead of +5V](https://github.com/freeDSP/freeDSP-OCTAVIA/blob/main/SOURCES/Documents/Figures/Source-Position-Indicator-L.jpg?raw=true)


* **Programming Parameter change for 256kbit M95256 EEPROM**  
The code-page size is different from the 25LC1024. So you need to change the "Memory Size" 262144, "Page Size" to 64, and the "N of Address Bytes" equals 2.  
![Change R76 to 330R](https://github.com/freeDSP/freeDSP-OCTAVIA/blob/main/SOURCES/Documents/Figures/Using_M95256_EEPROM.png?raw=true)
