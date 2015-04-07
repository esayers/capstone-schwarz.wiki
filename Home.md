# GPS Jamming Detection
## Problem Task
Many trucking logistics companies make use of GPS tracking devices in order to reduce fuel usage, 
reduce driver overtime and fatigue, and reduce unauthorized vehicle use. In addition, there exist third 
party companies who provide fleet tracking services for trucking companies. However, there are 
unscrupulous individuals who want to take their trucks “off the grid” for various suspect reasons. A 
simple way to take a truck “off the grid” is to jam the GPS signal that is being received by the tracking 
device located on the truck. Accordingly, there is a supply of illegal GPS jammers that are being sold 
to individuals operating outside of the law. For this capstone project we would like to design and 
prototype a device that is capable of detecting when these jamming devices are being utilized.

## Project Team
### Sponsor
Rohde & Schwarz
### Design Team Adviser
Dr. Li Fu
### Design Team
Lorenzen Devin (RF/Analog, Signal Analysis)<br>
Noh Hanjae (IC Design)<br>
Sayers Edward (Embedded Systems)<br>
Wilson Benjamin (RF/Analog)<br>
Wong Chi (IC/VLSI)<br>

#Background – Jamming

Global Positioning System (GPS) is a satellites based navigation system. The properties of GPS receiver are
 * Center Frequency L1 (1525.42MHz)
 * Protected Bandwidth 20.46 MHz
 * Precision code (P) Code ≈ -133 dBm
 * Course Acquisition (C/A) Code ≈ -130 dBm
Most jamming techniques are divided into three major types (CW, Chirp, and Pulse). The jammer works by adding noise in the L1 band(1575.42MHz ± 10.23MHz) with a power greater than -65dBm [3].

