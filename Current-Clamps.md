## Current Measuring

The updated IPEM PiHat and IPEM PiHat Lite production design, now allows for either use of Current Transformer (CT), Clamps, and/or Rogowski Current Transformers.

Two types of AC current measuring transformers may  be used:

 - Clip-On CT Clamps  (Most popular and Normal Use)
 - Rogowski Current Transformers (For very high currents typically 100's of Amperes)

### Input Selection

[DIP Switches](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/DIP-Switches) are provide on each of the FOUR Current Transformer inputs.  This allows you to choose individually but ideally the same transformer type is recommended.

### Inverted Current Flow Readings

Once fitted, should you notice that the IPEM is displaying inverted import and export, then you may simply:

* Rotate the individual CT Clamp 180 degrees on the cable (So sensing the current flow in the opposite direction)
* Swap the AC sense input wires over (So reversing the current flow on all inputs)

_Note: Swapping the AC sense input wires over WILL invert ALL Current Input readings._

## **CT Clamp**

The original IPEM design provided for using the YHDC SCT-013 100A-50mA and is still the main and most popular Current Transformer as it is easy to install and use.

Simply plug the CT clamp(s) into the board and clip over a mains tail cable.

**Part# YHDC SCT-013 100A-50mA**
![YHDC SCT-013 100A-50mA](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/YHDC%20SCT-013%20100A-50mA.JPG)

[YHDC SCT-013 100A-50mA Datasheet](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/SCT013-000-100A-50mA.pdf)


![IPEM CT Clamp connected to Consumer Unit Tails](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20CT%20Clamp%20connected%20to%20Consumer%20Unit%20Tails.jpg)

## **Rogowski Current Transformer**

**Rogowski Current Transformer PA3202NL from Pulse Electronics**

These current transformers are typically for high currents and not normally for every day use.

**Part# PA3202NL** 

These allow for the cable to pass through the center hole. As such, installation is not as easy as the clip on CT clamps.  However, they are smaller and should fit inside the consumer unit, so on separate circuits.

![Rogowski Current Transformer PA3202NL from Pulse Electronics](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/PA3202NL%20Transformer%20Pulse%20Electronics.jpg)

[PA3202NL Datasheet](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/PA320xNL_Series_DS.pdf)

**Rogowski Flexible Current Transformer Example**

These flexible current transformers are generally used for high current measuring and are not that ideal for typical domestic or offices etc. due to the size.

![Rogowski Flexible Current Transformer Example](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/Rogowski%20Current%20Transofrmer%20Coil.jpg)

*The flexible Rogowski have not yet been tested on IPEM as yet but should work.*
