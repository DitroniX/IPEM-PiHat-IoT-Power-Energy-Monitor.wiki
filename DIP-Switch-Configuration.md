The **IPEM PiHat** and **IPEM PiHat Lite** both have DIP Switches to configure the boards.

The DIP switches can be easily changed by simply sliding the 'white' switch using a small screw driver or similar.
* The switch movement is only small so no need to force movement.
* The numbered side of the switch is OFF
* Ideally ensure the power is OFF when changing DIP settings, or at a minimum, restart the Raspberry Pi so any software, or drivers, knows of the changes.
* All switches are annotated and numbered as highlighted below.

Essentially you have three areas of configuration.

 - **PCA9671 I2C Address.**  So each board can have a unique I2C address.   
	 - If only using a single board, then you can use the default address.
	 - The addressing has three banks A, B and C.  Each bank has four switches, so 16 settings on each switch.
	 - [PCA9671 Addressing Information](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/PCA9671-Addressing)
 - **ATM90E36 Configuration**
	 - If only using a single board, setting to the defaults to start with should be ok.
	 - Local SPI - The ATM90E36 can be controlled directly via the Raspberry Pi Header, or from the PCA9671 using SPI and I2C for CS when using stacked boards.  
	 - Split Phase - This setting is typically used for locations such as in the USA where two phases or split phase is used.  Default is all (Switch 1-6), OFF.
	 - Power Modes - For normal operation, the Normal setting is used.  Switch 1 and 3 ON.  2 and 4 OFF.
 - **Current Sensor Type**  This is to set the type of Current Sensor being used.
	 -  [Current Sensor Examples](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/Current-Clamps)
		   - CT Current Clamp - Example YHDC SCT-013 100A-50mA *(Most popular)*
		   - Rogowski Current Transformer - Example PA3202NL
	 - Typically setting for CT Clamp, Switch 1 and 3 ON.  2 and 4 OFF.
	 - Remember to set switches for ALL individual inputs.  Typically this is the same settings on all.
	 

### IPEM PiHat DIP Switch Configuration
![IPEM PiHat DIP Switch Configuration](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20PiHat%20Layout%20Topology%20-%20DIP%20Switches.jpg)


### IPEM PiHat Lite DIP Switch Configuration
![IPEM PiHat Lite DIP Switch Configuration](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20PiHat%20Lite%20Layout%20Topology%20-%20DIP%20Switches.jpg)

### DIP Defaults for Local

If you have a single **IPEM PiHat** OR **IPEM PiHat Lite** connected to the Raspberry Pi or other MCU, the below are the default DIP switch settings.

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



