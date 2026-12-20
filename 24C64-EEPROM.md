The **IPEM PiHat** includes a 24C64 EEPROM

*Preliminary Information*

* XBLW 24C64
* 64 kbit EEPROM
* Internally Organized as 8,192 x 8
* 32 byte Page Write Mode
* Automatic Erase Before Write Operation
* Partial Page Write Operation Allowed
* Parameter Settings
* Logging
* I2C Commands
* Supported by Various Libraries

### Datasheet

[24C64 Datasheet](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/XBLW%2024C64BN-XBLW%20EEPROM%20Datasheet.pdf)

### I2C

Control of the 24C64 is via I2C.  The address is 0x55.

![I2C Scan](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20PiHat%20-%20Default%20I2C%20Scan.png)

### Tools

If you don't have the `i2c-eeprom` tool, you may need to install it using `sudo apt install -y i2c-tools`

### Addressing

I2C-tools uses 7-bit addresses while the datasheet for the 24c64 uses 8-bit addresses, make sure you convert properly.

### Command Line

Simple commands can be easily achieved from the command line, or Terminal.

Examples:
* sudo i2c-eeprom 1 0x55 -r 64
	* Read 64 bytes from the EEPROM starting at offset 0
* sudo i2c-eeprom 1 0x55 -r 64 > output.hex
	* Piped output

	

Other
* sudo i2cdetect -y 1
	* Display I2C addresses

## Related board reference

[Board devices and functions](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/Board-Devices-and-Functions) connects the devices with their purpose, interfaces, and firmware references.
