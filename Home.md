# Welcome to the IPEM PiHat Raspberry Pi IoT Power Energy Monitor wiki!

<!-- ditronix-project-overview -->
IPEM PiHat and PiHat Lite add mains power and energy monitoring to a Raspberry Pi or another compatible external controller.
<!-- /ditronix-project-overview -->

<!-- ditronix-guide-links -->
## Find a guide

[Switch settings](https://docs.ditronix.net/projects/ipem-pihat/DIP-Switch-Configuration) · [FAQ](https://docs.ditronix.net/projects/ipem-pihat/FAQ) · [Board devices](https://docs.ditronix.net/projects/ipem-pihat/Board-Devices-and-Functions) · [Board updates](https://docs.ditronix.net/projects/ipem-pihat/Updates) · [Discussions](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/discussions)
<!-- /ditronix-guide-links -->

<!-- ditronix-project-at-a-glance -->
## Board at a glance

| What it offers | Details |
| --- | --- |
| Host | Uses an external controller rather than an onboard ESP32 application MCU. |
| Metering | ATM90E36 measurements for voltage, current, power and energy. |
| Inputs | AC voltage references and CT or Rogowski current sensing. |
| Variants | PiHat and PiHat Lite have different fitted peripherals; check the matching schematic. |
| Integration | Host-side examples, pinouts and setup guidance. |
<!-- /ditronix-project-at-a-glance -->

[CT Clamps](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/AC-Current-and-Power---CT-Clamps) · [Rogowski Coils](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/AC-Current-and-Power---Rogowski-Coils) · [ATM90E36A firmware example values](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/ATM90E36A-firmware-example-values)

### IPEM PiHat is available in two variants:

* IPEM PiHat
* IPEM PiHat Lite

A comparison table is available [Comparison Table](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/Comparison-Table)



### Wiki Updates

These Wiki pages are dynamic and being continually updated, especially during testing.

### About the boards

The **IPEM PiHat** and **IPEM PiHat Lite** provide ATM90E36-based mains power and energy monitoring for Raspberry Pi and other compatible controllers. See the [comparison table](https://docs.ditronix.net/projects/ipem-pihat/Comparison-Table) for the differences between the two variants.

### Control of both variants of the boards maybe via:
* A Raspberry Pi, or one of the many different flavours available
* Another MCU or Microcontroller such as:
  *  an Espressif ESP32 series
  *  Arduino SDK
  *  ST ARM STM32 Series
  *  NXP Series
  *  etc.

### Configuration
It is important to set the boards configuration, which is mainly via the 3 banks of DIP Switches.

 - [PCA9671 I2C Address.](https://docs.ditronix.net/projects/ipem-pihat/PCA9671-Addressing.html)   Default is 0x20 when all switches are OFF
 - [ATM Configuration](https://docs.ditronix.net/projects/ipem-pihat/DIP-Switch-Configuration.html)  You can configure for Pi Header control, or via the PCA9671 GPIO Expander
 - [Current Monitoring Inputs](https://docs.ditronix.net/projects/ipem-pihat/DIP-Switch-Configuration.html) You can configure for YHDC CT Clamp, or Rogowski CT.  YHDC CT Clamps are the popular option.

This configuration is more important when [stacking](https://docs.ditronix.net/projects/ipem-pihat/IPEM-PiHat-Stacking.html) the boards, as the PCA9671 I2C Addresses must be different for each board.

The primary control is the ATM90E36 Chip Select (ATM_/CS), which is used by the SPI communications bus.   Also see the local SPI switches which would normally be OFF when being controlled via the PCA9671 GPIO Expander.


### Changes from Beta to Preproduction

-   Improved layout
-   GPIO Expander
-   DIL Switches added to speed up configuration
-   Accurate RTC DS3231, with Battery Backup (CR2032) connection
-   Switchable Rogowski Inputs and filtering
-   LDO regulator to provide isolated 3V3 to each stacked board
-   Swapped DAC and ADC for improved SN ratio
-   Type C 5V DC input on PiHat Lite. This feeds into the two Raspberry Pi 5V GPIO Pins, so allowing you to power the whole system (single boards, or stacked), via Type C.

You can see the two boards and get an update on my [YouTube Update](https://www.youtube.com/watch?v=YpOppCA2oIU&ab_channel=DitroniX)

### Boards (Green PreProduction - Blue Production)

## IPEM PiHat

![IPEM PiHat - PreProduction](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Images/IPEM%20PiHat%201.2502.102%20PreProd.jpg)

![IPEM PiHat - PreProduction](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Images/IPEM%20PiHat%201.2502.102%20PreProd%20BTM.jpg)

## IPEM PiHat Lite 

![IPEM PiHat Lite - PreProduction](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Images/IPEM%20PiHat%20Lite%201.2502.102%20PreProd.jpg)

![IPEM PiHat Lite - PreProduction](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Images/IPEM%20PiHat%20Lite%201.2502.102%20PreProd%20BTM.jpg)

## Related board reference

[Board devices and functions](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/Board-Devices-and-Functions) connects the devices with their purpose, interfaces, and firmware references.


[Graphical board diagram and printable PDF](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/Board-Devices-and-Interfaces-Diagram) · [Schematic diagrams](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/IPEM-Pi-PiHat-1.2503.103-Schematic)
