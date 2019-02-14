Scanning head consists of:
* Main PCB
* PCB holder
* Encoder disk
* Slip ring
PCB holder is a 3D printed plastic part. It's model is stored here: https://github.com/iliasam/OpenSimpleLidar/tree/master/Mechanics/3D_models ("holder_v1.0.stl")  
  
Photo of the "PCB holder" with the "Encoder disk":  
![](https://github.com/iliasam/OpenSimpleLidar/blob/master/Misc/Pictures/pcb_holder_and_encoder.jpg)  
You need to drill two holes at the "PCB holder" for the slip ring and pass wires from the slip ring through that holes:  
![](https://github.com/iliasam/OpenSimpleLidar/blob/master/Misc/Pictures/installing_slip_ring.jpg)  
Photo of the "PCB holder" with the slip ring installed:  
![](https://github.com/iliasam/OpenSimpleLidar/blob/master/Misc/Pictures/pcb_holder1.jpg)  
Another view:  
![](https://github.com/iliasam/OpenSimpleLidar/blob/master/Misc/Pictures/pcb_holder2.JPG)  

Secondly, you need to install "Main PCB" to the "PCB holder" and fix it by two screws.  
  
After that you need to connect wires of the slip ring to the PCB. See schematic and "PCB_assembly" images of the "Main PCB/CommonPCB" to find out the way of connecting wires.

At last you should make an encoder disk. It's drawing is stored here: https://github.com/iliasam/OpenSimpleLidar/tree/master/Mechanics/Encoder_ring  
This disk can be made from some thick material (plastic/metal) and it must be glued to the "PCB holder". Two small arrows must be aligned corresponding to the PCB plane. Arrow with "Z" marking means zero angle of the lidar.


