# Circuit Diagram
## Power Supply Section
![Powser Supply Block](https://github.com/freeDSP/freeDSP-OCTAVIA/blob/main/SOURCES/Documents/Figures/Block_PSU.png?raw=true)

This Board uses only a single-power DC12V wall supply. (2.1mm Center Pin Positive)
A power line choke FL1 has been provided to reduce the common mode noise effects. Q7 has provided reverse voltage protection. The power ON/OFF anti-pop mute driver circuit was controlled with the mains power switch SW2. The "MUTE" line drives a solid-state audio output muting circuits. SW3 is the dedicated power switch for the Raspberry-Pi. An U6 generates a timing of power-on-delay and shutdown-delay. this circuit controls U5 Raspberry-Pi +5V SMPS block.

The Other Embedded power rails are as follows...
* IC1 for Digital block +3.3V SMPS
* U3 as an Analog +5V series regulator
* U7 as an Analog +3.3V series regulator
* U8 SMPS for -5V negative power supply

## Power Status Indicator
![Power Status Indicator Cuircuit](https://github.com/freeDSP/freeDSP-OCTAVIA/blob/main/SOURCES/Documents/Figures/Block_PowerStatusLED.png?raw=true)

An RGB LED is provided. Using only the Vf difference and resistors to switch the colors.
