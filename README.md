# PLC---TIA-PORTAL-SHIFT_REGISTER
Developed a PLC program in Siemens STEP 7 using primarily SCL and some Ladder Logic to implement an automated defective box tracking and rejection system.
The program detects boxes that are missing a lid and stores their status in a Boolean array Array[0..15]. This array functions as a shift register, where each index represents a conveyor position. As boxes move along the production line, the defect status shifts through the array synchronously with conveyor movement.
When a defective box reaches position 12, the PLC activates a reject mechanism to remove the box from the line.
The explanation and pictures of the code are in the issues
