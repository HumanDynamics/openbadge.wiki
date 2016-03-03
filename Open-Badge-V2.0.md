# Intro
The first badges we released as an Open Source badges are the 2nd version, and we tend to refer to them as "the red badges" (after the color of the PCB used for this version). 

[[https://github.com/HumanDynamics/OpenBadge/blob/master/images/v2_badge.jpg]]

# Directories
* eagle/RFDuino_badge - PCB schematics and layout files in CadSoft EAGLE format
* firmware/RFDuino_badge - Firmware. Arduino code
* src/RFDuino_server - server/base station code

# Arduino libraries
These badges use the RFDuino SoC, and therefore support Arduino code. In order to compile your own firmware, you will need the following Arduino Libraries
* Arduino. Please install the [latest version](https://www.arduino.cc/en/Main/Software) (1.6+). 
* RFDuino libraries. Installation instructions can be found [here](https://github.com/RFduino/RFduino/blob/master/README.md).
* The latest time library. Can be found [here](https://github.com/PaulStoffregen/Time.git)
* The Lazarus library. A discussion and download links can be found [here](http://forum.rfduino.com/index.php?topic=801.0)

# Building a programmer to upload your code
What you'll need:
* RFDuino USB Shield - http://www.digikey.com/product-detail/en/rf-digital-corporation/RFD22121/1562-1001-ND/5056348 
* A small breadboard
* Jumper wires
* 6 long male headers
* A badge

Place the RFDuino USB Shield on the breadboard and use the wires to connect the pins to the male headers:
[[https://github.com/HumanDynamics/OpenBadge/blob/master/images/v2_programmer.jpg]]

Then, connect the badge to the programmer using the headers. Make sure that the badge's ground (closest to the battery holder) is aligned with the ground connector on the programmer:
[[https://github.com/HumanDynamics/OpenBadge/blob/master/images/v2_badge_and_programmer.jpg]]

After you Plug in the USB Shield to your computer, it will be recognized as a new COM port. Chose this as the target port in the Arduino IDE.

# Usage
