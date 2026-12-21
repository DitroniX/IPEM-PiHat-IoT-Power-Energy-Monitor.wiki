The **IPEM PiHat Lite** makes use of a number of different GPIO's, both from the Pi Header and PCA9671 GPIO Expander.

Further [mapping](https://ditronix.github.io/projects/ipem-pihat/IPEM-PiHat-and-IPEM-PiHat-Lite-Mapping.html) information

## I2C

The I2C bus taken from the Pi-Header is shared with onboard devices.

### Pi-Header
* SDA GP02 (Pin 3)
* SCL GP03 (Pin 5)

### Devices
* PCA9671 GPIO Expander ([Addresses](https://ditronix.github.io/projects/ipem-pihat/PCA9671-Addressing.html))
	* Default address with all switches off is 0x20

![I2C Scan](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20PiHat%20Lite%20-%20Default%20I2C%20Scan.png)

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

The **IPEM PiHat Lite** has been designed to operate directly from the Raspberry Pi Header, and or, using the on-board PCA9671 GPIO Expander.  

This configuration allows flexibility and expansion so the **IPEM PiHat Lite** can also be optionally stacked with a **IPEM PiHat** and/or multiple **IPEM PiHat Lite**'s.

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
			* *Note: If Stacked Boards ONLY use PCA9671* 
	* IRQ1 *Can be configured to one of the below*
		* Manual DIL Switch Selection to GP18 (Pi Header)
		* PCA9671 P02
			* *Note: If Stacked Boards ONLY use PCA9671* 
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

NB. When selecting DIP switch, ensure the related PCA9671  port is set to *input* (This is the default).

### Devices Inputs
			
* PCA9671 /RST to GP24 (Pi Header)
* ATM90E36 Energy Monitor Inputs
	* PM0 *Can be configured to one of the below*
		* Manual DIL Switch Selection - H or L
		* PCA9671 P05
		* *Note: If Stacked Boards ONLY use PCA9671* 
	* PM1 *Can be configured to one of the below*
		* Manual DIL Switch Selection - H or L
		* PCA9671 P06
		* *Note: If Stacked Boards ONLY use PCA9671* 
	* /RST *Can be configured to one of the below*
		* Manual DIL Switch Selection to GP23 (Pi Header)
			* *Note: If Stacked Boards GP23 will reset all boards manually set
		* PCA9671 P10
		* 
	* DMA *Can be configured to one of the below*
		* Manual DIL Switch Selection
		* PCA9671 P12
			* *Note: If Stacked Boards ONLY use PCA9671* 
* LED Blue to PCA9671 P13
* LED Red to PCA9671 P14
* LED Green to PCA9671 P15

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
* P16 *Unused*
* P17 Unused

### Device Reset
The PCA9671 maybe reset either by:
* Software Control
* GP24 (Pi Header)

## Related board reference

[Board devices and functions](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/Board-Devices-and-Functions) connects the devices with their purpose, interfaces, and firmware references.
