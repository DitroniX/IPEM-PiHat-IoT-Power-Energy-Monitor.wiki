The **IPEM PiHat** makes use of a number of different GPIO's, both from the Pi Header and PCA9671 GPIO Expander.

Further [mapping](https://ditronix.github.io/projects/ipem-pihat/IPEM-PiHat-and-IPEM-PiHat-Lite-Mapping.html) information

[Interface Connections](https://ditronix.github.io/projects/ipem-pihat/Interface-Connections.html)

## I2C

The I2C bus taken from the Pi-Header is shared with onboard devices.

### Pi-Header
* SDA GP02 (Pin 3)
* SCL GP03 (Pin 5)

### Devices
* [DS3231](https://ditronix.github.io/projects/ipem-pihat/DS3231-RTC.html)RTC (Address 0x68)
* [TMP102](https://ditronix.github.io/projects/ipem-pihat/TMP102-Temperature-Sensor.html)Temperature Sensor (Address 0x4A)
* [ADS1115](https://ditronix.github.io/projects/ipem-pihat/ADS1115-ADC.html) ADC (Address 0x4B)
* [MCP4728](https://ditronix.github.io/projects/ipem-pihat/MCP4728-DAC.html)DAC (Address 0x60)
* [24C64](https://ditronix.github.io/projects/ipem-pihat/24C64-EEPROM.html)EEPROM (Address 0x55)
* PCA9671 GPIO Expander ([Addresses](https://ditronix.github.io/projects/ipem-pihat/PCA9671-Addressing.html))
	* Default address with all switches off is 0x20

![I2C Scan](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20PiHat%20-%20Default%20I2C%20Scan.png)

## SPI

The SPI bus taken from the Pi-Header is shared with onboard devices.

### Pi-Header
* MOSI GP10 (Pin 19)
* MISO GP9 (Pin 21)
* SCLK GP11 (Pin 23)
* /CS0 GP8 (Pin 24)
* /CS1 GP7 (Pin 26)

![](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20PiHat%20Header%20GPIOs.jpg)

### Devices
* ATM90E36 Energy Monitor 
	* MOSI, MISO, SCLK
	* /CS can be configured to one of the below
		 * /CS1 (Pi Header)
		 * PCA9671 P11

NB. When selecting /CS1 using the DIP switch, ensure the PCA9671 P11 port is set to *input* (This is the default).

## GPIO General

The **IPEM PiHat** has been designed to operate directly from the Raspberry Pi Header, and or, using the on-board PCA9671 GPIO Expander.  

GPIO's maybe to, or from, the:
* Pi Header
* PCA9671 GPIO Expander 

### Stacking

The GPIO configuration allows flexibility and expansion so the **IPEM PiHat** can also be optionally stacked with one, or multiple, **IPEM PiHat Lite**'s.

[Stacking Information](https://ditronix.github.io/projects/ipem-pihat/IPEM-PiHat-Stacking.html)

**Note**: You cannot stack multiple **IPEM PiHat**'s, as you will get I2C devices conflicts.

### Devices Outputs
* ATM90E36 Energy Monitor Outputs
	* IRQ0 *Can be configured to one of the below*
		* Manual DIL Switch Selection to GP27 (Pi Header)
		* PCA9671 P01
	* IRQ1 *Can be configured to one of the below*
		* Manual DIL Switch Selection to GP18 (Pi Header)
		* PCA9671 P02
	* ZX0 to Test Point
	* ZX1 to Test Point
	* ZX2 to Test Point
	* CF1 to LED Red [Active]
	* CF2 to LED Green [ReActive]
	* CF3 to LED Blue [Fundamental]
	* CF4 to LED Yellow [Harmonic]
	* WO *Can be configured to one of the below*
		* Manual DIL Switch Selection to GP22 (Pi Header)
		* PCA9671 P00
		* *Note: If Stacked Boards ONLY use PCA9671* 
* USR_BTN to PCA9671 P07
* USR_PAD1 to PCA9671 P05
* USR_PAD2 to PCA9671 P06
* ADS1115 Alert/RDY to GP25 (Pi Header)
* MCP4728 RDY/BSY to GP17 (Pi Header)
* TMP102 /ALERT to GP21 (Pi Header)

NB. When selecting DIP switch, ensure the related PCA9671  port is set to *input* (This is the default).

[DIP Switches](https://ditronix.github.io/projects/ipem-pihat/DIP-Switch-Configuration.html)

### Devices Inputs
			
* PCA9671 /RST to GP24 (Pi Header)
* ATM90E36 Energy Monitor Inputs
	* PM0 *Can be configured to one of the below*
		* Manual DIL Switch Selection - H or L
		* PCA9671 P05
	* PM1 *Can be configured to one of the below*
		* Manual DIL Switch Selection - H or L
		* PCA9671 P06
	* /RST *Can be configured to one of the below*
		* Manual DIL Switch Selection to GP23 (Pi Header)
		* PCA9671 P10
	* DMA *Can be configured to one of the below*
		* Manual DIL Switch Selection
		* PCA9671 P12
* LED Blue to PCA9671 P13
* LED Red to PCA9671 P14
* LED Green to PCA9671 P15
* RELAY 1 to PCA9671 P16
* RELAY 2 to PCA9671 P17
* MCP4728 /LDAC to GP19 (Pi Header)

NB. When selecting DIP switch, ensure the related PCA9671 port is set to *input* (This is the default).


## PCA9671 
### Device Inputs
* P00 from ATM WO
* P01 from ATM IRQ0
* P02 from ATM IRQ1
* P05 from USR Pad 1
* P06 from USR Pad 1
* P07 from USR Button


### Device Outputs
* P03 to ATM PM0
* P04 to ATM PM1
* P10 to ATM /RST
* P11 to ATM /CS
* P12 to ATM DMA
* P13 to LED Blue
* P14 to LED Red 
* P15 to LED Green
* P16 to RELAY 1 
* P17 to RELAY 2 

### Device Reset
The PCA9671 maybe reset either by:
* Software Control
* GP24 (Pi Header)

## Related board reference

[Board devices and functions](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/Board-Devices-and-Functions) connects the devices with their purpose, interfaces, and firmware references.
