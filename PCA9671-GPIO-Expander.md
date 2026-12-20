The **IPEM PiHat** and **IPEM PiHat Lite** includes a NXP Semicon PCA9671 GPIO Expander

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
		* Works well.
	* PCF8575 (https://github.com/RobTillaart/PCF8575)
		* Works but is restricted to addresses 0x20 to 0x27
	* MCP23017 (https://github.com/RobTillaart/MCP23017_RT)
		* Works but is restricted to addresses 0x20 to 0x27




### Default PCA9671 Pin States (WIP)

![Default PCA9671](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/PCA9671%20GPIO%20Expander%20Defaults.jpg)

### PCA9671 Pin Mapping

[Pin Mapping](https://ditronix.github.io/projects/ipem-pihat/IPEM-PiHat-and-IPEM-PiHat-Lite-Mapping.html)

### I2C Addressing

Configuration of the I2C address is via DIP switches.  Further details:

[DIP Switch Configuration](https://ditronix.github.io/projects/ipem-pihat/DIP-Switch-Configuration.html)

[PCA9671 Addressing](https://ditronix.github.io/projects/ipem-pihat/PCA9671-Addressing.html)

Control of the PCA9671 is via I2C.  The default address is 0x20 (all DIP switches OFF)

**Display I2C addresses**	
	 
	sudo i2cdetect -y 1

![I2C Scan](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20PiHat%20-%20Default%20I2C%20Scan.png)
### Registers

IPEM PiHat and IPEM PiHat Lite PCA9671 GPIO Ports - Default Settings:

| P07 | P06 | P05 | P04 P03|P02 | P01 | P00 | - | P17 | P16 | P15 | P14 | P13 | P12 | P11 | P10 | 

After Power Up all the I/O's are set HIGH, all of them could be used as inputs.

 - First data byte in every pair refers to Port 0 (P07 to P00)
 - Second data byte in every pair refers to Port 1 (P17 to P10)

**Port 0 = Default 0XFF = 1111 1111**

	P00 = H = ATM WO = IN

	P01 = H = ATM IRQ0 = IN

	P02 = H = ATM IRQ1 = IN

	P03 = H = ATM PM0 = OUT 

	P04 = H = ATM PM1 = OUT 

	P05 = H = USER P1 = IN

	P06 = H = USER P2 = IN

	P07 = H = USER Tactile Button = IN

**Port 1 = Default 0X03 = 0000 0011**

	P10 = H = ATM /Reset = OUT

	P11 = H = ATM /Chip Select = OUT

	P12 = L = ATM DMA = OUT

	P13 = L = LED Blue = OUT

	P14 = L = LED Red = OUT

	P15 = L = LED Green = OUT

	P16 = L = RLY 1 = OUT (only IPEM PiHat)

	P17 = L = RLY 2 = OUT (only IPEM PiHat)

**Chip Select** 

P11 Low = 0X01 = 0000 0001

### I2C Commands (Arduino)

**Force Raw Pin State Reset - Inputs with Weak Pull-Ups**

	Serial.println("PCA9671 Full Software Reset with Pull Ups");
	Wire.beginTransmission(PCA_Address);
	Wire.write(0xFF);
	Wire.write(0xFF);
	Wire.endTransmission();

**Set Default IPEM PiHat > ATM DMA Low = 0X03 = 0000 0011**

	Wire.beginTransmission(PCA_Address);
	Wire.write(0xFF);
	Wire.write(0x03);
	Wire.endTransmission();

**Pull /CS Low and leave ATM DMA Low (Chip Select = P11 Low = 0x01 = 0000 0001)**

	Wire.beginTransmission(PCA_Address);
	Wire.write(0xFF);
	Wire.write(0x01);
	Wire.endTransmission();

**Pull /CS High and leave ATM DMA Low (Chip Select = P11 High = 0x03 = 0000 0011)** 

	Wire.beginTransmission(PCA_Address);
	Wire.write(0xFF);
	Wire.write(0x03);
	Wire.endTransmission();

### Command Line (Raspberry Pi)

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


### Datasheets

[PCA9671 Datasheet](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/PCA9671%20Datasheet.pdf)

[PCA9671 Datasheet](https://www.nxp.com/docs/en/data-sheet/PCA9671.pdf)

[PCF8575 Datasheet](https://www.nxp.com/docs/en/data-sheet/PCF8575.pdf)

[MCP23017 Datasheet](https://ww1.microchip.com/downloads/aemDocuments/documents/APID/ProductDocuments/DataSheets/MCP23017-Data-Sheet-DS20001952.pdf)

## Related board reference

[Board devices and functions](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/Board-Devices-and-Functions) connects the devices with their purpose, interfaces, and firmware references.
