The **IPEM PiHat** and **IPEM PiHat Lite** includes a NXP Semicon PCA9671 GPIO Expander

*Preliminary Information*

* Part Number: PCA9671BS,118 (HVQFN-24-EP(4x4))
* 16 bit I/O GPIO Expander (Quasi-bidirectional Port)
* 64 I2C Addresses
* Each I/O Drive up to 30mA
* Drop in upgrade for the PCF8575 or MCP23017.  Similar libraries.
	* PCA9671 does not include the Configurable Interrupt Output Pins
* Overall Maximum of 400mA Total Sink (Across all 16 I/O's).
* I2C Commands
* Supported by Various Libraries 
	* PCA9671 (https://github.com/RobTillaart/PCA9671)
		* Development, Useable (Work in progress)
	* PCF8575 (https://github.com/RobTillaart/PCF8575)
		* Works but is restricted to addresses 0x20 to 0x27
	* MCP23017 (https://github.com/RobTillaart/MCP23017_RT)
		* Works but is restricted to addresses 0x20 to 0x27

### Datasheets

[PCA9671 Datasheet](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/PCA9671%20Datasheet.pdf)

[PCA9671 Datasheet](https://www.nxp.com/docs/en/data-sheet/PCA9671.pdf)

[PCF8575 Datasheet](https://www.nxp.com/docs/en/data-sheet/PCF8575.pdf)

[MCP23017 Datasheet](https://ww1.microchip.com/downloads/aemDocuments/documents/APID/ProductDocuments/DataSheets/MCP23017-Data-Sheet-DS20001952.pdf)

### Default PCA9671 Pin States (WIP)

![Default PCA9671](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/PCA9671%20GPIO%20Expander%20Defaults.jpg)

### PCA9671 Pin Mapping

[Pin Mapping](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/IPEM-PiHat-and-IPEM-PiHat-Lite-Mapping)

### I2C Addressing

Configuration of the I2C address is via DIP switches.  Further details:

[DIP Switch Configuration](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/DIP-Switch-Configuration)

[PCA9671 Addressing](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/PCA9671-Addressing)

Control of the PCA9671 is via I2C.  The default address is 0x20 (all DIP switches OFF)

![I2C Scan](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20PiHat%20-%20Default%20I2C%20Scan.png)

### Command Line

Simple commands can be easily achieved from the command line, or Terminal.

_Note: This commands are Work in Progress and are subject to be updated. E&OE_

Examples:
* sudo i2cset -y 1 0x20 0x00 0xFF
	* All Inputs (Bank A)
* sudo i2cset -y 1 0x20 0x10 0xFF
	* All Inputs (Bank B)
* sudo i2cset -y 1 0x20 0x10 0xFF
	* All Outputs (Bank B)
* sudo i2cset -y 1 0x20 0x04 0x00 
	* All Off
* sudo i2cset-y 1 0x20 0x12 0xFF 
	* All LOW (Bank A)
* sudo i2cset-y 1 0x20 0x13 0xFF
	* All LOW (Bank B)
* sudo i2cset -y 1 0x20 0x14 0x00 
	* All Off

See Page 12 of the Datasheet for Other Register Addresses which are not shown in the PCA9671 Datasheet.
[MCP23017 Datasheet](https://ww1.microchip.com/downloads/en/devicedoc/20001952c.pdf)

Other
* sudo i2cdetect -y 1
	* Display I2C addresses





