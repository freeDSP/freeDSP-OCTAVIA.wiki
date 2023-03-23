# Circuit Design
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
Indicates the power status of Raspberry-Pi and the Audio Muting functions.

![Power Status Indicator Cuircuit](https://github.com/freeDSP/freeDSP-OCTAVIA/blob/main/SOURCES/Documents/Figures/Block_PowerStatusLED.png?raw=true)

 An RGB LED is provided. Using the Vf for switching the colors.

## Amanero Combo384 USB-I2S Interface Slot
This slot is I<sup>2</sup>S Input provided for USB-Audio Source.

![Amanero Input CIrcuitt](https://github.com/freeDSP/freeDSP-OCTAVIA/blob/main/SOURCES/Documents/Figures/Block_AmaneroCombo384Slot.png?raw=true)

You will find various Amanero-compatible USB-Audio Interface boards at Ali-Express. Such as follows...

| Board Type  | Picture |
| ------------- | ------------- |
| Amanero Combo384 (Original)|![Amanero Combo384 Slot](https://github.com/freeDSP/freeDSP-OCTAVIA/blob/main/SOURCES/Documents/Figures/amaneo.jpg?raw=true?raw=true)  |
| xMOS Only  |![xMOS ONLY](https://github.com/freeDSP/freeDSP-OCTAVIA/blob/main/SOURCES/Documents/Figures/xmos.jpg?raw=true)|
| xMOS + CPLD |![xMOS + CPLD](https://github.com/freeDSP/freeDSP-OCTAVIA/blob/main/SOURCES/Documents/Figures/xmos2.jpg?raw=true)|
| BRAVO Chip (A) |![](https://github.com/freeDSP/freeDSP-OCTAVIA/blob/main/SOURCES/Documents/Figures/bravo.jpg?raw=true)|
| BRAVO Chip (B) |![](https://github.com/freeDSP/freeDSP-OCTAVIA/blob/main/SOURCES/Documents/Figures/Brovo2.jpg?raw=true)|

If the DSD stream comes, the mute function should be activated.

## Raspberry-Pi 40P Slot
![Raspberry-Pi Slot](https://github.com/freeDSP/freeDSP-OCTAVIA/blob/main/SOURCES/Documents/Figures/Block_RaspberryPiSolot.png?raw=true)

A debug header for the serial console is provided. Use the TTL-232R-3V3 an FTDI USB-UART Cable for this purpose.

# Source Select Switch
An AUX-ADC was used for this purpose. Tapped Voltage divider and rotary switch make a digital look and feel, but the actual source selection should have been done with ADC value stabilization and applied the "look-up-table" processing for driving the MUX prepared for the Audio source selection. There are 5 levels of this control voltage.

