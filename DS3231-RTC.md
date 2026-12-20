The **IPEM PiHat** includes an Analog Devices / Maxim DS3231.

* Extremely Accurate Real Time Clock
* Compensates for Leap-Years
* Battery Back Up Option
* Integrated Temperature Compensated Built-in 32 kHz Crystal Oscillator
* I2C Commands
* Supported by Various Libraries

The DS3231 can optionally have a battery connected to the RTC connector in order to maintain Date/Time when power is interrupted.

It includes clocks, timers, and alarms which is ideal when data logging and time stamping.

Temperature sensor which can be read using a library

Alarms can be used for periodic tasks, or one-time alerts.

### Datasheet

[DS3231 Datasheet](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/DS3231%20Datasheet.pdf)

### I2C

Control of the DS3231 is via I2C.  The address is 0x68.

![I2C Scan](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20PiHat%20-%20Default%20I2C%20Scan.png)

### GPIO

The /INT-SQW output, from the DS3231 Pin 3, is connected to GP06 on the Raspberry Pi Header.  This is pulled HIGH by default.

This outputs primary function is an Active LOW Interrupt output which the timekeeping registers can activate if the alarm is enabled.


### Battery Backup

You may optionally connect a 3V coin cell battery such as a CR2032.  

The battery connector is a JST-BM02B-SRSS-TB(LF)(SN).  This is the same type (JST SH) as used on the Raspberry Pi 5.  This is a 1mm x 2.

The below photo shows the CR2032 Coin Cell holder plugged into the **IPEM PiHat**.

![RTC Battery Connection](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20PiHat%20RTC%20Battery.jpg)

![](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20PiHat%20Layout%20Topology%20-%20%20Devices%20Bottom.jpg)

### Command Line

Simple commands can be easily achieved from the command line or Terminal.

Examples:
* sudo hwclock -r
	* Check the current RTC Date/Time and display
* sudo hwclock -s
	* Set the system time from the RTC
* sudo hwclock -w
	* Write system time to RTC

Other
* sudo i2cdetect -y 1
	* Display I2C addresses
* nptd -g -q
	* Set system time to Internet Time

## Related board reference

[Board devices and functions](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/Board-Devices-and-Functions) connects the devices with their purpose, interfaces, and firmware references.
