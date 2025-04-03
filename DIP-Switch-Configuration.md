The **IPEM PiHat** and **IPEM PiHat Lite** both have DIP Switches to configure the boards.

**NOTE**: It is important to set the boards configuration, which is mainly via the 3 banks of DIP Switches. 

# DIP Switches

The DIP switches can be easily changed by simply sliding the 'white' switch using a small screw driver, pen or similar.
* The switch movement is only small, so no need to force movement.
* The numbered side of the switch is OFF
* Ideally ensure the board power is OFF when changing DIP settings, or at a minimum, recycle the power, so any software, or drivers, knows of the changes.
* All switches are annotated and numbered as highlighted below.

NB.  The 'Yellow' protective film, which maybe still on the DIP switches from production, maybe removed using sellotape and lifting up, or simply left in place.

# DIP Switch Banks
Essentially you have three areas or banks,  of configuration.

## **1) PCA9671 I2C Address**

  Enables each board to have a unique I2C address.   
*  **Default is 0x20 when all switches are OFF**
*  If only using a single board, then you can use the default address.
*  The addressing has three banks A, B and C.  Each bank has four switches, so 16 settings on each switch.
*  [PCA9671 Addressing Information](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/PCA9671-Addressing)

## **2) ATM90E36 Configuration**

The ATM90E36 configuration has three areas of control:

**LOCAL SPI** 

The ATM90E36 can be controlled directly via the Raspberry Pi Header, or from the PCA9671 using SPI and I2C for CS when using stacked boards.     

Typically, switches OFF (Default), is PCA9671 GPIO Expander Control, ON is PI Header Control.

**SPLIT PHASE** 

This setting is typically used for locations such as in the USA where two phases or split phase is used.  

The split phase essentially disables input  2, so only input 1 and 3 are used.  This applies to both current transformer inputs and AC sensor inputs.

For default user operation, the 1 or 3 phase setting is used.  **Switches 1 to 6 OFF.**  To enable split phase, all switches 1 to 6 are ON.

**POWER MODES** 

The ATM90E36 has programable power mode mapping.  

 - Normal (Default)
 - Idle 
 - Detection 
 - Partial Measurement mode

For default user operation, the *Normal* setting is used.  **Switch 1 and 3 ON.  2 and 4 OFF.**

Further information on Power Modes can be found in the [datasheet](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/Atmel%20M90E36A%20Datasheet%20%28Annotated%29.pdf)  Page 19 (3.7)

##  **3) Current Sensor Type**  

This is to set the type of Current Sensor being used.

 [Current Sensor Examples](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/Current-Clamps)

 - CT Current Clamp - Example YHDC SCT-013 100A-50mA *(Most popular)*
 - Rogowski Current Transformer - Example PA3202NL

Typically setting for **CT Clamp, Switch 1 and 3 ON.  2 and 4 OFF.**

Remember to set switches for ALL individual inputs.  Typically this is the same settings on all.

# Stacking
	 
This DIP Switch configuration is more important when [stacking](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/IPEM-PiHat-Stacking) the boards, as the PCA9671 I2C Addresses must be different for each board, so allowing the host firmware/software to control individual boards.

# SPI
The primary control is the ATM90E36 Chip Select (ATM_/CS), which is used by the SPI communications bus.   Also see the local SPI switches which would normally be OFF when being controlled via the PCA9671 GPIO Expander.

# Board Configuration


### IPEM PiHat DIP Switch Configuration
![IPEM PiHat DIP Switch Configuration](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20PiHat%20Layout%20Topology%20-%20DIP%20Switches.jpg)


### IPEM PiHat Lite DIP Switch Configuration
![IPEM PiHat Lite DIP Switch Configuration](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20PiHat%20Lite%20Layout%20Topology%20-%20DIP%20Switches.jpg)

# DIP Switch Defaults for Local

If you have a single **IPEM PiHat** OR **IPEM PiHat Lite** connected to the Raspberry Pi, or other MCU, the below are the default DIP switch settings.

The term 'local, relates to the control being direct hardware from the Pi Header GPIO, rather than under software control using the PCA9671 GPIO Expander.

These:
* Set the SPI to Pi Header
* Set Normal SPI Mode
* Set All Current Inputs to CT Clamp
* Set Power Modes to Normal

Red = ON (Slide Switch).
Same settings are used for BOTH boards.

IPEM PiHat - Local SPI
![](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20PiHat%20Layout%20DIP%20Defaults%20for%20Local.jpg)

![](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20PiHat%20Layout%20DIP%20Defaults%20for%20Local%20-%20Close%20Up.jpg)

IPEM PiHat Lite - Local SPI
![](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20PiHat%20Lite%20Layout%20DIP%20Defaults%20for%20Local.jpg)

![](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20PiHat%20Lite%20Layout%20DIP%20Defaults%20for%20Local%20-%20Close%20Up.jpg)



