**IPEM PiHat** will allow stacking to provide multiple AC mains circuits to be accurately current monitored.  For this the variant **IPEM PiHat Lite**, is required (as you cannot stack two, or more, **IPEM PiHat**s).

## IPEM PiHat Lite

The IPEM PiHat Lite only has the ATM90E36 Energy Monitor, removing any port conflicts from the other devices on the I2C port and GPIO's, such as ADC, DAC, RTC etc. as they are not required when stacking.

The **IPEM PiHat Lite** can equally be used in its standard form (on it's own), or along with a single **IPEM PiHat**, and/or stacked with more **IPEM PiHat Lite**'s.

## Stacking Examples

The unique design will allow up to a potential max of, as depicted in the example image.

* 1 x **IPEM PiHat** + 63 x **IPEM PiHat Lite**'s

or

* 1 x **IPEM PiHat Lite** + 63 x **IPEM PiHat Lite**'s
	* 64 x **IPEM PiHat Lite**'s

![](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20PiHat%20Stacked%20-%20Testing.JPG)

![](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20PiHat%20Stacking%20Examples.jpg)

## Stacking Configuration

The **IPEM PiHat** and **IPEM PiHat Lite** makes use of a number of different GPIO's, both from the Pi Header and PCA9671 GPIO Expander.

In order that the boards function correctly and to avoid any random configurations or data conflicts, it is important that the DIP switches are correctly set for your configuration.

DIP switches are essentially miniature switches which you can easily set simply by sliding the individual switch button, OFF or ON.

**It is important that the DIL switch settings, on both variants of the boards, are correctly configured**.  Further information can be found in the below.

**IPEM PiHat**  [GPIO Configuration](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/GPIO-Configuration-%E2%80%90-IPEM-PiHat)  **IPEM PiHat Lite**  [GPIO Configuration](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/GPIO-Configuration-%E2%80%90-IPEM-PiHat-Lite)

Further  [mapping](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/IPEM-PiHat-and-IPEM-PiHat-Lite-Mapping)  information

## Stacking Headers

A GPIO Female 40 Pin Stacking Header kit allows the easy stacking, if required.  One of these is included with each board.

Each Stacking Header Kit (Raspberry Pi PiHat Female Long Pin Header)

-   1 x Raspberry Pi PiHat Female Long 40 (2x20), Pin Header
-   4 x M2.5 15mm Black Nylon Standoffs
-   4 x M2.5 DIN934 Black Nylon Hexagon Nuts
-   4 x M2.5 6mm Round Cross Head Screws

![IPEM PiHat Stacking Header](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/Stacking%20Headers%20with%20Standoff%20Fixings.jpg)

_Note.  The above stacking image is an example only._