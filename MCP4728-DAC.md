The **IPEM PiHat** includes a Microchip MCP4728 DAC

*Preliminary Information*

* MCP4728
* 12 bit DAC
* Four Channels
* I2C Commands
* Supported by Various Libraries

### Datasheet

[MCP4728 Datasheet](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/MCP4728-E_UN%20Datasheet.pdf)

### I2C

Control of the MCP4728is via I2C.  The address is 0x62.

![I2C Scan](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20PiHat%20-%20Default%20I2C%20Scan.png)


### Command Line

Simple commands can be easily achieved from the command line, or Terminal.

Examples:
*	

Other
* sudo i2cdetect -y 1
	* Display I2C addresses

### Output Configuration

The MCP4728 has its outputs going to the JST 6 pin connector.

- Pin 1 MOD-A 
	- MCP4728 Output A
	- Configurable for MPPT/PWM etc.
	- Low Pass Filter can be added to the board (unpopulated)
- Pin 2 VOUTB 
	- MCP4728 Output B
- Pin 3 VOUTC 
	- MCP4728 Output C
- Pin 4 VOUTD 
	- MCP4728 Output D
- Pin 6 VCC 3V3

The PWM is mixed from the Raspberry Pi Header GP12

