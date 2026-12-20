The **IPEM PiHat** includes a Texas Instruments ADS1115 ADC

*Preliminary Information*

* ADS1115
* 16 bit ADC
* Four Channels
	* 4 x Single Ended Inputs
	* 2 x Differential Pairs

* I2C Commands
* Supported by Various Libraries

### Datasheet

[ADS1115 Datasheet](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/ADS1115%2016Bit%20ADC%20Datasheet.pdf)

### I2C

Control of the ADS1115 is via I2C.  The address is 0x4B.

![I2C Scan](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20PiHat%20-%20Default%20I2C%20Scan.png)


### Command Line

Simple commands can be easily achieved from the command line, or Terminal.

Examples:
*	

Other
* sudo i2cdetect -y 1
	* Display I2C addresses

## Related board reference

[Board devices and functions](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/Board-Devices-and-Functions) connects the devices with their purpose, interfaces, and firmware references.
