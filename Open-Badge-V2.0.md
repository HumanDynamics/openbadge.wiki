# Intro
The first badges we released as an Open Source badges are the 2nd version, and we tend to refer to them as "the red badges" (after the color of the PCB used for this version). 

# Directories
* eagle/RFDuino_badge - PCB schematics and layout files in CadSoft EAGLE format
* firmware/RFDuino_badge - Firmware. Arduino code
* src/RFDuino_server - server/base station code

# Programming
These badges use the RFDuino SoC, and therefore support Arduino code. In order to compile your own firmware, you will need the following Arduino Libraries
* RFDuino libraries. Installation instructions can be found [here](https://github.com/RFduino/RFduino/blob/master/README.md).
* The latest time library. Can be found [here](https://github.com/PaulStoffregen/Time.git)
* The Lazarus library. A discussion and download links can be found [here](http://forum.rfduino.com/index.php?topic=801.0)

# Uploading your code to the badge
What you'll need:
* http://www.digikey.com/product-detail/en/rf-digital-corporation/RFD22121/1562-1001-ND/5056348 
* A small breadboard
* Jumper wires
* A badge

# Usage