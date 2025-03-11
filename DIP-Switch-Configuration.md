The **IPEM PiHat** and **IPEM PiHat Lite** both have DIP Switches to configure the boards.

The DIP switches can be easily changed by simply sliding the white switch over using a small screw driver or similar.

All switches are numbered and sliding to ON, will turn them on.

Essentially you have three areas of configuration.

 - **PCA9671 I2C Address.**  So each board can have a unique address.   
	 - If only using a single board, then you can use the default address.
	 - [PCA9671 Addressing Information](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/PCA9671-Addressing)
 - **ATM90E36 Configuration**
	 - If only using a single board, setting to the defaults to start with should be ok.
 - **Current Sensor Type**  This is to set the type of Current Sensor being used
	 - Typically set for CT Clamp, such as the YHDC SCT-013 100A-50mA.  So switch 1 and 3 ON.  2 and 4 OFF.
	 - Remember to set switches for ALL inputs.  Typically this is the same settings on all.
	 

### IPEM PiHat DIP Switch Configuration
![IPEM PiHat DIP Switch Configuration](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20PiHat%20Layout%20Topology%20-%20DIP%20Switches.jpg)


### IPEM PiHat Lite DIP Switch Configuration
![IPEM PiHat Lite DIP Switch Configuration](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20PiHat%20Lite%20Layout%20Topology%20-%20DIP%20Switches.jpg)

