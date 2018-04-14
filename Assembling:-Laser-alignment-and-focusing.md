Here we need to do two steps - make laser alignment and lens focusing.
## Laser alignment
1. Connect "GND" and "DATA" lines of the "Motor PCB" to the USB-UART converter. Connect it to the PC.
2. Disconnect motor from the scanning head - rotation is not needed.
3. Connect external power lines to the Lidar
4. Load "test1_capture_image" firmware to the MCU.
5. Reboot power and ensure that led at the USB-UART is blinking (if it is present).
6. Run "LidarRawDataCapture.exe" from the "PC_utility". Select proper serial port and press "CONNECT" button. When data packet is received by this utility, packet counter at the bottom of the utility form is increased.
7. It is very possible that there would not be any image because laser is not aligned. Try to move laser beam vertically by pressing to bottom the laser holder (the is a place for a screw there). 
