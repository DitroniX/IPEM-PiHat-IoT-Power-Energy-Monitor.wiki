# Board devices and functions

<!-- board-diagram:start -->
## Graphical board overview

[Board devices and interfaces diagram](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/Board-Devices-and-Interfaces-Diagram) · [Board devices and functions](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/Board-Devices-and-Functions)

### IPEM PiHat — full

<a href="https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/b1f60dced75a3783486ebda2f1afef90890f22dd/Datasheets%20and%20Information/Diagrams/ipem-pihat-Board-Devices-and-Interfaces-1.2604.104-r2.pdf?v=cc1facefe39f2ca6" target="_blank" rel="noopener noreferrer">Printable PDF — IPEM PiHat — full — A3 landscape</a>

<a href="https://raw.githubusercontent.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/b1f60dced75a3783486ebda2f1afef90890f22dd/Datasheets%20and%20Information/Diagrams/ipem-pihat-Board-Devices-and-Interfaces-1.2604.104-r2.png?v=eebb8179c206587b" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/b1f60dced75a3783486ebda2f1afef90890f22dd/Datasheets%20and%20Information/Diagrams/ipem-pihat-Board-Devices-and-Interfaces-1.2604.104-r2.png?v=eebb8179c206587b" alt="IPEM PiHat — full board devices and interfaces diagram" /></a>

### IPEM PiHat Lite

<a href="https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/b1f60dced75a3783486ebda2f1afef90890f22dd/Datasheets%20and%20Information/Diagrams/pihat-lite-Board-Devices-and-Interfaces-1.2503.103-r2.pdf?v=30009ff7c6670f45" target="_blank" rel="noopener noreferrer">Printable PDF — IPEM PiHat Lite — A3 landscape</a>

<a href="https://raw.githubusercontent.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/b1f60dced75a3783486ebda2f1afef90890f22dd/Datasheets%20and%20Information/Diagrams/pihat-lite-Board-Devices-and-Interfaces-1.2503.103-r2.png?v=ccf533dbaf6ac0c9" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/b1f60dced75a3783486ebda2f1afef90890f22dd/Datasheets%20and%20Information/Diagrams/pihat-lite-Board-Devices-and-Interfaces-1.2503.103-r2.png?v=ccf533dbaf6ac0c9" alt="IPEM PiHat Lite board devices and interfaces diagram" /></a>

Open a diagram in a new tab. The browser fits it to the window; click the image there to zoom to 100%. The diagram page also provides vector artwork and the device and interface overview.
<!-- board-diagram:end -->

This is the canonical device reference for **IPEM PiHat**. It explains what the main devices do and how firmware communicates with them. Code READMEs link here rather than maintaining another copy of the inventory.

## Hardware source and revision

Latest local schematic reviewed: **IPEM Raspberry Pi PiHat ATM90E36 1.2604.104 Schematic.pdf** (1 sheet).

This table describes the full PiHat schematic. The Raspberry Pi is the external host, not a fitted ESP32. PiHat Lite has its own reduced assembly and pin mapping; use its schematic and the existing PiHat/Lite pages rather than assuming all full-board devices are fitted.

The fitted components, selected jumpers, and board revision determine the available functions. Optional expansion devices are not automatically fitted.

## Devices and firmware interfaces

| Device or circuit | Purpose | How to communicate with it |
| --- | --- | --- |
| ATM90E36A | Measures phase voltage, phase and neutral current, power, energy, and related metering quantities. | SPI register access through the project meter driver |
| ADS1115 | Four-channel, 16-bit ADC for the connected analogue sensor and divider circuits. | I2C; ADS1115 driver or explicit register access; scaling is board-specific |
| TMP102 | Measures temperature at the PCB sensor location and provides an alert output. | I2C; TMP102 driver or register access |
| DS3231SN | Provides real-time clock and alarm functions with a backup-battery connection. | I2C; DS3231 driver or register access |
| 24C64-family EEPROM | Stores application parameters or other persistent data. | I2C with a 16-bit memory address; EEPROM driver or register transactions |
| PCA9671 GPIO expander | Adds 16 GPIO lines accessed through I2C. Address selection and reset depend on the board configuration. | I2C; PCA9671 port transactions or compatible driver |
| MCP4728 DAC | Provides four programmable analogue output channels. | I2C; MCP4728 driver or register access |
| Relay outputs and drivers | Switch external circuits through the fitted relay contacts. The coil driver is controlled separately from the contact circuit. | GPIO or the board GPIO expander; see the pin matrix for control assignments |
| Discrete RGB/status LEDs | Provide local firmware and power indications. | Individual GPIO levels or PWM for software-controlled channels; supply LEDs need no driver |

## PiHat and PiHat Lite variants

| Device or function | Full PiHat, 1.2604.104 | PiHat Lite, 1.2503.103 |
| --- | --- | --- |
| ATM90E36A metering and PCA9671 GPIO expander | Present | Present |
| Host Pi header, metering LEDs, and user input | Present | Present |
| ADS1115, TMP102, DS3231, EEPROM, MCP4728, and relay circuits | Present | Not shown on the reviewed Lite schematic |

The Lite source is **IPEM Raspberry Pi PiHat Lite ATM90E36 1.2503.103 Schematic.pdf**. Use the Lite pin-mapping and configuration pages for that board.

## Interface and component references

- [24C64 EEPROM](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/24C64-EEPROM)
- [ADS1115 ADC](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/ADS1115-ADC)
- [DS3231 RTC](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/DS3231-RTC)
- [Devices](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/Devices)
- [GPIO Configuration ‐ IPEM PiHat Lite](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/GPIO-Configuration-%E2%80%90-IPEM-PiHat-Lite)
- [GPIO Configuration ‐ IPEM PiHat](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/GPIO-Configuration-%E2%80%90-IPEM-PiHat)
- [IPEM Pi PiHat 1.2503.103 Schematic](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/IPEM-Pi-PiHat-1.2503.103-Schematic)
- [IPEM Pi PiHat Lite 1.2503.103 Schematic](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/IPEM-Pi-PiHat-Lite-1.2503.103-Schematic)
- [IPEM PiHat 1.2501.101 Schematic](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/IPEM-PiHat-1.2501.101-Schematic)
- [IPEM PiHat Lite 1.2501.101 Schematic](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/IPEM-PiHat-Lite-1.2501.101-Schematic)
- [PCA9671 Addressing](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/PCA9671-Addressing)
- [PCA9671 GPIO Expander](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/PCA9671-GPIO-Expander)
- [TMP102 Temperature Sensor](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/TMP102-Temperature-Sensor)

## Firmware and libraries

A board device does not require the same external library in every example. The project source and build configuration determine whether it uses a third-party library, a bundled driver, or framework register access. Power-supply, protection, and simple switching circuitry do not each need a software library.

Start with the [code README](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Code/README.md). Arduino sketches identify their drivers through their includes and local setup instructions. PlatformIO dependency declarations are listed below without implying that every declared library is exercised by every test.

### FliX Lite Development Code - IPEM PiHat on ESPuno Pi Zero

[Build configuration](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Code/PlatformIO/FliX%20Lite%20Development%20Code%20-%20IPEM%20PiHat%20on%20ESPuno%20Pi%20Zero/platformio.ini) · [Project README](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Code/PlatformIO/FliX%20Lite%20Development%20Code%20-%20IPEM%20PiHat%20on%20ESPuno%20Pi%20Zero/README.md)

- `argandas/serialEEPROM@^2.0.1`
- `gyverlibs/GyverOLED@^1.6.4`
- `adafruit/Adafruit ADS1X15@^2.5.0`
- `sparkfun/SparkFun TMP102 Breakout @ ^1.1.2`
- `northernwidget/DS3231 @ ^1.1.2`
- `robtillaart/PCA9671 @ ^0.1.3`

<details>
<summary>Power, sleep, and current information</summary>

This section can be extended with source-backed operating modes, software power controls, and measured current. Record the supply voltage, device mode, and evidence for every figure. Chip sleep capability is different from the power behaviour of the assembled board. Datasheet values must remain separate from whole-board measurements. No unverified consumption or system sleep figures are asserted here.

</details>

## Board device layout illustrations

The **IPEM PiHat** and **IPEM PiHat Lite** Devices are shown below

### IPEM PiHat Devices
![IPEM PiHat Devices](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20PiHat%20Layout%20Topology%20-%20%20Devices%20Top.jpg)
![IPEM PiHat Devices](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20PiHat%20Layout%20Topology%20-%20%20Devices%20Bottom.jpg)


### IPEM PiHat Lite Devices
![IPEM PiHat Lite Devices](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20PiHat%20Lite%20Layout%20Topology%20-%20%20Devices%20Top.jpg)
![IPEM PiHat Lite Devices](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20PiHat%20Lite%20Layout%20Topology%20-%20%20Devices%20Bottom.jpg)
