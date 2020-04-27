Firstly you need to get OpenSimpleLidar PCB.  
Gerber files for the PCB are placed here: [/OpenSimpleLidar/tree/master/PCB](https://github.com/iliasam/OpenSimpleLidar/tree/master/PCB)  
The easiest way to get PCB is to order PCB at some Chinese factory ([JLCPCB for example](https://jlcpcb.com)).  
Minimal price for several boards is $2 (without delivery price).  
  
These are the main components which are required for PCB assembling:
![](https://github.com/iliasam/OpenSimpleLidar/blob/master/Misc/Pictures/pcb_electronics.jpg) 
You need to assemble board using its schematic and BOM.  
  
Photo of assembled board ("MainPCB_v1.0" version):
![](https://github.com/iliasam/OpenSimpleLidar/blob/master/Misc/Pictures/pcb_assembled.JPG)  
You should pay special attention to installing TSL1401 at the PCB. It must be carefully aligned in reference to special triangular marks at the PCB. Also don't forget about right orientation of the sensor:  
![](https://github.com/iliasam/OpenSimpleLidar/blob/master/Misc/Pictures/installing_sensor.jpg)  
  
You can test working of the MCU before installing the TSL1401 using this instruction: [Link](https://github.com/iliasam/OpenSimpleLidar/wiki/Assembling-"Main-PCB":-Programming-and-first-tests)  
You can test working of the sensor using instruction: [Link](https://github.com/iliasam/OpenSimpleLidar/wiki/Assembling:-Laser-alignment-and-focusing)