# Simple Through for Measurement No Volume Control
## Overview  
This is a special implementation just for measuring performance.  

### Sampling Rate
96kHz

### Controls
* none

### Input Sources (Most Left to CW)
* Raspberry-pi
* Amanero Combo384 or Compatibles
* S/PDIF Coax or Optical
* RCA Analog

### Output
* 0/1
* 16/17
* 32/33
* 40/41
* S/PDIF Optical  
  (All out puts are the same L/R sources)



## Schematic Diagram
![Default SigmaStudio Schematic](https://github.com/freeDSP/freeDSP-OCTAVIA/blob/main/SOURCES/Documents/Figures/DSP-OCTAVIA_JustThru.gif?raw=true)

### SigmaStudio Project File
[https://github.com/freeDSP/freeDSP-OCTAVIA/blob/main/SOURCES/SigmaStudioProj/DSP-OCTAVIA_JustThru.dspproj](https://github.com/freeDSP/freeDSP-OCTAVIA/blob/main/SOURCES/SigmaStudioProj/DSP-OCTAVIA_JustThru.dspproj)

# Simple Through Master Volume Control
## Overview  
This is just a sample project where you can start your design implementation.  

### Sampling Rate
96kHz

### Controls
* Master Volume (AUX0)
* Gain Trim1 (AUX1)  
* Gain Trim2 (AUX2)  
* Gain Trim3 (AUX3)  
* Gain Trim4 (AUX4) 

### Input Sources (Most Left to CW)
* Raspberry-pi
* Amanero Combo384 or Compatibles
* S/PDIF Coax
* S/PDIF Optical
* RCA Analog

### Output
* 0/1
* 16/17
* 32/33
* 40/41
* S/PDIF Optical


## Schematic Diagram
![Default SigmaStudio Schematic](https://github.com/freeDSP/freeDSP-OCTAVIA/blob/main/SOURCES/Documents/Figures/DSP-OCTAVIA_Thru-Trim.gif?raw=true)

### SigmaStudio Project File
[https://github.com/freeDSP/freeDSP-OCTAVIA/blob/main/SOURCES/SigmaStudioProj/DSP-OCTAVIA_Thru-Trim.dspproj](https://github.com/freeDSP/freeDSP-OCTAVIA/blob/main/SOURCES/SigmaStudioProj/DSP-OCTAVIA_Thru-Trim.dspproj)


***
# 3way Crossover Channel Divider with Individual Gain Control
## Overview 

This project divides stereo input sources into LF, MF, and HF output. Additional FIll-Range output is provided. 
Each band output has its gain trimming controls.

### Sampling Rate
96kHz  

### Controls
* Master Volume  (AUX0)
* Gain Trim AUX1 (Full Range Output) 
* Gain Trim AUX2 (Woofer Output, 48dB/oct, Linkwitz-Riley)  
* Gain Trim AUX3 (Mid Range Output, 48dB/oct, Linkwitz-Riley)  
* Gain Trim AUX4 (Tweeter Output, 48dB/oct, Linkwitz-Riley)  

### Indicators
* LED(Red) -0.45dB FS
* LED(Green) -26dB FS

### Input Sources
* Raspberry-pi
* Amanero Combo384 or Compatibles
* S/PDIF Coax
* S/PDIF Optical
* RCA Analog

### Output
* Tweeter (0/1)
* MidRange (16/17)
* Woofer (32/33)
* Full Range Analog (40/41)
* S/PDIF Optical



## Schematic Diagram
![3way Crossover SigmaStudio Schematic](https://github.com/freeDSP/freeDSP-OCTAVIA/blob/main/SOURCES/Documents/Figures/DSP-Schematic_3wayCD_GainTrim.gif?raw=true)

### SigmaStudio Project File
[https://github.com/freeDSP/freeDSP-OCTAVIA/raw/main/SOURCES/SigmaStudioProj/DSP-OCTAVIA_3wayCrossover.dspproj](https://github.com/freeDSP/freeDSP-OCTAVIA/raw/main/SOURCES/SigmaStudioProj/DSP-OCTAVIA_3wayCrossover.dspproj)



***
# 3way Crossover Channel Divider with Delay Control
## Overview 

This project divides stereo input sources into LF, MF, and HF output. Additional FIll-Range output is provided. 
Woofer's gain and delay time are fixed. Midrange and Tweeter have their gain and delay time control.

### Sampling Rate
96kHz  

### Controls
* Master Volume (AUX0)
* Midrange Delay Time Trim (AUX1) _max 32 samples_ 
* Midrange Gain Trim (AUX2)  
* Tweeter Delay Time Trim (AUX3)  _max 32 samples_  
* Tweeter Gain Trim (AUX4)  

### Indicators
* LED(Red) -0.45dB FS
* LED(Green) -26dB FS

### Input Sources
* Raspberry-pi
* Amanero Combo384 or Compatibles
* S/PDIF Coax
* S/PDIF Optical
* RCA Analog

### Output
* 40/41 Tweeter (HPF, 48dB/oct, Linkwitz-Riley)
* 32/33 MidRange (BPF, 48dB/oct, Linkwitz-Riley)
* 16/17 Wooffer (LPF, 48dB/oct, Linkwitz-Riley)
* 0/1 Full Range Analog
* S/PDIF Optical (Full Range)

### Features
* Low-end compensation type Parametric EQ (for Linkwitz EQ)

## Schematic Diagram
![3way Crossover SigmaStudio Schematic](https://github.com/freeDSP/freeDSP-OCTAVIA/blob/main/SOURCES/Documents/Figures/3way-CD_Delay_Gain_Trim.gif?raw=true)

### SigmaStudio Project File
[https://github.com/freeDSP/freeDSP-OCTAVIA/blob/main/SOURCES/SigmaStudioProj/DSP-OCTAVIA_3wayCrossover_DelayTrim.dspproj](https://github.com/freeDSP/freeDSP-OCTAVIA/blob/main/SOURCES/SigmaStudioProj/DSP-OCTAVIA_3wayCrossover_DelayTrim.dspproj)