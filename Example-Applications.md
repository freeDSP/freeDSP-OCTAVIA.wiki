# 3way Crossover Channel Divider
## Overview 

This project divides stereo input sources into LF, MF, and HF output. Additional FIll-Range output is provided. 

## Controls
* Master Volume 
* Gain Trim (Full Range Output)  
* Gain Trim (Woofer Output, 48dB/oct, Linkwitz-Riley)  
* Gain Trim (Mid Range Output, 48dB/oct, Linkwitz-Riley)  
* Gain Trim (Tweeter Output, 48dB/oct, Linkwitz-Riley)  

## Indicators
* LED(Red) -0.45dB FS
* LED(Green) -26dB FS

## Input Sources
* Raspberry-pi
* Amanero Combo384 or Compatibles
* S/PDIF Coax
* S/PDIF Optical
* RCA Analog

## Output
1. Tweeter
1. MidRange
1. Wooffer
1. Full Range Analog
* S/PDIF Optical



## Schematic Diagram
![3way Crossover SigmaStudio Schematic](https://github.com/freeDSP/freeDSP-OCTAVIA/blob/main/SOURCES/Documents/Figures/DSP-Schematic_3wayCD_GainTrim.gif?raw=true)

## SigmaStudio Project File
[https://github.com/freeDSP/freeDSP-OCTAVIA/raw/main/SOURCES/SigmaStudioProj/DSP-OCTAVIA_3wayCrossover.dspproj](https://github.com/freeDSP/freeDSP-OCTAVIA/raw/main/SOURCES/SigmaStudioProj/DSP-OCTAVIA_3wayCrossover.dspproj)